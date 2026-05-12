# 创建 .NET Core 项目

`.NET Core` 是微软推出的跨平台、开源、模块化运行时，用于构建使用 `C#`、`F#` 和 `Visual Basic` 开发、可运行于 Windows、macOS 及 Linux 发行版上的应用程序。通过 `.NET Core`，你可以创建多种类型的应用，例如 Web 应用、WebAPI REST 服务、控制台应用以及类库。官方计划也将支持桌面技术。

`.NET Core` 附带丰富的命令行界面，提供了多种创建不同类型应用的选项。此处无法一一讨论所有支持的项目类型，如需了解完整信息，可查阅官方文档，网址为 [`https://dot.net`](https://dot.net)。

在本节中，我将演示一个基于模型-视图-控制器（MVC）模式的 ASP.NET Core Web 应用示例。创建 `.NET Core` 应用需通过命令行完成。请根据你的系统，打开命令提示符或终端实例，并进入之前创建的 `VSCode` 文件夹。

输入以下命令创建一个名为 `HelloWeb` 的新空文件夹：

```
> mkdir HelloWeb
```

然后，进入该新目录。在 Windows 和 Linux 系统中，可输入：

```
> chdir HelloWeb
```

在 macOS 系统中，命令则应为 `cd`。接着，输入以下命令，使用 `C#` 搭建一个新的 `.NET Core` Web 应用项目：

```
> dotnet new mvc
```

其中，`mvc` 命令行开关指定新建的 Web 应用基于 MVC 模式，`.NET Core` SDK 将自动生成一些控制器和视图的基础代码。你也可以使用 `web` 开关创建一个空的 Web 应用，但自动生成的页面有助于后续描述调试功能。项目创建完成后，`.NET Core` 会自动为解决方案还原 NuGet 包。你也可以通过输入以下命令手动执行此操作：

```
> dotnet restore
```

如果输入 `dotnet run`，应用程序将在默认 Web 浏览器中运行。然而，我们的目标是了解如何在 Visual Studio Code 中运行和调试该应用程序。因此，请使用 VS Code 打开项目文件夹。你也可以在命令行中键入 `code .` 来打开 Visual Studio Code。借助 `C#` 扩展，VS Code 会识别 `.csproj` 项目文件的存在，并自动组织文件和文件夹，启用你之前学过的所有强大代码编辑功能。

下一步是运行应用程序。通常，在 Visual Studio Code 中有两种选择：

-   在附加调试器实例的情况下运行应用程序（前提是当前项目类型有可用的调试器）。对于 `.NET Core`，其自身集成的调试器可与 VS Code 配合使用。
-   在不附加调试器实例的情况下运行应用程序。

我们先介绍第二种方式，调试功能的详细内容将在下一节描述。你可以选择 **调试** ➤ **启动但不调试**。Visual Studio Code 将首先启动默认的生成任务，然后启动应用程序。图 9-1 展示了之前搭建的 Web 应用。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig1_HTML.jpg](img/474995_1_En_9_Fig1_HTML.jpg)

图 9-1

正在运行的 `.NET Core` Web 应用程序

