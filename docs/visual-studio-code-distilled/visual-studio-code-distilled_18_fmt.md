# 8. 自动化任务

当谈论 Visual Studio Code 时，你经常会听到它不仅仅是一个简单的代码编辑器。这确实如此，原因在于它允许通过运行外部工具来执行诸如编译和测试代码等操作。在本章中，你将学习 Code 如何通过任务来执行外部程序，包括了解现有任务和配置自定义任务。为了运行本章提供的示例，你需要以下软件：

*   `Node.js`，一个基于 Chrome JavaScript 引擎的免费开源 JavaScript 运行时，可从 [`nodejs.org`](https://nodejs.org) 下载

*   TypeScript 编译器（`tsc`），你可以通过以下命令使用 `Node.js` 命令行进行安装：

```
> npm install -g typescript
```

使用 `Node.js` 和 TypeScript 将帮助你避免对操作系统和专有开发环境的依赖。显然，本章讨论的所有主题也适用于其他语言和平台。对于最后一个关于 Windows 上 MSBuild 任务的示例，你需要的是 Microsoft Visual Studio 2017。Community 版本可在 [www.visualstudio.com](http://www.visualstudio.com) 免费获取。

### 注意

如果你使用过最初的 Visual Studio Code 版本，了解任务处理方式已经改变对你来说很重要。如果是这种情况，你可能希望阅读针对使用旧版本编写的任务迁移到最新版本的指南：[`code.visualstudio.com/docs/editor/tasks#_convert-from-010-to-200`](https://code.visualstudio.com/docs/editor/tasks#_convert-from-010-to-200)。

## 理解任务

从核心上讲，Visual Studio Code 是一个以代码为中心的工具，因此它通常需要执行外部程序来完成属于应用程序生命周期一部分的操作，例如编译、调试和测试。

在 Visual Studio Code 的术语中，在应用程序生命周期流程中与外部程序集成称为一个*任务*。运行任务不仅意味着执行外部程序，还意味着获取外部程序的输出并将其以最方便的方式显示在用户界面中。

### 注意

任务仅适用于文件夹，而不适用于单个代码文件。

任务本质上是一组使用 JSON 符号表示的指令和属性，存储在名为 `tasks.json` 的特殊文件中。如果 VS Code 能够检测到文件夹内项目或源代码的类型，则并不总是需要 `tasks.json` 文件，VS Code 会为你完成所有工作。如果它无法检测到项目或源代码的类型，或者你对任务的默认设置不满意，它会在当前文件夹下生成一个名为 `.vscode` 的隐藏子文件夹，并在此文件夹内生成一个 `tasks.json` 文件。如果 VS Code 能够检测到文件夹内项目或源代码的类型，它还会用适当的信息预先填充 `tasks.json` 的内容，否则你将需要手动配置 `tasks.json`。为了更好地理解，我将解释 VS Code 可以检测到并为你配置的任务，然后讨论如何手动创建和配置任务。

### 任务类型

一个源代码文件夹可用的任务类型数量没有限制，但最常见的有以下几种：

*   *构建任务*：构建任务被配置为将源代码、资源文件、元数据和资源编译成二进制或可执行文件，例如库或程序。

*   *测试任务*：测试任务被配置为在源代码中运行单元测试。

*   *监视任务*：监视任务以所谓的监视模式启动编译器。在此模式下，编译器始终监视上次构建后任何未解析文件的变化，并在每次保存时重新编译它们。

Visual Studio Code 提供了执行构建任务的内置快捷键。当添加新任务时，VS Code 会自动更新自身以提供新任务的快捷键。此外，你可以区分相同类型的任务。例如，你可以有一个默认的构建任务和其他仅在特定情况下才能执行的自定义构建任务。

### 运行与管理任务

在实践中理解任务的首要方法是运行现有的、预配置好的任务。为简单起见，请启动 Visual Studio Code 并打开一个名为 `simple` 的项目文件夹。该文件夹来自您之前从 GitHub 上的 TypeScript 示例仓库 (`https://github.com/Microsoft/TypeScriptSamples`) 下载的示例合集。

Visual Studio Code 会自动将其识别为 TypeScript 项目，因此会预先配置一些任务（在下一节中，我会提供关于任务自动检测的更多细节）。现在，打开**终端**菜单。如图 8-1 所示，您可以看到其中包含几个与任务相关的命令。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig1_HTML.jpg](img/474995_1_En_8_Fig1_HTML.jpg)

图 8-1：终端菜单中用于运行和管理任务的命令

表 8-1 对每个命令进行了说明。

**表 8-1：** 任务执行与管理命令

| 命令 | 描述 |
| --- | --- |
| `Run Task` | 在命令面板中显示可用任务列表，并运行选定的任务。 |
| `Run Build Task` | 运行默认的、预配置的构建任务（如果有的话）。 |
| `Terminate Task` | 强制停止一个任务。 |
| `Restart Running Task` | 重新启动当前正在运行的任务。 |
| `Show Running Task` | 在终端面板中显示当前正在运行任务的输出。 |
| `Configure Tasks` | 在命令面板中显示可用任务列表，并允许在 `tasks.json` 文件编辑器中编辑选定的任务。 |
| `Configure Default Build Task` | 在命令面板中显示可用任务列表，并允许选择将用作构建任务的任务。 |

如果您选择 `Run Task`，VS Code 将打开命令面板，显示可用的任务列表，如图 8-2 所示。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig2_HTML.jpg](img/474995_1_En_8_Fig2_HTML.jpg)

图 8-2：从命令面板运行任务

如您所见，这里有两个任务：`tsc build` 和 `tsc watch`，两者都指向 `tsconfig.json` 项目文件。这意味着任何一个任务都会针对指定的文件运行。`tsc` 是 TypeScript 命令行编译器的名称，而 `build` 和 `watch` 是两个预配置的任务，其描述已经在前文给出。如果您选择 `tsc build`，Visual Studio Code 将启动 `tsc` 编译器，并将 TypeScript 代码编译为 JavaScript 代码，如图 8-3 所示。

> **注意：** 对于 TypeScript，构建任务会将 TypeScript 代码编译为 JavaScript 代码。对于其他语言，构建任务会从源代码生成二进制文件。更一般地说，构建任务会根据不同语言，从编译过程中产生预期的输出。此外，可用任务列表会根据您正在处理的项目或文件夹类型而变化。例如，对于 .NET Core 项目，只有一个名为 `build` 的任务可用。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig3_HTML.jpg](img/474995_1_En_8_Fig3_HTML.jpg)

