# 第四部分：管理

## 第 11 章 查询优化器基础

性能调优常被认为是一种需要多年实践经验的“黑色”艺术。本章节将深入揭示 Snowflake 在“引擎盖下”的工作方式，并提供相关工具，以帮助您更好地理解行为并确定性能优化方案。

第 3 章讨论了对于大型数据集性能至关重要的微分区和聚簇键。本章则深入探讨驱动性能的基础原理，从聚簇开始。如果不了解聚簇是如何实现的，以及优化表聚簇的一些技术，我们就无法主动提出解决方案。我将提供总结性指南（或称为“经验法则”）以辅助设计或后续的修复工作。

通过理解 Snowflake 如何处理查询以实现高效的数据访问，我们可以选择最合适的存储和计算仓库策略来降低成本。我们的下一节内容将重点关注查询性能，届时将研究各种场景，为您应对真实世界的情况做好准备。

本章节在方法上既不追求详尽无遗，也不提供规定性答案，而是为您提供了一个起点，用于确定性能瓶颈以及调查和修复这些瓶颈的方法。您在真实世界的经验可能会与文中呈现的场景有所不同。

自然，总有更多内容等待探索。我相信本章节提供了足够的信息和背景，能够激发您进行更深入研究的动力。

### 聚簇

我们知道，每个微分区包含 50 MB 到 500 MB 的数据，并以混合列式格式组织，根据列数据类型优化压缩。但是，Snowflake 如何决定数据在微分区中的组织顺序呢？在没有显式聚簇键信息的情况下，Snowflake 的唯一逻辑是按照数据在源文件中存储的顺序来创建请求的文件大小。换句话说，在加载过程中，数据的顺序不会被改变、分析或修改。

对于许多小规模数据集来说，按键值聚簇并不特别重要。例如，在对象的所有数据都适合单个微分区的情况下，无法进行微分区剪枝。但对于那些跨越多个微分区的大型数据集，在声明了适当的聚簇键的情况下，如果查询谓词与聚簇键匹配，则可以进行微分区剪枝。

本节将重点介绍聚簇键，同时认识到性能也是 CPU 和内存的函数。我们稍后会再讨论计算仓库。

#### 什么是聚簇键？

