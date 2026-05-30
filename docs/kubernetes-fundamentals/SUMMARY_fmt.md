
# Kubernetes 基础指南

## 序言

## 应用设计与部署在过去数十年间的演进历程，涵盖虚拟化、虚拟机监控器、分布式计算、容器化、微服务架构等相关技术

## 1. 欢迎来到容器的世界！

## 2. Kubernetes 深度探索

### Kubernetes 中的对象是什么？

### Kubernetes 对象有哪些重要元素？

### Minikube 支持哪些驱动？

### 如何使用 Minikube 启动 Kubernetes 集群？

### 如何检查 Minikube 的运行状态？

### 当 Minikube 找不到任何容器运行时会发生什么？

### 如何将 CRI-O 容器运行时与 Minikube 结合使用？

### 运行 Minikube 有哪些基本要求？

## 3. Kubernetes 集群中的基本对象

### 是否建议在 Pod 中运行多个容器？

### 如何控制 Pod 内容器的重启？

### 如何列出所有命名空间中的 Pod？

### 什么是 Pod 网络？

### 在同一个 Pod 内，容器可以共享 Pod 的存储卷吗？

### Pod 是如何创建或管理的？

### 什么是静态 Pod？

### 当节点宕机时，Pod 会发生什么？同一个 Pod 能否被重新调度到另一个节点？

### 终止的 Pod 会发生什么？

### Pod 可以被强制删除吗？

### Kubernetes 中的亲和性和反亲和性是什么？

### 摘要

## 4. Kubernetes 集群中的高级对象

### 什么是 ReplicaSet，它的用途是什么？

### 什么是 ReplicaSet 对象？

### 如何列出所有命名空间中的所有 ReplicaSet？

### 如何删除 ReplicaSet？

### ReplicaSet 如何工作？

### ReplicaSet 是自愈的吗？

### 哪个 Kubernetes 对象会创建 ReplicaSet？

### 是否需要显式创建 ReplicaSet？

### ReplicaSet 可以独立于 Deployment 对象使用吗？

### 何时显式使用 ReplicaSet？

### Deployment

### 你能解释部署规范的几个要素吗？

### 你能解释一个简单的 Deployment 对象吗？

### 如何列出所有命名空间中的所有部署？

### 如何删除一个部署？

### 每次创建部署时是否都会创建一个新的 ReplicaSet？

## 5. 对安全 Kubernetes 集群至关重要的对象

### 什么是对象名称和对象 UID？

### 标签

### 标签选择器

### 如何创建带标签的对象并演示基于标签的对象选择？

### Kubernetes 中的身份认证是如何工作的？

### 概述

## 6. Kubernetes 网络

## 7. Kubernetes 存储系统

### Kubernetes 中的卷是什么，为什么需要它？

### 什么是临时卷类型？

### 什么是 PersistentVolume 和 PersistentVolumeClaim 对象？

## 8. 高效管理你的 Kubernetes 集群

### Kubernetes 中的就绪探针与资源管理

### 什么是 Kubernetes 中的计算资源基本单位？

### 摘要

## 9. Docker 概述与 Kubernetes 最佳实践

### 什么是 .dockerignore 文件？

### 什么是 Docker 镜像？

### Docker 中的层是什么？

### Docker 镜像中何时会创建新层？

### 来自同一镜像的两个容器的数据大小相同吗？

### Docker 镜像和 Docker 容器之间有什么区别？

### 理解 Docker 中的核心技术

## 10. kubectl：命令行工具

### 网络命令



- [存储命令](kubernetes-fundamentals_68.md)
- [节点命令](kubernetes-fundamentals_69.md)
- [索引](kubernetes-fundamentals_70.md)
