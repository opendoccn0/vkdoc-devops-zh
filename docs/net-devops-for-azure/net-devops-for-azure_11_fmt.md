# 7. 验证代码

既然你已经在处理代码，跟踪工作项的变更，并构建代码，那么就需要消除缺陷。在第四章中，我们讨论了如何配置 `Azure Boards`，以便清晰地展示一个工作项从想法到交付给客户所需完成的每一类工作。通过这种方式，你将缺陷检测融入到流程的每一个环节。确实，由于设计不佳或分析不到位，代码有可能完美运行却做着错误的事情。但本章的重点是确保代码正确运行。由于软件是由代码构建的，你需要确保你的 DevOps 流程和基础设施已设置好，能够全面且快速地验证所有代码。你可能会积累大量代码，多到无法完全靠人脑记忆。大型软件系统拥有的代码文件数量之多，使得唯一可行的验证方式就是实现大部分自动化，并建立一个针对近期变更进行人工审查的流程。本章将涵盖通过持续集成构建、首个部署环境和拉取请求来自动化的步骤。

## 缺陷检测策略

根据我们行业现有的研究，Capers Jones 总结道：“在整个软件发展史中，查找并修复错误或缺陷的成本是最大的一项单一支出。”^((30)) Jones 先生进一步报告称，对于一个代码行数为 50 万行、预期生命周期为 25 年的 `.NET` 系统（按 52 行 C# 代码相当于 1 个功能点估算^((31))），每投入 1 美元，几乎就有 0.50 美元用于查找和修复错误。对于任何希望构建高性能 DevOps 环境的人来说，回顾现有的质量研究都将大有裨益。

总而言之，缺陷移除效率（DRE）是行业研究中一项基础指标。在可用于最大化 DRE 的所有方法和技术中，有三种能够在投资回报与实现 85%-95% DRE 的追踪记录之间取得良好平衡。这应该被视为最低起点。如果排除其中任何一种技术，几乎必然会导致质量低下，因为其他技术已被证明无法弥补其缺失。请将这些技术作为基本起点，并评估你应该达到的标准。这三种必不可少的缺陷移除技术是：

- 静态分析

- 测试

- 审查

如果不知道在给定软件项目中预计会产生多少缺陷，那么讨论 85% 的 DRE 就毫无意义。只有知道了这一点，我们才能知道需要捕获并修复多少缺陷才能达到 85% 的 DRE 水平。而在此基础上，如果 15% 的缺陷逃逸，最终会有多少缺陷被交付到生产环境中？Capers Jones 在他 2016 年的文章《软件缺陷移除效率 (DRE) 超过 99%》中也总结了这项研究。^((32)) 图 7-1 中的表格显示了按工作阶段划分的平均缺陷潜在数量。这些数据反映了截至 2016 年的软件项目研究中，每类工作所产生缺陷的平均比率。

![../images/488730_1_En_7_Chapter/488730_1_En_7_Fig1_HTML.jpg](img/488730_1_En_7_Fig1_HTML.jpg)

图 7-1 — 每 100 行 C# 代码按工作阶段预估应出现的缺陷数量

研究界使用功能点来标准化项目，使其具有可比性。我们可以通过一种称为“反向折算”的技术，将平均值转换为可比较的代码行数。这是基于“一个平均软件功能点可以用 52 行 C# 代码实现”这一假设。我们使用这个转换比率来确定我们自己的软件系统可能相关的缺陷潜在数量范围。如果我们的系统有 10,000 行 C# 代码（HTML、VB、SQL 的转换比率非常相似），那么我们应该预期来自所有来源的缺陷潜在数量大约在 800 个左右。以最低质量门槛 85% 的 DRE 计算，将在发布给客户前捕获 680 个缺陷，并向生产环境发布 120 个。研究表明，这些已发布缺陷中，约有 25% 可以在发布后每年被捕获并修复。这就是为什么已经投入生产使用多年的系统会变得相当稳定——也解释了为什么新的变更往往以可见的方式破坏稳定性，尤其是在用户已经习惯了稳定的情况下。

