# vi: set ft=ruby :

```ruby
cluster = {
  "host01" => { :ip => "192.168.0.10", :cpus => 2, :mem => 2048 },
  "host02" => { :ip => "192.168.0.11", :cpus => 4, :mem => 1024 }
}

groups = {
  "database" => ["host01"],
  "web" => ["host02"],
}

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  cluster.each do |name, data|
    config.vm.define name do |host|
      host.vm.hostname = name
      host.vm.network "private_network", ip: "#{data[:ip]}"
      host.vm.provider :virtualbox do |vb, override|
        vb.cpus = data[:cpus]
        vb.memory = data[:mem]
      end
      host.vm.provision :ansible do |ansible|
        ansible.playbook = "playbook.yaml"
        ansible.groups = groups
      end
    end
  end
end
```

代码清单 3-10

`Vagrantfile`

你可以使用 `vagrant up` 命令执行 `Vagrantfile`，该命令将与 VirtualBox 交互以创建虚拟机，并使用 Ansible Playbook 进行配置。

## Packer

Packer 是一个从物理机或虚拟机构建你自定义虚拟机“box”镜像的工具。Packer 使用一种名为 HCL 的配置语言，通过 SSH 连接到提供者，运行配置好的 Ansible，并将虚拟机的状态捕获为 Amazon Machine Image (AMI) 或 Vagrant box 镜像格式。它有助于将构建镜像作为持续集成流程的一部分，并将你的应用程序部署到测试环境。

Packer 有一个 Docker 构建器，可以管理 Docker 容器并创建容器镜像。它会创建一个容器，运行 provisioner，并将结果保存为一个新镜像。你可以使用 Ansible 作为 provisioner 来构建 Docker 镜像，如代码清单 3-11 所示。

```hcl
variable "ansible_connection" {
  default = "docker"
}

source "docker" "example" {
  image = "ubuntu:latest"
  commit = true
}

build {
  sources = ["source.docker.example"]
  provisioner "ansible" {
    playbook_file = "playbook.yaml"
  }
}
```

代码清单 3-11

`example.pkr.hcl`

创建 Packer HCL 配置文件后，你需要使用 `initialize` 参数读取文件，并使用 `build` 参数创建 Docker 镜像并将其推送到注册表。完整的命令类似于以下内容：

```bash
$ packer init .
$ packer build .
```

```
## 关键要点

Ansible 是自动化任何容器工作负载的优秀工具。你可以将自动化应用于容器，并以更安全的方式分发你的应用程序。在本章中，你了解了如何使用流行的、与发行版无关的 Flatpak 和 Snap 格式将自动化应用于 Web 服务器。在下一章中，你将深入探讨 Kubernetes 世界，并学习如何使用 Ansible 对其进行自动化。

# 4. 用于 K8s 任务的 Ansible

Kubernetes（也称作“K8s”）是一个编排平台，可实现容器管理的自动化。它可以轻松部署、扩展以及滚动更新服务和应用程序。Kubernetes 拥有一个充满活力的社区，因为它是一个开源项目。Kubernetes 最初由 Google 开发，现在由云原生计算基金会（CNCF）维护。该平台为微服务部署和云原生应用与服务（一种拥抱快速变化、大规模和弹性的系统设计方法论）构建了生态系统。容器、微服务、不可变基础设施和声明式 API 正是这种方法论的体现。

Kubernetes 提供了一种跨服务器集群大规模部署和管理容器化应用程序的方法。它通过提供一组 API 和工具来实现这一点，使用户能够定义其应用程序的期望状态（例如，一个容器应该运行多少个副本），然后自动部署和管理容器以达到该期望状态。

Kubernetes 旨在实现高可用性并提供自我修复能力，这意味着它可以自动从故障中恢复，并确保应用程序按预期运行。它还提供负载均衡、自动扩展和滚动更新，使用户能够轻松管理和扩展其应用程序和服务。

Kubernetes 常用于云原生环境，并得到众多云提供商的支持。主要参与者是亚马逊云服务（AWS）、微软 Azure 和谷歌云平台（GCP）。如图 4-1 所示，Kubernetes 也广泛用于本地环境和混合云部署。

![](img/541143_1_En_4_Fig1_HTML.png)

一个流程图。它展示了 Kubernetes 项目的时间线如下：2014 年，谷歌。2015 年，CNCF。2016 年，主流。2017 年，企业级。2018 年，KubeCon。

**图 4-1** Kubernetes 项目时间线

Kubernetes 由谷歌于 2014 年启动。其前身称为 Borg，是谷歌为自动管理其服务集群而创建的分布式集群管理器。随着云计算的出现，手动管理工作负载变得几乎不可能，应用常规范式也变得几乎不可能。Docker 公司提出了一种解决方案，能够非常轻松地进行伸缩并立即获得收益。Docker 的主要优势是创建一个可以以相同方式在本地、远程机器或云中执行的软件包。

Docker 成功地弥合了开发者和运维人员之间的鸿沟。Docker 解决了打包软件并使其在不同平台上可用的问题。容器可以支持任何编程语言：Ruby、Python、Java、C、C++ 等等。

管理工作负载还需要更多东西，这就是 Kubernetes 被创建的原因。在谷歌创新整个行业的时候，这是一种颠覆性的方法。官方项目于 2014 年 6 月 10 日公开宣布，并拥有大量追随者，并于同日全球最大的容器盛会 DockerCon 上发布。1.0 版本适用于 Web 应用风格的无状态低扩展性系统。最初的谷歌开发团队规模很小：Tim Hockin、Kelsey Hightower、Craig McLuckie、Joe Breda、Brian Grant、Xiaohui Chen，以及最初的管理者 Chen Goldberg。

Mesos 具有更好的调度功能，因此，当时像 Netflix、Airbnb 和 Apple 这样的公司都在寻找一种更成熟的、能够扩展到 10,000 个实例的解决方案。从那以后发生了很多变化，这个项目发展到了今天的样子。回顾过去，Docker 和 Kubernetes 之间的关联看起来是不可避免的，但在当时并不那么清晰。

最好的部分是，谷歌创建了 Kubernetes 容器编排平台并将其作为开源项目发布。比以往任何时候都多的公司为该项目的贡献。他们创建了其背后的开源社区，并建立了一个事实上的标准。其核心部分是用 Go 编程语言编写的。

Kubernetes 的构建方式被称为承诺理论（Promise Theory），它确保了你可以运行容器而无需担心底层的复杂性。尽管如此，它完全抽象于硬件以及生命周期中可能发生的任何可能故障。这意味着，当一个 Kubernetes 集群存活时，它可能随时被破坏，但 Kubernetes 的职责是确保应用程序始终运行并为你的流量提供服务。另一项重要技术是位于 Docker 之上的声明式层。

OpenShift 于 2010 年作为平台即服务（PaaS）启动，用于运行容器。谷歌和红帽在开源项目上进行了合作。Clayton Coleman 是当时来自红帽的第一位贡献者。与其他编排技术（Docker Swarm 和 Mesos）相比，Kubernetes 的关键优势在于它从一个全新的项目开始，其愿景是构建一个为企业用户设计的平台，并拥有大量的扩展可能性。这一愿景迅速激发了工程师们的热情，他们立即认识到其工作流程的价值。

Kubernetes 最受赞赏的特性是它拥有一个简洁的 API，可以管理容器工作负载并在多台计算机上运行。一旦引入网络，跨容量的部分故障模式和不同的调度约束就变得可用。

Kubernetes 的杀手级应用是 Pokémon Go，这是由 Niantic 开发并在谷歌 Kubernetes 引擎（GKE）上运行的热门增强现实游戏。自从他们于 2016 年 7 月推出后，他们遭遇了预期 50 倍的负载量。Kubernetes 能够满足需求，尽管当时这颇具挑战性，它推动了基础设施的极限。

在 2017 年的 DockerCon 上，Docker 宣布正式支持 Kubernetes，这标志着两个产品成功合作的开始。在此公告之后，许多竞争对手都拥抱了 Kubernetes：Mesos、Docker 和 Pivotal。到 2017 年底，亚马逊云服务推出了 Kubernetes 产品。

这是官方信号，表明 Kubernetes 将在市场立足。其主要驱动力可能是支持 Kubernetes 的充满活力的社区。使用容器和 Docker 的开发者体验非常容易，吸引了新人。这是一个超越了用户案例预期的产品。

在您的组织中采用 Kubernetes 的一些成功案例包括：提高速度、效率、可移植性、扩展能力以及降低延迟。好处包括：生产负载增长放缓、流量增加无故障、达成服务水平协议（SLA）、平均修复时间（MTTR）改善、成本节约、加载时间缩短、硬件利用率提高、本地数据中心和混合云环境的集成、海量活跃客户、每秒高事务处理量、每日平滑的生产发布、安排更多 COVID-19 检测、重新设计和标准化 CI/CD 流水线，以及缩短软件开发时间。

## Kubernetes 对象

部署任何 Kubernetes 对象的基本单元是 **Pod**。Pod 包含一个或多个容器。通过扩缩 Pod 可以轻松扩展应用程序。Pod 在 Kubernetes 的 **工作节点** 上执行。所有工作节点的集合称为 **数据平面**，因为它们负责运行您的应用程序。

`Service` 是一种以逻辑方式暴露应用程序并连接 Pod 的方法，无需担心 Pod 的内部 IP 地址。

要部署 Pod，您可以在 Kubernetes 中使用 `PodSpec`，这是一个简单的 YAML 文本文档（也称为 YAML 清单），是 Kubernetes 部署 Pod 的蓝图。最重要的指令是在 `spec` 区域中指定的镜像，它定义了要使用的镜像。DockerHub 通常是默认的容器镜像仓库，因此您可以直接指定 `ubuntu:22:10`。要指定其他容器镜像仓库，您需要提供完整的 URI 和镜像名称。

Pod 是临时的，这意味着当 Pod 被终止或销毁时，您将丢失数据。

`Volumes` 用于持久化存储 Pod 的数据。卷可以被任何其他 Pod 连接使用。您在 `PodSpec` 的 `spec` 区域中指定卷。

您可以挂载多种网络存储协议，例如，NFS、SMB、CephFS、Lustre、GlusterFS、JuiceFS 和 OpenEBS。这由 Kubernetes 的容器存储接口 (CSI) 驱动支持。CSI 驱动可用于流行的存储设备（NetApp、Synology、HP、Cisco HyperFlex、Dataatom-Infinity、Datera、Dell EMC（PowerMax、PowerScale、PowerStore、Unity 和 VxFlexOS）、HPE、HPE Ezmeral、华为存储、IBM 块存储、IBM Spectrum Scale、IBM Cloud 块存储 VPC、Intel PMEM-CSI、HP TrueNAS，以及众多云存储服务（AWS 弹性块存储、AWS 弹性文件系统、AWS FSx for Lustre、Azure Blob、Azure 磁盘、Azure 文件、cloudscale.ch、GCE 持久磁盘、Google Cloud Filestore、Google Cloud 存储、Hetzner 云卷、HyperV、oVirt、腾讯云块存储、腾讯云文件存储、腾讯云对象存储、vSphere 等）。

`ConfigMap` 文件以键值对数据库的形式保存配置。

`Secret` 是一种存储敏感信息（如用户名、密码、SSH 密钥和密钥对）的方式。请注意，`Secrets` 是 base64 编码的，但未加密。

集群内的 `Namespaces` 允许对应用程序的公共资源进行逻辑分组，并为访问资源设置用户角色权限以及设置限制。如果未指定，您的资源将在 `default` 命名空间下创建。

`Deployment` 通常用于部署 Pod，而无需直接处理 Pod。在 `Deployment` 内部，您可以添加 `ReplicaSets` 来指定期望的 Pod 数量，并确保 Pod 的数量与部署应用程序或服务所需的数量匹配。您还可以为 Pod 设置标签，使其易于识别。如果 Pod 因任何原因终止，`Deployment` 会启动另一个 Pod 副本，以维护 `ReplicaSets` 所需的 Pod 数量。

`ResourceQuota` 为每个命名空间设置 CPU 或内存资源的硬性请求和限制。每个 Pod 的资源请求和限制都会根据这些硬性限制进行验证。

您可以使用污点（taints）设置一些特殊设置，污点是工作节点的设置。容忍度（Tolerations）设置在 Pod 上，并且应与工作节点上的设置匹配。

亲和性（Affinities）为控制平面的节点调度和执行指定属性。例如，Amazon Web Services 的实例类型或可用区。

`DaemonSet` 与没有 `ReplicaSet` 的 `Deployment` 非常相似。日志收集器是 `DaemonSet` 的一个常见用例。

### 控制平面 vs 数据平面

Kubernetes 节点分为两种类型：控制平面和数据平面（参见图 4-2）。区别在于用于管理 Kubernetes 集群的节点（控制平面）和用于执行用户请求的节点（数据平面）。

![](img/541143_1_En_4_Fig2_HTML.png)

一个流程图展示了控制平面和数据平面。用户界面和 CLI 通过 API 服务器、调度器、控制器管理器以及 etcd 到达控制平面。然后流向工作节点 1 和 2。每个工作节点包含 3 个 Pod、容器引擎、`kubelet` 和 `kube-proxy`。

图 4-2
控制平面与数据平面对比

Kubernetes 控制平面至少有两个 API 服务器节点和三个 `etcd` 节点。Kubernetes 会自动检测并修复不健康的控制平面节点，以保证服务的连续性。数据平面是一组工作节点，您可以在其中分配 Kubernetes 资源。工作节点通常简称为 **节点**。

控制器管理器（在控制平面内运行）在 Kubernetes 集群中持续运行，因为它负责将集群维持在期望状态。每次您向 Kubernetes 发送命令时，都是在向控制器管理器表达意图或愿望，它会检查您是否被允许执行操作以及是否有足够的资源来执行该操作。云控制器将您的愿望转换为针对每个云提供商的请求。调度器指定在哪里为您的 Kubernetes 资源分配资源。这些命令通过 RESTful API 执行。

集群可以使用多种容器运行时引擎来执行您的容器。最常用的是 Docker 和 Podman，但您的配置可能因使用场景而异。

`kubelet` 是一个至关重要的进程，它在工作节点上直接连接到控制平面节点的 API 服务器。

Kubernetes Operator 使您能够为集群指定自定义资源清单。

### kubectl

`kubectl` 命令行工具与 Kubernetes 集群和 Kubernetes 对象进行交互。默认情况下，它与 `default` 命名空间进行交互。

在接下来的章节中，您将创建一个简单的 `nginx` 部署和服务，以在您的 Kubernetes 集群中部署 Nginx Web 服务器。

`kubeconfig` 配置文件是读取连接到 Kubernetes 集群参数的默认身份验证方法。该文件名为 `config`，存储在您主目录下的 `.kube` 目录中。该文件是一个 YAML 文档，包含 Kubernetes 主机名、Kubernetes API 服务器端点、证书颁发机构数据、用户名和身份验证方法。此配置文件通常由您的 Kubernetes 管理员团队提供。更多详细信息请参见“Ansible 故障排除”部分。

注意

您还可以使用以下命令在 Pod 内运行 shell（Linux 通常为 bash）进行调查：

```

```
kubectl exec -it nginx-pod -n ansible-examples -- /bin/bash
```

```
其中`nginx-pod`是Pod名称，`ansible-examples`是命名空间名称。运行该命令后，您将在容器内获得一个由命令行输出中的`#`确认的根shell，类似于：`bash-5.0#`

### GitOps 持续部署

世界各地的开发者都认识到，尽早测试代码库是一项DevOps原则。每次将代码发送到服务器时，启动测试套件来测试代码是一种常见做法。在幕后，会创建一个代码流水线，以便在SCN仓库（通常是Git）的每次代码提交（`commit`）时启动测试。

一种更现代的方法是使用“流水线即代码”通过源代码来定义部署流水线。

与所有“即代码”模型一样，流水线即代码模型具有许多优势：

-   **版本追踪**：变更会被追踪，团队可以使用当前版本或回滚到之前的配置版本。
-   **审计跟踪**：透明度是所有利益相关者、外部审计人员和开发者的关键优势；它展示了代码的每一次更改以及由谁更改。
-   **易于协作**：代码是唯一真实来源，所有利益相关者都可以建议更改、改进、更新或删除。
-   **知识共享**：利益相关者共享最佳实践，使用模板和流行的设计模式，并共享代码片段，以便团队相互学习。

持续集成 (CI) 使得每次变更（每次Git提交）时都能测试应用程序。这是一种通过由钩子触发的自动化流水线实现的常见最佳实践。错误会被尽早检测和纠正，增量的变化是微小且渐进的。

当任何新的代码更新或变更通过严格的自动化测试流程时，组织可以加快发布流程。

在持续集成 (CI) 构建成功后，会执行一个包含大量集成测试的测试套件。软件自动化的下一阶段是持续交付 (CD)。

持续交付 (CD) 负责发布和部署流程。一个完全自动化的CI/CD工作流，通过利用DevOps方法论，能够在组织中实现更频繁、更可靠的发布流程。

结合Git仓库，Kubernetes实现了GitOps的使用场景。你可以管理存储在其中的Kubernetes清单文件。GitOps方法的主要用例是在更新或安装新应用程序时允许系统收敛。

## Jenkins

Jenkins Pipeline是集成CI/CD和GitOps最常用的开源选择。

Jenkins Pipeline是一个插件套件，允许Jenkins用户在`Jenkinsfile`中定义Jenkins任务。`Jenkinsfile`是一个文本文件，用于定义Jenkins Pipeline，并会被检入源代码管理。在Jenkins Pipeline中，你可以定义一系列按特定顺序执行的任务，称为阶段。例如，你可能有一个从版本控制系统检出代码的阶段，另一个构建代码的阶段，以及另一个运行测试的阶段。每个阶段由一个或多个步骤组成，这些步骤是在阶段上下文中执行的单个任务。Jenkins Pipeline的主要优势之一是，它是为Jenkins软件设计的，使用Groovy编程语言在`Jenkinsfile`中以声明式语法编写。声明式语法更易于读写，而脚本式语法则提供了更大的灵活性。

你可以在单个`Jenkinsfile`中定义整个构建过程，该文件可以进行版本控制并在团队成员之间共享。这使得管理和追踪构建过程随时间的变化变得容易，并允许你自动化整个构建和部署过程。

世界各地的开发者和系统管理员每天都会创建`Jenkinsfile`来自动化他们的任务，将它们存储在源代码管理系统 (SCM) 中，并通过Jenkins服务器执行它们。`Jenkinsfile`是部署如何执行的唯一真实来源 (SSOT)。使用Jenkins Pipeline的优势在于工作流的可预测性，以及能够将结果分享给所有相关利益相关者。

## VMWare Tanzu Application Platform

VMWare Tanzu Application Platform是一种平台即服务 (PaaS) 解决方案，使组织能够在Kubernetes之上开发、部署和管理应用程序。它提供了一套工具和服务，允许开发者专注于构建他们的应用程序，而无需担心底层基础设施。

以下是VMWare Tanzu Application Platform的一些关键特性：

-   它基于Kubernetes开源平台构建，使得跨环境以一致的方式管理和扩展应用程序变得容易。
-   它提供了一系列预构建的服务和工具，例如数据库、消息队列和监控，可以轻松集成到应用程序中。
-   它包括一系列用于开发、测试和部署应用程序的工具，例如集成开发环境 (IDE)、持续集成/持续交付 (CI/CD) 平台，以及用于存储和共享Docker镜像的注册表。
-   它提供了一系列安全和合规特性，包括静态和传输中的数据加密，以及强制执行资源访问策略的能力。

