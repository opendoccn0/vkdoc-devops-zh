# 9. 在 Snowflake 中查询和克隆数据

在本章中，我们将演示如何在`Snowflake Data Cloud`中查询和克隆数据。我们将提供`SQL`查询示例，向你展示如何从`Snowflake`中的表和视图的数据中获取所需信息。你还将学习如何在`Snowflake`内克隆数据，这是其关键差异化功能之一。

`Snowflake`网页界面中的`Snowflake Worksheets`是我们演示查询和克隆数据的地方。在第[4]章中，我们介绍了`Classic Console Worksheets`，在第[5]章中，我们介绍了`Snowsight Worksheets`。你可以从网页界面、`SnowSQL`（`Snowflake`命令行界面）、第三方`BI`工具以及任何连接器执行`Snowflake SQL`查询。

`Snowflake`遵循美国国家标准学会（ANSI）的结构化查询语言（SQL）标准。如果你已经习惯了标准的`ANSI SQL`查询，那么对于你来说，过渡到在`Snowflake`中查询和分析数据应该很简单。此外，`Snowflake`拥有自己的一套函数，极大地有助于更快地分析数据。我们发现，以前使用过其他关系数据库管理系统（RDBMS）的数据专业人员发现，过渡到在`Snowflake Data Cloud`中查询和分析数据非常容易。

## SQL 基础

`SQL`代表结构化查询语言，于 1974 年首次引入。`SQL`旨在管理`RDBMS`中存在的数据。`SQL`可以进一步分类为：

*   数据定义语言（DDL）：`DDL`语句用于定义、更改或删除对象的结构。以下是数据库表的`DDL`示例：

*   数据修改语言（DML）：`DML`语句用于查询或操作数据库对象内部的数据。以下是`DML`语句的示例：

```
CREATE TABLE 
ALTER TABLE 
DROP TABLE 
```

*   数据控制语言（DCL）：`DCL`语句用于控制对`RDBMS`或数据库对象中数据的访问。第[6]章中涵盖的`Snowflake`示例是`DCL`。在`ANSI SQL`中，你可以将以下语句定义为`DCL`：

```
SELECT ... FROM  WHERE ...
INSERT INTO  VALUES ...
UPDATE  SET ... WHERE ...
DELETE FROM  WHERE ...
```

```
GRANT SELECT,INSERT,UPDATE,DELETE on 
REVOKE SELECT,INSERT,UPDATE,DELETE on 
```

现在，我们已经了解了`ANSI SQL`语句的大致分类，接下来让我们看看如何入门并在`Snowflake`中编写第一个`SELECT`语句。在`Snowflake`中，我们可以将简单的`SELECT SQL`格式化为如下所示：

```
SELECT 
FROM 
WHERE 
```

`SELECT`子句定义了哪些列将成为查询结果输出的一部分。`FROM`子句指定了`SQL`将从中选择数据记录的表或视图名称，而`WHERE`子句定义了数据记录必须满足的条件。`WHERE`子句的作用类似于过滤器。图[9-1]显示了`Snowflake`中简单的`SELECT`、`FROM`和`WHERE`子句的代码示例。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig1_HTML.png](img/513783_1_En_9_Fig1_HTML.png)

图 9-1

Snowflake 中的 SELECT 示例语句

现在，让我们快速概述一下可用于更高级数据用例的不同`Snowflake SQL`子句。

### 连接（Joins）

我们所需的数据有时并不存在于一个表中。在这种情况下，我们需要基于一个或多个共同列来组合、连接或关联两个表，并选择我们需要的列。有五种类型的连接，每种连接的工作方式不同，并返回不同的结果。

在下文中，你可以看到`INNER JOIN`、`LEFT OUTER JOIN`、`RIGHT OUTER JOIN`、`FULL OUTER JOIN`和`CROSS JOIN`的用法：

```
SELECT

FROM
Table_Name1 [INNER|LEFT OUTER|RIGHT OUTER|FULL OUTER|CROSS]
JOIN Table_Name2 on 
WHERE

```

### 子查询（Subquery）

