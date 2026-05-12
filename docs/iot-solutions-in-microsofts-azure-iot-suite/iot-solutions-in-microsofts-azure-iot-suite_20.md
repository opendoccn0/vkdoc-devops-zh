# 6. 实时数据流

第 5 章介绍了 `Azure Stream Analytics` 及其在实时数据流方面的强大功能和主要优势。该章还逐步介绍了如何创建一个 `Stream Analytics` 作业，并探讨了许多用于配置 `Stream Analytics` 作业的设置。现在是时候将数据继续其旅程的下一阶段，并实施在第 5 章中学到的知识了。

回顾一下，数据由多个设备生成并发送到 `Azure IoT Hub`。本章将应用在第 5 章中学到的知识，连接 `Azure IoT Hub` 和 `Stream Analytics`，使数据能够继续其旅程。为此，您将配置在第 5 章中创建的 `Stream Analytics` 作业，以创建输入和输出源，然后定义将数据从 `Azure IoT Hub` 移动到所选目标的查询。



### 配置流分析作业

数据存放于 Azure IoT 中心后，流程的下一步是使用 Azure 流分析从 Azure IoT 中心提取数据，并将其移动到需要进一步处理的位置。在此示例中，你将从 Azure IoT 中心提取数据，并将其存储到 Azure Data Lake Store 中。下一章将详细讨论 Azure Data Lake Store，但本章将快速创建一个 Data Lake Store，以便数据拥有目的地。

如果尚未打开 Azure 门户，请打开常用浏览器，导航至 `portal.azure.com` 并登录。门户加载后，若在创建流分析作业时选择了“固定到仪表板”选项，上一章创建的 `MyPiStreamAnalytics` 流分析作业磁贴应会出现在仪表板上。

如果未选择“固定到仪表板”，你可以通过在门户顶部搜索来查找流分析作业。在“搜索资源”搜索框中，键入 `stream analytics`，然后从搜索选项下拉列表中选择 `Stream Analytics jobs` 选项。所有现有的流分析作业（包括 `MyPiStreamAnalytics` 作业）都会列出，如图 6-1 所示。

![A417852_1_En_6_Fig1_HTML.jpg](img/A417852_1_En_6_Fig1_HTML.jpg)

图 6-1.

Azure 流分析作业列表

从列表中选择 `MyPiStreamAnalytics` 作业，将打开“属性”和“概述”窗格，如图 6-2 所示，现在可以从此处配置流分析作业。

![A417852_1_En_6_Fig2_HTML.jpg](img/A417852_1_En_6_Fig2_HTML.jpg)

图 6-2.

Azure 流分析的“属性”和“概述”窗格

完成流分析作业配置所需的三个步骤是：创建输入、创建输出以及定义查询。让我们从创建输入开始。

#### 创建输入

输入将定义从何处提取数据以开始路由过程。在“概述”窗格中，单击 `Inputs` 磁贴，这将打开 `Inputs` 窗格。窗格中将列出所有现有的输入，显示输入别名、源和源类型。由于这是一个新的流分析作业，不应存在任何输入，因此请单击 `Inputs` 窗格上的 `+Add` 链接。

在 `New Input` 窗格中，提供输入名称 `iothubinput`，然后按如下方式配置其余输入：

* 源类型：数据流
* 源：IoT 中心
* 订阅：使用当前订阅中的 IoT 中心
* IoT 中心：`MyPi3IoTHub`
* 终结点：消息传送
* 共享访问策略名称：`iothubownder`
* 使用者组：`$Default`
* 事件序列化格式：JSON
* 编码：UTF-8

配置完成后，`New Input` 窗格应如图 6-3 所示。IoT 中心是第 3 章创建的中心，许多属性将使用默认值，例如终结点、使用者组、事件序列化格式和编码。但是，在单击 `Create` 按钮之前，最好确保这些属性设置正确。

![A417852_1_En_6_Fig3_HTML.jpg](img/A417852_1_En_6_Fig3_HTML.jpg)

图 6-3.

为 IoT 中心添加新的 Azure 流分析作业输入