如果我们的系统要大得多，比如说 50 万行代码，那么我们应该预期在所有工作阶段会产生大约 41,000 个缺陷。这些数字可能相当惊人。即使我们达到了 95% 的 DRE，我们仍然会向客户发布超过 6,000 个缺陷。而 99% 的 DRE 则会将发布给客户的缺陷数量减少到大约 400 个。这些数字令人警醒。人们很容易认为，即使行业平均水平如此，自己团队的表现在平均水平之上。人们当然希望如此，并且应该能够阐述原因。如果你认为自己的表现能够比平均水平好两倍，可以随意将这些数字减半。即便如此，我们也能看到，如果我们想要生产出高质量的软件系统，一个清晰的缺陷检测和缺陷移除策略有多么重要。高度自动化的 DevOps 环境是质量和速度的推动者，但它必须是一个充满质量控制的、丰富的管道。

考虑一个类似于城镇水处理系统的类比。我们可以把这个系统想象成一个管道，来自可用水源的水流入管道。通过一系列处理步骤，那些容易引起疾病和不适的水被净化、过滤和处理，最终产出适合饮用的好水。饮用水并非完美无瑕，但对社区来说已经足够好了。我们在 DevOps 管道中需要创建的，正是水处理管道中的这一系列处理和过滤步骤。源于业务计划的原初想法并不直接适用于工作软件。我们将想法转化为需求（特性），然后将这些需求分解为可实现的工作单元（用户故事）。我们将这些转化为代码，再转化为可部署的发布候选版本，然后转化为部署环境，最终转化为运行中的生产系统。在每一步中，如我们在 `Azure Boards` 中的泳道可视化所示，从左侧流入的在制品都潜藏着更多的缺陷，而我们不希望这些缺陷被提升到项目看板右侧的阶段。我们有责任确保，每当工作从一个泳道转移到下一个泳道时，都有一个过滤器或“处理程序”能够发现并移除此时隐藏的缺陷。在本章的剩余部分，我们将重点讨论那些作为检测和移除我们团队编写代码中产生的缺陷的最低门槛的质量控制技术。

### 缺陷检测的策略与执行

虽然本章（或本书）无法全面涵盖你可能希望实施的所有缺陷检测技术，但它将涵盖这三种必不可少的技术。考虑到这三种技术都有文件记录的成效和可负担性，忽略其中任何一种都可以被视为不当实践。

### 结对编程作为缺陷检测手段

结对编程在缺陷检测方面确实有着良好的记录。请阅读本章引用的文本，以深入了解具体数据。结对编程是指两名开发人员共同创建和修改代码，在键盘前轮流操作，并互换编码者和导航者的角色。采用这种实践的开发人员反馈的经验与研究结果一致：对于困难问题，它有助于更快地推进；但对于常规到简单的代码，它会产生额外的开销。这项技术没有被列为你应该首先采用的方法之一，原因在于它作为一种缺陷检测方法的成本很高。其回报率不如静态分析、测试和审查，因为对于同样范围的软件创建，它会使人力成本翻倍。这样产出的软件质量确实很高，但其投资回报率并未转化为经济优势。这项技术最适合用于数量较少、风险较高或难度较大的软件特性。

接下来让我们简要定义这三种必不可少的缺陷移除方法。

### 静态分析

静态分析是对源文件进行自动化检查以预测缺陷的过程。更广泛地说，静态分析不仅可用于源代码，还可用于文档和其他制品。`Microsoft Word` 中的拼写和语法检查就是一个非常有价值的静态分析工具，没有它，本书的表述可能会显得非常不专业。当文字编辑通过逐字阅读来测试每一章，排版校对员检查图片、表格和边距时，`Microsoft Word` 中的静态分析工具会运行多次，通常在每次文档修改后都会运行。由于它是自动化的，因此可以频繁地以几乎零成本运行。对于我们的源代码，我们将实现多个静态分析工具。这些工具将作为 DevOps 流水线的一部分自动运行。这些工具会发出警告和错误。我们可以在出现错误时选择让流水线中的某个步骤失败，或者选择在新出现警告时也让其失败。

### 测试

