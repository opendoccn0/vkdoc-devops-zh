# 8. DevOps 安全（DevSecOps）

在本章中，我将介绍安全性在 DevOps 中的重要性，以及您可以用来确保公司资产安全的工具和策略，包括：

*   `AWS Certificate Manager`

*   `Web Application Firewall`

*   启用安全性

*   策略即代码

为了在竞争激烈的市场中取得成功，企业需要快速行动、愿意承担风险，并以可承受的成本维持运营。这类公司中安全团队的目的是充当安全网，保护公司资产，同时为公司的整体成功做出贡献。负责构建公司产品的工程师和经理必须与安全团队紧密合作。当企业使用 DevOps 时，安全部门必须调整其文化以与 DevOps 兼容，这必须从关注公司的最终用户开始。

参与开发管道的每个人都必须在 DevOps 中保持以客户为中心的思维模式。

*   产品经理衡量客户的参与度和留存率。

*   开发人员评估产品的易用性和实用性。

*   运维人员也衡量正常运行时间和响应时间。

但首先，让我们谈谈为什么安全性如此重要。



## 为何安全对于 DevOps 至关重要？

在 DevOps 实践中，安全性常常有所欠缺，这对任何公司来说都相当令人担忧。支持持续集成/持续部署（CI/CD）和基础设施即代码（IaC）的流水线，使得更快速地部署基础设施和应用程序成为可能。然而，挑战在于，为了更快部署，一些公司不引入安全团队，这导致了以下问题：

-   安全性通常会拖慢流程，从而导致延误。
-   在流程后期才发现基础设施和应用程序中的安全漏洞。
-   发现安全漏洞过晚意味着需要为 CI/CD 更改整个流程。

因此，一种开发-安全-运维（DevSecOps）文化应运而生，在这种文化中，没有任何事物超出安全措施的范畴。由于我们开发新产品的速度很快，将安全措施纳入流程而非将其隔离，是极其明智的做法。

表 8-1 展示了 DevOps 与 DevSecOps 之间的区别。

**表 8-1** DevOps 与 DevSecOps 对比

| | DevOps | DevSecOps |
| --- | --- | --- |
| 目的 | DevOps 的主要目标是提升软件创建和分发的效率与可靠性。 | DevSecOps 是一场旨在通过早期纳入安全并贯穿整个软件开发生命周期（SDLC）来保护软件开发的运动。 |
| 参与团队 | 开发人员和运维人员。 | 开发人员、运维人员和安全人员。 |
| 使用的工具 | 多种工具，例如 `IaC` 和 `CI/CD`。 | `CI/CD` 工具和安全流程工具。 |
| 威胁 | 在整个软件开发过程中很少被关注。 | 被发现并处理。 |

我们从 DevOps 中汲取的经验表明，要使计划有效，就必须让运维方更贴近开发方，并打破不同开发人员和运维人员之间的沟通障碍。同样地，保障 DevOps 的安全性需要在安全团队与他们协作的工程师之间建立深厚的联系。安全必须成为服务的一项功能，以为客户提供价值，并且安全团队与 DevOps 团队的内部目标需要保持一致才能实现这一点。

通过将工程师和运维人员紧密联系起来，DevSecOps 文化或方法确保从项目伊始就将安全纳入其中，并在创建过程中尽早落实安全措施。`CI/CD` 流水线中的合规性和安全验证流程也被自动化，作为 DevSecOps 方法的一部分，以在保持高安全标准的同时，不阻碍应用程序的部署速度。

当安全被纳入 DevOps 后，安全团队可以从一开始就将安全控制措施融入产品，而非事后补救。每个人的首要关注点都是公司的整体成功。这样一来，大家达成共识，沟通渠道更加透明，敏感信息也得到更好的保护。将安全整合进 DevOps 的前提是安全团队会采纳 DevOps 实践，并将关注点从仅保护基础设施转变为通过持续改进来保护整个企业。

安全团队以及所有面向工具、基础设施和应用程序的其他安全流程，都必须完全融入现代的 DevOps 文化。目标是产出的软件既质量更高又更安全。

### 安全与云

要享受 DevOps 带来的益处，你无需将系统托管在云端，尽管强烈建议你这样做；云计算在许多企业中扮演着至关重要的角色。

Amazon Web Services (AWS)、Microsoft Azure 和 Google Cloud Platform 只是众多流行的云计算环境中的几个，它们可以满足你的基础设施即服务（IaaS）和平台即服务（PaaS）需求。

它们提供按需弹性容量以适应增长，无需等待硬件部署，并且降低了购买硬件和建立数据中心的前期成本。

这些服务都隐藏于数据中心和网络管理、服务器及存储配置、配置、管理和监控等工作之下。

当使用像 AWS 这样的云基础设施时，你可以访问各种应用程序编程接口（API）来管理账户；划分数据；审计、加密；促进故障转移；存储；监控等等。此外，它们还提供了用于快速建立模板化设置的模板。

但是，你必须熟悉访问和使用这些信息的正确方法。并且，在云运维的共担责任模型下，你需要了解云提供商的责任止于何处、你的责任始于何处，以及如何确保你的云提供商正在履行你对其的要求。

图 8-1 指出了云用户面临的一些最紧迫的安全问题；这些都是众所周知的问题，由专注于计算和网络安全的网络安全公司深信服（Sangfor）提及。

![](img/527969_1_En_8_Fig1_HTML.jpg)

一幅插图描绘了影响云安全的各种因素如下：身份薄弱、应用程序漏洞、恶意内部人员、拒绝服务、数据外部共享、不安全的接口和 API、账户劫持、高级持续性威胁、缺乏可见性以及工具过度饱和。

**图 8-1** 主要的云安全问题

让我们逐一分析这些问题，以便更好地了解从安全角度我们需要关注什么。

#### 身份与凭证薄弱

组织可以借助身份、凭证和访问管理解决方案来控制谁有权访问敏感数据和其他资源。数字数据、计算机网络，甚至像数据中心这样的物理设施都属于潜在的管控范围。

云计算的运用带来了一系列与传统内部系统管理中身份和访问（IAM）管理相关的变更。这些并不是全新的问题。由于云计算对身份、凭证管理和访问控制产生了深远影响，在处理公有或私有云计算时，这些问题就显得更为关键。

凭证和加密密钥绝不应包含在源代码中，也不应发布到面向公众的存储库（如版本控制系统 GitHub、GitLab）中；这样做会使它们面临风险。为了执行密钥管理操作，必须使用得到充分保护的公钥基础设施（PKI）来确保密钥得到正确保护。

另一种方法是为每个身份或用户启用多因素认证（MFA），从而增加另一层安全保护。这种认证方法有助于防止密码盗窃——即当某人利用他人的被盗登录凭证欺诈性地访问系统时发生的情况。

#### 应用程序漏洞

关键安全参数经常存在缺失或错误实施的情况。云配置错误指的是云基础设施中任何可能使你的业务遭受危害的技术缺陷。

应用程序配置错误可能导致许多问题，并允许黑客轻易访问你的基础设施和数据。



#### 恶意内部人员

公司需要警惕的最常见威胁之一便是内部威胁。内部威胁通常指那些可能无意或恶意地利用其访问权限，为外部人员提供公司网络入口的员工。当缺乏基础设施管理且可访问性增加时，在基于云的应用程序中识别恶意内部人员将变得相当困难。

任何拥有敏感信息访问权限且了解公司安全措施的员工，都可能被视为恶意内部人员。内部威胁的四种基本类型是：破坏、欺诈、知识产权盗窃和间谍活动。值得注意的是，尽管普遍看法如此，但疏忽大意并非这些危险的必然根源。

#### 拒绝服务攻击

拒绝服务（DoS）攻击，也称为分布式拒绝服务攻击，其目的是使网络瘫痪，使其无法为预期用户所用。

这种攻击通过向目标系统发送大量流量或向其提供导致其崩溃的信息来实现。一次成功的分布式拒绝服务攻击可能会危及网络数据，这些数据随后可能被用于以目标公司为代价获取经济利益。如今，大多数企业都将关键任务应用程序存储并运行在云端。

#### 外部数据共享

