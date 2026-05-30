# 6. 账户使用情况存储

在第 4 章中，你通过一些账户控制示例进行了实践，学习了如何实施 Snowflake 功能来阻止恶意行为者并保护你的账户。第 4 章也作为实现相应监控和警报功能的参考。

让我们退后一步，问问自己，通过构建监控，我们还能促进哪些其他运营功能，并看看账户使用情况存储是否能满足我们的需求。功能需求通常包括以下内容。

- **审计**：内部和外部系统审计都需要访问账户使用情况存储并运行临时查询。我们无法预知未来所有的需求，但可以基于合理推测，判断审计功能可能希望满足哪些用例。

- **消费计费**：每个财务部门都想知道消耗了多少积分、由谁消耗，并观察随时间的消费增长趋势。采购团队需要了解消费数据，以预测未来趋势并为合同续签谈判提供信息。

- **元数据编目**：企业数据模型映射、对象和属性捕获以及数据血缘都是有效的用例。

- **事件监控**：本章的主要目的是工具化，这些工具会频繁监控活动并发出警报。

请确保你的账户是`商业关键版（Business Critical Edition）`。此处的示例依赖于商业关键版的功能。否则，请通过选择`https://signup.snowflake.com`上的“商业关键版”选项，使用不同的电子邮件地址重新注册。

Snowflake 持续增强账户使用情况视图和功能。在可能的情况下，我们希望构建面向未来的能力，并在最小返工的前提下支持新的监控需求。我建议运营支持团队每月对账户使用情况视图进行审查，以主动识别变化。最好能主动掌握变化，并让我们的网络安全同事有机会加强控制并增加价值。

使用流和任务自动化每个控制会带来自身的挑战，以及记录每次任务运行状态和日志的责任。为了简化并减少篇幅，我没有在每个过程中实现状态设置或日志记录。我将这部分留给你自行研究，但请注意，多个高频进程更新同一个状态和日志表时可能会遇到并发问题。同样，所提供的代码只是一个框架。你可能希望实现额外的属性，例如指向包含控制信息的 Confluence 页面的 URL，或每个参数的`active_flag`。只需注意需要扩展所有依赖对象，例如视图和`MERGE`语句。

并且请添加因篇幅限制而省略的注释。希望代码足够不言自明。

本章本身完全可以——而且很可能应该——写成一本独立的书。我对账户使用情况存储挖掘得越深，发现的有趣东西就越多。在一年多前编写了监控套件之后，再次回顾这个主题是一种乐趣，希望本章能激发你进一步探索。另请参阅`https://docs.snowflake.com/en/sql-reference/account-usage.xhtml`。

现在，让我们讨论一下 Snowflake 的账户使用情况：它是什么，如何使用，并提供实用的动手建议，以便你在构建监控工具时更轻松地完成工作。

### 什么是 Account Usage 存储？

所有 RDBMS 都有一个元数据目录，Oracle 有数据字典视图、动态性能视图（`v$`）以及大量的 `k$` 和 `x$` 表——复杂且难以导航。SQL Server 和 MySQL 有 `information_schema`，而 Snowflake 遵循相同的模式，为每个创建的数据库实现了一个信息模式。

除了单一的 Snowflake 账户级整体信息源外，Snowflake 还提供了一个名为 `SNOWFLAKE` 的导入数据库，其中包含 Account Usage 存储，由 Snowflake 维护，并同样包含一个信息模式。请注意，有一些需要了解的特性。Account Usage 视图的延迟在 45 分钟到 3 小时之间。因此，事务可能需要一段时间才能在视图中显示，但通常信息会存储长达一年。不过，还有一种方法可以通过使用 `information_schema` 实时访问数据，但请注意数据仅存储 14 天。我将演示这两种方法。这种区别很重要。Account Usage 存储是 Snowflake 中央维护数据的聚合视图，以共享数据库的形式呈现。而信息模式则由访问 FoundationDB 键值存储的全局服务层驱动。我们将在本章中同时使用两者。

根据所使用的角色，导入的 `SNOWFLAKE` 数据库可能不可见，这会导致角色变化。`ACCOUNTADMIN` 是默认唯一有权访问 Account Usage 存储内容的角色。

```
USE ROLE accountadmin;
```

然后按图 6-1 所示刷新，之后 `SNOWFLAKE` 数据库即可见。`SNOWFLAKE` 和 `SNOWFLAKE_SAMPLE_DATA` 都是导入的数据库。导入数据库是 Snowflake 在初始账户交付时提供的。与其他任何对象一样，它们可以被删除。

注意

不要删除 `SNOWFLAKE` 数据库！

你可以删除 `SNOWFLAKE_SAMPLE_DATA`，但请注意，导入数据库不支持 `UNDROP`，必须重新创建并同时授予角色导入权限。

![一个展示 Snowflake 账户使用情况的插图。顶部显示“find database objects”，其后是一个刷新图标（被选中）。下方是一个搜索栏，显示“starting with”。搜索栏下方显示“Snowflake”（被选中）。最底部显示“Snowflake sample data”（同样被选中）。](img/521073_1_En_6_Fig1_HTML.jpg)

**图 6-1 Snowflake Account Usage**

默认情况下，只有 `ACCOUNTADMIN` 角色可以访问 Account Usage 视图。其他角色可以看到 `SNOWFLAKE` 数据库，但无法访问其内容。不可变历史记录限制为一年，这不足以支持超过一年的审计请求。我们还需要定期捕获并保留所有历史记录。

让我们深入了解 Snowflake Account Usage 存储，并探索全局服务层。配合动手实践的方法，我提供了一个脚本和逐步讲解，并强烈建议你将每个部分复制粘贴以进行实际学习。代码看起来与第 5 章中的类似，但实现方式截然不同。

#### 最佳实践

Snowflake 的最佳实践建议使用一年的不可变历史记录来检查事件，但我认为这并不能满足所有需求。在某些场景下，账户设置已从历史记录中过期，无法用于比较或恢复到原始值。我将在历史记录保留部分展示如何规避此风险。换句话说，永远要预期意外，不要相信任何东西，验证断言并确认建议符合你的要求。这些经验之谈在我近 30 年的开发工作中受益匪浅。

#### 访问 Account Usage 存储

如第 5 章所述，授予权限的唯一方式是通过角色。第一步是设计我们的方案，如图 6-2 所示。

![一个包含两个方框的插图。左框文字为“views. Account usage”和“Snowflake”。右框文字从上到下依次为“reference data”、“monitoring objects”、“monitor owner”和“monitor”。文字“reference data”和“views”指向“monitoring objects”，后者再指向文字“report”。](img/521073_1_En_6_Fig2_HTML.jpg)

**图 6-2 Account Usage 存储访问模式示例**

