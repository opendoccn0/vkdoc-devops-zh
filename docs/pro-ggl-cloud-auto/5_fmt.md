# 五、Jenkins 和 GCP 的自动化——本地 CI/CD 服务

本章介绍了在 GCP 上部署应用的 Jenkins 和 GCP 本地 CI/CD 服务。本章涵盖以下主题:

*   自动化简介
*   GCP 开发自动化概述
*   Jenkins 概述
*   使用 GCP 开发自动化工作流设置 Jenkins
*   使用 Jenkins 和 Google-native 服务的用例实现

## 自动化简介

快速的技术进步和对更短上市时间的需求正在推动组织投资自动化技术。这导致了我们现在都知道的哲学的发展。DevOps 的主要目标是提高组织高速交付服务的能力，同时确保质量、稳定性和安全性。

CI/CD(持续集成/持续部署)是 DevOps 生态系统中的常见实践。它带来了以下好处:

*   每天/每周/每月频繁部署
*   发布中的低失败率和更少的安全错误
*   连续修复/发布之间的时间更短
*   更快上市

典型的应用发布工作流程如图 5-1 所示。

![img/492199_1_En_5_Fig1_HTML.jpg](img/492199_1_En_5_Fig1_HTML.jpg)

图 5-1 DevOps 工作流程

该方法基于以下方法，主要由围绕人员-流程-工具的 DevOps 原则组成:

*   需求管理
    *   使用 Scrum/看板流程实现敏捷的项目计划和交付方式
    *   在 ALM 工具中收集和记录产品要求
    *   通过持续产品开发活动、发布计划和依赖关系的单一仪表板视图，促进开发、测试和运营团队之间的协作
*   连续累计
    *   支持新代码的 SDLC 流程集成，这些新代码是通过自动化构建、单元测试、代码质量和工件存储库开发的
    *   为自动化应用和基础架构供应提供各种确定工具之间的协调
*   环境供应
    *   通过自动化配置管理和验证活动，允许零接触配置基础架构组件，包括虚拟机或容器、存储、网络和产品
    *   作为 API 参考点公开的基础设施组件将集成到自动化管道中
*   连续测试
    *   支持左移方法，以缩短整个 SDLC 流程(包括基础架构构建)的交付时间
    *   识别缺陷和不符合商定的设计原则的情况，避免过晚发现可能导致向最终用户交付的应用增加的问题
*   应用和基础架构的持续部署
    *   将通过 CI 管道构建和测试的应用代码自动部署到目标环境中
    *   在开发测试环境中包括自动化基础架构供应阶段，以支持开发人员按需请求

在前一章中，我们介绍了各种独立的自动化组件——GCP 部署管理器、Spinnaker 和 Tekton。我们还讨论了他们的架构和工作方式。现在，我们将了解如何使用 Jenkins 作为 CI 工具和 GCP 本地的自动化服务来实施端到端 CI/CD 流程。

## GCP 开发的自动化

在这一章中，您将了解 Google 提供的用于应用开发和 CI/CD 的关键本地服务。在本章的后面，您还将学习如何与 Jenkins 一起使用这些服务。以下是我们将利用的 GCP 提供的服务:

*   云代码(IDE)
*   云资源存储库(SCM)
*   代码构建(CI/CD)
*   云存储
*   工件注册中心(图像存储库)

### 云代码

云代码帮助开发人员编写、运行和调试使用 Kubernetes 或 GCP 云的云原生应用。它允许开发人员在容器化应用开发期间专注于编写代码，而不用担心管理配置文件。此外，它还提供了现成的模板示例，具有快速入门的优势。开发人员可以在从 IDE 开发应用时轻松利用本机云 API。它还有用户友好的文档。

诸如代码完成、内联文档、林挺和代码片段等各种功能都与原生 GCP 服务捆绑在一起。

### 云资源存储库

Google Cloud Source Repository 用于管理应用和基础设施供应流程的源代码。它是一个托管在 Google 云平台上的全功能私有 Git 存储库，提供了从 GitHub 和 Bitbucket 存储库镜像代码的灵活性，并使用强大的正则表达式跨多个目录执行代码搜索、代码浏览和代码诊断。

Cloud Source Repository 带有内置集成，用于持续集成，帮助开发人员快速获得任何缺陷或错误的反馈。用户可以设置触发器，以便在新代码被推送到云源代码库中时，使用 Google Cloud Build 自动构建和测试代码。开发人员还可以在生产环境中调试代码行为，而无需停止/减慢应用，集成了 Google Cloud Debugger 和云源代码库。Google Cloud Repository 与云审计日志集成在一起，并提供有关已执行操作的信息。这有助于管理员跟踪更改。

### 代码构建

Cloud Build 是 Google 云平台提供的 CI/CD(持续集成和持续部署)解决方案，用于通过 pipeline 服务执行源代码构建、测试和部署。云构建实现了快速软件构建，并支持多种语言。开发人员可以在多个环境中部署工件，比如虚拟机、无服务器环境、Kubernetes 等等。它使用户能够控制构建、测试和部署过程的定制工作流的定义。

作为 CI/CD 管道执行的一部分，它还执行深度安全扫描，如漏洞扫描。如果发现任何漏洞，Cloud Build 会根据安全或 DevSecOps 团队设置的策略自动阻止部署。Cloud Build 是由 Google Cloud 提供的一个完全无服务器的平台，它可以根据负载进行伸缩。代码构建使用构建配置文件，该文件采用 YAML 或 JSON 格式，包含云构建执行构建、测试和部署过程的指令。

### 云存储

Google 提供了一种对象存储服务，称为云存储，可以存储任何文件格式(例如，PNG、ZIP、WAR 等。)而这些对象本质上是不可变的。这些对象存储在一个叫做桶的容器中，这个容器与项目相关联。创建存储桶后，您可以上传/下载对象。它支持对象级访问和权限，以精细地管理安全性。可以通过控制台、`gsutil`、客户端库、REST APIs 与云存储交互。在本章中，我们使用云存储来存储构建工件，并使用命令行工具`gsutil`通过云外壳与云存储交互。此外，GCP 云存储提供以下安全功能来保护您的对象:

*   **身份和访问管理(IAM)**: IAM 允许您授予成员对存储桶和对象的特定类型的访问权限，例如更新、创建或删除。
*   **数据加密**:默认情况下，云存储使用服务器端加密来加密对象。您还可以使用补充数据加密选项，如客户管理的加密密钥和客户提供的加密密钥。
*   **桶锁**:通过指定保留策略来控制桶中的对象必须保留多长时间。
*   **对象版本**:防止数据被覆盖或意外删除。

### 工件注册表

Google 的工件注册中心存储构建工件。它是一个通用的构建工件管理系统，因为它存储了语言包，如 Maven、npm 和容器映像。它与 Google Cloud 的工具 runtimes 完全集成，并为您提供了与 CI/CD 工具集成的灵活性。通过 IAM 角色和权限，组织可以保持对谁可以访问、查看和下载工件的控制。您可以在给定的 Google Cloud 项目下创建多个存储库。通过使用标准的命令行界面，用户可以从 Artifact Registry 的私有存储库中推送和提取 Docker 映像、Maven 和 npm 包。Google Artifact Registry 支持区域和多区域存储库。

## Jenkins 简介

正如本书关于 CI/CD 实践的介绍部分所讨论的，我们将使用 Jenkins 实现 CI。CI 是 DevOps 最重要的部分，主要用于将 DevOps 的各个阶段集成在一起。

