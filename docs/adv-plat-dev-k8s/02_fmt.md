# 二、DevOps 基础设施

Kubernetes 对其底层服务器和网络的物理基础设施进行了抽象。本章涵盖了如何在整个开发生命周期的管理中利用 Kubernetes。本章和下一章从平台功能的具体关注点上稍作休息，将重点放在开发运营(DevOps)上，包括通过设置 GitLab 实例，为在 Kubernetes 上构建平台的团队提供快速有效的集成、测试和部署的重要工具。

Kubernetes 是一种供应商中立的云原生技术，使其在主要的云供应商、裸机数据中心和本地工作站之间高度可移植。根据这一原则，下一章构建了一个利用 Kubernetes 的可移植 DevOps 工具链，对开发和生产的所有方面的配置和管理进行标准化。

## 云计算

编写可移植软件一直是创新和生产力的主要驱动力。20 世纪 40 年代最早的计算机要求程序员用汇编语言编写，特别是为特定的机器量身定做的。在 20 世纪 50 年代末，FORTRAN 成为第一种成功的商用高级通用编程语言。利用编译器，FORTRAN 可以被一般性地编写来解决特定的问题，到 20 世纪 60 年代早期，已经有 40 多种 FORTRAN 编译器可用。FORTRAN 今天仍然存在，比它最初发布时几乎所有可用的物理基础设施都要长寿。即使以牺牲一些性能为代价，软件开发人员在代码中嵌入的概念和电路中实现的实现之间保留一个抽象层一直是明智的。

虚拟化和云计算是抽象竞赛中的最新参与者，更不用说容器化了，它为混合添加了一种新形式的可移植封装。然而，在抽象物理基础设施的竞赛中，云计算本身可以采取 20 世纪 40 年代专用系统的形式。云供应商已经成为一种专门的基础设施。对于许多希望利用交钥匙解决方案或利用供应商定制解决方案实现的性能的组织来说，专业化可能是可以接受的。云计算的趋势现在正朝着这样一个目标发展，即提供具有供应商中立方法的云原生解决方案，不仅抽象物理基础设施，而且抽象供应商本身。如果 FORTRAN 是可移植应用的第一个答案，那么 Kubernetes 可能是可移植平台的新答案。

数据中心曾经是大型企业的专属领域。1991 年，美国国家科学基金会取消了对现在的网络的商业限制，随之而来的是一群虚拟主机提供商，允许任何每月花费几美元的人加入其全球网络，并在某个远程数据中心的服务器上存储一些静态 HTML 文件。服务器机架很快填满了数据中心，新的数据中心在每个主要城市涌现。互联网催生了运行免费开源 Linux 操作系统的廉价商用服务器的繁荣。您的银行需要通过点对点电信连接的专有通信协议在全球范围内传输数据；你所需要的只是有人访问你的网址，每月只需几美元，你就可以做你的银行花了一大笔钱去做的事情。

早在 20 世纪 90 年代初，连接到互联网的计算机传输数据的方式几乎和现在一样，主要是通过 HTTP。当时，HTTP 提供 HTML 文档、映像和各种文件。Web 服务器在功能和执行代码的能力方面都有所增长，1993 年通过通用网关接口(CGI)实现了标准化。CGI 提供了在简单明了的标准下开发基于 web 的应用的机会。为接收和响应 HTTP 消息而编写的应用可以在几乎任何支持 CGI 的提供者上运行，除了独特的依赖关系。如果这听起来像是一个云原生和厂商中立的解决方案，那么它过去是，现在仍然是。云原生和厂商中立运动背后的需求和想法是对互联网自修复本质的一种修正，将在下一节中讨论。

复杂的 web 应用需要的不仅仅是从 web 服务器执行简单的 CGI 他们通常需要特定数量的 CPU 或 GPU 资源、内存和存储，以及在多个计算实例和多个区域上运行的能力。租赁和维护数据中心的服务器是一项复杂而专业的任务，需要大量的前期规划和长期投入。设置新平台曾经需要大量的人工劳动。像 Google 和 Amazon 这样的公司为计算资源的分配构建了强大的内部平台，以适应他们巨大的工作负载和持续的发布周期。对于新的基于互联网的企业来说，通过提供产品来进一步利用其基础设施投资是有意义的。这些公司通过营销云平台将自己与虚拟主机和主机托管服务区分开来。企业现在可以将这些产品作为其企业应用的另一种选择。云不是简单的网站托管和服务器。现在，它是企业部署和运行所有业务应用的另一种选择。从概念上讲，云是一种平台即服务(PaaS)。

传统的云不是像 HTTP 或 CGI 那样的标准，传统的云不是操作系统，应用不能在其上本地编译和执行。要掌握云，你需要选择一个，并可能在亚马逊 AWS、微软 Azure 或谷歌云中寻求证书。然而，这些主要提供商所提供的特性几乎没有区别，只有它们的专有实现。当一个供应商发布一个特定的特性时，其他供应商会很快跟进。这种竞争对于创新来说是非常好的，主要供应商是一些将尖端技术推向市场的领先创新者。随着创新而来的是专有的 API，如果你在架构的核心利用这些 API，你的系统就被认为是供应商锁定的。此外，越来越多的企业开始寻求混合云解决方案，试图利用多家云提供商的优势；这可能意味着更好的多样化，或者不幸的是，多个供应商锁定。

