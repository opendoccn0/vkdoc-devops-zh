# 10. 创建和共享包

你在项目中经常使用多少第三方包？像 jQuery、Twitter Bootstrap、AngularJS 和 NHibernate 这样的包非常流行，它们来自各种第三方开发者和公司。微软在其自身项目中使用越来越多的开源技术。ASP.NET MVC、Web API、Roslyn、Entity Framework 以及各种用于 Visual Studio Team Services 的扩展和实用程序都是微软在 GitHub 上托管的一些项目。当然，你可能也有一些自己重用或与组织内其他项目共享的项目。但是，如何跟踪所有这些共享组件呢？共享代码和使用第三方组件，同时又能有效管理你使用的包，最佳方法是什么？这就是本章要讨论的内容。你将了解 VS Team Services 提供的包管理功能。你将创建自己的包，并使用这些功能与你的团队共享。

## 什么是包？

首先，讨论一下“包”是什么以及当前如何分发包是很有必要的。以 jQuery 为例，它是 Web 开发者非常流行的一个库。如果你访问 [`http://jquery.com`](http://jquery.com/)，会看到一个醒目的“Download jQuery”按钮，你可以从中下载两个不同版本（参见图 10-1）。接着查看可供下载的包列表，你需要在 jQuery 1.x 和 2.x 的压缩版、未压缩版和映射文件之间做出选择。你知道自己需要哪个吗？如果你有使用 JavaScript 库的经验，你可能三个都需要！压缩版用于生产环境，未压缩版用于开发环境，而映射文件则用于将压缩版映射到未压缩版。

![A346706_1_En_10_Fig1_HTML.jpg](img/A346706_1_En_10_Fig1_HTML.jpg)

图 10-1. 你可以从 jQuery 官网下载 jQuery

如果你下载了未压缩版，会得到一个名为 `jquery-1-11.3`（至少针对此版本）的单一文件。如果你想使用这个 JavaScript 文件，你可能会将其复制到 Web 应用程序的 `scripts` 文件夹中，并在 HTML 文件中引用它，以便在运行时加载。jQuery 的一个优点是它没有任何依赖项。这使得下载并包含这一个文件变得很容易。但试想一下，如果你想使用一个带有依赖项的包。例如，Bootstrap 依赖于 jQuery。单独下载所有这些文件并将它们放置到正确的位置是可行的，但你可以预见，当项目变得更大时，这种方式很快就会难以为继。

幸运的是，有一种更简单的方式来处理包。包管理器允许你安装包及其依赖项，无需手动前往它们的网站下载文件并将其放入你的项目。最好通过一个示例来解释这一点。NuGet 是一个在 .NET 项目中常用于分发包的包管理器。假设你想向一个新项目添加 `EntityFramework`。如果你在 Visual Studio 中打开你的空项目，可以通过依次选择“工具” ➤ “NuGet 包管理器” ➤ “管理解决方案的 NuGet 包”来查看 NuGet 包管理器。这会打开图 10-2 所示的页面。

![A346706_1_En_10_Fig2_HTML.jpg](img/A346706_1_En_10_Fig2_HTML.jpg)

图 10-2. Visual Studio 中的 NuGet 包管理器

如你所见，顶部的包是 `EntityFramework`。如果你选择你的项目并点击“安装”，`EntityFramework` 的二进制文件会被下载到你的项目中，并会进行配置更改。如果你在解决方案资源管理器中查看，会看到一个 `App.config` 文件（如果你正在构建 Web 项目，则是 `Web.config` 文件）被添加，其内容如下：

新增了一个 `configSection`，用于配置 `EntityFramework` 以使用你的 `localdb`（随 Visual Studio 安装的 SQL Server 开发版本）。由于初始项目是空的，配置文件会随新内容一起添加。如果你已有 `config` 文件，NuGet 足够智能，可以附加上新的更改，而不会完全覆盖你的设置。除了配置设置外，还添加了两个引用：`EntityFramework` 和 `EntityFramework.SqlServer`。检查这两个引用的属性，你会看到它们指向存储在你的“解决方案”文件夹中的一个 `packages` 文件夹。图 10-3 显示了你安装的 `EntityFramework` 包的文件树。在根目录下，有一个扩展名为 `nupkg` 的文件。这就是被复制到你解决方案中的实际 NuGet 包。如果你将扩展名改为 `.zip`，就可以像打开普通 ZIP 文件一样打开它。它包含 `content`、`lib` 和 `tools` 文件夹，以及描述内容以及如何安装包的元数据文件。`content` 文件夹包含两个转换文件。这些文件包含更新或创建你的 app 或 web 配置文件的逻辑。`lib` 文件夹包含针对 .NET 4.0 或 .NET 4.5 所需的 DLL。最后，`tools` 文件夹包含一组脚本和可执行文件，用于首先安装 `EntityFramework`，随后与之配合使用。

![A346706_1_En_10_Fig3_HTML.jpg](img/A346706_1_En_10_Fig3_HTML.jpg)

图 10-3. 安装 EntityFramework 包时复制到解决方案中的文件

如你所见，NuGet 包远不止是一些你手动下载的 DLL。它是一组关于如何将文件添加到项目甚至配置项目的指令。但是这个包从哪里来的呢？

如果你回头看图 10-2，你会看到右上角有一个名为“包源”的下拉菜单。默认情况下，你可以选择 `nuget.org` 或“Microsoft 和 .NET”。这些包源指向一个 URL。例如，`nuget.org` 指向 [`https://api.nuget.org/v3/index.json`](https://api.nuget.org/v3/index.json)。如果在浏览器中打开此 URL，你会得到一个 JSON 对象，它定义了其他可用于查询 NuGet 的 URL，并且当你按名称搜索包时，它会提供自动完成搜索的功能。访问 [`https://api-v3search-0.nuget.org/query`](https://api-v3search-0.nuget.org/query) 会返回一个包含可用包信息的大型 JSON 对象。这就是你在 Visual Studio 中使用 NuGet 包管理器时看到的美观显示的数据。这些包是如何最终出现在 NuGet 上的？有人花时间构建了你在 `EntityFramework` 示例中看到的 `nupkg` 文件，然后将这个包上传到 NuGet。NuGet 对所有人都是公开的。你可以自由创建一个帐户，然后使用你的凭据上传你自己的包。这些包随后将可供你和他人使用。

如果你不希望你的包对所有人免费开放，你可以使用适用于 VS Team Services 的包管理功能来托管你自己的源。然后你可以将包添加到这个源，只有拥有正确 URL 和凭据的人才能连接到此源并下载包。这意味着你可以使用包管理在你组织内部分发共享组件。你不再需要将这些组件存储在网络共享或版本控制系统中。相反，VS Team Services 为你提供了一个安全的集中式位置来管理包。

如果你想要限制某些包的使用，也可以采用这种方法。以采用所谓“著佐权”（copyleft）许可证发布的软件为例。强著佐权许可证允许你自由使用某些软件，但要求你的产品采用相同的许可证并以开源形式发布。如果你在不知情的情况下使用了带有著佐权许可证的组件，你仍然需要将你的产品开源。在某些情况下这没问题，但如果你不希望将自己的知识产权开源，那么关注你使用了哪些包就至关重要了。

安全问题也是如此。开源包并非没有风险。有些包存在漏洞，这些漏洞有时会在后续版本中修复，或者尚未修复。将包的使用限制在一个良好、已知的集合中就能消除这些问题。相比使用像 `NuGet` 这样的公共包源，你可以限制你的开发者仅使用内部的、受管理的源。如果开发者需要一个内部源中没有的新包，他们可以请求添加这个包，这样你就能验证新包的许可证结构和安全性。

到目前为止，我们一直将 `NuGet` 视为包管理器的一个流行示例。但 `NuGet` 并非唯一的包来源。例如，在第 9 章创建自定义构建任务时，你使用了名为 `npm` 的东西：即 Node 包管理器。`Node.js` 是一个 JavaScript 运行时，可以运行你的服务器端 JavaScript 代码。`Node.js` 包生态系统允许你安装数十万个包。`npm` 专注于服务器端框架，而 `Bower` 是另一个专注于客户端库的包管理器。`Bower`、`npm` 和 `NuGet` 都在 ASP.NET MVC 5 应用程序中用作包管理器。

如果你基于 Web 应用程序模板创建一个新的 ASP.NET MVC 5 应用程序，会得到一系列文件，如图 10-4 所示（确保选择“显示所有文件”）。`references` 文件夹不再包含对单个 DLL 的引用，而是引用了 `NuGet` 包。`bower.json` 文件包含了你想要使用的所有 `Bower` 包的列表，而 `package.json` 则引用了所有 `npm` 包。这些其他的包管理器具有与 `NuGet` 类似的能力；只是它们的使用场景不同。

![A346706_1_En_10_Fig4_HTML.jpg](img/A346706_1_En_10_Fig4_HTML.jpg)

**图 10-4.** ASP.NET MVC 应用程序通过包管理来处理其所有引用

现在你已经了解了什么是包，以及 .NET 生态系统中使用了哪些包管理器，接下来可以深入探讨 VS Team Services 为你提供的包管理功能了。

> **注意**
>
> 创建 `NuGet` 包超出了本书的讨论范围。如果你想了解如何创建自己的包，可以查阅 [`http://docs.nuget.org/create`](http://docs.nuget.org/create) 获取更多信息。

### Visual Studio Team Services 的包管理

微软以扩展的形式提供包管理，你可以将其安装到你的帐户中。如果你导航到 [`https://marketplace.visualstudio.com/#VSTS`](https://marketplace.visualstudio.com/#VSTS) 上的市场，就会看到可用于 VS Team Services 的扩展列表。然后你可以导航到包管理（参见图 10-5）并选择“安装”以将扩展添加到你的帐户。

![A346706_1_En_10_Fig5_HTML.jpg](img/A346706_1_En_10_Fig5_HTML.jpg)

**图 10-5.** 你可以在市场上找到包管理扩展

包管理是一个为你的整个帐户全局安装的扩展。你可以通过导航到你的一个团队项目并选择“包”中心来访问它。如图 10-6 所示，包管理基于源（feeds）。源是一个包集合，你可以与你组织中的团队共享。你可以对源设置安全权限，以允许人员读取和贡献包。要创建一个源，只需点击图 10-6 中绿色的 + 图标。要创建你的源，你需要输入名称、描述和权限设置。

![A346706_1_En_10_Fig6_HTML.jpg](img/A346706_1_En_10_Fig6_HTML.jpg)

**图 10-6.** 包管理作为一个中心已添加到你的帐户中

一个源有三个访问级别。作为**所有者（Owner）**，你可以重命名和删除你的源。**贡献者（Contributor）** 被允许向源添加包，**读者（Reader）** 可以消费你源中的包。默认情况下，你的 Team Build 帐户也会被添加为贡献者。这允许你自动添加在自动构建过程中创建的包，并将它们分发到你的团队。

当你创建一个新的源时，包管理会显示一个重要的入门步骤列表，帮助你开始使用新源（见图 10-7）。例如，你可以从 `nuget.org` 获取 `jQuery` 包，并将其添加到一个名为 `AllowedExternalPackages` 的新源中。当你将页面顶部显示的工具切换到 `NuGet 3.x` 时，你会看到逐步说明。首先，你需要从 [`http://nuget.org`](http://nuget.org/) 下载 `nuget.exe`，并打开一个指向你的 `nuget.exe` 文件位置的命令行。然后点击“生成 NuGet 凭据”（Generate NuGet Credentials）。这会给你一个命令，你可以复制/粘贴到你的命令行中。这个命令看起来像这样：

![A346706_1_En_10_Fig7_HTML.jpg](img/A346706_1_En_10_Fig7_HTML.jpg)

**图 10-7.** 你可以从向新的空源添加包开始

```
nuget sources add -name "AllowedExternalPackages" -source https://.pkgs.visualstudio.com/DefaultCollection/_packaging/AllowedExternalPackages/nuget/v3/index.json -username "...." -password "..."
```

运行此命令后，`AllowedExternalPackages` 源就会作为包源添加到你的全局 NuGet 配置中。你现在可以通过首先从 `NuGet.org` 下载一个包，然后将其上传到你自己的内部源来测试这一点，运行：

```
nuget install jQuery
nuget push jQuery.2.1.4\jQuery.2.1.4.nupkg -Source https://.pkgs.visualstudio.com/DefaultCollection/_packaging/AllowedExternalPackages/nuget/v3/index.json -ApiKey VSTS
```

第一个命令从 `NuGet.org` 下载 `jQuery` 包。`jQuery` 包会安装在你当前路径的一个子文件夹中。然后你获取 `jQuery` 的 `nupkg` 包，并使用第二个命令将其添加到你自己的源中。

如果你现在导航到 VS Team Services 中的包管理，你会看到你新的源及其中的 `jQuery` 包，如图 10-8 所示。如你所见，不仅列出了包的名称，还有描述以及如何安装包的说明。这些信息包含在你刚刚推送到源中的 `jQuery` `nupkg` 包里。

![A346706_1_En_10_Fig8_HTML.jpg](img/A346706_1_En_10_Fig8_HTML.jpg)

**图 10-8.**

`jQuery` 包现已添加到你的 `AllowedExternalPackages` 源中。

大多数情况下，你不会希望通过命令行来使用 NuGet。相反，你更希望在 Visual Studio 中直接管理你的源。打开 Visual Studio，导航至 **工具** ➤ **选项** ➤ **NuGet 包管理器** ➤ **包源**，即可添加新的包源，如图 10-9 所示。如果你之前通过命令行添加了包源，那么新的源会直接出现在 `Package Sources` 窗口中。如果没有，你也可以在此窗口中点击绿色的 `+` 图标，然后输入包源的名称和 URL 来添加。

![A346706_1_En_10_Fig9_HTML.jpg](img/A346706_1_En_10_Fig9_HTML.jpg)

图 10-9. 你可以在 Visual Studio 中配置包源

你还可以通过取消选中来禁用包源。这允许你禁用 `NuGet.org` 作为包源，并仅使用你自己的内部源。为团队中的每个开发者都配置此项可能会很麻烦。如果有人忘记禁用 `NuGet.org` 包源，他们就可以轻松安装未经你组织验证的包。如果你想强制所有开发者都使用此配置，有一个 NuGet 包可以帮助你一次性配置好解决方案，然后该配置会自动应用于所有处理该解决方案的开发者。

打开 PowerShell 会话，并将其定位到项目的根目录，然后运行以下命令来初始化你的 NuGet 配置：

```
Invoke-WebRequest https://dist.nuget.org/win-x86-commandline/latest/nuget.exe -OutFile nuget.exe
.\nuget.exe install -OutputDirectory packages Microsoft.VisualStudio.Services.NuGet.Bootstrap
.\packages\Microsoft.VisualStudio.Services.NuGet.Bootstrap.*\tools\Bootstrap.ps1
rm .\NuGet.exe
```

第一个命令是下载 `NuGet.exe` 并将其存储到工作文件夹的简便方法。第二个命令会下载 `Microsoft.VisualStudio.Services.NuGet.Bootstrap` 包，并将其存储在当前目录下的 `packages` 文件夹中。作为该包的一部分，你会获得一个用于初始化环境的引导 PowerShell 脚本。运行此文件后，你会得到一个 `nuget.config` 文件和一个 `init` PowerShell 文件。要初始化开发者环境，你需要运行 `init` PowerShell 文件。这将下载最新的 NuGet 工具并配置身份验证。`nuget.config` 文件包含你希望在项目中使用的包源：

```
<!-- 如果存在，则忽略先前定义的源 -->
<packageSources>
  <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  <add key="AllowedExternalPackages" value="https://.pkgs.visualstudio.com/DefaultCollection/_packaging/AllowedExternalPackages/nuget/v3/index.json" />
</packageSources>
```

你可以通过复制行 `<add key="..." value="..." />` 并将 `key` 设置为你源的名称，`value` 设置为从 Web Access 复制的 URL，以此将自己托管在 VS Team Services（或其他位置）上的源添加到该文件中。为以这种方式配置的项目运行 VS Team Services 构建时，务必在构建定义中添加 NuGet Installer 任务（参见图 10-10）。你需要使用 `nuget.config` 文件的路径来配置此任务。然后，NuGet Installer 任务会负责从正确的包源下载你的包。

![A346706_1_En_10_Fig10_HTML.jpg](img/A346706_1_En_10_Fig10_HTML.jpg)

图 10-10. NuGet Installer 任务确保你的构建知道在哪里找到你的包

向源中添加包的常用方法是使用 Team Build。这让你可以编译项目并自动将包添加到源中。为实现此目的，有两个开箱即用的包：NuGet Packager 和 NuGet Publisher（参见图 10-11）。

![A346706_1_En_10_Fig11_HTML.jpg](img/A346706_1_En_10_Fig11_HTML.jpg)

图 10-11. 使用 NuGet Packager 和 NuGet Publisher 任务来发布你的包

Packager 任务会在你的仓库中搜索所有 `nuspec` 文件，并为这些文件创建 NuGet 包。当将 Publish 任务指向内部源时，你只需输入源的 URL 即可将包发布到该源。

目前，“包管理”仅支持 NuGet 包。在未来的版本中，“包管理”将同时支持 NPM 和 Maven。总体思路将保持不变；你只是可以添加其他包类型的源，并在项目中使用它们。

### 总结

拥有一种简便的方法来共享第三方和内部组件，是迈向 DevOps 的重要一步。VS Team Services 的“包管理”功能帮助你托管自己的源，并在项目中使用它们。你可以轻松添加现有的 NuGet 包，或将自己的包添加到源中。然后，你可以引导开发者环境，以确保所有开发者都使用这些源。你还可以将“包管理”与你的构建过程集成。你可以在运行构建时安装包，并创建包和将它们发布到你的源中。

在下一章中，你将了解 VS Team Services 中广泛的测试功能。