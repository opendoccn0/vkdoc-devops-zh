# 11. Snowflake 中的半结构化数据

在本章中，我们将介绍 Snowflake 数据云如何处理 JSON 和 XML 等半结构化数据。特别是近年来，随着数据采集和数据源的显著增长，半结构化数据也相应增加。JSON 半结构化数据尤其随着 NoSQL 数据库的流行而显著增长。对于组织而言，能够处理半结构化数据并将其与结构化数据结合进行分析已变得至关重要。然而，由于复杂性增加，使用传统方法分析半结构化数据一直更为困难。许多企业在将结构化数据与半结构化数据结合方面遇到了困难。大多数分析型云数据库也将半结构化数据视为二等数据，使得同时使用半结构化数据和结构化数据变得困难。

Snowflake 从早期就被设计为不仅能够处理结构化的分隔文件加载和数据处理，还能处理半结构化数据的文件或流。我们曾在第 3 章讨论过的 Snowflake 独特架构，允许半结构化数据以其自然格式保存在数据库中。Snowflake 还使得将半结构化数据虚拟地转换为结构化视图变得极其容易。这是 Snowflake 另一个出色的特性，使其在竞争中脱颖而出。在 Snowflake 之前，没有一种数据库技术曾将存储与计算分离。Snowflake 数据云的多集群、共享数据架构允许计算资源扩展与存储资源分离，从而实现无缝、无中断的扩展。Snowflake 的架构能够将结构化和半结构化数据整合到一个平台中，从而能够对整合后的数据集进行分析。

Snowflake 的早期专利之一涉及 `VARIANT` 数据类型的概念，我们将在本章后面更深入地讨论。这种 `VARIANT` 数据类型是 Snowflake 处理半结构化数据的核心。让我们通过一些具体示例，从了解 `VARIANT` 数据类型在 Snowflake 数据云中的工作方式开始。

## Snowflake 中的半结构化数据类型

Snowflake 提供了使处理半结构化数据变得非常容易的功能。这包括加载半结构化数据的灵活模式数据类型，无需任何转换。在后台，Snowflake 会自动转换半结构化数据，以优化内部存储和高效的 SQL 查询。

Snowflake 支持的数据类型使企业能够以完全关系化的方式查询半结构化数据集（例如 JSON 和 XML）。目前，它提供了三种非结构化数据类型：`VARIANT`、`OBJECT` 和 `ARRAY`。其中 `VARIANT` 数据类型是这三种中使用最多的。`VARIANT` 数据类型是一种通用类型，可以存储任何其他类型的值，包括 `OBJECT` 和 `ARRAY`，压缩后最大大小为 16 MB。`VARIANT` 数据类型在 Snowflake 中充当关系表内的一个常规列。`ARRAY` 数据类型是一种类似列表的索引化数据类型，由 `variant` 值组成。`OBJECT` 数据类型由键值对组成，其中键是非空字符串，值是 `VARIANT` 类型的数据。

无论指定哪种数据类型，数据都会以压缩的列式二进制表示形式存储，以获得更好的性能和效率。由于 Snowflake 独特的架构以及计算与存储的分离，这对用户完全透明，他们可以像查询标准关系表一样对这些表运行查询。

### 变体数据类型的工作原理

现在我们已经了解了 Snowflake 中半结构化数据类型的概况，让我们深入探讨一下 `VARIANT` 数据类型。顾名思义，这种数据类型可以存储多种类型的数据。换句话说，任何数据类型的值，在满足大小限制的前提下，都可以隐式转换为 `VARIANT` 值。像日期和时间戳这样的非原生值，在 `VARIANT` 列中会以字符串形式存储。

现在，让我们了解可以对 `VARIANT` 数据类型执行的基本操作。请使用您现有的账户登录 Snowflake 工作表。此外，Snowflake 还提供一个免费试用账户，您可以使用 30 天来入门 Snowflake。让我们开始吧。图 11-1 显示了创建一个名为 `JSON_WEATHER_DATA` 的表的命令，该表只有一个名为 `v` 的列，数据类型为 `VARIANT`。在以后所有的示例和计算中，我们都将使用这个表。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig1_HTML.png](img/513783_1_En_11_Fig1_HTML.png)

图 11-1

创建包含变体数据类型的表

```
Create table json_weather_data (v variant);
```

有不同的函数可用于支持类型转换、处理 `NULL` 等。`VARIANT` 数据的一个非常有用的函数是 `FLATTEN`，它可以将嵌套值展开为单独的列，以便在 `WHERE` 子句中用于过滤查询结果。我们将在后续章节中详细讨论这个函数。

## 如何加载 JSON 数据

JSON（JavaScript 对象表示法）是一种开放标准的半结构化数据数据格式，它以嵌套对象和数组的形式存储，这些对象和数组来源于各种设备和源，如网页浏览器、服务器、手机等。JSON 基于文本，源自 JavaScript，设计简单且灵活。