这本书是关于在 Kubernetes 中构建平台，并以一种可以在 Amazon、Google、IBM、Microsoft 或私人数据中心的定制服务器上运行的方式实现，或者所有这些服务器的组合。Kubernetes 可以在任何支持通用计算实例的云上运行，这就是它们的全部。然而，即使这样也不再必要，因为主要的云提供商现在提供 Kubernetes 即服务，这是一个完全云原生和供应商中立的选择。

## 云原生和厂商中立

互联网的早期发展很快，主要是由于开源技术和开放标准。云计算通过将物理基础设施抽象为一组 API 调用，解决了高效管理计算资源的问题。第一个主要的云产品是一种叫做弹性计算云(EC2)的按需效用计算。2006 年，随着 EC2 平台的发布，亚马逊第一个让云计算这个术语流行起来。谷歌在 2008 年发布了 Google App Engine，2010 年微软推出了 Azure。这些主要的云提供商现在提供的不仅仅是虚拟化计算实例；它们是功能全面的 PaaS 和 SaaS 解决方案，每天都会发布新的特性和功能。主要的云提供商解决了初创公司和新开发项目的问题，他们需要一种快速且经济高效的方法来加速和管理计算资源，并将他们的业务需求与按需解决方案联系起来。利用这些产品的架构解决方案可以通过降低开发成本和缩短上市时间带来许多前期优势；然而，它们也带来了供应商锁定的问题。

当您的应用或业务流程需要大量工作才能移植到新的平台或供应商时，就会出现供应商锁定。如果您的应用或平台对您的业务运营至关重要，那么与另一个组织的未来稳定性和战略决策紧密联系在一起可能会带来巨大的风险，或者最多会带来任意的技术限制。长期合同和服务水平协议(SLA)仅在合同上保证稳定性，但由第三方管理的技术总是容易出现意外故障和贬值。在某些情况下，对一家企业来说，搬楼或搬迁到另一个州比重构已经在 IBM、微软、亚马逊或谷歌提供的专业平台中根深蒂固了十年或更长时间的业务逻辑更容易。对于一些组织来说，供应商锁定不一定是问题，尤其是在支持或扩展传统云服务的业务中的增值经销商(var)。然而，如果您的企业只希望利用云服务，那么您的架构最好采用云原生的供应商中立的方法，Kubernetes 提供了这种方法。

### 裁员

2015 年 9 月，亚马逊网络服务(AWS)在美国东部 1 区遭遇了 5 个小时的宕机。IMDb、Tinder、Airbnb、Nest 和许多其他知名组织的网站和应用遭受了长达八小时的有限或完全系统中断。然而，网飞是自动气象站的另一个重要用户，只遭受了暂时的中断。网飞正确地设计了体系结构，以防范与他们无法完全控制的基础架构相关的关键业务运营的风险。冗余是一个合理的原则，应该是任何关键系统架构设计的一部分；不幸的是，许多系统依赖传统的云从它们那里抽象出这一点。

不难假设亚马逊的 AWS 产品有大量冗余组件；亚马逊 99.95%的正常运行时间服务水平协议要求这样做。然而，真正的冗余应该是你可以控制的，而不是基于信仰对第三方的依赖。2015 年，网飞不用再耐心等待亚马逊恢复美东一区；网飞通过其内部冗余架构制定了故障应急计划。但是，如果导致 AWS 宕机的问题已经蔓延到其他地区，那该怎么办呢？

在几乎任何云提供商上建立和运行基于 Kubernetes 的平台的能力可以提供大规模跨云规模的冗余，并提供最终的应急计划。基于 Kubernetes 的平台利用了云的最基本价值，即按需计算实例，只要考虑得当，它可以保持供应商中立。

### 便携式平台

许多组织没有兴趣或没有能力购买和维护遍布全国甚至全球的大量物理基础设施。云计算已经成为灵活且经济高效地运行复杂工作负载的一个重要方面。云原生的概念意味着利用这个由短暂的计算实例、存储和网络组成的世界，其中的工作从实现形成所需状态的过程转移到仅仅描述它。

2017 年，亚马逊宣布有意收购杂货零售商全食超市(Whole Foods)。随着亚马逊向实体零售业的扩张，其他零售商开始担心亚马逊现在会被视为直接竞争对手。在给美国消费者新闻与商业频道的一封电子邮件中，沃尔玛发言人 Dan Toporek 说:“我们的供应商可以选择使用任何满足他们和他们客户需求的云提供商。在有些情况下，我们不希望自己最敏感的数据放在竞争对手的平台上，这不足为奇。" <sup>3</sup> 沃尔玛并不担心其供应商使用 AWS 的成本或稳定性；出于战略商业原因，他们不愿意这么做。与 AWS 紧密相关的解决方案可能失去了与沃尔玛合作的机会，或者可能被使用微软或 IBM 云服务的竞争对手放弃。供应商中立的想法意味着，如果只需要在备用云上建立一个独立的 Kubernetes 集群，就不需要错过与沃尔玛这样的公司做生意的机会。

