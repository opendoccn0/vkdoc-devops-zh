# 8. 数据管道

我们进入 Snowflake 的大部分数据通过两种途径之一：通过 S3 加载的平面文件提交，或直接使用 ELT/ETL 工具落地数据。本章不具体讨论 ELT/ETL 工具，但会在相关之处指出入口点，而是专注于 Snowflake 组件及其交互。

你应该从之前的章节熟悉了数据历史化和缓慢变化维度（SCD）概念。我在此处复用了相同的模式，但也认识到并非每个数据源都需要 SCD2。然而，出于历史报告的目的，最常见的是希望按时间进行报告，并能够为我们持有数据的任何时间点准确地重新生成报告。

我们再次指出如何处理数据更正（仅在源系统，不在我们的存储库中），以保持我们系统的完整性，并防止数据在两个不同的系统中被更改。

请确保你使用企业关键版为 AWS 创建了账户。此处的示例依赖于企业关键版的功能。否则，请通过选择[`https://signup.snowflake.com`](https://signup.snowflake.com)上的企业关键版选项，使用不同的电子邮件地址重新注册。

概念性的端到端数据流如图 8-1 所示。你已在之前的章节中看到过其中的大部分组件，但它们现在被整合到一个简单的视图中，并将在本章中进一步丰富。

![Figure 8-1](img/521073_1_En_8_Fig1_HTML.png)

图 8-1 – 概念性数据流

我在示意图中引用了多个模式，以强化为安全和最佳实践而隔离数据的信息。然而，每章都有页数预算。本章最初提议为 20 页。我现在超出了很多，因此我使用 `SYSADMIN` 角色开发了所有内容（不推荐这样做），并将其留给你来隔离到适当的角色中。我相信你会原谅我。

## 什么是数据管道？

数据可以来源于各种工具，并通过数据流、低量但高频率的微批处理，或高量但频率较低的数据转储来交付。数据持续到达，数量不断增加，速度越来越快，来源也越来越多样化。我们的客户越来越期望获得最新数据，因为数据新鲜度至关重要，并且是决策的基础。我们还看到，为了进行趋势分析，人们更希望长期保存历史数据。传统的批处理正被持续数据源所取代。事务边界变成了自动摄取，服务器无关的计算模型消除了性能瓶颈。

我们使用术语*数据管道*来描述一系列相关的操作和动作，将数据从一个或多个源通过一系列转换过程移动到目标位置进行存储和后续消费。也请参考[`https://en.wikipedia.org/wiki/Pipeline_(computing)`](https://en.wikipedia.org/wiki/Pipeline_%2528computing%2529)上的定义。

在大型组织中，我们通常会将数据放在 AWS 账户的 S3 存储桶中，然后使用第 7 章演示的外部阶段功能将其摄取到 Snowflake。采用外部阶段方法可以强制执行其他方式无法实现的安全选项。另一个选项是使用命名阶段，但要注意任何上传文件的连接都必须直接进入 Snowflake，这是使用外部阶段时我们不会面临的挑战，这使得命名阶段成为一个远不那么有吸引力的选项。我们也不希望将数据落地到表阶段，当然更不希望落地到用户阶段。我们希望为运营支持团队减轻一些工作负担。因此，我们的方法主要侧重于外部阶段。

我们执行了命令来创建和合并数据，以便通过离散的步骤加载和卸载文件。在现实场景中，我们不会坐在 Snowflake 控制台前手动处理数据。相反，我们会部署组件来自动加载和转换数据，直至发布，以供消费。脱离手动处理，图 8-2 展示了数据管道选项，并介绍了实时数据流和批处理文件的新概念。

![Figure 8-2](img/521073_1_En_8_Fig2_HTML.png)

图 8-2 – 数据管道选项

## 批量文件

基于固定时间表，批量文件通常由事务性源系统在每日结束时生成。事务性系统在全天可能对数据执行多次操作。单次输出的文件很少能捕获全天执行的所有独立操作，而是呈现提取时点的最新数据状态。换句话说，摄入 Snowflake 的批量文件通常代表单个日终截断数据，也可能代表一天内的若干次增量截断数据。

为 Snowflake 提供数据的源系统通常受技术和设计两方面的制约，因此难以轻易进行更改以促进数据交换。理想情况下，数据应以实时或尽可能接近实时的形式交付。接下来，我们来探讨一些工具。

## 实时流

Apache Kafka 是一个开源分布式事件流平台，被数千家公司用于构建高性能数据管道、流分析、数据集成以及关键业务应用。更多信息请访问 [`kafka.apache.org`](https://kafka.apache.org)。

Snowflake Kafka 连接器可以从一个或多个 Apache Kafka 主题读取数据，并将数据加载到 Snowflake 表中。更多信息请访问 [`docs.snowflake.com/en/user-guide/kafka-connector.xhtml`](https://docs.snowflake.com/en/user-guide/kafka-connector.xhtml)。

从您的 AWS 账户中搜索 MSK – Amazon Managed Streaming for Apache Kafka。这是一个完全托管、高可用且安全的 Apache Kafka 服务。Amazon MSK 可让您轻松地在 Apache Kafka 上迁移、构建和运行实时流式应用程序。

ELT/ETL 工具也可用于在 Snowflake 中实现实时流和批量文件。如图 8-3 所示，您可以通过用户界面试用产品，在右上角点击“Partner Connect”，即可看到多个 Snowflake 合作伙伴。

![](img/521073_1_En_8_Fig3_HTML.jpg)

图 8-3

Partner Connect

限于篇幅，我们无法逐一介绍每种数据管道选项，下面将重点转回批量文件。在开始使用 Snowpipe 开发第一个数据管道之前，我必须先介绍一些新概念。

## Snowpipe

Snowpipe 利用 AWS 账户组件和 Snowflake 内置功能实现事件触发的数据摄入。关于 AWS 的完整操作指南，请访问 [`docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml`](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml)。

本节内容依赖于第 7 章中构建的外部暂存区。尽管 Snowpipe 可以配置为使用内部（命名、表和用户）暂存区，但接下来要介绍的自动摄入功能仅适用于外部暂存区。因此，我们专注于 Snowpipe 的外部暂存区，而将内部暂存区留待您自行研究。

> **注意：** 请检查使用 Snowpipe 的成本影响，因为其无服务器计算费用会随着大量小文件而迅速累积。

图 8-4 提供了 Snowpipe 的概览，展示了内部和外部暂存区。我们使用 SnowSQL 的 `PUT` 命令或用户界面将文件上传到内部暂存区，但未指定数据是如何落入 S3 存储桶以供后续通过外部暂存区处理的。

![](img/521073_1_En_8_Fig4_HTML.png)

图 8-4

Snowpipe 概览

Snowflake 的 Pipe 对象针对单个目标表，并可选择性地定义文件格式。Pipe 使用无服务器计算资源执行，这是 Snowflake 预置的资源。更多信息请访问 [`docs.snowflake.com/en/user-guide/admin-serverless-billing.xhtml`](https://docs.snowflake.com/en/user-guide/admin-serverless-billing.xhtml)。

沿用第 7 章的代码，假设已建立 IAM 角色/配置文件、存储集成和信任关系。我们首先重新创建外部暂存区。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
CREATE OR REPLACE STAGE TEST.public.test_stage
STORAGE_INTEGRATION = test_integration
DIRECTORY           = ( ENABLE = TRUE AUTO_REFRESH = TRUE )
ENCRYPTION          = ( TYPE = 'SNOWFLAKE_SSE' )
URL                 = 's3://btsdc-test-bucket/'
FILE_FORMAT         = TEST.public.test_pipe_format;
```

接下来，创建一个测试临时表。

```sql
CREATE OR REPLACE TABLE pipe_load COPY GRANTS
(
id       NUMBER,
content  VARCHAR(255)
);
```

## REST API

临时表已创建，测试文件也已上传到 S3，现在让我们使用 REST API 创建一个 pipe。我们必须手动刷新 pipe 来加载数据。在此示例中，我们引用了外部暂存区，但代码很容易修改以从内部暂存区加载。请参阅第 7 章了解配置和数据加载的详细信息。

```sql
CREATE OR REPLACE PIPE test_pipe AS
COPY INTO pipe_load FROM @TEST.public.test_stage
FILE_FORMAT = (TYPE = CSV);
```

确认 pipe 已创建。

```sql
SHOW PIPES;
```

您应该会看到类似于图 8-5 的结果。

![](img/521073_1_En_8_Fig5_HTML.jpg)

图 8-5

`SHOW PIPES` 输出（部分）

到目前为止，一切顺利。您已经学会了如何创建 `PIPE` 对象，但我们的测试文件尚未加载。例如，您可以尝试查询数据。

```sql
SELECT * FROM pipe_load;
```

我们应该看不到任何返回的行。我们可以使用以下命令检查 pipe 是否正在运行。

```sql
SELECT system$pipe_status('TEST.public.test_pipe');
```

输出应如图 8-6 所示。

![](img/521073_1_En_8_Fig6_HTML.jpg)

图 8-6

检查 Pipe 状态

pipe 正在运行，现在创建一个包含以下内容的 `pipe_test.txt` 测试文件。

```csv
id,content
1000,ABC
1001,DEF
```

使用 AWS 管理控制台，将 `pipe_test.txt` 测试文件上传到我们的 `btsdc-test-bucket` S3 存储桶。请注意，您的存储桶名称会有所不同。不要忘记删除所有其他文件，然后确认文件已上传。

```sql
LIST @TEST.public.test_stage;
```

要调用 pipe，我们必须进行刷新。注意图 8-7 中的响应。

![](img/521073_1_En_8_Fig7_HTML.jpg)

图 8-7

`ALTER PIPE` 响应

```sql
ALTER PIPE test_pipe REFRESH;
```

刷新后，我们的 pipe 可能需要几秒钟来处理测试文件。如果创建的测试文件很大，则可能需要更长时间。以下命令用于检查进度。

```sql
SELECT *
FROM TABLE(validate_pipe_load(PIPE_NAME=>'TEST.public.test_pipe', START_TIME=> DATEADD(hours, -1, CURRENT_TIMESTAMP())));
```

此时，我们可能会看到运行出错的提示。没有数据表示一切正常，但要按最近优先的顺序检查所有加载情况，请使用此查询。

```sql
SELECT *
FROM TABLE(information_schema.copy_history(TABLE_NAME=>'PIPE_LOAD', START_TIME=> DATEADD(hours, -1, CURRENT_TIMESTAMP())))
ORDER BY last_load_time DESC;
```

图 8-8 中的结果集显示了故意引发的错误，以说明可能看到的情况。请注意，结果集仅显示部分内容；更多信息可在用户界面中找到。

![](img/521073_1_En_8_Fig8_HTML.png)

图 8-8

Snowpipe 复制历史

最后，执行以下命令进行清理。

```sql
REMOVE @TEST.public.test_stage;
```

#### AUTO_INGEST

在验证了通过手动调用可正常工作后，我们将注意力转向通过设置 `AUTO_INGEST` 选项来自动化 Snowpipe。图 8-9 引入了一个新的 AWS 组件 SQS，它能在 S3 存储桶中有新文件可供加载时启用事件通知。Snowflake 文档位于 [`docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml#option-1-creating-a-new-s3-event-notification-to-automate-snowpipe`](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml%2523option-1-creating-a-new-s3-event-notification-to-automate-snowpipe)。

![](img/521073_1_En_8_Fig9_HTML.png)

图 8-9 SQS 集成

##### 设置 Snowflake 对象

为 `AUTO_INGEST` 创建一个测试暂存表。

```sql
CREATE OR REPLACE TABLE pipe_load_sqs COPY GRANTS
(
id       NUMBER,
content  VARCHAR(255)
);
```

创建一个新管道 `test_pipe_sqs`，并设置 `AUTO_INGEST = TRUE`。

```sql
CREATE OR REPLACE PIPE test_pipe_sqs
AUTO_INGEST = TRUE
AS
COPY INTO pipe_load_sqs FROM @TEST.public.test_stage
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1);
```

例如，重新定义现有管道以更改文件格式会保留 ARN；因此，SQS 配置无需修改。

检查管道是否存在，并记下通知通道，以便后续配置 AWS SQS。

```sql
SHOW PIPES;
SHOW PIPES LIKE 'test_pipe_sqs';
```

执行结果应如图 8-10 所示。

![](img/521073_1_En_8_Fig10_HTML.png)

图 8-10 Snowpipe 通知通道

验证管道正在运行。注意扩展的结果集，其中包含通知通道。

```sql
SELECT system$pipe_status('TEST.public.test_pipe_sqs');
```

##### 配置 AWS SQS

在开始本节工作之前，请先阅读 Snowflake 关于配置事件通知的文档。存在一些限制，特别是整个 S3 存储桶只能有一个事件通知。文档位于 [`docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml#step-4-configure-event-notifications`](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml%2523step-4-configure-event-notifications)。

每个 Snowpipe 都需要配置 SQS。以下信息已进行了抽象处理。在编写本书时，Snowflake 文档与列出的 AWS 字段并不完全匹配。

在以下操作指南中，请将 `btsdc-test-bucket` 替换为您的存储桶名称，请记住 S3 存储桶名称是全局唯一的。

登录 AWS 管理控制台。

1. 选择 S3 ➤ `btsdc-test-bucket` ➤ 属性

2. 向下滚动到事件通知 ➤ 创建事件通知

3. 常规配置 ➤ 事件名称 ➤ `Snowpipe SQS`

4. 确保已勾选以下选项。

    1. 常规配置 ➤ 事件类型 ➤ 所有对象创建事件

    2. 常规配置 ➤ 目标 ➤ SQS 队列

    3. 常规配置 ➤ 目标 ➤ 输入 SQS 队列 ARN

5. 用您的管道通知通道填充 SQS 队列，内容应类似如下：`"arn:aws:sqs:eu-west-2:291942177718:sf-snowpipe-AIDAUH6I4DO3MBH6RKJF6-pZC_wzWEcC6ATt5tvZpjyg"`。

6. 保存更改。

AWS 文档位于 [`docs.aws.amazon.com/AmazonS3/latest/userguide/enable-event-notifications.xhtml`](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-event-notifications.xhtml)。

##### 测试 AUTO_INGEST

我们的新管道 `test_pipe_sqs` 应该正在运行。

```sql
SELECT system$pipe_status('TEST.public.test_pipe_sqs');
```

在管道运行状态下，创建一个包含以下内容的 `pipe_test_sqs.txt` 测试文件。

```csv
id,content
1000,ABC
1001,DEF
```

使用 AWS 管理控制台，将`pipe_test_sqs.txt`测试文件上传到我们的`btsdc-test-bucket` S3 存储桶中（请注意您的存储桶名称会不同），并记得删除所有其他文件，以验证该文件可以通过外部阶段查看。

```
LIST @TEST.public.test_stage;
```

**注意**

Snowpipe 通常在文件接收至 S3 后的一分钟内运行。

与我们在 REST API Snowpipe 操作指南中执行的步骤相同，我们可以重用相同的 SQL 语句来检查进度和历史活动，并确保我们的测试文件已加载到目标表中。

```
SELECT *
FROM TABLE(validate_pipe_load(PIPE_NAME=>'TEST.public.test_pipe_sqs', START_TIME=> DATEADD(hours, -1, CURRENT_TIMESTAMP())));
SELECT *
FROM TABLE(information_schema.copy_history(TABLE_NAME=>'PIPE_LOAD_SQS', START_TIME=> DATEADD(hours, -1, CURRENT_TIMESTAMP())))
ORDER BY last_load_time DESC;
SELECT * FROM pipe_load_sqs;
```

#### 清理

除了清理脚本来移除我们的测试代码外，我们还应该注意定期删除上传到外部阶段的冗余文件。请记住，每个文件都会增加 AWS 账户的存储成本。

```
DROP PIPE test_pipe;
DROP PIPE test_pipe_sqs;
REMOVE @TEST.public.test_stage;
```

#### 其他注意事项

- Snowpipe 不强制按文件接收顺序加载。如果您的需求是保留时间完整性的历史数据，那么 Snowpipe 并不适用。Snowpipe 不考虑文件上传至 S3 的时间戳，而是从可用文件中随机顺序处理。

- Snowpipe 是一个管道对应一个目标表。单个管道无法将数据加载到多个目标表中。由于管道与表以及 SQS 配置是 1:1 的关联关系，为大量表进行预配置可能会产生显著的开销。

- 上传具有相同名称和内容的相同文件不会导致文件被摄取。Snowpipe 会维护用于文件跟踪的内部元数据，并且文件不会从阶段中移除。

- 并非所有 CSP 和存储组合都受支持。请访问 [`docs.snowflake.com/en/user-guide/data-load-snowpipe-intro.xhtml#supported-cloud-storage-services`](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro.xhtml%2523supported-cloud-storage-services) 检查有效的组合。

- Snowpipe 服务使用无服务器计算来预配置；因此计费模型有所不同。更多信息请访问 [`docs.snowflake.com/en/user-guide/data-load-snowpipe.xhtml#loading-continuously-using-snowpipe`](https://docs.snowflake.com/en/user-guide/data-load-snowpipe.xhtml%2523loading-continuously-using-snowpipe)。

- 也可以使用 AWS SNS 来发布事件通知。更多信息请访问 [`docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml#option-2-configuring-amazon-sns-to-automate-snowpipe-using-sqs-notifications`](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3.xhtml#option-2-configuring-amazon-sns-to-automate-snowpipe-using-sqs-notifications)。SNS 与 SQS 关系的解释请访问 [`aws.amazon.com/blogs/aws/queues-and-notifications-now-best-friends/`](https://aws.amazon.com/blogs/aws/queues-and-notifications-now-best-friends/)。

- Snowpipe 故障排除指南位于 [`docs.snowflake.com/en/user-guide/data-load-snowpipe-ts.xhtml#troubleshooting-snowpipe`](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-ts.xhtml%2523troubleshooting-snowpipe)。

### 时序数据加载

Snowpipe 提供了一种简单、快速且便捷的方式将文件快速加载到 Snowflake 中，非常适合许多不需要时序数据管理/SCD 2（渐变维度 2 型）的微批处理和连续数据摄取场景，但需要注意 Snowpipe 不会移除已处理过的文件。

本部分并非规定性内容，而是提供一种将数据加载到 Snowflake 的替代方案，该方案基于之前创建的外部阶段（External Stage）构建。还有其他数据加载方式，您的使用场景可能与此大相径庭。希望您能找到足够有价值的信息，并将其适配到自己的场景中。

最近对阶段语法（仅限外部阶段）的更改，可以选择性地为阶段添加一个目录表。我们之前在外部阶段定义中加入了这一行，并使用了`AUTO_REFRESH`选项，该选项用于管理目录表的内容。请注意，目录内容的更新并非实时，文件上传到 S3 后可能需要一段时间才能刷新。

```
DIRECTORY           = ( ENABLE = TRUE AUTO_REFRESH = TRUE )
```

我们在第 9 章中广泛使用了目录表的功能。但现在，我们有限地使用这一新功能，来解释一种时序数据加载模式，在该模式中，文件接收顺序决定了数据摄取顺序。

图 8-11 描述了如何配置 Snowflake 组件来摄取数据，请注意其中的串行方法，该方法对于某些使用场景可能是足够的，此处展示是为了说明“实现的可能性”。

![](img/521073_1_En_8_Fig11_HTML.png)

*图 8-11：时序数据加载示意图*

### 流（Streams）

流只能创建在表、外部表和阶段目录表上。流执行变更数据捕获（CDC）功能，非常有用。

但有一个非常微妙的问题。

假设在临时表上声明了一个流，而我们清除了该表中的内容以便为下一次数据加载做准备。在这种情况下，流会将清除事件捕获为`DELETE`操作，因此下一次运行时除了处理新加载的数据外，还会处理已删除的记录，从而导致结果不正确。因此，在将数据从临时表（`stg_content_test`）提升到应用表（`scd1_content_test`）时，我们不能使用流。相反，我们必须使用存储过程。如果对设计稍加思考，我们可以创建一个可由多个数据源复用的通用存储过程，即一段代码即可满足多种数据摄取需求，如下所示。

流也可以生成事件，因为后面的片段会用这个流来触发任务。我们利用这个特性来检测文件是否已加载到 S3。

```
WHEN system$stream_has_data ( '' )
```

根据 Snowflake 文档，目录表仅针对新文件或更新过的文件进行更新，而非已删除的文件；请参见 [`docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml#directory-table-parameters-directorytableparams`](https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml%2523directory-table-parameters-directorytableparams)。

在准备本章节期间，观察到将文件加载到 S3 与目录自动刷新之间存在时间延迟，但`LIST`命令会立即返回正确结果。与 Snowpipe 类似，可以配置 SQS 来自动刷新 S3 存储桶。在撰写本文时，这是一个公开预览功能。说明文档位于 [`docs.snowflake.com/en/user-guide/data-load-dirtables-auto-s3.xhtml`](https://docs.snowflake.com/en/user-guide/data-load-dirtables-auto-s3.xhtml)。

为了确保 S3 内容与目录表保持同步（或者对于没有耐心的用户），可能需要强制刷新。

```
ALTER STAGE TEST.public.test_stage REFRESH;
```

图 8-12 显示了已删除文件从目录表中移除时的响应。

![](img/521073_1_En_8_Fig12_HTML.jpg)

*图 8-12：目录刷新*

**注意：** 当流的偏移量超出其源表的数据保留期限时，流会变得陈旧；请参见 [`docs.snowflake.com/en/user-guide/streams.xhtml`](https://docs.snowflake.com/en/user-guide/streams.xhtml)。

但我们有点超前了，必须专注于设置核心结构和测试用例，避免混淆问题，因此在下一部分请暂时忽略流。我们稍后会回到流的话题。

### 构建核心对象

首先，使用以下数据创建 `content_test_20220115_130442.txt` 测试文件。`date_timestamp` 文件后缀的含义将在后面解释。

```
id,content,last_updated
1000,ABC,2022-01-15 13:04:42
1001,DEF,2022-01-15 13:04:42
1002,GHI,2022-01-15 13:04:42
```

接下来，创建第二个测试文件，命名为 `content_test_20220115_133505.txt`。用以下数据填充该文件。

```
id,content,last_updated
1000,ABX,2022-01-15 13:35:05
1001,DEF,2022-01-15 13:04:42
1003,JKL,2022-01-15 13:35:05
```

现在，第一个文件和第二个文件之间存在以下差异。

```
1000 ABC -> ABX 因此 last_updated 相比原始记录发生了变化
1001 无变化
1002 缺失
1003 是一条新记录
```

将两个文件上传到 S3 存储桶，然后检查我们的外部阶段的内容，应该能看到这两个文件。

```
LIST @TEST.public.test_stage;
```

创建用于暂存文件的表，以及用于应用程序的表。

```
CREATE OR REPLACE TABLE stg_content_test
(
id            NUMBER,
content       VARCHAR(30),
last_updated  TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
CREATE OR REPLACE TABLE scd1_content_test
(
id            NUMBER,
content       VARCHAR(30),
last_updated  TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
```

并在 `scd1_content_test` 上创建一个流。

```
CREATE OR REPLACE STREAM strm_scd1_content_test ON TABLE scd1_content_test;
```

#### 设置测试用例

在继续之前，我们必须说明一些前提假设。在摄入时序数据时，提交的文件通常都带有`date_timestamp`后缀。`date_timestamp`的常规格式为`YYYYMMDD_HH24MISS`，这样排序起来非常方便，原因显而易见。我们通常可以预期，这些文件要么包含来自源系统的每一条记录（全量文件提交），要么只包含自上次文件提交以来的变更记录（增量文件提交）。

我们的数据管道必须根据预期的模式进行配置。这里，我们将演示全量文件提交模式。在此示例中，我们预期每个文件中的`id`属性都是唯一的，并且不会被重复使用。

除了最终状态，我们还有很多工作要做。我们还添加了另外三个属性：`valid_from`是记录被系统接收时的`date_timestamp`；`valid_to`是记录详情发生变更时的`date_timestamp`，或者是一个被默认设置为`99991231_235959`的非常遥远的未来`date_timestamp`；`current_flag`是一个`是`/`否`标志，用于快速查找当前记录。

图 8-13 展示了我们并排创建的测试文件，以及第一次运行时的预期输出结果，在该次运行中，我们处理了第一个文件`content_test_20220115_130442.txt`。接着，一个`操作`列描述了第二次运行时的预期输出结果，在该次运行中，我们处理了第二个文件`content_test_20220115_133505.txt`。

![](img/521073_1_En_8_Fig13_HTML.png)

**图 8-13** 测试文件加载、操作与结果

你可能想知道，这是一个测试驱动开发的示例——在开始编写代码之前，我们首先设定好测试条件、操作和预期结果。我强烈推荐在软件开发中采用这种方法。第 13 章将解释测试用例如何在部署前验证代码变更。

尽管图 8-13 看起来可能有些复杂，但其内容解释了 SCD2 的工作原理。

-   新记录是指那些`id`属性在最近处理的数据集输出中不存在的记录。我们预期会执行`INSERT`操作，其`valid_from`日期设置为数据被接收进入系统时的时间戳，`valid_to`设置为默认值，`current_flag`设置为`Y`。

-   缺失的记录表示逻辑上的`DELETE`操作，其`valid_to`设置为文件被处理时的时间戳，`current_flag`设置为`N`。

-   变更的记录会导致对旧记录执行逻辑`DELETE`，同时对新记录执行`INSERT`。

#### 构建时序数据管道

确定了测试用例后，我们着手编写一个存储过程，利用目前已开发的组件来摄入数据并进行历史化处理，之后还会引入一个任务来实现自动摄入流程。

任务是 Snowflake 内置的调度组件。对任务的全面解释超出了本章的范围。由于需要深入解释组件之间如何交互和依赖，本章的篇幅已经比较紧张，但这对后续理解很有帮助。Snowflake 在其文档[`https://docs.snowflake.com/en/user-guide/tasks-intro.xhtml`](https://docs.snowflake.com/en/user-guide/tasks-intro.xhtml)中提供了对任务更详细的评估。

我们的目标如下。

-   识别外部阶段中的每个文件，这些文件按文件名和`date_timestamp`排序，`date_timestamp`代表文件生成时记录的时间戳。我们不能依赖文件落地到 S3 时的`date_timestamp`，因为这可能导致文件处理顺序错乱。

-   将每个文件的内容复制到对应的临时表中。通常，我们会硬编码目标表并过滤视图，确保源和目标之间的一一对应关系；然而，这样做价值不大。相反，我们应用一些逻辑使存储过程更具通用性，但代价是引入了一个假设：文件名与目标表名是关联的。

-   对于加载到临时表中的每个文件内容，确定临时表内容与应用表中最新数据视图之间的差异，然后合并这些差异。

让我们进一步解析一下最近的这个假设。我们的示例中有两个包含完整数据集但时间不同的文件：`content_test_20220115_130442.txt` 和 `content_test_20220115_133505.txt`。如果我们去掉开头的下划线和`date_timestamp`后缀，剩下的就是`content_test`，稍加想象，这个名称就成了目标表名。

由于我们需要检测临时数据与最新保存数据之间的变更，我们必须引入新的对象来实现自动化。图 8-14 展示了新增的两个存储过程。

![](img/521073_1_En_8_Fig14_HTML.png)

**图 8-14** 应用对象

倒推来看，让我们首先构建通用的存储过程（`sp_stg_to_scd1`），用于将数据从临时表摄入到应用表中。我们需要将该存储过程嵌入到与外部阶段交互的主摄入存储过程中。

```sql
CREATE OR REPLACE PROCEDURE sp_stg_to_scd1( P_SOURCE_DATABASE      STRING,
P_SOURCE_TABLE         STRING,
P_SOURCE_ATTRIBUTE     STRING,
P_TARGET_TABLE         STRING,
P_MATCH_ATTRIBUTE      STRING ) RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt     = "";
var stmt         = "";
var recset       = "";
var result       = "";
var update_cols  = "";
var debug_string = '';
sql_stmt  = "INSERT INTO " + P_TARGET_TABLE + "\n"
sql_stmt += "SELECT *\n";
sql_stmt += "FROM   " + P_SOURCE_TABLE     + "\n";
sql_stmt += "WHERE  " + P_SOURCE_ATTRIBUTE + " IN\n";
sql_stmt += "       (\n";
sql_stmt += "       SELECT " + P_SOURCE_ATTRIBUTE + "\n";
sql_stmt += "       FROM   " + P_SOURCE_TABLE     + "\n";
sql_stmt += "       MINUS\n";
sql_stmt += "       SELECT " + P_SOURCE_ATTRIBUTE + "\n";
sql_stmt += "       FROM   " + P_TARGET_TABLE     + "\n";
sql_stmt += "       );\n\n";
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
debug_string += sql_stmt;
try
{
recset = stmt.execute();
}
catch { result = sql_stmt; }
sql_stmt  = "SELECT column_name\n"
sql_stmt += "FROM   " + P_SOURCE_DATABASE + ".information_schema.columns\n"
sql_stmt += "WHERE  table_name = :1\n"
sql_stmt += "AND    column_name NOT IN ( :2, :3 )\n"
sql_stmt += "ORDER BY ordinal_position ASC;\n\n"
stmt = snowflake.createStatement ({ sqlText:sql_stmt, binds:[ P_TARGET_TABLE, P_SOURCE_ATTRIBUTE, P_MATCH_ATTRIBUTE ] });
sql_stmt      = sql_stmt.replace(":1", "'" + P_TARGET_TABLE     + "'");
sql_stmt      = sql_stmt.replace(":2", "'" + P_SOURCE_ATTRIBUTE + "'");
sql_stmt      = sql_stmt.replace(":3", "'" + P_MATCH_ATTRIBUTE  + "'");
debug_string += sql_stmt;
try
{
recset = stmt.execute();
while(recset.next())
{
update_cols += "tgt." + recset.getColumnValue(1) + " = stg." + recset.getColumnValue(1) + ",\n       "
}
update_cols = update_cols.substring(0, update_cols.length -9)
}
catch { result = sql_stmt; }
sql_stmt  = "UPDATE " + P_TARGET_TABLE + " tgt\n"
sql_stmt += "SET    " + update_cols    + ",\n";
sql_stmt += "       tgt." + P_MATCH_ATTRIBUTE + " = stg." + P_MATCH_ATTRIBUTE +"\n";
sql_stmt += "FROM   " + P_SOURCE_TABLE + " stg\n";
sql_stmt += "WHERE  tgt." + P_SOURCE_ATTRIBUTE + "  = stg." + P_SOURCE_ATTRIBUTE +"\n";
sql_stmt += "AND    tgt." + P_MATCH_ATTRIBUTE  + " != stg." + P_MATCH_ATTRIBUTE +";\n\n";
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
debug_string += sql_stmt;
try
{
recset = stmt.execute();
}
catch { result = sql_stmt; }
sql_stmt  = "DELETE FROM " + P_TARGET_TABLE     + "\n"
sql_stmt += "WHERE  " + P_SOURCE_ATTRIBUTE + " NOT IN\n";
sql_stmt += "       (\n";
sql_stmt += "       SELECT " + P_SOURCE_ATTRIBUTE + "\n";
sql_stmt += "       FROM   " + P_SOURCE_TABLE     + "\n";
sql_stmt += "       );\n\n";
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
debug_string += sql_stmt;
try
{
recset = stmt.execute();
}
catch { result = sql_stmt; }
return debug_string;
//   return result;
$$;
```

请注意，返回值是生成的完整 SQL 语句列表，用于辅助调试。每条 SQL 语句都可以独立调用。

我们的测试代码为本章后续构建下一个存储过程提供了模板，但当前我们必须证明`sp_stg_to_scd1`能按预期工作，下一段代码提供了具体步骤。

将测试文件`content_test_20220115_130442.txt`和`content_test_20220115_133505.txt`加载到 S3，然后使用`COPY`命令和存储过程调用进行加载，并在其间使用`TRUNCATE`清空我们的临时表。

```sql
COPY INTO stg_content_test
FROM @TEST.public.test_stage/content_test_20220115_130442.txt
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)
PURGE       = TRUE;
```

将第一个暂存文件加载到应用表。

```sql
CALL sp_stg_to_scd1('TEST', 'STG_CONTENT_TEST', 'ID', 'SCD1_CONTENT_TEST', 'LAST_UPDATED');
```

清空临时表，为第二次文件加载做准备。

```sql
TRUNCATE TABLE stg_content_test;
```

将第二个暂存文件移入临时表。

```sql
COPY INTO stg_content_test
FROM @TEST.public.test_stage/content_test_20220115_133505.txt
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)
PURGE       = TRUE;
```

将第二个暂存文件合并到应用表。

```sql
CALL sp_stg_to_scd1('TEST', 'STG_CONTENT_TEST', 'ID', 'SCD1_CONTENT_TEST', 'LAST_UPDATED');
```

清空临时表，为后续文件加载做准备。

```sql
TRUNCATE TABLE stg_content_test;
```

验证表`scd1_content_test`中的数据是否正确，请注意这只是中间步骤。在测试用例展示预期结果之前，还需开发额外的处理流程。

```sql
SELECT * FROM scd1_content_test ORDER BY id ASC;
```

按照说明运行这两个文件后，`scd1_content_test`表将包含当前数据视图，仅保留最新记录。对于好奇的读者，这就是缓慢变化维度类型 1（SCD1）模式：不保留历史，仅提供最新数据视图。值得注意的是，`LAST_UPDATED`属性显示`ID 1001`具有最早的日期。图 8-15 展示了`scd1_content_test`表的输出结果。

![](img/521073_1_En_8_Fig15_HTML.jpg)

**图 8-15** 应用结果：`scd1_content_test`表

既然我们已经有了从临时表到应用表的存储过程，就可以构建与外部阶段对接的主摄取存储过程，然后调用`sp_stg_to_scd1`来提升数据，重新引入能正确捕获增量变化的流，并将数据历史化到 SCD2 模式中。

请记住，我们的测试文件需要上传，因为`COPY`命令设置了`PURGE = TRUE`，这意味着文件在加载到临时表后会从`STAGE`中移除。

下一步是创建`scd2_content_test`表，用于存储历史化数据。请注意，其中的决策属性有助于调试和理解，但对于历史化并非必需。

```sql
CREATE OR REPLACE TABLE scd2_content_test
(
id            NUMBER,
content       VARCHAR(30),
valid_from    TIMESTAMP_NTZ,
valid_to      TIMESTAMP_NTZ,
current_flag  VARCHAR(1),
decision      VARCHAR(100)
);
```

接下来，让我们实现一个视图，将历史化表`scd2_content_test`与流连接起来。

```sql
CREATE OR REPLACE VIEW v_content_test
AS
SELECT decision,
id,
content,
valid_from,
valid_to,
current_flag,
'I' AS dml_type
FROM   (
SELECT 'New Record - Insert or Existing Record - Ignore' AS decision,
id,
content,
last_updated        AS valid_from,
LAG ( last_updated ) OVER ( PARTITION BY id ORDER BY last_updated DESC ) AS valid_to_raw,
CASE
WHEN valid_to_raw IS NULL
THEN '9999-12-31'::TIMESTAMP_NTZ
ELSE valid_to_raw
END AS valid_to,
CASE
WHEN valid_to_raw IS NULL
THEN 'Y'
ELSE 'N'
END AS current_flag,
'I' AS dml_type
FROM   (
SELECT strm.id,
strm.content,
strm.last_updated
FROM   strm_scd1_content_test  strm
WHERE  strm.metadata$action   = 'INSERT'
AND    strm.metadata$isupdate = 'FALSE'
)
)
UNION ALL
SELECT decision,
id,
content,
valid_from,
valid_to,
current_flag,
dml_type
FROM   (
SELECT decision,
id,
content,
valid_from,
LAG ( valid_from ) OVER ( PARTITION BY id ORDER BY valid_from DESC ) AS valid_to_raw,
valid_to,
current_flag,
dml_type
FROM   (
SELECT 'Existing Record - Insert' AS decision,
strm.id,
strm.content,
strm.last_updated            AS valid_from,
'9999-12-31'::TIMESTAMP_NTZ  AS valid_to,
'Y'                          AS current_flag,
'I' AS dml_type
FROM   strm_scd1_content_test strm
WHERE  strm.metadata$action   = 'INSERT'
AND    strm.metadata$isupdate = 'TRUE'
UNION ALL
SELECT 'Existing Record - Delete',
tgt.id,
tgt.content,
tgt.valid_from,
current_timestamp(),
'N',
'D' AS dml_type
FROM   scd2_content_test tgt
WHERE  tgt.id IN
(
SELECT DISTINCT strm.id
FROM   strm_scd1_content_test strm
WHERE  strm.metadata$action   = 'INSERT'
AND    strm.metadata$isupdate = 'TRUE'
)
AND    tgt.current_flag = 'Y'
)
)
UNION ALL
SELECT 'Missing Record - Delete',
strm.id,
strm.content,
tgt.valid_from,
current_timestamp()::TIMESTAMP_NTZ AS valid_to,
NULL,
'D' AS dml_type
FROM   scd2_content_test          tgt
INNER JOIN strm_scd1_content_test strm
ON  tgt.id   = strm.id
WHERE  strm.metadata$action   = 'DELETE'
AND    strm.metadata$isupdate = 'FALSE'
AND    tgt.current_flag       = 'Y';
```

#### 测试时间管道

与所有成功的测试一样，我们必须确保已知基线，最清晰的方法是从头开始。不要重新创建存储集成，否则信任关系会中断；重新创建阶段是可以的。

```sql
CREATE OR REPLACE STAGE TEST.public.test_stage
STORAGE_INTEGRATION = test_integration
DIRECTORY           = ( ENABLE = TRUE AUTO_REFRESH = TRUE )
ENCRYPTION          = ( TYPE = 'SNOWFLAKE_SSE' )
URL                 = 's3://btsdc-test-bucket/'
FILE_FORMAT         = TEST.public.test_pipe_format;
CREATE OR REPLACE STREAM strm_test_stage ON STAGE TEST.public.test_stage;
```

将文件上传到 S3，然后刷新阶段目录。

```sql
ALTER STAGE TEST.public.test_stage REFRESH;
```

清空表。

```sql
TRUNCATE TABLE stg_content_test;
TRUNCATE TABLE scd1_content_test;
CREATE OR REPLACE STREAM strm_scd1_content_test ON TABLE scd1_content_test;
TRUNCATE TABLE scd2_content_test;
```

将第一个测试文件复制到临时表中。

```sql
COPY INTO stg_content_test
FROM @TEST.public.test_stage/content_test_20220115_130442.txt
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)
PURGE       = TRUE;
```

提升到 SCD1 表。

```sql
CALL sp_stg_to_scd1('TEST', 'STG_CONTENT_TEST', 'ID', 'SCD1_CONTENT_TEST', 'LAST_UPDATED');
```

清空临时表，为下一次运行做准备。

```sql
TRUNCATE TABLE stg_content_test;
```

使用`v_content_test`的内容将 SCD1 表合并到 SCD2 表中。

```sql
MERGE INTO scd2_content_test tgt
USING v_content_test strm
ON    tgt.id         = strm.id
AND   tgt.valid_from = strm.valid_from
AND   tgt.content    = strm.content
WHEN MATCHED AND strm.dml_type = 'U' THEN
UPDATE SET tgt.valid_to        = strm.valid_to,
tgt.current_flag    = 'N',
tgt.decision        = strm.decision
WHEN MATCHED AND strm.dml_type = 'D' THEN
UPDATE SET tgt.valid_to        = strm.valid_to,
tgt.current_flag    = 'N',
tgt.decision        = strm.decision
WHEN NOT MATCHED AND strm.dml_type = 'I' THEN
INSERT
(
tgt.id,
tgt.content,
tgt.valid_from,
tgt.valid_to,
tgt.current_flag,
tgt.decision
) VALUES (
strm.id,
strm.content,
current_timestamp(),
strm.valid_to,
strm.current_flag,
strm.decision
);
```

将第二个测试文件复制到临时表中。

```sql
COPY INTO stg_content_test
FROM @TEST.public.test_stage/content_test_20220115_133505.txt
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)
PURGE       = TRUE;
```

提升到 SCD1 表。

```sql
CALL sp_stg_to_scd1('TEST', 'STG_CONTENT_TEST', 'ID', 'SCD1_CONTENT_TEST', 'LAST_UPDATED');
```

清空临时表，为下一次运行做好准备。

```sql
TRUNCATE TABLE stg_content_test;
```

使用`v_content_test`的内容将 SCD1 表合并到 SCD2 表中。

```sql
MERGE INTO scd2_content_test tgt
USING v_content_test strm
ON    tgt.id         = strm.id
AND   tgt.valid_from = strm.valid_from
AND   tgt.content    = strm.content
WHEN MATCHED AND strm.dml_type = 'U' THEN
UPDATE SET tgt.valid_to        = strm.valid_to,
tgt.current_flag    = 'N',
tgt.decision        = strm.decision
WHEN MATCHED AND strm.dml_type = 'D' THEN
UPDATE SET tgt.valid_to        = strm.valid_to,
tgt.current_flag    = 'N',
tgt.decision        = strm.decision
WHEN NOT MATCHED AND strm.dml_type = 'I' THEN
INSERT
(
tgt.id,
tgt.content,
tgt.valid_from,
tgt.valid_to,
tgt.current_flag,
tgt.decision
) VALUES (
strm.id,
strm.content,
current_timestamp(),
strm.valid_to,
strm.current_flag,
strm.decision
);
```

现在检查 SCD2 表内容是否与预期结果匹配。

```sql
SELECT * FROM scd2_content_test ORDER BY id ASC;
```

这是大量的代码和测试。我已经在`v_content_test`和`scd2_content_test`中添加了信息，希望这些信息能帮助您理解增量记录是如何派生的。另请参阅附带的脚本，其中包含用于辅助调试的其他查询。

但我们还没有完成。我们仍然需要构建封装存储过程，将一切整合起来，并使用任务实现自动化。

### 自动化时序管道

将所有内容整合起来的包装存储过程如下所示。我将其留给你审阅和理解，因为本章内容已经过于冗长。请注意，为了固定数据库名称和匹配列，代码中进行了硬编码。这特意留给你去思考动态生成的方法，但我会建议在`sp_load_test_data`中添加参数，然后在`CALL`语句中替换它们。请注意，参数在引用时**必须**使用大写。同样，`MERGE`语句的属性需要进一步考虑，其中代码生成和查找表都是可行的方案。

```sql
CREATE OR REPLACE PROCEDURE sp_load_test_data() RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt  = "";
var stmt      = "";
var recset    = "";
var result    = "";
var debug_string    = '';
var path_to_file    = "";
var table_name      = "";
sql_stmt  = "SELECT path_to_file,\n"
sql_stmt += "       table_name\n"
sql_stmt += "FROM   v_strm_test_stage\n"
sql_stmt += "WHERE  metadata$action = 'INSERT'\n"
sql_stmt += "ORDER BY path_to_file ASC;\n\n";
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
debug_string = sql_stmt;
try
{
recset = stmt.execute();
while(recset.next())
{
path_to_file    = recset.getColumnValue(1);
table_name      = recset.getColumnValue(2);
sql_stmt  = "COPY INTO stg_" + table_name + "\n"
sql_stmt += "FROM " + path_to_file +"\n"
sql_stmt += "FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)\n"
sql_stmt += "PURGE       = TRUE;\n\n";
debug_string = debug_string + sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
try
{
stmt.execute();
result = "Success";
}
catch { result = sql_stmt; }
sql_stmt  = "CALL sp_stg_to_scd1('TEST', 'STG_" + table_name + "', 'ID', 'SCD1_" + table_name + "', 'LAST_UPDATED');\n\n";
debug_string = debug_string + sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
try
{
stmt.execute();
result = "Success";
}
catch { result = sql_stmt; }
sql_stmt  = "MERGE INTO scd2_" + table_name + " tgt\n"
sql_stmt += "USING v_" + table_name + " strm\n"
sql_stmt += "ON    tgt.id         = strm.id\n"
sql_stmt += "AND   tgt.valid_from = strm.valid_from\n"
sql_stmt += "AND   tgt.content    = strm.content\n"
sql_stmt += "WHEN MATCHED AND strm.dml_type = 'U' THEN\n"
sql_stmt += "UPDATE SET tgt.valid_to        = strm.valid_to,\n"
sql_stmt += "           tgt.current_flag    = 'N',\n"
sql_stmt += "           tgt.decision        = strm.decision\n"
sql_stmt += "WHEN MATCHED AND strm.dml_type = 'D' THEN\n"
sql_stmt += "UPDATE SET tgt.valid_to        = strm.valid_to,\n"
sql_stmt += "           tgt.current_flag    = 'N',\n"
sql_stmt += "           tgt.decision        = strm.decision\n"
sql_stmt += "WHEN NOT MATCHED AND strm.dml_type = 'I' THEN\n"
sql_stmt += "INSERT\n"
sql_stmt += "(\n"
sql_stmt += "tgt.id,\n"
sql_stmt += "tgt.content,\n"
sql_stmt += "tgt.valid_from,\n"
sql_stmt += "tgt.valid_to,\n"
sql_stmt += "tgt.current_flag,\n"
sql_stmt += "tgt.decision\n"
sql_stmt += ") VALUES (\n"
sql_stmt += "strm.id,\n"
sql_stmt += "strm.content,\n"
sql_stmt += "current_timestamp(),\n"
sql_stmt += "strm.valid_to,\n"
sql_stmt += "strm.current_flag,\n"
sql_stmt += "strm.decision\n"
sql_stmt += ");\n\n";
debug_string = debug_string + sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
try
{
stmt.execute();
result = "Success";
}
catch { result = sql_stmt; }
sql_stmt  = "TRUNCATE TABLE stg_" + table_name + ";\n\n";
debug_string = debug_string + sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
try
{
stmt.execute();
result = "Success";
}
catch { result = sql_stmt; }
}
}
catch { result = sql_stmt; }
return debug_string;
//   return result;
$$;
```

此外，`v_strm_test_stage`阶段目录视图也需要进一步考虑，因为`path_to_file`是硬编码的。

```sql
CREATE OR REPLACE VIEW v_strm_test_stage COPY GRANTS
AS
SELECT '@TEST.public.test_stage/'||relative_path                              AS path_to_file,
SUBSTR ( relative_path, 1, REGEXP_INSTR ( relative_path, '_20' ) - 1 ) AS table_name,
size,
last_modified,
metadata$action
FROM   strm_test_stage;
```

重复我们的测试设置后，运行`sp_load_test_data`。

```sql
CALL sp_load_test_data();
```

**注意：** 重复加载相同的测试文件会导致 SCD2 表中包含多条记录。这是因为内容没有变化。这种行为虽是预料之中，却并不受欢迎。

最后，我们创建任务来调用包装存储过程，注意使用了`system$stream_has_data`来检测阶段目录表中是否存在新数据。如果没有新文件，执行将被忽略，任务不会运行。

```sql
CREATE OR REPLACE TASK task_load_test_data
WAREHOUSE = COMPUTE_WH
SCHEDULE  = '1 minute'
WHEN system$stream_has_data ( 'strm_test_stage' )
AS
CALL sp_load_test_data();
```

在执行任务之前，我们的角色必须获得授权，并且我们必须使用`ACCOUNTADMIN`角色。

我们通常会创建一个单独的角色来执行任务，但由于篇幅有限无法展示完整的生产配置，因此你需要对自己的设置进行更多的思考。为方便起见，我们`GRANT TO SYSADMIN`，但这并非最佳实践。

```sql
USE ROLE accountadmin;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE sysadmin;
```

切换回`SYSADMIN`角色。

```sql
USE ROLE sysadmin;
```

创建任务后，默认情况下任务是暂停的，需要启用。

```sql
ALTER TASK task_load_test_data RESUME;
```

查看已经声明的任务。

```sql
SHOW tasks;
```

以及检查任务上次运行的时间。

```sql
SELECT timestampdiff ( second, current_timestamp, scheduled_time ) as next_run,
scheduled_time,
current_timestamp,
name,
state
FROM   TABLE ( information_schema.task_history())
WHERE  state = 'SCHEDULED'
ORDER BY completed_time DESC;
```

最后，暂停一个任务。

```sql
ALTER TASK task_load_test_data SUSPEND;
```

**注意：** 任务会快速消耗积分，请确保只运行必要的任务。同时考虑添加资源监控器。

#### 清理

现在，你已经知道如何清理大多数对象，但要删除一个 JavaScript 存储过程，声明的原型必须匹配。

```sql
DROP PROCEDURE sp_stg_to_app( VARCHAR, VARCHAR, VARCHAR, VARCHAR, VARCHAR );
```

### 外部表

若按顺序学习本章内容，请确保任务已暂停，因为本节会复用某个测试文件，而任务运行可能与之冲突。

```sql
ALTER TASK task_load_test_data SUSPEND;
```

我们也可以将外部表视为一种数据摄取模式。外部表易于配置和使用，相关文档可参考 [`https://docs.snowflake.com/en/sql-reference/sql/create-external-table.xhtml`](https://docs.snowflake.com/en/sql-reference/sql/create-external-table.xhtml)。

暂停任务后，上传文件到 S3，刷新外部表，并检查内容是否可见。

```sql
ALTER STAGE TEST.public.test_stage REFRESH;
LIST @TEST.public.test_stage;
SELECT $1 FROM @TEST.public.test_stage/content_test_20220115_130442.txt;
```

复用我们的外部暂存区和第一个测试文件，将文件映射到外部表的语法如下所示。

```sql
CREATE OR REPLACE EXTERNAL TABLE ext_content_test_20220115_130442
(
id           VARCHAR AS (value:c1::varchar),
content      VARCHAR AS (value:c2::varchar),
last_updated VARCHAR AS (value:c3::varchar)
)
WITH LOCATION = @TEST.public.test_stage/
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)
PATTERN     = content_test_20220115_130442.txt;
```

Parquet、Avro 和 ORC 文件格式的元数据可以被推断出来，相关文档请参考 [`https://docs.snowflake.com/en/sql-reference/functions/infer_schema.xhtml`](https://docs.snowflake.com/en/sql-reference/functions/infer_schema.xhtml)。

与 Snowpipe 的自动摄取功能类似，外部表也可以通过 SQS 进行刷新。文档见 [`https://docs.snowflake.com/en/user-guide/tables-external-s3.xhtml`](https://docs.snowflake.com/en/user-guide/tables-external-s3.xhtml)。否则，可以手动刷新外部表。

```sql
ALTER EXTERNAL TABLE ext_content_test_20220115_130442 REFRESH;
```

查看已声明的外部表。

```sql
SHOW EXTERNAL TABLES;
```

显示内容及关联的文件信息。

```sql
SELECT $1, metadata$filename FROM @TEST.public.test_stage/;
```

最后，以下语句可从外部表中提取内容。

```sql
SELECT * FROM ext_content_test_20220115_130442;
```

这个简单的示例很容易扩展到处理多个同格式的文件。

我倾向于不使用外部表，因为声明和维护它们会带来额外的管理开销，但提供这个示例是为了展示另一种数据摄取模式。

#### 清理

除了清理脚本来移除测试代码外，我们还应定期删除上传到内部暂存区的冗余文件，因为每个文件都会产生存储成本。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
DROP TASK     task_load_test_data;
DROP DATABASE test;
USE ROLE     accountadmin;
DROP STORAGE INTEGRATION test_integration;
REVOKE EXECUTE TASK ON ACCOUNT FROM ROLE sysadmin;
```

### 总结

本章首先解释了数据管道，并阐述了批处理数据流与实时数据流之间的区别。接着深入探讨了 Snowpipe（Snowflake 开箱即用的数据摄取工具），展示了其两种操作模式：通过 REST API 手动调用，以及通过 `AUTO_INGEST` 自动调用。

由于 Snowpipe 不按文件接收顺序处理，我们研究了一种替代方案。时间数据加载可确保文件按顺序加载。通过一个实际示例，我们介绍了流（Streams）、任务（Tasks）和存储过程（Stored Procedures），希望这些代码示例能为您提供实验和优化的平台。请注意，日志记录和组件的正确归位功能留给您自行开发。示意图展示了生产部署目标状态下组件的正确物理分离，而非代码演练中的状态——为方便（及篇幅考虑），代码演练使用了 `SYSADMIN` 角色。

个人而言，这是迄今为止最难写的一章。技术上复杂、要求高，并且超出了预算的篇幅。但我希望为您提供一个不错的起点，希望您能认同。

我们已经完成了一半的旅程，现在将重点转向通过数据验证、数据丰富和数据展示来扩展数据管道。