# 9. 使用命令行操作 Azure Git Repos

使用 Git 进行源代码管理的开发者大多使用命令行来执行操作，例如克隆仓库和拉取/推送代码。许多编辑器（如 Visual Studio 或 Visual Studio Code）都支持通过菜单项执行 Azure Git 仓库的操作。然而，习惯将 Git 作为版本控制系统的开发者可能更喜欢使用命令行来处理 Git 仓库。

在本章中，让我们看一些使用 Azure Git 仓库命令行来克隆仓库、推送代码、拉取他人更改等的示例。如果你刚开始接触 Git 仓库，本章将帮助你基本了解如何将命令行与 Azure Git 仓库结合使用。

## 第 9-1 课：命令行入门

作为第一课，我们需要准备好我们的开发机器，以便使用 Git 命令行操作 Azure Git 仓库。让我们看看如何设置一台机器以使用 Git 的命令行。

让我们安装 Visual Studio Code 作为本章代码编辑的首选编辑器。由于本章使用 Windows 10 作为操作系统，我们可以从 [`https://code.visualstudio.com/#alt-downloads`](https://code.visualstudio.com/%2523alt-downloads) 下载适用于 Windows 的 VS Code 并将其安装在机器上。你可以选择安装用户安装程序来为当前用户设置 VS Code，或者下载系统安装程序以安装给它所有用户。在你的机器上安装 DotNet Core SDK。你可以从 [`https://dotnet.microsoft.com/download`](https://dotnet.microsoft.com/download) 下载它。

你必须为你的操作系统安装 Git，以便能够创建本地 Git 仓库并使用 Git 命令。请访问 [`https://git-scm.com/downloads`](https://git-scm.com/downloads) 并为你的操作系统下载 Git。在本章中，你将使用 Windows 作为操作系统。因此，让我们下载适用于 Windows 的 Git，如果尚未安装，则将其安装到机器上。安装时，选择 VS Code 作为 Git 的默认编辑器。见图 9-1。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig1_HTML.jpg](img/483399_1_En_9_Fig1_HTML.jpg)

图 9-1 设置 VS Code 作为 Git 的默认编辑器

让我们获取 Azure CLI 并将 Azure DevOps 扩展添加到 Azure CLI，这样我们就可以通过命令行处理 Azure Git 仓库。你可以按照 [`https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest`](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli%253Fview%253Dazure-cli-latest) 上的说明安装 Azure CLI。安装好 Azure CLI 后，以管理员模式打开一个 PowerShell 窗口。然后执行 `az --version` 检查安装的版本。见图 9-2。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig2_HTML.jpg](img/483399_1_En_9_Fig2_HTML.jpg)

图 9-2 Azure CLI

要将 Azure DevOps 扩展添加到 Azure CLI，请执行 `az extension add --name azure-devops`。然后你可以执行 `az --version` 来检查 Azure DevOps 扩展是否已安装。见图 9-3。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig3_HTML.jpg](img/483399_1_En_9_Fig3_HTML.jpg)

图 9-3 Azure DevOps 扩展

在本课中，我们设置了 VS Code 作为代码编辑器，并设置了适用于 Windows 的 Git 以支持 Windows 10 机器上的 Git 操作。然后我们设置了 Azure CLI 和 Azure DevOps 扩展以支持 Azure Git 仓库的命令行。你可以在 Linux 或 macOS 环境中使用相同的工具，并以类似方式完成本章的课程。