云计算的到来通过使数据更易于获取，改变了文件共享与协作的方式。然而，这种外部访问给您的云系统带来了严重的安全风险。问题源于人们可以轻易分享资源链接并访问多个数据库，从而危及这些资源的机密性。在我们急于让云共享变得更便捷、更具创新性的过程中，我们已经发现基础设施中存在的可利用弱点。

#### 不安全的 API

云服务提供商提供了一系列用户界面（UI）和应用程序编程接口（API），以方便客户管理并与云服务进行交互。所有云服务的安全性和可靠性都取决于这些应用程序接口的完整性。

这些接口必须经过精心设计，以防御出于偶然或恶意目的试图绕过安全策略的行为。这种防护应包括身份验证、访问控制、加密和活动监控。开发不当的 API 可能导致其被滥用，甚至更糟，导致数据泄露。已被破解、损坏或暴露的 API 是许多重大数据泄露事件的根源；对于组织而言，理解在互联网上构建和交付这些接口时必须满足的安全标准至关重要。

通常，系统的 API 和 UI 是对外部人员最可见的元素，并且它们可能是唯一需要保护且拥有公共 IP 地址的资产。

#### 账户劫持

存在账户劫持的风险，即当恶意攻击者获得对特权极高或敏感的账户的访问权限，然后滥用这些账户时发生。

云服务或订阅的账户因其提供的服务性质，在云环境下面临的风险最大。这些账户容易因网络钓鱼、利用基于云的服务漏洞或凭证被盗而受到攻击。

这些威胁虽然各不相同且可能具有毁灭性，但可能在云中造成重大难题，例如数据和资产丢失或服务中断；这些风险源于云服务的组织、运行和交付方式。数据和应用程序驻留于云服务之中。

#### 高级持续性威胁

高级持续性威胁（APT）是复杂的网络攻击形式，包含多个阶段和各种不同的攻击方法。高级持续性威胁并非一时兴起构思或执行的攻击。相反，攻击者会针对特定目标积极策划其攻击计划，然后在较长时间段内发起攻击。

APT 是一种由一个经验丰富、知识渊博的威胁行为者群体策划并执行的网络攻击；攻击者精心准备其活动，使其在较长时期内针对关键目标展开，然后付诸实施。

#### 可见性不足

构建能够抵御网络攻击的适当安全架构，是迁移到云端必须克服的最棘手挑战之一。遗憾的是，许多组织对这一过程所涉及的步骤仍一无所知。

当公司认为将数据迁移到云端仅仅是将其现有的信息技术堆栈和安全控制“直接迁移”到云环境时，他们便使自己的数据暴露于各种潜在风险之下。对安全职责共担模式的理解不足也加剧了这一问题。

#### 工具泛滥

随着对云技术的需求持续增长，满足这些需求的工具也应运而生。每种工具都有其优缺点；工具过多可能导致配置错误，从而使攻击者能够利用这些威胁来访问公司数据。

现在我们已经大致解释了安全和 DevOps，让我们继续。不过，从亚马逊 AWS 的角度来看，亚马逊 AWS 提供了不同的安全服务，允许客户了解其账户上发生的情况并正确保护它们；图 8-2 展示了亚马逊 AWS 内部的安全服务。

![](img/527969_1_En_8_Fig2_HTML.jpg)

截图显示标题为“安全、身份与合规”的页面，列出了各种选项。证书管理器选项以深色阴影突出显示。

图 8-2
亚马逊 AWS 安全服务

在 AWS 中，我们还有其他一些服务，这些服务可被视为对安全目的有帮助，并能指导您保护公司账户，如图 8-3 所示。

![](img/527969_1_En_8_Fig3_HTML.jpg)

截图显示标题为“管理与治理”的页面，列出了各种选项。CloudTrail、Trusted Advisor、Config、Control Tower、Incident Manager、AWS Organizations 和 AWS Resilience Hub 选项被框选。

图 8-3
AWS 有用的安全服务

我将重点介绍其中一些服务。之后，我将介绍如何将 DevSecOps 集成到您的管道中，并向您展示`SonarCloud`和`Checkov`工具的示例，这些工具允许您检查`IaC`中的威胁。

## AWS Artifact

`AWS Artifact`是亚马逊 AWS 提供的一项免费服务。它是一个自助服务门户，允许按需访问合规性报告并签署某些在线协议。

图 8-4 展示了`AWS Artifact`的欢迎界面。

![](img/527969_1_En_8_Fig4_HTML.png)

截图展示了 AWS Artifact 的欢迎页面。右侧有一个对话框，标题为“开始使用 AWS Artifact”，其中包含“查看报告”和“查看协议”选项。

图 8-4
亚马逊 AWS Artifact

点击“查看报告”，您将看到由亚马逊或第三方发布的不同安全报告；见图 8-5。

![](img/527969_1_En_8_Fig5_HTML.png)

AWS 报告页面的截图，其中包括标题、报告周期、类别和描述。

图 8-5
AWS Artifact 报告

## AWS Certificate Manager

`AWS Certificate Manager`（`ACM`）简化了您 AWS 托管网站和应用程序的`SSL/TLS X.509`证书和密钥的管理，包括其生成、存储和续订。



### 使用控制台请求公共证书

在控制台的左侧面板中，找到证书管理器，点击“请求证书”；参见图 8-6。

![](img/527969_1_En_8_Fig6_HTML.png)

AWS 证书管理器页面截图显示了用于选择请求证书的选项，并用箭头标出。右侧显示请求证书页面，其中包含证书类型。已选中“请求公共证书”选项，并点击了“下一步”按钮。

**图 8-6** — 证书管理器，请求证书

下一个页面将是证书的信息，例如域名，该域名可以位于 Route 53 或任何其他第三方解决方案上。

我们有一种验证方法，即如果您有修改 DNS 的权限，可以通过 DNS 进行验证，或者通过电子邮件进行验证；AWS 建议使用 DNS，方法是在创建证书后向您的域名添加一条 `CNAME` 记录。

**注意**：对于在 Route 53 上设置的域名，验证只需几分钟，但第三方解决方案需要 24 到 28 小时。

图 8-7 展示了在 AWS 上所需的证书配置。

![](img/527969_1_En_8_Fig7_HTML.jpg)

一张截图展示了一个标题为“请求公共证书”的页面，包含以下列标题：域名、验证方法信息和密钥算法信息。提供了一个域名输入字段，同时在验证方法和密钥算法中分别选择了 DNS 验证和 RSA 2048 选项。

**图 8-7** — AWS 证书管理器，请求证书配置

点击“请求”按钮，证书的状态将显示为“待验证”，直到您将 `CNAME` 记录添加到您的域名；参见图 8-8。

![](img/527969_1_En_8_Fig8_HTML.jpg)

一张截图展示了一个表格，包含以下组成部分：证书 ID、域名、类型、状态、是否使用和续订资格。

**图 8-8** — AWS 证书管理器，待验证

如果您点击生成的证书，您将看到应添加到您域名的 `CNAME` 记录；您可以手动添加，也可以通过点击“创建记录”按钮添加，如图 8-9 所示。

![](img/527969_1_En_8_Fig9_HTML.jpg)

一张截图展示了一个标题为“域名”的表格，包含以下组成部分：域名、状态、续订状态、类型和 CNAME 名称。屏幕右下角的“在 Route 53 中创建记录”按钮被箭头标出。

**图 8-9** — 证书管理器，Route 53 中的证书验证

您可以从右侧面板列出您的证书，如图 8-10 所示。

![](img/527969_1_En_8_Fig10_HTML.jpg)

一张截图展示了一个标题为“证书”的表格，包含以下组成部分：证书 ID、域名、类型、状态、是否使用、续订资格和密钥算法。屏幕右上角的“请求”按钮被突出显示。

**图 8-10** — AWS 证书管理器服务，列出证书

## Web 应用防火墙

借助 AWS Web 应用防火墙 (WAF)（图 8-11），您可以监控发送到您的安全 Web 应用程序资源的所有 HTTP(S) 流量。以下资源（如负载均衡器、CloudFront、API 网关等）可以受到保护免受攻击。

![](img/527969_1_En_8_Fig11_HTML.png)

一张截图展示了 WAF 服务页面，其中“开始使用”选项被突出显示。屏幕右侧是一个标题为“开始使用 AWS WAF”的框，其中的“创建 ACL”按钮被突出显示。

