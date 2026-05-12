# SnowSQL 简介

Snowflake 提供了一个名为 `SnowSQL` 的命令行客户端，允许您以编程方式与平台交互。这使您可以执行所有 DDL 和 DML 操作，包括从表中加载和卸载数据。

您可以在交互模式（Windows 命令提示符或 Linux Shell 中）或批处理模式下运行 `SnowSQL`。

为了便于您使用，Snowflake 在其 Web 界面中巧妙地集成了一个下载区域。在此区域中，提供了适用于 Windows、macOS 和 Linux 的 `SnowSQL` 版本。您可以通过单击 Web 界面中的“帮助”图标找到该区域（图 10-1）。

![](img/515366_1_En_10_Fig1_HTML.jpg)

图 10-1

Web 界面中的“帮助”图标

接下来，单击下拉菜单中的下载按钮（图 10-2）。

![](img/515366_1_En_10_Fig2_HTML.jpg)

图 10-2

下拉菜单中的下载按钮

您将看到一个包含多个下载选项的窗口（图 10-3）。

![](img/515366_1_En_10_Fig3_HTML.png)

图 10-3

下载区域

您只需要在主版本和次版本升级时安装 SnowSQL，因为 Snowflake 会在后台自动处理补丁和更新。

有关最新支持的版本，请查看 [`https://docs.snowflake.com/en/user-guide/snowsql.html#snowsql-cli-client`](https://docs.snowflake.com/en/user-guide/snowsql.html%2523snowsql-cli-client)。

有关所有支持操作系统的安装指南，请访问：[`https://docs.snowflake.com/en/user-guide/snowsql-install-config.html#installing-snowsql`](https://docs.snowflake.com/en/user-guide/snowsql-install-config.html%2523installing-snowsql)。

## 版本与更新

要检查您当前运行的 SnowSQL 版本，可以在命令提示符下执行以下命令：

```
snowsql -v
```

图 10-4 显示了此命令的输出。

![](img/515366_1_En_10_Fig4_HTML.jpg)

图 10-4

SnowSQL 版本

当 Snowflake 发布新的主版本时，通常会引入重大改进。需要注意的是，这也会破坏向后兼容性。在这种情况下，您需要下载并安装一个新版本。

次版本的变更会引入新功能，以支持 SnowSQL 或其支持的 Snowflake 服务的增强功能。尽管您不需要下载次版本升级，但 Snowflake 仍推荐您这样做。

如前所述，对于所有其他发布和补丁，Snowflake 会自动为您处理。每次您运行 `SnowSQL` 时，它都会检查 SnowSQL 存储库中是否存在更新的版本。如果存在，它会在后台下载，以便下次打开 `SnowSQL` 时准备就绪。

您可以通过运行以下命令来禁用这些更新：

```
snowsql –noup
```

## 配置文件

SnowSQL 配置文件以 UTF-8 编码存储连接参数、默认设置和变量。根据您的操作系统，您可以在以下位置找到该文件：

```
Linux/macOS
~/.snowsql/
Windows
%USERPROFILE%\.snowsql\
```

在该文件的连接部分，您可以存储 Snowflake 的默认连接参数，例如账户标识符以及默认数据库和仓库的登录凭据。

**注意**

密码以明文形式存储在文件中，因此您需要锁定该文件并限制访问。

您还可以拥有多个连接，这在不同环境中非常有用。您只需将它们定义为命名连接即可。

```
[connections.my_company_warehouse_dev]
accountname = myorganization-myaccount
username = jbloggs
password = xxxxxxxxxxxxxxxxxxxx
dbname = dev
schemaname = orders
warehousename = development_wh
```

然后，您可以使用以下连接连接到 Snowflake：

```
snowsql -c my_company_warehouse_dev
```

此外，您可以使用 `-o` 参数在连接上设置一系列选项，如下所示：

```
#accountname =    # 连接到 Snowflake 的账户标识符。
#username =       # 账户中的用户名。可选。
#password =       # 用户密码。可选。
#dbname =         # 默认数据库。可选。
#schemaname =     # 默认模式。可选。
#warehousename =  # 默认仓库。可选。
#rolename =       # 默认角色。可选。
#authenticator =  # 认证器：'snowflake'、'externalbrowser'（使用任何 IdP 和 Web 浏览器）、https://.okta.com（本地使用 Okta）、'oauth'（使用 OAuth 进行认证）。
```

**注意**

## 认证

SnowSQL 支持密钥对认证，但不支持使用未加密的私钥。有关 Snowflake 安全模型的更多信息，请参见第 4 章。



### 使用 SnowSQL

让我们来看看如何使用 SnowSQL 执行一些常见操作。首先，创建一个到您账户的连接：

```
snowsql -a  -u ;
```

在上述代码片段中，`-a` 标志代表账户，`-u` 代表用户名。请注意，在指定账户标识符时，应省略 `snowflakecomputing.com` 域名。参见图 10-5。

![](img/515366_1_En_10_Fig5_HTML.jpg)

图 10-5  
使用 SnowSQL 连接到 Snowflake

现在您已连接到 Snowflake，可以创建一个数据库了。

```
create or replace database development;
```

默认情况下，这会在公共模式中创建一个数据库，并自动将上下文切换到该数据库（图 10-6）。

![](img/515366_1_En_10_Fig6_HTML.jpg)

图 10-6  
使用 SnowSQL 创建数据库

您可以随时通过以下方式检查当前活动的数据库：

```
select current_database();
```

创建表也同样简单直接：

```
create or replace table cust_orders (
order_id int,
first_name string,
last_name string,
email string,
street string,
city string
);
```

图 10-7 展示了执行 `create table` 命令后的输出结果。

![](img/515366_1_En_10_Fig7_HTML.jpg)

图 10-7  
使用 SnowSQL 创建表

在加载任何数据之前，您需要先创建一个虚拟仓库。

```
create or replace warehouse development_wh with
warehouse_size='X-SMALL'
auto_suspend = 180
auto_resume = true
initially_suspended=true;
```

图 10-8 显示了使用 SnowSQL 创建虚拟仓库的输出结果。

![](img/515366_1_En_10_Fig8_HTML.jpg)

图 10-8  
使用 SnowSQL 创建虚拟仓库

在以下位置，我提供了两个 CSV 文件，供本练习使用。请下载这些文件并保存到您的本地机器上。在本例中，我使用了 `C:\temp\` 目录。如果您选择将文件保存在其他位置，只需在下面的代码片段中替换此目录即可。

让我们使用 `PUT` 命令将这两个示例 CSV 文件移动到内部暂存区：

```
put file://c:\temp\orders*.csv @development.public.%cust_orders;
```

如果成功，您应该会看到如图 10-9 所示的响应。

![](img/515366_1_En_10_Fig9_HTML.jpg)

图 10-9  
将文件上传到 Snowflake 上的暂存区

要确认文件确实存在于暂存区中，您可以使用以下命令列出它们：

```
list @development.public.%cust_orders;
```

您应该会看到类似于图 10-10 的输出。

![](img/515366_1_En_10_Fig10_HTML.jpg)

图 10-10  
查看暂存区中的文件

文件暂存完成后，您可以将数据复制到 `cust_orders` 表中。执行此 DML 命令还会自动恢复之前创建的虚拟仓库。

```
copy into cust_orders
from @development.public.%cust_orders
file_format = (type = csv)
on_error = 'skip_file';
```

如果成功，您将看到类似于图 10-11 的输出。

![](img/515366_1_En_10_Fig11_HTML.jpg)

图 10-11  
将文件从暂存区复制到表中

现在数据已在 Snowflake 中，您可以开始对其运行查询。

```
select * from cust_orders where first_name = 'Ron';
```

您还可以通过执行标准 SQL 将数据插入到表中。

```
insert into cust_orders values
(999,'Clementine','Adamou','cadamou@development.com','10510 Sachs Road','Klenak') ,
(9999,'Marlowe','De Anesy','madamouc@development.co.uk','36768 Northfield Plaza','Fangshan');
```

图 10-12 显示了来自该查询的输出。

![](img/515366_1_En_10_Fig12_HTML.jpg)

图 10-12  
使用 SnowSQL 向表中插入数据

最后，在完成这个简短示例后，请删除这些对象。

```
drop database if exists development;
```

出于安全原因，最好不要不必要地让终端连接保持打开状态。当您准备好关闭 SnowSQL 连接时，只需输入

```
!exit
```

本节为您概述了如何下载、安装、配置和使用 SnowSQL 加载数据，以及如何在 Snowflake 上执行 SQL 命令。请注意，通过 SnowSQL 加载数据可以规避通过 Web UI 尝试执行此操作时的许多限制。

## 数据工程

### Java 用户自定义函数

在撰写本书时，Java 用户自定义函数（UDF）已被引入，并且目前仍是一项预览功能。因此，我在此仅进行高层次的介绍，以便您了解其潜力以及它们在整体解决方案中可能扮演的角色。

Java UDF 会调用一个 `.jar` 文件，该文件在 Java 虚拟机（JVM）上运行。此 JVM 直接运行于 Snowflake 的引擎之上，允许您扩展其开箱即用的能力。例如，假设您有一个机器学习（ML）模型，并希望将其应用于 Snowflake 中的数据。

您可以将一个 `.jar` 文件部署到 Snowflake 的暂存区，然后在 Snowflake 内创建一个指向该 `.jar` 文件并指定要调用函数的 Java UDF。现在，您就可以利用 Snowflake 的规模和查询处理引擎，通过调用您的 Java 函数来使用 Snowflake 的资源！

这使您可以做一些事情，比如使用您的 ML 模型来增强数据。例如，当来自 Snowpipe 的电子邮件或聊天机器人数据近乎实时地到达您的平台时，您可以在数据管道中应用情感分析，作为您 ML 模型的一部分。

另一个用例允许您通过结合 Java 和 Snowpark（我将在下一节介绍 Snowpark）来扫描数据库中列内的高度敏感数据或个人身份信息（PII）。

当然，将您的 Java 函数带入并在 Snowflake 中执行会消耗更多计算资源，而这正是 Snowflake 希望您做的，但它确实省去了您将数据在不同系统之间来回移动的麻烦。在这里，您的数据保存在一个地方，而您将逻辑带到数据所在处，因此效率非常高，并极大地缩短了上市时间。

此外，将您的 Java 逻辑包装在 UDF 函数中，为 SQL 用户提供了一层抽象。这意味着您的 SQL 用户无需了解 Java；他们只需使用 ANSI SQL 来查询该函数。这使您可以跨多个团队分离开发活动，消除瓶颈，并更有效地在组织内部署技能熟练的资源。



### Snowpark

`Snowpark` 运行在 `Snowflake` 之上，使得在平台内操作变得更加简便。`Snowpark` 是一个库，它提供了用于在管道中查询和处理数据的 API。这使得你可以用自己偏好的方式编写代码，并在 `Snowflake` 内部处理数据，而无需将数据迁移到运行应用程序代码的其他系统。

尽管在撰写本文时仍处于预览模式，但随着 `Snowflake` 不断拓展其产品生态系统的边界，`Snowpark` 的引入创造了巨大的潜力。`Snowflake` 非常热衷于强调它不仅仅是*一个*数据仓库这一事实，而这一特性在很大程度上佐证了其意图。

`Snowpark` API 允许你针对 API 编写 SQL 语句。在 `Snowflake` 中对数据执行的操作旨在减少数据移动，从而降低整个过程的延迟。你还可以在 `Snowpark` 中使用 Java 或 Scala 编写代码，因为它会自动将这些代码转换为原生 SQL，如图 10-13 所示。

![](img/515366_1_En_10_Fig13_HTML.jpg)

图 10-13

`Snowpark` 将逻辑“下推”到 `Snowflake`，同时将其转换为原生 SQL

设置和配置 `Snowpark` 并非本书的主要焦点和范围，但如果你想查找有关如何为 `Snowpark` 设置环境的最新信息，请访问此处：[`https://docs.snowflake.com/en/developer-guide/snowpark/setup.html`](https://docs.snowflake.com/en/developer-guide/snowpark/setup.html)。

#### 数据帧

在 `Snowpark` 中处理数据的基础是 `DataFrame`。如果你有 Python、R 或 Spark 背景，那么这个概念对你来说并不陌生。

如果这还是个新概念，那么你可以将 `DataFrame` 视为一个数据库表（由行和列组成）的内存表示。由于它存在于内存中，因此可以跨越底层基础设施，从而利用高度可扩展的并行计算操作。

尽管你在代码中预先创建了 `DataFrame`，但你会将执行推迟到需要数据的时候。`DataFrame` 代码会被转换为 SQL 并“下推”到 `Snowflake` 平台上执行。

你可以通过指定 `Snowflake` 中的视图、表、SQL 命令或流，使用 `Snowflake` 中已有的数据来创建 `DataFrame`。或者，你也可以指定一个位于阶段中的文件或一个值序列。

然后，你可以筛选数据集、选择特定列，或者将多个 `DataFrame` 相互连接。

### 结合 Snowpark 和 UDF

`Snowpark` API 允许你基于用 Scala 编写的 lambda 或标量函数创建 UDF 函数。这允许你调用 UDF 来处理 `DataFrame` 中的数据。

图 10-14 展示了一个实际运行的示例。在这里，你有一个 Java 函数，它可以检查你环境中的数据，以识别那些包含疑似 PII 数据的列。

![](img/515366_1_En_10_Fig14_HTML.png)

图 10-14

`Snowpark` 与 UDF 协同工作

让我们分解这些步骤来理解这里发生的事情：

1.  当你在 `Snowpark` 中创建 UDF 时，它会在客户端创建一个 `.jar` 文件，并将该函数上传到 `Snowflake` 内的一个内部阶段。

2.  在创建 UDF 的过程中，`Snowflake` 中会创建一个指向该 `.jar` 文件的临时函数。

3.  当你创建 `DataFrame` 时，一个 DAG 会在后台构建。

4.  当你执行 `DataFrame` 时，它会获取 DAG 的内存表示，并生成用于在服务器上执行的 SQL。

5.  这使得该函数及其相关的业务逻辑能够在数据所在的服务器上执行。

## 连接器

在本节中，我将介绍 `Snowflake` 当前支持的两个最流行的连接器：Python 和 Kafka。

### 用于 Python 的 Snowflake 连接器

用于 Python 的 `Snowflake` 连接器可以像你下载 `SnowSQL` 一样，从 `Snowflake` UI 中下载。它提供了一个接口，允许用 Python 构建的应用程序在 `Snowflake` 上执行大多数操作。Python 连接器的安装说明可在此处找到：

[`https://docs.snowflake.com/en/user-guide/python-connector-install.html`](https://docs.snowflake.com/en/user-guide/python-connector-install.html)

使用 Python 加载数据：

```
# 上传数据
con.cursor().execute("PUT file:///tmp/data/file* @%testtable")
con.cursor().execute("COPY INTO testtable")
```

外部位置：

```
# 复制数据
con.cursor().execute("""
COPY INTO testtable FROM s3:///data/
STORAGE_INTEGRATION = myint
FILE_FORMAT=(field_delimiter=',')
""".format(
aws_access_key_id=AWS_ACCESS_KEY_ID,
aws_secret_access_key=AWS_SECRET_ACCESS_KEY))
```

### 查询数据

游标对象用于获取结果中的值。该连接器还负责将 `Snowflake` 数据类型映射到 Python 数据类型。

同步查询使用 `execute()` 方法。

```
conn = snowflake.connector.connect( ... )
cur = conn.cursor()
cur.execute('select * from products')
```

#### 异步和同步查询

你可以选择提交异步查询或同步查询。

*   **异步**：在查询完成之前就将控制权返回给调用应用程序。

*   **同步**：等待查询完成，然后将控制权返回给调用应用程序。

你可以提交一个异步查询，并使用轮询来确定查询何时完成。查询完成后，你可以获取结果。

利用此功能，你可以并行提交多个查询，而无需等待每个查询完成。你还可以在同一会话中混合运行同步和异步查询。

最后，你可以从一个连接提交异步查询，并从另一个不同的连接检查结果。例如，用户可以从你的应用程序启动一个长时间运行的查询，退出该应用程序，然后在稍后时间重启该应用程序来检查结果。

#### 查询 ID

每个由 `Snowflake` 执行的查询都有一个查询 ID 作为标识。当你使用用于 Python 的 `Snowflake` 连接器执行查询时，可以通过 `Cursor` 对象中的 `sfqid` 属性来获取查询 ID：

```
# 检索 Snowflake 查询 ID
cur = con.cursor()
cur.execute("SELECT * FROM testtable")
print(cur.sfqid)
```

以编程方式检查查询的状态（例如，判断异步查询是否已完成）。

### 用于 Kafka 的 Snowflake 连接器

Apache Kafka 是一个开源项目，它使用发布-订阅 (Pub/Sub) 模型来读取队列中的消息以及向队列写入消息。这种模型通常用于帮助前端应用程序进行扩展。可以接收事件消息，如果这些消息不需要近实时处理，则可以将它们放入队列中，供后续的下游处理。

消息可以被卸载到由发布者处理的队列中。订阅者可以稍后出现，收集并处理这些消息。这种方法基于*主题*的概念。发布者将消息发布到一个主题，而订阅者则订阅一个主题。主题包含一系列消息，并被分割成多个分区，以帮助实现可扩展性。

`Snowflake` 与 `Confluent` 合作开发了用于 Kafka 的 `Snowflake` 连接器。这旨在克服围绕配置 Kafka 集群以将 JSON 或 Avro 事件传送到你的数据平台时遇到的许多问题。

Kafka Connect 集群与 Kafka 集群的不同之处在于，Connect 集群可以按需进行横向扩展，而标准集群则不能。用于 `Snowflake` 的 Kafka 连接器使用 Connect 集群。



### 解决方案架构示例

使用 Snowpipe 时，你需要先将数据暂存到 Snowflake 的暂存区中，而使用 Kafka 则无需遵循同样的方法。我曾参与过同时部署了 Kafka 和 Snowflake 的解决方案。该架构（图 10-15）通过利用无服务器架构，能够处理批处理和近实时事件。它还汇总了我们在本书中讨论的大量概念。

![](img/515366_1_En_10_Fig15_HTML.png)

**图 10-15** 面向批处理和近实时事件流数据的基于事件的无服务器架构

以下是处理图 10-3 中数据所涉及的步骤：

1.  Kafka 的 Snowflake 连接器用于订阅一个主题，并在近实时状态下收集消息，然后将它们推送到 Snowflake 中的一个内部暂存表。

2.  文件在夜间以批处理方式到达，并被推送到数据湖存储区域（AWS S3）。请注意，这些文件会被推送到一个 AWS SQS 队列中，该队列在图上该层级未显示。

3.  当文件从数据湖放入 SQS 队列后，Snowpipe 的 `auto_ingest` 参数被设置为 `TRUE`。这使得当文件准备好被处理时，能够从 SQS 队列触发 Snowpipe。

4.  Snowpipe 将数据加载到暂存区。

5.  你针对暂存表配置了一个流，用于检测变更。

6.  该流与一个任务协同工作。该任务在调用存储过程将变更合并到目标表之前，会检查是否有任何可供处理的变更。

在后台，Snowflake 会为 Kafka 主题中的每个分区创建一个 Snowpipe，然后执行一个复制命令，将数据直接加载到目标表的一个变量列中。

Kafka 连接器的一个巧妙特性是，它能够根据主题名称，自动为每个分区创建一个内部暂存区、管道、模式和表。

### 小结

在本章中，你学习了如何以编程方式与 Snowflake 交互，以及使用 SnowSQL 对你的数据执行 SQL 命令是多么简单。

接着，你探索了数据工程领域中相对较新且快速发展的技术，包括 Java UDF 和 Snowpark。这些组件非常强大，我个人认为这仅仅是个开始。展望该领域的未来路线图，随着 Snowflake 致力于在竞争激烈的市场中脱颖而出，这无疑将是一段充满创新与趣味性的旅程。

你探索了两种最流行的连接器：Python 和 Kafka。你看到了如何使用 Python 命令与 Snowflake 上的数据进行交互，这为数据科学家提供了自助服务的机会，而无需深入了解驱动其查询的 Snowflake 平台的复杂性。

Kafka 的 Snowflake 连接器消除了配置和管理自有 Kafka 集群的诸多痛点。该连接器经过精心设计，提供了与平台的无缝集成。你了解了它的定义、工作原理，以及如何将 Kafka 和 Snowpipe 作为整体解决方案架构的一部分来使用。



