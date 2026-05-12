# 10. 半结构化与非结构化数据

本章是我最期待的一章。尽管所有章节都写得非常愉快，但确定合适的基调和内容在技术上很有挑战性。而这一章将最大程度地拓展我们的边界。

> **注意**  
> 撰写本章时，发现 Snowflake 文档与 AWS 管理控制台的布局存在一些差异；因此部分章节使用了文字描述。

### 什么是半结构化和非结构化数据？

半结构化数据通常是一种文档格式，其中所有关系都在文档内部描述。换言之，包含半结构化数据的单个文档是自包含、自描述的，且不依赖外部引用来保持完整性。虽然内容通常可读，但我们常借助外部工具以易于理解的格式展示内容。别担心，当我们深入学习一种半结构化格式（`JSON`）后，一切都会变得清晰。

非结构化数据无处不在。我们很少将日常与媒体的互动视为非结构化数据，但事实确实如此。无论是看电视、读书还是打开电子邮件，我们都在使用非结构化数据。学习如何与新兴的——对我们中的一些人来说，非常令人兴奋的——非结构化数据领域交互，正是"可能性艺术"成为现实的所在。本章将演示如何将图像加载到 Snowflake 中，实现程序化内容查询。我已经迫不及待要进入这个部分了。我从没想过自己会为发票感到兴奋。

图 10-1 经 Snowflake Inc. 许可使用，展示了 Snowflake 中可用的三层数据管理。我假设大多数读者对结构化数据已相当熟悉，因此不会赘述常识性内容。

![](img/521073_1_En_10_Fig1_HTML.jpg)

**图 10-1**  
数据管理的演变

市面上已有大量关于结构化数据的书籍。因此，我们将从半结构化数据、`JSON` 及其他常见格式开始。我希望在进入非结构化数据之前，能提供新的见解、工具和技术来处理内容——而非结构化数据中各种数据格式会带来各自的挑战。我将提供将内容提取到 Snowflake 的方法，利用（撰写时的）最新功能，并提供一个可根据需求扩展非结构化支持的框架。

正如 Snowflake 产品经理 Saurin Shah 所说："重要的不是我们如何存储数据，而是数据如何被存储和消费。"将半结构化和非结构化数据整合到 Snowflake 中，对于释放和转变我们组织的价值具有巨大潜力，尤其是在与关系型数据结合时。想象一下，如果我们能轻松访问文档、`PDF` 和各种格式图像中锁定的内容，再添加实时流数据，这些可能性将成为现实。

### 半结构化数据

