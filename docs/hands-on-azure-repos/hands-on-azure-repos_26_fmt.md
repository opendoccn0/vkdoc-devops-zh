# 7. 开始使用 Azure Git Repos

Git 是一种受众多开发者欢迎的流行版本控制系统。Git 能够在任何平台上使用，并且几乎可以与任何开发工具协同工作，这使其成为一个优秀的版本控制系统。Azure DevOps 服务附带 Azure Git Repos，你可以将其与你偏好的开发工具一起使用。Azure Git Repos 还提供与 Azure Boards 和 Azure Pipelines 的紧密集成。你可以利用 Azure Boards 的功能来跟踪需求及其实现过程，并且可以轻松地结合 Azure Git Repos 中的代码自动执行构建和部署。

在本章中，让我们探索如何开始使用 Azure Git Repos，并使用它与 Visual Studio 和 Visual Studio Code 一起开发代码。希望你已熟悉一般的 Git 概念，因为本章将介绍如何使用 Azure Git Repos。

## 第 7-1 课：创建 Azure Git 仓库

如本系列《操作实践 Azure Boards》一书中所述，你可以创建带有 Azure Git Repos 或 Team Foundation 版本控制的团队项目。无论团队项目是如何创建的，你都可以在 Azure DevOps 中为你的团队项目添加更多 Azure Git 仓库。在本课中，让我们重点介绍如何创建一个带有 Azure Git Repos 的团队项目，以及如何向使用 TFVC 创建的团队项目添加 Azure Git 仓库。

### 使用 Azure Git 仓库创建团队项目

在 Azure DevOps Services 中，你可以创建一个团队项目，并选择要为该项目设置的默认版本控制类型。创建团队项目在本系列丛书中的 *《Azure Boards 实战》* 一书中有详细说明。选择 `Git` 作为版本控制系统，并创建一个名为 `LearnGit` 的团队项目。见图 7-1。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig1_HTML.jpg](img/483399_1_En_7_Fig1_HTML.jpg)

**图 7-1** 使用 Git 创建团队项目

项目创建完成后，转到左侧菜单中的 `Repos`。此时会创建一个空的 Git 仓库。见图 7-2。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig2_HTML.jpg](img/483399_1_En_7_Fig2_HTML.jpg)

**图 7-2** 空的 Git 仓库

让我们先概览一下图 7-2 中展示的功能。我们将在接下来的几章中详细讨论其中的一些选项。

1.  你可以点击 `Files` 子菜单项来查看仓库中的文件。

2.  此页面上会列出该仓库的提交记录。

3.  此页面让你可以查看代码推送。

4.  在此页面上可以管理分支。

5.  你可以从此页面管理拉取请求。

6.  你可以复制克隆 URL，以便使用开发工具或 Git 命令行克隆该仓库。

7.  “生成 Git 凭据”允许你定义访问该 Git 仓库的凭据。或者，你可以点击链接创建一个范围限定于代码的个人访问令牌 (PAT)。见图 7-3。PAT 的创建在本系列丛书中的 *《Azure Boards 实战》* 一书中有详细说明。

   ![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig3_HTML.jpg](img/483399_1_En_7_Fig3_HTML.jpg)

   **图 7-3** Git 凭据

8.  此按钮和下拉菜单允许你选择首选的开发工具，并在该工具中克隆仓库。

9.  你可以使用这些命令通过命令行推送本地仓库。

10. 你可以使用此选项，在当前 Azure DevOps 组织中导入一个远程 Git 仓库或 TFVC 仓库。

11. 你可以使用 `.gitignore` 文件来初始化你的仓库。

### 在团队项目中创建额外的 Git 仓库

与每个项目只能有一个 TFVC 仓库不同，你可以在一个团队项目中创建多个 Git 仓库。要创建额外的 Git 仓库，你可以使用面包屑导航中 Git 或 TFVC 仓库名称附近的小下拉选项。然后点击“新建仓库”。见图 7-4。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig4_HTML.jpg](img/483399_1_En_7_Fig4_HTML.jpg)

