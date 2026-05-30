# 微服务逻辑架构

分形是一种曲线或几何图形，其每个部分都拥有与整体对象相似的许多特征。与分形类似，如果我们深入观察一个微服务的内部，会看到非常熟悉的东西：一个从客户端到数据存储提供关注点分离的分层架构。微服务在设计上遵循与大型单体应用相同的最佳实践和方法，但规模要小得多。区别在于，该架构的范围专注于做好一件事，并且把这一件事做好（见图 3-4）。

![A978-1-4842-1275-2_3_Fig4_HTML.jpg](img/A978-1-4842-1275-2_3_Fig4_HTML.jpg)

图 3-4. 微服务逻辑架构

## 模型

模型定义了数据进出微服务时的结构。数据通过数据访问层和协议层进出微服务。在这两种情况下，都会执行序列化和反序列化。在微服务的服务层内部，模型采用内存中的形式，例如对象模型。

例如，

```csharp
class UserProfile
{
        string id { get; set; }
        string first { get; set; }
        string last { get; set; }
}
...
UserProfile user = new UserProfile();
user.id = "99999";
user.first = "Bob";
user.last = "Familiar";
```

定义了一个简单的用户配置文件模型，并实例化了一个内存实例。将此模型反序列化为`JSON`的示例如下：

```json
{ "id" : "99999", "first" : "Bob", "last" : "Familiar" }
```

## SDK 层

为了便于`API`的轻松采用，可能需要创建特定于语言的`SDK`。`SDK`可以通过`NuGet`等包管理器提供，从而使发现和安装过程相对轻松。`NuGet`是`Microsoft`开发平台的包管理器。`NuGet`客户端工具允许你创建和使用由类库解决方案生成的`NuGet`包。第 5 章将介绍如何使用`NuGet`为你的类库创建可重用的包，并在你自己的构建环境中本地托管它们。

请注意，维护每种支持语言的`SDK`会带来额外开销。此外，随着`API`网关技术的进步，如果你选择不提供`SDK`，自动生成的示例代码和 IntelliSense 可以轻松填补提供文档和指导方面的空白。

## API 网关层

`API`网关为你的`API`提供了一个代理。你将`API`注册到网关服务，并通过配置打开或关闭网关的功能。这些功能包括额外的安全层、为开发者提供每次`API`调用所需唯一密钥的订阅服务、性能指标和分析、限流、策略注入（例如`XML`到`JSON`或`JSON`到`XML`的转换）、重定向以及其他过滤操作。`API Management Service`在 Azure 中提供这些服务。

### 协议层

协议层定义了微服务将使用的网络协议和通信机制，例如网络协议中的`HTTP`或`TCP`，以及通信机制中的`SOAP/WSDL`或`ReST`。

如前所述，当今主流的协议和通信风格是基于`HTTP`的`ReST`，并采用`JSON`作为首选的消息格式。`JSON`因其更紧凑的格式和面向对象的符号表示而取代了`XML`。

`ReST` API 被定义为一组 URL、相应的`HTTP VERBS`以及输入输出参数和消息的集合。每个 URL 都包含网络协议（`HTTP`）、基础 URL（`myapi.looksfamilar.com`）以及指向资源的路径和任何参数。

在 URL 上指定参数有两种方式。第一种方式使用资源路径格式，以`JSON`格式返回用户 ID 为`99999`的用户配置文件。

`GetProfilesById`

`GET` `http://myapi.looksfamiliar.com/profiles/user/id/99999`

第二种技术使用查询参数 URL 格式，返回所有位置设置为马萨诸塞州的用户配置文件，并将其格式化为`JSON`数组的列表。

`GetProfilesByLocation`

`GET` `http://myapi.looksfamiliar.com/profiles?location=Massachusetts`

`POST`和`PUT`操作通常需要一个`JSON`消息作为输入。`JSON`的格式基于该微服务的模型。例如，如果你定义了一个用于创建用户配置文件的 API，那么 URL 将被定义为：

`POST` `http://myapi.looksfamiliar.com/profiles/user`

并且消息将作为内容传递，格式如下：

```json
{ "id" : "99999", "first" : "Bob", "last" : "Familiar" }
```

协议层负责将这些传入的`HTTP`请求路由到服务层提供的相应功能。

### 服务层

服务层是实际工作发生的地方。架构的这一部分定义了业务规则、工作流、计算以及提供微服务实现所需的任何其他操作。该层利用数据访问层进行持久化、缓存和其他面向数据的操作。

