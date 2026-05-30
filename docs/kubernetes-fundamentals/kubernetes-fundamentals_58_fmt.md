# 9. Docker 概述与 Kubernetes 最佳实践

前面的章节涵盖了在 Kubernetes 上开发、部署和管理应用程序所需的 Kubernetes 概念的广度。在本章的倒数第二章中，我将向你介绍 Docker 的概况，以及 Docker 和 Kubernetes 的一些最佳实践。

我们将从 Docker 的基础知识开始讨论。你将了解 Docker 作为一个平台及其架构。你将学习什么是 Docker 容器和镜像，并且我们将介绍一些重要的 Docker 文件，例如 `Dockerfile` 和 `.dockerignore` 文件。我们将讨论 Docker 的一个重要概念：层。我们将在介绍关键的 Docker 命令以及 Docker 中的主要技术（如 Docker Desktop、Docker Engine、Docker Build 等）后结束对 Docker 的讨论。

接下来，我们将讨论一些 Docker 开发和安全性方面的最佳实践。

最后，我们将讨论一些 Kubernetes 的最佳实践。

带着这些高层次的期望，让我们开始吧！

## Docker：你需要了解的入门知识

在本节中，我们将开始学习 Docker。与我们详细讨论 Kubernetes 不同，我们不会深入探讨 Docker，而是提供对 Docker 的概述，这应该足以让你入门，并对这项技术有一个基本的了解。

### Docker 基础

在本节中，我们将介绍与 Docker 相关的几个基本概念。

#### Docker 的历史

Docker 项目由 Solomon Hykes 在法国创立，最初是平台即服务公司 dotCloud 内部的一个项目。Docker 于 2013 年在圣克拉拉的 PyCon 大会上首次向技术社区介绍，并在同一个月内开源。

2013 年 Docker 的发布开启了容器化应用开发的革命。

#### Docker 作为一个平台是什么？

官方对 Docker 的定义是：它是一个用于开发、交付和运行应用程序的开放平台。作为一个平台，Docker 提供了构建、部署、运行、更新和管理容器所需的一切。你可以使用 Docker 进行以下操作：

-   在所有环境中快速、一致地交付应用程序

-   响应式地部署和扩展应用程序

-   在相同的物理/虚拟服务器上运行更多的工作负载

Docker Inc. 是一家美国科技公司，销售 Docker 的商业版本。Docker 是一个开源项目，Docker Inc. 以及许多其他个人和组织都为其做出贡献。

#### 你能解释一下 Docker 的技术架构吗？

Docker 基于客户端-服务器架构。回想一下，客户端-服务器架构是一种分布式计算模型，其中服务器提供服务，客户端通过向服务器发出请求来消费这些服务。

图 9-1 展示了 Docker 架构，正如你所见，Docker 架构中有三个主要组件：Docker 客户端、Docker 主机和 Docker 注册表。Docker 客户端和 Docker 主机（或 Docker 服务器或 Docker 守护进程）可以运行在同一台服务器上，也可以运行在不同的服务器上。Docker 客户端连接到 Docker 主机，并发出命令来构建、部署、运行、更新和管理容器。Docker 客户端可以是任何运行 Docker 的系统。Docker Compose 是另一种类型的 Docker 客户端。Docker 主机（更准确地说，是 Docker 守护进程）负责构建、运行和分发容器等繁重工作。Docker 注册表是所有 Docker 镜像的中央仓库，Docker 主机连接到 Docker 注册表以拉取容器请求的 Docker 镜像。

![](img/606829_1_En_9_Fig1_HTML.jpg)

Docker 架构的框图。Docker 客户端的 `docker run`、`build` 和 `pull` 映射到 Docker 守护进程，然后是 Docker 主机的镜像和容器。Docker 守护进程映射到 Docker 注册表的镜像。

图 9-1：Docker 架构

进一步分解 Docker 架构，Docker 有五个主要组件：Docker 守护进程、Docker 客户端、Docker 桌面、Docker 注册表和 Docker 对象。

##### Docker 守护进程

Docker 守护进程（技术上称为 `dockerd`）是一个后台进程，负责构建、运行和分发 Docker 容器。Docker 守护进程管理镜像、容器、卷和网络等 Docker 对象。

Docker 客户端使用 REST API、通过网络接口或 Unix 套接字与 Docker 守护进程通信。

##### Docker 客户端

Docker 客户端（技术上称为 `docker`）由最终用户用来连接 Docker 守护进程。当你使用 `docker build` 或 `docker image` 等 Docker 命令时，Docker 客户端（`docker`）会将这些命令发送给 Docker 守护进程（`dockerd`）。

##### Docker Desktop

Docker Desktop 是一个带有图形用户界面（GUI）的应用程序，使你能够构建、运行和分发容器化应用程序。Docker Desktop 为你提供了一种简便的方式来执行所有也可以通过 Docker 客户端完成的操作。

### Docker 注册表

Docker 注册表用于存储 Docker 镜像。Docker 注册表可以是公共注册表或私有注册表。Docker Hub 是最流行的公共 Docker 注册表。默认情况下，Docker 守护进程始终在 Docker Hub 上查找镜像。出于安全考虑，大多数公司使用私有注册表来管理 Docker 镜像。

当 Docker 客户端向 Docker 守护进程发出诸如 `docker pull` 之类的命令时，Docker 守护进程会查看已配置的 Docker 注册表以查找指定的镜像。`docker push` 命令会将新创建的镜像推送到已配置的 Docker 注册表中。

### Docker 对象

