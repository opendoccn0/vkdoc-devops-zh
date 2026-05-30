# 7. Azure Data Factory

到目前为止，在您的示例中，数据同时存储在 Azure Data Lake Store 和 Azure Blob Storage 中，等待流程的下一步。第 5 章和第 6 章演示了使用 Azure Stream Analytics 从 Azure IoT 中心拾取数据，并根据数据洞察的分析需求将其路由到热路径或冷路径目标的过程。

再次回顾一下热路径/冷路径场景，您的数据遵循了冷路径，这意味着它被存储在存储中，等待其他服务进行及时处理和分析。第 13 章将探讨和讨论热路径场景，特别是将数据发送到 Power BI 进行即时分析的场景。

然而，让我们先退一步思考。到目前为止，您所做的是从少量设备生成数据（具体来说是非关系型数据），并将其路由到云中的存储介质。这符合您的预期，但让我们再退一步，回顾一下第 1 章讨论的更宏观图景。到目前为止，您所涵盖的是这个宏观图景中一个虽小但重要的部分——您正在快速消费数据，并为其进行进一步分析做准备。

然而，在任何企业中，到目前为止您生成的数据只是做出明智且及时的业务决策所需数据的一小部分。仅就其本质而言，您拥有的只是简单的温度数据。仅此而已。您知道读取数据的时间以及来自哪个设备，但仅此而已。但企业拥有更多的数据，这些数据可以提供额外的洞察，并为传入的流数据提供支撑作用。例如，一些职业体育团队正在使用 Azure Data Factory 来帮助优化营销活动，以最大限度地提高其全球粉丝群体的参与度。俱乐部和团队可以更好地了解用户如何与其应用程序和网站进行交互，从而实现更好的监控和洞察。

因此，几个问题浮现在脑海中。如何利用现有数据进行业务运营？是否可以通过利用来自额外本地数据源或其他不同数据源的现有参考数据来丰富流数据？在大数据和物联网的世界中，需要一个能够聚合和处理来自各种来源数据的平台。

Azure Data Factory 正是这样的服务。本章将详细探讨这项关键服务，包括它是什么、如何创建和配置它、其适用场景，以及它与其他数据聚合和处理技术的区别。

## 什么是 Azure Data Factory？

Azure Data Factory 是一种数据集成服务，可在本地和云端同时运行，专门设计用于与现有服务协作，从不同系统移动、转换和处理原始数据，并将其转换为有用信息。

上述段落中的关键词是“数据集成”，因为 Azure Data Factory 是一个企业平台，在其中可以设计和构建可靠、可重复且确定性的数据移动和转换流程。

从表面上看，Azure Data Factory 可能像一个简单的数据摄取和转换引擎。但事实远非如此。实际上，Azure Data Factory 是一项企业级服务，允许您接入大量支持技术和服务，以实现普通 ETL 技术无法提供的深度、丰富的数据洞察和分析。例如，您可以使用 Azure Data Factory 每天早上启动 Hadoop/HDInsight 作业进行大数据分析，或者每月将数据推送到 Azure Machine Learning 以对数据中的趋势和行为进行深度分析。可能性几乎是无限的。

Azure Data Factory 通过使用关键概念和组件来实现这些基本功能，下面将对此进行讨论。

### 关键组件

Azure Data Factory 由四个关键组件组成，它们协同工作以提供上述的数据收集、聚合和处理功能。它们共同构成了一个平台，您可以在其中为数据流编排从简单到复杂的数据移动和转换流程。

#### 活动

`Activity`（活动）是一组要对数据执行的操作的集合，这些操作被分组在一个编排和执行单元中。每个活动可以有零个或多个输入数据集，并生成一个或多个输出数据集。例如，活动可以是将数据从一个数据集复制到另一个数据集，或者调用 SQL Server、Azure SQL 数据库或 Azure SQL 数据仓库中的存储过程。

#### 管道

`Pipeline`（管道）是一组活动的集合。管道中的活动共同执行一项任务。例如，一个`Pipeline`可以包含一组用于摄取和清理日志数据的活动，然后启动`HDInsight`集群上的`HIVE`查询来分析日志数据。其美妙之处在于，`Pipeline`允许您将活动作为一个集合来管理，而不是单独管理每个活动。例如，您可以部署和调度`Pipeline`，而不是独立地部署和调度各个活动。

#### 数据集