以上面介绍的一个简单示例为例，使用 ASP.NET Web API 实现的`GetProfileById`协议层代码如下所示：

```csharp
[Route("profile/users/id/{id}")]
[HttpGet]
public UserProfile GetById(string id)
{
  UserProfileService profileService = new UserProfileService();
  return profileService.GetById(id);
}
```

`Route`属性定义了预期的资源路径和参数，`HttpGet`属性定义了支持的`HTTP Verb`。协议层定义的方法使用了一个实现服务的类`UserProfileService`。此示例中的协议层非常薄，以便为将来采用新协议提供便捷路径。

服务实现（不含错误处理）如下所示：

```csharp
public UserProfile GetById(string id)
{
    UserProfile user = null;
    DataAccess dac = new DataAccess();
    dac.Connect(_connectionString);
    return dac.SelectById<UserProfile>(id);
}
```

创建了一个`DataAccess`类的实例，并使用连接字符串进行初始化。该类包含一个`SelectById()`方法，该方法接收用户`Id`并返回该用户的`UserProfile`模型。

### 数据访问层

数据访问层封装了数据层微服务的使用，例如缓存、关系型数据库、文档和 Blob 存储，以及消息队列和其他存储转发服务。

数据访问层提供的一种常见模式是隐藏缓存服务和持久化存储之间关系的细节（参见图 3-5）。

![A978-1-4842-1275-2_3_Fig5_HTML.jpg](img/A978-1-4842-1275-2_3_Fig5_HTML.jpg)

图 3-5. 数据访问层获取活动图

服务向数据访问层（DAL）请求一个模型。DAL 首先检查缓存，如果找到则返回该模型。对缓存的调用是通过一个管理缓存 API 协议调用的缓存客户端来完成的。如果在缓存中未找到模型，则从存储中检索该模型。对存储的调用也是通过一个管理存储 API 协议调用的存储客户端来完成的。模型被放入缓存并返回给服务。

类似地，当服务想要保存一个模型时，它将模型传递给 DAL，DAL 使用存储客户端保存到存储，然后使用缓存客户端将模型放入缓存或更新缓存（参见图 3-6）。

![A978-1-4842-1275-2_3_Fig6_HTML.jpg](img/A978-1-4842-1275-2_3_Fig6_HTML.jpg)

图 3-6. 数据访问层保存活动图

### 存储

当利用像 Microsoft Azure 这样的云平台时，有多种存储选项可供选择。每一个都作为微服务提供，可以实例化、配置、扩展、保护和自动化，以满足你的需求。在本书后面，你将深入了解`SQL Database`、`DocumentDb`、`Redis Cache`、`Service Bus Queues`和`Event Hubs`、`Stream Analytics`以及`Azure Blobs`和`Tables`。

## 自动化

微服务架构的自动化组件认识到，如果没有自动化基于微服务的解决方案的开发生命周期的能力，本书中概述的方法就不可能实现。这种方法引入了一定程度的复杂性，因为整个解决方案涉及许多运动部件和组件。试图在这个世界中手动管理变更是不可能的。需要考虑`PowerShell`、`Chef`和`Puppet`等工具，并同时为团队增加运维方面的专业技能。

DevOps 文化是指团队由跨职能技能组合构成；他们拥有设计、实现、测试、部署和维护软件所需的所有技能。这意味着开发人员和运维工程师在整个产品生命周期中并肩工作。软件开发实践的顺畅运行成为每个人的责任。就像精益制造车间的流水线工人一样，从一个工位到另一个工位的流程中断会停止整条生产线。在生产线重新启动之前，确定问题是什么以及如何修复是每个人的工作。

用于实现自动化的角色、职责、工具和语言由团队自行选择。没有单一的工具或语言可以解决这个问题。流程中的每一步都可能使用不同的工具或脚本语言来实现，由整个团队选择和维护。自动化永远无法达到 100%。目标应是尽可能自动化流程，以保证一致性、质量、稳定性，并收集数据以衡量进展和成功。

## 总结

从分层单体架构演进到微服务并非巨大的飞跃。它仅仅是关注点分离概念的演变，这是一种将实现划分为不同层次的设计原则，使得每个层次处理一个独立的关注点。关注点分离通过封装和定义良好的接口相结合来实现。

微服务架构利用关注点分离在领域驱动设计中找到接缝，以识别业务能力和横切关注点。然后，每个能力和关注点都被设计、实现、测试并部署为一个自主的、隔离的服务。

现在你已经明确了要构建什么，下一章将更深入地探讨平台——Microsoft Azure 及其能力，为你自己的微服务奠定基础。