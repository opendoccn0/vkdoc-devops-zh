# 13. 卸载数据

在继续之前，请确保您已复习第 12 章。您应该熟悉 Snowflake 暂存区、浏览 Snowflake Web 界面以及 SnowSQL 命令行界面 (CLI) 工具。您还需要在本地机器上下载并安装 SnowSQL CLI 工具。在本章中，我们将讨论使用 `COPY INTO <location>` 命令和 SnowSQL CLI 的 `GET` 命令，将数据从 Snowflake 表以及 SQL 语句的结果卸载到文件中。

卸载数据的过程与加载数据非常相似，只是方向相反。我们将保持简单，并使用 Snowflake 提供的示例数据集。让我们深入了解一下吧！

## 示例数据集

每个 Snowflake 账户在 `SNOWFLAKE_SAMPLE_DATA` 数据库中都包含 TPC-H 和 TPC-DS 的示例数据集。您不需要熟悉这些数据集、实体和关系；但如果您好奇并想详细了解，可以访问以下 URL 了解更多信息：

TPC-H: [`www.tpc.org/tpch/`](http://www.tpc.org/tpch/)

TPC-DS: [`www.tpc.org/tpc_documents_current_versions/pdf/tpc-ds_v2.5.0.pdf`](http://www.tpc.org/tpc_documents_current_versions/pdf/tpc-ds_v2.5.0.pdf)

在我们的案例中，我们将使用 TPC-H 数据集。图 13-1 显示了 TPC-H 数据集的实体关系图。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig1_HTML.png](img/513783_1_En_13_Fig1_HTML.png)

图 13-1

实体关系图

Snowflake 提供了四个不同的模式，每个模式的行大小各异，供客户测试扩展因子。我们将专注于 `TPCH_SF10` 模式，从表/查询中读取数据，使用 `COPY INTO <location>` 命令将数据卸载到内部暂存区中的文件中，并使用 `GET` 命令将文件下载到本地机器。

## 设置上下文

如果您已经拥有 Snowflake 用户账户，则可以按照步骤将数据卸载到文件中。所有系统定义的角色都可以访问 `SNOWFLAKE_SAMPLE_DATA` 数据库中的示例数据集。

我们不会创建任何对象，例如数据库、模式或表。我们只需要创建一个命名内部***暂存区***对象，用于暂存卸载的文件。我们将设置 `DEMO_DB` 数据库、`PUBLIC` 模式以及 `SYSADMIN` 角色作为我们的工作表和 CLI 上下文。

### 登录您的 Snowflake 账户

使用您的用户名和密码登录您的 Snowflake 账户。如果您还没有账户，请查看上一章中关于如何注册试用账户的说明。图 13-2 显示了 Snowflake 账户的登录页面。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig2_HTML.jpg](img/513783_1_En_13_Fig2_HTML.jpg)

图 13-2

Snowflake 登录页面



## 创建 Stage

让我们在 `DEMO_DB` 数据库的 `PUBLIC` 模式中创建一个 stage 对象。点击靠近左上角的数据库图标 ![../images/513783_1_En_13_Chapter/513783_1_En_13_Figa_HTML.jpg](img/513783_1_En_13_Figa_HTML.jpg)。

图 13-3 显示了列出 `DEMO_DB` 的数据库页面。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig3_HTML.png](img/513783_1_En_13_Fig3_HTML.png)

图 13-3

显示现有数据库列表的数据库页面

从数据库列表中，点击 ![../images/513783_1_En_13_Chapter/513783_1_En_13_Figb_HTML.jpg](img/513783_1_En_13_Figb_HTML.jpg) 数据库名称，然后选择 ![../images/513783_1_En_13_Chapter/513783_1_En_13_Figc_HTML.jpg](img/513783_1_En_13_Figc_HTML.jpg) 选项卡。图 13-4 显示了 `DEMO_DB` 中的 stage 列表（此时为空）。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig4_HTML.png](img/513783_1_En_13_Fig4_HTML.png)

图 13-4

`DEMO_DB` 数据库中的 Stage

