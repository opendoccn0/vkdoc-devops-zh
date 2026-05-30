# 2. Kubernetes 深度探索

在上一章建立了容器化概念的坚实基础之后，在本章中，我们将开启我们的`Kubernetes`之旅。我们将首先回顾`Kubernetes`的历史，包括谁开发和设计了`Kubernetes`。我们还将了解 Linux 基金会和`云原生计算基金会 (CNCF)`在`Kubernetes`发展中所扮演的角色。

在梳理完`Kubernetes`的历史背景后，我们将讨论`Kubernetes`的架构。你将了解`Kubernetes`是什么，更重要的是，了解`Kubernetes`不是什么。我们将探索`Kubernetes`架构的两个主要组件：主节点和工作节点。我们还将探索这两个主要组件的几个组成部分。我们将详细了解每个组件的用途以及它们之间如何进行通信。

接下来，我们将触及一个重要主题：`Kubernetes`中的对象管理和垃圾回收。在`Kubernetes`中，几乎每个实体都是一个对象，因此理解对象如何被管理和垃圾回收非常重要。

最后，我们将介绍与`Kubernetes`安装相关的一些关键概念以及几个可用于安装`Kubernetes`的工具。

### Kubernetes 的历史

在本节中，我们将回顾`Kubernetes`的历史，并了解 Linux 基金会和`云原生计算基金会`在`Kubernetes`发展中所扮演的角色。

### Kubernetes 是如何诞生的？

`Kubernetes` 的起源可以追溯并深受谷歌的秘密容器管理系统 `Borg` 的启发。数十年来，谷歌在其强大的在线服务（如谷歌搜索、Gmail 和 YouTube）上运行着 `Borg`。

据 `Kubernetes` 联合创始人 Craig McLuckie 所述，`Kubernetes` 的历程始于 2013 年夏天，当时他向 Urs Hölzle 提出了一个开源容器管理系统的构想。虽然当时进展并不顺利，但好的想法最终在谷歌胜出了，后来这个开源容器管理系统的构想催生了 `Kubernetes`。最初，该项目被命名为 `Seven of Nine`，但后来改名为 `Kubernetes`。

**冷知识**

`Kubernetes` 的 logo 保留了七个边，以此向最初的名字致敬。

`Kubernetes` 从 `Borg` 直接继承了四个核心特性：

*   **Pod**：`Pod` 是任何容器管理系统中的基本调度单元。一个 `Pod` 用于运行一个或多个容器，属于同一个 `Pod` 的容器将始终被调度到同一台机器上。

*   **Services**：`Kubernetes` 服务用于将运行在一组 Pod 上的应用以网络服务的形式暴露出来。`Borg` 和 `Kubernetes` 等容器管理系统使用服务概念进行命名和负载均衡。

*   **Labels**：在 `Borg` 和 `Kubernetes` 这类容器管理系统中，标签用于组织/隔离一组对象，而标签选择器则根据指定的标签来选择对象。

*   **IP-per-pod**：`Borg` 和 `Kubernetes` 都基于 IP-per-pod 网络模型。在此模型中，每个 `Pod` 都有一个唯一的 IP 地址，该地址从其节点的 Pod CIDR 范围内分配，在同一 `Pod` 内，所有容器共享同一个 IP 地址。

`Borg`（实际上 `Kubernetes` 也是如此）旨在提供三个主要优势。

*   向用户隐藏所有资源管理和故障处理细节，使用户能够完全专注于他们的主要任务，即应用程序开发。

*   高可靠地运行其上运行的应用程序，并保证高可用性。

*   支持在成百上千台机器上运行工作负载。

在 `Borg` 和 `Kubernetes` 之间，谷歌设计并实现了另一个名为 `Omega` 的容器管理系统。`Omega` 的创建是为了增强和改进 `Borg` 的架构与设计。因此，谷歌设计了三个容器管理系统：`Borg`、`Omega` 和 `Kubernetes`。谷歌将 `Borg` 和 `Omega` 保留为内部系统，同时将 `Kubernetes` 开源。

### 什么是 Linux 基金会？

Linux 基金会是一个成立于 2000 年的组织，由自由标准组织和开源开发实验室合并而成。

2015 年 4 月，谷歌向世界介绍了 `Borg`。Linux 基金会与谷歌合作创建了一个名为云原生计算基金会（CNCF）的项目，并发布了 `Kubernetes v1.0`，随后该项目成为 CNCF 的一部分。

