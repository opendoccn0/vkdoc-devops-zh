# Kubernetes 中的对象是什么？

在 Kubernetes 中，对象是在集群中创建和存储的实体，用于表示集群的状态。Kubernetes 会持续更新这些对象以反映最新状态。当你创建一个 `Pod`、`Deployment`、`Job` 或 `Namespace` 时，本质上就是在创建 Kubernetes 对象。

你可以通过 Kubernetes API 创建、更新或删除这些对象。回顾一下，`kube-apiserver` 暴露了一个 HTTP API，任何组件或客户端都可以通过该 API 与 API 服务器通信，并使用 Kubernetes API 查询和更新任何对象/实体的状态。

通过使用客户端库，你可以直接在应用程序代码中调用 Kubernetes API。Kubernetes 为所有主流编程语言都提供了客户端库；你可以下载所需的客户端库，并在应用程序中使用它与 Kubernetes 集群的 `kube-apiserver` 组件进行通信。这样一来，你就无需自行实现 API 调用和请求/响应类型了。

