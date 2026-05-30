# 查询历史记录

Snowflake 会保留在账户中执行的所有查询的历史记录。在 Web UI 中，您可以选择历史记录图标（图 9-21）。

![](img/515366_1_En_9_Fig21_HTML.jpg)

图 9-21：Web UI 中的历史记录图标

在“历史记录”部分，您可以查看所有查询以及其他有用信息，例如用户、仓库、查询持续时间和扫描的字节数（图 9-22）。

![](img/515366_1_En_9_Fig22_HTML.png)

图 9-22：查询历史记录

您还可以根据多个字段进行筛选，以帮助您搜索历史记录（图 9-23）。

![](img/515366_1_En_9_Fig23_HTML.jpg)

图 9-23：查询历史记录筛选器

但是，这只能追溯到过去一段时间。要获取过去 12 个月的完整历史记录列表，您需要使用 `SNOWFLAKE` 数据库。这是 Snowflake 开箱即用的一个只读共享数据库。

`SNOWFLAKE` 数据库包含两个架构：`ACCOUNT_USAGE` 和 `READER_ACCOUNT_USAGE`。后者存储与您环境中任何安全数据共享中创建的读者账户相关的元数据。不过，在此情况下，您将重点关注 `ACCOUNT_USAGE` 架构。

该架构中包含一个 `QUERY_HISTORY` 视图。该视图存储过去 365 天的查询历史记录。

以下 SQL 片段可以帮助识别运行时间超过 5 分钟且扫描数据量超过 1 兆字节的查询中可能存在的性能问题：

```sql
SELECT  QUERY_ID,
ROUND(BYTES_SCANNED/1024/1024) AS MB_SCANNED,
TOTAL_ELAPSED_TIME/1000        AS SECS_ELAPSED,
(PARTITIONS_SCANNED/NULLIF(PARTITIONS_TOTAL,0)) * 100 AS TABLE_SCAN_PCT,
PERCENTAGE_SCANNED_FROM_CACHE*100 AS PCT_FROM_CACHE,
BYTES_SPILLED_TO_LOCAL_STORAGE,
BYTES_SPILLED_TO_REMOTE_STORAGE
FROM   SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE (BYTES_SPILLED_TO_LOCAL_STORAGE > 1024 * 1024 OR
BYTES_SPILLED_TO_REMOTE_STORAGE > 1024 * 1024 OR
PERCENTAGE_SCANNED_FROM_CACHE  300000
AND    BYTES_SCANNED > 1024 * 1024
ORDER BY TOTAL_ELAPSED_TIME DESC;
```

特别是，您应该密切关注 `TABLE_SCAN_PCT`、`BYTES_SPILLED_TO_LOCAL_STORAGE` 以及 `BYTES_SPILLED_TO_REMOTE_STORAGE`。

`TABLE_SCAN_PCT` 值偏高表明查询无法有效地利用聚簇，并且扫描了比满足查询所需更多的数据。在这种情况下，下一步是评估聚簇键的有效性和查询的选择性。

如果溢出到本地或远程存储的 MB 数很高，请考虑将查询移到更大的仓库，或者在适当的情况下扩展现有仓库。