总的来说，VMWare Tanzu Application Platform旨在帮助组织在云原生环境中轻松构建、管理和部署应用程序。一些组织在其部署中使用VMWare Tanzu Application Platform来代替Jenkins。

## 搭建你的实验室

创建一个实验室来试验Kubernetes集群对于测试代码、创建新配置或试验Kubernetes平台的升级非常方便。控制平面协调你集群的所有活动。对于生产级Kubernetes集群，通常建议至少使用三个节点。如果一个节点宕机，由于`etcd`和控制平面实例丢失，冗余性会受到损害。开发者通常会添加更多控制平面节点来减轻这种风险。

从头开始创建一个Kubernetes集群，即使可行，也是一项艰巨的任务，而且有更好的方法来节省时间，而不是重新发明轮子。Minikube和Kubespray是部署Kubernetes集群的便捷软件方法。Minikube软件在非生产实验室集群中很流行，而Kubespray更侧重于在云提供商上部署Kubernetes。

你可以将Kubernetes集群部署在物理机或虚拟机上。如果这些都没有，云提供商通常提供大量的可用资源，并且通常有免费试用机会。

### 虚拟机

在家庭实验室中，你可以使用一台旧的裸机笔记本或一些虚拟机。对于管理虚拟机，有许多虚拟机监控程序软件（也称为虚拟机监视器，`VMM`或虚拟化器）可供选择。该平台将物理资源分配给虚拟机（见图 4-3）。

![](img/541143_1_En_4_Fig3_HTML.png)

一幅图展示了两个层级中的两种虚拟机监控程序。类型 1 原生包括客户操作系统、虚拟机监控程序和硬件。类型 2 托管包括客户操作系统、虚拟机监控程序、操作系统和硬件。

**图 4-3**
类型 1 与类型 2 虚拟机监控程序对比

现代操作系统中有大量虚拟机监控程序软件可供选择。以下名称可能比较熟悉：`Microsoft Hyper-V`、`Oracle Virtualbox`、`VMWare ESX(i)`、`KVM`、`Xen`、`QEMU`、`LXC`、`Proxmox`和`Parallels Desktop for Mac`。

具体步骤因软件而异，但都涉及决定为虚拟机分配多少物理资源、创建虚拟机（“客户”系统），并像一台虚拟计算机一样运行。一旦操作系统安装完毕，你就可以安装所有Kubernetes组件。这可能是一个漫长的过程，因为你需要从头开始手动下载并安装所有不同的开源组件，并匹配不同的版本。这项任务对某些人来说可能很有趣，但对大多数人来说却很困难。接下来的章节将讨论一些解决方案，帮助你无需花费数月时间从头构建，即可在实验室或生产环境中快速启动一个Kubernetes集群。

## 树莓派

树莓派是一个流行的小型单板计算机（SBC）系列。树莓派 4B 型号（见图 4-4）是本书编写时的最新型号。

![](img/541143_1_En_4_Fig4_HTML.jpg)

一张树莓派 4B 型号的照片。部件包括一个强大的处理器、USB 电源、Micro HDMI 端口、USB 2 和 3、内存以及千兆以太网。

**图 4-4**
树莓派 4B 型号 版权：Michael H. (Laserlicht) / Wikimedia Commons / CC BY-SA 4.0^(¹)

它由英国的树莓派基金会与博通公司合作开发。该项目的初衷是在学校和发展中国家教授计算机科学。低廉的价格（从 35 美元起）推动了最初型号的普及。其关键优势在于模块化、开放的设计，以及ARM处理器的低能耗。它还提供一些前沿技术：快速的ARM处理器、从 1 GiB 到 4 GiB 的内存、通过USB 3.0和千兆以太网实现的高速数据传输、板载无线网络连接、蓝牙 5.0，并支持两个4K HDMI显示器。它广泛应用于智能家居中心、游戏主机、机器人核心、媒体服务器、VPN服务器、家用计算机等领域。

购买一批树莓派迷你计算机构建一个用于实验的家庭实验室是可行的，而且相对经济。如今，它们有多种型号（不同内存、eMMC、无线功能），销往全球各地。使用最新的树莓派Compute Module 4集群板进行集群实验非常有趣，这是一款精简版，没有任何连接器，起售价为 25 美元。近年来，一些有趣的底板越来越流行，它们可以插入并使用树莓派Compute Module作为集群或服务器群。Jeff Geerling因其在YouTube上测试和众筹集群板项目而走红。在树莓派上安装Kubernetes软件通常通过SSH终端界面进行。请记住，树莓派处理器采用ARM处理器架构，这可能与你主计算机使用的架构不同。在单个树莓派或树莓派集群上安装Kubernetes有许多替代方法。这取决于你对Kubernetes的经验；其中，最简单的方法是`MicroK8s`。它只需使用`microk8s` snap（经典限制模式）进行部署，并通过`microk8s`命令行工具进行交互。你可以启动和停止集群，节省电量，并使用`microk8s start`和`microk8s stop`命令行。你可以使用`microk8s status`命令验证状态：`running`或`not running`。你可以启用一些Kubernetes功能，例如Kubernetes Dashboard（见图 4-5），使用`microk8s enable dashboard`命令。还有更多功能可用：`rbac`、`dns`、`registry`、`istio`、`helm`、`ingress`、`prometheus`、`hostpath-storage`等。启用后，可以使用`microk8s dashboard-proxy`命令访问Kubernetes Dashboard。只需将以下行添加到`/boot/firmware/cmdline.txt`文件中，即可在内核引导时启用`cgroup`，因为在ARM平台上它默认是禁用的：

```

cgroup_enable=memory cgroup_memory=1

![](img/541143_1_En_4_Fig5_HTML.jpg)

一张截图展示了 Kubernetes Dashboard 标签页。左侧面板有一个菜单列表。关于菜单已被选中。右侧提供了 Dashboard 版本的详细信息。

**图 4-5**
microk8s Kubernetes Dashboard

### Kubespray

`Kubespray` 项目专注于在云提供商上部署 Kubernetes 平台：亚马逊云服务（AWS）、微软 Azure、谷歌云平台（GCP）、OpenStack、VMWare vSphere、Equinix Metal、甲骨文云基础设施（实验性）以及裸机。当你想要部署一个集群，又不想手动编译整个 Kubernetes 生态系统时，`Kubespray` 是首选。`Kubespray` 能够利用 Ansible（Playbook 和清单）、配置工具和平台知识，通过简单的配置管理来部署 Kubernetes 集群。

结果如下：

- 集群高可用性
- 模块化（网络插件之间选择）
- 支持大多数流行的 Linux 发行版，包括 Kinvolk 的 Flatcar Container Linux、Debian、Ubuntu LTS（16.04、18.04、20.04、22.04）、RHEL/CentOS/Oracle Linux（7、8、9）、Fedora（CoreOS、35、36）、openSUSE（Leap 15/Tumbleweed）、Alma Linux/Rocky Linux（8、9）、Kylin Linux Advanced Server V10 和 Amazon Linux 2
- 经过 CI/CD 测试
- Kubernetes 版本 1.22+、Ansible v2.11+、Jinja 2.11+ 和 `python-netaddr`

安装过程的第一步是在 `inventory/mycluster` 文件中设置集群 IP，如清单 4-1 所示。

```
node1 ip=10.3.0.1

node2 ip=10.3.0.2

node3 ip=10.3.0.3

[kube_control_plane]

node1

node2

[etcd]

node1

node2

[kube_node]

node2

node3

[k8s_cluster:children]

kube_node

kube_control_plane
```

**清单 4-1**
Kubespray `inventory/mycluster` 文件

你可以使用以下文件为 Ansible 组 `all` 和 `k8s_cluster` 自定义变量：

- `inventory/mycluster/group_vars/all/all.yml`
- `inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml`

一切配置完成后，你可以执行 playbook 来设置你的节点：

```
$ ansible-playbook -i inventory/mycluster --become --become-user=root cluster.yml
```

输出信息很长，执行时间取决于你硬件的性能。执行成功后，你将得到一个可以随时使用的 Kubernetes 集群。

### OpenShift Local

`OpenShift Local`（原名`CodeReady Containers`）是一种在虚拟机中快速部署实验室用 OpenShift 集群的简易快捷方式，整个过程只需几分钟。

该部署仅用于本地实验室及测试目的，因为其设计为临时性环境。控制平面和工作节点内嵌在单节点虚拟机中。它支持多种操作系统：`Red Hat Enterprise Linux`/`CentOS x86_64`（7、8 和 9 版本）、最新的两个稳定版`Fedora`、`Windows 10 x86_64 Fall Creators Update`（1709 及以上版本）以及`macOS`（`BigSur 11+`，支持 Intel 芯片 x86_64 或 Apple Silicon arm64）。最低资源要求为 4 个 vCPU、8 GiB 内存和 35 GiB 存储空间。基于`Podman`容器运行时的特殊版本专为 Apple Silicon arm64 SoC 处理器（M1、M1 Pro、M1 Max、M1 Ultra、M2 等）设计，需要 2 个物理 CPU 核心、2 GiB 可用物理内存和 35 GiB 存储空间。

在编写本书时，最新版本是 2.12，基于`Red Hat OpenShift Container Platform 4`。对于其他 OpenShift Container Platform 使用场景（如云、数据中心、无外设或多开发者环境），应使用完整的 OpenShift 安装程序。

这是一个精简版的 OpenShift 版本，具有以下限制：

-   单节点：控制平面和工作节点
-   运行在虚拟机中：与外部网络配置不同
-   升级路径：除了下载更新版虚拟机外，不支持其他升级路径
-   集群监控运算符：不可用且已禁用

您可以通过 Red Hat 官方网站（[`https://console.redhat.com/openshift/create/local`](https://console.redhat.com/openshift/create/local)）开始下载`crc`命令行工具。在 Windows 和 macOS 上，提供了引导安装程序，操作简单直观；只需按照工作流程操作即可，如图 4-6 所示。

![](img/541143_1_En_4_Fig6_HTML.jpg)

屏幕截图显示了 Red Hat OpenShift Local 的安装窗口。左侧面板是一个选项列表，其中“目标选择”选项被选中。右侧是选中的选项：“为此计算机的所有用户安装”。右下角有“返回”和“继续”按钮。

**图 4-6** macOS 上的 OpenShift Local 引导安装

成功安装后，您可以从终端运行`crc`命令行工具，并继续 OpenShift Local 的设置。您可以下载最新版本的 OpenShift Local 虚拟机，并将其存储在当前用户的`.crc`目录下。然后使用以下命令进行引导：

```
$ crc setup
```

当前，下载的虚拟机大小为 3.09 GiB，解压后需要 31 GiB 存储空间。成功下载后，即可启动环境。它会创建本地唯一的`*.crc.testing`域名，以提供使用`172.x.y.z`开头的本地 IPv4 地址范围来测试容器。

```
$ crc start
```

首次启动需要更多时间，因为所有初始化工具以及 Kubernetes 运算符都需要运行。您可以随时使用`status`参数验证 OpenShift Local 集群的运行状态：

```
$ crc status
```

