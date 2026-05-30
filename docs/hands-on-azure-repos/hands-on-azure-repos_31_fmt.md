# 8. 使用 Azure Git Repos 进行分支管理

Azure Git Repos 是一个分布式版本控制系统，为开发人员在使用版本控制、共享和管理代码方面提供了极大的灵活性。团队可以使用该工具制定一致的协作策略。Azure Git Repos 分支有助于在与团队成员协作时隔离、审查、共享和发布代码。你可以采用适合团队需求的分支策略，以便团队能够以一致的方式协作，将更少的时间花在版本控制管理上，更多的时间用于代码开发。

在本章中，让我们了解 Azure Git Repos 中用于分支管理、拉取请求管理等可用的功能，这些功能将使你的团队能够高效协作、共享代码，并在所需的代码隔离环境中进行开发。

## 第 8-1 课：创建分支

在开发应用程序时，我们需要为项目选择合适的分支结构。分支允许团队成员以可管理的方式独立开发项目功能。在本课中，你将了解 Azure DevOps 中的 Git 分支功能。

**先决条件：**

*   以 Git 版本控制作为源代码控制系统的 Azure DevOps 项目
*   已克隆并使用示例 MVC 项目创建的 Azure DevOps 项目仓库
*   能够以管理员身份登录 Azure DevOps

转到你的 Azure DevOps 仓库。点击 `master` 分支前的向下箭头。在窗格中选择“新建分支”。见图 8-1。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig1_HTML.jpg](img/483399_1_En_8_Fig1_HTML.jpg)

图 8-1 选择新建分支

“创建分支”窗口将弹出。你可以为分支命名，例如 `feature41`，选择基于哪个分支，并链接一个工作项。最后，点击“创建分支”来创建新分支。见图 8-2。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig2_HTML.jpg](img/483399_1_En_8_Fig2_HTML.jpg)

图 8-2 创建功能分支

当我们使用功能/分支名称时，可以在功能文件夹内创建功能分支。此外，此功能分支会与提供的工作项关联。

如果你转到 Repos 下的分支部分，你将看到功能文件夹中的 `feature41` 分支。见图 8-3。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig3_HTML.jpg](img/483399_1_En_8_Fig3_HTML.jpg)

图 8-3 功能文件夹内的 `feature41` 分支

本课解释了如何使用 Azure DevOps 服务器创建 Git 分支。同时，你也了解了在创建新分支时如何将功能与工作项关联起来。

## 第 8-2 课：在 Visual Studio 和 VS Code 中使用分支

我们讨论了如何使用 Azure DevOps 服务器创建 Git 分支。本课将解释如何在 Visual Studio 和 VS Code 中使用分支。你将学习分支创建和切换流程。

**先决条件：**

*   以 Git 版本控制作为源代码控制系统的 Azure DevOps 项目
*   已克隆并使用示例 MVC 项目创建的 Azure DevOps 项目仓库
*   使用 Visual Studio 在解决方案中克隆的本地工作区
*   使用 VS Code 在解决方案中克隆的本地工作区

在本课的前半部分，我们将讨论如何使用 Visual Studio IDE 来处理 Azure Git Repos。

### Visual Studio

进入 Visual Studio。导航到 Team Explorer 主页，你将看到 `Branches` 链接。点击 `Branches` 链接以进入 `Branches` 部分。参见图 8-4。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig4_HTML.jpg](img/483399_1_En_8_Fig4_HTML.jpg)

图 8-4：Team Explorer 分支

`Branches` 页面将显示可用的活动 Git 仓库。参见图 8-5。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig5_HTML.jpg](img/483399_1_En_8_Fig5_HTML.jpg)

图 8-5：Team Explorer 的分支页面

让我们了解 Team Explorer 的 `Branches` 页面上可用的功能。

#### 创建与合并分支

我们可以从这里创建新的分支。为此，点击 `New Branch` 链接。

为新分支命名，并选择父分支的名称。点击 `Create a new branch` 按钮以创建分支。参见图 8-6。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig6_HTML.jpg](img/483399_1_En_8_Fig6_HTML.jpg)

图 8-6：创建新分支