由于 JSON 作为一种非常常见的半结构化数据格式越来越受欢迎，一直都需要一个支持 JSON 文件的数据存储。以前，要查询 JSON 文件，用户必须将它们加载到支持 JSON 的数据库中，解析数据，然后将数据移动到关系型数据库中。整个过程非常耗时，这种无法在最短时间内提供决策支持的能力影响了业务。Snowflake 作为一个革命性的云平台应运而生，它原生支持加载和查询 JSON 文件。

我们之前在工作表中创建了表 `JSON_WEATHER_DATA`。现在，让我们通过运行图 11-2 中的查询来创建一个暂存区。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig2_HTML.png](img/513783_1_En_11_Fig2_HTML.png)

图 11-2

创建与 AWS S3 存储桶相关的外部暂存区

```
create stage nyc_weather url = 's3://snowflake-workshop-lab/weather-nyc';
```

此查询创建一个暂存区，我们的天气样本非结构化数据先前已从该暂存区加载到 AWS S3 存储桶中。现在，让我们通过执行图 11-3 中 Snowflake 的 `LIST` 命令，仔细查看新创建的 `nyc_weather` 暂存区的内容。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig3_HTML.png](img/513783_1_En_11_Fig3_HTML.png)

图 11-3

暂存区的内容

```
list @nyc_weather;
```

上面的输出显示了存储在 AWS S3 存储桶上的许多 JSON 文件。现在，让我们运行下一个 SQL 语句，如图 11-4 所示，通过 Snowflake 的标准加载命令 `COPY INTO` 加载数据：

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig4_HTML.png](img/513783_1_En_11_Fig4_HTML.png)

图 11-4

复制到 `JSON_WEATHER_DATA`

```
copy into json_weather_data
from @nyc_weather
file_format = (type=json);
```

执行后，此命令会将数据从 AWS S3 存储桶加载到我们之前创建的 `JSON_WEATHER_DATA` 表中。这里，我们还在 `COPY INTO` 命令中将 `file_format` 指定为 `JSON`，以便 Snowflake 知道文件格式类型以及在加载文件时如何处理它们。

现在，让我们检查数据是否已正确加载到表中。使用图 11-5 中的 `SELECT` 命令来验证 JSON 数据是否已加载到 `JSON_WEATHER_DATA` 表中。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig5_HTML.png](img/513783_1_En_11_Fig5_HTML.png)

图 11-5

`JSON_WEATHER_DATA` 的内容

```
select * from json_weather_data limit 5;
```

注意数据是如何以 JSON 格式显示和存储的。因此，按照这些简单的步骤，我们已经成功地将 JSON 文件加载到了 Snowflake 账户中。

## 如何查询 JSON 数据

现在我们已经将 JSON 数据加载到了表中，让我们了解一下如何查询这些数据。您可以使用 JSON 点表示法和括号表示法轻松访问 JSON 对象中的元素。在两种表示法中，列名不区分大小写，但元素名称区分大小写。两者都可以提取 JSON 层次结构中较低层级的值，使得每个字段都可以被视为关系型表中的一列。以下是如何查询 JSON 对象的示例：

点表示法语法：

`<column>:<level1_element>.<level2_element>.<level3_element>`

括号表示法语法：

`['']['']`

在我们图 11-6 的示例中，我们使用点表示法通过以下命令查询 JSON 数据：

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig6_HTML.png](img/513783_1_En_11_Fig6_HTML.png)

图 11-6

查询 `JSON_WEATHER_DATA`

```sql
select distinct v:city.country from json_weather_data where v:city.id=5128638
```

提示

上面的示例给出了特定 `city_id` 的 `country` 值。这里，`v` 指的是 `json_weather_data` 表中的列，而 `city.country` 是 JSON 模式中的一个元素。Snowflake 允许您在列内有效地指定一个列（即子列），该子列是根据 JSON 数据中嵌入的模式定义动态派生的。这种表示法非常类似于传统的 SQL 语言，这使得它非常易于学习。

## 如何在 JSON 数据上创建视图

在传统的 SQL 概念中，视图被定义为虚拟表。它们有助于组合、隔离和保护数据。现在，我们可以在 Snowflake 中加载的数据之上创建视图，包括 `VARIANT` 列中的 JSON 数据。这使用户能够以非常清晰和有组织的方式查看数据。在图 11-7 中，我们向您展示了在包含 JSON 数据的 `JSON_WEATHER_DATA` 表之上创建一个视图是多么容易。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig7_HTML.png](img/513783_1_En_11_Fig7_HTML.png)

图 11-7

创建视图 `WEATHER_DATA_VIEW`

```sql
create view weather_data_view as
select
v:time::timestamp as time,
v:city.id::int as city_id,
v:city.name::string as city_name,
v:city.country::string as country,
v:wind.speed as speed
from json_weather_data where v:city.id=5128638
```

上面的示例在 `JSON_WEATHER_DATA` 表之上为纽约市创建了一个名为 `weather_data_view` 的视图。该视图有五个字段，可以像普通的关系型视图一样进行查询（现在无需任何点号或括号注释）。图 11-8 显示了从这个新创建的关系型视图中 `SELECT` 数据是多么容易。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig8_HTML.png](img/513783_1_En_11_Fig8_HTML.png)