本章重点讨论 `JSON`。Snowflake 在 [`https://docs.snowflake.com/en/user-guide/json-basics-tutorial.xhtml`](https://docs.snowflake.com/en/user-guide/json-basics-tutorial.xhtml) 提供了教程。Snowflake 还支持其他半结构化文件格式，包括 `Avro`、`ORC`、`Parquet` 以及较低程度的 `XML`。回到 `JSON`，你可能会发现 [`https://jsonformatter.org`](https://jsonformatter.org) 这个工具很有用。

`AWS` 允许在 `S3` 存储桶上设置单个 `SQS` 队列。使用 `AWS Management Console`，创建一个新的 `S3` 存储桶 `btsdc-json-bucket`，并从现有 `btsdc-test-bucket` 复制设置。

首先创建一个名为 `json_integration` 的新存储集成。

```sql
USE ROLE     accountadmin;
USE DATABASE TEST;
USE SCHEMA   public;
CREATE OR REPLACE STORAGE INTEGRATION json_integration
TYPE                      = EXTERNAL_STAGE
STORAGE_PROVIDER          = S3
ENABLED                   = TRUE
STORAGE_AWS_ROLE_ARN      = 'arn:aws:iam::616701129608:role/test_role'
STORAGE_ALLOWED_LOCATIONS = ( 's3://btsdc-json-bucket/' );
USE ROLE securityadmin;
GRANT USAGE ON INTEGRATION json_integration TO ROLE sysadmin;
DESC INTEGRATION json_integration;
```

请注意你的值会有所不同，以下是我的值。

- `STORAGE_AWS_IAM_USER_ARN`: `arn:aws:iam::321333230101:user/vnki-s-ukst5070`
- `STORAGE_AWS_EXTERNAL_ID`: `GH06274_SFCRole=3_Vf/LKebJXaqzvO+unFpnT5OzqGM=`

在 `AWS Management Console` 中，我们必须编辑角色信任关系，添加上面的 `STORAGE_AWS_IAM_USER_ARN` 和 `STORAGE_AWS_EXTERNAL_ID` 值。导航至 `IAM` ➤ `角色`。在下拉列表中选择 `S3`，然后选择"允许 `S3` 代表您调用 `AWS` 服务"，点击**下一步**。

点击**编辑策略**，并按如下方式修改你的 `JSON`。

```json
{
"Version": "2012-10-17",
"Statement": [
{
"Effect": "Allow",
"Principal": {
"AWS": "arn:aws:iam::321333230101:user/vnki-s-ukst5070"
},
"Action": "sts:AssumeRole",
"Condition": {
"StringEquals": {
"sts:ExternalId": "GH06274_SFCRole=3_Vf/LKebJXaqzvO+unFpnT5OzqGM="
}
}
}
]
}
```

更新 `test_policy` 以包含新的存储桶。

```json
{
"Version": "2012-10-17",
"Statement": [
{
"Sid": "VisualEditor0",
"Effect": "Allow",
"Action": [
"s3:PutObject",
"s3:GetObject",
"s3:DeleteObjectVersion",
"s3:DeleteObject",
"s3:GetObjectVersion"
],
"Resource": [ "arn:aws:s3:::btsdc-test-bucket/*",
"arn:aws:s3:::btsdc-ingest-bucket/*",
"arn:aws:s3:::btsdc-json-bucket/*"
]
},
{
"Sid": "VisualEditor1",
"Effect": "Allow",
"Action": "s3:ListBucket",
"Resource": "arn:aws:s3:::*"
}
]
}
```

当我们向 `S3` 存储桶上传文件时，应该能够选择内容。

```sql
SELECT $1 FROM @TEST.public.json_stage/json_test.json;
```

解决了新 `S3` 存储桶和存储集成的 `AWS` 安全依赖后，我们可以依赖前面章节中构建的 Snowflake 结构；因此，假设你已熟悉相关操作，并相应地设置我们的上下文。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
```

为了实现自动化，我们创建一个新的阶段以处理两个参数：`DIRECTORY` 和 `ENCRYPTION`。这些参数之前介绍过但未解释。

```sql
CREATE OR REPLACE STAGE TEST.public.json_stage
STORAGE_INTEGRATION = json_integration
DIRECTORY           = ( ENABLE = TRUE AUTO_REFRESH = TRUE )
ENCRYPTION          = ( TYPE = 'SNOWFLAKE_SSE' )
URL                 = 's3://btsdc-json-bucket/'
FILE_FORMAT         = TEST.public.test_pipe_format;
```

`ENCRYPTION` 处理文件在上传过程中的加密位置；文档指出，对于非结构化数据文件，应指定服务器端加密（`SNOWFLAKE_SSE`）；参见 [`https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml#internal-stage-parameters-internalstageparams`](https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml%2523internal-stage-parameters-internalstageparams)。



`DIRECTORY`有多个参数，全部记录在[`https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml#directory-table-parameters-directorytableparams`](https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml%2523directory-table-parameters-directorytableparams)。在撰写本文时，Snowflake 文档未解释如何启用`AUTO_REFRESH`，本文档则说明如何配置`SQS`；请参见[`https://docs.snowflake.com/en/user-guide/data-load-dirtables-auto-s3.xhtml#step-2-configure-event-notifications`](https://docs.snowflake.com/en/user-guide/data-load-dirtables-auto-s3.xhtml%2523step-2-configure-event-notifications)。首先，我们必须识别`directory_notification_channel`字段中目录表的`SQS`队列的`ARN`。

```
DESC STAGE TEST.public.json_stage;
SELECT "property_value"
FROM   TABLE ( RESULT_SCAN ( last_query_id()))
WHERE  "property" = 'DIRECTORY_NOTIFICATION_CHANNEL';
```

在我们的示例中，你的结果会有所不同。一个示例响应如下：

```
arn:aws:sqs:eu-west-2:321333230101:sf-snowpipe-AIDAUVUHT7IKQ7JAXV7BV-NcSl4ctKOyISNW9XBbvhOQ
```

切换到 AWS 管理控制台，导航至 S3 ➤ `btsdc-json-bucket` ➤ 属性 ➤ 事件通知。创建一个`S3_json_directory_update`事件通知。检查事件通知，如图 10-2 所示。

![图 10-2 设置事件通知](img/521073_1_En_10_Fig2_HTML.jpg)

在页面底部，选择`SQS`队列，并输入`SQS`队列`ARN`，如图 10-3 所示。

![图 10-3 设置 SQS 队列](img/521073_1_En_10_Fig3_HTML.jpg)

然后保存更改。

如果`SQS`未配置，我们可能需要手动刷新阶段目录。

```
ALTER STAGE TEST.public.json_stage REFRESH;
```

#### 文件格式

在前面的章节中，我们遇到过`FILE FORMAT`对象，但并未过多关注它。我们使用简单的声明来跳过第一条记录，因为这通常是用于传达属性名称的标题记录，而这些属性名称已存在于我们的暂存表中。

但`FILE FORMAT`对象还有许多其他用途，其中一些与半结构化数据相关。在这些情况下，我们可能会使用`FILE FORMAT`与阶段进行交互，包括将`TYPE`设置为`JSON`，如下例所示。

```
CREATE OR REPLACE FILE FORMAT TEST.public.test_json_format
TYPE = JSON;
```

在撰写本书时，`XML`仅作为公共预览功能提供支持。

其他选项包括设置压缩类型。虽然 Snowflake 默认自动检测几种压缩类型，但有些类型尚未原生支持；请参见[`https://docs.snowflake.com/en/user-guide/intro-summary-loading.xhtml#compression-of-staged-files`](https://docs.snowflake.com/en/user-guide/intro-summary-loading.xhtml%2523compression-of-staged-files)。此示例展示了如何手动设置压缩类型。

```
CREATE OR REPLACE FILE FORMAT TEST.public.test_json_format_brotli
TYPE        = JSON
COMPRESSION = Brotli;
```

另请参阅 Snowflake 文档：[`https://docs.snowflake.com/en/sql-reference/sql/create-file-format.xhtml#create-file-format`](https://docs.snowflake.com/en/sql-reference/sql/create-file-format.xhtml%2523create-file-format)。

`FILE FORMAT`应用的优先级顺序根据声明`FILE FORMAT`的位置而变化。请参阅[`https://docs.snowflake.com/en/user-guide/data-load-prepare.xhtml#overriding-default-file-format-options`](https://docs.snowflake.com/en/user-guide/data-load-prepare.xhtml%2523overriding-default-file-format-options)。

#### JSON

`JSON`是 JavaScript 对象表示法（JavaScript Object Notation）的缩写，是一种用于存储和传输信息的、人类可读的文本格式。`JSON`内容是自描述的，并且由于父子关系中嵌套的特性，易于理解。

此`JSON`片段扩展了第 9 章中用于对象标签讨论的相同数据集。

```
{
"employee":[
{
"firstName": "John","lastName": "Doe",
"gender": "Male",
"socialSecurityNumber": "12345678",
"dateOfBirth": "12-Oct-2001",
"address": {
"streetAddress": "43 Kingston Drive","city": "Doncaster","state": "South Yorkshire",
"postalCode": "DN9 4BS"
},
"phoneNumbers": [
{ "type": "home", "number": "9012345678" } ]
},
{
"firstName": "Jane",
"lastName": "Jones",
"gender": "Female",
"socialSecurityNumber": "23456789",
"dateOfBirth": "23-Jan-2005",
"address": {
"streetAddress": "22 St James Drive","city": "Leeds",
"state": "West Yorkshire","postalCode": "DN9 4BX"
},
"phoneNumbers": [{ "type": "home", "number": "8901234567" },{ "type": "work", "number": "7890123456" }]
}]
}
```

我们立即可以阅读`JSON`结构并识别有意义的信息，但不太明显的是（此示例特意构造以说明这一点）`JSON`内置的结构化特性。要查看更易读的格式，请导航至[`https://jsonformatter.org`](https://jsonformatter.org)，然后输入或复制粘贴以上内容到浏览器中。在右侧窗格中，将显示一个更清晰、更易读的版本，该版本来自随附文件。

请尝试更改内容，然后“验证”您的更改。注意使用花括号（`{ }`）来容纳对象，从而产生键/值对；以及使用方括号（`[ ]`）来容纳列表和数组。这些概念对于后续在物化视图中使用至关重要，接下来将解释物化视图。

#### 变体数据类型

现在您已经基本掌握了`JSON`，让我们准备一个包含上述内容或从[`https://jsonformatter.org`](https://jsonformatter.org)重新格式化内容的文件，并将其加载到 S3 中。在此演示中，请使用您喜欢的文本编辑器创建`json_test.json`并将其上传到 S3。

另一种查看`JSON`的方法是，假设您的浏览器可以打开`JSON`文件，则在尝试打开`json_test.json`时，将文件类型与您的浏览器关联起来。您将看到文件内容的风格化表示以及提供不同视图的选项卡。在 Firefox 中，它们看起来像图 10-4 所示。请注意显示的局部截图。

![图 10-4 Firefox JSON 样本显示](img/521073_1_En_10_Fig4_HTML.jpg)

示例文件`json_test.json`上传到 S3 后，我们可以查看`json_test.json`文件的内容。

```
SELECT $1 FROM @TEST.public.json_stage/json_test.json;
```

有关外部阶段问题的故障排除，请参见第 7 章，其中提供了分步配置指南。

对于我们的半结构化数据，我们使用`VARIANT`数据类型。还有其他类型，包括`OBJECT`和`ARRAY`。所有这些都在[`https://docs.snowflake.com/en/sql-reference/data-types-semistructured.xhtml#semi-structured-data-types`](https://docs.snowflake.com/en/sql-reference/data-types-semistructured.xhtml%2523semi-structured-data-types)中描述。

> **注意**
> `VARIANT` 的大小限制为 16 MB。

声明我们的暂存表以导入`json_test.json`文件。

```
CREATE OR REPLACE TABLE stg_json_test
(
json_test   VARIANT
);
```

现在，使用之前声明的`FILE FORMAT`将`json_test.json`加载到`stg_json_test`中。

```
COPY INTO stg_json_test FROM @TEST.public.json_stage/json_test.json
FILE_FORMAT = test_json_format;
```

确认数据已按预期加载。

```
SELECT * FROM stg_json_test;
```

我们应该看到`JSON`数据集，如图 10-5 所示。当您单击记录时，弹出窗口将显示格式良好的`JSON`，就像您在[`https://jsonformatter.org`](https://jsonformatter.org)的右侧窗格中看到的那样。

![图 10-5 Firefox JSON 样本显示](img/521073_1_En_10_Fig5_HTML.png)



#### 处理大文件

如果我们的 JSON 文件超过 16 MB 的最大变量大小该怎么办？有哪些选项可以加载更大的文件？

这取决于我们 JSON 的构建方式，并要记住前面关于方括号（用于存放列表和数组）的说明。一个选项是通过重新定义文件格式来剥离外层数组，截断临时表，然后重新加载。这遵循 Snowflake 在 [`https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare.xhtml#semi-structured-data-size-limitations`](https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare.xhtml%2523semi-structured-data-size-limitations) 中的建议。

```
CREATE OR REPLACE FILE FORMAT TEST.public.test_json_format
TYPE              = JSON
STRIP_OUTER_ARRAY = TRUE
TRUNCATE TABLE stg_json_test;
COPY INTO stg_json_test FROM @TEST.public.json_stage/json_test.json
FILE_FORMAT = test_json_format;
```

但这种方法对没有外层数组可剥离的 JSON 无效。我们需要考虑其他选项。

在研究本章时，我遇到了一种值得考虑的技术。我尚未测试或认可以下方法。我仅将其作为一种新颖的可行方案提供；参见 [`https://medium.com/snowflake/breaking-the-16-mb-limit-kinda-fe8d36658b`](https://medium.com/snowflake/breaking-the-16-mb-limit-kinda-fe8d36658b)。

其他拆分大型 JSON 文件的方法包括：利用可能提供内置功能的 ELT 工具，或使用第三方工具（如 `jq` 声称的那样）开发自定义流程，将 JSON 预处理成可管理的数据块；参见 [`https://stedolan.github.io/jq/`](https://stedolan.github.io/jq/)。此外，可考虑使用外部表来访问 JSON 文件，并在加载到 Snowflake 之前对数据进行预处理。

无论选择哪种方法，请记住，使用 SQS 存放 JSON 文件的 S3 存储桶可能会调用 Lambda 函数进行预处理，然后复制到 Snowpipe 或其他自动摄取处理所在的 S3 存储桶。不幸的是，更深入的调查超出了本书的范围。

##### 物化视图

成功将测试文件加载到临时表后，我们必须考虑如何访问 JSON 内容。至此，我们现在讨论直接访问 JSON 内容以及创建覆盖 JSON 结构的物化视图的优点。

我们的目标是将 JSON 结构规范化为关系格式，以便于与结构化数据内容进行连接。我们可以选择实现一套三种范式的物化视图，这将扩展此处解释的模式，而此处仅止步于单个非规范化的物化视图。

如果我们考虑示例 JSON 文档的结构并尝试直接访问元素，很快就会发现需要采用更复杂方法的理由。直接引用数组中的单个元素无法提供可扩展的交付模式。

```
SELECT json_test:employee[0].firstName::STRING,
json_test:employee[1].firstName::STRING
FROM   stg_json_test;
```

解释代码示例中使用的符号：属性表的规范引用为 `attribute:top level array[n].leaf node::datatype`。注意字段分隔符的不同。图 10-6 显示了输出结果。正如预期，两个属性位于同一条记录中。

![](img/521073_1_En_10_Fig6_HTML.jpg)

图 10-6  
Firefox JSON 示例显示

我们需要工具通过将半结构化格式转换为更熟悉的关系格式，使 JSON 内容变得可访问。换句话说，将嵌入在 JSON 文档中的每个嵌套部分提取为其组成的结构化组件，以供使用。我们现在逐步了解如何使用 Snowflake 函数作为将数组转换为嵌套结果集的机制。

* `LATERAL`（文档位于 [`https://docs.snowflake.com/en/sql-reference/constructs/join-lateral.xhtml`](https://docs.snowflake.com/en/sql-reference/constructs/join-lateral.xhtml)）
* `FLATTEN()`（文档位于 [`https://docs.snowflake.com/en/sql-reference/functions/flatten.xhtml#flatten`](https://docs.snowflake.com/en/sql-reference/functions/flatten.xhtml%252523flatten)）

```
SELECT e.value:firstName::STRING
FROM   stg_json_test,
LATERAL FLATTEN ( json_test:employee ) e;
```

图 10-7 显示了同时使用 `LATERAL` 和 `FLATTEN` 的效果。我们可以使用相同的模式将属性列表扩展到 JSON 记录中同一层级的所有属性，接下来我们就这么做。

![](img/521073_1_En_10_Fig7_HTML.jpg)

图 10-7  
`LATERAL` 和 `FLATTEN` 输出

通过引用嵌套对象属性，我们也可以展平地址对象。

```
SELECT e.value:firstName::STRING,
e.value:lastName::STRING,
e.value:gender::STRING,
e.value:socialSecurityNumber::STRING,
e.value:dateOfBirth::STRING,
e.value:address.streetAddress::STRING,
e.value:address.city::STRING,
e.value:address.state::STRING,
e.value:address.postalCode::STRING,
p.value:type::STRING,
p.value:number::STRING
FROM   stg_json_test,
LATERAL FLATTEN ( json_test:employee )                  e,
LATERAL FLATTEN ( e.value:phoneNumbers, OUTER => TRUE ) p;
```

注意：方括号中的嵌套记录应使用 `LATERAL FLATTEN`。

使用上述查询，我们可以创建一个视图和/或一个物化视图。

```
CREATE OR REPLACE MATERIALIZED VIEW mv_stg_json_test
AS
SELECT e.value:firstName::STRING              AS first_name,
e.value:lastName::STRING               AS last_name,
e.value:gender::STRING                 AS gender,
e.value:socialSecurityNumber::STRING   AS social_security_number,
e.value:dateOfBirth::STRING            AS date_of_birth,
e.value:address.streetAddress::STRING  AS street_address,
e.value:address.city::STRING           AS city,
e.value:address.state::STRING          AS state,
e.value:address.postalCode::STRING     AS post_code,
p.value:type::STRING                   AS phone_type,
p.value:number::STRING                 AS phone_number
FROM   stg_json_test,
LATERAL FLATTEN ( json_test:employee )                  e,
LATERAL FLATTEN ( e.value:phoneNumbers, OUTER => TRUE ) p;
```

以下命令用于识别当前架构中的物化视图。

```
SHOW MATERIALIZED VIEWS;
```

以下命令表明新物化视图中存在记录。

```
SELECT * FROM mv_stg_json_test;
```



#### 直接查询或物化视图

现在我们已经构建了代码，既可以直接查询暂存数据，也可以使用物化视图。我们需要权衡这两种方法的相对优劣。

采用直接查询方式，当源 JSON 文档中出现新元素时，我们可以轻松地处理它们，但代价是需要显式引用属性。如您所见，语法有些复杂，实现起来费时费力，且不便于与其他 Snowflake 对象集成。此外，JSON 不支持数据类型，所有数据（日期、时间戳和数字）都被当作字符串处理。直接查询的优势在于无需额外的磁盘存储费用，并且最终用户可以直接访问原始 JSON。

物化视图方法需要预先进行配置。当底层 JSON 文档结构发生变化时，它相对不够灵活，并且会产生额外的存储成本。物化视图提供的优势包括：

- 通过将属性重命名为更友好的约定，抽象了 JSON 路径
- 访问 JSON 中深层嵌套信息时性能更佳
- 与其他 Snowflake 对象集成时语法更简洁，并且由于微分区和聚簇键的定义，可能的微分区修剪能提升性能
- 物化视图可用于汇总和聚合，并受 RBAC 控制
- 将 JSON 中的日期和时间戳字符串转换为相应的 Snowflake 数据类型，为实现高性能的时间查询提供了可能
- 即使在 SQL 中未引用，物化视图也可用于查询重写

直接查询通常适用于结果经常变化、结果不常使用且查询非资源密集型的情况。物化视图则适用于结果不常变化、结果经常使用且查询资源密集型的情况。

总之，我们首选的方法是保留原始 JSON，并在其之上构建物化视图，这样可以兼顾两种方法的优点，但代价是物化视图需要额外的（廉价的）存储空间。请注意，物化视图也可以用于外部表。

#### 物化视图的限制

虽然物化视图相比直接查询具有显著优势，但仍存在一些限制：可以声明一个或多个物化视图，但只能针对单个表。为了获得最佳性能，聚簇键应与底层表不同。聚簇列的数量应保持较少，聚簇键应按从低基数到高基数的顺序定义。时间函数（如 `current_timestamp()`）不能在物化视图声明中使用。对于复制的物化视图，只有定义会传递到辅助区域，而不会传递结果，以保持数据一致性。

```sql
SET AUTO_REFRESH_MATERIALIZED_VIEWS_ON_SECONDARY = TRUE;
```

维护使用无服务器计算，因此由于物化视图会存储声明查询的结果，自动管理会产生存储和计算成本。成本取决于每个基表中数据的变化量、在每个表上创建的物化视图数量，计算成本按 1 秒增量计算。

> **注意：** 物化视图不支持时间旅行功能。

#### 自动化

在第 8 章中，我们实现了 Snowpipe，但意识到物化视图本质上仅限于当前版本的数据。我们可能需要对摄入的 JSON 文档进行历史化处理。

现在我们可以利用阶段目录，它提供了比 `LIST` 命令更丰富、更自然的 SQL 接口。

```sql
LIST @TEST.public.json_stage;
SELECT * FROM DIRECTORY (@TEST.public.json_stage);
```

我们可以在阶段目录之上构建一个流，用于捕获数据变更。

```sql
CREATE OR REPLACE STREAM strm_test_public_json_stage ON STAGE TEST.public.json_stage;
```

并查询该阶段。

```sql
SELECT * FROM strm_test_public_json_stage;
```

然而，使用阶段目录我们还可以做更多事情，Snowflake 提供了多个文件函数，文档地址为 [`docs.snowflake.com/en/sql-reference/functions-file.xhtml#file-functions`](https://docs.snowflake.com/en/sql-reference/functions-file.xhtml%2523file-functions)。

将文件函数与流属性结合，我们可以构建一个视图。请注意，`metadata$row_id` 始终为空，因此在视图声明中被省略。

```sql
CREATE OR REPLACE SECURE VIEW v_strm_test_public_json_stage
AS
SELECT '@TEST.public.json_stage'                         AS stage_name,
       get_stage_location    (@TEST.public.json_stage)   AS stage_location,
       relative_path,
       get_absolute_path     (@TEST.public.json_stage, relative_path)             AS absolute_path,
       get_presigned_url     (@TEST.public.json_stage, relative_path)             AS presigned_url,
       build_scoped_file_url (@TEST.public.json_stage, relative_path)             AS scoped_file_url,
       build_stage_file_url  (@TEST.public.json_stage, relative_path)             AS stage_file_url,
       size,
       last_modified,
       md5,
       etag,
       file_url,
       metadata$action,
       metadata$isupdate
FROM   strm_test_public_json_stage;
```

现在我们可以查询该视图，但会发现内容为空，因为视图的创建时间晚于目录的刷新时间；因此，为了进行测试，我们必须将文件重新加载到 S3，然后刷新目录。

```sql
SELECT * FROM v_strm_test_public_json_stage;
```

最后，添加一个任务来检测流中是否存在新数据，并触发一个存储过程（未展示）来实现历史化。

```sql
CREATE OR REPLACE TASK task_load_json_data
  WAREHOUSE = COMPUTE_WH
  SCHEDULE  = '1 minute'
  WHEN system$stream_has_data('strm_test_public_json_stage')
AS
  CALL sp_load_json_data();
```

请注意，该任务尚未恢复，因为存储过程尚未声明；这留给您作为练习完成。

### 非结构化数据

稍加思考，我们可以利用 AWS 在 S3 中预处理文档，并将内容转换为 JSON 格式，以供后续摄入。图 10-8 概述了所需的步骤：(1) 文件落入新的 S3 存储桶；(2) SQS 检测到文件存在并调用 (3) Lambda，后者检测文件类型并转换为 JSON；(4) 文件被写入通过外部阶段映射的现有 S3 存储桶。

![图 10-8 集成方案](img/521073_1_En_10_Fig8_HTML.png)

> **注意：** 如果使用 AWS 免费套餐，请注意 Textract 在收费前有 100 次调用的使用限制。

一旦 JSON 文件落入 S3，我们就可以将其内容视为半结构化数据，并按照前述模式进行摄入。

如果文件大小超过 16 MB，我们也可以对其进行预处理，根据需要将其拆分为多个源文件或剥离外层数组。

#### 文件准备

在 AWS 管理控制台中，导航至 S3 并创建一个新的 S3 存储桶：`btsdc-ingest-bucket`。我们需要第二个存储桶以防止 Lambda 函数被触发时出现循环写入。

出于测试目的，我们使用一个从发票截图生成的简单 PNG 文件。

稍后我们会将测试文件上传到 `btsdc-ingest-bucket`。Lambda 函数被触发后，文件会被复制到 `btsdc-test-bucket`。



#### Lambda

现在我们将重点创建一个使用 AWS 账户配置的 Lambda 函数。

**注意：** 这是一段测试代码和测试配置。不应将其用于生产环境。

在 AWS 管理控制台中，搜索 "lambda" 并选择它，如图 10-9 所示。

![图 10-9](img/521073_1_En_10_Fig9_HTML.jpg)

**图 10-9** – AWS Lambda

点击 "创建函数"，并确保选中 "从头开始创作"。填写 "基本信息" 字段，如图 10-10 所示。

![图 10-10](img/521073_1_En_10_Fig10_HTML.jpg)

**图 10-10** – AWS Lambda 基本信息

点击 "创建函数" 按钮。页面会显示更多配置选项，如图 10-11 所示。请注意 **复制 ARN**、**添加触发器** 和 **从...上传** 按钮。

![图 10-11](img/521073_1_En_10_Fig11_HTML.png)

**图 10-11** – AWS Lambda 基本信息

在 **代码源** ➤ **lambda_function** 选项卡中提供了一个基本的 Lambda 函数。请注意，**部署** 按钮是灰色的。每当我们更改 Python 代码时，**部署** 按钮就会变为可用状态。

点击 "添加触发器" 并填写 S3 信息。选择你的数据摄取存储桶名称和 "所有对象创建事件" 事件类型。选中 "递归调用" 复选框，然后点击 **添加**。参见图 10-12。

![图 10-12](img/521073_1_En_10_Fig12_HTML.jpg)

**图 10-12** – AWS Lambda 基本信息

如果在测试过程中收到错误，可能是由于之前的事件注册导致的。导航到 **S3** ➤ **属性** ➤ **事件通知**，移除 `file_to_json` 中的任何事件，然后重试。

触发器可以在 **配置** ➤ **触发器** 选项卡下查看。

执行角色可以在 **配置** ➤ **执行角色** 选项卡下查看，该角色需要修改。点击 **编辑**，然后选择 "从 AWS 策略模板创建新角色" 选项。输入一个名称：`S3-ingest-to-S3-stage`。然后从下拉列表中选择 "Amazon S3 对象只读权限"。屏幕会自动返回到 Lambda 摘要页面。

此 URL 可直接导航到编辑页面；参见 [`console.aws.amazon.com/iamv2/home?#/roles/details/S3-ingest-to-S3-stage?section=permissions`](https://console.aws.amazon.com/iamv2/home%253F%2523/roles/details/S3-ingest-to-S3-stage%253Fsection%253Dpermissions)。

或者，导航到 **Lambda** ➤ **函数** ➤ **file_to_json** ➤ **配置** ➤ **执行角色**。

**注意：** 你所在组织的安全配置文件可能会限制访问；不要假定以下建议的策略能满足要求。

点击以 `AWSLambdaS3ExecutionRole-nnnnnnn` 开头的策略名称。然后导航到 **编辑策略** ➤ **JSON** 选项卡，并粘贴以下内容。这些权限适用于所有 S3 存储桶以及用于 Amazon Textract 的权限。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "textract:DetectDocumentText",
        "textract:AnalyzeDocument",
        "textract:StartDocumentTextDetection",
        "textract:StartDocumentAnalysis",
        "textract:GetDocumentTextDetection",
        "textract:GetDocumentAnalysis"
      ],
      "Resource": "*"
    }
  ]
}
```

点击 "查看策略"，然后点击 "保存更改" 按钮，这将返回到 Lambda 函数概览页面。

此代码将文件从源 S3 存储桶复制到目标存储桶。将其剪切并粘贴到 **代码** 选项卡中，以测试策略是否工作正常。

**注意：** `destination_bucket_name` 必须根据 AWS 环境进行更改。S3 存储桶名称在所有 AWS 账户中是全局唯一的。

以下代码旨在复制粘贴。Python 对缩进敏感，并且代码格式在 `# Specify source bucket` 和 `# Write copy statement` 语句之后错误地暗示了换行符。

**注意：** AWS Lambda 控制台实现了必须遵循的对齐标记；否则，会发生缩进错误。

```python
import time
import json
import boto3

s3_client = boto3.client('s3')

##### lambda function to copy file from one s3 bucket to another s3 bucket
def lambda_handler(event, context):
    # Specify source bucket
    source_bucket_name = event['Records'][0]['s3']['bucket']['name']
    # Get file that has been uploaded
    file_name = event['Records'][0]['s3']['object']['key']
    # Specify destination bucket – this must be changed as AWS S3 bucket names are global in scope
    destination_bucket_name = 'btsdc-test-bucket'
    # Specify from where file needs to be copied
    copy_object = {'Bucket': source_bucket_name, 'Key': file_name}
    # Write copy statement
    s3_client.copy_object(CopySource=copy_object, Bucket=destination_bucket_name, Key=file_name)
    return {
        'statusCode': 200,
        'body': json.dumps('File has been Successfully Copied')
    }
```

然后点击 **部署**。

将文件上传到 `btsdc-ingest-bucket`，并检查它们是否出现在 `btsdc-test-bucket` 中。我们还可以从目标 S3 存储桶下载文件，以检查文件是否正确复制。

删除 `btsdc-ingest-bucket` 和 `btsdc-test-bucket` 中的文件。

#### 提取文件内容

本节内容本身可能扩展成一本书。编写代码示例的一个挑战是，既要将内容控制在易于管理的篇幅内，又要传达足够的信息来告知和武装读者。这简直是一项不可能的任务！

让我们从研究 Amazon Textract 开始，这是一个文件处理工具。其文档位于 [`boto3.amazonaws.com/v1/documentation/api/latest/reference/services/textract.xhtml#Textract.Client.analyze_document`](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/textract.xhtml%2523Textract.Client.analyze_document)。请注意，Textract 有两种操作模式：同步模式适用于小文件，异步模式适用于大文件。在本章中，我们将研究使用 `textract.analyze_document` 的同步操作。文档位于 [`docs.aws.amazon.com/textract/latest/dg/analyzing-document-text.xhtml`](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-text.xhtml)，同时将其与我们的 S3 复制代码集成。

我承认。以下代码并非全部由我编写。它基于 Snowflake 公司的 Saurin Shah 友好提供和允许使用的代码，并进行了扩展以展示“可能的艺术”，同时为减少篇幅而删除了注释和空行，敬请谅解。附带的文件包含完整版本。

通过将以下代码剪切并粘贴到 Lambda 函数体中，然后进行部署。测试应该很简单。将一个 PNG 或 JPG 文件上传到你的 S3 摄取存储桶，如果一切正常，一个包含所有文本的 JSON 文件将出现在 S3 输出存储桶中。



```python
import time
import pathlib
import json
import boto3
s3_client         = boto3.client('s3')
json_return_array = [ ]
def textract_analyze_document(source_bucket_name, file_name):
doc_client = boto3.client('textract')
response = doc_client.analyze_document(Document={'S3Object': { 'Bucket': source_bucket_name, 'Name': file_name}}, FeatureTypes=["TABLES"])
blocks = response['Blocks']
key_map = {}
value_map = {}
block_map = {}
for block in blocks:
block_id = block['Id']
block_map[block_id] = block
if block['BlockType'] == "KEY_VALUE_SET":
if 'KEY' in block['EntityTypes']:
key_map[block_id] = block
else:
value_map[block_id] = block
elif block['BlockType'] == "LINE":
key_map[block_id] = block
return key_map, value_map, block_map
def find_value_block(key_block, value_map):
value_block = {}
for relationship in key_block['Relationships']:
if relationship['Type'] == 'VALUE':
for value_id in relationship['Ids']:
value_block = value_map[value_id]
return value_block
def get_kv_relationship(key_map, value_map, block_map):
kvs = {}
for block_id, key_block in key_map.items():
value_block = find_value_block(key_block, value_map)
key = get_text(key_block, block_map)
val = get_text(value_block, block_map)
kvs[key] = val
return kvs
def get_text(result, blocks_map):
text = ''
if 'Relationships' in result:
for relationship in result['Relationships']:
if relationship['Type'] == 'CHILD':
for child_id in relationship['Ids']:
word = blocks_map[child_id]
if word['BlockType'] == 'WORD':
text += word['Text'] + ' '
if word['BlockType'] == 'SELECTION_ELEMENT':
if word['SelectionStatus'] == 'SELECTED':
text += 'X '
return text
def lambda_handler(event, context):
source_bucket_name = event['Records'][0]['s3']['bucket']['name']
file_name = event['Records'][0]['s3']['object']['key']
target_bucket_name='btsdc-test-bucket'
file_extension = pathlib.Path(file_name).suffix
file_extension = file_extension.lower()
copy_object = {'Bucket':source_bucket_name, 'Key':file_name}
if file_extension == '.png' or file_extension == '.jpg':
key_map, value_map, block_map = textract_analyze_document(source_bucket_name, file_name)
kvs = get_kv_relationship(key_map, value_map, block_map)
json_return_array.append(kvs)
json_return_string = json.dumps({"data" : json_return_array})
s3_client.put_object(Bucket = target_bucket_name, Body = json_return_string, Key = file_name + '.json')
s3_client.copy_object(CopySource = copy_object, Bucket = target_bucket_name, Key=file_name)
s3_client.delete_object(Bucket = source_bucket_name, Key=file_name)
return {
'statusCode': 200,
'body': json.dumps('File has been Successfully Copied')
}
```

#### 映射为 JSON

将我们的 PNG 文档转换为 JSON 后，我们可以使用本章开头描述的**半结构化数据集成模式**将内容摄取到 Snowflake 中。

```
LIST @TEST.public.json_stage;
SELECT $1 FROM @TEST.public.json_stage/test_json.png.json;
```

有一点需要注意。在测试过程中，我们遇到了以下错误：

Invalid UTF8 detected in string '"0xA3": "",' File `test_json.png.json`, line 38, character 1, row 37, column `"TRANSIENT_STAGE_TABLE"["$1":1]`.

修复方法是删除 JSON 中有问题的行（第 38 行），然后重新加载并重试。

你还可能会发现，在上传之前，有必要将文件加载到 [`https://jsonformatter.org`](https://jsonformatter.org) 并保存输出结果。

数据可访问后，后续处理就交给你了。

#### 故障排除

如果文件没有被复制过来，请导航到 **Lambda** ➤ **Functions** ➤ `file_to_json` ➤ **Monitor** ➤ **Logs**。点击“在 CloudWatch 中查看日志”选项，这将打开一个新的浏览器标签页，按日期顺序显示所有可用的日志流，最新的排在最前面。刷新后，点击最新的日志，其中会显示类似于图 10-13 所示的信息。请注意，示例显示的是两次 Lambda 调用，第一次失败了，最近第二次调用成功了。

![](img/521073_1_En_10_Fig13_HTML.png)

图 10-13 CloudWatch 示例输出

通过展开每个包含 Lambda 错误行和原因的部分，可以找到更多信息，如图 10-14 所示。

![](img/521073_1_En_10_Fig14_HTML.png)

图 10-14 CloudWatch 错误示例

### SQL 集成

上一节演示了如何在收到文件时自动处理并将其转换为 JSON。本章将构建 Snowflake 所需的所有功能，以便暂存 JSON 并与之交互。现在，让我们专注于使用 SQL 直接访问存储在 S3 上的文件内容。为此，我们必须创建一个**外部函数**来调用远程服务，在我们的示例中是一个 AWS Python Lambda，使用 API 集成，相关文档位于 [`https://docs.snowflake.com/en/sql-reference/sql/create-api-integration.xhtml%2523for-amazon-api-gateway`](https://docs.snowflake.com/en/sql-reference/sql/create-api-integration.xhtml%2523for-amazon-api-gateway) 和 [`https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws.xhtml`](https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws.xhtml)。请注意其中非常有帮助的内嵌 YouTube 教程。

远程服务必须暴露一个 HTTPS 端点，并且能够接收和返回单个 JSON 记录。图 10-15 展示了提议的方法，其中 (1) 代表我们交付到 S3 的文件；(2) 是我们新的 Lambda 函数，用于提取文件内容；(3) 将远程服务端点映射到 Snowflake；(4) 外部函数和 SQL 调用，用于提取文件内容。

![](img/521073_1_En_10_Fig15_HTML.png)

图 10-15 远程服务和 API 集成

#### 跟踪模板

我们填写从 [`https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-planning.xhtml%2523preparing-to-use-the-aws-management-console`](https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-planning.xhtml%2523preparing-to-use-the-aws-management-console) 复制的以下模板。你可能还希望将此模板添加到为每个创建的外部函数准备的辅助文档中。

注意：使用该模板可以节省时间并避免故障排除和返工。我可是经历过教训的！

```
===========================================================================
================ 跟踪工作表：AWS 管理控制台 ===============
===========================================================================
****** 步骤 1：关于 Lambda 函数（远程服务）的信息 *****
您的 AWS 账户 ID: 616701129608
Lambda 函数名称: parse_image
******** 步骤 2：关于 API 网关（代理服务）的信息 ********
新 IAM 角色名称: Snowflake_External_Function
新 IAM 角色 ARN: arn:aws:iam::616701129608:role/Snowflake_External_Function
Snowflake VPC ID（可选）: com.amazonaws.vpce.eu-west-2.vpce-svc-0839061a5300e5ac1
新 API 名称: get_image_content
API 网关资源名称: snowflake_proxy
资源调用 URL: https://8qdfb0w8fh.execute-api.eu-west-2.amazonaws.com/test/snowflake_proxy
方法请求 ARN: arn:aws:execute-api:eu-west-2:616701129608:8qdfb0w8fh/*/POST/snowflake_proxy
API 密钥（可选）: uqkOKvci6OajRNCYXvohX9WTY8HpxGzt5vj9eDHV
*** 步骤 3：关于 API 集成和外部函数的信息 ***
API 集成名称: document_integration
API_AWS_IAM_USER_ARN: arn:aws:iam::321333230101:user/vnki-s-ukst5070
API_AWS_EXTERNAL_ID: GH06274_SFCRole=3_8GebOvugHdY0QcaNVeO5Ki/H2+Q=
外部函数名称: get_image_data
```



#### 创建 Python Lambda 函数

重复图 10-9 和图 10-10 中的步骤，创建一个名为 `parse_image` 的新 Lambda 函数。选择 `Python 3.9` 作为运行时，然后将默认执行角色保留为“创建具有基本 Lambda 权限的新角色”，再单击“创建函数”按钮。大约一分钟后，我们的新函数将如图 10-11 所示。

从 [`https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-sample-synchronous.xhtml#sample-synchronous-lambda-function`](https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-sample-synchronous.xhtml%2523sample-synchronous-lambda-function) 复制粘贴示例代码（如下所示），然后进行部署。这可以证明端到端的配置可以工作，并将在本章后面进行替换。

```python
import json
def lambda_handler(event, context):
    # 200 是表示“ok”的 HTTP 状态码。
    status_code = 200
    # 返回值将包含一个数组的数组（每个输入行对应一个内部数组）。
    array_of_rows_to_return = [ ]
    try:
        # 从名为“event”的输入参数中获取包含输入行的正文。
        event_body = event["body"]
        # 将输入从 JSON 字符串转换为 JSON 对象。
        payload = json.loads(event_body)
        # 这基本上是一个数组的数组。内部数组包含行号以及传递给函数的每个参数的值。
        rows = payload["data"]
        # 对于 JSON 对象中的每个输入行...
        for row in rows:
            # 读取输入行号（输出行号将相同）。
            row_number = row[0]
            # 读取第一个输入参数的值。例如，这可以是数值或字符串，也可以是复合值，例如 JSON 结构。
            input_value_1 = row[1]
            # 读取第二个输入参数的值。
            input_value_2 = row[2]
            # 根据输入组合输出。这个简单的示例仅通过将值收集到数组中来回显输入，该数组将被视为单个 VARIANT 值。
            output_value = ["Echoing inputs:", input_value_1, input_value_2]
            # 将返回的行号和返回值放入一个数组中。
            row_to_return = [row_number, output_value]
            # ...并将该数组添加到主数组中。
            array_of_rows_to_return.append(row_to_return)
        json_compatible_string_to_return = json.dumps({"data" : array_of_rows_to_return})
    except Exception as err:
        # 400 表示某种类型的错误。
        status_code = 400
        # 告诉调用者此函数无法处理什么。
        json_compatible_string_to_return = event_body
    # 返回返回值和 HTTP 状态码。
    return {
        'statusCode': status_code,
        'body': json_compatible_string_to_return
    }
```

现在，使用提供的测试用例测试 Lambda 函数，将其复制粘贴到“测试”选项卡中。然后单击“测试”按钮，之后您可以看到执行结果。使用 CloudWatch 进行调查。

```json
{
"body":
"{ \"data\": [ [ 0, 43, \"page\" ], [ 1, 42, \"life, the universe, and everything\" ] ] }"
}
```

您应该看到“Execution result: succeeded.”。

#### 创建 AWS IAM 角色

现在，我们使用 AWS 管理控制台为 Snowflake 使用配置 IAM 角色。单击 `Roles` ➤ `Create role`。我们的角色用于另一个 AWS 账户，该账户是受信任的实体。选择“AWS account”，并使用您在跟踪模板中记录的账户号（我的账户号是 `616701129608`）。然后单击 `Next` ➤ `Next`。添加一个有意义的名称，例如 `Snowflake_External_Function`，然后点击 `Create role`。

创建完成后，点击新角色并记录 ARN。（我的 ARN 是 `arn:aws:iam::616701129608:role/Snowflake_External_Function`。）

#### 获取 Snowflake VPC 信息

我们现在必须检索与 Snowflake 预置的账户相关的 Snowflake VPC 信息，并将信息记录在我们的跟踪模板中。为此，请从 Snowflake 用户界面发出以下命令。

```sql
USE ROLE accountadmin;
SELECT system$get_privatelink_config();
```

假设尚未配置任何私有链接，并且在 [`https://jsonformatter.org`](https://jsonformatter.org) 处重新格式化后，返回的 JSON 文档应如下所示。

```json
{
"privatelink-account-name": "gh06274eu-west-2.privatelink",
"privatelink-vpce-id": "com.amazonaws.vpce.eu-west-2.vpce-svc-0839061a5300e5ac1",
"privatelink-account-url": "gh06274eu-west-2.privatelink.snowflakecomputing.com",
"regionless-privatelink-account-url": "ewaomog-bx93955.privatelink.snowflakecomputing.com",
"privatelink_ocsp-url": "ocsp.gh06274eu-west-2.privatelink.snowflakecomputing.com",
"privatelink-connection-urls": "[]"
}
```

从中我们将 `privatelink-vpce-id`: `com.amazonaws.vpce.eu-west-2.vpce-svc-0839061a5300e5ac1` 添加到我们的跟踪模板中。请注意，您的信息会有所不同。

#### 创建 API 网关端点

在 AWS 管理控制台中，搜索“API Gateway”并选择该服务。从显示的选项中，找到 `Rest API` 并单击 `Build` 按钮。然后选择 `New API`，此时您将看到设置界面。

输入 API 名称：`get_image_content`。您可以选择填写“描述”字段。将 `Endpoint Type` 设置为 `Regional`，然后单击 `Create API`。

在“方法”界面中，单击 `Actions` 并选择 `Create Resource`。将资源名称设置为 `snowflake_proxy`，然后单击“Create resource”按钮。

接下来，单击 `Actions` 并选择 `Create Method`。从下拉列表中选择 `POST`，然后点击勾选标记。将集成类型保留为 `Lambda Function`。选择“Use Lambda Proxy integration”选项。在 `Lambda Function` 对话框中，输入 `parse_image` 并单击 `Save`。在弹出框中，单击 `OK`。现在界面显示了一个展示请求/响应的示意图。可以忽略此图。

从 `Actions` 下拉菜单中，选择 `Deploy API` 操作。将 `Deployment Stage` 设置为 `[New Stage]`，将阶段名称设置为“test”，然后点击 `Deploy`。

现在可以选择新创建的“test”阶段，树形结构会展开。单击 `POST` 并记录 `Invoke URL`（在我的示例中为 [`https://8qdfb0w8fh.execute-api.eu-west-2.amazonaws.com/test/snowflake_proxy`](https://8qdfb0w8fh.execute-api.eu-west-2.amazonaws.com/test/snowflake_proxy)）。将此 URL 记录在跟踪模板中。请注意，您的 URL 会有所不同。



#### 安全 API 网关代理

点击 Amazon API Gateway ➤ `get_image_content` ➤ POST ➤ 方法请求。接着，点击“授权”中的“编辑”符号，在下拉列表中选择 AWS IAM。点击勾号保存。从“操作”下拉列表中选择“部署 API”操作。将部署阶段设置为“test”，然后点击“部署”。

然后点击“方法执行”并获取 ARN；在我的示例中，它是 `arn:aws:execute-api:eu-west-2:616701129608:8qdfb0w8fh/*/POST/snowflake_proxy`。将其记录在追踪模板中。请注意，你的信息会有所不同。

在屏幕左侧，选择“资源策略”，并粘贴来自文档的示例资源策略，文档地址为 [`docs.snowflake.com/en/sql-reference/external-functions-creating-aws-ui-proxy-service.xhtml#secure-your-amazon-api-gateway-endpoint`](https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-ui-proxy-service.xhtml%2523secure-your-amazon-api-gateway-endpoint)。

将 `<12-digit-number>` 替换为你的 AWS 账户 ID，在我们的示例中为 `616701129608`。将 `<external_function_role>` 替换为 `Snowflake_External_Function`。然后将 `<method_request_ARN>` 替换为你的方法执行 ARN。

以下代码使用我的设置；你的信息会有所不同。

```
{
"Version": "2012-10-17",
"Statement":
[
{
"Effect": "Allow",
"Principal":
{
"AWS": "arn:aws:sts::616701129608:assumed-role/Snowflake_External_Function/snowflake"
},
"Action": "execute-api:Invoke",
"Resource": "arn:aws:execute-api:eu-west-2:616701129608:8qdfb0w8fh/*/POST/snowflake_proxy"
}
]
}
```

在点击顶部栏中的 `get_image_content` 之前，先点击“保存”按钮。点击“操作” ➤ “部署 API”。在部署阶段，选择“test”，然后点击“部署”。

#### Snowflake API 集成

在本节中，我已经替换了来自我 AWS 账户的值；你的信息会有所不同，必须进行替换。

##### 创建 API 密钥

本节仅为完整性而包含。你可能不需要 API 密钥，但如果你的组织需要 API 密钥，以下是创建方法。文档地址为 [`docs.snowflake.com/en/sql-reference/external-functions-security.xhtml#using-the-api-key-option-in-create-api-integration`](https://docs.snowflake.com/en/sql-reference/external-functions-security.xhtml%2523using-the-api-key-option-in-create-api-integration)。

从 AWS 管理控制台，导航到 API Gateway ➤ `get_image_content`，在左侧面板中选择“API 密钥” ➤ “操作” ➤ “创建 API 密钥”。

在“名称”对话框中，输入 `get_image_content_key`。将 API 密钥设置为“自动生成”，并可选择添加描述，然后点击“保存”。

要查看生成的密钥，请导航到 API Gateway ➤ `get_image_content`。在左侧面板中选择“API 密钥” ➤ `get_image_content_key` ➤ “API 密钥” ➤ “显示”。我的密钥如下所示：`uqkOKvci6OajRNCYXvohX9WTY8HpxGzt5vj9eDHV`。将其添加到追踪模板中。

导航到 API Gateway ➤ `get_image_content`，在左侧面板中选择“资源” ➤ “方法请求” ➤ “设置” ➤ “需要 API 密钥”。确保其设置为“true”。如果不是，请编辑并点击复选框，然后点击“操作” ➤ “部署 API”。

AWS 文档地址为 [`docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-setup-api-key-with-console.xhtml`](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-setup-api-key-with-console.xhtml)。

##### 创建 API 集成

API 集成存储有关 HTTPS 代理服务的信息。我们创建 API 集成以访问已创建的 Lambda 函数。

```
USE ROLE accountadmin;
```

在线视频教程中未涵盖 AWS API 密钥的使用，因此有了前面这一节。API 密钥部分在以下命令中被注释掉，作为占位符。你的 API 密钥与我的会有所不同。

定义我们的 API 集成——`document_integration`。

```
CREATE OR REPLACE API INTEGRATION document_integration
API_PROVIDER         = aws_api_gateway
API_AWS_ROLE_ARN     = 'arn:aws:iam::616701129608:role/Snowflake_External_Function'
//API_KEY              = 'uqkOKvci6OajRNCYXvohX9WTY8HpxGzt5vj9eDHV'
ENABLED              = TRUE
API_ALLOWED_PREFIXES = ('https://8qdfb0w8fh.execute-api.eu-west-2.amazonaws.com/test/snowflake_proxy');
```

正如我们所料，在创建新集成时，必须建立信任关系，为此我们需要一些信息。

```
DESC INTEGRATION document_integration;
```

在追踪模板中记录这些设置。你的信息会有所不同。

- `API_AWS_IAM_USER_ARN`：`arn:aws:iam::321333230101:user/vnki-s-ukst5070`
- `API_AWS_EXTERNAL_ID`：`GH06274_SFCRole=3_8GebOvugHdY0QcaNVeO5Ki/H2+Q=`

#### 建立信任关系

在 AWS 管理控制台中，导航到 IAM 并选择已创建的 `Snowflake_External_Function` 角色。选择“信任关系”选项卡，然后点击“编辑信任策略”。将 AWS ARN 替换为你的 `API_AWS_IAM_USER_ARN`。展开 Condition 方括号，以包含花括号内显示的以下文本 `{"StringEquals": {"sts:ExternalId": "GH06274_SFCRole=3_8GebOvugHdY0QcaNVeO5Ki/H2+Q="}}`：并替换为你的 `API_AWS_EXTERNAL_ID`。以下显示了我的信息。

```
{
"Version": "2012-10-17",
"Statement": [
{
"Effect": "Allow",
"Principal": {
"AWS": "arn:aws:iam::321333230101:user/vnki-s-ukst5070"
},
"Action": "sts:AssumeRole",
"Condition": {"StringEquals": {"sts:ExternalId": "GH06274_SFCRole=3_8GebOvugHdY0QcaNVeO5Ki/H2+Q="}}
}
]
}
```

然后点击“更新策略”按钮。如果我们稍后更新 API 集成，信任关系也需要更新。

#### 创建 Snowflake 外部函数

更新信任关系后，我们可以创建我们的 `get_image_data` 外部函数。

```
CREATE OR REPLACE EXTERNAL FUNCTION get_image_data ( n INTEGER, v VARCHAR )
RETURNS VARIANT
API_INTEGRATION = document_integration
AS 'https://8qdfb0w8fh.execute-api.eu-west-2.amazonaws.com/test/snowflake_proxy';
```

#### 调用外部函数

我们可以通过为 INTEGER 和 VARCHAR 参数传入适当的值来测试函数。

```
SELECT get_image_data ( 1, 'name' );
```

针对我们的下一节内容。

```
GRANT USAGE ON FUNCTION get_image_data(INTEGER, VARCHAR) TO ROLE sysadmin;
```

成功的响应是回显输入参数，如图 10-16 所示。

![](img/521073_1_En_10_Fig16_HTML.jpg)

图 10-16  
成功的 Lambda 调用



#### 部署 Lambda 图像函数

本节将修改 `parse_image` 函数，使其能够从图像文件中抓取内容。

我们将证明，可以以系统管理员（sysadmin）身份执行现有的外部函数，并返回与图 10-16 相同的结果。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
SELECT get_image_data ( 1, 'name' );
```

在 **AWS 管理控制台** 中，导航至 `parse_image` 函数。如果你已对模板代码进行了修改，建议在部署此代码前先保存副本。请注意，为了减少篇幅，代码中的空格和注释已被移除。

```python
import time
import json
import boto3
from urllib.request import urlopen

def textract_analyze_document(contents):
    doc_client = boto3.client('textract')
    response = doc_client.analyze_document(Document={'Bytes': contents}, FeatureTypes=["FORMS"])
    blocks = response['Blocks']
    key_map = {}
    value_map = {}
    block_map = {}
    for block in blocks:
        block_id = block['Id']
        block_map[block_id] = block
        if block['BlockType'] == "KEY_VALUE_SET":
            if 'KEY' in block['EntityTypes']:
                key_map[block_id] = block
            else:
                value_map[block_id] = block
        elif block['BlockType'] == "LINE":
            key_map[block_id] = block
    return key_map, value_map, block_map

def find_value_block(key_block, value_map):
    value_block = {}
    for relationship in key_block['Relationships']:
        if relationship['Type'] == 'VALUE':
            for value_id in relationship['Ids']:
                value_block = value_map[value_id]
    return value_block

def get_kv_relationship(key_map, value_map, block_map):
    kvs = {}
    for block_id, key_block in key_map.items():
        value_block = find_value_block(key_block, value_map)
        key = get_text(key_block, block_map)
        val = get_text(value_block, block_map)
        kvs[key] = val
    return kvs

def get_text(result, blocks_map):
    text = ''
    if 'Relationships' in result:
        for relationship in result['Relationships']:
            if relationship['Type'] == 'CHILD':
                for child_id in relationship['Ids']:
                    word = blocks_map[child_id]
                    if word['BlockType'] == 'WORD':
                        text += word['Text'] + ' '
                    if word['BlockType'] == 'SELECTION_ELEMENT':
                        if word['SelectionStatus'] == 'SELECTED':
                            text += 'X '
    return text

def lambda_handler(event, context):
    array_of_rows_to_return = [ ]
    event_body = event["body"]
    payload = json.loads(event_body)
    rows = payload["data"]
    for row in rows:
        row_number    = row[0]
        param_1       = row[1]
        presigned_url = row[2]
        contents = urlopen(presigned_url).read()
        key_map, value_map, block_map = textract_analyze_document(contents)
        kvs = get_kv_relationship(key_map, value_map, block_map)
        row_to_return = [row_number, kvs]
        array_of_rows_to_return.append(row_to_return)
    json_compatible_string_to_return = json.dumps({"data" : array_of_rows_to_return})
    return {
        'statusCode': 200,
        'body': json_compatible_string_to_return
    }
```

#### 分配 IAM 策略

我们必须为 `parse_image` 分配权限，使其能够访问 S3 存储桶 `btsdc-json-bucket` 并使用 Textract 服务。我们之前已经实现过类似的权限分配。首先，编辑 `test_policy` 策略。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "VisualEditor0",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObjectVersion",
        "s3:DeleteObject",
        "s3:GetObjectVersion",
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::*"
    },
    {
      "Sid": "VisualEditor1",
      "Effect": "Allow",
      "Action": [
        "textract:DetectDocumentText",
        "textract:StartDocumentTextDetection",
        "textract:StartDocumentAnalysis",
        "textract:AnalyzeDocument",
        "textract:GetDocumentTextDetection",
        "textract:GetDocumentAnalysis"
      ],
      "Resource": "*"
    }
  ]
}
```

点击“查看策略（Review policy）”按钮，然后保存更改。系统可能会提示您删除旧版本的 `test_policy`。

接下来，附加策略。导航至 **IAM** ➤ **角色（Roles）** ➤ **Snowflake_External_Function** ➤ **添加权限（Add permissions）** ➤ **附加策略（Attach policies）**。您可能还会发现一个为 `parse_image` 创建的默认角色，名称类似于 `parse_image-role-eu6asv26`，应该将 `test_policy` 策略附加到该角色上。

勾选 `test_policy` 的复选框，然后点击“附加策略（Attach policies）”按钮。不要忘记检查策略是否已成功附加。导航至 **IAM** ➤ **角色（Roles）** ➤ **Snowflake_External_Function**，检查 `test_policy` 是否出现在“权限策略（Permissions policies）”部分。

#### 调用 Lambda 图像函数

让我们复用 `btsdc-json-bucket` 存储桶；你的 S3 存储桶名称会不同。将一个 PNG 文件上传到对应的 S3 存储桶，然后在 Snowflake 工作区中根据需要刷新阶段（stage），并确保该文件可见。

```sql
ALTER STAGE TEST.public.json_stage REFRESH;
SELECT * FROM DIRECTORY ( @TEST.public.json_stage );
SELECT * FROM v_strm_test_public_json_stage;
```

`get_presigned_url` 函数存在一个限制：它必须使用完全限定的字面阶段名称，该名称被声明为一个对象，而不能通过带引号的字符串传递。更多信息，请参阅文档 [`docs.snowflake.com/en/sql-reference/functions/get_presigned_url.xhtml#get-presigned-url`](https://docs.snowflake.com/en/sql-reference/functions/get_presigned_url.xhtml%2523get-presigned-url)。

现在，我们使用 `get_presigned_url` 函数来调用 `parse_image`。将 `<your_file_here>` 替换为已加载到 `btsdc-json-bucket` 存储桶中的文件。

```sql
SELECT get_image_data(0, get_presigned_url(@TEST.public.json_stage, get_relative_path(@TEST.public.json_stage, 's3://btsdc-json-bucket/.png')));
```

图 10-17 显示了预期结果，你的结果会有所不同，并且地址已被有意留空。

![](img/521073_1_En_10_Fig17_HTML.jpg)

图 10-17 示例：从 PNG 到 JSON

返回的 JSON 文档包含字段和值，但由于 Textract 的处理方式，并非所有的键/值对都会被返回。完整的解释超出了本章的范围，但简而言之，图像中的文本在提取之前会被边界框限定，返回的是每个边界框内的内容。请检查返回的 JSON 以获取信息。请注意，尾随空格对于匹配特定字段很重要。

在下面的代码示例中，将 `<your_string>` 替换为要搜索的文本，将 `<your_file_here>` 替换为已加载到 `btsdc-json-bucket` 存储桶中的文件。

```sql
SELECT parse_json(get_image_data(0, get_presigned_url(@TEST.public.json_stage, relative_path))):""::string
FROM   v_strm_test_public_json_stage
WHERE  relative_path = '.png';
```

#### 自动化

我们的下一步是自动化文档 JSON 提取和解析过程，这是一个留给你运用流（streams）和任务（tasks）知识来完成的任务。

#### 监控

在 **AWS 管理控制台** 中，导航至 **CloudWatch** ➤ **日志组（Log groups）**，您会看到 `/aws/lambda/parse_image` 日志组。点击它以显示最新的日志。

请注意，上游错误（即那些未导致 Lambda 被调用的错误）不会被记录。只有 Lambda 调用会创建日志条目，但这些调用本身不一定成功。




#### 故障排除

在编写代码时，难免会遇到需要修复问题的情况。在创建此示例的过程中，我就犯过几个错误，因此我建议使用追踪模板。有一个“陷阱”尤其值得注意：在“方法请求”（Method Request）设置中，我忘记重新部署 `Actions ➤ Deploy API`。这个操作很容易被忽略。之后，我又遇到了一个与 API 密钥相关的错误。详情请参见 [`https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-troubleshooting.xhtml#request-failed-for-external-function-ext-func-with-remote-service-error-403-message-forbidden`](https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-troubleshooting.xhtml%2523request-failed-for-external-function-ext-func-with-remote-service-error-403-message-forbidden)，其解决方案是在 `方法请求`（Method Request）中禁用 API 密钥。

最后遇到的错误与 `Lambda` 服务无权访问 `Textract` 有关，具体来说是 `analyze_document` 权限，这已在 `CloudWatch` 日志中确认。解决方法是为 `Lambda` 函数添加一个包含相应权限的策略。

以下文档提供了常见问题的解决方案：[`https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-troubleshooting.xhtml#troubleshooting-external-functions-for-aws`](https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-troubleshooting.xhtml%2523troubleshooting-external-functions-for-aws)。

针对 AWS 特有问题的处理，请参阅 [`https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-troubleshooting.xhtml#label-external-functions-creating-aws-troubleshooting`](https://docs.snowflake.com/en/sql-reference/external-functions-creating-aws-troubleshooting.xhtml#label-external-functions-creating-aws-troubleshooting)。

#### 清理

除了使用清理脚本来删除我们的测试代码外，我们还应该定期清理上传到暂存区的冗余文件，请谨记每个文件都会产生存储费用。

```
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
DROP TASK     task_load_test_data;
DROP DATABASE test;
USE ROLE      accountadmin;
DROP STORAGE INTEGRATION json_integration;
DROP API INTEGRATION document_integration;
REVOKE EXECUTE TASK ON ACCOUNT FROM ROLE sysadmin;
```

### 总结

本章介绍了半结构化数据，重点讲解了 `JSON` 格式，以及如何将示例文件加载到 Snowflake 的 `VARIANT` 数据类型中。我们讨论了处理大于 16 MB 源文件的技术。请注意，`VARIANT` 类型能接受的最大大小为 16 MB。

鉴于半结构化数据自包含且结构复杂的特点，我们利用物化视图将其规范化为更易于理解的格式，从而自然地与我们关系型格式的数据模型进行集成。本章还提供了直接查询物化视图创建过程的用例总结。在讨论半结构化数据摄入的自动化之前，我们探讨了物化视图的局限性。

接着，我们进入非结构化数据的领域，探索了陌生的地带：深入 AWS 管理控制台，配置一个 Python lambda 函数来自动调用 `Lambda` 函数，并对图像文件进行复制和处理，将其转换为 `JSON` 格式，从而展示了将非结构化图像文件转换为半结构化格式的能力。

我们的下一个示例提供了一个“hello world”风格的 `Lambda` 函数，作为一个可通过 Snowflake 访问的外部过程。使用 `SQL` 证明端到端连接并非易事。然后，我们改进了现有的 `Lambda` 函数，使其能够从图像文档中抓取内容，证明我们可以将图像文件转换为 `JSON` 文档（尽管受到 Amazon Textract 的一些限制），然后使用 `SQL` 提取特定的键值对。我将自动化工作留作练习供您使用流（streams）和任务（tasks）来实现。

在处理了半结构化和非结构化数据之后，我们接下来将探讨查询优化器和性能调优。

