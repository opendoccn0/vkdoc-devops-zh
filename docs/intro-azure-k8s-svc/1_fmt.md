# 一、Docker 容器内部

欢迎来到【Azure Kubernetes 服务简介:容器编排实用指南。在进入 Azure Kubernetes 服务之前，了解通向 Kubernetes 和最终 Azure Kubernetes 服务的构件和道路是很重要的。

这一章并没有深入探讨 Docker 和用 Docker 构建应用。Docker 是一个很大的主题，可以写满一整本书。本章的目的是给那些不熟悉 Docker 的人足够的入门知识，也给那些熟悉 Docker 的人一个复习的机会，这是 Kubernetes 必备的知识。

在第一章中，我们将深入 Docker 容器。到本章结束时，你会对 Docker 有更深的了解；映像；容器及其价值；底层 Docker 组件；如何安装 Docker，运行 Docker 命令，构建 Docker 镜像；和 Docker Compose，最后介绍编排平台。

## 容器的价值

容器化并不新鲜。事实上，自 20 世纪 80 年代以来，容器技术已经出现在 Linux 世界中。然而，部分由于 2013 年 Docker 容器格式的推出，容器才随着巨大的增长而变得广泛流行。

容器是隔离的用户空间实例中应用层的抽象。容器共享运行它们的主机上的操作系统(OS)内核存储和网络。容器可以被认为是作为一个进程运行的应用所需要的核心组件。容器允许打包应用及其在实例中运行的依赖项。容器允许软件工程师开发他们的应用，并以一致的方式跨环境(如开发、试运行和生产)进行复制。容器可以通过持续集成和持续部署流水线，以保持操作系统、依赖性和应用不变的方式移动，从而提供最终的灵活性和敏捷性。

从技术角度来看，容器的价值可以归结为以下几点:在相同硬件上的应用密度比任何其他技术都大，对开发人员的优化提高了开发人员的工作效率和流水线，操作简单，以及与云和基础设施无关，实现了真正的平台独立性和最终的可移植性。

容器对企业的价值在于降低总拥有成本、加快上市速度、提高客户满意度、可预测性和可靠性、增加灵活性以及提高运营速度。

## 什么是 Docker

有许多可用的容器格式；然而，Docker 已经成为 Windows 和 Linux 容器事实上的标准。Docker 是一种开源的容器格式。Docker 可以用来构建、运行和存储容器映像和容器。根据 Docker，350 多万个应用已被容器化。根据 RightScale 2018 年云状况报告，2018 年 Docker 的采用率从 35%上升到 49%。让我们深入了解 Docker 组件:

*   Docker 引擎是 Docker 解决方案的核心。它是一个客户端-服务器应用，具有以下组件:

    *   Docker 客户端是用户与 Docker 交互的方式。Docker 客户端自带命令行界面(CLI)，用户可以在其中执行 Docker 命令。Docker 客户端可以与 Docker 守护程序或客户端计算机运行在同一台计算机上，并远程连接到 Docker 守护程序。

    *   Docker 主机运行 Docker 守护进程。Docker 守护进程是管理 Docker 映像、容器、网络和存储卷的后台进程。守护进程监听 REST API 上的命令或通过 CLI 接收命令。它还可以与其他 Docker 守护进程通信，以管理 Docker 服务。

    *   Docker registry 是一个存储库服务，您可以在其中托管和下载容器映像。Docker 注册表可以是本地的、公共的或私有的。Docker 有一个名为 Docker Hub 的公共注册服务。大多数云提供商都提供私有 Docker 注册表。

*   Docker 对象

    *   Docker 映像是用于构建 Docker 容器的只读模板。其中包含创建 Docker 容器的说明。映像包括应用代码、运行时、系统库、系统工具和设置。

    *   Docker 容器就是运行时运行的映像。Docker 容器运行在 Docker 引擎上。

    *   Docker 服务允许容器跨多个 Docker 守护进程伸缩。这些多个守护进程与多个管理器和工作器一起作为一个群体。

Docker 有两个版本:

*   社区版(CE)

    *   对于开发人员、小型团队和任何从容器开始的人来说，CE 是一个很好的选择。

