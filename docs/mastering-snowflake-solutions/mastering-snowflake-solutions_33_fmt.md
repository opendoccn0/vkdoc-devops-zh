# 用户与应用身份验证

Snowflake 提供了一系列功能来支持用户和应用的身份验证。

在本节中，你将深入了解会遇到的两种主要用例：

- 个人用户的交互式身份验证

- 使用系统账户的应用身份验证

在详细探讨这两种方法之前，我需要先为你介绍多因素身份验证、安全断言标记语言 (SAML) 和 OAuth 的基础知识。

## 多因素身份验证

多因素身份验证通过要求用户在标准登录 Snowflake 的基础上提供第二种身份验证形式，从而增加一层额外的安全保障。这第二种身份验证形式通常是移动设备。

越来越多的 MFA 正在被迅速部署到各种存储敏感数据的应用中，例如银行应用。它旨在为任何用户及其设备提供安全访问，无论他们身处何地。

MFA 是所有 Snowflake 版本的内置功能。它由一家名为 Duo（思科旗下）的外部公司提供支持，但实际的 MFA 流程由 Snowflake 管理。作为用户，你需要下载并安装 Duo Mobile 应用才能使用此功能。

**注意**

鉴于其对账户拥有的访问权限级别，Snowflake 建议始终为 `ACCOUNTADMIN` 角色设置 MFA。

遵循 Snowflake 将管理任务降至最低的原则，你无法为所有 Snowflake 用户强制执行 MFA。相反，用户需要自行通过更改其用户首选项来注册，如图 4-5 所示。

![](img/515366_1_En_4_Fig5_HTML.jpg)

图 4-5 Snowflake 界面中的 MFA

作为注册流程的一部分，系统会要求你选择要添加的设备，如图 4-6 所示。令人惊讶的是，它还支持固定电话。不过，推荐使用手机，这当然也是最常见的选择。

![](img/515366_1_En_4_Fig6_HTML.jpg)

图 4-6 MFA 设备选项

要完成注册，系统会显示一个二维码，你需要使用手机或平板电脑在 Duo Mobile 应用中扫描此二维码（图 4-7）。此步骤将你的设备注册到你的账户。

![](img/515366_1_En_4_Fig7_HTML.jpg)

图 4-7 用于将设备链接到 MFA 注册的二维码

注册完成后，当你登录 Snowflake 时，会看到如图 4-8 所示的屏幕。此屏幕提示你选择一种使用辅助设备进行身份验证的方式。图 4-9 通过描述整个 MFA 登录流程将所有内容整合在一起。

![](img/515366_1_En_4_Fig9_HTML.png)

图 4-9 MFA 登录流程

![](img/515366_1_En_4_Fig8_HTML.jpg)

图 4-8 MFA 身份验证提示界面

虽然你无法为用户注册 MFA，但作为账户管理员，如果他们无法访问自己的移动设备，你可以通过禁用 MFA 或授予一段可以绕过 MFA 的时间来提供支持。

为用户绕过 MFA 60 分钟：

```sql
ALTER USER MY_USER_NAME
SET MINS_TO_BYPASS_MFA = 60;
```

为用户禁用 MFA（需要用户重新注册）：

```sql
ALTER USER MY_USER_NAME
SET DISABLE = TRUE;
```

要验证特定用户的 MFA 是否已禁用，请检查 `EXT_AUTHN_DUO` 属性的值：

```sql
DESCRIBE USER MY_USER_NAME;
```

## MFA 缓存

为了减少用户收到 MFA 提示的次数，你可以启用 MFA 缓存。其原理是在客户端机器上存储一个令牌版本，该令牌最长有效期为四小时。此参数值仅在全局账户级别可用，因此会全局性地对所有已注册 MFA 的用户启用。

**注意**

在启用 MFA 缓存之前，请咨询你自己的 IT 安全和合规团队，以检查相关策略和标准。

## 安全断言标记语言

在关于 SAML 的这一部分中，我将为你提供足够的基础知识，以便你理解它并将其与本章后面讨论的身份验证方法联系起来。即使我不会深入探讨 SAML 的所有内容，也请准备好面对大量的缩写词；不幸的是，它们无可避免！

