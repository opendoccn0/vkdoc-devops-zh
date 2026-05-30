# Persist

`Persist`类暴露了与`Dbase`相同的接口，但结合了`Dbase`和`Cache`的功能，以提供优化的存储操作。

为了简单说明优化逻辑的工作原理，以下是在之前的 Customer 示例中同时使用`Dbase`和`Cache`的写法：

```csharp
void InsertCustomer(string docdburi, string docdbkey, string redisuri, Customer customer)
{
    // create and connect to the database and the cache
    IDbase dbase = new Dbase(docdburi, docdbkey);
    ICache cache = new Cache(redisuri);
    dbase.Connect("MyDatabase", "MyCollection");
    cache.Connect();

    // store the customer in the database
    dbase.Insert<Customer>(customer);

    // store the customer in the cache
    var json = ModelManager.ModelToJson<Customer>(customer);
    cache.Insert(customer.id, json, customer.cachettl);
}

Customer SelectCustomer(string docdburi, string docdbkey, string redisuri, string id)
{
    // create and connect to the database and the cache
    IDbase dbase = new Dbase(docdburi, docdbkey);
    ICache cache = new Cache(redisuri);
    dbase.Connect("MyDatabase", "MyCollection");
    cache.Connect();

    // lookup the customer in the cache
    var json = cache.Select(id);
    return json == null ? dbase.SelectById<Customer>(id) :
         ModelManager.JsonToModel<Customer>(json);
}
```

使用`Persist`类重写后的示例代码如下：

```csharp
void InsertCustomer(string docdburi, string docdbkey, string redisuri, Customer customer)
{
    IPersist persist = new Persist(new Dbase(docdburi, docdbkey), new Cache(redisuri));
    persist.Connect("MyDatabase", "MyCollection");
    persist.Insert(customer);
}

Customer SelectCustomer(string docdburi, string docdbkey, string redisuri, string id)
{
    IPersist persist = new Persist(new Dbase(docdburi, docdbkey), new Cache(redisuri));
    persist.Connect("MyDatabase", "MyCollection");
    return persist.SelectById<Customer>(id);
}
```

`Persist`类演示了依赖注入的使用，通过接口将`Persist`类与`Dbase`和`Cache`的实现解耦。任何实现了`IDbase`和`ICache`接口的类实例都在构造函数调用时传入。

```csharp
IPersist persist = new Persist(new Dbase(docdburi, docdbkey), new Cache(redisuri));
```

这种在类与其依赖之间建立松散耦合的技术，允许您轻松引入`Dbase`和`Cache`的新实现，而不会破坏现有代码。这在开发过程中尤其有用，因为您可能在拥有具体实现之前就拥有这些类的模拟版本。它还提供了一条路径，使您能够在不影响使用这些接口的类的情况下，逐步演化系统的功能。

**注意**：要查看`Store`类和接口，请参考位于`microservices\common\store\store.sln`的 Store 解决方案。

---

## ConfigM - 配置与发现

为了在应用程序和微服务之间提供松散耦合，需要有一种机制能够在运行时动态确定服务的位置。`ConfigM`是一个提供配置和微服务动态发现功能的微服务。使用`ConfigM`的应用程序或微服务可以动态查找有关微服务的信息，并利用这些信息构建调用。这在微服务从开发到测试、再到预发布和生产环境的部署管道中非常有用。这些数据可以由`ConfigM`微服务管理，并由任何想要调用其他服务的服务或应用程序在运行时动态检索。

### ConfigM 模型

`ConfigM`数据模型称为`Manifest`，定义了一个可扩展的结构，允许每个注册的微服务存储名称、描述、版本号和最后修改日期，以及任意数量的配置项（见图 6-3）。

![A978-1-4842-1275-2_6_Fig3_HTML.jpg](img/A978-1-4842-1275-2_6_Fig3_HTML.jpg)

图 6-3. ConfigM 模型清单

配置项集合是一个名称-值对列表。利用这个集合，您可以存储服务客户端可能需要的所有配置信息。如果需要更新配置数据，`ConfigM`管理 API 提供了一个端点来更新清单（见图 6-3）。

**注意**：`ConfigM`模型解决方案位于：`microservices\config\models\ConfigModels.sln`。

### ConfigM 接口