自软件诞生以来，测试一直是工作流程的一部分。程序员总是会运行编写的代码，以检查它是否按预期工作。2002 年，Kent Beck 出版了一本极具影响力的书，改变了许多团队的测试方法。这本书就是*测试驱动开发：实例*。作为 `NUnit 2` 和 `XUnit` 测试框架的合著者，James Newkirk 在他 2004 年出版的《Microsoft .NET 中的测试驱动开发》一书中阐述了 TDD 在 .NET 中的应用。测试驱动开发技术将开发人员从手动桌面检查或自定义测试框架，转变为一种创建可执行测试的标准模式。这种标准格式和创建方法使得测试套件能够随着软件的增长而持续扩展。在许多情况下，Scrum 中待办事项验收标准的最佳格式，是编写一个测试场景，并将其步骤编码到自动化测试中，以这种方式来测试系统。

## 审查

任何构建出来的东西都需要经过审查。我们看重那些能在购房或入住前使用正式检查清单来检查房屋或公寓的房屋检查员。这些检查员是专家。他们知道要检查什么，并配备了检查清单以确保不会遗漏任何必要项目。外行人是无法担任检查员的。他们缺乏需要检查什么的培训或知识。同样，本书作者也不具备检查待购房屋的资格。在软件领域，我们可以在价值链的多个阶段进行审查。DevOps 流程不仅仅包含流水线，它始于一个想法被构思并放入项目面板之时。请注意评估哪些步骤应该包含正式审查、由谁执行以及检查清单应该包含哪些内容。

## DevOps 流水线中的代码验证

我们已经看到，工作根据泳道进程在我们的流程中推进，如图 7-2 所示。

![../images/488730_1_En_7_Chapter/488730_1_En_7_Fig2_HTML.jpg](img/488730_1_En_7_Fig2_HTML.jpg)

图 7-2 可度量 DevOps 流程的标准泳道

为了本章的目的，我们将只关注以下内容：

# 测试设计

* 开发

* 功能验证

工作的这三个阶段围绕代码展开，并生成一个可进一步评估的发布候选版本。因此，我们的关注范围缩小到仅这三列，如图 7-3 所示。

![../images/488730_1_En_7_Chapter/488730_1_En_7_Fig3_HTML.jpg](img/488730_1_En_7_Fig3_HTML.jpg)

图 7-3 验证代码聚焦于我们流程中的这三个泳道

为简单起见，这里是我们自动化 DevOps 流水线中会受到缺陷移除方法实施影响的部分。

图 7-4 是围绕代码变更的 DevOps 流程的快照。静态分析、测试和审查在此流程中都有特定的位置。每种方法都能很好地集成到 Azure DevOps Services、Visual Studio 和 .NET 中。让我们逐一介绍。

![../images/488730_1_En_7_Chapter/488730_1_En_7_Fig4_HTML.jpg](img/488730_1_En_7_Fig4_HTML.jpg)

图 7-4 验证代码从编码前几步开始，并在编码后包含一些关键步骤

## 静态分析

一旦你决定了应该使用哪些静态分析工具，就需要在持续集成构建中对它们进行配置。通常没有必要在每次私有构建时都运行它们，但开发人员可以自行频繁运行。任何静态分析工具都可以在本地按需运行，但你希望它成为流水线中的一个自动化部分。将其放在发布候选打包之前很重要。如果修订版本未能通过静态分析检查，那么归档该构建产生的包可能意义不大，因为该修订版本根本没有机会成为发布候选版本。

在 Visual Studio 中，`FxCop` 长期以来一直是 .NET 可用的静态分析工具。它完全支持 .NET Framework。随着 C# 编译器的最新变化，基于 Roslyn 的分析器已取代 `FxCop`，成为首选方法。这些分析器成为 Visual Studio 解决方案的一部分，既可以在 IDE 中运行，也可以在命令行中运行。本章不会重复那些可以在线找到的文档。其他流行的静态分析工具包括：

* ReSharper Command Line：用于代码风格约定

* Ndepend：用于代码指标、警告和高级质量评级

* SonarQube：用于代码指标、警告和高级质量评级

* TSLint：用于可读性、可维护性和功能性错误

* WAVE：Web 可访问性评估工具，用于静态分析网页是否存在屏幕阅读器兼容性错误