Jenkins 是执行持续集成和构建自动化的领先开源工具之一。它是用 Java 编写的，带有内置的 CI 插件。它执行预定义的步骤集(如代码编译、构建执行、测试执行等。).执行的触发器可以基于时间或事件来控制。我们可以将 Jenkins 与源代码/版本控制系统集成，如 GitHub，并可以执行基于 Apache Ant 和 Apache Maven 的项目，以及任意 shell 脚本和 Windows 批处理命令。Jenkins 的主要功能包括代码管道、改进的插件和安全性，以及直观的 UX 和 UI。

Jenkins 基于主/从架构，如图 5-2 所示。从设备是一个代表主设备的执行器。master 是 Jenkins 工具的基础安装，参与基本管理操作，并作为用户界面工作。主设备触发在从设备上执行的工作。

![img/492199_1_En_5_Fig2_HTML.jpg](img/492199_1_En_5_Fig2_HTML.jpg)

图 5-2 Jenkins 主/从架构

在图 5-2 中，主 Jenkins 服务器是主服务器，执行调度构建作业和将构建分派给从服务器执行的工作。当需要记录和呈现构建结果时，主服务器还监控从服务器的在线和离线状态。主服务器甚至可以直接执行构建作业。

Jenkins 是一个广泛使用的 CI 工具，其功能将在以下章节中介绍。

### Jenkins·UX 和 UI

Jenkins 有一个非常简单易用的 UI/UX，用于方便地可视化构建、测试和部署流程。您可以轻松地执行配置。您还可以很好地了解 Jenkins 管道，包括用于验证、查看和编辑这些管道的可视化编辑器。

### Jenkins 插件和安全性

Jenkins 需要插件来集成不同的工具，以实现 CI/CD 管道流。集成任何特定的工具，如 `Git`，`GCP` 计算机引擎。或者 `Amazon EC2`，`Maven project`，`HTML publisher` 等等，都需要下载合适的插件，集成工具。大量的插件是可用的。如果插件不可用，您可以开发它并将其添加到社区中。Jenkins 还允许您设置各种安全功能，包括基于角色的访问（`RBAC`）、用户管理和凭证管理。

### Jenkins 建立管道

Jenkins 中的一个项目是包含步骤和构建后操作的构建作业的重放。它是使用 Jenkins 创建的连续交付管道的实现和支持集成所需的插件的组合。您可以使用以下方法在 Jenkins 中创建工作。

#### 自由式项目

自由式构建作业是一个高度灵活且易于使用的选项。它可用于任何类型的项目来构建 CI/CD 管道。Jenkins `freestyle` 项目中有许多标准插件可以帮助您构建步骤和管理构建操作。

#### 管道

将源代码中的变更转换成发布工作产品的过程是在一系列阶段中定义的，这些阶段统称为*管道*。在这里，一个阶段的成功完成导致调用序列中的下一个自动化阶段。管道提供了一组可扩展的工具，用于通过管道领域特定语言（`DSL`）语法将简单到复杂的交付管道定义为“代码”。“管道代码”存储在源存储库中并进行版本控制。作为代码的管道可以使用“`Jenkinsfile`”来实现，它是包含“管道脚本”的存储库根项目的一部分可以使用两种方法编写 `Jenkinsfile`:

*   宣言的

*   有剧本的

声明式管道和脚本式管道的构造完全不同。声明性管道有大量的语法属性。表 5-1 中显示了示例代码的比较表示。

表 5-1

声明式和脚本式代码片段

| 宣言的 | 有剧本的 |
| --- | --- |
| `pipeline{ any agent stage{ stage('构建'){ steps{//}} stage('测试'){ steps{//}} 登台('部署'){ steps{//}}}}` | `节点{ 阶段('构建'){//} 阶段('测试'){//} 登台('部署'){//}}` |

`Jenkinsfile` 是在源代码项目的父目录中定义的。使用 `Groovy DSL` 定义了一个声明性的 `Jenkinsfile` 代码。

*   `pipeline` 是声明性的特定于管道的语法，其定义了包含用于执行整个管道的所有内容和指令的块。

*   `agent` 是特定于管道的声明性语法，指示 Jenkins 为整个管道分配一个执行器（在一个节点上）和工作空间。

*   `stage` 是描述该流水线的一个阶段的语法块。在脚本管道语法中，阶段块是可选的。

*   `steps` 是特定于管道的声明性语法，描述了将在此阶段执行的实际步骤。

脚本化的 `Jenkinsfile` 代码定义如下:

*   在任何可用的代理上执行此管道或其任何阶段。这定义了分别包含构建、测试和部署应用的代码的 `build`、`test` 和 `deploy` 阶段。

*   在脚本化管道语法中，块是可选的。但是，在脚本化管道中实现阶段块可以在 Jenkins UI 中更清晰地显示每个阶段的任务/步骤子集。

在本书的上下文中，我们将使用脚本化的 `Jenkinsfile` 代码。

### 用 GCP 开发自动化设置 Jenkins

现在，我们已经讲述了与 CI/CD、Jenkins 和 GCP 本地自动化服务相关的基本概念，我们可以开始设置实施 CI/CD 管道和部署应用的环境。

#### 设置环境

在本教程中，我们将首先创建一个名为 `learncicd` 的新项目。点击新建项目选项，如图 5-3 ，然后输入项目名称，如图 5-4 。创建新项目后，它将被列出，如图 5-5 所示。

![img/492199_1_En_5_Fig5_HTML.jpg](img/492199_1_En_5_Fig5_HTML.jpg)

图 5-5

显示新项目

![img/492199_1_En_5_Fig4_HTML.jpg](img/492199_1_En_5_Fig4_HTML.jpg)

图 5-4

创建新项目

![img/492199_1_En_5_Fig3_HTML.jpg](img/492199_1_En_5_Fig3_HTML.jpg)

图 5-3。

新建项目屏幕

#### 推出谷歌云壳

在这一步中，我们将启动 Google Cloud Shell，并使用 Google CLI 命令继续下一个设置活动。点击 Google 云控制台左上角的![img/492199_1_En_5_Figa_HTML.jpg](img/492199_1_En_5_Figa_HTML.jpg)图标打开云壳，如图 5-6 所示。这将为 `learncicd` 项目的会话打开 Google Cloud Shell，如图 5-7 所示。

![img/492199_1_En_5_Fig7_HTML.jpg](img/492199_1_En_5_Fig7_HTML.jpg)

图 5-7

谷歌云外壳屏幕

![img/492199_1_En_5_Fig6_HTML.jpg](img/492199_1_En_5_Fig6_HTML.jpg)

图 5-6

项目仪表板屏幕

#### 安装和配置 Jenkins

要安装和配置 Jenkins，我们需要创建服务帐户。使用以下命令创建一个名为 `jenkins` 的服务帐户:

```
gcloud iam service-accounts create jenkins --display-name jenkins
```

执行该命令后，我们可以看到名为 `jenkins` 的服务账户已经创建，如图 5-8 所示。

![img/492199_1_En_5_Fig8_HTML.jpg](img/492199_1_En_5_Fig8_HTML.jpg)

图 5-8

创建服务帐户

#### 设置环境变量

在下一步中，我们将在云 Shell 的运行会话中将服务帐户 email 和项目设置为环境变量。这些将用于设置环境。

```
export SA_EMAIL=$(gcloud iam service-accounts list \
    --filter="displayName:jenkins" --format='value(email)')
export PROJECT=$(gcloud info --format='value(config.project)')
```

