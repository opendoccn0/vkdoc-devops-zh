# 12. 加载数据

为了利用云原生特性，各组织正在迁移至云端，并围绕 Snowflake 构建其现代数据平台，以支持其日益增长的数据和分析工作负载需求。

Snowflake 在其先进的 Snowflake 云数据平台（CDP）上支持数据工程、数据湖、数据仓库、数据科学、数据应用和数据共享等多样化的工作负载。

为了构建所有这些能力，数据是关键，并且需要将其加载到 Snowflake 中。有多种方法可以将数据加载到 Snowflake 中，包括来自第三方供应商的各种数据集成工具。

在本章中，我们将讨论如何通过 Snowflake 的内部工具（包括其 Web 界面和 SnowSQL 命令行界面（CLI））来加载数据。

我们将介绍在 Snowflake 数据加载过程中通常使用的数据库对象。如果您来自传统的关系型数据库管理系统（RDBMS）背景，这些对象对您来说可能是全新的。我们将要介绍的新数据库对象包括阶段对象（外部和内部）和文件格式。

我们将使用 Citi Bike NYC 数据集来演示将数据加载到 Snowflake 的各种方法。

让我们开始吧！

## Snowflake 对象层次结构

在探索数据加载选项之前，让我们先了解这些对象及其层次结构。图 12-1 展示了部分对象及其层次结构。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig1_HTML.jpg](img/513783_1_En_12_Fig1_HTML.jpg)

图 12-1

Snowflake 中的对象层次结构（来源：Snowflake）

左侧第一列中的对象类型是高级对象或容器对象，正如您所见，只有数据库具有底层的模式对象，也就是说，您可以在一个数据库下创建多个模式。此外，右侧第三列中的所有对象都可以在模式对象内创建，这些对象被归类为可保护对象。

让我们探索一下加载数据之前需要创建的一些对象。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，完成以下翻译任务。


### 阶段（Stage）

`阶段（Stage）`是通向云提供商存储中文件的路径，例如，指向 AWS S3 存储桶、Azure Blob 存储或 Google Cloud Storage 中某个文件的路径。

Snowflake 扩展了此功能，并提供了对外部阶段（External Stages）和内部阶段（Internal Stages）的支持。

`外部阶段（External Stage）`是云提供商存储上的一个文件位置，可以通过在 Snowflake 中创建一个`命名外部阶段（Named External Stage）`对象来访问。对这些位置的访问权限管理通过云 IAM 角色和/或访问控制列表（ACL）来完成。

`内部阶段（Internal Stage）`允许文件存储在 Snowflake 内部并由其管理。

内部阶段分为三种类型：

-   **用户阶段（User Stages）**：在 Snowflake 中创建用户时，会创建一个默认阶段并分配用于存储用户文件。用户阶段使用 `@~` 符号来引用。此阶段中的文件只能由该用户访问，并且不能删除或更改此类阶段。

-   **表阶段（Table Stages）**：在 Snowflake 中创建表时，会创建一个默认阶段并分配用于存储该表的文件。表阶段与实际表同名。表阶段使用 `@%table_name` 符号来引用。拥有表读取权限的用户可以访问表阶段中的文件。

-   **命名阶段（Named Stages）**：内部命名阶段对象指向 Snowflake 所管理位置中存储的文件。这些文件无法从 Snowflake 外部直接访问，也不能通过云 IAM 角色或 ACL 进行管理。这些文件只能在 Snowflake 内部访问，并且可以使用 Snowflake 的访问控制框架来管理访问权限。

### 文件格式（File Format）

`文件格式（File Format）`是数据文件的预定义结构定义，可以通过多种参数来定义，例如压缩、文件类型、分隔符、日期/时间格式、编码等。

文件格式是独立的对象，在加载相似结构的数据集时，可以与 `COPY` 命令一起重复使用。

文件格式也可以在基于角色的访问控制框架中进行管理。

我们将在本章后面部分使用内部命名阶段和文件格式。

## 公共数据集

