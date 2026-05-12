# 除了前几节讨论的策略之外

除了前几节讨论的策略之外，我们还可以采取许多措施来简化行级权限管理流程。可以创建一些*用户自定义函数*（UDF），以简化行访问策略或安全视图中使用的查询。聚合统计结果将反映用户有权访问的行，因此可能不准确。在使用带有辅助角色的行级权限时，我们可能需要使用不同的函数来检查权限。

##### 用户自定义函数

创建几个与常见访问模式匹配的 UDF，可以大大简化创建行访问策略或安全视图的流程。我建议创建一个简单的 UDF，用于检查用户是否拥有某个特定角色。该函数可以在安全视图或行访问策略中被调用。

```
CREATE OR REPLACE FUNCTION IS_AVAILABLE_ROLE(role_name varchar)
RETURNS BOOLEAN
LANGUAGE SQL
AS $$
ARRAY_CONTAINS(role_name::variant, parse_json(current_available_roles())::array)
$$;
```

这个 UDF 的输入可以来自硬编码的角色，也可以来自列中的值。例如，结合前面例子中的区域，分析师可以简化逻辑。原始逻辑如下：

```
ARRAY_CONTAINS('SALES_' || REGION::VARIANT,
PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY) AND
ARRAY_CONTAINS('SALES_DIRECTOR'::VARIANT,
PARSE_JSON(CURRENT_AVAILABLE_ROLES())::ARRAY))
```

使用新函数后，逻辑变为：

```
IS_AVAILABLE_ROLE('SALES_' || REGION)
AND
IS_AVAILABLE_ROLE('SALES_DIRECTOR')
```

相比分析师费力地去使用系统函数，这种方法要友好得多。

##### 聚合统计

在查询带有行访问策略的表或带有行级权限的视图时，务必记住：聚合统计结果将反映用户或角色有权访问的行子集。如果一个表有 100 行，其中分析师有权限查看 50 行，当分析师运行`SELECT COUNT(*) FROM TEST_TABLE;`时，结果将是 50，而不是 100。如果他们在仪表板中包含这样的数字，那么每个用户看到的计数可能不同，从而造成混乱。如果必须使用聚合统计，最好在行级数据的上游创建一些汇总表或视图。

##### 使用辅助角色进行行级权限管理

当使用辅助角色时，用户可能不会花太多时间考虑自己的主要角色，而主要使用默认角色。因此，我们需要确保编写行级权限的方式与用户使用 Snowflake 的方式相匹配。如果你的组织使用辅助角色，那么使用 `CURRENT_ROLE` 函数可能就不太合适，而应尽可能依赖 `ALL_AVAILABLE_ROLES` 或 `IS_ROLE_IN_SESSION`。提醒一下，`IS_ROLE_IN_SESSION` 不能在使用了映射表的行访问策略中使用。除此之外，该函数是适用的。

#### 关键要点

正如我们在本章所见，我们有许多不同的方法可以实现行级访问控制。你的组织可以选择使用其中一种方法，或者部署混合解决方案可能更合适。我的组织选择采用混合方法：最敏感的数据由数据平台团队创建的行访问策略控制，而不太敏感的数据可以通过分析师创建的安全视图来保护。一如既往，没有唯一的完美解决方案。

在下一章中，我们将继续研究细粒度访问控制，将重点从保护行转移到保护列。以下是本章的关键要点：

-   行级权限对表或视图进行过滤，使每个用户只能看到一部分行。
-   我们可以通过逻辑、映射表或两者结合的方式创建行级权限。
-   行访问策略是创建行级权限的一种方式，它直接应用于表。
-   安全视图从更受限制的表或视图中提取数据，并对行进行过滤，以便不同用户可以看到不同的数据子集。
-   辅助角色意味着用户可能不会使用恰当的主要角色，因此我们需要使用不同的逻辑来检查访问权限。

---

### 第 14 章：列级权限与数据脱敏

在上一章中，我们介绍了行级权限。这意味着对表或视图的输出进行过滤，以便每个用户只能看到他们被允许看到的行子集。我们可以通过行访问策略，或者使用结合了逻辑和/或映射表的安全视图来实现这一点。在本章中，我们将介绍列级权限和数据脱敏，如图 14-1 所示。

***图 14-1.** Snowflake 中的访问控制层级*

如图 14-1 中的图表所示，我们已经到了 Snowflake 对象层级中访问控制的最后一层。在本章中，我们将介绍可用于创建列级访问控制的不同策略，以及如何更轻松地管理它。我们将讨论使用动态脱敏策略、安全视图和外部令牌化来创建这些权限。我们讨论的一些策略将与行级访问控制中使用的策略相似，而另一些则将是全新的。

