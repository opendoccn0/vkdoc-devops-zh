# 6. 构建代码

在第 5 章中，你学习了如何正确组织 Git 仓库以准备 DevOps 自动化。在本章中，你将学习如何构建代码。你将了解私有构建和集成构建（通常称为持续集成构建或 CI 构建）之间的区别。并且你将学习如何在`Azure DevOps Services`中配置你的 CI 构建。如果你正在跟随代码进行操作，请确保你已经克隆了示例应用程序。

```
https://clearmeasurelabs@dev.azure.com/clearmeasurelabs/
Onion-DevOps-Architecture/_git/
Onion-DevOps-Architecture
```

## 构建的结构

2007 年，Paul Duvall、Steve Matyas 和 Andrew Glover 出版了一本书，名为《持续集成：提高软件质量并降低风险》。^((24)) 当时，持续集成是一个新话题，业界正在进行广泛的讨论。这本书记录了持续集成实践领域经过验证的结构。书中清晰地定义了两种类型的构建：

- **私有构建**

- **集成构建**

私有构建仅在单个开发者工作站上运行，它是一种用来了解即时变更是否破坏了应用程序稳定性的工具。集成构建在共享服务器上运行，属于整个团队。它构建来自众多开发者的代码。随着分支模型的普及，集成构建已被调整用于特性分支以及`master`分支。在我们继续讨论如何实施构建之前，让我们先回顾一下构建过程的结构和流程。

### 功能分支上的构建流程

在讨论私有构建或 CI 构建的具体步骤之前，我们先从宏观层面看一下。当你开始处理一个用户故事或软件变更时，无论采用何种分支策略，你都会创建一个分支。请记住，在第 4 章中，你了解到即使是采用主干开发方法的人，仍然会使用短期分支。图 6-1 展示了在功能分支上工作时发生的构建活动流程。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig1_HTML.jpg](img/488730_1_En_6_Fig1_HTML.jpg)

**图 6-1** 功能分支上代码的构建流程跨越三个环境

当你修改代码时，你会在每个暂停点运行私有构建。这能保护你的安全。如果你不小心破坏了某些东西，你会立刻发现。由于你使用的是 Git 这种去中心化的版本控制系统，你会进行许多短小精悍的提交。这让你可以非常轻松地撤销更改。根据你的判断，你会在本地运行私有构建。在我们的应用中，这是一个 PowerShell 脚本，本章后面会详细介绍。当你决定将更改推送到团队的 Git 服务器时，CI 构建会检测到这些更改，并在团队的构建服务器上运行集成构建流程。成功后，构建会将生成的构件归档，很可能是在 Azure Artifacts（一个 NuGet 仓库）中。然后，一个自动化部署脚本会触发，将这些构建的构件部署到一个专用于持续集成流程的环境。这个环境的最佳名称是“TDD 环境”。此环境的目的是验证：(1) 新版本的软件可以部署；(2) 新版本的软件仍然通过所有验收测试。这确实要求你的代码库中有全系统验收测试。如果没有，那么开始开发它们也很容易。在验收测试成功并且你确定你的更改已经完成后，作为开发人员，你将创建一个拉取请求，以便你的团队知道你相信你的分支上的工作已经完成，并且代码已准备好接受审查以纳入主分支。

### 主分支上的构建流程

一旦拉取请求被批准，你的分支会自动合并到主分支。无论你使用的是 GitHub 还是 Azure Repos，情况都是如此。负责监控更改的 CI 构建将会启动。成功后，构建构件将作为 NuGet 包存储在 Azure Artifacts 中。然后，构建将被部署到 TDD 环境，以验证可部署性并运行自动化的全系统验收测试。一旦这些验收测试成功完成，该构建就被视为一个有效的发布候选版本。也就是说，它是一个带有编号的潜在发布候选版本，可以在手动测试环境（甚至其他自动化测试环境）中进行进一步验证，并沿着流水线部署到生产环境。图 6-2 展示了主分支构建的生命周期。

软件构建的可部署包可以简单到只是一个 zip 文件，但在 .NET 中，NuGet 包是标准格式，它们旨在被归档到 Azure Artifacts 中。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig2_HTML.jpg](img/488730_1_En_6_Fig2_HTML.jpg)