由于来自传感器并存储在 Azure 中心的数据是 JSON 格式，因此需要配置输入以了解应使用哪种格式来接收传入数据。对于编码，目前仅支持 UTF-8。`Endpoint` 属性有两个值：`Messaging` 和 `Operations Monitoring`。在处理来自设备的流式消息时（如本例所示），应选择 `Messaging`。在处理遥测和元数据时，请使用 `Operations Monitoring` 值。

在创建输出之前，有几个概念需要详细讨论，例如区分数据流和参考数据，以及理解使用者组，因此接下来的几节将简要讨论这些概念。

##### 数据流与参考数据

从输入向导可以看出，有两种源类型：数据流和参考数据。添加参考数据作为输入是可选的，但每个 Azure 流分析作业至少需要一个数据流输入。数据流是一系列连续的、无边界的事件，如你所见，这些事件来自 IoT 中心、事件中心或 Blob 存储。在本书的示例中，使用了 IoT 中心，因为它针对在 IoT 场景中从联网设备收集数据进行了优化。事件中心类似，但将在本书后面讨论：IoT 中心和事件中心之间存在一些差异。

参考数据正如你所想：辅助数据，这些数据是静态的或变化非常不频繁，用作查找或关联数据。目前，参考数据输入的唯一选项是 Azure Blob 存储。

##### 使用者组

使用者组允许你虚拟化一个队列。该术语及其用法通过 Apache Kafka 得以普及，Apache Kafka 允许多个使用者使用自己的消息“流”，并针对队列保留管理消息指针。这在系统由多个外部第三方使用，尤其是在 IoT 场景中（使用者对消息内容的不同滑动窗口计算周期感兴趣）特别有用。



#### 创建输出

下一步是创建输出。本示例将把数据存储在 Azure Data Lake Store 中，这是一个为大数据分析工作负载设计的超大规模数据存储库。不过，该存储库目前还不存在，因此我们需要先创建它。

Azure Data Lake Store 将在下一章中详细讨论，所以在本章中你只需创建它。在门户中，依次选择**新建** ➤ **智能 + 分析** ➤ **Data Lake Store**，如图 6-4 所示。

![A417852_1_En_6_Fig4_HTML.jpg](img/A417852_1_En_6_Fig4_HTML.jpg)

**图 6-4.** 创建 Azure Data Lake Store 账户

此时会打开**新建 Data Lake Store** 边栏选项卡，如图 6-5 所示，创建 Data Lake Store 需要填写或选择的内容并不多。只需为其命名，选择相应的资源组和位置，选择适当的定价选项，然后单击**创建**即可。

![A417852_1_En_6_Fig5_HTML.jpg](img/A417852_1_En_6_Fig5_HTML.jpg)

**图 6-5.** 新建 Data Lake Store 边栏选项卡

对于定价选项，请下拉列表以显示可用的定价选项。如果你不确定哪个选项适合你的解决方案，请单击**定价选项**字段上方的信息图标，系统将显示说明和链接，以供你阅读有关这些选项的更多信息。

**即用即付**选项根据存储量按月收费。**月度承诺**套餐可提供高达 32% 的折扣，优于即用即付定价。请单击信息弹出窗口中的链接以获取更多信息，但你肯定需要计算哪种方案最适合你的解决方案。

在撰写本文时，唯一可创建 Azure Data Lake Store 的位置是“美国东部 2”和“美国中部”数据中心。未来几个月和几年内，将有更多数据中心和区域上线。

不到一分钟，Azure Data Lake Store 就应该创建完成，并显示**概览**和**设置**边栏选项卡。

如前所述，Azure Data Lake Store 的主题将在下一章中讲解，因此下一步是配置 Azure Stream Analytics 作业输出。可以通过单击主仪表板上的磁贴或按照前面概述的方法搜索，返回 Stream Analytics 作业。

进入 Stream Analytics 作业后，你将返回**属性**和**概览**窗格，如图 6-2 所示。不过，这次请单击**输出**磁贴，这将打开**输出**窗格。任何现有的输出都将列在窗格中，显示输出别名和同步。同样，由于这是一个新的 Stream Analytics 作业，应该没有输出，因此请单击**输出**窗格上的 **+添加** 链接。

