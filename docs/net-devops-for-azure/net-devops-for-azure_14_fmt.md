# 9. 部署发布版本

也许你跳过了前面的章节，直接来到了本章。这没关系，但其他主题是有意放在本章之前的。的确，在我们将实际代码部署到某个环境之前，没有人能够使用它们。然而，部署管道正是所有先前技术得以发挥其剔除缺陷价值的地方，从而确保这些缺陷不会传递给我们的用户。在本章中，你将学习设计部署管道的模型、需要在其中配置的环境类型，以及在部署期间所需的活动类型。

## 设计你的部署管道

为了确定部署管道的合理结构，你需要决定配置多少个环境以及它们之间的差异。在深入探讨这个话题之前，我们先来思考一些指导这些决策的原则：

- **构建一次，部署多次**

  无论你有多少个环境，你都将部署同一个发布候选版本（该版本由一次持续集成构建生成），并且每个环境类型至少部署一次。一旦某个版本进入部署活动，**切勿**从源码重新构建或重新编译。如果任何地方出现问题，请视该发布候选版本为失效，修正问题，然后使用另一个不同版本的发布候选版本继续推进。

- **切勿在生产环境中首次执行任何操作**

  设计部署管道时，应确保部署中所需的每一项独特操作，在正式执行于生产环境之前，都至少在**一个**预生产环境中执行过。例如，如果你的生产环境运行在一个包含多台批处理作业服务器和一个大型 SQL Server 集群的 Web 场上，那么在所有预生产环境中都采用单服务器配置就不够审慎。此外，在持续集成构建打包发布候选版本之后，不应再创建或修改任何最终要发往生产环境的文件。生产部署所需的一切内容，都应在持续集成构建结束时放入发布候选包中。如果发现缺少某些内容，请停止流水线，将缺失部分添加到代码库中，然后让 CI 构建重新打包一个包含所有必要内容的发布候选版本。

- **将管道能力左移**

  在部署应用程序组件以及配置设置和数据时，应将逻辑推送到存储在应用程序 Git 仓库中的脚本文件中。虽然 CI 构建配置和部署步骤允许运行存储在任意位置的脚本，但这样做会引入全局性和临时性的依赖。请确保尽可能多的命令、脚本和逻辑都来源于 Git 仓库以及构成当前部署的发布候选版本的包。

### 确定环境

在我们的行业中，服务器环境有许多术语。每个人都有生产环境。此外，还会用到以下术语：

- 本地环境

- 沙盒环境

- 开发环境

- 集成环境

- 测试环境

- 用户环境

- UAT

- QA

- QC

- 验收环境

- 预发环境

虽然没有统一标准，但上云之前普遍公认的环境有：开发、测试、预发和生产。随着易于创建和修改的环境的出现，任何关于标准化环境名称和阶段的概念都已被削弱。我们将尝试避开这种混淆，转而讨论各种环境的目的。

在 DevOps 环境中，团队部署的环境数量永远不会少于三个。请参见图 9-1 中的表格。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig1_HTML.jpg](img/488730_1_En_9_Fig1_HTML.jpg)

图 9-1

DevOps 管道中的三种不同类型的环境

此表显示了在设计部署管道时所需的三种环境类型。你可以根据自己的需要为每种类型配置任意数量的环境，但每种类型至少有一个，且不能少于一个。每个人都理解生产环境，它服务于那些从使用你的软件中获取价值的人。生产环境之前的下一类环境用于各种类型的手动测试。我们称之为 `UAT`，因为它更侧重于用户而非工程团队。最后，我们还有一类仅用于各类自动化验证的环境。为了消除与过去使用的其他环境名称的歧义，我们称之为 `TDD` 环境，即测试驱动开发（test-driven development）的简称。在 `TDD` 环境中，不允许任何人手动操作。如果有人试图使用此环境，他们会发现该环境正在以极快的速度被创建和销毁，以至于无法进行任何有价值的操作。

让我们来看一些例子，了解在决定每种类型应选择多少个环境时可以参考的实践。

#### 生产环境

在生产环境方面，你可以选择为每个客户配置一个专用的生产环境，或者让所有客户共享一个生产环境。

#### UAT 环境

如果你的组织规模较小，可以只设置一个手动验证环境。或者，你也可以为不同的用户或利益相关者群体提供多个此类专用环境，以便他们可以根据自己的节奏来验收准备好发布的候选版本。你还可以决定为针对特别大型数据集的探索性测试再配置一个此类环境——用于验证即使数据库非常大，系统是否仍能提供流畅的用户体验。

#### TDD 环境

此类环境适用于完全自动化的构建与销毁。每一次成功的构建都应该触发一次对此类环境的部署。由于同一时间可能有许多功能分支在并行开发，你的 CI 构建应配置为可并行化——即同时进行多个构建，每个活跃分支对应一个构建。并且，由于每次构建都会触发对此类环境的部署，因此你可以同时拥有多个此环境的实例。例如，如果你和一位同事同时将更改提交到各自的功能分支，那么你希望针对你的分支的构建、打包和部署到你的 `TDD` 环境能快速完成，而无需等待同事。你可以通过将环境命名参数化（依据构建或分支）来实现这一点，并为你的构建创建一个专用的 `TDD` 环境实例。然后，执行验收测试（通过或失败），最后销毁该环境。

### 将验证步骤分配给环境

您可以自行决定在 DevOps 流水线中配置多少个实际环境。您的环境数量永远不会少于三个，但根据您选择的每种类型的数量，可能会更多。同样，由您来选择哪些环境串联、哪些环境并联。例如，如果两个利益相关者组各自需要一个专用的 UAT（手动验证）环境，您可以决定让它们同时接收新的候选发布版本，并并行进行验证。在这个例子中，您需要配置两个环境（或者永久保留该环境），并同时部署到每个环境。从流程角度来看，您会等待每个组都完成对候选发布版本的验证后，再部署到生产环境。以下是一种思考方式，说明哪些类型的活动可能适合在每种环境类型中执行。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig2_HTML.jpg](img/488730_1_En_9_Fig2_HTML.jpg)

