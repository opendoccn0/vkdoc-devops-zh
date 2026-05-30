# Snowflake 快速入门

在本章中，我们将通过引导您完成账户注册流程，介绍如何快速上手 Snowflake。这包括选择 Snowflake 的云服务商、区域和版本。确定这些细节后，我们将提供连接其 Web 界面的基本要点。我们希望本章能帮助您快速入门，避免任何困惑，让您在几分钟内就能在 Web 界面上开始使用。

## 创建 Snowflake 账户

既然您已经了解了 Snowflake 数据云的基本差异，现在让我们通过创建您的 Snowflake 账户来开始吧。在您的 Web 浏览器中访问 [`https://signup.snowflake.com/`](https://signup.snowflake.com/) ，如图 2-1 所示。Snowflake 目前仍提供 400 美元的免费额度，有效期为 30 天。这使得您能非常方便地开始使用 Snowflake，并以零成本或低成本学习其基本知识。（这比过去必须购买和安装 Oracle、Netezza、Teradata 等系统要好得多。它也远比安装开源数据引擎更简单。）只需记住，在 30 天结束后，Snowflake 将开始向您收费。

![../images/513783_1_En_2_Chapter/513783_1_En_2_Fig1_HTML.png](img/513783_1_En_2_Fig1_HTML.png)

图 2-1：初始的 Snowflake 账户注册页面

让我们开始吧。填写您的详细信息：名字、姓氏、邮箱、公司和所在国家，然后点击`继续`按钮。下一个页面（图 2-2）会立即提示您选择版本、云服务商和区域。所有这些决策实际上都是相互关联的，因此我们来介绍一下版本、云平台和区域之间的主要区别。

![../images/513783_1_En_2_Chapter/513783_1_En_2_Fig2_HTML.png](img/513783_1_En_2_Fig2_HTML.png)

图 2-2：选择版本、云服务商和区域的表单

**注意：** 每个账户都归属于特定的云服务商和区域。目前，您只能在不同的区域之间移动数据。数据共享只能在同一区域内进行。在设计架构时，请务必考虑到这一点：如果您想在组织内轻松共享数据，则应在同一区域创建账户。如果不这样做，您将需要将数据复制到其他区域，并为此承担相应的复制云服务成本。

## 选择 Snowflake 版本

主要决策是选择要运行哪个 Snowflake 版本。主要区别在于与不同信用额度定价相关以及可用的功能特性。Snowflake 目前有四个版本。图 2-3 展示了当前可用的 Snowflake 数据云版本。

![../images/513783_1_En_2_Chapter/513783_1_En_2_Fig3_HTML.png](img/513783_1_En_2_Fig3_HTML.png)

图 2-3：Snowflake 版本概览

## Snowflake 版本概览

Snowflake 提供多个版本，它们定价不同，并提供不同级别和组合的功能特性。以下是可用的选择及其提供的功能描述：

* 尽管自助服务界面仅显示以上三个主要版本，但还有一个无法通过自助服务配置的额外版本。即虚拟私有 Snowflake (VPS) 版本。

* **虚拟私有 Snowflake (VPS) 版**：此版本中，Snowflake 通过提供一个完全隔离且独立于所有其他账户的 Snowflake 环境，来提供最高级别的安全性。这些 VPS 账户不会与 VPS 之外的任何账户共享任何资源。（此版本不提供自助配置。）有高度敏感数据需求和业务要求的组织通常选择此版本。由于使用独立的资源，这是价格最高的版本。但您必须认识到，在获得额外安全性的同时，这也限制了对其他任何账户和数据的访问。此外，VPS 账户使用不同的命名约定，并且具有不同的访问 URL 结构。此版本的主要区别在于，它为您的组织的数据系统提供了专用且隔离的元数据存储以及虚拟机服务器池。

  1. 客户管理的加密密钥（三重保密）

  2. 支持使用 AWS PrivateLink 或 Azure Private Link 安全地直接代理连接到您的其他本地数据中心或虚拟网络

  3. 支持 PHI 数据

  4. 支持 PCI DSS

* 如果您认为将来可能需要使用这些功能中的任何一项，我建议您在初始注册和试用时选择 Enterprise 版。只需注意，此版本通常比 Standard 版更贵。

* **Business Critical**：“Enterprise 版加上增强的安全性、数据保护以及数据库故障转移/回退。” 我们通常看到规模较大且需要更高安全性的客户会选择此版本。Business Critical 版的主要新增功能包括：

  1. 多集群虚拟仓库

  2. 搜索优化服务

  3. 物化视图

  4. 跨 Snowflake 账户的数据库故障转移和回退，用于业务连续性和灾难恢复

  5. 延长的时间旅行（目前最长 90 天）

  6. 加密数据的定期轮换密钥

  7. 列级安全

* **Standard 版**：“在功能、支持水平和成本之间取得了很好的平衡。” Standard 版是 Snowflake 的入门级产品。对于标准分析数据库用户来说，如果他们不需要 Enterprise 版及以上版本提供的功能，此产品可以很好地满足需求。这个成本最低的 Standard 版对许多企业来说实际上已经相当不错了。我在 Standard 版上做过大量数据工作，它们扩展性良好且性能出色。有些关键功能在 Standard 版上不可用，这可能会促使您选择其他版本，但对于标准工作负载，它表现得非常出色。任何因成本问题而无法负担像 Netezza、Teradata 和 Exadata 这样昂贵的本地标准系统的较小组织，都会对此版本易用性、扩展性和性能感到非常满意。

* **Enterprise 版**：“Standard 版加上 90 天时间旅行、多集群仓库和物化视图。” Enterprise 版实际上是 Snowflake 的主要产品，也是 Snowflake 销售团队销售给大多数组织的版本。Enterprise 版包含 Standard 版的所有功能，并增加了设置最长 90 天时间旅行、多集群仓库以及物化视图等其他企业级云服务的能力。这使得具有企业级需求的组织能够拥有更长的时间旅行、通过多集群虚拟仓库进行横向扩展的能力，以及搜索优化服务和物化视图等其他功能。Snowflake Enterprise 版的主要新增功能包括：

**注意：** 在较早的文档和文章中，您可能会看到对 Snowflake “Premier” 版的引用。该版本已被取消。

我们在此详细介绍了 Snowflake 版本，但 Snowflake 会持续进行更新和更改。关于 Snowflake 版本产品的最新信息，请参考此处：[`https://docs.snowflake.com/en/user-guide/intro-editions.html#overview-of-editions`](https://docs.snowflake.com/en/user-guide/intro-editions.html%2523overview-of-editions)。

## 选择云服务商和区域

### 选择云服务提供商

Snowflake 目前运行在以下三个独立的云服务平台上：

1.  Amazon Web Services (AWS)

2.  Microsoft Azure

3.  Google Cloud Platform

Snowflake 是完全基于云架构设计的，其初始版本在 2018 年 6 月之前仅能在 AWS 上运行。2018 年，Snowflake 公司重构了架构以使其能在 Azure 上运行。2019 年 6 月，Snowflake 在其 Snowflake 峰会上以预览版形式在 Google Cloud Platform 上发布。对最终用户而言，Snowflake 的界面和体验在大多数情况下几乎完全一致。当我第一次登录我的 Azure 测试版 Snowflake 实例时，从前端几乎看不出任何区别。但在后台，AWS 仍然是目前最成熟且应用最广泛的平台，因为 Snowflake 工程师从 2012 年起就在其上构建了初始版本。此外，如果您要求您的账户获得 HITRUST CSF 认证，在本书出版时，此认证仅适用于 AWS 和 Azure 区域。请参阅以下链接了解最新信息：

[`https://docs.snowflake.com/en/user-guide/intro-cloud-platforms.html#hitrust-csf-certification`](https://docs.snowflake.com/en/user-guide/intro-cloud-platforms.html%2523hitrust-csf-certification)

（Google Cloud Platform 上的 Snowflake 不支持 HITRUST CSF。）

您可能已经在使用这三个云服务提供商中的一个或多个来满足业务需求，并且已经做出了决定。从宏观角度来看，Snowflake 在任何云平台的前端工作方式几乎相同，只有以下几个细微差别。如果您是云平台新手，那么 Snowflake 对不同提供商的支持存在一些差异。

Azure Cloud 上的 Azure Private Link 存在某些限制。如果这对您来说是一项重要功能，请参考以下网址的最新信息：[`https://docs.snowflake.com/en/user-guide/privatelink-azure.html#label-pl-azure-reqs-limits`](https://docs.snowflake.com/en/user-guide/privatelink-azure.html%2523label-pl-azure-reqs-limits)。

此外，并非所有 Partner Connect 中的第三方工具都支持 Azure Cloud。

GCP 不提供类似 AWS PrivateLink 或 Azure Private Link 的服务来配置虚拟私有云之间的直接安全连接。GCP 上的 Snowflake 目前未获得 HITRUST CSF 认证。

### 选择区域

您已经选择了理想运行的目标云提供商。现在是选择区域的时候了。图 2-4 展示了当前可用的区域。大多数用户会根据所在地和业务需求来选择区域。目前，如果您需要将 Snowflake Data Cloud 托管在亚洲，则必须在 AWS 和 Azure 之间做出选择，因为 GCP 目前不支持任何亚洲区域。提供的提供商和区域经常会更新和变化。您可以在此处查看提供的最新区域：

![../images/513783_1_En_2_Chapter/513783_1_En_2_Fig4_HTML.png](img/513783_1_En_2_Fig4_HTML.png)

*图 2-4：云提供商中 Snowflake 支持的区域*

[`https://docs.snowflake.com/en/user-guide/intro-regions.html`](https://docs.snowflake.com/en/user-guide/intro-regions.html)

目前，如图 2-4 所示，Snowflake 在这三个特定的云提供商上支持这些区域。

### 了解 Snowflake 版本定价

截至本书出版时，Snowflake 的定价起始于以下每信用点（基于美元）的价格点。

- 标准版 - 2 美元/信用点
- 企业版 - 3 美元/信用点
- 业务关键版 - 4 美元/信用点

定价取决于具体区域。如需最新定价，请参考 Snowflake 的定价页面。您只需提供您选择的版本、云提供商和区域，即可获得最新价格（`www.snowflake.com/pricing/`）。

Snowflake 目前提供两种购买其数据软件即服务（DSaaS）的方式：按需购买或预购容量。Snowflake 销售团队专注于销售特定期限的预购容量计划，并根据购买规模及协议期限提供协商定价。

## 立即连接 Snowflake

一旦您选择了 Snowflake 版本、云提供商和区域，并点击“开始”，您将进入一个类似图 2-5 的屏幕。

![../images/513783_1_En_2_Chapter/513783_1_En_2_Fig5_HTML.png](img/513783_1_En_2_Fig5_HTML.png)

*图 2-5：Snowflake 账户注册确认屏幕*

同时，您会收到一封主题为“激活您的 Snowflake 账户”的电子邮件。这封邮件会按标准流程请求您确认电子邮件并激活账户。点击“激活”后，您将进入一个可以创建初始用户名和密码的屏幕，类似于图 2-6。

![../images/513783_1_En_2_Chapter/513783_1_En_2_Fig6_HTML.png](img/513783_1_En_2_Fig6_HTML.png)

*图 2-6：Snowflake 初始设置屏幕*

Snowflake 支持最流行的浏览器，如 Chrome、Safari、Firefox、Opera 和 Edge。如果您遇到任何问题，以下是具体的版本要求：

[`https://docs.snowflake.com/en/user-guide/setup.html#browser-requirements`](https://docs.snowflake.com/en/user-guide/setup.html%2523browser-requirements)

### 初始 Web 视图

如果一切顺利，那么大约一分钟内，您就可以在 Snowflake 上启动并运行了！（如果您过去曾安装过数据库或设置过本地数据库，您会对启动运行并查询数据的速度之快感到惊讶。）图 2-7 展示了 Snowflake 初始 Web 界面的样子。

Snowflake 在其“开始了解 Snowflake”资料方面做得相当不错。如果您熟悉 SQL，那么通过使用他们的“欢迎使用 Snowflake”教程（例如“在工作表中运行查询”）来试用 Snowflake 是一个非常棒的方法。如果您想从这里快速开始使用 Web 界面，请跳到第 4 章，我们将深入介绍当前版本的 Snowflake 可视化 Web 界面。

> **提示**
>
> 当您进行自助服务注册和配置时，系统会为您的账户创建一个随机 URL，该 URL 取决于您选择的云提供商和区域。我们建议您立即在浏览器中将其加入书签，以免忘记。如果您想将这个名称更改为自定义的、与您公司相关的名称，则需要联系 Snowflake 运营部门。

### 初始 Snowflake 账号 URL

在图 2-7 中，本示例发送的初始 Snowflake 账号 URL 如下所示：

![../images/513783_1_En_2_Chapter/513783_1_En_2_Fig7_HTML.png](img/513783_1_En_2_Fig7_HTML.png)

图 2-7

Snowflake 登录后的首屏

`https://dx13010.us-central1.gcp.snowflakecomputing.com`

URL 结构的每个部分都对应您填写前述账号注册表单时所做的初始决定。我们来解析一下这个 URL 结构：

`https://dx13010.us-central1.gcp.snowflakecomputing.com`

- 账号区域唯一标识符：`dx13010`
- Snowflake 账号区域：`us-central1`
- Snowflake 云提供商：`gcp`（谷歌云提供商）

对于大多数 Snowflake 容量客户而言，其唯一标识符通常设置为客户的公司名称或其缩写。不过，就这个快速入门示例而言，`dx13010` 是为我设置的一个随机唯一标识符。其余字段将反映您所选择的区域和云提供商。目前共有三个云提供商标识符：`aws`（亚马逊云服务）、`azure`（微软 Azure）和 `gcp`（谷歌云平台）。另外请注意，对于 Snowflake AWS 西部区域（俄勒冈州），没有区域或云提供商标识符。这是 Snowflake 的第一个区域，他们去掉了区域和云提供商标识符。

### Snowflake Web 界面

Snowflake 的 Web 界面是最简单的初始连接方式。当您完成自助注册流程后，从电子邮件激活账号时，便会直接进入该界面。Snowflake 的销售工程师或运营人员会为您创建一个账号。然后，您就可以立即使用这个功能完备的 Web 界面登录。我们还将分别在第 4 章和第 5 章中深入介绍 Snowflake 的两套 Web 界面——经典控制台和 Snowsight，让您了解所有 Snowflake 界面要点。

## 总结

在本章中，我们详细介绍了如何快速上手使用 Snowflake。我们希望这能让您通过创建试用账号，在几分钟内快速上手，轻松选择云提供商、版本和区域，从而迅速体验 Snowflake。账号创建完成后，您就可以跳转到 Web 界面，开始创建对象和加载数据。您可以跳到第 4 章或第 5 章继续了解 Web 界面，或者跳到第 12 章了解如何轻松开始加载示例数据集。