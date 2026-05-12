# 运行 Minikube 有哪些基本要求？

`Minikube` 可以安装在 Linux、macOS 或 Windows 工作站上。为了充分利用 `Minikube` 的所有功能，本地工作站上应安装 Type-2 虚拟机监控程序或容器运行时，并与 `Minikube` 结合使用。这并不意味着我们必须使用此虚拟机监控程序创建任何带有客户操作系统的虚拟机或容器，因为只要我们工作站上安装了 Type-2 虚拟机监控程序，`Minikube` 就会自行创建所有基础设施。

从技术角度来看，运行 `Minikube` 需要以下条件：

- 具有两个或更多核心的 CPU
- 2GB 可用内存
- 20GB 可用磁盘空间
- 容器运行时或虚拟机管理器，例如 `Docker`、`Hyper-V`、`Podman`、`VirtualBox` 或 `VMware Fusion/Workstation`

## 总结

Google 将 Kubernetes 设计开发为一个内部项目（名为 Borg），该产品于 2015 年与 Linux 基金会合作开源。云原生计算基金会是一个由 Google 与 Linux 基金会合作创建的项目，目前负责管理开源版本的 Kubernetes。

一个典型的 Kubernetes 集群由三个主要组件构成：主节点（或控制平面）、工作节点以及云 API 提供程序。主节点负责所有与集群相关的调度和控制决策，而工作节点负责运行应用程序。每个主节点包含四个主要组件：`kube-apiserver`、`kube-scheduler`、`kube-controller-manager` 和 `etcd`。每个工作节点包含三个主要组件：`kubelet`、`kube-proxy` 和容器运行时。

Kubernetes 中的几乎每个实体都是一个对象，你可以使用 Kubernetes API 创建、更新或删除这些 Kubernetes 对象。几乎每个 Kubernetes 对象都有以下四个顶层字段：`apiVersion`、`kind`、`metadata` 和 `spec`。管理 Kubernetes 中的对象有三种主要技术：指令式命令、指令式对象配置和声明式对象配置。

现在你已了解 Kubernetes 的整体架构和组件，在下一章中，我们将探讨对任何 Kubernetes 集群都至关重要的两个对象：容器和 Pod。