在我们开始创建数据库对象和加载数据之前，首先下载 Citi Bike NYC 数据集。这是一个可用于分析、开发和可视化的公共数据集。数据使用政策可在 [`www.citibikenyc.com/data-sharing-policy`](http://www.citibikenyc.com/data-sharing-policy) 找到。

### 下载数据集

访问网址 [`https://ride.citibikenyc.com/system-data`](http://www.citibikenyc.com/system-data) [已更新网址]。

这是包含所有精彩 Citi Bike 数据的主网站。在我们的示例中，点击“下载 Citi Bike 行程历史数据”。

此链接会将您带到存放 Citi Bike 历史数据文件的 AWS 网站，当前地址为：

[`​s3.​amazonaws.​com/​tripdata/​index.​html`](https://s3.amazonaws.com/tripdata/index.html)

从技术上讲，这是一个开放的 AWS 存储桶，旨在共享 Citi Bike 数据。让我们从此链接下载一个 2021 年的 zip 文件：

[`​s3.​amazonaws.​com/​tripdata/​202109-citibike-tripdata.​csv.​zip`](https://s3.amazonaws.com/tripdata/202109-citibike-tripdata.csv.zip)

将 zip 文件保存到您的桌面，并解压出 csv 文件。

该 csv 文件包含以下属性的数据：

```
RIDE_IDy         STRING
RIDEABLE_TYPE      STRING
STARTED_AT TIMESTAMP
ENDED_AT    TIMESTAMP
START_STATION_NAME      STRING
START_STATION_ID STRING
END_STATION_NAME         STRING
END_STATION_ID    STRING
START_LAT    DECIMAL(8,6)
START_LNG   DECIMAL(9,6)
END_LAT       DECIMAL(8,6)
END_LNG      DECIMAL(9,6)
MEMBER_CASUAL   STRING
```

我们将在数据库中创建一个包含上述定义的表，并将下载的 csv 文件加载到该表中。

## 通过 Web UI 将数据加载到 Snowflake

如果您没有 Snowflake 帐户，可以申请试用帐户。Snowflake 使从网址 [`https://signup.snowflake.com/`](https://signup.snowflake.com/) 申请试用帐户变得非常简单。

如果您已有 Snowflake 用户帐户，则可以按照以下步骤加载之前下载的 csv 文件。

### 登录您的 Snowflake 帐户

使用 Snowflake 提供的 URL 以及在初始注册时创建的用户 ID 和密码登录您的帐户。图 12-2 显示了 Snowflake 帐户的登录页面。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig2_HTML.jpg](img/513783_1_En_12_Fig2_HTML.jpg)

图 12-2

Snowflake 登录页面

### 创建数据库

要创建表并加载数据，我们需要首先创建一个容器对象，即数据库。要创建数据库，请点击 Snowflake 起始页左上角附近的 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figa_HTML.gif](img/513783_1_En_12_Figa_HTML.gif) 图标。然后点击 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figb_HTML.gif](img/513783_1_En_12_Figb_HTML.gif)，系统将提示输入数据库详细信息。图 12-3 显示了帐户中的数据库列表。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig3_HTML.png](img/513783_1_En_12_Fig3_HTML.png)

图 12-3

数据库页面

在“创建数据库”弹出屏幕上，为“名称”参数（必填）输入值 `ANALYTICS_DB`，填写“注释”参数（可选）的值，然后点击 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figc_HTML.gif](img/513783_1_En_12_Figc_HTML.gif)。

图 12-4 显示了用于输入数据库名称和注释的弹出屏幕。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig4_HTML.png](img/513783_1_En_12_Fig4_HTML.png)

图 12-4

创建数据库弹出屏幕

### 创建模式

创建数据库后，点击 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figd_HTML.jpg](img/513783_1_En_12_Figd_HTML.jpg) 数据库名称。图 12-5 显示了列出 `ANALYTICS_DB` 的数据库页面。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig5_HTML.jpg](img/513783_1_En_12_Fig5_HTML.jpg)

图 12-5

显示现有数据库列表的数据库页面

现在是在 `ANALYTICS_DB` 数据库中创建模式的时候了。转到“模式”选项卡，然后点击 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Fige_HTML.gif](img/513783_1_En_12_Fige_HTML.gif)。图 12-6 显示了 `ANALYTICS_DB` 数据库中的模式列表。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig6_HTML.png](img/513783_1_En_12_Fig6_HTML.png)

图 12-6

显示 `ANALYTICS_DB` 数据库内现有模式列表的页面

