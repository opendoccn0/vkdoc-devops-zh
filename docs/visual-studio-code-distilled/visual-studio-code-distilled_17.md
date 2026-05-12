# 通过扩展增强 Git 工具的功能

Git 的集成工具涵盖了您作为开发者在处理本地和远程仓库管理源代码时可能遇到的所有需求，但还有一些扩展可以为这些集成工具提供额外的功能。

本节将描述最有用的免费扩展，它们将提升您在 Visual Studio Code 中的协作体验。

## Git History

`Git History` 是一个免费扩展，它增加了查看源代码历史记录的详细视图的选项，例如每次提交的信息和作者，并且可以显示文件如何经历多个分支；此外，它还添加了一些命令，使您能更轻松地管理 Git 代码。假设您已经安装了此扩展，例如，您可以右键单击一个文件，然后选择 `Git: View File History`。

图 7-16 展示了一个基于包含三次提交的文件的示例。如果可用，该视图会显示文件所在的分支、提交的评论和作者以及提交 ID，并且允许按分支和作者搜索和过滤内容。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig16_HTML.jpg](img/474995_1_En_7_Fig16_HTML.jpg)

图 7-16

使用 Git History 查看提交历史

### 注意

如果提交作者已将图片关联到 Git 凭据，`Git History` 会在作者姓名旁边显示该图片。

如果您单击提交 ID 左侧的图标，将会出现一个菜单，其中包含许多非常有用的命令，使处理提交变得更加容易（请参见图 7-17）。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig17_HTML.jpg](img/474995_1_En_7_Fig17_HTML.jpg)

图 7-17

Git History 提供了一些命令，使处理提交变得更加容易

在视图底部，您会看到所选提交涉及的文件列表。如果您单击文件名，将会出现另一个菜单，提供用于将文件与先前版本进行比较以及查看该文件历史的快捷方式。`Git History` 是一个非常有用的扩展，尤其是当您的团队采用敏捷方法论，并且对于待办事项中的每个任务，都会创建一个新分支，然后在冲刺结束时合并到一个分支时，这使得浏览工作历史变得更加容易。

## GitLens

另一个能极大提升您工作效率的扩展叫做 `GitLens`。`GitLens` 为 Visual Studio Code 添加了许多关于 Git 的功能和命令。例如，它添加了一个名为 `GITLENS` 的新栏（请参见图 7-18），您可以通过单击侧栏中的 GitLens 图标（通常是最后一个，位于“扩展”图标下方）来启用它。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig18_HTML.jpg](img/474995_1_En_7_Fig18_HTML.jpg)

图 7-18

带有资源管理器和文件历史的 GitLens 栏

`GitLens` 栏分为两个区域：`EXPLORER` 和 `FILE HISTORY`。`EXPLORER` 显示本地和远程分支的列表，对于每个分支，它会显示提交列表。对于每次提交，它会显示提交消息、提交涉及的文件列表，以及代表对文件执行的操作的图标，例如 `M` 表示已修改，`D` 表示已删除。不仅如此，它还会显示暂存的更改（如果有的话）。`FILE HISTORY` 区域在您单击 `EXPLORER` 中的文件后，会显示该文件的提交列表。对于每次提交，您可以看到名称、作者以及上次编辑的时间。有了 `GitLens`，VS Code 的状态栏现在提供了一个包含当前提交的作者姓名和上次编辑时间的字段。如果您单击此信息，VS Code 将显示一个命令列表，如图 7-19 所示。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig19_HTML.jpg](img/474995_1_En_7_Fig19_HTML.jpg)

图 7-19

GitLens 命令

这些命令允许您在远程仓库中打开提交，也可以打开提交修订版。此外，它还允许将提交 ID 或消息复制到剪贴板。您还可以展开下方的文件名，查看当前代码提交的详细信息。`GitLens` 还在特定代码片段的上方添加了关于该代码片段所做编辑的摘要信息。图 7-20 展示了一个示例。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig20_HTML.jpg](img/474995_1_En_7_Fig20_HTML.jpg)

图 7-20

GitLens 添加了关于代码片段的摘要信息

