# 2. 认识 Azure 与 Visual Studio Team Services

DevOps 是人员、流程与产品的有机结合，能够持续向终端用户交付价值。企业提供人员，微软则协助你定义流程并提供卓越的产品组合。微软 DevOps 工具链的基础是 `Team Foundation Server (TFS)` 和 `Visual Studio Team Services`。这是一套完整的解决方案，助力你实施 DevOps。

`Team Foundation Server` 可部署在你自己的本地服务器或云环境虚拟机中。你负责配置环境、执行维护，并拥有完全控制权。微软还推出了 `Team Foundation Server` 的新形态——`VS Team Services`。`VS Team Services` 运行于名为 `Microsoft Azure` 的微软云平台之上。本书示例均使用 `VS Team Services`，但若你已部署本地环境，同样可使用 `Team Foundation Server`。

本章将带你了解云服务，特别是 `Microsoft Azure`。你将学会如何使用 `Azure`，并能够阐述使用云服务的优势。随后，你将开始使用 `VS Team Services`。你将能就 `Azure` 和 `VS Team Services` 的安全性进行深入探讨，并根据自身情况做出明智决策。

## 认识微软云：Azure

你的公司是如何托管应用程序的？可能公司正在自行管理基础设施，部署在数据中心或自有空间内。或许你正从专业公司租用服务器，由其负责配置和维护环境。

当需要部署新应用时，你会规划所需服务器数量及配置规格，然后向内部或外部托管方提交请求。经过数天、数周甚至数月后，服务器交付并投入使用。随后你按固定价格购买或租赁这些服务器。

在我合作过的大多数公司中，这类托管方式颇为常见。审视这些步骤，你会立刻发现一些弊端：若想根据负载动态扩展容量怎么办？只想运行少量服务器进行实验怎么办？能否按实际用量付费？为何要为仅承载 Web 应用的场景运行完整服务器？

事实证明，在定价和容量方面的灵活性，对试图实施 DevOps 的企业而言是巨大优势——这正是云服务所能提供的。

### IaaS、PaaS 与 SaaS

`Microsoft Azure` 为您提供了近乎无限的资源。您可以使用这些资源，如服务器或存储空间，并仅按使用量付费。这意味着，您可以将基础设施视为一种服务。请求一台虚拟机只需几分钟。使用存储时，您只需为实际用量付费。当您不再需要某项资源时，停止使用它，也便停止付费。

那么，`Azure` 为您提供了哪些资源呢？您可以将所有 `Azure` 资源归为两类：基础设施即服务 (`IaaS`) 和平台即服务 (`PaaS`)。

图 2-1 展示了 `IaaS` 与 `PaaS` 之间的区别。在 `IaaS` 和 `PaaS` 资源之上，还有软件即服务 (`SaaS`)。这些是由构建它们的公司维护的完整应用程序。

![A346706_1_En_2_Fig1_HTML.jpg](img/A346706_1_En_2_Fig1_HTML.jpg)

图 2-1. `Azure` 的 `IaaS`、`PaaS` 和 `SaaS` 组件

`IaaS` 处于服务器、网络和身份这一层。您无需担心底层基础设施。您不需要购买服务器、布线或处理硬件故障。`IaaS` 看起来就像典型的数据中心，区别在于 `Azure IaaS` 提供了完全的自助服务，并允许您按分钟付费。

`PaaS` 具有更高的抽象级别。使用 `IaaS`，您仍然需要运行操作系统 (`OS`)、安装更新并管理实际的虚拟机。而 `PaaS` 则无需您操心这些事情。以 `SQL Azure` 为例。您无需安装一台或多台运行 `SQL Server` 的服务器、配置账户、安全性、备份以及其他所有事宜，直接使用 `SQL Azure` 即可。`Azure` 会自动为您创建数据库服务器、安排备份，并确保您获得特定的性能特性。这比运行您自己的 `SQL Server` 实例要简单得多。

`PaaS` 的另一个例子是 `Azure Web` 应用，一个网站托管平台。`Azure` 完全为您管理底层机器、更新和可用性。您唯一需要做的就是创建一个新的 `Web` 应用，将您的网站发布上去，然后就完成了。管理 Internet 信息服务 (`IIS`)、操作系统、补丁和更新等事宜全部由 `Azure` 为您处理。如果一台机器崩溃，您的网站会自动在新机器上启动。因此，`Azure` 让您能够专注于构建应用程序，而无需担心基础设施。

### 安全性

谈到云，一个重要的讨论话题就是安全性。我的数据存储在哪里？谁对它负责？谁有权访问它？我能否迁出云端？这些是您需要根据自身具体情况来回答的重要问题。根据您构建的应用程序类型和存储的数据，您会有不同的要求。

