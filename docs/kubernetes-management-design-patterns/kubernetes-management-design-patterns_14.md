# 使用滚动更新

更新副本控制器规范或容器镜像的情况很常见。如果副本控制器是根据较早的镜像或定义文件创建的，则该副本控制器需要更新。

### 问题

如果副本控制器的 Docker 镜像或控制器规范在其 Pod 运行时发生了更新，则需要删除该副本控制器，并根据更新后的 Docker 镜像或控制器规范创建新的副本控制器。关闭应用程序会导致其不可用。DevOps 和敏捷软件开发的最佳实践之一是持续部署。持续部署的目标是最大限度地缩短新应用程序版本/构建从开发到投入生产之间的前置时间。

### 解决方案

在滚动更新期间，旧版本副本控制器的 Pod 会被终止，新控制器的 Pod 会启动。旧版本的 Pod 通过“优雅终止”机制关闭，该机制在容器终止前提供一个可配置时间的回调，允许容器优雅地关闭，这意味着容器的内存状态会被持久化，打开的连接会被关闭。Kubernetes 使用的“优雅终止”机制是一种单容器管理设计模式。

如图 8-1 所示，对于从 RC1 到 RC2 的滚动更新，RC1 最初有三个 Pod，RC2 没有 Pod。在下一阶段，RC1 有两个 Pod，RC2 有一个 Pod。在第三阶段，RC1 有一个 Pod，RC2 有两个 Pod。当滚动更新完成时，RC1 没有 Pod，RC2 有三个 Pod。滚动更新一次只更新一个 Pod。

![A436976_1_En_8_Fig1_HTML.gif](img/A436976_1_En_8_Fig1_HTML.gif)

图 8-1. RC1 到 RC2 的滚动更新

滚动更新中使用的另一种管理模式是控制器/服务解耦，它遵循单一职责原则。如果控制器和服务紧密耦合，那么在创建新副本控制器和移除旧副本控制器时，无法将多个控制器关联到单个服务。滚动更新的一个要求是，在删除旧版本 RC（本章所述的一次一个 Pod）并启动新 RC 的 Pod 期间，允许多个控制器与一个服务关联。

### 概述

Kubernetes 提供了一种机制，可以在运行的副本控制器运行时将其更新为更新的镜像或规范——这被称为滚动更新。副本控制器或代表该副本控制器的服务在任何时候都不会不可用。RC 一次更新一个 Pod，因此在任何给定时间，RC 中的 Pod 数量都保持在指定的副本级别。在本章中，我们将使用滚动更新来更新正在运行的副本控制器和部署。内容包括以下主题：

* 环境准备
* 使用 RC 定义文件进行滚动更新
* 通过更新容器镜像进行滚动更新
* 回滚更新
* 仅使用文件或镜像
* 使用部署文件对部署进行滚动更新



### 环境设置

基于 Amazon Linux AMI 创建一个 Amazon EC2 实例。获取该实例的公共 IP 地址，并通过 SSH 登录到实例：

```
ssh -i "docker.pem" ec2-user@54.87.191.230
```

使用 AWS CloudFormation 创建一个 Kubernetes 集群，该集群包含一个控制器节点和三个运行 CoreOS 的工作节点，如图 8-2 所示。

![A436976_1_En_8_Fig2_HTML.jpg](img/A436976_1_En_8_Fig2_HTML.jpg)

图 8-2. CloudFormation EC2 实例

启动集群后，在 CloudFormation 的公共 DNS 名称中为控制器实例 IP 地址设置一条 A 记录，然后通过 SSH 登录到控制器实例：

```
ssh -i "kubernetes-coreos.pem" core@52.205.169.82
```

控制器 CoreOS 实例登录后的界面如图 8-3 所示。

![A436976_1_En_8_Fig3_HTML.jpg](img/A436976_1_En_8_Fig3_HTML.jpg)

图 8-3. SSH 登录到控制器实例

安装 `kubectl` 二进制文件并列出所有节点：

```
./kubectl get nodes
```

单个控制器节点和三个工作节点被列出，如图 8-4 所示。

![A436976_1_En_8_Fig4_HTML.jpg](img/A436976_1_En_8_Fig4_HTML.jpg)

图 8-4. 列出节点

`kubectl rolling-update` 命令用于执行滚动更新。`rolling-update` 命令的语法如下：

