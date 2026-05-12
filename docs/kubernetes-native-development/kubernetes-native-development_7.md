# Kubernetes 对开发的影响

过去五年可以稳妥地称为 IT 世界的 Kubernetes 海啸。Kubernetes 自 2014 年问世以来，不仅征服了各大云服务商的服务目录，还征服了全球大多数数据中心。统计数据显示，如果你想要大规模运行容器化工作负载，实际上已经没有其他容器编排工具可选。在红帽公司 2021 年的一份调查报告中，当询问企业使用哪种容器编排工具时，你仍然会看到 Mesosphere 和 Docker Swarm 等提及，^(¹) 但它们都没有显著的市场份额，且相关新闻都在讨论"生命周期终止"^(²)。

有一定技术背景的理性读者可能会在听完这番介绍后发问：谁知道到 2025 年，Kubernetes 是否还会同样风光？嗯，虽然这当然并非不可能，但我们认为唯一会发生的事情是，Kubernetes 会变得像如今的虚拟化一样"标准"甚至乏味。目前，这个生态系统依然充满活力，许多传统上在虚拟机（VM）上运行的东西——例如开发者虚拟机、持续集成/持续部署（CI/CD）工具、版本控制、日志记录，甚至协作工具——都在被优化以在 Kubernetes 上运行。

但这都是关于**运行**应用程序。设计和开发方面呢？为虚拟化服务器与非虚拟化服务器设计和开发应用程序时，会有很大区别吗？其实区别不大。那么，当开发一个应用程序以在 Kubernetes 上的容器中运行时，为什么就会不同呢？Kubernetes 不正是将多台服务器（无论是虚拟化还是非虚拟化）整合到另一个软件定义层中吗？它最终对软件开发又有什么影响呢？

带着这些问题，让我们加入这场盛会，了解如何利用 Kubernetes 及其庞大的生态系统来设计、编码、构建、部署和运行现代应用程序。

## 目标与前提条件

本书假设你对 Kubernetes 几乎一无所知。本章的"Kubernetes 基础"部分将帮助你快速入门如何操作 Kubernetes。本章所讲解的基础知识对于理解后续章节至关重要。

随着我们逐步经历软件生命周期的每个阶段，我们将始终围绕一个示例应用程序，并贯穿全书。这个示例将被称为"本地新闻"应用程序，它由四个基于不同技术（例如 Java、Python、AngularJS 和 Apache Camel）的组件组成。

你不需要深入了解前面提到的编程语言和框架，但具备一些编程经验以理解软件开发中的常见挑战并跟随示例操作，无疑会有所帮助。

尽管我们也会提供容器技术的快速介绍，但对 Docker 和容器相关术语有基本了解肯定有助于后续学习。当然，你无法绕过 YAML，它将用于描述 Kubernetes 内部运行的所有内容。

最后但同样重要的是，如果你关心 Kubernetes 内部的工作原理，那么一些 Linux 和系统管理技能也会有所帮助；不过，它们并非必需。

为了实际跟随代码和配置示例进行操作，你需要一台运行容器引擎（如 Docker）的机器，并且至少需要 4 个 CPU 和 4GB 内存才能在你的机器上运行一个 Kubernetes 集群。否则，你也可以直接使用各种云服务商提供的 Kubernetes 服务。

## 如何阅读本书？

阅读本书有两种方式，并且可以随时切换。第一种方式是直接通读，而不尝试每章中的示例。有意地，所有相关的代码片段和命令都已整合到书中，以便读者能够充分理解所解释的所有概念。

另一种选择是在你的个人电脑或笔记本电脑上跟随示例操作。为此，本书附带了一个 Git 仓库。你可以在 [*https://github.com/Apress/Kubernetes-Native-Development*](https://github.com/Apress/Kubernetes-Native-Development) 找到它。其中包含了本章及其他章节的所有示例。此外，你还会找到"本地新闻"应用程序的源代码，该应用程序将从第 2 章开始贯穿本书其余部分。

所有你应该在你的机器上运行的命令都括在引号中，并以*斜体*书写，因此看起来像这样："*echo I-am-a-command*"。仅以*斜体*书写且未括在引号中的命令仅供参阅。此外，对于每一章，Git 仓库中都有一个 *snippets* 文件夹。它包含了所有源代码、配置文件以及相应章节中使用的命令。这样一来，你无需手动输入书中的命令，所有内容都可以复制粘贴。对于每一章 *N*，相应的 snippets 文件夹将包含一个 *commands-chapN.md* 文件，帮助你跟随操作。

本书中提供的大多数示例的核心显然是一个 Kubernetes 集群。Kubernetes 生态系统发展非常迅速，因此本书中提供的所有内容均针对特定版本的 Kubernetes 进行了测试。所有在其上使用的开源项目也是如此。每章中都会说明如何精确安装我们测试过的版本。你可以随意尝试最新版本，在某些情况下，它可能更稳定或提供更多功能。最后，强烈建议在每章结束后进行清理，并从一个全新的集群开始。但同样，现在无需记住这一点，因为相关内容会在必要时指出。

## Kubernetes 基础

### 什么是 Kubernetes？

Kubernetes 是云的操作系统。^(³) 这意味着它可以在数百甚至数千台服务器上动态地部署、运行和管理应用程序。

在 kubernetes.io^(⁴) 上，它写道：

> *Kubernetes，也称为 K8s，是一个用于自动化部署、扩展和管理容器化应用程序的开源系统。*

除了这里提到的自动化和扩展功能外，重要的是要注意到，在 Kubernetes 上运行的所有内容都是容器化的。容器镜像允许将源代码、所有应用程序依赖项以及运行应用程序所需的操作系统打包在一起。容器最初是一个 Linux 概念，但现在不再局限于基于 Linux，也可以在 Microsoft Windows 上运行。



### Kubernetes 入门指南

开始使用 Kubernetes 最简单的方式是使用 `Minikube`。官方提供了一份易于遵循的指南，帮助你在 Windows、macOS 和 Linux 上进行配置。 ^(⁵)

`Minikube` 是一个开源工具，可让你在笔记本电脑上运行 Kubernetes。它会在你本地机器的虚拟机内运行一个单节点集群。为了使本书提供的所有示例和代码样本尽可能易于访问，它们均在 `Minikube`（`v1.24.0` 版本）和 Kubernetes（`v1.22.3` 版本，这是撰写本书时最新的稳定版本）上进行了测试。

尽管如此，本书提供的示例也应适用于任何其他 Kubernetes 集群。多家云服务提供商提供免费试用期或积分，用于使用 Kubernetes 集群。典型的例子包括 Google Cloud 的 GKE、IBM Cloud 的 IKS、Azure Cloud 的 AKS 以及 AWS 的 EKS。使用云服务的好处是，你不受笔记本电脑资源的限制，并且可以拥有不止一个节点。

> **注意**  
> 特别是如果你是一名 Kubernetes 初学者，我们建议你坚持使用 `Minikube`，因为在本书中，有几处我们会用到 `Minikube` 命令行界面 (CLI) 来更方便地检索资源，例如应用程序的 URL。

现在花点时间决定你想要使用哪个 Kubernetes 集群，并进行设置，这样你就可以从现在开始跟着操作了。如果你和我们一样，决定使用 `Minikube`，那么请下载推荐版本 `v1.24.0`，按照针对不同操作系统的指南中的说明，将二进制文件放入你的路径中，然后启动你的本地 Kubernetes 集群。清单 1-1 显示了相关命令。对于大多数示例，你可以使用更少的资源，但如果你准备好了资源，推荐使用此配置。

```
curl -LO https://storage.googleapis.com/minikube/releases/v1.24.0/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube start --addons=ingress --vm=true --kubernetes-version='v1.22.3' --memory='8g' --cpus='4' --disk-size='25000mb'
```

*清单 1-1 – 在 Linux 上设置 Minikube – 根据官方指南调整到你对应的操作系统*

### Kubernetes 架构

Kubernetes 的核心是以自动化方式在容器中托管你的应用程序。为此，Kubernetes 提供的远不止是将几台服务器拼接在一起。现在让我们来介绍 Kubernetes 的构建块。

#### 节点类型

Kubernetes 区分两种类型的节点。在图 1-1 的下方，描绘了两艘装载着集装箱的船。这两艘货船代表 Kubernetes 工作节点。工作节点用于运行任何容器化工作负载。它们由至少一艘船“领导”，这艘船给它们下达所有指令。这由图 1-1 上方的巨大轮船所描绘。在 Kubernetes 中，这被称为主节点。这个节点（或者在高可用性设置中是三个）运行着能够管理数千个工作节点的组件。虽然你会发现即使只有一个节点组成的集群我们也能做很多事情，但官方声称 Kubernetes 能够在一个集群中容纳 5000 个工作节点。当然，如此大量的工作节点也需要对主节点组件进行扩展——但是，这些组件是什么呢？

![](img/514847_1_En_1_Fig1_HTML.png)

*图 1-1 – Kubernetes 架构*

#### 主节点组件

##### Etcd

`Etcd` 就像轮船的日志。从技术上讲，它是一个分布式且快速的键值存储，保存着 Kubernetes 集群中关于一切的所有信息。所有通过 `kubectl` 命令行界面 (CLI) 工具（该工具有助于与 Kubernetes 集群进行交互）检索到的信息都以键值对的形式存储在 `Etcd` 中。同样适用于在 Kubernetes 仪表板中可见的关于所有 Kubernetes 资源的信息，例如 Pod、ConfigMap、Secret、Role 以及我们将要学习的许多其他资源。对这些资源的任何更改都会被跟踪并在 `Etcd` 中确认。

你现在会一直看到 `Etcd` 在运行，因为每当你运行诸如 “`kubectl get nodes`” 这样的命令时，你看到的所有信息实际上都是从 `Etcd` 读取并存储在其中的。清单 1-2 显示了关于我们的 Minikube 单节点集群的信息。在拥有更多节点的集群中，你会在这里看到所有节点。

```
NAME       STATUS   ROLES                  AGE   VERSION
minikube   Ready    control-plane,master   30m   v1.22.3
```

*清单 1-2 – 通过 kubectl 检索工作节点信息*

相同的信息也可以在 Kubernetes 仪表板中获得，如图 1-2 所示，你可以通过运行 “`minikube dashboard`” 方便地打开它。

![](img/514847_1_En_1_Fig2_HTML.png)

*图 1-2 – Kubernetes 仪表板*

> **注意**  
> Minikube 在虚拟机内部运行一个单节点的 K8s 集群。由于只有一个节点，它同时充当主节点和工作节点。虽然这对于边缘用例来说是可以接受的，并且在任何 Kubernetes 集群中也是可能的，但不建议用于生产环境。

`Etcd` 也是我们最终需要三个或更多（通常是 `2*n + 1`）主节点以实现高可用性设置的关键原因之一。`Etcd` 在每个主节点上运行，其中一个实例充当领导者，处理所有更改或更确切地说是写请求。在 `n=3` 的情况下，这个领导者选举过程可以容忍一个实例宕机，但不能容忍两个。

##### Kube-apiserver

`Kube-apiserver` 就像轮船的指挥桥。它从多个来源接收信息，并指示所有其他组件，例如，移动容器、检查缺陷等等。之前的 `kubectl get nodes` 请求实际上就是向 `Kube-apiserver` 发出的，而 `Kube-apiserver` 则是从 `Etcd` 获取信息。准确地说，你也可以不使用 `kubectl` CLI 工具，直接向 API 服务器发出此请求。`Kube-apiserver` 为 Kubernetes 中可用的所有资源提供许多端点。让我们测试一下，检索关于我们 Kubernetes 集群节点的信息。由于 `Minikube` 在本地系统的虚拟机内部运行，因此无法直接访问 `Kube-apiserver`。然而，`kubectl` 通过提供从 `Minikube` 虚拟机到主机的端口映射功能来解决问题。运行 “`kubectl proxy --port=8080`” 使 `Kube-apiserver` 可以在 `localhost` 上访问，并运行 “`curl -X GET localhost:8080`” 以获取其提供的所有端点的概览，如清单 1-3 所示。

```
{
"paths": [
"/.well-known/openid-configuration",
"/api",
"/api/v1",
"/apis",
"/apis/",
...
]
}
```

*清单 1-3 – Kube-apiserver 的端点*

我们在本章中主要关注的 Kubernetes 资源位于 `/api/v1`，这是最常见资源的所在地——其中包括节点。我们可以通过运行 “`curl -X GET localhost:8080/api/v1/nodes`” 发起一个 HTTP GET 请求来复现 `kubectl get nodes` 命令，该命令会以 JSON 格式提供关于我们节点的详细元数据列表。

为什么这很重要？首先，`Kube-apiserver` 可以通过自定义端点进行扩展。这些端点要么由运行在 Kubernetes 之上的第三方工具引入，要么你可以使用所谓的自定义资源定义 (CRD) 自己构建它们，我们将在第 4 章和第 6 章中探讨。

其次，`Kube-apiserver` 实现了标准的 REST 接口。这意味着在 Kubernetes 内部运行的所有事物都被表示为资源，可以使用标准的 HTTP 方法 `GET`、`POST`、`PUT` 等进行操作。这为与 Kubernetes 的软件定义基础设施以及运行在其上的应用程序进行交互提供了极大的灵活性。



##### Kube-Controller-Manager

沿用船舶的比喻，控制器类似于雷达和传感器，用于监控集装箱船，即工作节点及其上运行的一切。它们持续观察节点和应用程序的状态，一旦发现任何与 Etcd 中定义的状态出现偏差，便会调用 `Kube-apiserver` 采取修正措施。这被称为维护“期望状态”。Kubernetes 中大多数资源都有专门的控制器。在第 6 章中，你还会学习如何构建自己的控制器，其职责是维护由多个 Kubernetes 资源组成的整个应用程序的“期望状态”。

##### Kube-Scheduler

在船舶的比喻中，`Kube-Scheduler` 是制定配载计划的人。配载计划包含了如何将不同规格和尺寸的集装箱装载到船上特定位置的指令。不过，就 Kubernetes 而言，这个计划非常动态，但其核心理念是相同的。调度器负责决定哪个容器去往何处。它实际上并不将容器放置到“集装箱船”（工作节点）上，而是从这些节点获取关于其大小、可用空间以及可能具有的特殊功能（例如是否配备 GPU 卡）的信息。根据这些信息，它决定容器将在哪个节点上运行。

我们刚刚介绍的所有组件都是在主节点上运行的实际进程。它们要么自身作为容器部署，要么作为 Linux 系统服务运行。在 Minikube 中，它们以容器方式运行，其状态可以通过运行 `kubectl get pods -n kube-system` 轻松查看。如果你不熟悉容器和 Pod，没关系，我们很快就会介绍它们。现在，你可以把它们视为运行应用程序的一种方式。

`-n` 标签代表命名空间（Namespace）。Kubernetes 命名空间就像船上的一个隔舱，是 Kubernetes 将集群划分为逻辑部分的方式。最常用于将不同项目彼此隔离，但也可以根据集群的最佳使用方式来应用。

现在，让我们看看当 `Kube-apiserver` 代表调度器指示其中一个工作节点启动应用程序时会发生什么。由于这部分由工作节点上运行的组件处理，我们接下来将探讨它们。

#### 工作节点组件

##### Kubelet

当主节点上的 `Kube-apiserver` 从 `Kube-Scheduler` 获取到关于将哪个容器放到哪艘货船上的信息后，货船（即我们的工作节点）上必须有一个能与之通信的组件。

因此，我们需要介绍工作节点上的第一个组件，称为 `Kubelet`。`Kubelet` 就像货船的指挥桥，存在于每个工作节点上。它接收并向容器运行时调度信息、响应请求并发出指令。其中一项指令就是从某个容器启动一个应用程序实例。这是容器运行时的工作。

##### 容器运行时

最终，我们来到了一个实际执行具体操作的组件，这就是为什么它被描绘为每艘货船上的起重机。容器运行时接收来自 `Kubelet` 的指令，获取打包了应用程序的容器，并在工作节点上启动它。你可能会问，它从哪里获取容器？想象一下，这台起重机的臂展非常长，可以到达像港口这样的远程地点来获取集装箱。这些地方就是容器镜像仓库，其中最著名的无疑是 DockerHub。^(⁶)

如果一切顺利，应用程序现在就会运行起来。如果需要部署多个实例，可能会运行两个、三个甚至更多的容器。不同的实例可能被部署在不同的工作节点上，或者全部部署在同一个节点上。而且，它们随时都可能从一个工作节点重新部署到另一个节点。因此，虽然这些应用程序实例可以通过 IP 地址通过网络访问——这有点像配载计划描述的当前位置——但它随时可能改变。这就是为什么工作节点上还有一个重要的组件，叫做 `Kube-Proxy`。

##### Kube-Proxy

在下一节“Kubernetes 基本概念”中，将介绍 Kubernetes 服务（Services）。它们负责将请求路由和负载均衡到 Kubernetes 集群中一个应用程序的所有现有实例。为了做到这一点，每个工作节点上都需要一个代理。这就是为什么集群中每个工作节点上都恰好运行着一个 `Kube-Proxy` 实例。Kubernetes 甚至为那些需要在每个节点上恰好运行一个实例的工作负载提供了一个资源和控制器。这个资源称为 `DaemonSet`，而 `Kube-Proxy` 通常就是以这种形式部署的。你可以通过运行 `kubectl get daemonsets -n kube-system` 来验证这一点。如果你使用的是 Minikube，看到只有一个 `Kube-Proxy` 实例不应感到惊讶，因为你运行的是一个单节点集群。

> **注意**  
> 在只有一个节点的 Minikube 中，`DaemonSet` 并不能真正展示其优势——但集群中节点越多，它就越显得便利，因为如果没有它，就需要投入大量手动工作来确保每个节点上始终存在一个实例。

## Kubernetes 基本概念

正如上一节所学，`Kube-apiserver` 和底层的 Etcd 数据库是 Kubernetes 的核心。每当与 Kubernetes 交互时，我们最终都是通过它的 `Kube-apiserver` 来进行的。不过，我们通常要么使用像 `kubectl` 这样的命令行界面，要么使用像 Kubernetes Dashboard 这样的图形用户界面。但我们用这些工具到底在做什么？我们是在管理 Kubernetes 资源，将其视为 REST 资源，使用常见的 HTTP 方法来 *创建*、*获取*、*更新*、*修补* 或 *删除* 资源。此外，当我们谈到资源时，我们实际上指的是不同类型的资源，每种资源都有其自身的语义，我们将在下文详细阐述。每种资源通常用 YAML 定义，然后在 `kubectl` 将其传递给 `Kube-apiserver` 之前，会被转换为 JSON。

在本节中，我们将详细阐述每种资源到底是什么、如何使用它，以及它与前 Kubernetes 时代有何不同。在“如何使用？”部分，你将找到使用本地 Minikube 或你选择的 Kubernetes 集群来创建和管理相应资源的实践指南。你可以在本书的源代码仓库中找到资源 YAML 文件，地址是 [*https://github.com/Apress/Kubernetes-Native-Development*](https://github.com/Apress/Kubernetes-Native-Development)。你可以使用命令 `git clone https://github.com/Apress/Kubernetes-Native-Development` 来克隆该仓库。本章的示例资源位于 `snippets/chapter1` 子文件夹中。在 Git 仓库中，你还会找到一个名为 `snippets/chapter1/commands-chap1.md` 的文件，其中包含本章所有命令，可供复制粘贴。



### 容器

*容器*是一种操作系统级虚拟化技术，允许在同一宿主机操作系统中创建多个隔离环境。为实现这一点，容器依赖于一组 Linux 能力，例如命名空间和 `cgroups`。为了给每个容器提供独立的操作系统视图，命名空间虚拟隔离了挂载点、进程 ID、网络、用户和组 ID 以及进程间通信（IPC）等资源。为了限制每个容器的资源使用，`cgroups` 可限制每个容器的 CPU、内存和网络使用。容器的另一个重要方面是其可移植的镜像格式，该格式已由开放容器倡议（OCI）标准化。^(⁷) 这种镜像格式允许你将应用程序及其所有依赖打包成二进制格式，该格式可存储于中央仓库，并能在任何符合 OCI 标准的容器运行时中运行。

尽管底层的命名空间和 `cgroups` 技术已存在十余年，但容器直到 2013 年随着 Docker 的出现才首次流行起来。^(⁸) Docker 通过提供可通过命令行界面调用的简单而强大的 API，使容器的使用变得便捷。

### 如何使用？

Kubernetes 上的所有工作负载都在容器中运行。由于应用程序通常随着功能增加和代码扩展而增长，一个容器运行一个应用的模式将迅速演变为一个应用分布在多个容器中，如图 1-3 所示。因此，容器是隔离构成应用程序的进程的一种手段。

![](img/514847_1_En_1_Fig3_HTML.jpg)

图 1-3

应用在一个或多个容器中运行

注意

容器应仅运行一个单一进程，该进程对应应用程序的一个组件。如果你的应用程序由多个组件构成，每个组件运行自己的进程，则你应该使用多个容器。

##### 有何不同？

借助轻量级容器运行时和可移植镜像格式，容器使我们能够隔离进程依赖并最小化开销。这为构建和分发应用程序提供了极大的灵活性。对于虚拟机而言，现实情况是我们往往依赖带有独立客户操作系统的相对重量级的机器。因此，我们倾向于让多个应用程序/进程/组件共享单台机器提供的资源，从而降低了它们之间的隔离级别。而使用容器，我们可以摆脱资源共用的束缚。此外，我们拥有了打包应用程序的完美手段，能够利用多个可复用的镜像层。

### Pod

你已经了解到容器非常适合封装应用程序、其依赖项和操作系统，现在让我们在 Kubernetes 上直接启动它们。它们会获得一个 IP 地址，并准备好处理请求。但等等——Kubernetes 工程师在 Pod 中内置了另一个概念来再次封装容器：为什么这样设计呢？

尽管每个工作负载都在容器内运行，但 Kubernetes 的最小工作单元并非容器，而是 Pod，Pod 本身可以运行一个或多个容器。这里的最小工作单元意味着 Kubernetes 会一起运行、调度和扩缩容 Pod 内的所有容器。假设我们只有一个 Pod 内包含两个容器。例如，如果两个容器运行在同一个 Pod 中，我们无法为一个容器运行两个副本，而只为另一个容器运行一个副本。只有整个 Pod 才能被扩缩容。我们既无法将两个容器分别调度到不同的节点，也无法将一个容器调度到一个节点而另一个调度到另一个节点。只有包含两个容器的整个 Pod 可以被移动。Pod 中的容器及其进程是紧密耦合的。

注意

如果你需要多个进程在本地通信，请将它们放入不同的容器中，并作为同一个 Pod 的一部分！否则，将它们放入不同的 Pod。

在同一个 Pod 中运行两个或多个容器的语义是：容器内的进程可以通过 `localhost` 上的 IPC 在本地通信，共享相同的主机名和网络接口。Kubernetes 为每个 Pod 实例分配独立的 IP 地址。此外，容器可以通过卷（我们将在后续讨论）访问同一文件系统。



### 如何使用？

清单 1-4 展示了如何在 Kubernetes 中以 Pod 形式运行 Nginx^(⁹)（一种流行的 HTTP 网页服务器）的示例。该资源使用 YAML 描述。你可以通过从 Git 仓库根目录下的命令行运行 `kubectl create -f snippets/chapter1/webserver-pod.yaml` 来创建它。

`-f` 参数代表文件（file），它要求指定一个包含清单 1-4 内容的文件。现在，让我们来看一下 YAML 的内容。首先，有一些基本数据，例如资源的 `kind`（类型）。在这个例子中，它是一个 Pod。此外，你会看到 `apiVersion` 和 `v1` 这个值，在“Kubernetes 架构”一节的清单 1-3 中应该已经熟悉了它们，因为 `/api/v1` 是 Kube-apiserver 的端点之一。它涵盖了 Kubernetes 的核心资源。

然后，我们还有一些额外的元数据，例如资源的名称和一组可选的标签（labels）。标签是键值对，可用于对 Kubernetes 资源进行分组和选择。在这个示例中，我们使用了 `app` 标签来表示这个 Pod 属于一个名为 `webserver` 的应用程序。`spec` 部分定义了 Pod 各自的具体规范。一种规范类型是定义 Pod 内运行的实际容器。`webserver` Pod 仅由一个容器组成，该容器基于名为 `nginx:1.20.1` 的容器镜像构建，并暴露端口 80，因为这是运行 HTTP 服务器的标准端口。如“Kubernetes 架构”一节所述，该镜像实际上是由 Kubernetes 从远程容器注册表（即 DockerHub）拉取的。隐式地，在镜像名称前添加了 `docker.io/`，以引用位于 [`https://hub.docker.com/_/nginx`](https://hub.docker.com/_/nginx) 的 Nginx 镜像的 1.20.1 版本。任何时候，如果在 `spec.containers.name` 部分没有看到 `.io` URL，而只有一个像“nginx”这样的任意名称，那指的就是 docker.io，但这可以更改为你自己的容器注册表，我们将在第 2 章中展示这一点。

```
apiVersion: v1
kind: Pod
metadata:
name: webserver
labels:
app: webserver
spec:
containers:
- name: webserver
image: nginx:1.20.1
ports:
- containerPort: 80
清单 1-4
在 Kubernetes 中运行 Nginx 的 Pod 资源的最小 YAML 示例
```

创建 Pod 资源后，我们可以通过运行 `kubectl get pod webserver` 来查看已创建的内容。清单 1-5 显示了相应的输出。

```
NAME        READY   STATUS    RESTARTS   AGE
webserver   1/1     Running   0          17s
清单 1-5
作为 Pod 运行的 Nginx
```

此外，我们可以通过向 `kubectl get` 命令添加 `-o yaml` 选项来打印资源的详细信息，这会导致执行 `kubectl get pod webserver -o yaml`。清单 1-6 展示了此命令的输出，我们可以看到 Kubernetes 添加了额外的字段，例如资源的 `status`（状态）。我们可以看到底层的容器运行时（本例中为 Docker）已经创建了一个容器，并附带了特定的 `containerId` 和所使用镜像的引用。

```
apiVersion: v1
kind: Pod
metadata:
labels:
app: webserver
name: webserver
namespace: default
spec:
containers:
- image: nginx:1.20.1
imagePullPolicy: IfNotPresent
name: webserver
ports:
- containerPort: 80
[......]
status:
conditions:
- lastProbeTime: null
lastTransitionTime: "2021-12-22T16:14:21Z"
status: "True"
type: Initialized
containerStatuses:
- containerID: docker://720d8259059b4e3addd6b82d58a96c409...
image: nginx:1.20.1
imageID:  docker-pullable://nginx@sha256:47ae43cdfc7064...
[...]
hostIP: 192.168.49.2
phase: Running
podIP: 172.17.0.3
startTime: "2021-12-22T16:14:21Z"
清单 1-6
Kubernetes 中的 Webserver Pod YAML
```

此外，我们可以看到它被分配了一个 IP 地址（`172.17.0.3`），并且已被调度到 IP 为 `192.168.49.2` 的节点上。这展示了 Pod 到节点的自动调度，如图 1-4 所示。Kube-Scheduler 选择一个合适的节点来运行 Pod。最终选择哪个节点取决于多个方面，例如节点资源的可用性，比如节点是否有足够的内存或 CPU 来运行这个 Pod，或者是否需要特殊的硬件（如 GPU）来运行它。

![](img/514847_1_En_1_Fig4_HTML.png)

**图 1-4** 在 Kubernetes 工作节点上调度的运行我们的 webserver 容器的 Pod

> **注意**  
> Kubernetes 使用 SHA256 哈希来引用镜像。像 `nginx:latest` 这样的镜像名称和标签并不是真正的标识符，因为在发布带有相同标签（如 `latest`）的新版本镜像后，其内容可能已更改。因此，Kubernetes 会对镜像进行哈希处理，以确保始终运行相同的镜像。否则，如果我们将 Pod 数量扩展到两个或更多副本，则无法保证第二个副本与第一个副本基于相同的镜像。

如果我们想对正在运行的 Pod 应用更改，只需更新我们的 YAML 文件，例如，将镜像标签替换为指向应用程序的新版本，然后使用命令 `kubectl apply -f webserver.yaml` 应用它。然后 Kubernetes 将重启 Pod，从而重启该 Pod 内运行的所有容器。如果出于某种原因，我们想要删除 Pod，只需运行 `kubectl delete pod webserver` 即可。

> **注意**  
> 在初始创建资源时，我们也可以使用 `kubectl apply` 而不是 `kubectl create`。区别在于 `apply` 会维护你对资源应用的更改，而 `create` 则不会，并且你不能使用 `create` 来修改现有对象。

##### 有何不同？

你可能已经注意到，Pod 或者更确切地说是容器的概念与虚拟机有些相似。虚拟机也可以从最终用作模板的镜像运行。然而，有两个显著的区别。首先，虚拟机的镜像格式尚未标准化，尽管目前对此有持续的倡议。其次，创建镜像的过程完全不同。要创建虚拟机镜像，你通常需要启动一台虚拟机并将其保存为可重用的镜像模板。而对于容器镜像，你有一种更简单的文本格式，只需少量命令即可在其他镜像之上构建镜像。这是一个强大且轻量级的过程，并且具有自文档特性，因为它描述了将容器带入其期望状态所需的命令。在虚拟机镜像中，你无法深入了解细节，既无法看到镜像状态是如何定义的，也无法看到哪些内容被修改了。这使得虚拟机镜像几乎难以重现。相比之下，创建容器镜像的过程很容易重现，因此可以轻松实现自动化，我们将在第 5 章关于 Kubernetes 原生流水线的内容中学习这一点。



### ReplicaSet

通过在`Pods`中运行容器，我们在构建应用时拥有了极大的灵活性。由于容器是根据镜像实例化的，我们可以在集群的每个节点上复制它们。`Pod`实际运行在哪里，对我们来说是完全透明的。如果某个`Pod`在某节点崩溃，`Kubernetes`可能会决定在另一个节点上重启它。由于它基于同一个镜像运行，因此会表现出完全相同的行为。

到目前为止，我们假设一次只运行一个`Pod`。如果其中一个容器内的进程崩溃，`Kubernetes`会自动重启它，所以一切正常，对吧？嗯，假设你是`Kubernetes`集群的唯一用户（比如在你的个人`Minikube`集群中），那么你至少不太可能删除自己的`Pod`。但是，如果你将应用部署到生产集群，你很可能不是唯一想在集群上运行应用的`Kubernetes`用户。如果其他用户意外或有意地（例如，为了节省资源）删除了你的`Pod`呢？我们知道，只需执行`kubectl delete pod webserver`，`Pod`就会消失。谁能保证始终有一个`Pod`（例如我们的`webserver` `Pod`）在运行呢？但等等，为什么只运行一个`Pod`？如果我们能运行两个甚至三个`Pods`来提高应用的可用性或性能，岂不是更好？我们有好消息告诉你：`Kubernetes`为此提供了一种解决方案，叫做`ReplicaSet`。

### 如何使用？

副本是相同`Pod`的精确拷贝，也就是说，所有副本都通过同一个`Pod`模板生成。`ReplicaSet`是一种资源类型，它确保`Kubernetes`始终运行所需数量的`Pod`副本。为演示这一点，清单 1-7 展示了运行相同`webserver` `Pod`的 YAML 文件，但这次由`ReplicaSet`控制。在`ReplicaSet`的`spec`中，有两个重要的新增字段。第一个是`replicas`属性，它允许我们指定所需的副本数量，此处为 3。第二个是`template`属性，其中包含`Pod`的实际元数据和规范。

> **注意**
> `ReplicaSet`的定义是独立的；它不会指向你之前定义的`Pod`。相反，你必须在`ReplicaSet`的`template`部分重新定义你的`Pod`。

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: webserver
  labels:
    app: webserver
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webserver
  template:
    metadata:
      labels:
        app: webserver
    spec:
      containers:
      - name: webserver
        image: nginx:1.20.1
        ports:
        - containerPort: 80
```

*清单 1-7: 一个用于在 Kubernetes 中运行三个 Nginx 副本的 ReplicaSet 资源的最小 YAML 文件*

通过运行`kubectl create -f snippets/chapter1/webserver-rs.yaml`创建`ReplicaSet`。如果我们现在用`kubectl get pods`列出所有正在运行的`Pods`，清单 1-8 会显示有三个 Pod，其名称后面都带有不同的后缀或 ID。

```
NAME              READY  STATUS      RESTARTS AGE
webserver-9wdr8   1/1    Running     0        42s
webserver-h6jmf   1/1    Running     0        42s
webserver-rhmv2   1/1    Running     0        42s
```

*清单 1-8: 由一个 ReplicaSet 管理的三个 Webserver Pods*

此外，我们可以通过`kubectl get rs webserver`查看`ReplicaSet`的状态，如清单 1-9 所示。

```
NAME        DESIRED   CURRENT   READY   AGE
webserver   3         3         3       42s
```

*清单 1-9: ReplicaSet 的三个受管 Pod 全部运行中*

现在让我们测试删除其中一个`Pods`会发生什么。请确保你选择的是自己生成的后缀，然后运行`kubectl delete pod webserver-9wdr8`，并再次通过`kubectl get rs webserver`检查你的`ReplicaSet`。清单 1-10 显示，所需副本数与实际副本数之间出现了偏差。但只有在你非常迅速地操作时才能看到！

```
NAME        DESIRED   CURRENT   READY   AGE
webserver   3         2         2       42s
```

*清单 1-10: ReplicaSet 的三个受管 Pod 中只有两个在运行*

现在，`ReplicaSet`的`Kube-Controller-Manager`会立即采取行动，生成一个新的`Pod`来恢复所需状态。图 1-5 说明了这一过程。

![图 1-5: ReplicaSet 管理同一 Pod 的多个副本，并生成另一个 Pod 以达到所需的副本数量](img/514847_1_En_1_Fig5_HTML.png)

##### 有何不同？

现在让我们反思这两个新概念，并将其与前`Kubernetes`时代进行比较。在`Kubernetes`之前，是否已经存在类似`ReplicaSet`的东西？当然，拥有副本的概念并不新鲜。无论何时使用集群计算，例如，数据库集群或应用服务器集群，你都必须管理多个副本。谁控制这些副本？要么是手动过程，要么是某种监控副本数量的控制器。控制器机制及其配置是特定于应用的，对于每种类型的集群，你都需要学习如何配置它们的特定细节。

`Kubernetes` `ReplicaSet`真正的创新之处在于，它是平台的一部分，因此可以以完全相同的方式用于所有类型的应用。你可以用它来管理多个应用服务器，也可以管理你的应用，甚至管理构成你应用的所有子组件。

### Deployment

`ReplicaSet`是一个简洁的概念；然而，如果一切运行正常，但我们发现应用中存在严重错误甚至安全漏洞，该怎么办？`ReplicaSet`对此无能为力；它只会确保我们运行着多个包含相同错误或不安全应用的副本。我们真正需要的是更新应用的机制。要更新应用，我们只需更改容器所引用的镜像。但如何进行滚动更新呢？

最直接的方法是，编辑`ReplicaSet`的 YAML 文件，使用容器镜像的新版本，然后再次运行`kubectl apply -f snippets/chapter1/webserver-rs.yaml`。但是，如果这样做，我们会发现没有任何变化。`ReplicaSet`不需要采取行动，因为它只监控副本的数量；它并不确保正在运行的`Pods`与模板完全匹配。然而，如果我们手动删除一个由`ReplicaSet`管理的`Pods`，它将会使用更新后 YAML 文件中模板定义的新镜像来运行一个新的`Pod`。因此，在这种情况下，我们会运行一个带有新镜像版本的副本和两个带有旧版本的副本。这显然不是我们想要的结果。我们也可以删除另外两个 Pod，但这显然是一个容易出错的手动过程，我们最好避免。

还有另一个叫做`Deployment`的概念，它可以帮助我们解决滚动发布应用新版本的问题，而且正如我们接下来将了解的，它甚至能做得更多。`Deployment`是什么样子的？好消息是，最小版本的`Deployment`看起来与`ReplicaSet`完全一样；只需将 YAML 中的`kind`设置为`Deployment`即可。相似之处并不意味着它们完全相同；相反，`Deployment`允许各种额外的配置选项，例如，如何执行更新。此外，其语义以及由此导致的行为也是不同的。



### 如何使用？

在开始使用 `Deployment` 之前，请先运行 `kubectl delete -f snippets/chapter1/webserver-rs.yaml` 删除上一节中的 `ReplicaSet`。现在通过 `kubectl create -f snippets/chapter1/webserver-deployment.yaml` 创建 `Deployment`，然后运行 `kubectl get deployment webserver` 查看已创建的内容。结果见清单 1-11。

```
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
webserver   3/3     3            3           42s
清单 1-11
Web 服务器的 Kubernetes Deployment
```

`Deployment` 已按预期创建，与 `snippets/chapter1/webserver-deployment.yaml` 中 YAML 文件指定的三个副本一致。您可能已经猜到，`Deployment` 并非重新发明轮子，而是创建一个 `ReplicaSet` 来管理副本数量。我们可以通过运行 `kubectl get rs` 来确认这一点，其输出应类似于清单 1-12。请注意，我们刚刚删除了之前的 `ReplicaSet`。

```
NAME                   DESIRED   CURRENT   READY   AGE
webserver-57db766469   3         3         3       42s
清单 1-12
由 Deployment 管理的 ReplicaSet

到目前为止一切顺利。现在让我们将镜像版本从 `nginx:1.20.1` 更改为较新的版本，例如 `1.21.0`。用于更新 `Deployment` 的 YAML 已准备好。运行 `kubectl apply -f snippets/chapter1/webserver-deployment-1.21.0.yaml` 执行更新，并多次运行 `kubectl get rs` 以查看清单 1-13 中描述的效果。

```
NAME                   DESIRED   CURRENT   READY   AGE
webserver-54596f9745   3         3         3       48s
webserver-57db766469   1         1         0       5s
NAME                   DESIRED   CURRENT   READY   AGE
webserver-54596f9745   2         2         2       53s
webserver-57db766469   2         2         1       10s
NAME                   DESIRED   CURRENT   READY   AGE
webserver-54596f9745   0         0         0       1m10s
webserver-57db766469   3         3         3       27s
清单 1-13
Deployment 执行滚动更新
```

与 `ReplicaSet` 不同，镜像的变更会触发 `Deployment` 的新一轮发布。这一轮新发布会产生另一个 `ReplicaSet`，负责管理使用新版本镜像的副本，如图 1-6 所示。此外，我们可以看到两个 `ReplicaSet` 并行工作以执行滚动更新，即逐个用新副本替换旧副本，从而使副本总数永远不会低于期望数量。在短时间内，甚至会多出一个 Pod。这种发布行为甚至可以调整，但本书不对此进行详细阐述。

![](img/514847_1_En_1_Fig6_HTML.png)

图 1-6
Deployment 执行滚动更新，控制两个 ReplicaSet

`Deployment` 的另一个特性是，如果您发现新版本未按预期运行，可以将应用程序回滚到之前的版本。要回滚到上一个版本，只需运行 `kubectl rollout undo deployment webserver`。

##### 有何不同？

`Deployment` 本身并非全新概念。然而，在 Kubernetes 中处理 `Deployment` 的方式却是新颖的。它提供了一种统一的方式来处理部署，无论您是在部署自己的应用程序还是其他第三方应用程序（如数据库）。通过将部署自动化并置于其自身的资源类型中，Kubernetes 使部署变得显式、可触及且可重现。

应用程序服务器中也存在类似概念。WildFly^(¹⁰) 应用服务器支持发布计划，该计划会顺序替换应用程序副本，并在部署出错时自动回滚。然而，这是一种特定技术的方式，无法应用于所有类型的应用程序，例如，只有运行在 WildFly 服务器上基于 Java 的 Web 应用程序才能使用发布计划。借助 Kubernetes `Deployment`，您拥有一种技术中立的方式来发布应用程序，与您使用的应用程序运行时无关。

## Job、Service 和 Ingress

现在，我们的 Web 服务器有三个 Pod 正在运行，由 `ReplicaSet` 和 `Deployment` 控制。每个 Pod 都有自己的 IP 并暴露了 80 端口。那么，列出这三个 IP 并直接向其发送请求是个好主意吗？显然不是！但为了便于理解，我们不妨先这样做，并借此在介绍 Kubernetes `Service` 之前，引入另一个便利的 Kubernetes 资源。

### 什么是 Job？

在我们 Web 服务器场景的下一步中，我们需要测试 Web 服务器是否按预期工作，并从集群内部提供静态 Web 内容。为了验证这一点，我们将运行另一个包含 `curl`^(¹¹) 容器的 Pod，以便向 Web 服务器发送 HTTP 请求。让我们看看它的资源定义，如清单 1-14 所示。

```
apiVersion: batch/v1
kind: Job
metadata:
  name: curl
  labels:
    app: curl
spec:
  template:
    spec:
      containers:
      - image: curlimages/curl
        command: [ "/bin/sh", "-c", "--" ]
        args: [ "curl -s -f --connect-timeout 5 http://172.17.0.7" ]
        name: curl
      restartPolicy: Never
清单 1-14
用于执行 curl 命令的 Job 的 YAML
```

我们注意到，眼前的资源实际上不是一个 Pod，而是一个 `Job`。这意味着什么？Kubernetes `Job` 可用于运行一个执行任务（在我们的例子中是执行 `curl` 命令）并在执行完成后结束的 Pod。这正是我们在这里想要的：运行 `curl`，然后结束容器的执行，释放容器消耗的所有资源。

除了这个新的资源类型之外，我们在清单 1-14 中还注意到两个新属性：`command` 和它的 `args`。它们可用于覆盖容器镜像的入口点。入口点是运行容器时启动的进程。在这里，我们使用它们来定义一个自定义的 `curl` 命令，通过其 IP 地址调用我们的 Web 服务器。但我们如何知道它的 IP 地址呢？答案很简单：运行 `kubectl get pods -o wide`，通过 `-o` 标志获取额外输出。

将清单 1-14 中位于 `snippets/chapter1/curl-job-podip.yaml` 的 YAML 更新为三个 Web 服务器 Pod 之一的 IP 地址，然后通过运行 `kubectl create -f snippets/chapter1/curl-job-podip.yaml` 创建 `Job`。如清单 1-15 所示，另一个已完成的 Pod 已由 Kubernetes `Job` 生成。

```
NAME                       READY STATUS    RESTARTS AGE IP
webserver-54596f9745-28hcf 1/1   Running   0        42s 172.17.0.7
webserver-54596f9745-5h5sm 1/1   Running   0        42s 172.17.0.8
webserver-54596f9745-q7qg8 1/1   Running   0        42s 172.17.0.9
curl-j59bl                 0/1   Completed 0        42s 172.17.0.11
清单 1-15
Kubernetes Job 生成一个 Pod
```

清单 1-15 中报告的状态 `Completed` 并未告诉我们这是否成功，但查看日志（`kubectl logs curl-j59bl`）显示，它确实返回了我们预期的页面 HTML，如清单 [1-16] 所示。

```
Welcome to nginx!
...
清单 1-16
运行 curl 的 Job 的日志
```

因此，这运行得非常完美；但是，如果 Pod 的 IP 地址发生变化（例如，当您之前删除了一个 Pod 并且它被重新调度时）会怎样？另一个问题是，我们只是直接调用了三个 Web 服务器 Pod 中的一个。我们如何确保我们的 curl 客户端不仅能调用到这个 Pod，还能调用到其他副本？需要某种负载均衡器来将流量分发到各个端点。



# 什么是服务？

你可能已经猜到了，Kubernetes 已经通过一种名为 Kubernetes Service 的资源类型提供了解决此问题的方法。为了给我们的 Web 服务器演示一个简单的 Service，我们使用 `kubectl apply -f snippets/chapter1/webserver-svc.yaml` 创建了一个。该资源的 YAML 文件如清单 1-17 所示。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webserver
spec:
  selector:
    app: webserver
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
清单 1-17
Web 服务器部署对应的 Kubernetes Service
```

Kubernetes Service 资源简单明了。它包含一个名称、一个用于定义哪些 Pod 属于该服务的选择器，以及一个端口映射，例如，本例中将 `port` 80 映射到 `targetPort` 80，后者是我们的 Web 服务器暴露的端口。创建服务后，我们可以通过运行 `kubectl get service webserver` 来查看其详细信息，如清单 1-18 所示。

```yaml
NAME       TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
webserver   ClusterIP   10.102.159.149   <none>        80/TCP    2m28s
清单 1-18
Web 服务器部署对应的 Kubernetes Service 详情

```

我们看到该服务有自己的 IP 地址，但与 Pod 的 IP 地址范围不同。我们现在可以使用此 IP 地址代替 Pod IP，并且 Service 会以轮询方式将流量分发到我们的 Web 服务器副本，如图 1-7 所示。

![图 1-7](img/514847_1_En_1_Fig7_HTML.png)
图 1-7
Service 将流量分发到不同的 Pod

然而，我们也可以使用它的名称，因为 Kubernetes 会将该名称注册到其内部的 CoreDNS^(¹²) 服务器中，这有助于通过人类可读的域名系统 (DNS) 名称来查找 IP 地址。为了测试这一点，我们创建另一个类似于之前的 Kubernetes Job，但现在调用 `http://webserver` 而不是 Pod IP。通过运行 `kubectl create -f snippets/chapter1/curl-job-service.yaml` 创建 Job，然后再次使用 `kubectl logs curl-service-**-1-rrw6q**` 检查该 Job 生成的 Pod 的日志。不要忘记将命令中的 Pod 名称替换为你通过 `kubectl get pods` 找到的正确名称。如果你查看 Job 的日志，你将再次看到 Nginx 欢迎页面。你还应该检查三个 webserver Pod 的各自日志，以观察负载均衡的工作情况。你会发现每个 curl 请求都会产生一个访问日志条目，其日志开头包含你的 Job 的 IP 地址。

用于在集群内部进行流量负载均衡的 Service 是一个很棒的功能，但我们真正想要的是在浏览器中看到网页的渲染效果。这就引出了下一个话题：我们如何暴露我们的 Web 服务器，使其可以从集群外部访问，以便我们可以在浏览器中直接看到网页？

### NodePort

有一个快速解决方案，即类型为 NodePort 的 Kubernetes Service。它会在我们的 Kubernetes 工作节点上打开一个端口。在接下来的章节中，当我们访问示例应用程序时，我们会大量使用它，因为它为应用的开发阶段提供了一种便捷的方式。我们需要对清单 1-17 中展示的现有 Kubernetes Service 进行的唯一更改，就是将其 `type` 从 ClusterIP 改为 NodePort。通过运行 `kubectl apply -f snippets/chapter1/webserver-svc-nodeport.yaml` 来修改现有的 Service，这将使我们的 Web 服务器可以通过所有工作节点的公共 IP 以及一个随机分配的端口进行访问。在 Minikube 中，我们只需运行 `minikube service webserver`，它就会在 CLI 上显示 Minikube IP 和端口，并打开一个显示 Nginx 起始页的浏览器。

### 什么是 Ingress？

但是，在 Kubernetes 上暴露应用的真正答案是另一种称为 Kubernetes Ingress 的资源类型。清单 1-19 展示了我们的 Web 服务器的 Ingress 是什么样的。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webserver-ingress
spec:
  rules:
    - host: webserver..nip.io
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: webserver
                port:
                  number: 80
清单 1-19
Web 服务器部署对应的 Kubernetes Ingress
```

这是一个非常基本的 Ingress 实现，你可以为其配备各种关于重写的规则。这个 Ingress 仅定义了一个主机名，并连接到相应端口上的 Kubernetes Service。因为我们没有一个可用的域名作为 `host`，所以我们用 Minikube 提供的一个变通方法。你可能注意到早些时候 Minikube 是使用 `ingress addon` 启动的。这让我们可以像清单 1-19 所示的那样暴露应用。只需将文件 `snippets/chapter1/webserver-ingress.yaml` 中的 `host` 值的**加粗**部分替换为你的 Minikube IP 即可。你可以通过运行 `minikube ip` 找到该 IP。然后，通过运行 `kubectl apply -f snippets/chapter1/webserver-ingress.yaml` 创建 Ingress。执行此命令后，你将能够通过浏览器访问 `webserver.<your-minikube-ip>.nip.io` 来访问 Web 服务器。

**注意：** 如果你的 Kubernetes 集群由云提供商托管，你通常会获得一个可用于定义主机名的 Ingress 子域名。当然，如果你希望使用自己的域名和 TLS 证书，这也是可行的。Kubernetes 文档提供了更多相关信息。^(¹³)

##### 有何不同？

Ingress 可以比作一个反向代理，它将来自单个代理服务器 URL 的请求映射到内部 URL，并且通常在你需要将内部主机暴露给外部世界时使用。使用 Kubernetes 的好处是，以高可用方式实现这一复杂度的成本要低得多。此外，它具有高度的自动化和灵活性。

**注意：** Kubernetes 允许使用不同的 Ingress 控制器实现。^(¹⁴) 这些 Ingress 控制器需要先安装，然后才能使用 Ingress 资源。存在一些配置选项，例如重写目标注解，这些选项取决于所选的具体实现。在本例中，我们使用了 Minikube 附加组件自带的 Nginx 实现。^(¹⁵)

那么 Service 呢？它们是新概念吗？好吧，其底层技术 DNS 和负载均衡是众所周知且被广泛采用的技术。Kubernetes Service 的新颖之处在于这些技术的结合、配置的简便性以及实现的轻量级。一个 Service 只是一组由 Kube-Proxy 应用于集群所有节点的虚拟 IP 地址（iptable 规则与连接跟踪的组合），也就是说，背后没有真正的负载均衡器实例，因此开销最小。相比之下，当我们向 Service 的 IP 地址发送请求时，我们的请求将被转发到该 Service 背后的 Pod。根据我们的配置，还可能发生端口映射。由于这些特性，Kubernetes 中的 Service 概念可以被广泛使用。无论是用于由单个 Pod 实现的简单内部微服务，还是拥有数百万终端用户的大型复杂应用，都适用。

为了内容的完整性，让我们也简要了解一下 Job。同样，Job 也是用于一次性、重复性和定时任务的成熟概念。然而，我们会注意到 Job 存在于不同的层面，例如操作系统或应用层面，并且没有真正的标准（除了用于时间调度的 cron 表达式）。Kubernetes 提供了一个框架，用于在容器中运行从简单的 bash 命令到复杂的 Java 程序的任意任务。它帮助你调度任务到计算节点，并跟踪任务是成功还是失败，如果失败，以及应该重复执行多少次。



## 持久卷与持久卷声明

理想情况下，应用应是无状态的，不在本地文件系统中存储任何数据。相反，它们应将数据存储在数据库或配置服务器中。但如果我们在 Pod 内运行数据库或配置服务器，它们就需要持久化存储。对于传统应用以及那些对存储有特殊要求的应用，又该如何处理呢？

当你在容器中存储数据时，数据被保存在属于镜像一部分的容器文件系统中。每次容器重启时，都会实例化一个新的实例，也就是镜像的一个新副本。也就是说，每当你的应用向其中写入数据，例如使用 Lucene^(¹⁶) 或类似技术为文档搜索创建索引时，当下一个容器实例启动时，这些数据就会丢失。

Kubernetes 提供了两种资源类型来解决这个问题。图 1-8 展示了它们。第一种是 `PersistentVolume`（PV），它代表数据卷的抽象。这通常是 Kubernetes 所运行的基础设施提供的共享存储。在 Minikube 中，它就是你本地机器的磁盘。第二种是 `PersistentVolumeClaim`（PVC），顾名思义，它“声明”存储，即绑定到一个 `PV`。最后一步是将其作为卷挂载到我们 Pod 的文件系统中，这可以通过在 Pod 的 YAML 中引用 `PVC` 来实现。

![](img/514847_1_En_1_Fig8_HTML.png)

图 1-8

Web 服务器 Deployment 使用的 `PersistentVolume` 和 `PersistentVolumeClaim`

### 如何使用它们？

如果你使用的是 Minikube，你可以利用动态存储供应。一旦创建 `PersistentVolumeClaim`，它会自动创建 `PersistentVolume`。动态存储供应通常也是云服务商提供的托管 Kubernetes 集群的一部分。但即便如此，你可能仍想手动创建一个具有特定规格的 `PersistentVolume`。运行 `kubectl create -f snippets/chapter1/webserver-pv.yaml` 来创建一个基于宿主机本地存储的卷。卷通常有不同的类型；清单 1-20 中展示的类型称为 `hostPath`。

```
apiVersion: v1
kind: PersistentVolume
metadata:
name: webserver-pv
labels:
type: local
spec:
storageClassName: manual
capacity:
storage: 100Mi
accessModes:
- ReadWriteOnce
hostPath:
path: "/mnt/data"
清单 1-20
持久卷写入宿主机文件系统的 YAML
```

在此示例中，数据存储的路径是 `/mnt/data`，并且可以更改为宿主机内的任何可写文件夹。如前所述，如果你在 Minikube 上运行，可以跳过 `PV` 的创建。

处理持久化存储的第二种资源类型是 `PVC`。其理念是我们的应用可以声明特定类型的存储，包括所需的存储大小。我们可以通过运行 `kubectl create -f snippets/chapter1/webserver-pvc.yaml` 为我们的应用创建一个 PVC。清单 1-21 显示了相应的 YAML 文件。

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: ws-claim
spec:
accessModes:
- ReadWriteOnce
resources:
requests:
storage: 100Mi
清单 1-21
Web 服务器的 PersistentVolumeClaim 的 YAML
```

虽然现在我们可以通过运行 `kubectl get pvc` 或 `kubectl get pv` 来查看 `PVC` 和 `PV`，并观察到，根据你的环境，它要么自行创建了一个新的 `PV`，要么绑定到了手动创建的 `PV` 上，但我们的 Web 服务器 Pod 尚未使用它。清单 1-22 显示了 `kubectl get pvc` 的输出。

```
NAME     STATUS VOLUME           CAPACITY ACCESS MODES STORAGECLASS
ws-claim Bound  pvc-65245b42-... 100Mi    RWO          standard
清单 1-22
列出 Web 服务器的 PersistentVolumeClaim
```

但在我们将其附加到 Deployment 和 Pod 之前，它有什么作用呢？清单 1-22 显示，此声明定义了如何访问存储（RWO = 一次读写，即一次只有一个 Pod 对卷进行读写）以及所需的存储量（100 Mebibyte = 100*1024² 字节）。

现在，让我们通过在我们的 Web 服务器 Deployment 中引用 `PVC`，将 `PV` 挂载到我们的 Pod 中，或者更准确地说，挂载到我们容器的文件系统中。因此，清单 1-23 中的 YAML 包含 `volumes` 和 `volumeMounts` 键，首先引用 `PVC`，然后指定我们想要在容器文件系统中挂载的路径。由于 Nginx 将文件存储在 `/usr/share/nginx/html` 中，我们将卷挂载到这个文件夹。你的 Web 服务器 Deployment 应该仍在运行，因此你可以通过运行 `kubectl apply -f snippets/chapter1/webserver-pvc-deployment.yaml` 来修改它。

> **注意：**
> 虽然将 Web 内容存储在持久卷中会简化修改 Web 内容的过程，但我们将在第 2 章讨论这种方法的缺点。

```
...
spec:
volumes:
- name: html
persistentVolumeClaim:
claimName: webserver-claim
containers:
- name: webserver
...
volumeMounts:
- mountPath: "/usr/share/nginx/html"
name: html
清单 1-23
从 PersistentVolumeClaim 挂载卷的 Deployment
```

如果我们通过 Ingress 或 `minikube service webserver` 打开应用，将会得到一个 403 错误。哪里出了问题？因为我们挂载了新卷到 Nginx `html` 文件夹，覆盖了该文件夹中的所有内容——也包括默认的 `index.html` 文件。让我们将其复制到运行中容器之一的文件系统上。图 1-9 展示了任意一个 Pod 都可以，因为通过 `PVC`，每个 Pod 的容器都连接到了 `PV`。

![](img/514847_1_En_1_Fig9_HTML.png)

图 1-9

三个 Pod 连接到一个 `PVC` 和 `PV`

通过 `kubectl get pods` 获取其中一个 Pod 的名称，然后通过运行 `kubectl cp snippets/chapter1/index.html webserver-**767787b5c7-j4drh**:/usr/share/nginx/html` 将新的 `index.html` 文件复制到 `PV`。用你 Pod 的名称替换命令中粗体标记的部分。

复制过程成功后，索引页面将再次被提供，展示我们新的索引页面。我们现在能够添加新页面并替换现有页面，并且所有这些操作都不会导致我们的 Pod 重启。

##### 有何不同？

在没有 Kubernetes 的情况下，我们是如何解决这些挑战的？我们只是将数据存储在宿主机或共享文件系统中。然而，问题在于，需要在某种预安装任务中创建挂载点，以在应用可以在其宿主机上运行之前准备系统。此外，如果你在单个宿主机（无论是虚拟化还是裸金属）上运行多个应用，你需要通过用户和权限来隔离对这些卷的访问。在 Kubernetes 的世界中，每个应用都在自己的 Pod 中运行，并且只能访问那些已挂载到其容器中的卷。除非以特权模式运行 Pod，否则应用无法访问外部的卷。

# ConfigMap 与 Secret



### 什么是 ConfigMap？

`PersistentVolumes` 允许我们以持久化的方式存储数据，无论是使用数据库还是直接存储在文件系统中。这类数据通常会根据应用程序的读写比率频繁变动。然而，你的应用程序可能还需要处理另一种类型的数据：配置数据。例如，应用程序的数据库连接 URL，或者 Web 服务器中的自定义错误页面。配置数据通常以键值对的形式组织，比如 `database.url=mydatabase:5432`。这类数据的一个关键特征是应用程序会频繁读取，但通常仅由管理员写入。此外，这些值往往依赖于不同的环境。

不同环境的示例包括开发、集成、测试和生产等应用阶段。另外，你可能会将应用部署到具有不同可用服务的不同 `Kubernetes` 集群中，例如，一些运行在云端，另一些运行在你自己的数据中心。在云基础设施中，你可以使用托管的数据库服务；而在你自己的数据中心，则需要自行管理数据库。为了弥合不同环境之间的这些差异，你需要使用特定于环境的配置数据。否则，你就需要构建多个版本的应用，这是应该避免的。

现在让我们看看 `Kubernetes` 如何满足我们对配置数据的需求。你猜对了，是的，这恰恰是另一种你需要使用的资源类型：`ConfigMap`。`ConfigMap` 允许我们以键值对或文件的形式存储数据，并且可以像 `PVC` 一样映射到我们的 `Pod` 中。

### 如何使用？

现在我们来看一个用例。我们希望将 Web 服务器的配置移入 `ConfigMap`，以便 Web 服务器的管理员可以直接访问。清单 1-24 展示了这个 `ConfigMap` 的 `YAML` 格式。

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: webserver-config
data:
  404.html: |

    This page cannot be found

  my.conf: |
    server {
        listen       80;
        listen  [::]:80;
        server_name  localhost;
        location / {
            root   /usr/share/nginx/html;
            index  index.html index.htm;
        }
        error_page   404              /404.html;
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   /usr/share/nginx/html;
        }
    }
清单 1-24
包含 Nginx 配置文件的 ConfigMap
```

我们的 `ConfigMap` 在其定义的 `data` 部分包含两个文件。键等同于文件名：`404.html` 和 `my.conf`。文件内容以内联方式指定，并使用竖线运算符进行转义。如果网页不存在（404 错误：文件未找到），我们希望显示自定义的错误页面。因此，我们指向了 `404.html` 文件。通过运行 `kubectl apply -f snippets/chapter1/webserver-configmap.yaml` 来创建 `ConfigMap`。

现在修改 Web 服务器的 `Deployment`，通过运行 `kubectl apply -f snippets/chapter1/webserver-configmap-deployment.yaml` 来引用并挂载 `ConfigMap` 而非 `PVC`。清单 1-25 展示了相应的 `YAML` 文件。

```
[...]
spec:
  volumes:
  - name: config
    configMap:
      name: webserver-config
      items:
      - key: 404.html
        path: 404.html
      - key: my.conf
        path: my.conf
  containers:
  - name: webserver
    ...
    volumeMounts:
    - mountPath: "/etc/nginx/conf.d/default.conf"
      name: config
      subPath: my.conf
    - mountPath: "/usr/share/nginx/html/404.html"
      name: config
      subPath: 404.html
清单 1-25
在 Web Server Pod 中引用并挂载 ConfigMap
```

这与我们使用 `PV` 时的配置类似；不过，这次我们挂载的不是整个文件夹，而是单个文件。我们从 `ConfigMap` 中选择了 `404.html` 和 `my.conf` 文件，通过它们的键进行引用，并将它们挂载到各自的目标文件中。请注意，我们用 `my.conf` 文件替换了 `default.conf` 文件，以覆盖默认配置。

### 什么是 Secret？

有时，你配置中的某些部分会包含机密数据，例如密码或令牌。针对这种情况，有另一种资源类型称为 `Secret`。`Secret` 的使用方式与 `ConfigMaps` 类似，主要区别在于你需要将数据内容定义为 Base64 编码的字符串。结合集群适当的安全配置（例如，加密你的 `Etcd` 数据库），`Secret` 将被安全存储，未经授权的方无法读取。

### 如何使用？

在我们的 Web 服务器示例中不会使用 `Secret`，但让我们简要看一下清单 1-26 中用于存储凭据的 `Secret` 可能是什么样子。

```
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  username: YWRtaW4=
  password: MWYyZDFlMmU2N2Rm
清单 1-26
Kubernetes Secret 示例
```

##### 有何不同？

现在让我们再次思考一下 `ConfigMaps` 和 `Secrets` 真正新颖和创新的地方。本质上，这个理念被直接集成到平台中，并且可以轻松应用于你的所有应用程序。你无需关心如何存储这些信息，甚至应用程序本身也无需意识到它正在使用来自 `ConfigMaps` 和 `Secrets` 的配置数据。在我们的示例中，我们只是将文件映射到了容器的文件系统中。你也可以将单个属性值映射到环境变量中，然后由你的应用程序进行处理。

#### 命名空间



##### 什么是命名空间？

命名空间在“Kubernetes 架构”一节中已经提到过。但到目前为止，我们只使用了名为`default`的隐式命名空间，以及 Kubernetes 控制平面组件运行的`kube-system`命名空间。不过，我们可以通过运行`kubectl create ns dev`为我们的项目创建一个名为`dev`的新命名空间。拥有管理员权限后，我们也可以通过运行`kubectl get ns`列出所有命名空间。我们会发现，除了`default`和新创建的命名空间之外，还存在其他命名空间。我们已知的一个是用于 Kubernetes 内部资源的`kube-system`命名空间。但命名空间具体是什么呢？

> **注意**  
> 大多数 Kubernetes 资源类型都是有命名空间的，但并非全部。`PersistentVolume`就没有命名空间，也就是说，它总是在全局范围内定义，并且可以被与声明所在命名空间无关的`PersistentVolumeClaim`所使用。

首先，它是用于区分资源名称的独立空间。我们可以在另一个命名空间中创建一个同名的 Pod 而不会出现命名冲突。Kubernetes 服务也是如此。我们可以在新命名空间中创建另一个名为`webserver`的服务。但是，如果存在两个同名的服务，我们之前在上一节中运行`curl`的 Kubernetes Job 如何知道要访问哪一个呢？当我们用 Job 运行`curl`时，我们利用了内置的 DNS 服务。实际的完全限定域名 (FQDN) 是`http://webserver.default.svc.cluster.local`。然而，如果我们只是有不同的命名空间，甚至不需要使用完全限定域名，简单的`http://webserver.default`或`http://webserver.dev`就足够了。可以尝试运行`kubectl apply -f snippets/chapter1/curl-job-service-fqdn.yaml -n dev`来验证，该命令会在`dev`命名空间中部署 Job，并向运行在`default`命名空间中的 Web 服务器发送成功的 HTTP 请求。要查看 Job 的日志，请确保在命令后添加`-n dev`参数。

我们如何将这个概念应用到我们的应用程序中呢？例如，我们可以将应用程序多次部署到 Kubernetes，以代表不同的阶段，如开发、集成、测试和生产，我们将在第 5 章中讨论。每个阶段可以托管一个包含不同配置的`ConfigMap`。假设我们有一个尝试连接数据库的应用程序，在开发阶段，我们可以只指向 Kubernetes 集群内的一个简易开发数据库；在生产阶段，则指向 Kubernetes 外部的数据库集群。这可以通过两个不同的`ConfigMap`来实现，每个`ConfigMap`位于各自的命名空间中并包含不同的值，例如，一个名为`database.url`的键。

##### 有何不同？

命名空间是一个你会在许多框架和技术（如 XML 命名空间）中遇到的概念。然而，在 Kubernetes 中，命名空间不仅可用于解决命名问题。它还是定义基于角色的访问控制（RBAC）、网络策略（防火墙规则）以及实现整体隔离的边界。例如，`ConfigMap`和`Secret`都不能在命名空间之间共享。总之，命名空间允许我们将各个租户或环境相互隔离开。

#### 其他概念

到目前为止，我们还没有详细讨论许多其他的资源类型。让我们简要地看一下其中的四个：其中两个（`NetworkPolicy`、`DaemonSet`）在本书中或多或少也会扮演角色，另外两个（`CronJob`和`StatefulSet`）则与我们已介绍过的资源类似：

- `NetworkPolicy` – 一种用于在网络层定义 Pod 间通信防火墙规则的资源。例如，我们可以根据不同的协议、端口、命名空间和 Pod 来定义规则。

- `DaemonSet` – 一组在每个 Kubernetes 节点上部署的 Pod。这确保了该 Pod 也会被放置在新创建（Provision）的 Kubernetes 节点上。我们在讨论 Kube-Proxy 时简要提到过它。

- `CronJob` – 与 Job 类似，但通过 cron 表达式进行调度，例如，如果我们想每周日晚上 9 点启动一个批处理任务。

- `StatefulSet` – 一种类似于`ReplicaSet`的资源；但它是用于有状态应用的，这类应用需要例如静态的 Pod 名称或每个 Pod 实例拥有独立的数据卷。



## 总结

我们现在已经了解了什么是 Kubernetes，以及 Kubernetes 如何帮助我们以高可用的方式运行和管理应用程序。通过使用 YAML 描述的少量资源，Kubernetes 就能为管理、部署和运行应用程序提供真正的价值。这些资源都是基于文本的，非常适合与应用程序的相应源代码一起放入源代码仓库中。现在，我们能够将诸如负载均衡、复制等运行时方面描述为代码。我们已通过一个小型 Web 服务器示例（仅提供静态 Web 内容）对此进行了演示。

希望此刻的你已经对亲自动手实践 Kubernetes 充满好奇与渴望。尽管你已经掌握了大量关于 Kubernetes 资源的知识，但这仅仅是为理解其对应用程序实际设计与编码的影响奠定了基础。因此，在下一章中，我们将开始考察一个由多个组件组成的真实分布式应用程序。我们会以 Web 服务器为基础，利用 AngularJS^(17) 交付前端代码，并添加额外的后端组件。此外，我们还将把视野从运行时阶段扩展到应用程序生命周期的其他阶段，从规划和设计开始。

既然我们已经具备了开启 Kubernetes 原生开发之旅所需的基本工具，那么让我们沿着图 1-10 的路线，快速预览一下接下来的内容。该图展示了整个软件生命周期的不同阶段，而 Kubernetes 将在其中发挥作用。第一个阶段是规划/设计阶段，这将在下一章中讨论。在此阶段，我们在开始实际编码之前，会将功能性和非功能性需求映射到架构上。为了充分发挥 Kubernetes 的优势，我们将讨论应用程序的几个设计和技术决策。我们会发现，Kubernetes 为设计微服务提供了极大的灵活性，因为它允许我们在必要时将应用程序分解为开销极小的微小组件。此外，它还简化了这些组件的管理和扩展。

![](img/514847_1_En_1_Fig10_HTML.png)

**图 1-10** 应用程序生命周期阶段

当明智地选择了设计和技术后，我们就可以开始使用自己选择的语言进行编码。这将是第 3 章的主题。为了进行编码、测试和调试，我们需要重新思考我们的开发工具集以及实际进行代码开发的地点。我们是应该像以前一样进行开发，然后将生成的工件直接放入 Kubernetes 中？还是可以直接在 Kubernetes 上编写代码？至少有一个挑战可以通过后者来解决：我们可以缩小开发环境和生产环境之间的差距，从而摆脱“在我的机器上能运行”的窘境。

我们不仅会考虑如何为 Kubernetes 开发以及在 Kubernetes 上开发应用程序代码，在第 4 章中，我们还将展示如何利用 Kubernetes 的可扩展性来为应用程序带来优势。

在构建阶段，我们将把代码转化为可执行的工件。在 Kubernetes 的世界中，这意味着最终将代码转换成一个容器镜像，并附带一组 YAML 清单。将工件打包到容器镜像中有不同的选项和变体。在第 5 章中，我们将学习如何通过利用 Kubernetes 作为基于容器的构建平台，以持续的方式实际构建容器镜像，以及如何持续部署它们。

应用程序在 Kubernetes 中运行，并可供最终用户使用。太棒了！但在运行时阶段，Kubernetes 还能为我们做些什么呢？答案是：非常多！例如，它可以提高应用程序的韧性和可扩展性。在本书的最后一章中，我们将利用前面各章获得的所有知识，让应用程序的安装、操作和配置变得轻而易举！

现在，让我们将视角转回设计阶段，这是下一章的内容。你将学到大量关于适用于 Kubernetes 原生应用程序（特别是 Local News 应用程序）的架构和技术决策的知识。此外，我们还将讨论如何满足典型的非功能性需求，例如可扩展性、安全性或模块化。

**脚注**  
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17

# 2. 应用设计决策

在第 1 章中，我们概述了 Kubernetes 出现所带来最相关的变化，并为你使用 Kubernetes 提供了良好的开端。

在本章中，我们将从软件和系统架构的角度开始讨论分布式应用程序。在此基础上，我们将演示**六边形架构**和**领域驱动设计**如何帮助你系统地构建软件，然后（在系统层面）这些软件可以作为独立服务在 Kubernetes 上运行。由此，我们将确定需要做出的几个技术决策：选择合适的编程语言/平台，并采用适当的打包方法。

由于本书中本章的理论性最强，我们将从一个运行的示例开始，以说明如何将这里描述的概念应用到实际应用程序中。本书的后续章节都将使用此应用程序。

阅读本章后，你将了解可以应用于自己应用程序的最有用的架构风格。此外，你将有信心为该应用程序选择正确的技术。最后，你将准备好编写出你的第一行代码，以便在 Kubernetes 上运行应用程序。



## 本地新闻应用

为了让我们的设计和技术决策更加具体，我们将首先介绍一个名为“本地新闻”的示例应用。该应用将贯穿全书，作为一个贯穿始终的示例。其源代码可以通过本书的 GitHub 仓库访问（请参阅本书产品页面 [www.apress.com/978-1-4842-7941-0](http://www.apress.com/978-1-4842-7941-0)）。您可以使用命令 `git clone https://github.com/Apress/Kubernetes-Native-Development` 将仓库克隆到本地机器。

本地新闻应用是一个在地图上呈现新闻的 Web 应用。每条新闻在地图上的位置取决于新闻文本中提及的地点。例如，一篇新闻的标题可能是：“下周日，法兰克福将举办博物馆河滨节”。本地新闻应用将基于自然语言处理（NLP）分析文本，找出新闻提及的是法兰克福，并将其放置在地图上的法兰克福市。图 2-1 展示了本地新闻应用用户界面的截图。图钉代表相应的新闻，当用户点击它时，将显示该新闻的详细信息。

![](img/514847_1_En_2_Fig1_HTML.png)

图 2-1

本地新闻应用用户界面

让我们更深入地了解该应用的逻辑组件构成。图 2-2 描绘了它们之间的协作关系。请注意，虚线边框表示外部组件，而实线边框表示属于应用内部的组件。

![](img/514847_1_En_2_Fig2_HTML.png)

图 2-2

构成本地新闻应用的组件（实线：内部组件，虚线：外部组件）

首先，有一个 `Feed-Scraper`，它定期轮询一组给定的新闻源，并将新闻数据（如标题和描述）发送给 `News-Backend`。`News-Backend` 首先将新闻数据存储在数据库中，然后向 `Location-Extractor` 发送请求，以分析文本、提取地名（只考虑找到的第一个地名），并将其返回给后端。响应中将包含该地点的经纬度，这些信息随后会被添加到原始新闻数据中，并更新到数据库。如果用户想查看带有新闻的地图，他们可以使用 `News-Frontend`。这个 Web 应用通过向 `News-Backend` 请求位于地图当前剪裁边界内的新闻，来渲染带有新闻的地图。后端查询其数据库，并返回带有已存储位置的新闻。前端在地图上标记新闻的位置，如果用户将鼠标悬停在这些标记上，他们将看到新闻文本。

如果你的 Minikube Kubernetes 仍在运行，你可以立即启动该应用。如果你尚未克隆 Git 仓库（例如，按照第 1 章的示例操作），请立即按照清单 2-1 所示进行操作。

```
git clone https://github.com/Apress/Kubernetes-Native-Development
```
清单 2-1  
克隆 Git 仓库

图 2-2 中绘制的五个实线组件已作为容器镜像打包在 Quay.io 容器注册表中，并可以随时部署。您可以在文件夹 `k8s/plain-manifests` 中找到相应的 YAML 清单。

**注意**  
您应该已经从前一章了解了清单最重要的方面。如果 YAML 清单中有您尚不了解的部分，可以访问 Kubernetes 文档^(¹⁸)并搜索相应的资源类型，例如 `Deployment` 或 `ConfigMap`。

现在运行清单 2-2 中的命令，将这些文件全部应用到您的本地 Kubernetes 集群。请注意，您可以从文件 `snippets/chapter2/commands-chap2.md` 中复制本章的所有命令。

```
kubectl apply -f k8s/plain-manifests/
minikube -n default service news-frontend --url
```
清单 2-2  
克隆 Git 仓库

最后一条命令将打印出 URL，您可以在首选浏览器中打开它，渲染出类似图 2-1 所示的地图。

**注意**  
Quay.io 是 Red Hat 提供的公共容器注册表。您可以创建公共和私有仓库。

### 架构决策

Kubernetes 是一个分布式系统，用于在其上运行和管理分布式以及非分布式应用。在第 1 章的架构部分中，我们了解到 Kubernetes 的分布遵循集群方法，即由一组管理节点和计算节点构成系统。前者负责管理系统，后者用于实际运行您的应用。Kubernetes 将您的应用调度到一个或多个适合工作负载（例如，就内存消耗而言）的计算节点上运行。然而，应用实际运行在哪个节点上无关紧要，因为 Kubernetes 会向最终用户隐藏这一点，例如，通过将请求路由到相应位置。因此，Kubernetes 在运行分布式应用时大大降低了复杂性。

这并不一定意味着一个应用仅仅因为运行在 Kubernetes 上就必须是分布式的。更重要的是您的应用是否能从分布式中受益。使应用分布式的一个原因是能够进行扩展。通常有两种扩展类型：垂直扩展和水平扩展，如图 2-3 所示。垂直扩展，即向单个服务器增加计算、内存、存储或网络等资源，受到底层硬件的限制。相比之下，水平扩展意味着将应用分布到不同的服务器上，因此更加灵活和强大。例如，这使得可以使用通用硬件而不是高端机器来托管应用。此外，水平扩展不仅让我们能够按规模扩展，还能按地理区域扩展，即，将我们的应用放置在离客户端地理上较近的服务器上。拥有应用的多个副本不仅允许处理更多请求，还提高了其可用性，即，如果底层服务器之一发生故障，至少还有另一个副本可以继续处理请求。

![](img/514847_1_En_2_Fig3_HTML.png)

图 2-3

垂直扩展与水平扩展



### 将应用程序拆分为子组件

到目前为止，我们都将应用程序视为一个单一的原子级组件，可以部署在集群的不同节点上。然而，如果我们从系统层面转向软件架构层面来审视，就会发现这个组件很可能由多个逻辑子组件构成，也就是实现部分功能的模块。每个组件提供接口给其他组件，同时也消费其他组件的接口。此外，与不同模块正交，我们可以将代码组织成不同的逻辑层，例如表示层、业务层和数据访问层。图 2-4 以我们的本地新闻应用程序为例，展示了潜在的模块和层。

![](img/514847_1_En_2_Fig4_HTML.png)

图 2-4

软件架构 – 模块与层

**注意**

软件架构与系统架构。软件架构描述的是软件在构建时的组成方式，例如存在哪些包和类。相比之下，系统架构描述的是软件系统在运行时的组成方式，例如存在哪些服务器、网络和通信方式，以及软件如何映射到这些构建模块。你也可以将系统架构视为软件架构的一个实例。^(¹⁹)

这里有三个模块：基于角色的访问、新闻和位置。每个模块都涵盖了整个功能的某个特定方面。每个模块都可以在逻辑上划分为前面提到的三个层。如果我们放大来看，会看到不同的类映射到特定的模块和层。例如，基于角色的访问模块的表示层包含了两个控制器类，分别用于用户和角色，它们属于表示层。模块和层构成了一个二维矩阵，也就是说，每个类都归属于特定的模块和层。根据应用程序的大小和复杂性，甚至可能存在更多的维度。

现在，让我们回到系统架构层面。沿着我们的维度，我们现在能够将逻辑模块和层映射到运行时组件。将应用程序拆分为运行时组件也称为水平分布，而沿着层进行拆分通常称为垂直分布。注意不要与垂直和水平扩展混淆！根据应用程序的大小，甚至可以将两种方法结合起来。图 2-5 展示了垂直和水平分布的示例。

![](img/514847_1_En_2_Fig5_HTML.png)

图 2-5

系统架构 – 水平与垂直分布

在左侧，您可以看到三个组件：前端、后端和数据库，它们作为独立的 Pod 分布在三个 Kubernetes 节点上。这是一个垂直分布的示例，它允许后端独立于前端（和数据库）进行扩展。在右侧，您可以看到图 2-5 中的模块已被部署为独立的组件，即分布在多个 Kubernetes 节点上的 Pod。这使我们能够独立地扩展各个模块，例如，如果基于角色的访问模块负载增加（因为它参与了发送给应用程序的大部分请求），我们可以单独扩展它。

现在的问题是，我们如何在软件架构层面组织应用程序，又如何在系统架构层面进行组织？为了为您的应用程序找到系统性的答案，我们推荐两种方法：针对系统架构层面，我们将使用一种名为*领域驱动设计*的软件开发方法；针对软件架构层面，我们将使用一种名为*六边形架构*的架构模式，下面将对此进行描述。

### 六边形架构 – 如何组织我们的源代码？

六边形架构——也称为端口与适配器——是由 Alistair Cockburn^(²⁰) 开发的一种架构模式，旨在将领域代码与技术实现细节分离。采用六边形架构的应用程序包含多个松散耦合的组件。包含领域代码的组件被称为应用核心，位于此架构的中心。其理念是核心不依赖于其环境，并且只实现纯粹的领域概念。这有助于通过省略技术细节，使核心更加抽象、更贴近业务。此外，它还能很好地抵御技术变更，从而为随周边技术共同演进做好了准备。例如，如果持久化或前端技术发生变化，理想情况下不会对核心产生影响。核心及其周边技术通常用一个六边形来表示，这也成为了该架构的名称来源。图 2-6 展示了采用六边形架构设计的本地新闻应用程序。

![](img/514847_1_En_2_Fig6_HTML.png)

图 2-6

作为六边形架构的新闻后端组件

周边的技术组件，如数据库、与外部组件的接口或前端，充当着环境的适配器。例如，可能存在一个关系型数据库管理适配器用于与数据库通信。不同的组件通过端口相互连接。每个端口结合给定的协议，允许定义一个抽象的 API，然后可以通过相应的技术手段来实现，例如 REST 调用（如果我们决定将组件运行在不同的容器中）、方法调用（如果我们决定将组件作为特定编程语言的模块运行），或者事件驱动机制，仅举几例。

现在，让我们看看按照图 2-6 定义，作为六边形架构的新闻后端是如何组织的。核心包含领域模型（例如，表示新闻数据及其方法的 `News` 类）和服务类（例如，用于协调不同适配器以实现特定操作的 `NewsService`），这些定义了应用程序的业务逻辑。共有四个适配器：前端适配器、持久化适配器、供稿适配器和位置提取适配器。前端适配器和供稿适配器提供接口，供新闻前端组件和供稿抓取组件分别消费。因此，它们都定义了向外界提供 REST API 的控制器类，即它们实现了映射到不同 URL 路径上特定 HTTP 方法的 Java 方法。持久化适配器包含所有依赖于关系型数据库的类，例如 `JDBC`^(²¹) 仓库类，用于封装数据库访问代码。位置提取适配器通过 API 调用消费相应的外部服务。

带箭头的线表示组件之间的依赖关系。您应该已经注意到，核心不依赖于任何其他组件/适配器，这在回想到我们在“将应用程序拆分为子组件”一节中讨论的经典分层架构时（例如，服务层依赖于数据访问层）是相当引人注目的。我们现在将更仔细地研究如何实现这一点。更具体地说，我们可以在图 2-2 中识别出两个独立的控制流。第一个由供稿抓取组件在拉取新的 RSS 供稿时触发。第二个由想要在前端应用程序的地图上渲染新闻的最终用户触发。



让我们深入探讨 RSS 订阅源场景的细节。首先，提供的 Feeds REST API 由`Feed-Scraper`组件调用，新的订阅项被交付给`FeedsController`类。其次，为了存储新闻，控制器将调用委托给`NewsService`，后者又将其转发给`NewsRepository`。存储新闻后，`Location-Extractor`适配器调用`LocationExtractorService`，该服务通过调用`Location-Extractor`组件的 REST API 来分析新闻描述以查找其中的位置信息。它会返回发现的位置名称和地理坐标，并将它们交付给`NewsService`。`NewsService`将位置添加到`News`实体中，并再次使用`NewsRepository`更新数据库中的记录。

通常，如果依赖关系遵循上述控制流，那么`NewsService`将依赖于`NewsRepository`，这显然违反了我们的依赖规则（同样的情况也适用于`Location-Extractor`适配器）。然而，在面向对象的语言中，我们可以从存储库类中提取一个接口。我们不依赖像`NewsRepositoryJdbc`这样特定于实现的存储库类，而是通过多态性在其接口上调用存储库方法。我们的核心现在只依赖于存储库接口，而我们又将这个接口作为应用程序核心模块的一部分。存储库实现类（例如`NewsRepositoryJdbc`）实现了这个接口，因此依赖于它，这并不违反依赖方向（所有适配器可以依赖于核心，反之则不然）。我们刚刚应用的原则称为依赖反转原则（DIP）^(²²)，如图 2-7 所示。

![](img/514847_1_En_2_Fig7_HTML.png)

图 2-7

用于核心/持久化的依赖反转原则

我们可以将同样的原则应用于`Location-Extractor`适配器；然而，这里还有一个额外的挑战。为了与外部服务通信，我们必须遵守相应服务定义的数据模型。如果在提取的接口内部使用这个模型，那么我们的核心就会再次引入对相应适配器模块的依赖。为了避免这种情况，我们可以为此引入一个额外的适配器类（可以参考四人帮（GoF）适配器模式^(²³)）。清单 2-3 演示了在 Java 语言中结合适配器模式使用 DIP 的方法。与前面的方法类似，我们首先定义接口`TextAnalyzerService`并将其移动到核心包中。但是，我们不能在不考虑外部服务接口的情况下定义一个任意接口，因此我们定义了第二个名为`LocationExtractorClient`的接口。这个接口被称为客户端接口，并作为外部服务的存根类。为了桥接这两个接口，我们编写了另一个名为`LocationExtractorAdapter`的类，它实现了第一个接口`TextAnalyzerService`，并注入了由 Microprofile REST Client^(²⁴)库自动提供的客户端存根实例。`getLocation`方法调用客户端，并将`AnalysisResult`类型的结果转换为`NewsTextAnalyzerService`接口所期望的`String`类型结果。

```
package com.apress.kubdev.news.core;
public interface TextAnalyzerService{
Optional getLocation(News news);
}
package com.apress.kubdev.news.extractor;
@Path("/")
@RegisterRestClient
public interface LocationExtractorClient {
@GET @Produces({ MediaType.APPLICATION_JSON })
Map analyzeText(@QueryParam("text")
String text);
}
@ApplicationScoped
public class LocationExtractorAdapter implements
TextAnalyzerService {
@Inject @RestClient
LocationExtractorClient extractorClient;
@Override
public String getLocation(News news) {
Map results =
extractorClient.analyzeText(news.getDescription());
if (!results.isEmpty()) {
return extractFirstLocation(results, 1);
} else {
return Optional.empty(); }
}
}
清单 2-3
Java 中的依赖反转与适配器
```

我们在此用于管理六边形架构依赖关系的方法遵循了 Robert C. Martin 在其整洁架构^(²⁵)方法中定义的一些原则，不过这里只讨论了其中的一小部分。该方法有助于解耦我们的应用程序组件，无论我们决定将它们运行在同一个组件（例如核心和持久化）内还是作为独立的组件（`News-Backend`和`Feed-Scraper`）。在前一种方法中，端口通信通过方法调用实现；而在后一种方法中，则基于远程通信（如 REST API 调用）实现。

我们现在有了一个完美的基础来定义我们应用程序的软件架构。然而，我们如何决定哪些组件应该映射为可独立部署的服务呢？这就引出了下一个主题。



### 领域驱动设计——通往微服务之路？

领域驱动设计¹（DDD）是一种旨在交付高质量应用程序设计的软件开发方法。它强调将代码的结构和语言与业务领域相匹配，即，将真实的业务术语应用到你的类、方法和属性中。这种应用于代码和领域模型的通用语言被称为**统一语言**。在 DDD 中，我们区分两个阶段：战略建模阶段和战术建模阶段，下文将对此进行详细阐述。

在实现应用程序时，你通常会尝试解决特定业务领域中的问题。在战略建模阶段，你将把领域划分为子领域，并将其映射到**限界上下文**。每个限界上下文可能包含无关的概念，但也可能与其他上下文共享概念。DDD 的目标并非为整个领域提供一个单一的大规范模型，而是为每个限界上下文定义一个模型。

让我们看一下图 2-8 中描绘的新闻领域上下文地图。它定义了若干子领域：核心领域、位置提取器和源，由虚线分隔。限界上下文由实线标记，可以跨越多个子领域（在我们的示例中并非如此），或者单个子领域内可能存在多个限界上下文，如位置提取器领域所示，它包含一个用于文本分析的上下文和一个用于地理名称（一个外部上下文，因为我们不自行实现，而是使用第三方服务）的上下文。每个限界上下文可以与由连接线表示的另一个上下文集成。如果我们放大其中一个上下文，我们会看到不同的概念，例如新闻限界上下文中的*新闻*和 RSS 源限界上下文中的*RssFeed*。也有一些名称相同的概念，例如*位置*，它同时存在于新闻上下文和位置提取器上下文中。然而，它们的含义及结构有所不同，并且会随着应用程序的进一步开发而独立演进。

![图 2-8](img/514847_1_En_2_Fig8_HTML.png)

**图 2-8**
提供领域和限界上下文高层视图的上下文地图

限界上下文是界定独立可部署系统组件或服务的一个良好候选。然而，一个限界上下文也可能被拆分成若干子组件。现在让我们看看单个限界上下文的内部分析，并应用战术设计。接下来，我们将简要阐述其不同的构建块。

**实体**是一个唯一对象，其数据可以随时间变化。尽管对象的数据在很长一段时间内可能发生巨大变化，但它仍然可以通过其稳定的唯一标识符进行识别。实体的变化可能遵循一个明确定义的状态机，该状态机允许/禁止某些状态转换。一个实体不应是贫血的，也就是说，它不应只是一个纯粹的数据容器，还应以操作其封装数据的形式展现行为。`News` 类是实体的一个例子。

**值对象**是一个没有唯一标识符的不可变对象。它不是一个唯一对象，而仅能由其属性的组合来表示。因此，值对象可以通过值相等性进行比较。新闻限界上下文中的 `Location` 类是值对象的一个例子。它仅由经度和纬度（浮点数）定义。

**聚合**是实体和值对象的一个集群或图。它定义一个称为聚合根的单一根实体，用于导航到图中的所有其他对象。聚合形成了一个一致性边界，即对一个或多个对象的修改将在单个事务中执行。聚合也可以引用其他聚合，但不通过对象引用，而是通过标识符引用。这实现了松耦合和高内聚。也就是说，当跨聚合边界操作时，例如，在修改或读取来自不同聚合的对象时，为了通过放宽一致性来维持可伸缩性，例如，最终一致性可能就足够了。本质上，单个聚合可能是独立可部署系统组件或服务的一个良好候选。

每个聚合都有其自己的**仓库**，用于将其对象图的状态存储在存储位置（例如数据库）中。一个仓库存储一个对象集合，这些对象可以通过它们的聚合根进行管理（创建、读取、更新、删除）。例如，如果我们将 `News` 类定义为我们的聚合根，我们可以通过我们的 `NewsRepository` 来管理 `News`。但是，不可能直接通过仓库管理 `Locations`。相反，`Locations` 总是与它们所属的 `News` 一起管理。例如，我们可以直接要求仓库返回所有 `News`，但对于 `Locations` 则不行。

图 2-9 中的类图描绘了我们目前为止学到的概念。`News` 是一个实体，也是聚合根，它定义了一个位置作为存储经度和纬度的值对象。可以使用 `findById` 方法从数据库检索 `News`。

![图 2-9](img/514847_1_En_2_Fig9_HTML.png)

**图 2-9**
本地新闻应用中的聚合/实体、值对象和仓库

DDD 中的**服务**以一个或多个无状态操作的形式封装领域的业务逻辑。尽管实体或值对象也可能实现业务逻辑，但通常需要编排若干其他对象，例如用于持久化对象的仓库或其他服务，这些逻辑最好在单独的服务类中管理，而不是在实体本身内部。

清单 2-4 中展示了一个**服务**的例子，其中显示了 `NewsService` 的代码。它定义了一个 `createNews` 方法，该方法是事务性的，即所有数据库操作（`newsRepository.create` 和 `update`）都在一个数据库事务的上下文中执行，具有全有或全无的语义。在此方法中，使用了仓库和用于消费位置提取器组件的 REST 客户端（`TextAnalyzerService`）来实现业务逻辑。

```java
@ApplicationScoped
public class NewsService {
@Inject NewsRepository newsRepository;
@Inject TextAnalyzerService newsTextAnalyzer;
@Transactional
public News createNews(News news) {
assertNewsNotExists(news);
News created = newsRepository.create(news);
Optional analysisResult =
newsTextAnalyzer.getLocation(created);
News pinnedtoLocation = analysisResult
.map(r -> created.pintoLocation(r))
.orElse(created);
return newsRepository.update(pinnedtoLocation);
}
...
}
```

**清单 2-4**  
`NewsService` 作为 DDD 服务的一个例子

**模块**是一组高度内聚对象的命名容器，通常包含一个或仅少数几个聚合。模块与其他模块松耦合。Java 中模块的一个例子是 `package`。

¹ 译注：原文中上标数字与末尾的参考文献序号对应，此处保留原格式。

  
`Domain events`捕获了领域中发生且领域专家关注的动作。事件可由服务内部的业务逻辑触发，因此服务是领域事件的潜在发布者，其他服务或聚合体可作为特定类型事件的订阅者。领域事件的示例包括在清单【2-4】中的`createNews`方法末尾成功创建的新闻，该事件随后可被潜在消费者消费。

实现这一点的一种方式是基于《设计模式》一书的观察者模式。`NewsService`充当主题，而观察者可被注册。

最后，DDD 中的工厂与《设计模式》中已知的建造者、抽象工厂和工厂方法模式类似，它有助于将创建复杂对象（如聚合体）实例的逻辑转移到另一个类中。

图【2-10】展示了战术设计，其中将前述多种构件块应用于新闻限界上下文。`News`实体类代表相对较小的聚合根，它仅管理另一个表示新闻位置的值对象。该信息是可选的，并通过`NewsRepository`存储在关系型数据库中。`NewsService`使用该存储库来实现业务逻辑。图【2-10】中描绘的所有类共享同一个包，因此属于同一模块。请注意，用于限界上下文的内部架构可以是上一节描述的五边形架构。理论上，每个限界上下文都可以实现为具有自身端口和适配器的五边形架构。

![图 2-10](img/514847_1_En_2_Fig10_HTML.png)

图 2-10 新闻限界上下文的战术设计

### 微服务——完美的匹配？

现在我们已经学习了如何通过一方面应用领域驱动设计将领域概念映射到代码，另一方面应用五边形架构将软件划分并组织为逻辑模块，从而结构化我们的软件。此时你可能会问：我究竟应该依据什么标准将逻辑模块和层映射到运行时组件？这就是微服务的用武之地，因为微服务本质上代表了一种特定类型的运行时组件。

#### 服务的独立性

微服务的理念是将应用拆分为多个松散耦合的服务，这些服务可以独立开发、部署、运行、更新和扩展。为实现这一点，每个微服务运行在自己的进程中。

微服务与容器的关系，就像三明治与餐盒对于学生一样。你可以直接把三明治扔进书包，或者用其他东西包裹它，但餐盒才是完美的容器。微服务与容器的情况几乎相同，如图【2-11】所示。容器是实现这一目标的完美载体——每个微服务应在其自己的容器中运行，并附带自身的依赖项，作为一个自包含单元。现在让我们深入探讨独立性的不同方面。

![图 2-11](img/514847_1_En_2_Fig11_HTML.png)

图 2-11 微服务与容器——完美的匹配

微服务可以彼此独立开发。这意味着一个微服务由且仅由一个软件团队开发。该团队可以决定用于服务实现的语言、框架和运行时。根据微服务的大小，一个团队也可能开发多个服务。例如，要实现位置提取器组件，可能需要能够构建机器学习模型的专家；而对于新闻后端，则需要熟悉如何构建位置感知数据库模型的数据库专家。这两个领域需要不同的技能以及不同的技术和语言。

微服务可以彼此独立部署。因此，部署频率可以提高，因为我们只需将较小的软件模块推过流水线。由于代码量减少，我们可以预期构建（编译源码、打包、运行测试、静态代码分析等）的速度会比重量级单体应用快得多。例如，如果我们仅为新闻后端添加一个新功能，只需编译、构建、测试并重新部署新闻后端组件即可。

微服务可以彼此独立运行。每个服务运行在自己的进程中，必须通过进程间通信（当运行在同一主机上时）或网络通信（当运行在不同主机上时）来访问其他微服务。一方面，服务通过远程 API 调用实现松散耦合；但另一方面，通过网络进行通信对服务来说并非透明，这可能导致更高的传输延迟、潜在的不可靠性以及更低的带宽等问题。调用远程方法与调用本地方法并不相同。在最坏的情况下，为了服务单个用户请求，会构建冗长的服务链，这会使问题更加严重。在我们的本地新闻应用中，通过松散耦合，我们只需更新 Feed-Scraper 组件，即使该服务经历短暂的停机，也不会对其他服务（如后端、前端或位置提取器组件）产生任何影响。

微服务可以彼此独立更新或变更。更新可能是由库或底层操作系统中的通用漏洞披露触发的；而变更则可能由业务方的新需求引发，这些需求需要在我们的服务中实现。为了使微服务的变更对其消费者（如其他微服务或最终用户）可见，我们需要重新部署它们。

此外，如果我们做得正确，微服务的行为就像工厂流水线上的工作站。但它们甚至比亨利·福特的流水线更具优势：每个工作站（微服务）都可以独立且快速地扩容和缩容，无需在需求下降或增长时裁员或招聘新员工。服务的扩展还取决于需求。需求会产生大量请求，这些请求很可能在各微服务之间分布不均。在我们的本地新闻应用中，我们有一个持续不断读取的 feed 流，因此 Feed-Scraper 的需求相对较低且可预测。然而，对于新闻后端和新闻前端，我们预计需求会相对较高且波动较大，具体取决于采用我们服务的用户数量。此外，每个微服务根据其完成工作的复杂性，可能具有不同的吞吐量（例如每秒请求数）。例如，在我们的本地新闻应用中，Feed-Scraper 仅读取 RSS 流并将其推送到新闻后端；而位置提取器组件需要进行资源密集型的自然语言处理，前者的吞吐量远高于后者。这两个示例都证明了独立扩展微服务的必要性。



#### 服务的规模

微服务的合理规模难以界定。此外，随着服务演进（例如增加新功能），其规模也可能发生变化。接下来我们将探讨服务规模带来的不同影响。

小型服务能提升其*可理解性*，因为理想情况下，理解代码只需了解较小的代码库。但这同样取决于限界上下文或聚合（DDD）与服务之间的映射方式。若映射方式欠佳，小型服务反而可能削弱可理解性，因为开发者必须理解其他服务才能明白该服务的功能。

小型服务可能导致更多*远程通信*。这很关键，因为在此情况下，性能和可靠性取决于网络质量。此外，分布式系统本质上比单体系统更复杂。要缓解这一问题，功能到服务的映射再次起到关键作用。如果设计导致过长的服务调用链，将影响性能和可靠性。但若我们能在服务与用户用例之间实现完美匹配，就能将通信开销降至最低。图 2-12 展示了三条服务链 A、B、C。A 和 B 是信息流分析用例的两种可选方案。*A*代表我们在本地新闻应用中实际实现的服务链，长度为四，因此网络延迟和所有服务的处理时间会叠加。此外，若四个服务中任一个宕机，信息流分析将完全中断。在*B*方案中，我们将调用 Geonames API 将地名转换为坐标的职责转移至 News-Backend 服务，从而缩短了链长度。但链长度仍为四，延迟相同。不过这次由 News-Backend 统一控制 Location-Extractor 和 Geonames 服务的调用。在此场景下，我们并未获得直接优势，因为两个服务仍需依次调用。只有当 Location-Extractor 和 Geonames API 可以并行调用时，*B*方案才比*A*方案有明显优势。而*C*方案显然优于*A*和*B*，因为它仅需两个服务，错误率更低，延迟也更小。C 方案之所以只有两个服务，是因为 Location-Extractor 和 Geonames API 被实现为 News-Backend 的一部分。

![](img/514847_1_En_2_Fig12_HTML.png)

图 2-12

本地新闻应用展示的不同服务链

注释

Peter Deutsch 提出的分布式计算谬误^( ²⁸^) 包含以下错误假设：

- 网络是可靠的。
- 网络是安全的。
- 网络是同质的。
- 拓扑结构不会改变。
- 延迟为零。
- 带宽是无限的。
- 传输成本为零。
- 只有一个管理员。

许多小型服务可能更*难以重构*，因为代码分散在多个通过远程 API 解耦的源码项目中。只要所有代码都在同一项目中，集成开发环境（IDE）就能协助开发者进行重构管理。例如重命名服务方法的输出参数类型，IDE 会在项目内找到该类型的所有引用并相应替换。即使手动操作，在静态类型语言中，IDE 至少能在编译时发现因不一致重命名导致的潜在错误。但若服务拆分为多个微服务，IDE 将无法提供支持，需要更全面的测试，因为错误仅在运行时才会出现。

将应用拆分为更小的微服务，会在服务之间建立*清晰的边界*，即无法查看或调用任何未通过服务公共 API 暴露的内部方法。相比之下，模块化应用的边界则不那么严格和清晰。如果我们使用了不当的类和方法可见性修饰符，可能会意外调用不应直接调用的代码。一旦这些内部代码发生变更，依赖该内部代码的服务就可能崩溃。

小型微服务还会*对数据模型产生影响*。理论上，每个微服务都应定义并管理自己的数据模型。一方面，若多个微服务共享同一数据模型并访问相同模式和表，则会增加依赖关系，甚至违背 DDD 原则——避免定义跨越多限界上下文的规范数据模型。另一方面，若不共享数据模型，则无法依赖数据库机制（如约束检查和原子事务）。前者是因为当引用其他微服务管理的表时，我们会使用其 ID 或通过服务远程 API 暴露的任何 ID（DDD 中，聚合通过 ID 引用其他聚合）。后者需要基于两阶段提交的分布式事务，这类事务扩展性不佳；或采用最终一致性等更宽松的模型。最终一致性确保数据在一段时间后达到一致状态，在此期间可能存在不一致，根据业务需求可能可以接受。

与数据模型类似，小型微服务还会*对前端产生影响*。微服务前端有多种处理方式：一种方式是应用中的不同微服务共享同一前端；另一种方式是将前端作为微服务的一部分，将前端拆分为多个微前端。这种方式的挑战在于如何整合多个微前端，使其对最终用户透明。

服务越小，*服务总数*就越多。因此基础设施的开销会随服务数量成倍增加。例如，每个服务都需要运行完整的操作系统、语言运行时或应用服务器。通过放弃微服务间的隔离（如共享同一操作系统或应用服务器）可以减少开销，但这会严重限制其独立性，应予以避免。相反，我们应回顾图 2-11 中的三明治和面包盒例子，采用容器化方案。因为容器仅将运行服务必需的依赖放入其中，从而最小化开销。我们将在下一节深入探讨。

## 技术决策

在了解了在 Kubernetes 上运行应用时的架构决策后，现在我们将重点转向需要做出的技术决策。这包括选择用于应用的语言、运行时和框架。最后，我们还将讨论现有的各种打包方法。



### 语言、运行时和框架

首要且最明显的决策是选择一种编程语言来编写应用程序的源代码。基于这一决策，你还需要在运行时环境和可用的框架方面做出若干选择。

为什么这与 Kubernetes 原生开发相关？原因在于，借助 Kubernetes 以及将应用拆分为更小、可独立部署组件的灵活性，我们现在能够更灵活地针对应用的哪一部分使用哪种语言/技术做出细粒度的决策。尽管我们决定为一个组件采用某种技术，但我们仍然可以自由地为另一个组件改变这一选择。我们只需为手头的问题类型选择合适的技术即可。

#### 语言——这真的重要吗？

为编写应用程序代码选择合适的语言是一项关键技术决策。语言会影响开发人员的生产力、代码的可读性，进而影响代码的可维护性。此外，它还决定了抽象层级，这最终有助于弥合业务与开发之间的鸿沟。然而，使用该语言编写代码的开发人员的技能和经验也会对软件的整体质量产生影响。另一个因素是语言所应用的领域。这可以是技术领域，例如*人工智能*或*Web 应用程序*，也可以是业务领域或行业，例如*健康保险*或*物流*。接下来，我们将讨论通用语言和领域特定语言。

##### 通用语言

顾名思义，通用语言可用于解决广泛的问题。尽管当今大多数现代语言都可以归类为高级语言，但与领域特定语言相比，它们通常仍处于较低的抽象层级。

在 Kubernetes 环境下编写软件时，我们会观察到两种相互矛盾的编程范式：命令式编程和声明式编程。前者关注程序如何运行，而后者仅定义程序应该做什么。此外，大多数现代语言同时支持面向对象和函数式编程风格。后者促进了声明式编程的使用。

声明式编程范式在 Kubernetes 中被大量使用。在管理 Kubernetes 时，大多数情况下，你只需在 `YAML` 中定义资源，`YAML` 是一种标记语言，不提供任何控制流结构，例如循环或条件执行。你描述应该达到什么目标，而 Kubernetes 知道如何实现该目标。这并不意味着没有命令式代码。相反，命令式代码只是对用户隐藏了，例如，有多个控制器（主要使用 `Go` 命令式编写），它们会将你的资源 `YAML` 中描述的目标状态与当前状态进行比较，如果存在偏差，就会执行某些操作以从当前状态转换到目标状态。当我们构建自己的 Kubernetes 控制器时，我们将在第 6 章中学习更多相关知识。

尽管有众多现代编程语言，但在本书中我们只会讨论其中的一小部分。我们的选择基于两个标准。一方面，我们希望涵盖不同类别的语言。另一方面，为了使我们的运行示例对大多数读者更具相关性，我们基于语言的流行度做出了决定。

因此，我们得出以下结论。首先，我们将使用 `Java` 代表动态编译语言组。在撰写本文时，根据 TIOBE 指数，`Java` 是第三大流行的语言。`Java` 自 1995 年就已存在，并提供了丰富的生态系统，包含来自各个领域的各种框架和库。其次，我们将使用 `Python` 作为一种解释型语言，它甚至比 `Java` 更受欢迎（在撰写本文时 TIOBE 排名第一）。它自 1991 年就已存在，并且其构建非常强调代码可读性。许多用于人工智能的框架和方法都是基于 `Python` 语言构建的。第三，我们将使用 `Go`（TIOBE 排名第 19）作为直接编译为机器码的语言的代表。我们选择 `Go` 是因为大多数 Kubernetes 组件都是用这种语言编写的。该语言于 2009 年首次出现，语法上与 `C` 相似。最后，我们还将使用 `JavaScript`（更具体地说是 `TypeScript`）作为另一种解释型语言和一种流行语言（TIOBE 排名第 7），它常用于 Web 前端，但如今也用于实现后端服务（`Node.js`）。

现在让我们看一下用于我们的运行示例 Local News 应用程序的技术。首先，我们没有选择为 Local News 应用程序的任何一个组件使用 `Go`。相反，我们将在第 6 章讨论 Kubernetes Operator 时接触到 `Go`。然而，现在让我们看看我们实际用于各个组件的内容。`News-Backend` 是使用 `Java` 编写的，采用微服务框架（更多内容请参见“框架——它们可能产生什么影响？”小节），非常适合访问关系型数据库来存储和查询新闻。`Location-Extractor` 组件使用 `Python` 编写，基于 `Flask` 框架，并利用 `spaCy`^(²⁹) 进行自然语言处理。`News-Frontend` 使用 `TypeScript` 编写，采用 `AngularJS` 作为框架来渲染用户界面，并访问后端提供的 REST 服务。`Feed-Scraper` 也使用 `Java` 编写，但使用了领域特定语言来简化 RSS 订阅源的解析。但什么是领域特定语言呢？我们接下来讨论这个。

##### 领域特定语言 (DSL)

领域特定语言有助于提高抽象层级，并使代码更具可读性和表现力。这有助于弥合业务与开发之间的鸿沟。领域特定语言有多种类型，例如嵌入式 DSL 和外部 DSL；然而，在整本书中，我们主要只会使用其中一种：`Apache Camel`。^(³⁰) `Camel` 定义了用于集成模式的 `DSL`，帮助使用不同类型的协议、消息传递模式或消息格式来集成各种类型的服务。该集成 `DSL` 既可以作为文本（甚至多种文本）形式，也可以作为图形化建模表示法。还有其他广泛使用的语言，例如 `CSS`（文档格式化）、`SQL`（数据访问）或 `HTML`（Web 标记语言），它们也可以被视为 `DSL`，并且将在我们的 Local News 应用程序示例中使用。



### 多语言编程 – 在不同层级混合使用编程语言

如前所述，不同抽象层级上存在不同语言，它们各有不同的用途和生态系统（我们将在“框架——它们可能带来什么影响？”一节中讨论）。如果能针对每个具体问题选择最合适的语言来解决，岂不是很美妙？问题在于，如果我们选用不同语言来实现单个应用程序，应在哪个层级进行混合呢？图 2-13 描绘了不同的编程语言混合方式。最佳实践是让每种编程语言在其自己的进程中运行，每个进程位于一个容器内，并由各自的 Pod 封装（图 2-13 (A)）。然而，也存在一些例外情况，你可能希望在一个 Pod 中运行多个容器（图 2-13 (B)）。前两种方式已完全集成到 Kubernetes 中，但你甚至可以在同一个容器内混合语言（图 2-13 (C)）。在这种情况下，例如，你可以将一种语言嵌入到另一种语言中。我们不建议的是在单个容器内使用两个进程。

![](img/514847_1_En_2_Fig13_HTML.png)

图 2-13  
在 Kubernetes 上混合不同语言

在同一容器内混合两种语言的一种方式，是结合两种通用语言以生成一个公共可执行文件，然后在一个进程中运行。例如，可以通过 Java 本地接口（`JNI`）调用 C/C++ 代码。此外，我们可以轻松混合最终被编译为相同机器码或字节码的不同语言。例如，你可以混合 Scala 和 Java 代码，因为它们都运行在同一个 `JVM` 上。但这可能会变得复杂，比如，我们可能需要实现许多数据类型转换，例如针对 Java 和 Scala 中不同类型的集合。另一种混合语言的方式是，在 Java 等语言内部运行 JavaScript 这类解释型语言，例如，用于实现某个用解释型语言编写更简单的特定函数。

第二种方式是将不同语言及其生成的可执行文件分离到不同的进程中。由于单个容器应只运行一个进程，这意味着将它们运行在不同的容器中。通信可以通过 IPC 实现，如果可执行文件需要紧密耦合，这些容器也可以打包到单个 Kubernetes Pod 中。这种方式允许更明确的边界设定，并且是我们认为更可取的做法。

#### 运行时 – 它们扮演什么角色？

除了纯粹执行你编写的代码之外，运行时环境还必须处理若干非功能性方面。例如，在加载时进行代码优化或对象图构建。然而，运行时环境承担的责任越多，我们的应用组件最终就会变得越沉重。如果从微服务的角度来考虑，这可能会累积成严重的开销，例如，在资源需求或启动时间方面。当在 Kubernetes 上运行组件时，这是不可取的，例如，启动时间越长，Kubernetes 因健康检查失败等原因重启应用程序的延迟就越长。现在，让我们来看看图 2-14 中描绘的不同运行时选项。

![](img/514847_1_En_2_Fig14_HTML.png)

图 2-14  
不同类型的运行时

第一个选项是使用机器码编译语言，例如 C、C++ 或 Go。这是你能选择的最轻量级的选项，因为所有工作都在编译时完成。编译器直接将代码翻译成机器码，然后底层机器可以高效执行。由于代码运行在容器内，而容器直接运行在其宿主机操作系统上，因此几乎没有运行时开销。甚至镜像大小也最小化。然而，一个缺点是既无法进行任何运行时优化，也无法在不同平台上运行相同的已编译机器码。也就是说，如果你想构建一个多架构镜像——一个适用于多种处理器架构的镜像——你需要为不同平台重新编译应用程序。

第二个选项是依赖解释型语言，例如 Python、JavaScript/Node.js 或 Ruby。在这种情况下，代码不会被编译成机器码，而是在运行时由解释器解释执行。一方面，编译时间为零；但另一方面，代码并非直接运行，而必须在运行时被解释。因此，构建多架构镜像无需任何重新编译，因为根本没有编译步骤。

第三个选项是使用即时编译（缩写为 `JIT`，亦称动态编译），例如 HotSpot Java 虚拟机所采用的方式。在这种情况下，源代码被翻译成中间表示形式（如字节码），然后在运行时再翻译成机器码。这也被称为动态编译，它允许进行若干运行时优化。然而，这以增加启动延迟和 `JIT` 运行时的资源消耗为代价。这就是为什么 HotSpot `JVM` 首先解释你的代码，但在多次执行后，会将你的应用程序中频繁执行的部分编译成机器码。通过将机器码抽象为字节码，用 Java 编写的应用程序无需为了在不同处理器架构上运行而重新编译。

我们在此上下文中讨论的最后一个选项是预编译（`AOT`）。这种方法的思路是将若干运行时关注点转移到编译时。因此，我们对各种运行时优化的访问能力有限。相反，`AOT` 利用编译时优化。因此，当你将应用程序运行在基于 `AOT` 的运行时上，而非基于 `JIT` 的运行时上时，其性能可能会有所不同。然而，`AOT` 方法（例如 Java 领域的 `GraalVM`）将显著降低资源消耗和启动时间。

**注意**

`GraalVM` 是一个基于 HotSpot `JVM` 的 Java 虚拟机（`JVM`），它支持额外的语言和执行模式。当我们在此书中讨论 `GraalVM` 时，我们主要指的是其原生镜像能力，该能力允许进行预编译，以减少启动时间和内存占用。



表 2-1 比较了不同类型运行时的启动时间、资源消耗、性能和可移植性。最低的启动时间来自机器码和 AOT 编译的运行时。资源消耗方面也是如此。原因之一是解释器和`JVM`的开销。与编译型语言相比，解释型语言的性能较低，因为解释器必须一遍又一遍地分析源代码中的每条语句。机器码或字节码在程序执行前已被编译。解释型语言的可移植性更强；只要存在针对特定架构和平台的解释器，源代码就能被解释执行。Java 也是如此，因为其字节码可以在任何`JVM`上执行而无需重新编译。这对于机器码来说不成立，因此对于 AOT 编译的语言也不成立。

**表 2-1** 运行时环境对比

| 运行时类型 | 启动时间^([31]) | 资源 | 性能 | 可移植性 |
| --- | --- | --- | --- | --- |
| 机器码 | 低 | 低 | 高 | 低 |
| 解释型 | 中 | 中 | 低 | 高 |
| JIT 编译 | 高 | 高 | 高 | 高 |
| AOT 编译 | 低 | 低 | 高 | 低 |

现在我们已经了解了不同类型运行时环境的优缺点，接下来让我们从语言的角度进一步审视它们。表 2-2 总结了依据不同语言可用的运行时环境类型。正如我们所见，每种语言通常有多个选项可用。

**表 2-2** 按语言可用的运行时环境

| 语言 | 机器码 | 解释型 | JIT | AOT |
| --- | --- | --- | --- | --- |
| C, C++, Go | 默认 | 社区支持 | 社区支持 | 无 |
| Java | 无 | 字节码 | JVM | GraalVM |
| .NET | 无 | IL | CLR | .NET Native |
| Python | 无 | 默认 | PyPy | Cython |
| JavaScript | 无 | 默认 | V8 | asm.js |

综上所述，这些选项中的任何一个都可以很好地与容器和 Kubernetes 配合使用。但是，选择哪一种在很大程度上取决于您的需求，更具体地说，是取决于非功能性需求，我们将在本章后面的“扩展讨论：Kubernetes 原生应用的非功能性需求”一节中讨论这一点。

##### 应用服务器 – Kubernetes 会使其过时吗？

应用服务器的主要焦点是提供动态内容，并为在其上运行的应用程序提供一组公共服务。动态内容由服务器运行时执行您的应用程序的业务逻辑来呈现。应用服务器提供的典型服务包括：用于不同协议（例如 HTTP 和 HTTPS）的一组连接器、线程池、连接池设施，以及一个将 HTTP 调用双向转换为相应语言模型的引擎。例如，在基于 Java 的应用服务器中，此机制由 Servlet 技术实现，该技术将 HTTP 请求转换为 Java Servlet 方法调用，并将结果转换回 HTTP 响应。在此基础上，还构建了几种更高级的技术，例如 Java Server Faces (JSF)、Rest (JAX-RS) 或 Soap (JAX-WS)。这些技术可以作为共享库提供给在应用服务器上运行的应用程序。一种常见的模式是发布一个服务器容器（不要与 Linux 容器混淆），该容器管理特定类型对象（如 Servlet）的生命周期。

在 Java 中，最简单的容器类型是 Servlet 容器，它能够运行 Servlet 和 JSP。在此基础上，又构建了 Jakarta EE 容器，它支持管理更高级别的 Java 对象类型，称为 Enterprise Java Beans。其中有用于应用程序逻辑的 Session Bean，用于对象关系映射到数据库层的 Entity Bean，以及用于异步消息传递的 Message-Driven Bean。实现 Jakarta EE 标准的应用服务器也可以通过形成服务器集群来水平扩展。您的应用程序分布的许多方面都通过 Java 命名服务和会话状态复制而被隐藏，这使得 Jakarta EE 服务器成为运行分布式应用程序的复杂运行时平台。有人可能会争论，如果我们已经拥有如此成熟且能够运行分布式应用程序的先进技术，为什么还要重新发明轮子，为什么还需要 Kubernetes 呢？

这其中有以下几个原因，我们将在下面讨论。首先，应用服务器仅限于运行一小部分应用程序，这些应用程序必须遵守服务器容器所需的特定契约，例如，基于 Jakarta EE 的应用服务器无法提供.NET 应用程序。其次，应用服务器仅提供较弱的资源隔离和容错能力，因为它们运行在单个操作系统进程中，当该进程崩溃时，将导致运行在同一服务器上的所有应用程序崩溃。第三，应用服务器会减慢应用程序的启动时间，并且在资源消耗方面带来相对较高的开销。最后一点以及糟糕的隔离性导致了在单个应用服务器上仅运行少数甚至单个应用程序的趋势，这使得每个应用程序的开销更加显著。

这并不意味着应用服务器会完全过时；相反，现代应用服务器正在演进，并且变得比以往更加模块化和灵活。这主要通过仅加载您的应用程序真正需要的那些应用服务器部分来实现。例如，如果我们正在构建一个基于 REST 的后端服务，并决定将其运行在应用服务器上，为什么这个服务器在根本不使用任何图形用户界面时需要加载`JSF`^([32])模块呢？这种方法大大降低了开销，并为在“一个应用对一台服务器”比例的场景中采用应用服务器技术铺平了道路。一个例子是`Galleon`^([33])项目，它允许根据应用程序的需要来配置 WildFly 服务器。为了简化过程，定义了不同类型的层。每个层会加载一个或多个其他层，这些层最终将加载 WildFly 服务器的相应模块。

#### 框架 – 它们可能带来什么影响？

框架是以可重用的方式实现通用功能的抽象。框架通常与特定语言相关，并专注于软件开发的某些方面：例如，提供简化编程模型来实现应用程序模式的 Web 框架，如 Model-View-Controller (MVC)，例如`Jakarta MVC`^([34])，或 Model-View-ViewModel (MVVM)，例如`AngularJS`^([35])。然而，也有更通用的框架，即所谓的应用程序框架，例如`Jakarta EE`或`Spring Framework`^([36])，它们简化了所有类型应用程序的开发。在此类别中，最近出现了一组新的应用程序框架，可称为微服务框架：`Quarkus`、`Micronaut`和`Spring Boot`，仅举 Java 领域的几个例子，但还有`Moleculer` (JavaScript)、`Microdot` (.NET)、`Go-Kit` 和 `GoMicro` (Go)、`Flask` (Python) 等。

每个微服务框架都将具有其自身的特点；我们特别感兴趣的是该框架如何支持我们在 Kubernetes 中运行应用程序。让我们基于`Quarkus`和`Spring Boot`（Java 领域最流行的代表）来讨论这一点。



### 标准

Kubernetes 是容器编排领域的事实标准，由云原生计算基金会（CNCF）维护。CNCF 是一个供应商中立的组织，托管着众多开源项目，其成员遵循一套明确、开放、透明的方式来开发新项目和功能。微服务框架也应如此；然而，在撰写本文时，尚无任何微服务框架被贡献为 CNCF 项目。尽管如此，根据编程语言的不同，可能存在着由社区驱动的不同标准化流程。在 Java 领域，Jakarta EE 和 Microprofile 规范是合理的标准，在选择合适的框架时应予以考虑。通过应用标准，你可以在编写应用程序代码时保护你的投资。例如，Quarkus 实现了许多 Microprofile 规范，因此，即使将代码迁移到另一个框架，遵循这些规范的代码也极有可能被继续使用。

### 启动时间

微服务框架可以帮助你缩短启动时间。许多框架在运行时通过扫描类路径中的类来获取元数据（注解、getter 和 setter），或加载配置文件（如 XML 或 YAML 文件）来执行繁重的工作。这在从带注解的类（如 CDI，即 Jakarta 上下文和依赖注入）构建对象图时尤其重要。微服务框架可以通过将所有步骤从运行时转移到构建时来优化这一点。Quarkus 通过其扩展机制^(³⁷)做到了这一点，该机制允许它运行构建步骤处理器。这些处理器将在构建时执行前述的处理步骤。其输出将是记录好的字节码，这些字节码随后可在运行时执行。此外，还有一些进一步的优化，例如避免使用反射，或支持将你的应用程序作为使用 AOT（提前编译）的本机镜像运行；Quarkus 提供了这两种优化。

### 容器部署

由于微服务和容器是绝佳的搭配，微服务框架致力于简化应用程序的容器部署。例如，Quarkus 会根据你使用的扩展，生成各种 `Dockerfile`，以便从你的应用程序代码构建容器镜像。Quarkus 提供的另一个名为远程开发模式^(³⁸)的功能，是生产可变 Jar 包，以实现容器化应用程序的实时重载。也就是说，如果你在 Kubernetes 中运行应用程序，并在本地更改源代码，更改后的类将被同步到容器中并重新加载，这样你就可以立即看到结果。我们将在第 3 章中了解更多类似的技术。

### 健康检查

Kubernetes 能够周期性地检查 Pod 内运行的应用程序的健康状态。有两种不同类型的探针：就绪探针（readiness probe）和存活探针（liveness probe）。前者检查应用程序是否已准备好处理请求；后者检查应用程序是否仍在运行，或者是否需要重启。

应用程序健康与否可以在不同层面进行检测，例如，通过验证进程是否仍在运行，或者监听器是否正在监听特定端口。这两个例子都将应用程序视为一个黑盒。这种方法的优点是，许多类型的应用程序都可以相当容易地使用相同的检查方法。其缺点是，这些相当通用的检查并不总能真正表明应用程序是健康的。为了获得更多洞察，我们必须深入应用程序内部。应用程序的健康状态可能取决于许多内部因素，例如，足够的磁盘空间，也可能取决于外部因素，例如，你的应用程序所连接的数据库的健康状况。

Quarkus（通过 Microprofile Health）和 Spring Boot（通过 Spring Boot Actuator）都为你的应用程序提供了开箱即用的健康检查，并且可以通过你自定义的健康检查进行扩展。其理念是，当你使用额外的 Quarkus 扩展或 Spring Boot 模块时，它们会自动注册额外的检查，例如，基于所选数据源的数据库检查。通过这种方式，这两个框架都区分了就绪状态和存活状态。它们提供了一个端点，该端点可以在 Pod 的资源定义中被注册为就绪探针和存活探针。

### 应用指标

在我们在第 1 章中概述的软件开发生命周期中，运行应用程序后的最后一步是对其进行监控。为什么这是必要的？因为，首先，为了保证稳定运行，应用程序的实际表现应该是可观测的。其次，作为开发人员，你希望了解应用程序在特定变更或新版本发布后的表现。同样，与健康检查类似，我们可以收集外部指标，例如容器的内存消耗，但肯定还有大量应用特定的指标，例如，在我们的本地新闻（Local News）应用程序中，已分析的 Feed 数量。将所有指标汇集在一起，使我们能够得出结论，例如，每个 Pod 或每 GB 内存可以处理多少个 Feed。

提供指标涉及两个方面。第一个是指标数据的收集。基于 Microprofile Metrics 的 Quarkus 和基于 Micrometer 的 Spring Boot 允许收集和存储指标。第二个是为监控系统提供一个端点，以便以所需格式拉取指标。Spring Boot 支持多种监控工具，例如 Prometheus、Graphite、Dynatrace 等。Quarkus 提供了一个端点，可以输出 JSON 格式和 OpenMetrics 格式。OpenMetrics 是一个 CNCF 项目，也可以被 Prometheus 等工具处理。



### 打包方案

另一个重要的设计考量是定义如何打包你的应用程序，以便将其交付给 Kubernetes。在传统的应用交付中，应用程序被打包成制品，然后由运维团队部署到生产环境中。这种部署通常涉及安装额外的依赖项，例如通过包管理器安装操作系统包、语言运行时或目标环境中的应用服务器。在这种传统方法中，应用开发人员主要负责构建应用，而运维则负责运行应用并管理其运行时环境。图 2-15 的上半部分展示了这一场景。

![](img/514847_1_En_2_Fig15_HTML.png)

图 2-15

不同的打包方案

在 Kubernetes 环境中，容器镜像成为应用程序新的打包格式。每个应用程序都被打包到自己的容器镜像中，最终部署在 Kubernetes 上。镜像本身就是自包含的，因为它包含了应用运行所需的所有依赖项，从操作系统的用户空间到语言运行时，再到运行时所需的各种包和库，最后到应用制品本身。这一新方法如图 2-15 的下半部分所示。这些依赖项仅供该应用独享，而不再是多个应用共享，这使我们能够根据应用的需求来定制它们。这不仅包括版本兼容性，还包括哪些依赖项应该与应用打包在一起。为了最小化镜像的大小及其受攻击面，容器镜像应只包含实际需要的内容。

如图 2-15 所示，根据所选语言和运行时的不同，具体的应用依赖项可能会有很大差异。每个容器镜像至少会包含一个基础镜像，可能还有一些基础包以及用于安装新依赖项的包管理器。如果应用是用静态编译语言编写的，我们只需要将编译好的机器码打包成一个二进制应用制品即可。然而，如果我们的应用基于解释型或动态编译型语言，那么我们既需要语言运行时，也需要包含代码和所需库的应用制品。我们可能需要的另一个依赖项是应用服务器，它也会被添加到容器镜像中。

一旦我们最终确定了要向应用容器镜像中添加哪些内容，我们就构建镜像并将其发布到容器注册表中。从那时起，镜像就被封装起来，除非重新构建（即生成该镜像的另一个版本），否则无法更改。然而，我们观察到，源代码的变更频率远高于运行时或其他依赖项的变更频率。那么，将所有依赖项放入不可变镜像，并将应用制品作为持久卷挂载到该容器中，是不是就合情合理了呢？有了这种方法，每当部署新版本的应用时，我们只需替换卷中的文件即可。以下问题说明了为什么这不是一个好主意：

*   运维团队需要处理两种不同类型的部署制品：容器镜像和应用制品，这增加了部署复杂性。例如，本地新闻应用的 `News-Backend` 组件需要一个带有 JVM 的容器镜像，以及一个需要在此 JVM 上运行的 `jar` 文件。
*   我们需要实现一种方法将制品从制品仓库复制到卷中，这会给部署增加额外步骤。例如，运维需要先将新后端的 `jar` 文件复制到卷中，然后再启动容器。
*   应用的版本将与镜像版本解耦，我们将失去对哪个版本的应用何时部署到 Kubernetes 的透明性。例如，镜像在 Java 8 版本上经过测试，但生产环境中将运行在 Java 11 的 JVM 上。
*   我们将无法通过 Kubernetes Deployment 轻松回滚到之前的版本。例如，运维决定通过 `kubectl` 回滚 Deployment。这本来很简单，因为所有内容都打包在一个镜像中，Kubernetes 只需选择上一个镜像版本并部署它即可。

尽管这显然不是我们用来将应用引入生产环境的方法，但对于开发目的而言，它可能仍然是一个有效的选择，我们将在下一章中了解这一点。

了解了容器镜像中应包含什么之后，现在让我们回到本节开头关于职责的讨论。与传统方法相比，基于 Kubernetes 的应用交付将管理应用依赖项的职责从运维转移到了应用开发人员。而运维仍负责运行、管理和更新应用，以及管理 Kubernetes（包括容器运行时和 Kubernetes 节点的主机操作系统）。

### 镜像层级

回到我们的观察——各自的依赖项和应用以不同的速度演变，因此导致了不同的发布周期——我们应该通过打包策略来解决这个问题。一个好的策略是将不同类型的依赖项分割成可重复使用的容器镜像，并将它们层层堆叠。这可能会产生以下常见的容器镜像层级结构：

1.  基础镜像 – 一个完整的 Linux 发行版，如 RHEL、Debian 和 Ubuntu，或者一个最小化的发行版，如 Alpine Linux
2.  语言运行时镜像 – Java 运行时环境、Python 或 Node.js
3.  应用服务器镜像 – Servlet 容器、Jakarta EE 服务器
4.  应用镜像 – 应用制品

请注意，语言运行时和应用服务器在此层级中是可选的中级镜像。这些镜像的顺序也反映了其可重用性从高到低。你的大多数甚至所有镜像可能都基于同一个基础镜像。由于你可能会用不同的语言编写应用组件，语言运行时镜像和应用服务器的可重用性肯定更低。最后，应用镜像最终会被实例化为容器，并且只有在存在同一应用的多个实例时才会被重复使用。借助这种层级结构，我们能够最小化每当新应用被重建或部署时 Kubernetes 需要拉取的文件大小。因为只要整个容器镜像中只有第四部分（即应用镜像）发生变化，其他三层就不会被再次拉取，而是可以重复使用。我们还可以定义一个标准镜像的基础层，这些镜像可以集中管理，并且独立于堆叠在其上层的镜像。



### 特定于应用的镜像

借助前述的镜像层次结构方法，各种应用都基于相同的基础镜像层。然而，在这种分层方法中，我们定义的基础镜像与实际应用需求是解耦的。我们反而为所有应用制定了特定标准，例如，所有应用应使用哪种 Linux 发行版，以及基础镜像中应包含哪些软件包。但如果反过来，我们忽略这一方面，构建一个完全特定于应用、仅包含运行该应用所需依赖项的单一镜像呢？我们以前文介绍的不同层级为例，展示如何真正根据应用需求定制相应的依赖项：

1.  基础镜像 – 不含包管理器的精简镜像，仅包含语言运行时所需要的内容
2.  语言运行时镜像 – 自定义运行时镜像，例如，一个 Java 运行时环境 (`JRE`)，仅由应用（服务器）所需的模块组装而成
3.  应用服务器镜像 – 自定义应用服务器，例如，`Galleon`，仅预置应用所需的应用服务器模块
4.  应用镜像 – 应用产物本身

一方面，每一层优化后的镜像更特定于应用，其可重用性也显著降低。例如，基础镜像不能再被所有应用使用，而只能被使用相同语言运行时的应用使用。另一方面，镜像的攻击面也得以最小化。请注意，我们甚至可以针对每一层单独决定是将其定制为特定于应用，还是采用集中化方法。例如，可以使用通用的基础镜像，但在语言运行时镜像中放入一个单独定制的 `JRE`。现在，让我们深入探讨应用本身如何打包的细节。

> **注意**  
> 精简镜像的理念是仅打包应用及其依赖项。其他一切内容都被移除。例如，基于 Debian 的基础镜像甚至不包含包管理器，因为实际运行应用时你并不需要它。

### 自包含可执行文件

自包含可执行文件，在 Java 领域也称为可引导、胖或超级 JAR 包，正如其名，它将应用的所有部分——用户界面、（Web）资源、依赖项（如应用库）以及编译后的源代码——打包在一个单一的可执行文件中。甚至应用服务器本身也可以嵌入到这样的文件中。这个可执行文件可以是二进制文件，也可以是可在 `JVM` 上运行的 JAR 文件等制品。此外，自包含可执行文件既可以是服务器端组件，也可以是富客户端应用等客户端组件。

> **注意**  
> `Maven` 和 `Gradle` 是流行的构建工具，它们可以执行编译、测试、将应用打包成所需制品等操作。它们也提供了一种管理项目依赖项（如软件库）的方式。

自包含可执行文件易于安装和运行。它们包含了运行应用所需的一切（通常除了语言运行时）。它不打算更改任何与当前编译源码版本一同部署的初始依赖项。每当发布新版本的应用时，都会构建并安装一个全新的可执行文件。然而，将依赖项打包并使整个制品自包含，也是在通过容器镜像交付应用时所采用的策略。那么，将这种方法与容器技术结合是否有意义呢？

> **注意**  
> `Dockerfile` 是一个文本文件，包含了构建容器镜像的指令。`RUN` 就是这类指令的一个例子，它允许以 shell 形式执行命令，例如可用于在镜像中安装额外的软件包。`Dockerfile` 是容器镜像构建的输入，每条指令通常会被提交到一个新的镜像层。最后，生成的镜像会使用镜像名称和标签被推送到容器仓库。

尽管在依赖自包含可执行文件时，`Dockerfile` 可以变得非常简单，但最大的缺点是可执行文件的原子性和大小。即便我们只更改一行代码，Kubernetes 也需要拉取包含该可执行文件的整个镜像层。清单 2-5 展示了如何使用 `Dockerfile` 将 Feed-Scraper 组件打包成一个自包含的 JAR 包。该文件也位于 `component/feed-scraper/Dockerfile.build-multi` 路径下。这个 `Dockerfile` 包含两个阶段。第一阶段负责构建包含所有依赖项的自包含 JAR 包，因此从 Maven 基础镜像开始。该制品通过使用 Maven Assembly 插件（`pom.xml` 文件的一部分）运行 Maven 构建来生成。这次构建会生成一个名为 `feed-scraper-fat.jar` 的单一 JAR 文件，该文件在第二阶段（基于 OpenJDK 镜像）被用作容器的入口点。

```
##### 构建阶段
FROM maven:3.6.0-jdk-11-slim AS build
COPY src /home/app/src
COPY pom.xml /home/app
RUN mvn -f /home/app/pom.xml clean package
##### 运行阶段
FROM openjdk:11-jre-slim
COPY --from=build /home/app/target/feed-scraper-fat.jar /usr/local/lib/feed-scraper.jar
ENTRYPOINT ["java","-jar","/usr/local/lib/feed-scraper.jar"]
```

*清单 2-5*  
*用于嵌入自包含/可引导/胖 JAR 包的 Dockerfile*

在此上下文中值得一提的一个优化是基于 Java 的可执行文件的 Fast-Jar^((39)) 技术。其理念是减少类加载器扫描类路径以加载所有依赖项所需的时间。相反，在构建时创建一个包含所有类和资源位置的索引。这可以节省启动应用程序的额外时间，尤其是在拥有大量依赖项的情况下。

### Web 归档

现在让我们来看看用于将应用部署到应用服务器的传统 Web 归档。在这种方法中，应用部署制品与服务器运行时分离开。一方面，与自包含可执行文件相比，这种分离引入了——在应用最终能在服务器上运行之前——另一个部署步骤。另一方面，我们现在可以灵活地决定哪些库将作为归档的一部分，哪些将由服务器作为公共库提供。例如，使用 `Galleon` 方法，服务器部分可以被显著缩减。

正如我们已经讨论过的，这两个组件——Web 归档和应用服务器——拥有不同的发布周期和变更频率。这使得它们适合放入不同的镜像中。如果应用发布了新版本，但运行在完全相同版本的应用服务器上，Kubernetes 将只需要拉取变更后的应用镜像。清单 2-6 演示了我们如何通过将应用归档（本示例中为 `app.war`）添加到应用服务器的部署目录，从而在应用服务器镜像之上添加另一个镜像。

```
FROM quay.io/wildfly/wildfly-centos7:22.0
COPY target/app.war /opt/wildfly/standalone/deployments
```

*清单 2-6*  
*用于将 Web 归档部署到 WildFly 应用服务器的 Dockerfile*

在自包含可执行文件和 Web 归档这两种方法中，应用包仍然是一个黑盒。如果我们能深入这个包内部，查看其组成成分呢？我们能否在容器打包方面从这些洞察中受益？是的，确实可以，这便引出了另一种打包方法。



### 多层应用镜像

当我们审视应用包时，会看到不同类型的内容。下面我们简要讨论一下。

`*依赖*` 是项目类路径中包含的（第三方或自有的）库。它们很少变化，例如，只有当库的新版本发布并需要纳入时才会改变。其中一些依赖可能是快照版本，也就是说，它们没有明确的版本标识符，因为它们尚不稳定。快照版本的变化频率通常比具有稳定版本号的典型依赖更高。如果你将源代码拆分为多个项目，这些项目之间可能会相互依赖。这被称为项目依赖，其变化频率甚至可能比快照依赖更高。

`*资源*` 可以是构成应用的样式表、网页、图像或其他资源。资源发生变化的可能性通常取决于资源类型，但以网页为例，它们可能会不时更新。

你的源代码，或者对于编译型语言而言，最终生成的类文件，可能会频繁变化，例如，每当你编写新代码或修改现有代码时。

与我们关于 Web 归档和应用服务器的讨论类似，那些变化频率不同的内容应该放入不同的镜像层中，以便独立演进。实现这一点的前提是，这些内容不能打包在诸如 fat jar 之类的工件中。我们可以通过在将工件复制到容器镜像之前解包来实现这一点，例如，这会产生所谓的解包后的 jar 或 war。这一额外步骤可以由 Maven 或 Gradle 等构建工具接管。有一个名为 Jib^(⁴⁰) 的插件，它甚至可以自动将不同类型的内容分离到独立的容器镜像中。

## 专题讨论：面向 Kubernetes 原生应用的非功能性需求

许多设计和技术决策都是由非功能性需求（NFR）驱动的。NFR 通常被称为系统的质量属性，例如，可扩展性、可移植性、可维护性和可操作性，仅举几例。我们将重点关注其中我们认为与 Kubernetes 原生应用特别相关的五个方面：可扩展性、响应时间与可用性、安全性、模块化以及平台独立性。尽管前面几节我们已经讨论了这些 NFR 的某些方面，但下面我们将更详细地对其进行阐述。

### 可扩展性 – 随需应变

应用应该能够根据需求进行扩展或缩减，这通常被称为弹性。需求的典型度量指标是单位时间内的请求数量。需求越高，负载就越大。因此，我们将需要更多的服务器乃至硬件来运行应用。一般来说，需求越高，应用所需消耗的资源就越多。理想情况下，我们应该只使用实际需要的资源量。但是，如果需求发生波动，例如，对于电子商务应用，在圣诞节促销期间，12 月份显然会出现峰值，那么应用的资源消耗也会相应波动。

在云环境中，这意味着当应用不消耗任何资源时，我们可以实际取消配置应用或其某个组件所运行的虚拟机。由于云提供商采用按需付费的定价模式，这将切实节省成本。在本地环境中，我们无法轻易地配置或取消配置硬件；但至少可以释放资源，并将其用于其他应用。

图 2-16 展示了电子商务应用预留的服务器数量与基于实际需求所需的服务器数量对比。11 月份需求适中，因圣诞节业务，12 月份需求增加。1 月和 2 月，需求又回落到 11 月份的水平。左侧是一个可扩展性有限的应用。当需求如预期增长时，为应用预留的服务器数量保持不变。其结果是，从 11 月到 12 月以及 1 月起，存在资源过度配置，而在 12 月则存在资源配置不足。过度配置导致不必要的成本，而配置不足则可能导致应用变慢，甚至更糟，使整个应用不稳定。右侧是理想状态下的应用。它完全随着需求进行扩展和缩减。扩展速度越快，应用及其资源消耗就越能紧跟需求的走势。

![](img/514847_1_En_2_Fig16_HTML.png)

图 2-16

预留服务器 vs. 所需服务器

由需求产生的请求数量不一定均衡；相反，它通常在应用的不同组件之间分布不均。根据各组件的职责、交互模式以及交互数量，差异可能很大：虽然认证组件可能几乎参与每个用户请求，但其他组件，例如用于删除用户配置文件的组件，（希望是）很少被使用。处理时间可能相差很大这一事实，也可能会加剧这种不均衡效应。以本地新闻应用的各个组件为例。从新闻源获取数据相对简单，但分析文本以确定地点并查找其地理坐标，肯定需要更多时间。因此，我们预计位置提取器组件的扩展速度将比新闻抓取组件快得多。这个例子表明，不仅是整个应用，更具体地说，应用中的各个子组件都应该具备可扩展性。

借助 Kubernetes，我们拥有强大的手段来扩展基于容器的应用，例如，如第 1 章所讨论的，使用 Deployment 或 ReplicaSet。然而，我们还应该设计应用，使其能够利用这些能力。要保证可扩展性，需要遵循以下几条规则：

-   应用应该是无状态的，即将状态数据与应用分离。为实现这一点，理想情况下，应用管理的所有状态数据都应存储在外部组件（如数据库）中。

-   如果应用中仍然存在状态数据（例如，我们使用了本地缓存），则应有一种动态复制机制来处理数据分布，例如，使用分布式缓存。

-   应用不应依赖于互斥资源，例如，对共享文件系统的并发写入，这可能导致应避免的不一致性。

好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项和示例格式，将以下英文文本翻译成中文。


#### 响应时间与可用性

在 Kubernetes 启动 Pod 进而启动容器之前，它需要将 Pod 调度到特定节点。所选节点的 Kubelet 会指示容器运行时拉取容器镜像，最终启动 Pod 内的容器。此序列通常由以下事件之一触发：

-   创建新的 Pod 副本。
-   Pod 运行失败，必须重启。
-   Deployment 配置已扩缩。
-   Pod 的新版本已推出。

因此，容器的启动时间越短，则：

-   应用程序的可用速度越快，从而提升从零开始扩缩的能力，这种能力以“无服务器”这一术语流行起来——这缩短了首次响应时间。
-   应用程序从故障中恢复的速度越快——这缩短了修复/恢复时间，因此将对可用性产生积极影响。
-   应用程序的扩缩速度越快，从而能够跟上需求变化——这缩短了扩缩时间，从而提高了应用程序的弹性。
-   在采用 *recreate* 类型的 Deployment 时（即在新版本实际部署之前，旧版本的所有 Pod 都会停止），停机时间越短——这既缩短了总体更新时间，也减少了相关的停机时间。

##### 优化进程启动时间

为了更详细地了解运行时在 Kubernetes 中如何影响启动时间，我们将以两种方式部署本地新闻应用的 `News-Backend` 组件。首先，我们将使用基于包含标准 HotSpot JVM 的镜像层的容器镜像；其次，我们将使用相同的代码，但通过使用 GraalVM 进行提前编译，将其编译为机器码。我们已经在“运行时——它们扮演什么角色？”一节详细讨论了这两种运行时之间的差异。

为了展示这一点，我们先部署数据库和 `Location-Extractor` 组件，以便能够运行 `News-Backend`。然后，我们部署基于 JVM 的 `News-Backend`，并获取 Pod 的 ID 来查看其事件日志。因此，运行清单 2-7 中的所有命令，并通过运行 “`kubectl -n localnews describe pods news-backend-56c8bcdfdc-ddrn8`”（使用你自己的 Pod ID）来检索事件。

```
cd snippets/chapter2/startuptime
##### 部署数据库和 Location-Extractor
kubectl create ns localnews
kubectl -n localnews create -f postgis-deployment.yaml
kubectl -n localnews create -f postgis-service.yaml
kubectl -n localnews create -f location-extractor-deployment.yaml
kubectl -n localnews create -f location-extractor-service.yaml
##### 部署 News-Backend
kubectl -n localnews create -f news-backend-deployment.yaml
kubectl -n localnews get pods
清单 2-7
部署数据库和 Location-Extractor
```

清单 2-8 中描述的事件部分显示，镜像拉取耗时 27 秒（镜像大小约为 200MB），并且每秒检查一次容器内进程是否运行的就绪探针曾三次报告不健康状态。

```
Events:
Type    Reason    Age               From              Message
----    ------    ----              ----              -------
Normal  Scheduled 53s               default-scheduler Successfully assigned localnews/news-backend-65b5656b64-wwmf6 to minikube
Normal  Pulling   52s               kubelet           Pulling image "quay.io/k8snativedev/news-backend"
Normal  Pulled    25s               kubelet           Successfully pulled image "quay.io/k8snativedev/news-backend" in 27.090561996s
Normal  Created   24s               kubelet           Created container news-backend
Normal  Started   24s               kubelet           Started container news-backend
Warning Unhealthy 21s (x3 over 23s) kubelet           Readiness probe failed: Get "http://172.17.0.13:8080/q/health/ready": dial tcp 172.17.0.13:8080: connection refused
清单 2-8
部署 News-Backend
```

因此，让我们看一下清单 2-9 中 Java 进程的启动时间，以探究其失败原因。可以通过查询 Pod 或其 Deployment 直接获取日志，方法是运行 “`kubectl logs deployments/news-backend -n localnews`”。

```
INFO  [io.quarkus] (main) news-backend 1.0.0-SNAPSHOT on JVM (powered by Quarkus 1.13.7.Final) started in 3.125s. Listening on: http://0.0.0.0:8080
清单 2-9
记录 News-Backend 的启动时间
```

日志显示它在 3.125 秒内启动，这解释了为什么我们的就绪探针失败了三次。现在，让我们通过运行 “`kubectl -n localnews create -f news-backend-native-deployment.yaml`” 来部署基于 GraalVM 的 `News-Backend`，并再次查看该 Pod 的事件部分，如清单 2-10 所示。与原始的 `News-Backend` Deployment 类似，可以通过获取 Pod 的 ID 并运行 “`kubectl -n localnews describe pods news-backend-native-f9ccfcdff-5k78h`” 来检索这些信息。

```
Events:
Type    Reason     Age   From               Message
----    ------     ---   ----               -------
Normal  Scheduled  24s   default-scheduler  Successfully assigned localnews/news-backend-native-f9ccfcdff-5k78h to minikube
Normal  Pulling    24s   kubelet            Pulling image "quay.io/k8snativedev/news-backend:latest-native"
Normal  Pulled     18s   kubelet            Successfully pulled image "quay.io/k8snativedev/news-backend:latest-native" in 5.923827465s
Normal  Created    18s   kubelet            Created container news-backend-native
Normal  Started    17s   kubelet            Started container news-backend-native
清单 2-10
部署基于 GraalVM 的 News-Backend
```

我们可以看到，这次的拉取时间更短，约为 6 秒（镜像大小为 32.4MB），并且没有失败的就绪检查。运行 “`kubectl logs deployments/news-backend-native -n localnews`”，让我们再次查看该进程的启动时间，如清单 2-11 所示。

```
INFO  [io.quarkus] (main) news-backend 1.0.0-SNAPSHOT native (powered by Quarkus 1.13.7.Final) started in 0.034s. Listening on: http://0.0.0.0:8080
清单 2-11
部署基于 GraalVM 的 News-Backend
```

该进程在 34 毫秒内启动。这就是为什么即使第一次就绪探针检查也成功了。表 2-3 总结了我们当前部署的两种变体的启动时间。尽管我们执行了相同的 Java 代码，但总启动时间从 32 秒到 8 秒存在根本性差异。

**表 2-3** 不同镜像和运行时的启动时间对比

| 运行时 | 调度 | 拉取 | 启动 | 就绪 | 总计 |
| --- | --- | --- | --- | --- | --- |
| JVM | 1 秒 | 27 秒 | 1 秒 | 3.000 秒 | 32.000 秒 |
| GraalVM | 1 秒 | 6 秒 | 1 秒 | 0.034 秒 | 8.034 秒 |



##### 优化拉取时间

当 Pod 被调度到特定节点时（例如，在新部署或 Pod 重启的情况下），该节点必须首先确保能访问到相应的镜像，然后才能最终运行容器。如果节点上没有该镜像，则必须从容器仓库中拉取。因此，整体启动时间不仅取决于容器本身启动的速度——更具体地说，是容器入口点进程的启动速度——还取决于工作节点拉取相应镜像的速度。

减少拉取时间影响的一种策略是在所有工作节点上预先拉取镜像。尽管如此，镜像仍需要在每个节点上存储和下载一次，当维护大量工作节点时，这可能会增加开销。然而，如表 2-4 所示，Pod 启动时间得到了显著缩短。该表总结了与表 2-3 相同的场景，但这次使用的是预先拉取的镜像。

**表 2-4** 使用预拉取镜像时启动时间对比

| 运行时 | 调度 | 拉取 | 启动 | 就绪 | 总计 |
| --- | --- | --- | --- | --- | --- |
| `JVM` 预拉取 | 1s | 0s | 1s | 3.000s | 5.000s |
| `GraalVM` 预拉取 | 1s | 0s | 1s | 0.034s | 2.034s |

直接减少拉取时间的一种策略是缩减应用程序镜像的大小。图 2-17 展示了一个示例，运行两种基于不同技术栈的应用程序，我们已在“运行时——它们扮演什么角色？”一节中讨论过这些技术栈。第一种是在应用服务器上运行的 Jakarta EE 应用程序。该容器镜像基于五个层：基础操作系统层、基础操作系统包、Java 开发工具包 (JDK)、WildFly^(⁴¹)（应用服务器本身）以及应用程序。第二种是使用无发行版基础镜像层的 Golang 应用程序。各层的大小显示在层名称右侧。第一个容器镜像为 725MB，而第二个仅为 19MB。以 100MB/s 的下载速度计算，前者需要一分钟才能拉取完成，而后者大约在一秒内即可拉取。

![](img/514847_1_En_2_Fig17_HTML.png)

**图 2-17** 具有不同镜像层和大小的两个应用程序

您可以轻松自行体验这一显著差异。要构建一个简单的无发行版应用程序镜像，只需使用 Google 无发行版仓库中的 Go 示例，并构建一个容器镜像即可。构建镜像后，您可以拉取 WildFly 镜像，并通过 `docker images` 命令列出所有镜像来展示两者。您可以按照代码清单 2-12 中的步骤操作。如果尚未在机器上安装 Docker，应在运行命令前按照 [*https://docs.docker.com/get-docker/*](https://docs.docker.com/get-docker/) 中的说明进行安装。

```
cd snippets/chapter2/startuptime/distroless
docker build --tag distrolessgo:latest .
docker pull jboss/wildfly:23.0.1.Final
docker images
```

**代码清单 2-12** 构建无发行版镜像并拉取应用服务器镜像

代码清单 2-13 展示了这两个镜像在大小上的显著差异，它们都可能用于运行具有类似用途的应用程序。

```
REPOSITORY    TAG          IMAGE ID     CREATED         SIZE
distrolessgo  latest       33894d373b07 42 seconds ago  21.2MB
jboss/wildfly 23.0.1.final ce6c303476bb 4 months ago    725MB
```

**代码清单 2-13** 无发行版镜像与应用服务器镜像的大小对比

### 安全——我们的镜像里有什么？

镜像大小只是问题的一个方面。正如我们所看到的，它可能影响不同类型的响应时间。但更重要的是审视容器镜像内部实际包含的内容。打包进容器镜像的每一比特都可能引入（额外的）漏洞。因此，朝着正确方向迈出的第一步是去除应用程序实际不需要的所有内容。通过移除应用程序不需要的那些依赖项，我们减小了攻击面。随着依赖项数量的减少，其中某一依赖项出现安全问题的概率也大大降低。因此，无发行版看起来似乎是完美的解决方案，对吧？嗯，至少这还不够。

减小镜像大小并不意味着我们拥有了最安全的镜像，因为不同文件对安全性的影响各不相同。影响取决于：

* 文件是否位于执行路径上（例如，Web 服务器与配置文件相比）
* 软件及其配置的质量（例如，不同的加密库）
* 它们在不同容器镜像中被使用的频率
* 我们是否在不同镜像中使用标准版本的 Linux 发行版及其包版本，这有助于合规性并使修复更容易

这就是为什么我们应首先选择一个安全且标准化的基础镜像，然后在此基础上进行最小化。一种可能的解决方案是使用 Red Hat 提供的通用基础镜像。

> **注意**  
> 通用基础镜像 (UBI) 是由 Red Hat 提供的基础镜像。UBI 镜像的内容是 RHEL 的子集，其包来自 RHEL 频道。UBI 使您能够在任何地方共享和运行应用程序。当在 OpenShift 或 RHEL 上运行时，它们也像 RHEL 一样获得支持。它们有四种变体：`ubi`、`ubi-init`、`ubi-minimal` 和 `ubi-micro`。`Minimal` 和 `micro` 都旨在最小化镜像大小。此外，`Micro` 排除了包管理器，可被视为无发行版镜像。



### 模块化——关注点分离

一项通用需求是让我们的应用（代码）保持整洁与简洁。理想情况下，描述领域逻辑（功能关注点）的代码应当以模块化的方式组织，使其能与更具技术性的非功能关注点分离开来。我们已经讨论过软件架构（尤其是六边形架构）如何帮助实现这一目标。借助这种架构，我们能够保持核心模块的整洁，并将特定的技术关注点转移到独立的模块单元中。然而，这实际上并未使我们免于编写这类（往往是低层级的）代码。更糟糕的是，在开发多个应用程序时，我们会发现这类代码需要反复编写。尽管我们可以通过使用库和框架来应对，但在一个多语言编程世界（如“多语言编程——在不同层级混合使用编程语言”一节所述）中，这并不能在很大程度上避免重复造轮子。

由于其固有特性（与领域逻辑交织，并分散在代码和应用程序中），我们在此描述的这些方面通常被称为横切关注点。Kubernetes 如何帮助我们模块化这些横切关注点？

Kubernetes 提供了一系列服务，其中许多我们已在第 1 章讨论过。这些服务大多运行于容器层面（例如调度与编排），但也有少数服务深入应用程序层面（例如通过 `ConfigMaps` 和 `Secrets` 进行配置，以及健康检查）。后者允许我们将应用程序的健康状况暴露给 Kubernetes。你可能会认为这其实并不算多。然而，正如 Kelsey Hightower（时任 Google Cloud Platform 首席开发者倡导者）在 Twitter 上所言：“Kubernetes 是构建平台的平台。它是一个更好的起点，而非终点。”^(⁴²) 因此，市场上涌现出各种企业级 Kubernetes 发行版，它们通过在 Kubernetes 之上添加各种新服务来扩展其功能。这些平台及其多样化的平台服务使我们能够将某些职责（例如日志记录、监控、追踪或加密等常见代表）转移到平台上。

> **注意**  
> 我们将实现横切关注点的服务称为平台服务，因为它们由底层平台提供，供运行在该平台上的应用程序使用。从应用程序（更具体地说，是遵循微服务架构的应用程序）的角度来看，我们也可以像 Alex Soto 提出的那样，将它们称为微服务基础设施（microservicilities）^(⁴³)。请注意，这只是处理运行时关注点的一种平台服务类型。还有其他类型的平台服务处理构建阶段，例如，用于镜像构建、部署流水线或集成开发环境（IDE）的服务，我们将在后续章节中了解到。

由于这些平台服务的性质各异，它们需要以不同的深度集成到领域逻辑中。在下文中，我们将区分四种集成透明度级别：完全透明、契约式、接口提供者和代码变更。

> **注意**  
> 《云原生全景图》很好地概述了 CNCF 旗下不同的云原生解决方案。其中大多数解决方案与 Kubernetes 集成良好，并实现了各种平台服务。例如可观测性与分析（监控、追踪、日志记录）以及服务网格（网络可观测性、加密、身份验证、路由等）类别。更多详情可参见 [`https://landscape.cncf.io`](https://landscape.cncf.io)。

#### 透明集成的平台服务

有一组平台服务可以以完全透明的方式集成，也就是说，它们完全不需要更改应用程序代码。这可以通过将其实施迁移到能够操作网络层的中间件层来实现。例如：

* 网络可观测性
* 消息加密
* 熔断（黑盒方法）
* 超时与重试

这如何对应用程序透明呢？答案是在网络层实现一种拦截器机制。一种流行的方法是使用代理，例如 `Envoy`^(⁴⁴)，它可以拦截网络流量，以便应用额外的逻辑来处理非功能关注点。例如，当发生网络错误时，代理可以多次重试请求。

#### 契约式集成的平台服务

另一组平台服务可以通过遵守契约来集成，也就是说，如果你遵守了该契约，就能使用其功能。例如：

* 日志记录（契约：将日志写入 `stdout` 和 `stderr`）
* 配置（契约：在启动时读取环境变量）

日志记录如何实现透明？Kubernetes 节点上的容器引擎可以将其容器的 `stdout` 和 `stderr` 流重定向到一个日志驱动程序，该驱动程序会将这些日志聚合到一个轮转的 JSON 文件中。然后，日志记录解决方案可以收集这些日志并将其聚合到一个中央数据存储中。

#### 接口集成的平台服务

使用某些平台服务要求我们的应用程序提供一个可由相应服务调用的接口。例如：

* 健康检查（`Kubelet` 检查存活和就绪端点）
* 监控（`Prometheus` 抓取由端点提供的指标）

我们已经讨论过，像 `Kubelet` 这样的 Kubernetes 组件会轮询健康检查端点，以确定应用程序的健康状况。同样的原理也可以应用于以明确定义的格式向监控系统暴露指标，例如，`Prometheus`^(⁴⁵) 是该领域的一个流行解决方案。

#### 紧耦合集成的平台服务

最后一类平台服务需要更改应用程序的代码。尽管应用程序必须进行更改，但功能本身是由平台服务提供的。例如：

* 追踪（需要将追踪 ID 传递给相应的请求）
* 身份验证与授权（需要访问用户信息）

为了实现请求追踪，我们需要一个 ID 来将不同的请求关联到一个所谓的跨度（span）上。我们至少需要一种方式来表达：由我们的代码发送的哪些请求应该与哪个跨度相关联。为了更具体地说明，让我们简要看一下在 Java 中如何使用 `OpenTracing`^(⁴⁶) 实现这一点，如清单 2-14 所示。

```java
@Inject Tracer tracer;
public void analyze(String text) {
    Span span = tracer.buildSpan("analyzeText").start();
    try (Scope scope = tracer.scopeManager().activate(span)) {
        // 在此跨度内执行操作
    } finally {
        span.finish();
    }
}
```

**清单 2-14**  
管理追踪跨度



### 平台无关性 – 让应用程序与 Kubernetes 解耦

尽管你选择 Kubernetes 作为应用的运行时环境，但应用本身应尽可能与底层平台保持松散耦合。理想情况下，应用甚至不应感知到自己正运行在 Kubernetes 中。你可能会问，那我们该如何利用 Kubernetes 提供的所有平台服务呢？

首先，这取决于平台服务的类型。如上一节所述，透明集成、契约集成和接口集成这三类平台服务几乎不会引入对 Kubernetes 的依赖。例如，由 `Kubelet` 调用的就绪探针和存活探针端点，用于定期检查应用健康状态。当应用迁移到非 Kubernetes 平台时会发生什么？最坏的情况是这些探针不会被使用；如果目标平台不提供健康检查功能，应用开发者必须自行实现，否则就只能忽略这一需求。

即使我们使用与追踪功能这类紧密集成的平台服务，也可以通过遵循 `OpenTracing` 等标准来减少依赖。如果我们决定迁移到另一个平台，而该平台也提供基于 `OpenTracing` 的服务，那就无需对应用做任何修改。

这些示例表明，确实可以以透明的方式使用 Kubernetes 服务，同时将耦合度降至最低乃至为零。然而，仍可能存在其他无法按上述方式使用的服务。对于这些服务，或为了获取运行时环境信息，我们需要从 Kubernetes 中提取数据。这应当是一个经过深思熟虑的决策。例如，访问 Kubernetes API 以读取特定（自定义）资源的状态。当我们通过定义自定义资源定义（CRD）将应用的某些信息存储在 Kubernetes 中时，就需要进行此类操作（我们将在第 4 章详细说明）。在图 2-18 的上半部分，可以看到引入对 Kubernetes API 依赖的示例。

![](img/514847_1_En_2_Fig18_HTML.png)

图 2-18

让应用程序与 Kubernetes 解耦

该应用通过调用 Kubernetes API 来访问自定义资源。此外，它还通过调用 `kube-apiserver` 直接读取 `ConfigMaps` 和 `Secrets` 中的配置。图的下半部分展示了如何避免这种情况：`Secret` 和 `ConfigMap` 的内容要么通过卷挂载映射到文件系统，要么通过环境变量注入。然而，通过读取特定自定义资源状态来访问 API 的需求是无法避免的。

尽管如此，虽然我们无法完全消除这种依赖，但可以将其从应用组件中移出，转入另一个独立的组件——例如同一 Pod 中的 Sidecar 容器，甚至是另一个 Pod（可对比第 6 章中的 Operator 模式）——从而尽可能保持应用的纯净。这样做的好处是，应用容器完全不了解 Sidecar 容器的存在。相反，Sidecar 会提供一个中立的内部 API 供应用调用。这种方法类似于本章前述“六边形架构——如何组织源代码？”一节中描述的依赖反转原则。如果你决定将应用迁移出 Kubernetes，只需弃用该 Sidecar，并为其新目标平台重写即可。

> **注意**  
> Sidecar 容器是与同一 Pod 中另一个容器并排运行的容器。这使你能够在不触及主容器的情况下，为运行应用代码的主容器添加功能。除其他作用外，它允许你将平台相关代码迁移到 Sidecar 中，同时保持主容器与平台无关。

### 环境清理

在继续之前，让我们通过移除 Local News 应用的实例以及非功能性需求测试来清理集群。请在 Git 仓库的根目录下运行列表 2-15 中的命令。

```
kubectl delete -f k8s/plain-manifests
kubectl delete namespace localnews
```

*列表 2-15 – 环境清理*

## 本章小结

在本章中，我们学习了多种架构风格。正确应用这些风格，不仅有助于改进应用现有的软件和系统设计，还能为充分利用 Kubernetes 的能力铺平道路。此外，我们还了解了不同类型的语言和技术，以及它们如何帮助我们编写完美适配 Kubernetes 运行环境的应用程序。最后，我们讨论了多种打包方案，这些方案同样有助于实现设计 Kubernetes 原生应用的目标。

掌握了这些知识，我们现在已准备好开发第一个应用。如何基于 Kubernetes 甚至直接在 Kubernetes 上进行开发，将是下一章的主题。

---

# 3. 基于 Kubernetes 与借助 Kubernetes 进行开发

在上一章中，我们重点讨论了应用设计。我们引入了示例应用，并以其为例演示了如何决策应用架构及其各个组件。接着，我们探讨了应用的技术栈，以及如何在编程语言、框架和打包方案之间做出选择。最后，我们举例说明了应用的非功能性方面，以及当应用承受实际负载时可能产生的影响。

在本章中，我们准备开始思考如何实现应用。我们将踏上一段旅程，逐步将容器和 Kubernetes 更深入地融入实际编码过程。我们所做的每一件事，都将再次通过 Local News 应用的组件来举例说明。



## 一刀切？

在深入实际的软件开发之前，让我们先暂停片刻，思考一下开发者们在软件开发时关心什么，以及是什么激励着他们。动机多种多样，但研究表明，除了薪资等外在激励之外，人们希望能自主地工作，并看到自己的工作产生实际价值。^(⁴⁷) 将这一观点应用到本章主题，意味着代码应该快速投入生产，新功能应该让客户满意。此外，开发者们希望专注于开发本身，而不是：

- 等待环境就绪
- 参加协调与整合会议
- 等待审批以使用新工具并将其部署，过程漫长

虽然这也许是一个共同点，但除此之外，开发者群体是高度异质化的。最显著的是，他们使用不同的编程语言，也拥有不同的业务领域经验；有些是全栈开发者，有些则具备强大的系统管理技能。有些人曾在敏捷甚至 DevOps 团队中工作，而另一些则在遵循更传统方法的组织中工作。因此，“一刀切”的方法行不通。

基于这个原因，我们将以本地新闻应用的组件为例，探讨几种不同的开发 Kubernetes 原生应用的方法。在此过程中，我们只关注开发的“内循环”（inner loop）。内循环描述了软件开发的第一阶段，传统上发生在开发者的本地机器上。图 3-1 展示了它涵盖了编码、构建与重载、验证以及调试，最终离开内循环，将代码推送到版本控制以进入 CI/CD 流水线。这时，外循环（outer loop）开始，代码被集成、测试，并最终部署。这将是第 5 章的主题。现在，让我们先聚焦于内循环。

![](img/514847_1_En_3_Fig1_HTML.png)

图 3-1

开发内循环

大多数开发者在其“内循环”中效率极高，而在探索采用容器和 Kubernetes 的优势时，保持这种速度与效率至关重要。

`Kubernetes` 并非为加速开发而设计，其核心重点是运行容器化应用。或许正因如此，关于如何使用 `Kubernetes` 和容器进行开发，甚至直接在 `Kubernetes` 上开发，并不存在“银弹”。相反，针对不同类型的应用，同样重要的是，针对不同类型的开发者，适用不同的软件开发风格。

## 重新审视本地新闻应用

假设一个虚构的开发团队正在开发第 2 章中已介绍过的本地新闻应用。基于第 2 章中讨论的所有关于编程语言和框架的内容，开发团队已选定图 3-2 中所示的技术栈作为起点。

![](img/514847_1_En_3_Fig2_HTML.png)

图 3-2

本地新闻应用及其技术栈

`Feed-Scraper` 和 `News-Backend` 组件均使用 Java 编写，前者使用 `Apache Camel` 框架，后者则使用 `Quarkus`。数据库是一个启用了 `PostGIS`^(⁴⁸) 扩展的 `PostgreSQL` 数据库，支持基于 SQL 的位置查询。`News-Frontend` 组件使用 TypeScript 结合 `AngularJS` 编写，而 `Location-Extractor` 组件则使用 Python 结合 `Flask`^(⁴⁹) 框架。

## Kubernetes 原生开发之旅

接下来，我们将看到，为容器和 `Kubernetes` 进行开发以及与之协同开发，是一段旅程，它将帮助你在内循环的软件开发中，乃至为你的 DevOps 和运维同事，收获越来越多的好处。

图 3-3 展示了这段旅程中要经历的步骤。在第一步中，我们忽略实际使用了容器和 `Kubernetes` 这一事实。我们称之为 `“不带 Docker”` 风格，因为采用这种风格的开发者会像开发传统、非容器化应用一样开发他们的应用。

![](img/514847_1_En_3_Fig3_HTML.png)

图 3-3

Kubernetes 原生开发之旅

第二步是将容器作为一种开发工具纳入其中。后续我们将其称为 `“从开发到 Docker”`。这有助于快速搭建环境，快速测试，而不会搞乱自己的系统，以及我们即将探讨的许多其他好处。

第三步是将 `Kubernetes` 直接引入内循环。我们将讨论三种不同的实现方法。每种方法都将通过一个基于 `Kubernetes` 开源扩展构建的示例实现来说明。相应地，我们将其称为 `“从开发到 Kubernetes”` 步骤。不得不说，围绕这一主题的生态系统非常活跃。虽然我们认为所展示的概念将会盛行，但最适合的工具可能会随时间推移而变化。

第四步不在本章讨论，但值得专门处理，将在第 4 章中介绍。我们称之为 `“全面拥抱 K8s”`。这并不意味着我们的软件运维将受制于 `Kubernetes`。相反，我们将展示，整合良好的团队如何受益于 `Kubernetes` 完全由软件定义的本质及其开放、可扩展的 `Kube-apiserver`，以使代码更清晰，并解决可维护性、可管理性或可扩展性等非功能性挑战。

## 1：不带 Docker

### 考量

容器和 `Docker` 自 2013 年起就已存在。从那时起，越来越多的组织开始采用它们来运行和开发软件。然而，在提议对成熟流程做出任何更改之前，值得回顾一下其优点以及哪些方面应予以保留。毕竟，大多数开发者在“不带 Docker”的情况下也做得很好。即使他们的软件打算在容器和 `Kubernetes` 上运行，这是否意味着他们在日常开发工作中也必须使用它们呢？构建容器镜像并部署到 `Kubernetes` 难道不应该是良好的交付流水线该做的事情吗？第二个问题的答案将是第 5 章的核心内容。现在，我们先专注于第一个问题，看看一位“不带 Docker”的开发者珍视其内循环的哪些方面。

在我们的虚构例子中，我们将以本地新闻应用的 `News-Frontend` 组件来具体说明“不带 Docker”的开发者。假设第一个冲刺的目标包括在浏览器中显示一张地图，以及在该地图上显示若干带有地理参考的新闻条目。如图 3-4 所示，该开发者并未使用容器，他精心设置了用于 `AngularJS` 和 `node` 包管理器（`npm`）的工作站，并包含了他经常使用的几个库。

![](img/514847_1_En_3_Fig4_HTML.png)

图 3-4

无容器的内循环



### 代码示例

如果你还没有将本书附带的 Git 仓库克隆到本地，请运行 `git clone https://github.com/Apress/Kubernetes-Native-Development`。如果你想在自己的机器上跟着操作，请打开 `snippets/chapter3/commands-chap3.md` 文件，其中包含了本章使用的命令集合。

在 Git 仓库中，你还会找到一个包含各个组件的文件夹。使用命令 `cd components/news-frontend` 进入新闻前端组件代码。

如果你不想在本地机器上安装 Node 和 node 包管理器 (npm)^((50))，请跳过后续步骤，直接熟悉代码库即可。最有趣的部分位于 `components/news-frontend/src/app` 目录，你可以在这里找到渲染地图的文件。通过 HTTP 连接后端的代码在 `news.service.ts` 文件中。如果我们想在不将新闻前端连接到实际后端的情况下查看地图上的新闻，就需要一个模拟服务。虽然这完全可行，但我们重点在于让开发者尽可能轻松地在自己的机器上启动新闻后端组件。

在没有后端连接的情况下启动新闻前端，将会显示一个空白地图。这需要运行列表 3-1 中的命令。可以使用 Angular CLI 工具 `ng` 以开发模式运行应用程序。在此之前，需要安装应用程序的依赖项，它们将被放入 `node_modules` 文件夹。

```
npm install -g @angular/cli@12.0.3
npm install
ng serve
列表 3-1
运行“无 Docker”的新闻前端
```

这将启动应用程序，监听地址为 `localhost:4200`，这是 Angular 的默认端口。你可以直接从浏览器访问它。这是一个用于开发 Angular 应用的简单且优化的配置。让我们将图 3-4 中描绘的内循环步骤映射到这个示例：

1.  **构建与重载** – 每当我们决定修改部分代码（Code）时，`ng serve` 将触发实时重载。
2.  **验证** – 我们可以在刷新浏览器后看到并验证我们的更改。
3.  **调试** – 基于浏览器中可用的开发者工具，我们可以在必要时进行调试。

在这里回顾这个简单的过程是值得的，因为显然，没有人愿意错过一个高度优化的内循环，而在使用容器时，你期望的功能只会更多，不会更少。但在我们转向“开发到 Docker”之前，让我们思考一下，除了需要保留哪些优点之外，“无 Docker”方法还面临着哪些挑战。

### 需要保留的优势

表 3-1 概述了我们在后续使用容器时应保留的一些关键优势。

表 3-1

需要保留的“无 Docker”优势

| 优势 | 组件上下文 |
| --- | --- |
| 专注于功能开发。 | 开发者专注于基于 leaflet 插件，提供一个在新闻地图上显示和筛选新闻的良好界面。 |
| 熟悉开发工具和集成开发环境 (IDE)，包括“无 Docker”开发者所需的所有插件和集成。 | 在 Visual Studio Code^((51)) 等开发 IDE 中，所有额外的插件（如 node 调试器或 Angular 语言服务）都是可用的。此外，开发者可以自行决定何时更新他们的工具或切换到其他 IDE。 |
| 内循环非常快速。 | 使用 `ng serve`，他们可以获得超快的热重载，并且可以快速地反复经历整个循环。 |

### 挑战

即使内部开发循环高度优化，挑战依然存在，因为开发者通常在一个团队中工作，必须与队友保持一致，而且开发者的开发机器并不等同于生产环境。表 3-2 显示了其中一些挑战。

表 3-2

开发挑战

| 挑战 | 组件上下文 |
| --- | --- |
| 等待时间和/或模拟工作量。 | 为了使用新闻后端组件进行测试，我们的“无 Docker”开发者必须等待队友将新版本推送到 CI/CD，以便其在预发布环境中可用。或者，他们也可以模拟接口。 |
| CI/CD 团队和运维团队的开发环境对齐。 | 在本地开发机器上，开发者使用 Node.js 12.22 版本，搭配 Angular v12 和 npm v6.14 以及多个 node 模块（依赖项），例如 leaflet。每当开发者或运维团队想要更改配置中的任何内容时，他们应该保持一致，以避免破坏功能或出现其他意外。 |
| 对打包为容器并运行在 Kubernetes 上的应用程序行为的不确定性。 | 当开发者在 macOS 笔记本电脑上测试其应用程序时，该应用程序将基于 Linux 基础镜像投入生产。这可能会导致开发环境中未出现的问题。 |
| 当团队成员休假或生病时，其他人难以继续其工作。 | 尽管采用“无 Docker”方式，我们的开发者是专业的，因此他们的最新更改始终在版本控制中。但他们笔记本电脑上的开发环境仍在家，并且很难在另一台开发者的机器上复制该环境，因为当他们不在时，没有人能访问它。 |

## 2：开发到 Docker

### 考量

在我们直接在 Kubernetes 上执行代码进入内循环之前，让我们先看看容器。在内循环中使用容器会显著改变一个步骤。图 3-5 揭示出，需要调整的是“构建与重载”步骤。例如，不同于在本地操作系统（OS）上使用 `ng serve` 启动进程，你现在是在容器镜像中将其作为隔离进程运行，它拥有自己的用户空间和操作系统，并且在本例中是 Angular 运行时。但一个区别是，每当代码发生变化或需要新的库时，必须重新构建容器镜像。

![](img/514847_1_En_3_Fig5_HTML.png)

图 3-5

包含容器的内循环

虽然这乍看起来是一种开销，但实际上不必如此，因为有方法可以自动化这个过程。但真正的优势在于，启动其他组件的方式对于每种编程语言和框架都完全相同，因为设置它所需的复杂性（例如安装特定的操作系统和特定的 Java 版本）都被隐藏在了 Dockerfile 中。这使得即使是可能对其他组件一无所知的“无 Docker”开发者，也能极其轻松地在自己的机器上启动新闻后端、Feed 抓取器和位置提取器组件。就本地新闻应用程序而言，这使他们免于处理 JVM、Quarkus、Python、它们的包管理器以及许多其他工具和依赖项。因为他们所需要的仅仅是一个容器运行时——在我们的例子中是 Docker——而其他所有东西都打包在容器镜像中，只需通过一个简单的 Docker 命令即可运行。

然而，图 3-5 也表明，对于启动单个组件，纯 Docker 已经足够，但一旦你转向多服务应用程序，我们将会发现存在更便捷的工具，例如 `docker-compose`。



### 代码示例

让我们以已经熟悉的 News-Frontend 代码为例，将其在容器中运行。

Docker 仍然是运行容器最流行的工具。如果尚未安装，请参考[*https://docs.docker.com/get-docker/*](https://docs.docker.com/get-docker/)并在你的机器上安装。

> **注意：** Podman 是 Docker 的一个绝佳替代品，因为它无守护进程运行，不需要 root 权限，并且在大多数用例下，可以通过设置“`alias docker=podman`”像 Docker 一样使用。^(⁵²)

### 在本地容器中运行 News-Frontend

现在我们在一个容器中运行 News-Frontend。前面已经提到 `Dockerfile` 是必备条件，它非常类似于通常在笔记本电脑上搭建环境以运行 Angular 应用时所做的事情。清单 3-2 列举了所需的步骤：

1.  使用基于 Linux 并预装了 Node.js 12 的容器镜像作为基础镜像，并从远程容器仓库拉取。
2.  选择镜像文件系统上的一个目录用于复制源代码。
3.  将包含依赖信息的 `package.json` 复制到容器的文件系统。
4.  根据该文件的内容，将依赖项安装到容器镜像中。
5.  将 Angular 应用的所有其他文件复制到文件系统的同一位置。
6.  声明暴露的端口（这仅用于提供信息，并不实际打开端口）。
7.  以开发模式运行应用。

> **注意：** 容器镜像是逐层构建的。每条指令（例如 `FROM`）都会生成一个层。当重建镜像时，只有发生变化的层及其后续层需要重新构建。这就是为什么先复制 `package.json`，安装依赖项，然后才将剩余部分复制到容器中。这样，每当代码发生变化时，只需重建上面的三层。

```
#### 基础镜像
FROM registry.access.redhat.com/ubi7/nodejs-12 AS builder
#### 存放源代码并运行命令的文件夹
WORKDIR /opt/app-root/src
COPY package.json /opt/app-root/src
RUN npm install @angular/cli && npm install
COPY . /opt/app-root/src
EXPOSE 4200
#### 运行应用程序，监听所有接口，使其可从宿主机访问
CMD ["ng", "serve","--configuration", "development", "--host", "0.0.0.0","--port","4200","--disable-host-check","--poll"]
```
*清单 3-2：News-Frontend 的 Dockerfile*

构建容器镜像需要运行 `docker build -f Dockerfile.dev -t frontend:dev`。注意要在 `components/news-frontend` 文件夹中执行此命令。该命令会查找 `Dockerfile.dev` 文件，按照其构建指令执行，并将镜像命名为 `frontend`，标签为 `dev`。

然后，使用 `docker run -p 4200:4200 frontend:dev` 运行容器镜像。这样，News-Frontend 即可在 `localhost:4200` 再次访问。显然，你不会希望每次更改代码时都重新运行它。但有一个简单的解决方法。Docker 提供了将你的机器上的一个文件夹挂载到容器文件系统的选项。第 1 章介绍的 Kubernetes 持久卷和持久卷声明的工作原理与此相同。如果我们将宿主机上 News-Frontend 组件的 `/src` 文件夹挂载到容器中，我们将体验到我们所熟悉的相同热重载功能。

因此，停止当前进程，通过运行 `docker run -p 4200:4200 -v $PWD/src:/opt/app-root/src/src frontend:dev` 重新启动容器。通过使用 `-v` 标志指定我们机器上的一个文件夹以及容器内的文件夹，我们实现了所需的效果。你可以通过更改 `src/app/app.component.html` 来测试，这将导致浏览器中 News-Frontend 立即重新加载。

### 使用 Compose 运行完整的本地新闻应用

现在，我们可以像“免 Docker”开发者一样方便地开发 News-Frontend 组件了。虽然我们也可以用 Docker 启动所有其他服务，但这会变得相当复杂。开发者在使用 `docker run` 命令时，需要知道其他组件的环境变量和要暴露的端口。此外，一个带有 DNS 的虚拟网络将有助于解析其他组件的名称。Docker 可用于创建虚拟网络，使服务能够通过其名称和端口进行通信。此外，启动服务可以写成一个脚本。但是，这需要大量的手动工作，而且有一种更简单的方法。Docker 提供了一个额外的实用工具，称为 `docker-compose`，它完全构建在 Docker 之上。请参考指南 [`https://docs.docker.com/compose/install/`](https://docs.docker.com/compose/install/) 为你的操作系统安装它。

使用 `docker-compose`，我们可以将构建和运行指令描述在一个文件中，并且可以同时为多个容器执行此操作。这个 `docker-compose` 描述然后引用 Dockerfile。让我们看看 `components/` 文件夹中的两个文件。清单 3-3 展示了 `docker-compose.dev-build.yaml` 的内容。在 `services` 键下，所有要启动的容器都被赋予一个名称，所有其他服务可以通过虚拟网络访问它们。News-Frontend 的规范基本类似于我们之前看到的 `docker run` 命令。所有其他服务也是从源代码构建的，通过运行 `docker-compose -f components/docker-compose.dev-build.yaml up`，所有容器镜像都会被构建并启动。请确保你在 Git 仓库的根文件夹中运行此命令。

此外，News-Frontend 组件的源代码再次从宿主机挂载到文件系统，以便利用 Angular 的热重载功能。如果你查看随附的 Git 仓库，你会看到 News-Backend 和 Location-Extractor 组件也有类似的示例。这是因为 Python Flask 和 Java Quarkus 都内置了实时编码/热重载功能。但是，这不适用于 Feed-Scraper 组件，因为它是标准的 Java，并且不附带开箱即用的热重载功能。

```
version: "3"
services:
news-frontend:
build:
context: news-frontend/.
dockerfile: Dockerfile.dev
restart: always
ports:
- 4200:4200
environment:
- NODE_IP=localhost
- NODE_PORT=8080
volumes:
- ./news-frontend/src:/opt/app-root/src/src
news-backend:
build:
context: news-backend/.
dockerfile: Dockerfile.dev
[ . . . ]
location-extractor:
[ . . . ]
feed-scraper:
[ . . . ]
postgis:
[ . . . ]
```
*清单 3-3：从源代码构建所有内容并启用热重载的 docker-compose 文件摘录*



#### 优化方法

阅读前几章后，你可能会对“从源代码构建所有组件”的方法产生一些怀疑，因为目前开发者只想专注于 `News-Frontend` 组件。

容器的主要优势之一在于：你无需处理应用其他部分的源代码，因为容器镜像让一切变得可打包且可复用。如果你对此有所怀疑，那完全正确！在我们的演示场景中，所有内容都存放在同一个 Git 仓库中，这使得重新构建一切成为可能。但除了当前正在开发的 `News-Frontend` 之外，更好的做法是使用由其他负责组件（例如 `News-Backend` 或 `Location-Extractor`）的团队成员构建并发布到容器注册表的容器镜像。正如我们将在第 5 章中学到的，这些镜像已经通过持续集成（CI）流水线进行了一些测试，因此是更好的选择。清单 3-4（位于 `components/news-frontend/docker-compose.yaml`）基本将服务部分中的 `build` 键替换为了 `image` 键，后者包含对容器注册表的引用。因此，只有 `News-Frontend` 组件会从源代码构建，而其他所有服务都将使用来自容器注册表的镜像。

```
version: "3"
services:
news-frontend:
build:
context: news-frontend/.
dockerfile: Dockerfile
restart: always
ports:
- 4200:4200
volumes:
- ./news-frontend/src:/opt/app-root/src/src
news-backend:
image: quay.io/k8snativedev/news-backend
[ . . . ]
[ . . . ]
清单 3-4
用于 News-Frontend 和拉取镜像的 docker-compose 文件节选
```

现在，使用 `docker-compose -f components/news-frontend/docker-compose.yaml up` 运行本地新闻应用，即可从源代码构建并仅运行 `News-Frontend`，而其他所有组件则使用从容器注册表拉取的容器镜像。同样，我们的开发者可以在源代码上工作，并享受热重载功能，因为源代码已挂载到 `News-Frontend` 容器的文件系统中。

尽管如此，在某些情况下，你可能还是希望从源代码构建所有内容。一个可能的原因是使用不同的处理器架构，例如 `amd64`、`arm64`、`s390x` 或 `ppc64le`。因为即使容器镜像打包了所有内容，基础镜像、库以及编译产生的机器码在部分程度上仍然是为特定处理器架构定制的。

**注意**

`News-Backend` 和 `Location-Extractor` 组件也可以采用相同的技术。每个组件文件夹中都准备了一个 `docker-compose.yaml` 来供你尝试。不过，热重载功能必须由框架提供。`Location-Extractor` 组件使用的 Python Flask 框架以完全相同的方式支持热重载。`News-Backend` 组件使用的 Quarkus 框架也内置了此功能，但由于 Java 的 JIT 特性，其工作方式略有不同。

#### 优势

我们探讨了如何使用容器开发示例应用的组件。而容器正是我们最终将在 Kubernetes 上运行的内容。但在我们进入名为“Dev-to-K8s”的下一个阶段之前，请思考一下我们已经从使用容器中获得了哪些好处。表 3-3 反映了这些优势。

**表 3-3** 在开发中使用容器的优势

| 优势 | 组件上下文 |
| --- | --- |
| 从操作系统、依赖项到代码的一切都打包在容器中。 | 不仅 `News-Frontend` 可以被打包并以相同方式供所有团队成员使用，其他所有服务也是如此，这使得所有开发者都能轻松地在早期测试真实组件的集成。 |
| 缩小了与生产环境的差距。 | 因为容器拥有自己的运行时，资源消耗和启动时间等指标对于后续阶段更有意义。特别是当生产中使用的 `Dockerfile` 也存在于仓库中时，早期测试的价值尤为突出。对于 `News-Frontend`，提供了 `Dockerfile.dev` 和 `Dockerfile.build-multi`。后者在 Nginx Web 服务器中运行 Angular 应用，这可能是生产环境中的一种运行方式。 |
| 采用正确的开发技术，“内循环”几乎不会中断。 | Angular 的热重载非常快，并且在容器内运行时无需额外工具即可保留此功能。 |
| 多服务应用可以非常快速地开发和启动。 | 即使 `News-Frontend` 的开发者可能并未意识到，不仅需要启动 `News-Backend` 组件，还需要启动另外两个组件和一个 PostgreSQL 数据库来为 `News-Frontend` 提供输入。使用容器，以统一方式一次性启动多个组件只需一个命令，甚至还提供了 DNS 和网络选项。 |
| 首次测试集成的机会。 | 可以轻松检查真实的新闻条目是否在 `News-Frontend` 上正确显示。 |

### 挑战

在开发中使用容器并不能完全消除与生产环境的差距，但它比“无 Docker”方法更接近生产环境。首先，用于开发的容器通常**不是**生产中使用的同一个容器镜像。主要原因是，我们优化了用于开发的镜像以缩短周转时间，例如实现实时重载、调试等功能。例如，部署到生产环境时，`News-Frontend` 可能会运行在合适的 Web 服务器（如 Nginx）中。我们之前简要提到过，仓库中存在一个负责处理此问题的 `Dockerfile.build-multi`。你可以在所有其他组件中找到类似文件。开发者可以使用这些文件在内循环中提前进行一些测试。其次，即使如此，你仍然是在自己的开发机器上运行容器，而不是在 Kubernetes 上。表 3-4 概述了“Dev-to-Docker”面临的挑战。

**表 3-4** 关于“Dev-to-Docker”的挑战

| 挑战 | 组件前端 |
| --- | --- |
| 应用被打包为容器，但在 Kubernetes 上运行还需要更多步骤。 | 前端应用的一个常见挑战是与后端的客户端通信，而 Kubernetes 提供了自己的方式来暴露应用。在 Kubernetes 中运行多服务应用与 Docker 方法有所不同。`News-Frontend` 是一个客户端应用。`News-Backend` 不是客户端应用，但必须可公开访问；否则，当 `News-Frontend` 的代码在浏览器中执行时，它将无法检索信息。使用 Docker，这完全不是问题，但当我们把应用运行在 Kubernetes 中时，情况就变了。 |
| 本地机器的资源限制。 | 纯 Angular 的 `News-Frontend` 几乎不会让本地机器达到极限。然而，在真实的应用中，后端服务很快就能做到这一点。一个用于代码执行的远程 Kubernetes 集群可以轻松解决这个问题。仅用少量 RSS 新闻源进行测试，几乎不会使本地机器达到极限。但是，如果我们需要每秒分析数千个 RSS 源，这很快就会成为问题。 |
| Kubernetes 服务器上的并发工作负载。 | 在本地机器上开发时，你不会遇到与其他项目和应用共享资源的问题。同样，当你的应用在 Kubernetes 生产集群中运行时，这可能会导致意外情况。 |

## 3: Dev-to-K8s



### 注意事项

在开发环境与生产环境之间缩小差距能够缩短上市时间，这几乎已成为一条公理。通过使用容器镜像执行代码，我们已经朝着这个方向迈出了一大步，因为这能让我们的开发者同事免于处理操作系统、运行时和依赖管理的具体细节。这种方法不仅对开发者有益，运维团队也同样受益，因为他们接收到的是一个最大程度减少了不兼容可能性的打包应用。

重要的是，让我们在此回顾一下在讨论“开发到 Docker”方法的优势时已经遇到的一个区别：在开发过程中使用的容器镜像（通常以开发模式执行应用）并非生产环境所使用的那个。在接下来的内容以及第 5 章中，我们将重点聚焦于基于`Quarkus`的`News-Backend`组件。一方面，`Quarkus`拥有极其便捷的开发模式；另一方面，它专为在生产环境的容器中运行而设计，并自带了 CI/CD 流水线构建所需的一切。显然，如果 CI/CD 工具用于构建生产镜像的`Dockerfile`对开发团队可用，那么在内循环中定期测试这些镜像就很有意义。错误发现得越早越好。

然而，即使我们将代码的执行迁移到`Kubernetes`，甚至最终实现实际编码的迁移，开发与生产环境之间仍然存在差距。但`Kubernetes`的一个优点在于，它几乎可以在任何地方运行——无论是在你的笔记本电脑、一台`Raspberry Pi`、云端的几个虚拟机、一台大型机，还是来自某个云提供商的托管服务。更重要的是，无论底层硬件平台或提供商是谁，`Kubernetes`的概念都是相同的。因此，这些概念中有许多可以直接用于内循环，并使向测试和生产环境的过渡变得更加容易。例如配置管理、服务间通信、扩缩容功能、健康检查和资源配置。此外，`Kubernetes`还提供了一种简单的方法来试用组件的不同版本并比较其行为。

更进一步来说，虽然本地的`Minikube`甚至某个组织的开发`Kubernetes`集群规模不如预发或生产集群，但与非性能相关的问题将会被更快地发现，整体上市时间也会缩短。

到目前为止，我们一直使用`Minikube`来测试一切。遗憾的是，仅靠`Minikube`——或其他任何`Kubernetes`集群——并不能真正在软件开发的内循环中帮助我们。因为使用普通的`Kubernetes`来执行和测试我们的组件，流程会相当繁琐。它通常需要以下步骤：

1.  (重新)构建容器镜像。
2.  使用容器仓库引用和标签（例如当前版本或提交 ID）为镜像打标签。
3.  将其推送到容器仓库。
4.  在`Kubernetes`中(重新)部署。

在编码示例中，我们将看到这个过程是不可持续的。虽然这对于自动化交付流水线是正确的做法，但在开发内循环中它耗时太长。因此，在像图 3-6 所示那样手动执行一次之后，我们将介绍三种方法，这些方法既不会影响开发者的效率，又能缩小开发与生产环境之间的差距。

![](img/514847_1_En_3_Fig6_HTML.png)

**图 3-6** 使用 Kubernetes 的内循环

### 编码示例

#### 手动部署到 Kubernetes

现在让我们转向负责开发`News-Backend`和`Feed-Scraper`组件的“Dev-to-K8s”开发者。`News-Backend`组件位于应用程序的中心，因此对其周围的每个组件都有依赖关系。此外，它还需要相当多的配置。因此，他们决定先从`Feed-Scraper`组件开始。

如前所述，出于演示目的，我们将手动执行一次以`Kubernetes`集群作为执行环境的“构建与重新加载”阶段。第一步是构建容器镜像。为标准的 Java 应用程序构建容器镜像，即使在开发阶段也是一个多步骤的过程。首先，源代码必须被编译成字节码，然后通常被打包，例如打包成一个可运行的 jar 文件，最后在 JVM 上执行。Docker 允许我们通过所谓的“多阶段构建”来实现这一点。清单 3-5 展示了如何使用安装了 Maven 和 JDK 的 Linux 基础镜像来构建我们的 jar 文件。然后，使用`COPY --from`指令将 jar 文件复制到另一个 Linux 基础镜像的文件系统中。在第二个阶段中，我们运行我们的应用程序。第二个阶段的容器镜像除了我们显式复制的文件外，不包含任何用于构建应用程序的镜像痕迹。

```
##### 构建阶段
FROM docker.io/maven:3.6.0-jdk-11-slim AS build
COPY src /home/app/src
COPY pom.xml /home/app
RUN mvn -f /home/app/pom.xml clean package
#
##### 运行阶段
FROM docker.io/openjdk:11-jre-slim
COPY --from=build /home/app/target/feed-scraper-jar-with-dependencies.jar /usr/local/lib/feed-scraper.jar
ENTRYPOINT ["java","-jar","/usr/local/lib/feed-scraper.jar"]
```

**清单 3-5** 用于多阶段构建的 Dockerfile

现在`Dockerfile`已经准备就绪，可以构建应用程序了。如果不能从容器仓库拉取镜像，`Kubernetes`几乎毫无用处。因此，需要为镜像打标签并将其推送到容器仓库。清单 3-6 展示了完成此操作的命令。你可以随意使用任意容器仓库。在本书中，使用了`Quay.io`^(⁵³)和`DockerHub`^(⁵⁴)。两者都提供注册免费账户的选项。在创建了`DockerHub`账户后，镜像的路径看起来会像`docker.io/<your-username>/feed-scraper`。请替换清单 3-6 中粗体标记的部分并运行命令。

```
cd components/feed-scraper
docker build -f Dockerfile.build-multi -t feed-scraper .
docker tag feed-scraper quay.io/k8snativedev/feed-scraper
docker push quay.io/k8snativedev/feed-scraper
```

**清单 3-6** 手动构建、推送和部署流程

**注意**

`Minikube`能够重用你本地的 Docker 守护进程或你用`Podman`构建的容器镜像来进行本地实验。这样，`Minikube`就可以访问你机器上的所有镜像，无需其他容器仓库。^(⁵⁵)你可以随意探索这项功能。

最后一步是将应用程序部署到`Kubernetes`。这可以通过使用`kubectl`工具的 CLI 命令来完成。我们可以直接在 CLI 上提供所有参数，也可以用声明式的`YAML`方式来完成。`Feed-Scraper`组件不需要很多`Kubernetes`资源。它甚至不需要一个`Kubernetes` Service 来让其他组件发现它，因为它只是将新闻推送到`News-Backend`组件。但当所需的配置越多，通过 CLI 进行命令式部署就越不可取。声明式的`YAML`表示法提供了更多配置选项，并使其更加明确和可重复。此外，如果将其检入版本控制，每次更改都可以轻松追踪。清单 3-7 展示了`Feed-Scraper`组件的`Kubernetes` Deployment 的`YAML`配置。



```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: feed-scraper
spec:
  replicas: 1
  selector:
    matchLabels:
      app: feed-scraper
  template:
    metadata:
      labels:
        app: feed-scraper
    spec:
      containers:
        - command:
            - java
            - -jar
            - /usr/local/lib/feed-scraper.jar
          image: quay.io/k8snativedev/feed-scraper
          name: feed-scraper
          env:
            - name: SCRAPER_FEEDS_URL
              value: https://www.nytimes.com/svc/collections/v1/publish/https://www.nytimes.com/section/world/rss.xml
            - name: SCRAPER_FEED_BACKEND_HOST
              value: news-backend
```

清单 3-7：Feed-Scraper 的声明式部署

即便是通过命令行直接进行命令式部署，也无法实现的一项配置是覆盖清单 3-7 的 `command` 部分中的 `java -jar /usr/local/lib/feed-scraper.jar` 命令。我们为什么要这样做？在本例中，Feed-Scraper 组件的实现方式使得它可以读取环境变量以实现动态配置。然而，你需要自行实现或依赖支持读取环境变量的框架（例如 Quarkus 或 Apache Camel）。纯粹的 Java 程序只会读取可通过入口点配置的系统属性（通过 `-D<name>=<value>` 指定）。清单 3-8 展示了两种部署方式的命令。

```
##### 命令式
kubectl create deployment feed-scraper --image=quay.io/k8snativedev/feed-scraper --replicas=1
##### 声明式
kubectl apply -f k8s/plain-manifests/feed-scraper-deployment.yaml
```

清单 3-8：命令式与声明式对比

**注意**

虽然 `kubectl create` 仅在首次创建对象时有效，之后再次执行会抛出错误，但 `kubectl apply` 会根据 YAML 中的规范创建或更新对象。它还会在 YAML 中设置一个注解，记录最后一次应用配置的时间。

正如之前指出的，无论是在内部循环中测试每一个代码变更，这显然都不是合适的方法——无论部署方式是命令式还是声明式。

假设我们的“从开发到 K8s”开发者已经完成了 Feed-Scraper 的开发，而他们的一位负责开发 Location-Extractor 组件（用于提取位置及其坐标）的队友也提供了一个可用的原型。

接下来是什么？我们的“从开发到 K8s”开发者转向了 News-Backend 组件。我们了解到，现代 Java 框架 Quarkus 已被选为编程框架，Apache Camel 则用于从 Feed-Scraper 消费数据并将其分发到 Location-Extractor 组件。由于需要与所有其他服务集成，这位开发者希望直接在 Kubernetes 上进行开发。接下来我们将介绍三种实现方式：

1. 本地开发 – 在 Kubernetes 上执行
2. 本地开发 – 混合执行
3. 在 Kubernetes 上开发 – 在 Kubernetes 上执行

##### 清理

下一节需要一个干净的环境。因此，请运行 `kubectl delete -f k8s/plain-manifests/feed-scraper-deployment.yaml` 进行清理，以从默认的 Kubernetes 命名空间中删除 Feed-Scraper 部署。

### 本地开发 – 在 Kubernetes 上执行

将 Kubernetes 集成到内部循环的第一种方式是继续在本地机器上开发，并在 Kubernetes Pod 中运行的容器内执行代码。然而，如果这一过程没有自动化，则不可行。幸运的是，可以通过描述如何使用 docker 和 docker-compose 开发时已经解释过的方式来实现自动化。关键在于利用编程框架的热重载功能，并再次将源代码文件夹挂载到容器的文件系统中，但这次是挂载到运行在 Kubernetes Pod 内部的容器的文件系统中。

图 3-7 展示了如何通过 Red Hat 主导的开源项目 `odo` 来实现这一点。请按照官方安装指南^(⁵⁶) 安装所需的 CLI 工具。代码示例已在版本 `v2.4.3` 上测试过，你可以使用该版本替换安装指南中二进制文件下载链接中的 `latest`，以确保兼容性。

![图 3-7](img/514847_1_En_3_Fig7_HTML.png)

图 3-7：本地开发 – 使用 `odo` 在 Kubernetes 上执行

这个 CLI 工具提供了与 docker-compose 类似的配置选项，但专为 Kubernetes 部署而设计。虽然它由 Red Hat 针对其自身的 Kubernetes 平台 OpenShift 构建，但可以在任何 Kubernetes 集群上使用，无需在集群上安装任何东西。

如果我们的开发者要独立开发 News-Backend 组件，那将非常简单。`odo` CLI 工具提供了一种简单的入门方式。通过运行 `odo create`，可以针对多种编程语言进行配置。这会创建一个 `devfile.yaml`，并生成一个 `environment.yaml`，可以进一步修改。在我们的案例中，由于涉及 PostgreSQL 数据库的连接字符串等一些配置参数，这一步是不可避免的。此外，由于我们还没有构建任何模拟接口，Feed-Scraper、Location-Extractor 和 PostgreSQL 数据库也需要在集群上可用，以测试 News-Backend 组件的功能。

我们现在试图实现的目标，本质上与“从开发到 Docker”开发者在启动所有组件（除他们想要开发的 News-Frontend 组件外）时最终所做的相同——即从已构建好的容器镜像中启动其他组件。现在，所有服务都应从已构建好的容器镜像中部署，只有 News-Backend 需要以开发模式启动，并将其 `src/` 文件夹再次同步到运行在 Kubernetes Pod 中的容器。不过，这次容器将运行在集群的 Kubernetes Pod 中。



#### 使用 Odo 开发 News-Backend 组件

让我们从使用 `odo` 部署 News-Backend 组件开始。如前所述，通常你会使用 `odo create` 命令生成一个 devfile。Devfile 是一个描述并定义我们一个或多个组件开发环境的文件。它还会在 `.odo/env` 文件夹中创建一个 `env.yaml` 文件，其中包含正在开发组件的一些基本元数据。在本例中，它仅包含 News-Backend 组件。

`odo create` 并非必需，因为我们在 `components/news-backend` 文件夹中已经提供了一个 `devfile.yaml`。原因在于，如前所述，我们需要对 `odo` 为我们的 News-Backend 组件基于 Quarkus 生成的 devfile 模板做一些修改。主要的修改是必须更改一些环境变量以及应用程序如何连接到 PostgreSQL 数据库。清单 3-9 展示了自定义 devfile 的摘录。

```
schemaVersion: 2.0.0
metadata:
name: news-backend
[......]
components:
- name: tools
container:
image: registry.access.redhat.com/ubi8/openjdk-11
env:
- name: backend.nlp.url
value: http://location-extractor:8081/get_loc
- name: quarkus.datasource.jdbc.url
value: jdbc:postgresql://postgis:5400/...
[......]
commands:
- id: init-compile
exec:
component: tools
commandLine:"mvn -D... compile"
[.....]
- id: dev-run
exec:
component: tools
commandLine: "mvn -Dquarkus-profile=odo-dev quarkus:dev ..."
[.....]
清单 3-9
devfile.yaml 节选
```

现在，必须按照清单 3-10 中的命令，使用 `odo` 将 News-Backend 组件部署到我们的集群。这将生成一个 Kubernetes Deployment，你可以通过使用 `kubectl` 查询集群来轻松检查该部署。在我们的例子中，`--project` 标签是 Kubernetes Namespace 的同义词。这是因为 `odo` 与 OpenShift 相关联，后者引入了 Kubernetes 资源“project”，它为普通的 Kubernetes 命名空间提供了一些扩展。最后，使用 `odo watch`，我们可以获得熟悉的热重载功能，每个代码更改都会直接在 Kubernetes 中触发重新加载。运行清单 3-10 中的所有命令。由于需要拉取基础镜像并且需要运行 Maven，首次执行此操作需要一些时间，具体取决于你的网络连接速度。

```
cd components/news-backend
kubectl create namespace news-backend-dev
odo push --project news-backend-dev
odo watch --project news-backend-dev
清单 3-10
在 Kubernetes 上使用 odo 部署 News-Backend
```

请注意，尽管我们刚刚执行了 `odo push` 并且我们的代码创建了一个 Kubernetes Deployment，但似乎我们绕过了构建镜像的步骤。然而，事实并非如此。Devfile 始终包含相应编程语言的基础镜像——在本例中是 OpenJDK 11 镜像——并且通过清单 3-9 中所示的 `commands` 部分，指定了需要在此基础镜像上启动应用程序所需的命令。这些命令可以通过将其设置为 Default 在启动时初始运行，也可以通过 `odo` CLI 工具手动触发。

尽管我们没有在此处这样做，但我们将在开发 Kubernetes 的第三个选项中看到，devfile 可以扩展以同时启动多个组件。我们甚至可以用这种方式启动整个 Local News 应用程序，但有一种更好的方式，我们将在下一部分中探讨。

现在，我们的“从开发到 K8s”开发者可以直接在 Kubernetes 中启用热重载进行开发。就像 `odo` 可以启动其他组件一样，它也可以通过 `devfile.yaml` 为你创建 Kubernetes Service 和 Ingress；但是，我们在此处禁用了它，因为我们将在下一部分中，将所有这些资源与 Local News 应用程序的其他组件一起单独部署。

不过，如果你等不及要在下一部分测试 `odo watch`，你可以修改位于 `components/news-backend/src/main/resources/META-INF/resources/index.html` 的文件，一旦你保存了对 HTML 文件的任何更改，`odo watch` 就会推送这些更改。清单 3-11 展示了此过程，对于此类更改仅需几毫秒。由于我们还没有 Kubernetes Service 或 Ingress，检查更改是否生效需要进行端口转发，例如通过“`kubectl -n news-backend-dev port-forward deployments/news-backend-news-backend 8080:8080`”。然后你可以通过 `localhost:8080` 检查 HTML。

```
Waiting for something to change in /home/k8snativeuser/localnews/components/news-backend
File /home/k8snativeuser/localnews/components/news-backend/src/main/resources/META-INF/resources/index.html changed
Pushing files...
清单 3-11
Odo 捕获本地源代码的更改并推送它们
```

**注意**

在进行涉及较大文件和编译的更改时，我们注意到 `odo` 有时无法重建组件并反映更改。重试一两次后，它通常会成功。这是一个快速发展的开源项目，所以欢迎尝试新版本。

通过 `odo` 使用“`odo log news-backend --project news-backend-dev`”检索日志显示，我们的组件希望在 PostgreSQL 数据库中创建一个 schema。因此，为了实际测试新功能，需要其他组件以及 News-Backend 的常规 Kubernetes Service。现在，让我们将它们部署到同一个命名空间中。



#### 使用 Helm 部署

如前所述，其他组件的部署可以通过在 devfile 中指定多个组件，使用 `odo` 完成。不过，我们采用了另一种方法。在第 5 章中，我们将介绍构建可用于 CI/CD 管道的概念，其中包括将测试过的镜像推送到容器注册表，并将其部署到测试或预发环境的 Kubernetes 中。我们将在 Kubernetes 部署中使用一个非常流行的工具：**Helm**。Helm 是一种用于 Kubernetes 清单的模板化语言。

如何为 Kubernetes 编写 YAML 文件已经解释过，纯清单文件存储在 `k8s/plain-manifests` 中供您参考。在这些 YAML 文件中，存在许多冗余的值，例如部署名称、标签、选择器或端口。Helm 模板可以用参数填充，这些参数可以在一个集中的 `values.yaml` 文件中指定。这些值及其模板共同构成一个 Helm Chart，一旦安装此类 Chart，模板中的变量就会被填充。Helm 还使发版透明化，并提供了一种简单的回滚到先前版本的方法。图 3-8 展示了构成 Helm Chart 的文件。如您所见，您还可以为不同环境保留不同的 `values.yaml` 文件。我们后续将使用的 Helm Chart 可以在 Git 仓库中的 `k8s/helm-chart` 目录下找到。

![图 3-8](img/514847_1_En_3_Fig8_HTML.png)

图 3-8：构成 Helm Chart 的文件

因此，Helm 部署了我们的整个应用程序。如果没有 Helm，我们会在 devfile 中指定部署指令，这样就会导致部署指令重复，因为无论如何我们之后都会使用 Helm。由于我们不想引入任何重复，让我们将两种方法结合起来，用 Helm Chart 部署除 News-Backend 组件之外的所有内容，而该组件已在开发模式下使用 `odo` 部署。

文件夹 `k8s/news-backend/helm-chart` 包含 `values.yaml` 以指定参数。在 `templates/` 文件夹中，我们找到了所有我们已熟知的 Kubernetes 清单，但这次它们是作为模板存在的。安装 Helm Chart 意味着 Helm 将此安装作为一个发行版本进行跟踪，用值填充所有模板，并最终在集群上创建它们。清理也非常简单，因为所有通过 Helm 安装的资源都可以通过运行 `helm uninstall` 命令来清除。列表 3-12 显示了通过 Helm 安装应用程序的命令。如果您还没有安装，请按照官方指南安装 Helm CLI 工具。在本书中，我们使用 Helm v3.7.0 测试了所有内容。

```
helm install news-backend-dev k8s/helm-chart -n news-backend-dev --set newsbackend.deployment="off"
```

列表 3-12：Helm Chart 安装

在第 2 章中，我们说明了用 YAML 编写的 Kubernetes 清单不提供循环或条件执行功能。然而，仔细观察 `values.yaml` 和 `k8s/helm-chart/templates/news-backend-deployment.yaml` 文件，就会发现 Helm Chart 提供了一些基本的控制流结构。具体来说，支持 `if/else`、`with` 和 `for-each` 语句。这很方便，因为我们可以通过 `--set` 标志“禁用”通过 Helm 对 News-Backend 组件的部署，该标志会覆盖 `values.yaml` 文件中的值。这样，除了已经用 `odo` 安装的 News-Backend 组件外，其他所有内容都会使用默认值进行部署。

列表 3-13 展示了如何使用一个带有等于运算符的简单 `if` 语句来禁用或启用整个 News-Backend 的 Deployment 对象。

```
{{ if eq .Values.newsbackend.deployment "on" }}
apiVersion: apps/v1
kind: Deployment
[ ...... ]
{{ end }}
```

列表 3-13：使用流程控制部署 Helm Chart

过一会儿，根据网络连接速度，应用程序将启动并运行。可以使用 `kubectl get pods -n news-backend-dev` 进行检查。如果您在 Minikube 上运行，可以使用 `minikube service news-frontend -n news-backend-dev` 获取前端的 URL。在云上的 Kubernetes 集群中，通过 `kubectl get nodes -o wide` 获取任意工作节点的公共 IP，并附加端口 31111，这是分配给 News-Frontend 组件的 Kubernetes Service 的公共可用端口。在第 1 章的“什么是 Service？”部分，我们解释了通过特定端口直接向公共网络暴露 Kubernetes Service 的方法称为 **NodePort**，顾名思义，它会在你的所有 Kubernetes 工作节点上开放一个端口。

> **注意：** 在使用 Local News 应用程序的许多示例中，News-Frontend 和 News-Backend 组件都通过 NodePort 暴露。为了更具体且易于理解，News-Frontend 始终使用 31111 端口，News-Backend 使用 30000 端口。这样做的缺点是每个 NodePort 只能分配一次。因此，我们建议您遵循清理说明，因为如果 Local News 应用程序已经部署在一个命名空间中，由于端口冲突，它将无法在集群的其他位置部署。如果您清楚自己在做什么，也可以选择在 Helm 或清单中调整 NodePort 值。您也可以完全移除具体值，这样每次新部署时都会分配随机值。

现在所有组件都在 Kubernetes 中启动并运行，但 News-Backend 组件的开发仍在我们的“Dev-to-K8s”开发者本地 IDE 中进行，对代码的每次更改都会同步到运行在 Kubernetes 集群内的容器中。

如果您之前部分运行的 `odo watch` 仍在运行，您现在可以对 News-Backend 的源代码进行更改，并能够监控它们与其他组件的完整集成。类似于我们获取 News-Frontend URL 的方式，News-Backend 的 URL 可以通过 `minikube service news-backend -n news-backend-dev` 获取，例如，用于测试组件的 REST 端点或渲染后的 HTML。

> **注意：** 谈到暴露应用程序：即使 `odo` 也可以通过在前一部分所述的 devfile 中指定 `endpoints` 键来创建 Kubernetes Service，但 Helm Chart 中并未禁用 News-Backend 的 Kubernetes Service。然而，目前它不支持创建 NodePort 类型的 Kubernetes Service，这使得 News-Backend 组件无法从集群外部访问。而这是 News-Frontend 组件连接它所需的，因为该组件从浏览器端在客户端进行连接，否则无法访问。

### 清理工作

在深入探讨下一个主题之前，让我们通过移除使用 `odo` 创建的 Kubernetes Deployment、卸载 Helm Chart 以及删除命名空间来清理集群，如列表 3-14 所示。

```
odo delete news-backend --project news-backend-dev
helm uninstall news-backend-dev -n news-backend-dev
kubectl delete namespace news-backend-dev
```

列表 3-14：清理工作



#### 本地开发 - 混合执行模式

将 Kubernetes 纳入内部循环的第二种方式是：仍然在本地进行开发，但同时也在本地和 Kubernetes 中执行。听起来有些令人困惑？让我们通过开发本地新闻应用的最后一个组件——`Location-Extractor`（位置提取器）来加以说明。该组件负责从新闻文本中提取位置信息。它通过 `News-Backend`（新闻后端）组件获取新闻，并为提取出的实体赋予经纬度值，然后再将其发回给 `News-Backend`。随后，`News-Frontend`（新闻前端）会查询 `News-Backend` 组件，该组件从 PostgreSQL 数据库中获取数据，以便将这些位置显示在地图上。`Location-Extractor` 组件基于 Python 构建，因为 Python 提供了许多用于自然语言处理（NLP）和文本分析的强大库。在这个案例中，主要使用了流行的 NLP 库 `spaCy`。^(⁵⁸)

在“从开发到 K8s”的第一部分中，我们直接在 Kubernetes 上执行，并将本地源代码文件夹与运行在 Kubernetes Pod 内的容器进行文件同步。虽然这种方式在处理小文件时速度很快，但在处理大文件时可能会拖慢速度——想象一下大型数据集甚至机器学习模型。此外，虽然可以通过 `odo` 附加远程调试器，但其体验与您喜爱的 IDE 相比仍然有所不同。

现在，我们将讨论一种更加灵活的“混合”执行方法，之所以称其为“混合”，是因为我们将把正在开发的组件——`Location-Extractor`——放在本地运行，而将其他组件保留在我们的 Kubernetes 集群上运行。图 3-9 展示了这种方法。实际上，我们还会看到，我们也将从之前构建的容器镜像中把 `Location-Extractor` 部署到集群中。这样一来，就好像有一个开关，可以将传入的流量（例如来自 `News-Backend` 的流量）路由到我们在开发机上运行的本地 Python 进程，或者路由到运行在 Kubernetes Pod 中的 `Location-Extractor` 容器。

![](img/514847_1_En_3_Fig9_HTML.png)

**图 3-9** – Kubernetes 上的混合执行模式

因此，我们可以部署整个应用程序——例如，就像我们刚刚使用 Helm Chart 所做的那样——并拦截 Kubernetes 服务正在路由到其某个 Pod 的流量。那么，我们将重新路由到何处？没错，正如已经指出的那样，路由到我们开发机上运行的本地进程。

它是如何工作的？另一个容器会被部署到我们想要拦截的组件的 Pod 中（在本例中是 `location-extractor` Pod），并且该容器会重新路由所有请求。在图 3-9 中，它被显示为 *拦截器*：*流量代理* 容器，它充当一个代理角色，可以将请求路由到本地运行的服务，或者路由到与该代理一起在 Kubernetes 中运行的实际容器。这使得与其他服务的集成变得十分便利。此外，由于开发和代码执行都在本地机器上进行，开发人员可以在他们熟悉的环境中工作。

##### 使用 Helm 安装应用程序

一个提供此功能的优秀开源项目是 `telepresence.io`。同样，它提供了一个 CLI 工具。^(⁵⁹) 与 `odo` 不同，你不免需要在集群中安装一个所谓的“流量管理器”（traffic manager），以建立从 Kubernetes 到本地机器的连接。^(⁶⁰) 在以下的示例中，我们使用了 *v2.4.9* 版本，你可以用此版本替换安装指南中的 *latest*。

在 CLI 和 Minikube 都具备了 `telepresence` 所需的先决条件后，在 Kubernetes 中创建一个新的命名空间。清单 3-15 展示了如何使用 Helm 部署整个应用程序——这次无需停用任何部署——并提取前端的 URL。

```
kubectl create namespace location-extractor-dev
helm install location-extractor-dev k8s/helm-chart -n location-extractor-dev
kubectl get pods -n location-extractor-dev
minikube service news-frontend -n location-extractor-dev
```

**清单 3-15** – Helm Chart 安装

片刻之后，应用程序便启动并运行起来了，可以通过 `News-Frontend` 访问新闻。

##### 拦截来自 Location-Extractor 组件的流量

下一步是拦截集群内被路由到 `Location-Extractor` 组件的流量，并将其重新路由到本地运行的进程——无论是在容器内运行还是作为普通系统进程运行。我们当然会坚持在本地容器内运行它，并应用我们在本章第一节中学到的知识。清单 3-16 演示了如何使用 `telepresence` CLI 工具来拦截流量，将其重新路由到本地机器上的特定端口，甚至提取可用于在本地机器上通过 Docker 启动 `Location-Extractor` 组件实例的环境变量。现在，流量从 Kubernetes 中的端口 8081 被路由到本地系统上的端口 5000。我们的开发人员接下来需要做的就是在他们的本地机器上启动一个进程，使其实际监听该端口。这个进程是否作为容器运行，对 `telepresence` 来说并不重要。然而，由于我们“从开发到 K8s”的开发人员重视我们在“从开发到 Docker”部分详述的容器优势，他们会在本地机器上通过 Docker 启动 `Location-Extractor` 组件。这里唯一的新颖之处在于，通过 `docker run` 命令中的 `--env-file` 标签，可以将环境变量传递给容器。

```
telepresence connect
telepresence list -n location-extractor-dev
cd components/location_extractor
telepresence intercept --port 5000:8081 --namespace location-extractor-dev --env-file location-extractor.env location-extractor
docker build -f Dockerfile.dev -t location-extractor:dev .
docker run --name location-extractor -p 5000:5000 -v $(pwd)/src:/app/src/ --env-file location-extractor.env location-extractor:dev
```

**清单 3-16** – 拦截发往 Location-Extractor 组件的流量

现在，我们可以看到我们的 `Location-Extractor` 组件在本地容器内运行，并具备由 Flask 提供的热重载功能。可以通过 `localhost:5000` 使用 HTTP GET 请求来查询它，但这只是一个小提示。显然，我们想要确认一旦来自 Kubernetes 集群的请求发出后，它是否真的能接收到流量！我们如何知道它是否确实接收到了来自 Kubernetes 的请求，以便集群中运行的其他组件可以对其进行测试呢？在 Kubernetes 中测试网络问题的一种便捷方法是启动一个辅助容器，例如 Nginx 或 Busybox，并用它来测试服务是否可达。清单 3-17 展示了如何启动 Nginx 并使用其 CLI 向 `Location-Extractor` 的 Kubernetes 服务发出请求。

```
kubectl create deployment nginx --image=nginx --namespace=location-extractor-dev
kubectl exec -it -n location-extractor-dev deploy/nginx -- curl location-extractor:8081/get_loc\?text=Frankfurt
```

**清单 3-17** – 测试混合连接

现在，检查运行 `Location-Extractor` 的本地 Docker 容器的日志，可以通过 CLI 或使用命令 `docker logs location-extractor` 进行查看。你应该会看到类似于清单 3-18 的输出。

```
Analyzing this text:Frankfurt
Found the following entities in this text:(Frankfurt,)
Those entities were recognized as locations:['Frankfurt']
found lat & long for this location: Frankfurt
```

**清单 3-18** – Location-Extractor 本地 Docker 的标准输出



虽然这样已经不错了，但进行一些真正的集成测试会更好。因此，我们使用了一个修改版的`Feed-Scraper`组件，并向它传入一些新的 RSS 源。但我们不会把它作为`Deployment`在 Kubernetes 中运行，而是会使用一个`Kubernetes Job`。由于作为`Job`运行时，进程在收集完所有可用的新闻条目后应该退出，因此代码需要稍作修改，但除此之外，它与我们原始的`Feed-Scraper`完全相同。为了看到实际效果，我们必须更改 RSS 源 URL，否则不会产生任何更新。我们的默认 RSS 源来自 BBC News。因此，现在我们改用可以在`http://rss.cnn.com/rss/edition_world.rss`找到的 CNN News Feed。这个 URL 也反映在`k8s/plain-manifests/feed-scraper-job.yaml`文件中，该文件与 Kubernetes Deployment 清单非常相似，允许你指定容器镜像、环境变量等，但它一旦被部署，只会作为`Job`运行一次。使用命令`kubectl create -n location-extractor-dev -f k8s/plain-manifests/feed-scraper-job.yaml`将其部署到你的集群中，以创建该`Job`。

在启动`Job`后几乎立即，就会从`Kubernetes Job`资源创建一个新的`Pod`，我们将再次通过`docker logs location-extractor`看到，本地运行的`Location-Extractor`实例正在接收并正确响应来自 Kubernetes 集群内运行的`News-Backend`组件的所有请求。这也可以通过运行`minikube service news-frontend -n location-extractor-dev`来检查我们的`News-Frontend`进行验证。除了 BBC 新闻，你现在应该还能看到地图上显示的来自 CNN 的新闻。

##### 清理

最后，通过停止拦截并删除 Kubernetes 命名空间来进行清理，如清单 3-19 所示。

```
telepresence leave location-extractor-location-extractor-dev
helm uninstall location-extractor-dev -n location-extractor-dev
kubectl delete namespace location-extractor-dev
Listing 3-19
Cleaning Up
```

## 在 Kubernetes 上开发 – 在 Kubernetes 上执行

在我们将代码的执行移至 Kubernetes，或者至少将本地运行的容器与 Kubernetes 集成之后，唯一剩下可以迁移到 Kubernetes 的就是 IDE 本身了。对于许多经验丰富的开发者来说，这可能会感觉像是一种威胁，因为它引发了关于性能、稳定性或限制的焦虑，尽管许多组织表明这样做有其优势。这些优势包括：

*   能够根据所需开发者工作台的数量快速放大或缩小项目规模
*   从开发者工作台的角度来看，几乎可以即时入职
*   只要有浏览器访问权限，就可以从任何地方使用开发者工作空间
*   开发的任何内容默认都在容器和 Kubernetes 中执行，因此默认情况下接近目标环境
*   更容易实施安全策略，因为源代码不会离开服务器
*   消除了资源限制^(⁶¹)

在线 IDE 领域相当活跃，其中两个突出的项目是`VS Code Codespaces`和`Eclipse Che`。虽然`VS Code`非常流行，但你无法在`Minikube`上独立托管它，而这对于同样是开源的`Eclipse Che`来说是可能的。

图 3-10 描绘了一个位于 Kubernetes Pod 中的开发者工作空间，它与提供浏览器 IDE 的`Eclipse Che`一起运行。该 Kubernetes Pod 托管了多个容器，这些容器就是开发容器。每个容器都专门用于你应用中的不同服务。在`Local News`应用中，这至少包括五个容器，它们分别安装了`JDK`、`Quarkus`、`Python`、`NPM`和`Angular`或`PostgreSQL`。接下来，我们将探讨如何使用`Eclipse Che`运行我们的代码。

图 3-10
基于浏览器的 IDE Eclipse Che 运行在 Kubernetes 上

`Eclipse Che`提供了一个类似于`Visual Studio Code`^(⁶²)的 IDE，它运行在浏览器中。它可以通过`Kubernetes Operator`或`Helm Chart`安装到 Kubernetes 上。`Kubernetes Operator`将在稍后解释，我们甚至会在第 6 章构建一个`Operator`来安装和管理我们的示例应用程序。简而言之，`Helm`仅涉及在 Kubernetes 上安装软件，而`Kubernetes Operator`则更进一步，提供了诸如自动升级之类的管理功能。

### 安装 Eclipse Che

由于`Eclipse Che`自带 CLI 工具，安装过程非常简单。要在`Minikube`上通过其`Kubernetes Operator`安装`Eclipse Che`，请遵循官方指南。^(⁶³) 以下示例使用了来自`https://github.com/che-incubator/chectl/releases/tag/7.41.0`的`chectl`版本`7.41.0`。在接下来的稳定版本中，关于安装方式和命令行工具的工作方式预计会有一些变化，因此如果你使用更高版本，请记住这一点。完成`chectl`和`Eclipse Che`在集群中的安装后，运行`kubectl get pods -n eclipse-che`来检查`Pod`是否正在被调度。

开箱即用的`Eclipse Che`使用自签名证书，不幸的是，它要求我们将根证书颁发机构导入浏览器才能使 UI 可访问。你可以按照指南进行操作。清单 3-20 展示了一种更快的检索证书的方法，该证书实际上被写入了 Kubernetes Secret，可以从那里读取。如果你没有安装`jq`（JSON 查询工具），请手动复制并解码。

```
kubectl get secret self-signed-certificate -n eclipse-che -o json | jq -r '.data."ca.crt"' | base64 --decode > checa.crt
Listing 3-20
从 Kubernetes Secret 中检索值并解码
```

注意

在`kubectl get`命令后附加`-o`标志可以提供所选资源的附加信息。它可以以表格化的 CLI 输出、YAML 或 JSON 格式呈现。

如果你的`Che`安装正在运行，你可以通过`kubectl get ingress -n eclipse-che`检索仪表板的 URL，并且它应该允许你使用`admin`作为用户名和密码登录。



#### 为本地新闻应用创建工作区

现在我们可以创建工作区了。清单 3-21 展示了如何在 CLI 上启动工作区，通过图形用户界面也可以完成同样的操作。

```
chectl auth:login
chectl workspace:create --devfile=snippets/chapter3/che-devfiles/localnews-devfile-all-dev.yaml
清单 3-21
在 Che 中创建开发工作区
```

根据您的互联网连接状况，启动工作区需要一些时间，因为需要拉取并启动多个容器镜像。因此，在此期间，我们先来检查启动开发者工作区的说明。这些说明同样存储在一个 devfile 中，其工作原理与我们之前在"本地开发——在 Kubernetes 上执行"章节中使用`odo`时遇到的 devfile 非常相似。

**注意：** 在编写本文时，Eclipse Che 尚未完全迁移至 devfile v2，而`odo`已完成迁移。尽管表示法几乎相同，但您会发现一些差异。

如清单 3-22 所示，它包含三个重要部分。第一部分名为*projects*，涉及初始检出的 Git 仓库。第二部分是关于应在 IDE 中安装哪些 Che 插件或 VS Code 扩展，以及需要哪些开发容器。清单 3-22 仅显示一个示例——Location-Extractor 组件的开发容器。如我们所见，此容器基于 Python 3.8 容器镜像。其他组件看起来非常相似，每个都指定了一个镜像，其中安装了所需框架并指定了端点。您可以在`snippets\chapter3\kubernetes-ide\devfiles\localnews-devfile-all-dev.yaml`找到完整的 devfile。

```
apiVersion: 1.0.0
metadata:
name: localnews
projects:
- name: localnews
source:
type: git
location: 'https://github.com/Apress/Kubernetes-Native-Development'
components:
##### location-extractor
- type: chePlugin
id: ms-python/python/latest
preferences:
python.globalModuleInstallation: true
- type: dockerimage
alias: location-extractor
image: 'quay.io/eclipse/che-python-3.8'
memoryLimit: 2048Mi
mountSources: true
endpoints:
- attributes:
discoverable: 'true'
public: 'true'
name: location-extractor
port: 5000
##### news-backend
[....]
##### postgis
[....]
##### feed-scraper
[....]
##### news-frontend
[....]
commands:
##### location-extractor
- name: Run location-extractor in devmode
actions:
- type: exec
component: location-extractor
command: |
pip install -r requirements.txt
python -m spacy download en_core_web_md
python src/server.py
workdir: '${CHE_PROJECTS_ROOT}/localnews/components/location_extractor'
##### news-backend
[....]
清单 3-22
Che Devfile 表示工作区的内容
```

如果启动成功，您的 IDE 现在就会在浏览器中运行，并且能够使用预定义脚本启动服务并在各自的容器中运行它们。请注意，组件部分中的`endpoints`键如何将 Kubernetes Service 定义为"可发现"，以及将 Ingress 定义为"公共"。

请注意，就像我们在"Dev-to-Docker"部分首次使用`docker-compose`启动完整的本地新闻应用时一样，**所有**组件都可以在开发模式下启动。

图 3-11 展示了浏览器中开发环境的样子。左侧是熟悉的文件浏览器，中间是编辑器和终端会话。右侧显示所有活动进程及其端口，如果端口是公网暴露的，还会显示对应的 URL。此外，还有一个选项卡用于运行预定义脚本来启动组件。这些脚本在 devfile 中定义，您可以在清单 3-22 底部看到其中一个用于启动 Location-Extractor 的脚本。在图 3-11 中，该脚本已用于以开发模式启动 Location-Extractor。还有准备用于以开发模式启动所有其他组件的脚本。

![](img/514847_1_En_3_Fig11_HTML.png)

图 3-11

用于所有本地新闻应用组件的基于浏览器的开发者工作区

如果您探索完 Che 工作区，请通过运行`chectl workspace:list`和`chectl workspace:stop <workspace-id>`或通过 UI 来停止它。

#### 为单一组件优化工作区

现在回想一下我们在"Dev-to-Docker"部分讨论的内容。开发团队的每个团队或成员通常只对开发一个或少数几个组件感兴趣。因此，他们不需要一个从源代码构建和运行所有组件的工作区，而是更倾向于集成他们不自行开发的组件的稳定版本。

这里以 News-Frontend 为例。News-Frontend 是我们基于 Angular 的 UI 组件，我们想要构建一个 Che 工作区，提供继续开发所需的所有工具。所有其他组件应从容器仓库拉取，并使用其经过测试的镜像运行。

正如我们从清单 3-22 中所见，devfile 支持多个组件。在清单 3-22 中，每个组件都以`dockerimage`类型启动。然而，即使 Kubernetes 清单也可以通过将组件类型切换为`type kubernetes`在 devfile 中引用。因此，我们可以重用已编写的 Kubernetes 清单。

但是，devfile 无法引用 Helm Chart，我们遇到了与`odo`相同的问题。一方面，我们在 devfile 中创建 Kubernetes 清单；另一方面，在 Helm Chart 中创建清单模板。这种重复是不可取的。因此，我们采用一种已在处理 News-Backend 和`odo`时熟悉的方法。我们使用 Helm Chart 部署除 News-Frontend 之外的所有组件。清单 3-23 显示了部署 Helm Chart 和新的 Eclipse Che 开发者工作区所需的命令。对 Helm Chart 的进一步修改稍后将进行说明。

现在，这个工作区仅包含 News-Frontend 的开发工具，因此更加轻量。这里，默认命名空间`admin-che`运行工作区，因此，让我们也将 Helm 发布放在该命名空间中，以保持所有组件在一起。

```
chectl auth:login
chectl workspace:create --devfile=snippets/chapter3/che-devfiles/localnews-devfile-frontend-only.yaml
helm install news-frontend-dev k8s/helm-chart -n admin-che --set newsfrontend.deployment="off" --set newsfrontend.service="off" --set newsfrontend.backendConnection="viaIngress" --set localnews.minikubeIp=$(minikube ip) --set newsfrontend.ports.servicePort=4200
清单 3-23
使用 Helm 部署除 News-Frontend 之外的所有组件
```

将 Git 仓库克隆到工作区后，可以通过预定义命令*Download dependencies & Start news-frontend in devmode*启动 News-Frontend 组件，现在即可在在线 IDE 中进行开发。为了将其连接到 News-Backend，需要将后者的 URL 提供给 News-Frontend 组件。这是测试新 IDE 的好机会。图 3-12 展示了此工作区的预期外观。

![](img/514847_1_En_3_Fig12_HTML.png)

图 3-12

用于 News-Frontend 组件的基于浏览器的开发者工作区



在 IDE 中，导航到位于`*components/news-frontend/assets/settings.json*`的文件。这是指定与 News-Backend 连接字符串的位置。之前，我们已经解释过，与 News-Backend 的连接是通过 NodePort 建立的。如果我们在云端的 Kubernetes 集群上运行，工作节点可能拥有公共 IP 地址。但这样会通过未加密的流量暴露 News-Frontend 和 News-Backend 组件。然而，NodePort 并非为 TLS 设计，而 Kubernetes Ingress 支持 TLS。由于 Local News 应用程序在后续阶段无论如何都需要 Kubernetes Ingress（我们将在第 6 章进一步讨论），Helm Chart 已准备好为这两个组件生成 Ingress。这也是清单 3-23 中冗长的`helm install`命令的原因，该命令指示 Helm 为 News-Frontend 和 News-Backend 使用 Ingress 而非 NodePort。

为此，请运行`“*kubectl get ingress -n admin-che*”`获取 News-Backend 的地址，并将`*components/news-frontend/src/assets/settings.json*`文件中的连接字符串替换为 News-Backend 的 Ingress URL。对于 Minikube，该文件应类似于清单 3-24 中的 JSON。您可以通过运行`“*minikube ip*”`获取 IP。

```
{
"apiUrl": "https://news-backend..nip.io"
}
清单 3-24
自定义的 News-Backend 连接字符串
```

如果尚未完成，请运行预定义脚本`Download dependencies & Start news-frontend in devmode`，该脚本可通过打开 IDE 右侧名为`Workspace`的框架找到（如图 3-12 所示）。启动后，您现在可以通过`https://news-frontend.<your-minikubeip>.nip.io`访问应用程序。或者，IDE 提供了一个指向 News-Frontend URL 的快捷方式，该 URL 由 Eclipse Che 为您生成。同时，请在浏览器中打开您在清单 3-24 中准备的 URL 一次，以接受自签名的 TLS 证书。否则，News-Frontend 将无法访问 News-Backend。如果地图上没有看到任何新闻项，则可能是 TLS 证书存在问题。请参阅以下说明了解更多信息。

现在，一切准备就绪，可以直接在 Kubernetes 上开发 News-Frontend，并与 Local News 应用程序的其他组件集成。请随意通过修改源代码进行探索和测试。更改应触发即时重新编译，您可以在终端中看到，并且也应该在浏览器中可见。

注意

根据您的浏览器设置，在 Minikube 中运行时，自签名证书和 HTTPS 可能存在问题。作为备选，News-Frontend 和 News-Backend 均可通过 HTTP 访问。运行`“*kubectl get ingress -n admin-che*”`获取两个 URL。将清单 3-23 中显示的`settings.json`配置为仅使用 HTTP，然后在浏览器中打开 News-Frontend。URL 应类似于`http://news-frontend.<your-minikubeip>.nip.io`。

##### 清理

最简单的清理方法是运行`“*minikube delete*”`。之后，使用第一章中指定的参数重新启动 Minikube。如果您希望保留本章的某些内容，则至少应关闭 Eclipse Che 工作区，并根据清单 3-25 卸载 Helm 版本。

```
chectl auth:login
chectl workspace:list
chectl workspace:stop 
helm uninstall news-frontend-dev -n admin-che
清单 3-25
清理操作
```

## 总结

本章主要探讨了软件开发的内循环，并开启了 Kubernetes 原生开发之旅。一个目标是展示容器和 Kubernetes 不会阻碍开发人员的内循环，反而能够带来真正的益处。另一个目标是，通过在构建和运行软件的方式上（使用容器、Kubernetes 资源和 Helm 等通用工具作为共同基础），拉近开发和运维之间的距离。我们沿着图 3-3 所示的路径前进，首先概述了完全独立于容器和 Kubernetes 开发软件，然后在后期部署到 Kubernetes 上是完全可行的。随后，我们展示了引入 Docker 和 docker-compose 等容器技术如何有益于开发和运维。最后，展示了三种将 Kubernetes 直接纳入内循环的方法，以进一步缩小开发与生产环境之间的差距，并保持高效的内循环。

然而，如最后一节中 Eclipse Che 所示，代码的开发和执行都在 Kubernetes 上进行，这并非最“Kubernetes 原生”的开发方法。关键在于在容器中运行代码，与 Kubernetes 上运行的其他组件集成，并利用也将在测试和生产中使用的 Kubernetes 资源（例如 Kubernetes Secrets、ConfigMaps、Services、Ingress 等）。因为这有助于消除后续的错误和问题，并促进开发、测试和运维人员之间的相互理解。

如引言所述，我们有意未在本章涵盖 Kubernetes 原生开发之旅的第四步“All-in on K8s”，因为它涉及 Kubernetes 的更高级主题。而这正是下一章旅程的延续，下一章将示范如何将 Kubernetes 作为一个平台来利用。

脚注 1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17



# 4. 编写 Kubernetes 原生应用

在上一章中，我们学习了在 Kubernetes 之上以及与之相关的开发流程，并讨论了不同方法的优缺点。我们从开发人员忽略应用是为 Kubernetes 开发的这一事实开始，逐步走向他们完全了解最终部署环境和目标平台 Kubernetes 的方法。现在，让我们进入通往 Kubernetes 原生开发之旅的第四个也是最后一个阶段“全面拥抱 K8s”，这一阶段在第 3 章中曾介绍过。在前三个阶段中，开发人员在对 Kubernetes 忽视或完全了解这两个极端之间切换，同样的道理也适用于应用本身。一方面，我们可以编写完全不知道自身运行在 Kubernetes 上的应用；另一方面，我们也可以编写能够通过 Kubernetes API 访问它，以获取环境信息、对环境变化做出反应，甚至操作 Kubernetes 资源的应用。这两种模式在完全独立于 Kubernetes 和充分利用 Kubernetes 服务之间需要权衡。

在本章中，我们将研究完全感知 Kubernetes 的应用。我们将学习应用为何以及如何与 Kubernetes 交互，以及各自的好处。然后，我们将演示如何编写自己的自定义资源定义（CRD），通过应用特定的资源类型来扩展 Kubernetes。这些 CRD 可用于高级配置，也可以作为应用 Kubernetes 资源之上的抽象层。

## Kubernetes Downward API – 我是谁？如果是，又有几个实例？

为了将应用部署到 Kubernetes，我们首先需要基于第 1 章中学到的资源类型（例如 Kubernetes Deployment 和 Kubernetes Service）创建不同的清单文件。最终，在成功部署后，应用的每个组件都会作为 `Pod` 的一部分在容器中运行。此时，我们的应用被实例化，并进入开发生命周期的运行时阶段。在运行时，应用可能对构建时不存在各种信息感兴趣。例如，如果我们使用 Java，可能会对 JVM 环境的信息感兴趣。我们可以向 `Runtime` 对象询问诸如有多少处理器可用，或者 JVM 有多少内存（或空闲内存）等问题。但如果我们知道的不仅仅是语言运行时的信息，而是知道自己运行在 Kubernetes 中呢？在这种情况下，我们的应用可以提出如下问题：

- 我当前运行的 **Pod** 的**名称**或 **IP** 是什么？——知道其名称（例如 `feedscraper_de-1234`）后，应用可以推断某些方面，例如它在特定环境中扮演的角色（例如通过在名称中添加角色后缀），或者确定应用的具体实例。如果应用需要在中央数据存储中存储一些实例特定数据（例如每个 Pod 分析的源（feed）数量），这会变得很方便。我们可以将 Pod 名称作为度量的键。

- 我运行的 **Pod** 所在的**命名空间**是什么？——可能我们已经多次在不同的 `Namespace` 中实例化了应用，但所有实例之间可能仍然存在共享信息。为了区分不同的租户，应用必须知道 `Namespace`。

- 我运行的 **Pod** 的 **uid** 是什么？——当我们停止并重新创建 `Pod`（例如在部署应用新版本时），我们的 Pod 会获得一个新的 `uid`（唯一标识符），例如 `aae3d267-c60c-4998-bd8c-0185478134d9`。应用会意识到这一事实并做出相应动作。`uid` 是集群范围内唯一的标识，而名称仅在与其 `Namespace` 组合时才是唯一的。

- 添加到我运行的 **Pod** 中的**标签**或**注解**是什么？——读取标签和注解信息有很多用例。例如，你可以在 Pod 中设置一个标签，如 `environment = dev`，在这种情况下，应用会提供额外的网页或其他手段供开发人员调试应用。

- 我运行的 Pod 所在的**节点**的**名称**或 **IP** 是什么？——应用可以记住它在哪里运行过，并当它被调度到与之前相同的节点上时，利用这一点来检索已经存储到节点本地卷的数据。

- 我的**内存**或 **CPU 请求**或**限制**是多少？——检索这些信息使我们能够动态地配置语言运行时的内存或线程数量。例如，我们可以将 JVM 的内存分配池设置为 Pod 中指定的内存限制。



### 我们的应用如何访问这些信息？

有两种方式可以访问前面描述的信息：使用环境变量或卷文件。两种方式都需要在 Pod 清单的 YAML 文件中进行配置，或分别在 Deployment 清单中配置。在环境变量方式中，我们只需将这些信息映射到一个环境变量中，然后应用就可以读取该变量。在卷文件方式中，我们将信息存储在一个文件中，应用随后可以读取该文件。现在，让我们来看一个来自 Local News 应用的示例，更具体地说，是我们基于 Quarkus 的 News-Backend。Pod 中的一个标签定义了 Pod 是运行在开发环境还是生产环境。如果 Pod 被标记为 `dev=true`，应用应以开发模式运行并启用实时编码。这允许我们进行本地 IDE 远程调试等操作。

**注意**  
要在容器环境内（也称为远程开发模式）以开发模式运行，Quarkus 需要一个称为 mutable-jar 的文件。这个 jar 文件包含额外的部署时组件。要构建 mutable-jar，你需要在 `maven package` 命令中设置 `quarkus.package.type=mutable-jar`。就我们的 Local News 示例而言，我们提供了一个预构建的镜像，标签为 `latest-dev`。

让我们通过执行代码清单 4-1 中的命令来部署 News-Backend 组件及其数据库。你可以从文件 `snippets/chapter4/commands-chap4.md` 中复制本章的所有命令。

```
kubectl create namespace news-backend-prod-dev
kubectl -n news-backend-prod-dev apply -f snippets/chapter4/downward
代码清单 4-1
带 prod/dev 切换功能的 News-Backend Kubernetes 部署
```

现在，来看看我们在代码清单 4-2 的 Deployment 清单中添加了什么内容。

```
apiVersion: apps/v1
kind: Deployment
name: news-backend
spec:
...
template:
metadata:
labels:
app: news-backend
dev: "true"
spec:
containers:
image: quay.io/k8snativedev/news-backend:latest-dev
- env:
- name: QUARKUS_LAUNCH_DEVMODE
valueFrom:
fieldRef:
fieldPath: metadata.labels['dev']
...
代码清单 4-2
带 prod/dev 切换功能的 News-Backend 部署文件
```

这里有一个键为 `dev`、值为 `true` 或 `false` 的标签，用于标记 Pod 是开发 Pod 还是生产 Pod。我们将这个标签的值映射到一个环境变量 `QUARKUS_LAUNCH_DEVMODE`，当设置为 `true` 时，会启用开发模式。让我们执行命令 `kubectl -n news-backend-prod-dev logs deployments/news-backend`，查看代码清单 4-3 中的 Pod 日志。

```
2021-09-21 09:24:14,780 INFO  [io.quarkus] (Quarkus Main Thread) 开发模式已激活。实时编码已激活。
代码清单 4-3
显示开发配置文件的 News-Backend Pod 日志
```

我们可以看到 Quarkus 已以开发模式启动。如果你现在将文件 `snippets/chapter4/downward/news-backend-deployment.yaml` 中的 Kubernetes 标签 `dev` 改为 `false`，并使用 `kubectl -n news-backend-prod-dev apply -f snippets/chapter4/downward/news-backend-deployment.yaml` 将更改应用到 Deployment，那么应用将以生产配置文件启动。

另一个使用 Downward API 的示例可以在 News-Frontend 的 Deployment 中找到。我们在第 3 章中已经使用了它，只是当时没有意识到。否则，如果没有手动配置，News-Frontend 与 News-Backend 之间的连接将无法建立。这是因为 News-Backend 提供了一个 REST 接口，而 News-Frontend 会调用该接口。然而，由于这是一个在最终用户浏览器中执行的客户端 JavaScript 应用，News-Frontend 需要知道 News-Backend 的公共 IP 或域名。不幸的是，Minikube 的 IP 每次重启后都会变化，因此我们无法分配一个静态值。通过 Downward API 可以解决访问这个公共 IP 并将其提供给 News-Frontend 的问题。那么，这究竟是如何工作的呢？查看我们仓库中位于 `k8s/plain-manifests/news-frontend-deployment.yaml` 的 News-Frontend 部署清单，如代码清单 4-4 所示，就能揭示其中的奥秘。

```
spec:
containers:
- image: quay.io/k8snativedev/news-frontend
name: news-frontend
ports:
- containerPort: 80
env:
- name: NODE_PORT
value: "30000"
- name: NODE_IP
valueFrom:
fieldRef:
fieldPath: status.hostIP
代码清单 4-4
使用 Downward API 的 News-Frontend 部署
```

News-Frontend Pod 提供了两个环境变量，用于配置 News-Backend 端点的 IP 和端口。这些值可以指向第 1 章中描述的 Ingress。然而，在这个示例中，我们使用了 NodePort 方式，它在所有节点上打开一个特定端口，以便将 Kubernetes 服务暴露给外部。在 Minikube 的情况下，这只是一个单一节点，但这种方法也适用于多节点集群。我们唯一需要做的就是定义一个类型为 NodePort 的 Kubernetes 服务，如同我们仓库中 `k8s/plain-manifests/news-backend-service.yaml` 中的 YAML 清单（代码清单 4-5）所示。

```
apiVersion: v1
kind: Service
metadata:
labels:
app: news-backend
name: news-backend
spec:
type: NodePort
ports:
- port: 8080
targetPort: 8080
nodePort: 30000
selector:
app: news-backend
代码清单 4-5
使用 NodePort 类型的 News-Frontend 服务清单

现在我们来总结一下我们学到的关于 Downward API 的内容。一方面，它提供了有关应用运行的 Kubernetes 环境的有限信息。另一方面，它在应用和 Kubernetes 之间引入了最小的依赖关系。接口只是一个简单的环境变量或映射为卷的文件。然而，应用也必须读取并处理 Pod 中定义的环境变量或文件才能使用它。根据环境变量用途的通用性或特定性，这可能导致依赖关系变弱或变强。在我们的示例中，我们使用了 Quarkus 框架提供的现有环境变量，并将布尔值注入其中。相反，我们可以定义一个名为 `NAMESPACE` 的新变量来传递当前的命名空间，例如带有 `prod` 或 `dev` 后缀。在这个示例中，应用将完全意识到 Kubernetes 命名空间这类事物的存在，耦合度也随之增加。

仅仅读取一个 Pod 环境的信息仍然是非常基础的。如果我们想读取信息，甚至创建、修改或删除其他资源呢？这引出了我们的下一个主题。

### 清理操作

为了使后续练习能够顺利进行，请通过执行 `kubectl delete namespace news-backend-prod-dev` 命令删除命名空间来进行清理操作。



### 与 Kubernetes API 交互

我们可能需要在应用程序内部读取、创建、修改或删除 Kubernetes 资源，原因有很多。让我们简要讨论其中一些：

- **Kubernetes API 让我们能够完全访问 Kubernetes 管理的所有资源**，而不仅仅是 Downward API 提供的有限只读子集——在许多情况下，我们只需要更多关于其他资源的信息，而这些信息无法通过 Downward API 获取。例如，不从卷映射或环境变量的方式读取配置，而是从 `ConfigMap` 或 `Secret` 中读取配置值。这样做的缺点是对 Kubernetes 的依赖；然而，好处是我们可以通过监视 `ConfigMap` 或 `Secret` 资源来响应配置变更。
- **控制自身基础设施**——当应用程序能够收集其底层基础设施及其运行环境的信息时，为什么不也控制这些基础设施呢？例子包括扩展或可用性问题等，在这些情况下我们需要动态地变更基础设施：按需生成新的 Pod，或在卸载应用程序时清理某些资源，这些都是常见的例子。
- **自动化更新**——应用程序的更新可能会变得相当复杂，显然应用程序本身应该能够控制这一点。例如，当一个应用程序发现数据库中仍存在旧 schema 时，它可以创建数据库迁移任务。

为了从应用程序中管理 Kubernetes 资源，我们必须与 Kubernetes API 服务器通信。在第 1 章中，我们已经通过 `kubectl` 创建了几个资源，而 `kubectl` 也与 API 服务器通信。在那种情况下，我们作为人类使用了 `kubectl` 这个命令行工具。在本节中，我们将描述应用程序如何与 Kubernetes API 通信。为了更深入地理解 Kubernetes API 的概念，让我们快速回顾一下。

### 基于 RESTful 的 Kubernetes API

在第 1 章中，我们介绍了 `Kube-apiserver`，它暴露了 Kubernetes API。Kubernetes API 是一个基于资源（也称为 RESTful）的 API，也就是说，我们可以使用标准的 HTTP 动词来检索（`GET`）、创建（`POST`）、更新（`PUT`、`PATCH`）或删除（`DELETE`）资源。要与某种类型的资源交互，我们首先需要知道其 URL，该 URL 按以下方式系统性地构建：

- `<protocol://hostname:port>/apis/GROUP/VERSION/RESOURCETYPE` – 返回该资源类型的所有实例列表
- `<protocol://hostname:port>/apis/GROUP/VERSION/namespaces/NAMESPACE/RESOURCETYPE` – 返回给定命名空间中该资源类型的所有实例列表
- `<protocol://hostname:port>/apis/GROUP/VERSION/namespaces/NAMESPACE/RESOURCETYPE/NAME` – 返回给定命名空间中具有给定名称的资源

**注意**  
如果资源是集群范围的而非命名空间范围的，只需从 URL 中移除 `namespaces/NAMESPACE` 部分即可。

要访问 Minikube 中的 `Kube-apiserver`，我们采用第 1 章中介绍的方法，运行“`kubectl proxy --port 8080`”，这将使 Kubernetes API 在 `localhost:8080` 上可用。

在开始之前，请确保 Local News 应用程序正在 Kubernetes 命名空间 `localnews` 中运行。列表 4-6 展示了我们如何使用第 3 章中介绍的 Helm Chart 进行部署。

```
kubectl create namespace localnews
helm -n localnews install localnews k8s/helm-chart
列表 4-6
部署 Local News 应用程序
```

现在，我们可以直接通过 `Kube-apiserver` 检索所有 Deployment。为此，我们首先需要知道组和版本，这可以从我们的 YAML 资源文件的 `apiVersion` 属性中推导出来。Deployment 资源类型的组是 `apps`，版本是 `v1`。根据前面描述的规则，我们将得到 `http://localhost:8080/apis/apps/v1`，它会返回在同一组和版本下管理的所有资源列表。接着，我们加上命名空间部分和资源类型，将获得以下 URL：`http://localhost:8080/apis/apps/v1/namespaces/localnews/deployments`。

将其输入浏览器，响应将是一个 `DeploymentList`，显示该命名空间中的所有 Deployment。如果我们想查看特定的 Deployment，比如 `news-backend` 的 Deployment，只需附加其名称：`http://localhost:8080/apis/apps/v1/namespaces/localnews/deployments/news-backend`。

然后，我们将获得以 JSON 字符串表示的资源。如果我们想创建 Deployment 而不是检索它，只需向前一个 URL 发送 `POST` 请求（不带资源名称 `news-backend`，因为该名称将从 POST 请求体中的资源 YAML 或其 JSON 表示的 name 属性中推导出来）。但等等，我们刚才所做的仍然是人为操作，而非应用程序自身的行为。在终端中使用 `Ctrl+C` 停止将 Kubernetes API 代理到本地主机，然后让我们看看应用程序如何理想地使用 Kubernetes API。



### 使用客户端库访问 API

虽然我们可以像之前所述直接安装并使用 REST 客户端库与 Kubernetes API 交互，但使用 Kubernetes 客户端库要简单得多。针对不同的语言和平台，有着丰富的库生态系统：Java、Python、Go、JavaScript 等。但在实际场景中这会是怎样的呢？假设我们的本地新闻应用需要一个新功能，来抓取其他 RSS 源，例如来自半岛电视台、CNN、《纽约时报》等媒体的。我们希望能够利用现有的前端应用创建新的 Feed 抓取进程，比如通过添加一个表单来提交需要分析的 Feed URL。

最直接的方法是将我们基于 JavaScript 的新闻前端直接连接到 API 服务器。然而，这并不是一个好主意，因为新闻前端是一个客户端应用，运行在最终用户的机器上。要实现这一点，我们需要将 `Kube-apiserver` 暴露给最终用户，而他们不一定需要知道我们的应用运行在 Kubernetes 上，更不用说这样做带来的安全风险了。

更好的方法是将该功能添加到新闻后端，并通过其后端 REST 接口暴露给前端。图 4-1 描绘了这种场景。

![](img/514847_1_En_4_Fig1_HTML.png)

图 4-1

前端调用后端 REST 接口，后端 REST 接口进而通过 API 服务器创建一个 Deployment

新闻后端组件是用 Java 编写的，我们决定使用 Quarkus 框架来实现其功能（如第 2 章所述）。尽管有许多不同的基于 Java 的 Kubernetes 客户端库，我们决定使用名为 Fabric8 Kubernetes Client^(⁶⁵) 的库，因为它可以通过 Quarkus 扩展^(⁶⁶)轻松集成，并且如我们接下来会看到的，它提供了优雅的编程模型。

要通过 Quarkus 扩展安装 Kubernetes 客户端，我们只需检出本书的 Git 仓库^(⁶⁷)，导航到 `*components/news-backend*` 文件夹，然后运行 `*./mvnw quarkus:add-extension -Dextensions=kubernetes-client*`，这会将特定的依赖项添加到我们的 Maven `*pom.xml*` 文件中。为了为前端创建 REST API，我们只需编写一个新的 `*ScraperController*` 类，如清单 4-7 所示。

```
package com.apress.kubdev.news.scraper;
@Path("/scraper")
public class ScraperController {
@Inject
private KubernetesClient kubernetesClient;
@POST @Path("/")
public Deployment scrape(@RequestBody List urls) {
return createDeployment(urls);
}
private Deployment createDeployment(List urls) {
String namespace = kubernetesClient.getNamespace();
Deployment deployment = loadDeploymentManifest();
String deploymentName = generateDeploymentName(namespace);
deployment.getMetadata().setName(deploymentName);
deployment.getMetadata().setNamespace(namespace);
setFeedsUrlEnvVar(urls, deployment);
return kubernetesClient.apps()
.deployments().inNamespace(namespace)
.createOrReplace(deployment);
}
private void setFeedsUrlEnvVar(List urls, Deployment
deployment) {
deployment.getSpec().getTemplate()
.getSpec()
.getContainers().stream()
.filter(c -> "feed-scraper".equals(c.getName()))
.findFirst()
.ifPresent(c -> c.getEnv()
.add(new EnvVarBuilder()
.withName("SCRAPER_FEEDS_URL")
.withValue(urls.stream()
.collect(Collectors.joining(",")))
.build()));
}
...
}
清单 4-7
新闻后端 ScraperController Java 类摘录
```

这个新的控制器可以通过 URI 路径 `/scraper` 使用 POST 请求进行调用，请求体是一个 JSON 数组。一旦被调用，它会在与后端相同的命名空间中创建一个新的 Kubernetes Deployment 资源。为了做到这一点，我们首先加载一个现有的 YAML 清单，然后用它来创建 Kubernetes Deployment。为简洁起见，我们省略了这个方法的细节，但你可以在我们的 Git 仓库的 `*components/news-backend/src/main/java*` 文件夹中找到它的详细信息。它使用了通过 CDI^(⁶⁸)（Jakarta Context and Dependency Injection）注入到控制器类中的 Kubernetes 客户端。然后，Deployment 对象会被修改，例如，更改名称和命名空间，并将通过请求体传入的 RSS Feed URL 作为环境变量 `*SCRAPER_FEEDS_URL*` 添加到 Feed-Scraper 的新 Deployment 中。最后，我们使用这个 Deployment 对象通过客户端创建资源。为此，如图 4-1 所示，客户端会向 API 服务器发送一个 POST 请求，请求体中包含 Deployment 对象的 JSON 表示形式。当在 `*kubernetesClient*` 对象上调用 `*createOrReplace*` 方法并以 Deployment 对象作为参数时，就会发送这个 POST 请求。

你可以直接在 IDE 中轻松测试上述的 API 服务器访问。你只需要确保能够通过 `*kubectl*` 访问 API 服务器。Fabric8 Kubernetes 客户端会重用你现有的配置。这让你可以轻松地针对 API 进行开发和测试。也请比较一下第 3 章中描述的开发模型。让我们通过在项目根文件夹 `*components/news-backend*` 中运行 `*mvnw compile quarkus:dev*` 来快速测试这个场景（确保之前指向 8080 端口的代理进程已停止）。然后发送以下 curl 命令 `*curl -X POST -H 'Content-Type: application/json' -d '["*[*http://rss.cnn.com/rss/edition_world.rss*](http://rss.cnn.com/rss/edition_world.rss)*"]' localhost:8080/scraper*`。这会创建一个新的 Feed-Scraper Deployment，你可以通过运行 `*kubectl get deployments*` 来检查。由于我们是从 IDE 中直接启动的 News-Backend，因此它运行在我们的 Kubernetes 集群之外，所以这个 Deployment 会在 `*default*` 命名空间中。


  
#### 针对 API 进行身份验证与授权  

现在让我们在 Kubernetes 环境中尝试一下。我们可以通过 `minikube -n localnews service news-backend` 直接访问 `News-Backend`。按照清单 4-8 的定义，发送一个 `POST` 请求。  

```
curl -X POST -H "Content-Type: application/json" -d '["http://rss.cnn.com/rss/edition_world.rss", "https://www.nytimes.com/svc/collections/v1/publish/https://www.nytimes.com/section/world/rss.xml"]' $(echo | minikube -n localnews service news-backend --url)/scraper
```  

如我们所见，请求似乎出现了错误。让我们通过运行 `kubectl -n localnews logs deployments/news-backend` 来查看日志。结果可在清单 4-9 中找到。  

```
Failure executing: GET at: https://10.96.0.1/apis/apps/v1/namespaces/ch4/deployments. Message: Forbidden!Configured service account doesn't have access. Service account may have been revoked. deployments.apps is forbidden: User "system:serviceaccount:localnews:default" cannot list resource "deployments" in API group "apps" in the namespace "localnews".
```  

也就是说，Kubernetes 客户端已经使用内部服务 IP 连接到了 API 服务器，但访问被拒绝。`News-Backend` 使用的是默认的 `ServiceAccount`，该账户随命名空间自动创建，并被该命名空间内的所有 Pod 使用。因此，我们需要创建一个新的 `ServiceAccount`、一个授予列出和创建 Deployment 权限的 `Role`，以及一个将新 `Role` 绑定到 `ServiceAccount` 的 `RoleBinding`。图 4-2 展示了这些资源之间的关系。  

![](img/514847_1_En_4_Fig2_HTML.png)  

授权 `News-Backend` 创建 Deployment  

让我们部署额外的资源，通过运行 `kubectl -n localnews apply -f snippets/chapter4/api` 来授予 `News-Backend` 组件对 Kubernetes API 的访问权限。该命令会创建 Kubernetes 的 `Role`、`RoleBinding` 和 `ServiceAccount`，最后更新 `News-Backend` 的 Deployment 以引用新的 `ServiceAccount`。请注意清单 4-10 中 Deployment 清单里 `ServiceAccount` 的额外键。  

```
template:
metadata:
labels:
app: news-backend
spec:
serviceAccountName: news-backend-sa
```  

当我们向 `News-Backend` 发送与清单 4-8 相同的 `POST` 请求时，现在会得到一个 `200 OK` 状态，并且在响应正文中会看到新创建 Deployment 的 JSON 表示。这个新部署的 `Feed-Scraper` 现在应该以 `scraper-1` 的名称处于活跃状态，可以通过运行 `kubectl -n localnews get deployments` 来检查。此外，来自两个额外 feed URL 的新闻条目应该很快被处理，相应的新闻将出现在前端地图上。通过运行 `minikube service news-frontend -n localnews` 进行检查。  

我们在此概述的方法——应用程序直接访问 Kubernetes API——与 Downward API 相比，确实引入了应用程序与 Kubernetes 之间更多的依赖关系。不过，如果你仔细设计应用程序的架构，可以避免不必要的依赖。以我们的 Local News 示例为例，唯一对 Kubernetes 的依赖是包含了 Fabric8 Kubernetes 客户端库。如果我们的应用程序运行在非 Kubernetes 环境中，最坏的情况是有人调用我们新的 scraper 控制器，由于不存在 Kubernetes API，这将导致内部服务器错误。然而，所有其他控制器仍能正常工作。这并非理所当然；根据应用程序的不同，可能存在更强的依赖关系，例如，如果应用程序在启动期间访问 Kubernetes API，它将启动失败并完全不可用。  

仍需要考虑的是扩展前端以访问我们新的后端 REST API。图 4-3 展示了其外观的截图。我们省略了实现的细节；如果你感兴趣，可以直接查看 `News-Frontend` 的源代码。总之，实现此功能需要一些努力（用户界面代码 + REST 接口 + Kubernetes 客户端），尽管它可能不会暴露给最终用户。抓取哪些 feed 由应用程序的管理员配置。那么，难道我们不能基于 Kubernetes 原生能力找到一个更优雅的解决方案吗？当然可以，我们还能做得更多！让我们定义自己的资源类型，看看它如何帮助我们！  

![](img/514847_1_En_4_Fig3_HTML.png)  

从 `News-Frontend` 管理 feed 抓取的用户界面  

#### 清理  

由于在接下来的练习中，我们将不会部署整个应用程序，并且会将部署的资源限制到绝对最少以便于跟随，请按照清单 4-11 清理 Helm 发布和命名空间。  

```
helm -n localnews uninstall localnews
kubectl delete namespace localnews
```  



## 定义我们自己的 Kubernetes 资源类型

假设我们是管理员，完全不想要花哨的 Web 用户界面，而是更倾向于使用命令行界面。在不借助新闻前端的扩展或向后端发送自定义 POST 请求的情况下，我们如何才能将来自其他 RSS 源的新闻添加到列表中呢？

为了更好地理解上下文，让我们更详细地研究本地新闻应用的 Feed 抓取功能。负责抓取 Feed 的组件实际上是 `Feed-Scraper`。在第 3 章中，我们已经了解了 `Feed-Scraper` 组件的工作原理，以及它是如何构建和部署的。简而言之，我们只需启动一个 `Pod`，它会从指定的 Feed URL 获取 RSS 源，并将其推送到 `News-Backend` 中。该 URL 可以通过环境变量进行配置。虽然这种方法在此处可行，但并非理想方案。问题在于，处理涉及的 Kubernetes 资源既底层又繁琐。以下场景说明了原因：当我们作为此应用的管理员，已经用单个或多个 URL 启动了 `Pod` 后，如果发现了一个新的 Feed URL，并希望额外分析来自该 RSS 源的新闻，会发生什么？这看起来很简单：我们只需像代码清单 4-12 那样修改 `Deployment` 中的环境变量值，然后使用 `kubectl -n localnews apply -f snippets/chapter4/scraper/feed-scraper-deployment.yaml` 命令应用我们的更改即可。

```
...
- env:
- name: SCRAPER_FEEDS_URL
value: http://rss.cnn.com/rss/edition_world.rss
...
代码清单 4-12
包含新 RSS Feed URL 的 Feed-Scraper 的 Deployment YAML
```

由于我们的 `Deployment` 配置发生了变更，系统会触发一次新的滚动更新，并且 `Pod` 会被重新部署。这带来的一个副作用是，之前的抓取过程会被中断并停止。这可能正是我们所期望的，但或许我们只希望启动一个使用新 URL 配置的 `Feed-Scraper` 附加实例，而保持原来的实例不变。为了表达这种需求，我们需要定义第二个 `Deployment`。除了 Feed URL 的值不同之外，第二个 `Deployment` 与第一个有超过 90% 的相似度，如图 4-4 所示。那么，像代码清单 4-13 那样定义一个简单的资源，难道不是更具表现力且更简洁吗？

![](img/514847_1_En_4_Fig4_HTML.png)
图 4-4
通过自定义资源提升表现力和简洁性

```
apiVersion: kubdev.apress.com/v1
kind: FeedAnalysis
metadata:
name: my-feed
spec:
urls:
- http://rss.cnn.com/rss/edition_world.rss
代码清单 4-13
用于 FeedAnalysis 的自定义 Kubernetes 资源
```

请注意，代码清单 4-13 中的 `apiVersion` 键已更改为一个 Kubernetes 默认不提供、但由我们创建的端点。对于 `kind` 键也是如此。我们稍后会解释如何创建它，但这里先阐述一下效果：例如，你现在可以运行 `kubectl -n localnews get feedanalyses` 命令，或者像我们在解释 `Kube-apiserver` 工作原理时那样访问此 API 端点。这样做的好处是，作为管理员，我们无需深入了解 `Feed-Scraper` 及其 Kubernetes 资源。我们只需定义 `FeedAnalysis` 资源，例如，向现有的 `FeedAnalysis` 资源添加一个新的 URL，或者创建另一个 `FeedAnalysis` 资源来表示我们是否要启动一项新的分析。这种新的资源允许我们隐藏实现细节，例如，是使用 `Deployment` 还是 Kubernetes `Job` 资源来部署该应用。另一个好处是，我们可以为 `FeedAnalysis` 资源定义一套模式（schema），当我们创建该资源时，Kubernetes 会对其进行校验。例如，可以校验自定义资源的特定部分中是否存在不允许的键，或者数据类型是否正确。这在带有环境变量的 `Deployment` 中是无法实现的，例如，如果我们在环境变量的键中输错了字，那么该 URL 将不会被设置。我们只有等到这个 `Feed-Scraper` 实例被部署之后才能意识到这个问题。现在，让我们来看看如何定义我们自己的自定义资源定义（Custom Resource Definition）。



### 自定义资源定义（CRD）——自定义资源的模式

要创建自己的资源，首先需要定义自定义资源定义（CRD）。它为自定义资源定义了一种类型。CRD 与自定义资源之间的关系，类似于面向对象编程语言中类与对象的关系。CRD 定义了资源类型的元数据，如名称和版本。当 CRD 随应用需求变化时，版本管理会非常方便。它允许你对不同版本进行管理，从而同时使用多个版本。例如，一个自定义资源可以引用 CRD 的 `v1` 版本，另一个则可以引用新的 `v2` 版本。

**注意**

Kubernetes API 版本控制⁶⁹ 有一些约定，在开发自己的 CRD 时应当考虑。系统区分了四个稳定性和支持级别：开发、alpha、beta 和稳定。这些级别在可升级性、完整性、可靠性和支持程度上各有不同。与其他级别不同，开发级别不遵循特定约定；然而，`v1` 和 `v2` 是稳定版本的示例，而 `v1alpha1` 和 `v1alpha2` 是 alpha 级别的版本示例，它们是稳定版本 `v1` 的前身。beta 级别也是如此：`v1beta1` 和 `v1beta2` 可能是 `v1` 和 `v2` 稳定版本的前身。

CRD 本身也只是另一种资源类型，可以用 YAML 描述。使用 `kubectl -n localnews create -f snippets/chapter4/crd/feedanalysis-crd.yaml` 命令创建清单 4-14 中的 CRD。

```
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: feedanalyses.kubdev.apress.com
spec:
  group: kubdev.apress.com
  versions:
    - name: v1
      served: true
      storage: true
      schema: [...]
  scope: Namespaced
  names:
    plural: feedanalyses
    singular: feedanalysis
    kind: FeedAnalysis
    shortNames:
      - fa
```

让我们来看看这个资源的细节。名称是用于标识自定义资源（CR）的完全限定名，由 `group` 和 `plural` 名称拼接而成。`group` 和 `version` 将共同构成自定义资源新的 `kind` 属性的值。`plural`、`singular` 和 `shortNames` 可在使用 `kubectl` 时用于引用资源。例如，如前所述，可以使用 `kubectl get feedanalyses`，而根据对 CRD 的精确了解，我们现在知道甚至可以只用 `kubectl get fa`。那么自定义资源的其他部分和内容呢？它们的模式可以通过 `schema` 属性定义，我们将在清单 4-15 中详细说明。

```
schema:
  openAPIV3Schema:
    type: object
    properties:
      spec:
        type: object
        properties:
          urls:
            type: array
            items:
              type: string
```

该模式由 OpenAPI 版本 3 规范⁷⁰ 定义，这是一个定义 HTTP API 的知名标准。在此例中，我们定义资源必须包含一个 `spec` 属性，该属性下有一个类型为数组的 `urls` 属性。该数组的项必须为字符串类型，用于表示订阅源 URL。应用此资源后，我们现在可以创建 `FeedAnalysis` 资源。但我们还能做更多。我们可以像对待任何其他 Kubernetes 资源一样，通过 `kubectl` 与 `FeedAnalyses` 资源进行交互。让我们再次通过运行 `kubectl create ns localnews` 创建一个命名空间，并通过 `kubectl -n localnews create -f snippets/chapter4/crd/my-feed-analysis.yaml` 命令创建一个 CRD 实例（具体为清单 4-13 中的 CR）来演示，然后使用 `kubectl get feedanalyses -n localnews` 列出它。

### Kubectl 与用户界面对比

通过命令行界面 `kubectl`，我们可以轻松管理 `FeedAnalyses`。与其他资源一样，我们可以创建、应用、获取、列出、修改和删除 `FeedAnalyses`。我们无需编写任何前端代码或额外的 REST 后端，因此也无需进行相应的维护。但好处远不止这些！

这种方法的优势在于，我们可以声明式地在 YAML 文件中指定要分析的订阅源，而不是依赖用户界面。为什么这样更好？因为它可以以一致的方式重复执行。如果我们在用户界面中点击并添加或删除新闻订阅源，则无法复现；至少不容易做到，并且涉及分析日志等手动步骤。而使用 YAML 清单，我们可以将所有信息以文本格式捕获，非常适合与代码一起存储在版本控制系统中。我们将在第 5 章和第 6 章中看到如何通过 GitOps 实现 Git 仓库中的清单与 Kubernetes 之间的自动同步。

**注意**

当我们创建 `FeedAnalysis` CRD 后，Kubernetes 会为此新资源类型添加一个端点。使用 `kubectl proxy --port 8080` 启动代理。你将在 `http://localhost:8080/apis/kubdev.apress.com/v1/` 找到新的端点。此外，你可以通过 `http://localhost:8080/apis/kubdev.apress.com/v1/namespaces/localnews/feedanalyses` 查询刚刚创建的 `FeedAnalysis` 资源。

CRD 是扩展 Kubernetes 并自动化某些操作的绝佳方式。但等等，我们是不是遗漏了什么？是的，没错：CRD 背后的逻辑在哪里？我们如何定义当新的 `FeedAnalysis` 被创建时会发生什么？下面我们将详细阐述这一点。



### 尝试 1 – 让后端完成工作

最直观的做法是复用之前在 News-Backend 中编写好的功能。我们不再通过 POST 请求调用 `createDeployment` 方法，而是希望在每次创建新的 `FeedAnalysis` 资源时自动调用它。该方法如图 4-5 所示。

![](img/514847_1_En_4_Fig5_HTML.png)

**图 4-5** 后端监听 `FeedAnalysis` CRD 并创建 Deployment

要实现这一目标，我们只需在 `ScraperController` 类中新增一个 `watchOnCrd` 方法。该方法应在应用启动时被调用，用于持续监听 CRD。每当有 `FeedAnalysis` 资源被创建时，它就会从该资源的 spec 中提取 URL，并传递给 `createDeployment` 方法。要访问自定义资源的内容，我们首先需要一个类来表示其数据模型。对于 Fabric8 Kubernetes 客户端，该类必须继承 `CustomResource` 类。此外，我们可以使用 Java 注解来指定版本和组映射关系，使 Kubernetes 客户端能够将 CRD 的数据映射为 Java 对象。清单 4-16 展示了 `FeedAnalysis` 类的实现。

```
package com.apress.kubdev.news.scraper;
@Version("v1")
@Group("kubdev.apress.com")
@Plural("feedanalyses")
public class FeedAnalysis extends
CustomResource implements Namespaced
{
private FeedAnalysisSpec spec;
public FeedAnalysisSpec getSpec() {
return spec;
}
public void setSpec(FeedAnalysisSpec spec) {
this.spec = spec;
}
}
```

**清单 4-16** 用于监听新 CRD 的 FeedAnalysis Java 类

现在让我们关注 `watchOnCrd` 方法的细节。首先，在清单 4-17 中可以看到该方法有一个参数 `@Observes StartupEvent event`。这将导致该方法在应用启动时被调用。该方法通过 Kubernetes 客户端对我们的自定义资源（通过 `FeedAnalysis` 类）设置监听，并调用之前定义的 `createDeployment` 方法，传入在资源 spec 中找到的 URL（如清单 4-17 所示）。

```
void watchOnCrd(@Observes StartupEvent event) {
try {
String namespace = kubernetesClient.getNamespace();
kubernetesClient.customResources(FeedAnalysis.class)
.inNamespace(namespace)
.watch(new Watcher() {
public void eventReceived(Action a, FeedAnalysis f)
{
if (Action.ADDED.equals(a)) {
LOGGER.info("New feed analysis created");
createDeployment(f.getSpec().getUrls());
}
}
public void onClose(WatcherException cause) {
LOGGER.error("Watcher stopped", cause);
}
});
} catch (Exception e) {
LOGGER.error("Error watching feed analysis crd", e);
}
}
```

**清单 4-17** 使用 Fabric8 Kubernetes 客户端的 `watchOnCrd` 方法

现在让我们部署刚才描述的新逻辑。为此，我们将使用仓库中的代码。其中包含一个可通过环境变量启用的功能标志 `backend.crd.enable`。该标志已在清单文件 `snippets/chapter4/attempt1/news-backend-deployment.yaml` 中设置为 `true`。执行清单 4-18 中的命令，创建一个新的命名空间和一个 ServiceAccount，并为其分配 Role 和 RoleBinding，以指定 News-Backend Deployment 的权限。具体来说，它需要能够监听我们的新 CRD 并创建 Deployment。最后，创建包含 RSS 源 URL 的新 CR `my-feed`。

```
kubectl apply -f snippets/chapter4/crd/feedanalysis-crd.yaml
kubectl create namespace attempt1
kubectl -n attempt1 apply -f snippets/chapter4/attempt1
kubectl -n attempt1 apply -f snippets/chapter4/crd/my-feed-analysis.yaml
```

**清单 4-18** 部署新的 News-Backend 逻辑

这将触发 Feed-Scraper 组件的新 Deployment，可通过运行 `kubectl -n attempt1 get deployments` 进行验证，如清单 4-19 所示。

```
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
news-backend   1/1     1            1           108s
scraper-1      0/1     1            0           5s
```

**清单 4-19** 通过自定义资源触发的新 Feed-Scraper Deployment

这种方法效果相当不错，因为我们已经实现了通过 Kubernetes API 创建相应 Deployment 的逻辑。但您可能还记得，选择后端来实现此功能的主要初衷是为了给用户界面提供 REST 接口。让我们反思一下：后端真的是实现 CRD 背后逻辑的正确组件吗？归根结底，我们想要控制的是 Feed-Scraper，为什么不直接把逻辑添加到 Feed-Scraper 中呢？


好的，作为一名高级文档工程师和翻译员，我将按照您提供的注意事项和示例，将给定的英文文本翻译成中文。


### 尝试 2 – 扩展 Feed 抓取器

扩展 `Feed-Scraper` 是我们能采用的最直接的方法。我们只需将 Kubernetes 客户端作为依赖项添加到项目中，就可以像之前一样实现 CRD 监听。我们不创建 Deployment，而是直接触发 feed 抓取逻辑。此外，由于 `Feed-Scraper` 基于 Apache Camel，我们可以使用相应的 Kubernetes 组件（它基于 Fabric8 Kubernetes 客户端）。在 Camel 中，每一段逻辑都由一个路由（route）表示。代码清单 4-20 展示了这个新路由。

```
package com.apress.kubdev.rss;
public class CrdRoute extends RouteBuilder {
private ObjectMapper mapper = new ObjectMapper();
...
@Override public void configure() throws Exception {
bindToRegistry("client", new
DefaultKubernetesClient());
from("kubernetes-custom-resources:///
?kubernetesClient=#client
&operation=createCustomResource
&crdName=feedanalysis&crdGroup=kubdev.apress.com
&crdScope=namespaced&crdVersion=v1
&crdPlural=feedanalyses")
.process(p -> {
FeedAnalysis feedAnalysis =
mapper.readValue(p.getIn().getBody().toString(),
FeedAnalysis.class);
p.getIn().setBody(mapper
.writeValueAsString(feedAnalysis.getSpec()
.getUrls()));
}).process(this::startRssReader);
...
}
代码清单 4-20
使用新的 Java 类扩展 Feed-Scraper 以使用新的 CRD
```

此路由使用 Kubernetes 客户端来监听名为 `feedanalysis` 的自定义资源的创建，以及相应的组和版本。JSON 文本被转换为 `FeedAnalysis` 类型的对象（类似于前一种方法中的对象），然后启动一个新的 `RssReader` 路由。图 4-6 描述了这种方法。

![](img/514847_1_En_4_Fig6_HTML.png)

图 4-6

`Feed-Scraper` 监听 `FeedAnalysis` CRD 并启动其 Camel 路由

为了测试新代码，我们可以再次使用我们仓库中的代码。与尝试 1 类似，我们只需要将标志 `scraper.crd.enable` 设置为 true 即可启用新路由。执行代码清单 4-21 中的命令来进行尝试。

```
kubectl delete namespace attempt1
kubectl apply -f snippets/chapter4/crd/feedanalysis-crd.yaml
kubectl create namespace attempt2
kubectl -n attempt2 apply -f snippets/chapter4/attempt2
kubectl -n attempt2 create -f snippets/chapter4/crd/my-feed-analysis.yaml
kubectl -n attempt2 logs deployment/feed-scraper -f
代码清单 4-21
部署新的 Feed-Scraper 路由
```

当我们检查 `Feed-Scraper` 的日志时，会注意到一个路由正在监听 `kubernetes-custom-resources:///`，并且我们会看到两个线程，一个分析我们的 Deployment 中定义的 BBC RSS，另一个分析由我们的自定义资源触发的 CNN RSS。日志的摘录显示在代码清单 4-22 中。

```
[main] INFO org.apache.camel.impl.engine.AbstractCamelContext -     Started route3 (kubernetes-custom-resources:///)
[Camel (camel-1) thread #0 - rss://http://feeds.bbci.co.uk/news/world/rss.xml] INFO route1 - {"title":...
[Camel (camel-1) thread #3 - rss://http://rss.cnn.com/rss/edition_world.rss] INFO route4 - {"title":...
代码清单 4-22
抓取两个 RSS Feed 的 Feed-Scraper 部署的日志
```

这里描述的方法比前一种更轻量级，因为我们 CRD 背后的逻辑直接放置在了 CRD 所针对的、包含该逻辑的组件中。然而，情况并非总是如此。我们也可能编写更全面的 CRD，这些 CRD 可以针对多个组件的功能。另一个缺点是，我们现在让 `Feed-Scraper` “感知”Kubernetes 并因此依赖于它，如果我们将逻辑放在其他地方，这种依赖是不必要的。但可以放在哪里呢？一个单独的组件怎么样？

### 尝试 3 – 编写自定义控制器

在这次尝试中，我们将 CRD 背后的逻辑转移到一个独立的应用程序组件中，这个组件被称为自定义控制器。好消息是，我们可以使用与上一次尝试相同的技术/逻辑。坏消息是，我们无法在 `Feed-Scraper` 中启动一个路由，因为我们现在是另一个进程（也就是 JVM 的另一个实例）的一部分。我们无法从自定义控制器中的 `CrdRoute` 本地调用 `RssReader` 路由。通过添加一个 API，我们可以远程启动 RSS 读取，这导致了图 4-7 所描述的方法。

![](img/514847_1_En_4_Fig7_HTML.png)

图 4-7

分析控制器监听 `FeedAnalysis` CRD，并通过 HTTP POST 请求，使用 `Feed-Scraper` 的 REST API 启动一个 Camel 路由

在代码方面，我们将以下路由添加到 `Feed-Scraper` 以提供 REST API，如代码清单 4-23 所示。

```
package com.apress.kubdev.rss;
public class RestEndpoint extends RouteBuilder {
@Override
public void configure() throws Exception {
restConfiguration().host("localhost").port(9090)
.bindingMode(RestBindingMode.json);
from("rest:post:analysis")
.log("Analyzing ${body}")
.process(p-> {
RssReader reader = new RssReader();
String body = p.getIn().getBody(String.class);
reader.feedsUrl = ... // 从属性设置
getContext().addRoutes(reader);
});
}
代码清单 4-23
使用 REST 端点扩展 Feed-Scraper 的代码
```

此路由定义了一个简单的 REST 接口，客户端可以通过 POST 请求启动 feed 分析。请求体中期望包含一个带有 feed URL 的数组。在代码清单 4-24 中，我们将尝试 2 中 `CrdRoute` 里本地创建 `RssReader` 路由的部分替换为 REST 消费者调用。数据取自我们的自定义资源，该资源已经存储了一个 feed URL 列表，可以通过 `ObjectMapper` 的 `writeValueAsString` 方法轻松地将其写成 JSON 字符串。

```
public class CrdRoute extends RouteBuilder {
private ObjectMapper mapper = new ObjectMapper();
...
@Override public void configure() throws Exception {
from("kubernetes-custom-resources:///?kubernetesClient=
#kubernetesClient&operation=createCustomResource
&crdName=feedanalysis&crdGroup=kubdev.apress.com
&crdScope=namespaced&crdVersion=v1
&crdPlural=feedanalyses")
.process(p -> {
FeedAnalysis feedAnalysis = mapper.readValue(p.getIn()
.getBody().toString(), FeedAnalysis.class);
p.getIn().setBody(mapper.writeValueAsString(
feedAnalysis.getSpec().getUrls()));
})
.to("rest:post:analysis?host={{host}}:{{port}}");
}
}
代码清单 4-24
启用 CrdRoute 以进行 REST 调用

现在，让我们部署所描述的解决方案。为此，我们需要为新的控制器组件添加一个 Deployment。按照代码清单 4-25 中的步骤进行尝试。

```
kubectl delete namespace attempt2
kubectl apply -f snippets/chapter4/crd/feedanalysis-crd.yaml
kubectl create namespace attempt3
kubectl -n attempt3 apply -f snippets/chapter4/attempt3
kubectl -n attempt3 create -f snippets/chapter4/crd/my-feed-analysis.yaml
kubectl -n attempt3 logs deployment/feed-scraper -f
代码清单 4-25
部署新的自定义控制器
```

现在，您将在 `Feed-Scraper` 的日志中看到，一个分析 CNN RSS Feed 的新路由将被启动，如代码清单 4-26 所示。

```
[XNIO-1 task-1] INFO route2 - Analyzing ["http://rss.cnn.com/rss/edition_world.rss"]
[XNIO-1 task-1] INFO com.apress.kubdev.rss.RssReader - Target backend is news-backend:8080
[XNIO-1 task-1] INFO com.apress.kubdev.rss.RssReader - Repeat 0 times every 1000 ms
[XNIO-1 task-1] INFO com.apress.kubdev.rss.RssReader - Analyzing 1 feed urls
[XNIO-1 task-1] INFO com.apress.kubdev.rss.RssReader - Starting with http://rss.cnn.com/rss/edition_world.rss feed
代码清单 4-26
自定义控制器的日志
```



正如您所见，这种方法很好地遵循了关注点分离原则。逻辑被分离，我们的组件如 `Feed-Scraper`、`News-Frontend` 和 `News-Backend` 保持原样，甚至不知道它们正在 Kubernetes 上运行。如果我们的 CRD 发生变化，我们可以发布控制器的新版本；如果我们决定不在 Kubernetes 之上运行应用程序，我们可以部署除控制器之外的所有组件（因为控制器是 Kubernetes 特有的，无法在外部运行）。

缺点是，与 `Feed-Scraper` 交互有些繁琐，而且我们需要这个额外的 API 来将控制器与组件连接起来。也许我们也可以去掉这一步。如果我们使用 Kubernetes Job 而不是 Deployment 来部署 `Feed-Scraper` 呢？我们已经在第 3 章中讨论过 `Feed-Scraper` 的 Deployment 与 Job 主题，当时我们将 `Feed-Scraper` 作为 Kubernetes Job 运行，以在 `Location-Extractor` 中触发某些操作，`Location-Extractor` 运行在本地机器上，但连接到了集群中的 `News-Backend`。接下来，让我们看看基于 Job 的方法如何与我们的控制器方法相契合。

### 尝试 4 – 让 Kubernetes Job 完成工作

在尝试 1 中，每当创建一个新的 `FeedAnalysis` 类型 CR 时，我们都会创建一个 Deployment。这次，我们将创建一个 Kubernetes Job，这稍微简单一些，因为我们不必担心组件的哪些功能需要通过 REST API 暴露。我们可以直接通过 Kubernetes Job API 控制生命周期。这个场景如图 4-8 所示。

![](img/514847_1_En_4_Fig8_HTML.png)

图 4-8

分析控制器监控 `FeedAnalysis` CRD，并通过 Kubernetes API 创建一个 Job

让我们在本章最后一次回到 `CrdRoute`，并修改 Camel 路由的最后一部分，如清单 4-27 所示。

```
package com.apress.kubdev.rss;
public class CrdRoute extends RouteBuilder {
...
@Override public void configure() throws Exception {
from(...)
...
.process(e -> {
FeedAnalysis feedAnalysis = mapper.readValue(p.getIn()
.getBody().toString(), FeedAnalysis.class);
e.getIn().setHeader(KUBERNETES_NAMESPACE_NAME,
feedAnalysis.getMetadata().getNamespace());
e.getIn().setHeader(KUBERNETES_JOB_NAME, "camel-job");
e.getIn().setHeader(KUBERNETES_JOB_SPEC,
loadDeploymentManifest().getSpec());
})
.to("kubernetes-job:///?kubernetesClient=#client"
+ "&operation=" + CREATE_JOB_OPERATION);
}
private Job loadDeploymentManifest() {
InputStream manifest = CrdRoute.class.getClassLoader()
.getResourceAsStream("k8s/feed-scraper-job.yaml");
return kubernetesClient.batch().v1().jobs()
.load(manifest).get();
}
}
清单 4-27
修改 Camel 路由

```

最后，我们可以通过再次部署控制器来尝试一下，但这次将环境变量 `CRD_ANALYSIS_CONTROLLER_BACKEND` 设置为 `"job"`。您可以通过按照清单 4-28 中的步骤来操作，其中创建了一个 `FeedAnalysis` 自定义资源定义和您自己的自定义资源。

```
kubectl delete namespace attempt3
kubectl apply -f snippets/chapter4/crd/feedanalysis-crd.yaml
kubectl create namespace attempt4
kubectl -n attempt4 apply -f snippets/chapter4/attempt4
kubectl -n attempt4 create -f snippets/chapter4/crd/my-feed-analysis.yaml
清单 4-28
部署创建 Job 的新控制器
```

很快您会看到，控制器创建了一个新的 Job 资源，该资源衍生出一个 Pod，用于分析 CNN RSS 源。您可以通过运行 `"kubectl -n attempt4 get jobs"` 来检索它，如清单 4-29 所示。

```
NAME        COMPLETIONS   DURATION   AGE
camel-job   0/1           3s         3s
清单 4-29
部署创建 Job 的新控制器
```

### 清理工作

本章的动手部分到此结束。因此，不要忘记进行清理，以便为下一章准备好一个干净的环境。最简单的方法是运行 `"minikube delete"`，然后使用诸如 `"minikube start --addons=ingress --vm=true --kubernetes-version='v1.22.3' --memory='8g' --cpus='4' --disk-size='25000mb'"` 之类的命令再次启动 `minikube`。或者，可以通过 `"kubectl delete namespace attempt4"` 移除最后一个示例中的命名空间，并通过 `"kubectl delete ns localnews"` 移除之前的命名空间。

## 什么是 Kubernetes 原生应用？

在演示了 Kubernetes 原生应用的几个方面（例如通过 Kubernetes API 检索和修改资源，以及通过新的应用特定资源类型扩展 Kubernetes）之后，让我们退一步思考一下：究竟什么才能让一个应用被认定为 Kubernetes 原生？

在 Kubernetes 流行之前，我们经常听到“云原生应用”这个术语，抽象地讲（根据 Bill Wilder ^(⁷¹) 的说法），它是一个充分利用云平台优势的应用。如果我们遵循这个定义，我们可以类似地得出结论：Kubernetes 原生应用是一个充分利用 Kubernetes 优势的应用。那么，我们可以实际利用的 Kubernetes 优势有哪些呢？

### 一切都是资源——请如此对待

在 Kubernetes 中，一切都被描述为资源，因此可以通过其 API 进行管理。这是本章的主题，并且我们已经通过本地新闻应用的示例展示了如何利用这一点的几种方法。我们的过程表明，最原生的切入方式是使用应用特定的资源来扩展现有的 Kubernetes 资源（如 Deployment、Service 或 Job），从而提高抽象级别，从而利用 Kubernetes 的关键概念。这使得我们应用的管理员能够声明式地定义“应该做什么”，而不是描述“必须如何做”。例如，他们只需创建新的 `FeedAnalysis` 资源来定义应分析哪些源，而无需定义具体如何实现。

### 不要重新发明轮子——尽可能利用 Kubernetes 的能力

我们的应用运行在 Kubernetes 上；因此，我们应该利用 Kubernetes 提供的能力。为什么？因为这样一来，我们就不需要自己实现和维护这些方面，并且可以遵循标准方法来解决这些与 Kubernetes 相关的问题。让我们来看一些例子：

- **配置管理** – 我们已经学习了三种使用 Kubernetes 管理应用配置的方法：`ConfigMaps`、`Secrets` 和自定义资源定义。这使我们能够将特定于环境的配置属性转移到环境中。
- **自动伸缩** – 我们可以根据资源使用情况（例如内存或 CPU）来扩展或缩减应用实例的数量。Kubernetes 不仅为此提供了名为 `HorizontalPodAutoscaler` 的特殊资源，还提供了各种服务，如 DNS 和内部负载均衡。
- **滚动更新** – 如第 1 章中 Deployment 资源所描述的，我们可以相当轻松地配置滚动更新，这有助于用新版本逐个替换旧版本的应用，而无需停机。
- **自我修复** – 借助存活探针，Kubernetes 可以监控我们应用的存活状态，并在应用不健康时自动重启它。我们所需要的只是应用提供一个健康检查 URL。



## 总结

在结束本章之前，让我们简要回顾一下在迈向 Kubernetes 原生应用的旅程中我们实际所处的位置。我们首先讨论了应用架构、运行时和框架的需求与要素。接着，我们探讨了开发和运行于 Kubernetes 内/之上应用的各种方式。

在本章中，我们详细阐述了通过让应用感知其运行在 Kubernetes 上来充分利用其强大功能的关键方面。借助这些知识以及直接（或通过 Downward API 间接）访问 Kubernetes API 的方法，我们的应用能够完全感知其运行的上下文环境。此外，它还能控制自身甚至其他资源，这为控制其环境以及处理诸如更新、数据迁移等运维方面的问题铺平了道路。我们还展示了如何通过应用特定的资源类型扩展 Kubernetes，以提高抽象级别，并能够通过`kubectl`管理我们的应用。

在 Kubernetes 原生之旅的下一步中，我们将从开发主题转向以 Kubernetes 原生方式构建应用，以达成将 Kubernetes 原生应用投入生产的目标，理想情况下是以持续自动化的方式实现。

脚注 1 2 3 4 5 6 7 8

# 5. Kubernetes 原生流水线

到目前为止，我们已经编写了代码、编译、测试并调试了应用程序。我们在容器中并在 Kubernetes 上运行了它。此外，在上一章中，我们探讨了多种利用`Kube-apiserver`及其可扩展性的方法，以使我们的本地新闻应用的实现更具表现力和可维护性。到现在为止，我们还没有脱离开发的内循环，即使在第三章（#514847_1_En_3_Chapter.xhtml）的“从开发到 K8s”部分，该部分解释了如何使用 Kubernetes 进行开发，我们仍然在自己的环境中运行这个循环：更改代码、重新编译并观察结果，如图 5-1 中心所示。

![](img/514847_1_En_5_Fig1_HTML.png)

图 5-1 离开内循环

在本章中，我们将通过将代码推送到中央代码仓库来触发容器镜像的构建、测试、推送到容器注册表并部署到不同类型的部署环境，从而离开这个内循环。在此之前，开发人员在各自隔离的环境中工作；从现在开始，容器镜像将进入多个不同的环境。这被称为外循环，如图 5-1 所示。

每个环境可以定义自己的规则，决定何时将容器传递到下一个环境。从一个阶段转移到另一个阶段通常有不同的前提条件，例如，所有测试必须成功并且必须获得批准。接下来，我们将讨论最常见的部署环境及其用途。此外，我们还将详细阐述如何使用 Kubernetes 实现这些环境。

考虑到我们在 Kubernetes 中运行一切的目标，我们将概述为何在 Kubernetes 中运行构建是有意义的，以及有哪些可选的实现方式。然而，构建只是将应用程序部署到目标环境的一个特定任务。因此，我们将演示如何使用开源项目 Tekton 以 Kubernetes 原生方式运行包含多个任务的流水线。^(⁷²)

最后，我们将讨论如何使用基于 GitOps 的持续交付工作流将代码带入部署环境。为了更好地理解 GitOps 的理念，让我们用一个类比来说明，如图 5-2 所示：在杂货店购物。如果没有 GitOps，你将写下购物清单，去商店，并根据清单购买所有物品。有时，你可能会临时添加一些清单上没有的东西。最后，你将所有东西存放在冰箱里。现在想象一个世界，这一切都不再需要了。你只需将购物清单钉在冰箱上，冰箱就会自动装满所有物品。甚至更好——每当你从冰箱里拿出一些东西，它会立即被补充，如果你添加或更改清单，冰箱里的物品也会随之改变。不幸的是，即使有一个非常智能的冰箱，这在今天也是不可能的。但是，借助 Kubernetes 和诸如 ArgoCD 之类的开源工具^(⁷³)，以及存储在 Git 仓库中的“购物清单”，我们可以实现这一点，用于部署应用程序以及基本上任何可以用 YAML 文件描述的内容。

![](img/514847_1_En_5_Fig2_HTML.png)

图 5-2 GitOps：自动补货的冰箱

## 部署环境

让我们从旅程的目标开始：我们将构建一个流水线，没错，以及一个 GitOps 流程，用于部署到其中一个环境，对吧！但我们会拥有什么样的环境，又为什么需要不同的环境呢？图 5-3 概述了我们接下来将要讨论的环境。

![](img/514847_1_En_5_Fig3_HTML.png)

图 5-3 阶段与相应的环境

### 开发环境

开发环境可以是笔记本上的本地环境、本地开发但将代码推送到远程服务器执行的混合环境，或者目标 Kubernetes 集群中的远程环境。我们在第三章（#514847_1_En_3_Chapter.xhtml）中讨论了各种选项。开发环境在隔离性方面与其他环境不同。每个开发人员通常拥有自己的环境。只要你不决定将代码推送到中央 Git 仓库，就不会受到其他开发者的干扰。如果你在拉取最新更改并重新运行单元测试后推送了代码，那么你的代码将进入集成环境。

### 集成环境

集成环境**不同于**开发环境。虽然听起来很简单，但这对于发现本地环境与目标环境之间的差异很重要。你可能会在集成环境中发现的一种典型错误是：你忘记将某些文件推送到代码仓库。在你的个人开发环境中不会遇到问题，但在集成环境中，代码是在从代码仓库执行一次干净的检出后直接构建的。如果缺少源文件或配置文件，这将导致编译或单元测试阶段出错。例如，缺少一个 Java 类文件，这将在检出后直接导致编译问题。一旦部署，应用程序的第一个集成版本可以由开发人员进行测试，或者例如用于在 Scrum 评审中展示用户故事的实现情况。对于本章中提供的所有代码示例，我们将隐式假定部署到此环境。



### 测试

测试环境旨在运行用户验收测试、集成测试和冒烟测试等等。这些测试，无论是自动还是手动，通常比集成环境中的单元测试需要更多时间来运行。因此，将其与集成环境分开是合理的。更进一步，根据测试类型将测试环境拆分为多个独立的环境也是合理的，例如，为了并行运行它们。

### 预生产

预生产环境应尽可能接近生产环境，以使测试结果和部署步骤尽可能真实，从而尽可能有意义。因此，此环境最适合进行容量和性能测试。并且，在生产环境之后，它也是资源消耗和复杂性最高的环境。

### 生产

生产环境是您的应用程序最终运行，为最终用户提供服务请求的环境。部署由应用程序的发布触发，并且幸运的是，这是例行操作，因为它已经过其他环境的测试，并从预生产环境中获得了最有意义的结果。这仅在我们遵循以下方法时适用：在集成环境中，已创建了容器镜像的第一个集成版本。此镜像是一个潜在的发布候选版本，可以进入生产环境。这至少需要两个先决条件。首先是您和您的团队决定发布。其次是该镜像被依次部署到不同的环境中，并通过所有测试和审批。镜像以及部署过程应**完全相同**。如果镜像被重新构建，可能会存在细微的差异，这会使我们从其他环境获得的测试结果或多或少失去意义。如果部署过程始终相同，那么在将应用程序投入生产之前，您甚至已经多次测试了部署过程。

## Kubernetes 中的部署环境

现在我们已经了解了不同的部署环境可能是什么样子，我们应该考虑如何将它们映射到 Kubernetes。一个重要的目标是相互隔离这些环境。另一个目标是使它们的创建和销毁过程自动化。为什么我们要在实际上不使用时消耗环境的资源呢？我们使用它们的频率取决于各自的环境。生产环境必须始终可用，而开发环境仅在您积极编写代码时才可用。那么，让我们讨论如何在 Kubernetes 中构建一个环境。

### 每个环境一个 Kubernetes 集群

最直接的方法是为每个环境创建一个独立的 Kubernetes 集群，如图 5-4 所示。这种方法无疑将提供最高级别的隔离。然而，它也是复杂性和开销最高的方法。我们需要管理多个集群，例如，五个集群来实现从开发到生产的五个环境，每个集群都有自己的一组主节点。如果您回想一下 Kubernetes 架构，这可能会涉及严重的硬件开销，因为每个集群都需要自己的主节点——在高可用性设置中，每个集群需要三个！

![](img/514847_1_En_5_Fig4_HTML.png)

图 5-4

每个环境一个 Kubernetes 集群

### 每个环境一个 Kubernetes 命名空间

相反的方法是将所有环境映射到一个单一的 Kubernetes 集群，并通过 Kubernetes 命名空间将它们分开，如图 5-5 所示。我们有几种方法可以相互隔离这些命名空间。首先，我们避免了命名冲突，因此能够将相同的清单或同一清单的变体部署到不同的命名空间。其次，我们可以通过 Kubernetes RBAC 控制访问，为不同用户组提供对环境的访问权限。第三，我们可以使用 Kubernetes `NetworkPolicies`^( ⁷⁴) 来禁止命名空间之间的网络流量。

但是，还有另一个挑战需要应对。例如，如果我们在预生产环境中运行性能测试，我们是否会冒着影响生产环境的风险？例如，当预生产环境中的一个 `Pod` 恰好与生产环境的一个 Pod 运行在同一节点上时？或者，也许我们的性能测试消耗了大部分网络带宽。如果端到端测试与生产工作负载使用同一个 Kubernetes `Ingress` 控制器，会发生什么？所有这些例子都表明隔离性不足。一方面，其中一些问题可以通过 Kubernetes 手段来缓解，例如，将来自不同 `Namespace` 的 `Pod` 调度到不同的工作节点上，而其他问题则更加棘手和复杂。另一方面，如果我们在与生产环境相同的集群上运行预生产环境，它们之间会非常接近，因此测试会更有意义。最终，在集群和命名空间之间分配环境是一种在隔离性和接近生产环境之间的平衡行为。幸运的是，我们也可以选择为某些环境使用命名空间，而为其他环境使用整个集群。

![](img/514847_1_En_5_Fig5_HTML.png)

图 5-5

每个环境一个命名空间

### 每个环境使用集群或命名空间

这引出了我们将在此讨论的最后一个选项，即前述方法的混合。某些环境可以通过命名空间共享同一个集群；其他环境则会在单独的集群中运行。让我们看一个例子。我们可以使用一个本地 Kubernetes 环境（例如 `Minikube`）作为专用开发集群。然后，我们可以创建一个多节点集群，将集成、测试和预生产环境作为独立的命名空间来实现。最后，我们可以实现一个专用的生产集群。图 5-6 说明了这个例子。总之，我们将有五个环境映射到三个集群。请注意，在现实中，集群数量会更多，因为每个开发人员都会有一个开发集群。或者，开发集群可以是一个运行多个 Eclipse Che 工作区，或者仅为每个开发人员提供 Kubernetes 命名空间的单一集群，如第 3 章所述。有许多合理的方法，最终取决于环境的类型和数量。因此，我们无法就您最终需要多少个集群提供一般性建议。

![](img/514847_1_En_5_Fig6_HTML.png)

图 5-6

混合使用命名空间和集群进行环境隔离的示例设置

> **注意**  
> 进步的组织正在更进一步，向混合方案中添加诸如暗发布或金丝雀部署等内容，以便更快地发布或减少所需的环境数量。Kubernetes 使这些技术变得非常容易实施，这些技术基本上是将部分流量路由到您的应用程序的 *新版本*。这部分流量可以是请求的某个百分比，或者仅在提供特定 HTTP 标头时出现。“*新版本*”在 Kubernetes 中意味着它只是一个运行容器的新的 Pod，例如，带有新功能，但与旧版本的 Pod 并存，并由同一个 Kubernetes `Deployment` 管理。

## 容器构建

我们现在已经了解了为什么存在不同的环境以及如何将它们映射到 Kubernetes。现在的目标是构建一个管道，用于以可重现的方式构建我们的容器镜像等。所以，让我们首先花一些时间讨论在 Kubernetes 上构建容器的话题。



### 为什么 Kubernetes 非常适合容器构建？

在第 3 章中，我们已经学习了如何通过 `Docker` 在本地构建容器。这种方式非常有效；然而，构建过程是在开发者的笔记本上进行的。如果下次代码发生变更，而执行构建的其他人没有与之前开发者完全相同的操作系统或 `Docker` 版本，该怎么办？这样一来，构建结果就会依赖实际环境。这不是我们想要的；我们想要的是可复现的构建。因此，我们需要一个能够运行每次构建的标准环境。但为什么我们一定要用 Kubernetes 呢？我们也可以搭建自己的构建服务器。

是的，我们可以这样做，但除了搭建独立服务器所需投入的精力之外，还有一个重要问题可以通过 Kubernetes 解决。如果我们有多个构建任务，并且希望并行运行它们——当我们有多个开发团队和多个应用程序时通常会这样做——我们如何对构建服务器进行弹性伸缩？有了 Kubernetes，我们就拥有了一个由多个工作节点组成的集群，并配备了一个能够智能地将工作负载分配到不同服务器的调度器。我们为什么不为构建任务也利用这一优势呢？

有趣的是，构建任务具有一个有利于资源共享的特性：它们就像（批处理）作业一样，只运行一段时间。当构建完成时，我们可以释放所有已使用的资源，并将其用于其他工作负载。此外，如果我们能够将更多的工作负载（无论是应用程序、IDE 还是容器构建）都纳入 Kubernetes 管理，就能更高效地利用我们的资源。也就是说，如果我们把通常用于专用构建服务器的硬件用作 Kubernetes 的工作节点，那么这些节点不仅能运行构建任务，还能运行各种容器化工作负载。

## Kubernetes 流水线

### 什么是流水线？

流水线实现了从开发环境到后续部署环境的过渡。我们离开了单个开发者在其个人开发环境中编写代码的内循环，进入了集成所有开发者代码贡献的外循环。这种集成在独立于开发环境的中性环境中执行。

### 为什么 Kubernetes 非常适合运行流水线？

通过流水线交付软件已经非常成熟，市面上也有多种成熟的工具可以实现。然而，这些工具大多诞生于 Kubernetes 出现之前，因此它们需要自行实现一些 Kubernetes 开箱即用的功能。我们以流行的开源 CI/CD 工具 Jenkins^(⁷⁵) 为例。Jenkins 定义了一种基于控制器和代理的集群架构。其思想是由控制器管理构建，在代理上运行 Jenkins 构建任务，这种方式运行得相当不错。问题在于，你需要为了一个单一目的（运行构建和流水线）来管理一个复杂的集群架构。将其映射到 Kubernetes 可以省去大量复杂性和额外工作。

一个庞大的生态系统和丰富的插件库固然很棒，但前提是你能为流水线中的每个任务使用正确版本的插件。如果单个任务需要版本 XY 的某个特定插件，而另一个任务需要版本 YZ 的插件，会发生什么？如果它们运行在共享的代理上，那么它们将共享完全相同的插件集。如果我们能够将作业及其不同的任务隔离到单个容器中，我们就可以使用包含我们选定插件的构建器镜像，从而避免流水线、作业和任务之间的任何干扰。Jenkins 推出了 Jenkins X 来解决这个难题，它基于开源项目 Tekton 构建。红帽的 Kubernetes 平台 OpenShift 也集成了它。因此，我们现在将研究 Tekton 以及如何使用它将 Kubernetes 转变为一个可弹性伸缩且灵活的构建基础设施。

### 什么是 Tekton？

Tekton 是一个新兴的开源、原生于 Kubernetes 的 CI/CD 框架，也就是说，它提供了构建 Kubernetes 原生 CI/CD 流水线的基础模块。为此，它通过自己的一组自定义资源定义（CRD）扩展了 Kubernetes API，从而允许使用声明式方法在 YAML 中定义流水线及其各种构建模块。实际工作在后台由一个轻量级的 Tekton 控制器完成，该控制器大量使用了 Kubernetes 的服务，如调度、持久卷、Pod 和容器的管理。每个流水线任务（例如“签出代码”或“推送到镜像仓库”）实际上都运行在一个 Kubernetes Pod 中。如前所述，Tekton 被用于 Jenkins X 和 OpenShift，但它也自带自己的仪表盘^(⁷⁶)。

#### 我们如何安装 Tekton？

让我们开始使用我们的集群。如果你还没有将本书附带的 Git 仓库克隆到本地机器，请运行 `git clone https://github.com/Apress/Kubernetes-Native-Development`。如果你想在自己的机器上进行操作，请打开 `snippets/chapter5/commands-chap5.md` 文件，其中包含了本章使用的命令集合。

如前所述，Tekton 使用了多个 CRD，并将其控制器和 Webhook 作为 Kubernetes Deployment 交付。我们可以通过应用一组 Kubernetes 清单文件来安装 Tekton。每个 Tekton 版本都包含一个单一的 YAML 文件，其中包含了所有必要的资源，我们可以通过运行 `kubectl apply --filename https://storage.googleapis.com/tekton-releases/pipeline/previous/v0.30.0/release.yaml`^(⁷⁷) 轻松安装。安装它，并同时查看一下这个 YAML 文件，例如，在浏览器中打开该 URL。你会发现一些在第 4 章中熟悉的内容，即一组自定义资源定义。如前所述，Tekton 通过这种方式使用自己的端点扩展了 `kube-apiserver`，使得我们可以通过 Kubernetes API 或 `kubectl` 与 Tekton 进行交互。

所有资源都将安装到它们自己的 Kubernetes 命名空间 `tekton-pipelines` 中。成功安装后，我们可以使用 `kubectl get pods --namespace tekton-pipelines` 检查控制器和 Webhook Pod 是否正在运行。安装成功后的状态如代码清单 5-1 所示。

```
NAME                                          READY STATUS   RESTARTS AGE
tekton-pipelines-controller-6bf75f845d-hkwtk  1/1   Running  0        42s
tekton-pipelines-webhook-79d8f4f9bc-mfcmp     1/1   Running  0        42s
代码清单 5-1
Tekton Pipelines 安装
```

此外，你还应该安装名为 `tkn` 的 Tekton CLI，为方便起见，还应安装之前提到的 Tekton 仪表盘。前者只是一个可执行文件，你可以从 `https://github.com/tektoncd/cli/releases/tag/v0.21.0` 下载并安装。仪表盘可以通过运行 `kubectl apply --filename https://storage.googleapis.com/tekton-releases/dashboard/previous/v0.22.0/tekton-dashboard-release.yaml` 进行安装。

一旦 `tkn` 和（可选的）仪表盘安装完成，我们就可以开始使用了。Tekton 引入了几个我们可以用来创建流水线的概念。我们将通过示例 Local News 应用程序来演示这一点。这个应用程序在前面的章节中应该已经很熟悉了，但既然它将成为我们构建流水线的组件，让我们在深入 Tekton 的新概念之前，先快速回顾一下 News-Backend 组件。



### 为 `News-Backend` 构建流水线

`News-Backend` 是本地新闻应用的核心组件，因此非常适合用来阐述流水线的各个步骤。回顾一下，它从 `Feed-Scraper` 组件接收新闻条目，将其发送给 `Location-Extractor` 以获取坐标信息，并将每条记录存储在安装了 PostGIS 插件的 PostgreSQL 数据库中。此外，它还通过 REST 接口向基于 Angular 的 `News-Frontend` 提供地理参考新闻条目。更多细节请参考第 2 章。

`News-Backend` 的示例流水线可能包含图 5-7 所示的步骤。该流水线将由一次 `git push` 到 Git 仓库触发。随后，它将获取源代码，存储到卷上，使用 Maven 构建应用程序，并生成一个 Java jar 文件。之后，构建容器镜像、打标签，并推送到容器注册中心。这个新的容器镜像随后会通过 Helm 部署到作为集成环境的 Kubernetes 命名空间。请注意，该命名空间也可以是另一个 Kubernetes 集群。

![](img/514847_1_En_5_Fig7_HTML.png)

图 5-7
News-Backend 流水线

在开始构建流水线之前，有必要先理解 Tekton 相关的一些术语。例如，`Step` 这个词在此处有特定含义，并且始终是 Tekton `Task` 的一部分。

**注意**

在第 3 章中，我们已经接触过 Helm，并部署了本地新闻应用——至少是那些尚未开发的部分。这里快速回顾一下：Helm Chart 包含我们所有 Kubernetes 清单的模板，这些清单又包含各种参数，并提供基本的控制流结构（如 if-else）。安装 Helm Chart 时，会根据存储在 `values.yaml` 文件中的当前值创建一个发版。可以轻松地使用不同的值发布新版本，这也简化了回滚操作。此外，Helm Chart 可以打包并版本化到 Chart 仓库中，以便共享。虽然 Helm 非常适合在集群上部署应用，但它不提供构建或测试应用的功能。

#### 什么是 Tekton Task？

Tekton `Task` 由一系列 Tekton `Step` 组成。每个单独的 Tekton `Step` 定义了一个命令或（Shell）脚本，并引用一个容器镜像来运行这些命令。当 `Task` 执行时，会启动一个新的 Pod，该 Pod 会根据 `Step` 的指定，在其各自的容器中运行相应命令。对于图 5-7 中展示的许多 `Task`，Tekton Hub 上已有现成的模板可供使用，^(⁷⁸) 我们稍后会用到它们。

现在，让我们先构建自己的 `Task` 来理解这个概念。我们从 `Checkout Code` `Task` 开始，因为它将是流水线的第一步。运行这样一个 `Task` 需要哪些要素？实际上，只需要一个安装了 Git CLI 的容器镜像和一条 `git clone` 命令。通过 `kubectl create ns test-git-clone-task` 创建一个新命名空间，然后运行 `kubectl apply -n test-git-clone-task -f snippets/chapter5/custom_tasks/sample-git-tasks/git-clone-simple.yaml` 来创建 Tekton `Task` 来尝试一下。代码清单 5-2 显示一个 `Task` 中可以包含多个 `Step`。这个 `Task` 首先输出 Git 版本，然后在第二个 `Step`（以及另一个容器）中克隆一个包含 Alpine Docker 代码的 Git 仓库。请注意，我们也可以为每个步骤使用不同的 Git 仓库以及不同的容器镜像。

```
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
name: git-clone-simple
spec:
steps:
- name: git-version
image: docker.io/alpine/git
command:
- git
- version
- name: clone-repo
image: docker.io/alpine/git
command:
- git
- clone
args:
- "https://github.com/alpine-docker/git.git"
代码清单 5-2
基本 Git 克隆 Task
```

现在运行 `kubectl -n test-git-clone-task get tasks` 查询 Kubernetes API，查看该命名空间中存在的 `Task`。代码清单 5-3 显示了命令的输出。

```
NAME               AGE
git-clone-simple   4m33s
代码清单 5-3
获取所有 Task
```

这很简单！但稍等，执行 `Task` 的 Pod 在哪里？它的输出是什么？让我们运行 `kubectl -n test-git-clone-task get pods` 来查找。应该还找不到任何 Pod！那么，为什么没有 Pod？答案是：Tekton 不会运行任何任务，因为我们只是定义了任务要做什么，但没有告诉 Tekton 实际去执行它。为此，我们需要另一种称为 `TaskRun` 的资源，它可以在 YAML 中定义。通过运行 `kubectl apply -n test-git-clone-task -f snippets/chapter5/custom_tasks/sample-git-tasks/git-clone-taskrun.yaml` 来创建它。如果再次检查 Pod，你会找到一个 Pod，如代码清单 5-4 所示。注意，这个 Pod 中运行着两个容器——每个 `Step` 对应一个。一旦两个步骤都完成，状态将变为 `Completed`。

```
NAME                           READY   STATUS    RESTARTS   AGE
git-clone-task-run-pod-rdznk   2/2     Running   0          7s
代码清单 5-4
一个运行包含两个步骤的 Task 的 Pod
```

如果我们想查看发生了什么，可以通过运行 `kubectl logs -n test-git-clone-task git-clone-task-run-pod-rdznk step-clone-repo` 获取容器的日志，它将会输出 `Cloning into 'git' …`，正如我们所预期的那样。要查看第一个容器输出的 Git 版本，只需将上述命令中的 `step-clone-repo` 替换为 `step-git-version` 即可。

不得不承认，查看日志有点繁琐，重新运行 `Task` 也是如此，因为我们必须删除并重新创建 `TaskRun`。这时，Tekton CLI 可以派上用场。通过运行 `tkn -n test-git-clone-task task start git-clone-simple --showlog`，我们可以启动另一个 `TaskRun`，而无需重命名 `TaskRun`，也无需删除并重新创建它。



```text
```
TaskRun 已启动: git-clone-simple-run-5nvbf
正在等待日志可用...
[git-version] git version 2.32.0
[clone-repo] 正在克隆到 'git'...
清单 5-5
TaskRun 的日志
```

正如清单 5-5 所示，`tkn` 创建了名为 "`git-clone-simple-run-5nvbf`" 的 `TaskRun` 资源，并直接输出了日志。在图 5-8 中，你可以看到我们刚刚创建内容的示意可视化。`TaskRun` 是 `Task` 的一个实例，两者均为 Tekton 引入的自定义资源定义。Tekton Pipelines-Controller 会监控我们自定义资源的生命周期。当我们创建一个 `TaskRun` 时，它会生成一个 Pod，其中包含与 `Task` 中定义的 Step 数量相同的容器。

![](img/514847_1_En_5_Fig8_HTML.png)

**图 5-8** 不同层级上 Tekton 任务的表示方式

现在，让我们改进一下我们简单的 `git-clone` 任务。它现在是静态的，只能打印版本并克隆一个特定的 Git 仓库。显然，至少 Git 仓库的 URL 应该是一个输入参数。创建一个如清单 5-6 定义的新任务，该任务允许我们通过运行 "`kubectl apply -n test-git-clone-task -f snippets/chapter5/custom_tasks/sample-git-tasks/git-clone-simple-param.yaml`" 来指定 Git 仓库。

```
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: git-clone-simple-param
spec:
  params:
  - name: gitrepositoryurl
    description: 要克隆的 Git 仓库
    type: string
    default: https://github.com/Apress/Kubernetes-Native-Development.git
  steps:
  - name: git-version
    image: docker.io/alpine/git
    command:
    - git
    - version
  - name: clone-repo
    image: docker.io/alpine/git
    command:
    - git
    - clone
    args:
    - $(params.gitrepositoryurl)
清单 5-6
带有 Git 仓库参数的 git-clone 任务
```

虽然清单 5-6 中展示的示例相当简单，但当任务包含多个 Step，特别是当我们将多个任务集成到一个 Tekton Pipeline 中时，定义参数很快就会变得非常重要。

我们第一次启动任务时，是通过 `kubectl` 应用一个类型为 `TaskRun` 的资源清单来实现的。现在，我们将再次使用 `tkn` CLI 工具从该 `Task` 创建一个 `TaskRun`。因此，运行命令 "`tkn -n test-git-clone-task task start git-clone-simple-param --showlog`"。如预期所示，现在我们会被提示填写仓库 URL，如清单 5-7 所示。

```
? 为类型为 `string` 的参数 `gitrepositoryurl` 输入值？
https://github.com/nginx/nginx.git79
TaskRun 已启动: git-clone-simple-param-run-rggpp
正在等待日志可用...
[git-version] git version 2.32.0
[clone-repo] 正在克隆到 'nginx'...
清单 5-7
参数化一个任务
```

现在我们有一个非常基础的任务，用于克隆本地新闻应用的源代码。但正如之前介绍的，只有当 Tekton 目录中没有现成的任务时，我们才会自己编写 Tekton 任务。显然，目录中已经有一个经过维护的用于克隆 Git 仓库的任务。^(⁸⁰) 对于我们 Pipeline 所需的下一个任务（即使用 Maven 构建 News-Backend 组件）也是如此。因此，我们通过运行清单 5-8 中的命令，从目录中创建这两个任务。同时，因为我们现在要开始组装实际的 Pipeline，我们也会创建一个新的命名空间。

```
kubectl create namespace localnews-pipelines
kubectl apply -n localnews-pipelines -f https://raw.githubusercontent.com/tektoncd/catalog/main/task/maven/0.2/maven.yaml
kubectl apply -n localnews-pipelines -f https://raw.githubusercontent.com/tektoncd/catalog/main/task/git-clone/0.5/git-clone.yaml
清单 5-8
从 Tekton 目录创建 Git Clone 和 Maven 任务
```

> **注意：** Tekton 提供了最常见的任务的目录。该目录可在 [`https://hub.tekton.dev/`](https://hub.tekton.dev/) 找到。此目录中的任务和我们自己的自定义任务都是命名空间级别的。它们只能在其部署的命名空间内使用。你可以将资源清单中的 `kind` 属性以及所有任务引用中的 `Task` 改为 `ClusterTask`，从而改变此行为，使任务在集群范围内可用。

在我们结合本地新闻应用和 News-Backend 组件实际运行 `git-clone` 任务之前，让我们再进行最后一轮模拟练习。原因在于，目录中的 `git-clone` 任务在如何检出代码方面配置性很高，更重要的是，它包含了一个运行 Pipeline 的关键组件：*工作区（workspace）*。

当运行目录中的 `git-clone` 任务时，会出现一个详尽的对话框（部分内容见清单 5-9），在确认或更改一些参数后，会出现问题："*为工作区命名？*"。到目前为止，检出的仓库没有存储在任何地方，以便后续任务（如我们的 `maven` 构建任务）能够访问。

工作区允许任务将容器的文件系统映射到 `ConfigMap`、`Secret`、`EmptyDir` 或 `PersistentVolumeClaim`。这对于存储任务的输入和输出（文件）非常有用。`git-clone` 任务会将 Git 源码写入其文件系统，而我们希望在我们的 `Maven` 任务中访问这些文件。因此，我们首先用 `kubectl apply -n localnews-pipelines -f snippets/chapter5/persistence/workspace-simple-pvc.yaml` 创建一个 `PersistentVolumeClaim`，然后运行 `tkn -n localnews-pipelines task start git-clone --showlog` 来启动任务。根据清单 5-9 回答对话框中的问题。

```
? 为类型为 `string` 的参数 `url` 输入值？ https://github.com/Apress/Kubernetes-Native-Development.git
[...]
请为工作区 `output` 提供规格：
? 为工作区命名 : output
? 子路径的值：
? 工作区的类型 : pvc
? 声明名称的值 : simple-workspace
? 是否为可选的工作区 `ssh-directory` 提供规格: (y/N) N
? 是否为可选的工作区 `basic-auth` 提供规格: (y/N) N
? 是否为可选的工作区 `ssl-ca-directory` 提供规格: (y/N) N
TaskRun 已启动: git-clone-run-79lm7
正在等待日志可用...
[clone] + '[' false '=' true ]
[...]
清单 5-9
输入包含工作区的 git-clone 任务的参数
```

`git-clone` 任务已将 Git 仓库检出到我们的工作区中，现在它存储在一个持久卷（PersistentVolume）中，我们后续的 maven 构建任务可以访问该持久卷来进行构建。图 5-9 展示了在不将两个任务通过 Pipeline 绑定的情况下，其大致工作原理。由于我们将在下一节中进行此操作，因此这里不会单独运行 Maven 任务。这两个任务定义了一个工作区，该工作区在各自的命令（clone、mvn package）中被引用。当通过 TaskRun 执行任务时，我们会将此工作区映射到一个绑定到持久卷的 `PersistentVolumeClaim` 上。该卷会被挂载到为实现 TaskRun 而创建的 Pod（或者说容器）中。`git-clone` 任务将 Git 仓库的内容存储在持久卷中。随后，Maven 任务访问由 `git-clone` 任务写入的文件。后续，我们不再自行创建 `PersistentVolumeClaim`。这仅用于演示目的，并且如果我们定义了模板（例如，定义请求的存储大小和类型），Tekton 也可以为我们处理。

![](img/514847_1_En_5_Fig9_HTML.png)

**图 5-9** 我们的工作区映射到一个持久卷声明



### 组装流水线

我们已经学习了定义和参数化 `Task`、运行 `Task`，以及定义工作空间以在多个 `Task` 之间交换文件的基础知识。然而，我们的 `Task` 执行仍然是一个手动过程，因为我们必须以正确的顺序自行运行它们。那么，我们如何指定一个执行序列呢？答案是，我们可以定义一个 Tekton `Pipeline`。为了让这一点更具体，现在让我们构建如图 5-10 所示的 `Pipeline`。

![图 5-10](img/514847_1_En_5_Fig10_HTML.png)

**图 5-10** 映射到 Tekton `Task` 的新闻后端构建与部署 `Pipeline`

图 5-10 中的第一个和第二个 `Task` 已存在于我们的 Kubernetes 命名空间 `localnews-pipelines` 中。让我们通过运行清单 5-10 中的命令，从 Tekton Hub 添加 *buildah* 和 *helm install/upgrade* 这两个 `Task`。

```
kubectl apply -n localnews-pipelines -f https://raw.githubusercontent.com/tektoncd/catalog/main/task/buildah/0.2/buildah.yaml
kubectl apply -n localnews-pipelines -f https://raw.githubusercontent.com/tektoncd/catalog/main/task/helm-upgrade-from-source/0.3/helm-upgrade-from-source.yaml
```

**清单 5-10** 从 Tekton 目录创建 Buildah 和 Helm 任务

第三个 *buildah* 任务所做的操作与我们之前在第 3 章中使用 Docker 所做的类似。它构建一个容器镜像并将其推送到容器仓库。然而，这里我们不使用 Docker，而是使用更轻量级且无需守护进程的工具 `buildah`^(⁸¹)来完成此操作。

第四个是一个 `Task`，它可以在之前检出的 Helm Chart 上运行 Helm 命令。它将用于首次安装我们的本地新闻应用，或者如果应用已存在，则使用更新的值进行新版本发布。在此 `Pipeline` 中，我们将更新的唯一值是 News-Backend 的命名空间和容器镜像标签。我们更新镜像标签，以确保部署的正好是前一个 `Task` 刚刚构建并推送的容器镜像。

最后，我们现在如何定义我们的 `Pipeline` 呢？正如预期的那样，Tekton 定义了一个名为 `Pipeline` 的新 CRD，清单 5-11 展示了以 YAML 格式表示的 Local News 应用 News-Backend 组件的 `Pipeline` 的第一部分。

```yaml
apiVersion: tekton.dev/v1beta1
kind: Pipeline
metadata:
  name: news-backend-simple-pipe
spec:
  params:
  - name: component
    type: string
    description: 要构建的组件名称
    default: news-backend
  - name: gitrevision
    description: Git 修订版本
    default: main
  - name: gitrepositoryurl
    description: Git 仓库 URL
    default:
      git@github.com:Apress/Kubernetes-Native-Development.git
  - name: dockerfile
    type: string
    description: 要构建的 Dockerfile 名称
    default: ./src/main/docker/Dockerfile.jvm
  - name: image_repo
    type: string
    description: 推送最终镜像的镜像仓库
    default: quay.io/k8snativedev
  - name: image_version
    type: string
    description: 镜像版本
    default: latest
  - name: target_namespace
    type: string
    description: 部署的目标命名空间
    default: newsbackend-integration
  workspaces:
  - name: shared-workspace
  - name: maven-settings
  tasks:
  [...]
```

**清单 5-11** YAML 格式的 Pipeline 规范

管道的这一部分包含关于 `Pipeline` 的通用信息，例如所需的参数和工作空间。我们在这个 `Pipeline` 中定义了不少参数，其中大部分仅与一个特定任务相关。然而，*component* 参数跨任务相关，用于指向 Git 仓库中正确的子目录或上下文目录。必须提供此参数，因为 News-Backend 的代码（包括其 `Dockerfile`）位于 Git 仓库的子目录中。其他参数将在稍后解释。

还有一个包含两个条目的 `workspaces` 部分。第一个 *shared-workspace* 类似于我们示例中的 *git-clone* Task 引入的工作空间。它是一个 `PersistentVolumeClaim`，绑定到每个 Task 以及关联 `TaskRun` 的容器。这样，每个步骤的结果都会与下一步骤共享。*maven-settings* 工作空间是 Maven Task 专用的。在该 Task 的第一步中，会生成一个 Maven 设置文件。该工作空间用于在第二步中为构建和打包提供该文件。

#### Fork Git 仓库并配置 Pipeline

清单 5-11 中的一个参数需要配置才能使 Pipeline 对您生效。它就是 *image_repo* 参数。它指定容器镜像将推送到哪个容器仓库和仓库中，显然，您需要拥有自己的仓库。我们示例中的 *image_repo* 参数指向容器仓库 Quay.io 上的一个仓库。您可以在 Quay.io 或 hub.docker.com 上注册一个免费账户。在 Quay.io 上，您只需将 *k8snativedev* 替换为您的用户名或组织名即可；对于 DockerHub，相应地应为 `docker.io/<您的用户名>`。也可以使用本地容器仓库，例如 Minikube 仓库插件。^(⁸²)

您可以在 Pipeline 的 YAML 文件（位于 `snippets/chapter5/pipelines/java-backend-simple-pipeline.yaml`）中覆盖 *image_repo* 参数的默认值，不过我们无论如何都会在每次运行 Pipeline 时指定它。

如果您想跟随所有后续示例进行操作，现在是**fork**本书 Git 仓库的好时机，地址为 [*https://github.com/Apress/Kubernetes-Native-Development*](https://github.com/Apress/Kubernetes-Native-Development)。目前这不是强制性的，但当我们进入需要将更改推送到 Git 仓库服务器端的"GitOps"部分时，这将是必需的。同样，您可以在 Pipeline 的 YAML 文件中替换参数 `gitrepositoryurl` 的默认值，但在运行 Pipeline 时也会指定它。

然后，您可以使用命令 `kubectl apply -n localnews-pipelines -f snippets/chapter5/pipelines/java-backend-simple-pipeline.yaml` 创建 Pipeline。

#### 克隆源码

这是我们已熟知的 *git-clone* Task。清单 5-12 展示了它如何集成到 Pipeline 的 YAML 中。它被命名为 `clone-sources` 并引用了 *git-clone* 任务。在 `params` 部分，为此 `TaskRun` 定义了参数。这些参数可以从 Pipeline 的通用部分引用。此外，我们将与后续 Task 共享的工作空间必须附加到 Pipeline 中指定的每个 Task 上。

```yaml
tasks:
- name: clone-sources
  taskRef:
    name: git-clone
  params:
  - name: url
    value: $(params.gitrepositoryurl)
  - name: revision
    value: $(params.gitrevision)
  - name: deleteExisting
    value: 'true'
  - name: submodules
    value: "false"
  workspaces:
  - name: output
    workspace: shared-workspace
```

**清单 5-12** Pipeline 中的克隆源码任务



### 打包源代码

管道中的 `maven-build` 任务引用了 Tekton 目录中的 `maven` 任务。清单 5-13 展示了如何指定上下文目录。由于我们将所有组件的源代码都放在一个仓库中，我们必须告知 Maven 在哪里可以找到项目源码，包括包含构建 `News-Backend` 组件元数据的 `pom.xml` 文件。此外，我们还可以指定 Maven 目标：`clean`，用于清理构建结果的目标文件夹；`package`，用于编译源代码并将其打包成 `jar` 文件。我们想要获得一个 `jar` 文件，因此选择 `package`。注意，在 Maven 目标中，我们指定了跳过测试。这是为了保持管道的简化。但 Git 仓库包含更复杂的示例，其中就有一个管道及其相关任务，会在 `maven-build` 任务之前配置一个数据库，因为这里定义的 Maven 测试依赖于与数据库的交互。

总而言之，`maven` 任务使用了两个工作区：一个名为 `source`，包含源代码；另一个名为 `maven-settings`，用于配置 Maven（在我们的示例中实际上不会进行配置）。这些设置被写入一个 XML 文件，后续步骤会通过 `maven-settings` 工作区访问该文件，以便相应地打包源代码。

```
- name: maven-build
taskRef:
name: maven
params:
- name: CONTEXT_DIR
value: "components/$(params.component)"
- name: GOALS
value:
- clean
- package
- -DskipTests=true
runAfter:
- clone-sources
workspaces:
- name: maven-settings
workspace: maven-settings
- name: source
workspace: shared-workspace
清单 5-13
管道中的打包源代码任务
```

### 构建镜像并推送

在 Maven 成功编译源代码之后，`build-and-push-image` 任务会根据我们的 Dockerfile 构建容器镜像，并将其推送到容器仓库。清单 5-14 展示了如何引用在管道规范章节中引入的参数来配置此任务。

```
- name: build-and-push-image
taskRef:
name: buildah
params:
- name: CONTEXT
value: components/$(params.component)
- name: BUILDER_IMAGE
value: quay.io/buildah/stable:v1.21.0
- name: TLSVERIFY
value: "true"
- name: DOCKERFILE
value: "$(params.dockerfile)"
- name: IMAGE
value: $(params.image_repo)/$(params.component):$(params.image_version)
workspaces:
- name: source
workspace: shared-workspace
runAfter:
- maven-build
清单 5-14
管道中的构建和推送镜像任务
```

### Helm 部署

最后，我们将整个应用部署到一个隔离环境中，例如用于集成测试。在本例中，这是一个专用的 Kubernetes 命名空间。重要的是，清单 5-15 展示了 `News-Backend` 组件的容器镜像标签和容器镜像名称在 Helm Chart 中被覆盖，以便其能为您正常工作。容器镜像名称的格式为 `<your-registry-domain>/<your-repo>/<image-name>`，当然也可以直接在 Helm Chart 的 `values.yaml` 中替换，而无需通过此任务覆盖该值。然而，容器镜像标签必须由管道来配置，因为它应该在每次推送新容器镜像时更新，在我们的场景中是使用提交 ID 进行更新。

```
- name: helm-upgrade
taskRef:
name: helm-upgrade-from-source
params:
- name: charts_dir
value: "k8s/helm-chart"
- name: release_version
value: $(params.helm_release_version)
- name: release_name
value: "localnews"
- name: overwrite_values
value: "newsbackend.imageTag=$(params.image_version), newsbackend.image=$(params.image_repo)/$(params.component)"
- name: release_namespace
value: $(params.target_namespace)
workspaces:
- name: source
workspace: shared-workspace
runAfter:
- build-and-push-image
清单 5-15
使用管道中的 Helm 任务部署应用
```

### 基于角色的访问控制与认证

现在我们已经准备好了所有的任务和管道。然而，最佳实践是在 Kubernetes 中仅授予工作负载实际所需的权限来运行。因此，我们创建一个 Kubernetes 角色，用于定义我们的管道允许执行的操作。然后，我们创建一个 ServiceAccount，以便用它来运行管道。在此之前，我们必须将 ServiceAccount 与 Kubernetes 角色关联起来。Kubernetes 为此提供了一种称为 RoleBinding 的资源。图 5-11 说明了这一过程，并且这应该与第 4 章中“针对 API 进行身份验证和授权”一节的内容相似。

![](img/514847_1_En_5_Fig11_HTML.png)

图 5-11

映射到 Tekton 任务的 News-Backend 管道

虽然 Service Account 总是限定于一个 Kubernetes 命名空间——在本例中，是 `localnews-pipelines` 命名空间——但当 RoleBinding 和 Role 被定义为 ClusterRoleBinding 和 ClusterRole 时，它们可以跨集群使用。这样，我们也可以在其他希望运行管道的命名空间中，将此角色与其他 ServiceAccount 一起使用。

虽然使用此 ServiceAccount 运行的 Pod 现在有权通过 Kubernetes API 在集群内部执行多项操作，例如创建 Deployment 或 Kubernetes Service，但它们缺少克隆私有 Git 仓库或向私有容器仓库推送容器镜像的权限。原因是这两者都不是 Kubernetes 资源，因此不受角色和 RoleBinding 的保护。为了访问私有的外部资源，例如 Git 仓库，我们可以使用 Kubernetes Secret，例如，用于存储私有 SSH 密钥。该 Secret 随后被用来与 GitHub 通信。访问私有容器仓库遵循相同的过程。唯一的区别在于，该 Kubernetes Secret 不包含 SSH 密钥，而是包含一个封装在名为 `dockerconfig.json` 文件中的、经过 base64 编码的用户名和密码。然后，ServiceAccount 可以引用这两个 Secret。



#### 配置你自己的密钥进行身份验证

为 Git 仓库和容器镜像仓库创建凭证是一项常见任务。因此，Kubernetes 提供了一些有用的命令来支持这一操作。对于容器镜像仓库，只需一条命令即可准备好 Kubernetes Secret。^(⁸³) 只需运行 `kubectl create secret docker-registry k8snativedev-tekton-pull-secret -n localnews-pipelines --docker-server=<your-registry-eg-docker.io> --docker-username=<your-username> --docker-password=<your-password-or-token>`，该 Secret 即可与 ServiceAccount 等一同使用。

**注意**

某些容器镜像仓库要求在推送容器镜像之前先创建一个仓库。在这种情况下，意味着必须先创建一个名为 `news-backend` 的仓库。此外，建议在为访问容器镜像仓库创建 Secret 时，创建一个具有专用权限的机器人账户或访问令牌。

许多运行在 Kubernetes 上的开源工具都使用 Kubernetes 标签和注解作为标识符。Tekton 也是如此，因此需要一个注解告诉 Tekton 这些凭证的用途是用于容器镜像仓库的身份验证。可以使用 `kubectl` 修改该 Secret。要在 Secret 的 YAML 中设置注解，请运行 `kubectl patch secret k8snativedev-tekton-pull-secret -n localnews-pipelines -p '{“metadata”:{“annotations”:{“tekton.dev/docker-0”: “[`docker.io`](https://docker.io)”}}}'`。如果你使用的是其他容器镜像仓库，请事先替换掉 [`docker.io`](https://docker.io)。本书的 Git 仓库在 `snippets/chapter5/rbac/registry-secret.sample` 中提供了一个示例。

**注意**

如果你的 Git 仓库是公开的，你现在不一定需要设置身份验证，因为流水线所做的只是克隆该仓库，而这在没有身份验证的情况下也能工作。然而，在本章后面的“GitOps”部分，我们将把内容推送到 Git 仓库，那在没有身份验证的情况下是无法完成的。因此，如果你想继续跟随操作，建议现在进行设置。

一种安全的 Git 仓库身份验证方法是 SSH。我们不会介绍如何生成 SSH 密钥，但通常情况下，GitHub 等产品供应商都会有详细的文档说明。^(⁸⁴) 与在你的笔记本电脑上设置唯一的不同在于，现在 Kubernetes 集群需要拥有私钥，而例如 GitHub 这类平台则需要知道公钥。清单 5-16 展示了如何使用 SSH 密钥准备 Kubernetes Secret。这个私钥必须放入一个 Secret 中，并且同样地，Tekton 需要一个注解来将其识别为 Git 凭证并识别目标提供商——在本例中是 github.com。

```
apiVersion: v1
kind: Secret
metadata:
name: ssh-key
annotations:
tekton.dev/git-0: github.com
type: kubernetes.io/ssh-auth
stringData:
ssh-privatekey: |
-----BEGIN RSA PRIVATE KEY-----
[....]
-----END RSA PRIVATE KEY-----
清单 5-16
用于通过 SSH 进行 Git 身份验证的 Secret
```

使用你自己的私有 SSH 密钥配置位于 `snippets/chapter5/rbac/github-secret.yaml` 的文件。现在，所有内容都已按照图 5-11 准备好，以 YAML 文件的形式存放在 `snippets/chapter5/rbac` 文件夹中。命令 `kubectl apply -n localnews-pipelines -f snippets/chapter5/rbac` 会一次性创建该文件夹中的所有 Kubernetes 资源。清单 5-17 展示了你可以在 `snippets/chapter5/rbac/serviceacc-push-pull.yaml` 中找到的 Kubernetes ServiceAccount 如何引用这两个 Kubernetes Secret。

```
apiVersion: v1
kind: ServiceAccount
metadata:
name: clone-and-build-bot
secrets:
- name: k8snativedev-tekton-pull-secret
- name: ssh-key
清单 5-17
用于运行流水线步骤和访问私有资源的服务账户
```

## 运行流水线

终于，运行流水线的一切准备就绪。不过，这次我们将通过直接传递工作区作为参数来启动流水线，以避免输入提示。此外，我们指定一个目标命名空间，最后一个任务将使用该命名空间来部署我们的应用程序。该命名空间类似于我们的集成环境。现在根据清单 5-18 创建命名空间。`--param` 标志用于覆盖我们流水线中的默认值。例如，你可以看到我们将 `image_version` 参数设置为了一个 Git 提交 ID。该参数将在构建镜像时用作容器镜像标签。根据阶段的不同，你也可以使用版本号，或者版本号与提交的组合。

现在，使用你自己的 SSH 格式的 Git URL 和名为 `image_repo` 的容器镜像仓库参数来配置 `tkn` 命令。这两个参数在清单 5-18 中以粗体显示。然后，使用清单 5-18 中的第二条命令启动流水线。

```
kubectl create namespace newsbackend-integration
tkn pipeline start -n localnews-pipelines news-backend-simple-pipe \
--workspace name=shared-workspace,volumeClaimTemplateFile=snippets/chapter5/persistence/volumeclaimtemplate.yaml \
--workspace name=maven-settings,emptyDir="" \
--serviceaccount=clone-and-build-bot \
--param gitrepositoryurl=git@github.com:Apress/Kubernetes-Native-Development.git \
--param image_repo=quay.io/k8snativedev \
--param component=news-backend \
--param image_version=64a9a8ba928b4e5668ad6236ca0979e0e386f15c \
--param target_namespace=newsbackend-integration
清单 5-18
使用 tkn 运行流水线
```

类似于运行任务会创建一个 TaskRun，运行流水线会创建一个具有唯一 ID 的 PipelineRun。你可能也会注意到该命令包含一个对 `volumeClaimTemplateFile` 的引用。这会为此 PipelineRun 创建一个唯一的 Persistent Volume 和 Persistent Volume Claim，可以保留用于追踪和调试。

现在，你可以使用 `tkn` 命令行工具跟踪流水线的进度，或者前往前面提到的 Tekton 仪表盘。访问它而不创建 Ingress 或修改 Kubernetes Service 的最简单方法是通过运行 `kubectl port-forward service/tekton-dashboard 9097:9097 -n tekton-pipelines` 将端口转发到你的本地机器，最好在一个新的终端会话中运行以保持其打开状态。然后前往 `http://localhost:9097/#/namespaces/localnews-pipelines/pipelineruns` 查看进度。根据你的笔记本电脑和互联网连接情况，它应该很快会变得与图 5-12 类似，该图显示了 Tekton 仪表盘中成功的 PipelineRun，然后你应该能够通过运行 `minikube service news-frontend -n newsbackend-integration --url` 访问该应用程序，该命令会为你提供 URL。

![](img/514847_1_En_5_Fig12_HTML.png)

*图 5-12* – Tekton 仪表盘中的 PipelineRun

图 5-13 描述了我们启动流水线时实际发生的情况。如图所示，创建了一个新的 PipelineRun 自定义资源。PipelineRun 参数已设置，工作区已映射到 PersistentVolumeClaim。由于流水线定义了每个任务的各个工作区都映射到名为 `shared-workspace` 的流水线工作区，我们只需要一个映射即可。PipelineRun 将生成四个独立的 TaskRun，这四个 TaskRun 随后将创建四个 Pod。每个 Pod 运行与相应任务中步骤数相同的容器。

![](img/514847_1_En_5_Fig13_HTML.png)

*图 5-13* – 包含四个任务的简单新闻后端流水线



### 通过 Git 推送触发流水线

现在回想一下本章开头的图 5-1，你会发现我们已经构建了外部循环的第一部分。但要进入外部循环仍然是一个手动过程，因为我们使用 `tkn` 命令触发流水线。我们期望的是，每次向 Git 仓库推送时都能自动触发流水线，并且生成的容器镜像带有特定的镜像标签，例如 Git 提交 ID。

因此，我们需要图 5-14 中描绘的两个额外元素。一个是 Webhook，例如在 GitHub 中定义的 Webhook，它在每次推送时发送一个 HTTP POST 请求。但集群中需要有东西监听此事件并触发流水线。因此，Tekton 提供了一个名为 Tekton Triggers 的附加组件，它提供了（除其他外）一个 **EventListener**，我们可以公开它来接收来自 GitHub（或任何其他支持 Webhook 的 Git 提供商）的 POST 请求。

![](img/514847_1_En_5_Fig14_HTML.png)

图 5-14
通过带有 EventListener 的 Webhook 触发流水线

#### 安装 Tekton Triggers

要将 Tekton Triggers 组件添加到现有集群，请运行 `kubectl apply` 命令，按照列表 5-19 中的命令安装 Tekton Triggers 和所谓的拦截器。拦截器特定于源代码管理产品，例如 Bitbucket、GitLab 或 GitHub。为了便于说明，我们将使用 GitHub。

```
kubectl apply -f https://storage.googleapis.com/tekton-releases/triggers/previous/v0.17.1/release.yaml
kubectl apply -f https://storage.googleapis.com/tekton-releases/triggers/previous/v0.17.1/interceptors.yaml
列表 5-19
安装 Tekton Triggers
```

现在我们可以设置图 5-14 中描绘的 **EventListener** 来处理任何传入的请求。设置此 **EventListener** 后，会创建一个 Kubernetes Service 和一个 Kubernetes Pod。此 Kubernetes Service 可以通过 Ingress 或 NodePort 暴露，使其能够接收来自 GitHub 的传入 POST 请求。图 5-15 显示了其他相关资源。

![](img/514847_1_En_5_Fig15_HTML.png)

图 5-15
用于启动流水线的 EventListener 和相关资源

右侧部分再次展示了使用 ServiceAccount 限制访问权限的最佳实践，该 ServiceAccount 允许 EventListener 查看和创建所需资源。此外，在右上角，你可以找到包含 GitHub Webhook 令牌的 Kubernetes Secret。

EventListener 可以触发集群中你可以在 Kubernetes 清单中指定的任何内容。我们想要使用 **PipelineRun** 启动流水线。启动流水线的方法封装在 **TriggerTemplate** 中，它本质上是我们之前使用 `tkn` 启动流水线时操作的 YAML 表示。其部分内容实际上是 **PipelineRun** 类型的 Kubernetes 清单。你也可以在其中放入任何其他 Kubernetes 资源。为了从通过 Webhook 传入的 JSON 负载中提取参数并将其传递给 **TriggerTemplate**，需要使用 **TriggerBinding**。所有 YAML 文件都位于 `snippets/chapter5/github_push_listener`。使用列表 5-20 中的命令在集群中创建所有资源。

```
kubectl apply -f snippets/chapter5/github_push_listener -n localnews-pipelines
列表 5-20
创建 EventListener 和相关资源

```

现在我们几乎已经准备好自动化流水线触发了。我们不创建真正的 GitHub Webhook，而是通过发送带有 GitHub 事件的 HTTP POST 请求来模拟它。这样做是为了保持简单并使其可重现。但在执行此操作之前，我们必须暴露 Kubernetes Service。我们不会修改 EventListener 的 Kubernetes Service 使其公开可用，而是再次使用端口转发来暴露它，然后根据列表 5-21 通过 `curl` 将请求发送到 localhost。在运行命令之前，请配置粗体部分以反映你自己的 Git 仓库（如果你已将其分叉）和容器注册表。

```
kubectl port-forward -n localnews-pipelines service/el-github-new-push-listener 9998:8080
curl -v \
-H 'X-GitHub-Event: push' \
-H 'X-Hub-Signature: sha1=f29c6f49a59048a1c4a2151a8857ea46769ea6d1' \
-H 'Content-Type: application/json' \
-d '{"ref": "refs/heads/main", "head_commit":{"id": "a99d19668565f80e0a911b9cb22ec5ef48a7e4e8"}, "repository":{"clone_url":"git@github.com:Apress/Kubernetes-Native-Development.git"}, "image_repo": "quay.io/k8snativedev"}' \
http://localhost:9998
列表 5-21
使用模拟的 POST 请求触发流水线
```

`curl` 应返回 HTTP 202 代码。但是，既然你已使用个人 Git 仓库和容器注册表修改了 JSON 负载，你将会看到 HTTP 202 代码（这是好的），但流水线不会触发，因为负载签名检查失败。原因是列表 5-21 中的 `X-Hub-Signature` 用于断言 JSON 负载的真实性。它是使用一个秘密令牌生成的，该令牌在创建 Webhook 时提供，或者在我们的例子中，是可以在文件 `snippets/chapter5/github_push_listener/secret.yaml` 中找到的任意令牌。该令牌是 "`would_come_from_your_github`"。你需要重新计算签名，该签名使用 SHA 算法和 HMAC，结合负载和令牌（密钥），可以使用在线 HMAC 生成器^(⁸⁵) 或根据列表 5-22 在命令行上计算。负载是列表 5-21 中 `-d` 标志后的 JSON 字符串。

```
echo -n '{"ref": "refs/heads/main", "head_commit":{"id": "a99d19668565f80e0a911b9cb22ec5ef48a7e4e8"}, "repository":{"clone_url":"git@github.com:Apress/Kubernetes-Native-Development.git"}, "image_repo": "quay.io/k8snativedev"}' | openssl sha1 -hmac "would_come_from_your_github"
列表 5-22
生成 HMAC 签名
```

完成此操作后，替换列表 5-21 命令中的 `X-Hub-Signature: sha1` 部分，并运行 `curl` 命令。现在转到 `http://localhost:9097/#/namespaces/localnews-pipelines/pipelineruns/` 跟踪进度。

流水线成功运行后，你可以通过运行 "`minikube service news-frontend -n newsbackend-integration --url`" 来访问 `newsbackend-integration` 命名空间中的应用程序。如果我们运行 "`kubectl describe deployments -n newsbackend-integration news-backend`" 并检查 News-Backend 组件的 Kubernetes Deployment，我们会注意到来自列表 5-21 中 `curl` 命令的提交 ID 已正确用作 News-Backend 的镜像标签，如列表 5-23 所示。

```
Name:           news-backend
Namespace:      newsbackend-integration
[.....]
Pod Template:
Labels:  app=news-backend
Containers:
news-backend:
image:      quay.io/k8snativedev/news-backend:a99d19668565f80e0a911b9cb22ec5ef48a7e4e8
列表 5-23
显示新镜像的 News-Backend 部署
```

##### 清理

为了使下一章顺利进行，请使用 "`kubectl delete namespace newsbackend-integration`" 清理当前的集成环境。



### 通用管道与特定管道

直接在 Kubernetes 上构建管道提供了极大的灵活性。而灵活性往往伴随着选择。这里也是如此。除了其他问题，你可能会问自己：我是否应该为应用的每个组件构建一个专用管道？管道的所有清单文件是否应该与代码放在同一个仓库中？我应该创建几个不同的管道，还是只创建一个来完成外层循环？如何采用我当前的审批流程？这些问题的答案在很大程度上取决于组织及其交付软件的方式。虽然本书的范围并非提供持续交付的最佳实践，但本书附带的 Git 仓库包含了更多关于如何增强管道并使其适应持续交付方法的示例。

### GitOps

刚刚构建的管道已经能够通过 Helm Chart，使用为 News-Backend 更新的容器镜像来部署 Local News 应用，并且可以通过创建用于运行测试的任务来进一步改进。如前所述，本书的 Git 仓库在 `snippets/chapter5/additional_resources` 文件夹中包含更多的任务和管道。然而，现在让我们回到本章开头介绍用于解释 GitOps 的杂货购物清单示例。我们当前的管道是否已经实现了这个目标？毕竟，现在部署应用的不再是我们，而是管道。但是，这并不像我们把购物清单钉在冰箱上，然后根据清单自动补货。这更像是派我们的朋友去帮我们购物，而我们仍然需要自己监控冰箱是否需要补货。因此，让我们更详细地了解一下 GitOps。

图 5-16 展示了 GitOps 的典型工作方式。首先，我们定义“期望状态”，即在 YAML 文件中描述资源的状态。在我们的例子中，这些是 Local News 应用的 Kubernetes 清单，它们作为 Helm Chart 的一部分存储在我们的 Git 仓库中。其次，任何对这些清单的更改都会被一个额外的工具注意到，这个工具可以在我们的 Kubernetes 集群内部或外部运行。典型的代表有 Flux^(⁸⁶) 和 ArgoCD。^(⁸⁷) 在我们的示例实现中，我们将使用 ArgoCD。如果 GitOps 工具注意到更改，它会根据配置，要么报告 Kubernetes 集群中期望状态与实际状态之间的偏差，要么直接在集群上强制执行期望状态。

![](img/514847_1_En_5_Fig16_HTML.png)

**图 5-16** GitOps 示意图

> **注意**
> 虽然我们主要从应用角度看待 GitOps，但从 Git 仓库同步到 Kubernetes 集群的资源可以是任何可以定义为 Kubernetes 资源的东西。这也适用于更偏向基础设施的资源类型，例如 Namespace、NetworkPolicy 或 Operators。如果您不熟悉 Kubernetes Operators，没关系，Operators 的优势将在下一章深入介绍。

#### 为 GitOps 改造管道

在专注于 GitOps 工具之前，我们必须考虑如何为 News-Backend 组件改造管道。我们仍然需要用 `maven` 和 `buildah` 构建这个组件，但我们将不再需要一个使用新构建的容器镜像来部署 Local News 应用的任务（针对 News-Backend 组件）。我们需要的是一个任务，它用新容器镜像的标签来更新 Helm Chart，以及另一个将这些更改推送到应用 Git 仓库的任务。之后，GitOps 工具将接管工作。

图 5-17 展示了这两个额外的 Tekton 任务和步骤。为了实现这些任务，我们使用一个带有 `yq` YAML 编辑器的容器镜像，以及另一个安装了 Git CLI 的容器镜像。尽管这两个都是极其简单的脚本，我们仍然可以使用 Tekton Hub 中预构建的、有人维护的任务。使用 5-24 中的命令安装这两个任务。

![](img/514847_1_En_5_Fig17_HTML.png)

**图 5-17** 为 GitOps 方法重新设计的管道

```
kubectl apply -n localnews-pipelines -f https://raw.githubusercontent.com/tektoncd/catalog/main/task/yq/0.2/yq.yaml
kubectl apply -n localnews-pipelines -f https://raw.githubusercontent.com/tektoncd/catalog/main/task/git-cli/0.3/git-cli.yaml
```

**列表 5-24** 部署两个额外任务以改造管道适配 GitOps

下一步是修改管道清单，以便在构建并推送新容器镜像后运行这两个新任务。列表 5-25 显示了所需的更改以及如何使用新任务。第一个任务使用 YAML 编辑器 `yq` 用新的容器镜像标签更新 Helm Chart，另一个任务运行一个非常简单的脚本将更改推送到仓库。

```
- name: replace-image-tag-in-helm-chart
  taskRef:
    name: yq
  params:
    - name: files
      value:
        - "./k8s/helm-chart/values.yaml"
    - name: expression
      value: '(.newsbackend.imageTag = \"$(params.image_version)\") | (.newsbackend.image = \"$(params.image_repo)/$(params.component)\")'
[...]
- name: git-push-update-helm
  taskRef:
    name: git-cli
[...]
  - name: GIT_SCRIPT
    value: |
      git add ./k8s/helm-chart/values.yaml
      git commit -m "updated helm cart with Image Tag '$(params.image_version)' commit for $(params.component)"
      git push origin HEAD:main
[...]
```

**列表 5-25** 管道中的新任务

通过运行 `kubectl apply -n localnews-pipelines -f snippets/chapter5/pipelines/java-backend-simple-pipeline-gitops.yaml` 来创建修改后的管道。我们可以用 `tkn` 运行这个管道，它应该会成功。然而，到目前为止，还没有任何东西在监控 Git 仓库中的 Helm Chart（或者说 Kubernetes 清单）以触发对 Kubernetes 的新部署或更新。因此，我们应该先设置好这个。



### 设置 GitOps 工具 `ArgoCD`

`ArgoCD` 是一个由云原生计算基金会（CNCF）支持的开源项目，用于持续交付，在 GitHub 上已获得近 8000 颗星。它提供了我们以自动化、可审计且易于理解的方式部署本地新闻应用所需的一切功能。无需在目标集群上运行 `ArgoCD`。实际上，一个中央 `ArgoCD` 实例可用于部署到多个环境和集群。不过，由于它能在 Kubernetes 和 Minikube 上完美运行，在本示例中，我们将使用同一个集群来运行 `ArgoCD` 和该应用。使用清单 5-26 中提供的命令安装 `ArgoCD`。

```
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.1.7/manifests/install.yaml
```
清单 5-26  
安装 ArgoCD

与 Tekton 不同，`ArgoCD` 自带开箱即用的图形用户界面（GUI）。同样，为了无需配置 Ingress 或 NodePort 服务即可访问它，我们可以采用与 Tekton 相同的方法。然后使用用户 “admin” 以及从保存初始密码的 Kubernetes Secret 中获取的 base64 解码密码登录。使用清单 5-27 中的命令进行设置。请注意，你必须等待 `ArgoCD` 启动并运行，你可以通过 `kubectl get pods -n argocd` 来检查其状态。

```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 –d
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
清单 5-27  
检索密码并访问 ArgoCD

尽管 `ArgoCD` 提供了比 Tekton 更复杂的 GUI，但在设置从 Git 仓库到 Kubernetes 集群的同步时，我们仍将坚持使用 YAML 文件。如果我们使用私有 Git 仓库，首先要做的是创建一个 Kubernetes Secret，供 `ArgoCD` 用于监控该仓库。请记住，`ArgoCD` 仅负责监控和同步变更。因此，如果 Git 仓库是公开的，使用 HTTPS 时无需身份验证。但在下面的步骤中，我们将使用 SSH 作为身份验证方法，这无论如何都需要设置公钥和私钥。第二个元素是 `ArgoCD` 应用本身，它是在安装 `ArgoCD` 时在集群中创建的 Custom Resource Definition。清单 5-28 展示了用于在 Git 仓库和集群之间创建双向同步的相应 YAML 文件。因此，`spec` 部分包含了源、目标以及两者之间的同步方式。

源是你自己的 Git 仓库，具体来说是 Helm Chart。`ArgoCD` 会自动检测到这是一个 Helm Chart。不过，它也可以是一个包含纯 Kubernetes 清单的文件夹。此部署的目标是本地集群。最后，同步策略指定了每当检测到与期望状态出现偏差时，将自动进行同步。此外，旧资源会在同步操作后被清理，并且在初始部署期间，如果命名空间尚不存在，则会自动创建。

```
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: localnews
  annotations:
    namespace: argocd
spec:
  source:
    path: k8s/helm-chart
    repoURL: git@github.com:Apress/Kubernetes-Native-Development.git
    targetRevision: main
  destination:
    namespace: newsbackend-integration-gitops
    server: https://kubernetes.default.svc
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
  project: default
```
清单 5-28  
本地新闻应用的 ArgoCD 应用

如果你还没这么做，现在是时候按照之前的建议，为本书的 Git 仓库创建一个分支了。原因仍然是：管道会为 News-Backend 构建一个新的容器镜像，更新后的镜像标签会被放入 Helm Chart 的 `values.yaml` 文件中，然后该文件会被推送到你自己的 Git 仓库。因此，请使用你自己的 Git 仓库 URL 配置两个 YAML 文件 `snippets/chapter5/gitops/argocd-application.yaml` 和 `snippets/chapter5/gitops/argocd-repoaccess.yaml`，并填入你的私有 SSH 密钥。你可以重用之前为 Tekton 创建的密钥。文件 `argocd-repoaccess.yaml` 包含一个 Kubernetes 标签，用于告知 `ArgoCD` 这是 Git 仓库的凭据。配置好这两个 YAML 文件后，使用清单 5-29 中的命令创建它们。

```
#### 配置你的 Git 仓库和 SSH 密钥
kubectl apply -n argocd -f snippets/chapter5/gitops/argocd-repoaccess.yaml
#### 配置你的 Git 仓库
kubectl apply -n argocd -f snippets/chapter5/gitops/argocd-application.yaml
```
清单 5-29  
设置 ArgoCD 应用的命令

我们现在可以使用 `kubectl describe application -n argocd localnews` 跟踪同步状态的进度，该命令末尾会显示一个 `Events` 部分。或者，直接访问 `ArgoCD` 仪表板，或安装 `ArgoCD` CLI 工具。^(⁸⁸) 稍等片刻后，资源的状态应会从 `OutOfSync` 变为 `Healthy`，届时应用即可访问。

此操作已使用默认值部署了 Helm Chart。因此，如果我们使用 `kubectl get deployments -n newsbackend-integration-gitops news-backend -o yaml | grep image:` 检查集群中 News-Backend Kubernetes Deployment 的实际状态，会看到镜像标签是 `latest`，并且如果你没有修改 Helm Chart，它还会显示默认的容器镜像仓库和名称 `quay.io/k8snativedev`。接下来要做的是触发我们的 Tekton 管道，为 News-Backend 组件构建一个具有其他容器镜像标签（例如，最后一次提交的 ID）的容器镜像，并观察在 Helm Chart 中更新后的 `values.yaml` 文件被推送到被监控的 Git 仓库后，我们的 `ArgoCD` 同步是否会捕获这些变更。



### 运行完整的 GitOps 工作流

现在，几乎所有准备都已就绪，可以演示 GitOps 的实际运行了。图 5-18 展示了我们构建的各个组件如何协同工作，以构建和部署 `News-Backend`。在开始之前，让我们先回顾一下它们。首先，我们将再次模拟触发 GitHub webhook 的第一步，即通过 `curl` 向集群中运行的 `EventListener` 发送一个 HTTP POST 请求。其次，该 `EventListener` 会从一个 YAML 模板实例化一个新的 `PipelineRun`。第三，Pipeline 会构建并推送容器镜像，并用 `News-Backend` 组件的容器镜像的相应值更新 Helm Chart。在更新后的 Helm Chart 被推送到 Git 仓库后，ArgoCD 会捕获这些更改，并向集群推出一个新的发布版本。

![](img/514847_1_En_5_Fig18_HTML.png)

**图 5-18**
端到端 GitOps 工作流

还需要做最后一个配置才能使其工作，因为我们的 `EventListener` 尚未配置为实例化用于 GitOps 的新 Tekton Pipeline。因此，我们更新 `EventListener` 的 `TriggerTemplate`，以启动那个刚刚为我们的 GitOps 工作流定制好的 Pipeline。然后，我们确保你的 `EventListener` 仍然可以通过 `port-forward` 访问，最后，我们使用一个包含虚假提交 ID 的示例 payload，通过 `curl` 模拟一次新的 webhook 触发，这个 ID 将帮助我们明确地识别该新容器镜像在 Pipeline 成功运行后是否真的同步到了集群。清单 5-30 展示了更新 `EventListener`、将其暴露在 localhost 上以及通过 `curl` 发送 POST 请求的三个命令。别忘了用你自己的容器仓库、Git 仓库 URL 和 `X-Hub-Signature` 更新 `curl` 请求。后者你可以再次使用令牌（密钥）“*would_come_from_your_github*”和完整的 JSON payload，通过 HMAC 生成器^(⁸⁹) 或如清单 5-22 所示的方法生成。清单 5-30 中需要替换的相应参数已用粗体标出。

```
kubectl apply -f snippets/chapter5/gitops/EventListenerPushGitOps.yaml -n localnews-pipelines
kubectl port-forward -n localnews-pipelines service/el-github-new-push-listener 9998:8080
curl -v \
-H 'X-GitHub-Event: push' \
-H 'X-Hub-Signature: sha1=c78aa6488f850aaedaba34d60d2a880ef7172b98' \
-H 'Content-Type: application/json' \
-d '{"ref": "refs/heads/main", "head_commit":{"id": "v1.0.0-your-fake-commit-id"}, "repository":{"clone_url":"git@github.com:Apress/Kubernetes-Native-Development.git"}, "image_repo":"quay.io/k8snativedev"}' \
http://localhost:9998
**清单 5-30**
通过 EventListener 触发 GitOps Pipeline 的命令

现在，可以在仪表盘（例如 `http://localhost:9097/#/namespaces/localnews-pipelines/pipelineruns`）中跟踪新的 `PipelineRun` 的进度。此 Pipeline 会在推送到 GitHub 后完成。ArgoCD 默认配置为每三分钟轮询一次 Git 仓库。如果你等不及，可以前往仪表盘并手动触发同步。最终，`News-Backend` 组件应该会使用带有标签 `v1.0.0-your-fake-commit-id` 的容器镜像。我们可以再次通过查看 `News-Backend` 组件的 Deployment 的容器镜像名称和标签来验证这一点，命令为：“`kubectl describe deployments -n newsbackend-integration-gitops news-backend`”。或者，图 5-19 所示的 ArgoCD 仪表盘也会在 Deployment 的 `Live Manifest` 部分提供相同的信息。

![](img/514847_1_En_5_Fig19_HTML.png)

**图 5-19**
ArgoCD 中已更新的应用

至此，我们已经完成了。我们实际上构建了一个自动填满的冰箱。对购物清单（在本例中是一个 Helm Chart）的任何更改，几乎都会立即在集群中得到体现。反之，集群中的任何有意或无意的更改也会被修复，以维持期望状态。所有更改都必须经过 Git 仓库！

##### 清理

不要忘记清理环境，以便为下一章准备一个全新的环境。最简单的方法是运行“`minikube delete`”，然后用类似“`minikube start --addons=ingress --vm=true --kubernetes-version='v1.22.3' --memory='8g' --cpus='4' --disk-size='25000mb'`” 的命令重新启动 Minikube。或者，用“`kubectl delete namespace newsbackend-integration-gitops`” 删除命名空间 `newsbackend-integration-gitops` 应该就足够了，但如果你也做了一些其他尝试，最好还是从第 6 章开始全新操作。



## 总结

在本章中，我们离开了开发的内循环，将应用迁移到了外循环。以我们本地新闻应用的`News-Backend`组件为例，我们探讨了如何设置一条能够支持持续交付工作流的流水线。在相同的基础设施上构建和运行应用的价值，在于最大限度地缩小生产环境与其他所有环境之间的差距。将整个流水线及其所有任务用 YAML 指定的价值在于，使得流水线能够纳入版本控制，并且不再依赖于 CI/CD 工具的特定安装或特定的基础设施。这使得它们可移植且高度可复用。最后，GitOps 彻底改变了部署软件的方式。每一次变更都必须经过 Git，处于版本控制之下，并且更加防篡改。人为失误的风险大大降低，因为版本控制系统使得回滚非常容易。而且 GitOps 并不局限于创建 Kubernetes 部署或服务。任何用 YAML 指定的 Kubernetes 资源都可以在集群上创建，并与 Git 仓库中的规范保持同步。要尝试一下，只需让 ArgoCD 监控`snippets/chapter5/pipelines`文件夹中的清单即可！

当然，关于流水线和 GitOps，还有更多主题值得探索。首先，附带的 Git 仓库中有一个`additional_resources`文件夹。它包含了本地新闻应用其他三个组件的基本流水线，以及一些增强`News-Backend`流水线的思路，使其成为一个真正的持续集成流水线，包括用于测试的任务。最后，它还包含一个示例，演示了如何让 GitOps 工具 ArgoCD 本身处理对 Kubernetes 清单的任何更新，只要新的容器镜像被推送——不仅通过监控 Git 仓库，还通过监控容器注册表来实现。

总而言之，本章与其说是关于软件开发，不如说是关于如何利用流水线以 Kubernetes 原生方式构建和部署软件。然而，这是一个重要的基础工作，为下一步讨论运行时阶段以及管理我们的本地新闻应用做好了铺垫。虽然后续内容可能一开始看起来有些矛盾，因为我们在本书的下一章也是最后一章进入了运维领域，但实际上你会比预期更多地参与编码和软件开发。

脚注 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18

# 6. 使用 Kubernetes Operator 和 GitOps 实现运维即代码

在上一章中，我们学习了如何通过流水线和 GitOps 以自动化方式将应用部署到不同的环境中。现在，应用已经安装完毕并在我们的 Kubernetes 集群中运行。我们可以坐下来，放松一下，观察应用的运行，同时让用户们享受我们的软件。

但是等等，让我们设想一下 Day 1 之后可能发生的事情：当我们的应用吸引了越来越多的用户，更多的应用实例被部署到集群中，并且我们添加了新的功能。迟早，我们必须要执行计划内（例如，应用更新）和计划外（例如，出现故障）的运维任务。尽管我们有了 Kubernetes，但仍然存在一些具有挑战性的运维任务尚未实现自动化，因为它们，例如，是应用特定的，无法通过现有的 Kubernetes 功能来解决，比如迁移应用的数据库模式。但谁来处理这些任务呢？为了找到这个问题的答案，我们旅程的最后一部分将我们引向开发与运维的交汇点：Kubernetes Operator。

## Kubernetes Operator —— 如何自动化运维

一方面，我们使用流水线和 Helm 来打包和安装应用；另一方面，我们利用 GitOps 作为使部署声明式的机制。凭借这些，我们拥有了将应用投入生产环境所必需的手段。从应用生命周期的角度来看，我们进入了运行时阶段。在这个阶段，运维团队负责管理应用。这包括（除其他外）以下 Day 2 任务：

-   监控应用的稳定性和性能。
-   当监控发现问题时，根据问题类型：
    -   重新配置/修复应用。
    -   扩展应用。
    -   调整存储卷大小。
    -   通知开发人员修改代码。
    -   执行故障转移活动。
-   当新版本发布时：
    -   决定何时部署新版本。
    -   更新应用。
    -   如有必要，迁移数据。
-   主动创建备份，并在必要时从之前的状态恢复。

在第二章中，我们提到了不同类型的平台服务可以帮助我们处理 Day 2 运维，例如监控和跟踪。另一个例子是 Kubernetes 健康检查，它可以监控我们的应用，并在应用不健康时重启它。然而，这是一个相当受限的功能。也许没有必要重启应用，只需更改其配置即可完全恢复。或者，这可能是由代码中的错误引起的永久性故障，那么重启也无济于事。我们在平台服务中遇到的限制源于它们的通用性。它们旨在为所有类型的应用模块化横向关注点。对于 Day 2 运维，我们经常会面临应用特定的挑战。

以备份过程为例。如何存储备份？在创建数据库转储之前，需要做哪些准备工作？或者，为了将数据迁移到新模式，我需要做些什么？我们需要一个对应用、其需求和细节有深入了解的人。如果我们能将这些全部自动化，并将其编写成代码，与我们的应用一起打包和交付，会怎么样？Kubernetes Operator——与提供可重复部署的 Helm 和其他工具不同——涵盖了应用的完整生命周期。

### 什么是 Operator？

Operator 是一种打包、部署和管理应用的方法。它封装了针对其编写的特定应用的运维知识。这使得任何开发 Kubernetes 原生应用的人都可以打包和交付他们的实际软件，并附带一个自动执行运维的组件。还有谁比供应商自己更了解如何操作和管理其软件呢？图 6-1 展示了 Operator 管理其操作对象（通常是各种 Kubernetes 资源，如部署、服务，甚至自定义资源）的情景。例如，我们可以编写一个 Operator 来管理本地新闻应用的所有 Kubernetes 资源。

![](img/514847_1_En_6_Fig1_HTML.png)

图 6-1

Operator 管理其操作对象



### Operator 设计模式

Operator 设计模式描述了 Operator 的高级概念。它由三个组件构成：捕获运维知识的代码、由 Operator 管理的应用程序，以及用于以声明式方式表达期望状态的领域特定语言。图 6-2 说明了这些组件之间的交互。Operator 的`代码`监视期望状态，并在其偏离实际状态时应用变更。此外，它还报告应用程序的当前状态。

**注意**

等一下！`实际状态`和`期望状态`这两个术语应该在上章中已经熟悉。我们是在谈论 GitOps 吗？实际上，并不是。在第 1 章中，简要介绍了`Kubernetes-Controller-Manager`，并指出核心 Kubernetes 资源有许多“内置”控制器。一个例子是`Replication Controller`，它确保声明的 Pod 数量正在运行。如果你有意或无意地删除一个 Pod，`Replication Controller`会负责将其重新启动。Operator 也可以为你做同样的事情——但不仅仅针对`ReplicaSet`或`Deployment`，而是针对你的整个应用及其所有 Kubernetes 资源。此外，我们很快就会发现 Operator 喜欢 YAML。而这正是 GitOps 可以发挥作用的地方。但这将在本章的最后部分讨论。

![](img/514847_1_En_6_Fig2_HTML.png)

图 6-2 Operator 模式

到目前为止，我们所描述的模式是一个高级概念，因此与平台无关。它可以在不同平台上以多种方式实现。现在让我们看看这在 Kubernetes 中是如何实现的。

### Kubernetes Operators

在 Kubernetes 中，我们拥有实现 Operator 模式的完美手段。首先，我们可以通过特定于应用程序的端点来扩展 Kubernetes API，这样无论是人工运维（例如，通过`kubectl`）还是代码都可以与应用程序交互。`Custom Resource Definitions`可用于捕获期望状态。其数据结构可以自定义，作为特定于应用程序配置的抽象层。例如，我们可以在`*spec*`部分表达我们希望拥有应用程序的两个实例。同样适用于我们可以在相应`*status*`部分报告的应用程序状态。根据其组件/资源的状态，我们可以报告应用程序是健康的还是不健康的。

其次，我们需要一些手段来封装用于监视此 `CRD` 并运行一个控制（协调）循环的代码，该循环不断将实际状态与期望状态进行比较。这正是 Kubernetes 控制器所做的，幸运的是，我们已经在第 4 章中描述了如何编写自己的自定义 Kubernetes 控制器。

### Operator 能力

现在，在我们更深入地了解了什么是 Operator 以及它由哪些组件构成之后，让我们更仔细地看看已经提到的 Day 2 运维操作。Operator 应该如何在这些方面为我们提供支持？

#### 安装

Operator 应该像 Helm 一样，自动化应用程序所有必要资源的安装过程。因此，它应该检查并验证安装过程是否按预期进行，并报告健康状况以及已安装的应用程序版本。但 Operator 远不止 Helm，我们很快就会了解到，Helm 甚至可以作为构建 Operator 的完美起点。

#### 升级

Operator 应该能够将应用程序升级到较新版本。它应该了解依赖关系以及完成升级所需的步骤。此外，Operator 应该能够在必要时进行回滚。

#### 备份与恢复

Operator 应该能够为其管理的数据创建备份，特别是当它是一个有状态应用程序时。备份可以自动触发，也可以手动触发。应报告上次备份的时间和位置。此外，应该能够在成功恢复后，以应用程序正常运行的方式恢复备份。手动触发备份和恢复可以基于自定义资源来实现。

#### 重新配置/修复

重新配置和修复能力通常也被称为自动修复，应确保 Operator 能够将应用程序从故障状态恢复。故障状态例如可以通过健康检查或应用程序指标来确定。对应用程序有深入了解的 Operator 知道应该采取何种修复措施。例如，它可以回滚到之前行为良好的配置。

#### 收集指标

Operator 应该提供有关已处理的运维任务、潜在错误以及（高级）应用程序状态的指标。它还可以承担为其操作对象（即它管理的应用程序）提供指标的任务。

#### （自动）伸缩

考虑一个由多个组件组成的复杂应用程序。你怎么知道对哪些组件进行扩容实际上会带来性能提升？Operator 应该了解瓶颈所在，以及如何水平和/或垂直伸缩应用程序及其资源。它最终应该检查所有已伸缩资源的状态。对于自动伸缩，它应该收集伸缩所依赖的指标。当达到某个阈值时，它应该进行扩容或缩容。

### 什么是能力等级？

为了能够传达 Operator 的预期能力，存在一个分为五个能力等级（通常称为成熟度等级）的范围，如图 6-3 所示。每个等级都建立在前一个等级之上，即它需要前一个等级的所有能力，例如，一个等级 3 的 Operator 必须同时支持基本安装和无缝升级。现在让我们看看不同等级及其应包含的内容。

![](img/514847_1_En_6_Fig3_HTML.png)

图 6-3 Operator 能力等级

#### 等级 1 – 基本安装

Operator 能够通过自定义资源配置应用程序。自定义资源的规范用于配置应用程序。例如，可以通过创建自定义资源来安装我们的本地新闻应用程序。Operator 为我们的组件创建所有`Deployments`、`Services`和`Ingress`。它还部署数据库并初始化一个空的数据库模式。当所有服务就绪时，它会在自定义资源的`status`字段中报告这一点。

#### 等级 2 – 无缝升级

在无缝升级等级，Operator 可以升级自身的版本以及其管理的应用程序的版本。这可以同时发生，但并非必须如此。一种常见的方法是在升级 Operator 期间升级应用程序。实现此目的的另一种方式是，通过自定义资源中的变更来触发应用程序升级。例如，我们的本地新闻应用程序的升级可能由一个等级 2 的 Operator 管理，该 Operator 更新所管理的`Deployment`资源的容器镜像版本，并在必要时迁移数据库模式。它还应该知道升级组件的顺序。因此，它会尽量减少应用程序的停机时间。Operator 的每个版本都会更新到其期望的本地新闻应用程序版本。

#### 等级 3 – 完整生命周期

等级 3 的 Operator 能够创建备份，从这些备份中恢复，在必要时处理复杂的重新配置流程，并实现故障切换和故障恢复。例如，本地新闻应用程序的数据库可以每天转储一次，并存储在对象存储中。然后我们可以创建一个自定义资源，让 Operator 恢复该备份。



#### 级别 4 – 深度洞察

处于级别 4 的 `Operator` 能够提供关于其管理应用及自身运行状态的深度洞察。更具体地说，它会收集指标、生成仪表盘并设置告警，以暴露应用的健康状态和性能指标。例如，构成 Local News 应用的所有组件都可以提供诸如每秒请求数（`rate`）、错误数量（`errors`）以及请求耗时（`duration`）等指标。这些正是 RED 方法定义的关键指标。此外，Operator 还可以为其某些指标（例如数据库使用的卷的可用磁盘空间）创建带有阈值的告警。

#### 级别 5 – 自动驾驶

处于最高级别的 Operator 能够将任何剩余的人工干预降至最低。它们应能对其管理的对象进行修复、调优和自动伸缩（扩容和缩容）。例如，Local News 应用的 Operator 可以监控 `Feed-Scraper` 组件的吞吐量，并发现待分析的传入 feed 数量超过了可处理能力。因此，它会将分析组件迁移到另一个利用率较低的 Kubernetes 计算节点上。

要达到最高能力级别，你需要投入大量精力来开发 Operator。但这最终可能是值得的，因为你能获得大量的运维自动化能力。此外，随应用一起交付的 Operator 也能很好地让你在竞争中脱颖而出。假设你正在寻找一个在 Kubernetes 上运行的应用，比如一个数据库，并且你发现了多个具有相似功能和特性的产品。然而，其中一个产品的供应商提供了一个 5 级 Operator。你可能会倾向于选择有 Operator 支持的产品。

### 开发你自己的 Operator

在介绍了 Operator 的基本概念和组件之后，现在我们借助 Operator SDK 来创建自己的 Operator。Operator SDK 是 Operator 框架的一部分，它支持你构建、测试和打包 Operator。我们 Operator 的初始设计如图 6-4 所示。我们将创建一个名为 `LocalNewsApp` 的 CRD，这个 CRD 会被我们的 Operator 监视，而 Operator 则会管理 Local News 应用的资源。如何实现这一点取决于用于实现 Operator 的语言类型。

![图 6-4 Local News Operator 的初始设计](img/514847_1_En_6_Fig4_HTML.png)

Operator SDK 为三种（在撰写本文时）可用于构建 Operator 的语言提供了代码脚手架：

*   **基于 Helm 的 Operator**：它获取现有的 Helm chart（或创建新的 chart），并将其转换为 Operator。它会创建一个简单的 CRD，该 CRD 接受你熟悉的 Helm 参数作为自定义资源 `spec` 的一部分。此外，它还会生成一个控制器，负责同步 Kubernetes 资源的状态与 Helm chart 的状态。每次更改自定义资源时，它都会创建一个新的 Helm 发布版本；反之，如果在集群中更改了资源，它会将这些资源改回自定义资源所描述的状态。这是最简单但功能也最受限的 Operator 类型，因为它只能实现能力级别 1 和 2。

*   **基于 Ansible 的 Operator**：它将 Ansible 剧本转换为 Operator。它会创建一个简单的 CRD，每当创建、更新或删除此类自定义资源时，生成的控制器就会运行一个 Ansible 角色。`spec` 键的内容可以作为参数在 Ansible 角色中访问。我们不再对此进行详细阐述，因为这超出了本书的范围。如果你想了解更多关于这种方法的信息，请参考关于 Ansible Operator 的文档。

*   **基于 Go 的 Operator**：它会生成一个包含协调循环的 Go 代码骨架，你可以用自定义逻辑对其进行扩展。此外，它允许你将 CRD 表达为一个 Go 结构体。这是三种方法中最灵活的，但也最复杂。

下面，我们将描述如何构建一个基于 Helm 的 Operator 和一个基于 Go 的 Operator。我们将以 Local News 应用为例进行演示。你可以创建一个新的项目文件夹并逐步遵循我们的方法，或者直接查看可以在本书 Git 仓库的 `k8s/operator` 文件夹中找到的最终项目。你可以从文件 `snippets/chapter6/commands-chap6.md` 中复制我们将使用的所有命令。

#### 基于 Helm 的 Operator 与 Operator SDK

首先，由于我们在本章中演示的两种方法都依赖于 Operator SDK，我们需要先按照安装指南进行安装。下面，我们使用了版本 `v1.15.0`，该版本可以在相应的 GitHub 发布版中找到。安装后，你就可以使用命令 `operator-sdk` 来调用 CLI 了。

在开始之前，我们先简要总结一下我们将使用 Helm Operator 做些什么。我们将：

1.  使用 Operator SDK 为我们生成一个项目，该项目使用我们为 Local News 应用准备的现有 Helm chart。由此，它会生成一个 `LocalNewsApp` CRD，可用于参数化我们的 Helm chart。

2.  从我们的项目结构本地运行 Operator。它会通过 Kubernetes API 与集群进行通信。

3.  通过创建一个 `LocalNewsApp` 自定义资源来部署一个简单的 Local News 应用实例。

4.  修改 `LocalNewsApp` 自定义资源，并添加一个自定义的 feed URL，以演示如何通过 CRD 的 `spec` 部分定义 Helm 参数。

5.  演示当我们更改由 Operator 管理的资源时会发生什么。

6.  删除 `LocalNewsApp`，以展示它如何清理其管理的资源。

7.  生成第二个 CRD，以创建类似于我们在第 4 章中所做的 `Feed-Scraper` 部署。

8.  最后，将我们的 Operator 部署到 Kubernetes 集群，而不是本地运行。这需要构建并推送一个容器镜像。



### 初始化项目

要生成一个新的 Operator 项目，请确保你的 Kubernetes 集群正在运行，并且 `kubectl` 配置指向该集群，例如，可以通过运行 `kubectl config current-context` 进行检查。然后创建一个新文件夹 `k8s/operator/localnews-operator-helm`，并运行清单 6-1 中的命令。

```bash
cd k8s/operator/localnews-operator-helm
operator-sdk init --domain apress.com --group kubdev --version v1alpha1 --kind LocalNewsApp --plugins helm --helm-chart ../../helm-chart
```

清单 6-1：基于现有 Helm Chart 初始化 Helm 驱动的 Operator

请注意，你也可以在其他文件夹中创建你的 Operator，但你需要相应地修改 Helm Chart 的路径和一些命令。成功运行命令后，将创建一个包含多个子文件夹的项目布局（如图 6-5 所示），我们将在下文中对此进行解释。

![Operator SDK 生成的项目布局](img/514847_1_En_6_Fig5_HTML.png)

图 6-5：生成的项目布局

让我们看看已生成的不同文件和文件夹：

1.  `helm-charts` 文件夹，包含你的 Helm Chart 的副本或一个可供扩展的新基础 Helm Chart。通过指向我们自己的 Helm Chart，你将在此处找到它的一个副本，但我们稍后将从头开始创建一个额外的 Chart。

2.  `config/crd` 文件夹，包含一个生成的 CRD YAML 文件。其组、名称和版本来源于我们 `operator-sdk init` 时的参数，例如 `domain`、`group`、`version` 和 `kind`。Local News 应用的 CRD 与第 4 章中介绍的类似。但是，`spec` 的 schema 没有进一步定义。它被声明为类型 `object`，并带有 `x-kubernetes-preserve-unknown-fields: true`。这允许我们将 Helm Chart 中可用的所有参数作为 spec 的一部分进行定义。然而，我们也可以定义 Helm Chart 中不存在的参数。这些参数将被忽略。请注意，这是一个生成的 YAML 骨架，你可以并且应该对其进行扩展。也就是说，你可以定义一个更严格的 schema，将 spec 的内容限制为仅你的 Helm Chart 支持的参数。

3.  `config/manager` 文件夹，包含用于控制器管理器的命名空间、Deployment 和 ConfigMap。它管理着 `localnewsapp-controller`，该控制器实现了 `LocalNewsApp` CRD 与我们的 Helm Chart 之间的桥接。它监视描述期望状态的 Custom Resources 以及实际状态（例如，Local News 应用的 Deployments 和 Services）。例如，如果我们更改 Custom Resource，这将触发一次新的 Helm 发布，以使期望状态与实际状态匹配。但它也反向工作。当我们通过更改或删除（例如，Local News 应用的 Deployment）来改变实际状态时，它会立即被回滚或替换。

4.  `config/default` 文件夹，包含默认的 `kustomization.yaml`，作为 Kustomize 的起点。以下信息框提供了更多关于 Kustomize 的信息。

5.  `config/prometheus` 文件夹，包含一个 `ServiceMonitoring` CR，用于通知 Prometheus 监控服务器抓取控制器提供的指标。如果你想使用此功能，需要在 `config/default/kustomization.yaml` 中取消所有带有 `PROMETHEUS` 部分的注释来启用它。Operator 将提供一组关于 Go 运行时性能（是的，Helm Operator 控制器管理器是用 Go 编写的）、reconciliation 统计信息、创建的资源、REST 客户端请求等的标准指标。

6.  `config/samples` 文件夹，包含一个示例 CR，其中包含来自 Helm Chart 的所有可用默认值。这些值从你的 Chart 的 `values.yaml` 复制到了示例 CR 的 `spec` 部分。

7.  `config/rbac` 文件夹，包含用于控制器管理器的各种角色、角色绑定和 ServiceAccount。角色和绑定集合允许控制器管理器管理其 CRD。此外，你还会发现一个通用的编辑器和查看器角色，以及一些更高级的资源，这些资源在我们的示例中将不会使用。

8.  `config/scorecard` 文件夹，用于针对我们的 Operator 运行测试。我们不会深入探讨这个主题。如果你感兴趣，可以阅读 scorecard 文档。

9.  `config/manifests` 文件夹，用于在 Operator 包中生成 manifests 目录。我们将在“高级：Operator Lifecycle Manager – 谁来管理 Operator？”部分详细说明。

10. `watches.yaml` 定义了 Operator 应该监视的资源类型。你可以在其中找到你的 CRD，但你也可以使用 `operator-sdk create api` 命令添加额外的监视。

11. 一个 Dockerfile，用于基于标准的 Helm Operator 镜像为控制器管理器构建容器镜像。它将 `helm-charts` 文件夹和 `watches.yaml` 添加到镜像中。

12. 一个 Makefile，用于构建和推送你的 Operator（或者更确切地说，是控制器管理器）的容器镜像，一旦我们部署 Custom Resources，该控制器管理器将强制达到期望状态。这些 CR 将触发我们 Local News 应用的部署。此外，它还提供了各种部署命令，例如（un）安装 CRD 以及（un）部署控制器管理器。我们将在后续了解其中的许多命令。

13. 一个 PROJECT 文件，包含关于生成的 Operator SDK 项目结构的元数据。

**注意：** Kustomize 是一种无模板的自定义应用配置方式，并直接内置于 `kubectl` CLI 中。你可以通过运行 `kubectl apply -k` 来启用它。`kustomization.yaml` 列出了应该自定义的资源。此外，你可以配置它来生成新资源和转换现有资源，例如，通过修补它们。Operator SDK 利用了 Kustomize，并且它也可以在 ArgoCD 的上下文中使用。

如你所见，Operator SDK 生成了相当多的配置和代码，这让我们在编写 Operator 时能够快速起步。不过，生成的布局仅仅是一个起点。因为它只生成一次（当然，只要你不再重复执行 init 命令），你应该根据需要进行扩展。尽管如此，我们到目前为止生成的代码是完全可用的。那么，让我们来看看如何运行我们的 Operator。



#### 运行我们的 Operator

运行 Operator 最简单的方式是在新项目文件夹内使用 `Makefile`。请确保没有任何程序占用端口 `8080`，因为 Operator 将使用该端口。然后，运行命令 `make -C k8s/operator/localnews-operator-helm install run`。这将使用 Kustomize 构建我们的 CRD 并将其部署到集群中。^(¹⁰⁰) 此外，如有必要，它会下载 `helm-operator` 二进制文件^(¹⁰¹)，将其作为 `bin/helm-operator` 安装到您的项目文件夹中，并使用参数 `run` 启动它。该二进制文件允许我们从项目文件夹在本地运行 Helm Operator。尽管 Operator **并**未运行在您的集群中，而是直接在您的本地机器上运行，但它通过 Kubernetes API 与您的 Kubernetes 集群通信。如果您使用多个集群，这将是通过 `kubectl` 当前设定的集群。输出内容如代码清单 6-2 所示。由于该进程会持续运行直到我们按下 `Ctrl+C`，因此我们可以跟踪日志并观察后续步骤中发生的情况。

```
...
https://customresourcedefinition.apiextensions.k8s.io/localnewsapps.kubdev.apress.com created
/usr/local/bin/helm-operator run
...
{"level":"info","ts":1636412827.636159,"logger":"cmd","msg":"Watch namespaces not configured by environment variable WATCH_NAMESPACE or file. Watching all namespaces.","Namespace":""}
...
代码清单 6-2
从集群外部运行 Operator
```

#### 创建应用程序实例

这相当简单，但为了触发我们 Operator 的逻辑，首先需要按照代码清单 6-3 的定义创建一个自定义资源。为了避免停止正在运行的 Operator 进程，您应该打开一个新的终端，并切换回本书 Git 仓库的根文件夹。^(¹⁰²) 然后，使用 `kubectl apply -f snippets/chapter6/news-sample1.yaml` 命令创建自定义资源。

```
apiVersion: kubdev.apress.com/v1alpha1
kind: LocalNewsApp
metadata:
name: mynewsapp
spec: {}
代码清单 6-3
基本的 LocalNewsApp YAML 文件
```

新资源的创建将触发 Local News 应用程序及其所有组件在 `default` Kubernetes 命名空间中部署。您会看到这个部署由 Helm 控制，它会记录协调事件，如代码清单 6-4 所示。

```
{"level":"info","ts":1639409841.148087,"logger":"helm.controller","msg":"Reconciled release", "namespace":"default", "name":"mynewsapp","apiVersion":"kubdev.apress.com/v1alpha1","kind":"LocalNewsApp","release":"mynewsapp"}
代码清单 6-4
创建 LocalNewsApp 自定义资源后的 Operator 输出
```

让我们通过运行 `helm list` 来查看 Helm 版本，如代码清单 6-5 所示。

```
NAME       NAMESPACE  REVISION  STATUS    CHART     mynewsapp  default    1         deployed  localnews-helm-1.0.0
代码清单 6-5
列出由 Operator 触发的 Helm 版本
```

我们甚至可以通过执行 `kubectl describe LocalNewsApp mynewsapp` 命令检查 CRD 的状态，来查看已部署了哪些资源。结果如代码清单 6-6 所示。一旦 Helm 安装完成且成功，`status` 字段便会随之更新信息。此外，它还显示了已安装的资源。

```
Spec:
Status:
Conditions:
Last Transition Time:  2021-12-13T15:31:14Z
Status:                True
Type:                  Initialized
Last Transition Time:  2021-12-13T15:31:15Z
Reason:                InstallSuccessful
Status:                True
Type:                  Deployed