你可以使用子查询的概念将一个`SQL`查询的输出用于另一个`SQL`查询。一个`SQL`查询可以嵌套在另一个`SQL`查询中，并且这些`SQL`查询通过关系运算符、`IN`或`NOT IN`子句连接。嵌套的`SQL`查询称为子查询。在大多数情况下，你可以使用`JOIN`子句重写子查询；然而，在某些用例中，子查询有助于定义必要的执行层次结构。

### 公用表表达式 (CTE)

继续我们之前的子查询示例，假设你需要在一个 SQL 语句中多次使用*同一个*子查询。如果你将完全相同的子查询重写 n 次，数据库将执行该同一子查询 n 次，从而浪费资源并花费更多时间。此外，对所有子查询进行共同的修改也十分繁琐。公用表表达式 (CTE) 帮助我们缓解了这些挑战。通过使用 `WITH` 子句，你可以定义一个公用表表达式，然后在主 SQL 查询中像引用表一样引用 CTE 的输出。

> **提示**

> 可以在 `SELECT` 之前使用多个 `WITH` 子句。但是，`WITH` 子句不能包含前向引用。此外，你可以在大多数 DML 中使用 `WITH` 子句，但（目前）还不能在 DDL 中使用。

强烈建议在处理表自连接和递归连接（主要用于层级数据场景）时使用 CTE。CTE 降低了复杂性，并使代码更易于维护。

`WITH` 子句位于 `SELECT` 子句之前。在下面的代码示例中，你可以看到 CTE 提供的优势：

```
WITH CTE_Sample as
(
SELECT AVG(x) as Needed_Avg_Value
FROM table4
[Join Condition(s) with ]
WHERE

)
// 从表 1 中，我们需要 C1 与 Needed_Avg_Value 相同的记录
SELECT c1, c2
FROM table1 WHERE c1 = (SELECT Needed_Avg_Value
FROM CTE_Sample)
UNION
// 从表 2 中，我们需要 C1 大于 Needed_Avg_Value 的记录
SELECT c1, c2
FROM table2 WHERE c1 > (SELECT Needed_Avg_Value
FROM CTE_Sample);
```

### GROUP BY 和 HAVING

你可以使用 `GROUP BY` 子句对一组记录应用聚合函数。`GROUP BY` 子句定义了将这些记录分组为每组一条记录的条件。`HAVING` 子句应用于聚合函数，用于过滤已分组的记录。

> **提示**

> `HAVING` 和 `WHERE` 子句都会过滤记录，但发生在不同阶段。`WHERE` 子句在应用 `GROUP BY` 子句之前过滤记录，而 `HAVING` 子句则应用于这些已分组的记录之上。

### 时间旅行 (Time Travel)

在 Snowflake 中，你可以查询表等数据库对象的历史状态或数据。你能回溯查询多久取决于 `DATA_RETENTION_TIME_IN_DAYS` 对象参数的值。你可以使用 `AT|BEFORE` 关键字来定义查询应运行的历史时间戳。

### ORDER BY

使用 `ORDER BY` 子句，你可以定义查询结果的排序方式。

除了 `ORDER BY` 关键字，你还需要定义应用排序的列以及排序选项——升序或降序。

### MATCH_RECOGNIZE

`MATCH_RECOGNIZE` 是 Snowflake 中的一项高级功能，允许你定义一种模式，并从表中选择与所定义模式匹配的记录。例如，你可以定义模式来识别消费行为或网站页面使用情况。

你在 Snowflake 中的 SQL 查询可以概括并格式化为如下形式：

```
[ WITH ...]
SELECT
[ TOP ]
...
[ FROM ...
[ AT | BEFORE ...]
[ CHANGES ...]
[ CONNECT BY ...]
[ JOIN ...]
[ MATCH_RECOGNIZE ...]
[ PIVOT | UNPIVOT ...]
[ VALUES ...]
[ SAMPLE ...]]
[ WHERE ...]
[ GROUP BY ...
[ HAVING ...]]
[ QUALIFY ...]
[ ORDER BY ...]
[ LIMIT ...]
```

## 在 Snowflake 工作表中使用 SQL

