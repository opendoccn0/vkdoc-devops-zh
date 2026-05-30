# 流和任务

从持续数据管道设置和摄取数据带来了一些新挑战：

-   如何识别新增和变更的数据？
-   在何处执行应用业务逻辑的转换最好？
-   如何编排加载流程并管理依赖关系？
-   如何确保在云端的可靠性？

这就是流和任务发挥作用的地方。它们是 Snowflake 的两个独立特性，但通常结合使用，下面你将了解到这一点。

## 使用流进行变更跟踪

假设你正在使用 `Snowpipe` 将数据加载到一个临时表中。现在，你想要跟踪该表上的变更，以便将这些增量变更合并到一个目标表中。

一个流对象会跟踪针对源表的任何 DML 操作（插入、更新和删除）。这个过程被称为变更数据捕获 (CDC)，它并非新技术，但随着时间的推移，其实现变得容易得多。使用 CDC 的主要优势之一是有助于简化数据移动。例如，如果你的源系统中有一个非常大的、包含数百万条记录的交易表，每天新增 1000 条交易记录，且历史记录从不更改，那么你肯定不希望每天重新加载整个表。对此表使用 CDC 可以让你只识别和提取那 1000 条记录。这使得整个流程更快、更高效。

在 Snowflake 中，当你创建一个流时，会发生几件事情。首先，一对隐藏列被添加到流中，它们开始存储变更跟踪元数据。同时，源表的快照被逻辑创建。此快照作为基线，以便可以识别数据上的所有后续变更。这个基线被称为 *偏移量*。你可以把它想象成一个书签，它存储了针对一系列变更的位置。该流还会创建一个变更表，该表存储两个时间点之间变更前后的记录。这个变更表镜像了源表的结构，并添加了一些非常有用的变更跟踪列。然后，你可以将处理流程指向这个变更表并处理已变更的数据。

多个查询可以*不*改变偏移量就查询流中的同一变更记录。请注意，仅当流记录在 DML 事务中被使用时，偏移量才会移动。一旦事务提交，偏移量就会向前移动，因此你无法再次读取同一条记录。

## 流元数据列

如前所述，创建变更表时，它会镜像源表结构，并向流添加一些元数据列。这些列旨在帮助你了解应用于源表的变更的性质，以便你能正确处理它们。表 2-3 展示了添加到流中的元数据列。

*表 2-3 流元数据列*

| 元数据列 | 描述 |
| --- | --- |
| `METADATA$ACTION` | 指示执行了哪种 DML 操作（`INSERT` 或 `DELETE`）。注意：更新实际上是先执行 `DELETE`，然后执行 `INSERT`。 |
| `METADATA$ISUPDATE` | 一个布尔值，指示记录是否是 `UPDATE` 操作的一部分。当值为 `TRUE` 时，你应该会看到一对记录，一条是 `DELETE`，一条是 `INSERT`。注意：流提供给你的是两个偏移位置之间的净变更。因此，如果一条记录在偏移量范围内被插入然后又更新，这将仅表示为包含最新值的新行。在这种情况下，此字段将为 `FALSE`。 |
| `METADATA$ROW_ID` | 该行的唯一 ID。这对于整个系统中的行级日志记录和可审计性非常有帮助。我建议捕获此 ID 并将其作为解决方案的一部分进行存储，以便你能准确跟踪数据在系统中的流向。 |

### 任务（Tasks）

在本章中，你已经了解到使用 `COPY INTO` 命令可以实现数据的批量加载，而 Snowpipe 则使数据能够近乎实时地摄取到 Snowflake 的临时表中。添加流（Streams）可以识别已变更的记录。

理论上，这使得数据可以直接从临时表中被消费。然而，更可能的情况是，你需要将传入的数据流与其他来源的数据进行连接，并执行转换，以便在将数据提供给最终用户*之前*使其具有意义。你可能需要按照特定顺序应用一系列步骤。你还会希望实现自动化，并能轻松安排这些步骤的执行。这正是任务（Tasks）发挥作用的地方。

任务执行单个 SQL 语句，使您能够将一系列任务和依赖关系串联起来，从而按需执行。

一种典型的模式是设置一个每 10 分钟运行一次的任务，该任务使用系统函数 `SYSTEM$STREAM_HAS_DATA('<stream_name>')` 检查流中是否有待处理的记录。如果流函数返回 `FALSE`，则表示没有需要处理的记录，任务将退出。如果流函数返回 `TRUE`，则表示有新的记录需要消费。在这种情况下，任务包含 SQL 逻辑，该逻辑在将变更合并到目标表之前，会应用转换或使用存储过程、用户定义函数。处理后的数据即可用于仪表盘、分析模型，或提供给运营系统。

