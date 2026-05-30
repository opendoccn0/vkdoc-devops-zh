# 您需要准备什么

在继续之前，我们需要介绍您运行本书示例所需的各项内容。前几章探讨为何需要通用流水线，后续章节则提供实施示例。因此，您不一定需要立刻准备好所有内容。如果您愿意，可以先阅读后续内容，稍后再准备这些。如果您希望提前准备，那么以下是您需要的内容：

-   Mac 或 Windows 10

-   Docker for Mac/Windows

-   IntelliJ IDEA（或其他 IDE）

-   CI/CD 平台

-   Docker Hub 帐户

-   GitHub 帐户

让我们逐一深入了解，并完成安装、注册及配置的步骤。

## Mac 或 Windows 10

乍一看您可能会想：“为什么要有这一节？我们当然有其中之一。” 这样想并非完全错误，但这是有充分理由的。如果您使用的是 Mac，那万事俱备，您已经为接下来的内容做好了充分准备。如果您使用的是 Windows 机器，那我们得谈谈了。

如果您只能使用 Windows，我们强烈建议使用 Windows 10。主要原因在于 Docker 的体验。在 Windows 10 中，Docker 是一等公民，其体验与 Mac 高度相似。此外，Windows 10 现在支持 Linux 子系统，允许您原生使用 Bash。

我们也意识到并非所有人都在使用最新的硬件和操作系统。您应该能够通过任何可安装 Docker 的操作系统完成本书中的所有示例。但这意味着您可能需要绕过更多的弯路才能使一切正常工作。在本节的后续内容中，我们将假设您使用的是 Mac 或 Windows 10。

## 注意

实际上，对于较早的 Windows 版本，Windows 7 差不多是最低限度了。虽然可以在 Windows 7 上安装 Docker，但本书中我们将使用的其他一些工具（例如 Bash）在该平台上将无法原生使用。您仍然可以使用它们，但这需要在 Docker 容器或虚拟机的环境中进行。

## Docker for Mac/Windows

