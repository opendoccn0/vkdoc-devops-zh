# 10. Azure Data Lake Analytics

大数据分析是关于收集和分析大型数据集，以发现有用信息并获取以前未知的宝贵见解。对这些大型数据集的分析有助于揭示隐藏的模式、发现市场趋势、发现未知的关联，并找到宝贵信息的宝藏。

直到最近，处理非常大的数据集还是在物理本地机器集群上进行的。这意味着要花不必要的精力来管理分布式基础设施，而不是专注于数据分析的关键任务。实际上，大数据分析应该专注于运行和管理作业以理解宝贵的数据，而不是配置和调整硬件集群。

从本地计算向云计算的转变，为云中的大数据分析提供了一个平台，通常被称为大数据即服务（`BDaaS`），使企业能够更多地关注服务和获取结果，而不是在不必要的基础设施上浪费时间。本章将讨论这样一种服务——`Azure Data Lake Analytics`。

## Azure Data Lake Analytics

`Azure Data Lake Analytics`是一项相对较新的服务，是智能与分析套件云数据服务的一部分。`Azure Data Lake Analytics`（或`ADLA`）的存在就是为了让大数据分析变得简单。它通过让你完全专注于从数据中提取有价值的见解，而不是关注硬件和基础设施管理来实现这一点。`ADLA`还支持以下关键功能，以确保分析变得简单：

*   **动态扩展**：`ADLA`根据正在处理的数据量或高效完成作业所需的计算能力，按需动态分配资源。

*   **统一查询语言**：`ADLA`包含一种名为`U-SQL`的新查询语言，或称为统一`SQL`，它结合了`SQL`的声明性本质和`C#`的表达能力，允许开发人员利用其现有的知识和技能。

*   **无缝集成**：与`Azure`数据源和服务以及现有的`IT`系统（用于安全、管理和其他投资）无缝协作。

*   **成本效益**：在处理数据时按作业付费。`ADLA`根据需要扩展和缩减，因此你永远不会为作业所需之外的资源付费。

*   **熟悉的工具**：`Visual Studio`集成允许你在熟悉的环境中运行、调试和优化你的代码和查询。

`Azure Data Lake Analytics`是一种从头开始设计，注重性能、可扩展性和易用性的服务。这是一种可以处理数拍字节乃至数艾字节数据并动态扩展的分析服务，同时无需任何代码重写或修改。

通过`Visual Studio`可视化，管理也变得简单，你可以查看作业在规模下运行的情况，并识别性能瓶颈。本章稍后将讨论这个主题。

基于这个简要介绍，本章的剩余部分将重点介绍如何创建和使用`Azure Data Lake Analytics`。

### 创建新的 Data Lake Analytics 账户

可以通过 Azure 门户、PowerShell 或任何受支持的 SDK（如 .NET 和 Java）以及 Azure CLI 或 REST API 来创建 Azure Data Lake Analytics 账户。可选的创建方式有很多，但本例将使用 Azure 门户来创建 ADLA 账户。

在您喜欢的浏览器中导航到 `Portal.Azure.com` 以打开 Azure 门户。进入新门户后，依次选择 **新建 ➤ 智能 + 分析 ➤ Data Lake Analytics**。

此时会打开 **新建 Data Lake Store** 边栏选项卡，如图 10-1 所示，创建 Data Lake Analytics 账户需要输入或选择的内容并不多。只需为其命名；选择相应的订阅、资源组、位置、Data Lake Store 和定价层；然后点击 **创建**。

![A417852_1_En_10_Fig1_HTML.jpg](img/A417852_1_En_10_Fig1_HTML.jpg)

**图 10-1.** 创建 Azure Data Lake Analytics 账户

注意，由于在撰写本文时此服务处于预览阶段，因此唯一可用于创建 Azure Data Lake Analytics 的位置是美国东部 2 数据中心。当此服务正式发布时，将会有更多的数据中心和区域可用。

在本例中，选择了上一章创建的 Data Lake Store。或者，您也可以选择创建一个新的 Data Lake Store。同样，由于该服务处于预览阶段，因此没有可供选择的定价层。请务必选中 **固定到仪表板**，以便轻松访问。

创建 Data Lake Analytics 账户只需一两分钟，因此无需等待太久即可开始使用。说到使用...

### 使用 Azure Data Lake Analytics

如前所述，有多种选项可用于创建和使用 Azure Data Lake Analytics。本节将讨论其中两种：Azure 门户和使用 Visual Studio 的 .NET SDK。我们先从 Azure 门户开始。

#### Azure 门户

创建 Data Lake Analytics 账户后，将显示 **概述** 窗格，如图 10-2 所示。

![A417852_1_En_10_Fig2_HTML.jpg](img/A417852_1_En_10_Fig2_HTML.jpg)

**图 10-2.** Azure Data Lake Analytics 基本信息边栏选项卡

许多属性与其他服务类似，而另一些则特定于 Azure Data Lake Analytics；这里将介绍其中几个。需要强调的其中一项是 **数据资源管理器** 链接。当创建 ADLA 账户时，需要选择的选项之一就是 ADLS 账户。如图 10-2 所示，您可以从 Azure Data Lake Analytics 账户内部访问关联的 Azure Data Lake Store 账户的内容。

此外，可以通过单击 **概述** 窗格中的 **数据源** 项并添加相应的账户，将其他 ADLS 或 Azure 存储账户链接到 ADLA 账户。您还可以通过单击 **概述** 窗格中的 **属性** 项，设置特定 ADLA 账户的最大可同时运行作业数以及最大并行度。

并行度定义为能够同时发生的计算进程的数量。数字越高，性能越好，但成本也会增加。然而，ADLS 中的并行节点不一定意味着并行执行。影响并行度的因素有几个，包括文件大小和查询的编写方式。因此，由于这些因素，您可能拥有 1000 个节点，但任何时候只有 300 个并发执行单元在运行。

另外两个要强调的功能是通过门户运行和管理作业的能力。在 **概述** 窗格中，单击 **新建作业** 项以打开 **新建作业** 窗格，如图 10-3 所示。

![A417852_1_En_10_Fig3_HTML.jpg](img/A417852_1_En_10_Fig3_HTML.jpg)

**图 10-3.** 新建作业窗格

**新建作业** 窗格是创建和提交作业以供执行的地方。一个作业，即一个用于转换和处理数据的分布式和并行化的程序。ADLA 从输入到 ADLA 作业窗格的 U-SQL 查询中接收其指令。例如，以下简单的 U-SQL 查询从 `FROM` 子句中定义的 Azure Data Lake Store 中的源文件读取数据，然后创建一个 `OUTPUT` 子句中指定的新的 CSV 文件：

```
@searchlog =
EXTRACT UserId          int,
Start           DateTime,
Region          string,
Query           string,
Duration        int?,
Urls            string,
ClickedUrls     string
FROM "/Samples/Data/SearchLog.tsv"
USING Extractors.Tsv();
OUTPUT @searchlog
TO "/Output/SearchLog-from-Data-Lake.csv"
USING Outputters.Csv();
```

ADLA/U-SQL 作业可用于执行多种不同类型的数据转换/处理，包括 ETL、机器学习、分析等。U-SQL 将在下一章讨论，它仅仅是描述此类程序的一种方式。

除了要执行的查询之外，作业还要定义作业名称、优先级和并行度。优先级仅设置作业执行的重要性。数字越低，优先级越高。如果两个作业正在等待执行，则优先级较低的作业将首先执行。指定并设置好所有详细信息后，点击 **提交作业** 按钮来执行作业。

当作业运行时，ADLA 会根据优先级和并行度确定要应用于该作业的资源数量。在后台，ADLA 管理作业的执行，包括作业的排队、调度、优化和实际执行。更多信息请参见第 11 章。

作业完成后，可以通过单击 **设置** 边栏选项卡中的 **作业管理** 节点来查看作业执行的详细信息，如图 10-4 所示。

![A417852_1_En_10_Fig4_HTML.jpg](img/A417852_1_En_10_Fig4_HTML.jpg)

**图 10-4.** 作业管理节点

#### 作业管理窗格

作业管理窗格默认会列出最近 30 天的所有作业。你可以点击`Filter`（筛选）按钮，选择不同的时间范围或创建自定义时间范围来更改此设置。此外，还可以按状态、作业名称、作者等条件对作业进行筛选。参见图 10-5。

![A417852_1_En_10_Fig5_HTML.jpg](img/A417852_1_En_10_Fig5_HTML.jpg)

**图 10-5. 作业筛选**

此外，如图 10-4 所示，点击某个特定作业会显示作业详情窗格，其中包含作业摘要以及作业完成所需的各个步骤。在上面的示例中，优先级为 1，并行度为 1，因此准备时间为 17 秒，排队时间为 22 秒，作业执行时间为 29 秒，整体运行时间略超一分钟。下一节将演示如何使用 Visual Studio 执行此特定作业，让您了解作业中实际发生的过程。

作业详情窗格还提供重新提交作业以及查看作业执行的 U-SQL 的功能。如果在作业管理窗格中选择一个当前状态为`Preparing`（准备中）、`Queued`（排队中）或`Running`（运行中）的作业，点击`Cancel Job`（取消作业）按钮将取消该作业，并在必要时回滚所有操作。

在进入 Visual Studio 之前，还有一点需要指出：本章前面我提到了可以从 ADLA 内访问数据资源管理器。ADLA 内的数据资源管理器提供了 U-SQL 目录的视图，此视图是 ADLS 中无法直接获取的。U-SQL 目录用于组织数据和代码，以便 U-SQL 脚本可以共享它们，从而在 ADLA 中实现最佳性能。如图 10-6 所示，U-SQL 目录是一个 Azure SQL 数据库，它是在创建 ADLA 账户时自动创建的。

![A417852_1_En_10_Fig6_HTML.jpg](img/A417852_1_En_10_Fig6_HTML.jpg)

**图 10-6. ADLA 作业目录**

Azure 门户为使用 Azure Data Lake Analytics 提供了一个出色的界面，无论是创建、管理和排查作业，还是探索存储在 Azure Data Lake Store 及其他存储机制（包括 Azure 存储）中的数据，都可以胜任。

然而，门户并非使用 ADLA 的唯一场所，下一节将向您展示如何使用 Visual Studio 创建和运行作业。

### Visual Studio

本节将演示如何使用 Visual Studio，利用本章前面的 U-SQL 代码片段来创建和提交一个 ADLA 作业。该示例将简单地读取一个制表符分隔值文件，并使用 U-SQL 将其转换为逗号分隔值文件。要继续操作，您需要通过 Web 平台安装程序安装适用于 .NET 的 Azure SDK。

在开始编写代码之前，有几件事需要先完成。首先，返回 Azure 门户，打开上面创建的 Azure Data Lake Analytics 账户，然后打开数据资源管理器。在数据资源管理器中，确保选中根节点，并创建一个名为`Samples`的新文件夹；在`Samples`文件夹内，创建一个名为`Data`的子文件夹。

接下来，返回到“概要”边栏选项卡，点击`Sample Scripts`（示例脚本）按钮，然后在“示例脚本”边栏选项卡中，点击`Sample Data Missing`（缺少示例数据）区域，这将把示例数据复制到您的 Azure Data Lake Store 账户中。回到数据资源管理器，您会注意到`Data`文件夹中有 4 个文件，以及一个名为`AmbulanceData`的子文件夹，其中包含大约 18 个文件。

打开记事本或其他文本编辑器，输入本章前面的 U-SQL 代码，并将文件保存为`C:\Temp\SampleUSQLScript.txt`。这就是 Visual Studio 程序将用于执行分析作业的 U-SQL 代码。

