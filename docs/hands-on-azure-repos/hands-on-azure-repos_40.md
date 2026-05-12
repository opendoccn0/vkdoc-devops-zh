# 11. Azure Git Repos 扩展功能

我们已经讨论了许多你可以执行的`Azure Git Repos`操作。在本章中，我们将探讨另外一些常见的`Git`操作，例如创建`Git`标签和分叉。此外，我们还将讨论如何将其他仓库导入到`Azure Git Repos`，以及如何通过存储在`Azure Git`中的 markdown 文件在`Azure DevOps`中创建 Wiki。

## 第 11-1 课：使用 Git 标签

标签有助于标记`Git`仓库提交历史中的特定点。`Azure Git Repos`支持两种类型的标签：轻量标签和注释标签。*轻量*标签只是一个提交的标签，而*注释*标签不仅标记一个提交，还包含一个标签者信息，即带有日期的标签消息。

**先决条件**：你已按照第 6、7 和 8 章操作，并创建了一个包含若干提交的`Azure Git`仓库。



### 使用 Azure DevOps Web 门户创建标签

通过 Azure DevOps 门户创建的标签始终是附注标签。你可以在 Azure DevOps 门户中打开一个 Azure Git 仓库，在“历史记录”选项卡上，使用特定提交的上下文菜单来创建标签。请参见图 11-1。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig1_HTML.jpg](img/483399_1_En_11_Fig1_HTML.jpg)

图 11-1 选择为某次提交创建标签

在弹出窗口中，提供标签名称和描述，然后为该提交创建标签。请参见图 11-2。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig2_HTML.jpg](img/483399_1_En_11_Fig2_HTML.jpg)

图 11-2 创建第一个标签

该标签将显示在提交中。请参见图 11-3。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig3_HTML.jpg](img/483399_1_En_11_Fig3_HTML.jpg)

图 11-3 提交中可见的标签

你可以在 Azure DevOps 门户的“标签”页上创建和查看标签。请参见图 11-4。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig4_HTML.jpg](img/483399_1_En_11_Fig4_HTML.jpg)

图 11-4 标签页面

当你点击“创建标签”时，“创建标签”弹出窗口将打开。在该弹出窗口的下拉列表中，你可以选择一个要为其创建标签的分支。请参见图 11-5。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig5_HTML.jpg](img/483399_1_En_11_Fig5_HTML.jpg)

图 11-5 为标签选择分支

你可以通过使用提交 ID 的前四个字符进行搜索，来选择特定的提交。请参见图 11-6。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig6_HTML.jpg](img/483399_1_En_11_Fig6_HTML.jpg)

图 11-6 选择用于标签的提交

如果需要，你可以为单个提交创建多个标签。请参见图 11-7。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig7_HTML.jpg](img/483399_1_En_11_Fig7_HTML.jpg)

图 11-7 为一次提交创建多个标签

标签上下文菜单允许你创建分支、将带标签的提交版本的源代码下载为 zip 文件、查看带标签的提交版本中的文件、从带标签的提交查看历史记录以及删除标签。请参见图 11-8。此外，你还可以将该标签设置为比较标签，以比较两次提交文件中的更改。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig8_HTML.jpg](img/483399_1_En_11_Fig8_HTML.jpg)

图 11-8 标签上下文菜单

### 使用 Visual Studio 创建标签

如我们在第 7 章中所述，你可以使用 Visual Studio 克隆一个 Azure Git 仓库。在 Visual Studio Team Explorer 中，你可以点击“标签”。请参见图 11-9。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig9_HTML.jpg](img/483399_1_En_11_Fig9_HTML.jpg)

图 11-9 VS Team Explorer 中的标签

Visual Studio 中的标签上下文菜单允许你执行多项操作。你可以签出标签的分支、查看历史记录、查看带标签提交的详细信息、在本地仓库中删除标签，以及将本地标签推送到远程仓库。Team Explorer 标签页面上的链接允许你创建新标签、将所有标签推送到远程仓库，或从指定标签创建本地分支。请参见图 11-10。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig10_HTML.jpg](img/483399_1_En_11_Fig10_HTML.jpg)

图 11-10 VS 中的标签上下文菜单

从 Visual Studio 中，你可以查看分支的历史记录，如第 8 章所述。在提交历史记录中，你可以通过右键单击某个提交来获取其上下文菜单，并使用“创建标签”为该提交创建一个新标签。请参见图 11-11。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig11_HTML.jpg](img/483399_1_En_11_Fig11_HTML.jpg)

图 11-11 从 VS 的提交历史记录中创建标签

在 Team Explorer 中打开的“提交详细信息”页面上，你可以指定标签和消息，然后创建标签。请参见图 11-12。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig12_HTML.jpg](img/483399_1_En_11_Fig12_HTML.jpg)

图 11-12 在 VS 中创建标签

一旦标签被推送，它就会出现在远程 Azure Git 仓库中。请参见图 11-13。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig13_HTML.jpg](img/483399_1_En_11_Fig13_HTML.jpg)

图 11-13 推送后 Azure Git 仓库中的标签

### 使用命令行创建标签

你可以通过在 Git bash 的命令行中，从分支执行 `git tag` 或 `git tag -l` 或 `git tag --list` 来列出分支中可用的标签。请参见图 11-14。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig14_HTML.jpg](img/483399_1_En_11_Fig14_HTML.jpg)

图 11-14 列出标签

你可以使用通配符来过滤标签。例如，`git tag -l "0.0*"` 将列出以 0.0 开头的标签。当使用过滤器时，必须使用 `-l` 或 `--list`。请参见图 11-15。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig15_HTML.jpg](img/483399_1_En_11_Fig15_HTML.jpg)

图 11-15 使用过滤器列出标签

要创建一个标签，你可以使用 `git tag tagyouwanttocreate`。将为最新的提交创建一个标签。请参见图 11-16。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig16_HTML.jpg](img/483399_1_En_11_Fig16_HTML.jpg)

图 11-16 创建标签

要创建一个附注标签，请在命令中使用 `-a`。使用 `-m`，你可以为附注标签提供一个描述性消息。请参见图 11-17。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig17_HTML.jpg](img/483399_1_En_11_Fig17_HTML.jpg)

图 11-17 创建附注标签

你可以使用 `git show tagname` 来查看一个标签。如果该标签不是附注标签，则会显示标签和提交的详细信息。请参见图 11-18。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig18_HTML.jpg](img/483399_1_En_11_Fig18_HTML.jpg)

图 11-18 查看非附注标签

对于附注标签，除了提交详细信息外，还会显示标签的创建者、标签的消息和标签创建的日期。请参见图 11-19。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig19_HTML.jpg](img/483399_1_En_11_Fig19_HTML.jpg)

图 11-19 显示一个附注标签

要删除一个标签，你应该执行 `git tag -d tagname`。你可以使用 `git push tagname` 来推送标签。如果你有多个标签要推送，你应该执行 `git push --tags`。请参见图 11-20。

![../images/483399_1_En_11_Chapter/483399_1_En_11_Fig20_HTML.jpg](img/483399_1_En_11_Fig20_HTML.jpg)

图 11-20 推送标签

在本课中，我们介绍了创建 Git 标签以标记特定提交的各种方法。



