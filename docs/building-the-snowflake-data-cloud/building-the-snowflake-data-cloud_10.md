# 9. 数据展示

本章紧接第 8 章，我们在第 8 章中构建了示例数据管道。现在，在构建组件以实现数据驱动的动态验证之前，我将先介绍推理和逻辑，然后确定如何丰富数据。接着，我们将深入探讨数据脱敏、行级安全和对象标签。

第 2 章的核心理念是支撑本书所有内容的基础。再制造一个数据孤岛毫无意义，但我们没有篇幅在本章中涵盖所有内容，因此一些相关主题将推迟到后续章节讨论。

图 9-1 解读起来可能有些困难，但它展示了验证、丰富和展示组件的参考架构。

![图 9-1](img/521073_1_En_9_Fig1_HTML.png)

概念性数据流

我在示意图中引用了多个模式，以强化按安全性和最佳实践隔离数据的理念。然而，我开发所有内容时都使用了 `SYSADMIN` 角色，这并不推荐。将职责分离到合适的角色这一工作，我留给您自己完成。



### 参考数据

我们所说的*参考数据*是指什么？为什么需要它？如何获取？参考数据究竟是什么？

参考数据包含业界普遍接受的标准定义。国家名称和货币代码就是参考数据的例子。它们通常是静态维度，尽管偶尔我们也会看到新国家的诞生或新货币的采用。

我们可能认为组织内存在单一的"黄金来源"或"记录系统"，但事实上，许多应用程序都维护着各自的本地参考数据，只有少数应用程序会创建（或"主控"）供其他部门使用的参考数据。主控参考数据意味着该应用程序是特定业务领域中（期望中的）唯一的权威参考数据创建源。但很少有组织有远见地将主控参考数据集中到像 Snowflake 这样的单一来源，再分发给所有消费者。

