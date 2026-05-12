# 如何将 CRI-O 容器运行时与 Minikube 结合使用？

要使用 `CRI-O` 容器运行时，可以通过以下命令启动 `Minikube`：

```
minikube start --container-runtime cri-o
```

在图 2-10 中，请注意第二处加粗高亮文本；它显示 `Minikube` 已使用 `CRI-O` 作为容器运行时启动 Kubernetes。现在将其与图 2-7 的输出进行比较，后者是以 `Docker` 作为容器运行时启动 Kubernetes。

![](img/606829_1_En_2_Fig10_HTML.jpg)

一个 `minikube` 的输出执行结果，始于以 `CRI-O` 作为容器运行时的 Kubernetes。第一行中启动 `CRI-O` 运行时以及接下来一行中创建 Kubernetes 的部分均已被加粗并高亮显示。

**图 2-10** – 使用 CRI-O 容器运行时成功启动 Minikube 的日志

