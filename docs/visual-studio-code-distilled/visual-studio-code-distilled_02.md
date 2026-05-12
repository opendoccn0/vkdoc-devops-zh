# 何时以及为何选择 Visual Studio Code

在学习如何使用 `Visual Studio Code`、它提供哪些功能以及如何改进代码编辑体验之前，你首先需要清楚其设计目的。`Visual Studio Code` 并非简单的代码编辑器，而是一个以编写代码为核心的强大环境。其主要目标是让任何使用不同操作系统（如 `Windows`、`Linux` 和 `macOS`）的开发人员都能更轻松地为 Web、移动和云平台编写代码，使你摆脱对专有开发环境的依赖。

为了更好地理解，我们来看一个基于 `ASP.NET Core` 的例子。`ASP.NET Core` 是微软推出的跨平台开源技术，可在 `Windows`、`Linux` 和 `macOS` 上运行，用于创建可移植的 Web 应用。如果强制要求你使用 `Microsoft Visual Studio 2017` 来构建跨平台、可移植的 Web 应用，你就不得不依赖这个集成开发环境（`IDE`）。也许你会说 `Visual Studio 2017 Community` 版是免费的，但它只能在 `Windows` 上运行。相比之下，尽管 `Visual Studio Code` 并非旨在替代其功能更强大、更完整的同类产品（比如它的“大哥”），但它可以运行在多种操作系统上，管理不同类型的项目以及最流行的多种语言。为此，`Visual Studio Code` 提供了以下核心功能：

*   内置对多种语言编码的支持，包括你在跨平台开发场景中常用的语言，具备高级编辑功能，并且可通过扩展性支持更多语言。
*   内建针对 `Node.js` 的调试器，并可通过扩展性支持其他调试器（如 `.NET Core` 和 `Mono`）。
*   基于流行的 `Git` 引擎的版本控制，提供了支持代码提交和分支的集成化协作体验，对于一款旨在处理任意语言（几乎）的工具而言，这是恰当的选择。

为了将所有功能恰当地整合到一个工具中，`Visual Studio Code` 提供了一种基于文件夹的编码环境，这使得处理那些未组织在项目中的代码文件变得简单，并为使用不同语言提供了统一的方式。基于这一前提，`Code` 提供了高级编辑体验，包含所有受支持语言的通用功能，以及某些语言特有的额外功能。正如你在本书中所学到的，`Code` 还通过提供自定义语言、语法着色、编辑工具、调试器以及大量的扩展点，让你可以轻松扩展其内置功能。它是一款以代码为中心的工具，主要聚焦于 Web 和跨平台代码。话虽如此，它并未提供开发更复杂、完整应用程序以及进行应用程序生命周期管理所需的所有功能，并且也并非某些开发平台的恰当之选。如果你必须做出选择，请考虑以下几点：

*   只有当你使用的语言能够通过调试器生成二进制文件和可执行文件时，`Visual Studio Code` 才能执行此操作。如果你使用的语言没有得到广泛支持（例如，`Visual Basic`），`Visual Studio Code` 将无法调用编译器。你可以通过实现任务自动化（详见第 `[8]` 章“自动化任务”）来解决这个问题，但这与集成编译过程是不同的。
*   `Visual Studio Code` 没有设计器，因此创建应用程序的用户界面只能通过手动编写所有相关代码来完成。可以想象，这对于某些语言和场景来说没问题，但对于某些类型的应用程序和开发平台来说，可能会非常复杂，尤其是在你习惯于使用 `Microsoft Visual Studio` 提供的强大图形工具的情况下。
*   它是一款通用工具，并非针对特定开发场景（例如构建 `Windows` 桌面应用程序）的恰当选择。

如果你的需求不同，可以考虑 `Microsoft Visual Studio 2017` 或 `Microsoft Visual Studio for Mac`，它们针对构建、测试、部署和维护多种类型的应用程序进行了优化。

现在，你对 `Code` 的目标有了更清晰的认识，可以准备好学习那些使其超越其他任何代码编辑器的强大编辑功能了。

## 安装和配置 Visual Studio Code

