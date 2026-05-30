# 9. Azure Data Lake Store

上一部分中的章节完全专注于移动中的数据，即由设备生成，并通过通信、流式传输和转换服务进行路由，最终存入存储机制以供进一步分析和处理的数据。第 6 章使用 Azure 流分析，将传入的数据路由到了两个不同的数据存储：Azure Blob 存储和 Azure Data Lake Store。

正如你在第 6 章中所见，还有其他可用的输出来存储数据，包括 Azure DocumentDB 和 Azure SQL 数据库。DocumentDB 很有意思，因为你的数据是以 JSON 格式传入的，因此你的数据可以轻松地使用 DocumentDB 作为数据存储。DocumentDB 是一个完全托管的 NoSQL JSON 数据库，专为包括物联网在内的现代应用程序而设计。因此，对于存储传入数据来说，DocumentDB 无疑是一个有效的选择。

那么，为什么选择 Azure Data Lake Store 和 Azure Blob 存储作为流作业的输出呢？老实说，有两个原因。包含 Azure Blob 存储是为了展示可以在一个查询中包含多个输出，以及在路由数据时所带来的强大功能。一个查询可以将某些数据路由到一个输出，而另一个查询可以将其他数据路由到另一个输出。正如你在 Azure 流分析章节中所看到的，单个 Azure 流分析作业使用了两个不同的查询，将数据路由到两个不同的输出，每个输出都采用不同的格式。这非常强大。

那么，为什么选择 Azure Data Lake Store？这个问题的答案贯穿了本书所使用的示例。这个示例从多个树莓派和一块 Tessel 板获取数据，并通过 IoT 中心和流分析进行路由。这非常简单，但正如前面章节所指出的，想象一下有成千上万台这样的设备每秒或每分钟都在发送数据。再想象流经这些服务的工作负载以及所产生的数据量。接下来，想象一下需要快速高效地处理这些数据，以获得实时或近乎实时的洞察。本书中的示例使用了设备的温度信息，但试想这些数据是银行信息，而你在寻找欺诈检测——这是另一个需要尽快获知信息的示例。此外，数据存储应该能够扩展以满足客户端的需求以优化性能。

虽然在你的示例中生成的数据可能存储在 Azure Blob 存储中，但 Azure Blob 存储是一种通用存储机制，它专门用于以对象形式存储非结构化数据。你的场景或任何其他实时分析应用程序场景所需要的，是一个专门为大数据分析工作负载设计的、对类型或大小没有任何限制的超大规模存储库。欢迎来到 Azure Data Lake Store。

### Azure Data Lake

需要明确的是，并没有名为“Azure Data Lake”的微软产品或云服务。现在，说实话，不久之前确实有过，但它已经演变成了现在所谓的 Azure Data Lake Store。然而今天，人们所说的 Azure Data Lake 实际上是用于存储和分析大数据工作负载的三个独立服务：Azure Data Lake Store (ADLS)、Azure Data Lake Analytics (ADLA) 和 Azure HDInsight (HDI)。因此，当你说“Azure Data Lake”时，实际上指的是一小撮旨在让大数据分析变得容易的服务。

本章将完全专注于 Azure Data Lake Store，第 10 章将讨论 Azure Data Lake Analytics，第 11 章讨论 U-SQL 语言，第 12 章涵盖 Azure HDInsight。以下各节将简要讨论这些服务和技术，以帮助揭开它们的神秘面纱并提供清晰的解释，然后在接下来的章节中进一步深入探讨它们。

### Azure Data Lake Store

简单来说，`Azure Data Lake Store` 是一个面向企业的大数据分析工作负载的超大规模数据存储库。与存在文件大小、数据引入速度等限制的 Azure 存储不同，Azure Data Lake 存储在文件的大小、类型或数据引入与消费的速度方面没有限制。

通过兼容 WebHDFS 的 REST API 进行访问，`Azure Data Lake Store` 实现了专为性能优化的大数据分析，并包含企业级场景所需的安全、可伸缩性和可靠性等优势。HDFS 将在第 12 章中详细讨论，但这里我会简要概述一下，同时也会涉及`WebHDFS`。`HDFS`，即`Hadoop 分布式文件系统`，是 Apache Hadoop 的一部分，提供对数据的高吞吐量访问。`WebHDFS` 是一个 HTTP REST API，它为`HDFS`提供了`FileSystem`接口。

### Azure Data Lake Analytics