图 9-2

每种环境类型都为不同的部署和验证步骤而构建

图 9-2 中的表格说明了适合每种环境类型的部署和验证步骤。当我们从自动化验证（TDD）转向手动验证（UAT），再转向生产环境时，我们执行的步骤会越来越少。环境递进的设计旨在尽可能预先加载更多验证检查，以便发现问题。“左移”^(⁴⁵) 是一个在 DevOps 社区日益流行的价值主张。左移思维的目的在于设计一个流程，使其能尽可能早地发现更多缺陷。随着流程的推进，软件产品会通过预防和消除方法变得更少缺陷。在前面的表格中，TDD 环境包含一系列活动，从从头创建环境，到从零构建数据库，再到运行完整的验收测试套件。UAT 环境则提供一些按需选项，用于重新创建环境或重新加载测试数据，但我们始终需要部署新版本的应用并迁移数据库。这一点再怎么强调也不为过。手动验证环境应该始终完全自动化地部署。这包括数据库、数据存储以及所有应用组件。这是为无人值守的生产部署进行的练习。我们不希望在生产环境中进行任何首次操作。我们也不希望生产部署过程中包含任何手动步骤。

### 跨环境部署数据变更

让我们面对现实吧。数据库在 DevOps 中面临着一些独特的挑战。应用组件是无状态的，可以轻易地销毁和重建。而存储组件必须将数据保存多年。当我们讨论“数据库”时，同样的思维和原则将适用于所有数据存储，无论是关系型数据库引擎、blob、表、json 集合，还是网络共享上的文件目录。这些数据必须通过许多次的应用组件部署得到保护和保存。数据的模式，或者说组织数据的结构，必须在保证数据库完整性的同时持续升级和修改。在本书的前面部分，我们详细介绍了数据库迁移工具的过程。在部署期间，您必须考虑不同环境类型的数据需求。为了深入探讨这个主题，让我们回顾一下在 DevOps 环境中需要管理的不同类型的数据，如图 9-3 所示。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig3_HTML.jpg](img/488730_1_En_9_Fig3_HTML.jpg)

图 9-3

四种独特的数据类型各自以不同的方式进行管理

在一个软件系统中，我们可以将所有数据及其相关问题细分为四种不同的类型。这些类型在我们的 DevOps 流水线中以不同的方式管理。让我们来逐一回顾：

*   **模式**

模式，即数据的结构，由软件系统拥有，并且在所有环境中都应该完全相同。这包括 SQL Server 存储过程、视图、索引、函数等。模式应该与应用程序代码一起进行版本控制并存储。

*   **模式数据**

这类数据在架构上是模式的一部分，并且应该在各个环境中保持一致。例如，标准列表就属于此类。这些列表可以填充应用程序中的下拉框。常见的称呼前缀（先生、女士等）就是一个很好的例子。这些数据在开发阶段定义。模式数据应随模式变更一起创建和部署，并连同应用程序代码一起存储在版本控制系统中。

*   **配置数据**

配置数据属于环境本身。它不应与应用程序代码一起存储，因为它在不同环境之间可能存在差异。其中一些数据可能具有敏感性，例如密码、令牌和凭证。部分配置数据可能存在于 XML 或 JSON 配置文件中。其他配置数据可能存储在数据库表中。存储位置并不会改变数据的性质，也不会改变其随环境变化的事实。因此，它应该在部署应用程序和数据库时部署到该环境。自动部署流程应处理获取针对该环境的配置数据并正确部署的过程，无论是将字符串写入 XML 文件，还是将记录插入 `SQL Server` 数据库表。

*   **管理数据**

管理数据由支持该环境的组织所拥有。一个常见的例子是顶级用户账户或客户头记录。在许多应用程序中，如果没有一个用户账户记录存在，软件就无法执行任何操作。至少，可能需要存在一个全局管理员记录来启用各项功能。管理数据可能因环境而异，但并非必须如此。由于它由支持环境的组织决定，可能两个环境间相同，而另一个环境不同。这类数据应该自动部署到环境中，并且不应与应用程序代码一起存储，因为它很可能包含凭证。

*   **用户数据**

用户数据属于创建该数据的用户。它在不同环境之间是不同的。这是您最熟悉的数据类型。随着用户使用系统，它会不断增长、不断变化。它应该跨部署得到保留。所有自动化数据库迁移流程和工具都旨在保护用户数据的完整性。

在上图中，将处理数据的方式分为生产环境和预生产环境。我们两个预生产环境（`TDD`、`UAT`）中的用户数据并非最终用户或客户数据集。在 `UAT` 中，用户数据集是由利益相关者组构建或精心整理的（或者可能是从已清除敏感信息的生产备份转换而来）。该数据集可以根据需要从其来源重新加载。在我们的 `TDD` 环境中，用户数据可能为空。因为每个自动化验收测试将负责设置运行测试所需的记录，所以可能完全不需要部署用户数据。这完全没问题。验收测试运行后，数据库将包含相当多的用户数据，因为执行的每个测试场景和应用程序事务都会创建用户数据。

## 选择你的运行时架构

对于任何包含多个逻辑组件的应用程序，都会有几种可行的运行时架构。在 4+1 架构中，物理层旨在描述应用程序在硬件上运行的结构。因此，如果我们已决定使用微软的硬件，在 `Azure` 的某个特定区域运行，我们仍然需要决定并指定使用哪些 `Azure` 服务来运行应用程序的每个组件。请参考图 9-4 中的逻辑架构。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig4_HTML.jpg](img/488730_1_En_9_Fig4_HTML.jpg)

