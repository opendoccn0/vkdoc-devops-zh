# 账户安全

默认情况下，预配的 Snowflake 账户配置为允许公共互联网访问。为了正确保护我们的 Snowflake 账户，我们应该定义安全态势，了解安全控制的定义位置，选择适合我们目的的控制措施，匹配并设置相应的 Snowflake 配置选项，最重要的是，实施适当的监控以确保已设置的选项在我们有意更改之前保持不变。

完全不接触任何安全控制也可以使用 Snowflake。如果本书旨在加速如何快速使用 Snowflake，那么这一部分可能看起来不相关。由于安全是 Snowflake 一切工作的核心，我认为充分理解安全的“为什么、如何以及是什么”至关重要，因为对 Snowflake 安全缺乏全面的理解，可能会导致不完整的安全态势，更有可能犯错，并且最坏的结果更确定会发生。

网络安全一直都很重要，并且应该成为我们议程的首要事项。防范攻击正变得越来越重要。最近的一项估计表明，每年有 80% 的组织会经历某种形式的网络攻击，媒体头条也经常曝光公司和政府部门的数据被扰乱。

> **注意**
>
> 网络安全是每个人的问题——每时每刻。

你还应该知道，Snowflake 正在不断改进；新功能会引入新的安全选项，细节之处往往充满陷阱。本章将深入代码。终于！我听到你说了。总算有些实际的东西可以让技术爱好者享受了。希望如此！

我们采取整体方法，研究如何定义安全控制以及如何选择信息来源来建立我们的安全态势，并以此为基础构建我们的监控。在实施了选定的控制措施后，我们必须进行监控，以确保设置不会被无意更改或被恶意行为者更改。

本章中的章节会指引你查阅 Snowflake 之外功能的文档。我的目标是提供一些指导和信息，供你进一步研究，并提供一个起点，同时认识到每个组织都有不同的工具和方法。

最后，鉴于本章篇幅有限，不可能涵盖所有功能或近期的行为变更（如果有的话）。

### 安全特性

按设计宗旨，安全性是 Snowflake 的核心。Snowflake 的每一个方面都内嵌了安全控制。本章将讨论`RBAC`，并指出 Snowflake 的`RBAC`模型与其他`RDBMS`厂商在运作方式上的根本区别。

Snowflake 特有的安全特性提供了分层防御，但这只有在我们有效地实施控制和监控时才成立。我们可以实施尽可能最佳的安全态势，但如果不进行监控以确保我们的控制措施保持不变，并在检测到入侵时发出警报，那么我们或许能侥幸平安，但却无法确定。试着去向你所在组织的 CIO、监管机构或刑事调查员解释吧。

这个区别非常重要。一些传统数据库会互换使用*账户*和*用户*这两个词。在 Snowflake 的术语中，*账户*是 Snowflake 配置的最外层容器。用户可以是最终用户或服务用户，他们可能有权使用 Snowflake 中的对象，但只能通过角色来实现。Snowflake 没有直接将权限授予用户的功能。

`RBAC`将在下一章中介绍，值得深入阅读，原因有二。首先，您很可能正在从某个传统数据库供应商迁移，而该供应商的安全性并非从一开始就已内嵌。其次，纠正误解比建立新概念更难。我曾以为我理解了`RBAC`，但直到我深入思考这个问题，我才意识到我遗漏了一些关键信息。

#### 系统访问

要访问任何系统，您必须知道端点——即服务配置的位置。我们都熟悉统一资源定位符（`URL`），并且每天都在不假思索地使用它们。支撑每个`URL`的是一个互联网协议（`IP`）地址，而每个`IP`地址可能实现多个端口，其中最常用的是端口 80（超文本传输协议（`HTTP`））和端口 443（超文本传输安全协议（`HTTPS`））。查看您的浏览器并注意前缀。`HTTPS`的一个例子是`[`docs.snowflake.com/en/user-guide/admin-security-fed-auth.xhtml`](https://docs.snowflake.com/en/user-guide/admin-security-fed-auth.xhtml)`。现在大多数网站默认使用`HTTPS`。无类别域间路由（`CIDR`）将在后续提及。请注意稍后讨论的 Snowflake 网络策略中的`/0`网络掩码。网络技术本身就很复杂，是一个专门的课题。我已经介绍了一些术语，其中`HTTPS`和`CIDR`关系最密切。

在访问系统时，我们必须批准每个用户。在大多数组织中，这通常是一个正式流程，要求用户提交访问请求并获得其经理的批准，然后由另一个团队处理，该团队在系统上配置用户，或通过集中配置工具自动创建，并在请求完成时通知用户。

一旦用户被告知其系统访问权限，我们必须考虑他们如何物理连接到系统。这个过程称为*身份验证*。您知道用户名和密码本质上是不安全的。我们自欺欺人地认为每个人都记得他们每天与之交互的每个系统的唯一生成密码。我们必须考虑通过其他方式来验证用户身份。

我们可用的工具之一是实施`HTTPS`。想象一根安全的管道连接您的桌面到一个已知的端点，数据通过它流动。`HTTPS`依赖于安全证书。我们不需要了解证书的内容，因为这一切都在“幕后”为我们处理好了，但现在您知道了。身份验证也可以通过单点登录（`SSO`）自动实现，这将在后面讨论，届时我们不再需要通过用户名和密码登录。相反，我们依赖 Active Directory（`AD`）或 Okta 的成员身份来决定是否允许我们登录。

权限（Entitlement）是关于“谁能做什么”。我们的组织有数百个系统。一家大型欧洲银行大约有 10,000 个不同的系统。他们的人力资源部门大约有 147 个不同的系统，而他们的股票交易部门约有 90 个不同的系统。

我们需要一个单一的地方来基于角色概要记录权限。换句话说，如果我在组织内执行工作职能 X，我需要访问系统 A、B 和 C 的权限，以执行针对每个系统的操作 J、K 和 L。由此可见，不仅网络技术复杂，身份验证和权限也同样复杂。

