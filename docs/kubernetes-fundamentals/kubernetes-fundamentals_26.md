# 什么是 ReplicaSet，它的用途是什么？

`ReplicaSet` 对象用于根据 `PodSpec` 规范维持稳定数量的运行中 Pod。`ReplicaSet` 保证指定数量的运行中 Pod 的可用性。

`ReplicaSet` 取代了复制控制器，后者在 Kubernetes 中用于实现相同的目的。

