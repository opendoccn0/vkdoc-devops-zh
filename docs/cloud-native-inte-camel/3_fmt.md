# 三、使用 Keycloak 保护 Web 服务

我们一直在谈论 web 服务，方法是如何发展的，以及如何编写 web 服务，但是当我们谈论在互联网上公开服务时，有一个非常重要的话题我没有提到：安全性。

当然，安全性是 web 服务主题中的一个主题，但它本身也是一个主题。我将讨论一些总体的安全性概念，但是请记住，本章的目的不是广泛地解释安全性，而是教您在使用 Apache Camel 编写集成时如何处理一些常见的安全性需求或协议。

当我们谈论 web 上的安全性时，我们谈论的是如何使对 web 服务或 Web 应用的访问安全。为了涵盖应用的安全方面，我们必须考虑不同的事情。首先，我们需要确保通信渠道的安全。当我们谈论我们自己组织中的合作伙伴或消费者时，我们可能会创建 VPN（虚拟专用网络），这将掩盖我们的数据和 IP 路由。对于我们确切知道谁在访问我们的应用的场景，这种机制是非常安全和最佳的，但对于面向互联网上开放受众的服务来说，这种机制并不适用。对于第二个场景，我们通常依靠 TLS 来加密 HTTP 连接，以保护通过互联网传输的数据。HTTPS（TLS+HTTP 的组合）保护我们免受中间人攻击，在中间人攻击中，黑客可以窃听连接以窃取数据或篡改数据，从而攻击服务器或客户端。

还有其他可能的攻击，如注入、跨站点脚本、目录遍历、DDoS 等。保护您的服务免受列出的攻击是极其重要的。其中大部分不会由您的服务来处理，而是由专门的软件来处理，这些软件在您的客户端和您的服务之间充当连接的媒介，比如 web 应用防火墙（WAF）。

在本章中，您将探索访问控制，这也是服务安全性的一个基本方面。您将看到如何公开 REST APIs 并使用完善的开放标准身份验证和授权协议保护它们，以及如何使用相同的协议消费 API。

## 访问控制

web 服务中一个常见的需求是根据谁在请求数据来提供服务响应。这可能意味着这些数据是私有的，应该只由它的所有者访问，因此服务必须能够识别是谁发出的请求，并检查该实体是否有权访问所请求的数据。在其他场景中，我们可能拥有供公共消费的数据，或者与某个组相关或由某个组拥有的数据，但是无论哪种情况，为了提供这些功能，我们都需要工具来允许我们执行访问控制。

想想您生活中必须与之交互的大多数应用或系统。如果您的用户体验是从在登录屏幕上输入用户名和密码开始的，我不会感到惊讶。拥有用户名和密码或密钥和密码对是认证用户或系统的最常见方式。为了明确这个概念，身份验证意味着“识别所提供的用户及其凭证（在这个例子中是密码）对于特定的系统是否有效。”

被识别通常是访问控制探索的一个步骤。大多数系统或应用都有基于用户属性、他们可能所属的组或应用于他们的角色的专有内容。一旦用户试图访问特定内容，访问控制必须检查用户是否被授权访问该内容。从这个意义上说，授权意味着“验证给定实体是否有权访问数据或在系统中执行某个操作的行为。”

正如你所看到的，*认证*和*授权*是两个不同的概念，它们有着内在的联系。它们构成了我们如何构建应用访问控制的基础。对用户进行身份验证有不同的方式，处理授权也有不同的方式。让我们讨论一些协议。

### OAuth 2.0

如果我们有一个开放的行业标准协议来描述我们的授权流程应该如何工作，会怎么样？OAuth 2.0 就是这种情况。让我们看看这个协议是关于什么的。

我们比以往任何时候都更加紧密地联系在一起，而所有这些联系都依赖于网络应用和网络服务。当我说 web 应用时，我指的是为 web 浏览器开发的应用。Web 服务是非可视化的、非面向浏览器的 API，为其他 web 服务、移动应用、桌面应用等提供支持。要访问所有这些服务和应用，我们需要对用户进行身份验证和授权。如果我们回到几年前，对于给定的 web 应用，我们会有以下场景：

> 一旦用户登录到应用，就会为他创建一个会话来维护他在服务器端的信息，并跟踪他在使用系统时生成的数据。如果用户无意中丢弃了浏览器并丢失了该会话的本地引用，他将不得不重新输入用户名和密码才能重新进入应用。服务器端可以尝试检索会话信息或创建一个新的会话信息，并最终从内存中删除“孤立的”会话信息。

现在很少有这样设计的应用，因为这种方法有很多问题。主要问题是它的扩展性有多差。当我们想到有数百万用户访问我们的应用时，在服务器端维护内存中的会话信息对服务器资源来说是极其繁重的。当然，仍然有必要在内存中保存一些关于连接或整体服务器端状态的信息，但是现在的策略是尽可能地与客户端共享这一负载。Web 应用现在严重依赖 cookies 来存储和持久化客户端的用户会话状态，以及 REST APIss 的使用，REST API 本质上是无状态服务。很自然，我们的访问控制机制也会进化得更适合这种场景。