Kubernetes，以及不断增长的应用、框架和概念生态系统，正在通过开发云本地和厂商中立的应用来解决问题。如果一个应用可以在 Kubernetes 的通用安装上运行，那么它很可能可以在任何地方运行，只需要对定制网络和存储接口的配置进行最小的更改。那么，云供应商是否担心这项新技术会如此迅速地实现供应商中立的方法呢？Kubernetes 不仅能够在每一个主要的云上安装和运行，令人惊讶的是，所有传统的云提供商现在都提供 Kubernetes 即服务。

选择操作平台的位置超出了本书的范围。如果你有 AWS 的经验，你可能会对 Kubernetes(亚马逊 EKS)的亚马逊弹性容器服务感兴趣。如果你对 Azure 感到满意，你应该探索 Azure Kubernetes 服务(AKS)。IBM 提供 IBM Cloud Kubernetes 服务，Google 提供 Google Kubernetes 引擎(GKE)。

### 供应商中立入门

虽然 Kubernetes 本身是供应商中立的，但来自 Google、Microsoft 和 Amazon 等供应商的托管 Kubernetes 服务通常包含特定于供应商的要求，通常围绕身份和访问管理。如果构建一个可移植的、厂商中立的平台是一个目标或业务需求，那么只使用主要云提供商的通用计算实例来安装一个定制/普通的 Kubernetes 集群可能是有益的。否则，明确记录用于特定供应商的非标准配置提供了一个供应商中立的路线图，如果可移植性或多云支持是未来的关注点。

使用 Kubernetes 开发平台意味着它应该能够在本地工作站、私有云、具有通用计算实例的公共云或公共云 Kubernetes 服务上运行。有大量的书籍和在线教程可以为各种环境和供应商设置和配置 Kubernetes，从点击几下 AWS 或 Google 到 Kelsey Hightower 的“Kubernetes The Hard Way”。这本书假设你对 Kubernetes 和开发操作有一定的经验，并且只介绍基本的设置。

开发工具链和环境能够并且通常应该具有与它们支持的平台相同的可移植性。接下来的部分“DevOps Toolchain”使用开源技术组装了一个有效的开发操作流水线和工作流，该技术与一个完全独立于供应商的云原生方法兼容。虽然传统的云提供商提供了一些集成的开发解决方案，但本书的目标不仅是建立一个支持区块链、机器学习和物联网数据管理解决方案的供应商中立平台，而且还尽可能保持整个开发工具链的可移植性和灵活性。

### 奉献工具链

应用平台的存在是为了提高开发过程的生产率。他们经常超越对复杂子系统的抽象访问。成熟的应用平台建立约定，提供可观察性的方法，并促进特定的架构设计模式。为 iOS 或 Windows 构建应用或扩展 SharePoint 或 Salesforce 等 CMS 系统功能的开发人员拥有完善的生态系统，包括在这些平台上进行开发的工具和方法。然而，Kubernetes 的核心只是一个健壮的容器编排系统，使其成为开发大型企业平台的优秀环境。Kubernetes 是一个比 Linux 或 Windows 开发更高层次的问题，比扩展流行的内容管理系统低得多。Kubernetes 留给开发人员的只有一个问题，应用配置。已经开发了一些工具来简化复杂配置的管理，但是这些工具可能会混淆 Kubernetes 核心租户——声明式配置的简单性。本书中用于配置、管理和开发 Kubernetes 的核心工具是`kubectl`，它建立了一个单一的标准，在需要时可以在这个标准上引入更复杂的工具。

稍后，在“开发环境”一节中建立了一个小型的 Kubernetes 集群。在这个新的开发集群中，存储库、注册中心和 CI/CD 是组织、配置和维护清单、代码和支持平台开发的容器映像的基本组件。这些概念中的每一个都有简要介绍，本节以在单节点 k3s <sup>6</sup> 集群上安装 GitLab <sup>5</sup> 结束(参见图 2-1 )。

![img/483120_1_En_2_Fig1_HTML.jpg](img/483120_1_En_2_Fig1_HTML.jpg)

图 2-1

工具链

#### 仓库

存储库用于存储、分发和管理源代码，特别是本书中开发的平台中的 YAML 文件。Kubernetes 不依赖开发人员管理存储库中的配置；然而，随着任何平台的发展，越来越多的 YAML 清单需要一个组织良好的系统来管理它们。Git 已经成为源代码管理和版本控制的行业标准。Git 存储库是分布式的和可移植的，并且符合本书所追求的供应商中立的标准。Git 无处不在，这在很大程度上要归功于 GitHub 的流行。GitHub 托管了几乎所有主要的开源项目，然而 GitHub 只是 Git 标准特性之上的一个增值。

尽管这本书关注的是与在 Kubernetes 中运行应用相关的 YAML 配置的开发，但是源代码库在开发操作的每个层面都扮演着核心角色。基础设施即代码(infra structure-as-code)<sup>7</sup>(IaC)技术，如 Terraform、Ansible、Puppet、Chef 和新的集群 API，通过代码抽象底层基础设施的构建和维护，并极大地受益于 GitHub 和 GitLab 等管理良好的源代码库和管理系统 <sup>8</sup> 。

这本书不仅推广了 Kubernetes 的厂商中立和云原生的平台开发方法，还推广了支持它的整个工具链。

#### 注册

