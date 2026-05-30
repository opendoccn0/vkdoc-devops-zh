# 4. Azure，一个微服务平台

让我们根据微服务的定义来审视 Azure：

- Azure 服务是隔离且自主的：是
- Azure 服务是可配置的：是
- Azure 服务提供弹性伸缩能力：是
- Azure 服务可通过安全端点进行编程：是
- Azure 服务可通过 ReST API 实现自动化，从而完全通过软件控制服务的创建、管理、监控和销毁：是
- Azure 服务是可组合的，能够以无数种方式组合以制定满足业务和技术目标的解决方案：是

Azure 的成品服务（例如 SQL 数据库、Service Bus 或 DocumentDB）展示了微服务的特征，因为它们本身就是使用微服务架构设计和实现的。每个成品服务都由多个微服务组成，每个微服务提供不同的功能。如果你将 Azure 视为一个针对微服务优化的平台，你将能够为你的解决方案从该平台中获取最大价值。

在撰写本文时，Azure 拥有 11 个服务类别，每个类别都包含多个提供丰富功能的成品服务：

- 计算：虚拟机、云服务、远程应用和批处理
- Web 和移动：Web、移动、API 和逻辑应用、API 管理、通知中心、移动服务
- 数据和存储：SQL 数据库、DocumentDB、Redis 缓存、存储、StorSimple、搜索
- 分析和 IoT：HDInsight、机器学习、流分析、数据工厂、事件中心、SQL 数据仓库
- 网络：虚拟网络、Express Route、流量管理器、负载均衡器、DNS、VPN 网关
- 媒体和 CDN：媒体服务、编码、媒体播放器、媒体智能、内容保护、实时和点播流、内容交付网络 (CDN)
- 混合集成：Service Bus、BizTalk 服务、备份、站点恢复
- 身份和访问管理：Active Directory、多重身份验证
- 开发人员服务和管理：Visual Studio Online (VSO)、Application Insights
- 管理：Key Vault、调度程序、自动化、运营洞察

微软 Azure 团队采用精益工程和敏捷方法来开发其微服务，并使用持续交付部署流程，以便快速提供对新服务（预览版）的早期访问以及对现有服务的更新。如果你觉得 Azure 缺少某些功能，就像新英格兰的天气一样，只需等待 15 分钟。

在本章中，你将了解几个 Azure 成品服务，并学习如何实例化、配置和开发代码来使用这些服务。你将研究存储服务（例如 Azure 存储、SQL 数据库、DocumentDB 和 Redis 缓存）；由 Service Bus 提供的消息传递服务；API 网关服务 API 管理；以及部署容器云服务和应用服务。

将会呈现一种模式，你希望在开发自己的微服务时沿用该模式：自动化创建服务的能力、公开可编程 API 以及使用 ReST 的管理 API 的能力，以及架构设计你的服务以实现弹性伸缩的能力。通过检查这些 Azure 服务，你将能够为自己的微服务利用这种方法，并充分利用 Azure 来构建你的软件即服务解决方案。

## 数据和存储

数据和存储服务为你提供了关于如何持久化、事务处理和缓存数据的选择。每个服务都有其自身的特点和用例。

### Azure 存储

Azure 存储是一项提供存储和检索 PB 级高可用非结构化数据的服务。Azure 存储有四种类型：

- Blob：二进制大型对象，例如文档和媒体，适用于存储任何类型的文件。
- 表：类似于 NoSQL 的数据，适用于无需分片（在数据存储中创建水平分区）即可扩展。
- 队列：可靠的消息传递，适用于应用程序的松散耦合。
- 文件：托管文件共享，适用于模拟磁盘驱动器。

你可以使用 ReST 对这些存储服务进行编程，或利用客户端 SDK。Azure 存储的架构（如图 4-1 所示）提供了通用的横向扩展、负载均衡和索引能力，用于管理分区。该层又建立在分布式复制层之上，该层提供本地冗余存储 (LRS)（创建数据的三份副本）和异地冗余存储 (GRS)（创建数据的六份副本）。

![A978-1-4842-1275-2_4_Fig1_HTML.jpg](img/A978-1-4842-1275-2_4_Fig1_HTML.jpg)

图 4-1. Azure 存储架构

