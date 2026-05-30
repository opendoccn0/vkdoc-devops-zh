# 8. 编程

一本关于数据库的书如果不包含编程元素是不完整的。然而，我不会教你如何编写 SQL；我假设你已经会了。我也不会向你逐一介绍 Snowflake 在此方面提供的每一项功能。相反，我将向你展示 Snowflake 中更有用的一些元素示例，特别是那些与你可能更熟悉的传统关系数据库管理系统（RDBMS）有所不同的部分。

## 创建新表

在 Snowflake 中有几种创建新表的方法。了解它们很有价值，因为每种方法都针对不同的使用场景提供了解决方案。

### 通过 Like 创建表

`CREATE TABLE LIKE` 命令使用现有表中的以下内容创建一个新表：

* 列名

* 默认值

* 约束

重要的是，它不会复制任何数据，因此速度非常快。它创建了原始表的一个精确外壳。这在各种使用场景中都非常方便，尤其是当你需要快速轻松地在另一个模式中创建表时。

过去你可能使用 `SELECT....INTO` 配合 `WHERE 1=2`（或类似方法）来完成此操作。这在例如 SQL Server 中会执行类似的操作，尽管约束条件不会被包含进来。

以下代码展示了如何使用 `CREATE TABLE LIKE` 语法：

```sql
//CREATE TABLE LIKE 示例数据
CREATE OR REPLACE TABLE STAGE.LOAD_CUSTOMER
LIKE SNOWFLAKE_SAMPLE_DATA.TPCDS_SF100TCL.CUSTOMER;
```

### 通过 Select 创建表

`CREATE TABLE AS SELECT` 命令是一个更灵活的选项。它允许你通过使用 SQL `SELECT` 查询来定义结构，从而创建一个表。这意味着你可以：

* 从现有表创建包含所有列和行的表

* 从现有表创建包含部分列和/或行的表

* 通过更改现有表的列名和数据类型来创建表

* 通过连接其他表来创建表

以下代码展示了如何使用 `CREATE TABLE AS SELECT` 语法。在这段代码中，你只是将行数限制为 100 行，但你可以在任何有效的 SQL 语句中连接表并添加 where 子句。

```sql
//CREATE TABLE AS SELECT 示例数据
CREATE OR REPLACE TABLE STAGE.LOAD_CUSTOMER
AS
SELECT C_CUSTOMER_ID
FROM SNOWFLAKE_SAMPLE_DATA.TPCDS_SF100TCL.CUSTOMER
LIMIT 100;
```

### 创建表克隆

当您想要创建一个与源表具有相同列定义*并且*包含相同数据的新表时，可使用此命令。这里的关键点在于，尽管新表会包含所有数据，但实际上并没有复制任何数据，因为它在幕后利用了克隆技术。

此命令还允许您在特定时间点创建表。这对于测试目的非常有用。例如，您可能需要重现生产环境中发现的错误，这需要您拥有一组错误发生*之前*状态的表。使用 `CREATE TABLE CLONE` 命令是实现此目的的方法之一。

以下代码展示了如何使用 `CREATE TABLE CLONE` 语法：

```sql
//CREATE TABLE CLONE
CREATE OR REPLACE TABLE STAGE.LOAD_CUSTOMER_V2
CLONE STAGE.LOAD_CUSTOMER;
```

### 复制授权

作为上述 `CREATE TABLE` 命令的一部分，您可以可选地使用 `COPY GRANTS` 命令。这将继承您所克隆的表上的任何现有权限。但是，它不会继承任何未来的授权。在重新创建克隆对象上的权限时，这可以节省大量时间，尤其是在权限需要完全相同时。

以下是添加了 `COPY GRANTS` 命令后的三个相同示例：

```sql
//CREATE TABLE LIKE SAMPLE DATA
CREATE OR REPLACE TABLE STAGE.LOAD_CUSTOMER
LIKE SNOWFLAKE_SAMPLE_DATA.TPCDS_SF100TCL.CUSTOMER
COPY_GRANTS;
//CREATE TABLE AS SELECT SAMPLE DATA
CREATE OR REPLACE TABLE STAGE.LOAD_CUSTOMER
COPY GRANTS
AS
SELECT C_CUSTOMER_ID
FROM SNOWFLAKE_SAMPLE_DATA.TPCDS_SF100TCL.CUSTOMER
LIMIT 100;
//CREATE TABLE CLONE
CREATE OR REPLACE TABLE STAGE.LOAD_CUSTOMER_V2
CLONE STAGE.LOAD_CUSTOMER
COPY GRANTS;
```