`Dataset`（数据集）是数据的命名视图，它简单地指向或引用您要在活动中用作输入和输出的数据。

#### 链接服务

你可以将链接服务（linked service）理解为一种连接字符串。它仅定义了连接到外部数据源所需的连接信息。可以这样理解：数据集（dataset）代表数据的结构，而链接服务（linked service）定义与数据源的连接。这里有一个小例外，但将在本章后面详细讨论链接服务时提及。

有了这些背景知识，现在可以开始逐步了解如何创建和配置 Azure Data Factory。这些信息将在第 8 章中派上用场，届时你将创建一个 Azure Data Factory 来继续第 6 章的示例。以下部分将介绍数据工厂的创建过程，并讨论不同的配置和可用设置。本章将展示如何使用门户（portal）和 Visual Studio 来完成这些操作。

## 创建和配置数据工厂

目前有四种方法可以创建 Azure Data Factory：使用 Azure 门户、Visual Studio、PowerShell 或资源管理器模板。接下来的两节将说明如何创建和配置 Azure Data Factory，为下一章继续第 6 章的示例做好准备。这些部分将同时使用门户和 Visual Studio，因为两者都提供了出色的图形用户界面（GUI）来管理和维护管道及其他方面。让我们从门户开始。

### 门户

创建 Azure Data Factory 实际上非常简单。如果你仍在浏览器中打开门户，请单击“新建”➤“数据 + 分析”，然后选择“数据工厂”，如图 7-1 所示。如果你没有打开门户，请导航至`Portal.Azure.com`并登录。然后按照上述说明操作。

![A417852_1_En_7_Fig1_HTML.jpg](img/A417852_1_En_7_Fig1_HTML.jpg)

图 7-1. 创建 Azure Data Factory

当“新建数据工厂”边栏选项卡打开时，只需为数据工厂提供一个名称，然后选择订阅、资源组和位置，如图 7-2 所示。

![A417852_1_En_7_Fig2_HTML.jpg](img/A417852_1_En_7_Fig2_HTML.jpg)

图 7-2. 配置数据工厂

确保资源组和位置位于同一区域/数据中心。同时，选中“固定到仪表板”复选框，然后单击“创建”。

数据工厂将在不到一分钟内创建完成，此时你将看到“概览”和“设置”边栏选项卡。“概览”边栏选项卡如图 7-3 所示。

![A417852_1_En_7_Fig3_HTML.jpg](img/A417852_1_En_7_Fig3_HTML.jpg)

图 7-3. Azure Data Factory 概览窗格

此处不会介绍“设置”边栏选项卡，因为它与其他服务的“设置”边栏选项卡非常相似，你已在前文看到过。“设置”边栏选项卡允许你访问审核日志、提供标签和管理用户。

Azure Data Factory 的重要部分位于 `MyTestDataFactory1` 边栏选项卡的“操作”部分，这是在配置数据工厂时花费大部分时间的地方。此时，数据工厂已创建，但尚未定义任何内容（例如活动或管道），也未部署任何内容。

仔细查看此边栏选项卡，在“操作”部分有多个关键链接。“创作和部署”磁贴是定义活动和管道以及构建编排的地方。“复制数据”磁贴会打开一个新的网页，其中提供了一个向导，用于创建从受支持源复制数据到目标的简单管道。“监视和管理”磁贴也会打开一个新的网页，其中包含一个应用程序，该应用程序可提供对管道资源的洞察、设置和查看警报，并监视数据工厂中的活动。“关系图”磁贴提供了管道的可视化表示（你将在下一章中看到一个示例）。

在 `MyTestDataFactory1` 边栏选项卡的“操作”部分，单击“创作和部署”链接。这将打开用于定义数据工厂组件的边栏选项卡，如图 7-4 所示。本质上，这里是构建编排单元的地方。

![A417852_1_En_7_Fig4_HTML.jpg](img/A417852_1_En_7_Fig4_HTML.jpg)

图 7-4. 创作编排

构建管道编排的关键有两点：第一，知道创建组件的顺序；第二，知道如何编写 JSON。针对第一个问题，图 7-4 显示了用于创建新数据存储、新计算、新数据集和新管道的按钮。按钮正下方是已创建组件的列表，例如链接服务、数据集等。那么，“新建链接服务”按钮在哪里？“新建活动”按钮在哪里？困惑在于如何将按钮映射到上面讨论过的 Azure Data Factory 文档中的组件。

