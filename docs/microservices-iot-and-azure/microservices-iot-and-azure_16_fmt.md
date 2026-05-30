# 8. `Service Fabric`

现在你已了解，`Azure`是一个从底层开始基于微服务架构构建的平台。你已经审视了现代云原生应用从单体架构到微服务的演进过程。你学会了什么是微服务，并了解了`Azure`如何提供一系列丰富的托管服务（如`SQL Database`、`DocumentDb`、`Service Bus`等），以便你构建软件即服务解决方案。你还学会了`Azure`如何允许你定义应用容器，这些容器提供弹性伸缩和容错能力，并通过自动化完全管理。你学习了`Azure`核心所采用的模式，以及如何利用该模式来交付现代软件。

2015 年春季，在一年一度的`//build`大会上，`Microsoft`发布了`Service Fabric`。`Service Fabric`是`Microsoft`用于构建、部署和管理其自身一级云服务（如`SQL Database`、`DocumentDb`、`Bing Cortana`、`Halo Online`、`Skype for Business`、`In Tune`、`Event Hubs`等）的基础服务、运行时和基础设施的公开版本。

此次`Service Fabric`的早期预览版面向的是必须提供最具可扩展性和容错性解决方案的初创公司和`ISV`。它引入了一些新的术语和概念，以及用于构建、部署和维护有状态与无状态微服务的编程模型和相关工具。本章将基于`Developer Preview`提供`Service Fabric`入门指南，并附带一个使用参考实现中的`RefM Microservice`的示例。

## 概念

`Service Fabric`是一个分布式系统平台，它为创建由传统单体应用或微服务组成的、可扩展、高可用、一致、可靠且易于管理的解决方案，提供了丰富的内置能力。它通过为超大规模、分区、滚动升级与回滚、健康监控、负载均衡、复制和故障转移提供平台服务，解决开发和运维人员在支持复杂、关键任务应用时所面临的一些最棘手的问题。它让你能够专注于解决方案的设计与实现，而由`Service Fabric`提供运行时管理。

`Service Fabric`提供了一种模型，通过该模型，你可以将一组相关微服务的代码及其配置清单打包成`应用程序包`。这些`应用程序包`会被部署并在`Service Fabric 集群`中激活。集群由几台到数千台`VM`组成。你可以在集群中的每台`VM`上部署多个应用程序包。通过这种方式，你可以通过提高服务密度（即微服务可并发运行的实例数）来最大化云资源的投资回报。`Service Fabric`将首先在`Windows`上获得支持，`Linux`支持稍后推出。它可以部署到`Azure`、本地服务器或虚拟机，也可以托管在第三方环境中。（见图 8-1）

![A978-1-4842-1275-2_8_Fig1_HTML.jpg](img/A978-1-4842-1275-2_8_Fig1_HTML.jpg)

图 8-1. `Service Fabric` 概念

`Service Fabric`定义了两种编程模型：`Reliable Service`和`Reliable Actor`。这两种模型都允许你创建无状态和有状态的微服务。无状态微服务不维护单次请求/响应交互之外的状态，通常利用消息队列和内存缓存来降低延迟并提升性能。有状态微服务则维护请求/响应交互之外的状态，它们将逻辑和数据保持接近，从而消除了对队列和缓存的需求。

## 平台架构

`Service Fabric`提供了一整套生命周期管理服务，负责集群配置、包部署、健康监控、管理升级与回滚等众多功能（见图 8-2）。

*   **传输**：`传输服务`为所有`Service Fabric`服务组件之间提供快速可靠的消息传递。

*   **联邦**：`联邦服务`管理集群中节点之间的协调。集群是一个由网络连接的`VM`或物理机器集合，应用程序包部署于其上。节点是集群中一个可寻址单元，具有放置属性和唯一 ID 等特征，并且可以加入和离开集群。`联邦服务`能够判断机器、`VM`或服务是否发生故障，并提供自动重启、重新配置和重新部署能力。

*   **可靠性**：`可靠性服务`为你的微服务提供跨集群节点的可靠复制状态存储、故障转移和放置能力。

*   **激活**：`激活服务`使你能够将应用程序包逻辑地分布在多个节点和分区上，并在集群环境中运行多个实例、不同配置和不同版本。

