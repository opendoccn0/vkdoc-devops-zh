# 1. 规划 Team Foundation Server

本章探讨建立稳固的 Team Foundation Server (TFS) 环境所需考虑的事项，包括以下内容：

- 常规安装要求
- 所需的帐户和权限
- 正确调整环境规模
- 支持的操作系统要求
- 特定的 SharePoint 要求
- SQL Server 要求
- 所需的端口
- 语言考量

## 开始之前

通过使用 Team Foundation Server 2013，团队可以提高效率、加快速度，并从一个小组扩展到更大的团队，而无需担心现有工具集无法满足需求。我假设您已具备一个可正常运行的网络和 Windows Server 安装，以涵盖安装所需的基础架构部分。另外，有必要指出，本书基于 2014 年 8 月 4 日发布的 Team Foundation Server 2013 Update 3。因此，如果您使用的是不同版本，请在开始前务必仔细核对相应版本的各项要求。

### Team Foundation Server 2013 版本

Team Foundation Server 2013 (TFS 2013) 可通过多种渠道获得，价格不一，而且就在我撰写本文时，微软可能又会新增另一种途径。一些常见的获取方式包括免费获取（Team Foundation Server 2013 Express 对最多五名用户免费）、Microsoft Developer Network (MSDN) 订阅，以及各种 Microsoft 批量许可计划。如果您不想在组织内部托管服务器端组件，另一种选择是使用 Visual Studio Online。不确定哪种方式适合您？最好的办法是首先下载并阅读 Visual Studio 2015 和 MSDN 许可白皮书，该白皮书可在 [`www.microsoft.com/en-us/download/details.aspx?id=13350`](http://www.microsoft.com/en-us/download/details.aspx?id=13350) 获取。

### TFS 架构概述

由于 TFS 涉及众多组件，我想为您展示一张示意图，说明各个部分如何组合在一起。为了避免收到大量抱怨的邮件，我先声明这是一个简化的图表，可能会遗漏某些人喜爱的功能。不过，主要的组件都已涵盖在内。目的是让读者更好地理解所讨论的内容在 TFS 整体架构中的位置。

此外，还有多种部署选项会影响架构的最终形态，例如横向扩展的服务器和高可用性 (HA) 数据库选项（见图 1-1）。尽管如此，随着您阅读本书的深入，此图仍可作为良好的通用参考。

![A978-1-4842-0571-6_1_Fig1_HTML.jpg](img/A978-1-4842-0571-6_1_Fig1_HTML.jpg)

图 1-1. TFS 架构参考

## 安装注意事项

您需要收集一些信息，并需要确保某些配置任务已正确完成。在此，我将介绍系统要求，并提供一个方便的核对清单，以便您在急切想要开始时，无需四处查找关键信息。

### 基本要求

此版本的一项“新”要求是 64 位服务器操作系统 (OS)。我知道这对所有人来说确实不是“新”闻了，但如果您有一段时间没有安装或升级过操作系统，这可能会让您感到意外。此外，您可能需要不同的硬件来支持 64 位操作系统（请咨询您的硬件制造商）。如果您属于这种情况，那么现在您可能已经找到了订购新服务器的理由。

您可能之前没有理由升级操作系统，但要运行 TFS，您需要一台 64 位服务器。运行 TFS 正是升级操作系统的绝佳理由！近期我频繁被问到的另一个问题是，（本例中的 Team Foundation Server 2015）是否支持 Server Core 安装。答案是：不支持。（有关核心安装选项的更多信息，请访问 [`http://technet.microsoft.com/en-us/library/cc771345(v=ws.10).aspx`](http://technet.microsoft.com/en-us/library/cc771345(v=ws.10).aspx)。）这些选项无法满足 TFS 的需求。

### 安装核对清单

以下是一个核对清单，用于确保您已掌握开始所需的基本信息。请在本章中引用表 1-1，因为在后续章节中，您将在大多数章节中重复使用这里的信息。

表 1-1. Team Foundation Server 2015 安装和配置核对清单

| 详细信息 | 安装参数 |
| --- | --- |
| 每个相关服务器的服务器名称：<br>• `TEAMFOUNDATION2015`（或者，如果是升级，则为旧的 Team Foundation Server 和新服务器）<br>• Active Directory 域 / 域控制器<br>• SQL Server（如果是独立的）<br>• SQL Reporting Services 服务器（如果是独立的）<br>• SharePoint 服务器（如果是独立的）<br>有关此环境的其他要求，请参阅本章中的“Active Directory”和“支持的操作系统要求”部分。如果您的计划系统不符合规范，请先纠正，然后再继续。 | `TFS Server`<br>`Active Directory Domain`<br>`Domain Controller`<br>`SQL Server`<br>`SQL Reporting Services Server`<br>`SharePoint Server` |
| 服务帐户名称和登录信息。在完成本书任务时，您需要随时准备好这些信息。如果您正在创建这些帐户，请同时参阅本章中的“帐户和权限”部分，以确保权限设置正确。在简单的单服务器环境中，您可以选择为所有服务使用一个帐户，例如 `TFSSERVICE`。您需要这些基本帐户来进行安装和操作（请参阅“帐户和权限”部分）。我经常收到的一个问题是：“我真的需要给我的帐户起这样的名字吗？” 答案是不需要。但如果您这样做，将使您的工作更轻松，因为在大多数 Microsoft 文档和本书中，这些帐户都以这种方式引用。但如果您不这样做，这里有一个方便的地方来列出等效名称：<br>`TFSREPORTS` – 报告读取器帐户<br>`TFSSERVICE` – 服务器服务帐户<br>`TFSBUILD` – 用于生成服务<br>`TFSPROXY` – 用于代理服务<br>您还需要为其他支持软件提供这些帐户（请参阅“帐户和权限”部分，但这些通常是用户帐户）：<br>`WSSSERVICE` – 用于 SharePoint<br>`SQLSERVICE` – 用于 SQL Server | `TFSREPORTS`<br>`TFSSERVICE`<br>`TFSBUILD`<br>`TFSPROXY`<br>`WSSSERVICE`<br>`SQLSERVICE` |
| Visual Studio Team Foundation Server 2015。您在稍后的安装过程中会用到它。现在，只需从 MSDN 中找到 Team Foundation Server 2015 DVD 或 ISO 文件。 | 安装介质 / ISO |

### 帐户与权限

安装和运行 Team Foundation Server 需要多个帐户。由于我收到的问题中，最多的情况其根本原因最终都归于权限问题，我建议你仔细阅读本节，不要试图走捷径。此外，除非你正在进行帐户已建立并运行了一段时间的升级，否则我建议你创建新帐户，而不要重复使用旧帐户，尤其是在企业级安装中。

你可能会问为什么？原因如下：首先，人们往往会随着时间的推移，有意或无意地调整帐户的安全设置和权限（例如，为了让某个服务运行而赋予其域管理员权限，然后忘记将其恢复）；或者如果你的 IT 安全组会扫描特权帐户并根据上次登录日期进行权限回收（我曾在一家大型国防承包商工作，这是常态；这让我头疼了好几天）。使用新帐户可以避免这些问题。

另外，如果没有免责声明，本节内容也是不完整的：这些建议应该适用于大多数情况。如果你在安全要求极其严格的环境中构建大规模横向扩展环境，可能需要做一些额外调整以符合这些规则。此外，用户帐户可以是域帐户（推荐）或本地帐户。但是，如果你在工作组中安装组件，则必须使用本地用户帐户。以下名称仅为建议。并不是必须使用特定名称，但如果你不这样做，请务必记录你使用的名称，因为从现在起我将引用建议名称。

表 1-2 提供了用户和服务帐户列表，包括对其用途的描述。

表 1-2. TFS 帐户权限

| 使用位置 | 建议名称（你会发现微软以此名称引用） | 权限要求 | 备注 |
| --- | --- | --- | --- |
| 安装/维护用户帐户 | `TFSADMIN` | 安装用的服务器上拥有完全系统管理员权限。 | 如果你在大型 IT 部门并请求此权限，可能会遇到一些阻力。但为了确保安装顺利进行，强烈建议使用。 |
| 报表 | `TFSREPORTS` | 一个具有“允许本地登录”权限的用户帐户。此帐户也被称为报表读取者帐户，因为它正是执行此功能。这不应是一个管理员帐户。 | 安装过程中会提示你输入此帐户。你不能为报表读取者帐户指定内置帐户。 |


| Team Foundation Server | `TFSSERVICE` | 可以使用内置帐户或用户帐户。如果使用用户帐户，它必须具有“作为服务登录”权限。如果 SharePoint 站点未与 Team Foundation Server 一起安装，你需要将 `TFSSERVICE` 添加到 SharePoint 管理中心站点的场管理员组。 | 不要使用你用来安装 Team Foundation Server 的帐户作为 `TFSSERVICE` 的帐户。如果此安装将使用报表，你需要将 `TFSSERVICE` 添加到运行 SQL Server Reporting Services 的服务器上的内容管理器角色。安装时默认情况下会使用网络服务帐户。这通常可以正常工作。 |

| Team Foundation Build | `TFSBUILD` | 可以是内置帐户或用户帐户。如果是用户帐户，请确保它具有“作为服务登录”权限。 |   |

| Team Foundation Server 代理 | `TFSPROXY` | 可以是内置帐户或用户帐户。如果是用户帐户，请确保它具有“作为服务登录”权限。 | 仅在代理安装中使用，但最好准备好，以备你决定部署此组件。 |

| SharePoint 产品 | `WSSSERVICE` | 必须是用户帐户。 | 如果你使用默认选项安装 Team Foundation Server，此帐户将与报表读取者帐户相同。注意：它也是 SharePoint 管理中心站点应用程序池的标识。 |

| SQL Server | `SQLSERVICE` | 可以是内置帐户或用户帐户。如果是用户帐户，请确保它具有“作为服务登录”权限。 | 此帐户没有特定的 TFS 要求；只需确保 SQL Server 在安装时正常运行即可。 |

| 发布管理服务器 | `RMSERVER` | 用于 Internet 信息服务 (IIS) 中应用程序池和发布管理监视器 Windows 服务的标识。 | 安装时默认情况下会使用网络服务帐户。这通常可以正常工作。 |

| 发布管理服务器 | `DEPLOY` | 此帐户用于配置环境中的计算机，因此它需要拥有执行此操作所需的任何权限。大多数情况下，它需要属于管理员组。 | 如果此帐户需要访问网络上的生成，请确保它可以访问你在生成中指定的网络放置位置。 |

| 发布管理服务器（连接到 TFS） | `RMTFS` | 这是一个 TFS 用户，是项目集合管理员组的成员。将“代表他人发出请求”设置为“允许”。 | 还不确定这具体是做什么用的？不用担心，我们稍后会再次提到，而且你可能根本不需要它。 |

### 支持的操作系统要求

如果说有什么变化，那就是随着某些平台的淘汰，此版本支持的操作系统更加严格了。你可以使用：

**服务器操作系统**（不支持 Server Core 安装）：

*   64 位版本的 Windows Server 2012 R2（Essentials、Standard、Datacenter）

*   64 位版本的 Windows Server 2012

*   64 位版本的 Windows Server 2008 R2（Standard、Enterprise、Datacenter）

*   Windows Small Business Server 2011（Standard、Essentials、Premium Add-On）

为了保持理智，如果你选择使用 SBS 路线，请确保计算完全配置的 SBS 服务器及其所有组件（Exchange 等），然后将 Team Foundation Server 的需求添加到这些需求中。更好的做法是在部署中使用它，但不要将其作为单服务器 TFS 解决方案。

对于在 Windows Server 2008 R2 上安装 TFS 或 SQL Server，需要安装 .NET Framework 3.5。在 Windows Server 2008 R2 上，你可以通过服务器管理器中的“添加功能向导”安装 .NET Framework 3.5。

**支持的客户端操作系统要求：**

*   Windows 8.1（Basic、Professional、Enterprise）

*   Windows 8

*   Windows 7（Home Premium、Professional、Enterprise、Ultimate，最低 SP1）

最好仅将客户端操作系统用作概念验证的测试安装。你将无法安装 SharePoint、Reporting 或 `TFSProxy`。这对你意味着什么？没有用于协作的网站，没有 HTML 项目报表，也无法代理源文件。任何生产用途都应迁移到上述服务器操作系统。当我看到关于“性能问题”的提问，却发现有人在使用客户端操作系统时，总是感到惊讶。此外，客户端操作系统不支持“标准”安装，因为它会安装 SharePoint。我说服你放弃为了省钱而在客户端操作系统上尝试此操作了吗？很好。
