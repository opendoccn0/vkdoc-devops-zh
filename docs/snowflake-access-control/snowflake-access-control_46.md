# 行级权限与细粒度访问控制

#### 创建行访问策略

```sql
CREATE ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.AE_MGR_MAPPING AS
(AE VARCHAR, REGION VARCHAR) RETURNS BOOLEAN ->
```

现在我们可以将所有内容整合到策略中。

```sql
CREATE ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.AE_MGR_MAPPING AS(
  AE VARCHAR, REGION VARCHAR)
RETURNS BOOLEAN ->
  CURRENT_ROLE = 'SALES_EXECS'
  OR (
    ARRAY_CONTAINS('SALES_' || REGION::VARIANT,
      PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY) AND
    ARRAY_CONTAINS('SALES_DIRECTOR'::VARIANT,
      PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY)
  )
  OR EXISTS (
    SELECT 1 FROM PROD.SALES.AE_MGR_MAPPING
    WHERE AE = ACCOUNT_EXECUTIVE
      AND SALES_MANAGER = CURRENT_USER()
  );
```

由于我们添加了一个参数，因此需要更改将其应用到表的方式。

```sql
ALTER TABLE PROD.SALES.SALES_QUOTAS ADD ROW ACCESS POLICY ACCOUNT_OBJECTS.
ACCESS_POLICIES.AE_MGR_MAPPING ON (ACCOUNT_EXECUTIVE, REGION);
```

与所有函数一样，列的顺序很重要。应用到表时的顺序必须与行访问策略中的顺序一致，才能按预期工作。如果我们创建了一个因计算过于复杂而出错的策略，可以将部分逻辑移出策略，放入预先计算的映射表或 UDF 中。

##### 删除行访问策略

要删除行访问策略，我们必须首先将其从表或视图中移除，然后才能完全删除该策略。如果未移除策略，删除操作将会报错，提示用户该策略与一个或多个表或视图关联。

要移除行访问策略，可以执行以下语句：

```sql
ALTER TABLE <TABLE NAME> DROP ROW ACCESS POLICY <ROW ACCESS POLICY NAME>;
```

既然已从表中解除该策略，现在可以删除策略定义本身。

```sql
DROP ROW ACCESS POLICY <ROW ACCESS POLICY NAME>;
```

其语法与删除任何其他数据库对象相同。现在该策略不再存在于表中，并已从数据库中清理干净。

##### 修改行访问策略

当我们需要修改或移除表或视图上的行访问策略时，会遇到一些约束条件。我们无法删除当前已附加到表上的行访问策略。但是，我们可以在策略仍应用于表时修改现有的行访问策略。

如果我们想更改行访问策略的定义，可以先查询其定义。可以通过执行以下语句来完成：

```sql
SELECT GET_DDL('POLICY', <ROW ACCESS POLICY NAME>);
```

这将返回策略的定义，我们可以据此起草新策略或进行修改。如果不确定策略使用哪个或哪些列作为输入，还可以运行：

```sql
DESCRIBE ROW ACCESS POLICY <ROW ACCESS POLICY NAME>;
```

此命令提供的信息不多，但在某些情况下可能会有所帮助。

在修改现有访问策略时，我建议使用 `ALTER` 语句，而不是删除再重新创建，或使用 `CREATE OR REPLACE` 子句。这是因为我们无法删除已附加到表上的策略。当我们替换策略时，操作等同于删除策略并新建一个，如果策略已附加到表或视图，该操作将会出错。幸运的是，修改策略的语法与创建策略非常相似。要修改策略，请执行以下语句：

```sql
ALTER ROW ACCESS POLICY <ROW ACCESS POLICY> SET BODY -> <EXPRESSION>;
```

我们可以在下面的示例中看到实际操作。这里我们将策略 `ACCOUNT_OBJECTS.ACCESS_POLICIES.AE_MGR_MAPPING` 的定义重置为仅检查当前角色是否为 `SALES_EXECS`。

