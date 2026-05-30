# 三、亚马逊网络服务（AWS）上的 DevOps

业界对 DevOps 有不同的定义，但所有这些定义大多指向相同的原则。AWS 对 DevOps 的定义如下:

> DevOps 是文化哲学、实践和工具的结合，它提高了组织高速交付应用和服务的能力:以比使用传统软件开发和基础设施管理流程的组织更快的速度发展和改进产品。

DevOps 概念的主要目标是改进软件开发生命周期。为了实现这一点，它引入了不同的方法、工具、过程等。

AWS 为 DevOps 的各个方面提供了丰富的工具，它还与第三方工具集成，为用户在 AWS 上实践 DevOps 提供了广泛的选择。在这一章中，我将介绍一些基本的 AWS 云概念，然后我们将探索 AWS 上用于实践 DevOps 的主要工具和技术。我将介绍这些服务，并演示如何在 AWS 管理控制台上开始使用这些服务。我们还将介绍一些与第三方工具的常见集成。

*   本章使用的所有示例代码均可在 [`https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_3`](https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_3) 找到。

## AWS 上的持续集成

持续集成的概念是让开发人员在源代码控制管理工具中定期合并代码，并频繁运行自动化测试。这允许您快速检测软件问题，从而提高软件交付的整体质量。

让我们在接下来的章节中探索 AWS 提供的不同的持续集成工具。

### AWS 代码提交

简而言之，`AWS CodeCommit` 是一个托管的私有 `git` 存储库服务。作为托管 AWS 服务，您不需要管理底层硬件或配置来支持托管私有 `git` 存储库，因此它是安全的和高度可伸缩的。作为一个 `git` 存储库，它支持标准的 `git` 功能，因此它可以与现有的基于 `git` 的工具一起工作，比如 `git cli`、GUI 客户端等。

#### 使用 AWS 代码提交的好处

使用 `AWS CodeCommit` 作为您的私有 `git` 存储库有很多好处；所有这些都可以归纳为以下五个要点:

1.  它具有高可用性和耐用性。

2.  数据受到保护和安全，静态和传输中的数据都经过加密。

3.  可以定义细粒度的访问控制。

4.  团队成员之间协作的便利性。

5.  与其他 AWS 自动化工具集成以扩展其功能。

#### 创建代码提交存储库

创建 `CodeCommit` 存储库有多种方式，例如通过 AWS 管理控制台、`AWS CLI`、`AWS SDKs` 等。；然而，我将展示开始使用 AWS 管理控制台界面的最简单方法。

首先登录 AWS 管理控制台，在搜索栏中搜索 `CodeCommit`，如图 3-1 所示。

![](img/516178_1_En_3_Fig1_HTML.jpg)

图 3-1

AWS 管理控制台上的 AWS 代码提交搜索

启动 `CodeCommit` 页面的另一个选项是从 AWS 管理控制台的**开发者工具**部分选择 `CodeCommit`，如图 3-2 所示。

![](img/516178_1_En_3_Fig2_HTML.jpg)

图 3-2

从开发人员工具部分选择 CodeCommit

启动 `CodeCommit` 网页后，创建一个引用图 3-3 的存储库。

![](img/516178_1_En_3_Fig3_HTML.png)

图 3-3

开始代码提交存储库创建

提供库名，可选描述，选择**创建**，如图 3-4 所示。

![](img/516178_1_En_3_Fig4_HTML.jpg)

图 3-4

创建代码提交存储库

创建存储库之后，下一步是连接到您的存储库并开始使用它，如图 3-5 所示。要进行连接，您需要使用现有的基于 `git` 的工具。

![](img/516178_1_En_3_Fig5_HTML.jpg)

图 3-5

连接到代码提交存储库

*   我们将在第六章中更详细地介绍代码提交连接。

### AWS 代码构建

