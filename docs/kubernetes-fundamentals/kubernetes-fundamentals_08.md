# 如何检查 Minikube 的运行状态？

如果任何时候遇到与 Kubernetes 集群相关的问题，应立即检查 `Minikube` 是否存在异常。要检查 `Minikube` 的运行状态，可以使用 `minikube status` 命令。图 2-8 显示了命令执行的输出。这里需要重点注意的是，主机、`kubelet` 和 API 服务器都应处于运行状态。

![](img/606829_1_En_2_Fig8_HTML.jpg)

一个命令执行的示例输出。它以 `minikube status`、类型、主机、`kubelet`、API 服务器、kube 配置以及下方的停止选项组成。其中主机、API 服务器和 `kubelet` 均处于运行状态。

**图 2-8** – Minikube 状态检查日志

以下是其他有用的 `Minikube` 命令：

| 命令 | 描述 |
| --- | --- |
| `minikube pause` | 暂停 Kubernetes 实例（对已部署的应用无影响） |
| `minikube unpause` | 恢复已暂停的 Kubernetes 实例 |
| `minikube stop` | 停止 Kubernetes 集群 |
| `minikube delete --all` | 删除 `Minikube` 中运行的所有 Kubernetes 集群 |