*   企业版(EE)

    *   EE 适合企业团队和生产需求。

要知道 Kubernetes 支持多容器运行时是很重要的；然而，总体 Docker 是当今技术领域最常见的映像和容器格式。花些时间深入学习 Docker 是值得的。

## 容器与虚拟机

在 IT 领域，当需要建立一台服务器来运行应用时，虚拟机(VM)几乎成了标准。虚拟机需要虚拟机管理程序才能运行。有许多虚拟机管理程序，但最受欢迎的是 VMWare 和 Hyper-V。虚拟机管理程序安装在物理机之上，然后虚拟机部署在虚拟机管理程序之上。这使得 IT 行业可以在物理服务器上打包许多虚拟机，从而提高密度并从物理硬件中获得更多投资回报。虚拟机模拟物理服务器，包括存储、网络和操作系统。它们比物理服务器更便携、更快，但仍然是完整的服务器，需要启动时间和与物理服务器相同的管理级别。

容器将密度和优化提升到了一个新的高度。容器仍然是虚拟化的一种形式，但只是虚拟化了运行应用的核心。有了容器，就不需要管理程序了，因为它们直接在内核上运行。您可以在一台物理服务器上打包更多的容器。容器更加轻量级，启动速度更快，管理也更加简化。

对于容器，一些底层组件在运行于主机上的所有容器之间共享，例如存储和网络。图 1-1 给出了容器和虚拟机之间架构差异的可视化表示。

![img/484429_1_En_1_Fig1_HTML.png](img/484429_1_En_1_Fig1_HTML.png)

图 1-1

容器与虚拟机

从图中可以看出，容器是在操作系统级别的过程中被隔离的，而虚拟机是在硬件抽象层被隔离的。容器的增长并不意味着虚拟机将很快消失。由于好处，你有理由使用容器而不是虚拟机。让我们看看使用容器的一些原因:

*   **速度** : Docker 容器与虚拟机相比速度极快。启动一个容器可能需要几毫秒到几秒钟的时间，而启动一个虚拟机至少需要几分钟。

*   **可移植性**:容器可以在多个团队、开发流水线、云和基础设施之间移动和共享，无论容器在哪里运行，应用的行为都是一样的。这减少了人为错误和潜在的环境依赖性错误。

*   微服务:容器是分离和运行应用组件以支持基于微服务的架构的好方法。

*   现在让我们来看看您可能仍然希望使用虚拟机而不是容器的一些原因。

*   有状态的:如果你有需要状态的应用，虚拟机可能是更好的选择，因为容器是为运行无状态应用而设计的。

*   **协同定位**:如果一个应用组件必须全部安装在同一台服务器上，虚拟机将是一个更好的选择，因为容器的焦点通常是将一个应用的服务分散到多个容器中。

随着容器的增加，虚拟机的占用空间将会减少。然而，虚拟机不会消失，因为仍然有它们的使用案例，并且今天许多工作负载在虚拟机上运行得很好。

## 映像和容器

在这一章的前面，容器映像和容器之间的区别已经被简要地讨论过了。让我们更深入地了解什么是映像和容器。简而言之，容器就是一个映像的运行实例。

映像是只读的。可以通过更改来修改容器，但是当容器停止时，这些更改会丢失。如果将容器的更改提交给新映像，则可以保留这些更改。映像是代码、运行时、文件系统、库和设置的表示。映像是一个名为 `Dockerfile` 的文件中的一组命令，它定义了容器内部的环境。清单 1-1 是一个简单的映像 `Dockerfile` 文件的例子，它运行在 Ubuntu Linux 操作系统上，并执行一个命令来输出 Hello World！。

```
FROM ubuntu:latest
CMD echo Hello World!

Listing 1-1Dockerfile content

```

构建 docker 文件后，`docker build` 命令用于构建实际的映像。默认情况下，构建的 docker 映像存储在本地，可以从本地作为容器运行，也可以推送到 Docker 注册表。默认情况下，Docker 映像会获得一个唯一的 ID，但是可以对其进行命名和标记。这就结束了 Docker 映像和容器的总结。在本章的后面，我们将使用 docker 构建和运行一个容器来更详细地研究 docker 文件。

## Docker 组件(网络和存储)

