# 使用资源配额

在第 [10] 章中，我们介绍了基于请求和限制的资源消耗模型，通过该模型将资源（CPU 和内存）分配给 Pod 的容器。

## 问题

尽管我们讨论了为 Pod 中的容器分配资源，但并未考虑其他一些因素。不同开发团队对资源的需求各不相同。如果一个开发团队占用了节点上的全部或大部分资源，另一个团队将无法在同一节点上运行任何应用程序。其次，在应用程序开发的不同阶段，资源需求也有所不同。应用程序开发阶段的资源使用情况与应用程序测试和上线生产阶段不同。第 [10] 章中讨论的资源分配模式并未为上述任何因素提供解决方案。

## 解决方案

Kubernetes 提供了一种弹性配额的管理设计模式。弹性配额并非完全弹性，而是根据作用域（本章后续讨论）设定一个在一定程度上灵活调整的固定上限。资源配额是一种用于限制特定命名空间中某些资源使用的规范。配额并非针对特定对象（如 Pod 或 Replication Controller），而是针对命名空间内的总使用量。其目标是为不同团队提供公平的资源份额，每个团队分配一个带有配额的命名空间。配额的另一个应用是为生产、开发和测试创建不同的命名空间；应用程序开发的不同阶段对资源的需求不同。创建或更新资源不应超出配额限制，否则资源将无法创建或更新，并生成错误消息。可以设置计算资源（CPU 和内存）的配额，相关内容已在第 [10] 章讨论，此外还可以设置对象数量（例如 Pod、Replication Controller、Service、负载均衡器和 ConfigMap 等）的配额。当为计算资源设置配额时，必须为这些资源指定请求（requests）或限制（limits）。配额默认启用。集群总容量（可能会因节点添加或移除而变化）不是设置配额时的限制因素。命名空间配额的总和可能超过集群容量，资源争用将按先到先得的原则解决。资源争用在资源创建之前解决，不会影响已创建的资源。一旦资源创建完成，对配额设置的任何更改都不会影响该资源。

![A436976_1_En_12_Fig1_HTML.gif](img/A436976_1_En_12_Fig1_HTML.gif)

图 12-1. 不同命名空间的不同资源配额

配额可选地与作用域关联，作用域进一步限制了配额适用的资源类型。可用的作用域包括 `Terminating`、`NotTerminating`、`BestEffort` 和 `NotBestEffort`。`Terminating` 作用域适用于会终止的 Pod，`NotTerminating` 作用域适用于不会终止的 Pod。`BestEffort` 作用域适用于具有尽力而为服务质量（QoS）的 Pod，`NotBestEffort` 作用域适用于不具有尽力而为服务质量的 Pod。资源配额规范字段在表 [12-1] 中讨论。

表 12-1. 资源配额规范字段

| 字段 | 描述 |
| --- | --- |
| `kind` | 应设置为 `ResourceQuota`。 |
| `apiVersion` | 模式版本。 |
| `metadata` | 元数据，如名称、标签和注解。 |
| `spec` | `ResourceQuota` 规范提供两个字段：`hard`，指定每个定义资源的硬限制；`scopes`，设置作用域。配额仅在资源匹配作用域的交集时衡量其使用情况。该规范定义了 `hard` 限制的期望设置。 |
| `status` | `status` 是资源的实际使用情况，并通过 `hard` 和 `used` 设置。`hard` 状态是强制执行的硬限制，`used` 是命名空间中某个资源的实际总用量。`status` 值是实际实施的值，与规范中的期望设置相对应。 |

## 概述

本章我们将讨论如何在 Kubernetes 应用程序中使用资源配额。本章涵盖以下主题。

- 设置环境
- 定义计算资源配额
- 超出计算资源配额
- 定义对象配额
- 超出对象资源配额
- 定义尽力而为配额
- 使用配额
- 超出对象配额
- 超出 ConfigMap 配额

## 设置环境

使用 AWS CloudFormation 创建一个包含一个控制节点和三个工作节点的 Kubernetes 集群，如图 [12-2] 所示。

![A436976_1_En_12_Fig2_HTML.jpg](img/A436976_1_En_12_Fig2_HTML.jpg)

图 12-2. 在 CoreOS 上用于 Kubernetes 集群的 CloudFormation

通过 SSH 登录控制实例，安装 `kubectl` 二进制文件，并列出节点：

```
./kubectl get nodes
```

控制实例和工作节点应如图 [12-3] 中所示列出。

![A436976_1_En_12_Fig3_HTML.jpg](img/A436976_1_En_12_Fig3_HTML.jpg)

图 12-3. 列出 Kubernetes 集群节点

## 定义计算资源配额

计算资源配额限制了命名空间中 Pod 使用的总计算资源。表 12-2 列出了支持的计算资源。

表 12-2. 支持的计算资源

