# 五、使用谷歌 GKE 部署容器化应用

本章向读者介绍了 Google Kubernetes 引擎(GKE)上的应用部署方法，包括以下内容:

*   介绍

*   简单的应用架构概述

*   袜子店微服务应用简介

*   GKE 上的应用部署

*   删除集群

## 介绍

在本章中，我们将部署一个名为 `sock-shop` 的基于微服务架构的 web 应用。我们只是简单介绍了微服务架构及其优势，这足以帮助您理解应用的行为。

## 简单的应用架构概述

微服务是分布式的、松散耦合的、独立的、可部署的单元，这意味着如果任何单个服务出现故障，这不会影响其他服务。微服务通过轻量级或语言不可知的方式相互通信，例如 REST API、gRPC，或者通过排队，例如 RabbitMQ。

### 微服务架构的优势

微服务架构的主要优势如下:

*   **简单快速的部署:** 与整体式应用相比，微服务通常体积较小，因此其部署要快得多，也容易得多。

*   **更快的发布周期:** 每个微服务都是一个独立的可部署单元，这使得软件发布周期比传统应用更短，并且在部署和更新方面也支持敏捷性。

*   **高可伸缩性:** 微服务通常是无状态的，更喜欢部署在容器上。每当对特定服务的需求增加时，增长可以很容易地扩大。

*   **可访问:** 由于微服务通常很小，开发人员可以很容易地了解它们的功能以及如何有效地更新和增强它们，从而通过敏捷开发方法加快开发周期。

## 袜子店微服务应用简介

袜子商店应用是一个基于电子商务的微服务 web 应用。它是一个基于 Docker 的应用，应用的不同组件都可以被表现出来，如下架构图所示(图 5-1 )。

![img/495003_1_En_5_Fig1_HTML.jpg](img/495003_1_En_5_Fig1_HTML.jpg)

图 5-1

袜子商店应用架构

袜子商店应用被打包成一个 Docker 映像。它使用一个 Docker 文件，该文件包含了关于如何使用为该应用创建的基于 Kubernetes 的部署配置文件 `complete-demo.yaml` 来构建映像的指令。

Sock Shop 应用使用的与网络、持久性存储和消息队列相关的各种组件如下:

*   **节点池选择:** 关于节点池的详细内容，请参见第 1章 4“GKE 联网”中“Google Kubernetes 引擎(GKE)简介”的相关讨论。Sock Shop 应用使用在创建 Kubernetes 集群时已经在第四章中创建的默认节点池。

*   **节点选择:** 我们在用于在 Kubernetes 集群上部署应用的 YAML 文件的 Pod 定义中定义了节点选择。

要将窗格分配给 Kubernetes 中的节点，请使用以下命令:

*   **节点选择器:** 这是通过匹配用户定义的节点标签来选择部署特定 Pod 的节点的最流行和最简单的方法。

*   **节点关联:** 这个特性是在 Kubernetes 版本中引入的，是 `nodeSelector` 的增强版。它提供了更具表现力的语法来控制如何将 pod 部署到特定节点。

*   **Pod 间关联:** Pod 间关联通过将 Pod 调度到已经运行特定 Pod 的节点上，而不是基于节点上的标签，来实现共存。

在我们的 Sock Shop 应用中，我们使用 `nodeSelector` 在特定的节点上部署 pod。参见下面的 `complete-demo.yaml` 文件的代码片段(图 5-2 )。

![img/495003_1_En_5_Fig2_HTML.jpg](img/495003_1_En_5_Fig2_HTML.jpg)

图 5-2

`nodeSelector`

### 服务

Kubernetes 中的服务是 pod 的逻辑集合/组。服务是轻量级的，所以我们可以在一个 Kubernetes 集群中拥有许多服务。每个服务都有一个选择器部分，其中包含要连接的 Pod 标签。参考下面的 `complete-demo.yaml` 文件片段，查看 Sock Shop 应用的服务定义(图 5-3 )。

![img/495003_1_En_5_Fig3_HTML.jpg](img/495003_1_En_5_Fig3_HTML.jpg)

图 5-3

服务选择器

以下是不同类型的 Kubernetes 服务:

![img/495003_1_En_5_Fig4_HTML.jpg](img/495003_1_En_5_Fig4_HTML.jpg)

图 5-4

负载均衡器前端服务类型

*   **NodePort:** 这是每个节点上的一个静态端口，在该端口上公开了一个服务，使其可以从集群外部使用。

*   **ClusterIP** (默认): 这将在集群中的内部 IP 上公开服务，使得该服务只能从集群内部访问。

*   **LoadBalancer:** 这会在当前的云中创建外部负载均衡器，在我们的例子中，是在 GCP 上，并为服务分配一个固定的外部 IP。

*   在我们的 Sock Shop 应用中，我们将前端服务公开为负载均衡器，并在 `complete-demo.yaml` 文件中将其定义为 `type:LoadBalancer`。GKE 将部署一个外部网络负载均衡器，使用配置中提到的端口访问 sock shop 应用服务。

*   Sock Shop 应用的其他服务在集群中作为内部服务公开，并在 GKE 集群中公开和访问(图 5-4 )。