要完成模式创建步骤，在“创建模式”弹出屏幕中，为“名称”参数（必填）输入值 `CITIBIKE`，填写“注释”参数（可选）的值，然后点击 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figf_HTML.gif](img/513783_1_En_12_Figf_HTML.gif)。

图 12-7 显示了用于输入模式名称和注释的弹出屏幕。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig7_HTML.jpg](img/513783_1_En_12_Fig7_HTML.jpg)

图 12-7

创建模式弹出屏幕



### 创建表

现在，数据库和模式已创建完成。在接下来的步骤中，我们将创建一个表，并将 Citi Bike NYC 数据加载到该表中。

让我们在 `ANALYTICS_DB` 数据库中的 `CITIBIKE` 模式下创建一个表。点击靠近左上角的“数据库”图标。

图 12-8 展示了显示有 `ANALYTICS_DB` 的数据库页面。

![显示数据库列表的页面](img/513783_1_En_12_Fig8_HTML.jpg)

从数据库列表中，点击数据库名称，然后选择“表”选项卡。图 12-9 展示了 `ANALYTICS_DB` 中的表列表（此时该列表为空）。

![ANALYTICS_DB 数据库中的表](img/513783_1_En_12_Fig9_HTML.jpg)

要创建新表，请点击“+”图标，在弹出的屏幕中为各参数输入值。“表名称”是必填项，对于“模式名称”，下拉菜单中应已默认选择了 `CITIBIKE` 值（如果没有，请手动从下拉菜单中选择），输入“注释”的值，并通过点击列输入区域中的“+”图标来添加列（列名称和数据类型列表已在“下载数据集”一节中提供）。您必须为要添加到表中的每一列点击“添加”。输入所有列后，点击“创建”按钮。

为了方便起见，本节末尾提供了一个用于创建 `CITIBIKE_NYC` 表的 DDL 脚本。您可以在工作表中运行该脚本，并可以跳过此通过向导创建表的步骤。

图 12-10 展示了创建表所需填充的所有参数。

![创建表弹出屏幕](img/513783_1_En_12_Fig10_HTML.png)

表成功创建后，您应该会看到类似下图的表定义。图 12-11 展示了 `ANALYTICS_DB` 数据库中 `CITIBIKE` 模式下 `CITIBIKE_NYC` 表的定义。

![CITIBIKE_NYC 表的列列表](img/513783_1_En_12_Fig11_HTML.png)

除了通过向导创建表，您也可以在工作表中运行以下 DDL。这是一种简单的替代方法，但您将得到相同的结果：

```sql
CREATE TABLE "ANALYTICS_DB"."CITIBIKE"."CITIBIKE_NYC"
("RIDE_ID" STRING,
"RIDEABLE_TYPE" STRING,
"STARTED_AT" TIMESTAMP,
"ENDED_AT" TIMESTAMP,
"START_STATION_NAME" STRING,
"START_STATION_ID" STRING,
"END_STATION_NAME" STRING, "END_STATION_ID" STRING,
"START_LAT" DECIMAL(8,6),
"START_LNG" DECIMAL(9,6),
"END_LAT" DECIMAL(8,6),
"END_LNG" DECIMAL(9,6),
"MEMBER_CASUAL" STRING)
COMMENT = 'CitiBike NYC 数据表';
```

### 加载表

要将之前下载的 csv 文件中的数据加载到表中，请点击“表”选项卡正下方的“加载数据”图标。

#### 选择仓库

由于这是一个加载操作，我们需要在加载上下文中提供一个仓库（计算资源）。从下拉菜单中选择一个仓库，然后点击“下一步”按钮。

图 12-12 展示了一个用于将数据从源文件加载到表的弹出式向导。

![选择仓库](img/513783_1_En_12_Fig12_HTML.png)

#### 选择源文件

保持选中“从您的计算机加载文件”选项，然后点击“选择文件”图标。

图 12-13 展示了源文件选择选项。

![选择要加载的源文件](img/513783_1_En_12_Fig13_HTML.png)

从实际文件列表中，选择之前下载的解压后的 csv 文件，然后点击“打开”按钮。

图 12-14 展示了选定的待加载源文件。

![选定的待加载文件及其属性](img/513783_1_En_12_Fig14_HTML.png)

#### 创建文件格式

