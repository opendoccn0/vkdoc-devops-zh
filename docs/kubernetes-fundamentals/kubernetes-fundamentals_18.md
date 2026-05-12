# Pod 是如何创建或管理的？

Pod 可以独立创建，但如果是独立创建，当 Pod 发生故障时，它们不会自动重建。为了实现自动的 Pod 管理（自动删除和创建），你可以使用 Kubernetes 的工作负载资源，例如：

*   `Deployment` 和 `ReplicaSet`
*   `StatefulSet`
*   `DaemonSet`
*   `Job` 和 `CronJob`

在生产环境中，你几乎不会创建单个 Pod 来运行服务。相反，你会创建一个类似 `Deployment`、`StatefulSet` 或 `DaemonSet` 的工作负载资源来运行服务。

