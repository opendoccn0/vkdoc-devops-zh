# 第 3 章 用于持续集成的 AWS 服务

在上一章中，我们回顾了 DevOps 和 AWS 的概念。在本章中，我将介绍 DevOps 持续集成，特别是以下核心主题：

- 什么是持续集成？
- 持续集成的概念
- 用于 CI 的亚马逊 AWS 服务
- 这些 CI 服务的示例

通过采用 DevOps 方法，AWS 提供了可配置的服务，使企业能够更快速、更可靠地创建和交付产品。

这些服务使得配置和管理基础设施、部署应用程序代码、自动化软件发布流程以及监控您的应用程序和基础设施的性能变得更加容易。

您可以使用不同的方法部署 AWS 资源；其中一种方法是我们之前讨论过的基础设施即代码（`IaC`）。其他方法包括 `Terraform`、`CloudFormation` 和 AWS Cloud Development Kit，这些工具有助于公司跟踪资源。

`AWS CodeBuild`、`AWS CodeDeploy`、`AWS CodePipeline` 和 `AWS CodeCommit` 是一些有助于持续部署的服务，我们将在本章中逐一介绍。

## 持续集成与持续部署

持续集成（`CI`）和持续交付（`CD`），通常合称为 `CI/CD`，是应用程序开发团队用于更频繁、更可靠地交付代码变更的一套文化、操作原则和实践。

对于 DevOps 团队来说，`CI/CD` 是一种最佳实践。在敏捷方法中，它也是一种最佳实践。`CI/CD` 通过自动化集成和交付，使软件开发团队能够专注于满足业务需求，同时保持代码质量和安全性。

持续集成开发者会尽可能频繁地将他们的修改合并回主分支。通过构建构建并对其运行自动化测试来验证开发者的修改。如果您等到发布日才将更改合并到发布分支，就会避免集成问题。

当新的提交被合并到主分支时，持续集成专注于测试自动化，以确保应用不会出问题。

这被认为是一套编程方法论和技术集，它定期鼓励开发团队将小的代码变更提交到 `Git` 仓库。由于大多数现代应用程序包括在各种平台和工具上编写代码，团队需要一种标准化的方法来集成和验证更改。持续集成允许开发者高效地构建、打包和测试他们的应用程序。

当拥有一致的集成流程时，开发者更有可能更频繁地提交代码更改，从而带来更好的协作和代码质量。

持续交付是持续集成的延伸。它在构建步骤之后立即将所有代码更改发布到测试/生产环境，这意味着您拥有自动化的发布流程和自动化测试。您只需按一下按钮，就可以随时部署您的应用程序。

原则上，持续交付允许您根据公司的需要按天、按周、每两周或按月发布。假设您真的想获得持续交付的好处。

在这种情况下，您应该尽快部署到生产环境，以确保发布小的批次代码，这样在出现问题时更容易调试。

特定于环境的参数必须与每次交付打包在一起，这些参数使用 `CI/CD` 技术存储。之后，`CI/CD` 自动化会执行任何必要的服务调用，以重启 Web 服务器、数据库和其他需要重启的服务。部署后，它还可能运行其他任务。

`CI/CD` 需要*持续测试*，因为目标是产生高质量的代码和应用程序。在 `CI/CD` 管道中，持续测试期间会运行自动化回归测试、性能测试和其他测试。



### CI/CD 与 DevOps

每种 DevOps 方法都建立在持续性的基础之上。持续集成、持续交付和持续部署都是 DevOps 流程的一部分。让我们在图 3-1 中仔细看看每一步，该图简要展示了每个环节的应用阶段以及将其纳入软件开发流程的优势。

![](img/527969_1_En_3_Fig1_HTML.jpg)

这张 CI/CD 组件图表包含了编码、构建、集成、测试、发布、部署和运维等阶段。敏捷方法应用于从编码到构建的阶段，持续集成应用于直到测试的阶段，持续交付应用于直到发布的阶段，持续部署应用于直到部署的阶段，而 DevOps 则应用于直到运维的阶段。

**图 3-1**  
CI/CD 全景图

CI/CD 的一个好处是能够实现自动化。例如，如果应用了 CI/CD，则无需中断生产环境进行发布；因此，你可以快速构建。每次更改都会自动触发部署管道。由于你部署的是小批量的更改，因此发布风险更低，出现问题时也更容易纠正；此外，客户能持续看到变化，质量每日而非每月、每季度或每年都在提升。

每个流程都有特定的要求。要在公司中实施持续集成，你需要满足以下条件：

-   团队必须为每个新增功能、增强功能或错误修复构建自动化测试。
-   你需要一个持续集成服务器来监控主存储库，并在每次新提交时执行测试。
-   开发人员应尽可能频繁地集成修改，至少每天一次。

满足这些要求将为公司带来以下好处：

-   由于自动化测试能及早发现回归问题，提交到生产环境的问题会更少。
-   发布变得简单，因为所有集成难题都在早期得到了解决。
-   当开发人员破坏了构建时，他们会收到警告，并能在转向其他任务之前专注于修复它，从而减少了上下文切换。
-   测试成本显著降低，因为你的 CI 服务器可以在几秒钟内执行数百项测试。
-   QA 团队将能花更少的时间测试代码，而将更多时间用于提升质量文化和代码本身。

接下来，在实施持续交付之前，你需要解决以下问题：

-   持续集成需要坚实的基础，并且你的测试套件必须覆盖足够的代码量。
-   需要自动化的部署。虽然触发器仍然是手动的，但部署后不应再需要人工干预。
-   你的团队无疑需要功能开关（feature flags），以确保未完成的功能不会影响生产环境中的用户。

满足这些要求并实施持续交付将带来以下好处：

-   消除了软件部署的难度。你的团队无需再花费数天时间准备发布。
-   你可以更频繁地发布代码。
-   开发团队的压力将更小，尤其是在处理小改动时。

最后，在实施持续部署之前，你需要考虑以下要素：

-   环境应作为最佳实践来实施，以避免许多问题；如果日后未能做到这一点，可能会影响本应简化基础设施的自动化质量。
-   文档、文档、再文档：它必须与部署计划保持同步更新。
-   定义每次发布的流程以及应进行的更改，例如功能开关、错误标记等。

通过满足所有这些需求，就无需中断生产环境进行发布，并且每次修改都会自动启动部署管道。

这意味着你可以快速构建。安装和维护持续集成服务器是典型的持续集成成本。但通过使用云服务，你可以显著降低采用这些实践的成本，我们将在本章中讨论这一点。

例如，`Jenkins` 用户会在 `Jenkinsfiles` 中建立他们的管道，其中说明了构建、测试和部署等多个步骤。该文件声明了环境变量、选择、证书、凭证以及其他因素，这些因素随后在各个阶段中被引用。错误情况和警报在 `post` 部分中处理。

构建、测试和部署是典型持续交付管道的三个步骤。在不同阶段，可能包含以下活动：

-   你可以从版本控制克隆代码后执行构建。
-   你可以使用阶段门控（stage gates）在需要时自动执行所需的和支持性审批。
-   所有必要的基础设施任务都通过代码自动化，以搭建或拆除云基础设施。
-   你可以让代码在所需环境中运行（暂存、QA、生产）。
-   根据环境管理和定制环境变量。
-   应用程序的组件被推送到其相关服务。
-   根据基础设施方面更新配置。

在下一节中，我们将探讨涵盖 CI/CD 的云服务；具体来说，我们将重点讨论 Amazon Web Services，即你需要使用哪些服务以及如何配置它们以满足公司需求。

**注意**  
如果你已经拥有 AWS 账户，你会发现我在这本书中介绍的项目更容易上手。有关注册 AWS 账户的更多信息，请访问 [`docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-sign-up-for-aws.html`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-sign-up-for-aws.html)。

## 持续集成