*   **管理**：`管理服务`提供完整的生命周期管理能力，涵盖配置、滚动升级、回滚和监控。

*   **可测试性**：`可测试性服务`使你能够在实际运行时环境中注入故障，以测试各种故障场景。

![A978-1-4842-1275-2_8_Fig2_HTML.jpg](img/A978-1-4842-1275-2_8_Fig2_HTML.jpg)

图 8-2. `Service Fabric` 架构

## 应用程序模型

应用程序是服务的集合，这些服务既可以是传统的单体服务，也可以是本书一直在讨论的微服务。当将`Service Fabric`与微服务结合使用时，每个应用程序只做一件事，并且将其做到极致，它由代码、配置和数据的集合定义。每个服务都可以独立进行版本控制、管理和升级（见图 8-3）。

![A978-1-4842-1275-2_8_Fig3_HTML.jpg](img/A978-1-4842-1275-2_8_Fig3_HTML.jpg)

图 8-3. 应用程序模型

集群由多个节点组成。每个节点可以托管多个应用程序包。每个应用程序包都是一个应用程序的生命周期隔离单元和生命周期管理组件。一个应用程序由一个或多个服务组成。

构成应用程序的详细信息在其应用程序清单中定义，而服务则通过其服务清单定义。服务由代码、数据和配置包组成。如您所见，一个微服务可以由多个组件组成，例如公共 API、私有 API、NoSql 存储、控制台应用程序等。将定义微服务的所有组件打包在一起，并作为版本化的部署单元进行管理，这种能力是一种强大的构造，为微服务架构提供了所需的隔离和部署模型。

图 8-4 中，`Service Fabric`集群由六个节点组成，每个节点运行两个应用程序包。应用程序类型 A 和应用程序类型 B 的包分布在集群中，并且每种应用程序都运行着两个版本。

![A978-1-4842-1275-2_8_Fig4_HTML.jpg](img/A978-1-4842-1275-2_8_Fig4_HTML.jpg)

图 8-4. 六节点`Service Fabric`集群

跨节点分发应用程序包并管理其生命周期的行为由`Service Fabric`运行时处理。如果某个服务发生故障，它会被重启。如果节点发生故障，它们会被替换，并且应用程序包会被重新部署和启动。

### 分区

`Service Fabric`支持无状态和有状态两种服务类型。无状态服务类型将其状态持久化到外部存储位置，例如 `SQL Database`、`DocumentDb` 或 `Service Bus Queues`、`Topics` 或 `Event Hubs`。如果运行此服务实例的节点宕机，另一个实例会在另一个节点上自动启动。传入请求会分布在无状态服务端点之间。

有状态服务类型维护自身的状态，并通过`Service Fabric`集群中其他节点上的副本之间的复制来实现可靠性。有状态服务类型有一个主副本和多个辅助副本实例。如果运行服务副本的节点宕机，会在另一个节点上启动一个新副本。如果该副本恰好是主副本，则会自动将一个辅助副本提升为新的主副本。

![A978-1-4842-1275-2_8_Fig5_HTML.jpg](img/A978-1-4842-1275-2_8_Fig5_HTML.jpg)

图 8-5. 无状态与有状态分布模型

除了在服务实例之间提供经典的负载均衡外，`Service Fabric`还提供了一种分区机制。服务实例可以划分为多个分区，然后这些分区会分布在`Service Fabric`集群中。有以下三种分区方案：

*   **单例**：服务不分区。

*   **命名**：每个服务分区都有一个唯一的名称。

*   **范围**：将一定数量的分区和一个由低值和高值定义的整数范围结合起来以分配负载。每个分区负责一个不重叠的子范围。

例如，如果您想使用包含 5 个副本、3 个分区以及范围从 00 到 99 的范围分区架构，则可以按照图 8-6 所示定义您的范围分区。

![A978-1-4842-1275-2_8_Fig6_HTML.jpg](img/A978-1-4842-1275-2_8_Fig6_HTML.jpg)

图 8-6. 范围分区方案

### 编程模型

`Service Fabric`提供了两种用于构建服务的 API：`Reliable Actors API`和`Reliable Services API`。每种编程模型都支持无状态和有状态服务，并且允许您插入自己选择的通信协议，例如 `Web API`、`WCF`、`WebSockets` 或 `TCP`。

