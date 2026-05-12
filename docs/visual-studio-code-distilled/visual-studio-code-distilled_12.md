# Visual Studio Code 中的源代码管理

Visual Studio Code 通过扩展性支持不同的源代码管理提供程序，但它提供了对 Git 的内置支持。Git（`https://git-scm.com/`）是一个非常流行的分布式跨平台版本控制引擎，它使小型和大型项目的协作变得更加容易。其流行的原因之一是 Git 是开源的，因此它一直受到大型开源社区的喜爱。

Visual Studio Code 可以与任何 Git 仓库（例如 GitHub 或 Visual Studio Team Services）配合使用，并提供了一种集成方式来管理您的代码提交。

请注意，本章不是 Git 指南；而是用来学习 Visual Studio Code 如何与 Git 配合使用的地方，因此，如需了解更多信息，请访问 Git 官方页面。另外，请记住，Visual Studio Code 要求在本地安装 Git 引擎，所以请确保您的机器上已安装它，或者从 `https://git-scm.com/downloads` 下载它。为了演示 Git 版本控制如何与 Visual Studio Code 配合使用，我将使用一个名为 `Greeter` 的小型 TypeScript 项目，该项目位于微软的 TypeScript 示例仓库中（`https://github.com/Microsoft/TypeScriptSamples`）。您可以将该仓库下载到您的系统上，并将 `Greeter` 子文件夹解压到磁盘上。显然，您完全可以自由地使用其他示例或您选择的任何项目，无论使用哪种语言。此时，在 Visual Studio Code 中打开该项目，即可开始在源代码上进行协作。

## 下载其他源代码管理提供程序

正如我之前提到的，VS Code 通过扩展性支持其他源代码管理器（也称为 SCM）。您可以打开扩展栏并在搜索框中输入 `SCM providers`，以查找针对其他源代码管理引擎的第三方扩展。图 7-1 显示了一个示例，其中展示了如何选择一个添加了对 Subversion 引擎（`https://subversion.apache.org`）支持的扩展。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig1_HTML.jpg](img/474995_1_En_7_Fig1_HTML.jpg)

图 7-1 安装额外的源代码管理提供程序

因为 VS Code 默认只提供对 Git 的内置支持，所以本章将不讨论其他源代码管理提供程序。如果您希望安装 SCM 扩展，请务必参考其生产商提供的文档。