### 什么是云原生计算基金会？

云原生计算基金会（CNCF）是谷歌与 Linux 基金会合作创建的一个项目，旨在开源 `Kubernetes`，并组建一个专门的团队，致力于推动容器化技术（如微服务、容器、容器编排系统和云应用）的发展。

CNCF 托管着许多云原生项目，并为这些开源项目提供所有必需的资源。CNCF 将项目分为四个类别。

*   **毕业（Graduated）**：被认为是稳定且在生产环境中广泛采用的项目。

*   **孵化（Incubating）**：已成功用于生产环境，但用户数量较少的项目。

*   **沙箱（Sandbox）**：处于实验或研发阶段的项目。

*   **归档（Archived）**：已停止活跃并达到生命周期终点的项目。

`Kubernetes` 于 2016 年 3 月 10 日被 CNCF 接纳，目前处于`毕业（Graduated）`项目成熟度级别。

## Kubernetes 架构

在本节中，我们将探讨 `Kubernetes` 的架构。我们将了解 `Kubernetes` 的重要特性，并理解 `Kubernetes` 不是什么。

### Kubernetes 的架构是什么？

当你部署 `Kubernetes` 时，你会得到一个 `Kubernetes` 集群——就是这么简单！一个 `Kubernetes` 集群通常包含一个或多个主节点以及一个或多个工作节点。每个 `Kubernetes` 集群必须至少有一个工作节点。

图 2-1 展示了一个典型的 `Kubernetes` 集群，突出了三个主要组件：主节点（也称为*控制平面*）、工作节点和云 API 提供者。主节点是所有集群管理和执行决策的所在地；它可以被视为 `Kubernetes` 集群的大脑。工作节点是创建和运行 Pod 的地方，而 `Pod` 是运行你应用程序的 `Kubernetes` 组件。主节点负责管理工作节点。

`![](img/606829_1_En_2_Fig1_HTML.jpg)`

`Kubernetes` 集群概览。从主节点开始，包括 `kube-scheduler`、`kube-controller-manager`、`kube-apiserver` 和 cloud controller，然后是工作节点，包括 `kube-proxy` 和 `kubelet`，最后连接到云 API 提供者。

**图 2-1** – Kubernetes 架构

从生产环境的角度来看，应该跨多个故障域运行一个以上的主节点，以提供容错和高可用性。然而，从技术角度来看，一个 `Kubernetes` 集群也可以只有一个主节点。

### Kubernetes 的关键特性是什么？

`Kubernetes` 有许多特性和优势，如图 2-2 所示。

`![](img/606829_1_En_2_Fig2_HTML.jpg)`

`Kubernetes` 特性概览。包括自动上线与回滚、水平扩展、密钥与配置管理、自我修复、服务发现与负载均衡、自动装箱、批处理执行和存储编排。

**图 2-2** – Kubernetes 特性

关键特性如下：

*   **自动上线与回滚**：`Kubernetes` 通过迭代方式推出配置或代码变更，同时确保应用程序的健康状态良好，并且不会同时杀死所有应用程序实例。如果出现问题，`Kubernetes` 会自动回滚变更。

*   **自我修复**：`Kubernetes` 尝试自我修复容器和 Pod。`Kubernetes` 会尝试重启已失败的容器；在节点宕机时尝试替换并重新调度 Pod；并自动关闭不响应已配置健康检查的容器和 Pod。

*   **自动装箱**：容器会根据其特定的计算资源需求自动放置，而不会造成应用程序中断。

*   **水平扩展**：你可以使用简单的命令或 GUI 点击手动扩展应用程序，也可以根据 CPU 使用率自动扩展。

*   **批处理执行**：`Kubernetes` 使用 `Kubernetes` Job 或 `CronJob` 提供批处理执行能力。

*   **密钥与配置管理**：`Kubernetes` 提供 `Secret` 和 `ConfigMap` 对象来管理你的机密和非机密数据。

*   **负载均衡与服务发现**：`Kubernetes` 为每个 Pod 分配其自己的 IP 地址，并提供一个统一的 DNS 名称，以便可以使用同一个 DNS 名称访问一组 Pod。这满足了负载均衡和服务发现的需求。

*   **存储编排**：`Kubernetes` 使你能够挂载你选择的存储系统。