*   **持久存储数据库:** 以对象的形式存储持久数据。为了存储袜子商店应用的数据，我们使用 MongoDB 和 MySQL 数据库，作为 Pods 下的一个容器运行，并在 Kubernetes 集群内部公开。

*   **消息队列:** 消息队列是一种异步的服务到服务通信，广泛应用于微服务架构中。Sock Shop 应用使用 RabbitMQ，这是一个开源的消息队列框架，作为 Pods 下的一个容器运行，也在 Kubernetes 集群内部公开。

## GKE 上的应用部署

以下步骤在 GKE 集群上安装 Sock Shop 应用。

![img/495003_1_En_5_Fig5_HTML.jpg](img/495003_1_En_5_Fig5_HTML.jpg)

图 5-5

云壳链接

*   **第一步:** 打开云壳。我们将使用我们在第四章第四章中创建的同一个集群“clustertutorial ”,通过使用预装了 `gcloud`、`docker` 和 `kubectl` 命令行工具的 Google Cloud Shell 来部署应用。

*   要打开云壳，请执行以下操作:

    *   转到谷歌云控制台。

    *   点击控制台窗口顶部的活动云壳按钮，如图 5-5 所示。

![img/495003_1_En_5_Fig6_HTML.jpg](img/495003_1_En_5_Fig6_HTML.jpg)

图 5-6

云外壳会话

*   云壳会话将启动，如图 5-6 所示。

![img/495003_1_En_5_Fig10_HTML.jpg](img/495003_1_En_5_Fig10_HTML.jpg)

图 5-10

移动代码库

![img/495003_1_En_5_Fig9_HTML.jpg](img/495003_1_En_5_Fig9_HTML.jpg)

图 5-9

下载代码库

![img/495003_1_En_5_Fig8_HTML.jpg](img/495003_1_En_5_Fig8_HTML.jpg)

图 5-8

移动到 `gcptutorialmail` 目录

![img/495003_1_En_5_Fig7_HTML.jpg](img/495003_1_En_5_Fig7_HTML.jpg)

图 5-7

创建 `gcptutorialmail` 目录

*   **第二步:** 首先我们会在 `/home` 目录下创建 `gcptutorialmail` 文件夹，然后从 GitHub 克隆 `complete-demo.yaml` 文件。

*   执行以下命令在 `/home` 目录下创建 `gcptutorialmail`。

*   **命令:** `mkdir gcptutorialmail`

*   **输出:** 前一条命令的输出应该如图 5-7 所示。

*   **第三步:** 通过执行以下命令移动到 `gcptutorialmail` 文件夹。

*   **命令:** `cd /gcptutorialmail`

*   **输出:** 下面应该是前面命令的输出(图 5-8 )。

*   **步骤 4:** 现在，通过执行以下命令，从 Github 下载代码库。

*   **命令:** `git clone https://github.com/dryice-devops/GCP.git`

*   **输出:** 前一条命令的结果如图 5-9 所示。

*   转到 GCP 目录，列出代码库输出，如下所示。

*   **命令:** `cd GCP`

    `ll - List directory`

### 连接到集群

*   **输出:** 前一条命令的结果如图 5-10 所示。

![img/495003_1_En_5_Fig11_HTML.jpg](img/495003_1_En_5_Fig11_HTML.jpg)

图 5-11

连接到`clustertutorial`集群

*   **步骤 5:** 通过执行以下命令连接 GKE 集群`clustertutorial`。

*   **命令:** `gcloud container clusters get-credentials clustertutorial --zone us-central1-a --project tutorial-project-268109`

*   **输出:** 前一条命令的结果如图 5-11 所示。

![img/495003_1_En_5_Fig12_HTML.jpg](img/495003_1_En_5_Fig12_HTML.jpg)

图 5-12

设置项目 Id

*   **步骤 6:** 为`gcloud`工具设置项目 ID。

*   **命令:** `gcloud config set project tutorial-project-268109`

*   **输出:** 前一条命令的结果如图 5-12 所示。

![img/495003_1_En_5_Fig13_HTML.jpg](img/495003_1_En_5_Fig13_HTML.jpg)

图 5-13

创建名称空间

*   **步骤 7:** 创建一个名为`sock-shop`的名称空间，作为应用部署的占位符。

*   **命令:** `kubectl create namespace sock-shop`

*   **输出:** 前一条命令的结果如图 5-13 所示。

![img/495003_1_En_5_Fig14_HTML.jpg](img/495003_1_En_5_Fig14_HTML.jpg)

图 5-14

列表命名空间

*   现在使用下面的命令检查名称空间。

*   **命令:** `kubectl get namespace | grep sock-shop`

*   **输出:** 前一条命令的结果如图 5-14

![img/495003_1_En_5_Fig15_HTML.jpg](img/495003_1_En_5_Fig15_HTML.jpg)

图 5-15

列表聚类

*   现在使用下面的命令检查集群列表。

*   **命令:** `gcloud container clusters list IP`

*   **输出:** 前一条命令的结果如图 5-15 所示。