我们的方案是创建一个新的数据库（`MONITOR`），其中包含两个模式：一个用于静态参考数据，另一个用于封装源 Account Usage 视图，以丰富、情境化、汇总和预过滤源数据，使报告更简单。

虽然我们必须显式启用对 Account Usage 存储的访问，但每个数据库的信息模式立即可用。

#### 序言

我们的脚本以一些声明开始，以便后续自动化。

```
SET monitor_database         = 'MONITOR';
SET monitor_reference_schema = 'MONITOR.reference_owner';
SET monitor_owner_schema     = 'MONITOR.monitor_owner';
SET monitor_warehouse        = 'monitor_wh';
SET monitor_reference_role   = 'monitor_reference_role';
SET monitor_owner_role       = 'monitor_owner_role';
SET monitor_reader_role      = 'monitor_reader_role';
```

`SET` 命令允许我们声明一个标签，该标签在脚本运行时解析为实际值。你很快就会看到标签是如何被解释的，这提供了一个单一的点，我们可以在其中进行声明以便后续自动化。

#### 数据库、仓库和模式

以下是切换角色为 `SYSADMIN`，然后创建一个具有 90 天时间旅行的数据库的命令集。同时还创建了一个单一的、超小型的仓库，并在数据库中创建了两个模式。刷新浏览器以查看新的数据库和模式。

```
USE ROLE sysadmin;
CREATE OR REPLACE DATABASE IDENTIFIER ( $monitor_database ) DATA_RETENTION_TIME_IN_DAYS = 90;
CREATE OR REPLACE WAREHOUSE IDENTIFIER ( $monitor_warehouse ) WITH
WAREHOUSE_SIZE      = 'X-SMALL'
AUTO_SUSPEND        = 60
AUTO_RESUME         = TRUE
MIN_CLUSTER_COUNT   = 1
MAX_CLUSTER_COUNT   = 4
SCALING_POLICY      = 'STANDARD'
INITIALLY_SUSPENDED = TRUE;
CREATE OR REPLACE SCHEMA IDENTIFIER ( $monitor_reference_schema );
CREATE OR REPLACE SCHEMA IDENTIFIER ( $monitor_owner_schema     );
```

在上述示例中，通过使用 `IDENTIFIER` 关键字来扩展标签。使用 `SYSADMIN` 角色可确保所有创建的对象仍由 `SYSADMIN` 拥有，这是一种防止意外操作的安全措施。

刷新后，你的工作表应如图 6-3 所示。

![一个插图。顶部显示“find database objects”，其后是刷新图标（被选中）和两个向左箭头。下方是一个搜索框。搜索框下方是一个列表，标签为“monitor”，包含“information schema”、“monitor owner”、“public”和“reference owner”。列表下方显示“Snowflake”。](img/521073_1_En_6_Fig3_HTML.jpg)

**图 6-3 已刷新的数据库和模式**

### 角色

让我们切换到 `SECURITYADMIN` 角色，以便创建自定义角色，用于后续解析 `IDENTIFIER` 标签。

```
USE ROLE securityadmin;
CREATE OR REPLACE ROLE IDENTIFIER ( $monitor_reference_role ) COMMENT = 'MONITOR.monitor_reference 角色';
CREATE OR REPLACE ROLE IDENTIFIER ( $monitor_owner_role     ) COMMENT = 'MONITOR.monitor_owner 角色';
CREATE OR REPLACE ROLE IDENTIFIER ( $monitor_reader_role    ) COMMENT = 'MONITOR.monitor_reader 角色';
```

遵循 Snowflake 的最佳实践，我们将新创建的角色分配给 `SECURITYADMIN`。（请注意，我们可以选择自定义一个本地管理员角色作为中间角色——这部分留给您自行探索！）

```
GRANT ROLE IDENTIFIER ( $monitor_reference_role ) TO ROLE securityadmin;
GRANT ROLE IDENTIFIER ( $monitor_owner_role     ) TO ROLE securityadmin;
GRANT ROLE IDENTIFIER ( $monitor_reader_role    ) TO ROLE securityadmin;
```

### 角色授权

在使用 `SECURITYADMIN` 角色的前提下，我们为每个角色授予其使用数据库和虚拟仓库的权限。

```
GRANT USAGE   ON DATABASE  IDENTIFIER ( $monitor_database         ) TO ROLE IDENTIFIER ( $monitor_reference_role  );
GRANT USAGE   ON WAREHOUSE IDENTIFIER ( $monitor_warehouse        ) TO ROLE IDENTIFIER ( $monitor_reference_role  );
GRANT OPERATE ON WAREHOUSE IDENTIFIER ( $monitor_warehouse        ) TO ROLE IDENTIFIER ( $monitor_reference_role  );
GRANT USAGE   ON SCHEMA    IDENTIFIER ( $monitor_reference_schema ) TO ROLE IDENTIFIER ( $monitor_reference_role  );
GRANT USAGE   ON DATABASE  IDENTIFIER ( $monitor_database         ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT USAGE   ON WAREHOUSE IDENTIFIER ( $monitor_warehouse        ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT OPERATE ON WAREHOUSE IDENTIFIER ( $monitor_warehouse        ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT USAGE   ON SCHEMA    IDENTIFIER ( $monitor_reference_schema ) TO ROLE IDENTIFIER ( $monitor_owner_role  );
GRANT USAGE   ON SCHEMA    IDENTIFIER ( $monitor_owner_schema     ) TO ROLE IDENTIFIER ( $monitor_owner_role  );
GRANT USAGE   ON DATABASE  IDENTIFIER ( $monitor_database         ) TO ROLE IDENTIFIER ( $monitor_reader_role );
GRANT USAGE   ON WAREHOUSE IDENTIFIER ( $monitor_warehouse        ) TO ROLE IDENTIFIER ( $monitor_reader_role );
GRANT OPERATE ON WAREHOUSE IDENTIFIER ( $monitor_warehouse        ) TO ROLE IDENTIFIER ( $monitor_reader_role );
GRANT USAGE   ON SCHEMA    IDENTIFIER ( $monitor_owner_schema     ) TO ROLE IDENTIFIER ( $monitor_reader_role );
```

现在，让我们针对两个模式分别授予具体的对象权限。