`Azure Data Lake Analytics` 完全关乎编写、运行和管理数据分析作业。`Azure Data Lake Analytics` 消除了管理分布式基础设施的复杂性，让您能够专注于数据本身并提取所需见解。`ADLA` 可动态预配资源以满足分析作业的扩展需求，轻松处理 PB 级和 EB 级数据。`ADLA` 将在第 10 章中详细讨论。

#### U-SQL

`Azure Data Lake Analytics` 包含一种名为 `U-SQL` 的查询语言，即统一 SQL。这种语言将 `SQL` 声明式且强大的查询语言与 `C#` 的表达能力相结合，使开发人员能够利用他们现有的技能构建分析作业。`U-SQL` 将在第 11 章中介绍。

#### Azure HDInsight

`Azure HDInsight` 是一种基于 `Hortonworks 数据平台 (HDP)` `Hadoop` 发行版的可扩展处理和分析云服务。部署 `Azure HDInsight` 集群会预配一个托管的 `Apache Hadoop` 集群，提供一个高度可扩展的框架，用于处理和分析大数据工作负载。`Hadoop` 通常泛指其分布式组件整体，包括 `Apache HBase`、`Spark`、`Storm` 以及同一生态系统中的其他技术。然而，就我们的目的而言，`Hadoop` 指的是用于处理和分析数据的查询工作负载及编程模型。更多关于 `Hadoop` 和 `HDInsight` 的内容，请参见第 12 章。

通过这个简要介绍，本章其余部分将重点介绍 `Azure Data Lake Store`。

### Azure Data Lake Store

简单来说，`Azure Data Lake Store` 是一个面向企业的超大规模数据存储库，适用于大数据分析工作负载。`ADLS` 让您能够将任意大小和类型的数据存储在一个专为分析存储数据而设计的单一位置。

本书中多次使用了“超大规模”一词，但“超大规模”究竟意味着什么？这个术语源于分布式计算，指一个平台能够动态且高效地从一台或几台服务器扩展到数百台甚至数千台服务器（取决于工作负载）的能力。超大规模计算最常见于处理大数据类型工作负载的云计算中，因此在 `ADL`、`ADLS` 和 `HDinsight` 中看到并使用超大规模计算也就不足为奇了。

`ADLS`（及 `ADLA`）具备您对分析型数据存储所期望的企业级能力，包括安全性、可靠性和可扩展性。`ADLS` 的一个关键能力是，它在设计时充分考虑到了超大规模分布式文件系统，包括 `Hadoop` 和 `Hadoop 分布式文件系统`。因此，其数据可以通过 `HDInsight` 集群从 `Hadoop` 访问，并且可以通过兼容 `WebHDFS` 的 API 访问这些数据。这使得现有使用 `WebHDFS` API 的应用程序或服务能够轻松利用 `ADLS`。

`ADLS` 中的数据也可以通过 `Azure 门户`、`Azure Powershell` 以及适用于 `.NET`、`Node.js` 和 `Java` 的 SDK 进行访问。所有这些接口都允许您对 `ADLS` 中的数据进行操作，包括创建文件夹和文件、上传和下载数据等。

值得再次强调的是，`ADLS` 对数据的类型和大小没有施加任何限制。文件的大小可以从 KB 到 PB 乃至 EB 级不等，并且通过创建副本来实现持久存储，从而使数据具有高可用性。此外，通过使用 `Azure Active Directory` 进行身份验证，并使用访问控制列表来管理谁有权访问数据，数据的安全性也得到了保障。

下一节将演示如何创建一个 `Azure Data Lake Store`。

#### 创建 Data Lake Store

第 6 章中的示例演示了如何创建 `Azure Data Lake Store`。此处将再次展示这个简单的过程，作为使用 `Azure Data Lake Store` 的引子。在您常用的浏览器中导航至 `Portal.Azure.com` 打开 `Azure 门户`。进入新门户后，依次选择“新建” ➤ “智能 + 分析” ➤ “Data Lake Store”。

此时会打开“新建 Data Lake Store”边栏选项卡，如图 9-1 所示，创建 `Data Lake Store` 需要输入或选择的内容并不多。只需为其命名，选择适当的资源组和位置，然后点击“创建”即可。

![A417852_1_En_9_Fig1_HTML.jpg](img/A417852_1_En_9_Fig1_HTML.jpg)

图 9-1. 创建新的 Azure Data Lake Store 帐户

