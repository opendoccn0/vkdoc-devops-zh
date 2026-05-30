# 4. Kubernetes 集群中的高级对象

在上一章深入讨论了 Kubernetes 的两个最基础对象（容器和 Pod）之后，现在我们将开始讨论更高级的 Kubernetes 对象，例如 `Deployment`、`ReplicaSet`、`StatefulSet` 等。

我们将了解什么是工作负载资源及其重要性。然后，我们将开始探索诸如 `DaemonSet` 和 `StatefulSet` 之类的工作负载资源。你将看到 `DaemonSet` 如何确保某个特定的 Pod 始终会在集群中每个现有和新加入的节点上创建。接下来，你将学习什么是 `ReplicaSet`，以及它如何帮助实现 Pod 的自动管理。

最后，我们将从应用程序开发和部署的角度出发，跳转到最重要的 Kubernetes 对象：`Deployment`。我们将回答一系列与 `Deployment` 对象相关的问题。我们将介绍一些与部署相关的最基本需求，例如如何回滚部署、如何重启部署、如何暂停和恢复部署等。接着，我们将看到一些更高级的用例，例如如何扩展现有的部署，以及如何监控进行中的部署的发布过程。我们还将讨论几种 Kubernetes 部署策略及其优缺点。

兴奋吗？让我们开始吧！或者，用 Kubernetes 的术语来说，让我们开始发布（roll out）。

## 工作负载资源

在本节中，我们将讨论什么是工作负载资源以及为什么需要它们。

### 什么是工作负载资源？

在 Kubernetes 中，运行在 Kubernetes 集群中的应用程序被称为工作负载。无论是单组件应用还是多个组件协同工作，每个工作负载都在 Pod 内运行。在 Kubernetes 中，Pod 本身也被视为一种工作负载。

现在，假设运行在某个节点上的 Pod 发生故障，或者整个节点发生故障，这意味着该节点上运行的所有 Pod 都会受到影响。在这种情况下，我们需要让所有 Pod 快速恢复运行，以便应用程序能够继续处理请求。但回想一下，Pod 并不具备自我修复能力，其设计本意是临时的、可抛弃的。所以，这意味着要么需要手动重新创建所有 Pod，要么应该有某种自动化的方式来完成这项工作。这就是工作负载资源发挥作用的地方。工作负载资源提供了自动化的 Pod 管理，这样你就不需要直接与 Pod 打交道了。

### 有哪些内置的工作负载资源？

Kubernetes 中有几个内置的工作负载资源。

- `Deployment` 和 `ReplicaSet`：`Deployment` 用于管理无状态应用程序。`ReplicaSet` 用于维护在任何给定时间运行的一组稳定的 Pod。

- `StatefulSet`：`StatefulSet` 用于运行有状态应用程序。

- `DaemonSet`：`DaemonSet` 用于定义提供节点本地功能的 Pod。

- `Job` 和 `CronJob`：`Job` 用于创建运行直至完成的任务。`Job` 适用于一次性的任务，而 `CronJob` 则用于任务调度。

## DaemonSet 和 StatefulSet

在本节中，我们将讨论两个重要的负载资源：`DaemonSet` 和 `StatefulSet`。`DaemonSet` 允许我们在 Kubernetes 集群中创建的每个节点上运行某个特定的 Pod，而 `StatefulSet` 则允许我们运行和管理有状态应用程序。

### 什么是 DaemonSet？

`DaemonSet`，顾名思义，用于在所有（或部分）节点上运行一个守护进程（即一个 Pod）。一旦你创建了一个 `DaemonSet` 对象并且有新节点加入，`DaemonSet` 对象将确保在该新节点上创建一个新的 Pod。类似地，当节点被移除时，这些守护进程 Pod 也会被移除。如果 `DaemonSet` 对象本身被删除，它创建的所有守护进程 Pod 也将被删除。

`DaemonSet` 可用于处理各种节点管理任务，例如日志收集、集群存储、节点监控等。

### 什么是 DaemonSet 对象？

清单 4-1 展示了一个基本 `DaemonSet` 的规范。

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ha-daemonset
  namespace: default
  labels:
    ktype: ha-daemonset-type
spec:
  selector:
    matchLabels:
      name: ha-daemonset
  template:
    metadata:
      labels:
        name: ha-daemonset
    spec:
      containers:
      - name: ha-daemonset
        image: quay.io/fluentd_elasticsearch/fluentd:v4.0.0
        terminationGracePeriodSeconds: 60