**图 8-11** — WAF 服务，主页面

您还可以使用 AWS WAF 管理谁可以访问您网站内的内容；每当访问被阻止时，WAF 连接的服务将进行验证并返回 HTTP 状态码 403。

或者，它会根据您指定的标准（例如请求来源的 IP 地址或查询字符串的值）发送您自定义的响应。

接下来，我们谈谈 AWS WAF 的核心组件。

### Web ACL

您可以在 Web 浏览器中创建 ACL，以限制对敏感 Amazon Web Services 数据的访问。要为您的网站建立安全策略，您必须创建一个 Web ACL 并添加规则。Web 请求可以根据规则定义的标准进行检查。规则中还指定了基于满足条件的建议要采取的操作。任何未被规则明确拒绝或允许的请求，都可以根据您指定的 Web ACL 默认操作进行禁止或允许。

### 规则

每条规则都包含一个描述检查标准的语句，以及一个在 Web 请求满足规则要求时要执行的操作。当 Web 请求满足条件时，就会发生匹配。您可以配置规则来拒绝匹配的请求、允许这些请求通过，或者仅计数，您有两个选项：自定义规则或由 AWS 管理的规则。

### 规则组

Web 访问控制列表的规则可以组织成组，以便于重用。

在下一节中，我将向您展示如何使用 Terraform 设置 WAF。使用 IaC 将展示使用它的强大功能。

用于为应用程序负载均衡器配置 WAF Web ACL V2 的 Terraform 模块；该模块接受负载均衡器 ARN，并将支持以下功能：

*   AWS 托管规则集
*   与应用程序负载均衡器 (ALB) 关联
*   阻止 IP 集合

Terraform 将仅包含两个文件。

*   `Main.tf`
*   `Variable.tf`

#### Variable.tf

首先，我们需要定义变量文件，该文件将包含代码中可更改的内容，例如 ARN 或名称，以便将代码部署到不同环境时能够正常运行。

```hcl
variable "name_prefix" {
  type        = string
  description = "用于创建资源的名称前缀。"
}

variable "create_alb_association" {
  type        = bool
  description = "是否创建与 WAF Web ACL 的 ALB 关联。"
  default     = true
}

variable "alb_arn" {
  type        = string
  description = "应用程序负载均衡器 ARN"
  default     = ""
}

variable "tags" {
  description = "传递给资源的标签映射（键值对）。"
  type        = map(string)
  default     = {}
}

variable "rules" {
  description = "WAF 规则列表。"
  type        = any
  default     = []
}

variable "visibility_config" {
  description = "WAFv2 Web ACL 的可视性配置。https://www.terraform.io/docs/providers/aws/r/wafv2_web_acl.html#visibility-configuration"
  type        = map(string)
  default     = {}
}

variable "add_blacklist_rule" {
  type        = bool
  description = "是否添加黑名单规则？"
}

variable "blacklist_ips" {
  type        = list(string)
  description = "要添加的黑名单 IP，当 add_blacklist_rule = true 时需要。"
}

variable "scope" {
  type        = string
  description = "指定这是用于 AWS CloudFront 分配还是区域应用程序。有效值为 CloudFront 或 REGIONAL。要使用 CloudFront，您还必须在 AWS 提供商上指定 region us-east-1（弗吉尼亚北部）。"
  default     = "REGIONAL"
}
```

#### main.tf

主文件将包含 WAF 配置。



```hcl
1. resource "aws_wafv2_ip_set" "blacklist" {
2.    count              = var.add_blacklist_rule ? 1 : 0
3.    name              = "blacklist"
4.    description        = "IPs to blacklist"
5.    scope              = "REGIONAL"
6.    ip_address_version = "IPV4"
7.    addresses          = var.blacklist_ips
8.  }
9.
10. #####
11. # WAFv2 web ACL
12. #####
13. resource "aws_wafv2_web_acl" "main" {
14.    name  = var.name_prefix
15.    scope = var.scope
16.    /* depends_on = [
17.     aws_wafv2_ip_set.blacklist
18.   ] */
19.    default_action {
20.      allow {}
21.    }
22.
23.    dynamic "rule" {
24.      for_each = var.rules
25.      content {
26.        name     = lookup(rule.value, "name")
27.        priority = lookup(rule.value, "priority")
28.
29.        # ip_set 需要 action 块
30.        dynamic "action" {
31.          for_each = length(lookup(rule.value, "action", {})) == 0 ? [] : [1]
32.          content {
33.            dynamic "allow" {
34.              for_each = lookup(rule.value, "action", {}) == "allow" ? [1] : []
35.              content {}
36.            }
37.
38.            dynamic "count" {
39.              for_each = lookup(rule.value, "action", {}) == "count" ? [1] : []
40.              content {}
41.            }
42.
43.            dynamic "block" {
44.              for_each = lookup(rule.value, "action", {}) == "block" ? [1] : []
45.              content {}
46.            }
47.          }
48.        }
49.
50.
51.        # 托管规则组语句需要此项。设置为 none，否则使用 count 来覆盖默认操作
52.        dynamic "override_action" {
53.          for_each = length(lookup(rule.value, "override_action", {})) == 0 ? [] : [1]
54.          content {
55.            dynamic "none" {
56.              for_each = lookup(rule.value, "override_action", {}) == "none" ? [1] : []
57.              content {}
58.            }
59.
60.            dynamic "count" {
61.              for_each = lookup(rule.value, "override_action", {}) == "count" ? [1] : []
62.              content {}
63.            }
64.          }
65.        }
66.
67.        statement {
68.
69.          dynamic "ip_set_reference_statement" {
70.            for_each = length(lookup(rule.value, "ip_set_reference_statement", {})) == 0 ? [] : [lookup(rule.value, "ip_set_reference_statement", {})]
71.            content {
72.              arn = var.add_blacklist_rule ? aws_wafv2_ip_set.blacklist[0].arn : null //lookup(ip_set_reference_statement.value, "arn")
73.            }
74.          }
75.
76.          dynamic "managed_rule_group_statement" {
77.            for_each = length(lookup(rule.value, "managed_rule_group_statement", {})) == 0 ? [] : [lookup(rule.value, "managed_rule_group_statement", {})]
78.            content {
79.              name        = lookup(managed_rule_group_statement.value, "name")
80.              vendor_name = lookup(managed_rule_group_statement.value, "vendor_name", "AWS")
81.
82.              dynamic "excluded_rule" {
83.                for_each = length(lookup(managed_rule_group_statement.value, "excluded_rule", {})) == 0 ? [] : toset(lookup(managed_rule_group_statement.value, "excluded_rule"))
84.                content {
85.                  name = excluded_rule.value
86.                }
87.              }
88.            }
89.          }
90.        }
91.
92.        dynamic "visibility_config" {
93.          for_each = length(lookup(rule.value, "visibility_config")) == 0 ? [] : [lookup(rule.value, "visibility_config", {})]
94.          content {
95.            cloudwatch_metrics_enabled = lookup(visibility_config.value, "cloudwatch_metrics_enabled", true)
96.            metric_name                = lookup(visibility_config.value, "metric_name", "${var.name_prefix}-default-rule-metric-name")
97.            sampled_requests_enabled   = lookup(visibility_config.value, "sampled_requests_enabled", true)
98.          }
99.        }
100.      }
101.    }
102.
103.    tags = var.tags
104.
105.    dynamic "visibility_config" {
106.      for_each = length(var.visibility_config) == 0 ? [] : [var.visibility_config]
107.      content {
108.        cloudwatch_metrics_enabled = lookup(visibility_config.value, "cloudwatch_metrics_enabled", true)
109.        metric_name                = lookup(visibility_config.value, "metric_name", "${var.name_prefix}-default-web-acl-metric-name")
110.        sampled_requests_enabled   = lookup(visibility_config.value, "sampled_requests_enabled", true)
111.      }
112.    }
113.  }
114.
115. #####
116. # WAFv2 web acl 与 ALB 的关联
117. #####
118. resource "aws_wafv2_web_acl_association" "main" {
119.    count = var.create_alb_association ? 1 : 0
120.
121.    resource_arn = var.alb_arn
122.    web_acl_arn  = aws_wafv2_web_acl.main.arn
123.
124.    depends_on = [aws_wafv2_web_acl.main]
125.  }
```

