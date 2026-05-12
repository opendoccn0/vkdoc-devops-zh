# Kubernetes 核心概念

## Pod

一个`Pod`是一组相关的容器，它们部署在同一台主机上。`Pod`中的一个或多个容器被视为单个应用程序。例如，一组 Web 服务器可以分组为一个`Pod`。`Pod`共享相同的环境，并被视为一个单元。分组到`Pod`中的应用程序可以共享卷、IP 空间，并且可以作为单个单元进行扩展。

## Services

`Service`为运行在 Kubernetes 集群中的应用程序提供可发现性。`Service`更像是一个命名的负载均衡器，充当一组容器的接口。你可以创建一个`Service`单元，该单元知道所有后端服务。它充当应用程序的单一访问点。例如，所有 Web 服务器容器可以通过该单一访问点访问应用程序容器。通过这种机制，你可以上下扩展应用程序容器，而访问点保持不变。

## Replication Controllers

所有需要水平扩展的`Pod`都由`ReplicationController`定义。`Pod`在模板中定义，该模板包含复制过程的所有定义。假设一个`Pod`有四个容器的复制条目，并且它部署在一台主机上。如果四个容器中有一个发生故障，`ReplicationController`将创建另一个容器以满足规格要求。如果故障容器重新启动，`ReplicationController`将终止新创建的容器。

## Labels

`Label`是`Pod`的标识因素。`Label`本质上是`Pod`的标签，并以键值对的形式存储在`etcd`中。`Label`选择器用于`Service`（命名的负载均衡器）和复制。要找到一组后端服务器，你可以使用`Pod`的`Label`。

到目前为止，我们已经了解了 Kubernetes 涉及的核心概念。

在下一节中，我们将学习如何启动一个 Kubernetes 集群。

---