`ConfigM`提供了两个接口，一个定义公共接口，另一个定义管理接口。这些接口最终用于定义将通过 HTTP 暴露的 API。两个接口都引用同一个`ConfigM`模型包，该包定义了`ConfigM`清单模型。公共接口定义了按 ID 获取清单和按名称获取清单的方法。

```csharp
using LooksFamiliar.Microservices.Config.Models;

namespace LooksFamiliar.Microservices.Config.Public.Interface
{
    public interface IConfig
    {
        Manifest GetById(string id);
        Manifest GetByName(string name);
    }
}
```

管理接口定义了创建、更新、删除和从仓库获取所有清单的方法。

```csharp
using LooksFamiliar.Microservices.Config.Models;

namespace LooksFamiliar.Microservices.Config.Admin.Interface
{
    public interface IConfigAdmin
    {
        Manifests GetAll();
        Manifest Create(Manifest model);
        Manifest Update(Manifest model);
        void Delete(string id);
    }
}
```

**注意**：`ConfigM`公共和管理接口解决方案位于：`microservices\config\public\interface`和`microservices\config\admin\interface`。

### ConfigM 服务

`ConfigM`服务是`ConfigM`接口的实现。微服务的核心工作在此处完成。如果有任何业务规则、计算或与其他服务的集成需要支持，都在这里实现。在`ConfigM`的情况下，规则相当简单：在适当的情况下，检查模型在提交前是否有效，如果出现问题则返回异常。

以下代码示例展示了如何在运行时使用`ConfigM`服务查找`ProfileM`公共 API 的位置。示例的其余部分使用该信息向`ProfileM`微服务发出 REST 调用，以获取马萨诸塞州的员工列表。

```csharp
// 实例化 ConfigM 服务
ConfigM configM = new ConfigM(docdburi, docdbkey, redisuri);

// 查找 ProfileM 微服务的清单
var manifest = configM.GetByName("ProfileM");

// 从清单中获取公共 API 的位置并创建 URI
var uri = new Uri(manifest.lineitems[LineitemsKey.PublicAPI] + "/users/state/MA");

// 调用 API 获取马萨诸塞州所有员工的用户档案
var json = Rest.Get(uri);

// 转换 JSON
UserProfiles userProfiles = ModelManager.JsonToModel<UserProfiles>(json);
```

**注意**：`ConfigM`公共和管理服务解决方案位于：`microservices\config\public\service`和`microservices\config\admin\service`。

### ConfigM API

多年来，微软平台上出现了许多用于实现服务的技术栈，例如 `ASMX`、`WCF` 和 `Web API` 等。Azure API Apps 是最新的选项，目前处于预览阶段。它们基于 `ASP.NET Web API` 构建，并引入了定义、实现和部署 API 的新颖方式。在参考实现中，我已将所有 API 解决方案标准化为 `ASP.NET Web API`。