`AWS CodeBuild` 是云上的托管构建服务器。它提供了一个计算环境来编译代码，运行测试和产品工件。`CodeBuild` 从源代码提供者处获取源代码，并执行 `YAML` 规范文件(通常称为 `Buildspec`)中定义的操作。对于源代码提供者，`CodeBuild` 目前支持亚马逊 `S3`、`AWS CodeCommit`、`GitHub`、`Bitbucket` 和 `GitHub Enterprise`。

#### 创建代码构建项目

从 AWS 管理控制台，在搜索栏中搜索 `CodeBuild`，如图 3-6 所示。

![](img/516178_1_En_3_Fig6_HTML.jpg)

图 3-6

AWS 管理控制台上的 AWS 代码构建搜索

*   `CodeBuild` 项目也可以从 `AWS CLI`、`AWS SDKs` 和其他基础设施作为代码工具创建。

您也可以在 AWS 管理控制台的**开发者工具**部分选择 `CodeBuild`，如图 3-2 所示。

在 `CodeBuild` 页面上，创建一个构建项目，如图 3-7 所示。

![](img/516178_1_En_3_Fig7_HTML.jpg)

图 3-7

开始创建代码构建项目

一个 `CodeBuild` 项目支持不同的源代码。将由 `CodeBuild` 编译或构建的源代码将存储在这个源代码库中。对于不需要源代码的构建，不需要配置源代码。这种构建的一个例子是当构建被配置为连接到外部位置以获取构建所需的资源时。

如图 3-8 所示，没有为我将要创建的项目配置任何源。

![](img/516178_1_En_3_Fig8_HTML.jpg)

图 3-8

正在配置代码生成项目的源代码

如前所述，`CodeBuild` 项目提供了一个使用容器映像执行构建操作的计算环境。您可以选择使用托管 AWS 代码构建映像或提供自定义 `docker` 映像。如图 3-9 所示，我将使用托管代码构建映像。

![](img/516178_1_En_3_Fig9_HTML.jpg)

图 3-9

代码构建项目计算环境

`CodeBuild` 项目需要生成规范。当使用项目的源代码提供者时，`YAML` 构建规范文件可以存储在代码存储库中，并且在项目中配置名称和位置，默认情况下 `CodeBuild` 将查找文件名 **buildspec.yaml** 。构建规范命令也可以直接提供给项目，如果项目没有配置任何源代码，这是特别需要的，我们正在创建的 `CodeBuild` 项目就是这种情况。

下面的清单显示了一个示例构建规范。定义的每个阶段按顺序执行，每个阶段中的命令也按顺序执行。

*   关于编写构建规范文件的更多信息可以在 [`https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html`](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html) 找到。

```yaml
version: 0.2
phases:
  install:
    commands:
      - echo Entered the install phase...
      - apt-get update -y
      - apt-get install -y maven
  pre_build:
    commands:
      - echo Entered the pre_build phase...
  build:
    commands:
      - echo Entered the build phase...
      - echo Build started on `date`
  post_build:
    commands:
      - echo Entered the post_build phase...
      - echo Build completed on `date`
```

复制此示例，并作为构建规范提供，如图 3-10 所示。

![](img/516178_1_En_3_Fig10_HTML.png)

图 3-10

代码构建构建规范

*   您可能需要切换到编辑器模式来查看页面，以输入构建规范。

将其余设置保留为默认设置，创建 `CodeBuild` 项目，如图 3-11 所示。图 3-11 中选中的 `CloudWatch` 日志选项确保构建日志流至 Amazon `CloudWatch` 以方便访问，并为进一步的日志处理打开大门。

![](img/516178_1_En_3_Fig11_HTML.png)

图 3-11

创建代码构建项目

### AWS 程式码人工因素

`AWS CodeArtifact` 是一个工件存储库，用于存储、发布和共享软件开发过程中使用的软件包。这是一项全面管理的服务；因此，不需要管理基础架构和许可证。