### Kubernetes 不是什么？

理解 Kubernetes 是什么固然重要，但理解它不是什么同样关键。以下几点澄清了主要的误解：

- Kubernetes 不是针对特定编程语言或技术的运行时。Kubernetes 允许运行任何类型的应用程序，只要它能运行在容器内。

- Kubernetes 不是源代码构建和部署工具。人们通常误以为 Kubernetes 也能构建和部署源代码，但这是错误的。

- Kubernetes 不提供运行应用程序所需的中件间服务，例如数据库、消息队列（MQ）、内存缓存等。你可以在 Kubernetes 集群上运行 MQ 或 Redis 这类内存缓存，但 Kubernetes 本身并不提供它们；你必须自己实现。

- Kubernetes 不提供用于部署源代码或构建应用程序的 CI/CD 管道。

- Kubernetes 既不是基础设施即服务（IaaS），也不是平台即服务（PaaS），这与普遍看法相左。

归根结底，Kubernetes 不仅仅是一个编排系统；它的功能远不止于此。事实上，Kubernetes 消除了对任何形式编排的必要。严格来说，编排过程定义了一个从 A 到 D 的工作流程（A 到 B，接着 B 到 C，再接着 C 到 D）。但 Kubernetes 并不定义这样僵化的流程；它只是试图将集群的现有状态调节到期望状态，该状态通过 Kubernetes 模板/规范指定。

## 主节点（控制平面）

图 2-3 展示了主节点的简化视图及其关键交互。`kube-apiserver` 组件是控制平面（或主节点）的关键组件，负责其内部和外部的所有交互。

> **注：** *主节点* 也称为 *控制平面*，这两个术语可以互换使用。

Kubernetes 集群运行在物理或虚拟环境之上。

![](img/606829_1_En_2_Fig3_HTML.jpg)

*Kubernetes 集群概览。主节点包括 `kube-scheduler`、`kube-controller-manager`、`kube-apiserver` 和 `cloud-controller-manager`，其后是工作节点，包括外部客户端、云提供商 API 以及底层基础设施。*

**图 2-3** — 主节点组件

### 主节点做什么？

主节点组件负责做出与集群相关的调度和控制决策。简单来说，主节点管理整个 Kubernetes 集群，包括所有工作节点。

以下是主节点所做工作的几个示例：

- 假设需要调度一个 Pod；该调度决策由主节点组件做出。

- 假设一个 Pod 被定义为有三个副本，但其中一个 Pod 宕机了。主节点组件会确保创建一个新副本，以满足三个副本的规范。

### 主节点有哪些不同组件？

以下是主节点（或控制平面）的关键组件：

- API 服务器（`kube-apiserver`）

- 调度器（`kube-scheduler`）

- 控制器管理器（`kube-controller-manager`）

- 数据存储（`etcd`）

### 什么是 API 服务器（`kube-apiserver`）？

`kube-apiserver` 组件实现并暴露 Kubernetes API，验证和配置 API 对象的数据，并为所有通过 Kubernetes REST API 发出的调用提供入口点。所有请求——无论是来自工作节点还是其他渠道——都指向 `kube-apiserver`。它可以被视为 Kubernetes 主节点的前端。

`kube-apiserver` 暴露一个 HTTP API，任何组件或客户端都可以通过该 API 与 API 服务器通信。`kubectl` 或 `kubeadm` 命令行界面执行的大多数操作都使用此 Kubernetes API。也可以使用 REST 调用来访问 Kubernetes API。

`kube-apiserver` 是控制平面中唯一与工作节点交互的组件。

`kube-apiserver` 组件可以水平扩展，允许你部署多个 `kube-apiserver` 实例，并在它们之间负载均衡传入的流量。

### 什么是调度器（`kube-scheduler`）？

`kube-scheduler` 组件包含所有调度算法，并为 Kubernetes 集群做出所有与调度相关的决策。每当有新的 Pod 或节点请求到达时，`kube-scheduler` 会检查集群的当前状态，验证是否有任何限制被突破等，并据此做出调度决策。

> **注：** `kube-scheduler` 组件不会启动 Pod；它只会选择最合适的节点来运行 Pod，并将该节点的名称写入 Pod 对象。拉取镜像、创建容器、启动容器等操作是由工作节点的 `kubelet` 组件完成的。

### 什么是控制器管理器（`kube-controller-manager`）？