**图 7-4** 新建仓库

然后，你可以为新 Git 仓库提供一个名称，选择 `Git` 作为仓库类型，并通过点击 `Create` 按钮来创建新仓库。在创建仓库时，你可以创建一个 `.gitignore` 文件来初始化它。见图 7-5。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig5_HTML.jpg](img/483399_1_En_7_Fig5_HTML.jpg)

**图 7-5** 创建 Git 仓库

在本课中，你学习了如何创建 Azure Git 仓库，以及如何使用 Git 仓库创建一个新的团队项目。此外，我们还了解了新建 Git 仓库的空仓库页面上可用的选项。

## 第 7-2 课：克隆 Azure Git 仓库

本书将在 Windows 环境下使用 Visual Studio 和 Visual Studio Code 来操作 Azure Git 仓库。不过，你也可以在其他开发工具中以及 Linux 和 macOS 环境下使用 Azure Git 仓库。

**先决条件：** 要使用 Git，你需要为你的操作系统安装 Git；你可以从 [`https://git-scm.com/downloads`](https://git-scm.com/downloads) 下载。你已按照上一课的步骤创建了一个 Azure Git 仓库。

### VS Code

要克隆 Azure Git 仓库，请从上一课讲到的空 Azure Git 仓库页面中复制克隆 URL。打开 Visual Studio Code（你可以从 [`https://code.visualstudio.com/`](https://code.visualstudio.com/) 下载并安装 Visual Studio Code）。在 VS Code 的菜单中，点击 **查看** ➤ **命令面板**，或按 **Ctrl+Shift+P**。在命令面板中，输入 `Git:Clone`。见图 7-6。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig6_HTML.jpg](img/483399_1_En_7_Fig6_HTML.jpg)

**图 7-6** 运行 `Git:Clone` 命令

然后将克隆 URL 粘贴到命令面板中，并按 **Enter**。见图 7-7。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig7_HTML.jpg](img/483399_1_En_7_Fig7_HTML.jpg)

**图 7-7** 在 VS Code 中粘贴 Git 仓库克隆 URL

将会弹出一个对话框，要求选择克隆的本地文件夹路径。导航并选择一个文件夹来克隆仓库，然后在弹出窗口中点击 **选择仓库位置** 按钮。克隆仓库后，VS Code 会提示你打开该仓库。见图 7-8。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig8_HTML.jpg](img/483399_1_En_7_Fig8_HTML.jpg)

**图 7-8** 打开仓库

如果你没有通过上述选项打开仓库，可以转到 VS Code 的菜单，选择 **文件** ➤ **打开文件夹**，然后在出现的弹出窗口中选择并打开仓库文件夹。

### Visual Studio

在 Visual Studio 中，要克隆并使用 Azure Git 仓库，你必须先连接到团队项目。在 Visual Studio 的 **Team Explorer** 窗口中，点击 **管理连接** 工具栏图标，然后依次点击 **管理连接** 和 **连接到项目**。见图 7-9。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig9_HTML.jpg](img/483399_1_En_7_Fig9_HTML.jpg)

**图 7-9** 连接到团队项目

将会出现一个对话框窗口，你可以选择或添加有权访问 Azure DevOps 组织的 Microsoft 帐户或组织帐户。然后，你可以展开 Azure DevOps 组织并查看团队项目。展开 `LearnGit` 团队项目并选择 Git 仓库。提供一个本地路径来克隆仓库，然后点击 **克隆** 按钮。见图 7-10。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig10_HTML.jpg](img/483399_1_En_7_Fig10_HTML.jpg)

**图 7-10** 克隆仓库

点击 **克隆** 按钮后，你会看到仓库已成功克隆到 Visual Studio Team Explorer 中。见图 7-11。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig11_HTML.jpg](img/483399_1_En_7_Fig11_HTML.jpg)

**图 7-11** 在 VS 中克隆的 Azure Git 仓库

在本课中，我们讨论了如何使用 Visual Studio Code 或 Visual Studio 克隆 Azure Git 仓库。