*图 9-4：我们应用程序的逻辑架构*

从最高层面来看，我们的应用程序包含三个逻辑组件，以及一个验收测试套件，该套件必须进行某种部署，以便在 `TDD` 环境中针对应用程序执行。对于这个应用程序，我们在设计合适的运行环境时拥有大量选择，如图 9-5 所示。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig5_HTML.jpg](img/488730_1_En_9_Fig5_HTML.jpg)

*图 9-5：每个应用程序都可以部署在一系列环境类型上*

考虑一下这里的选择范围。我们可以选择任意数量的方案来部署应用程序。左侧的选项赋予我们更多的控制权，但也带来了更多的责任和维护工作。右侧的选项则限制了我们可控制的计算资源范围，但同时也减轻了我们的责任和维护负担。由于我们控制的计算环境更少，需要承担的维护工作也更少。随着选项向右移动，应用程序可用的 API 和资源也越少。例如，如果你的 Web 应用程序使用自定义字体来渲染屏幕，它将与 `Azure App Services` 不兼容，因为后者无法在底层服务器上安装字体。但如果你的应用程序仅使用该环境中可用的 API，那么这将是运行 Web 应用程序和离线作业最省心的方式。

我们已经确定不会将物理服务器安装到自有数据中心的机柜中，但那种方案同样可以很好地运行我们的应用程序。我们可以与区域托管公司签约，让他们为我们配置一些虚拟服务器。同时，我们也可以在 `Azure` 中配置一些虚拟机。我们很可能会配置几个 Web 服务器，一个或多个服务器来运行离线作业，然后还需要一个 `SQL Server` 集群用于数据库。在执行验收测试套件时，我们通常可以使用任何服务器作为其运行主机。

如果我们不想管理服务器操作系统，可以在 `Azure` 中选择容器或 `PaaS`（平台即服务）。Windows 容器在不断成熟，但仍存在一些挑战。Linux 容器则更为成熟，如果你要针对 Linux 运行 `.NET Core` 应用程序，这是一个可行的选择。比容器更进一步的是 `PaaS` 服务，例如 `Azure App Services`。这些服务可以托管 Web 应用程序、离线作业以及容器镜像。如果 `Azure` 云具有人格化特征，`Azure App Services` 可能会说：“别问太多问题。只要把你的代码给我，我来帮你运行。” 行业无疑正在从该光谱的左侧转向右侧。你和你的团队能走多远、走多快，完全取决于你们自己以及你们当前正在运营的软件。针对本书，我们将部署到如图 9-6 所示的运行时架构。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig6_HTML.jpg](img/488730_1_En_9_Fig6_HTML.jpg)

*图 9-6：已为我们的应用指定了物理架构*

对于本书的示例应用程序，我们为 `ASP.NET` UI（一个 Web 应用程序）选择了 `Azure App Services`。该离线作业将作为 `Azure Function` 进行部署，并托管在 `App Services` 中。`SQL Server` 数据库将在 Azure 的 `SQL database` 服务中运行。验收测试将部署到 `Azure Pipelines` 提供的托管代理上，测试可以从此处执行。

## 在 Azure Pipelines 中实施部署

既然我们已经决定了应用程序的环境及物理（或运行时）架构，下一步就是扩展我们的持续集成构建管道，并在三个环境中配置部署。一旦配置正确，整体概览将如图 9-7 所示。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig7_HTML.jpg](img/488730_1_En_9_Fig7_HTML.jpg)

图 9-7

我们的发布配置包含三个环境，并由 CI 构建触发

我们看到管道发布配置包含四个关键部分。让我们逐一了解：

-   **构件**

发布需要知道可以使用的构件有哪些。工具中提供了多个选项，但在此处你需要指定代表应用程序 CI 构建的构建配置。你将配置发布，使其在构建成功后自动开始。

-   **TDD 阶段**

发布可以包含多个按顺序、并行或两者结合的阶段。这是你将拥有的所有应用程序中最小、最短的管道。`TDD` 阶段对应的是完全自动化的 `TDD` 环境，在这里运行自动化的全系统验收测试。

-   **UAT 阶段**

`UAT` 阶段代表将应用程序部署到 `UAT` 环境。

-   **生产阶段**

生产阶段代表将应用程序部署到生产环境。

接下来，我们将逐步介绍需要配置的各个界面。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig8_HTML.jpg](img/488730_1_En_9_Fig8_HTML.jpg)

图 9-8

指定将触发发布的 CI 构建

图 9-8 包含了将 CI 构建与自动触发的发布相连接所需的设置。使用“最新”默认版本，以便你的发布配置能与任何活跃分支的任何构建协同工作。这样，你可以维护单一的 CI 构建配置和单一的发布配置。

构建构件的属性页包含两个重要设置。第一个是启用每次有新构建可用时创建发布。第二个重要设置是构建分支筛选器。虽然这看起来像下拉菜单，但请将鼠标光标置于其中并输入星号（`*`）。这将确保来自所有分支的构建都能触发发布。你需要在管道部署到 `TDD` 环境并运行验收测试时使用此功能。每个阶段/环境也包含分支筛选器，以便你可以排除基于分支的候选发布版本，使其不再沿着管道向下推进，如图 9-9 所示。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig9_HTML.jpg](img/488730_1_En_9_Fig9_HTML.jpg)

图 9-9

启用持续部署以自动触发发布

对于 `TDD` 环境，保留所有设置的默认值，并确保此环境在发布后自动触发，如图 9-10 所示。这是你唯一需要的设置。`Azure Pipelines` 在多个位置设有筛选器和不同的逻辑点，因此除非你有理由更改，否则请保留默认设置。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig10_HTML.jpg](img/488730_1_En_9_Fig10_HTML.jpg)

