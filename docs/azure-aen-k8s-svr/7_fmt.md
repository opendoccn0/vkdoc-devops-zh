# 七、Azure Arc 服务器的法规和安全合规性

在前一章“混合服务器监控解决方案”中，您构建了基于 Azure 的服务器管理功能。现在，您可以使用 Azure Monitor 对 Azure 虚拟机和 Azure Arc 服务器执行经济高效的服务器基础架构监控。利用 Azure 管理投资的一个平行且重要的机会是存在的:实现对监管和安全框架的遵从。本书中详细介绍的 Azure Arc 和微软监控代理以及 Azure 策略操作也是采用最佳实践微软企业安全解决方案的基础。

在这一章中，我们将展示 Azure Arc 代理如何与 Microsoft Defender for Cloud 进行通信，以提供可靠的实质性安全覆盖，包括集成的漏洞扫描。然后，您将了解 Microsoft Sentinel 如何作为一个解决方案安装在 Azure Log Analytics 中，以便为混合资产创建最佳的现代安全事故和事件管理(SIEM)。

我们将通过查看 Azure Arc SQL Server 的安全方面来结束本章。您将了解 Azure Arc server 和 Azure Arc SQL Server 如何融入更大的 Microsoft Azure Arc 路线图，以统一管理混合资源，甚至包括 Azure Stack HCI(超融合基础架构)

## Microsoft Defender for Cloud for Azure Arc 服务器

微软使用 Azure 门户特性打包并交付其推荐的最佳实践和全面的企业安全解决方案:`Microsoft Defender for Cloud`。

*   在 Azure Arc 场景中，`Microsoft Defender for Cloud`是启用服务器工作负载保护的地方。

*   在这一章中，我们将重点介绍 Microsoft Defender for Cloud 的`法规遵从性`和`Microsoft Defender for Cloud for servers`组件。

### 微软云卫士

`Microsoft Defender for Cloud`是一个统一的基础设施安全管理系统，可为云中的混合工作负载`—`提供高级威胁保护，无论它们是否在 Azure 中`—`以及在本地。微软云卫士是 Azure 门户中的顶级控制台，如图 7-1 所示。

![img/506033_1_En_7_Fig1_HTML.jpg](img/506033_1_En_7_Fig1_HTML.jpg)

图 7-1

Microsoft Defender for Cloud 管理 Azure Arc 服务器上的工作负载保护

在了解 Microsoft Defender for Cloud 的作用时，与 Microsoft Defender for Cloud 类似的替代产品和竞争产品包括 Qualys Cloud Platform、AlienVault USM、Tripwire Enterprise、Nessus 和 Tenable.io。这些平台管理、协调和报告企业安全状况。这些产品包括或支持`云工作负载保护平台`(cwps)，用于保护公共云基础设施中的服务器工作负载。众所周知的 CWPPs 包括 Microsoft Defender for Cloud、Trend Micro Deep Security 和 Cloud One、VMware Carbon Black、Sophos Central 和 Palo Alto Networks Prisma Cloud。

实际上，Microsoft Defender for Cloud 是您的工具和朋友。使用它并依靠它来指导、关注和理解所有位置的所有平台的安全问题。如果你想在你的安全职责中进行尽职调查，你不能在微软 Defender for Cloud 的可用资源上投入太多。

Microsoft Defender for Cloud 将使用 Azure 策略与 Azure Arc 服务器进行交互。所应用的策略将与企业需要遵守的监管框架的适当控制相对应。这被称为`覆盖`或`保护`。Microsoft Defender for Cloud 覆盖适用于 Azure 订阅，然后 Microsoft Defender for Cloud 计划可以针对在覆盖的订阅中找到的“可保护的”资源类型启用。

### 面向云工作负载保护的 Microsoft Defender

Microsoft Defender for Cloud 的集成云工作负载保护平台(CWPP)，`Microsoft Defender for Cloud`，为 Azure 和混合资源及工作负载提供高级、智能的保护。注意图 7-1 中门户下部的微软云面卫士控件。

Microsoft Defender for Cloud 为特定的 Azure 资源类型提供安全警报和高级威胁保护，混合计算机是一种包含的资源类型。当谈到微软 Defender for Cloud 提供的基于 ARM 的安全保护时，Azure Arc 服务器是一等公民(与 Azure 虚拟机一起)。假设您正在将微软已经证明对其超大规模云安全有效的同一安全保护伞扩展到您自己的本地服务器。

图 7-2 是 Microsoft Defender for Cloud 的概述页面，并阐明了如何将各种各样的安全敏感资源(前三分之一)管理在一起，以生成跨平台安全警报的整合集合(中间三分之一)。下方三分之一的表面控制与 Microsoft Defender for Cloud 捆绑的`高级保护`附加功能。

![img/506033_1_En_7_Fig2_HTML.jpg](img/506033_1_En_7_Fig2_HTML.jpg)

图 7-2

Microsoft Defender for Cloud 是一个交付系统，用于向任何地方的服务器、应用和服务交付安全策略和实施

Microsoft Defender for Cloud 将您环境中的计算、数据和服务层抽象化，以便谨慎的`Microsoft Defender for Cloud`技术目标(合规性策略)可以跨这些异构资源类型应用:

*   面向服务器的云工作负载保护的 Microsoft Defender

*   Microsoft Defender for Cloud workload protection for App Service

*   面向存储的云工作负载保护 Microsoft Defender

*   Microsoft Defender for Cloud workload protection for SQL

*   用于 Kubernetes 的云工作负载保护的 Microsoft Defender

*   Microsoft Defender 为容器注册表提供云工作负载保护

*   Microsoft Defender for Cloud workload protection for Key Vault

*   用于资源管理器的云工作负载保护的 Microsoft Defender

*   Microsoft Defender for Cloud workload protection for DNS

### 面向服务器的微软云卫士

`Microsoft Defender for Cloud for servers`为 Windows 和 Linux 计算机增加了威胁检测和高级防御功能。作为一款产品，Microsoft Defender for Cloud workload protection for Servers 以前被称为 Azure Security Center(ASC)Standard，您可以将术语`Azure Defender for Servers`和`ASC Standard`与 Microsoft Defender for Cloud workload protection for Servers 互换使用。

使用 Microsoft Defender for Cloud 的成本很低，主要是每台服务器每月 15 美元。这是微软云工作负载保护平台的成本，在当今的网络安全市场中，这是一个巨大的价值。in-Azure 服务器和 Azure Arc 服务器的成本是一样的。Microsoft Defender for Cloud 集成了这些 Azure 服务来监控和保护 Azure Arc 服务器:

*   `Microsoft Defender for Endpoint`的集成许可证(仅限 Windows):Microsoft Defender for Cloud for servers 包括 Microsoft Defender for Endpoint。它们共同提供全面的终端检测和响应(EDR)功能。

*   `虚拟机漏洞评估扫描`:微软 Defender for Cloud 附带的漏洞扫描器由 Qualys 提供支持。(我们将在本章的下一节“Microsoft Defender for Cloud 的集成漏洞评估解决方案”中详细介绍这一点)

*   **即时(JIT)虚拟机(VM)访问**:当您为服务器启用 Microsoft Defender for Cloud 时，您可以使用即时虚拟机访问来锁定虚拟机的入站流量，从而减少受攻击的风险，同时在需要时提供连接虚拟机的便捷访问。

*   **文件完整性监控(FIM)** :当您启用 Microsoft Defender for Cloud for servers 时，您可以使用 FIM 来验证 Windows 文件、Windows 注册表和 Linux 文件的完整性。

*   对于 Linux，Microsoft Defender for Cloud 通过使用通用 Linux 审计框架 `auditd` 从**台 Linux 机器**收集审计记录。Microsoft Defender for Cloud 将 `auditd` 包中的功能集成到日志分析代理中。Microsoft Defender for Cloud 还通过识别 IaaS Linux 虚拟机上托管的非托管容器或运行 Docker 容器的其他 Linux 机器来执行 **Docker 主机加固**。

*   **自适应应用控制(AAC)和自适应网络加固(ANH)** : AAC 是一种智能的自动化解决方案，用于为您的机器定义已知安全应用的“允许列表”。ANH 通过根据实际流量模式强化 NSG 规则，进一步提高了安全性。

### 为**服务器**部署 Microsoft Defender 云工作负载保护

若要在您的 Azure 订阅上启用 Microsoft Defender for Cloud:

![img/506033_1_En_7_Fig3_HTML.png](img/506033_1_En_7_Fig3_HTML.png)

图 7-3

打开*Microsoft Defender for Cloud*以在 Azure 订阅上启用*服务器工作负载保护*

1.  从微软云卫士的侧边栏中，选择**入门**(见图 7-3 )。

2.  *升级*选项卡列出了符合入职条件的订阅。

3.  从*选择订阅以启用*列表上的 Microsoft Defender for Cloud，选择要升级的订阅，然后单击**升级**按钮以启用 Microsoft Defender for Cloud。

### 角色和权限

让您的内部团队做好组织准备，开始使用 Microsoft Defender for Cloud 和 Azure 策略功能。要在生产中使用 Microsoft Defender for Cloud，您需要指定一个团队，负责从安全角度监控和治理 Azure 和非 Azure 环境。