如前所述，Snowflake 工作表是您可以在 Snowflake 数据云中轻松开始输入和执行 SQL 查询的主要区域。请记住，您始终需要在 Snowflake 工作表内设置上下文，然后才能在 Snowflake 中执行查询。此外，除了 DDL SQL 之外，你还需要始终设置一个用于执行查询的仓库。

### 设置 SQL 查询的上下文

Snowflake 需要了解我们在 SQL 中引用的数据库、模式（Schema）和表。在 Snowflake Web UI 中，您可以通过在工作表中选择角色、仓库、数据库和模式来设置上下文。但是，如果查询跨越多个数据库或多个模式，您需要在 SQL 查询中提供完全限定的表名或视图名。

在 Snowflake Classic Console 中，您可以在两个位置设置角色：工作表区域和 UI 右上角的界面整体角色。第一个设置在工作表级别为您的查询设置上下文，并决定您可以在左侧窗格中使用哪些对象。每个工作表都有自己独立的会话和角色。右上角用户名下的角色决定了顶部图标行的可见性以及账户级工作区域（如数据库、仓库和历史记录）的行为。您可以独立设置这两个角色。图 9-2 展示了一个工作表上下文设置为 `ACCOUNTADMIN` 角色、`COMPUTE_WH` 仓库、`ANALYTIC_DB` 数据库和 `CITIBIKE` 模式的示例。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig2_HTML.png](img/513783_1_En_9_Fig2_HTML.png)

图 9-2 在 Snowflake 中设置上下文

> **提示**
>
> 在运行任何 SQL 查询（DDL 或 DML）之前，请确保已在工作表中选择了正确的角色。使用错误的角色创建或查询对象可能导致错误甚至合规性问题。

一旦为工作表选择了角色，我们就可以在左侧窗格中检查所选角色可用于查询的对象。

### 执行 SQL 查询

检查并设置上下文后，我们现在可以编写 SQL 查询并在工作表的查询编辑器中执行它们。要执行单个查询，我们可以将光标放在 SQL 查询中的任意位置，然后单击“运行”按钮或使用 `Ctrl+Enter`。图 9-3 展示了一个已执行的查询，其工作表上下文在右上角菜单中设置为：角色为 `ACCOUNTADMIN`、仓库为 `COMPUTE_WH`、数据库为 `ANALYTICS_DB`、模式为 `CITIBIKE`。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig3_HTML.png](img/513783_1_En_9_Fig3_HTML.png)

图 9-3 设置了角色、仓库、数据库和模式上下文的工作表

查询执行开始后，“运行”按钮会变为“中止”按钮。我们可以使用此“中止”按钮停止当前查询的执行。

如果你想运行多个语句，请选中所有语句，然后像执行单个查询一样执行它们。查询输出仅显示最后执行的 SQL 语句的结果数据或错误。您可以通过单击“打开历史记录”然后选择 SQL 语句来检查早期执行的 SQL 结果。图 9-4 展示了 Classic Console 工作表中的 SQL 历史记录界面。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig4_HTML.png](img/513783_1_En_9_Fig4_HTML.png)

图 9-4 在 Snowflake 中打开历史记录详情

您也可以直接从文件加载 SQL 查询。这可以通过单击工作表选项卡末尾的向下箭头，然后选择 *加载脚本* 来实现。

遗憾的是，Snowflake Classic Console 并未提供万无一失的方法来保存工作表。Classic Console 的工作表保存在用户暂存区（user stage）中，当用户对内部暂存区执行删除命令时，可能会意外删除这些工作表。Snowflake 的新版 Web 用户界面 Snowsight 为工作表提供了更好的功能。最大的改进是 Snowsight 在其工作表中提供了自动建议和自动补全功能。Snowsight 还在工作表中内置了版本控制功能。图 9-5 展示了一个 Snowsight 工作表历史的示例。

### 如何使用标准 SQL 窗口函数

Snowflake 也支持在 SQL 查询中使用窗口函数。其基本形式下，窗口函数作用于一组按某个条件或表达式分组的记录（窗口）。

例如，若要计算每个区域中每家门店的销售额并进行排名，我们可以在 SQL 中使用聚合函数。这类窗口函数会聚合整个数据集，仅返回每个区域每家门店的销售额。

