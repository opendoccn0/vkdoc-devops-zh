# ReplicaSet 可以独立于 Deployment 对象使用吗？

是的，从技术上讲，可以独立于 `Deployment` 对象使用 `ReplicaSet`，但这样你只能获得有限的功能集。`Deployment` 在 `ReplicaSet` 的基础上提供了许多额外功能。因此，对于 Pod 编排和运行无状态应用程序，推荐使用 `Deployment` 控制器。

