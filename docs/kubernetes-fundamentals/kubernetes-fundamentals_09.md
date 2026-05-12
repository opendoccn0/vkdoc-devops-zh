# 当 Minikube 找不到任何容器运行时会发生什么？

当你使用 `minikube start` 命令启动 `Minikube` 时，它会选择默认的容器运行时（即默认的 `Minikube` 驱动），如果你的系统上正在运行 `Docker`，它会选择 `Docker`。如果 `Docker` 未运行但启用了 `Hyper-V`，则会使用 `Hyper-V`，最后的驱动或容器运行时选项是 `VirtualBox`。

如果 `Docker` 未运行，且 `Minikube` 无法选择任何容器运行时或虚拟机管理器，它会以错误信息退出，如图 2-9 所示。

![](img/606829_1_En_2_Fig9_HTML.jpg)

一个显示错误的输出执行结果。`Minikube` 无法选择容器运行时或虚拟机管理器，且当前情况中 Docker 未在运行。

**图 2-9** – 无容器运行时错误日志