既然我们要计算销售额并对其进行排名，就可以使用 Snowflake 窗口函数。

> **提示**
>
> 在使用 Snowflake 窗口函数时，请务必小心处理包含 NULL 值的记录。某些函数会完全忽略包含 NULL 值的记录。

你可以进一步将窗口函数分为通用窗口函数、排名窗口函数和窗框函数：

- **通用窗口函数：** 平均（`AVG`）、求和（`SUM`）和计数（`COUNT`）等 SQL 函数是通用窗口函数的一些例子。它们作用于完整的查询数据或完整的窗口。

- **排名窗口函数：** 这些函数包括`RANK()`、`ROW_NUMBER()`和`DENSE_RANK()`。此类排名窗口函数作用于查询数据的一个子集或一个窗框。此外，排名窗口函数始终包含`ORDER BY`子句。

- **窗框函数：** 在这类函数中，没有固定的窗框，而是滑动窗框。当我们需要计算滚动销售总额或移动平均值时，这些函数非常有用。它通常涉及查询当前行以及前后的行。

我们可以在[`https://docs.snowflake.com/en/sql-reference/functions-analytic.html`](https://docs.snowflake.com/en/sql-reference/functions-analytic.html)找到 Snowflake 窗口函数的完整列表。

### 非标准 SQL

在 Snowflake 中，我们可以将列定义为`VARIANT`数据类型，它可以保存 JSON 格式的半结构化数据。查询这些半结构化数据既简单又直观。我们将在第 11 章深入介绍如何使用和查询半结构化数据以及`VARIANT`数据类型。

### 使用 Snowsight 进行高级工作表共享与协作

在第 5 章中，我们详细介绍了 Snowsight（预览版应用）——Snowflake 的新 Web 用户界面及其功能。在本节中，我们将演示使用 Snowsight 查询数据、导入 SQL 脚本以及通过工作表与团队协作是多么简单。

在 Snowsight 中，你可以点击“+ Worksheet”按钮打开一个新的工作表。除了“+ Worksheet”按钮，你还可以从经典控制台导入工作表。要打开现有工作表，请导航到*Recent*、*Shared with me*、*My Worksheets*或*Folders*中的一个工作表标签。图 9-5 展示了 Snowsight 中的这些标签。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig5_HTML.png](img/513783_1_En_9_Fig5_HTML.png)

**图 9-5** Snowsight 中的工作表标签

让我们快速回顾一下每个标签的作用：

- **Recent（最近）：** 列出你最近使用过的所有工作表和文件夹。

- **Shared with me（与我共享）：** 列出所有与你共享的工作表。Snowsight 提供了一种方式，可以将工作表、文件夹和仪表板与 Snowflake 账户中的其他用户共享。

- **My Worksheets（我的工作表）：** 列出你创建或拥有的所有工作表。

- **Folders（文件夹）：** 列出你拥有或与你共享的所有文件夹。

与 Snowflake 经典控制台类似，在执行任何 SQL 查询之前，你需要通过选择工作表的角色、仓库、数据库和模式来设置查询上下文。请记住，每个工作表本身就是一个独立的会话。你可以为不同的工作表选择不同的上下文。你可以在右上角设置角色和仓库，并在 SQL 查询编辑器上方的下拉菜单中选择适用的数据库和模式。图 9-6 展示了在 Snowsight 中为 SQL 执行设置的上下文。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig6_HTML.png](img/513783_1_En_9_Fig6_HTML.png)

**图 9-6** Snowsight 中的上下文设置

设置好上下文后，下一步是在 SQL 编辑器窗格中编写 SQL 查询。SQL 语法与经典控制台相同。要执行查询，请选中 SQL 或将光标定位到查询中的任意位置，然后单击运行按钮，或者在 Mac 上按`Cmd+Return`，在 Windows 上按`Ctrl+Enter`。图 9-7 展示了 Snowsight 中 SQL 的执行情况。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig7_HTML.png](img/513783_1_En_9_Fig7_HTML.png)

**图 9-7**

Snowsight 中的 SQL 执行