图 11-8

查询视图 `WEATHER_DATA_VIEW`

```sql
select distinct city_name,country from weather_data_view;
```

请注意，在 UI 左侧的数据库对象中，您可以看到我们刚刚创建的新关系型视图 `WEATHER_DATA_VIEW`。

## 如何在视图上执行联接操作

在上一节中，我们了解了如何在 JSON 半结构化数据上创建关系视图。视图一旦创建完成，我们就可以将其视为简单的关系视图，并在其之上执行标准的联接操作。我们将再次使用示例 CITIBIKE 模式中的 `"ANALYTICS_DB"."CITIBIKE"."CITIBIKE_NYC"` 表以及在第 12 章中创建并加载的 `ANALYTICS_DB` 来演示这一点。

图 11-9 展示了如何在 `CITIBIKE_NYC` 表上执行 SELECT 查询。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig9_HTML.png](img/513783_1_En_11_Fig9_HTML.png)

图 11-9

查询视图 `CITIBIKE_NYC`。

```sql
select * from citibike.citibike_nyc limit 5;
```

`CITIBIKE_NYC` 是一个包含纽约市 Citi Bike 数据的表。我们将使用此表与我们的 `WEATHER_DATA_VIEW` 进行联接，查询语句如图 11-10 所示。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig10_HTML.png](img/513783_1_En_11_Fig10_HTML.png)

图 11-10

`CITIBIKE_NYC` 与 `WEATHER_DATA_VIEW` 之间的联接

```sql
select count(*) as num_trips
from citibike.citibike_nyc
left outer join weather_data_view
on date_trunc('hour',time)=date_trunc('hour',started_at)
and speed>7;
```

在上面的示例中，我们基于半结构化 JSON 数据，轻松地将 `CITIBIKE_NYC` 与关系型 `WEATHER_DATA_VIEW` 进行了联接，以统计风速超过 7 时的行程数量。如果您有传统关系型数据库的背景，这会令人非常兴奋，因为它展示了 Snowflake 的强大功能，使您能够轻松地分析和处理 JSON 数据以及常规的关系表和视图。

## 如何使用 FLATTEN 命令

`FLATTEN` 是 Snowflake 中的一个表函数，它可以生成 `VARIANT`、`OBJECT` 或 `ARRAY` 列的侧向视图。换句话说，它将复合值展开为单行。它可以用于将半结构化数据转换为关系表示形式。以下是 `FLATTEN` 命令使用的语法：

```sql
FLATTEN(INPUT=>[,PATH=>]
[,OUTER=>TRUE|FALSE]
[,RECURSIVE=>TRUE|FALSE]
[,MODE=>'OBJECT'|'ARRAY'|'BOTH'])
```

其中 `INPUT` 是必需参数，其他参数是可选参数。现在，为了理解 `FLATTEN` 命令的工作方式，让我们先通过一个示例 SELECT 命令来了解 `JSON_WEATHER_DATA` 表中的数据，如图 11-11 所示。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig11_HTML.png](img/513783_1_En_11_Fig11_HTML.png)

图 11-11

`JSON_WEATHER_DATA` 表的内容

```sql
select * from
json_weather_data
limit 5;
```

上面的表是 `JSON_WEATHER_DATA` 的内容。现在，让我们运行 `FLATTEN` 命令并通过图 11-12 所示的命令来理解其工作原理。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig12_HTML.png](img/513783_1_En_11_Fig12_HTML.png)

图 11-12

对 City 应用 `FLATTEN` 命令的结果

```sql
select v,value
from
json_weather_data
,lateral flatten(input=>v:city)
limit 20;
```

在上面的示例中，我们在 `CITY` 上执行了 `FLATTEN` 命令。这会为 `CITY` 中的每一个非数组字段生成单独的一行。现在，让我们再深入一层，通过图 11-13 所示的命令查看 `LANG` 数组的值。

![../images/513783_1_En_11_Chapter/513783_1_En_11_Fig13_HTML.png](img/513783_1_En_11_Fig13_HTML.png)

图 11-13

对 `LANG` 应用 `FLATTEN` 命令的结果

```sql
select v,value
from
json_weather_data
,lateral flatten(input=>v:city.langs)
limit 20
```

正如我们所见，该命令为 `LANG` 数组中的每个值生成了单独的行。通过这种方式，我们可以使用 `FLATTEN` 命令创建一个 VIEW，并将其用作标准 SQL 查询。

## 总结

Snowflake 支持半结构化数据，使用户能够管理与关系型数据一起的 JSON 和 XML 等文件。通过 Snowflake，用户可以选择将嵌套对象展开到关系表中，或者以 `VARIANT` 数据类型中的原生格式存储它们。这种方法更简单、可扩展、且成本效益更高，能够真正实现数据民主化的价值。整个过程极易上手，且在后端进行了优化，允许用户创建简单的视图和 SQL 查询来提取数据。作为领先云提供商上可用的服务，Snowflake 消除了架构复杂性，帮助客户集成广泛的数据源，为数据货币化创造了机会。