ASP.NET Core Web 应用使用一个名为 `Kestrel` 的开源开发服务器（[`github.com/aspnet/KestrelHttpServer`](https://github.com/aspnet/KestrelHttpServer)），这使得其能够独立于专有系统。默认情况下，`Kestrel` 在端口 5001 上监听应用，这意味着你可以通过 `http://localhost:5001` 访问你的应用。默认端口设置可以在名为 `launch.json` 的文件中修改，我将在后续段落中更详细地讨论该文件。

通过简单的步骤，你已经能够在 VS Code 中创建并运行一个 `.NET Core` 项目，并且可以随时利用强大的 `C#` 代码编辑功能按需进行编辑。

## 在其他平台上创建项目

显然，`.NET Core` 并非你将在 VS Code 中使用的唯一平台。根据平台的不同，你需要使用特定的命令行工具来搭建新项目。例如，对于 `Node.js`，你可以使用 `Express` 生成器，通过以下命令安装：

```
> npm install -g Express-generator
```

接着，通过以下命令行生成项目：

```
> Express ProjectName
```

然后，你可以输入 `code .` 在 Visual Studio Code 中打开新项目。类似地，你还可以使用其他允许生成项目的命令行工具，例如同样可用于 `Node.js` 的 `Yeoman` 生成器，它也能用于生成 ASP.NET Core 项目和 VS Code 扩展。例如，你可以使用 Apache Cordova 框架（[`cordova.apache.org`](https://cordova.apache.org)）创建移动应用。`Cordova` 是一个基于 JavaScript 的框架，与 `Node.js` 配合良好。使用 `Cordova` 构建的应用基于 JavaScript、HTML 和层叠样式表（CSS）。首先，你可以通过以下命令行安装 `Cordova`：

```
> npm install -g Cordova
```

然后，通过以下命令行轻松搭建一个 `Cordova` 项目：

```
> cordova create MyCordovaProject
```

其中 `MyCordovaProject` 是新项目的名称。一旦你有了新的或现有的 `Cordova` 项目，你可以为 Visual Studio Code 安装 **Cordova Tools** 扩展（[`marketplace.visualstudio.com/items?itemName=vsmobile.cordova-tools`](https://marketplace.visualstudio.com/items?itemName=vsmobile.cordova-tools)）。该扩展将为 `Node.js` 集成调试器添加对 `Cordova` 项目的支持，并提供针对 Android 和 iOS 设备以及模拟器的特定配置。

### 注意
根据你计划定位的系统，你还需要为 `Cordova` 安装一些额外的特定工具。对于 iOS，你需要安装 Apache Cordova 的 iOS 平台指南中描述的工具（[`cordova.apache.org/docs/en/latest/guide/platforms/ios/index.html`](https://cordova.apache.org/docs/en/latest/guide/platforms/ios/index.html)）。对于 Android，你需要安装 Apache Cordova 的 Android 平台指南中描述的工具（[`cordova.apache.org/docs/en/latest/guide/platforms/android/index.html`](https://cordova.apache.org/docs/en/latest/guide/platforms/android/index.html)）。

## 调试代码

代码调试能力是 Visual Studio Code 最强大的功能之一，可能也正是它相较于其他代码编辑器更胜一筹的地方。Visual Studio Code 内置了针对 `Node.js` 应用的集成调试器，并且可以通过第三方调试器进行扩展。例如，如果你已安装 `.NET Core`，适用于 Visual Studio Code 的 `C#` 扩展会检测到兼容调试器的存在，并负责将其附加到 VS Code。

让我们以 `C#` 和 `.NET Core` 为例来说明调试的工作原理。请重新打开之前创建的 `HelloWeb` 文件夹。



### 注意

本章讨论的所有功能均适用于所有受支持的调试器（无论是内置的还是通过扩展实现的），因此它们并非特定于 C# 和 .NET Core。  
`Debug` 视图提供了与调试器交互的方式。图 9-2 显示了它在此处的显示效果。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig2_HTML.jpg](img/474995_1_En_9_Fig2_HTML.jpg)

**图 9-2** Debug 视图

在视图顶部，你可以看到 `DEBUG` 工具栏，它提供了以下项目：

-   `Start Debugging` 按钮，以绿色播放图标表示。点击此按钮，你将启动应用程序，并附加一个调试器实例。
-   配置下拉框。在此处，你可以选择用于运行应用程序的调试器配置。
-   设置按钮，以齿轮图标表示，其工具提示显示 `Open launch.json`（稍后将详细说明）。
-   `Debug Console` 按钮，用于打开“调试控制台”面板，你可以在其中看到来自调试器的输出消息。

在快速概述之后，你将了解调试器配置，然后你将逐步了解 VS Code 中可用的调试工具。

### 配置调试器

在调试器可以检查应用程序之前，必须先对其进行配置。对于 Node.js 和 .NET Core 等平台，扩展会处理所有事情，因此提供了默认配置。如果你查看图 9-2，可以看到有两个预定义配置：`.NET Core Launch (web)` 和 `.NET Core Attach`。

第一个配置用于在适当的主机内运行应用程序，并附加一个调试器实例。对于像当前示例这样的 ASP.NET Core Web 应用程序，主机是 Web 浏览器。对于控制台应用程序，主机将是 Windows 的控制台或 macOS 和 Linux 中的终端。第二个配置可用于将调试器附加到另一个正在运行的 .NET Core 应用程序。

### 注意

实际上，对于使用 .NET Core 创建的每种应用程序，都有不同的 `.NET Core Launch` 配置。例如，控制台应用程序的配置称为 `.NET Core Launch (Console)`。需要记住的概念是，提供启动配置是为了将调试器实例附加到当前项目。

调试器配置存储在一个名为 `launch.json` 的特殊文件中。Visual Studio Code 将此文件存储在 `.vscode` 子文件夹中，就像 `tasks.json` 一样。这个特殊的 JSON 文件包含标记，用于指示 Visual Studio Code 有关必须调试的输出二进制文件和应用程序主机的信息。当前 .NET Core 示例的 `launch.json` 内容如下所示：

```
{
// 使用 IntelliSense 了解 C# 调试的现有属性
// 悬停以查看现有属性的描述
// 如需更多信息，请访问
// https://github.com/OmniSharp/omnisharp-vscode/blob/master/debugger-launchjson.md
"version": "0.2.0",
"configurations": [
{
"name": ".NET Core Launch (web)",
"type": "coreclr",
"request": "launch",
"preLaunchTask": "build",
// 如果你更改了目标框架，请确保更新程序路径。
"program": "${workspaceFolder}/bin/Debug/netcoreapp2.1/helloweb.dll",
"args": [],
"cwd": "${workspaceFolder}",
"stopAtEntry": false,
"internalConsoleOptions": "openOnSessionStart",
"launchBrowser": {
"enabled": true,
"args": "${auto-detect-url}",
"windows": {
"command": "cmd.exe",
"args": "/C start ${auto-detect-url}"
},
"osx": {
"command": "open"
},
"linux": {
"command": "xdg-open"
}
},
"env": {
"ASPNETCORE_ENVIRONMENT": "Development"
},
"sourceFileMap": {
"/Views": "${workspaceFolder}/Views"
}
},
{
"name": ".NET Core Attach",
"type": "coreclr",
"request": "attach",
"processId": "${command:pickProcess}"
}
,]
}
```

如你所见，此文件的语法与 `tasks.json` 的语法类似。这里有一个名为 `configurations` 的数组。对于数组中的每个配置，最重要的属性是：

-   `name`，表示配置的友好名称。
-   `type`，表示调试器正在其上运行的运行时类型。
-   `request`（`launch` 或 `attach`），确定调试器是附加到当前项目还是外部应用程序。
-   `preLaunchTask`，包含在调试会话开始之前要执行的任何任务。通常，此属性被赋予默认的构建任务。
-   `program`，表示将成为调试会话主题的二进制文件。
-   `launchBrowser`，其中特定于操作系统的属性包含用于启动应用程序而执行的命令。
-   `env`，表示环境。对于 .NET Core，值为 `Development` 会指示 VS Code 运行 Kestrel 开发服务器。

如果你想实现自定义配置，`launch.json` 就是你添加它们的地方。由于这两个配置以及更一般的默认配置足以满足大多数常见需求，因此本书将不会涵盖自定义配置。文档提供了有关此主题的更多详细信息（[`code.visualstudio.com/docs/editor/debugging#_add-a-new-configuration`](https://code.visualstudio.com/docs/editor/debugging#_add-a-new-configuration)）。

### 注意

如果你在配置下拉框中点击 `Add Configuration` 命令，你将能够从内置的配置列表中选择要添加到 `launch.json` 中的配置。这在 VS Code 应该检测项目类型及其配置但实际上没有检测到的情况下尤其有用。

### 管理断点

在开始调试会话之前，设置一个或多个断点以便发现 VS Code 中的全部调试功能会很有用。你可以通过单击行号附近的空白区域来放置断点。例如，在 `Startup.cs` 文件的第 19 行放置一个断点，如图 9-3 所示。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig3_HTML.jpg](img/474995_1_En_9_Fig3_HTML.jpg)

**图 9-3** 添加断点

你可以通过再次单击断点来移除它，或者你可以在“调试”视图的“断点”区域中管理断点（见图 9-4）。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig4_HTML.jpg](img/474995_1_En_9_Fig4_HTML.jpg)

**图 9-4** 管理断点

在这里，你可以看到包含任何断点的文件列表以及行号。你还可以让调试器在用户未处理的异常（默认）和所有异常时中断。你可以点击 `Add Function Breakpoint` (+) 按钮。调试器除了可以直接在源代码中放置断点外，还可以通过指定函数名称来支持创建断点。这在源代码不可用但函数名称已知的情况下很有用。



### 调试应用程序

现在我们来开始一次调试会话，这样你就可以亲眼看到所有调试工具的实际操作，并在命中断点时做出决策。在`Debug`视图中，确保选中了 `.NET Core Launch (web)` 配置，然后点击`Start`按钮或按下`F5`。Visual Studio Code 将启动调试器，并在`Debug Console`面板中显示调试器的输出。

当遇到异常或断点时，调试器也会中断，就像当前示例所示。图 9-5 展示了代码命中断点以及所有的调试工具。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig5_HTML.jpg](img/474995_1_En_9_Fig5_HTML.jpg)

图 9-5

命中断点时的调试工具

请注意状态栏在调试时是如何变成橙色的，以及`Debug Console`窗口如何显示调试过程的信息。在左侧，Debug 视图显示了许多工具：

- `VARIABLES`，显示当前受调试器控制的变量列表，你可以通过展开每个变量来查看。
- `WATCH`，你可以在其中计算表达式。
- `CALL STACK`，你可以在此处查看方法调用的堆栈。如果你单击某个方法调用，代码编辑器将带你跳转到发起该调用的代码。
- `BREAKPOINTS`，你可以在此管理断点。

在窗口顶部，还要注意调试工具栏（见图 9-5），称为调试操作窗格，由以下命令组成（从左到右）：

- `Continue`，允许在断点或异常中断后继续执行应用程序。
- `Step Over`，逐个执行语句，但遇到方法调用时，会调用方法但不会进入方法内部单步执行。
- `Step Into`，逐个执行语句，包括方法体内的语句。
- `Step Out`，从当前断点开始执行函数的剩余行。
- `Restart`，选择此命令可重新启动应用程序执行。
- `Stop`，调用此命令可停止调试。

这些命令及其键盘快捷键也可以在“Debug”菜单中找到。如果在代码编辑器中将鼠标悬停在某个变量名称上，会弹出一个便捷窗口，方便查看值和属性值（具体取决于变量类型），如图 9-6 所示，其中可以看到一个显示`Configuration`变量信息的弹出窗口。你可以展开属性并查看它们的值，也可以在调试侧边栏的`VARIABLES`区域查看属性。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig6_HTML.jpg](img/474995_1_En_9_Fig6_HTML.jpg)