我之前提到过 CI，这是一种软件开发方法，开发人员定期将代码更改合并到共享存储库中，然后运行自动化构建和测试。CI 缩短了检测和修复缺陷的时间，提高了软件质量，并批准和部署新的软件升级。

AWS 提供了以下三种与 CI 相关的服务。



### AWS CodeCommit

AWS CodeCommit（图 3-2）是一项托管式源代码控制服务，可托管私有 Git 仓库，且安全可靠、高度可扩展。`CodeCommit` 无需您自行运行源代码控制系统，也无需提供或扩展硬件，更无需安装、设置或运行任何软件。`CodeCommit` 可用于存储从代码到二进制文件的所有内容，并支持 Git 的所有基本功能，使其能够与您当前基于 Git 的工具协同工作。您的团队还可以使用 `CodeCommit` 的在线编码工具来读取、修改项目并进行协作。

![](img/527969_1_En_3_Fig2_HTML.png)

一个代码提交页面的截图，列出了开发者工具中 Code Commit 下的可用仓库。右侧面板显示名称为 test、描述、最后修改时间和克隆 URL 等信息，顶部的“创建仓库”按钮被高亮显示。

**图 3-2** AWS CodeCommit

`AWS CodeCommit` 具有多项优势。

- 您可以使用 `HTTPS` 或 `SSH` 将文件发送至 `AWS CodeCommit` 或从中获取文件。您的仓库通过 `AWS Key Management Service (AWS KMS)` 使用特定于客户的密钥实现自动静态加密。
- `CodeCommit` 使用 `AWS 访问控制 AWS Identity and Access Management (IAM)` 来管理和监控谁有权访问您的数据，以及他们访问的方式、时间和地点。`CodeCommit` 现在使用 `AWS CloudTrail` 和 `Amazon CloudWatch` 帮助您跟踪仓库活动。
- `AWS CodeCommit` 将您的仓库保存在 `Amazon Simple Storage Service (Amazon S3)` 和 `Amazon DynamoDB` 中，以实现高可用性和持久性。您的受保护数据会存储在多个位置以实现冗余。得益于这种设计，您仓库中的数据将具有更高的可用性和持久性。
- 现在，当您的仓库中发生任何事件时，您都可以收到通知。通知将使用 `Amazon Simple Notification Service (Amazon SNS)` 发送。每条通知都会提供一条状态消息以及一个指向导致该通知产生的资源的链接。您还可以使用 `AWS CodeCommit` 仓库触发器发送警报、生成 `HTTP` Webhook 以及调用 `AWS Lambda` 函数来响应您选择的仓库事件。
- `AWS CodeCommit` 是一个协作式软件开发平台。您可以提交、分支和合并代码，从而跟踪团队中的项目。`CodeCommit` 现在支持拉取请求，这提供了一种请求代码审查以及与协作者讨论代码的方法。

### 在 AWS 上创建 CodeCommit 仓库

您可以使用 `AWS CodeCommit` GUI 或 `AWS Command Line (AWS CLI)` 创建新的 `CodeCommit` 仓库。创建仓库后，您可以为其添加标签。

让我们先从 GUI 选项开始。

#### 创建仓库（控制台）

要使用 GUI 创建 `CodeCommit` 仓库，需要遵循以下步骤：

![](img/527969_1_En_3_Fig3_HTML.png)

一个 AWS 服务页面的截图，其搜索了 commit，结果中包含了高亮显示的 Code Commit 和 Amazon Code Guru。

**图 3-3** 从 AWS 门户选择 `CodeCommit`

1.  从 AWS 门户中，搜索 AWS `CodeCommit`；为您的操作选择正确的区域至关重要（图 3-3）。

![](img/527969_1_En_3_Fig4_HTML.png)

一个开发者工具 Code Commit 页面的截图。左侧面板的“源代码”下有一个箭头指向“仓库”选项。屏幕右侧显示仓库信息，顶部的“创建仓库”按钮被高亮显示。

**图 3-4** 创建 `CodeCommit` 仓库

1.  从该页面选择创建仓库，如图 3-4 所示。

![](img/527969_1_En_3_Fig5_HTML.jpg)

一个“创建仓库”页面的截图，包含仓库名称（test repo）、描述（This is for a complete guide for AWS DevOps）以及一个带有键值对的标签字段。描述输入框和底部的“创建”按钮被高亮显示。

**图 3-5** 选择仓库名称

1.  在“创建仓库”对话框（图 3-5）中，在“仓库名称”字段中为仓库指定一个名称。

    描述是可选的，但我通常倾向于写一些内容来解释这个仓库的用途以及它属于哪个项目，特别是当您有多个仓库时；对于提高 AWS 管理效率来说，标签至关重要。完成后，单击“创建”。

> **注意**
> 命名仓库时大小写很重要。您的 AWS 账户中的仓库名称在 AWS 区域中必须是唯一的。



### 创建仓库（AWS CLI）

使用 AWS CLI 的第一步是配置命令行工具，以便能够连接到 AWS 门户并部署内容，下面我们快速介绍一下这个过程。

![](img/527969_1_En_3_Fig6_HTML.jpg)

*IAM 页面截图，左侧窗格中高亮显示了“仪表盘”选项卡。右侧的 IAM 仪表盘屏幕包含详细信息，例如安全建议（含 IAM 资源）以及新增功能。资源包括用户组、用户、角色、策略和身份提供商。*

**图 3-6** — IAM 页面

1. 登录后，在 AWS 管理控制台中打开 IAM 控制台（图 3-6）。

![](img/527969_1_En_3_Fig7_HTML.png)

*登录凭证页面截图，顶部圈出了“安全凭证”选项卡，其中包含摘要、控制台密码、已分配的 MFA 设备和签名证书。底部“访问密钥”区域圈出了“创建访问密钥”按钮。*

**图 3-7** — 创建访问密钥和秘密密钥

1. 创建用户并为其分配适当的权限后，选择该用户。新屏幕将如图 3-7 所示；选择“安全凭证”，然后点击“创建访问密钥”。
2. 选择“显示”以查看新的访问密钥对。此对话框关闭后，您将无法再访问秘密密钥。您的凭证将如下所示。
   - *访问密钥 ID*：`AKIOMKOUSMP7COURSE`
   - *秘密访问密钥*：`kdasdasm9nmasdc/lkCOURSEKEY`
3. *可选*：选择 `Download.csv` 文件以获取密钥对。将密钥存放在安全位置。此对话框关闭后，您将无法再访问秘密密钥。

现在您已拥有访问密钥和秘密密钥，但在继续之前，我们还需要了解 AWS CLI 的安装过程。我倾向于使用 v2 版本而非 v1。

使用最新的 Amazon 命令行界面（CLI）版本时，所有时间戳响应值均以 ISO 8601 格式返回。在 Amazon CLI 的第一个版本中，命令以 HTTP API 响应提供的任何格式返回时间戳值。不同服务的格式可能有所不同。

要安装 AWS CLI，您可以查阅 AWS 文档 [`docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html`](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)。

在您的机器上安装该工具后，即可进行配置；使用以下代码片段即可轻松完成：

```
$ aws configure
AWS Access Key ID [None]: AKIOMKOUSMP7COURSE
AWS Secret Access Key [None]: kdasdasm9nmasdc/lkCOURSEKEY
Default region name [None]: eu-west-1
Default output format [None]: json
```

作为 DevOps 团队成员，您需要了解 AWS CLI，并且强烈建议使用它而非 GUI，因为 GUI 存在一些限制；必须指出，这是配置 CLI 的直接方式。

根据经验，CLI 设置可能比 GUI 配置快得多。用户只需几条简单的指令，即可设置网络的入站和出站连接以及任何必要的路由协议和访问控制。使用图形用户界面访问这些功能则需要多次点击并搜索相应的菜单和面板。

例如，假设 AWS 组织下有多个账户（这是 Amazon AWS 的一项服务，允许公司拥有各种账户，如 Prod、Dev 和 QA），在这种情况下，您使用 AWS SSO 可能是最简单的途径。