使用 AWS CodeArtifact，您可以发布私有包供开发人员使用，也可以将其配置为从公共工件存储库中获取。当配置为从公共工件库中获取时，使用 AWS CodeArtifact 的额外优势是定义访问控制和验证软件包的能力。它与常见的包管理器一起工作，如 Maven、Gradle、npm、yarn、twine、pip 和 NuGet。

## 创建代码工件存储库

让我们看看如何创建 AWS 代码工件库。我将在 AWS 管理控制台的**开发者工具**部分选择 `CodeArtifact`，如图 3-2 所示，然后开始创建库，如图 3-12 所示。

![](img/516178_1_En_3_Fig12_HTML.jpg)

图 3-12

开始创建 CodeArtifact 仓库

*   AWS CodeArtifact 也可以作为代码工具从 AWS CLI、AWS SDKs 和其他基础设施中创建。

您将看到如图 3-13 所示的页面，在这里您可以填写存储库名称。如果要配置该库连接上游公共库，也可以在这里配置上游库，如图 3-13 所示。

![](img/516178_1_En_3_Fig13_HTML.jpg)

图 3-13

提供存储库详细信息

CodeArtifact 中有一个域的概念。这是存储库的逻辑分组，每个 CodeArtifact 存储库必须是域的一部分。一个域也可以在另一个 AWS 帐户中，这使得在多帐户 AWS 环境中管理大量代码工件存储库变得容易。可以创建或选择一个域，如图 3-14 所示。

![](img/516178_1_En_3_Fig14_HTML.jpg)

图 3-14

创建存储库域

创建域后，下一步是检查和创建存储库，如图 3-15 所示。

![](img/516178_1_En_3_Fig15_HTML.jpg)

图 3-15

审查和创建 CodeArtifact 存储库

对于初始连接，会显示不同通用软件包管理器的连接说明，例如，创建后的 npm。

## AWS 上的连续交付

正如上一节所讨论的，持续集成涵盖了开发人员如何在源代码控制管理工具中定期合并代码，并运行频繁的自动化测试。连续交付通过部署代码变更而更进一步。代码变更可以被部署到开发和/或测试环境中，这确保您总是拥有一个已经被构建和测试的生产就绪的工件。

### AWS 代码部署

AWS CodeDeploy 是一项自动化软件部署服务。借助 CodeDeploy，您可以自动部署到在 Amazon Elastic Compute Cloud(Amazon EC2)实例、Amazon Elastic Container Service(Amazon ECS)、本地服务器和 AWS Lambda 功能上运行的应用。

要使用 CodeDeploy，您需要在一个 YAML 规范文件中定义应用应该如何部署，这个文件通常被称为 `appspec.yaml`；CodeDeploy 使用这个规范文件来完成应用部署。对于 Amazon EC2 和内部部署，CodeDeploy 代理必须安装在应用服务器上，以便 CodeDeploy 管理部署，但对于 Amazon ECS 和 AWS Lambda 等其他计算平台，CodeDeploy 代理不使用，因为它们是托管的 AWS 服务。

应用规范文件根据目标计算平台采用不同的形式，例如 Amazon EC2、AWS Lambda 等。让我们看看不同计算平台的规范文件示例。

*   清单 3-3 和 3-4 中的钩子部分只有在您运行带有 AWS Lambda 函数的验证脚本作为部署的一部分时才需要。在这些例子中，我引用的 AWS lambda 函数应该已经存在于具有 CodeDeploy 的同一个 AWS 帐户和 AWS 区域中。

清单 3-2 显示了部署到 Amazon EC2 或本地服务器的示例规范文件。

```
version: 0.0
os: linux
files:
  - source: Config/config.txt
    destination: /webapps/Config
  - source: source
    destination: /webapps/myApp
hooks:
  BeforeInstall:
    - location: Scripts/UnzipResourceBundle.sh
    - location: Scripts/UnzipDataBundle.sh
  AfterInstall:
    - location: Scripts/RunResourceTests.sh
      timeout: 180

  ApplicationStart:
    - location: Scripts/RunFunctionalTests.sh
      timeout: 3600
  ValidateService:
    - location: Scripts/MonitorService.sh
      timeout: 3600
      runas: codedeployuser
```