如果您单击分隔符的左侧，将进入图 7-19 所示的菜单。如果您单击作者姓名，VS Code 将显示一个弹出窗口，其中包含所选作者所提交的列表，如果您将鼠标悬停在提交名称上，将看到完整的提交详情（请参见图 7-21）。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig21_HTML.jpg](img/474995_1_En_7_Fig21_HTML.jpg)

图 7-21

GitLens 显示关于一次提交的信息

当您在代码编辑器中右键单击时，上下文菜单中还会提供其他命令，例如 `Copy Commit ID To Clipboard`（将提交 ID 复制到剪贴板）、`Copy Message To Clipboard`（将消息复制到剪贴板）和 `Copy Remote File URL To Clipboard`（将远程文件 URL 复制到剪贴板），这些命令都是自解释的。

### 注意

以上描述的所有命令也可以通过快捷键来使用，您可以在代码编辑器栏的右上角找到这些快捷键（请参见图 7-21）。



### GitHub 拉取请求

Git 中的拉取请求（Pull requests）让代码审查变得更简单。通过拉取请求，你的代码不会自动合并到分支中，直到团队中的其他人审查并接受它。如果你将 GitHub 用于仓库，一个名为 `GitHub Pull Requests` 的扩展可用于在 Visual Studio Code 中引入对拉取请求的支持。当你首次安装该扩展（并重新加载环境）时，系统会要求你登录 GitHub。在提供你的 GitHub 凭据并打开一个与 GitHub 上托管的远程仓库关联的文件夹后，你将在 Git 栏中看到一个新的树视图 `GITHUB PULL REQUESTS`（参见图 7-22）。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig22_HTML.jpg](img/474995_1_En_7_Fig22_HTML.jpg)

图 7-22：GitHub 拉取请求视图

目前，该扩展不支持从 VS Code 提交拉取请求，但你可以管理由其他工具（如 Microsoft Visual Studio 或 GitHub 本身）提交的现有拉取请求。当有可用的拉取请求时，你将看到它们列在视图中。如果你选择一个拉取请求，将出现一个新的编辑器窗口，显示所有拉取请求的详细信息，你将可以选择添加评论，然后关闭、拒绝或批准该拉取请求（参见图 7-23）。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig23_HTML.jpg](img/474995_1_En_7_Fig23_HTML.jpg)

图 7-23：从 VS Code 管理拉取请求

如果你点击 `Checkout` 按钮，你还可以在本地处理该拉取请求，它将会显示在树视图中的 `Local Pull Request Branches` 节点下。这是一个非常有用的扩展，特别是如果你在敏捷团队中工作，但请记住它仅支持 GitHub 作为托管平台。

## 使用 Azure DevOps 和 Team Foundation Server