请检查需要使用的输入类型，并根据表 8-2 部署代码。

**表 8-2** WAF Terraform 所需的输入

| 变量 | 描述 |
| --- | --- |
| Region | WAF 的部署区域 |
| blacklist_ips | 将被阻止的 IP 列表 |
| name_prefix | WAF 名称 |
| alb_arn | 将与 WAF 关联的负载均衡器 ARN |
| Tags | 传递给资源的标签映射（键值对）。 |
| create_alb_association | 是否创建与 WAF Web ACL 的 ALB 关联 |
| visibility_config | WAFv2 Web ACL 的可见性配置 |
| add_blacklist_rule | 添加黑名单规则 |
| blacklist_ips | 要添加的黑名单 IP，当 `add_blacklist_rule = true` 时必需 |

创建此类代码的一个好处是，您可以将其作为模块用在其他仓库中，只需调用该仓库本身即可，如下例所示：

```hcl
1. module "waf" {
2.   source                 = "git@github.com:osamaoracle/aws_waf.git"
3.   name_prefix            = var.name_prefix
4.   tags                   = var.tags
5.   rules                  = var.rules
6.   visibility_config      = var.visibility_config
7.   create_alb_association = var.create_alb_association
8.   alb_arn                = var.alb_arn
9.   add_blacklist_rule     = var.add_blacklist_rule
10.   blacklist_ips          = var.blacklist_ips
11. }
```

## Security Hub

AWS Security Hub 为您提供了 AWS 中安全状况的完整视图。它帮助您评估环境状况，并与安全领域采用的标准和最佳实践进行比较。它收集了涉及所有 AWS 账户、服务和兼容的第三方合作伙伴产品的安全事件信息。

然后，这些数据用于帮助您分析安全模式，并确定哪些安全问题应给予最高关注。

**AWS Security Hub 的优势**

*   减少收集和整理数据所需的工作量。Security Hub 减少了跨账户收集和优先处理安全发现所需的工作量。它还通过标准发现格式分析发现数据，消除了处理发现数据的需求。之后，Security Hub 将通过关联所有其他提供商的发现结果，帮助您选择最重要的提供商。

*   它能够自动修复发现结果。Amazon EventBridge 可以与 Security Hub 集成。当收到发现时，您可以设置自定义操作来自动化修复该发现。

*   它将当前安全措施与行业标准和最佳实践进行比较。AWS 推荐的实践和行业标准是 Security Hub 在账户级别自动执行的持续安装和安全检查的基础。



### 启用 Security Hub

您可以通过控制台启用 Security Hub，并同时激活支持的安全标准。

要启用 Security Hub，请按以下步骤操作：

1.  您需要具有相应权限的 IAM 凭证。
2.  首次启动 Security Hub 界面时，选择启用 AWS Security Hub。
3.  Security Hub 所遵循的安全要求在欢迎页面的“安全标准”标题下进行了详细说明。
    1.  只需勾选标准旁边的复选框即可启用该标准。
    2.  取消勾选要停用的标准旁边的复选框。
4.  最后，选中 **启用 Security Hub** 复选框。

