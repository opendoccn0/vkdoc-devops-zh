# 如何控制 Pod 内容器的重启？

Pod 配置文件中的 `spec.restartPolicy` 字段可用于控制 Pod 内容器的重启行为。该字段有三个可选值。

## Always

重启策略为 `Always` 时，即使容器以退出码 0（即成功完成）终止，Pod 也会始终重启该容器。这也是默认值。

### OnFailure

重启策略为 `OnFailure` 时，只有当容器以非零退出码（表示出现故障）终止时，Pod 才会尝试重启该容器。

## Never

重启策略为 `Never` 时，Pod 永远不会尝试重启容器。

