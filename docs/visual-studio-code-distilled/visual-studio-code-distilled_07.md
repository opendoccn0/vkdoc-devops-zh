# 3. 语言支持与代码编辑功能

Visual Studio Code 不仅仅是一个带有语法着色和自动缩进功能的进化版文本编辑器。相反，它是一个非常强大的、以代码为中心的开发环境，专门设计用于简化使用适用于不同开发平台的语言编写 Web、移动和云应用程序的过程。

为了提供一个强大而丰富的开发环境，Visual Studio Code 集成了许多编辑功能，旨在提高代码的生产力和质量。本章讨论 Visual Studio Code 支持哪些语言以及所有可用的代码编辑功能，从所有支持语言都可用的最基本功能，到特定语言（如 C# 和 TypeScript）可用的最先进的生产力工具。

### 注意
本章中使用的键盘快捷键基于 Visual Studio Code 的默认设置。

## 语言支持

开箱即用，Visual Studio Code 内置对许多语言的支持。表 3-1 按编辑功能对支持的语言进行了分组。

表 3-1

按功能划分的语言支持

| 语言 | 编辑功能 |
| --- | --- |
| Batch、C、C#、C++、Clojure、CoffeeScript、Diff、Dockerfile、F#、Go、HLSL、Jade、Java、HandleBars、Ini、Lua、Makefile、Objective-C、Objective-C++、Perl、PowerShell、Properties、Pug、Python、R、Razor、Ruby、Rust、SCSS、ShaderLab、Shell Script、SQL、Visual Basic、XML | 通用功能（语法着色、括号匹配、基础单词补全） |
| Groovy、Markdown、PHP、Swift | 通用功能和代码片段 |
| CSS、HTML、JSON、JSON with Comments、Less、Sass | 通用功能、代码片段、IntelliSense、大纲 |
| TypeScript、TypeScript React、JavaScript、JavaScript React | 通用功能、代码片段、IntelliSense、大纲、参数提示、重构、查找所有引用、转到定义、速览定义 |

Visual Studio Code 可以通过开发者社区制作的附加语言进行扩展，这些语言可以从 Visual Studio Marketplace 下载。这将在第 6 章“安装和管理扩展”中详细讨论，但与此同时，您可以先看看可用的语言。



### 使用 C# 和 C++

`C#`编程语言值得更详细的介绍，因为它非常流行，并且现在是一种跨平台语言，不仅可以在 Windows 上使用，还可以在 macOS 和 Linux 上使用。从表 3-1 中可以看出，`Visual Studio Code` 为 `C#` 提供的开箱即用编辑体验仅限于通用功能。

然而，通过 **Microsoft C#** 免费扩展（`https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp`），可以为 `C#` 的编码体验提供全面而丰富的支持。此扩展为 `.NET Core` 开发提供了优化的体验，并包含了使用 `C#` 构建应用所需的所有支持和工具，包括对 `.NET Core` 调试器的必要支持。安装此扩展后，您基本上可以获得与 `TypeScript` 相同的体验，包括基于 `.NET 编译器平台`（也称为 `Roslyn`）的高级编辑功能，使您在输入时更容易修复代码问题。如果您计划使用 `C#`，我强烈建议您安装此扩展，特别是因为本章将讨论一些仅通过该扩展才能使用的编辑功能。扩展性将在第 6 章“安装和管理扩展”中详细说明，因此，获取此扩展最简单的方法是打开任意 `C#` 代码文件（`.cs`），然后按照 `Visual Studio Code` 检测到该文件类型有可用扩展时显示的说明进行操作。

类似地，您可能还想安装 `Microsoft C/C++` 扩展，该扩展为 `C` 和 `C++` 语言增加了增强的编辑功能，并提供了对 Windows (PDB, MinGW, Cygwin)、macOS 和 Linux 的调试支持。该扩展可在 `https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools` 获取，您可以按照前面关于 `C#` 扩展的相同步骤进行简易安装，当然，需要打开一个 `.c`、`.h` 或 `.cpp` 文件。

### 基本代码编辑功能

`Visual Studio Code` 提供了您期望从强大的代码编辑器中获得的许多功能。本节将介绍这些编辑功能如何让您使用这个新工具获得出色的编码体验。如果您熟悉 `Microsoft Visual Studio 2017`，您还会看到其中一些功能继承自该 IDE。值得一提的是，`Visual Studio Code` 几乎为所有编辑功能都提供了键盘快捷键，让您可以更快地编辑代码。因此，本文也会提及许多所述功能的键盘快捷键。

