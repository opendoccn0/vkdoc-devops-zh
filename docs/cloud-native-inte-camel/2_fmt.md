# 二、开发 REST 集成

在上一章中，向您介绍了 Apache Camel 和 Quarkus，您开始了系统集成讨论，并且了解了一点本书所涉及的技术的发展。这些基础知识对你深入更具体的对话非常重要。现在，我将讨论使用 REST 的同步通信。

对于大多数开发人员来说，进程间通信曾经是一个挑战。如果我们以 Java 语言为例，在它的开发过程中，创建了许多机制来允许不同的应用(不同的 JVM)相互通信。我们曾经使用 RMI(远程方法调用)、直接套接字通信或 EJB 远程调用来执行这种通信。当然，在这一演变过程中，我们使用了 HTTP 实现。JAX-RPC 规范是使用 SOAP(简单对象访问协议，一种基于 XML 的消息传递协议)标准化基于 HTTP 的通信的一大步。JAX-RPC 最终被 JAX-WS (Web 服务)规范所取代。

在接下来的几年里，SOAP 是构建 web 服务的主要选择。SOAP 是一个开源的、描述性很强的、与编程语言无关的协议，这使得它成为当时 web (HTTP)服务实现的一个非常好的选择。即使在今天，您也会发现 SOAP 服务部署在传统的应用服务中，或者有时微服务实现 SOAP 来与遗留系统通信。

SOAP 推出几年后，Roy Fielding 在他的博士论文中定义了 REST(表述性状态转移)架构。REST 不是一种消息传递协议，而是一种使用 HTTP 特性子集的软件架构风格。这意味着我们没有增加 HTTP 通信的复杂性，而是定义了一种使用 HTTP 进行 web 服务通信的方式。这使得 REST 实现起来比 SOAP 更轻更简单，而且更适用于更多的用例，比如 web 应用、移动应用和嵌入式系统。

我们将在接下来的章节中讨论更多关于 REST 和 HTTP 的内容，但是现在，让我们开始用 Camel 编码。

## Camel DSLs

Camel 是一个非常灵活的框架。它的灵活性的一个例子是可以用不同的方法编写 Camel 代码，以满足不同的目的。这可以通过 Camel 的不同领域特定语言(DSL)实现来实现。

Camel 实现了以下类型的 DSL:

*   Spring XML:基于 Spring XML 文件的 XML 实现

*   蓝图 XML:基于 OSGi 蓝图 XML 文件的 XML 实现

*   Java DSL:创建路由的 Java 方式。您在第一个示例中使用了这种方法。

*   Rest DSL:一种定义 Rest 路由的特殊方式。可以用 XML 或者 Java 来完成。

*   注释 DSL:一种使用 Java 注释与 Camel 对象交互和创建 Camel 对象的方法。

我没有在这本书里涵盖所有的 DSL。我将重点介绍 Java DSL 及其补充，比如用于 REST 集成的 REST DSL。

让我们从学习其余的 DSL 开始。

检查清单 2-1 中的代码，它摘自第二个例子`camel-hello-world-restdsl`。

```java
package com.appress.integration;

import org.apache.camel.builder.RouteBuilder;

public class RestHelloWorldRoute extends RouteBuilder {
    @Override
    public void configure() throws Exception {

        rest("/helloWorld")
        .get()
            .route()
            .routeId("rest-hello-world")
            .setBody(constant("Hello World \n"))
            .log("Request responded with body: ${body}")
        .endRest();

    }
}
```

Listing 2-1 `RestHelloWorldRoute.java` File

在评论这段代码之前，我们先测试一下。您可以使用以下命令运行此代码:

```bash
camel-hello-world-restdsl $ mvn quarkus:dev
```

在这个命令之后，您应该会看到 Quarkus 日志，并且有一个如下所示的日志条目:

```
2021-04-21 12:58:33,758 INFO  [io.quarkus] (Quarkus Main Thread) camel-rest-hello-world 1.0.0 on JVM (powered by Quarkus 1.13.0.Final) started in 2.658s. Listening on: http://localhost:8080
```

这意味着您有一个在本地运行并监听端口 8080 的 web 服务器。您可以通过运行以下命令来测试此应用:

```bash
$ curl -w "\n" http://localhost:8080/helloWorld
```

结果应该如图 2-1 所示。

![img/514395_1_En_2_Fig1_HTML.jpg](img/514395_1_En_2_Fig1_HTML.jpg)

图 2-1

应用响应

我使用 cURL 作为我的命令行 HTTP 客户端，这是一个在类 Unix 系统中常见的工具。您可以使用任何您喜欢的工具来执行这些测试。只要让 cURL 作为你应该指向的 URL 和应该设置的参数的参考。

在您最喜欢的 IDE 中打开此项目。检查一下。您可能会注意到第一个示例和这个示例之间的一些差异。第一个区别是在 POM 文件中只声明了一个扩展/依赖项，即`camel-quarkus-rest`。这是因为 Camel 扩展已经声明了它们所依赖的其他扩展。例如，`camel-quarkus-core`依赖项已经被`camel-quarkus-rest`声明了。

在本书的第一个例子中，我想让你知道`camel-quarkus-core`是你使用 Camel 的基础库。从现在开始，我们不需要显式声明它。

您可以通过运行以下命令来检查我所说的内容

```bash
camel-hello-world-restdsl $ mvn dependency:tree
```

上面的命令显示了项目依赖关系树。除了 Camel 核心依赖，我想让你注意另一个依赖，`camel-quarkus-platform-http`。这种依赖性将允许您使用 Quarkus 中的 web 服务器实现。你可能会问，哪个 web 服务器实现，因为我们没有声明任何东西。嗯，如果你看一下`quarkus-platform-http`的依赖关系，你会看到`quarkus-vertx-web`。这种依赖是 Quarkus 使用的 web 服务器实现之一。通过这样声明，您通知 Quarkus 您想要实现这个特定的 web 服务器模块。