**图 6-2** 主分支上更改的构建流程以产生新的发布候选版本结束

### 构建的步骤

在我们详细讨论如何在你自己的工作站和 Azure Pipelines 中配置构建之前，让我们先回顾一下私有构建和 CI 构建必须包含的步骤。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig3_HTML.jpg](img/488730_1_En_6_Fig3_HTML.jpg)

**图 6-3** 私有构建和 CI 构建有许多共同步骤

私有构建在开发人员工作站上运行。CI 构建在共享的团队构建基础设施上运行，无论是一台完整的服务器还是在 Azure Pipelines 中。测试驱动开发（25）（TDD）引入了 Arrange、Act、Assert 的验证概念。流程如下：

1.  **Arrange（安排）**：在任何验证中，无论是自动化测试、手动测试、静态分析还是 CI 构建，验证过程都负责设置一个可以运行的环境。

2.  **Act（执行）**：在这一步，你执行一个过程，运行一些代码，启动一个程序，等等。

3.  **Assert（断言）**：最后，你查看结果。你检查以确保实际发生的情况与你预期发生的情况一致。如果实际发生的情况满足了预期，那么你的验证就成功了。如果它没有满足预期，你的验证就失败了。

就像在 TDD 中一样，构建过程是一种正式的验证。你需要在构建脚本中添加步骤，为构建运行设置环境（Arrange），运行从源文件到可执行形式的转换（Act），并尽可能多地检查项目（Assert）。在图 6-3 中，你可以看到既存在于我们私有构建中也存在于我们 CI 构建中的活动类型。让我们逐一了解：

*   **启动（Start）**：私有构建将由开发人员按需触发。CI 构建将由 Git 仓库上的监视器触发——当有新的提交发生时触发。

*   **清理（Clean）**：删除所有临时目录或文件，并清除以前构建的所有残留物。

*   **版本设定（Version）**：将构建号注入到所需输入的任何区域，以便最终的可执行软件印上构建的版本号。私有构建通常使用硬编码的版本，例如`0.0.0`或`9.9.9`，这样任何观察到的人都能立即知道该构建来自私有构建。在 Azure Pipelines 中，构建号将来自一个环境变量，构建脚本应该将这个号推送到相关位置，例如.NET Framework 的`AssemblyInfo.cs`文件或.NET Core 的`dotnet.exe`命令行。如果省略此步骤，生成的.NET 程序集将不会正确标记构建号。

*   **数据库迁移（Migrate Database）**：此步骤代表应用程序正常运行所需的任何环境性内容。大多数应用程序存储数据，因此需要创建一个数据库并将其迁移到当前架构，为后续的构建步骤做准备。本书中，我们展示的示例使用的是 SQL Server 关系数据库架构。

*   **编译（Compile）**：此步骤将源文件转换为程序集，并执行任何编码、转译（26）、压缩等操作，以将源代码转换为适合在目标运行时环境中执行的形式。

*   **单元测试（Unit Tests）**：这是属于 Assert 类别的第一步。既然我们有了可以验证的软件形式（假设编译步骤成功），我们从最快类型的验证开始。单元测试执行那些不跨进程调用的类和方法。在.NET 中，这指的是`AppDomain`，它是一个内存空间的边界。因此，单元测试速度极快。

*   **集成测试**：这些测试确保应用程序的各个组件能够相互集成。最常见的是我们的数据访问代码能够与 SQL Server 数据库架构集成。这些测试执行的代码会跨越多个进程（.NET AppDomain，通过网络栈，到达 SQL Server 进程），以验证功能。这些测试很重要，但它们的运行速度比单元测试慢若干个数量级。随着应用程序的增长，单元测试与集成测试的比例预期约为 10:1。

*   **私有构建成功**：完成这些步骤后，会执行一次私有构建。开发人员工作站上无需执行其他操作即可运行。

*   **静态代码分析**：无论是 FxCop 系列分析器、Ndepend 或 SonarQube 等产品，还是 JavaScript 代码检查工具，CI 构建都应在其验证列表中包含静态代码分析。它们易于运行，并能发现自动化测试无法发现的错误。Capers Jones 在其研究中将其列为三大缺陷检测方法之一。^(²⁷)

*   **发布测试结果**：此时，CI 构建已成功，需要输出构建产物。每种应用程序类型都有一个流程，以适合打包的方式输出产物，这是下一步。