#### 什么是列级权限？

列级权限是指我们控制哪些用户可以查看表或视图中的特定列。回顾一下行级权限，用户会接收到表中的一部分行。与行级权限不同，在列级权限中，我们不能简单地忽略结果中的某一列，因为 SQL 不允许这样做。当我们使用列级权限时，用户会接收到所有行；但是，某些列中的数据将被替换为空值、伪造值或令牌化值。在某些情况下，返回空值可能足以满足我们的业务场景。然而，在其他情况下，我们可能更喜欢看起来像真数据但并非如此的伪造值。另外，有时数据可能极其敏感，因此不应以其原始形式存储在 Snowflake 中。在任何情况下，原始列数据都不会在某些情况下返回给特定用户。

#### 为什么要使用列级权限？

由于列级权限允许我们隐藏整个列的数据，我们可以利用它来采用有针对性的方法来保护某些类型的数据，例如个人身份信息（PII）。我们可能需要这样做以遵守第 3 章讨论的法规要求，或者仅仅是因为我们关心数据隐私。一个可能受益于列级权限的数据集示例是来自员工管理系统的数据，其中包括敏感数据类型，如薪资信息、员工地址和出生日期。




我们可能决定，对于这个员工数据集，HR 主管可以为审计目的取消对薪资数据的屏蔽，但其他任何人都不能看到这些数据，包括可能需要处理该数据集的 HR 团队成员。处理此问题的最简单方法是屏蔽`salary`列以及所有包含敏感数据的其他列，这样 HR 团队成员可以操作表和视图，而不会接触到他们完成工作所不需要看到的信息。这样他们仍然能够以最小的障碍完成工作，同时该数据的暴露风险也很低。

使用列级权限可以保护我们最敏感的数据集，同时仍允许用户完成工作。这也使我们能够更精确地操作，并最大限度地降低数据泄露的风险，相比于将整个表或视图锁定，不让大多数用户访问。

#### 如何实现列级权限？

我们可以使用三种方法来实现列级权限：使用动态屏蔽策略、创建安全视图或使用外部令牌化。

外部令牌化是最安全的列级权限形式，因为源数据永远不会以其原始形式存储在 Snowflake 中，只存储令牌化后的数据。屏蔽策略是第二安全的。与行访问策略一样，屏蔽策略直接位于表或视图之上，这意味着源数据得到了保护。最后，还有安全视图，它不如前两种安全，但仍能提供屏蔽列的能力。正如我们在上一章中讨论的，安全视图本质上将数据复制到另一个对象，这意味着原始对象和安全视图都必须受到保护。我们还可以结合使用屏蔽策略和外部令牌化，通过外部函数对某些字段进行去屏蔽。

对于创建屏蔽策略和安全视图，与行级权限一样，我们可以使用逻辑语句或使用映射表来创建列级权限。这使我们的方法具有灵活性。在某些情况下，我们可能希望策略更难修改。在其他情况下，我们希望策略能够随着映射数据的更改而按需更新。这样我们就可以选择正确的方法来解决问题。然而，映射表在列级访问中是一种不太常见的模式。

![](img/index-183_1.png)

第 14 章 列级权限与数据屏蔽

#### 使用动态屏蔽策略

我们可以以与创建行访问策略非常相似的方式创建动态屏蔽策略。过程是相同的，不同之处在于屏蔽策略应用于表和视图中的列，而不是整个表和视图。首先，我们创建策略，该策略每次只接受一个列，然后可以使用`ALTER TABLE`语句将其应用于表或视图中的任意多个列。由于屏蔽策略是针对列或字段的，我们应该为不同类型的数据创建通用策略。

例如，我们可能希望以不同的方式屏蔽电子邮件和社会安全号码，因此创建`ssn_mask`和`email_mask`可能最有意义。由于某些类型的数据会出现在多个位置，我们可以在多个列上重复使用相同的屏蔽策略。由于我们预计会重复使用屏蔽策略，因此应注意遵循命名约定，并将所有屏蔽策略放在专用的模式中。

我们还需要确保向用户授予正确的访问权限。要创建访问策略，用户需要拥有对某个模式的`CREATE MASKING POLICY`权限。要应用屏蔽策略，必须在账户级别授予`APPLY MASKING POLICY`权限；在应用策略的角色与创建策略的角色不同的情况下，该角色还必须对屏蔽策略本身拥有`APPLY`权限。最后，该角色必须拥有对表的`OWNERSHIP`权限，才能修改该表以在一个或多个列上包含屏蔽策略。

