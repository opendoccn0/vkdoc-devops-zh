# 1. 现代 IT 基础设施与 Hello App

信息技术基础设施年复一年地发展，速度比以往任何时候都快。遵循摩尔定律，服务器变得越来越强大，能够在几分之一秒内执行更多操作。同样，网络基础设施的发展也比以往任何时候都快。

IT 基础设施是成功企业的支柱。公司通过强大的工具高效管理其 IT 资产，从而节省时间。成功的秘诀在于 IT 开发和运维团队之间的整体协作。自动化、加速、创新，这是后疫情时代每个企业的口号。

Kubernetes 和 Ansible 是基础设施即代码（`IaC`）平台，它们管理着大量服务，并迅速做出关键决策。



## 现代 IT 基础设施（DevOps 与 IaC）

全球所有 IT 部门都面临着高效交付顶级客户 IT 服务的挑战。同样，从基础设施中获取最大价值（投资回报）也至关重要。需要明确的是，IT 基础设施指的是整个数据中心：服务器、网络设备、布线、存储等等。每一位优秀的系统管理员都知道，基础设施这一整体拼图中的每一块都至关重要。传统上，大型组织中的基础设施团队或小型组织中的系统管理员承担着手动管理 IT 基础设施的重任，以便为内外部利益相关者提供最佳服务。大型组织通常运营着多个本地数据中心和云服务提供商。

在这种传统基础设施中部署应用程序，需要结合操作系统和底层系统库，如图 1-1 所示。

![](img/541143_1_En_1_Fig1_HTML.png)

传统部署示意图。顶部横向排列三个应用栏，下方依次堆叠库、操作系统和硬件栏。

**图 1-1** 传统部署

这种架构的主要缺点是应用程序与底层操作系统和系统库紧密耦合。有时为了更新一个应用程序，就必须升级底层操作系统；或者根本无法升级，因为另一个应用程序使用了不同版本的共享库。

基础设施团队的工作包括：安装和更新软件的完整生命周期、更改配置以及管理服务器、虚拟机和节点上的服务。所提供的服务质量可以通过关键指标来衡量。

你们中的一些人可能熟悉关键指标，这些指标揭示了软件或硬件的正常运行时间。正常运行时间衡量的是服务可供用户交互的时间百分比。100% 的正常运行时间意味着服务始终可用。不幸的是，这是一种不切实际的情况，因为软件和硬件故障在现实中会对此产生负面影响。客户随后会体验到较低的服务质量。你可以将这种分析应用于任何 Web 服务、API 服务、网站、Web 应用程序、硬件、服务器、网络设备或云服务提供商。一些企业还会在合同中规定与低正常运行时间绩效相关的罚金或保险。

出于所有这些原因，提升基础设施的性能以满足业务需求或在市场竞争中取得优势至关重要。

现代处理器芯片集成了虚拟化技术，能够实现资源拆分以满足日益增长的需求。静态资源分区技术（如 VMware vSphere）使许多组织能够在一套硬件设备上运行多个操作系统。利用虚拟化、资源分区、Linux `cgroup` 技术和 Linux 容器（LXC）来运行各种操作系统的能力，将虚拟机作为资源分配的基础组件。见图 1-2。

![](img/541143_1_En_1_Fig2_HTML.png)

虚拟化部署示意图。顶部包含 3 台虚拟机，之后依次是容器运行时、操作系统和硬件。每台虚拟机包含 1 到 2 个应用、库以及一个操作系统。

**图 1-2** 虚拟化部署

像 VMware vSphere、Xen 等知名公司因此业务蓬勃发展。云服务提供商如亚马逊云服务（AWS）、Azure 云和谷歌云平台（GCP）也受益于虚拟化的兴起。它们广受欢迎的产品分别称为 Amazon EC2、Azure 虚拟机和 Google Compute Engine。

虚拟机最显著的缺点如下：

- CPU 和 RAM 等资源的静态分配
- IT 基础设施团队需要管理的资源增多
- 需要维护多个操作系统（宿主机和客户机）及由此产生的开销
- 存在单一硬件故障点（可通过集群高级功能和 Veeam 备份套件缓解）



## 转向容器

由于存在上述缺点，越来越多的组织开始采用多云（多个云供应商）或混合云（数据中心与一个或多个云供应商）策略，以便为其客户提供更好的服务。他们可以避免单一供应商出现故障。容器使企业能够灵活地在本地、私有云和公有云提供商之间进行选择，或者基于通用标准（SLA、服务质量和成本）混合使用所有这些基础设施技术。微服务软件架构设计模式确保了应用程序的可移植性，在该模式中，应用程序被分解为相互独立的最小组件。参见图 1-3。

![](img/541143_1_En_1_Fig3_HTML.png)

容器部署示意图。顶部包含 3 个容器，下方依次是容器运行时、操作系统和硬件。每个容器都包含一个带有库的应用程序。

图 1-3

容器部署

为了在最短的时间内交付最大的价值，IT 工程师需要比裸机或虚拟机更强大的工具。如图 1-3 所示，在容器中部署应用程序完全独立于底层操作系统。

