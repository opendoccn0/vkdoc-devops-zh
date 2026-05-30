# 其他脚本语言

虽然 Shell 脚本非常强大，并且几乎保证可以在任何地方运行，但你可能会发现自己处于不想使用 Shell 脚本或无法使用 Shell 脚本的情况。本书中介绍的这种模式的好处之一是，它可以应用于你希望使用的任何脚本语言。事实上，它甚至不一定是脚本语言！你可以使用任何语言实现相同的目标：例如，Golang 可能是一个不错的选择。

我们在本书中详细讨论了为什么我们选择 Shell 而不是其他语言。脚本语言是解释型而非编译型的；这带来了许多好处。例如，使用 Shell 允许我们几乎在任何 Linux 环境中毫无问题地运行。随着 Windows 环境中原生 Bash 的引入，Bash 将是另一个绝佳选择。这就是使脚本语言成为此模式绝佳选择的原因。

## 注意

Windows 10 是 Windows 中运行原生 Bash 所必需的。适用于 Linux 的 Windows 子系统允许你在没有虚拟机开销的情况下运行 Linux 环境。你可以通过以下链接了解更多信息：[`https://docs.microsoft.com/en-us/windows/wsl/about`](https://docs.microsoft.com/en-us/windows/wsl/about)。

使用像 Golang 或 C# 这样的编译型语言并非糟糕的选择，但它会引入额外的障碍。除了每次更改代码时需要重新编译之外，它还要求你安装运行时、处理版本问题以及解决特定于平台的问题。如果你需要从 Windows 环境切换到 Linux 环境，你需要为每个环境分别编译。如果你使用 Bash 脚本，则无需为此烦恼；只需拿起代码并更换操作系统即可。

我们已经详细探讨了 Shell 脚本。现在，让我们看看相同的示例，但使用其他语言。我们将基本上展示我们已经见过的每个阶段，但以另一种语言呈现。

### PowerShell

代码清单 5-1 展示了 PowerShell 中的构建阶段。

```
$application_type = application.type
switch ( $application_type )
{
java
{
mvn clean package
}
netcore
{
dotnet restore
dotnet build -c Release
}
node
{
npm install
}
default
{
Write-Host "Unable to build application type $application_type."
exit 1
}
}
Listing 5-1
PowerShell 构建阶段脚本
```

该脚本假设你已经解析了 JSON 配置文件，并且可以通过对象访问应用程序类型。代码清单 5-2 展示了测试阶段脚本。

```
$application_type = application.type
$test_path = test.path
switch ( $application_type )
{
java
{
mvn test
}
netcore
{
dotnet test $test_path
}
node
{
npm run test
}
default
{
Write-Host "Unable to test application type $application_type."
exit 1
}
}
Listing 5-2
PowerShell 单元测试阶段脚本
```

此时你应该会注意到一种熟悉的模式。即便使用 PowerShell，其中仍然保留了与 Shell 脚本相同的模式。与构建阶段一样，你的 JSON 配置文件已被解析，并可供脚本使用。代码清单 5-3 展示了归档阶段。

```
$registry = archive.registry
$namespace = archive.namespace
$repository = archive.repository
$image = "$registry/$namespace/$repository:latest"
docker login `
-u $DOCKER_USERNAME `
-p $DOCKER_PASSWORD `
$registry
docker build -t $image
docker push $image
Listing 5-3
PowerShell 归档阶段脚本
```

最后，代码清单 5-4 展示了部署阶段。

```
$registry = archive.registry
$namespace = archive.namespace
$repository = archive.repository
$image = "$registry/$namespace/$repository:latest"
docker run -dP $image
Listing 5-4
PowerShell 部署阶段脚本
```

真正令人惊叹的是 Shell 脚本与 PowerShell 之间的相似性。尽管它们是完全不同的脚本语言，但代码看起来几乎一模一样。这再次体现了规范的作用。通过保持代码精简并坚持每种语言的核心命令，你会发现脚本小巧、轻量，并且最终易于迁移到另一种语言。

PowerShell 可能并不是将流水线代码迁移到另一种语言的最佳示例。本书中我们使用在 Linux 环境中运行的 Shell 脚本。更实际的转换应该是迁移到一种比 Shell 更强大、但仍然非常适用于 Linux 的语言。那么现在，让我们看看用 Python 编写的这些脚本。

### Python

代码清单 5-5 展示了 Python 中的构建阶段。

```
application_type = application.type
if application_type == 'java':
subprocess.run(['mvn', 'clean', 'package'], check=True)
elif application_type == 'netcore':
subprocess.run(['dotnet', 'restore'], check=True)
subprocess.run(['dotnet', 'build', '-c', 'Release'], check=True)
elif application_type == 'node':
subprocess.run(['npm', 'install'], check=True)
else
raise Exception(f'Unable to build application type {application_type}.')
Listing 5-5
Python 构建阶段脚本
```

与 Shell 脚本和 PowerShell 脚本非常相似，我们只需确定应用程序类型，然后对每种语言执行标准构建命令。代码清单 5-6 展示了单元测试阶段。

> **注意**：这是一个精简后的 Python 脚本。它不包含所需的 shebang 或任何 `import` 语句。我们只关注脚本中的逻辑。此处展示的 Python 版本为 3.6。

```
application_type = application.type
test_path = test.path
if application_type == 'java':
subprocess.run(['mvn', 'test'], check=True)
elif application_type == 'netcore':
subprocess.run(['dotnet', 'test', test_path], check=True)
elif application_type == 'node':
subprocess.run(['npm', 'run', 'test'], check=True)
else
raise Exception(f'Unable to test application type {application_type}.')
Listing 5-6
Python 单元测试阶段脚本
```

到目前为止，这种模式的简洁与优雅已经充分体现。你已经见过 Shell、PowerShell，现在还有 Python。即使你不经常使用这些语言，只要遵循规范并保持简洁，代码就非常易读。更重要的是，当需要时，这些代码也非常易于移植。代码清单 5-7 展示了归档阶段。

```
registry = archive.registry
namespace = archive.namespace
repository = archive.repository
image = f'{registry}/{namespace}/{repository}:latest'
subprocess.run(['docker', 'login', registry,
'-u', docker_username, '-p', docker_password], check=True)
subprocess.run(['docker', 'build', '-t', image], check=True)
subprocess.run(['docker', 'push',  image], check=True)
```

**Listing 5-7** Python 归档阶段脚本

最后，代码清单 5-8 展示了部署阶段。

```
registry = archive.registry
namespace = archive.namespace
repository = archive.repository
image = f'{registry}/{namespace}/{repository}:latest'
subprocess.run(['docker', 'run', '-dP', image], check=True)
```

**Listing 5-8** Python 部署阶段脚本

现在想象一下，你的团队决定放弃所有 Shell、PowerShell 和 Python，想要使用 Golang！没问题，你可以说！此时，研究如何通过 Golang 执行命令并重写流水线，将是一项微不足道的任务。当然，这完全取决于你的流水线有多复杂。然而，通过坚持规范并避免大量“一次性”代码，这项任务会变得容易得多。

## 自定义脚本钩子

毫无疑问，通用流水线最重要的规则是严格遵守规范。规范是你的朋友，不要背离它们。它们是让通用流水线能够工作的唯一因素，没有例外。规范保证了公平的竞争环境，并确保所有应用程序每次都得到完全相同的处理。

这一点在将新语言接入流水线、调试以及添加新功能时都极具价值。毫无疑问，团队会来找你，要求（甚至期望）进行仅适用于他们应用程序的一次性修改。不要屈服于这些请求！起初这些修改可能看起来无害，你也乐意答应。但随着时间的推移，所有这些小调整会逐渐累积。Bug 开始悄然出现，诊断和修复问题也变得越来越困难。维护整个流水线的成本和工作量会急剧增加。而且别忘了，这里的修复可能会破坏那边另一个应用程序。

通过让所有开发团队遵守相同的规则，你确保了每个人得到相同的待遇，并且流水线保持高度稳定。这可能会让一些人不满，你也可能需要拒绝一些团队。如果一个团队有一个需要大量定制工作的应用程序，你可能只能说“抱歉，请构建你自己的流水线。”这就是通用流水线的现实。

然而，作为一个 DevOps 团队，你也不想过于死板。毕竟，开发团队是你的客户。我们想要的是让客户满意！那么，如果既想保持规范，又想给团队一些定制化的灵活性，我们有哪些选择呢？你可以为团队提供脚本钩子。

脚本钩子只是一个让团队能够通过脚本将其自定义功能注入流水线的机会。这是一种折衷方案，既能保持流水线干净，避免大量自定义逻辑，又能允许你的开发团队进行定制。让我们看看脚本钩子是什么样的，以及如何将它们整合到你的流水线中。

### 流水线前后钩子

自定义钩子的常见位置位于流水线的起点和终点。这允许开发团队定义在应用程序构建或部署前后要执行的自定义操作。一些常见的操作可能包括：

- 安装应用程序所需的任何自定义软件、插件、包等

- 执行新版本应用程序所需的任何清理操作

- 执行可能需要的任何数据迁移或清理

这些钩子的优点在于，虽然它们为开发团队提供了更大的灵活性，但对 DevOps 团队来说也相当容易实现。通过在流水线起点和终点提供钩子，只需运行开发团队提供的 Shell 脚本即可完成。图 5-1 说明了这一流程。

![../images/464323_1_En_5_Chapter/464323_1_En_5_Fig1_HTML.jpg](img/464323_1_En_5_Fig1_HTML.jpg)

*图 5-1 在流水线中实现前后脚本*

如图 5-1 所示，我们仍然在特定于语言的容器内运行。这方面没有任何变化。不过，现在你可以在流水线的起点和终点执行自定义脚本。在此场景下，开发团队需要在其代码仓库中提供一个包含脚本的目录。该目录和脚本的命名规范将为流水线标准化。假设有如下目录结构：

- 代码仓库

    - `/src`

    - `/pipeline_scripts`

        - `pre.sh`

        - `post.sh`

    - `/assets`

    - `/scripts`

    - `index.html`

这显然是一个简单的应用，但我们只关注其结构。在此场景下，有一个`pipeline_scripts`文件夹，其中包含开发者希望在流水线执行期间运行的任何 Shell 脚本。`pre.sh`在流水线开始时运行，`post.sh`在流水线结束时运行。这种命名规范允许任何开发团队包含自定义脚本。流水线只需在约定好的目录中查找，如果存在这些脚本，就会执行它们。

虽然此选项为开发团队提供了极大的灵活性，但其强大之处也正是其弱点。使用这种模式，DevOps 团队会放弃大量控制权。当开发团队刚开始使用此功能时，很多地方可能出错。幸运的是，脚本运行在容器内，该容器将在流水线执行结束时被销毁。这提供了良好的保护措施，并缓解了一些担忧。如果某个团队提交了错误的钩子脚本并破坏了流水线执行，我们只需丢弃容器并重试即可。这就是在容器化环境中运行的美妙之处。然而，在实现流水线钩子时，仍应遵循一些指导原则：

- *以最小权限运行自定义脚本*：流水线中会有许多阶段需要登录第三方系统或执行需要更高权限的操作。如果你自己编写代码并了解其行为，这没问题。但当运行自定义脚本时，挑战就来了。始终使用权限较少的低级别账户运行自定义脚本。你最不希望看到的是某个错误的脚本用管理员账户做出可怕的事情。

- *谁编写，谁负责*：在向团队提供此功能时，限制团队在自定义脚本出现问题时提供的支持数量至关重要。主要原因是，你很快就会成为并非你编写的脚本的支持团队。你必须立场坚定，告知团队：如果他们选择编写自定义脚本，就必须自己提供支持。你的职责是提供适当的日志记录，以便他们了解问题所在。

- *始终在容器内运行*：这些脚本很可能做一些改变环境、安装包等操作。你需要确保这些操作在容器内进行，以免影响你的平台或其他流水线执行。

- *不相信任何人，记录所有操作*：不要相信任何脚本是安全的。记住第一点，以更少的权限运行，并记录脚本所做的所有操作！

如果这份清单没有吓到你，那么是时候讨论将此模式更进一步，通过阶段钩子来实现。

### 阶段钩子

前后脚本钩子提供了大量功能。事实上，能对流水线执行方式拥有如此程度的控制力是很少见的。即使开发团队拥有大量流水线控制权，也是通过正常的工作流程来管理的。首先向 DevOps 团队提出功能请求，然后由他们实施更改。而通过使用阶段钩子，这个过程被颠覆了。

支持前后期钩子将鼓励团队在阶段级别添加更多自定义功能，而减少在前置和后置钩子中的自定义功能。常见的前后期钩子操作与前置和后置钩子操作类似。它们通常包括：

- 安装构建和单元测试所需的额外包

- 使用不同于 DevOps 团队当前支持的单元测试框架

- 运行额外的测试，然后合并测试覆盖率报告

与前后脚本一样，自定义阶段脚本会在每个阶段之前被拾取并运行，如图 5-2 所示。

![../images/464323_1_En_5_Chapter/464323_1_En_5_Fig2_HTML.jpg](img/464323_1_En_5_Fig2_HTML.jpg)

*图 5-2 注入构建和单元测试的自定义脚本*

在此场景下，我们向开发团队提供构建前和单元测试前的脚本钩子。这些将是钩子最常出现的位置。例如，不太可能需要为静态代码分析、安全扫描或部署添加任何类型的钩子。这些阶段是神圣不可侵犯的，不应被修改。然而，构建和单元测试是团队可能对自定义功能有合理需求的领域。与前后脚本一样，标准化是你的得力工具。应用仓库可能如下所示：

- 代码仓库

    - `/src`

    - `/pipeline_scripts`

        - `pre.sh`

        - `post.sh`

        - `pre-build.sh`

        - `pre-test.sh`

    - `/assets`

    - `/scripts`

    - `index.html`

这里的脚本命名很微妙但非常重要。通过给脚本加上`pre`前缀，向开发团队表明这只是一个构建前脚本。你仍然打算执行你的流水线代码，并且应该这样做。这些脚本并非旨在完全覆盖你的流水线代码，尽管如果你愿意，当然也可以这样做。然而，根据我们的经验，这样做会引发大量支持请求和流水线执行中断。

自定义脚本钩子实际上旨在为 DevOps 团队提供一些喘息空间。它允许你在受控的环境中，为开发团队提供扩展流水线能力以满足其需求的选择。如果操作得当，你可以让基于标准的流水线平稳运行，同时赋予开发团队灵活调整部分流水线以满足其特定需求的能力。

### 下一步该何去何从

现在你已经了解了如何通过`Docker`构建一个共享通用流水线。你看到了如何扩展其功能，为你所在的开发团队提供他们所需的全部功能，甚至更多。那么，你接下来该怎么做呢？

希望我们已经向你展示了一些可以实际应用到你自己流水线中的方法。即使你决定不立即全面重构你的流水线使其通用化，你可能也已经看到了一些能在日常工作中有所帮助的内容。本书的编写源于那些在这条道路上亲身实践过的人们的经验之谈。如果你决定着手构建真正通用的共享流水线，请记住以下这些建议：

- **标准、标准、还是标准**：我们对此简直就像复读机一样再三强调，但这的确是真理。通用流水线成功的唯一途径就是拥有明确定义的标准，并且只采用一种做事方式（例如，构建、测试等）。你在流水线中引入的定制化越多，维护和故障排查的难度就越大。

- **学会说“不”，而且要经常说**：开发团队总是会要求更多——新功能、定制化请求，以及针对他们团队或项目的特殊例外。你说“不”的次数必须多于说“行”的次数。通用流水线是为所有团队设计的，既然如此，它就必须是真正通用的。学会说“不”；这个词是你最好的朋友之一。

- **与团队进行充分沟通**：在构建和维护流水线的过程中，你需要不时地做出一些更改。有些改动很大，有些则微乎其微。与你的开发团队进行过度沟通是至关重要的。他们对自己的流水线寄予厚望，并且想知道发生了什么。即使是一个很小的改动，也要将其公之于众。确保每个人在你进行更改之前就提前知道未来会有什么变动。

现在，你已经准备好攻克通用流水线了。通过使用`Docker`并严格遵守标准，你可以提供一种与众不同的`CI/CD`体验。如果做得恰到好处，你不仅能够支持你的开发团队，甚至可能为整个组织提供支撑。如果有团队找上门来请求加入，请不要感到惊讶。拥抱变化，你和你的团队就能成就一番伟业。

## 索引

### A

- `Alpine` 容器

- `Angular 5` 应用：配置文件，使用`IntelliJ IDEA` CE 的`Dockerfile`

- `Artifact` 存储

- `ASP.NET Core` Web API：构建阶段，命令行，配置文件，部署，使用`IntelliJ IDEA` CE 的`Dockerfile`

### B

- `Bash`

- `Bypass` 单元测试

### C

- `CI/CD` 流水线

- `CircleCI` 账户：创建，授权项目，创建构建屏幕，配置文件，环境变量，`.NET Core` 项目重建，注册

- `Commercial off-the-shelf (COTS)`

### D

- `DevOps`

### E, F

- 端到端测试

- 企业级 `CI/CD` 流水线：部署，阶段

- 企业级 `CI/CD` 平台

  - `Circle CI`

  - 容器

  - `Docker` 构建

  - 安装 `.NET Core 1.0`

  - `.NET Core 2.0`

  - `Jenkins` ( *参见* `Jenkins`)

  - `.NET Core` 共享代码

  - Shell 脚本

  - `Travis CI`

### G, H

- 通用流水线：前置和后置流水线钩子，脚本钩子，阶段钩子，阶段，提示

- `Golang`

### I

- `IntelliJ IDEA` CE

### J, K

- `Jenkins`：配置，库，目录结构，`Docker` 插件，`vars` 文件夹

- `jq` 工具

### L

- 特定语言流水线：优势，构建步骤，`Angular` 通用流水线 `switch/case` 语句，代码复用，配置文件，`DevOps` 团队，微服务，Shell 脚本，UI，使用共享代码

- 许可证扫描

- 业务线 (LOBs)

### M, N, O

- 微服务：架构，`CI/CD` 流水线步骤，单体应用，带 UI 的双周发布周期

- 单体应用：跳过单元测试，`CI/CD` 流水线定义，流程，静态代码分析，部署流水线，部署流程设计，特性开发时间线，风险

- `MVC` 框架

- 质量流水线阶段

### P, Q, R

- 性能测试

- 流水线：归档阶段，构建阶段，克隆阶段，配置文件，部署阶段，运行测试阶段

- `Travis CI` ( *参见* `Travis CI`)

- `PowerShell`：归档阶段，构建阶段，部署阶段，单元测试阶段

- `Python`：归档阶段，构建阶段，部署阶段，单元测试阶段

### S

- 脚本钩子

- 安全扫描

- 共享流水线：优势，目标，标准

- Shell 脚本

- `Spring Boot` 应用：配置文件，`Dockerfile`，`Hello World` 消息，使用`IntelliJ IDEA` CE

- 阶段钩子

- 静态代码分析

### T, U, V, W, X, Y, Z

- `Travis CI`：账户创建，配置文件，环境变量，`.NET Core` 示例仓库，运行流水线，注册流程，触发构建