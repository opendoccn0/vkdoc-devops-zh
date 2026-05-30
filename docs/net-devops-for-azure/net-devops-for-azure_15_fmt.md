# 10. 操作和监控发布

一旦我们的软件变更部署到生产环境中并开始运行，我们才刚刚开始。回想一下本书开头介绍的 DevOps 模型，如图 10-1 所示。我们必须制定一个运维策略。然后，我们必须始终如一地执行该策略，并进行衡量以确保一切符合预期。我们的外部 DevOps 周期将学习作为反馈，反馈到未来的变更规划中。通过在实际客户使用的情况下操作软件，我们可以

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig1_HTML.jpg](img/488730_1_En_10_Fig1_HTML.jpg)

图 10-1

洋葱 DevOps 架构为完整的 DevOps 环境提供了模型

1. 验证我们的客户能够实现他们的目标

2. 了解下一步的最佳变更是什么

在洋葱模型的外部循环中，发布阶段刚过整个循环的中点。在向客户发布软件后，我们必须良好地操作它，了解其运行状况，然后将这些学习成果反馈到未来的计划中。本章将涵盖在 Azure 中操作我们的 .NET 软件的基础知识。

## 原则

在围绕质量和测试的讨论中，软件系统的一个理想特性被称为**可测试性**。软件架构师和工程师可以讨论系统及其组件的设计，并评估该设计的可测试性。在 Azure 或任何其他环境中运行软件系统时，系统的另一个理想特性是**可观测性**。以下是相关原则：

- **随时了解软件正在做什么**

  仅仅知道服务器正在运行或网站是在线的，这远远不够。如果系统的任何功能无法按需运行，那么客户就遇到了故障。我们应该从客户及其目标的角度来思考。如果客户无法完成工作，那么即使我们系统在技术层面仍处于运行状态，对客户而言也是故障。从这个视角出发，我们可以问自己：“我们需要知道什么，才能确信我们的客户一切正常？”

- **倾听系统在说什么**

  通过各种类型的遥测数据，你可以让软件系统“发声”，它也在讲述着自己的需求。去倾听系统正在请求什么。DevOps 诊断领域的远见者 Eric Hexter 在向 Azure DevOps 用户组做演讲时提到^(⁵⁰)，通过遥测数据，系统可以请求非功能性特性或维护需求。通过检查日志和指标，我们可以发现系统需要完成的工作。这些工作可能不会出现在常规的产品待办列表里。

许多团队会讨论日志记录应达到的级别，这应成为软件的一部分。此外，许多团队已经部署了某种类型的警报机制。如果客户发来故障工单或问题报告，这便是一个信号，表明系统的**可观测性**成熟度不足。请将此领域的工作视为一份保险单。要在这一领域取得成功，确实需要投入精力、时间以及一定的资金购买产品。这份保险单需要支付保费，以换取规避风险的回报。如果忽视这一点，不支付保费，那么当业务中断时，你的组织将承担全部损失。这是“左移”思维方式的又一个实例，我们可以将可观测性设计到系统中，从而为客户提供更好的服务。

Sam Guckenheimer 曾在 Azure DevOps 播客访谈中^(⁵¹)讨论过可观测性及其重要性。

## 面向可观测性的架构

虽然本章无法涵盖可观测性所涉及的所有技术或形式，但我们将重点关注那些普遍适用的基础知识，作者认为这些知识适用于商业世界中超过 80%的.NET 应用程序。让我们从软件应发出的遥测数据类型开始：

- **指标/性能计数器**

  其中许多已内置于 Azure 平台中，但如果你正在使用队列，你会希望捕获队列长度等信息。另一个有用的指标是过去一小时/天内，你的系统正在服务的用户类型及数量。这些类型的趋势可用于触发警报。例如，如果你的正常使用量意外下降，可能意味着存在需要调查的技术问题。