这并非一份详尽的静态分析工具列表。还有很多很多其他的工具。静态分析是一种拥有众多实现的方法。请评估你的软件，并尽可能多地包含这些工具。

## 测试

手动测试将始终存在。对于某些验证，只有人眼才能发现可能影响客户的缺陷。当然，如果颜色或 CSS 样式表存在缺陷，导致所有文本在白色背景上显示为白色，你的软件可能功能正常，但很少有客户能够使用它。大多数系统功能可以通过自动化测试的形式来覆盖，本节将重点讨论这一点。通过应用不同层次的自动化测试，我们最大限度地减少了手动测试人员的工作量，并确保执行可用性测试的人员不会遇到功能性缺陷。此外，执行探索性测试的人员将能够专注于该任务，而不是花时间报告那些通过自动化测试本可预防的功能性缺陷。

当我们考虑自动化测试时，可以将其分为四类。

- 单元测试

- 集成测试

- 全系统测试

- 专项测试

为了避免列出详尽的清单，专项测试包括那些周期时间不够短，无法以任何全面方式可靠地纳入自动化 `DevOps` 流程的测试类型。负载测试和安全测试都属于这一类。虽然你可能会在全系统测试中包含这些类型的一些抽查，但这些专项测试用例通常需要特殊环境和人工协助才能运行。它们很有价值，但不在本章的讨论范围内。对于前三种测试类型，微软提供了一些文档^(³⁶)和指导，说明他们如何在其 `Azure DevOps` 产品团队内部区分这些测试类型。他们将测试分为四个不同的类别：L0-L3，这与上述列表很好地吻合。所有这些测试都可以使用流行的测试框架（如 `NUnit` 和 `XUnit`）来运行。

### 单元测试 (L0)

这些测试非常快。调用栈保持在内存中。这些测试的平均执行时间应在 50-70 毫秒左右。因此，包含进程外依赖项的代码不符合条件。任何此类依赖都会使测试过慢。这些测试可以测试单个方法或许多类，但它们应该测试软件逻辑的某个逻辑单元。这些测试的关键词是**小而快**。这些测试应该能够在每个开发者的工作站以及构建服务器上运行。这些测试应该与生产代码一起包含在 `Visual Studio` 解决方案中。单元测试的一些反模式包括：

- 使用全局或线程资源，例如 `Mutex`、文件 I/O、注册表等。

- 测试与另一个测试之间存在任何依赖关系。

- 单个测试消耗大量 CPU 或内存。

- 包含调用当前进程之外代码的代码。

### 集成测试 (L1)

微软的指导建议是 L1 测试应在 2 秒内运行。绝大多数此类测试应在 1 秒内运行。请将 2 秒视为上限。当代码通过单元测试覆盖后，我们得到的是一个各个类都能正确运行的代码库，但我们尚未证明所有模块或层能够协同工作。这方面最好的例子是数据库模式、数据层和领域模型实体。`Entity Framework Core` 是在 `.NET Core` 中处理关系数据的绝佳选择，但如果不执行从领域模型实体到数据库再返回的往返测试，我们就无法知道这些组件在部署到下游环境时是否能协同工作。单元测试无法测试这种能力，因为对数据库的任何调用都属于进程外调用。集成测试在持续集成构建以及开发者工作站的私有构建脚本中运行。这些测试应该与生产代码一起包含在 `Visual Studio` 解决方案中。集成测试的一些反模式包括：

- 需要设置大量数据。

- 任何对其他测试的功能性依赖。

- 验证层之间超过一个逻辑行为（测试规模过大）。

- 需要外部测试状态或数据设置：每个测试应负责自身的设置。

### 全系统测试 (L2)

这些测试是每个已开发功能的设计测试场景以及当缺陷根本原因被识别时创建的缺陷修复验证的超集。全系统测试需要一个完全部署的环境才能执行。它们通常通过软件的其他交互者所使用的相同接口来执行。在网页中，可以使用 `Selenium` 来在文本框中输入文本和点击按钮。当这些测试执行时，应用程序或服务的所有层都在线。它们负责自身的设置，并且通常需要能够在任意顺序下可靠运行，即使其他测试在不断改变系统的状态。这些测试应该假定一个身份的上下文，并像普通用户一样执行整个应用程序。这些测试应该与生产代码一起包含在 `Visual Studio` 解决方案中。集成测试的一些反模式包括：