```
kubectl rolling-update OLD_CONTROLLER_NAME ([NEW_CONTROLLER_NAME] --image=NEW_CONTAINER_IMAGE | -f NEW_CONTROLLER_SPEC)
```

需要指定旧容器名称，如果要为更新后的 RC 分配一个新控制器名称，可以指定一个新名称。作为命令参数，必须指定新容器镜像或新容器规范。接下来，我们将讨论使用两种方法（新容器镜像和新控制器规范）执行滚动更新。

### 使用 RC 定义文件进行滚动更新

在本节中，我们将讨论通过向 `kubectl rolling-update` 命令提供 RC 定义文件，来对现有复制控制器进行滚动更新。对 RC 进行滚动更新需满足以下要求：

1. 新的复制控制器必须位于同一个命名空间中。
2. 定义文件中的新复制控制器名称不能与正在更新的现有复制控制器名称相同。
3. 新的复制控制器必须在 `selector` 字段中至少指定一个带有不等值的匹配键。

首先，创建一个待更新的复制控制器。以下 RC 定义文件 `mysql.yaml` 创建了一个名为 `mysql` 的 RC，并指定了三个副本。在 `vi` 编辑器中创建定义文件 `mysql.yaml`：

```
sudo vi mysql.yaml
```

将以下源代码复制到定义文件中：

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: mysql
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
        -
          env:
            -
              name: MYSQL_ROOT_PASSWORD
              value: mysql
          image: mysql
          name: mysql
          ports:
            -
              containerPort: 3306
```

使用以下命令创建一个复制控制器：

```
kubectl create –f mysql.yaml
```

应该会创建一个名为 `mysql`、包含三个副本的 RC。

接下来，根据前面列出的要求修改 `mysql.yaml` 文件。以下 `mysql.yaml` 指定了不同的 RC 名称和 `selector` 中 `deployment` 键的不同值。此外，还可以指定不同的 Docker 镜像标签：

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: mysql-v1
  labels:
    app: mysql-app
spec:
  replicas: 3
  selector:
    app: mysql-app
    deployment: v2
  template:
    metadata:
      labels:
        app: mysql-app
        deployment: v2
    spec:
      containers:
        -
          env:
            -
              name: MYSQL_ROOT_PASSWORD
              value: mysql
          image: mysql:5.5
          name: mysql
          ports:
            -
              containerPort: 3306
```

接下来，使用定义文件 `mysql.yaml` 对名为 `mysql` 的 RC 执行滚动更新。可以选择为滚动更新指定超时时间。设置超时后，在超时时间已过且滚动更新终止后，更新到新镜像或新规范的 Pod 不会被回滚。可以再次执行滚动更新，并从上次更新的位置继续：

```
kubectl rolling-update mysql -f mysql.yaml --timeout=1m
```

`mysql` RC 被更新为 `mysql-v1`，如图 8-5 所示。随后，RC `mysql` 被删除。

![A436976_1_En_8_Fig5_HTML.jpg](img/A436976_1_En_8_Fig5_HTML.jpg)

图 8-5. 复制控制器的滚动更新

删除 RC `mysql-v1`，因为我们将在下一节中使用相同的 RC 名称：

```
kubectl delete rc mysql-v1
```



### 通过更新容器镜像进行滚动更新

本节将通过更新 Docker 镜像来更新 RC。首先，使用如下 `mysql.yaml` 定义文件创建一个 RC：

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: mysql-v1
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
        -
          env:
            -
              name: MYSQL_ROOT_PASSWORD
              value: mysql
          image: mysql:5.5
          name: mysql
          ports:
            -
              containerPort: 3306
