# Git GUI 工具

在前面的章节中，我们已经了解了大量最重要的 Git 功能和概念。我们学习了提交、分支、Pull Request 和合并。使用这些概念，你已经可以在 Git 中完成几乎所有事情。不过只有一个小问题：我们只使用了终端或控制台窗口。在本章中，你不会学到任何新概念或新功能；你只会学习如何有风格地应用你已经掌握的知识 ☺

首先，我们将研究 Git 自带的默认工具，然后了解更多集成了 Git 的 IDE，最后关注一些专为 Git 打造的专业工具。




## 默认工具

如果你已经按照第 2 章的安装步骤操作，你的计算机上应该已经安装了这些工具。如果没有，你也可以轻松地从我们常用的软件商店中获取它们。这些默认工具随 Git 一同提供，旨在为用户提供非常简单的图形界面，用于浏览仓库和准备提交。它们几乎适用于所有操作系统，所以不用担心，你都可以使用它们。本书之所以介绍这些工具，是出于历史原因，并且因为它们内置于 Git 中。

### 提交：`git-gui`

我们要介绍的第一个工具是 `git-gui`，它是 Git 的一个图形化提交界面。你可以用它来提交项目并审查建议的更改。你可以在 [`https://git-scm.com/docs/git-gui`](https://git-scm.com/docs/git-gui) 上找到关于它的更多信息。

你可以像打开 Git Bash 一样打开它：通过命令行、右键菜单或开始页面。选择最适合你的方式。在 Windows 和基于 Debian 的操作系统上，你可以导航到仓库目录，然后右键单击空白区域来打开 Git GUI。这样操作后，你会看到类似图 15-1 所示的结果。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig1_HTML.jpg](img/484631_1_En_15_Fig1_HTML.jpg)

图 15-1

Windows 右键菜单

如你所见，你可以在这里打开 Git GUI 和 Git Bash。继续操作，选择 Git GUI。你会看到一个显示当前工作目录状态的小程序窗口。该窗口如图 15-2 所示。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig2_HTML.jpg](img/484631_1_En_15_Fig2_HTML.jpg)

图 15-2

Git GUI 界面

如果你不想使用或无法使用右键菜单，你也可以通过在 Git 仓库所在位置打开终端并执行以下命令来打开它：

```
$ git gui
```

Git GUI 界面非常轻量且直观；它在每个操作系统上都是一样的，因此人人都能轻松上手。它分为四个部分：

*   左上角是已编辑但尚未暂存的文件列表。
*   左下角是已暂存的文件列表。
*   右上角是差异视图。
*   右下角是提交信息文本区域。

由于我们尚未对项目进行任何更改，所有内容都是空的。那么，让我们通过添加一些提交来“搞乱”我们的项目吧。

首先，确保我们当前在 `master` 分支上，然后从中创建一个新分支。转到“分支”菜单并选择“检出...”；它将打开如图 15-3 所示的选择窗口。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig3_HTML.jpg](img/484631_1_En_15_Fig3_HTML.jpg)

图 15-3

选择要检出的分支

你会注意到，当光标悬停在某个分支上时，会显示该分支最后一次提交的信息。这有助于你找到正确的分支，但如果你有良好的分支命名习惯，这通常不是必需的。检出 `master` 分支，然后在“分支”菜单上选择“创建...”来创建一个新分支。你将看到如图 15-4 所示的分支创建窗口。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig4_HTML.jpg](img/484631_1_En_15_Fig4_HTML.jpg)

图 15-4

创建新分支

第一个输入区域最重要：新分支的名称。将分支命名为“separate-code-and-styles”。

第二个输入是选择输入，你需要在此处选择从哪个位置创建分支。在我们的情况下，我们将从本地的 `master` 分支创建新分支；所以选择“本地分支”，然后选择“master”。

第三部分是选项，我建议保留默认选项。使用默认选项，Git 将获取远程（跟踪）分支上的最新提交，然后检出这个新分支。

现在，你可以点击“创建”来查看结果。你会看到左上角的小信息框现在将“separate-code-and-styles”列为当前分支。为了让你有个概念，以下是刚才操作的等效命令：

