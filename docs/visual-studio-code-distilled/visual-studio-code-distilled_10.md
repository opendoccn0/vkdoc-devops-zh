# 6. 安装和管理扩展

扩展性是 Visual Studio Code 的关键功能之一，因为您可以添加工具、语言、代码片段、调试器、键绑定和主题。尤其是在语言方面，Visual Studio Code 允许通过特定的语法支持来扩展代码编辑器，其中还可以包括 IntelliSense、代码片段和代码重构。

这一切都意味着 Visual Studio Code 对任何平台上的任何语言和任何工具都提供开放支持，开启了无限的开发场景。本章将解释如何查找和安装扩展，以及如何在您的系统上管理扩展。



## 安装扩展

你有两种浏览和安装扩展的方式：通过 Visual Studio Marketplace 以及从 Visual Studio Code 内部进行。Visual Studio Marketplace 是一个网站，其中包含适用于最流行的 Microsoft 开发工具和服务的扩展，例如 Visual Studio、Visual Studio Code 和 Visual Studio Team Services。其网址为 [`https://marketplace.visualstudio.com`](https://marketplace.visualstudio.com)，你需要点击 Visual Studio Code 标签页才能看到适用于 Visual Studio Code 的扩展列表。图 6-1 展示了 Visual Studio Code 的 Marketplace。

![../images/474995_1_En_6_Chapter/474995_1_En_6_Fig1_HTML.jpg](img/474995_1_En_6_Fig1_HTML.jpg)

图 6-1
Visual Studio Marketplace

你可以通过在搜索框中输入关键词来搜索扩展，也可以使用下面的分组进行查找，例如“精选”、“热门趋势”、“最受欢迎”和“最新添加”。一旦找到你感兴趣的扩展，点击其名称即可进入详情页面。图 6-2 展示了一个以微软的 C# 扩展为例的页面。

![../images/474995_1_En_6_Chapter/474995_1_En_6_Fig2_HTML.jpg](img/474995_1_En_6_Fig2_HTML.jpg)

图 6-2
扩展的详情页面

扩展的页面提供了关于如何使用该扩展的详细描述和指导，通常还会提供指向其他文档、资源以及源代码（如果是开源的话）的链接。我强烈建议你阅读详情页面以了解扩展所包含的内容，特别是对于那些添加语言支持的扩展，因为了解它是否仅支持新语法，还是也支持 IntelliSense、代码片段和调试功能，这一点非常重要。

如果你点击**安装**按钮，Visual Studio Code 会打开下载链接，以便轻松安装。你也可以下载扩展的离线安装包以备日后重复使用。为此，请点击页面右侧“资源”分组下的**下载扩展**超链接。这样，你就可以下载一个 `.vsix` 安装文件，随后可以手动运行它。

### 注意

如果你有 Microsoft Visual Studio 开发环境的使用经验，你可能知道 VSIX 是微软用于扩展安装文件的格式。然而，Visual Studio Code 的 VSIX 格式并不相同。Visual Studio Code 的扩展是使用名为 `vsce` 的工具打包的，无法在 Windows 上的 Visual Studio 2017 和 Visual Studio for Mac 中运行。

第二种安装扩展的方式是从 Visual Studio Code 内部进行。你可以打开“扩展”栏并搜索扩展，然后点击特定扩展以获取详细信息，如图 6-3 所示。

![../images/474995_1_En_6_Chapter/474995_1_En_6_Fig3_HTML.jpg](img/474995_1_En_6_Fig3_HTML.jpg)

图 6-3
从 Visual Studio Code 内部安装扩展

准备就绪后，你可以点击**安装**按钮。安装完成后，你需要点击出现的**重新加载**按钮，以使扩展在 VS Code 中生效。你还可以过滤搜索结果；例如，如果你在搜索框中输入 `category:linters`，Visual Studio Code 将列出所有为特定语言提供语法着色支持的 linting 扩展。你可以使用在 Visual Studio Marketplace 中看到的相同类别名称。

或者，你也可以使用命令面板来下载（和管理）扩展。打开命令面板，输入 `ext`，就会出现一系列与扩展管理相关的、功能自明的命令。当你不想从当前活动的编辑器窗口中移开焦点时，通常会更喜欢通过命令面板来处理扩展；否则，使用“扩展”栏的用户界面会明显更简单。

### 注意

许多扩展，特别是那些提供完整语言支持的扩展（如 C# 和 C/C++），都依赖于调试器和库等附加工具。这些附加工具通常在你首次使用该扩展时下载。例如，对于 C# 扩展，当你首次创建或打开一个 C# 文件时，所需的工具和库就会下载。此外，新下载的扩展可能需要进行一些初始配置。在这种情况下，会弹出一个解释你需要做什么才能开始使用的提示。

### 扩展推荐

Visual Studio Code 可以根据你的活动提供关于推荐扩展的建议。当你打开“扩展”栏时，会在已安装扩展列表下方看到一个名为**推荐扩展**的分组。

推荐扩展的列表会根据你的活动而变化，在你刚开始使用 Visual Studio Code 时，该列表可能为空。不仅如此，Visual Studio Code 还可以根据你打开的文件来推荐扩展。例如，假设你打开了一个用 Go 语言编写的代码文件，但你尚未安装任何 Go 扩展。Visual Studio Code 内置了对 Go 语言语法的支持，因此编辑器会提供语法着色和基本的单词补全功能，但你可能希望获得更丰富的编辑体验，包括代码片段、代码导航和强大的 IntelliSense 支持。在这种情况下，Code 会提示你有一个可用的扩展能帮助你处理 Go 文件，并提供安装选项，如图 6-4 所示。

![../images/474995_1_En_6_Chapter/474995_1_En_6_Fig4_HTML.jpg](img/474995_1_En_6_Fig4_HTML.jpg)

图 6-4
基于当前文件的扩展推荐

你可以点击**安装**，Visual Studio Code 将自动安装它认为最合适的扩展；或者你可以点击**显示推荐**，以查看可能的扩展列表。无论哪种情况，都会打开“扩展”栏，你会看到可用推荐扩展的列表，但当你点击**安装**时，推荐的扩展将已经开始安装。



### 有用的扩展

Visual Studio Marketplace 包含大量有用的扩展，但在我日常工作中长期使用 `Visual Studio Code` 后，我个人推荐以下一组扩展。表 6-1 总结了这些有用的扩展及其描述。

**表 6-1**  
Visual Studio Code 推荐扩展

| 名称 | 描述 | 类型 |
| --- | --- | --- |
| `C#` | `C#` 完整语言支持 | 语言、调试器、编辑 |
| `C/C++` | `C` 和 `C++` 完整语言支持 | 语言、调试器、编辑 |
| `Python` | `Python` 完整语言支持 | 语言、调试器、编辑 |
| `Language Support for Java` | `Java` 完整语言支持 | 语言、编辑 |
| `Microsoft SQL Server` | `SQL Server` 支持 | 语言、编辑、工具 |
| `Debugger for Chrome` | 通过 Chrome 浏览器调试 JavaScript | 调试器 |
| `Debugger for Java` | Java 调试支持 | 调试器 |
| `Debugger for Edge` | 通过 Edge 浏览器调试 JavaScript | 调试器 |
| `Cordova Tools` | 使用 Apache Cordova 进行移动开发 | 编辑、工具 |
| `Node Debug` | Node.js 调试支持 | 调试器 |
| `Visual Studio Keymap` | 基于 Microsoft Visual Studio 的键盘快捷键 | 按键绑定 |
| `Atom Keymap` | 基于 Atom 的键盘快捷键 | 按键绑定 |
| `Notepad++ Keymap` | 基于 Notepad++ 的键盘快捷键 | 按键绑定 |
| `Docker` | Dockerfile 语言支持 | 语言、编辑、工具 |
| `vscode-icons` | 资源管理器栏的彩色图标 | 工具 |
| `GitLens` | 扩展 Visual Studio Code 的 Git 集成功能 | 工具 |
| `PowerShell` | PowerShell 脚本支持 | 语言、编辑、工具 |
| `Visual Studio Team Services` | Visual Studio Team Services 平台的集成 Git 支持 | 工具 |

当你在项目和你选择的操作系统上使用 `Visual Studio Code` 时，你将能够找到并微调扩展，这些扩展将帮助你提高工作效率。

## 管理扩展

扩展栏允许你快速管理扩展。它显示已安装扩展的列表，如图 6-5 所示。然后，对于每个扩展，带有齿轮图标的按钮会打开一个弹出菜单，其中包含禁用或卸载扩展的命令。

![../images/474995_1_En_6_Chapter/474995_1_En_6_Fig5_HTML.jpg](img/474995_1_En_6_Fig5_HTML.jpg)

**图 6-5**  
扩展管理快捷键

你还可以单击扩展名称，详细信息页面将显示“`Disable`”和“`Uninstall`”按钮。请注意，每次你禁用或卸载扩展时，都需要单击一个名为“`Reload`”的按钮（该按钮在扩展被禁用或卸载后出现）来刷新开发环境。值得一提的是，你可以通过单击“`EXTENSIONS`”组顶部的“`...`”按钮来更改扩展栏的默认视图（显示已安装扩展的列表）。单击此按钮时，会弹出一个菜单，显示不同的选项，例如查看热门扩展，以及用于搜索扩展更新和从 `.vsix` 文件安装扩展的命令。

### 注意

扩展管理的快捷键也可以在命令面板中使用。

### 配置扩展

`Visual Studio Code` 提供了一些选项，允许你控制扩展的全局行为。你可以在用户设置的“`Extensions`”组下看到这些选项，如图 6-6 所示。

![../images/474995_1_En_6_Chapter/474995_1_En_6_Fig6_HTML.jpg](img/474995_1_En_6_Fig6_HTML.jpg)

**图 6-6**  
自定义扩展管理选项

这里有详细的注释，解释了每个选项的含义。此外，每个扩展可能允许在用户设置中自定义其自身的行为。例如，假设你已经安装了 `C#` 扩展。如果你查看用户设置，会发现一个名为“`C# Configuration`”的组。展开此组，你将看到关于 `C#` 扩展的完整选项列表，其中包括用于代码编辑和扩展添加工具的选项。图 6-7 显示了这些选项。

![../images/474995_1_En_6_Chapter/474995_1_En_6_Fig7_HTML.jpg](img/474995_1_En_6_Fig7_HTML.jpg)

**图 6-7**  
自定义扩展选项

通常，扩展作者会提供详细的注释来解释每个选项的含义，以便你更轻松地微调扩展的行为，例如 `C#` 扩展的情况。

## 关于扩展开发的提示

你可以为 `Visual Studio Code` 构建扩展，并通过 Marketplace 分享它们。你基本上可以构建任何类型的受支持扩展，例如语言支持、编辑功能、主题、代码片段、调试器适配器和按键绑定。你还需要在 Visual Studio Marketplace 上注册为发布者，这要求你拥有一个 Microsoft 帐户。

扩展通常使用 `TypeScript` 编写，并且对于大多数扩展来说，你可以使用扩展生成器，例如 `Node.js` 上的 `Yeoman` 工具。可以想象，扩展开发是一项复杂的任务，超出了《精粹》系列丛书的范围。如果你对扩展开发感兴趣，可以查阅官方文档（[`https://code.visualstudio.com/docs/extensions/overview`](https://code.visualstudio.com/docs/extensions/overview)），该文档为许多场景提供了示例和指导。

## 总结

可扩展性是 `Visual Studio Code` 的一项关键特性，因为它可以为开发环境增加能力。扩展可以添加新的语言（带或不带丰富的编辑支持）、调试器、键盘快捷键、主题、代码片段和工具。你可以从 Visual Studio Marketplace 或通过 `Visual Studio Code` 中的扩展栏或命令面板安装扩展。

`Visual Studio Code` 还可以根据上下文提供扩展推荐，例如，当你打开一个没有内置支持的语言编写的文件时。`Visual Studio Code` 还简化了扩展的管理，不仅提供了禁用和卸载扩展的快捷键，还可以通过用户设置文件配置扩展的行为。在下一章中，你将看到如何利用扩展为 `Visual Studio Code` 添加功能，使其相比竞争对手更进一步的核心功能：使用 Git 进行版本控制。