- **日志消息/日志文件**

  虽然这是最常见的遥测数据类型，但执行得并不一致。系统执行的每一个操作或事务都应该被记录下来。此外，来自不同组件的日志文件和日志消息应被聚合和集中到一个存储库中，以便能够作为一个整体进行查询，从而提供系统正在做什么的完整视图。

- **心跳**

  它还活着吗？心跳可以来自外部，也可以直接内置于应用程序组件本身。这些是内置健康检查的信号和合成事务。例如，如果应用程序与支付处理器之间存在关键集成，那么了解与支付处理器的连接是否正常就非常有用。众所周知，集成很容易中断，而持续进行测试的心跳可以在客户感到沮丧并发起通知前警告我们某个软件功能无法使用。

图 10-2 展示了 Azure 中可观测性的架构模型。虽然市场上存在许多可以收集、聚合和搜索遥测数据的产品，但我们将重点关注 Azure 内置的功能。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig2_HTML.jpg](img/488730_1_En_10_Fig2_HTML.jpg)

图 10-2

每个应用程序都应向一个独立的`Application Insights`服务发送遥测和诊断信息。

`Application Insights`有能力从你应用程序的每个运行组件（包括作为系统一部分的 DevOps 管道本身）收集大量信息。我们提高软件可观测性的方法之一就是将所有可用信息收集到同一位置。`Application Insights`正提供了这种能力。如果你之前从未使用过`Application Insights`（亦被称为`AppInsights`），微软在其文档中提供了很好的概述^(⁵²)。

正如你在我们的 DevOps 管道中所见，我们拥有一个稳定的生产环境、一个或多个 UAT 环境，以及大量不断创建和销毁的 TDD 环境。你会希望`AppInsights`中的数据在环境变更时保持持久。请考虑以下环境架构。

通过为每种环境类型提供一个`AppInsights`实例，我们可以为每种环境类型的受众定制查询。例如，在 TDD 环境中，随着新版本的构建，环境会不断创建和销毁。通过在全系统验收测试执行期间捕获性能指标，我们或许能够检测到事务运行时间何时变化超过一定百分比。这可能表明从一个版本到另一个版本出现了性能下降。此外，我们的生产环境`AppInsights`存储库应该配置有警报。参考图 10-3。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig3_HTML.jpg](img/488730_1_En_10_Fig3_HTML.jpg)

图 10-3

每个环境都受益于一个`AppInsights`实例，该实例的数据随后可被聚合到 Log Analytics 或其他分析接收器中。

`AppInsights`的设计初衷是每个应用程序对应一个`AppInsights`服务。虽然你可以向遥测数据添加自定义标签以便在单个`AppInsights`实例中过滤不同环境，但该服务本意并非如此设计。它旨在从单个应用程序收集遥测数据。也就是说，它是一个版本化的、完整的软件单元。如果你已将软件拆分为多个 Git 仓库和多个 DevOps 管道，你仍然可以为在生产环境中运行的软件系统使用单个`AppInsights`服务。做出此决定时，你必须问自己想要对数据执行什么样的查询，以及希望如何对数据进行分段。以我们的示例应用程序为例，我们有多个组件，它们会为每个环境向一个单一的`AppInsights`实例发送遥测数据。总共，我们拥有三个`AppInsights`服务，每个环境一个。既然你已经了解了应用程序组件与`AppInsights`之间的关系，让我们开始在我们的软件中启用可观测性吧。

## 快速上手可观测性

虽然我们时不时会销毁和重建 TDD 环境以及 UAT 环境，但我们希望 `AppInsights` 能够持久稳定运行。因此，我们将 `AppInsights` 服务放在一个独立于可能被销毁的环境的资源组中。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig4_HTML.jpg](img/488730_1_En_10_Fig4_HTML.jpg)

图 10-4 资源组

