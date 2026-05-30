# 使用克隆

元数据操作到底意味着什么？嗯，这意味着你可以在无需移动任何数据的情况下创建数据库、模式或表的副本。架构中的云服务层（包含元数据存储库）会跟踪 Snowflake 账户中的任何克隆对象。

克隆对象也是可写的。如果你决定更新克隆内的数据，元数据将生成一个指针来定位更改数据的新版本，而数据库、模式或表中的原始数据保持不变。这时，你才开始需要额外的存储来存储这些版本。所有这些工作都在后台执行，无需最终用户干预。而且因为没有数据移动，生成克隆的速度非常快！

以下代码演示了创建表克隆是多么简单：

```sql
CREATE OR REPLACE TABLE ClonedTable CLONE Table;
```

当你运行克隆命令时，源对象的名称和结构会在语句执行时或指定的时间点（如果使用时间旅行）被复制。这包括诸如注释或聚簇键之类的元数据。

## 可以克隆哪些对象？

可以在 Snowflake 中克隆以下对象：

*   数据库

*   模式

*   表

*   流：克隆中的任何未消费记录都不可用于消费。流将从克隆创建的时间/点重新开始。

*   外部命名阶段：这对外部存储位置的内容没有影响。被克隆的仅仅是指向存储位置的指针。

*   文件格式

*   序列：当克隆一个包含具有默认序列的列的表时，克隆表仍然引用原始序列对象。你可以通过运行以下命令指示表使用新序列：

*   任务：克隆中的任务默认处于挂起状态，你必须执行 `ALTER TASK...RESUME` 语句。

*   管道：数据库或模式克隆仅包含引用外部（Amazon S3、Google Cloud Storage 或 Microsoft Azure）阶段的管道对象。

```sql
ALTER TABLE 
ALTER COLUMN  SET DEFAULT .nextval;
```

无法克隆以下对象：

*   内部（Snowflake）阶段

*   管道：内部（Snowflake）管道不会被克隆。克隆的管道默认处于暂停状态。

*   视图：你不能直接克隆视图。如果视图包含在你正在克隆的数据库或模式中，它将被克隆。

## 克隆权限

当你克隆一个数据库时，角色不会随源数据库一起克隆。只有原始数据库的子对象（例如模式和表）会将其权限继承到克隆数据库。让我们通过一个示例来演示此行为：

```sql
//创建源演示数据库
CREATE OR REPLACE DATABASE DEMO;
//授予 SYSADMIN 对数据库的 USAGE 权限
GRANT USAGE ON DATABASE DEMO TO SYSADMIN;
//将数据库克隆为 DEMO_CLONE
CREATE OR REPLACE DATABASE DEMO_CLONE CLONE DEMO;
//比较分配给两个数据库的授权
SHOW GRANTS ON DATABASE DEMO;
//注意，USAGE 授权并未出现在 DEMO_CLONE 中
SHOW GRANTS ON DATABASE DEMO_CLONE;
```

现在，让我们在 `DEMO` 数据库中创建一个表，授予 `SYSADMIN` 角色 `SELECT` 权限，并重新创建 `DEMO` 数据库的克隆以观察会发生什么：

```sql
//在 DEMO 数据库中创建表
CREATE OR REPLACE TABLE DEMO.PUBLIC.TABLE1 (COL1 VARCHAR);
//授予对表的 SELECT 权限
GRANT SELECT ON TABLE DEMO.PUBLIC.TABLE1 TO SYSADMIN;
//重新创建数据库克隆
CREATE OR REPLACE DATABASE DEMO_CLONE CLONE DEMO;
//检查每个表上的授权
SHOW GRANTS ON TABLE DEMO.PUBLIC.TABLE1;
//注意，通过克隆数据库，子对象的权限得以保留
SHOW GRANTS ON TABLE DEMO_CLONE.PUBLIC.TABLE1;
```

类似地，当你克隆一个模式时，角色不会迁移到克隆模式。只有原始模式的子对象（如表）会保留原始模式的权限。在表级别也会发生相同的行为。

```sql
//创建表的克隆
CREATE OR REPLACE TABLE DEMO.PUBLIC.TABLE_CLONE CLONE DEMO.PUBLIC.TABLE1;
//注意 SELECT 权限不会继承到克隆
SHOW GRANTS ON TABLE DEMO.PUBLIC.TABLE_CLONE;
```

有时你可能需要在克隆对象上重新创建相同的权限。你可能会遇到需要使用时间旅行克隆对象的某个历史版本的情况。在这种情况下，你需要重命名原始对象，使用原始名称创建一个克隆，然后使用动态 SQL 列出并执行所需的权限。