Docker 公司由 Kamel Founadi、Solomon Hykes 和 Sebastien Pah 于 2011 年创立，此前他们于 2010 年夏季参加了 Y Combinator。Docker 于 2013 年在圣克拉拉举行的 PyCon 大会上首次公开亮相。Docker 规定了容器镜像的构建方式、镜像的加载和运行方式。Docker 创建了一套平台即服务（PaaS）产品，这些产品利用操作系统级虚拟化来交付容器，例如命令行 Docker 实用程序。

Podman 是 Docker 的一个开源替代品（其全称是 POD Manager）。它的主要优点是你不需要像 Docker 那样在机器上运行一个服务；Podman 是“无守护进程”的。其命令语法与 Docker 非常相似。如果你担心应用程序的安全性，或者计划使用 Kubernetes，那么 Podman 是一个更好的选择。本书使用 Docker，因为它在 IT 行业更知名、更普及。但对于大多数以 Docker 为前缀的命令，你可以将`docker`替换为`podman`，并获得相同的结果。

容器的模板代码被称为`Dockerfile`，它允许你构建容器的二进制版本，即`image`。一个更与技术无关的`Dockerfile`替代方案是由 Linux 基金会旗下的开放容器倡议（OCI）推出的`Containerfile`。两者都是配置文件，可以自动执行创建容器镜像的步骤。OCI 致力于推广容器格式和运行时方面的开放行业标准。OCI 发布了三项规范：运行时规范（`runtime-spec`）、镜像规范（`image-spec`）和分发规范（`distribution-spec`）。Dockerfile 和 Containerfile 使用系统工具、系统库、代码、运行时和设置的组合来指定应用程序的运行方式。单个镜像可以在本地 Docker 或 Kubernetes 集群中按需多次运行。

![](img/541143_1_En_1_Fig4_HTML.png)

流程图展示了容器生命周期。Docker 文件和容器文件构建出镜像，该镜像存储在容器注册表中并在容器上运行。容器注册表包含多个镜像。

图 1-4

容器生命周期

构建完成后，容器镜像会存储在容器注册表（Container Registry）中（参见图 1-4）。首个容器注册表是 Docker Hub，但如今市场上已有许多容器注册表。我首先想到的替代品是红帽的 Quay。容器镜像内部附有元数据进行存储，这使得 Kubernetes 集群可以轻松地在其中搜索并找到它们。

你可以在容器注册表中维护容器的多个版本。你还可以将镜像组织到与开发（DEV）、系统集成测试（SIT）、用户验收测试（UAT）和生产（PROD）DevOps 原则相匹配的标签和分支中。

标签只是为镜像的特定版本添加一个标记，方便用户查找。

如果你需要管理多个容器，则必须使用 Docker Compose 工具，该工具用于定义和运行多容器 Docker 应用程序。

现代商业应用程序通常需要以下一项或多项特性：

-   高可用性
-   多云兼容性
-   多层存储
-   弹性/自动伸缩
-   自愈能力
-   安全设计（DevSecOps）

容器对于运维管理员的工作流程非常有用。通常，管理存储、网络和配置会更加容易；容器有助于提高开发人员的灵活性和生产力。

容器由 Docker 率先引入，是一种在不包含底层操作系统的情况下交付应用程序和所需库的标准方式。这样，你可以快速迁移到另一台机器，或者将应用从开发环境提升到生产环境。

以下是使用容器的优势：

-   它们是**将应用程序和库打包成单个对象（即容器）的标准方式。**
-   它们的启动速度**远快于使用虚拟机。**
-   它们**易于扩展。**
-   它们**具有可移植性**，因为你可以将其托管在任何位置。
-   它们**支持微服务。**

在虚拟机中运行容器是可能的，但需要额外的工作来手动维护虚拟机中宿主机和客户容器的操作系统。这虽然可行，但并非最优方案。

像 Kubernetes 这样的编排工具可以让你轻松地大规模管理容器。

全球范围内，以开发者为中心的 DevOps 和 DevSecOps 方法论趋势正在交付应用即服务、微服务和无服务器应用程序。这些趋势正在加速发展。在此场景下，由持续集成和持续交付（CI/CD）工具集创建的容器经过质量保证测试，并以前所未有的速度提升到生产环境中。此外，也常常会用到 Apache Mesos 和 Docker Swarm 技术。

## Red Hat Ansible

Ansible 是领先的开源基础设施自动化技术。全球的基础设施团队和系统管理员意识到，他们需要一种更好的方法来扩展其系统管理脚本，以跟上业务需求。托管的 Web 应用程序增加了复杂性，也带来了电子邮件流量和操作系统新版本发布的挑战。当目标设备数量增长时，手动操作变得难以为继。像 Ansible 这样基于 API 的服务器管理和配置管理工具有助于让一切变得易于管理。

Ansible 的主要用例包括：

-   资源调配
-   配置管理
-   应用程序部署

Red Hat Inc.（自 2019 年起成为 IBM 的一部分）正领导着 Ansible 项目在全球范围内的开发，确保了代码的开源质量。