这些服务位于它们自己的资源组 `"Onion-DevOps-Architecture-diagnostic"` 中。你可以随意命名这个资源组。与你的预生产环境不同，这个资源组将长期存在，如图 10-5 所示。一旦我们部署好 `AppInsights`，就可以准备应用程序以发送遥测数据了。首先，你需要在 Visual Studio 中为你的项目添加 `AppInsights` NuGet 包。ASP.NET 项目提供了一些快速入门工具来帮助你完成此操作，但你也可以将这些包添加到任何你喜欢的项目中。在我们的 Visual Studio 解决方案中，`Core` 项目的依赖关系被保持得尽可能精简——本质上，这个库只包含普通的 C# 对象（POCO）。因此，我们将选择 `UI` 和 `Core.AppStartup` 项目来接收 `AppInsights` 依赖项，如图 10-6 所示。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig6_HTML.jpg](img/488730_1_En_10_Fig6_HTML.jpg)

图 10-6 `Core` 项目只是不含依赖项的 POCO，因此 `AppInsights` 将添加到 `Core.AppStartup` 和 `UI` 项目中

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig5_HTML.jpg](img/488730_1_En_10_Fig5_HTML.jpg)

图 10-5 每种环境类型都在同一区域拥有一个专用的 `AppInsights` 实例

要选择的 NuGet 包是 `Microsoft.ApplicationInsights.AspNetCore`。此包适用于在 Azure AppServices（包括 WebJobs 和 Azure Functions）中运行的代码。对于在 Windows 虚拟机上运行的软件，还有其他包可用，但如果你的应用程序是 .NET Core，则只需要这一个。

一旦你有了可用的 `AppInsights` NuGet 包，你就需要在应用程序中找到一个架构上合适的位置来观察正在发生的事务，以便将信息发送到 `AppInsights`。在这个应用程序中，我们已经实现了一种总线模式，其中用户意图被封装成 C# 消息（对象）。命令和查询对象被“向下”发送到总线执行。我们可以在 `TelemetrySink` 类中添加一些拦截代码，如下所示：

```csharp
using Microsoft.ApplicationInsights;
using Microsoft.ApplicationInsights.DataContracts;
namespace ClearMeasure.OnionDevOpsArchitecture.Core.AppStartup
{
public class TelemetrySink : ITelemetrySink
{
public void RecordCall(IRequest request,
TResponse response)
{
var telemetryClient = new TelemetryClient();
EventTelemetry telemetry = new EventTelemetry();
telemetry.Name = request.GetType().Name;
telemetryClient.TrackEvent(telemetry);
telemetryClient.TrackTrace(request.GetType().Name +
":- " + request.ToString(), SeverityLevel.Information);
}
}
}
```

如果你还没有探索过本书示例应用程序的源代码，以下代码来自 `ExpenseReportController` ASP.NET MVC 控制器的操作方法：

```csharp
public IActionResult Index()
{
var command = new ListExpenseReportsCommand();
ExpenseReport[] reports = _bus.Send(command);
var orderedReports = reports.OrderBy(report => report.Number);
return View(orderedReports.ToArray());
}
//..//
public class ListExpenseReportsCommand : IRequest
{
}
```

用户界面中的代码接收来自用户的请求，并将其发送到总线。该请求用于列出费用报告。此类实现了 `IRequest<T>` 接口。我们的 `TelemetrySink` 可以访问流经应用程序的每个请求，只需几行代码，就能记录该请求的跟踪信息和一个自定义事件。在你的应用程序中，你可能会提取更多信息，例如应用程序正在做什么、执行操作的用户，以及其他便于后续查询的相关元素。除了这段代码之外，还需要注意确保 `appsettings.json` 文件不会将遥测数据从工作站发送到某个环境的 `AppInsight` 实例。事实上，务必小心，不要意外地将 `AppInsights` 资源中的任何检测密钥提交到 Git。`appsettings.json` 文件可能如下所示：

```json
{
"Logging": {
"LogLevel": {
"Default": "Debug"
}
},
"AllowedHosts": "∗",
"ApplicationInsights": {
"InstrumentationKey": "bogus value"
}
}
```

