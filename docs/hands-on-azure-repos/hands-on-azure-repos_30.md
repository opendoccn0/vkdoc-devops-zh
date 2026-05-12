# 第 7-6 课：暂存更改

`暂存`功能可帮助你保存未完成的工作，以便在需要时将其重新应用到本地仓库。暂存的工作方式与 TFVC 中的搁置集相同。本课我们将学习如何使用暂存功能。

**先决条件：** 你已完成本章所有课程，并在 Azure Git 仓库中拥有可用代码，同时在 VS Code 和 Visual Studio 中打开了本地仓库。

在 Visual Studio 中，从本地仓库打开解决方案并进行代码更改。然后点击团队资源管理器中的“更改”；你将在提交更改页面上看到暂存选项。见图 7-35。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig35_HTML.jpg](img/483399_1_En_7_Fig35_HTML.jpg)

图 7-35

暂存选项

如果只想创建暂存并从当前分支移除所有更改，请点击`全部暂存`。如果想创建暂存并保留更改，可以点击`全部暂存`并保持其暂存状态。创建暂存后，你可以将其重新应用到分支，或者弹出并应用。弹出会移除暂存，而应用则会保留暂存不变。见图 7-36。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig36_HTML.jpg](img/483399_1_En_7_Fig36_HTML.jpg)

图 7-36

暂存的弹出和应用选项

同样在 VS Code 中，你也可以创建暂存。当你对代码进行更改后，可以通过在命令面板中输入`Git:Stash`或使用源代码管理菜单中的暂存来创建暂存。系统会提示你为暂存提供一条消息，按回车键即可创建暂存。见图 7-37。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig37_HTML.jpg](img/483399_1_En_7_Fig37_HTML.jpg)

图 7-37

在 VS Code 中暂存

你可以通过点击源代码管理菜单中的相关菜单项，或输入`Git: Apply Stash`或`Git: Pop Stash`，在 VS Code 中应用或弹出暂存。见图 7-38。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig38_HTML.jpg](img/483399_1_En_7_Fig38_HTML.jpg)

图 7-38

Git 暂存命令

可用的暂存列表将显示出来，你可以选择一个进行弹出或应用。见图 7-39。

![../images/483399_1_En_7_Chapter/483399_1_En_7_Fig39_HTML.jpg](img/483399_1_En_7_Fig39_HTML.jpg)

图 7-39

可用暂存

我们在本课中探讨了暂存功能，这对于使用 VS 和 VS Code 将未完成的工作保存在 Git 仓库中非常有用。

## 总结

在本章中，我们讨论了如何通过在 Azure DevOps 中创建带有 Azure Git 仓库的团队项目来开始使用 Azure Git Repos。我们在本章中使用 Visual Studio 和 Visual Studio Code 对 Azure Git Repos 执行了一些简单操作。以下是常用 Git 命令及其含义的列表，供你参考。

*   `git config`：设置 Git 提交的用户名和电子邮件
*   `git init`：将文件夹初始化为 Git 仓库
*   `git clone`：克隆远程 Git 仓库
*   `git add`：将文件添加到暂存区
*   `git commit`：将更改提交到仓库
*   `git diff`：查看尚未暂存的差异
*   `git reset`：取消暂存文件
*   `git status`：列出所有待提交的文件
*   `git rm`：删除文件并暂存删除操作
*   `git log`：列出当前分支的版本历史
*   `git show`：显示提交的元数据和内容更改
*   `git tag`：为特定提交创建标签
*   `git branch`：创建分支
*   `git checkout`：切换分支
*   `git merge`：将一个分支合并到另一个分支
*   `git remote`：连接本地仓库与远程服务器
*   `git push`：将当前分支的更改推送到远程分支
*   `git pull`：从远程服务器获取更改并合并到本地仓库
*   `git stash`：临时存储所有已跟踪的文件

在下一章中，我们将探讨 Azure Git Repos 的分支功能，包括代码审查、拉取请求以及用于保护分支的分支策略应用。