安装 `Visual Studio Code` 很容易。实际上，你只需在你喜爱的浏览器中访问 [`https://code.visualstudio.com`](https://code.visualstudio.com)，网页便会自动检测你的操作系统，并推荐相应的安装程序。图 `1-1` 展示了在 `Windows` 系统上该下载页面的外观。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig1_HTML.jpg](img/474995_1_En_1_Fig1_HTML.jpg)

图 1-1 Visual Studio Code 下载页面

在接下来的段落中，你将学习在所有受支持的系统上安装 `Code` 的技巧。

### 注意

撰写本文时最新的稳定版是 `1.27.2`，于 2018 年 8 月发布，版本名称为 `August Recovery`。

### 在 Windows 上安装 Visual Studio Code

`Visual Studio Code` 可以安装在 `Windows 7`、`8` 和 `10` 上。对于此操作系统，`Visual Studio Code` 提供了两种安装程序：全局安装程序和用户级安装程序。前者需要管理员权限才能安装，并使 `Code` 对所有用户可用。后者仅对当前登录的用户可用，且不需要管理员权限。

我推荐选择后者，尤其是在企业环境中工作且没有管理权限在电脑上安装软件时。你可以在图 `1-1` 中看到的**Download for Windows** 按钮会自动下载全局安装程序。如果你希望下载用户级安装程序，请点击按钮右侧的箭头，然后点击 **User Installer** 超链接。值得一提的是，`Visual Studio Code` 提供 `32 位` 和 `64 位` 两个版本。下载页面会自动推荐与你操作系统架构匹配的版本，但如果你希望下载其他安装程序，可以点击箭头，然后点击 **Other downloads**。

下载完成后，启动安装程序，然后按照引导步骤操作即可，就像你安装大多数 `Windows` 程序那样。在安装过程中，系统会提示你指定如何将 `Visual Studio Code` 的快捷方式集成到 `Windows` 的 shell 中。在 **Select Additional Tasks** 对话框中，请确保至少选择以下选项：

*   **Add “Open With Code” action to Windows Explorer file context menu**，允许你在资源管理器中右键单击代码文件，然后使用 VS Code 打开该文件。
*   **Add “Open With Code” action to Windows Explorer directory context menu**，允许你在资源管理器中右键单击文件夹，然后使用 VS Code 打开该文件夹。
*   **Add to PATH (available after restart)**，将 VS Code 的路径添加到 `PATH` 环境变量中，使你无需输入完整路径即可从命令行运行 `Visual Studio Code`。



### 注意
某些防病毒和系统保护工具（如 Symantec Endpoint Protection）可能会阻止安装一些被误报为威胁的文件。在大多数情况下，这不会影响 Visual Studio Code 的正常运行，但建议你在安装 Code 之前禁用保护工具；如果你没有提升的权限，可请管理员代为操作。

安装过程完成后，会有一个特定的对话框通知你。用户级安装程序的安装文件夹是 `C:\Users\proga\AppData\Local\Programs\Microsoft VS Code`，而全局安装程序的安装文件夹在 64 位系统上是 `C:\Program Files\Microsoft VS Code`，在 32 位系统上是 `C:\Program Files(x86)\Microsoft VS Code`。如果你在安装过程中选择了创建快捷方式，你将在“开始”菜单和桌面上找到 Visual Studio Code 的快捷方式。启动后，Visual Studio Code 的外观如图 1-2 所示。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig2_HTML.jpg](img/474995_1_En_1_Fig2_HTML.jpg)

*图 1-2*  
*在 Windows 上运行的 Visual Studio Code*

### 在 macOS 上安装 Visual Studio Code
在 macOS 上安装 VS Code 非常简单。从下载页面，只需点击 **Download for macOS** 按钮，等待下载完成。在 macOS 上，Visual Studio Code 作为一个独立的程序运行，因此你只需双击下载的文件即可启动应用程序。图 1-3 展示了在 macOS 上运行的 Visual Studio Code。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig3_HTML.jpg](img/474995_1_En_1_Fig3_HTML.jpg)

*图 1-3*  
*在 macOS 上运行的 Visual Studio Code*

### 在 Linux 上安装 Visual Studio Code
Linux 是一个非常流行的操作系统，存在许多衍生发行版，因此根据你使用的发行版，有不同的安装程序可用。对于 Ubuntu 和 Debian 发行版，你需要 `.deb` 安装程序。对于 Red Hat Linux、Fedora 和 SUSE 发行版，你需要 `.rpm` 安装程序。这个说明很重要，因为与 Windows 和 macOS 不同，浏览器可能无法自动检测你使用的 Linux 发行版，因此它会提供这两种选项。

安装完成后，你只需点击桌面上的“显示应用程序”按钮，然后点击 Visual Studio Code 快捷方式。图 1-4 展示了在 Ubuntu 上运行的 Visual Studio Code。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig4_HTML.jpg](img/474995_1_En_1_Fig4_HTML.jpg)

*图 1-4*  
*在 Ubuntu 上运行的 Visual Studio Code*

### 注意
如果你是 Windows 用户，并想在 Linux 发行版上尝试 Visual Studio Code，可以使用 Hyper-V 工具创建虚拟机。例如，你可以将最新的 Ubuntu 版本（`www.ubuntu.com/download/desktop`）作为 ISO 镜像安装，并将其用作 Hyper-V 中的安装媒体。在 macOS 上，你需要单独购买 Apple Parallels Desktop 软件来创建虚拟机，但基本上可以完成相同的操作。