*   为团队成员分配适合其工作的安全管理员、贡献者或读者角色。

*   就访问和使用解决方案对主要利益相关者和运营商进行培训。涵盖使用 Azure 门户、ARM 模板、Azure PowerShell、Azure CLI(命令行界面)和/或 REST API(视您的组织将如何操作 Microsoft Defender for Cloud 而定)。

Tip

只有两个 Azure RBAC 安全角色有权在订阅上启用 Microsoft Defender for Cloud:*所有者*和*安全管理员*。此外，*所有者*是唯一可以添加和分配法规遵从性标准的角色。

### 分配和自定义 Microsoft Defender for Cloud 默认策略

激活 Microsoft Defender for Cloud 向 Microsoft Defender for Cloud 资源提供商 *Microsoft 注册订阅。安全*。如果 Azure Security Benchmark policy initiative 既没有分配给订阅本身，也没有分配给层次结构中更高的管理组，此操作还会触发对订阅的 Azure Security Benchmark policy initiative 的分配。

#### Azure 安全基准

该默认策略将具有类似于“*ASC Default(subscription:2cb 51234-d53f-48 F3-1234-2 CFD 189 e 1234)*的名称 Microsoft 建议您检查此默认方案中的每个安全建议，以确定它们是否适用于您组织中的各种订阅和资源组。该政策将指派 *Azure 安全基准*倡议。