Kubernetes 运行和管理容器。映像是包含创建运行容器所需的可执行代码和配置的文件。到目前为止，Docker 是构建容器映像最流行的选择，因此本书主要关注 Docker 及其附带的应用和实用程序生态系统。容器映像注册中心是开发和维护 Kubernetes 平台的关键组件。注册中心负责维护容器映像的版本和分发。本书中的平台从包括公共 Docker Hub 在内的几个注册中心提取容器。Docker Hub 免费托管公共容器；然而，许多组织，比如 Elastic，选择自己托管它们的公共容器注册中心。本书中创建的公共容器使用 Docker Hub，私有容器使用 GitLab 内置的 Docker 注册表。将平台使用的所有容器镜像到私有注册表中，增加一层额外的控制和安全性，这可能也是明智的(见图 2-2 )。

在私有注册表中构建和托管容器可以确保对映像的更大信任。但是，从基础映像构建新映像是很常见的，包括 Ubuntu、Alpine 或 CentOS 等发行版。几乎所有软件最终都包含常见漏洞和暴露(CVE)。用于检测 CVEs 和其他安全风险的解决方案，例如 CoreOS 的 Clair、 <sup>9</sup> 可以直接集成到构建流水线中。

![img/483120_1_En_2_Fig2_HTML.jpg](img/483120_1_En_2_Fig2_HTML.jpg)

图 2-2

容器映像注册表

#### CI/CD

对 Kubernetes 的持续集成和部署对于高效的平台开发和稳定的产品发布是必不可少的。有大量的商业 CI/CD 产品，其中大多数与 Kubernetes 配合得很好。开源应用 GitLab 有一个稳定成熟的 CI/CD 组件，能够在 Kubernetes 集群中直接执行构建操作和测试。与许多其他服务相比，针对集群中运行的现有服务测试代码的能力是一个巨大的优势。开发复杂平台的过程需要许多不同服务的操作和通信，并且在隔离的集成和测试环境中，开发与多个服务通信的定制组件可能具有挑战性。下面展示了一个来自开发 Kubernetes 集群的 GitLab Runner 构建和测试代码(见图 2-3 )。

![img/483120_1_En_2_Fig3_HTML.jpg](img/483120_1_En_2_Fig3_HTML.jpg)

图 2-3

集群内持续集成、测试和部署

#### DevOps 的 GitLab

Git 只是一个版本控制系统，需要额外的工具来支持更大的开发操作(DevOps)关注点。GitHub 是迄今为止最受欢迎的开源项目托管库，尽管在开源社区中非常受欢迎和信任，但 GitHub 本身不是开源的，如果您希望避免供应商锁定，最好不要依赖 GitHub 的增值功能来开发工具链中的关键组件。这本书利用 GitHub 作为公众访问开源组件的一面镜子。但是，这本书使用 GitLab 进行持续集成和持续部署。像 GitHub 一样，GitLab.com 提供从免费到企业的托管计划。与 GitHub.com 不同，GitLab 是开源的，可以完全在你控制的基础设施上安装和运行。

“GitLab Community Edition (CE)是一个开源的端到端软件开发平台，内置了版本控制、问题跟踪、代码审查、CI/CD 等功能。在您的裸机服务器、虚拟机、容器或云提供商上自托管 GitLab CE。” <sup>10</sup> GitLab 可以在独立实例上运行，也可以在 Kubernetes 集群内部运行；然而，无论哪种情况，GitLab 都可以通过设置能够执行测试和部署活动的远程运行程序来利用现有的 Kubernetes 集群。这本书利用 GitLab 来维护 Kubernetes 配置、持续部署和服务私有应用容器。下面的练习介绍了如何在一个小型计算实例上设置 GitLab，并能够利用“开发环境”一章中组装的 Kubernetes 集群。

GitLab 不需要 Kubernetes，直接在服务器上或服务器上的 Docker 容器中运行良好。然而，对于正在开发的平台和支持它的工具来说，统一的控制面板是有价值的。虽然一个完全生产就绪的 Kubernetes 集群对于许多小型孤立的应用来说可能是多余的，但是有越来越多的符合 Kubernetes 的解决方案专注于低资源单节点集群。下一节将介绍如何将 GitLab 安装到单节点 k3s <sup>11</sup> 集群中。

### k3b+gitlab

k3s 是 40MB 二进制文件，运行“完全兼容的生产级 Kubernetes 发行版”,只需要 512MB 内存。

k3s 是一个很好的方法，可以包装那些您可能不想在完整的生产集群中运行，但希望在所有开发操作中实现系统部署、监控和管理的更大一致性的应用。GitLab 在本书中的平台开发运营中起着核心作用，k3s 将与其他用于物联网设备和现场设备的单节点解决方案一起使用。使用 k3s 托管 GitLab 是熟悉单节点集群和 Kubernetes API 下统一管理平台的额外好处的好方法。

下面概述了在 Vultr 上的单节点定制 Kubernetes (k3s)集群中设置 GitLab 应用的过程。Vultr 被选为亚马逊、谷歌或微软等主要云提供商的替代产品。Vultr 以及像 Digital Ocean、 <sup>13</sup> Linode、 <sup>14</sup> OVH、 <sup>15</sup> Hetzner、 <sup>16</sup> 或 Scaleway、 <sup>17</sup> 这样的提供商提供了一种快速建立廉价的通用计算(虚拟机)实例的好方法，而无需深入研究专门的工作流和帐户管理然而，一旦在任何提供者上设置了通用虚拟机，在实现上就没有什么区别了。