- **不必要的缓慢**：虽然这些测试会比单元测试慢几个数量级，但它们的总和将决定发布分支的周期时间。

- 修改全局状态。

- 使用妨碍并行化的共享资源。

- 需要团队控制之外的第三方服务，例如 `Office 365` 登录、`PayPal` 等。

对于这三种类型的自动化测试，你会发现每种测试的数量会逐级递减。让我们考虑一个包含 300,000 行代码的代码库。作者观察到的一些平均水平（完全没有研究支持）是每 50 行代码大约有一个单元测试。对于被覆盖的代码，这个平均值应该更低，但一些生产代码不会被覆盖，特别是那些处于边缘、与第三方库和框架紧密耦合并被封装在隔离层中的代码。除此之外，将你对集成测试的预期数量降低一个数量级。这将是每 500 行代码有一个集成测试。然后，对于全系统测试，每 5000 行代码有一个。给出这样具体的数字是充满风险的，因为目前缺乏足够的研究来给出任何数字。考虑到“视情况而定”这种回答的无用性，根据经验观察到的比例是单元测试与集成测试与全系统测试的比率约为 100:10:1。不要期望数量级上的递减是精确的，但可以预期每个测试范围越小，其数量就越大。你的比率肯定会有所不同，但如果最终你的全系统测试多于集成测试，集成测试多于单元测试，那就要警惕了。如果数量相似，也要警惕。你应该看到数量上的显著差异。例如，全系统测试是在完全部署的系统在线的情况下测试用户场景。每个业务逻辑分支都可以作为单元测试来测试，每个数据库或队列行为分支都可以用集成测试来测试。因此，在决定如何测试代码行为的某个方面时，请小心选择范围最小的测试类型。

### 验收测试驱动开发

在编码之前，我们有一个名为测试设计的泳道。在这个列中，测试场景将被添加到工作项定义中。`Scrum` 要求在待办项中添加清晰的验收标准。脚本化的测试场景是 `Scrum` 验收测试概念的一种实现，它创建了一个测试名称和一组测试步骤，这些步骤可以被编程为可执行的全系统测试。通过这种方式，验收标准被添加到一个可执行的回归测试套件中，这样所有累积的验收标准都会在软件的每次后续构建中得到验证。这使产品负责人或其他领导者能够控制质量验证的这一方面。

### 检查

检查是一个手动过程，但它与手动测试不同。检查是一种一致的过程，即检查者使用与其他工作产品相同的检查清单和标准来检查某个工作产品。在软件领域，我们可以在整个流程中的多个环节实施检查。例如，一个良好的编码前检查应放在所有四个设计元素完成之后，且在该特性或用户故事被批准开发之前。此类检查的检查清单可能包含用于验证完整性的高级条目：

- 特性包含概念定义、愿景描述以及目标。

- 特性包含详细的用户体验设计，例如线框图、屏幕模型等。

- 特性包含对架构层的更改、所需的新库以及其他关键技术决策。

- 特性包含书面的测试方案，包括适合手动执行和测试自动化的测试步骤。

如果没有这种检查，特性很可能在交付给开发人员时缺少关键的设计部分。面对不完整的设计，开发人员将不得不暂停开发，并进行回溯沟通以完成流程上游遗留未完成的工作。如果未能捕捉到此设计返工，可能会表现为开发阶段的工作效率（吞吐量）下降，而实际上，开发人员正在发现上游的设计缺陷，并在继续编写代码之前努力修复它们。