图 9-6

在调试时检查属性值

### 计算表达式

你可以选择使用 `Watch` 工具来计算表达式。调试时，点击 `Watch` 框中的 `Add Expression` (+) 按钮，然后输入你要计算的表达式。例如，如果你输入 `Configuration != null`，Watch 工具将根据该对象是否有实例返回 true 或 false。图 9-7 展示了一个示例。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig7_HTML.jpg](img/474995_1_En_9_Fig7_HTML.jpg)

图 9-7

计算表达式

### 调用堆栈

调试器还提供了 `Call Stack` 功能，允许你在方法调用的层次结构中逐步导航。当你在堆栈中单击某个方法调用时，代码编辑器将打开包含该方法的文件，并高亮该方法的调用（见图 9-8）。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig8_HTML.jpg](img/474995_1_En_9_Fig8_HTML.jpg)

图 9-8

遍历方法调用

代码编辑器只有在方法调用属于源代码的一部分时才能高亮它，但此功能非常有用，尤其是在你遇到错误并需要回溯代码时。

### 调试控制台面板

调试控制台无疑是 VS Code 显示调试器输出的地方，但顾名思义，它也是一个可以计算表达式的交互式面板。你可以在`>`符号附近输入表达式，然后按`Enter`。

图 9-9 展示了一个评估`Configuration`变量是否不为空的示例。