如果您想启用多个账户，请按照此存储库中的步骤操作：[`https://github.com/awslabs/aws-securityhub-multiaccount-scripts`](https://github.com/awslabs/aws-securityhub-multiaccount-scripts)。

#### 安全标准

可以使用安全标准提供的一组相关控制来确定是否符合监管框架、行业最佳实践或业务规则；请参见图 8-12。

![](img/527969_1_En_8_Fig12_HTML.png)

截图显示了 Security Hub 页面，其中“摘要”选项被高亮。在右侧的“摘要”标题下，以百分比形式展示了安全标准的安全评分。列表显示了未通过安全检查次数最多的资源。

*图 8-12* – Security Hub，安全标准部分

在 Security Hub 的此部分中可以找到以下信息：

-   控制所分配的安全协议类型
-   应用了任何规则或控制的 AWS 资源
-   在相关时，用于执行控制的 AWS Config 规则
-   控制的所有参数（如果有）

此外，您还可以根据区域查找当前的安全问题，并按严重级别对其进行分类，如图 8-13 所示。

![](img/527969_1_En_8_Fig13_HTML.png)

截图显示了一个名为“按区域划分的发现结果”的框。在屏幕右侧，矩形块表示严重、高、中和低级别区域的值，下方文本显示为“查看多个区域的发现结果”。

*图 8-13* – Security Hub，按区域划分的发现结果

## Trusted Advisor

Trusted Advisor 服务的设计理念融合了 AWS 在服务数十万用户过程中发现的最佳实践。Trusted Advisor 会分析您的 AWS 设置，然后提供建议，帮助您进行更改以降低成本、提高系统可用性和性能，或帮助您修复安全漏洞。

在 Trusted Advisor 界面的“建议”页面上，您可能会看到“查看您 AWS 账户的检查结果”消息。查看结果后，您可以采取建议的操作来解决任何问题。例如，为降低月度费用，Trusted Advisor 可能建议您删除未充分利用的资源，如 Lambda 和 EC2；图 8-14 显示了 Trusted Advisor 控制面板。

如果您为 AWS 账户启用了 Security Hub，则 Trusted Advisor 控制面板将允许您检查已生成的任何发现结果。

Trusted Advisor 会检查以下七个核心事项：

-   权限，S3 存储桶
-   安全组
-   IAM 使用情况
-   根账户，MFA
-   EBS 公共快照
-   RDS 公共快照
-   服务限制

![](img/527969_1_En_8_Fig14_HTML.png)

截图显示了 Trusted Advisor 控制面板，其中“建议”选项被高亮显示。在屏幕右侧，Trusted Advisor 建议页面展示了检查摘要、近期更改以及潜在的月度节省详情。

*图 8-14* – Trusted Advisor 控制面板

单击“安全性”将显示您正在使用的 AWS 服务以及您需要应用或重新配置的安全建议，如图 8-15 所示。

![](img/527969_1_En_8_Fig15_HTML.png)

截图显示了安全建议页面，其中展示了概览和安全检查。安全检查下方的“应用筛选条件”按钮被高亮显示。

*图 8-15* – Trusted Advisor 安全建议

在讨论了 Amazon AWS 中的一些安全服务之后，现在可以解释策略即代码、它如何有益于安全性和合规性，以及它的工作原理。

### 策略即代码

策略可以被视为针对特定情况的一系列规则或策略。它是一种强制执行特定规则和限制的方法，旨在禁止对服务和环境等资源的非法访问。策略计划分为三种不同的类别，即：

-   **安全策略**是组织为确保其基础设施资源安全而实施的组织级策略。
-   **合规性策略**确保系统或资源符合 PCI-DSS、GDPR 或 HIPAA 等标准。这些指南确保合规性。
-   **运营卓越策略**优先确保所有服务和资源都包含可简化日常运营的要素，例如，标记所有可用资源。

策略即代码通过使用高级语言（如 `JSON`）来表达这些规则或计划，从而实现其自动化和管理。基础设施即代码（IaC）涉及将基础设施资源编写为代码。HashiCorp Sentinel、OPA 和 CloudFormation Guard 是流行的策略即代码技术。

策略即代码是 DevSecOps 的产物，DevSecOps 是一种支持“左移”理念的文化。如果在流程的每个阶段都采用安全措施，我们就能更早地发现并解决问题，从而节省时间、精力和金钱。


#### 策略即代码的优势

以下是其优势：

* **与自动化集成**：由于策略以代码形式写入文本文件，我们可以在用于自动化的工具中加以利用。例如，在配置基础设施之前，可以先设置一个管道阶段，用于验证基础设施资源是否满足策略文件中列出的所有要求；这可以在应用基础设施之前完成。
* **版本控制**：将策略定义为代码最显著的好处是，在版本控制系统（VCS）下管理和使用更加简单；它使你能利用版本控制系统的所有现有功能。
* **可访问性**：策略的信息和逻辑直接声明在代码中，并且可以通过注释代码来进一步阐明；这使得策略比仅仅被告知更加易于理解。

作为 CI/CD 策略的一部分，你可以通过多种方式使用策略即代码，如图 8-16 所示。

![](img/527969_1_En_8_Fig16_HTML.jpg)

流程描述如下：DevOps 负责人将请求 GitHub 上的版本控制，继而触发代码质量检查，代码检查依赖于策略，如果代码需要修复，则重新发送给 DevOps；若检查通过，则部署到云端。

**图 8-16** — 策略即代码的一种工作方式

以下是该周期中的具体流程：

1.  DevOps 将代码/新代码上传到版本控制（GitHub、GitLab）。
2.  根据已构建的阶段，一旦创建 PR/MR，管道将自动启动。
3.  其中一个阶段将验证代码（例如 IaC）是否符合策略代码。
4.  如果验证失败，管道将终止；这种情况下，DevOps 工程师必须修改基础设施代码以确保其满足策略；如果一切检查通过，我们将代码发送给云提供商。
5.  基础设施代码已验证可用，因此可以自动部署。

另一种策略即代码的方法称为*预先批准的模板*，它将基于流程被锁定。通常，策略会禁止更改 IaC 的变量，并且不允许对代码进行任何修改。

例如，禁止程序员使用模板并进行细微的配置更改（例如实例类型）。

否则，开发人员可以随意选择任何高端 VM 实例类型，但这可能因成本考虑而被禁止；图 8-17 解释了这一流程。

![](img/527969_1_En_8_Fig17_HTML.jpg)

流程描述如下：开发人员创建 PR 或 MR，这些请求被发送到将启动的管道阶段，阶段中的策略即代码和应用选项会导向云提供商。如果变量违反验证规则，则重新发送 PR。

**图 8-17** — 策略即代码，预定义模板

如图所示，我旨在允许开发人员应用/修改基础设施资源。然而，基于特定规则，我通过消除工单需求和节省 DevOps 时间，来减少等待时间。

如果开发人员在基础设施代码中使用了违反策略的值，管道失败就标志着策略违规。

1.  开发人员将使用模板，根据自身需求更改代码，然后创建拉取/合并请求以允许团队审查。
2.  管道将自动启动，并与策略即代码集成，以检查代码是否符合策略。
3.  管道检查应用程序及其底层基础设施代码。
4.  在所有内容都经过检查验证后，管道系统将运行基础设施代码，为应用程序设置必要的条件。如果验证失败，管道也会失败。

现在我们已经了解了策略即代码，但如何将其与 Amazon AWS 结合使用呢？下一节将解释如何使用它。

### CloudFormation Guard

`CloudFormation Guard` 工具是一个免费的策略即代码验证解决方案；它与 Terraform 和 CloudFormation 等基础设施配置技术兼容。

它允许开发人员设计规则并评估 YAML 或 JSON 格式的结构化数据；它的一个优点是支持 Kubernetes。

有关该工具的更多信息，请参考此仓库：[`https://github.com/aws-cloudformation/cloudformation-guard`](https://github.com/aws-cloudformation/cloudformation-guard)。


### 如何安装 CloudFormation Guard

打开终端，无论是 Mac、Linux 还是 PowerShell。

```
curl --proto '=https' --tlsv1.2 -sSf https://raw.githubusercontent.com/aws-cloudformation/cloudformation-guard/main/install-guard.sh | sh
```

根据你的操作系统，记得将`~/.guard/bin/`添加到`$PATH`中。

或者更简单的方法是使用 `Homebrew`。例如，你可以在 Ubuntu 上高效地配置 Brew，并用它来安装软件包。

```
brew install cloudformation-guard
```

要使用 CloudFormation Guard 验证 CloudFormation 模板，只需运行以下命令：

```
cfn-guard validate -d cloudformation-template-name -r guard-rule-file
```

如何针对你编写的 CloudFormation 模板编写 Guard 策略？

假设我们有一个定义 Amazon EBS 的 CloudFormation 模板，请参考以下内容：

```
---
AWSTemplateFormatVersion: '2023-01-28'
Description: EBS template
Resources:
  SampleVolume:
    Type: AWS::EC2::Volume
    Properties:
      AvailabilityZone: eu-west-1a
      Size: 25
      VolumeType: gp3
```

另一方面，此处的策略即代码或 Guard 可以通过我们使用的特定规则来阻止部署或设置任何其他 EBS。

```
AWS::EC2::Volume {
    Properties {
        Encrypted == true
        Size >= 30
        VolumeType == 'ssd'
        AvailabilityZone == 'eu-west-1b'
    }
}
```

我们需要执行前面的命令来确定我们编写的 CloudFormation 文件是否对应于符合策略的 EBS 磁盘。

```
cfn-guard validate -d mycloudformation-template.yaml -r mypolicy-template
```

输出将如下所示：

```
FAILED rules

cfntestrule/default    FAIL

---

Evaluation of rules cfntestrule against data cfntest.yaml

--

Property traversed until [/Resources/SampleVolume/Properties] in data [cfntest.yaml] is not compliant with [cfntestrule/default] due to retrieval error. Error Message [Attempting to retrieve array index or key from map at path = /Resources/SampleVolume/Properties, Type was not an array/object map, Remaining Query = Encrypted]

Property [/Resources/SampleVolume/Properties/Size] in data [cfntest.yaml] is not compliant with [cfntestrule/default] because provided value [25] did not match expected value [30]. Error Message []

Property [/Resources/SampleVolume/Properties/AvailabilityZone] in data [cfntest.yaml] is not compliant with [cfntestrule/default] because provided value ["us-west-2a"] did not match expected value ["eu-west-2b"]. Error Message []
```

但另一方面，我们可以修改 CloudFormation 模板以满足策略，如下所示：

```
---
AWSTemplateFormatVersion: '2023-01-28'
Description: EBS template
Resources:
  SampleVolume:
    Type: AWS::EC2::Volume
    Properties:
      Encrypted: true
      AvailabilityZone: eu-west-1b
      Size: 30
      VolumeType: ssd
```

针对该策略再次运行上述相同命令，输出将如下所示：

```
PASS rules
cfntestrule/default    PASS
---
Evaluation of rules cfntestrule against data cfntest.yaml
--
Rule [cfntestrule/default] is compliant for Template [mycloudformation-template.yaml]
```

在学习了 CloudFormation Guard 之后，接下来我们进入下一项服务。

## Amazon AWS Service Catalog

AWS Service Catalog 是由 AWS 提供的一项托管服务，它使企业能够提供团队已经批准的目录；AWS IT 服务中包含了任何 AWS 资源，包括 EC2、RDS、应用程序以及更多。参见图 8-18。

![A screenshot depicts the welcome page of the AWS service catalog. A box on the right side titled Amazon Service Catalog Tutorial with the Get Started button highlighted.](img/527969_1_En_8_Fig18_HTML.jpg)

图 8-18 Service Catalog 仪表板

该服务提供了构建服务目录并通过集中式界面授予其他团队访问权限的能力。

IT 管理员或从事 DevOps 的团队可以使用此方法来确保其他团队正确应用合规的基础设施资源。

既然我们在讨论 Service Catalog，那么理解一些概念对您会有所帮助。

**用户：** 支持两种类型的目录：

- **管理员目录**：从名称可以看出，该目录适用于 IT 管理员，它将包含 CloudFormation、访问权限和策略的模板。

- **最终用户目录**：该目录负责对通过目录预置资源感兴趣的团队成员。

**产品：** 您有一个希望在 AWS 上让用户使用的 IT 服务。一个产品包含一个或多个 AWS 资源，例如 EC2 实例、存储卷、数据库、监控配置、网络组件或打包的 AWS Marketplace 产品。产品可以是任何东西，从运行 AWS Linux 的单个计算实例到在其环境中运行的完全配置的多层 Web 应用程序。

**产品组合：** 这些是产品及其设置细节的集合，可以更好地控制哪些客户可以在什么条件下使用某些产品。Service Catalog 允许您为业务中的每个用户角色构建唯一的产品组合，并根据他们的特定需求有选择地授予他们对正确产品组合的访问权限。

**约束：** 最后一个概念是如何为产品部署 AWS 资源；您需要了解有不同的 AWS Service Catalog 约束类型，如下所示：

- 启动约束

- 通知约束

- 模板约束

**第一步是设置 Service Catalog。**

要设置和预置产品及产品组合，您可以使用 AWS 提供的 CloudFormation 模板作为示例。您可以根据需要更改设置。

以下是模板链接：

```
https://awsdocs.s3.amazonaws.com/servicecatalog/development-environment.template
```

此模板将允许您使用 Amazon Linux AMI 启动一个新的 Amazon EC2 机器；该模板允许您更改区域并确定使用哪个 AMI。

为此，将创建一个 EC2 安全组，并允许 SSH 访问。

**第二步是创建产品组合。**

![A screenshot depicts a dialog box titled AWS service catalog with the options listed below. An arrow points to the portfolio option.](img/527969_1_En_8_Fig19_HTML.jpg)

图 8-19 创建产品组合

- 启动 Service Catalog 管理面板。

- 从侧边栏中选择“Portfolios”，如图 8-19 所示。

点击后，您将被重定向到一个新屏幕；点击“Create portfolio”，如图 8-20 所示。

![A screenshot depicts the service catalog page under which the portfolio information is shown. It consists of two tabs, local and imported. The local tab selects which depicts the following details. Name, created time, the portfolio ID, ARN, owner, description, current versus budget, and forecast versus budget. The create portfolio button on the right side of the screen is highlighted.](img/527969_1_En_8_Fig20_HTML.jpg)

图 8-20 产品组合屏幕



根据您的设置填写信息，如图 8-21 所示。

![Figure 8-21](img/527969_1_En_8_Fig21_HTML.jpg)

> 截图显示了服务目录页面，其中列出了创建产品组合所需的信息，例如产品组合名称、描述和所有者。屏幕右下角的创建按钮被高亮显示。

**图 8-21 产品组合配置界面**

点击`Create`，产品组合将被创建；确认创建后再次点击，如图 8-22 所示。

![Figure 8-22](img/527969_1_En_8_Fig22_HTML.jpg)

> 截图显示了服务目录页面，其中列出了创建产品组合所需的信息，例如产品组合名称、描述和所有者。屏幕右下角的创建产品组合按钮被高亮显示。在此之下，创建本地产品组合的按钮也已启用。

**图 8-22 产品组合配置与创建**

创建产品组合后，点击管理产品组合（我们之前创建的）以添加产品，如图 8-23 所示。

![Figure 8-23](img/527969_1_En_8_Fig23_HTML.jpg)

> 截图显示了管理-产品组合信息页面，描述了产品组合详情，并有一个箭头指向创建产品按钮。

**图 8-23 向产品组合添加产品**

在“创建产品”页面上，将以下关于产品的信息输入到相应字段：

*   将产品名称设置为`EC2-Linux`。
*   在**产品描述**中填写`for DevOps Team – EC2 Products`。
*   将**所有者**设置为`DevOps`。
*   将**分销商**留空。
*   对于版本，我们将使用`Amazon AWS`提供的`CloudFormation`模板。
*   将版本名称设置为`v1.0`。

支持详细信息取决于公司情况。

*   **电子邮件联系人**：`Team-email@company.com`
*   **支持链接**：[`http://company.zendesk.com/`](http://company.zendesk.com/)
*   **支持描述**：_________________

图 8-24 展示了此配置。

![Figure 8-24](img/527969_1_En_8_Fig24_HTML.jpg)

> 截图显示了创建产品信息页面，包含产品详情，如名称、描述、所有者和分销商。

**图 8-24 产品配置**

产品创建完成后，下一步是设置约束。

如图 8-25 所示，选择产品组合内的第二个选项卡。

![Figure 8-25](img/527969_1_En_8_Fig25_HTML.jpg)

> 产品页面截图，包含以下信息：名称、ID、类型、分销商、提供方和描述。箭头指向约束选项卡和产品名称。

**图 8-25 创建约束**

使用“创建约束”页面将`EC2-Linux`指定为我们之前创建的产品；最后，选择`Template`作为约束类型；见图 8-26。

![Figure 8-26](img/527969_1_En_8_Fig26_HTML.jpg)

> 创建约束页面截图，包含以下详情：产品和约束类型。一个箭头指示已选择约束类型模板。创建约束按钮在屏幕右上角高亮显示。

**图 8-26 为产品创建约束**

在“模板约束”下选择文本编辑器选项；我们将使用以下规则：

```
{
  "Rules": {
    "Rule1": {
      "Assertions": [
        {
          "Assert" : {"Fn::Contains": [["t2.medium", "t2.small"], {"Ref": "InstanceType"}]},
          "AssertDescription": "Instance type should be t2.medium or t2.small"
        }
      ]
    }
  }
}
```

从上述规则中你可以了解到，`EC2`实例类型必须只能是`t2.small`或`t2.medium`；见图 8-27。

![Figure 8-27](img/527969_1_En_8_Fig27_HTML.jpg)

> 模板约束信息页面截图，显示了方法和文本编辑器详情，以及一个示例代码。

**图 8-27 模板约束**

我们需要设置访问权限，以允许用户使用此产品组合，如图 8-28 所示；通过点击“授予访问权限”，您将在`AWS IAM`下看到三个不同的选项。

![Figure 8-28](img/527969_1_En_8_Fig28_HTML.jpg)

> 产品组合访问信息页面截图，包含名称、主体类型和 ARN。箭头指向屏幕顶部的访问选项卡和屏幕右侧的授予访问权限按钮。

**图 8-28 授予访问权限以允许用户使用产品组合**

*   **用户组**
*   **角色**
*   **用户**

您可以通过以下两种方式之一让其他人查看您的产品组合。您的产品组合可以通过两种方式与其他账户共享：通过授予您账户中已存在的 IAM 主体（用户组、角色或用户）访问权限，或者通过指定主体名称（用户组、角色或用户）；见图 8-29。

![Figure 8-29](img/527969_1_En_8_Fig29_HTML.jpg)

> 授予对管理产品组合访问权限的信息页面截图，描述了以下详情：访问类型和用户组。在访问类型下，IAM 主体选项已被选中。屏幕底部的授予访问权限按钮被高亮显示。

**图 8-29 授予产品组合访问权限**

之后，您应尝试以您分配的授权用户身份登录，导航到`AWS Service Catalog`，点击**产品**，然后点击**启动**。

尝试设置先前角色中指定的实例类型（`t2.medium`或`t2.small`）之外的任何其他实例类型；见图 8-30。错误信息将类似如下：

**实例类型应为 t2.medium 或 t2.small（与我们之前设置的一样）。**

![Figure 8-30](img/527969_1_En_8_Fig30_HTML.jpg)

> 截图展示了头部实例类型，下面有一个输入字段用于 EC2 实例类型。输入字段中的文本被高亮显示。

**图 8-30 启动新产品**

服务目录确保最终用户能够提供合法允许的资源。



## 静态代码分析

静态代码分析是一种主要独立于编程语言及其执行计算环境来分析代码的过程。无需运行软件即可完成此操作。

这种经过验证的策略能够识别任何代码中的漏洞和缺陷，无论其编写所用的编程语言是什么，因为在分析过程中程序并未运行。即使程序首次启动之前，静态分析也可能帮助发现错误。发现错误不仅能降低修复问题的成本，而且快速的反馈循环还有助于引导程序员的工作。有时，编码者甚至可以修复他们原本未知的漏洞。静态分析工具通过提供攻击场景和代码结构细节来促进知识传递。

此外，当安全研究人员发现一种新型攻击以寻找潜在入口点时，静态分析工具简化了重新审查大量代码的过程。分析历史代码以发现新发现的错误类型至关重要，因为软件中的某些安全缺陷可能在未被发现前潜伏多年。

虽然两者都不理想，但漏报对安全构成的威胁要大得多；换句话说，当工具本应检测到程序中的缺陷却没有检测到时，就发生了漏报。误报和漏报是任何静态分析技术不可避免的副产品。绝大多数工具都会同时产生这两种情况。

静态代码分析可以使用不同的工具，接下来将介绍最常见的一种。

### Checkov

在 DevOps 中，有多种选项可用于保护代码安全，你可以为代码增加一层额外的安全防护，以扫描代码并确保不存在威胁。一个著名的知名开源工具是 `Checkov`。无论是使用 `Terraform`、`CloudFormation`、`Kubernetes`、`Helm`、`ARM Templates` 还是 `Serverless` 框架，`Checkov` 的统一命令行界面都能轻松管理和评估来自这些平台及其他平台的 IaC 扫描结果。

该工具的安装很简单；我使用的是 Ubuntu。按以下步骤安装：

```
1. sudo apt update
2. sudo apt install software-properties-common
3. sudo add-apt-repository ppa:deadsnakes/ppa
4. sudo apt install python3.7
5. sudo apt install python3-pip
6. sudo python3.7 -m pip install -U checkov
```

要在流水线中设置 `Checkov` 工具，首先需要定义你使用的 CI/CD 工具以及公司内部的配置；第二步是编写流水线阶段，该阶段将调用工具，根据名为 `.checkov.check.yaml` 的文件检查 IaC 代码。你可以随意命名该文件。

查看以下流水线阶段，它根据上述文件调用 `Checkov` 工具；我还将分享文件配置：

```
1. .terraform:test: &terraform_test
2.   stage: security-check
3.   image:
4.     name: bridgecrew/checkov:2-pyston
5.     entrypoint:
6.       - '/usr/bin/env'
7.       - 'PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
8.   script:
9.      - (if [ -f "${TF_STATE_NAME}.cache" ]; then checkov -f ${TF_STATE_NAME}.cache; checkov -d . --config-file $CHECKOV_CONFIG_FILE; checkov -d .terraform --config-file
10.         $CHECKOV_CONFIG_FILE; else exit 0; fi );
```

注意此变量：

```
1. CHECKOV_CONFIG_FILE = ${CI_PROJECT_DIR}/.checkov.check.yaml
```

`checkov.check.yaml` 文件的配置如下所示：

```
1. compact: true
2. directory:
3.    - modules
4. download-external-modules: false
5. evaluate-variables: true
6. external-modules-download-path: .external_modules
7. framework: all
8. no-guide: false
9. output: cli
10. quiet: false
11. skip-fixes: true
12. skip-check: [CKV_AWS_18, CKV_AWS_144]
13. skip-suppressions: true
14. soft-fail: false
```

流水线运行后，`Checkov` 将根据上述文件开始运行；如果代码符合检查标准，它将被部署，并会给出代码摘要，如下例所示：

```
Passed checks: 4, Failed checks: 0, Skipped checks: 0
Check: "Ensure all data stored in the S3 bucket is securely encrypted at rest."
PASSED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
Check: "Ensure the S3 bucket has access logging enabled."
PASSED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
Check: "Ensure all data stored in the S3 bucket have versioning enabled."
PASSED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
Check: "S3 Bucket has an ACL defined which allows public access."
PASSED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
```

否则，你需要修复代码中的问题，如下例所示：

```
Passed checks: 3, Failed checks: 1, Skipped checks: 0
Check: "Ensure all data stored in the S3 bucket is securely encrypted at rest"
PASSED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
Check: "Ensure the S3 bucket has access logging enabled"
PASSED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
Check: "Ensure all data stored in the S3 bucket have versioning enabled"
PASSED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
Check: "S3 Bucket has an ACL defined which allows public access."
FAILED for resource: aws_s3_bucket.aws-bucket
File: /s3.tf:1-25
```

如果你需要关于此工具的更多信息，请参考 [`https://www.checkov.io/`](https://www.checkov.io/).

### SonarQube

基于 Java 的 `SonarQube` 是一款由 SonarSource ([`https://www.sonarsource.com/`](https://www.sonarsource.com/)) 开发的免费开源程序，同时提供云端和本地部署方案。能够进行静态代码分析是确保应用程序中所有代码达到高标准且安全使用的重要一步；开发团队可以借助 `SonarQube` 展示其代码质量。由于 `SonarQube` 能与 CI/CD 流水线无缝集成，因此可以对开发者的贡献进行自动化代码分析；这降低了发布存在缺陷（如安全性差或代码过于复杂）的应用程序的可能性。

#### 安装 SonarQube

支持使用 `Sonar` 镜像通过手动和自动化 Docker 容器两种方式安装 `SonarQube`。如果你有 Azure 订阅，还可以从 Azure 市场部署 `SonarQube` 虚拟机。

##### 手动安装

我不会详细说明手动安装步骤，因为 `SonarQube` 需要以下先决条件：

* Java，或者你可以使用 Oracle JRE 或 OpenJDK
* PostgreSQL 数据库、Oracle 或 MS SQL Server
* Web 浏览器
  * 安装 `SonarQube` CE（社区版）。
  * 从 `$SONARQUBE-HOME/conf/sonar.properties` 文件配置数据库访问。
  * 启动 Web 浏览器。


好的，作为高级文档工程师和翻译员，以下是按照要求翻译的中文版本。


#### Docker 安装

如果你需要为测试或演示目的进行设置，可以从 Docker Hub 的 [`https://hub.docker.com/sonarqube/`](https://hub.docker.com/sonarqube/) 下载 Docker 引擎和 SonarQube 社区版的官方 Docker 镜像。

或者，你也可以使用 Helm 进行安装，并通过此 GitHub 仓库将其部署到 Kubernetes 上：

[`https://github.com/SonarSource/helm-chart-sonarqube/tree/master/charts/sonarqube`](https://github.com/SonarSource/helm-chart-sonarqube/tree/master/charts/sonarqube)

通过 Helm 安装非常简单。你只需执行以下操作：

```
1. helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube
2. helm repo update
3. kubectl create namespace sonarqube
4. helm upgrade --install -n sonarqube sonarqube/sonarqube
```

此外，你还可以从云提供商提供的 AWS Marketplace 安装 SonarQube，如图 8-31 所示。

![](img/527969_1_En_8_Fig31_HTML.png)

这是一张 AWS Marketplace AMIs 页面的截图，其中列出了 SonarQube 的各种产品，并突出显示了每个产品对应的选择按钮。

图 8-31

AWS Marketplace, SonarQube

在持续集成环境中使用 SonarQube 时，开发者通常需要等待很长时间才能获得分析结果。在查看代码分析结果之前，用户必须提交他们的更改并等待 CI 过程完成；SonarQube 可以轻松集成到你的 CI/CD 管道中。

为了解决这个问题，你需要使用另一个名为 SonarLint 的工具，它允许进行实时代码分析。这个工具的优点在于，你可以将其与 VS Code 集成，并在编写代码时使用它，如图 8-32 所示。

![](img/527969_1_En_8_Fig32_HTML.jpg)

这是一张截图，展示了一个列出各种产品的对话框，箭头指向带有文本 SonarLint 的输入框、应用程序的安装按钮以及屏幕左侧的图标。

图 8-32

VS Code SonarLint

另外，你可以使用 Terraform 通过以下方式配置 SonarQube。在设置提供程序时，必须输入一个 URL 和凭证（用户名和密码或令牌）。

```
1. terraform {
2.   required_providers {
3.     sonarqube = {
4.       source = "jdamata/sonarqube"
5.     }
6.   }
7. }
8.
9. provider "sonarqube" {
10.     user   = "admin"
11.     pass   = "admin"
12.     host   = "http://127.0.0.1:9000"
13. }
```

### SonarCloud

另一个可以集成到 CI/CD 管道中并增加额外安全层的工具是 SonarCloud（图 8-33）。

![](img/527969_1_En_8_Fig33_HTML.jpg)

这是一张 SonarCloud 欢迎页面的截图。

图 8-33

SonarCloud 仪表板

这是一种基于云的服务，用于分析代码以发现错误并提高质量。

SonarCloud 的算法在搜索问题时非常谨慎。这些工具旨在减少误报的发生。

问题分为三个不同的类别。

- **代码异味**：代码中不会直接影响程序功能的问题，但可能会导致将来出现更大、更难以修复的问题，并使维护变得更加困难。如果及早发现这些问题，可以减少应用程序中的技术债务。

- **错误**：阻止程序按预期运行的编程错误。代码的可靠性会受到影响。

- **安全缺陷**（也称为漏洞）：程序中攻击者可能用来获得对系统未授权访问的缺陷。

SonarCloud 旨在包含在软件开发生命周期中，以便在生产环境出现问题之前进行干预和阻止；它发生在编辑器、拉取请求和实际代码中。参见图 8-34。

![](img/527969_1_En_8_Fig34_HTML.png)

这是一张截图，展示了在“初始化”和“验证”标题下列出的功能，这些功能由复选标记指示。

图 8-34

将 SonarCloud 添加到管道中

我们需要提到，SonarCloud 对于扫描 IaC 来说仍然很新，这项功能是在 2021 年添加的；文档说明将发现并检查以下类型的安全威胁：

-  允许在 S3 存储桶上使用公共 ACL 或策略是安全敏感的。
-  授权与 S3 存储桶进行 HTTP 通信是安全敏感的。
-  禁用 S3 服务器访问日志记录是安全敏感的。
-  禁用 S3 存储桶的服务器端加密是安全敏感的。
-  向所有经过身份验证的用户授予对 S3 存储桶的访问权限是安全敏感的。
-  存在允许匿名访问 S3 存储桶的策略是安全敏感的。
-  未版本化或暂停版本控制的 S3 存储桶是安全敏感的。

在我看来，在撰写本章时，SonarCloud 将不是你扫描 IaC（例如 Terraform）的首选；长期以来，市场上已经有其他工具了。

如图 8-35 所示，你可以将版本控制仓库添加到 SonarCloud，以确保其没有错误和安全问题。

![](img/527969_1_En_8_Fig35_HTML.jpg)

一张 SonarCloud 项目页面的截图，其中“清除所有过滤器”按钮被突出显示。它有 6 个选项卡：项目、质量配置、规则、质量阈、成员和管理。项目选项卡由过滤器、质量阈和可靠性选项组成。

图 8-35

包含一个仓库的 SonarCloud

点击该仓库。

SonarCloud 将提供所有关于已完成操作的信息和见解，并扫描该仓库；参见图 8-36。

![](img/527969_1_En_8_Fig36_HTML.jpg)

一张最新活动页面的截图，展示了第一次分析和新的分析。指向左侧的箭头指示第一次分析下的一个问题，指向右侧的箭头指示已通过的复选框。

图 8-36

仓库内部的 SonarCloud

如果点击其中一个分支，你将看到扫描所需仓库的完整信息，如图 8-37 所示。

![](img/527969_1_En_8_Fig37_HTML.png)

一张摘要页面的截图，展示了已通过的质量阈，由一个复选框指示。

图 8-37

仓库的完整信息

如果你需要检查代码及其质量，SonarCloud 允许你通过选择“代码”选项卡来实现；参见图 8-38，其中展示了 Terraform 结构以及 SonarCloud 检查的要点。

![](img/527969_1_En_8_Fig38_HTML.jpg)

一张截图，展示了一个文件夹列表，其中包含行数、错误、漏洞、代码异味、安全热点、覆盖率和重复项的值。行数、错误、漏洞、代码异味和安全热点的值均为零，而覆盖率和重复项则没有提供数据。

图 8-38

SonarCloud 代码选项卡

到目前为止，DevSecOps 是在讨论 DevOps 时需要考虑的首要重要事项之一。

此外，AWS 提供了多种可用于此目的的服务；另一个可用的工具叫做 Amazon CodeGuru。



### Amazon CodeGuru

代码审查过程将在所有开发人员完成代码编写并提交拉取请求以将其合并到上游分支后开始。通常由项目团队负责人审查代码；但人工检查所有代码可能非常耗时。

代码审查过程至关重要，但绝不能增加审查者的负担或成为开发过程中的障碍。我们可以使用多种代码审查工具来自动化检查代码的过程。目前市场上一些知名产品（如`SonarQube`）可以为我们完成这项工作。

此外，亚马逊刚刚推出了一项名为`Amazon CodeGuru`的新服务（图 8-40），它可以进行代码评估并提供有关应用程序性能的信息。它有助于提高程序的稳定性，使我们能够深入研究，并减少我们花费在发现挑战性问题上的时间。此类问题包括敏感数据、竞态条件、未定义函数以及缓慢的资源泄漏。见图 8-39。

![](img/527969_1_En_8_Fig39_HTML.png)

一张截图显示了`Amazon CodeGuru`的欢迎页面，右侧有一个框，其中包含用于开始的输入字段。

图 8-39
`Amazon CodeGuru`仪表板

以下是`CodeGuru`提供的一些功能：

-   **审查器**：为静态代码提供自动化代码检查和审查。
-   **分析器**：在程序运行时提供对性能的可见性和建议。

为了更深入地了解`CodeGuru`，让我们通过以下示例：将`CodeGuru`与`CodeCommit`集成，分析拉取请求。

![](img/527969_1_En_8_Fig40_HTML.jpg)

一张创建仓库页面的截图显示了以下详细信息：仓库名称、描述和标签。标有“为 Java 和 Python 启用 Amazon Code Guru Reviewer”的复选框被选中。屏幕顶部和底部用于创建仓库的按钮分别被高亮显示。

图 8-40
创建`CodeCommit`仓库并启用`CodeGuru`

1.  第一步是在`Amazon AWS`内创建一个`CodeCommit`仓库；见图 8-40。

![](img/527969_1_En_8_Fig41_HTML.png)

一张`CodeGuru`页面的截图显示了各种选项，其中“仓库”选项被选中。仓库的信息显示在屏幕右侧。屏幕右上角的“关联仓库并运行分析”按钮被高亮显示。

图 8-41
我们之前创建的与`CodeGuru`关联的仓库

2.  要上传代码，请访问[`https://github.com/OsamaOracle`](https://github.com/OsamaOracle)并从那里上传代码，但在此之前，请转到`CodeGuru`并检查关联的仓库。

见图 8-41。

你可以通过以下方式上传代码：

![](img/527969_1_En_8_Fig42_HTML.jpg)

一张`poc-test`页面的截图显示了`poc-test`中`main.tf`信息的代码行。右上角的“创建拉取请求”按钮用一个箭头指示。

图 8-42
在`CodeCommit`中创建拉取请求

3.  创建一个名为`test`的新分支，对代码进行一些更改，然后将更新后的版本推送到仓库。之后，我们将从`test`分支向`main/master`分支提交一个拉取请求。见图 8-42。

```
1. git clone ssh://git-codecommit.eu-west-1.amazonaws.com/v1/repos/poc-test
2. cp Python-new-file-devops poc-test
3. git add .
4. git commit -m "First draft."
5. git push origin master
```

![](img/527969_1_En_8_Fig43_HTML.jpg)

一张截图显示了`Amazon CodeGuru`审查器的文本。文本描述了如何在设置中从该仓库取消关联`Amazon CodeGuru`审查器。“前往仓库设置”的文本被高亮显示。

图 8-43
详细信息部分

4.  完成此操作后，在`CodeGuru`下，详细信息部分将在你提交拉取请求时提供建议。见图 8-43。

![](img/527969_1_En_8_Fig44_HTML.jpg)

一张`CodeGuru`仪表板的截图显示了以下详细信息：服务概览、代码审查和分析组 2。

图 8-44
`CodeGuru`仪表板

5.  `CodeGuru`仪表板将提供有关哪些审查待处理或已完成（审查状态）的信息；完成代码分析并给出所需的建议需要 10 分钟；见图 8-44。

![](img/527969_1_En_8_Fig45_HTML.jpg)

一张建议页面的截图显示了资源的链接，每个链接中的“安全性”按钮被高亮显示。

图 8-45
`CodeGuru`建议

6.  一旦状态显示拉取请求已完成，点击它，你将看到与代码相关的建议，如图 8-45 所示。

## 总结

在本章中，我重点介绍了 DevOps 与安全性之间的关系，即一个名为 DevSecOps 的概念；我提到了 Amazon AWS 和第三方提供的不同工具。

我提供了一个使用这些工具的真实场景示例。你了解了`SonarQube`和`SonarCloud`之间的区别，以及如何集成 Amazon AWS 服务来提供一个包含安全层的完整 DevOps 解决方案。

再次强调，没有绝对的好工具或坏工具，这完全取决于公司的配置、预算和用例；可以看到，持续集成和交付流水线是自动化的，但在某些阶段仍需要人工审查。

下一章将介绍 DevOps 工程师最常用的工具之一：`Kubernetes`。该章将详细说明什么是`Kubernetes`，以及`Kubernetes`架构、`Kubernetes`对象，以及如何以不同方式创建`Kubernetes`。

既然我们在谈论 Amazon AWS，我们将涵盖 Amazon EKS 以及如何管理`EKS`的真实示例。