如前一节所述，文件格式是可选对象。但建议创建这些对象，并在加载类似结构化数据集时与 COPY 命令一起重用它们。

要创建新的文件格式，请点击下拉列表旁边的“+”图标。

图 12-15 展示了用于创建或选择文件格式的“文件格式”屏幕。

![文件格式选择](img/513783_1_En_12_Fig15_HTML.jpg)

在“创建文件格式”弹出屏幕中，为“文件格式名称”参数输入值 `CSV_FILE_FORMAT`。由于文件包含标题行，请在“要跳过的标题行数”字段中输入值 `1`，其余设置保留默认值。向下滚动以查看更多详细信息，然后点击“创建”按钮。图 12-16 展示了创建新文件格式的参数和值。

![创建文件格式弹出屏幕](img/513783_1_En_12_Fig16_HTML.jpg)

由于现在新创建的文件格式（`CSV_FILE_FORMAT`）已显示在下拉菜单中，请点击“加载”按钮。图 12-17 展示了从下拉菜单中选择的文件格式。

![从下拉菜单中选择文件格式](img/513783_1_En_12_Fig17_HTML.jpg)



### 错误处理

加载数据过程的最后一步是指定错误处理选项。如你所见，有四个不同的选项可供选择。这些选项的描述不言自明，我们保持选中默认选项即可。

图 12-18 显示了数据加载过程中的错误处理加载选项。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig18_HTML.png](img/513783_1_En_12_Fig18_HTML.png)

图 12-18
数据加载错误处理选项

最后，点击 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figt_HTML.jpg](img/513783_1_En_12_Figt_HTML.jpg) 开始从指定文件将数据加载到表中。

现在，Snowflake 在将文件加载到表之前，会对文件进行加密并将其暂存在内部阶段。

在数据加载过程中，后台会使用 `PUT` 和 `COPY` 命令。我们将在本节后面讨论 `PUT` 和 `COPY` 命令。

Snowflake 管理的阶段用于在通过 `COPY` 命令将文件加载到表之前，临时暂存这些文件。加载过程成功后，文件会被自动删除。

图 12-19 展示了使用 `PUT` 命令对文件进行加密的过程。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig19_HTML.jpg](img/513783_1_En_12_Fig19_HTML.jpg)

图 12-19
将文件移至阶段前进行文件加密

图 12-20 展示了使用 `PUT` 命令暂存加密文件的过程。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig20_HTML.jpg](img/513783_1_En_12_Fig20_HTML.jpg)

图 12-20
将加密文件移至阶段

当加载成功时，你应该会看到如图 12-21 所示的结果屏幕。文件名可能有所不同（取决于你下载的最新文件）。图 12-21 显示了反映已解析行数和成功加载行数的加载结果屏幕。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig21_HTML.jpg](img/513783_1_En_12_Fig21_HTML.jpg)

图 12-21
显示文件中已解析行数与已加载行数的结果屏幕

#### 验证结果

要检查已加载的行数和表的大小，请点击顶部的 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figu_HTML.jpg](img/513783_1_En_12_Figu_HTML.jpg)，然后展开 `ANALYTICS_DB` 数据库和 `CITIBIKE` 架构，并将鼠标悬停在 `CITIBIKE_NYC` 表上。你应该会看到如下详细信息。图 12-22 显示了已加载表的行数和大小。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig22_HTML.jpg](img/513783_1_En_12_Fig22_HTML.jpg)

图 12-22
包含名称、创建时间、所有者、行数和大小的表元数据

如果你想查看表中的行，可以在工作表中对该表运行 select 语句：

```
select * from ANALYTICS_DB.CITIBIKE.CITIBIKE_NYC;
```

图 12-23 显示了在工作表中查询时从表返回的结果。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig23_HTML.png](img/513783_1_En_12_Fig23_HTML.png)

图 12-23
查询及其结果

至此，通过 Web UI 将数据加载到表的操作完成。

**重要说明**：通过 Web UI 加载数据适用于数量少、体积小（建议不超过 50 MB）的文件。任何更大的文件都可能导致性能问题或浏览器崩溃。

## 删除并重新创建对象

### 删除对象

我们将删除上一节中通过 Web UI 创建的对象。

打开一个新的工作表并运行以下命令：