为了发现编码缺陷，一个良好的检查实施应集成到拉取请求流程中。如果每个特性/用户故事都使用特性分支进行开发，则拉取请求可以管理和记录将分支上的更改合并回主分支的过程。在 `Azure Repos` 或 `GitHub` 中，拉取请求功能足够丰富，可以支持正式、有文档记录的检查。当拉取请求未通过检查时（不必对此感到恐慌，因为这表明发现了缺陷），可以继续在该分支上工作以解决该缺陷。一旦缺陷被修复，就可以重新检查该分支；检查通过后，拉取请求即可获得批准，分支合并到主分支。在此示例中，我们将使用一名专家检查者——工程团队的另一名成员。对于此类检查，高级用户或产品负责人不具备检查资格，因为检查的目标是源代码。但产品负责人/产品经理很可能对检查结果、检查报告以及通过执行检查发现和修复的缺陷数量非常感兴趣。

除了其他项之外，拉取请求代码检查可能包含以下列表中的步骤：

- 执行 Git 拉取和私有构建后，应用程序能正常工作。

- 更改符合已批准的系统架构。

- 更改实现了特性中指定的设计决策。

- 更改符合代码库的现有规范。

- 没有未批准的包或库引入到代码库中。

- 代码附有恰当平衡的测试。

- 特性验收标准中的所有测试场景均已作为全系统 L2 测试实现。

- 日志记录实现得当，且细节足够。

- 性能考量：特定于应用程序。

- 安全考量：特定于应用程序且符合组织标准。

- 可读性考量：代码易于浏览——结构和命名清晰，能自我说明，并能快速揭示其功能。

当检查者（拉取请求审批者）批准拉取请求时，该个体即确认他们已根据检查清单忠实地检查了分支上的更改，并且根据其专业判断，该分支满足检查的所有要求，且当前不存在任何可见或可疑的缺陷。承担如此重大的责任，代码审查便成为过去式。对代码的快速浏览以及拉取请求记录中的主观评论将不复存在。取而代之的是，随着分支的创建和合并回主分支，我们获得对每一组更改的严格而全面的检查。使用基于主干的开发，分支的生命周期非常短暂，因此检查也能快速完成。并且，由于通过检查的标准是众所周知的，开发人员确切地知道预期是什么，并提交拉取请求时完全期望能通过检查。

## 实施缺陷检测

掌握了这些缺陷移除方法以及它们在流程中的位置后，让我们看看它们在 .NET 中如何呈现，以及如何使用 `Azure DevOps Services` 来实现它们。

### 静态分析

微软为 `Visual Studio` 提供了关于 `FxCop` 分析器的非常完善的文档，这些说明可以在脚注中找到。^((37)) 在向 .NET Framework 应用程序添加 `FxCop` 分析器后，我们可以直接在 `Visual Studio` 中自定义内置的 Microsoft 规则集。

![../images/488730_1_En_7_Chapter/488730_1_En_7_Fig5_HTML.png](img/488730_1_En_7_Fig5_HTML.png)

图 7-5

如果你修改了 Microsoft 规则集的任何设置，`Visual Studio` 将保存一个特定于项目的规则集文件

在你的构建脚本中，你可以添加以下命令行参数，以便在需要时运行分析器。确保在规则失败时终止构建：

```
msbuild.exe
/t:Clean;Rebuild /v:m /maxcpucount:1 /nologo /p:RunCodeAnalysis=true
/p:ActiveRulesets=MinimumRecommendedRules.ruleset /p:Configuration=Release
src\MySolution.sln
```

当你将 NuGet 包

```
Microsoft.CodeAnalysis.FxCopAnalyzers
```

添加到 .NET Core 项目时，你会在解决方案资源管理器中看到分析器出现，并且在 `Visual Studio` 中构建代码时，警告将开始显示，如图 7-6 所示。

![../images/488730_1_En_7_Chapter/488730_1_En_7_Fig6_HTML.jpg](img/488730_1_En_7_Fig6_HTML.jpg)

图 7-6

通过 NuGet 将代码分析器添加到 .NET Core 项目

无需在构建脚本中对 `dotnet.exe` 的调用添加命令行参数。当分析器被添加到你的项目时，它们会自动运行并生成适当的警告或错误。

每个静态分析产品都有其与代码集成的说明，但为了保持你的 `Azure Pipelines` 构建配置简洁，请确保将静态分析工具添加到你的构建脚本中，以便将配置存储在 Git 仓库中。如果你将 `Azure Pipelines` 构建转换为 YAML，你将把更多的构建逻辑存储在 Git 中。