控制器管理器运行进程和控制器，以调节 Kubernetes 集群的状态。这些是持续的监控循环，将集群的现有状态与指定状态进行比较；如果检测到任何不匹配，就会采取纠正措施。

例如，假设一个节点因任何原因宕机。`kube-controller-manager` 组件会检测到这一故障，并通过将运行在该故障节点上的 Pod 重新调度到健康节点上来做出响应。

以下是 `kube-controller-manager` 的几种类型：

- **节点控制器**：负责监控并响应节点故障的监控循环。

- **作业控制器**：负责监控 `Job` 和 `CronJob` 对象。

- **端点切片控制器**：负责管理 `EndpointSlice`。

- **服务账户控制器**：负责管理命名空间内的 `ServiceAccounts`。

### 什么是 `etcd`？

`etcd` 是一个分布式键值存储，用于存储和管理任何分布式系统运行所需的所有关键数据。Kubernetes 是 `etcd` 最流行的用例之一；在 Kubernetes 中，`etcd` 用于存储和管理配置数据以及与 Kubernetes 集群状态相关的数据。

请注意，`etcd` 不用于存储任何类型的客户端应用程序数据。

### 什么是 `cloud-controller-manager`？

`cloud-controller-manager` 组件允许你管理云提供商的 API。但是，如果你没有在云基础设施上运行 Kubernetes 集群，则可能不需要此组件。虽然 `kube-controller-manager` 运行管理并调节核心 Kubernetes 资源的控制器，但 `cloud-controller-manager` 运行管理并调节云提供商资源的控制器。例如，如果你想使用云提供商的负载均衡器或持久化存储，则会通过 `cloud-controller-manager` 组件进行配置和管理。

`cloud-controller-manager` 组件是作为 Kubernetes v1.6 的一部分加入 Kubernetes 架构的。在此之前，其功能是 `kube-controller-manager` 的一部分。引入这种分离是为了将核心 Kubernetes 设计与代码与云提供商解耦。

### 主节点和工作节点可以运行在同一台机器上吗？

从技术上讲，将主节点和工作节点运行在同一台机器上是可能的，但不推荐这样做。最佳实践是将主节点与工作节点分开部署在不同的机器上。在生产环境中，最好使用多台机器来运行主节点。

## 工作节点

Kubernetes 集群中的工作节点负责运行容器化应用程序。图 2-4 展示了工作节点的所有组件及其关键交互。

![](img/606829_1_En_2_Fig4_HTML.jpg)

工作节点概览。工作节点的组件包括 `kube-proxy`、`kubelet` 和容器运行时。主节点与工作节点之间以双箭头标示。

图 2-4

工作节点组件

### 工作节点包含哪些组件？

Kubernetes 集群中的每个工作节点都必须运行以下三个服务：

- 节点代理（`kubelet`）

- 节点代理（`kube-proxy`）

- 容器运行时

### 节点代理 kubelet 是什么？

`kubelet` 是运行在 Kubernetes 集群每个工作节点上的主要节点代理。该节点代理负责实现 `kube-apiserver` 与工作节点之间的接口交互。同时，`kubelet` 节点代理还负责管理 Pod 的相关需求，例如挂载卷、启动容器以及上报状态。

`PodSpec`（一个描述 Pod 规范的 JSON 或 YAML 对象）是 `kubelet` 依赖的工作对象。`kube-apiserver` 将 Pod 规范发送给 `kubelet`，然后由 `kubelet` 负责确保所有容器都按照该 Pod 规范中定义的要求运行。`kubelet` 还会向 API 服务器注册该节点。

如下方输出所示，正是工作节点的 `kubelet` 组件负责拉取镜像（从镜像仓库或本地系统预下载的镜像中拉取）、创建容器以及启动容器。请注意，`kubelet` 不管理非 Kubernetes 创建的容器。

```
类型      原因     时间       来自                   消息

Normal    Pulled   45s       kubelet                容器镜像 "nginx:1.10.1" 已存在于机器上
Normal    Created  45s       kubelet                已创建容器 ha-nginx-c-1
Normal    Started  44s       kubelet                已启动容器 ha-nginx-c-1
```

### 节点代理 `kube-proxy` 是什么？

每个工作节点都运行着一个名为 `kube-proxy` 的网络代理，它负责工作节点上所有与网络相关的事务。`kube-proxy` 负责维护所有网络相关的规则，并利用这些规则实现集群内部和外部的 Pod 通信。