已在本地仓库中创建了一个新分支。我们需要将新分支推送到远程仓库。因此，右键点击新创建的分支以将更改推送到远程仓库。参见图 8-7。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig7_HTML.jpg](img/483399_1_En_8_Fig7_HTML.jpg)

图 8-7：推送新分支

如果你导航到 Azure DevOps Repos，你将看到新创建的分支已添加到远程仓库。

接下来我们将讨论可用的合并选项。点击 `Branches` 页面上的 `Merge` 链接。你将看到一个下拉菜单，可以在其中设置 `Merge from branch` 选项。默认情况下，合并将执行到当前分支。参见图 8-8。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig8_HTML.jpg](img/483399_1_En_8_Fig8_HTML.jpg)

图 8-8：合并分支

#### 变基

我们已经讨论了如何创建新分支以及如何合并两个分支。现在让我们看看 Team Explorer 的 `Branches` 部分中另一个可用的功能：变基（Rebase）。

假设在处理分支时，我们从 `master` 分支创建了一个 `feature1` 分支并在其中进行了一些开发。又假设我们创建了另一个名为 `feature2` 的分支并在那里实现了另一个功能。但当我们通过拉取请求合并分支中的更改后，我们可以看到提交按提交日期排序。这时我们会发现每个分支的提交出现了重叠。为了避免这种情况，我们可以使用变基（Rebase）选项。如果我们使用变基，就可以对提交进行排序。我们可以将功能分支的提交添加到主分支提交之后。参见图 8-9。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig9_HTML.jpg](img/483399_1_En_8_Fig9_HTML.jpg)

图 8-9：变基选项

使用 `Branches` 部分中的 `Actions` 链接，你可以打开文件资源管理器、打开命令提示符或查看历史记录。参见图 8-10。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig10_HTML.jpg](img/483399_1_En_8_Fig10_HTML.jpg)

图 8-10：可用操作

到目前为止，我们已经讨论了 Team Explorer 的 `Branches` 部分中的可用功能。

#### 签出

此外，当我们有多个分支时，需要从分支列表中选择相关的分支。为此，你可以右键点击要处理的本地仓库分支。将会打开一个窗格；点击 `Checkout` 以切换到该本地分支。参见图 8-11。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig11_HTML.jpg](img/483399_1_En_8_Fig11_HTML.jpg)

图 8-11：签出本地仓库

### VS Code

我们已经学会了如何使用 Visual Studio 创建新分支。现在让我们看看如何使用 VS Code 完成此操作。

#### 创建新分支

打开 VS Code 的命令面板。参见图 8-12。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig12_HTML.jpg](img/483399_1_En_8_Fig12_HTML.jpg)

图 8-12：打开命令面板

输入命令 `Git: Create Branch From`。然后按回车键进入下一步。参见图 8-13。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig13_HTML.jpg](img/483399_1_En_8_Fig13_HTML.jpg)

图 8-13：选择 Git 以创建分支

为新分支命名。按回车键。参见图 8-14。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig14_HTML.jpg](img/483399_1_En_8_Fig14_HTML.jpg)

图 8-14：分支名称

在下一步中，它将允许你选择父分支。继续选择父分支以创建新分支。参见图 8-15。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig15_HTML.jpg](img/483399_1_En_8_Fig15_HTML.jpg)

图 8-15：选择父分支

到目前为止，我们已经了解了如何从现有分支创建新分支。现在让我们看看如何在 VS Code 中签出分支。

### 签出

打开命令面板。输入命令`Git: Checkout to`。参见图 8-16。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig16_HTML.jpg](img/483399_1_En_8_Fig16_HTML.jpg)

图 8-16：运行 `Git: Checkout to` 命令

分支列表将打开。从列表中选择相关的分支。参见图 8-17。

![../images/483399_1_En_8_Chapter/483399_1_En_8_Fig17_HTML.jpg](img/483399_1_En_8_Fig17_HTML.jpg)

图 8-17：选择相关分支

在本课中，我们讨论了如何使用 Visual Studio 和 VS Code 创建新分支。同时，我们还讨论了如何使用 Visual Studio 和 VS Code 签出分支。