### 建立关系网

在您的容器之旅中，您将到达需要向外部世界公开它的地方，或者您可能需要将同一主机上或跨其他主机的几个容器连接在一起。Docker 容器有适合所有场景的网络选项。容器技术中有一个网络层，用于容器与其他容器、主机和外部世界进行通信。Docker 支持几种不同类型的网络。让我们看看每种类型的网络，以便更好地理解网络在容器中是如何工作的:

*   网桥是容器的默认网络。当 Docker 启动时，会创建一个桥接网络，除非另外指定，否则容器会连接到这个网络。对于这种网络类型，外部世界访问容器需要端口映射。这种网络类型适用于在同一 Docker 守护进程主机上运行的容器。如果容器需要与运行在其他守护程序主机上的容器通信，则需要在操作系统级别进行路由，或者应该使用覆盖网络类型。

*   主机直接使用主机的网络。将使用主机的 IP 地址访问容器。这种网络类型仅适用于 Linux 主机。Docker 桌面不支持此功能。这种网络类型也用于 swarm。

*   Overlay 也称为 ingress，它将 Docker 守护程序连接在一起，用于多主机网络通信。覆盖类型在物理网络之上运行几层网络抽象。覆盖网络是托管在多个 Docker 主机上的容器中的单个第 2 层广播域。

*   Macvlan 允许您将 MAC 地址直接分配给容器。当使用 Macvlan 时，容器看起来就像在网络上一样。当使用这种方法时，可以为容器分配一个可从外部访问的公共 IP 地址。这种类型的网络将容器连接到主机网络接口。这种类型使用第 2 层分段，不需要网络地址转换(NAT)或端口映射。

### 仓库

容器可以存储对它们所做的更改。任何容器更改都将保存到可写层。此可写层需要存储驱动程序来存储这些更改。默认情况下，容器有非持久存储。非持久性意味着当容器重启时，存储被销毁。为了在容器重启或关闭时无限期保留数据，需要持久存储。使用 Docker 容器，我们有四个持久存储选项。持久存储选项包括

*   数据卷位于容器外部的主机文件系统上。这些允许您创建持久存储和管理卷，例如列出它们、列出它们关联的容器以及重命名它们。

*   数据卷容器是指一个容器专用于托管其他容器的卷。您可以将该容器中的卷装入其他容器中。例如，您可能有一个承载应用的应用容器和一个承载应用容器的卷的卷容器。

*   目录装载是指将主机的本地目录装载到容器中。

*   存储插件与底层存储设备一起工作，并且可以连接到外部存储解决方案。这可以映射到外部存储解决方案，包括云提供商 Azure、AWS 和 GCP；存储阵列，如 EMC、HPE 3PAR 和 NetApp 和存储设备。

## 安装 Docker

当您开始使用 Docker 时，您需要在本地机器上安装 Docker Desktop。Docker 桌面通常用于本地开发目的。Docker 桌面包括 Docker 引擎、Docker 客户端、Docker 合成、Docker 机器和 Kitematic。Kitematic 是我们还没有讨论过的东西。Kitematic 是一个用于 Docker 映像和容器的 GUI。Kitematic 还自动完成 Docker 的安装和设置过程。

Docker 是跨平台的，因此它可以安装在 Linux、Mac 或 Windows 上。在这一节中，我们将介绍在 Windows 上安装 Docker 的步骤。让我们直接进入在 Windows 上安装 Docker 的步骤。

**要求**:

*   集群和节点管理

*   Windows 10，64 位:专业版、企业版或教育版(内部版本 15063 或更高版本)

*   在 BIOS 中启用虚拟化

*   支持 CPU SLAT 的功能

*   微软超级 V

*   至少 4 GB 内存

**安装步骤**:

1.  下载`坞站桌面安装程序. exe` 来自 [`https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe`](https://download.docker.com/win/stable/Docker%2520for%2520Windows%2520Installer.exe) 。

2.  双击 `Docker 桌面 Installer.exe`运行安装程序。

3.  将弹出一个向导。按照向导中的步骤操作，包括接受许可证、授权安装程序并继续安装。

4.  单击“完成”以完成 Docker 桌面安装。

5.  Docker 不会自动启动。需要启动 Docker。为此，请使用 Windows search 搜索 Docker。单击 Docker 桌面 Windows 版。

### 注意

如果 Hyper-V 没有启用，Docker 桌面安装程序将自动启用它，并在需要时重新启动计算机。

您可以设置 Docker Desktop 在登录 Windows 时自动启动，如图 1-2 所示。

![img/484429_1_En_1_Fig2_HTML.jpg](img/484429_1_En_1_Fig2_HTML.jpg)

图 1-2

登录时启动 Docker 桌面设置

安装 Docker 后，您应该在任务栏中看到 Docker 图标，以反映 Docker 已安装并正在运行。让我们在接下来的部分中更深入地利用 Docker。

## Docker 命令备忘单

与 Docker 的交互是通过命令行完成的。Docker 是用 Go 写的。Docker 将其配置文件存储在一个名为`.docker`的目录中，让我们来分解一下 docker 命令结构。所有 docker 命令都是以`docker`开头，然后有一个空格然后是命令，另一个空格，然后是管理类别或者选项。docker 管理命令语法如图 1-3 所示。

![img/484429_1_En_1_Fig3_HTML.png](img/484429_1_En_1_Fig3_HTML.png)

图 1-3

Docker 管理指挥结构

直接引用容器的 Docker 命令略有不同。命令以`docker`开始，然后有一个空格，然后是命令，另一个空格，然后是容器名。参考特定容器的 docker 命令语法可以在图 1-4 中看到。

![img/484429_1_En_1_Fig4_HTML.png](img/484429_1_En_1_Fig4_HTML.png)

图 1-4

Docker 命令结构

以下是您在开始使用 Docker 时应该知道的关键 Docker CLI 命令列表:

*   `docker info`:这将显示 Docker 的系统范围信息。

*   `docker version`:这将列出您当前的 Docker 版本。

*   `docker [COMMAND] help`:这将列出一个命令的帮助信息。

*   `docker images`:这将列出本地系统上的映像。

*   `docker run`:这将创建并运行一个基于映像的容器。

*   `docker start`:这将启动一个现有的容器。

*   `docker stop`:这将停止一个正在运行的容器。

*   `docker build`:用于从 docker 文件构建映像。

*   `docker login`:这将使你登录到 Docker 注册表。

*   `docker logout`:这将使你从 Docker 注册表中注销。

*   `docker pull`:这将从容器注册表中提取一个映像。

*   `docker ps`:这将列出正在运行的容器。

*   `docker inspect`:这将显示一个容器的所有信息，包括 IP 地址。

*   `docker rm`:这将删除一个映像。

*   `docker logs`:这将打印 docker 日志。

## 了解 Dockerfile 文件

Dockerfile 由一组用于构建映像的指令组成。Dockerfile 应命名为“Dockerfile ”,不带扩展名。从 docker 文件构建映像时，需要包含在映像中的所有文件都应该与 docker 文件位于同一个文件夹中。以下是 Dockerfile 文件的一个示例:

```
FROM python:alpine3.7
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
EXPOSE 5000
CMD python ./index.py
```

让我们分解示例 Dockerfile 中的命令，以便更好地理解 Dockerfile 结构

*   `FROM` :定义用于容器的基本映像。

*   `COPY` :将文件从源文件复制到容器中。

*   `WORKDIR` :设置执行 `CMD` 定义的命令的路径。

*   `RUN` :这定义了一组在容器首次创建时运行的命令。

*   `EXPOSE` :这将向外界公开一个端口，以支持对容器的网络访问。

*   `CMD` :运行时会在容器内执行一个特定的命令。

`docker build` 命令被用作从 docker 文件自动构建映像的一种方式。在下一节中，我们将进一步了解 docker 构建。

## 了解 Docker 版本

如前所述，`docker build` 是运行从 docker 文件创建映像的过程的命令。这应该在包含 Dockerfile 文件的同一个目录中运行。以下是 docker 构建语法的一个示例:

```
docker build --tag pythonapp:dev
```

标签和`:dev` 将使用名称和 dev 来标记映像。这使得识别映像更加容易。标签是记录容器映像的变体和/或版本信息的一种方式。可以把标签想象成给容器映像添加一个别名。在映像构建过程运行之后，您可以运行`docker images`来列出映像并验证您的名称映像是否已创建。

## 了解复合坞站

Dockerfile 是单个映像。您可以使用 Dockerfile 创建单个映像来运行单个容器。如果您需要创建一个多容器应用，其中的容器相互连接，那么您可以使用一个名为 Docker Compose 的工具。我们不会深入讨论 Docker Compose，因为这是一个高级主题，不在本章讨论范围之内。然而，我们将给出 Docker 编写的概述。

Docker 编写文件在 YAML。在 Docker 合成文件中，您引用映像；因此，您仍然需要在 Dockerfiles 中构建容器映像。使用 Docker Compose，您可以运行一个命令来一次性启动组成您的应用的所有容器。下面是 `docker-compose.yml` 文件中的一个基于多容器的 WordPress 应用的例子，它由一个 WordPress 站点和一个后端 MySQL 数据库服务器组成:

```
version: '1.0'

services:
   db:
     image: mysql:latest
     volumes:
       - db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: secret3241
       MYSQL_DATABASE: wp
       MYSQL_USER: wpadmin
       MYSQL_PASSWORD: secret3241

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: wpadmin
       WORDPRESS_DB_PASSWORD: secret3241
       WORDPRESS_DB_NAME: wp
volumes:
    db_data: {}
```

Docker Compose 基本上分以下三个步骤工作:

1.  用 Dockerfiles 定义所需的容器映像。

2.  在 `docker-compose.yml` 文件中定义组成多容器应用的服务。

3.  在包含 `docker-compose.yml` 文件的目录中运行 `docker-compose up` 命令，以启动并运行多容器应用。

## 运行容器

您已经学习了如何创建容器映像。您学习了 docker 文件，然后学习了如何使用 `docker build` 创建映像以及如何列出映像。下一步是从映像创建并运行容器。您可以运行以下语法来创建和构建容器:

```
docker run pythonapp:dev
```

第一次创建容器后，不能使用 `docker stop pythonapp:dev` 和 `docker start pythonapp:dev` 停止和启动容器。

## 编排平台

通过这一章，到目前为止，你已经学习了所有关于容器、Docker 和容器化的许多方面。在开发软件时，构建容器映像和运行容器是相当简单的。在生产、企业就绪和大规模环境中运行数百甚至数千个容器化的应用，需要一套不同的工具和技能，目前尚未讨论。当您需要在生产中运行容器时，容器编排平台就进入了画面。容器编排就是管理容器的生命周期。生产容器环境是动态的，需要高度自动化。容器业务流程句柄

*   集群和节点管理

*   容器供应和部署

*   容器配置和调度

*   容器可用性和冗余

*   集群节点和容器的自动扩展

*   容器负载均衡、流量路由、外部访问和服务发现

*   容器的资源管理和移动

*   容器和主机运行状况和性能监控

*   容器安全和出入管理

编排系统需要覆盖很多领域来处理容器的生命周期管理。市场上有许多容器编排平台。顶级容器编排平台是 Docker Swarm、Docker Enterprise、Mesosphere、OpenShift 和 Kubernetes。Kubernetes 是 Google 开发的一个开源编排平台。Kubernetes 已经迅速成为容器编排事实上的标准。三大云提供商微软、亚马逊和谷歌都在其云平台上提供托管 Kubernetes 服务。在本书的其余部分，我们将深入探讨 Kubernetes，特别是 Azure Kubernetes 服务。

### 注意

Docker Compose 通常被称为编排工具；然而，同样重要的是要注意，与运行许多节点的编排平台相比，Docker Compose 是针对专用的单个节点的。

## 摘要

这使我们结束了第一章。在这一章中，我们进入了 Docker 容器的世界，因为这些信息是进入 Kubernetes 和最终的 Azure Kubernetes 服务的基础。在第一章中，我们特别介绍了容器的价值，容器与虚拟机的比较，所有关于 Docker 本身的内容，包括如何安装它，Docker 所需的核心命令，以及所有关于创建和运行容器映像的内容。最后，在本章中，我们略微谈到了容器编排平台。