为了消除困惑，本节将逐步讲解一个创建管道的简单示例。现在，关于第二个问题 JSON，幸运的是，由于门户提供了良好的模板，你并不需要深入了解 JSON。你只需要填写必要的信息即可。

创建管道编排的第一步是创建链接服务。点击“新建数据存储”按钮即可完成此操作，该按钮会显示一个包含 18 个可连接数据存储的列表。花些时间浏览该列表，您会发现其中包含文件系统、ODBC、OData、关系型存储（如`Sybase`、`Oracle`、`DB2`、`SQL Server`和`SQL DB`）以及非关系型存储（如`Azure Storage`和`HDFS`）等数据存储。这个列表相当全面。

选择任意数据存储后，会在右侧的“草稿”边栏中填充一个特定于该数据存储的`JSON`模板。数据存储模板的一大优点是它们所需的信息基本相同：名称、类型和连接字符串。由于您正在选择数据存储类型，因此`type`字段会被默认填充，`name`字段也会被默认填充。例如，以下是`Azure Storage`数据存储的模板：

```json
{
  "name": "AzureStorageLinkedService",
  "properties": {
    "type": "AzureStorage",
    "description": "",
    "typeProperties": {
      "connectionString": "DefaultEndpointsProtocol=https;AccountName=;AccountKey="
    }
  }
}
```

请注意，名称中包含“LinkedService”。因此，创建新的数据存储或新的计算资源都会创建一个链接服务。如上所述，链接服务本质上是数据源的连接字符串。因此，数据存储与计算资源的区别在于：数据存储代表关系型或半关系型数据的存储，而计算资源代表可以承载活动执行的资源，例如`HDInsight`或`Azure ML`。第 12 章将讨论`Azure HDInsight`，第 14 章将介绍`Azure ML`（机器学习）。

此外，在创建数据存储链接服务时，根据数据存储的不同，通常您只需填写连接字符串信息。在上面的示例中，实际上只需填写帐户名称和帐户密钥即可。

花几分钟时间点击不同的数据存储类型，看看它们需要什么样的连接信息。一个有趣的数据存储是`HDFS`，即`Hadoop`分布式文件系统，它是`Hadoop`集群的内置文件系统。其`JSON`连接需要额外的信息，但格式仍然与其他存储类似。对于计算链接服务，连接需要更多信息，稍后您将看到一个示例。

为了演示其工作原理，我创建了一个名为`scottkleinw2`的新`Azure`存储帐户，然后创建了一个`Data Factory Azure Storage`数据存储。我填写了连接信息（`AccountName`和`AccountKey`），然后点击了“部署”。现在，我拥有了一个`Azure Storage`链接服务，如图 7-5 所示。

![A417852_1_En_7_Fig5_HTML.jpg](img/A417852_1_En_7_Fig5_HTML.jpg)

**图 7-5.** 创建`Azure Storage`链接服务

关于安全性，创建链接服务时凭证是如何存储的？以图 7-5 所示的最近场景为例。访问`Azure Storage`帐户所需的信息（包括帐户名称和帐户密钥）作为连接字符串输入。当链接服务部署后，凭证会被加密并内部存储在`Azure Data Factory`中，并且仅对`Azure Data Factory`可用。这同样适用于任何其他链接服务的连接信息，例如`Azure SQL Database`。

回到这个示例，这是一个指向数据存储的链接服务，数据当前位于该存储中，等待对数据执行某种类型的处理或活动。因此，下一步是创建一个新的链接服务，用于对该数据执行某种类型的操作。所以，点击“新建计算”按钮来创建一个新的计算链接服务。并探索不同类型的计算链接服务。只有少数几种，包括`HDInsight`（按需或现有）、`Azure Batch`、`Azure ML`（机器学习）和`Azure Data Lake Analytics`（`ADLA`）。

对于这个示例，我想创建一个新的按需`HDInsight`集群。这将自动在运行时创建一个`HDInsight`集群，并在处理完成且经过特定的空闲时间后将其删除。继续选择按需`HDInsight`集群，注意它遵循相同的模式：名称、类型和集群信息。不同之处在于，由于它是在运行时创建的，您只需指定集群大小、集群类型（`Windows`或`Linux`）、版本、空闲时间以及您之前创建的存储链接服务名称。`Azure Storage`链接服务用于存储`HDInsight`处理产生的数据（例如，`Hive`作业的日志）。您可以选择将这些日志存储在您提取数据的同一存储中，或者存储在不同的帐户中。

