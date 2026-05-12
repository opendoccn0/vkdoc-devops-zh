# ReplicaSet 是自愈的吗？

`ReplicaSet` 本身不具备自愈能力。因此，如果某个 `ReplicaSet` 被删除，Kubernetes 不会自动创建一个新的 `ReplicaSet`。但 `ReplicaSet` 确保 Pod 具有自愈能力。因此，每当 `Deployment` 的 Pod 被删除时，`ReplicaSet` 将确保创建另一个 Pod。

