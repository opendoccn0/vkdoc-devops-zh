# 调度 Pod

当你希望将一个 Pod 运行到 Kubernetes 集群中时，通常不需要指定该 Pod 要运行在哪个节点上。这是 Kubernetes 调度器的职责，由它来决定 Pod 将运行在哪个节点上。

Pod 规范中包含一个 `nodeName` 字段，用于指示 Pod 被调度到哪个节点上。

调度器会持续监控 Pod；当它发现一个 Pod 的 `nodeName` 字段为空时，调度器会确定调度该 Pod 的最佳节点，然后修改 Pod 规范，将选定的节点写入 `nodeName` 字段。

与此同时，分配给特定节点的 `kubelet` 组件也会监控 Pod；当一个带有 `nodeName` 标记的 Pod 与某个 `kubelet` 的节点匹配时，该 Pod 就会分配给这个 `kubelet`，由它将其部署到自己的节点上。

### 使用标签选择器将 Pod 调度到特定节点

Pod 规范中包含一个 `nodeSelector` 字段，它是一个键值对映射。

设置该字段后，Pod 只能部署在拥有该映射中每一对键值作为标签的节点上。

典型的用法是：节点拥有一些指示特定属性的标签；当你希望将一个 Pod 部署到具有特定属性的节点上时，就在 Pod 的 `nodeSelector` 字段中添加相应的标签。

© Philippe Martin 2021

P. Martin, *Kubernetes*, [`doi.org/10.1007/978-1-4842-6494-2_9`](https://doi.org/10.1007/978-1-4842-6494-2_9#DOI)

#### 向节点添加标签

第一步是向节点添加标签。假设你有四个节点，其中两个有 SSD 磁盘，两个有 HDD 磁盘。你可以使用以下命令为节点添加标签：

```
$ kubectl label node worker-0 disk=ssd
node/worker-0 labeled
$ kubectl label node worker-1 disk=ssd
node/worker-1 labeled
$ kubectl label node worker-2 disk=hdd
node/worker-2 labeled
$ kubectl label node worker-3 disk=hdd
node/worker-3 labeled
```

在这些节点中，有两个提供了 GPU 单元。让我们为它们添加标签：

```
$ kubectl label node worker-0 compute=gpu
node/worker-0 labeled
$ kubectl label node worker-2 compute=gpu
node/worker-1 labeled
```

#### 向 Pod 添加节点选择器

想象一下，你要部署一个需要 SSD 磁盘的 Pod。你可以创建此 Deployment。该 Pod 将被调度到 `worker-0` 和 `worker-1` 上：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      nodeSelector:
        disk: ssd
      containers:
        - image: nginx
          name: nginx
```

现在，如果 Pod 需要 SSD 磁盘 **和** GPU 单元，你可以创建此 Deployment。该 Pod 将仅能被调度到 `worker-0` 上：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      nodeSelector:
        disk: ssd
        compute: gpu
      containers:
        - image: nginx
          name: nginx
```

### 手动调度

请记住，Kubernetes 调度器会寻找 `nodeName` 为空的 Pod，而 `kubelet` 组件会寻找 `nodeName` 与其关联节点名称匹配的 Pod。

如果你创建一个 Pod 并在其规范中自行指定了 `nodeName`，调度器将永远不会注意到它，而相关联的 `kubelet` 会立即接管它。其效果是，该 Pod 将在没有调度器帮助的情况下，被调度到指定的节点上。

### DaemonSet

`DaemonSet` Kubernetes 资源确保所有（或指定子集中的）节点都运行一个给定 Pod 的副本。

`DaemonSet` 的典型用途是在集群的每个节点上部署守护进程（例如存储守护进程、日志守护进程、监控守护进程）。

由于这种特殊性，由 `DaemonSet` 创建的 Pod 并非由 Kubernetes 调度器调度，而是由 `DaemonSet` 控制器本身调度。

`DaemonSet` 的规范与 `Deployment` 规范类似，但有以下几点不同：

- `DaemonSet` 的规范不包含 `replicas` 字段，因为该数量由所选节点的数量决定。
- `Deployment` 中的 `strategy` 字段被 `DaemonSet` 中的 `updateStrategy` 字段替代。
- `DaemonSet` 规范中缺少 `progressDeadlineSeconds` 和 `paused` 字段。