图 9-10

`TDD` 环境的预部署条件

当你配置 TDD 环境时，如图 9-11 所示，你将有三个部分，因为我们的应用程序包含三个打包的组件：网站、离线作业和 SQL 数据库。这部分会检索所安装应用程序组件的 NuGet 包。它会正确提取并安装该组件，然后继续处理下一个组件。最后，你执行健康检查，调用相应的 URL 或 API，以便应用程序运行内置例程，检查所有组件是否已启动并处于在线状态。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig11_HTML.jpg](img/488730_1_En_9_Fig11_HTML.jpg)

图 9-11 TDD 环境部署过程

每个阶段（可视为环境）都可以配置多个“作业”。第二个配置的作业完全是关于运行某种类型的自动化验证。我们的应用程序有一个全系统验收测试套件，它使用 Selenium 驱动 Web 浏览器，如图 9-12 所示。测试在 NUnit 运行时内运行，并通过 VsTest 适配器执行。由于我们的测试被打包在 NuGet 包中，并带有与应用程序其余部分相同的版本号，我们使用相同的方法检索正确的测试套件以执行。测试运行后，无论通过还是失败，我们都会运行一个 Azure Resource Manager 部署，销毁在 DevOps 管道此阶段创建的包含 TDD 环境的资源组。最后一步非常重要，因为每天每个开发人员都会执行多次构建和发布周期。如果不删除已创建的 Azure 资源，你将产生 Azure 费用；此外，你很可能会达到 Azure 订阅限制，这将导致部署失败并出现错误，需要花费时间来调试。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig12_HTML.jpg](img/488730_1_En_9_Fig12_HTML.jpg)

图 9-12 TDD 环境的第二个主要任务是运行验收测试

### 使用 ARM 创建 TDD 环境

本书附带的示例应用程序包含 ARM（Azure Resource Manager）模板，这些模板将创建适合部署的环境。TDD 环境不需要像生产环境那样进行规模扩展。因此，通常可以通过参数化所选资源的层级来配置一个缩减规模的环境，从而正常工作。例如，在我们的 TDD 环境中，我们使用免费层创建一个 App Service 资源。我们可以反复这样做，运行验收测试，并验证新的候选发布版本是否继续正常运行。但我们需要在完成使用后注意销毁该环境。如果我们未能做到这一点，由于我们使用的是免费层，不会产生费用。但 Azure 对任何时间点可激活的免费层资源数量有限制。这些限制不保证不变，且随时可能更改。不用说，如果你不断创建新环境而不销毁它们，无论限制水平如何，你都会遇到限制。然后你的管道将开始失败，错误消息可能也无法让你快速找到根本原因。最佳经验法则是自己清理。对于 TDD 环境，这意味着在运行了适当的测试套件之后，在部署过程结束时销毁环境。

虽然本章无法突出显示发布配置步骤中的每个设置，但本书的数字资源包含了构建和发布配置的完整导出。此外，你可以参考 Azure DevOps Services 公共项目：[`https://dev.azure.com/clearmeasurelabs/Onion-DevOps-Architecture`](https://dev.azure.com/clearmeasurelabs/Onion-DevOps-Architecture)。

### 部署应用程序组件

在继续之前，让我们详细了解一下从 Azure Artifacts 中检索应用程序组件并部署它的过程。在本节中，我们将选择大多数应用程序中最复杂的组件，即 SQL 数据库。为了部署该数据库，我们需要拥有所有必需的资源，并且需要在 TDD 环境中创建数据库本身。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig13_HTML.jpg](img/488730_1_En_9_Fig13_HTML.jpg)

图 9-13 构成 SQL 数据库配置和部署的四个步骤

图 9-13 中的四个步骤负责按需配置 SQL 数据库和创建架构。以下是完整的 YAML 列表。

在撰写本文时，YAML 配置可用于构建，但不适用于发布配置。

```yaml
steps:
- task: DownloadPackage@0
displayName: '获取数据库包'
inputs:
feed: ''
definition: ''
version: '$(Build.BuildNumber)'
downloadPath: '$(System.ArtifactsDirectory)/packages
/Database-$(Build.BuildNumber)'
variables:
ResourceGroupName:
'$(System.TeamProject)-$(Release.EnvironmentName)-$(Release.ReleaseId)'
DatabaseUser: 'dbuser'
DatabaseName:
'db-$(Release.EnvironmentName)-$(Build.BuildNumber)-$(Release.ReleaseId)'
DatabaseEdition: 'Basic'
DatabasePerformanceLevel: 'Basic'
- task: AzureResourceGroupDeployment@2
displayName: '在 $(ResourceGroupName) 上创建测试数据库'
inputs:
azureSubscription: ''
resourceGroupName: '$(ResourceGroupName)'
location: '美国中南部'
csmFile: '$(System.ArtifactsDirectory)/packages
/Database-$(Build.BuildNumber)/DatabaseARM.json'
overrideParameters: '-databaseLogin $(DatabaseUser)
-databaseLoginPassword $(DatabasePassword) -skuCapacity 1
-databaseName $(DatabaseName) -collation SQL_Latin1_General_CP1_CI_AS
-edition $(DatabaseEdition) -maxSizeBytes 1073741824
-requestedServiceObjectiveName $(DatabasePerformanceLevel)'
variables:
ResourceGroupName:
'$(System.TeamProject)-$(Release.EnvironmentName)-$(Release.ReleaseId)'
- task: AzurePowerShell@3
displayName: '捕获已创建数据库的变量'
inputs:
azureSubscription: ''
ScriptType: InlineScript
Inline: |
$azureRmResourceGroupDeployment = Get-AzureRmResourceGroupDeployment
-ResourceGroupName "$(ResourceGroupName)" | Sort-Object Timestamp
-Descending | Select-Object -First 1
$azureRmResourceGroupDeployment.Outputs.GetEnumerator() | ForEach-Object {
$variableName = $_.key
$variableValue = $_.value.Value
Write-Host
"##vso[task.setvariable variable=$variableName;]$variableValue"
Write-Host "$variableName $variableValue"
}
azurePowerShellVersion: LatestVersion
- powershell: |
$env:DatabasePassword="$(DatabasePassword)"
& $(System.ArtifactsDirectory)\packages
\Database-$(Build.BuildNumber)\UpdateAzureSQL.ps1
workingDirectory: '$(System.ArtifactsDirectory)\packages
\Database-$(Build.BuildNumber)'
displayName: '创建数据库架构'
```

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig14_HTML.jpg](img/488730_1_En_9_Fig14_HTML.jpg)

