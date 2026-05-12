# 4. 一个实践示例

在第 3 章中，我们向你展示了一个示例，演示了如何在 Docker 容器中执行几个模拟的流水线阶段，以创建一个可以移植到任何 CI 服务器的流水线。在本章中，我们将更进一步，创建一个能够克隆、构建、测试、归档和部署一组可运行应用程序的流水线。然后，我们将向你展示如何将你创建的流水线从你的桌面迁移到两个流行的 CI 平台。

## 我们的应用程序概览

本章中，我们重点关注使用三种不同技术栈编写的应用程序，它们是：

1.  使用 Java 编写的 Spring Boot 应用程序，使用 Maven 作为构建自动化工具
2.  使用 C# 编写的 ASP.NET Core Web API
3.  利用 TypeScript 和 Node.js 的 Angular 应用程序

我们创建了三个示例项目，每个项目使用其中一种技术。这些项目包含了你在本章剩余部分所需的一切——代码、配置文件、Dockerfile 等。接下来的三个部分简要介绍了这些示例应用程序的功能以及我们用于构建、测试和运行它们的命令。我们不会详细解释每个示例应用程序的工作原理——有其他书籍更适合介绍这些。这些是最简的实现，不应用作编写高质量应用程序的模板。

### Spring Boot

**注意**

你可以在 [`https://github.com/Apress/generic-pipelines-using-docker`](https://github.com/Apress/generic-pipelines-using-docker) 找到该项目的源代码。

第一个应用程序是一个使用 Spring Boot 框架用 Java 编写的 API，并使用 Maven 来构建、测试和打包项目。它基于 Spring Boot 主页上的快速入门示例，并且适用于任何相对较新版本的 Java 和 Maven。出于本书的写作目的，我们使用的是 JDK 8 和 Maven 3。

**注意**

如果你想了解更多关于 Spring Boot 框架以及该项目如何工作的信息，请查看位于 [`https://projects.spring.io/spring-boot/#quick-start`](https://projects.spring.io/spring-boot/#quick-start) 的快速入门指南。

要从命令行运行该应用程序，首先使用 `mvn clean package` 编译源代码，然后执行 `java -jar target/hello.jar`。几秒钟后，应用程序将启动并运行。启动后，打开你的 Web 浏览器并导航到 `http://localhost:8080`。你将收到一条简单的消息：“Hello World!”，如图 4-1 所示。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig1_HTML.jpg](img/464323_1_En_4_Fig1_HTML.jpg)

图 4-1 Spring Boot 应用程序

### ASP.NET Core Web API

**注意**

你可以在 [`https://github.com/Apress/generic-pipelines-using-docker`](https://github.com/Apress/generic-pipelines-using-docker) 找到该项目的源代码。

第二个应用程序也是一个 API，但这次是基于 ASP.NET Core Web API 编写的。它有一个单一的端点，返回一个包含两个值的数组。它基于 Visual Studio 生成的 ASP.NET Core Web API 项目模板。

这个项目使用 .NET Core CLI 内置的命令来构建和测试项目。使用命令行，运行 `dotnet build ValueApi` 来构建项目，然后运行 `dotnet ValueApi/bin/Debug/netcoreapp2.0/ValueApi.dll` 来启动 API。如果你打开浏览器并导航到 `http://localhost:5000/api/values`，你将得到类似图 4-2 所示的响应。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig2_HTML.jpg](img/464323_1_En_4_Fig2_HTML.jpg)

图 4-2 .NET Core 应用程序

### Angular 5

**注意**

你可以在 [`https://github.com/Apress/generic-pipelines-using-docker`](https://github.com/Apress/generic-pipelines-using-docker) 找到该项目的源代码。

我们的最后一个示例项目是一个使用 Angular 5、TypeScript 和 Node.js 构建的 Web 应用程序，并依赖 Chromium 来运行其测试套件。它基于 Angular 快速入门示例。

要构建并运行该项目，首先通过在命令行中运行 `npm install` 来下载并安装项目的依赖项。接下来，使用 `npm run build` 编译项目。最后，通过运行 `npm start` 将项目托管在一个轻量级的 Web 服务器中。服务器运行后，打开浏览器并导航到 `http://localhost:4200`。你将看到一个类似图 4-3 所示的简单网站。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig3_HTML.jpg](img/464323_1_En_4_Fig3_HTML.jpg)

图 4-3 Angular 5 应用程序

## 深入探讨流水线

**注意**

你可以在 [`https://github.com/Apress/generic-pipelines-using-docker`](https://github.com/Apress/generic-pipelines-using-docker) 找到该项目的源代码。

现在，你已经对本章涉及的示例项目有了一个高层次的概览，是时候探索流水线本身了。在接下来的部分中，我们将探讨驱动流水线行为的配置文件。然后，我们将仔细研究流水线的五个阶段：克隆、构建、测试、归档和部署。最后，我们将一窥完成所有这些工作的构建容器的内部。