### 本地化支持
Visual Studio Code 默认是英文界面，但可以本地化为许多其他支持的语言和区域。启动时，VS Code 会检查操作系统的语言，如果与英语不同，它会弹出一个提示，建议为你的操作系统区域安装语言包。本地化支持也可以手动启用。

为此，请选择 **查看** ➤ **命令面板**。当文本框出现在页面顶部时，输入以下命令：

```
> 配置显示语言
```

这将打开一个名为 `locale.json` 的文件，这是 Visual Studio Code 存储本地化信息的地方。图 1-5 显示了该文件在编辑器中的外观。如注释所示，其中有一个链接指向包含所有支持区域完整列表的文档。

### 注意
命令面板将在下一章中详细讨论。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig5_HTML.jpg](img/474995_1_En_1_Fig5_HTML.jpg)

*图 1-5*  
*更改 Visual Studio Code 的本地化设置*

例如，如果你想将本地化从英语改为意大利语，可以将 `en` 替换为 `it`，然后保存更改。重新启动后，Visual Studio Code 将下载所需的语言包并应用新的本地化设置。

### 更新 Visual Studio Code
Visual Studio Code 默认配置为在后台接收自动更新，微软通常每月发布一次更新。

### 注意
由于 VS Code 每月更新，你阅读时某些功能可能已更新，而另一些功能可能完全是新功能。这是你在阅读时需要牢记的必要说明，也是我还会提供官方文档链接的原因，以便你更容易跟上最新动态。

此外，你也可以手动检查更新：在 Windows 和 Linux 上通过 **帮助** ➤ **检查更新**，在 macOS 上通过 **Code** ➤ **检查更新**。如果你不希望接收自动更新，而是更喜欢手动更新，可以通过选择 **文件** ➤ **首选项** ➤ **设置**，然后在 **更新** 部分禁用后台更新选项。图 1-6 显示了一个示例。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig6_HTML.jpg](img/474995_1_En_1_Fig6_HTML.jpg)

*图 1-6*  
*禁用自动更新*

你将按照相同的步骤重新启用后台更新。每当 Visual Studio Code 收到更新时，你会收到一条通知，建议你重启 Code 以应用更改。更新后首次重启 Visual Studio Code 时，你将看到所安装版本的发行说明，如图 1-7 所示。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig7_HTML.jpg](img/474995_1_En_1_Fig7_HTML.jpg)

*图 1-7*  
*VS Code 发行说明*

发行说明包含新功能和更新功能的列表，以及指向文档中相应功能页面的超链接。



### 通过 Insiders 版本预览功能

默认情况下，Visual Studio Code 网站的下载页面允许您下载最新的稳定版本。不过，微软也会定期发布名为 Insiders 版本的 Visual Studio Code 预览版。您可以下载这些版本来提前了解即将向公众发布的新功能和更新。

Insiders 版本可以从 [`https://code.visualstudio.com/insiders`](https://code.visualstudio.com/insiders) 下载，其安装步骤与之前针对各操作系统描述的相同。它们的图标颜色不同，通常是**绿色**图标而非蓝色图标，并且在应用程序栏中显示的名称是 `Visual Studio Code - Insiders` 而非 `Visual Studio Code`（见图 1-8）。

![../images/474995_1_En_1_Chapter/474995_1_En_1_Fig8_HTML.jpg](img/474995_1_En_1_Fig8_HTML.jpg)

**图 1-8** Visual Studio Code Insiders 版本

Insiders 版本和稳定版本可以并排运行而不会出现任何问题。由于它们各自拥有独立的环境，您在稳定版本上进行的设置自定义和安装的扩展不会自动应用于 Insiders 版本，反之亦然，因此您需要重新进行配置。

Insiders 版本是了解 Visual Studio Code 即将推出哪些功能的好方法，但由于它们并非稳定的最终版本，因此不建议在生产环境中使用，也不建议用于您将要发布到生产环境的代码。

## 本章小结

Visual Studio Code 不仅仅是一个简单的代码编辑器，而是一个为 Web、移动和云开发优化的全功能开发环境。在本章中，您了解了如何在 Windows、macOS 和 Linux 发行版上安装 Visual Studio Code，学习如何选择合适的安装程序并微调安装过程。您还了解了如何配置本地化和更新。最后，您了解了 Insiders 版本，它提供了对即将发布且尚未正式上线的功能的预览。

现在您已准备好使用您的环境，是时候开始探索 Visual Studio Code 提供的令人惊叹的功能了。下一章将带您熟悉开发环境，然后在第 3 章“语言支持与代码编辑功能”中，您将看到所有使 Visual Studio Code 成为一个功能丰富、强大的跨平台编辑器的出色代码编辑功能。