由于你正在对数据执行 DML 语句，你需要从虚拟仓库中调用资源。因此，在创建任务时，你必须指定要使用的仓库。任务要求你只有一条父任务，称为根任务。根任务还必须关联一个调度计划。这可以是诸如 5 分钟这样的持续时间，也可以是一个 CRON 表达式。值得注意的是，仓库启动的前 60 秒会自动收费，因此将调度时间设置为低至 5 分钟将会产生大量的积分消耗。图 2-5 展示了一个用于填充数据仓库的简单任务链流程。

![img/515366_1_En_2_Fig5_HTML.png](img/515366_1_En_2_Fig5_HTML.png)

**图 2-5** 一个简单的任务链

然后，可以通过使用 `CREATE TASK...AFTER` 并指定前置任务的名称，将子任务链接在一起执行。以下代码显示了语法：

```
CREATE [ OR REPLACE ] TASK [ IF NOT EXISTS ] 
WAREHOUSE = <warehouse_name>
[ SCHEDULE = '{ <num> MINUTE | USING CRON <cron_expr> }' ]
[ ALLOW_OVERLAPPING_EXECUTION = TRUE | FALSE ]
[ <session_parameter> = <value> [ , <session_parameter> = <value> ... ] ]
[ USER_TASK_TIMEOUT_MS = <num> ]
[ COPY GRANTS ]
[ COMMENT = '<string_literal>' ]
[ AFTER <parent_task_name> ]
[ WHEN <boolean_expr> ]
AS
<sql>
```

所有参数的详细信息可以在 Snowflake 官方文档中找到。

## 综合运用

那么，现在我们通过一个实际示例将所有内容结合起来。你可以选择将其作为参考，或者使用脚本跟着操作。我推荐后者，因为它将有助于巩固你的理解。

## 示例场景

图 2-6 说明了你将构建的内容。在此示例中，你的目标很简单，就是保持目标表与源系统同步。此示例使用了外部暂存区、用于在外部暂存区和 Snowflake 之间卸载和加载数据的 `COPY INTO` 命令，以及流和任务。

![img/515366_1_En_2_Fig6_HTML.png](img/515366_1_En_2_Fig6_HTML.png)

**图 2-6** 实际示例的高层示意图

> **注意**
>
> 在此示例中，你将使用基于 Amazon S3 的外部暂存区。我将介绍如何设置 S3 存储桶并允许公共访问，但不会深入 S3 的具体细节，因为这超出了本书的范围。如果你在此步骤中需要额外帮助，请参考 AWS 在线技术文档，或使用内部暂存区。

## 步骤

在接下来的步骤中，你将使用 AWS 控制台创建一个 Amazon S3 存储桶，并配置安全设置，允许 Snowflake 访问该存储桶内的数据（使用外部暂存区）。然后，你将一些数据从 Snowflake 示例数据库卸载到你新建的 S3 存储桶。卸载的数据将用于模拟数据加载到 Snowflake，使你能够使用流和任务来协调 Snowflake 表之间的高效数据移动。

![img/515366_1_En_2_Fig7_HTML.png](img/515366_1_En_2_Fig7_HTML.png)

**图 2-7**

1.  创建一个新的 Amazon S3 存储桶作为你的外部暂存区，用于存储数据。登录 AWS 控制台，进入 AWS S3 仪表板，然后选择图 2-7 中所示的 **创建存储桶** 选项。

![img/515366_1_En_2_Fig8_HTML.png](img/515366_1_En_2_Fig8_HTML.png)

**图 2-8**

2.  为你的存储桶提供一个名称并选择一个区域（图 2-8）。

![img/515366_1_En_2_Fig9_HTML.png](img/515366_1_En_2_Fig9_HTML.png)

**图 2-9**

3.  AWS 默认会阻止对你新建的 S3 存储桶的所有公共访问。取消选中 **阻止全部公共访问** 复选框，并勾选页面底部的复选框，以确认你了解即将进行的操作所带来的影响（图 2-9）。请注意，在商业环境中你**绝不能**这样做，但由于这只是一个使用示例数据的测试，我们将允许对你的存储桶进行全部公共访问。我将在第 4 章中介绍如何最佳地管理安全性和访问控制。

![img/515366_1_En_2_Fig10_HTML.png](img/515366_1_En_2_Fig10_HTML.png)

**图 2-10**

4.  在你的 S3 存储桶中创建一个文件夹来存储数据。为你的文件夹命名，然后点击 **创建文件夹**（图 2-10）。

![img/515366_1_En_2_Fig11_HTML.png](img/515366_1_En_2_Fig11_HTML.png)

**图 2-11**

5.  你的 S3 仪表板视图现在应类似于图 2-11。

![img/515366_1_En_2_Fig12_HTML.png](img/515366_1_En_2_Fig12_HTML.png)