要创建新的 stage，请点击 ![../images/513783_1_En_13_Chapter/513783_1_En_13_Figd_HTML.gif](img/513783_1_En_13_Figd_HTML.gif) 图标；在弹出的窗口中，选择 **Snowflake 托管** 位置选项，然后点击 ![../images/513783_1_En_13_Chapter/513783_1_En_13_Fige_HTML.gif](img/513783_1_En_13_Fige_HTML.gif)。图 13-5 显示了用于暂存文件的位置选项（内部和外部）。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig5_HTML.png](img/513783_1_En_13_Fig5_HTML.png)

图 13-5

Stage 选项

在下一个界面中，输入参数值。名称应为 `OUTBOUND_INT_STAGE`（必填）。对于模式名称，下拉菜单中应已选择默认值 `PUBLIC`（如果没有，请从下拉菜单中手动选择）。备注应为 `Outbound Internal Named Stage`（可选）。点击 ![../images/513783_1_En_13_Chapter/513783_1_En_13_Figf_HTML.gif](img/513783_1_En_13_Figf_HTML.gif)。图 13-6 显示了 *创建 Stage* 的输入值。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig6_HTML.jpg](img/513783_1_En_13_Fig6_HTML.jpg)

图 13-6

Stage 输入值

一旦 stage 创建完成，您应该能看到 stage 的详细信息。图 13-7 显示了刚刚创建的 stage 详细信息。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig7_HTML.png](img/513783_1_En_13_Fig7_HTML.png)

图 13-7

Stage (`OUTBOUND_INT_STAGE`) 详细信息

**位置** 列的值为 `Snowflake`，表明此 stage 是一个 Snowflake 托管的内部 Stage。

除了通过向导创建 stage 之外，您还可以在工作表中运行以下 DDL。这是一种简单的替代方法，结果相同：

```
CREATE STAGE "DEMO_DB"."PUBLIC".OUTBOUND_INT_STAGE COMMENT = 'Outbound Internal Named Stage';
```

## `COPY INTO <location>` 和 `GET` 命令

### `COPY INTO <location>` 命令

`COPY INTO <location>` 是一个 SQL 命令，用于将表中的数据（批量）卸载到文件中，并支持并行处理（即，当提取到多个文件时）。

使用 `COPY INTO <location>` 命令，可以将数据从表或 SQL 语句（结果）中卸载到 Snowflake 托管的 stage（用户、表或内部命名）、外部位置或引用外部位置（Amazon S3、Google Cloud Storage 或 Microsoft Azure）的命名外部 Stage 的文件中。

当文件暂存到 Snowflake 内部 Stage 时，可以使用 `GET` 命令将文件下载到其他工作站或服务器。

在撰写本文时，`COPY INTO <location>` 支持将数据卸载为 CSV、TSV 等类型的定界文本文件，以及 JSON 或 PARQUET 格式的文件。必须使用 `SELECT` 语句从表中卸载数据。Snowflake 默认使用 gzip 压缩对文件进行压缩。通过使用 `COMPRESSION` 参数，您可以指定任何有效的压缩选项。目前，`COMPRESSION` 参数可用的选项有 `AUTO`、`GZIP`、`BZ2`、`BROTLI`、`ZSTD`、`DEFLATE`、`RAW_DEFLATE` 和 `NONE`。有关最新的支持压缩选项，请参阅最新的 Snowflake 文档：[`https://docs.snowflake.com/en/sql-reference/sql/copy-into-location.html`](https://docs.snowflake.com/en/sql-reference/sql/copy-into-location.html)。

#### 拆分到多个文件

`COPY INTO <location>` 的 `SINGLE` 参数用于指定 `COPY` 命令应将数据卸载到单个文件还是多个文件。`SINGLE` 的默认值为 `false`。

数字（> 0）指定每个线程并行生成的每个文件的大小上限（以字节为单位）。请注意，实际文件大小和卸载的文件数量由数据总量和可用于并行处理的节点数决定。

`MAX_FILE_SIZE` 参数指定每个线程并行生成的每个文件的大小上限（以字节为单位）。`MAX_FILE_SIZE` 的默认设置为 `16777216` 字节（16 MB）。此参数的值最多可设置为 5 GB，具体取决于云提供商支持的大小限制。卸载的文件数量及其实际文件大小由可用于此操作的节点写入线程数、数据总量和 `MAX_FILE_SIZE` 设置决定。操作期间创建的所有文件的大小可能不一致。

## `GET` 命令

Snowflake `GET` 命令支持将文件从 Snowflake 的内部 Stage（即表、用户和命名 Stage）下载到客户端机器上的本地文件系统。Snowflake 不支持使用 `GET` 命令从外部 Stage 下载文件。`GET` 命令不支持在 Snowflake Web 界面中显式运行；但它受 SnowSQL CLI、ODBC 和 JDBC 驱动程序以及 Python Connector 支持。它在下载前始终对文件进行加密和压缩。

## 卸载数据

在本节中，我们将探索将表中的数据以及 `SELECT` 语句（结果）卸载到我们刚刚创建的内部 Stage 中。首先，点击顶部功能区菜单中的 ![../images/513783_1_En_13_Chapter/513783_1_En_13_Figg_HTML.jpg](img/513783_1_En_13_Figg_HTML.jpg)。在工作表中，设置上下文。图 13-8 显示了上下文菜单及其值。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig8_HTML.jpg](img/513783_1_En_13_Fig8_HTML.jpg)

