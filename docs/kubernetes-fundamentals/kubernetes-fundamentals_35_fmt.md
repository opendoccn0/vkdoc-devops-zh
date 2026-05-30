# 何时显式使用 ReplicaSet？

你可以创建一组 Pod，然后创建一个 `ReplicaSet` 来选中这些 Pod，以确保始终有稳定数量的运行中 Pod。从技术上讲，这个用例是可行的，但不推荐这样做。`Deployment` 是一个更高级别的概念，它管理 `ReplicaSet`，并为 Pod 提供声明式更新以及许多其他有用的功能。始终建议使用 `Deployment`，而不是直接使用 `ReplicaSet`。