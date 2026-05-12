# 时间旅行

时间旅行允许你在定义的时间窗口内，使用 SQL 查询某个时间点的数据。这有点像将数据库的时间往回拨，让你能够查看数据在某个特定时间点的精确状态。

与 Snowflake 提供的许多功能一样，你无需在后台做任何操作来维护这些数据副本。作为用户，你只需定义数据版本的保留时长，我将在下一节关于数据保留的内容中详细说明。

通过使用为时间旅行操作提供的部分 SQL 扩展，你可以完全恢复表、模式和数据库。这包括那些已被删除的对象。没错，实际上确实有一个 `UNDROP` 命令！

在前一章讨论克隆时，我提到克隆在后台使用了时间旅行。你可以创建某个时间点对象的克隆。

你也可以查询过去的数据，无论数据被修改过多少次。你可以想象，这在调查数据消费者提出的任何数据问题时会有多大帮助。它让你能够通过简单地执行基本的 SQL 命令，了解一条记录随时间推移是如何被修改的。一个常见的例子是利用时间旅行将数据回滚到 ETL 流程加载错误数据*之前*的状态。

## 数据保留期

为了满足时间旅行提供的灵活性，Snowflake 会维护数据*被更新或删除前*的版本。只要设置了数据保留期，它就会保留这些版本。

在 Snowflake 的标准版中，默认保留期为 1 天（或 24 小时）。正如你在表 5-1 中所见，可以将时间旅行设置为 0。这相当于禁用了时间旅行，意味着历史数据将无法再被查询。然而，从一开始就做出正确的选择非常重要。将保留期从一个较低的值延长到一个较高的值，例如从 0 改为 1，并不意味着你就能立即访问那些数据。在这种情况下，你需要等待一天，才能拥有可通过时间旅行访问的完整一天的数据。

**表 5-1 保留期**

| | 标准版 | 企业版（及更高版本） |
| --- | --- | --- |
| | 最小值 | 默认值 | 最大值 | 最小值 | 默认值 | 最大值 |
| --- | --- | --- | --- | --- | --- | --- |
| 临时或瞬态对象 | 0 | 1 | 1 | 0 | 1 | 1 |
| 永久对象 | 0 | 1 | 1 | 0 | 1 | 90 |

要更改数据保留期，你可以使用 `ACCOUNTADMIN` 角色来设置 `DATA_RETENTION_TIME_IN_DAYS` 参数的值。有趣的是，你可以在创建数据库、模式或表时使用此参数来覆盖全局默认值。这意味着，如果你的数据库中有少量关键业务数据（并且你正在运行企业版或更高版本），你可以决定将该保留期设置为 90 天，而将所有其他对象保留在默认的 1 天。务必记住，增加数据保留期也会增加存储成本。这就是为什么我建议你根据具体需求在模式或表级别进行设置。

以下代码片段展示了如何在创建表时设置数据保留期，以及随后再修改保留期：

```
CREATE TABLE DIM_CUSTOMER(CUSTOMER_SK INT, CUSTOMER_BK INT, CUSTOMER_FIRST_NAME VARCHAR(100))
DATA_RETENTION_TIME_IN_DAYS = 90;
ALTER TABLE DIM_CUSTOMER SET DATA_RETENTION_TIME_IN_DAYS=30;
```

## 查询历史数据

要查询对象的先前版本，你可以使用 `AT` 或 `BEFORE` 子句。指定的时间点可以是时间戳、时间偏移量（从当前时间点算起），或者是先前执行的语句，如下例所示。

使用时间戳查询特定时间点的表数据：

```
SELECT *
FROM DIM_CUSTOMER AT(TIMESTAMP => '2021-06-07 02:21:10.00 -0700'::timestamp_tz);
```

使用时间偏移量查询 15 分钟前的表数据：

```
SELECT *
FROM DIM_CUSTOMER AT(OFFSET => -60*15);
```

查询截至指定语句所做的任何更改之前（但不包含该更改）的表数据：

```
SELECT *
FROM DIM_CUSTOMER BEFORE(STATEMENT => '019db306-3200-7542-0000-00006bb5d821');
```

## 删除和恢复历史数据

当对象被删除且时间旅行功能启用时，数据不会从账户中移除。相反，该对象的版本会在后台保留，直至数据保留期结束。

你可以使用 `SHOW` 命令结合 `HISTORY` 关键字列出任何已删除的对象：

```
SHOW TABLES HISTORY LIKE '%DO_NOT_DROP';
SHOW SCHEMAS HISTORY IN SALES_DB;
SHOW DATABASES HISTORY;
```

结果集包含所有已删除的对象。如果某个对象被多次删除，你会看到多条记录。`DROPPED_ON` 列显示了对象被删除的日期和时间。

## 故障安全

在时间旅行相关的数据保留期结束后，你无法在自己的账户内查看数据。然而，故事并未就此结束！在接下来的、不可配置的 7 天内，来自永久对象的数据会进入一个称为“故障安全”的区域。

故障安全充当了发生故障或操作失误时的“最后机会酒吧”。只有 Snowflake 员工才能访问故障安全区域，并且从该区域恢复数据可能需要几个小时。Snowflake 文档指出，这是基于“尽最大努力”的原则提供的，这意味着你不应将其作为灾难恢复场景的一部分来依赖。

## 底层存储概念