由于在撰写本文时该服务处于预览阶段，目前唯一可用来创建 `Azure Data Lake Store` 的位置是美国东部 2 数据中心。当该服务正式发布 (GA) 时，将提供更多数据中心和区域。

不到一分钟，`Azure Data Lake Store` 应该就创建完成了，并会显示如图 9-2 所示的基本信息和设置边栏选项卡。

![A417852_1_En_9_Fig2_HTML.jpg](img/A417852_1_En_9_Fig2_HTML.jpg)

图 9-2. Azure Data Lake Store 基本信息边栏选项卡

我不会在“设置”边栏选项卡上花太多时间，但会重点介绍几项内容，并在本章后面部分进行讨论。首先是访问控制 (IAM) 列表。此区域用于定义谁有权访问 `Data Lake Store` 以及他们拥有哪种类型的访问权限。

“防火墙”边栏选项卡允许您在网络层面控制对 `Data Lake Store` 中数据的访问。通过启用防火墙并添加 IP 地址范围，只有该 IP 地址范围内的客户端才能连接到 `Data Lake Store`。这是一种网络隔离类型，您可以在网络层面控制对数据的访问。

“数据资源管理器”边栏选项卡提供对 `Azure Data Lake` 中数据的数据管理功能，包括创建和重命名文件夹、上传新数据或通过访问控制列表定义权限。

至此，让我们将注意力转向实际使用 `Azure Data Lake Store`。我们将花一点时间在 `Azure 门户` 上，其余时间则用于构建一个可直接与 `Azure Data Lake Store` 配合使用的应用程序。

## 使用 Azure Data Lake Store

如上所述，有多种方式可以与 `Azure Data Lake Store` 交互，包括 `Powershell` 和一些 API。接下来的两节将向您展示如何使用 `Azure 门户` 和 `.NET SDK` 对 `Data Lake Store` 执行一些操作。

### Azure 门户

本部分主要介绍数据浏览器。首次在 Azure 门户中打开 Data Lake Store 时，会看到“设置”边栏选项卡，可在此监控和管理 Data Lake Store，如图 9-2 所示。不过，该边栏选项卡中一个关键链接是“数据浏览器”边栏选项卡，如图 9-3 所示。

![A417852_1_En_9_Fig3_HTML.jpg](img/A417852_1_En_9_Fig3_HTML.jpg)

图 9-3. ADLS 数据浏览器边栏选项卡

通过“数据浏览器”边栏选项卡，可以导航 Data Lake Store 的文件夹和文件结构，还可以创建新文件夹或子文件夹、创建新文件以及定义文件夹和文件级别的访问权限。

选择文件会打开“文件预览”边栏选项卡，默认显示文件中的前 25 行数据。在“文件预览”边栏选项卡中，还可以下载、重命名或删除该文件，查看文件属性，并通过“设置过期时间”选项指定文件的自动删除时间。`Set Expiry` 选项类似于垃圾回收过程，可用于清理不再需要的旧数据。只需指定文件过期的日期和时间，当该特定文件达到指定的日期和时间时，ADLS 服务会自动删除该文件。

请注意图 9-3 和图 9-4 中显示的来自 Azure 流分析输出到 Azure Data Lake Store 的文件夹结构。在 Data Lake Store 的输出中，该示例将路径前缀模式定义为 `tempcluster/logs/{date}`，这会导致数据按年份和月份进行分隔。

![A417852_1_En_9_Fig4_HTML.jpg](img/A417852_1_En_9_Fig4_HTML.jpg)

图 9-4. ADLS 文件夹和文件结构

但需要指出的是，与 Azure Blob 存储不同，使用 Azure Data Lake Store 对文件大小没有限制（如前所述），因此不再需要小文件。如果需要，可以将数据写入一个不会翻转的连续文件中。不过，出于数据管理和组织的考虑，按上述方法应用路径前缀模式会很有帮助。

最后，门户在处理 ADLS 文件时新增了一项功能，允许在预览文件时使用自定义分隔符，因此您可以定义自己的分隔符。

安全性将在本章后面讨论；下一节将介绍如何使用 Visual Studio 处理 Azure Data Lake Store。

### Visual Studio

Microsoft 提供了多个 SDK 和 API 来对 Azure Data Lake Store 执行基本操作，包括 .NET、Node 和 Java。本节将演示如何使用 .NET SDK 创建一个控制台应用程序，用于创建文件夹、上传和下载文件以及列出文件。