### 测试

实施自动化测试本身就可以写成一本书，并且关于这个主题的书籍很多。如果你是测试自动化新手，花些时间阅读前面提到的 James Newkirk 的书会很值得。为简洁起见，以下是本章提到的各种测试类型的一些示例。

### 单元测试

在我们的示例应用中，有一个充当领域驱动设计中聚合根的实体。它包含若干属性和方法。这个简短类的代码如下：

```
using System;
namespace ClearMeasure.OnionDevOpsArchitecture.Core.Model
{
public class ExpenseReport
{
public Guid Id { get; set; }
public string Title { get; set; }
public string Description { get; set; }
public ExpenseReportStatus Status { get; set; }
public string Number { get; set; }
public ExpenseReport()
{
Status = ExpenseReportStatus.Draft;
Description = "";
Title = "";
}
public string FriendlyStatus
{
get { return GetTextForStatus(); }
}
protected string GetTextForStatus()
{
return Status.ToString();
}
public override string ToString()
{
return "ExpenseReport " + Number;
}
protected bool Equals(ExpenseReport other)
{
return Id.Equals(other.Id);
}
public override bool Equals(object obj)
{
if (ReferenceEquals(null, obj)) return false;
if (ReferenceEquals(this, obj)) return true;
if (obj.GetType() != this.GetType()) return false;
return Equals((ExpenseReport) obj);
}
public override int GetHashCode()
{
return Id.GetHashCode();
}
}
}
```

这里包含相当多的逻辑，有可能出现故障。这些逻辑可以在单个内存空间内进行测试，无需调用进程外的任何应用依赖；因此，我们可以编写一些单元测试。在一个将实体放入集合、进行排序和比较的代码库中，有些方法被基类库（BCL）使用，对显式单元测试的投资回报率较低。这些方法是 `Equals()` 和 `GetHashCode()`。领域模型中任何未实现这些方法的实体，都会迫使其他逻辑知道哪个属性代表其标识，以判断两个对象是否表示同一条记录。这些对象中的大部分数据都是从某种数据库中提取的。`Equals()` 和 `GetHashCode()` 的完整覆盖通常会在编写业务逻辑测试时自动进行。而像 JetBrains ReSharper 这样的工具会自动生成这些方法，因此除非你手写它们，否则出现缺陷的可能性很低。

以下是 `ExpenseReport` 的单元测试类：

```
using System;
using ClearMeasure.OnionDevOpsArchitecture.Core.Model;
using NUnit.Framework;
namespace ClearMeasure.OnionDevOpsArchitecture.UnitTests
{
public class ExpenseReportTester
{
[Test]
public void PropertiesShouldInitializeToProperDefaults()
{
var report = new ExpenseReport();
Assert.That(report.Id, Is.EqualTo(Guid.Empty));
Assert.That(report.Title, Is.EqualTo(string.Empty));
Assert.That(report.Description, Is.EqualTo(string.Empty));
Assert.That(report.Status, Is.EqualTo(ExpenseReportStatus.Draft));
Assert.That(report.Number, Is.EqualTo(null));
}
[Test]
public void ToStringShouldReturnNumber()
{
var report = new ExpenseReport();
report.Number = "456";
Assert.That(report.ToString(), Is.EqualTo("ExpenseReport 456"));
}
[Test]
public void PropertiesShouldGetAndSetValuesProperly()
{
var report = new ExpenseReport();
Guid guid = Guid.NewGuid();
report.Id = guid;
report.Title = "Title";
report.Description = "Description";
report.Status = ExpenseReportStatus.Approved;
report.Number = "Number";
Assert.That(report.Id, Is.EqualTo(guid));
Assert.That(report.Title, Is.EqualTo("Title"));
Assert.That(report.Description, Is.EqualTo("Description"));
Assert.That(report.Status,
Is.EqualTo(ExpenseReportStatus.Approved));
Assert.That(report.Number, Is.EqualTo("Number"));
}
[Test]
public void ShouldShowFriendlyStatusValuesAsStrings()
{
var report = new ExpenseReport();
report.Status = ExpenseReportStatus.Submitted;
Assert.That(report.FriendlyStatus, Is.EqualTo("Submitted"));
}
}
}
```

