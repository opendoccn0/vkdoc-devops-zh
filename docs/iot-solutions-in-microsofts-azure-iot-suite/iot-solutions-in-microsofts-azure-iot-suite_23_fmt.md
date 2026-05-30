# 8. 使用 Azure 数据工厂实现数据存储之间的数据集成

第 7 章介绍了 Azure 数据工厂，其协作优势以及数据收集、聚合和处理能力。第 7 章还演示了如何使用 Azure 门户和 Visual Studio 创建示例数据工厂管道，最后通过“车辆遥测分析”示例（一个真实应用场景）展示了如何利用 Azure 数据工厂协调数据移动与集成。以此为基础，现在是时候继续第 6 章的示例，并实施 Azure 数据工厂了。

到目前为止，示例中的数据存储在 Azure Data Lake Store 和 Azure Blob Storage 中，等待下一步处理。本章将应用第 7 章学到的知识，构建一个 Azure 数据工厂管道，以集成其他数据并将数据移动到其他存储服务中。

## 构建管道

创建管道的首要步骤是创建数据工厂并准备环境。对于数据工厂，本示例将从 Azure Blob Storage 获取数据，并使用存储过程活动将数据移动到 Azure SQL 数据库。你还需要使用数据工厂将外部数据拉入管道，作为参考数据。

### 准备环境

第一步是创建数据工厂，因此在 Azure 门户（`portal.azure.com`）中单击“新建”，然后选择“数据 + 分析”。接着，在“数据 + 分析”边栏选项卡中向下滚动，并单击“数据工厂”选项。

在“新建数据工厂”边栏选项卡中，为数据工厂输入名称，并选择相应的 Azure 订阅。对于资源组，选择“使用现有选项”，然后选择你在本示例中一直使用的资源组。最后，选择你放置所有其他资源的位置（区域）。你的“新建数据工厂”边栏选项卡应类似于图 8-1。为方便操作，请同时勾选“固定到仪表板”复选框，然后单击“创建”。

![A417852_1_En_8_Fig1_HTML.jpg](img/A417852_1_En_8_Fig1_HTML.jpg)

图 8-1。创建 Azure 数据工厂

数据工厂的创建只需几秒钟，之后你将看到类似的“属性”和“设置”边栏选项卡。在开始构建管道之前，还需要做一些环境准备工作。由于管道将数据发送到 Azure SQL 数据库，因此需要创建用于存储数据的表以及用于复制数据的存储过程。

如果你有现有的 Azure SQL 数据库服务器和数据库，请直接使用，或者新建一个。为方便参考，我将简要介绍创建服务器和数据库的步骤，以便在其中创建表和存储过程。

在 Azure 门户中，单击“新建”，选择“数据 + 存储”，然后选择“SQL 数据库”。这将打开“SQL 数据库”边栏选项卡。在该边栏选项卡中，输入新的数据库名称，并选择你一直在使用的订阅。对于资源组，选择“使用现有选项”，选择本示例中一直使用的资源组，然后将源选择为“空白数据库”。

对于服务器，从列表中选择与你的资源组所在区域匹配的服务器，或单击“创建新服务器”新建一个服务器。如果创建新服务器，请确保位置位于适当的区域，确保“创建 V12 服务器”设置为“是”，并确保勾选“允许 Azure 服务访问服务器”选项。请记住你输入的用户名和密码，因为稍后会用到。

返回“SQL 数据库”边栏选项卡，选择“定价层”选项。定价层选项有很多，超出本书讨论范围。有许多资源讨论了定价和性能，可以从以下链接开始：