此时，我们需要将*身份和认证*的概念与*授权和访问授权*的概念分开。你马上就会明白为什么了。

OAuth 是一个开放的标准协议，旨在指定访问授权流（授权）应该如何发生。它的开发始于 2006 年，由 Twitter 和 Gnolia 联合开发，当时 Gnolia 正在为其网站实现 OpenID 认证。

OpenID 也是一个开放标准，但它专注于身份验证。它旨在解决当今世界的一个普遍问题：必须为不同的系统处理许多用户和密码。人们在互联网上消费许多不同的服务。从视频流媒体平台到社交媒体，我们连接到许多不同的网站，每个网站都有自己的身份数据库，我们需要在其中创建我们的用户。如果我们可以在一个单独的系统中拥有我们的身份信息，并使用它在不同的系统中进行身份验证，生活会简单得多。这就是 OpenID 的意义所在。这是可用于各种系统的单点身份认证。

我说过我们需要将认证和授权概念分开，因为在我们的例子中，它们是由不同的协议规范处理的。OpenID 负责认证，OAuth 负责授权。现在，让我们关注 OAuth 和授权。

为了理解 OAuth 如何帮助访问授权，您需要理解 OAuth 的流程，但是在此之前，您需要理解规范定义的角色。看图 3-1 。

![img/514395_1_En_3_Fig1_HTML.jpg](img/514395_1_En_3_Fig1_HTML.jpg)

图 3-1

OAuth 角色交互

OAuth 在我们与互联网服务的关系中非常常见。以社交登录为例，你可以从社交媒体，如脸书、GitHub、谷歌等，使用你的用户帐户登录到一个给定的网站。它们都使用 OAuth 作为协议。以这个例子来理解角色：

> 您刚刚发现了一个非常有趣的网站，可以让您编辑脸书相册中的照片。它要求您使用您的脸书帐户登录，因此您必须允许该网站访问您的一些脸书数据。获得权限后，您就可以编辑照片并将其保存到脸书相册中。

在这种情况下，您是**资源所有者**，因为您拥有数据（照片、个人资料信息等等）。您正在访问的网站是将您重定向到脸书进行身份验证和授权的客户端。一旦您登录到脸书并拥有正确的权限集，客户端将代表您访问您的数据。脸书是授权服务器和资源服务器。它是一个授权服务器，因为它负责识别您的身份并签发一个签名令牌，该令牌包含足够的信息来识别您的身份并允许客户端代表您进行操作。它也是一个资源服务器，因为它提供了访问和操作相册的 API，并根据客户机传递的令牌信息检查客户机是否得到了适当的授权。这个流程可以描述如下 <sup>1</sup> :

1.  客户端通过将资源所有者的用户代理定向到授权端点来启动流。客户端包括其客户端标识符、请求的范围、本地状态和重定向 URI，一旦授权（或拒绝）访问，授权服务器就会将用户代理发送回该重定向。

2.  授权服务器对资源所有者进行身份验证（通过用户代理），并确定资源所有者是同意还是拒绝客户端的访问请求。

3.  假设资源所有者授权访问，授权服务器使用之前提供的重定向 URI（在请求中或在客户端注册期间）将用户代理重定向回客户端。重定向 URI 包括授权码和客户端先前提供的任何本地状态。

4.  客户端通过包含上一步中接收到的授权代码，向授权服务器的令牌端点请求访问令牌。当发出请求时，客户端向授权服务器进行身份验证。客户端包括重定向 URI，用于获得验证的授权码。

5.  授权服务器对客户端进行身份验证，验证授权代码，并确保 URI 收到的重定向与步骤 3 中用于重定向客户端的 URI 相匹配。如果有效，授权服务器用访问令牌和可选的刷新令牌进行响应。

基于这一描述，我们可以突出图 3-2 中说明的特征。

![img/514395_1_En_3_Fig2_HTML.jpg](img/514395_1_En_3_Fig2_HTML.jpg)

图 3-2

OAuth 角色

上面描述的场景是 OAuth 建议应该如何进行访问授权的一个例子。当前版本的 OAuth 2.0 规范描述了六种不同的授权类型：

*   授权代码

*   客户端凭据

*   设备码

*   刷新令牌

*   隐式流

*   密码授权

每种授权类型针对不同的使用案例。我们的示例使用了**授权代码**授权类型，这更适合基于 web 浏览器的应用和移动应用，在这些应用中，我们通常希望授权第三方站点或应用。

除了定义角色和流程，OAuth 规范还定义了客户端类型、如何使用令牌、威胁模型以及在实现 OAuth 时应该考虑的安全问题。我的目标不是全面讨论这个规范，而是给你足够的信息，这样你就能理解你在本章后面要做什么。

### OpenID 连接