配置 AWS CLI 后，您可以运行命令来创建仓库，但首先需要考虑一些要素。

- 使用 `--repository-name` 选项选择一个能够区分 CodeCommit 仓库与其他仓库的名称；此名称在所有 AWS 服务中必须唯一。
- `--repository-description` 属性是可选的，允许您添加注释或解释该仓库的用途。
- 另一个可选属性是 `--tags`，它允许您添加标签和键值。

用于创建代码提交仓库的命令如下所示：

```
aws codecommit create-repository --repository-name test-repo --repository-description "first repo for AWS DevOps" --tags Team=DevOps
```

如果命令成功运行，没有出现任何问题，输出将包含以下信息：

```
{
    "repositoryMetadata": {
        "repositoryName": "test-repo",
        "cloneUrlSsh": "ssh://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo",
        "lastModifiedDate": 1336081622.594,
        "repositoryDescription": "first repo for AWS DevOps",
        "cloneUrlHttp": "https://it-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo",
        "creationDate": 1336081622.59,
        "repositoryId": "d897513-c95w-1002-aaef-799cBook",
        "Arn": "arn:aws:codecommit:eu-west-1:111111111111:test-repo",
        "accountId": "111111111111"
    }
}
```

使用 AWS CLI 时最常见的情况之一是 DevOps 团队成员忘记了仓库名称或 ID。要使用 CLI 检索它们，请按照以下步骤操作：

1. 要查看所有 CodeCommit 仓库的列表，请运行以下命令；您可以使用 `--sort-by` 或 `--order`：

```
aws codecommit list-repositories
```

输出将格式化为 JSON，如下所示。

2. 如果您需要关于单个 CodeCommit 仓库的更多信息，请使用以下命令：

```
aws codecommit get-repository --repository-name test-repo
```

输出为 JSON 格式，与之前仓库相关的输出类似。

3. 要获取多个 CodeCommit 仓库的信息，请使用以下命令：

```
aws codecommit batch-get-repositories --repository-names test-repo book-repo
```

如果成功，该命令会生成一个包含以下信息的 JSON：无法定位的 CodeCommit 仓库以及可找到的 CodeCommit 仓库，信息包括仓库名称、仓库描述、仓库唯一 ID 和账户 ID。

当您首次连接到 CodeCommit 仓库时，通常会将仓库的内容克隆到本地工作站。您可以直接从 CodeCommit 控制台在仓库中添加和修改文件。如果您已有本地仓库，也可以将 CodeCommit 仓库添加为远程仓库。本节介绍如何连接到 CodeCommit 仓库。

在连接到 CodeCommit 之前，需要满足以下先决条件：

- 您必须在本地计算机上安装必要的软件（如 Git）并进行设置，以便能够连接到 CodeCommit。您可以在此处完成操作：[`git-scm.com/book/en/v2/Getting-Started-Installing-Git`](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)。
- 您需要目标连接的 CodeCommit 仓库的克隆 URL。要获取可用仓库的信息，可以使用 AWS CodeCommit GUI、AWS CLI 或来自已关联到 CodeCommit 仓库的本地仓库的 Git。

设置好 Git 后，需要配置用户以使用 CodeCommit；从 IAM 中选择用户名，然后在用户名下选择“安全凭证”；请查看图 3-8 和图 3-9，两者均展示了如何配置所需的用户访问权限。

![](img/527969_1_En_3_Fig8_HTML.png)


好的，作为一名高级文档工程师和翻译员，我将严格遵守您提供的注意事项和示例格式，为您精确地翻译以下内容。


### AWS CodeCommit 配置指南

安全凭证选项卡下的登录凭证页面截图，包含摘要、控制台密码、分配的 MFA 设备和签名证书等详细信息。页面底部圈出了用于 AWS CodeCommit 的 HTTPS Git 凭证，位于上传 SSH 公钥下方。

**图 3-8**  
IAM 用户信息

![](img/527969_1_En_3_Fig9_HTML.png)

AWS CodeCommit 的 SSH 密钥页面截图，包含一个上传 SSH 公钥表格，表头为密钥 ID、上传时间和状态。下方是用于 AWS CodeCommit 的 HTTPS Git 凭证部分，包含一个生成凭证按钮。

**图 3-9**  
IAM CodeCommit 配置

复制 IAM 为您生成的用户名和密码：通过显示、复制并粘贴此信息到本地计算机的安全文件中，或选择“下载凭证”将其下载为 `download.csv` 文件。连接到 CodeCommit 需要此信息。

现在，您有两种连接选项：

1. 通过克隆仓库连接到 CodeCommit 仓库。
2. 将本地/现有仓库连接到 CodeCommit 仓库。

让我们从第一部分开始，使用克隆选项进行连接：

1. 完成先决条件后，您可以选择 PC、Linux、Mac 或 Windows 上的任意目录或位置，并运行克隆命令；请记住文件夹名称 `First-Repo`。

```
1\. git clone https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo First-repo
```

您也可以配置 AWS CLI 以设置默认配置文件和区域；我不推荐这样做，特别是在您有多个账户并需要在它们之间切换时。

您将使用稍后在本章讨论的源配置文件，通过 HTTPS 使用 `git-remote-codecommit`，并设置 AWS CLI 默认配置文件和区域如下：

```
1\. git clone codecommit://test-repo First-repo
```

出于安全考虑，有些公司禁用 HTTPS 而仅允许 SSH；在这种情况下，团队中的每位 DevOps 都需要提供公钥，例如：

```
1\. git clone ssh://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo First-repo
```

图 3-10 显示 `test-repo` 已创建，以及可用于克隆仓库的选项。

![](img/527969_1_En_3_Fig10_HTML.png)

CodeCommit 页面截图，左侧窗格的仓库下选中了代码选项卡。屏幕右侧显示 `test-repo` 的详细信息，包含两个 HTTPS 连接步骤及其他详细信息。顶部的克隆 URL 菜单已展开，包含 HTTPS、SSH 和 HTTPS GRC。

**图 3-10**  
仓库信息

### 将本地/现有仓库连接到 CodeCommit 仓库

还有两个与创建 CodeCommit 仓库相关的选项：如果您当前有本地仓库并希望将 CodeCommit 仓库作为远程仓库，或者您已有远程仓库并希望将更改同时推送到 CodeCommit 和该远程仓库。

最常见的用例之一是在尝试 AWS CodeCommit 的同时继续使用当前的 Git 仓库解决方案。

1. 从本地仓库目录运行 `git remote -v` 命令。您应该会得到类似以下的结果：

   **HTTPS**

   ```
   1\. origin  https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo (fetch)
   2\. origin  https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo (push)
   ```

   **SSH**

   ```
   1\. origin  ssh://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo  (fetch)
   2\. origin  ssh://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo  (push)
   ```

2. 运行上述命令后，执行以下命令，该命令指定您希望托管代码的位置：

```
1\. git remote set-url --add --push origin some-URL/repo-name
```

要使用 HTTPS URL 修改 Git 远程源，必须先打开 Git 终端并验证当前远程 URL，例如：

1. 重新运行 `git remote -v`。

   **HTTPS**

   ```
   1\. origin  https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo (fetch)
   2\. origin  URL/RepoName (push)
   ```

   **SSH**

   ```
   1\. origin  ssh://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo   (fetch)
   2\. origin  URL/RepoName  (push)
   ```

2. CodeCommit 仓库现在应已添加；再次运行 `git remote set-url --add --push origin`，但使用仓库 URL。

   **HTTPS**

   ```
   1\. git remote set-url --add --push origin https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo
   ```

   **SSH**

   ```
   1\. git remote set-url --add --push origin ssh://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo
   ```

3. 再次运行 `git remote -v` 命令。

4. 通过添加一个虚拟文本文件，确保您现在正在推送到两个远程仓库。

5. 创建文本后，执行以下操作：

   ```
   1\. Git add .
   2\. git add dummy.text
   ```

