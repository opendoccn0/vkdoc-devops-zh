# 7. 数据摄取

本章将介绍一些常见的配置、工具和摄取模式，随后会扩展我们的脚本，以便提供可供即时和未来使用的样本代码生成器。之前的章节探讨了如何保护我们的账户，并利用历史数据监控安全设置，从而提供健壮的机制，以便能够完全恢复到任意时间点。通过编写脚本，你已经熟悉了一些实现模式，我们将在此基础上进一步构建。但熟能生巧，根据个人经验，我发现犯错是极其容易的。在编写前一章时，我就在代码中发现了一个（小）错误，而它已经潜伏了太久。

请确保你的 AWS 账户是使用关键业务版创建的。这里的示例依赖于关键业务版的功能。否则，请使用不同的电子邮件地址重新注册，并选择关键业务选项。你可以在 [`https://signup.snowflake.com`](https://signup.snowflake.com) 进行注册。

本章遵循第 3 章所涵盖的内容，并假设我们的云服务提供商（CSP）是 AWS。注册新的 AWS 账户需要手机号码和借记卡信息。最后一步是设置账户类型和账单选项。只需选择所需的选项即可。我使用了 AWS 免费套餐。确认信息将通过电子邮件发送，在预置 AWS 账户期间需要几分钟时间。收到确认后，以 root 身份登录你的 AWS 账户，此时你应该会看到 AWS 管理控制台。

我们还将使用 SnowSQL。更多信息请访问 [`https://docs.snowflake.com/en/user-guide/snowsql-install-config.xhtml`](https://docs.snowflake.com/en/user-guide/snowsql-install-config.xhtml)。

完成本章提供的示例并非易事，因为会引入一些新概念和 AWS 管理控制台。同样，篇幅所限，无法提供完整的脚本演练和每个步骤的屏幕截图。相反，应参考上下文链接的 Snowflake 文档以获取最新信息。请注意，如果出现问题，Snowflake 支持团队也可能提供帮助。

我们不进行完整演练还有另一个原因。你的组织可能对密钥管理和 S3 存储桶安全有默认策略，其实现步骤可能与 Snowflake 文档中阐述的有所不同。

> **注意**
>
> 在撰写本文时，Snowflake 文档中的 AWS 管理控制台屏幕截图与实际的 AWS 管理控制台并不相符。

### 安全连接

无论何时与 Snowflake 建立连接，也无论连接类型如何，Snowflake 都会将连接转换为 HTTPS SSL TLS1.2，从而使连接安全且加密。但是，通过该连接传输的数据并不总是保证加密的。在某些用例中，例如使用用户界面将文件加载到内部暂存区时，Snowflake 也会在传输前对文件进行加密。

为免存疑，文件压缩并非加密。本章后面部分，你会看到对 GZIP（一种文件压缩工具）的引用。

### Snowflake 与 CSP 的互联

AWS 账户与 Snowflake 之间的安全连接并非必需，但作为维护我们安全态势的最佳实践而被提出。你可能希望根据第 4 章确立的原则来制定安全要求，以强制要求 CSP 账户与 Snowflake 之间建立安全连接。

> **注意**
>
> 功能和特性会定期增强；请查阅文档。

对于 Snowflake 与 CSP 之间的各种形式的互联，可以建立多个连接。例如，从单个 Snowflake 账户，可能有多个到不同 AWS 账户的 PrivateLink 连接。

#### AWS PrivateLink

第 4 章也讨论了 AWS PrivateLink。更多信息请访问 [`https://docs.snowflake.com/en/user-guide/admin-security-privatelink.xhtml`](https://docs.snowflake.com/en/user-guide/admin-security-privatelink.xhtml)。配置 PrivateLink 可能存在问题。首先，请参考故障排除指南，网址为 [`https://community.snowflake.com/s/article/AWS-PrivateLink-and-Snowflake-detailed-troubleshooting-Guide`](https://community.snowflake.com/s/article/AWS-PrivateLink-and-Snowflake-detailed-troubleshooting-Guide)。

图 7-1 说明了 Direct Connect 和 PrivateLink 如何实现本地环境与我们的 Snowflake 账户之间的连接。这些连接是连接到我们 AWS 账户的虚拟私有云（VPC）。

![](img/521073_1_En_7_Fig1_HTML.jpg)

本地与 Snowflake 账户之间的连接流程图。一个由本地、AWS 账户和 Snowflake 组成的线性链条，通过标有“Direct Connect”和“Private Link”的双向箭头连接。

**图 7-1** 安全网络示意图

#### Azure Private Link

Snowflake 与 Azure 之间的安全通信通过 Private Link 实现，详情请访问 [`https://docs.snowflake.com/en/user-guide/privatelink-azure.xhtml`](https://docs.snowflake.com/en/user-guide/privatelink-azure.xhtml)。配置 Private Link 可能存在问题。首先，请参考故障排除指南，网址为 [`https://community.snowflake.com/s/article/Azure-Private-Link-and-Snowflake-detailed-troubleshooting-Guide`](https://community.snowflake.com/s/article/Azure-Private-Link-and-Snowflake-detailed-troubleshooting-Guide)。

#### GCP Private Service Connect

Snowflake 与 GCP 之间的安全通信通过 GCP Private Secure Connect 实现，详情请访问 [`https://docs.snowflake.com/en/user-guide/private-service-connect-google.xhtml#label-gcp-psc-considerations`](https://docs.snowflake.com/en/user-guide/private-service-connect-google.xhtml%2523label-gcp-psc-considerations)。

### 处理数据文件

在深入探讨这个主题之前，我们先了解一下：加载数据时，我们可能需要执行某些操作，例如自动移除标头记录、将记录分隔符设置为特定字符，或定义属性缺失时的默认行为。现在，我来介绍 Snowflake 文件格式对象。相关文档在 [`https://docs.snowflake.com/en/sql-reference/sql/create-file-format.xhtml`](https://docs.snowflake.com/en/sql-reference/sql/create-file-format.xhtml) 中。

声明文件格式可以让我们在自动化文件加载时指定行为并设置默认行为。后续会详细说明，但现在先来看一个示例。

```sql
USE ROLE     sysadmin;
USE DATABASE TEST;
USE SCHEMA   public;
CREATE OR REPLACE FILE FORMAT TEST.public.test_pipe_format
TYPE                = CSV
FIELD_DELIMITER     = '|'
SKIP_HEADER         = 1
NULL_IF             = ( 'NULL', 'null' )
EMPTY_FIELD_AS_NULL = TRUE
SKIP_BLANK_LINES    = TRUE;
```

我们刚才做了什么？这个指定的文件格式与 [`https://docs.snowflake.com/en/sql-reference/sql/create-file-format.xhtml#examples`](https://docs.snowflake.com/en/sql-reference/sql/create-file-format.xhtml#examples) 中的格式几乎相同，只是增加了一个参数用于忽略且不加载任何空行，并且移除了压缩选项。声明了文件格式后，我们就可以在 `STAGE` 声明中使用它，这将在本章后面看到。

我们可能需要检查文件格式，以确保行为符合预期。

```sql
SHOW FILE FORMATS LIKE 'test_pipe_format';
```

图 7-2 显示了输出结果。

![](img/521073_1_En_7_Fig2_HTML.png)

文件格式输出截图。顶部的导航栏突出了结果。其下方是一个搜索框，右侧有下载和复制按钮。主屏幕包含一个 9 列 1 行的表格。列标题如下：行、创建时间、名称、数据库名称、模式名称、类型、所有者、备注和格式选项。

图 7-2

文件格式输出

点击 `format_options` 可查看详细信息。图 7-3 显示压缩设置为 `AUTO`。

![](img/521073_1_En_7_Fig3_HTML.jpg)

一个文件格式详细信息的示例代码，以 `type: C S V, record underscore delimiter: field underscore delimiter` 等开头。

图 7-3

文件格式详细信息

我们可以选择更改默认设置。正如你稍后将看到的，使用压缩可以节省存储成本，但任何未加载的文件在使用前都需要解压缩。

### 外部存储

有多种方式可以将数据导入 Snowflake，其中一些将在后面讨论。本节将探讨 Snowflake 如何与外部存储交互。图 7-4 中的（简化）图表说明了关键点。

![](img/521073_1_En_7_Fig4_HTML.jpg)

Snowflake 与外部存储之间关系的示意图。云区域包含 AWS 账户和账户。左右箭头分别标有存储集成和信任关系，连接着它们。AWS 账户包含 S3 安全策略和 S3 存储桶/外部存储。

图 7-4

AWS 存储集成

你可能想知道为什么我们需要使用外部暂存区。我们不能使用内部暂存区吗？S3 存储桶的目的是什么？

使用云应用程序时，你必须以不同的方式思考。要使用内部暂存区，应用程序、进程和工具必须直接连接到 Snowflake。这意味着需要打开网络策略，然后建立连接——这会引入风险。使用链接到我们 AWS 账户上托管 S3 存储的外部暂存区，可以提供额外的安全性和灵活性。例如，使用 AWS 提供的组件与 S3 存储桶交互，可以实现自动数据复制，或者在文件落地时生成事件。

连接性并不局限于单个 AWS 账户集成到我们的 Snowflake 账户。我们可能有多个 CSP 账户连接到一个 Snowflake 账户，从而按地理区域或功能来隔离数据源和摄取。

存储集成文档在 [`https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration.xhtml#option-1-configuring-a-snowflake-storage-integration-to-access-amazon-s3`](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration.xhtml%2523option-1-configuring-a-snowflake-storage-integration-to-access-amazon-s3) 中。

#### 第 1 步：创建 IAM 角色和策略

使用 AWS 管理控制台搜索 IAM（身份与访问管理），并创建一个新策略和角色。您需要提供 AWS 账户 ID。点击屏幕右上角的账户名称。为了展示 S3 存储桶的名称，我使用了 `btsdc-test-bucket`。但 S3 存储桶名称是全球唯一的，所有 AWS 账户共享同一个命名空间；因此，您必须使用一个唯一的名称。然后，更新以下代码中的所有相关引用。

> **注意：** 避免在 AWS 名称中使用下划线。

从左侧菜单中，选择**策略** > **创建策略**。IAM 屏幕将会出现，类似于图 7-5 所示。

![](img/521073_1_En_7_Fig5_HTML.jpg)

*IAM 屏幕截图。左侧文字显示“IAM”，其下方是搜索栏。用户组、用户、角色和策略列在访问管理下。右侧文字显示“策略”，并附有刷新和创建策略的按钮，以及一个操作下拉菜单。其下方是一个用于按属性或名称筛选策略的搜索框。*

**图 7-5** – IAM 策略（摘录）

清单 7-1 显示了需要修改的 JSON 策略。只需将清单 7-1 复制并粘贴到新策略中即可。由于 S3 存储桶是唯一的，请将 `btsdc-test-bucket` 重命名为您选择的 S3 存储桶名称，以防止命名空间冲突。

```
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
"Resource": "arn:aws:s3:::btsdc-test-bucket/*"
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

*清单 7-1 – 策略 JSON*

策略修改完成后，请进行审查。添加您选择的文本描述，然后完成配置。

从左侧菜单中，选择**角色** > **创建角色**。IAM 屏幕将会出现，类似于图 7-6 所示。

![](img/521073_1_En_7_Fig6_HTML.jpg)

*IAM 角色截图。左侧文字显示“IAM”，其下方是搜索栏；用户组、用户和角色列在访问管理下。右侧文字显示“角色”，并附有刷新、删除和创建角色的按钮。其下方是一个搜索框。角色名称列在“角色名称”标题下，其左侧有一个复选框。*

**图 7-6** – IAM 角色（摘录）

在我们的示例中，我们创建了一个名为 `test_role` 的角色，这会在“摘要”页面上生成一个新的 ARN 角色，如图 7-7 所示。

![](img/521073_1_En_7_Fig7_HTML.jpg)

*IAM 屏幕截图。左侧文字显示“IAM”，其下方是搜索栏；用户组、用户和角色列在访问管理下。右侧文字显示“test_role”。在测试角色的“摘要”标题下方，列出了创建日期、最后活动、高亮显示的 ARN 以及最大会话时长。*

**图 7-7** – 生成的 ARN（摘录）

复制该 ARN，以供稍后在第 2 步中创建的 Snowflake 存储集成使用。如果您选择了不同的角色名称，请确保存储集成已更新为您的角色名称；否则，尝试访问 S3 存储桶时将认证失败。这是受影响的行。

```
STORAGE_AWS_ROLE_ARN      = 'arn:aws:iam::616701129608:role/test_role'
```

#### 第 2 步：S3 存储桶

我们可以选择分隔数据摄取。实现此目的的一种方法是使用单独的 S3 存储桶。使用浏览器导航到 AWS 管理控制台并搜索 S3。

1.  使用 `btsdc-test-bucket` 或与第 1 步 JSON 部分中使用的相同 S3 标签，单击**创建存储桶**。

2.  单击**创建存储桶**，并验证存储桶是否已正确配置。

3.  在**权限**选项卡中，编辑存储桶策略，如果您的组织提供了策略，则用您本地设置替换该策略。

对于那些正在建设组织基础设施的人员，应运行安全扫描工具以确保 S3 存储桶安全策略符合您组织的策略。

#### 第 3 步：定义存储集成

S3 存储桶配置完成后，让我们将注意力转向 Snowflake。请注意，需要返回到 AWS 账户以建立信任关系。此示例复用了第 5 章中的 `TEST` 数据库。考虑到配置 S3 的自定义特性，请将以下代码视为一个示例，根据您自己的环境进行修改，并将 `btsdc-test-bucket` 重命名为您的 S3 存储桶名称。

```
USE ROLE     accountadmin;
USE DATABASE TEST;
USE SCHEMA   public;
CREATE OR REPLACE STORAGE INTEGRATION test_integration
TYPE                      = EXTERNAL_STAGE
STORAGE_PROVIDER          = S3
ENABLED                   = TRUE
STORAGE_AWS_ROLE_ARN      = 'arn:aws:iam::616701129608:role/test_role'
STORAGE_ALLOWED_LOCATIONS = ( 's3://btsdc-test-bucket/' );
```

我们还可以指定多个 `STORAGE_ALLOWED_LOCATIONS`，包括子目录，以在 S3 中分隔数据集。

除非必要，否则仅运行一次存储集成，因为 `STORAGE_AWS_EXTERNAL_ID` 每次都会更改，从而破坏信任关系。

记住向 `SYSADMIN` 授予使用权限。

```
GRANT USAGE ON INTEGRATION test_integration TO ROLE sysadmin;
```

一旦我们的存储集成创建完成，我们必须检索 Amazon 资源名称（ARN）。执行以下命令以显示该存储集成的 Snowflake 设置，我们将使用其中两个值在第 4 步建立信任关系。

```
DESC INTEGRATION test_integration;
```

请记录命令输出中的以下项目：

- `STORAGE_AWS_IAM_USER_ARN` (`'arn:aws:iam::291942177718:user/6l9v-s-ukst4004'`)
- `STORAGE_AWS_EXTERNAL_ID` (`'VJ59634_SFCRole=3_6tGZNKWx80AtC+qFhlpFiMS1WYE='`)

#### 第 4 步：信任关系

返回 AWS 管理控制台，我们必须编辑角色信任关系，以添加从第 3 步获得的 `STORAGE_AWS_IAM_USER_ARN` 和 `STORAGE_AWS_EXTERNAL_ID` 值。图 7-8 展示了如何编辑信任关系。

![](img/521073_1_En_7_Fig8_HTML.png)

*IAM 角色截图。左侧文字显示“IAM”，其下方是搜索栏；“角色”在访问管理下高亮显示。右侧文字显示“test_role”，带有删除和编辑按钮。下方是测试角色的摘要。在信任关系的“信任实体”下，有一段示例代码和一个“编辑信任策略”按钮。*

**图 7-8** – 编辑信任关系

> **注意：** 每次声明存储集成时，都必须更新信任关系。

清单 7-2 显示了在 JSON 信任关系中设置的参数。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::291942177718:user/6l9v-s-ukst4004"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "VJ59634_SFCRole=3_6tGZNKWx80AtC+qFhlpFiMS1WYE="
        }
      }
    }
  ]
}
```

*清单 7-2 – 更新的信任关系*

### 步骤 5：定义外部暂存区

存储集成就绪后，我们继续创建外部暂存区，它充当 Snowflake 与外部存储提供商之间的接口。在本示例中，即我们的 S3 存储桶。请注意完整的暂存区路径。出于个人偏好，我将系统对象与应用程序模式对象分开，然后为数据库中所有引用的 STAGE 对象设置一个统一的位置。请将 `btsdc-test-bucket` 替换为您的 S3 存储桶名称。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
CREATE OR REPLACE STAGE TEST.public.test_stage
STORAGE_INTEGRATION = test_integration
DIRECTORY           = ( ENABLE = TRUE AUTO_REFRESH = TRUE )
ENCRYPTION          = ( TYPE = 'SNOWFLAKE_SSE' )
URL                 = 's3://btsdc-test-bucket/'
FILE_FORMAT         = TEST.public.test_pipe_format;
```

在 STAGE 声明中，有一些参数不太直观，我提请您的注意，因为它们与第 9 章相关，但目前可以忽略。

- `DIRECTORY` 指定是否向暂存区添加一个目录表，以提供本书后面使用的附加功能，更多解释请参见 [`https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml#directory-table-parameters-directorytableparams`](https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml%2523directory-table-parameters-directorytableparams)。
- `ENCRYPTION` 指定对暂存区中所有文件使用的加密类型。我们在服务器端加密和非结构化文件中使用 `SNOWFLAKE_SSE`。更多解释请参见 [`https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml#internal-stage-parameters-internalstageparams`](https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml%2523internal-stage-parameters-internalstageparams)。
- `URL` 指定用于存储加载和/或卸载文件的外部位置的 URL，更多解释请参见 [`https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml#external-stage-parameters-externalstageparams`](https://docs.snowflake.com/en/sql-reference/sql/create-stage.xhtml%2523external-stage-parameters-externalstageparams)。

通常，我会为每个映射的 S3 子文件夹（如果声明了）创建一个暂存区，以提供物理隔离。因此，每个源数据集的安全性都需要加载，对于卸载到 S3 的数据也同样如此（如果我们的账户安全设置允许）。

### 步骤 6：测试外部存储

所有配置完成后，我们现在应该测试配置，以确保 S3 与 Snowflake 的集成正常工作。要测试，我们必须将文件加载到 S3 存储桶中。任何虚拟数据文件都可以。

**注意**：确保测试文件不包含个人身份信息或其他敏感信息。

使用 AWS 管理控制台，导航到您的 S3 存储桶（我的是 `btsdc-test-bucket`；您的 S3 存储桶名称会不同），然后单击 **Upload**。拖放选项变得可用。将一个文件拖放到浏览器中，然后单击 **Upload**。您的操作应该会成功。

一切顺利的话，我们应该能够通过暂存区看到上传的文件。

```sql
LIST @TEST.public.test_stage;
```

图 7-9 显示我们的测试文件。

![](img/521073_1_En_7_Fig9_HTML.jpg)

*测试文件的屏幕截图。顶部的导航栏突出显示结果。下方是一个搜索框，用于筛选结果，右侧有下载和复制按钮。主屏幕包含一个 5 列 1 行的表格。列标题如下：行号、名称、大小、MD5 和上次修改时间。*

**图 7-9** — 暂存区中的已上传文件

我们现在可以从我们的文件中进行 `SELECT` 操作。

```sql
SELECT $1 FROM @TEST.public.test_stage;
```

您的结果将与我的不同。回顾我们之前关于文件扩展名的讨论，如果您的测试文件是 Microsoft Word 文档或类似文件，预计会看到损坏的结果集，因为文件内容不是以纯文本形式存储的。尝试上传一个 Microsoft Word 文档到您的 S3 存储桶中看看。

**注意**：暂存区中的文件使用位置标记来表示属性。没有声明用于映射到 Snowflake 数据类型的元数据。在本书后面，我们将使用外部表来覆盖元数据。

#### 故障排除

首次尝试某件事时，不可避免地会遇到失败的情况。以下是一些有助于您进行故障排除的技巧。

当访问外部存储时，您可能会看到 SQL 执行错误：*Error assuming AWS_ROLE. Please verify that the role and external ID are configured correctly in your AWS policy.* 此错误表明 AWS 中声明的角色与存储集成中使用的角色不匹配。请参考前面的屏幕截图，检查 IAM 角色 ARN 和 JSON 配置以及 SQL 中标签前后是否有多余的空格字符。同时，确保引号正确，因为在 Microsoft Word 文档和 Snowflake 用户界面之间复制粘贴可能会导致引号被误解。

每次重新定义 `STORAGE INTEGRATION` 时，都必须更新信任关系，因为 `STORAGE_AWS_EXTERNAL_ID` 值会发生变化。重复步骤 5。

### 步骤 7：写入 S3

既然我们可以使用暂存区读取 S3 中的文件内容，现在我们把注意力转向将 Snowflake 数据内容写出到 S3，这称为*卸载*。另请参阅位于 [`https://docs.snowflake.com/en/user-guide/data-unload-s3.xhtml`](https://docs.snowflake.com/en/user-guide/data-unload-s3.xhtml) 的 Snowflake 文档。

首先，我们必须授予对本章中创建的对象的权限。

```
USE ROLE securityadmin;
GRANT USAGE ON FILE FORMAT TEST.public.test_pipe_format TO ROLE test_object_role;
GRANT USAGE ON STAGE       TEST.public.test_stage       TO ROLE test_object_role;
GRANT USAGE ON SCHEMA      TEST.public                  TO ROLE test_object_role;
```

然后切换角色。我们假设声明已从第 5 章中复用。

```
USE ROLE      IDENTIFIER ( $test_object_role    );
USE DATABASE  IDENTIFIER ( $test_database       );
USE SCHEMA    IDENTIFIER ( $test_staging_schema );
USE WAREHOUSE IDENTIFIER ( $test_warehouse      );
```

证明存在可供卸载的数据。

```
SELECT * FROM TEST.test_owner.int_test_load;
```

并且我们可以使用暂存区。

```
LIST @TEST.public.test_stage;
```

现在将数据卸载到暂存区中的一个文件。

```
COPY INTO @TEST.public.test_stage/int_test_load FROM TEST.test_owner.int_test_load;
```

证明我们的文件已卸载到暂存区。

```
LIST @TEST.public.test_stage;
```

图 7-10 显示了我们卸载的文件，注意该文件已使用 GZIP 压缩。之前声明文件格式时已提到过这种默认行为。

![](img/521073_1_En_7_Fig10_HTML.png)

*已卸载文件的屏幕截图。顶部的导航栏突出显示结果。下方是一个搜索框，用于筛选结果，右侧有下载和复制按钮。主屏幕包含一个 5 列 2 行的表格。列标题如下：行号、名称、大小、MD5 和上次修改时间。*

**图 7-10** — 外部暂存区中的已卸载文件

### 数据加载与卸载

本节简要介绍将文件加载到 S3 存储桶的方法，以便后续摄取到 Snowflake。根据我们基础设施的成熟度和方法，通常会使用以下几种方式。但显而易见的是，Snowflake 数据云的成功依赖于海量数据以及数据管理者打破数据孤岛的意愿与合作。

参考第 2 章，可以看到基于文件的传输通常如何实现，以支持从源系统到目标系统的特定时间点数据转储，这代表了能快速交付且常作为战术手段的最小能力。对于更复杂的数据传输，我们应该考虑使用 API 或完整的模式同步工具，同时注意这些方法带来的挑战。

尽管如此，我们可能也需要将数据从 Snowflake 写入 S3，如前所述，需要注意文件格式会影响文件的写入方式。

#### AWS 管理控制台

我们在测试 `STAGE` 以将文件加载到 S3 时使用了 AWS 管理控制台。虽然对于一次性加载或测试很有用，但我们不鼓励使用 AWS 管理控制台，因为它允许重新定义对象。只需知道这个选项可用即可。

#### 安全文件传输协议 (SFTP)

在过去，当 IT 开发简单得多时，我们使用 shell 脚本和 FTP 来构建点对点接口，并通过 `cron` 调度在系统间传输数据。然而，FTP 是一种不安全的协议，因为其身份验证通过明文传输的用户名和密码进行，数据也未加密，因此容易受到嗅探、欺骗和暴力攻击。

SFTP 是更优的选择。它实现了 SSH 加密连接（即数据流经的管道）。使用安全管道后，数据内容本身不需要加密（这是基于 FTP 的连接所采用的变通方法），但我们仍需确保不使用用户名和密码进行身份验证。相反，应该使用某种形式的令牌认证。有关 SFTP 的更多信息，请参见 [`https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol`](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol)。

如您所料，AWS 提供了一套用于实现文件传输和与 S3 集成的工具。搜索 AWS Transfer Family；文档位于 [`https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.xhtml`](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.xhtml)。请注意，您的 S3 存储桶安全配置文件可能需要进行更改以启用 SFTP 集成，这会对组织的安全配置文件和安全性扫描结果产生连锁影响，请事先确认。不要以为所做的更改会被您的网络安全团队接受。

#### 托管文件传输 (MFT)

MFT 通常是一种可与 S3 存储桶连接的本地工具，是与 Snowflake 进行文件传输集成的理想选择。MFT 提供的服务比 SFTP 广泛得多，包括静态数据保护、调度、加密以及桌面拖放集成。许多组织提供 MFT 解决方案和标准配置，使开发人员能够专注于交付功能，而不是基础设施。有关 MFT 的更多信息，请参见 [`https://en.wikipedia.org/wiki/Managed_file_transfer`](https://en.wikipedia.org/wiki/Managed_file_transfer)。

#### ELT/ETL

ELT（提取、加载、转换）将大量数据直接加载到目标系统中，供后续转换使用。相比之下，ETL（提取、转换、加载）在将数据加载到目标系统之前执行转换，通常用于小型数据集。一份有用的对比资料位于 [`www.guru99.com/etl-vs-elt.xhtml`](http://www.guru99.com/etl-vs-elt.xhtml)。

到目前为止，本章重点介绍了 S3 与 Snowflake 的集成，而我们可以使用 ELT 或 ETL 工具写入 S3。第 8 章将讨论更适用于 ELT/ETL 工具的集成模式。

#### SnowSQL

到目前为止，我们与 Snowflake 的交互都是通过用户界面进行的，但这并不是与 Snowflake 交互的唯一工具；文档位于 [`https://docs.snowflake.com/en/user-guide/snowsql.xhtml`](https://docs.snowflake.com/en/user-guide/snowsql.xhtml)。以下内容假设您已安装 SnowSQL。

SnowSQL 支持用户界面无法实现的操作。例如，将数据从桌面加载到 Snowflake 并尝试使用 `PUT` 会导致错误：“SQL compilation error: The command is not supported from the UI: `PUT`.”

在 Snowflake 用户界面中，执行以下命令，然后手动构建您的 SnowSQL 登录信息，注意 `current_region` 需要修改为以下格式：`eu-west-2.aws`。

```
SELECT current_account()||' '||current_region()||' '||current_user();
```

要登录 SnowSQL，请打开命令提示符并输入构建好的语句，然后输入密码。

```
snowsql -a vj59634.eu-west-2.aws -u andyc
```

在准备本章时，我尝试使用旧版本的 SnowSQL 登录，此时最新版本的 SnowSQL 会自动下载并安装。请注意，安装需要几秒钟才能启动，多次尝试完成并在登录后会显示最新版本。

#### 直接 UI 加载

作为 Snowflake 开发者，我们应该已经了解从用户界面将数据加载到表中的功能。下一节将给出一个示例。

### 阶段类型

我们在第 3 章简要讨论了阶段。既然我已经解释了外部阶段，让我们深入探讨其余三种类型的阶段，如图 7-11 所示。

![](img/521073_1_En_7_Fig11_HTML.jpg)

Snowflake 阶段类型的示意图。云区域由 AWS 账户和账户组成，通过存储集成连接。账户的组成部分如下：用户阶段、内部阶段和表阶段。AWS 账户包含外部阶段。

**图 7-11** Snowflake 阶段

图 7-9 中标识的内部阶段类型将逐一说明。此外，每个阶段都位于 Snowflake VPC 内，在我们的示例中，该 VPC 托管在 AWS 上。因此，使用内部阶段会产生存储费用，因为它们在底层 AWS 账户中对应 S3 存储桶。

#### 命名内部阶段

内部阶段的创建方式与外部阶段类似，但选项有所不同。具体来说，没有 `STORAGE INTEGRATION` 子句，并且内部阶段可以是永久性的，也可以是临时性的。命名内部阶段的合适用例包括：存储供多个用户使用的文件，或存储标识为要加载到多个表中的数据。

> **注意**
>
> 引用内部阶段时，语法与引用外部阶段相同。我们使用 `@` 符号作为 STAGE 名称的前缀（例如，`@TEST.public.named_stage`）。

创建内部阶段会自动在我们的 Snowflake VPC 中创建一个 S3 存储桶。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
CREATE OR REPLACE STAGE TEST.public.named_stage
DIRECTORY           = ( ENABLE = TRUE )
ENCRYPTION          = ( TYPE = 'SNOWFLAKE_SSE' )
FILE_FORMAT         = TEST.public.test_pipe_format;
```

目前，我们的命名内部阶段中还没有加载任何文件。要使用 SnowSQL 加载文件，我们使用 `PUT` 命令。根据您所在组织的配置，SnowSQL 的身份验证可以是用户名/密码方式，也可以是基于令牌的方式。但是，只要登录成功，`PUT` 命令就可以将数据文件推送到命名内部阶段中。

检查命名内部阶段的内容：

```sql
LIST @TEST.public.named_stage;
```

在 SnowSQL 中（参见上文），按图 7-12 所示设置上下文环境。请注意，提示符会发生变化以反映当前上下文环境。

![一个示例代码的截图，包含 2 行和 1 列。行内文本显示为 status 和 statement executed successfully。其下方文本显示为 1 rows produced, time elapsed 0.466 seconds。](img/521073_1_En_7_Fig12_HTML.jpg)

**图 7-12** — SnowSQL 上下文环境

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
```

现在，上传一个测试文件，注意驱动器 A 根目录下文件的语法。

```sql
PUT file:///a:/a.sql @TEST.public.named_stage;
```

图 7-13 展示了 SnowSQL 对文件上传的确认信息。

![一个示例代码的截图，包含 2 行和 8 列。列标题如下：Source, target, source size, target size, source compression, target compression, status, 和 message。其下方文本显示为 1 rows produced, time elapsed 2.376 seconds。](img/521073_1_En_7_Fig13_HTML.jpg)

**图 7-13** — SnowSQL 上传文件

然后确认可以从命名内部阶段看到该测试文件。

```sql
LIST @TEST.public.named_stage;
```

图 7-14 展示了 SnowSQL 对文件列表的确认信息。

![一个示例代码的截图，包含 2 行和 4 列。列标题如下：Name, size, M D 5, 和 last modified。其下方文本显示为 1 rows produced, time elapsed 0.163 seconds。](img/521073_1_En_7_Fig14_HTML.jpg)

**图 7-14** — SnowSQL 内部阶段内容

切换回用户界面，我们现在可以看到文件已上传到我们的命名内部阶段。

```sql
LIST @TEST.public.named_stage;
```

请注意，该文件已使用 GZIP 进行压缩；因此，检查其内容会导致字符损坏或报错，因为字符集看起来已损坏。

要 PUT（上传）未压缩的文件，可以更改文件格式或覆盖默认设置。

```sql
PUT file:///a:/a.sql @TEST.public.named_stage auto_compress=FALSE;
```

使用此查询，我们还可以查看外部和内部命名阶段的信息。

```sql
SELECT * FROM information_schema.stages;
```

最后，删除上传到我们的命名内部阶段中的文件。

```sql
REMOVE @TEST.public.named_stage;
```

图 7-15 显示了从用户界面删除文件时的响应。

![一个用户响应的截图。顶部的导航栏突出显示了 results。其下方是一个用于过滤结果的搜索框，右侧有下载和复制按钮。主屏幕包含一个 3 列 2 行的表格。列标题为 row, name, 和 result。result 列在两行中都显示为 removed。](img/521073_1_En_7_Fig15_HTML.jpg)

**图 7-15** — 从命名内部阶段删除确认

#### 表阶段

Snowflake 中的每个表默认都有一个关联的表阶段，该阶段对应于一个底层的 S3 存储桶。我们不能重命名或删除关联的表阶段，也无法将文件格式与该阶段关联。

数据上传可以通过用户界面直接引用表并上传来完成，也可以使用 SnowSQL 的 `PUT` 命令。请注意通过用户界面上传时使用的文件格式。在我们的示例中，是去掉标题记录。如果您的测试数据不包含标题记录，那么第一行会被自动移除。

另一个有趣的功能是查看用户界面的“历史记录”选项卡，该选项卡在上传数据时会显示两行。第一行是 `PUT` 语句，第二行是 `COPY` 语句。在调试代码时，您可能会发现这些信息很有用。此外，当使用同一用户运行 SnowSQL 时，在 SnowSQL 中执行的命令会出现在浏览器历史记录中，这提供了另一种获取已执行查询信息的方法。只需记住刷新历史记录即可。

> **注意**
>
> 引用表阶段时的语法有所不同。我们使用 `@%` 符号作为 STAGE 名称的前缀（例如，`@%csv_test`，或使用完全限定引用：`@"TEST"."PUBLIC".%"CSV_TEST"`）。

我们无法在加载数据时通过查询对表阶段内的数据进行转换；因此，直接加载到表阶段的用途有限。

```sql
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
```

设置好上下文环境后，SnowSQL 提示符将反映当前的上下文环境。

创建一个测试表。

```sql
CREATE OR REPLACE TABLE csv_test
(
id     NUMBER,
label  VARCHAR(30)
);
```

创建一个包含两条记录的虚拟文件（示例中的 `a.csv`）。

```
1000,ABC
1001,DEF
```

将文件直接上传到表阶段。

```sql
PUT file://a:\a.csv @%CSV_TEST auto_compress=FALSE;
```

要将数据从表阶段加载到表中：

```sql
COPY INTO csv_test FROM @%CSV_TEST;
```

验证测试文件 `a.csv` 是否已加载。应该返回两条记录，如图 7-14 所示。

```sql
SELECT * FROM csv_test;
```

图 7-16 展示了来自我们 SQL 命令的 SnowSQL 结果集。

![一个示例代码的截图，包含 2 行和 2 列。列标题为 I D 和 label。其下方文本显示为 2 rows produced, time elapsed 2.262 seconds。](img/521073_1_En_7_Fig16_HTML.jpg)

**图 7-16** — SnowSQL 内部阶段内容

最后，删除上传到我们的表阶段中的文件。

```sql
REMOVE @%CSV_TEST;
```

您可能还记得我提到过通过用户界面直接上传数据到表中。如您所知，Snowflake 拥有不可变的历史记录，用户界面的“历史记录”选项卡记录了每一条命令。当通过用户界面上传数据时，点击操作会被转换为 `PUT` 和 `COPY` 命令。

以下是撰写本章时进行的测试中的一个示例。

```sql
PUT 'file:///a.csv' '@"TEST"."PUBLIC".%"CSV_TEST"/ui1641748114927';
COPY INTO "TEST"."PUBLIC"."CSV_TEST" FROM @/ui1641748114927 FILE_FORMAT = '"TEST"."PUBLIC"."TEST_PIPE_FORMAT"' ON_ERROR = 'ABORT_STATEMENT' PURGE = TRUE;
```

#### 用户阶段

用户阶段仅供内部使用，**强烈不建议直接访问**。将其纳入本章是出于完整性和趣味性的考虑。

每个 Snowflake 用户默认都有一个无法重命名或删除的用户阶段。用户阶段无法声明文件格式。

注意：引用用户阶段时的语法有所不同。需要使用 `@~` 作为阶段名称的前缀 (例如，`LIST @~;`)。

我们可以利用返回的信息。你可以看到已声明的用户阶段。该命令在用户界面和 SnowSQL 中均可执行。请注意，结果集主要包含与用户界面选项卡相关的记录。每个选项卡对应一条记录，看起来像 `worksheet_data/d8498c76-7fdf-4c9b-81f4-e57d46543b66`，外加一条会话记录。

```
LIST @~;
```

也可以通过 SnowSQL 将文件加载到用户阶段区域。请注意，“dummy”可以是任何有效值。

```
PUT file://a:\a.csv @~/dummy auto_compress=FALSE;
```

然后列出。

```
LIST @~;
LIST @~/dummy;
```

我不建议将文件上传到用户阶段，因为它们仅适用于已连接的会话。提供此处的代码仅用于示例目的，以说明“可能实现的方法”。

#### 清理

除了清理测试代码的脚本之外，你还应注意定期删除上传到内部阶段的多余文件。请记住，每个文件都会产生存储成本。

```
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE SCHEMA    public;
REMOVE @TEST.public.test_stage;
REMOVE @TEST.public.named_stage;
REMOVE @%CSV_TEST;
DROP STAGE       TEST.public.test_stage;
DROP STAGE       TEST.public.named_stage;
DROP FILE FORMAT TEST.public.test_pipe_format;
DROP TABLE       csv_test;
USE ROLE     accountadmin;
DROP STORAGE INTEGRATION test_integration;
```

### 总结

本章介绍了 AWS 账户，并提供了配置 PrivateLink 的信息，然后引入了一个新的 Snowflake 对象——文件格式。

我还介绍了外部存储概念，特别关注 AWS S3，并逐步说明了将单个 AWS S3 存储桶与 Snowflake 集成所需的步骤。与外部阶段内容的交互证明我们既能读取也能写入内容，尽管某些默认行为会影响结果。

可以通过多种方式与 S3 存储桶进行交互。我介绍了一些技术以及供进一步参考的资料。我们在后续章节中会基于这些原理进行构建。我还介绍了 SnowSQL，它提供了额外的工具，例如用于 Snowflake 直接文件加载和卸载的 `PUT` 和 `GET`。

为了完整性，并且因为本章主要处理阶段，我们重点了解了 Snowflake 支持的其他类型的阶段，并对每种类型进行了深入探讨，之后清理了我们的代码。

接下来，让我们专注于构建数据管道，并将多个章节中的技术整合到有用的工具中。