与第一个例子不同的另一点是你记录的方式。您没有使用`camel-quarkus-log`来提供日志端点。相反，您正在使用内置的 fluent builder `log()`。虽然`log()`不如使用日志端点灵活，但它将很好地满足您记录每次交换的消息的目的。在第一个例子中，我希望您知道路由结构是如何工作的，并且我需要一个简单的端点用于我的`to()`调用。这就是我选择日志端点的原因。在幕后，两个实现都使用来自 Quarkus 的日志实现，在这种情况下就是`jboss-logging`。

在这个例子中，我正在传递一个包含我想要显示的消息的字符串，但是在这个字符串中有一些动态的东西，即`${body}`标记。你还记得我说过 ELs 吗？`${body}`是 EL 的一个例子，在这个例子中是简单的 EL。因此，根据正文内容，信息会发生变化。

我们将在以后更多地讨论日志和简单的 EL，但是让我们继续 REST DSL 的解释。

通过分析`RestHelloWorldRoute`类，您可能注意到的第一件事是没有`from()`调用。发生这种情况是因为 REST DSL 通过创建基于 HTTP 方法的条目(如`post()`、`put()`和`delete().`)来代替`from()`调用。如果它们有不同的路径，您甚至可以拥有同一个方法的多个条目。

您也可以不使用 REST DSL 来创建 REST 服务。看看`camel-hello-world-rest`项目中的代码。它做的事情和`hello-world-restdsl`完全一样，但是没有其余的 DSL。我们来分析一下它的`RouteBuilder`；见清单 2-2 。

```
package com.appress.integration;

import org.apache.camel.builder.RouteBuilder;

public class RestHelloWorldRoute extends RouteBuilder {
    @Override
    public void configure() throws Exception {

     from("platform-http:/helloWorld?httpMethodRestrict=GET")
        .routeId("rest-hello-world")
        .setBody(constant("Hello World"))
        .log("Request responded with body: ${body}");

    }
}

Listing 2-2RestHelloWorldRoute.java File
```

您可以像在第一个示例中一样运行并测试这段代码，您将获得相同的结果。

当您构建 REST 服务时，通常您必须创建一个具有不同路径并使用不同 HTTP 方法的资源。看看清单 2-3 中更复杂的例子。

```
public class TwoPathsRestRoute extends RouteBuilder {
    @Override
    public void configure() throws Exception {

        from("platform-http:/twoPaths/helloWorld?httpMethodRestrict=GET")
        .routeId("two-paths-hello")
        .setBody(constant("Hello World"))
        .log("Request responded with body: ${body}");

        from("platform-http:/twoPaths/sayHi?httpMethodRestrict=GET")
        .routeId("two-paths-hi")
        .setBody(constant("Hi"))
        .log("Request responded with body: ${body}");

    }
}

Listing 2-3TwoPathsRestRoute.java File
```

为了公开两条不同的路径，您必须创建两条不同的路由。这样你可以独立地定义每条路径的每个方面。这也是你第一次看到一辆`RouteBuilder`生产多条路线。`RouteBuilders`可以创建多条路线定义。这是一个可读性和语义的问题，你需要多少`RouteBuilders`来创建你需要的路线。

这是一个简单的例子，向您展示了为什么要使用 REST DSL 以及如何使用 Camel 公开 HTTP 端点。REST DSL 使复杂的 REST 实现变得更容易，可读性更强。从现在起，对于 REST 资源声明，您将只使用 REST DSL，并且您将学习如何正确地配置您的接口。

## REST 和 OpenAPI

当我开始谈论 web 服务并提到 SOAP 时，我说过的关于该协议的一件有趣的事情是它的描述性。该规范允许软件和开发人员了解如何进行 web 服务调用，预期的数据模型是什么，如何处理身份验证，以及在错误情况下会发生什么。这些都是 HTTP 协议没有提供的，所以社区开发了一种方法来使 REST 接口更具描述性，更易于交互。

在 REST 架构风格普及期间，有不同的尝试来创建一种接口描述语言来描述 RESTful 服务(RESTful 意味着服务实现了 REST 架构风格的所有原则)。可以肯定地说，最成功的尝试是大摇大摆。

Swagger 创建于 2011 年，是一个开源项目，它为 RESTful 应用创建了 JSON/YAML 表示，采用了许多为 SOAP 协议构建的功能。除了接口描述语言，Swagger 还提供了开发工具来促进 API 的创建、测试和可视化，从基于文档的代码生成到基于应用代码的带有 Swagger 文档的显示网页的库。

2016 年工具和规范拆分，规范更名为 OpenAPI。

OpenAPI 或 OpenAPI 规范(OAS)是您将在本书中采用的另一个开放标准。这有助于如何使用许多开源或专有软件，因为 OpenAPI 是一种广泛使用的标准，并且是一种公共语言。

既然介绍已经完成，您可以开始开发一些 RESTful 应用了。

## 第一个应用:REST 文件服务器

受够了 Hello World 应用。是时候看看更复杂的应用来展示 Apache Camel 的更多功能了。有一些重要的 Camel 概念需要讨论，但是我们将在分析一个功能性的和可测试的代码时进行讨论。

作为第一个应用，我想要一些能够显示 REST DSL 配置和需求的东西。一些更深入 Camel 概念的东西，但也是一些容易理解和测试的东西。我想到了一个解决方案，在我们不得不与使用操作系统文件系统输入和输出数据的应用进行交互的时候，我们曾经这样做过。

看图 2-2 。

![img/514395_1_En_2_Fig2_HTML.jpg](img/514395_1_En_2_Fig2_HTML.jpg)

图 2-2

REST 文件服务器

这种集成通过 REST 接口抽象了文件系统。这样，不在同一服务器上的其他应用可以使用更合适的通信协议向遗留系统发送文件。该集成公开了一个 REST 接口来保存文件系统中的文件，这样遗留系统就可以读取它们。它还允许客户端列出哪些文件已经保存在服务器中。我们只关心集成层，更具体地说是`camel-file-rest`项目。所以不要担心在你的机器上运行一个遗留系统。