## 存储过程

多年来，在传统数据库中使用存储过程一直是开发的基石。在云数据库出现之前，我多年来参与的大多数数据库项目都基于存储过程，而且理由充分。

它们将业务逻辑封装在代码中并存储在一个地方，促进模块化的开发方法和可重复性。如果未来逻辑发生变化，这便于维护。您只需在一个地方更改，而无需在整个数据库中搜索代码。此外，它们比简单地将 SQL 代码嵌入应用程序更安全，因为存储过程可以接收输入和输出参数、重用查询缓存计划等。

因此，当 Snowflake 作为新秀登场时，数据库开发人员问的第一个问题就是：“它支持存储过程吗？”销售员说：“是的，当然支持。”开发人员们松了一口气，认为他们的数据库迁移会变得轻而易举。“它们是用 JavaScript 编写的，”销售员补充道。“什么？抱歉，我以为我听错了。你说的是 JavaScript 吗？！”首席开发员问道。“是的，没错，”销售员说。当时每个开发者脸上那种难以置信的表情——他们原以为 JavaScript 是 Web 开发者的专属——真是令人难忘！

这就是我记得的关于这一点我与 Snowflake 的第一次会议。好几个人都告诉我，他们第一次了解到 Snowflake 中的存储过程时，也有过类似经历。

虽然与其他数据库技术相比，Snowflake 提供的绝大多数功能易于上手和使用，但存储过程给人的感觉像是事后才想到的补充，这真的很令人失望。它们不仅是用 JavaScript 编写的，而且调试功能非常有限，让你作为开发者花费大量时间试图确保引号数量正确。我只能希望这能成为产品开发路线图上的一个改进点。

在从较传统的 RDBMS（例如 SQL Server）迁移时，使用存储过程功能的需求会经常出现。企业通常投入了大量时间和精力来建设他们的数据仓库及其相关的存储过程，因此他们自然希望将代码移植到 Snowflake。

对于 JavaScript，其实无需过于担心。我绝非 JavaScript 专家，你也不需要成为专家。你只需要掌握使用的诀窍即可。Snowflake 使用的 JavaScript 非常基础。例如，你不能在存储过程中引用第三方库。主要来说，你只需要 JavaScript 元素作为 SQL 的封装器。SQL 在封装器内部通过调用 JavaScript API 中的函数来执行。希望本节内容能有助于为你揭开这个主题的神秘面纱！

有趣的是，名称相同但输入参数不同的存储过程会被视为不同的对象。你指定的每个输入参数都必须关联一个数据类型。

存储过程支持过程逻辑，例如分支和循环。你还可以创建动态 SQL 语句，并在 JavaScript API 中运行它们。

以下代码片段展示了将你的 SQL 代码封装起来所需的最基本的代码元素：

```sql
CREATE OR REPLACE PROCEDURE sample_stored_procedure()
returns float not null
language javascript
as
$$
var sql = `

`
var stmt = snowflake.createStatement({sqlText: sql});
var result = stmt.execute();
return result;
$$;
```

让我们分解这段代码以便更详细地理解它。如前所述，存储过程可以返回一个值。这行代码告诉过程返回一个 `float` 类型的值，并且该值不能为空：

```sql
returns float not null
```

接下来是语言行，目前只能设置为 JavaScript：

```sql
language javascript
```

你设置一个名为 `sql` 的变量，它将包含要执行的 SQL 语句。有时无法将一条 SQL 语句放在一行内，而 JavaScript 会将新行视为语句的结束。为了解决这个问题，可以使用 JavaScript 技巧，例如反引号（通常位于键盘左上角 ESC 键下方）。

```javascript
`

`
```

接下来，你将 `sql` 变量传递给 `snowflake.createStatement()` 函数。这个函数是 JavaScript API 的一部分。

```javascript
var stmt = snowflake.createStatement({sqlText: sql});
```

你执行 SQL 语句，并将输出赋值给一个名为 `result` 的变量。

```javascript
var result = stmt.execute();
```

最后，你返回结果。

```
return result;
```

以上就是创建一个基础存储过程所需的所有内容。如果一开始将 JavaScript 用作封装器，事情会容易得多。

## 用户自定义函数

这个概念应该比较熟悉，因为它与其他的 RDBMS 非常相似。Snowflake 中有两种主要类型的函数：

*   **标量函数**：为每个输入值返回一个输出值。