**图 2-12**

6.  现在你需要生成 Snowflake 访问 S3 存储桶所需的访问密钥。在 AWS 控制台中，转到身份与访问管理（IAM）部分（图 2-12）。

![](img/515366_1_En_2_Fig13_HTML.png)

**图 2-13**

7.  从主窗口中选择 **访问密钥**，然后点击 **创建新访问密钥**（图 2-13）。

![](img/515366_1_En_2_Fig14_HTML.png)

**图 2-14**

8.  点击 **显示访问密钥**，并记下 **密钥 ID** 和 **秘密访问密钥**。务必安全保管这些信息，不要与任何人分享（图 2-14）。

9.  现在转到 Snowflake，创建一个新的数据库以及所需的模式和表。

![](img/515366_1_En_2_Fig15_HTML.png)

**图 2-15**

10. 创建一个指向你的 S3 存储桶的外部暂存区。你可以通过 UI 来完成此操作：选择新创建的 `BUILDING_SS` 数据库，选择 **暂存区**，然后选择 **创建** 按钮。在下一个屏幕中，选择 **现有 Amazon S3 位置**（图 2-15）。然后填写所需的详细信息。

```sql
--创建数据库
CREATE OR REPLACE DATABASE BUILDING_SS;
--切换上下文
USE DATABASE BUILDING_SS;
--创建模式
CREATE SCHEMA STG;
CREATE SCHEMA CDC;
CREATE SCHEMA TGT;
--创建序列
CREATE OR REPLACE SEQUENCE SEQ_01
START = 1
INCREMENT = 1;
--创建临时表
CREATE OR REPLACE TABLE STG.CUSTOMER
(C_CUSTKEY NUMBER(38,0),
C_NAME VARCHAR(25),
C_PHONE VARCHAR(15));
CREATE OR REPLACE TABLE TGT.CUSTOMER
(C_CUSTSK int default SEQ_01.nextval,
C_CUSTKEY NUMBER(38,0),
C_NAME VARCHAR(25),
C_PHONE VARCHAR(15),
DATE_UPDATED TIMESTAMP DEFAULT CURRENT_TIMESTAMP());
```

11. 或者，你也可以使用 SQL 创建暂存区，如下所示：

1.  授予对阶段的权限并检查其是否存在。请注意，在上一步创建了`STAGE`后，在运行这些语句之前，您可能需要通过打开新的查询窗口来创建一个新会话。

```sql
CREATE STAGE "BUILDING_SS"."PUBLIC".S3_STAGE URL = s3://building-solutions-with-snowflake' CREDENTIALS = (AWS_KEY_ID = '**********' AWS_SECRET_KEY = '****************************************');
```

![](img/515366_1_En_2_Fig16_HTML.png)

图 2-16.

1.  您应该会看到类似于图 2-16 的结果。

```sql
--授予阶段权限
GRANT USAGE ON STAGE S3_STAGE TO SYSADMIN;
--显示阶段
SHOW STAGES;
```

1.  接下来，您将把一些数据（准确说是 150k 条记录）从 Snowflake 的`SNOWFLAKE_SAMPLE_DATA`数据库卸载到 S3。以下命令会将所有数据卸载到您的 S3 存储桶中的四个文件中。请注意，您使用了`HEADER`参数来确保每个文件都包含一个标题行。

![](img/515366_1_En_2_Fig17_HTML.png)

图 2-17.

1.  刷新 S3 管理控制台，您应该会看到类似于图 2-17 的内容。

```sql
--将数据卸载到 S3 外部阶段
COPY INTO @S3_STAGE/Customer FROM "SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."CUSTOMER"
HEADER=TRUE;
```

1.  将数据从 S3 复制到您的临时表中。正如您将在 S3 存储桶中看到的，数据默认会自动压缩为 GZIP 格式。请注意`FROM`语句，您在其中通过列位置指定了您感兴趣的字段。您还应用了某些文件格式参数来告诉 Snowflake 如何解释该文件。

1.  将所有数据从临时表插入到目标表。这将为表填充数据，以确保在您开始跟踪更改之前所有数据都已同步。

```sql
--复制到表中
COPY INTO STG.CUSTOMER (C_CUSTKEY, C_NAME, C_PHONE)
FROM (SELECT $1, $2, $5 FROM @S3_STAGE/)
FILE_FORMAT=(TYPE = 'CSV' FIELD_DELIMITER = ',' SKIP_HEADER = 1 COMPRESSION = 'GZIP');
--确认临时表中有 150k 条记录
SELECT COUNT(*)
FROM STG.CUSTOMER;
```