当我说“回到过去”时，我的意思是这种情况现在并不常见。这并不是因为通过文件进行通信已经过时了，而是因为我们通常不会使用简单的操作系统文件系统来进行通信。然而，我认为有些应用仍然是这样工作的。

文件通信的一种更加云本地的方法是使用更加可靠和可伸缩的机制来发送这些文件。它可以使用对象存储解决方案，如 AWS s3，面向文档的 NoSQL 数据库，如 MongoDB 或 Elasticsearch，或者消息代理，如 Apache Kafka。将来你会看到这些项目中的一些与 Camel 互动。

这些机制将创建一个接口，其中集成应用部署不会绑定到服务器来访问文件系统，也不会依赖于非原子的可靠协议(我指的是 NFS 或 FTP)，或者不是为处理并发场景、文件索引或文件重复数据删除而定制的。

Camel 为我上面提到的每个产品和协议都提供了组件，但是对于第一个例子，我决定使用 file 组件，因为它非常容易在本地测试和设置。

考虑到这一点，我们来分析一下`camel-file-rest`项目。

### REST 接口和 OpenAPI

我讨论了为你的界面准备一个描述性文档的重要性。您将看到如何使用 Camel 生成 OAS 文档。

有两种方法可以使用 OpenAPI 和 Camel，就像我们以前使用 SOAP web 服务一样。第一种方法是自顶向下的，首先使用 OpenAPI 规范设计接口，然后在代码中使用它来生成部分实现。你不会在这里遵循这种方法。我的目标是教你如何解决集成问题，以及如何编写 Camel 代码。我想让你知道 OpenAPI 的存在，它的重要性，以及如何使用它与 Camel。深入研究 OpenAPI 规范不是我的目标。话虽如此，您将采用第二种方法，即自底向上的方法，使用您的代码生成您的 OpenAPI 文档。

首先，让我们从分析`camel-file-rest`项目中使用的依赖项开始。参见清单 2-4 。

```
...
<dependencies>
        <dependency>
            <groupId>org.apache.camel.quarkus</groupId>
            <artifactId>camel-quarkus-rest</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.camel.quarkus</groupId>
            <artifactId>camel-quarkus-file</artifactId>
        </dependency>
        <dependency>
           <groupId>org.apache.camel.quarkus</groupId>
           <artifactId>camel-quarkus-openapi-java</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.camel.quarkus</groupId>
            <artifactId>camel-quarkus-direct</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.camel.quarkus</groupId>
            <artifactId>camel-quarkus-bean</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.camel.quarkus</groupId>
            <artifactId>camel-quarkus-jsonb</artifactId>
        </dependency>
</dependencies>
...
```

`camel-quarkus-rest`依赖并不是新的。您在 Hello World REST 示例中使用了它。您使用它来为您的路由提供其余的 DSL 功能。您将使用`camel-quarkus-file`来使用`file:`端点。它将允许你用最少的努力保存文件。`camel-quarkus-openapi-java`将为您生成 OpenAPI 文档。还有另外三个依赖项需要评论，但是我会在稍后讨论它们如何影响代码时再做评论。首先，让我们关注一下接口声明。

看看`FileServerRoute`类及其`configure()`方法，如清单 2-5 所示。

```java
@Override
public void configure() throws Exception {
   createFileServerApiDefinition();
   createFileServerRoutes();
}
```

这里，我将定义 REST 应用接口的代码与实现与文件系统集成的代码分开。这样，您就可以专注于代码的各个部分，并分别讨论其内容。看清单中的`createFileServerApiDefinition()`2-6。

```java
private void createFileServerApiDefinition(){
  restConfiguration()
    .apiContextPath("/fileServer/doc")
    .apiProperty("api.title", "File Server API")
    .apiProperty("api.version","1.0.0")
    .apiProperty("api.description", "REST API to save files");

  rest("/fileServer")
   .get("/file")
     .id("get-files")
     .description("Generates a list of saved files")
     .produces(MEDIA_TYPE_APP_JSON)
     .responseMessage().code(200).endResponseMessage()
     .responseMessage().code(204)
       .message(CODE_204_MESSAGE).endResponseMessage()
     .responseMessage().code(500)
     .message(CODE_500_MESSAGE).endResponseMessage()
     .to(DIRECT_GET_FILES)

   .post("/file")
     .id("save-file")
     .description("Saves the HTTP Request body into a File, using the fileName header to set the file name. ")
     .consumes(MEDIA_TYPE_TEXT_PLAIN)
     .produces(MEDIA_TYPE_TEXT_PLAIN)
     .responseMessage().code(201)
         .message(CODE_201_MESSAGE).endResponseMessage()
     .responseMessage().code(500)
         .message(CODE_500_MESSAGE).endResponseMessage()
     .to(DIRECT_SAVE_FILE);
}
```

`restConfiguration()`方法负责与 Camel 如何连接底层 web 服务器(Quarkus Web 服务器)相关的配置。因为您依赖于默认配置，所以您并没有做太多事情，但是您通过调用`apiContextPath()`设置了希望 OAS 文档显示的路径，并通过调用`apiProperty()`为生成的文档添加了信息。

从`rest()`调用开始，你就在描述你的资源方法和路径，声明期望什么样的数据，将给出什么样的响应，以及这个接口应该如何工作。

在深入实现之前，让我们看看代码的第一部分是做什么的。按如下方式运行应用:

```bash
camel-file-rest $ mvn quarkus:dev
```

要检索生成的文档，可以使用以下命令:

```bash
$ curl http://localhost:8080/fileServer/doc
```

你也可以使用你最喜欢的网络浏览器，访问相同的网址。无论哪种方式，您都应该收到清单 2-7 中所示的 JSON 文档。