| 计算资源 | 描述 |
| --- | --- |
| `cpu` | 所有非终止状态 Pod 的 `cpu` 请求总量不能超过此设置。如果设置了 `cpu` 配额，容器必须指定 `requests->CPU` 值，否则 Pod 创建可能失败。 |
| `limits.cpu` | 所有非终止状态 Pod 的 CPU 限制总量不能超过此设置。如果设置了 `limits.cpu` 配额，容器必须指定 `limits->CPU` 值，否则 Pod 创建可能失败。 |
| `limits.memory` | 所有非终止状态 Pod 的内存限制总量不能超过此设置。如果设置了 `limits.memory` 配额，容器必须指定 `limits->memory` 值，否则 Pod 创建可能失败。 |
| `memory` | 所有非终止状态 Pod 的内存请求总量不能超过此设置。如果设置了 `memory` 配额，容器必须指定 `requests->memory` 值，否则 Pod 创建可能失败。 |
| `requests.cpu` | 与 `cpu` 相同。 |
| `requests.memory` | 与 `memory` 相同。 |

创建一个名为 `compute-resource-quotas.yaml` 的 `ResourceQuota` 定义文件。在 `spec` 字段中，设置 Pod 数量、CPU 请求总量、内存请求总量、CPU 限制和内存限制的硬限制。在 `scopes` 列表中将 `NotBestEffort` 设置为作用域。

```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-resource-quotas
spec:
  hard:
    pods: "10"
    requests.cpu: "1"
    requests.memory: 2Gi
    limits.cpu: "2"
    limits.memory: 4Gi
  scopes:
    - NotBestEffort
```

定义文件如图 12-4 的 `vi` 编辑器所示。

![A436976_1_En_12_Fig4_HTML.jpg](img/A436976_1_En_12_Fig4_HTML.jpg)

图 12-4. ResourceQuota 定义文件

在默认命名空间中创建 `ResourceQuota`：

```
./kubectl create -f compute-resource-quotas.yaml --namespace=default
```

`ResourceQuota` 创建过程如图 12-5 所示。

![A436976_1_En_12_Fig5_HTML.jpg](img/A436976_1_En_12_Fig5_HTML.jpg)

图 12-5. 创建 ResourceQuota

列出配额：

```
./kubectl get quota --namespace=default
```

应能列出 `compute-resource-quotas` 配额，如图 12-6 所示。

![A436976_1_En_12_Fig6_HTML.jpg](img/A436976_1_En_12_Fig6_HTML.jpg)

图 12-6. 列出默认命名空间中的配额

描述 `compute-resource-quotas` 配额：

```
./kubectl describe quota compute-resource-quotas --namespace=default
```

配额描述包含已使用的资源和硬限制。因为我们尚未创建任何资源，所以 `已用（Used）` 列的值均为 0，如图 12-7 所示。

![A436976_1_En_12_Fig7_HTML.jpg](img/A436976_1_En_12_Fig7_HTML.jpg)

### 超出计算资源配额

接下来，我们将使用资源配额来限制默认命名空间中计算资源的使用。创建一个 RC 定义文件 `mysql.yaml`：

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: mysql-rc
  labels:
    app: mysql-app
spec:
  replicas: 3
  selector:
    app: mysql-app
    deployment: v1
  template:
    metadata:
      labels:
        app: mysql-app
        deployment: v1
    spec:
      containers:
        - env:
            - name: MYSQL_ROOT_PASSWORD
              value: mysql
          image: mysql
          name: mysql
          ports:
            - containerPort: 3306
          resources:
            requests:
              memory: "640Mi"
              cpu: "500m"
            limits:
              memory: "1280Mi"
              cpu: "2"
```

创建一个拥有 10 个副本的复制控制器：

```
./kubectl scale rc mysql-rc --replicas=10
```

接下来，描述 `compute-resource-quotas`。`已用（Used）` 列列出了实际使用的资源。没有使用的资源超过硬限制，如图 12-8 所示。

![A436976_1_En_12_Fig8_HTML.jpg](img/A436976_1_En_12_Fig8_HTML.jpg)

**图 12-8. 已使用资源未超过硬限制**

为了演示无法超过硬限制，将 RC 扩展至 20 个副本：

```
./kubectl scale rc mysql-rc --replicas=20
```

现在描述 `compute-resource-quotas`。`已用（Used）` 列的 `pods` 行仍然显示为 10，如图 12-9 所示。

![A436976_1_En_12_Fig9_HTML.jpg](img/A436976_1_En_12_Fig9_HTML.jpg)

**图 12-9. 即使尝试扩展，Pod 数量也未超过硬限制**

描述该 RC，您将看到 `副本（Replicas）` 列为 10 个当前/20 个预期，如图 12-10 所示。

![A436976_1_En_12_Fig10_HTML.jpg](img/A436976_1_En_12_Fig10_HTML.jpg)

**图 12-10. 描述复制控制器：当前 10 个副本，而非预期的 20 个**

列出集群范围内的 Pod，如果超过了其他计算资源，您可能会看到某些 Pod 正在被终止或重新启动，如图 12-11 所示。

![A436976_1_En_12_Fig11_HTML.jpg](img/A436976_1_En_12_Fig11_HTML.jpg)

**图 12-11. 如果超过某些资源，Pod 将被终止或重新启动**

### 定义对象配额

在本节中，我们将设置对象配额，并演示当超过对象配额时会发生什么：资源对象不会被创建。创建一个 `ResourceQuota` 定义文件 `object-quotas.yaml`。为 ConfigMap、复制控制器和服务的数量指定硬限制：

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: object-quotas
spec:
  hard:
    configmaps: "5"
    replicationcontrollers: "1"
    services: "2"
```