```sql
ALTER ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.AE_MGR_MAPPING SET
BODY -> CURRENT_ROLE = 'SALES_EXECS';
```

由于这只是在原地修改现有策略，表或视图将立即反映此更改。



#### 创建生成行访问策略的 Python 脚本

由于行访问策略需要一定的 SQL 知识，且需逐个表进行配置，我建议将访问模式通用化，并编写一个 Python 脚本来生成 SQL，还可选择在脚本中直接执行这些 SQL。由于创建行访问策略主要有两种方式，我建议将这两种路径都涵盖在内。

首先，我们定义用于创建行访问策略，以及将该策略应用于数据表的参数字符串。我预期的一种常见模式是：除了需要一个或多个始终能访问所有行的角色之外，还需要一个映射表。

```
ROW_ACCESS_POLICY_SQL = """

CREATE ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.{table_name} AS

({input_cols_typed}) RETURNS BOOLEAN ->

{allowed_roles_clause}

{optional_or}

EXISTS (

SELECT 1 FROM {mapping_table}

WHERE {column_mappings_sql});

"""
```

接下来，是用于将策略应用于数据表的参数字符串。

```
APPLY_POLICY_SQL = """

ALTER TABLE {table_name}

ADD ROW ACCESS POLICY ACCOUNT_OBJECTS.ACCESS_POLICIES.{table_name}

ON ({input_cols_named});

"""
```

现在，我们可以定义函数的输入参数，并编写函数的文档字符串。由于该函数可能需要手动输入，因此在此处清晰地说明至关重要。

```python
def create_row_access_policy(
    table_name,
    input_columns,
    mapping_table,
    column_mappings,
    allowed_roles,
):
    """
    :param table_name: 数据表的全限定名称
    :type table_name: str
    : param input_columns: 策略的参数，格式为 [{'name':
        col_name, 'type': col_type},...]
    :type input_columns: list
    :param mapping_table: 用于映射值的全限定数据表名称
    :type mapping_table: str
    : param column_mappings: 目标表中的列名与映射表中匹配列的映射关系，格式为 [(target_col1,
        mapping_col1),]
    :type column_mappings: list
    : param allowed_roles: 无论何种逻辑都应被允许访问所有行的角色
    :type allowed_roles: list
    """
```

输入参数定义完成后，我们可以开始对其进行转换，以适应 SQL 语句中所需的结构。

```python
input_cols_named = ', '.join(x['name'] for x in input_columns)
input_cols_typed = ', '.join([x['name'] + ' ' + x['type'] for x in input_columns])
column_mappings_sql = '\nAND '.join([x[0] + ' = ' + x[1] for x in column_mappings])
allowed_roles_clause = '\nOR '.join(["CURRENT_ROLE() = '{r}'".format(r=x) for x in allowed_roles])
```

完成大部分转换工作后，我们可以将这些格式化后的字符串传入之前定义好的参数字符串中。

```python
access_policy_sql = ROW_ACCESS_POLICY_SQL.format(
    table_name=table_name,
    input_cols_typed=input_cols_typed,
    allowed_roles_clause=allowed_roles_clause,
    optional_or='OR ' if allowed_roles_clause else '',
    mapping_table=mapping_table,
    column_mappings_sql=column_mappings_sql,
)

apply_sql = APPLY_POLICY_SQL.format(
    table_name=table_name,
    input_cols_named=input_cols_named,
)
```

最后，我们可以返回生成的 SQL，并可选择直接在 Snowflake 上运行、将其写入 DDL 文件并纳入版本控制，或根据其他需求使用。

```python
return access_policy_sql, apply_sql
```

此脚本将与其他脚本一起，完整地包含在源代码中。

我们也可以使用类似的方法，为其他类型的行访问策略创建脚本。

#### 约束条件

在创建行访问策略时，我们面临一些限制和约束。当使用映射表时，我们无法同时使用 `IS_ROLE_IN_SESSION` 函数。在这种情况下，更好的做法是依赖于 `CURRENT_ROLE` 或 `ALL_AVAILABLE_ROLES` 等函数。另一个需要牢记的重点是，如果服务账户以非仅追加的方式填充数据表，我们需要确保该账户能够查看表中的所有行。这是因为许多操作（如更新值和对表去重）都需要读取权限。