6. 运行以下命令并选择合适的注释：

```
1\. git remote set-url --add --push origin  https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo
```

1. 您需要将此文件从本地推送到 CodeCommit 仓库。为此，请运行以下命令：

```
1\. git commit -m "Added dummy text file for texting."
```

```
1\. git push -u remote-name branch-name
```

运行上述命令后，文件将被上传，您将看到类似以下的输出（记住这是针对 HTTPS 的，SSH 的情况几乎相同）：

```
1\. Counting objects: 5, done.
2\. Delta compression using up to 4 threads.
3\. Compressing objects: 100% (3/3), done.
4\. Writing objects: 100% (3/3), 5.61 KiB | 0 bytes/s, done.
5\. Total 3 (delta 1), reused 0 (delta 0)
6\. To URL/RepoDestation
7\.    a5ba4ed..250f6c3  main -> main
8\. Counting objects: 5, done.
9\. Delta compression using up to 4 threads.
10\. Compressing objects: 100% (3/3), done.
11\. Writing objects: 100% (3/3), 5.61 KiB | 0 bytes/s, done.
12\. Total 3 (delta 1), reused 0 (delta 0)
13\. remote:
14\. To https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo
15\.    a5ba4ed..250f6c3  main -> main
```

### 查看仓库详细信息（控制台）

按照以下步骤查看仓库的详细信息：

1. 如本章前面所述，打开 CodeCommit 控制台。
2. 从“仓库”菜单中选择仓库名称。
3. 选择克隆 URL 以及用于克隆仓库的协议。
4. 在导航窗格中选择“设置”，查看仓库的设置和数据，例如 ARN 和 ID。



#### 查看 CodeCommit 仓库详情（AWS CLI）

作为 DevOps 团队成员，了解所有可用选项至关重要；有时，您需要使用 CLI 来完成本章前面提到的 GUI 和 `Git` 命令不支持的操作。

我更倾向于使用 CLI，因为它包含了您所需的一切；一旦开始使用 CLI，您会发现其他一切都很简单。

现在，处理 CodeCommit 就像处理 Git 一样，只是对于 AWS 而言，概念是相同的。不过，在这种情况下，我需要更改仓库的设置。

在完成若干代码提交配置后，您可以在建立 CodeCommit 仓库后与其他用户共享。首先，选择协议（HTTP 或 SSH），以便在用户使用 Git 客户端或 IDE 克隆并连接到您的仓库时提供给他们。

然后，应将 URL 和连接详细信息发送给希望共享仓库的人员。根据您的安全需求，您可能还需要创建一个 IAM 组，为该组应用托管策略，并更新 IAM 规则以细化访问权限。

以下是两种协议所需内容的总结：

**HTTPS**

1.  在您的本地 PC 上安装 `Git` 工具。
2.  为用户生成 HTTPS 凭据，这在前文中已介绍过。

**SSH**

1.  您需要使用诸如 `Putty keygen` 之类的工具生成一对公私钥。
2.  保存这些密钥以备后用。
3.  公钥将与您的云 IAM 用户关联。
4.  按照前文所述配置本地 PC。

#### 查看 CodeCommit 仓库详情（Git）

您应该熟悉 Git 命令，以便使用 Git 命令连接并开始使用 CodeCommit。

在本地仓库中运行 `git remote show remote-name` 命令，以获取有关 CodeCommit 仓库的信息。

此命令的输出将类似于以下内容（格式化为 HTTPS）：

```
1\. remote origin
2\.   Fetch URL: https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo
3\.   Push  URL: https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/test-repo
4\.   HEAD branch: (unknown)
5\.   Remote branches:
6\.     MyNewBranch tracked
7\.     main tracked
8\.   Local ref configured for 'git pull':
9\.     MyNewBranch merges with remote MyNewBranch (up to date)
10\.   Local refs configured for 'git push':
11\.     MyNewBranch pushes to MyNewBranch (up to date)
12\.     main pushes to main (up to date)
```

### 为 AWS CodeCommit 配置通知

了解代码提交的基础知识和配置至关重要；您可以为仓库建立通知规则，以便通过电子邮件向用户通知您定义的事件类型。当事件符合通知规则参数时，便会发送通知。要使用通知，您可以创建一个 Amazon SNS 主题，或使用您 AWS 账户中已有的主题。利用 CodeCommit 控制台或 AWS CLI 来设置通知规则。

从 AWS Portal 进入 CodeCommit，选择要为其设置通知的仓库，如图 3-11 所示。

`![](img/527969_1_En_3_Fig11_HTML.png)`

一个仓库对话框的截图，显示了名称、描述、最后修改时间和克隆 URL 等详细信息。右上角突出显示了“创建仓库”按钮。顶部的“通知”选项卡已展开，其中包含“创建”和“管理通知规则”选项。

**图 3-11** AWS CodeCommit 通知

接下来，点击“创建通知规则”。将打开一个新屏幕，如图 3-12 所示。在“通知名称”字段中输入规则的名称。

对于“详细类型”，您有两个选项：

1.  **基本**：如果您只想在通知中包含提供给 Amazon EventBridge 的信息。
2.  **完整**：如果您想包含提供给 Amazon EventBridge 的信息以及 CodeCommit 或通知管理器可能提供的信息。

`![](img/527969_1_En_3_Fig12_HTML.jpg)`

创建通知规则页面的截图，显示了通知规则设置和触发通知的事件。在详细类型中选择了“完整”选项。触发通知的事件包括“提交时”和“拉取请求时”。

**图 3-12** CodeCommit 通知设置

下一步是在“触发通知的事件”下选择您想要发送警报的事件；对于目标类型，如果您已经配置了目标，则有两个选项。

1.  **Slack**：如果您想在 Slack 频道上收到此仓库的通知，请使用 webhook。
2.  **SNS 主题**：由 AWS 提供，允许您发送电子邮件或短信。

图 3-13 说明了这些选项。

`![](img/527969_1_En_3_Fig13_HTML.jpg)`

目标页面截图，包含一个“创建目标”按钮。在“已配置的目标”下有一个“选择目标类型”菜单，其中选择了“SNS 主题”，右侧有一个“删除行”按钮。

**图 3-13** 通知目标

现在，我已经介绍了使用 CodeCommit 所必需的基本要素，但要知道这是一个广泛的主题，我鼓励您进一步探索。不过，就本书的需求而言，您现在应该已经掌握了使用 CodeCommit 的方法。

既然您已经建立了 CodeCommit 仓库，是时候开始编码了。我们将利用 AWS CodeBuild。

## AWS CodeBuild

AWS CodeBuild 是一项托管服务型的持续集成解决方案，可生成代码、执行测试并创建可部署的软件包。您无需维护、扩展或配置自己的开发服务器。CodeBuild 可以使用 Git 或任何版本控制系统作为源提供者。

CodeBuild 可以无限扩展，并同时处理多个构建任务。CodeBuild 为 Windows 和 Linux 提供了多个预配置的环境。客户还可以使用 Docker 容器来传输他们自定义的构建环境。诸如 Jenkins 和 Spinnaker 之类的开源工具也可以与 CodeBuild 集成。

单元测试、功能测试和集成测试的结果都可以通过 CodeBuild 报告。这些报告显示运行的测试用例数量以及它们是成功还是失败。如果您集成的服务或数据库位于 VPC 内，构建过程也可以在其中进行。

您的构建产物将使用由 AWS CodeBuild 管理、KMS 维护的特定于客户的密钥进行保护。您可以使用 IAM 为项目提供特定于用户的权限。

与任何其他服务一样，CodeBuild 为任何公司提供了多种好处，例如：

1.  CodeBuild 设置、修补、更新和管理您的构建服务器。
2.  CodeBuild 可根据您的构建需求按需扩展。您只需为使用的构建时长付费。
3.  对于最常见的编程语言，CodeBuild 提供了预定义的构建环境。要开始您的第一次构建，您只需指向您的构建脚本即可。