```
$ git checkout master
$ git branch -b separate-code-and-styles
```

现在我们在正确的分支上，可以着手处理我们的提交了。还记得我们在讨论 Git 工作流时提到的黄金法则吗？每个提交都必须以解决一个问题为目标。接下来，就请你来创建那个问题吧。



#### 练习：创建一个议题

转到 `GitHub issues`。  
创建一个名为“分离代码与样式”的议题。  
记下这个议题的编号。

现在我们准备提交！在仓库中创建一个名为 `style.css` 的新文件，并粘贴以下代码：

```css
h1 {
text-align:center;
}
h3 {
text-transform: uppercase;
}
ul {
margin: 0;
padding: 0;
}
ul li {
cursor: pointer;
position: relative;
padding: 12px 8px 12px 40px;
background: #eee;
font-size: 18px;
transition: 0.2s;
-webkit-user-select: none;
-moz-user-select: none;
-ms-user-select: none;
user-select: none;
}
ul li:nth-child(odd) {
background: #f9f9f9;
}
ul li:hover {
background: #ddd;
}
```

然后，打开 `index.html`，将其内容修改为：

```html
<!DOCTYPE html>
<html>
<head>
  <title>TODO list</title>
</head>
<body>
  <h1>TODO list</h1>
  <h3>Todo</h3>
  <ul>
    <li>Buy a hat for the bat</li>
    <li>Clear the fogs for the frogs</li>
    <li>Bring a box to the fox</li>
  </ul>
  <h3>Done</h3>
  <ul>
    <li>Put the mittens on the kittens</li>
  </ul>
</body>
</html>
```

保存这两个文件，然后让我们切换到 `Git GUI` 查看结果。你会看到……什么新东西都没有！因为 `Git GUI` 还没有感知到我们的更改。点击提交消息框旁边的“Rescan”按钮来查看更改；你将看到如图 15-5 所示的结果。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig5_HTML.jpg](img/484631_1_En_15_Fig5_HTML.jpg)

图 15-5 – Git GUI 中显示的更改

现在我们的更改出现了！你可以在 `Git GUI` 的左上部分看到已修改文件的列表，那里是未暂存的文件区。你会注意到这些文件有不同的图标：

*   新文件（从未提交过）显示为一个空文件图标
*   已修改文件（之前已被提交过）显示为一个文件图标
*   已删除文件（之前已被提交过）显示为一个“？”图标

这个视图有没有让你想起什么？没错，它就是状态视图！点击“Rescan”相当于在终端执行以下命令：

```bash
$ git status
```

在这里，我们修改了 `index.html` 并创建了 `style.css`。如果你点击文件名（不是图标；先别点图标），你会看到差异视图发生了变化。查看图 15-6，了解点击 `style.css` 后可能得到的结果示例。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig6_HTML.jpg](img/484631_1_En_15_Fig6_HTML.jpg)

图 15-6 – 新创建的 `style.css` 文件的差异比较

这肯定比执行 `git diff` 快！而且，如果你有很多更改过的文件，它的可视效果也更友好。所以，点击文件名相当于执行以下命令：

```bash
$ git diff index.html
$ git diff style.css
```

现在是时候暂存我们的文件，为提交做准备了。暂存和取消暂存文件非常简单：你只需要点击它的图标。或者你也可以选择要暂存的文件（通过点击文件名），然后在“Commit”菜单中选择“Stage to Commit”。点击文件图标相当于执行以下命令：

```bash
$ git add index.html style.css
$ git reset HEAD index.html
$ git reset HEAD style.css
```

看到了吗？比输入命令快多了！

我们终于可以提交我们的项目了！但首先，请确保你创建或修改的所有文件都已暂存，这意味着它们位于左下区域。然后，你可以在 `Git GUI` 的右下区域编写提交消息，就像图 15-7 所示的那样。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig7_HTML.jpg](img/484631_1_En_15_Fig7_HTML.jpg)

图 15-7 – 编写提交消息