阅读这段代码文件时，你会看到每个测试都在保证所有执行代码处于进程内的同时，验证某段逻辑是否正确工作。以这种方式编写的单元测试运行速度非常快，数千个测试可以在几秒钟内执行完毕。

### 集成测试

我们的 `ExpenseReport` 对象通过 Entity Framework Core 持久化到 SQL Server 数据库中。为了验证费用报告类能否从 SQL Server 中的数据正确地加载，我们需要一个将多个层次结合起来的测试：

-   领域模型本身，包含费用报告类

-   Entity Framework Core 的映射配置

-   数据访问逻辑，指定要运行的查询

-   SQL Server 架构，其中包含 `ExpenseReport` 表的 DDL（数据定义语言）

在大多数情况下，这些测试容易编写，但它们非常重要。没有它们，你将会遇到缺陷，并会花费宝贵的时间在这四个层次中调试以找到问题。如果你所有基于数据库的类都配备了持久化层的集成测试，你很少会发现自己需要为这方面的问题进行调试。

我们已经看到了费用报告类。接下来要检查的类是 Entity Framework Core 的映射配置，它由数据上下文类和一个映射类组成。数据上下文类如下所示：

```
using ClearMeasure.OnionDevOpsArchitecture.Core;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
namespace ClearMeasure.OnionDevOpsArchitecture.DataAccess.Mappings
{
public class DataContext : DbContext
{
private readonly IDataConfiguration _config;
public DataContext(IDataConfiguration config)
{
_config = config;
}
protected override void OnConfiguring(DbContextOptionsBuilder
optionsBuilder)
{
optionsBuilder.EnableSensitiveDataLogging();
var connectionString = _config.GetConnectionString();
optionsBuilder
.UseSqlServer(connectionString)
.ConfigureWarnings(warnings =>
warnings.
Throw(RelationalEventId.QueryClientEvaluationWarning));
base.OnConfiguring(optionsBuilder);
}
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
new ExpenseReportMap().Map(modelBuilder);
}
}
}
```

在我们的示例应用中，我们有一个聚合根，因此在 `OnModelCreating` 类中，我们包含了一个"Map"类。我们采用这种模式，这样当积累成百上千个映射实体时，每个实体都有自己的类，而不会使单一的 `DataContext` 类变得臃肿：

```
using System;
using ClearMeasure.OnionDevOpsArchitecture.Core.Model;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Microsoft.EntityFrameworkCore.ValueGeneration;
namespace ClearMeasure.OnionDevOpsArchitecture.DataAccess.Mappings
{
public class ExpenseReportMap : IEntityFrameworkMapping
{
public EntityTypeBuilder Map(ModelBuilder modelBuilder)
{
var mapping = modelBuilder.Entity();
mapping.UsePropertyAccessMode(PropertyAccessMode.Field);
mapping.HasKey(x => x.Id);
mapping.Property(x => x.Id).IsRequired()
.HasValueGenerator()
.ValueGeneratedOnAdd()
.HasDefaultValue(Guid.Empty);
mapping.Property(x => x.Number).IsRequired().HasMaxLength(10);
mapping.Property(x => x.Title).HasMaxLength(200);
mapping.Property(x => x.Description).HasMaxLength(4000);
mapping.Property(x => x.Status).HasMaxLength(3)
.HasConversion(status => status.Code
, s => ExpenseReportStatus.FromCode(s));
return mapping;
}
}
}
```

不依赖于容易变化的默认值，我们的映射类指定了如何映射每个属性。选择以这种方式显式地处理，也降低了开发人员理解逻辑的门槛。每个开发人员对`Entity Framework Core`默认行为的记忆程度都不同。我们的`ExpenseReport`表如下所示：

```sql
CREATE TABLE [dbo].[ExpenseReport] (
[Id]          UNIQUEIDENTIFIER NOT NULL,
[Number]      NVARCHAR (10)    NOT NULL,
[Title]       NVARCHAR (200)   NULL,
[Description] NVARCHAR (4000)  NULL,
[Status]      NCHAR (3)        NOT NULL
);
```