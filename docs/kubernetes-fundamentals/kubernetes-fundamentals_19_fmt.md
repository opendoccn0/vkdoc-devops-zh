# 什么是静态 Pod？

静态 Pod 是 Kubernetes 内部的 Pod；因此应用程序不会使用静态 Pod。它们被 Kubernetes 用于引导 Kubernetes 内部的服务。静态 Pod 也可用于引导主节点。

静态 Pod 被调度到工作节点上，并且该工作节点的 `kubelet` 组件会持续监控它们。如果它们出现故障，`kubelet` 会重启它们。

## 静态 Pod 与普通 Pod 有何不同？

与普通 Pod 不同，静态 Pod 不受主节点控制。静态 Pod 由工作节点的 `kubelet` 控制。

与普通 Pod 不同，静态 Pod 不支持临时容器。