与经典控制台类似，你可以选择多条语句并依次执行它们。在 Snowsight 中，查询输出窗格仅显示最后一条 SQL 语句的状态，即 SQL 结果数据或错误。你无法像在经典控制台中那样检查先前执行的 SQL 结果或 SQL 历史记录。不过，你始终可以使用`QUERY_HISTORY`视图来审查过去处理过的 SQL 语句。如第 5 章所述，Snowsight 还允许你创建 SQL 输出的图表可视化。

### 工作表与仪表板共享

Snowsight 使你能够使用 Snowflake 账户与个人和团队共享你的工作表、文件夹甚至仪表板。你可以通过与他人共享工作表、文件夹和仪表板的链接来实现这一点。

你可以将共享工作表的控制级别设置为：

- **View Results（查看结果）：** 授予用户查看 SQL 和共享工作表时相应结果的权限。用户无法刷新结果。但是，用户可以复制工作表，并使用自己的角色和仓库执行查询。

- **View and Run（查看并运行）：** 授予用户查看 SQL 并执行它们的权限。用户必须拥有与已设置上下文类似的访问权限。

- **Edit（编辑）：** 授予用户编辑并进一步增强共享工作表副本的权限，以探索其他用例。你只能在邀请个人账户用户时设置此权限。

### 高级查询功能

Snowsight 中的查询编辑器还配备了智能的自动建议和自动补全功能，这能帮助您作为开发者处理查询和函数语法、别名命名，甚至能建议可用的列名。列名建议可以显著加快开发速度，因为您无需在记住前几个字母后，再回头去查询确切的列名。此外，Snowsight 结合了函数语法自动建议和使用提示，有助于避免常见的 SQL 错误，而表或别名列及数据类型提示则有助于编写更好的查询。图 9-8 和 9-9 展示了别名和函数的自动建议。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig9_HTML.png](img/513783_1_En_9_Fig9_HTML.png)

图 9-9

Snowflake 函数自动建议

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig8_HTML.png](img/513783_1_En_9_Fig8_HTML.png)

图 9-8

别名列和数据类型提示

Snowsight 还会保存您的工作表历史版本。我们可以通过点击 `Updated <Timestamp>` 并选择您需要的版本时间戳，来选择之前的工作表版本。SQL 编辑器会随之更新，并显示在该指定时间戳使用或执行的 SQL。您可以重新执行此 SQL，并返回到您最新的工作表版本。

我们在本章前面部分介绍了公用表表达式（CTE）。Snowsight 为您提供了一种更智能的方式，将常用的子查询或值列表保存为已定义的关键字。您可以使用 Snowsight 中的自定义筛选器功能来定义这些关键字和筛选器。首先应由您的 `ACCOUNTADMIN` 为您启用自定义筛选器的使用功能。创建完成后，您和其他被授权的账户用户就可以在 SQL 查询中引用这些关键字。图 9-10 展示了在 Snowsight 工作表中使用自定义筛选器的情况。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig10_HTML.jpg](img/513783_1_En_9_Fig10_HTML.jpg)

图 9-10

自定义筛选器的使用

与经典 Web 控制台不同，Snowsight 一次只显示一个工作表。在 Snowsight 中，您还可以设置并在查询执行完成后接收通知。利用此功能，您可以在一个工作表中启动 SQL 脚本执行，同时跳到另一个工作表检查其他 SQL 代码。一旦之前的 SQL 脚本执行完毕，您就会收到通知。

## 导出 SQL 数据结果集

Snowflake 在查询结果窗口中以表格形式显示已执行 SQL 的数据。经典控制台允许将此查询结果数据复制到剪贴板，或以 `.csv` 或 `.tsv` 格式下载。图 9-11 和 9-12 展示了 Snowflake 经典控制台 Web 界面上的导出选项。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig12_HTML.png](img/513783_1_En_9_Fig12_HTML.png)

图 9-12

下载格式选项

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig11_HTML.png](img/513783_1_En_9_Fig11_HTML.png)

图 9-11

下载和复制选项

默认情况下，Snowflake 将经典控制台中的下载大小限制为 100 MB。Snowflake 实施此检查是为了防范 Snowflake 用户浏览器内存耗尽的风险，这可能导致浏览器崩溃。