通过将属性替换为以下值来配置集群：

*   `clusterSize`: 2
*   `timeToLive`: 00:02:00
*   `osType`: Windows
*   `version`: 3.4
*   `linkedServiceName`: AzureStorageLinkedService

点击“部署”以保存并部署链接服务。点击新的`HDInsight`链接服务以显示以下内容：

```json
{
  "name": "HDInsightOnDemandLinkedService",
  "properties": {
    "description": "",
    "hubName": "mytestdatafactory1_hub",
    "type": "HDInsightOnDemand",
    "typeProperties": {
      "version": "3.4",
      "clusterSize": 2,
      "timeToLive": "00:02:00",
      "osType": "Windows",
      "coreConfiguration": {},
      "hBaseConfiguration": {},
      "hdfsConfiguration": {},
      "hiveConfiguration": {},
      "mapReduceConfiguration": {},
      "oozieConfiguration": {},
      "sparkConfiguration": {},
      "stormConfiguration": {},
      "yarnConfiguration": {},
      "additionalLinkedServiceNames": [],
      "linkedServiceName": "AzureStorageLinkedService"
    }
  }
}
```

这段代码非常有趣，因为它展示了`HDInsight`可用的不同集群配置属性。这些属性并非必需，但为按需`HDInsight`集群链接服务指定了更精细的配置。

到目前为止的示例中，已经创建了`Azure Storage`数据存储和按需`HDInsight`集群链接服务，但仍然还有一些工作要做。创建管道的下一步是创建数据集。通常，管道会有一个输入数据集和一个输出数据集。输入数据集将指定源数据（即数据的位置）。您的链接服务仅指向`Blob Storage`帐户；数据集将指定要处理的容器/文件夹和文件。输出数据集将指定用于存放活动结果的容器/文件夹。

在门户中点击“新建数据集”选项，并选择`Azure Blob Storage`。其`JSON`看起来会相当复杂且令人不知所措，但一旦您仔细查看其内容，就会发现它其实并不难。如果您打算对数据进行分区（例如，您想根据月/日/年将数据分到不同的文件夹），`JSON`已经进行了预格式化，以帮助您轻松提供必要的信息。

对于这个示例，您不需要这样做，因为这将作为输入数据集，因此其`JSON`将如下所示，它简单地指向`HDInsight`集群将从中提取数据的容器/文件夹和文件名、文本类型和文本分隔符，以及数据输入切片可用的频率。`external`属性指定数据不是在`Data Factory`服务内部生成的。

```json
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
      "frequency": "Month",
      "interval": 1
    },
    "external": true,
    "policy": {}
  }
}
```

您将部署输入数据集，然后重复该过程创建输出数据集，这次将`folderPath`属性更改为指定输出文件夹，并删除`external`属性（因为此处不需要），然后部署输出数据集。

```json
{
"name": "AzureBlobOutput",
"properties": {
"type": "AzureBlob",
"linkedServiceName": "AzureStorageLinkedService",
"typeProperties": {
"folderPath": "adfsample/output",
"format": {
"type": "TextFormat",
"columnDelimiter": ","
}
},
"availability": {
"frequency": "Month",
"interval": 1
}
}
}
```

关于分隔符的简单说明。前面的示例引用了一个文本文件（CSV 文件），其列以逗号分隔。Azure 数据工厂支持任何分隔符，包括自定义分隔符，只要该分隔符是单个字符即可。

数据集已准备就绪，因此最后一步是通过点击“新建管道”来创建实际管道。正是在管道中定义了活动。如下方代码所示，正在创建并执行一个类型为`HDInsightHive`的活动，这意味着当管道执行时，将创建按需 HDInsight 集群，并执行`scriptPath`属性中`gethightemp.hql`文件里指定的特定 HIVE 查询。

该活动将使用`inputs`和`outputs`属性中指定的数据集作为其输入和输出。`defines`部分指定了将作为配置值传递给 HIVE 脚本的运行时设置。