```

**清单 4-1** 一个 DaemonSet 对象

以下是清单 4-1 中提到的字段的详细说明：

- `kind` 字段用于指定它是哪种 Kubernetes 对象，在此例中为 `DaemonSet`。

- `metadata.name` 字段用于指定此 `DaemonSet` 的名称，在此例中为 `ha-daemonset`。

- `metadata.namespace` 字段用于指定此 `DaemonSet` 的命名空间，在此例中为默认命名空间。

- `spec.containers` 字段用于指定此 `DaemonSet` 的容器列表；在此例中，容器将运行 `quay.io/fluentd_elasticsearch/fluentd:v2.1.1` 镜像。

你可以将清单 4-1 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。对象创建完成后，你可以使用 `kubectl get daemonsets` 命令来检查是否已创建两个 `DaemonSet` 对象，如图 4-1 所示。

![](img/606829_1_En_4_Fig1_HTML.jpg)

一个执行日志显示了守护进程集的名称、期望值、当前值、就绪数、最新值和可用状态。第一行和最后一行高亮显示的文本为波浪号、斜杠、第 4 章。

**图 4-1** 显示守护进程集成功创建的执行日志

你可以进一步使用以下命令检查每个集群节点是否有一个 `DaemonSet`（参见图 4-2）：

![](img/606829_1_En_4_Fig2_HTML.jpg)

一个执行日志显示了守护进程集 Pod 的名称、就绪状态、状态、重启次数和存在时间。第一行高亮显示的文本为波浪号、斜杠、第 4 章。

**图 4-2** 显示守护进程集 Pod 的执行日志

- `kubectl get daemonsets`

- `kubectl get pods`

- `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-d`

- `kubectl get nodes`

### 什么是 StatefulSet？

`StatefulSet` 用于运行和管理有状态应用程序。`StatefulSet` 管理 Pod 的部署和扩缩容，并提供有关这些 Pod 的顺序和唯一性的保证。

`StatefulSet` Pod 具有一个唯一标识，该标识由一个序数、一个稳定的网络标识和稳定的存储组成，并且即使 Pod 被重新调度到另一个节点上，此标识也会保留。

以下是关于 `StatefulSet` 删除/扩缩容的两个重要注意事项：

- 如果你删除或缩减 `StatefulSet` 对象，关联的卷不会被删除。

- 当 `StatefulSet` 对象被删除时，其 Pod 的终止没有保证。

### 你能解释一下 StatefulSet 对象吗？

清单 4-2 展示了一个基本 `StatefulSet` 的规范。

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: ha-statefulset
spec:
  selector:
    matchLabels:
      ktype: stateful-set
  replicas: 2
  template:
    metadata:
      labels:
        ktype: stateful-set
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: ha-statefulset-c-1
        image: registry.k8s.io/nginx-slim:0.8
        ports:
        - containerPort: 80
        volumeMounts:
        - name: ha-www-v
          mountPath: /opt/srv/nginx/slim/html
  volumeClaimTemplates:
  - metadata:
      name: ha-www-v
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "standard-rwx"
      resources:
        requests:
          storage: 100Mi
```

**清单 4-2** 一个 `StatefulSet` 对象

以下是清单 4-2 中提到的字段的详细说明：

- `kind` 字段用于指定它是哪种 Kubernetes 对象，在此例中为 `StatefulSet`。
- `metadata.name` 字段用于指定此 `StatefulSet` 的名称，在此例中为 `ha-statefulset`。
- `spec.replicas` 字段用于指定此 `StatefulSet` 将有两个 Pod。
- `spec.volumeClaimTemplates` 字段为此 `StatefulSet` 提供稳定的存储，并且存储挂在 `/opt/srv/nginx/slim/html` 下。

请注意，在清单 4-2 中，`volumeClaimTemplates.spec.storageClassName` 被指定为 `standard-rwx`。此值可能因你的 Kubernetes 集群中定义的存储类而异，因此你需要相应地更改它。此外，你需要确保在集群中拥有挂载存储和添加持久卷声明所需的权限。

你可以使用 `kubectl get storageclass` 命令检查可用存储类名称的列表。

### StatefulSet 与 Deployment 有何不同？

`StatefulSet` 和 `Deployment` 的相似之处在于它们都处理具有相同容器规范的 Pod 的管理。但与 Deployment 不同，`StatefulSet` 为其每个 Pod 维护一个持久标识。由于每个 Pod 都有一个在重新调度时始终保留的持久标识符，因此尽管它们由相同的规范生成，但它们是不可互换的。

`StatefulSet` 管理一组 Pod 的部署和扩缩容，并提供有关这些 Pod 的顺序和唯一性的保证，而 Deployment 则没有。

使用 Kubernetes v1.23，`StatefulSet` 允许你控制根据 `StatefulSet` 规范创建的 `PersistentVolumeClaim` 的删除或保留，而 `Deployment` 则不能。`StatefulSet` 规范具有 `spec.persistentVolumeClaimRetentionPolicy.whenDeleted` 和 `spec.persistentVolumeClaimRetentionPolicy.whenScaled` 字段，允许你控制在删除或缩放 `StatefulSet` 时是否应删除或保留 PVC。这些字段有两个可能的值：`Retain` 和 `Delete`。以下是一个示例：

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: ha-statefulset-pvc
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Delete
  [...]
```

### 如何删除 DaemonSet 和 StatefulSet？

你可以使用 `kubectl delete daemonset <<<<<DAEMON_SET_NAME>>>>>` 命令删除 `DaemonSet`，如图 4-3 所示。

![](img/606829_1_En_4_Fig3_HTML.jpg)

一个执行日志显示了守护进程集 Pod 的名称、期望值、当前值、就绪数、最新值、可用值和节点集。四行文本中高亮显示的文本为波浪号、斜杠、第 4 章。

**图 4-3** 显示守护进程集成功删除的执行日志

你可以使用 `kubectl delete statefulset <<<<<STATEFUL_SET_NAME>>>>>` 命令删除 `StatefulSet` 对象，如图 4-4 所示。

![](img/606829_1_En_4_Fig4_HTML.jpg)

一个执行日志显示了有状态集的名称、就绪状态和存在时间。四行文本中高亮显示的文本为波浪号、斜杠、第 4 章。

**图 4-4** 显示有状态集成功删除的执行日志

### ReplicaSet：提供一组稳定的运行中 Pod

在本节中，我们将深入探讨与一个 Kubernetes 对象相关的几个重要问题，该对象允许我们持续维护一组运行中的 Pod：`ReplicaSet`。