幸运的是，我们还可以使用 Microsoft Active Directory 联合身份验证服务（`ADFS`）、Okta 以及其他一些工具来管理映射到我们系统中权限的组成员身份。如果每个系统都能与`ADFS`或 Okta 集成，并且用户角色在我们的人力资源系统中是静态的，那么我们就有可能在入职、内部调岗和离职时实现用户配置和权限的自动化。

#### 安全态势

没有哪个系统可以声称没有适当的需求验证就能达到其目标。Snowflake 的安全性也不例外。

组织通常有一个定义明确、正式阐述的安全态势，并随着威胁演变和具有安全特性的新功能发布而积极维护。我们的安全态势必须包含这些目标：防止数据泄露，并只允许适当授权的数据访问。组织持有大量敏感、机密和高度受限的数据，这些数据对竞争对手、恶意行为者和好奇者具有巨大价值。数据泄露造成的经济处罚仅受管辖司法管辖区的限制，并且不限于金钱；声誉可能比经济处罚更重要，而多年建立起来的信任关系很容易被侵蚀。

数据泄露不仅指数据从内部系统泄露到外部。我们的业务同事依赖我们系统中数据的完整性，利用信息和结果来做出关键的业务决策，因此我们必须确保我们的数据不被恶意行为者篡改，也不能通过进入我们网络的“后门”被访问。我们有时可能会识别出使用了不当控制、未经授权使用或不安全存储的数据集。在这种情况下，我们必须向网络安全同事报告，以便他们记录和修复。

我们还必须确保我们的系统对所有正确授权、有权限的客户和系统接口可用，并尽可能利用被证明不易受攻击的复杂身份验证机制。用户名和密码组合是我们最不喜欢的身份验证方式。有多少读者在多个系统上使用相同的密码？

我们还有法律和监管要求，这些要求会适应已知威胁并针对可预见的威胁准备防御。

网络安全是一场不断变化且日益复杂的“猫鼠游戏”。但长时间工作、与高级管理层一起进行补救电话会议、每小时进行一次支持电话会议，这些都毫无乐趣。这些我都经历过，对于不熟悉这种情况的人，请通过保持最佳的安全态势来继续保持陌生吧。

##### 攻击向量

攻击向量伴随着员工的流动性而产生，以下我们提出一些常见问题并加以解决，以降低遭受网络安全攻击的机会。

-   在组织内调任新职位时，旧职位的权限未被移除，而新职位又被授予新权限的情况多久发生一次？

-   管理者是否总是按时对其下属进行权限复核？

-   所有员工的职位权限是否始终通过 Active Directory 组（或等效组）的成员身份来配置？

-   我们是否为生产环境配置了单独的 Snowflake 环境？有关单独环境问题的更多信息，请参阅本章中的“变更包”一节。

-   我们以什么频率扫描基础架构，以确保我们的安全态势保持不变？

-   我们上次进行渗透测试是什么时候？

你可能想知道这些问题与确保我们 Snowflake 环境的安全性有何关联。你将在本章后面部分找到答案。

##### 防患于未然

俗话说：“预防胜于治疗。” 如果出现问题，至少我们可以在某些情况下立即使用一些工具进行恢复。Snowflake 拥有一个不可变的一年期查询历史记录，用于协助调查。`Time Travel` 功能覆盖最多 90 天的任意历史时间点；如果尚未启用，请立即为你的生产环境启用它。最后，Snowflake 还提供了一个额外的 7 天数据恢复安全保障，注意需要联系 Snowflake 支持以获取安全保障协助。