现在，我们的文件已暂存，提交消息也已写好，我们可以提交了。只需点击提交消息框旁边的“Commit”按钮即可。操作完成后，`Git GUI` 会恢复到正常、空的状态。我们已经通过图形化工具完成了提交！

点击“Commit”按钮因此等同于执行以下命令：

```bash
$ git commit -m "将样式代码移至外部文件"
```

因为你是我最优秀的学生（别告诉其他人），我会让你在我们的分支上再做一次提交。

#### 练习：再做一次提交

打开 `README.md`。  
在文件末尾添加一行：“License: MIT.”  
创建一个名为 `LICENSE` 的新文件。  
将 [`https://choosealicense.com/licenses/mit/`](https://choosealicense.com/licenses/mit/) 的许可协议文本复制到 `LICENSE` 文件中。  
暂存这两个文件。  
使用提交消息“Add MIT license.”进行提交。

好了！现在你的新分支上有两次提交了，是时候把它们推送到远程仓库了。你肯定猜到了要点击哪个按钮；那就是“Push”。点击它，你将得到如图 15-8 所示的结果。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig8_HTML.jpg](img/484631_1_En_15_Fig8_HTML.jpg)

图 15-8 – 推送分支

这是一个非常直观的界面；你只需要选择要推送的分支以及推送的目标位置。

当前分支默认是选中的，所以我们不需要更改任何东西。第二部分是目标选择下拉菜单；同样，我们也不需要更改任何东西，因为我们只有一个远程仓库。暂时忽略这些选项；我们会在后面的章节中介绍它们。

点击 `push` 进行推送！如果你使用 HTTPS 认证连接 `GitHub`，系统会提示你输入 `GitHub` 用户名和密码，然后得到如图 15-9 所示的结果。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig9_HTML.jpg](img/484631_1_En_15_Fig9_HTML.jpg)

图 15-9 – 推送结果

### 提示

如果你不想每次推送时都输入密码，可以缓存密码或使用 SSL 认证；所有这些都会在后面的章节中解释。

这里没什么新鲜的，我们得到了与执行以下命令相同的结果：

```bash
$ git push origin separate-code-and-styles
```

#### 练习：创建一个拉取请求

点击推送后得到的链接。  
创建一个拉取请求，描述信息为：“Fix #10”（将数字替换为你之前创建的议题编号）。  
合并这个拉取请求。  
庆祝一下。

这就是你用 `Git GUI` 提交的步骤！很简单，对吧？而且速度也非常快。在审查提交时，它是一个能帮你节省大量时间的出色工具。说到提交，让我们看看另一个默认工具！

### 浏览：gitk

在上一节中，我们讨论了很多关于创建和推送提交的内容。现在，我们将要在这些提交的“原生环境”——仓库中，可视化它们。`gitk` 是一个简单的工具，可以让你直观地了解项目历史。你可以把它看作一个功能更强大的 `git log` 命令。更多关于 `gitk` 的文档可以在 [`https://git-scm.com/docs/gitk`](https://git-scm.com/docs/gitk) 找到。

既然你已经打开了 `git-gui`，那我们就用它来打开 `gitk`。只需从“Repository”菜单中选择“Visualize all branch history”。这样做会打开 `gitk`，你将看到如图 15-10 所示的窗口。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig10_HTML.jpg](img/484631_1_En_15_Fig10_HTML.jpg)

图 15-10 – gitk 界面

在窗口的顶部，你会看到项目中所有分支的所有提交列表。它以清晰的图形视图呈现，你可以在控制台上使用以下命令重现它：

```bash
$ git log --oneline --graph
```

你可以点击提交来获取关于它们的更多信息。选择一个提交会更新窗口底部的视图。左下部分又是一个差异视图，但多了一个功能：你也可以选择查看文件的旧版本或新版本。右下部分是在该提交中更改的所有文件的列表。你可以点击它们来查看差异视图中的更改内容。点击一个提交等同于执行以下代码：

```bash
$ git show <commit-hash>
```

这就是 `gitk`，`Git` 的默认浏览工具！既然你现在已经可以使用默认的图形化工具进行提交和浏览，那么是时候向你介绍其他工具了。



