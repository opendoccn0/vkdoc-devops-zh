# 第 7-4 课：从他人处获取变更并共享代码

现在我们在 Azure Git 仓库中有了一个 ASP.NET Core 项目，我们可以尝试用 Visual Studio 和 Visual Studio Code 来操作它。让我们看看如何获取代码变更，并理解 `fetch` 和 `pull` 之间的区别。然后我们将探讨如何提交变更并通过同步来共享它们。

**先决条件**：你已完成上一课的学习。

打开 VS Code，并在其中打开之前克隆的仓库文件夹。在 VS Code 中，你可以通过源代码管理菜单选项来拉取变更。请参见图 7-22。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig22_HTML.jpg](img/483399_1_En_7_Fig22_HTML.jpg)

图 7-22

在 VS Code 中拉取变更

你可以看到，在 Visual Studio 中做出并推送到 Azure Git 仓库的变更，现在已被拉取到 VS Code 的本地仓库。请参见图 7-23。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig23_HTML.jpg](img/483399_1_En_7_Fig23_HTML.jpg)

图 7-23

代码已拉取到 VS Code

现在对代码做一个小的更改；例如，你可以更改启动时的消息。请参见图 7-24。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig24_HTML.jpg](img/483399_1_En_7_Fig24_HTML.jpg)

图 7-24

更改代码

然后从 VS Code 提交并推送此更改到 Azure Git Repos。打开 Visual Studio，在团队资源管理器中点击“同步”。在同步页面上，点击“获取”。你会看到，获取后传入的变更被列了出来。这些变更尚未合并到你的本地仓库。VS 中的“获取”功能允许你在从 Azure Git 仓库拉取到本地仓库之前检查这些变更。请参见图 7-25。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig25_HTML.jpg](img/483399_1_En_7_Fig25_HTML.jpg)

图 7-25

在 VS 中获取的变更

双击传入的变更以查看详情。你可以看到提交详情，查看历史记录，比较变更，并注释变更。你还可以为这次提交创建一个 Git 标签，或者还原变更。请参见图 7-26。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig26_HTML.jpg](img/483399_1_En_7_Fig26_HTML.jpg)

图 7-26

检查传入的变更

要获取这些变更到你的本地仓库，请在 Visual Studio 团队资源管理器的同步页面上执行拉取操作。在 Visual Studio 中再做一次更改并提交。在团队资源管理器中点击“同步”，你会在团队资源管理器的“同步”页面上看到传出的变更。请参见图 7-27。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig27_HTML.jpg](img/483399_1_En_7_Fig27_HTML.jpg)

图 7-27

传出的变更

你可以点击“同步”来拉取和推送变更，或者点击“推送”将变更推送到 Azure Git Repos。

在 Visual Studio Code 中，默认情况下，在拉取之前会自动执行获取操作。然而，如果你想在 VS Code 中手动执行获取，你可以打开命令面板并输入 `Git:Fetch`。注意不要将变更拉取到 VS Code 中。

在本课中，我们讨论了在 Azure Git Repos 中使用 Visual Studio 和 Visual Studio Code 进行获取、拉取和同步变更的操作。