#### 注意
本节描述的功能适用于表 3-1 中列出的所有支持的语言，除非另有明确说明。

#### 处理文本

正如您所期望的，`VS Code` 中的代码编辑器提供了文本操作和文本选择的命令。**编辑**菜单提供了**撤销**、**重做**、**复制**、**剪切**、**粘贴**、**查找**、**替换**、**在文件中查找**和**在文件中替换**命令。这些命令在每个文本编辑器中都可使用，无需进一步解释，但上一章已经介绍过的查找和替换工具除外。

**编辑**菜单还包括**切换行注释**和**切换块注释**命令，它们会根据语言分别添加单行注释或块注释。例如，在 `C#` 中，第一个命令会像这样注释一行：

```
// int a = 0;
```

而块注释工具则会添加如下多行注释：

```
/* */ int a = 0;
```

**编辑**菜单还提供了两个用于处理代码片段的命令：**Emmet: 展开缩写**和 **Emmet…**。第一个命令是代码编辑器为添加代码片段提供的键盘快捷键的菜单表示形式，而第二个命令会打开命令面板并显示您可以添加的代码片段列表。代码片段将在本章的“可重用代码片段”部分中详细讨论。

**选择**菜单不仅提供了文本选择命令，还提供了便于在光标当前行上方和下方移动或复制代码行的命令。**添加光标上方**、**添加光标下方**和**在行尾添加光标**命令允许使用多光标，这将在本章的“多光标”部分中描述。

如果您在编辑器中点击一个标识符、保留字或类型名称，可以使用**添加下一个匹配项**、**添加上一个匹配项**和**选择所有匹配项**命令来快速选中所选单词的匹配项，并且匹配项将以不同的颜色高亮显示，具体颜色取决于当前主题。

#### 语法着色

对于表 3-1 中总结的所有语言，`Visual Studio Code` 中的代码编辑器都提供了适当的语法着色。图 3-1 展示了一个基于 `TypeScript` 代码文件的示例。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig1_HTML.jpg](img/474995_1_En_3_Fig1_HTML.jpg)

**图 3-1** 语法着色

通过扩展性，语法着色也可用于其他语言。如果您需要使用未包含在开箱即用功能中的语言，可以查看 `Visual Studio Marketplace`，看看是否有支持该语言的扩展。有关扩展性的信息，请参见第 6 章“安装和管理扩展”。顺便提一下，语法着色是扩展为支持新语言必须提供的最低要求。

#### 分隔符匹配和文本选择

代码编辑器可以高亮显示匹配的分隔符，例如方括号和圆括号。此功能对于界定代码块非常有用，当光标靠近其中一个分隔符时就会触发。图 3-2 展示了一个基于构造函数定义中括号匹配的示例。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig2_HTML.jpg](img/474995_1_En_3_Fig2_HTML.jpg)

**图 3-2** 分隔符匹配

当您需要直观地界定嵌套块以及处理复杂且冗长的表达式时，此功能也非常有用。值得一提的是，您可以按 `Ctrl+D` 快速选中光标右侧的单词或标识符，并且可以在代码块的封闭分隔符内轻松扩展（`Shift+Alt+向右键`）和收缩（`Shift+Alt+向左键`）文本选择。

#### 代码块折叠

代码编辑器允许折叠已定界的代码块。只需将鼠标悬停在行号上，`-` 符号就会出现在代码块起始位置附近。单击即可折叠，此时您会看到 `+` 符号，再次单击即可展开代码块。图 3-3 提供了一个示例。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig3_HTML.jpg](img/474995_1_En_3_Fig3_HTML.jpg)

**图 3-3** 代码块折叠

#### 多光标

代码编辑器支持多光标。每个光标独立操作，您可以通过在所需位置按 `Alt+单击` 来添加辅助光标。您会看到辅助光标渲染得更细。使用多光标的最典型场景是需要在代码文件的不同位置添加（或替换）相同的文本。



### 可复用的代码片段