清单 3-3 显示了一个 AWS Lambda 功能部署的示例规范文件。

```
version: 0.0
Resources:
  - myLambdaFunction:
      Type: AWS::Lambda::Function
      Properties:
        Name: "myLambdaFunction"
        Alias: "myLambdaFunctionAlias"
        CurrentVersion: "1"
        TargetVersion: "2"
Hooks:
  - BeforeAllowTraffic: "ValidateBeforeTrafficShift"
  - AfterAllowTraffic: "ValidateAfterTrafficShift"
```

清单 3-4 显示了一个 AWS Lambda 功能部署的示例规范文件。

```
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: "arn:aws:ecs:us-east-1:111222333444:task-definition/my-task-definition-family-name:1"
        LoadBalancerInfo:
          ContainerName: "SampleApplicationName"
          ContainerPort: 80
Hooks:
  - BeforeInstall: "ValidateBeforeInstall"
  - AfterInstall: "ValidateAfterInstall"
  - AfterAllowTestTraffic: "ValidateAfterTestTraffic"
  - BeforeAllowTraffic: "ValidateBeforeProdTraffic"
  - AfterAllowTraffic: "ValidateAfterProdTraffic"
```

### AWS 代码管道

使用 AWS CodePipeline，您可以按照阶段和操作的顺序编排和自动化组成软件发布过程的所有步骤和操作。CodePipeline 集成了各种 AWS 服务和第三方工具，使您能够创建从源代码到部署的整个软件交付过程自动化的管道。

#### 使用 AWS 代码管道创建 CICD 管道

要开始创建管道，我将在 AWS 管理控制台的**开发者工具**部分选择**代码管道**，如图 3-2 所示，然后开始创建管道，如图 3-16 所示。

![](img/516178_1_En_3_Fig16_HTML.jpg)

图 3-16

开始创建管道

*   AWS 代码管道也可以通过 AWS CLI、AWS SDKs 和其他基础设施作为代码工具来创建。

因为管道将代表您执行操作，所以它需要一个 service IAM 角色来定义管道在 AWS 帐户中拥有的权限。在 AWS 管理控制台上创建管道时，可以为您创建所需的 IAM 角色，或者您可以选择现有的 IAM 角色，如图 3-17 所示。

![](img/516178_1_En_3_Fig17_HTML.jpg)

图 3-17

创建代码管道服务角色

现在，您开始定义管道的结构。管道的第一级是源级，它将定义应用源代码的存储位置。对于源代码阶段，AWS CodePipeline 支持亚马逊 ECR、AWS CodeCommit、亚马逊 S3 和第三方工具，如 Bitbucket 和 GitHub。在图 3-18 中，AWS CodeCommit 被配置为管道的源。

![](img/516178_1_En_3_Fig18_HTML.jpg)

图 3-18

将 AWS 代码提交配置为管道源阶段

*   此处提供的分支名称应该与 CodeCommit 存储库中的有效分支相匹配；否则管道将会失败。

接下来，我们配置一个构建阶段。对于构建阶段，CodePipeline 支持 AWS CodeBuild、CloudBees、Jenkins 和 TeamCity。图 3-19 显示了在构建阶段使用 AWS CodeBuild。

![](img/516178_1_En_3_Fig19_HTML.jpg)

图 3-19

将 AWS 代码构建配置为管道构建阶段

构建阶段之后是部署阶段。在部署阶段，从构建阶段检索构建的工件，然后进行部署。您可以有多个代表不同环境的部署阶段。

CodePipeline 集成了各种 AWS 服务和工具，以支持您的应用部署。

图 3-20 显示了在 AWS 管理控制台上创建部署阶段时支持的部署提供者。

![](img/516178_1_En_3_Fig20_HTML.jpg)

图 3-20

代码管道部署提供程序