在使用 Docker 时，你实际上是在操作某一种 Docker 对象。从高层次来看，Docker 对象的分类如图 9-2 所示。

![](img/606829_1_En_9_Fig2_HTML.jpg)

Docker 对象的流程图，分为镜像、容器、网络和存储。网络之后是桥接覆盖。存储之后是卷和绑定挂载。

图 9-2  

Docker 对象层次结构

#### Docker 的底层编程语言是什么？

Go 编程语言是 Docker 的底层编程语言。

最初，Docker 使用 LXC 作为其执行环境，但一年后，随着 Docker v0.9 的发布，Docker 创建了自己的组件 `libcontainer` 作为执行环境，而 `libcontainer` 是用 Go 编程语言编写的。

Docker 还使用一种称为*命名空间*的技术来隔离单个集群内的资源组。命名空间允许在集群内创建虚拟集群。

#### Docker 的主要特性有哪些？

隔离是 Docker 的核心主题，其所有特性都围绕这一点构建。以下是 Docker 的一些主要特性：

- **资源隔离**：每个容器获得自己的一份系统资源，如 CPU 和内存。

- **网络隔离**：每个容器在自己的网络命名空间中运行，拥有自己的虚拟接口和 IP 地址。

- **文件系统隔离**：每个容器拥有自己独立的根文件系统来运行进程。

- **写时复制**：为隔离而创建的根文件系统是使用写时复制技术创建的，因此部署速度非常快，并且消耗更少的内存和磁盘空间。

- **变更管理**：对容器文件系统所做的任何更改都可以保存为一个新镜像，然后用于创建其他容器。

这些特性大多归功于 Linux 内核的 `cgroup` 特性。

#### 什么是 Docker 容器？它有哪些优势？

容器是容器镜像的一个运行实例，而容器镜像是一个即用型软件包，包含运行应用程序所需的一切：应用程序的代码、所有依赖库和运行时。整个容器化概念及其相关技术（如 Docker、Kubernetes 等）都是基于容器的。

简而言之，容器是自包含的软件单元，可以在任何平台上传输，因为它们在进程级别上是隔离的。

图 9-3 展示了一个使用 Docker 容器化的应用程序堆栈。这里，应用 1 到 5 不过是运行在 Docker 运行时之上的五个 Docker 容器，从而使容器成为平台无关的。

![](img/606829_1_En_9_Fig3_HTML.jpg)

基于 Docker 的容器化应用程序的框图。从 1 到 5 的 Docker 应用程序位于 Docker 运行时的顶部。运行时位于主机操作系统之上，而主机操作系统则位于基础设施之上。

图 9-3  

基于 Docker 的容器化应用程序

容器提供了许多优势；以下是几个关键优势：

- **跨硬件的可移植性**：容器是可移植的，因为它们不依赖于底层硬件或操作系统。容器依赖于容器运行时，只要容器运行时能在其上运行，容器就可以在任何硬件或操作系统上运行。

- **轻量级且开销极小**：容器非常轻量级，因为它们共享服务器操作系统的内核，这消除了将每个应用程序与操作系统链接的需要。容器仅打包运行应用程序所需的库和依赖项，这大大减小了容器的大小。

- **快速应用部署**：由于容器轻量级且可移植，它们可以非常快速地部署。

- **敏捷和 CI/CD 管道的最佳选择**：由于容器支持快速应用部署，它们非常适合 CI/CD 管道。敏捷和 CI/CD 管道的主要目的是促进频繁的应用程序发布，缩短上市时间。

- **可扩展性**：由于容器轻量级，它们可以快速创建和销毁，这使得它们具有很高的可扩展性。容器可以通过两种方式进行扩展：垂直扩展和水平扩展。垂直扩展意味着增加现有容器的资源限制。水平扩展意味着创建更多具有相同规格的容器。通常，水平扩展被认为优于垂直扩展。容器同时支持垂直和水平扩展。

- **微服务架构的支柱**：微服务架构的核心是将应用程序拆分为更小的服务，而运行每个服务的最佳方式是使用容器，因为容器支持快速部署和可扩展性。

- **共享性**：容器的一个显著特点是它们可以被共享。通过使用远程仓库，你可以与他人共享你的容器。

### 什么是 Dockerfile？

`Dockerfile` 是一个包含用于构建镜像的代码指令的文件。Docker 根据 `dockerfile` 中存在的指令构建镜像。

`dockerfile` 的格式很简单。

```
# 注释
INSTRUCTION 参数
```

此处，`INSTRUCTION`（也称为命令）不一定需要大写，但为了更好的可读性，应始终将指令/命令大写。

指令按照它们在 `Dockerfile` 中定义的相同顺序执行。`Dockerfile` 中的第一条指令必须是 `FROM` 指令，它指定了构建此镜像所基于的基础镜像。

在 `Dockerfile` 中，如果一行以 `#` 字符开头，则该行被视为注释。例如，当执行清单 9-1 中的 `Dockerfile` 时，所有注释行都将被移除，只有四条指令被执行。

```
FROM ubuntu:10.0.1
# 更新镜像的元数据
LABEL org.hagrawal7777.image.authors="query@h7.com"
# 删除 tmp 目录
RUN rm -r $HOME/tmp
# 在容器内运行的命令
CMD python /apps/ha.py
清单 9-1
一个 Dockerfile 示例
```

但是，如果 `#` 字符放在行的其他位置，则它会被视为参数。例如，第二行中的 `#` 不会被视为注释。

```
# 注释演示
RUN echo 'this is to demonstrate # in comments'
```