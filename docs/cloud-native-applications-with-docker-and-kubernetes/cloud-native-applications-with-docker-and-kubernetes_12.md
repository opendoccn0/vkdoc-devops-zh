# 7. 使用 kubectl 管理 Kubernetes

在本章中，我们将使用第 6 章搭建的 Kubernetes 集群，并学习如何使用 Kubernetes 管理工具 `kubectl` 通过命令行对其进行控制。如需安装此工具的帮助，请参阅附录 B.4。

## 7.1 设置连接

在第 6 章中，你从 Kubernetes 集群下载了一个 Kubeconfig 文件。该文件包含了连接到 Kubernetes 集群所需的所有信息。该文件是一个 YAML 文件，包含如下信息：

*   可用于控制 Kubernetes 集群的 Kubernetes API 服务器的位置
*   Kubernetes 集群用于验证的证书
*   系统的一个用户
*   该用户可用于访问系统的一个令牌

严格来说，Kubeconfig 文件可以包含多种 Kubernetes 集群和用户的信息。因此，Kubeconfig 文件还包含一个“上下文”（contexts）列表，用于定义可用的用户-服务器映射，以及一个“当前上下文”（current context），用于告知 `kubectl` 当前使用哪个映射。你在第 6 章下载的文件只包含一个服务器、一个用户和一个上下文，并将该上下文设置为当前上下文。

有三种方法可以让 `kubectl` 找到你的 Kubeconfig 文件：

1.  每次运行 `kubectl` 时，在命令行中指定 `--kubeconfig=/路径/至/KUBECONFIG`。
2.  将环境变量 `KUBECONFIG` 设置为 Kubeconfig 文件的位置^(¹⁵)。
3.  将 Kubeconfig 文件复制到标准位置，即你的主目录下的 `.kube/config`。

后续给出的命令将假定你选择了选项 2 或选项 3。如果你选择了选项 1，则需要修改命令以引用 Kubeconfig 文件。

要检查你是否已正确下载并配置好所有内容，请执行以下命令：

```
kubectl get nodes
```

该命令应返回在第 6 章中最初创建的物理节点列表。我的输出如下所示：

```
NAME                          STATUS   ROLES    AGE   VERSION
lke56032-87892-623e0e04d72b   Ready       20h   v1.23.6
lke56032-87892-623e0e04dfc4   Ready       20h   v1.23.6
lke56032-87892-623e0e04e7ca   Ready       20h   v1.23.6
```

如果你得到类似的输出且没有错误，则可以继续学习了。



## 7.2 基础 `kubectl` 命令

虽然 `kubectl` 命令管理着集群的许多不同方面，但该命令有一个通用格式，涵盖了其大部分用法。通用格式如下：

```
kubectl COMMAND RESOURCE [NAME-OF-OBJECT] [OPTIONS]
```

在我们的起始示例中，命令是 `kubectl get nodes`。这里，命令是 `get`，资源是 `nodes`。请注意，资源名称不区分大小写，甚至不区分单复数（你可以将资源称为 `node`、`nodes`、`NODES` 或 `NoDeS`）。在 Kubernetes 中，“资源”是同一类型对象的池。Node 资源指的是 Kubernetes 系统中所有的 Node 对象。

此外，资源拥有更短的名称可以替代使用。`node` 的短代码是 `no`。因此，该命令也可以写成 `kubectl get no`。

在前面的例子中，我的其中一个节点名为 `lke56032-87892-623e0e04dfc4`。因此，我可以使用以下命令查询那个特定的节点对象：

```
kubectl get node lke56032-87892-623e0e04dfc4
```

请注意，这返回了与之前相同的数据，因为它使用了相同的命令（`get`）。如果你想要更多数据，可以使用 `describe` 命令：

```
kubectl describe node lke56032-87892-623e0e04dfc4
```

大多数资源都有几个可用的 `kubectl` 命令。这些命令包括：

- **get** 返回该资源中的对象列表。
- **describe** 描述该资源中某个对象的详细信息。
- **create** 在该资源中创建一个对象。
- **set** 通过设置特定值来更新该资源中的一个对象。此命令会在命令后添加一个 `SUBCOMMAND` 参数。
- **edit** 启动一个编辑器，其中包含描述该对象的 YAML 文件供你编辑，并在文件保存且编辑器关闭时更新该对象。
- **delete** 从该资源中移除指定的对象。
- **explain** 获取关于某个资源及其支持的字段的文档。

还有许多其他可用于 `kubectl` 的命令，它们处理各种资源的高度特定操作。例如，`cordon` 命令用于 Node，以告知 Kubernetes 不再将新的 Pod 调度到这个节点。附录 C 包含大量其他命令，但你需要进一步阅读本书才能完全理解它们的用途。^(¹⁶)

所以，在我的例子中，我可以通过输入以下命令来阻止新的 Pod 被调度到其中一个节点：

```
kubectl cordon lke56032-87892-623e0e04dfc4
```

请注意，由于此命令特定于 Node，因此不需要我在命令中指定 `node`，事实上如果你指定了，它还会报错。

## 7.3 动手操作 `kubectl`

通过检索系统中不同资源和对象的信息来玩转你的集群。以下是一些入门命令：