虽然代码管道在初始创建期间至少需要两个阶段，但部署阶段不是必需的，可以在管道初始创建期间跳过。参见图 3-21 了解如何跳过部署阶段。

![](img/516178_1_En_3_Fig21_HTML.jpg)

图 3-21

跳过添加部署阶段

在配置完所有阶段并与所需工具集成之后，就可以创建管道了。如图 3-22 所示，您可以查看并创建管道。

![](img/516178_1_En_3_Fig22_HTML.jpg)

图 3-22

查看和创建管道

创建管道后，它将首次运行并执行所有已配置的阶段。如图 3-23 所示，配置了两个阶段(`Source` 和 `Build`)；管道从 AWS CodeCommit 获取源工件，并使用 AWS CodeBuild 构建它。

![](img/516178_1_En_3_Fig23_HTML.png)

图 3-23

成功的管道运行

## 基础设施作为代码

DevOps 的一个关键原则是部署自动化，但这个自动化概念不仅适用于应用，也适用于基础架构自动化。将基础架构定义为类似代码的应用，可以实现自动化的基础架构部署，从而大大减少部署时间，限制人为错误，并允许重用。通过将基础设施定义为代码，源代码控制也可以用于管理基础设施的生命周期。

我们将探讨 AWS 的基础设施即代码(IaC)产品，这将帮助您了解如何轻松地在 AWS 上自动配置资源。

### AWS 云阵

AWS CloudFormation 是一项允许您在模板中定义 AWS 资源的服务，该模板可以用 jSON 或 YAML 语言编写。在 CloudFormation 中，您定义您的目标架构和模板中所有不同组件的集成，然后创建一个堆栈来提供资源。

可以在 AWS 控制台上评估 AWS 云的形成，如图 3-24 所示。

![](img/516178_1_En_3_Fig24_HTML.jpg)

图 3-24

从 AWS 控制台访问 CloudFormation 服务

要创建 CloudFormation 堆栈，您必须有一个模板来定义您将供应的资源。CloudFormation 具有不同的部分和必须遵守的定义的剖析，以确保当使用模板创建堆栈时，CloudFormation 知道如何处理一个或多个资源的生命周期。

清单 3-5 中给出的模板显示了启用版本控制的 S3 存储桶的定义。此外，S3 存储桶的名称是在运行时动态生成的，它由 AWS 帐号和将在其中创建堆栈的 AWS 区域组成，然后存储桶名称作为 CloudFormation 堆栈的输出进行传递。

```
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Sample S3 Bucket with Versioning Enabled'
Resources:
  S3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub ${AWS::AccountId}-${AWS::Region}-bucket
      VersioningConfiguration:
        Status: Enabled
    DeletionPolicy: Retain
Outputs:
  BucketName:
    Value: !Ref S3Bucket
    Description: S3 Bucket Name
```

清单 3-5 CloudFormation 模板

从搜索栏或 AWS 管理控制台主页访问 CloudFormation 控制台后，要从定义的模板创建 CloudFormation 堆栈，请选择创建堆栈选项，如图 3-25 所示。

![](img/516178_1_En_3_Fig25_HTML.jpg)

图 3-25

创建云形成堆栈

*   AWS CloudFormation 堆栈也可以通过 AWS CLI、AWS SDKs 和其他基础设施作为代码工具来创建。

*   图 3-25 显示了在账户和区域中没有现有的云形成堆栈的情况。如果存在现有的 CloudFormation 堆栈，它们将被列出，但“创建堆栈”按钮仍将被启用。

*   当创建堆栈动作为您提供堆栈创建选项来创建新的或现有的资源时，选择创建新的资源

这将启动创建工作流，第一步是提供您想要启动的模板。图 3-26 显示了如何上传已经创作的模板。

![](img/516178_1_En_3_Fig26_HTML.jpg)

图 3-26

提供云形成模板

*   清单 3-5 中显示的模板保存在一个名为 `s3.yaml` 的文件中，用于创建堆栈。