#### Reliable Service

Reliable Services 可用于创建有状态服务，也可用于创建无状态服务，就像您到目前为止使用的、以 `Web API` 作为通信协议的微服务一样。由于您已经在服务实现和协议层之间很好地实现了关注点分离，因此迁移到 Service Fabric 应该不会很困难。

对于有状态服务，您可以使用 `Reliable Dictionary` 或 `Reliable Queue` 类，在实现服务的代码内部直接维护状态，无需使用外部存储。此编程模型适用于需要在多个通用状态单元上执行计算的应用程序。有状态服务的已部署实例由副本集组成。集合中的一个副本是主副本，其他副本是辅助副本。主副本和辅助副本都可以执行读取操作，但需要注意的是，辅助副本的读取可能不完全一致。写入操作只能在主副本上执行，并会自动复制到辅助副本。当大多数副本已确认写入操作时，即达到写入仲裁（见图 8-7）。

![A978-1-4842-1275-2_8_Fig7_HTML.jpg](img/A978-1-4842-1275-2_8_Fig7_HTML.jpg)

图 8-7. 有状态 Reliable Service 写入仲裁

### Reliable Actor

基于 Reliable Actor 编程模型的服务使用了 Actor 模式。Actor 模式将 Actor 定义为逻辑和状态的隔离单元，通过异步消息传递进行通信。在 Service Fabric 中，Actor 是隔离的单线程对象，封装了逻辑和状态，并实现了一个用于在系统其他组件之间传递消息的异步方法接口。此模式适用于需要多个独立状态单元的应用程序。多玩家游戏是可能使用此方法的应用程序的一个例子。每个玩家可以由一个 Actor 表示，该 Actor 在游戏中管理其状态，并包含代表玩家 AI 的代码。

Service Fabric Actor 是虚拟的。它们不会被显式创建或销毁。当对某个 Actor 的请求到达时，该 Actor 会被创建。该实例会保留一段时间，如果一段时间未被使用，则会被垃圾回收。有状态 Actor 的数据成员值会保存在磁盘上，并在集群中的多个节点之间进行复制。当该 Actor 被重新激活时，其状态会被加载回内存。无状态 Actor 的数据成员不会被保留。Service Fabric 会将 Actor 分布在集群中，并在其运行的节点发生故障时自动将其迁移到新节点。

## Service Fabric 示例：无状态 Web API - RefM

为了演示如何创建无状态 Reliable Service，让我们将现有的 RefM 公共 API 迁移到 Service Fabric。在深入探讨将现有 `Web API` 应用程序迁移到 Service Fabric 的细节之前，让我们先了解一些背景知识。

### 入门指南

在撰写本文时，Azure Service Fabric 以开发者预览版的形式提供，你可以下载并在本地环境中使用。