首先，你需要在 Azure 中创建一个存储帐户。

在预览门户中，单击左上角的 **新建** 按钮（见图 4-2）。

![A978-1-4842-1275-2_4_Fig2_HTML.jpg](img/A978-1-4842-1275-2_4_Fig2_HTML.jpg)

图 4-2. 创建 Azure 存储帐户

- 从菜单中选择 **数据 + 存储**。
- 选择 **存储**。
- 填写表单，提供唯一名称、定价层、资源组、订阅和位置，然后单击 **创建**。

创建存储帐户后，导航到存储帐户屏幕，然后点击密钥图标以访问连接字符串（见图 4-3）。

![A978-1-4842-1275-2_4_Fig3_HTML.jpg](img/A978-1-4842-1275-2_4_Fig3_HTML.jpg)

图 4-3. 管理 Azure 存储帐户的密钥

现在，你可以通过编程方式访问新的存储帐户了。将连接字符串放入解决方案的 `app.config` 或 `web.config` 中，并使用 NuGet 包管理器安装 Azure 存储客户端 SDK（见图 4-4）。

![A978-1-4842-1275-2_4_Fig4_HTML.jpg](img/A978-1-4842-1275-2_4_Fig4_HTML.jpg)

图 4-4. 安装 Azure 存储 NuGet 包

根据需要添加对 Azure 存储命名空间的引用，以便能够使用 Blob、表、队列或文件客户端。

```csharp
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Auth;
using Microsoft.WindowsAzure.Storage.Blob;
using Microsoft.WindowsAzure.Storage.Table;
using Microsoft.WindowsAzure.Storage.Queue;
using Microsoft.WindowsAzure.Storage.File;
```

以下是使用 Blob 客户端将文件上传到存储的示例：

```csharp
// connect to the storage account
CloudStorageAccount storageAccount = CloudStorageAccount.Parse(
    ConfigurationManager.ConnectionStrings["StorageConnStr"]);

// create the blob client.
CloudBlobClient blobClient = storageAccount.CreateCloudBlobClient();

// retrieve a reference to a container.
CloudBlobContainer container = blobClient.GetContainerReference("mynewcontainer");

// create the container if it doesn't already exist.
container.CreateIfNotExists();

// Create a blob "mynewblob" with contents from a local file.
using (var fileStream = System.IO.File.OpenRead(@"path\myfile"))
{
    blockBlob.UploadFromStream(fileStream);
}
```

当你将存储集成到解决方案中时，你将需要一种简便的方法来导航、检查状态以及添加和移除内容。有许多可用的工具，其中一些是免费的，另一些则需要支付少量费用。Visual Studio 在服务器资源管理器中提供了 Azure 存储资源管理器。Azure 存储资源管理器是一个独立应用，可以从 CodePlex 免费下载，地址为 `http://azurestorageexplorer.codeplex.com/`。