*   **打包**：在 .NET 中，这是将每个可部署的应用程序组件进行压缩，并打包成带有名称和版本号的 NuGet 包的操作，例如，UI（ASP.NET 网站）、数据库（SQL Server 架构迁移资源）、`BatchJob`（Windows 服务、Azure 函数等）和验收测试（可在 DevOps 流水线后续阶段运行的可部署测试）。这些 NuGet 包将被推送到 Azure Artifacts。虽然也可以使用 zip 文件，但 NuGet 是 .NET 的标准包格式。

*   **发布**：将打包好的 NuGet 文件推送到 Azure Artifacts，以便通过 NuGet 源使用它们。

*   **CI 构建成功**：持续集成构建现已完成，并且可以报告成功。

你的私有构建和 CI 构建的实现可能与本书中的示例有所不同，但请注意，务必以适合你应用程序的方式包含上述每个步骤。既然你已经了解了构建的结构，接下来我们来介绍如何在 .NET 环境中配置和运行它们。

## 使用 .NET Core 和 Azure Pipelines 进行构建

Azure Pipelines 正被广泛采用，因为它能够轻松地与任何地方的软件应用程序兼容并搭建自动化的持续交付流水线。无论是 GitHub、Azure Repos，还是你自己的 Git 仓库，Azure Pipelines 都可以提供构建和部署流水线。根据 2010 年出版的《持续交付：通过构建、测试和部署自动化实现可靠的软件发布》一书的描述^(²⁸)，持续交付包含四个阶段。这些阶段是：

*   提交

*   自动化验收测试

*   手动验证

*   发布

提交阶段包括私有构建和持续集成构建。自动化验收测试阶段包括你的 TDD 环境以及代表验收测试的测试套件。UAT 环境，或你选择的任何名称，代表适合进行手动验证的已部署环境。然后，最后的发布阶段进入生产环境，你的市场会在此为你创造的价值提供反馈。让我们来看看私有构建和 Azure Pipelines 的配置，以及如何启用持续交付的提交阶段。

### 启用持续交付的提交阶段

在配置 Azure Pipelines 之前，你必须先拥有你的私有构建。在没有这个基础的情况下尝试创建 CI 构建，只会浪费时间并导致后续返工。在本章附带的源代码中，你将找到一个名为 `./build.ps1` 的 PowerShell 构建脚本。该文件的完整列表在章末。你可以随意将其用作自己 .NET Core 应用程序的构建脚本。它包含了前面叙述的所有必要步骤，并将成为你 CI 构建的良好开端。此构建脚本包含还原、编译、创建本地数据库和运行测试的步骤。你第一次克隆仓库时，会看到相当多的 NuGet 还原活动，后续构建中不会看到，因为这些包已被缓存。图 6-4 显示了 `dotnet.exe restore` 的输出，你只会在点击 `click_to_build.bat` 后第一次看到。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig4_HTML.png](img/488730_1_En_6_Fig4_HTML.png)

**图 6-4**

私有构建首次运行时，你会看到比正常情况下更多的来自“还原”步骤的输出

`Click_to_build.bat` 是一个简单的辅助文件，通过添加 `& pause` 命令，使得从 Windows 资源管理器使用键盘或鼠标调用时，命令窗口保持打开状态，从而让运行私有构建变得简单方便。在正常的开发过程中，你会反复运行私有构建，以确保所做的每个更改都是坚实、稳定的进步。你将要使用本地 SQL Server 实例，构建脚本会在每次运行时销毁并重新创建你的本地数据库。单元测试将针对你的代码运行。组件级集成测试将确保数据库架构和 ORM 配置协同工作，以持久化和实例化领域模型中的对象。图 6-5 显示了启用“安静”详细级别的完整构建脚本执行情况。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig5_HTML.jpg](img/488730_1_En_6_Fig5_HTML.jpg)

**图 6-5**

私有构建的输出可以容纳在一个屏幕内，运行时间不到 1 分钟