在提供这个模板并选择下一个之后，CloudFormation 处理模板并解析错误和无效条目。一旦模板被验证，你就可以配置栈名和参数(如果有的话)，如图 3-27 所示。

![](img/516178_1_En_3_Fig27_HTML.jpg)

图 3-27

配置堆栈详细信息

理想情况下，下一步也是最后一步是创建堆栈。然而，在 CloudFormation 中有一个称为变更集的概念，它允许您可视化和检查将对 CloudFormation 堆栈中的资源进行的变更，即，将被添加、删除或只是修改的资源。图 3-28 显示了继续创建堆栈或创建变更集的选择。

![](img/516178_1_En_3_Fig28_HTML.jpg)

图 3-28

创建变更集

如果你只是选择创建堆栈，CloudFormation 就会开始创建你的资源。如果您选择创建变更集，则在创建变更集之前，将需要其他配置，如变更集名称。图 3-29 显示了使用变更集配置的默认值。

![](img/516178_1_En_3_Fig29_HTML.jpg)

图 3-29

配置变更集

更改集将允许您查看将要进行的配置更改的详细信息。图 3-30 显示只添加一个资源，一个 S3 存储桶。这是因为这是一个初始的栈创建，而清单 3-5 中的云形成模板只定义了一个 S3 资源。

![](img/516178_1_En_3_Fig30_HTML.png)

图 3-30

用于堆栈创建的更改集

如果您对更改不满意，您可以删除更改集，并且不会发生任何操作。当执行变更集时，资源创建或更新开始。图 3-31 显示了根据图 3-30 中执行的变更集创建的云形成堆栈。

![](img/516178_1_En_3_Fig31_HTML.png)

图 3-31

堆栈创建完成

### AWS 云开发套件(CDK)

