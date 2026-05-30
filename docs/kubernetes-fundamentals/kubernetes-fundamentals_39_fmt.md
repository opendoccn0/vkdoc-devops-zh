# 如何列出所有命名空间中的所有部署？

你可以使用 `kubectl get deployments --all-namespaces` 命令列出所有命名空间中的所有部署。

此外，你可以使用 `-n` 标志来指定你想要列出部署的命名空间，如图 4-10 所示。

![](img/606829_1_En_4_Fig10_HTML.jpg)

一个执行日志，指示了部署的名称、就绪数、最新版本数、可用数和存在时间，以及部署系统的名称、就绪数、最新版本数和可用数。两行高亮文本显示为 tilde, forward slash, chapter 4。

图 4-10

展示了基于指定命名空间列出的部署列表的执行日志

*   `kubectl get deployments --all-namespaces`

*   `kubectl get deployments -n=default`

*   `kubectl get deployments -n=kube-system`