这是一个简单的私有构建脚本，但无论你在解决方案中添加多少代码，或在这些测试套件中添加多少测试，它都能随之扩展。实际上，即使你不断向 SQL Server 数据库添加表格，此构建脚本也无需更改。过去 13 年间，这个构建脚本模式已在多个团队、数百个客户端以及从 CruiseControl.NET 到 Jenkins、Bamboo、TeamCity、VSTS 再到 Azure Pipelines 的构建服务器迁移历程中得到了充分测试。虽然某些部分可能会略有变化，但请使用这个构建脚本作为你自己构建脚本的模型。其结构是久经考验的。

现在你已经有了基础的构建脚本，就可以开始创建你的 Azure Pipeline CI 构建了。作为概述，图 6-6 展示了你将使用的步骤，包括将你的候选发布包推送到 Azure Artifacts。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig6_HTML.jpg](img/488730_1_En_6_Fig6_HTML.jpg)

**图 6-6**

当你从私有构建脚本这个基础开始，Azure Pipelines 的构建配置会非常简单

许多默认设置适用于 CI 构建，无需自定义。我们来仔细看看其中重要的部分。首先，你需要选择代理池。我选择了 Visual Studio 2019 的托管代理。为了便于说明，这里使用的是构建设计器而非 YAML 选项。Azure 管道中的所有构建和发布定义正在被转换为 YAML 格式。在撰写本文时，YAML 工具、编辑器和市场集成尚未部署。因此，设计器提供了完整的编辑体验。预计 YAML 体验将很快得到增强。待其完全成熟后，你将能够把 CI 构建配置保存为 YAML 文件，并直接存放在 Git 仓库中你的应用程序旁。你应该这样做，因为任何未与代码一起进行版本管理的逻辑都可能破坏管道——鉴于只存在一个版本的构建配置，它本质上与分支不兼容。

继续探讨 CI 构建配置，你需要设置环境来执行 PowerShell 构建脚本，该脚本包含与我们私有构建共享的步骤。这意味着我需要一个 SQL Server 数据库。鉴于托管构建代理上没有安装 SQL Server，我需要另寻他法。你可以使用 ARM 脚本在你的 Azure 订阅中预配一个数据库，以便你的集成测试拥有用于测试数据访问层的基础设施。相关的 ARM 脚本是示例应用程序的一部分。创建好可供集成测试使用的数据库后，你需要确保编译步骤正确处理版本控制。毕竟，此构建的目的是生成一个候选发布版本。候选发布版本必须正确进行版本控制和打包，然后在投产前通过一系列严格的验证。当你调用 PowerShell 构建脚本时，使用以下参数来执行命令：

```
./build.ps1 ; CIBuild
```

尽管上述命令只有一个显式参数，但所有构建变量均可作为环境变量供任何脚本使用。图 6-7 展示了为此构建配置的变量。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig7_HTML.jpg](img/488730_1_En_6_Fig7_HTML.jpg)

**图 6-7** 构建变量可作为环境变量供构建步骤使用

定义变量时，利用其他变量来构建恰当的值。你会发现，一旦创建了几个 CI 构建配置和变量集，这些模式在不同的应用程序之间具有很强的可移植性。务必使变量值多样化，以便多个构建能够并行运行。接下来你将看到如何配置构建以支持特性分支上的并行构建。另一个非常重要的配置是构建编号，它为我们的构建提供版本信息。在本章末尾展示的构建脚本中，我们有一些 PowerShell 变量从 CI 构建配置中拉取变量值。构建配置和版本信息在此处被捕获：

```
$projectConfig = $env:BuildConfiguration
$version = $env:Version
```

通过这种方式，你可以调用`dotnet.exe`，以便每个 DLL 都能被正确标记。参见编译解决方案时使用的命令行参数：

```
Function Compile{
exec {
& dotnet build $syource_dir\$projectName.sln
-nologo --no-restore -v $verbosity
-maxcpucount --configuration $projectConfig
--no-incremental /p:Version=$version
/p:Authors="Clear Measure"
/p:Product="Onion DevOps Architecture"
}
}
```

该构建脚本还会运行测试，并输出`*.trx`文件，以便 Azure 管道能够随着时间的推移，在测试重复运行时显示和追踪测试结果：

```
Function UnitTests{
Push-Location -Path $unitTestProjectPath
try {
exec {
& dotnet test -nologo -v $verbosity --logger:trx
--results-directory $test_dir --no-build
--no-restore --configuration $projectConfig
}
}
finally {
Pop-Location
}
}
```