#### 服务器设置

Vultr、Scaleway 和 Hetzner 是开发实验性集群的绝佳选择，并且通常以主要公共云的一小部分成本提供虚拟服务器。价格中通常包括固态硬盘存储和足够的网络传输量。本章演示了如何在 Vultr 上建立 Kubernetes 开发集群；然而，下面的说明很容易翻译给其他提供者。

在 Vultr 上注册一个帐户，或者选择一个等效的替代方案。本练习要求 Ubuntu 18.04 服务器至少有两个 CPU 内核和 4096MB 内存。

首先，选择一个服务器位置(参见图 2-4 )。选择一个在地理位置上靠近团队大多数成员的服务器位置。虽然 GitLab 将能够与世界上任何地方的 Kubernetes 集群进行通信，但选择一个离您的大多数团队最近的城市中的实例将减少开发操作的网络延迟。

![img/483120_1_En_2_Fig4_HTML.jpg](img/483120_1_En_2_Fig4_HTML.jpg)

图 2-4

服务器位置

接下来，选择 Ubuntu 18.04 的服务器类型(见图 2-5 )。“Ubuntu 是一个基于 Debian 的免费开源 Linux 发行版”，并得到 Canonical Ltd .的大力支持，Ubuntu 18.04 是一个长期支持版本，将一直支持到 2028 年。

![img/483120_1_En_2_Fig5_HTML.jpg](img/483120_1_En_2_Fig5_HTML.jpg)

图 2-5

服务器类型

接下来，选择服务器尺寸(参见图 2-6 )。k3s 上的 GitLab 将需要至少两个 CPU 核心和 4086MB 内存才能高效运行，以支持一个小型团队。

![img/483120_1_En_2_Fig6_HTML.jpg](img/483120_1_En_2_Fig6_HTML.jpg)

图 2-6

服务器大小

最后，给新实例一个主机名和一个您拥有的域。Vultr 和许多提供商一样，如果您在预配置配置中提供了主机名，它会为服务器提供预配置的主机名(参见图 2-7 和图 2-8 )。)

![img/483120_1_En_2_Fig7_HTML.jpg](img/483120_1_En_2_Fig7_HTML.jpg)

图 2-7

vultr 仪表板

#### 配置 DNS

这本书对所有的例子都使用了域`apk8s.dev`。将`apk8s.dev`替换为您的域，只要它出现在以下文本中。

为`apk8s.dev`(见图 2-9 )添加至少两条 DNS A 记录，指向新服务器的公共 IP 地址。有关具体说明，请咨询您的域/DNS 提供商。图 2-9 显示了新 Vultr 实例的公共 IP。

![img/483120_1_En_2_Fig9_HTML.jpg](img/483120_1_En_2_Fig9_HTML.jpg)

图 2-9

DNS 条目

![img/483120_1_En_2_Fig8_HTML.jpg](img/483120_1_En_2_Fig8_HTML.jpg)

图 2-8

Vultr 仪表板

#### 安装 k3s

打开 Vultr 上的服务器信息页面(见图 2-10 )并找到 root 密码。

![img/483120_1_En_2_Fig10_HTML.jpg](img/483120_1_En_2_Fig10_HTML.jpg)

图 2-10

服务器信息

登录到新服务器并升级任何过期的软件包。升级软件包可确保新服务器配备最新的安全性、错误修复和性能改进。

```
$ ssh root@PUBLIC.IP.ADDRESS

$ apt update && apt upgrade -y

```

使用`curl`下载 k3s 安装程序，并通过流水线将其传输到 shell 以供执行:

```
$ curl -sfL https://get.k3s.io | sh -

```

使用`kubectl`测试新的 k3s (Kubernetes)安装:

```
$ kubectl get Nodes
NAME               STATUS   ROLES    AGE    VERSION
gitlab.apk8s.dev   Ready    <none>   5m     v1.14.1-k3s.4

```

#### 远程存取

k3s 现在已经安装在新的服务器上，一个监听端口 6443 的 Kubernetes API 已经准备好接受连接。远程访问群集的凭据位于`/etc/rancher/k3s/k3s.yaml`。

如果您在本地工作站上安装了 ku bectl<sup>18</sup>，请注意新 k3s 节点上的`/etc/rancher/k3s/k3s.yaml`文件是一个`kubectl`配置文件，类似于本地工作站上由`kubectl`生成的`~/.kube/config`文件。配置文件包含三个主要部分:集群、用户和上下文，每个部分都包含一个与新集群相关的条目。将 k3s 服务器上的`k3s.yml`中的每个条目添加到本地工作站上的`~/.kube/config`文件中，用一个合理的替代词替换单词`default`，例如`gitlab (`参见图 2-11 ，并用服务器的公共 IP 地址替换集群部分中的`localhost`。

![img/483120_1_En_2_Fig11_HTML.jpg](img/483120_1_En_2_Fig11_HTML.jpg)

图 2-11

Kubernetes 配置

向本地工作站上现有的`~/.kube/config`文件添加新的集群、用户和上下文是配置`kubectl`的一种简单方法。`kubectl`支持使用多个配置文件和其他可选的配置方法；有关这方面的更多信息，请参见`kubectl`上的文档。`kubectl`是本书通篇使用的中心应用；在使用多个集群时，组织良好的配置至关重要。

