# 2. 入门指南

要开始开发无服务器应用程序，我们需要了解 AWS、Azure 和 Google 的无服务器产品及环境、我们对开发平台和工具包的选择，以及如何为它们设置环境。正如前一章所讨论的，无服务器并不意味着不涉及服务器，而是服务器由不同的第三方提供商托管。一些最流行的无服务器选项提供商包括 AWS、Azure 和 Google。我们将研究无服务器选项在不同提供商之间有何不同。我们还将逐步完成使用 Visual Studio Code、Node.js 和 Postman 进行环境设置的过程。

> **注意**：有许多不同的开发工具、环境和 SDK 可用于开发无服务器应用程序。我们将在本章中介绍其他一些选项，并在后面讨论为什么我们将使用本教程中特定的这些工具。

## 每个提供商提供什么

Amazon Web Services、Microsoft Azure 和 Google Cloud Platform 是无服务器技术领域最流行的三个第三方提供商。在本章中，我们将讨论每个提供商的无服务器选项及其彼此之间的不同之处。这将使你更好地理解各个产品，从而在编写自己的无服务器应用程序时，帮助你在云服务提供商之间做出选择。

### AWS Lambda

亚马逊的无服务器产品是 `AWS Lambda`。`AWS` 是首家提供无服务器计算的主要云服务商，始于 2014 年 11 月。`Lambda` 最初仅支持 `Node.js` 运行时，但现在已支持 `C#`、`Java 8` 和 `Python`。`Lambda` 函数独立于其他资源构建，但需分配给一个 `IAM`（身份与访问管理）角色。该角色包含对 `CloudWatch`（亚马逊的云监控与日志服务）的权限。在 `Lambda` 控制台中，你可以查看函数的各项指标。这些指标会在 `CloudWatch` 门户中保留三十天。图 2-1 展示了可用的 `CloudWatch` 日志指标。

![A451362_1_En_2_Fig1_HTML.jpg](img/A451362_1_En_2_Fig1_HTML.jpg)

图 2-1. `CloudWatch` 中可用的监控日志。如图所示，对于这个 `Hello World` 函数，过去 24 小时内没有任何调用。`CloudWatch` 门户中还能看到更多日志指标。

`AWS Lambda` 函数可以在 `AWS` 控制台中编写；但对于大型项目，不建议这样做。目前，你无法在控制台中看到项目结构，只能看到 `index.js` 文件或处理事件的函数。这使得在控制台内开发变得困难。虽然你可以从控制台导出文件以查看文件结构，但这样又会受限于部署和测试流程。

`Lambda` 内置了 `版本管理` 和 `别名设置` 工具，也可以直接从控制台使用。这些工具允许你为函数创建不同版本，并将这些版本别名关联到不同阶段。例如，如果你有开发、测试和生产环境，你可以将 `Lambda` 函数的特定版本分别别名到各环境，以保持环境隔离。图 2-2 展示了如何为函数版本设置别名。

![A451362_1_En_2_Fig2_HTML.jpg](img/A451362_1_En_2_Fig2_HTML.jpg)

图 2-2. 此图展示了一个始终指向函数 `$Latest` 版本的 `DEV` 别名。`$Latest` 仅表示 `Lambda` 函数的最新版本。

`AWS Lambda` 还能轻松集成环境变量。这些变量可通过键/值对设置，因此你可以在整个函数中使用变量来引用受保护的信息，如 API 密钥、机密信息以及数据库信息。它们还为你提供了一种更好的方式将变量传递给函数，而无需在多处修改代码。例如，如果某个密钥发生变化，你只需在一个地方进行更改。

### Azure Functions

微软在 2016 年的 `Build` 大会上发布了其无服务器产品 `Azure Functions`。尽管比 `AWS Lambda` 晚开发了一年半，`Azure Functions` 在无服务器领域仍是一个强劲的竞争者。`Azure Functions` 支持 `JavaScript`、`C#`、`F#`、`Python`、`PHP`、`Bash`、`Batch` 和 `PowerShell`。

`Azure` 的优势之一在于能够将 `Application Insights` 与函数集成。虽然 `AWS` 也有此能力（即 `X-Ray` 与 `Lambda` 的集成），但有必要指出 `Application Insights` 的强大之处。这款面向开发者的可扩展 `应用程序性能管理` 工具可用于多个平台。它利用强大的监控工具帮助你了解应用程序中潜在的性能弱点。图 2-3 展示了 `Application Insights` 用于实时监控应用程序的情况。

![A451362_1_En_2_Fig3_HTML.jpg](img/A451362_1_En_2_Fig3_HTML.jpg)

图 2-3. `实时指标流` 监控传入请求、传出请求、整体健康状况以及用于处理请求的服务器。你可以查看请求耗时以及请求失败数量。你可以利用这些统计信息来调整函数的内存和响应。

`Azure` 函数的另一个特点是，它们是在资源组内构建的，资源组是用于容纳 `Azure` 解决方案所有相关资源的容器。如何分组和分配资源由开发者决定，但通常将共享同一生命周期的应用程序资源分组是有意义的，这样它们可以一起部署、更新和删除。`Lambda` 函数则是独立组织的。它们不必属于某个资源组，而是可以完全独立于任何其他 `AWS` 资源进行开发。

我们在第 1 章中讨论的无服务器函数的一个潜在限制是对“冷启动”的担忧。`Azure` 函数运行在 `WebJobs` 之上，这意味着函数文件并非仅仅存放在一个压缩包中。它们构建于 `WebJobs` 之上，以便更轻松地托管运行时间长或短的的后端进程。

`Azure` 函数还集成了多种持续部署工具，例如 `Git`、`Visual Studio Team Services`、`OneDrive`、`Dropbox` 以及 `Azure` 自带的编辑器。`Visual Studio Team Services`（原 `Visual Studio Online`）是一款强大的工具，可用于团队协作的函数持续集成。与 `Visual Studio Team Services` 的紧密集成意味着你可以配置与 `Azure` 的连接并非常轻松地进行部署。它还为你提供了现成的免费 `Azure` 函数模板，以进一步加快开发进程。目前，无论是 `AWS` 还是 `Google Cloud` 都不提供这种集成。该集成包括 `Git`、免费的私有仓库、敏捷开发工具、发布管理和持续集成。

### Google Cloud Functions

Google Cloud 于 2016 年 2 月发布了其无服务器产品 `Google Cloud Functions`。目前，Google Cloud 仅支持带有三种触发器的 JavaScript 运行时。

> **注意**：需要牢记的是，在撰写本文时，`Google Cloud Functions` 仍处于 Beta 版本。其许多功能和环境可能会随着服务的发展而发生变化。

`Google Cloud Functions` 自动启用日志记录并将日志写入 `Stackdriver Logging` 工具。日志在 `Stackdriver` 中保留最多三十天，并提供实时洞察以及自定义日志。此外，性能记录在 `Stackdriver Monitoring` 中，而 `Stackdriver Debugger` 允许你调试代码在生产环境中的行为。使用 `Google Cloud Functions`，你还可以使用 `Cloud Source` 仓库直接从 `GitHub` 或 `Bitbucket` 仓库部署函数。这减少了手动通过控制台压缩和上传代码所花费的时间。它还允许你像以前一样继续使用你的版本控制形式。

`Google Cloud Functions` 的一个独特之处在于它与 `Firebase` 的集成。移动开发者可以无缝地将 `Firebase` 平台与他们的函数集成。你的函数可以响应 `Firebase` 生成的以下事件：

- 实时数据库触发器

- `Firebase` 身份验证触发器

- 适用于 `Firebase` 的 `Google Analytics` 触发器

- 云存储触发器

- 云发布/订阅触发器

- HTTP 触发器

`Cloud Functions` 最小化了样板代码，允许你在函数中轻松集成 `Firebase` 和 `Google Cloud`。与 `Firebase` 相关的维护也很少或没有。通过将代码部署到函数中，与凭证、服务器配置以及服务器的配置和供应相关的维护工作就消失了。你还可以使用 `Firebase CLI` 部署代码，并使用 `Firebase` 控制台查看和排序日志。

为了能够在本地运行和测试代码，Google Cloud 提供了一个函数模拟器。这是一个 Git 仓库，允许你在将函数直接部署到 Google Cloud 之前在本地机器上部署、测试和运行。

Google Cloud 平台与 Azure 或 AWS 的一个区别是，其每个服务都严重依赖 API。这类似于 AWS 和 Azure 中使用的软件开发工具包，但更底层。Google Cloud 依赖 API 客户端库来获取服务功能。这些 API 允许你从代码中访问 Google Cloud 平台产品并自动化你的工作流。你可以通过 API 管理器仪表板访问和启用这些 API，如图 [2-4] 所示。

![A451362_1_En_2_Fig4_HTML.jpg](img/A451362_1_En_2_Fig4_HTML.jpg)

图 2-4。

`API Manager Dashboard` 显示所有当前已启用的 API，以及与这些 API 相关的请求、错误、延迟和流量。仪表板统计数据可追溯到三十天前。

## 探索触发器和事件

第 [1] 章概述了触发器和事件以及它们如何融入更广泛的无服务器架构概念。在本节中，我们将研究什么是触发器，它们如何与不同的云提供商以及在现实世界的示例中工作，以及事件如何驱动无服务器函数。

### 什么是触发器？

触发器就是事件。它们是创建事件以唤醒函数并启动响应的服务和 HTTP 请求。触发器通常在函数控制台或命令行界面中设置，并且通常在同一云提供商的环境中创建。一个函数必须恰好有一个触发器。

在 AWS 中，触发器可以是 HTTP 请求或对另一个 AWS 服务的调用。Azure 函数也使用服务触发器，但它们还引入了绑定的概念。输入和输出绑定提供了一种从代码内连接到数据的声明性方式。绑定与触发器不同，作为开发者，你在函数配置中指定连接字符串和其他属性。与触发器不同，绑定是可选的，并且一个函数可以有多个绑定。表 [2-1] 说明了 Azure 为其函数支持的输入和输出绑定。

表 2-1。

Azure 函数的输入/输出绑定

| 输入 | 输出 |
| --- | --- |
|  | HTTP (REST 或 Webhook) |
| Blob 存储 | Blob 存储 |
|  | 事件 |
|  | 队列 |
|  | 队列和主题 |
| 存储表 | 存储表 |
| SQL 表 | SQL 表 |
| NoSQL 数据库 | NoSQL 数据库 |
|  | 推送通知 |
|  | Twilio SMS 短信 |
|  | SendGrid 电子邮件 |

一个将触发器绑定到函数的示例是通过 API 请求写入表。假设我们在 Azure 中有一个存储员工信息的表，每当收到包含新员工信息的 POST 请求时，我们想要向表中添加一行。我们可以使用 HTTP 触发器、Azure 函数和表输出绑定来实现这一点。

通过使用触发器和绑定，我们可以编写更通用的代码，使得函数不依赖于其交互的服务细节。来自服务的事件数据成为我们函数的输入值。将数据输出到另一个服务（例如，向 Azure 表存储中的表添加一行）可以使用函数的返回值来完成。HTTP 触发器和绑定有一个 `name` 属性，该属性作为标识符，用于在函数代码中访问触发器和绑定。

触发器和绑定可以在 Azure Functions 门户的“集成”选项卡中进行配置。此配置反映在函数目录中的 `function.json` 文件中。该文件也可以在高级编辑器中手动配置。图 [2-5] 显示了可配置的输入和输出设置以及集成功能。

![A451362_1_En_2_Fig5_HTML.jpg](img/A451362_1_En_2_Fig5_HTML.jpg)

图 2-5。

可在 Azure 门户中设置和配置的触发器、输入和输出

使用 Azure 中的绑定来配置输出的功能并非每个云提供商都提供，但基于接收触发事件来生成特定输出是一个被其他云提供商所接受的概念，并且符合创建无服务器函数以执行单一操作的理念。

### 云提供商中的触发器

不同的云提供商为其函数提供不同的触发器。虽然其中许多本质上是相同的服务，只是基于提供商的不同名称，但有些是真正独特的。表 [2-2] 显示了我们将要使用的提供商的触发器。

表 2-2。

AWS、Azure 和 Google 的函数触发器

| AWS Lambda | Azure Functions | Google Cloud Functions |
| --- | --- | --- |
| Amazon S3 | Azure 存储 |  |
| Amazon DynamoDB |  |  |
| Amazon Kinesis Stream | Azure 事件中心 |  |
| Amazon 简单通知服务 | 队列和主题 | Google Cloud 发布/订阅触发器 |
| Amazon 简单电子邮件服务 |  |  |
| Amazon Cognito |  |  |
| AWS CloudFormation |  |  |
| Amazon CloudWatch 日志 |  |  |
| Amazon CloudWatch 事件 |  |  |
| AWS CodeCommit |  |  |
| 计划事件 | Azure 计划 |  |
| AWS Config |  |  |
| Amazon Alexa |  |  |
| Amazon Lex |  |  |
| Amazon API Gateway | HTTP (REST 或 WebHook) | HTTP |

## 开发选项、工具包和 SDK

在本节中，我们将介绍可用于开发无服务器应用程序的各种开发选项、工具包和 SDK。具体来说，我们将讨论 TypeScript 与 Node.js、AWS SDK、Azure SDK 和 Google Cloud SDK。

### 搭配 Node.JS 使用 TypeScript

`TypeScript` 是 `JavaScript` 的一个超集，由微软开发，旨在构建一种可编译为 `JavaScript` 的强类型语言。它沿用了当前 `JavaScript` 开发者所熟悉并正在使用的语法。`TypeScript` 可直接编译为 `JavaScript` 代码，这些代码能在任何浏览器的多种 `JavaScript` 引擎（包括 `Node.js`）上运行。

`TypeScript` 使开发者能够构建包含静态检查与代码重构功能的 `JavaScript` 应用程序。图 2-6 展示了一个将 `TypeScript` 编译为 `JavaScript` 的示例。

![A451362_1_En_2_Fig6_HTML.jpg](img/A451362_1_En_2_Fig6_HTML.jpg)

图 2-6.

此图展示了如何使用 `TypeScript` 创建一个 `Create Employee` 函数，以及它如何编译成可用于构建无服务器应用程序的 `JavaScript` 代码。

`TypeScript` 可以通过 `NPM` 或 `Visual Studio` 插件下载。在终端/命令提示符中，您可以使用以下命令安装 `TypeScript`：`npm install –g typescript`。这将为您提供 `TypeScript` 工具的使用权限。在 `Visual Studio` 中，`TypeScript` 是默认包含的；因此，如有需要，我建议此时安装 `Visual Studio Code`。

安装 `TypeScript` 后，您就可以开始编写 `TypeScript` 文件，并可通过命令行进行编译：

```
tsc helloWorld.ts
```

或者在 `Visual Studio` 中构建项目。`TypeScript` 文件编译完成后，您将看到从这些 `TypeScript` 文件生成的 `JavaScript` 文件。

### AWS SDK

软件开发工具包（`SDK`）是用于开发无服务器应用程序的强大工具。`AWS`、`Azure` 和 `Google` 各自拥有一个 `SDK`，开发者可以借此轻松访问和创建各自云平台上的服务。`AWS` 为以下所有编程语言和平台提供了 SDK：

*   Android

*   Browser

*   iOS

*   Java

*   .NET

*   Node.js

*   Ruby

*   Python

*   PHP

*   Go

*   C++

*   AWS Mobile

*   AWS IoT

要安装 `AWS SDK`，只需在命令提示符中输入以下命令：

```
npm install aws-sdk
```

在此之前，您需要先安装 `NPM`。`Node Package Manager` 会为您处理安装事宜，并使您能轻松在项目中调用它。图 2-7 展示了 `AWS SDK` 如何与 `Node.js` 协同工作，以便您的代码能够调用可访问的 `AWS` 服务。

![A451362_1_En_2_Fig7_HTML.jpg](img/A451362_1_En_2_Fig7_HTML.jpg)

图 2-7.

此图说明了 `AWS` 的 `JavaScript SDK` 如何让您无需太多精力即可构建利用 `AWS` 所提供服务的全规模应用程序。

安装`SDK`后，您需要在`Node.js`文件中进行一些配置，以将`AWS`包加载到应用程序中。实现方法是：在您的`JavaScript`文件顶部使用`require`语句。代码应如下所示：

```
var AWS = require('aws-sdk');
```

然后，您就可以使用创建的`AWS`变量以及在此处找到的`API`参考资料，访问各种`AWS`资源：

[`https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html`](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html)

本文档将向您展示如何创建和访问特定服务。以下示例代码展示了如何使用`AWS SDK`在`DynamoDB`中创建一张表。

```
'use strict';
Object.defineProperty(exports, "__esModule", { value: true });
var AWS = require("aws-sdk");
module.exports.CreateTable = (event, context, callback) => {
var dynamodb = new AWS.DynamoDB();
var docClient = new AWS.DynamoDB.DocumentClient();
var params = {
TableName: process.env.TABLE_NAME,
KeySchema: [
{ AttributeName: "LastName", KeyType: "HASH" } //分区键
],
AttributeDefinitions: [
{ AttributeName: "LastName", AttributeType: "S" }
],
ProvisionedThroughput: {
ReadCapacityUnits: 10,
WriteCapacityUnits: 10
}
};
dynamodb.createTable(params, function (err, data) {
if (err) {
console.error("无法创建表。错误 JSON:", JSON.stringify(err, null, 2));
}
else {
console.log("已创建表。表描述 JSON:", JSON.stringify(data, null, 2));
}
});
};
```

在下一章的某些演示中，我们将以类似的方式使用`AWS SDK`。建议您仔细阅读`API`文档，以便更好地理解这些服务是如何创建以及如何在您的应用程序中使用的。

### Azure SDK

与`AWS SDK`类似，`Azure`也提供一个`SDK`，供您在创建`Azure`函数时使用。针对不同工具和平台的可用SDK列表包括：

*   .NET

*   Java

*   Node.js

*   PHP

*   Python

*   Ruby

*   Mobile

*   Media

*   Android

*   iOS

*   JavaScript

*   Swift

*   Windows

由于我们在接下来的演示中将使用`Node.js`运行时来创建应用程序，我们将继续查看在`JavaScript`中使用SDK的示例。您可以通过命令`npm install azure`获取`Azure SDK`。与`AWS`一样，`Node Package Manager`会为您安装`Azure`开发工具包。如果您只想为特定服务安装单个模块，也可以通过`NPM`实现。以下代码展示了如何利用`Azure SDK`在`DocumentDB`中轻松创建数据库：

```
var DocumentClient = require('documentdb').DocumentClient;
var host = 'host';
var key = 'key';
var dbClient = new DocumentClient(host, {masterKey: key});
var databaseDefinition = { id: 'myDatabase' };
//创建数据库
client.createDatabase(databaseDefinition, function(err, database) {
if(err) return console.log(err);
console.log('数据库已创建');
});
```

这段`JavaScript`代码利用`DocumentDB`客户端在`Azure`中创建并实例化一个新的`DocumentDB`数据库。`require`语句从`Azure`中获取模块，并允许您直接从函数中执行多项`DocumentDB`操作。我们将在`Azure`教程中更详细地使用此功能。

### Google Cloud SDK

Google Cloud SDK也支持多种工具和平台：

*   Java

*   Python

*   Node.js

*   Ruby

*   GO

*   .NET

*   PHP

然而，由于Google Cloud Functions目前仅支持Node.js，因此我们将使用适用于Google Cloud的Node.js SDK来实现无服务器应用程序。Cloud SDK具有许多值得进一步解释的特性。

`gcloud`工具负责管理身份验证、本地配置、开发者工作流程以及与云平台API的交互。`gsutil`工具提供了用于管理Cloud Storage存储桶和对象的命令行访问。`kubectl`负责在`gcloud`上编排Kubernetes容器集群的部署和管理。`bq`允许你通过命令行在BigQuery中运行查询、操作数据集、表和实体。你可以使用这些工具通过命令行访问Google Compute Engine、Google Cloud Storage、Google BigQuery以及其他服务。

借助`gcloud`工具，你可以启动并管理为Google Cloud Pub/Sub和Google Cloud Datastore构建的不同Cloud SDK模拟器。这意味着你将能够在本地环境中模拟这些服务，以进行测试和验证。

你还可以通过Cloud SDK安装特定于语言的客户端库。要安装用于Node.js的Cloud SDK，请在终端中输入以下命令：`npm install –save google-cloud`。Google Cloud还建议你安装命令行SDK工具。为此，你可以从此站点安装适用于你机器的特定SDK：`https://cloud.google.com/sdk/docs/`。以下代码演示了如何使用Google Cloud SDK for Node.js将文件上传到云存储。

```
var googleCloud = require('google-cloud')({
projectId: 'my-project-id',
keyFilename: '/path/keyfile.json'
});
var googleStorage = googleCloud.storage();
var backups = googleStorage.bucket('backups');
backups.upload('file.zip', function(err, file) {
});
```

这段JavaScript代码引入了`google-cloud`模块，使你能够在代码中利用和修改不同的Google Cloud服务。虽然这个SDK不像AWS和Azure SDK那样高度集成，但它正在不断成长，并可用于创建和部署函数以及其他服务。

## 本地开发 vs. 使用控制台

你应该如何开始开发你的无服务器应用程序？是在本地构建然后部署到云提供商，还是在云提供商的控制台内构建？或者两者混合？本节将讨论在本地和提供商环境中开发的最佳实践和选项。

### 本地开发

本地开发通常是更可取的方式，因为这意味着你可以使用自己习惯的工具、IDE和环境。然而，本地开发的一个棘手之处在于，如何将函数打包并部署到云上，以便你可以将更少的时间花在弄清楚这个问题上，而将更多的时间花在代码逻辑上。了解项目结构和测试的最佳实践有助于加快开发过程，同时仍然让你能够使用自己的工具进行开发。

对于AWS Lambda函数，务必记住处理函数必须位于ZIP文件夹的根目录。当函数被触发时，AWS会在此位置查找并执行你的函数。以强制执行此执行规则的方式构建项目是必要的。对于本地测试，NPM包`lambda-local`允许你创建和存储测试事件，在花时间部署到AWS之前，你可以在本地对你的函数执行这些测试事件。如果你没有使用能为你自动执行部署的框架，那么使用像`lambda-local`这样的包是首选。

Azure 也提供了一个 NPM 包，可以在本地测试你的函数。`Azure Functions Core Tools` 是 `Azure Functions` 运行时的本地版本，允许你在本地创建、运行、调试和发布函数。

> **注意**
>
> Azure NPM 包目前仅适用于 Windows。

Visual Studio 提供了用于 Azure 函数的工具，这些工具提供模板、运行和测试函数的能力，以及直接发布到 Azure 的方法。这些工具相当高级，并且为你提供了现成的诸多功能。这些工具的一些局限性包括：IntelliSense 功能受限、无法在目标位置删除额外文件，以及无法在文件资源管理器之外添加新项目。

Google Cloud 发布了一个云函数本地模拟器的 Alpha 版本。该模拟器当前允许你在本地运行、调试和部署函数，然后再直接部署到云上。

## 函数和资源的部署

从本地环境部署到云环境有多种选择。使用 `Serverless Framework` 是一种首选方法，因为它会构建特定于提供商的精简部署包，从而你可以使用它们在任意账户中构建相同的应用程序。它也是首选，因为它允许你同时创建依赖服务和安全策略。

从本地环境部署到云的另一种选择是使用提供商的命令行界面。`AWS`、`Azure` 和 `Google Cloud` 都提供了 CLI 工具，你可以安装并利用它们来创建和部署各种服务。如果你安装了 Python 和 `pip`，可以使用以下命令安装 `AWS CLI`：

```
pip install --upgrade --user awscli.
```

CLI 安装完成后，你可以使用以下命令配置你的 `AWS CLI` 账户：

```
aws configure
```

该配置的文档可以在以下地址找到：`http://docs.aws.amazon.com/cli/latest/userguide/installing.html`

此配置将要求你提供 `AWS` 访问密钥 ID、`AWS` 秘密访问密钥、默认区域名称和默认输出格式。配置好这些值后，你就可以使用 CLI 来创建和配置你的 `AWS` 服务。有关服务和 CLI 命令的完整列表，请访问 `https://docs.aws.amazon.com/cli/latest/reference`。

`Azure` 也提供了一个命令行界面以及 `PowerShell` 命令来管理和部署你的 `Azure` 资源。要使用 `bash` 命令安装 `Azure CLI`，请使用：

```
curl -L https://aka.ms/InstallAzureCli | bash
```

Azure 还发布了 Cloud Shell，这是一个交互式的、可通过浏览器访问的 shell，用于管理 Azure 资源。Cloud Shell 可以从 Azure 门户启动，它允许你获得一种可通过浏览器访问的 shell 体验，而无需自行管理或配置机器。这使你可以轻松地为资源创建和管理 Azure 脚本。要开始使用 Cloud Shell，我建议按照微软在 `https://docs.microsoft.com/en-us/azure/cloud-shell/quickstart` 提供的教程进行操作。

Google Cloud 也利用了 Cloud Shell 中的 CLI，允许你访问和部署本地资源。这使你无需在本地安装 Cloud SDK 或其他工具即可管理项目和资源。要使用 Google Cloud Shell，你只需从控制台启用它即可。启动 Cloud Shell 的方式与你为 Azure 启动的方式类似，只需在控制台中启用它。图 2-8 显示了启用 Cloud Shell 的示例。

![A451362_1_En_2_Fig8_HTML.jpg](img/A451362_1_En_2_Fig8_HTML.jpg)

图 2-8.

Google Cloud Shell 通过点击右上角的 shell 图标启用；然后它会在底部的 shell 屏幕中运行

你可以使用这些工具中的任何一种来开发和配置你的无服务器函数及关联资源。为了保持一致，我们将使用 Serverless Framework，我们即将探索的三个提供商都可以使用它。

### 在云端控制台中进行开发与测试

在云端控制台中开发函数通常比本地开发更具挑战性。在控制台开发的一个优点是无需担心函数部署问题，只需测试和保存即可。Azure 允许您浏览项目结构并在控制台中进行修改。AWS 允许您查看处理程序文件，前提是您的部署包不能太大，以便能够进行内联编辑。Google Cloud 也对较小的部署包提供内联编辑功能。

各家云服务提供商还允许您指定测试用例，这些用例可以存储起来，用于在修改函数时进行测试。它们还提供了本地环境未必具备的监控和日志记录功能，这为开发者提供了深入了解函数及其对不同事件响应情况的历史记录。

在云提供商环境中设置触发器也可能更简单。AWS、Azure 和 Google 都让在控制台内为函数分配触发器变得非常容易。它们还提供了模板化的测试用例，可以直接用来测试函数。随着这些提供商的无服务器平台功能和性能不断增强，我可以预见在控制台中开发将变得越来越普遍。目前，首选方法仍是使用本地工具和 IDE 进行开发，并依赖高级部署工具在云端进行部署和测试。这也可能由您的业务规模决定。例如，大型企业可能更倾向于使用原地开发环境，而个人开发时则可以在控制台中不受约束地进行创建。

## 工具

本节将介绍用于在 AWS、Azure 和 Google Cloud 中开发和部署无服务器函数的各种工具。这些工具包括作为 IDE 的 Visual Studio Code、作为运行时的 Node.js，以及用于测试 API 和触发函数的 Postman。

### 安装 VS Code 或选择您的 IDE