Visual Studio Code 自带许多内置代码片段，你可以通过使用 Emmet 缩写语法并按 `Tab` 键轻松添加。请参阅“语言支持”部分，了解哪些语言原生支持代码片段。例如，在 Swift 文件中，你可以通过 `do` 代码片段轻松添加 `do..catch` 块定义，如图 3-4 所示。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig4_HTML.jpg](img/474995_1_En_3_Fig4_HTML.jpg)

图 3-4：添加代码片段

在代码编辑器中输入时，代码片段会随时出现，你可以通过一个代表小白纸片的图标来识别它们。请注意工具提示如何显示代码片段的预览。在上一个片段上按 `Tab` 键会产生如图 3-5 所示的结果。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig5_HTML.jpg](img/474995_1_En_3_Fig5_HTML.jpg)

图 3-5：新添加的代码片段，其中变量名已被高亮

请注意，如果代码片段包含变量名或标识符，它们可能会被高亮显示，提示你应该为它们指定一个不同的名称（例如图 3-5 中的 `error` 标识符）。当你重命名一个高亮显示的标识符时，所有出现该标识符的地方也会被重命名。

Visual Studio Code 不限于内置代码片段。你可以从 Visual Studio Marketplace 下载由其他开发者针对多种语言生成的代码片段。实际上，大多数引入或扩展编程语言支持的扩展也包含了许多代码片段。

### 单词补全

开箱即用时，Visual Studio Code 中的代码编辑器为所有支持的语言实现了基本的单词补全功能。此功能可帮助你在输入时完成单词和语句。例如，请看图 3-6，你可以看到代码编辑器如何根据开发者的输入，在 Visual Basic 文件中建议使用 `Class` 关键字来结束一条语句。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig6_HTML.jpg](img/474995_1_En_3_Fig6_HTML.jpg)

图 3-6：使用单词补全完成语句

只需按 `Enter` 或 `Tab` 键即可插入建议的单词。单词补全引擎会随着你的编码过程学习，并能根据你声明的变量和成员名称提供建议。例如，图 3-7 演示了编辑器如何建议添加一个之前在代码中声明的名为 `Test` 的变量。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig7_HTML.jpg](img/474995_1_En_3_Fig7_HTML.jpg)

图 3-7：代码编辑器可以建议在代码中声明的标识符

### 缩略图模式

有时，很难了解光标在源代码文件中的位置，尤其是在文件非常长的情况下。Visual Studio Code 提供了缩略图（Minimap），这是在代码编辑器滚动条上的一个源代码文件的小型预览。图 3-8 提供了一个示例。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig8_HTML.jpg](img/474995_1_En_3_Fig8_HTML.jpg)

图 3-8：缩略图允许在滚动条上预览源代码

如果你单击缩略图，代码编辑器中可见的源代码部分会在滚动条中高亮显示，这样你就能更好地感知光标的当前位置。可以使用 **视图** ➤ **切换缩略图** 命令来禁用或启用缩略图。

### 空白字符渲染与痕迹导航

文本编辑器一个非常常见的功能是能够显示浅色圆点来代替空格。在 Visual Studio Code 中，这对于缩进中的空格是可行的。为此，你可以选择 **视图** ➤ **切换渲染空白字符**。图 3-9 展示了缩进空格被替换为圆点的示例。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig9_HTML.jpg](img/474995_1_En_3_Fig9_HTML.jpg)

图 3-9：使用圆点渲染缩进空格

只需再次使用相同的命令即可恢复为显示空格。另一个非常有用的命令是 **切换痕迹导航**，位于 **视图** 菜单中。对于支持的语言，例如已安装相应扩展的 JavaScript、TypeScript 和 C#，它会在代码编辑器的左上角显示一个图标，你可以展开该图标查看类型和成员的定义，如图 3-10 所示。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig10_HTML.jpg](img/474995_1_En_3_Fig10_HTML.jpg)

图 3-10：使用痕迹导航在类型和成员之间导航

通过单击类型或成员名称，光标将移动到其定义处，从而使代码导航更加轻松。

### Markdown 预览

Visual Studio Code 支持 Markdown 语法，用于生成非常流行的 `.md` 格式文件。除了语法着色之外，针对这门特定语言，Visual Studio Code 还提供了文档渲染后的预览效果。只需在代码编辑器中按 `Ctrl+Shift+V`（macOS 上为 `Cmd+Shift+V`），预览就会显示在一个单独的窗口中，如图 3-11 所示。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig11_HTML.jpg](img/474995_1_En_3_Fig11_HTML.jpg)