```
use role sysadmin;
-- 以下命令将删除数据库
-- 及其中的所有对象。
drop database analytics_db;
```

删除数据库将删除其中的所有对象。无需单独删除对象，例如架构、文件格式、表等。

## 重新创建对象

现在，我们将重新创建通过 SnowSQL 再次加载数据所需的对象。我们将通过 SQL 命令创建这些对象。

为此，请打开一个新的工作表并运行以下命令：

```
use role sysadmin;
--创建数据库
create database analytics_db comment ="用于 Citibike 数据的数据库";
create schema  citibike comment="用于 Citibike 数据的架构";
use database analytics_db;
use schema citibike;
--创建表
CREATE TABLE "ANALYTICS_DB"."CITIBIKE"."CITIBIKE_NYC"
("RIDE_ID" STRING,
"RIDEABLE_TYPE" STRING,
"STARTED_AT" TIMESTAMP,
"ENDED_AT" TIMESTAMP,
"START_STATION_NAME" STRING,
"START_STATION_ID" STRING,
"END_STATION_NAME" STRING, "END_STATION_ID" STRING,
"START_LAT" DECIMAL(8,6),
"START_LNG" DECIMAL(9,6),
"END_LAT" DECIMAL(8,6),
"END_LNG" DECIMAL(9,6), "MEMBER_CASUAL" STRING)
COMMENT = '用于 CitiBike NYC 数据的表';
--创建文件格式
CREATE FILE FORMAT "ANALYTICS_DB"."CITIBIKE".CSV_FILE_FORMAT
TYPE = 'CSV'
COMPRESSION = 'AUTO'
FIELD_DELIMITER = ','
RECORD_DELIMITER = '\n'
SKIP_HEADER = 1
FIELD_OPTIONALLY_ENCLOSED_BY = 'NONE'
TRIM_SPACE = FALSE
ERROR_ON_COLUMN_COUNT_MISMATCH = TRUE
ESCAPE = 'NONE'
ESCAPE_UNENCLOSED_FIELD = '\134'
DATE_FORMAT = 'AUTO'
TIMESTAMP_FORMAT = 'AUTO'
NULL_IF = ('\\N');
--创建内部命名阶段
CREATE STAGE "ANALYTICS_DB"."CITIBIKE".SNFK_INTERNAL_STAGE
COMMENT = 'Snowflake 管理的内部命名阶段';
```

回想一下，通过 Web UI 加载数据时，Snowflake 会使用内部暂存区来移动文件，将它们加载到表中，并在加载完成后将其删除。

但是，在本节中，我们将使用内部命名阶段 (`SNFK_INTERNAL_STAGE`) 通过 `PUT` 命令移动文件，然后使用 `COPY` 命令加载到表中。

## PUT 和 COPY 命令

### PUT 命令

此命令支持将文件从客户端本地的本地存储直接上传到 Snowflake 的内部阶段，即表阶段、用户阶段和命名阶段。这些阶段之间的区别在本章前面已作解释。

Snowflake 不支持使用 `PUT` 命令将文件上传到外部阶段。

`PUT` 命令不支持在 Web UI 中显式运行，但 ODBC 和 JDBC 驱动程序以及 Python Connector 支持该命令。它总是在将文件复制到内部阶段之前对其进行加密和压缩。

可以指定 `PARALLEL` 参数来设置用于将文件上传到内部阶段的线程数。



### 复制到 `<table>` 命令

`COPY` 是一个 SQL 命令，用于将文件中的数据批量并行加载到表中。

使用 `COPY` 命令，可以从外部位置或引用外部位置（Amazon S3、Google Cloud Storage 或 Microsoft Azure）的命名外部阶段加载文件。

当文件使用 `PUT` 命令暂存到内部阶段后，可以使用 `COPY` 命令将数据从暂存文件加载到表中。

`COPY` 支持加载格式为 CSV、JSON、AVRO、ORC、PARQUET 或 XML 的文件格式中的数据。可以通过指定单个文件名或正则表达式模式来识别文件。

`VALIDATION_MODE` 参数有助于识别文件中的错误或问题，而无需将其加载到表中。

以下验证选项指定返回结果：