打开 Visual Studio 2015 并创建一个新的 C# 控制台应用程序，为其命名为 `ADLSApp` 或类似名称。创建项目后，通过选择“工具” ➤ “NuGet 包管理器” ➤ “包管理器控制台”来打开“包管理器控制台”。在“包管理器控制台”中，分别输入并执行以下三个命令，以安装用于处理 Data Lake Store 帐户和文件系统管理功能的相应类：

```
Install-package Microsoft.Azure.Management.DataLake.Store
Install-package Microsoft.Azure.Management.DataLake.StoreUploader -pre
Install-package Microsoft.Rest.ClientRuntime.Azure.Authentication -pre
```

`StoreUploader` 包提供了将数据快速上传到 Azure Data Lake Store 的功能，而 `Authentication` 包则提供基于 ADAL 的身份验证。在撰写本文时，`StoreUploader` 和 `Authentication` 包仍处于预览阶段，因此使用了 `-pre` 参数。建议您检查 `Nuget.org` 上的每个包，以确认它们是否仍处于预览状态。

安装完这三个包后，打开 `Program.cs`，在现有的 `using` 语句下添加以下语句：

```
using Microsoft.Azure.Management.DataLake.Store;
using Microsoft.Rest.Azure.Authentication;
using Microsoft.Azure.Management.DataLake.StoreUploader;
using Microsoft.Azure.Management.DataLake.Store.Models
```

接下来，在 `class Program` 中的 `Main()` 方法之前，添加以下变量声明：

```
private static DataLakeStoreAccountManagementClient _adlsClient;
public static DataLakeStoreFileSystemManagementClient _adlsFileSystemClient;
private const string _adlsAccountName = "temperature";
private const string _resourceGroupName = "WestUS-RG";
private const string _location = East US 2";
private const string _subId = "";
```

`DataLakeStoreAccountManagementClient` 类用于管理 Azure Data Lake Store 的各个方面。例如，您将使用此类来列出和管理您的 Data Lake Store 帐户。`DataLakeStoreFileSystemManagementClient` 类用于管理与存储交互的各个方面，例如上传和下载文件、创建和删除目录等。

继续示例，在 `Main` 方法中，添加以下代码。请务必添加您自己的 Azure 订阅 ID。

```
string localFolderPath = @"C:\Projects\";
string localFilePath = localFolderPath + "TempSensorData.json";
string remoteFolderPath = "/tempdata/";
string remoteFilePath = remoteFolderPath + "TempSensorData.json";
SynchronizationContext.SetSynchronizationContext(new SynchronizationContext());
var domain = "common";
var nativeClientApp_ClientId = "1950a258-227b-4e31-a9cf-717495945fc2";
var activeDirectoryClientSettings = ActiveDirectoryClientSettings.UsePromptOnly(nativeClientApp_ClientId, new Uri("urn:ietf:wg:oauth:2.0:oob"));
var creds = UserTokenProvider.LoginWithPromptAsync(domain, activeDirectoryClientSettings).Result;
_adlsFileSystemClient = new DataLakeStoreFileSystemManagementClient(creds);
_adlsClient = new DataLakeStoreAccountManagementClient(creds);
_adlsClient.SubscriptionId = _subId;
CreateDirectory("tempdata2");
UploadFile(localFilePath, remoteFilePath);
List myList = ListItems(remoteFilePath);
DownloadFile(remoteFilePath, localFolderPath + "TempSensorData2.json");
```

简要回顾一下这段代码，有几点需要指出。首先，在撰写本文时，Azure Data Lake Store 仍处于预览阶段，并且仅在“美国东部 2”数据中心可用。一旦该服务正式发布，它将在大多数（如果不是全部）Azure 数据中心中提供。

接下来是定义客户端应用程序的客户端 ID 以及所有 Active Directory 设置的代码部分。您会注意到，其中很多内容（如客户端 ID、域和其他信息）都是硬编码的。有两种方法可以对 Azure Data Lake 进行身份验证：最终用户身份验证和服务到服务身份验证。本示例使用最终用户身份验证，这意味着，在尝试与 ADLS 或任何连接到 ADLS 的服务进行交互时，会验证最终用户的身份。ADLS 使用 Azure Active Directory (AAD) 进行身份验证，并且每个 Azure 订阅都可以关联到一个 AAD 实例。Azure Active Directory 的优点之一是，它可以轻松地与现有的本地 Windows Server Active Directory 集成，从而利用现有的身份投资。