```sql
--填充表
INSERT INTO TGT.CUSTOMER (C_CUSTKEY, C_NAME, C_PHONE)
SELECT C_CUSTKEY,
C_NAME,
C_PHONE
FROM STG.CUSTOMER;
```

1.  针对您的临时表创建一个流，以跟踪后续更改。

1.  检查流是否已创建。同样，此处您可能需要打开一个新的工作簿来查看结果（图 2-18）。

```sql
--创建流
CREATE OR REPLACE STREAM CDC.CUSTOMER
ON TABLE STG.CUSTOMER;
```

![](img/515366_1_En_2_Fig18_HTML.png)

图 2-18.

```sql
--显示流
SHOW STREAMS;
```

1.  检查更改表并注意三个元数据列（图 2-19）。

![](img/515366_1_En_2_Fig19_HTML.png)

图 2-19.

```sql
--检查更改表中的元数据列
SELECT *
FROM CDC.CUSTOMER;
```

1.  现在，假设您有一个将更改写入临时表的进程。为简单起见，您将针对临时表执行一系列 DML 语句来模拟源系统的更改。首先，让我们对一条记录执行更新操作。

1.  现在您可以查询更改表，会看到您有两条记录，一条是 `DELETE`，一条是 `INSERT`，并且`METEADATA$ISUPDATE = TRUE`（图 2-20）。

```sql
UPDATE STG.CUSTOMER
SET C_PHONE = '999'
WHERE C_CUSTKEY = 105002;
```

![](img/515366_1_En_2_Fig20_HTML.png)

图 2-20.

```sql
SELECT * FROM CDC.CUSTOMER;
```

1.  您还可以调用以下函数来检查流中是否有等待处理的记录。该系统函数返回一个布尔值；如果为`True`，则表示有待处理的数据。在决定将更改合并到目标表时，您将将此函数用作条件语句的一部分。

1.  接下来，您创建一个任务，将这些更改（捕获在流中）合并到目标表中（图 2-21）。

```sql
SELECT SYSTEM$STREAM_HAS_DATA('CDC.CUSTOMER')
```

![](img/515366_1_En_2_Fig21_HTML.png)

图 2-21.

```
CREATE OR REPLACE TASK CDC.MERGE_CUSTOMER
WAREHOUSE = COMPUTE_WH --您必须指定要使用的仓库
SCHEDULE = '5 minute'
WHEN
SYSTEM$STREAM_HAS_DATA('CDC.CUSTOMER')
AS
MERGE INTO TGT.CUSTOMER TGT
USING CDC.CUSTOMER CDC
ON TGT.C_CUSTKEY = CDC.C_CUSTKEY
WHEN MATCHED AND METADATA$ACTION = 'INSERT' AND METADATA$ISUPDATE = 'TRUE'
THEN UPDATE SET TGT.C_NAME = CDC.C_NAME, TGT.C_PHONE = CDC.C_PHONE
WHEN NOT MATCHED AND METADATA$ACTION = 'INSERT' AND METADATA$ISUPDATE = 'FALSE' THEN
INSERT (C_CUSTKEY, C_NAME, C_PHONE) VALUES (C_CUSTKEY, C_NAME, C_PHONE)
WHEN MATCHED AND METADATA$ACTION = 'DELETE' AND METADATA$ISUPDATE = 'FALSE' THEN
DELETE;
--默认情况下，任务以挂起模式设置
SHOW TASKS;
--确保 SYSADMIN 可以执行任务
USE ROLE accountadmin;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE SYSADMIN;
--您需要恢复任务才能启用它
ALTER TASK CDC.MERGE_CUSTOMER RESUME;
```

1.  使用`TASK_HISTORY`表函数来监控任务状态。

1.  一旦您的任务执行完毕，检查目标表以确保记录已成功更新。

```
SHOW TASKS;
SELECT * FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(TASK_NAME=>'MERGE_CUSTOMER'));
```

1.  现在，向临时表中插入一条新记录。

```
SELECT *
FROM TGT.CUSTOMER
WHERE C_CUSTKEY = 105002;
```

1.  然后再次确认更改已处理到目标表中。

```
INSERT INTO STG.CUSTOMER (C_CUSTKEY, C_NAME, C_PHONE)
SELECT 99999999, 'JOE BLOGGS', '1234-5678';
```

1.  删除一条记录并检查目标表中的结果。这次您不应该在目标表中看到这条记录。

```
SELECT * FROM TGT.CUSTOMER
WHERE C_CUSTKEY = 99999999;
```

1.  测试到此结束，如果您愿意，可以删除数据库并挂起仓库。

```
DELETE FROM STG.CUSTOMER WHERE C_CUSTKEY = 99999999;
```

```
DROP DATABASE BUILDING_SS;
ALTER WAREHOUSE COMPUTE_WH SUSPEND;
```