图 3-11：集成的 Markdown 预览

此功能非常有用，因为它允许你预览文档，而无需使用诸如网页浏览器之类的外部程序。

## 进化的代码编辑

Visual Studio Code 是一个极其强大的代码编辑工具，它将微软 Visual Studio 多年以来提供的许多功能带入了跨平台和多语言环境，提供了所谓的*进化的代码编辑*。本节将解释所有开箱即用的高级代码编辑功能，适用于 TypeScript 和 JavaScript 等语言，以及安装了相应扩展的 C#、C++ 和 Python 等语言。

### 使用 IntelliSense

IntelliSense 通过一个便捷的弹出窗口在你输入时提供丰富、高级的单词补全。在微软的开发工具（如 Visual Studio）中，IntelliSense 一直是*最受欢迎的功能之一，原因在于它不仅仅是单词补全。实际上，IntelliSense 在你输入时会提供建议，显示关于某个成员的文档（如果有的话），并在每个建议旁边显示一个图标，描述该单词代表的语法元素类型。图 3-12 展示了 IntelliSense 在处理 C# 代码文件时的实际效果。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig12_HTML.jpg](img/474995_1_En_3_Fig12_HTML.jpg)

图 3-12：IntelliSense 在输入时显示建议并提供高级单词补全

如图 3-12 所示，IntelliSense 会在你为指定类型（此处为 `Console`）编写代码时显示可用成员列表。当你从补全列表中选择一个单词时，Visual Studio Code 会显示该成员的文档。



### 备注

只有当开发者提供了类型或成员的文档时，这些文档才可用。例如，在 C# 中，类型和成员的文档必须通过 XML 注释提供。这样才能让 IntelliSense 在工具提示中显示它们，如图 3-12 所示。

按 `Tab` 或 `Enter` 键即可完成单词插入。不仅如此，Visual Studio Code 中的 IntelliSense 还支持建议筛选：基于**驼峰命名**（CamelCase）约定，你可以输入成员名称的大写字母来筛选建议列表。例如，如果你正在使用 `System.Console` 类型并输入 `cv`，建议列表将显示 `CursorVisible` 属性，如图 3-13 所示。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig13_HTML.jpg](img/474995_1_En_3_Fig13_HTML.jpg)

图 3-13

IntelliSense 中的建议筛选

IntelliSense 还为代码编辑器中其他依赖它的高级功能提供了基础，这些功能将在接下来的小节中描述。

### 参数提示

当你编写函数调用时，IntelliSense 还会显示描述每个参数的工具提示。此功能称为*参数提示*，并且仅当函数参数的文档已实现时才可用。图 3-14 展示了一个示例。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig14_HTML.jpg](img/474995_1_En_3_Fig14_HTML.jpg)

图 3-14

IntelliSense 显示参数提示

对于 C# 和 TypeScript 这类语言，或者更普遍地，对于允许函数重载的语言，参数提示会显示每个重载参数的描述。你还可以使用上下箭头键滚动重载列表以选择不同的重载。

### 内联文档与工具提示

如果鼠标悬停在类型、变量和类型成员上，Visual Studio Code 将显示一个包含所选对象文档的工具提示。图 3-15 提供了一个示例。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig15_HTML.jpg](img/474995_1_En_3_Fig15_HTML.jpg)

图 3-15

工具提示提供快速的内联文档

与参数提示一样，此功能仅在文档已实现时才可用。如果你将鼠标悬停在一个变量名上，工具提示将仅显示该变量的类型。

### 转到定义

Visual Studio Code 提供了另一个名为*转到定义*（Go To Definition）的有趣功能。你可以将鼠标悬停在一个符号上，如果按下 `Ctrl`（在 macOS 上是 `⌘`），该符号将显示为超链接；同时，一个工具提示会显示声明该符号的代码。在按下 `Ctrl` 的同时点击类型名称，你将被重定向到定义该类型的代码。图 3-16 展示了当你按下 `Ctrl` 并将鼠标悬停在类型名称上时代码编辑器的显示效果。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig16_HTML.jpg](img/474995_1_En_3_Fig16_HTML.jpg)

图 3-16

`Ctrl` + 悬停在类型上可启用转到定义

