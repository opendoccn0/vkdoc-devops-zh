# 1. 持续交付的要素

## 什么是持续交付？

持续交付（CD）是一种更频繁地交付高质量软件的实践。CD 实践大致可包含以下要素：

-   良好的分支策略。

-   有效的持续集成（CI）流程。

-   分布式构建。

-   自动化测试。

-   分布式或并行测试。

-   自动化且快速的环境配置。

-   自动化的代码晋升。

## 分支策略

为所有开发使用单一的主分支（`master` branch）似乎是 CI 的最佳选择。然而，采用基于多分支的工作流比在单个分支上完成所有工作更富成效。以下是使用多分支的几种不同方式。

### 为每个功能/缺陷修复使用独立分支

功能分支允许你根据功能隔离开发，让你可以自由操作源代码而无需承担破坏主分支的风险。每个功能和每个缺陷修复都可以拥有自己的分支。图 1-1 描绘了功能分支的使用方式。

![A429849_1_En_1_Fig1_HTML.jpg](img/A429849_1_En_1_Fig1_HTML.jpg)

图 1-1. 使用功能分支

在以下工作流中，开发人员工作在功能分支上并将其更改推送到功能分支。配置了 CI 工具（例如 `Jenkins`），用于对功能分支上的每次推送进行构建和单元测试。只有通过构建和单元测试的更改才被允许合并到主分支。在第 5 章中，你将看到如何使用 `Jenkins` 的“多分支流水线”任务在每个功能分支上运行持续集成。

### 使用 Gitflow 工作流

Gitflow 是另一种使用多分支管理代码的方法。在以下方法中，主分支保持干净，只包含可发布：即准备就绪的代码。所有的开发都在功能分支上进行，同时将开发/开发分支（`Develop`/`Development` branch）作为集成所有功能的公共场所。图 1-2 是 Gitflow 的一个简化版本。

![A429849_1_En_1_Fig2_HTML.jpg](img/A429849_1_En_1_Fig2_HTML.jpg)

图 1-2. 使用 Gitflow 工作流（简化版本）

图 1-3 展示了 Gitflow 的完整版本。我们有一个仅包含生产就绪代码的主分支。所有开发都在功能分支上进行。开发/开发分支（也称为集成分支）是代码被集成并进行质量测试的地方。除此之外，我们还有发布分支，当有稳定版本时，它会从开发分支中拉出。所有与发布相关的缺陷修复都在发布分支上进行。还有一个热修复分支，当需要热修复时，它会从主分支中拉出。

![A429849_1_En_1_Fig3_HTML.jpg](img/A429849_1_En_1_Fig3_HTML.jpg)

图 1-3. 使用 Gitflow 工作流

## 持续集成

持续交付的基本组成部分之一是持续集成。建立稳健且有效的持续集成模型非常重要。以下是定义稳健 CI 的一些参数。

-   可编码的 CI 流水线。

-   可复现的构建环境。

-   高可用的 CI 主节点。

### 可编码的 CI 流水线

CI 流水线是一系列顺序或并行的任务（有时是两者的结合）。这些任务旨在执行一组任务，传统上通过 GUI 界面进行配置。然而，随着任务数量的增长，任何人维护它们都变得越来越困难。特别是在一个任务是另一个任务的修改副本的情况下，保持一致性变得至关重要。

不过，像 `Jenkins` 和 `Gitlab`（仅举几例）这样的工具已经提出了“流水线即代码”的概念。其理念是将你的 CI 流水线作为代码编写并保存在文件中。代码可以采用 Groovy 脚本（`Groovy` DSL）或声明式流水线语法的形式。在 `Jenkins` 中，存储流水线脚本的文件被称为`Jenkinsfile`。

一个`Jenkinsfile`或流水线脚本为你提供了以下能力：

-   `Jenkinsfile`可以与你的源代码一起进行版本控制。

-   `Jenkinsfile`易于共享。

-   开发者可以自行定义`Jenkinsfile`应执行的操作。

-   你可以为不同的分支设置不同的`Jenkinsfile`。

以下是`Jenkinsfile`的一个示例：

