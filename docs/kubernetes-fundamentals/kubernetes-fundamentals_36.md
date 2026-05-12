# Deployment

在本节中，我们将探讨与从应用开发和部署角度来看最重要的对象 —— `Deployment` —— 相关的几个重要问题。

## 什么是 Kubernetes Deployment 工作负载？

在 Kubernetes 中，`Deployment` 是一种工作负载资源，为 Pod 和副本集提供声明式更新。简而言之，`Deployment` 是定义应用程序部署规范的对象。

通过使用 `Deployment` 对象，你可以描述应用程序的期望部署状态，然后在运行时，部署控制器（主节点的一个组件）将确保实际状态与期望状态匹配。

当你首次创建 `Deployment` 对象时，会创建一组新的 Pod 和一个新的 `ReplicaSet`；当你删除 `Deployment` 对象时，所有 Pod 和副本集都会被删除。`Deployment` 直接管理它创建的 `ReplicaSet`。