```
GRANT CREATE TABLE             ON SCHEMA IDENTIFIER ( $monitor_reference_schema ) TO ROLE IDENTIFIER ( $monitor_reference_role );
GRANT CREATE VIEW              ON SCHEMA IDENTIFIER ( $monitor_reference_schema ) TO ROLE IDENTIFIER ( $monitor_reference_role );
GRANT CREATE SEQUENCE          ON SCHEMA IDENTIFIER ( $monitor_reference_schema ) TO ROLE IDENTIFIER ( $monitor_reference_role );
GRANT CREATE STREAM            ON SCHEMA IDENTIFIER ( $monitor_reference_schema ) TO ROLE IDENTIFIER ( $monitor_reference_role );
GRANT CREATE MATERIALIZED VIEW ON SCHEMA IDENTIFIER ( $monitor_reference_schema ) TO ROLE IDENTIFIER ( $monitor_reference_role );
GRANT CREATE TABLE               ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT CREATE VIEW                ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT CREATE SEQUENCE            ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT CREATE FUNCTION            ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT CREATE PROCEDURE           ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT CREATE STREAM              ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT CREATE MATERIALIZED VIEW   ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
GRANT CREATE FILE FORMAT         ON SCHEMA IDENTIFIER ( $monitor_owner_schema   ) TO ROLE IDENTIFIER ( $monitor_owner_role );
```

#### 将角色分配给用户

当所有三个角色都已创建并且所有权限都已授予后，我们必须让一个或多个用户能够与我们的空模式进行交互。我们通过将每个角色授予指定的用户来实现这一点。

```
GRANT ROLE IDENTIFIER ( $monitor_reference_role ) TO USER ;
GRANT ROLE IDENTIFIER ( $monitor_owner_role     ) TO USER ;
GRANT ROLE IDENTIFIER ( $monitor_reader_role    ) TO USER ;
```

#### 启用账户使用情况存储

以下命令授权 `monitor_owner_role` 访问账户使用情况存储。

```
GRANT IMPORTED PRIVILEGES ON DATABASE snowflake TO ROLE IDENTIFIER ( $monitor_owner_role );
```

切换到 `monitor_owner_role`，因为这是唯一可以查看账户使用情况存储对象的自定义角色，然后运行一个示例查询。

```
USE ROLE      IDENTIFIER ( $monitor_owner_role   );
USE DATABASE  IDENTIFIER ( $monitor_database     );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse    );
```

现在我们可以查询账户使用情况视图了，在此示例中，将选择我们账户中所有活动数据库的元数据。

```
SELECT * FROM SNOWFLAKE.account_usage.databases WHERE deleted IS NULL;
```

### 构建参考数据集

在前面的章节中，我们逐步完成了环境的设置。现在，让我们专注于监控对象的实际实施。为此，我们必须了解我们在监控什么以及为什么要监控。

从一个简单的用例开始，我们的首要目标是检查第 4 章中开发的示例控件，并确定是否可以推导出基于模式的方法，以便将来复用。设计模式是一种易于复制、扩展，或者更好的方式是能够由数据驱动的代码模板。

根据经验，需要开发六种不同的模式来涵盖所有已知场景。让我们开始研究这些模式，从最简单的开始，并添加注释，逐步构建到最复杂的。请注意，由于篇幅所限，无法对每个模式进行完整解释，并且本章以不同的格式，基于第 5 章概述的原则进行阐述。

通过一个完全历史化的参考数据集，我们实现了两个目标。首先，我们为审计目的建立了一个时间历史记录，因为设置会在一年后从历史记录中过期，这是我们必须纠正的一个弱点。其次，在极少数参数设置错误的情况下，我们能够记录当前值应该是什么以及所有的历史值。