### 第 13 章：行级权限与细粒度访问控制

#### 使用安全视图

我们可以使用安全视图来实现与行访问策略中行级访问控制类似的最终用户体验。行访问策略会直接过滤视图和表中的数据，而当我们使用视图时，由于需要从一个或多个表中提取数据（本质上会复制数据），因此必须确保充分保护源数据。为此，我建议将源表存储在只有极少数人能访问的原始模式中。需要注意的是，使用这种方法时，我们无法阻止视图的创建者查看敏感的源数据，这意味着对于更敏感的数据，行访问策略可能是更优的选择。

在介绍使用安全视图的示例之前，我们先来明确安全视图究竟是什么。对于标准视图，用户可能需要访问底层数据才能查询视图中的数据。但对于安全视图，情况则不同：底层数据会得到保护。安全视图还会向没有拥有权限的用户隐藏其定义 SQL。从图 13-8 中，我们可以看到如何通过为某个用户使用不同的模式，将源表与安全视图分离开来。

**图 13-8.** 安全视图从`schema_a`中的表中提取数据，`user_b`无法访问该表，但可以访问`schema_b`中的视图。

当我们为行级访问控制创建安全视图时，本质上是在构建一个或多个布尔语句，当这些语句求值为真时，对应的行就会被允许显示。这些语句将作为视图创建语句中`where`子句的一部分出现。

我们将再次解决上一节中遇到的相同问题，不过这次将使用安全视图。

##### 创建基础安全视图

在第一个示例中，我们有`PROD.SALES.SALES_NUMBERS`表，该表包含以下列：`sales_account_executive`和`q1_sales`。我们想要创建一个安全视图，使得只有销售客户主管本人才能看到自己的数据行。

我们可以通过如下方式，在`where`子句中使用布尔语句`CURRENT_USER() = SALES_ACCOUNT_EXECUTIVE`来创建安全视图：

```sql
CREATE SECURE VIEW PROD.SALES_VIEWS.SALES_NUMBERS_VIEW AS (
SELECT *
FROM
PROD.SALES.SALES_NUMBERS
WHERE CURRENT_USER() = SALES_ACCOUNT_EXECUTIVE
);
```

在这个场景中，我们将在另一个模式`SALES_VIEWS`中创建视图，该模式包含经过清理和安全处理的数据资产。正如上一节中使用行访问策略的情况一样，每位用户只能看到他们作为客户主管的那些行。

##### 使用映射表创建安全视图

接下来，我们将再次使用上一节中的表`PROD.SALES.SALES_QUOTAS`，该表包含以下列：`account_executive`、`region`和`quota`。我们将使用`PROD.SALES.AE_MGR_MAPPING`表进行权限管理，该表包含`account_executive`和`sales_manager`列。我们希望当前用户是销售经理时，才能在视图中看到对应的行。

```sql
CREATE SECURE VIEW PROD.SALES_VIEWS.SALES_QUOTAS_VIEW AS (
SELECT S.*
FROM PROD.SALES.SALES_QUOTAS S
INNER JOIN PROD.SALES.AE_MGR_MAPPINGS M
ON S.ACCOUNT_EXECUTIVE = M.ACCOUNT_EXECUTIVE
WHERE CURRENT_USER() = M.SALES_MANAGER
);
```

这里我们并非将映射表中的数据与输入变量进行比较，而是将其与原始表进行连接。然后，我们将映射表中当前用户与销售经理的映射逻辑添加到`where`子句中。

##### 创建更复杂的安全视图

在这个示例中，我们希望除了之前的逻辑之外，还允许销售负责人查看所有行。销售负责人使用`SALES_EXECS`角色来查看此类资产。由于当用户拥有`SALES_EXECS`角色**或**他们是经理时，我们希望在结果中显示该行，因此我们需要更新上一视图中的逻辑。如果使用内连接，会导致销售负责人无法看到任何数据。相反，我们将改为使用左连接，并将映射逻辑添加到`where`子句中。