另一方面，Snowsight 目前没有此类限制。在 Snowsight 中，也没有直接的“复制”按钮，但您可以单击最左上角的单元格来选择查询结果并进行复制粘贴。不过，在两个控制台中，剪贴板的大小都限制了可复制的记录数。

## 查询分析简介

我们已经了解了如何在 Snowflake 中设置上下文并执行查询。当您提交查询执行时，Snowflake 会编译、优化，并将 SQL 分解成可执行的节点来运行。这些细节以及更多信息都可以在查询执行的查询分析中找到。

作为 Snowflake 用户，您可能希望分析您的 SQL，以识别执行顺序、SQL 中的重操作、应用的优化，甚至瓶颈。在经典控制台中，您可以首先在查询结果窗口正上方概览您的查询分析。查询 ID 是为查询提供的唯一 ID。SQL 超链接指向已执行的查询本身，而在执行时间和结果计数之间的是查询统计信息。图 9-13 展示了可供用户使用的查询详细信息。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig13_HTML.png](img/513783_1_En_9_Fig13_HTML.png)

图 9-13

查询执行详情

查询统计信息使用颜色编码，以便快速提供执行的细节信息。您可以将鼠标悬停在查询统计信息上，以获取进一步的执行细节。图 9-14 展示了一个已执行 SQL 查询的典型执行时间详情。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig14_HTML.png](img/513783_1_En_9_Fig14_HTML.png)

图 9-14

执行时间详情

但是，如果您的 SQL 是在仓库未激活的情况下执行的，您可能会看到如图 9-15 所示的额外详细信息。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig15_HTML.jpg](img/513783_1_En_9_Fig15_HTML.jpg)

图 9-15

仓库未激活时的执行时间详情

您可以通过点击查询 ID 并分析查询分析本身，来进一步分析查询计划。让我们使用一个稍微复杂一点的 SQL 来进行查询分析。我们将使用以下 SQL：

```sql
SELECT START_STATION_ID, END_STATION_ID, count(RIDE_ID) as Ride_Count
FROM CITIBIKE_NYC
WHERE START_STATION_ID = 'JC065'
group by START_STATION_ID, END_STATION_ID
having count(RIDE_ID) > 5
order by count(RIDE_ID) desc;
```

图 9-16 展示了与上述查询关联的 SQL 和查询 ID，图 9-17 展示了查询分析选项卡下的查询执行细节。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig17_HTML.png](img/513783_1_En_9_Fig17_HTML.png)

图 9-17

查询分析选项卡下的详情

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig16_HTML.png](img/513783_1_En_9_Fig16_HTML.png)

图 9-16

已执行的 SQL 及相关联的查询 ID

让我们回顾一下图 9-17 中描述的一些细节。正如您所见，Snowflake 进一步将我们的 SQL 查询分解为可执行的节点，并按特定顺序执行每个节点。由执行顺序产生的图形也称为“运算符树”。

每个节点的操作结果将作为下一个节点的输入。在我们的例子中，Snowflake 首先扫描了 `CITIBIKE_NYC` 表，然后应用了 `WHERE` 子句过滤器 `START_STATION_ID = 'JC065'`，聚合了 `COUNT` 的记录，使用了 `HAVING` 子句 `count(RIDE_ID) > 5`，最后用 `ORDER BY` 对这个中间结果进行排序并显示结果。

您还可以跟踪记录在通过每个节点时的计数。执行从扫描包含 45K 条记录的 `CITIBIKE_NYC` 表开始，以排序操作结束，结果仅得到六条记录。这些运算符计数可以清晰地显示出设计不佳的联接操作（导致记录数超出预期）。

每个节点中的百分比表示该运算符节点在整个执行中所占的执行时间百分比。右侧可以看到关于执行时间和详细统计信息的概要概述。执行时间类别描述了 Snowflake 在查询执行期间将时间花在了哪些操作/阶段上。此类别可能列出并提供以下特征的详细信息：

- **处理：** 用于查询执行的实际数据处理所花费的时间百分比。

- **本地磁盘 IO：** 因本地磁盘访问而阻塞执行所花费的时间百分比。