![img/495003_1_En_5_Fig16_HTML.jpg](img/495003_1_En_5_Fig16_HTML.jpg)

图 5-16

获得证书

*   现在，在部署应用之前，首先需要为容器设置凭证、区域和项目。为此，请使用以下命令。

*   **命令:** `gcloud container clusters get-credentials clustertutorial --zone us-central1-a --project tutorial-project-268109`

*   **输出:** 前一条命令的结果如图 5-16 所示。

### 部署应用

*   **步骤 8:** 部署应用。在 Kubernetes 中，pod 是最小的单位，一个应用被表示为 pod。单元也代表一个容器。部署管理应用的多个副本(称为副本),并安排它们在集群中的各个节点上运行。在我们的例子中，使用包含部署细节的`complete-demo.yaml`配置文件来执行部署。我们将只运行应用的一个 Pod。

### complete-demo.yaml: 简要说明

`complete-demo.yaml`文件的不同组成部分可以描述如下:

*   `apiVersion`: 定义 Kubernetes 的`apiVersion`，与 Kubernetes API 服务器交互。当创建一个对象时，`apiVersion`会根据 Kubernetes 版本的不同而不同。

*   `kind`: 定义 Kubernetes 对象的类型，如集群角色、部署、服务、pod 等。对于我们的应用，`kind`被定义为`Deployment`和`Service`。

*   `metadata`: 定义一个对象，如`carts-db`

*   `namespace`: 定义 Kubernetes 对象将创建的名称空间名称，例如`sock-shop`

*   `replicas`: 复制一个 Pod

*   `selector`: 允许客户/用户识别一组对象

*   `template`: 待复制对象的定义——在其他情况下可以自己创建的对象

*   `containers`: 定义容器的特性

*   `Name`: 容器的名称

*   `Image`: 指定将使用什么 Docker 映像来创建容器。

*   `Ports`: Docker 容器运行的端口

*   `env`: Docker 镜像运行容器使用的变量

*   `securityContext`: `securityContext`字段是一个`SecurityContext`对象。

为容器指定了安全设置:

*   `volumeMounts`: 这是容器中将要进行安装的路径。

*   `volume`: 这定义了我们将要使用的卷定义。

![img/495003_1_En_5_Fig17_HTML.jpg](img/495003_1_En_5_Fig17_HTML.jpg)

图 5-17

部署应用的命令输出

*   **步骤 9:** 运行下面的命令来部署应用。

*   **命令:** `kubectl apply –f complete-demo.yaml`

*   **输出:** 前一条命令的结果如图 5-17 所示。

在 GKE，默认情况下不能从互联网访问容器，因为它们没有外部 IP 地址。为了明确地将我们的应用暴露给来自互联网的流量，我们必须在`complete-demo.yaml`文件中将类型定义为`LoadBalancer`，如图 5-18 所示。

![img/495003_1_En_5_Fig18_HTML.jpg](img/495003_1_En_5_Fig18_HTML.jpg)

图 5-18

YAML 代码片段

![img/495003_1_En_5_Fig19_HTML.jpg](img/495003_1_En_5_Fig19_HTML.jpg)

图 5-19

列出应用部署

*   **步骤 10:** 通过运行以下命令来验证部署。

*   **命令:** `kubectl get services –n sock-shop`

*   **输出:** 前一条命令的结果如图 5-19 所示。

![img/495003_1_En_5_Fig20_HTML.jpg](img/495003_1_En_5_Fig20_HTML.jpg)

图 5-20

部署的应用

*   **步骤 10:** 一旦确定了应用的外部 IP 地址，就复制该 IP 地址。将浏览器指向一个 URL(如`http://35.188.192.249`)，以检查您的应用是否可访问(图 5-20 )。

## 删除集群

现在，您已经看到了如何将应用部署到 GKE 集群上，我们可以删除应用和集群，以清理 GCP 环境，因为运行集群是有价格标签的。要执行清理活动，我们只需从 GCP 控制台删除集群，这最终也会删除应用。按照以下步骤删除集群:

![img/495003_1_En_5_Fig21_HTML.jpg](img/495003_1_En_5_Fig21_HTML.jpg)

图 5-21

创建列表

*   **第一步:** 在 Kubernetes 控制台页面，点击 Kubernetes 引擎➤集群，如图 5-21 所示。

![img/495003_1_En_5_Fig22_HTML.jpg](img/495003_1_En_5_Fig22_HTML.jpg)

图 5-22

创建列表视图

*   **第二步:** 集群会列出创建的集群，如图 5-22 所示。

![img/495003_1_En_5_Fig23_HTML.jpg](img/495003_1_En_5_Fig23_HTML.jpg)

图 5-23

创建删除

*   **步骤 3:** 单击集群选择，并按下行尾的删除图标。等待，因为删除集群需要一些时间(图 5-23 )。

*   如上所述，除了应用之外，还需要一些时间来删除集群和相关组件。

## 摘要

在本章中，您学习了如何在 GKE 集群上部署微服务应用，以及如何通过删除集群来执行清理活动。在下一章中，我们将介绍 GCP 针对 GKE 提供的安全控制。