我们使用 NUnit 作为此应用程序的自动化测试框架。请注意，我们在构建命令时很少硬编码具体值。这是为了使我们的构建脚本更易于维护。同时，由于差异仅存在于文件顶部的属性中，该脚本也可以在团队和其他应用程序之间实现一定程度的标准化。请特别注意参数`--no-restore`和`--no-build`。默认情况下，任何对`dotnet.exe`的调用都会重新编译你的代码并执行 NuGet 包还原。你应避免这样做，因为这会浪费宝贵时间，并在测试前创建新的程序集。

构建脚本完成后，我们可以运行静态分析工具，然后将应用程序及其各个组件作为`*.nupkg`文件推送到 Azure 制品库。这些文件本质上是`*.zip`文件，但存在一些特定差异。

除了构建步骤的配置外，还有一些其他选项需要从默认设置进行更改。第一个是构建编号。默认情况下，版本编号中嵌入了日期。这当然可以作为默认设置，但若要使用 SemVer²⁹（语义化版本控制）模式（`https://semver.org/`），则必须将“构建编号格式”更改为以下内容：

```
1.0.$(Rev:r).0
```

此外，当你启用持续集成时，系统会询问应监视哪些分支。默认是主分支，但你需要将其更改为所有分支。当你创建分支以开发待办项或用户故事时，你希望该分支上的提交也能触发管道。一次成功的构建、部署以及全套自动化测试将让你有信心发起拉取请求。此设置不太直观且容易忽略。当你点击“分支规范”时，需要输入一个星号（`*`）并按回车键。图 6-8 展示了应有的效果。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig8_HTML.jpg](img/488730_1_En_6_Fig8_HTML.jpg)

**图 6-8** 配置持续集成构建，使其在每次提交到所有分支时触发

一旦你的 CI 构建启动并运行，请将图 6-9 中所示的“构建历史记录”小组件添加到你的项目仪表板。

![../images/488730_1_En_6_Chapter/488730_1_En_6_Fig9_HTML.jpg](img/488730_1_En_6_Fig9_HTML.jpg)

**图 6-9** 在仪表板上查看构建情况可以提醒你注意构建时间的增长

请注意，构建时间超过 4 分钟。这只是一个简单的应用程序，但你的构建时间已经达到了 4 分 38 秒。然而，你的私有构建在本地运行大约只需 1 分钟。这是因为托管构建代理的架构所致。一旦构建稳定下来，你就需要开始进行调优。你可以进行的首项性能优化之一是附加自己的构建代理，这样你就能控制处理能力以及构建环境所需的缓存级别。虽然托管构建代理未来肯定会改进，但为了实现快速迭代所需的短周期时间，你必须使用私有构建代理。在撰写本文时，使用托管代理所产生的 3 分钟开销并不适合团队追求短周期的需求。

在撰写本文时，微软内部团队为了在复杂项目中获得所需的性能和控制力，使用私有构建代理。使用托管代理来稳定新的构建配置。然后进行测量和调优，以决定是否需要预配自己的私有代理。

## 总结

在本章中，你已经学习了如何构建你的代码。你了解了构建的结构、类型以及如何设置每一项。你看到了构建在特性分支和主分支上的流程，以及步骤之间的差异。你还学习了如何在 Azure Pipelines 上为 .NET Core 解决方案实现构建，如代码清单 6-1 所示。

