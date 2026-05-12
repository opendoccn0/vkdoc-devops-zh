# 如何使用 Minikube 启动 Kubernetes 集群？

安装 `Minikube` 后，你可以执行 `minikube start [flags]` 命令来启动一个 Kubernetes 集群。这里需要特别注意的是，在 Windows 环境中，如果从普通命令提示符使用 `minikube start` 命令启动 `Minikube`，可能会因权限问题导致失败，因此应始终使用管理员命令提示符来启动。

如果 `Minikube` 能够成功启动本地 Kubernetes 集群，则会输出类似于图 2-7 的日志。请注意第二处加粗高亮文本，其中显示 `Minikube` 已使用 `Docker` 作为容器运行时启动 Kubernetes。

![](img/606829_1_En_2_Fig7_HTML.jpg)

一个示例日志输出，展示了 `minikube` 启动本地 Kubernetes 集群的执行过程。此处第一行的 `minikube`、以 `docker` 作为容器运行时的 Kubernetes，以及其余行中 `minikube` 集群的最终配置均已加粗并高亮显示。

**图 2-7** – 使用 Docker 容器运行时成功启动 Minikube 的日志

启动 `Minikube` 后，你可以执行 `minikube dashboard` 命令，该命令会打印仪表板运行时的 URL。你可以打开该 URL 来访问仪表板。