定义文件如图 12-12 的 `vi` 编辑器所示。

![A436976_1_En_12_Fig12_HTML.jpg](img/A436976_1_En_12_Fig12_HTML.jpg)

**图 12-12. 对象配额的 ResourceQuota 定义文件**

在默认命名空间中从定义文件创建 `ResourceQuota`，如图 12-13 所示。

![A436976_1_En_12_Fig13_HTML.jpg](img/A436976_1_En_12_Fig13_HTML.jpg)

**图 12-13. 创建、列出和描述对象配额的资源配额**

```
./kubectl create -f object-quotas.yaml --namespace=default
```

然后列出并描述该配额：

```
./kubectl get quota --namespace=default
./kubectl describe quota object-quotas --namespace=default
```

资源配额已创建并列出，如图 12-13 所示。配额描述包含 `已用（Used）` 资源和 `硬（Hard）` 限制。

### 超出对象配额

在本节中，我们将演示对象配额是不可超越的；相反，会超出硬限制的资源对象将不会被创建。首先，创建一个 RC 定义文件 `mysql-rc.yaml`。

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: mysql-rc
  labels:
    app: mysql-app
spec:
  replicas: 3
  selector:
    app: mysql-app
    deployment: v1
  template:
    metadata:
      labels:
        app: mysql-app
        deployment: v1
    spec:
      containers:
        - env:
            - name: MYSQL_ROOT_PASSWORD
              value: mysql
          image: mysql
          name: mysql
          ports:
            - containerPort: 3306
          resources:
            requests:
              memory: "64Mi"
              cpu: "0.1"
            limits:
              memory: "128Mi"
              cpu: "0.2"