图 8-3：执行构建任务

终端面板会显示任务执行的进度和结果。在此示例中，任务的结果还体现在生成了 `.js` 文件和 `.js.map` 文件，这些文件现在在资源管理器中可见。您可以使用 `Terminate Task` 和 `Restart Running Task` 命令分别停止和重启任务，这两个命令都在表 8-1 中描述。现在假设出现了一个严重错误，导致构建任务无法成功完成。为演示起见，从 `simple.ts` 文件的代码中移除一个右大括号，然后再次运行构建任务。此时，Visual Studio Code 会在终端面板中显示来自 `tsc` 工具的详细日志，如图 8-4 所示，其中描述了错误及其所涉及的代码行。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig4_HTML.jpg](img/474995_1_En_8_Fig4_HTML.jpg)

图 8-4：Visual Studio Code 以便捷方式显示外部工具的输出

在真实世界中，这种错误可能不会发生，因为您有“问题”面板，并且代码编辑器中的红色波浪线也会高亮显示错误。但这实际上是一个示例，展示了 Visual Studio Code 如何与外部工具集成，并直接在终端面板中显示其输出，从而帮助您利用最详细的信息解决问题。

### 默认构建任务

由于构建源代码是最常用的任务，Visual Studio Code 在终端菜单中提供了一个内置快捷键来运行此任务，称为 `Run Build Task`（Windows 上为 `Ctrl+Shift+B`，macOS 上为 `⇧+⌘+B`）。但是，您首先需要设置一个默认的构建任务，否则 `Run Build Task` 命令的行为将与 `Run Task` 命令相同。

为此，请选择**终端** ➤ **配置默认生成任务**。当命令面板出现时，选择您要设置为默认构建任务的任务，在本例中选择 `tsc build`。完成此操作后，Visual Studio Code 实际上正在更改其默认配置，因此会在 `.vscode` 文件夹下生成一个新的 `tasks.json` 文件，并在新的编辑器窗口中打开该文件。`tasks.json` 文件的内容和结构将在本章稍后讨论，所以现在让我们专注于新的默认构建任务。如果您现在选择**终端** ➤ **运行生成任务**，或使用键盘快捷键，您会看到默认的构建任务得以执行，而无需每次都从命令面板中指定。

### 自动检测的任务