```
{
  "openapi" : "3.0.2",
  "info" : {
    "title" : "File Server API",
    "version" : "1.0.0",
    "description" : "REST API to save files"
  },
  "servers" : [ {
    "url" : ""
  } ],
  "paths" : {
    "/fileServer/file" : {
      "get" : {
        "tags" : [ "fileServer" ],
        "responses" : {
          "200" : {
            "description" : "success"
          },
          "204" : {
            "description" : "No files found on the server."
          },
          "500" : {

            "description" : "Something went wrong on the server side."
          }
        },
        "operationId" : "get-files",
        "summary" : "Generates a list of files present in the server"
      },
      "post" : {
        "tags" : [ "fileServer" ],
        "responses" : {
          "201" : {
            "description" : "File created on the server."
          },
          "500" : {
            "description" : "Something went wrong on the server side."
          }
        },
        "operationId" : "save-file",
        "summary" : "Saves the HTTP Request body into a File, using the fileName header to set the file name. "
      }
    }
  },
  "tags" : [ {
    "name" : "fileServer"
  } ]
}
```

Listing 2-7 OAS-Generated Document

请注意`openapi`属性。其值为`3.0.2`。这意味着你使用的是 2017 年发布的 OpenAPI 规范版本 3。因为这是一个相当新的版本，所以您仍然可以在版本 2 中找到文档。顺便说一下，这是该规范第一次从 Swagger 规范改名为开放 API 规范(OAS)。

