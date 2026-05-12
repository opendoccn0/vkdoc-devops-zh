# 发布候选版本创建

您之前已经学习了如何编码、构建和验证软件构建。为使该构建成为发布候选版本，您必须将其打包为适合生产发布的格式。此外，为了使持续集成的“提交阶段”^(³⁹)更加稳健，您需要将构建打包以部署至 TDD（测试驱动开发）环境。该环境在前文中已被定义为专门用于执行自动化测试的部署环境。在此环境中执行的测试类型为验收测试。^(⁴⁰)对于 Web 应用程序，通常使用 Selenium^(⁴¹)通过用户界面进行测试。您还可以创建其他需要软件系统完全部署实例才能执行的测试套件。本章将重点介绍为将构建转换为带版本的、可部署至下游环境的发布候选版本所需设计和配置的核心要素。内容涵盖相关原则、包与软件架构之间的关系模型，以及包的存储与使用流程。



## 设计发布候选架构

为了指定发布候选包的架构，你需要分析 4+1 架构的逻辑层和物理层，并确定部署单元。请记住以下关于发布候选包的实用原则：

- **一次构建/打包，多次部署**

持续集成构建成功后，会打包一组发布候选包。这些包应适用于任何环境的部署，包括生产环境。不要配置专门的分支或构建流程来为每个环境单独构建。我们之所以采用“一次构建打包”的方式，是为了确保 DevOps 流水线中后续的每一个活动，都能进一步验证该发布候选包是否适合发布给生产环境的用户。一旦发现问题，该发布候选包即失去发布资格。当一个发布候选包顺利通过整个流水线时，我们可以确信它已为用户准备就绪。

- **每个运行时组件对应一个包**

通常，一个发布候选由一组包（对于 .NET 应用来说是 `NuGet` 包）组成。物理架构层中的每个运行时组件都对应一个包。也就是说，我们的网站完全打包在一个 `NuGet` 包中；我们的 SQL Server 数据库架构和迁移脚本则打包在另一个独立的 `NuGet` 包中，依此类推。

- **使用 NuGet 包格式**

虽然任何人都可以发明新的包格式，但最好使用具有查看器等工具支持的行业标准格式。.NET 的包格式是 `*.nupkg` 文件（读作 NUPKEG）。虽然从技术上讲，你可以将文件放入 `*.zip` 文件中，但更好的做法是针对平台使用更具体的格式。同理，如果你开发的是 NodeJS 应用，就应该使用 `*.npm` 包格式。

- **将构建编号嵌入为发布候选版本号**

构建编号会根据你指定的格式自动分配。将构建编号贯穿到发布候选的每个包中。如果你有构建编号 `3.4.352`，那么发布候选的所有 `NuGet` 包都应标记为 `3.4.352`。这确保了无论处于哪个环境，你始终能知道正在测试的发布候选以及创建该发布候选的构建版本。

- **仅打包应用程序产物**

请注意，不要打包任何与环境相关的文件或配置。放入每个应用程序组件包的内容应适用于任何环境的部署。全局配置是合适的，但任何因环境而异的配置都应在部署时、而非打包时注入。要警惕包中任何包含环境名称引用的内容。

## 创建与使用发布候选包

首先，我们来看看发布候选在流程中所处的位置。图 8-1 展示了我们 DevOps 流水线中的事件顺序。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig1_HTML.jpg](img/488730_1_En_8_Fig1_HTML.jpg)

图 8-1

发布候选包是构建与部署之间的桥梁

发布候选包由 CI 构建创建，并由部署配置使用。在 Azure Pipelines 中，无论运行时组件的数量多少，你的应用都只有一个持续集成构建。对于一个包含 Visual Studio 解决方案的单一 Git 仓库，你只有一个构建。该构建在其所有步骤成功后，应将你的应用程序打包成一组 `NuGet` 包以进行部署。我们稍后会更详细地讨论如何确定包的数量。

一旦发布候选（即将成功的构建结果）被打包完成，构建配置应将它们推送到 Azure Artifacts。Azure Artifacts 为你的团队提供了内置的 `NuGet` 源。除非你有特殊理由使用其他方案，否则请使用此源。发布候选包推送完成后，CI 构建即结束并报告成功状态。如果发布候选无法打包或存储，则构建应失败。

虽然我们尚未涉及发布配置或部署（这些将在后续章节中介绍），但这里先说明包的用途流程。每个下游环境（TDD、UAT 和 Prod）的部署过程都会从检索发布候选的 `NuGet` 包开始。该过程会访问 Azure Artifacts 中托管的 `NuGet` 源，检索包、解压，并利用其中的内容来部署你的应用程序。构成单个发布候选的同一组包，应被用于每个环境的部署。



### 定义包的边界

大多数应用程序都包含多个运行时组件。因此，构成发布候选版本的包集合中，应当包含多个 NuGet 包。应用程序中每个以特定方式部署的部分都应单独打包，如图 8-2 所示。下面我们来探讨如何确定每个包的边界。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig2_HTML.jpg](img/488730_1_En_8_Fig2_HTML.jpg)