Visual Studio Code 可以自动检测以下环境对应的任务：Grunt、Gulp、Jake 和 Node.js。自动检测任务意味着 Visual Studio Code 能够分析为上述任一平台构建的项目，并生成相应的任务，而无需创建自定义任务。图 8-5 展示了一个基于 Visual Studio Code 的 Node 调试器扩展的示例，其源代码可在 `https://github.com/Microsoft/vscode-node-debug` 获取。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig5_HTML.jpg](img/474995_1_En_8_Fig5_HTML.jpg)

图 8-5：自动检测的任务

此扩展的源代码由 JavaScript 和 TypeScript 文件组成，并构建在 Node.js 运行时之上。因此，Visual Studio Code 能够检测到多个与此类项目配合良好的任务，包括运行 `npm`（Node.js 的命令行工具）和 `tsc` TypeScript 编译器的任务。

自动检测的任务非常有用，因为它们可以在任务自动化方面节省大量时间。然而，很多时候您可能会有现有任务无法满足的需求，因此您需要进行自己的自定义设置。

> **注意：** 为了自动检测任务，在后台 VS Code 需要安装特定的环境。例如，仅当安装了 Node.js 时，VS Code 才能自动检测基于其的任务；类似地，仅当安装了 Gulp 时，它才能自动检测基于 Gulp 的任务，依此类推。

### 配置任务

当 Visual Studio Code 无法自动检测某个文件夹的任务，或者自动检测无法满足您的需求时，您可以通过编辑 `tasks.json` 文件来创建和配置自定义任务。在本节中，我将通过两个示例帮助您理解如何配置自己的任务。

更具体地说，我将解释如何使用 OmniPascal 扩展和 Free Pascal 编译器（适用于所有操作系统）来编译 Pascal 源代码文件，以及如何通过调用 `MSBuild.exe` 编译器在 Windows 上基于完整的 .NET Framework 构建 Visual Studio 解决方案。

为了完成这两个示例，您需要以下内容：

- Visual Studio Code 的 OmniPascal 语言扩展，可通过扩展面板下载。该扩展有助于启用 Pascal 语法高亮和代码导航，不过即使没有它，您仍然可以编译源文件。

- Free Pascal 编译器，它包含了使用 Pascal 开发应用程序所需的一切，并提供了一个免费的命令行编译器。Free Pascal 适用于 Windows、macOS、Linux 和其他系统，可以从 [`www.freepascal.org`](http://www.freepascal.org) 下载。

- 仅在 Windows 上，下载最新版本的 .NET Framework（撰写本文时为 4.7.2），其中包含 `MSBuild.exe` 工具。

让我们从基于 Pascal 语言的示例开始。

#### 第一个示例：编译 Pascal 源代码

在本节中，我将解释如何创建一个自定义任务，该任务允许通过从 VS Code 调用 Free Pascal 命令行编译器来编译 Pascal 源代码文件。假设您已经按照前文所述下载并安装了所需的软件，请在磁盘上找到 Free Pascal 的安装文件夹（通常是 `/FPC/版本号`），然后打开 **examples** 文件夹。在 Visual Studio Code 中，打开一个包含某些 Pascal 源代码的文件夹。我将使用一个名为 `fcl-json` 的文件夹。

图 8-6 展示了 Visual Studio Code 在当前打开 Pascal 源文件时的样子。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig6_HTML.jpg](img/474995_1_En_8_Fig6_HTML.jpg)

图 8-6  

编辑 Pascal 源代码

之前安装的 OmniPascal 扩展启用了语法着色和其他常见的编辑功能。现在设想您想通过调用 Free Pascal 命令行编译器将源代码编译成可执行的二进制文件。这可以通过创建一个自定义任务来实现。请按照以下步骤创建一个新的 `tasks.json` 文件并设置自定义任务：

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig8_HTML.jpg](img/474995_1_En_8_Fig8_HTML.jpg)

图 8-8  

选择任务模板

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig7_HTML.jpg](img/474995_1_En_8_Fig7_HTML.jpg)

图 8-7  

从头开始创建一个新任务

1. **选择 终端 ➤ 配置任务**：当命令面板出现并要求选择要配置的任务时，选择 **从模板创建 tasks.json**（见图 8-7）。此时还没有现成的任务可供配置，因此您唯一能做的就是创建一个新的 `tasks.json` 文件。

2. 命令面板现在将显示可用任务模板的列表：**MSBuild**、**maven**、**.NET Core** 和 **其他**（见图 8-8）。选择 **其他** 来创建一个独立于其他系统的新任务。

Visual Studio Code 会生成一个名为 `.vscode` 的子文件夹，并在该文件夹内生成一个新的 `tasks.json` 文件，其内容目前如下：

