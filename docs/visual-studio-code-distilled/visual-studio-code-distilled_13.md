# 管理仓库

使用 Git，版本控制需要同时拥有本地仓库和远程仓库才能工作。本节将解释如何创建两者，并提供您在文档中（尤其针对远程仓库）可能找不到的信息。

> **注意：** 仓库 (repository) 的一个非常流行的缩写是 *repo*。本书中不会使用此缩写，但您会经常看到它，尤其是在搜索开源项目信息时。

## 初始化本地 Git 仓库

您需要做的第一件事是为当前项目创建一个本地仓库。这可以通过从侧边栏打开 Git 工具来完成，如图 7-2 所示。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig2_HTML.jpg](img/474995_1_En_7_Fig2_HTML.jpg)

图 7-2 准备初始化本地 Git 仓库

点击顶部的 **初始化仓库** 按钮（见图 7-2）。Visual Studio Code 将初始化本地仓库，并显示现在处于版本控制之下但尚未提交的文件列表（见图 7-3）。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig3_HTML.jpg](img/474995_1_En_7_Fig3_HTML.jpg)

图 7-3 文件处于版本控制之下但尚未提交

请注意 Git 图标如何显示待处理的更改数量。这是一个重要的指示器，每当您有待处理的、未提交的更改时，您都会看到它。编写一条提交描述，然后按 `Ctrl+Enter`。此时，文件将被提交到本地仓库，待处理更改的列表将被清空。现在有一个问题：您需要一个远程仓库，但官方文档没有描述如何将一个远程仓库关联到 Code。让我们也来看看如何实现这一点。

## 创建远程仓库

Visual Studio Code 可以与任何 Git 仓库配合使用。有很多平台使用 Git 作为版本控制引擎，但最流行的平台可能是 GitHub、Atlassian Bitbucket 和 Microsoft Visual Studio Team Services。在本节中，您将了解如何在 GitHub 上创建远程仓库。这要求您拥有一个现有的 GitHub 帐户，否则您可以在 `https://github.com/join` 免费创建一个。登录后，创建一个新的仓库。图 7-4 显示了一个名为 `GreeterDistilled` 的新仓库示例。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig4_HTML.jpg](img/474995_1_En_7_Fig4_HTML.jpg)

图 7-4 创建远程仓库

仓库准备就绪后，GitHub 会提供将远程仓库与本地仓库关联所需的基本信息。图 7-5 显示了 Git 版本控制引擎的远程地址以及您需要键入以执行关联的命令行。

![../images/474995_1_En_7_Chapter/474995_1_En_7_Fig5_HTML.jpg](img/474995_1_En_7_Fig5_HTML.jpg)

图 7-5 推送本地仓库所需的信息

下一步是通过键入一些 Git 命令将本地仓库关联到远程仓库。这可以直接在 VS Code 中通过终端（**终端** ➤ **新建终端**）完成。终端就绪后，键入以下命令：

```
> git remote add origin https://github.com/YourAccount/YourRepository.git
```

其中 `YourAccount` 代表您的 GitHub 帐户，`YourRepository` 代表您的仓库名称，例如当前示例中的 `GreeterDistilled`。此命令将本地仓库与远程仓库关联起来。接下来您需要键入的命令如下：

```
> git push -u origin master
```

此命令在本地和远程仓库之间进行首次同步，将文件上传到一个名为 `master` 的默认分支。现在您已经拥有了所需的一切，可以开始探索 Visual Studio Code 提供的 Git 集成功能了。