Visual Studio Code 是我的首选 IDE，因为它易于使用、内置洞察功能且支持跨平台。它还可以安装在 Windows 或 Mac 上，这是一个很棒的特性。在接下来的教程中，我将使用 VS Code 进行工作；因此，尽管您完全可以使用自己的 IDE，但在相同的环境中操作可能会更轻松。要下载 VS Code，请访问 [`https://code.visualstudio.com/`](https://code.visualstudio.com/) 并为您的机器下载相应版本。

### Node.js

Node.js 是唯一受所有三大云提供商支持的运行时，因此我们也将使用 Node 来创建函数。除了是唯一完全受支持的运行时之外，Node 还是一个事件驱动的、可扩展的 JavaScript，非常适合构建轻量级、可扩展的函数。

要安装 Node，请访问 [`https://nodejs.org/en/download/`](https://nodejs.org/en/download/) 并找到与您的机器兼容的安装程序。下载安装程序所需时间很短，然后按照其步骤完成 Node 的安装。图 2-9 显示了 Node.js 的下载选项。

![A451362_1_En_2_Fig9_HTML.jpg](img/A451362_1_En_2_Fig9_HTML.jpg)

图 2-9. Node.js 下载页面允许您下载适用于 Windows 或 Mac 平台的 Node。它还允许您选择安装方法和软件包。

安装 Node.js 后，打开终端（Mac）或命令提示符（Windows），运行命令 `node -v` 来确认安装是否成功。图 2-10 显示了结果。

![A451362_1_En_2_Fig10_HTML.jpg](img/A451362_1_En_2_Fig10_HTML.jpg)

图 2-10. 此终端命令确认我确实已安装 Node。`-v` 标志表示版本，因此返回的响应是我安装的 Node 版本。

如果 Node 安装正确，您应该会得到一个显示版本的响应。请确保您的版本至少是 v0.10.32。如果不是，请返回 Node 安装页面获取更新的版本。

现在我们已经安装了 Node，可以开始在我们的无服务器演示中使用它了。为了进一步了解 Node.js 是什么以及它是如何工作的，图 2-11 演示了它如何在底层运行以支持数千个并发连接。

![A451362_1_En_2_Fig11_HTML.jpg](img/A451362_1_En_2_Fig11_HTML.jpg)

图 2-11. 来自 `havlena.net` 的此图展示了 Node.js 通过其单线程方法建立的并发性。

Node.js 的事件驱动结构及其即时处理能力使其成为无服务器应用程序、聊天应用程序、代理和实时应用程序的理想运行时。与无服务器函数类似，Node 不适用于长时间运行的、CPU 密集型操作。

### Postman

Postman 是我们在整个教程中将使用的另一个便捷工具。Postman 是一个跨平台的图形用户界面，使测试您的 API 变得异常简单。要下载它，请访问 [`https://www.getpostman.com/`](https://www.getpostman.com/) 并点击适合您机器的安装包。图 2-12 显示了安装后的 Postman 应用程序界面。

![A451362_1_En_2_Fig12_HTML.jpg](img/A451362_1_En_2_Fig12_HTML.jpg)

图 2-12. 此图展示了 Postman 应用程序及其内部可以完成的所有操作。

Postman 允许您保存请求，以便下次想要测试时可以轻松访问。要访问 API，您需要指定方法、端点以及任何参数，然后点击“发送”。这将调用 API 并返回它从 Postman 获取到的任何信息。

我们将在本书中使用此工具来触发通过 API 请求执行的函数。Postman 会将请求的结果反馈到应用程序的“响应”（Response）部分。

## 环境设置

在本书的剩余部分，我们将使用 AWS、Azure 和 Google Cloud 逐步完成几个函数示例。为了实现这一目标，我建议使用一套工具，以确保整个教程中的开发环境保持一致。我将使用 Visual Studio Code 作为 IDE，使用通过 Node 包管理器（NPM）管理的 Node.js 运行时，以及使用 Serverless Framework 来部署我们的函数。

### 导航 VS Code

Visual Studio Code 是一款轻量级 IDE，内置了 Git、智能感知、调试和扩展功能。智能感知不仅提供语法高亮和自动补全，还能根据变量类型、函数定义和导入的模块实现智能补全。在编写函数时即可使用智能感知。要查看项目结构并在文件间导航，请点击 VS Code 左上角的资源管理器工具。图 2-13 展示了资源管理器工具中的基本项目结构。

![A451362_1_En_2_Fig13_HTML.jpg](img/A451362_1_En_2_Fig13_HTML.jpg)

图 2-13.

此图展示了资源管理器视图，你可以在其中浏览项目并在工作区中编写函数

内置的 Git 使得直接在 Visual Studio Code 中初始化仓库和使用所有 Git 命令变得轻而易举。图 2-14 展示了内置的 Git 组件。

![A451362_1_En_2_Fig14_HTML.jpg](img/A451362_1_En_2_Fig14_HTML.jpg)

图 2-14.

内置的 Git 组件允许你初始化仓库、提交和推送更改，以及跟踪分支。VS Code 底部的蓝色横条会显示你当前所在的分支，并展示该分支的任何警告或错误

Visual Studio Code 还提供了一个调试组件，帮助你将配置添加到项目中，以便逐步执行和调试代码。图 2-15 展示了调试组件及其新建的配置。

![A451362_1_En_2_Fig15_HTML.jpg](img/A451362_1_En_2_Fig15_HTML.jpg)

图 2-15.

调试工具包括断点、配置、可跟踪的变量区域、调用堆栈和监视日志

VS Code 还提供了一个扩展区域，允许你安装并向项目添加不同的扩展。我们将用到的一个扩展是用于支持 Node Package Manager 的 `npm` 扩展。现在，我们可以通过导航到扩展组件并在市场中搜索 NPM 来安装此扩展。图 2-16 演示了如何定位 NPM 扩展。

![A451362_1_En_2_Fig16_HTML.jpg](img/A451362_1_En_2_Fig16_HTML.jpg)

图 2-16.

我们想要安装以设置环境的 NPM 扩展可以在市场中找到。你可以通过点击“安装”选项来安装它。

扩展会提供详细信息、更新日志、依赖关系以及它们的使用示例。为了后续教程的需要，我们将继续安装 NPM 扩展——它允许在代码中运行命令，以及为 VS Code 提供支持的其他扩展。

### Node Package Manager：作用与使用方法

Node Package Manager 是 JavaScript 的包管理器，因此我们将把它与 Node.js 应用程序一起使用，以安装完成项目所需的各种包。NPM 具有强大的协作性，允许你安装、共享和分发代码。NPM 包含诸如 `gulp`、`grunt`、`bower`、`async`、`lodash` 和 `request` 等包。

NPM 与 Node 一同安装，因此我们可以直接使用终端/命令提示符来检查 NPM 是否确实已安装。使用命令 `npm –version` 查看是否已安装 `npm`。图 2-17 显示了终端的响应，表明我安装的 `npm` 版本。

![A451362_1_En_2_Fig17_HTML.jpg](img/A451362_1_En_2_Fig17_HTML.jpg)

图 2-17.

npm 版本返回 4.2.0，表明我确实已安装 NPM

### Serverless Framework

如第 1 章所述，Serverless Framework 是一个强大的部署和开发工具。随着其与 Google Cloud Functions 集成的新版本发布，它正成为云函数开发中不可或缺的一部分。我们将使用 NPM 来安装 Serverless。在终端/命令提示符中输入以下命令：

```


npm install –g serverless

这将在你的机器上全局安装 Serverless。这样，当我们之后创建不同的函数项目时，就可以快速轻松地创建新服务并使用 Serverless 进行部署。在此之前，更多信息请参阅 [`https://serverless.com/framework/docs/`](https://serverless.com/framework/docs/)，它提供了关于我们涵盖的每个云提供商的 Serverless 文档。

### 组织你的开发环境

组织开发环境有多种方式；然而，由于我们将使用三个不同的云提供商开发无服务器应用程序，最合理的方式是按提供商进行组织，然后演示如何开发一个与提供商无关的项目。

首先，我建议设置一个 Git 仓库或某种版本控制系统。你可以通过在 [`http://www.github.com`](http://www.github.com) 上注册免费账号来在 GitHub 上存储代码。我创建了一个名为 Serverless 的仓库，并在其中创建了三个项目（AWS、Azure 和 Google）。我在每个项目中都初始化了一个 serverless framework 项目。在你的 AWS 项目文件夹中，运行以下命令：

```
serverless create --template aws-nodejs --path aws-service.
```

该模板定义了您所使用的云提供商及其运行时。路径则定义了所创建服务的名称。我选择将我的服务命名为 `aws-service`。创建服务后，我们需要在服务内部安装项目依赖项。导航到服务目录并运行以下命令：

```
npm install
```

正如我们之前所见，Node Package Manager 会读取 Serverless 提供的 `package.json` 文件，并安装所有列出的依赖项。图 2-18 展示了 Serverless Framework 开箱即用的项目结构。

![A451362_1_En_2_Fig18_HTML.jpg](img/A451362_1_En_2_Fig18_HTML.jpg)

图 2-18.

Serverless Framework 会在安装时创建一个 `package.json` 文件、一个示例 `handler.js` 文件和一个 `serverless.yml` 文件

在同一个仓库中，我们还将为 Azure 和 Google 项目安装 Serverless。对于 Azure，我们输入命令：

```
serverless create --template azure-nodejs --path azure-service.
npm install
```

这与我们在 AWS 上所做的相同。如果你在 Visual Studio Code 中打开你的 Azure 项目，你应该会看到相同的项目结构（`handler.js`、`serverless.yml`、`package.json` 和 `node_modules`）。我们将对 Google 项目做同样的操作。

```
serverless create --template google-nodejs --path google-service.
npm install
```


图 2-19 展示了包含三个云提供商的已完成项目骨架。在接下来的三章中，我们将使用 `serverless.yml` 文件在每个提供商的环境中部署我们的无服务器函数。

![A451362_1_En_2_Fig19_HTML.jpg](img/A451362_1_En_2_Fig19_HTML.jpg)

图 2-19.

此图展示了三个提供商各自项目中的极简项目结构

此项目结构也可以从 [`https://github.com/mgstigler/Serverless.git`](https://github.com/mgstigler/Serverless.git) 克隆。

## 本章小结

在本章中，我们涵盖了开始构建无服务器函数所需了解的所有内容。我们已设置好工具和环境，并了解了触发器、事件和函数如何协同工作以生成可扩展的、基于事件的应用程序。在下一章中，我们将通过一些使用 AWS Lambda 构建函数的示例进行实践。

# 3. Amazon Web Services

在本章中，我们将利用亚马逊云服务（AWS）创建几个无服务器应用。我们将使用`Lambda`创建一个由我们构建的测试用例触发的 Hello World 函数。我们还将使用 API Gateway 资源和方法，通过 RESTful HTTP 请求触发一个`Lambda`函数，该函数将从`DynamoDB`返回数据。最后，我们将探索一个触发的存储应用，该应用能够使用`Lambda`函数调整上传到亚马逊`S3`服务的图片大小。到本章结束时，我们将拥有三个无服务器应用，并积累使用多项 AWS 服务的经验。

**注意：** `DynamoDB`是亚马逊的 NoSQL 云数据库服务。我们将使用它和`S3`（简单存储服务，亚马逊的块存储）来体验两种不同的存储选项及其在无服务器应用中的位置。

## 探索用户界面

在开始编写应用之前，我们先了解 AWS 用户界面及其导航方式、各种定价选项以及`Lambda`门户。在`http://www.console.aws.amazon.com`登录控制台后，你的主页将显示一个 AWS 服务列表。图 3-1 展示了 AWS 提供的所有服务。

![A451362_1_En_3_Fig1_HTML.jpg](img/A451362_1_En_3_Fig1_HTML.jpg)

*图 3-1。*

AWS 提供了涵盖不同主题和功能的多项服务，包括计算、存储、数据库和应用服务。我们可以通过顶部的**服务**标签页访问这些服务。我们还可以通过点击导航栏上的图钉图标，将常用服务固定起来。我固定了最常用的服务以便快速访问。

### 导航

除了访问 AWS 服务外，我们还可以通过门户访问 AWS 资源组。资源组是共享一个或多个标签的资源的集合。资源组有助于保持项目服务的分离和组织。可以轻松通过顶部的**资源组**标签页创建资源组。你也可以通过右侧面板创建资源组。

**服务**标签页允许你搜索和排序在主页上看到的服务。AWS 还提供了**其他资源**来帮助你入门 AWS，以及右侧面板上的**服务健康**检查，让你在登录时就能查看服务的运行状况。顶部横幅中的铃铛图标提供 AWS 发出的警报。这些警报会告知你任何未解决的问题、任何未来的计划变更以及任何其他通知。

在用户名下，你可以访问账户、组织、账单仪表盘、组织以及退出登录。图 3-2 显示了这些选项及其访问位置。我们将在本章的**定价**部分更详细地探讨账单仪表盘。AWS Organizations 允许你在 AWS 云中跨多个账户集中应用基于策略的控制。你可以将所有 AWS 账户整合到一个组织中，并将所有 AWS 账户安排到不同的组织单元中。

![A452362_1_En_3_Fig2_HTML.jpg](img/A452362_1_En_3_Fig2_HTML.jpg)

*图 3-2。*

你的用户名和账户信息都可以直接从门户主页访问。你可以在此管理所有账户设置和账单信息。

用户名右侧的区域允许你选择正在使用的亚马逊区域。区域名称如下：

*   美国东部（俄亥俄）
*   美国东部（弗吉尼亚北部）
*   美国西部（加利福尼亚北部）
*   美国西部（俄勒冈）
*   加拿大（中部）
*   亚太地区（孟买）
*   亚太地区（首尔）
*   亚太地区（新加坡）
*   亚太地区（东京）
*   欧洲（法兰克福）
*   欧洲（爱尔兰）
*   欧洲（伦敦）
*   南美洲（圣保罗）

你选择的区域将成为控制台中的默认区域。某些服务只在特定区域可用。因此，如果在浏览控制台时找不到要找的资源，请尝试选择创建该资源的区域。美东是默认区域，所以我建议先在那里查找。

AWS 还提供**支持**服务，其中包括**支持中心**、**论坛**、**文档**、**培训**和**其他资源**。这些对于学习新服务和获得新服务的实践体验非常有用。文档提供了**入门**指南，其中包含示例、SDK 和工具、资源以及 AWS 服务示例。在开始使用新服务时，这非常有帮助。

### 定价

在第 1 章中，表 1-1 展示了 AWS 的`Lambda`定价与 Azure 和 Google Cloud 的对比，但现在你将了解如何在账户下导航到**账单管理控制台**，以帮助管理成本。在用户名下，选择**账单和成本管理仪表盘**。这将带你进入一个类似图 3-3 的页面。

![A452362_1_En_3_Fig3_HTML.jpg](img/A452362_1_En_3_Fig3_HTML.jpg)

*图 3-3。*

你的**账单和成本管理**仪表盘提供了按月度、按服务以及作为预测的成本概览。

AWS 让你在管理服务成本、付款方式、生成报告和查看账单方面拥有很多可访问性。所有这些功能都可以通过左侧面板上的**账单**仪表盘获得。**账单**选项允许你按月筛选 AWS 账单。它提供了这些账单的历史记录以及 CSV 导出选项。图 3-4 展示了这一功能。

![A452362_1_En_3_Fig4_HTML.jpg](img/A452362_1_En_3_Fig4_HTML.jpg)

*图 3-4。*

**账单**部分允许你筛选账单并根据日期查看它们。

另一个重要的账单功能是**合并账单**，它允许你在一个主账户下处理多个账户。它与 AWS Organizations 配合使用，可以创建多个组织、在这些组织中组织账户，并对这些组织应用策略。对于拥有多个项目的大型公司来说，这是一个很好的用例。使用组织和合并账单，你可以将 AWS 应用和资源完全相互分离，而不是使用资源组和标签。

另一个解决方案是在账单控制台中设置账单警报。当你的账户达到你设定的特定金额或资源量时，账单警报会向你发送电子邮件通知。我曾犯过一个错误，以为免费套餐中的所有服务都是免费的，结果在启动了多个`RDS`实例和`EC2`实例后，收到了一笔相当高的账单。从那以后，我设置了账单警报，以便在费用超过 1 美元时通知我。

### Lambda

您可以通过顶部`Services`选项卡下的`Computing`访问 Lambda 控制台。Lambda 仪表盘可以查看函数数量、总代码存储量、过去 24 小时的账户级指标，以及 Lambda 的新功能。图 3-5 为您提供了 Lambda 仪表盘的概览。

![A451362_1_En_3_Fig5_HTML.jpg](img/A451362_1_En_3_Fig5_HTML.jpg)

图 3-5. Lambda 仪表盘展示您所有函数的概览

`Functions`区域是您访问和创建 Lambda 函数的地方。图 3-6 展示了`Functions`界面。

![A451362_1_En_3_Fig6_HTML.jpg](img/A451362_1_En_3_Fig6_HTML.jpg)

图 3-6. Lambda 函数屏幕以高层次的视图展示您所有函数。您可以点击某个函数来访问其代码、测试事件和配置。

随着我们开始创建 Lambda 函数，我们将更详细地探索 Lambda 门户及其所有功能。但在创建函数之前，我们需要配置 IAM（身份和访问管理）。需要注意的是，使用函数并不要求必须设置 IAM 服务，但我们将遵循最佳实践，并且遵循接下来的几个步骤对您最为有利。我们稍后会深入探讨需要使用 IAM 来整合不同服务的更高级示例。

## 安全 IAM

IAM 服务是 AWS 中一个极其重要且集成度高的服务。IAM 允许您分配用户、角色和策略，以帮助保护您的 Amazon 资源安全。

### IAM 控制台

IAM 控制台位于`Services`和`Security, Identity, and Compliance`下。控制台为您提供仪表盘、组、用户、角色、策略、身份提供商、账户设置、凭证报告和加密密钥。从仪表盘（图 3-7）中，您可以访问用户的登录链接。非管理员用户通过此链接进行登录。它还为您提供了 IAM 资源的概览，包括用户、组、客户管理策略、角色和身份提供商的数目。

![A451362_1_En_3_Fig7_HTML.jpg](img/A451362_1_En_3_Fig7_HTML.jpg)

图 3-7. IAM 仪表盘为您提供所有 IAM 资源的概览，以及建议您完成的五个安全步骤

首先，完成`Security Status`控制台中列出的五个步骤非常重要：删除您的根访问密钥、为根账户激活 MFA（多因素认证）、创建独立的 IAM 用户、创建用于权限分配的组以及应用 IAM 密码策略。遵循这些步骤，可以确保您的 IAM 设置得到妥善保护，以便您开始创建用户和角色。

### 角色、策略和用户

角色、策略和用户是您为人员、服务和资源设置权限的手段。角色在`Roles`选项卡下创建，允许您创建带有预设策略的角色。这些角色可以分配给用户和服务。例如，如果我有一组开发人员，希望他们能够编辑和访问 Lambda 及服务，但不能访问根账户信息，我可以创建一个名为`Developers`的角色。

创建角色后，我可以在其上分配特定的策略。策略决定了角色对某项服务的访问权限程度。图 3-8 展示了包含所有预配置策略的`Policy`控制台。您也可以选择创建自己的策略。

![A451362_1_En_3_Fig8_HTML.jpg](img/A451362_1_En_3_Fig8_HTML.jpg)

图 3-8. `Policies`区域允许您创建和分配策略。附件描述了与策略关联的实体（用户和服务）。

策略描述了对特定服务允许的访问权限程度。例如，`AdministratorAccess`策略授予您对所有服务的所有资源的完全访问权限。

`Users`窗口允许您向 AWS 添加用户。他们拥有自己的登录凭据以及您分配给他们的任何角色和策略。用户通过访问密钥和密码访问控制台，这些密钥和密码可以通过 CSV 下载或直接发送给他们。您可以通过默认密码以及与其用户登录相关的所有密码策略来确定他们的使用期限。

您还可以将用户添加到组。组可以简化权限管理。如果您有一组用户都希望拥有管理员访问权限，可以将他们添加到一个组，这样所有组策略将统一应用。就我们的无服务器应用程序而言，我们不会分配用户或组，但当您与更多人群构建更大规模的应用程序时，请记住这些可能性。

### 用于 Lambda 的角色

AWS 要求您为 Lambda 函数分配一个角色。这些角色在不同的 Lambda 函数之间可能不同，因为它们需要访问不同的 AWS 服务。不过，为了开始我们的 Hello World 函数，我们将创建一个可以分配给我们的函数的 AWS Lambda 角色。

在`Roles`选项卡中，我们将点击`Create New Role`选项。我们将角色命名为`lambda_basic_execution`。在权限部分，我们将附加`AWSLambdaExecute`策略。如果您查看此策略，可以看到附加给它的确切权限。该策略允许完全访问`CloudWatch`以记录我们的函数日志，并提供对`AWS S3`的读写访问。图 3-9 展示了创建后角色的样子。

![A451362_1_En_3_Fig9_HTML.jpg](img/A451362_1_En_3_Fig9_HTML.jpg)

图 3-9. 该角色已附加了`AWSLambdaExecute`策略。您可以查看策略了解附加的权限，也可以根据需要进行更多的策略附加。

控制台顶部的`Role ARN`是 Amazon 资源名称。这是唯一标识我们刚创建的角色的名称。当我们创建第一个函数时，我们将为我们的 Lambda 分配此角色，使其获得该附加策略中指定的所有权限。

## 您的第一个代码

现在我们已经设置好 IAM 角色，并且对浏览 AWS 控制台有了良好的感觉，我们可以开始编写第一个代码了。这个 Hello World Lambda 函数将让我们获得创建 Lambda 函数、为其分配角色、创建测试事件、执行它以及稍后在`CloudWatch`中查看日志的经验。

### Hello World

我们将从在 Lambda 控制台中创建一个新函数开始。点击 **创建 Lambda 函数** 后，你会看到一个蓝图选项列表（图 3-10）。这些蓝图为你提供了一个 Lambda 框架，你可以编辑它来完成所需的功能。首先，我们只需选择一个空白函数。

![A451362_1_En_3_Fig10_HTML.jpg](img/A451362_1_En_3_Fig10_HTML.jpg)

图 3-10.

AWS 为各种运行时和触发器提供了许多蓝图选项。如果你对某个特定的运行时或服务不熟悉，浏览这些蓝图会很有帮助。

**注意：** 蓝图会根据你选择的语言而变化。例如，Node.js 函数对应的蓝图与 C# 函数对应的蓝图会有所不同。

选择空白函数后，接下来需要配置我们的函数。这包括指定函数名称、描述、运行时、处理程序和角色。名称不需要全局唯一，只需在你的函数范围内唯一即可。我将函数命名为`hello-world`，并为其添加了描述和 Node.js 6.10 运行时。AWS 还允许你以内联方式编辑代码或上传压缩包。由于这个函数简单且小巧，我们可以直接内联编辑。图 3-11 展示了你的配置应呈现的样子。

![A451362_1_En_3_Fig11_HTML.jpg](img/A451362_1_En_3_Fig11_HTML.jpg)

图 3-11.

对于这个函数，我们只需让它返回 “Hello from Lambda”。

`exports.handler` 定义为函数处理程序。它接收一个事件（触发器）、上下文和回调，我们将用回调来表示函数执行完毕。我们的回调目前返回 “Hello from Lambda”。接下来我们需要配置处理程序和角色。我们暂时将环境变量、标签和高级设置留空，但你可以自行查阅。我们的处理程序是 `index.handler`，角色是之前创建的 `lambda_basic_execution` 角色。配置完成后（图 3-12），我们可以继续创建函数。

![A451362_1_En_3_Fig12_HTML.jpg](img/A451362_1_En_3_Fig12_HTML.jpg)

图 3-12.

**继续之前**，请确保你的 Lambda 函数处理程序和角色与此类似。

接下来，我们将讨论测试和执行函数。目前我们不会设置触发器，因为那需要配置触发器。我们只是想看看执行中的 Lambda 是什么样子、如何创建以及如何访问日志。

### 测试

要在控制台中测试我们的 Lambda 函数，可以使用 **配置测试事件** 操作。在函数内部，点击 **Actions**，你会看到可以对 Lambda 执行的一系列操作：

-   配置测试事件
-   发布新版本
-   创建别名
-   删除函数
-   导出函数

我们将配置一个测试事件。在输入测试事件中，AWS 提供了几个事件模板。你可以随意浏览这些模板，查看不同传入事件的样子。我们将使用 **Hello World** 事件，如图 3-13 所示。该事件仅提供了一些键和变量的 JSON。

![A451362_1_En_3_Fig13_HTML.jpg](img/A451362_1_En_3_Fig13_HTML.jpg)

图 3-13.

AWS 提供的示例测试事件模板。我们将保存并测试此事件。

由于我们的 Lambda 并未针对特定事件进行任何配置，因此只需触发测试事件，就能获得 “Hello World” 响应。测试事件的工作方式与触发器相同，它会促使 Lambda 函数执行并响应传入的事件。你有 **保存** 和 **保存并测试** 两个选项。使用 **保存** 按钮时，函数不会运行。**保存并测试** 会保存函数并使用提供的测试用例进行测试。这就是事件驱动架构的实际应用。图 3-14 展示了 **执行结果**、**摘要** 和 **日志输出**。

![A451362_1_En_3_Fig14_HTML.jpg](img/A451362_1_En_3_Fig14_HTML.jpg)

图 3-14.

一次带有日志记录的成功执行。

执行结果展示了我们指定 Lambda 执行的操作。由于我们只指定了一个包含字符串的回调，因此收到的就是那个字符串。摘要显示了执行时长、计费时长以及配置的资源量。这对于进一步配置函数很重要。如果你的 Lambda 只使用了这么多内存，那么在配置中调整它是件好事，可以限制不必要的空间和费用。

我们还能看到日志的输出。即使没有显式记录日志，我们也得到了包含请求 ID 和运行版本的执行 **开始** 信息、请求的 **结束** 信息以及最终报告。以下是我们为 “Hello World” 函数运行的代码：

```
exports.handler = (event, context, callback) => {
    callback(null, "Hello from Lambda");
};
```

exports.handler = (event, context, callback) => {
    callback(null, JSON.stringify(event));
};
```

现在我们已经演示了函数执行，接下来把它改成重复返回传入的事件。图 3-15 展示了更新后的 Lambda 函数。

![A451362_1_En_3_Fig15_HTML.jpg](img/A451362_1_En_3_Fig15_HTML.jpg)

图 3-15.

这里函数利用传入的事件进行输出。

为了改进这个 “Hello World” 函数，尝试解析事件并对其部分内容做出响应。同时，加入内联日志记录，你可以在日志输出和 CloudWatch 中查看它们。

**提示：** 无论你是否使用控制台，插入许多 `console.log` 语句都极其有用。这些语句能让你看到代码中实际发生的情况以及输入输出的数据，其输出会直接发送到 CloudWatch。

### CloudWatch

现在，我们将查看 CloudWatch，了解日志记录发生的位置以及函数开箱即用的所有指标。在日志输出部分，导航到 **点击此处** 选项。这将带我们进入 CloudWatch 门户，函数日志就保存在那里。图 3-16 显示了我在本练习中之前进行的两次执行。

![A451362_1_En_3_Fig16_HTML.jpg](img/A451362_1_En_3_Fig16_HTML.jpg)

图 3-16.

你的 Lambda 的 CloudWatch 日志组保存了执行流。你还可以点击特定的流，查看该时间范围内的日志。

这些日志有助于分析和监控函数的执行情况。除了 CloudWatch，Lambda 函数控制台中还有一个 **监控** 标签页，它提供了函数执行和输出的高层概览。要深入查看日志，请点击其流。这将为你提供该次执行的完整详细日志。图 3-17 展示了我 “Hello World” 函数的执行情况。

![A451362_1_En_3_Fig17_HTML.jpg](img/A451362_1_En_3_Fig17_HTML.jpg)

图 3-17.

打开的流为你提供了详细的 UTC 时间和消息。你可以查看特定流中最多一周前的日志。

现在我们已经熟悉了 Lambda 控制台、测试事件和 CloudWatch，接下来将使用环境变量来扩展我们的 “Hello World” 函数。

“Hello World” 函数的代码可以在 [`https://github.com/mgstigler/hello-world.git`](https://github.com/mgstigler/hello-world.git) 找到。

## 环境变量

为了扩展我们的 “Hello World” 函数，我们将介绍环境变量：它们是什么、如何使用以及在 AWS 中如何配置。

### 什么是环境变量

环境变量是在无服务器应用中全局设置的变量。它们被赋予一个键（key）和一个值（value）。值是实际变量的内容，而键则是该变量在整个应用中使用的名称。环境变量的好处在于既保证了安全性，又提升了易用性。

与其将 API 密钥和各种访问信息分散在代码中，不如将实际的安全变量赋给环境变量，以便匿名使用。此外，如果你知道某个变量会被重复使用，将其设置为环境变量后，就无需重新声明，即可在整个项目中访问它。这还允许你在一处进行快速修改。

为了了解环境变量的使用方法，我们将在 Hello World 应用程序中实现它们。

### 在 Hello World 中使用环境变量

我们将创建一个环境变量，其键为 `provider`，值为 `AWS`。这也展示了一种最佳实践：将提供商逻辑与代码分离，以防止供应商锁定。虽然在这个例子中我们只使用了值 `AWS`，但将来它可能用于表示不同的服务。例如，如果我们知道要访问一个数据库，我们可以使用键 `DB_Host`，并将值设置为 AWS 数据库主机名。如果我们选择迁移到其他云提供商，这将使其易于配置。图 3-18 展示了我们配置环境变量的位置和方式。

![A451362_1_En_3_Fig18_HTML.jpg](img/A451362_1_En_3_Fig18_HTML.jpg)

图 3-18.

您可以在 AWS Lambda 控制台中配置环境变量

现在，我们可以在代码中访问这个环境变量。图 3-19 演示了如何引用环境变量以及 Lambda 函数执行后的日志输出。

![A451362_1_En_3_Fig19_HTML.jpg](img/A451362_1_En_3_Fig19_HTML.jpg)

图 3-19.

环境变量通过 `process.env.variable-key` 访问

```javascript
var AWS = require('aws-sdk');

exports.handler = (event, context, callback) => {
    var myProvider = process.env.provider;
    callback(null, "The cloud provider for this demo is: " + myProvider + ". The event received is: " + JSON.stringify(event));
};
```

这展示了在代码中创建和访问变量是多么简单。现在我们已经完成了 Lambda 的 Hello World 演示，接下来我们将创建一个新的应用程序，该程序使用 HTTP 事件，并通过从 DynamoDB 返回数据来响应它。

## HTTP 事件

对于我们的第一个使用 Lambda 构建的功能齐全的无服务器应用程序，我们将使用 AWS API Gateway 来触发一个 Lambda 函数，该函数从 DynamoDB NoSQL 数据库中返回数据。API Gateway 允许您创建 HTTP 资源和方法，并将它们设置到特定的端点。

该应用程序将模拟一本虚拟食谱书。我们将创建一个 API Gateway，包含一个资源 `Recipes`，以及该资源的一个方法 `GET`。对于这个 `GET` 请求的端点，我们将设置一个我们创建的 Lambda 函数，名为 `GetRecipes`。该函数将访问一个我们预先填充了食谱的 DynamoDB 表，并将这些食谱的 JSON 值作为响应返回。在设置 API Gateway 之前，我们先创建 Lambda 函数，暂时留空触发器和代码。完成此操作后，您可以继续探索 API Gateway。

### 探索 API Gateway

API Gateway 是一项 AWS 服务，可让您通过 API Gateway 控制台轻松创建和访问 API。它为众多 AWS 服务提供了一个公共的 RESTful API 接口。这使您可以通过一个安全网关轻松地与数据库、消息服务和 Lambda 函数进行交互。此外，设置和创建端点也极其简单。这有助于继续快速开发。要开始使用 API Gateway，请导航至“应用程序服务”下的“API Gateway”服务。API Gateway 控制台会显示您的 API、使用计划、API 密钥、自定义域名、客户端证书和设置。图 3-20 展示了 API Gateway 控制台的一个示例。

![A451362_1_En_3_Fig20_HTML.jpg](img/A451362_1_En_3_Fig20_HTML.jpg)

图 3-20.

使用 API Gateway，您可以轻松访问和创建 API，并为其设置密钥和使用计划

要创建 API，只需单击“创建 API”。这将引导您完成设置自己 API 的过程。我们将创建一个新 API，并将其命名为 Recipe API。创建 API 后，您应被引导至一个允许您配置 API 的控制台（图 3-21）。我们想向 API 添加一个名为“recipes”的资源。

![A451362_1_En_3_Fig21_HTML.jpg](img/A451362_1_En_3_Fig21_HTML.jpg)

图 3-21.

新的子资源可以添加到您的 API 资源中，并将用于请求 URL

资源允许您为方法提供多个对象。我们还希望为资源附加一个 `GET` 方法。图 3-22 显示了配置端点后 API 控制台的外观。

![A451362_1_En_3_Fig22_HTML.jpg](img/A451362_1_En_3_Fig22_HTML.jpg)

图 3-22.

`GET` 方法已附加到 Recipes API 中的 `recipes` 资源

然后，我们需要为我们的 `GET` 方法配置一个集成。您可以让 Lambda 为您创建 API Gateway 端点，但这样做可以让您控制端点的外观及其配置。为此，我们希望选择 Lambda 函数，指定区域，然后选择我们的 `GetRecipes` Lambda 函数。这告诉 API Gateway，当 `GET` 方法被访问时，执行该 Lambda 函数。图 3-23 显示了 Lambda 函数的完整集成。

![A451362_1_En_3_Fig23_HTML.jpg](img/A451362_1_En_3_Fig23_HTML.jpg)

图 3-23.

API Gateway 允许您查看 API 中的每个方法执行情况

在返回 Lambda 控制台将此 API 设置为触发器之前，我们需要将我们的 API 部署到一个阶段。阶段对于版本控制和部署非常重要。由于我们仍在开发中，我们将命名我们的阶段为“Beta”。在“操作”下，“资源”旁边，单击“部署”。如图 3-24 所示的弹出窗口将询问您是否尚未创建阶段。请创建一个新阶段并将其命名为“beta”。阶段代表已部署 REST API 版本的唯一标识符，可由不同的用户和服务调用。

![A451362_1_En_3_Fig24_HTML.jpg](img/A451362_1_En_3_Fig24_HTML.jpg)

图 3-24.

部署 API 时，我们需要指定阶段名称。如果我们想进行更改并查看效果，则需要将 API 重新部署到此阶段。

部署后，您将被引导至“阶段”选项卡（图 3-25）。在此处您可以配置阶段的设置、阶段变量、SDK 生成、Swagger 导出、Postman 扩展、部署历史和文档历史。查看每个选项卡，了解通过 API Gateway 可用的所有功能。

注意

Swagger 是一个 API 框架，允许您轻松查看端点并与其交互。我喜欢它，因为它使测试服务变得容易，并且将其添加到项目中也很简单。

![A451362_1_En_3_Fig25_HTML.jpg](img/A451362_1_En_3_Fig25_HTML.jpg)

图 3-25.

我们将使用 `Invoke URL` 来测试我们的 API 网关作为 Lambda 触发器功能。

此时，我们拥有一个 API 网关，包含一个资源和一个方法，已部署到 Beta 阶段，并与 Lambda 函数集成。我们准备将此 API 设置为 Lambda 函数的触发器，并开始响应请求。

> **注意**
> 您可能会疑惑为什么我们只给 API 提供一个方法。在本书前面部分，我们讨论了每个函数拥有单一任务和触发事件的重要性。我们可以为此 API 添加多个方法，但同时也需要创建多个 Lambda 函数来响应不同的请求（例如，一个 Lambda 处理 `POST` 请求，另一个 Lambda 处理 `DELETE` 请求等）。

### 使用 API 网关作为触发器

回到 `GetRecipes` Lambda 函数，我们现在可以将刚刚创建的 API 配置为触发器。在函数的 `Triggers` 下，点击 `Add Trigger`。然后，从下拉菜单中选择 `API Gateway`，并指定我们刚刚创建的 API。这将告诉 Lambda 函数在接收到来自此特定服务的事件时被唤醒。图 3-26 展示了函数的正确配置。

![A451362_1_En_3_Fig26_HTML.jpg](img/A451362_1_En_3_Fig26_HTML.jpg)

**图 3-26.**
我们的 Recipe API 已配置为触发 `GetRecipes` Lambda 函数

保持 Lambda 代码不变，我们可以进入 API 网关并测试触发器。通过点击 `GET` 资源，选择 `Test` 来测试我们的 API（图 3-27）。由于这是一个 `GET` 方法，它不需要请求体。在 API 网关的右侧，您应该能看到响应、状态和延迟。您也可以通过直接在浏览器中访问 `GET` 端点来查看结果。此示例的 URI 为：

[`https://lambda.us-east-1.amazonaws.com/2015-03-31/functions/arn:aws:lambda:us-east-1:174208833299:function:GetRecipes/incovations`](https://lambda.us-east-1.amazonaws.com/2015-03-31/functions/arn:aws:lambda:us-east-1:174208833299:function:GetRecipes/incovations)

![A451362_1_En_3_Fig27_HTML.jpg](img/A451362_1_En_3_Fig27_HTML.jpg)

**图 3-27.**
这是测试 API 方法和响应的地方。如果我们将其设置为 `POST` 方法，则可以在请求体中放入 JSON 请求。

现在触发器已配置完成，我们可以开发 Lambda 函数，通过从 DynamoDB 表中返回食谱来响应此请求。为此，我们首先创建一个名为 `Recipes` 的 DynamoDB 表，并预先填充一些食谱。使用 `Services` 标签导航到 DynamoDB 服务。此处，我们将点击 `Create Table`（图 3-28），将表命名为 `“Recipes”`，并为其分配一个类型为 `“Number”` 的主键 `“Id”`。主键应对项目唯一。DynamoDB 表由项目和属性组成。在我们的表中，每个项目是一个食谱，具有 `meal`、`description` 和 `prep-time` 属性。

![A451362_1_En_3_Fig28_HTML.jpg](img/A451362_1_En_3_Fig28_HTML.jpg)

**图 3-28.**
一个空的 DynamoDB 表，主键为 `Id`

接下来，我们将创建几个食谱项目来填充表。点击 `Create Item`，并附加字段 `Meal`、`Description` 和 `PrepTime`，赋予不同的值（图 3-29）。

![A451362_1_En_3_Fig29_HTML.jpg](img/A451362_1_En_3_Fig29_HTML.jpg)

**图 3-29.**
此图演示了如何向项目附加字段

当表填充了几个食谱后，我们可以构建 Lambda 函数，在 API 的响应中返回这些食谱（图 3-30）。

![A451362_1_En_3_Fig30_HTML.jpg](img/A451362_1_En_3_Fig30_HTML.jpg)

**图 3-30.**
一个已填充的 DynamoDB 表

为了创建我们无服务器应用程序的 Lambda 部分，我们将使用 TypeScript、Node 和 NPM。下一节将介绍如何完成此操作。

### 对触发器的响应

对于 Lambda 函数，我们将在 Visual Studio Code 中使用 TypeScript、Node、NPM 和 AWS SDK 进行开发。首先，格式化项目结构以便于压缩和部署函数是很重要的。图 3-31 展示了我为创建此 Lambda 函数选择的结构。在我们的 AWS 项目中，我创建了一个 `HTTPTrigger` 项目，其中包含一个 `Shared` 文件夹和一个 `GetRecipes` 文件夹。`GetRecipes` 文件夹将存放由 `GET` 请求触发的 `handler.js` 文件。`Shared` 文件夹包含一个定义传入请求结构的 Recipes 模型。

![A451362_1_En_3_Fig31_HTML.jpg](img/A451362_1_En_3_Fig31_HTML.jpg)

**图 3-31.**
HTTP 事件的建议项目结构

目前，我们将在没有使用 Serverless 框架的情况下创建函数，因此在 `HTTPTrigger` 项目之外，我们需要一个 `package.json` 文件来指定 NPM 的安装，以及 `tsconfig.json` 文件来配置 TypeScript 构建。您的 `package.json` 文件应将 `aws-sdk` 和 `typescript` 列为依赖项。

```json
```


{
  "name": "aws-nodejs",
  "version": "1.0.0",
  "description": "AWS Lambda sample for the Serverless framework",
  "main": "handler.js",
  "keywords": [
    "aws",
    "serverless"
  ],
  "dependencies": {
    "aws-sdk": "².34.0"
  },
  "devDependencies": {
    "@types/aws-lambda": "0.0.9",
    "@types/aws-sdk": "0.0.42",
    "@types/node": "⁷.0.12",
    "aws-sdk-typescript": "0.0.3",
    "typescript": "2.1.6",
    "typings": "¹.3.3"
  }
}
```
**清单 3-1.**
此应用程序的完整`package.json`文件

`tsconfig.json`应配置为在保存时构建和编译。这将在保存时编译 TypeScript 文件的 JavaScript 文件。清单 3-2 展示了`tsconfig.json`文件。

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es2015",
    "noImplicitAny": false,
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "declaration": false,
    "listFiles": false,
    "moduleResolution": "node",
    "rootDirs": [
      "./"
    ]
  },
  "exclude": [
    ".vscode",
    ".serverless",
    ".git",
    "node_modules"
  ],
  "compileOnSave": true,
  "buildOnSave": true,
  "atom": {
    "rewriteTsconfig": false
  }
}
```
**清单 3-2.**
TypeScript 文件在构建时排除了`node_modules`、`vscode`、`git`和`serverless`文件。

现在，我们可以对项目进行 NPM 安装，以安装创建 Lambda 函数所需的所有 Node 模块。这将在项目中创建一个包含所有依赖项的`node_modules`文件夹。我们还将在`Shared`文件夹中创建一个`recipeModel.ts`文件（清单 3-3）。该模型将定义我们在 DynamoDB 表中创建的食谱结构。然后，我们可以在`handler.js`文件中使用它来格式化对`GET`请求的响应。将来，对于其他请求，您可以使用此模型来格式化请求。

```typescript
export interface RecipeModel {
  Id: number,
  Description: string,
  Meal: string,
  PrepTime: number
}
```
**清单 3-3.**
`recipeModel.ts`文件用于格式化请求和响应，使其与 DynamoDB 表的结构匹配。

在`handler.ts`文件中，我们将创建`GetRecipes`模块，它将接收事件、上下文和回调（如我们在 Hello World 示例中所做的那样），并利用`aws-sdk`与我们的 DynamoDB 表通信，并响应请求返回食谱列表。清单 3-4 演示了此处理函数，后续步骤将详细说明。

1.  导入 AWS SDK 和`RecipeModel`。
2.  创建一个 DynamoDB 客户端以与表通信。
3.  利用环境变量获取表名（我们将在 AWS 中设置此变量）。
4.  设置消息的响应。
5.  使用参数（表名、表达式、属性）创建表连接。
6.  格式化响应以进行扫描。

```typescript
'use strict';
exports.__esModule = true;
var AWS = require("aws-sdk");
module.exports.GetRecipes = function (event, context, callback) {
    console.info("Received event: ", JSON.stringify(event, null, 2));
    var docClient = new AWS.DynamoDB.DocumentClient();
    var table = process.env.TABLE_NAME;
    var response = {
        statusCode: 200,
        message: []
    };
    var params = {
        TableName: table,
        ProjectionExpression: "#id, #m, #d, #pt",
        ExpressionAttributeNames: {
            "#id": "Id",
            "#m": "Meal",
            "#d": "Description",
            "#pt": "PrepTime"
        }
    };
    console.log("Scanning Recipes.");
    docClient.scan(params, onScan);
    function onScan(err, data) {
        if (err) {
            response.statusCode = 500;
            console.error("Unable to scan the table. Error JSON:", JSON.stringify(err, null, 2));
            callback(null, response);
        }
        else if (data == null) {
            response.statusCode = 404;
            callback(null, response);
        }
        else {
            console.log("Scan succeeded.");
            data.Items.forEach(function (recipe) {
                response.message.push(recipe);
            });
            callback(null, response);
        }
    }
};
```


清单 3-4. `handler.ts` 函数接收 HTTP 事件，并通过访问 DynamoDB 获取完整食谱列表来响应事件。

现在我们可以将 TypeScript 文件编译为 JavaScript 文件。在创建了处理器、模型、节点模块并编译了 TypeScript 之后，就可以压缩并上传应用程序。需要记住，`handler.js` 文件必须位于压缩文件的根目录。压缩必须在图 3-32 所示的层级进行。

![A451362_1_En_3_Fig32_HTML.jpg](img/A451362_1_En_3_Fig32_HTML.jpg)

图 3-32.

`handler.js` 函数保留在根目录层级。我们只包含了 `Shared` 和 `node_modules` 文件夹，因为此次压缩只需要这些内容。

将 zip 文件上传到 `GetRecipes` Lambda 函数后，还需要处理一些配置。首先，需要更新处理器。处理器现在应列为 `handler.GetRecipes`。这是因为我们导出的模块名为 `GetRecipes`，并且它位于 `handler.js` 文件中。其次，需要添加环境变量 `TABLE_NAME` 并设置正确的值。此外，还需要添加一条策略，授予 Lambda 角色访问 DynamoDB 的权限。这可以在 AWS IAM 的“角色”部分完成。最后，可以使用 Postman 和 API 转存控制台中提供的 URL 测试 Lambda 函数。图 3-33 展示了 Postman 请求及其响应结果。

![A451362_1_En_3_Fig33_HTML.jpg](img/A451362_1_En_3_Fig33_HTML.jpg)

图 3-33.

我们使用 API Gateway 提供的 URL 发起一个 GET 请求。收到的响应是一个 JSON 格式的响应，其中列出了所有食谱。

至此，我们使用 API Gateway、Lambda 和 DynamoDB 构建了一个从开始到结束的无服务器应用程序。

## 改进无服务器函数

通过分离逻辑并利用 Serverless Framework 进行改进

将 AWS 逻辑与处理器分离：

1.  对 AWS 特定逻辑使用环境变量，或将 AWS 逻辑移至共享文件夹
2.  创建专用于 AWS 并提供 DynamoDB 数据的 Services 文件夹

利用 Serverless Framework：

1.  按照 Serverless Framework 的 AWS 设置说明操作。
2.  使用 Serverless 开发和部署函数，而不是手动操作。

这两项改进项目的代码可在此处找到：[`https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/HTTPTrigger`](https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/HTTPTrigger)

在下一节中，我们将使用在 HTTP 触发器中学习到的技能和工具，创建一个由存储事件触发的单独 Lambda 函数。

## 存储事件

在本节中，我们将使用存储事件来触发一个 Lambda 函数，该函数响应 PUT 请求。此应用程序的目的将基于我们之前的食谱示例构建。现在，我们希望在提供食谱描述、餐食类型和准备时间的同时，还能提供食谱图片。为此，我们将使用 S3（简单存储服务）作为触发器，并创建一个 Lambda 函数，将最近上传的图片 URL 附加到与之关联的食谱上。

### Amazon S3

AWS 提供了多种存储选项，从关系数据库到 NoSQL 数据库，再到 Blob 存储。在本练习中，我们将探索使用 AWS S3（Blob 存储）作为 Lambda 函数的触发器。在 S3 服务中，让我们创建一个存储桶。您当前的 S3 控制台看起来会像图 3-34 所示。

![A451362_1_En_3_Fig34_HTML.jpg](img/A451362_1_En_3_Fig34_HTML.jpg)

图 3-34.

S3 控制台允许您查看所有当前活跃的存储桶、创建新存储桶以及搜索存储桶。

如图 3-35 所示，我将我的存储桶命名为 `recipe-images-ms`。存储桶名称是全局唯一的，因此您必须确保您的存储桶名称之前未被使用。这里所说的“全局”，是指跨越所有 AWS 区域和账户。在配置存储桶的 S3 设置中，您会看到诸如版本控制、日志记录和标签等选项。我们暂不修改这些默认值。唯一需要更改的是公共权限。我们将使此存储桶中的对象对公共开放，以便我们可以从 Web 访问这些食谱图片。

![A451362_1_En_3_Fig35_HTML.jpg](img/A451362_1_En_3_Fig35_HTML.jpg)

图 3-35.

“创建存储桶”选项允许您即时配置 Blob 存储桶。您也可以在创建存储桶后调整这些设置。

配置好存储桶及其相应的图片后，我们可以继续将 S3 设置为触发器，并创建 Lambda 函数。

### 使用 S3 作为触发器

在 Lambda 控制台中，创建一个名为 `UpdateRecipe` 的 Lambda 函数。此 Lambda 函数将在对象上传（PUT）时接收来自 S3 的事件，然后使用图片 URL 更新对应对象的菜谱。为简单起见，我们将图片上传的键名与对应菜谱的键名保持一致。例如，Mac & Cheese 的菜谱 ID 为 2，为了将图片 URL 与该菜谱关联，我们将上传一个名为 `2` 的文件。

在 Lambda 控制台中，将触发器配置为 S3，并选择您之前创建的存储桶。您的触发器最终应如图 3-36 所示。

![A451362_1_En_3_Fig36_HTML.jpg](img/A451362_1_En_3_Fig36_HTML.jpg)

图 3-36.

S3 被配置为在 PUT 请求时触发我们的 Update Lambda 函数。这意味着只要对象被上传到我们指定的 S3 存储桶，Lambda 就会被触发。

现在已设置 S3 事件来触发我们的 Lambda 函数，我们可以格式化函数以按照我们期望的方式处理事件。第一步是理解传入的事件请求。为了模拟这个请求，我使用了 S3 PUT 操作的“设置测试事件”模板。以下是它提供的 JSON：

```json
{
  "Records": [
    {
      "eventVersion": "2.0",
      "eventTime": "1970-01-01T00:00:00.000Z",
      "requestParameters": {
        "sourceIPAddress": "127.0.0.1"
      },
      "s3": {
        "configurationId": "testConfigRule",
        "object": {
          "eTag": "0123456789abcdef0123456789abcdef",
          "sequencer": "0A1B2C3D4E5F678901",
          "key": "HappyFace.jpg",
          "size": 1024
        },
        "bucket": {
          "arn": "arn:aws:s3:::mybucket",
          "name": "sourcebucket",
          "ownerIdentity": {
            "principalId": "EXAMPLE"
          }
        },
        "s3SchemaVersion": "1.0"
      },
      "responseElements": {
        "x-amz-id-2": "EXAMPLE123/5678abcdefghijklambdaisawesome/mnopqrstuvwxyzABCDEFGH",
        "x-amz-request-id": "EXAMPLE123456789"
      },
      "awsRegion": "us-east-1",
      "eventName": "ObjectCreated:Put",
      "userIdentity": {
        "principalId": "EXAMPLE"
      },
      "eventSource": "aws:s3"
    }
  ]
}
```

我们可以通过为 S3 PUT 请求创建一个 TypeScript 模型来格式化 Lambda 以处理此请求。我们需要指定对象键，以便解析它并获取关联的 DynamoDB 条目，从而将图片 URL 与正确的菜谱关联起来。下一节将介绍我们的 Lambda 函数如何处理此请求。

### 对触发器的响应

与处理 HTTP 请求一样，我们也将依赖 AWS SDK 来更新 DynamoDB 表。我们需要从传入事件中获取对象键，并将其指定为 DynamoDB 表的键。一旦从表中获取到所需的条目，我们就可以对其进行修改，例如添加一个 `imageUrl` 属性，并将餐食图片的公共 URL 附加到该属性。

```javascript
'use strict';

exports.__esModule = true;

var AWS = require("aws-sdk");

module.exports.UpdateRecipe = function (event, context, callback) {

  console.info("Received event: ", JSON.stringify(event, null, 2));

  var docClient = new AWS.DynamoDB.DocumentClient();

  var table = process.env.TABLE_NAME;

  var image = event.Records[0].s3.object.key.split('.');

  var id = parseInt(image[0]);

  // 无条件更新条目，

  var params = {

    TableName: table,

    Key: {

      "Id": id

    },

    UpdateExpression: "set ImageURL=:iurl",

    ExpressionAttributeValues: {

      ":iurl": "https://s3.amazonaws.com/recipe-images-ms/" + event.Records[0].s3.object.key

    },

    ReturnValues: "UPDATED_NEW"

  };

  var response = {

    statusCode: 200,

    message: ""

  };

  console.log("正在更新条目...");

  docClient.update(params, function (err, data) {

    if (err) {

      response.statusCode = 500;

      console.error("无法更新条目。错误 JSON:", JSON.stringify(err, null, 2));

      response.message = "无法更新";

      callback(null, response);

    }

    else {

      console.log("条目更新成功:", JSON.stringify(data, null, 2));

      response.message = "成功更新菜谱。";

      callback(null, response);

    }

  });

};
```

以下步骤总结了此过程：

1.  解析传入请求以获取图片的键。
2.  将图片 ID 设置为键 ID，以便在 DynamoDB 中查找并找到正确的菜谱。
3.  您的存储桶 ARN 是 S3 对象图片 URL 的开头部分。使用此信息及图片名称，在 DynamoDB 表中设置 URL。
4.  最后，返回执行状态。

将函数与 Shared 文件夹和 node_modules 一起压缩后，为了测试函数的成功性，我们可以向 S3 存储桶上传一张图片。我找了一张 Mac & Cheese（我的一个菜谱）的图片，并将其上传到存储桶。要上传到存储桶，只需转到存储桶位置并点击“上传”。提示信息如图 3-37 所示。

![A451362_1_En_3_Fig37_HTML.jpg](img/A451362_1_En_3_Fig37_HTML.jpg)

图 3-37.

您可以在 S3 控制台中上传文件，并即时配置其权限

图 3-38 显示了来自上传的日志结果。

![A451362_1_En_3_Fig38_HTML.jpg](img/A451362_1_En_3_Fig38_HTML.jpg)

图 3-38.

我们在 CloudWatch 中上传的成功日志结果

我们还可以通过直接查看 DynamoDB 表来测试上传。如图 3-39 所示，`ImageUrl` 现在已作为属性添加，并附带了提供的图片 URL。

![A451362_1_En_3_Fig39_HTML.jpg](img/A451362_1_En_3_Fig39_HTML.jpg)

图 3-39.

`ImageUrl` 属性以及 URL 已添加到表中

此外，当您打开提供的图片 URL 时，您将被重定向到菜谱图片（图 3-40）。

![A451362_1_En_3_Fig40_HTML.jpg](img/A451362_1_En_3_Fig40_HTML.jpg)

图 3-40.

该图片可通过 S3 URL 公开访问

与之前一样，有许多方法可以改进这个 Lambda 函数。强烈建议分离提供者逻辑，并使用 Serverless Framework 进行部署。此部分练习的代码可以在 [`https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/StorageTrigger`](https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/StorageTrigger) 找到。

## 总结

在本章中，我们通过 AWS Lambda 探索了两个无服务器应用。你学习了如何在控制台中导航、配置 Lambda 函数、分配触发器，以及如何构建服务来触发和响应 Lambda 函数。你现在应该对 Lambda 函数的运行方式以及它们在 AWS 中的强大功能有了良好的掌握。同时，你也应该对无服务器函数作为一个整体以及如何使用它们有了更实际的理解。在下一章中，我们将探索 Azure UI 并在 Azure 中构建无服务器函数。

# 4. Azure

在本章中，我们将利用 Azure Functions 创建几个无服务器应用。之前，我们研究了 AWS 并创建了两个函数，一个由 S3 存储桶上传触发，另一个由 HTTP 请求触发。我们将使用 Azure 的服务，通过不同的实际示例来重新创建这两个触发器。这将让我们了解 Azure 的资源以及它们与 AWS 的不同之处。它还将允许我们探索创建和使用无服务器应用的其他方法。对于接下来的练习，我们将使用 Azure Functions、WebHooks、API 触发器以及 Azure Queue Storage。到本章结束时，我们将拥有三个无服务器应用，并熟悉几种 Azure 服务，同时更好地理解如何选择云提供商。

注意

我们将研究与 AWS 中不同的服务，以让你接触不同的触发器来源。作为进一步的练习，我建议你回顾第 3 章，尝试使用 Azure 实现相同的解决方案。你也可以反过来做，将本章的练习拿到 AWS 中尝试。

## 探索 UI

像我们操作 AWS 时那样，在开始编写应用程序之前，我们先来浏览 Azure 的 UI、如何导航、各种定价选项以及函数门户。我是在 AWS 上开始开发的，对亚马逊提供的环境和 UI 非常熟悉。最终，从 AWS 迁移到 Azure 并不困难，但两者的界面确实有些差异，可能需要一点时间来适应。为了帮助缓解这种差异，我将逐一讲解，并指出两者之间的各种对比和区别。要进入 Azure 门户，请访问 [`http://www.portal.azure.com`](http://www.portal.azure.com)。登录后，你将进入仪表板。仪表板会展示你的资源概览、一些技巧和提示，以及正在运行的服务。图 4-1 展示了一个仪表板示例。

![A451362_1_En_4_Fig1_HTML.jpg](img/A451362_1_En_4_Fig1_HTML.jpg)

图 4-1.

Azure 会为你提供资源和运行服务的概览。左侧面板还可以让你创建新资源。

我非常喜欢 Azure 仪表板的一点是它的可定制性。通过点击顶部的“编辑仪表板”选项，你可以轻松添加其他资源、移动资源以及添加磁贴。磁贴就是仪表板上的一个单独区块（例如，图 4-1 中的“所有资源”、“服务运行状况”和“市场”）。磁贴库是一个工具，允许你搜索特定资源的磁贴，并将其拖放到当前面板（稍后你会看到，这是一个针对特定资源的 UI）。通过这种方式，你可以创建跨资源的管理视图。你还可以创建和查看多个仪表板。我喜欢为不同的项目使用不同的仪表板，这样可以在视觉上分离所有资源。你可以为每个仪表板指定一个项目名称，以保持井然有序。

> **注意**
> 务必牢记，Azure 的 UI 变化相当频繁，可能甚至比其他供应商更甚。某天登录后看到不同的 UI 或项目名称已更改的情况并不少见。

### 导航

我们已经探讨了仪表板的许多功能，但门户页面上还有许多其他值得关注的点，尽早理解它们对我们会有好处。与 AWS 一样，顶部黑色栏上有一个铃铛图标，可以显示来自 Azure 的任何服务更新。铃铛旁边是 Cloud Shell。这是一个我非常喜欢的功能，所以我将花些时间详细介绍。图 4-2 展示了 Cloud Shell 的启动界面。

![A451362_1_En_4_Fig2_HTML.jpg](img/A451362_1_En_4_Fig2_HTML.jpg)

图 4-2.

当你点击 Cloud Shell 图标时，Azure 会调出一个 Bash Shell，其中内置了 Azure CLI 和许多其他功能。

目前，你可以使用此 Shell 执行 Bash 命令，或将其切换为 PowerShell 预览版。我猜测 PowerShell 选项很快就会推出，但目前预览版也够用。输入 `az`，即可获得完整的 Azure CLI。这是一项非常棒的功能。能够直接从门户用一个命令就调出 CLI，这让事情变得简单多了。在我看来，这让我们更进一步地摆脱了对本地环境的依赖，更多地将其置于云提供商的位置。随着我们继续深入，你可能会注意到 Azure 的趋势；微软在尽可能地减少对本地工作区的依赖方面做得非常出色。我预测这将继续成为一种趋势，并且 AWS 和 Google 等其他云提供商也会迎头赶上。

> **注意**
> Azure Shell 会话不是持久化的，但你的数据会在会话之间存储。此外，会话会自动同步到 `$Home` 目录，现在你可以在该目录下保存文件和脚本以供重复使用。这也意味着你现在可以直接在 Azure 门户中使用 `vi`。

Azure 为我们提供了一些使用 Azure Cloud Shell 时需要牢记的事项：

- Cloud Shell 在无交互活动 10 分钟后超时。
- 只能在附加了文件共享的情况下访问 Cloud Shell。
- Cloud Shell 为每个用户帐户分配一台机器。
- 权限设置为普通 Linux 用户。
- Cloud Shell 运行在按会话、按用户提供的临时机器上。

总而言之，我们从基于浏览器的 Shell 中获得了很多开箱即用的功能，这使我们能够快速开发，而无需在环境设置和安装上花费大量时间。这个想法与无服务器计算的许多理念不谋而合。云提供商在此就是为了通过尽可能多地提供现成功能来简化开发流程。

其他一些值得注意的导航点包括资源组、存储帐户、计费和函数应用。虽然 AWS 也允许你创建资源组，但约束性要小得多。相比之下，在 Azure 中创建任何资源都需要将其分配到一个资源组。尽管有时，当你只是想快速启动并运行应用程序时，却不得不创建一个资源组，这可能会有点麻烦，但我不得不说，我认为这是一个很棒的想法。资源组本质上是一个容器，用于保存解决方案中所有相关的资源。

Azure 还使用面板（blade）的概念来探索不同的资源。面板本质上是一个特定资源的 UI。图 4-3 展示了 Azure 门户提供的资源组面板。

![A451362_1_En_4_Fig3_HTML.jpg](img/A451362_1_En_4_Fig3_HTML.jpg)

图 4-3.

资源组面板允许你查看所有资源组、创建新的资源组以及组织现有的资源组。

在本文中，我在门户中有一个用于入门无服务器计算的资源组，其中包含我们第一个无服务器示例的所有资源、云 Shell 存储（需要使用 Cloud Shell），以及几个机器人存储组。你还可以为不同的资源组分配不同的标签，以便更通用地对它们进行排序。有些人将此作为一种方法来保持不同开发环境的分离。例如，为你的不同解决方案创建资源组，并将它们标记为`Dev`、`QA`、`Production`或你选择的任何名称。然后，将来你可以通过特定的开发环境来筛选它们。

`Storage Account`资源（图 4-4）是你在使用 Azure 作为云提供商时会频繁访问的另一项 Azure 服务。与资源组类似，大多数 Azure 服务要求你将它们分配给一个存储组。根据我的经验，这实际上简化了后续工作，因为你确切地知道所有内容的最终位置，以及如何监控和配置它们。AWS 的一个棘手之处在于，亚马逊会为你处理很多此类设置，如果你不熟悉资源调配和配置，可能会有一些看似随机的安全组和设置不那么容易找到。通过为你的资源组专门创建这些元素，你就确切地知道去哪里进行任何配置更改。

![A451362_1_En_4_Fig4_HTML.jpg](img/A451362_1_En_4_Fig4_HTML.jpg)

图 4-4.

`Storage Accounts` 边栏选项卡允许你查看所有存储组以及与之关联的资源组

如你所见，我的每个之前查看过的资源组都关联了一个存储帐户。存储帐户中的所有对象都统一计费。Azure 建议你在创建存储帐户时牢记以下几点：

*   `Account type` 指的是你使用的是通用存储帐户还是 Blob 存储帐户。对于 Blob 存储帐户，访问层也决定了该帐户的计费模型。
*   `Storage capacity` 指的是你使用存储帐户配额中的多少来存储数据。
*   `Replication` 决定了在任意时刻维护多少份数据副本及其所在位置。同样重要的是，其中一些复制选项的定价是不同的。在做决定之前以及收到出乎意料的高额账单之前，值得研究一下。
*   `Transactions` 指的是对 Azure 存储的所有读取和写入操作。
*   `Data egress` 指的是传出 Azure 区域的数据。当不在同一区域运行的应用程序访问你存储帐户中的数据时，需要支付数据传出费用。（对于 Azure 服务，你可以采取措施将你的数据和服务分组到同一数据中心，以减少或消除数据传出费用）。
*   `Region` 指的是你的帐户所在的地理区域。

特定帐户的`Service Accounts`为你提供了各种选项，包括查看帐户中包含的服务、添加访问密钥、提供资源指标，以及访问`Tables`、`Queues`、`Blob Storage`和`Azure VMs`等服务。图 4-5 概述了所有这些选项。

![A451362_1_En_4_Fig5_HTML.jpg](img/A451362_1_En_4_Fig5_HTML.jpg)

图 4-5.

`Storage Accounts` 边栏选项卡还为你提供特定存储帐户的洞察信息，包括帐户本身的各种操作和指标

你还可以获得存储帐户终结点，以便轻松快速地访问存储帐户中的资源。每个 URL 地址都是 Azure 存储中存储的对象的唯一地址。帐户名构成该地址的子域，因此子域和域名的组合构成了存储帐户的终结点。例如，我的入门无服务器资源组位于存储帐户`beginningserverbffb`下。

*   Blob 服务：`http://beginningserverbffb.blob.core.windows.net`
*   表服务：`http://beginningserverbffb.table.core.windows.net`
*   文件服务：`http://beginningserverbffb.file.core.windows.net`
*   队列服务：`http://beginningserverbffb.queue.core.windows.net`

除了存储和资源，我们还将了解如何从 Azure 门户访问定价和计费。

### 定价

从`Billing`边栏选项卡（图 4-6），我们可以访问非常通用的计费信息，例如发票、付款方式和订阅。

![A451362_1_En_4_Fig6_HTML.jpg](img/A451362_1_En_4_Fig6_HTML.jpg)

图 4-6.

你的`Billing`边栏选项卡提供了你的计费信息和订阅信息的非常通用的概览

我个人更喜欢 AWS 的计费门户而不是 Azure 的，主要是因为与实际功能相比，它的可访问性和易用性更好。在 AWS 中，我们能够从同一个门户在计费管理中完成所有操作。而在 Azure 中，你只能看到一个非常基本的概览，并且需要转到实际的 Azure 帐户页面（在不同的门户中）来管理你的帐户计费。

另一个区别是，在 Azure 中，你可以设置计费限制，并且如果你的项目达到了该限制，它们可以被停止。这与 AWS 不同，在 AWS 中你只能设置计费警报。

从计费中的实际订阅，你可以查看不同的指标，例如按资源划分的成本、成本分析和使用情况。你还可以控制 IAM、订阅的转移以及与该特定订阅关联的资源。

### Azure Functions

可以从侧边 `Resources` 面板访问 `Azure Function Apps`。打开后，你会被引导到 `Functions` 边栏选项卡。该边栏选项卡会显示你所有的函数应用及其项目结构。图 4-7 展示了 `Functions` 边栏选项卡。

![A451362_1_En_4_Fig7_HTML.jpg](img/A451362_1_En_4_Fig7_HTML.jpg)

图 4-7. 显示所有函数和项目结构的 `Function Apps` 边栏选项卡

我最初对接受 Azure Functions 有些犹豫，因为我在 AWS 领域内使用 `AWS Lambda` 和云开发做了大量工作。然而，在 Functions 中稍作探索后，我很快就成了它的忠实粉丝。我对 `AWS Lambda` 的抱怨之一是无法高效地查看和导航项目结构。Azure 通过让你能够在一个地方访问项目结构、轻松修改和配置无服务器应用，解决了这个问题。

我确实认为，随着 AWS 的持续发展，它也将具备此功能。但目前，这是 Azure Functions 中一个极其有用的功能，应该能让快速开发变得更加迅速。Azure 还引入了输入和输出的概念，可以在特定函数的 `Integrate` 边栏选项卡中进行配置。我们简要讨论过输入和输出，它们基本上允许你在函数被触发时绑定额外的数据（例如从表中检索数据）。图 4-8 展示了一个我们稍后将探讨的简单 `Hello World` 函数的项目结构。

![A451362_1_En_4_Fig8_HTML.jpg](img/A451362_1_En_4_Fig8_HTML.jpg)

图 4-8. `Azure Function Apps` 允许你根据其配置查看函数（如左图所示）。它还允许你查看函数的项目结构并编辑其中包含的各种文件。

在开始创建解决方案时，我们将更详细地探讨 `Function Apps` 及其所有功能。然而，在开始创建函数之前，我们应该先了解一下 Azure 的安全机制。我们在研究 IAM 时，对 AWS 也采取了同样的做法。充分了解每个提供商的安全能力是一种良好习惯，这样你就能创建既安全又可访问的应用。Azure 通过要求你将所有资源与一个应用程序关联起来，提供了超出预期的帮助。这有利于更好地组织和减少配置权限时的混乱。当我有许多角色和不同的权限时，我往往会感到有些困惑，所以从一开始就明确它与我正在创建的具体资源相关，这对我帮助很大。

## Azure 安全

我们可以通过点击汉堡菜单，然后转到 `More Services` 和 `Security Center` 来导航到 Azure 安全中心。`Security Center` 看起来会像图 4-9 中的仪表板。

![A451362_1_En_4_Fig9_HTML.jpg](img/A451362_1_En_4_Fig9_HTML.jpg)

图 4-9. `Azure Security` 边栏选项卡让你能够通过你的账户和服务访问概览、预防、检测以及高级云防御功能

`Azure Security Center` 通过提高对 Azure 资源安全性的可见性和控制力，帮助你预防、检测和响应威胁。它提供跨 Azure 订阅的集成安全监控和策略管理，帮助检测可能被忽视的威胁，并与广泛的安全解决方案生态系统协同工作。微软列出了几项关键能力：

| Azure 安全阶段 |
| --- |
| 阶段 | 能力 |
| --- | --- |
| 预防 | 监控 Azure 资源的安全状态。 |
| 预防 | 根据公司的安全要求、所使用的应用程序类型以及数据的敏感性，为你的 Azure 订阅定义策略。 |
| 预防 | 使用基于策略的安全建议，引导服务所有者完成实施所需控制的过程。 |
| 预防 | 快速部署来自微软和合作伙伴的安全服务与设备。 |
| 检测 | 自动收集并分析来自 Azure 资源、网络以及反恶意软件程序和防火墙等合作伙伴解决方案的安全数据。 |
| 检测 | 使用来自微软产品和服务、`Microsoft 数字犯罪部门 (DCU)`、`Microsoft 安全响应中心 (MSRC)` 以及外部源提供的全球威胁情报。 |
| 检测 | 应用高级分析，包括机器学习和行为分析。 |
| 响应 | 提供按优先级排序的安全事件/警报。 |
| 响应 | 提供对攻击来源和受影响资源的见解。 |
| 响应 | 建议阻止当前攻击和帮助预防未来攻击的方法。 |

你可以通过门户中的 `Security Center` 访问这些能力。

### 实施建议

`Security Center` 会定期分析 Azure 资源的安全状态。当 `Security Center` 识别出潜在的安全漏洞时，它会创建建议，引导你完成配置所需控制的过程。

Azure 提供的这些建议是你应该定期检查的。在完成本章的应用程序创建后，我回过头来实施了来自 `Security Center` 的安全建议。图 4-10 展示了我收到的建议以及如何轻松地在边栏选项卡上找到它们。

![A451362_1_En_4_Fig10_HTML.jpg](img/A451362_1_En_4_Fig10_HTML.jpg)

图 4-10. `Azure Security` 边栏选项卡让你能够通过你的账户和服务访问概览、预防、检测以及高级云防御功能

建议以表格形式显示，每一行代表一个特定的建议。该表格的列包含：

*   `DESCRIPTION`（描述）：解释该建议以及需要采取什么措施来解决它。
*   `RESOURCE`（资源）：列出此建议适用的资源。
*   `STATE`（状态）：描述该建议的当前状态：
    *   `Open`（未处理）：该建议尚未被处理。
    *   `In Progress`（进行中）：该建议当前正在应用于资源，无需你采取任何操作。
    *   `Resolved`（已解决）：该建议已完成处理（在这种情况下，该行会变灰显示）。
*   `SEVERITY`（严重性）：描述该特定建议的严重程度：
    *   `High`（高）：存在涉及重要资源（如应用程序、虚拟机或网络安全组）的漏洞，需要关注。
    *   `Medium`（中）：存在漏洞，需要执行非关键或额外的步骤来消除它或完成一个过程。
    *   `Low`（低）：存在应解决但无需立即关注的漏洞。（默认情况下，低严重性建议不会显示，但如果想查看，可以进行筛选。）

我的一些建议来自我的 `Pay-As-You-Go`（即用即付）计划。Azure 希望你使用 `Standard`（标准）计划，该计划价格稍高。就本项目而言，你可以坚持使用免费层，然后在开始需要更多计划功能时再升级。

### 设置安全策略

在深入探讨函数之前，我最后想在安全中心中了解的是安全策略。安全策略定义了对指定订阅中资源推荐的一组控制措施。在安全中心，你可以根据公司/个人的安全需求以及每个订阅中数据的类型或敏感程度，为 Azure 订阅定义策略。

例如，用于开发或测试的资源与用于生产应用的资源相比，可能有不同的安全要求。我目前正在 AWS 中为我的客户开发一个应用程序，我们也使用策略和不同的账户为不同的开发环境设置不同的资源。同样，使用个人身份信息等监管数据的应用可能需要更高级别的安全。在 Azure 安全中心启用的安全策略可驱动安全建议和监控，帮助你识别潜在的漏洞并缓解威胁。如果你正在根据公司的安全需求进行开发，我建议阅读 Azure 安全中心规划和操作指南：[`https://docs.microsoft.com/en-us/azure/security-center/security-center-planning-and-operations-guide`](https://docs.microsoft.com/en-us/azure/security-center/security-center-planning-and-operations-guide)。

我们可以为每个订阅配置安全策略。首先单击安全中心仪表板中的“策略”磁贴（图 4-11）。

![A451362_1_En_4_Fig11_HTML.jpg](img/A451362_1_En_4_Fig11_HTML.jpg)

图 4-11. 每个订阅的策略可在安全中心仪表板中找到

在此边栏选项卡中，我们可以通过点击要编辑的订阅来编辑安全策略。每个订阅的可用选项包括：

-   **预防策略**：使用此选项为每个订阅配置策略。
-   **电子邮件通知**：使用此选项配置电子邮件通知，该通知在每天首次出现警报以及高严重性警报时发送。仅可为订阅策略配置电子邮件首选项。
-   **定价层**：使用此选项升级定价层选择。
-   **安全策略**：在此边栏选项卡中，点击**预防策略**可查看可用选项。点击**启用**可启用与此订阅相关的安全建议。

由于我们在无服务器应用程序中使用函数，因此在安全策略部分不需要进行太多编辑。然而，了解这些选项对于未来是有益的，这样当你开始在应用程序中整合不同的服务时，就会知道在哪里设置安全策略。

## 你的第一个代码

在本节中，我们将介绍设置 Hello World 函数的基础知识，类似于我们在 AWS 中创建的那个。先用一个小函数重做这些步骤很重要，因为虽然你能获得很多开箱即用的相同功能，但每个提供商差异很大，设置过程也可能不同。

### Hello World

我们将通过 Azure 门户创建 Hello World 函数。首先，不要直接导航到“Function Apps”边栏选项卡，而是单击 Azure 门户左上角的**新建**按钮，导航到**计算 ➤ Function Apps**（图 4-12），然后单击你的订阅。我的订阅是“即用即付”，我推荐初学者使用这个。

![A451362_1_En_4_Fig12_HTML.jpg](img/A451362_1_En_4_Fig12_HTML.jpg)

图 4-12. 我们将通过“新建资源”边栏选项卡中的“Function App”选项创建一个新的 Azure 函数

你需要填写一些内容来创建你的 hello world 函数，包括**应用名称**、**订阅**、**资源组**、**托管计划**、**位置**、**存储**，以及是否启用 **Application Insights**。我列出了一些微软提供的关于填写这些不同字段的有用提示：

-   **应用名称**：全局唯一。
-   **资源组**：用于创建你的应用的资源组名称。
-   **托管计划**：定义如何将资源分配给你的应用。默认情况下，资源会根据你的函数需求动态添加。你只需为函数运行的时间付费。
-   **位置**：选择一个靠近你的服务将要运行的位置。
-   **存储帐户**：也必须是全局唯一的，是新存储帐户或现有存储帐户的名称。

图 4-13 显示了我的无服务器函数应用的最终设置。

![A451362_1_En_4_Fig13_HTML.jpg](img/A451362_1_En_4_Fig13_HTML.jpg)

图 4-13. 我将 Hello World 函数放在我的区域，并创建了一个同名的资源组

> **注意**：请记住，你的应用名称和存储帐户必须是全局唯一的。你将无法使用与我相同的名称，所以请选择一个仍能定义你正在构建的内容的名称。

我选择将函数固定到仪表板，以便将来可以轻松访问。一切准备就绪后，单击**创建**来创建并初始化你的 Hello World 函数。当你点击**创建**时，Azure 会带你返回门户，同时函数正在创建中（图 4-14）。如果你选择将其保存到仪表板，你将直接在仪表板上看到应用的创建进度。如果没有，你仍然可以通过单击门户右上角的铃铛来查看进度。

![A451362_1_En_4_Fig14_HTML.jpg](img/A451362_1_En_4_Fig14_HTML.jpg)

图 4-14. 注意，项目已创建，但其下列出的函数为空

在 Azure 中，我们在创建实际资源之前先创建更大的资源组。在 AWS 中，我们直接创建函数。AWS 需要的步骤更少，但 Azure 提供了稍微多一点的条理性，并允许你按照作为开发者习惯的方式来审视它。这种方法还能让你将同一项目的所有函数关联在一起。在 AWS 中，试图将所有项目函数保持在一起可能会变得有点混乱。这完全取决于你作为架构师的偏好。

当我们点击函数旁边的加号图标时，会进入启动页面，该页面提供了三个用于创建函数的开箱即用模板。这些选项是：

-   **WebHook 和 API**
-   **计时器**
-   **数据处理**

你还将获得三个运行时选项：

-   **FSharp**
-   **CSharp**
-   **JavaScript**

我们将选择 WebHook 和 API 模板，以便后续基于它构建下一个函数。实际上，如果你点击“创建自定义函数”，Azure 提供的模板选项比这还要多。在我看来，这个选项名称有点容易误解。这些模板都已为每种运行时和触发器选项配置好了触发器。而在 AWS 中，你一开始就有更多模板选项以及其他运行时可供选择，这为开发者提供了更灵活的体验。Azure 也允许你通过 PowerShell 或控制台创建自己的自定义函数。我们将选择 JavaScript 运行时并创建函数。图 4-15 展示了我们在 Hello World 项目中创建的新函数。

![A451362_1_En_4_Fig15_HTML.jpg](img/A451362_1_En_4_Fig15_HTML.jpg)

图 4-15：使用 Webhook + API 模板新创建的函数

如你所见，这个模板确实为我们提供了很多开箱即用的功能。现在，我们的项目中的“函数”选项下有了一个函数。单击该函数本身，我们可以查看并编辑 `index.js` 文件以实现所需功能。目前，该函数接收一个包含 name 对象的 POST 请求，并返回一个字符串 "Hello {Name}"。通过单击函数选项中的“集成”，我们可以查看 HTTP 请求的触发器配置（图 4-16）。

![A451362_1_En_4_Fig16_HTML.jpg](img/A451362_1_En_4_Fig16_HTML.jpg)

图 4-16：“集成”边栏选项卡允许你查看触发器（Azure 函数的强制功能）、配置输入和输出以及高级 HTTP 功能

在 HTTP 触发器部分，我们有以下选项：
- **允许的 HTTP 方法**：可配置。
- **请求参数名称**：用于在代码中标识此触发器的名称。
- **授权级别**：控制函数是否需要 API 密钥以及使用哪个密钥。
- **模式**：标准或 WebHook。
- **路由模板**：允许你更改触发函数的 URI。

对于喜欢手动配置的用户，可以使用右上角的“高级编辑器”来编辑 `function.json` 文件。该文件决定了函数触发器的绑定和设置。刚开始时，我认为使用 UI 配置更容易，但随着操作越来越熟练，我更喜欢在高级编辑器中进行这些更改，因为这样更快捷。

在函数的“管理”部分，你可以编辑函数状态、函数密钥和主机密钥（图 4-17）。

![A451362_1_En_4_Fig17_HTML.jpg](img/A451362_1_En_4_Fig17_HTML.jpg)

图 4-17：“管理”边栏选项卡用于配置和管理密钥及状态

你可以将这些密钥作为请求中的查询参数使用。如果你的函数是 WebHook（而非常规 HTTP 函数），当使用默认密钥以外的密钥时，还必须指定 `clientId` 作为查询参数（客户端 ID 是你新密钥的名称）。我们将在后续构建函数时更详细地探讨这一点。现在，我们将开始测试函数，看看它的默认模板功能。

### 测试

为了测试我们的 Hello World HTTP 函数，我们只需单击函数名称，然后在门户右侧打开“测试”边栏选项卡。如你所见，测试选项已提供给我们进行配置和发送。测试选项已针对你的特定触发器进行了预配置，因此我们可以看到 HTTP 请求选项，包括方法、查询、标头和请求正文。

对于我们的函数，启动所需的就是一个包含名称的请求正文。我将把自己的姓名作为请求传入（图 4-18）。

![A451362_1_En_4_Fig18_HTML.jpg](img/A451362_1_En_4_Fig18_HTML.jpg)

图 4-18：示例测试事件，我的姓名被传入请求。请求完成后，Azure 会立即提供输出和日志。

输出和日志与 AWS 类似，并且很容易跟踪。Azure 为日志提供了几个额外选项，包括暂停、清除、复制和展开。Azure 还在函数边栏选项卡中提供了函数执行的所有监控。为了密切监控这些日志，我们将导航到函数下方的“监控”边栏选项卡。在这里，我们可以看到成功计数、错误计数以及包含调用详细信息的调用日志（图 4-19）。

![A451362_1_En_4_Fig19_HTML.jpg](img/A451362_1_En_4_Fig19_HTML.jpg)

图 4-19：此图展示了我们正在测试的函数下的“监控”边栏选项卡，以及该选项卡提供的所有信息

虽然这确实为 Hello World 项目提供了所需的监控，但我们接下来将深入了解 Application Insights，设置它，并了解我们可以从中获取哪些信息。

### Application Insights

`Application Insights`（图 4-20）是一个强大的指标工具，只需少量工作即可设置并关联到您的函数。Azure 建议开发者在所有函数中使用 `Application Insights`。要开始使用，请点击资源面板上的 `新建` 按钮，然后选择 `开发者工具` ➤ `Application Insights`。

![A451362_1_En_4_Fig20_HTML.jpg](img/A451362_1_En_4_Fig20_HTML.jpg)

图 4-20.

为我的初始无服务器函数配置 `Application Insights`。请注意，我将其放在之前创建的同一资源组中。

创建 `Application Insights` 后，从 `概要` 中获取 `检测密钥` 并复制它。此密钥将用于将我们的函数链接到 Insights 实例。接下来，导航回您的 `Hello World` 函数。点击您的 `项目` ➤ `设置` ➤ `管理应用程序设置`。在 `应用程序设置`（图 4-21）下，找到 `APPINSIGHTS_INSTRUMENTATIONKEY` 并将您的密钥粘贴到旁边的框中。保存这些更改。这将告诉 `App Insights` 需要监视和监控什么。一旦密钥与您的函数关联，您的应用程序将开始自动向 `App Insights` 发送关于函数的监控信息，无需任何额外配置。

![A451362_1_En_4_Fig21_HTML.jpg](img/A451362_1_En_4_Fig21_HTML.jpg)

图 4-21.

此图演示如何将您的 `App Insights 密钥` 添加到函数中

`Application Insights` 是一个出色的工具，不仅因为它易于使用，还因其可扩展性。此服务跨越多个平台，包括 `.NET`、`Node.js` 和 `J2EE`。Azure 是目前唯一支持 `.NET Core` 进行应用程序监控的提供商。它还可以在本地或云端使用。我最近开始在客户现场使用 `Application Insights` 配合本地应用程序，使用起来同样简单。它还能很好地与其他云服务集成，并有多个连接点连接不同的开发工具，包括：

- `Azure Diagnostics`
- `Docker logs`
- `PowerBI`
- `REST API`
- `Continuous Export`

这些工具可用于衡量您的 `Application Insights`。在 Azure 中，可以更轻松地探索 `Application Insights`。Azure 提供了一个内置仪表板，允许您探索函数的所有见解并导出这些见解。要体验 `Application Insights` 的全部功能，请导航到我们在仪表板中创建的新资源（图 4-22）。

![A451362_1_En_4_Fig22_HTML.jpg](img/A451362_1_En_4_Fig22_HTML.jpg)

图 4-22.

我们 `Hello World` 应用程序的 `Application Insights 边栏选项卡`

只需单击边栏选项卡，您就能立即看到大量信息，包括警报、可用性、应用程序地图、运行状况和总请求数。这些功能让您对函数有一个良好的概览，但 `Application Insights` 的许多强大功能还有待发掘。通过转到 `分析` 选项卡，您将被重定向到一个 `Application Insights` 页面，该页面提供了持续监控应用程序所需的一切。Microsoft 还提供了以下附加功能：

- `请求速率`、`响应时间`和`故障率`：了解哪些页面最受欢迎、在一天中的什么时间、以及您的用户在哪里。查看哪些页面性能最佳。如果您的响应时间和故障率在请求增多时升高，则可能遇到了资源问题。
- `依赖项速率`、`响应时间`和`故障率`：了解外部服务是否拖慢了您的速度。
- `异常`：分析聚合统计信息，或选取特定实例并深入查看堆栈跟踪和相关请求。服务器和浏览器异常都会被报告。
- `页面浏览量`和`加载性能`：由用户浏览器报告。
- 来自网页的 `AJAX` 调用：速率、响应时间和故障率。
- 来自 Windows 或 Linux 服务器计算机的 `性能计数器`，例如 CPU、内存和网络使用情况。
- 来自 Docker 或 Azure 的 `主机诊断`。
- 来自应用程序的 `诊断跟踪日志` — 以便您将跟踪事件与请求关联起来。
- 您在客户端或服务器代码中自行编写的 `自定义事件`和`指标`，用于跟踪业务事件，例如售出商品或获胜游戏。

## HTTP 事件

我们将分两部分探讨 HTTP 事件：作为触发器的 `WebHook` 和作为触发器的 API。对于我们的第一个内置 Azure 函数，我们将构建一个简单的 `WebHook` 应用程序。在第二个中，我们将在 `Hello World` 函数的基础上进行构建。我想探索 `WebHook`，因为这是 Azure 为用户提供的一项功能，并且与 AWS 资源有些不同。在开始之前，理解 `WebHook` 的概念很重要。我倾向于直接跳入项目并动手实践，所以当初没有花足够的时间去理解 `WebHook`。在经历几次失败尝试后，我终于花时间认真研究了 `WebHook` 及其工作原理。

`WebHook` 简单来说是一种通过自定义回调来改变 Web 应用程序或网页行为的方法。回调在大多数应用程序中都是一个重要概念，在 `Node.js` 应用程序中尤其如此。简单来说，回调是被传递给函数的函数，表示特定任务的结束。在 `Node.js` 中，由于 Node 的异步特性，回调尤为重要。这意味着函数可以并行执行。在需要顺序执行的情况下，包含一个回调来指示函数结束非常重要。图 4-23 说明了 Node 中回调的概念。

![A451362_1_En_4_Fig23_HTML.jpg](img/A451362_1_En_4_Fig23_HTML.jpg)

图 4-23.

回调表示一个函数的结束和另一个函数的开始

由于回调在事件驱动型应用程序中是一个相当重要的主题，而无服务器应用程序往往是事件驱动的，如果您对此概念不理解，我建议进一步深入研究这个主题。我非常喜欢 tutorialspoint 上的这篇文章：[`www.tutorialspoint.com/nodejs/nodejs_callbacks_concept.htm`](https://www.tutorialspoint.com/nodejs/nodejs_callbacks_concept.htm)。我在实现回调时曾遇到困难（当我刚开始在 Node 中编写应用程序时，经常遗漏它们），而这个教程帮助我理解了它们的用途。

我们将为 `WebHook` 使用的自定义回调将由 GitHub 维护、修改和管理。出于本次练习的目的，我们将使用一个由 GitHub 触发的 `WebHook`，以更好地理解如何在 Azure 函数中利用 `WebHook`，以及如何使用第三方来源（GitHub）来配置它们。

### 创建 GitHub WebHook 触发器

在 Azure Functions 边栏中，我们将创建一个新函数，并选择 Azure 库提供的 GitHub WebHook – JavaScript 模板（图 4-24）。该入门模板将为我们提供一个函数 URL 和一个 GitHub 密钥，我们将使用它们将 GitHub 账户链接到 Azure 函数。

![A451362_1_En_4_Fig24_HTML.jpg](img/A451362_1_En_4_Fig24_HTML.jpg)

图 4-24.

从 Azure 库中选择 GitHub WebHook 模板

点击函数 URL 和 GitHub 密钥，我们可以收集到在 GitHub 中配置 WebHook 所需的信息。实际上，该函数由一个来自我们 GitHub 账户的动作触发，具体动作待定。我使用个人 GitHub 账户来触发此函数（图 4-25）。如果你没有账户，请前往 [`http://www.github.com`](http://www.github.com) 注册一个免费账户。如果你还没有仓库，可以随时从 [`https://github.com/mgstigler/Serverless/tree/master/Azure/azure-service`](https://github.com/mgstigler/Serverless/tree/master/Azure/azure-service) 复刻我的仓库。

![A451362_1_En_4_Fig25_HTML.jpg](img/A451362_1_En_4_Fig25_HTML.jpg)

图 4-25.

在 GitHub WebHooks 设置中粘贴 URL 和密钥

如果你导航到仓库的设置页面，你会看到一个 WebHooks 选项卡，你可以在其中粘贴 Payload URL 和密钥。将内容类型保留为 `application/x-www-form-urlencoded`。你可以从以下列表中选择触发 WebHook 的事件：

- Commit comment（提交评论）
- Create（创建）
- Deployment（部署）
- Fork（复刻）
- Gollum（Gollum 维基）
- Issue comment（议题评论）
- Issues（议题）
- Label（标签）
- Member（成员）
- Milestone（里程碑）
- Page build（页面构建）
- Project（项目）
- Project card（项目卡片）
- Project column（项目列）
- Public（公开）
- Pull request（拉取请求）
- Push（推送）
- Release（发布）
- Repository（仓库）
- Status（状态）
- Team add（团队添加）
- Watch（关注）

我为 WebHook 选择了推送事件，但你可以随意尝试其他任何事件。配置完成后，我简单地对仓库进行了一次更改，并将其推送到主分支。通过在 Azure 门户中查看函数的日志，我可以看到 WebHook 触发器的效果（图 4-26）。

![A451362_1_En_4_Fig26_HTML.jpg](img/A451362_1_En_4_Fig26_HTML.jpg)

图 4-26.

日志显示 Webhook 触发和执行情况

我的函数主体只是将请求写入日志。你可以看到关于推送至仓库的所有信息，包括提交者、时间戳以及我更改的内容。目前这可能没有太大帮助，但你可以看到如何利用 WebHooks 来设置订阅 GitHub 上各种事件的 GitHub 应用。这些应用可用于更新问题跟踪器、触发持续集成构建，甚至部署到不同环境。我们的 GitHub WebHook 示例就到此结束。如果你想了解更多，我发现这是一个不错的资源：[`https://developer.github.com/webhooks/`](https://developer.github.com/webhooks/)。

### 基于 Hello World API 触发器进行构建

为了扩展我们的 HTTP 触发器，我们将创建一个通知服务，该服务利用 Twilio 和 Hello World API 触发器以及输出绑定。我想让这个服务变得有趣，假设它是一个食品配送通知服务，但你可以根据自己的喜好进行定制。为此，我们将回到 Hello World 函数，并将 HTTP 请求从“any”更改为 POST。我喜欢将 API 调用分离到不同的函数中。由于交付无服务器解决方案的目标是快速、事件驱动的设计，我们将坚持这种方法。首先，我们将重新配置函数，所以导航回你的 Hello World 函数。执行以下步骤进行重新配置：

- 在“集成”中，导航到“触发器”。将允许的方法更改为“选择的方法”，并选择 POST 方法。我将路由模板设置为 `orders/`。你也可以这样做。
- 在“输出”中，点击“添加新输出”，并从可用输出中选择 Twilio。
- 对于“消息参数名称”，选择使用函数返回值（如果你愿意，也可以设置自己的参数名称）。
- 我将 Twilio 设置保留为 `TwilioAuthToken` 和 `TwilioAccountSid`。
- 我还将其余参数留空，以便在函数中进行配置。

我们在 Azure 门户中已设置完成，但现在我们需要一个 Twilio 账户以及与该账户关联的信息。要获取这些信息，请前往 [`https://www.twilio.com/try-twilio`](https://www.twilio.com/try-twilio) 免费注册。完成后，你将进入 Twilio 登录页面（图 4-27），该页面会提供你的 Auth Token 和 Account Sid。

![A451362_1_En_4_Fig27_HTML.jpg](img/A451362_1_En_4_Fig27_HTML.jpg)

图 4-27.

从 Twilio 控制台复制两个令牌，以便在函数中使用

这里我想暂停一下，为 Twilio 做个宣传。Twilio 是一个独特的通信开发者平台。开发者利用 Twilio API 为应用程序添加语音、消息和视频功能。通过这样做，他们能够轻松且低成本地为客户提供合适的通信体验。Twilio 通过提供一个连接和优化全球通信网络的软件层来运作。这就是开发者如何使用户能够以极低的成本可靠地呼叫和发送消息给任何人的方式。目前使用 Twilio API 的公司包括 Uber、Lyft 和 Netflix。

虽然我倾向于在云环境中自行构建服务，但我也强烈建议在必要时研究像 Twilio 这样的公共 API。AWS 中与使用 Twilio 等效的服务是 SNS（简单通知服务）。这两个工具都能让你的生活轻松很多，并提供比预期更多的安全性和可靠性。

从 Twilio 获取令牌后，将它们保存在你的应用程序设置中。我将其保存为 `TwilioAuthToken` 和 `TwilioAccountSid`（图 4-28）。你可以任意命名，但需要在函数输出中进行配置。

![A451362_1_En_4_Fig28_HTML.jpg](img/A451362_1_En_4_Fig28_HTML.jpg)

图 4-28.

在应用程序环境设置中保存 Twilio 令牌和 Sid

为了有效地使用 Twilio 集成，我们还需要从 Twilio 获取一个外发电话号码。他们会在 [`https://www.twilio.com/console/phone-numbers/incoming`](https://www.twilio.com/console/phone-numbers/incoming) 免费提供一个号码。你将使用此号码从你的函数发送短信。存储此号码并记住它，以备后用。

如果你导航回我们的函数，我们将配置 Twilio 输出绑定的 `function.json` 文件。Twilio 输出绑定有一个特定的结构，我们将遵循该结构以便将其集成到我们的函数中。`function.json` 将提供以下属性：

```json
```

*   `name`：函数代码中用于 Twilio SMS 文本消息的变量名。

*   `type`：必须设置为`twilioSms`。

*   `accountSid`：此值必须设置为一个应用设置名称，该设置保存您的 Twilio 帐户 SID。

*   `authToken`：此值必须设置为一个应用设置名称，该设置保存您的 Twilio 身份验证令牌。

*   `to`：此值设置为短信发送到的电话号码。

*   `from`：此值设置为短信发送自的电话号码。

*   `direction`：必须设置为`out`。

*   `body`：如果你不需要在函数代码中动态设置短信文本消息，此值可用于硬编码该消息。

我的最终`function.json`文件如下所示：

```json
{
"bindings": [
{
"authLevel": "function",
"type": "httpTrigger",
"direction": "in",
"name": "req",
"route": "orders/",
"methods": [
"post"
]
},
{
"type": "http",
"direction": "out",
"name": "res"
},
{
"type": "twilioSms",
"name": "$return",
"accountSid": "TwilioAccountSid",
"authToken": "TwilioAuthToken",
"direction": "out"
}
],
"disabled": false
}
```

至此，我们应已完成所有设置，可以着手编写函数了。首先，我们需要引入 Twilio，以便使用 Twilio 客户端发送消息。然后，我们只需接收数据、解析数据，并将其发送到消息中。`index.js`文件的内容应如下列表 [4-1] 所示。

```javascript
var client = require('twilio')(process.env.TwilioAccountSid, process.env.TwilioAuthToken);
module.exports = function (context, req) {
console.log(req.body.name);
if(req.body.name && req.body.phoneNumber){
client.messages.create({
from: '+18178544390',
to: req.body.phoneNumber,
body: "Hello " + req.body.name + "! Your order of " + req.body.order + " is on the way."
}, function(err, message) {
if(err) {
console.error(err.message);
}
});
}
else {
console.error("Please include a request body with a name and a phone number");
}
};
```

Listing 4-1. Body of the `index.js` file for our Twilio function

由于使用了 Node 模块，我们还需要一个`package.json`文件。准备好这些之后，最棘手的部分实际上是将其上传到 Azure。这就是 Azure 有点棘手的地方。你不能直接从控制台上传整个文件夹。这意味着你要么在上传前逐个选择所有文件，要么使用像 Serverless 这样的框架来帮助你上传（我推荐的方案），或者使用 Azure 的在线命令行工具。我将逐步演示第三种方案，以便我们对它有大致了解。但在实践中，我绝对会使用 Serverless。我希望这是将来能有所改变的事情。最困难的不应该是在上传项目这一环，但实际上它确实有点让人身心俱疲。

在控制台的项目中准备好`index`、`function`和`package.json`文件后，导航至`<functionname>.scm.azurewebsites.net`。这是你带有 Kudu 的函数 URL。简单介绍一下背景，Kudu 是一个可由 Git 触发的部署框架。它实际上与 Visual Studio Online 非常相似。我在客户现场使用过 VSOnline，刚开始使用 Kudu 时，我发现两者有很多相似之处。你可以签入代码，创建用于构建和运行代码及测试的构建定义，然后将内容推送到 Azure 网站。

Kudu 的另一个好处，我们将会看到，是能够在线对你的代码拥有更多的访问权限和控制权。我最初开始使用 Azure 时最大的挫折之一就是无法控制我的项目。我花了大量时间寻找上传 node 模块的解决方案，并尝试通过 Cloud Shell 物理上传它们，但都无济于事。我甚至给一位导师发邮件，询问他是如何在 Azure Functions 中使用 node 模块的；他的回答是他从未成功过，并完全切换到了另一个运行时来避免这个麻烦。

当我在网上终于找到解决方案时，就是使用 Kudu 直接与你的代码交互。我们现在就这样做，以便更好地理解如何在云中导航和访问你的代码，以及 Kudu 的优势。

当你首次访问该站点时，只会看到仪表板。我们将进入调试控制台（图 4-30），以便能够访问我们的代码。导航到包含`package.json`的应用程序根目录，并在控制台中使用`npm install`来安装我们所需的 NPM 包。

![A451362_1_En_4_Fig29_HTML.jpg](img/A451362_1_En_4_Fig29_HTML.jpg)

图 4-29。这是导航到调试控制台时 Kudu 仪表板的样子。

> **注意：**
>
> 如果`NPM install`不起作用，你可以直接将你的`npm_modules`文件夹拖放到 Kudu 的项目结构中。我过去在使用 Kudu 进行 NPM 安装时遇到过问题。

NPM 模块上传完毕后，我们可以导航回仪表板，使用我们之前用过的 POST 体来测试函数。我的如下所示：

```json
{
"name": "Maddie",
"order": "Mac 'n Cheese",
"phoneNumber": "1XXXXXXXXXX"
}
```

你使用电话号码和订单来构建你的消息。我给自己发了短信进行测试，但也可以随意用你的新应用程序去骚扰一个朋友。测试后不久，你应该会收到一条包含你消息的短信。要在测试环境之外触发此函数，你可以使用 Postman 或其他工具来调用函数 URL。

要触发一个函数，你需要向一个由函数应用 URL 和函数名称组合而成的 URL 发送 HTTP 请求：

`https://{function app name}.azurewebsites.net/api/{function name}`

如果你指定了方法，你的 URL 无需引用特定函数。因此，我们实际的函数 URL 是：`https://beginningserverless.azurewebsites.net/api/orders/`。

瞧！你就拥有一个简单的可定制通知应用程序了（图 4-30）。

![A451362_1_En_4_Fig30_HTML.jpg](img/A451362_1_En_4_Fig30_HTML.jpg)

图 4-30。来自 Twilio 消息应用程序的短信。

在下一个练习中，我们将构建一个与此应用程序连接的存储触发函数。

### 为你的函数增添功能

**练习：** 在此函数的基础上添加更多方法和 Azure Functions 代理（一项预览功能，允许你将请求转发到其他资源）。你像使用 HTTP 触发器一样定义一个 HTTP 端点，但无需编写当该端点被调用时要执行的代码，而是提供一个指向远程实现的 URL。这允许你将多个 API 源组合成一个客户端易于使用的单一 API 接口。如果你希望将 API 构建为微服务，这一点尤其有用。代理可以指向任何 HTTP 资源，例如：

*   Azure Functions

*   API 应用

*   Docker 容器

*   任何其他托管的 API

要了解更多信息，请访问：`https://docs.microsoft.com/en-us/azure/azure-functions/functions-proxies`。

## 存储事件

对于存储触发的事件，我们将构建一个由队列添加操作触发的应用程序。延续我们关于食物的主题，我们将构建一个订单队列，用于存储传入的配送订单。当新订单被添加到队列时，我们将更新队列，并向之前函数的 URL 发送一个 POST 请求。我们在此应用程序中使用队列，因为它符合配送场景的需求。不过，Azure 提供了多种存储触发器，包括以下几种：

* Azure Blob 存储
* 存储表
* SQL 表
* No-SQL 数据库

我建议在完成队列演示后，再研究一下这些其他选项。虽然 Azure 的存储选项与 AWS 中的类似，但在设置和访问方式上存在一些差异。最好回顾一下第 3 章，并尝试在新的 Azure 环境中实现我们在 AWS 中创建的应用程序。这将为你提供一个很好的基准，以了解在设置、开发和部署方面的差异。

### Azure 队列存储

Azure 队列存储可在应用程序组件之间提供云消息传递。在设计可扩展的应用程序时，组件通常会被解耦，以便它们能够独立扩展。队列存储为应用程序组件之间的通信提供异步消息传递，无论这些组件是运行在云端、桌面、本地服务器还是移动设备上。队列存储还支持管理异步任务和构建处理工作流。

图 4-31 是 Azure 提供的一个示例，用于解释队列的组件。它使用的示例是一个依赖于顺序的图像缩放应用程序。队列服务包含以下组件：

![A451362_1_En_4_Fig31_HTML.jpg](img/A451362_1_En_4_Fig31_HTML.jpg)

**图 4-31.** Microsoft Azure 提供的队列存储示意图

* **URL 格式：** 与函数类似，队列可以通过以下 URL 格式进行寻址：
  * `http://<存储帐户>/queue.core.windows.net/queue`
  * 以下 URL 指向图 4-32 中的队列：[`http://myaccount.queue.core.windows.net/images-to-download`](http://myaccount.queue.core.windows.net/images-to-download)
* **存储帐户：** 对 Azure 存储的所有访问都是通过存储帐户进行的。
* **队列：** 队列包含一组消息。所有消息必须放在一个队列中。请注意，队列名称必须全部小写。
* **消息：** 任何格式的消息，最大 64 KB。消息可在队列中保留的最长时间为 7 天。

Azure 队列的设置和理解相当简单，所以我喜欢使用它们。队列的缺点是对列和行的控制不足。行一旦被执行就会离开队列（但这正是队列的工作方式），并且你只有一个消息列，即正在发送的消息。你从 Azure 获得的列包括：

* `Id`
* `插入时间 (UTC)`
* `过期时间 (UTC)`
* `出队计数`
* `大小`（字节）

就本练习而言，我们使用队列就能完成所有需要做的事情。但是，如果你想添加任何额外信息，可能需要考虑使用其他存储解决方案。

### 创建函数

我们将返回 Azure 门户来创建我们的存储函数。要创建我们的存储函数，请导航回到“新建函数”区域，然后选择 `QueueTrigger` – JavaScript 模板（图 4-32）。保持你的存储帐户连接不变，并将队列名称改为对你的队列有意义的名称。我选择了 `orders`，因为我的队列将是一组订单的集合。

我将我的函数命名为 `Storage`，以便与我们已创建的其他函数区分开来。创建完成后，你会得到一个存根队列函数，你可以使用右侧的测试框对其进行测试。

![A451362_1_En_4_Fig32_HTML.jpg](img/A451362_1_En_4_Fig32_HTML.jpg)

**图 4-32.** 在 Node.js 中创建队列触发函数。

你可以创建一个测试消息并运行它来查看是否有效。但是，我们还没有设置好队列，所以我们需要完成这一步。首先，点击集成边栏底部的 `Documentation` 选项卡（图 4-33）。

提示：这个 `Documentation` 选项卡对于开始使用任何新函数实际上非常有用。Azure 在每个函数内部提供了关于触发器及该函数功能的文档。这使得文档非常易于访问，并减少了你在 Stack Overflow 和 Google 上搜索所花费的时间。

![A451362_1_En_4_Fig33_HTML.jpg](img/A451362_1_En_4_Fig33_HTML.jpg)

**图 4-33.** 从集成文档中获取帐户密钥和连接字符串

这个 `Documentation` 选项卡包含函数的帐户名称、帐户密钥和连接字符串。你将使用帐户名称和密钥来建立队列与函数之间的连接。因此，请复制这些值并保存起来。我们将使用 Microsoft Azure 存储资源管理器创建队列。你需要下载此工具才能使用它。在我们正式开始之前，会稍微多讨论一下 Azure 存储资源管理器。

### Microsoft Azure Storage Explorer

我们将使用 Microsoft Azure Storage Explorer 工具来访问和操作我们的数据。Microsoft Azure Storage Explorer（目前处于预览模式）是微软推出的一款独立应用程序，可让您在 Windows、macOS 和 Linux 上轻松处理 Azure 存储数据。要安装此工具，请访问 [`http://storageexplorer.com/`](http://storageexplorer.com/) 并点击适合您机器的下载包。

下载 Storage Explorer 后，您需要连接到 Azure 存储。点击提供的第三个选项（使用存储帐户名称和密钥），然后输入我们之前从门户网站获取的凭据。图 4-34 展示了存储附加设置应有的样子。

![A451362_1_En_4_Fig34_HTML.jpg](img/A451362_1_En_4_Fig34_HTML.jpg)

图 4-34. 使用帐户信息建立与 Azure 存储的连接

完成后续的设置步骤，这将建立与您 Azure 帐户及各种存储功能的连接。连接建立后，您会在“存储帐户”下看到您的应用程序，并看到队列、Blob 容器、文件共享和表等选项。

我刚入职时，负责一个使用 SQL 数据库数据的 Azure 机器学习项目。我的首要任务之一是将这些数据托管到 Azure 中，我通过 SQL Server 完成了这项工作。那简直是一场噩梦。实际上，这个工具非常强大，可以让您在一个位置轻松操作数据。唯一有点困难的是，您需要在本地安装一个全新的工具才能使用这些功能。我更希望这个工具能托管在 Azure 中，不过鉴于它目前还处于预览模式，这种情况未来可能会有变化。与此同时，这是我在与 Azure 存储交互时推荐使用的工具。

在“队列”下，右键单击并选择“创建队列”。给它一个与您在 Azure 函数设置中相同的名称（`"orders"`）。我们可以通过单击“添加消息”并向队列中添加一条消息来测试模板函数。这应该会触发我们的函数；然后从队列中移除该消息。图 4-35 展示了我们的队列应有的样子。

![A451362_1_En_4_Fig35_HTML.jpg](img/A451362_1_En_4_Fig35_HTML.jpg)

图 4-35. 我们可以通过向队列添加一个项目来测试函数

对于我的测试消息，我只是向队列提供了一段文本并发送出去（图 4-36）。

![A451362_1_En_4_Fig36_HTML.jpg](img/A451362_1_En_4_Fig36_HTML.jpg)

图 4-36. 向您的队列添加一条消息

我们可以返回 Azure 门户并检查函数的日志，以确保我们的消息已发送和接收。如果成功，您应该会看到一条类似于图 4-37 所示的消息。

![A451362_1_En_4_Fig37_HTML.jpg](img/A451362_1_En_4_Fig37_HTML.jpg)

图 4-37. 队列测试的成功日志

如果我们已确认队列已连接到 Azure 并正在触发我们的函数，我们就可以继续完善我们的 `index`、`function` 和 `package.json` 文件了。

### 完成函数

为了编写我们的函数，我们将使用上一个练习中的 HTTP POST 端点向其发送一个请求订单。如果您还记得，这个 URL 是：

[`https://beginningserverless.azurewebsites.net/api/orders/`](https://beginningserverless.azurewebsites.net/api/orders/)

我们将使用 Node 的 `request` 包来处理这个请求。为此，我们必须创建另一个 `package.json` 文件并将其包含在依赖项中。我的 `package.json` 文件如下所示：

```json
{
  "name": "azure-nodejs",
  "version": "1.0.0",
  "description": "用于存储触发器的 Azure 函数",
  "main": "handler.js",
  "keywords": [
```


"azure",

"serverless"

],

"dependencies": {

"request":"².81.0"

}

}

```

我们需要将此文件上传到我们 Azure 应用程序中的项目。然后我们需要返回 Kudu 仪表板，并在项目文件夹内执行 NPM 安装，以确保包含了运行应用程序所需的正确节点模块。完成后，我们就可以继续完成我们的函数了。

`Request` node 模块旨在成为进行 http 调用的最简单方式。它默认支持 HTTPS 并遵循重定向。第一个参数可以是 URL 或 options 对象。唯一必需的选项是 `uri`；其他都是可选的。

*   `uri` || `url` : 完全限定的 URI 或已解析的 URL 对象。
*   `baseUrl` : 完全限定的 `uri` 字符串，用作基础 `url`。与 `request.defaults` 结合使用时最有用，例如当您想向同一个域名发送多个请求时。如果 `baseUrl` 是 [`https://example.com/api/`](https://example.com/api/) ，那么请求 `/end/point?test=true` 将获取 [`https://example.com/api/end/point?test=true`](https://example.com/api/end/point?test=true) 的内容。当提供了 `baseUrl` 时，`uri` 也必须是字符串。
*   `method` : HTTP 方法（默认值：GET）
*   `headers` : HTTP 头部（默认值：{}）

有关 `Request` 模块的更多信息，请访问 [`https://www.npmjs.com/package/request`](https://www.npmjs.com/package/request) 。

根据所描述的请求参数，我们将创建一个 options JSON 对象，填入我们自己的值，并将 JSON 变量设置为传入的 `myQueueItem`。清单 4-2 展示了一个用于处理队列请求并将其发送到下一个函数的完整函数。

```

var request=require('request');

module.exports = function (context, myQueueItem) {

context.log('JavaScript 队列触发器函数已处理工作项', myQueueItem);

if(myQueueItem.name && myQueueItem.order && myQueueItem.phoneNumber) {

var options = {

url: 'https://beginningServerless.azurewebsites.net/api/orders/',

method: 'POST',

headers: {

'Content-Type': 'application/json'

},

json: myQueueItem

};

request(options, function(err, res, body) {

if (res && (res.statusCode === 200 || res.statusCode === 201)) {

console.log(body);

}

});

}

else (

console.log("没有要处理的内容")

)

context.done();

};

清单 4-2.  一个接收队列项并将其提交给我们的 HTTP 函数的函数

```

部署此函数后，我们可以通过再次在队列中创建一条消息并提交来测试它。如果一切设置正确，我们应该能够在“存储”函数和 HTTP 函数的日志中看到我们的消息。您也应该会继续收到您创建的每条消息的文本。

**提示**：如果您在查看更改时遇到问题，请确保您的端点正确，并且队列名称在 Storage Explorer 和 Azure 中一致。配置比代码更可能是问题所在，而配置真正重要的地方就是这两处。

另外要记住的一点是，我们设置 HTTP 函数的方式是接收一个具有特定结构的 POST 请求体。该结构是：

```

{

"name": "",

"order": "",

"phoneNumber": "1XXXXXXXXXX"

}


因此，为了让我们的 HTTP 函数能够正确处理传入的队列消息，必须满足以下两个条件之一。

1.  我们必须将所有队列消息结构化为 JSON 对象，并确保每个条目都包含 `name`、`order` 和 `phone number`。
2.  我们必须重新设计 HTTP 函数，使其能够接受字符串形式的消息并直接发送该消息。

我选择将队列消息结构化为 JSON 值，以测试并确保消息能完整地走通整个流程。在添加初始消息后，我首先进入存储函数并检查日志，确认它已接收并发送了消息。图 4-38 展示了我的结果。

![A451362_1_En_4_Fig38_HTML.jpg](img/A451362_1_En_4_Fig38_HTML.jpg)

**图 4-38.** 存储函数已被我们队列中的消息触发

确认消息顺利到达第一步后，我查看了 HTTP 函数日志，以确保它也顺利通过了第二步（图 4-39）。

![A451362_1_En_4_Fig39_HTML.jpg](img/A451362_1_En_4_Fig39_HTML.jpg)

**图 4-39.** HTTP 函数日志显示消息已通过文本形式接收并发送

不久之后，我收到了一条短信，内容正是我添加到队列中的消息。如您所见，在 Azure 中设置一个存储触发的函数非常快速和简单，尤其是使用存储资源管理器。食品配送通知系统只是将存储作为触发器的一个应用示例，但应用场景远不止于此。

### 添加到你的函数

在本练习中，我们将重构应用的流程。HTTP 请求现在将成为第一步，而存储事件函数将成为第二步。我们将继续使用 `POST` 请求访问 HTTP 函数，但不再发送短信，而是使用我们想要发送的已解析消息来更新队列。当该消息被添加到队列时，将触发第二个 Lambda 函数，该函数将向客户发送短信。这将让你有机会在 Azure 函数中使用 Node 操作队列数据。如果你想更进一步，甚至可以研究 Blob 存储，将图片添加到存储中，以便将图片也发送给用户。Azure 的 Blob 存储与我们上一章使用的 AWS S3 非常相似。Blob 存储的常见用途包括：

*   直接向浏览器提供图片或文档
*   存储文件以供分布式访问
*   流式传输视频和音频
*   存储用于备份和恢复、灾难恢复及归档的数据
*   存储供本地或 Azure 托管服务分析的数据

下图将帮助您更好地理解 Blob 存储如何在 Azure 中工作。

![A451362_1_En_4_Figa_HTML.jpg](img/A451362_1_En_4_Figa_HTML.jpg)

要了解更多信息，请访问 [`https://docs.microsoft.com/en-us/azure/storage/storage-nodejs-how-to-use-blob-storage`](https://docs.microsoft.com/en-us/azure/storage/storage-nodejs-how-to-use-blob-storage)。

## 结论

在本章中，我们探讨了 Azure Functions 中的 HTTP 触发器和存储触发器。我们研究了在 Azure 和 AWS 中开发的一些差异，并发现了创建函数过程中的诸多不同点。我们还深入了解了用于 API 触发器的 WebHook 和 HTTP 请求，并看到了如何在日常应用中使用它们。至此，你应该能够熟练编写 Node 函数并将其部署到 AWS 或 Azure 中。你应该对 Azure 的配置（以及这些配置的位置）与 AWS 的对比有了更好的理解，并且应该更清楚地知道为什么会优先选择某一家供应商。在下一章中，我们将继续构建无服务器应用。我们将研究 Google Cloud，构建几个 Cloud Functions，探索其 UI，并继续分析不同供应商之间的差异。

# 5. Google Cloud

在本章中，我们将使用 Google Cloud Platform 开发无服务器应用，并探讨 Google 作为云提供商与 Azure 和 Amazon 之间的差异。为了创建这些应用，我们将使用 Cloud Functions、HTTP 请求、Google Cloud Storage bucket 以及 Cloud Pub/Sub 主题。我们还将探索 HTTP 和存储触发函数的不同用例，以便更好地理解无服务器应用的广度和深度。在本章结束时，我们将拥有三个无服务器应用，并获得使用多个 Google Cloud 服务的实践经验。

**注意**

在本书出版时，Google Cloud 的 Cloud Functions 目前处于 Beta 版本。其 API 可能会以不向后兼容的方式更改，并且不受任何 SLA 或弃用策略的约束。在我们进行这些练习时，请牢记这一点。

## 探索 UI

在开始开发函数之前，我们将先探索 Google Cloud UI。我建议你在本节之外自行探索，以真正熟悉 Google Cloud 的工作方式。Azure 和 AWS 有许多不同之处，但对我来说，学习 Google Cloud 肯定有更多的学习曲线。我认为这在很大程度上与我熟悉 AWS 以及 Google Cloud 引入的新概念有关，因此我们将在过程中确保探索这些差异。首先，你需要一个 Google 帐户才能访问 Google Cloud UI。登录控制台 [`https://console.cloud.google.com/`](https://console.cloud.google.com/) 后，你的仪表板将显示按功能分组（与 AWS 和 Azure 非常相似）的 Google 服务列表。图 5-1 展示了 Google Cloud 提供的所有服务概览。

![A451362_1_En_5_Fig1_HTML.jpg](img/A451362_1_En_5_Fig1_HTML.jpg)

**图 5-1.** Google Cloud Platform 提供了许多服务，从计算服务到网络服务再到存储。我们将探索 Functions、API 管理器、存储和 IAM。

至此，你已经学习了 Amazon 和 Azure 中许多对应同一概念的不同术语。表 5-1 提供了这三个平台的概念映射表，以便在本章中保持术语清晰。

**表 5-1.** 云提供商概念表

| 概念 | AWS 术语 | Azure 术语 | Google 术语 |
| --- | --- | --- | --- |
| 数据中心 | 区域 | 区域 | 区域 |
| 抽象数据中心 | 可用区 | 可用区 | 可用区 |
| 边缘缓存 | CloudFront |  | POP (多种服务) |
| 计算：IaaS | EC2 | 虚拟机 | Google Compute Engine |
| 计算：PaaS | Elastic Beanstalk | 应用服务, 云服务 | Google App Engine |
| 计算：容器 | EC2 容器服务 | Azure 容器服务, Service Fabric | Google Container Engine |
| 网络：负载均衡 | Elastic Load Balancer | 负载均衡器 | 负载均衡 |
| 网络：对等连接 | Direct Connect | ExpressRoute | Cloud Interconnect |
| 网络：DNS | Route 53 | DNS | Cloud DNS |
| 存储：对象存储 | S3 | Blob | Cloud Storage |
| 存储：文件存储 | Elastic File System | 文件存储 | Avere |
| 数据库：RDBMS | RDS | SQL 数据库 | Cloud SQL |
| 数据库：NoSQL | DynamoDB | 表存储 | Cloud Datastore, Bigtable |
| 消息传递 | SNS | 服务总线 | Cloud Pub/Sub |

### 导航

Google Cloud 的控制台非常直观且易于访问。与 Azure 类似，您可以配置和自定义控制台布局，使其符合您的需求。同样与 Azure 类似，Google Cloud 为用户提供了 Google Cloud Shell。您可以在控制台顶部蓝色栏的右上方找到它。Google Cloud Shell 是一个用于管理 Google Cloud Platform 上托管资源的环境。

该 Shell 已预装并配置好 Cloud SDK。我喜欢这一点，因为它减少了本地机器的设置工作，并使所有操作都可通过门户轻松访问。为了测试，您可以打开 Cloud Shell 并输入：

```
gcloud –version
```

```
这会列出已安装的 Cloud SDK 组件及其版本（图 5-2）。

![A451362_1_En_5_Fig2_HTML.jpg](img/A451362_1_En_5_Fig2_HTML.jpg)

图 5-2.
Cloud Shell 已预装并运行 Cloud SDK，以及多个组件

在控制台中，我们可以访问项目信息、已使用的资源、计费和错误报告。您当前所在的项目显示在蓝色栏的左上方。现在，我正处于为本教程创建的 Hello World 项目中。要创建新项目，您可以点击蓝色栏上的下拉箭头，会弹出一个项目模态框。点击加号即可创建新项目并将其添加到控制台中。现在可以尝试为 Hello World 函数创建项目。

您分配和使用的任何云平台资源都必须属于一个项目。我喜欢将项目视为我所构建内容的组织实体。项目由描述您应用程序的设置、权限和其他元数据组成。单个项目内的资源可以轻松协同工作；例如，通过内部网络通信，但需遵守区域和可用区规则。每个项目包含的资源跨项目边界保持独立；您只能通过外部网络连接将它们互联。

点击个人资料图片旁边的一组点，您可以访问一系列其他选项，包括指定项目的项目设置。点击它后，您会看到一个项目 ID 和一个项目编号。这是识别您项目的两种方式。在使用云平台时，您将在某些命令行和 API 调用中使用这些标识符。

项目编号在您创建项目时自动分配。

项目 ID 是项目的唯一标识符。首次创建项目时，您可以接受默认生成的项目 ID，也可以创建自己的项目 ID。项目 ID 在项目创建后无法更改，因此如果您要创建新项目，请务必选择一个在项目生命周期内都适用的 ID。

在同一个面板中，您可以访问项目的 IAM 权限和角色。这是 Azure 和 Google 共有的一个功能，而 AWS 的做法不同。在 Azure 和 Google 中，服务和资源从控制台层面就按项目划分。在 AWS 中，您也可以这样做，但它并非开箱即用的功能。这意味着在 AWS 中导航时，您会在同一空间看到不同项目的资源，并且必须为特定项目指定 IAM 策略。Google 和 Azure 强制实施这种项目隔离。您对 Google 或 Azure 项目策略所做的任何更改都将应用于整个项目。

### 定价

可以通过门户中的“计费”磁贴访问 Google Cloud 的定价和计费信息。计费控制台让您可以概览账单报表、预算和提醒、交易、导出、付款设置和计费配置。图 5-3 展示了计费门户的概览。

![A451362_1_En_5_Fig3_HTML.jpg](img/A451362_1_En_5_Fig3_HTML.jpg)

图 5-3.
计费面板让您可以概览账单报表，并访问计费账户的权限

您可以创建与特定项目关联的预算，并设定用于各种提醒的指定金额。当达到最低提交金额时，这些提醒会通过电子邮件通知您。Google 还提供了一个直观且易于使用的定价计算器。我们介绍的其他云提供商也提供了此功能。

如果您只是处理独立项目，成本计算器对您来说可能不那么重要，但如果您为他人进行云架构和开发，成本计算器就变得非常重要。Google 的计算器允许您选择计划使用的服务，并定义每项服务的所有规格，从而获得更准确的费用估算。图 5-4 显示了我们即将共同创建的 Hello World 云函数的估算。

![A451362_1_En_5_Fig4_HTML.jpg](img/A451362_1_En_5_Fig4_HTML.jpg)

图 5-4.
成本计算器允许您选择服务、填写信息，并将其添加到您当前的每月估算金额中

云函数的定价仍然非常便宜。云函数根据函数的运行时长、被调用的次数以及为函数预配的资源数量来定价。如果您的函数发出出站网络请求，还会产生额外的数据传输费用。云函数包含一个永久的免费套餐，允许您免费试用该平台。

### 云函数

可以在左侧面板的“计算”和“函数”下访问云函数。Google 还提供了固定选项，因此无论您处于控制台的哪个位置，都可以将“函数”的访问入口保持在屏幕顶部。我使用此功能以便快速访问。云函数控制台让您可以查看当前活跃的函数、区域、触发器、每个函数分配的内存以及上次部署时间。这也是您创建或删除函数的地方。图 5-5 展示了 Google Cloud 控制台的概览。

![A451362_1_En_5_Fig5_HTML.jpg](img/A451362_1_En_5_Fig5_HTML.jpg)

图 5-5.
云函数控制台显示您的活跃函数及其指标

在我们开始创建 Hello World 应用程序时，我们将逐步创建一个函数，但现在，我将快速介绍 Google Cloud 文档中指定的 Google Cloud 函数的一些更具体的差异。

## 安全 IAM

Google Cloud 身份与访问管理（Cloud IAM）使您能够为 Google Cloud Platform 资源创建和管理权限。Cloud IAM 将云平台服务的访问控制统一到一个系统中，并提供一致的操作集。

您可以在项目级别使用角色来设置访问控制。将角色分配给项目成员或服务账号，以确定对您的 Google Cloud Platform 项目及其资源的访问级别。默认情况下，所有 Google Cloud Platform 项目都有一个用户：原始项目创建者。在添加用户作为项目团队成员之前，其他用户均无权访问该项目及其函数。图 5-6 展示了与 Google Cloud 关联的 IAM 流程。

![A451362_1_En_5_Fig6_HTML.jpg](img/A451362_1_En_5_Fig6_HTML.jpg)

图 5-6.
IAM 服务将策略附加到角色和身份，以提供安全访问

### IAM 控制台

IAM 控制台（图 5-7）位于左侧“控制台”信息中心的产品与服务列表下。该控制台为您提供了一个信息中心，其中显示了您当前项目、身份、配额、服务账号、标签、GCP 隐私、设置、加密密钥、代理和角色的 IAM 权限。

![A451362_1_En_5_Fig7_HTML.jpg](img/A451362_1_En_5_Fig7_HTML.jpg)

图 5-7. IAM 信息中心为您提供所有 IAM 资源的概览，并推荐您完成五项安全步骤

该信息中心会列出您当前所在特定项目的权限。这些权限会影响整个“Hello World”项目及其所有资源。要授予权限，请添加一个成员，然后为其选择一个角色。成员可以是个人、域、群组或服务账号。

> **注意：** 在本书出版时，某些角色仍处于 Beta 开发阶段，未来可能会更改或弃用。这些也是基本方法，很可能不会改变。您应能自如使用当前处于 Beta 阶段的角色和服务。

### 角色

使用 Cloud IAM 时，Cloud API 方法要求发出 API 请求的身份拥有使用该资源的适当权限。您可以通过向用户、群组或服务账号授予角色来授予权限。我们将了解三种角色：基本角色、预定义角色和自定义角色。

基本角色是 Cloud IAM 之前就已存在的角色。`Owner`（所有者）、`Editor`（编辑者）和 `Viewer`（查看者）将继续像以前一样工作。这些角色是同心圆式的；也就是说，`Owner`（所有者）角色包含 `Editor`（编辑者）角色中的权限，而 `Editor`（编辑者）角色包含 `Viewer`（查看者）角色中的权限。基本角色可以在项目级分配。

Cloud IAM 提供了额外的预定义角色，这些角色允许对特定的 Google Cloud Platform 资源进行细粒度访问，并防止对其他资源进行不必要的访问。您可以为同一个用户授予多个角色。例如，同一个用户可以在一个项目中拥有“网络管理员”和“日志查看者”角色，还可以在该项目内拥有一个 Pub/Sub 主题的“发布者”角色。

除了预定义角色之外，Cloud IAM 还提供了创建自定义角色的功能。您可以创建一个包含一个或多个权限的自定义 IAM 角色，然后将该自定义角色授予您组织中的用户（图 5-8）。

![A451362_1_En_5_Fig8_HTML.jpg](img/A451362_1_En_5_Fig8_HTML.jpg)

图 5-8. 通过 Google Cloud 可获得的角色列表。您也可以创建角色。

### 政策

您可以通过创建 Cloud IAM 策略来向用户授予角色，该策略是一组定义谁拥有何种访问权限的语句。策略附加到资源上，用于在访问该资源时强制执行访问控制。

Cloud IAM 策略由 `policy` 对象表示。一个策略包含一个绑定列表。一个绑定将一组成员绑定到一个角色。以下代码片段展示了 Cloud IAM 策略的结构：

```json
{
  "bindings": [
    {
      "role": "roles/owner",
      "members": [
        "user:maddie@example.com",
        "group:admins@example.com",
        "domain:google.com",
        "serviceAccount:my-other-app@appspot.gserviceaccount.com"
      ]
    },
    {
      "role": "roles/viewer",
      "members": ["user:maddie@example.com"]
    }
  ]
}
```

关于策略，需要了解的最后一件事是 Google Cloud 将其按层级进行组织。这个层级由“组织”→“项目”→“资源”定义。图 5-9 展示了一个云平台资源层级示例。组织节点是层级中的根节点，项目是组织的子节点，其他资源是项目的子节点。每个资源只有一个父级。

![A451362_1_En_5_Fig9_HTML.jpg](img/A451362_1_En_5_Fig9_HTML.jpg)

图 5-9. 通过 Google Cloud 可获得的角色列表。您也可以创建角色。

## 您的第一段代码

现在，我们对 Google Cloud 及其功能有了更好的理解，可以开始使用 Google Functions 创建我们的无服务器应用程序了。如果您已经设置好了项目、SDK、结算和 API，可以直接进入“Hello World”部分。如果没有，请花五分钟时间完成这些设置。

要设置项目，请进入“项目”页面：[`console.cloud.google.com/project`](https://console.cloud.google.com/project)。在此空间中创建一个新的“Hello World”项目。我们还需要启用结算。请按以下步骤操作：

1. 从项目列表中，选择要为其重新启用结算的项目。
2. 打开控制台左侧菜单，选择“结算”。
3. 点击“关联结算账号”。
4. 点击“设置账号”。

接下来，我们要启用 Cloud Functions API：

1. 从项目列表中，选择一个项目或创建一个新项目。
2. 如果“API 管理器”页面尚未打开，请打开控制台左侧菜单，选择“API 管理器”，然后选择“库”。
3. 点击“Cloud Functions API”。
4. 点击“启用”。

您可以通过从此处下载正确的软件包来安装 Google Cloud SDK：

[`cloud.google.com/sdk/docs/`](https://cloud.google.com/sdk/docs/)

至此，您应该已经具备了开始开发无服务器函数所需的所有先决条件。

### 你好，世界

我们将首先在 Cloud Functions 控制台中创建一个新函数。要进入该控制台，请从仪表盘导航至 Cloud Functions。如图 5-10 所示，我们将创建一个新函数，将其命名为 `hello-world`，并赋予以下属性：

![A451362_1_En_5_Fig10_HTML.jpg](img/A451362_1_En_5_Fig10_HTML.jpg)

图 5-10. Google Cloud 为 Cloud Functions 提供了简易的设置方式

-   名称：`hello-world`
-   区域：`us-central1`
-   已分配内存：`128 MB`
-   超时时间：`60 秒`
-   触发器：`HTTP 触发器`
-   存储桶：`hello-world`

我们将选择一个 HTTP 触发器，使其成为我们 HTTP 触发器函数的基础函数。Google 与 Azure 类似，都会提供一个 URL 用于访问和触发您的 HTTP 函数。借助这个 URL，我们无需搭建一整套 API 就能测试和运行函数。任何函数的配置都需要名称、触发器、区域、内存、超时时间、源代码和源存储桶。函数名不必全局唯一，只需在您的函数范围内唯一即可。Google Cloud 还允许您选择联机编辑代码或上传 zip 包。由于此函数将很简单且小巧，我们可以选择联机编辑。

Google 提供的 `hello-world` HTTP 触发函数会获取传入的请求体并将其返回给控制台供用户查看。该函数会响应任何在其请求体中提供了 `"message"` 字段的 HTTP 请求。为了测试它并熟悉这个新环境，我们将使用 Google 提供的 `hello-world` HTTP 函数。创建完成后，您应该能看到它出现在函数列表中。单击该函数，您将可以访问常规监控、触发器配置、源代码和测试功能。

查看测试功能，这里有一个输入框，允许我们定义触发事件。还有一个输出框，会向我们显示日志中的结果。首先，我们创建一个简单的测试事件来跟我们打个招呼。

```json
{
  "message": "Hi Maddie"
}
```

图 5-11 展示了此测试方法的执行情况。

![A451362_1_En_5_Fig11_HTML.jpg](img/A451362_1_En_5_Fig11_HTML.jpg)

图 5-11. 该函数输出与输入相同的内容，并向我们发送详细说明触发器的日志

该函数应触发一个与输入非常相似的输出，并且还应触发函数的日志记录。如果您点击“查看此函数执行的所有日志”，您将进入 Stackdriver 日志记录界面。您也应该能够公开访问此日志。如果您获取该函数的 URL，将其连同请求一起复制到 Postman 中，您应该会得到相同的结果（图 5-12）。

![A451362_1_En_5_Fig12_HTML.jpg](img/A451362_1_En_5_Fig12_HTML.jpg)

图 5-12. 向我们的 Hello World 函数发送的 Postman POST 请求

接下来，我们将了解 Stackdriver 日志记录。这对于调试和构建我们的函数非常有帮助。

### Stackdriver 日志记录

Stackdriver 日志记录使我们能够存储、搜索、分析、监控来自 Google Cloud Platform 和 AWS 的日志数据和事件，并对其设置警报。实际上，我还没有将它与 AWS 一起使用过，但这种集成是至关重要的一步。许多公司因担心供应商锁定而害怕向云端迁移。拥抱这种担忧并提供解决方案的提供商正通过提高集成度来采取正确行动。

Stackdriver API 会接收来自任何来源的任何日志数据。这非常棒，因为它还允许实时分析这些日志数据。Stackdriver 日志记录包含以下功能：

-   **自定义日志/摄取 API**：Stackdriver Logging 有一个公共 API，可用于将来自任何源的任何自定义日志写入该服务。
-   **AWS 集成/代理**：Stackdriver Logging 使用 Google 定制和打包的 Fluentd 代理，该代理可以安装在任何 AWS 或 Cloud Platform VM 上，以从 Cloud Platform 实例（Compute Engine、托管 VM、容器）以及 AWS EC2 实例摄取日志数据。
-   **日志保留**：允许您在 Stackdriver Logging 中保留日志 30 天，并提供一个一键配置工具，用于在 Google Cloud Storage 中更长时间地归档数据。
-   **日志搜索**：一个用于搜索、切片和切块以及浏览日志数据的强大界面。
-   **基于日志的指标**：Stackdriver Logging 允许用户从日志数据创建指标，这些指标会无缝地出现在 Stackdriver Monitoring 中，用户可以在其中可视化这些指标并创建仪表盘。
-   **日志警报**：与 Stackdriver Monitoring 集成，允许您对日志事件设置警报，包括您已定义的基于日志的指标。
-   **使用 BigQuery 进行高级分析**：一键配置即可将数据实时导出到 BigQuery，以进行高级分析和类似 SQL 的查询。
-   **使用 Cloud Storage 进行归档**：将日志数据导出到 Google Cloud Storage 进行归档，以便您以经济高效的方式长时间存储数据。
-   **使用 Cloud Pub/Sub 流式传输日志**：通过 Cloud Pub/Sub 将日志数据流式传输到第三方解决方案或您选择的自定义端点。
-   **Splunk 和 Logentries 集成**：Stackdriver Logging 支持与 Splunk 和 Logentries (Rapid7) 轻松集成。
-   **审计日志记录**：可以使用 Stackdriver 日志查看器、API 和 `gCloud CLI` 来访问审计日志，这些日志捕获了 Google Cloud Platform 中的所有管理员和数据访问事件。

Stackdriver 让我想起了很多 AWS 中的 CloudWatch。AWS 提供了将 CloudWatch 日志发送到 Elasticsearch 的选项。这为您提供了许多与我们在 Google Cloud Stackdriver 中看到的相同的功能。它是所有日志记录的中央存储库。如果在触发我们的 hello world 项目后导航到它，您将看到该操作的所有日志。它们按时间段排序，并为您提供精确的传入请求。图 5-13 将让您更好地了解 Stackdriver 日志记录的工作原理。

![A451362_1_En_5_Fig13_HTML.jpg](img/A451362_1_En_5_Fig13_HTML.jpg)

图 5-13. Stackdriver 允许您访问特定日期的指标、日志导出以及函数上的日志记录

Stackdriver 允许您访问来自您的基础架构平台、虚拟机、容器、中间件和应用层的日志、指标、追踪和其他信号，以便您能够从最终用户一路追踪问题到您的后端服务和基础架构。对分布式系统、自动扩展和临时资源的原生支持意味着您的监控能够与您的现代架构无缝协作。

如果您点击 Google Cloud 的汉堡菜单图标，您将看到一个专门用于 Stackdriver 的完整部分。该部分包括监控、调试、日志记录、追踪和错误报告。我们主要会用到日志记录功能，但了解 Stackdriver 的完整功能也是件好事。

### Stackdriver 调试器

`Stackdriver Debugger`（图 5-14）允许你在不停止或减慢应用程序的情况下，在任何代码位置检查其状态。该调试器可以让你更轻松地查看应用程序状态，而无需添加日志记录语句。为了举例说明如何使用调试器，我将前往控制台并启用调试器以访问我的 GitHub。

![A451362_1_En_5_Fig14_HTML.jpg](img/A451362_1_En_5_Fig14_HTML.jpg)

图 5-14。Stackdriver 允许你调试代码，并为源代码提供多个选项。

GitHub 会要求你授予 Google Cloud 访问你仓库的权限。完成授权后，你可以从仓库中选择一个想要查看的源文件。我一直与一些同事在开发一个 Alexa Skills 项目，因此我将打开该仓库并查看一下。你也可以随意探索自己的代码。在调试期间，你的用户不会受到任何影响。使用生产环境调试器（图 5-15），你可以捕获局部变量和调用堆栈，并将其链接回源代码中的特定行位置。你可以借此分析应用程序的生产状态，并了解代码在生产环境中的行为。

![A451362_1_En_5_Fig15_HTML.jpg](img/A451362_1_En_5_Fig15_HTML.jpg)

图 5-15。Stackdriver 允许你在调试模式下查看生产代码。

### 阶段存储桶

Google Cloud 使用阶段存储桶的概念来暂存和部署你在 Google Cloud 中的代码。在创建存储触发器函数时，我们会更深入地了解存储桶，但现在先进行一个高层次概述会很有用。在 Google 中，`Buckets` 资源代表 Google Cloud Storage 中的一个存储桶。所有存储桶共享一个全局命名空间，这意味着每个存储桶名称必须是唯一的。

`Buckets`（图 5-16）包含对象，这些对象可以通过各自的方法进行访问。除了 `ACL` 属性之外，存储桶还包含 `bucketAccessControls`，用于对现有存储桶的访问控制进行细粒度操作。存储桶始终由项目团队的所有者组拥有。

![A451362_1_En_5_Fig16_HTML.jpg](img/A451362_1_En_5_Fig16_HTML.jpg)

图 5-16。我的云函数的存储存储桶。

这里存储着我们云函数的代码。你可以从存储桶中访问它，还可以创建、上传文件和文件夹。对我来说，这个界面与 AWS S3 非常相似，使用简单、易于理解且访问方便。

在继续学习 HTTP 事件触发函数之前，我们将向 Hello World 函数中添加一些内容。我们应该了解的请求参数包括：

*   `Request.method`（例如 `POST`）
*   `Request.get('x-myheader')`（例如 `"123"`）
*   `Request.query.foo`（例如 `"baz"`）
*   `Request.body.text`（例如 `"something"`）

我们将扩展 Hello World 函数，使其能够处理不同类型的请求。我们将使用 `request.method` 参数来指定在不同情况下执行何种操作。清单 5-1 中的代码演示了如何处理这一点。

```javascript
function handlePUT(req, res) {

//处理 PUT 请求

console.log(req.body.message);

res.status(200).send('PUT 成功: ' + `Hello ${name || 'World'}!`);

};

function handleGET(req, res) {

//处理 GET 请求

}

console.log(req.body.message);
```


## 处理多个 HTTP 请求

```javascript
res.status(200).send('GET 成功: ' + `Hello ${name || 'World'}!`);
```

```javascript
/**
 * @param {Object} req Cloud Function 请求上下文。
 * @param {Object} res Cloud Function 响应上下文。
 */
exports.helloWorld = function helloWorld (req, res) {
  let name =null;
  switch (req.method) {
    case 'GET':
      handleGET(req, res);
      break;
    case 'PUT':
      handlePUT(req, res);
      break;
    default:
      res.status(500).send({ error: '出错了！' });
      break;
  }
};
```

清单 5-1。此代码演示了如何在一个文件中处理多个 HTTP 请求。

在这段代码中，我们根据请求类型改变响应。你应该能够在 Postman 中看到这些结果。你将看到我们之后如何利用这一点。在无服务器架构中，通常更好的做法是在代码中将这些请求彼此分离。为此，每个请求应有一个单独处理执行的云函数。

我们仍然可以在更单一的函数中使用 `request.method` 属性来双重检查传入的请求是否有效。了解传入请求的结构也很重要。请求体会根据内容类型自动解析，并填充到请求对象的 `body` 中。图 5-17 展示了 Google 接受的请求类型。

![A451362_1_En_5_Fig17_HTML.jpg](img/A451362_1_En_5_Fig17_HTML.jpg)

图 5-17。各种内容类型的示例请求体。

我们可以使用类似于之前确定方法时编写的 `switch` 语句来测试不同的请求体。在我们的 `POST` 和 `GET` 函数内部，将包含一个用于查找内容类型并返回相应响应的 `switch` 语句。以下代码演示了这一点。

```javascript
/**
 * @param {Object} req Cloud Function 请求上下文。
 * @param {Object} res Cloud Function 响应上下文。
 */
exports.helloWorld = function helloWorld (req, res) {
  let name =null;
  switch (req.method) {
    case 'GET':
      handleGET(req, res);
      break;
    case 'PUT':
      handlePUT(req, res);
      break;
    default:
      res.status(500).send({ error: '出错了！' });
      break;
  }
};

function handlePUT(req, res) {
  //处理 PUT 请求
  switch (req.get('content-type')) {
    // '{"name":"Maddie"}'
    case 'application/json':
      name = req.body.name;
      break;
    // 'name=Maddie'
    case 'application/x-www-form-urlencoded':
      name = req.body.name;
      break;
  }
  console.log(req.body.message);
  res.status(200).send('PUT 成功: ' + `Hello ${name || 'World'}!`);
};

function handleGET(req, res) {
  //处理 GET 请求
  switch (req.get('content-type')) {
    // '{"name":"Maddie"}'
    case 'application/json':
      name = req.body.name;
      break;
    // 'name=Maddie'
    case 'application/x-www-form-urlencoded':
      name = req.body.name;
      break;
  }
  console.log(req.body.message);
  res.status(200).send('GET 成功: ' + `Hello ${name || 'World'}!`);
};
```

如果我们使用带有 JSON 对象的 PUT 请求在 Postman 中测试此代码，应该会在 `handlePUT` 函数中的 `application/json` 内容类型下（图 5-18）收到定义的响应。

![A451362_1_En_5_Fig18_HTML.jpg](img/A451362_1_En_5_Fig18_HTML.jpg)

图 5-18。Postman PUT 请求返回在 `PUT` 函数中通过 `application/json` switch case 语句指定的响应。

现在，我们对如何在 Google Cloud 函数中处理请求和响应有了基本了解，接下来便可以着手创建一个功能更完整的 HTTP 触发器函数。

## HTTP 事件

我们的 HTTP 触发函数将利用 Google Cloud 的多个组件来创建一个通知系统。对于 HTTP 事件，我们将使用一个 `POST` 请求和 Firebase 实时数据库。我目前正在做一个 Alexa 技能项目，该项目从酒店客房为客人创建请求。我将基于该系统来实现此函数的功能。

我们的应用程序将接收一个包含房间号和服务请求的 `POST` 请求，并将其发布到数据库。我们的 HTTP 事件将处理包含新客人信息的 `POST` 请求，并将该信息添加到一个客人存储桶中。随后，此对象上传操作将触发存储函数，并与 Firebase 集成以通知客人。图 5-19 展示了接下来几个练习的整体架构规划。

![A451362_1_En_5_Fig19_HTML.jpg](img/A451362_1_En_5_Fig19_HTML.jpg)

图 5-19。

`POST` 请求将获取一个房间号，并在数据库中为其添加客人数据。

首先，我们继续创建另一个 HTTP 触发函数。我选择创建一个新的存储桶，只是为了将所有函数服务整合在一起。我还将函数执行目标改为 `httpTrigger`，并在示例代码中也做了相应更改。图 5-20 显示了我的新函数的配置。

![A451362_1_En_5_Fig20_HTML.jpg](img/A451362_1_En_5_Fig20_HTML.jpg)

图 5-20。

`http-function` 的配置。

在继续开发这个函数骨架之前，我们将先设置好 Firebase 环境。在项目的这一部分，我们将使用 Firebase 创建一个数据库，并将其与我们的 Cloud 函数集成。要将函数连接到 Firebase Hosting，我们需要设置 Cloud Functions、编写函数、创建重写规则并部署我们的更改。

### Firebase 实时数据库

Firebase 实时数据库是一个云托管的数据库。数据以 JSON 格式存储，并实时同步到每个连接的客户端。这非常适合我们的场景，因为我们可以直接存储客人和房间号的 JSON 对象。当你使用我们的 iOS、Android 和 JavaScript SDK 构建跨平台应用时，所有客户端共享一个实时数据库实例，并自动接收最新数据的更新。Google Firebase 的一些应用包括：

*   提供动态内容：你可以通过函数执行服务器端逻辑，以返回动态生成的响应。
*   为 SPA 进行预渲染以改善 SEO：这使我们能够创建动态元标签，以便在各种社交网络上进行分享。
*   轻量级 Web 应用：我们可以为我们的 Firebase 托管站点创建一个 API，以便异步检索内容。

对我来说，Firebase 和 Google Cloud 之间一个比较令人困惑的方面是两者的区别。它们彼此集成度很高，共享许多相同的资源和功能。你在浏览 Firebase 门户时会注意到这一点。虽然 Firebase 主要用于移动应用，但你可以利用其可扩展和无基础设施的特性来快速设置和部署无服务器应用。之后，你可以将这些应用与移动平台集成，或者继续按原样运行。

当你首次使用 Firebase 时，系统会提示你创建一个项目，或从 Google Cloud 导入一个项目。对于我们的应用，我们将在 Firebase 内部进行构建，以熟悉这个环境。但我建议在这次练习之后，将所有函数构建在 Google Cloud 的一个项目中，然后将整个项目导入 Firebase。

要创建一个利用 Firebase 的应用，我们必须遵循几个步骤来准备我们的函数。首先，确保你拥有最新版本的 Firebase CLI。你可以通过在终端中运行以下命令来安装最新版本的 Firebase CLI：

```bash
npm install –g firebase-tools
```


这将在你的终端中安装 Firebase 工具包。我们将用它来访问 Firebase 项目，并使用 Cloud 函数进行部署。在这方面，它的功能与 Serverless 框架类似。我们将能够使用 Firebase 工具完全部署我们的项目，而无需压缩和上传项目文件夹。一旦你使用 NPM 安装了 Firebase 工具，如果安装成功，你的终端应该类似于图 5-21。

![A451362_1_En_5_Fig21_HTML.jpg](img/A451362_1_En_5_Fig21_HTML.jpg)

图 5-21.

Firebase 将安装并提供不同的项目部署选项

Firebase 会为你提供一个登录 Google Cloud 账户的 URL。这将允许你直接部署到你的云环境。一旦获得授权，你就可以开始在当前目录中初始化 Firebase 项目。但在执行此操作之前，你需要返回 Firebase 控制台，并创建一个包含 Hosting 的现有项目。为此，请导航到 `console.firebase.google.com` 并点击“创建新项目”。我将我的项目命名为 `http-project`（图 5-22）。

![A451362_1_En_5_Fig22_HTML.jpg](img/A451362_1_En_5_Fig22_HTML.jpg)

图 5-22.

在 Firebase 中创建一个新项目，以便将我们的函数连接到 Firebase Hosting

创建项目后，我们可以在终端中使用以下命令对其进行初始化：

```
firebase use –add
```

这会提示你选择你的项目并为其创建一个别名。继续选择你创建的项目。我选择了 `staging` 作为别名，但你可以随意命名。之后，我们就有了一个包含 Hosting 的现有项目，可以在项目目录中运行以下命令来初始化 Cloud 函数：

```
firebase init functions
```

此命令可完成多项操作。首先，它会创建一个包含 `index.js` 文件的 `functions` 目录。这是我们将要编辑的云函数文件。其次，该命令会在你的项目目录中添加一个 `.firebaserc` 文件。这个文件用于编写别名定义。我们无需修改它，但可以随意查看别名是如何定义的。我这里的文件内容如下：

```
{
  "projects": {
    "staging": "http-project-6da2a",
    "default": "http-project-6da2a"
  }
}
```

最后，`init` 命令会创建一个 `firebase.json` 文件。该文件是当前目录的配置文件。我们将使用这个文件来处理函数内的重写规则。重写规则并非我们的应用所必需，但我们将通过一个示例来学习如何使用它们，以便能熟练运用。借助重写规则，我们可以将匹配特定模式的请求定向到单一目标。

举个例子，当访问某个特定页面时，可以执行一个特定的函数。在我们的应用中，可以想到几种适用此功能的情况。我们可以为 `/guests` 页面设置一个重写规则，触发一个返回当前酒店入住客人列表的访客函数。我们也可以为 `/alerts` 页面设置重写规则，显示所有客人提交的警报信息。在后续构建函数时，请将这些情况铭记于心。

现在，我们将编辑 `index.js` 文件，以便在浏览器中显示我们的 HTTP 请求。以下代码展示了如何实现这一操作。你需要执行 NPM 安装来获取 `cors` 模块。

**注意**

CORS 代表跨域资源共享。启用 `cors` 允许从最初提供资源的域名之外的另一个域名访问资源。

```
'use strict';

const functions = require('firebase-functions');

const cors = require('cors')({origin: true});

exports.alerts = functions.https.onRequest((req, res) => {
  cors(req, res, () => {
    let request = req.query.alert;
    let roomnumber = req.query.roomNumber;
    console.log("alert " + alert + " room " + roomnumber);
    if (!request) {
      request = req.body.alert;
      roomnumber = req.body.roomNumber;
    }
    res.status(200).send(`
      收到的请求
      请求内容: ${alert}
      房间号: ${roomnumber}
    `);
  });
});
```

该代码接收传入的请求，并根据其查询参数进行分离。然后以 HTML 格式将请求返回给用户。我们还需要编辑 `firebase.json` 文件，以便根据方法重定向我们的请求。以下是我选择的重定向函数的方式：

```
{
  "hosting": {
    "public": "functions",
    "rewrites": [
      {
        "source": "/alerts",
        "function": "alerts"
      }
    ]
  }
}
```

这指定了项目拉取的文件夹、我们希望请求定向到的源，以及我们要执行的函数名称。要部署此函数，我们将在根目录中使用 `firebase deploy` 命令：

```
firebase deploy
```

图 5-23 显示了结果。

![A451362_1_En_5_Fig23_HTML.jpg](img/A451362_1_En_5_Fig23_HTML.jpg)

图 5-23. 将我们的 `index.js` 文件部署到 Firebase 托管环境

一旦代码成功部署，我们可以通过在浏览器中直接访问函数 URL 来测试其功能。具体操作是，输入以下包含你请求的 URL：

`https://us-central1-<项目名称>.cloudfunctions.net/alerts?alert=<你的警报信息>&roomnumber=<房间号>`

这将向您创建的函数提交请求，并返回您指定的响应（图 5-24）。

![A451362_1_En_5_Fig24_HTML.jpg](img/A451362_1_En_5_Fig24_HTML.jpg)

图 5-24. 请求被格式化并显示在浏览器中

显然，这不是在浏览器中展示信息的最酷方式，但它仍能让您体会到 Cloud Functions 如何与 Firebase 及其各种应用进行集成。您也可以在 Postman 中访问此请求（图 5-25）。您可以将查询字符串作为请求体的一部分，以测试访问信息的不同方式。

![A451362_1_En_5_Fig25_HTML.jpg](img/A451362_1_En_5_Fig25_HTML.jpg)

图 5-25. Postman 接受相同的请求，并可以接受 JSON 格式的请求体

在本练习中，我们使用 Cloud Functions 与 Firebase 开发了一个应用程序，该程序接收传入的 POST 请求，在浏览器中呈现，并将其提交到 Firebase 实时数据库。现在，既然我们知道函数已被触发，让我们对传入的信息做一些实际的事情。我们将基于当前的 serverless 函数进行构建，以允许传入的数据存储到 Firebase 实时数据库中。为此，我们将编辑函数，使其连接到一个我们命名的数据库，并将每条传入的条目推送到该数据库中。以下代码展示了这一概念的实际应用。

```
'use strict';

const functions = require('firebase-functions');

const admin = require('firebase-admin');

admin.initializeApp(functions.config().firebase);

const cors = require('cors')({origin: true});

const storageModule = require('./storage');

exports.alerts = functions.https.onRequest((req, res) => {
  cors(req, res, () => {
    let alert = req.query.alert;
    let roomnumber = req.query.roomNumber;
    let phoneNumber = req.query.phoneNumber;
    let name = req.query.name;
    console.log("alert " + alert + " room " + roomnumber);
    if (!alert) {
      alert = req.body.alert;
      roomnumber = req.body.roomNumber;
      phoneNumber = req.body.phoneNumber;
      name = req.body.name;
    }
```

admin.database().ref('/alerts').push({alert: alert, roomnumber:roomnumber, phoneNumber: phoneNumber, name: name}).then(snapshot => {

});

res.status(200).send(`

收到的请求

请求内容: ${alert}

房间号: ${roomnumber}

`);

});

});

exports.sendAlert = functions.database.ref('/alerts/{pushId}').onWrite(storageModule.handler);

```

实时数据库是一个 NoSQL 数据库，因此它具有与关系数据库不同的优化和功能。实时数据库 API 的设计旨在仅允许能够快速执行的操作。这使我们能够构建出色的实时体验，无需牺牲响应能力即可服务数百万用户。

如您在此代码中所见，我们首先检查传入的请求参数，以确定请求是通过查询字符串还是 JSON 请求体传入的。然后我们解析请求，并将其馈送到我们项目的实时数据库中的 Alerts 路径。

一旦您完善了此代码，我们可以继续将其重新部署到我们的应用程序。我们将使用相同的`firebase deploy`命令。

**注意**

我们在本练习中使用了`cors`模块，因此在部署之前，请确保已将其添加到您的`package.json`文件中，并已在根文件夹中使用`npm install`命令进行安装。

当代码部署后，我们可以通过在浏览器中访问相同的 URL 来测试我们的更改。我们将使用相同的警报（`alert`）和`roomNumber`查询字符串来调用该函数。我们可以通过几种方式检查函数的执行是否成功。

如果我们导航回 Firebase 门户，在左侧您会看到一个 Database 选项。点击它将带您进入数据库控制台，其中包含实时数据。您应该会在项目名称下看到一个结构化的数据表。在项目名称下方，您将看到您创建的任何路径以及与之关联的数据。我的数据库面板如图 5-26 所示。

![A451362_1_En_5_Fig26_HTML.jpg](img/A451362_1_En_5_Fig26_HTML.jpg)

**图 5-26.** Postman 接受相同的请求，并可以接受 JSON 格式的请求体



`alert`和`roomnumber`与请求时生成的特定键相关联。您可以添加任意数量的属性，这些属性将随请求动态变化。Firebase Realtime Database 数据以 JSON 对象形式存储。Google 将其结构描述为云端托管的 JSON 树。与 SQL 不同，这里没有表或记录。所有添加的数据都成为现有 JSON 结构中的一个新节点，并带有关联的键。

您可以在 `POST` 请求中提供自己的键。Google 还推荐了一些构建数据的最佳实践，我们将在接下来介绍。

提示

对于 NoSQL 初学者，可以访问此网站了解相关知识：[`https://www.w3schools.com/nodejs/nodejs_mongodb.asp`](https://www.w3schools.com/nodejs/nodejs_mongodb.asp)

#### 避免嵌套数据

由于 Firebase Realtime Database 允许数据嵌套多达 32 层，您可能会认为这应该是默认结构。然而，当您获取数据库中某个位置的数据时，您也会检索其所有子节点。此外，当您授予某人对数据库中某个节点的读取或写入权限时，您也授予了他们对该节点下所有数据的访问权限。因此，在实践中，最好尽可能保持数据结构扁平化。

#### 扁平化数据结构

如果将数据拆分为单独的路径（也称为反规范化），则可以在需要时通过单独调用高效地下载数据。

#### 创建可扩展的数据

在构建应用时，通常最好下载列表的子集。如果列表包含数千条记录，这一点尤其常见。当这种关系是静态且单向时，您可以直接将子对象嵌套在父对象下。

有时，这种关系更加动态，或者可能需要反规范化这些数据。很多时候，您可以通过查询来检索数据的子集，从而实现数据反规范化。然而，即使这样也可能不足。例如，考虑用户和组之间的双向关系。用户可以属于一个组，而一个组由一组用户组成。当需要决定用户属于哪些组时，事情就变得复杂了。

改进无服务器函数

通过强制执行强类型变量和授权来改进

创建强类型变量：

1.  使用 TypeScript 并为传入请求创建模型。这将在代码和请求中强制执行结构。示例：

    ```typescript

    export interface alertModel {

    alert: string,

    roomNumber: string

    }

    ```

2.  要求传入请求符合此模型，以确保我们不会在请求中收到随机数据或无效数据。
3.  在处理请求之前检查请求方法。在这种情况下，我们只关注 `POST` 和 `PUT` 请求。`GET` 请求需要不同处理。利用我们在 Hello World 中创建的 `switch` 语句来实现这一点。

添加授权部分：

1.  目前，我们的函数对所有通过 HTTP 端点传入的请求完全开放。在生产应用中，我们不会希望这样。有几种方法可以处理这个问题，其中之一是创建授权标头。
2.  使用 Firebase Id 令牌以及 `Authorization` 标头中的请求，通过 Firebase Admin SDK 验证请求。GitHub 上有一个很好的实现示例：[`https://github.com/firebase/functions-samples/blob/master/authorized-https-endpoint/functions/index.js`](https://github.com/firebase/functions-samples/blob/master/authorized-https-endpoint/functions/index.js)

项目中这两项改进的代码可以在此处找到：[`https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/HTTPTrigger`](https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/HTTPTrigger)

在下一节中，我们将使用在 HTTP 触发器中学习的技能和工具，创建一个由 Firebase 存储事件触发的独立 Google Cloud 函数。

## 存储事件

在本节中，我们将继续为酒店客人开发通知应用，通过引入存储触发事件来启动我们的存储函数。我们将使用上一个练习中的 `POST` 数据作为此存储触发器。一旦函数被触发，我们将再次使用 Twilio 向客户发送消息。

在开始之前，我们需要对当前的 HTTP 函数做一些修改。我们希望除了客人的请求和房间号之外，还能存储客人的姓名和电话号码。为此，请返回您的函数，并确保这些字段的类型可以通过查询字符串或 JSON POST 正文提交。完成后，我们就可以开始创建函数了。



### 创建存储触发的函数

如前所述，我们通过 Firebase 部署此应用，是为了学习新知识并展示不同的方法。遗憾的是，我们将要体验这种部署方式的一个痛点，即每个项目包含多个函数。

为了应对这一变化，我们需要对项目代码结构稍作调整。图 5-27 展示了 `functions` 文件夹，其中包含 `index` 的 JavaScript 文件以及一个额外的 `storage.js` 文件。我们将把第二个函数直接放在这个文件夹中，并在 `index.js` 文件中处理独立的请求。

![A451362_1_En_5_Fig27_HTML.jpg](img/A451362_1_En_5_Fig27_HTML.jpg)

图 5-27.

我们将在当前项目结构中创建另一个 JavaScript 文件，以演示 Firebase 如何在其环境中拆分函数。

我们需要将此文件直接包含在 HTTP 触发器事件所在的 `functions` 文件夹中，原因是我们需要访问 HTTP 事件的 Realtime 数据库。我们无法跨项目访问数据库，因此将把这两个函数一起部署。

稍后，我们将看到一个示例，展示如何通过 Google Cloud 环境部署所有函数，同时让它们在 Firebase 中显示为独立的实体。为了能够引用我们将在 `storage.js` 文件中使用的代码，我们需要将其包含在 `index.js` 文件中。

以下代码演示了我如何实现这一点。

```

'use strict'

const functions = require('firebase-functions');

const admin = require('firebase-admin');

admin.initializeApp(functions.config().firebase);

const cors = require('cors')({ origin : true });
```

const storageModule = require('./storage');

我们首先要求将`storage.js`文件使用到索引文件中。

```
exports.sendAlert =
functions.database.ref('/alerts/{pushId}').onWrite(storageModule.handler);
```

然后，每当有新项目写入我们的 Realtime 数据库时，我们就可以使用此变量来调用`storage.js`文件中的处理程序。你可以通过在存储文件中放置一个`console.log`并查看它在索引文件被触发时是否被触发来测试这一点。

我们将继续部署此函数，以确保 Firebase 识别到两个独立的 Cloud 函数。在 Firebase 控制台中，我们可以导航到 Functions 并查看活跃的函数（图 5-28）。如果部署正确，你将看到两个独立的函数：`alerts`和`sendAlert`。你还会注意到它们各自不同的触发器事件。你应该会看到`sendAlert`函数有一个`Write`事件。

![A451362_1_En_5_Fig28_HTML.jpg](img/A451362_1_En_5_Fig28_HTML.jpg)

图 5-28.

Firebase 通过触发器事件来分离函数。你将在同一个控制台中看到两者的日志。

我们还应该确保触发器在适当的写入事件上被触发。我们希望能够跟踪对 alerts 表的所有写入操作。为此，我们只需要引用`alerts/{pushId}`。如果我们只想查看与房间号相关的特定写入，可以通过引用`alerts/{pushId}/roomnumber`来实现。这一点在未来的迭代中值得牢记。你可能会有多个函数，它们都读取 alerts JSON 树中的不同键。

### 响应触发事件

我们希望通过创建存储触发函数的功能来继续构建我们的应用程序。目前，此函数有两个需求：

1.  向客人发送一条短信，告知他们请求已收到，服务正在途中。
2.  更新数据库以反映此变化，并通知函数警报已发出。

为了处理短信需求，我们将回到 Twilio 账户并利用短信服务。如果你没有为 Azure 章节设置 Twilio 账户，请现在回去设置一下。我们将使用 Firebase 环境变量来存储身份验证令牌和账户 ID。专为 Cloud Functions 设计的 Firebase SDK 提供了内置的环境配置，使得我们可以轻松存储和检索项目的安全数据，而无需重新部署。

要存储 Twilio 数据，我们可以在命令行中使用以下 Firebase 命令：

```
firebase functions:config:set twilioservice.authtoken="XXXXXXXXXXXXXX" twilioservice.accountsid="XXXXXXXXXXXX"
```

要检查信息是否正确存储，我们可以使用以下 Firebase 命令访问环境变量：

```
firebase functions:config:get
```

以下内容演示了在终端中该过程的样子：

```
mbp-mstigler:HTTPTrigger mstigler$ firebase functions:config:set twilioservice.authtoken=" XXXXXXXXXXXX " twilioservice.accountsid=" XXXXXXXXXXXX "

✔ Functions config updated.

Please deploy your functions for the change to take effect by running firebase deploy --only functions

mbp-mstigler:HTTPTrigger mstigler$ firebase functions:config:get

{

"twilioservice": {

"accountsid": " XXXXXXXXXXXX ",

"authtoken": " XXXXXXXXXXXX "

}

}
```

现在我们已经设置了环境变量，并可以在整个存储函数中使用它们。以下代码使用我们的两个身份验证信息建立 Twilio 客户端，将传入的查询字符串存储为局部变量，使用这些变量创建一条消息，并将其发送给收件人。

```
'use strict'

const functions = require('firebase-functions');

const admin = require('firebase-admin');

exports.handler = (event) => {

const accountSid = functions.config().twilioservice.accountsid;

const authToken = functions.config().twilioservice.authtoken;

const client = require('twilio')(accountSid, authToken);

var alert = event.data.val();

console.log("Alert " + JSON.stringify(alert));

var number = alert.phoneNumber;

var name = alert.name;

var room = alert.roomnumber;

client.messages.create({

from: '+18178544390',

to: number,

body: "Hello " + name + "! Your request is on the way to room " + room +"."

}, function(err, message) {

if(err) {

console.error(err.message);

}

});

return event.data.ref.parent.child('alertSent').set("alert has been sent");

};
```

我们可以通过部署此代码并传递包含四个必需变量的查询字符串来进行测试。如果一切顺利，你会收到来自 Twilio 试用账户的一条短信，其中包含你提供的消息正文（图 5-29）。

![A451362_1_En_5_Fig29_HTML.jpg](img/A451362_1_En_5_Fig29_HTML.jpg)

图 5-29.

Postman 接受相同的请求，并将接受 JSON 正文格式。

一旦完成此函数的短信发送部分，我们就可以继续添加逻辑，以便在短信发送后更新 Realtime 数据库。为此，我们将添加一个`alertSent`字段，其中包含描述警报是否已发送的消息。

```
return event.data.ref.parent.child('alertSent').set("alert has been sent");
```

我们将在存储 JavaScript 文件的末尾写入这个 `return` 语句。它在 Alerts 数据库中设置一个 `alertSent` 同级节点并返回一个 promise。我们设置同级节点是为了保持警报数据结构不变，同时提供新的信息。

**注意**

## 优化无服务器函数

通过分离逻辑并利用无服务器框架进行优化。

### 将 AWS 逻辑与处理程序分离：

1.  使用环境变量处理 AWS 特有逻辑，或将 AWS 逻辑移至共享文件夹。
2.  创建一个专用于 AWS 并提供 DynamoDB 数据的 `Services` 文件夹。

### 利用无服务器框架：

1.  按照无服务器框架上 AWS 设置的说明进行操作。
2.  使用无服务器框架（而非手动方式）开发和部署函数。

项目中关于这两项改进的代码可在此处找到：[`https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/HTTPTrigger`](https://github.com/mgstigler/Serverless/tree/master/AWS/aws-service/HTTPTrigger)。

在下一节中，我们将利用在 HTTP 触发器中学习到的技能和工具，创建一个由存储事件触发的独立 Lambda 函数。

当你在 Firebase 的 Google Cloud 函数内执行异步任务时，它们必须返回一个 promise。在这种情况下，promise 包括写入 Firebase Realtime Database。在数据库中设置一个变量会返回一个 promise。

当我们再次触发它时，应该会在实时数据库中看到这个新值（图 5-30）。

![A451362_1_En_5_Fig30_HTML.jpg](img/A451362_1_En_5_Fig30_HTML.jpg)

*图 5-30.* 我们的实时数据库现已更新，反映了新的同级属性 `alertSent`

我们还可以通过 Firebase 的日志记录功能检查函数的状态。如果你导航到 `Functions` 选项卡，会在顶部看到一个 `Logs` 选项卡。这将显示所选项目中所有函数的日志。日志将按时间排序，并区分 `console.log` 语句、函数成功语句和错误。你还可以看到日志关联的是哪个函数。

在图 5-31 中，你可以看到我收到了两个函数的传入日志，因为一个函数触发了另一个函数。

![A451362_1_En_5_Fig31_HTML.jpg](img/A451362_1_En_5_Fig31_HTML.jpg)

*图 5-31.* Firebase 中的日志记录与 Google 控制台中的 Cloud Functions 日志记录非常相似

当我们使用一个 Google Cloud 项目导入到 Firebase 时，你也可以在 Google Cloud 控制台中查看这些日志。总的来说，Firebase 共享了 Google Cloud 环境提供的许多相同功能。接触这一点是好的，因为这两个环境高度集成，而且我预测未来它们会更加集成。

在下一节中，我们将研究 Google Cloud 控制台中的 Pub/Sub 触发器，并学习如何获取、查看我们的 Google Cloud 项目，并使用 Firebase 执行它们。

## Pub/Sub 事件

在这个无服务器函数中，我们将创建一个由 Pub/Sub 事件触发的函数。我们将使用 Google Cloud 控制台创建此函数，然后将项目导入到 Firebase 以测试它并查看日志。

### 什么是 Google Cloud Pub/Sub？

Google Cloud Pub/Sub 提供了可扩展、灵活、可靠的消息中间件。它提供了将发送者和接收者解耦的多对多异步消息传递。它提供了独立编写的应用程序之间的高可用性通信。Google 提供了几个常见场景来示例 Pub/Sub 服务的用例。这些场景包括：

- 平衡网络集群中的工作负载：可以将大量任务队列高效地分发给多个工作者，例如 Google Compute Engine 实例。
- 实现异步工作流：订单处理应用程序可以将订单发布到某个主题，然后由一个或多个工作者处理。
- 分发事件通知：接受用户注册的服务可以在新用户注册时发送通知，下游服务可以订阅以接收事件通知。
- 刷新分布式缓存：应用程序可以发布失效事件来更新已更改对象的 ID。
- 记录到多个系统：Google Compute Engine 实例可以将日志写入监控系统、数据库以供后续查询等。
- 来自各种进程或设备的数据流：住宅传感器可以将数据流传输到托管在云中的后端服务器。
- 提高可靠性：单区域的 Compute Engine 服务可以通过订阅一个公共主题，在其他区域运行，以便在某个区域发生故障时恢复。

Pub/Sub 中的主要概念包括发布者、消息、主题、订阅和订阅者。图 5-32 说明了这些组件如何协同工作以创建统一的消息流。

![A451362_1_En_5_Fig32_HTML.jpg](img/A451362_1_En_5_Fig32_HTML.jpg)

*图 5-32.* 发布者创建一条消息，该消息被发布到一个具有一系列订阅的主题，所有订阅都会收到该消息

以下描述了模型中使用的每个资源。在开始创建我们的无服务器函数之前，理解这些概念很重要：

- **主题：** 一个命名资源，发布者将消息发送到该资源。
- **订阅：** 一个命名资源，表示来自单个特定主题的消息流，并将传递给订阅的应用程序。
- **消息：** 数据与（可选的）属性的组合，发布者将其发送到主题，并最终传递给订阅者。
- **消息属性：** 发布者可以为消息定义的键值对。

Google Cloud 拥有后台函数的概念，其运行方式与 HTTP 函数不同。当我们希望通过 Google Cloud Pub/Sub 主题上的消息或 Google Cloud Storage 存储桶中的更改来间接调用函数时，我们使用后台函数。后台函数接受两个参数，一个 `event` 和一个可选的 `callback` 函数。

### 创建我们的发布/订阅函数

接下来我们将创建由 Pub/Sub 触发的函数。首先需要创建一个用于触发函数的 Pub/Sub 主题。在 Google Cloud 控制台中，导航至 Pub/Sub 服务并点击**创建主题**（图 5-33）。我们将创建一个名为 `AlertService` 的主题，该主题将用于触发我们的函数。

![A451362_1_En_5_Fig33_HTML.jpg](img/A451362_1_En_5_Fig33_HTML.jpg)

图 5-33. 创建主题以触发函数。任何发往此主题的帖子都将导致函数执行。

创建主题后，返回 Google Cloud Functions 面板，在当前项目中创建一个新函数。我们将触发器设置为刚创建的 Pub/Sub 主题。为测试 Pub/Sub 主题功能，我们将使用 Google 提供的模板初始化函数。该模板仅将事件写入日志。

```
/**

* 从 Cloud Pub/Sub 主题的消息触发。

*

* @param {!Object} event Cloud Functions 事件。

* @param {!Function} callback 回调函数。

*/

exports.subscribe = function subscribe(event, callback) {

// Cloud Pub/Sub 消息对象。

const pubsubMessage = event.data;

// 我们仅记录消息以证明其正常工作。

console.log(Buffer.from(pubsubMessage.data, 'base64').toString());

// 别忘记调用回调函数。

callback();

};
```

返回 Pub/Sub 主题后，可点击**发布消息**，编写消息内容并发送至主题。如果一切顺利，可在 Google Cloud 的日志中查看消息。收到成功响应后，将项目导入 Firebase 控制台。为此，导航至 `console.firebase.google.com` 并点击**导入 Google 项目**。导入整个项目。我的项目仍命名为 **Hello World**。

随后即可在 **Functions** 标签页中查看 Pub/Sub 函数。您应能看到触发器主题 `AlertService` 以及刚调用的执行记录。点击 **Logs** 还能看到我们刚创建的 Pub/Sub 调用日志。

现在我们将扩展函数功能，使其不仅限于记录日志。请在存储 `index.js` 文件的项目文件夹中再次执行 `firebase init`。当提示选择项目时，选择我们一直在开发的 Google Cloud 项目。现在当通过主题收到请求时，我们希望将其存储在 Realtime 数据库的 `alerts` 表中。

以下代码演示了如何处理传入请求。

```
'use strict';

const functions = require('firebase-functions');
```

```markdown
const admin = require('firebase-admin');

admin.initializeApp(functions.config().firebase);

exports.subscribe = functions.pubsub.topic('AlertService').onPublish(event => {

const pubSubMessage = event.data;

// 获取 PubSub 消息 JSON 主体的 `name` 属性。

let alert = null;

try {

alert = pubSubMessage.json.alert;

console.log("Alert: " + alert);

admin.database().ref('/alerts').push({alert: alert}).then(snapshot => {

console.log("success!");

});

} catch (e) {

console.error('PubSub 消息不是 JSON 格式', e);

}

});
```

```
使用终端中的`firebase deploy`命令部署此代码。然后返回 Pub/Sub 主题发送消息来测试功能。我们的函数会查找包含`alert`字段的 JSON 主体，因此请求将如图 5-34 所示。

![A451362_1_En_5_Fig34_HTML.jpg](img/A451362_1_En_5_Fig34_HTML.jpg)

图 5-34. 向主题发送消息以触发刚部署的函数

您可以通过查看 Firebase 环境中的日志来跟踪函数执行进度。也可以在 Google Cloud 函数环境中进行跟踪。我们的函数已重命名为`subscribe`，您可以在**Function Details**（图 5-35）中查看其调用记录。成功后，通过 Pub/Sub 发送的警报将出现在 Realtime 数据库的`alerts/`路径下。

![A451362_1_En_5_Fig35_HTML.jpg](img/A451362_1_En_5_Fig35_HTML.jpg)

图 5-35. 消息现存储于项目 Realtime 数据库中

现在我们已经拥有一个托管在 Google Cloud 并可通过 Firebase 访问的函数。您可以在两个环境中查看日志和触发器，并轻松更新和部署函数，使其在两个控制台中均可访问。此练习的目的是展示函数间的通信，以及如何访问 Cloud 触发器并使其影响 Firebase 数据库。

## 优化无服务器函数

通过与之前的应用程序集成来优化

将 Pub/Sub 函数添加到与 Firebase 关联的原始`index.js`文件中。

1. 使用存储触发器相同的逻辑，将我们 Pub/Sub 函数添加到 HTTP 函数的`index.js`文件中，以便一起部署。
2. 这样可以所有函数集成在同一个应用中。

将项目作为 Google Cloud 项目部署。

1. 将所有项目托管在 Google Cloud 下，并将整个项目导入 Firebase，而不是分开存储。

## 结论

本章我们探索了多个使用 Google Cloud 函数的无服务器应用案例，了解了 Google Cloud 与 AWS、Azure 的差异，学习了 Google Cloud 基础操作，包括控制台导航、函数配置、HTTP 及后台触发器的设置，以及 Firebase 等其他常用集成服务。至此，您已拥有使用三大云提供商构建函数的经验，能够区分各提供商的特点，并更深入理解其优缺点。我们还探讨了多种无服务器架构的应用方式，涵盖个人用途和实际业务场景。

本章代码也可在 GitHub 上找到：

[`https://github.com/mgstigler/Serverless/tree/master/GoogleCloud`](https://github.com/mgstigler/Serverless/tree/master/GoogleCloud)

下一章我们将探索云无关的无服务器解决方案，运用前几章的知识来构建这一方案。

# 6. 一种无关提供商的方法

至此，我们已经使用三大云提供商（亚马逊云服务、微软 Azure 和 Google Cloud）探索了无服务器架构。我们创建了使用 HTTP 触发器和存储触发器，并通过修改提供商特定服务来响应的应用程序。通过这些练习，我们看到了这类应用的多种用例及提供商特有的场景。本章我们将退一步，思考如何创建不依赖特定提供商的解决方案。我们将探讨一些应用架构的用例和示例，这些架构从函数中移除了提供商特定的逻辑，利用无服务器代码的通用性提供完全无关的解决方案。

> **注意**
> 要完成本章练习，您需要基本了解每个提供商服务的工作原理。如果您尚未完成三大提供商的示例，请先完成。

本章我们将讨论以下内容：对无关解决方案的需求、这对未来无服务器应用的意义、我们用于呈现解决方案的方法、构建解决方案的代码，以及使用数据库触发器的无服务器示例。

## 对无关解决方案的需求

在开始开发无关解决方案之前，我认为有必要先阐明为什么这个概念如此重要，以及它为何值得探讨。我将首先介绍我为客户（一家全球性保险公司）开发的当前案例研究。

### 当前状态

我的客户是旅行保险与援助行业的全球领导者。他们随时随地为人们提供帮助，解决任何与旅行相关的问题。其合作伙伴数以千计，包括旅行社、航空公司、度假村、网站、赛事门票代理商、企业、大学以及信用卡公司。

该公司由全球最大的多元化保险公司全资拥有。很大程度上，得益于其母公司的规模，它能够以具有竞争力的价格提供覆盖全球的创新产品。

每年有超过 2500 万旅行者依赖这家公司，在离家期间获得保障。它提供广泛的援助和礼宾服务，帮助客户充分利用他们的旅程。一百多年来，该公司一直致力于保护美国的社会结构。事实上，这位客户曾为莱特兄弟的首次飞行、金门大桥的建造以及许多好莱坞电影提供过保险。

凭借如此声誉以及所涉及的众多服务和客户，该客户高度重视其技术栈和架构。就当前状况而言，该公司目前与一家云服务提供商有合作，但其大部分基础设施仍为自建。管理层希望将整个基础设施迁移至云端，但由于存在大量依赖关系且总部位于海外，这显然是说起来容易做起来难。

该公司向云迁移的第一步涉及一个启动应用程序，该程序可自动处理因航班延误或取消而产生的索赔支付。此解决方案的拟议架构包含多个 AWS Lambda 函数和 AWS 中的多项服务。此执行过程包含四个主要部分，详见图 6-1。

![A451362_1_En_6_Fig1_HTML.jpg](img/A451362_1_En_6_Fig1_HTML.jpg)

图 6-1.

CSV 加载流程展示了数据从本地环境传输至 AWS Lambda 函数的过程

当前采用此云解决方案的架构涉及本地数据库与 AWS 数据库之间的通信。本地站点仍然存储着使此应用程序运行所需的所有客户和航班数据。除此之外，实现这一转变所需的更改并非简单的改动。它们是全公司范围内的变更，需要投入大量的时间、资源和流程培训。即便是提供一个简单的 CSV 文件，也需要获得总部、安全部门以及整个 IT 部门的批准。这在各行各业都是非常标准的流程。

图 6-2 展示了通知工作流，它接收一个传入的`flightstats`请求（例如延误或取消通知）。

![A451362_1_En_6_Fig2_HTML.jpg](img/A451362_1_En_6_Fig2_HTML.jpg)

图 6-2.

通知工作流展示了数据从 FlightStats API 流向处理航班数据的 Lambda 函数的过程

与 CSV 流程类似，通知工作流的成功依赖于与本地数据库的通信。它还依赖于在 Amazon RDS 中进行数据传输和更新，以将适当的数据发送回本地数据库。

图 6-3 展示了短信工作流，它从本地数据库获取一个电话号码和一条短信，并向客户发送短信。

![A451362_1_En_6_Fig3_HTML.jpg](img/A451362_1_En_6_Fig3_HTML.jpg)

图 6-3.

短信流程展示了当航班延误或取消达到可以自动申请理赔的程度时，应用程序通知客户的能力

该流程再次依赖于内部数据的流入和流出，以便能够通过短信向客户发送其航班延误和取消信息。下一个流程每两周更新并清空本地数据库中的表格信息。这是由一个 CloudWatch 定时器触发的，该定时器执行一个 Lambda 函数，该函数连接到本地系统以清除过时和陈旧的航班数据。图 6-4 展示了这一过程。

![A451362_1_En_6_Fig4_HTML.jpg](img/A451362_1_En_6_Fig4_HTML.jpg)

图 6-4.

更新表格流程展示了同时更新云数据库和本地数据库的 Lambda 函数流程

新架构中所有这些流程和过程的底线是，它们都依赖于本地基础设施和 AWS 基础设施。虽然从客户角度来看，这是一个设计良好的系统和绝妙的想法，但从业务和整体架构角度来看，存在诸多担忧。

### 业务问题

根据所提供的架构和流程图，已经提出了几个业务问题。其中一个主要问题是对 AWS Lambda 函数的依赖。提出的一个解决方案是将应用程序托管在 EC2 实例上，这样环境可以得到控制并实现容器化。然而，此解决方案还需要独立于各种服务来编写所有 SNS 组件，因为我们希望完全脱离 AWS 环境。

客户目前在其部分服务上依赖一家云提供商，但既不想完全依赖这家提供商，也不想部分依赖多家云提供商。选择 AWS 的一个担忧是对该提供商的整体依赖。虽然客户计划将其整个基础设施迁移到 AWS，但管理层仍然持有一种非常合理的担忧，即被锁定在 AWS 这一供应商上。

在我看来，这种对供应商锁定的担忧背后有几个原因。一是如果客户决定更换供应商，需要避免长期的重新设计工作。这是有道理的，因为这是企业每天都在处理的事情。如果我们退一步看，从本地服务转向云服务的企业已经迈出了巨大的一步，需要付出大量努力和流程工程。在此基础上，他们还面临着更换供应商的担忧，这同样需要再次付出巨大的努力。

这种担忧的另一原因在于，人们认为单一的云计算供应商可能会主导市场，从而使选择变得有限。在这种情况下，唯一的解决方案就是为不同的供应商重新部署和设计架构。这种担忧非常合理，在大小型公司中都很常见。担心丢失所有员工数据和核心应用程序功能是非常真实的，也是企业应该关注的问题。

虽然我的客户已被说服选择 AWS 作为供应商，但管理层知道这可能是云解决方案的最终结局，并以非常合理的方式向我们提出了他们的担忧。一种选择是采用跨供应商解决方案。虽然这允许公司在跨供应商环境中使用各种服务和产品，但它仍然会被锁定在其所选择的为其提供服务的任何供应商上。

从业务角度来看，对供应商锁定的担忧是一个严肃的问题。此外，将大量历史数据迁移到云端也给企业带来了沉重负担。长远来看，成本可能更优，但从短期和快速部署阶段来看，这往往显得成本高昂且风险巨大。

该公司希望能够使用云提供商的可扩展和灵活资源，但在进行可能影响公司基础设施未来以及对客户响应能力的变革时，却举步维艰。

### 推荐方案

为了能够解决客户的所有顾虑，同时提供最佳且最具成本效益的解决方案，最佳方案是开发一个与供应商无关的应用程序。在这种情况下，公司既能享受到依赖云服务商带来的所有好处，又能避免陷入供应商锁定的潜在弊端。

实施该方案的难点在于正确地实现它。我们已经看到过从功能中移除云逻辑的场景。本方案将基于这一理念，彻底移除云服务商逻辑，并以多种形式提供该逻辑。

例如，我们可以有一个解决方案，能够同时在 AWS、Azure 和 Google Cloud 之间切换。图 6-5 展示了该方案的一个粗略实现，这是更新后整体 CSV 加载流程的第一步。

![A451362_1_En_6_Fig5_HTML.jpg](img/A451362_1_En_6_Fig5_HTML.jpg)

图 6-5. 该方案在完全不了解供应商身份的情况下实现

在此流程中，我们创建了与 CSV 流程中相同的交互，只是供应商不参与其中。这对许多企业都很有吸引力，因为他们能够实现云解决方案，既不必担心供应商锁定，也不必担心……供应商锁定。

通过这种方案的工作方式，企业可以先处于供应商锁定状态，然后在必要时切换供应商。对于我们的推荐方案，我们将研究一种既依赖于供应商锁定，又充分认识到其弱点，并直接针对该弱点进行编码的方案。

## 定义方法

虽然我们可以确定采用与供应商无关的方法是一种明显的业务需求，但也应该针对每个应用来评估这种情况。例如，我可能正在开发一个 Alexa Skills 应用程序，我希望它只能通过 Amazon Lambda 函数访问。在其他情况下，例如面对客户时，我希望它能被所有客户函数访问。或者，假设我希望我为 Alexa Skill 编写的代码能够移植到 Google Home、Apple 的 Siri 或 Microsoft 的 Cortana。这些都是非常合理需求。公司希望其产品能够跨平台和跨产品访问，以覆盖更广泛的受众。

无服务器架构使得这种跨越比您想象的更可行。如果我们试图在虚拟机或带有基础设施的应用程序中应用此逻辑，会遇到更大的困难。我们将需要在这些环境中设置完全不同的服务，并使它们可公开访问。

当您思考与供应商无关方法的不同用例时，您会发现代码本身及其底层逻辑不应改变。区分这些应用环境的唯一因素就是环境本身。

我们将探讨与供应商无关的方法如何运作。为此，我想从小处着手，然后随着我们开发更大的应用程序而逐步扩展。为了以一种可扩展且可访问的方式解决这个问题，我认为最好的方法是通过小步快跑来实现。

`Serverless Framework` 为我们提供了一些示例，展示了如何正确且与供应商无关地创建无服务器函数。以下片段演示了一个糟糕的与供应商无关代码示例：

```
```

const db = require('db').connect();

const mailer = require('mailer');

module.exports.saveUser = (event, context, callback) => {

const user = {

email: event.email,

created_at: Date.now()

}

db.saveUser(user, function (err) {

if (err) {

callback(err);

} else {

mailer.sendWelcomeEmail(event.email);

callback();

}

});

};

```

这段代码是一个糟糕示例，原因有几点：

-   业务逻辑没有与 FaaS 供应商分离。它绑定到了 AWS Lambda 传递传入数据的方式（Lambda 的 `event` 对象）。
-   测试此函数将依赖于外部服务。具体来说，需要运行一个数据库实例和一个邮件服务器。

我们如何重构这段代码，使其可执行，同时又不依赖于 AWS 特定的函数呢？以下代码展示了如何将逻辑与执行分离：

```

class Users {

constructor(db, mailer) {

this.db = db;

this.mailer = mailer;

}

save(email, callback) {

const user = {

email: email,

created_at: Date.now()

}

this.db.saveUser(user, function (err) {

if (err) {

callback(err);

} else {

this.mailer.sendWelcomeEmail(email);

callback();

}

});

}

}

module.exports = Users;

```

这个 `Users` 类以一种与供应商无关的方式处理传入的请求。数据库和邮件发送器都是从外部提供的。在这种情况下，我们可以为这个类提供一个 Azure 的 `db` 和 `mailer` 实例，一个 Google 的 `db` 和 `mailer` 实例，或者一个 AWS 的 `db` 和 `mailer` 实例。

以下代码演示了调用 `Users` 类的索引模块：

```

const db = require('db').connect();

const mailer = require('mailer');

const Users = require('users');

let users = new Users(db, mailer);

module.exports.saveUser = (event, context, callback) => {

users.save(event.email, callback);

};

```

现在，我们在此定义的类保持了业务逻辑的独立。此外，负责设置依赖项、注入依赖项、调用业务逻辑函数以及与 AWS Lambda 交互的代码放在其自己的文件中，该文件的更改频率将更低。这样，业务逻辑就不依赖于供应商，并且更容易重用和测试。

此外，这段代码不需要运行任何外部服务。我们可以传入模拟对象（mocks）来替代真实的 `db` 和 `mailer` 服务，并断言 `saveUser` 和 `sendWelcomeEmail` 是否已使用适当的参数被调用。

可以很容易地为这个类编写单元测试。可以通过使用固定邮箱地址调用函数（`serverless invoke`）来添加集成测试。然后，它将检查用户是否实际保存到数据库中，以及是否收到了邮件，以验证一切是否协同工作。

我们解决与供应商无关场景的方法将遵循类似的路径。索引文件或执行代码的主文件将对供应商以及与该供应商相关的逻辑和服务视而不见。图 6-6 说明了此方法的可行性。

![A451362_1_En_6_Fig6_HTML.jpg](img/A451362_1_En_6_Fig6_HTML.jpg)

图 6-6. 提议的方案将供应商逻辑与应用程序的正常操作分离。部署函数时，我们选择要部署的供应商，并仅使用其逻辑和服务。

通过这个提议的方案，供应商特定的代码与索引文件保持分离。当需要部署时，您可以选择适当的供应商逻辑代码，并部署到该供应商的环境中。为了使其更简单，我们将利用 `Serverless Framework` 来部署代码。

`serverless.yml` 文件包含一个 provider 输入字段。我们需要根据供应商更改此字段，并在部署时确保该文件内正确声明了每个供应商的触发器和服务。我们甚至可以为每个供应商准备一个 serverless 文件，然后在确定供应商后选择部署哪一个。以下代码展示了我们在需要时如何更改部署供应商：

![A451362_1_En_6_Figa_HTML.gif](img/A451362_1_En_6_Figa_HTML.gif)

现在我们对设计方案有了更好的理解，可以探索我们将用于大规模测试概念验证的 Hello World 代码。我们将坚持使用一直在讨论的三个供应商（Amazon、Azure 和 Google），并将与每个供应商一起部署，确保函数运行方式相同。

## 探索代码

我们将基于之前详述的概念验证方法，为我们的云无关解决方案创建一个通用项目结构。首先要做的是创建一个项目结构，其中 `index` 文件位于文件夹根目录，并有一个 `storage` 文件夹，该文件夹包含独立的 `AWS`、`Google` 和 `Azure` 子文件夹（图 6-7）。

![A451362_1_En_6_Fig7_HTML.jpg](img/A451362_1_En_6_Fig7_HTML.jpg)

图 6-7. 该项目结构将特定于云提供商的知识存储在不同的文件夹中。这使其与 `index` 文件分离，并避免与其他提供商的逻辑混淆。

对于概念验证的第一个演示，我们只需让 `index` 文件记录其所处的提供商环境。同时，我们将使用 Serverless Framework 部署到不同的环境。我们先来看看 `index` 文件。

```

// dependencies

var provider = 'aws';

var Provider = require('./storage/' + provider + '/provider')

exports.handler = function (event, context, callback) {

Provider.printProvider("Hello World");

}

```

`index` 文件中有一个值（即 `provider` 变量）需要在不同部署之间进行更新。我们将测试在提供商之间轻松切换以及将 `index` 变量传递到不同环境的能力。在每个提供商文件夹中，我们都会添加一个 `provider` JavaScript 文件。

以下代码展示了我 `provider` 文件中的内容。你需要根据每个提供商文件更改响应。

```

// dependencies

module.exports = {

printProvider: function(message) {

console.log('Message: ' + message + ' from AWS!');

}

}

```

`provider.printProvider` 函数只是记录从 `index` 文件传递过来的消息以及提供商环境。我们还需要在每个提供商的文件夹中初始化一个 `serverless.yml` 文件。每个 `serverless` 文件都是特定于该提供商的。

以下代码展示了一个 AWS 的 `serverless.yml` 文件。

```

service: aws-nodejs

package:

individually: true

exclude:

- ./**

provider:

name: aws

functions:

helloworld:

handler: index.handler

package:

include:

- ../../index.js

- ../../storage/aws/**

- node_modules/**

```

要切换提供商，只需将 `aws` 改为 `azure` 或 `google`。你还需要更新包路径，以反映提供商逻辑的正确路径。在这种情况下，我们只需更改 `../../storage/` 之后的文件夹路径。

最后，我们准备在各个环境中部署函数。为此，只需导航到要部署的提供商目录，然后在终端中输入以下命令：

```

serverless deploy
```

这会将建议的函数部署到正确的提供商环境中。对三个提供商都执行此操作。全部部署完成后，我们可以登录各个控制台查看更改的效果。

**注意：** 我意识到这感觉像是一项重复性很强且开销很大的任务，但请记住，在现实世界中，你可能不会持续在不同环境部署应用程序。相反，你会在需要时，以及准备切换提供商时才进行部署。

我们没有为无服务器函数建立触发器，因为我们确实只想按原样测试项目结构，作为概念验证。因此，为了测试函数，你可以在每个环境中用任何请求触发它。如果我们概念的实施成功，你将在日志中看到带有正确提供商的正确响应消息（图 6-8）。

![A451362_1_En_6_Fig8_HTML.jpg](img/A451362_1_En_6_Fig8_HTML.jpg)

图 6-8. 我们的概念验证成功。我们可以在日志中清晰地看到来自 AWS 的消息。

我们应该能够看到这条消息根据部署到的环境动态变化。针对这个概念验证，未来值得考虑的一项开发工作是：确定如何检测我们的环境，并在识别出正在使用的提供商后，从正确的项目文件夹中拉取内容。

这种能力之所以有用，有几个原因。首先，我们可以消除在代码中手动切换 `provider` 的流程。一些创新团队已经开始朝这个方向迈进。你可以在 Serverless Framework 中看到这一点，它旨在尽可能轻松地将你的代码部署到任何你想要的云提供商。

然而，即使是 Serverless Framework 也要求你在部署前进行设置。这种设置通常包括指定云提供商，并使用该提供商初始化你的 CLI 环境。与将项目手动部署到函数相比，这不算什么，但我认为在未来，这一过程将变得更加无缝。云提供商甚至可能开始让自身在不同环境之间更具可访问性和集成性。

为了确认这个解决方案确实能在多个环境中工作，我还在 Google 和 Azure 平台上测试了该函数。如图 6-9 所示，两者都成功了，并显示了预期的日志语句。

![A451362_1_En_6_Fig9_HTML.jpg](img/A451362_1_En_6_Fig9_HTML.jpg)

图 6-9. 来自 Google Cloud Functions 的正确响应消息证明，Hello World 函数不仅能够成功发出请求，而且具有跨平台的灵活性和可扩展性。

既然我们已经证明概念验证在多个提供商上是有效的，接下来需要为其添加实际的云提供商逻辑，以证明我们的概念是可扩展的。在下一节中，我们将以此为基础，添加一个存储组件。

### 使用数据库的代码与示例

为了验证我们的概念在不同云逻辑下的可扩展性，我们将创建一个由 HTTP 事件触发并将该触发事件信息存储在 Blob 存储中的应用程序。我们将继续使用 Google Cloud 场景，以酒店房间和一位客人作为传入数据的示例。

我们要做的第一件事是在每个云提供商的存储文件夹中添加一个存储 JavaScript 文件。该文件将包含一个函数，该函数接受两个参数（一条消息和一个消息 ID），并将消息以消息 ID 为标识存储在提供商的 Blob 存储中。

现在，我们可以根据此逻辑编写特定于该云提供商的代码。

```javascript
// dependencies

var AWS = require('aws-sdk');

var S3 = new AWS.S3();

var BucketName = 'poc-cloudagnostic-maddie';

module.exports = {

saveObject: function(message, messageId) {

console.log('Message: ' + JSON.stringify(message));

// upload the message to S3

S3.putObject({

Bucket: BucketName,

Key: messageId,

Body: JSON.stringify(message)

}, function (err) {

if (err) {

console.error('Error: ' + err);

} else {

console.log('Success');

}

});

}

}
```

我们将把结果返回到 AWS 的 S3 Blob 存储中。要创建并上传一个字符串，我们只需指定要保存的存储桶名称、键和主体。我在控制台中创建了存储桶，并将其设置为开放状态以接收传入请求。您还需要确保您的 Lambda 函数角色有权更新 S3 存储桶。

生成的策略如下所示：

```json
{

"Version": "2012-10-17",

"Statement": [

{

"Effect": "Allow",

"Action": "s3:*",

"Resource": "*"

}

]

}
```

我们还需要为 Azure 创建存储服务。与 AWS 类似，Azure 也需要指定存储桶的 Blob 存储名称、您要存储的消息以及您希望消息存储的消息 ID。如您所见，这两个提供商的代码非常相似。我们甚至可能提取更多代码，使其更加简单。

```javascript
// dependencies

var azure = require('azure-storage');

var blobClient = azure.createBlobService();

var containerName = 'poc-cloudagnostic';

module.exports = {

saveObject: function(message, messageId) {

console.log('Message: ' + message);

message = JSON.stringify(message);

blobClient.createBlockBlobFromText(containerName, messageId, message, function(error, result, response) {

if(error) {

console.log("Couldn't upload");

console.error(error);

} else {

console.log("Upload successful!");

}

})

}

}
```

对于 Google Cloud 存储，我们的代码结构与之前的云提供商非常相似。主要区别在于我们需要指定函数所属的 `projectId` 和 `keyFilename`。项目 ID 是 Google 在设置时为您的项目分配的唯一 ID。您可以从控制面板获取它。

`keyFilename` 只是用于查找您的 `keyfile.json` 文档的路径。要找到它，请通过控制台打开您的 Cloud Shell 并输入以下命令：

```bash
pwd keyfile.json
```

它应该存储在 `home/user/` 目录下的某个位置。建立连接后，我们只需创建一个存储桶并将事件上传到该存储桶即可。

```javascript
// dependencies

var storage = require('@google-cloud/storage');

var gcs = storage({

projectId: 'loyal-curve-107623',

keyFilename: '/home/maddie_stigler'

});

var containerName = 'poc-cloudagnostic';

module.exports = {

saveObject: function(message, messageId) {

console.log('Message: ' + message);

gcs.createBucket(containerName, function(err, bucket) {

//bucket created

if(!err) {

var bucket = gcs.bucket(containerName);

bucket.upload(JSON.stringify(message), function(err, file) {

if(!err) {

console.log("success");

}

})

}

});

}

}
```

如您所见，云提供商函数中的许多存储执行操作非常相似。我们可能可以将大量此类代码转换为使用环境变量，这样就不必在项目之间重复复制。现在，我们暂时保持原样进行测试，以确保一切功能正常。

我们需要更新的下一段代码是 `index.handler` 模块。与 Provider 模块一样，我们将引入 Storage 模块，并通过向它发送传入事件和 `keyfilename` 字符串来在函数体中调用它。我现在只使用 `1` 作为示例。

```javascript
// dependencies

var provider = 'aws';

var Provider = require('./storage/' + provider + '/provider');

var Storage = require('./storage/' + provider + '/storage');
```

exports.handler = function (event, context, callback) {
    console.info(event);
    Provider.printProvider("Hello World");
    Storage.saveObject(event, '1');
}

在继续测试代码之前，我们需要做的最后一件事是更新我们的`serverless.yml`文件。我们需要确保`storage.json`文件包含在项目压缩包中。我们还需要配置 HTTP 触发器。

```yaml
helloWorld:
  handler: index.handler
  events:
    - http:
        method: post
package:
  include:
    - ../../index.js
    - ../../storage/aws/**
    - node_modules/**
```

如果您想像之前的一些示例那样为 HTTP 事件包含一个路径，也可以在`serverless`文件中进行配置。我建议访问[`https://serverless.com/framework/docs/`](https://serverless.com/framework/docs/)并阅读您正在关注的特定云提供商的文档。

现在我们准备部署。我们可以遵循之前相同的过程，在每个项目文件夹中使用`serverless`部署。一旦全部部署完成，我们可以进入控制台设置一个测试事件来尝试触发我们的函数。

我将只展示 AWS 的示例，但这些函数应该适用于所有云提供商环境。

我要发送的 POST 请求如下：

```json
{
    "name": "Maddie",
    "roomnumber": "117"
}
```

当我们在 AWS 门户中进行测试时，会收到一条成功消息，其中包含我们包含的日志语句（图 6-10）。

![A451362_1_En_6_Fig10_HTML.jpg](img/A451362_1_En_6_Fig10_HTML.jpg)

图 6-10. AWS 函数在控制台测试事件中返回成功的响应

我们现在需要确保事件已成功发送到 S3。导航到您创建的存储桶。您应该会看到一个存储着新`1`对象（图 6-11）。如果您看到了，恭喜！如果没有，请返回检查您的代码，确保所有内容都已正确配置。

![A451362_1_En_6_Fig11_HTML.jpg](img/A451362_1_En_6_Fig11_HTML.jpg)

图 6-11. AWS 函数将我们传入的事件记录到了指定的 S3 存储桶中

在我们宣布概念验证扩展成功之前，我们需要检查另外两个存储事件是否发生。在 Azure 中，您的事件数据将存储在 Blob 存储中。您应该在创建的容器中看到您的 Blob。在 Google 中，您的事件数据将存储在 Google Storage 中。您应该看到您创建的存储桶中存储了事件数据。

如果您看到了所有这些，恭喜！我们正式创建了一个与云无关的解决方案。诚然，这是一个非常简单的应用程序，但其思路可以在各项服务中扩展。

## 改进我们的无服务器函数

通过使用环境变量和强制执行模型来改进。

使用环境变量来存储提供商标识逻辑中重复的变量：

- 在 Serverless Framework 中或直接存储在提供商环境中使用环境变量：

```yaml
### Define function environment variables here
### environment:
###   variable2: value2
```

环境变量将使我们的存储桶和路径在各个提供商之间保持一致。它们还将确保我们不会在提供商标识逻辑中过于频繁地重复代码。

使用模型来强制执行传入请求的格式。

1. 在我们的端点上设置授权，并确保这些授权密钥作为环境变量或在提供商控制台中妥善存储。
2. 使用 JavaScript 模型来构建传入的数据结构：

```typescript
export interface requestModel {
    name: string,
    roomnumber: string
}
```

```
3. 我们也可以像在 Google Cloud 示例中那样实现请求方法检查。

项目中这两项改进的代码可以在这里找到：[`https://github.com/mgstigler/Serverless/tree/master/CloudAgnostic/`](https://github.com/mgstigler/Serverless/tree/master/CloudAgnostic/)

## 结论

在最后一章中，我们探讨了使代码与云供应商无关的方法。通过这种方式，我们可以在一个函数内访问 AWS、Azure 和 Google Cloud 服务。如果业务所有者最终决定选择某一个云供应商，该方案也能覆盖这种情况。您学习了如何将不同的云服务集成到不同的云函数中，并使其在各自的环境中易于访问。至此，您应该能够区分哪个提供商的函数被触发，以及它们在这种状态下是如何处理这些函数的。本章很重要，因为它解决了真实客户的顾虑，并提出了一个解决方案。

本章的代码也可以在 GitHub 网站上找到：

[`https://github.com/mgstigler/Serverless/tree/master`](https://github.com/mgstigler/Serverless/tree/master)

这可能是本书的结尾，但随着每个章节的知识扩展超出了我最初的设想，我会继续为每个章节添加内容。

## 索引

与供应商无关的方法 AWS Lambda 函数 业务问题 云提供商 编码 定义 强制实施模型 环境变量 执行 可行性 Google Cloud Storage 索引文件 `keyFilename` 日志 通知 工作流 策略 POST 请求 推荐 S3 bucket `serverless.yml` 文件 SMS 工作流 `storage.json` 文件 测试事件 Update Tables 流 Users 类 Amazon Web Services (AWS) Amazon S3 AWS UI Lambda 控制台 导航 定价 服务 CloudWatch 配置测试事件 环境变量 Hello World 键和值 执行结果 Hello World HTTP 资源。参见 HTTP 资源 IAM 控制台 Lambda 函数 策略 角色 选项卡 用户 `lambda storage` 事件 Amazon S3 DynamoDB 表 `ImageUrl` 属性 日志结果 API Gateway 审计日志 AWS lambda `AWS-lambda-local` Azure Application Insights 配置 功能 .NET、Node.js 和 J2EE。Azure 工具 blob 存储 函数 Functions 边栏 Hello World 函数 应用名称 创建 托管计划 HTTP 触发器 管理 边栏 资源组 运行时选项 设置 存储账户 测试 WebHook 和 HTTP API。参见 HTTP 事件 导航 Cloud Shell PowerShell 选项 资源组边栏 服务账户 存储账户资源 定价和计费 资源与运行服务 安全 高级云防御 Microsoft 策略建议 Azure Queue 存储 B 计费边栏 Blob 存储 C, D 云提供商 云控制台 函数和资源 开发 本地开发 命令行界面 (CLI) E 弹性计算云 (EC2) F Firebase Firebase Realtime Database 授权部分 Firebase CLI `firebase deploy` 命令 `firebase.json` 文件 展平数据结构 格式化与展示 函数目录 托管 `index.js` 文件 安装 JSON 主体格式 轻量级 Web App 嵌套数据 NoSQL 数据库 POST 请求 预渲染 服务动态内容 强类型变量 `flightstats` 请求 函数即服务 (FaaS) 参见无服务器计算 G GetRecipes Google Cloud 概念 Hello World 项目创建 HTTP 触发器 Postman POST 请求 属性 测试方法 HTTP 事件配置 POST 请求 导航 网络服务 定价和计费 Pub/Sub 事件 创建 定义 安全 IAM 自定义角色 Dashboard 边栏 策略 预定义角色 原始角色 项目级别 Stackdriver 日志 CloudWatch 调试模式 特性 阶段 存储桶 `bucketAccessControls` PUT 请求 `request.method` 属性 `switch` 语句 存储事件 `alertSent` 字段 创建 Firebase 命令 功能 JSON 主体格式 日志记录 逻辑与利用 无服务器框架 Realtime 数据库 Twilio 数据 变量 H HTTP 资源 API Gateway 示例 GET 方法 Lambda 函数 新子资源 阶段 选项卡 触发器 用户和服务 DynamoDB 表 GitHub WebHook 回调 创建 `handler.js` 函数 Hello World API 触发器 调试控制台 `function.json` 文件 `index.js` 文件 通知应用 输出 `package.json` 文件 Twilio 账户 `TwilioAccountSid` URL 函数 Lambda 函数 `package.json` 文件 Postman 请求 提议的项目结构 `recipeModel.ts` 文件 存储事件 Azure Queue 存储 Blob 存储 创建 初始消息 Microsoft Azure Storage Explorer `myQueueItem` `package.json` 文件 Request 节点模块结构 `tsconfig.json` I, J, K, L 身份和访问管理 (IAM) 自定义角色 Dashboard 边栏 策略 预定义角色 原始角色 项目级别 基础设施即服务 (IaaS) M Microsoft Azure Storage Explorer N, O Node.JS Node-lambda 工具 Node 包管理器 (NPM) P, Q, R 平台即服务 (PaaS) S 安全 策略 无服务器计算 架构趋势 冷启动 自定义事件驱动代码配置 开发与部署 事件驱动计算 IaaS 独立进程 基础设施控制 长期运行的批量操作 较低成本 Netflix 在线教科书商店 可扩展性 共享基础设施 测试与部署工具 供应商锁定 软件即服务 (SaaS) 软件开发工具包 (SDK) AWS Azure Google Cloud TypeScript T 触发器 云提供商 事件 HTTP 请求 输入和输出绑定 `name` 属性 POST 请求 Twilio 函数 U UpdateRecipe V, W, X, Y, Z Visual Studio Code 开发环境 安装 导航 Node.js NPM Postman Serverless Framework
```