Ansible 平台适用于种类繁多的现代操作系统，并且只需要在 Linux 目标节点上具备 OpenSSH 连接和 Python 解释器。它通过不同的连接技术支持广泛的操作系统。例如，你可以对 Windows 目标节点使用 WinRM，对网络设备使用网络 API。

它的学习曲线非常陡峭。你将在第 2 章中亲身体验这一点，届时你将学习所有关于 Ansible 编程语言的知识。

红帽每年还会组织全球性的 AnsibleFest 大会（通常在十月底），旨在向人们普及 Ansible 知识，并分享新特性和成功案例。



## 云原生计算基金会

在应用容器化的早期阶段，像 `Docker` 和 `Podman` 这样的运行时系统对手动部署和测试应用非常有用。

然而，当工作负载增加且管理故障转移变得至关重要时，世界需要一种更自动化的方式来应对这种情况。

`Kubernetes`（也称为 `K8s`）是编排和管理容器工作负载的最佳方式。`Kubernetes` 负责部署、扩缩和管理容器应用。它是开源的，并且完全自动化。

`Kubernetes` 每年发布多个版本；目前，每年发布三个版本。

虽然 `Docker` 专注于单个容器镜像如何创建、加载和运行，但 `Kubernetes` 是一种调度和管理大量容器的方式。

你可以将容器部署到 `Kubernetes` 中，以大规模地生产应用。你还可以无缝地大规模迁移容器和应用。与 `Docker` 和 `Podman` 类似，你可以在 `Kubernetes` 中运行你的容器。`Kubernetes` 可以在任何地方运行——本地部署、私有数据中心、公有云，甚至在最新的微型 `Raspberry Pi` 设备这样的嵌入式硬件上。`Kubernetes` 支持多种处理器架构和现代操作系统。

在 `Kubernetes` 中更新、升级和管理相对容易，并且能为你的组织保障安全。

云原生计算基金会（`CNCF`）主导着 `Kubernetes` 项目的发展，提供了供应商中立的愿景。`CNCF` 是 Linux 基金会的一部分。`CNCF` 还组织社区活动，包括 `KubeCon` 和 `CloudNativeCon`，你可以在那里与专家会面并分享故事。

最鼓舞人心的客户案例来自诸如 `BlackRock`、`Netflix`、`Zalando`、`Uber`、`The New York Times`、`ING`、`Squarespace`、`BlaBlaCar`、`Huawei`、`Amadeus`、`PNC Bank`、`Seagate`、`Verizon Media` 等众多创新领导者。

在 `Kubernetes` 中，一个集群至少由一个 `Kubernetes` 主节点组成；许多 `Kubernetes` 工作机器被称为节点。集群对于 `Kubernetes` 来说至关重要：所有容器化的工作负载和服务都在集群内运行。

### Kubernetes 支持

`Kubernetes` 依赖于一个活跃的社区、外部专家和咨询服务。`Kubernetes` 官方采用自支持模式，但更 多 私 有 组 织 提 供 支 持 和 定 制 化 服 务。

`Canonical`，即领导 `Ubuntu` 项目的组织，提供对 `Kubeadm`、`MicroK8s` 和 `Charmed Kubernetes` 的支持，这些可以运行在 `VMWare`、`OpenStack`、裸金属、`AWS`、`Azure`、`Google`、`Oracle Cloud`、`IBM Cloud` 和 `Rackspace` 之上。

### Kubernetes 发行版：OpenShift、Rancher、EKS、AKS 和 GCP

目前有几种 `Kubernetes` 分发选项。它们都集成了核心的 `Kubernetes` 功能，但在包含的模块和管理软件上有所不同。`Kubernetes` 是开发商业产品和云服务的主要框架。

> **注：** 本书侧重于普遍可用的 `Kubernetes`，而大部分代码同样适用于某些云原生的 `Kubernetes` 服务。

#### Red Hat 的 OpenShift

`OpenShift 容器平台`（`OCP`）是 `Red Hat` 多云战略的关键产品。由于其易于安装和维护，它在市场上越来越受欢迎。`Red Hat` 将核心的 `Kubernetes` 体验与一系列有价值的实用工具打包在一起，以简化新用户的入门流程。`OpenShift 容器平台` 需要使用 `OpenShift` 订阅，其中包含 `Red Hat` 支持。因此，它只支持底层的 `Red Hat` 操作系统，即 `Red Hat Enterprise Linux`（`RHEL`）和 `Red Hat CoreOS`（已停止维护）。

`Red Hat` 拥有强大的云提供商合作伙伴关系，可提供完全托管的 `OpenShift` 服务，相关产品包括 `Red Hat OpenShift Service on AWS`（`ROSA`）、`Azure Red Hat OpenShift` 和 `Red Hat OpenShift on Google Cloud Marketplace`。

`OpenShift` 与 `Kubernetes` 的主要区别在于 `OpenShift`：

- 需要付费订阅
- 操作系统支持有限（`Red Hat Enterprise Linux`（`RHEL`）和 `Red Hat CoreOS`）
- 使用 `oc` 命令行工具代替 `kubectl`
- 比默认的 `Kubernetes` 有更严格的安全策略
- 禁止以 `root` 身份运行容器
- 使用基于角色的访问控制（`RBAC`）安全机制
- 使用路由对象代替基于 `HAproxy` 的 `Kubernetes` `Ingress`
- 使用 `ImageStreams` 管理容器镜像
- 使用 `OpenShift` 项目替代 `Kubernetes` 命名空间