我们必须找到一种方法来确保记录参数值以进行比较，因此需要在 `reference_owner` 模式中创建参考数据。我们还引入了一种对参考数据进行历史化的方法，提供历史数据以确保数据血缘得以保留，这里需要稍作展开。数据仓库可以在其持有信息的任何时间点重新生成报告。但是，如果我们只保存记录的最新值，就无法同时存储历史数据。这就引入了缓慢变化维度建模。完整解释超出了本章的范围，但更多信息请访问 [`https://en.wikipedia.org/wiki/Slowly_changing_dimension`](https://en.wikipedia.org/wiki/Slowly_changing_dimension)。就我们的目的而言，我们需要知道历史上任何时刻的账户参数值。`SCD2` 提供了答案；因此，所有参考数据的历史化都基于 `SCD2`。

最后，为了简化每个控制模式的构建，我们需要找到一种方法来在我们的参考数据中对类似控件进行分组。请花时间理解随附的脚本 `Chapter_6_Account_Usage_Demo.sql`，届时一切都会变得清晰。

#### 引用模式对象

我们的引用模式包含三个核心表，以及它们对应的历史记录表和一个用于简化数据模型以便使用的单一安全视图。关于反范式化的完整解释，请访问 [`en.wikipedia.org/wiki/Denormalization`](https://en.wikipedia.org/wiki/Denormalization)。图 6-4 展示了我们将要创建的三个表和安全视图，以及它们之间的关系。

![](img/521073_1_En_6_Fig4_HTML.jpg)

一张引用所有者的图表。顶部写着“监控数据”，它被细分为两个类别：“监控组”和“监控参数”。在两个类别之间写着文本“监控控制”。

**图 6-4** 示例引用所有者模式对象

创建单个表 SCD2 实现的通用模式如图 6-5 所示。请参考随附的脚本 `Chapter_6_Account_Usage_Demo.sql`，以获取所有三个表和一个安全视图的完整实现。请注意，`Chapter_6_Account_Usage_Demo.sql` 需要几分钟才能运行完毕，因为其中包含许多 SQL 语句。

图 6-5 展示了实现我们示例所需的全套 SQL 语句和数据流。

![](img/521073_1_En_6_Fig5_HTML.jpg)

一张引用所有者的流程图。流程从指向流的“监控组”开始，流进一步指向`v_monitor_group`，然后指向合并操作。合并操作连接到`hist_monitor_group`。在“监控组”下方，写着`monitor_group_id_sequence`，并有一个箭头指向它。

**图 6-5** 示例引用所有者数据流

让我们概览一下图 6-5。我们创建序列`monitor_group_id`来生成代理键。然后，我们创建表`monitor_group`和`hist_monitor_group`，以及流`strm_monitor_group`，该流会捕获插入到`monitor_group`表中的记录。我们针对流和历史记录表定义了视图`v_monitor_group`，它负责完成识别增量记录的所有繁重工作。创建完所有对象后，我们将数据插入到`monitor_group`中，最后运行合并语句，将 SCD2 记录加载到`hist_monitor_group`中。别担心，一切都会明朗。只需知道对象创建顺序存在依赖关系，我现在就来解释这一点。

将角色切换为`reference_owner`角色。

```sql
USE ROLE      IDENTIFIER ( $monitor_reference_role   );
USE DATABASE  IDENTIFIER ( $monitor_database         );
USE SCHEMA    IDENTIFIER ( $monitor_reference_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse        );
```

创建一个序列。

```sql
CREATE OR REPLACE SEQUENCE monitor_group_id_seq START WITH 10000;
```

创建表。

```sql
CREATE OR REPLACE TABLE monitor_group
(
monitor_group_id        NUMBER(10) PRIMARY KEY NOT NULL,
monitor_group_name      VARCHAR(255)           NOT NULL,
last_updated            TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL,
CONSTRAINT monitor_group_u1 UNIQUE ( monitor_group_name )
);
CREATE OR REPLACE TABLE hist_monitor_group
(
monitor_group_id        NUMBER(10)             NOT NULL,
monitor_group_name      VARCHAR(255)           NOT NULL,
valid_from              TIMESTAMP_NTZ,
valid_to                TIMESTAMP_NTZ,
current_flag            VARCHAR(1)
);
```

创建一个流。

```sql
CREATE OR REPLACE STREAM strm_monitor_group ON TABLE monitor_group;
```

创建一个历史记录视图。请注意，`UNION ALL`连接了三个部分。第一个代码块标识 INSERT 操作的记录，第二个代码块标识 UPDATE 操作的记录，第三个代码块标识 DELETE 操作的记录。一个 UPDATE 操作包含两个动作：逻辑上的 DELETE 和 INSERT。因此，在`v_monitor_group`定义中，`dml_flag`永远不会被设置为`'U'`。

```sql
CREATE OR REPLACE VIEW v_monitor_group
AS
SELECT monitor_group_id,
monitor_group_name,
valid_from,
valid_to,
current_flag,
'I' AS dml_type
FROM   (
SELECT monitor_group_id,
monitor_group_name,
last_updated        AS valid_from,
LAG ( last_updated ) OVER ( PARTITION BY monitor_group_id ORDER BY last_updated DESC ) AS valid_to_raw,
CASE
WHEN valid_to_raw IS NULL
THEN '9999-12-31'::TIMESTAMP_NTZ
ELSE valid_to_raw
END AS valid_to,
CASE
WHEN valid_to_raw IS NULL
THEN 'Y'
ELSE 'N'
END AS current_flag,
'I' AS dml_type
FROM   (
SELECT strm.monitor_group_id,
strm.monitor_group_name,
strm.last_updated
FROM   strm_monitor_group     strm
WHERE  strm.metadata$action   = 'INSERT'
AND    strm.metadata$isupdate = 'FALSE'
)
)
UNION ALL
SELECT monitor_group_id,
monitor_group_name,
valid_from,
valid_to,
current_flag,
dml_type
FROM   (
SELECT monitor_group_id,
monitor_group_name,
valid_from,
LAG ( valid_from ) OVER ( PARTITION BY monitor_group_id ORDER BY valid_from DESC ) AS valid_to_raw,
CASE
WHEN valid_to_raw IS NULL
THEN '9999-12-31'::TIMESTAMP_NTZ
ELSE valid_to_raw
END AS valid_to,
CASE
WHEN valid_to_raw IS NULL
THEN 'Y'
ELSE 'N'
END AS current_flag,
dml_type
FROM   (
SELECT strm.monitor_group_id,
strm.monitor_group_name,
strm.last_updated AS valid_from,
'I' AS dml_type
FROM   strm_monitor_group     strm
WHERE  strm.metadata$action   = 'INSERT'
AND    strm.metadata$isupdate = 'TRUE'
UNION ALL
SELECT tgt.monitor_group_id,
tgt.monitor_group_name,
tgt.valid_from,
'D' AS dml_type
FROM   hist_monitor_group tgt
WHERE  tgt.monitor_group_id IN
(
SELECT DISTINCT strm.monitor_group_id
FROM   strm_monitor_group     strm
WHERE  strm.metadata$action   = 'INSERT'
AND    strm.metadata$isupdate = 'TRUE'
)
AND    tgt.current_flag = 'Y'
)
)
UNION ALL
SELECT strm.monitor_group_id,
strm.monitor_group_name,
tgt.valid_from,
current_timestamp()::TIMESTAMP_NTZ AS valid_to,
NULL,
'D' AS dml_type
FROM   hist_monitor_group tgt
INNER JOIN strm_monitor_group strm
ON  tgt.monitor_group_id   = strm.monitor_group_id
WHERE  strm.metadata$action   = 'DELETE'
AND    strm.metadata$isupdate = 'FALSE'
AND    tgt.current_flag       = 'Y';
```

确定监控组，例如，我们有账户参数、网络策略和时间旅行。以后遇到其他监控组时还可以添加，但现在这三个就足够了。为每个监控组创建 INSERT 语句。

```sql
INSERT INTO monitor_group ( monitor_group_id, monitor_group_name ) VALUES ( monitor_group_id_seq.NEXTVAL, 'ACCOUNT PARAMETER' );
INSERT INTO monitor_group ( monitor_group_id, monitor_group_name ) VALUES ( monitor_group_id_seq.NEXTVAL, 'NETWORK POLICY' );
INSERT INTO monitor_group ( monitor_group_id, monitor_group_name ) VALUES ( monitor_group_id_seq.NEXTVAL, 'TIME TRAVEL' );
```

运行 `MERGE` 语句来历史化数据，由于 `dml_flag` 永远不会被设置为 `'U'`，我们只需要考虑 `INSERT` 和（逻辑上的）`DELETE` 操作。请注意返回结果集中插入的行数和更新的行数。

```sql
MERGE INTO hist_monitor_group tgt
USING v_monitor_group strm
ON    tgt.monitor_group_id   = strm.monitor_group_id
AND   tgt.valid_from         = strm.valid_from
AND   tgt.monitor_group_name = strm.monitor_group_name
WHEN MATCHED AND strm.dml_type = 'D' THEN
UPDATE
SET   tgt.valid_to     = strm.valid_to,
      tgt.current_flag = 'N'
WHEN NOT MATCHED AND strm.dml_type = 'I' THEN
INSERT
(
    tgt.monitor_group_id,
    tgt.monitor_group_name,
    tgt.valid_from,
    tgt.valid_to,
    tgt.current_flag
)
VALUES
(
    strm.monitor_group_id,
    strm.monitor_group_name,
    strm.valid_from,
    strm.valid_to,
    strm.current_flag
);
```

现在查询历史记录表，以确保 `MERGE` 创建了三条记录，注意 `valid_to` 日期被设置为 `'9999-12-31'`，并且 `current_flag = 'Y'`。

```sql
SELECT * FROM hist_monitor_group;
```

#### 测试

请参考相应的脚本 `Chapter_6_Account_Usage_Demo.sql`，在该脚本中可以找到用于 `INSERT`、`UPDATE` 和 `DELETE` 测试参数的额外 SQL 命令，请始终记得运行用于历史化数据的 `MERGE` 语句。自动化的额外步骤（可能有些过度，因为维护是一种量非常低、偶尔发生的活动）是创建一个任务；有关示例，请参见第 5 章。

#### 完成引用模式数据流

由于篇幅限制，我只提供了一个表格的逐步演示。按照相同模式（包括外键引用），还需要在 `Chapter_6_Account_Usage_Demo.sql` 对应脚本中构建另外两个表格。

**注意：** 如果向示例代码添加属性，请确保扩展 `MERGE` 语句以捕获新属性。

你应该开始意识到我们是按照模式构建代码的。采用这种方法会促使我们考虑编写代码来生成这些模式，从而确保开发过程的可重复性和基于规则的一致性。我们在本书后面将探讨这个概念，因为它对构建 Snowflake 数据云具有深远影响。

完成后，我们可以在其之上构建安全视图，将数据模型抽象为一个可直接使用的对象。

#### 创建安全视图

假设 `Chapter_6_Account_Usage_Demo.sql` 已运行并且所有对象都已创建，现在让我们构建一个安全视图来反规范化我们的参考数据，从而提供一个用于查找的单一对象。我们使用安全视图来防止底层 SQL 语句被看见（这是一种安全功能）。视图提供了抽象，这意味着在引用底层模型时可以编写更少的代码。

```sql
USE ROLE      IDENTIFIER ( $monitor_reference_role );
USE DATABASE  IDENTIFIER ( $monitor_database       );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema   );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse      );
CREATE OR REPLACE SECURE VIEW v_monitor_data COPY GRANTS
AS
SELECT mg.monitor_group_id,
       mg.monitor_group_name,
       mc.monitor_control_id,
       mc.monitor_control_name,
       mp.monitor_parameter_id,
       mp.monitor_parameter_name,
       mp.monitor_parameter_value
FROM   monitor_group          mg,
       monitor_control        mc,
       monitor_parameter      mp
WHERE  mg.monitor_group_id    = mc.monitor_group_id
AND    mc.monitor_control_id  = mp.monitor_control_id;
```

我们应该检查 `v_monitor_data` 是否返回了预期值。

```sql
SELECT * FROM v_monitor_data;
```

最后，授予 `monitor_owner_role` 权限。

```sql
GRANT SELECT, REFERENCES ON v_monitor_data TO ROLE IDENTIFIER ( $monitor_owner_role );
```

### 存储监控输出

本节介绍如何存储结果集，并在监控需求发生变化时维护监控活动及扩展的完整审计历史。图 6-6 展示了识别参考数据中基线安全配置变化所需的组件，然后与账户上的实际值进行比较，任何差异都会被报告以供监控团队使用。

![img/521073_1_En_6_Fig6_HTML.jpg](img/521073_1_En_6_Fig6_HTML.jpg)

插图包含两个方框。左侧方框从上到下依次写着：账户参数、视图、账户使用情况和 Snowflake。右侧方框顶部写着参考所有者。其下方文字写着：监控数据，指向监控流程。它指向日志记录，日志记录进一步指向报告。底部写着：监控器。

**Figure 6-6** 记录监控输出

我们（照例）从设置上下文开始。

```sql
USE ROLE      IDENTIFIER ( $monitor_owner_role   );
USE DATABASE  IDENTIFIER ( $monitor_database     );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse    );
```

我们必须确定要记录什么内容。参考数据、实际值和上下文，以及任何有助于未来调查的有用信息，例如记录创建时间戳。根据这些需求，我们的代理键序列和主日志记录表如下所示。

```sql
CREATE OR REPLACE SEQUENCE monitor_log_id_seq START WITH 10000;
CREATE OR REPLACE TABLE monitor_log
(
    monitor_log_id          NUMBER     PRIMARY KEY NOT NULL,
    event_description       STRING     NOT NULL,
    event_result            STRING     NOT NULL,
    monitor_control_name    STRING     NOT NULL,
    monitor_parameter_name  STRING     NOT NULL,
    monitor_parameter_value STRING     NOT NULL,
    last_updated            TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
```

还有一个用于稍后描述的一个复杂用例的二级日志记录表。

### 异步监控

这种模式是异步运行的，并且应该由任务定期调用。然后，应通过第二个任务查询记录的输出来进行事件传播。我们采用这种方法是因为无法将`SHOW`、`LIST`和`DESCRIBE`命令的输出嵌入到视图或其他抽象机制（例如`UDF`）中。

发布可以通过封装电子邮件功能的外部过程或写入外部暂存区来实现。还可以针对`monitor_log`表开发监控屏幕，供您的运营支持团队使用。

### 账户参数

以下模式用于简单的账户参数监控，即为具名参数设置 TRUE/FALSE 标志。

您可能还记得，在第 4 章中，我们开发了一些控制措施，以防止数据被卸载到用户指定的互联网位置，并将数据卸载限制在指定的、系统映射的互联网位置。

```
USE ROLE accountadmin;
ALTER ACCOUNT SET prevent_unload_to_inline_url                    = TRUE;
ALTER ACCOUNT SET require_storage_integration_for_stage_creation  = TRUE;
ALTER ACCOUNT SET require_storage_integration_for_stage_operation = TRUE;
```

两种独立的控制措施具有共同的实现模式。我们正在设置账户级别的参数。

请注意，我们的示例脚本`Chapter_6_Account_Usage_Demo.sql`最初仅创建了三个监控参数以支持账户参数监控，这构成了我们的第一组监控控制措施。

```
USE ROLE      IDENTIFIER ( $monitor_owner_role   );
USE DATABASE  IDENTIFIER ( $monitor_database     );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse    );
SELECT *
FROM MONITOR.reference_owner.v_monitor_data
WHERE monitor_parameter_value = 'TRUE';
```

注意完全限定的对象引用。根据图 6-7，应返回三行数据。

![](img/521073_1_En_6_Fig7_HTML.png)

一个包含 5 列 3 行的表格。列从左到右依次标记为：行、1、2、3；监控组 ID，10000；监控组名称，账户参数；监控控制 ID，10001, 10002, 10003；监控控制名称，A C 2, A C 3, A C 3；监控参数 ID，10000, 10001, 10002；监控参数名称；以及监控值，true。

**图 6-7** 预期的`v_monitor_data`结果集

但我们如何将参考数据与实际值进行比较呢？

首先，我们必须运行`SHOW`命令来访问基于 FoundationDB 的 Snowflake 全局服务层，FoundationDB 是支撑所有 Snowflake 元数据操作的键值存储。我们将在本章后面回到这个主题。

```
SHOW PARAMETERS LIKE 'prevent_unload_to_inline_url' IN ACCOUNT;
```

然而，这里存在一个问题。`SHOW`不是一个真正的 SQL 命令，因为我们无法在 SQL 语句中使用它。例如，我们不能基于它创建视图。下面这样是行不通的：`CREATE OR REPLACE VIEW v_show_parameters AS SHOW parameters`。但是，我们可以使用`RESULT_SCAN`将`SHOW`的输出转换为结果集，但我们必须理解其中的交互。当`RESULT_SCAN`与`last_query_id()`一起使用时，我们不能在中间运行其他命令，因为`query_id`会发生变化。

```
SELECT "value" FROM TABLE ( RESULT_SCAN ( last_query_id()));
```

相反，我们必须使用存储过程以编程方式提取具名参数的值，因为这两个语句需要连续运行。请注意，我们稍后会扩展此代码模式用于网络参数监控。

```
CREATE OR REPLACE PROCEDURE sp_get_parameter_value ( P_PARAMETER STRING ) RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt  = "SHOW PARAMETERS LIKE '" + P_PARAMETER + "'IN ACCOUNT";
var show_stmt = snowflake.createStatement ({ sqlText:sql_stmt });
show_res = show_stmt.execute();
show_op  = show_res.next();
var sql_stmt  = `SELECT "value" FROM TABLE ( RESULT_SCAN ( last_query_id()));`;
var exec_stmt = snowflake.createStatement ({ sqlText:sql_stmt });
rec_set = exec_stmt.execute();
rec_op  = rec_set.next();
return rec_set.getColumnValue(1);
$$;
```

以下命令用于测试该存储过程。

```
CALL sp_get_parameter_value ( 'prevent_unload_to_inline_url' );
```

该存储过程应返回`true`。

您可能想知道这个存储过程是否可以转换为函数并嵌入到 SQL 语句中。简而言之，在撰写本文时，使用函数的方式是不可能的（尽管那会让事情简单得多）。

在解释并实现了账户参数监控所依赖的所有对象之后，图 6-8 展示了各组件之间的关系，其中`sp_check_parameters`是下一个待开发的任务。

![](img/521073_1_En_6_Fig8_HTML.jpg)

一个包含两个方框的示意图。左侧方框从上到下写着：账户参数，Snowflake。右侧方框标记为“参考所有者”，顶部写着监控数据，并指向三个方框，从左到右依次为：`sp_get_parameter_value`、`sp_check_parameters`，以及监控日志，并且日志指向报告。

**图 6-8** 账户参数监控

图 6-9 是解释`sp_check_parameters`中包含的逻辑的流程图。

![](img/521073_1_En_6_Fig9_HTML.jpg)

参数逻辑流程图。第一个框标记为“开始”，指向“获取所有账户参数”，然后是“获取账户参数值”，判断为“否”；然后到“最后一个参数”，判断为“是”；然后到“精确匹配”，判断为“否”；然后到“INSERT”，判断为“是”；然后到“最后一个参数”，判断为“是”；最后到“停止”。

**图 6-9** `sp_check_parameters`逻辑

让我们使用 JavaScript 实现`sp_check_parameters`存储过程。

```
CREATE OR REPLACE PROCEDURE sp_check_parameters() RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt  = "";
var stmt      = "";
var recset    = "";
var result    = "";
var monitor_control_name    = "";
var monitor_parameter_name  = "";
var monitor_parameter_value = "";
var parameter_value         = "";
sql_stmt += "SELECT monitor_control_name,\n"
sql_stmt += "       UPPER ( monitor_parameter_name  ),\n"
sql_stmt += "       UPPER ( monitor_parameter_value )\n"
sql_stmt += "FROM   MONITOR.reference_owner.v_monitor_data\n"
sql_stmt += "WHERE  monitor_group_name = 'ACCOUNT PARAMETER';";
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
try
{
recset = stmt.execute();
while(recset.next())
{
monitor_control_name    = recset.getColumnValue(1);
monitor_parameter_name  = recset.getColumnValue(2);
monitor_parameter_value = recset.getColumnValue(3);
stmt = snowflake.createStatement ( { sqlText: "CALL sp_get_parameter_value(?);",
binds:[monitor_parameter_name] } );
res = stmt.execute();
res.next();
parameter_value = res.getColumnValue(1);
sql_stmt  = "INSERT INTO monitor_log\n"
sql_stmt += "SELECT monitor_log_id_seq.NEXTVAL,\n"
sql_stmt += "       '" + monitor_parameter_name  + "',\n"
sql_stmt += "       '" + parameter_value         + "',\n"
sql_stmt += "       '" + monitor_control_name    + "',\n"
sql_stmt += "       '" + monitor_parameter_name  + "',\n"
sql_stmt += "       '" + monitor_parameter_value + "',\n"
sql_stmt += "       current_timestamp()::TIMESTAMP_NTZ\n"
sql_stmt += "FROM   dual\n"
sql_stmt += "WHERE  UPPER ( '" + parameter_value + "' )  UPPER ( '" + monitor_parameter_value + "' );";
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
try
{
stmt.execute();
result = "Success";
}
catch { result = sql_stmt; }
}
result = "Success";
}
catch { result = sql_stmt; }
return result;
$$;
```

调用存储过程进行测试。这不应在`monitor_log`中插入任何记录。

```
CALL sp_check_parameters();
SELECT * FROM monitor_log;
```

最后，错误设置一个参数后重新测试。

```
USE ROLE accountadmin;
ALTER ACCOUNT SET prevent_unload_to_inline_url = FALSE;
USE ROLE      IDENTIFIER ( $monitor_owner_role   );
USE DATABASE  IDENTIFIER ( $monitor_database     );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse    );
CALL sp_check_parameters();
SELECT * FROM monitor_log;
```

您应该会看到一条记录，如图 6-10 所示。

![](img/521073_1_En_6_Fig10_HTML.jpg)

以下是一个包含 7 列 1 行的表格。列标签以文本形式写在行中。`Monitor log ID`，`10000`；`event description`，`prevent unload to inline URL`；`event result`，`false`；`monitor control name`，`Snowflake NIST AC2`；`monitor parameter name`，`prevent unload to inline URL`；`monitor parameter value`，`true`；`last updated`，`2021-12-27`。

Figure 6-10

Parameter mismatch test

### 网络参数

网络策略监控是账户参数监控的一个变体，多了两个额外步骤。正如`sp_get_parameter_value`使用`SHOW`命令和连续的`RESULT_SCAN`查询一样，查询网络策略也需要使用相同的结构，然后执行`DESCRIBE`和`RESULT_SCAN`查询。

添加参考数据，将 IP 地址范围修改为适合本地环境，并注意你的 Snowflake 账户网络策略也应已设置。

```sql
USE ROLE      IDENTIFIER ( $monitor_reference_role   );
USE DATABASE  IDENTIFIER ( $monitor_database         );
USE SCHEMA    IDENTIFIER ( $monitor_reference_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse        );
INSERT INTO monitor_parameter ( monitor_parameter_id, monitor_control_id, monitor_parameter_name, monitor_parameter_value ) SELECT monitor_parameter_id_seq.NEXTVAL, monitor_control_id, 'MY_NETWORK_POLICY', '192.168.0.0' FROM monitor_control WHERE monitor_control_name = 'SNOWFLAKE_NIST_NP1';
```

所需的查询（按顺序）如下。

```sql
USE ROLE accountadmin;
CREATE OR REPLACE NETWORK POLICY my_network_policy
ALLOWED_IP_LIST=( '192.168.0.0' );
SHOW NETWORK POLICIES IN ACCOUNT;
SELECT "name" FROM TABLE ( RESULT_SCAN ( last_query_id()));
DESCRIBE NETWORK POLICY my_network_policy;
SELECT "name", "value" FROM TABLE ( RESULT_SCAN ( last_query_id()));
```

使用与`sp_check_parameters`相同的模式构建动态的`INSERT INTO monitor_log`，调用并测试你的存储过程。

### 跨域身份管理系统 (SCIM) 事件

监控 SCIM 事件与所有其他监控明显不同，因为访问`rest_event_history`仅允许使用`ACCOUNTADMIN`角色。我们可以通过一些横向思维、一个以`ACCOUNTADMIN`运行的任务和一个独立的日志表来实现相同的目标。更多细节请参考 [`docs.snowflake.com/en/sql-reference/functions/rest_event_history.xhtml`](https://docs.snowflake.com/en/sql-reference/functions/rest_event_history.xhtml)。

在此示例中，我们使用`SNOWFLAKE_NIST_RE1`作为控制参考。

创建一个序列和表来捕获`rest_event_history`的输出。

```sql
USE ROLE      IDENTIFIER ( $monitor_owner_role   );
USE DATABASE  IDENTIFIER ( $monitor_database     );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse    );
-- 创建序列
CREATE OR REPLACE SEQUENCE hist_rest_event_history_id_seq START WITH 10000;
CREATE OR REPLACE TABLE hist_rest_event_history
(
hist_rest_event_history       NUMBER,
event_timestamp               TIMESTAMP_LTZ,
event_id                      NUMBER,
event_type                    TEXT,
endpoint                      TEXT,
method                        TEXT,
status                        TEXT,
error_code                    TEXT,
details                       TEXT,
client_ip                     TEXT,
actor_name                    TEXT,
actor_domain                  TEXT,
resource_name                 TEXT,
resource_domain               TEXT
);
```

认识到需要报告过去一小时的事件，使用`ACCOUNTADMIN`角色，创建一个视图，将`SNOWFLAKE.information_schema.rest_event_history`与我们的参考数据连接起来。注意`TABLE`函数的使用。

```sql
USE ROLE accountadmin;
CREATE OR REPLACE SECURE VIEW v_rest_event_history COPY GRANTS
AS
SELECT reh.event_timestamp,
reh.event_id,
reh.event_type,
reh.endpoint,
reh.method,
reh.status,
reh.error_code,
reh.details,
reh.client_ip,
reh.actor_name,
reh.actor_domain,
reh.resource_name,
reh.resource_domain,
current_timestamp()::TIMESTAMP_NTZ  current_timestamp
FROM   TABLE ( snowflake.information_schema.rest_event_history (
'scim',
DATEADD ( 'minutes', -60, current_timestamp()),
current_timestamp(),
1000 )
) reh;
```

另一种推导自上次运行以来的时间的方法是使用你本地的监控状态表（如果已实现）。`INSERT`语句应引用该视图，并使用一个存储过程和`TASK`来定期执行。

### 同步监控

我们剩余的监控配置要简单得多，并且依赖于访问 Account Usage 视图。我们仍然依靠参考数据来确定基础标准，这将在以下各节中体现。

#### 时间旅行

数据库时间旅行监控不需要`SHOW`/`DESCRIBE`处理。相反，它是`v_monitor_data`与 Account Usage 存储之间的直接连接（假设相应的参考数据已先创建，并且监控数据库已启用 90 天时间旅行）。

```sql
USE ROLE      IDENTIFIER ( $monitor_reference_role   );
USE DATABASE  IDENTIFIER ( $monitor_database         );
USE SCHEMA    IDENTIFIER ( $monitor_reference_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse        );
INSERT INTO monitor_parameter ( monitor_parameter_id, monitor_control_id, monitor_parameter_name, monitor_parameter_value ) SELECT monitor_parameter_id_seq.NEXTVAL, monitor_control_id, 'MONITOR', '90' FROM monitor_control WHERE monitor_control_name = 'SNOWFLAKE_NIST_TT1';
INSERT INTO monitor_parameter ( monitor_parameter_id, monitor_control_id, monitor_parameter_name, monitor_parameter_value ) SELECT monitor_parameter_id_seq.NEXTVAL, monitor_control_id, 'TEST', '90' FROM monitor_control WHERE monitor_control_name = 'SNOWFLAKE_NIST_TT1';
```

使用以下查询进行测试，注意 Account Usage 视图可能需要最多 3 小时才能刷新。

```sql
USE ROLE      IDENTIFIER ( $monitor_owner_role   );
USE DATABASE  IDENTIFIER ( $monitor_database     );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse    );
INSERT INTO monitor_log
SELECT monitor_log_id_seq.NEXTVAL,
d.database_name,
d.retention_time,
v.monitor_control_name,
v.monitor_parameter_name,
v.monitor_parameter_value,
current_timestamp()::TIMESTAMP_NTZ
FROM   MONITOR.reference_owner.v_monitor_data v,
snowflake.account_usage.databases      d
WHERE  v.monitor_parameter_name               = d.database_name
AND    v.monitor_parameter_value             != d.retention_time
AND    v.monitor_group_name                   = 'TIME TRAVEL'
AND    d.deleted IS NULL;
```

测试也可以通过在查询中将`!=`设置为`=`来完成。

#### 事件

许多监控需求可以通过直接查询 `account_usage_store` 或 `information_schema` 并连接参考数据来实现。接下来将提供两种方法的示例。请记住，关键区别在于：Account Usage 视图存在 45 分钟到 3 小时的延迟，并且通常存储长达一年的信息。相比之下，information schema 没有延迟，但数据仅存储 14 天。

请参考第 4 章 和我们的第一个控制项 `SNOWFLAKE_NIST_AC1`。

```
USE ROLE      IDENTIFIER ( $monitor_owner_role   );
USE DATABASE  IDENTIFIER ( $monitor_database     );
USE SCHEMA    IDENTIFIER ( $monitor_owner_schema );
USE WAREHOUSE IDENTIFIER ( $monitor_warehouse    );
```

创建安全视图 `v_snowflake_nist_ac1`。

```
CREATE OR REPLACE SECURE VIEW v_snowflake_nist_ac1 COPY GRANTS
COMMENT = '参考：第 4 章 账户安全'
AS
SELECT 'SNOWFLAKE_NIST_AC1'                          AS control_name,
'MONITOR.monitor_owner.v_snowflake_nist_ac1'  AS control_object,
start_time,
role_name,
database_name,
schema_name,
user_name,
query_text,
query_id
FROM   snowflake.account_usage.query_history
WHERE  role_name = 'ACCOUNTADMIN';
```

注意，此处没有时间范围过滤器。我们不应限制最低层级的 Account Usage 视图，但后续可能会选择应用时间范围过滤器。这是一个供后续使用的基础构件。

检查视图 `v_snowflake_nist_ac1` 是否包含内容：

```
SELECT * FROM v_snowflake_nist_ac1;
```

等效的实时 information schema 视图如下所示。

```
CREATE OR REPLACE SECURE VIEW v_rt_snowflake_nist_ac1 COPY GRANTS
COMMENT = '参考：第 4 章 账户安全及我们的第一个控制项'
AS
SELECT 'SNOWFLAKE_NIST_AC1'                             AS control_name,
'MONITOR.monitor_owner.v_rt_snowflake_nist_ac1'  AS control_object,
start_time,
role_name,
database_name,
schema_name,
user_name,
query_text,
query_id
FROM   TABLE ( snowflake.information_schema.query_history ( DATEADD ( 'days', -1, current_timestamp()), current_timestamp()))
WHERE  role_name = 'ACCOUNTADMIN';
```

请注意，这里使用了 `TABLE` 运算符将函数输出转换为表格内容。更多信息请访问 [`https://docs.snowflake.com/en/sql-reference/functions-table.xhtml`](https://docs.snowflake.com/en/sql-reference/functions-table.xhtml)，以及用于获取仅过去一天活动的参数。

自然，我们会为每个控制项开发一个封装视图，并将其整合到单个主视图中，同时连接我们可能希望对其应用过滤器的参考数据。

```
CREATE OR REPLACE SECURE VIEW v_rt_snowflake_controls COPY GRANTS
AS
SELECT ac1.control_name,
ac1.control_object,
ac1.start_time,
ac1.role_name,
ac1.database_name,
ac1.schema_name,
ac1.user_name,
ac1.query_text,
ac1.query_id,
rd.monitor_group_name,
rd.monitor_control_name,
rd.monitor_parameter_name,
rd.monitor_parameter_value
FROM   MONITOR.monitor_owner.v_rt_snowflake_nist_ac1   ac1,
MONITOR.reference_owner.v_monitor_data          rd
WHERE  ac1.control_name          = rd.monitor_control_name
AND    rd.monitor_control_name   = 'SNOWFLAKE_NIST_AC1'
AND    rd.monitor_parameter_name = 'ACCOUNTADMIN'
AND    ac1.start_time           >= DATEADD ( 'minutes', rd.monitor_parameter_value, current_timestamp()::TIMESTAMP_NTZ );
```

这里只展示了一个源视图。所有其他视图应通过 `UNION ALL` 添加。同时，请注意对 `start_time` 的过滤，根据参考数据将结果限制为过去 60 分钟的数据。

检查视图 `v_rt_snowflake_controls` 是否包含内容：

```
SELECT * FROM v_rt_snowflake_controls;
```

### 外部监控工具

某些第三方工具需要直接访问 Snowflake Account Usage 视图才能运行。我们不应允许直接访问任何 Snowflake 对象，而应创建封装视图和自定义角色，将数据访问限制为实现每个目标所必需的最少对象。虽然这种方法可能让供应商感到不便，但我们绝不能损害账户安全，并且必须坚持要求供应商遵守我们的安全策略。有些供应商（如 Datadog）通过配置文件提供了自定义设置的途径。

一个用于特定监控目的的示例视图将包含所有源视图属性和一些自定义属性，可能如下所示。

```
CREATE OR REPLACE SECURE VIEW login_history COPY GRANTS
AS
SELECT lh.*,
current_account()||'.'||user_name        AS object_name,
'Login History Wrapper View'             AS source_name,
'snowflake.account_usage.login_history'  AS source_path
FROM   snowflake.account_usage.login_history lh;
```

检查视图 `login_history` 是否包含内容：

```
SELECT * FROM login_history;
```

请注意，这里去掉了 `v_` 前缀，因为我们希望以（几乎）原生格式向使用用户展示我们的视图，以便于集成。

我们必须为我们的视图授予角色相应的权限。

```
GRANT SELECT ON login_history TO ROLE IDENTIFIER ( $monitor_reader_role );
```

最后，将该角色授予一个用户，这部分由您自行完成。

#### 清理

最后，您可能需要移除所有对象。

```
USE ROLE sysadmin;
DROP DATABASE IDENTIFIER ( $monitor_database );
DROP WAREHOUSE IDENTIFIER ( $monitor_warehouse );
USE ROLE securityadmin;
DROP ROLE IDENTIFIER ( $monitor_reference_role  );
DROP ROLE IDENTIFIER ( $monitor_reader_role );
DROP ROLE IDENTIFIER ( $monitor_owner_role );
```

### 历史数据保留

我们可能需要保留账户中从创建之初到当前日期的所有操作的完整历史记录。虽然 Snowflake 保留了一年的不可变历史，但我们可能需要在信息过期之前定期将数据复制到本地表中。

在调用数据复制之前，应审查以下 `snowflake.account_usage` 视图列表，以确保范围和属性变更的完整性。建议在三月和九月进行数据复制，以避免年底变更冻结期。

*   `task_history`

*   `access_history`

*   `automatic_clustering_history`

*   `copy_history`

*   `database_storage_usage_history`

*   `data_transfer_history`

*   `load_history`

*   `login_history`

*   `materialized_view_refresh_history`

*   `metering_daily_history`

*   `metering_history`

*   `pipe_usage_history`

*   `query_history`

*   `replication_usage_history`

*   `search_optimization_history`

*   `serverless_task_history`

*   `sessions`

*   `stage_storage_usage_history`

*   `storage_usage`

*   `warehouse_events_history`

*   `warehouse_load_history`

*   `warehouse_metering_history`

### 总结

本章介绍了 Account Usage 存储，并构建了一个新的数据库及相关的模式以供后续使用。然后，您启用了对 Account Usage 存储的访问。

接下来，您开发了一个参考模式，其中包含存储我们账户级别设置的元数据，并将其进行了反范式化以便后续使用，展示了一个示例但可扩展的数据模型。

由于篇幅有限，无法提供完整的监控解决方案。为了把事情说清楚，已经显著超出了页面预算。这番努力是值得的。希望您认同这一点，并且能从中找到足够多让您感兴趣的内容。我在随附文件中包含了额外的代码，以帮助您理解。

现在，让我们将注意力转向数据摄取，在构建 Snowflake 数据云的旅程中，您将学习更多的技术。