CDK 是一个作为代码框架的开源基础设施，允许您用熟悉的编程语言(如 TypeScript、JavaScript、Python、Java 和 C#)定义 AWS 资源。这使得开发人员更容易将基础设施供应集成到现有的软件开发生命周期中。

当在 CDK 定义和部署基础设施时，CDK 使用 CloudFormation 来部署资源，因此它负责将 CDK 脚本转换为相应的 CloudFormation 模板来部署资源。

#### 自动气象站 CDK 安装

AWS CDK 工具包可以与节点程序包管理器(npm)一起安装。清单 3-6 显示了 AWS CDK 工具包的安装示例。

*   如果您的工作站上没有安装 npm，请参见 [`https://docs.npmjs.com/downloading-and-installing-node-js-and-npm`](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) 了解如何安装。

```
$ sudo npm install -g aws-cdk
/usr/bin/cdk -> /usr/lib/node_modules/aws-cdk/bin/cdk

> aws-sdk@2.932.0 postinstall /usr/lib/node_modules/aws-cdk/node_modules/aws-sdk
> node scripts/check-node-version.js

+ aws-cdk@1.110.0
added 181 packages from 216 contributors in 8.404s

Listing 3-6 AWS CDK toolkit installation
```

安装 CDK 之后，您可以使用命令`cdk --version`检查 CDK 版本来测试安装。

*   根据安装时间的不同，版本可能有所不同。

#### 与 CDK 一起部署基础设施

正确安装 CDK 后，您可以开始用任何受支持的 CDK 语言创建您的基础设施。在清单 3-7 中，我展示了如何用 Python 初始化一个 CDK 应用和一个输出片段。

```
$ mkdir hello-cdk
$ cd hello-cdk
$ cdk init app --language python
Applying project template app for python

# Welcome to your CDK Python project!

This is a blank project for Python development with CDK.

The `cdk.json` file tells the CDK Toolkit how to execute your app.

This project is set up like a standard Python project. The initialization process also creates a virtualenv within this project, stored under the `.venv` directory. To create the virtualenv it assumes that there is a `python3` (or `python` for Windows) executable in your path with access to the `venv` package. If for any reason the automatic creation of the virtualenv fails, you can create the virtualenv manually.

To manually create a virtualenv on MacOS and Linux:

$ python3 -m venv .venv

Listing 3-7 Initialize CDK Application
```

当一个 Python CDK 项目被初始化时，它会创建一个 Python 虚拟环境，如清单 3-7 所示。它还会创建一个`requirement.txt`文件，您可以在其中定义应用依赖关系。我将激活 Python 虚拟环境并安装依赖项，如清单 3-8 所示。

```
$ source .venv/bin/activate
(.venv) $ python -m pip install -r requirements.txt

Listing 3-8 Installing CDK project dependencies
```

在 CDK，基础设施是以堆栈的形式定义的，一个 CDK 应用必须至少包含一个堆栈，才能部署资源。当 CDK 将其脚本转换为 CloudFormation 时，它会为每个 CDK 堆栈创建一个 CloudFormation 堆栈。

当我初始化 CDK 应用时，创建了一个示例栈`HelloCdkStack`，你可以通过运行命令`cdk ls`来查看 CDK 栈的列表，如清单 3-9 所示。

```
(.venv) $ cdk ls
HelloCdkStack

Listing 3-9 CDK Stack List
```

对于部署资源的 CDK，您必须用选择的编程语言定义这些资源。到目前为止，初始化的 CDK 应用没有做任何事情，因为没有定义任何资源。我将向您展示如何通过在以下步骤中创建 S3 时段来定义资源。

首先，清单 3-10 展示了如何从 AWS 构造库中安装亚马逊 S3 CDK 包。必须首先安装将要创建的每个 AWS 资源的 CDK 包。安装 CDK 不会安装资源级软件包；这些必须单独安装。

```
(.venv) $ pip install aws-cdk.aws-s3

Listing 3-10 Installing Amazon S3 Package
```

安装完所有必需的包后，您可以开始在代码中定义资源及其属性。清单 3-11 显示了 CDK 堆栈中 S3 资源的定义。

*   由于清单 3-7 中 CDK 应用被命名为`hello-cdk`，定义堆栈的 Python 文件位置将是`hello_cdk/hello_cdk_stack.py`

```python
#hello_cdk/hello_cdk_stack.py

from aws_cdk import core as cdk
from aws_cdk import aws_s3 as s3

class HelloCdkStack(cdk.Stack):

    def __init__(self, scope: cdk.Construct, construct_id: str, **kwargs) -> None:
        super().__init__(scope, construct_id, **kwargs)

        bucket = s3.Bucket(self, "MyFirstBucket",
            versioned=True,)

Listing 3-11 Amazon S3 CDK stack
```

在 CDK 定义资源后，应用就可以部署了。在部署之前，您可以合成并查看为定义的 CDK 资源生成的 CloudFormation 模板，如清单 3-12 所示。

```
(.venv) $ cdk synth
Resources:
  MyFirstBucketB8884501:
    Type: AWS::S3::Bucket
    Properties:
      VersioningConfiguration:
        Status: Enabled
    UpdateReplacePolicy: Retain
    DeletionPolicy: Retain
    Metadata:
      aws:cdk:path: HelloCdkStack/MyFirstBucket/Resource

Listing 3-12 CDK synth output snippet
```

对于部署 CDK 应用，命令是`cdk deploy`。示例部署见清单 3-13。

```
(.venv) $ cdk deploy
HelloCdkStack: deploying...
HelloCdkStack: creating CloudFormation changeset...

 ✅  HelloCdkStack

Stack ARN:
arn:aws:cloudformation:us-east-1:xxxxxxxxxxxx:stack/HelloCdkStack/36fb9a60-d6dc-11eb-8377-0ab7c9206afb

Listing 3-13 CDK app deployment
```

当部署 CDK 应用时，它会创建一个 CloudFormation 堆栈，该堆栈也可以在 AWS 管理控制台上访问，如图 3-32 所示。

![](img/516178_1_En_3_Fig32_HTML.png)

图 3-32 已部署的 CDK 应用的云结构堆栈

CDK CLI 也可用于删除已部署的资源。当`cdk`应用被删除时，底层的 CloudFormation 栈也被删除。清单 3-14 显示了在清单 3-13 中创建的单个 CDK 堆栈的删除。

```
(.venv) $ cdk destroy
Are you sure you want to delete: HelloCdkStack (y/n)? y
HelloCdkStack: destroying...

 ✅  HelloCdkStack: destroyed

Listing 3-14 Deleting CDK app
```

## 监控和记录

监控是 DevOps 的重要组成部分。了解已部署应用的性能并记录应用活动，可以让您主动识别问题和模式，从而进一步提高软件质量。

让我们从 AWS CloudWatch 开始，探索可以帮助您满足应用中的日志记录和监控需求的 AWS 产品。

### 亚马逊云观测

Amazon CloudWatch 是用于监控和记录应用性能和活动的 AWS 产品。由于监控和日志记录有不同的组件，CloudWatch 根据功能分为不同的子服务。图 3-33 显示了 CloudWatch 控制台。左窗格中显示了 CloudWatch 的不同产品。

![](img/516178_1_En_3_Fig33_HTML.png)

图 3-33 AWS 云观察服务控制台

让我们探讨一下 AWS CloudWatch 的一些常见用例。

## 云观察指标

大多数 AWS 服务原生地将指标数据发布到 CloudWatch 指标。当您创建一个与 CloudWatch 本机集成的 AWS 资源时，无需额外的操作，您就可以查看该资源的指标以监视该资源的不同方面。AWS 为每种资源类型提供了现成的指标支持；但是，您也可以发布自定义指标来监控 CloudWatch 本身不支持的组件。

*   参见 [`https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html`](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html) 了解更多关于发布自定义指标到 CloudWatch 的信息。

可以在 AWS 控制台的图表中查看发布的指标，如图 3-34 所示。

![](img/516178_1_En_3_Fig34_HTML.png)

图 3-34 可用的 CloudWatch 指标

## CloudWatch 日志

这是 AWS CloudWatch 的日志聚合功能。存储在 AWS CloudWatch 中的日志可以来自运行在内部或云上的应用。一些 AWS 服务与 CloudWatch 日志进行了本机集成，并在那里存储它们的日志，几乎不需要额外配置。这种服务的例子是无服务器产品，如 AWS Lambda，这是一种允许您在云上执行代码而无需提供资源的服务，以及 AWS CodeBuild，它提供了一个编译代码、运行测试和产品工件的计算环境。

CloudWatch Logs 还有一个功能 `CloudWatch Logs Insights`，可以让您轻松查询和分析您的日志数据，以快速响应运营问题。

## CloudWatch 警报

根据 CloudWatch 中的指标数据，您可以基于该数据创建警报，以便在达到特定阈值时执行操作。例如，您可以创建一个 CloudWatch 警报，以便在 CPU 利用率指标超过阈值时执行扩展操作。可以从 CloudWatch 日志数据事件中创建指标，因此这也提供了基于存储在 CloudWatch 日志中的应用日志中的事件来配置警报的能力。

## AWS 云跟踪

您通过 AWS 控制台、CLI 或 SDK 工具在 AWS 上执行的所有活动都是由 AWS CloudTrail 监控和记录的 API 调用。CloudTrail 日志存储在亚马逊 S3 桶中。CloudTrail 存储的信息提供了 AWS 帐户中活动的审计跟踪，这使得审计用户的操作或代表用户执行操作的 AWS 服务变得更加容易。

## 摘要

在这一章中，我谈到了针对持续集成、持续交付、基础设施即代码和监控的不同 AWS DevOps 产品。我们探讨了基本细节、它们的用例，并在 AWS 管理控制台上演示了这些资源的示例供应。

在下一章，我们将详细介绍在 AWS 上配置 macOS 服务器，这将为在 AWS 上本地开发 iOS 提供基础。