通过在 `ApplicationInsights.InstrumentationKey` 中放入一个虚假值，可以确保不会从本地开发工作站发送任何遥测数据。相反，你可以通过在调试（F5）模式下运行应用程序来尝试和验证你的遥测数据。

Application Insights 搜索窗口可能不太容易找到，但它允许你在本地开发诊断功能，而无需连接到 Azure。你需要确保导出的是你认为应该导出的遥测数据。当你在调试模式下运行应用程序时，你不仅可以检查添加的遥测数据，还可以检查自动为你捕获的海量数据。请参考图 10-7。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig7_HTML.jpg](img/488730_1_En_10_Fig7_HTML.jpg)

图 10-7 可以使用 `AppInsights` 窗口在本地工作站上查看遥测数据，无需连接到 Azure

你在图 10-8 的顶部添加了自定义事件，但你并未添加任何代码来捕获从应用程序发送到 SQL Server 数据库的 SQL 语句。此视图允许你搜索任意数量的属性，以深入了解你的应用程序。为了挖掘更多数据，你可以在调试会话中捕获遥测数据的同时，从命令行运行全套的自动化全系统验收测试：

```
dotnet vstest .\ClearMeasure.OnionDevOpsArchitecture.AcceptanceTests.dll
```

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig9_HTML.jpg](img/488730_1_En_10_Fig9_HTML.jpg)

图 10-9 运行验收测试后，你可以看到 Application Insights 捕获的所有遥测数据

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig8_HTML.jpg](img/488730_1_En_10_Fig8_HTML.jpg)

图 10-8 `AppInsights` 会自动为你捕获常见的指标和依赖项（请参考图 10-9）。

如果你在验收测试程序集所在的文件夹中运行上述命令，你可以积累相当多的遥测数据用于搜索。你可能需要休息一下，喝杯茶或咖啡，同时等待浏览器窗口停止闪烁，因为所有 Selenium 测试正在以最快的速度执行你的应用程序。

有趣的是，Application Insights 不会自动捕获任何数据、参数或参数值。因此，你需要添加代码来显式地执行此操作。这样做时，请注意不要将任何敏感数据字段导出到监控系统，因为该系统可能具有与生产数据库不同的数据安全控制措施。然后，当你对应用程序的遥测数据迭代感到满意后，就该将应用程序与 Azure 订阅中特定于环境的各个 `AppInsights` 服务进行关联了。

## Application Insights 配置与 DevOps 部署指南

`Application Insights` 不会自动捕获任何用户数据或 SQL 参数。如果需要捕获参数，您需要直接添加，同时注意处理敏感数据字段。

对于部署的执行，了解新发布候选包何时从一个环境提升到另一个环境非常重要。为此，您需要在部署步骤中添加一个“发布批注”（`Release Annotation`）任务。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig10_HTML.jpg](img/488730_1_En_10_Fig10_HTML.jpg)

图 10-10 发布批注任务在 `AppInsights` 中标记部署

您应该将此任务放在首位，这样即使部署失败，`Application Insights` 也能接收到一个“部署已启动”的标记。通过这种方式，即使部署中途失败，`AppInsights` 也会记录某个版本已开始部署。将来在回顾一段异常和严重故障的时期时，您无需费力回忆就能将糟糕的部署与异常高发的时期联系起来。

在“`UI Deploy`”步骤中，您还需要将 `appsettings.json` 文件添加到 JSON 变量替换文本区域，以便您的变量能够被评估以进行 JSON 替换。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig11_HTML.jpg](img/488730_1_En_10_Fig11_HTML.jpg)

图 10-11 `AppInsights` 检测密钥位于 `appsettings.json` 文件中

配置完成后，并且为每个环境添加了一个命名正确的 `InstrumentationKey` 变量后，您的发布配置就可以进行部署了。请参考图 10-12。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig12_HTML.jpg](img/488730_1_En_10_Fig12_HTML.jpg)

