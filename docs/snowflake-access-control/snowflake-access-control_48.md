# 第 14 章 列级权限与数据脱敏

现在，我们只需返回 SQL 语句。

```
return mask_sql, '\n'.join(apply_sql)
```

大功告成！该脚本将随本书的其他脚本一同提供。

#### JSON 数据脱敏

我们还可以使用脱敏策略对 JSON 列中的数据进行脱敏。为此，需要完成以下操作：首先，确保列中的 JSON 数据已被解析，而非以字符串形式存在。然后，创建一个 JavaScript UDF，并在脱敏定义中调用它。我们将遵循相同的步骤来创建和应用脱敏规则。

假设我们有一个名为 `PROD.TEST.JSON_DATA` 的表，其中包含一个名为 `value` 的列，该列存储的是包含 JSON 数据的字符串。JSON 数据包含三个键：`name`、`age` 和 `phone_number`。我们希望对 `phone_number` 进行脱敏。首先，需要对数据进行预处理，使其符合正确格式。

```
CREATE TABLE PROD.TEST.PARSED_JSON_DATA AS (
SELECT PARSE_JSON(VALUE) AS VALUE
FROM JSON_DATA
);
```

接下来，创建用于脱敏 `phone_number` 的 JavaScript UDF。

```
CREATE FUNCTION PROD.FUNCTIONS.PHONE_NUMBER_JSON_MASK (V VARIANT)
RETURNS VARIANT
LANGUAGE JAVASCRIPT
AS
$$
if ("phone_number" in V) {
   V["phone_number"] = "**REDACTED**"
}
return V;
$$;
```

现在我们有了一个可用于创建脱敏策略的函数。

```
CREATE MASKING POLICY PROD.ACCESS_POLICIES.PHONE_NUMBER_JSON_MASK AS
(VALUE VARIANT) RETURNS VARIANT ->
  CASE WHEN CURRENT_ROLE = 'ADMIN' THEN VALUE
  ELSE PROD.FUNCTIONS.PHONE_NUMBER_JSON_MASK(VALUE)
END;
```

然后，将此脱敏策略应用于包含 JSON 数据的列。

```
ALTER TABLE PROD.TEST.PARSED_JSON_DATA ALTER COLUMN VALUE SET MASKING
POLICY PROD.ACCESS_POLICIES.PHONE_NUMBER_JSON_MASK;
```

至此，操作完成。现在，任何电话号码数据都会被显示为 `'**REDACTED**'`。

#### 约束条件

从具有列级安全的表中提取数据时，请注意：使用这些数据创建的任何表都将继承创建角色所拥有的访问级别。

这意味着，如果创建下游表的角色有权访问所有未脱敏的列，则生成的表将包含所有未脱敏的数据。在这种情况下，建议同时对结果列进行脱敏。反之亦然：如果某个角色无权访问未脱敏的数据，并创建了下游表，则该表中的数据将是已脱敏的，而非原始未脱敏数据。

#### 使用安全视图

我们可以像在行级访问控制中那样，使用安全视图来实现列级访问控制。在之前创建用于行级访问控制的视图时，我们在 `WHERE` 子句中使用了语句来筛选用户有权访问的行集。对于列级访问控制，我们需要调整选择列的方式。为此，我们将在 select 子句中大量使用 `CASE` 语句。

请注意，既然我们使用安全视图来处理此问题，除了要保护拉取到安全视图中的数据外，还需确保充分保护源数据。

##### 创建基本安全视图

我们将沿用上一节中关于脱敏策略的相同示例，但这次会使用安全视图来解决这些问题。

回顾一下，安全视图会隐藏视图的定义，并阻止某些可能向用户暴露数据的优化，因此非常适合用于访问控制。我们有一个名为 `PROD.EMPLOYEES.SALARIES` 的表，其中包含薪资数据。该表包含 `employee_name`、`job_title` 和 `salary` 列。我们将对 `salary` 列进行脱敏，使得只有拥有 `HR_ADMIN` 角色的用户才能查看未脱敏的数据。

```
CREATE SECURE VIEW PROD.EMPLOYEES_CLEANED.SALARIES AS (
SELECT
  EMPLOYEE_NAME,
  JOB_TITLE,
  CASE WHEN CURRENT_ROLE() = 'HR_ADMIN' THEN SALARY
  ELSE NULL
  END AS SALARY_MASKED
FROM PROD.EMPLOYEES.SALARIES
);
```


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