*   **表格函数**：为每个输入行返回一个包含零行、一行或多行的表。

函数可以用 SQL 或 JavaScript 编写。Java 最近被引入作为第三种选择。在撰写本文时，它还处于预览模式，因此我不会详细讨论。

除非你希望在函数中进行任何分支或循环操作，否则通常你会使用 SQL。这时，你可以使用 JavaScript 来提供更大的灵活性。

### 标量函数

以下是一个标量函数的示例。在此示例中，该函数返回π的值：

```
//简单的用户自定义标量函数
CREATE OR REPLACE FUNCTION PI_UDF()
RETURNS FLOAT
AS '3.141592654::FLOAT';
SELECT PI_UDF();
```

现实生活中标量函数的一个典型例子可能是在净销售额上添加销售税。这是确保你不会在整个数据库中硬编码销售税率的常见方式。

如果销售税率发生变化（相信我，它确实会，而且一直在变！），那么在数据库中追溯查找它存在的位置将变成一项巨大的侦探工作。更好的做法是将其保存在一个地方，而函数正是理想之选。以下代码展示了一个示例：

```
//带有输入参数的简单用户自定义标量函数
CREATE OR REPLACE FUNCTION ADD_SALES_TAX(NET_SALES FLOAT)
RETURNS FLOAT
AS 'SELECT NET_SALES * 1.1';
//创建一个简单表来存储净销售额值
CREATE OR REPLACE TABLE SALES
(NET_SALES DECIMAL);
INSERT INTO SALES
SELECT 132.21
UNION
SELECT 21.00
UNION
SELECT 2837.33
UNION
SELECT 99.99
;
//调用函数
SELECT NET_SALES, ADD_SALES_TAX(NET_SALES)
FROM SALES;
```

### 表函数

表函数非常强大。顾名思义，它们不是像标量函数那样只返回单个值，而是以表格格式返回一个结果集。

作为我在 Snowflake 之上开发的应用程序的一部分，我需要能够将客户 ID 传递给函数，并返回客户的地址。

实现此目的的一种方法是使用表函数，如下代码所示：

```
//创建表函数
CREATE OR REPLACE FUNCTION GET_ADDRESS_FOR_CUSTOMER(CUSTOMER_ID VARCHAR(16))
RETURNS TABLE (STREET_NUMBER VARCHAR(10), STREET_NAME VARCHAR(60), CITY VARCHAR(60), STATE VARCHAR(2), ZIP VARCHAR(10))
AS 'SELECT CA_STREET_NUMBER, CA_STREET_NAME, CA_CITY, CA_STATE, CA_ZIP
FROM SNOWFLAKE_SAMPLE_DATA.TPCDS_SF100TCL.CUSTOMER CUST
LEFT JOIN SNOWFLAKE_SAMPLE_DATA.TPCDS_SF100TCL.CUSTOMER_ADDRESS ADDR ON CUST.C_CURRENT_ADDR_SK = ADDR.CA_ADDRESS_SK
WHERE C_CUSTOMER_ID = CUSTOMER_ID';
//调用表函数
SELECT STREET_NUMBER, STREET_NAME, CITY, STATE, ZIP
FROM TABLE(GET_ADDRESS_FOR_CUSTOMER('AAAAAAAAFMHIAGFA'));
```

## SQL 变量

无需我多言，你也知道变量在编程中不可或缺！要在 Snowflake 中处理变量，有三个特定的 DDL 命令可用：

- `SET`：用于初始化变量

- `UNSET`：用于删除或移除变量

- `SHOW VARIABLES`：用于查看当前会话中的变量

要初始化变量，你可以在 SQL 中使用 `SET` 命令，如下所示：

```
SET sales_schema = 'sales';
```

你也可以同时设置多个变量值，如下所示：

```
SET (sales_schema, finance_schema) = ('sales', 'fin');
SET (sales_schema, finance_schema) = (SELECT 'sales', 'fin');
```

值得注意的是，如果你从应用程序连接到 Snowflake，可以通过在连接字符串中传递参数来初始化变量。

要在你的 SQL 代码中引用变量，需要在值前加上 `$` 符号，如下所示：

```
SELECT $min;
```

你不仅可以使用变量替换常量，还可以将其用作标识符，例如数据库名、模式名和表名。要这样使用变量，你需要向 Snowflake 明确你的意图。你需要将变量名包裹在 `IDENTIFIER()` 内，如下所示：