- **远程磁盘 IO：** 因远程磁盘访问而阻塞查询执行所花费的时间百分比。

- **网络通信：** 等待网络数据传输所花费的时间百分比。

- **同步：** 同步执行或处理活动所花费的时间百分比。

- **初始化：** 设置查询以供执行或处理所花费的时间百分比。

详细统计信息提供了关于查询的更多细节，此类别可能列出并提供以下特征的详细信息：

- **IO：** 此组提供有关所执行输入/输出操作的详细信息。

- **Pruning：** 此组提供关于用于完成操作的分区用量的详细信息。其中一个值是 `Partitions scanned`，表示读取的微分区数量，应尽可能小。

- **Spilling：** 此组提供当中间结果不再适合仓库内存时，操作对磁盘使用情况的详细信息。始终尝试设计查询，使其完全没有溢出。如果无法避免溢出，则此组中的所有值都应尽可能小。

## 查询历史

您可以在 Snowflake 中的三个位置查看已执行的查询历史：

- **工作表查询历史（Worksheet Query History）：** 在经典控制台 Web UI 中，工作表的查询历史位于查询结果所在的同一窗格中。此查询历史仅对工作表所有者可见。

- **历史记录选项卡（History Tab）（靠近工作表选项卡）：** 在历史记录选项卡中，您可以看到在 Snowflake 账户级别执行的 SQL。您需要具有监视权限才能查看历史记录选项卡的详细信息。在这里，您还可以对已执行 SQL 的元数据应用过滤器，例如用户、仓库和 SQL 文本。

- **`QUERY_HISTORY` 视图：** 这是 `ACCOUNT_USAGE` 视图，可用于查询过去 1 年内已执行 SQL 的元数据。同样，您需要拥有适当的权限才能从此视图读取数据。

您还可以将会话或一组查询分配一个查询标签，以便以后轻松识别它们。您可以通过使用以下命令轻松实现：

```sql
ALTER session set QUERY_TAG = 'Chapter 9';
```

查询标签可以帮助您轻松分析与 SQL 执行相关的确切会话或特定数据工作负载。图 9-18 显示了通过使用查询标签过滤器在历史记录选项卡中的查询历史详情。

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig18_HTML.png](img/513783_1_En_9_Fig18_HTML.png)

图 9-18

使用查询标签时的查询详情

## 克隆

当今的数据平台更大、更快、更便宜。对数据平台的期望也在提高。现代数据平台被期望能够做更多的事情，而不仅仅是处理和存储数据。我们期望数据平台能够为用户提供灵活性，让他们探索和尝试新的实现，而不受时间、成本或数据库管理员的限制！

Snowflake 引入了一项称为**零拷贝克隆（Zero Copy Cloning）**的功能。利用零拷贝克隆功能，您可以按需创建数据库、模式或表的副本。*零拷贝（Zero Copy）*意味着复制操作仅是逻辑上的。没有物理数据被复制或重复。原始对象和克隆对象是独立的，可以分别进行处理而互不影响。由于对象和数据副本本质上只是逻辑上的，因此克隆操作速度快（非瞬时），且没有额外的存储成本或对克隆数量的限制。

从前面的章节中，我们知道 Snowflake 数据云将数据存储为不可变的微分区。在任何给定时刻，一组微分区构成了数据库的当前状态。Snowflake 在克隆操作期间对当前微分区进行快照，并将其作为克隆对象呈现。

Snowflake 的零拷贝克隆为 Snowflake 用户提供了极大的灵活性和自由度。用户可以将克隆功能用于：

- 执行备份

- 在与生产环境完全相同的克隆数据对象上进行测试

- 为版本发布启用对象回滚能力

- 创建免费沙箱以启用并行用例和探索

- 按需创建新的开发（DEV）和用户验收测试（UAT）环境

> **注意**
>
> 只要克隆对象中的数据未被更改、添加或删除，克隆对象就不会产生存储成本。新创建和添加的对象将产生存储成本。

### 克隆语法

既然我们已经讨论了 Snowflake 如何处理克隆，那么让我们来看一下创建对象克隆的语法。图 9-19 展示了如何在 Snowflake 中创建克隆：

