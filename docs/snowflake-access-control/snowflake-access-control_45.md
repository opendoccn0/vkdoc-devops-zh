# 行访问策略与安全视图

行访问策略可能更安全，因为它们实际上是直接应用于表或视图之上，而安全视图则是一个独立的、重复的视图。使用安全视图时，原始表必须通过其他方式（如架构级或表级访问控制）加以保护。出于这个原因，一些组织可能更偏好使用行访问策略。然而，另一些组织可能更倾向于使用安全视图，因为分析师在日常工作中通常使用 SQL 创建视图，他们可以相当轻松地完成这项工作。

#### 创建行访问策略

我们可以创建行访问策略来控制表或视图上的行级权限。

我们可以通过几行 SQL 轻松创建具有基本逻辑的非常简单的策略。映射表使我们能够更动态地控制行级访问，并且更易于创建。我们还可以创建包含多个输入列的复杂行访问策略。在修改表或视图上正在使用的访问策略时需要格外小心。我建议创建一个 Python 脚本或 Snowflake 过程，用于生成并可选地运行 SQL 来创建这些策略，以便能够利用利益相关者提供的基本信息快速部署它们。我偏好使用 Python，因为这是我更熟悉的语言，并且符合我所在组织的实践，但需要指出的是，你的组织可能更喜欢所有操作都在平台内完成，这使得过程成为更好的选择。

##### 创建基本行访问策略

当我们创建并应用行访问策略时，无论策略是简单还是复杂，都需要执行几个步骤。首先，我们需要创建策略。要创建策略，我们需要拥有对某个架构的 `CREATE POLICY` 权限。创建策略，我们只需运行如下查询：

第 13 章 行级权限与细粒度访问控制

```sql
CREATE ROW ACCESS POLICY <策略名称> AS (<输入参数>, <输入类型>)
  -> <逻辑语句>;
```

其中，`策略名称` 是策略的完全限定名称，`输入参数` 是应用策略的列的别名，`输入类型` 是该列的类型，`逻辑语句` 是返回布尔值的语句，例如 `CURRENT_ROLE() = 'SALES_WRITE'`。我们可以对输入参数进行匹配，如下例所示：

```sql
CREATE ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.SALES_NUMBERS_ROW_
ACCESS_POLICY AS (ACCOUNT_EXECUTIVE VARCHAR) -> CURRENT_USER() = ACCOUNT_
EXECUTIVE;
```

此策略将仅返回当前用户是表或视图中列出的客户经理所在的行。图 13-3 展示了一个我们表的示例。

**图 13-3.** `PROD.SALES.SALES_NUMBERS` 表，包含第一季度销售数据

从图 13-3 中我们可以看到，该表有两位销售用户 `Jdoe` 和 `Jsmith`，以及他们各自在第一季度的销售数据。现在我们有了一个行访问策略，我们可以将此策略应用于现有的表或视图，也可以在创建表或视图时附加该策略。在向现有表或视图添加策略时，我们需要拥有账户级别的 `APPLY ROW ACCESS POLICY` 权限，以及对该表或视图的 `OWNERSHIP` 权限。要将策略添加到现有表，可以运行以下查询：

```sql
ALTER TABLE <表名称> ADD ROW ACCESS POLICY <策略名称> ON (<输入列>);
```

要将我们刚刚创建的策略添加到现有表，可以运行以下语句：

```sql
ALTER TABLE PROD.SALES.SALES_NUMBERS ADD ROW ACCESS POLICY ACCOUNT_OBJECTS.
ACCESS_POLICIES.SALES_NUMBERS_ROW_ACCESS_POLICY ON (SALES_ACCOUNT_
EXECUTIVE);
```

第 13 章 行级权限与细粒度访问控制

需要注意的是，输入列的名称不必与访问策略中的参数名称匹配，因为访问策略的变量名作用域不同，不过为列和参数使用相同的命名可能有助于简化维护。如果我们想在创建表时添加此策略，可以这样做：

```sql
CREATE TABLE PROD.SALES.SALES_NUMBERS (
  SALES_ACCOUNT_EXECUTIVE VARCHAR,
  Q1_SALES INT
) WITH ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.SALES_NUMBERS_ROW_
ACCESS_POLICY ON (SALES_ACCOUNT_EXECUTIVE);
```

无论是在创建表时添加策略，还是之后添加，都无关紧要，只要注意在表未应用策略期间可能存在的数据暴露风险即可。重新审视我们的表，我们可以为几个用户可视化运行 `SELECT * FROM PROD.SALES.SALES_NUMBERS;` 的结果，如图 13-4 所示。

**图 13-4.** 应用行访问策略后，不同用户查询 `PROD.SALES.SALES_NUMBERS` 的结果

正如我们所见，由于行访问策略仅显示查询用户是 `sales_account_executive` 的行，`Jdoe` 可以看到一行，`Jsmith` 可以看到一行，而 `Kthompson` 看不到任何行，因为他们在源表的任何行中都不是 `sales_account_executive`。

第 13 章 行级权限与细粒度访问控制

##### 使用映射表创建行访问策略

我们也可以使用映射表来创建和管理行访问策略。使用表来管理行访问策略有几个优点，也有一些缺点。使用映射表创建策略的过程与创建基本策略的过程相同，只是增加了创建映射表这一步。

当我们创建用于行访问策略的映射表时，我们实际上是在用当前用户的映射特征（与策略将要应用的表中的行特征相对应）来替代逻辑语句。让我们通过一个示例来了解。

我们有一个销售配额表 `PROD.SALES.SALES_QUOTAS`。此表跟踪每位客户经理的销售配额。