如果你选择一个类型名称并按 `F12`，或者右键单击一个类型名称然后从上下文菜单中选择*转到定义*（Go To Definition），也可以使用相同的工具。这是一个极其有用的功能，允许你快速浏览位于不同代码文件中的类型定义。

### 备注

对于 C#，转到定义不仅可以打开你的代码，还可以打开由 .NET Core 库公开的类型定义。

### 查看定义

假设你有数十个代码文件，并且想要查看或编辑当前正在使用的某个类型的定义。使用其他编辑器时，你需要在代码文件中搜索，这不仅令人厌烦，而且还会将你的注意力从原始代码上移开。Visual Studio Code 通过一个名为*查看定义*（Peek Definition）的功能巧妙地解决了这个问题。

你只需右键单击一个类型名称，然后选择*查看定义*（Peek Definition）（键盘快捷键是 `Alt+F12`）；一个交互式的弹出窗口就会出现，显示定义该类型的代码，这不仅让你可以查看代码，还可以直接编辑。图 3-18 展示了查看窗口的实际效果。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig18_HTML.jpg](img/474995_1_En_3_Fig18_HTML.jpg)

图 3-18

使用查看定义（Peek Definition）处理定义在其他文件中的类型

如你所见，查看窗口与“查找所有引用”功能非常相似，并且它仍然在其顶部显示定义该类型的文件名。只需点击该文件名即可在单独的编辑器中打开该代码文件。

### 重命名符号和标识符

重命名符号是非常常见的操作，因此 Visual Studio Code 提供了一种便捷的方式来完成此操作。如果你在想重命名的符号上按 `F2`，或者右键单击并选择*重命名符号*（Rename Symbol）命令，就会出现一个小的交互式弹出窗口。图 3-19 展示了一个基于名为 `app` 的符号的示例。在那里你可以直接输入新名称，无需任何对话框，保持对代码的关注。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig19_HTML.jpg](img/474995_1_En_3_Fig19_HTML.jpg)

图 3-19

重命名符号

该符号的所有引用都将相应地重命名。此外，你还可以重命名一个标识符的所有匹配项。你只需右键单击该标识符，然后选择*更改所有匹配项*（Change All Occurrences）（或在 Windows/Linux 上按 `Ctrl+F2`，在 macOS 上按 `⌘+F2`）；所有匹配项都将被高亮显示，并随着你的输入更新为新名称。



### 实时代码分析

通过 C#、TypeScript 以及可通过 Python 等扩展增强支持的语言，Visual Studio Code 能够在您键入时检测代码问题，并建议修复方案和提供代码重构功能。这是该工具最强大的功能之一，也是大多数其他代码编辑器所不具备的。接下来的示例基于 C# 编程语言，因为（与 TypeScript 一起）它在 Visual Studio Code 中能提供最丰富的体验，因此是讨论可用强大编码功能的不错选择。当然，这里讨论的所有内容都适用于支持相同增强功能的所有其他语言。

根据代码问题的严重级别，Visual Studio Code 会使用波浪线对需要注意的代码片段进行下划线标记。绿色波浪线表示警告；红色波浪线表示必须修复的错误。如果您将鼠标悬停在带有波浪线的行或符号上，会看到一个描述该问题的小提示框。图 3-20 显示了两个代码问题，一个带有绿色波浪线（未使用的局部变量），一个带有红色波浪线（不存在的符号），以及针对严重级别更高的代码问题显示的小提示框。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig20_HTML.jpg](img/474995_1_En_3_Fig20_HTML.jpg)

**图 3-20** 键入时检测代码问题

代码问题会在您键入时被检测到，并同时列在 `Problems` 面板中。如果您查看图 3-20，还可以看到一个灯泡形状的图标。此图标是一个名为 `Light Bulb` 的工具的快捷方式。当您单击 `Light Bulb` 时，Visual Studio Code 会显示当前上下文中可能的代码修复方案。例如，查看图 3-21，您可以看到 `Light Bulb` 提供的建议，用于修复带有红色波浪线下划线的缺失符号。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig21_HTML.jpg](img/474995_1_En_3_Fig21_HTML.jpg)

**图 3-21** 由 Light Bulb 建议的潜在修复方案

在这个特定案例中，编辑器提供了四个选项，例如创建一个字段、一个只读字段、一个属性或一个局部变量。在此特定案例中，将按如下方式创建一个字段：