```

如图 8-6 所示，在 `vi` 编辑器中将上述代码复制到 `mysql.yaml` 文件中。

![A436976_1_En_8_Fig6_HTML.jpg](img/A436976_1_En_8_Fig6_HTML.jpg)

图 8-6. `vi` 编辑器中的 `mysql.yaml` 文件

运行以下命令来创建 RC：

```
kubectl create –f mysql.yaml
```

列出 RC 和 Pod：

```
kubectl get rc
kubectl get pods
```

RC `mysql-v1` 被创建并列出。三个 Pod 也被列出，如图 8-7 所示。

![A436976_1_En_8_Fig7_HTML.jpg](img/A436976_1_En_8_Fig7_HTML.jpg)

图 8-7. 创建 RC 并列出 Pod

以下命令使用新的镜像标签和新的 RC 名称对 RC 执行滚动更新。`-a` 选项显示所有标签，`--poll-interval` 指定更新后轮询复制控制器状态的时间间隔。

```
kubectl rolling-update mysql-v1 mysql --image=mysql:latest -a --poll-interval=3ms
```

RC `mysql-v1` 被滚动更新为 `mysql`，如图 8-8 所示。随后，RC `mysql-v1` 被删除。

![A436976_1_En_8_Fig8_HTML.jpg](img/A436976_1_En_8_Fig8_HTML.jpg)

图 8-8. 使用 Docker 镜像对 RC 进行滚动更新

更新后，列出 RC 和 Pod：

```
kubectl get rc
kubectl get pods
```

现在列出了一个不同的 RC `mysql` 和不同的 Pod，如图 8-9 所示。

![A436976_1_En_8_Fig9_HTML.jpg](img/A436976_1_En_8_Fig9_HTML.jpg)

图 8-9. 列出 RC 和 Pod

对 RC 进行滚动更新不一定要使用新的 RC 名称。例如，使用新的镜像标签和相同的 RC 名称执行滚动更新。

```
kubectl rolling-update mysql --image=mysql:5.6
```

为了更新 RC，会创建一个临时 RC，并将更新应用于该 RC，如图 8-10 所示。随后，原始的 `mysql` RC 被删除，临时 RC 被重命名为 `mysql`，从而保持 RC 名称不变。

![A436976_1_En_8_Fig10_HTML.jpg](img/A436976_1_En_8_Fig10_HTML.jpg)

图 8-10. 使用相同 RC 名称进行滚动更新

滚动更新不一定要使用相同的 Docker 镜像。例如，使用不同的镜像 `postgres` 来更新一个名为 `mysql` 的 RC（该 RC 基于 `mysql` 镜像）。以下命令使用 `image=postgres` 将 `mysql` 镜像更新为 `postgresql` 镜像：

```
kubectl rolling-update mysql postgresql --image=postgres
```

RC `mysql` 被更新为 RC `postgresql`，如图 8-11 所示。

![A436976_1_En_8_Fig11_HTML.jpg](img/A436976_1_En_8_Fig11_HTML.jpg)

图 8-11. 使用不同 Docker 镜像进行滚动更新

列出 RC 和 Pod：

```
kubectl get rc
kubectl get pods
```

应该会列出一个不同的 RC 和 Pod，如图 8-12 所示。不仅 RC 被更新了，Pod 也在运行不同的软件。

![A436976_1_En_8_Fig12_HTML.jpg](img/A436976_1_En_8_Fig12_HTML.jpg)

图 8-12. 列出更新后的 RC 和 Pod

可以通过运行类似的命令来回滚到基于 `mysql` 镜像的 RC。然后列出新的 RC 和 Pod：

```
kubectl rolling-update postgresql mysql --image=mysql
kubectl get rc
kubectl get pods
```

RC `postgresql` 被更新为基于 `mysql` 镜像的 RC，即名为 `mysql` 的 RC，如图 8-13 所示。新的 RC 和 Pod 被列出。

![A436976_1_En_8_Fig13_HTML.jpg](img/A436976_1_En_8_Fig13_HTML.jpg)

图 8-13. 回滚到 RC

滚动更新可以在进行中被终止，稍后恢复。例如，创建图 8-14 所示的 `ReplicationController` 定义文件 `mysql.yaml`。

![A436976_1_En_8_Fig14_HTML.jpg](img/A436976_1_En_8_Fig14_HTML.jpg)

图 8-14. 定义文件 `mysql.yaml`

使用以下命令创建一个 RC：

```
kubectl create –f mysql.yaml
```

列出 Pod：

```
kubectl get pods
```

RC `mysql-v1` 被创建，Pod 被列出，如图 8-15 所示。

![A436976_1_En_8_Fig15_HTML.jpg](img/A436976_1_En_8_Fig15_HTML.jpg)

图 8-15. 创建 RC 并列出 Pod

使用新的 Docker 镜像 `postgres`，将 RC `mysql-v1` 滚动更新为一个名为 `postgresql` 的新 RC：

```
kubectl rolling-update mysql-v1 postgresql --image=postgres
```

滚动更新开始，如图 8-16 所示。

![A436976_1_En_8_Fig16_HTML.jpg](img/A436976_1_En_8_Fig16_HTML.jpg)

图 8-16. 开始滚动更新

在滚动更新运行时，使用 `^C` 终止更新，如图 8-17 所示。

![A436976_1_En_8_Fig17_HTML.jpg](img/A436976_1_En_8_Fig17_HTML.jpg)

图 8-17. 终止滚动更新

要恢复滚动更新，再次运行相同的命令：

```
kubectl rolling-update mysql-v1 postgresql --image=postgres
```

如图 8-18 的输出所示，将发现并恢复现有的更新。

![A436976_1_En_8_Fig18_HTML.jpg](img/A436976_1_En_8_Fig18_HTML.jpg)

图 8-18. 恢复滚动更新

滚动更新使用现有更新完成，如图 8-19 所示。接下来，列出新的 RC 和 Pod。

![A436976_1_En_8_Fig19_HTML.jpg](img/A436976_1_En_8_Fig19_HTML.jpg)

图 8-19. 使用现有更新进行滚动更新

### 回滚更新

如果需要，可以执行滚动更新的回滚。例如，使用新的容器镜像 `mysql` 开始对一个名为 `postgresql` 的 RC 进行滚动更新：

```
kubectl rolling-update postgresql mysql --image=mysql
```

现在假设在滚动更新仍在进行中时，我们意识到该更新本不应开始，或者是错误开始的，或者需要用不同的参数开始。使用 `^C` 终止更新。然后运行以下命令来回滚更新：

```
kubectl rolling-update postgresql mysql --rollback
```

滚动更新被终止时，`postgresql` RC 已经缩容到一个 Pod，而 `mysql` RC 已经扩容到两个 Pod。执行回滚时，现有的 `postgresql` 控制器将从 1 个 Pod 扩容回 3 个 Pod，而 `mysql` RC 将从 2 个 Pod 缩容到 0 个 Pod，如图 8-20 所示。

![A436976_1_En_8_Fig20_HTML.jpg](img/A436976_1_En_8_Fig20_HTML.jpg)

图 8-20. 回滚滚动更新

接下来列出 RC 和 Pod：

```
kubectl get rc
kubectl get pods
```

`mysql` RC 未被列出，而是列出了 `postgresql` RC，如图 8-21 所示。

![A436976_1_En_8_Fig21_HTML.jpg](img/A436976_1_En_8_Fig21_HTML.jpg)

图 8-21. 列出回滚后的 RC 和 Pod

即使在滚动更新完成后，如果存在更早的版本，也可以执行 Deployment 的回滚。Deployment 的滚动更新将在后续章节讨论。



### 只能使用文件或镜像之一

容器镜像和定义文件只能二选一，不能同时使用。为演示此规则，请尝试同时指定镜像和文件：

```
kubectl rolling-update mysql --image=mysql -f mysql.yaml
```

此时会生成错误，如图 [8-22] 所示。

![A436976_1_En_8_Fig22_HTML.jpg](img/A436976_1_En_8_Fig22_HTML.jpg)

图 8-22. 同时使用 Docker 镜像和定义文件时会生成错误

### 多容器 Pod

滚动更新通过新的容器镜像或 Pod 规范对 RC（由多个 Pod 副本组成）执行更新。如果在 `kubectl rolling-update` 命令中指定了 `-image` 参数来执行更新，则会使用该镜像更新 Pod。但如果 Pod 是多容器 Pod 呢？一个镜像只能更新 Pod 中的一个容器，并且必须使用 `-container` 选项指定该容器。

### 对 Deployment 执行滚动更新

通过定义文件创建的 Deployment 提供了为滚动更新指定规范的配置项。Deployment 的默认策略是 `rollingUpdate`，也可以显式指定。另一种策略类型选项是 `Recreate`。以下（表 [8-1]）字段可针对默认的滚动更新 Deployment 进行指定。

表 8-1. 对 Deployment 执行滚动更新的字段

| 字段 | 描述 | 示例 |
| --- | --- | --- |
| `maxUnavailable` | 更新过程中可能不可用的最大 Pod 数量。该值可以是绝对数值（如 3），也可以是百分比（如 30%）。默认值为 1。当 `maxSurge` 为 0 时，该值不能为 0。 | 如果设置为 20%，则不可用的最大 Pod 数量不能超过 20%，必须有 80% 的 Pod 始终可用。更新开始时，旧 RC 立即缩减至 80%，并为新 RC 启动新 Pod。随着新 Pod 启动，旧 RC 的 Pod 被停止，以便可用 Pod 数量始终保持在配置副本级别的 80%。 |
| `maxSurge` | 可超出配置或期望水平的最大 Pod 数量，以数值或百分比形式指定。默认值为 1。当 `maxUnavailable` 为 0 时，该值不能为 0。 | 如果设置为 10%，则更新开始时新 RC 可立即激增至配置或期望 Pod 数量的 110%，但不能超过配置副本级别的 110%。随着旧 RC 的 Pod 被停止，新 RC 会启动更多 Pod，但在任何给定时间，Pod 总数不得超过 110%。 |

Deployment 规范为滚动更新回滚提供了两个字段（表 [8-2]）。这两个字段均为非必填项。

表 8-2. 滚动更新回滚的字段

| 字段 | 描述 |
| --- | --- |
| `rollbackTo` | 回滚时 Deployment 回退到的配置。`RollbackConfig` 提供了一个 `revision` 字段，用于指定要回滚到的修订版本。如果设置为 0，则回滚到上一个修订版本。 |
| `revisionHistoryLimit` | 保留的旧副本集数量，以支持回滚。 |

接下来，我们将演示对 Deployment 执行滚动更新。创建 Deployment 文件 `mysql-deployment.yaml`：

```
sudo vi mysql-deployment.yaml
```

将以下清单复制到定义文件中：

```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
name: mysql-deployment
spec:
replicas: 5
template:
metadata:
labels:
app: mysql
spec:
containers:
- name: mysql
image: mysql:5.5
ports:
- containerPort: 80
strategy:
type: RollingUpdate
rollingUpdate:
maxUnavailable: 75%
maxSurge: 30%
rollbackTo:
revision: 0
```

图 [8-23] 显示了 `vi` 编辑器中的定义文件。

![A436976_1_En_8_Fig23_HTML.jpg](img/A436976_1_En_8_Fig23_HTML.jpg)

图 8-23. Deployment 的定义文件

创建 Deployment：

```
kubectl create -f mysql-deployment.yaml
```

查看滚动更新状态：

```
kubectl rollout status deployment/mysql-deployment
```

列出 Deployment：

```
kubectl get deployments
```

`mysql-deployment` 已创建并完成发布，如图 [8-24] 所示。

![A436976_1_En_8_Fig24_HTML.jpg](img/A436976_1_En_8_Fig24_HTML.jpg)

图 8-24. 创建并发布 Deployment

定义文件中指定的 Docker 镜像为 `mysql:5.5`。可以使用 `kubectl set image` 命令更新该镜像。例如，将镜像更新为 `latest` 标签：

```
kubectl set image deployment/mysql-deployment mysql=mysql:latest
```

查看 Deployment 状态，列出 Deployment 并描述 Deployment：

```
kubectl describe deployments
```

如图 [8-25] 所示输出所示，`RollingUpdateStrategy` 设置为 75% 不可用和 30% 最大激增。

![A436976_1_En_8_Fig25_HTML.jpg](img/A436976_1_En_8_Fig25_HTML.jpg)

图 8-25. 描述 Deployment



如 `Events` 中所述，一个副本集被缩容，另一个副本集被扩容。两个副本集都通过 `kubectl get rs` 列出，但只有一个拥有 Pod，如图 8-26 所示。

![A436976_1_En_8_Fig26_HTML.jpg](img/A436976_1_En_8_Fig26_HTML.jpg)

**图 8-26.** 扩缩容与列出副本集

或者，通过 `kubectl edit` 编辑部署：

```
kubectl edit deployment/mysql-deployment
```

例如，`mysql` 镜像标签可以设置为 `5.5`，如图 8-27 所示。

![A436976_1_En_8_Fig27_HTML.jpg](img/A436976_1_En_8_Fig27_HTML.jpg)

**图 8-27.** 编辑部署

修改 `image` 标签为 `latest`（未指定标签时的默认值），如图 8-28 所示。

![A436976_1_En_8_Fig28_HTML.jpg](img/A436976_1_En_8_Fig28_HTML.jpg)

**图 8-28.** 将 `image` 标签设置为 `latest`，这是 `mysql` Docker 镜像的默认值

使用 `:wq` 保存定义文件。消息 `deployment edited` 表示部署已被编辑，如图 8-29 所示。列出部署、副本集和 Pod。旧的副本集没有任何 Pod，而新的副本集则有 Pod。

![A436976_1_En_8_Fig29_HTML.jpg](img/A436976_1_En_8_Fig29_HTML.jpg)

**图 8-29.** 编辑并推出部署

进行更多滚动更新。例如，图 8-30 中所示的滚动更新将镜像标签设置为 `5.6`。

![A436976_1_En_8_Fig30_HTML.jpg](img/A436976_1_En_8_Fig30_HTML.jpg)

**图 8-30.** 对 `mysql` Docker 镜像标签应用滚动更新

`kubectl set image` 命令不会验证标签的有效性。例如，假设一个带有无效标签 `5.5.5` 的 `mysql` 镜像也被用于滚动更新，并且部署被推出。旧 RC 的部分 Pod 被停止，但新 Pod 未被启动。列出 Pod 会显示部分 Pod 状态为 `ImagePullBackOff`，或显示其他错误消息，如图 8-31 所示。

![A436976_1_En_8_Fig31_HTML.jpg](img/A436976_1_En_8_Fig31_HTML.jpg)

**图 8-31.** 使用无效镜像标签进行滚动更新

另一个例子是，使用镜像 `mysql:latest` 进行滚动更新并推出部署。该部署也被推出。但如部署描述所示，只有两个 Pod 可用，如图 8-32 所示。

![A436976_1_En_8_Fig32_HTML.jpg](img/A436976_1_En_8_Fig32_HTML.jpg)

**图 8-32.** 仅部分副本可用

如果某个部署存在错误，该部署可能会回滚到更早的修订版本。列出部署修订版本。

```
kubectl rollout history deployment/mysql-deployment
```

部署修订版本被列出，如图 8-33 所示。

![A436976_1_En_8_Fig33_HTML.jpg](img/A436976_1_En_8_Fig33_HTML.jpg)

**图 8-33.** 列出部署修订版本

我们需要找出哪个部署修订版本没有错误，然后回滚到该版本。可以显示某个修订版本的详细信息。例如，以下命令列出修订版本 4 的详细信息：

```
kubectl rollout history deployment/mysql-deployment --revision=4
```

修订版本 4 的详细信息被列出，如图 8-34 所示。

![A436976_1_En_8_Fig34_HTML.jpg](img/A436976_1_En_8_Fig34_HTML.jpg)

**图 8-34.** 列出修订版本 4 的详细信息

要回滚到上一个版本，请运行以下命令，假设部署定义文件中的 `rollbackTo` -> `revision` 字段设置为 `0`（也是默认值）：

```
kubectl rollout undo deployment/mysql-deployment
```

部署被回滚，如图 8-35 所示。列出 Pod，你可能看到部分 Pod 仍然未运行，这表明回滚到的修订版本存在错误。

![A436976_1_En_8_Fig35_HTML.jpg](img/A436976_1_En_8_Fig35_HTML.jpg)

**图 8-35.** 回滚部署

要么继续一次回滚一个修订版本并验证该版本是否有效，要么回滚到已知有效的特定修订版本，例如修订版本 4：

```
kubectl rollout undo deployment/mysql-deployment --to-revision=4
```

现在列出 Pod。如图 8-36 所示，所有 Pod 都在运行。

![A436976_1_En_8_Fig36_HTML.jpg](img/A436976_1_En_8_Fig36_HTML.jpg)

**图 8-36.** 回滚到修订版本 4

无需进一步回滚。

### 摘要

在本章中，我们介绍了滚动更新，这是一个有用的特性，因为它允许你更新正在运行的应用程序到更新的镜像或 RC 定义，而不会中断服务。我们使用更新的 RC 定义文件和更新的容器镜像创建了滚动更新。我们还演示了回滚更新。在下一章中，我们将讨论在节点上调度 Pod。