#### 安装证书管理器/让我们加密

k3s 是一个全功能的 Kubernetes 集群，预配置了 Traefik 入口控制器，可随时处理入站 HTTP 请求。

Cert Manager <sup>19</sup> “是 Kubernetes 的一个附加组件，用于自动管理和发布来自各种发布源的 TLS 证书。”以下步骤安装并配置 Cert Manager，以使用 Let's Encrypt 生成免费的 TLS 证书，用于通过 HTTPS 保护 GitLab 实例。

GitLab 提供了加密功能；但是，由于我们是通过 k3s (Kubernetes) Ingress(使用 Traefik)运行 GitLab 的，所以我们需要从集群中生成 Certs 并提供 TLS。

创建证书管理器的自定义资源定义:

```
$ kubectl apply -f https://raw.githubusercontent.com/jetstack/cert-manager/release-0.8/deploy/manifests/00-crds.yaml
```

接下来，创建一个名为`00-cluster`的目录，用于存储集群范围的配置；在新目录中，创建具有以下配置的文件`00-cert-manager-helm.yml`(参见清单 2-1 )。

Helm 是在 Kubernetes 中安装和维护应用的常用工具。Helm 自称是一种包管理器，它抽象出了在 Kubernetes 中运行应用所需的大量配置。这个抽象是代表 Kubernetes 对象的模板化 YAML 文件的集合。Helm 渲染并应用这些模板，其中填充了用户提供的值。通常使用 Helm 作为命令行实用程序；但是，k3s 包含自定义资源定义(CRD) `HelmChart`，并且在应用时，在内部安装或更新 Helm 部署。

Note

本书中配置文件前面的数字旨在表示应用它们的顺序或表示一系列依赖关系。其他组织方法包括将多个配置放在同一个文件中，这会使大型配置难以导航。本书中表达的大多数 Kubernetes 对象都是作为单独的文件编写的，由目录组织。

```
apiVersion: k3s.cattle.io/v1
kind: HelmChart
metadata:
  namespace: kube-system
  name: cert-manager
spec:
  chart: cert-manager
  repo: https://charts.jetstack.io
  targetNamespace: cert-manager
```

应用配置:

```
$ kubectl apply -f 00-cert-manager-helm.yml
```

确保证书管理器现在正在`cert-manager`命名空间中运行:

![img/483120_1_En_2_Fig12_HTML.jpg](img/483120_1_En_2_Fig12_HTML.jpg)

图 2-12

证书管理器资源

```
$ kubectl get all -n cert-manager
```

接下来，需要一个配置为从 Let's Encrypt 中检索 TLS 证书的 ClusterIssuer。稍后，添加了一个证书配置，它利用了这个名为`letsencrypt-production`的 ClusterIssuer。

用清单 2-2 中的配置创建文件`05-cluster-issuer.yml`。用有效的电子邮件地址替换`YOUR_EMAIL_ADDRESS`。

```
apiVersion: certmanager.k8s.io/v1alpha1
kind: ClusterIssuer
metadata:
  name: letsencrypt-production
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    # Email address used for ACME registration
    email: YOUR_EMAIL_ADDRESS
    privateKeySecretRef:
      name: letsencrypt-production
    # Enable the HTTP-01 challenge provider
    http01: {}
```

应用配置:

```
$ kubectl apply -f 05-cluster-issuer.yml
```

#### 安装 GitLab

名称空间`gitlab`用于包含 GitLab 应用。在与`00-cluster`相同的层级上创建另一个名为`01-gitlab`的目录。新目录`01-gitlab`用于存储剩余的配置文件，以它所代表的名称空间命名。

##### 命名空间

用清单 2-3 中的配置创建文件`00-namespace.yml`。

Note

本书中针对某些配置的命令性命令将节省时间，并且需要较少的前期工作；例如，`kubectl create namespace gitlab`是一个步骤——然而，声明性配置具有显式文档化和所需状态版本化的额外好处。这个名称空间配置很简单，但是当需要添加标签和资源限制时，可能会有更复杂的配置。

```
apiVersion: v1
kind: Namespace
metadata:
  name: gitlab
```

应用配置:

```
$ kubectl apply -f 00-namespace.yml
```

##### TLS 证书

确保您的域名的两个 DNS A 记录指向新群集的公共 IP。在本例中，`gitlab.apk8s.dev`和`*.gitlab.apk8s.dev`都解析到新的集群。以下证书配置使用之前创建的 ClusterIssuer `letsencrypt-production`为这些域生成一个有效的证书。

以下练习创建一个描述多个域的证书资源；cert-manager 使用此证书资源生成一个 TLS 密钥对，并用它填充一个密码。此证书中列出的域的任何入口都可以使用生成的机密作为有效的 TLS 证书。此外，cert-manager 提供了一种替代方法，可以通过注释在入口资源中直接请求证书。 <sup>二十</sup>

用清单 2-4 中的配置创建文件`05-certs.yml`。

```
apiVersion: certmanager.k8s.io/v1alpha1
kind: Certificate
metadata:
  name: gitlab-apk8s
  namespace: gitlab
spec:
  secretName: gitlab-apk8s-tls
  issuerRef:
    name: letsencrypt-production
    kind: ClusterIssuer
  commonName: gitlab.apk8s.dev
  dnsNames:
    - gitlab.apk8s.dev
    - reg.gitlab.apk8s.dev
  acme:
    config:
      - http01:
          ingressClass: traefik
        domains:
          - gitlab.apk8s.dev
          - reg.gitlab.apk8s.dev
```