**图 8-2** 应用程序的每个运行时组件都应拥有自己的包

假设一个应用程序包含三个可部署的组件。第一个组件是使用 ASP.NET 的 Web 应用程序，它被部署到 Web 服务器或 Azure AppService。第二个组件是一个离线作业，可能是批处理作业或监听队列的处理程序服务。这类组件非常常见，通常部署为 Windows 服务、Azure Functions 或 WebJobs。第三个组件是 SQL Server 数据库。无论是本地部署还是 Azure SQL，我们都需要部署架构和全局数据变更。

应用程序的这三个组件各自运行在独立的内存空间和进程中，因此具有不同的部署特性，部署目标也各不相同。基于这些原因，每个组件都应打包到自己的 NuGet 包中。这样，每个组件都能在保持灵活性的前提下，部署到适当的目标位置。虽然你有可能将三个组件部署到同一台服务器，但也完全可以将其部署到完全不同的服务器。事实上，你甚至可以将 ASP.NET UI 的 Web 应用程序部署到 Web 服务器场中的多台服务器，或部署到多个 Azure 区域。发布候选版本包的结构应映射到应用程序运行组件的物理架构，而无需考虑服务器环境的拓扑结构。

除了每个应用程序组件之外，发布候选版本始终会附带一些额外的资产。这些资产并非生产代码，仅用于验证发布候选版本。在图 8-2 中，你会看到“验收测试”。在 Visual Studio 中，这表现为一个项目，通常是 NUnit 或其他测试框架。如果应用程序是 Web 应用程序，则 Visual Studio 项目中的测试很可能会使用 Selenium 来测试完整部署的应用程序。由于需要完整的应用程序部署，这些测试与应用程序的版本紧密相关；因此，它们属于特定的发布候选版本，需要与其他组件一起打包和部署。在本章前面的流程图中，你看到 TDD 环境是第一个部署环境。在应用程序完全部署后，验收测试包将被检索并安装到部署服务器上。然后，针对在 TDD 环境中运行的发布候选版本执行测试。通过这种方式，我们可以打包额外的资产，使 DevOps 管道更加健壮，从而在将发布候选版本推送到下一个下游环境之前，能够检测出更高比例的缺陷。

### 发布候选版本的 Azure Artifacts 工作流

现在你已经了解了如何确定发布候选版本的架构，接下来我们看看实际应用。我们将在 Azure DevOps Service 中使用此配置作为示例应用程序。在项目配置中，你需要确保已将 Azure Artifacts 作为管道的启用服务。^(⁴³) Azure Artifacts 是一个独立产品，但与 Azure Pipelines 结合使用。它作为存储服务，用于存储持续集成构建生成的发布候选版本组件。

我们将要打包的应用程序包含三个可部署的组件，它们一同构建并版本化：

*   网站用户界面（UI）
*   离线作业
*   数据库

除了这些应用程序组件，此应用程序还包含将被打包和部署的验收测试。请参考第 7 章，了解如何在验证 Web 应用程序时构建全系统验收测试。为了在 TDD 环境中针对我们的应用程序运行这些验收测试，我们必须打包并存储属于此应用程序版本的验收测试，版本号必须匹配。

之前，我强调了版本控制在 DevOps 管道中的重要性。在图 8-3 中，请检查 Azure Artifacts 中的发布候选版本包。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig3_HTML.png](img/488730_1_En_8_Fig3_HTML.png)

**图 8-3** 发布候选版本的版本号会被标记在 NuGet 包以及其中的每个程序集上

由于正确的版本号现已嵌入到每个程序集中，你的代码便能访问它。无论你将其显示在屏幕底部，还是将其包含在诊断遥测或日志中，你都可以利用版本号来判断某个问题或错误是出现在旧版本还是当前版本。没有版本号，你将如同盲人摸象。不要试图使用日期时间戳来解读你正在处理的构建版本。请明确地将版本号推送到每个资产中。

不要试图使用日期时间戳来解读你正在处理的构建版本。请明确地将版本号推送到每个发布候选版本 NuGet 包中的每个程序集中。



### 指定包的创建方式

为了完整说明包的创建流程，请回顾我们的构建脚本，该脚本应存放在 Git 仓库的顶层目录。请参考图 8-4。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig4_HTML.jpg](img/488730_1_En_8_Fig4_HTML.jpg)

图 8-4

我们的 PowerShell 构建脚本存放在 Git 仓库的顶层目录，文件名为 `build.ps1`。

在本地工作站上运行私有构建时，无需进行打包；但当此脚本作为 CI 构建的一部分运行时，打包是构建成功前的最后一步。该 PowerShell 函数负责将项目打包为 NuGet 包。