```
private static bool welcomeMessage;
```

而属性则会这样生成：

```
public static bool welcomeMessage { get; private set; }
```

可能 `bool` 并不是您期望在此处看到的类型，但 Visual Studio Code 没有足够的信息来推断出不同的类型。然而，当代码包含一些 Visual Studio Code 可用于理解正确类型的信息时，属性、字段和局部变量将会按预期类型生成。借助 `Light Bulb`，即时生成类型也变得更加容易。图 3-22 展示了一个基于名为 `person` 的对象的示例，该对象的类型尚未定义。如您所见，对于此上下文，代码编辑器显示了一个更大的可能修复方案列表，包括在当前文件或单独文件中生成一个新类。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig22_HTML.jpg](img/474995_1_En_3_Fig22_HTML.jpg)

**图 3-22** 即时生成类型

不仅如此，`Light Bulb` 还可以帮助您重构代码并使其更简洁。例如，您可以单击任意一个 `using` 指令（或其他语言中的等效指令），当 `Light Bulb` 出现时，您会看到它提供移除未使用代码的选项，如图 3-23 所示。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig23_HTML.jpg](img/474995_1_En_3_Fig23_HTML.jpg)

**图 3-23** 轻松进行代码重构

实际上，它还有更强大的功能。假设您想要创建一个实现 `IDisposable` 接口的类。如图 3-24 所示，代码编辑器找不到该接口的定义并显示红色波浪线，但 `Light Bulb` 提供了快速解决此问题的快捷方式。例如，它建议添加一个 `using System;` 指令，这正是代码所需要的。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig24_HTML.jpg](img/474995_1_En_3_Fig24_HTML.jpg)

**图 3-24** 添加缺失的指令

此时，`IDisposable` 仍会用红色波浪线标出，因为代码尚未实现该接口。如果您再次启用 `Light Bulb`，您将看到代码编辑器根据当前上下文建议潜在的修复方案，例如以不同方式实现该接口（见图 3-25）。

![../images/474995_1_En_3_Chapter/474995_1_En_3_Fig25_HTML.jpg](img/474995_1_En_3_Fig25_HTML.jpg)

**图 3-25** Light Bulb 根据当前上下文提供建议

为了让您了解此工具的强大之处，以下是若您选择使用 `Dispose` 模式实现接口时所生成的代码：

```
using System;
public class Person: IDisposable
{
#region IDisposable Support
private bool disposedValue = false; // To detect redundant calls
protected virtual void Dispose(bool disposing)
{
if (!disposedValue)
{
if (disposing)
{
// TODO: dispose managed state (managed objects).
}
// TODO: free unmanaged resources (unmanaged objects)
// TODO: set large fields to null.
disposedValue = true;
}
}
// TODO: override a finalizer only if Dispose(bool disposing) above
// has code to free unmanaged resources.
// ~Person() {
//   // Do not change this code. Put cleanup code in Dispose(bool disposing) above.
//   Dispose(false);
// }
// This code added to correctly implement the disposable pattern.
public void Dispose()
{
// Do not change this code. Put cleanup code in Dispose(bool disposing) above.
Dispose(true);
// TODO: uncomment the following line if the finalizer is overridden above.
// GC.SuppressFinalize(this);
}
#endregion
}
```

如果选择其他可能的代码修复方案，您会得到类似的结果，但实现方式会有所不同。尽管无法展示 Code 可以应用的所有代码修复方案的示例，但您需要记住的是，建议和代码修复都是基于代码问题的上下文，这是一个非常强大的功能，使 Visual Studio Code 成为一款独特的编辑器。

## 总结

Visual Studio Code 是一款以代码为中心的工具，开箱即用支持多种语言，提供语法着色、分隔符匹配、代码块折叠、多光标、代码片段和代码补全等编码功能，这些功能是所有受支持语言所共有的。

此外，TypeScript 和 C# 等语言通过集成工具（如 `IntelliSense`、`Go To Definition` 和 `Peek Definition`、`Find All References` 以及极其强大的 `Light Bulb`（它能在您键入时检测代码问题并根据上下文建议潜在修复方案））提供了所谓的进阶代码编辑体验。现在您已经了解了 Visual Studio Code 所提供的强大编码功能，接下来将学习如何将之用于单个源代码文件和结构化的文件夹。

