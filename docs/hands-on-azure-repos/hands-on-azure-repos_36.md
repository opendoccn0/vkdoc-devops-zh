# 第 9-2 课：使用命令行克隆 Azure Git 仓库并推送代码

在本课中，我们将讨论如何使用命令行克隆代码并将其推送到新创建的 Azure Git 仓库。

首先，在 Azure 中创建一个新的团队项目。我们在本系列丛书的《Azure Boards 实战手册》中介绍了如何在 Azure DevOps 中设置新的团队项目。要在团队项目中创建新的 Azure Git 仓库，您首先需要登录 Azure DevOps。如果您使用的是 Azure Active Directory 账户或 Microsoft 账户，可以通过执行 `az login` 来完成登录。如果您想在 Azure DevOps 中使用个人访问令牌 (PAT)，可以执行 `az devops login`。在 PowerShell 窗口中，输入 `az login`，系统将提示您登录账户。见图 9-4。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig4_HTML.jpg](img/483399_1_En_9_Fig4_HTML.jpg)

图 9-4

登录 Azure DevOps

成功登录后，您可以执行 `az repos create --name GitCmd01 --organization` [`https://dev.azure.com/yourorg`](https://dev.azure.com/yourorg) `--project yourteamproject` 来在团队项目中创建一个新的 Azure Git 仓库。见图 9-5。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig5_HTML.jpg](img/483399_1_En_9_Fig5_HTML.jpg)

图 9-5

创建新的 Azure Git 仓库

在 Azure DevOps Web 门户中，您可以看到新创建的 Azure Git 仓库。复制新 Azure Git 仓库的克隆 URL。见图 9-6。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig6_HTML.jpg](img/483399_1_En_9_Fig6_HTML.jpg)

图 9-6

复制克隆 URL

在您的开发机器上创建一个名为 `Repos` 的文件夹。打开根据第 9-1 课说明随 Git 一起安装的 Git bash。在 Git bash 中将目录切换到 `Repos` 文件夹，然后使用 Azure DevOps Git 仓库的 URL 执行 Git 克隆。系统将提示您登录 Azure Git 仓库。提供凭据并登录。见图 9-7。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig7_HTML.jpg](img/483399_1_En_9_Fig7_HTML.jpg)

图 9-7

克隆仓库

启动 Visual Studio Code，并在 VS Code 中打开 `Repos/GitCmd01` 文件夹。然后按 Ctrl+Shift+\` 或使用菜单打开 VS Code 的终端。在终端中，输入 `dotnet new webapp` 以在该文件夹中创建一个 .NET Core Web 应用。见图 9-8。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig8_HTML.jpg](img/483399_1_En_9_Fig8_HTML.jpg)

图 9-8

创建新的 .NET Core Web 应用

您可以通过按 Ctrl+Shift+X 为 VS Code 添加扩展。搜索 *gitignore generator*。然后安装 `.gitignore` Generator，如图 9-9 所示。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig9_HTML.jpg](img/483399_1_En_9_Fig9_HTML.jpg)

图 9-9

为 VS Code 安装 `.gitignore` 生成器

按 Ctrl+Shift+P 在 VS Code 中启动命令面板。在命令面板中输入 `generate .gitignore` 并按 Enter。见图 9-10。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig10_HTML.jpg](img/483399_1_En_9_Fig10_HTML.jpg)

图 9-10

生成 `.gitignore` 文件

下一步，在命令面板中，选择 `visualstudiocode`、`windows`、`aspnetcore` 和 `csharp`，然后单击确定。见图 9-11（图中仅显示选中了两个选项，但您需要全部选中四个）。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig11_HTML.jpg](img/483399_1_En_9_Fig11_HTML.jpg)

图 9-11

为 `.gitignore` 选择应用类型

一个 `.gitignore` 文件将被添加到代码文件夹中。现在，我们需要提交代码并将其推送到 Azure Git Repos。使用 VS Code 可以轻松完成此操作。然而，让我们尝试使用命令行来提交和推送代码，因为本课的目的是学习如何通过命令行操作 Azure Git Repos。

打开 Git bash，并将目录切换到 `Repos/GitCmd01`。您会看到分支名称是 `master`。见图 9-12。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig12_HTML.jpg](img/483399_1_En_9_Fig12_HTML.jpg)

图 9-12

主分支

然后执行 `git add .` 将更改添加到 Git 暂存区。您可以通过执行 `git commit -m "提交信息"` 在本地将更改提交到 Azure Git 仓库。但由于您尚未向 Git 提供用户信息，可能会收到错误消息。见图 9-13。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig13_HTML.jpg](img/483399_1_En_9_Fig13_HTML.jpg)

图 9-13

尝试执行 `git commit` 命令

按照消息中的指示，您可以执行 `git config –global user.email` 命令，并使用您 Azure DevOps 账户的登录电子邮件地址来为 Git 定义用户信息。如果您只想为当前仓库设置身份，可以在命令中省略 `–global`。然后，您可以再次尝试提交，这次应该会成功。见图 9-14。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig14_HTML.jpg](img/483399_1_En_9_Fig14_HTML.jpg)

图 9-14

设置仓库用户并提交

现在，我们已经将代码提交到本地 Azure Git 仓库，可以通过执行 `git push` 将其推送到远程 Azure Git 仓库。见图 9-15。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig15_HTML.jpg](img/483399_1_En_9_Fig15_HTML.jpg)

图 9-15

推送到远程 Azure Git 仓库

在浏览器中转到 Azure DevOps，并检查 `GitCmd01` 仓库。您将看到新推送的代码已出现在 `master` 分支中。见图 9-16。

![../images/483399_1_En_9_Chapter/483399_1_En_9_Fig16_HTML.jpg](img/483399_1_En_9_Fig16_HTML.jpg)

图 9-16

包含代码的 Azure Git 仓库

在本课中，我们讨论了如何创建 Azure Git 仓库，然后使用命令行将其克隆到本地机器。接着，我们添加了一些代码，并探索了如何使用命令行将代码提交并推送到 Azure Git Repos。



