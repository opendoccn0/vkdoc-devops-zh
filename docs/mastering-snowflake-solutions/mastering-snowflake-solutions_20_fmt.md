# 从 Snowflake 卸载数据

你也可以使用称为*卸载*的过程，导出存储在 Snowflake 中的数据。我在本章前面的“文件格式”部分简要提到过这一点。这里的选项是 CSV 和 JSON，你可以将它们卸载到内部或外部暂存区。

以下代码展示了如何使用 `COPY INTO` 命令编写 SQL 查询来卸载数据。这允许你在卸载数据之前，例如，连接表或过滤数据。

```sql
COPY INTO @ext_stage/result/data_
FROM
(
SELECT t1.column_a, t1.column_b, t2.column_c
FROM table_one t1
Inner join table_two t2 on t1.id = t2.id
WHERE t2.column_c = '2018-04-29'
)
```

为什么首先要考虑卸载数据呢？嗯，这是一个非常好的问题！在我看来，Snowflake 必须提供这个选项，以让潜在客户对绑定特定供应商感到安心。如果这些客户决定不设置外部暂存区，并将所有数据直接移入 Snowflake 而无法再取回，这在未来可能是一个重大问题。允许用户从 Snowflake 卸载数据在很大程度上缓解了这一风险。

如果你不打算引入外部暂存区或访问所有原始数据的替代方案，那么我会仔细考虑这个决定。考虑到存储成本如此之低，鉴于外部暂存原始数据能带来的未来灵活性，你需要有令人信服的理由才不这样做。