**图 10-12**

每个环境都需要自己的 `InstrumentationKey`

当您的下一个版本运行时，您将能够看到来自每个环境的发布标记和遥测数据。除了获得生产可观测性之外，这对于发现非功能缺陷（如可伸缩性问题）也很有用。当您的验收测试运行时，您的发布候选包将接受首次完整的系统测试。

我们的示例应用只有少量验收测试，因此捕获的数据仅来自这些测试；然而，当您有多个功能分支并行执行发布，并且同时创建和运行多个 TDD 环境时，您将在图 10-13 中看到所有这些信息。搜索功能将能够关联版本。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig13_HTML.jpg](img/488730_1_En_10_Fig13_HTML.jpg)

**图 10-13**

我们的 TDD 环境的 `AppInsights` 性能视图现在显示了与验收测试运行相关的发布标记

在应用程序的每个 .NET 程序集中打上并嵌入版本号具有下游好处和影响。`Application Insights` 中的遥测数据会记录版本号。请确保版本号是可用的。

如果您在 Azure 门户中点击发布标记，可以查看有关发布该应用程序的详细部署信息，该应用程序负责生成记录的遥测数据。

发布标记包含指向发布和发出遥测数据的应用程序的 `Azure DevOps` 项目的超链接，如图 10-14 所示。`BuildNumber`（源自持续集成构建）会与 `Application Insights` 中记录的每一条遥测数据一起出现。现在，您已经将 `Visual Studio` 中的代码（存储在 `Git` 中）与 `Azure` 环境中实时捕获的使用数据连接起来了。

![../images/488730_1_En_10_Chapter/488730_1_En_10_Fig14_HTML.jpg](img/488730_1_En_10_Fig14_HTML.jpg)

**图 10-14**

`AppInsights` 中的发布标记记录了关于部署该应用程序的发布的丰富信息

## 总结

您做到了！您已经完整地经历了针对 Azure 的 .NET DevOps 流程。在某些圈子里，“DevOps 流程”这个术语被讨论得好像是一件简单的事情。从本文中您可以看到，为了使“DevOps 流程”正常运转，需要将众多的概念、决策和步骤整合在一起。当一切正确组合时，团队能够快速行动，在需要时进行变更，并能够良好地运营软件。您可能希望在某些步骤上采取与本书指导不同的做法。如果您已经拥有一个完全可运行的 DevOps 环境，并且至少具备本书中阐述的所有能力，那么您已经走在通往精通的道路上了。去实现您的想法吧。如果您还没有一个至少具备这些能力的、功能齐全的 DevOps 环境，本作者的建议是“按部就班”地实施 DevOps。然后，当您能够以极短的周期完成从代码变更到生产环境稳定部署的循环后，再进行您的更改。在您的 DevOps 之旅中，请运用守破离（`ShuHaRi`）^（53）的理念。请时常参考本书附带的在线公共项目，地址为：`https://dev.azure.com/clearmeasurelabs/Onion-DevOps-Architecture`。

## 索引

### A

- `az` 命令

    - `Azure App Service`

        - 使用 `az` 命令创建 Web 应用

        - 使用 Cloud Shell

        - 使用命令 Shell

        - 部署槽（`Deployment slots`）

            - 比较浏览器窗口

            - 创建阶段槽（`Stage Slot`）

            - 测试应用

- `Visual Studio`

    - `Azure pipeline`，部署

    - 验收测试

    - 应用组件

    - `ARM` 模板

        - 下载包

        - `NuGet` 包

        - `PowerShell` 脚本

        - `PowerShell` 任务

        - `SQL` 数据库

        - `TDD` 环境

        - `UpdateAzureSQL.ps1` 文件

        - 变量

        - `YAML` 配置

- `ARM` 附件视图

- 构建摘要页面

- 关键业务应用程序