```sql
CREATE SECURE VIEW PROD.SALES_VIEWS.SALES_QUOTAS_VIEW AS (
SELECT S.* FROM
PROD.SALES.SALES_QUOTAS S
LEFT JOIN PROD.SALES.AE_MGR_MAPPINGS M
ON S.ACCOUNT_EXECUTIVE = M.ACCOUNT_EXECUTIVE
WHERE CURRENT_USER() = M.SALES_MANAGER
OR CURRENT_ROLE() = 'SALES_EXECS'
);
```

在下一个示例中，我们希望基于此映射进行扩展，并额外加入区域总监。每位区域总监应能看到其区域内所有相关行。在上一节中，我们详细讲解了检查可用角色的逻辑，这里将直接使用该逻辑。

```sql
CREATE SECURE VIEW PROD.SALES_VIEWS.SALES_QUOTAS_VIEW AS (
SELECT S.* FROM
PROD.SALES.SALES_QUOTAS S
LEFT JOIN PROD.SALES.AE_MGR_MAPPINGS M
ON S.ACCOUNT_EXECUTIVE = M.ACCOUNT_EXECUTIVE
WHERE (CURRENT_USER() = M.SALES_MANAGER
OR CURRENT_ROLE() = 'SALES_EXECS'
OR (
ARRAY_CONTAINS('SALES_' || REGION::VARIANT,
PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY) AND
ARRAY_CONTAINS('SALES_DIRECTOR'::VARIANT,
PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY))
));
```

我们在`where`子句中通过`OR`连接了这个子句，这样它就不会影响现有的行权限设置，而仅仅是添加新角色的权限。

##### 创建 Python 脚本以生成安全视图

正如我们创建脚本来生成行访问策略的 SQL 一样，我们也可以创建脚本来创建安全视图。然而，正如我们在本节前面所见，安全视图通过程序化方式生成会稍微复杂一些。由于这里的子句可能会变得相当复杂，这对您的组织来说可能不那么有用。我个人在工作中发现了这种方法的需求，可以用来自动从输入数据生成安全视图，因此我将本部分内容收录于此。

就像我们定义参数化字符串来启动行访问策略的 Python 脚本一样，我们也可以在这里这样做。

```python
SECURE_VIEW_SQL = """

CREATE SECURE VIEW {database}.{schema}.{view} AS

(SELECT * FROM {table}

WHERE

{clauses});

"""
```

接下来，我们将定义输入。为此，我创建了一个函数，该函数将接受逻辑子句和一个允许的角色列表。如果需要，包装函数可以利用此函数从输入创建逻辑。

```python
def create_secure_view(
database,
schema,
view,
table_name,
logical_statements,
allowed_roles=[],
):
"""
:param database: 视图所在的数据库
:type database: str
:param schema: 视图所在的模式
:type schema: str
:param view: 视图的名称
:type view: str
:param table_name: 完全限定的表名
:type table_name: str
:param logical_statements: 一系列逻辑子句，将通过 OR 连接
:type logical_statements: list
:param allowed_roles: 无论逻辑如何都应有权限查看所有行的角色
:type allowed_roles: list
"""
```

现在我们可以开始转换逻辑。由于这是一个非常基础的函数，因此转换操作也很简单。

```python
allowed_roles_sql = '\nOR '.join(['CURRENT_ROLE() = ' + x for x
in allowed_roles])
clauses = '\n OR '.join(logical_statements)
if allowed_roles_sql:
clauses += '\nOR ' + allowed_roles_sql
```

最后，我们可以将转换后的子句放入我们的参数化字符串中。

```python
secure_view_sql = SECURE_VIEW_SQL.format(
database=database,
schema=schema,
view=view,
table=table_name,
clauses=clauses,
)
```

就是这样！与之前的脚本一样，此脚本将与其他脚本一起提供完整版本。

#### 技巧与建议