图 9-14 下载包步骤的配置

如果你不常用上述 YAML 配置，它可能看起来相当难以理解。图 9-14 展示了“下载包”任务的自定义属性。此任务从 Azure Artifacts 下载指定的 NuGet 包，并将内容解压到指定的目标目录。请记住，我们会同时在多个分支上进行多次发布，因此我们希望将任何创建环境的操作参数化，以避免意外创建任何全局依赖项。为了获取我们想要的候选版本的 NuGet 包，我们需指定包的完整名称：`OnionDevOpsArchitecture.Database`。然后，我们必须指定要检索的版本。在此上下文中，我们可以使用当前的 `$(Build.BuildNumber)`，因此我们指定它。

因为我们已将 CI 构建配置为工件依赖项，所以我们可以在发布配置中使用该构建的变量。我们将在整个管道中使用的变量是 `$(Build.BuildNumber)`。一切都依赖于构建编号。

如果你喜欢时刻精确了解后台发生的一切，你可能希望将 Azure Pipelines 代理安装到自己的工作站上，以便可以密切观察所使用的目录以及文件的放置位置。由于历史原因，大多数人的代理将以文件名 `vsts-agent-win-x64-#-#.#.zip` 下载，其中 `#` 是最新版本号。如果你在进行实验，可以根据需要随意安装任意数量的正在运行的代理实例。为此，请务必将 zip 文件解压并运行到不同的位置。

我们数据库部署的下一步是在 TDD 环境中创建 Azure SQL 数据库，如图 9-15 所示。在顶部，你会注意到 `$(ResourceGroupName)`。我们还没有介绍变量，但这个变量被设置为以下值：

```
$(System.TeamProject)-$(Release.EnvironmentName)-$(Release.ReleaseId)
```

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig15_HTML.jpg](img/488730_1_En_9_Fig15_HTML.jpg)

**图 9-15** 在 Azure 中使用 ARM 模板创建 SQL 数据库

我们不想对这些内容进行硬编码。由于功能分支利用环境创建和验收测试执行，因此可能会同时配置许多 TDD 环境。我们利用足够多的其他变量来构造一个保证唯一的资源组名称。我们在 TDD 环境中为此版本化部署创建的每个 Azure 资源都将放在此资源组中。完成后，我们销毁该资源组，并且可以确信我们已经进行了适当的清理。请注意，我们在此变量中嵌入了三条信息：

- 团队项目名称（按照惯例，我们绝不在团队项目名称中加空格）
- 环境名称
- 发布 ID（我们不使用 `BuildNumber`，因为资源组名称不能包含点号）

当我们指定其他属性时，由于篇幅限制未能展示基本的 Azure 设置，但您需要指定已通过身份验证的 Azure 订阅以及目标区域。随后，您将指定 ARM 模板文件的路径。该文件由 `OnionDevOpsArchitecture.Database` NuGet 包提取，因此您可以直接使用。此 ARM 模板存储在 Git 仓库中，并由“Database”Visual Studio 项目拥有。您可以通过下载本书附带的代码来查看完整文件详情。此 ARM 模板中的部分变量已作为参数外部化，以便部署过程可以控制这些设置。您可以看到“Override template parameters”（覆盖模板参数）文本区域。我们正在指定其中一些设置，以使 ARM 模板通用且可重用于其他需要 Azure SQL 数据库的应用程序。通过这些变量，我们可以控制数据库的版本、大小等。

下一步是捕获创建数据库模式所需的变量，如图 9-16 所示。我们刚刚创建了一个新的 Azure SQL 数据库，但尚不知道如何访问它。必须创建一个新的 SQL Server 数据库来容纳这些数据库，而这些数据库始终具有唯一的主机名。在执行 ARM 部署期间，我们会遍历资源组部署的输出，并将其捕获为可在后续部署步骤中使用的变量。在本例中，我们将捕获一个名为 `resourceGroupUniqueString` 的输出。因此，我们现在获得了可用于执行模式迁移工具的服务器名称。我们使用以下值构造变量 `$(DatabaseServer)`：

```
databaseserver$(resourceGroupUniqueString).database.windows.net
```

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig16_HTML.jpg](img/488730_1_En_9_Fig16_HTML.jpg)

**图 9-16** 在创建 SQL 数据库后捕获输出变量

Azure SQL 对数据库服务器的主机名使用此模式。捕获此变量后，我们就可以继续访问新创建的数据库服务器。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig17_HTML.jpg](img/488730_1_En_9_Fig17_HTML.jpg)

**图 9-17** 在 TDD 环境中创建完整数据库模式的数据库部署步骤