- `RETURN_<n>_ROWS`：验证 `<n>` 行数据，例如，`RETURN_10_ROWS` 验证前 10 行。
- `RETURN_ERRORS`：返回所有文件中的所有错误。
- `RETURN_ALL_ERRORS`：返回所有文件中的所有错误，包括之前部分加载的文件中的错误。

对于在加载期间转换数据的 `COPY` 语句，不支持 `VALIDATION_MODE` 参数。

`ON_ERROR` 参数可用于指定在数据加载过程中发生错误时要执行的操作。

以下值指定实际的操作：

- `CONTINUE`：继续将文件加载到表中。
- `SKIP_FILE`：跳过任何包含错误的文件。
- `SKIP_FILE_<num>`：如果错误数等于或超过参数中指定的数字（即 `SKIP_FILE_10`，对应于 10 个错误的阈值），则跳过该文件。
- `SKIP_FILE_<num>%`：如果错误数等于或超过参数中指定的百分比（即 `SKIP_FILE_10%`，对应于 10% 错误的阈值），则跳过该文件。
- `ABORT_STATEMENT`：在加载过程中遇到任何错误时中止操作。此为该参数的默认值。

在数据加载期间，`COPY` 命令支持一些转换函数（更多详情请参阅文档）。

## 通过 SnowSQL 加载数据

`SnowSQL` 是使用 Snowflake Connector for Python 开发的命令行界面 (CLI) 客户端，该 CLI 支持交互和批处理模式，用于连接到 Snowflake 的云数据平台并执行 DDL 和 DML 命令。

该工具支持在各种版本的 Linux、MacOS 和 Windows 上运行。

### 下载 SnowSQL

CLI 客户端是一个可执行文件，可直接从您登录的 Snowflake 账户中下载。要下载可执行文件，请单击“帮助”，然后从菜单中选择“下载”。

图 12-24 显示了下载 SnowSQL CLI 客户端的操作路径。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig24_HTML.png](img/513783_1_En_12_Fig24_HTML.png)

图 12-24 – 下载 SnowSQL CLI 客户端

在弹出的下载界面中，点击 ![../images/513783_1_En_12_Chapter/513783_1_En_12_Figv_HTML.gif](img/513783_1_En_12_Figv_HTML.gif) 下载最新版本。这将引导您进入官方的 Snowflake 仓库网站。

图 12-25 显示了存放 SnowSQL 可执行文件的 Snowflake 公共仓库。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig25_HTML.png](img/513783_1_En_12_Fig25_HTML.png)

图 12-25 – SnowSQL 的仓库主页

导航文件夹结构，点击您要安装 SnowSQL 的操作系统对应的文件夹。图 12-26 显示了 SnowSQL CLI 可执行文件的操作系统级文件夹结构。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig26_HTML.png](img/513783_1_En_12_Fig26_HTML.png)

图 12-26 – 操作系统级文件夹结构

我们计划在 Windows 机器上下载并安装 SnowSQL，因此请选择最新的 Windows MSI 文件。图 12-27 显示了 SnowSQL CLI 的可执行文件。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig27_HTML.png](img/513783_1_En_12_Fig27_HTML.png)

图 12-27 – 适用于 Windows 的 SnowSQL MSI 的各种版本

### 安装 SnowSQL

安装 SnowSQL CLI 非常简单。下载适用于 Windows 的 MSI 文件后，单击它打开安装向导，并按照屏幕上的说明进行操作。

打开命令提示符并输入 `snowsql` 来验证安装。这应返回帮助信息。图 12-28 显示了 SnowSQL CLI 的选项。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig28_HTML.jpg](img/513783_1_En_12_Fig28_HTML.jpg)

图 12-28 – 从命令提示符运行 `snowsql` CLI

### 登录并设置上下文

要通过 SnowSQL 登录 Snowflake，请打开命令提示符并运行 `snowsql` CLI 命令。

我们将在 SnowSQL 中使用 `-a`（账户名称）和 `-u`（用户名）参数。根据提示输入密码：

例如 `> snowsql -a yxxxxxx.us-east-1 -u XXXXX`

账户名称可能因云提供商和区域而异。账户名称就是 Snowflake 账户 URL 中去掉 `snowflakecomputing.com` 域名的部分。这是 Snowflake 账户名称的构成方式：`账户自身名称.区域名称.提供商名称`。