对于时间旅行和故障安全，你都需要为存储的数据付费。这是根据数据变更后的每个 24 小时周期计算的。计费基于数据被修改后的天数以及你的数据保留设置（参见表 5-1）。

当你删除或截断表时，数据的完整副本会保存在时间旅行和故障安全中，但在所有其他情况下，Snowflake 足够智能，能够计算出需要存储哪些数据，以便在需要时恢复那些单独的行。存储使用量是根据整个表大小与已被修改的记录数之间的百分比来计算的。

故障安全区域占用的总空间量可以在 Snowflake 账户部分的“计费与使用”标签页中查看，如图 5-4 所示。

![故障安全使用的存储空间](img/515366_1_En_5_Fig4_HTML.png)

**图 5-4** 故障安全使用的存储空间



### 临时表与瞬态表

至此，您已经了解了不同 Snowflake 版本和对象类型之间的数据保留期。您也了解到可以针对每个对象覆盖全局数据保留设置。因此，值得考虑如何制定一种方法，确保关键数据可以恢复，而永远不会被还原的短期数据不会带来不必要的存储成本。

您应确保始终使用永久表来存储用于常规最终用户消费的数据。通常，这会是表示层，可能包含事实表和维度表，但在其他情况下，您的用户可能需要访问经过预转换的细粒度数据。

`临时`表（`Temporary`）仅存在于创建它的会话期间，或者直到被显式删除为止。除了创建它的会话之外，任何其他会话都看不到它。它们适用于临时的探索性工作，或者偶尔作为工作区来为特定请求准备数据。

`瞬态`表（`Transient`）与永久表类似，需要显式删除，并且可以被多个会话访问。但是，它们不会占用 Fail-safe 中的任何空间，因此不会产生任何存储成本。此外，它们仅在 Time Travel 中可用，且最长保留 1 天。

这些瞬态表非常适合用作工作表，作为数据摄取或 ETL 过程的一部分，尤其是当您每天从数据源暂存数百万条记录时。您可以允许这些记录通过瞬态表进入仓库，而无需担心与 Time Travel 或 Fail-safe 相关的存储成本。

## 融会贯通

现在，您将把本章学到的知识整合到一个简短的实践示例中。

```
//创建数据库
CREATE OR REPLACE DATABASE TIME_TRAVEL;
//为表创建序列。
//稍后当我们精确定位要删除的记录时会用到它。
CREATE OR REPLACE SEQUENCE SEQ_TIME_TRAVEL
START = 1
INCREMENT = 1;
//创建表
CREATE OR REPLACE TABLE VERY_IMPORTANT_DATA
(ID NUMBER,
VERY VARCHAR(10),
IMPORTANT VARCHAR(20),
TABLE_DATA VARCHAR(10));
//从 Snowflake 示例数据中向表插入 100 条记录
INSERT INTO VERY_IMPORTANT_DATA
SELECT SEQ_TIME_TRAVEL.NEXTVAL, 'VERY', 'IMPORTANT', 'DATA'
FROM "SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."CUSTOMER"
LIMIT 100;
//确认我们有 100 条记录
SELECT COUNT(*) FROM VERY_IMPORTANT_DATA;
//删除表 - 哎呀！
DROP TABLE VERY_IMPORTANT_DATA;
//查看此表的历史记录
//注意 DROPPED_ON 列的值
SHOW TABLES HISTORY LIKE '%VERY_IMPORTANT_DATA';
//取消删除表以恢复它
UNDROP TABLE VERY_IMPORTANT_DATA;
//确认表已恢复，并有 100 条记录
SELECT COUNT(*) FROM VERY_IMPORTANT_DATA;
//再次查看表元数据
SHOW TABLES HISTORY LIKE '%VERY_IMPORTANT_DATA';
//重要提示：在运行下一批查询之前，请等待几分钟。
//这样我们就能在从表中删除单条记录之前，
//有足够的时间来查询该表。
DELETE FROM VERY_IMPORTANT_DATA
WHERE ID = (SELECT MAX(ID)
FROM VERY_IMPORTANT_DATA);
//检查元数据以获取最近的 QUERY_ID（与上述查询相关）
SET QUERY_ID =
(SELECT TOP 1 QUERY_ID
FROM TABLE (INFORMATION_SCHEMA.QUERY_HISTORY())
WHERE QUERY_TEXT LIKE 'DELETE FROM VERY_IMPORTANT_DATA%'
ORDER BY START_TIME DESC);
//检查存储的值
SELECT $QUERY_ID;
//使用从上述查询获得的 QUERY_ID 创建原始表的克隆
CREATE OR REPLACE TABLE VERY_IMPORTANT_DATA_V2 CLONE VERY_IMPORTANT_DATA
BEFORE (STATEMENT => $QUERY_ID);
//比较两个表以查看这 1 条记录的差异
SELECT *
FROM VERY_IMPORTANT_DATA_V2 V2
LEFT JOIN VERY_IMPORTANT_DATA V1 ON V2.ID = V1.ID
WHERE V1.ID IS NULL;
//对原始表使用几分钟前的偏移量运行查询。
//此查询不会返回任何记录。
SELECT *
FROM VERY_IMPORTANT_DATA_V2 V2
LEFT JOIN VERY_IMPORTANT_DATA AT(OFFSET => -60*7) V1 ON V2.ID = V1.ID
WHERE V1.ID IS NULL;
```