微软深知安全性是组织迁移上云的关键顾虑。正因如此，微软采取了许多措施来保证您的数据安全。例如，微软采用了安全开发生命周期。这是一个公司范围内的强制性流程，将安全需求嵌入到整个软件生命周期中。`Azure` 提供了严格的身份和访问控制机制。双重身份验证、传输中和静态数据的加密、网络安全以及威胁管理都是微软安全方案的一部分。另一项有助于采用 `Azure` 的措施是其所用数据中心的全球覆盖范围。微软持续投资建设新的数据中心，甚至还提供用于政府用途的专用版本。

如果您想了解更多关于安全性和 `Azure` 的信息，可以访问 [`http://azure.microsoft.com/en-us/support/trust-center/`](http://azure.microsoft.com/en-us/support/trust-center/) 查找更多内容。如果您在一个受严格管控的组织中工作，不要从一开始就排斥 `Azure`。请调查您是否可以使用某些安全功能或其他选项来允许使用公有云。

如果事实证明这完全不可行，您也可以转向私有云解决方案。微软提供 `Azure Stack`，供希望在内部部署 `Azure` 功能的本地数据中心使用。这意味着您可以在自己的数据中心内运行一些 `IaaS` 和 `PaaS` 服务。微软确保在公有云和私有云中，应用程序的管理、配置和部署方式可以保持一致。

本书会大量使用 `Azure`。如果您想充分利用本书中的所有示例，则需要一个 `Azure` 订阅。您可以快速注册您自己的 `Azure` 账户。如果您拥有 `MSDN` 订阅，每个月可以免费获得 `Azure` 信用额度。否则，您可以注册试用版或即用即付的订阅，并使用信用卡支付。

如果您拥有 `MSDN` 订阅，请按照以下步骤操作：

-   前往 [`https://account.windowsazure.com/signup?offer=Azure_MSDN`](https://account.windowsazure.com/signup?offer=Azure_MSDN)。
-   接受条款。
-   点击“购买”。
-   等待注册过程完成。

如果您想创建一个为期一个月或支付 200 美元的免费试用版，请执行此步骤：

-   前往 [`http://azure.microsoft.com/en-us/pricing/free-trial/`](http://azure.microsoft.com/en-us/pricing/free-trial/)。
-   注册免费试用版。

要创建新的即用即付 `Azure` 订阅，请执行此步骤：

-   前往 [`http://azure.microsoft.com/en-us/pricing/purchase-options/`](http://azure.microsoft.com/en-us/pricing/purchase-options/)。
-   选择“即用即付”选项的“立即购买”。
-   完成注册流程。

除了这三种选项之外，您还可以通过企业协议 (`EA`) 购买 `Azure` 订阅。如果您是一家与微软签订了 `EA` 的企业组织，您应该使用该协议以折扣价购买 `Azure` 信用额度。

在使用 `Azure` 时，你将使用可通过 [`http://portal.azure.com`](http://portal.azure.com/) 访问的 `Azure` 门户。图 2-2 展示了 `Azure` 门户。你可以看到遍布全球的丰富数据中心。你还可以看到一个磁贴，显示我的 `MSDN` 订阅额度剩余多少，以及一个指向市场和帮助与支持的链接。你可以通过点击左上角的绿色加号图标来创建新资源。这将打开一个边栏选项卡（`Azure` 中不同部分的称呼），让你选择资源类别。例如，虚拟机属于计算（`Compute`）类别。图 2-3 显示了创建新虚拟机需要配置的设置。输入设置后，你只需点击“创建”即可。创建新虚拟机的实际过程需要几分钟。完成后，你可以导航到虚拟机的边栏选项卡来管理设置、启动和停止机器。你还可以设置远程桌面连接，以便从自己的 `PC` 使用新机器的用户界面。

![A346706_1_En_2_Fig3_HTML.jpg](img/A346706_1_En_2_Fig3_HTML.jpg)

图 2-3. 创建新虚拟机时需要配置一些设置

![A346706_1_En_2_Fig2_HTML.jpg](img/A346706_1_En_2_Fig2_HTML.jpg)

图 2-2. `Azure` 门户

需要理解的重要一点是，你刚创建的虚拟机是按分钟计费的。这意味着如果让机器保持运行，你就要继续为其付费。通过选择“关机”选项（图 2-4），你可以关闭机器，停止为计算资源付费。你只需为虚拟机硬盘的存储支付少量费用。这只是 Azure 功能的一小部分。微软还创建了一个自动化服务，你可以用它来安排自动关闭资源。你可以在门户中创建从存储到机器学习等各种服务。你可以部署复杂的应用程序，或者将 Azure 用作开发/测试环境。

![A346706_1_En_2_Fig4_HTML.jpg](img/A346706_1_En_2_Fig4_HTML.jpg)

图 2-4. 你可以关闭机器以节省成本

### 使用 Visual Studio Team Services

在 Microsoft Azure 之上，微软构建了各种应用程序。诸如 Office 365、Yammer、Bing 和 Skype 等产品都运行在 Azure 之上，并作为服务提供给客户。VS Team Services 也是如此。Team Foundation Server 作为运行在 Azure 上的 SaaS 解决方案提供，称为 VS Team Services。你无需在本地安装 Team Foundation Server（意味着你必须配置服务器，然后安装 SQL Server、应用程序服务、构建服务器和其他组件），只需将所有这一切交给微软，直接使用 VS Team Services 即可。

VS Team Services 于 2013 年 6 月以预览版形式启动。2013 年 11 月，它作为普遍可用的服务发布。图 2-5 展示了 VS Team Services 的时间线及其名称变更。有时你会在文档中看到旧名称。VS Team Services 为你提供了将组织迁移到成熟的 DevOps 实施所需的所有工具。在本书中，你将了解 VS Team Services 的所有不同元素及其工作原理。

![A346706_1_En_2_Fig5_HTML.jpg](img/A346706_1_En_2_Fig5_HTML.jpg)

图 2-5. Visual Studio Team Services 的时间线

#### 安全性

与 Azure 一样，你需要了解使用 VS Team Services 时可选的安全选项。微软正努力确保 VS Team Services 拥有必要的认证和政策，使各种组织能够安全地使用它。

构建在 Azure 之上的一个巨大优势是，Azure 中所有内置的安全机制都会自动应用于 VS Team Services。身份管理、DDoS 保护和数据复制等都是 Azure 基础设施的一部分，并被 VS Team Services 所使用。微软也在为 VS Team Services 争取认证。2015 年初，微软获得了 ISO 27001（信息安全管理）认证。微软持续投资于更多认证。

微软自身也使用 VS Team Services 进行开发。开发 Visual Studio 和 VS Team Services 的开发者部门已从本地 TFS 迁移到 VS Team Services。微软积极跟踪并修复 VS Team Services 上发生的任何问题。你可以关注 VS Team Services 的 Twitter 账号 (`@vsonline`) 和服务博客 ([`http://blogs.msdn.com/b/vsoservice/`](http://blogs.msdn.com/b/vsoservice/)) 以了解问题和更新信息。你也可以在 Visual Studio IDE 中安装 News for Visual Studio 插件 ([`https://visualstudiogallery.msdn.microsoft.com/ace247af-962d-41a2-b6a3-7b0510690bf6`](https://visualstudiogallery.msdn.microsoft.com/ace247af-962d-41a2-b6a3-7b0510690bf6))。这让你能直接在 IDE 中获取新闻。

微软对其服务质量非常公开透明。每当发生严重事件时，微软都会发布根本原因分析。这由负责 VS Team Services 的副总裁 Brian Harry 完成。这些报告包含问题的详细信息，例如发生的原因以及微软为防止问题再次发生所采取的步骤。所有这些工作都是为了改进服务并确保你可以信任 VS Team Services（有关更多信息，请参见 [`http://aka.ms/VSOSecurity`](http://aka.ms/VSOSecurity)）。

你可以通过访问 [`http://visualstudio.com`](http://visualstudio.com/) 来创建 VS Team Services 帐户。图 2-6 展示了登录页面。请注意页面中间有免费入门的选项。你只需使用 Microsoft 帐户登录，并为你的帐户起个名称即可。你的帐户将获得一个格式为 `https://<你的帐户名>.visualstudio.com` 的 URL。你需要选择一种源代码管理类型（Git 或 Team Foundation 版本控制）。现在，只需选择默认选项即可。在涵盖版本控制的第 7 章中，你将了解这些区别以及如何选择。你还可以为 VS Team Services 帐户选择一个位置。这是将存储你帐户数据的 Azure 数据中心。此设置默认为离你最近的位置。

![A346706_1_En_2_Fig6_HTML.jpg](img/A346706_1_En_2_Fig6_HTML.jpg)

图 2-6. Visual Studio 网站提供对 VS Team Services 帐户、文档和其他资源的访问

### 培训的必要性

由于敏捷、DevOps 和 ALM 实施带来的巨大影响，我目睹了许多实施以失败告终。公司在涉及 DevOps 时往往看不到全局。他们只专注于安装一些工具，然后强迫团队使用这些工具。Azure 和 VS Team Services 是帮助组织实施 DevOps 的出色工具。但是，如果没有关于如何使用这些工具以及推动文化变革方面的适当培训，你的 DevOps 实施注定会失败。

不要以为拥有一个 Azure 订阅和一个 VS Team Services 帐户就足够了。请确保你团队中的每个成员都接受过使用这些工具的培训。如果你在培训中加入多学科任务，你将打破孤岛，与整个团队协同工作。这将使你获得 Azure 和 VS Team Services 所能提供的全部优势。

### 总结

本章介绍了 Microsoft Azure 和 VS Team Services。现在你已经了解了 IaaS、PaaS 和 SaaS 之间的区别。你看到了创建虚拟机这类资源是多么简单。你还了解到 VS Team Services 是 Microsoft 在 Azure 之上运行的 Team Foundation Server 的 SaaS 产品。最后，你学习了如何创建一个帐户。

至此，介绍部分结束。在接下来的章节中，你将更深入地探索 VS Team Services 和 Azure，并学习如何使用这些工具实现 DevOps 流程。