```
Function Pack{
Write-Output "正在打包 NuGet 包"
exec{
& dotnet publish $uiProjectPath -nologo --no-restore --no-build
-v $verbosity --configuration $projectConfig
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.UI"
--version $version
--basePath $uiProjectPath\bin\$projectConfig\$framework\publish
--outFolder $build_dir --overwrite
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.Database"
--version $version --basePath $databaseProjectPath
--outFolder $build_dir --overwrite
}
exec{
& dotnet publish $jobProjectPath -nologo --no-restore --no-build
-v $verbosity --configuration $projectConfig
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.Job"
--version $version
--basePath $jobProjectPath\bin\$projectConfig\$framework\publish
--outFolder $build_dir --overwrite
}
exec{
& dotnet publish $acceptanceTestProjectPath -nologo --no-restore
--no-build
-v $verbosity --configuration $projectConfig
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.AcceptanceTests"
--version $version --basePath
$acceptanceTestProjectPath\bin\$projectConfig\$framework\publish
--outFolder $build_dir --overwrite
}
}
```

由于我们有四个需要部署的组件，因此生成了四个 NuGet 包。请注意，我使用的是 `Octo.exe` 工具^((44))。其全称为 `OctoPack`，是 NuGet 的一个开源包装器，你可以在 GitHub 上找到其源代码。NuGet 最初是为库依赖项设计的包格式，后来才被应用于应用程序打包。你当然可以直接使用 `NuPack`，但 `OctoPack` 对 `NuPack` 进行了封装，并克服了一些默认约定和假设，这些约定和假设在打包应用程序组件进行部署时并不完全适用。

在构建脚本中加入上述 PowerShell 代码后，我们可以像图 8-5 所示那样配置 Azure Pipelines。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig5_HTML.jpg](img/488730_1_En_8_Fig5_HTML.jpg)

图 8-5

Azure Pipelines 调用存储在 Git 中的构建脚本，以尽量减少全局步骤配置

请注意，在 `build.ps1` 文件中调用了 `CIBuild` 函数。该函数如下所示：

```
Function CIBuild{
Init
MigrateDatabaseRemote
Compile
UnitTests
IntegrationTest
Pack
}
```

`Pack` 函数是最后被调用的。然后，在正确创建了 NuGet 包之后，我们的"NuGet 推送"构建步骤会将它们放入 Azure Artifacts 服务，从而让任何访问 NuGet 源的其他进程都可以使用这些包。请参考图 8-6。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig6_HTML.jpg](img/488730_1_En_8_Fig6_HTML.jpg)

图 8-6

我们针对候选发布版 1.0.594 的数据库组件包含升级架构所需的数据库迁移脚本

由于我们拥有数据库迁移工具和完整的脚本集，因此可以在任何选定的服务器上运行数据库迁移过程。此外，将辅助性的 `*.ps1` 文件包含在包中，将减少必须在 Azure Pipelines 中显式配置的步骤。

尽管 YAML 将成为所有构建和发布的格式，但支持该功能的工具尚未就绪。预计在合适的时机转向基于 YAML 的配置。YAML 将使你能够将整个管道配置存储在 Git 仓库中。

## 在部署配置中使用候选发布包

虽然我们将在下一章深入探讨部署，但了解构建或发布配置如何按需从 Azure Artifacts 检索 NuGet 包是很有用的，如图 8-7 所示。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig7_HTML.jpg](img/488730_1_En_8_Fig7_HTML.jpg)

图 8-7

回顾环境部署如何向 Azure Artifacts 请求获取包

请记住我们环境的顺序。对于 TDD 环境，你需要部署完整的应用程序，然后拉取并安装 `AcceptanceTests` 包，以便运行这些测试。`AcceptanceTests` 包仅存在于 TDD 环境中。如果你创建了其他需要在完全部署的环境上运行的测试套件，可以使用相同的模式：将其打包成一个包，存储在 Azure Artifacts 中，并在部署期间检索。

"下载包"步骤允许我们轻松地为任何候选发布版检索一组 NuGet 包，如图 8-8 所示。由于 NuGet 包本质上是带有清单的 `*.zip` 文件，因此此步骤会在用作代理的服务器（无论是托管代理还是你自己的私有代理）的目标目录中检索并解压 NuGet 包。你可以看到构建编号对管道有多重要。一切都与构建编号相关联。

![../images/488730_1_En_8_Chapter/488730_1_En_8_Fig8_HTML.jpg](img/488730_1_En_8_Fig8_HTML.jpg)

图 8-8

TDD 环境发布/部署配置的一部分

## 共享库如何处理？

如果你的 Visual Studio 解决方案中包含一个你想与其他团队或其他应用程序共享的类库，请像对待应用程序组件一样对待它。将其作为 CI 构建的一部分进行打包。将其推送到 Azure Artifacts。其他有权访问该 NuGet 源的开发者将能够像使用公共 NuGet 包一样拉取该库。当你有一个新的库构建版本时，该源将自动接收该库，作为新构建的结果。

## 总结

在本章中，你学习了如何将应用程序打包为候选发布版，该版本由一组 NuGet 包组成。我们的经验法则是：

- 一次构建，多次部署。
- 将构建编号作为官方版本号贯穿所有环节。
- 使用 NuGet 作为包的格式。
- 在 Azure Artifacts 中归档候选发布版。
- 打包需要在部署环境中执行的测试套件。
- 通过 Azure Artifacts 打包和发布共享库。