```sql
CREATE TABLE PROD.SALES.SALES_QUOTAS (
  ACCOUNT_EXECUTIVE VARCHAR,
  REGION VARCHAR,
  QUOTA NUMERIC
);
```

现在表已创建，一个管道将把值填充到表中，因此我们得到图 13-5 中的数据。

**图 13-5.** 表 `PROD.SALES.SALES_QUOTAS`，包含客户经理、其区域及其配额

我们可以看到，每位客户经理的用户名都映射到了他们的区域和各自的配额。现在，我们可以创建一个将经理映射到其管辖客户经理的表，这样经理可以看到其团队成员（而非其他团队的客户经理）的配额。

第 13 章 行级权限与细粒度访问控制

```sql
CREATE TABLE PROD.SALES.AE_MGR_MAPPING (
  ACCOUNT_EXECUTIVE VARCHAR,
  SALES_MANAGER VARCHAR
);
```

这些数据将由来自我们员工管理系统的管道填充，以保证数据始终是最新的。我们可以看到我们的映射表如图 13-6 所示。

**图 13-6.** 用于 `PROD.SALES.SALES_QUOTAS` 的映射表，将销售经理映射到其团队中的客户经理

正如我们在两个表中看到的，`account_executive` 列是匹配的。同样，这些列不必具有相同的名称。我们现在可以创建一个策略，将映射表中的值映射到一个输入列，如下所示：

```sql
CREATE ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.AE_MGR_MAPPING AS
(AE VARCHAR) RETURNS BOOLEAN ->
  EXISTS (
    SELECT TRUE
    FROM PROD.SALES.AE_MGR_MAPPING
    WHERE AE = ACCOUNT_EXECUTIVE
    AND SALES_MANAGER = CURRENT_USER()
  );
```

现在我们已经创建了策略，可以将其应用于原始表。

```sql
ALTER TABLE PROD.SALES.SALES_QUOTAS ADD ROW ACCESS POLICY ACCOUNT_OBJECTS.
```


ACCESS_POLICIES.AE_MGR_MAPPING ON (ACCOUNT_EXECUTIVE);

![index-165_1.png](img/index-165_1.png)

## 第 13 章 行级权限与细粒度访问控制

现在，我们已经将访问策略应用于表。接下来，我们可以直观地看到不同用户将看到怎样的数据。图 13-7 中的表展示了为以下每个用户运行 `SELECT * FROM PROD.SALES.SALES_QUOTAS` 后的结果。

***图 13-7.** 销售经理可以查看其直接下属的数据*

用户 `Vlawrence` 管理着 `Jdoe` 和 `Kjohnson`，因此他能看到表中的这两行数据。`Sadams` 管理着 `Jsmith`，可以查看该行；`Skerr` 管理着 `Kthompson`，可以查看那一行数据。

由于我们通过从员工管理系统填充的表来管理此行访问策略，因此当管理层级发生变化时，目标表上的相应权限也会随之改变。这种做法的好处是能够持续演进以满足业务需求，而无需在每次更新时都让 Snowflake 管理员进行手动更改。在处理此类报表变更的情况下，这种方式可能较为理想；但对于受 SOX 控制等更敏感的数据，这种方式可能并非最佳选择。

##### 创建更复杂的行访问策略

由于行访问策略使用布尔 SQL 语句来决定访问权限，我们可以根据需要将这些策略设计得尽可能简单或复杂。我们可以采用混合方法，即使用映射表并附加额外逻辑。我们也可以创建包含多个输入参数的策略。某些复杂查询可能会出错，因为其计算复杂度存在限制，不过 Snowflake 并未明确说明该限制的具体阈值。需要重点注意的是，行访问策略确实需要额外的处理开销，因此策略越复杂，我们看到的性能下降就越明显。下面我们将通过几个更复杂策略的示例来进一步说明。

在第一个示例中，我们将创建一个策略，除了允许上一节中的销售经理访问外，还允许特定用户集合查看表中的所有行。在我们的虚构组织中，销售主管应能查看所有行，无论其经理是谁。我们将为其授予 `SALES_EXECS` 角色，并通过以下语句创建策略：

```sql
CREATE ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.AE_MGR_MAPPING AS
(AE VARCHAR) RETURNS BOOLEAN ->
CURRENT_ROLE() = 'SALES_EXECS'
OR EXISTS (
  SELECT 1 FROM PROD.SALES.AE_MGR_MAPPING
  WHERE AE = ACCOUNT_EXECUTIVE
  AND SALES_MANAGER = CURRENT_USER()
);
```

由于我们使用 `OR` 将布尔语句串联起来，因此只要其中一个语句评估为 `true`，该行即可被访问。

现在，我们可以设想需要支持一个中间级别的销售管理层，即销售区域总监。在此示例中，我们假设存在以下角色：所有销售总监都能访问的 `SALES_DIRECTORS` 角色，以及同一区域内的所有用户都能访问的一系列区域角色。为了实现这一目标，我们将在上一个访问策略的基础上添加一些逻辑，并增加另一个参数。

由于这涉及多个角色，我们需要使用 `CURRENT_AVAILABLE_ROLES` 函数。这可能会有点杂乱；我们将在本章后续章节中讨论清理策略。

```sql
ARRAY_CONTAINS('SALES_' || REGION::VARIANT, PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY) AND ARRAY_CONTAINS('SALES_DIRECTOR'::VARIANT, PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY)
```

上述语句会检查用户是否同时拥有销售区域角色和销售总监角色。由于此处使用了 `AND` 连接符，我们需要小心地在行访问策略中将其用括号括起来。此外，我们还需要将区域列添加到输入参数中。



