# Pod 可以被强制删除吗？

是的，你可以通过执行 `kubectl delete --force` 命令强制删除 Pod。“删除 Pod” 意味着 Kubernetes 集群中该 Pod 对象的条目将被删除。

在 30 秒内，所有删除都被视为优雅地完成，这是默认机制。可以使用 `--grace-period=<seconds>` 选项覆盖此默认值。