但我们注重的是预防，而非治疗，所以让我们先定义我们的安全态势，这样我们就有了一个工作的基准。图 4-1 引用于 [`www.nist.gov/cyberframework`](http://www.nist.gov/cyberframework)，说明了我们安全框架的组成部分以及需要解决的依赖关系。

![](img/521073_1_En_4_Fig1_HTML.jpg)

图 4-1 安全框架

我们的第一步是识别需要保护的资产。一些组织拥有所有系统、技术、供应商和产品的中央目录。但很多组织没有，而对于那些有中央目录的组织来说，产品目录是否是最新的呢？

最近，`Log4j` 零日漏洞攻击引起了广泛关注。更成熟的组织还会记录软件版本，并拥有稳健的补丁更新和测试周期，以确保其资产保持最新，并且补丁不会破坏他们的系统。关于 Snowflake，未发现 `Log4j` 零日漏洞攻击的漏洞，并且已立即发布通信以安抚所有客户。

*基本维护*是通过应用补丁来更新代码的做法。这本质上是预防性的，而且幸运的是，这一切都由 Snowflake 的每周补丁更新来处理，但请参阅本章后面关于变更包的部分。

保护涉及防止对硬件、网络、办公室、基础设施等进行未授权访问的物理和逻辑措施。保护还建立了专门设计用于防止未授权访问的护栏和软件，例如防火墙、防病毒软件、网络策略、多因素身份验证、用于特权账户使用的紧急访问机制、定期环境扫描以及许多其他预防措施，其中一部分适用于 Snowflake。

警报涉及监控已应用的保护措施，并在达到阈值或安全态势被破坏时发出警报，以便尽快通知监控团队并实现快速响应。我们检测和响应警报的速度越快，就能越快地从事件中恢复。

我们已经确定 Snowflake 是本书要保护的资产。虽然我们的 AWS、Azure 和 GCP 账户同样重要，但它们基本不在本书的讨论范围内，但你会发现同样的原则也适用。

回到我们对 Snowflake 的重点，我们在哪里可以找到一套公认的、用于降低 Snowflake 网络安全风险的全球标准？欢迎来到美国国家标准与技术研究院（NIST）。

##### 美国国家标准与技术研究院（NIST）

NIST 是美国商务部下属的一个组织，负责发布网络安全标准 [`www.nist.gov/cyberframework`](http://www.nist.gov/cyberframework)。

以下引用自 [`www.snowflake.com/legal/security-addendum/`](http://www.snowflake.com/legal/security-addendum/) 上的 Snowflake 安全附录。

> *Snowflake 维护着一个基于 NIST 800-53（或行业公认的后续框架）的全面文档化安全计划，根据该计划，Snowflake 实施和维护旨在保护服务及客户数据的机密性、完整性、可用性和安全性的物理、管理和技术保障措施（“安全计划”）。*

NIST 是一个大型网站；找到你需要的内容并非易事。定义 Snowflake 安全控制的一个绝佳起点，且直接引用于 Snowflake 安全附录的地址是： [`https://csrc.nist.gov/Projects/risk-management/sp800-53-controls/release-search#!/controls?version=5.1`](https://csrc.nist.gov/Projects/risk-management/sp800-53-controls/release-search%2523%2521/controls%253Fversion%253D5.1)

选择“安全控制”（Security Controls）→“所有控制”（All Controls）查看完整列表，在撰写本文时，该列表包含 322 项单独的控制。自然，只有一部分适用于保护我们的 Snowflake 账户。每项控制都必须根据 Snowflake 所提供的功能来进行考量。

既然我们已经确定了一个值得信赖的安全控制来源并审查了其内容，下一步就是识别相应的 Snowflake 控制。然后，我们通过实施已识别的变更来保护我们的 Snowflake 账户，并应用有效的监控来检测违规行为，通过警报通知我们的支持团队，他们将响应、修复和补救，从而实现有效的服务恢复。之后，我们可以进行事后总结和管理层报告。

##### 我们的首个管控措施

通过理解首个管控措施所要达成的目标，我们可以确定以下内容：

-   我们的管控措施旨在将允许的操作限制在特定场景和情形下。

-   我们的管控措施融入了 Snowflake 的最佳实践建议。

-   我们的管控措施需要形成文档，其实施和监控工作应由独立的开发团队负责。

-   管控策略需定期进行审查。

根据您对 Snowflake 的了解以及上述解读，您可能会认为第一个（众多管控中的）措施与使用 Snowflake 提供的管理角色有关，因此可用于为使用最高权限的 Snowflake 内置 `ACCOUNTADMIN` 角色设置防护栏。如果贵组织已启用 `ORGADMIN` 角色，我们可能会考虑将此管控措施扩展至涵盖 `ACCOUNTADMIN` 和 `ORGADMIN` 两个角色。或者，我们也可以创建一个标准不同的第二项管控措施。

在构建我们的安全态势时，贵组织可能还需要考虑其他因素。示例如下：

-   此管控措施是否会影响个人身份信息 (PII)？

-   此管控措施是否会影响商业敏感信息？

在定义管控措施时，我们还必须实施有效的监控和告警。这将在第 6 章中介绍，该章提出了一套基于模式的工具集。

我们的监控应涵盖以下内容：

-   检测到管控措施被违反时触发告警，同时认识到存在这种情况下的合法用例。

-   审查触发的告警并确定适当的行动，是接受为合法行为，否则进行调查、升级、补救和修复。

-   记录每条告警及其响应，并定期向管理层报告。

在确定了管控措施及其生命周期后，我们现在可以定义具体的细节，可能如下所示：

> `SNOWFLAKE_NIST_AC1`

>

> **范围与允许用途：**

>

> Snowflake 内置角色 `ACCOUNTADMIN` 不得用于日常的一般管理用途，而是保留给那些无法使用其他角色的必要操作。`ACCOUNTADMIN` 角色的使用应仅针对系统维护活动或系统监控活动进行预先规划，并在使用前预先通知运维支持团队。

>

> **Snowflake 最佳实践：**

>

> Snowflake 建议将 `ACCOUNTADMIN` 的使用权限分配给至少两名指定人员，以防止组织失去对该角色的访问能力。我们建议分配 `ACCOUNTADMIN` 角色给第三个通用用户，该用户需在紧急访问（break-glass）条件下才能使用。

>

> **实施：**

>

> 无法阻止有权限的用户使用 `ACCOUNTADMIN` 角色。

>

> **审查周期：**

>

> 此策略应每年审查一次。

>

> **敏感数据：**

>

> 此管控措施与敏感数据无关。

>

> **监控：**

>

> 任何使用 `ACCOUNTADMIN` 角色的行为都应在 5 分钟内被检测到，并通过电子邮件通知到 `your_email_group@your_organization.com`。

>

> **行动：**

>

> 运维支持团队需判断 `ACCOUNTADMIN` 的使用是否合理，这可能涉及在变更控制下的必要维护或软件发布。对于所有其他情况下的 `ACCOUNTADMIN` 使用，需识别用户和用途，终止会话，上报至直线经理，进行调查、补救和修复。

确切的措辞根据需求而有所不同，但这是典型行动的概要。

请注意，我们最初的需求中隐含了一个假设：管控措施由某一团队定义，其实施则交由另一个团队。这是一种良好实践，也符合职责分离的原则。

对所有必需的管控措施“照此办理，重复执行”。通常，您的网络安全专业人员会与 Snowflake 主题专家 (SME) 协作，共同定义合适的管控措施。

#### Snowflake 安全选项

一旦定义了我们的管控措施，就需要找到实施、后续监控、告警和响应的方法。本节在解释“为什么”要实施每种典型管控措施的同时，对其进行阐述。此列表并非详尽无遗。随着 Snowflake 的发展成熟，新的管控措施会逐渐显现，并且您稍后会看到，Snowflake 的监控建议存在一个缺口。

##### 网络策略

在我看来，我们的第一项控制措施是最需要实施的。网络策略用于限制从特定 IP 范围对 Snowflake 的访问。根据我们的安全态势以及对 Snowflake 账户的使用方式，对于是否实施网络策略，我们可能会有不同的看法。对于仅限内部业务使用 Snowflake 的高度监管组织，网络策略是强制性的；而对于其他允许第三方通过公共互联网登录的组织，则可能并非必需。

无论是否必需，了解网络策略都是明智之举。它们通过 IP 黑名单（优先应用）和 IP 白名单（随后应用）提供了深度防御的访问控制，从而降低不当访问和数据丢失的风险。

在此讨论中，我们假设需要两种网络策略：第一种策略为我们的 Snowflake 账户划定安全边界，仅允许已知 IP 范围的访问；第二种策略则为特定的服务用户启用来自已知 IP 范围的访问权限。相应的控制措施可以表述为：“所有 Snowflake 账户必须阻止来自 <贵组织> 内部网络边界之外位置的未经授权访问，但经网络安全部门批准的地点除外。”

> **注意**
>
> Snowflake 将带有 `/0` 掩码的 CIDR 范围解释为 `0.0.0.0/0`，实际上允许开放的公共互联网访问。
>
> 因此，我们的网络策略中不得包含任何带有 `/0` 的 CIDR 范围。

在创建网络策略时，无法声明一个会阻止当前连接会话的 IP 范围并尝试立即实施该网络策略。此外，在使用网络策略时，任何连接会话都会优先应用可选的 `BLOCKED_IP_LIST`，随后再应用 `ALLOWED_IP_LIST`。

现在我们就可以放心地创建网络策略了，因为我们知道自己不会把自己锁在外面。首要任务是确定允许访问的有效 IP 范围。这些 IP 可能来自各种工具和来源。您的网络安全团队应了解此列表，并批准您的网络策略实施计划。自然，网络安全团队可能希望在首次实施后确认网络策略已正确应用，并确保此后进行有效的监控。有了获批的 IP 范围，我们可能只需要定义 `ALLOWED_IP_LIST`。

您必须执行以下命令来配置 Snowflake 账户的网络策略。

```
USE ROLE securityadmin;
CREATE NETWORK POLICY 
ALLOWED_IP_LIST = ( '', '', ... )
COMMENT = '';
ALTER ACCOUNT SET NETWORK POLICY = ;
```

虽然我们可以声明多个账户网络策略，但在任何给定时间，只能有一个账户网络策略生效。

为了允许从已知且经批准的互联网位置进行访问，我们需要第二个网络策略，这次是针对特定连接的。我们可以按需声明任意数量的网络策略，每个策略除了单个生效的账户网络策略外，都有特定的关注点。一个例子是从 Azure 上的 Power BI 连接到 AWS 上的 Snowflake。这种东西向连接来自已知的 IP 范围，您的 O365 管理员会知道这些范围。

要配置 Power BI 网络策略，我们执行以下命令。

```
USE ROLE securityadmin;
CREATE NETWORK POLICY 
ALLOWED_IP_LIST = ( '', '', ... )
COMMENT = '';
```

我们可以使用以下命令来分配 Power BI 网络策略。

```
USE ROLE useradmin;
ALTER USER 
SET NETWORK POLICY = ;
```

当 Power BI 服务用户尝试登录时，系统会针对分配的网络策略的 `ALLOWED_IP_LIST` 范围检查其 IP 地址。

当然，我们也希望能够查看已声明的网络策略。

```
USE ROLE securityadmin;
SHOW NETWORK POLICIES IN ACCOUNT;
SHOW NETWORK POLICIES;
DESCRIBE NETWORK POLICY ;
```

最后，我们可能想要删除某个网络策略。

```
USE ROLE securityadmin;
ALTER ACCOUNT UNSET network_policy;
ALTER USER  UNSET network_policy;
DROP NETWORK POLICY IF EXISTS ;
DROP NETWORK POLICY IF EXISTS ;
```

通过这些命令，我们可以管理网络策略。监控和告警将在后续内容中讨论。实施这些操作与实施其他监控模式一样，需要遵循一些步骤。

在第 6 章的监控部分，此设置被称为 `SNOWFLAKE_NIST_NP1`。

##### 阻止未经授权的数据卸载

我们的下一项控制措施可能是阻止数据卸载到用户指定的互联网位置。当然，根据您的安全态势和用例，可能确实需要允许数据卸载，在这种情况下，应忽略此控制措施。用户指定的互联网位置可以是任何受支持的端点。实际上，用户自行决定将数据卸载到哪里；对于大多数组织而言，这可能是数据泄露的主要来源。

我们可以使用以下命令来实施此控制措施。

```
USE ROLE accountadmin;
ALTER ACCOUNT SET prevent_unload_to_inline_url = TRUE;
```

同样，以下命令可移除该控制措施。

```
ALTER ACCOUNT UNSET prevent_unload_to_inline_url;
```

在第 6 章的监控部分，此设置为 `SNOWFLAKE_NIST_AC2`。

##### 限制数据卸载到指定位置

我们的下一项控制措施可能是将数据卸载限制到指定的、系统映射的互联网位置。当然，根据您的安全态势和用例，可能确实需要允许数据卸载到任何用户定义的位置，在这种情况下，应忽略此控制措施。系统映射的互联网位置只能是那些通过存储集成映射的受支持端点，从而将数据出口限制在已知位置。

实施此控制措施的优势显而易见。软件开发所伴随的严谨性确保了在实施存储集成之前，相关位置已经过审查和批准。

我们可以使用以下命令来实施此控制措施。

```
USE ROLE accountadmin;
ALTER ACCOUNT SET require_storage_integration_for_stage_creation  = TRUE;
ALTER ACCOUNT SET require_storage_integration_for_stage_operation = TRUE;
```

同样，以下命令可移除该控制措施。

```
ALTER ACCOUNT UNSET require_storage_integration_for_stage_creation;
ALTER ACCOUNT UNSET require_storage_integration_for_stage_operation;
```

在第 6 章的监控部分，此设置为 `SNOWFLAKE_NIST_AC3`。

##### 单点登录 (SSO)

当我们创建 Snowflake 账户时，所有用户都会被分配用户名和密码。您知道，用户名和密码容易受到恶意行为者的攻击，导致凭证被盗，进而可能引发数据丢失、声誉受损和经济处罚。我们的网络安全同事理所当然地坚持要求我们保护好凭证。SSO 是我们可用的工具之一，它使我们可以不再依赖用户名和密码，而是通过集中的工具进行身份验证。

Snowflake SSO 文档位于 [`https://docs.snowflake.com/en/user-guide/admin-security-fed-auth-overview.xhtml`](https://docs.snowflake.com/en/user-guide/admin-security-fed-auth-overview.xhtml)。实施 SSO 依赖于拥有联合身份验证。本节将解释集成 ADFS 所需的步骤以及一些故障排除信息。当然，SSO 集成方式因可用工具而异，因此对于使用其他 SSO 提供商的读者，我们提前致歉，限于篇幅（和时间）无法对所有可用选项进行更广泛的探讨。

> **注意**
>
> Snowflake 支持通过公共网络或 PrivateLink 进行 SSO，但不能同时支持两者；更多信息请参见下文关于 PrivateLink 的内容。

安全断言标记语言 (SAML) 是一种开放标准，允许身份提供商 (IdP) 将授权凭证传递给服务提供商 (SP)。在我们的场景中，Snowflake 是服务提供商，微软 ADFS 是身份提供商。由于组织中角色和职责的划分，设置 SSO 既需要 SME 知识，也需要对 ADFS 的管理员访问权限。

###### 步骤 1. 在 ADFS 中配置身份提供者

第一步是为您的组织生成一个 IdP 证书。为此，您可能需要与具备相应经验的领域专家合作，而 Snowflake 在[`https://docs.snowflake.com/en/user-guide/admin-security-fed-auth-configure-idp.xhtml`](https://docs.snowflake.com/en/user-guide/admin-security-fed-auth-configure-idp.xhtml)提供的指南可能会对该专家有所帮助。

在此步骤中生成的 IdP 证书将用于步骤 3。

###### 步骤 2. 配置 Snowflake 用户

Snowflake 用户必须与 IdP 声明匹配。我们假设电子邮件地址是标识 Snowflake 用户和 ADFS 用户的通用单位。创建新的 Snowflake 用户时，您必须将 `LOGIN_NAME` 设置为与 ADFS 用户匹配，密码设置为 `NULL`，并将 `MUST_CHANGE_PASSWORD` 设置为 `FALSE`。请注意，`DISPLAY_NAME` 可以不同，并且您可以替换为自己的信息。

```
USE ROLE useradmin;
CREATE USER IF NOT EXISTS abc
PASSWORD             = NULL
DISPLAY_NAME         = 'Abc Def'
LOGIN_NAME           = 'abc.def@your_adfs_domain.com'
MUST_CHANGE_PASSWORD = FALSE
DEFAULT_ROLE         = dummy_role;
```

或者，以下内容适用于已有用户。

```
USE ROLE useradmin;
ALTER USER abc SET
LOGIN_NAME           = 'abc.def@your_adfs_domain.com',
PASSWORD             = NULL
MUST_CHANGE_PASSWORD = FALSE;
```

###### 步骤 3. 指定 IdP 信息

现在，您可以使用 IdP 证书来设置 `SAML_IDENTITY_PROVIDER` 值：[`https://docs.snowflake.com/en/sql-reference/parameters.xhtml#saml-identity-provider`](https://docs.snowflake.com/en/sql-reference/parameters.xhtml%2523saml-identity-provider)。请注意，该证书是一个很长的字母数字字符串。

```
USE ROLE accountadmin;
ALTER ACCOUNT SET saml_identity_provider =
{
"certificate": "",
"ssoUrl": "https://",
"type"  : "ADFS",
"label" : "SSO"
};
```

请注意，标签只能包含字母和数字。标签不能包含空格和下划线。

与所有全局服务层参数一样，可以使用 `SHOW` 命令访问当前值。

```
USE ROLE accountadmin;
SHOW PARAMETERS LIKE 'SAML_IDENTITY_PROVIDER' IN ACCOUNT;
```

###### 步骤 4. 启用 SSO

一旦完成了前面的步骤，就可以启用 SSO。

```
USE ROLE accountadmin;
ALTER ACCOUNT SET sso_login_page = TRUE;
```

登录 Snowflake 时，将会出现 SSO 登录框，如图 4-2 所示。

![](img/521073_1_En_4_Fig2_HTML.png)

图 4-2  

已启用 SSO 的 Snowflake 登录界面

之后尝试登录 Snowflake 时，应该会出现图 4-2 所示的登录对话框，此时您应该能够点击“使用 SSO 登录”按钮。随后会弹出一个对话框，提示输入用户名和密码，如图 4-3 所示。

![](img/521073_1_En_4_Fig3_HTML.jpg)

图 4-3  

Snowflake 登录对话框

输入您组织域登录的凭据，系统将针对您的 IdP 进行身份验证，并允许访问 Snowflake。

#### 故障排除

有时，配置 SSO 可能会出现问题。本节提供故障排除信息。我无法涵盖所有情况，但会提供有助于诊断根本原因的工具信息。

使用 Firefox，搜索“saml tracer firefox”。您应该会看到类似于图 4-4 的结果。

![](img/521073_1_En_4_Fig4_HTML.jpg)

图 4-4  

Firefox SAML-tracer

下载并安装浏览器 SAML-tracer 插件，完成后，在 Firefox 浏览器的右上角，查找图 4-5 中突出显示的图标。

![](img/521073_1_En_4_Fig5_HTML.jpg)

图 4-5  

Firefox SAML-tracer 图标

点击该图标，会弹出一个包含跟踪信息的窗口。请注意，跟踪信息会根据打开的浏览器标签页和显示的页面自动刷新。对于成功的跟踪，会看到一片绿色响应。如果出现告警，响应则为琥珀色或红色。尝试登录 Snowflake。您可能会看到类似图 4-6 所示的内容。

![](img/521073_1_En_4_Fig6_HTML.jpg)

图 4-6  

SAML-tracer 消息

点击每条消息，并导航到跟踪器底部的“SAML”选项卡，您会看到类似于图 4-7 的内容。

![](img/521073_1_En_4_Fig7_HTML.jpg)

图 4-7  

SAML-tracer 消息内容

您可能需要与您的 ADFS 管理员合作来解决问题。Snowflake 也可能提供一些线索，但您需要首先启用 Snowflake Account Usage 存储，如第 6 章所述。以下示例代码用于识别登录尝试及对应的错误代码。

```
USE ROLE accountadmin;
SELECT *
FROM   snowflake.account_usage.login_history
WHERE  error_code IS NOT NULL
ORDER BY event_timestamp DESC;
```

从[`https://docs.snowflake.com/en/user-guide/errors-saml.xhtml`](https://docs.snowflake.com/en/user-guide/errors-saml.xhtml)提供的信息中识别 `error_code`。

更多信息请参阅 [`https://docs.snowflake.com/en/user-guide/admin-security-fed-auth-use.xhtml#using-sso-with-aws-privatelink-or-azure-private-link`](https://docs.snowflake.com/en/user-guide/admin-security-fed-auth-use.xhtml#using-sso-with-aws-privatelink-or-azure-private-link)。

##### 多因素认证 (MFA)

目前默认未启用 MFA。每个用户必须手动配置 MFA。涵盖 MFA 所有方面的 Snowflake 文档位于 [`https://docs.snowflake.com/en/user-guide/security-mfa.xhtml`](https://docs.snowflake.com/en/user-guide/security-mfa.xhtml)。

注意

Snowflake 强烈建议具有 `ACCOUNTADMIN` 角色的用户必须使用 MFA。

图 4-8 演示了如何使用 Snowflake 用户界面配置 MFA，并假设您已登录。在屏幕右上角，点击向下箭头打开选项，然后选择“首选项”。

![](img/521073_1_En_4_Fig8_HTML.jpg)

图 4-8  

Snowflake 用户界面选项

确认您的电子邮件地址后，点击“注册 MFA”链接，如图 4-9 所示。

![](img/521073_1_En_4_Fig9_HTML.jpg)

图 4-9  

Snowflake 用户界面首选项

在您的手机上，下载并安装 DUO Mobile。系统会发送一个二维码。扫描该二维码。请注意，系统可能会提示您升级手机操作系统。注册完成后，刷新“首选项”选项。您会看到您的手机号码已显示。

##### 跨域身份管理系统（SCIM）

若未集成 SCIM，则无法自动化创建和移除 Active Directory 中维护的 Snowflake 用户与角色。支持的身份提供商（IdP）包括 Microsoft Azure AD 和 Okta。SCIM 集成可自动在两端点之间交换身份信息。

> 注：我使用*端点*一词来描述恶意行为者可利用的任何网络接入点。

在本示例中，我们集成 Snowflake 与 Azure AD，以自动配置和取消配置用户及角色，从而通过 Azure AD 实现用户和基于角色的访问控制（RBAC）的自动化配置。Snowflake 相关文档请参见[`docs.snowflake.com/en/user-guide/scim-azure.xhtml`](https://docs.snowflake.com/en/user-guide/scim-azure.xhtml)。图 4-10 展示了所需各个组件之间的交互关系。

![图 4-10 - SCIM 架构示意图](img/521073_1_En_4_Fig10_HTML.png)

在 Snowflake 中的第一步是配置一个名为`aad_provisioner`的角色，该角色专为 Azure AD 配置而创建，并授予该新角色创建用户和角色的权限。
```

```sql
USE ROLE accountadmin;
CREATE OR REPLACE ROLE aad_provisioner;
GRANT CREATE USER ON ACCOUNT TO ROLE aad_provisioner;
GRANT CREATE ROLE ON ACCOUNT TO ROLE aad_provisioner;
```

我们还将新角色分配给`ACCOUNTADMIN`，以遵循 Snowflake 的最佳实践。

```sql
GRANT ROLE aad_provisioner TO ROLE accountadmin;
```

下一步是建立安全集成，这是一个 Snowflake 对象，用于在本示例中提供 Snowflake 与 Azure AD 之间的接口。

```sql
CREATE OR REPLACE SECURITY INTEGRATION aad_provisioning
TYPE        = SCIM
SCIM_CLIENT = 'azure'
RUN_AS_ROLE = 'AAD_PROVISIONER';
```

现在生成 SCIM 令牌，以便在 Azure AD 中更新。更多信息请访问[`docs.snowflake.com/en/sql-reference/functions/system_generate_scim_access_token.xhtml`](https://docs.snowflake.com/en/sql-reference/functions/system_generate_scim_access_token.xhtml)。

```sql
SELECT system$generate_scim_access_token ( 'AAD_PROVISIONING' );
```

返回的值应类似于图 4-11 所示的值。

![图 4-11 - SCIM 访问令牌](img/521073_1_En_4_Fig11_HTML.jpg)

其余步骤请参考 Azure 文档：[`docs.microsoft.com/en-us/azure/active-directory/saas-apps/snowflake-provisioning-tutorial`](https://docs.microsoft.com/en-us/azure/active-directory/saas-apps/snowflake-provisioning-tutorial)，将图 4-11 生成的令牌更新到 Azure AD 中，然后进行测试。

##### PrivateLink

`PrivateLink`是一项 AWS 服务，用于在 AWS 账户与 Snowflake 之间创建具有安全端点的 VPC 直连，而无需经过公共互联网。与之对应的、用于在 AWS 账户与本地环境之间建立安全端点直连的组件是 AWS Direct Connect，如图 4-12 所示。

![图 4-12 - 安全网络架构示意图](img/521073_1_En_4_Fig12_HTML.png)

`PrivateLink`需要 Snowflake 支持团队的协助，配置过程可能需要最多两个工作日。更多信息请参考文档：[`docs.snowflake.com/en/user-guide/admin-security-privatelink.xhtml`](https://docs.snowflake.com/en/user-guide/admin-security-privatelink.xhtml)。请注意，您的企业网络配置可能需要进行调整以允许连接。

如果遇到连接问题，您可能需要使用`SnowCD`进行诊断，并在防火墙上开放端口（特别是 80 和 443 端口）。更多信息请访问[`docs.snowflake.com/en/user-guide/snowcd.xhtml#snowcd-connectivity-diagnostic-tool`](https://docs.snowflake.com/en/user-guide/snowcd.xhtml#snowcd-connectivity-diagnostic-tool)。

##### 数据加密

数据加密是确保数据安全的主要手段。Snowflake 使用底层云服务提供商的存储，对于 AWS 而言即 S3 存储桶。我们尚未讨论数据在 S3 中*如何*得到保护，但大家都清楚*为何*需要保护。

Snowflake 高度重视安全性——确实非常重视。接下来的几页内容无法充分阐述 Snowflake 在安全方面投入的巨大努力。这份白皮书需要注册才能下载，但非常值得花精力去阅读：[www.snowflake.com/resource/industrial-strength-security-by-default/](http://www.snowflake.com/resource/industrial-strength-security-by-default/)。

##### 三重密钥安全（Tri-Secret Secure）

默认情况下，Snowflake 使用四个密钥级别对数据进行加密。

- 根密钥由 Snowflake 硬件安全模块维护

- 账户主密钥单独分配给每个 Snowflake 账户

- 表主密钥单独分配给每个存储数据的对象

- 文件密钥单独分配给每个 S3 文件

图 4-13 来自 Snowflake 文档：[`docs.snowflake.com/en/user-guide/security-encryption-manage.xhtml#understanding-encryption-key-management-in-snowflake`](https://docs.snowflake.com/en/user-guide/security-encryption-manage.xhtml#understanding-encryption-key-management-in-snowflake)。它展示了这些密钥之间的关系。

![图 4-13 - 默认密钥层级](img/521073_1_En_4_Fig13_HTML.png)

###### 定期密钥更新（Periodic Rekeying）

密钥更新的一个好处是限制了密钥的活跃使用时长，从而使得外部攻击更难实施。此外，定期密钥更新允许 Snowflake 自上次生成密钥以来提高加密密钥长度，并使用改进的加密算法。密钥更新可确保所有客户数据（无论新旧）都使用最新的安全技术进行加密。

定期密钥更新每 30 天用新密钥替换活跃密钥，自动停用旧的账户主密钥和表主密钥——这一切在后台默默进行，无需任何操作，完全由 Snowflake 自动透明管理。定期密钥更新需要企业版或更高版本。更多信息请访问[`docs.snowflake.com/en/user-guide/security-encryption.xhtml#encryption-key-rotation`](https://docs.snowflake.com/en/user-guide/security-encryption.xhtml#encryption-key-rotation)。

遵循 NIST（美国国家标准与技术研究院）的建议，Snowflake 确保所有客户数据，无论何时存储，都始终使用最新的安全技术进行加密。

我们可能发现内部数据分类和保护要求将定期密钥更新作为一项基本防护措施，尤其是在数据分类信息不可用时。启用定期密钥更新是最佳实践，应尽可能采用。

以下命令用于启用定期密钥更新。

```sql
USE ROLE accountadmin;
ALTER ACCOUNT SET periodic_data_rekeying = TRUE;
```

自然，我们希望监控该账户设置是否持续生效，我将在第 6 章中讨论这一点。

###### `客户管理密钥（CMK）`/`自带密钥（BYOK）`

针对使用 Business Critical Edition 及更高版本的客户，还可以实施一项可选的安全防护措施。您已经了解了 Snowflake 如何使用密钥层级结构保护数据，而这里还提供了一层额外的保护：客户可以添加自己的密钥，即所谓的 `CMK` 或 `BYOK`。实施 `CMK` 的优势在于，客户可以自行决定通过禁用密钥来停用已部署 `CMK` 的账户。请注意，访问账户内的数据需要该密钥，没有密钥，Snowflake 也无法提供帮助。

在深入了解 `CMK` 的实施细节之前，您必须考虑客户如何管理该密钥。`CMK` 需要生成并安全存储。并非所有组织都有专门管理加密密钥的团队，那么，如何安全地创建和维护本地管理的密钥呢？

以 `AWS` 作为我们的平台为例，以下步骤提供了一个概要。

1.  生成密钥。

    1.  创建自定义策略以限制密钥删除。

    2.  创建自定义 IAM 角色并附加该策略。

    3.  按如下方式创建 `密钥管理存储（KMS）CMK`：

        1.  对称 KMS 密钥。

        2.  名称和描述。

        3.  标签。

        4.  选择要附加的 IAM 角色。

5.  设置使用权限。

6.  审核并创建 `CMK`。

2.  将 `KMS CMK ARN` 共享给 Snowflake。

    1.  提交支持工单。

3.  Snowflake 提供一个密钥策略代码，需将其添加到密钥策略中。

4.  Snowflake 确认账户重新密钥操作已完成。

当然，本指南并非规定性文件，也不涉及关于 `AWS` 账户安全的控制措施。

##### S3 安全配置文件和扫描

严格来说，`AWS S3` 存储桶的安全性并非 Snowflake 特有的问题，但在外部阶段的上下文中提及它，是为了提供应用安全性的整体视图。正如本书中多次提及的，`S3` 是进入 Snowflake 的门户。

每个组织都针对 `S3` 存储桶制定了策略或模板安全设置，并配备了适当的安全扫描工具，例如 `Checkpoint Software Technologies CloudGuard`。当然，任何扫描工具的配置和使用都超出了本书的讨论范围，在此提及是为了全面性，因为加载到 `S3` 中的工件也必须防止未授权访问。

##### 渗透测试

在新团队成员、管理层或监管机构希望确认我们所有控制措施均已到位且渗透测试是最新的时候，渗透测试这个主题偶尔会在组织中被重新提起。从交付的角度来看，矛盾的是，渗透测试并不在我们的掌控之中。仅仅做出这样的声明而不解释原因是不够的，本节将提供背景和理由。

了解渗透测试的目标是找到部分答案的关键，以下是来自 [`www.ncsc.gov.uk/guidance/penetration-testing`](http://www.ncsc.gov.uk/guidance/penetration-testing) 的定义。

> 注意：一种通过尝试破坏 IT 系统的部分或全部安全性来获得对该系统安全性的信心的方法，其使用的工具和技术与攻击者可能使用的相同。

对 Snowflake 环境进行压力测试自然符合 Snowflake 公司的最佳利益，他们持续投入大量精力以确保 Snowflake 的安全。但要做到这一点，其使用的工具和技术必须保密。任何恶意行为者都希望知道部署了哪些工具和技术，以及覆盖范围中的哪些漏洞可能暴露弱点或提供可乘之机。任何产品供应商最不希望看到的就是零日漏洞被利用。还有人记得 `Log4j` 吗？

由于无法直接了解 Snowflake 的工具和方法，我们必须依赖其他方式来验证其方法。幸运的是，Snowflake 提供了我们可以依赖的外部验证和认证，如图 4-14 所示。

![](img/521073_1_En_4_Fig14_HTML.png)

*图 4-14 Snowflake 安全认证*

但本节内容与渗透测试相关。除了普遍可用的证明之外，我们的组织如何才能从细节层面获得保证？

图 4-15 概述了 Snowflake 代表我们执行的操作。

![](img/521073_1_En_4_Fig15_HTML.png)

*图 4-15 Snowflake 安全操作*

组织与 Snowflake 公司之间的合同谈判中包括一项条款，即向指定人员披露已进行的渗透测试的详细信息。这些指定人员应为网络安全专家，因为所披露的信息高度敏感。因此，接收者名单必须保持精简。

我们能够依赖的最后一份证据是 Snowflake 的现场安全 `CTO`，他们是能够以演示文稿和文档形式向我们的网络安全同事解释相关主题的专家。

基于以上解释，我相信有足够的证据来满足我们当前的关切，同时提供了如何深入探究的信息。最后，更多信息可在 [`www.snowflake.com/product/security-and-trust-center/`](http://www.snowflake.com/product/security-and-trust-center/) 找到，上述部分内容也来源于此。

#### 时间旅行

简要讨论一下“`时间旅行`”账户安全功能很重要。如第 3 章所述，您必须确保生产环境将“`时间旅行`”功能设置为 90 天。建议所有其他环境都启用该功能，以便应对开发过程中偶尔出现的事故。是的，我们都经历过。在第 6 章的监控中，此设置对应的是 `SNOWFLAKE_NIST_TT1`。

#### 变更捆绑包

变更捆绑包会对您的应用程序代码库进行行为更改，并会预先通知注册用户。请参阅 [`https://community.snowflake.com/s/article/Pending-Behavior-Change-Log`](https://community.snowflake.com/s/article/Pending-Behavior-Change-Log)。

> 注意：变更捆绑包是在账户级别应用的；因此，对于同时包含生产和非生产环境的单个账户，在应用变更捆绑包之前应格外审慎。

在某些情况下，可能需要启用某个变更捆绑包作为其他活动的前置条件。例如，在撰写本文时，要参与某些私有预览，必须启用一个指定的变更捆绑包。要管理变更捆绑包，请以变更捆绑包 `'2021_10'` 为例，逐行运行以下命令。

```
/******************************/
/**** 启用变更捆绑包 ****/
/******************************/
USE ROLE accountadmin;
-- 检查启用前状态
SELECT system$behavior_change_bundle_status('2021_10');
-- 应用变更捆绑包
SELECT system$enable_behavior_change_bundle('2021_10');
-- 检查启用后状态
SELECT system$behavior_change_bundle_status('2021_10');
```

当然，`启用后`状态应返回 `ENABLED`，之后便可以开始测试。别忘了移除先前创建的所有测试对象和角色。

若要禁用变更捆绑包，请逐行运行以下命令。

```
/*******************************/
/**** 禁用变更捆绑包 ****/
/*******************************/
USE ROLE accountadmin;
-- 检查禁用前状态
SELECT system$behavior_change_bundle_status('2021_10');
-- 应用变更捆绑包
SELECT system$disable_behavior_change_bundle('2021_10');
-- 检查禁用后状态
SELECT system$behavior_change_bundle_status('2021_10');
```

当然，`禁用后`状态应返回 `DISABLED`。

> 注意：测试完成后务必确保移除测试案例。

### 总结

本章首先阐述了网络安全攻击的发生方式与原因、用于确定安全需求的可用资源、相应的 Snowflake 网络安全控制措施定义，以及通过示例代码实现控制措施的一些示例。

你还了解了 Snowflake 提供的若干防护机制，这些机制使我们能够控制自身环境，此外还附带了 SSO 故障排除指南。

讨论内容包括对底层存储安全性的解释，重点关注 `AWS S3`。你还了解了渗透测试，解释了安全上下文、Snowflake 代表我们在后台执行的行动，以及可供我们自我验证的方法。Snowflake 本质上是安全的。

最后，在你初步涉足这个非常深奥的领域后——希望你已经获得了不错的认知——让我们进入第 5 章。敬请期待！