```json
{
"name": "TestPipeline",
"properties": {
"description": "",
"activities": [
{
"type": "HDInsightHive",
"typeProperties": {
"scriptPath": "adfsample/gethightemp.hql",
"scriptLinkedService": "AzureStorageLinkedService",
"defines": {
"inputtable": "wasb://adfsample@scottkleinw2.blob.core.windows.net/input",
"outputtable": "wasb://adfsample@scottkleinw2.blob.core.windows.net.blob.core.windows.net/ouput"
}
},
"inputs": [
{
"name": "AzureBlobInput"
}
],
"outputs": [
{
"name": "AzureBlobOutput"
}
],
"policy": {
"concurrency": 1,
"retry": 3
},
"scheduler": {
"frequency": "Month",
"interval": 1
},
"name": "RunHiveActivity",
"linkedServiceName": "HDInsightOnDemandLinkedService"
}
],
"start": "2016-04-01T00:00:00Z",
"end": "2016-04-02T00:00:00Z",
"isPaused": false,
"hubName": "mytestdatafactory1_hub",
"pipelineMode": "Scheduled"
}
}
```

请记住，活动并不强制要求必须有输入，但为了本例的目的以及可视化管道的图示，我们包含了一个输入。

一旦管道配置并发布，创建管道编排的工作就完成了。返回到`MyTestDataFactory1`主边栏选项卡，点击**图表**磁贴，即可打开图表边栏选项卡，其中显示管道及其数据集的概览，如图 7-6 所示。

![A417852_1_En_7_Fig6_HTML.jpg](img/A417852_1_En_7_Fig6_HTML.jpg)

**图 7-6.** 完成的管道图

请注意，管道显示了一个活动，这是正确的。右键单击该活动，然后在上下文菜单中选择**打开管道**，将打开一个图表，其中显示所有指定的活动及其输入。

数据工厂的监控在多个地方进行。在图表中，双击任一数据集会打开该数据集的摘要，其中还包含一个**监控**磁贴，显示更新的数据切片。单击任一数据切片，您可以深入了解该切片的运行情况，并排查任何错误和问题。

活动的监控通过单击数据工厂边栏选项卡上的**监控和管理**磁贴来完成。这将打开一个新网页，该网页也显示管道，但允许您深入了解活动本身，查看活动的所有执行情况、状态以及任何错误。第 8 章将介绍管道的监控和管理方面。

现在，这是一个非常简单的示例，旨在向您介绍 Azure 数据工厂以及如何创建数据工厂，探索数据工厂的关键组件，并了解 Azure 数据工厂的整体外观和操作体验。下一节将展示如何使用 Visual Studio 完成同样的工作。

### Visual Studio

很高兴看到微软拥抱 Visual Studio，将其作为处理众多 Azure 分析和大数据服务的手段。这样做的整体目标，是让创作、管理和部署体验变得更加轻松和丰富。Visual Studio 在生产力和效率方面是一个功能非常丰富的开发环境，因此，能够以交互方式创作和部署 Data Factory 解决方案的益处是不可否认的，其中包括与图表视图、服务器资源管理器以及用于编辑 JSON 的丰富 IntelliSense 的集成。

首先，你需要下载并安装 Azure Data Factory Tools for Visual Studio，地址如下：