```
{
// 参见 https://go.microsoft.com/fwlink/?LinkId=733558
// 获取关于 tasks.json 格式的文档
"version": "2.0.0",
"tasks": [
{
"label": "echo",
"type": "shell",
"command": "echo Hello"
}
]
}
```

这个 JSON 文件的核心节点是一个名为 `tasks` 的数组。它包含一个任务列表，对于每个任务，您可以指定 VS Code 在命令面板中显示该任务时使用的文本（`label`）、任务类型（`type`）以及将要执行的外部程序（`command`）。另一个名为 `args` 的 JSON 属性允许为您调用的程序指定命令行参数。支持的 JSON 属性列表见表 8-2，稍后本章将有讨论。不过如果您等不及，可以快速查看该表格然后再回到这里。现在假设您想创建一个构建任务，按照惯例，这是用于编译源代码的任务类型。这可以通过如下修改 `tasks.json` 来实现：

```
{
// 参见 https://go.microsoft.com/fwlink/?LinkId=733558
// 获取关于 tasks.json 格式的文档
"version": "2.0.0",
"tasks": [
{
"label": "build",
"type": "shell",
"command": "fpc",
"args": ["${file}"]
}
]
}
```

关键点如下：

- `label` 属性值现在为 `build`，这样该任务就被明确地视为构建任务。

- `type` 属性值为 `shell`，表示它将由操作系统的 shell 执行。

- `command` 属性值为 `fpc`，这是 Free Pascal 编译器的文件名。

- `args` 属性值是一个命令行参数数组，将被传递给外部程序；在本例中只有一个参数，即当前活动源文件，由 `${file}` 变量表示。

### 注意事项

一般而言，仅当外部程序的路径已注册到操作系统环境变量（例如 Windows 上的 `PATH`）中时，才无需指定其完整路径即可调用它。对于 Free Pascal，安装程序会负责注册程序路径，但请记得检查其他程序的环境变量。

你当然可以指定要编译文件的名称，但使用变量会更加灵活，这样你就可以直接编译代码编辑器中当前处于活动状态的任何文件。除了 `tasks.json` 中的属性外，稍后还会讨论变量，并将在表 8-3 中进行总结。请注意 IntelliSense 如何帮助你找到 `tasks.json` 中的相应属性，如图 8-9 所示。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig9_HTML.jpg](img/474995_1_En_8_Fig9_HTML.jpg)

图 8-9：IntelliSense 帮助定义任务属性

保存并关闭 `tasks.json`，然后打开一个 Pascal 源文件。现在你可以运行新创建的构建任务。选择**终端** ➤ **运行任务**，然后从命令面板中选择**构建**任务（见图 8-10）。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig10_HTML.jpg](img/474995_1_En_8_Fig10_HTML.jpg)

图 8-10：选择新任务

此时，VS Code 会询问你要如何处理在执行外部程序时遇到的任何问题，以便它们能够显示在“问题”面板中。检测程序输出中的问题是所谓问题匹配器（problem matcher）的工作。这是一个更复杂的话题，将在专门的章节中讨论。现在，请选择**继续而不扫描任务输出**（见图 8-11）。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig11_HTML.jpg](img/474995_1_En_8_Fig11_HTML.jpg)

图 8-11：选择问题匹配器

Free Pascal 编译器将在终端面板中执行，你还可以在那里看到程序输出，如图 8-12 所示。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig12_HTML.jpg](img/474995_1_En_8_Fig12_HTML.jpg)

图 8-12：执行 Free Pascal 编译器

如果执行成功，你将在源代码文件夹中找到一个新的二进制文件。如果执行失败，终端面板中显示的编译器输出将帮助你理解问题所在。在进入第二个示例之前，我将进一步解释默认任务、任务模板、`tasks.json` 中的 JSON 属性以及变量。

### 多任务与默认构建任务

`tasks.json` 可以定义多个任务。在本章开头，我提到常见任务包括构建和测试，但你可能希望实现多个特定于你的场景的任务。例如，假设你想使用 Free Pascal 编译器来构建 Delphi 源代码文件。

Free Pascal 命令行编译器提供了 `-Mdelphi` 选项，可以启用基于 Delphi 兼容模式的编译。因此，你可以如下修改 `tasks.json`：

```json
{
    // 参见 https://go.microsoft.com/fwlink/?LinkId=733558
    // 了解 tasks.json 格式的文档
    "version": "2.0.0",
    "tasks": [
        {
            "label": "构建",
            "type": "shell",
            "command": "fpc",
            "args": ["${file}"]
        },
        {
            "label": "Delphi 构建",
            "type": "shell",
            "command": "fpc",
            "args": ["${file}", "-Mdelphi"]
        }
    ]
}
```