`OpenShift` 使用 `Helm` 作为软件包管理器，这简化了向 `OpenShift 容器平台` 集群打包和部署应用及服务的过程。`OpenShift` 主要使用 `Kubernetes` 运算符；然而，`Helm` 在许多 `Kubernetes` 应用中也非常流行。对于 `Kubernetes` 原生应用，考虑改用 `Kubernetes Operator`，因为 `Operator` 会持续检查应用的状态，并确定应用是否正在按照软件开发人员定义的配置运行。

`Red Hat OpenShift Local`（前身为 `Red Hat CodeReady Containers`）是在你的台式机或笔记本电脑上快速拉起一个用于开发的 `OpenShift` 集群的最快方式。这个过程只需几分钟。它支持 `Linux`（x86）、`Windows`（x86）和 `macOS`，包括 `Intel` 和 `Apple Silicon`（M1 和 M2 处理器）。它是一个简化版本，依赖于一个虚拟机（约 20GB）来在本地设置、运行、测试和模拟云开发环境。它使用 `crc` 命令行工具来拉起一个包含 `API` 和 Web 界面的完整实验环境。最新的 2.10 版本要求四个物理 CPU 核心、9 GB 空闲内存和 35 GB 存储空间。

`Red Hat` 还发布了一个名为 `OKD` 的 `OpenShift` 开源版本。它是免费使用的，包含了商业产品的大部分功能，但不提供支持。

#### 公有云中的 Kubernetes

许多云提供商构建了自己的容器编排和管理产品。最流行的云原生服务如下：

- `Amazon Web Services`（`AWS`）的 `Amazon Elastic Container Service`（`Amazon ECS`）
- `Google Cloud Platform`（`GCP`）的 `Google Container Engine`（`GKE`）
- `Microsoft Azure` 的 `Azure Container Service`
- `IBM Cloud` 的 `IBM Bluemix Cloud Kubernetes Container Service`
- `Oracle Cloud` 的 `Oracle Container Cloud Service`（`OCCS`）
- `Alibaba Cloud Container Registry`

IT 行业中还有更多的服务，但我认为这些是当今市场的主要参与者。更多详情请参见第 7 章。

#### Amazon EKS

`Amazon Elastic Kubernetes Service`（`Amazon EKS`）是 `Amazon Web Services`（`AWS`）的一项服务。它增加了用于处理 `EKS` 集群的 `eksctl` 命令行工具，并在底层使用 `kubectl` 命令。

`Amazon` 还提供 `Amazon Elastic Container Registry`（`Amazon ECR`），这是一个由 `AWS` 管理的容器镜像注册表服务，支持跨区域且完全集成在 `AWS` 生态系统中。`IAM` 策略中指定的用户或 `Amazon EC2` 实例可以访问 `ECR` 容器仓库和镜像。`Amazon ECR` 管理由 `Docker` 和 `Open Container Initiative`（`OCI`）镜像及制品组成的私有镜像仓库。`Amazon Linux` 容器镜像已经可以在 `ECR` 中使用，它们使用了与 `Amazon Linux AMI` 相同的软件组件构建，适用于 `Amazon EC2` 中的应用。更多详情请参见第 7 章。



## 容器与 Pod

*容器*是交付软件的独立单元。但现实世界更为复杂；有时你需要多个容器才能提供完整的解决方案。

一个 *Pod* 包含：

*   一组共享存储和网络资源的一个或多个容器
*   一份关于如何运行这些容器的规范

其名称源于鲸鱼群被称为“*pod*”这一事实。Pod 实现了微服务部署。其优势在于它们是松散耦合的，并且执行过程自主且独立。

Pod 是 Kubernetes 中最小的可部署对象。Pod 内的内容被共同部署、共同调度，并在共享上下文中运行。最佳实践是，仅将针对特定应用任务或功能而紧密耦合的容器放入同一个 Pod 中。

除了容器之外，一个 Pod 还可能包含一个在 Pod 启动期间运行的 `init` 容器。

> **注意：** 如果您的集群启用了此功能，则可以出于调试目的注入临时 `container`。

## 创建 Hello 应用

“Hello”应用是“Hello world”消息在容器中的一个简单实现，它会在屏幕上打印文本消息 `"Hello world"` 并终止执行。

首先，需要定义一个 Dockerfile。您可以将 Dockerfile 重命名为 Containerfile 以完全符合 OCI 规范。此简单任务要求您在 Dockerfile 中执行 UNIX 命令 `echo`。在执行该命令之前，您需要添加一些代码行来指示 Docker（或 Podman）有关系统要求、一些元数据，最后是待执行的命令。

清单 1-1 中的简单示例显示了使用 shell `echo` 命令在屏幕上打印 Hello World 文本的完整 Dockerfile。

```
#A simple Docker container image.
FROM busybox
LABEL org.opencontainers.image.title="Hello World image"
LABEL maintainer="Luca Berton"
#Run a command
CMD echo "Hello World"
Listing 1-1
A simple Dockerfile
```