您可以通过命令行使用`oc`命令行工具（类似于`kubectl`）以及 API 端点（[`https://api.crc.testing:6443`](https://api.crc.testing:6443)）访问 OpenShift Local 集群，或者通过位于[`https://console-openshift-console.apps-crc.testing`](https://console-openshift-console.apps-crc.testing)的 Web 控制台访问。

在集群运行时，使用`oc`命令的`oc-env`参数，可以配置与 OpenShift Local 集群交互所需的变量以及`oc`命令行工具的路径。通常将此项与`eval`终端表达式结合使用：

```
$ eval $(crc oc-env)
```

在设置过程中会自动创建两个具有不同权限的用户：

-   管理员：用户名为`kubeadmin`，密码为自动生成。例如，`zc3Qx-ejEii-KALgK-5pbYU`
-   标准用户：用户名为`developer`，密码为`developer`

要登录 OpenShift Local 集群，只需提供所需的用户名（`-u`参数）和密码（`-p`参数）：

```
$ oc login -u developer -p developer https://api.crc.testing:6443
```

或者，您可以使用从 OpenShift 控制台获取的令牌：

```
$ oc login --token=sha256~xxxxxx --server=https://api.crc.testing:6443
```

您可以使用以下命令检查当前登录的用户：

```
$ oc whoami
```

OpenShift Local 集群内部还包含一个容器镜像仓库。使用相同的用户，您可以通过 Web 地址访问 OpenShift Local 仪表板（如图 4-7 所示）。其地址为[`https://console-openshift-console.apps-crc.testing`](https://console-openshift-console.apps-crc.testing)。

![](img/541143_1_En_4_Fig7_HTML.png)

屏幕截图显示了 Red Hat OpenShift 的网页。左侧面板有菜单，其中“项目”菜单被选中。中央屏幕的项目区域高亮显示了文字“欢迎使用 OpenShift”。下方是 5 行说明文字。

**图 4-7** OpenShift Local 控制台

### hetzner-ocp4

当您的目标云提供商是 Hetzner 时，您可以使用`RedHat-EMEA-SSA-Team`团队的`hetzner-ocp4`项目（[`https://github.com/RedHat-EMEA-SSA-Team/hetzner-ocp4`](https://github.com/RedHat-EMEA-SSA-Team/hetzner-ocp4)）。它将在 Hetzner 的 CentOS 根服务器裸机服务器上部署并使用`Red Hat OpenShift Container Platform 4`环境作为沙盒。目前，它支持`CentOS Stream 8`、`Red Hat Enterprise Linux 8`和`9`。

该工具依赖`Ansible`来配置、安装、启动、停止和删除`Red Hat OpenShift Container Platform 4`集群，使用“Let’s Encrypt”项目更新 SSL 证书，并设置公共 DNS 记录。当前工具允许使用三种开箱即用的 DNS 提供商（AWS Route53、Cloudflare、DigitalOcean 和 GCP DNS），或设置一些环境变量（Azure、CloudFlare、Gandi 和 TransIP）。

## 使用 Minikube 创建集群

最简单、最小的 Kubernetes 集群仅包含一个节点。显然，这种配置足以用于工作站实验室，但无法满足生产环境的需求，因为生产环境需要更多节点来保证高可用性。

`Minikube` 是一个轻量级 Kubernetes 的 Go 语言实现，它会在你的本地机器上创建一台虚拟机，并部署一个单节点的简单集群。`Minikube` 支持最新的操作系统——Linux、macOS 和 Windows。

首先，你需要全新安装一个现代操作系统，例如来自官方仓库的 Ubuntu 22.04 LTS。在安装过程中，配置会启用附加软件包 `openssh` 和 `docker`。请确保在 SSH 设置选项中启用 **Allow Password Authentication over SSH** 命令。这可以简化初始配置，但你也可以随时切换到 PKI 认证。

你需要安装 `minikube` 命令行工具。一旦成功安装，你可以通过输入以下命令来启动 `minikube`：

```
$ minikube start
```

该工具在底层会下载最新的 Kubernetes 镜像并设置一台虚拟机；例如，使用 VirtualBox 配置 2 个 CPU、2 GiB 内存和 20 GiB 存储。在虚拟机内部，该工具会下载 Minikube ISO，设置一个虚拟 IP 地址，配置 Docker 容器运行时，下载 `kubelet` 和 `kubeadm`，启动 Kubernetes 集群，配置集群权限，并验证组件健康状态。

你也可以通过指定所需的内存量（以 MiB 为单位）和 CPU 数量，来启动 `minikube` 并分配更多或更少的资源：

```
$ minikube start --memory=8192 --cpus 2
```

![](img/541143_1_En_4_Fig8_HTML.jpg)

一张截图展示了 `minikube` 命令的 17 行输出。第 1 行的命令为 `minikube start`。

图 4-8

`minikube start` 命令行输出

这将产生如图 4-8 所示的输出。

分配更多资源通常会带来更快的环境，以及更多作为数据平面进行实验的空间。尽管如此，你仍应在可用物理资源范围内进行权衡。建议至少分配 1 GiB 内存来处理操作系统/虚拟机的开销。Kubernetes 所需的最小内存量为至少 2048 MiB。推荐配置需要四个 CPU、10 GiB 内存，以及所需大小的存储空间。

另外，你也可以通过如下配置来设置内存和 CPU 设置：

```
$ minikube stop
$ minikube config set memory 8192
$ minikube config set cpus 4
$ minikube start
```

启动后，你可以开始通过 `kubectl` 命令发送指令来执行你的 Kubernetes Pod、Service、Deployment 等。

如你所见，所有控制平面和 Worker 节点都运行在同一台机器上。你可以使用 `kubectl` 命令和 `get nodes` 参数进行验证。输出显示只有一个名为 `minikube` 的节点，状态为 `Ready`，角色为 `control-plane,master`，并带有正在运行的 Kubernetes 版本。

此外，`minikube dashboard` 命令会启用 Kubernetes Dashboard 和代理，并返回连接用的 URL。

结果是在当前浏览器中打开一个仪表板，如图 4-9 所示。

![](img/541143_1_En_4_Fig9_HTML.jpg)

一张截图展示了 Kubernetes 仪表板标签页。左侧面板有一个菜单列表，其中在集群菜单下选中了“事件”选项。中央屏幕有一个事件表格，按 6 列 9 行列出。

图 4-9

`minikube` Kubernetes Dashboard

## Kubeadm

`Kubeadm` 是一个用于构建 Kubernetes 集群的工具，它遵循最佳实践“快速路径”来创建集群生命周期管理、自托管布局、动态发现服务等领域知识。

它提供了一个简单的 `kubeadm` 命令行工具，具有以下选项：

- `init`，设置初始的 Kubernetes 控制平面节点。
- `join`，设置一个额外的 Kubernetes 控制平面节点并将其加入集群，或作为一个 Worker 节点加入。
- `upgrade`，将 Kubernetes 集群升级到更新版本。
- `reset`，撤销 `init` 或 `join` 对当前主机所做的任何更改。

### K3s 轻量级 Kubernetes

`K3s` 是一个 CNCF 沙箱项目，创建于 2020 年，最初由 Rancher Labs 开发，并打包为单个二进制文件，占用空间非常小（<100 MB）。它创建一个易于安装、运行和自动更新的 Kubernetes 集群，适用范围从 Raspberry Pi 到 AWS a1.4x large 32 GB 服务器。它非常适用于物联网（IoT）、边缘计算和 ARM 处理器。其轻量级存储后端基于 `sqlite3`，并可通过 `etcd3`、`MySQL` 和 `PostgreSQL` 进行扩展。`K3s` 可以在容器中运行，也可以作为原生 Linux 服务运行。借助 Rancher 和 `K3s`，你可以通过一个 GitOps 持续交付管道管理超过 1000 个边缘集群。

当集群启动并运行后，你可以使用简单的命令与之交互。

```
$ export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
```

像往常一样，你可以使用 `kubectl` 命令行工具与集群交互。例如，以下命令会显示集群中所有命名空间的所有 Pod：

```
$ kubectl get pods --all-namespaces
```

#### Kubernetes 升级

Kubernetes 拥有一个充满活力的社区，每年发布四个版本，因此预计每三个月就会有一个新版本。在撰写本书时，最新的 Kubernetes 版本是 1.26.1。用 Kubernetes 的术语来说，数值为主版本 1、次版本 26、补丁版本 1。主版本是指影响巨大、与过往版本不兼容的版本。次版本会引入新特性并弃用部分 API。补丁版本通常仅用于修复错误，控制平面会每月自动应用。版本 1.26 的 Kubernetes 生命周期从 2022 年 12 月 9 日正式发布并可用开始，于 2023 年 12 月 28 日进入维护模式，并将于 2024 年 2 月 24 日进入其官方生命周期结束阶段。参见图 4-10。

![](img/541143_1_En_4_Fig10_HTML.png)

一个流程图展示了 Kubernetes 的生命周期。流程依次为：开发阶段、正式可用阶段、维护阶段和生命周期结束阶段。

图 4-10

Kubernetes 发布生命周期

这些持续的升级确保了错误修复以及您集群上拥有最新的代码库和功能。您必须一次只升级一个次版本。您不能跨两个版本跳跃。请注意，您也无法回滚升级过程。

始终要为升级做好计划。仔细阅读文档、变更日志和发布说明，以了解是否有 API 项目将被弃用。最佳实践是创建一个检查清单，并确定由哪个团队执行升级。通常，安全、运维和基础设施团队会参与此操作。定义、测试并记录升级流程。制定一个回滚/回退计划，并了解如何执行该计划。您需要评估对您环境的影响，并在推广到生产环境之前在开发环境（Dev）和用户验收测试环境（UAT）中进行测试。可能会发生轻微的服务中断，因此通知您的组织或业务连续性主管是一个好主意。

如果某个升级不能满足您组织的需求，并且您需要之前的版本，那么您需要启动一个新版本并恢复您的数据。定义当 Kubernetes 的版本之间存在冲突时应如何处理。

您应该始终从控制平面开始升级，只有当其运行正常后，再升级数据平面（当使用托管工作组时）。节点和附加组件可以在控制平面成功升级后进行升级。一个健全的升级流程会明确哪个团队负责，以及哪个团队在测试环境中进行测试。如果某些功能不如预期，要准备好 B 计划。一个分步记录的流程文档是与组织内同事分享的良好升级策略。测试您组织中使用的核心 API 始终是好的策略。识别 Kubernetes 集群中使用的 Operator、服务和附加组件的下游依赖关系，确定升级组件的正确顺序（先控制平面，后数据平面），并为 API 变更做好计划。

以下升级流程适用于使用 `kubeadm` 命令行工具安装的集群。对于使用其他工具安装的 Kubernetes 集群，其流程是相似的。

计划从升级控制平面节点开始。您需要逐个将节点设置为 `cordon`（隔离）和 `drain`（排空）离线状态，从而阻止调度并驱逐所有工作负载，升级 `kubelet` 和 `kubectl` 软件包，重启 `kubelet` 服务，然后使用 `uncordon`（取消隔离）使节点重新上线。

在升级控制平面节点之后，您可以升级工作节点。首先升级 `kubeadm` 工具，执行 `kubeadm upgrade node` 命令，将节点设置为 `drain`（排空）模式，升级 `kubelet` 和 `kubectl`，并重启 `kubectl` 进程，然后使用 `uncordon`（取消隔离）节点。

## 使用 kOps 创建集群

Kubernetes Operations (`kOps`) 部署了一个生产级的 Kubernetes 集群。它提供了安装、升级和管理功能，并使您能够偏好使用的云提供商。`kOps` 与您的云提供商支持的独特功能紧密集成，因此如果您知道在可预见的未来只会使用一个云提供商平台，那么它可能是一个更好的选择。

`kOps` 官方支持 AWS（亚马逊云服务）和 GCE（谷歌云平台）；对 DigitalOcean、Hetzner 和 OpenStack 提供 Beta 版支持；对 Azure 提供 Alpha 版支持。`kOps` 命令行工具支持 Linux、macOS 和 Windows 操作系统。

其主要优势如下：

- 支持试运行和自动幂等性
- 基于 YAML 清单的配置
- 支持 ARM64 的多架构

安装过程会根据目标云提供商平台而变化，但通常涉及使用带有一些参数的 `kops` 命令行工具。当为您的环境设置了相关变量后，`create cluster` 参数会实际创建 Kubernetes 集群。某些云提供商要求您预先为服务帐户设置权限。您可以自定义和更新集群配置，也可以验证集群的配置，以确保您的集群按预期工作。

## 为 Kubernetes 配置 Ansible

好消息是，有一个 Ansible 集合（collection）被设计用于与任何 Kubernetes 集群交互。在底层，所有这些资源都与 Kubernetes API 交互，并通过 Python 编程语言创建 Ansible 资源。

你可以使用 `kubernetes.core` Ansible 集合与 Kubernetes 集群交互。在撰写本书时，可用的资源如下：

* `helm`：使用包管理器 Helm 添加、更新和删除 Kubernetes 包
* `helm_info`：获取部署到 Kubernetes 集群中的 Helm 包的信息
* `helm_plugin`：添加、更新和删除 Helm 插件
* `helm_plugin_info`：获取关于你的 Helm 插件的信息
* `helm_repository`：添加、更新和删除 Helm 仓库
* `helm_template`：渲染 Helm Chart 模板
* `k8s`：与 Kubernetes (K8s) 对象交互
* `k8s_cluster_info`：获取 Kubernetes 集群、任何可用的 API 及其各自版本
* `k8s_cp`：向 Pod 复制文件/目录以及从 Pod 中复制文件/目录
* `k8s_drain`：为 Kubernetes 集群中的节点设置 `drain`、`cordon` 或 `uncordon`
* `k8s_exec`：在 Pod 中执行命令
* `k8s_info`：获取关于 Kubernetes 对象的信息
* `k8s_json_patch`：对现有 Kubernetes 对象应用 JSON 补丁操作
* `k8s_log`：从 Kubernetes 资源中获取日志
* `k8s_rollback`：回滚 Kubernetes 对象部署和 DaemonSet
* `k8s_scale`：为 Deployment、ReplicaSet、Replication Controller 或 Job 设置伸缩参数
* `k8s_service`：在 Kubernetes 上添加、更新和删除服务
* `k8s_taint`：为 Kubernetes 集群中的节点设置污点属性
* `kubectl`：在 Kubernetes 集群的 Pod 中执行命令（连接插件）
* `k8s_config_resource_namer`：为类型为 ConfigMap、Secret 的给定资源生成资源名称（过滤器插件）
* `k8s`：为一个或多个 Kubernetes 集群获取容器和服务，并按集群名称、命名空间、namespace_services、namespace_pods 和标签分组（清单插件）
* `k8s`：提供对范围完整的 Kubernetes API 的访问（查找插件）
* `kustomize`：使用 `kustomization.yaml` 文件构建一组 Kubernetes 资源（查找插件）

让我特别强调 `kubernetes.core.k8s` 模块，因为它可能是这个 Ansible 集合中最重要的一个。

`kubernetes.core` 集合不包含在 Ansible Core 中，Ansible Core 仅包含 `ansible.builtin` 集合。当你尝试使用系统中不存在的模块时，可能会遇到以下 Ansible 错误：

```
ERROR! couldn't resolve module/action 'kubernetes.core.k8s'.
```

你可以使用以下 `ansible-galaxy` 命令来验证 `kubernetes.core` Ansible 集合是否存在：

```
$ ansible-galaxy collection list
```

此命令会显示你系统中所有 Ansible 集合及其对应的版本。在撰写本书时，`kubernetes.core` Ansible 集合的最新版本是 2.3.2。

该集合要求你的系统中安装了 Python 3 和 `kubernetes` Python 库。如果它们不存在，你可以使用 PIP Python 包管理器手动安装它们。在大多数最新版本的 Linux 中，通过安装 `python3-pip` 包即可使用 `pip` 工具。安装 `PyYAML jsonpatch kubernetes` Python 库依赖项的命令如下：

```
$ pip3 install PyYAML jsonpatch kubernetes
```

```
当你想要与 Helm 包管理器交互时，你还需要 `helm` Python 库。但是，它使用了旧的 `setup.py install` 方法，而 `pip` 23.1 及更高版本不推荐使用此方法。你可以在 [`https://github.com/pypa/pip/issues/8559`](https://github.com/pypa/pip/issues/8559) 阅读更多信息；目前针对 Helm 包的解决方法是使用额外的 `--use-pep517` 参数。

```bash
$ pip3 install --use-pep517 helm
```

当 Python 依赖项满足后，你可以使用每个 Ansible 安装中都包含的 `ansible-galaxy` 命令行工具来手动或自动安装 Ansible 集合。

* `手动`：只需输入动作 (`collection install`) 后跟集合名称。完整的命令如下所示：
* `自动`：需要创建一个 `requirements.yml` 文件，这是一个特殊的 YAML 文件，其中包含要在目标系统上安装的所有 Ansible 集合的列表。请参见列表 4-2。

```bash
$ ansible-galaxy collection install kubernetes.core
```

```yaml
collections:
- name: cloud.common
- name: kubernetes.core
```

列表 4-2 `requirements.yml` 文件

你可以通过使用 `ansible-galaxy` 命令行工具指定 `-r` 参数来执行 `requirements.yml` 文件：

```bash
$ ansible-galaxy install -r collections/requirements.yml
```

在手动或自动安装 Ansible 集合过程之后，你的系统就配置好了，可以与 `kubernetes.core` Ansible 集合进行交互。

**提示**

`kubernetes.core` Ansible 集合支持 Ansible Turbo 模式。默认情况下，此功能是禁用的。它需要额外安装一个 `cloud.common` Ansible 集合。

`AnsibleTurboModule` 类继承自标准的 `AnsibleModule` 类，它会派生一个小的 Python 守护进程，模块逻辑在此 Python 守护进程内运行。结果是性能的显著提升，因为 Python 模块只加载一次，并且 Ansible 可以重用现有的经过身份验证的会话。在单个进程中运行的守护进程会暴露一个本地 UNIX 套接字用于通信，并在 15 秒后自行终止。你可以在 Ansible Playbook 的 Play 部分中使用环境语句将 `ENABLE_TURBO_MODE` 变量设置为 `true` 或 `1`。

成功安装 Python 和 Ansible 依赖项后，你需要执行集群的身份验证，以便通过命令行工具执行 API 请求。

对于 Kubernetes 集群，你需要 `kubectl` 命令行工具。有许多可用的选项，例如二进制文件或使用你喜欢的包管理器。例如，在 macOS 中，你可以将其下载为二进制文件、使用 Macports 或使用 Homebrew ([`https://brew.sh/`](https://brew.sh/))：

```bash
$ brew install kubernetes-cli
```

`kubectl` Linux 包有 DEB 和 RPM 包格式或二进制格式。在 Windows 中，你可以从网站下载并安装 `kubectl` 二进制文件，或使用 Chocolatey、Scoop 或 “winget” 包管理器。

对于 OpenShift 集群，则需要使用 `oc` 命令行工具。在安装了 Homebrew 的 macOS 中，你可以在包中找到它：

```bash
$ brew install openshift-cli
```

使用 Ansible 与 Kubernetes 结合时，你不需要修改 Ansible 配置文件 `ansible.cfg`。该文件允许你微调某些设置并启用自定义的 Ansible 插件。你还可以自定义系统中的目录路径。

### Ansible 故障排除

Ansible 的故障排除可能很困难，因为致命错误的根本原因通常与 Kubernetes 或 Ansible 的配置有关。当你尝试配置环境以与 Kubernetes 或 OpenShift 集群交互时，可能会出现以下错误。

#### 401 未授权

Kubernetes 通过身份认证插件，使用 bearer 令牌、客户端证书或身份认证代理来认证 API 请求。

当你尝试访问集群，但在执行某些代码时未使用授权令牌或使用了无效令牌，可能会遇到 Kubernetes 401 未授权的致命错误消息。

根本原因与 Kubernetes 身份认证相关，与 Ansible Playbook 或 Ansible 配置无关。可能是因为你未被授权访问该命名空间或资源，或者仅仅是因为你未通过身份认证。请记住，身份认证令牌会在指定时间后过期，因此你需要重新在 Kubernetes 集群中进行身份认证。

完整的致命错误消息类似如下：

```json
fatal: [localhost]: FAILED! => {"changed": false, "error": 401, "msg": "Namespace example: Failed to retrieve requested object: b'{\"kind\":\"Status\",\"apiVersion\":\"v1\",\"metadata\":{},\"status\":\"Failure\",\"message\":\"Unauthorized\",\"reason\":\"Unauthorized\",\"code\":401}\\n'", "reason": "Unauthorized", "status": 401}
```

### Kubernetes

在 Kubernetes 集群中，要获取有效的身份认证令牌，需要使用 `kubectrl` 命令行工具为集群配置上下文。

你可以先输入用户名和密码，然后使用以下命令将它们保存为凭据，从而获得有效的 Kubernetes 身份认证令牌：

```bash
$ kubectrl config set-credentials developer/foo.example.com –-username=developer --password=developer
```

其中：

- `kubectrl`：指定用于连接 Kubernetes 集群的命令行工具
- `config`：指定配置集群的操作
- `set-credentials developer/foo.example.com`：创建一个名为 `developer/foo.example.com` 的新凭据（我倾向于使用相同的集群名称，但你可以指定任意名称）
- `–-username=developer`：指定登录的用户名
- `--password=developer`：指定登录的密码

然后，你需要配置集群连接服务器：

```bash
$ kubectl config set-cluster foo.example.com –-insecure-skip-tls-verify=true –-server=https://foo.example.com
```

其中：

- `kubectrl`：指定用于连接 Kubernetes 集群的命令行工具
- `config`：指定配置集群的操作
- `set-cluster foo.example.com`：创建一个名为 `foo.example.com` 的新集群（你可以指定任意名称）
- `–-insecure-skip-tls-verify=true`：跳过 TLS 证书验证
- `–-server=https://foo.example.com`：指定集群 URI

然后，你可以将集群和凭据信息整合到一个上下文中：

```bash
$ kubectl config set-context default/foo.example.com/developer –-user=developer/foo.example.com –-namespace=default –-cluster=foo.example.com
```

```
其中：

- `kubectrl`：指定用于连接 Kubernetes 集群的命令行工具
- `config`：指定配置集群的操作
- `set-context default/foo.example.com/developer`：创建一个名为 `default/foo.example.com/developer` 的新上下文（你可以指定任意名称）
- `–-user=developer/foo.example.com`：跳过 TLS 证书验证
- `–-namespace=default`：指定默认命名空间（本例中为 default）
- `–-cluster=foo.example.com`：指定集群配置名称

然后，你终于可以使用此上下文并获取身份认证令牌：

```
$ kubectl config use-context  default/foo.example.com/developer
```

从现在开始，所有命令都将在此上下文中发送到你配置的 Kubernetes 集群。

## OpenShift

你可以使用 `oc` 命令并指定用户名和密码来登录 OpenShift 集群：

```
$ oc login -u developer -p developer https://api.openshift.example.com:6443
```

其中：

- `oc`：指定与 OpenShift 集群交互的命令行工具
- `login`：指定在集群中进行身份认证的操作
- `-u developer`：指定登录的用户名
- `-p developer`：指定登录的密码
- `https://api.openshift.example.com:6443`：指定集群 URI 和端口

除了用户名和密码，您还可以使用通过 OpenShift 控制台获得的令牌进行身份认证。成功登录 Web 用户界面后，只需在右上角菜单区域的用户名下选择“复制登录命令”，如图 4-11 所示。

![img/541143_1_En_4_Fig11_HTML.jpg](img/541143_1_En_4_Fig11_HTML.jpg)

截图显示了一个包含菜单的面板。一个下拉菜单，kube:admin，具有以下其他选项：复制登录命令、置于偏好设置之下以及登出。

图 4-11

OpenShift 控制台令牌生成

该令牌是一串 SHA256 格式的字母数字字符，显示在屏幕上的一个新窗口中，如图 4-12 所示。

![img/541143_1_En_4_Fig12_HTML.png](img/541143_1_En_4_Fig12_HTML.png)

截图显示了 OpenShift 中的 API 令牌。该页面有 3 行粗体文本，如下所示：1. 您的 API 令牌是，2. 使用此令牌登录，3. 直接针对 API 使用此令牌。每行都有一个包含详细信息的面板。

图 4-12

OpenShift 控制台令牌示例

令牌生成后，可通过命令行 `oc` 命令使用，如下所示：

```
$ oc login --token=sha256~xxxxxx --server=https://api.openshift.example.com:6443
```

其中：

- `oc`：指定与 OpenShift 集群交互的命令行工具
- `login`：指定在集群中进行身份认证的操作
- `--token=sha256~xxxxxx`：指定使用访问令牌
- `https://api.openshift.example.com:6443`：指定集群 URI 和端口

成功进行身份认证后，身份认证令牌会存储在本机的 `.kube` 目录下的 `config` 文件中。你可以在终端中使用 `KUBECONFIG` 环境变量自定义文件名和路径。

```
$ export KUBECONFIG=/home/devops/.kube/config-developer
```

同样地，你应该通过在 Ansible Playbook 的 Play 区域中添加以下 `environment` 行来指示 Ansible 读取此环境变量：

```
[...]

environment:

KUBECONFIG: "/home/devops/.kube/config-developer"

[...]
```

不能使用 `~` 字符来指代 UNIX 用户的家目录，因为它会被视为普通字符，并且会查找名为 `~` 的目录。

#### x509 错误

另一个常见错误是客户端和服务器之间未共享证书颁发机构。执行以下命令时，你将在屏幕上收到如下错误：

```
$ oc login -u developer -p developer --server=https://api.openshift.example.com:6443
```

参数在前一节中已经讨论过。屏幕上的致命错误如下：

```
error: x509: "kube-apiserver-service-network-signer" certificate is not trusted
```

你可以在命令中添加额外的证书颁发机构文件来解决此问题，使用 `--certificate-authority` 参数后跟证书在磁盘上的路径。

你可以通过将日志详细级别提高到最高级别六级（使用 `--loglevel 6` 参数）来获取更多信息。

可以使用以下 OpenShift 命令验证登录过程是否成功：

```
$ oc whoami

developer
```

#### kubeconfig

`kubectl` 命令行工具和 `kubernetes.core` Ansible 集合都需要一个有效的 `kubeconfig` 文件，其中包含连接到 Kubernetes 集群的认证信息。本书假设您拥有一个有效的 `kubeconfig` 文件来连接到您的 Kubernetes 集群。该文件包含以下关键信息：

- `cluster-ca-cert`：Kubernetes 集群证书颁发机构
- `endpoint`：Kubernetes 集群端点（主节点的 IP 或 DNS）
- `cluster-name`：K8s 集群名称
- `cluster-username`：用户名或服务账户
- `secret-token`：服务账户用户名的密钥令牌

这是一个典型 `kubeconfig` 文件的示意图：

```
apiVersion: v1

kind: Config

current-context:  

clusters:

- name: 

cluster:

certificate-authority-data: 

server: 

contexts:

- name:  

context:

cluster:  

user:  

preferences: {}

users:

- name:  

user:

token: 
```

此文件的默认路径位于 `.kube` 用户目录下，并命名为 `config`。

您可以通过 `KUBECONFIG` 环境变量自定义 `kubectl` 命令行工具的路径，如下所示：

```
$ export KUBECONFIG=$HOME/.kube/config
```

对于 Ansible 代码，您可以通过指定 `kubeconfig` 模块参数或通过 `K8S_AUTH_KUBECONFIG` 环境变量来指定自定义路径。本书中的代码假设您的 `kubeconfig` 文件存储在 `~/.kube/config` 路径（默认路径），其中 `~`（波浪符号）表示您的主目录。您可以通过为每个 Ansible 模块指定 `kubeconfig` 参数来自定义此路径。使用 k8s Ansible 模块最常见的用法如下：

```
kubernetes.core.k8s:

kubeconfig: '~/.kube/config'
```

## 配置 Python 虚拟环境

Python 虚拟环境是一种将您的应用程序环境与系统级环境分离的工具。像所有 Python 应用程序一样，Ansible 需要一些 Python 库作为依赖项。在没有 Python 虚拟环境的情况下，保持 Ansible 及其集合的所有 Python 依赖项最新且不干扰您的 Linux 系统可能具有挑战性。

第一步是使用 Python 的 `venv` 模块创建虚拟环境，前面加上 `-m` 参数。在以下示例中，虚拟环境名为 `venv`；您可以根据需要自定义它：

```
$ python3 -m venv venv
```

创建 `venv` 虚拟环境后，您需要使用适用于您操作系统的脚本来激活它：Linux/macOS 使用 `activate`，Windows 使用 `activate.bat`。您可以在以虚拟环境名称命名的目录（`venv`）中找到该脚本。您可以随时使用 `activate` 脚本返回到此状态。

```
$ source venv/bin/activate
```

进入 `venv` 虚拟环境后，提示符前会附加名称（`venv`）。最佳实践是将包管理器 `pip` 和 `setuptools` 升级到最新版本：

```
(venv) $ pip3 install --upgrade pip setuptools
```

在某些系统上，`pip/pip3`命令工具可能默认不可用。可能需要安装`python3-pip`包或按照手动安装流程操作。

```
$ python -m ensurepip --upgrade
```

升级`pip`后，您可以安装 Python 依赖项`PyYAML`、`jsonpatch`和`kubernetes`：

```
(venv) $ pip3 install PyYAML jsonpatch kubernetes
```

对于与 Helm 包管理器交互的 Ansible 模块，需要使用`--use-pep517`参数解决方法安装额外的 helm Python 库：

```
(venv) $ pip3 install --use-pep517 helm
```

您可以使用`pip3 freeze`命令保存所有 Python 库及其依赖项，并将结果保存到`requirements.txt`中。与其他人或其他系统共享此文件将产生与该虚拟环境相同的配置。

```
(venv) $ pip3 freeze > requirements.txt
```

列表 4-3 显示了本书编写时的`requirements.txt`内容；它包含了`ansible-builder`和`ansible-runner`工具。

```
ansible-builder==1.2.0
ansible-runner==2.3.1
bindep==2.11.0
cachetools==5.2.0
certifi==2022.12.7
charset-normalizer==2.1.1
distro==1.8.0
docutils==0.19
google-auth==2.15.0
helm==0.4
idna==3.4
kubernetes==25.3.0
lockfile==0.12.2
oauthlib==3.2.2
packaging==22.0
Parsley==1.3
pbr==5.11.0
pexpect==4.8.0
ptyprocess==0.7.0
pyasn1==0.4.8
pyasn1-modules==0.2.8
python-daemon==2.3.2
python-dateutil==2.8.2
PyYAML==6.0
requests==2.28.1
requests-oauthlib==1.3.1
requirements-parser==0.5.0
rsa==4.9
six==1.16.0
types-setuptools==65.6.0.2
urllib3==1.26.13
websocket-client==1.4.2
```

列表 4-3 `requirements.txt` 文件

如果您想使用 Ansible Turbo 功能，必须使用`ansible-galaxy`命令行工具安装`cloud.common`Ansible 集合：

```
(venv) $ ansible-galaxy collection install cloud.common
```

`kubernetes.core`Ansible 集合是您在系统上执行 Kubernetes 自动化的必备项：

```
(venv) $ ansible-galaxy collection install kubernetes.core
```

您可以随时停用虚拟环境并返回到系统控制台。每次要使用虚拟环境时，都应激活它。虚拟环境会保留所有已安装的库和集合。

```
$ deactivate
```

当您想使用虚拟环境时，只需再次执行`activate`脚本。

当 Python 虚拟环境的复杂性变得过高时，管理 Python 库依赖项和 Ansible 模块依赖项可能会变得具有挑战性。您可以改用 Ansible 执行环境。

## 配置 Ansible 执行环境

Ansible 执行环境是红帽发明的一种将 Ansible 执行容器化的方式。它维护了操作系统依赖、Python 依赖和 Ansible 集合的分离归档，而不会干扰你的 Linux 系统。它是 Python 虚拟环境的演进，可以原生地在 Kubernetes 集群中执行。它取代了手动管理的 Python 虚拟环境、Ansible 模块依赖以及 Ansible Tower 的 `bubblewrap`。

Ansible 执行环境依赖于 Ansible Builder 及 `ansible-builder` 命令来创建。Ansible Builder 会生成一个包含容器镜像构建上下文的目录。该目录包含 `Containerfile`，以及任何需要添加到镜像中的其他文件。

Ansible Runner（即 `ansible-runner` 命令行工具）用于在 Ansible 执行环境中执行 Ansible Playbook。Ansible Runner 使你能够将 Ansible 执行环境作为容器在当前机器上运行。

你可以通过 DNF 包管理器（Fedora、CentOS 和 Red Hat Enterprise Linux）或 `pip` 包管理器安装 `ansible-builder` 和 `ansible-runner` 命令行工具：

```
$ pip3 install ansible-builder
$ pip3 install ansible-runner
```

清单 4-4 创建了一个名为 `my_kube` 的、用于 Kubernetes 的自定义 Ansible 执行环境。`execution-environment.yml` 文件包含最新执行环境的蓝图，指定了你想自定义的操作系统包（`system: bindep.txt`）、Python 库（`python: requirements.txt`）和 Ansible 集合（`galaxy: requirements.yml`）。参见清单 4-4。你将逐一查看这些文件。在构建步骤之前，你需要安装并升级 `pip` 和 `setuptools`，之后，列出根目录中的文件。构建过程无法在断网或“离线”环境中进行。请确保你的系统已连接到互联网，因为该过程必须下载一些资源才能构建 Ansible 执行环境。

```
version: 1
dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt
additional_build_steps:
  prepend: |
    RUN pip3 install --upgrade pip setuptools
  append:
    - RUN ls -al /
```

清单 4-4 `execution-environment.yml` 文件

`append` 部分是一个可选的附加步骤，演示了你可以在构建 Ansible 执行环境后运行命令。

如清单 4-5 所示，`requirements.yml` 文件指定了要下载的 Ansible 集合列表。在本例中，是用于 Ansible Turbo 的 `cloud.common` 和用于 Kubernetes 的 Ansible 资源的 `kubernetes.core`。

```
collections:
  - name: cloud.common
  - name: kubernetes.core
```

清单 4-5 `requirements.yml` 文件

`requirements.txt` 文件指定了 Python 库依赖，在本例中是 `JSONpatch`、`kubernetes` 和 `PyYAML` Python 库，如清单 4-6 所示。

```
kubernetes>=12.0.0
PyYAML>=3.11
jsonpatch
```

清单 4-6 `requirements.txt` 文件

你还可以指定一些操作系统包文件，在本例中，是指定使用 `rpm` 和 `dpkg` 包安装方法的 `git` 源代码管理包，如清单 4-7 所示。

```
git [platform:rpm]
git [platform:dpkg]
```

清单 4-7 `bindep.txt` 文件

你可以使用 `ansible-builder` 命令并指定 `build` 参数，在 `-t` 参数后跟上新的 Ansible 执行环境的名称，来开始构建 `my_kube` Ansible 执行环境。或者，你可以使用 `-v 3` 参数以详细模式获取输出。完整命令如下：

```
$ ansible-builder build -t my_kube -v 3
```

该命令需要连接到容器注册表以下载基础镜像和 Ansible Builder 镜像。在企业环境中使用时，请键入以下命令，使用你的 Red Hat 门户网站用户名和密码向 Red Hat 容器注册表进行身份验证：

```
$ podman login registry.redhat.io
```

一旦 Ansible Builder 成功完成执行，就会创建一个 `context/Containerfile` 文件。你可以使用以下命令构建你的镜像：

```
$ podman build -f context/Containerfile -t my_kube context
```

Ansible Runner 使你能够将 Ansible 执行环境作为容器在当前机器上运行。其语法类似于 `ansible-playbook` 命令行工具，需要指定 Ansible 执行环境的名称：

```
$ ansible-runner run -p ping.yml --inventory inventory --container-image=my_kube .
```

这将使用最简单的 Ansible INI `inventory` 文件针对 `localhost` 并使用本地连接（而非 SSH 连接）：

```
localhost ansible_connection=local
```

清单 4-8 所示的 Ansible Playbook 使用了流行的 `ansible.builtin.ping` Ansible 模块来测试与目标节点的连接是否成功。`ping` 模块会执行与目标节点的连接，并执行一些示例 Python 代码。通过这种方式，你可以测试连接以及 Python 解释器在目标节点上侦听和执行代码的能力。

```
- name: test
  hosts: all
  tasks:
    - name: test connection
      ansible.builtin.ping:
```

清单 4-8 `ping.yml` Ansible Playbook 文件

在本节中，你学习了如何使用 Ansible Builder 创建自定义的 `my_kube` Ansible 执行环境，以及如何使用 Ansible Runner 命令行工具在其内部执行 Ansible Playbook。由于它是一个容器，你可以将你的 Ansible 环境部署到你的容器注册表中。你可以在本地机器或 Kubernetes 集群中执行你的 Ansible Playbook 脚本。

**提示**

Ansible 自动化平台可以轻松管理 Ansible 执行环境以及针对任何 Kubernetes 和 OpenShift 集群的执行。在 Ansible Controller 下，你可以创建一个容器组，指定命名空间、具有允许在命名空间中启动和管理 Pod 的角色的服务帐户、OpenShift 或 Kubernetes 的 bearer token，以及与集群关联的 SSL 认证机构证书。

## 创建命名空间

您可以自动化在 Kubernetes 中创建 `ansible-examples` 命名空间或在 OpenShift 中创建项目。只需为 `kubernetes.core.k8s` Ansible 模块提供几个参数。`k8s` 这个 Ansible 模块属于 `kubernetes.core` 集合；它非常强大，允许您像使用 `kubectl` 或 `oc` 命令行工具一样与 Kubernetes API 进行交互。`name` 参数用于指定您想要创建或检查是否存在的命名空间。`api_version` 参数指定 Kubernetes API 版本；默认是 `v1`，代表版本 1。`kind` 参数指定对象模型，在本例中为 `namespace`。与其他模块一样，`state` 参数决定对象应被创建（`present` 选项）、更新（`patched` 选项）还是删除（`absent` 选项）。您可以在代码中或通过 Ansible 额外变量，使用您的命名空间自定义 `myproject` 变量。

完整的 Ansible Playbook 如代码清单 4-9 所示。

```yaml
- name: k8s ns
  hosts: all
  vars:
    myproject: "ansible-examples"
  tasks:
    - name: namespace present
      kubernetes.core.k8s:
        api_version: v1
        kind: Namespace
        name: "{{ myproject }}"
        state: present
```

您将在当前 Ansible Controller 中执行该 playbook，因此可以在库存文件中使用带本地连接的 `localhost`，如代码清单 4-10 所示。

```
localhost ansible_connection=local
```

该代码执行 `ansible-playbook` 命令。完整的命令如下：

```bash
$ ansible-playbook -i inventory ns_create.yml
```

成功执行的输出包含以下内容：

-   受管主机: `localhost`
-   剧本概览状态: `ok=2 changed=1`
-   任务状态:

```
TASK [namespace ansible-examples present]
changed: [localhost]
```

当命名空间在 Kubernetes 集群中成功创建时，您会收到 `changed` 状态；而当命名空间已存在于集群中时，您会收到 `ok` 状态（Ansible 幂等性特性）。

您可以使用 `kubectl` 命令行工具验证命名空间列表：

```bash
$ kubectl get namespace | grep ansible-examples
ansible-examples     Active  10m
```

相反，OpenShift 将 `namespace` 称为项目，但结果与上文类似：

```bash
$ oc projects | grep ansible-examples
ansible-examples
```

上述 Ansible Playbook 假设您已经在 Ansible Controller 外部，使用 Kubernetes 的 `kubectl` 或 OpenShift 的 `oc` 命令完成了身份认证。也可以使用属于 `kubernetes.core` Ansible 集合的 `k8s_auth` Ansible 模块，在 Ansible Playbook 内部执行身份认证步骤。如果您想直接在 Ansible Playbook 中执行认证，则需要在向集群执行任何命令之前添加一个任务。`get access token` 任务使用指定的 `username` 和 `password` 凭据连接到 `host` 地址，并将结果保存在 `k8s_auth_results` 运行时变量中。该变量在 `k8s_auth.api_key` 变量下包含令牌。每次您使用 `k8s` 模块时，都需要指定额外参数 `api_key`，其值为从前一个任务注册的令牌。代码清单 4-11 展示了完整的 Ansible Playbook。

```yaml
- name: k8s ns
  hosts: all
  vars:
    myproject: "ansible-examples"
    k8s_username: "kubeadmin"
    k8s_password: "password"
    k8s_host: "https://api.k8s:6443"
    k8s_validate: true
  tasks:
    - name: get access token
      kubernetes.core.k8s_auth:
        username: "{{ k8s_username }}"
        password: "{{ k8s_password }}"
        host: "{{ k8s_host }}"
        validate_certs: "{{ k8s_validate }}"
      register: k8s_auth_results
    - name: namespace present
      kubernetes.core.k8s:
        api_key: "{{ k8s_auth_results.k8s_auth.api_key }}"
        api_version: v1
        kind: Namespace
        name: "{{ myproject }}"
        state: present
```

在实际环境中，最好将包含敏感数据的任何变量（例如上述 Ansible Playbook 中以 `k8s_` 开头的变量）存储在加密且受保护的 Ansible Vault 中。对于 OpenShift 身份认证，请在第一个任务中使用 `community.okd.openshift_auth` Ansible 模块。

## 报告命名空间

Kubernetes 集群管理员经常需要列出所有命名空间（OpenShift 术语中的 *projects*）。报告是一项简单、重复且枯燥的任务，可以使用 Ansible 实现自动化。这可以通过包含两个任务的 Ansible Playbook 轻松实现。第一个任务使用 Ansible `query` 查询插件，并调用 Ansible `kubernetes.core.k8s` 模块与 Kubernetes API 交互，返回集群中所有命名空间的列表。借助 `ansible.builtin.set_fact` Ansible 模块，Ansible 查询插件的结果被保存在 `projects` 运行时变量中。您可以使用此变量执行进一步的任务，例如使用 `ansible.builtin.debug` Ansible 模块在屏幕上打印结果。代码清单 4-12 展示了完整的 `ns_list.yml` Ansible Playbook 文件。

```yaml
- name: k8s ns
  hosts: all
  tasks:
    - name: list all namespaces
      ansible.builtin.set_fact:
        projects: "{{ query('kubernetes.core.k8s', api_version='v1', kind='Namespace') }}"
    - name: display the result
      ansible.builtin.debug:
        msg: "{{ projects }}"
```

更简单的执行方式是在本地 Ansible Controller 中，于库存文件中指定 `localhost`，如代码清单 4-13 所示。

```
localhost ansible_connection=local
```

可以使用每个 Ansible 安装都包含的 `ansible-playbook` 命令来执行 Ansible 代码。成功执行的输出包含以下内容：

-   受管主机: `localhost`
-   剧本概览状态: `ok=3 changed=0`
-   任务状态:

```
TASK [print]
ok: [localhost] => {
    "msg": [
        {
            "apiVersion": "v1",
            "kind": "Namespace",
            ...
```

您会收到两个任务的 `ok` 状态以及一个长的 JSON 文件，其中包含了 Kubernetes 集群中所有命名空间的列表。若要更简洁、更有用地过滤输出，请参阅下一节关于使用 `community.general.json_query` 过滤插件和 JMESPath 的内容。

### 报告命名空间中的部署

报告命名空间中的部署是 `Kubernetes` 用户或管理员经常执行的另一项重复且有价值的任务。首先，你需要创建一个部署，以便在 `Kubernetes/OpenShift` 集群中列出它们。

`Kubernetes Deployment` 是一个核心对象，允许你指定 Pod 的副本数量。在以下示例中，Pod 定义位于 `Deployment` 的 `YAML` 清单文档内。`deployment.yaml` 文件是一个简单的 `Deployment` `YAML` 文件，它在 `ansible-examples` 命名空间下部署了名为 `nginx` 的容器的最新标签，并带有两个监听 `TCP` `3000` 端口的副本，如清单 4-14 所示。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: ansible-examples
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.22
          imagePullPolicy: Always
          ports:
            - containerPort: 3000
```

你可以使用 `kubectl` 命令行工具或通过 `kubernetes.core.k8s` `Ansible` 模块手动将部署应用到 `Kubernetes` 集群：

```
$ kubectl apply -f deployment.yaml
```

成功执行 `kubectl` 命令后会返回以下信息：

```
deployment.apps/nginx created
```

你可以使用以下命令检查 `nginx` 部署的状态：

```
$ kubectl get deployment nginx
```

输出确认你的 `nginx` 部署已运行了三分钟（位于 `AGE` 列下）：

```
NAME              READY   UP-TO-DATE   AVAILABLE   AGE
nginx             2/2     1            1           3m
```

你也可以使用此命令检查你的 `Kubernetes` 资源，例如由你的部署分配的 Pod：

```
$ kubectl get pods
```

如果你未指定 `kubectl` 的命名空间，它将尝试列出默认命名空间的资源。你应该始终指定命名空间（`-n ansible-examples` 参数），以便获取完整的 Pod 列表。如果你在屏幕上看到以下信息，说明你忘记指定命名空间了：

```
No resources found in the default namespace.
$ kubectl get pods -n ansible-examples
```

输出确认了你的 `nginx` Pod 及其在 `ansible-examples` 命名空间内的随机标识符：

```
NAME                           READY   STATUS    RESTARTS   AGE
nginx-98fabf9-pvw89            2/2     Running   0          5m
```

如你所见，该 Pod 有 `2` 个副本，并且状态为 `Running`，已运行 `5` 分钟。

> **注意**
> 当 `Kubernetes` 无法从容器仓库下载容器镜像时，它会报告 `ImagePullBackOff` 和 `CrashLoopBackOff` 状态。这两个状态相互关联，意味着 `Kubernetes` 集群尝试从仓库下载镜像但未成功。完整的工作流程是从 `ErrImagePull`，到 `ImagePullBackOff`，然后持续重试。根本原因可能是镜像名称或标签拼写错误、仓库问题、仓库的速率限制（请参阅 `Docker Hub` 中的免费版与专业版账户）、未为 `Pod` 指定 `Secret` 的私有仓库，或者仅仅是网络连接不佳。

你可以使用以下 `Ansible` Playbook 和 `k8s` 模块来自动化应用你的 `Kubernetes` `deployment.yaml` 文件，如清单 4-15 所示。

```yaml
- name: k8s deployment
  hosts: all
  vars:
    myproject: "ansible-examples"
  tasks:
    - name: namespace present
      kubernetes.core.k8s:
        api_version: v1
        kind: Namespace
        name: "{{ myproject }}"
        state: present
    - name: deployment present
      kubernetes.core.k8s:
        src: deployment.yaml
        namespace: "{{ myproject }}"
        state: present
```

现在，在 `Ansible Controller` 机器上使用清单执行你的代码，如清单 4-16 所示。

localhost ansible_connection=local

# 使用`ansible-playbook`命令成功执行的输出包括以下内容：

- 受管主机：`localhost`
- Play 回顾状态：`ok=3 changed=2`
- 任务状态：

```
TASK [namespace ansible-examples present]

changed: [localhost]

TASK [deployment present]

changed: [localhost]
```

您会收到这两个任务的`changed`状态，这意味着部署请求已成功发送到 Kubernetes 集群 API 并执行。这两个`changed`状态表示命名空间和部署已被创建。如果两者之一已存在，您会收到`ok`状态。

```
TASK [deployment present]

ok: [localhost]
```

注意：当命名空间不存在时，您会收到 Kubernetes 返回码 404 错误；当命名空间已终止时，会收到 403 错误。

以下代码列出了指定命名空间中的所有部署。正如您在上一节中探索的那样，Ansible`query`查找插件会调用`kubernetes.core.k8s`模块与 Kubernetes API 交互，并返回集群中所有部署的列表。`query`查找插件（有时简写为`q`）调用`kubernetes.core.k8s`模块，将部署指定为`kind`参数，并将`ansible-examples`指定为`namespace`参数。您可以通过更改`kind`参数值来列出其他 Kubernetes 对象，或通过更改`namespace`参数值来列出其他命名空间。查找插件返回从 Kubernetes 集群收到的完整 JSON 数据。

您需要过滤输出以提取单个元素：命名空间中部署的名称。最有用的 Ansible 过滤插件是 Ansible`json_query`过滤插件，它专门用于从 JSON 输出中选择单个元素或数据结构。其完整名称为`community.general.json_query`，这意味着您需要在系统中安装额外的`community.general`Ansible 集合。`community.general.json_query`。

您可以使用`ansible-galaxy`命令行工具安装该集合：

```
$ ansible-galaxy collection install community.general
```

当您想使用`requirements.yml`文件自动化此过程时，请参阅第 2 章。该 Ansible 模块要求系统中安装了 Python`jmespath`库：

```
$ pip3 install jmespath
```

按照上一节的指导，手动或自动安装这些依赖资源。借助 Ansible`json_query`过滤插件，您可以使用流行的 JMESPath JSON 查询语言。考虑到 Kubernetes 输出，您应用`[*].metadata.name`过滤模式，这意味着获取列表每个元素（括号中的星号`[*]`）的`metadata`键，并显示使用点表示法指定的子键`name`。Ansible 查找插件和 Ansible 过滤器的结果通过`ansible.builtin.set_fact`Ansible 模块保存在`deployments`运行时变量中，并使用 Ansible`debug`模块在屏幕上显示。

清单 4-17 展示了完整的 Ansible Playbook 代码。

```
- name: k8s deployments

  hosts: all

  tasks:

    - name: list all deployments

      ansible.builtin.set_fact:

        deployments: "{{ query('kubernetes.core.k8s', kind='Deployment', namespace='ansible-examples') | community.general.json_query('[*].metadata.name') }}"

    - name: display the result

      ansible.builtin.debug:

        msg: "{{ deployments }}"

Listing 4-17

The deployment_list.yml File
```

您可以在 Ansible 控制器上使用清单执行`ansible-playbook`命令，如清单 4-18 所示。

```
localhost ansible_connection=local

Listing 4-18

The Inventory File
```

成功执行的输出包括以下内容：

- 受管主机：`localhost`
- Play 回顾状态：`ok=3`
- 任务状态：

```
TASK [display the result]

ok: [localhost] => {

    "msg": [

        "nginx"

    ]

}
```

## 创建一个 Pod

*Pod*是一个原子单元，可在 Kubernetes 集群中部署一个或多个容器。您可以使用 Ansible`k8s`模块在 Kubernetes/OpenShift 集群的`ansible-example`命名空间中自动化创建`nginx` Pod。`k8s`Ansible 模块是`kubernetes.core`集合的一部分，通过将 YAML 对象清单应用到`src`参数来管理 Kubernetes 对象。您还需要在`namespace`参数中指定命名空间；它引用 Playbook Play 区域中定义的 Ansible 变量`myproject`。`present`状态表示执行的最终结果——如果对象不存在则创建它，如果它已存在于 Kubernetes 集群中则验证其存在性。

清单 4-19 中展示的 Ansible Playbook 执行了 Kubernetes`pod.yaml`清单文件，以在所需命名空间中创建 Pod。

```
- name: k8s pod

  hosts: all

  vars:

    myproject: "ansible-examples"

  tasks:

    - name: namespace present

      kubernetes.core.k8s:

        api_version: v1

        kind: Namespace

        name: "{{ myproject }}"

        state: present

    - name: pod present

      kubernetes.core.k8s:

        src: pod.yaml

        namespace: "{{ myproject }}"

        state: present

Listing 4-19

The pod.yml Ansible Playbook File
```

完整的 Kubernetes YAML 清单文件如清单 4-20 所示。

```
apiVersion: v1

kind: Pod

metadata:

  name: nginx

spec:

  containers:

    - name: nginx

      image: nginx:latest

      ports:

        - containerPort: 80

Listing 4-20

The pod.yaml Kubernetes File
```

像往常一样，在您的 Ansible 控制器上使用清单中的`localhost`执行 Playbook 代码，如清单 4-21 所示。

```
localhost ansible_connection=local

Listing 4-21

The Inventory
```

使用`ansible-playbook`命令成功执行的输出包括以下内容：

- 受管主机：`localhost`
- Play 回顾状态：`ok=2 changed=1`
- 任务状态：

```
TASK [pod present]

changed: [localhost]
```

您可以使用 Kubernetes`kubectl`命令行工具检查`nginx` Pod 作为操作结果运行的情况（针对 Kubernetes 集群）：

```
$ kubectl get pods -n ansible-examples
```

类似地，您可以在 OpenShift 集群中使用`oc`命令行列出命名空间中的 Pod：

```
$ oc get pods -n ansible-examples
```

输出显示 Pod 名称、Pod 数量（也称为*副本计数* 1/1）、当前状态（`Running`）和重启次数：

```
NAME                     READY   STATUS             RESTARTS      AGE
nginx                    1/1     Running            0             2m
```

## 创建 Secret

Secret 并非加密存储，而是经过 base64 编码后保存在加密卷上的 `etcd` 中。请注意，一旦决定加密数据，便无法恢复至未加密状态。

列表 4-22 演示了如何使用 Ansible 模块 `k8s`，在 Kubernetes/OpenShift 集群的 `ansible-examples` 命名空间中自动化创建 `mysecret` Kubernetes Secret。

```yaml
- name: k8s secret
  hosts: all
  tasks:
  - name: namespace present
    kubernetes.core.k8s:
      api_version: v1
      kind: Namespace
      name: "{{ myproject }}"
      state: present
  - name: secret present
    kubernetes.core.k8s:
      src: secret.yaml
      state: present
```

你可以创建两个数据字段：用户名和密码及其对应的值。该值必须经过 base64 编码。针对 base64 编码，存在许多编码器和解码器。在列表 4-23 中，使用了以下键值对：

- `username = admin`
- `password = mysupersecretpassword`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
  namespace: ansible-examples
type: Opaque
data:
  username: YWRtaW4=
  password: bXlzdXBlcnNlY3JldHBhc3N3b3Jk
```

你可以在 Ansible 控制器机器上使用清单文件本地执行此代码，如列表 4-24 所示。

```ini
localhost ansible_connection=local
```

使用 `ansible-playbook` 命令成功执行后的输出包括：

- 受管主机：`localhost`
- Play 复盘状态：`ok=2 changed=1`
- 任务状态：

```
TASK [secret present]
changed: [localhost]
```

执行后，你可以使用 Kubernetes 集群的命令行工具 `kubectl` 列出 `ansible-examples` 命名空间中的 Secret：

```bash
$ kubectl get secrets -n ansible-examples
```

对于 OpenShift 集群，使用 `oc` 命令行工具可得到相同的命令和输出：

```bash
$ oc get secrets -n ansible-examples
```

输出显示 Secret 名称、Secret 类型（`Opaque`）、字段数量（`2`）以及创建时长（`2m54s`）：

```
NAME            TYPE                 DATA   AGE
mysecret        Opaque               2      2m54s
```

## 使用 Service 暴露你的应用

Kubernetes Service 可将你的应用暴露给利益相关方，而无需担心 Pod 的内部 IP 地址。你的客户需要能够连接到你的 Kubernetes Pod 才能访问服务或应用。既然你已经知道 Pod 可能是短暂的，那么为你的服务依赖 Pod IP 地址就没有意义了。

相反，最佳方式是使用专门为此用例设计的 Kubernetes Service。Kubernetes Service 会由健康 Pod 的状态持续更新。Kubernetes Service 提供固定的 IP 地址和端口，作为一组 Pod 的入口点。只要 Service 存在，此信息就不会改变。内部和外部客户端可以通过连接到 Service IP 和端口来访问你在 Pod 组中运行的应用。这些连接会被路由到 Kubernetes Service 后面的其中一个 Pod。

`service.yaml` 文件是一个简单的 Deployment YAML 文件，它部署你的服务，将名为 `nginx-example` 的应用的内部 TCP 3000 端口暴露给外部 TCP 80 端口（HTTP 协议），如列表 4-25 所示。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-example
spec:
  selector:
    app: nginx-example
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
```

你可以通过 `kubectl` 命令或 `kubernetes.core.k8s` Ansible 模块，将 `service.yaml` Service YAML 文件应用到 Kubernetes 集群，从而创建你的 `nginx-example` 服务：

```bash
$ kubectl apply -f service.yaml
```

`kubectl` 命令成功执行后会返回以下消息：

```
service/nginx-example created
```

你也可以使用以下 `kubectl` 命令列出集群中的 `nginx-example` 服务：

```bash
$ kubectl get service nginx-example -n ansible-examples
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
nginx-service   ClusterIP   172.30.112.45           80/TCP    4m
```

输出确认你的 `nginx-example` 服务已运行四分钟；它在 `172.30.112.45` 集群 IP 上监听 80/TCP 端口，且没有关联任何外部 IP。

作为参考，以下命令在 OpenShift 集群中操作：

```bash
$ oc get services -n ansible-examples
```

列表 4-26 所示的 Ansible Playbook 使用 `k8s` 模块自动化执行 `service.yaml` Kubernetes YAML 清单文件。

```yaml
- name: k8s service
  hosts: all
  vars:
    myproject: "ansible-examples"
  tasks:
  - name: k8s service
    kubernetes.core.k8s:
      src: service.yaml
      namespace: "{{ myproject }}"
      state: present
```

在你的 Ansible 控制器机器上，使用清单文件通过 `ansible-playbook` 命令执行你的代码，如列表 4-27 所示。

```ini
localhost ansible_connection=local
```

使用 `ansible-playbook` 命令成功执行后的输出包括：

- 受管主机：`localhost`
- Play 复盘状态：`ok=2 changed=1`
- 任务状态：

```
TASK [k8s service]
changed: [localhost]
```

你可以使用 Kubernetes 集群的`kubectl`命令行工具和 OpenShift 集群的`oc`命令行工具验证结果。

## Kubernetes 网络

Kubernetes 使用五种技术来追踪 Pod 状态并将流量导向正确的 Pod：

-   **ClusterIP**：仅在集群内部可访问。
-   **NodePort**：在每个节点的 IP 上暴露一个静态端口（`NodePort`），可通过地址`NodeIP:NodePort`从集群外部访问。`NodePort`服务会连接到一个自动为其创建的`ClusterIP`服务。
-   **LoadBalancer**：在外部暴露一个负载均衡器。`LoadBalancer`服务会连接到自动创建的`NodePort`和`ClusterIP`。
-   **Ingress**：通过定义流量路由，减少用于 HTTP 和 HTTPS 的负载均衡器数量。
-   **ExternalName**：映射到一个 DNS 名称。它会返回一个包含其值的`CNAME`记录。

最简单的网络配置是`ClusterIP`服务类型。此类型仅在集群内部可访问。`ClusterIP`服务的 IP 地址从集群范围内分配。`ClusterIP`服务将流量路由到各个节点。在幕后，每个节点都运行一个`kube-proxy`容器来执行此任务。`kube-proxy`容器会创建适当的 IPtables 防火墙规则，以将`ClusterIP`流量重定向到适当的 Pod IP 地址。前端 Pod 使用此类型的服务将流量重定向到后端 Pod，或充当负载均衡器。

在`ClusterIP`服务的 Kubernetes YAML 文件中，最重要的字段是`selector`。它决定了哪些 Pod 作为此服务的端点（参见清单 4-28）。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: "nginx-example"
  namespace: "mynamespace"
spec:
  type: ClusterIP
  selector:
    app: "nginx"
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 9376
```

清单 4-28 `ClusterIP.yaml` Kubernetes 文件

`NodePort`服务类型与`ClusterIP`服务类似，但它还会在每个节点上打开一个端口。打开端口允许从集群内部（使用`ClusterIP`）访问服务。外部用户可以直接通过`NodePort`连接到节点。

除非`nodeport`属性指定了特定端口，否则会在本地节点上为每个服务打开一个随机端口（参见清单 4-29）。`kube-proxy`容器将流量从该端口转发到服务的集群 IP，然后再转发到正在更新 IPtable 规则的 Pod。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: "nginx-example"
  namespace: "mynamespace"
spec:
  type: NodePort
  selector:
    app: "nginx"
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 9376
      nodeport: 25000
```

清单 4-29 `NodePort.yaml` Kubernetes 文件

`LoadBalancer`服务类型通过在所有的节点前添加一个负载均衡器来扩展`NodePort`服务类型。这意味着 Kubernetes 会请求一个负载均衡器并注册所有节点。该负载均衡器不会检测特定服务的 Pod 运行在哪里。因此，负载均衡器会将所有工作节点添加为后端实例。默认情况下，`LoadBalancer`服务类型使用传统负载均衡器。这意味着在所有监听你请求的实例之前有一个传统负载均衡器。该负载均衡器通过暴露的端口将请求路由到各个节点。你也可以使用网络负载均衡器代替传统负载均衡器。

当来自 Internet 的请求到达时，传统负载均衡器会逐个处理这些请求。然后，它将请求转发到特定端口上的一个 Kubernetes 实例。当有一个服务在监听特定端口时，它会充当处理请求的后端 Pod 的第二层负载均衡器。清单 4-30 说明了这一点。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: "nginx-example"
  namespace: "mynamespace"
spec:
  type: LoadBalancer
  selector:
    app: "nginx"
  ports:
    - name: http
      port: 80
      targetPort: 9376
```

清单 4-30 `LoadBalancer.yaml` Kubernetes 文件

你可以使用 Kubernetes 入口对象（ingress object）来减少负载均衡器的数量。入口对象在集群外部暴露 HTTP 和 HTTPS 路由，并根据定义的流量规则将流量路由到你的服务。入口对象使用入口控制器（ingress controllers）来实现入口规则和处理请求（通常使用负载均衡器）。通过使用入口对象和控制器，你可以从每个服务一个负载均衡器转变为每个入口一个负载均衡器，并路由到多个服务。流量可以使用基于路径的路由路由到正确的服务。使用 Kubernetes 时，你有很多入口控制器选项，例如 Envoy 控制器和 NIGNX 控制器。

负载均衡器根据路径选择正确的目标组。然后，负载均衡器将请求转发到应用程序端口上的一个 Kubernetes 实例。该服务监听特定端口，并将请求平衡到应用程序或服务的某个 Pod，如清单 4-31 所示。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: "nginx-example"
  namespace: "mynamespace"
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx-example
  rules:
    - http:
        paths:
          - path: /webapp
            backend:
              service:
                serviceName: webapp
                servicePort: 9376
```

清单 4-31 `Ingress.yaml` Kubernetes 文件

`ExternalName`服务类型用于连接到集群外部的资源。例如，这可能是集群外网络中的数据库或文件系统资源。需要访问外部资源服务的 Pod 需要先访问资源以连接到该资源服务，后者会返回外部资源的端点。当你决定将外部资源迁移到 Kubernetes 集群时，这种服务类型非常有用。

当资源部署在集群内时，你可以将服务类型更新为`ClusterIP`。应用程序可以继续使用相同的资源端点。

YAML 清单中最重要的属性是`externalName`字段，它指定了服务映射到的位置（参见清单 4-32）。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: "nginx-example"
  namespace: "mynamespace"
spec:
  type: ExternalName
  externalName: mydb.example.com
```

清单 4-32 `ExternalName.yaml` Kubernetes 文件

你可以使用`kubectl`命令行工具或通过`kubernetes.core.k8s`Ansible 模块，将本节中的所有网络 YAML 文件应用到 Kubernetes 集群：

```bash
$ kubectl apply -f ClusterIP.yaml
```

将 YAML 文件的名称替换为本节中的相关代码：`ClusterIP.yaml`、`NodePort.yaml`、`LoadBalancer.yaml`、`Ingress.yaml` 或 `ExternalName.yaml`。

## 扩展你的应用

韧性是你的服务或应用需要实现的一个重要特性。容器通过运行同一个 Pod 的多个副本，使你能够实现这一特性。成本优化涉及在流量较低时运行最少可用的 Pod（至少两个），并能够根据流量需求进行弹性伸缩。

一些关键业务服务必须设计为具有高可用性和容错性。你的应用必须设计为云就绪，或者更好的是云原生，以充分释放云计算的潜力。

设想一个由两个 Pod 创建的服务场景。如果其中一个容器或其底层基础设施发生故障，该服务仍能抵御一次容器故障。

在高可用性（HA）场景中，应用能经受住故障，但流量会受到性能不佳的影响。即使服务挺过了故障，它也只是在勉强支撑。

要实现容错（FT），你的应用需要两个实例才能完全发挥其潜力。服务的设计必须确保至少能恢复最低数量的 Pod。

自 Kubernetes 1.21 版本起，`PodDisruptionBudget`（PDB）是一种限制应用并发中断次数的方法，从而实现高可用性。同时，它允许集群管理员通过手动腾空节点来管理集群节点，或防止升级操作导致应用过多副本离线。PDB 允许你进行指定和超额配置，以保证服务的高可用性。PDB 与自动伸缩不同，因为它是有意对应用进行超额配置。需要明确说明的是，如果生产基础设施发生故障，你需要拥有一个灾难恢复（DR）基础设施。

伸缩是 Kubernetes 平台的最佳特性，它允许你将客户需求与资源相匹配。你可以使用 `kubectl` 命令的 `scale` 参数，或者使用 `kubernetes.core.k8s_scale` Ansible 模块来增加（扩容）你的部署，将 `nginx` 部署的副本数从当前数量更改为三个：

```bash
$ kubectl scale deployment nginx --replicas=3
```

输出确认你的 `nginx` 部署已成功扩展：

```
deployment.apps/nginx scaled
```

要检查副本数量，你需要使用 `kubectl` 命令的 `get` 参数：

```bash
$ kubectl get deployments
```

正如你在输出中看到的，`nginx` 现在运行在三个副本上，`READY` 列中的 `3/3` 确认了这一点：

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx              3/3     3            3           125m
```

同样地，你可以使用 `kubectl` 命令的 `scale` 参数来减少（缩容）你的部署。这样做是为了将部署的副本数从当前数量更改为一个：

```bash
$ kubectl scale deployment nginx --replicas=1
```

输出确认你的 `nginx` 部署已成功缩容：

```
deployment.apps/nginx scaled
```

要检查副本数量，你需要使用 `kubectl` 命令的 `get` 参数：

```bash
$ kubectl get deployments
```

正如你在输出中看到的，`nginx` 现在运行在一个副本上，`READY` 列中的 `1/1` 确认了这一点：

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx              1/1     1            1           31m
```

使用 Ansible，你可以通过 `kubernetes.core.k8s_scale` Ansible 模块来伸缩部署、ReplicaSet、复制控制器和作业。`k8s_scale` Ansible 模块是 `kubernetes.core` 集合的一部分，它像 `kubectl` 或 `oc` 命令行工具一样与 Kubernetes API 进行交互。

例如，假设你想在 `ansible-examples` 命名空间中增加 `nginx` 部署的 Pod 数量。图 4-13 清晰地展示了在 Kubernetes 集群仪表板中扩容操作的结果。请注意 Pod 数量从两个增加到十个。相应地，所有其他资源也会增加。

![img/541143_1_En_4_Fig13_HTML.jpg](img/541143_1_En_4_Fig13_HTML.jpg)

一张屏幕截图展示了 Kubernetes 在 1 小时内的 Pod 利用率。它显示了一个包含 6 列 5 行的表格。列标题是资源、使用量以及四个一刻钟时段。资源包括 CPU、内存、文件系统、网络传输和 Pod 数量。

**图 4-13**
Kubernetes Pod 资源利用率

清单 4-33 中所示的 Ansible Playbook 将命名空间 `ansible-examples` 中部署 `nginx` 的副本数更改为十个。该 Ansible Playbook 等待操作完成的最大超时时间为 120 秒（两分钟）。

```yaml
- name: k8s scale
  hosts: all
  vars:
    myproject: "ansible-examples"
    mydeployment: "nginx"
    myreplica: 10
    mytimeout: 120
  tasks:
    - name: scale Deployment
      kubernetes.core.k8s_scale:
        api_version: v1
        kind: Deployment
        name: "{{ mydeployment }}"
        namespace: "{{ myproject }}"
        replicas: "{{ myreplica }}"
        wait_timeout: "{{ mytimeout }}"
```

清单 4-33
`scale_up.yml` Ansible Playbook 文件

在 Ansible 控制器机器上使用清单文件执行代码，如清单 4-34 所示。

```ini
localhost ansible_connection=local
```

清单 4-34
清单文件

使用 `ansible-playbook` 命令成功执行，输出包括以下内容：

* 受管主机：`localhost`
* Play 执行摘要状态：`ok=2 changed=1`
* 任务状态：

```
TASK [scale up]
changed: [localhost]
```

`changed` 状态意味着部署已从 Kubernetes 集群 API 更改了副本数。如果副本数已经与当前 Pod 数匹配，你将获得 `ok` 状态。

当 Pod 数量发生较大变化且时间不足时，你可能会收到 `failed` 状态，并在屏幕上看到以下消息：`Resource scaling timed out`。这仅仅意味着 Kubernetes 集群执行操作所需的时间比预期的要长；这并不是一条错误信息。例如，对致命错误消息进行更深入的分析会揭示正在进行的操作：

```json
"message": "ReplicaSet \"nginx-689b466988\" is progressing."
```

当达到特定 Pod 数量时，Ansible 允许你扩展副本数。清单 4-35 中所示的 Ansible Playbook 将命名空间 `ansible-examples` 中部署 `nginx` 的 Pod 数从 10 减少到 5。

```yaml
- name: k8s scale
  hosts: all
  vars:
    myproject: "ansible-examples"
    mydeployment: "nginx"
    curr_replica: 10
    myreplica: 5
  tasks:
    - name: scale down
      kubernetes.core.k8s_scale:
        api_version: v1
        kind: Deployment
        name: "{{ mydeployment }}"
        namespace: "{{ myproject }}"
        current_replicas: "{{ curr_replica }}"
        replicas: "{{ myreplica }}"
```

清单 4-35
`scale_down.yml` Ansible Playbook 文件

其结果与之前的 Ansible Playbook 类似，不同之处在于当达到 `current_replicas` 参数指定的数量时，Kubernetes 会将副本数从 10 个 Pod 减少到 5 个。当达到阈值时，此 Playbook 有助于执行伸缩操作。

### 自动扩缩容

下一步是利用指标自动扩缩你的集群。

- `水平扩缩容` 会添加/移除具有相同容量大小的 Pod。
- `垂直扩缩容` 会保持 Pod 数量不变，但改变其容量大小。

`Kubernetes 集群自动扩缩器 (CA)` 会分配适量的资源，以确保你的应用程序能满足流量需求。此更改针对你集群中自动扩缩组内的 Pod 执行，以启用`水平 Pod 自动扩缩器 (HPA)` 或`垂直 Pod 自动扩缩器 (VPA)`。

可以部署 `Kubernetes 集群自动扩缩器`，但它需要获得与你的集群交互的权限。`Kubernetes 集群自动扩缩器`需要一个服务账户来与自动扩缩组交互。

表 4-1 列出了你的 Kubernetes 集群中必要的配置参数。

**表 4-1 自动扩缩 API 端点**

| 键 | 值 |
| --- | --- |
| `k8s.io/cluster-autoscaler/my-cluster` | Owned |
| `k8s.io/cluster-autoscaler/enabled` | True |

你可以通过 `kubernetes/autoscaler` GitHub 仓库下载 `集群自动扩缩器`。安装过程可能有所不同，但根据 Kubernetes 发布版本或云提供商的不同，它通常相对简单，并且通常涉及一个 YAML 清单文件。对于亚马逊云服务 (AWS) 提供商，你只需下载并安装 `cluster-autoscaler-autodiscover.yaml` YAML 清单文件即可。

下载成功后，你可以将其应用到你的 Kubernetes 集群：

```
$ kubectl apply -f cluster-autoscaler-autodiscover.yaml
```

你也可以在 `kube-system` 命名空间中调整一些参数：

```
$ kubectl -n kube-system edit deployment.apps/cluster-autoscaler
```

使用以下命令将适当的 Kubernetes 版本设置为 `集群自动扩缩器` 镜像标签。将 `1.21` 替换为你的 Kubernetes 版本值。

```
$ kubectl set image deployment cluster-autoscaler \
  -n kube-system \
  cluster-autoscaler=k8s.gcr.io/autoscaling/cluster-autoscaler:v1.21
```

Pod 状态会堆积在 `Pending` 状态中，当它们能够处理流量时，会转变为 `Ready` 状态。

`垂直 Pod 自动扩缩器`有三种工作模式：

- `Off`：仅推荐用于模拟
- `Initial`：仅初始化
- `Auto`：在你的集群上执行操作

从 `Off` 模式开始，并在你获得更多关于流量和使用情况的数据后逐步增加，总是一个好的实践。水平和垂直自动扩缩器的错误组合可能难以排查，并且无法获得期望的结果。

> **提示**
>
> `k8s.gcr.io` 仓库已被冻结，自 2023 年 4 月起被视为“旧”仓库；不再向其中推送 Kubernetes 及相关子项目的镜像。`registry.k8s.io` 是后续由社区拥有的镜像仓库。

## 更新你的应用

这是最具争议的话题，因为用户期望能够随时访问应用程序或服务。而另一方面，开发团队希望尽可能快地部署新版本。有时，通过持续交付，发布过程一天会发生多次。滚动更新是 Kubernetes 世界中的解决方案，如图 4-14 所示。

![](img/541143_1_En_4_Fig14_HTML.png)

此插图展示了 Kubernetes 中的滚动更新。部署中的 3 个堆栈使用镜像 v1。滚动更新后，部署堆栈使用镜像 v2。

**图 4-14 Kubernetes 滚动更新**

Kubernetes 滚动更新使你能够在用户连接到应用程序时对其进行更新。在底层，Kubernetes 使用新的 Pod 实例替换旧的 Pod，在具有足够可用资源的节点上执行零停机时间部署更新。其背后的机制类似于扩缩机制。就像在应用扩缩中一样，当部署公开暴露时，服务会在更新期间在可用的 Pod 上对流量进行负载均衡。拥有多个 Pod 副本可确保在更新过程中应用的高可用性。如果在更新过程中出现问题，滚动更新机制还提供了回滚选项；你可以随时简单地返回到 Pod 的先前版本。

> **注意**
>
> 不鼓励使用 `latest` 标签，因为当从 `image:latest` 滚动更新到新的 `image:latest` 时，即使镜像标签已更新，也会失败。从 Kubernetes 的角度来看，`latest` 标签与当前值相同。

假设你正在 `nginx` 部署中使用 `nginx:1.22`（镜像 `nginx` 标签 `1.22`）运行一个 Nginx 网络服务器。以下命令将 `nginx` 部署的镜像更改为 `nginx:1.23`（镜像 `nginx` 标签 `1.23`）。你可以手动为部署指定 `set image` 参数来设置要部署的新镜像或新镜像标签。

```
$ kubectl set image deployments/nginx=nginx:1.23
```

该命令告知 Kubernetes `nginx` 部署使用不同的镜像，并初始化一个滚动更新过程来部署标签为 `1.23` 的 `nginx` 镜像。

你可以通过针对 `nginx` 部署运行以下命令来验证状态：

```
$ kubectl rollout status deployment nginx
```

你可以使用以下命令在 `nginx` 部署中执行回滚：

```
$ kubectl rollout undo deployments nginx
```

日志会记录在 Kubernetes 集群中，你可以使用以下命令查看它们：

```
$ kubectl rollout history deployment nginx
```

你可以使用 Ansible 的 `k8s` 模块并指定一个新的部署 YAML 清单文件来自动化部署的滚动更新。

Kubernetes `nginx` 部署清单文件使用以下镜像定义 `image: nginx:1.22`。更新后的 `nginx` 部署清单文件报告了新的镜像和标签 `image: nginx:1.23`。

完整的 Kubernetes 更新后的 YAML 部署清单文件如代码清单 4-36 所示。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: ansible-examples
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.23
          imagePullPolicy: Always
          ports:
            - containerPort: 3000
```

**代码清单 4-36 `deployment2.yml` Kubernetes 清单文件**

你可以使用 `deployment.yml` 来自动应用你的 Kubernetes `deployment.yaml` 文件——这与你在“报告命名空间中的部署”部分中使用的 Ansible Playbook 相同。你只需更改模块的 `src` 参数的值，指定最新的部署清单文件名。第 16 行从 `src: deployment.yaml` 更改为 `src: deployment2.yaml`。

使用 `ansible-playbook` 命令成功执行后的输出包含以下内容：

- 管理主机：`localhost`
- Play 摘要状态：`ok=3 changed=1`
- 任务状态：

```
TASK [namespace ansible-examples present]
ok: [localhost]

TASK [deployment present]
changed: [localhost]
```

你收到了这两个任务的 `changed` 状态，这意味着部署请求已发送到 Kubernetes 集群 API，并且滚动更新过程正在进行中。

## 为 Kubernetes K8s Pod 分配资源

在默认情况下，Kubernetes 集群的配置允许使用节点上尽可能多的资源。这种行为可以理解，因为它允许 Kubernetes 服务利用所有集群资源为大量客户提供服务。但另一方面，由资源泄漏、不稳定或异常 Pod 导致的过度资源消耗，可能会耗尽所有资源，导致其他 Pod 无法使用。想象一下，如果一个程序失控并消耗了所有可用的 CPU，那将是多么危险。根本原因可能在于糟糕的开发者、糟糕的代码，或者仅仅是运气不好——最重要的是要能控制你的 Kubernetes 集群。你可以对 Kubernetes 集群应用 CPU 和内存资源限制，以防止这种潜在的有害情况发生。

可观测性是每个成功服务的支柱。从数据中预测趋势并获取有意义的信息比以往任何时候都重要。

### 指标

为了保证 Kubernetes 集群的健康，集群管理员团队和服务可靠性团队必须获取一些数据并进行预测。在 Kubernetes 集群中管理指标和日志是保证应用程序业务连续性的方法。OpenTelemetry (`https://opentelemetry.io/`) 项目正试图在全球范围内标准化指标。该项目提供了工具、软件开发工具包和 API，用于辅助遥测数据（日志、指标和链路）的生成、收集和导出。它们帮助你分析软件的性能和行为。Prometheus 指标将数据存储在 Prometheus 内部。`PromQL` 是其用于跨数据搜索的查询语言。

控制平面和数据平面以 Prometheus 格式创建指标。你可以通过命令行以原始格式（JSON）查看它们：

```
$ kubectrl get –raw /metrics
```

你也可以通过 Grafana 仪表盘以图形方式展示这些数据。性能监控、设置告警以及从日志和指标中获取洞察，对于组织内的决策制定都具有极大的价值。

### CPU 资源

Kubernetes CPU 资源以毫核（millicores）为单位定义。你可以在末尾添加字母 `m` 来指定任意整数值。每个虚拟 CPU 内核的值为 `1000m`。如果你想指定一个 CPU 内核的 50%，可以使用值 `500m`；而对于两个完整的 CPU 内核，则使用值 `2000m`。

为你容器设置 CPU 使用限制。当集群有足够的可用容量时，容器保证能够获得其所请求的 CPU 资源。要指定软限制，请在容器资源清单中使用 `resources:requests` 字段来设置容器的 CPU 请求。要指定硬限制，则使用 CPU 限制，同样包含 `resources:limits` 字段。

`vish/stress` 容器镜像是一个著名的 CPU 压力测试镜像，允许你测试集群、设置一些限制和请求，然后查看结果。你可以在许多容器注册中心找到它，例如 Docker Hub (`https://hub.docker.com/r/vish/stress`)。

清单 4-37 的剧本在 `cpu-example` 命名空间中执行了 CPU 压力测试 `cpu-demo-pod`，并设置了一些 CPU 限制和请求。

```yaml
- name: k8s cpu
  hosts: all
  vars:
    myproject: "cpu-example"
  tasks:
    - name: namespace present
      kubernetes.core.k8s:
        kind: Namespace
        name: "{{ myproject }}"
        state: present
        api_version: v1
    - name: cpu pod
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: v1
          kind: Pod
          metadata:
            name: cpu-demo
            namespace: "{{ myproject }}"
          spec:
            containers:
              - name: cpu-demo-pod
                image: vish/stress
                resources:
                  limits:
                    cpu: "1"
                  requests:
                    cpu: "0.5"
                args:
                  - -cpus
                  - "2"
```

清单 4-37 `cpu.yml` Ansible 剧本文件

像往常一样，你在 Ansible 控制器上使用清单中的 localhost 执行代码，如清单 4-38 所示。

```
localhost ansible_connection=local
```

清单 4-38 清单文件

你可以使用 `ansible-playbook` 命令行工具执行 `cpu.yml` 剧本：

```
$ ansible-playbook -i inventory cpu.yml
```

请注意，在此压力测试中，尽管进程请求了更多资源（2.0 个 CPU），但 Kubernetes 集群仍然遵守了 0.5 个 CPU 的请求（软限制）和最多 1.0 个 CPU 的限制（硬限制）。你可以使用 `kubect` 命令行并指定 `cpu-example` 命名空间和 `cpu-demo` Pod 名称来验证此行为：

```
$ kubect get pod cpu-demo --namespace=cpu-example --output=yaml
[...]
resources:
  limits:
    cpu: "1"
  requests:
    cpu: 500m
[...]
```

你可以使用 `cpu.yaml` 剧本，更改 Pod 名称来为 Kubernetes 集群中的任何 Pod 设置 CPU 限制和请求。

### 内存资源

Kubernetes 内存资源以字节及其倍数定义。通常使用 mebibyte 作为内存单位，遵循二进制幂 1024 KiB，而非十进制单位 1000 kB。

你可以限制 Pod 的内存使用，以防止危险的内存泄漏。Kubernetes 集群会遵守用户指定的限制和请求。要为容器指定内存请求，请在容器资源清单中包含 `resources:requests` 字段。要指定内存限制，请指定 `resources:limits`。

`polinux/stress` 容器镜像是一个著名的内存压力测试镜像，允许你测试集群并设置关于 RAM 使用的一些限制和请求。你可以在最流行的容器注册中心找到它，例如 Docker Hub (`https://hub.docker.com/r/polinux/stress`)。

清单 4-39 中的剧本在 `mem-example` 命名空间中执行了内存演示应用 `memory-demo-pod`，从而设置了一些内存限制和请求。

```yaml
- name: k8s memory
  hosts: all
  vars:
    myproject: "mem-example"
  tasks:
    - name: namespace present
      kubernetes.core.k8s:
        kind: Namespace
        name: "{{ myproject }}"
        state: present
        api_version: v1
    - name: memory pod
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: v1
          kind: Pod
          metadata:
            name: memory-demo
            namespace: "{{ myproject }}"
          spec:
            containers:
              - name: memory-demo-pod
                image: polinux/stress
                resources:
                  requests:
```


如你所见，该 Pod 设置了 100 MiB 的内存请求和 200 MiB 的内存限制。在执行过程中，该 Pod 尝试分配 500 MiB 的内存，这是不被允许的。

你可以使用以下命令验证 Pod 限制是否成功应用：

```
$ kubect get pod memory-demo --namespace=mem-example --output=yaml

[...]

resources:

  limits:

    memory: 200Mi

  requests:

    memory: 100Mi

[...]
```

### 命名空间资源

为每个 Pod 分配资源粒度很细，但可能令人生畏。一种更持久的方法是在命名空间级别定义资源需求。

创建命名空间后，你可以添加一个 `ResourceQuotas` Kubernetes 对象，该对象为每个命名空间定义 CPU 和内存的限制与请求。一个更强大的 Kubernetes 对象是 `LimitRange`。与将命名空间视为整体的 `ResourceQuotas` Kubernetes 对象不同，`LimitRange` Kubernetes 对象适用于单个 Pod。

#### GPU 资源

目前，`Kubernetes` 并未提供原生工具来管理集群的图形处理单元（`GPU`）资源。`GPU` 是构建和训练深度学习（`DL`）及机器学习（`ML`）算法、并将人工智能（`AI`）项目投入生产的关键组件。目前，只能以静态方式分配`GPU`资源，且仅能分配到 Pod 的工作节点上。以色列特拉维夫的初创公司 `Run:AI` 创建了 `Atlas AI Orchestration Platform`，用于汇集可用的`GPU`资源，高效优化调度、分配工作负载，并在集群中设置优先级调度方案。更多详情请访问官网 [`https://www.run.ai`](https://www.run.ai)。

#### 配置 Pod 使用存储卷

Pod 是短暂的；其文件系统仅在 Pod 运行期间存在。因此，当 Pod 终止或重启时，所有文件系统更改都会丢失。存储卷允许你分配更持久、独立于 Pod 生命周期的存储。这对于有状态应用程序、数据湖（结构化、半结构化和非结构化数据）以及数据库尤为重要。

例如，假设你想运行一个 `Redis` 服务器。`Redis` 是一款采用 BSD 开源许可证的流行内存数据结构存储系统，可用作 `NoSQL` 数据库、缓存和消息代理。清单 4-40 所示的 `Ansible Playbook` 创建了 `volume-example` 命名空间，其中包含一个基于 `redis` 容器镜像的 Pod。它还提供了一个 `redis-storage` 存储，用于保存应用程序中创建的数据。

```yaml
- name: k8s volume

  hosts: localhost

  gather_facts: false

  connection: local

  vars:

    myproject: "volume-example"

  tasks:

    - name: create namespace

      kubernetes.core.k8s:

        kind: Namespace

        name: "{{ myproject }}"

        state: present

        api_version: v1

    - name: pod with storage

      kubernetes.core.k8s:

        state: present

        namespace: "{{ myproject }}"

        definition:

          apiVersion: v1

          kind: Pod

          metadata:

            name: redis

          spec:

            containers:

              - name: redis

                image: redis

                volumeMounts:

                  - name: redis-storage

                    mountPath: /data/redis

            volumes:

              - name: redis-storage

                emptyDir: {}
```

清单 4-40 `storage.yml` Ansible Playbook 文件

清单 4-41 中的清单文件通过本地连接在当前 `Ansible Controller` 上执行 `Ansible Playbook`。

```
localhost ansible_connection=local
```

清单 4-41 清单文件

使用 `ansible-playbook` 命令成功执行后，输出包含以下内容：

*   托管主机：`localhost`
*   Play 结果摘要：`ok=2 changed=2`
*   任务状态：

```
TASK [create volume-example namespace]

changed: [localhost]

TASK [pod with storage]

changed: [localhost]
```

当命名空间在 `Kubernetes` 集群中成功创建且 Pod 成功创建时，会收到 `changed` 状态。否则，如果命名空间或 Pod 已存在于集群中（Ansible 幂等性属性），则会收到 `ok` 状态。你可以通过命令行或仪表板（如图 4-15 所示）验证操作是否成功。

![img/541143_1_En_4_Fig15_HTML.png](img/541143_1_En_4_Fig15_HTML.png)

`Red Hat OpenShift` 页面的截图。左侧面板包含菜单选项，其中工作负载下的 `Pods` 选项被选中。右侧是三个表格，分别列出了下拉菜单“项目”和“volume-example”下的容器、存储卷和条件。

图 4-15 `OpenShift` 控制台中的存储 Pod

#### 在 Kubernetes 上一次性应用多个 YAML 文件

使用 `Kubernetes` 部署复杂应用或服务需要按精确顺序创建多个对象（命名空间、Pod、服务、部署等）。尤其是在快速部署应用时，此任务可能需要频繁重复。无论是手动执行还是在部署流水线中执行，以下代码都很有帮助。

Ansible 模块 `k8s` 和 `Ansible lookup 插件` `fileglob`（两者均包含在所有安装中）使你能够列出匹配模式的文件。`fileglob` lookup 插件以 `ansible.builtin.fileglob` 形式分发。你可以指定以下参数：

```
- "./defs/*.yaml"
```

`*.yaml` 命令会列出目标节点上 `defs` 目录下所有扩展名为 `yaml` 的文件。显然，这些 `*.yaml` YAML 文本文件被假定为 Kubernetes 对象清单文件。Ansible 将按字母顺序处理它们。某些服务需要精确的顺序，在这种情况下，文件列表就很有用。以下 Ansible 列表按顺序部署了一个命名空间、一个 Pod 和一个服务：

```
- "./defs/namespace.yaml"

- "./defs/pod.yaml"

- "./defs/service.yaml"
```

Ansible 使用 `k8s` 模块（全名为 `kubernetes.core.k8s`，你在前文已了解）处理每个清单文件。你将使用 `template lookup` 插件读取每个清单文件的内容。该插件非常强大，因为它能够检索文件内容并借助 Jinja2 编程语言进行模板化处理。`Jinja` 是适用于 `Python` 编程语言的 Web 模板引擎。

完整的 `Ansible Playbook` 如清单 4-42 所示。

```yaml
- name: k8s multiple

  hosts: all

  tasks:

    - name: k8s resources

      kubernetes.core.k8s:
```


```yaml
definition: "{{ lookup('template', '{{ item }}') | from_yaml }}"

with_fileglob:
  - "./defs/namespace.yaml"
  - "./defs/pod.yaml"
  - "./defs/service.yaml"
```

清单 4-42 `multiple.yml` Ansible Playbook 文件

以下 `inventory` 文件通过本地连接在当前 `Ansible Controller` 上执行 `Ansible Playbook`。请参见清单 4-43。

```
localhost ansible_connection=local
```

清单 4-43 清单文件

`YAML` 清单文件已包含在本书前面的章节中。

在启动代码之前，请确保 `YAML` 清单文件存在于目标节点上。如果未找到 `YAML` 清单文件，Ansible 将继续处理下一个文件，而不执行 `Kubernetes` 请求。使用 `ansible-playbook` 命令成功执行后，输出包含以下内容：

*   托管主机：`localhost`
*   Play 结果摘要：`ok=2 changed=1`
*   任务状态：

```
TASK [k8s resources]
changed: [localhost] => (item=./defs/namespace.yaml)
changed: [localhost] => (item=./defs/pod.yaml)
changed: [localhost] => (item=./defs/service.yaml)
```


当对象已存在于`Kubernetes`集群中时，你将获得`ok: [localhost]`状态。

## 关键要点

在本章中，你学习了如何安装`Kubernetes`集群以及如何在其中创建对象。`Kubernetes`是一项令人惊叹的技术，它能够支持并简化全球规模应用和服务的执行，并具备众多功能。在底层，它使用了大量用于服务、部署和网络的对象。本章探讨了主要组件，并解释了如何部署你的`Hello`应用和服务。你可以利用`Kubernetes`编排与`Ansible`自动化的组合，简化集群及其内部运行应用的软件生命周期。从安装到应用部署，`Ansible`就是一把“瑞士军刀”。在接下来的章节中，你将初步涉足软件部署和集群管理的用例，并探索最流行的`Kubernetes`云供应商。

脚注 1

# 5. 适用于 K8s 数据面的 Ansible

Ansible 是全球所有 IT 专业人员、DevOps 人员、应用开发人员、站点可靠性工程师（SRE）和 IT 运维团队的宝贵工具。本章将探讨现代开发团队的一些激动人心的用例。在当今快节奏的世界中，应用敏捷方法论和持续集成，以及快速向客户部署应用程序至关重要。许多组织的软件开发团队已采纳软件开发生命周期（SDLC）方法论（见图 5-1）。

![一张 SDLC 模型图，包含循环过程。需求分析指向规划，随后是架构设计、软件开发、测试、部署，再回到需求分析。](img/541143_1_En_5_Fig1_HTML.png)

图 5-1
SDLC 模型

SDLC 方法论包括以下阶段：

1.  **需求分析**：识别问题和用例。
2.  **规划**：定义所需的成本和资源。
3.  **架构设计**：确定设计规范要求。
4.  **软件开发**：构建软件。
5.  **测试**：测试缺陷和不足，并验证是否符合规范。
6.  **部署**：向客户发布产品并获取反馈。

正如您所见，SDLC 方法论是一个采用敏捷方法论的循环过程。例如，在一个冲刺周期内，您必须发布一个最小可行产品（MVP）并丰富其功能。其他可采用的方法论包括瀑布模型、螺旋模型、极限编程（XP）等。

十二要素应用^(²)是构建软件即服务（SaaS）应用的重要方法论，可应用于任何编程语言，并支持任意组合的后端服务（数据库、队列、内存缓存等）。这十二个要素基于 Heroku 平台上数十万应用的开发、运维和扩展经验：

1.  **基准代码**：在版本控制中跟踪一份基准代码，实现多次部署。
2.  **依赖**：显式声明并隔离依赖。
3.  **配置**：将配置存储在环境中。
4.  **后端服务**：将后端服务视为附加资源。
5.  **构建、发布、运行**：严格分离构建和运行阶段。
6.  **进程**：将一个或多个无状态进程形式执行应用。
7.  **端口绑定**：通过端口绑定导出服务。
8.  **并发**：通过进程模型进行水平扩展。
9.  **易处理**：通过快速启动和优雅关闭进程来最大化健壮性。
10. **开发/生产环境对等**：尽可能保持开发、预发布和生产环境一致。
11. **日志**：将日志视为事件流。
12. **管理进程**：将管理/运维任务作为一次性进程运行。

十二要素应用原则为开发可在任何云平台上运行的可扩展、弹性且可维护的应用奠定了基础。充分理解十二要素应用方法论，是构建能够利用 Kubernetes 高级功能的云原生应用不可或缺的要求。

Kubernetes 数据面由您的开发团队为满足目标客户和利益相关者需求而创建的云原生应用所填充。您可以利用 Ansible 来提高软件部署的速度。

## 配置 Java 微服务

配置 Java 微服务包括几个步骤。首先，云原生应用遵循一组松散耦合、相互协作的微服务的架构设计模式和结构。这将实现持续集成和持续交付，并使应用更容易扩展。

接下来，您需要创建三个类：配置类、应用类和主类。配置类定义 bean 及其依赖关系，应用类设置应用上下文，主类用于运行应用。您还应创建一个构建文件来指定如何构建和配置应用（通常是`Jenkinsfile`）。

最后，您需要配置微服务可能用于存储或处理数据的外部服务，例如数据库和消息系统。这涉及设置适当的连接参数和安全协议。完成所有这些后，您就可以部署微服务并开始使用它了。

要使用 Kubernetes 配置 Java 微服务，首先需要设置 Kubernetes 集群并创建必要的资源，例如部署和服务。集群设置完成后，您需要创建定义应用组件及其依赖项（如数据库和消息系统）的配置文件。Kubernetes 将使用此配置文件来创建应用 Pod 和服务。完成此操作后，您需要使用 Kubernetes 或 Docker 等部署工具将应用部署到集群。应用运行后，您需要配置 Kubernetes 资源以确保应用安全且性能最优。最后，您需要监控应用以确保其正常运行，且不浪费您的资源（内存泄漏、CPU 节流等）。

例如，评估 Quarkus 项目，这是一个由 Red Hat 以开源 Apache 许可证 2.0 发布的 Java 框架，可作为一个运行时环境。其著名的 Kubernetes 原生 Java 栈非常适合 OpenJDK HotSpot 和 GraalVM，且占用空间小。它与最流行的 Java 库和标准兼容。与传统 JVM 执行栈相比，其主要优势在于毫秒级启动、低内存利用率以及更小的容器镜像。

用于创建 Java 微服务应用的流行框架是 Spring Boot。在撰写本书时，Spring Boot 是世界上最流行的 Java 框架，并拥有全球庞大的开发者社区支持。Spring Initializr 使您能够启动项目并快速将其打包为 JAR 文件。

容器化 Spring Boot 应用有多种选择。由于您已经在构建 Spring Boot JAR 文件，因此只需要直接调用插件。最常见的构建自动化工具是 Maven 和 Gradle 命令行工具：

* Apache Maven：`$ mvn spring-boot:build-image`
* Gradle：`$ gradle bootBuildImage`

对于 Windows 平台，请改用`gladlew`和`mvnw`命令。

### 演示 Java Web 应用程序

以下示例展示了如何在 Spring MVC 基础上集成 Spring Web 来构建 Web 和 RESTful 应用程序，并将其作为由 Apache Tomcat 提供支持的嵌入式容器进行分发。这是一个纯 Java 应用程序，用于创建简单的 RESTful API 接口。

第一步是从网站[`https://start.spring.io/`](https://start.spring.io/)启动 Spring Initializr。然后选择 Gradle 或 Maven 以及您想要使用的 Java 语言。接着在依赖项中指定 Spring Web。准备就绪后，选择“生成”按钮下载包含已配置好 Web 应用程序的示例 ZIP 文件压缩包。最终选择使用 Gradle 构建工具、Java 语言以及带有 Spring Web 的 Spring Boot，如图 5-2 所示。

![该屏幕显示 Spring 项目应用程序，包括项目、语言、Spring Boot、元数据、依赖项，以及底部的生成、探索和共享选项。](img/541143_1_En_5_Fig2_HTML.png)

图 5-2
Spring Web 项目的 Spring Initializr

Web 生成的 ZIP 文件压缩包包含了使用 Spring 框架的 Web 应用程序的样板文件。下载并从 ZIP 文件中提取后，从`src/main/java/com/example/demo`目录中删除名为`Application.java`的示例文件，并在同一目录中创建`HelloController.java`文件，其代码如清单 5-1 所示。

```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.RestController;

@RestController

public class HelloController {

@GetMapping("/")

public String index() {

return "Ansible For Kubernetes By Examples";

}

}
```

清单 5-1

`HelloController.java`文件

该代码使用了 Spring MVC。`HelloController` 类被标记为 `@RestController`，用于处理 Web 请求。`@GetMapping` 将 `/` 映射到 `index()` 方法。

当从浏览器或命令行使用 `curl` 调用时，该方法会返回指定的文本消息。这是因为 `@RestController` 结合了 `@Controller` 和 `@ResponseBody`，这两个注解导致 Web 请求返回数据而不是视图。

您需要自定义 `src/main/java/com/example/demo` 目录中的 Spring Initializr 简单应用程序类文件 `Application.java`，如清单 5-2 所示。

```java
package com.example.demo;

import java.util.Arrays;

import org.springframework.boot.CommandLineRunner;

import org.springframework.boot.SpringApplication;

import org.springframework.boot.autoconfigure.SpringBootApplication;

import org.springframework.context.ApplicationContext;

import org.springframework.context.annotation.Bean;

@SpringBootApplication

public class Application {

public static void main(String[] args) {

SpringApplication.run(Application.class, args);

}

@Bean

public CommandLineRunner commandLineRunner(ApplicationContext ctx) {

return args -> {

String[] beanNames = ctx.getBeanDefinitionNames();

Arrays.sort(beanNames);

for (String beanName : beanNames) {

System.out.println(beanName);

}

};

}

}
```

清单 5-2 `Application.java` 文件

请注意，`main()` 方法（即 Java 解释器调用的第一个方法）使用 Spring Boot 启动应用程序。您可以在您喜欢的终端中使用以下命令运行应用程序：

```bash
$ gradle bootRun
```

如果您使用 Maven，请在终端窗口（在包含目录中）运行以下命令：

```bash
$ mvn spring-boot:run
```

结果如图 5-3 所示。

![img/541143_1_En_5_Fig3_HTML.png](img/541143_1_En_5_Fig3_HTML.png)

一个多行文本的屏幕截图，显示任务当前已完成 80%，并且已运行 8 分 35 秒。

图 5-3 正在执行 Gradle 构建工具

您可以轻松地在您的工作站上本地测试应用程序，并通过 `localhost:8080` 接口连接到您的 API 接口进行访问，如图 5-4 所示。

![img/541143_1_En_5_Fig4_HTML.png](img/541143_1_En_5_Fig4_HTML.png)

一行文本片段。内容为“Ansible for Kubernetes by examples”。

图 5-4 Hello 应用程序的输出

当您的应用程序被打包成 JAR 文件时，您可以使用清单 5-3 中所示的 `Containerfile`，将 `target/*.jar` 目录中的所有内容复制到镜像中，从而将其部署为容器镜像。

```dockerfile
FROM openjdk:21

VOLUME /tmp

ARG JAR_FILE

COPY target/*.jar app.jar

ENTRYPOINT ["java","-jar","/app.jar"]
```

清单 5-3 `Containerfile`

现在，您可以使用 Maven 或 Gradle 构建工具将应用程序编译为容器：

* Maven: `$ mvn spring-boot:build-image`
* Gradle: `$ gradle bootBuildImage`

容器构建过程的输出类似于 Gradle 构建工具提供的图 5-5 中显示的输出。

![img/541143_1_En_5_Fig5_HTML.png](img/541143_1_En_5_Fig5_HTML.png)

一个多行文本的屏幕截图，显示镜像在 22 秒内成功构建，5 个可操作任务，1 个已执行，4 个为最新状态。

图 5-5 Hello 应用程序的输出

在此过程结束时，带有 `0.0.1-SNAPSHOT` 标签的 `demo` 镜像即可用在工作站上。您可以使用 Docker Desktop 分析生成的镜像，如图 5-6 所示。

![img/541143_1_En_5_Fig6_HTML.jpg](img/541143_1_En_5_Fig6_HTML.jpg)

屏幕显示 Docker Desktop 列出了从 0 到 8 的层，包括存储容量、镜像、漏洞和软件包。

图 5-6 包含您的应用程序的 Hello 容器

容器镜像构建完成后，您可以使用 Docker 命令（类似于 Podman 的命令）在本地执行：

```bash
$ docker run --name=demo demo:0.0.1-SNAPSHOT
```

执行启动包含 JVM 和 Tomcat Web 服务器的容器，并产生如图 5-7 所示的输出。

![img/541143_1_En_5_Fig7_HTML.png](img/541143_1_En_5_Fig7_HTML.png)

屏幕显示 Spring Boot 版本。命令“docker run name demo demo 0 0 1 SNAPSHOT”执行一个具有特定 JVM 内存配置并启用了本机内存跟踪的 Spring Boot 应用程序。

图 5-7 运行容器化的 Java 应用程序

现在您已准备好将镜像上传到容器注册表。当您的容器注册表需要身份验证时，您需要执行以下命令：

```bash
$ docker login
```

现在您可以将镜像重命名以匹配您的容器注册表格式（Docker 建议使用默认的 Docker Hub），并执行镜像的上传（推送操作）：

```bash
$ docker tag demo:0.0.1-SNAPSHOT lucab85/demo

$ docker push lucab85/demo
```

成功的操作如图 5-8 所示。它会在屏幕上报告镜像摘要信息：

![img/541143_1_En_5_Fig8_HTML.png](img/541143_1_En_5_Fig8_HTML.png)

屏幕显示用户已登录 docker，标记了一个 demo 镜像，将其推送到一个存储库，并且在输出中给出了推送镜像的过程。

图 5-8 将容器镜像上传到容器注册表

```
latest: digest: sha256:2b07da21327fc17f9a93f789d4dd1e0b859bab126c91b5b044af97356772e816 size: 5325
```

成功上传到容器注册表后，您可以执行此应用程序的 Kubernetes 部署。需要用到清单 5-4 中所示的 Kubernetes 部署。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ansiblebyexamples
spec:
  selector:
    app: ansiblebyexamples
  ports:
    - port: 80
      targetPort: 8080
  type: LoadBalancer
```

清单 5-5 `hello-service.yaml` 清单

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ansiblebyexamples
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ansiblebyexamples
  template:
    metadata:
      labels:
        app: ansiblebyexamples
    spec:
      containers:
        - name: ansiblebyexamples
          image: demo:0.0.1-SNAPSHOT
          ports:
            - containerPort: 8080
          imagePullPolicy: Always
```

清单 5-4 `hello-deployment.yaml` 清单文件

您可以通过 Ansible Playbook 手动执行该 Kubernetes YAML 清单文件。

```bash
$ kubectl apply -f hello-deployment.yaml
```

## 无状态：使用 Redis 部署 PHP 留言簿应用

在 Kubernetes 中，所有无状态应用都能完美扩展。无状态意味着实例可以在任何时间停止、重启或复制，而不会导致数据丢失或行为不一致。您可以使用 Redis 数据库来存储数据结构。Redis 是著名的键值数据库，具备内存缓存和消息代理功能，数据持久性为可选配置。图 5-9 展示了您将使用 Redis 部署的留言簿应用架构。

![](img/541143_1_En_5_Fig9_HTML.png)

该框图展示了三个与 Redis 连接的留言簿。

**图 5-9**  
*留言簿应用架构*

要使用 Redis 部署 PHP 留言簿应用，首先需要设置一个 Redis 数据库服务器来存储应用数据。完成此操作后，您可以在 Kubernetes 集群中部署三个前端留言簿应用副本。应用部署完成后，即可供用户测试和使用。

首先，您需要使用来自 Docker Hub 容器注册中心的官方`redis`镜像最新版本(7.0.8)创建一个 Redis 领导者(leader)部署来存储数据。此部署应运行一个副本，并监听网络端口 6379。

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-db
  labels:
    app: redis
    role: db
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
        role: db
        tier: backend
    spec:
      containers:
        - name: leader
          image: "docker.io/redis:7.0.8"
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          ports:
            - containerPort: 6379
清单 5-6
redis-deployment.yaml 清单文件
```

Redis 服务 YAML 文件如清单 5-7 所示。

```
apiVersion: v1
kind: Service
metadata:
  name: redis-db
  labels:
    app: redis
    role: db
    tier: backend
spec:
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
    role: db
    tier: backend
清单 5-7
redis-service.yaml 清单文件
```

您还需要创建一个配置文件，用于定义应用组件及其依赖关系（如数据库和消息系统）。Kubernetes 将使用此配置文件创建应用 Pod 和服务。集群设置完成并创建配置文件后，您可以使用 Kubernetes 或 Docker 等部署工具部署应用。请参见清单 5-8。

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
      tier: frontend
  template:
    metadata:
      labels:
        app: guestbook
        tier: frontend
    spec:
      containers:
        - name: php-redis
          image: gcr.io/google_samples/gb-frontend:v5
          env:
            - name: GET_HOSTS_FROM
              value: "dns"
          resources:
            requests:
              cpu: 100m
              memory: 100Mi
          ports:
            - containerPort: 80
清单 5-8
frontend-deployment.yaml 清单文件
```

留言簿应用服务如清单 5-9 所示。

```
apiVersion: v1
kind: Service
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  type: LoadBalancer
  ports:
    - port: 80
  selector:
    app: guestbook
    tier: frontend
清单 5-9
frontend-service.yaml 清单文件
```

应用部署完成后，您可以进行测试和使用。最后，您需要配置 Kubernetes 资源以确保应用安全且性能最佳。架构的一个改进是在 Redis 数据库和前端之间使用一些 Redis“追随者”(followers)节点。通过“追随者”改进，您可以为单一副本的 Redis 数据库（也称为“领导者”）实现高可用性。

您可以使用“在 Kubernetes 上一次应用多个 YAML 文件”的 Ansible Playbook 轻松部署无状态留言簿应用；更多详情请参见第 4 章。

## Kustomize：少即是多

Kustomize 是一款出色的工具，用于生成 Kubernetes YAML 资源。它节省了为您的用例创建可用资源工件的时间。它通过一个特殊的“kustomization”文件创建 Kubernetes 对象。它提供了一种在单个清单文件中定义多个对象的方法，以及自定义和覆盖现有对象设置的选项。Kustomize 还允许您利用模板和变量的强大功能，使自定义和部署到 Kubernetes 集群的对象更加容易。Kustomize 可用于管理多个环境、创建复杂部署以及跨多个命名空间管理资源。您将在下一节中使用 Kustomize。Kustomize 工具自 Kubernetes 1.14 版本（`kustomize build`流程版本 2.0.3）起已得到支持。

您可以通过运行以下命令查看包含 kustomization 文件的目录中的资源：

```
$ kubectl kustomize 
```

要在您的 Kubernetes 集群中应用这些资源，请使用`kubectl`命令的`--kustomize`或`-k`参数：

```
$ kubectl apply –kustomize 
```

Ansible 支持使用`kubernetes.core.kustomize`查询插件来执行 Kustomization 目录。清单 5-10 所示的 Ansible Playbook 在`myproject`变量指定的命名空间中的`kustomization`目录下执行自定义操作。

```
- name: k8s ns
  hosts: all
  vars:
    myproject: "ansible-examples"
    kustomize_dir: "kustomization"
  tasks:
    - name: namespace {{ myproject }} present
      kubernetes.core.k8s:
        api_version: v1
        kind: Namespace
        name: "{{ myproject }}"
        state: present
    - name: create kubernetes resource using lookup plugin
      kubernetes.core.k8s:
        namespace: "{{ myproject }}"
        definition: "{{ lookup('kubernetes.core.kustomize', dir=kustomize_dir) }}"
清单 5-10
kustomization.yml 文件
```

## Stateful：使用持久卷部署 WordPress 和 MySQL

有状态应用需要持久化数据，而无状态应用则不需要。一个简单的例子是基于 WordPress 网页框架构建的常见应用，它部署在 MySQL 数据库之上。要使用 Kubernetes 部署 WordPress 和 MySQL，你需要持久卷来存储数据库和应用数据。首先，你必须创建一个 Kubernetes 集群并配置必要的资源。这将使你能够将 WordPress 和 MySQL 部署为两个独立的服务。你需要一个 `PersistentVolume` 来存储数据，并在部署层面声明 `PersistentVolumeClaims`。图 5-10 展示了这种架构。

![](img/541143_1_En_5_Fig10_HTML.png)

*图 5-10：使用 MySQL 应用的 WordPress 架构*

接下来，为每个服务创建配置文件。这些文件定义了应用的组件及其依赖项，例如数据库和消息系统。创建配置文件后，你可以使用一个定制化文件（参见清单 5-11）将应用部署到 Kubernetes，该文件链接到你的应用所需的 `Deployment`、`Service` 和 `PersistentVolume` Kubernetes 资源（参见清单 5-12 和 5-13）。

```
apiVersion: v1
kind: Service
metadata:
name: wordpress
labels:
app: wordpress
spec:
ports:
- port: 80
selector:
app: wordpress
tier: frontend
type: LoadBalancer

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: wp-pv-claim
labels:
app: wordpress
spec:
accessModes:
- ReadWriteOnce
resources:
requests:
storage: 20Gi

apiVersion: apps/v1
kind: Deployment
metadata:
name: wordpress
labels:
app: wordpress
spec:
selector:
matchLabels:
app: wordpress
tier: frontend
strategy:
type: Recreate
template:
metadata:
labels:
app: wordpress
tier: frontend
spec:
containers:
- image: wordpress:6.1.1-apache
name: wordpress
env:
- name: WORDPRESS_DB_HOST
value: wordpress-mysql
- name: WORDPRESS_DB_PASSWORD
valueFrom:
secretKeyRef:
name: mysql-pass
key: password
ports:
- containerPort: 80
name: wordpress
volumeMounts:
- name: wordpress-persistent-storage
mountPath: /var/www/html
volumes:
- name: wordpress-persistent-storage
persistentVolumeClaim:
claimName: wp-pv-claim
```

*清单 5-13：wordpress.yaml 文件*

```
apiVersion: v1
kind: Service
metadata:
name: wordpress-mysql
labels:
app: wordpress
spec:
ports:
- port: 3306
selector:
app: wordpress
tier: mysql
clusterIP: None

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: mysql-pv-claim
labels:
app: wordpress
spec:
accessModes:
- ReadWriteOnce
resources:
requests:
storage: 20Gi

apiVersion: apps/v1
kind: Deployment
metadata:
name: wordpress-mysql
labels:
app: wordpress
spec:
selector:
matchLabels:
app: wordpress
tier: mysql
strategy:
type: Recreate
template:
metadata:
labels:
app: wordpress
tier: mysql
spec:
containers:
- image: mysql:5.7.41
name: mysql
env:
- name: MYSQL_ROOT_PASSWORD
valueFrom:
secretKeyRef:
name: mysql-pass
key: password
ports:
- containerPort: 3306
name: mysql
volumeMounts:
- name: mysql-persistent-storage
mountPath: /var/lib/mysql
volumes:
- name: mysql-persistent-storage
persistentVolumeClaim:
claimName: mysql-pv-claim
```

*清单 5-12：mysql.yaml 文件*

```
secretGenerator:
- name: mysql-pass
literals:
- password=YOUR_PASSWORD
resources:
- mysql.yaml
- wordpress.yaml
```

*清单 5-11：kustomization.yaml 文件*

你可以通过手动执行以下命令来将资源应用到你的 Kubernetes 集群：

```
$ kubectl apply -k ./
```

或者，你可以使用 Ansible 的 `kubernetes.core.kustomize` 查找插件来自动执行上一节描述的 Kustomization 目录。

Kubernetes 运算符 (operator) 通常用于管理 Kubernetes 上的复杂有状态应用。编写运算符通常是一个完整的软件项目，需要使用底层 API 并编写样板代码。Operator SDK 使用 `controller-runtime` 库，通过提供高级 API、脚手架和代码生成工具以及针对用例的扩展，使得编写运算符更加容易。Operator SDK 可以为 Ansible 运算符生成样板代码，也可以为 Golang 和 Helm 生成。

## 安全命名空间（Pod 安全准入）

实施适当的 Kubernetes 安全措施可以节省时间，并保护你的组织免受意外行为的影响。Pod 安全的最佳实践是在命名空间级别应用 Pod 安全标准（Pod 安全策略）。这可能只是一个简单的警告消息，也可以在某些容器不符合验收标准时拒绝其部署。你在命名空间级别实施策略。此策略定义了命名空间的安全规则，包括谁可以访问哪些资源以及允许的流量类型。以前，配置 Pod 安全策略是为了确保对命名空间内的 Pod 强制执行安全规则。`PodSecurityPolicy` 在 Kubernetes 版本 1.21 中已被弃用，并在版本 1.25 中从 Kubernetes 中移除。Kubernetes 实现了基于角色的访问控制（RBAC）。你可以配置 RBAC 以确保只有授权用户才能访问命名空间中的资源。完成后，Pod 安全标准将在命名空间级别应用。从 Kubernetes 版本 1.23 开始，Pod 安全准入（PSA）默认在每个集群和命名空间级别的 Kubernetes 中启用。它允许你使用这些内置的 Pod 安全标准模式：

- `enforce (baseline)`

- `audit (restricted)`

- `warn (restricted)`

使用内置 Pod 安全准入的 Kubernetes 标签，可以在命名空间级别启用 Pod 安全标准。你可以使用以下标签来设置 Pod 安全标准策略：

- `MODE` 设置 Pod 安全标准模式：`enforce`、`audit`、`warn`

- `LEVEL` 设置 Pod 安全标准级别：`privileged`、`baseline` 或 `restricted`

```
pod-security.kubernetes.io/<MODE>: <LEVEL>
```

以下命令在每次你尝试获取 `latest` 标签时，在 baseline 级别启用 `warn` Pod 安全标准：

```
$ kubectl label --overwrite ns example pod-security.kubernetes.io/warn=baseline pod-security.kubernetes.io/warn-version=latest
```

从现在开始，每当你尝试为 Pod 获取 `latest` 标签时，都会在输出中收到一条警告，提醒你违反了策略：

```
violate PodSecurity "restricted:latest"
```

这条警告信息提醒你遵循 Kubernetes 最佳实践，即指定特定标签而不是使用 `latest` 标签。

### 安全 Pod 资源 (AppArmor)

`AppArmor` 是一种 Linux 安全工具，其工作方式是先授予访问权限，而不是施加限制。有时 `AppArmor` 会与 `SELinux` 混淆；主要区别列于表 5-1。

**表 5-1** AppArmor 与 SELinux 对比

| 特性 | AppArmor | SELinux |
| --- | --- | --- |
| 访问控制 | 基于路径的安全配置文件 | 基于文件标签的安全策略 |
| Linux 发行版 | 主要用于 SUSE 和 Ubuntu | 主要用于 RHEL/Fedora 系统 |
| 控制级别 | 中等 | 高 |

自 1.4 版本起，Kubernetes 就已支持 AppArmor。在撰写本书时，通过 Kubernetes 的注解（annotation）来使用此功能。当其升级为正式发布（GA）后，每个注解都将成为一个 Kubernetes 对象字段。AppArmor 用于限制容器对资源的访问；您需要为容器创建一个 AppArmor 配置文件。此配置文件将定义容器的安全规则，例如它可以访问哪些文件和目录、可以发起哪些系统调用、以及可以与哪些其他容器或进程进行交互。此外，您还需要配置容器运行时，以确保在容器启动时应用该 AppArmor 配置文件。支持 AppArmor 技术的 Kubernetes 容器运行时包括 Docker、CRI-O 和 containerd。完成这些操作后，容器将被限制在 AppArmor 配置文件定义的访问规则之内。

通过为每个 Pod 添加以下注解来指定 AppArmor 配置文件：

```
container.apparmor.security.beta.kubernetes.io/<container_name>:
```

您可以使用 `kubectl` 或 Ansible 的 `kubernetes.core.k8s` 模块来部署受 AppArmor 保护的应用程序。没有原生的 Kubernetes 方法可以将 AppArmor 配置文件加载到节点上。不过，您可以使用 Ansible 作为初始化脚本来启用它。

### 安全 Pod 系统调用 (seccomp)

系统调用（syscall）是您的应用程序向执行它的操作系统发出的直接请求。典型用例包括访问硬件资源、启动线程、与其他进程通信以及与内核内部服务交互。

您可以使用名为 `seccomp` 的 Linux 安全计算模式来启用单向转换的“安全”状态，在该状态下，只能对已打开的文件描述符系统调用使用 `exit`、`sigreturn`、`read` 和 `write`。当然，您可以通过为容器创建 `seccomp` 配置文件来限制容器的系统调用。配置文件定义了一个进程权限的沙箱，限制从用户空间到内核的调用。此配置文件将定义容器可以进行的系统调用，以及在执行系统调用时可以使用的参数和自变量。

此外，您需要在启动时配置容器运行时，以确保应用 `seccomp` 配置文件。完成后，容器将被限制在 `seccomp` 配置文件定义的系统调用范围内。Seccomp 至少需要 Linux 内核 2.6 和 Kubernetes 1.19 版本。`SCMP_ACT_LOG` seccomp 配置文件会记录所有系统调用。

清单 5-14 中展示的 Kubernetes 规范 YAML 清单片段启用了定义在 localhost 节点上的 `seccomp profile audit.json` 文件。

```
{
  "defaultAction": "SCMP_ACT_LOG"
}
```

**清单 5-15** `audit.json` seccomp 配置文件

```
[...]
securityContext:
  seccompProfile:
    type: localhost
    localhostProfile: profiles/audit.json
[...]
```

**清单 5-14** `seccomp.yaml` 清单文件

### Ansible 动态清单

Ansible 动态清单使您能够自动生成 Ansible 清单。信息从外部源（如云提供商、CMDB 和清单管理系统）读取。这允许用户动态部署基础设施和应用程序，并快速实现自动化。清单存储在一个 YAML 文件中，Ansible 随后使用该文件来确定哪些主机是任务的目标。Ansible 动态清单可用于多种不同的用例，例如动态扩展、资源调配和应用程序部署。

**提示**

Ansible 也可以同时使用多个清单源。您可以在同一次 Ansible 运行中混合搭配动态和静态管理的清单源。

此外，Ansible 动态清单可用于管理多个环境，并确保为每个环境分配正确的资源。请参见清单 5-16。

```
[inventory]
enable_plugins = kubernetes.core.k8s
```

**清单 5-16** `ansible.cfg` 文件

Ansible 插件 `kubernetes.core.k8s` 会在当前工作目录中搜索所有带有 `.k8s.yml` 或 `.k8s.yaml` 后缀的文件，如清单 5-17 所示。

```
plugin: kubernetes.core.k8s
connections:
  - namespaces:
    - ansible-examples
```

**清单 5-17** `inventory.k8s.yml` 文件

您可以使用 `inventory.k8s.yml` 文件和 `ansible-inventory` 命令列出命名空间 `ansible-examples` 中的所有容器：

```
$ ansible-inventory -i inventory.k8s.yml --list
```

如果在 Ansible 中给 `-i` 参数指定的是一个目录（或者按照 `ansible.cfg` 文件中的配置），则以此为准。

`ansible-inventory` 命令的输出会显示一个 JSON 文件，其中包含指定命名空间（在 OpenShift 中运行时则为项目）中的所有 Pod。

- 命名空间：`ansible-examples`

- 列表视图

```
"nginx-689b466988-4z9qq_nginx": {
  [...]
  "ansible_kubectl_namespace": "ansible-examples",
  "ansible_kubectl_pod": "nginx-689b466988-4z9qq",
  "container_image": "nginx",
  "container_name": "nginx",
  "container_ready": false,
  "container_state": "Waiting",
  "labels": {
    "app": "nginx",
    "pod-template-hash": "689b466988"
  },
  "object_type": "pod",
  "pod_host_ip": "192.168.50.15",
  "pod_ip": "10.131.0.3",
  "pod_name": null,
  "pod_node_name": "compute-2",
  "pod_phase": "Running",
  "pod_resource_version": "15542143",
  "pod_uid": "2994bacc-28b0-47fa-b44e-4b28f9ea7d5b"
  [...]
```

图形视图有助于以图形方式显示所选命名空间（在 OpenShift 中则为项目）中的 Pod：

```
$ ansible-inventory -i inventory.k8s.yml --graph
```

执行带有 `graph` 参数的 `ansible-inventory` 命令的输出会以树状样式显示指定命名空间（在 OpenShift 中运行时则为项目）中的所有 Pod。

- 命名空间：`ansible-examples`

- 图形视图

```
@all:
  |--@console-openshift-ansiblepilot-com_6443:
    |--@namespace_ansible-examples:
      |--@namespace_ansible-examples_pods:
        |--nginx-689b466988-4z9qq_nginx
        |--nginx-689b466988-55jnd_nginx
        |--nginx_nginx
      |--@namespace_ansible-examples_services:
        |--nginx-service
[...]
```

您可以执行一个 Ansible Playbook，例如针对清单进行补救，该清单由 Ansible 动态清单动态生成。

最简单的 Ansible Playbook 是 `ping.yml`（见清单 5-18），它测试 Ansible 控制节点与目标节点之间的连接。

```
- name: test
  hosts: all
  gather_facts: false
  tasks:
    - name: test connection
      ansible.builtin.ping:
```

**清单 5-18** `ping.yml` 文件

您可以使用 `ansible-playbook` 命令并结合用于 `ansible-examples` 命名空间的 Ansible 动态清单配置文件来执行代码：

```
$ ansible-playbook -i inventory.k8s.yml ping.yml
```

使用 `ansible-playbook` 命令的成功执行输出包含以下内容：

- Play 回顾状态：`ok=1 changed=0`
- 任务状态：

```
TASK [test connection]
ok: [nginx-689b466988-4z9qq_nginx]
ok: [nginx-689b466988-55jnd_nginx]
```

当你尝试连接到远程 Pod 时，可能会遇到“`Failed to create temporary directory`”错误信息。这是一个权限错误：“在某些情况下，你可能已经通过了身份验证，但对目标目录没有权限。”该信息旨在指出一个可能的解决方案：`Consider changing the remote tmp path in ansible.cfg to a path rooted in "/tmp"`。根本原因可能在于身份验证阶段，也可能是连接用户没有创建临时文件的权限。参见图 5-11。

![Ansible 连接架构](images/541143_1_En_5_Chapter/541143_1_En_5_Fig11_HTML.png)

该框图展示了 Ansible 控制端通过身份验证与 Ansible 目标主机建立连接，创建临时目录，复制任务生成的文件，并执行任务生成的文件。

**图 5-11** – Ansible 连接架构

Ansible 连接任何目标主机的默认行为是执行身份验证阶段，然后复制你的 Ansible Playbook 中每个任务生成的文件。Ansible 连接远程服务器并使用相同的用户名执行代码。你可以在清单文件中使用 `ansible_user` 变量指定连接用户名。你也可以通过在 playbook 或 `ansible.cfg` 文件中全局指定 `remote_user` 来更改运行用户。成功连接后，Ansible 会尝试在连接用户的家目录中创建一个临时目录，如果任务文件尚不存在，则将其复制到该目录中。如果 Ansible 无法创建临时目录，或者该用户没有家目录，亦或其家目录权限不允许写入访问，你可以通过 `ansible.cfg` 文件自定义临时目录的路径。例如，你可以在 `/tmp` 目录中使用以下路径：

```
remote_tmp     = /tmp/.ansible-${USER}/tmp
```

Ansible 流水线技术可以直接在目标上执行 Ansible 模块，无需事先传输文件，从而减少了网络操作。另一个令人满意的附带效果是启用后性能的提升。默认情况下，Ansible 流水线技术是禁用的。你可以使用 `ANSIBLE_PIPELINING=True` 环境变量或者在 `ansible.cfg` 文件的 `[connection]` 和 `[defaults]` 部分设置 `pipelining=true` 键来启用它。

## 关键要点

你可以通过应用敏捷方法来开发未来的应用程序。同样，你可以在 Kubernetes 集群中部署现代的云原生应用程序，以便为客户提供更快速的工作流程和更可靠的应用程序或服务。你还可以混合搭配无状态和有状态应用程序，并根据需要将安全策略应用于 Pod。有些应用程序需要简单的微服务架构，而另一些则需要更复杂的设计。使用 Kubernetes，你可以专注于高可用性、扩展工作流程，并通过 Ansible 提高交付速度。

脚注 1