**注意：** 从 [`azure.microsoft.com/en-us/updates/developer-preview-service-fabric/`](http://azure.microsoft.com/en-us/updates/developer-preview-service-fabric/) 下载 Service Fabric 开发者预览版。

该预览版包含 SDK、一组示例以及多篇提供说明和示例代码的在线文章。按照说明安装 SDK 并设置一个本地 Service Fabric 集群，该集群将用作示例项目的部署环境。你可以从 GitHub 下载 Service Fabric 示例。

**注意：** 从 GitHub 的 [`github.com/Azure/servicefabric-samples`](https://github.com/Azure/servicefabric-samples) 下载 Service Fabric 示例。

Service Fabric SDK 会安装四个项目模板：适用于 Reliable Service 编程模型的无状态和有状态模板，以及适用于 Reliable Actor 编程模型的无状态和有状态模板（参见图 8-8）。

![A978-1-4842-1275-2_8_Fig8_HTML.jpg](img/A978-1-4842-1275-2_8_Fig8_HTML.jpg)

图 8-8. Service Fabric 项目模板

你可以从这些模板入手，或者利用 Service Fabric 示例来快速开始对 SDK 的尝试。对于此应用程序类型，另一个很好的起点是你从 GitHub 下载的示例代码中包含的 Web 应用程序示例。你也可以按照下面引用的文章进行操作，以创建一个 Reliable Service Web API。

**注意：** 你会在 [`bit.ly/1UMdKIf`](http://bit.ly/1UMdKIf) 找到一篇关于 Web API Reliable Service 的有用文章。

在本 Service Fabric 的考察中，你将引用位于提供的 Git 仓库中 `ServiceFabric\API` 文件夹下的 `ServiceFabricWebAPI` 解决方案。

### Service Fabric 托管模型

由于 Service Fabric 不利用 IIS 来托管 Web API，因此你将使用 .NET 开放 Web 接口（OWIN）的 Katana 实现。OWIN 允许你编写一个与宿主进程解耦的 Web 应用程序，实质上就是创建一个 Web 服务器，并将该 Web 服务器置于宿主进程的上下文中。这对于提供宿主进程的 Service Fabric 来说是一个完美的模型。你只需要实现 Web 服务器即可。那么，开始使用 OWIN 吧。

要在你的应用程序中使用 OWIN，请引用 `Microsoft.AspNet.WebApi.OwinSelfHost` NuGet 包，或在 NuGet 控制台中运行以下命令：

```
> Install-Package Microsoft.AspNet.WebApi.OwinSelfHost
```

`OwinCommunicationListener` 类实现了 OWIN 契约。你可以在文件 `OwinCommunicationListener.cs` 中找到其实现。有两个值得关注的方法：`Initialize()` 和 `OpenAsync()`。

在 `Initialize()` 中配置服务的 URL。服务终结点设置从清单中读取，并构造侦听地址和发布地址字符串，供 `OpenAsync()` 方法使用。

```
public void Initialize(ServiceInitializationParameters serviceInitializationParameters)
{
    var serviceEndpoint = serviceInitializationParameters.
        CodePackageActivationContext.GetEndpoint("ServiceEndpoint");
    var port = serviceEndpoint.Port;
    this._listeningAddress = string.Format(
        CultureInfo.InvariantCulture,
        "http://+:{0}/{1}",
        port,
        string.IsNullOrWhiteSpace(this._appRoot)
            ? string.Empty
            : this._appRoot.TrimEnd('/') + '/');
    this._publishAddress = this._listeningAddress.Replace("+",
        FabricRuntime.GetNodeContext().IPAddressOrFQDN);
}
```

`OpenAsync()` 方法使用侦听和发布字符串来启动 Web 服务器。`OwinCommunicationListener` 类也提供了通过正常方式或因错误而停止 Web 服务器的方法。

```
public Task<string> OpenAsync(CancellationToken cancellationToken)
{
    ServiceEventSource.Current.Message("Opening on {0}", this._publishAddress);
    try
    {
        ServiceEventSource.Current.Message("Starting web server on {0}",
            this._listeningAddress);
        this._serverHandle = WebApp.Start(this._listeningAddress, appBuilder =>
            this._startup.Configuration(appBuilder));
        return Task.FromResult(this._publishAddress);
    }
    catch (Exception ex)
    {
        Trace.WriteLine(ex);
        this.StopWebServer();
        throw;
    }
}
```

Service Fabric 应用程序的宿主进程是一个控制台应用程序。该控制台应用程序的实现可以在 `Program.cs` 中找到。Service Fabric 的 `Runtime` 对象用于注册 `StatelessWebAPI` 服务类型，该类型会创建 `StatelessWebAPI` 类的一个实例。

```
public class Program
{
    public static void Main(string[] args)
    {
        try
        {
            using (var fabricRuntime = FabricRuntime.Create())
            {
                fabricRuntime.RegisterServiceType(StatelessWebAPI.ServiceTypeName,
                    typeof(StatelessWebAPI));
                Thread.Sleep(Timeout.Infinite);
            }
        }
        catch (Exception e)
        {
            ServiceEventSource.
                Current.
                ServiceHostInitializationFailed(e);
            throw;
        }
    }
}
```

`StatelessWebAPI` 类创建 `OwinCommunicationListener`，并传入应用程序的根名称。Web 服务器被创建并在宿主进程中运行，在本例中，宿主进程是一个由 Service Fabric 管理的控制台应用程序。

```
using Microsoft.ServiceFabric.Services;

namespace StatelessWebAPI
{
    public class StatelessWebAPI : StatelessService
    {
        public const string ServiceTypeName = "StatelessWebAPIType";

        protected override ICommunicationListener CreateCommunicationListener()
        {
            return new OwinCommunicationListener("refm", new Startup());
        }
    }
}
```

### 实现 RefM 公共 Web API

默认情况下，应用程序将在端口 80 上运行。每个服务结构解决方案都需要一个唯一的端口号，因此建议您养成修改端口设置的习惯。端口设置位于 `ServiceManifest` 文件中。找到 `<Endpoint>` 元素并修改 `Port` 属性。

```
<Resources>
  <Endpoints>
    <Endpoint Name="ServiceEndpoint" Type="Input" Protocol="http" Port="8081" />
  </Endpoints>
</Resources>
```

修改 `DefaultController`，当根 URL 被调用时提供一条状态消息。此功能可进一步增强，以提供更引人入胜的用户体验。目前，您只需知道服务已启动并正在运行即可。

```
using System.Web.Http;

namespace StatelessWebAPI.Controllers
{
    public class DefaultController : ApiController
    {
        [HttpGet]
        public HttpResponseMessage Index()
        {
            var message = new HttpResponseMessage
            {
                StatusCode = HttpStatusCode.OK,
                Content = new StringContent("RefM Reliable Service Available")
            };
            return message;
        }
    }
}
```

将 `RefPublicAPI` NuGet 包的引用以及名为 `RefMController` 的附加控制器类添加到项目中。该类将提供 RefM 路由的实现。在构造函数中添加您的 `DocumentDb` 和 `Redis Cache` 连接字符串。

```
using System.Collections.Generic;
using System.Configuration;
using System.Web.Http;
using LooksFamiliar.Microservices.Ref.Models;
using LooksFamiliar.Microservices.Ref.Public.Service;

namespace StatelessWebAPI.Controllers
{
    public class RefMController : ApiController
    {
        private readonly RefM _refM;

        public RefMController()
        {
            var docdburi = "[your-docdb-uri]";
            var docdbkey = "[your-docdb-key]";
            var redisuri = "[your-redis-uri]";
            _refM = new RefM(docdburi, docdbkey, redisuri);
        }

        [HttpGet]
        public List<Entity> GetAllByDomain(string domain)
        {
            return _refM.GetAllByDomain(domain);
        }

        [HttpGet]
        public Entity GetByCode(string code)
        {
            return _refM.GetByCode(code);
        }

        [HttpGet]
        public List<Entity> GetByCodeValue(string codevalue)
        {
            return _refM.GetByCodeValue(codevalue);
        }

        [HttpGet]
        public List<Entity> GetAllByLink(string link)
        {
            return _refM.GetAllByLink(link);
        }
    }
}
```

此控制器与原始 `RefM` 控制器相同，只是路由不再使用 `Route` 属性定义，而是在启动时于 `App_Start` 文件夹中的 `RouteConfig` 类中定义。

```csharp
using System.Web.Http;

namespace StatelessWebAPI.App_Start
{
    public static class RouteConfig
    {
        public static void RegisterRoutes(HttpRouteCollection routes)
        {
            routes.MapHttpRoute(
                name: "Default",
                routeTemplate: "{action}",
                defaults: new { controller = "Default", action = "Index" },
                constraints: new { }
            );

            routes.MapHttpRoute(
                name: "GetAllByDomain",
                routeTemplate: "entities/domain/{domain}",
                defaults: new { controller = "RefM", action = "GetAllByDomain" },
                constraints: new { }
            );

            routes.MapHttpRoute(
                name: "GetByCode",
                routeTemplate: "entities/code/{code}",
                defaults: new { controller = "RefM", action = "GetByCode" },
                constraints: new { }
            );

            routes.MapHttpRoute(
                name: "GetByCodeValue",
                routeTemplate: "entities/codevalue/{codevalue}",
                defaults: new { controller = "RefM", action = "GetByCodeValue" },
                constraints: new { }
            );

            routes.MapHttpRoute(
                name: "GetAllByLink",
                routeTemplate: "entities/link/{link}",
                defaults: new { controller = "RefM", action = "GetAllByLink" },
                constraints: new { }
            );
        }
    }
}
```

为了完成 `RefM` 迁移，在 `StatelessWebAPI.cs` 的 `OwinCommunicationListener` 构造函数调用中指定 `—refm—` 作为应用程序名称。

```csharp
using Microsoft.ServiceFabric.Services;

namespace StatelessWebAPI
{
    public class StatelessWebAPI : StatelessService
    {
        public const string ServiceTypeName = "StatelessWebAPIType";

        protected override ICommunicationListener CreateCommunicationListener()
        {
            return new OwinCommunicationListener("refm", new Startup());
        }
    }
}
```

### 测试服务

服务运行后，使用浏览器输入 `RefM` 路由，例如 `http://localhost:8081/refm/entities/domain/LanguageCodes`。此调用将从引用存储中返回语言代码列表（见图 8-9）。

![A978-1-4842-1275-2_8_Fig9_HTML.jpg](img/A978-1-4842-1275-2_8_Fig9_HTML.jpg)

图 8-9. `RefM` 可靠服务

`Service Fabric` Visual Studio 模板提供了 PowerShell 脚本，用于将应用程序包准备和部署到本地 `Service Fabric` 集群。部署后，您可以使用 `Service Fabric Explorer` 查看部署的详细信息（见图 8-10）。

![A978-1-4842-1275-2_8_Fig10_HTML.jpg](img/A978-1-4842-1275-2_8_Fig10_HTML.jpg)

图 8-10. `Service Fabric Explorer`

当前 Developer Preview 版本的 `Service Fabric` 仅在您的本地机器上运行。在处理 `Service Fabric` 时，我发现由于 `Service Fabric` 的访问被拒绝错误，从 Visual Studio 进行的 F5 构建和部署在第一次之后将无法工作。这是因为即使您停止了调试器，应用程序仍在运行。每次部署前都需要从 `Service Fabric` 中移除该应用程序。有两个 PowerShell cmdlet 提供了此功能。

```
> Connect-ServiceFabricCluster
> Remove-ServiceFabricApplication -ApplicationName —fabric:/ServiceFabricWebAPI—
```

`Connect-ServiceFabricCluster` cmdlet 将确保您正在与本地集群环境通信。由于这是唯一的 `Service Fabric` 环境，此 cmdlet 不需要任何参数。`Remove-ServiceFabricApplication` cmdlet 接受一个参数，即应用程序的 `—fabric:/—` 格式名称。除非添加 `-Force` 参数，否则此命令将提示您确认移除。为方便起见，我已将 `Remove-FabricApplication.ps1` 脚本添加到解决方案中。

## 总结

`Service Fabric` 代表了在 Azure 中运行的基于微服务的解决方案的未来形态。它是微软的下一代平台，用于创建云原生、高度可伸缩、容错、弹性、自治且自动化的微服务。`Service Fabric` 提供了一套丰富的部署、管理和监控功能，使得向微服务架构的迁移比以往任何时候都更加直接。

正如所展示的那样，将现有的 Web API 解决方案迁移到 `Service Fabric` 并不困难。这具有深远的影响。你今天在微服务架构上的投入——采用 Azure 服务、创建自己的云服务和 Web API——都是长期投资，随着 Azure 平台的发展，这些投资将持续带来回报。你将优化你的解决方案，以充分利用该平台。

迈出这一步往往是整个过程中最困难的部分。你必须在团队中承诺采用 DevOps 文化、精益工程和敏捷原则，并结合强调通过频繁交付可工作代码来实现客户满意度的现代开发流程。你必须重新思考你的一体化设计，并寻找机会，通过利用微服务架构、Azure 服务以及（当然）自动化来拆分功能并重塑你的解决方案。

我编写这本书的目标，是为你提供一个关于应用程序架构和云平台的全新视角，并让你有机会审视自己当前开发软件的方式，将你的解决方案重新构想为完全自动化的云原生服务，并思考如何开始采用这种方法。你已经了解到 Azure 是一个从头开始使用微服务架构构建的平台，它为你提供了实现完全自动化的软件解决方案的最佳机会，该方案能为客户带来高价值的体验，并打造一个能驱动业务影响的高效平台。由于 Azure 是一个不断发展的平台，我预计本书的内容也将随之演进。我期待与您（读者）在线下和线上进行互动，共同开启这段深蓝之旅。编码愉快！