OAuth 是一个授权协议，但是为了完全实现访问控制，我们还需要定义如何使用身份验证。用 OpenID 基金会的话说，“OpenID Connect 1.0 是 OAuth 2.0 协议之上的一个简单的身份层。” <sup>2</sup> 这是您在实施访问控制时将要使用的协议。

关于 OpenID Connect，我不需要你了解太多，除了它是 OAuth 2.0 之上的一个身份层。当我们讨论授权类型时，我们将讨论 OAuth 定义。当我们谈论令牌时，我们将谈论 JWT (JSON Web Tokens)实现。因此，为了配置您将使用的 IAM(身份和访问管理)工具，我不需要您理解 OpenID Connect 中的任何特定概念。

OIDC 规范是广泛的。它从核心定义(指定了建立在 OAuth 2.0 之上的身份验证)到如何为客户端提供动态注册、如何管理会话、OpenID 提供者发现等等。如果你对此感到好奇，并想更深入地研究这个主题，我推荐你访问 OpenID 基金会网站，[`https://openid.net/`](https://openid.net/)。在那里，您可以找到完整的规范，以及关于该协议和社区如何发展的其他信息。

一个旁注，我想补充的是，在 OpenID Connect 之前就有 OpenID 规范。OpenID 是我在讲述 OAuth 的创建历史时提到的认证规范。OpenID 规范现在被认为是过时的，这就是为什么经常听到 OpenID，事实上，人们指的是 OpenID Connect，因为 OIDC 取代了第一个 OpenID 规范。

### 凯克洛克

我们讨论了协议，但现在我们需要开始使用一个解决方案，它实际上实现了协议，并提供了其他功能，这些功能将与这些协议相结合，提供一个完整的访问控制解决方案。这是奇洛克。

除了允许我们遵循标准并保证我们的应用和其他解决方案之间的互操作性的协议之外，我们还需要担心其他事情。也许我想到的第一个问题是，我要在哪里以及如何坚持/管理我的用户群？毕竟，如果我没有用户列表，我将如何对某人进行身份验证和授权？这就是为什么你要用奇洛克。

`Keycloak` 实现了两个认证和授权标准: `SAML 2.0` 和 `OpenID Connect`。作为一个身份管理解决方案，它提供了一个完整的用户管理系统，并能够联合其他用户群，如 `Kerberos` 或 `LDAP` 实现。您还可以实现一个提供者来使其他用户群适应它，例如，一个存在于 SQL 数据库中的用户群。另一种可能性是代理另一个基于 `SAML 2.0` 和 `OpenID Connect` 的身份提供者。这样，即使与不同的身份提供商合作，您也可以实现单点访问控制。

您将只关注 `OpenID Connect` 标准，但是如果您想知道，`SAML 2.0` 是为传统 web 服务世界(SOAP)构建的基于 XML 的标准，因此它是一个更老的协议。给你一个概念，v2.0 版本发布于 2005 年。

开始试用 `Keycloak` 的最好和最快的方法是使用项目社区提供的容器映像，这也是您将要做的事情。从您的终端运行以下命令:

```
$ docker run --name keycloak -e KEYCLOAK_USER=admin \
-e KEYCLOAK_PASSWORD=admin -p 8180:8080 -p 8543:8443 jboss/keycloak:13.0.0
```

您使用的是 `Keycloak` 版本`13.0.0`，这是目前最新的版本。您正在将管理员用户设置为`admin`，并使用`admin`作为密码。您正在将其 HTTP 端口映射到`8180`，将其 HTTPS 端口映射到`8543`。

在您最喜爱的网络浏览器中，访问`http://localhost:8180`。您应该会看到类似图 3-3 的页面。

![img/514395_1_En_3_Fig3_HTML.jpg](img/514395_1_En_3_Fig3_HTML.jpg)

图 3-3

Keycloak 主页

点击`Administration Console`链接。您将被重定向到登录页面，如图 3-4 所示。

![img/514395_1_En_3_Fig4_HTML.jpg](img/514395_1_En_3_Fig4_HTML.jpg)

图 3-4

键盘锁登录页面

输入用户名`admin`和密码`admin`，然后点击登录按钮。你将被重定向到键盘锁控制台页面，如图 3-5 所示。

![img/514395_1_En_3_Fig5_HTML.jpg](img/514395_1_En_3_Fig5_HTML.jpg)

图 3-5

键盘锁管理控制台

此时，您将停止使用 `Keycloak` 配置。您知道如何运行它以及如何访问它，但是要开始配置 `Keycloak` 并开始讨论它的概念，您需要看到它的一个用例。

## 用 Keycloak 保护 REST APIs

在讨论了协议和 `Keycloak` 必须提供什么之后，下一步是理解如何配置 Camel 应用来使用 `Keycloak`。首先，您应该分析一个示例场景。

真正的集成案例需要至少两个不同的应用或端点以及一个应用来组成集成层。这对于代码来说可能有点太复杂了。因为我的目标是教你如何使用 Camel 解决常见的集成问题，所以我将遵循一种方法，在这种方法中，你编写更多的 Camel 代码来解决不同的情况，即使这种情况不一定是集成，而你实际上是在实现一个服务。这就是你现在要做的。您将使用 Camel 实现一个 REST 服务，并使用 `Keycloak` 保护它。因此，当您需要保护一个需要 REST 接口的集成时，您将知道该怎么做。

### 公开联系人列表 API

你将处理一个非常简单的案例。您将实现一个能够处理联系人列表的服务。您首先要学习如何公开您的服务 API 并保护它。

让我们开始检查出现在`contact-list-api`项目中的代码。在 IDE 中打开它。看清单 3-1。

```
public class ContactListRoute extends RouteBuilder {

public static final String MEDIA_TYPE_APP_JSON = "application/json";

@Override
public void configure() throws Exception {
  rest("/contact")
  .bindingMode(RestBindingMode.json)
  .post()
    .consumes(MEDIA_TYPE_APP_JSON)
    .produces(MEDIA_TYPE_APP_JSON)
    .type(Contact.class)
    .route()
      .routeId("save-contact-route")
      .log("saving contacts")
      .bean("contactsBean", "addContact")
    .endRest()
  .get()
   .produces(MEDIA_TYPE_APP_JSON)
   .route()
     .routeId("list-contact-route")
     .log("listing contacts")
     .bean("contactsBean", "listContacts")
    .endRest();

  }
}
```

Listing 3-1 `ContactListRoute.java` File

这个服务只有两个操作:一个是在列表中保存联系人，另一个是列出保存的联系人。选择的媒体类型是 JSON，您已经看到了如何使用它，但是这里还有一些新的东西需要您学习:如何自动转换 REST 接口的输入和输出数据。

通过设置`bindingMode(RestBindingMode.json)`，您告诉 Camel 您希望传入的 JSON 数据被转换成 POJO 对象，在本例中是用于`post()`操作的`type(Contact.class)`，并且响应必须被自动转换成 JSON。

对于这个自动绑定，您使用的是`camel-quarkus-jackson`数据格式，这是 JSON REST 绑定模式的默认数据格式。这就是为什么你不需要声明一个数据格式。

除了接口声明之外，清单 3-2 真的很神奇。看一看它。

首先要注意的是，您正在使用 CDI 规范创建一个带有包含联系人列表的`LinkedHashMap`的`Singleton` bean。在 bean 创建后，您还可以使用`@PostConstruct`为散列表设置一些默认条目。`listContacts()`和`addContact()`方法非常简单，其中`addContact()`从主体中取出 POJO 并将其放入 hashmap 中，而`listContacts()`将 hashmap 放入消息主体中以作为 HTTP 响应返回集合。

Contact POJO 类也很简单。看一下清单 3-3 。

```java
public class Contact {

    public String name;
    public String email;
    public String phone;

    public Contact() {}

    public Contact(String name, String email, String phone) {
        this.name = name;
        this.email = email;
        this.phone = phone;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Contact)) return false;
        Contact contact = (Contact) o;
        return Objects.equals(name, contact.name) && Objects.equals(email, contact.email) && Objects.equals(phone, contact.phone);
    }

    @Override
    public int hashCode() {

        return Objects.hash(name, email, phone);
    }
}
```

如您所见，POJO 中不需要注释。由于这个类没有特殊要求，Jackson 会知道如何在 JSON 之间进行转换。唯一有点不同的是实现了`equals()`和`hashCode()`方法。这样做是为了避免联系人列表中出现重复条目。

也就是说，您可以测试应用。在您的终端上，使用 Quarkus 插件运行应用:

```bash
contact-list-api $ mvn quarkus:dev
```

您可以通过以下方式保存联系人:

```bash
$ curl -X POST 'http://localhost:8080/contact' \
-H 'Content-Type: application/json' \
--data-raw '{ "phone": "333333333", "name": "Tester Tester", "email": "tester@email.com"}'
```

您可以像这样检索列表:

```bash
$ curl http://localhost:8080/contact
```

该服务正在工作，但不受保护。在对应用进行任何修改之前，您必须了解如何正确配置 Keycloak。

### 配置键盘锁

您看到了如何在本地运行 Keycloak。现在您将学习如何配置它以及如何配置应用。

当您访问管理控制台时，您停止了 Keycloak 简介。回到控制台。有几个概念我们必须先讨论一下。

登录后访问的第一个页面是“领域设置”页面。您可以看到您正在使用主领域，它的显示名称是 Keycloak，并且它公开了两个端点:一个用于 OpenID，一个用于 SAML 2.0。

领域是属于同一域的用户基础和客户端应用的集合。主领域代表 Keycloak 服务器域，其他域源自该域。因此，让我们为您的用例创建一个领域。请遵循以下步骤:

*   左上角是带向下箭头的领域名称。单击箭头。

*   将出现“添加领域”按钮。点击它。

*   您将被重定向到领域创建页面。输入`contact-list`作为名称，并点击创建按钮。

*   此时，领域已经创建，但是您可以添加附加信息作为显示名称。将其设置为`Contact List Hit`并按下保存按钮。

现在您已经配置了该领域，您需要配置应用来使用该领域。Keycloak 将应用视为客户端。请遵循以下步骤:

*   在左侧菜单中，单击客户端。

*   现在你在客户列表页面。如您所见，已经定义了其他客户端。这些客户端是 Keycloak 用来管理这个领域各个方面的应用。你现在不需要担心他们。

*   单击创建按钮。

*   输入`contact-list-api`作为客户端 ID。将客户端协议保留为`openid-connect`。将根 URL 设置为`http://localhost:8080/contact`。

*   单击保存按钮。

创建客户端后，您将被重定向到客户端设置页面，如图 3-6 所示。

![img/514395_1_En_3_Fig6_HTML.jpg](img/514395_1_En_3_Fig6_HTML.jpg)

图 3-6

键盘锁客户端设置页面

剩下要做的唯一配置是将客户端访问类型设置为机密。这样，Keycloak 将创建一个客户端和一个用于客户端标识的密码。进行更改，然后在页面底部按下`Save`按钮。

一旦您配置了领域和客户机，您就需要一个经过身份验证的用户基础来使用服务。在这种情况下，您将使用 Keycloak 作为您的身份提供者。按照以下步骤创建用户:

![img/514395_1_En_3_Fig7_HTML.jpg](img/514395_1_En_3_Fig7_HTML.jpg)

图 3-7

键盘锁用户设置页面

*   在左侧面板中，单击用户菜单。您将被重定向到用户列表页面。

*   在屏幕右侧，单击添加用户按钮。

*   将用户名设置为`viewer`。

*   单击保存按钮。您将被重定向到用户设置页面，如图 3-7 所示。

![img/514395_1_En_3_Fig8_HTML.jpg](img/514395_1_En_3_Fig8_HTML.jpg)

图 3-8

“锁定用户身份证明”页

*   将电子邮件验证属性设置为**开。**

*   现在单击凭证选项卡。将密码设置为`viewer`。确保将临时属性设置为**关**，如图 3-8 。

*   单击设置密码按钮。现在您已经有了一个准备测试的用户。

*   按照前面的步骤，使用密码`editor`创建另一个名为`editor`的用户。

现在，您已经配置了领域、客户机和用户。唯一需要配置的是角色。您将在 API 中采用基于角色的访问控制(RBAC ),这意味着您需要为用户分配角色。基于这些角色，应用将确定给定用户有权执行哪些操作。

要创建角色，请执行以下步骤:

![img/514395_1_En_3_Fig9_HTML.jpg](img/514395_1_En_3_Fig9_HTML.jpg)

图 3-9

键盘锁角色页面

*   在左侧面板中，单击角色菜单选项。这将带您进入角色页面，如图 3-9 所示。

*   您将创建一个对整个领域都有效的角色。单击屏幕右侧的添加角色按钮。

*   将角色名称设置为`view`。将描述保留为空，然后单击保存按钮。

*   按照相同的步骤创建一个名为`edit`的角色。

创建角色后，您需要按照以下步骤将它们分配给用户:

![img/514395_1_En_3_Fig10_HTML.jpg](img/514395_1_En_3_Fig10_HTML.jpg)

图 3-10

键盘锁用户列表

*   在左侧面板菜单中，单击用户。

*   单击查看所有用户。它将列出之前创建的用户，如图 3-10 所示。

![img/514395_1_En_3_Fig11_HTML.jpg](img/514395_1_En_3_Fig11_HTML.jpg)

图 3-11

键盘锁用户角色映射

*   单击编辑按钮。这将引导您进入用户设置页面。

*   单击角色映射选项卡。您将看到您创建的角色，如图 3-11 所示。

*   因为您正在编辑`editor`用户，所以单击`edit`角色。

*   “添加所选内容”按钮将被解锁。点击它。

*   您应该会收到以下消息:“成功！角色映射已更新。

*   现在编辑`viewer`用户，按照相同的步骤向其添加`view`角色。

现在，您已经为您的应用示例配置了 Keycloak。您还有机会对它的工作原理以及如何导航其配置有了更多的了解。

### 配置资源服务器

您的授权服务器和身份提供者 Keycloak 已配置完毕。现在，您需要配置应用来与它通信，并将您的服务映射到基于用户角色的受限访问。

让我们回到`contact-list-api`项目。看看清单 3-4 中描述的依赖关系。

```
...
  <dependencies>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-rest</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-bean</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-jackson</artifactId>
    </dependency>
<!--    <dependency>-->
<!--      <groupId>io.quarkus</groupId>-->
<!--<artifactId>quarkus-keycloak-authorization</artifactId>-->
<!--    </dependency>-->
  </dependencies>
...

Listing 3-4contact-list-api pom File Snippet
```

有一个被注释的依赖项，`quarkus-keycloak-authorization`。此扩展提供了一个策略实施器，它根据权限实施对受保护资源的访问。这是对 JAX-RS 实现的一个补充，它使用由 OpenID Connect 和 OAuth 2.0 兼容的授权服务器(如 Keycloak)发布的令牌的无记名令牌认证。取消对此依赖关系的注释。现在看看清单 3-5 。

```
### Client Configuration
#quarkus.oidc.auth-server-url=http://localhost:8180/auth/realms/contact-list
#quarkus.oidc.client-id=contact-list-api
#quarkus.oidc.credentials.secret=

### Path Policies Mapping
## only authenticated access will be allowed
#quarkus.http.auth.permission.authenticated.paths=/*
#quarkus.http.auth.permission.authenticated.policy=authenticated
#
#quarkus.http.auth.policy.role-edit.roles-allowed=edit
#quarkus.http.auth.permission.edit.paths=/contact
#quarkus.http.auth.permission.edit.methods=POST
#quarkus.http.auth.permission.edit.policy=role-edit
#
#quarkus.http.auth.policy.role-view.roles-allowed=view,edit
#quarkus.http.auth.permission.view.paths=/contact
#quarkus.http.auth.permission.view.methods=GET
#quarkus.http.auth.permission.view.policy=role-view

Listing 3-5contact-list-api project, application.properties File
```

应用已经准备好接受 Keycloak 的保护。我只对配置进行了注释，这样您就可以测试应用，而不必先配置 Keycloak。**取消属性**的注释。先稍微说一下这个配置。

第一个属性条目与该应用如何连接到 OIDC 授权服务器有关。这就是为什么 Keycloak URL 指向为这个例子配置的领域。您还需要关于客户机的信息，在本例中是客户机 id 及其秘密。你一定注意到了秘密属性是空白的。由于这个值是在你设置客户端为“机密”时由 Keycloak 自动生成的，所以你会有和我不一样的结果。

按照以下步骤获取您的秘密值:

![img/514395_1_En_3_Fig12_HTML.jpg](img/514395_1_En_3_Fig12_HTML.jpg)

图 3-12

键控锁定客户机身份证明页

*   重新登录到 Keycloak。

*   在左侧面板菜单中，单击客户端。

*   单击联系人列表 api 客户端 ID。

*   在“客户端设置”页面上，单击“凭据”选项卡。您应该会看到如图 3-12 所示的页面。

*   复制灰色输入框中的秘密值并粘贴到空白的`quarkus.oidc.credentials.secret`属性中。

属性文件的第二部分是关于如何映射受保护的资源以及对它们应用什么策略。

以`quarkus.http.auth.permission.authenticated.paths`房产为例。它使用通配符来标记`quarkus.http.auth.permission.authenticated.policy`中指出的策略的每一条路径，这是经过验证的。这意味着只有具有有效承载令牌的请求才会被接受。由于这是一个非常通用的规则，在接下来的属性中，您将描述更具体的路径，并将它们与 HTTP 方法相结合，以创建更细粒度的访问控制。观察最后一部分，如清单 3-6 所示。

```
...
quarkus.http.auth.policy.role-view.roles-allowed=view,edit
quarkus.http.auth.permission.view.paths=/contact
quarkus.http.auth.permission.view.methods=GET
quarkus.http.auth.permission.view.policy=role-view
...

Listing 3-6Path Mapping in the application.properties File
```

在这里，您创建了一个策略，向任何用户授予角色`view`和`edit`的权限，并将这个策略映射到`/contact`路径和`GET` HTTP 方法。

让我们现在启动应用，看看会发生什么。运行以下命令:

```
contact-list-api $ mvn quarkus:dev
```

让我们通过列出可用的联系人来测试它，但是添加了-v 开关，以便在出现错误时获得更多信息。

```
$ curl -v http://localhost:8080/contact
```

您将收到类似于图 3-13 的内容。

![img/514395_1_En_3_Fig13_HTML.jpg](img/514395_1_En_3_Fig13_HTML.jpg)

图 3-13

未经授权的响应

由于您没有进行身份验证，也没有传递有效的令牌，因此不允许您访问此内容，因此您会收到一个`401` HTTP 代码作为响应。

为了成功地进行这个调用，首先您需要从属性文件(`quarkus.oidc.credentials.secret`)中获取客户端密码，并将其设置为一个环境变量，如下所示:

```
$ export SECRET=[SECRET VALUE]
```

要获取有效令牌，请运行以下命令:

```
$ curl -X POST http://localhost:8180/auth/realms/contact-list/protocol/openid-connect/token \
--user contact-list-api:$SECRET \
      -H 'content-type: application/x-www-form-urlencoded' \
      -d 'username=viewer&password=viewer&grant_type=password'
```

在这个命令中有一些东西需要分解。首先是你访问的网址。它是您创建的领域的 OpenID 连接令牌生成端点。第二个是您正在使用基本身份验证来验证客户端，使用客户端 id 作为用户名，使用密码作为密码。最后，您有了用户凭证和授权类型，在本例中是 `password`。您在这里使用密码授权，因为这不是一个可以将用户重定向到授权服务器的 web 或移动应用。这甚至不是一个涉及人类互动的过程。因此，您需要应用知道用户的凭证，这没有任何问题，因为您处于一方应用场景中。

运行该命令后，您应该会收到类似清单 3-7 的内容。

```
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCIgOiA...",
  "expires_in": 300,
  "refresh_expires_in": 1800,
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5w...",
  "token_type": "Bearer",
  "not-before-policy": 0,
  "session_state": "ff9a1588-863a-4745-9a28-87c8584b22cd",
  "scope": "email profile"
}
```

Listing 3-7 JSON Web Token Snippet

我剪切了这里表示的标记，以便更好地适应页面。您可以使用提供的命令获得完整的表示。

该响应包含您需要获得授权的令牌，还包含关于令牌的其他信息，比如它的有效期、类型和范围。您还将获得一个刷新令牌，该令牌允许客户端获得新的令牌并继续访问资源服务器，而无需新的身份验证过程。

让我们运行一个脚本来访问 API。我使用 `jq`，一个 JSON 命令行处理器，只提取访问令牌值。您可能需要在终端中安装 `jq` 工具。如果您没有访问它或其他类似工具的权限，您可以手动提取该值，并将其设置为`ACCESS_TOKEN`变量，如以下命令所示:

```
$ export ACCESS_TOKEN=$( curl -s -X POST http://localhost:8180/auth/realms/contact-list/protocol/openid-connect/token \
--user contact-list-api:$SECRET \
      -H 'content-type: application/x-www-form-urlencoded' \
      -d 'username=viewer&password=viewer&grant_type=password' | jq --raw-output '.access_token' )

$ curl -X GET http://localhost:8080/contact -H "Authorization: Bearer $ACCESS_TOKEN"
```

您可以尝试使用相同的令牌添加新联系人。使用以下命令:

```
$ curl -X POST 'http://localhost:8080/contact' -H 'Content-Type: application/json' \
-H "Authorization: Bearer $ACCESS_TOKEN" \
--data-raw '{"phone": "333333333","name": "Tester Tester", "email": "tester@email.com"}'
```

没用，对吧？该用户无权拨打此电话。通过编辑器用户为自己获取一个有效的令牌，如下所示:

```
$ export ACCESS_TOKEN=$( curl -s -X POST http://localhost:8180/auth/realms/contact-list/protocol/openid-connect/token \
--user contact-list-api:cb4b7d21-e8f4-4223-9923-5cb98f00209a \
      -H 'content-type: application/x-www-form-urlencoded' \
      -d 'username=editor&password=editor&grant_type=password' | jq --raw-output '.access_token' )
```

您现在可以尝试插入新联系人。之后可以用`GET`的方法列出联系人，看看新的有没有。

### 使用 Camel 消费 API

您已经创建了 REST APIs 并使用命令行测试了它们，但是您还需要学习如何在您的 Camel routes 中使用 API。在本例中，您将了解如何做到这一点，以及如何使用 OpenID Connect 保护 API。

首先在您最喜欢的 IDE 中加载`contact-list-client`项目。先检查一下`RouteBuilder`吧。参见清单 3-8 。

```
public class OIDClientRoute extends RouteBuilder {

    @Override
    public void configure() throws Exception {

        from("timer:OIDC-client-timer?period=3000")
            .routeId("OIDC-client-route")
            .bean("tokenHandlerBean")
            .to("vertx-http:http://localhost:8080/contact")
            .log("${body}");
    }
}
```

Listing 3-8 OIDClientRoute.java File

这是一个简单的路由，每三秒钟从 API 获取一次联系人列表。这里唯一的新东西是您正在使用 `vertx-http` 客户端调用 web 服务。

Camel 提供了各种各样的 HTTP 客户端可供选择。对于这种情况，我选择 `vertx-http` 有两个主要原因:vertx 组件具有高性能，并且它与本例中使用的 OIDC 客户端是依赖兼容的。

看看清单 3-9 中`pom.xml`声明的依赖项。

```
...
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-timer</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-bean</artifactId>
    </dependency>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-oidc-client</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.quarkus</groupId>
      <artifactId>camel-quarkus-vertx-http</artifactId>
    </dependency>
...
```

Listing 3-9 contacts-list-client pom.xml Snippet

您已经熟悉了`camel-quarkus-timer`和`camel-quarkus-bean`扩展。在整个示例中，您一直在使用它们。新的是`quarkus-oidc-client`和`camel-quarkus-vertx-http`。HTTP 客户端负责将 HTTP 请求发送到受保护的资源。OIDC 客户端负责获取和管理您的令牌。

让我们检查一下负责处理清单 3-10 中令牌的 bean。

```
@Singleton
@Unremovable
@Named("tokenHandlerBean")
public class TokenHandlerBean {

  @Inject
  OidcClient client;

  volatile Tokens currentTokens;

  @PostConstruct
  public void init() {
    currentTokens = client.getTokens().await().indefinitely();
  }

  public void insertToken(Message message){

    Tokens tokens = currentTokens;
    if (tokens.isAccessTokenExpired()) {
      tokens = client.refreshTokens(tokens.getRefreshToken())
.await().indefinitely();
      currentTokens = tokens;
    }

    message.setHeader("Authorization", "Bearer " + tokens.getAccessToken() );
  }
}
```

Listing 3-10 `TokenHandlerBean.java` File

需要注意的主要事情是，您在这个`Singleton`中注入了一个`OidcClient`，在 bean 创建之后，您将从授权服务器获得一个令牌。只有一种方法可以绑定到您的路线，即`insertToken()`。此方法将消息作为参数，并检查当前令牌是否未过期。如果是，`insertToken()`将使用刷新令牌生成一个新的有效访问令牌，然后将其值作为头传递给消息对象。因为 HTTP 客户端将消息头转换为 HTTP 头，所以您将它作为头进行传递。

正如您所想象的，`OidcClient`配置是在`application.properties`文件中完成的。看看清单 3-11 。

```
...
quarkus.oidc-client.auth-server-url=http://localhost:8180/auth/realms/contact-list/
quarkus.oidc-client.client-id=contact-list-client
quarkus.oidc-client.credentials.secret=
quarkus.oidc-client.grant.type=password
quarkus.oidc-client.grant-options.password.username=viewer
quarkus.oidc-client.grant-options.password.password=viewer
```

Listing 3-11 `contact-list-client` `application.properties` Snippet

这里所做的配置与您使用 cURL 测试应用时所做的非常相似。您继续使用 password grant 作为您的授权类型，使用相同的用户设置相同的认证服务器，但是您需要使用不同的客户端，因为这是不同的应用。正如您可能注意到的，这个秘密是空白的，所以您需要在 Keycloak 实例中为这个应用创建一个客户机。如果您忘记了如何做，请遵循以下步骤:

*   登录到钥匙锁控制台。

*   在左侧面板菜单中，单击客户端。

*   在“客户端列表”页面中，单击“创建”按钮。

*   将客户端 ID 设置为联系人列表客户端。将客户端协议设置为 openid-connect。不要为根 URL 设置任何内容。

*   单击保存按钮。

*   将访问类型设置为机密，并输入`http://localhost:8080`作为有效的重定向 URI。

*   在页面底部，单击“保存”按钮。

*   保存更改后，将出现凭据选项卡。点击它。

*   复制秘密值并将其粘贴到项目的`application.properties`文件中。

你的客户列表页面应该如图 3-14 所示。

![img/514395_1_En_3_Fig14_HTML.jpg](img/514395_1_En_3_Fig14_HTML.jpg)

图 3-14

客户列表页面

现在您已经准备好一起测试这两个应用了。打开两个终端窗口或标签。第一个，启动`contact-list-api`项目。在第二个示例中，使用以下命令启动`contact-list-client`项目:

```
contact-list-client $ mvn clean quarkus:dev -Ddebug=5006
```

因为您在调试模式下运行两个应用，所以需要更改第二个应用的调试端口，以避免端口冲突。

此时，您应该开始在`contact-list-client`终端中看到日志条目，每三秒钟显示一次请求结果。如您所见，属于同一领域的客户机可以共享用户和角色定义，因为在这种情况下，重要的是它们共有的授权服务器，即`http://localhost:8180/auth/realms/contact-list`。

你还可以做另一个测试。在这两个应用运行的情况下，停止 Keycloak 服务器。您将看到不会出现任何错误。发生这种情况是因为资源服务器正在自己验证令牌。令牌经过数字签名，客户端可以检查该签名以确保令牌有效且未被篡改。只要令牌没有过期，在我们的例子中，过期时间是 300 秒(5 分钟)，客户端应用就能够访问资源服务器。

当然，用 OIDC 和奇克洛还可以做更多的事情。我们只是触及了表面。我的想法是向你介绍协议和奇克洛教你如何在你的 Camel 路线上处理它们。

## 摘要

在本章中，您了解了关于 web 应用和服务安全性的开放标准，以及使用 IAM 和开发的开源工具来实现它们。您学到了以下内容:

*   关于 OAuth 2.0 协议

*   关于 OpenID 连接协议

*   如何运行和配置 Keycloak

*   如何用 OIDC 保护 Camel 蜜蜂

*   如何使用 Camel 消费 API

随着您对 Camel 的概念和集成模式的了解越来越多，您将通过讨论持久性来继续您的旅程。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

该描述摘自 [`https://datatracker.ietf.org/doc/html/rfc6749#section-4.1`](https://datatracker.ietf.org/doc/html/rfc6749%2523section-4.1) 的 OAuth 2.0 规范

  2

此描述摘自 OpenID 网站， [`https://openid.net/connect/`](https://openid.net/connect/)

 </aside>