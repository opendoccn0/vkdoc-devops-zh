# 摘要

容器镜像，打个比方来说，就是一个包含运行应用程序所需一切文件的盒子。当你在容器运行时环境中运行一个容器镜像时，就会创建一个容器。容器具有不可变性和无状态性，并且能够实现自我修复。这意味着，如果 Pod 内的某个容器崩溃了，Pod 会尝试重启该容器，但这取决于 Pod 规范中 `spec.restartPolicy` 字段指定的重启策略。

Init 容器和临时容器是两种特殊类型的容器，用于执行不属于主容器的操作。三种常见的多容器 Pod 模式是 Sidecar、Adapter 和 Ambassador。

Pod 是最小、最基础的可部署单元。在一个 Pod 内，你可以运行一个或多个容器，所有容器将共享与该 Pod 关联的网络和存储。因此，同一个 Pod 内的容器可以通过 localhost 相互通信。一个 Pod 可以有五个生命周期阶段：`pending`、`running`、`succeeded`、`failed` 和 `unknown`。有四种 Pod 状况：`PodScheduled`、`ContainersReady`、`Initialized` 和 `Ready`。

你可以使用三种方法来确保某个特定的 Pod 在特定的节点上创建：使用 `PodSpec` 的 `nodeName` 字段，使用 `PodSpec` 的 `nodeSelector` 字段，以及使用亲和性与反亲和性。`PodSpec` 的 `nodeName` 字段和 `nodeSelector` 字段是节点选择的基本方法，而亲和性与反亲和性则是节点选择的高级方法，使用它们可以在非常精细的粒度上实现节点选择。

在深入讨论了容器和 Pod 之后，下一章我们将开始讨论 Kubernetes 工作负载资源。Kubernetes 工作负载资源是更高级别的对象，允许我们为了更好地控制和管理 Pod，以满足高级用例。