每行以 `#`（井号/英镑符号/话题标签）开头的行都被视为注释，因此会被程序忽略。这对于文档记录或共享开发者信息很有用。

`FROM` 指令告诉 Docker，您希望使用另一个镜像作为起点来开始构建新镜像，在此示例中即使用 `busybox` 镜像。

BusyBox 在许多嵌入式 Linux 系统中是一个极为流行的工具。在约 5 MB 的磁盘存储空间内，BusyBox 将许多常见 UNIX 实用工具的微小版本打包成一个单一的小型可执行文件。它提供了最常用的 UNIX 实用工具的基本功能。现代 Linux 发行版使用打包在 GNU fileutils、shellutils 等中的 GNU 全功能替代工具。BusyBox 中的实用工具通常比其全功能的 GNU 替代品选项更少。尽管体积受限，但其包含的选项提供了预期的功能，并且在行为上与对应的 GNU 工具非常相似。这就是为什么 BusyBox 如此知名并广泛应用于嵌入式领域之外的原因。

`LABEL` 指令向镜像添加元数据。这些元数据使容器镜像仓库能够搜索和组织镜像。`LABEL` 指令可以有多个，并遵循 `key=value` 格式，其中 `key` 是参数名称，`value` 是关联的值。

`CMD` 指令告诉 Docker，其后跟随的是一个 shell 命令，并且是容器启动时要运行的进程。

这是一个非常简约的 Dockerfile；虽然还有更多可用的指令，但这些是最基本的。

### Linux 基础镜像

容器镜像仓库中有大量可用于您应用开发的基础镜像，您可以在 `FROM` 指令中使用它们。从一个现有镜像派生新镜像实际上是重用代码并从原始镜像维护者处获取安全更新的最佳方式。您无需重新发明轮子！

### Fedora Linux

假设您想使用 Fedora 或 Ubuntu 镜像作为基础镜像。

对于 Fedora Linux 发行版，您可以指定以下内容：

```
FROM fedora:latest
```

通过这种方式，您选择了 Fedora Linux 发行版的最新版本。在我撰写本书时，最新版本是 Fedora 37。根据当前的发布周期，最新版本通常每六个月更新一次。这就像是一个滚动发布的指针。

```
FROM fedora:37
```

您选择了特定的 Fedora 版本发布，此处是 `37`。

```
FROM fedora:rawhide
```

这样，您就选择了 `rawhide` 发布通道，该通道适用于开发者，有时不稳定，并且更新非常频繁。只有了解自己在做什么的用户才应选择此通道。

### Ubuntu Linux

许多流行的 Linux 发行版都可以作为容器使用。Ubuntu Linux 发行版也提供了容器镜像。

Ubuntu Linux 发行版在 Docker 仓库中可用：

```
FROM ubuntu:latest
```

通过这种方式，您选择了 Ubuntu Linux 发行版的最新 LTS 版本。在我写这本书时，最新版本是 Ubuntu 22.04.1 LTS Jammy Jellyfish，于 2022 年 8 月 10 日发布。这是一个具有长期支持的 LTS 版本，这意味着五年免费的安全和维护更新，保证支持到 2027 年 4 月。请注意，`latest` 标签始终指向最新版本，因此根据当前的发布周期，它每六个月更新一次。这就像是一个滚动的发布指针。

```
FROM ubuntu:22.04
```
或者
```
FROM ubuntu:jammy
```

您可以使用版本号或名称指定特定的 Ubuntu 版本。具体来说，版本号是 22.04，名称是 `jammy`，指代 Jammy Jellyfish 版本名称。

```
FROM ubuntu:rolling
```

您可以使用 `rolling` 关键字指定“滚动发布”，即最新的可用版本。目前，我撰写本书时指的是 22.10 版本，名称为 Kinetic Kudu，发布日期为 2022 年 10 月 21 日。请注意，滚动发布仅支持九个月，到 2023 年 7 月为止。

### Alpine Linux

另一个流行的作为容器基础镜像的 Linux 发行版是 Alpine Linux。Alpine Linux 是一个面向安全的轻量级 Linux 发行版，它基于不同于常规 GNU `libc` 和 BusyBox 的另一种系统 `libc` 版本—— `musl`。它以其非常小的体积和缩小的攻击面而闻名。该镜像大小约为 5 MB，并可通过 Alpine Package Keeper (`apk`) 包管理器访问 Alpine 软件包仓库。



### 企业级 Linux 镜像

企业版 Linux 也提供容器形式。它们功能强大，尤其适用于在其上开发解决方案的合作伙伴和系统集成商。

红帽公司于 2019 年 5 月率先为红帽企业 Linux (`RHEL`) 7 和 8 版本推出了红帽通用基础镜像 (`UBI`)。2022 年 5 月发布的`RHEL 9`也提供了通用基础镜像 (`UBI`)。`UBI`是 Linux 操作系统用户空间的一个轻量级版本，精简到最基本的核心组件，并通过官方发布渠道进行分发。