```
node('master'){
stage('build'){
sh 'mvn clean install';
}
stage('static code analysis'){
sh 'mvn verify sonar:sonar';
}
}
```

#### 如何使用`Jenkinsfile`？

图 1-4 展示了`Jenkinsfile`的使用。从图中可以看出，`Jenkinsfile`与源代码一起存储在版本控制系统中。每当版本控制系统中有代码提交时，会发生以下步骤：

![A429849_1_En_1_Fig4_HTML.jpg](img/A429849_1_En_1_Fig4_HTML.jpg)

图 1-4. 使用`Jenkinsfile`

1.  一个源代码控制 webhook（提交）被发送到 `Jenkins`。

2.  在收到 webhook 条件后，`Jenkins` 流水线任务被触发。

3.  `Jenkins` 流水线任务从版本控制系统下载最新的源代码以及`Jenkinsfile`。

4.  `Jenkins` 读取`Jenkinsfile`并相应地执行流水线步骤。

#### 如何在`Jenkinsfile`内编写流水线步骤？

使用 `Jenkins` `Groovy` DSL（领域特定语言）或使用 `Jenkins` 声明式流水线语法，所有的持续集成和持续交付流水线步骤都可以编写在`Jenkinsfile`中。

要开始编写流水线，请访问以下页面：[`jenkins.io/doc/pipeline/steps/`](https://jenkins.io/doc/pipeline/steps/)。在这里，你将找到大多数流水线步骤的代码。不过，你也可以使用 `Jenkins` 内部提供的流水线语法工具。

流水线语法链接位于 `Jenkins` 流水线任务内部。尝试创建一个新的 `Jenkins` 流水线并向下滚动到流水线部分。在流水线部分下，你将找到一个名为“流水线语法”的链接，如图 1-5 所示。

![A429849_1_En_1_Fig5_HTML.jpg](img/A429849_1_En_1_Fig5_HTML.jpg)

图 1-5. 流水线语法链接

访问该链接将带你到一个新页面，你可以在其中通过 GUI 配置生成代码。图 1-6 展示了一个示例，其中我们将一个带有一些构建命令的“shell”类型构建步骤，转换为流水线脚本。

![A429849_1_En_1_Fig6_HTML.jpg](img/A429849_1_En_1_Fig6_HTML.jpg)

图 1-6. 使用流水线语法工具生成流水线代码

在图 1-6 中，在“步骤”部分下，你可以看到一个名为“样本步骤”的字段。在以下示例中，我从可用选项中选择了名为`sh: Shell Script`的步骤。你一旦选择了一个步骤，与其相关的所有参数都会显示出来。然后你填写参数，就像我添加的那样：在“Shell 脚本”字段下添加了 Maven 命令。

单击“生成流水线脚本”按钮会将你的 GUI 配置（带有 Maven 命令的 `Jenkins` 构建步骤）转换为脚本（图 1-6）。

关于为 CI/CD 编写`Jenkinsfile`的更多内容将在第 5 章和第 8 章中详细讨论。

## 可重现的构建环境

传统上，`Jenkins`构建代理要么是单独的硬件机器，要么是使用`VMware vsphere`或其他类似工具维护的虚拟机。无论哪种情况，搭建构建机器都需要耗费时间和精力。从基础设施的角度来看，任务包括采购硬件、网络、许可证等。而从配置管理的角度来看，任务包括安装和配置操作系统及其他软件。

不过，通过迁移到基于云的解决方案（例如：`AWS`、`DigitalOcean`等），可以减少大部分与基础设施相关的任务。并且，通过使用`Chef`、`Puppet`等工具，可以减少大部分与配置管理相关的工作。

然而，所有这些措施都无法阻止问题的发生。正如著名的墨菲定律所说：“凡是可能出错的事，就一定会出错。”因此，关键在于：“如果出了问题，我们该怎么办？”

### 构建代理故障时该怎么办？

如果构建代理是裸金属机器，那么可能需要花些时间才能找出问题所在。通常，在组织中，硬件机器由 IT 部门维护，这些部门有服务等级协议来提供解决方案。例如：一级机器：3～4 小时；二级机器：1～2 天等。

如果构建代理是虚拟机，那么所需时间与上述情况大致相同。唯一的优点是，如果需要，无需获取新的硬件。云上的机器发生故障的概率较小，尽管如此，它们仍然有可能发生。而一旦发生，情况就会变得与裸金属机器一样。即使是像`Chef`和`Puppet`这样的配置管理工具，配置一台新机器也需要一些时间。

这时，容器技术就派上了用场。像`Docker`这样的工具使我们能够将机器描述为一段可以保存在文件（`Dockerfile`）中的代码。`Dockerfile`是一组指令，定义了机器应该是什么样子、应该安装哪些应用程序、应该如何配置它们等。使用`Dockerfile`，我们可以快速启动一个轻量级的机器，并预装所有必要的软件。

如果说`Jenkinsfile`将流水线定义为代码，那么`Dockerfile`则将基础设施定义为代码。它具有与`Jenkinsfile`相同的优点：

- `Dockerfile`可以与源代码一起进行版本控制。
- `Dockerfile`易于共享。
- 开发者可以自行定义`Dockerfile`应执行的操作。
- 你可以为不同类型的构建设置不同的`Dockerfile`。

### Dockerfile 是如何工作的？

以下是一个`Dockerfile`的示例：

```
###########################################################
### Dockerfile for Maven build container images
### Based on Ubuntu
###########################################################
### Set the base image to Ubuntu
FROM ubuntu
### Author / Maintainer
Nikhil Pathania
###########################################################
### Update the repository sources list
RUN apt-get update
### Install Maven
RUN apt-get install maven
### Install Java
RUN apt-get install default-jre
```

要使用`Dockerfile`创建 Docker 镜像，我们需要使用 Docker 构建命令来构建它：

```
docker build -t <image-name>
```

示例：

```
docker build -t maven-build-image .
Sending build context to Docker daemon 45.04 kB
...snip...
Removing intermediate container cb53c9d09fff
Successfully built c2c31529076d
```

要检查新创建的 Docker 镜像，请使用以下 Docker 命令：

```
docker images
```

输出结果应类似于这样：

```
REPOSITORY              TAG     IMAGE   ID      CREATED         SIZE
maven-build-image       latest  c2c3152907b5    10 minutes ago  376 MB
hello-world             latest  91c95931e552    5 weeks ago     910 B
```

要使用上述 Docker 镜像运行一个容器，请发出以下命令：

```
docker run -it maven-build-image /bin/bash
```

要查看所有正在运行的容器，请在 Docker 主机上打开一个新终端，并使用以下命令：

```
docker ps
```

### 如何将 Dockerfile 与 Jenkins 一起使用？

其理念是为每个环境都准备一个`Dockerfile`。例如：

- 用于构建和单元测试的`Dockerfile`。
- 用于构建和集成测试的`Dockerfile`。
- 用于验收测试的`Dockerfile`。
- 用于性能测试的`Dockerfile`。
- 用于端到端测试的`Dockerfile`。

所有这些文件都可以与源代码一起保存在版本控制系统中。每当版本控制系统中有代码提交时，会执行以下步骤：

1. 一个版本控制 webhook（提交）被发送到 Jenkins。
2. Jenkins 流水线作业在收到 webhook 后被触发。
3. Jenkins 流水线作业从版本控制系统下载最新的源代码，以及`Jenkinsfile`和一组`Dockerfile`。
4. Jenkins 读取`Jenkinsfile`并相应地执行流水线步骤。
5. `Jenkinsfile`中的第一步是使用这些`Dockerfile`构建所有必需的 Docker 镜像。
6. 构建好所需的 Docker 镜像后，Jenkins 现在可以在使用这些镜像生成的各个 Docker 容器上执行各种流水线步骤。

图 1-7 说明了如何将`Dockerfile`与 Jenkins 一起使用。

![A429849_1_En_1_Fig7_HTML.jpg](img/A429849_1_En_1_Fig7_HTML.jpg)

**图 1-7.** 将`Dockerfile`与 Jenkins 一起使用

### Kubernetes

在上一节中，我们看到了 Jenkins 与 Docker 如何让构建代理的生成变得轻而易举。诚然，Jenkins 与 Docker 配合得非常好。然而，结合 Kubernetes 则可以更进一步，即让构建农场（Docker 主机）变得可伸缩。简单来说，Kubernetes 可以被看作是一个可伸缩的 Docker 主机集群。它是一个用于跨 Docker 主机集群管理容器的工具。

### 如何将 Kubernetes 与 Jenkins 一起使用？

图 1-8 说明了如何将 Kubernetes 与 Jenkins 一起使用。其工作原理与图 1-7 中讨论的非常相似。唯一的区别是，我们拥有多个 Docker 主机。跨多个 Docker 主机运行和维护容器的职责由 Kubernetes 管理器承担。Jenkins 通过一个插件与 Kubernetes 连接。

![A429849_1_En_1_Fig8_HTML.jpg](img/A429849_1_En_1_Fig8_HTML.jpg)

**图 1-8.** 将 Jenkins 与 Kubernetes 一起使用

在第 6 章中，我们将详细了解如何使用 Kubernetes 和 Jenkins 进行分布式构建。

### 高可用的 CI 主节点

像 Docker 这样的工具有助于使构建环境（Jenkins 构建代理）高度可用和可替换。但是，CI 主节点呢？如果 Jenkins 主节点无法启动怎么办？应该有一些机制使其能够在其他地方以相同的地址可用，并且用户不会察觉到任何变化。

目前 Jenkins 并未提供任何高可用性功能。不过，利用 CoreOS、Pacemaker 和 Kubernetes 等技术，我们可以使 Jenkins 服务达到高可用。

让我们来看看这些技术。

#### CoreOS

CoreOS 是一个基于 Linux 的操作系统。它是一个最小的操作系统，支持 Docker 和 Kubernetes 等流行的容器系统。该操作系统专为在集群中工作而设计。图 1-9 展示了 CoreOS 的组成部分。

![A429849_1_En_1_Fig9_HTML.jpg](img/A429849_1_En_1_Fig9_HTML.jpg)

**图 1-9.** CoreOS 的组成部分

##### Docker

Docker 是一个容器平台。容器包含了在隔离工作区中运行应用程序所需的一切。与虚拟机不同，容器不包含完整的操作系统；相反，它只包含使软件正常工作所需的库和设置。这使得容器高效、轻量且自包含。

###### Etcd

`Etcd` 是一个分布式键值存储。简单来说，`Etcd` 是一种工具，能让构成集群的一组机器相互通信。`Etcd` 是任何分布式系统的支柱。`Kubernetes`、`CoreOS` 和 `Fleet` 都依赖 `Etcd`（图 1-10）。

![A429849_1_En_1_Fig10_HTML.jpg](img/A429849_1_En_1_Fig10_HTML.jpg)

图 1-10. 使用 `Etcd` 的 CoreOS 集群

###### Fleet

`Fleet` 是一种用于管理集群的工具。它可以被视为 `systemd` 在集群级别的扩展。`Fleet` 用于在集群中的多个节点上调度 `systemd` 单元。

图 1-11 展示了一个使用 CoreOS 集群搭建的高可用 Jenkins Master 设置。单元文件用于定义需要被监控并实现高可用的服务。

![A429849_1_En_1_Fig11_HTML.jpg](img/A429849_1_En_1_Fig11_HTML.jpg)

图 1-11. 用于 Jenkins 高可用的 CoreOS 集群

当发生故障时，服务会被迁移到集群中剩余的在线节点上。图 1-12 展示了一个故障转移场景。

![A429849_1_En_1_Fig12_HTML.jpg](img/A429849_1_En_1_Fig12_HTML.jpg)

图 1-12. 具有故障转移场景的 Jenkins 高可用 CoreOS 集群

###### 单元文件

单元文件定义了服务应如何以及何时启动，服务离线时必须执行的操作，服务启动前应启动什么，以及服务停止后应发生什么。

下面是一个在 Docker 容器内启动 Jenkins Master 的示例单元文件。

```
[Unit]
Description=Jenkins Master Server
After=docker.service
Requires=docker.service
[Service]
TimeoutStartSec=0
ExecStartPre=-/usr/bin/docker kill jenkins%i
ExecStartPre=-/usr/bin/docker rm jenkins%i
ExecStart=/usr/bin/docker run --privileged --name jenkins%i -p 8080:8080 jenkinsci/jenkins:lts
ExecStop=/usr/bin/docker stop jenkins%i
[X-Fleet]
Conflicts=jenkins@*.service
```

`[Unit]` 部分定义了单元文件。`[Service]` 部分用于定义 `ExecStartPre`、`ExecStart` 和 `ExecPost` 步骤。`[X-Fleet]` 部分定义了一些关于服务应如何运行的特殊属性。通过使用一些 `X-Fleet` 选项，你可以让服务的实例在每个 CoreOS 机器上运行。

假设有一个包含三个节点（`172.17.8.101`、`172.17.8.102`、`172.17.8.103`）的 CoreOS 集群，上述代码可以保存在一个名为 `jenkins.service` 的文件中。要在其中任何一个节点上启动服务，请执行以下 `fleetctl` 命令：

```
fleetctl start jenkins@1.service
```

你将看到如下输出：

```
Unit jenkins@1.service inactive
Unit jenkins@1.service launched on b40a8da6.../172.17.8.101
```

要检查刚刚启动的单元的状态，执行以下操作：

```
fleetctl list-units
```

你应该会看到类似下面的内容：

```
UNIT                MACHINE                         ACTIVE            SUB
jenkins@1.service   b40a8da6.../172.17.8.101        activating        start-pre
```

单元的状态仍处于激活中。由于 fleet 正在从 Docker Hub 下载 Jenkins Docker 镜像，因此需要一些时间（取决于你的网络速度）。

再次运行 `fleetctl list-units` 命令，现在你可以看到 Jenkins 服务器已启动并处于活动状态。

```
UNIT                    MACHINE                      ACTIVE         SUB
jenkins@1.service       b40a8da6.../172.17.8.101     active         running
```

Jenkins 服务现在以高可用模式运行。尝试关闭运行 Jenkins 服务的机器。CoreOS 集群会立即在其余任一 CoreOS 机器上启动 Jenkins。

使用 CoreOS、Docker 和 GlusterFS（存储）搭建高可用 Jenkins Master 是第 3 章讨论的主题。

### Pacemaker

`Pacemaker` 是一个开源集群资源管理器。它与 `Corosync` 共同配合，可以提供开源的高可用 (HA) 集群。`Pacemaker` 可以利用 `Corosync` 提供的消息传递功能来检测系统和服务的故障。以下是 `Pacemaker` 提供的一些关键特性。

*   检测节点和服务级别的故障并进行恢复。

*   任何可以编写脚本的内容都可以被集群化。

*   使用 `STONITH` 保证数据完整性。

*   支持大型和小型集群。

*   支持任何形式的冗余配置。

图 1-13 展示了 Jenkins 的主/备高可用设置。`Pacemaker` 和 `Corosync` 在集群的所有节点上运行。Jenkins、虚拟 IP 和存储（`DRBD`）作为服务在活动节点上运行。这些服务由 `Corosync` 持续监控。

![A429849_1_En_1_Fig13_HTML.jpg](img/A429849_1_En_1_Fig13_HTML.jpg)

图 1-13. 用于 Jenkins 高可用的 Pacemaker 集群

如果发生故障，假设活动节点离线，活动节点上运行的所有服务将被转移到备用节点。由于存储已同步，除了故障转移期间正在运行的 Jenkins 任务外，几乎不会有任何数据丢失（图 1-14）。

![A429849_1_En_1_Fig14_HTML.jpg](img/A429849_1_En_1_Fig14_HTML.jpg)

图 1-14. 具有故障转移场景的 Jenkins 高可用 Pacemaker 集群

一旦你将离线节点重新上线，存储将再次同步。使用 `Pacemaker`、`Corosync` 和 `DRBD`（存储）搭建高可用 Jenkins Master 是第 2 章讨论的主题。

## 扩展 Jenkins Master

扩展 Jenkins 涉及两个不同的方面：扩展 Jenkins Master 和扩展 Jenkins Slave。我们在上一节中已经了解了如何使用 Docker 和 Kubernetes 扩展 Jenkins Slave。现在让我们看看扩展 Jenkins Master 的可能性。

### 为什么需要扩展 Jenkins Master？

随着越来越多的项目转向持续集成和持续交付模式，对 Jenkins 服务器的需求也在增加。在某个时候，单个 Jenkins Master 可能不足以服务日益增长的项目数量。

同样的问题也可以换一种方式提出：“我们何时以及如何知道需要扩展 Jenkins Master？”假设我们在 Jenkins Slave 上执行所有构建，而 Jenkins Master 上不进行任何构建，那么剩下以下可能会消耗 Jenkins 服务器硬件资源的事项。

#### 读取大型日志时出现内存不足问题

Jenkins 中的某些流水线阶段可能会产生大量日志。有时访问这些日志可能会导致速度变慢。如果大量用户同时开始访问日志，这种缓慢很快就会导致内存不足问题 (`OOM`)。

#### 访问 Jenkins 的用户数量增长

访问 Jenkins 的用户数量会影响 CPU 使用率。随着项目的增长，访问 Jenkins 的用户数量也会增加。访问 Jenkins 服务器的目的有很多：可能是查看日志、仪表板、流水线进度等。

#### 日志和流水线元数据的增长

随着 Jenkins 上项目数量的增长，Jenkins 流水线的数量也会增加。每个 Jenkins 流水线在 Jenkins Master 上都有一个工作区，你可以在其中找到流水线元数据、日志等。

#### 对 Jenkins Master 进行基准测试

可以使用像 `Elasticsearch` 这样的外部工具或 Jenkins 插件（监控）本身来监控 Jenkins 的性能。如果报告结果不理想，那么你可能需要进行扩展。

以上所有原因都使得扩展 Jenkins 成为必然。以下是 Jenkins 可以扩展的两个方向。

*   垂直扩展。

*   水平扩展。

### 垂直扩展

垂直扩展是最简单的方法。它只需要升级硬件。使用这种方法的优势如下。

### 只需维护一个 Jenkins 主节点

Jenkins 的部分维护工作包括以下内容：

-   安装和更新插件。

-   归档或删除旧的构建数据。

-   管理用户和权限。

-   升级 Jenkins。

-   配置 Jenkins。

这个列表并不详尽。然而，只有一个 Jenkins 主节点意味着你只需要操心一台机器。除此之外，通过细致的配置，上述大部分任务都可以实现自动化。尽管如此，只使用一个 Jenkins 主节点也存在一个缺点。

### 风险更高

在维护方面，拥有一个 Jenkins 主节点是很惬意的。但是，任何类型的故障都可能导致日常业务停滞。即使有适当的备份，想要重新启动一个功能强大的 Jenkins 主节点也是一项艰巨的任务。

解决此问题的一种方法是实现 Jenkins 的高可用性。然而，仍然存在一个问题。显然，一个负载沉重的 Jenkins 主节点在任何给定的时间点都会有大量的流水线在运行。一旦发生故障，即使存在高可用性解决方案，所有正在运行的作业都将彻底丢失。

更糟糕的是，想象一下 Jenkins 高可用性本身也无法在备用机器上启动 Jenkins 主节点的情况：请记住墨菲定律。因此，将一切放在单个 Jenkins 主节点内部存在更大的风险。

## 水平扩展

水平扩展需要使用多个 Jenkins 主节点。每个 Jenkins 主节点服务一组项目。以下是拥有多个 Jenkins 主节点的一些优点。

### 通过隔离实现更好的管理

你可以根据项目的要求和特性进行隔离。例如：所有基于 Windows 的项目（比如 .NET 或 C++）将拥有一组类似的插件、构建工具配置等。因此，将所有基于微软的项目放在特定的 Jenkins 主节点上可能有助于更好地管理这些项目。

### 更高的可靠性

在多个 Jenkins 主节点的设置中，如果任何一个 Jenkins 主节点发生故障，其他主节点仍能继续运行。并且，如果我们让每个 Jenkins 主节点都实现高可用性，那么整个业务停摆的可能性就变得微乎其微，因为所有 Jenkins 主节点的高可用性设置同时发生故障的概率非常低。

### 维护负担

随着多个 Jenkins 主节点的设置，维护任务也会成倍增加。但是，大多数维护任务可以自动化，以减少维护负担。

## 并行测试

分布式、可伸缩 Jenkins 从节点的优势不仅限于软件构建，还可以延伸到测试领域。更快、更并行的测试是持续交付不可或缺的一部分。

### 什么是并行测试？

并行测试可以定义为在分布式测试基础设施上运行多个测试用例的过程。这个分布式测试基础设施可以是一组虚拟机或 Docker 容器。

并行测试的一些主要优势如下。

### 更广泛的兼容性

假设你有一个 Web 应用程序，想要在多个浏览器（如 Firefox、Chrome、Opera 等）上进行测试。你可以通过以下方式并行进行此操作。

在 `Jenkinsfile` 中，你为在特定节点（Docker 容器）上运行的每个测试用例定义并行阶段。在以下流水线代码中，你可以看到定义了三个阶段（`'acceptance test chrome'`、`'acceptance test opera'` 和 `'acceptance test firefox'`）并行运行。每个阶段都有自己的节点（`'docker-chrome'`、`'docker-opera'`、`'docker-firefox'`）。

```
/* CI starts */
node('docker-ci-agent'){
stage('build'){
// some build step
}
stage('integration testing'){
// some integration steps
}
}
/* CI ends */
/* Testing starts */
parallel stage('acceptance test chrome'){
node('docker-chrome'){
// steps to perform acceptance test on chrome
}
},
stage('acceptance test Opera'){
node('docker-opera'){
//steps to perform acceptance test on opera
}
}
stage('acceptance test firefox'){
node('docker-firefox'){
//steps to perform acceptance test on firefox
}
}
/* Testing ends */
```

除了 `Jenkinsfile`，你还需要为每种测试类型创建 `Dockerfile`。然后，Jenkins 流水线会使用这些 `Dockerfile` 来创建用于执行测试的 Docker 容器（Jenkins 节点）。图 1-15 展示了使用 Jenkins 和 Docker 在多个浏览器上并行测试应用程序的过程。

![A429849_1_En_1_Fig15_HTML.jpg](img/A429849_1_En_1_Fig15_HTML.jpg)

**图 1-15.** 使用 Jenkins 和 Docker 进行并行测试

### 缩短测试时间

通过使用智能脚本或插件，你可以将测试用例分成批次，并在多台测试机器上并行执行它们。这些测试机器可以是虚拟机或 Docker 容器。并行执行测试可以显著缩短测试时间。

例如，你在一台测试机器上运行 1000 个并发测试，耗时 24 小时。你可以将测试用例分成 4 组，每组 250 个，并在单独的测试机器上执行每组。理论上，这会将测试时间从 24 小时缩短到 6 小时。图 1-16 展示了如何在类似的测试机器上划分测试用例并并行运行。

![A429849_1_En_1_Fig16_HTML.jpg](img/A429849_1_En_1_Fig16_HTML.jpg)

**图 1-16.** 使用 Jenkins 和 Docker 进行并行测试

## 本章小结

在本章中，我们讨论了实现持续交付至关重要的四个关键要素：可替代的构建/测试环境、流水线即代码、可伸缩的构建/测试环境以及并行测试。我们还了解了实现这些目标所涉及的工具。

除此之外，我们还讨论了使用分支策略的重要性、使 Jenkins 高可用的流程以及水平扩展 Jenkins 的重要性。总而言之，本章为后续章节奠定了理论基础。

在下一章中，我们将学习如何使用 Pacemaker、Corosync 和 DRBD 创建一个高可用的 Jenkins 主节点。