在此实例中，我也将列重命名为 `salary_masked`，以向用户表明此数据已被屏蔽，他们可能无法看到源数据。我们可以通过更改该 `CASE` 语句的值，轻松地将其改为返回 `$XXX,XXX` 这样的值，而不是空值。

```sql
CREATE SECURE VIEW PROD.EMPLOYEES_CLEANED.SALARIES AS (
SELECT
  EMPLOYEE_NAME,
  JOB_TITLE,
  CASE WHEN CURRENT_ROLE() = 'HR_ADMIN' THEN SALARY
       ELSE '$XXX,XXX'
  END AS SALARY_MASKED
FROM PROD.EMPLOYEES.SALARIES
);
```

这没什么特别的，但它表明，操作返回值与创建掩码策略时一样简单。

## 第 14 章 列级权限与数据脱敏

我们要讲解的下一个示例是针对 `PROD.EMPLOYEES.CONTACTS` 表的，该表包含 `employee_name`、`email` 和 `phone` 列。我们要对电子邮件进行脱敏，使得没有 `HR_ADMIN` 角色的用户只能看到域名部分；同时还要对电话号码进行脱敏，让这些用户只能看到区号。

```sql
CREATE SECURE VIEW PROD.EMPLOYEES_CLEANED.CONTACTS AS (
SELECT
  EMPLOYEE_NAME,
  CASE WHEN CURRENT_ROLE() = 'HR_ADMIN' THEN EMAIL
       ELSE REGEXP_REPLACE(EMAIL, '.+\@', '*****@')
  END AS EMAIL,
  CASE WHEN CURRENT_ROLE() = 'HR_ADMIN' THEN PHONE
       ELSE SUBSTR(PHONE, 0, 5) || '***-****'
  END AS PHONE
FROM PROD.EMPLOYEES.CONTACTS
);
```

我们可以轻松地同时对多个列进行脱敏。通过将这些语句包含在 `WHERE` 子句中，我们也可以同时轻松地结合行级逻辑。由于这些条件会同时被评估，我们无需担心此视图中被脱敏的值会干扰行级访问控制。

##### 创建 Python 脚本以生成安全视图

如果我们认为这会花费一些时间，可以创建一个 Python 脚本来更轻松地生成这些视图。由于我们需要在 `SELECT` 子句中有选择性地对每个列进行脱敏，我们要么需要在代码中存储每个表的配置，要么需要从 Snowflake 中提取这些数据。我们假设有一个函数能够返回 Snowflake 实例中某个表的列，这样我们就不必为脚本的目的而重新创建它了。

我们要做的第一件事是定义参数化的 SQL。我们只需要一个 SQL 查询来创建视图。

```python
SECURE_VIEW_SQL = """
CREATE SECURE VIEW {database}.{schema}.{view} AS
(SELECT
  {columns}
FROM {table}
);
"""
```

现在，我们可以为函数定义输入，并包含对参数格式的描述。

```python
def create_secure_view(
    database,
    schema,
    view,
    table_name,
    column_role_mappings,
):
    """
    :param database: 视图所在的数据库
    :type database: str
    :param schema: 视图所在的模式
    :type schema: str
    :param view: 视图的名称
    :type view: str
    :param table_name: 表的全限定名称
    :type table_name: str
    :param column_role_mappings: 列及其输出角色映射，例如：
           {'email': {'role_maps': [{'role': 'HR_ADMIN', 'return_val':
           'email'}], 'else': 'NULL'}}
    :type logical_statements: dict
    """
```

我们也可以轻松地将 `database` 和 `schema` 拆分成两个独立的参数，这样我们可以指定源数据库和模式，以及目标数据库和模式，而不是假设它们相同。接下来，我们需要执行转换步骤。这比行级访问要复杂一些，因为我们需要指定每一个列，并且只对有脱敏需求的列替换逻辑。

```python
cols = get_table_columns(database, schema, table_name)
select_clause = []
for col in cols:
    if column_role_mappings.get(col):
        col_logic = ['CASE ']
        mappings = column_role_mappings.get(col).get('role_maps')
        for mapping in mappings:
            col_logic.append(
                'WHEN CURRENT_ROLE() = {r} THEN {v}'.format(
                    r=mapping['role'],
                    v=mapping['return_val']))
        col_logic.append('ELSE {v}'.format(
            v=column_role_mappings.get(col).get('else', 'NULL')))
        col_logic.append('END AS {c}'.format(c=col))
        select_clause.append('\n'.join(col_logic))
    else:
```