Azure Security Benchmark initiative 代表实现 Azure Security Benchmark v2 中定义的安全建议的策略和控件； [`https://aka.ms/azsecbm`见](https://aka.ms/azsecbm)。它是微软云默认策略倡议的捍卫者。该计划中有大约 200 个或更多的策略，包括检测没有安装日志分析代理的 Azure Arc 计算机的策略(图 7-4 )。

![img/506033_1_En_7_Fig4_HTML.png](img/506033_1_En_7_Fig4_HTML.png)

图 7-4

Azure 安全基准中的策略包括 Azure Arc 服务器

将 Azure 安全基准分配给包含您的 Azure Arc 服务器的订阅或资源组后，每个 Azure Arc 服务器将开始报告其合规状态。在 Azure 门户➤ Azure Arc 服务器➤运营➤策略刀片上显示了对该计划的总体遵从性和对该计划中每个特定策略的单独遵从性。

#### 评估政策合规性

如果你遵循了本书中的步骤，你的 Azure Arc 服务器已经被 *Enable Azure Monitor for VMs* 策略计划覆盖(参见第 6 “混合服务器监控解决方案”一章的“Azure 策略”部分)。在这种情况下，Azure Arc 服务器策略刀片可能看起来如图 7-5 所示。

![img/506033_1_En_7_Fig5_HTML.png](img/506033_1_En_7_Fig5_HTML.png)

图 7-5

分配给 Azure Arc 服务器的 Azure 安全基准

图 7-5 中的 Azure Arc 服务器符合*启用虚拟机 Azure 监控*策略，但不完全符合 *ASC 默认订阅*策略。点击 *ASC Default subscription* 计划，进入该计划中所有政策的列表。服务器不符合的策略排列在顶部(图 7-6 )。

![img/506033_1_En_7_Fig6_HTML.png](img/506033_1_En_7_Fig6_HTML.png)

图 7-6

分配给 Azure Arc 服务器的 Azure 安全基准

请注意图 7-6 的顶部，服务器仅不符合计划中 199 个策略中的一个。列表顶部是一个不合规的策略:*执行软件漏洞评估*。Azure Arc 服务器已经符合我们在图 7-4 中看到的日志分析代理策略，因为为虚拟机启用 Azure Monitor 计划包含相同的单独策略！您需要做的唯一额外的事情是部署一个漏洞评估，我们将在本章中讨论如何做，在“集成的漏洞评估”一节中。

Tip

使用合规性标准时，需要验证或设置一些参数，甚至包括 *ASC 默认值*。例如，CMMC 要求您声明哪些帐户应该属于本地管理组；然后，它进行审计，以确保只有这些帐户在本地管理组中。

### 选择行业标准并实现合规性

Azure 拥有业内最广泛、最深入的合规产品组合。Azure 合规产品是全球性的，有 60 多种产品特定于 20 多个地区和国家。Azure 也是为关键行业的特定需求而构建的，并符合 50 多种特定于保健、政府、金融、教育、制造和媒体行业的法规遵从性产品。超过 100 个 Azure 合规产品的完整列表可在以下网址找到:

[`https://docs.microsoft.com/en-us/azure/compliance/`](https://docs.microsoft.com/en-us/azure/compliance/)

这些合规产品的子集默认包含在 Microsoft Defender for Cloud 中，或者可以轻松导入到法规遵从性控制面板中，然后分配给订阅。使用 Microsoft Defender for Cloud 中的法规遵从性仪表板，您可以将您的资源配置与行业标准、法规和基准的要求进行比较。

将特定行业和地区要求转化为可操作和可审计的安全控制的能力是 Microsoft Defender for Cloud platform 的一项战略性增值。表 7-1 列出了每个类别的产品。

表 7-1

可出现在 Microsoft Defender for Cloud Compliance 控制面板上的监管框架

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"></colgroup> 

| 

现成的产品

 | 

可以添加预构建的产品

 |

| --- | --- |

| Azure 安全基准 | NIST SP 800-53 R4 和 171 R2 |

| PCI DSS 3.2.1 | 中国移动三级 |

| 国际标准化组织 27001 | UKO 和英国国民健康保险制度 |

| SOC TSP (SOC 2 类型 2) | 蓝色 CIS 1.1.0 和 1.3.0 |
| --- | --- |
|  | 加拿大联邦 PBMM |
|  | HIPAA HITRUST |
| **定制产品** | SWIFT CSP CSCF v2020 |
| *任何作为产品的定制方案* | ISO 27001:2013 |
|  | 新西兰 ISM 受限 |

要添加一个预构建的产品，禁用一个现成的产品，或者添加一个自定义计划，请导航到 Microsoft Defender for Cloud ➤云安全➤法规遵从性，然后单击**管理遵从性策略**按钮，如图 7-7 所示。

![img/506033_1_En_7_Fig7_HTML.jpg](img/506033_1_En_7_Fig7_HTML.jpg)

图 7-7

访问管理遵从性策略功能

您可以使用预构建的产品作为指南来构建自己的定制产品。自定义产品是一种自定义策略方案，包含构成合规性标准的所有单个策略。您的定制服务可能包括许多预构建的单独策略，以及您可能添加的一些额外的定制策略，以创建一个定制的策略组合，包括一些内置策略和一些定制策略。

Tip

在本书范围之外，但网络安全专业人士感兴趣的是另一个主要的微软安全解决方案:**微软合规管理器**，这是微软 365 合规中心内的一个端到端合规管理解决方案。通过以下网址了解更多信息:

[`https://docs.microsoft.com/en-us/microsoft-365/compliance/compliance-manager`](https://docs.microsoft.com/en-us/microsoft-365/compliance/compliance-manager)

### 评估法规遵从性

如果您想要咨询您的组织对其中一个“现成”标准的合规性，或者在您添加了预构建或自定义标准之后，请导航到 Microsoft Defender for Cloud ➤法规合规性，然后单击与您想要查看的产品对应的选项卡。图 7-8 显示，在分配 HIPAA HITRUST 标准后，27 台虚拟机和 Azure Arc 服务器中有 11 台缺少变更单，无法在生产部署前进行补丁测试和验证。

![img/506033_1_En_7_Fig8_HTML.png](img/506033_1_En_7_Fig8_HTML.png)

图 7-8

评估组织对特定法规标准控制的遵从性

一个单独的 Azure Arc 服务器将在 Azure Arc 服务器➤设置➤安全刀片上显示 Microsoft defender for cloud integration，如图 7-9 所示。列出了基于从启用的监管标准应用的策略的建议。如果此服务器在过去 21 天内涉及任何安全事件或警报，这将反映在此页面上。

![img/506033_1_En_7_Fig9_HTML.png](img/506033_1_En_7_Fig9_HTML.png)

图 7-9

`Microsoft Defender for Cloud` for servers，活跃在 Azure Arc 服务器上

Microsoft Defender for Cloud 看似简单的界面隐藏了一些非常强大的安全工具。点击建议部分下的`查看安全中心`中其他资源的其他建议链接，将打开一个新窗口，其中包含您不遵守的所有策略的交互式视图(图 7-10 )。

![img/506033_1_En_7_Fig10_HTML.png](img/506033_1_En_7_Fig10_HTML.png)

图 7-10

`Microsoft Defender for Cloud` 适用于 Azure Arc 服务器上的活动服务器

这一观点的强大之处在于，每一项具体建议对安全性的贡献将会得到评分。影响越严重，乘以需要补救的实例数量，就会得出一个数值，帮助您确定安全工作的优先级。通过这种方式，在分布式混合环境中实施企业安全的巨大任务变得更加容易实现。抓住每一个机会补救下一个影响最大的未减轻的安全风险，直到不存在为止。

### 创建合规例外

当您通过执行建议的操作来补救安全风险时，您会看到合规性仪表板报告`—`中的结果，因为您的合规性得分提高了(评估大约每 12 小时运行一次)。但是有些政策根本不适用于您的环境，或者在尽职调查后，被视为已知风险。在这些情况下，您可以创建特定策略的例外。

*   For policies that are built into Microsoft Defender for Cloud and included in the secure score, you can create exemptions for one or more resources directly in the portal as follows:

    ![img/506033_1_En_7_Fig11_HTML.png](img/506033_1_En_7_Fig11_HTML.png)

    图 7-11

    从特定建议中免除 Azure Arc 服务器

    1.  打开特定建议的“建议详细信息”页面，例如“日志分析代理应该安装在基于 Windows 的 Azure Arc 计算机上。”

    2.  从页面顶部的工具栏中选择**免税**(图 7-11 )。

    1.  单击刀片底部的豁免按钮；然后选择要豁免的资源。

    2.  选择*减轻或放弃*并点击**创建**按钮。

对于其他策略，您可以按照 Azure 策略豁免的说明，直接在策略本身中创建豁免。我们在第六章“混合服务器监控解决方案”的“Azure 策略:豁免”一节中介绍了这个过程

Tip

没有明确的方法来审查 Microsoft Defender for Cloud 的现有豁免。要复查您已创建的免税，请咨询➤保单拟定➤免税。请注意，将为资源和策略的每个适用合规标准创建一个豁免。

## 综合脆弱性评估

### 概观

Microsoft Defender for Cloud 中的集成漏洞扫描器具有巨大的价值，应该包含在您组织的网络防御计划中。一般来说，漏洞扫描器是一种发现其他实体(如网络和计算机)弱点的软件。在通常的实践中，它们用于识别和检测由基于网络的资产(如防火墙、web 服务器或应用服务器)中的错误配置或有缺陷的编程引起的漏洞。

#### 内部和外部漏洞扫描

想象一下在没有正确更新相关安全性的情况下，未能应用安全补丁或进行系统修改。这些罕见但可预测的情况为剥削创造了媒介。如果更多组织使用漏洞扫描器测试他们的环境，许多恶意入侵和勒索事件本来是可以避免的。因此，PCI DSS 11.2 以及其他法规遵从性框架要求以电子方式存储、处理和/或传输持卡人数据的组织运行内部和外部漏洞扫描。

PCI DSS 需要两种独立的漏洞扫描方法:内部和外部。外部漏洞扫描在您的网络外部执行(例如，在您的网络外围)，它可以识别网络结构中的已知弱点。内部漏洞扫描在您的网络中执行，它会查看同一网络中的其他主机以识别内部漏洞。

#### Microsoft Defender for 云和内部扫描

部署和使用与`Microsoft Defender for Cloud for servers`捆绑的集成漏洞扫描器，可以帮助您的组织在 Windows 和 Linux 服务器上实现内部扫描目标。这是通过将漏洞扫描卸载到 Qualys 云服务来实现的，如图 7-12 所示。

![img/506033_1_En_7_Fig12_HTML.jpg](img/506033_1_En_7_Fig12_HTML.jpg)

图 7-12

集成漏洞扫描器的工作原理。(来源:微软)

ASC 附带的漏洞扫描器由第三方服务提供商 **Qualys** 提供支持。Qualys 的扫描仪是业界领先的实时识别漏洞的工具。它仅适用于 Microsoft Defender 的服务器云工作负载保护。你不需要 Qualys 许可证，甚至不需要 Qualys 帐户`—`一切都在 Microsoft Defender for Cloud 中无缝处理。请注意，扫描仅针对运行代理的设备，没有“设备发现”或“无代理扫描”组件。

漏洞扫描器扩展工作流程如下(图 7-12 中编号的步骤):

1.  从 Microsoft Defender for Cloud 部署 Azure 策略以执行漏洞评估。

2.  Azure VMs 和 Azure Arc 服务器将遥测数据转发给定义区域中的 Qualys 云服务进行分析。

3.  Qualys 的云服务进行漏洞评估，并将其结果发送给微软云卫士。

4.  调查结果在 Microsoft Defender for Cloud 中报告，并将指导您的补救优先级和行动。

### 将集成扫描仪部署到您的 Azure Arc 服务器上

按照以下步骤开始使用 Qualys 漏洞扫描程序来扫描受 Microsoft Defender for Cloud 保护的服务器:

![img/506033_1_En_7_Fig15_HTML.png](img/506033_1_En_7_Fig15_HTML.png)

图 7-15

部署由 Qualys 支持的集成漏洞扫描器

1.  如图 7-15 所示，确认正在补救的资源数量以及您正在部署由 Qualys 提供支持的 Microsoft Defender for Cloud 集成漏洞扫描器(包含在 Microsoft Defender for Cloud workload protection for servers 中),然后单击**继续**。

![img/506033_1_En_7_Fig14_HTML.png](img/506033_1_En_7_Fig14_HTML.png)

图 7-14

选择接收漏洞检查解决方案的计算机

1.  在您的 Azure 门户中导航到➤微软云卫士主页。

2.  从 Microsoft Defender for Cloud 菜单中，打开**建议**页面。

3.  Type “vulnerability” in the Search recommendations box as shown in Figure 7-13. Locate and click on the recommendation “**A vulnerability assessment solution should be enabled on your virtual machines**.”

    *   请注意，对于建议，您的部分或全部计算机将被归类为*不健康资源*。此列表中的“不健康”表示可以将漏洞扫描程序部署到该计算机。

    *   您可能会看到一些被归类为*不适用资源*的计算机。此处列出的计算机不能部署漏洞扫描程序扩展。原因可能是它是 AKS 群集中的映像，它是虚拟机规模集(VMSS)的一部分，或者它没有运行集成漏洞扫描程序支持的操作系统之一。

    ![img/506033_1_En_7_Fig13_HTML.png](img/506033_1_En_7_Fig13_HTML.png)

    图 7-13

    找到将启用漏洞扫描的控件

4.  一个刀片将打开，列出不健康的资源，如图 7-14 所示。请注意，您的混合资产中的所有计算机将被统一列出——Windows 和 Linux、in-Azure 和 Azure Arc。从不健康的机器列表中，选择要接收漏洞评估解决方案的机器，然后单击**修复**按钮。

![img/506033_1_En_7_Fig16_HTML.png](img/506033_1_En_7_Fig16_HTML.png)

图 7-16

将 Windows 和 Linux Azure Arc 服务器纳入内置漏洞评估解决方案

1.  在修复资源页面，确认选择的资源是您想要加载到解决方案的服务器，点击**修复资源**按钮，如图 7-16 所示。

1.  *fix resources* 命令为每台机器启动提供者类型*Write servervulnerability assessment*的 Azure Resource Manager (ARM)部署。

    *   Windows 机器将安装 *WindowsAgent。ARM 部署安装的 AzureSecurityCenter* 扩展。对于 Linux 机器，这个扩展被命名为 *LinuxAgent。AzureSecurityCenter* 。

    *   你会在 Azure Arc 服务器的设置➤扩展页面上看到正在创建的扩展。你也可以在 Azure 订阅的活动日志(主页➤活动日志)中跟踪 ARM 部署的进度。

    *   Windows 计算机将在控制面板➤程序和功能中显示由 Qualys，Inc .发布的应用 **Qualys 云安全代理**。当你运行 *apt list - installed* 命令时，Linux 电脑会列出 **qualys-cloud-agent** 。

2.  成功部署扩展后，扫描会自动开始。扫描将每隔 4 小时运行一次。这个时间间隔是不可配置的。

Tip

目标机器必须能够与 Qualys 的云服务通信。如果您控制要扫描的服务器的 Internet 访问，请将以下 IP 添加到允许列表(HTTPS 协议，TCP 端口 443):

64 . 39 . 104 . 113-哪些美国数据中心

154.59.121.74—Qualys 的欧洲数据中心

如果机器在欧洲 Azure 地区，它的工件将在 Qualys 的欧洲数据中心处理。位于其他地方的机器的工件被发送到美国数据中心。

### 自动化大规模部署

上一节中的步骤“将集成扫描器部署到您的 Azure Arc 服务器”，可以根据需要随时手动重复，以保持所有生产服务器注册到解决方案中。对于较大的环境，有多种大规模自动化工具可用于部署解决方案。

#### Azure 资源管理器(ARM)

该方法可从微软 Defender for Cloud *推荐的* blade 获得。返回图 7-14 中的视图，在页面的*受影响资源*部分的正上方，在*修复步骤*部分，点击**查看修复逻辑**按钮。将显示*自动修复脚本内容*。内容是部署解决方案的 ARM 模板；将内容复制出来，用“.”保存为文本文件。JSON”扩展。对于您的组织喜欢的任何自动化解决方案，使用 JSON 格式的模板。

#### Azure 策略

将自定义策略**在此 GitHub URL 的虚拟机上部署 Qualys 漏洞评估解决方案**导入您的 Azure 订阅:

[`https://github.com/Azure/Azure-Security-Center/tree/master/Remediation%20scripts/Enable%20the%20built-in%20vulnerability%20assessment%20solution%20on%20virtual%20machines%20(powered%20by%20Qualys)/Azure%20Policy`](https://github.com/Azure/Azure-Security-Center/tree/master/Remediation%252520scripts/Enable%252520the%252520built-in%252520vulnerability%252520assessment%252520solution%252520on%252520virtual%252520machines%252520%2528powered%252520by%252520Qualys%2529/Azure%252520Policy)

您可以在 Azure 订阅、资源组或管理组级别分配此策略(如图 7-17 所示)。

![img/506033_1_En_7_Fig17_HTML.png](img/506033_1_En_7_Fig17_HTML.png)

图 7-17

分配此自定义 DeployIfNotExists 策略以启用将解决方案部署到计算机的修正任务

#### Azure PowerShell

使用**qualys-remediate-unhealthy-VMs . PS1**脚本为所有运行不正常的虚拟机部署扩展。要在新资源上安装，考虑用 Azure Automation 自动化脚本。该脚本查找 ASC 建议发现的所有不健康的机器，并执行 ARM 调用来部署解决方案。从以下 GitHub URL 下载脚本:

[`https://github.com/Azure/Azure-Security-Center/tree/main/Remediation%20scripts/Enable%20the%20built-in%20vulnerability%20assessment%20solution%20on%20virtual%20machines%20(powered%20by%20Qualys)/PowerShell`](https://github.com/Azure/Azure-Security-Center/tree/main/Remediation%2520scripts/Enable%2520the%2520built-in%2520vulnerability%2520assessment%2520solution%2520on%2520virtual%2520machines%2520%2528powered%2520by%2520Qualys%2529/PowerShell)

#### Azure Logic 应用

使用 Microsoft Defender for Cloud 的工作流自动化工具来触发如图 7-18 所示的逻辑应用，以便在为资源生成*漏洞评估解决方案时部署扫描器。*

![img/506033_1_En_7_Fig18_HTML.png](img/506033_1_En_7_Fig18_HTML.png)

图 7-18

Azure Logic 应用由*微软云卫士*推荐触发

基于您可以从以下 GitHub 位置部署的**Install-vulnasesmentagent**示例应用构建一个逻辑应用:

[`https://github.com/Azure/Azure-Security-Center/tree/main/Workflow%20automation/Install-VulnAssesmentAgent`](https://github.com/Azure/Azure-Security-Center/tree/main/Workflow%2520automation/Install-VulnAssesmentAgent)

在导入逻辑应用之后，您确实需要编辑逻辑应用，并使用 API 连接凭证定制*创建或更新模板部署*步骤，该凭证有权写入您的 Azure VM 或 Azure Arc 服务器资源。定制完成后，在 Microsoft Defender for Cloud 控制台中呈现建议的任何位置，您都可以单击**触发器**按钮来部署解决方案，如图 7-19 所示。

![img/506033_1_En_7_Fig19_HTML.jpg](img/506033_1_En_7_Fig19_HTML.jpg)

图 7-19

手动触发逻辑应用以在机器上安装扩展

#### Azure REST API

要使用 REST API 部署集成漏洞评估解决方案，请对以下 URL 发出 PUT 请求，并添加相关的资源 ID: [`https://management.azure.com/<resourceId>/providers/Microsoft.Security/serverVulnerabilityAssessments/default?api-Version=2015-06-01-preview`](https://management.azure.com/%25253cresourceId%25253e/providers/Microsoft.Security/serverVulnerabilityAssessments/default%253Fapi-Version%253D2015-06-01-preview)

### 触发按需扫描

您可以使用本地或远程脚本或组策略对象(GPO)从计算机本身触发按需扫描。或者，您可以在修补程序部署作业结束时将按需扫描集成到您的软件分发工具中。以下命令会触发按需扫描:

**Windows**

```
REG ADD HKLM\SOFTWARE\Qualys\QualysAgent\ScanOnDemand\Vulnerability /v "ScanOnDemand" /t REG_DWORD /d "1" /f
```

**Linux**

```
sudo /usr/local/qualys/cloud-agent/bin/cloudagentctl.sh action=demand type=vm
```

### 查看和补救调查结果

当漏洞评估工具报告漏洞时，Microsoft Defender for Cloud 会将调查结果和相关信息作为*建议*呈现。此外，调查结果还包括相关信息，如补救步骤、相关简历、CVSS 分数等。按照以下步骤查看和修复计算机上漏洞评估扫描的结果:

![img/506033_1_En_7_Fig20_HTML.png](img/506033_1_En_7_Fig20_HTML.png)

图 7-20

*Microsoft Defender for Cloud*将为发现的漏洞提供补救说明

1.  在您的 Azure 门户中导航到➤微软云卫士主页。

2.  从安全中心菜单中，打开**建议**页面。

3.  在搜索建议框中键入“漏洞”。找到并单击建议“**应修复虚拟机中的漏洞**”

4.  展开*安全检查*，在*调查结果*选项卡中看到您的漏洞，如图 7-20 所示。

图 7-20 还展示了 Microsoft Defender for Cloud 如何帮助您更快地实现合规性。在这个例子中，Qualys 扫描器已经识别出流行的 SSH 工具 **PuTTY** 的一个易受攻击的版本。扩展*补救*特别列出了要升级到哪个安全版本的 PuTTY，甚至还有一个下载网站的超链接。

### 禁用特定调查结果

如果您的组织需要忽略某个调查结果，而不是修复它，您可以选择禁用它。禁用的搜索结果不会影响您的安全分数或产生不必要的噪音。

一个示例场景可能是一个组织需要继续使用 *Adobe Flash Player* ，因为一个关键的业务线应用仍在使用它。在执行尽职调查以接受风险并可能实施其他缓解或保护措施后，继续禁用调查结果:

1.  在虚拟机中的*漏洞应修复*的建议详细信息页面中，选择**禁用规则**。

2.  选择相关范围，例如您的订阅。

3.  定义你的标准。您可以使用以下任何标准:

    *   查找 ID

    *   种类

    *   安全检查

    *   CVSS 分数(v2，v3)

    *   严重

    *   可修补状态

对于本例，我们使用“105943”*查找与该 PuTTY 漏洞对应的 ID* 。

1.  可选地，在提供的区域输入一个调整，并点击**应用规则**按钮。应用于订阅的新禁用规则可能需要 30 分钟才能生效。禁用规则生效后，该项目将从调查结果列表中删除。

2.  A list of all *Disabled findings* is available as seen in Figure 7-21. Notice your justification comments are preserved in the *Reason* column.

    ![img/506033_1_En_7_Fig21_HTML.png](img/506033_1_En_7_Fig21_HTML.png)

    图 7-21

    禁用的调查结果是跟踪您选择忽略的建议的一种方式

## 微软哨兵和 Azure Arc 服务器

每个拥有两个或更多安全数据源的组织都需要一个 SIEM(安全信息和事件管理)工具，这意味着每个组织。SIEM 是不同但安全敏感的平台发送其实时安全数据的地方，用于集中收集和分析。如果您没有实际的 SIEM 解决方案，您的 ITSM 票务系统或电子邮件收件箱可能会充当您的 SIEM。在某种程度上，所有组织都成熟到可以并且必须部署专用安全工具来执行安全事件和事故关联和调查的程度。

Microsoft Sentinel 是基于云的 SIEM，也是唯一的原生云 SIEM。竞争对手的云 SIEMs 包括 Splunk 安全云、美国电话电报公司 AlienVault USM Anywhere 和 IBM QRadar on Cloud。如果您的组织*没有*投资这些或类似的 SIEMs，而您*已经*部署了本书中描述的解决方案，如 Azure Arc、Azure Monitor、Azure Log Analytics 和 Microsoft Defender for Cloud，那么将 Microsoft Sentinel 添加到您的安全堆栈中应该是一个容易的决定。您可能会获得当今世界上最好的 SIEM，而成本只是添加第三方企业 SIEM 的一小部分。

如果您有 Azure 之外的服务器，采用 Azure Arc 的一个主要原因可能是将 Microsoft Sentinel 部署为您的企业 SIEM。如果您正在执行最佳实践 Microsoft Sentinel 部署`—`,并且您的 IT 资产包括本地服务器、私有云和托管服务器，或者 AWS 和/或 Google cloud 中的服务器，您应该从 Azure Arc 部署开始您的 Microsoft Sentinel 部署。推广 Microsoft Sentinel 作为 SIEM 的高级步骤如下:

1.  在非 Azure 服务器上安装 **Azure Arc** 代理，使用 Azure 虚拟机拥有的虚拟机扩展为它们提供相同的带外控制。

2.  将 **Azure 策略**分配给所有云中的所有服务器，这些服务器使用 VM 扩展将它们连接到特定的 Azure Log Analytics 工作区。

3.  在你的 Azure 订阅中，在所有服务器连接的日志分析工作区中安装一个 **Microsoft Sentinel** 实例。

事实上就是这么简单:微软 Sentinel 是 Azure Monitor 和 Azure Log Analytics 的超集，两者都(1)将来自服务器的安全数据与来自其他平台(如防火墙和云服务登录，如 Office 365)的安全数据相关联，以及(2)处理服务器安全数据本身以发现异常和威胁指标。

将 Microsoft Sentinel 添加到日志分析实例中，对于给定的一组服务器，Azure 每月服务的成本将增加一倍。Microsoft Sentinel 是您的服务器可能已经消耗的日志量之外的附加成本。表 7-2 给你一个思路；在更高的利用率(>50gb/月)下，预承诺层提供批量折扣。(您可以从 50 GB 的利用率开始获得 100 GB 的价格折扣。)

表 7-2

Azure Monitor 与 Microsoft Sentinel 摄取成本的比较

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"> <col class="tcol3 align-left"></colgroup>

| (美国东部，90 天保留期) | 天蓝色监视器 | 蔚蓝哨兵报 |
| --- | --- | --- |
| 50gb/月 | $3,438.50 | 3，000.00 美元(增加 87%) |
| 100 GB/月 | $5,880.00 | 3，000.00 美元(增加 51%) |
| 200 GB/月 | $11,040.00 | 5，400.00 美元(增加 48%) |

### 将 Microsoft Defender for Cloud 数据导出到 Microsoft Sentinel

Microsoft Defender for Cloud 可以非常轻松地连接到 Microsoft Sentinel。有一种全功能的无成本连接模式和一种可选模式，这种模式会对日志接收产生微费用。

#### 针对云集成的补充性 Microsoft Defender

在 Microsoft Sentinel 控制台中，导航至配置➤数据连接器。找到 Microsoft Defender for Cloud 并单击`打开连接器页面`按钮。在订阅列表中，移动滑块到连接位置，如图 7-22 所示。

![img/506033_1_En_7_Fig22_HTML.jpg](img/506033_1_En_7_Fig22_HTML.jpg)

图 7-22

一键连接 Microsoft Defender for Cloud 和 Microsoft Sentinel

图 7-22 中显示的集成将导致来自 Microsoft Defender for Cloud 的安全警报出现在安装了 Microsoft Sentinel 的 Azure Log Analytics 实例中。根据最佳实践启用的 Microsoft Sentinel 分析规则(`基于 Azure 安全中心警报`创建事件)将在 Microsoft Defender for Cloud 警报触发时创建 Microsoft Sentinel 事件。

实现这种集成是没有成本的；也就是说，没有 Microsoft Sentinel 数据接收费用。这种模式对于许多环境来说已经足够，当 Microsoft Defender for Cloud 发出警报时，将实时创建 Microsoft Sentinel 事件。

图 7-23 是来自 Azure Arc 服务器的微软 Defender for Cloud sourced Microsoft Sentinel 事件。`可疑认证活动`事件经调查发现来自 Exchange 服务器，在 IIS 日志中，有一个字典攻击试图通过 SMTP 认证来转发垃圾邮件。

![img/506033_1_En_7_Fig23_HTML.png](img/506033_1_En_7_Fig23_HTML.png)

图 7-23

Azure Defender 在 Azure Arc 服务器上发现安全事件

Tip

使用 Microsoft Sentinel 接收和管理由 Microsoft 安全服务引发的事件不会产生任何数据处理成本。即使您的组织不打算将 Microsoft Sentinel 用于其他目的，连接这些服务也将为这十个异构数据源提供基本上免费的单一管理平台:

- Azure 活动日志
- Office 365 审核日志(SharePoint 和 Exchange 活动)
- 微软 365 卫士
- Microsoft Defender for Office 365
- 微软身份卫士
- Microsoft Defender for Endpoint
- 微软云卫士
- 面向云应用的 Microsoft Defender
- Azure 信息保护(AIP)

#### 用于云数据导出的附加 Microsoft Defender

除了 Microsoft Sentinel 与 Microsoft Defender for Cloud alerts 的集成之外，您还可以选择将其他 Microsoft Defender for Cloud 产品(如漏洞评估结果、安全评分和法规遵从性消息)导出到 Azure Log Analytics。如果您在同一个工作区安装了 Microsoft Sentinel，Microsoft Sentinel 也会接收额外的数据，但不会像 Microsoft Defender for Cloud alerts 那样自动支持事件创建。

启用这种日志记录模式确实会产生 Azure Log Analytics，并且可能会产生 Microsoft Sentinel 基于每 GB 容量的处理费用。虽然这些类型的消息的预期数量会产生非常小的微费用，但是对于大多数环境来说，这种成本是微不足道的(但非零)。

要启用从 Microsoft Defender for Cloud 到 Azure Log Analytics 的额外数据导出:

![img/506033_1_En_7_Fig24_HTML.png](img/506033_1_En_7_Fig24_HTML.png)

图 7-24

支持将其他`Microsoft Defender for Cloud`数据导出到 Azure Log Analytics 工作区

1.  导航至主页➤ Microsoft Defender for Cloud ➤管理➤环境设置➤ `<subscription name>` ➤连续导出。
2.  选择 Log Analytics workspace 选项卡，打开`Export enabled`。
3.  根据需要选择`导出的数据类型`；示例如图 7-24 所示。如果您已经启用了默认的 Microsoft Sentinel 集成，请避免导出`安全警报`类型，以避免对这些事件发出双重警报。
4.  选择资源组和目标工作区，点击`保存`按钮。
5.  可选地基于日志分析查询创建 Azure Monitor 日志警报，以查看 Azure Monitor 中的导出类型并触发警报规则，例如当漏洞评估包含高优先级发现时。

使用内置向导抢先创建 Azure Monitor 警报规则:

1.  启用连续导出后，一直滚动到`连续导出`设置页面的底部，并点击链接`继续与 Azure Monitor` 集成。
2.  选择日志警报`为导出的建议创建警报规则`并点击`创建`按钮。
3.  导航到主页➤日志分析工作区➤警报规则并找到规则`【azure 安全中心】新安全建议`。单击以编辑规则。
4.  在条件部分中，每当平均自定义日志搜索大于 0 时，单击连接名称`*`。
5.  在基于部分评估的`*`中，将周期和频率从 5 分钟更改为 60 分钟。(这将把监控规则本身的成本从每月 1.50 美元降低到每月 0.15 美元以下。)
6.  在操作部分，单击`添加操作组`，然后选择并添加您的首选通知操作组。如果你还没有动作组，你可以创建一个动作组`—`页面顶部有一个`创建动作组`控件。
7.  点击`保存`按钮。

Microsoft Defender for Cloud vulnerability 在报告扫描结果时会扫描 `SecurityRecommendation` 类型的日志数据。在每小时检查期间，如果在日志分析数据库中发现 SecurityRecomendation 类型的未来数据，您将会收到通知。

Tip

如果您只想在发现`高`严重性时接收警报，请按如下方式编辑警报规则中的查询:

```
SecurityRecommendation
| where RecommendationSeverity contains "High"
```

### Azure Arc 服务器的 Microsoft Sentinel 分析规则

微软 Sentinel 内置了 120 多种服务和云应用的连接器。要启用的连接器的选择基于组织中的安全数据源。与 Azure Arc 服务器特别相关的微软 Sentinel `数据连接器`有

- 微软云卫士
- 域名服务器(Domain Name Server)
- 安全事件
- Windows 防火墙

这些是应用于运行 Windows 和 Linux 并执行 IaaS 角色的 Azure 虚拟机的相同连接器。当 Azure 虚拟机和 Azure Arc 服务器中的一个或两个被监控时，建议启用这些连接器。

Tip

启用`安全事件`数据连接器时，建议从`通用`事件设置开始。`所有事件`设置可能相当昂贵，而`最小`设置不提供完整的审计跟踪。

每个数据连接器在其打开的连接器页面➤后续步骤选项卡上显示一个`相关分析模板`的列表。以下是建议启用的分析活动规则，从相关连接器的模板列表中收集。

#### 分析活动规则

这些 Microsoft Sentinel Analytics 警报规则与 Azure Arc 服务器尤其相关:

- 所有镓、铱、锌、磷、铊、铈、锶、钡和锕规则


### 基于 Azure Defender 警报创建事件

*   检测到潜在的 DGA
*   观察到具有高反向 DNS 查找计数的罕见客户端
*   Solorigate 网络信标
*   TI 将电子邮件实体映射到安全警报
*   TI 将 URL 实体映射到安全警报数据
*   TI 将域实体映射到安全警报

#### 异常规则

异常规则必须在生成异常之前激活。一旦异常规则被激活，检测到的异常将被存储在 Microsoft Sentinel 工作区的*日志*部分的*异常*表中。

![img/506033_1_En_7_Fig25_HTML.png](img/506033_1_En_7_Fig25_HTML.png)

图 7-25 异常表中关于 Azure Arc 服务器的条目

*   每个异常规则都有一个训练期，在训练期结束之前，异常不会出现在表中。你可以在每个异常规则的描述中找到训练周期(一般是 7 天或 14 天)。
*   一旦异常规则开始产生异常检测，如图 7-25 所示，您可以选择创建适合您环境的警报规则。

有关使用异常规则的更多信息，请参考以下参考 URL:

[`https://docs.microsoft.com/en-us/azure/sentinel/work-with-anomaly-rules`](https://docs.microsoft.com/en-us/azure/sentinel/work-with-anomaly-rules)

这些 Microsoft Sentinel 异常规则与 Azure Arc 服务器尤其相关:

*   尝试用户帐户和计算机暴力
*   用户帐户和计算机的可疑登录量
*   使用提升的令牌登录用户帐户的可疑数量
*   按登录类型划分的用户帐户可疑登录量
*   每种登录类型尝试的用户帐户暴力
*   使用提升的令牌登录计算机的可疑数量
*   检测机器生成的网络信标行为
*   异常网络容量异常
*   过度数据传输异常
*   异常 web 请求活动
*   每个失败原因的用户帐户暴力尝试

### 准备和部署逻辑应用

作为微软 Sentinel 的用户，你将需要部署一个或多个作为 Azure *逻辑应用*的*剧本*来与微软 Sentinel 事件进行交互。Azure Logic 应用是 Microsoft Sentinel 中唯一可用于高级通知、自动化和事件工作流的机制。

#### 定位和部署行动手册

随着时间的推移，每个生产 Microsoft Sentinel 环境都将收集和采用行动手册，以提高安全团队的效率和效力。大多数从执行基本通知操作的单一剧本开始。随着事件处理需求和自动化机会的出现，引入了更多更复杂的行动手册。

幸运的是，在创建您的自定义逻辑应用集合时，有大量的社区资源可供利用。GitHub URL 上有数百个行动手册可供导入:

[`https://github.com/Azure/Azure-Sentinel/tree/master/Playbooks`](https://github.com/Azure/Azure-Sentinel/tree/master/Playbooks)

#### 剧本使用示例

作为向 Microsoft Sentinel 报告的 Azure Arc 服务器如何从行动手册中获得价值的示例，请考虑前面 URL 中的 `Get-GeoFromIpAndTagIncident` 行动手册。本行动手册将从事件中提取 IP 地址实体，并查询 Geo-IP API 以地理定位 IP 地址。它会将城市和国家写在事件标签上。在调查事件时，本行动手册将为您节省对潜在威胁的来源 IP 进行地理查找的时间。

将行动手册导入 Microsoft Sentinel 实例后，您需要编辑行动手册并为行动手册任务提供必要的安全凭证，以便行动手册有权向 Microsoft Sentinel 事件添加标记。此外，为每个任务(最低任务)编辑*的设置，如下所示:*

1.  右键点击椭圆“…”控件，点击**设置**。
2.  将*并发控制*设置为上的**，将*并行度*设置为 **1** 。**
3.  点击**完成**。

然后**保存**行动手册，并准备好针对现有事件运行。

##### 使用 Get-GeoFromIpAndTagIncident

*   要用地址对应的城市和国家代码标记包含 IP 地址的现有事件，请执行以下操作:
    1.  选择事件并点击**查看全部细节**按钮。
    2.  单击“Alerts”选项卡并一直滚动到左侧，以显示**查看行动手册**链接；然后点击链接。
    3.  找到 `Get-GeoFromIpAndTagIncident` 剧本并点击 **Run** 按钮。

##### 使用 Get-GeoFromIpAndTagIncident-Auto

![img/506033_1_En_7_Fig26_HTML.png](img/506033_1_En_7_Fig26_HTML.png)

图 7-26 两个版本的逻辑应用，一个用于手动运行，一个用于自动雇佣

*   要自动标记包含 IP 地址的未来事件:
    1.  在 Microsoft Sentinel ➤配置➤自动化➤行动手册中，找到 `get-geofromipandtagincident` 行动手册，并单击它打开 logic 应用。
    2.  点击**克隆**按钮，将克隆命名为 `Get-GeoFromIpAndTagIncident-Auto`。点击**创建**。
    3.  现在打开克隆剧本 `GeoFromIpAndTagIncident-Auto` 并点击**编辑**按钮。
    4.  当对 Azure Sentinel 警报的响应被触发时，删除顶层任务*。(右击椭圆“…”控件并选择**删除**。)*
    5.  当 Azure Sentinel 事件创建规则被触发时，添加触发器*作为顶层任务。*
    6.  用新任务*替换第二级任务，获取事件*并使用事件臂 ID: *事件臂 ID* 。
    7.  用新的任务*实体替换第三级任务——获取 IPs* 并使用实体列表:*实体*。
    8.  对于每 2 个，用新的*替换最低级别的任务(对于每个)。*
        *   选择前面步骤的输出:`@body('Entities_- _Get_IPs')?['IPs']`
        *   使用 URI [`http://ip-api.com/json/@{items('For_each_2')?['Address']}`](http://ip-api.com/json/%2540%25257bitems%2528%252527For_each_2%252527%2529%253F%25255b%252527Address%254027%25255d%25257d) 将 HTTP GET 复制到 HTTP2 GET 步骤
        *   使用内容:`@{body('HTTP_2')}`将解析 JSON 复制到解析 JSON 2 步骤。还要将模式从 Parse JSON 复制并粘贴到 Parse JSON 2。
        *   创建新的最低阶步骤*更新事件*。
            *   事故臂 id: *事故臂 ID*
            *   要添加标签的标签–1:`@body('Parse_JSON_2')?['city']`
            *   要添加标签的标签–2:`@body('Parse_JSON_2')?['country']`
    9.  从逻辑应用画布中删除原始逻辑应用中剩余的任何步骤，并点击**保存**。图 7-26 左边显示的是原始的逻辑应用，右边显示的是编辑后的克隆。

1.  在微软➤哨兵配置➤自动化，选择*创建* ➤ **添加新规则。**
2.  将自动化规则命名为*，使用 IP 地址*对所有事件进行地理标记。
3.  在操作中，选择运行行动手册。选择剧本 `Get-GeoFromIpAndTagIncident-Auto`。(只有当 Azure Sentinel 事件创建规则触发触发器时，带有*的剧本可供选择。)*
4.  键入一个不是最高编号订单的*订单*编号(这不应该是运行的最后一个自动化规则)，并点击**应用**按钮。

现在，当您手动运行剧本 `Get-GeoFromIpAndTagIncident` 或使自动化规则*地理标记所有具有 IP 地址的事件*以编程方式运行剧本 `Get-GeoFromIpAndTagIncident-Auto` 时，事件将被标记城市和国家，如图 7-27 所示。

![img/506033_1_En_7_Fig27_HTML.png](img/506033_1_En_7_Fig27_HTML.png)

图 7-27 剧本为事件添加了城市和国家标签

Tip


Get-GeoFromIpAndTagIncident 行动手册将按配置工作，但当一个或多个 IP 在私有 IP 范围内时，如 10.x 或 192.168.x，将抛出错误。为了避免错误消息，在*解析 JSON* (或*解析 JSON 2* )之后添加一个新的*条件*步骤。条件步骤如下:`@body('Parse_JSON')?['status']`或`@body('Parse_JSON_2')?['status']`不包含**失败**。将最底层任务(*添加事件标签*或*更新事件)*移入*真*结果任务，并将*假*结果任务留空。

### 工作簿和仪表板

像 Azure Monitor 一样，Microsoft Sentinel 利用 Azure 工作簿进行交互式可视化。特别是对于 Azure Arc 服务器，有一些特定的工作簿模板您应该考虑保存到您的订阅中，并在您的日常安全管理职责中使用。

1.  在 Microsoft Sentinel 控制台的威胁管理➤工作簿➤模板中找到工作簿模板。

2.  选择您想要开始使用的每个工作簿，然后单击**保存**按钮。

3.  保存的工作簿可在威胁管理➤工作簿➤我的工作簿中找到。

4.  点击**查看保存的工作簿**按钮，使用您保存的工作簿。

表 7-3 列出了与 Azure Arc 服务器的每个最佳实践数据连接器相关的推荐工作簿。

![img/506033_1_En_7_Fig28_HTML.jpg](img/506033_1_En_7_Fig28_HTML.jpg)

图 7-28

Windows 防火墙工作簿结合了 Azure VM 和 Azure Arc 服务器防火墙日志

表 7-3

对 Azure Arc 服务器特别有用的工作簿

| 数据连接器 | 推荐练习册 |
| --- | --- |
| 微软云卫士 | 网络安全成熟度模型认证(CMMC)零信任(TIC 3.0) |
| 域名服务器(Domain Name Server) | DNS《网络安全管理软件产品邮报》妥协狩猎 |
| 安全事件 | 身份和访问不安全的协议 |
| Windows 防火墙 | Windows 防火墙(如图 7-28 所示) |

Tip

即使您的组织没有在 Windows 服务器上使用 Windows 防火墙组件，您也可以利用防火墙日志的收集来获得高价值的安全指示。图 7-29 显示了一个建议的组策略对象(GPO ),当您在 Microsoft Sentinel 中启用 Windows 防火墙数据连接器时，该对象将启用防火墙日志记录。关键设置包括:

*   大小限制(KB): 1，024

*   日志丢弃和成功连接:是

重要的是，大小限制要小(1 KB ),因为日志只有在达到选定的大小时才会上传到 Microsoft Sentinel。日志越小，Microsoft Sentinel 接收的速度越快。

![img/506033_1_En_7_Fig29_HTML.png](img/506033_1_En_7_Fig29_HTML.png)

图 7-29

使用 GPO 配置 Windows 防火墙日志记录

## Azure Arc SQL Server

回想一下，Azure Arc 的顶级 Azure 门户页面(图 7-30 )包括服务器和 Kubernetes 集群的菜单项，这两个 Azure Arc 特性是本书的重点。我们将通过仔细观察 Azure Arc 家族的另一个成员:Azure Arc SQL Server 来结束这一章。

![img/506033_1_En_7_Fig30_HTML.png](img/506033_1_En_7_Fig30_HTML.png)

图 7-30

向您的 Azure 订阅添加 Azure Arc SQL Server

### 概观

一旦你开始将多种 Azure Arc 资源类型添加到你的 Azure 订阅中，微软对 Azure Arc 的愿景就能得到认可。正如 *Azure Arc server* 在功能上等同于 *Azure VM* ，本地 SQL Server 就像运行 SQL Server 的 in-Azure IaaS VM。 **Azure Arc SQL Server** 是在 in- *Azure SQL 虚拟机*和本地 *SQL 服务器*之间实现管理对等的一个步骤。

#### Azure SQL 虚拟机

与 Azure Arc server 的比较特指 Azure 提供的“Azure SQL 虚拟机”。这是基于 Windows Server 和 SQL Server IaaS 配置的高级 Microsoft Azure 服务产品。该产品的主要特征是 Azure 资源类型:

`Microsoft.SqlVirtualMachine/sqlVirtualMachines`

该资源类型允许从 Azure 门户或其他受支持的 Azure 管理工具(如 PowerShell 和 REST API)管理 SQL Server 应用。用于高可用性的高级 SQL 功能(如*始终开启*)和实用功能(如备份和修补)是从 Azure 控制平面管理的，而不是从服务器操作系统管理的。Azure 使用由 *Windows Azure 访客代理*安装的 VM 扩展`Microsoft.SqlServer.Management.SqlIaaSAgent`与 SQL 应用通信，该代理运行在所有 Azure VMs 上。

#### Azure Arc SQL 服务器

Azure Arc 支持的 SQL Server 允许您管理 SQL Server 的全球库存，使用 Microsoft Defender for Cloud workload protection for servers 保护 SQL Server 实例，并定期评估和调整 SQL Server 配置的运行状况。Azure Arc SQL Server 解决方案基于以下 Azure 资源类型:

`Microsoft.AzureArcData/sqlServerInstances`

就像 in-Azure 原始版本一样，这种资源类型允许从 Azure 门户或其他受支持的 Azure 管理工具管理 SQL Server 应用——即使 IaaS VM 或物理 SQL Server 在您的本地数据中心运行！Azure Arc SQL Server 的第一个版本使用`CustomScriptExtension` VM 扩展在 SQL Server 的操作系统中运行脚本。回想一下，在每个 Azure Arc 服务器上运行的是*访客配置扩展服务*，它在安装、修改和删除 VM 扩展时执行与 Windows Azure 访客代理相同的功能。

#### 关注 SQL Server 评估

正如 Azure 虚拟机和 Azure Arc 服务器对统一的操作系统管理和安全性有着相同的需求一样，in-Azure 和非 Azure SQL 服务器也需要相同的应用和数据库配置评估。微软已经选择了 SQL Server 管理的按需评估方面来领导他们的 Azure Arc SQL Server 计划。如果您遵循了本书的建议，并为服务器部署了 Microsoft Defender for Cloud workload protection，那么将 Azure Arc SQL Server 的工作负载保护添加到您的安全计划中是一种自然的发展。

在本书中，我们展示了非 Azure Windows 和 Linux 服务器以及 Kubernetes 集群的管理特性中的奇偶校验是如何增加安全性并提高效率的。现在考虑一下，将统一的评估覆盖面引向所有位置的所有类型的 SQL 资源`—`,将会显著提高贵组织的数据库就绪性和安全性。

#### Azure Arc SQL Server:Azure Arc Server 的超集

图 7-31 在一个视图中显示了 Windows 和 Linux Azure Arc 服务器`—`以及 Windows 和 Linux Azure Arc SQL Server 资源`—`。

![img/506033_1_En_7_Fig31_HTML.png](img/506033_1_En_7_Fig31_HTML.png)

图 7-31

Azure Arc 服务器和 Azure Arc SQL Server 资源

在 Azure Arc server 中注册的非 Azure 服务器也运行 SQL Server，也可以选择在 Azure Arc SQL Server 中注册。这创建了两个 Azure Arc 资源:一个代表服务器本身，另一个代表 SQL Server 应用。同样，这也是微软对 in-Azure SQL 虚拟机的做法。图 7-32 是微软为了解释 Azure Arc SQL Server 如何工作而制作的。

![img/506033_1_En_7_Fig32_HTML.png](img/506033_1_En_7_Fig32_HTML.png)

图 7-32

SQL Arc 扩展的工作原理。(来源:微软)

图 7-32 (混合服务器)的左边部分应该是熟悉的 Azure Arc 服务器组件，在本书第四章“Azure Arc 服务器:入门”中有描述正确的部分(日志分析、安全中心、Microsoft Sentinel)在第 6 “混合服务器监控解决方案”和本章前面的章节【Azure Arc 服务器的法规和安全合规性*中有所涉及。Azure Arc SQL Server 特有的是中间的 Azure 数据服务部分。*

### 将您的 SQL Server 连接到 Azure Arc

按照以下步骤开始使用 Azure Arc SQL Server:

1.  通过注册 Microsoft 来准备您的 Azure 订阅。使用以下方法之一的`AzureArcData`资源提供程序:

    *   蓝色门户网站

        1.  在 Azure 门户中导航到主页➤订阅➤设置➤资源提供商。

        2.  搜索`Microsoft.AzureArcData`并选择**寄存器。**

    *   Azure PowerShell

        ```
        Login-AzAccount
        Set-AzContext -SubscriptionId <SubscriptionId>
        Register-AzResourceProvider -ProviderNamespace Microsoft.AzureArcData
        ```

    *   蓝色 CLI

2.  在你的 Azure 门户中导航到➤ Azure Arc ➤ SQL 服务器，然后点击**创建**。

Tip

第一次为 Azure Arc SQL Server 创建 onboarding 脚本时，在您生成脚本以“激活”Azure Arc SQL Server 的第四个页面的顶部会出现一个确认提示。你按下接受键，就再也不用想它了。它很容易被忽略。

1.  选择要装载的 Azure Arc SQL Server 的资源组、区域和操作系统，然后单击下一步的**和**运行脚本**。**

2.  将脚本复制到剪贴板，并在要加载的 SQL Server 上将内容保存为`onboardazurearcsql Server script . PS1`。

3.  按如下方式准备 SQL Server:

    *   SQL Server 需要。NET Framework 4.7.2 或更高版本来运行 Az PowerShell cmdlets。

        1.  下载。NET Framework 4.8 在此链接:[`go . Microsoft . com/fwlink/？linkid = 2088631`](https://go.microsoft.com/fwlink/%253Flinkid%253D2088631)

        2.  需要重新启动系统。

    *   在提升的会话中运行这些 PowerShell 命令，然后重新启动 PowerShell 会话:

        ```
        Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force

        Install-Module -Name Az -AllowClobber -Force

        Import-Module -Name Az.Accounts
        ```

4.  在提升的 PowerShell 会话中运行`onboardazurearcsql server script . PS1`脚本。

    *   该脚本将安装和配置文件，并在某个时候会提示您在浏览器中输入 URL 并输入代码。

    *   出现提示时，使用在您的 Azure 订阅中拥有权限的凭据登录 Azure，以在您创建脚本时选择的 Azure 资源组中创建 Azure Arc 和 Azure Arc SQL Server 资源。

    *   您不必在运行脚本的计算机上使用浏览器；任何能上网的浏览器都可以。

5.  该脚本执行以下操作:

    *   使用 PowerShell 检查从您的环境到 Azure 和指定计算机的连接

    *   通过部署 Azure Connected Machine 代理，将主机作为 Azure Arc 服务器启动(如果尚未启动)

    *   启动 SQL Server 实例发现

    *   将目标计算机上的 SQL Server 实例添加到 Azure

当脚本成功完成时，您将看到以下消息:

```
SQL Server - Azure Arc resource: <servername> created
```

在将 SQL Server 实例注册到支持 Azure Arc 的 SQL Server (preview)后，转到 Azure 门户并查看新创建的 Azure Arc 资源。您将看到一个新的机器(Azure Arc 用于每个连接的机器)和一个新的 SQL Server (Azure Arc 资源用于每个注册的 SQL Server 实例)。

图 7-33 显示了您可以在 Azure Arc SQL Server 资源的概览页面上看到的内容。箭头指向两个位置，您将在那里找到有关 SQL server 的清单信息。

![img/506033_1_En_7_Fig33_HTML.png](img/506033_1_En_7_Fig33_HTML.png)

图 7-33

Azure Arc SQL Server 帮助您跨云跟踪 SQL 库存

此时，修改 Azure Arc 服务器和/或 Azure Arc SQL Server 对象上的标签，以适应贵组织中任何现有的标签管理方案。

#### 连接 Azure Arc SQL Server for Linux

`RegisterSqlServerArc`脚本将 Linux 计算机连接到 Azure Arc 服务器和 Azure Arc SQL 服务器。

1.  复制`RegisterSqlServer.Arc.sh`到 Linux 服务器，并使该文件可执行:

1.  运行脚本:

```
chmod 700 RegisterSqlServerArc.sh
```

1.  出现提示时，选择 Y 安装 Azure CLI。

```
sudo ./RegisterSqlServerArc.sh
```

Tip

Azure Arc SQL Server 对 SQL Server Linux 版本的支持在当前预览版中是最低限度的。Azure Arc SQL Server 的*环境健康*和*安全中心*特性对于 Linux 是灰色的。Linux SQL Servers 的增值仅限于清单和标记功能。

#### Azure 资源图中的 SQL Server 清单

Azure Arc 的一个引人注目的特性是将您的混合资产的配置投影到 Azure Resource Manager (ARM)中。这意味着你可以使用 Azure 中所有你认为合适的管理工具来完成你的工作。Azure 门户中的 Azure Resource Graph Explorer 允许您浏览您的 Azure 资源，并可选择导出数据以用于其他记录和报告系统。

要使用 Azure 资源图浏览器查看您的 Azure Arc SQL Server 清单数据，请导航到此页面: [`https://portal.azure.com/#blade/HubsExtension/ArgQueryBlade`](https://portal.azure.com/%2523blade/HubsExtension/ArgQueryBlade)

在搜索框中，过滤资源类型`M*icrosoft.azurearcdata/sqlserverinstances(SQL Server-Azure Arc)*`，点击资源类型填充*查询*窗口，点击**运行查询**。如图 7-34 所示的结果包括有关 SQL server 版本、版本、实例名称、TCP 端口和排序规则类型的信息。

![img/506033_1_En_7_Fig34_HTML.png](img/506033_1_En_7_Fig34_HTML.png)

图 7-34

Azure 资源图浏览器中的 Azure Arc SQL Server 属性

在*结果*区域点击**下载为 CSV** ，获得如图 7-35 所示的 SQL 清单的离线记录副本。

![img/506033_1_En_7_Fig35_HTML.png](img/506033_1_En_7_Fig35_HTML.png)

图 7-35

从 Azure 资源图转储的 Azure Arc SQL Server 清单

### 将 SQL Server 实例大规模连接到 Azure Arc

您可以使用 Azure Arc SQL Server 安装脚本在多台机器上注册 SQL Server 实例。请通过以下网址查看大规模注册方法的详细信息:


[`https://docs.microsoft.com/en-us/sql/sql-server/azure-arc/connect-at-scale?WT.mc_id=Portal-Microsoft_Azure_HybridData_Platform&view=sql-server-ver15`](https://docs.microsoft.com/en-us/sql/sql-server/azure-arc/connect-at-scale%253FWT.mc_id%253DPortal-Microsoft_Azure_HybridData_Platform%2526view%253Dsql-server-ver15)

该过程与本书第五章“Azure Arc 服务器:大规模使用”中描述的过程相同，因为您将在 Azure AD 中创建一个服务主体，向服务主体授予权限，并修改大规模安装脚本以使用服务主体的凭据。

### 运行按需 SQL 评估

Azure Arc SQL Server 的核心是它与 SQL Server 评估的集成。Azure Arc SQL Server 提供了一种大规模部署 SQL Server 评估解决方案的机制。有两种方式将 SQL Server 评估部署到您的 Azure Arc SQL Servers:自动使用 Azure VM 扩展或通过在每个 SQL Server 上运行脚本。在图 7-36 中看到的 Azure Arc SQL Server 的环境健康页面是您开始使用这两种方法的地方。

![img/506033_1_En_7_Fig36_HTML.png](img/506033_1_En_7_Fig36_HTML.png)

图 7-36

从 Azure Arc SQL Server 环境运行状况页面配置 SQL 评估

无论您使用哪种方法，自动还是手动，该解决方案都会创建一个计划任务，每周运行一次 SQL Server 评估，并将报告数据上传到 Azure Log Analytics 工作区。

#### 服务集线器连接

在尝试运行 SQL Server 评估之前，请参考此 URL 上的*先决条件*部分:

[`https://docs.microsoft.com/en-us/sql/sql-server/azure-arc/assess`](https://docs.microsoft.com/en-us/sql/sql-server/azure-arc/assess)

特别是，您必须确保您已经将 Azure 订阅链接到**微软服务中心**并添加了 SQL Server 评估。您必须在 services hub 上注册，并且拥有通过同一启用电子邮件的帐户注册的 Azure 订阅的所有者或参与者权限。

#### 使用托管服务帐户自动部署

当您可以使用托管服务帐户(MSA)方法时，请按照以下步骤在 Azure Arc SQL Server 上生成和查看评估:

![img/506033_1_En_7_Fig37_HTML.png](img/506033_1_En_7_Fig37_HTML.png)

图 7-37

在 Azure 门户中查看 SQL Server 评估结果

1.  指定托管服务帐户以激活“配置 SQL 评估”按钮。

    *   这将通过部署 `CustomScriptExtension` 从门户启动评估。因为一次只能部署一个 `CustomScriptExtension`，所以 SQL 评估的脚本扩展将在执行后自动删除。

    *   如果您已经将另一个 `CustomScriptExtension` 部署到宿主计算机，则不会激活“配置 SQL 评估”按钮。

2.  以 `DOMAIN\MSAname$` 格式输入托管服务帐户，并确认工作目录，默认情况下，该目录为 `C:\sql_assessment\work_dir`。

3.  点击**配置 SQL 评估**按钮。

4.  然后在 Azure Arc 服务器中安装一个名为 `CustomScriptExtension` 的 VM 扩展。`CustomScriptExtension` 在 Azure Arc SQL Server 上运行 PowerShell onboarding 脚本。

5.  大约 1 到 2 小时后，**查看 SQL 评估**结果按钮将变为非灰色。点击按钮将在新的刀片中打开评估结果，如图 7-37 所示。

#### 使用配置脚本手动部署

使用*下载配置脚本*方法时，按照以下步骤在 Azure Arc SQL Server 上生成和查看评估:

![img/506033_1_En_7_Fig38_HTML.png](img/506033_1_En_7_Fig38_HTML.png)

图 7-38

确认 SQL 评估计划任务的每周成功运行

1.  从 Azure Arc 服务器环境健康页面点击**下载配置脚本**按钮。

2.  保存 `addsqlassession.PS1` 文件，并将其复制到 Azure Arc SQL Server。这个脚本看起来会像这样:

    ```
    Add-SQLAssessmentTask -SQLServerName "WS19ArcDemo.odyssey.com" -WorkingDirectory "C:\sql_assessment\work_dir" -RunWithManagedServiceAccount $True -ScheduledTaskUsername "ODYSSEY\momActGMSA$" -ScheduledTaskPassword (new-object System.Security.SecureString)
    ```

3.  观察如图 7-38 所示的计划任务在服务器上的路径任务计划程序➤任务计划程序库➤微软➤运营管理套件➤ AOI- < GUID > ➤评估➤ SQL 评估中创建。

4.  在 Azure Arc SQL Server 上完成预定任务后不久，如果您返回到 Azure Arc SQL Server 的 Azure portal 页面并再次单击*环境健康*菜单项，您将看到如图 7-37 所示的相同报告视图。

### 为 SQL Server 启用 Microsoft Defender for Cloud

除了 Azure Arc SQL Server 的清单、标记和 SQL 评估优势，该解决方案还有一个额外的高价值功能。这是 Microsoft Defender for Cloud workload protection for SQL Server 在 Azure 门户中的建议和来自 Microsoft Defender for Cloud on Azure Arc SQL Server blades 的安全警报。

如图 7-39 所示，Azure Arc SQL Server 将确认 Microsoft Defender for Cloud for SQL 在处于**状态，并且来自 Microsoft Defender for Cloud 的任何建议或警报都很容易找到并采取行动。**

![img/506033_1_En_7_Fig39_HTML.png](img/506033_1_En_7_Fig39_HTML.png)

图 7-39

*Microsoft Defender for Cloud workload protection*for SQL Server 为 Azure Arc SQL Server 添加了有价值的内容

正如本章前面的“Microsoft Defender for Cloud”部分所建议的，作为最佳实践，您将为所有涵盖的资源类型启用 Microsoft Defender for Cloud protection，包括 Azure Defender for SQL Server。

*   Microsoft Defender for Cloud workload protection for SQL Server 检测异常活动，这些异常活动表示对访问或利用数据库的异常和潜在的有害尝试。

*   当存在可疑的数据库活动、潜在的漏洞或 SQL 注入攻击以及异常的数据库访问和查询模式时，会触发安全警报。

## 摘要

本章重点介绍了 Azure Arc 如何成为组织安全服务的主要提供者。我们首先解释了 Azure Arc 如何将 Microsoft Defender for Cloud workload protection for server 的所有安全优势扩展到您的非 Azure 服务器。然后，我们详细介绍了如何使用 Qualys 的集成漏洞评估来提供内部扫描覆盖范围、查看扫描结果和补救发现。

接下来，我们介绍了如何优化配置 Microsoft Sentinel 来保护 Azure Arc 服务器。解释了选择分析和异常规则的最佳实践方法，我们深入研究了如何将 Azure Logic 应用定制为 Microsoft Sentinel 行动手册。最后，我们看了 Azure Arc 家族的另一个成员 Azure Arc SQL Server，并对微软如何在混合领域提供新的管理体验有了进一步的了解。


下一章“GitOps Insights”是关于代码形式的基础设施。将向您介绍`GitHub`平台和`GitOps`的概念。您将了解如何使用`GitOps`部署`CI/CD`解决方案，以便使用`Git`存储库在支持`Azure Arc`的`Kubernetes`集群上创建配置。