这将把电子邮件和项目 ID 设置为云外壳环境变量。

#### 绑定角色

现在，我们需要将一些角色绑定到服务帐户，以便我们可以设置和配置环境。

```
gcloud projects add-iam-policy-binding $PROJECT \
    --role roles/storage.admin --member serviceAccount:$SA_EMAIL
```

该命令会将存储管理员的 IAM 策略绑定到服务帐户，如图 5-9 所示。

![img/492199_1_En_5_Fig9_HTML.jpg](img/492199_1_En_5_Fig9_HTML.jpg)

图 5-9

设置存储管理 IAM 策略

```
gcloud projects add-iam-policy-binding $PROJECT --role roles/compute.instanceAdmin.v1 \
    --member serviceAccount:$SA_EMAIL
```

该命令会将 IAM 策略绑定到计算实例 admin 到服务帐户，如图 5-10 所示。

```
gcloud projects add-iam-policy-binding $PROJECT --role roles/compute.networkAdmin \
    --member serviceAccount:$SA_EMAIL
```

![img/492199_1_En_5_Fig10_HTML.jpg](img/492199_1_En_5_Fig10_HTML.jpg)

图 5-10

设置计算实例管理 IAM 策略

该命令会将计算网络管理员的 IAM 策略绑定到服务帐户，如图 5-11 所示。

```
gcloud projects add-iam-policy-binding $PROJECT --role roles/compute.securityAdmin \
    --member serviceAccount:$SA_EMAIL
```

![img/492199_1_En_5_Fig11_HTML.jpg](img/492199_1_En_5_Fig11_HTML.jpg)

图 5-11

设置计算网络管理 IAM 策略

该命令会将计算安全管理员的 IAM 策略绑定到服务帐户，如图 5-12 所示。

```
gcloud projects add-iam-policy-binding $PROJECT --role roles/iam.serviceAccountActor \ --member serviceAccount:$SA_EMAIL
```

![img/492199_1_En_5_Fig12_HTML.jpg](img/492199_1_En_5_Fig12_HTML.jpg)

图 5-12

设置计算安全管理 IAM 策略

该命令将服务账户 actor 的 IAM 策略绑定到服务账户，如图 5-13 所示。

![img/492199_1_En_5_Fig13_HTML.jpg](img/492199_1_En_5_Fig13_HTML.jpg)

图 5-13

设置服务帐户执行元 IAM 策略

#### 下载服务帐户密钥

在此步骤中，我们需要下载服务帐户密钥，稍后将在安装过程中使用。要下载密钥，请使用以下命令:

```
gcloud iam service-accounts keys create jenkins-sa.json --iam-account $SA_EMAIL
```

该命令将创建服务账户密钥，如图 5-14 所示。

![img/492199_1_En_5_Fig14_HTML.jpg](img/492199_1_En_5_Fig14_HTML.jpg)

图 5-14

服务帐户密钥

现在已经创建了密钥，我们需要下载它并将其保存在本地文件夹中。点击三点图标，从下拉列表中选择下载文件选项，如图 5-15 所示。

![img/492199_1_En_5_Fig15_HTML.jpg](img/492199_1_En_5_Fig15_HTML.jpg)

图 5-15

下载服务帐户密钥

单击下载文件选项，这将依次显示一个窗口，要求您输入文件名。进入`jenkins-sa.json`后点击下载按钮开始下载，如图 5-16 所示。

![img/492199_1_En_5_Fig16_HTML.jpg](img/492199_1_En_5_Fig16_HTML.jpg)

图 5-16

下载文件

文件将被下载并出现提示信息，如图 5-17 所示。

![img/492199_1_En_5_Fig17_HTML.jpg](img/492199_1_En_5_Fig17_HTML.jpg)

图 5-17

下载确认

可以看到下载的文件存储在本地下载文件夹中，如图 5-18 所示。

![img/492199_1_En_5_Fig18_HTML.jpg](img/492199_1_En_5_Fig18_HTML.jpg)

图 5-18

下载的文件在本地下载文件夹中

#### 创建一个 SSH 密钥

现在我们将创建 SSH 密钥，这是使用 SSH 与其他实例通信所必需的。为了启用 SSH 访问，我们将创建并上传 SSH 密钥。使用以下命令创建密钥:

```
ls ~/.ssh/id_rsa.pub || ssh-keygen -N ""
```

该命令将创建密钥，如图 5-19 所示。

![img/492199_1_En_5_Fig19_HTML.jpg](img/492199_1_En_5_Fig19_HTML.jpg)

图 5-19

创建 SSH 密钥

我们将使用以下命令将密钥上传到云 Shell:

```
gcloud compute project-info describe \ --format=json | jq -r '.commonInstanceMetadata.items[] | select(.key == "ssh-keys") | .value' > sshKeys.pub
echo "$USER:$(cat ~/.ssh/id_rsa.pub)" >> sshKeys.pub
gcloud compute project-info add-metadata --metadata-from-file ssh-keys=sshKeys.pub
```

结果如图 5-20 所示。

![img/492199_1_En_5_Fig20_HTML.jpg](img/492199_1_En_5_Fig20_HTML.jpg)

图 5-20

密钥已上传到云壳

#### 构建虚拟机映像

在这一步中，我们使用 Packer 来构建构建代理的 VM 镜像，它将被用作构建执行器。为此，我们将首先下载并解包 Packer，分别如图 5-21 和图 5-22 所示。

![img/492199_1_En_5_Fig21_HTML.jpg](img/492199_1_En_5_Fig21_HTML.jpg)

图 5-21

下载打包程序

```
wget https://releases.hashicorp.com/packer/0.12.3/packer_0.12.3_linux_amd64.zip
```

```
unzip packer_0.12.3_linux_amd64.zip
```

![img/492199_1_En_5_Fig22_HTML.jpg](img/492199_1_En_5_Fig22_HTML.jpg)

图 5-22

解压缩打包器

现在我们需要为打包映像构建创建一个配置文件。执行以下命令，将创建`jenkins-agent.json`文件，如图 5-23 所示。

![img/492199_1_En_5_Fig23_HTML.png](img/492199_1_En_5_Fig23_HTML.png)

图 5-23

映像构建 JSON 文件

现在配置文件已经准备好了，我们将运行下面的命令来生成映像构建。

```
./packer build jenkins-agent.json
```

该命令将创建如图 5-24 和 5-25 所示的图像。

![img/492199_1_En_5_Fig25_HTML.jpg](img/492199_1_En_5_Fig25_HTML.jpg)

图 5-25

打包器构建输出

![img/492199_1_En_5_Fig24_HTML.jpg](img/492199_1_En_5_Fig24_HTML.jpg)

图 5-24

打包器构建输出

在图 5-25 的末尾，我们可以看到磁盘映像是为名为`Jenkins-agent-1598599961`的 Jenkins 代理创建的，我们稍后将使用它来创建实例。我们可以在谷歌云控制台中看到新创建的图像。导航到计算引擎仪表板下的图像页面，如图 5-26 所示。

![img/492199_1_En_5_Fig26_HTML.jpg](img/492199_1_En_5_Fig26_HTML.jpg)

图 5-26

Jenkins-代理图像列表

#### 创建计算引擎映像

在这一步中，我们将从云市场创建一个计算引擎实例，它将预先配置 Jenkins，并将在本教程中充当 Jenkins 主服务器。使用以下链接访问云市场，并使用预配置的 Jenkins 启动计算引擎实例:

[`https://console.cloud.google.com/marketplace/details/bitnami-launchpad/jenkins?q=jenkins&_ga=2.247271617.475217539.1598870081-718467376.1560412776&_gac=1.254278906.1596179752.Cj0KCQjwgo_5BRDuARIsADDEntQDQZeH9B43aMAGJrDQysZIZP0rzZt557QPwpnktca3cR0bgm1uTr8aAgchEALw_wcB`](https://console.cloud.google.com/marketplace/details/bitnami-launchpad/jenkins%253Fq%253Djenkins%2526_ga%253D2.247271617.475217539.1598870081-718467376.1560412776%2526_gac%253D1.254278906.1596179752.Cj0KCQjwgo_5BRDuARIsADDEntQDQZeH9B43aMAGJrDQysZIZP0rzZt557QPwpnktca3cR0bgm1uTr8aAgchEALw_wcB)

点击该链接，将会打开云商城页面，如图 5-27 所示。单击启动按钮启动计算引擎。

![img/492199_1_En_5_Fig27_HTML.jpg](img/492199_1_En_5_Fig27_HTML.jpg)

图 5-27

Jenkins 实例启动屏幕

在下一页上，选择您在前面部分中创建的`learncicd`项目。点击项目名称，如图 5-28 所示。

![img/492199_1_En_5_Fig28_HTML.jpg](img/492199_1_En_5_Fig28_HTML.jpg)

图 5-28

选择项目屏幕

在下一步中，将要求您输入关于您想要使用的虚拟机配置的详细信息，如图 5-29 所示。

![img/492199_1_En_5_Fig29_HTML.jpg](img/492199_1_En_5_Fig29_HTML.jpg)

图 5-29 Jenkins 实例详细信息屏幕

确保选择了`4 vCPUs 15 GB Memory, n1-standard-4`机型，如图 5-30 所示。这是本教程剩余部分所需的最低配置。

![img/492199_1_En_5_Fig30_HTML.jpg](img/492199_1_En_5_Fig30_HTML.jpg)

图 5-30 Jenkins 实例详细信息屏幕

您可以将其余字段保留为默认值，并单击 Deploy 按钮(如图 5-31 所示)开始提供 Jenkins 实例。这需要一些时间，并将显示消息`Jenkins-1 has been deployed`。

![img/492199_1_En_5_Fig31_HTML.jpg](img/492199_1_En_5_Fig31_HTML.jpg)

图 5-31 Jenkins 实例详细信息屏幕

一旦 Jenkins 实例被创建，从菜单中导航到部署管理器仪表板，如图 5-32 所示。

![img/492199_1_En_5_Fig32_HTML.jpg](img/492199_1_En_5_Fig32_HTML.jpg)

图 5-32 部署管理器菜单

在部署管理器仪表板上，将会看到新创建的名为`Jenkins-1`的 Jenkins 实例，如图 5-33 所示。

![img/492199_1_En_5_Fig33_HTML.jpg](img/492199_1_En_5_Fig33_HTML.jpg)

图 5-33 部署管理器仪表板

在 Deployment Manager 屏幕中，您将看到实例上部署的 Jenkins 的详细信息。它将包括站点地址、管理员用户名和管理员密码，如图 5-34 所示。

![img/492199_1_En_5_Fig34_HTML.jpg](img/492199_1_En_5_Fig34_HTML.jpg)

图 5-34 Jenkins 站点详细信息屏幕

使用站点地址打开 Jenkins 实例，如图 5-35 所示。第一页将是登录控制台。输入用户名和密码进入控制台，如图 5-35 所示。

![img/492199_1_En_5_Fig35_HTML.jpg](img/492199_1_En_5_Fig35_HTML.jpg)

图 5-35 Jenkins 登录屏幕

成功登录后，您将看到 Jenkins 管理页面和 Jenkins 欢迎消息。在右侧面板菜单上，有一些选项可以帮助您创建管道和设置集成配置，以及用户管理和其他管理任务，如图 5-36 所示。

![img/492199_1_En_5_Fig36_HTML.jpg](img/492199_1_En_5_Fig36_HTML.jpg)

图 5-36 Jenkins 管理屏幕

### 将谷歌云服务与 Jenkins 整合

在本节中，我们将了解如何设置、配置和集成 Google 云服务，如 Cloud Build、Cloud Storage、Cloud Compute Engine 和 Cloud Deployment Manager 与 Jenkins，并使用它们来构建应用代码部署的 CI/CD 管道。要开始配置，点击右边菜单中的管理 Jenkins 选项，如图 5-37 所示。

![img/492199_1_En_5_Fig37_HTML.jpg](img/492199_1_En_5_Fig37_HTML.jpg)

图 5-37 管理 Jenkins 屏幕

点击“管理插件”选项将进入插件管理器屏幕，在这里我们将插件加载到 Jenkins 中。在插件管理器页面，安装与 Google 云服务相关的所有四个插件。要安装插件，我们需要在 Manage Jenkins 屏幕的 Available 选项卡中搜索插件，然后选择它们并单击 install。安装后，插件将在管理 Jenkins 屏幕的已安装选项卡中可见，如图 5-38 所示。

![img/492199_1_En_5_Fig38_HTML.jpg](img/492199_1_En_5_Fig38_HTML.jpg)

图 5-38 管理 Jenkins 屏幕

### 配置凭据

在这一步中，我们将配置凭据。为了与 Google Cloud Service 通信，Jenkins 需要使用步骤 6 中生成的密钥创建和配置一个凭证。点击 Jenkins 管理页面菜单部分的凭证选项，如图 5-39 所示。

![img/492199_1_En_5_Fig39_HTML.jpg](img/492199_1_En_5_Fig39_HTML.jpg)

图 5-39 Jenkins 屏幕

在凭据菜单中，单击名为系统的子菜单。接下来，点击系统页面中的全局凭证(无限制)链接，如图 5-40 所示。

![img/492199_1_En_5_Fig40_HTML.jpg](img/492199_1_En_5_Fig40_HTML.jpg)

图 5-40 Jenkins 管理页面凭证菜单选项

现在单击菜单中的添加凭证选项。在 Kind 下拉列表中，从 Private Key 选项中选择 Google 服务帐户，因为我们已经创建了一个密钥。项目名称将包含将要使用的 Google 帐户的项目 ID。参见图 5-41 。

![img/492199_1_En_5_Fig41_HTML.jpg](img/492199_1_En_5_Fig41_HTML.jpg)

图 5-41 Jenkins 凭据屏幕

当凭证被创建后，它们将被列出，如图 5-42 所示。

![img/492199_1_En_5_Fig42_HTML.jpg](img/492199_1_En_5_Fig42_HTML.jpg)

图 5-42 全局凭证列表屏幕

### 配置计算引擎插件

在这一步，我们需要在 Jenkins 中配置计算引擎插件。它将用于提供代理实例。同样，在 Jenkins 管理页面上，单击管理 Jenkins 选项，如图 5-43 所示。

![img/492199_1_En_5_Fig43_HTML.jpg](img/492199_1_En_5_Fig43_HTML.jpg)

图 5-43 管理 Jenkins 菜单选项

单击管理插件选项将打开插件管理器屏幕，您可以在其中单击配置系统选项。在此页面上，向下滚动，直到找到云选项。点击`a separate configuration page`的超链接，如图 5-44 所示。这将导致您可以设置计算引擎实例配置的页面。

![img/492199_1_En_5_Fig44_HTML.jpg](img/492199_1_En_5_Fig44_HTML.jpg)

图 5-44 Jenkins 配置系统页

在“配置云”页面上，您需要添加一个新的云。单击添加新云下拉选项。这将显示 Google 计算引擎选项，它是可见的，因为我们在 Jenkins 中添加了 Google 计算引擎插件。选择选项，点击保存按钮，如图 5-45 所示。

![img/492199_1_En_5_Fig45_HTML.jpg](img/492199_1_En_5_Fig45_HTML.jpg)

图 5-45 Jenkins 配置云页面

在 Configure Clouds 页面中，我们将设置一系列值，Jenkins 将使用这些值在 Google Cloud 上创建实例。此处说明了字段及其值；也参见图 5-46 。

![img/492199_1_En_5_Fig46_HTML.jpg](img/492199_1_En_5_Fig46_HTML.jpg)

图 5-46 Jenkins Google 计算引擎详细信息页面

*   Name 字段包含 Google 计算引擎的名称，可以设置为任何名称。本教程使用`gce`。
*   项目 ID 字段包含与教程项目工作相关联的 Google 项目的 ID；我们将其设置为`learncicd-287805`。
*   “实例上限”字段需要一个数值，并指示在任何给定时间可以运行多少个构建实例。这里，我们随机将其设置为`8`。
*   服务帐户凭证下拉字段将列出我们在前面的步骤中在 Jenkins 中配置的凭证(请参考图 5-41 和 5-42 )。对于教程项目 ID，选择`learncicd-287805`值。

在实例配置部分，我们需要定义将在 Google Cloud 上创建的实例的细节。现在，我们将讨论本教程所需的相关字段及其值。此处未提及的字段可保留默认值或留空(参见图 5-48 )。

*   名称前缀字段用于为 Jenkins 启动的每个计算引擎实例创建唯一的名称。它可以是你想要的任何名字。在这里，我们将其命名为`ubuntu -1604`。
*   描述字段用于唯一定义实例，并适用于 Jenkins 启动的任何计算引擎实例；我们将它设置为`Ubuntu agent`。
*   节点保留时间字段指的是分钟数，在此时间后，非活动节点将被终止。最佳实践是将其设置为至少与实例的引导和配置时间一样长；我们将它设置为`6`。

*   `Usage` 字段确定 Jenkins 如何在该节点上安排构建。下拉菜单中有两个选项，如图 5-47 所示。

    *   **尽可能使用这个节点。**通过此选项，Jenkins 在需要时使用节点；这是默认模式。

    *   **仅构建标签表达式与此节点匹配的作业。** Jenkins 只会在使用标签表达式将项目限制到某些节点，并且该表达式与该节点的名称和/或标签匹配时，在该节点上构建项目。

我们将设置默认选项，尽可能使用这个节点，如图 5-47 所示。

![img/492199_1_En_5_Fig47_HTML.jpg](img/492199_1_En_5_Fig47_HTML.jpg)

图 5-47 Jenkins Google 计算引擎详细信息页面

*   `标签` 字段将多个代理分组到一个逻辑组中；我们将它设置为 `ubuntu-1604`。

*   `执行者数量` 字段指示可以同时运行多少个进程。如果我们将其设置为两个执行者，这意味着 Jenkins 可以在任何给定的时间创建两个不同的流程，以便构建两个不同的任务；我们将它设置为 `1`。

*   `启动超时` 字段指示新节点必须供应并联机的秒数；我们将它设置为 `300`。

*   `以用户身份运行` 字段确定 Jenkins 代理进程将作为本地用户运行。默认为 `jenkins`；我们将把它保留为 `jenkins`。

![img/492199_1_En_5_Fig48_HTML.jpg](img/492199_1_En_5_Fig48_HTML.jpg)

图 5-48 Jenkins Google 计算引擎详细信息页面

继续图 5-48，此处描述接下来的相关字段，其余可保留默认值或空白；参见图 5-49。

![img/492199_1_En_5_Fig49_HTML.jpg](img/492199_1_En_5_Fig49_HTML.jpg)

图 5-49 Jenkins Google 计算引擎详细信息页面

*   `Java Exec 路径` 字段指示要在代理上调用的 Java 可执行文件的路径；我们将它设置为 `java`，这是 Jenkins 在 `$PATH` 中默认设置的。

*   `区域` 下拉列表将列出区域；我们将它设置为 `us-central1`，我们用它来设置教程项目。

*   `区域` 下拉列表将列出区域；我们将它设置为 `us-central1-f`，我们用它来设置教程项目。

点击前进按钮，如图 5-49 所示。它将列出机器配置的字段。以下是相关字段（其他字段可以保留默认值或留空；参见图 5-50）。

![img/492199_1_En_5_Fig50_HTML.jpg](img/492199_1_En_5_Fig50_HTML.jpg)

图 5-50 Jenkins Google 计算引擎详细信息页面

*   `机器类型` 下拉列表将列出所有自动可用的机器类型；我们将它设置为 `n1-standard1`，我们用它来设置教程项目。

以下是相关的网络领域。其余的可以保留默认值或空白；参见图 5-51。

![img/492199_1_En_5_Fig51_HTML.jpg](img/492199_1_En_5_Fig51_HTML.jpg)

图 5-51 Jenkins Google 计算引擎详细信息页面

*   `网络和子网` 下拉列表将列出所有已定义的自动可用的网络和子网；我们将网络和子网设置为默认值。

最后一组字段用于启动磁盘配置。以下是相关字段；其他可以保留默认值或留空；参见图 5-51。

![img/492199_1_En_5_Fig52_HTML.jpg](img/492199_1_En_5_Fig52_HTML.jpg)

图 5-52 Jenkins Google 计算引擎详细信息页面

*   `图像项目` 下拉列表会列出该项目中所有可用的图像，如图 5-52；我们选择名为 `learncicd-287805` 的教程项目。

![img/492199_1_En_5_Fig53_HTML.jpg](img/492199_1_En_5_Fig53_HTML.jpg)

图 5-53 Jenkins Google 计算引擎详细信息页面

*   `图像名称` 下拉列表会列出所有可用的图像，包括我们之前创建的自定义图像（回头参考图 5-26，如图 5-53；我们将选择名为 `jenkins-agent-1598599961` 的自定义图像。

![img/492199_1_En_5_Fig54_HTML.jpg](img/492199_1_En_5_Fig54_HTML.jpg)

图 5-54 Jenkins Google 计算引擎详细信息页面

*   `磁盘类型` 下拉列表会列出所有可用的磁盘类型，如图 5-54；我们将磁盘类型设置为 `pd-balanced`。

*   `Size` 字段表示以千兆字节为单位的磁盘大小；我们将磁盘大小设置为 `10`。

*   `终止时删除` 字段指示实例将在终止时被删除；我们将选择此选项。

我们已经完成了设置，现在可以点击保存按钮保存配置，如图 5-55 所示。

![img/492199_1_En_5_Fig55_HTML.jpg](img/492199_1_En_5_Fig55_HTML.jpg)

图 5-55 Jenkins Google 计算引擎详细信息页面

## 测试配置

到目前为止，我们已经为 Jenkins 完成了所有的设置和配置，并将 Google 云服务与 Jenkins 集成在一起。现在我们将快速测试配置。为此，我们将使用 Jenkins 并创建一个测试管道作业，该作业在被触发时将自动启动一个实例。它将使用我们在前面的步骤中配置的名为 `ubuntu-1604` 的代理。按照以下步骤构建测试管道。

第 1 步：在这一步中，导航到 Jenkins 管理控制台页面，并单击菜单中的 `New Item` 选项。这将打开一个窗口，输入项目的名称。将该项目称为 `test`。在选项中选择自由式项目选项，点击确定按钮，如图 5-56 所示。

![img/492199_1_En_5_Fig56_HTML.jpg](img/492199_1_En_5_Fig56_HTML.jpg)

图 5-56 创建自由式项目

步骤 2：在步骤 1 中创建的 `test` 项目将显示在 Jenkins 管理控制台中。点击 `test` 项并导航到项目测试页面。点击菜单项中的配置选项，如图 5-57 所示。

![img/492199_1_En_5_Fig57_HTML.jpg](img/492199_1_En_5_Fig57_HTML.jpg)

图 5-57 Jenkins 管理页面

步骤 3：从 `test` 项目配置页面的 General 选项卡中，选择 `Restrict Where This Project Can Run` 选项，因为我们需要在代理机器上运行项目。在标签表达式文本框中，输入我们之前配置的代理名称（即 `ubuntu-1604`），如图 5-58 所示。

![img/492199_1_En_5_Fig58_HTML.jpg](img/492199_1_En_5_Fig58_HTML.jpg)

图 5-58 测试项目配置页面

向下滚动并导航到页面的 Build 选项卡，然后单击 `Add Build Step`。选择执行外壳选项（参见图 5-59）。在执行 Shell 中（见图 5-60），输入 `echo "Hello World!"` 命令。管道成功运行后，应该会在控制台中打印出来。单击 Save 并退出测试项目配置页面。

![img/492199_1_En_5_Fig60_HTML.jpg](img/492199_1_En_5_Fig60_HTML.jpg)

图 5-60 测试项目配置页面

![img/492199_1_En_5_Fig59_HTML.jpg](img/492199_1_En_5_Fig59_HTML.jpg)

图 5-59 添加构建步骤

在 Jenkins 项目测试页面，点击 `Build Now` 选项执行管道，如图 5-61 所示。

![img/492199_1_En_5_Fig61_HTML.jpg](img/492199_1_En_5_Fig61_HTML.jpg)

图 5-61 项目测试页面

管道运行成功后，我们可以看到控制台输出中打印出 `Hello World!`，如图 5-62 所示。

![img/492199_1_En_5_Fig62_HTML.jpg](img/492199_1_En_5_Fig62_HTML.jpg)

图 5-62 项目测试控制台输出页

在上一节中，我们介绍了 Jenkins 和 Google 云服务插件的安装、配置和设置。我们还在 Jenkins 中测试了配置。现在，您将设置一个 Google-native 服务——比如 Cloud Source Repository、Cloud Build、Cloud Storage 和 Deployment Manager——它将用于为应用部署设置 CD/CD。

### 设置 Google 原生服务

让我们从存储应用代码的云源代码存储库开始。按照以下步骤设置云资源存储库。

# 使用 Jenkins 和 Google-Native 服务的用例实现

## 配置云源代码库

第一步：登录你的谷歌云平台，选择要做的项目。点击菜单![img/492199_1_En_5_Figb_HTML.jpg](img/492199_1_En_5_Figb_HTML.jpg)部分，选择工具部分下的源库选项，如图 5-63 所示。

![img/492199_1_En_5_Fig63_HTML.jpg](img/492199_1_En_5_Fig63_HTML.jpg)

图 5-63 谷歌云：源代码库

步骤 2：单击 `Source Repositories` 选项，您将看到主页。点击开始选项，如图 5-64 所示。

![img/492199_1_En_5_Fig64_HTML.jpg](img/492199_1_En_5_Fig64_HTML.jpg)

图 5-64 谷歌云：源代码库：入门

下一页将提示您创建存储库。点击创建存储库选项创建存储库，如图 5-65 所示。

![img/492199_1_En_5_Fig65_HTML.jpg](img/492199_1_En_5_Fig65_HTML.jpg)

图 5-65 谷歌云：源存储库：创建存储库

第三步：接下来，会提示两个选项；

*   创建一个新的存储库，如果您想在 Google Source Repository 中创建存储库，可以使用它。
*   如果您想要镜像其他存储库，如 GitHub、Bitbucket 等，请连接一个外部存储库。

我们将选择第一个选项并单击继续按钮，如图 5-66 所示。

![img/492199_1_En_5_Fig66_HTML.jpg](img/492199_1_En_5_Fig66_HTML.jpg)

图 5-66 谷歌云：源存储库：添加存储库

步骤 4：在 `Create Repository` 页面上，提供存储库名称 `jpetstore`，并从下拉列表中选择项目。在我们的例子中，它将是 `learncicd-287805`。然后点击创建按钮，如图 5-67 所示。

![img/492199_1_En_5_Fig67_HTML.jpg](img/492199_1_En_5_Fig67_HTML.jpg)

图 5-67 谷歌云：源存储库：添加存储库

下一个屏幕询问您希望如何将代码上传到存储库。有两种选择：

*   **从本地 Git 存储库推送代码**：这用于将您的本地存储库代码推送到一个新创建的云源代码存储库。在这种情况下，我们选择此选项将 `jpetstore` 源代码上传到云源代码库中，如图 5-68 所示。
*   **将您的存储库克隆到本地 Git 存储库**：当您想要将您的云源代码存储库克隆到您的本地 Git 存储库时，可以使用这个选项。

它还显示了将代码推送到存储库的步骤和命令。这可以通过三种方式实现——SS 认证、Google Cloud SDK 和手动生成凭证。在本教程中，我们将使用 Google Cloud SDK。

![img/492199_1_En_5_Fig68_HTML.jpg](img/492199_1_En_5_Fig68_HTML.jpg)

图 5-68 谷歌云：源代码库：代码推送

步骤 5：我们将在本教程项目中使用一个名为 `JpetStore` 的小型 Java web 应用代码。GitHub 中提供了该应用的源代码，可以使用链接 [`https://github.com/dryice-devops/jpetstore`](https://github.com/dryice-devops/jpetstore) 访问。我们将把相同的代码库推送到云储存库。

打开云 Shell，将 GitHub 存储库中的 `jpetstore` 源代码克隆到您的本地存储库中。通过从主目录执行以下命令，可以做到这一点：

```
git clone https://github.com/dryice-devops/jpetstore.git
```

该命令会将源代码克隆到本地仓库，如图 5-69 所示。

![img/492199_1_En_5_Fig69_HTML.jpg](img/492199_1_En_5_Fig69_HTML.jpg)

图 5-69 谷歌云：源代码库：代码推送

第 6 步：执行以下命令进行 Google 身份验证。

```
gcloud init && git config --global credential.https://source.developers.google.com.helper gcloud.sh
```

第 7 步：进入 `jpetstore` 目录，执行以下命令，将您的云存储库添加为远程存储库：

```
git remote add google https://source.developers.google.com/p/learncicd-287805/r/jpetstore
```

![img/492199_1_En_5_Fig70_HTML.jpg](img/492199_1_En_5_Fig70_HTML.jpg)

图 5-70 将云添加到本地存储库中

第八步：最后，我们将通过执行下面的命令把我们的本地 `jpetstore` 代码推送到云源码库中，如图 5-71 所示。

![img/492199_1_En_5_Fig71_HTML.jpg](img/492199_1_En_5_Fig71_HTML.jpg)

图 5-71 谷歌云：源代码库：代码推送

```
git push --all google
```

第九步：一旦代码被推送到云源代码库，你会在 Google Cloud Console 上的云源代码库下看到整个代码库，如图 5-72 所示。

![img/492199_1_En_5_Fig72_HTML.jpg](img/492199_1_En_5_Fig72_HTML.jpg)

图 5-72 谷歌云：源代码库：代码推送

## 配置云构建

既然云存储库已经配置了示例代码库，我们将配置云构建来构建源代码并将工件存储到云存储中。按照以下步骤配置云构建。

第一步：在使用云构建之前，我们必须启用它的 API。导航到 `APIs & Services` 并选择 `Dashboard` 选项，如图 5-73 所示。

![img/492199_1_En_5_Fig73_HTML.jpg](img/492199_1_En_5_Fig73_HTML.jpg)

图 5-73 谷歌云：启用 API

第二步：在搜索框中搜索云构建 API 并选中，如图 5-74 所示。

![img/492199_1_En_5_Fig74_HTML.jpg](img/492199_1_En_5_Fig74_HTML.jpg)

图 5-74 谷歌云：启用 API

第三步：一旦你选择了这个选项，Google 会重定向到云构建 API 页面。点击启用按钮，启用其 API，如图 5-75 所示。

![img/492199_1_En_5_Fig75_HTML.jpg](img/492199_1_En_5_Fig75_HTML.jpg)

图 5-75 谷歌云：启用 API

启用云构建 API 后，将会打开云构建页面，如图 5-76 所示。

![img/492199_1_En_5_Fig76_HTML.jpg](img/492199_1_En_5_Fig76_HTML.jpg)

图 5-76 谷歌云：云构建

现在导航到 `IAM` 页面，选择我们创建的 Jenkins 服务帐户。添加云构建服务账户权限，如图 5-77 所示。Jenkins 需要云构建服务帐户权限才能从其管道执行云构建。

![img/492199_1_En_5_Fig77_HTML.jpg](img/492199_1_En_5_Fig77_HTML.jpg)

图 5-77 谷歌云：云构建

## 云存储设置

在本节中，我们将设置云存储来存储构建工件。

第一步：导航到存储区，点击浏览，如图 5-78 所示。

![img/492199_1_En_5_Fig78_HTML.jpg](img/492199_1_En_5_Fig78_HTML.jpg)

图 5-78 谷歌云：云构建

第 2 步：单击 `+ Create Bucket` 选项，然后给这个 Bucket 起一个名字，比如 `tutorialstorage`。保持其他选项不变，点击创建按钮，如图 5-79 所示。

![img/492199_1_En_5_Fig79_HTML.jpg](img/492199_1_En_5_Fig79_HTML.jpg)

图 5-79 谷歌云：云构建

填写必填字段，如图 5-80 所示。

![img/492199_1_En_5_Fig80_HTML.jpg](img/492199_1_En_5_Fig80_HTML.jpg)

图 5-80 谷歌云：云构建

导航到存储浏览器页面，查看新创建的存储，如图 5-81 所示。

![img/492199_1_En_5_Fig81_HTML.jpg](img/492199_1_En_5_Fig81_HTML.jpg)

图 5-81 谷歌云：云构建

在本章的前一部分，我们介绍了 Google Cloud-native services 和 Jenkins 的基本概念，包括它们的安装、设置和配置。现在，让我们开始创建 CI/CD 管道的真实场景，其中 Jenkins 充当指挥者。我们将实施端到端的应用、构建和部署流程，以及 Google Cloud-native 服务。CI/CD 管线的架构流程如图 5-82 所示。

![img/492199_1_En_5_Fig82_HTML.jpg](img/492199_1_En_5_Fig82_HTML.jpg)

图 5-82

CI/CD 管道流量

这个架构图显示 Jenkins 是一个编排者，他从 Google 云源代码库中检查代码库，并将控制权传递给 cloud build，用于构建应用和创建应用可部署工件。云构建将工件推到 Google 云存储中。Jenkins 触发部署经理启动 GCP 基础设施服务的供应，并在操作系统级别为应用部署设置先决条件。一旦部署管理器成功地完成了这个活动，它就会启动将工件从云构建部署到新创建的 GCP VM 的过程。

我们现在将看到如何通过 Jenkins 管道和 Google Cloud-native 服务来配置这个流。按照以下步骤实现 CI/CD 流程。

## 步骤 1: 下载部署脚本

在创建管道之前，我们需要下载一个脚本，部署管理器将使用它来创建环境。遵循这些子步骤:

![img/492199_1_En_5_Fig83_HTML.jpg](img/492199_1_En_5_Fig83_HTML.jpg)

图 5-83

虚拟机实例仪表板

1.  通过点击 VM 实例控制台中的 SSH 链接，登录到前面步骤中创建的 Jenkins 主服务器，如图 5-83 所示。

2.  现在执行以下命令:

```
git clone https://github.com/dryice-devops/dmscript.git
```

图 5-84 显示了结果。

![img/492199_1_En_5_Fig84_HTML.jpg](img/492199_1_En_5_Fig84_HTML.jpg)

图 5-84

虚拟机实例仪表板

登录 Jenkins UI，点击新建物品选项，新建一个物品，如图 5-85 所示。

![img/492199_1_En_5_Fig85_HTML.jpg](img/492199_1_En_5_Fig85_HTML.jpg)

图 5-85

Jenkins 新项目选项

## 步骤 2: 创建 Jenkins 项目

单击 New Item 选项，我们将看到一个新页面，用于在 Jenkins 中创建项目。

输入一个名称，在本例中我们使用的是`tutorialProject`。选择 Freestyle 项目，点击 OK 按钮，创建 Jenkins 项目，如图 5-86 所示。

![img/492199_1_En_5_Fig86_HTML.jpg](img/492199_1_En_5_Fig86_HTML.jpg)

图 5-86

Jenkins 新项目

## 步骤 3: 配置 Jenkins 项目

在新建的 Jenkins 项目中点击 Configure 选项，设置 CI/CD 流程不同执行步骤的配置，如图 5-87 所示。

![img/492199_1_En_5_Fig87_HTML.jpg](img/492199_1_En_5_Fig87_HTML.jpg)

图 5-87

Jenkins 配置选项

## 步骤 4: 添加构建步骤

导航到 Build 选项卡，然后单击 Add Build Step。选择执行 Shell 选项，如图 5-88 所示。

![img/492199_1_En_5_Fig88_HTML.jpg](img/492199_1_En_5_Fig88_HTML.jpg)

图 5-88

Jenkins 添加构建步骤选项

## 步骤 5: 克隆代码仓库

选择执行 Shell 选项后，您将看到一个新的文本区域。添加下面的`gcloud`命令，这是我们通过添加 Google Cloud 插件在设置 Jenkins 时配置的。这将从谷歌云仓库中提取代码，如图 5-89 所示。

![img/492199_1_En_5_Fig89_HTML.jpg](img/492199_1_En_5_Fig89_HTML.jpg)

图 5-89

Jenkins 添加构建步骤

```
gcloud source repos clone jpetstore --project=learncicd-287805
```

## 步骤 6: 添加 Google Cloud 构建步骤

在同一个构建部分，再次点击添加构建步骤，选择执行 Google Cloud 构建选项，如图 5-90 所示。

![img/492199_1_En_5_Fig90_HTML.jpg](img/492199_1_En_5_Fig90_HTML.jpg)

图 5-90

Jenkins 添加构建步骤

## 步骤 7: 配置构建和打包

在这一步中，我们将设置构建和打包代码的过程，并将构建工件(本质上是一个. War 文件)上传到 Google 云存储(`tutorialstorage`)，这是我们在前面的步骤中创建的。这里需要的第一个设置是从下拉列表中选择我们在 Jenkins 中创建的 Google 凭据，如图 5-91 所示。

![img/492199_1_En_5_Fig91_HTML.jpg](img/492199_1_En_5_Fig91_HTML.jpg)

图 5-91

Jenkins 执行谷歌云构建

现在我们需要提供附加源信息。源下拉选择本地，路径选择`.`，如图 5-92 所示。

![img/492199_1_En_5_Fig92_HTML.jpg](img/492199_1_En_5_Fig92_HTML.jpg)

图 5-92

Jenkins 执行谷歌云构建

现在从下拉菜单中选择内联选项，并将下面的代码片段粘贴到文本框中(参见图 5-93 )。这个脚本是按顺序执行的，它首先使用 Maven(在`/workspace/jpetstore`目录中)构建代码，然后传递 Maven 参数，比如用于清理工作目录的`clean`。像`package`这样的其他参数将构建代码并创建一个工件，在我们的例子中，它是一个. WAR 文件。这里，`-DskipTests`参数用于忽略 Junit 测试用例。

![img/492199_1_En_5_Fig93_HTML.png](img/492199_1_En_5_Fig93_HTML.png)

图 5-93

部署脚本

工件选项定义了将包从`/workspace/jpetstore/target/jpetstore.war`复制到 Google 云存储的`tutorialstorage`桶所需的信息。

## 步骤 8: 定义 Google Deployment Manager

在这一步中，我们定义 Google Deployment Manager，它将创建 VM 实例和安装 Tomcat 8 的环境，并部署`jpetstore.war`文件来引导应用进程。在同一个构建部分下，单击 Add Build Step 并选择 Execute Shell，如前所示。执行如下命令，如图 5-94 所示。

![img/492199_1_En_5_Fig94_HTML.jpg](img/492199_1_En_5_Fig94_HTML.jpg)

图 5-94

部署脚本

```
gsutil acl ch -u AllUsers:R gs://tutorialstorage/jpetstore.war
/bin/sleep 10
cd /home/learngcptutorial/dmscript && gcloud deployment-manager deployments create myfirstdeployment --config=createVMConfig.yaml
```

`gsutil`命令(`gsutil acl ch -u AllUsers:R gs://tutorialstorage/jpetstore.war`)将向所有用户提供读取级别的权限，以便部署管理器可以从`tutorialstorage`桶下载`jpertstore.war`文件，并将其部署到 Tomcat 8 上。

这个更改目录命令(`cd /home/learngcptutorial/dmscript && gcloud deployment-manager deployments create myfirstdeployment --config=createVMConfig.yaml`)将遍历到`dmscript`目录，其中包含我们从 GitHub 克隆的部署管理器相关文件。最后，我们执行部署管理器命令来创建基础设施和应用部署。这个部署叫做`myfirstdeployment`。

部署管理器用来构建基础设施的脚本如下。这与我们在第二章中介绍的创建 Google 云计算引擎实例的 YAML 脚本相同。在此用例的上下文中，YAML 文件更新如下:

![img/492199_1_En_5_Fig97_HTML.png](img/492199_1_En_5_Fig97_HTML.png)

图 5-97

部署脚本

1.  我们在文件中添加了一个启动脚本部分。`Startup-script` 是必需的，用于在创建 GCP 虚拟机后执行一些任务，例如安装 Tomcat 8 并将可部署的构件 `jpetstore.war` 复制到 Tomcat 的 `/webapps` 目录以部署应用程序。添加到 YAML 文件中的代码片段如图 5-95 所示。

    ![img/492199_1_En_5_Fig95_HTML.png](img/492199_1_En_5_Fig95_HTML.png)

    图 5-95

    部署脚本

2.  我们需要为使用部署管理器创建的实例添加 Google `ServiceAccount` 的配置。它执行应用程序的安装和设置活动。在代码中，包含了 Google `ServiceAccount` 并为该活动提供了所需的角色。添加到 YAML 文件中的代码片段如图 5-96 所示。

    ![img/492199_1_En_5_Fig96_HTML.png](img/492199_1_En_5_Fig96_HTML.png)

    图 5-96

    部署脚本

3.  我们需要添加一个网络防火墙规则，以便提供对端口`8080`的访问，这是从互联网访问应用所必需的。添加到 YAML 文件中的代码片段如图 5-97 所示。

图 5-98 显示了部署管理器用来构建环境、安装所需软件和部署应用的完整 YAML 代码。

![img/492199_1_En_5_Fig98a_HTML.png](img/492199_1_En_5_Fig98a_HTML.png) ![img/492199_1_En_5_Fig98b_HTML.png](img/492199_1_En_5_Fig98b_HTML.png)

图 5-98

完成部署脚本

步骤 9:现在已经创建了管道任务，在这一步中，我们将执行它。导航到 Jenkins `tutorialProject`主页，点击菜单中的立即构建选项，如图 5-99 所示。

![img/492199_1_En_5_Fig99_HTML.jpg](img/492199_1_En_5_Fig99_HTML.jpg)

图 5-99

Jenkins 管理屏幕

构建的成功执行出现在项目的控制台输出中，如图 5-100 和 5-101 所示。

![img/492199_1_En_5_Fig101_HTML.jpg](img/492199_1_En_5_Fig101_HTML.jpg)

图 5-101

Jenkins 控制台输出

![img/492199_1_En_5_Fig100_HTML.jpg](img/492199_1_En_5_Fig100_HTML.jpg)

图 5-100

Jenkins 控制台输出

您可以使用以下步骤来验证管道任务的成功执行:

![img/492199_1_En_5_Fig102_HTML.jpg](img/492199_1_En_5_Fig102_HTML.jpg)

图 5-102

Google 控制台虚拟机实例

1.  导航到 GCP 控制台，验证 Google 计算引擎虚拟机已成功创建。参见图 5-102 ，显示`createfirstvm`已创建。

![img/492199_1_En_5_Fig103_HTML.jpg](img/492199_1_En_5_Fig103_HTML.jpg)

图 5-103

Tomcat 部署成功

1.  您可以通过使用`http://<GCP VM Public IP>:8080`打开 web URL(用您实际的实例公共 IP 替换`GCP VM public IP`)来确保 Tomcat 8 server 安装成功。输出信息参考参见图 5-103 。

![img/492199_1_En_5_Fig104_HTML.jpg](img/492199_1_En_5_Fig104_HTML.jpg)

图 5-104

JPetStore 应用已成功部署

1.  您还可以通过打开`http://<GCP VM Public IP>:8080/jpetstore/actions/Catalog.action` URL(用您实际的实例公共 IP 替换`GCP VM public IP`)来验证`JPetStore`应用是否成功部署在 Tomcat 服务器上。您可以在图 5-104 中看到输出。

## 摘要

在本章中，我们详细介绍了 Jenkins 的主要概念，并解释了如何使用 Jenkins 和 Google Cloud-native 服务定义管道。至此，我们到达了本书的结尾，在这里我们讨论了自动化、持续集成和持续部署领域中 Google Cloud 领域中最常用的工具和技术。