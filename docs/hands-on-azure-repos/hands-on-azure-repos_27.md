# 第 7-3 课：创建代码并推送到 Azure Git 仓库

按照上一课的说明在 VS Code 中打开仓库文件夹后，即可开始向其中添加代码文件。本课将进一步讲解如何使用 Visual Studio 将代码添加到 Azure Git 仓库。

**先决条件**：请先完成上一课的内容，并使用 VS Code 和 VS 克隆了一个 Azure Git 仓库。

在 Visual Studio Code 中已打开的仓库文件夹中添加一个示例代码文件。添加代码后，您将在 VS Code 中看到待处理的更改。见图 7-12。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig12_HTML.jpg](img/483399_1_En_7_Fig12_HTML.jpg)

**图 7-12** 示例代码

接着，您可以添加注释，并使用 VS Code 的“源代码管理”菜单来暂存、提交并推送更改。提交操作会将更改提交到本地 Git 仓库，推送操作则会将更改推送到远程 Azure Git 仓库。见图 7-13。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig13_HTML.jpg](img/483399_1_En_7_Fig13_HTML.jpg)

**图 7-13** Git 的“源代码管理”菜单选项

如果在 Azure DevOps Web 门户中查看该仓库，您会看到示例代码文件现在位于 Azure Git 仓库的 `master` 分支中。见图 7-14。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig14_HTML.jpg](img/483399_1_En_7_Fig14_HTML.jpg)

**图 7-14** `master` 分支中的代码

要将 `master` 分支中的更改同步到 Team Explorer 中的 Visual Studio，请单击“分支”。见图 7-15。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig15_HTML.jpg](img/483399_1_En_7_Fig15_HTML.jpg)

**图 7-15** 同步菜单项

然后展开远程分支，右键单击 `master` 分支，再在上下文菜单中单击“签出”。见图 7-16。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig16_HTML.jpg](img/483399_1_En_7_Fig16_HTML.jpg)

**图 7-16** 签出菜单项

如果在文件夹视图中打开解决方案资源管理器，您将看到从 VS Code 推送的文件已在本地仓库中可用，并签出到了 `master` 分支。见图 7-17。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig17_HTML.jpg](img/483399_1_En_7_Fig17_HTML.jpg)

**图 7-17** 更改出现在 VS 中

现在，让我们尝试从 VS 向仓库添加项目。您可以在 Team Explorer 的“解决方案”下单击“新建”来添加新解决方案。见图 7-18。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig18_HTML.jpg](img/483399_1_En_7_Fig18_HTML.jpg)

**图 7-18** 新建解决方案

然后添加一个 ASP.NET Core 项目。（请确保您的机器上已有所需的 .NET Core SDK。可从 [`https://dotnet.microsoft.com/download`](https://dotnet.microsoft.com/download) 下载 .NET Core SDK。）当您使用图 7-18 所示的“新建解决方案”按钮开始创建新解决方案时，新解决方案的路径将自动设置为仓库文件夹。

添加解决方案后，请生成该解决方案。接着，在 Team Explorer 中单击“更改”。在 Team Explorer 的“更改”页面上，您可以右键单击无需提交的本地项目并将其忽略，这将添加一个 `.gitignore` 文件。单击“更改”页面上的 + 号以暂存更改。见图 7-19。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig19_HTML.jpg](img/483399_1_En_7_Fig19_HTML.jpg)

**图 7-19** 忽略本地项目

您可以提供注释，然后提交暂存的更改。与在 Azure Git 仓库中执行提交时一样，您可以关联工作项。还有一个“临时存放”选项，其用途与我们在 TFVC 中使用搁置集类似，我们将在本章后续部分讨论。见图 7-20。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig20_HTML.jpg](img/483399_1_En_7_Fig20_HTML.jpg)

**图 7-20** 提交暂存的更改

然后，您可以同步以共享更改，这将执行拉取和推送操作。在 Team Explorer 中单击“同步”，进入 Team Explorer 的“同步”页面。此操作将拉取 `master` 分支，然后推送您的提交，以便远程仓库中可用。见图 7-21。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig21_HTML.jpg](img/483399_1_En_7_Fig21_HTML.jpg)

**图 7-21** Azure Git 仓库中可用的更改

在本课中，我们讨论了如何使用 Visual Studio 和 Visual Studio Code 创建代码并将更改推送到 Azure Git 仓库。