聚簇键由表上的一小组属性或表达式组成，按选择性从低到高的顺序声明，其明确目的是实现数据共置，并设计为与常用查询谓词相匹配。表面上看，聚簇键“类似于”索引。但这种相似性很快就会被打破，因为一个表只能声明一个聚簇键。与索引不同，所有属性都与聚簇属性一起存储。聚簇键文档位于 [`https://docs.snowflake.com/en/user-guide/tables-clustering-keys.xhtml`](https://docs.snowflake.com/en/user-guide/tables-clustering-keys.xhtml)。

#### 集群键操作

声明集群键会使用无服务器计算资源。验证方法为切换角色至 `ACCOUNTADMIN`，点击“账户”选项卡，其中使用量包含 `AUTOMATIC_CLUSTERING` 的消耗成本，如图 11-1 所示。

![](img/521073_1_En_11_Fig1_HTML.jpg)

一张无服务器计算成本截图，顶部有两个方框。第一个方框中的文字为：仓库，6，已消耗积分，12.26。下一个方框中的文字为：平均存储使用量，5.991 GB。下方是一个包含两列的表格，即“仓库名称”和“已消耗积分”。第一列的文字为：`compute_WH`、`test_WH` 等。数字写在“已消耗积分”列中。

**图 11-1** 无服务器计算成本

尽管 `ALTER TABLE` 立即完成，但后台工作仍在继续。若要确定重新聚类是否完成，需检查 `system$clustering_information` 结果集中的 `average_depth` 属性；当 `average_depth` 值保持不变时，表示重新聚类已完成。

### 默认聚类

与我们当前对聚类的初步探讨有所不同，我们将使用 Snowflake 提供的数据库 `SNOWFLAKE_SAMPLE_DATA`，因为其中包含为此类研究专门设置的高数据量表，并查看聚类信息。

```
USE ROLE      sysadmin;
USE DATABASE  snowflake_sample_data;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    snowflake_sample_data.tpch_sf1000;
```

如果你好奇的话，`lineitem` 表包含 5,999,989,709 行数据，由于元数据存储库中包含行计数，因此无需使用仓库即可即时返回结果。

```
SELECT system$clustering_information ( 'lineitem' );
```

返回的 JSON 如下所示。注意 `average_depth`，其数值越低表示聚类效果越好；以及 `total_constant_partition_count`，其数值越高表示聚类效果越好。在此示例中，`lineitem` 表组织良好，为节省空间已省略部分结果集行。

```
{
"cluster_by_keys" : "LINEAR(L_SHIPDATE)",
"total_partition_count" : 10336,
"total_constant_partition_count" : 8349,
"average_overlaps" : 0.6908,
"average_depth" : 1.4082,
"partition_depth_histogram" : {
"00000" : 0,
"00001" : 8310,
"00002" : 599,
"00003" : 844,
"00004" : 417,
"00005" : 149,
"00006" : 17,
...
}
}
```

花点时间查看 `partition_depth_histogram`，它告诉我们数据的分布情况。上述示例证实该表聚类良好，显示在层级 `00001` 处分区计数高，而在层级 `00006` 处分区计数低。

现在我们知道如何解读聚类信息结果集了。接下来让我们看一个优化程度较低的表 `partsupp`。

```
SELECT system$clustering_information ( 'partsupp' );
```

注意 `average_depth` 值更高，且 `total_constant_partition_count` 为零，表明 `partsupp` 表组织混乱。而“注释”提供了另一条线索。聚类键应指向低基数属性，而非高基数属性；声明聚类键时，选择性最低的属性放在第一位，选择性最高的属性放在最后一位。注意，为节省空间已移除部分结果集行。

```
{
"cluster_by_keys" : "LINEAR(PS_SUPPKEY)",
"notes" : "Clustering key columns contain high cardinality key PS_SUPPKEY which might result in expensive re-clustering. Consider reducing the cardinality of clustering keys. Please refer to https://docs.snowflake.net/manuals/user-guide/tables-clustering-keys.xhtml for more information.",
"total_partition_count" : 2315,
"total_constant_partition_count" : 0,
"average_overlaps" : 1.8721,
"average_depth" : 2.0043,
"partition_depth_histogram" : {
"00000" : 0,
"00001" : 4,
"00002" : 2303,
"00003" : 2,
"00004" : 6,
...
}
}
```

正如我们之前所做的那样，花点时间查看 `partition_depth_histogram`，它告诉我们数据的分布情况。上述示例确认该表聚类效果差，显示从低分区计数到高分区计数，再到低分区计数。

相比之下，下一个查询失败并显示错误消息：“Invalid clustering keys or table NATION is not clustered”，原因是该表未进行聚类。该表只有 25 行。

```
SELECT system$clustering_information ( 'nation' );
```

聚类深度文档位于 [`docs.snowflake.com/en/user-guide/tables-clustering-micropartitions.xhtml#clustering-depth`](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions.xhtml%2523clustering-depth)。

#### 识别集群键

总的来说，正如你的实际测试所证实，声明集群键时适用一些通用规则。

- 键中的属性越少越好。首选只包含一个或两个属性

- 集群键属性的顺序应为最低基数在前，最高基数最后

- 应用表达式来降低键的基数，例如 `DATE_TRUNC()`

将高基数属性放在低基数属性之前会降低第二个属性上的聚类有效性。

由于每个实际场景都不同，以下小节中描述的方法用于识别集群键。

### 步骤 1. 识别访问路径

通过分析你的查询，识别最常使用的对象访问路径。

为此，请在 Snowflake 用户界面中导航至“历史记录”选项卡。使用可用的筛选器，单击与目标 SQL 文本对应的查询 ID，然后单击“配置文件”选项卡。

在我们的研究中，我们继续使用提供的样本数据。

```sql
SELECT * FROM partsupp WHERE ps_supplycost > 100;
```

为了说明没有进行剪枝，并使用我们公认不佳的示例查询，图 11-2 显示扫描的分区数等于总分区数，表明未发生任何分区剪枝。

![一张剪枝截图。标签下方文本显示“已扫描分区”和“总分区”。右侧显示“已扫描分区”和“总数”的数值，均为 2315。](img/521073_1_En_11_Fig2_HTML.jpg)

**图 11-2** 无分区剪枝

我们未在查询谓词中把集群键用作筛选列，或者该表未进行聚类。

检查聚类信息以识别集群键属性。

```sql
SELECT system$clustering_information ( 'partsupp' );
```

返回的 JSON 确认我们的示例查询未使用集群键 (`ps_suppkey`)。

```json
...
"cluster_by_keys" : "LINEAR(PS_SUPPKEY)"
...
```

### 步骤 2. 收集基线指标

使用“历史记录”选项卡，我们可以按任意显示的列进行排序。我们应该检查运行时间较长的查询，并收集信息以辅助决策制定。图 11-3 显示了单个查询执行时，我们的查询在哪些部分花费了最多时间。

![一张已完成的配置文件概览截图。其下方文本显示“总执行时间 (12 分 30 秒)”。下方列表显示：“处理”，74%，“本地磁盘 I/O”，0%，“远程磁盘 I/O”，15%，“同步”，1%，“初始化”，11%。](img/521073_1_En_11_Fig3_HTML.jpg)

**图 11-3** 查询配置文件概览

### 步骤 3. 分配集群键

掌握了上述信息后，我们应该尝试另一个键，该键与之前识别出的性能不佳查询中使用的谓词对齐，然后重新测试。对于此测试，我们需要处理真实数据，这些数据将在下一节创建。

然而，重新聚类使用无服务器计算，并且必须等待操作完成才能检查结果，这也印证了之前反复提及的观点。要确定重新聚类是否完成，需检查 `system$clustering_information` 结果集中的 `average_depth` 属性；当 `average_depth` 值保持不变时，表示重新聚类已完成。

### 步骤 4：重新测试

与每次变更一样，我们的结果必须经过测试并证明是良好的。

如下一节所示，我们应一次只做一个更改，并以系统化的方法进行测试。

#### 设置测试数据

在本章的剩余部分，我们需要对表进行更改。由于无法操作共享数据库表，我们将创建自己的测试对象。

```sql
USE ROLE      sysadmin;
USE DATABASE  test;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
CREATE TABLE test.public.partsupp_1
AS
SELECT * FROM snowflake_sample_data.tpch_sf1000.partsupp;
```

检查聚簇键。

```sql
SELECT system$clustering_information ( 'partsupp_1' );
```

不出所料，没有聚簇键，那么让我们使用一个表达式来声明一个。

```sql
ALTER TABLE partsupp_1 CLUSTER BY (ps_supplycost > 100);
```

在确认重新聚簇已完成后，重新检查聚簇情况，找出问题所在。请注意，为了节省篇幅，已移除部分结果集行。

更好的聚簇表现为：

`average_depth` = 低，`total_constant_partition_count` = 高。

```json
{
"cluster_by_keys" : "LINEAR(ps_supplycost > 100)",
"total_partition_count" : 1825,
"total_constant_partition_count" : 1768,
"average_overlaps" : 2.0055,
"average_depth" : 3.0055,
"partition_depth_histogram" : {
"00000" : 0,
"00001" : 1764,
...
"00064" : 61
}
}
```

在这个例子中，我们部分达到了预期效果。

`average_depth` 期望值 = 低，实际值 = 中等 (3.0055)

`total_constant_partition_count` 期望值 = 高，实际值 = 高 (1768)

另外，请注意大多数微分区都集中在一个桶中，这不是我们希望达到的效果。让我们基于推测应用一个新的聚簇键，推测 `ps_partkey` 和 `ps_suppkey` 都是合适的候选键，但首先要找出其基数。

```sql
SELECT COUNT(DISTINCT ps_partkey) count_ps_partkey,
COUNT(DISTINCT ps_suppkey) count_ps_suppkey
FROM   partsupp_1;
```

`ps_partkey` = 200000000

`ps_suppkey` = 10000000

根据我们的一般规则，我们首先应用选择性最低的属性，注意这两个属性都不是低基数，并且这仅用于演示测试目的。

```sql
ALTER TABLE partsupp_1 CLUSTER BY (ps_suppkey, ps_partkey);
```

在确认重新聚簇完成后，重新检查聚簇情况。

```sql
SELECT system$clustering_information ( 'partsupp_1' );
```

从表面上看，结果不错，`partition_depth_history` 中的分布相当均匀。

```json
{
"cluster_by_keys" : "LINEAR(ps_suppkey, ps_partkey)",
"notes" : "Clustering key columns contain high cardinality key PS_SUPPKEY, PS_PARTKEY which might result in expensive re-clustering. Consider reducing the cardinality of clustering keys. Please refer to https://docs.snowflake.net/manuals/user-guide/tables-clustering-keys.xhtml for more information.",
"total_partition_count" : 2022,
"total_constant_partition_count" : 0,
"average_overlaps" : 13.6973,
"average_depth" : 8.7319,
"partition_depth_histogram" : {
"00000" : 0,
"00001" : 0,
"00002" : 0,
"00003" : 24,
"00004" : 224,
"00005" : 501,
"00006" : 478,
"00007" : 346,
"00008" : 135,
"00009" : 51,
"00010" : 2,
"00011" : 2,
"00012" : 0,
"00013" : 0,
"00014" : 0,
"00015" : 14,
"00016" : 22,
"00032" : 139,
"00064" : 84
}
}
```

仔细一看，真相大白。

`average_depth` 期望值 = 低，实际值 = 中等 (8.7319)

`total_constant_partition_count` 期望值 = 高，实际值 = 低 (0)

但我们可以看到提示信息提供了有用的信息。

尝试再次使用单个键。所有剩余的值都不是键。它们是普通属性。

```sql
ALTER TABLE partsupp_1 CLUSTER BY (ps_suppkey);
```

在确认重新聚簇完成后，重新检查聚簇情况。

```sql
SELECT system$clustering_information ( 'partsupp_1' );
```

聚簇效果有所改善，但并非完美，请注意为了节省篇幅，已移除部分结果集行。

```
{
"cluster_by_keys" : "LINEAR(ps_suppkey)",
"notes" : "Clustering key columns contain high cardinality key PS_SUPPKEY which might result in expensive re-clustering. Consider reducing the cardinality of clustering keys. Please refer to https://docs.snowflake.net/manuals/user-guide/tables-clustering-keys.xhtml for more information.",
"total_partition_count" : 1977,
"total_constant_partition_count" : 0,
"average_overlaps" : 4.3551,
"average_depth" : 3.4401,
"partition_depth_histogram" : {
"00000" : 0,
"00001" : 8,
"00002" : 258,
"00003" : 871,
"00004" : 581,
"00005" : 214,
"00006" : 45,
...
}
}
```

`average_depth` 期望值 = 低，实际值 = 低 (3.4401)

`total_constant_partition_count` 期望值 = 高，实际值 = 低 (0)

可以说，我们的结果比调查开始时源表的结果要好。实际上，它们的好坏只取决于我们在实际使用中体验到的性能提升。请买家自行注意。在这种情况下，这可能是我们能做到的最好结果了。

##### 物化视图

在第 10 章讨论物化视图后，我们认为它们值得再次提及。

物化视图可以使用不同的聚簇键进行聚簇。由于它们是使用无服务器计算在后台维护的，因此可以始终保证与底层表保持一致。因此，物化视图代表了一种实现聚簇的替代方法，更适合于与主要用例不同的访问路径，尽管会产生存储和维护成本。

##### 自动聚簇

需要明确的是，并非每个表都能从聚簇中受益。只有达到数 TB 或更大数量级的超大表才能从聚簇中受益。如果数据量和测试表明添加聚簇键是有益的，则可以考虑启用自动聚簇。自动聚簇是指 Snowflake 利用无服务器计算机，并根据需要管理所有未来的维护。更多信息请参见[`https://docs.snowflake.com/en/user-guide/tables-auto-reclustering.xhtml#automatic-clustering`](https://docs.snowflake.com/en/user-guide/tables-auto-reclustering.xhtml%2523automatic-clustering)。

> **注意**：当表被重新聚簇时，默认情况下会启用自动聚簇。

自动聚簇并不试图提供最佳性能，而是旨在改善聚簇深度，以达到可预测且可接受的性能。

正如我们所预料的那样，一旦启用，除了禁用它之外，我们无法影响自动聚簇的行为。没有其他可用的控制手段。

要确定表是否启用了自动聚簇，请查找 `automatic_clustering` 属性，其值为 ON 或 OFF。

```
SHOW TABLES LIKE 'partsupp_1';
```

要禁用自动聚簇：

```
ALTER TABLE partsupp_1 SUSPEND RECLUSTER;
```

要重新启用自动聚簇：

```
ALTER TABLE partsupp_1 RESUME RECLUSTER;
```

对于具有 `MONITOR USAGE` 权限的角色，以下查询会按对象识别积分使用情况，请注意，默认情况下，完整视图内容仅对 `ACCOUNTADMIN` 可见。更多信息请参见[`https://docs.snowflake.com/en/sql-reference/functions/automatic_clustering_history.xhtml#automatic-clustering-history`](https://docs.snowflake.com/en/sql-reference/functions/automatic_clustering_history.xhtml%2523automatic-clustering-history)。

```
SELECT *
FROM TABLE(information_schema.automatic_clustering_history
( date_range_start => dateadd ( H, -24, current_timestamp )));
```

相应的视图可以在“账户使用情况”（Account Usage）中找到。请注意，延迟可能长达 3 小时。更多信息请参见[`https://docs.snowflake.com/en/sql-reference/account-usage/automatic_clustering_history.xhtml#automatic-clustering-history-view`](https://docs.snowflake.com/en/sql-reference/account-usage/automatic_clustering_history.xhtml%2523automatic-clustering-history-view)。

影响积分消耗的因素包括：键的数量和基数、参与重新聚簇的微分区数量、被重新聚簇表的大小，以及 DML 操作的频率和模式。

### 聚类建议

如前所述，聚类并非适用于所有表。我建议从 1 TB 或更大的表开始。对于较小的表，添加聚类键可能会带来一些好处，但需要逐案处理。

查询谓词（`WHERE`、`JOIN`、`GROUP BY` 列）是判断应添加哪些合适聚类键的良好指标。我们还可以使用物化视图为同一张表提供备选聚类方案，优化器可能会优先选择物化视图而非引用的表。

总的来说，适用以下原则。

*   从一两个聚类键属性开始，并尽量保持聚类键总数较少，最好少于三个。

*   始终将聚类键属性按选择性从低到高排列——即从低基数到高基数。

*   监控表活动，因为 DML 操作可能会随时间推移导致微分区内容倾斜。

*   考虑启用自动聚簇，但请注意，资源监视器目前不会跟踪积分消耗。

### 查询性能

在了解了聚类之后，现在我们来看看如何识别性能不佳的查询，并发现修复技术。相关文档位于 [`https://docs.snowflake.com/en/user-guide/ui-query-profile.xhtml#query-operator-details`](https://docs.snowflake.com/en/user-guide/ui-query-profile.xhtml%2523query-operator-details)。

#### 仓库注意事项

如第 3 章所述，扩展仓库适用三大原则，如图 11-4 所示。

![](img/521073_1_En_11_Fig4_HTML.jpg)

一个三头箭头的图示。上方的箭头标签为“向上”，表示增加 T 恤尺寸、提升查询性能、处理更多数据、运行更复杂查询。左下角的箭头标签为“向外”，表示增加计算集群、增加用户数、更多并发查询。右侧的箭头标签为“横向”，表示工作负载隔离、消除争用。

图 11-4

仓库扩展选项

我们的起点是识别性能不佳的查询。为此，我们使用 Snowflake 提供的数据库 `SNOWFLAKE_SAMPLE_DATA`，因为它包含为这种调查而专门设置的高数据量表。

```
USE ROLE      sysadmin;
USE DATABASE  snowflake_sample_data;
USE WAREHOUSE compute_wh;
USE SCHEMA    snowflake_sample_data.tpcds_sf10tcl;
```

注意

Snowflake 会缓存结果 24 小时，最长 31 天，前提是在清除之前重新运行相同的 SQL。

要为后续相同查询的运行建立基线，我们必须确保不重复使用缓存结果；为此，我们将 `use_cached_result` 设置为 `FALSE`。更多信息请访问 [`https://docs.snowflake.com/en/user-guide/querying-persisted-results.xhtml#using-persisted-query-results`](https://docs.snowflake.com/en/user-guide/querying-persisted-results.xhtml%2523using-persisted-query-results)。

```
ALTER SESSION SET use_cached_result = FALSE;
```

我们的仓库 `compute_wh` 是 X-Small 规格，现在将其设置为 60 秒后自动暂停。

```
ALTER WAREHOUSE compute_wh SET auto_suspend = 60;
```

我们可以从 Snowflake 用户界面的“仓库”选项卡检查仓库设置。

##### 查询运行时间与内存溢出

本节讨论图 11-4 中的向上扩展。

为此调查，我们将调整现有仓库 `compute_wh` 的大小，别忘了在本练习结束时将其恢复为 X-Small 规格。我们不建议将调整大小作为常规做法。

为了了解内存溢出到磁盘的情况，我们将使用不同大小的仓库和查询配置文件捕获指标来运行相同的 SQL 迭代。

```sql
SELECT i_product_name,
SUM(cs_list_price)  OVER (PARTITION BY cs_order_number ORDER BY i_product_name ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) list_running_sum
FROM   catalog_sales, date_dim, item
WHERE  cs_sold_date_sk = d_date_sk
AND    cs_item_sk      = i_item_sk
AND    d_year IN (2000)
AND    d_moy  IN (1,2,3,4,5,6)
LIMIT 100;
```

导航到“历史记录”选项卡。如有必要，刷新屏幕，注意显示为 X-Small 规格。然后点击最近一次 SQL 语句调用的查询 ID。我的情况下，总耗时为 3 分 37 秒。点击“配置文件”。在配置文件概览中（见图 11-5），注意微分区修剪导致仅选择了略高于 6% 的分区。溢出显示中间查询结果因内存不足而写入磁盘的位置。不出所料，我们从缓存中扫描的比例为 0%。

![示例查询配置文件概览截图。左侧是标题“配置文件概览已完成”。下方是一个列表，标签为“总执行时间（3 分 37 秒）”。列表中包含处理、本地磁盘 I/O 等项目的百分比。下方的列表提供了 I/O、修剪和溢出的数值。](img/521073_1_En_11_Fig5_HTML.jpg)

图 11-5 示例查询配置文件概览 1

在接下来的一次运行中，我们将仓库调整为 Small 规格，即 X-Small T 恤尺寸的两倍。

```sql
ALTER WAREHOUSE compute_wh SET warehouse_size = 'SMALL';
```

然后重新运行相同的查询，并重复相同的步骤。导航到“历史记录”选项卡；如有必要，刷新屏幕。注意大小变为 Small，然后点击最近一次 SQL 语句调用的查询 ID。我的情况下，总耗时变为 1 分 44 秒。点击“配置文件”。在配置文件概览中（见图 11-6），溢出大幅减少。一个新的项目“网络”显示了等待网络数据传输时的处理时间。不出所料，我们从缓存中扫描的比例为 0%，所有其他值保持不变。

![示例查询配置文件概览截图。左上角显示“配置文件概览已完成”，下方有一个标签为“总执行时间（1 分 44 秒）”的列表。列表中包含处理、同步等项目的百分比。右上角显示“总统计信息”。其中包含 I/O、网络、修剪和溢出的数据。](img/521073_1_En_11_Fig6_HTML.jpg)

图 11-6 示例查询配置文件概览 2

在接下来的一次运行中，我们将仓库调整为 Medium 规格，即 X-Small T 恤尺寸的四倍。

```sql
ALTER WAREHOUSE compute_wh SET warehouse_size = 'MEDIUM';
```

然后重新运行相同的查询，并重复相同的步骤。导航到“历史记录”选项卡；如有必要，刷新屏幕。注意大小变为 Medium，然后点击最近一次 SQL 语句调用的查询 ID。我的情况下，总耗时变为 59.1 秒。点击“配置文件”。在配置文件概览中，溢出已减少至 6.47 GB。

最后一次运行使用 Large 规格的仓库，即 X-Small T 恤尺寸的八倍。

```sql
ALTER WAREHOUSE compute_wh SET warehouse_size = 'LARGE';
```

重新运行相同的查询，然后重复相同的步骤。导航到“历史记录”选项卡；如有必要，刷新屏幕。注意大小变为 Large，然后点击最近一次 SQL 语句调用的查询 ID。我的情况下，总耗时变为 29.3 秒。点击“配置文件”。在配置文件概览中，注意没有出现溢出。

对于这个示例查询，我们可以得出结论：根据性能标准，Medium 或 Large 仓库都是合理的折中选择。供您参考，我使用 X-Large 仓库（X-Small T 恤尺寸的 16 倍）重新运行，运行时间缩短至 14 秒。

最后一个考虑因素与成本有关。在本节开始时，我们将自动暂停时间设置为 60 秒。Snowflake 的最小仓库运行时间变更单位是每个 X-Small 集群 60 秒。因此，我们必须考虑运行更大仓库的成本影响，因为 T 恤尺寸每增加一级，成本就会翻倍，尽管运行时间会减少。

在结束本次调查之前，我们必须将仓库大小恢复为 X-Small。

```sql
ALTER WAREHOUSE compute_wh SET warehouse_size = 'X-SMALL';
```

#### 并发

本节讨论的是从图 11-4 出发进行水平扩展。

通过将 `max_cluster_count` 设置为大于 `min_cluster_count` 的值，即可启用集群功能，这意味着仓库将以**自动扩展**模式启动。若 `max_cluster_count` 和 `min_cluster_count` 均设置为大于 1 的值，则仓库以**最大化**模式运行，这意味着仓库在启动时始终初始化指定数量的集群。

水平扩展决定了 Snowflake 根据查询需求，如何以及在何时开启/关闭仓库中的额外集群（最多不超过 `max_cluster_count`），从而最大化查询响应速度和并发能力。实施自动扩展模式无需额外成本，因为最初仅按需实例化一个集群。随着需求上升，更多集群会被实例化；当需求下降时，这些集群则会关闭。相比之下，最大化模式在启动时始终实例化指定数量的集群，并且不会在需求下降时关闭集群。因此，其初始成本更高，但可能适用于要求性能始终一致且可重复的场景。这里没有硬性规定，只有根据响应时间的重要性、并发需求和性能要求而给出的指南。我们按需付费。

> **注意**
>
> Snowflake 实现了 10 个并发集群的硬性限制，每个集群能够处理 8 个并发请求。

要理解并发，首先通过将 `max_cluster_count` 设置为大于 `min_cluster_count` 来实施自动扩展模式。在本例中，最多 4 个并发的 X-Small 集群总共可以处理 32 个并发查询。

```sql
ALTER WAREHOUSE compute_wh
SET   warehouse_size    = 'X-SMALL',
max_cluster_count = 4
min_cluster_count = 1
```

尽管创建多个并行执行线程已远超本章的讨论范围，但你可以在 [`https://community.snowflake.com/s/article/Putting-Snowflake-s-Automatic-Concurrency-Scaling-to-the-Test`](https://community.snowflake.com/s/article/Putting-Snowflake-s-Automatic-Concurrency-Scaling-to-the-Test) 获取关于并发执行效果、SQL 队列以及集群化的有用信息。我不为第三方产品背书。提供此链接仅仅是为了给各位的自主研究增添价值。

假设你的研究已经完成，请将 `compute_wh` 重置为默认的集群设置。

```sql
ALTER WAREHOUSE compute_wh
SET   warehouse_size    = 'X-SMALL',
max_cluster_count = 1
min_cluster_count = 1
scaling_policy    = STANDARD;
```

#### 工作负载隔离

本节讨论的是从图 11-4 出发进行跨仓库扩展。

你已经了解了通过增大集群规模来纵向扩展以及改善查询响应时间的效果，并讨论了添加集群进行水平扩展的效果。本节将讨论跨仓库扩展，并解释为什么我们应该考虑添加多个声明、但规模相同的仓库。

在某种程度上，添加更多名称不同的仓库也能解决集群问题，但其目的更为微妙。当我们进行跨仓库扩展时，我们根据每个仓库的使用情况来细分账单和交叉计费消耗，而不同部门对成本效益和响应时间的要求可能各不相同。同时，这也提高了结果缓存复用的可能性，因为部门提交的 SQL 查询可能在该仓库进入静默状态之前已经被执行过。另一个好处是减少了资源争用，因为仓库的使用被限制在用户群体的一个子集内，因此，与可能的情况相比，它更能针对较窄的工作负载进行调整。

相比于纵向扩展和水平扩展，跨仓库扩展的理由不那么明确，但在较大的组织中会变得清晰起来，这个问题留给各位自行深入研究。

### 总结
```

本章从深入探讨集群化开始。你学习了如何定义集群键，以及如何根据`average_depth = low`和`total_constant_partition_count = high`（即在浅深度下分区数量递减）这两个指标来确定更好的集群化状态。

随后，我们确定了与自动集群化相关的成本。我们探讨了如何禁用和启用自动集群化，并指出其目标是改善集群深度，以实现可预测且可接受的性能。

通过提供建议来结束关于集群化的讨论后，我们讨论了查询性能以及数据从内存溢出到磁盘的问题，并对增大仓库规模带来的成本影响进行了评述。

虽然由于篇幅限制，未能深入探讨实施并发的细节，但我希望上述讨论对你有所帮助。最后，关于工作负载隔离的论述可能无法引起小型组织的共鸣。

在了解了查询性能之后，接下来我们将探讨数据管理。