### CodeBuild 的工作原理

与 Amazon AWS 上的其他服务一样，您可以通过以下不同方式管理/运行 `CodeBuild`：

1.  控制台/GUI
2.  AWS CLI
3.  AWS SDK
4.  CodePipeline

所有这些方式都会导向相同的结果，但了解它们是有益的；参见图 3-14。

![一个包含 AWS SDK、AWS CLI 和 AWS 管理控制台中的 CodePipeline 组件的示意图，这些组件共同导向 CodeBuild。](img/527969_1_En_3_Fig14_HTML.jpg)

**图 3-14** 可用于运行 CodeBuild 的 AWS 服务

在开始使用 CodeBuild 之前，您需要回答一些问题，这些问题将帮助您更好地理解将要执行的配置和设置。

**您的代码将存储在哪里？**

CodeBuild 支持不同的版本/源代码仓库，但必须在源代码中包含构建规范（`buildspec`）文件，以便 CodeBuild 能够理解各个阶段。

`buildspec` 是一组 YAML 格式的构建命令及相关参数的集合，CodeBuild 使用它来执行构建。

以下是支持的版本控制/源代码仓库：

1.  CodeCommit
2.  Amazon S3
3.  GitHub
4.  Bitbucket

**您应该使用哪些构建命令，以及按什么顺序执行它们？**

当我们谈论命令时，`buildspec` 文件是必需的；它们指明了这些命令将如何执行以及执行顺序。

**完成构建需要什么，工具或运行时环境？**

您可以使用 Python、Java 甚至 Ruby 编写代码。

**我需要额外的包（如 Maven）吗，还是现有的就足够了？**

以下是一个 `buildspec` 文件示例；这是一个小型 Node.js 应用的样本。请记住，它是 YAML 格式。

```
version: 0.2
phases:
  install:
    runtime-versions:
      nodejs: 10
    commands:
      - echo Installing Mocha...
      - npm install -g mocha
  pre_build:
    commands:
      - echo Installing source NPM dependencies...
      - npm install
      - npm install unit.js
  build:
    commands:
      - echo Build started on `date`
      - echo Compiling the Node.js code
      - mocha test.js
  post_build:
    commands:
      - echo Build completed on `date`
artifacts:
  files:
    - app.js
    - index.html
    - package.json
    - node_modules/async/*
    - node_modules/lodash/*
```

现在您对 CodeBuild 有了宏观的了解，让我们更详细地探索它。首先是如何使用 CodeBuild 与代码管道（Code Pipeline）。与设置仓库的情况类似，您有多种选择，我们将再次专注于使用 GUI 或 AWS CLI。

### 通过控制台使用 CodeBuild

CodeBuild 服务允许 DevOps 团队根据配置构建完全不同的版本，以便公司了解发布情况。

例如，公司添加了一个名为 *菜单* 的新功能，即代码变更。添加此功能后，CodeBuild 将从源代码生成一个名为 `menu-v1.0.zip` 的版本；此版本随后将被部署，以此类推。

配置 CodeBuild 很直接，但有时设置因公司而异。

正如您将在本章后面看到的，有些人将云构建与各种工具或服务（如 CodePipeline 或 Jenkins）集成，以实现整个流程的自动化。有一些需要遵循的通用步骤，如下所示：

1.  您需要拥有源代码。
2.  创建一个 `buildspec` 文件。
3.  创建一个 S3 存储桶（最佳实践是创建两个存储桶）。
4.  将您的源代码上传到版本控制工具，如 GitHub 或 CodeCommit。
5.  创建并配置构建项目。
6.  通过运行来测试构建项目。
7.  检查摘要信息。
8.  检查生成的构件的输出。

#### 步骤 1：您需要拥有源代码