## IDE 工具

正如上一节所见，使用图形化工具提交比在控制台中输入命令要快得多。但依然存在一个问题：你必须离开集成开发环境（IDE）才能使用它们。如果能直接从编辑器中调用图形化工具，那岂不是更妙？

许多现代编辑器都能实现这一点。我将向你介绍两款集成了 Git 的热门 IDE，你可以用它们进行未来的开发。如果你不想使用它们，或者已经爱上了当前使用的编辑器，那么只要你的编辑器足够现代，它很可能也集成了 Git 工具或相关插件。每款 IDE 都有其独特的界面和用户体验，因此本节不会深入细节，仅展示可用的功能。

### Visual Studio Code

Visual Studio Code 是一款非常流行的编辑器，是由微软支持的轻量级 IDE；你可以在 [`https://code.visualstudio.com/`](https://code.visualstudio.com/) 找到它。作为新兴产品，它集成了所有炫酷的新功能，而 Git 正是其核心之一。VS Code 的外观和体验如图 15-11 所示。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig11_HTML.jpg](img/484631_1_En_15_Fig11_HTML.jpg)

图 15-11 Visual Studio Code

它与其他 IDE 界面类似，但有一点额外好处：你到处都能看到 Git 的痕迹。首先，如果你修改了一个被追踪的文件（例如 `README.md`），编辑过的部分会被高亮显示；再也不需要执行 `git diff` 了！

在窗口的左下角，你可以看到当前分支名称；点击它，就能选择要切换到的分支或创建新分支。如果有未暂存的文件，你的分支名旁会出现一个小的 `*` 符号，受影响的文件名旁会出现一个 `M` 图标。如果有已暂存但未推送的提交，你会看到一个 `+` 符号。

点击源代码管理图标即可访问 Git 选项卡，如图 15-12 所示。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig12_HTML.jpg](img/484631_1_En_15_Fig12_HTML.jpg)

图 15-12 源代码管理视图

这个视图的外观和操作方式与 `git-gui` 非常相似，就留给你自己去探索吧！

### Atom

Atom 是由 GitHub 推出的 IDE，同样是开发者的热门选择。你可以在 [`https://atom.io/`](https://atom.io/) 了解详情。其界面如图 15-13 所示。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig13_HTML.jpg](img/484631_1_En_15_Fig13_HTML.jpg)

图 15-13 Atom 界面

它拥有与 Visual Studio Code 相同的 Git 功能，但有一点小差异：你可以将 GitHub 账户关联到它，并从编辑器中直接创建 PR！同样，留给你自己去发现。

## 专用工具

我们已经了解了默认的 Git 工具和一些集成了 Git 的 IDE。现在，让我们看看一些专门为 Git 开发的工具。

### GitHub Desktop

如果你喜欢默认的 `gitk` 和 `git-gui` 工具，但讨厌它们的界面，那么 GitHub Desktop 是完美的选择。实话实说，默认工具功能强大，但在现代看来，其外观显得有些过时。GitHub Desktop（可在 [`https://desktop.github.com/`](https://desktop.github.com/) 找到）就是为了取代这些工具而创建的；它将所有功能整合到一个软件中。你可以在图 15-14 中查看 GitHub Desktop 的界面。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig14_HTML.jpg](img/484631_1_En_15_Fig14_HTML.jpg)

图 15-14 GitHub Desktop

### GitKraken

GitKraken 是由 Axolosoft 创建的 Git 客户端，正变得越来越流行。你可以从其官网 [`www.gitkraken.com/`](http://www.gitkraken.com/) 获取。它比其他所有工具都更先进，其目标是提升开发者的生产力。它甚至内置了一个代码编辑器！其界面如图 15-15 所示。

![../images/484631_1_En_15_Chapter/484631_1_En_15_Fig15_HTML.jpg](img/484631_1_En_15_Fig15_HTML.jpg)

图 15-15 GitKraken 概览

再次强调，界面与其他工具类似，但 GitKraken 的独特之处在于它的美观：它简直是美轮美奂！