本节的目的是向您介绍 OAS，并教您如何编写 Camel RESTful 集成，但是如果您想了解 OAS 的更多信息，请访问 OpenAPI Initiative 网站 [`www.openapis.org/`](https://www.openapis.org/) 。

### 可读性和逻辑重用

在这一点上，您没有处理调整两个不同端点之间的通信的复杂性。你在重点学习 Camel 的原理，以及如何写整合路线。现在，您将开始添加更多的复杂性，因为示例开始有更多的端点，并且您将为其集成添加更多的逻辑。为了处理这种复杂性，您可以使用一些技术来使您的路线易于阅读和维护。

您通过使用两个非常简单的端点开始了这本书:计时器和日志组件。与这些组件相关的配置选项很少，但是它们被用来以一种简化的方式说明 Camel 是如何工作的。现在你有一个更复杂的情况要处理。您需要将一个 HTTP 请求转换成一个文件，并返回一个 HTTP 响应。

让我们通过查看如何列出文件来检查这是如何做到的。参见清单 2-8 。

```
...
 .post("/file")
     .id("save-file")
     .description("Saves the HTTP Request body into a File, using the fileName header to set the file name. ")
     .consumes(MEDIA_TYPE_TEXT_PLAIN)
     .produces(MEDIA_TYPE_TEXT_PLAIN)
     .responseMessage().code(201)
.message(CODE_201_MESSAGE).endResponseMessage()
     .responseMessage().code(500).message(CODE_500_MESSAGE)
.endResponseMessage()
   .to(DIRECT_SAVE_FILE);
...
```

Listing 2-8 createFileServerApiDefinition Method Snippet

关注上面的 POST 方法声明，您可以看到这里没有完整的路由定义，但是您确实有一个使用静态变量的`to()`调用。让我们看看变量声明:

```
public static final String DIRECT_SAVE_FILE = "direct:save-file";
```

尽管每个 HTTP 方法声明，以及各自的路径，总是会生成一个路由，但是您并没有在这个单一的 fluent builder 结构中声明整个路由。为了提高代码的可读性并帮助我完成任务，我决定使用直接组件。

direct 组件允许您在同一个 Camel 上下文中同步链接不同的路线。Camel context 是 Camel 架构中的一个新概念，您现在将要探索它。

再次运行应用。查找如下所示的日志条目:

```
(Quarkus Main Thread) Apache Camel 3.9.0 (camel-1) started in 128ms (build:0ms init:86ms start:42ms)
```

你可能想知道`camel-1`是什么意思。这就是你的 Camel 语境。在应用运行时启动过程中，Camel 将创建一个对象结构，以便集成可以运行。在这个过程中，将创建 Java beans，加载您的路由和配置，所有内容都与特定的上下文相关联，因此这些对象可以在彼此之间共享数据并继承相同的配置。

现在，您不需要对 Camel 上下文进行任何特定的配置。我只是想让你知道这个概念是存在的，你需要你的路由在相同的上下文中使用直接组件。按照您的工作方式，每条路线都将在相同的上下文中创建。

回到直接组件分析，您看到了它从生产者的角度看起来是什么样子(调用`to()`)。我们来看看它在消费者端是怎么走的(`from()`)。请看清单 2-9 中的`createSaveFileRoute()`方法。

```
private void createSaveFileRoute() throws URISyntaxException{
  from(DIRECT_SAVE_FILE)
   .routeId("save-file")
   .setHeader(Exchange.FILE_NAME,simple("${header.fileName}"))
   .to("file:"+ FileReaderBean.getServerDirURI())
   .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(201))
   .setHeader(Exchange.CONTENT_TYPE,
                          constant(MEDIA_TYPE_TEXT_PLAIN))
   .setBody(constant(CODE_201_MESSAGE)) ;
}
```

Listing 2-9 createSaveFileRoute Method

同一个静态变量定义了生产者和消费者，只是为了便于解释。请记住，生产者和消费者有不同的选择，但是您现在没有使用它们。除了直接调用，您还使用简单的 EL 从 POST 请求头中动态检索文件名，并使用静态方法检索保存文件的目录名。看看清单 2-10 中的`FileReaderBean`类、`getServerDirURI()`方法。

```
public static String getServerDirURI() throws URISyntaxException{
    return Paths.get(FileReaderBean.class.getResource("/")
                .toURI()).getParent()+ "/camel-file-rest-dir";
}
```

Listing 2-10 `getServerDirURI` Method

您将使用 project Maven 生成的目标文件夹来保存文件。通过这种方式，您不需要在您的系统中配置任何东西，并且您也可以通过简单地运行`mvn clean`来清理您的测试。

注意到我在这里使用了一种非常“乐观”的开发方法是很重要的。我不考虑任何可能的例外。在这一点上，想法是让事情尽可能简单。这样我们可以专注于一个特定的研究课题。在以后的章节中，您将学习如何使用 Camel 和其他模式处理替代执行流的异常。

为了进一步解释直接组件，让我们分析一个使用 direct 进行代码重用的不同代码。在您的 IDE 中打开`camel-direct-log`项目。看看`DirectTestRoute`类的`configure()`方法，如清单 2-11 所示。

```java
public void configure() throws Exception {
      rest("/directTest")
          .post("/path1")
              .id("path1")
              .route()
                .to("log:path1-logger")
                .to("direct:logger")
                .setBody(constant("path1"))
              .endRest()
          .post("/path2")
              .id("path2")
              .route()
                  .to("log:path2-logger")
                  .to("direct:logger")
                  .setBody(constant("path2"))
              .endRest();

       from("direct:logger")
         .routeId("logger-route")
         .to("log:logger-route?showAll=true");
}
```

Listing 2-11 `DirectTestRoute` Configure Method

上面的代码做的不多。它是一个 REST 接口，记录输入的数据并返回一个常量响应。这里的重点是两个不同的路由如何链接到第三个路由以重用其逻辑。

像这样运行代码:

```bash
camel-direct-log $ mvn quarkus:dev
```

您可以通过运行以下命令来测试应用

```bash
$ curl http://localhost:8080/directTest/path1 -X POST -H 'Content-Type: text/plain' --data-raw 'Test!'
```

查看应用日志。对于每个交换，您会发现两个日志条目，如清单 2-12 。

```
2021-05-01 17:03:36,858 INFO  [path1-logger] (vert.x-worker-thread-2) Exchange[ExchangePattern: InOut, BodyType: io.vertx.core.buffer.impl.BufferImpl, Body: Test!]
2021-05-01 17:03:36,859 INFO  [logger-route] (vert.x-worker-thread-2) Exchange[Id: B23C7938FE44124-0000000000000005, ExchangePattern: InOut, Properties: {}, Headers: {Accept=*/*, CamelHttpMethod=POST, CamelHttpPath=/directTest/path1, CamelHttpQuery=null, CamelHttpRawQuery=null, CamelHttpUri=/directTest/path1, CamelHttpUrl=http://localhost:8080/directTest/path1, Content-Length=5, Content-Type=text/plain, Host=localhost:8080, User-Agent=curl/7.54.0}, BodyType: io.vertx.core.buffer.impl.BufferImpl, Body: Test!]
```

Listing 2-12 `camel-direct-log` Logs

每次完成对`path1`的请求时，都会创建两个日志条目，一个用于`path1-route`路线，另一个用于`logger-route`。示例中使用的默认日志格式化程序使用以下格式:

```
${date-time} ${log level} ${logger name} ${thread name} ${log content}
```

日志是不同的，因为`logger-route`路径将`showAll`参数设置为真，这意味着整个`exchange`对象将被打印。你也可以测试一下`path2`，你会得到相似的结果。

```bash
$ curl http://localhost:8080/directTest/path2 -X POST \
-H 'Content-Type: text/plain' --data-raw 'Test!'
```

`path1-route`和`path2-route`实现了相同的逻辑，并且都使用了`logger-route`，但是我想让您看到的是，尽管每个交换在不同的路由中生成日志，但是`path-router`和`logger-router`，由于直接组件，它们在相同的线程中执行。查看日志条目；两者都将`(vert.x-worker-thread-2)`打印为线程名，因为它们是在同一个线程中执行的。

消费者通常有一个线程池，以便一次处理多个交换。在本例中，您使用 Vertx web 库来实现 HTTP web 服务器。Vertx 使用反应式方法，通过遵循异步非阻塞 IO 执行模型来更好地利用计算资源，即使它为事件循环和工作线程分配了多个线程。

直接允许您将一个路由逻辑聚合到另一个路由。这样，您可以在多条路由中重用路由逻辑。这是一个非常简单的例子，说明了如何使用 direct 来重用逻辑或提高代码可读性，但它的目的是解释它是如何工作的，并扩展其他 Camel 概念。

让我们回到`camel-file-rest`项目。

### Beans 和处理器

组件是抽象实现复杂性的巨大工具，但是有些情况下它们可能还不够。你可能找不到适合你的必需品的组件，你可能想做一个简单的处理，或者你可能想做一个非常复杂的处理，但在路线上做是不可能的。Camel 提供了不同的方法来处理这些情况。让我们看看一些可能性。

回头看看`camel-file-rest`项目中的`FileServerRoute`类，更准确地说，是在`createGetFilesRoute()`方法中，如清单 2-13 所示。

```java
private void createGetFilesRoute(){
  from(DIRECT_GET_FILES)
  .routeId("get-files")
  .log("getting files list")
  .bean(FileReaderBean.class, "listFile")
  .choice()
  .when(simple("${body} != null"))
      .marshal().json(JsonLibrary.Jsonb);
}
```

Listing 2-13 `createGetFilesRoute` Method

这条路线中有一些新的概念需要探索，但首先让我们分析一下为什么需要`FileReaderBean`类。

您可能还记得另一条路径中的这个类，在这条路径中，您使用了它的静态方法`getServerDirURI()`来检索服务器目录 URI，并在文件组件配置中设置它的值。您还可以使用这个类来列出服务器中存在的文件。您需要这样做，因为文件组件以一种特定的方式工作，不适合这种情况。

组件可能充当消费者或生产者，在某些情况下，同时充当两者。需要明确的是，Camel 世界中的消费者意味着您连接到一个资源，比如数据库、文件系统、消息代理等等。这也可能意味着您正在公开一个服务并使用传入的数据，就像您在 REST 集成中使用`camel-quarkus-platform-http`组件一样。它允许您公开 REST 服务并接收请求。

另一方面，生产者是将数据发送或保存到另一个端点的组件。生产者还可以向数据库、文件系统、消息代理等发送数据。这实际上取决于组件如何工作。在您的情况下，文件组件确实作为消费者和生产者工作，但并不完全符合您的需要。

您的路由从一个 REST 接口（消费者）开始，它通过直接组件调用另一个路由。从那里你需要找到一个列出服务器目录的方法，但是文件组件作为一个生产者（`to()`），并没有提供一个查询目录的方法。它只保存文件。您可以通过在一个名为`FileReaderBean`的 Java bean 类中实现逻辑来解决这个问题，您可以使用 fluent builder `bean()`调用它，传递您想要使用的类和您需要的方法。

看看清单 2-14 中`listFile()`方法的`FileReaderBean`实现。

```java
public void listFile(Exchange exchange) throws URISyntaxException {

  File serverDir = new File(getServerDirURI());
    if (serverDir.exists()){

         List<String> fileList = new ArrayList<>();

         for (File file : serverDir.listFiles()){
           fileList.add(file.getName());
         }

         if(!fileList.isEmpty()){
            LOG.info("setting list of files");
            exchange.getMessage().setBody(fileList);
         }else{
            LOG.info("no files found");
          }
    }else{
      LOG.info("no files created yet");
   }
}
```

Listing 2-14 `FileReaderBean` `listFile` 方法

这个方法使用 Java IO 库与文件系统交互，并列出给定目录的文件。这对 Java 开发人员来说并不新鲜。新的是这种逻辑如何与 Camel 路线相互作用。

要注意的主要事情是，这个方法接收一个 Camel 交换对象作为参数。如果您查看路由，您没有为 bean 调用设置参数，也不需要这样做。Camel 的绑定过程可以根据方法的声明方式或 bean 调用的设置方式来确定调用哪个方法。例如，您可以从`bean(FileReaderBean.class, "listFile")`调用中删除参数`"listFile"`，它仍然可以工作，因为`FileReaderBean`的实现方式，只有`listFile()`方法适合这个调用。

交换对象不是 bean 调用中唯一自动绑定的对象。你也可以使用

*   `org.apache.camel.Message`

*   `org.apache.camel.CamelContext`

*   `org.apache.camel.TypeConverter`

*   `org.apache.camel.spi.Registry`

*   `java.lang.Exception`

我选择交换加“void return”模式，因为我的意图是改变交换的消息对象并影响路由响应。对于这个特殊的例子，我也可以使用消息对象绑定，因为我没有访问任何其他 Exchange 的属性，但是我只想给你一个更广泛的例子，供你将来参考。

另一件值得一提的事情是我们如何访问 bean 对象。bean 可以通过它们的名称来调用，因为它们是在 bean 注册表中注册的。我可以传递一个带有 bean 名称的字符串，如果我使用 CDI 规范注册了它，Camel 就会找到正确的对象。我也可以传递一个对象实例供路由使用。因为我的代码非常简单，所以我选择简化我的方法，传递我需要的类，让 Camel 为我实例化和处理对象。

可以使用`beans()` fluent builder 或使用 bean 组件来访问 bean，在这种情况下引用`bean:`端点。如您所见，有许多方法可以在 Camel 中重用和封装您的代码逻辑，但也有一些方法可以插入更多本地化的处理逻辑。一种方法是使用`Processor`。

清单 2-15 显示了如果你使用`Processor`来代替的话`get-files`路线会是什么样子。

```java
private void createGetFilesRoute(){
from(DIRECT_GET_FILES)
.routeId("get-files")
.log("getting files list")
.process(new Processor() {
 @Override
 public void process(Exchange exchange) throws Exception {
  File serverDir = new File(FileReaderBean.getServerDirURI());
        if (serverDir.exists()){
            List<String> fileList = new ArrayList<>();
            for (File file : serverDir.listFiles()){
                fileList.add(file.getName());
            }
            if(!fileList.isEmpty()){
                exchange.getMessage().setBody(fileList);
            }
        }
    }
  })
  .choice()
  .when(simple("${body} != null"))
      .marshal().json(JsonLibrary.Jsonb);
}
```

Listing 2-15 `createGetFilesRoute` 方法使用 `Processor`

`Processor`是声明单个方法`process(Exchange exchange)`的接口。在本例中，您将使用一个匿名内部类来实现它。这是在您的路线中输入一些处理逻辑的最简单的方法，但是它不可重用。如果您想重用这段代码，您也可以在一个单独的类中实现这个接口，并将一个实例传递给 route `process()`调用。

我一般用豆子做加工。Beans 不需要特定的接口，是 Java 语言中一个更广泛的概念。通过这种方式，我可以让我的代码对于不熟悉 Camel 的其他 Java 开发人员来说更具可移植性和可读性。

我想让你知道这两种方法，和豆子，你可能会在未来与 Camel 的冒险中发现这两种方法。让我们继续代码解构。

### 谓语

当考虑路由逻辑时，有些情况下可能会有条件步骤。由于传入的数据，您可能需要选择特定的路线。您可以使用谓词将条件步骤合并到路由逻辑中。

回到`get-files`路线，您有一个只有在满足特定条件时才会执行的步骤。您通过调用`choice()`方法开始构建，该方法可以使用`when()`方法指定许多不同的选项，甚至可以使用`otherwise()`设置一个只有在其他选项都失败时才会遇到的选项。通过运行一个必须返回`Boolean`结果的表达式语言谓词来分析每个选项。

在`get-files`路径中给出的例子中，只有当消息体不是`null`时，最后一行代码才会被执行。如果您还记得`FileReaderBean`类中的`listFile()`方法，那么只有在目录中有文件时才会设置一个主体。对于您的 REST 组件，一个包含空主体且没有异常的响应意味着请求是成功的，但是没有找到任何内容，因此 HTTP 状态代码应该是`204`。

让我们试试这个场景。运行以下命令清理目录并启动应用:

```bash
camel-file-rest $ mvn clean quarkus:dev
```

要测试`get-files`路线，您可以运行以下命令:

```bash
$ curl -v http://localhost:8080/fileServer/file
```

使用`-v`获得带有 cURL 的详细响应。这样您可以清楚地看到响应中的 HTTP 状态代码是什么，如图 2-3 所示。

![img/514395_1_En_2_Fig3_HTML.jpg](img/514395_1_En_2_Fig3_HTML.jpg)

图 2-3

没有内容响应

在您分析`get-file`路径中的最后一行代码之前，让我们看另一个如何使用谓词的例子。在您喜欢的 IDE 中打开`camel-rest-choice`项目。这个项目创建了一个基于 HTTP 请求参数返回 salute 的 REST 路由。看看清单 2-16 中的`RestChoiceRoute`类中创建的路线。

```java
public void configure() throws Exception {

rest("/RestChoice")
.get()
.id("rest-choice")
.produces("text/plain")
.route()
.choice()
.when(header("preferred_title").isEqualToIgnoreCase("mrs"))
   .setBody(simple("Hi Mrs. ${header.name}"))
.when(header("preferred_title").isEqualToIgnoreCase("mr"))
   .setBody(simple("Hi Mr. ${header.name}"))
.when(header("preferred_title").isEqualToIgnoreCase("ms"))
   .setBody(simple("Hi Ms. ${header.name}"))
.otherwise()
   .setBody(simple("Hey ${header.name}"));
}
```

**Listing 2-16** `RestChoiceRoute` Configure Method

下面是一个如何使用选择结构创建多选项方案的示例。您还使用了`otherwise()`，它允许您设置一个默认选项，以防前面的任何选项不满足。您正在使用 Header EL 根据 HTTP 请求中的报头内容来评估决策。

让我们测试一下这段代码。使用以下命令运行应用:

```bash
camel-rest-choice $ mvn quarkus:dev
```

在另一个终端中，您可以使用以下命令测试应用:

```bash
$ curl -w "\n" http://localhost:8080/RestChoice?name=John \
-H "preferred_title: mr"
```

此呼叫的响应将是“`Hi Mr. John`”，因为您使用“`mr`”作为首选标题。如果您没有发送“`preferred_title`”头，或者您使用了一个意外的值来设置它，那么响应将是“`Hey John`”，因为会遇到`otherwise()`选项。

如您所见，您可以使用 EL 谓词来评估选择结构中的条件。尽管表达式语言非常灵活，但在某些情况下，您可能需要计算更复杂的变量。在这些情况下，您可以实现一个接口来创建一个可定制的谓词。

### 数据格式

对于这个特殊的 REST 接口，您正在使用两种不同的媒体类型:`text/plain` 和 `application/json`。使用 `text/plain` 很方便，因为当您将它翻译成 Java 语言时，您将处理字符串，这是一种易于使用且非常完整的数据结构，但通常您需要处理表示您的数据结构的更高级的对象。

回到`camel-file-rest`项目中的`get-files`路线。留下下面一行代码来解释:

```java
marshal().json(JsonLibrary.Jsonb);
```

如果您还记得的话，您的 REST 接口应该返回一个 JSON 对象作为对`get-files`方法的响应，但是`FileReaderBean`方法`listFile()`只返回一个 Java 格式的名称列表。这就是为什么您需要将消息体转换成 JSON 格式。

通常当你需要在 Java 中处理数据结构时，你倾向于用 POJO (plain old Java object)类来表示那些结构，将二进制数据简化成字符串或字节数组，并将这些数据转换成编程时容易引用的东西。当您考虑 JSON 或 XML 并希望操作其内容时，将内容解析为 POJO 是一种常见的方法。使用像 JAXB 或 JSON-B 这样的库，您可以将 Java 对象转换成 XML/JSON，或者将 Java 对象转换成 XML/JSON 文档。

XML 和 JSON 并不是唯一常用的数据格式。Camel 提供了大量的格式，包括

*   YAML
*   CSV
*   Protobuf
*   压缩文件
*   Base64
*   以及其他等等

在本例中，您正在编组数据，这意味着将 Java 对象结构转换成二进制或文本格式。您也可以反过来将二进制或文本格式转换成 Java 对象。

为了处理将在 REST 集成中大量使用的 JSON 数据格式，您将使用 JSON-B 作为解析器，因为它是 MicroProfile 规范的标准实现。

在以后的章节中，你会看到不同上下文中的数据格式。现在，让我们看看更低级的数据转换。

### 类型转换器

示例应用接收一个 HTTP 请求，并将其保存到服务器文件系统的一个文件中。你只写了几行代码，描述了你想要使用的界面类型，并指出你想要保存文件的位置。在这些步骤之间发生了很多事情，这就是 Camel 的魅力所在:您可以用几行代码做很多事情。我希望您了解幕后发生的事情，以便在规划路线时做出正确的选择。

让我们回头看看在文件系统中保存文件的那部分代码。参见清单 2-17 。

```java
private void createSaveFileRoute() throws URISyntaxException{
  from(DIRECT_SAVE_FILE)
  .routeId("save-file")
  .setHeader(Exchange.FILE_NAME, simple("${header.fileName}"))
  .to("file:"+ FileReaderBean.getServerDirURI())
  .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(201))
  .setHeader(Exchange.CONTENT_TYPE,
   constant(MEDIA_TYPE_TEXT_PLAIN))
  .setBody(constant(CODE_201_MESSAGE)) ;
}
```

**Listing 2-17** `createSaveFileRoute` Method

将请求保存为文件唯一需要做的事情是从 header 参数中提取文件名。让我们运行应用并保存一个文件。首先启动应用:

```bash
Camel 文件架 $ mvn clean quarkus:dev
```

您可以创建这样的文件:

```bash
$ curl -X POST http://localhost:8080/fileServer/file -H 'fileName: test.txt' -H 'Content-Type: text/plain' --data-raw 'this is my file content'
```

您可能需要检查文件是否在那里。你可以查看项目的目标文件夹(`camel-file-rest/target/camel-file-rest-dir`)或者只是运行列表文件调用:

```bash
$ curl http://localhost:8080/fileServer/file
```

数据转换或变换是 Camel 路线中经常发生的事情。这通常是因为每个组件或端点都处理特定类型的数据。

以`camel-rest-file`应用为例。Java web 服务器将传入的数据视为通过网络顺序发送的字节流。为了抽象这个过程，Java 利用库来执行 IO 操作，具体说到读取数据，它通常使用`InputStream`类来读取文件系统中的数据或来自网络的数据。当您发送数据或将数据写入文件系统时，也会发生同样的情况。Java 也有写字节流的表示法，即`OutputStream`。

Java 中还使用了其他对象来表示更低级的数据结构。Camel 识别这些对象或原语，并通过一个叫做**类型转换器**的结构来处理它们的操作。以下是 Camel 中默认处理的类型列表:

*   文件
*   字符串
*   字节数组和字节缓冲区
*   输入流和输出流
*   读者和作者
*   文档和来源

除了已经存在的类型，您还可以使用`TypeConverters`接口实现自己的转换器。让我们分析一下转换器的工作原理。打开`camel-type-converter`项目。查看`TypeConverterTimerRoute`类并查看创建的路线。参见清单 2-18 。

```
public void configure() throws Exception {

from("timer:type-converter-timer?period=2000")
.routeId("type-converter-route")
.process(new Processor() {
    @Override
    public void process(Exchange exchange) throws Exception {
       MyObject object = new MyObject();
       object.setValue(UUID.randomUUID().toString());
       exchange.getMessage().setBody(object);
    }
   })
 .convertBodyTo(AnotherObject.class)
 .log("${body}");

}
```

`Listing 2-18 TypeConverterTimerRoute Configure Method`

这是一条非常简单的路线，只是为了展示转换是如何工作的。对于这个例子，有两个 POJO 类，`MyObject`和`AnotherObject`，它们有一个名为`value`的属性。这两个类的主要区别在于，`AnotherObject`实现了`toString()`方法，使结果字符串显示对象属性值。这条路线最重要的部分是当你明确地请求一个调用`convertBodyTo()`的转换，并作为一个参数传递你希望对象被转换成的类`AnotherObject.class`。正如您所看到的，路由中没有明确声明必须如何完成这种转换，但这是在运行时发现的。

看看清单 2-19 中的`MyObjectConverter`类。

```
@Singleton
@Unremovable
public class MyObjectConverter implements TypeConverters {

@Converter
public static AnotherObject toAnotherObject(MyObject object){

        AnotherObject anotherObject = new AnotherObject();
        anotherObject.setValue(object.getValue());

        return anotherObject;
    }
}
```

`Listing 2-19 MyObjectConverter.java File`

`MyObjectConverter`是一个 bean，因为它用`@Singleton`进行了注释，这意味着这个对象的单个实例将由 bean registry 创建和维护。该类还实现了`TypeConverters`接口，该接口没有任何方法声明，但用于使该对象可被发现。这个类有一个注释为`@Converter`的静态方法，带有一个特定的返回类和一个特定的对象作为参数，这使得这个方法足以在转换过程中被发现。

您可能也注意到了`@Unremovable`注释。这与 Camel 实现没有直接联系，但与 Quarkus 插件在编译时如何准备代码有关。你还记得 Quarkus 预测了一些运行时进程吗？其中之一是验证代码如何使用 CDI。由于没有任何注入这个 bean 的类的显式引用，Quarkus 从加载过程中删除了这个类。为了避免这种行为，一个可能的解决方案是用`@Unremovable`注释这个类。您可以尝试删除此注释，看看在尝试执行应用时会发生什么。有时候犯错是一种很好的学习方式。

与其他对象结构一样，转换器也在 Camel 上下文中维护，更具体地说，是在类型转换器注册表中。由于 bean 实例是由框架创建的，Camel 可以发现它，因为它使用了接口，并将其添加到类型转换器注册表中。因此，当需要转换身体时，Camel 可以在注册表中查找合适的转换器。

要测试这个应用，只需运行以下命令:

```
camel-type-converter $ mvn quarkus:dev
```

此时，您应该开始看到类似清单 2-20 的日志条目。

```
2021-05-10 08:53:04,915 INFO  [type-converter-route] (Camel (camel-1) thread #0 - timer://type-converter-timer) AnotherObject{value='2090187e-0df7-4126-b610-fa7f92790cde'}
2021-05-10 08:53:06,900 INFO  [type-converter-route] (Camel (camel-1) thread #0 - timer://type-converter-timer) AnotherObject{value='deab51df-75b1-4437-a605-bda2f7f21708'}
```

`Listing 2-20 camel-type-converter Logs`

因为你用随机的 UUIDs 设置了`MyObject`,每个日志条目都会有所不同，但是这样很明显你实际上是在调用`AnotherObject`类的`toString()`方法。

## 摘要

本章介绍了如何用 Camel 公开 REST web 服务，但也深入探讨了 Camel 的概念。

您了解了以下内容:

*   写 Camel 路线的不同方法

*   多年来 Web 服务的演变

*   休息是什么

*   带有 OpenAPI 的新开放标准

*   如何提高代码可读性，重用代码

*   如何在您的路线中包含编程逻辑

*   Camel 如何处理不同的数据结构和格式

现在您对 Camel 的工作原理有了更全面的了解。您已经看到了很多代码，但是现在您已经准备好查看更复杂的代码示例，尤其是同时处理多个应用。

在下一章中，您将探索应用与 REST 和 Web 服务安全性的通信。