```

图 12-14 的 `vi` 编辑器中显示了该定义文件。

![A436976_1_En_12_Fig14_HTML.jpg](img/A436976_1_En_12_Fig14_HTML.jpg)

**图 12-14. ReplicationController 定义文件**

创建 RC 并列出 RC 和 Pod，如图 12-15 所示。

![A436976_1_En_12_Fig15_HTML.jpg](img/A436976_1_En_12_Fig15_HTML.jpg)

**图 12-15. 创建并列出 RC**

在整个集群范围内列出 Pod，可以发现每个 Pod 都被调度到了不同的节点上，如图 12-16 所示。

![A436976_1_En_12_Fig16_HTML.jpg](img/A436976_1_En_12_Fig16_HTML.jpg)

**图 12-16. 考虑到资源消耗，三个 Pod 分别被调度到不同的节点上**

接下来，根据另一个与第一个类似的 RC 定义文件创建另一个副本控制器。第二个 RC 创建失败，错误消息表明超出了 `object-quotas` 配额，如图 12-17 所示。

![A436976_1_En_12_Fig17_HTML.jpg](img/A436976_1_En_12_Fig17_HTML.jpg)

**图 12-17. 错误消息表明 `replicationcontrollers` 的 `object-quotas` 配额已超出**

服务的硬限制数量为 2。创建一个服务，然后再创建一个名称与默认名称不同的服务。第二个服务创建失败，错误消息表明超出了 `object-quota` 配额，如图 12-18 所示。

![A436976_1_En_12_Fig18_HTML.jpg](img/A436976_1_En_12_Fig18_HTML.jpg)

**图 12-18. 错误消息表明服务的 `object-quotas` 配额已超出**

接下来，我们将演示如何超出 ConfigMaps 配额。第 11 章展示了如何创建 ConfigMaps，但这里我会简要重复一下流程。我们将从一个目录中的文件创建一些 ConfigMaps。文件名必须与 ConfigMap 的键相同，值则是文件的内容。创建一个目录并设置其权限：

```
sudo mkdir /mysql/env
sudo chmod -R 777 /mysql/env
cd  /mysql/env
```

将表 12-3 中列出的五个文件添加到该目录中。

表 12-3. 用于创建 ConfigMaps 的文件

| 文件 | 内容 |
| --- | --- |
| `mysql.root.password` | mysql |
| `mysql.database` | mysqldb |
| `mysql.user` | mysql |
| `mysql.password` | mysql |
| `mysql.allow.empty.password` | no |

根据这五个文件创建五个 ConfigMaps。

```
./kubectl create configmap mysql-config --from-file=/mysql/env/mysql.root.password
./kubectl create configmap mysql-config2 --from-file=/mysql/env/mysql.database
./kubectl create configmap mysql-config3 --from-file=/mysql/env/mysql.user
./kubectl create configmap mysql-config4 --from-file=/mysql/env/mysql.password
./kubectl create configmap mysql-config5 --from-file=/mysql/env/allow.empty.password
```

这五个 ConfigMaps 被创建，如图 12-19 所示。

![A436976_1_En_12_Fig19_HTML.jpg](img/A436976_1_En_12_Fig19_HTML.jpg)

图 12-19. 创建 ConfigMaps

ConfigMaps 数量的硬限制为 5。创建另一个文件，命名为 `mysql.config`，并将其内容设置为 mysql。创建（或尝试创建）第六个 ConfigMap：

```
./kubectl create configmap mysql-config6 --from-file=/mysql/env/mysql.config
```

错误消息表明 ConfigMaps 数量正在超出限制，如图 12-20 所示。

![A436976_1_En_12_Fig20_HTML.jpg](img/A436976_1_En_12_Fig20_HTML.jpg)

图 12-20. 错误消息表明 ConfigMaps 的 `object-quotas` 配额已超出

### 定义尽力而为作用域配额

`BestEffort` 作用域配额仅用于追踪 Pod。如果有额外的资源可用，则可以调度超出硬限制的 Pod，尽管这些（超出硬限制的）Pod 在需要为其他对象提供资源时可能会被优先终止。为了演示，创建一个 ResourceQuota 定义文件 `best-effort-quotas.yaml`。将 Pod 数量的硬限制设置为 5。将 `scopes` 设置为 `BestEffort`。

```
apiVersion: v1
kind: ResourceQuota
metadata:
name: best-effort-quotas
spec:
hard:
pods: "5"
scopes:
-
BestEffort
```

图 12-21 的 `vi` 编辑器中显示了该定义文件。

![A436976_1_En_12_Fig21_HTML.jpg](img/A436976_1_En_12_Fig21_HTML.jpg)

图 12-21. 作用域为 `BestEffort` 的 ResourceQuota 定义文件

我们将在一个单独的名称空间中使用此配额。创建一个名为 `best-effort` 的名称空间。

```
./kubectl create namespace best-effort
```

根据定义文件创建 ResourceQuota，如图 12-22 所示。

![A436976_1_En_12_Fig22_HTML.jpg](img/A436976_1_En_12_Fig22_HTML.jpg)

图 12-22. 在名称空间 `best-effort` 中创建并描述作用域为 `BestEffort` 的 ResourceQuota

```
./kubectl create -f  best-effort-quotas.yaml --namespace=best-effort
```

列出配额并描述它：

```
./kubectl get quota --namespace=best-effort
./kubectl describe quota best-effort-quotas --namespace=best-effort
```

`BestEffort` 作用域配额被创建、列出和描述，如图 12-22 所示。

使用相同的 RC 定义文件 `mysql.yaml`，创建一个 RC 并列出三个 Pod，如图 12-23 所示。

![A436976_1_En_12_Fig23_HTML.jpg](img/A436976_1_En_12_Fig23_HTML.jpg)

图 12-23. 创建 RC 并列出 Pod

将 RC 扩展到五个 Pod，这也是硬限制。RC 被扩展，如图 12-24 所示。

![A436976_1_En_12_Fig24_HTML.jpg](img/A436976_1_En_12_Fig24_HTML.jpg)

图 12-24. 将副本扩展到硬限制 5

将 RC 扩展到六个 Pod，这会超出硬限制。RC 被扩展，如图 12-25 所示。

![A436976_1_En_12_Fig25_HTML.jpg](img/A436976_1_En_12_Fig25_HTML.jpg)

图 12-25. 将副本扩展到超出硬限制 5

描述 RC，Replicas 值显示为 6 current / 6 desired，如图 12-26 所示。尽管 Pod 数量超出了硬限制，但多了一个 Pod 被调度，因为作用域被设置为 `BestEffort`。

![A436976_1_En_12_Fig26_HTML.jpg](img/A436976_1_En_12_Fig26_HTML.jpg)

图 12-26. 副本超出硬限制，因为作用域是 `BestEffort`

### 总结

在本章中，我们介绍了资源配额，这是一种用于限制特定命名空间中某些资源分配的规范，目的是以公平、共享的方式分配资源。配额可以设置在计算资源和对象上。在下一章中，我们将讨论自动扩缩。