```
kubectl get services
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

然后，你可以使用 `describe` 命令来获取有关返回对象的更多信息。这会给你提供大量信息，多到你可能不知道如何处理，但它能帮助你初步了解我们将在后续章节中讨论的内容。

我们还可以做另一件事，那就是展示 ReplicaSet 对象是如何工作的。请记住，在第 6 章中，我们创建了一个 Deployment，它创建了一个 ReplicaSet，而该 ReplicaSet 又创建了一组相同的 Pod。`kubectl get pods` 命令会显示一个 Pod 列表。使用检索到的其中一个 Pod，输入命令 `kubectl delete pod PODNAME`。这将销毁该 Pod、其容器以及 Pod 的任何其他关联部分。然而，由于该 Pod 是作为期望运行四个 Pod 的 ReplicaSet 的一部分启动的，ReplicaSet 会注意到 Pod 缺失并创建一个新的 Pod。如果你现在运行 `kubectl get pods`，你会发现仍然有四个 Pod，但你删除的那个 Pod 已经被自动替换了。这就是声明式编程的自修复能力在实践中的体现。

## 7.4 使用 `kubectl` 创建另一个 Deployment

现在，让我们创建第二个 Deployment，它与我们在第 6 章中创建的 Deployment 基本相同，但这次是手动使用 `kubectl` 而非通过用户界面创建的。

用户界面在 Kubernetes 中创建了两个对象——一个 Deployment 和一个 Service。还有其他对象，但它们是由 Deployment 创建的——Deployment 创建了一个 ReplicaSet，而该 ReplicaSet 又创建了 Pod。

那么，我们从 Deployment 开始。我们将它命名为 `my-test-deployment`。使用以下命令创建它：

```
kubectl create deployment my-test-deployment \
--image johnnyb61820/simple-web-server \
--replicas=2
```

现在，有两种方法可以创建 Service。有一个专门的命令叫做 `kubectl expose`，它可以一步为 Deployment 创建一个 Service。但是，我们将采用更复杂的方法，手动创建 Service。这样做的原因是，它更能与我们后续章节中最终采用的方法保持一致。

将你的 Deployment 暴露给外界的第一步就是创建 Service。Service 的创建在资源和对象名称之间多了一个参数，即我们想要的 Service 类型。我们不会在这里介绍所有类型的 Service，但我们想要的类型是 `LoadBalancer`，因为这将创建一个外部负载均衡器，我们可以从集群外部访问它。使用以下命令创建 Service：

```
kubectl create service loadbalancer my-test-service --tcp=80:8070
```

这会创建一个外部负载均衡器 Service，它将在端口 80 上监听，并将流量转发到目标 Pod 的端口 8070。但是，目前它不知道*应该*将请求发送到哪些 Pod。运行 `kubectl get services` 会显示外部 IP 地址，但如果你尝试访问它，将会一无所获。

Service 通过 Pod 的标签来找到它们。要查看 Deployment 下 Pod 所使用的标签，请运行 `kubectl describe deployment my-test-deployment`。会有一个名为“Pod Template”的部分，其中显示此 Deployment 创建的 Pod 所使用的标签。在我的例子中，它显示 `app=my-test-deployment`。因此，我们需要通过设置 Service 的标签选择器来告诉我们的 Service 查找该标签：

```
kubectl set selector service my-test-service app=my-test-deployment
```

现在，你就可以通过它的外部 IP 地址访问这个负载均衡器 Service，该 Service 会将请求发送到我们的 Deployment。


好的，作为高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例格式，精确地完成以下英文文本的翻译工作。


## 7.5 访问多个集群

如果你运行了多个 Kubernetes 集群，则需要设置你的环境以便管理它们。当然，你可以为每个命令附加 `--kubeconfig` 选项来指定要访问的集群，但没有人真的想这么做。不过，`KUBECONFIG` 环境变量可以引用多个 Kubeconfig 文件，并使用分隔符进行分隔。在 Linux 和 Mac 上，分隔符是冒号（`:`），而在 Windows 上则是分号（`;`）。本质上，`kubectl` 命令会将这些文件合并成一个文件，并用作你的配置。

你可以使用 `kubectl` 的 `config` 命令来操作你的配置。如果你设置了多个 Kubeconfig 文件，那么可以通过执行 `kubectl config get-contexts` 命令来查看可用的上下文。我有两个设置，它会返回类似下面的输出：

```
CURRENT   NAME           CLUSTER    AUTHINFO         NAMESPACE
lke55986-ctx   lke55986   lke55986-admin   default
*         lke56032-ctx   lke56032   lke56032-admin   default
```

该输出显示了上下文的名称，以及与之关联的集群和用户。星号（`*`）表示我当前正在使用的上下文。

要切换上下文，我只需使用 `use-context` 命令：

```
kubectl config use-context lke55986-ctx
```

现在，当你使用 `kubectl config get-contexts` 时，它将显示另一个上下文是当前上下文。

你可能想知道运行多个集群有多普遍。事实上，这非常普遍。首先，大多数人都会运行独立的分段（staging）和生产（production）集群。此外，你可能在不同的数据中心设置了多个集群。这可以实现高可用性（如果一个数据中心离线），或提供基于地理位置的服务（使用地理位置更近的数据中心来响应请求）。另外，许多组织会将不同的应用程序分离到不同的集群中。

无论如何，即使这是你第一个（也是目前唯一一个）要管理的集群，相信我，你最终也会管理更多的集群！

## 7.6 总结

在本章中，我们学习了以下内容：

- `kubectl` 是用于命令行管理 Kubernetes 集群的工具。
- Kubeconfig 文件包含 Kubernetes 集群的访问信息，`kubectl` 命令依赖该文件来访问集群。
- `kubectl` 命令有一个基本结构，该结构在各种 Kubernetes 资源上基本一致。
- 可以使用 `kubectl` 来创建、列出、描述、修改和删除 Kubernetes 对象。
- 当前用户/集群的组合被称为“上下文”（context），`kubectl` 允许你切换上下文来管理多个集群。

脚注 1 2