在**新建输出**窗格中，**同步**属性将自动默认为 `Event Hub`，因此请将其更改为 `Data Lake Store`。如前所述，列表选项包括热路径/冷路径目标。热路径目标包括 `Power BI` 或 `Event Hub`。冷路径目标包括 `SQL Database` 甚至是 `Blob Storage`。下面列表中的某些目标既可以是热路径也可以是冷路径，具体取决于数据在处理前在目标中停留的时间。例如，`Blob Storage` 和 `Data Lake Store` 既可以是热路径也可以是冷路径。如果数据被放入 `Blob Storage` 并由 `Azure HDInsight` 快速处理，则可以将其视为数据的热路径。

选择 `Data Lake Store` 选项后，你会立即注意到窗格迅速变为图 6-6 所示的内容，其中要求你授权连接到上面创建的 Azure Data Lake Store。此授权将授予 Azure Stream Analytics 对你 Azure Data Lake Store 账户的永久访问权限。

![A417852_1_En_6_Fig6_HTML.jpg](img/A417852_1_En_6_Fig6_HTML.jpg)

**图 6-6.** 授予输出对 Azure Data Lake Store 的访问权限

如果以后由于某种原因需要撤销访问权限，你可以删除整个 Stream Analytics 作业、删除此输出或更改账户密码。最简单的方法可能是删除并重新创建输出。

因此，单击**授权**按钮，并在出现提示时输入相应的授权凭据，通常是你 Azure 订阅的凭据。值得一提的是，此过程会生成一个 Azure Active Directory (AAD) 令牌，但不会生成刷新令牌。如果在此处使用 Microsoft 账户进行身份验证，你将获得一个有效期为 48 小时的令牌；而如果使用工作或学校账户进行身份验证，则该令牌的有效期为两周。

授权成功后，Azure Data Lake Store 输出的其余配置选项将显示在**新建输出**边栏选项卡中，如图 6-7 所示。接下来，按如下方式配置其余的输入：

![A417852_1_En_6_Fig7_HTML.jpg](img/A417852_1_En_6_Fig7_HTML.jpg)

**图 6-7.** 配置 Stream Analytics 作业输出

*   **输出别名：** `temperatureadls`
*   **账户名称：** `temperature`
*   **路径前缀模式：** `tempcluster/logs/{date}`
*   **日期格式：** `YYYY/MM/DD`
*   **事件序列化格式：** `JSON`
*   **编码：** `UTF-8`
*   **格式：** `Line separated`

`Path Prefix Pattern` 既设置也定位了传入 Data Lake Store 的文件位置。与 `Date Format` 字段一起，这两个字段有助于组织和定义流式数据的路径和位置。为了便于组织，有两个内置变量可用：`{date}` 和 `{time}`。

在图 6-7 中，指定了路径 `tempcluster/logs`，并附加了变量 `{date}`，且使用了日期格式 `YYYY/MM/DD`。因此，数据将存储在如下路径中：

```
/tempcluster/logs/2016/06/15
/tempcluster/logs/2016/06/16
```

依此类推。

`{date}` 和 `{time}` 变量可以使用多次。或者，也不强制要求必须使用这些变量。这种时间粒度由 Azure 数据工厂 (ADF) 使用，它通常配置为每小时左右拾取一次数据。如果像本示例中那样使用 Azure Data Lake Store 来存储设备数据，则可以通过 Azure 数据工厂使用 Azure Data Lake Analytics (ADLA) 或 HDInsight 来处理数据。Azure 数据工厂、Azure Data Lake Analytics 和 HDInsight 将在后续章节中介绍。

对于此输出，请注意输出将数据以 `JSON` 格式保存到 Azure Data Lake Store 中。目前，有三种选项可用于指定事件输出格式：`JSON`、`CSV` 和 `Avro`。`Avro` 是一种 Apache 数据序列化格式，通常与 Hadoop 一起使用，支持紧凑快速的二进制数据格式、丰富的数据结构，以及通过容器文件存储持久化数据的能力。微软在几年前发布了 Microsoft Avro 库，可通过 Nuget 安装。该库可用于将对象和其他结构序列化为流，以便将其持久化到数据库或文件等数据源中。