`UBI`被设计为云和 Web 应用用例的基础。这些镜像可通过红帽容器注册表在[`https://catalog.redhat.com/`](https://catalog.redhat.com/)获取。

`UBI`经过了开放容器倡议 (`OCI`)合规性、性能和安全性测试。`UBI`也可自由重新分发，并部署在非红帽平台上。许多红帽合作伙伴基于`UBI`分发解决方案，并将其作为新镜像进行分发。

红帽通用基础镜像为每个已发布的操作系统版本提供四种大小：标准版、精简版、微服务版和多服务版，适用于 AMD64 和 Intel 64 (`amd64`)、ARM (`arm64`)、Power (`ppcle64`)以及 IBM zSeries (`s390x`)处理器架构。

- 标准`ubi`UBI 镜像（压缩后约 76 MB）是通用型镜像，专为在 RHEL 上运行的每个应用程序设计，包含标准 YUM 或 DNF 包管理器、OpenSSL 加密堆栈以及基本的操作系统工具（`tar`、`gzip`、`vi`等）。
- 多服务`ubi-init`UBI 镜像（压缩后约 80 MB）基于标准 (`ubi`) UBI 构建，并包含`systemd`初始化系统服务，对于构建在其上部署服务的镜像非常有用。例如，Web 应用程序或文件服务器。
- 精简版`ubi-minimal`UBI 镜像（压缩后约 38 MB）是非常精简的镜像，占用空间极小；它们使用`microdnf`包管理器（一个基本的包管理器，用于安装、更新和移除可通过模块扩展的包）。
- 微服务版`ubi-micro`UBI 镜像（压缩后约 11 MB）是尽可能小的 UBI 镜像，没有包管理器及其所有依赖项，为高监管和安全性环境减少了容器镜像的攻击面。`UBI micro`于 2021 年 6 月推出。

其他有用的红帽通用基础镜像包括：

- 语言运行时镜像（`nodejs`、`ruby`、`python`、`php`、`perl`等）
- 一个包含最常见应用程序包的仓库

还有其他企业级 Linux 发行版可作为容器镜像使用。

自 2022 年 8 月起，SUSE Linux Enterprise Server 基础容器镜像 (`BCI`)可通过 SUSE 容器注册表 ([`https://registry.suse.com`](https://registry.suse.com/)) 获取，其镜像适用于 AMD64 和 Intel 64 (`x86_64`)、ARM (`aarch64`)、Power (`ppcle64`)以及 IBM zSeries (`s390x`)处理器架构。

目前，有以下五种 SUSE 企业 Linux `BCI`可用：

- 基础版`bci-base`（压缩后约 47 MB）：SUSE Linux Enterprise 通用镜像，包含`zypper`和最少的包集
- 初始化版`bci-init`（压缩后约 58MB）：类似于`bci-base`，但附带用于管理服务的`systemd`服务管理器
- 精简版`bci-minimal`（压缩后约 15 MB）：用于仅包含 RPM 包的部署容器，需手动解析包依赖关系
- 微服务版`bci-micro`（压缩后约 10 MB）：用于无包管理器的静态二进制部署
- BusyBox 版`bci-busybox`（压缩后约 5 MB）：提供由 BusyBox 项目提供的 UNIX coreutils 工具，而非 GNU coreutils，以减小体积

其他企业级 Linux 发行版镜像包括：

- Rocky Linux 镜像`rockylinux`标签为`8`、`8-minimal`、`9`、`9-slim`
- Oracle Linux 镜像`oraclelinux`标签为`7`、`7-slim`、`8`、`8-slim`、`9`、`9-slim`

### 容器安全

容器镜像由软件创建，这些软件可能受到可能危害您组织的安全漏洞影响。使用维护良好的镜像的优势在于，创建者会通过漏洞的静态分析来持续监控镜像的安全性，并在必要时发布新版本。一些突然出现的有影响力的安全威胁示例包括 Log4Shell (CVE-2021-44228)、Heartbleed (CVE-2014-0160) 和 Shellshock (CVE-2014-6271)。

一旦您创建了容器镜像，您就可以使用漏洞分析引擎逐层检查镜像，以发现已知的安全缺陷。大多数容器注册表都集成了一些容器镜像静态分析工具。

- 自 2023 年 2 月 27 日起，Docker Hub 漏洞扫描由 Docker 原生驱动，而非第三方。
- Red Hat Quay 使用开源的 Clair 安全框架。

这些工具扫描每个容器镜像层，并通知您可能构成威胁的漏洞。它们使用流行的互联网威胁数据库来搜索安全模式：NIST 通用漏洞与暴露数据库 (`CVE`)、红帽安全公告 (`RHSB`)、Ubuntu 安全通知 (`USN`) 和 Debian 安全公告 (`DSA`)。

目前市场上有很多开源和商业产品可用于此任务。流行的工具包括 Anchore、Datadog Cloud SIEM、Sophos Cloud Native Security、Bitdefender GravityZone、Sysdig Secure、Red Hat Advanced Cluster Security for Kubernetes 和 Aqua Security。将其中一个或多个此类产品集成到您的 DevSecOps 流程中，是应对和缓解安全风险的好方法。



### Hello Dockerfile

现在你已经了解了 Dockerfile 的格式，可以继续推进你的 Hello App 了。

Hello App 是一个基于 Flask Restful 框架的 Python `3` 应用。Flask 是一个流行的 Python Web 应用程序框架，基于 Werkzeug 和 Jinja2 实现。Flask-RESTful 是一个流行的 Flask 扩展，用于快速构建 REST API。它提供了一种快捷方式，只需几行代码就能集成一个 Web 服务器。

Hello App 的两个源文件如清单 1-2 所示。

```
FROM python:3
LABEL org.opencontainers.image.title="Hello World image"
LABEL maintainer="Luca Berton"
ADD helloworld.py /
RUN pip install flask
RUN pip install flask_restful
EXPOSE 8080
CMD [ "python", "./helloworld.py"]
Listing 1-2
Hello Dockerfile
–  Dockerfile
```

`FROM` 指令告知 Docker，你希望从 `python:3` 镜像派生。在撰写本书时，`python` 镜像的标签 `3` 指向 Python 镜像的最新版本。使用标签 `3.11.0`、`3.11`、`3` 和 `latest` 也可以获得相同的结果。Python 镜像是 Python 计算机编程语言的官方精简版发行版。Docker Hub 容器注册表可在最新的 Debian 11.5 "bullseye" Linux 发行版（于 2022 年 9 月 10 日发布）之上使用。

`ADD` 指令将文件从当前目录添加到镜像中。你需要指定源文件名和目标路径。

`LABEL` 指令向镜像添加元数据——具体来说，是镜像标题和维护者姓名。

第 4 行使用了 `LABEL` 指令：

```
ADD helloworld.py /
```

该行将 `helloworld.py` 文件复制到目标目录 `/`（根目录），这是每个 UNIX 文件系统的基础目录。

`RUN` 指令在镜像内部执行一些命令。具体来说，第 5 行和第 6 行执行了 `pip` 命令。

```
RUN pip install flask
RUN pip install flask_restful
```

`pip` 命令是 Python 包管理器，用于在容器内安装额外的内容。与使用系统包相比，这种方法的优势在于，它会获取包的最新版本并为你编译它。`pip` 命令还会处理依赖关系，并确保你的系统上的软件是最新的。在此示例中，它添加了 `flask` 和 `flask_restful` 程序。

`EXPOSE` 指令指定容器服务的网络端口。在此例中，Web 应用程序需要端口 `8080`。

`CMD` 指令告诉 Docker 执行 shell 命令，并且是在容器启动时运行的进程。它会将列表中的两个字符串拼接起来运行。因此，它会运行 `python` 系统命令和 `./helloworld.py` 应用程序。

## Hello 应用

Hello 应用是一个简单的 Python 程序，你将在容器内执行它。清单 1-3 详细说明了此 `helloworld.py` 应用的内容。

```
#!/usr/bin/env python3
from flask import Flask, request
from flask_restful import Resource, Api
app = Flask(__name__)
api = Api(app)
class Hello (Resource):
def get(self):
return 'Hello World'
api.add_resource(Hello, '/') # Route_1
if __name__ == '__main__':
app.run('0.0.0.0','8080')
Listing 1-3
helloworld.py
–  helloworld.py
```

这几行代码会在 8080 端口上运行一个 Web 服务器，并在默认地址 `/` 上提供 `Hello World` 消息。

你可以在浏览器中测试此代码，目标地址为 localhost，本地端口为 8080，只需在你最喜欢的浏览器中输入 `localhost:8080`。当 `helloworld.py` 应用程序运行时，它会在屏幕上返回 `Hello World` 文本，如图 1-5 所示。

![](img/541143_1_En_1_Fig5_HTML.png)

一张网页截图。地址栏显示标题 localhost。在内容区域中，文本 “hello world” 位于双引号内。

图 1-5

浏览器中的 hello 应用

为了运行 `helloworld.py` 文件，你必须手动安装所有必要的依赖项。在本例中，需要安装 `flask` 和 `flask_restful` 这两个包。这个过程繁琐、重复且容易出错；你需要使用容器镜像来自动化这个过程。测试代码的最佳方法是使用 Python 的 `venv` 模块创建一个 Python 虚拟环境，然后使用 `pip` 命令安装所需的包。

要安装所需的依赖项（Python `import` 中列出的所有命令），请使用：

```
pip install flask flask_restful
```

如果你想与朋友共享这个虚拟环境，可以生成一个 `requirements.txt` 文件，其中包含完整的依赖树，该文件可在任何安装了 Python 的机器上使用。清单 1-4 显示了在撰写本书时我机器上生成的 requirements 文件（你的系统上的依赖项版本可能有所不同）。

```
aniso8601==9.0.1
click==8.1.3
Flask==2.2.2
Flask-RESTful==0.3.9
itsdangerous==2.1.2
Jinja2==3.1.2
MarkupSafe==2.1.1
pytz==2022.6
six==1.16.0
Werkzeug==2.2.2
Listing 1-4
requirements.txt
–  requirements.txt
```

你可以轻松安装所有必需的依赖项并运行 `helloworld.py`，只需输入以下命令：

```
pip install -r requirements.txt
python helloworld.py
```

第一条命令安装所有必要的软件依赖项，第二条命令运行你的应用程序。成功监听新连接的预期输出如下：

```
* Serving Flask app 'helloworld'
* Running on http://127.0.0.1:8080
```

## 构建 Hello App

在能够执行你的容器之前，你需要构建二进制镜像，如图 1-6 所示。这个过程需要一些时间，但完全是自动化的。一旦你实践几次，就会变得直接了当。

![](img/541143_1_En_1_Fig6_HTML.png)

一个流程图。它展示了一个使用 docker 和容器文件构建镜像的过程。

图 1-6

容器构建过程

使用终端中的 `docker` 命令的 `build` 参数，你可以请求构建你的容器，并使用 `-t` 参数指定镜像名称 `hello-world-python`：

```
$ docker build -t hello-world-python .
```

在底层，Docker 下载基础镜像名称为 Python 并选择标签 3。之后，Docker 将 `helloworld.py` 文件添加到新容器的文件系统，并下载所需的 Python 依赖项。

结果是在你的工作站上生成了一个名为 `hello-world-python` 的容器。如果你想知道大小，在我的工作站上它大约是 1GB。



## 在 Docker 中运行 Hello

容器镜像成功构建后，你可以随意运行它任意多次，或者将其上传到容器注册表（如 Docker Hub、Quay.io、Google 的容器注册表等）。图 1-7 展示了容器运行的过程。

![](img/541143_1_En_1_Fig7_HTML.png)

图 1-7：容器运行过程

你可以指定端口映射来运行容器，将`localhost`的`8080`端口映射到容器的`8080`端口：

```
$ docker run -p 8080:8080 hello-world-python
```

你可以使用 `docker` 命令的 `ps` 参数检查 Docker 执行的运行状态：

```
$ docker ps
CONTAINER ID             IMAGE
2c66d0efcbd4 hello-world-python
```

计算机生成的字符串 `2c66d0efcbd4` 表示工作站中正在运行的容器的容器 ID。

你可以使用命令行浏览器 `cURL` 验证执行结果：

```
$ curl http://localhost:8080
```

如果你更喜欢使用自己喜欢的浏览器软件，只需在标题栏输入 `localhost:8080`；图 1-8 显示了结果。

![](img/541143_1_En_1_Fig8_HTML.png)

图 1-8：浏览器中的 Hello 应用

如你所见，使用 Docker 执行的结果与手动使用 Python 执行 Hello 应用的结果相同。主要优势在于，你可以随意运行该容器任意多次，或者通过容器注册表与他人共享。

## 在 Kubernetes 中部署 Hello

为了将镜像部署到 Kubernetes，你需要创建一个名为 `hello.yml` 的清单文件。清单文件使用 YAML 编程语言编写，对人类来说非常易于理解。请参阅代码清单 1-5。

```
### hello.yml
apiVersion: v1
kind: Pod
metadata:
  name: redis-pod
spec:
  containers:
  - name: hello-container01
    image: hello-world-python:latest
    ports:
    - containerPort: 8080
代码清单 1-5：hello.yml 清单文件
```

创建好 `hello.yml` 清单文件后，你可以将 Hello 应用部署到你的 Kubernetes 集群。集群会自动拉取镜像并开始运行，等待新的连接：

```
$ kubectl create -f hello.yml
pod/hello-container01 created
```

然后，你可以使用以下命令验证 Kubernetes 集群是否已成功初始化 Hello 应用的所有资源：

```
$ kubectl get pods
NAME                    READY   STATUS    RESTARTS   AGE
hello-world-python      1/1     Running   1          11h
```

## 在 Operator 中部署 Hello

Operator 能够让你在 Kubernetes 集群中自动验证和部署新的应用程序。你需要具备一些编码技能，因为代码将依赖于 Kubernetes Operator SDK，这是一个用于在本地运行 Kubernetes 的 Minikube 环境，以及 Go 语言（Golang）。目前，这个应用非常小，创建一个 Operator 来显示一条文本消息似乎有些大材小用，但这是一种很好的实践。

生成 Kubernetes Operator 所需的七个步骤如下：

1. 使用 Kubernetes Operator SDK 和 Minikube 生成样板代码：
   ```
   $ minikube start init
   $ operator-sdk init
   ```
2. 创建 API 和自定义资源：
   ```
   $ operator-sdk create api --version=v1alpha1 --kind=Traveller
   ```
3. 下载所有依赖项。
4. 创建部署。
5. 创建服务。
6. 在控制器中添加对部署和服务的引用。
7. 部署服务，安装 CRD，并部署一个 CRD 实例。

Operators 扩展了 Kubernetes API，并创建自定义对象，以便根据你的需求定制集群。

## 关键要点

IT 基础设施比以往任何时候都更加关键。它服务于业务使命，并为组织内外的利益相关者、客户和合作伙伴提供尽可能最佳的服务。Kubernetes 平台精确高效地编排你的容器集群。K8s 与 Ansible 相结合，提供了极其强大的动力，使你能够采用 DevSecOps、基础设施即代码和自愈基础设施。