### 容器运行时是什么？

简单来说，容器运行时是一种能够根据容器镜像创建和运行容器的软件组件。可以把容器运行时理解为操作系统级虚拟化。

Kubernetes 本身不是容器运行时，而是一个容器编排器；因此，Kubernetes 需要底层的容器运行时来管理容器的生命周期。Kubernetes 支持多种容器运行时，例如：

- Docker：首个容器运行时，于 2013 年发布
- `containerd`：一个健壮的容器运行时
- `CRI-O`：一个轻量级的容器运行时

### 容器运行时接口是什么？

容器运行时接口（`CRI`）用于接入多种不同的容器运行时，而无需重新构建容器软件。每个工作节点都需要一个可用的容器运行时，而 `CRI` 就是 `kubelet` 与符合 OCI 标准的容器运行时之间的通信接口。`CRI` 由 gRPC API、库和缓冲区组成，用以实现该通信接口。

`CRI` 是在 Kubernetes v1.5 版本中引入的，目的是将 Kubernetes 的核心设计与底层容器运行时解耦。在 v1.5 版本之前，Docker 和 rkt 等容器运行时是直接集成到 Kubernetes 设计中的。但从 v1.5 开始，情况发生了变化，现在任何符合 OCI 标准的容器运行时都可以与 Kubernetes 配合使用。

`kubelet` 与一个 CRI shim 进行通信，而不同的容器运行时可以有不同的 CRI shim。例如，为了集成 Docker，存在一个 Docker CRI shim。图 2-5 展示了使用 CRI shim 与容器运行时交互的情况。

![图 2-5：CRI shim](img/606829_1_En_2_Fig5_HTML.jpg)

流程图展示了用于与容器运行时交互的 C R I shim。流程从 `kebelet` 开始，然后是包含 docker C R I shim 和 container shim 的 C R I 层。docker C R I shim 连接 docker 容器运行时，container shim 连接其运行时。

## 工作节点与主节点之间的通信

在本节中，我们将探讨主节点和工作节点之间如何进行通信。

### 工作节点如何与主节点通信？

工作节点到主节点的通信是通过 `kube-apiserver`（主节点侧）和 `kubelet`（工作节点侧）实现的。所有 API 请求，无论来自工作节点还是其他来源，最终都会到达 API 服务器（`kube-apiserver`）。通常，API 服务器（`kube-apiserver`）配置为通过 HTTPS 端口（通常是 443）接受远程连接。

工作节点会被授予集群的公共根证书，因此 API 服务器与工作节点之间可以进行安全通信。如果 Pod 想要与 API 服务器进行安全的接口交互或通信，可以通过服务账户来实现。

### 主节点如何与工作节点通信？

主节点与工作节点通信主要有两种方式。第一种，主节点的 API 服务器（`kube-apiserver`）与工作节点的 `kubelet` 进行通信。第二种，主节点的 API 服务器（`kube-apiserver`）直接与运行在任何节点上的任何 Pod 或任何服务进行通信。

#### API 服务器到 `kubelet`

主节点的 `kube-apiserver` 可以与工作节点的 `kubelet` 进行通信，原因如下：

- 提取和检查 Pod 日志
- 与正在运行的 Pod 进行交互
- 启用与网络相关的功能

任何从 `kube-apiserver` 产生的请求都将由 `kubelet` 处理。在默认机制下，`kube-apiserver` 不会验证 `kubelet` 的 SSL 证书；因此，`kube-apiserver` 与 `kubelet` 之间的这种通信是不安全的。但是，你可以通过使用 `--kubelet-certificate-authority` 标志来强制进行 SSL 证书验证。SSH 隧道是 API 服务器与 `kubelet` 之间通信的另一种选择。

#### API 服务器到 Pod、服务与节点

主节点的 API 服务器（`kube-apiserver`）可以通过 API URL 发起 HTTP 或 HTTPS 请求，直接与运行在工作节点中的 Pod 或服务进行通信。默认情况下，这些请求既未加密也未进行身份验证，因此不推荐用于主节点与工作节点之间的通信。

## 对象管理与垃圾回收

Kubernetes 中几乎每个实体都是一个对象；因此，了解 Kubernetes 中的对象管理和垃圾回收机制对我们来说非常重要。