- `CI` 构建

    - 持续部署触发器

    - 环境

    - 功能

    - 关键部分

    - `NuGet` 包

    - `NUnit` 测试

    - `NUnit/XUnit` 测试

    - 部署前条件

    - 属性页

    - `Selenium` 驱动程序

    - `Selenium` 测试

    - `TDD` 环境

    - `UAT` 和生产环境

    - 数据库和数据

    - 执行

    - 手动审批

    - `master` 分支

    - 生产配置变量

- `Azure Pipelines`

- `Azure Repos`

- `Azure Resource Manager`（`ARM`）

- `Azure Test Plans`

### B

- 构建代码结构

    - 构建和 `CI`

    - 构建功能分支流程

    - `master` 分支流程

    - 构建类型

        - 使用 `Azure Pipelines`

- `CI` 构建配置

    - 命令行参数

    - 仪表盘

    - .NET Core 解决方案

    - `dotnet.exe restore` 输出

    - 私有构建脚本

    - 阶段

    - 测试

    - 变量定义

### C

- `CIBuild` 函数

- `Commit` 阶段

- 持续交付

- 持续集成（`CI`）

- 持续集成（`CI`）和部署

    - 配置 `Azure Pipelines`

        - 管道访问 `GitHub` 仓库

        - 创建构建定义

        - `GitHub` 提交发布，添加工件面板

        - 发布，管道名称

        - 发布，生产环境

        - 发布，模板选择

- 创建 `Azure DevOps` 组织

- 检查 `Azure Pipelines`

    - 管道

        - 构建定义

        - 发布管道

        - `GitHub` 仓库选项

        - 移除本地 `Git`

### D、E

`DataConfigurationStub()`

缺陷移除效率（DRE）实施 全系统测试 集成测试 静态分析 单元测试 检查 高层条目 拉取请求 代码 可衡量的 DevOps 流程 静态分析技术 检查 静态分析 测试 测试 全系统测试 集成测试 手动单元测试

部署管道 Azure 参见 Azure 管道 数据变更 管理数据 配置数据 数据模式 数据类型 用户数据

环境 生产环境 TDD 类型 UAT 原则 运行时架构 逻辑视图 物理视图 类别 验证步骤

DevOps 架构 应用程序运行时 CI 构建 开发视图 逻辑结构 逻辑视图 手动测试环境 方法论 放大反馈循环 持续实验 系统思维 包管理 物理视图 私有构建 问题 爆炸性增长 参考实现 流程视图 生产环境 生产监控 场景 解决方案结构 TDD 环境 工具 版本控制 以 DevOps 为中心的应用程序 洋葱架构 集成 DevOps 资产 在 .NET Core 中实现

### F、G、H

全系统测试

### I、J、K、L

集成测试

### M

监控与调试 警报 Application Insights 调试 日志记录 日志流式处理 概览面板 自助工具

### N

.NET 软件，在 Azure 中 可观测性 Application Insights 架构模型 控制器操作 检测密钥 JSON 替换 原则 发布注释 任务 发布标记 `TelemetrySink` 类 遥测类型 可测试性 NuGet

### O

洋葱 DevOps 架构

### P、Q

打包函数 专业 DevOps 环境 DORA 状态 消除歧义 工具 Azure 订阅 运行时环境 服务 Visual Studio 2019

### R、S

发布候选包 Azure 制品 工作流组件 部署配置 Git 仓库 NuGet 包，`CIBuild` 函数 NuGet 包，`Pack` 函数 NuGet 包，PowerShell 函数 规则边界 事件序列

### T

Team Foundation 版本控制（TFVC） 测试驱动开发（TDD） 跟踪代码 Azure Repos Azure Repos 配置 选择分支模式 GitHub Git 仓库 应用程序 关系 规则 结构 版本控制

跟踪工作 Azure Boards，分支 变更流程 模板 创建拉取请求 自定义状态 GitHub 连接 集成 链接提交 状态，在软件开发中 项目 工作项类型

### U、V、W、X、Y、Z

单元测试