# ReplicaSet 如何工作？

`ReplicaSet` 对象通过以下方式工作：

1. 读取 `spec.replicas` 字段以了解它应维持多少个稳定运行的 Pod。
2. 读取 `spec.selector` 字段以获取 Pod 选择的标准。
3. 读取 `spec.template` 字段以获取 Pod 规范。每当 `ReplicaSet` 需要创建新的 Pod 时，它都会使用 `spec.template` 字段作为 Pod 规范。