![../images/513783_1_En_9_Chapter/513783_1_En_9_Fig19_HTML.png](img/513783_1_En_9_Fig19_HTML.png)

图 9-19

克隆现有对象

```sql
CREATE TABLE ANALYTICS_DB.CITIBIKE.CITIBIKE_NYC_CLONE
CLONE ANALYTICS_DB.CITIBIKE.CITIBIKE_NYC;
```

此命令创建了一个名为 `CITIBIKE_NYC_CLONE` 的克隆表，该表是 `CITIBIKE_NYC` 表的精确副本。

克隆语法可以概括如下：

```sql
CREATE [ OR REPLACE ] { DATABASE | SCHEMA | TABLE | STREAM | STAGE | FILE FORMAT | SEQUENCE | TASK} [ IF NOT EXISTS ] 
CLONE 
```

在数据库和模式级别，克隆会自动应用于它们之下的对象。当您克隆一个数据库时，Snowflake 也会克隆该数据库的模式、表和其他对象。类似地，当您克隆一个模式时，所有包含的模式对象也会随之克隆。然而，此规则也有例外。克隆命令不会克隆外部表和内部命名阶段，即使它们是源数据库或模式的一部分。

### 结合时间旅行进行克隆

可以将克隆操作与 Snowflake 的时间旅行功能结合使用。您可以根据表的历史状态创建其克隆。时间旅行功能使您能够访问表的历史状态。账户级参数 `DATA_RETENTION_TIME_IN_DAYS` 定义并影响时间旅行功能及其回溯的时间范围。此参数也会影响您的存储成本。

> **注意**
>
> 当结合时间旅行进行克隆时，仅克隆在指定时间戳有效的时间和子对象。

您可以按如下方式将克隆和时间旅行结合用于一个表：

```sql
CREATE [ OR REPLACE ] { TABLE } [ IF NOT EXISTS ] 
CLONE 
[BEFORE|AT (
[TIMESTAMP =>  |
STATEMENT => ]
]
```

在以下情况下，Snowflake 将在克隆期间抛出异常：

- 如果您为源对象提供了无效的时间旅行时间戳

- 如果对象在指定的时间戳不存在

### 克隆注意事项

在执行克隆操作时，您需要注意某些注意事项以及并行 SQL 命令的影响：

- **DDL 的影响：** 克隆数据库和 schema 等对象需要时间。在此期间，如果您删除或重命名表，Snowflake 可能会抛出错误，因为它无法再找到要克隆的表。

- **DML 的影响：** 如果执行了 `delete` 或 `truncate table` 之类的 DML 命令，从而删除了要克隆的数据，则克隆操作可能会中断并失败。

- **管道、流和任务等克隆对象的行为：** 与内部（Snowflake）阶段一起使用的管道不会被克隆，而引用外部阶段的管道会被克隆。对于流而言，任何未使用的流记录在克隆对象中都不可用。任务默认会被克隆，但处于挂起状态。您需要使用 `ALTER` 命令来恢复它们。

- **克隆对象的权限：** 仅当克隆数据库或 schema 时，子对象才会保留其被授予的权限。否则，像表这样的克隆对象不会保留源对象的任何原始授予权限。

## 总结

Snowflake 支持 ANSI SQL 和其他原生内建函数，以帮助您处理任何数据查询需求。Snowflake 会优化给定的 SQL 并将其分解为可执行的节点。执行模式和节点的详细信息可在查询配置文件（query profile）选项卡中找到。我们可以分析此执行配置文件，并识别查询处理过程中的任何瓶颈。

使用可用的查询历史选项，您还可以快速分析之前的 SQL 执行情况或 Snowflake 消耗，甚至排查任何数据问题。但是，您的用户需要拥有适当的权限才能访问查询历史元数据。

Snowflake 还提供"零拷贝"克隆，这些克隆是源对象的逻辑副本，不产生存储成本。您还可以结合使用 Snowflake 的时间旅行和克隆功能。

Snowsight 是 Snowflake 的新 Web UI 控制台，并通过工作表（worksheet）和仪表盘（dashboard）共享功能鼓励协作。自定义过滤器和 SQL 自动建议功能也对普通业务用户很有帮助。