如你所见，`tasks` 数组中有一个名为 `Delphi 构建` 的新自定义任务，它仍然在当前活动文件上调用 Free Pascal 编译器，但 `-Mdelphi` 选项作为命令行参数传递。现在，如果你再次选择**终端** ➤ **运行任务**，你将在命令面板中看到这两个任务，如图 8-13 所示。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig13_HTML.jpg](img/474995_1_En_8_Fig13_HTML.jpg)

图 8-13：所有已定义的任务都会显示在命令面板中

拥有多个构建任务，甚至多个同类型任务是很常见的，但在大多数情况下，你通常会运行同一个任务，而将其他任务保留用于非常特殊的情况。与当前示例相关，你通常构建 Pascal 源文件，偶尔构建 Delphi 源文件，因此一个便捷的选择是为 Pascal 文件配置一个默认构建任务。正如你在之前的“默认构建任务”部分所学到的，这可以通过以下步骤轻松完成：

1. 选择**终端** ➤ **配置默认构建任务**。
2. 在命令面板中，选择之前定义的**构建**任务。
3. 在 Pascal 源文件处于活动状态时，选择**终端** ➤ **运行构建任务**，或按系统的键盘快捷键。

该命令将自动启动默认构建任务，无需每次都手动选择任务。

### 理解 `tasks.json` 属性和替换变量

有许多属性可用于自定义任务。表 8-2 提供了自定义任务中常用属性的概览。

**表 8-2** 任务自定义的可用属性

| 属性名称 | 描述 |
| --- | --- |
| `label` | 用于标识任务的字符串（例如，在命令面板中）。 |
| `type` | 表示任务类型。对于自定义任务，支持的值有 `shell` 和 `process`。使用 `shell` 时，命令被解释为 shell 命令（例如 `bash`、`cmd` 或 `PowerShell`）。使用 `process` 时，命令被解释为要执行的进程。 |
| `command` | 要执行的命令或外部程序。 |
| `args` | 要传递给命令的命令行参数数组。 |
| `windows` | 允许指定特定于 Windows 操作系统的任务属性。 |
| `osx` | 允许指定特定于 macOS 的任务属性。 |
| `linux` | 允许指定特定于 Linux 及其发行版的任务属性。 |
| `group` | 允许定义任务组并指定任务属于哪个组。 |
| `presentation` | 定义 Visual Studio Code 如何在用户界面中处理任务输出（参见以下示例）。 |
| `options` | 允许提供关于 `cwd`（当前工作目录）、`env`（环境变量）和 `shell`（默认 shell）选项的自定义值。 |

`windows`、`osx` 和 `linux` 属性将在下一节中单独讨论。`group` 属性允许按类别对任务进行分组。例如，如果你考虑之前创建的两个多个任务，它们都与构建代码有关，那么它们可以被分到一个名为 **build** 的类别中。这可以通过如下修改 `tasks.json` 来实现：

```json
{
    // 参见 https://go.microsoft.com/fwlink/?LinkId=733558
    // 了解 tasks.json 格式的文档
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "args": ["${file}"],
            "group": "build"
        },
        {
            "label": "Delphi build",
            "type": "shell",
            "command": "fpc",
            "args": ["${file}", "-Mdelphi"],
            "group": "build"
        }
    ]
}
```

注意 IntelliSense 如何显示 `group` 属性内建支持的值（参见图 8-14）。

**图 8-14** IntelliSense 帮助处理分组

注意你还可以为组中的单个任务指定额外的值。例如，如果你想将某个任务设置为组中的默认任务，可以按如下方式修改 JSON：

```json
"group": {
    "kind": "build",
    "isDefault": true
}
```

`kind` 属性表示组名，`isDefault` 属性不言自明。你还可以通过 `presentation` 属性自定义 VS Code 处理任务输出的方式。当你输入 `presentation` 然后按回车键时，IntelliSense 会添加一些带有默认值的键/值对，如下所示：

```json
"presentation": {
    "echo": true,
    "reveal": "always",
    "focus": false,
    "panel": "shared",
    "showReuseMessage": true
}
```

以下是每个键及其值的说明：

- `echo` 可以是 `true` 或 `false`，指定任务输出是否实际写入终端面板。

- `reveal` 可以是 `always`、`never` 或 `silent`，指定运行任务的终端面板应始终可见、从不可见，还是仅在未指定问题匹配器且发生某些错误时可见。