[`https://azure.microsoft.com/zh-cn/pricing/details/sql-database/`](https://azure.microsoft.com/zh-cn/pricing/details/sql-database/)

不过，就本示例而言，在“选择定价层”边栏选项卡中向下滚动，选择“基本”，然后单击“选择”。填写完“SQL 数据库”边栏选项卡后，单击“创建”。数据库预配需要一些时间。数据库创建完成后，将显示数据库的“属性”边栏选项卡。

在“属性”边栏选项卡中，单击“服务器名称”链接，这将打开你选择或创建的服务器对应的“设置”和“属性”边栏选项卡。在“属性”边栏选项卡中，单击“显示防火墙设置”链接，这将打开“防火墙设置”边栏选项卡。该边栏选项卡显示你当前连接所用的 IP 地址。为了连接到所创建的 SQL 数据库，你需要添加一条防火墙规则，以允许从当前 IP 地址进行连接。（参见图 8-2。）

![A417852_1_En_8_Fig2_HTML.jpg](img/A417852_1_En_8_Fig2_HTML.jpg)

图 8-2。设置服务器的防火墙规则

如果你已有防火墙规则，则无需再次添加。如果尚未添加规则，请输入规则名称，将 IP 地址复制到“起始 IP”和“结束 IP”框中，然后单击“保存”。

“Allow access to Azure services”选项允许来自 Azure 的应用程序连接到所选的 Azure SQL Server。当尝试从 Azure 应用程序连接到此服务器上的数据时，防火墙会验证是否允许 Azure 连接。将此选项设置为`On`可允许 Azure 连接，而`Off`则表示请求无法到达 Azure SQL Database 服务器。

创建并配置好服务器和数据库后，下一步是创建表和存储过程对象。你可以使用 SQL Server Management Studio 或 Visual Studio（以及 SQL Server Data Tools）来完成此操作。你可以在此处下载 SQL Server Management Studio：

[`https://msdn.microsoft.com/en-us/library/mt238290.aspx`](https://msdn.microsoft.com/en-us/library/mt238290.aspx)

启动 SQL Server Management Studio 时，将出现“连接到服务器”对话框，如图 8-3 所示。在此对话框中，输入完整的服务器名称以及创建服务器时使用的用户名和密码。服务器名称可以从 SQL Database 属性边栏选项卡中获取（几分钟前你点击了该选项卡以进入服务器防火墙规则）。

![A417852_1_En_8_Fig3_HTML.jpg](img/A417852_1_En_8_Fig3_HTML.jpg)

图 8-3. 连接到服务器

在 Azure SQL Database 早期，你需要使用`username@servername`格式作为用户登录名进行登录（例如，`SQLScott@servername`）。现在已不再需要这样，尽管你仍然会在网上找到许多指定`username@servername`的示例。不过，现在你只需指定登录名即可。

点击“连接”，此时 SQL Server Management Studio 将加载，左侧显示对象资源管理器窗格。展开“数据库”节点，点击你在门户中刚刚创建的数据库，然后点击工具栏上的“新建查询”按钮。在查询窗口中输入以下代码。在执行代码前，确保你点击的数据库确实显示在工具栏“执行”按钮旁边的下拉列表中。这可以避免将表添加到错误的数据库中。如果一切看起来正确，请点击“执行”按钮。

```sql
/* Table Creation */
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].DeviceTemps NOT NULL,
[Device] nvarchar NOT NULL,
[Sensor] nvarchar NOT NULL,
[Temp] nvarchar NOT NULL,
[Humidity] nvarchar NOT NULL,
[GenDate] [datetime] NOT NULL,
[InsertDateTime] [datetime] NULL,
CONSTRAINT [PK_DeviceTemps] PRIMARY KEY CLUSTERED
(
[ID] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON)
)
GO
ALTER TABLE [dbo].[DeviceTemps] ADD  CONSTRAINT [DF_DeviceTemps_InsertDateTime]  DEFAULT (getdate()) FOR [InsertDateTime]
GO
```

准备工作虽然有些繁琐，但这是必要的，特别是如果你没有使用 Azure SQL Database 的经验（我不能做任何假设）。此时，你可以继续创建管道，重点放在创建链接服务上。

### 创建链接服务

如前一章所述，构建和创建 Data Factory 管道的下一步是创建适当的链接服务。回到门户中的仪表板，点击你上面创建的 Data Factory 对应的 Azure Data Factory 磁贴。需要创建两个链接服务，它们将定义与刚刚创建的 Azure Blob Storage 和 Azure SQL Database 的连接。让我们从 Azure Storage 数据存储开始，因此在属性边栏选项卡中，点击“创作和部署”磁贴。

#### Azure Storage

与你在前一章中学习的步骤类似，点击“新建数据存储”链接，然后从列表中选择“Azure Storage”。在“草稿”边栏选项卡中，输入以下代码，并将`AccountName`和`AccountKey`替换为温度传感器数据所在的 Azure Storage 帐户的相应值：

```
{
"name": "AzureStorageLinkedService",
"properties": {
"description": "",
"type": "AzureStorage",
"typeProperties": {
"connectionString": "DefaultEndpointsProtocol=https;AccountName=;AccountKey=**********"
}
}
}
```

请务必将`AccountName`和`AccountKey`中的任何括号（`<`或`>`）移除，然后点击“部署”。

##### Azure SQL

下一步是创建到上面创建的 Azure SQL Database 的链接服务。再次点击“新建数据存储”链接，并选择“Azure SQL Database”。在“草稿”边栏选项卡中，输入以下代码，并将`<username>`、`<servername>`、`<databasename>`和`<password>`替换为相应的值：

```
{
"name": "AzureSqlLinkedService",
"properties": {
"description": "",
"hubName": "temperaturedf_hub",
"type": "AzureSqlDatabase",
"typeProperties": {
"connectionString": "Data Source=tcp:.database.windows.net,1433;Initial Catalog=TemperatureData;Integrated Security=False;User ID=@;Password=**********;Connect Timeout=30;Encrypt=True"
}
}
}
```

完成后点击“部署”。部署的一大优点是，部署过程实际上会验证连接信息，使你在构建和运行管道之前就能纠正任何错误信息。这有助于故障排除。

#### 创建数据集

接下来是创建数据集。正如你在上一章所学，数据集只是对将要使用的数据的引用。例如，Azure SQL Database 链接服务指向活动将连接到的服务器和数据库。而数据库则指定管道活动将数据插入到的表。

Azure Storage 也是如此。链接服务仅定义管道活动将连接到的帐户。数据集则指定获取数据的容器、文件夹和文件。

从 Azure SQL 数据集开始。在门户中，点击“更多”链接，选择“新建数据集”，然后选择“Azure SQL”。在“草稿”边栏选项卡中，输入以下代码：

```
{
"name": "AzureSQLDataset",
"properties": {
"type": "AzureSqlTable",
"linkedServiceName": "AzureSqlLinkedService",
"structure": [],
"typeProperties": {
"tableName": "DeviceTemps"
},
"availability": {
"frequency": "Week",
"interval": 1
}
}
}
```

`linkedServiceName`属性指定上面创建的 Azure SQL 链接服务，而`tableName`指定本章前面创建的 Azure SQL Database 表。`frequency`和`interval`设置为每周，这指定了输入切片（本例中为每周）的可用性。点击“部署”以保存并部署此数据集。

接下来，你将创建 Azure Blob 数据集。在门户中，点击“更多”链接，选择“新建数据集”，然后选择“Azure Blob Storage”。在“草稿”边栏选项卡中，输入以下代码：

```
{
"name": "AzureBlobInput",
"properties": {
"type": "AzureBlob",
"linkedServiceName": "AzureStorageLinkedService",
"typeProperties": {
"fileName": "data.csv",
"folderPath": "adfsample/input",
"format": {
"type": "TextFormat",
"columnDelimiter": ","
}
},
"availability": {
"frequency": "Week",
"interval": 1
},
"external": true,
"policy": {}
}
}
```

`linkedServiceName`属性指定上面创建的 Azure Storage 链接服务，`fileName`指定 Azure Storage 中你希望管道活动获取其数据的文件名称，而`folderPath`属性指定`fileName`所在的容器和文件夹。`availability`部分定义了处理窗口，例如数据应多久处理一次，以为数据集提供切片模型。选项包括频率为分钟、小时、天、周和月。在此示例中，频率设置为每周。`external`属性指定数据集是否由数据工厂显式生成。除非数据集由 Azure Data Factory 生成，否则此属性应标记为`external`，即`true`。点击“部署”。

#### 创建管道

最后，是时候创建实际的管道了。在门户中，点击`更多`链接并选择“新管道”。`草稿`边栏将填充管道模板，因此你需要添加相应的活动。在`草稿`边栏中，点击“添加活动”链接，并选择“复制活动”。

按照以下代码所示填写管道和活动：

```json
{
  "name": "TemperaturePipeline",
  "properties": {
    "description": "将数据从 Blob 存储复制到 Azure SQL 表",
    "activities": [
      {
        "type": "Copy",
        "typeProperties": {
          "source": {
            "type": "BlobSource"
          },
          "sink": {
            "type": "SqlSink",
            "writeBatchSize": 10000,
            "writeBatchTimeout": "60.00:00:00"
          }
        },
        "inputs": [
          {
            "name": "AzureBlobDataset"
          }
        ],
        "outputs": [
          {
            "name": "AzureSQLDataset"
          }
        ],
        "policy": {
          "timeout": "01:00:00",
          "concurrency": 1,
          "executionPriorityOrder": "NewestFirst",
          "retry": 2
        },
        "scheduler": {
          "frequency": "Week",
          "interval": 1
        },
        "name": "TemperatureCopyActivity",
        "description": ""
      }
    ],
    "start": "2016-08-01T00:00:00Z",
    "end": "2016-08-30T00:00:00Z",
    "isPaused": false,
    "hubName": "temperaturedf_hub",
    "pipelineMode": "Scheduled"
  }
}
```

填写完成后，点击`部署`。此时，你可以去查看管道的运行情况，但在此之前，让我们通过与你使用`复制数据`向导构建的管道进行比较，看看你构建管道的效果如何。

### 复制数据

你可能会问，为什么在可以手动完成的情况下，我们要经历手动构建管道（以及相关的链接服务和数据集）的过程。这是一个好问题，我将给出的答案是，这有助于你理解管道和活动是如何构建的。

目前唯一存在的向导是`复制数据`向导，这可能是因为这是大多数人会使用的活动。未来是否会有`存储过程活动`向导或其他活动向导尚不可知。既然复制活动是迄今为止唯一的一个，那么了解如何手动构建管道和活动是很有帮助的。

因此，回到`数据工厂`边栏，点击`复制数据`磁贴（见图 8-4），启动`复制`向导。

![A417852_1_En_8_Fig4_HTML.jpg](img/A417852_1_En_8_Fig4_HTML.jpg)

图 8-4. 启动`复制`向导

在属性页面上，输入以下内容：

* 任务名称和描述

* 选择“现在运行一次”或“按计划定期运行”。如果选择“按计划定期运行”，则提供重复模式。注意开始日期时间和结束日期时间，并输入相应日期。然后点击`下一步`。

在源数据存储页面，执行以下操作：

* 确保选中“连接到数据存储”，选择`Azure Blob 存储`图标，然后点击`下一步`。

在指定 Azure Blob 存储帐户页面，选择以下内容：

* 要么接受默认的`链接服务名称`，要么提供新名称。

* 确保`帐户选择方法`选择了“来自 Azure 订阅”。

* 选择存储温度数据的相应 Azure 存储服务，然后点击`下一步`。

在选择输入文件或文件夹页面，执行以下操作：

* 选择相应的文件夹（本例中为`rawdata`），点击`选择`，然后点击`下一步`。

在文件格式设置页面，选择以下内容：

* 选择`文本文件`格式。

* 将`列分隔符`保留为`逗号`。

* 将`行分隔符`保留为`换行符`。

* 将`跳过标题行数`设置为`1`。

* 注意页面底部，向导会用`rawdata`文件夹中文件的样本数据填充一个网格。

* 点击`下一步`。

在目标数据存储页面，执行以下操作：

* 选择`Azure SQL 数据库`图标，然后点击`下一步`。

在指定 Azure SQL 数据库页面，选择或输入以下内容：

* 要么接受默认的`链接服务名称`，要么提供新名称。

* 确保`服务器/数据库选择方法`选择了“来自 Azure 订阅”。

* 从下拉菜单中选择相应的服务器名称。

* 从下拉菜单中选择相应的数据库名称。

* 输入服务器的用户名和密码。

* 点击`下一步`。

在表映射页面，执行以下操作：

* 从下拉菜单中选择`DeviceTemps`表。

* 点击`下一步`。

在架构映射页面，执行以下操作：

* 确保映射正确。例如，`Column0` 应映射到`Device`列，`Column1` 应映射到`Sensor`列，依此类推。

* 将`可重复性设置`方法保留为`无`。

* 点击`下一步`。

在摘要页面，确保所有信息正确无误，然后点击`完成`。片刻之后，整个数据工厂管道将被创建，包括链接服务、数据集和使用`复制`活动的管道。

创建完成后，关闭向导页面，返回 Azure 门户。在`数据工厂创作和部署`边栏中，你将看到向导创建的新链接服务、数据集和管道，如图 8-5 所示。

![A417852_1_En_8_Fig5_HTML.jpg](img/A417852_1_En_8_Fig5_HTML.jpg)

图 8-5. 向导处理了所有工作

点击由`复制`向导创建的新管道，在`草稿`窗格中打开它。你可以看到你上面编码的内容实际上与向导创建的内容非常接近。你会注意到一些额外的项目。

首先，在`BlobSource`属性中，你应该注意到`skipHeaderLineCount`属性。这是在向导中创建链接服务时选择的。它告诉复制活动跳过文件的第一行，该行包含列名，而非实际数据。如果未设置此项，管道将失败。

还要注意`recursive`属性，其设置为`false`。此属性只是告诉复制活动是否也要处理`rawdata`文件夹的任何子文件夹中的所有文件。这可以设置为`Yes`，但由于`rawdata`文件夹没有子文件夹，你可以将其保留为`false`。

`SqlSink`具有不同的`writeBatchSize`和`writeBatchTimeout`值。这并不关键，但了解它是有好处的。

另外，请注意添加了`translator`类型部分，其中包含`type`和`columnMappings`属性。

除此之外，它几乎是一样的，可以正常运行了。让我们去看看管道的运行情况。

### 运行与监控管道

返回 Data Factory 边栏选项卡，单击 `Monitor and Manage` 磁贴（位于 `Copy data` 图标旁边），这将打开 Data Factory 监控页面，并显示您为创建该管道的 Data Factory 创建的所有管道。

监控页面分为几个部分。左侧是资源浏览器，它与门户中用于创建新链接服务、数据集和管道的 Data Factory 边栏选项卡非常相似。中心部分分为两个区域：顶部显示所选 Data Factory 的实际管道及其关联数据集，底部区域显示所选 Data Factory 中所有管道的活动。右侧窗格是属性窗格，用于显示在顶部中间部分选择的任何项目的属性。

在顶部部分，您可以暂停或停止管道。在底部的活动部分，您可以双击任何活动以深入查看该活动的状态，无论它是挂起、等待还是失败。如果管道失败，深入查看该活动将使您能够了解其失败的原因和位置。

要验证管道是否确实工作，请打开 SQL Server Management Studio 并查询 `DeviceTemps` 表。Azure Blob 存储中文本文件的所有行都应复制到 `DeviceTemps` 表中，如图 8-6 所示。

![A417852_1_En_8_Fig6_HTML.jpg](img/A417852_1_En_8_Fig6_HTML.jpg)

图 8-6. 所有行均已复制

恭喜，您现在拥有一个正常工作的 Data Factory 管道。在结束本章之前，还有一个其他活动需要讨论。

### 监控与管理 Azure Data Factory

上一章和本章花费了大量时间研究 Azure Data Factory 的组件和方面，以便在各种数据存储之间移动和转换数据。正如您所了解的，Azure Data Factory 有许多领域和活动的部分，在像 Azure Data Factory 这样的多面系统中，深入了解服务中正在发生的事情对于确保服务平稳运行至关重要。Azure Data Factory 正是通过提供一个界面来帮助排查和调试 Data Factory 问题，以及监控和管理 Data Factory 管道来实现这一点的。

Azure Data Factory 的监控和管理应用程序提供了轻松排查和管理 Azure Data Factory 许多方面所需的洞察力。要打开监控和管理应用程序，请单击 Azure Data Factory 概述边栏选项卡中的 `Monitor and Manage` 磁贴，如图 8-7 所示。

![A417852_1_En_8_Fig7_HTML.jpg](img/A417852_1_En_8_Fig7_HTML.jpg)

图 8-7. 访问 ADF 指标和操作

您可能想知道 `Monitor and Manage` 磁贴与 `Metrics and Operations` 磁贴之间的区别。Azure Data Factory 允许您捕获不同的指标并根据这些指标创建警报。`Metrics and Operations` 磁贴允许您查看这些指标以用于历史目的，而 `Monitor and Manage` 磁贴则为排查用户事件提供了途径。

单击 `Monitor and Manage` 磁贴会在新的浏览器窗口中打开监控和管理应用程序，如图 8-8 所示。左侧的资源浏览器窗格显示 Data Factory 中的所有资源，包括数据集、链接服务和管道。顶部和中间的图表视图提供了 Data Factory 管道及相关资产的直观端到端视图，以帮助管理、监控和排查问题。

![A417852_1_En_8_Fig8_HTML.jpg](img/A417852_1_En_8_Fig8_HTML.jpg)

图 8-8. Azure Data Factory 监控器

底部中央窗格的活动窗口列出了在资源浏览器或图表视图中选定数据集的所有活动。右侧的属性窗口实际上包含三个选项卡：`Activity Windows Explorer`，显示活动窗口列表中所选活动的详细信息；`Properties` 页面，显示在前三个窗口中选定时间的属性；以及 `Script` 窗口，显示所选 Data Factory 实体的 JSON 定义。

这个单一的浏览器窗口中包含了大量信息，表面上看起来可能有点不知所措，但是一旦您开始点击浏览，您会很快意识到不同窗格和窗口之间的关系和交互，以及它是多么容易使用。

已启用且未处于暂停状态的管道以绿线显示。选择一个管道会启用播放、暂停和停止三个按钮，允许您与管道进行交互式操作。按下停止按钮会停止管道并终止任何正在执行的活动。按下暂停按钮会暂停管道，但允许任何当前正在运行的活动继续完成。

活动窗口列表中列出的活动按降序排列，这意味着最新的活动位于窗口顶部。您应该知道活动窗口列表不会自动刷新；您需要单击刷新按钮来刷新列表。您可以通过更改图表视图上方的开始时间和结束时间值来过滤列表中的活动。在活动窗口中双击特定活动会打开右侧的 Activity Window Explorer，显示所选活动的详细信息，包括失败的尝试等更多信息。

通过单击数据集上方的栏可以获得更多信息，如图 8-9 所示。在该图中，管道写入目标数据集失败，单击数据集顶部的栏会显示一个按一周间隔频率切片的活动窗口。然后，您可以在弹出的活动窗口中单击任何单个时间切片，以便在右侧的 Activity Window Explorer 中显示该时间切片的详细信息。

![A417852_1_En_8_Fig9_HTML.jpg](img/A417852_1_En_8_Fig9_HTML.jpg)

图 8-9. 活动窗口

#### 警报

警报是主动了解管道执行状态的一个绝佳方式，它能使 Azure 数据工厂的故障排除和监控变得更加简单。创建警报只需点击左侧窗格中的警报图标，然后点击`+ 添加警报`按钮即可，如图 8-10 所示。

![A417852_1_En_8_Fig10_HTML.jpg](img/A417852_1_En_8_Fig10_HTML.jpg)

图 8-10. 添加警报

`警报`窗格还会显示所有已有的警报，并允许你进行编辑、删除或禁用/启用操作。

点击`+ 添加警报`按钮会启动简单的`添加警报`向导。在第一页，为警报提供一个唯一且有意义的名称和描述。描述是可选的，但建议添加，以防名称不够一目了然。

点击`下一步`，然后选择事件和状态。事件是触发警报的条件，而状态是触发警报的具体情况。例如，在图 8-11 中，警报被配置为在活动失败时触发。子状态是可选的，但可以让你更精细地控制触发条件。子状态的选项会根据所选的活动和状态而变化。

![A417852_1_En_8_Fig11_HTML.jpg](img/A417852_1_En_8_Fig11_HTML.jpg)

图 8-11. 配置警报

点击`下一步`，然后输入你希望接收警报通知的收件人的电子邮件地址。多个电子邮件地址可以用逗号分隔输入。点击`完成`保存警报。该警报随后会列在主`警报`页面上，你可以在此添加更多警报，或对现有警报进行编辑、删除或启用/禁用操作。

好了，以上就是对 Azure 数据工厂中`监视和管理`应用的快速概述。我再次强烈建议你花些时间在这里点击探索，以便更好地熟悉其各项功能。在使用 Azure 数据工厂的过程中，这个页面会为你提供很大帮助。

## 小结

本章延续了第 6 章的示例，该示例接入了由 Azure 流分析流式传输到 Azure 存储中的数据。在本章中，你创建了一个数据工厂，然后构建了一个协调管道，其中包含几个链接服务和数据集，以及一个包含数据复制活动的管道，用于将数据从 Azure 存储复制到 Azure SQL 数据库。

随后，你使用了`复制数据`向导，该向导引导你完成了复制数据管道及其关联的链接服务和数据集的创建，然后你对这两个管道进行了比较。这样做是为了理解定义管道所必需的属性。

最后，你启动了`监视`页面，该页面提供了查看管道活动、排除故障以及纠正管道中任何问题的能力。

接下来，你将了解分析和处理服务，首先从 Azure Data Lake Store 开始。