```
//使用标识符
USE SNOWFLAKE_SAMPLE_DATA;
SET TPC_DATE_DIM = 'TPCDS_SF100TCL.DATE_DIM';
SELECT *
FROM identifier($TPC_DATE_DIM);
```

要查看当前会话中定义的变量，可以使用 `SHOW VARIABLES` 命令。

值得注意的是，变量的作用域局限于一个会话，因此当用户结束其会话时，所有变量都会被删除。这意味着当前会话之外的任何内容都无法访问这些变量。要显式删除一个变量，可以运行 `UNSET` 命令。

以下示例综合了这些概念：

```
//设置变量
SET (min, max) = (30, 70);
SELECT $min;
CREATE OR REPLACE TABLE EMPLOYEE
(EmploymentID number,
AGE INT,
Salary number);
INSERT INTO EMPLOYEE
SELECT 1234, 18, 15000
UNION
SELECT 432, 28, 30000
UNION
SELECT 7462, 23, 17500
UNION
SELECT 8464, 37, 32000
UNION
SELECT 7373, 52, 44000;
//使用变量执行 SELECT 语句
SELECT AVG(salary)
FROM EMPLOYEE
WHERE AGE BETWEEN $min AND $max;
//显示变量
SHOW VARIABLES;
//删除变量
UNSET (min, max);
//显示变量
SHOW VARIABLES;
```

## 事务

让我们用一个关于事务的简短部分来总结这个话题。事务是一个语句，或者更典型地，是作为单个单元针对数据库执行的一组 SQL 语句。这允许你在事务中组织代码以确保数据库的完整性。

一个经典的例子是在两个银行账户之间转账。逻辑过程如下：

1.  检查客户是否有足够的资金进行银行转账。

    1.  如果没有，中止事务并向客户返回错误。

    2.  如果有，从客户账户中扣除资金。

2.  将来自客户账户的资金存入接收账户。

如果存入接收账户的操作返回错误，你肯定不希望从客户账户中扣除资金。为了防止这种情况，你将步骤 1 和 2 的语句包含在一个事务中。这提供了在事务中任何部分失败时回滚并撤销事务的机会。

默认情况下，Snowflake 的 `AUTOCOMMIT` 设置为开启。这意味着每个包含 DDL 或 DML 的 SQL 语句在失败时都会自动提交或回滚。这被称为隐式事务。

在上面的银行账户示例以及许多其他场景中，你将希望一组 SQL 语句作为一个整体要么全部成功，要么全部失败，从而确保数据库中数据的完整性得以维持。在这种情况下，你将需要使用显式事务。这意味着将构成你事务的 SQL 命令封装在 `BEGIN TRANSACTION` 和 `COMMIT` 或 `ROLLBACK TRANSACTION` 块内，如下面的伪代码所示：

```
BEGIN TRANSACTION
SQL STATEMENTS GO HERE
IF SUCCESSFUL
COMMIT TRANSACTION
ELSE
ROLLBACK TRANSACTION
```

### 存储过程中的事务

事务可以位于存储过程内部，存储过程也可以位于事务内部。但是，你不能（可能也不想）在一个存储过程中开始一个事务，然后在另一个存储过程中结束它。

记住事务特定于其运行所在的连接是有帮助的。执行一个存储过程会创建它自己的事务，因此你不能开始一个事务，然后调用一个试图提交和回滚同一事务的存储过程。

然而，你可以有选择地选择将哪些 SQL 语句包含在存储过程中，如下面的伪代码所示：

```
CREATE PROCEDURE STORED_PROC_NAME()
AS
$$
...
SQL STATEMENT HERE;
BEGIN TRANSACTION;
SQL STATEMENTS HERE;
COMMIT;
$$
```

你也可以将存储过程的调用包装在事务中，如下所示：

```
CREATE PROCEDURE STORED_PROC_NAME()
AS
$$
...
SQL STATEMENT A;
SQL STATEMENT B;
SQL STATEMENT C;
$$;
BEGIN TRANSACTION;
CALL STORED_PROC_NAME();
COMMIT;
```

如果在存储过程执行后运行了 `COMMIT`，那么存储过程中的所有语句也会被提交。如果你回滚事务，这也会回滚所有语句。

上面的示例等同于运行一组包裹在事务中的 SQL 语句，如下所示：

```
BEGIN TRANSACTION;
SQL STATEMENT A;
SQL STATEMENT B;
SQL STATEMENT C;
COMMIT TRANSACTION;
```