**注意：** 要了解 Azure API Apps，请访问 [`bit.ly/1i2utKY`](http://bit.ly/1i2utKY)。关于 `ASP.Net Web API` 的入门介绍，请参阅 [`bit.ly/1qLbqSx`](http://bit.ly/1qLbqSx)。

为了定义 `ConfigM` 公共 API，我们在 `ASP.NET Web API` 项目中添加了一个控制器类。引用了 `ConfigPublicService` NuGet 包。引用此 NuGet 包会自动引入该库所依赖的所有 NuGet 包。构造函数实例化 `ConfigM` 的 `Service` 类，并使用 .NET 的 `AppSettings` 类检索 `DocumentDb` 和 `Redis Cache` 的连接字符串信息。

部署到 Azure 时，网站具有一项功能，可以将键值字符串对存储为配置信息的一部分（参见图 6-4）。Azure 会为您检索这些值，并在运行时通过 `AppSettings` 使其可用。从安全角度来看，这是一个很好的优势，因为敏感信息永远不会以明文形式出现在 `web.config` 文件中。这些设置由第 5 章中介绍的部署脚本自动应用。

![A978-1-4842-1275-2_6_Fig4_HTML.jpg](img/A978-1-4842-1275-2_6_Fig4_HTML.jpg)

**图 6-4.** 存储在 Azure 中的连接字符串

```csharp
using System.Web.Http;
using LooksFamiliar.Microservices.Config.Models;
using LooksFamiliar.Microservices.Config.Public.Interface;
using LooksFamiliar.Microservices.Config.Public.Service;

namespace ConfigAPI.Controllers
{
    public class ConfigMController : ApiController
    {
        private readonly IConfig _configM;

        public ConfigMController()
        {
            // 本地运行时从 Web.Config 读取配置，
            // 运行时则从 Azure 门户读取
            var docdburi = ConfigurationManager.AppSettings["docdburi"];
            var docdbkey = ConfigurationManager.AppSettings["docdbkey"];
            var redisuri = ConfigurationManager.AppSettings["redisuri"];
            this._configM = new ConfigM(docdburi, docdbkey, redisuri);
        }
    }
}
```

更新 `ConfigMController` 类以定义 `ReST` 端点路由，然后将这些路由映射到 `ConfigM` 的 `Service` 类中的对应方法。公共 API 路由定义在图 6-5 中。

![A978-1-4842-1275-2_6_Fig5_HTML.jpg](img/A978-1-4842-1275-2_6_Fig5_HTML.jpg)

**图 6-5.** ConfigM 公共 API 路由

这些路由的实现如下：

```csharp
[Route("config/manifests/id/{id}")]
[HttpGet]
public Manifest GetById(string id)
{
    return _configM.GetById(id);
}

[Route("config/manifests/name/{name}")]
[HttpGet]
public Manifest GetByName(string name)
{
    return _configM.GetByName(name);
}
```

与公共 API 类似，`ConfigM` 管理 API 的实现在解决方案中添加一个控制器类，并引用 `ConfigAdminService` 包。

更新 `ConfigMController` 类以定义 `ReST` 端点路由，然后将这些路由映射到 `ConfigM` 的 `Service` 类中的对应方法。

```csharp
using System.Web.Http;
using LooksFamiliar.Microservices.Config.Admin.Interface;
using LooksFamiliar.Microservices.Config.Admin.Service;
using LooksFamiliar.Microservices.Config.Models;

namespace ConfigAdminAPI.Controllers
{
    public class ConfigMController()
    {
        // 本地运行时从 Web.Config 读取配置，
        // 运行时则从 Azure 门户读取
        var docdburi = ConfigurationManager.AppSettings["docdburi"];
        var docdbkey = ConfigurationManager.AppSettings["docdbkey"];
        var redisuri = ConfigurationManager.AppSettings["redisuri"];
        this._configM = new ConfigM(docdburi, docdbkey, redisuri);
    }
}
```

管理 API 端点列在图 6-6 中。

![A978-1-4842-1275-2_6_Fig6_HTML.jpg](img/A978-1-4842-1275-2_6_Fig6_HTML.jpg)

**图 6-6.** ConfigM 管理 API 路由

端点的实现如下：

```
[Route("config/manifests")]
[HttpPost]
public Manifest Create([FromBody] Manifest manifest)
{
    return _configM.Create(manifest);
}

[Route("config/manifests")]
[HttpPut]
public Manifest Update([FromBody] Manifest manifests)
{
    return _configM.Update(manifests);
}

[Route("config/manifests")]
[HttpGet]
public Manifests GetAll()
{
    return _configM.GetAll();
}

[Route("config/manifests/id/{id}")]
[HttpGet]
public Manifests GetAll(string id)
{
    return _configM.GetAll(id);
}

[Route("config/models/id/{id}")]
[HttpDelete]
public void Delete(string id)
{
    _configM.Delete(id);
}
```

需要注意的一点是，这个实现层非常薄。这段代码有两个目的：将 `ReST` 端点映射到服务类的适当调用，并为运行微服务提供与基于云的容器的连接。

这样一来，当引入其他协议或技术栈时，就具有了极大的灵活性。如果将来您决定迁移到另一个技术栈，例如 API Apps 或 Service Fabric，或者提供 `WCF` 实现，或者选择其他容器机制，那么完成迁移的工作量已经被最小化了。

**注意：** `ConfigM` 公共和管理 API 解决方案位于以下位置：

`microservices\config\public\api`

`microservices\config\admin\api`

### ConfigM SDK

一旦 API 部署完毕，就可以宣告任务完成了。任何知道如何构建 `ReST` 调用并能访问你 API 的开发人员都可以完成这项工作。

或者，你也可以开发一个 SDK，创造类似于实例化类并调用方法的开发体验。请明白，一旦走上这条路，你就要对这些代码负责：你需要使其与 API 保持同步，并让 SDK 的用户了解新版本的发布。这种责任会因为你选择支持的编程语言和平台的数量而进一步放大。好处是你为采用你的 API 创建了一个易于使用的程序包。

参考实现 SDK 是为 .NET C# 客户端构建的，既可以在桌面应用中使用，也可以在 ASP.NET 服务器端代码中使用。

`ConfigM` 公共 SDK 引用了与 `ConfigM` 公共服务相同的 `IConfig` 接口，这使得服务器解决方案中的 `ConfigM` 类和 SDK 解决方案中的 `ConfigM` 类能够保持同步。

```csharp
using System;
using LooksFamiliar.Microservices.Config.Models;
using LooksFamiliar.Microservices.Common.Wire;
using LooksFamiliar.Microservices.Config.Public.Interface;

namespace LooksFamiliar.Microservices.Config.Public.SDK
{
    public class ConfigM : IConfig
    ...
}
```

`ConfigM` `SDK` 类还公开了两个公共字符串属性：`DevKey` 和 `ApiUrl`。

```csharp
public string DevKey { get; set; }
public string ApiUrl { get; set; }
```

`ApiUrl` 是必需属性，如果未设置，`ConfigM` 类将抛出异常。使用此属性设置微服务的基本 URL。基本 URL 是地址中不包含路由的部分。例如，

`http://api.myapi.com/config`

是基本 URL，而

`/manifests/id/12345`

是路由。

以下代码是使用 `ConfigM` SDK 查找客户微服务清单的示例。获取清单后，可以动态构建并调用对客户微服务的调用。

```csharp
// 创建 ConfigM SDK 类
ConfigM configM = new ConfigM();

// 设置 API 基础 Url
configM.ApiUrl = "http://api.myapi.com/config";

// 调用 API 按名称获取清单
Manifest customerManifest = configM.GetByName("CustomerM");

// 使用清单构建对客户 API 的调用
var approot = customerManifest.lineitems[ LineitemsKey.PublicAPI ];
var  approute = approot + "/id/12345";
var uri = new Uri(approute);

// 调用 API
var json = Rest.Get(uri);

// 从 JSON 负载实例化客户
var customer = ModelManager.JsonToModel<Customer>(json);
```

`DevKey` 是一个可选属性。如果你使用 Azure API 管理来访问微服务的 API 代理，你将获得一个开发者密钥。你可以使用此属性向 SDK 提供开发者密钥。

`ConfigM` 管理 SDK 的实现与公共 SDK 完全相同，只是它基于 `ConfigM` 管理接口。

**注意**

`ConfigM` 公共和管理 SDK 解决方案位于：

`microservices\config\public\sdk`

`microservices\config\admin\sdk`

### ConfigM 管理控制台

可配置性是我们定义微服务时确定的关键要素之一。在第 2 章中，可配置性被定义如下：

> ……为了可重用并能满足选择使用其能力的每个系统的需求，微服务必须提供一种方式，使其能够根据使用场景进行适当调整。

你可以在整个 Azure 平台中看到此类示例。每个 Azure 服务都有一个配套的仪表板，提供基于 Web 的监控和配置用户界面，以及用于可编程性和管理的配套 `ReST` API。

为了演示如何为微服务创建仪表板，这里提供了一个 `ConfigM` 管理控制台。`ConfigM` 管理控制台是一个 WPF 应用程序，它使用 `ConfigM` 管理 SDK 对 `ConfigM` 清单执行管理操作。在参考实现的上下文中，这些清单用于在运行时查找微服务的位置。

该应用提供数据库中所有清单的列表，并能够创建新清单以及更新现有清单。属性是可配置的，允许你添加、修改或删除应用程序在运行时用于动态发现和调用微服务的信息（见图 6-7）。

![A978-1-4842-1275-2_6_Fig7_HTML.jpg](img/A978-1-4842-1275-2_6_Fig7_HTML.jpg)

**图 6-7. ConfigM 管理控制台**

**注意**

`ConfigM` 管理控制台的解决方案位于 `Microservices\Config\ConfigMConsole`。

### 总结

在本章中，介绍了 Home Biomedical 参考实现及其架构，以及定义提供横切和业务服务的微服务的方法。记录了最小可行产品 (MVP) 史诗，以及实现 MVP 所需的最小需求集和 Azure 服务。你回顾了 `ConfigM` 微服务的实现，并将其作为自定义微服务的模式。在下一章中，你将重点介绍参考实现的物联网方面，这些方面利用事件中心、流分析、SQL 数据库、云服务和 Web API 来提供遥测数据摄取、转换和数据可视化。
```