![../images/474995_1_En_9_Chapter/474995_1_En_9_Fig9_HTML.jpg](img/474995_1_En_9_Fig9_HTML.jpg)

图 9-9

在调试控制台面板中计算表达式

## 支持 Azure、Docker 和人工智能

微软在过去几年中投入了大量精力，为 Visual Studio Code 增加了对最新技术和开发场景的支持。事实上，微软已经开发了多个扩展，用于与 Microsoft Azure、Docker 和人工智能服务集成。

关于 Azure，你可能需要考虑以下扩展：

- `Azure Functions`，允许在 VS Code 中开发 Azure 函数，并直接从环境发布到 Azure。
- `Azure App Service`，允许直接从 VS Code 将 Web 和移动应用部署并扩展到 Azure。
- `Azure CLI Tools`，提供从 Visual Studio Code 与 Azure 命令行界面进行交互的功能。

显然，你需要一个有效的 Azure 订阅才能使用这些扩展。不仅如此，微软还开发了一个 Docker 扩展，它不仅为 Docker 文件提供语法高亮，还添加了创建容器化应用程序并将其发布到 Azure 的命令和支持。正如你所理解的，Azure 是微软业务的核心，这也包括云上可用的人工智能服务。为此，微软还开发了一个名为 `Visual Studio Code Tools for AI` 的扩展，它允许构建、测试和部署深度学习及其他 AI 解决方案。对于使用 Python 的开发人员，此扩展还简化了使用该语言使用 AI 服务的过程。官方文档提供了详细的教程，帮助解决这些特定的开发场景，更具体地说，你可以阅读：

- 将应用程序部署到 Azure ([`code.visualstudio.com/docs/azure/deployment`](https://code.visualstudio.com/docs/azure/deployment))
- 使用 Docker ([`code.visualstudio.com/docs/azure/docker`](https://code.visualstudio.com/docs/azure/docker))
- Visual Studio Code Tools for AI ([`github.com/Microsoft/vscode-tools-for-ai`](https://github.com/Microsoft/vscode-tools-for-ai))

Visual Studio Code 凭借其可扩展性模型和独立于专有系统的特性，可以满足从 Web 到移动再到云的无数开发场景的需求。