SAML 提供了一个开放标准，身份提供者可以使用它来提供单点登录体验。在实践中，这意味着用户只需提供一组凭证即可访问多个应用。需要记住的用户名和密码更少，这总归是件好事，对吧？常见的 IdP 示例包括 Okta 和 Microsoft Active Directory 联合身份验证服务 (ADFS)。实际上，这两个特定的 IdP 为使用 SSO 的联合身份验证提供了原生支持。其他供应商可能需要根据具体情况进行一定程度的定制。但这超出了本书的讨论范围。

**注意**

SAML 2.0 于 2005 年引入，是帮助维护联合身份验证环境安全的事实标准。

在后台，SAML 使用 XML（可扩展标记语言）来处理 IdP 和服务提供商（SP）之间的凭证共享，在这个场景中，服务提供商就是 Snowflake。（我确实警告过你会有很多缩写词！）

## OAuth

OAuth 是一种支持身份验证的开放标准。我之前提到它是在 2005 年引入的。自那时起，世界显然已经发生了很大变化。SAML 过去（现在仍然）主要关注企业级安全性，而 OAuth 则更适用于移动体验。OAuth 在后台使用 JSON 而非 XML；这从另一个侧面反映了它们各自被引入的时代背景！

**注意**

OAuth 2.0 是最新版本，也是 Snowflake 支持的版本。无论何时我提到 OAuth，我指的都是 2.0 版本。

OAuth 弥补了 SAML 在这方面的一些不足。你可能比你想象的更熟悉 OAuth 的使用。例如，你可以告诉 Facebook，允许 Twitter 在你的时间线上发布内容，而无需向 Twitter 提供你的 Facebook 密码。这限制了需要存储你密码的公司数量，从而降低了你作为用户的风险。*这就是* OAuth。

**注意**

在不同的场景中，这个过程有多种不同的工作方式，很容易陷入过多的细节。由于我们专注于 Snowflake，我不会让你了解所有信息，只介绍最相关的部分。

OAuth 事务中有四个主要参与者：

- **资源拥有者**：请求访问数据的人

- **资源服务器**：存储被请求数据的 API

- **客户端应用**：请求访问数据的应用

- **授权服务器**：运行 OAuth 引擎，验证客户端，并生成令牌

如果你不提供密码，应用如何验证你的身份？这是通过令牌实现的，令牌在授权阶段由服务器生成，该服务器会验证用户身份并返回一个允许访问数据的令牌。

当你尝试使用其他客户端应用（例如 Tableau）建立连接，并希望获得类似 SSO 的体验时，需要使用 OAuth。Snowflake 有几个合作伙伴应用，Snowflake 为这些应用提供 OAuth 支持。在这些情况下，Snowflake 同时充当资源服务器和授权服务器。

### 密钥对身份验证

除了提供密码进行身份验证之外，另一种选择是使用密钥对身份验证。这可以降低他人发现你的密码并访问你账户的风险。

其工作原理基于私钥和公钥。会生成一对这样的密钥。任何人都可以知道公钥，因为它本身是没有用的。然而，私钥应妥善保管，因为该密钥用于生成签名。这些签名只能由拥有私钥的人生成，而公钥则可以验证签名是否真实。

一旦生成了密钥对，公钥由 Snowflake 管理，而私钥则应在秘密管理平台中管理，例如 AWS Secret Manager 或 Azure Key Vault。

有了这个基础，让我们来看看 Snowflake 的五种身份验证选项以及何时使用它们：

1.  用户通过 Web UI 提供用户名和密码。

2.  用户名和密码加上多因素认证。

3.  使用 SAML 进行单点登录。

4.  允许访问 Snowflake 数据的 OAuth 流程。

5.  密钥对身份验证。

选项 1 和 2：如果你需要提供用户名和密码（选项 1），Snowflake 建议不要使用这种方法，因为它是最不安全的机制。在这种情况下，你应该引入多因素认证并遵循选项 2，将其作为首选的验证方法。

选项 3：用于联合身份验证环境中的人工访问，适用于你的组织使用身份提供商集中管理访问控制并为员工提供单点登录体验的情况。在此场景下，当用户尝试登录 Snowflake 时，Snowflake 会向身份提供商请求授权以验证该用户。身份提供商检查该用户的权限，并向 Snowflake 发送响应，允许或拒绝访问。

选项 4：当用户希望通过诸如 Tableau 之类的客户端访问数据时，会使用 OAuth。

选项 5：专为程序化或服务账户访问而设计。此处应采用密钥对授权方法并结合秘密管理器。客户端使用其私钥，而 Snowflake 则使用公钥进行解密和验证。