[`https://visualstudiogallery.msdn.microsoft.com/371a4cf9-0093-40fa-b7dd-be3c74f49005`](https://visualstudiogallery.msdn.microsoft.com/371a4cf9-0093-40fa-b7dd-be3c74f49005)

安装完成后，通过选择 `DataFactory` 模板来创建一个新的 Data Factory 项目，然后选择“空 Data Factory 项目”，如图 7-7 所示。

![A417852_1_En_7_Fig7_HTML.jpg](img/A417852_1_En_7_Fig7_HTML.jpg)

**图 7-7.** 在 Visual Studio 中创建 Data Factory 项目

创建 Data Factory 管道的流程与在门户中创建 Data Factory 相同：首先创建链接服务，然后是数据集，最后是管道。

项目创建完成后，打开解决方案资源管理器，注意其解决方案结构几乎与门户中的结构相同，即你会看到链接服务、管道和表。在 Azure Data Factory 中，表本质上是数据的命名视图。可以将表视为数据集。

出于某些原因，Visual Studio 的 Data Factory 工具团队并未完全沿用门户团队的命名约定，因此在 Visual Studio 中，数据集被称为表。这没问题，因为它们的功能相同，且 JSON 完全一致，这意味着，要遵循此示例，你可以简单地从门户中复制粘贴到 Visual Studio 中。太棒了。

因此，右键单击“链接服务”并选择“添加”>“新建项”。在“添加新项”对话框中，选择“Azure 存储链接服务”，如图 7-8 所示，然后单击“添加”。

![A417852_1_En_7_Fig8_HTML.jpg](img/A417852_1_En_7_Fig8_HTML.jpg)

**图 7-8.** 向项目添加 Azure 存储链接服务

请注意，此处的 JSON 模板与之前在门户示例中看到的模板完全相同。因此，你可以直接从门户复制 `AzureStorageLinkedService` 的 JSON 代码，粘贴到 Visual Studio 中，然后保存。

创建另一个链接服务，这次选择“HDInsight 按需链接服务”模板。从门户复制 `HDInsightOnDemandLinkedService` 的代码，粘贴到这里，然后保存。

对于数据集，在解决方案资源管理器中右键单击 `Tables` 文件夹，选择“添加”>“新建项”，在“添加新项”对话框中，单击 Azure Blob 模板，然后单击“添加”。从门户复制 `AzureBlobInput` 数据集的代码，粘贴到 Visual Studio 中。对 `AzureBlobOutput` 重复此过程。

最后，在解决方案资源管理器中右键单击 `Pipelines` 文件夹，选择“添加”>“新建项”，在“添加新项”对话框中，单击“Hive 转换管道”模板，然后单击“添加”。返回门户，复制 `TestPipeline` 的 JSON，粘贴到 Visual Studio 中。

保存管道后，管道屏幕将一分为二，上方是管道图表，下方是 JSON，如图 7-9 所示。

![A417852_1_En_7_Fig9_HTML.jpg](img/A417852_1_En_7_Fig9_HTML.jpg)

**图 7-9.** 在 Visual Studio 中保存的管道

再次说明，这是一个简单的示例，但希望通过它，你能看到创作 Data Factory 管道是多么强大且简单。将 Data Factory 发布到 Azure，只需在解决方案资源管理器中右键单击项目，然后单击“发布”即可。此时会出现一个“发布”对话框，指引你完成发布 Data Factory 的过程。

在“配置 Data Factory”页面上，选择“创建新的 Data Factory”选项，为 Data Factory 输入唯一名称，选择合适的订阅、资源组和区域，然后单击“下一步”。

在“发布项”页面上，确保所有 Data Factory 对象均已选中，然后单击“下一步”。在“摘要”页面上，单击“下一步”开始部署过程。Visual Studio 使用之前安装 Azure Data Factory Tools for Visual Studio 时附带的基础 REST API 来部署 Data Factory 管道。部署完成后（这不会花费太长时间），你可以返回门户刷新 Data Factory 列表，然后在指定 Data Factory 的“Data Factory”边栏选项卡上，单击“图表”磁贴。从那里，你可以像往常一样监控和排查 Data Factory 的问题。

### 场景

如前所述，本章仅旨在向你介绍 Azure Data Factory。与本书中其他 Azure 服务介绍章节（例如第 5 章关于 Stream Analytics 和第 3 章关于 IoT 中心）类似，本章旨在为理解 Azure Data Factory 奠定基础，并延续第 6 章的示例。诚然，Azure Data Factory 本身足以用多个章节来详述，但这并非本章或本书的意图。

不过，我想提供不止一个示例，因此经 Data Factory 工程团队许可，我将带您了解 Cortana Intelligence 库中的一个示例——**车辆遥测分析**示例，该示例大量使用了 Azure Data Factory。此示例可免费下载并安装到您的 Azure 订阅中。您可以在以下链接找到该示例：

[`https://gallery.cortanaintelligence.com/SolutionTemplate/Vehicle-Telemetry-Analytics-9`](https://gallery.cortanaintelligence.com/SolutionTemplate/Vehicle-Telemetry-Analytics-9)

页面右上角有一个链接，可将此解决方案部署到您自己的订阅中，我强烈推荐您这样做。页面底部则提供了操作手册和技术指南的链接，我也强烈建议您下载。该指南会带您了解解决方案的架构概览、所涉及的服务，并包含一个选项卡，您可以在其中深入探索该解决方案。

此示例的基础很简单：我们日常驾驶的汽车技术已取得了巨大进步。如今的汽车包含了无数传感器，几乎能追踪车辆的方方面面，其中许多传感器还连接到了互联网。没错，这就是联网汽车。正如链接中所述，预计到 2020 年，道路上大多数汽车都将接入互联网。

那么，鉴于联网汽车这一主题的发展趋势，不难想象汽车制造商如何利用这些信息来提高我们汽车的安全性和可靠性。嘿，如果这能改善我的驾驶体验，我举双手赞成。另一方面，汽车保险公司则可以利用这些信息来判断我的驾驶习惯模式。就个人而言，我并不热衷于此。我最不希望发生的事就是保险公司给我打电话。“克莱恩先生，我们注意到您今天油门踩得很重，刹车也很急。”我肯定会对着电话大喊：“从我的车里滚出去！”这太“老大哥”了。然而，如果我是一名好司机，我优秀的驾驶习惯被保险公司注意到了，并且他们利用这些信息，根据我出色的驾驶记录和习惯降低我的保费，那可真是“叮当响”的好事！

但您明白这意味着什么，所以这个示例展示了如何使用 Azure Data Factory 和 Cortana Intelligence 套件的其他 Azure 服务来创建一个解决方案，该方案旨在捕捉驾驶习惯和车辆性能的实时洞察与预测分析的精髓。

该解决方案使用了 Cortana Intelligence 套件中的多项 Azure 服务，包括：

*   **事件中心**：用于车辆遥测数据的接收。

*   **Stream Analytics**：遵循热路径和冷路径，利用 Stream Analytics 通过 Power BI 仪表板提供实时洞察，并进行长期存储以供下游批量分析。

*   **机器学习**：用于通过预测分析检测异常。

*   **HDInsight**：用于大规模数据处理。

*   **Data Factory**：负责管道的编排、调度、管理和监控。

这些服务协同工作，形成了图 7-10 所示的架构。

![A417852_1_En_7_Fig10_HTML.jpg](img/A417852_1_En_7_Fig10_HTML.jpg)

**图 7-10. 车辆遥测解决方案示意图**

基于上述架构，Azure Data Factory 在整个流程和解决方案中扮演着重要角色。一个名为“车辆远程信息处理模拟器”的应用程序会产生车辆数据，包括诊断信息、车辆驾驶模式以及传感器信息。这些数据随后被发送到 Azure 事件中心。

一个 Azure Stream Analytics 作业会从事件中心和 Azure Blob 存储中提取数据，该 ASA 作业中的三个不同查询会将数据发送到三个不同的输出：Azure SQL 数据库、Azure Blob 存储和另一个事件中心。ASA 作业提取的 Azure Blob 存储数据仅仅是包含 VIN 码到汽车型号映射的车辆目录参考数据。

随后，Azure Data Factory 负责协调管理许多其他流程，如图 7-11 所示。这些流程包括生成额外的模拟车辆数据，以进行更丰富的批量分析，并确保数据量具有足够的代表性。

![A417852_1_En_7_Fig11_HTML.jpg](img/A417852_1_En_7_Fig11_HTML.jpg)

**图 7-11. 车辆遥测编排管道**

沿着示意图向下看，右侧您可以了解如何使用其他管道来触发 HDInsight 和 Azure 机器学习操作，从而实现批量数据的转换与处理。Azure 机器学习操作会查找数据中的异常，并将任何异常数据发送到 Azure Blob 存储。

作为管道工作流的一部分，Azure 机器学习 Web 服务端点的批量评分端点会被注册为 Data Factory 链接服务，然后通过 Data Factory 批量评分活动来实现操作化。

作为数据分析的一部分，Azure Data Factory 包含多项活动，用于分析不同类型的驾驶模式，包括激进驾驶和节油驾驶模式。

要实际查看此解决方案，请点击上方链接中的“部署”按钮。在部署过程中，会出现一个解决方案模板网页，显示部署进度。部署完成后，您需要下载车辆遥测模拟器，方法是在解决方案模板中点击“车辆遥测模拟器”节点，然后点击“下载”按钮，该操作将下载一个名为 `careentgenerator.zip` 的压缩文件。

此压缩文件包含 `CarEventGenerator` Visual Studio 解决方案以及已准备好的 `CarEventGenerator` 可执行文件。运行该可执行文件以启动数据生成过程，并查看整个解决方案的运作情况。

正如网站上明确说明的那样，当您不主动使用此解决方案时，请停止数据生成器服务。运行数据生成器（`CarEventGenerator.exe`）会产生费用。

您的课后作业是审查此解决方案的 Azure Data Factory，包括其管道、活动、数据集和链接服务，以了解此解决方案是如何构建的。但请记住，在不使用此解决方案时，请关闭 `CarEventGenerator.exe` 可执行文件。