毋庸置疑，您需要为本书准备 Docker——书名里就写着呢！幸运的是，Docker 为 Mac 和 Windows 10 用户提供了免费的社区版。请导航至 [`www.docker.com/docker-mac`](http://www.docker.com/docker-mac) 或 [`www.docker.com/docker-windows`](http://www.docker.com/docker-windows)，如图 I-1 所示。

![../images/464323_1_En_BookFrontmatter_Fig1_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig1_HTML.jpg)

图 I-1

docker.com 上的下载页面

点击“从 Docker Store 下载”按钮，将跳转到官方的 Docker Store 下载页面，如图 I-2 所示。

![../images/464323_1_En_BookFrontmatter_Fig2_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig2_HTML.jpg)

图 I-2

Mac 版 Docker 社区版下载页面。Windows 下载页面几乎完全相同。

点击“获取 Docker”链接下载 Docker。按照说明在您的机器上安装 Docker。安装完成后，您将在屏幕左上角看到 Docker 图标，如图 I-3 所示。点击该图标将打开菜单。

![../images/464323_1_En_BookFrontmatter_Fig3_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig3_HTML.jpg)

图 I-3

成功安装后的 Docker 图标和菜单

在 Windows 10 上，该图标会出现在右下角的系统托盘中。您还可以通过在终端中运行 `docker -v` 命令来验证安装，如图 I-4 所示。如果您使用的是 Windows，可以在 PowerShell 中运行此命令。

![../images/464323_1_En_BookFrontmatter_Fig4_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig4_HTML.jpg)

图 I-4

通过终端验证 Docker 安装

## 注意

下载 Docker 时，请注意您操作系统支持的版本。截至撰写本文时，支持 Mac OS Yosemite 10.10.3 或更高版本，以及 Windows 10 专业版或企业版 64 位。如果您使用的是较早版本的操作系统，可以选择安装 Docker Toolbox ( [`https://docs.docker.com/toolbox/overview/`](https://docs.docker.com/toolbox/overview/) )。但请注意，Toolbox 并非完整的 Docker 体验。

## IntelliJ IDEA

在本书中，我们将使用 JetBrains IntelliJ IDEA 作为我们首选的 IDE。不过，任何 IDE 都可以使用，如果您已经安装了某个 IDE 并且习惯使用，请随意使用。如果您想使用 IntelliJ，则请继续阅读；否则，请跳至下一节。

### 说明

本书中所有 IDE 的截图均来自 Mac 上的 `IntelliJ`。但这并不妨碍你使用其他 IDE。无论你使用何种工具，所有代码示例的运行效果都是一样的。

`JetBrains` 提供了 `IntelliJ` 的免费社区版，可从以下网址下载：[`www.jetbrains.com/idea/download/`](http://www.jetbrains.com/idea/download/)。有两个可下载版本：试用版和社区版，如图 I-5 所示。

![../images/464323_1_En_BookFrontmatter_Fig5_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig5_HTML.jpg)

**图 I-5** JetBrains 网站上的 IntelliJ 下载页面

社区版的功能足够你完成本书及后续的学习。请下载此版本，并按照常规方式进行安装。安装并启动后，你将看到“欢迎使用 IntelliJ IDEA”屏幕，如图 I-6 所示。如果看到此屏幕，说明安装成功，你可以继续阅读下一节。

![../images/464323_1_En_BookFrontmatter_Fig6_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig6_HTML.jpg)

**图 I-6** 首次启动 IntelliJ 时的欢迎屏幕

### CI/CD 平台

为了展示如何构建与平台无关的流水线，我们需要一些平台来操作。我们将使用市场上两个较流行的平台：`Circle CI` 和 `Travis CI`。除了作为构建流水线的热门选择外，它们还通过软件即服务（`SaaS`）提供免费订阅。这一点很重要，这样你就可以在不花钱的情况下完成示例操作。另外，作为 `SaaS`，你无需担心下载和安装软件，这非常方便！

选择这两个平台的另一个原因是它们在用户界面和设置上差异很大。鉴于本书将演示一种与平台无关的流水线构建方法，这两个供应商很好地展示了这一点。

我们不会在这里介绍设置方法；这将在后面的第 4 章中介绍。目前，我们建议你访问它们的网站并稍微探索一下。我们很快就会回来介绍它们！

#### Circle CI

`Circle CI` 是一个很好的选择，因为它注册时提供了完全免费的选项。想了解更多信息，请访问以下网址：[`https://circleci.com/`](https://circleci.com/)。

#### Travis CI

`Travis CI` 是另一个不错的选择，也提供免费套餐。你可以在此处注册并了解更多信息：[`https://travis-ci.org/`](https://travis-ci.org/)。

#### 其他选项

如果你在 DevOps 领域工作了一段时间，就会知道市面上有很多平台可供选择。如果你是 DevOps 新手，也不用担心。如果你不喜欢某个供应商的产品，你会有很多其他选择。

本书介绍的内容适用于任何支持在 Docker 容器内运行命令的平台。如果你不喜欢本书中使用的平台，也完全可以改用其他平台。选择这些供应商是因为它们以优惠的价格（免费！）提供了出色的产品。此外，这些选项完全通过 `SaaS` 解决方案管理。这让你免去了处理安装的麻烦。不过，如果你愿意，也可以使用以下其他选项：

*   `JetBrains Teamcity TestDrive` ([`www.jetbrains.com/teamcity/`](http://www.jetbrains.com/teamcity/))：JetBrains 在云端提供 `Teamcity TestDrive` 的 60 天试用版。但是，`TestDrive` 旨在作为网络试用，不适合长期使用。试用期结束后，如果你喜欢该产品，则需下载使用。


*   `CloudBees Jenkins` ([`www.cloudbees.com/`](http://www.cloudbees.com/))：Jenkins 是 DevOps 领域的中坚力量，所以我们总不能将其从本书中省略。CloudBees 提供其托管式企业版产品的七天试用。这有一些限制。你需要使用公司提供的电子邮件地址才能注册，而且我提到只有七天了吗？

### Docker Hub 账户

你还需要一个 Docker Hub 账户。在示例中，你将构建自定义 Docker 镜像来执行构建和单元测试阶段，因此我们需要一个地方来存储这些镜像。Docker 在 Docker Hub 上提供免费账户。请访问 [`https://hub.docker.com/`](https://hub.docker.com/) 开始操作，如图 I-7 所示。

![../images/464323_1_En_BookFrontmatter_Fig7_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig7_HTML.jpg)

**图 I-7** Docker Hub 登录页面

填写登录页面上的表单，点击“注册”按钮，一切就准备就绪了。登录后，你可以通过“创建仓库”按钮创建新仓库，如图 I-8 所示。在向 Hub 推送任何镜像之前，你需要创建一个新仓库。

![../images/464323_1_En_BookFrontmatter_Fig8_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig8_HTML.jpg)

**图 I-8** 登录后的 Docker Hub 页面

### GitHub 账户

最后，你还需要一个 GitHub 账户。正如你在注册 Circle CI 和 VSTS 时注意到的，你最终需要将 GitHub 账户连接到这些服务。要创建账户，请访问 [`https://github.com/`](https://github.com/) 并填写主页上的表单，如图 I-9 所示。

![../images/464323_1_En_BookFrontmatter_Fig9_HTML.jpg](img/464323_1_En_BookFrontmatter_Fig9_HTML.jpg)

**图 I-9** GitHub 登录页面上的注册表单

注册后，你将进入主登录页面，在此可以创建新项目。目前你无需再做其他事情；你已经为接下来的示例做好了准备。

## 概述

本引言已为你后续阅读本书中的代码示例做好了准备。现在，你应该已经安装了所有必需的软件，并创建了所有必需的账户。虽然实际的编码和部署将在本书后面部分进行，但我鼓励你提前探索一下 Circle CI 和 VSTS。它们都有很多可用选项，在深入学习示例之前，最好先构建一个简单的“Hello World”部署。

接下来，我们将开始探讨传统的单体应用和流水线是如何限制你的。我们将探究它们为何会出现，以及它们如何阻碍应用的快速交付。

## 致谢

**布兰登·阿特金森**

写书是一项非常艰苦且耗时的工作。没有我的家人，尤其是我出色的妻子珍妮和可爱的孩子们的支持，我不可能完成这项工作。我还要感谢达拉斯与我一同踏上这段旅程。我尽力占据了你生活的主导权；现在你要夺回它了！我还要感谢克里斯·鲍尔斯，是他指引我走上 DevOps 这条路，并提供了实现这种模式的大部分愿景。

**达拉斯·爱德华兹**

没有家人持续的支持和鼓励，这件事是绝对不可能完成的。我非常感激你们每个人在我生命中扮演的角色。

我要感谢布兰登给我这个机会。我迫不及待地想看看你接下来会带我做什么！

最后，感谢我的妻子西拉：非常感谢你的所有建议，以及陪我度过所有不眠之夜。我已经证明了自己。

### 关于作者和技术审稿人

### 关于作者

### 关于技术审稿人
