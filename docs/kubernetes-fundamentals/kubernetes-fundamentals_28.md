# 如何列出所有命名空间中的所有 ReplicaSet？

你可以使用 `kubectl get replicaset –all-namespaces` 命令列出所有命名空间中的所有 `ReplicaSet`。

你可以使用 `kubectl get replicaset -n=default` 命令列出特定命名空间中的 `ReplicaSet`，如图 4-7 所示。

![](img/606829_1_En_4_Fig7_HTML.jpg)

执行日志显示了副本集的名称、期望数、当前数、就绪数和存在时间。

**图 4-7** 执行日志，展示了特定命名空间中的 ReplicaSet