应用配置:

```
$ kubectl apply -f 05-certs.yml
```

检查证书的状态:

```
$ kubectl describe certificate -n gitlab
```

如果“证书发布成功”，那么现在在包含密钥`tls.crt`和`tls.key`的`gitlab`名称空间中就有了秘密`gitlab-apk8s-tls`，它们组成了 TLS 证书。这个秘密是一种由 Ingress 用来保护 HTTPS 流量的`kubernetes.io/tls`。

##### 服务

在该配置中定义了服务`gitlab`和`gitlab-ssh`。gitlab 服务通过公开 GitLab 网站的端口 80 ( `gitlab:80`)和容器注册表的端口 5050 ( `gitlab:5050`)，连接到与标签`app: gitlab`匹配的 pod 以及端口 80 和 5050(稍后在部署中定义)，为入口提供后端服务。服务`gitlab-ssh`公开了 git ssh 协议使用的**节点端口** 32222，用于 git 克隆、推送和拉取等操作。

Note

节点端口在整个集群中公开。

用清单 2-5 中的配置创建文件`10-services.yml`。

应用配置:

![img/483120_1_En_2_Fig13_HTML.jpg](img/483120_1_En_2_Fig13_HTML.jpg)

图 2-13

GitLab 服务

```
$ kubectl apply -f 10-services.yml
```

```
apiVersion: v1
kind: Service
metadata:
  name: gitlab
  namespace: gitlab
  labels:
    app: gitlab
spec:
  selector:
    app: gitlab
  ports:
    - name: http-web
      protocol: "TCP"
      port: 80
      targetPort: 80
    - name: http-reg
      protocol: "TCP"
      port: 5050
      targetPort: 5050
  type: ClusterIP
---
apiVersion: v1
kind: Service
metadata:
  name: gitlab-ssh
  namespace: gitlab
  labels:
    app: gitlab-ssh
spec:
  selector:
    app: gitlab
  ports:
    - name: tcp-git
      protocol: "TCP"
      targetPort: 22
      port: 32222
      NodePort: 32222
  type: NodePort
```

Listing 2-5 GitLab Services Configuration

### ConfigMap（配置地图）

Kubernetes 配置图用于管理主 GitLab 配置文件`gitlab.rb`。这个示例配置只定义了启动和运行 GitLab 的最小操作实例以及内置容器注册表所需的设置。docs.gitlab.com 上有一份详细的配置选项列表，并有详细的文档记录。 <sup>21</sup> 确保将`initial_root_password`设置为强密码；GitLab 在初始设置时使用该设置为名为 root 的初始管理员用户提供已配置的密码。

用清单 2-6 中的配置创建文件`20-configmap.yml`。

应用配置:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: gitlab-config
  namespace: gitlab
data:
  gitlab.rb: |-
    gitlab_rails['gitlab_shell_ssh_port'] = 32222
    prometheus['monitor_kubernetes'] = false

    gitlab_rails['initial_root_password'] = "password"

    external_url 'https://gitlab.apk8s.dev'

    nginx['listen_port'] = 80
    nginx['listen_https'] = false
    nginx['proxy_set_headers'] = {
      'X-Forwarded-Proto' => 'https',
      'X-Forwarded-Ssl' => 'on'
    }

    registry_external_url 'https://reg.gitlab.apk8s.dev'

    gitlab_rails['registry_enabled'] = true

    registry_nginx['listen_port'] = 5050
    registry_nginx['listen_https'] = false
    registry_nginx['proxy_set_headers'] = {
      'X-Forwarded-Proto' => 'https',
      'X-Forwarded-Ssl' => 'on'
    }
```

Listing 2-6 GitLab configuration

```
$ kubectl apply -f 20-configmap.yml
```

### 部署

部署将 GitLab 应用定义为单个 Pod，因为它运行在单节点集群上，所以我们可以使用`hostPath`在服务器上挂载目录，为 Pod 提供持久存储。在服务器上自动创建目录`/srv/gitlab/`。所有的配置和数据都作为文件保存在服务器上，而`gitlab-configmap-volume`用`gitlab.rb`的内容挂载之前创建的配置图。

用清单 2-7 中的配置创建文件`40-deployment.yml`。

应用配置:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: gitlab
  name: gitlab
  labels:
    app: gitlab
spec:
  replicas: 1
  revisionHistoryLimit: 1
  selector:
    matchLabels:
      app: gitlab
  template:
    metadata:
      labels:
        app: gitlab
    spec:
      containers:
        - name: gitlab
          image: gitlab/gitlab-ce:11.10.4-ce.0
          imagePullPolicy: IfNotPresent
          volumeMounts:
            - name: config-volume
              mountPath: /etc/gitlab
            - name: logs-volume
              mountPath: /var/log/gitlab
            - name: data-volume
              mountPath: /var/opt/gitlab
            - name: reg-volume
              mountPath: /var/opt/gitlab/gitlab-rails/shared/registry
            - name: uploads-volume
              mountPath: /var/opt/gitlab/gitlab-rails/uploads

            - name: gitlab-configmap-volume
              mountPath: /etc/gitlab/gitlab.rb
              subPath: gitlab.rb
          ports:
            - name: http-web
              containerPort: 80
            - name: tcp-ssh
              containerPort: 22
            - name: http-reg
              containerPort: 5050
      volumes:
        - name: gitlab-configmap-volume
          configMap:
            name: gitlab-config
        - name: config-volume
          hostPath:
            path: /srv/gitlab/config
        - name: logs-volume
          hostPath:
            path: /srv/gitlab/logs
        - name: data-volume
          hostPath:
            path: /srv/gitlab/data
        - name: reg-volume
          hostPath:
            path: /srv/gitlab/reg
        - name: uploads-volume
          hostPath:
            path: /srv/gitlab/uploads
```