#### 创建基本屏蔽策略




我们可以创建一个脱敏策略来遮蔽薪资数据，命名为 `SALARY_MASK`。该掩码会将薪资数据替换为空白单元格。我们将在图 14-2 所示的 `PROD.EMPLOYEES.SALARIES` 表上应用此掩码。

***图 14-2.** 来自 `PROD.EMPLOYEES.SALARIES` 的未脱敏数据，显示了三名员工的薪资*

![](img/index-184_1.png)

在将策略应用于表之前，我们必须谨慎地创建掩码，确保输入数据类型与输出数据类型一致：

```
CREATE MASKING POLICY PROD.ACCESS_POLICIES.SALARY_MASK AS
  (SALARY VARCHAR) RETURNS VARCHAR ->
  CASE
    WHEN CURRENT_ROLE() = 'HR_ADMIN' THEN SALARY
    ELSE NULL
  END;
```

现在，我们可以将此策略应用于 `PROD.EMPLOYEES.SALARIES` 表的薪资列，该表将员工与各自的薪资关联起来。Snowflake 一次只允许在一列上应用一个脱敏策略，如果尝试在一个已设置了脱敏策略的列上应用新策略，操作将报错，并保留原有的脱敏策略不变。

```
ALTER TABLE PROD.EMPLOYEES.SALARIES MODIFY COLUMN SALARY SET MASKING POLICY
  PROD.ACCESS_POLICIES.SALARY_MASK;
```

我们的策略将允许拥有 `HR_ADMIN` 角色的用户查看表中的所有数据，而使用其他角色查询该表的用户将看到薪资列被遮蔽。

对于没有此角色的用户，该表将显示为图 14-3 所示。

***图 14-3.** 非 `HR_ADMIN` 用户查询脱敏表的结果*

假设我们不希望策略仅返回空值，而是希望它显示为 `$XXX,XXX` 的格式。我们可以先解除列上的策略，更新策略，再将策略重新添加到列上。我们也可以直接原地修改策略。要解除、更改并重新添加策略，可以执行以下操作：

```
ALTER TABLE PROD.EMPLOYEES.SALARIES MODIFY COLUMN SALARY UNSET
  MASKING POLICY;
```

```
CREATE OR REPLACE MASKING POLICY PROD.ACCESS_POLICIES.SALARY_MASK AS
  (SALARY VARCHAR) RETURNS VARCHAR ->
  CASE
    WHEN CURRENT_ROLE() = 'HR_ADMIN' THEN SALARY
    ELSE '$XXX,XXX'
  END;
```

```
ALTER TABLE PROD.EMPLOYEES.SALARIES MODIFY COLUMN SALARY SET MASKING POLICY
  PROD.ACCESS_POLICIES.SALARY_MASK;
```

这样做的好处是，我们实际上可以创建一个新策略，并将此操作封装在事务块中，确保数据始终受到保护。要原地修改策略，可以执行以下操作：

```
ALTER MASKING POLICY PROD.ACCESS_POLICIES.SALARY_MASK SET BODY ->
  CASE
    WHEN CURRENT_ROLE() = 'HR_ADMIN' THEN SALARY
    ELSE '$XXX,XXX'
  END;
```

现在，当非 `HR_ADMIN` 用户查看此表时，他们将看到如图 14-4 所示的内容，而拥有 `HR_ADMIN` 角色的用户看到的视图则保持不变，仍为原始值。

***图 14-4.** 使用更逼真数据对薪资表进行脱敏后的结果*

有时，用看起来像真实数据的假数据替换敏感数据（如图 14-4 所示）会有所帮助，因为这可以向用户提示数据已被脱敏。我们也可以轻松地将其替换为 `'***REDACTED***'`，或者在原数据为字符串时，替换为关于如何访问该字段的说明。

![](img/index-186_1.png)

如果我们转向另一个数据集，例如包含员工电子邮件或电话号码的数据集，我们可以使用正则表达式来选择性地遮蔽某一列。例如，如果我们有包含电子邮件和电话号码数据的 `PROD.EMPLOYEES.CONTACTS` 数据集，如图 14-5 所示，我们可以对值进行部分遮蔽。

***图 14-5.** 包含员工电子邮件和电话号码的未脱敏 `PROD.EMPLOYEES.CONTACTS` 数据*

让我们创建一个名为 `EMAIL_MASK` 的掩码，它使用正则表达式来选取部分原始数据并遮蔽其余部分。

```
CREATE MASKING POLICY PROD.ACCESS_POLICIES.EMAIL_MASK AS
  (EMAIL VARCHAR) RETURNS VARCHAR ->
```