Azure DevOps（[`azure.microsoft.com/en-us/solutions/devops`](https://azure.microsoft.com/en-us/solutions/devops)），前身为 Visual Studio Team Services，以及 Team Foundation Server 是微软提供的用于管理从开发到测试再到持续集成和交付的完整应用程序生命周期的解决方案。Azure DevOps 是一项云服务，而 Team Foundation Server 则运行在本地。在众多功能中，它们都提供基于两种引擎的源代码控制能力：Git 和微软 Team Foundation Server 引擎。

在本节中，我将解释如何配置一个你可以与 Visual Studio Code 一起用于源代码控制的 Git 仓库。我将使用 Azure DevOps，这样你就不需要安装本地的 Team Foundation Server。

在继续阅读之前，你需要安装 `Visual Studio Team Services extension for Visual Studio Code`，按照你已经熟悉的步骤进行操作。该扩展同时适用于 Azure DevOps 和 Team Foundation Server。

### 注意

根据扩展文档，你还需要安装 Team Foundation 命令行客户端。如果你在 Windows 上安装了 Visual Studio 2017 或 Mac 上的 Visual Studio，你已拥有所需的一切。如果没有，或者你使用的是 Linux，请访问 [`bit.ly/2x99fEH`](https://bit.ly/2x99fEH) 并根据你的系统搜索最合适的安装程序。

你显然需要一个 Azure DevOps 账号，你可以通过使用 Microsoft 账号来创建。如果你没有 Microsoft 账号，可以在 [www.outlook.com](http://www.outlook.com) 获取一个，然后在 [`aka.ms/SignupAzureDevOps`](https://aka.ms/SignupAzureDevOps) 获取 Azure DevOps 账号。请按照所有说明进行首次账号配置。在主页上，点击 `Create Project` 按钮。如图 7-24 所示，你需要提供团队项目名称、源代码控制引擎和工作项过程。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig24_HTML.jpg](img/474995_1_En_7_Fig24_HTML.jpg)

图 7-24：在 Azure DevOps 中创建团队项目

输入你选择的项目名称，例如示例中的 `VS Code`，并确保 `Git` 被选为源代码控制引擎。保留 `Agile` 作为工作项过程的选择，最后点击 `Create`。几秒钟后，你的新团队项目就准备好了。此时，Azure DevOps 网站将显示一个页面，包含关于你新 Git 仓库的所有信息。在将仓库克隆到本地机器之前，一个好的做法是向 Visual Studio Code 提供你的 Azure DevOps 凭据。为此，在 VS Code 中打开命令面板并输入 `> Team Signin`。登录弹出窗口将会出现，输入你用于设置 Azure DevOps 工作区的 Microsoft 账号凭据，等待 VS Code 进行身份验证。现在，如果你返回 Web 门户，只需点击 `Clone in VS Code` 按钮（参见图 7-25）。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig25_HTML.jpg](img/474995_1_En_7_Fig25_HTML.jpg)

图 7-25：从 Azure DevOps 克隆仓库

点击此按钮后，系统会要求你授予 VS Code 打开远程仓库的权限。授予权限后，VS Code 会要求你指定一个本地文件夹来克隆远程仓库。一旦指定了文件夹，克隆过程就会开始，完成后，你将拥有一个远程仓库和一个本地仓库。克隆仓库后，目标文件夹将在 Visual Studio Code 中打开，你现在可以使用前面部分描述的所有 Git 功能。此外，该扩展还会在状态栏中添加一些快捷方式，如图 7-26 所示。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig26_HTML.jpg](img/474995_1_En_7_Fig26_HTML.jpg)

图 7-26：状态栏中的 Team Services 按钮

更具体地说，从左到右，在分支名称和“同步更改”按钮之后，你可以看到团队项目的名称，然后是一个用于在 Web 门户上浏览拉取请求的快捷方式，一个用于在 Web 门户上打开生成定义的快捷方式，一个用于查看固定工作项的快捷方式，以及一个你可以用来分享关于该扩展想法的反馈按钮。

尽管大多数与 Git 非严格相关的操作（例如打开生成定义和工作项）必须在 Web 门户中完成，但 Azure DevOps 和 Team Foundation Server 在企业中都是非常流行且广泛使用的服务，因此能够如此轻松地将它们连接到 Visual Studio Code 将为你节省大量时间。



## 摘要

编写软件需要协作。无论你是开发团队的一员，还是参与开源项目，或是与客户打交道的个人开发者，这一点都适用。在本章中，你了解了 Visual Studio Code 如何提供集成工具来与 `Git`（流行的开源跨平台源代码控制提供程序）配合使用。

你了解了如何通过 `Git` 栏创建本地仓库，以及如何通过集成终端中的几条命令将其与远程仓库关联。接着，你了解了如何处理文件更改（包括提交），以及如何直接在环境中创建和管理分支。此外，你还了解了一些有用的扩展，例如 `Git History`、`Git Lens` 和 `GitHub Pull Requests`，这些扩展通过添加团队协作时每位开发者所需的重要功能，可以提升你的工作效率。最后，你了解了在 VS Code 中打开托管在 `Azure DevOps`（微软用于管理整个应用程序生命周期的顶级云解决方案）上的 `Git` 仓库是多么容易。在幕后，Visual Studio Code 会调用 `Git` 命令来对源代码执行操作，并且它已预先配置好以与此外部工具协同工作。

然而，它不仅限于与预定义的小型工具集配合使用，实际上它可以配置为与几乎任何外部程序协同工作。这将是你在下一章中学习的内容。