Listing 2-7 GitLab Deployment

```
$ kubectl apply -f 40-deployment.yml
```

### 进入

k3s 预先配置了 Traefik 入口控制器，用于管理对 HTTP 端口 80 和 HTTPS 端口 443 的请求。清单 2-8 是一个基本的 Kubernetes 入口配置，还添加了一个注释，请求 Traefik 将所有 HTTP 请求路由到 HTTPS。

用清单 2-8 中的配置创建文件`50-ingress.yml`。

应用配置:

```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: gitlab
  namespace: gitlab
  labels:
    app: gitlab
  annotations:
    traefik.ingress.kubernetes.io/redirect-entry-point: https
spec:
  rules:
    - host: gitlab.apk8s.dev
      http:
        paths:
          - backend:
              serviceName: gitlab
              servicePort: 80
            path: /
    - host: reg.gitlab.apk8s.dev
      http:
        paths:
          - backend:
              serviceName: gitlab
              servicePort: 5050
            path: /
  tls:
    - hosts:
        - reg.gitlab.apk8s.dev
        - gitlab.apk8s.dev
      secretName: gitlab-apk8s-tls
```

Listing 2-8 GitLab Ingress

```
$ kubectl apply -f 50-ingress.yml
```

##### 禁用注册

默认情况下，GitLab 允许新用户注册账户。然而，这里安装的实例是供在本书后面定义的软件平台上工作的开发团队内部使用的。禁用注册选项需要管理员(root)用户在用户界面的管理部分配置此功能。参见图 2-14 。

![img/483120_1_En_2_Fig14_HTML.jpg](img/483120_1_En_2_Fig14_HTML.jpg)

图 2-14 禁用 GitLab 注册

## 摘要

使用 k3s 在单节点 Kubernetes 集群上设置 GitLab 有几个好处。k3s 和不断增长的小型 Kubernetes 分布生态系统正在扩大在任何规模上利用 Kubernetes 的机会。将 GitLab 包装在 Kubernetes 中提供了以与其他基于 Kubernetes 的平台相同的方式扩展 git lab 的能力，只需添加能够在服务网格内交互的额外的容器支持的服务。GitLab 不仅通过在集群中安装和操作 CI/CD 容器的能力与外部集群交互，GitLab 本身现在与在其中开发的平台处于相同的控制面板下。

### 后续步骤

既然 GitLab 已经在单节点 Kubernetes 集群中启动并运行，下一章将建立一个开发 Kubernetes 集群，代表其最终产品的缩小版本。GitLab 利用该集群进行软件集成、构建、测试和部署操作。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

希斯，“AWS 停机”

 2

Wingfield 和 Merced，“亚马逊以 134 亿美元收购全食超市。”

 3

据报道，沃尔玛告诉它的技术供应商离开亚马逊的云。

 4

Hightower，Bootstrap Kubernetes 在谷歌云平台上艰难前行。没有剧本。

 5

[`https://about.gitlab.com/`](https://about.gitlab.com/)

 6

[`https://k3s.io/`](https://k3s.io/)

 7

[`https://techbeacon.com/enterprise-it/infrastructure-code-engine-heart-devops`](https://techbeacon.com/enterprise-it/infrastructure-code-engine-heart-devops)

 8

[`https://devops.com/version-your-infrastructure/`](https://devops.com/version-your-infrastructure/)

 9

[`https://coreos.com/clair/docs/latest/`](https://coreos.com/clair/docs/latest/)

 10

“GitLab。Org / GitLab 社区版。”

 11

[`https://k3s.io`](https://k3s.io)

 12

[`https://vultr.com`](https://vultr.com)

 13

[`www.digitalocean.com/`](http://www.digitalocean.com/)

 14

[`www.linode.com/`](http://www.linode.com/)

 15

[`https://us.ovhcloud.com/public-cloud/`](https://us.ovhcloud.com/public-cloud/)

 16

[`https://www.hetzner.com/`](https://www.hetzner.com/)

 17

[`www.scaleway.com`](http://www.scaleway.com)

 18

[`https://kubernetes.io/docs/tasks/tools/install-kubectl/`](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

 19

[`https://github.com/jetstack/cert-manager`](https://github.com/jetstack/cert-manager)

 20

[`https://cert-manager.netlify.com/docs/usage/ingress/`](https://cert-manager.netlify.com/docs/usage/ingress/)

 21

[`https://docs.gitlab.com/omnibus/settings/configuration.html`](https://docs.gitlab.com/omnibus/settings/configuration.html)

</aside>