```sql
CASE WHEN CURRENT_ROLE = 'HR_ADMIN' THEN `EMAIL`
ELSE `REGEXP_REPLACE(EMAIL, '.+\@', '*****@')`
END;
```

我们也可以对电话号码列进行脱敏处理，只显示区号，其余部分隐藏。此脱敏规则假设所有电话号码的格式相同。

```sql
CREATE MASKING POLICY PROD.ACCESS_POLICIES.PHONE_MASK AS
(`PHONE` VARCHAR) RETURNS VARCHAR ->
CASE WHEN CURRENT_ROLE = 'HR_ADMIN' THEN `PHONE`
ELSE `SUBSTR(PHONE, 0, 5) || '***-****'`
END;
```

应用这些策略后，我们的数据集将如图 14-6 所示。

![图 14-6：对 PROD.EMPLOYEES.CONTACTS 表中的电子邮件和电话列进行部分脱敏的结果](img/index-187_1.png)

脱敏策略非常灵活，可以用于创建更复杂的逻辑来解决更复杂的问题；同时，它们也易于创建和应用。

#### 创建用于生成脱敏策略的 Python 脚本

我们可以轻松地创建一个 Python 脚本来生成脱敏策略，以便快速、简单且一致地创建这些策略。与我们编写的用于生成行访问策略的脚本类似，我们需要定义参数化的 SQL，用于创建策略和应用策略。

```python
MASKING_POLICY_SQL = """
CREATE MASKING POLICY PROD.ACCESS_POLICIES.{field_name}_MASK AS
({field_name} {field_type}) RETURNS {field_type} ->
CASE
{body}
END;
"""

APPLY_POLICY_SQL = """
ALTER TABLE {table_name}
MODIFY COLUMN {column_name}
SET MASKING POLICY PROD.ACCESS_POLICIES.{field_name};
"""
```

我们还可以额外定义一个辅助 SQL 块，帮助我们使用 `CURRENT_ROLE` 函数填充 `CASE WHEN` 语句。另一个选择是使用 `IS_GRANTED_TO_INVOKER_ROLE` 函数，该函数支持角色继承。

```python
WHEN_CLAUSE_SQL = "WHEN CURRENT_ROLE() = '{role}' THEN {return_val}"
```

现在，我们已经对 SQL 的需求有了概念，接下来可以定义函数的输入。我们还将添加一个详尽的文档字符串，说明输入数据的格式。

```python
def create_column_masking_policy(
    table_name,
    field_name,
    field_type,
    columns,
    role_mappings,
    allowed_roles,
    else_value,
):
    """
    :param table_name: 完全限定的表名
    :type table_name: str
    :param field_name: 值的类型，例如 'phone' 或 'email'
    :type field_name: str
    :param field_type: 该字段的 Snowflake 数据类型
    :type field_name: str
    :param columns: 要应用策略的列
    :type columns: list
    :param role_mappings: 角色及其返回值。例如：[{role: 'HR_ADMIN', 'return_val': 'phone'}]
    :type role_mappings: list
    :param allowed_roles: 应始终看到未脱敏列的角色
    :type allowed_roles: list
    :param else_value: 如果不属于允许的角色，应返回的值
    :type else_value: string
    """
```

在这个函数中，我们将按表逐个应用脱敏策略，但我们也可以轻松更改函数的输入方式，将列参数作为每个表的列列表包含进来。现在我们可以开始转换输入了。

```python
    for role in allowed_roles:
        role_mappings.append({
            'role': role,
            'return_val': field_name})

    when_clauses = '\n'.join([WHEN_CLAUSE_SQL.format(
        role=x['role'],
        return_val=x['return_val']) for x in role_mappings])

    else_case = 'ELSE ' + else_value
    body = when_clauses + '\n' + else_case
```

在这里，我们只是将允许的角色添加到逻辑语句列表中，以便能够以处理其他逻辑语句相同的方式处理它们。然后，我们将 `ELSE` 值添加到策略的主体中。我们可以将所有内容整合到脱敏策略创建 SQL 中。

```python
    mask_sql = MASKING_POLICY_SQL.format(
        field_name=field_name,
        field_type=field_type,
        body=body,
    )
```

要将策略应用于每个列，我们将遍历列表中的每个列，并将生成的 SQL 添加到一个列表中。

```python
    apply_sql = []
    for column in columns:
        apply_sql.append(APPLY_POLICY_SQL.format(
            table_name=table_name,
```



`column_name=column`,

`field_name=field_name`,

))

