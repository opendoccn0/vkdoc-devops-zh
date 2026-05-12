# 第 9-3 课：在本地创建 Git 仓库并推送到 Azure Git Repos

让我们看看如何先创建一个本地仓库，然后将其推送到 Azure Git Repos。这将帮助你了解如何使用现有的本地 Git 仓库，并利用它们创建 Azure Git Repos 仓库。

在你的机器上创建一个名为 `GItCmd02` 的目录。然后将目录切换到新创建的文件夹。见图 9-17。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig17_HTML.jpg](img/483399_1_En_9_Fig17_HTML.jpg)

图 9-17

创建目录

执行 `git init` 将该文件夹转换为 Git 仓库。见图 9-18。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig18_HTML.jpg](img/483399_1_En_9_Fig18_HTML.jpg)

图 9-18

初始化 Git 仓库

在 VS Code 中打开 `GitCmd02` 文件夹，然后在 VS Code 终端中执行 `dotnet new webapp` 来创建一个 .NET Core Web 应用程序。见图 9-19。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig19_HTML.jpg](img/483399_1_En_9_Fig19_HTML.jpg)

图 9-19

创建 Web 应用

然后执行 `git add .` 并将用户的电子邮件添加到仓库中。使用提交消息执行 `git commit`，将代码提交到 `GitCmd02` 文件夹中本地 Git Repos 的 master 分支。见图 9-20。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig20_HTML.jpg](img/483399_1_En_9_Fig20_HTML.jpg)

图 9-20

提交代码

现在代码已提交到本地仓库，我们需要在 Azure DevOps 中创建一个新仓库，以便将本地仓库推送到 Azure DevOps。打开一个 PowerShell 窗口，使用 `az login` 或 `az devops login`（如果你使用的是 PAT）登录到 Azure DevOps。然后执行 `az repos create --name GitCmd02 --organization` [`https://dev.azure.com/your/orgname`](https://dev.azure.com/your/orgname) `--project teamproject` 来创建一个名为 `GitCmd02` 的 Azure Git 仓库。见图 9-21。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig21_HTML.jpg](img/483399_1_En_9_Fig21_HTML.jpg)

图 9-21

创建 Azure Git 仓库

复制 `az repo create` 命令输出中的远程 URL。然后打开 Git bash 并导航到名为 `GitCmd02` 的本地仓库文件夹。执行 `git remote add origin "remote/clone url"`。见图 9-22。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig22_HTML.jpg](img/483399_1_En_9_Fig22_HTML.jpg)

图 9-22

将本地仓库连接到 Azure Git 仓库

运行命令 `git push origin master` 将更改推送到远程 Azure Git 仓库。系统会提示你输入凭据；请使用你的 Azure DevOps 帐户登录。见图 9-23。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig23_HTML.jpg](img/483399_1_En_9_Fig23_HTML.jpg)

图 9-23

将更改推送到 Azure Git 仓库

你可以看到，代码在推送后可在 Azure Git 仓库中使用。见图 9-24。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig24_HTML.jpg](img/483399_1_En_9_Fig24_HTML.jpg)

图 9-24

代码已推送到 Azure Git 仓库

在本课中，你学习了如何使用本地可用的 Git 仓库，并将该仓库中的代码推送到 Azure Git 仓库。

## 第 9-4 课：使用命令行创建 Azure Git Repo 分支

现在代码已经在远程 Azure Git Repo 中，我们可以使用 Azure DevOps Web 界面创建分支，如第 8 章所述。不过，在本课中，让我们看看如何在本地创建分支并将其推送到远程 Azure Git 仓库。

**先决条件**：你已完成本章的前几课。

打开 Git 并切换到第 9-2 课克隆的仓库目录。你应该位于仓库的 master 分支。如果执行 `git branch --list` 命令，你将看到只有 master 分支可用。见图 9-25。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig25_HTML.jpg](img/483399_1_En_9_Fig25_HTML.jpg)

图 9-25

列出分支

让我们尝试在本地 Git 仓库中创建一个分支，并将其推送到远程 Azure Git 仓库。执行 `git branch develop` 从 master 创建一个名为 Develop 的分支。然后你可以通过执行 `git switch develop` 或 `git checkout develop` 切换到 Develop 分支。见图 9-26。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig26_HTML.jpg](img/483399_1_En_9_Fig26_HTML.jpg)

图 9-26

创建并切换到新分支

要将这个新分支推送到远程 Azure Git 仓库，我们不能仅使用 `git push`，因为远程仓库中还没有这个分支。我们应该执行 `git push --set-upstream origin develop` 来设置远程 Develop 分支，并将本地创建的 Develop 分支推送到远程 Azure Git 仓库。见图 9-27。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig27_HTML.jpg](img/483399_1_En_9_Fig27_HTML.jpg)

图 9-27

将新分支 Develop 推送到远程 Azure Git 仓库

通过访问 Azure DevOps 的 Web 界面，你可以看到新分支现在已存在于 Azure Git 仓库中。见图 9-28。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig28_HTML.jpg](img/483399_1_En_9_Fig28_HTML.jpg)

图 9-28

Develop 分支已推送

你可以使用 `git checkout branchname` 检出分支，然后在该分支中编辑代码。之后，你可以使用 `git add .` 和 `git commit` 提交更改。要将一个分支合并到给定分支，你需要先检出目标分支，然后执行 `git merge sourcebranchname`。你可以在文档 [`https://docs.microsoft.com/en-us/azure/devops/repos/git/command-prompt?view=azure-devops`](https://docs.microsoft.com/en-us/azure/devops/repos/git/command-prompt%253Fview%253Dazure-devops) 中找到详细的命令行参考。

## 总结

在本章中，我们探讨了如何使用命令行管理 Azure Git Repos 仓库。我们了解了如何克隆仓库并向其中添加代码。此外，我们还讨论了如何使用本地 Git 仓库创建 Azure Git 仓库。然后我们探讨了分支并讨论了一些其他命令。本章可作为使用命令行操作 Azure Git Repos 的良好开端，你可以使用 [`https://docs.microsoft.com/en-us/azure/devops/repos/git/command-prompt?view=azure-devops`](https://docs.microsoft.com/en-us/azure/devops/repos/git/command-prompt%253Fview%253Dazure-devops) 提供的命令行参考来学习更多内容。

在下一章中，我们将讨论与 Azure Git Repos 相关的安全和权限。