图 13-8

工作表上下文



### 从表中导出

首先，我们列出内部阶段 `OUTBOUND_INT_STAGE` 中是否存在任何文件。图 13-9 展示了 Snowflake 的 `LIST` 命令及其结果。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig9_HTML.png](img/513783_1_En_13_Fig9_HTML.png)

*图 13-9：来自内部命名阶段的文件列表*

现在，让我们运行 `COPY INTO <location>` 命令，从 `SNOWFLAKE_SAMPLE_DATA` 数据库的 `TPCH_SF10` 模式中的 `CUSTOMER` 表卸载数据。图 13-10 展示了 `COPY INTO <location>` 命令及其结果。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig10_HTML.png](img/513783_1_En_13_Fig10_HTML.png)

*图 13-10：从表卸载数据的命令*

请注意，此 `COPY INTO <location>` 命令会将数据卸载到示例中 `outbound_int_stage` 内部阶段内的 `customer` 文件夹中。如果在命令中未指定 `SINGLE` 或 `MAX_FILE_SIZE` 参数，则将使用前述的默认值。由于 `COPY INTO <Location>` 中 `SINGLE` 选项的默认值为 `false`，因此我们可以预期会生成多个文件。让我们通过 `LIST` 命令查看文件属性。

### 从 SQL 语句导出

现在，我们使用一个查询将结果卸载到 `outbound_int_stage` 内部阶段中的 `mincostsupplier` 文件夹中。使用以下 TPC-H 查询，该查询会输出特定区域中特定零件的最低成本供应商。我们无需纠结于查询及其逻辑。我们在此的目的仅仅是导出结果：

```
-- 最低成本供应商查询
copy into @outbound_int_stage/mincostsupplier.csv
from
(select
s_acctbal,
s_name,
n_name,
p_partkey,
p_mfgr,
s_address,
s_phone,
s_comment
from
snowflake_sample_data.tpch_sf10.part,
snowflake_sample_data.tpch_sf10.supplier,
snowflake_sample_data.tpch_sf10.partsupp,
snowflake_sample_data.tpch_sf10.nation,
snowflake_sample_data.tpch_sf10.region
where
p_partkey = ps_partkey
and s_suppkey = ps_suppkey
and p_size = 10
and p_type like 'ECONOMY BURNISHED COPPER'
and s_nationkey = n_nationkey
and n_regionkey = r_regionkey
and r_name = 'AMERICA'
and ps_supplycost = (
select
min(ps_supplycost)
from
snowflake_sample_data.tpch_sf10.partsupp,
snowflake_sample_data.tpch_sf10.supplier,
snowflake_sample_data.tpch_sf10.nation,
snowflake_sample_data.tpch_sf10.region
where
p_partkey = ps_partkey
and s_suppkey = ps_suppkey
and s_nationkey = n_nationkey
and n_regionkey = r_regionkey
and r_name = 'AMERICA'
)
order by
s_acctbal desc,
n_name,
s_name,
p_partkey
)
single=TRUE;
```

注意，在此代码示例中，`COPY INTO <Location>` 参数 `SINGLE` 被设置为 `TRUE`。在这种情况下，我们可以预期只会生成一个输出文件。同时，输出文件的名称也是在复制命令中设置的。图 13-11 展示了包含 SQL 语句的卸载命令。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig11_HTML.png](img/513783_1_En_13_Fig11_HTML.png)