回到这个示例，上面的代码使用了最终用户身份验证，因此使用了默认对所有 Azure 订阅可用的客户端 ID 的 Azure Active Directory。这使得本示例的讲解更加简单，有助于将重点放在 ADLS 而非 AAD 上。但是，如果您想使用自己的 AAD 和应用程序客户端 ID，则需要创建一个 AAD 本机应用程序，然后在 ADLS 代码中使用该 AAD 域、客户端 ID 和重定向 URI。有关创建 Azure Active Directory 应用程序的信息，请访问[`https://azure.microsoft.com/en-us/documentation/articles/resource-group-create-service-principal-portal/#create-an-active-directory-application`](https://azure.microsoft.com/en-us/documentation/articles/resource-group-create-service-principal-portal/#create-an-active-directory-application)。

上述代码的其余部分创建了`DataLakeStoreAccountManagementClient`和`DataLakeStoreFileSystemManagementClient`类的新实例，然后调用方法在 ADLS 中创建目录、上传文件、列出新创建目录中的文件，最后下载文件。但是，这些方法还不存在，所以让我们来创建它们。在`Main`方法下方，添加以下四个方法：

```
public static void CreateDirectory(string path)
{
    _adlsFileSystemClient.FileSystem.Mkdirs(_adlsAccountName, path);
}
public static void UploadFile(string srcFilePath, string destFilePath, bool force = true)
{
    var parameters = new UploadParameters(srcFilePath, destFilePath, _adlsAccountName, isOverwrite: force);
    var frontend = new DataLakeStoreFrontEndAdapter(_adlsAccountName, _adlsFileSystemClient);
    var uploader = new DataLakeStoreUploader(parameters, frontend);
    uploader.Execute();
}
public static List<List<string>> ListItems(string directoryPath)
{
    return _adlsFileSystemClient.FileSystem.ListFileStatus(_adlsAccountName, directoryPath).FileStatuses.FileStatus.ToList();
}
public static void DownloadFile(string srcPath, string destPath)
{
    var stream = _adlsFileSystemClient.FileSystem.Open(_adlsAccountName, srcPath);
    var filestream = new FileStream(destPath, FileMode.Create);
    stream.CopyTo(filestream);
    filestream.Close();
    stream.Close();
}
```

花点时间看看这些代码，您会发现，只需不到 20 行代码就能在 ADLS 中处理文件和目录。这些代码大部分（如果不是全部的话）都需要解释。这四个方法都使用了`DataLakeStoreFileSystemManagementClient`类来轻松处理 ADLS。第一个方法简单地调用了`Mkdirs`方法来创建目录。第二个方法使用该类将文件上传到新创建的目录；第三个方法使用`ListFileStatus`方法列出新创建目录中的所有文件（初次运行代码后应该只有一个文件），然后使用`Open`方法下载文件。

在这些示例中，您没有看到`DataLakeStoreAccountManagementClient`类的使用，尽管已经创建了它的一个实例。可以将以下代码添加到上述项目中，它只是使用该类来获取指定订阅中所有 Azure Data Lake Store 帐户的列表：

```
public static List<DataLakeStoreAccount> ListAdlStoreAccounts()
{
    var response = _adlsClient.Account.List();
    var accounts = new List<DataLakeStoreAccount>(response);
    return accounts;
}
```

至此，您应该对 Azure Data Lake Store 及其功能和用途有了相当扎实的理解。但本章将以一个重要的主题——安全性以及如何在 ADLS 中保护数据安全来做个收尾。

### 安全性

本章前面讨论了 Azure Data Lake Store 的优势，其中包括为任何类型和大小的数据提供无限的存储容量，以及卓越的性能和可扩展性。尽管这些优势非常巨大，但如果数据本身不安全，它们就没有多大意义。企业花费大量时间和金钱来确保其重要数据的安全存储。

#### 身份验证

在本章前面，我展示了通过防火墙实现网络隔离的一层安全性，其中定义了 IP 地址范围，以便您可以在网络级别控制谁可以访问您的数据。但这只是冰山一角，因为我还讨论了 Azure Data Lake Store 如何利用 Azure Active Directory 来管理用户和组的身份与访问权限。让我们更深入地探讨这个主题。

使用 `AAD` 对 `ADLS` 进行访问控制有几个关键优势，其中最大的优势是能够简化身份管理。只需在目录中管理帐户即可控制用户或服务。其他优势包括支持多重身份验证，以及能够通过 `OAuth` 和其他开放标准协议从任何客户端进行身份验证。

#### 授权

一旦 `AAD` 对用户进行了身份验证，`ADLS` 就会接管对 Data Lake Store 内的权限进行控制。`ADLS` 内的授权通过两种不同的方法执行，以管理与帐户相关和数据相关的活动：

- **RBAC（基于角色的访问控制）**：用于帐户管理

- **POSIX ACL**：用于数据访问

##### 基于角色的访问控制

`ADLS` 默认定义了四种基本角色，它们提供不同的帐户操作。以下列表中还讨论了不分配任何角色的第五种选项。

- **无角色**：他们只能使用命令行工具浏览 Data Lake Store。

- **所有者**：超级用户。所有者对数据拥有完全访问权限。

- **贡献者**：可以管理某些帐户管理职责，但不能添加或删除角色。不允许管理资源。

- **读取者**：允许您查看所有内容，但不能进行任何更改。

- **用户访问管理员**：管理用户对帐户的访问权限。

每个角色都可以通过 Azure 门户、`PowerShell` 和 `Rest APIs` 使用。另请注意，并非所有角色都会影响数据访问。

#### ACLs

`ACLs`，或访问控制列表，提供了一种为特定命名用户或命名组设置不同权限的方法。`ACLs` 带来了额外的安全优势，因为它们能够实现不同于传统用户和组组织层级的权限。

`ADLS` 支持 `POSIX ACLs`。`POSIX` 代表可移植操作系统接口（Portable Operating System Interface for Unix），是一系列旨在维护包括 `Unix` 在内的操作系统之间兼容性的标准。`Azure Data Lake Store` 是一个层级文件系统，与 `Hadoop` 的 `HDFS` 非常相似，因此 `ADLS` 支持 `POSIX ACLs` 是合理的。

`ADLS` 中的 `ACLs` 控制着对所有者角色、所有者组以及其他用户和组的资源的读、写和执行权限。你可以在根文件夹、子文件夹以及单个文件上应用 `ACLs`。需要明确的是，`ADLS` 实现和使用的 `POSIX` 模型中的权限是应用并存储在项目本身上的，不能从父项目继承。

图 9-5 显示了温度根文件夹和子文件夹，以及在根文件夹上应用的 `ACLs`，到目前为止这些权限只适用于我。

![A417852_1_En_9_Fig5_HTML.jpg](img/A417852_1_En_9_Fig5_HTML.jpg)

**图 9-5.** 查看根 `ADLS` 文件夹上的访问权限

可以通过点击“访问”边栏上的“新建”按钮，选择用户或组，然后选择他们的权限（读、写、执行），来轻松添加新用户并定义其 `ACLs`。见图 9-6。

![A417852_1_En_9_Fig6_HTML.jpg](img/A417852_1_En_9_Fig6_HTML.jpg)

**图 9-6.** 添加新用户并设置权限

企业期望其业务数据是安全的，尤其是在云中，通过结合关键安全功能，包括网络隔离、审计、通过 `AAD` 进行身份验证以及通过 `ACLs` 进行授权，使 `Azure Data Lake Store` 能够成为适用于大数据分析工作负载的企业级数据存储库。

## 总结

随着企业努力通过大数据分析来获得更深入、更好的业务洞察，他们寻求一个旨在提供满足安全要求所需功能的存储库。本章介绍了 `Azure Data Lake Store`，这是一种专为处理大数据分析工作负载而设计的企业级云服务。

你了解了为何需要这样的服务，然后了解了 `Azure Data Lake Store` 是什么，以及它在 `Azure Data Lake` 系列服务中的定位。你学习了如何通过 `Azure Portal` 创建 `Azure Data Lake Store`，然后了解了 `Azure Data Lake Store` 的许多方面和特性，包括 `Data Explorer`。

接着，你探索了如何通过 `Azure Portal` 以及 `Visual Studio` 和 `.NET SDK` 与 `Azure Data Lake Store` 进行交互，以展示使用 `Azure Data Lake Store` 是多么简单。

然后，你探讨了至关重要的安全主题，以及如何通过 `Azure Active Directory` 进行身份验证和通过访问控制列表进行授权，在保护 `Azure Data Lake Store` 中的数据方面发挥重要作用。你还学习了其他安全功能，包括可以通过防火墙规则实现的网络隔离，这些规则可以进一步保护数据。

第 10 章将介绍 `Azure Data Lake Analytics`，这是一种通过分布式作业实现数据分析的服务。