```
. .\BuildFunctions.ps1
$startTime =
$projectName = "OnionDevOpsArchitecture"
$base_dir = resolve-path .\
$source_dir = "$base_dir\src"
$unitTestProjectPath = "$source_dir\UnitTests"
$integrationTestProjectPath = "$source_dir\IntegrationTests"
$acceptanceTestProjectPath = "$source_dir\AcceptanceTests"
$uiProjectPath = "$source_dir\UI"
$jobProjectPath = "$source_dir\Job"
$databaseProjectPath = "$source_dir\Database"
$projectConfig = $env:BuildConfiguration
$framework = "netcoreapp2.2"
$version = $env:Version
$verbosity = "m"
$build_dir = "$base_dir\build"
$test_dir = "$build_dir\test"
$aliaSql = "$source_dir\Database\scripts\AliaSql.exe"
$databaseAction = $env:DatabaseAction
if ([string]::IsNullOrEmpty($databaseAction)) { $databaseAction = "Rebuild"}
$databaseName = $env:DatabaseName
if ([string]::IsNullOrEmpty($databaseName)) { $databaseName = $projectName}
$databaseServer = $env:DatabaseServer
if ([string]::IsNullOrEmpty($databaseServer)) { $databaseServer = "localhost\SQL2017"}
$databaseScripts = "$source_dir\Database\scripts"
if ([string]::IsNullOrEmpty($version)) { $version = "9.9.9"}
if ([string]::IsNullOrEmpty($projectConfig)) {$projectConfig = "Release"}
Function Init {
rd $build_dir -recurse -force  -ErrorAction Ignore
md $build_dir > $null
exec {
& dotnet clean $source_dir\$projectName.sln -nologo -v $verbosity
}
exec {
& dotnet restore $source_dir\$projectName.sln -nologo --interactive
-v $verbosity
}
Write-Host $projectConfig
Write-Host $version
}
Function Compile{
exec {
& dotnet build $source_dir\$projectName.sln -nologo --no-restore
-v $verbosity -maxcpucount --configuration $projectConfig
--no-incremental /p:Version=$version
/p:Authors="Clear Measure" /p:Product="Onion DevOps Architecture"
}
}
Function UnitTests{
Push-Location -Path $unitTestProjectPath
try {
exec {
& dotnet test -nologo -v $verbosity --logger:trx `
--results-directory $test_dir --no-build `
--no-restore --configuration $projectConfig `
--collect:"Code Coverage"
}
}
finally {
Pop-Location
}
}
Function IntegrationTest{
Push-Location -Path $integrationTestProjectPath
try {
exec {
& dotnet test -nologo -v $verbosity --logger:trx `
--results-directory $test_dir --no-build `
--no-restore --configuration $projectConfig `
--collect:"Code Coverage"
}
}
finally {
Pop-Location
}
}
Function MigrateDatabaseLocal {
exec{
& $aliaSql $databaseAction $databaseServer $databaseName
$databaseScripts
}
}
Function MigrateDatabaseRemote{
$appConfig = "$integrationTestProjectPath\app.config"
$injectedConnectionString = "Server=tcp:$databaseServer,1433;Initial
Catalog=$databaseName;Persist Security Info=False;
User ID=$env:DatabaseUser;Password=$env:DatabasePassword;
MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;
Connection Timeout=30;"
write-host "Using connection string: $injectedConnectionString"
if ( Test-Path "$appConfig" ) {
poke-xml $appConfig "//add[@key='ConnectionString']/@value"
$injectedConnectionString
}
exec {
& $aliaSql $databaseAction $databaseServer $databaseName $databaseScripts
$env:DatabaseUser $env:DatabasePassword
}
}
Function Pack{
Write-Output "Packaging nuget packages"
exec{
& dotnet publish $uiProjectPath -nologo --no-restore --no-build -v $verbosity
--configuration $projectConfig
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.UI" --version $version
--basePath $uiProjectPath\bin\$projectConfig\$framework\publish
--outFolder $build_dir --overwrite
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.Database"
--version $version --basePath $databaseProjectPath --outFolder $build_dir
--overwrite
}
exec{
& dotnet publish $jobProjectPath -nologo --no-restore --no-build -v $verbosity
--configuration $projectConfig
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.Job" --version $version
--basePath $jobProjectPath\bin\$projectConfig\$framework\publish
--outFolder $build_dir --overwrite
}
exec{
& dotnet publish $acceptanceTestProjectPath -nologo --no-restore --no-build
-v $verbosity --configuration $projectConfig
}
exec{
& .\tools\octopack\Octo.exe pack --id "$projectName.AcceptanceTests"
--version $version
--basePath $acceptanceTestProjectPath\bin\$projectConfig\$framework\publish
--outFolder $build_dir --overwrite
}
}
Function PrivateBuild{
$sw = [Diagnostics.Stopwatch]::StartNew()
Init
Compile
UnitTests
MigrateDatabaseLocal
IntegrationTest
$sw.Stop()
write-host "Build time: " $sw.Elapsed.ToString()
}
Function CIBuild{
Init
MigrateDatabaseRemote
Compile
UnitTests
IntegrationTest
Pack
}
```

代码清单 6-1.
`./build.ps1`