*图 13-11：卸载命令及其结果*

#### 验证结果

现在，让我们列出针对各用例卸载的文件。图 13-12 展示了执行 `COPY INTO <location>` 命令从表卸载数据后的 `LIST` 命令及其结果。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig12_HTML.png](img/513783_1_En_13_Fig12_HTML.png)

*图 13-12：卸载到 `outbound_int_stage/customer` 的文件列表*

图 13-13 展示了从一条 SQL 语句执行 `COPY INTO <location>` 命令后的 `LIST` 命令及其结果。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig13_HTML.png](img/513783_1_En_13_Fig13_HTML.png)

*图 13-13：卸载到 `outbound_int_stage/mincostsupplier` 的文件列表*

我们已分别将数据从一个表和一个 SQL 语句卸载到了 `outbound_int_stage` 内部阶段下的 `customer` 和 `mincostsupplier` 文件夹中。

## 通过 SnowSQL 下载数据

现在，我们使用 SnowSQL 通过 `GET` 命令将文件下载到本地工作站。

### 登录并设置上下文

要通过 SnowSQL 登录 Snowflake，请打开命令提示符并运行 `snowsql` CLI 命令。

我们将使用 SnowSQL 的 `-a`（账户名）和 `-u`（用户名）参数。在提示时，输入密码：

例如：> `snowsql -a yxxxxxx.us-east-1 -u XXXXX`

根据您的特定账户云提供商和区域，账户名可能有所不同。账户名就是 Snowflake 账户 URL 中去掉 `snowflakecomputing.com` 域名的部分。登录 SnowSQL 后，使用用户角色、数据库和模式设置上下文。图 13-14 展示了 `snowsql` 命令行登录信息以及使用 `USE` 命令设置上下文。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig14_HTML.png](img/513783_1_En_13_Fig14_HTML.png)

*图 13-14：使用 `snowsql` CLI 登录及上下文设置*

### 列出内部阶段中的文件

与 Web 用户界面类似，您可以在 SnowSQL 中使用 `LIST` 命令轻松列出 Snowflake 内部阶段中的文件。图 13-15 展示了在 SnowSQL CLI 中列出命名内部阶段文件的命令示例。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig15_HTML.png](img/513783_1_En_13_Fig15_HTML.png)

*图 13-15：来自命名内部阶段的文件列表*

### 使用 GET 命令下载文件

运行 `GET` 命令，将文件从内部阶段复制到您的本地目录：

```
GET @outbound_int_stage file://c:\temp;
```

`GET` 命令将加密文件并将其从您的 Snowflake 内部阶段复制到本地 Temp 目录。图 13-16 展示了执行 `GET` 命令，将文件从名为 `outbound_int_stage` 的命名内部阶段复制到客户端机器上的 Temp 目录的过程。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig16_HTML.png](img/513783_1_En_13_Fig16_HTML.png)

*图 13-16：使用 GET 命令从内部阶段下载文件*

让我们查看一下从 Snowflake 内部阶段下载到本地 Temp 目录的文件列表。图 13-17 展示了使用 `GET` 命令下载的文件列表。

![../images/513783_1_En_13_Chapter/513783_1_En_13_Fig17_HTML.png](img/513783_1_En_13_Fig17_HTML.png)

*图 13-17：来自内部阶段的文件列表*

我们现在已成功将数据从表及 SQL 语句卸载到内部阶段，并使用 `GET` 命令将文件从内部阶段下载到了工作站。

## 总结

Snowflake 使向内部和外部阶段卸载数据变得简单易行。始终建议优先使用 Snowflake Data Cloud 独特的数据共享功能，以进行简单且受控的操作来共享数据。然而，基于您的业务需求，有时您需要导出或卸载数据。正如我们所见，从 Snowflake 表及 SQL 语句批量卸载数据到文件并下载数据非常容易。SnowSQL CLI 提供了一种安全简便的方式，可将数据下载到支持的客户端机器。本章讨论的这些选项不依赖于云提供商存储（外部阶段），可用于安全地传输和卸载来自表或 SQL 语句的数据，具有并行性和高效率，并能将数据下载到支持的客户端。



