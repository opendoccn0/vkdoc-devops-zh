# 节点命令

以下命令用于列出所有节点。请回想一下，节点不是命名空间资源，因此使用 `--all-namespaces` 或 `--namespace=kube-system` 子句不会产生任何效果。

```
kubectl get nodes
kubectl get node
```

以下命令用于显示名为 `ha-node` 的节点的详细信息：

```
kubectl describe node ha-node
```

以下命令用于显示名为 `ha-node` 的节点的资源使用情况：

```
kubectl top node ha-node
```

以下命令用于将名为 `ha-node` 的节点标记为不可调度，以防止在该节点上调度任何 pod：

```
kubectl cordon ha-node
```

以下命令用于将名为 `ha-node` 的节点标记为不可调度，以防止在该节点上调度任何 pod，并驱逐该节点上正在运行的任何 pod。请注意 `cordon` 命令和 `drain` 命令之间的重要区别。`drain` 命令会额外驱逐节点上正在运行的任何 pod。

```
kubectl drain ha-node
```

以下命令用于将名为 `ha-node` 的节点标记为可调度，允许 Kubernetes 控制器再次在该节点上调度 pod：

```
kubectl uncordon ha-node
```

以下命令用于向名为 `ha-node` 的节点添加污点：

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
```

以下命令用于移除名为 `ha-node` 的节点上的污点：

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule-
```

以下命令用于删除名为 `ha-node` 的节点：

```
kubectl delete node ha-node
```

## 总结

Kubernetes 命令行工具（`kubectl`）是 Kubernetes 集群的命令行界面。`kubectl` 用于管理集群资源并在集群中执行操作。

为了向主节点发起 API 调用，`kubectl` 需要集群信息。`kubectl` 通过 `<<<HOME_DIRECTORY>>>/.kube/config` 文件查找集群信息。这通常被称为 `kubeconfig` 文件。一个 `kubeconfig` 文件包含集群、用户和上下文信息。

`kubectl` 命令的一般语法如下：

```
kubectl [COMMAND] [TYPE] [NAME] [FLAGS]
```

要创建 Kubernetes 资源，请使用 `kubectl create` 命令。

要创建或应用 Kubernetes 资源的配置，请使用 `kubectl apply` 命令。

要获取 Kubernetes 资源，请使用 `kubectl get` 命令。

要描述 Kubernetes 资源，请使用 `kubectl describe` 命令。

要删除 Kubernetes 资源，请使用 `kubectl delete` 命令。

至此，我们完成了 Kubernetes 的学习之旅。希望您像我享受写作过程一样享受阅读过程。并且我希望这并不是终点，而是一个开始，我们将会通过另一本书或另一种形式再次相遇。

在完成本书之前，我想分享一个小技巧：我始终尝试从官方文档或已出版的书籍中学习，因为每本已出版的书都经过了严格的审校流程，并且始终由一个或多个技术审阅者进行同行评审，以确保提供尽可能准确的内容。由于个人博客经常包含未经审阅的材料，因此所写内容的准确与否总是各占一半机会。我在职业生涯早期就吸取了这个教训，当时我经常参考很多个人博客文章，但后来，在很多情况下，我意识到我最终学到的东西并非事实，而是个人的观点或理解。因此，我建议大家阅读已出版的书籍或查阅官方文档，例如 Kubernetes 相关的 `kubernetes.io/docs`、`cloud.google.com/kubernetes-engine/docs`，Java 相关的 `docs.oracle.com/javase/tutorial/java/` 等等。

我以一句《薄伽梵歌》的引言开启了本书，它说我们只有行动的权利，而从不拥有行动成果的权利，因此我们应当时刻尽力而为，而不执着于结果。我想用高中篮球教练蒂姆·诺特克的一句话来结束本书：“当天赋不努力时，努力会战胜天赋。” 所以，不要担心你生来是否天赋异禀；只需诚实地付出你的最大努力，因为没有什么可以替代勤奋。