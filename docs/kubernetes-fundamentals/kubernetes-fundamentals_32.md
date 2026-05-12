# 哪个 Kubernetes 对象会创建 ReplicaSet？

`ReplicaSet` 由 `Deployment` 对象创建。如果你启动一个 Pod 然后为其暴露一个服务，你不会得到任何 `ReplicaSet`。

`Deployment` 允许你创建、更新、回滚和扩缩 Pod，这都要归功于 `ReplicaSet`。例如，当执行滚动升级时，部署控制器会创建第二个 `ReplicaSet`，然后该 `ReplicaSet` 会增加更多的 Pod，同时第一个 `ReplicaSet` 中的 Pod 数量会持续减少，直至变为 0。