外部来源的参考数据和内部业务导向的参考数据之间存在区别。对于外部来源的参考数据，我们应引用公认的数据源，例如国际标准化组织网站 [`www.iso.org/home.xhtml`](http://www.iso.org/home.xhtml)。相比之下，内部业务导向的参考数据可能由组织内不同部门主控，例如财务部门主控其会计科目表，或风险部门主控数据安全分类。

无论参考数据来自何处，出于多种原因，我们都必须拥有最新的版本（SCD1）和历史版本（SCD2）。

*   利用第 3 章描述的 Snowflake 内置功能。我们手边就有简单的数据分发能力。
*   我们还必须确保接收到 Snowflake 的数据符合参考数据要求，并对不合格的记录进行标记——但不能排除它们。
*   当需要记录增强时，我们依赖准确的参考数据来提升客户报表体验。

如果没有统一的参考数据，我们必然会遇到数据不匹配的问题。我们还会发现人们在其本地系统中手动调整以修正数据，却从未将修正反馈给黄金来源。这种低质量数据问题的恶性循环会不断重复。

手动修正数据的方法劳动密集、成本高昂且容易出错，因为人难免犯错。我们的目标始终应是尽可能简化、自动化并消除手工作坊式的操作。公司需要最聪明、最智慧的人才增加真正的价值，而不是被无休止的管理工作和数据修正所束缚。

在解释了参考数据的定义、原因和用途后，现在让我们来看所有组织中都能找到的实用案例。我假设你已经创建了参考模式及其对象，并加载了参考数据。

#### 验证

在最简单的层面上，我们将验证定义为对照参考数据进行核对以确保一致性。同样，验证也可以在数据集内部进行，例如，确保某个员工不是其自己的经理。

我们需要保持简单，但你可能想象得到，在软件开发过程中，复杂性总会伺机露头，而设计能够应用于多个数据流的通用流程绝非易事。

验证并不会阻止数据流经我们的数据管道。它们只是将记录和属性标记为未通过验证规则，这些规则可视为数据质量规则。随着时间的推移，我们汇总未通过所应用数据质量规则的记录数量，从而得出置信度分数以及常见或惯常违规者等指标。

图 9-2 说明了我们正在构建的内容。

![](img/521073_1_En_9_Fig2_HTML.png)

图 9-2

验证概览

数据落入我们的 SCD2 表，该表上已声明一个流用于检测数据到达，从而触发任务开始执行包装存储过程。我们期望通过 JavaScript 存储过程应用多个验证例程，每个例程都实现一个业务规则，并通过一个包装存储过程来应用，其中每个例程串行运行。数据质量异常会被保存到一个表中，并在其上方设置一个视图，以便数据可以提取并反馈回源头。当然，我们无法规定数据质量异常的传播方式，但请记住不允许在我们的系统中进行修正这一核心原则。每个组织需要自行确定其反馈模式。

在我们的示例中，我们对一些规则进行了硬编码，但稍后你将看到如何动态生成规则。

我们复用了第 8 章的代码。假设我们的存储集成以及相关依赖对象（包括填充 `scd2_content_test` 的 `task_load_test_data` 任务）都已配置完成。

首先，让我们建立基线。

```
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
CREATE OR REPLACE STAGE TEST.public.test_stage
STORAGE_INTEGRATION = test_integration
DIRECTORY           = ( ENABLE = TRUE AUTO_REFRESH = TRUE )
ENCRYPTION          = ( TYPE = 'SNOWFLAKE_SSE' )
URL                 = 's3://btsdc-test-bucket/'
FILE_FORMAT         = TEST.public.test_pipe_format;
CREATE OR REPLACE STREAM strm_test_stage ON STAGE TEST.public.test_stage;
CREATE OR REPLACE VIEW v_strm_test_stage COPY GRANTS
AS
SELECT '@TEST.public.test_stage/'||relative_path                              AS path_to_file,
SUBSTR ( relative_path, 1, REGEXP_INSTR ( relative_path, '_20' ) - 1 ) AS table_name,
size,
last_modified,
metadata$action
FROM   strm_test_stage;
ALTER STAGE TEST.public.test_stage REFRESH;
CREATE OR REPLACE TABLE stg_content_test
(
id            NUMBER,
content       VARCHAR(30),
last_updated  TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
CREATE OR REPLACE TABLE scd1_content_test
(
id            NUMBER,
content       VARCHAR(30),
last_updated  TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
CREATE OR REPLACE STREAM strm_scd1_content_test ON TABLE scd1_content_test;
CREATE OR REPLACE TABLE scd2_content_test
(
id            NUMBER,
content       VARCHAR(30),
valid_from    TIMESTAMP_NTZ,
valid_to      TIMESTAMP_NTZ,
current_flag  VARCHAR(1),
decision      VARCHAR(100)
);
```

我假设 JavaScript `sp_stg_to_scd1` 和 `sp_load_test_data` 存储过程、`v_content_test` 视图以及 `task_load_test_data` 任务均已存在，并且 `task_load_test_data` 任务处于挂起状态。



##### 将测试文件上传到 S3

创建一个目标表来存储由我们的验证例程生成的数据质量异常。

```sql
CREATE OR REPLACE TABLE data_quality_exception
(
data_quality_exception_id       NUMBER        NOT NULL,
validation_routine              VARCHAR(255)  NOT NULL,
data_quality_exception_code_id  NUMBER        NOT NULL,
source_object_name              VARCHAR(255)  NOT NULL,
source_attribute_name           VARCHAR(255)  NOT NULL,
source_record_pk_info           VARCHAR(255)  NOT NULL,
insert_timestamp                TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
```

创建一个包含异常代码列表的本地引用表。即使 Snowflake 不强制实施参照完整性约束，我们通常还是会创建参照完整性。

```sql
CREATE OR REPLACE TABLE data_quality_exception_code
(
data_quality_exception_code_id          NUMBER        NOT NULL,
data_quality_exception_code_name        VARCHAR(255)  NOT NULL,
data_quality_exception_code_description VARCHAR(255)  NOT NULL,
insert_timestamp                        TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
```

创建序列以唯一标识记录。

```sql
CREATE OR REPLACE SEQUENCE seq_data_quality_exception_id      START WITH 10000;
CREATE OR REPLACE SEQUENCE seq_data_quality_exception_code_id START WITH 10000;
```

创建一个 `data_quality_exception_code` 记录。

```sql
INSERT INTO data_quality_exception_code  VALUES (seq_data_quality_exception_code_id.NEXTVAL, 'ATTRIBUTE_IS_NULL', 'Attribute is declared as NOT NULL but NULL value found', current_timestamp());
```

创建一个简单的验证存储过程 `sp_is_attribute_null`，注意其中嵌入了 `current_flag` 以选择最新的记录。

```sql
CREATE OR REPLACE PROCEDURE sp_is_attribute_null( P_ROUTINE          STRING,
P_DQ_EXEP_CODE     STRING,
P_SOURCE_OBJECT    STRING,
P_SOURCE_ATTRIBUTE STRING,
P_SOURCE_PK_INFO   STRING ) RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt  = "";
var stmt      = "";
var result    = "";
sql_stmt  = "INSERT INTO data_quality_exception ( data_quality_exception_id, validation_routine, data_quality_exception_code_id, source_object_name, source_attribute_name, source_record_pk_info, insert_timestamp )\n"
sql_stmt += "SELECT seq_data_quality_exception_id.NEXTVAL,\n"
sql_stmt += "       :1,\n"
sql_stmt += "       ( SELECT data_quality_exception_code_id FROM data_quality_exception_code WHERE data_quality_exception_code_name = :2 ),\n"
sql_stmt += "       :3,\n"
sql_stmt += "       :4,\n"
sql_stmt += "       :5,\n"
sql_stmt += "       current_timestamp()::TIMESTAMP_NTZ\n"
sql_stmt += "FROM   " + P_SOURCE_OBJECT    + "\n"
sql_stmt += "WHERE  " + P_SOURCE_ATTRIBUTE + " IS NULL\n"
sql_stmt += "AND    current_flag = 'Y';\n\n";
stmt = snowflake.createStatement ({ sqlText:sql_stmt, binds:[P_ROUTINE, P_DQ_EXEP_CODE, P_SOURCE_OBJECT, P_SOURCE_ATTRIBUTE, P_SOURCE_PK_INFO] });
try
{
result = stmt.execute();
result = "Number of rows found: " + stmt.getNumRowsAffected();
}
catch { result = sql_stmt; }
return result;
$$;
```

考虑到我们尚未向表中加载任何数据，运行一个测试。结果应为 `'Number of rows found: 0'`。

```sql
CALL sp_is_attribute_null ( 'Test',
'ATTRIBUTE_IS_NULL',
'scd2_content_test',
'content',
'id');
```

我们现在应该测试所有可能的情况，因此向 `scd2_content_test` 加载数据，然后将 `content` 属性更新为 `NULL`。重新运行测试工具。如果我们正确设置了测试，可以预期在 `data_quality_exception` 中会有记录。

```sql
SELECT * FROM data_quality_exception;
```

在重新运行测试之前，我们必须从 `data_quality_exception` 中删除先前的记录。始终在重新测试之前重置基线，并有条不紊地工作。软件开发没有捷径。学习的部分目的是以逻辑、一致、可重复的方式处理问题。在开发持续集成框架时，我们需要这种纪律。而且，对于好奇的人来说，这些重复步骤以后可以作为插件式测试用例使用。

```sql
TRUNCATE TABLE data_quality_exception;
```

当确认验证例程按预期工作后，我们可以创建一个新的存储过程 `sp_validate_test_data` 来封装验证过程。注意，这里有两个调用。你可能希望添加控制逻辑，以确保在发生失败时正确返回第一个存储过程的执行结果。

```sql
CREATE OR REPLACE PROCEDURE sp_validate_test_data() RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var stmt      = "";
var result    = "";
stmt = snowflake.createStatement ({ sqlText: "CALL sp_is_attribute_null(?,?,?,?,?);",
binds:['Test', 'ATTRIBUTE_IS_NULL', 'scd2_content_test', 'id', 'id'] });
try
{
result = stmt.execute();
result = "SUCCESS";
}
catch { result = sql_stmt; }
stmt = snowflake.createStatement ({ sqlText: "CALL sp_is_attribute_null(?,?,?,?,?);",
binds:['Test', 'ATTRIBUTE_IS_NULL', 'scd2_content_test', 'content', 'id'] });
try
{
result = stmt.execute();
result = "SUCCESS";
}
catch { result = sql_stmt; }
return result;
$$;
```

并测试我们的封装过程。

```sql
CALL sp_validate_test_data();
```

记得授予 `sysadmin` 执行任务的权限。

```sql
USE ROLE accountadmin;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE sysadmin;
```

现在，创建一个由 `strm_scd2_content_test` 中新数据的存在触发的任务，并使用我们新的存储过程 `sp_validate_test_data`。

```sql
USE ROLE sysadmin;
```

在表 `strm_scd2_content_test` 上创建一个流。我们用它来触发验证封装任务。

```sql
CREATE OR REPLACE STREAM strm_scd2_content_test ON TABLE scd2_content_test;
```

创建一个新任务来运行验证。

```sql
CREATE OR REPLACE TASK task_validate_test_data
WAREHOUSE = COMPUTE_WH
SCHEDULE  = '1 minute'
WHEN system$stream_has_data ( 'strm_scd2_content_test' )
AS
CALL sp_validate_test_data();
```

设置任务以运行。

```sql
ALTER TASK task_validate_test_data RESUME;
```

检查任务状态。

```sql
SHOW tasks;
```

识别下一个计划运行时间。

```sql
SELECT timestampdiff ( second, current_timestamp, scheduled_time ) as next_run,
scheduled_time,
current_timestamp,
name,
state
FROM   TABLE ( information_schema.task_history())
WHERE  state = 'SCHEDULED'
ORDER BY completed_time DESC;
```

至此，你应该能够熟练掌握测试数据管道的流程：重置测试案例基线、从 S3 加载文件、将数据摄取到 SCD2 表，以及运行验证。测试完成后，挂起任务。

```sql
ALTER TASK task_load_test_data SUSPEND;
```

尽管这里提供了一个简单的示例，但应考虑更复杂的验证。示例包括：对参考数据进行查找以确保属性与已知的、经过批准的值匹配，以及内部数据一致性检查（例如确保员工不是其自身的经理）。可能性几乎是无限的。我们的数据验证越完整，效果就越好。

在学习了如何识别和记录数据质量异常的示例之后，让我们把注意力转向数据丰富。



#### 数据质量异常

运行验证例程后，数据质量异常的出现会生成可用于多种目的的指标。我们可以确定源系统中数据的质量，提供数据质量随时间改善的度量标准，并让数据消费者对我们数据的准确性充满信心。

一旦生成了数据质量异常，我们就必须决定如何处理这些数据。大多数组织没有明确定义的反馈路线到数据源。尽管如此，数据质量异常的产生暴露了所提供数据中的差距或问题。根据此前的讨论，你知道在数据仓库中进行修正是不可取的做法。

理想情况下，我们应该自动将数据反馈回源进行修正，从而形成一个良性循环，使数据质量异常的数量随着时间的推移减少到接近于零。应该设定一个初始目标，以减少在提交和验证周期之间修正数据所需的时间。

识别数据质量异常的方法包括：提供数据库视图和相关报告界面、自动发送电子邮件通知，以及定期将数据提取到共享目录中的平面文件。你也可以选择自己偏好的方法。

我不打算为我们的数据仓库建议一种管理、接受或清除数据质量异常的方法。具体的运营管理留待你自己决定。

### 数据丰富化

数据丰富化是一个过程，我们通过向数据集添加属性，使数据更易于理解、更具业务导向性，并对最终消费者更有用。这里我们关注的是数据本身，而不是元数据定义——元数据定义将在本章后面通过对象标记进行讨论。图 9-3 在我们的数据管道中引入了丰富化视图。

![](img/521073_1_En_9_Fig3_HTML.png)

图 9-3

丰富化概览

通常，我们的业务同事对交付给他们的工件期望表述不清，并带有各种假设。作为软件开发人员，我们必须始终考虑工作的业务成果。我们所做的每一件事都有成本，并且应该（尽管并非总是如此）带来切实的业务收益。

一个关于数据丰富化的实际示例是，将 ISO 国家代码从三个字母的字母代码（例如 `USA`）扩展为完整的国家名称（例如 `United States of America`），以及用户需要的或我们主动认为他们会觉得有用的任何其他属性。更多信息，请参阅 [`https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes`](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes)。

这种方法并没有什么特别高明之处。每个报表数据集都需要关联参考数据。因此，我们不会深入探讨任何特定的设计模式或代码示例。相反，我们重申不使用 `INNER JOINs` 排除记录这一要点。我们更倾向于使用 `OUTER JOINs`，并为缺失属性提供默认值，以保留在整个数据生命周期中保留所有记录的原则。我们的运营支持团队有更重要的事情要做，而不是去追踪一条缺失的记录。

### 动态数据脱敏

在我们的数据集中，我们会发现各种各样的内容，其中一些内容因各种原因而高度敏感。我们可能还需要对生产数据进行脱敏，以便在较低环境（如用户验收测试或开发环境——这些环境禁止使用生产数据）中使用。虽然在 Snowflake 中克隆数据库（通常）很简单，但在生成开发环境时这样做可能会暴露数据。Snowflake 文档在 [`https://docs.snowflake.com/en/user-guide/security-column-ddm-intro.xhtml`](https://docs.snowflake.com/en/user-guide/security-column-ddm-intro.xhtml) 介绍了数据脱敏的主题。

数据脱敏也可以应用于外部表，但不能在创建时进行，只能在创建后通过修改进行，因为所需的元数据在创建之后才存在。对于取消脱敏策略的使用还有进一步的限制。请参阅 [`https://docs.snowflake.com/en/user-guide/security-column-intro.xhtml#label-security-column-intro-cond-cols`](https://docs.snowflake.com/en/user-guide/security-column-intro.xhtml%2523label-security-column-intro-cond-cols) 上的文档。

动态数据脱敏决定了用户可以看到什么，应被视为对属性值的水平过滤。换句话说，数据脱敏不会过滤查询返回的行，只会过滤显示的可见内容。

注意

请有选择地应用数据脱敏。过度实施会对性能产生影响。



#### 简单掩码

本节将通过实际操作演示来深入探讨如何实现数据掩码。首先，我们必须建立一个 `maskingadmin` 管理角色来管理我们的标签。

```
USE ROLE securityadmin;
CREATE OR REPLACE ROLE maskingadmin;
GRANT CREATE MASKING POLICY ON SCHEMA TEST.public TO ROLE maskingadmin;
```

授予使用架构的权限，以允许创建掩码策略。在此示例中，我们使用 `TEST` 数据库和 `PUBLIC` 架构。

```
GRANT USAGE ON DATABASE  TEST        TO ROLE maskingadmin;
GRANT USAGE ON WAREHOUSE compute_wh  TO ROLE maskingadmin;
GRANT USAGE ON SCHEMA    TEST.public TO ROLE maskingadmin;
```

将 `maskingadmin` 角色授予您的用户。

```
GRANT ROLE maskingadmin TO USER ;
```

因为 `APPLY MASKING` 是在账户级别设置的，所以我们必须使用 `ACCOUNTADMIN` 角色。

```
USE ROLE accountadmin;
GRANT APPLY MASKING POLICY ON ACCOUNT TO ROLE maskingadmin;
```

设置上下文。

```
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
```

创建 `masking_test` 表。

```
CREATE OR REPLACE TABLE masking_test
(
user_email        VARCHAR(30)  NOT NULL,
user_email_status VARCHAR(30)  NOT NULL
);
```

在 `masking_test` 表上创建流。

```
CREATE OR REPLACE STREAM strm_masking_test ON TABLE masking_test;
```

在 `masking_test` 表中创建两行数据。

```
INSERT INTO masking_test
VALUES
('user_1@masking_test.com', 'Public' ),
('user_2@masking_test.com', 'Private');
```

验证 `masking_test` 表中有两行数据。

```
SELECT * FROM masking_test;
```

基于 `masking_test` 表创建视图。

```
CREATE OR REPLACE VIEW TEST.public.v_masking_test
AS
SELECT * FROM masking_test;
```

授予 `maskingadmin` 角色对 `masking_test` 表和 `v_masking_test` 视图的权限。

```
GRANT SELECT ON masking_test      TO ROLE maskingadmin;
GRANT SELECT ON v_masking_test    TO ROLE maskingadmin;
GRANT SELECT ON strm_masking_test TO ROLE maskingadmin;
```

此时，不存在任何掩码策略。

```
SHOW masking policies;
SHOW masking policies IN ACCOUNT;
```

切换到 `maskingadmin` 角色并设置架构上下文。

```
USE ROLE      maskingadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    TEST.public;
```

验证我们可以在 `masking_test` 中看到未掩码的数据。

```
SELECT * FROM masking_test;
```

图 9-4 显示了预期的查询输出。

![](img/521073_1_En_9_Fig4_HTML.jpg)

**图 9-4**

未掩码的原始数据

仅当整个测试用例从头开始重新运行并且需要一些解释时，才需要此步骤。如果在将掩码策略应用于属性*之后*重新创建了表，则无法重新创建该掩码策略。此行为与预期不一致，接下来的几行代码提供了一种解决方法。

```
USE ROLE accountadmin;
DROP MASKING POLICY IF EXISTS dq_code_mask;
```

切换回 `maskingadmin` 角色。

```
USE ROLE maskingadmin;
```

创建掩码策略。

```
CREATE OR REPLACE MASKING POLICY dq_code_mask AS ( P_PARAM STRING ) RETURNS STRING ->
CASE
WHEN current_role() IN ('SYSADMIN') THEN P_PARAM
ELSE '*********'
END;
```

检查掩码策略是否已创建。

```
SHOW masking policies LIKE 'dq_code_mask';
```

将掩码策略应用于 `masking_test` 表上的一个属性。

```
ALTER TABLE TEST.public.masking_test
MODIFY COLUMN user_email SET MASKING POLICY dq_code_mask;
```

检查 `masking_test.user_email` 现在是否显示为 `'*********'`。

```
SELECT * FROM masking_test;
```

图 9-5 显示了预期的查询输出。

![](img/521073_1_En_9_Fig5_HTML.jpg)

**图 9-5**

已掩码的 `user_email`

这个简单的演示展示了向单个表添加掩码策略的效果。但对于我们的数据管道，我们还需要将掩码策略级联到管道中的其他对象。让我们看看在表之上创建视图时会发生什么。

```
SELECT * FROM v_masking_test;
```

结果集与图 9-5 相同。

现在测试流。

```
SELECT * FROM strm_masking_test;
```

图 9-6 显示了预期的查询输出。

![](img/521073_1_En_9_Fig6_HTML.png)

**图 9-6**

已掩码的流输出

对于视图和流，数据保持被掩码状态。

将角色切换为 `SYSADMIN`，并确认 `masking_test.user_email` 现在显示为未掩码状态。

```
USE ROLE sysadmin;
SELECT * FROM masking_test;
```

图 9-7 显示了预期的查询输出。

![](img/521073_1_En_9_Fig7_HTML.jpg)

**图 9-7**

未掩码的原始数据

将角色重置为 `maskingadmin`。

```
USE ROLE maskingadmin;
```

取消 `masking_test.user_email` 的掩码策略设置。

```
ALTER TABLE TEST.public.masking_test
MODIFY COLUMN user_email UNSET MASKING POLICY;
```

然后删除掩码策略。

```
DROP MASKING POLICY dq_code_mask;
```

#### 条件掩码

到目前为止，我们的测试用例使用用户的当前角色来决定是否应该掩码某个属性。一种更复杂的方法是扩展掩码策略以引用相关属性，如 [`docs.snowflake.com/en/user-guide/security-column-intro.xhtml#label-security-column-intro-cond-cols`](https://docs.snowflake.com/en/user-guide/security-column-intro.xhtml%2523label-security-column-intro-cond-cols) 所述。

简单来说，我们现在可以根据角色或属性值来应用数据掩码，并复用我们的测试用例。我们现在依赖属性 `user_email_status` 的值来决定掩码结果。

请注意，掩码策略原型已扩展为两个带数据类型的参数。

```
CREATE OR REPLACE MASKING POLICY dq_code_mask AS ( user_email VARCHAR, user_email_status VARCHAR ) RETURNS STRING ->
CASE
WHEN current_role() IN ('SYSADMIN') THEN user_email
WHEN user_email_status = 'Public'   THEN user_email
ELSE '*********'
END;
```

同样，为属性设置掩码策略的方式也已扩展。

```
ALTER TABLE TEST.public.masking_test
MODIFY COLUMN user_email
SET MASKING POLICY dq_code_mask
USING (user_email, user_email_status);
```

我们测试用例的其余部分与前面的相同。

```
SELECT * FROM masking_test;
```

图 9-8 显示了根据 `user_email_status` 应用掩码后的预期查询输出。

![](img/521073_1_En_9_Fig8_HTML.jpg)

**图 9-8**

条件数据掩码

```
SELECT * FROM v_masking_test;
```

结果集与图 9-8 相同。

现在测试流。

```
SELECT * FROM strm_masking_test;
```

图 9-9 显示了预期的查询输出。

![](img/521073_1_En_9_Fig9_HTML.png)

**图 9-9**

已掩码的流输出

对于视图和流，数据保持被掩码状态。

切换回 `sysadmin` 角色并重新测试。

```
USE ROLE sysadmin;
SELECT * FROM masking_test;
```

图 9-10 显示了预期的查询输出。

![](img/521073_1_En_9_Fig10_HTML.jpg)

**图 9-10**

未掩码的原始数据

清理步骤也保持不变。

```
USE ROLE maskingadmin;
ALTER TABLE TEST.public.masking_test
MODIFY COLUMN user_email UNSET MASKING POLICY;
DROP MASKING POLICY dq_code_mask;
```



#### 数据脱敏注意事项

通过一个简单的测试用例，可以轻松演示数据脱敏，但我们的职责是构建数据处理管道，必须考虑角色与数据脱敏如何交互。假设我们的网络安全同事制定了一项策略，规定：所有机密属性从摄入到 Snowflake 开始，经过所有内部处理，直到最终消费点（此时必须解除脱敏）都必须进行脱敏。换句话说，安全策略规定了 Snowflake 中持久化存储的特定属性必须应用数据脱敏，并且只能在离开 Snowflake 后才可见。

如果我们有一个单一角色来处理从数据摄入到数据消费的每一步，那么安全策略将很容易实现。一个单一角色加上一个单一的脱敏策略就足够了。但是，我们的数据存在于一个高度安全的环境中，在其整个生命周期中，有多个具有特定角色的操作者处理数据。我们有责任确保安全策略得到执行。图 9-11 阐述了一个现实场景，其中角色和交互对在数据通过管道传输时保持脱敏状态构成了挑战。让我们将角色分类如下。

![](img/521073_1_En_9_Fig11_HTML.png)

图 9-11 现实世界中的数据脱敏

-   **摄入**：将数据加载到暂存表的角色不得有权限读取应用表或展示视图。
-   **持久化**：将数据通过管道从暂存表移动到展示视图的角色不得有权限读取展示视图。
-   **消费**：将数据呈现给消费服务的角色不得有权限读取暂存表或应用表。

实施数据脱敏的挑战在于，需要何种上下文才能允许每个操作者在将数据保存到已应用脱敏策略的管道表中的同时，还能读取未脱敏的数据。答案在于仔细考虑脱敏策略声明，并且只包含允许返回明文所需的最小上下文。

脱敏策略是无关的，可以应用于任何属性。脱敏策略中包含的上下文决定了调用者能看到什么。因此，可以根据策略所处边界及其保护的对象，声明少量脱敏策略并普遍应用于我们的数据模型。

修改现有的脱敏策略是有代价的。重新定义后的脱敏策略必须重新测试，而应用测试过程既耗时又昂贵。

数据脱敏的另一个用途是混淆生产数据，使其内容适用于测试环境。如果混淆后的值是可接受的，并且没有移除必要的数据，那么数据脱敏策略可能会非常有效。

数据脱敏成功的关键是有选择地应用脱敏策略。每个 `SELECT` 语句都会调用应用于所选属性的脱敏策略，因此会产生额外的处理开销来取消脱敏或部分脱敏属性。建议仅对那些被确定为高度机密、高度受限或具有商业敏感性的属性进行脱敏。不要忘记使用真实场景进行测试以确保脱敏应用正确，然后使用生产级数据量进行负载测试。

#### 高级主题

外部令牌化是数据脱敏的一种扩展，可以在将数据加载到 Snowflake 之前对数据进行令牌化。由于令牌化依赖于第三方工具，我们在此不做进一步讨论。相反，请参考文档：[`https://docs.snowflake.com/en/user-guide/security-column-ext-token.xhtml`](https://docs.snowflake.com/en/user-guide/security-column-ext-token.xhtml)。

在我们的测试用例中，我们依赖 `current_role()` 来确定执行上下文，[`https://docs.snowflake.com/en/user-guide/security-column-advanced.xhtml#advanced-column-level-security-topics`](https://docs.snowflake.com/en/user-guide/security-column-advanced.xhtml%2523advanced-column-level-security-topics) 解释了可在脱敏策略中使用的更广泛的上下文函数。

### 行级安全性 (RLS)

数据脱敏决定了用户在显示的属性内容方面能看到什么，而行级安全性 (RLS) 则应用过滤器，根据角色确定实际返回的行。Snowflake 也称其为行访问策略。文档在 [`https://docs.snowflake.com/en/user-guide/security-row.xhtml`](https://docs.snowflake.com/en/user-guide/security-row.xhtml)。

从第 5 章可知，对象级权限是授予角色的，对于任何给定角色，如果我们拥有从对象 `SELECT` 的权限，那么我们就可以访问表中的所有数据。

相比之下，RLS 对对象内容应用过滤器，将返回的数据限制为仅与 RLS 定义匹配的那些行。图 9-12 说明了数据脱敏和 RLS 之间的方法差异。实际数据本身并非真正有趣。但对于好奇者而言，它源自不同材料的车床刀具切削速度。我们需要了解的是其效果。

![](img/521073_1_En_9_Fig12_HTML.png)

图 9-12 数据脱敏与行级安全性

在解释了 RLS 及其影响之后，让我们看一个简单的工作示例。首先，我们必须创建一个现有角色或授予其权限，为简单起见，我们复用 `maskingadmin`，因为 RLS 的功能与数据脱敏兼容。

```sql
USE ROLE accountadmin;
GRANT APPLY ROW ACCESS POLICY ON ACCOUNT TO ROLE maskingadmin;
```

之后我们依赖先前对 `maskingadmin` 的权限授予，并假定 `masking_test` 表已存在。

切换回 `sysadmin` 角色并创建一个行访问策略。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
CREATE OR REPLACE ROW ACCESS POLICY sysadmin_policy
AS ( user_email VARCHAR ) RETURNS BOOLEAN ->
'SYSADMIN' = current_role();
```

现在将行访问策略应用于 `masking_test.user_email`。

```sql
ALTER TABLE TEST.public.masking_test
ADD ROW ACCESS POLICY sysadmin_policy ON ( user_email );
```

您现在应该能看到行访问策略了。

```sql
SELECT *
FROM   TABLE ( information_schema.policy_references ( policy_name => 'sysadmin_policy' ));
```

检查您是否能看到预期的行。

```sql
SELECT * FROM masking_test;
```

切换角色并重新检查。您应该看不到任何返回的行，但应该没有错误，表示查询已运行，但行被过滤掉了。

```sql
USE ROLE      maskingadmin;
SELECT * FROM masking_test;
```

切换回来。

```sql
USE ROLE      sysadmin;
```

在删除行访问策略之前，我们必须将其从所有已分配的表上移除。

```sql
ALTER TABLE TEST.public.masking_test DROP ROW ACCESS POLICY sysadmin_policy;
DROP ROW ACCESS POLICY sysadmin_policy;
```

我们做了什么？我们创建了一个简单的行访问策略，该策略阻止对数据的访问，除非当前角色是 `SYSADMIN`，即使任何其他角色对该表具有 `SELECT` 权限。是的，这是一个简单的示例，用于说明如何使用行访问策略语句，同时也为将其扩展为更有用的模式提供了一个模板，如 [`https://docs.snowflake.com/en/user-guide/security-row-using.xhtml`](https://docs.snowflake.com/en/user-guide/security-row-using.xhtml) 所示。



### 对象标记

本节探讨了一个影响深远的复杂主题，需要进行解释说明。随着你逐渐意识到，我们的数据在系统间流转时必须受到保护。我展示了符合最佳实践的设计技巧和实现模式。

但到了某个阶段，我们需要一种通过对象和属性对数据进行分类的方法，使数据发现（相对）容易。我们可以通过外部工具（如 Collibra）实现数据发现，暴露数据模型和元数据。只要 Collibra 目录与 Snowflake 信息模式保持一致，这种方法就仍然有效。

实现数据发现的另一种方式是为每个对象和属性打上一个或多个标签。相关文档详见 [`https://docs.snowflake.com/en/user-guide/object-tagging.xhtml`](https://docs.snowflake.com/en/user-guide/object-tagging.xhtml)。

#### 标签唯一性

我们假设组织希望使用 Collibra 等外部工具来实现对象标记，并且必须应用一些通用规则以确保整个环境的一致性。

对象标签并非 Snowflake 独有的功能。然而，只有当标签在整个组织中（无论应用于何种位置和系统）都是唯一的，其价值才能得以体现。如果不强制执行唯一性，重复标签的可能性会导致数据被错误识别，并可能在不适当的情况下泄露。

强烈建议将标签的创建和维护集中到一个团队，其主要职责是维护唯一的组织标签分类法，即组织中所有标签的黄金来源。请注意在 Snowflake 外部管理标签时进行更改或重组所产生的影响。相同变更必须反映在我们的数据仓库中，并且必须保留数据沿袭。

注意：Snowflake 限制每个账户最多 10,000 个标签，并且单个标签允许的值的数量最多为 20 个。

#### 标签分类法

我们可能决定根据业务线、功能或能力来定义分类法，使用一个根节点，从该节点向下到叶节点的所有其他用途都以冒号分隔符表示。举例来说，让我们看一下隐私数据，该域有一小组标签，请注意，此处展示的标签仅供演示目的，源自 [`www.investopedia.com/terms/p/personally-identifiable-information-pii.asp`](http://www.investopedia.com/terms/p/personally-identifiable-information-pii.asp)。可随意重用，但请检查定义是否符合贵组织的需求。

我们的分类法从顶层的 PII（个人身份信息）开始，包含两个子类别：敏感属性和非敏感属性。对于这两个子类别中的每一个，我们选择几个标识符，完整列表更广泛，但我们只需要一个代表性样本。

对于敏感信息，我们使用全名和社会安全号码；对于非敏感信息，我们使用性别和出生日期。我们的分类法可能如下所示。使用下划线分隔字段。

*   PII
*   PII_S_FullName
*   PII_S_SSN
*   PII_N_Gender
*   PII_N_DoB

为了使标签简洁，我们可能使用缩写。自然地，当我们将其录入编目工具进行管理时，我们会使用短名称和完整描述以及 SCD2 历史记录。

#### 单标签值实现

确定了标签后，我们可以开始构建示例实现，为对象标记创建一个新角色：`tagadmin`。我们假设您熟悉以下代码。有关更多信息，请参阅 Snowflake 文档：[`https://docs.snowflake.com/en/user-guide/object-tagging.xhtml#object-tagging`](https://docs.snowflake.com/en/user-guide/object-tagging.xhtml%2523object-tagging)。

```
USE ROLE securityadmin;
CREATE OR REPLACE ROLE tagadmin;
GRANT USAGE ON DATABASE  TEST        TO ROLE tagadmin;
GRANT USAGE ON WAREHOUSE compute_wh  TO ROLE tagadmin;
GRANT USAGE ON SCHEMA    TEST.public TO ROLE tagadmin;
```

标签应用于某个模式。

```
GRANT CREATE TAG ON SCHEMA TEST.public TO ROLE tagadmin;
```

分配给您的用户。

```
GRANT ROLE tagadmin TO USER ;
```

授权 `tagadmin` 将标签应用于账户。

```
USE ROLE accountadmin;
GRANT APPLY TAG ON ACCOUNT TO ROLE tagadmin;
```

在尝试使用对象标签之前，我们必须设置上下文。

创建一个测试表并加载示例数据。

```
USE ROLE      sysadmin;
CREATE OR REPLACE TABLE pii_test
(
id                     NUMBER,
full_name              VARCHAR(255),
social_security_number VARCHAR(255),
gender                 VARCHAR(255),
date_of_birth          TIMESTAMP_NTZ
);
CREATE OR REPLACE SEQUENCE seq_pii_test_id      START WITH 10000;
INSERT INTO pii_test VALUES (seq_pii_test_id.NEXTVAL, 'John Doe', '12345678', 'Male', current_timestamp()), (seq_pii_test_id.NEXTVAL, 'Jane Doe', '23456789', 'Female', current_timestamp());
```

可用的授权选项文档见 [`https://docs.snowflake.com/en/user-guide/security-access-control-privileges.xhtml#tag-privileges`](https://docs.snowflake.com/en/user-guide/security-access-control-privileges.xhtml%2523tag-privileges)。

```
GRANT SELECT ON pii_test TO ROLE tagadmin;
```

切换到 `tagadmin` 角色，注意我们将对象创建和数据与标记分离开来。这是通过 RBAC 分离能力的另一个示例。

```
USE ROLE      tagadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
```

创建示例标签。文档位于 [`https://docs.snowflake.com/en/sql-reference/sql/create-tag.xhtml#create-tag`](https://docs.snowflake.com/en/sql-reference/sql/create-tag.xhtml%2523create-tag)。

```
CREATE OR REPLACE TAG PII            COMMENT = '个人身份信息';
CREATE OR REPLACE TAG PII_S_FullName COMMENT = '个人身份信息 -> 敏感 -> 全名';
CREATE OR REPLACE TAG PII_S_SSN      COMMENT = '个人身份信息 -> 敏感 -> 社会安全号码';
CREATE OR REPLACE TAG PII_N_Gender   COMMENT = '个人身份信息 -> 非敏感 -> 性别';
CREATE OR REPLACE TAG PII_N_DoB      COMMENT = '个人身份信息 -> 非敏感 -> 出生日期';
```

以下内容显示标签，注意上下文。

```
SHOW tags;
```

确保我们可以从 `pii_test` 检索数据。

```
SELECT * FROM pii_test;
```

声明标签后，我们现在可以将其分配给 `pii_test`。

```
ALTER TABLE pii_test SET TAG PII = '个人身份信息';
ALTER TABLE pii_test MODIFY COLUMN full_name              SET TAG PII_S_FullName = '个人身份信息 -> 敏感 -> 全名';
ALTER TABLE pii_test MODIFY COLUMN social_security_number SET TAG PII_S_SSN      = '个人身份信息 -> 敏感 -> 社会安全号码';
ALTER TABLE pii_test MODIFY COLUMN gender                 SET TAG PII_N_Gender   = '个人身份信息 -> 非敏感 -> 性别';
ALTER TABLE pii_test MODIFY COLUMN date_of_birth          SET TAG PII_N_DoB      = '个人身份信息 -> 非敏感 -> 出生日期';
```

获取与 `pii_test` 关联的标签。

```
SELECT *
FROM   TABLE ( TEST.information_schema.tag_references( 'pii_test', 'TABLE' ));
```



获取与 `full_name` 属性关联的标签。请注意，`TABLE` 标签是继承而来的。应用于某个对象的标签会自动应用于该对象的属性。

```
SELECT *
FROM   TABLE ( TEST.information_schema.tag_references( 'pii_test.full_name', 'COLUMN' ));
```

我们还可以获取每个标签关联的标识。

```
SELECT system$get_tag ( 'PII', 'pii_test', 'TABLE' );
SELECT system$get_tag ( 'PII_S_FullName', 'pii_test.full_name', 'COLUMN' );
```

对于一个命名表，我们还可以使用以下查询：

```
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'pii_test', 'TABLE' ));
```

##### 多值标签实现

我们也可以为一个标签分配多个值，但需注意每个标签最多只能有 20 个值的限制。请注意，在撰写本书时，此功能正处于公开预览阶段，详情请参阅文档 [`https://docs.snowflake.com/en/sql-reference/sql/alter-tag.xhtml#specifying-allowed-values`](https://docs.snowflake.com/en/sql-reference/sql/alter-tag.xhtml%2523specifying-allowed-values)。

```
ALTER TAG PII ADD ALLOWED_VALUES 'Personally Identifiable Information', 'PII Admin: pii@your_org.xyz';
```

以下查询显示标签的允许值：

```
SELECT system$get_tag_allowed_values ( 'TEST.public.PII' );
```

以下查询则取消这些允许值：

```
ALTER TAG PII UNSET ALLOWED_VALUES;
```

##### 标签识别

到目前为止，我们的工作主要集中在自下而上地构建对象标签功能。我们的用户对程序化构造不太感兴趣。他们需要一种方法，通过在我们的数据仓库中搜索和过滤所有可用标签，快速识别感兴趣的标签，然后选择并应用他们的标准来深入挖掘所需信息。而动态驱动表函数存在一些挑战。这些参数不接受在 SQL 查询中传递的属性。现在，让我们将注意力转向对象标签的自上而下的视图，为此，我们必须扩展我们的账户使用存储知识。

关于访问账户使用存储的详细信息，请参阅第 6 章。

为了满足用户识别可用标签的需求，请注意，标签和 `tag_references` 的延迟据报道为 2 小时，详见 [`https://docs.snowflake.com/en/sql-reference/account-usage.xhtml#account-usage-views`](https://docs.snowflake.com/en/sql-reference/account-usage.xhtml%2523account-usage-views)。运行以下查询：

```
SELECT *
FROM   snowflake.account_usage.tags
WHERE  deleted IS NULL
ORDER BY tag_id;
```

以下查询用于识别哪些对象已被标记：

```
SELECT *
FROM   snowflake.account_usage.tag_references
ORDER BY tag_name, domain, object_id;
```

利用这些查询，我们可以为最终用户创建一个视图。我将此作为练习留给您，以巩固您的知识。

##### 标签清理

以下是取消标签设置的方法：

```
ALTER TABLE pii_test UNSET TAG PII;
ALTER TABLE pii_test MODIFY COLUMN full_name            UNSET TAG PII_S_FullName;
ALTER TABLE pii_test MODIFY COLUMN social_security_number UNSET TAG PII_S_SSN;
ALTER TABLE pii_test MODIFY COLUMN gender               UNSET TAG PII_N_Gender;
ALTER TABLE pii_test MODIFY COLUMN date_of_birth          UNSET TAG PII_N_DoB;
```

以及删除标签的方法：

```
DROP TAG PII;
DROP TAG PII_S_FullName;
DROP TAG PII_S_SSN;
DROP TAG PII_N_Gender;
DROP TAG PII_N_DoB;
```

### 数据呈现

从我们的数据仓库输出数据是用户与之交互以选择数据集的关键环节，而报告工具则能交付业务价值。第 13 章 讨论了多种方案，但首先，需要提醒您注意。数据建模可能是一个容易引起争议的话题，需要谨慎处理。

我在此提供一些一般性评论，无意偏袒任何一方或激化争论。利用输出数据可能包括聚合、汇总和过滤，这些根据用例的不同，可能会对表示层设计产生影响。此外，我们不能忽视数据治理，因为正如您在第 12 章 中所见，控制访问权限并明确谁能看到什么是最重要的。

由于篇幅所限，我们不会描述或提出具体的输出数据模式，更深入的讨论请参阅第 13 章。

#### 数据质量异常

我们已经识别出数据质量异常，并且需要将这些异常传播回数据源。在 Snowflake 中，安全视图提供了一种按需从单个源提取数据的简单机制。我们预计，除了按 1:1 的比例为每个数据源提取生成一个响应文件之外，还需要提供一个用户界面，用于提供随时间变化的聚合或汇总指标及其趋势。

#### 基于标签的查询

对于自助服务用户来说，采用基于标签的查询更有前景。然而，粗心的用户可能会遇到高度的复杂性。虽然在技术上自动提供数据并不困难，但在多管辖区域组织中，不断变化的治理方面使得这种方法变得不可能，即使我们在多个维度上部署了全面的标签集，更不用说标签维护方面了。

我们设想，基于标签的查询是一种组织内部使用的工具，用于识别感兴趣的对象和属性。通过对象标签，主要用例包括隐私影响评估或数据主体访问请求。当然，您也可以确定您自己的用例，此处建议的用例并不视为排他性的。

#### 清理

除了用于删除测试代码的清理脚本外，我们还应注意定期删除上传到内部阶段的冗余文件，因为每个文件都会产生存储成本。

```
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
DROP TASK     task_load_test_data;
DROP DATABASE test;
USE ROLE      accountadmin;
DROP STORAGE INTEGRATION test_integration;
REVOKE EXECUTE TASK ON ACCOUNT FROM ROLE sysadmin;
```

### 总结

本章介绍了参考数据及其在验证数据质量中的重要性。然后，我解释了如何通过提供一种验证来扩展数据管道，该验证展示了我们如何实现参数驱动的存储过程，使其在所有表和视图中具有通用性和可重用性。

我们的讨论转向了处理验证例程生成的数据质量异常，以及通过连接参考数据来丰富我们的数据。

动态数据掩码被证明是一个有趣且出人意料地复杂的话题。本章提供了深入的见解、一个测试案例，以及进一步研究和自学的基础。

接着，我们研究了行级安全性，并在转向对象标签之前，对 RLS 进行了动手实践检验。这个不断发展的、激发系统设计的主题，使得用户无需编程知识即可与标签进行交互。

完成本章的学习，我个人觉得非常有趣。我学到了很多，包括大多数主题都在发展之中，有些功能尚未正式发布。最好的建议是，在准备构建功能和进行相应重构时，结合文档来评估每一部分内容。

在将数据管道扩展到端到端交付之后，让我们看看结构化数据、半结构化数据和非结构化数据。