我们来看第一步，即源代码；您可以在 GitHub 上创建一个免费账户并将要使用的代码上传到那里，或者进入我的 GitHub 账户 [`github.com/OsamaOracle`](https://github.com/OsamaOracle)。

克隆名为 `CodeBuild-repo-example` 的仓库 ([`github.com/OsamaOracle/CodeBuild-repo-example`](https://github.com/OsamaOracle/CodeBuild-repo-example))。

在该仓库中，您可以查看并找到 Java 代码以及 `buildspec` 文件。

参见图 3-15，其中展示了仓库结构。

![一个仓库文件夹结构图。源代码目录包含 main 和 test 文件夹。main 和 test 文件夹包含 Java 文件。](img/527969_1_En_3_Fig15_HTML.jpg)

**图 3-15** 仓库文件夹结构

#### 步骤 2：创建构建规范文件

在此过程阶段，您将构建一个构建规范文件，也称为 `buildspec`。CodeBuild 使用此文档来执行构建。`buildspec` 是一组以 YAML 格式编写的指令和参数。

如果您不向 CodeBuild 提供 `buildspec`，它将无法正确地将您的构建输入转换为构建输出，也无法在构建环境中识别构建输出构件，以便将其上传到您的输出存储桶。

```
version: 0.2

phases:
  install:
    runtime-versions:
      java: corretto11
  pre_build:
    commands:
      - echo Nothing to do in the pre_build phase...
  build:
    commands:
      - echo Build started on `date`
      - mvn install
  post_build:
    commands:
      - echo Build completed on `date`
artifacts:
  files:
    - target/messageUtil-1.0.jar
```

#### 步骤 3：创建一个 S3 存储桶

在一个简单的步骤中，您可以创建两个存储桶，这将帮助您理解和组织输出。

#### 步骤 4：上传您的代码

您必须将代码上传到版本控制工具，例如 GitHub、Bitbucket 或 CodeCommit。

#### 步骤 5：创建 CodeBuild 项目

当您创建项目时，AWS CodeBuild 会执行构建，所以让我们开始吧：

![一个 AWS 服务页面的截图，文本 "CodeBuild" 被输入到一个输入字段中，列出了 4 个搜索结果，其中 CodeBuild 被突出显示。](img/527969_1_En_3_Fig16_HTML.png)

**图 3-16** AWS 门户

1.  从控制台进入 CodeBuild 服务，如图 3-16 所示。

![创建构建项目页面的截图，展示了项目配置详情，如项目名称、描述、构建徽章和其他配置。项目名称为 "code-build-demo-project"。](img/527969_1_En_3_Fig17_HTML.jpg)

**图 3-17** 创建项目

1.  创建项目，如图 3-17 所示。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项和示例，将给定的英文文本翻译成中文。


### 通过 AWS CLI 使用 CodeBuild

借助 `create-project` 命令和 `--generate-cli-skeleton` 选项，您可以构建一个 JSON 骨架文件：

```
aws codebuild create-project --generate-cli-skeleton
```

第一个命令的输出将生成一个 JSON 文件，并复制该 JSON 文件。

切换到您存储文件的目录，然后再次执行 `create-project` 命令。

```
{
  "name": "codebuild-demo-project",
  "source": {
    "type": "S3",
    "location": "codebuild-region-ID-account-ID-input-bucket/MessageUtil.zip"
  },
  "artifacts": {
    "type": "S3",
    "location": "codebuild-region-ID-account-ID-output-bucket"
  },
  "environment": {
    "type": "LINUX_CONTAINER",
    "image": "aws/codebuild/standard:4.0",
    "computeType": "BUILD_GENERAL1_SMALL"
  },
  "serviceRole": "serviceIAMRole"
}
```

请复制以上代码，并根据项目需求修改项目名称、存储桶位置和环境配置。

将此文件保存在确切的仓库位置（GitHub、Bitbucket 等），然后运行以下命令：

```
aws codebuild create-project --cli-input-json file://create-project.json
```

再次执行 `create-project` 命令并指定您的 JSON 文件，项目将被创建。

接下来是项目的源代码；如前所述，我们之前创建了一个 S3 存储桶，这将是我们的源代码，请参见图 3-18。

![一张源代码页面的截图，显示了以下详细信息：源提供商为 Amazon S 3，存储桶为 code build project demo test，S 3 对象键或 S 3 文件夹为 message util dot zip，以及一个用于输入源版本信息的空白字段。右上角有一个“添加源”按钮。](img/527969_1_En_3_Fig18_HTML.jpg)

**图 3-18** — CodeBuild 源配置

#### 第 6 步：测试和运行代码

现在，您运行代码构建的地方被称为*环境*。对于这个部分，您有两个选择。

1.  托管映像，可从操作系统、运行时、映像和映像版本中进行选择。
2.  自定义映像，例如 Windows、Linux、Linux GPU 或 ARM。如果您选择其他注册表，请在 Docker Hub 中输入 Docker 映像的数据和标签作为外部注册表 URL。

如果您选中了“特权”复选框，因为您希望使用此构建项目来创建 Docker 映像，那么您选择的构建环境映像不包含 CodeBuild 提供的 Docker 支持。否则，所有尝试与 Docker 守护进程通信的构建都将失败。要与您的构建交互，您还必须运行 Docker 守护进程。以下构建命令可用于在您的构建规范安装步骤中建立 Docker 守护进程。如果您的 CodeBuild 构建环境映像支持 Docker，请不要执行这些指令。

最后一部分是服务角色，这是 AWS 在代表您执行活动时担任服务角色的服务。作为代表您执行备份操作的服务，AWS Backup 要求您向其传递一个角色，以便在执行备份操作时承担该角色。如果您已经创建了一个，则无需再次创建；选择它即可。

您可以进行额外配置，例如 VPC、超时、计算选项和变量。请参见图 3-19。

![一张环境配置页面的截图，环境选择了托管映像，操作系统选择了 Amazon Linux 2。有选项可以选择运行时、映像、映像版本、环境类型、特权模式和角色名称。已选择新服务角色作为服务角色。](img/527969_1_En_3_Fig19_HTML.jpg)

**图 3-19** — CodeBuild 环境配置屏幕

下一步是指定构建规范文件；如果您检查仓库，您会找到一个具有该名称的文件，负责告诉 CodeBuild 要做什么；除非您更改默认名称，否则无需指定文件名。

您可以手动插入命令，或者如果您的源代码/仓库已包含具有默认名称（`buildspec.yml`）的文件，您也可以直接输入文件名。

如果您的构建规范文件有其他名称，例如 `buildspec-project-one`、YAML 或位置，请在构建规范名称中从根目录开始输入其路径。请参见图 3-20。

![一张构建规范页面的截图，显示了构建规范的两个选项：“使用构建规范文件”和“插入构建命令”。已选择“使用构建规范文件”选项。](img/527969_1_En_3_Fig20_HTML.jpg)

**图 3-20** — 定义构建规范文件

-   批处理配置是可以作为单个操作执行的一组构建。在启动构建时，高级选项也允许进行批处理配置，一旦您选择它，将出现以下选项：
    -   您创建一个服务角色或选择一个现有角色。
    -   设置批处理允许的计算类型（可选计算类型）。
    -   设置批处理中允许的最大构建数。
    -   设置批处理超时。

下一个选项是工件，即在开发过程中创建的产品。数据结构、原型、流程图、设计规范或配置脚本都是其示例。

某些工件在整个开发周期中是必需的，必须方便地存放。

如图 3-21 和图 3-22 所示，我们选择了 S3 作为工件的目标位置，在同一个存储桶中；如果您希望输出被压缩，可以为其设置一个名称。

![一张批处理配置页面的截图，显示了“定义批处理配置（可选）”和批处理服务角色选择了“新服务角色”。包括服务角色、批处理允许的计算类型、批处理中允许的最大构建数以及批处理超时（小时和分钟）的字段。](img/527969_1_En_3_Fig21_HTML.jpg)

**图 3-21** — 批处理配置

![一张工件页面的截图，类型为 Amazon S 3，存储桶名称为 code build project demo test，以及名称、启用语义版本控制、路径、命名空间类型、工件打包（无）、禁用工件加密和其他配置等字段。](img/527969_1_En_3_Fig22_HTML.jpg)

**图 3-22** — CodeBuild 工件屏幕配置

最后，我禁用了 CloudWatch 监控以节省成本，但如果这是生产环境，您可能需要启用它以方便将来进行故障排除。请查看图 3-23。

![一个日志对话框的截图，其中有 CloudWatch 日志和 S 3 日志复选框。页面底部的“继续 CodePipeline”按钮被高亮显示。](img/527969_1_En_3_Fig23_HTML.jpg)

**图 3-23** — 日志

创建项目完成后，单击“开始”，查看图 3-24。

![一张构建项目信息页面的截图，表格中显示以下字段：名称为 code build demo project，源提供商为 Amazon S 3，仓库，最新构建状态为进行中，描述，以及上次修改时间。右上角的“创建构建项目”按钮被高亮显示。](img/527969_1_En_3_Fig24_HTML.png)

**图 3-24** — 启动构建

您可以通过命令行运行以下命令来启动构建：

```
aws codebuild start-build --project-name project-name
```



### 如何创建基于 CodeBuild 的管道

以下步骤将向您展示如何使用 `CodeBuild` 为公司代码创建管道：

1. 使用适当的用户权限访问 `AWS 门户`，以便使用 `CodeBuild`：
    1.  AWS 通常不建议使用管理员/根账户进行操作。
2.  您可能是一个拥有特定权限的管理员用户；我们将在本书后面讨论这一点。
3.  您可能是一个被分配了权限的 `IAM 用户`，并且需要以下权限（基于 AWS 最佳实践）：

```
1. codepipeline:*
2. iam:ListRoles
3. iam:PassRole
4. s3:CreateBucket
5. s3:GetBucketPolicy
6. s3:GetObject
7. s3:ListAllMyBuckets
8. s3:ListBucket
9. s3:PutBucketPolicy
10. codecommit:ListBranches
11. codecommit:ListRepositories
12. codedeploy:GetApplication
13. codedeploy:GetDeploymentGroup
14. codedeploy:ListApplications
15. codedeploy:ListDeploymentGroups
16. elasticbeanstalk:DescribeApplications
17. elasticbeanstalk:DescribeEnvironments
18. lambda:GetFunctionConfiguration
19. lambda:ListFunctions
20. opsworks:DescribeStacks
21. opsworks:DescribeApps
22. opsworks:DescribeLayers
```

2. 搜索 `CodePipeline`（我们将在本书后面深入介绍）。
3. 创建一个管道，并根据您的设置和配置按照屏幕和说明进行操作；如果您不确定自己在做什么，至少第一次请保持默认设置；请参见图 3-25。

![](img/527969_1_En_3_Fig25_HTML.jpg)

一张选择管道设置信息页面的截图，包含以下字段：管道名称为 test pipeline，服务角色为 new service role，角色名称为 `AWSCodePipelineServiceRoleeuwest1`，test pipeline，启用了允许选项。下一步按钮被高亮显示。

**图 3-25** 创建管道

1. 下一步，选择代码源；如果您将代码保存在 `ECR`、`S3` 或 `CodeCommit` 上，请选择它，完成后将弹出一个新屏幕，包含仓库的配置部分；请参见图 3-26。

![](img/527969_1_En_3_Fig26_HTML.jpg)

一张添加源阶段信息页面的截图，有一个下拉列表用于选择源提供商，以及为管道存储输入工件的位置。上一个和下一个按钮位于页面右下角。下一步按钮被高亮显示。

**图 3-26** 源阶段

![](img/527969_1_En_3_Fig27_HTML.jpg)

一张添加构建阶段信息页面的截图，包含 `AWS CodeBuild` 的构建提供商、项目名称、环境变量和构建类型字段。单次构建选项被选为构建类型。底部的下一步按钮被高亮显示。

**图 3-27** 构建阶段

1. 下一步将是代码的构建阶段；默认情况下，AWS 提供两个选项：`Jenkins` 或 `CodeBuild`；从图 3-27 的屏幕中可以看到，如果您已经创建了一个项目，则需要选择项目名称。否则，您需要创建一个；请参见图 3-28。

![](img/527969_1_En_3_Fig28_HTML.jpg)

一个对话框的截图，显示项目名称的输入字段，下面列出了现有名称。右侧是创建项目按钮。

**图 3-28** 项目名称已存在

**注意**

“创建项目”按钮允许您创建一个符合您配置的新 `CodeBuild` 项目；点击它并按照本章前面提到的截图进行操作。

1. 现在，您创建项目；最后一步是部署提供商，如果您不想部署构建工件，请选择跳过，并在出现提示时接受此决定。

第二个选项是选择部署提供商的部署提供商，然后如果您想部署构建工件，则在请求时输入参数。

2. 在点击“创建管道”之前，在“审查”屏幕上检查您的选项。
3. 一旦管道成功运行，打开 `S3` 服务；对于您创建的每个管道，默认情况下都会创建一个存储桶。此存储桶名称的格式如下：

```
codepipeline-区域-ID-随机数
```

或者，您可以使用 `AWS CLI` 命令检索此管道的信息来找出存储桶名称；这就是命令行的强大之处。

```
aws codepipeline get-pipeline --name 我的管道名称
```

导航到与您管道名称对应的文件夹。然后访问与您之前记录的输出工件值对应的文件夹。您可以下载并解压文件内容（`filename.zip`）。

如前所述，您可以向 `CodeBuild` 添加和测试操作，从而让 `DevOps` 能够自动化并消除手动流程。

这很简单。要添加构建操作或测试操作，您只需执行以下步骤：

1. 打开 `CodePipeline 服务`。
2. 选择要编辑的管道。
3. 从详细信息页面选择工具提示和源操作，然后点击“编辑”。
4. 现在，在源阶段和构建阶段之间，添加另一个阶段。
5. 选择阶段名称并添加一个操作；输入操作名称。
6. 对于操作提供者，选择 `CodeBuild`。
7. 选择您之前在此方法中的“输入工件”下标识的输出工件。
8. 在“输出工件”字段中输入输出工件的名称。
9. 选择添加操作。
10. 保存并发布更改。

### 将 AWS CodeBuild 与 Jenkins 结合使用

并非所有公司都会使用 `CodePipeline`；AWS 允许您将服务与其他解决方案集成，例如 `Jenkins`，这是最常用的 CI/CD 工具之一。

`Jenkins` 是一个开源的 DevOps 自动化软件，用 Java 编写，用于 CI/CD。它用于设置 CI/CD 流程，并提供许多插件，使 DevOps 能够将它们用于不同的解决方案。

1. 要使用 `Jenkins`，您应该安装和配置它；您可以设置一个 `EC2` 集群。为此，请访问 [`www.jenkins.io/doc/book/installing/linux/`](https://www.jenkins.io/doc/book/installing/linux/) 上的官方文档。
2. 接下来，为 `Jenkins` 安装 `CodeBuild` 插件，按照官方说明进行操作：[`github.com/awslabs/aws-codebuild-jenkins-plugin`](https://github.com/awslabs/aws-codebuild-jenkins-plugin)。
3. 接下来，按照前面提到的说明使用已安装的插件。



#### 将 AWS CodeBuild 与 Codecov 结合使用

我见过另一个用于 CodeBuild 的典型案例：Codecov，这是一款面向开源软件的免费应用，帮助贡献者提高测试覆盖率并维护代码质量。

你可以免费注册，网址为 [`about.codecov.io/sign-up/`](https://about.codecov.io/sign-up/)；参见图 3-29。

![](img/527969_1_En_3_Fig29_HTML.png)

Codecov 欢迎页面的截图，“开始使用”按钮被高亮显示。右上角有一个“获取演示”按钮。

**图 3-29** Codecov 主页面

请按以下步骤操作：

1. 将你需要覆盖率报告的代码仓库添加到 Codecov。
2. 当令牌信息出现时，选择“复制”；参见下方图 3-30。

![](img/527969_1_En_3_Fig30_HTML.jpg)

一个用于上传令牌的页面截图，“概览”标签页在顶部打开，其中包含一个复制已上传令牌的选项。

**图 3-30** 生成令牌并复制它

3. 复制令牌后，将此令牌作为名为 `CODECOV_TOKEN` 的环境变量添加到你的项目中。
4. 创建一个 bash 脚本，例如 `codecov_script.sh`，并插入以下代码行：

```bash
1. #/bin/bash
2. bash <(curl -s https://codecov.io/bash) -t $CODECOV_TOKEN
```

5. 创建你的 `buildspec` 文件；我通常使用 Python 进行 DevOps 工作。你可以使用任何你喜欢的编程语言。

```yaml
1. build:
2.   - pip install coverage
3.   - coverage run -m unittest discover
4. postbuild:
5.   - echo 'CodeCov 连接。'
6.   - bash  codecov_script.sh
```

6. 运行构建；现在它应该可以工作了。

我们已经讨论了作为持续集成一部分的 AWS CodeCommit 和 CodeBuild；现在，我们将处理最后一部分：CodeArtifact。

### CodeArtifact

CodeArtifact 能够安全地保存、分发和共享软件开发过程中使用的软件包。这样，开发人员就能访问到最新版本，并且可以设置 CodeArtifact 自动从公共制品仓库下载软件包及其依赖项。

软件开发团队越来越依赖开源包来在其应用程序包中执行日常操作。对于软件开发团队而言，保持对特定版本、无漏洞的开源软件的控制至关重要。你可以使用 CodeArtifact 创建规则来强制执行上述要求。

此外，CodeArtifact 与包管理器及构建工具（如 Maven、Gradle、`npm`、`yarn` 和 `pip`）兼容。

在开始使用 CodeArtifact 之前，你需要理解此服务的概念，这将使你更容易上手。

**域**

你需要理解的第一个概念是域。仓库被分组到一个域中，域是一个更高级别的对象。域存储所有包资产和信息，使得在企业内管理众多仓库变得更加简单。你可以使用一个域对属于不同 AWS 账户的多个仓库应用权限。即使一个对象可以从多个来源访问，它在域中也只会被存储一次。

这对于复制、唯一名称和存储来说非常有用，并且你可以跨多个仓库应用策略。

**仓库**

CodeArtifact 仓库与我们版本控制中使用的仓库不同；一个 CodeArtifact 仓库包含一组包版本，每个版本对应一组资产。使用诸如 NuGet CLI、`npm` CLI、Maven CLI (`mvn`) 和 `pip` 之类的工具，每个仓库都提供了获取和发布包的 API。每个域最多可包含 1,000 个仓库。

**包**

包是一组用于解决依赖关系以及安装程序的软件和信息，包含包名称和描述。

**包版本**

包版本允许 DevOps 人员识别包版本，例如 `@types/node 1.2.3`。

**包版本修订**

每次修改包版本时，都会产生一个新的包版本修订。

例如，如果你为 Python 发布了新的源代码，并且默认情况下想在该源代码中添加另一个包，则系统会生成一个新的版本修订。

**上游仓库**

当一个仓库中的包版本可以通过下游仓库的仓库端点访问时，从客户端的角度来看，这两个仓库的内容本质上是合并的。使用 CodeArtifact 在两个仓库之间创建上游连接。

**资产**

资产指的是存储在 CodeArtifact 中并与某个包版本关联的单个文件。

**包命名空间**

为了理解这个概念，让我举一个更简单的例子；CodeArtifact 通常将包组织成逻辑组，以避免名称冲突。

例如，如果你有一个 `npm` 包，CodeArtifact 会创建类似 `@types/node` 的名称，其中 `@type` 表示包的作用域，`node` 表示名称；这取决于以下文档：[`docs.npmjs.com/cli/v7/using-npm/scope`](https://docs.npmjs.com/cli/v7/using-npm/scope)。

对于 Maven，方法则不同；例如，`org.apache.logging.log4j:log4j` 被分为两部分：

* 组 ID：`org.apache.logging.log4j`
* CodeArtifact ID：`log4j`

每个包管理器都有唯一的命名空间，以便 DevOps 人员理解这些包的类型及其含义。



### 配置 CodeArtifact

首先，如果尚未登录 AWS 账户，需要先登录。然后访问 CodeArtifact；请参考图 3-31。

![](img/527969_1_En_3_Fig31_HTML.png)

一张代码制品页面的截图，左侧面板中选中了**开始使用**选项。页面右侧显示 AWS CodeArtifact 界面，顶部高亮显示**创建存储库**按钮。下方是**工作原理**和**定价**部分。

**图 3-31** CodeArtifact AWS 门户

要创建您的第一个域和存储库，请打开 CodeArtifact 界面，选择创建域和存储库，然后按照启动向导中的说明操作。

另外，别忘了安装 AWS CLI。

如果您想为 IAM 用户授予 CodeArtifact 的访问权限，需要创建一个 IAM 策略；您可以使用 AWS 提供的默认策略 `AWSCodeArtifactAdminAccess`。

以下是一个自定义 IAM 策略，允许用户获取有关 CodeArtifact 的存储库和域的信息：

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Effect": "Allow",
         "Action": [
            "codeartifact:List*",
            "codeartifact:Describe*",
            "codeartifact:Get*",
            "codeartifact:Read*"
         ],
         "Resource": "*"
      },
      {
         "Effect": "Allow",
         "Action": "sts:GetServiceBearerToken",
         "Resource": "*",
         "Condition": {
            "StringEquals": {
               "sts:AWSServiceName": "codeartifact.amazonaws.com"
            }
         }
      }
   ]
}
```

另一个策略示例将允许用户检索您在策略中定义的域的特定信息。

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Effect": "Allow",
         "Action": "codeartifact:ListDomains",
         "Resource": "arn:aws:codeartifact:eu-west-1:account-number:domain-name*"
      }
   ]
}
```

配置 CodeArtifact 的最后一步与您将要使用的软件包有关。

![](img/527969_1_En_3_Fig32_HTML.jpg)

一张 Visual Studio 终端的截图，其中打开了一个 AWS Toolkit 文件，并且 AWS 符号被高亮显示。

**图 3-32** Visual Studio Code，AWS Toolkit

*   **Python**：您可以使用 `pip` 安装软件包。
*   **Maven**：您应该使用 `Gradle` 或 `mvn`。
*   **Npm**：您可以使用 `npm` CLI。
*   **NuGet**：您可以使用 `dotnet` 或 Visual Studio Code 中的 AWS Toolkit，如图 3-32 所示。

### 创建 CodeArtifact 域

通过单击**创建域**来配置一个域，如图 3-33 所示。

![](img/527969_1_En_3_Fig33_HTML.jpg)

一张域信息页面的截图，包含以下详细信息：名称、所有者、存储的数据、存储库、创建日期、加密密钥。右上角有一个**创建域**按钮。

**图 3-33** 创建 CodeArtifact 域

完成此操作后，将出现一个新屏幕；请参考图 3-34，您只需选择一个名称和 KMS；或者您也可以像如下示例一样使用命令行：

```
aws codeartifact create-domain --domain my_domain
```

![](img/527969_1_En_3_Fig34_HTML.jpg)

一张**创建域**信息页面的截图，包含**名称**字段、**域 URL** 和**其他配置**。在 **AWS KMS 密钥**下选中了 **AWS 托管密钥**选项。

**图 3-34** 创建域界面

### 创建 CodeArtifact 存储库

可以使用 CodeArtifact 控制台或 AWS CLI 来创建存储库。创建存储库时，其中不包含任何软件包。

在左侧面板中，选择**存储库**；请参考图 3-35。

![](img/527969_1_En_3_Fig35_HTML.jpg)

一张**存储库**信息页面的截图，包含以下详细信息：名称、域、域所有者和描述。页面右上角的**创建存储库**按钮被高亮显示。

**图 3-35** 创建 CodeArtifact 存储库

单击**创建存储库**。在**存储库名称**字段中输入您的存储库名称。在**存储库描述**字段中为您的存储库输入可选描述。发布上游存储库并添加中间存储库，以将您的存储库链接到诸如 Maven Central 和 `npmjs.com` 之类的软件包权威机构；请参考图 3-36。

![](img/527969_1_En_3_Fig36_HTML.jpg)

一张**创建存储库**信息页面的截图，包含以下详细信息：存储库名称、描述和公共上游存储库字段。页面右下角的**下一步**按钮被高亮显示。

**图 3-36** CodeArtifact 存储库界面

域的界面将允许您选择账户内或不同账户中的域，如图 3-37 所示。完成后，在**审核并创建**步骤中审核 CodeArtifact 为您创建的内容。

![](img/527969_1_En_3_Fig37_HTML.jpg)

一张**选择域**信息页面的截图，包含 **AWS 账户**和**域**详细信息。在 **AWS 账户**下选中了**此 AWS 账户 194865251619** 选项。页面右下角的**下一步**按钮被高亮显示。

**图 3-37** 域界面

也可以使用 AWS CLI 完成此操作，如下所示：

```
aws codeartifact create-repository --domain book_domain --domain-owner account-number-for-the-domain --repository book-repo  --description "Book Repo"
```

### Python 的 CodeArtifact 示例

此操作没有控制台，因此您需要使用 AWS CLI；每个支持的软件包都有自己的配置。

```
aws codeartifact login --tool pip --domain book_domain --domain-owner account-number-for-the-domain --repository book-repo
```

前面的示例展示了如何将 Python 用作包管理器配置；如果您使用 Maven 或 `npm`，情况则不同。

在结束本章之前，您应该了解每个制品库都有所谓的*依赖缓存*，它可以限制每次构建必须从 CodeArtifact 检索的依赖项数量，从而在 CodeBuild 中激活本地缓存。

每个包管理器都有一个 `Cache` 文件夹；如果您使用此文件夹，则将启用依赖缓存。

| 包管理器工具 | 文件夹 |
| --- | --- |
| `pip` | `/root/.cache/pip/**/*` |
| `mvn` | `/root/.m2/**/*` |
| Gradle | `/root/.gradle/caches/**/*` |
| `npm` | `/root/.npm/**/*` |
| NuGet | `/root/.nuget/**/*` |

例如，您可以通过在 `buildspec` 文件中指定来使用依赖缓存，如下所示：

```
cache:
  paths:
    - '/root/.cache/pip/**/*'
```



## 总结

总而言之，科技企业应采纳 DevOps 的理念与技术，以便尽可能轻松、高效且成功地迁移至云端；如此一来，你就能让自己的工作更加轻松。如今，大多数（若非全部）IT 组织都已实践持续集成。

应用此解决方案能使任何公司受益。`AWS` 提供了多种解决方案和服务。正如本章前面所述，任何公司都无需第三方解决方案即可提供完整的自动化周期。

与此同时，CI/CD 提供了一种简单高效的方法，可在数分钟内部署新的应用程序代码。`AWS CodePipeline`、`AWS CodeCommit`、`AWS CodeBuild`、`AWS CodeDeploy` 以及其他一些工具可以帮助开发者集成、测试和部署新代码。你甚至可以使用这些解决方案将它们与基础设施即代码相结合，这将在公司内部实现流程自动化。

在业务中，尤其是在新产品开发时，我们很少有时间或人才来提前规划。通过完成更少的步骤，我们可以更准确地评估，并更频繁地进行确认。更短的反馈循环允许进行更多的迭代。学习是由迭代次数驱动的，而不是所花费的时间。

在下一章中，我将介绍 `AWS` 的持续部署概念，以及 Amazon `AWS` 作为持续部署服务能提供什么。我还会分享这些服务的示例和配置。