Azure Explorer 由 Cerebrata 开发，同样是一款独立的免费工具。请访问 [`www.cerebrata.com/`](http://www.cerebrata.com/)。

Azure Management Studio 是 Cerebrata 推出的一款功能丰富的工具（见图 4-5）。它提供 30 天试用期，供你体验其高级功能。

![A978-1-4842-1275-2_4_Fig5_HTML.jpg](img/A978-1-4842-1275-2_4_Fig5_HTML.jpg)

图 4-5. Cerebrata 的 Azure Management Studio

### SQL 数据库

SQL 数据库提供关系型数据库作为托管服务。它基于 Microsoft SQL Server 引擎，并支持现有的工具、库和 API。如果你希望利用现有的数据访问代码，这将非常理想。

SQL 数据库可配置为支持纵向扩展和横向扩展两种模式。它还提供审计、还原、异地复制以及最多 35 天内的任意时间点还原功能。

若要预配 SQL 数据库实例，请访问 Azure 门户 (`https://portal.azure.com`)，登录并依次点击“新建”➤“数据 + 存储”➤“SQL 数据库”（见图 4-6）。填写表单，提供服务器名称、登录凭据，并可选地提供默认数据库的名称。

![A978-1-4842-1275-2_4_Fig6_HTML.jpg](img/A978-1-4842-1275-2_4_Fig6_HTML.jpg)

图 4-6. 预配 SQL 数据库

SQL 数据库实例化后，请访问 `http://manage.azure.com` 的“经典”门户，配置防火墙规则和你的 IP 地址，并检索数据库连接字符串（见图 4-7）。

![A978-1-4842-1275-2_4_Fig7_HTML.jpg](img/A978-1-4842-1275-2_4_Fig7_HTML.jpg)

图 4-7. SQL 数据库防火墙和连接设置

你可以使用当前用于本地 SQL Server 实例的相同工具来访问、管理和开发，包括 SQL Server Management Studio 和 Visual Studio。

### DocumentDb

NoSQL 已作为关系型数据库的替代方案出现，它提供了更敏捷的数据存储，能够很好地适应当前使用的高速度开发流程。由于 JSON 序列化同时用于网络通信和存储格式，它消除了应用程序对象模型与数据库之间的阻抗失配。

DocumentDb 提供可调的一致性，允许从四个级别中进行选择：

*   **强一致性**：保证只有在副本 DocumentDb 服务组全部确认写入已提交后，写入才可见；这提供了对数据一致性的最佳保证，但性能水平最低。

*   **有限过时**：保证所有写入成功，但不保证读取能跟上这些更新；为读取操作提供可预测的行为，同时实现最低延迟的写入。

*   **会话一致性**：保证单个读写操作，并且能够读取自己的写入；在提供低延迟写入的同时，提供可预测的读取操作。

*   **最终一致性**：最弱的一致性形式，客户端可能获取到比之前看到的更旧的值；提供最弱的读取一致性，但读写延迟最低。

这些定义明确、粒度精细的一致性级别使您能够在一致性、可用性和延迟之间做出合理的权衡。通过访问门户并依次点击“新建”➤“数据 + 存储”➤“Azure DocumentDb”，可以实例化 DocumentDb 实例（见图 4-8）。

![A978-1-4842-1275-2_4_Fig8_HTML.jpg](img/A978-1-4842-1275-2_4_Fig8_HTML.jpg)

图 4-8. 预配 DocumentDb

您可以在 DocumentDb 实例的上下文中定义一个或多个数据库。每个数据库可以有一个或多个集合。集合可以包含 JSON 格式的文档，以及用 JavaScript 编写的存储过程、触发器和用户自定义函数 (UDF)（见图 4-9）。

![A978-1-4842-1275-2_4_Fig9_HTML.jpg](img/A978-1-4842-1275-2_4_Fig9_HTML.jpg)

图 4-9. DocumentDb 内部结构

DocumentDb 是一个无模式数据库系统。它不需要为 JSON 文档定义任何架构。当您向集合添加文档时，DocumentDb 会自动为其建立索引，并使其可供查询。与所有 Azure 服务一样，您可以使用其 ReST API 或利用多种语言 SDK 之一对 DocumentDb 进行编程。

DocumentDb 实例化后，您可以从 Azure 预览门户的“密钥”边栏选项卡中检索 URI 和安全密钥值。这些值用于连接到 DocumentDb（见图 4-10）。

![A978-1-4842-1275-2_4_Fig10_HTML.jpg](img/A978-1-4842-1275-2_4_Fig10_HTML.jpg)

图 4-10. DocumentDb 密钥

对 DocumentDb 的查询是通过对分层 JSON 文档使用结构化查询语言 (SQL) 来完成的。假设您在 DocumentDb 中有一个引用数据集合，其中的 JSON 文档格式如下：

```json
{
    "id": "dfe49be8-5bd2-4eb0-8bb7-ef1c4b361936",
    "cachettl": 1,
    "domain": "States",
    "code": "AL",
    "codevalue": "Alabama",
    "link": "US",
    "sequence": 0,
    "attributes": [
        {
            "key": "Capitol",
            "val": "Montgomery"
        },
        {
            "key": "Population",
            "val": "4779736"
        },
        {
            "key": "Square Miles",
            "val": "52419"
        }
    ],
}
```

创建一个查询以检索引用数据集合中的所有州，如下所示：

```sql
SELECT * FROM Entity e where e.domain="States"
```

你还可以通过知道 `attributes` 数组中的第一个元素的键值为 `Capitol` 来获得相同的结果：

```sql
SELECT * FROM Entity e where e.attributes[0].key="Capitol"
```

如果你想查找美国的引用实体，查询将如下所示：

```sql
SELECT * FROM Entity e where e.code="US"
```

返回的 JSON 将如下所示：

```json
{
    "id": "6fa6150d-5a83-44e6-95eb-5e299b29e89a",
    "cachettl": 1,
    "domain": "CountryCodes",
    "code": "US",
    "codevalue": "UNITED STATES",
    "link": "",
    "sequence": 0,
    "attributes": [
        {
            "key": "ICO",
            "val": "USA"
        }
    ],
}
```

若要在 .NET 中使用 `DocumentDb`，需通过 Visual Studio 中的 NuGet 引用 Azure DocumentDb 客户端（参见图 4-11）。

![A978-1-4842-1275-2_4_Fig11_HTML.jpg](img/A978-1-4842-1275-2_4_Fig11_HTML.jpg)

图 4-11. 安装 DocumentDb NuGet 包

以下是一个使用客户端 SDK 连接和查询 DocumentDb 的示例。首先，创建一个封装 DocumentDb 连接并提供通用 `id` 查询方法的类。我们将这个类命名为 `DocDb`。

```csharp
using Microsoft.Azure.Documents;
using Microsoft.Azure.Documents.Client;
using Microsoft.Azure.Documents.Linq;

namespace LooksFamiliar.Microservice.Store
{
    public class Dbase : IDbase
    {
        private string _docdburi;
        private string _docdbkey;
        private DocumentClient _client;
        private Database _database;
        private DocumentCollection _collection;

        public Dbase(string docdburi, string docdbkey)
        {
            _docdburi = docdburi;
            _docdbkey = docdbkey;
        }

        public void Connect(string databaseId, string collectionId)
        {
            try
            {
                _client = new DocumentClient(new Uri(_docdburi), _docdbkey);
                GetOrCreateDatabaseAsync(databaseId).Wait();
                GetOrCreateCollectionAsync(_database.SelfLink, collectionId).Wait();
            }
            catch (Exception err)
            {
                throw new Exception(Errors.ERR_DBASE_DOCUMENTDB_CONN, err);
            }
        }

        private async Task<Database> GetOrCreateDatabaseAsync(string id)
        {
            _database = _client.CreateDatabaseQuery()
                .Where(db => db.Id == id).ToArray().FirstOrDefault();
            if (_database != null) return _database;
            _database = await _client.CreateDatabaseAsync(new Database { Id = id });
            return _database;
        }

        private async Task<DocumentCollection> GetOrCreateCollectionAsync(string dbLink, string id)
        {
            _collection = _client.CreateDocumentCollectionQuery(dbLink)
                .Where(c => c.Id == id).ToArray().FirstOrDefault();
            if (_collection != null) return _collection;
            _collection = await _client.CreateDocumentCollectionAsync(
                dbLink, new DocumentCollection { Id = id });
            return _collection;
        }

        public List<T> SelectByQuery<T>(string query)
        {
            var modelList = _client.CreateDocumentQuery<T>(_collection.SelfLink, query);
            return modelList.ToList().Select(item => (T)item).ToList();
        }
    }
}
```

现在你有了处理 `DocumentDb` 数据访问的类，接下来只需定义一个你想保存和恢复为 JSON 文档的类。对于参考数据，我们将定义一个名为 `Entity` 的类。

**注意：** `Entity` 类定义了一个 `id` 属性，该属性初始化为一个格式化为字符串的 GUID。`id` 字段使你能够从 `DocumentDb` 中查询对象的特定实例。此外，该类还定义了一个 `cachettl`（缓存生存时间）字段，该字段与 `Redis` 缓存结合使用，用于定义对象在被自动移除之前保持在缓存中的时间。

```csharp
public class Entity
{
    public Entity()
    {
        id = Guid.NewGuid().ToString();
        cachettl = 1;
    }

    [JsonProperty(PropertyName = "id")]
    public string id { get; set; }
    public int cachettl { get; set; }
    public string domain { get; set; }
    public string code { get; set; }
    public string codevalue { get; set; }
    public string link { get; set; }
    public SEQUENCETYPE sequence { get; set; }
    public List<Attribute> attributes { get; set; }
}

public class Attribute
{
    public Attribute()
    {
        key = string.Empty;
        val = string.Empty;
    }

    public Attribute(string _key, string _val)
    {
        key = _key;
        val = _val;
    }

    public string key { get; set; }
    public string val { get; set; }
}
```

现在你有了数据访问类 `DocDb` 和模型 `Entity`，假设你有一个参考数据的 `DocumentDb` 集合，就可以从参考集合数据库中查询州的实体列表：

```csharp
// 连接到 documentdb
var dac = new DocDb();
dac.Connect("MyDocumentDb", "RefCollection");

// 初始化查询，选择
// 美国各州的 50 个参考实体
var query = "SELECT * FROM Entity e where e.domain=—States—";

// 从参考存储中检索州的列表
var states = dac.SelectByQuery<Entity>(query);
foreach (Entity state in states)
{
    // 在这里执行出色的操作
}
```

### Redis 缓存

`Microsoft Azure Redis` 缓存基于流行的开源 `Redis` 缓存。`Microsoft Azure Redis` 缓存提供了一种内存缓存服务，可通过其 `ReST API` 或客户端 SDK 访问（参见图 4-12）。

![A978-1-4842-1275-2_4_Fig12_HTML.jpg](img/A978-1-4842-1275-2_4_Fig12_HTML.jpg)

**图 4-12.** 预配 `Microsoft Azure Redis` 缓存

若要在 `.NET` 中使用 `Azure Redis` 缓存，需通过 `Visual Studio` 中的 `NuGet` 引用 `StackExchange.Redis` 客户端库（参见图 4-13）。

![A978-1-4842-1275-2_4_Fig13_HTML.jpg](img/A978-1-4842-1275-2_4_Fig13_HTML.jpg)

**图 4-13.** 安装 `StackExchange.Redis` NuGet 包

在 Azure 中创建 Redis 缓存实例后，可以检索连接信息，该信息由 URI 和安全密钥组成。这些值共同构成连接字符串：

```csharp
string redisConn = "[your-account].redis.cache.windows.net,ssl=true,password=[your-key]";
```

应用程序使用 Redis 将对象模型的序列化实例存储在内存中，以提高访问速度并避免磁盘 I/O。由于我们以 JSON 为标准，因此放入缓存的对象首先被序列化为 JSON 格式，然后进行存储。当检索时，它们会从 JSON 反序列化为内存中的对象。缓存中的每个对象都使用唯一 id 进行引用。建议在对象模型中包含唯一 id。

**注意：** 本书中的示例引用 `Newtonsoft.Json` NuGet 包进行 JSON 的序列化和反序列化。

以下是一个使用 Redis 客户端 SDK 从参考数据存储中查找实体并缓存结果的示例：

```csharp
using StackExchange.Redis;
using Newtonsoft.Json;

// 连接到 documentdb
var dac = new DocDb();
dac.Connect("MyDocumentDb", "RefCollection");

// 初始化查询，获取
// 美国的参考实体
var query = "SELECT * FROM Entity e where e.code=—US—";

// 从参考存储中检索美国的国家实体
var countries = dac.SelectByQuery<Entity>(query);

// 连接到 redis 缓存
ConnectionMultiplexer redisConnection = ConnectionMultiplexer.Connect(redisConn);
IDatabase redisCache = redisConnection.GetDatabase();

// 将对象序列化为 JSON
var json = JsonConvert.SerializeObject(countries[0]);

// 将对象缓存，并传入唯一 id、json 字符串和生存时间
redisCache.StringSet(countries[0].id, json, TimeSpan.FromMinutes(countries[0].cachettl));
```

在缓存生存时间期内，如果另一个操作想要检查缓存中特定的实体，应用程序可以使用 Redis 缓存的 `StringGet()` 方法执行该操作。如果未找到对象，该方法将返回 `null`。

```csharp
// 通过 id 在缓存中查找参考实体
Entity getFromCache(string id)
{
    var json = cache.StringGet(id);
    var entity = JsonConvert.Deserialize<Entity>(json);
    return entity;
}
```

## 服务总线

`Service Bus` 提供了多种技术来实现面向消息的模式和应用程序集成。使用 `Service Bus` 的第一步是定义一个命名空间。在一个命名空间内，你可以创建四种通信机制的一个或多个实例：

*   **队列**: 提供单向通信，充当发送方和接收方之间的消息代理。

*   **主题**: 提供与多个订阅者的单向通信；订阅者可以使用筛选器来限定主题。

*   **中继**: 以直通模式提供双向通信；不存储消息。

*   **事件中心**: 以大规模、低延迟和高可靠性的方式提供高容量遥测数据入口。

每个队列、主题、中继和事件中心都有一个名称，该名称与命名空间结合会创建一个唯一的终结点标识符。你可以使用 `ReST` API 或客户端 SDK 对队列、主题、中继和事件中心进行编程。使用这些 `Service Bus` 通信机制的应用程序无需托管在 Azure 中；它们可以在任何地方运行。

每个 `Service Bus` 终结点都使用共享访问策略进行保护。对于 `Service Bus` 终结点，共享访问策略密钥作为 `ReST` 调用的一部分发送。共享访问策略密钥指定了该终结点的权限级别。你可以为密钥指定三种权限：

*   你可以在 Azure 门户上通过选择命名空间的“配置”选项卡来访问共享访问策略配置设置（见图 4-14）。

    ![A978-1-4842-1275-2_4_Fig14_HTML.jpg](img/A978-1-4842-1275-2_4_Fig14_HTML.jpg)

    图 4-14. 共享访问策略定义

*   **发送**: 应用程序可以将消息发送到终结点。

*   **侦听**: 应用程序可以侦听终结点（即接收消息）。

*   **管理**: 应用程序可以发送、侦听和管理终结点。

使用共享访问策略配置界面，你可以创建具有允许 `Send`、`Listen` 或 `Manage` 功能权限的命名策略。配置共享访问策略后，你可以从 Azure 门户获取完整的 `Service Bus` 连接字符串信息。要查看 `Service Bus` 的连接信息，请单击 Azure 门户底部命令栏上的“连接信息”按钮（见图 4-15）。

![A978-1-4842-1275-2_4_Fig15_HTML.jpg](img/A978-1-4842-1275-2_4_Fig15_HTML.jpg)

图 4-15. 连接信息

将显示“访问连接信息”界面（见图 4-16）。你可以从此对话框中复制连接字符串，并在你的应用程序和服务中使用它们。

![A978-1-4842-1275-2_4_Fig16_HTML.jpg](img/A978-1-4842-1275-2_4_Fig16_HTML.jpg)

图 4-16. 服务总线连接信息

### 队列

从 .NET 使用 `Service Bus` 需要将终结点连接字符串置于解决方案的设置文件的配置部分中。使用 Azure 云服务时，可以将连接字符串存储在 Azure 服务配置文件（`.CSCFG` 文件）中。对于网站或虚拟机，你可以使用 `app.config` 或 `web.config` 文件存储连接字符串。

```xml
<appSettings>

<add key="Microsoft.ServiceBus.ConnectionString" value="Endpoint=sb://[your-namespace].servicebus.windows.net;SharedAccessKeyName=Send;SharedAccessKey=[your secret]" />

</appSettings>
```

为了编写使用 `Service Bus` 的代码，你需要添加对 `Service Bus Client SDK` 的引用（见图 4-17）。

![A978-1-4842-1275-2_4_Fig17_HTML.jpg](img/A978-1-4842-1275-2_4_Fig17_HTML.jpg)

图 4-17. 安装 Service Bus NuGet 包

要向队列发送消息，请遵循以下步骤：

1.  将要发送的消息定义为一个类。

2.  创建一个封装了连接、读取和写入消息的类。

3.  编写使用这些类将消息发送到队列的代码。

以下示例演示了上述过程：

```
using Microsoft.ServiceBus;
using Microsoft.ServiceBus.Messaging;
using Newtonsoft.Json;

namespace LooksFamiliar.Microservice.Store
{
    // 表示要发送消息的实体类
    public class Message
    {
        [JsonProperty(PropertyName = "id")]
        public string id { get; set; }
        public int cachettl { get; set; }
        public string sender { get; set; }
        public DateTime timestamp { get; set; }
        public string body { get; set; }
    }

    // 封装 Service Bus 队列的类
    public class Queue
    {
        private static QueueClient _queueClient;

        public void Connect(string queueName)
        {
            // 连接到队列
            var namespaceManager = NamespaceManager.Create();
            var queueDesc = namespaceManager.GetQueue(queueName);
            _queueClient = QueueClient.Create(queueDesc.Path);
        }

        public string Read()
        {
            string messageBody = null;
            BrokeredMessage brokeredMessage = null;
            brokeredMessage = _queueClient.Receive(TimeSpan.FromSeconds(5));
            if (brokeredMessage == null) return null;
            messageBody = brokeredMessage.GetBody<string>();
            brokeredMessage.Complete();
            return messageBody;
        }

        public void Write(string message)
        {
            var brokeredMessage = new BrokeredMessage(message)
            {
               MessageId = Guid.NewGuid().ToString()
            };
            _queueClient.Send(brokeredMessage);
        }
    }

    // 将消息排入队列的类
    public class Log
    {
         public void Message(string sender, string body)
         {
             var queue = new Queue();
             // 连接到一个名为 —log— 的队列
             queue.Connect("log");
             // 创建一个消息并反序列化为 json
             var message = new Message
             {
                 id = Guid.NewGuid().ToString(),
                 cachettl = 5,
                 sender = sender,
                 timestamp = DateTime.Now,
                 body = body
             };
             var json = JsonConvert.SerializeObject(message);
             // 发送消息
             queue.Write(json);
         }
    }
}
```

## API 管理

API 管理提供 API 网关服务，例如创建 API 代理、配置 SSL 和身份验证、开发人员订阅密钥管理、策略注入（如速率限制或从 JSON 到 XML 或从 XML 到 JSON 的消息转换）以及性能和健康分析。

其基本概念是，将你的 API 置于管理之下，这样客户端就不会直接调用你的 API。传入的调用首先到达 API 代理，应用策略，然后调用被转发。当调用返回到 API 代理时，它会应用任何传出策略，并将输出返回给调用者。

API 调用中必须包含一个开发者密钥，才能使调用通过并到达实际的 API。这意味着任何想要调用你的 API 的人都必须先在开发者门户上注册，并请求订阅该 API。一旦他们获得批准，就会收到一个密钥。开发者密钥是该服务能够收集统计信息（谁在调用、调用频率以及这些调用获得的性能）的关键元素。

一旦你使用 Azure 门户创建了一个 API 管理实例，就会同时提供一个管理员仪表板和一个开发者门户（参见图 4-18 和图 4-19）。管理员仪表板提供了定义 API 产品和开发者组以及访问分析报告所需的工具。一旦开发者在开发者门户上注册，他或她将能够访问 API 文档和用于访问示例代码、进行测试调用以及检查返回消息的控制台。

![A978-1-4842-1275-2_4_Fig19_HTML.jpg](img/A978-1-4842-1275-2_4_Fig19_HTML.jpg)

图 4-19. API 管理开发者门户

![A978-1-4842-1275-2_4_Fig18_HTML.jpg](img/A978-1-4842-1275-2_4_Fig18_HTML.jpg)

图 4-18. API 管理管理员仪表板

### API 代理

使用管理员仪表板，你可以通过提供你正在注册的服务的位置和一个新的后缀来定义 API 代理，该后缀将附加到 API 管理实例 URL 之后。例如，假设你的参考数据 API 的端点托管在 `https://refmpublic.azurewebsites.net/ref`。

在一个名为 `myapi` 的 API 管理实例中配置后，新的基础 URL 将是 `https://myapi.azure-api.net/`。

然后你定义一个后缀，附加到基础 URL 的末尾。一个最佳实践是使用这个代理命名功能为你的 API 添加版本控制。

`https://myapi.azure-api.net/v1/ref`

你还可以提供一个友好名称和描述，为 API 生成文档（参见图 4-20）。

![A978-1-4842-1275-2_4_Fig20_HTML.jpg](img/A978-1-4842-1275-2_4_Fig20_HTML.jpg)

图 4-20. API 代理定义

接下来，定义底层 API 暴露的 ReST 操作，为每个调用及其参数添加文档（参见图 4-21 和图 4-22）。

![A978-1-4842-1275-2_4_Fig22_HTML.jpg](img/A978-1-4842-1275-2_4_Fig22_HTML.jpg)

图 4-22. RefM 按域获取实体的 API 操作详情

![A978-1-4842-1275-2_4_Fig21_HTML.jpg](img/A978-1-4842-1275-2_4_Fig21_HTML.jpg)

图 4-21. RefM API 操作

### API 订阅

开发者首次访问开发者门户时，会看到一个登录屏幕。可以使用用户名/密码、Azure Active Directory 凭据，或者 Microsoft、Facebook、Twitter 或 Google 账户进行开发者门户的身份验证（参见图 4-23）。

![A978-1-4842-1275-2_4_Fig23_HTML.jpg](img/A978-1-4842-1275-2_4_Fig23_HTML.jpg)

图 4-23. API 开发者门户身份验证

一旦通过身份验证，开发者将通过 API 产品请求访问 API。API 产品是具有特定开发者组访问权限的 API 集合，该访问权限由管理员定义（参见图 4-24）。

![A978-1-4842-1275-2_4_Fig24_HTML.jpg](img/A978-1-4842-1275-2_4_Fig24_HTML.jpg)

图 4-24. API 产品

在开发者成功订阅 API 产品后，他们的开发者密钥将被生成，并可在开发者门户的个人资料页面上访问（参见图 4-25）。

![A978-1-4842-1275-2_4_Fig25_HTML.jpg](img/A978-1-4842-1275-2_4_Fig25_HTML.jpg)

图 4-25. 用于访问开发者密钥的开发者个人资料页面

开发者可以访问开发者门户的 API 页面以访问 API 控制台。每个 API 都有一个生成的控制台页面，该页面显示通过管理员仪表板创建的文档、服务端点的位置和参数格式、多种语言的代码示例，以及调用 API 的功能（参见图 4-26）。

![A978-1-4842-1275-2_4_Fig26_HTML.jpg](img/A978-1-4842-1275-2_4_Fig26_HTML.jpg)

图 4-26. API 控制台

如果开发者点击“试用”按钮，他们将看到一页面，可以在其中输入 API 所需的任何参数，然后发送请求。返回时，他们将看到响应代码、响应时间以及返回的消息，通常是 XML 或 JSON（参见图 4-27）。

![A978-1-4842-1275-2_4_Fig27_HTML.jpg](img/A978-1-4842-1275-2_4_Fig27_HTML.jpg)

图 4-27. API 控制台试用结果

### 策略注入

策略允许你在产品、API 和操作级别设置传入和传出规则。API 管理提供了一个内置的策略注入库，涵盖跨域调用、身份验证、JSON 和 XML 转换、速率限制、使用配额、URL 重写等等。策略定义编辑器允许你将策略注入到配置文件中，将其指定为输入或输出规则（参见图 4-28）。

![A978-1-4842-1275-2_4_Fig28_HTML.jpg](img/A978-1-4842-1275-2_4_Fig28_HTML.jpg)

图 4-28. 策略注入

## 容器

容器是部署和执行代码的环境。在 Azure 中，有几种部署和执行代码的选择。决定使用哪种通常由为实现而选择的技术栈以及安全配置考虑因素驱动。

如果你正在利用 Windows Communication Foundation (WCF) 创建 SOAP 或 ReST API，或者创建监听服务总线队列的工作者角色，你将使用 Azure 云服务容器进行部署。如果你正在使用 ASP.NET Web API，你将使用 Azure 应用服务。

## 云服务与应用服务

关于云服务和 ASP.NET Web API 的开发有大量的文档，所以我不会在这里详述这些细节。相反，让我们专注于这些容器的配置方面。云服务和应用服务都允许你配置弹性。

图 4-29 展示了为与服务总线队列关联的云服务工作角色设置弹性规则的示例。最小实例数设置为 2，最大实例数设置为 5。启动另一个实例的规则基于队列中的消息数。

![A978-1-4842-1275-2_4_Fig29_HTML.jpg](img/A978-1-4842-1275-2_4_Fig29_HTML.jpg)

图 4-29. 工作者角色弹性配置

在图 4-30 中，应用服务弹性设置基于 CPU，并且工作日、工作夜间和周末有不同的设置。

![A978-1-4842-1275-2_4_Fig30_HTML.jpg](img/A978-1-4842-1275-2_4_Fig30_HTML.jpg)

图 4-30. 应用服务弹性配置