此 PowerShell 任务是“左移”的另一个示例，我们将需要执行的逻辑推送到 Visual Studio 解决方案中。为了运行它，我们需要提供存储在 `$(DatabasePassword)` 变量中的敏感凭据。标记为“secret”的变量不会自动成为环境变量。我们的 PowerShell 代码片段显式地将其作为环境变量提供给当前进程。其他明文变量会自动作为环境变量提供。`UpdateAzureSQL.ps1` 文件是代码的一部分，来自随发布候选版本存储在 Azure Artifacts 中的数据库 NuGet 包。此 `.ps1` 文件的内容如下：

```
#
### UpdateAzureSQL.ps1
#
$DatabaseServer = $env:DatabaseServer
$DatabaseName = $env:DatabaseName
$DatabaseAction = $env:DatabaseAction
$DatabaseUser = $env:DatabaseUser
$DatabasePassword = $env:DatabasePassword
Write-Host "Executing & .\scripts\AliaSQL.exe $DatabaseAction $databaseServer
$databaseName .\scripts $databaseUser $databasePassword"
& .\scripts\AliaSQL.exe $DatabaseAction $DatabaseServer $DatabaseName
.\scripts $DatabaseUser $DatabasePassword
```

这个 PowerShell 脚本非常简单。我们传入位置和凭据以访问 SQL Server，并创建或更新特定的数据库名称。我们的数据库迁移工具 `AliaSQL`^( 47) 访问存储在`.\scripts\`文件夹中的脚本，并按顺序执行它们以构建数据库模式。

在撰写本文时，存在多种自动化数据库迁移工具。最好的商业工具是 Redgate 的 SQL Change Automation (SCA)。其他免费的 OSS 选项包括 `DbUp` 和 `Roundhouse`。

另一个对于运行包含在发布候选版本 NuGet 包中的 PowerShell 脚本非常重要的设置是工作目录。如图 9-17 所示，我们将工作目录设置为 NuGet 包被解压到的目录。通过这样做，PowerShell 脚本的编写和维护都得以简化。一个正常的假设是脚本会使用相对于其所在路径的路径。通过这样做，我们的脚本可以在所有可能执行的位置和环境中正常工作。执行此命令后，我们的 TDD 环境现在拥有一个完整的 SQL Server 数据库，其中包含了完整的模式和模式数据。我们拥有了完整的连接字符串，可以立即使用。其他应用程序组件遵循相同的模式：

*   检索 NuGet 包
*   将 NuGet 包解压到工作目录
*   注入任何配置变量
*   配置服务器/云环境
*   安装应用程序组件
*   启动应用程序组件

现在您已经了解了安装应用程序的模式，接下来让我们转向 TDD 环境中的自动验证。

### 使用发布配置运行测试套件

现在我们的应用程序已部署，TDD 环境的优势在于能够自动执行验收测试。本书提供的示例应用程序包含若干简单的验收测试，用于验证我们能够添加新的费用报告并在屏幕上列出它们。我们使用 `NUnit` 测试框架，并通过 Chrome 浏览器调用 Selenium 的 Web 驱动程序。以下是测试代码的清单：

```
using System;
using System.IO;
using System.Reflection;
using ClearMeasure.OnionDevOpsArchitecture.Core.Model;
using ClearMeasure.OnionDevOpsArchitecture.IntegrationTests;
using NUnit.Framework;
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
using Shouldly;
namespace ClearMeasure.OnionDevOpsArchitecture.AcceptanceTests
{
public class GetAllExpenseReportsTester
{
private string _appUrl;
private IWebDriver _driver;
[OneTimeSetUp]
public void Setup()
{
_appUrl = new DataConfigurationStub().GetValue("AppUrl",
Assembly.GetExecutingAssembly());
_driver = new ChromeDriver(".");
new ZDataLoader().LoadLocalData();
}
[OneTimeTearDown]
public void Teardown()
{
_driver.Close();
_driver.Quit();
_driver.Dispose();
}
[TestCase("000001",
TestName = "Should add new expense report numbered '000001'")]
[TestCase("000010",
TestName = "Should add new expense report numbered '000010'")]
[TestCase("000100",
TestName = "Should add new expense report numbered '000100'")]
[TestCase("001000",
TestName = "Should add new expense report numbered '001000'")]
[TestCase("010000",
TestName = "Should add new expense report numbered '010000'")]
[TestCase("100000",
TestName = "Should add new expense report numbered '100000'")]
public void ShouldBeAbleToAddNewExpenseReport(string expenseReportNumber)
{
void ClickLink(string linkText)
{
_driver.FindElement(By.LinkText(linkText)).Click();
}
void TypeText(string elementName, string text)
{
var numberTextBox = _driver.FindElement(By.Name(elementName));
numberTextBox.SendKeys(text);
}
Console.WriteLine($"Navigating to {_appUrl}");
_driver.Navigate().GoToUrl(_appUrl + "/");
_driver.Manage().Window.Maximize();
TakeScreenshot($"{expenseReportNumber}-Step1Arrange");
ClickLink("Add New");
TypeText(nameof(ExpenseReport.Number), expenseReportNumber);
TypeText(nameof(ExpenseReport.Title), "some title");
TypeText(nameof(ExpenseReport.Description), "some desc");
TakeScreenshot($"{expenseReportNumber}-Step2Act");
_driver.FindElement(By.TagName("form")).Submit();
TakeScreenshot($"{expenseReportNumber}-Step3Assert");
var numberCells = _driver.FindElements(
By.CssSelector(
$"td[data-expensereport-property=\"{nameof(ExpenseReport.Number)}\"]
[data-value=\"{expenseReportNumber}\"]"));
numberCells.Count.ShouldBeGreaterThan(0);
numberCells[0].Text.ShouldBe(expenseReportNumber);
}
private void TakeScreenshot(string fileName)
{
var chromeDriver = ((ChromeDriver) _driver);
chromeDriver.GetScreenshot().SaveAsFile($"{fileName}.png");
TestContext.AddTestAttachment($"{fileName}.png");
}
}
}
```

我们使用 `DataConfigurationStub()` 来清空 TDD 环境中的数据库，并预加载少量记录。我们通过同一个 `NUnit` 测试运行六个测试用例。此测试的执行步骤如下：

1. 导航至主页。
2. 找到并点击“添加新项目”链接。
3. 找到“编号”文本框并输入一个值。
4. 找到“标题”文本框并输入一个值。
5. 找到“描述”文本框并输入一个值。
6. 提交表单。
7. 找到表格中的行及“编号”列。
8. 确保“编号”的值与预期一致。

该测试遵循“安排、执行、断言”^（48）的约定，这是测试驱动开发的基本原则。测试执行时，它会在服务器上打开本地的 Chrome 浏览器并执行这些步骤。接下来，我们看看如何在 Azure Pipelines 中进行配置。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig18_HTML.jpg](img/488730_1_En_9_Fig18_HTML.jpg)

**图 9-18**

### 全系统验收测试

全系统验收测试的运行方式与任何其他 NUnit/XUnit 测试套件相同。

一旦我们下载了包含验收测试套件的 NuGet 包，请执行以下几个关键步骤：

1. 我们将包解压到 Azure DevOps 代理服务器上的工作路径中。
2. 将 `ConnectionString` 和 `AppUrl` 配置设置写入测试套件的配置文件中。^(⁴⁹)
3. 对包含测试的 `*AcceptanceTests.dll` 程序集运行 `VSTest` 任务。
4. 没有第四步——因为我们使用了 `VSTest`，测试输出会被 Azure DevOps 自动捕获为一次测试运行。

在继续之前，让我们检查一下验收测试的 NuGet 包，如图 9-19 所示。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig19_HTML.jpg](img/488730_1_En_9_Fig19_HTML.jpg)

**图 9-19**

验收测试包包含 Selenium 驱动程序以及测试程序集。

请注意，`chromedriver.exe` 包含在包中，以及测试程序集和与之配套的配置文件。还有更多的依赖程序集未在截图中展示，但测试运行所需的一切都已包含在内。除了 NUnit 测试代码和 `VSTest` Azure Pipelines 任务之外，我们还集成了 Azure Test Plans 的一些内置功能。请在前面的代码中注意这一行：

```
TestContext.AddTestAttachment($"{fileName}.png");
```

Azure Test Plans 会跟踪所有测试运行、测试及其结果。每次运行的测试都可以存档任意文件附件。在通过浏览器 UI 运行的全系统验收测试中，最有用的附件之一就是测试运行时每个屏幕的截图。我们的 C# 测试场景通过调用 `ChromeDriver` 来截取屏幕截图，然后保存文件并将其附加到 `TestContext`。当 `VSTest` 运行这些测试时，它会收集所有信息并将其存档在 Azure Test Plans 中。让我们一步步来看。首先，我们可以看到 CI 构建的结果。

在图 9-20 所示的构建摘要页面上，我们可以看到构建成功，并且部署到 TDD 和 UAT 环境也成功了。我们还可以看到部署到 Prod 环境的操作已准备就绪并正在等待（但未经手动批准不会继续）。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig20_HTML.jpg](img/488730_1_En_9_Fig20_HTML.jpg)

**图 9-20**

构建摘要页面显示此构建已部署到多个环境。

当我们从构建页面点击进入 TDD 部署时，如图 9-21 所示，我们可以看到有关发布的信息，并深入查看每个环境的详细信息。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig21_HTML.jpg](img/488730_1_En_9_Fig21_HTML.jpg)

**图 9-21**

TDD 发布视图显示了 TDD 部署的顶层详细信息。

除了查看部署日志（这在调试部署直至其正常工作至关重要）之外，`Tests` 选项卡是您进入验收测试世界的入口，如图 9-22 所示。在我们的示例中，有六个测试。在关键业务应用程序中，您可能有上百个测试。一个好的经验法则是问问自己，每个屏幕上的每个文本框和每个按钮是否都被您的验收测试覆盖到了。您不希望存在基本的功能缺口。您不需要查找每一个边界情况，但确实需要基本的覆盖。接下来，让我们选择并点击列表中的最后一个测试：“Should add new expense report numbered '100000'”。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig23_HTML.jpg](img/488730_1_En_9_Fig23_HTML.jpg)

**图 9-23**

选择一个测试会显示有关该测试及其运行的更多信息。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig22_HTML.jpg](img/488730_1_En_9_Fig22_HTML.jpg)

**图 9-22**

`Tests` 选项卡让我们可以访问已运行的验收测试。

虽然您可以将工作项与测试关联并查看其历史记录，但大多数时候您只需要运行测试并知道它们通过了。价值体现在当新的提交导致测试失败时，您必须找出原因。这就是附件的用武之地。因为我们是在 Selenium 测试运行时截取屏幕截图，所以如果出现问题，我们可以参考这些截图。您可以在图 9-23 中看到，我们可以预览运行测试断言时屏幕的样子。让我们更仔细地看看那张截图。

有了这个功能，如果测试失败，我们可以看到屏幕上发生了什么变化，如图 9-24 所示。由于您是通过 CSS 选择器或名称来定位元素，您可以选择将完整的 HTML 页面源码作为附件存储。这完全取决于您。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig24_HTML.jpg](img/488730_1_En_9_Fig24_HTML.jpg)

**图 9-24**

展开附件视图会显示完整预览，并能够链接工作项以记录 Bug。

使用 Selenium 和 `ChromeDriver`，您可以在验收测试运行时捕获页面的屏幕截图。窗口内的所有内容都将被捕获并作为附件存储到测试运行中。

虽然 Azure Test Plans 不在本书的讨论范围内，但测试运行本身的数据为 Azure Test Plans 产品内的仪表板和分析功能提供了支持。随着您积累更多的测试，您可能会开始提出以下问题：

*   为什么某些类型的测试似乎比其他测试更脆弱？

*   为什么某些测试比其他测试慢？

*   为什么某些测试被移除了？

*   为什么我们的测试与代码的比例会随时间变化？

没有这些指标，您将无法考虑这些问题。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig25_HTML.jpg](img/488730_1_En_9_Fig25_HTML.jpg)

**图 9-25**

当一切正常运行时，完整的流水线看起来是这样的。

一旦您的 TDD 环境被创建、配置、部署和测试，流水线中的其他部署也将相继完成。您可以根据需要创建和部署任意数量的环境，这取决于需要参与软件验证和测试的人员。您将在 TDD 环境上看到烧杯图标旁边显示 100%。这表示测试套件已运行且所有测试通过。如果有任何测试被忽略，它将显示低于 100%。

### `UAT` 与生产环境的差异

虽然 `TDD` 环境的部署流程应与 `UAT` 和生产环境保持一致，但为了维护基于主干开发的所有分支能力，你会遇到一些关键差异。首先，`UAT` 状态的部署需要配置为忽略由功能分支生成的候选发布版本，如图 9-26 所示。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig26_HTML.jpg](img/488730_1_En_9_Fig26_HTML.jpg)

图 9-26

`UAT` 环境应仅部署由主分支生成的候选发布版本

每个环境都依赖于特定构建生成的候选发布版本。你可以通过添加筛选器来控制触发部署的方式。在本例中，我们希望当 `TDD` 阶段成功时自动部署 `UAT` 环境，但前提是候选发布版本来自主分支。通常情况下，开发团队之外的利益相关者希望获得完全集成且非常稳定的候选发布版本。如果适合部署某些功能分支的候选发布版本，你也可以自行决定修改此配置。`UAT` 阶段的其他差异并非流程差异，而是变量差异。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig27_HTML.jpg](img/488730_1_En_9_Fig27_HTML.jpg)

图 9-27

变量可以在不同阶段有所不同，也可以在整个发布过程中保持一致

图 9-27 展示了沿我们的 DevOps 管道部署和测试应用程序所用变量的一部分。大部分变量在每个阶段往往相同，因为可以使用环境名称来构造变量值。例如，请注意 `DatabaseName` 变量。无论有多少个环境或同时有多少个功能分支处于活动状态，我们都会生成唯一的数据库名称以防止冲突。环境名称甚至分支名称都嵌入在 `DatabaseName` 中，以便我们可以根据需要配置任意数量的环境。`DatabaseAction` 则有所不同。`DatabaseAction` 变量在整个发布过程中没有默认值。相反，我们指定不同的值，以便我们的流程能够使用正确的命令行参数运行数据库架构迁移工具。在 `TDD` 环境中，我们希望从头开始构建一个全新的数据库。这证明了我们并不依赖环境中的任何东西来获得一个能够通过验收测试的数据库。在 `UAT` 环境中，我们不会重建数据库。相反，我们会保留数据库和数据，并仅运行该环境中尚未执行过的 `*.sql` 文件来更新它。这由“更新”值表示。当此操作完全成功时，我们就有很高的信心，当在生产环境中执行相同流程时，数据将被保留，架构也将得到正确更新。接下来，检查生产部署阶段的不同配置。

由于你将要创建许多发布版本，因此需要的变量值能够承受 DevOps 重复性的本质。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig28_HTML.jpg](img/488730_1_En_9_Fig28_HTML.jpg)

图 9-28

生产配置指定了审批人

发布阶段的审批人可以是一个人、多个人或一个组。你有多种选择。此外，你可以启用“ Gates ”功能，该功能允许构建一些业务逻辑来确定部署是否应继续进行。这些配置选项的组合提供了一种稳健的方法，用于限制自动或手动（需经审批）部署到生产环境的能力。一旦获得批准并满足任何门控或筛选条件，部署阶段就会进入队列。请参考图 9-29。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig29_HTML.jpg](img/488730_1_En_9_Fig29_HTML.jpg)

图 9-29

一旦获得手动批准，生产阶段将把部署加入队列

如果之前的发布版本已被放入审批队列，新的发布版本将等待其完成。如果您意外看到上述屏幕，请查找尚未获得批准的先前发布版本。很可能其他一些发布版本正在为此发布阶段排队。

批准生产部署后，您将看到屏幕上的进度自动更新，如图 9-30 所示。您可以观察其执行过程，也可以关闭窗口稍后返回。因为您已经调用了内置的应用程序健康检查，如果部署报告成功，您就会知道应用程序的所有部分及其依赖项都已部署，并且一切都在线且正常运行。

![../images/488730_1_En_9_Chapter/488730_1_En_9_Fig30_HTML.jpg](img/488730_1_En_9_Fig30_HTML.jpg)

图 9-30

您可以在部署执行时查看其进度

## 总结

在本章中，您学习了如何设计部署管道，并体验了执行经过适当配置的发布配置的过程。确定正确数量和类型的环境至关重要。您还为每个环境分配了验证步骤，包括内置的应用程序健康检查。您了解了随部署一起部署或配置的不同类型的数据，并回顾了在 Azure PaaS 服务或其他服务中运行代码时可用的不同选项。最后，您看到了发布配置中的各个接触点，包括变量对部署步骤执行的影响。并且您学习了如何将全系统验收测试套件集成到您的 `TDD` 环境中，无论是针对来自功能分支还是主分支的发布。接下来，我们将探讨如何正确地操作、监控和支持我们的应用程序，使其在生产环境中运行并为客户所用。