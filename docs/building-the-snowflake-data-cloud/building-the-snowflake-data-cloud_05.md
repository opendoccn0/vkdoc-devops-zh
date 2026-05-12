# 5. 基于角色的访问控制（RBAC）

你现在已经知道，安全性是从底层就融入 Snowflake 的。在本章中，你将了解一切皆为对象，以及角色如何掌控一切——对象定义、对象所有权和对象交互。

我不会涵盖*基于角色的访问控制*（RBAC）的每一个方面，因为这个主题很复杂，并且与其他传统的*关系型数据库管理系统*（RDBMS）实现存在微妙的差异。在 Snowflake 中，没有捷径。我们明确地指出每一项权限。没有假设或通配符权限，例如`SELECT ANY OBJECT`。

通过多年的实际动手经验，我见过许多配置 RBAC 的糟糕方式，也发现了一些无论使用何种 RDBMS 都行之有效的良好模式（尽管过程中会有一些“陷阱”）。对于那些没有 RDBMS 经验、正在学习 Snowflake 的人，我希望在实践示例中传授最佳实践。

**注意**

示例代码旨在作为动手教程。通过交互式运行代码可以获得最大的收益。

请确保您的账户是 Business Critical 版本。此处的示例依赖于 Business Critical 版功能。否则，请通过在[`https://signup.snowflake.com`](https://signup.snowflake.com)选择 Business Critical 选项，使用不同的电子邮件地址重新注册。

在可能的情况下，我提供了上下文来解释我们为什么以这种方式行事。平淡无奇的语法演练并不能造就程序员，也无法传授信息、知识和智慧。

### 开箱即用的 RBAC

在 Snowflake 中，一切皆为对象——即使是你听说过并可能在其他地方见过的角色也是如此。我假设你在阅读本章之前已经学习了第 3 章，并且熟悉 Snowflake 的基本概念和原则。

### 破除迷思

以往的经验通常是学习 Snowflake 的好东西，尤其是在实践中，经验可以被检验并证明有效或无效。但将假设带进 Snowflake 通常是不好的。一种更稳妥的方法是对假设进行测试。Caveat emptor。买家自负。接下来让我们探讨一些误解。

#### 向角色授予权限

许多有传统 RDBMS 经验的读者可能认为我们完全理解了 RBAC，但实际上他们一直是在一种混合模式下操作，即权限可以通过两种方式授予：直接授予用户，或授予一个可能被授予给用户的角色。对于 Snowflake，只能向角色授予权限，不能直接向用户授予权限，如图 5-1 所示。

![](img/521073_1_En_5_Fig1_HTML.png)

对象权限流程图。对象、角色和一群人通过标有“权限”和“授予”的双向箭头连接。对象与一群人之间的直接链接标有叉号。

**图 5-1** 对象权限授予

请验证上述断言，因为这一区别很重要，并且是 Snowflake RBAC 模型的基础。

因此，我们可以自信地说：Snowflake 仅实现了 RBAC 模型，而不是基于权限的模型。

我们可能会问自己，为什么直接权限和 RBAC 角色模型之间的区别如此重要。考虑一下组织如何管理其员工队伍，每月都有许多新入职、调岗和离职人员。员工流动是每个组织自然生命周期的一部分。虽然新入职和离职相对容易管理，但我们最复杂的使用场景是员工在组织内部变更职位。

从网络安全的角度来看，我们希望根据用户所担任的业务或技术角色来自动化配置权限。实现这一点的一种方式是通过 Active Directory 组（AD 组）成员身份。假设我们拥有能够自动配置相应 Snowflake 用户以及一个或多个 Snowflake 角色的 AD 组。你可以看到，在组织中变更职位如何导致 AD 组成员身份的变化；因此，相应的 Snowflake 角色分配应自动更改。

如果 Snowflake 允许直接向用户授予权限，那么这些权限将在 Snowflake 账户中发生，而不会参考 AD 组。任何在组织中变更职位的人都会保留其新职位可能不被允许的权限，从而造成安全漏洞并需要手动清理——这不是我们应该做的事情。

#### 超级用户权限

在传统的 RDBMS 中，通常高级别的角色能够访问其角色未被明确授予权限的数据；例如，一些高级权限角色默认拥有`SELECT ANY TABLE`权限，而移除这种由供应商实现的权限是不明智的，因为这可能因干扰核心功能而使支持合同失效，或者在故障排除时限制供应商的支持选项。同样，在未通知使用高级权限角色的用户的情况下移除权限也会造成混乱。

最好的办法是根本不存在需要解决的问题。在 Snowflake 中，假设用户已被授予一个高级角色并使用该角色，那么除非已明确授予了从对象中选择数据的权限，否则无法看到该数据。稍后我会更详细地解释这一点，但现在，知道这个区别就足够了。

#### 系统迁移

在将应用程序从传统 RDBMS 移植时，不要认为 RBAC 模型是等效的。它们并不等效，因为 Snowflake 实施了比其他许多供应商更严格的 RBAC 模型。请花时间了解 RBAC 的差异，并确保你的 Snowflake RBAC 模型反映了你期望的行为。理解这些差异将使你的系统迁移比你预期的顺利得多，并且你也能更好地根据需要进行调整和适应。

### 租户模型

默认情况下，Snowflake 会预配两个或更多（但肯定少于一只手能数过来的数量）拥有`ACCOUNTADMIN`角色的用户，其职责是使新账户符合第 4 章讨论的组织约定控制措施。

认识到在指定、设计和开发控制措施及有效管理方面有大量工作要做，我们的组织可能希望实现另一个概念：是为运营部门中的每个联合业务线（LoB）实施单独的账户（单租户），还是将运营部门中的多个联合业务线整合到单个账户中（多租户）。这个决定并非“一刀切”，两种模型可以共存。这取决于首选的运营模式，或者如果一开始没有租户模型可用，则取决于继承的遗留系统。为了全面讨论租户选项模式，我们必须首先检查 Snowflake 的默认角色，从中你可以理解基本概念以及未来可能出现的问题。



#### Snowflake 默认角色

Snowflake 提供了几个开箱即用的角色。请参见 Snowflake 文档 `https://docs.snowflake.com/en/user-guide/security-access-control-overview.xhtml#system-defined-roles`。对于许多使用场景，Snowflake 默认角色足以管理任何账户（特别是单租户场景，但对于多租户环境，使用场景则有所不同）。

图 5-2 展示了 Snowflake 的角色层级结构。

![](img/521073_1_En_5_Fig2_HTML.jpg)

Snowflake 角色的层级结构图。从底部到顶部，`public` 角色可衍生出自定义角色和 `user admin`（用户管理员）。自定义角色可衍生出 `SYS admin`（系统管理员），而 `user admin` 可衍生出 `security admin`（安全管理员），这些角色最终都指向 `account admin`（账户管理员）。

图 5-2  
Snowflake 提供的角色

以下是对图 5-2 中所示角色的说明。

- `ORGADMIN`（未显示）：允许进行集中账户管理
- `ACCOUNTADMIN`：账户参数声明、安全护栏等
- `SYSADMIN`：数据库、仓库及其他对象的管理
- `SECURITYADMIN`：角色和权限管理
- `USERADMIN`：用户管理
- `PUBLIC`：一种伪角色，可以拥有对象，并授予所有用户

自定义角色是我们为管理应用程序而创建的角色。我们将在本章后续部分通过一个实际示例来演示。

#### 单租户

单租户模型是指一个 Snowflake 账户中只有一个业务线（LoB）在实现其应用程序。请不要将其与包含生产和非生产环境的单一账户混淆，后者有明显不同，将在本章后面单独讨论。

单租户模型是指由一个开发团队控制账户内的所有操作，因此使用 Snowflake 提供的默认角色就足够且适合进行控制。但预计仍会实施自定义角色，以确保对象和数据能够分离并独立维护。

#### 多租户

更复杂的场景是多个开发团队在同一个账户中运作。再次重申，我将此模型称为多租户，但不应将其与包含明显不同的生产和非生产环境的单一账户混淆。

在多租户环境中，每个团队需要能够独立管理自己的环境。但是，`SECURITYADMIN` 可以将任何权限和角色授予任何其他角色或用户，无论其属于哪个租户。在多租户模型中，无法将权限授予权限下放到组件子集。`SECURITYADMIN` 角色无法被分解。唯一的出路是所有租户就如何使用 `SECURITYADMIN` 角色以及由谁来使用达成一致，这需要团队之间进行更多的协调。

此外，当使用 `ACCOUNTADMIN` 角色时，所有账户级别的设置都适用于所有租户。例如，可能需要设置一个网络策略，而每个租户根据其工具需要开放不同的 IP 范围。在某些情况下，对账户级别的设置可能存在相反的意见。例如，一个租户可能需要将数据卸载到 S3，而另一个租户可能需要阻止将数据卸载到 S3。另一个例子是变更包（Snowflake 功能变更或错误修复）应用于整个账户，而非租户级别。我们最近就遇到了一个变更包中的错误影响了结果集，被我们的运营支持团队发现，因为对于账户来说，变更包是一种“全有或全无”的提案。

注意：`SECURITYADMIN` 可以将任何角色授予任何用户。

假设所有相互冲突的需求都能得到解决，多租户账户可以成功运行。基于角色的访问控制（RBAC）方法是尽可能创建辅助管理角色，模仿 Snowflake 的角色，但仅限于权限的子集，为每个租户创建一组自定义角色。

#### 账户管理

Snowflake 模型并不强制推行某一种特定的世界观。可以有单租户、多租户、独立的生产账户，或生产与非生产账户共存的账户。没有一种方案能够放之四海而皆准，每个组织都可以自由做出自己的决定。

根据传统关系型数据库管理系统（RDBMS）的实施经验，传统的开发、测试、用户验收测试、生产和灾难恢复（DR）账户方法是人们熟悉且易于解释的。几十年来，我们一直以这种方式进行 RDBMS 实施，在高度监管的环境中，自然倾向于将生产环境与非生产环境分开。但 Snowflake 允许我们以不同的方式思考，将我们隔离的环境合并到一个账户中，从而在更高级别的容器中提供相同的能力。这种方法减少了我们需要管理的账户数量。

我们还可能遇到无法创建模拟数据或真实数据不易脱敏的情况，导致用户验收测试（UAT）环境连接到生产环境。我们的账户策略必须考虑所有已知选项，而 RBAC 则能适应随着时间的推移而出现的新选项。

考虑到我们之前关于将面临的挑战和监管要求的评论，最终决定权在您手中。但是，如果不确定，我们建议将生产环境与非生产环境分离，因为您的角色命名约定会更简单，特别是当完全分离为开发、测试、用户验收测试和生产环境时。

### 访问模型

在充分考虑了租户模型的潜在问题以及生产环境与非生产环境分离的问题之后，我们接着讨论如何在提供灵活、集成方法的同时，实现数据隔离。以下建议并不规定必须采用哪种方法。

通常，我们在任何时候都有至少三个角色与我们的数据进行交互，外加一个对象所有者角色，以及可能的数据脱敏角色和行级安全角色。本节将阐述数据在典型应用程序中如何移动，以及不同角色如何促进与系统对象的交互，同时保持权限分离：通过示例操作，这些概念会变得更加清晰。

#### 自主访问控制

根据维基百科的定义，*自主访问控制* 是“一种基于主体和/或其所属群体的身份来限制对客体访问的手段”（`https://en.wikipedia.org/wiki/Discretionary_access_control`）。换句话说，我们可以决定谁有权访问什么，这是稍后我将展开讨论的主题。每个 Snowflake 对象都由一个角色拥有，并且可以将针对某个客体的权限授予一个或多个角色，参见 `https://docs.snowflake.com/en/user-guide/security-access-control-overview.xhtml`。



### 概述

图 5-3 展示了一个简单的架构，该架构隐藏了相应章节中解释的一定程度的技术复杂性。您的实际实现肯定会复杂得多。在范围内有三个对象，我们在左侧加载数据，在中间处理数据，并在右侧为报告展示数据。目前，我们将忽略数据脱敏和行级安全角色，留待后续章节再讨论。

![](img/521073_1_En_5_Fig3_HTML.jpg)

抽象对象的流程图。数据流向`staging`表，再流向`application`表，然后流向`presentation`视图，最后生成报告。
**图 5-3**
抽象对象布局

图 5-3 仅指定了对象，而未指定数据库、模式或角色，这些内容叠加在图 5-4 中，展示了容器层次结构：账户 ➤ 数据库 ➤ 模式 ➤ 对象（表或视图）以及与模式交互的三个关联角色，外加对象所有者角色。为清晰起见，我们使用对象所有者角色定义对象，并使用这三个数据角色操作对象中的数据。

![](img/521073_1_En_5_Fig4_HTML.jpg)

对象布局由数据、账户和报告组成，通过向右箭头连接。账户包含数据库，如`staging`表、`application`表等。在顶部，账户分为三部分：入站数据、数据使用和出站数据角色，它们构成了`DML`。账户在底部包含对象所有者角色。
**图 5-4**
示例对象和角色布局

图 5-4 区分了对象创建和对象使用。您绝不能将对象创建和对象使用角色混为一谈；否则，我们将失去对系统配置管理的控制。换句话说，除授权变更外，对象必须保持不可变（`DDL`），而内容则通过正常系统交互（`DML`）是可变的。

这引出了一个非常重要的观点。由于`Snowflake`是一个通常为批量数据加载、操作和后续读取而实现的数据仓库产品，我们是应该允许在`Snowflake`中进行临时的数据更正，还是应该仅允许在源系统中进行数据修改？答案很明确。如果我们允许在数据仓库中进行数据修改，那么我们最终将对所有此类数据修改负责，并且我们的数据仓库将与源系统不一致。虽然我们可以通过编程方式识别和记录数据质量问题，但我们绝不能排除数据，并且必须始终忠实地呈现所有接收到的数据，无论其质量如何。我们将在本书后面回到这个主题。

现在，让我们转向设置一个示例环境并实际编写一些代码。以下示例代码是增量开发的：构建“某个东西”，然后测试，清洗，冲洗，重复。不要指望“大爆炸”式的实现能一次性成功。相反，应该小口啃噬，逐步构建应用程序能力。不要忘记集成您的测试用例；这非常重要。尽管在此示例中省略了，但这对于持续集成至关重要。

#### 基于角色的访问控制（`RBAC`）分步指南

在本节中，您将动手编写一个脚本来实现示例对象和角色布局。完整脚本作为随附的下载内容提供，旨在复制并粘贴到`Snowflake`的用户界面中。它假设连接的用户已被授予`ACCOUNTADMIN`角色。请注意，所提供的脚本是完整展开的。为简洁起见，以下某些代码部分需要展开以匹配所提供的脚本。

该代码已使用托管在`AWS`上的`Snowflake 30`天业务关键型试用账户进行了测试。请注意，模式依赖关系对于成功部署至关重要。

该代码按“原样”提供。可以进行实验并做出更改。但在执行命令之前未能正确设置上下文将导致失败。上下文决定一切。

#### 前言

我们的脚本以一些声明开始，以便后续自动化。记住本书的范围有限，亲爱的读者，这留待您自己扩展我们所呈现的内容。此外，请注意，之后只需最少的干预，即可修改脚本以用于您自己的测试工具。只需更改`SET`声明。

```
SET test_database = 'TEST';
SET test_staging_schema = 'TEST.staging_owner';
SET test_owner_schema = 'TEST.test_owner';
SET test_reader_schema = 'TEST.reader_owner';
SET test_warehouse = 'test_wh';
SET test_load_role = 'test_load_role';
SET test_owner_role = 'test_owner_role';
SET test_reader_role = 'test_reader_role';
SET test_object_role = 'test_object_role';
```

`SET`命令允许我们声明一个标签，该标签在脚本运行时解析其实际值。您很快就会看到这些标签是如何被解释的，从而提供了一个单一的声明点，以便后续自动化。

#### 数据库、仓库和模式

让我们创建几个`Snowflake`对象。这些是对象的容器，其分类法如图 5-4 所示，还有一个用于查询执行的仓库。我们首先使用`SYSADMIN`角色，应将其设置为此角色拥有所有对象。稍微离题一下。在一些传统的`RDBMS`中，连接的用户拥有声明的对象。在`Snowflake`中，所有对象都由活动角色拥有。

```
USE ROLE sysadmin;
CREATE OR REPLACE DATABASE IDENTIFIER ( $test_database ) DATA_RETENTION_TIME_IN_DAYS = 90;
CREATE OR REPLACE WAREHOUSE IDENTIFIER ( $test_warehouse ) WITH
WAREHOUSE_SIZE = 'X-SMALL'
AUTO_SUSPEND = 60
AUTO_RESUME = TRUE
MIN_CLUSTER_COUNT = 1
MAX_CLUSTER_COUNT = 4
SCALING_POLICY = 'STANDARD'
INITIALLY_SUSPENDED = TRUE;
CREATE OR REPLACE SCHEMA IDENTIFIER ( $test_staging_schema );
CREATE OR REPLACE SCHEMA IDENTIFIER ( $test_owner_schema );
CREATE OR REPLACE SCHEMA IDENTIFIER ( $test_reader_schema );
```

此命令集将角色更改为`SYSADMIN`，创建一个具有`90`天时间旅行功能的数据库，创建一个额外的超小型仓库，并在数据库中创建三个模式。刷新浏览器以查看新的数据库和模式。请注意，使用`IDENTIFIER`关键字会展开标签。使用`SYADMIN`角色可确保所有创建的对象仍由`SYSADMIN`拥有，并且是防止意外操作的保护措施。

刷新后，您的工作表应如图 5-5 所示。

![](img/521073_1_En_5_Fig5_HTML.jpg)

刷新后的工作表截图。一个新的工作表标签页有一个搜索栏，标题为“查找数据库对象”，其右侧有一个刷新按钮。其下方是`snowflake_sample_data`和`test`两个选项。`test`列出了`information_schema`、`public`、`reader_owner`、`staging_owner`和`test_owner`。
**图 5-5**
刷新后的数据库和模式

您可能需要考虑`ELT`工具如何使用由`SYSADMIN`拥有的对象动态调整仓库大小，并相应地重构对象所有权。静态仓库声明确保所有仓库保持固定，直到明确（按设计）更改。因此，账户配置始终是已知的。如果重新定义仓库，则在失败进程未将仓库重置为预期基线条件的情况下，系统完整性可能会受到损害，从而导致性能不佳或成本过高。



#### 角色

让我们切换到 `SECURITYADMIN` 角色，创建自定义角色，以便在后续解析 `IDENTIFIER` 标签时使用。

```
USE ROLE securityadmin;
CREATE ROLE IF NOT EXISTS IDENTIFIER ( $test_load_role   )       COMMENT = 'TEST.test_load 角色';
CREATE ROLE IF NOT EXISTS IDENTIFIER ( $test_owner_role  )       COMMENT = 'TEST.test_owner 角色';
CREATE ROLE IF NOT EXISTS IDENTIFIER ( $test_reader_role )       COMMENT = 'TEST.test_reader 角色';
CREATE ROLE IF NOT EXISTS IDENTIFIER ( $test_object_role )       COMMENT = 'TEST.test_object 角色';
```

遵循 Snowflake 的最佳实践，我们将新创建的角色授予 `SECURITYADMIN`。你也可以选择使用自定义的本地管理员角色作为中介。这部分就留给你作为练习了！

```
GRANT ROLE IDENTIFIER ( $test_load_role   ) TO ROLE securityadmin;
GRANT ROLE IDENTIFIER ( $test_owner_role  ) TO ROLE securityadmin;
GRANT ROLE IDENTIFIER ( $test_reader_role ) TO ROLE securityadmin;
GRANT ROLE IDENTIFIER ( $test_object_role ) TO ROLE securityadmin;
```

#### 角色授权

使用 `SECURITYADMIN` 角色，让我们为每个角色授予使用数据库和仓库的权限。请注意，以下部分必须针对解析 `IDENTIFIER` 标签的四个角色分别重复执行。

```
GRANT USAGE   ON DATABASE  IDENTIFIER ( $test_database       ) TO ROLE IDENTIFIER ( $test_load_role   );
GRANT USAGE   ON WAREHOUSE IDENTIFIER ( $test_warehouse      ) TO ROLE IDENTIFIER ( $test_load_role   );
GRANT OPERATE ON WAREHOUSE IDENTIFIER ( $test_warehouse      ) TO ROLE IDENTIFIER ( $test_load_role   );
GRANT USAGE   ON SCHEMA    IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_load_role   );
```

现在，我们将三个模式各自的特定对象权限授予对象所有者角色。针对每个解析 `IDENTIFIER` 标签的模式重复执行。

```
GRANT USAGE                      ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT MONITOR                    ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT MODIFY                     ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE TABLE               ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE VIEW                ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE SEQUENCE            ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE FUNCTION            ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE PROCEDURE           ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE STREAM              ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE MATERIALIZED VIEW   ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
GRANT CREATE FILE FORMAT         ON SCHEMA IDENTIFIER ( $test_staging_schema ) TO ROLE IDENTIFIER ( $test_object_role );
```

#### 为用户分配角色

当所有四个角色都已创建且所有权限都已授予后，我们必须让一个或多个用户能够与我们的空模式进行交互。我们通过将每个角色授予指定用户来实现这一点。请注意，语法可能因用户配置方式而异。以下假设使用 AD 组授权，且在登录页面使用电子邮件地址或用户名。（在经典控制台中，该用户名显示在右上角角色处。）

```
GRANT ROLE IDENTIFIER ( $test_load_role   ) TO USER "";
GRANT ROLE IDENTIFIER ( $test_owner_role  ) TO USER "";
GRANT ROLE IDENTIFIER ( $test_reader_role ) TO USER "";
GRANT ROLE IDENTIFIER ( $test_object_role ) TO USER "";
```

以下是针对本地创建用户的另一种语法。

```
GRANT ROLE IDENTIFIER ( $test_load_role   ) TO USER ;
GRANT ROLE IDENTIFIER ( $test_owner_role  ) TO USER ;
GRANT ROLE IDENTIFIER ( $test_reader_role ) TO USER ;
GRANT ROLE IDENTIFIER ( $test_object_role ) TO USER ;
```



#### 对象创建

现在我们已经搭建好了模板结构，重点将转向用对象填充模式（Schema），为此我们必须使用正确的角色，因为每个角色都有特定的功能和目的。在本示例中，`test_object_role` 是应使用的正确角色。

```
USE ROLE      IDENTIFIER ( $test_object_role    );
USE DATABASE  IDENTIFIER ( $test_database       );
USE SCHEMA    IDENTIFIER ( $test_staging_schema );
USE WAREHOUSE IDENTIFIER ( $test_warehouse      );
```

请注意这里有四条语句。根据经验，在与 Snowflake 交互时，我更喜欢明确写出每一条。我有时将这四条语句称为“魔法四件套”。这个组合总能正确设置我的执行上下文，并提供一个可重复的基准。每当同事向我寻求代码修复帮助时，我要的第一样东西就是他们的上下文。第二样才是 SQL 语句，“给我魔法四件套和查询”。然后我就能自信地重新运行来调试问题。没有上下文，一切都无从谈起。

此示例声明了我们的角色，该角色允许创建和维护所有三个模式中的对象，设置我们要交互的数据库和模式，并且为了完整性，还设置了仓库，以备我们后续执行查询。

让我们继续创建第一个对象：一个暂存表。

```
CREATE OR REPLACE TABLE stg_test_load
(
id                                      STRING(255),
description                             STRING(255),
value                                   STRING(255),
stg_last_updated                        STRING(255)
);
```

我们也可以不设置数据库和模式，而是使用完整的规范表示法来声明表。这种方法会在对象声明脚本中对路径进行硬编码，这在要部署大量对象时既不便捷也不灵活。为了完整性，我在下一个对象声明中展示了完整的规范表示法。

```
CREATE OR REPLACE TABLE TEST.staging_owner.stg_test_load
(
id                                      STRING(255),
description                             STRING(255),
value                                   STRING(255),
stg_last_updated                        STRING(255)
);
```

我们可能会问自己，为什么需要一个暂存表。我们当然只想加载数据并“继续工作”。问得好。很高兴你提出这个问题。

在我们的示例表中，请注意属性数据类型是 `STRING`。在加载数据时，我们可能不知道数据类型；例如，我们的数据可能以数字形式提供，或者日期有多种格式。在声明数据进入系统的任何表时，问题在于要了解所提供数据的属性数据类型。我们总是希望在尽可能不拒绝记录的情况下加载最多数量的记录。因此，将暂存表属性默认设置为最合适的数据类型是 `STRING`，之后我们可以将数据转换为更合适的数据类型。

现在表已经创建好了，我们必须授予权限。

```
GRANT SELECT, INSERT, TRUNCATE ON stg_test_load TO IDENTIFIER ( $test_load_role  );
GRANT SELECT, REFERENCES       ON stg_test_load TO IDENTIFIER ( $test_owner_role );
```

我们刚刚做了什么？第一个 `GRANT` 允许我们的加载角色清空暂存表、创建新数据并查询暂存表中的内容。请注意，其中没有修改暂存表定义、更新或删除数据的权限——这是有意为之，将修改对象的能力与使用对象的能力分离开来。第二个 `GRANT` 允许数据使用角色进行查询，并允许其他（尚未定义的）对象引用此暂存数据表。回顾我们关于安全性的讨论，我们应用最小权限原则来实现目标。

我们已经按照图 5-6 实现了数据访问隔离，并开始定义数据如何在我们的系统中流动。

![](img/521073_1_En_5_Fig6_HTML.png)

安全设置流程图。数据流向数据库。暂存表和应用程序表是数据库的组成部分，通过标有“选择与引用”的右箭头连接。一条标有“选择、插入与截断”的右箭头将数据连接到暂存表。

图 5-6

安全设置示例

#### 所有者模式构建

此时，我们可能希望通过实现 Snowflake 组件来自动化数据摄取，例如通过流（之前已创建）触发任务，任务再调用 JavaScript 存储过程将数据摄取到我们的所有者模式中，如图 5-7 所示。

![](img/521073_1_En_5_Fig7_HTML.jpg)

数据摄取自动化流程图。数据流向暂存模式中的暂存表，流，任务，存储过程，所有者模式中的应用程序表。暂存模式和所有者模式构成数据库。

图 5-7

自动化示例

添加流、任务和存储过程会暴露出意料之外的权限需求。流的用途很简单，即检测表中是否存在数据；因此，流的声明与源表位于同一个模式中。任务类似于定时作业；在我们的例子中，任务由流中存在数据触发，然后调用存储过程。我们的示例可以是一个简单的 SQL 语句，但我们正在构建 Snowflake 数据云，需要构建一个更复杂的演示以便重用。

将上下文设置为数据使用角色并创建一个序列。验证我们可以从暂存表中选择数据，并创建一个指向源表完整限定路径的流。验证我们可以从流中看到与源表中相同的数据，之后创建一个目标表。

以下内容解释了一种替代方法：搜索路径。不幸的是，并非所有 SQL 语句都支持标识符扩展。

```
USE ROLE      IDENTIFIER ( $test_object_role  );
USE DATABASE  IDENTIFIER ( $test_database     );
USE SCHEMA    IDENTIFIER ( $test_owner_schema );
USE WAREHOUSE IDENTIFIER ( $test_warehouse    );
CREATE SEQUENCE seq_test_load_id START WITH 100000;
SELECT * FROM TEST.staging_owner.stg_test_load;
CREATE OR REPLACE STREAM strm_stg_test_load ON TABLE TEST.staging_owner.stg_test_load;
SELECT * FROM strm_stg_test_load;
```

请花点时间查看流的结果集，特别是最后三个属性，并注意我们将在本书后面使用它们进行变更数据捕获。

```
CREATE OR REPLACE TABLE int_test_load
(
test_load_id                            NUMBER,
id                                      NUMBER,
description                             STRING(255),
value                                   NUMBER,
stg_last_updated                        TIMESTAMP
);
```

我们已经验证了可以从流中提取数据，现在来看看如何使用存储过程以及后续如何与任务交互。存储过程允许你调用多条 SQL 语句而非单条语句，从而提供极大的灵活性和代码重用性，这将在后续章节中讨论。然而，使用 JavaScript 存储过程也可能阻止数据血缘工具的自动发现，并且一些架构师倾向于不在数据库中包含任何逻辑。

我们的第一个存储过程以一个 `SELECT` 语句为基础执行一个简单的 `INSERT` 操作，并且是间接的，因为存储过程主体封装了逻辑；因此，它是一个黑盒，但稍加思考，它就是一个极其强大的黑盒。


```sql
CREATE OR REPLACE PROCEDURE sp_merge_test_load()
RETURNS string
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt  = "";
var err_state = "";
var result    = "";
sql_stmt += "INSERT INTO TEST.test_owner.int_test_load\n"
sql_stmt += "SELECT seq_test_load_id.NEXTVAL,         \n"
sql_stmt += "       id,                               \n"
sql_stmt += "       description,                      \n"
sql_stmt += "       value,                            \n"
sql_stmt += "       stg_last_updated                  \n"
sql_stmt += "FROM   strm_stg_test_load;"
stmt = snowflake.createStatement( { sqlText: sql_stmt } );
try
{
stmt.execute();
result = "Success";
}
catch(err)
{
err_state += "\nFail Code: "    + err.code;
err_state += "\nState: "        + err.state;
err_state += "\nMessage : "     + err.message;
err_state += "\nStack Trace:\n" + err.StackTraceTxt;
result = err_state;
}
return result;
$$;
```

请注意，存储过程的编译不会解析依赖关系，也无法证明逻辑是否正确，因此只能在调用时进行调试。对于复杂的存储过程，需添加日志记录代码，这部分留待你进一步研究。

### 暂存数据加载

我们必须将数据摄取与数据消费隔离开。入站数据角色不应能访问上游模式中的数据，默认情况下也不应消费出站对象中的数据。角色与职责的分离是一个复杂的话题，此处仅能简要说明完整需求的要点。

切换至我们的入站数据角色和暂存模式，将数据加载到暂存表中。一个典型的操作序列通常会先清空所有现有数据。

加载数据有多种方式。最简单的是通过用户界面上传 CSV 文件。另一种方式是直接使用 SQL `INSERT` 语句，如下所示。

```sql
USE ROLE      IDENTIFIER ( $test_load_role      );
USE DATABASE  IDENTIFIER ( $test_database       );
USE SCHEMA    IDENTIFIER ( $test_staging_schema );
USE WAREHOUSE IDENTIFIER ( $test_warehouse      );
TRUNCATE TABLE stg_test_load;
INSERT INTO stg_test_load
VALUES
( 1000, '测试记录 1','Stream1','2021-12-08 16:39:11.700' ),
( 1001, '测试记录 2','Stream2','2021-12-08 16:39:11.700' );
```

你丢失了值，提示为"期望 4 个值，实际只有 3 个"。

尽管我们的 `INSERT` 语句执行成功，但仍需检查记录是否已加载。不要假设任何情况，始终验证断言，并强化积极的思维过程和行为。

```sql
SELECT * FROM stg_test_load;
```

我们无法从针对暂存表声明的流中进行选择。该流仅供上游数据消费使用。我们的入站数据角色旨在将数据落地到暂存表中，但不会进一步将落地数据加载到上游模式表中。

### 测试存储过程

声明存储过程后，现在需要对其进行测试。请执行以下代码。

```sql
USE ROLE      IDENTIFIER ( $test_object_role  );  -- 对象拥有者角色
USE DATABASE  IDENTIFIER ( $test_database     );
USE SCHEMA    IDENTIFIER ( $test_owner_schema );  -- 拥有者模式
USE WAREHOUSE IDENTIFIER ( $test_warehouse    );
SELECT * FROM strm_stg_test_load;
CALL sp_merge_test_load();
```

输出应为 "Success"。注意：在某些情况下，存储过程看似执行成功，但由于内部错误处理不完善，实际可能发生了内部故障，因此需要添加日志记录。

检查流的内容。

```sql
SELECT * FROM strm_stg_test_load;
```

发生了什么？我们的数据去哪了？流保存的是已加载到其基表中实际数据的信息和元数据。当数据从流中被消费后，其内容会被清空，流不会持久化内容，这使流非常适合用于变更数据捕获。

不过，我们的存储过程按预期工作。为了验证（你也应该验证），请查询数据加载到的目标表并检查结果。

```sql
SELECT * FROM int_test_load;
```


#### 创建任务

现在，我们需要从任务中调用存储过程。供您参考，文档位于 [`https://docs.snowflake.com/en/user-guide/tasks-intro.xhtml`](https://docs.snowflake.com/en/user-guide/tasks-intro.xhtml)，请注意，在撰写本文时，无服务器任务处于公开预览阶段。

让我们来处理任务的创建。我们需要为拥有该任务的模式和角色授予额外的权限。

```
USE ROLE securityadmin;
GRANT CREATE TASK ON SCHEMA IDENTIFIER ( $test_owner_schema   ) TO ROLE IDENTIFIER ( $test_object_role );
```

然后，切换回创建任务所需的上下文环境，即我们的所有者模式。

```
USE ROLE      IDENTIFIER ( $test_object_role  );
USE DATABASE  IDENTIFIER ( $test_database     );
USE SCHEMA    IDENTIFIER ( $test_owner_schema );
USE WAREHOUSE IDENTIFIER ( $test_warehouse    );
```

回到我们熟悉的验证入口条件的环节。我们有可用的数据吗？

```
SELECT * FROM strm_stg_test_load;
```

如果没有，请重复“暂存数据加载”部分，重置上下文（前面的 `USE` 语句），然后重新查询流。

有两个命令对调试任务很有用。在执行后续步骤之前，请先运行它们，因为其输出信息量很大。

```
SHOW streams;
SELECT system$stream_has_data( 'STRM_STG_TEST_LOAD' );
```

接下来，创建我们的任务以实现数据摄入自动化。

```
CREATE OR REPLACE TASK task_stg_test_load
WAREHOUSE = test_wh
SCHEDULE  = '1 minute'
WHEN system$stream_has_data ( 'STRM_STG_TEST_LOAD' )
AS
CALL sp_merge_test_load();
```

创建时，每个任务都处于暂停状态。运行 `SHOW` 命令来检查状态属性。

```
SHOW tasks;
```

启用任务需要更新其状态。我们通过修改（alter）任务来实现这一点。然而，虽然对象所有者角色有权创建任务，但并没有执行任务的权限。

有几种选择。我们可以使用 `ACCOUNTADMIN` 角色来启用所有任务，或者创建另一个有权执行任务的角色并将该角色授予对象所有者角色，或者我们也可以直接将执行任务的权限授予对象所有者角色。由于这是一个示例代码的演练，我们选择直接将权限授予对象所有者角色，同时注意使用了 `ACCOUNTADMIN` 角色。

```
USE ROLE accountadmin;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE IDENTIFIER ( $test_object_role );
```

然后，切换回创建所有者模式任务的上下文环境。

```
USE ROLE      IDENTIFIER ( $test_object_role  );
USE DATABASE  IDENTIFIER ( $test_database     );
USE SCHEMA    IDENTIFIER ( $test_owner_schema );
USE WAREHOUSE IDENTIFIER ( $test_warehouse    );
```

现在，我们可以设置任务开始执行了。

```
ALTER TASK task_stg_test_load RESUME;
```

我们必须检查任务状态以确保它已启动。

```
SHOW tasks;
```

设置任务运行后，我们可以向暂存表插入行，以便定期插入到应用表中。流会检测到新行并允许任务运行。试试看。别忘了设置正确的上下文来添加行和检查任务状态。

不要忘记查询我们的应用表。

```
SELECT * FROM int_test_load;
```

倒数第二步是启用数据消费，使消费者能够访问数据。如同每次配置更改一样，我们在定义安全视图之前，先将上下文切换到输出模式。

```
USE ROLE      IDENTIFIER ( $test_object_role   );
USE DATABASE  IDENTIFIER ( $test_database      );
USE SCHEMA    IDENTIFIER ( $test_reader_schema );
USE WAREHOUSE IDENTIFIER ( $test_warehouse     );
```

创建一个安全视图（secure view），以防止 SQL 查询被 Snowflake 中的任何其他角色查看。这确保了查询内容保持隐藏。

```
CREATE OR REPLACE SECURE VIEW v_secure_test_load COPY GRANTS
AS
SELECT * FROM TEST.test_owner.int_test_load;
```

然后检查我们的新视图是否返回了预期的数据集。

```
SELECT * FROM v_secure_test_load;
```

接着，将 `GRANT SELECT` 和 `USAGE` 权限授予最终用户将用来访问 `SECURE VIEW` 的角色。

```
USE ROLE SYSADMIN;
GRANT USAGE ON SCHEMA reader_owner TO ROLE IDENTIFIER ( $test_reader_role );
GRANT SELECT ON v_secure_test_load TO ROLE IDENTIFIER ( $test_reader_role );
```

图 5-8 展示了我们实现的端到端流程。

![](img/521073_1_En_5_Fig8_HTML.png)

数据摄入自动化的流程图。数据流向暂存模式中的暂存表，然后流向流，再流向任务，任务触发存储过程，数据进入所有者模式中的应用表，接着流向输出模式中的展示视图，最后生成报表。暂存模式、所有者模式和输出模式构成了数据库。

**图 5-8** 端到端流程

#### 最终用户/服务用户

最后一步是创建用户。请使用一个合理的密码并设置 `MUST_CHANGE_PASSWORD = TRUE`。请注意，`DEFAULT_ROLE` 和 `DEFAULT_WAREHOUSE` 的设置定义了对对象的访问权限。

```
USE ROLE useradmin;
CREATE OR REPLACE USER test
PASSWORD             = 'test'
DISPLAY_NAME         = 'Test User'
EMAIL                = 'test@test.xyz'
DEFAULT_ROLE         = 'test_reader_role'
DEFAULT_NAMESPACE    = 'TEST.reader_owner'
DEFAULT_WAREHOUSE    = 'test_wh'
COMMENT              = 'Test user'
MUST_CHANGE_PASSWORD = FALSE;
```

为用户设置 `DEFAULT_ROLE` 并不会自动授权该用户 `USE` 该角色。

```
USE ROLE securityadmin;
GRANT ROLE test_reader_role TO USER test;
```

使用另一个浏览器，用测试用户登录 Snowflake，设置上下文，然后查询 `SECURE VIEW`。

```
USE ROLE      test_reader_role;
USE DATABASE  TEST;
USE WAREHOUSE test_wh;
USE SCHEMA    reader_owner;
SELECT * FROM TEST.reader_owner.v_secure_test_load;
```

#### 故障排除

最终，您需要知道为什么某些东西出错了，如何修复它，以及应该做什么。本节提供了一些有用的提示和命令。

让我们从“神奇四件套”上下文开始。我假设您现在已经熟悉运行此查询所需的命令。

```
SELECT current_user(), current_role();
```

要识别授予当前角色的权限，请运行此命令。

```
SHOW GRANTS TO ROLE test_reader_role;
```

重新运行失败的 SQL 语句。

检查 History（历史记录）按钮。

重新运行提供的脚本以建立实现的基线，然后将您的更改回滚到失败点。

另请参阅本章后面的 `search_path`。

#### 清理

最后，您需要清理所有对象。

```
USE ROLE sysadmin;
DROP DATABASE IDENTIFIER ( $test_database );
DROP WAREHOUSE IDENTIFIER ( $test_warehouse );
USE ROLE securityadmin;
DROP ROLE IDENTIFIER ( $test_load_role   );
DROP ROLE IDENTIFIER ( $test_owner_role  );
DROP ROLE IDENTIFIER ( $test_reader_role );
DROP ROLE IDENTIFIER ( $test_object_role );
USE ROLE useradmin;
DROP USER test;
```

#### 搜索路径（Search Path）

本章使用了从我们的上下文（即“神奇四件套”）派生的隐式路径，以及引用不同模式中对象的绝对路径。在您的实际 Snowflake 实施中，您需要了解这两种路径选项。

一些传统数据库使用同义词（synonyms）来抽象指向命名对象的绝对路径。这是从一个模式到另一个受本地限制的模式的快捷方式，也可能是一个对所有用户可用的公共声明。Snowflake 不使用同义词，而是使用 `search_path`，这是一个环境变量，具有固定的模式搜索顺序来解析对象名称。这两种方法各有利弊，对于 Snowflake 而言，如果使用了 `search_path`，则必须在执行前设置上下文。

要检查 `search_path` 设置，请运行以下查询。

```
SHOW PARAMETERS LIKE 'search_path';
```

更多解释可在 [`https://docs.snowflake.com/en/sql-reference/name-resolution.xhtml`](https://docs.snowflake.com/en/sql-reference/name-resolution.xhtml) 找到。



### 概述

本章介绍了 RBAC，并澄清了一些通常源于传统关系型数据库管理系统（RDBMS）实现的误解。随后，本章概述了根据业务和技术驱动因素实现 Snowflake 租户和账户运营模型的不同方式。

接着，我们探讨了一个实用且可动手实践的脚本化实现。一方面，通过示例阐释 RBAC。另一方面，提供了一个关于如何使用 Snowflake 进行数据摄取、操作以及最终生成报告的工作模板。我们还通过流（streams）和任务（tasks）介绍了自动化，解释了如何使用每个组件，尽管相对简单。在可能的情况下，我们指出了“陷阱”并进行了修复，随后介绍了一些用于排查实现问题的工具，请注意示例使用了多个模式（schemas）并具备一定的复杂度。最后，我们清理了测试用例，正如所有优秀的示例应有的结尾。

下一章是我写作时乐在其中的一章，因为我编写了一整套监控工具，并且通过使用 JavaScript、流、任务以及其他一些技术，对 Snowflake 以及如何处理棘手的编码挑战有了深入的了解。