打开 Visual Studio，创建一个 C# 控制台应用程序，并将其命名为`ADLAApp`。项目创建后，打开包管理器控制台，因为需要安装几个 Nuget 包才能使用 Azure Data Lake Analytics 和作业。如果包管理器控制台未打开，请点击 Visual Studio 中的`Tools`（工具）菜单，然后选择`Nuget Package Manager ➤ Package Manager Console`。

在包管理器控制台中，分别执行以下四行命令以安装相应的包：

```
Install-Package Microsoft.Azure.Management.DataLake.Analytics -Pre
Install-Package Microsoft.Azure.Management.DataLake.Store -Pre
Install-Package Microsoft.Azure.Management.DataLake.StoreUploader -Pre
Install-Package Microsoft.Rest.ClientRuntime.Azure.Authentication -Pre
```

第一个 Analytics 包提供了与 ADLA 配合使用的账户、作业和目录功能。Store 和 StoreUploader 包提供了账户和文件系统功能，用于实现快速将数据上传到 Azure Data Lake Store。最后一个包提供了基于 ADAL（Azure Active Directory 身份验证库）的身份验证，以与 ADLS、ADLA 和其他 Azure 服务配合使用。

安装完这三个包后，打开`Program.cs`，在现有的`using`语句下方添加以下语句：

```
using System.IO;
using Microsoft.Rest;
using Microsoft.Rest.Azure.Authentication;
using Microsoft.Azure.Management.DataLake.Store;
using Microsoft.Azure.Management.DataLake.StoreUploader;
using Microsoft.Azure.Management.DataLake.Analytics;
using Microsoft.Azure.Management.DataLake.Analytics.Models;
```

接下来，将以下内容添加到`Main()`方法上方的`Class Program`中。请确保提供您自己的 Azure 订阅 ID、ADLA 账户名称和 ADLS 账户名称：

```
private const string SUBSCRIPTIONID = "";
private const string CLIENTID = "1950a258-227b-4e31-a9cf-717495945fc2";
private const string DOMAINNAME = "common";
private static string _adlaAccountName = "";
private static string _adlsAccountName = "";
private static DataLakeAnalyticsAccountManagementClient _adlaClient;
private static DataLakeStoreFileSystemManagementClient _adlsFileSystemClient;
private static DataLakeAnalyticsJobManagementClient _adlaJobClient;
```

接下来，将以下代码添加到`Main()`方法中。如果您的`SampleUSQLScript.txt`文件在`C:\Temp`而不是`D:\Temp`，请务必更正路径。我的文件在`D:\Temp`，不在`C:\Temp`。

```csharp
string localFolderPath = @"d:\temp\";
// 连接到 Azure
var creds = AuthenticateAzure(DOMAINNAME, CLIENTID);
SetupClients(creds, SUBSCRIPTIONID);
// 提交作业
Guid jobId = SubmitJobByPath(localFolderPath + "SampleUSQLScript.txt", "My First ADLA Job");
WaitForNewline("作业已提交。", "等待作业完成。");
// 等待作业完成
WaitForJob(jobId);
WaitForNewline("作业已完成。", "正在下载作业输出。");
// 下载作业输出
DownloadFile(@"/Output/SearchLog-from-Data-Lake.csv", localFolderPath + "SearchLog-from-Data-Lake.csv");
WaitForNewline("作业输出已下载。现在可以退出。");
```

最后，将以下方法添加到`Program.cs`中`Main()`方法的下方：

```csharp
public static ServiceClientCredentials AuthenticateAzure(string domainName, string nativeClientAppCLIENTID)
{
    // 通过交互式弹窗进行用户登录
    SynchronizationContext.SetSynchronizationContext(new SynchronizationContext());
    // 使用现有 AAD“本机客户端”应用程序的客户端 ID。
    var activeDirectoryClientSettings = ActiveDirectoryClientSettings.UsePromptOnly(nativeClientAppCLIENTID, new Uri("urn:ietf:wg:oauth:2.0:oob"));
    return UserTokenProvider.LoginWithPromptAsync(domainName, activeDirectoryClientSettings).Result;
}
public static void SetupClients(ServiceClientCredentials tokenCreds, string subscriptionId)
{
    _adlaClient = new DataLakeAnalyticsAccountManagementClient(tokenCreds);
    _adlaClient.SubscriptionId = subscriptionId;
    _adlaJobClient = new DataLakeAnalyticsJobManagementClient(tokenCreds);
    _adlsFileSystemClient = new DataLakeStoreFileSystemManagementClient(tokenCreds);
}
public static void DownloadFile(string srcPath, string destPath)
{
    var stream = _adlsFileSystemClient.FileSystem.Open(_adlsAccountName, srcPath);
    var fileStream = new FileStream(destPath, FileMode.Create);
    stream.CopyTo(fileStream);
    fileStream.Close();
    stream.Close();
}
public static void WaitForNewline(string reason, string nextAction = "")
{
    Console.WriteLine(reason + "\r\n 按 ENTER 键继续...");
    Console.ReadLine();
    if (!String.IsNullOrWhiteSpace(nextAction))
        Console.WriteLine(nextAction);
}
public static List ListADLAAccounts()
{
    var response = _adlaClient.Account.List();
    var accounts = new List(response);
    while (response.NextPageLink != null)
    {
        response = _adlaClient.Account.ListNext(response.NextPageLink);
        accounts.AddRange(response);
    }
    Console.WriteLine("您有 %i 个 Data Lake Analytics 帐户。", accounts.Count);
    for (int i = 0; i < accounts.Count; i++)
    {
        Console.WriteLine(accounts[i].Name);
    }
    return accounts;
}
public static Guid SubmitJobByPath(string scriptPath, string jobName)
{
    var script = File.ReadAllText(scriptPath);
    var jobId = Guid.NewGuid();
    var properties = new USqlJobProperties(script);
    var parameters = new JobInformation(jobName, JobType.USql, properties, priority: 1, degreeOfParallelism: 1, jobId: jobId);
    var jobInfo = _adlaJobClient.Job.Create(_adlaAccountName, jobId, parameters);
    return jobId;
}
public static JobResult WaitForJob(Guid jobId)
{
    var jobInfo = _adlaJobClient.Job.Get(_adlaAccountName, jobId);
    while (jobInfo.State != JobState.Ended)
    {
        jobInfo = _adlaJobClient.Job.Get(_adlaAccountName, jobId);
    }
    return jobInfo.Result.Value;
}
```

在运行项目之前，有几点需要指出。首先，就像前一章中的 ADLS 示例一样，有一段代码定义了客户端应用程序的客户端 ID 以及所有 Active Directory 设置。你会注意到，其中很多信息（如客户端 ID、域等）都是硬编码的。向 Azure Data Lake 进行身份验证有两种方式：最终用户身份验证和服务到服务身份验证。本示例使用最终用户身份验证，这意味着在尝试与 ADLA 或任何连接到 ADLA 的服务交互时，会验证最终用户的身份。ADLA 使用 Azure Active Directory (AAD) 进行身份验证，每个 Azure 订阅都可以与一个 AAD 实例关联。