如上所述，它通常与 Hadoop（以及 HDInsight）一起使用，作为在 MapReduce 作业中表示复杂数据结构的一种便捷方式。Avro 文件的结构支持 MapReduce 编程模型，其额外优势是文件可以分割，从而允许在文件中任意位置进行查找，并从特定块开始读取。有关 Apache Avro 的更多信息，请访问 [`avro.apache.org/`](http://avro.apache.org/)。

对于格式，有两个选项：`line separated` 和 `array`。`Line separated` 指定输出的格式将使每个 JSON 对象用新行分隔。`Array` 指定对象将被格式化为 JSON 对象数组。



如果你尚未操作，请先在“创建输出”边栏选项卡上点击“创建”。点击“创建”后，Stream Analytics 将验证与 Azure Data Lake Store 的连接，创建该输出，并将其添加到 Stream Analytics 作业中。

此时，输入和输出已创建完成（见图 6-8），因此下一步是编写查询来“连接”输入和输出，以继续传感器数据的流动。

![A417852_1_En_6_Fig8_HTML.jpg](img/A417852_1_En_6_Fig8_HTML.jpg)

图 6-8. 定义输入和输出的 Azure Stream Analytics 作业概览

#### 定义查询

Azure Stream Analytics 的精妙之处在于，只需点击几下即可轻松创建一个 Stream Analytics 作业，其结果便是实时事件处理。这一过程的核心在于数据转换能力，它以类似 SQL 的语言表达。一旦定义了输入和输出，ASA 真正的强大之处和吸引力便在于其用于描述转换的声明式查询模型，从而无需处理复杂的流处理系统。如果你熟悉 T-SQL，就能轻松编写 Stream Analytics 查询。

这种类似 SQL 的查询语言是 T-SQL 语法的一个子集，提供了许多相同的关键字，包括 `SELECT`、`FROM`、`WHERE`、`GROUP BY`、`CASE`、`HAVING`、`JOIN` 等等。

基本的查询是一种简单的传递查询，它从输入中获取数据并将其传递到输出，如图 6-9 所示。

![A417852_1_En_6_Fig9_HTML.jpg](img/A417852_1_En_6_Fig9_HTML.jpg)

图 6-9. 简单的传递查询

此查询简单地说就是“从输入别名中选择所有内容并插入到输出别名中”。因此，将方括号中的默认值替换为本章前面创建的输入和输出别名后，查询现在如下所示：

```
SELECT
*
INTO
temperatureadls
FROM
iothubinput
```

通过点击 `Save` 链接来保存查询。Stream Analytics 作业已完成，并可以运行。

如上所述，此操作的作用只是将所有传入数据从 Azure IoT Hubs 移动到 Azure Data Lake Store。在运行作业之前，让我们讨论一下可能的扩展情况。虽然在本示例中只有一个传感器（这里是一个单独的 Raspberry Pi），但如果有多个传感器呢？在我的环境中，我有一个带 DHT22 传感器的 Raspberry Pi 3、一个带 DHT11 传感器的 Raspberry Pi 2、一个带有其 Climate 模块的 Tessel 2，以及一个连接了 FEZ HAT 的 Raspberry Pi3。这四个设备都将数据发送到 Azure IoT Hubs，上面的查询将所有数据发送到 Azure Data Lake Store。如果有数百或数千个传感器呢？也许你会希望更具体地指定数据的发送位置。也许根据传感器的位置或类型，部分数据会被发送到 Azure Blob Storage、Azure SQL Database 或 Azure Event Hubs 以进行不同的处理。这些确实是值得考虑的事项，在下面的“更多查询信息”部分，我将讨论查询如何根据条件帮助清理或过滤数据。

既然我们在这里讨论查询，我还要提一下，可以在查询窗口中编写多个查询以将数据发送到多个输出。例如，可以在 Stream Analytics 作业中执行以下操作：

```
SELECT
*
INTO
temperatureadls
FROM
Iothubinput
SELECT
*
INTO
tempblobstorage
FROM
Iothubinput
```

因此，当作业运行时，Stream Analytics 作业将从定义的输入中选择数据，并将数据路由到两个输出。换句话说，两个输出将获得相同的数据。

### 运行 Stream Analytics 作业

现在，你可以启动 Stream Analytics 作业，打开设备，并开始查看数据通过 Azure IoT Hubs 路由、由 Azure Stream Analytics 拾取，并存入 Azure Data Lake Store 的过程。

通过点击门户底部的 `Start` 按钮来启动 Stream Analytics 作业。会弹出一个窗口询问作业何时开始生成输出。默认选择了`作业开始时间`，这没问题。点击`确定`。Stream Analytics 作业将开始处理数据并生成输出。但是，由于没有数据需要处理，你需要返回并打开设备以开始发送数据。

返回到第 2 章创建的应用程序并运行它，确保所有连接仍然正确，Raspberry Pi 已开启，一切准备就绪。如果一切正常，数据将通过 Raspberry Pi 和温度传感器开始生成。

几分钟后，你应该能够通过两个边栏选项卡中的监视图表看到 Azure IoT Hubs 和 Azure Stream Analytics 中的活动。为了真正验证一切运行正常，我们前往门户中的三个位置。首先，转到 IoT 中心；在“概览”窗格上，你可以看到确实正在接收消息，如图 6-10 所示。

![A417852_1_En_6_Fig10_HTML.jpg](img/A417852_1_En_6_Fig10_HTML.jpg)

图 6-10. Azure IoT Hub 正在接收消息

接下来，回到 Azure Stream Analytics 作业概览窗格，果然，在监视图表中你会看到事件正在被处理，如图 6-11 所示。

![A417852_1_En_6_Fig11_HTML.jpg](img/A417852_1_En_6_Fig11_HTML.jpg)

图 6-11. Azure Stream Analytics 处理的消息

最后，为了验证 Stream Analytics 作业输出确实将数据发送到了 Azure Data Lake Store，请转到 Azure Data Lake Store 账户，在“概览”窗格上，点击 `Data Explorer` 链接。

在左侧导航窗格中，向下钻取到 `tempcluster` 文件夹。回想一下，在创建输出时，路径前缀模式被定义为 `tempcluster/logs/{date}`。因此，深入文件夹结构，你会看到 `logs` 子文件夹，后跟 `year` 和 `month` 子文件夹，如图 6-12 所示。果然，在 `month` 文件夹中有一个文件，其中包含由 Stream Analytics 作业输出插入的温度数据。

![A417852_1_En_6_Fig12_HTML.jpg](img/A417852_1_En_6_Fig12_HTML.jpg)

图 6-12. 插入到 Azure Data Lake Store 的数据

你可以通过简单地点击文件来查看其内容，这将打开文件预览窗格。你也可以在文件预览窗格中点击 `Download` 按钮来下载文件，或者在文件列表中，右键点击文件并从上下文菜单中选择 `Download`。

本章的练习使用了 Stream Analytics 将数据从 Azure IoT Hubs 流式传输到 Azure Data Lake Store。查询并不复杂，并且设置 Azure Data Lake Store 并为其配置 Stream Analytics 输出也相当容易。

下一节将更详细地讨论 Stream Analytics 中的查询，但输出方面还有更多可以做的。另一个有趣的输出是 Power BI。这正是实时分析的核心所在。本书后面有专门的一章来介绍使用 Stream Analytics 输出到 Power BI 的示例。这非常强大，所以如果你现在就跳到那一章，我不会介意的。只不过别忘了回来接着看。☺



还有其他有趣的输出，例如`Azure SQL Database`和`DocumentDB`。`DocumentDB`是一种完全托管的 NoSQL 文档数据库服务。`Document DB`原生支持 JSON 文档，因此如果你以 JSON 格式路由事件，它非常适合用于冷路径或温路径场景。`Azure SQL Database`是一种关系型数据库即服务（PaaS），本质上是作为服务运行的 SQL Server。

虽然本章不会详细演示如何创建额外输出，但会布置一项作业。你运气不错。这项作业是创建一个额外输出，目标可以是`Azure Blob Storage`、`Azure SQL Database`或`DocumentDB`。你应在图 6-8 和图 6-11 中注意到，我已经为`Azure Blob Storage`创建了一个输出。此外，`Azure Blob Storage`输出的`事件序列化格式`属性被设置为 CSV。

另需注意，若要修改`Stream Analytics`作业，必须将其停止。换句话说，要创建新的输入或输出，或者修改特定`Stream Analytics`作业的查询，都必须先停止该作业。

因此，请停止作业并为`Azure Blob Storage`、`DocumentDB`或`Azure SQL Database`之一添加额外输出。下一节关于查询的内容将演示如何修改查询，以将数据同时发送到`Data Lake Store`和同一查询中的另一个输出。

### 更多关于查询的内容

在继续之前，花点时间深入了解`Stream Analytics`的查询语法并涵盖一些 SA 特有的项目会很有帮助。说实话，这其实并不复杂。如前所述，类似 SQL 的查询语言是 T-SQL 语法的一个子集，这使得编写查询非常简单。

其最基本形式是简单的透传查询：

```
SELECT
*
INTO
outputalias
FROM
inputalias
```

可以根据条件应用筛选。以下示例仅通过`WHERE`子句传递`Pi3`设备的事件：

```
SELECT
Device AS DeviceName,
Temp AS Temperature,
Humidity AS Humidity,
Time AS ReadingTime
INTO
outputalias
FROM
Inputalias
WHERE Device = 'Pi3'
```

以下查询添加了另一个常见的 T-SQL 子句`HAVING`，同时引入了 ASA 特有的窗口函数`TumblingWindow`。此示例并非针对特定传感器进行筛选，而是监控 30 秒窗口内的平均温度，仅当平均温度超过 90 度时才传递事件：

```
SELECT
Device AS DeviceName,
Time AS ReadingTime,
Avg(Temp) AS AvgTemperature
INTO
outputalias
FROM
Inputalias TIMESTAMP BY Time
GROUP BY TumblingWindow(second, 30), Device
HAVING Avg(Temp) > 90
```

从上述示例可以看出，`Stream Analytics`通过提供 T-SQL 语法的优秀且全面的子集，使得对事件流执行流式计算变得非常容易。唯一的注意事项是需要理解窗口函数的工作原理，因此本章最后将介绍 ASA 中的窗口函数。

#### 窗口（Windowing）

在处理实时传入事件时，通常需要聚合在指定时间范围内的事件子集。例如，展示 10 秒窗口内的平均温度，或汇总 5 秒窗口内传入事件的值。

为了让`Stream Analytics`中的操作更简便，事件子集通过所谓的窗口来定义，窗口代表时间分组。窗口内包含沿时间轴的事件数据，通过`Stream Analytics`的窗口功能，您可以对该窗口内的事件执行不同的操作。

窗口函数共有三种类型：翻转窗口（Tumbling Window）、跳跃窗口（Hopping Window）和滑动窗口（Sliding Window）。这三种窗口函数的通用语法如下：

```
(timeunit, windowsize)
```

其中，`timeunit`是`windowsize`的时间单位。下表列出了`timeunit`参数的有效值：

| 时间单位 | 缩写 |
| --- | --- |
| 天（day） | dd, d |
| 小时（hour） | Hh |
| 分钟（minute） | mi, n |
| 秒（second） | ss, s |
| 毫秒（millisecond） | Ms |
| 微秒（microsecond） | Mcs |

`windowsize`参数是一个大整数，用于指定窗口的大小。例如：

```
TumblingWindow(second, 30)
```

窗口函数中可使用的最小时间单位为 1 秒。与此相关，一个常见的问题是在查询中使用窗口函数时 ASA 的性能表现。虽然没有具体的数字或文档描述 Azure Stream Analytics 的查询性能，但窗口函数通常要求 ASA 在一段时间内保留一些事件值，这会导致更高的资源利用率。因此，窗口越大、事件数量越多，所需的资源就越多。以下各节将详细讨论每种窗口函数。

##### 翻转窗口（Tumbling Window）

翻转窗口是一系列固定大小的连续时间间隔，且这些时间间隔不重叠。但需要注意，此函数和跳跃窗口函数在窗口的结束时间包含事件，而在开始时间排除事件。这意味着，例如从中午 12 点到下午 1 点的窗口会包含恰好发生在下午 1 点的事件，但不包含发生在中午 12 点的事件。偏移量参数（offset）可以反转此行为，使其包含窗口开始时的事件而排除窗口结束时的事件。

翻转窗口的语法如下：

```
TumblingWindow(timeunit, windowsize, [offset])
```

例如：

```
TumblingWindow(second, 5)
```

你将在第 13 章中看到一个`TumblingWindow`的示例，其中`Azure Stream Analytics`将数据发送到`Power BI`输出。在运行第 13 章的示例时，可以自由添加两个查询，分别将数据发送到`Power BI`和另一个输出（例如`Azure Blob Storage`），这样你可以下载数据并了解输出的内容。

##### 跳跃窗口（Hopping Window）

跳跃窗口与翻转窗口的不同之处在于它们旨在重叠。其通用语法如下：

```
HoppingWindow(timeunit, windowsize, hopsize, [offset])
```

函数中的第三个参数指定了`hopsize`，即窗口重叠时间（换句话说，每个窗口相对于前一个窗口向前移动的时间量）。因此，跳跃窗口的一个示例如下：

```
HoppingWindow(seconds, 10, 5)
```

在此示例中，窗口长度为 10 秒，跳跃间隔为 5 秒，因此最新窗口与前一个窗口重叠了 5 秒。



##### 滑动窗口

`SlidingWindow` 的运行方式与其他两种窗口略有不同。Stream Analytics 会以逻辑方式管理并查看给定长度的所有窗口，仅当有事件进入或离开窗口时才输出事件。每个窗口至少会包含一个事件，并且窗口会以`Epsilon`为增量持续向前移动。

`SlidingWindows` 函数的一般语法如下：

```
SlidingWindow(时间单位, 窗口大小)
```

因此，该函数的使用方式如下：

```
SlidingWindow(second, 5)
```

此查询的一个典型示例如下，其含义是：“统计过去 10 秒内被推文超过 10 次的所有主题及其推文数量”：

```
SELECT Topic, COUNT(*)
FROM TwitterStream
TIMESTAMP BY CreatedAt
GROUP BY Topic, SLIDINGWINDOW(second, 10)
HAVING COUNT(*) > 10
```

一种常见场景是通过查询将包含层次结构的传入 JSON 转换为 CSV 格式。此场景（以及传入的 JSON）稍微复杂一些，但其解决方案是使用`.`语法来访问嵌套字段。例如，如果您的数据格式为`{a:1, b:{x:2, y:3}}`，则可以使用以下查询将其展平：

```
SELECT a, b.x, b.y FROM input
```

窗口函数可能需要一些时间才能熟练掌握，但正如您将在第 13 章中看到的，它们对于实时数据分析具有巨大价值。访问[`https://docs.microsoft.com/en-us/azure/stream-analytics/stream-analytics-window-functions`](https://docs.microsoft.com/en-us/azure/stream-analytics/stream-analytics-window-functions)可以了解窗口函数的入门介绍。

## 总结

本章继续沿用第 4 章的示例，将第 4 章创建的 Azure IoT 中心与第 5 章创建的 Azure Stream Analytics 连接起来。您创建了必要的输入来从 Azure IoT 中心拾取事件，创建了输出以将事件放入 Azure Data Lake Store，并创建了查询来执行和编排数据流。

本章还花了一些时间讨论和查看查询及其与`T-SQL`的相似之处，然后深入介绍了 Stream Analytics 的窗口函数，以及如何使用它们聚合事件子集，从而在特定时间线内获取有价值的事件洞察。