成功登录 SnowSQL 后，使用用户角色、数据库和模式设置上下文。图 12-29 显示了 snowsql 命令行登录信息以及使用 `USE` 命令进行上下文设置。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig29_HTML.jpg](img/513783_1_En_12_Fig29_HTML.jpg)

图 12-29 – 使用 `snowsql` CLI 登录及上下文设置

### 从内部阶段列出文件

从之前创建的内部阶段中列出文件。结果应显示没有文件。由于我们使用的是命名内部阶段，因此需要在名称前添加 `@` 前缀。图 12-30 显示了从 snowsql CLI 列出命名内部阶段文件的命令。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig30_HTML.jpg](img/513783_1_En_12_Fig30_HTML.jpg)

图 12-30 – 从命名内部阶段列出文件



### 使用 PUT 命令暂存文件

运行 `PUT` 命令将本地文件复制到内部暂存区，假设该文件是 `C:\temp` 目录下的*唯一*文件，因为我们使用了 `*.*` 的通配符语法。

例如，在 Windows 上：

:> `PUT file://c:\temp\*.* @SNFK_INTERNAL_STAGE`

例如，在 MacOS 上——假设文件是 `/tmp` 目录下的唯一文件：

:> `PUT file:///tmp/*.* @SNFK_INTERNAL_STAGE`

如果你只想指定一个文件，可以在 MacOS 的 `/tmp` 目录下这样做：

:> `PUT file:///tmp/JC-202105-citibike-tripdata.csv @SNFK_INTERNAL_STAGE`

如果你只想指定一个文件，可以在 MacOS 的 `/tmp` 目录下这样做：

:> `PUT file://~/Downloads/JC-202105-citibike-tripdata.csv @SNFK_INTERNAL_STAGE`

`PUT` 命令会在将文件复制到内部暂存区之前对其进行加密和压缩。图 12-31 展示了执行 `PUT` 命令，将文件从客户端机器的 Temp 目录复制到名为 `SNFK_INTERNAL_STAGE` 的命名内部暂存区的过程。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig31_HTML.png](img/513783_1_En_12_Fig31_HTML.png)

图 12-31

暂存文件的 PUT 命令

运行 `LIST` 命令以列出内部暂存区中的文件：

例如 :> `LIST @SNFK_INTERNAL_STAGE`

图 12-32 显示了来自命名内部暂存区 `SNFK_INTERNAL_STAGE` 的文件列表。如您所见，该文件已自动使用 gzip 进行了压缩。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig32_HTML.png](img/513783_1_En_12_Fig32_HTML.png)

图 12-32

列出命令

这表明文件已通过 SnowSQL 中的 `PUT` 命令成功从客户端机器复制。

### 使用 COPY 命令加载数据

运行带有适当参数的 `COPY` 命令。您会注意到这里我们没有使用文件格式对象。相反，参数直接与 `COPY` 命令配合使用：

```
e.g. > COPY INTO CITIBIKE_NYC FROM @SNFK_INTERNAL_STAGE FILE_FORMAT=CSV_FILE_FORMAT;
```

图 12-33 展示了使用 `COPY` 命令将内部暂存区中的数据加载到表的过程。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig33_HTML.png](img/513783_1_En_12_Fig33_HTML.png)

图 12-33

复制命令

#### 验证结果

一旦 `COPY` 命令成功运行，请验证结果。

图 12-34 显示了来自表中的行数结果。

![../images/513783_1_En_12_Chapter/513783_1_En_12_Fig34_HTML.jpg](img/513783_1_En_12_Fig34_HTML.jpg)

图 12-34

查询与结果

## 总结

Snowflake 是一个云数据平台，凭借其现代化的架构和丰富的功能集，支持各种工作负载。Snowflake 从底层开始即为云构建，并且支持所有主流云提供商（AWS、GCP、Azure）。

有多种方法可以使用其原生工具/命令或第三方工具将数据加载到 Snowflake 中。Web UI 提供了一种简便的方法来创建对象，并通过向导加载较小的文件。SnowSQL CLI 提供了一种安全且简便的方法，将数据从支持的客户端机器复制并加载到 Snowflake 表中。

这两种选项不依赖于云提供商的存储（外部暂存区），并且可以用于安全地传输数据，并以并行和高效的方式将数据加载到表中。