## 存储集成

在第 2 章中，你启用了对 S3 存储桶的公共访问权限，以便了解数据如何从外部阶段摄取。在现实世界中，你需要锁定对外部阶段的访问，同时在此过程中不向用户暴露安全凭证。

实现此目的的方法是创建一个称为“存储集成”的对象。该对象会生成一个链接到 IAM 实体的实体，该 IAM 实体用于访问你的外部云存储位置。

这样做有几个主要好处。首先，你无需与需要访问你外部阶段以加载或卸载数据的用户共享你的凭证。其次，你可以创建单个存储集成对象，该对象可以指向多个外部阶段。最后，你可以在你的云提供商账户内仅授予对此单个对象的访问权限，从而简化管理。

有关如何创建存储集成对象的更多详细信息，你可以访问官方 Snowflake 文档页面：[`https://docs.snowflake.com/en/sql-reference/sql/create-storage-integration.html`](https://docs.snowflake.com/en/sql-reference/sql/create-storage-integration.html)。

## 网络策略

将数据工作负载迁移到云端带来了新的考量，即如何从网络角度决定如何安全地访问数据。过去，传统数据平台通过深埋在多层私有网络边界内来获得保护。

在 Snowflake 中，主要有三种应用网络安全策略的方式。它们列举如下。接下来我将详细讨论每个选项。

1.  原生开箱即用的网络安全

2.  网络策略

3.  云服务提供商能力

注意

值得指出的是，选项 1 是强制性的且始终生效。你无法关闭原生功能。选项 2 和 3 可以根据你自己的安全要求独立使用或结合使用。

### 选项 1：原生网络安全

对于绝大多数客户而言，Snowflake 提供的开箱即用网络安全应能满足需求。因此，这是你应会看到的最常见配置。

Snowflake 对所有客户通信使用传输层安全（TLS 1.2）加密。它还使用一种称为 `OCSP`（在线证书状态协议）的协议，该协议用于检查建立 TLS 隧道所用证书的有效性和完整性。

### 选项 2：网络策略

默认情况下，Snowflake 允许来自任何 IP 地址的用户或应用程序访问该服务。为了提供额外的安全层并允许或拒绝特定 IP 地址访问 Snowflake，你可以使用网络策略。

这些网络策略可以在账户级别应用（全局应用），也可以在用户级别应用。与 Snowflake 的许多特性一样，你可以使用 SQL 应用这些策略，如下语法所示：

```
CREATE [ OR REPLACE ] NETWORK POLICY 
ALLOWED_IP_LIST = ( '<IP 地址>' [ , '<IP 地址>' , ... ] )
[ BLOCKED_IP_LIST = ( '<IP 地址>' [ , '<IP 地址>' , ... ] ) ]
[ COMMENT = '<注释>' ]
```

创建策略后，你需要结合使用 `NETWORK_POLICY` 参数和 `ALTER ACCOUNT` 命令来激活它。

```
ALTER ACCOUNT SET NETWORK_POLICY = <策略名称>
```

### 选项 3：云服务提供商能力

这种方法通过利用云服务提供商的私有网络功能来增加额外的安全层。在这里，你可以使用 `AWS PrivateLink` 或 `Azure PrivateLink`，它们为所有客户端发起的连接建立私有的点对点连接。

此外，你可以将网络策略和云服务提供商能力选项分层叠加使用。这为使用 Snowflake 时的网络安全提供了一种全面的管理方法。

## 处理个人身份信息数据

欧盟的《通用数据保护条例》（`GDPR`）于 2016 年发布，并于 2018 年实施。那时，我正担任一家富时 100 指数保险公司的数据负责人。

这迅速成为组织内的热门话题，因为我们存储了大量与客户相关的数据。突然间，我们不得不解读这项法规的含义，以及它对我们的业务流程和技术架构的影响。

当然，我们并非孤例。它影响了众多行业。如今，我们已处于许多法规更加清晰、理解更透彻的阶段。这种理解催生了符合 `GDPR` 要求的方法和架构设计。这与其说是数据仓库的功能，不如说是你采用的设计方案的功能。因此，前期花些时间思考可以为将来省去很多麻烦。

在努力使我们的数据实践符合 `GDPR` 要求时，我们发现的一个主要问题是 `GDPR` 第 17 条中的“删除权”（通常称为“被遗忘权”）。一旦个人要求组织从其数据库中删除其个人身份信息，该组织就有一段较短的时间（30 到 90 天）从数据库、副本和备份中移除这些个人数据。

这引发了一些问题：

1.  如何确保所有个人身份信息数据都已从数据库中移除？

2.  如何在不破坏数据模型完整性的情况下彻底删除这些个人身份信息数据？

3.  如何使这一过程对用户管理来说尽可能高效？

### 单独存储 PII 数据

第一条建议是将 `PII` 数据与 `非 PII` 数据在物理上进行分离。例如，这些数据可能分别存放在同一个表的不同分区中，或分属两个不同模式下的表组。这样，您就能精准定位数据仓库中所有持有的 `PII` 数据，并为其部署适当的管控措施。

试想一下，如果您需要从现有表的某些 `PII` 数据列中*内部*删除值，可能会遇到哪些问题？应避免直接删除整行数据，因为这可能会移除对报表或分析需求有价值的 `非 PII` 数据。通过干净地分离 `PII` 数据，您可以降低未来破坏数据模型或误删数据的风险。

您需要考虑用户将如何访问这些数据，特别是当部分用户需要同时访问 `PII` 与 `非 PII` 数据时。因此，您必须有一种方法能将敏感与非敏感数据重新关联起来。向用户呈现这些数据的一种方式是使用安全视图，该视图在决定返回哪些数据之前，会先检查用户所属的角色。

此方案能与 `RBAC`（基于角色的访问控制）层级结构完美配合，因为您可以创建角色权限并授予（或拒绝）其访问 `PII` 模式及表中数据的权限。

### 批量删除数据

作为上述“单独 PII 模式”方案的一部分，我建议额外增加几个列：一个用于标记记录是否待删除，另一个用于记录贵组织收到该请求的日期。

这样一来，您便可以在 `GDPR` 法规规定的时间范围内，批量整理待删除记录并定期执行删除流程。相比每次收到个人数据迁移请求时都要手动操作，定期运行的运维流程显然更易于管理和维护。

**注意**

您还应考虑 Snowflake 中 `PII` 数据的时间旅行设置。根据您的配置，Snowflake 可能留存超过 30 天的记录版本，这可能导致已删除的数据被意外恢复。

### 审计

我希望能够洞察所有流程的运行情况。这不仅能增强对操作的掌控与透明度，还能在出现问题时支持故障排查。我建议引入一个元数据表来监控此流程。强烈建议使用一个集中式表格，至少包含以下字段：

- 个人的唯一标识符（显然不能是能识别客户身份的信息！）

- 收到删除请求的日期

- 在数据库中标记为待删除的日期

- 实际删除的日期

该元数据表存储的信息可让您定期审计 `PII` 数据，确保没有数据被意外恢复，或避免删错数据。若发生后者情况，时间旅行功能应能提供帮助而非阻碍！

### 控制对 PII 数据的访问

在此阶段，您已通过将数据存放在不同模式中，实现了 `PII` 数据与 `非 PII` 数据的分离。现在，您需要考虑如何管理用户对此类数据的访问权限。

为此，您需要至少创建两个访问角色：一个能够访问敏感数据，另一个则不能。

随后，您可以使用视图将两个模式的数据合并，并同时授予这两个角色查询该视图的权限。

在视图定义中，您可以利用数据混淆技术和 `CURRENT_ROLE` 函数，来决定如何向执行查询的用户返回数据。

此外，您还可以使用安全视图来防止用户查看 DDL（数据定义语言），从而避免他们推断出访问敏感数据的方法。只需在视图定义中使用 `CREATE OR REPLACE SECURE VIEW` 即可实现。以下代码展示了如何将所有要素整合在一起：

```
CREATE OR REPLACE SECURE VIEW ...
```

```sql
-- 确保使用系统管理员角色
USE ROLE SYSADMIN;
-- 创建数据库
CREATE OR REPLACE DATABASE PII_DEMO;
-- 创建模式
CREATE OR REPLACE SCHEMA SALES;
CREATE OR REPLACE SCHEMA CUSTOMER_PII;
CREATE OR REPLACE SCHEMA PRESENTATION;
-- 创建销售表以存储非 PII 数据
CREATE OR REPLACE TABLE SALES.ORDERS
(ORDER_ID INT,
CUSTOMER_ID INT,
ORDER_DATE TIMESTAMP_TZ);
-- 创建客户表以存储 PII（客户邮箱）
CREATE OR REPLACE TABLE CUSTOMER_PII.CUSTOMER
(CUSTOMER_ID INT,
CUSTOMER_EMAIL VARCHAR(50));
-- 向两个表中插入一些示例记录
INSERT INTO SALES.ORDERS
SELECT 1, 1, '2021-06-07 12:21:10.00'
UNION
SELECT 2, 1, '2021-06-10 14:21:10.00';
INSERT INTO CUSTOMER_PII.CUSTOMER
SELECT 1, 'customer1@gmail.com';
-- 创建普通的非安全视图
CREATE OR REPLACE VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE
AS
SELECT C.CUSTOMER_ID,
C.CUSTOMER_EMAIL,
MAX(O.ORDER_DATE) AS MOST_RECENT_ORDER_DATE
FROM CUSTOMER_PII.CUSTOMER C
INNER JOIN SALES.ORDERS O on C.CUSTOMER_ID = O.CUSTOMER_ID
GROUP BY C.CUSTOMER_ID, C.CUSTOMER_EMAIL;
-- 引入混淆机制
CREATE OR REPLACE VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII
AS
SELECT C.CUSTOMER_ID,
CASE WHEN CURRENT_ROLE() = 'SENSITIVE_ALLOWED_ROLE' -- 注意此处使用了当前角色
THEN 'XXX-XX-XXXX' -- 这是 SENSITIVE_ALLOWED_ROLE 角色以外的用户将会看到的结果
ELSE CUSTOMER_EMAIL
END AS CUSTOMER_EMAIL,
MAX(O.ORDER_DATE) AS MOST_RECENT_ORDER_DATE
FROM CUSTOMER_PII.CUSTOMER C
INNER JOIN SALES.ORDERS O on C.CUSTOMER_ID = O.CUSTOMER_ID
GROUP BY C.CUSTOMER_ID, C.CUSTOMER_EMAIL;
-- 最后，为防止用户推断底层数据结构
-- 将视图创建为安全视图
CREATE OR REPLACE SECURE VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII_SECURE
AS
SELECT C.CUSTOMER_ID,
CASE WHEN CURRENT_ROLE() = 'SENSITIVE_ALLOWED_ROLE' -- 注意此处使用了当前角色
THEN 'XXX-XX-XXXX' -- 这是 SENSITIVE_ALLOWED_ROLE 角色以外的用户将会看到的结果
ELSE CUSTOMER_EMAIL
END AS CUSTOMER_EMAIL,
MAX(O.ORDER_DATE) AS MOST_RECENT_ORDER_DATE
FROM CUSTOMER_PII.CUSTOMER C
INNER JOIN SALES.ORDERS O on C.CUSTOMER_ID = O.CUSTOMER_ID
GROUP BY C.CUSTOMER_ID, C.CUSTOMER_EMAIL;
-- 向 SECURITYADMIN 授予对计算仓库和数据库的权限
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO SECURITYADMIN;
GRANT USAGE ON DATABASE PII_DEMO TO SECURITYADMIN;
-- 切换使用 SECURITYADMIN 角色来执行授权和创建角色
USE ROLE SECURITYADMIN;
-- 创建新角色
CREATE OR REPLACE ROLE SENSITIVE_ALLOWED_ROLE; -- 允许访问 PII 数据
CREATE OR REPLACE ROLE SENSITIVE_DENIED_ROLE; -- 禁止访问 PII 数据
-- 向两个角色授予对象权限
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO SENSITIVE_ALLOWED_ROLE;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO SENSITIVE_DENIED_ROLE;
GRANT USAGE ON DATABASE PII_DEMO TO SENSITIVE_ALLOWED_ROLE;
GRANT USAGE ON DATABASE PII_DEMO TO SENSITIVE_DENIED_ROLE;
GRANT USAGE ON SCHEMA CUSTOMER_PII TO SENSITIVE_ALLOWED_ROLE;
GRANT USAGE ON SCHEMA SALES TO SENSITIVE_ALLOWED_ROLE;
GRANT USAGE ON SCHEMA PRESENTATION TO SENSITIVE_ALLOWED_ROLE;
GRANT USAGE ON SCHEMA CUSTOMER_PII TO SENSITIVE_DENIED_ROLE;
GRANT USAGE ON SCHEMA SALES TO SENSITIVE_DENIED_ROLE;
GRANT USAGE ON SCHEMA PRESENTATION TO SENSITIVE_DENIED_ROLE;
GRANT SELECT ON VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE TO SENSITIVE_ALLOWED_ROLE;
GRANT SELECT ON VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE TO SENSITIVE_DENIED_ROLE;
GRANT SELECT ON VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII TO SENSITIVE_ALLOWED_ROLE;
GRANT SELECT ON VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII TO SENSITIVE_DENIED_ROLE;
GRANT SELECT ON VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII_SECURE TO SENSITIVE_ALLOWED_ROLE;
GRANT SELECT ON VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII_SECURE TO SENSITIVE_DENIED_ROLE;
-- 将这两个角色添加到您自己的用户，以便于在此演示中进行测试
GRANT ROLE SENSITIVE_ALLOWED_ROLE TO USER AMORTS121;
GRANT ROLE SENSITIVE_DENIED_ROLE TO USER AMORTS121;
-- 切换上下文至 SYSADMIN
USE ROLE SYSADMIN;
-- 从普通视图查看结果
SELECT * FROM PRESENTATION.CUSTOMER_LAST_ORDER_DATE;
-- 更改角色上下文
USE ROLE SENSITIVE_ALLOWED_ROLE;
SELECT CURRENT_ROLE();
-- 观察所有值（包括客户邮箱）均被返回的事实
SELECT * FROM PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII;
-- 将角色上下文切换为无法查看 PII 的用户
USE ROLE SENSITIVE_DENIED_ROLE;
SELECT CURRENT_ROLE();
-- 再次查询视图，注意客户邮箱的值现在已被屏蔽
SELECT * FROM PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII;
-- 查看视图的 DDL
SELECT GET_DDL('VIEW', 'CUSTOMER_LAST_ORDER_DATE_PII_SECURE', TRUE);
-- 更改角色上下文
USE ROLE SENSITIVE_ALLOWED_ROLE;
-- 观察所有值（包括客户邮箱）均被返回的事实
SELECT * FROM PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII_SECURE;
-- 此外，尝试查看安全视图的 DDL
SELECT GET_DDL('VIEW', 'CUSTOMER_LAST_ORDER_DATE_PII_SECURE', TRUE);
-- 将角色上下文切换为无法查看 PII 的用户
USE ROLE SENSITIVE_DENIED_ROLE;
-- 再次查询视图，注意客户邮箱的值
SELECT * FROM PRESENTATION.CUSTOMER_LAST_ORDER_DATE_PII_SECURE;
-- 此外，尝试查看安全视图的 DDL
SELECT GET_DDL('VIEW', 'CUSTOMER_LAST_ORDER_DATE_PII_SECURE', TRUE);
```

还可以使用`动态数据脱敏`进一步改进此方法。该功能适用于企业版及以上版本，允许您将动态脱敏策略作为数据库中的对象进行创建。这项实用的功能有助于控制谁可以创建（和修改）脱敏策略，同时将规则集中在一个位置。脱敏策略会动态应用于任何引用了关联策略列的查询，因此功能非常强大。这种方法促进了复用，并且在未来需要调整 PII 字段逻辑时更加容易。

然后，您可以将动态脱敏策略附加到单个表或视图列上。针对刚才介绍的代码示例，一个脱敏策略如下所示：

```sql
//切换角色
USE ROLE SYSADMIN;
//创建脱敏策略
CREATE OR REPLACE MASKING POLICY EMAIL_MASK AS (VAL STRING) RETURNS STRING ->
CASE
WHEN CURRENT_ROLE()  ('SENSITIVE_ALLOWED_ROLE') THEN 'XXX-XX-XXXX'
ELSE VAL
END;
//将脱敏策略附加到我们之前创建的普通视图的 CUSTOMER_EMAIL 列上
ALTER VIEW PRESENTATION.CUSTOMER_LAST_ORDER_DATE MODIFY COLUMN CUSTOMER_EMAIL SET MASKING POLICY EMAIL_MASK;
//更改角色上下文并观察结果
USE ROLE SENSITIVE_ALLOWED_ROLE;
SELECT * FROM PRESENTATION.CUSTOMER_LAST_ORDER_DATE;
USE ROLE SENSITIVE_DENIED_ROLE;
SELECT * FROM PRESENTATION.CUSTOMER_LAST_ORDER_DATE;
//注意 DDL 未发生变化，因为脱敏是在执行时应用的
SELECT GET_DDL('VIEW', 'PRESENTATION.CUSTOMER_LAST_ORDER_DATE', TRUE);
```

## 行访问策略

行访问策略允许您根据执行查询的角色，在单行级别保护数据。它们是 Snowflake 中集中业务逻辑和简化细粒度访问控制管理的优秀补充。

只需执行三个简单步骤即可使用行访问策略实现行级安全：

1.  定义一个策略，并可选择定义一个映射表。

2.  将该策略应用于一个或多个表。

3.  查询数据。

## 示例场景

假设您有一个包含所有区域销售数据的销售表。您正在处理一项需求，要求限制数据访问，使得负责某个区域的销售经理只能看到自己区域的数据。在本例中，有一个`SALES MANAGER`角色需要看到所有数据，`SALES EMEA`角色只能看到 EMEA 数据，`SALES_APAC`角色只能看到 APAC 数据。这非常适合使用行访问策略的场景。

## 步骤

**步骤 1：** 创建所需的数据库对象来存储数据。

```sql
//ENSURE SYSADMIN IS USED
USE ROLE SYSADMIN;
//CREATE DATABASE
CREATE OR REPLACE DATABASE ROW_ACCESS;
USE DATABASE ROW_ACCESS;
//CREATE TABLE
CREATE OR REPLACE TABLE SALES
(ORDERNUMBER INTEGER,
QUANTITYORDERED INTEGER,
PRICEEACH INTEGER,
ORDERLINENUMBER INTEGER,
SALES INTEGER,
STATUS VARCHAR(100),
QTR_ID INTEGER,
MONTH_ID INTEGER,
YEAR_ID INTEGER,
PRODUCTLINE VARCHAR(100),
MSRP INTEGER,
PRODUCTCODE VARCHAR(100),
CUSTOMERNAME VARCHAR(100),
ADDRESSLINE1 VARCHAR(100),
ADDRESSLINE2 VARCHAR(100),
CITY VARCHAR(100),
STATE VARCHAR(100),
POSTALCODE VARCHAR(100),
COUNTRY VARCHAR(100),
TERRITORY VARCHAR(100),
CONTACTLASTNAME VARCHAR(100),
CONTACTFIRSTNAME VARCHAR(100),
DEALSIZE VARCHAR(100));
```

**步骤 2：** 创建加载示例销售数据所需的文件格式。

```sql
CREATE FILE FORMAT "ROW_ACCESS"."PUBLIC".csv TYPE = 'CSV' COMPRESSION = 'AUTO' FIELD_DELIMITER = ',' RECORD_DELIMITER = '\n' SKIP_HEADER = 1
```

**步骤 3：** 使用 Web UI，将 `sales_data_sample.csv`（随附书附送）中的数据加载到你在步骤 1 中创建的 `Sales` 表中。确保使用你在上一步创建的 `FF_CSV` 文件格式。

**步骤 4：** 创建行访问策略。在这里，你将基于当前角色和 `Territory` 列的值返回一个布尔值。请注意，在此阶段你尚未将此行访问策略附加到表上。

```sql
//CREATE ROW ACCESS POLICY
CREATE OR REPLACE ROW ACCESS POLICY SALES_TERRITORY
AS (TERRITORY STRING) RETURNS BOOLEAN ->
CASE    WHEN 'SALES_MANAGER' = CURRENT_ROLE() THEN TRUE
WHEN 'SALES_EMEA' = CURRENT_ROLE() AND TERRITORY = 'EMEA' THEN TRUE
WHEN 'SALES_APAC' = CURRENT_ROLE() AND TERRITORY = 'APAC' THEN TRUE
ELSE FALSE
END;
```

**步骤 5：** 现在你已经创建了行访问策略，可以将其附加到 `Sales` 表的 `Territory` 列上。

```sql
//APPLY THE ROW ACCESS POLICY TO THE TABLE
ALTER TABLE SALES
ADD ROW ACCESS POLICY SALES_TERRITORY
ON (TERRITORY);
```

**步骤 6：** 创建所需的角色并授予权限，以便进行一些测试。

```sql
//GRANT PERMISSIONS ON OBJECTS TO ALL ROLES
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO SALES_MANAGER;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO SALES_EMEA;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO SALES_APAC;
GRANT USAGE ON DATABASE ROW_ACCESS TO SALES_MANAGER;
GRANT USAGE ON DATABASE ROW_ACCESS TO SALES_EMEA;
GRANT USAGE ON DATABASE ROW_ACCESS TO SALES_APAC;
USE ROLE SYSADMIN;
GRANT USAGE ON SCHEMA PUBLIC TO SALES_MANAGER;
GRANT USAGE ON SCHEMA PUBLIC TO SALES_EMEA;
GRANT USAGE ON SCHEMA PUBLIC TO SALES_APAC;
GRANT SELECT ON TABLE SALES TO SALES_MANAGER;
GRANT SELECT ON TABLE SALES TO SALES_EMEA;
GRANT SELECT ON TABLE SALES TO SALES_APAC;
//ADD THESE ROLES TO YOUR OWN USER TO MAKE IT EASY TO TEST OUT //FOR THIS DEMO REPLACE MYUSERNAME WITH YOUR OWN USER NAME
USE ROLE SECURITYADMIN;
GRANT ROLE SALES_MANAGER TO USER MYUSERNAME;
GRANT ROLE SALES_EMEA TO USER MYUSERNAME;
GRANT ROLE SALES_APAC TO USER MYUSERNAME;
```

**步骤 7：** 现在你可以在 `SALES_` 角色之间切换，并观察不同的结果。只需在表上运行 `count(*)`，你就可以看到 `SALES_MANAGER` 角色返回所有记录，而 `SALES_EMEA` 和 `SALES_APAC` 角色仅返回与其各自区域相关的记录。

```sql
//TEST OUT THE DIFFERENT ROLES AND OBSERVE THE RESULTS
USE ROLE SALES_MANAGER;
SELECT TERRITORY, COUNT(*)
FROM SALES
GROUP BY TERRITORY;
USE ROLE SALES_EMEA;
SELECT TERRITORY, COUNT(*)
FROM SALES
GROUP BY TERRITORY;
USE ROLE SALES_APAC;
SELECT TERRITORY, COUNT(*)
FROM SALES
GROUP BY TERRITORY;
```

在完成这个示例后，你应该能看出这在你的环境中可以多么强大。我非常喜欢这个功能简单且易用的特点。你可以通过在角色和允许值之间添加一个简单的映射表来扩展此方法。在这种情况下，你需要重新创建行访问策略，并在映射表中查找允许的值。

## 高级 Snowflake 安全功能

### 未来授权

未来授权允许你制定规则，告诉 Snowflake 如何在某些类型的对象被创建之前管理其权限。此选项的目的是促进在谁能访问哪些内容方面的一致性，并简化此过程，这样你就不必在每次创建新对象时都对其应用权限。

应用未来授权并不妨碍你围绕对象添加更精细的访问控制。可以将其视为跨通用对象提供通用的标准化控制层。

以下示例展示了如何为 `Sales` 数据库中所有新的 Schemas 向 Marketing 角色设置未来授权：

```sql
GRANT USAGE ON FUTURE SCHEMAS IN DATABASE SALES TO ROLE MARKETING;
```

此示例为 Books 模式中的所有表向 Marketing 角色创建了未来授权：

```sql
GRANT SELECT ON FUTURE TABLES IN SCHEMA SALES.BOOKS TO ROLE MARKETING;
```

此外，用户可以为某角色在某个模式上添加对所有未来对象的授权。这意味着你可以放心，因为知道未来关联到该角色的用户将始终拥有对该模式的访问权限。这也意味着你可以在模式内创建或替换对象，而无需使用 `COPY GRANTS` 命令（我将在第 8 章中介绍），因为所有授权都已就绪。

### 托管访问模式

默认情况下，当用户在模式中创建对象时，他们将成为该对象的拥有者。这意味着他们可以将对此对象的访问权限授予其他角色，或者将所有权权限授予其他角色。

在某些情况下，你可能希望将权限管理集中到特定角色，例如模式拥有者或任何拥有 `MANAGE GRANTS` 特权的用户，同时防止其他用户决定向谁授予访问权限。托管访问模式允许你以这种方式控制行为。为此，你需要使用 `WITH MANAGED ACCESS` 关键字来执行 `CREATE SCHEMA` 语句。

这里的关键要点是，通过应用托管访问模式，对象的所有权从对象拥有者转移到了模式拥有者（或任何拥有 `MANAGE GRANTS` 特权的用户）。