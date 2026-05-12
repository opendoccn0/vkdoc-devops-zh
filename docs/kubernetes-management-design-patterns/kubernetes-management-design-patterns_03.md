# Kubernetes 架构

一个 Kubernetes 集群包含一个主节点（除非使用了高可用主节点，但默认情况下并非如此）和一个或多个工作节点，每个节点上都安装了 Docker。每个主节点上运行着以下组件：

- `etcd` 用于存储主节点的持久化状态，包括所有配置数据。也可以使用高可用的 `etcd` 集群。
- 一个 API 服务器，用于为 Kubernetes 对象（`pods`、`services`、`replication controllers` 等）提供 Kubernetes REST API。
- 调度器，用于将未分配的 Pod 绑定到节点上。
- 控制器管理器执行所有集群级别的操作，例如创建和更新服务端点、发现、管理和监控节点。`replication controller` 用于在集群中扩缩 Pod。

每个工作节点上运行着以下组件：

- `kubelet` 用于管理 Pod（包括容器）、Docker 镜像和存储卷。`kubelet` 由主节点上的 API 服务器管理。
- `kube-proxy` 是一个网络代理和负载均衡器，用于提供服务。

Kubernetes 架构如图 1 所示。

![A436976_1_En_BookFrontmatter_Fig1_HTML.gif](img/A436976_1_En_BookFrontmatter_Fig1_HTML.gif)

图 1  
Kubernetes 架构