上述代码使用的是最终用户身份验证，因此使用了 Azure Active Directory，并采用了一个默认对所有 Azure 订阅可用的客户端 ID。这有助于简化本示例的演示过程，让你能更专注于 ADLS 而非 AAD。然而，如果你想使用自己的 AAD 和应用程序客户端 ID，则需要创建一个 AAD 本机应用程序，然后在 ADLS 代码中使用该 AAD 域、客户端 ID 和重定向 URI。有关创建 Azure Active Directory 应用程序的信息，请访问[`https://azure.microsoft.com/en-us/documentation/articles/resource-group-create-service-principal-portal/#create-an-active-directory-application`](https://azure.microsoft.com/en-us/documentation/articles/resource-group-create-service-principal-portal/#create-an-active-directory-application)。

其次，创建和提交作业的代码非常简洁。查看`SubmitJobByPath`方法，可以看到`SampleUSQLScript.txt`文件的路径和名称以及作业名称被传递给了该方法。该方法的第一行读取了文件的内容，然后定义了作业信息，例如作业类型、优先级和并行度，这与在 Azure 门户中创建和执行的作业类似。

还要注意，作业类型是 U-SQL，这意味着 ADLA 期望一个 U-SQL 脚本来执行该作业。往前翻几页，查看一下`SampleUSQLScript.txt`文件中包含的 U-SQL 内容。该 U-SQL 从位于 Azure Data Lake Store 中`Samples\Data`目录下的制表符分隔值文件`SearchLog.tsv`中读取数据。然后，它在 Azure Data Lake Store 的`Output`目录中创建一个名为`SearchLog-from-Data-Lake.csv`的新逗号分隔值文件。如果`Output`目录不存在，作业会自动创建它。

U-SQL 通过提取器和输出器对这两个文件进行读写操作。提取器和输出器允许在读取时定义模式，并能获取行集并将其序列化。下一章将详细介绍提取器和输出器。

通过调用 `DataLakeAnalyticsJobManagementClient` 类的 `Create` 方法，即可创建并提交作业。就这么简单。其他方法则允许应用程序检查并等待作业，以及执行其他支持性任务。仅查看在 ADLA 中创建和执行作业所需的代码，你会发现其代码量非常少，这充分说明了在 ADLA 中处理作业是多么容易。

现在，编译项目以确保没有错误。如果所有编译均正常，则运行应用程序。作业将被创建并自动提交，大约一分钟后作业将完成。根据代码中的提示，你需要按几次 Enter 键。程序退出后，你会注意到两件事：第一，Azure Data Lake Store 中 `Output` 目录下出现了 `SearchLog-from-Data-Lake.csv` 文件；第二，程序也将该文件下载到了 `C:\Temp` 目录下。

通过这个示例，你应该了解如何使用 Visual Studio 创建作业并将其提交到 Azure Data Lake Analytics。你还应该很好地理解如何使用门户工具查看和管理作业。不过，我们还没有完全结束，因为还有一些额外的信息需要分享，这些信息有助于编写和测试 U-SQL 脚本。

## Data Lake 工具

上一节讨论了如何使用 .NET SDK 与 Azure Data Lake Analytics 交互，即创建和提交作业。然而，尽管 SDK 功能强大，但它们缺乏用于管理和排查作业问题的可视化功能。这正是用于 Visual Studio 的 Data Lake 工具发挥作用并解决此问题的地方。用于 Visual Studio 的 Data Lake 工具是另一种用于编写、测试和提交作业到 Azure Data Lake Analytics 的机制，同时还提供了可视化作业各个方面的关键能力。

用于 Visual Studio 的 Data Lake 工具可以从微软网站下载，网址为：

[`www.microsoft.com/en-us/download/details.aspx?id=49504`](http://www.microsoft.com/en-us/download/details.aspx?id=49504)

我还非常喜欢一点，即如果你不知道 URL，可以在 Azure 门户的 Azure Data Lake Analytics 账户中找到它们的链接，如图 10-7 所示。这真是太棒了。顶部区域有一个用于下载用于 Visual Studio 的 Data Lake 工具的链接，但正如你所见，还有指向 PowerShell、Azure CLI 和 .NET SDK 的链接。

![A417852_1_En_10_Fig7_HTML.jpg](img/A417852_1_En_10_Fig7_HTML.jpg)

图 10-7. Azure Data Lake Analytics 工具

点击用于 Visual Studio 的 Data Lake 工具链接，则会跳转到上面显示的 URL 以下载这些工具。撰写本文时的当前版本是日期为 2016 年 10 月 20 日的 2.2.2100，下面的示例将基于此版本。

下载文件包含适用于 Visual Studio 2013 和 Visual Studio 2015 的安装程序。本章中的示例使用的是 2015 版本（本书中的所有其他示例也是如此）。请继续下载并运行该 msi 文件。安装过程不会花费太长时间。请确保在安装过程中 Visual Studio 是关闭的。

用于 Visual Studio 的 Data Lake 工具确实需要安装 Azure SDK 2.7.1 或更高版本，这可以通过 Web 平台安装程序进行安装。当前版本的 Azure SDK for .NET 是 2.9.5，这是推荐的安装版本。当你在 Web 平台安装程序中时，如果有安装 Azure PowerShell 的选项，请继续安装。虽然你在本章中不会用到它，但拥有它总是好的，因为你可能会在后续章节中使用它。Azure 文档中也有关于如何使用 Azure PowerShell 创建和提交作业到 Azure Data Lake Analytics 的示例。

好了，让我们开始吧。在 Visual Studio 中，创建一个新项目。在“新建项目”对话框中，展开 **Azure Data Lake** 节点，选择 **U-SQL (ADLA)**，然后选择 **U-SQL 项目**模板，如图 10-8 所示。

![A417852_1_En_10_Fig8_HTML.jpg](img/A417852_1_En_10_Fig8_HTML.jpg)

图 10-8. U-SQL 项目

在“新建项目”对话框中点击“确定”。项目创建完成后，它会同时创建并显示一个 `Script.usql` 文件。在 `Script.usql` 文件中，输入以下内容：

```
@searchlog =
EXTRACT UserId          int,
Start           DateTime,
Region          string,
Query           string,
Duration        int?,
Urls            string,
ClickedUrls     string
FROM "/Samples/Data/SearchLog.tsv"
USING Extractors.Tsv();
@res =
SELECT *
FROM @searchlog;
OUTPUT @res
TO "/Output/SearchLog-from-Data-Lake.csv"
USING Outputters.Csv();
```

这个 U-SQL 与本章前面提到的 U-SQL 类似，但唯一的区别在于 `EXTRACT` 和 `OUTPUT` 语句之间的 `SELECT` 语句。然而，它本质上做的事情是相同的。

在 `Script.usql` 和 Data Lake 工具中，有几点需要指出，这些功能是 SDK 所不具备的。虽然两者都提供 IntelliSense，但 Data Lake 工具还支持额外的格式化、智能缩进、轻松导航到 Azure blob 存储路径，以及展开 `*` 列的能力（也就是说，你可以看到一个可用列的列表，而不仅仅是 `SELECT *`）。

要执行此 U-SQL 脚本，请在 `Script.usql` 中指定 Data Analytics 账户、数据库和架构。由于你是从 Visual Studio 内部运行 U-SQL 脚本，你也可以编译该脚本以检查语法错误。当脚本编译正确后，在 `Script.usql` 窗口中点击 **提交**。作业将会执行，并且作业进度和摘要将会显示出来，如图 10-9 所示，类似于在 Azure 门户中显示的内容。

![A417852_1_En_10_Fig9_HTML.jpg](img/A417852_1_En_10_Fig9_HTML.jpg)

图 10-9. 作业结果

作业摘要显示当前作业的摘要信息，包括状态、进度、提交者和执行时间。作业详情显示已执行的 U-SQL 脚本、执行期间使用的资源以及顶点执行视图（你将在下一章中进一步了解）。作业图提供了作业进度、数据读写量、执行时间和其他信息的可视化视图。

Data Lake 工具的一个有趣方面是能够执行“作业回放”，这让你能够直观地观察作业执行进度，并精确定位任何性能异常和瓶颈。作业回放可以在作业执行期间和之后进行。

Data Lake 工具还具备本地运行 U-SQL 脚本的能力，这允许你测试 U-SQL 脚本。要本地运行脚本，只需在集群下拉列表中选择 **(本地)**，然后点击 **提交**。

用于 Visual Studio 的 Azure Data Lake 工具是一种使用 Azure Data Lake Analytics 的高级方法，包括创作和执行 U-SQL 作业，以及管理和监控大数据分析作业。

## 总结

本章重点介绍了使用 Azure Data Lake Analytics 的三种方式，从创作和执行作业到管理和监控作业。你首先了解了如何使用 Azure 门户创建 Azure Data Lake Analytics 账户，然后是在门户中处理作业。

接着，你学习了在 Visual Studio 中创作和执行作业的两种方法：首先是使用 .NET SDK，然后是使用 Data Lake 工具。两者都提供了创建和执行作业的功能，但后者提供了可视化正在执行的作业各个方面的额外好处，有助于管理和监控作业活动及执行情况。

你还初步了解了 U-SQL 语言，Azure Data Lake Analytics 使用该语言来处理各种规模的数据。在下一章中，你将更深入地探讨 U-SQL 语言。

## U-SQL

最后两章的重点是在 Microsoft Azure 中用于执行大规模分析的大数据存储和分析计算服务：Azure Data Lake Store (ADLS) 和 Azure Data Lake Analytics (ADLA)。Azure Data Lake Store 是一个面向企业的超大规模数据存储库，适用于大数据分析工作负载，对文件大小、摄取速度或文件类型没有限制。Azure Data Lake Analytics 让你能够完全专注于从数据中提取有价值的见解，而不是关注硬件和基础设施管理。

因此，ADLS 提供存储，ADLA 提供分析计算能力。将这两个服务粘合在一起的“胶水”就是本章的主题：U-SQL 语言。U-SQL 在第 9 章中简要讨论过，并在第 10 章中有所使用，但本章将完全专注于 U-SQL 语言，因为它是 Azure Data Lake Analytics 中的一个关键组件。

### 什么是 U-SQL 及其用途

U-SQL 语言是一种专为处理和分析任意规模数据而构建的分析处理语言。U-SQL 中的“U”代表统一（Unified），因为它是一种将 C# 的表达能力与 T-SQL 的查询能力相结合的语言。U-SQL 语言在设计上具有可扩展性，可跨数据源（包括 Azure Data Lake Store 和 Azure SQL Database）提供分布式查询能力。

要理解 U-SQL 的概念及其背后的需求，让我们暂且回望，简要重温一下处理和理解大数据所面临的挑战。第 1 章用了不少篇幅概述这些挑战，概括起来就是当今生成的数据类型多样且数量庞大。如今，结构化和非结构化数据、关系型和非关系型数据正在快速生成，迫切需要对其进行处理和分析。

上述数据特性（即使是大数据）在尝试快速高效分析数据时都会引发巨大困扰。在 U-SQL 出现之前，处理和分析海量不同类型的数据需要大量自定义编码，同时还要应对构建所需性能和可扩展性的挑战。这绝非易事。

因此，U-SQL 从零开始设计，旨在克服处理大数据的挑战，并考虑了以下目标：

- **可扩展性**：凭借内置的横向扩展架构，U-SQL 和 Azure Data Lake Analytics 能够高效、轻松地扩展以处理任意规模的数据。

- **可扩展性**：基于 C# 的可扩展模型，用户可以轻松添加自定义代码以实现专有逻辑或算法。

- **无限制**：处理任意类型和规模的数据。

U-SQL 建立在 SCOPE（面向并行执行优化的结构化计算）的概念和经验之上，SCOPE 是一种声明式、可扩展的脚本语言，旨在轻松提供大规模数据分析。由于 SCOPE 处理的是数据，因此它从 SQL 借鉴了许多特性。通过将熟悉的 T-SQL 语言语义与 C# 的表达能力相结合，你便获得了一种语言和体验，可以轻松编写强大的分析查询。

虽然 Azure Data Lake Analytics 和 U-SQL 的前提是能够大规模处理海量数据，但你仍需负责确保查询编写正确并使用合理的模式。U-SQL 和 Azure Data Lake Analytics 会处理你输入的内容，因此理解 U-SQL 使用的复杂性将大有裨益。

U-SQL 语言的创建者 Michael Rys 说得最好：U-SQL 统一了两种范式，统一了结构化和非结构化数据处理，统一了声明式与自定义命令式编码体验，并统一了扩展语言能力的体验。

#### 架构

为了高效使用 U-SQL，乃至充分理解其强大功能和灵活性，需要理解两个关键概念和原则：核心语言原则和作业执行生命周期。本节将首先探讨编写高效 U-SQL 查询所需的基本语言理念和原则，然后深入分析 U-SQL 查询提交执行时的内部机制。

##### 核心语言原则

U-SQL 并不难学，但理解其基本布局和语法将有助于编写正确的查询。U-SQL 是一种功能完备的语言，这意味着要完成有意义的操作，需要合理规划技术（包括程序性知识和实际操作经验）。在学习 U-SQL 时，你可能会倾向于将 U-SQL 和 Azure Data Lake Analytics 所做的事情与 ETL 流程进行比较。这是一个常见的想法，但并不正确。U-SQL 遵循 LET 流程：加载（Load）、提取（Extract）、转换（Transform）。换句话说，U-SQL 处理数据并以批处理方式执行作业，即数据被预加载（例如存储在 Azure Data Lake Store 中），然后由 U-SQL 进行查询，此时执行提取和转换操作。

其核心是，最简单的查询包含两个语句：`EXTRACT` 和 `OUTPUT`。例如，以下 U-SQL 查询从位于 Azure Data Lake Store 中的 `SearchLog.tsv` 文件读取数据，然后将数据以 CSV 格式保存回 Azure Data Lake Store 中的另一个文件。

```
@searchlog =
EXTRACT UserId          int,
Start           DateTime,
Region          string,
Query           string,
Duration        int?,
Urls            string,
ClickedUrls     string
FROM "/Samples/Data/SearchLog.tsv"
USING Extractors.Tsv();
@res =
SELECT *
FROM @searchlog;
OUTPUT @res
TO "/Output/SearchLog-from-Data-Lake.csv"
USING Outputters.Csv();
```

上述查询中有几点需要指出。请记住，U-SQL 是 T-SQL 和 C# 的结合体，因此解析器需要能够区分两者。因此，必须遵循某些要求。例如，所有类似 T-SQL 的关键字都必须大写。此外，U-SQL 中的相等运算符 `=` 不是单个，而是两个。例如，

```
WHERE author == "@SQLScott"
```

注意第二个差异：U-SQL 中字符串值用双引号括起，而不是单引号。这种相等和引用的差异是 C# 标准，而非 T-SQL 标准。本质上，如果你有 T-SQL 背景，需要格外小心，因为使用错误的大小写或取值逻辑（例如处理空值或相等性）会导致错误。

### 提取器、输出器和转换器

我们来简单讨论一下提取器和输出器。

-   **提取器**：从数据源获取数据并在读取时定义架构。数据类型基于 C# 数据类型。

-   **输出器**：将结果写入目标位置，例如文件或 U-SQL 表，以进行进一步处理。此过程获取一个行集（相当于 SQL 中的一行）并将其序列化。

-   **转换器**：与有 `EXTRACT` 和 `OUTPUT` 关键字的提取器或输出器不同，这里没有 `TRANSFORM` 关键字。转换发生在 `EXTRACT` 之后，具体如何转换由你决定。稍后会详细介绍这一点。

U-SQL 附带了许多预置的内置提取器和输出器，用于处理 CSV 文件、TSF 文件和文本文件。文本文件提取器和输出器提供了指定分隔符参数的能力，而 CSV 和 TSV 提取器和输出器则是文本提取器和输出器的衍生版本，带有适当定义的参数。此外，输出器还带有额外的参数，有助于定义诸如编码、如何处理空值和转义符以及日期时间格式等项目。

了解了这些信息后，让我们更深入地整体审视一下这个查询。这是一个相当简单的查询。`EXTRACT` 语句允许你为非结构化数据定义架构，而无需为其创建元数据对象。这使得 U-SQL 能够在“读取时定义架构”的应用程序中声明从文件读取的数据格式。事实上，在一个 U-SQL 查询中可以包含多个 `EXTRACT` 语句和多个 `OUTPUT` 语句。

U-SQL 处理的是批处理或行集。因此，`EXTRACT` 语句会被赋值给变量 `@searchlog`。此时，`searchlog.tsv` 的全部内容并没有被赋值给 `@searchlog`；它只是一个引用，类似于 T-SQL 中的公用表表达式。

`EXTRACT` 语句中的列必须包含文件中的所有列；否则将返回错误。数据的过滤在另一个语句中完成。在上面的示例中，它在紧接下来的语句（即 `SELECT` 语句）中完成。在这个例子中，你选择了所有行和列，但你可以轻松地将查询修改为以下形式以提供过滤功能并允许选择特定列（遵循标准 ANSI 模式）：

```
@res =
SELECT Region, Query, Urls, ClickedUrls
FROM @searchlog
WHERE UserId == "@SQLScott";
```

此时，`@res` 行集包含了你的转换结果。将每个表达式赋值给一个变量，使得 U-SQL 能够逐步地增量转换和组合数据。

接下来，`OUTPUT` 关键字告诉 U-SQL 你想如何处理转换结果，在本例中，是将结果存储回 Azure Data Lake Store。在上面的示例中，`@res` 中包含的结果被输出到 Azure Data Lake Store 中一个不同的目录和文件名下。请注意，它使用了 CSV 输出器将结果保存为逗号分隔的格式。这是通过应用 `USING` 语句并指定使用哪个输出器来实现的。

再回头简单说一下转换，转换发生在 `EXTRACT` 和 `OUTPUT` 之间，主要通过 SQL 语句或通过自定义的用户定义操作符完成。

让我们使用下面的 U-SQL 查询来演示我们讨论的大部分内容。请注意，前两个语句创建了一个表并定义了对一个程序集的引用。我稍后会再回来讨论这个。接着，是两个 `EXTRACT` 语句，然后是一个很好的转换语句示例，在该语句中，你将来自 `EXTRACT` 语句的两个行集进行联接，然后将转换结果同时写入一个文本文件和之前创建的表。

```
REFERENCE MyDB.MyAssembly
CREATE TABLE T (cid int, first_order DateTime, last_order DateTime, order_count int, order_amount float);
@o = EXTRACT oid int, cid int, odate DateTime, amount float
FROM "/input/orders.txt"
USING Extractors.Csv();
@c = EXTRACT cid int, name string, city string
FROM "/input/customers.txt"
USING Extractors.Csv();
@j = SELECT c.cid,
MIN(o.date) AS firstorder,
MAX(o.date) as lastorder,
COUNT(o.oid) AS ordercnt,
AGG(c.amount) AS totalamount
FROM @c AS c LEFT OUTER JOIN @o AS o ON c.cid == o.cid
WHERE c.city.StartsWith("New") && MyNamespace.MyFuction(o.odate) > 10
GROUP BY c.cid;
OUTPUT @j TO "/output/result.txt"
USING new MyDate.Write();
INSERT INTO T SELECT * FROM @j;
```

为了帮助更清晰地理解这一切，让我们从语言哲学的角度来看待它。考虑到 U-SQL 的声明式和转换能力，让我们通过 U-SQL 语言哲学的视角来审视上面的 U-SQL 查询。使用下面的图表，将编号代码应用于后续的查询。

#### U-SQL 能力

| 作用于非结构化和结构化数据 | |
| --- | --- |
| 对文件进行读取时定义架构 | 1 |
| 关系型元数据对象 | 2 |
| **可扩展性功能** | |
| 基于 C# 的类型系统 | 3 |
| C# 表达式语言 | 4 |
| 用户自定义函数 (U-SQL 和 C#) | 5 |
| 用户自定义聚合器 (C#) | 6 |
| 用户自定义操作符 (UDO) (C#) | 7 |

```
REFERENCE MyDB.MyAssembly 
CREATE TABLE T  (cid  int , first_order DateTime, last_order DateTime, order_count int, order_amount float);
@o = EXTRACT oid int, cid int, odate DateTime, amount float 
FROM  "/input/orders.txt" 
USING Extractors.Csv();
@c = EXTRACT cid int, name string, city string 
FROM  "/input/customers.txt" 
USING Extractors.Csv(); 
@j = SELECT  c.cid,
MIN  (o.date) AS firstorder,
MAX  (o.date) as lastorder,
COUNT  (o.oid) AS ordercnt,
AGG  (c.amount) AS totalamount
FROM @c  AS c LEFT OUTER JOIN  @o AS o ON c.cid ==  o.cid
WHERE c.city.StartsWith("New")  &&  MyNamespace.MyFuction  (o.odate) > 10 
GROUP BY  c.cid;
OUTPUT @j TO  "/output/result.txt" 
USING new  MyDate.Write(); 
INSERT INTO T SELECT * FROM  @j ;
```

希望这能帮助你深入了解 U-SQL 的结构，它遵循 LET 模式：检索数据、转换行集、存储转换后的行集，以及对 U-SQL 语句的分解。为进一步探讨，下一节将介绍提交 U-SQL 查询执行时会发生什么。

#### U-SQL 批处理作业执行生命周期

那么，当我们提交一个 U-SQL 查询时，实际发生了什么？图 11-1 展示了在 Azure Data Lake Analytics 执行 U-SQL 查询过程中所经历的步骤和阶段。

![A417852_1_En_11_Fig1_HTML.jpg](img/A417852_1_En_11_Fig1_HTML.jpg)

图 11-1. U-SQL 作业执行生命周期

从左上角开始，U-SQL 查询被提交，然后由编译器接收以生成适当的执行计划。作为计划生成的一部分，编译器会与 Azure Data Lake Store 通信，以确定和找出相关且重要的信息，例如，文件是否存在、数据量有多大、文件大小如何等。

一旦编译器收集了所有这些信息，它就会生成一个计划并输出该计划，然后由优化器接收。优化器会审视该计划及其对应信息，并考虑一系列优化措施，以生成最佳优化的执行计划。优化器的输出就是经过优化的计划。

经过优化的计划随后由作业调度器和队列接收，其职责是查看该优化计划，并为 YARN 容器制定一个执行计划，以便执行作业。这些 YARN 容器不是 docker 容器；它们是专用于执行 ADLA 作业的虚拟机。ADLA 会在虚拟机上分配 YARN 容器。作业调度器会计算出需要多少个 YARN 容器，并根据虚拟机和 YARN 容器的可用性来适当调度作业，并与作业管理器协调该项工作。YARN 容器和虚拟机之间不一定是一一对应的。YARN 容器通常有高达 300MB 的较小内存开销，因此容器或任务越多，子系统消耗的资源就越多。

作业管理器本身实际上占用了一个 YARN 容器（你无需为此付费），它会从作业调度器接收计划，并将作业调度器分配的工作任务部署到 YARN 容器，然后协调它们的执行，这包括部署 U-SQL 代码、U-SQL 运行时等。

顶点是 Azure Data Lake Analytics 内部的一个工作单元。一个顶点从作业管理器接收其工作任务。它从 Data Lake Store 读取数据，但所有中间工作都为了性能而在本地磁盘上进行；所有数据最终都会被写回存储。当最后一个顶点完成时，作业即完成，作业管理器会宣布成功。

U-SQL 脚本由单一引擎（U-SQL 编译器）解析，其输出是 C++ 和 C#。然后，C++ 和 C# 编译器将这些 C++ 和 C# 代码编译为非托管代码，这些代码随后与 U-SQL 运行时一起运行，以便在各个顶点上执行脚本。

我们可以这样总结这张图：图中顶部的一切都是准备和排队阶段。底部所有的步骤都属于执行和完成阶段。

### 可扩展性

U-SQL 的一个关键优势以及其主要设计目标之一，是能够通过以 .NET 程序集的形式添加客户用户代码来扩展其功能。然后可以通过 `REFERENCE ASSEMBLY` 语句在 U-SQL 脚本中使用和引用这些程序集。本节将介绍 U-SQL 的各种扩展方法。U-SQL 可以通过以下方式进行扩展：

- 用户自定义函数

- 用户自定义聚合器

- 用户自定义运算符

- 内联 C# 表达式

在开始之前，让我们快速讨论一下 U-SQL 目录和相关数据库的概念。如前所述，扩展 U-SQL 需要创建程序集和对象以便在 U-SQL 脚本中引用。为了共享这些对象，需要一种机制，使得在处理对象以及访问和处理数据时，能够轻松高效地共享和保护这些对象。因此，就有了目录的概念和使用。

每个 Azure Data Lake Analytics 账户都恰好包含一个 U-SQL 目录。该目录不能被删除，也不能在 ADLA 账户之间共享。每个目录默认包含一个名为 `Master` 的数据库。`Master` 数据库同样不能被删除，但可以创建其他数据库。默认情况下，所有程序集都在 `Master` 数据库中创建，除非你指定了其他数据库。就像 T-SQL 一样，你可以使用 `USE` 语句在数据库之间切换。

最佳实践建议创建其他数据库。因此，在开始扩展 U-SQL 之前，下一节将在 U-SQL 目录中创建一个额外的数据库。

在 Visual Studio 中，打开服务器资源管理器，展开 Azure 节点，然后展开 Data Lake Analytics 节点。如果你的 ADLA 账户没有列出，请右键单击 Azure 节点，然后从上下文菜单中选择“刷新”。

如果仍未显示，你需要连接到你的 Azure 订阅。右键单击 Azure 节点，然后选择“连接到 Microsoft Azure 订阅”。当提示时，提供用户名和密码对订阅进行身份验证。身份验证通过后，创建一个新的 U-SQL 项目，如图 11-2 所示。

![A417852_1_En_11_Fig2_HTML.jpg](img/A417852_1_En_11_Fig2_HTML.jpg)

图 11-2. 创建 U-SQL 项目

U-SQL 项目模板作为 Microsoft Azure SDK 的一部分安装，而 Azure SDK 是通过 Web 平台安装程序安装的。可以从 [`www.microsoft.com/web/downloads/`](http://www.microsoft.com/web/downloads/) 下载并安装 Web 平台安装程序。

下载 Web 平台安装程序并安装最新的适用于 .NET 的 Azure SDK（你可能需要退出 Visual Studio）。安装完成后，重新启动 Visual Studio 并创建一个新的 U-SQL 项目。

作为项目创建的一部分，一个名为 `Script.usql` 的新 U-SQL 脚本会自动创建并打开。在脚本窗口中，键入 `CREATE DATABASE IF NOT EXISTS Temperature`，如图 11-3 所示。

![A417852_1_En_11_Fig3_HTML.jpg](img/A417852_1_En_11_Fig3_HTML.jpg)

图 11-3. 创建 Azure Data Lake Analytics 数据库

在单击“提交”之前，请确保已选择正确的 Azure Data Lake Analytics 账户。紧邻“提交”下拉菜单/按钮右侧的下拉框可能默认为“(本地)”。单击该下拉框并选择你的 ADLA 账户。数据库下拉框（从右边数第二个下拉框）将默认为 `Master` 数据库。没问题，保持原样即可。另外，也保持 `dbo` 下拉框不变，因为你希望在该架构中执行此脚本。

如果你觉得数据库和架构很像 SQL Server，那是因为它们确实如此。数据库，无论是 `Master` 还是你创建的其他数据库，都包含程序集、表值函数（`UDF`）、表和架构。

一切配置完成后，点击`Submit`按钮。随即会出现`Job Summary`选项卡，展示任务的处理过程。是的，即使创建数据库也是作为任务提交给 ADLA 的。因此，此 U-SQL 脚本遵循前面介绍的相同任务流程，与提交的任何其他 U-SQL 脚本无异。

在如图 11-4 所示的任务摘要中，你将看到任务按照上述步骤经历准备、排队、执行和最终完成四个阶段。这里还会显示任务完成耗时及其他信息。创建数据库并不复杂，因此该任务的信息量会很少。

![A417852_1_En_11_Fig4_HTML.jpg](img/A417852_1_En_11_Fig4_HTML.jpg)

图 11-4. 创建 ADLA 数据库的任务执行

返回`Server Explorer`，右键单击`U-SQL Databases`节点，在上下文菜单中选择`Refresh`。此时新数据库将如图 11-4 所示列出。

实际上，你本可以直接右键单击`Server Explorer`中的`U-SQL Databases`节点，从上下文菜单中选择`Create Database`。但这样做有何趣味呢？说实话，你会看到相同的`Job Summary`界面，不过本示例使用脚本是为了说明可用的工具栏和选项。当你开始编写 U-SQL 脚本时，这些知识是必不可少的。

继续在`Server Explorer`中展开`Temperature`数据库节点，查看其子文件夹。你会看到程序集、凭据、存储过程、架构、表等对象。这些都是可以在 U-SQL 脚本中创建和使用的不同类型的对象。

简单切换回 Azure 门户，打开你的`Azure Data Lake Analytics`账户。点击`Data Explorer`链接，花点时间查看`Data Explorer`边栏选项卡。在此边栏中，你会看到 U-SQL 目录（名称与 ADLA 账户相同）以及账户内的数据库，如图 11-5 所示。

![A417852_1_En_11_Fig5_HTML.jpg](img/A417852_1_En_11_Fig5_HTML.jpg)

图 11-5. Azure 门户中列出的 ADLA Temperature 数据库

提一点，由于这是一个常规数据库，可以通过在门户中定义的权限来设置其访问权限。如图 11-6 所示，选中数据库后点击`Manage Access`按钮，即可添加/删除用户，并定义读取或读写权限。

![A417852_1_En_11_Fig6_HTML.jpg](img/A417852_1_En_11_Fig6_HTML.jpg)

图 11-6. 配置 ADLA Temperature 数据库的权限

现在，我们来探讨通过添加用户特定代码来扩展 U-SQL 的话题。

### 程序集

U-SQL 支持使用.NET 程序集来扩展功能并增加复杂的处理能力。创建并注册程序集后，其他人便可在脚本中使用这些代码，这是管理用户定义函数和运算符的首选方式。本节将讨论 U-SQL 可通过哪些不同方式扩展其处理能力。

创建和使用程序集的最佳最简方法是通过之前安装的`Data Lake Tools for Visual Studio`。打开`Visual Studio`，从已安装的模板列表中选择`U-SQL (ADLA)`选项，然后选择`Class Library (for U-SQL Application)`，如图 11-7 所示。如其描述所述，U-SQL 类库是一个用于创建自定义代码的项目，这些代码可编译成可在 U-SQL 中访问的`.dll`文件。

![A417852_1_En_11_Fig7_HTML.jpg](img/A417852_1_En_11_Fig7_HTML.jpg)

图 11-7. 创建 U-SQL .NET 程序集

本章前面部分，你使用了相同的`U-SQL (ADLA)`选项，但选择了`U-SQL Project`来编写和执行 U-SQL 查询及任务。但这里，你将创建一个简单的类库，然后将其注册为程序集，以便任何编写 U-SQL 的人都能访问和使用该库。

在`New Project`对话框中，选择`Class Library (for U-SQL Application)`选项，点击`OK`。在本示例中，我保留了默认的项目名称。

项目创建后，打开`Solution Explorer`窗口，展开项目的`References`节点。注意，它包含对两个命名空间的引用：`Microsoft.Analytics.Interfaces`和`Microsoft.Analytics.Types`。创建和定义 UDT（用户定义类型）接口时需要`Interfaces`程序集，而`Types`程序集允许使用标准 C#和 SQL 表达式。

项目创建时带有一个默认类`Class1.cs`，打开此类后，它类似于标准 C#类，你只需在类中定义方法即可。因此，一个用于拆分传入温度数据的简单方法可能如下所示：

```
using Microsoft.Analytics.Interfaces;
using Microsoft.Analytics.Types.Sql;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
namespace USQLCSharpProject1
{
public class Class1
{
public static SqlArray get_temps(string tempdata)
{
return new SqlArray(tempdata.Split(new char[] {' ', ',' }));
}
}
}
```

定义好方法并将解决方案编译成`.dll`后，注册程序集就相当简单了。通过`Visual Studio`中的`Server Explorer`窗口连接到你的`Azure Data Lake`账户。展开`Data Lake Analytics`节点，展开你的特定`Data Lake`账户节点，再展开`U-SQL Databases`节点。右键单击`Master`数据库，从上下文菜单中选择`Register Assembly`，如图 11-8 所示。

![A417852_1_En_11_Fig8_HTML.jpg](img/A417852_1_En_11_Fig8_HTML.jpg)

图 11-8. 注册程序集

注册程序集时，它们会被注册到 U-SQL 的元数据目录中（你之前已经了解过）。将程序集注册到`Master`数据库可以让所有人访问，但你可以通过将其注册到特定数据库来增加一层安全性，这是为特定组或组织组织对象的好方法。程序集注册完成后，便可在 U-SQL 脚本中使用，如下所示：

```
@m = SELECT USQLCSharpProject1.Class1.get_temps(temps) AS temps FROM @t
```

#### 用户定义的函数、聚合器和运算符

扩展 U-SQL 的另一种方式是通过用户定义的对象，例如函数、聚合器和运算符。

##### 函数

用户定义函数是在标准或典型的 C# 表达式语言（如递归或过程逻辑）之外，将复杂功能纳入自定义代码的绝佳方式。上面的例子可以被视为一个用户定义函数，但你也可以做一些更具过程性的操作，例如以下代码：

```csharp
namespace TemperatureProject
{
    public class UDFs
    {
        public static double ConvertFahrenheitToCelsius(double temp)
        {
            return (9.0 / 5.0) * (temp - 32);
        }
        public static double ConvertFahrenheitToKelvin(double temp)
        {
            return (((temp - 32) / 1.8) + 273.15);
        }
    }
}
```

你在前面第 2 章编写的代码将温度数据作为华氏度发送。上述代码包含两个用户定义函数：一个将华氏温度转换回摄氏度，另一个将华氏温度转换为开尔文。实际上，你会在程序集中有 9 个 UDF（一个 3x3 矩阵），因为根据温度类型，你可以将其转换为其他温度之一。

因此，你可以按如下方式调用 UDF：

```sql
@searchdata =
    EXTRACT Device  string,
            Sensor  string,
            Temp    double,
            Humidity    double,
            Time    DateTime
    FROM "/tempcluster/logs/2017/01/tempdata.csv"

@t =
    SELECT Device,
           TemperatureProject.UDFs.ConvertFahrenheitToCelsius(Temp) AS value
    FROM @searchdata
```

在代码中，你首先将 Azure Data Lake Store 中数据的所有温度数据收集到 `@searchdata` 变量中。然后，你查询设备，并使用 UDF 以及传入的温度获取转换后的温度。

另一个有趣的 UDF 是创建一个类似的 UDF，它将温度作为参数，并根据特定条件返回真/假值。也就是说，温度是否在允许的温度范围内？

##### 运算符

用户定义运算符是 U-SQL 的自定义编码行集运算符。由于它们是用 C# 编写的，因此可以生成、处理和消费行集。以下是一个 UDO（用户定义运算符）的示例：

```csharp
[SqlUserDefinedProcessor]
public class TempProcessor : IProcessor
{
    //return the device and valid temperature
    public override IRow Process(IRow input, IUpdatableRow output)
    {
        string Device = input.Get("Device");
        int Temp = input.Get("Temp");
        string value = Device + "-" + UDFs.isOutofBounds(Temp);
        output.Set("Device", value);
        return output.AsReadOnly();
    }
}
```

在这个例子中，代码获取设备名称和温度，然后使用之前的 UDF，将设备名称与根据传入温度从 UDF 返回的真/假值组合起来。有了它，你可以按如下方式调用 UDO：

```sql
@searchdata =
    EXTRACT Device  string,
            Sensor  string,
            Temp    int,
            Humidity    int,
            Time    DateTime
    FROM "/tempcluster/logs/2017/01/tempdata.csv"

@t =
    PROCESS @searchdata
    PRODUCE Device string,
            Sensor string,
            Time DateTime
    READONLY Sensor, Time
    REQUIRED Device, Temp
    USING TemperatureProject.UDFs.TempProcessor();
```

与第一个示例一样，你首先将 Azure Data Lake Store 中数据的所有温度数据收集到 `@searchdata` 变量中。然后，你查询设备、传感器，并使用 UDO 获取一个值，该值返回设备名称与真/假值的组合，如前所述，该值来自 UDF。

##### 聚合器

UDA（用户定义聚合器）允许将自定义聚合逻辑（例如 `GROUP BY` 子句）插入到 U-SQL 的聚合处理中。以下是一个 UDA 的示例：

```csharp
public class TempAggregate : IAggregate
{
    int count;
    public override void Init()
    {
        count = 0;
    }
    public override void Accumulate(string device, int temp)
    {
        if (device == "Tessel" && temp >= 80)
        {
            count += 1;
        }
    }
    public override int Terminate()
    {
        return count;
    }
}
```

在这个用户定义聚合器的示例中，类以 `count` 变量设置为 `0` 进行初始化。每次调用 `Accumulate` 时，都会传入设备和温度。如果设备名称为 `Tessel` 且温度高于或等于 80 华氏度，则将 `count` 加 1。在这个例子中，你想要实时了解有多少台 Tessel 设备正在报告高温（再次说明，这是一个相当简单的例子，展示了 UDA 如何工作）。有了它，你可以按如下方式使用 UDA：

```sql
@searchdata =
    EXTRACT Device  string,
            Sensor  string,
            Temp    int,
            Humidity    int,
            Time    DateTime
    FROM "/tempcluster/logs/2017/01/tempdata.csv"

@count =
    SELECT Device,
           AGG(Device, Temp) AS count
    FROM @searchdata
```

再次，你首先将 Azure Data Lake Store 中数据的所有温度数据收集到 `@searchdata` 变量中。然后，你使用 UDA 查询设备以及设备为 Tessel 时的不良温度计数。

另一个有趣的聚合器是传入温度和时间，然后利用这些数据绘制图表，以追踪一段时间内的温度，并将其与来自类似传感器的数据进行比较。我还想在此提及，你也可以在 SQL 中使用 `IReducer` 接口进行 Map/Reduce。在 U-SQL 扩展性机制中使用这个接口进行实验可能会很有趣。

需要澄清的是，我并不是在针对 Tessel。这只是一个例子，我强烈建议你尝试使用用户定义函数、运算符和聚合器。

##### 内联表达式和代码隐藏

`Code-behind` 是一种快速将自定义代码添加到 `U-SQL` 的好方法，但使用代码隐藏存在几个缺点。首先，每次提交并执行脚本时，自定义代码都会被上传。其次，任何代码隐藏都无法与其他 `U-SQL` 脚本和作业共享。

因此，推荐的做法是将代码复制到 `U-SQL` 类库中，然后编译并将其注册为 `U-SQL` 程序集。如果您想限制对程序集的访问权限，可以将其注册到特定的 `ADLA` 数据库中。

为了说明代码隐藏的工作原理，请打开本章前面创建的 `U-SQL` 应用程序项目。打开 `Script.usql` 文件后，打开解决方案资源管理器并固定窗口以使其保持打开状态。在解决方案资源管理器中，展开 `Script.usql` 节点，使其显示 `Script.usql.cs`。打开 `Script.usql.cs` 文件，然后将其停靠在 `Script.usql` 窗口旁边，以便三个窗口（`Script.usql`、`Script.usql.cs` 和解决方案资源管理器）并排放置，如图 11-9 所示。

![A417852_1_En_11_Fig9_HTML.jpg](img/A417852_1_En_11_Fig9_HTML.jpg)

图 11-9.

添加 `U-SQL` 代码隐藏

`Script.usql.cs` 应该包含一个没有方法的类框架。因此，让我们从前面的示例中取出 `UDF` 并粘贴到此处。`Script.usql.cs` 现在应如下所示：

```
using Microsoft.Analytics.Interfaces;
using Microsoft.Analytics.Types.Sql;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Text.RegularExpressions;
namespace USQLApplication1
{
public class myUDFs
{
public class UDFs
{
public static bool isOutofBounds(int temp)
{
if (temp > 80 && temp < 75)
{
return true;
}
else
{
return false;
}
}
}
}
}
```

接下来，按照之前的操作修改 `Script.usql` 以查询数据并调用新函数：

```
@searchdata =
EXTRACT Device  string,
Sensor  string,
Temp    int,
Humidity    int,
Time    DateTime
FROM "/tempcluster/logs/2017/01/tempdata.csv";
@t =
SELECT Device,
USQLApplication1.myUDFs.isOutofBounds(Temp) AS value
FROM @searchdata
```

保存所有文件。现在，在解决方案资源管理器中，随着您继续展开 `Script.usql.cs` 节点，您将看到程序集中的 `UDF` 和函数。现在，我要提醒您使用代码隐藏的两个缺点。首先，每次提交并执行脚本时，自定义代码都会被上传。其次，任何代码隐藏都无法与其他 `U-SQL` 脚本和作业共享。因此，请牢记这一点。

现在，简单介绍一下内联表达式。这些是直接嵌入到 `U-SQL` 代码中的表达式，例如：

```
@t =
SELECT new SQL.ARRAY(temp.Split(' ').Where(x => x.StartsWith("Tessel"))) AS values
FROM @searchdata
```

这是一个很酷的在 `SQL` 中使用 `C#` 的例子。内置类型 `SQL.Array<T>` 是一种 `C#` 对象类型，它使得 SQL/Hive 功能可用。非常酷。本章只是浅尝辄止地介绍了 `U-SQL`，但希望提供了足够的信息供您开始深入研究和尝试。正如我在本书引言中所述，您可以在我的博客上找到更多 `U-SQL` 示例。要开始使用 `U-SQL`，这是一个很好的起点：[`https://docs.microsoft.com/en-us/azure/data-lake-analytics/data-lake-analytics-u-sql-get-started`](https://docs.microsoft.com/en-us/azure/data-lake-analytics/data-lake-analytics-u-sql-get-started) 。

Michael Rys 的博客也是学习 `U-SQL` 的绝佳地点：

[`https://blogs.msdn.microsoft.com/mrys/`](https://blogs.msdn.microsoft.com/mrys/)

最后，以下动手实验室是对使用 `U-SQL` 的一个很好的介绍：

[`http://aka.ms/usql-hol`](http://aka.ms/usql-hol)

那么，开始吧！深入研究，尽情享受。

## 总结

`U-SQL` 乍看之下可能有些令人生畏，但事实并非如此。如果您熟悉 `C#` 和 `T-SQL`，您已经成功了一半。本章旨在向您介绍这种出色的语言及其功能。您首先了解了为什么会有 `U-SQL`，然后研究了其架构和结构，以此作为理解其语言哲学的基础。接着，您查看了 `U-SQL` 查询示例及其结构，并由此了解了 `U-SQL` 的批处理作业执行生命周期以及提交 `U-SQL` 查询时会发生什么。理解这个过程将帮助您排查作业执行和性能问题。

接着，您深入探讨了如何通过使用 `.NET` 程序集以及用户定义的函数、运算符和聚合来扩展 `U-SQL` 以添加自定义代码。最后，您学习了如何实现内联表达式以及如何使用 Visual Studio 的代码隐藏功能。

下一章将讨论 Azure HDInsight，即微软的 Hadoop 即服务。

### Azure HDInsight

第 9 章和第 10 章介绍了 Microsoft Azure 中的两种云服务，它们为大数据工作负载提供超大规模、分布式存储和分析：Azure Data Lake Store 和 Azure Data Lake Analytics。作为回顾，Azure Data Lake Store (ADLS) 是一种存储机制，用于存储任意大小和类型的数据，并且能够随着需求和数据摄取速度的增加而适当扩展。Azure Data Lake Store (ADLA) 是一种分析服务，它让您能够专注于通过编写和运行作业来获取宝贵的数据洞察，而不是将时间花在基础设施上。

第 11 章讨论了新的 `U-SQL` 语言，它是 Azure Data Lake Analytics 服务中用于大数据处理的一部分。`U-SQL` 提供了可伸缩性和可扩展性，且对数据类型和数量没有限制，旨在处理和分析大量数据。`U-SQL` 和 Azure Data Lake Analytics 共同提供了无与伦比的大数据处理能力，让您能够专注于提取宝贵的洞察，而无需关注硬件和基础设施管理组件。

本章将重点介绍 Azure HDInsight，这是一种完全托管的 Hadoop 云服务及其组件和实用程序生态系统。当您比较 ADLA 和 HDInsight 时，确实存在一些高层次上的相似之处。例如，ADLA 和 HDInsight 都使用分布式架构来处理大数据。还有其他相似之处，我稍后会讨论。

那么，现在您应该问自己一个问题，如果不是在接下来的几页中：为什么您会选择使用 Azure Data Lake Analytics 而不是 HDInsight 和 Hadoop，反之亦然？这是一个很好的问题，稍后将得到解答。但首先，让我们退一步，先了解“是什么”。

#### 什么是 HDInsight？

简单来说，HDInsight 就是 Hadoop 即服务。无需安装和配置本地大数据 Hadoop 基础设施，Azure HDInsight 为基于 Hadoop 的大数据批处理提供了按需付费的解决方案。Azure HDInsight 利用运行 Hortonworks 数据平台 (HDP) 的 Azure 虚拟机集群，并使用 Hadoop 分布式文件系统 (HDFS)、Azure Blob 存储 (`wasb`/`wasbs`) 或 Azure Data Lake Store 作为集成数据源。

Azure HDInsight 集群可以在几分钟内创建完成，并且可以同样快速地删除集群，因此采用按需付费模式。由于与 Azure Blob 存储和 Azure Data Lake Store 的数据源集成，当集群被删除时，您的数据仍会持久保留。

Azure HDInsight 不仅是一个完全托管的云 Hadoop 产品，而且还为其他 Hadoop 集群组件（如 Spark、Hive、Storm、Kafka 等）提供了优化的开源集群。然而，为了理解 Azure Data Lake Analytics 和 HDInsight 之间的区别，让我们花几分钟讨论一下 Hadoop。

##### 什么是 Hadoop？

Hadoop 是一套用 `Java` 编写的开源组件，旨在跨一个或多个计算机集群对大型数据集进行分布式处理和分析。Azure HDInsight 基于开源 Hortonworks Apache Hadoop 平台发行版，提供可扩展且容错的大数据处理与分析解决方案。Hadoop 提供了查询、转换和分析数据所需的许多工具，包括：

- **Hive**：`Hive` 使用一种名为 `HiveQL` 的类 SQL 语言，在执行查询时能够将模式覆盖到表上。模式不是静态的，而是在读取时应用。

- **Storm**：一个实时分布式系统，用于快速高效地处理大量数据流。适用于实时分析。

- **Pig**：`Pig` 使用一种名为 `Pig Latin` 的过程化语言，允许您通过脚本创建模式并执行查询。

- **MapReduce**：`MapReduce` 用 `Java` 编写并由 Hadoop 框架执行，是一个可以编写应用程序以并行处理大量数据的框架。`Map` 接收一组数据并将其分解为元组（键/值对）。`Reduce` 部分接收 `Map` 任务的输出，将所有元组合并为更小的元组集。这个过程使得跨多个节点进行扩展变得更加容易。

Hadoop 的理念是，它被设计为可以从单个节点扩展到多个节点（如果需要，可扩展到数千个节点），集群中的每个节点都提供自己的处理、计算和存储能力。因此，它可以有效且高效地执行 map/reduce 作业。Hadoop 专为高可用性而设计，因此 Hadoop 本身可以检测并处理故障，并在必要时重新路由数据和作业。

Hadoop 包含 **Hadoop 分布式文件系统**（HDFS），这是一个高度分布式的文件系统，具有内置的容错性和高吞吐量。它专为处理非常大的数据集而设计，通常大小为 GB 到 TB 级。Hadoop 集群可以从数十个节点扩展到数百个节点或更多，因此 HDFS 应能够处理和管理数百万个文件。

Hadoop 还包含一个名为 **YARN** 的框架，该框架提供作业调度和集群资源管理。`MapReduce` 模块利用此框架进行数据的并行处理。

因此，当您启动一个 Azure HDInsight Hadoop 集群时，您将获得上述 Hadoop 的所有优势。如前所述，唯一的区别在于 HDInsight 是完全托管的，无需担心安装和配置本地大数据 Hadoop 基础设施。而且，由于您只需为使用的资源付费，您可以按需轻松删除和重建集群，从而在保持数据持久化的同时控制成本。

您可以在 [`https://hadoop.apache.org/`](https://hadoop.apache.org/) 阅读更多关于 Apache Hadoop 的内容。

那么，通过这一章对 Hadoop 和 Azure HDInsight 的介绍和深入了解，再结合您在第 10 章中学到的关于 Azure Data Lake Analytics 的知识，本章第一页向您提出的问题应该已经引起了您的强烈思考。这个问题就是：为什么您会选择使用 Azure Data Lake Analytics 而不是 HDInsight 和 Hadoop，或者反之亦然？

#### 大数据处理决策树

您应该使用 HDInsight 还是 Azure Data Lake Analytics 的问题，实际上取决于您的需求、您的技能组合以及其他一些因素。图 12-1 应该有助于为您应该选择的路径提供一些见解。

![A417852_1_En_12_Fig1_HTML.jpg](img/A417852_1_En_12_Fig1_HTML.jpg)

**图 12-1.** 分析决策树

本质上，如果您希望采用一种更“少动手”的方法，并且能够熟练编写 C# 和 T-SQL 代码，那么应该考虑使用 Azure Data Lake Analytics。您已在第 10 章中了解过 ADLA，但我会在此总结一下。ADLA 让您无需担心集群、硬件或任何类型的基础设施，就能专注于从数据中获取有价值的见解。只需提交作业，让 ADLA 完成所有处理。ADLA 提供动态扩展、无缝集成，并且通过其按作业付费模式非常经济高效。

另一方面，HDInsight 虽然仍是一个完全托管的服务，但“动手”程度稍高一些。Hadoop 是一个非常复杂的系统，即使是在 Azure 中，管理起来也可能有点困难，因为您仍然需要进行配置和调整。虽然有 .NET SDK 允许您创建和运行 map/reduce 作业以及执行 Hive 查询，但 Java 知识仍然会派上用场。

另一件需要考虑的事情是，如果您已有现有的 map/reduce 代码，或者您已经在使用 Hadoop，那么决策应该很容易。但如果您是新手，Azure Data Lake Analytics 是一个强大的解决方案，适用于需要持续数据处理的长期存储。

本部分的目的不是说服您或引导您选择某一种方案。它只是提供见解和指导。微软对两者都喜爱并支持，因此无论您选择哪一种，您都会得到同样的关爱和支持。这一切都归结于个人偏好。如果您决定使用 HDInsight，请继续阅读。

### 创建集群

希望您继续阅读只是因为您想了解 HDInsight。太好了，因为本节将引导您完成 HDInsight 集群的创建过程。自该流程首次出现在门户中以来，已经发生了很大的变化，而且坦率地说，未来可能还会发生更多变化。我希望变化不会大到让本节内容过时。

启动您最喜欢的浏览器，导航到 `portal.azure.com` 并登录。当门户仪表板出现时，依次选择 **新建** ➤ **智能 + 分析**，然后选择 **HDInsight**，如图 12-2 所示。

![A417852_1_En_12_Fig2_HTML.jpg](img/A417852_1_En_12_Fig2_HTML.jpg)

**图 12-2.** 创建 HDInsight 集群

将出现 **新建 HDInsight 集群** 边栏选项卡，在撰写本文时，它看起来如图 12-3 所示。显然，需要填写一些内容。

![A417852_1_En_12_Fig3_HTML.jpg](img/A417852_1_En_12_Fig3_HTML.jpg)

**图 12-3.** 新建 HDInsight 集群

在 **新建 HDInsight 集群** 边栏选项卡的顶部，您会看到一条消息，提示您“单击此处”试用更简单、更快速的集群创建方式。说真的，请点击 **关闭** 链接忽略它。“更简单”的选项会以最少的配置创建一个集群。这对于本章内容没有帮助。

让我们开始。首先，为集群输入一个名称，确保选择了正确的订阅，然后点击边栏选项卡中的 **集群配置** 区域。这将打开 **集群配置** 边栏选项卡，如图 12-4 所示。

![A417852_1_En_12_Fig4_HTML.jpg](img/A417852_1_En_12_Fig4_HTML.jpg)

**图 12-4.** HDInsight 集群配置

#### 集群配置

在 **集群配置** 边栏选项卡中，您可以配置集群类型、操作系统、版本和层级。

目前，您可以创建七种类型的 HDInsight 集群：

- Hadoop

- HBase

- Storm

- Spark

- Interactive Hive

- R Server

- Kafka

目前，Interactive Hive 和 Kafka 都处于预览阶段，因此这两种集群类型的配置设置和其他方面可能会发生变化。

在本例中，选择 **Hadoop** 作为集群类型，选择 **Linux** 操作系统，选择最新版本（在撰写本文时为 Hadoop 2.7.3），然后选择 **标准** 层级。在选择配置时，您会注意到可用的功能，如图 12-5 所示。

![A417852_1_En_12_Fig5_HTML.jpg](img/A417852_1_En_12_Fig5_HTML.jpg)

**图 12-5.** 集群功能

填完 **集群配置** 边栏选项卡后，点击 **选择**。

### 凭据

集群凭据（集群登录名和密码）在“基本信息”边栏选项卡中指定，用于集群的登录和远程访问。集群登录名会自动填充为用户名`admin`，但您可以根据需要更改。否则，只需输入一个至少包含 10 个字符且包含一个数字和一个非字母数字字符的密码。正如边栏选项卡上所述，此用户名和密码用于作业提交和访问集群仪表板。

接下来，输入 SSH 用户名和密码。此用户名和密码用于通过`PuTTY`等工具远程连接到集群。在“集群凭据”边栏选项卡上点击“选择”。

### 数据源

接下来，在“新建 HDInsight 集群”边栏选项卡中点击“数据源”部分，这将打开“数据源”边栏选项卡。这里会有些复杂，不过第一部分很简单。首先，选择`Data Lake Store`作为主存储类型，然后选择您在第 9 章中创建的`Azure Data Lake Store`帐户。

接下来，在“根路径”中，输入您要处理的数据所在的`Azure Data Lake Store`路径。在这个例子中，我进入`Azure Data Lake Store`并创建了一个名为`hdclusters`的目录，然后创建了一个名为`temperature`的子目录。这仅用于本示例的目的。在本书的示例中，尤其是在第 6 章中，我传感器中的温度数据会进入`\tempcluster\logs`目录，并带有`Azure Data Lake Store`中的日期前缀。为了使本章的示例更简单，我创建了一个简单的目录结构，如图 12-6 所示。我还使用了这个特殊文件夹，因为 HDInsight 的创建过程会将文件放置在此处，这与它在`Azure Blob Storage`中的做法类似。因此，我想将其与`Azure Stream Analytics`放置传感器数据的位置区分开。

![A417852_1_En_12_Fig6_HTML.jpg](img/A417852_1_En_12_Fig6_HTML.jpg)

图 12-6. 配置数据源和服务主体

好了，回到示例。接下来，在“数据源”边栏选项卡中点击“集群 AAD 标识”部分。这将打开“集群 AAD 标识”边栏选项卡，如图 12-6 所示。这里会有些棘手。对于“选择 AD 服务主体”，选择“新建”，然后点击“服务主体”部分，这将打开“创建服务主体”边栏选项卡。

在“创建服务主体”边栏选项卡中，输入服务主体名称，提供证书到期日期，并提供证书密码（确认密码）。在“创建服务主体”边栏选项卡上点击“创建”。

此时，您点击“创建”后，具有您所提供名称的服务主体将自动创建。“创建服务主体”边栏选项卡将关闭，您将返回到“集群 AAD 标识”边栏选项卡。此时，“下载证书”按钮将变为可用，“对象 ID”和“应用程序 ID”将自动填充在“集群 AAD 标识”边栏选项卡中。在您点击“集群 AAD 标识”边栏选项卡上的“选择”之前，请先下载证书。您以后会感谢我的。

现在您有两个选择。即使“集群 AAD 标识”边栏选项卡已填写完毕，如果您点击该边栏选项卡上的“选择”，您将在“数据源”边栏选项卡的“集群 AAD 标识”部分看到一个红色感叹号。为什么？因为如果服务主体已创建，该服务主体需要拥有您在“数据源”边栏选项卡的“根路径”中指定的目录的权限。

因此，在继续之前，您需要进入您的`Azure Data Lake Store`帐户，并为您的服务主体授予该目录的特定权限。为此，您有两个选择：

*   完全取消集群创建，然后进入您的`Azure Data Lake Store`帐户。是的，您需要重新开始集群创建过程。

*   打开第二个浏览器选项卡，打开 Azure 门户，然后进入您的`Azure Data Lake Store`帐户。

说真的，如果您需要考虑这个，我们真得谈谈了。工程团队最终会修复这个问题，但现在，您只有这两个解决方案，而且老实说，您最好选择第二个。

因此，一旦您在第二个选项卡中登录了门户，请导航到您的`Azure Data Lake Store`帐户，点击“数据资源管理器”链接。导航到您创建的、数据所在的目录，也就是您在“根路径”中指定的目录。

首先，导航到子文件夹（在本示例中，是`temperature`文件夹）。进入后，点击“访问”按钮。在“访问”边栏选项卡中，点击“添加”。在“选择用户或组”边栏选项卡中，输入您在集群创建过程中创建的服务主体的名称。列表会在您输入时自动过滤。找到您的服务主体后，选择它并点击“选择”。“选择权限”边栏选项卡将自动打开。

请特别注意接下来的步骤，因为这些是最佳实践，并且会使那个红色感叹号消失。在`temperature`子目录中，为您的服务主体授予“读取”、“写入”和“执行”权限。不要更改其他任何设置。然后点击“确定”。

接下来，在“数据资源管理器”中，向上导航一级文件夹（在本示例中，是`hdclusters`文件夹）。重复为子文件夹添加服务主体的相同过程。授予“读取”、“写入”和“执行”权限，不要更改其他任何设置，然后点击“确定”。

接下来，返回根文件夹（即您的`Azure Data Lake Store`帐户名称），并重复该过程，但这次仅授予服务主体“执行”权限，不要授予其他任何权限。

完成所有这些操作后，返回您的第一个选项卡，点击“集群 AAD 标识”边栏选项卡上的“选择”，一切应该就绪了。

### 定价

最后是“定价”边栏选项卡。默认情况下，工作节点数将默认为 4。您可以保留或更改它。对于此示例，我不需要那么多，因此将其更改为 2。接下来，点击“定价”边栏选项卡的“工作节点大小”部分，这将打开“选择节点大小”边栏选项卡。

默认情况下，“选择节点大小”边栏选项卡仅显示 3 种大小。要查看更多，请点击右上角的“查看全部”链接。请注意，截至撰写本文时，您有 15 种大小可供选择，范围从具有 4 个内核和 7GB RAM 的通用 A3，到具有 16 个内核和 112GB RAM、32 个磁盘、800GB 本地 SSD 存储以及 35%更快的 CPU 的优化型 D14。是的，这很酷。

对于此示例，我选择了中档的 D3s，具有 4 个内核和 14GB RAM。选择您认为需要的任何大小，然后点击“选择”。对头节点重复此过程。请注意，“定价”边栏选项卡将为您提供运行此集群的估计每小时总成本，如图 12-7 所示。这在规划您的解决方案每月总体成本时非常有用。

![A417852_1_En_12_Fig7_HTML.jpg](img/A417852_1_En_12_Fig7_HTML.jpg)

图 12-7. 集群定价

点击“定价”边栏选项卡上的“选择”。

此时，您应该已回到“新建 HDInsight 集群”边栏选项卡，并且所有内容都已填写完毕，它应该看起来像图 12-8 所示。请务必选中“固定到仪表板”复选框，然后点击“创建”。正如“新建 HDInsight 集群”边栏选项卡上所述，创建集群可能需要长达 20 分钟。我从未遇到过需要那么长时间的情况，但这取决于您要创建的节点数量。

![A417852_1_En_12_Fig8_HTML.jpg](img/A417852_1_En_12_Fig8_HTML.jpg)

图 12-8. 完成的 HDInsight 集群配置

恭喜您创建了 HDInsight 集群。在集群配置期间，请放松休息；这是您应得的。您将在下一节中好好利用它。

### 使用 Hadoop 进行批处理查询

本节将讨论在 Azure (HDInsight) 中使用 Hadoop 通过 Hive 执行批处理查询的几种方法。有许多技术可用于提交 Hive 查询，包括以下几种：

*   SSH

*   Beeline

*   cURL

*   PowerShell

*   Java UDF

然而，以下小节将使用`.NET SDK`、`HDInsight Tools for Visual Studio`和`查询控制台`。其他方法的文档可以在线查阅，位于 [`https://docs.microsoft.com/en-us/azure/hdinsight/`](https://docs.microsoft.com/en-us/azure/hdinsight/) 的“操作指南”部分。

#### .NET SDK

创建好 HDInsight 集群后，接下来的三个小节将向您展示如何使用多种方法提交 Hive 查询，从本节开始，本节将向您展示如何使用 .NET SDK。

启动 Visual Studio 2015，创建一个新的 C# 控制台应用程序，并为您喜欢的项目命名。项目创建完成后，您需要从 Nuget 安装`HDInsight Job`库，该库包含所有用于提交作业的类。因此，在 Nuget 包管理器控制台中，键入以下命令，如图 12-9 所示：

![A417852_1_En_12_Fig9_HTML.jpg](img/A417852_1_En_12_Fig9_HTML.jpg)

图 12-9。安装 Microsoft Azure HDInsight 作业管理库

```
Install-Package Microsoft.Azure.Management.NDInsight.Job
```

安装该包只需一分钟或更短时间，但完成后，请打开解决方案资源管理器并展开“引用”节点。请注意，此包安装了许多依赖程序集，包括`Newtonsoft.Json`、`Microsoft.Data.Odata`，甚至还有一个名为`Hyak`的程序集。`Hyak`为任何进行 REST 调用的客户端提供了通用错误处理、跟踪、配置以及基于 HTTP/Rest 操作的框架。因此，包含它是合理的。

接下来，将以下`using`语句添加到`Program.cs`：

```
using System.Threading;
using Microsoft.Azure.Management.HDInsight.Job;
using Microsoft.Azure.Management.HDInsight.Job.Models;
using Hyak.Common;
```

然后，将以下内容直接添加到`Program.cs`中`Main()`方法的上方。这些语句声明了包含集群信息的变量，以便能够提交作业。

```
private static HDInsightJobManagementClient _hdiJobManagementClient;
private const string ExistingClusterName = "";
private const string ExistingClusterUri = ExistingClusterName + ".azurehdinsight.net";
private const string ExistingClusterUsername = "";
private const string ExistingClusterPassword = "";
```

下一步是添加代码，用于验证提交作业的用户身份，创建作业管理客户端的实例，然后调用一个方法来创建并提交作业。因此，将以下代码添加到`Main`方法中：

```
System.Console.WriteLine("The application is running ...");
var clusterCredentials = new BasicAuthenticationCloudCredentials { Username = ExistingClusterUsername, Password = ExistingClusterPassword };
_hdiJobManagementClient = new HDInsightJobManagementClient(ExistingClusterUri, clusterCredentials);
SubmitHiveJob();
System.Console.WriteLine("Press ENTER to continue ...");
System.Console.ReadLine();
```

最后一步是创建提交 Hive 作业的方法和代码。在 `Main` 方法下方添加以下代码。这就是从 `Main` 方法调用的 `SubmitHiveJob` 方法。`SubmitHiveJob` 方法中的代码会创建一个 Hive 作业，定义包含查询参数和参数的 Hive 查询，并提交该查询。

```
private static void SubmitHiveJob()
{
Dictionary defines = new Dictionary { { "hive.execution.engine", "ravi" }, { "hive.exec.reducers.max", "1" } };
List args = new List { { "argA" }, { "argB" } };
var parameters = new HiveJobSubmissionParameters
{
Query = "CREATE EXTERNAL TABLE StationUsage (Station string, Gate_location string, TranDate string, Day_type int, Flag int, Entry_or_exit string, Total_day_count int) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS TEXTFILE;",
Defines = defines,
Arguments = args
};
System.Console.WriteLine("Submitting the Hive job to the cluster...");
var jobResponse = _hdiJobManagementClient.JobManagement.SubmitHiveJob(parameters);
var jobId = jobResponse.JobSubmissionJsonResponse.Id;
System.Console.WriteLine("Response status code is " + jobResponse.StatusCode);
System.Console.WriteLine("JobId is " + jobId);
System.Console.WriteLine("Waiting for the job completion ...");
// Wait for job completion
var jobDetail = _hdiJobManagementClient.JobManagement.GetJob(jobId).JobDetail;
while (!jobDetail.Status.JobComplete)
{
Thread.Sleep(1000);
jobDetail = _hdiJobManagementClient.JobManagement.GetJob(jobId).JobDetail;
}
}
```

当作业提交时，会返回一个响应和 `JobId`。严格来说，只有在作业被提交并接受时，才会返回 `JobId`。请注意，在图 12-10 中，提交的作业状态是“OK”，因此返回了一个 `JobId`。

![A417852_1_En_12_Fig10_HTML.jpg](img/A417852_1_En_12_Fig10_HTML.jpg)

图 12-10。向 HDInsight 集群提交作业

最后一段代码仅循环检查作业状态。如果状态不是“完成”，它会等待片刻然后再次检查。作业完成后，会返回查询结果。但是，在图 12-10 的截图中，我没有包含结果，因为下面的示例将在您探索提交 Hive 查询的不同方法时展示结果。

此示例中使用的查询如下：

```
CREATE EXTERNAL TABLE StationUsage (Station string, Gate_location string, TranDate string, Day_type int, Flag int, Entry_or_exit string, Total_day_count int) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS TEXTFILE;
```

该查询在 Hive 中创建了一个新的外部表。外部表仅在 Hive 中存储表定义，而数据则保留在原始位置。由于您的数据存储在 Azure Data Lake Store 中，您希望将其保留在那里，并仅在读取时（当执行 `SELECT` 语句时）应用表模式。

从这个简单示例中可以学到的是，使用 .NET SDK 创建和提交 Hive 查询非常容易。

#### 用于 Visual Studio 的 HDInsight 工具

此示例同样使用 Visual Studio，但使用的是 HDInsight 工具。在撰写本文时，你可以从 [`www.microsoft.com/en-us/download/details.aspx?id=49504`](http://www.microsoft.com/en-us/download/details.aspx?id=49504) 下载这些工具。点击“下载”按钮，然后下载与你使用的 Visual Studio 版本（2013 或 2015）相对应的文件。保存该文件，下载完成后，运行安装程序。安装过程非常直接：在安装向导中选择默认选项，然后点击“安装”。大约一分钟后，安装程序将完成，届时你将拥有使用 Azure Data Lake（包括 HDInsight）所需的一切。

接下来，需要展开 `Server Explorer` 窗口，并连接到你的 Azure 订阅。你应该会在 `Server Explorer` 窗口中看到一个 `Azure` 节点。右键单击 `Azure` 节点，然后从上下文菜单中选择“连接到 Microsoft Azure 订阅”。在弹出的对话框中输入你的 Azure 订阅凭据，然后点击“登录”。每台工作站上你只需执行此操作一次。再次右键单击 `Azure` 节点，从上下文菜单中选择 `Refresh`，然后展开 `HDInsight` 节点；你应该会在列表中看到你的 HDInsight 集群。

创建一个新项目，在模板列表中你将看到一个名为 `Azure Data Lake` 的新节点。展开此节点，单击 `Hive` 节点，然后选择 `Hive Application` 模板，如图 12-11 所示。

![A417852_1_En_12_Fig11_HTML.jpg](img/A417852_1_En_12_Fig11_HTML.jpg)

图 12-11。

在 Visual Studio 中创建新的 Hive 应用程序

创建项目后，还会生成并打开一个新的 Hive 脚本。在 Hive 查询窗口中，输入以下内容：

```
set hive.execution.engine = tez;
DROP TABLE StationUsage;
CREATE EXTERNAL TABLE StationUsage (Station string, Gate_location string, TranDate string, Day_type int, Flag int, Entry_or_exit string, Total_day_count int)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
STORED AS TEXTFILE;
SHOW TABLES;
```

如果 `StationUsage` 表存在，此代码将删除该表，然后创建它。这与第一个示例中创建的表相同。然而，它还做了其他两件事。首先，它将 Hive 执行引擎设置为 `Tez`。Tez 是一个可扩展框架，用于提升 MapReduce 性能。其次，该查询执行了 `SHOW TABLES`，这与 SQL Server 中的 `SELECT * FROM sys.Tables` 功能相同。此时，你的查询窗口应如图 12-12 所示。

![A417852_1_En_12_Fig12_HTML.jpg](img/A417852_1_En_12_Fig12_HTML.jpg)

图 12-12.

Hive 查询窗口

要运行该查询，只需点击查询窗口工具栏上的“提交”按钮。此时会显示 Hive 作业摘要，并展示有关正在运行的作业的信息。点击 `Job Output` 链接即可查看作业结果，如图 12-13 所示。

![A417852_1_En_12_Fig13_HTML.jpg](img/A417852_1_En_12_Fig13_HTML.jpg)

图 12-13.

查看 Hive 作业输出

若要创建另一个查询脚本，你可以右键单击解决方案，选择 `Add ➤ New Item`，然后选择 `Hive Script` 项。一个更简单的方法是右键单击 `Server Explorer` 中的 `HDInsight` 节点，然后从上下文菜单中选择“Write a Hive Query”，如图 12-14 所示。你也可以通过从上下文菜单中选择 `View Jobs` 来查看当前正在运行的作业。

![A417852_1_En_12_Fig14_HTML.jpg](img/A417852_1_En_12_Fig14_HTML.jpg)

图 12-14.

从 Server Explorer 运行 Hive 查询

上下文菜单还提供了查看当前正在运行的作业的功能。

#### 查询控制台

最后一个示例将向你展示如何使用查询控制台来运行 Hive 作业。前面几个示例都需要 Visual Studio，当你在生产环境中运行 Hive 作业并需要对环境进行更多控制时，这会非常有用。然而，如果你只是想测试一个 Hive 查询，在我看来，没有什么地方比查询控制台更合适了。

在创建集群时，示例使用的是 Linux 操作系统，并且为了管理、监控、故障排除和运行查询，你需要使用 Ambari。Apache Ambari 是一个旨在简化 Hadoop 管理的项目。对于 HDInsight，你可以通过 Azure Portal 打开 Ambari Dashboard。打开 HDInsight 集群，在属性页面的正中间就是 `Ambari Views` 链接，如图 12-15 所示。

![A417852_1_En_12_Fig15_HTML.jpg](img/A417852_1_En_12_Fig15_HTML.jpg)

图 12-15.

打开 Ambari 视图

点击 `Ambari Views` 链接即可打开 Ambari View。页面打开后，点击菜单栏上的 `Dashboard` 链接，如图 12-16 所示。这个仪表板能让你直观地了解你的 Hadoop 集群中正在发生的事情。在这个仪表板中，你可以监控集群的健康状况和整体状态，收集指标，或者针对各种问题（例如节点宕机、磁盘空间不足等）设置警报。

![A417852_1_En_12_Fig16_HTML.jpg](img/A417852_1_En_12_Fig16_HTML.jpg)

图 12-16.

Ambari dashboard

要运行 Hive 查询，请点击 `Admin` 菜单旁边的图标，它将下拉一个菜单，其中包含一个名为 `Hive View` 的选项，如图 12-16 所示。选择该选项。

查看图 12-17 中的 Hive 查询页面，你应该会注意到几点。左侧是 `Database Explorer`。目前，只有默认数据库，但如有需要，可以创建其他数据库。右侧是一系列图标，它们允许你使用 HiveQL。在本示例中你将使用的两个分别是顶部的 SQL 图标和底部带有消息图标的那个。中间部分是编写和执行查询的地方。

![A417852_1_En_12_Fig17_HTML.jpg](img/A417852_1_En_12_Fig17_HTML.jpg)

图 12-17.

Hive 查询编辑器

对于此示例，你将执行一个简单的查询。只需输入 `SHOW TABLES;`。如前所述，这类似于 T-SQL 语句 `SELECT * FROM sys.tables`。更确切地说，是 `SELECT name FROM sys.tables`。点击“执行”按钮，你会立即注意到消息图标上出现一条新消息，同时还有一些文本说明查询已成功提交。

几秒钟后，文本将变为 `Status: SUCCEEDED`，并且查询结果将显示在查询下方的结果表中，如图 12-18 所示。

![A417852_1_En_12_Fig18_HTML.jpg](img/A417852_1_En_12_Fig18_HTML.jpg)

图 12-18.

检查结果

在结果中你会注意到 `StationUsage` 表存在，该表是由之前的第一个示例创建的。如果你运行了第二个示例，那么该表将被删除并重新创建。

在结束之前，请点击通知图标。此页面显示已提交的查询、成功和失败消息，并且如果存在失败，还会显示失败描述。正如我提到的，Ambari dashboard 是一种快速简便的方法，可用于执行查询、查看生成的错误（如果有）、以及管理和监控集群。

### 本章小结

本章重点介绍了 Azure HDInsight，这是一款基于 Hadoop 的大数据批处理解决方案。随着大数据处理和分析在组织中的应用，高效洞察数据的需求变得不可或缺。`HDInsight` 通过简化大数据集群的配置、管理和维护，在云端提供了这种能力。

在本章中，你了解了 Hadoop 以及 `HDInsight` 的概况，随后探讨了 `HDInsight` 与 Azure Data Lake Analytics 之间的区别。以此为基础，你创建了一个 `HDInsight` 集群，并学习了编写和执行批量查询的不同技术及方法。

第 13 章将重点介绍如何使用 Power BI 进行实时数据洞察与报表生成。