- `focus` 可以是 `true` 或 `false`，指定任务运行时终端面板是否应获取焦点。

- `panel` 可以是 `shared`、`dedicated` 或 `new`，指定终端实例是在任务之间共享，还是必须专用于当前任务，或者每次运行任务时是否应创建新实例。

- `showReuseMessage` 可以是 `true` 或 `false`，指定是否应显示消息，告知终端面板将被任务重用，因此用户可以将其关闭。

你之前片段中看到的值是默认值。如果是默认值，则可以省略某个键。例如，以下代码演示了如何在每次运行时创建一个新的终端面板，而不显示重用消息：

```json
"presentation": {
"panel": "new",
"showReuseMessage": false
}
```

其他值可以省略，因为我们接受前面文本中看到的默认值。

#### 注意

支持的属性列表要长得多，但大多数不常用。如果你想更深入地了解可用属性的完整列表，可以查看 `tasks.json` 模式，该模式提供了关于每个属性的详细注释，可在 [`https://code.visualstudio.com/docs/editor/tasks-appendix`](https://code.visualstudio.com/docs/editor/tasks-appendix) 获取。

Visual Studio Code 还提供了几个预定义变量，你可以用它们代替常规字符串，这些变量对于在执行命令时表示文件或文件夹名称非常有用。表 8-3 提供了支持的变量概览。

**表 8-3** 支持的替换变量

| 变量 | 描述 |

| --- | --- |

| `${workspaceFolder}` | 表示当前打开的文件夹的路径。 |

| `${workspaceFolderBasename}` | 表示当前打开的文件夹的路径，不带任何斜杠。 |

| `${file}` | 活动的代码文件。 |

| `${relativeFile}` | 相对于 `${workspaceFolder}` 的活动代码文件。 |

| `${fileBasename}` | 活动代码文件的基本名称。 |

| `${fileBasenameNoExtension}` | 活动代码文件的基本名称，不含扩展名。 |

| `${fileDirname}` | 包含活动代码文件的目录名称。 |

| `${fileExtname}` | 活动代码文件的文件扩展名。 |

| `${cwd}` | 任务的当前工作目录。 |

| `${lineNumber}` | 活动文件中当前选中的行号。 |

| `${selectedText}` | 活动文件中当前选中的文本。 |

| `${env.VARIABLENAME}` | 引用环境变量，例如 `${env.PATH}`。 |

当你运行一个在项目/文件夹级别工作，或者针对你无法预测或不想硬编码的文件名的任务时，使用变量非常常见。你可以查看变量文档以获取更多详细信息，地址为 [`https://code.visualstudio.com/docs/editor/variables-reference`](https://code.visualstudio.com/docs/editor/variables-reference)。

### 操作系统特定属性

有时你可能需要根据操作系统提供不同的任务属性值。在 Visual Studio Code 中，你可以使用 `windows`、`osx` 和 `linux` 属性，根据目标系统指定属性的不同值。

例如，以下 `tasks.json` 实现展示了如何为 Windows 和 Linux 显式指定外部工具的路径（机器上的目录名称可能不同）：

```json
{
// 参见 https://go.microsoft.com/fwlink/?LinkId=733558
// 了解 tasks.json 格式的文档
"version": "2.0.0",
"tasks": [
{
"label": "build",
"type": "shell",
"args": ["${file}"],
"windows": {
"command": "C:\\Program Files\\FPC\\fpc.exe"
},
"linux": {
"command": "/usr/bin/fpc"
}
}
]
}
```

更具体地说，你需要将感兴趣的属性移到操作系统属性下，并提供所需的值。在前面的代码中，`command` 属性已从顶层移到了 `windows` 和 `linux` 属性节点下。所有支持的属性都可以有不同的值，而不仅仅是 `command`。

### 复用现有任务模板

在之前关于编译 Pascal 源代码的示例中，你已经了解了如何从头开始创建自定义任务。然而，在某些特定场景下，你可以利用现有的任务模板，这些模板包含预先配置好的 `tasks.json` 文件，能够直接与特定命令和设置协同工作。

任务模板的列表会因你安装的扩展而异，但假设你只安装了 C# 扩展，那么你的列表应如图 8-8 所示。第一个模板名为 **MSBuild**，它会生成如下所示的 `tasks.json` 文件：

```json
{
// 参见 https://go.microsoft.com/fwlink/?LinkId=733558
// 了解 tasks.json 格式的文档
"version": "2.0.0",
"tasks": [
{
"label": "build",
"type": "shell",
"command": "msbuild",
"args": [
// 让 msbuild 为文件名生成完整路径。
"/property:GenerateFullPaths=true",
"/t:build"
],
"group": "build",
"presentation": {
// 仅在发生未识别的错误时才显示输出。
"reveal": "silent"
},
// 使用标准的 MS 编译器模式来检测错误、警告和信息
"problemMatcher": "$msCompile"
}
]
}
```

如果你想在 VS Code 中处理 Microsoft Visual Studio 解决方案，这个模板会非常有用，下一小节将介绍一个更具体的示例。值得一提的是，这个模板的加入主要考虑的是 C# 解决方案（例如 Web 应用程序和 Xamarin 项目），但 MSBuild 能构建任何类型的解决方案，因此它可以用于不同的目的。

第二个模板名为 **Maven**，专门用于同名的 Java 构建自动化工具。该模板会生成如下所示的 `tasks.json` 文件：

```json
{
// 参见 https://go.microsoft.com/fwlink/?LinkId=733558
// 了解 tasks.json 格式的文档
"version": "2.0.0",
"tasks": [
{
"label": "verify",
"type": "shell",
"command": "mvn -B verify",
"group": "build"
},
{
"label": "test",
"type": "shell",
"command": "mvn -B test",
"group": "test"
}
]
}
```

显然，你的机器上必须安装 Maven（你可以在 [`https://maven.apache.org`](https://maven.apache.org) 找到它）。第三个模板名为 **.NET Core**，顾名思义，它会生成一个专门用于自动化构建 .NET Core 项目的 `tasks.json` 文件。其配置如下所示：

```json
{
// 参见 https://go.microsoft.com/fwlink/?LinkId=733558
// 了解 tasks.json 格式的文档
"version": "2.0.0",
"tasks": [
{
"label": "build",
"command": "dotnet build",
"type": "shell",
"group": "build",
"presentation": {
"reveal": "silent"
},
"problemMatcher": "$msCompile"
}
]
}
```

在这里，命令并非 `MSBuild`，而是 `dotnet`。这些模板之所以有用，至少有两个原因：

*   它们为目标类型的项目提供了现成的配置，你可能只需要进行少量调整。

*   它们提供了完整的任务结构，你只需替换命令和目标，并可选择性地替换展示设置和问题匹配器。

接下来，你将看到一个基于 MSBuild 任务模板的示例。

### 第二个示例：构建 MSBuild 解决方案（仅限 Windows）

自 2002 年 .NET Framework 首次发布以来，`MSBuild` 就一直是微软的构建引擎。它是一个非常强大的工具，因为它可以毫不费力地构建 Visual Studio 解决方案。因此，一个非常实用的功能就是在 Visual Studio Code 中编译你的解决方案和项目。

你可以配置一个任务来运行 `MSBuild.exe`，即 Visual Studio 使用的构建引擎。在下一个示例中，你将看到如何编译一个由基于 Windows Presentation Foundation (WPF) 的 Visual Basic 项目组成的 MSBuild 解决方案，当然，所有步骤也适用于任何 `.sln` 文件和支持的语言。如果你没有这样的项目，可以在 Visual Studio 2017 中创建一个以 Visual Basic 为语言的空白 WPF 项目。无需编写代码，因为重点在于项目类型。保存项目，然后在 VS Code 中打开项目文件夹。

在配置任务之前，值得一提的是，默认情况下，`MSBuild` 路径并未注册到 Windows 的环境变量中，因此你有两种备选方案：

*   通过 **控制面板** ➤ **系统** ➤ **高级系统设置** ➤ **环境变量**，将 `MSBuild` 目录添加到 `PATH` 环境变量中。

*   在 `tasks.json` 中指定 `MSBuild` 的完整路径名。这是最快捷的方式，也是我将采用的方法。

选择 **终端** ➤ **配置任务**。从模板列表中选择 **MSBuild** 模板。创建好 `tasks.json` 后，按如下方式更改 `command` 属性的值，同时将 `Enterprise` 替换为你机器上安装的 Visual Studio 版本名称，例如：

```
"command": "C:\\Program Files (x86)\\Microsoft Visual Studio\\2017\\Enterprise\\MSBuild\\15.0\\Bin\\msbuild"
```

另外，为了演示目的，将 `reveal` 属性的值从 `never` 改为 `always`，这样你就可以在终端面板中看到 `MSBuild` 的输出。现在，如果你选择 **终端** ➤ **运行任务**，然后选择预配置的构建任务，`MSBuild` 就会启动并构建解决方案，如图 8-15 所示。

![../images/474995_1_En_8_Chapter/474995_1_En_8_Fig15_HTML.jpg](img/474995_1_En_8_Fig15_HTML.jpg)

*图 8-15*

使用 `MSBuild` 任务编译用 Visual Basic 编写的 WPF 项目

预配置的 `MSBuild` 任务使用 `$msCompile` 问题匹配器来检测构建输出中与 C# 和 Visual Basic 相关的问题，以便它们能够以方便的方式呈现在用户界面中。接下来，让我们再详细讨论一下问题匹配器。

#### 理解问题匹配器

问题匹配器会扫描任务输出文本，查找已知的警告或错误字符串，并在编辑器和"问题"面板中内联报告这些信息。Visual Studio Code 内置了多个问题匹配器，支持 TypeScript、JSHint、ESLint、Go、C#、Visual Basic、Lessc 和 Node Sass（参见 [`https://code.visualstudio.com/docs/editor/tasks#_processing-task-output-with-problem-matchers`](https://code.visualstudio.com/docs/editor/tasks#_processing-task-output-with-problem-matchers)）。

内置问题匹配器非常有用，因为对于上述环境，VS Code 可以在"问题"面板中展示构建时出现的问题，同时也能在代码编辑器中高亮显示导致问题的代码行。

你还可以定义自定义问题匹配器来扫描外部程序的输出。例如，用于扫描 Free Pascal 编译器的问题匹配器可能如下所示：

```
"problemMatcher": {
"owner": "external",
"fileLocation": ["relative", "${workspaceRoot}"],
"pattern": {
"regexp": "((([A-Za-z]):\\\\(?:[^\\/:*?\\\"|\\r\\n]+\\\\)*)?[^\\/\\s\\(:*?\\\"|\\r\\n]*)\\((\\d+)\\):\\s.*(fatal|error|warning|hint)\\s(.*):\\s(.*)",
// 第一个匹配组匹配相对路径的文件名。
"file": 1,
// 第二个匹配组匹配问题所在的行号。
"line": 2,
// 第三个匹配组匹配问题所在的列号。
"column": 3,
// 第四个匹配组匹配问题的严重级别。可以忽略，此时所有问题都将被视为错误。
"severity": 4,
// 第五个匹配组匹配消息内容。
"message": 5
}
```

`owner` 属性代表语言服务，在此例中为 `external`，但在 C++ 项目中它可能是 `cpp`。但最重要的属性是 `pattern`，你需要在此指定一个正则表达式（`regexp`）来匹配外部程序发送的错误字符串。另外请注意，借助注释，可以看到匹配组是如何按目标分组的。构建问题匹配器可能比较棘手，已超出本书的讨论范围，因此我建议你阅读官方文档：[`https://code.visualstudio.com/docs/editor/tasks#_processing-task-output-with-problem-matchers`](https://code.visualstudio.com/docs/editor/tasks#_processing-task-output-with-problem-matchers)。

### 使用默认程序运行文件

如果在 VS Code 中编辑的文件类型与操作系统关联，则无需创建自定义任务即可运行它。例如，Windows 中的批处理程序（`.bat`）或 macOS 中的 shell 脚本文件（`.sh`）只需点击**终端** ➤ **运行活动文件**即可运行。

文件名将被传递给系统当前的终端程序（Windows 上为 PowerShell，Linux 和 macOS 上为 bash），以便操作系统尝试使用与该文件扩展名关联的程序（如果有）打开该文件。对于批处理或 shell 脚本文件，操作系统将执行该文件。输出将显示在"终端"面板中。

### 注意

只有操作系统或命令行工具的输出才会被重定向到"终端"面板。例如，如果你尝试编辑一个 `.txt` 文件，然后选择**终端** ➤ **运行活动文件**，该文件将在系统默认的文本编辑器中打开，并且不会与"终端"面板产生额外的交互。

## 总结

Visual Studio Code 拥有许多使其区别于简单代码编辑器的功能，任务就是其中之一。通过任务，你可以将外部程序附加到应用程序生命周期中，并运行编译器之类的工具。VS Code 为某些环境提供了任务自动检测功能，但当你需要将特定工具关联到项目或文件夹时，它允许创建自定义任务。

通过编辑 `tasks.json` 文件并借助 IntelliSense 的帮助，你将能够将任何外部程序的执行纳入到文件夹中。执行像编译器这样的外部程序当然很有用，但如果 VS Code 不能向前迈进一步——调试代码（将在下一章讨论），那么它的重要性就会大打折扣。