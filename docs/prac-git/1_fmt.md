# 一、Git 直觉

我们都试过了。我们的 Git 存储库处于不一致和不可调和的状态。我们已经发现了许多关于堆栈溢出的解决方案，并犹豫地粘贴到我们的命令行中。但是在每一次试图回到正常状态后，我们感觉自己离解决 Git 问题越来越远。因此，我们删除本地存储库，克隆存储库，然后重新开始。我知道我不止一次遇到过这种情况。这种情况很普遍，是对 Git 如何工作缺乏直觉的症状。我们倾向于选择阻力最小的路径，用 Git 术语来说，这意味着我们学会了承诺、推动和拉动。在某些情况下，我们学会了用树枝工作，但是如果我们偏离了快乐的道路，我们会变得不舒服。这本书恰恰想避免这一点。我们将建立一个坚实的直觉基础，在此基础上，我们将应用具体的命令和解决方案。这允许我们首先对我们所处的情况进行推理，然后从我们的工具包中选择正确的解决方案。因为我们已经实践过了，所以我们可以放心地应用解决方案。

这一章将在一个高层次上建立我们的直觉，我们将首先研究直觉如何映射到 Git 命令，以及我们的工作空间和存储库如何反映这些命令。

## 版本控制

在这一节中，我们将讨论当我们使用 Git 时，我们试图解决什么类型的问题和什么具体的问题。这是我们整个努力的基础和动力。Git 是一个版本控制系统，但是它在我们的日常生活中意味着什么呢？

Git 也称为内容可寻址文件系统。这种东西渗透到 Git 感知世界的整个方式中，并为 Git 能做的事情设定了界限。这意味着 Git 的核心是管理文件。当与 Git 交互时，我们要么管理文件和目录的版本，要么调查工作区的历史。

我们中的许多人都经历过类似图 1-1 的情况，在那里我们有一个工作区，基于一些任意的命名约定，到处复制着一个项目的不同版本。这就是当我们不积极地对软件进行版本控制时的结局。

![img/495602_1_En_1_Fig1_HTML.jpg](img/495602_1_En_1_Fig1_HTML.jpg)

图 1-1

工作区中命名不明确的文件夹，使得最新版本是什么以及它们之间的关系不明显

这种特别的方法导致了各种各样的困难挑战。这里要指出的重要一点是，这些问题或挑战都不是我们试图解决的问题或我们工作方式所固有的。这些工具是免费提供的；简直就是选择了一种不正当的工作方式。下面列出了直接在文件系统中工作时不可能或不必要的困难:

*   每个文件夹是如何相互关联的？

*   最新版本是什么？

*   两个具体版本有什么区别？

*   两种产品变体的共同基础是什么？

*   如何还原产品变型中的特定变更？

*   这种变化是在什么时间点引入的，由谁引入的？

*   我如何合并这两个文件夹？

在图 1-2 中，我展示了如何将相同的文件夹合并到一个工作空间图中。这允许我们保持对我们的软件如何随时间发展的感觉。

![img/495602_1_En_1_Fig2_HTML.jpg](img/495602_1_En_1_Fig2_HTML.jpg)

图 1-2

图 1-1 中的文件夹映射到工作区的图表中。这极大地增加了我们对历史的了解

这些问题以及更多的问题是 Git 每天为全球开发者解决的。在我们开始研究我们的第一个 Git 存储库之前，我们需要描述一些基本概念。语言是传达理解的一种强有力的方式，所以我建议你在谈论 Git 的时候尽量学究气。这将有助于你内化这些概念。当你是大师的时候，你想怎么含糊就怎么含糊。

## 基本 Git 概念

既然我已经提供了这类问题的一个非常基本的概述，我将深入到我们需要建立对 Git 的理解的基本构件中。

### 仓库

当我们在高层次上谈论 Git 时，我们谈论的是存储库中的协作。许多软件开发人员在 GitHub 或 GitLab 等平台上将他们的代码作为开源共享。每个软件项目由一个或多个存储库代表，这取决于项目背后的组织包含的策略。在许多情况下，存储库代表一个单一的源组件，如软件库或您可以下载并在您的计算机或网站上运行的产品。

对于本书的大部分内容，我们将在一个单一的存储库中工作，并且对于本书的大部分内容，该存储库将是本地的。也就是说，我们不会协作或使用在线平台来同步我们的存储库。

存储库包含有关我们版本化工作空间的所有可用信息。这包括所有的提交，所有的引用，以及存储库的整个历史。

> **Note**
> 新的 Git 用户，尤其是那些从另一个版本控制系统(比如 ClearCase 或 SVN)迁移进来的用户，担心整个存储库驻留在开发人员的本地 PC 上。他们担心存储库会占用不合理的空间，并且操作会很慢。深入探讨这个话题已经超出了本书的范围。简短的回答是，它不太可能成为大多数工作流的问题，如果它成为一个瓶颈，有工具和策略来处理它。

所有 Git 命令都在存储库的上下文中运行。无论我们是运行简单的命令与本地存储库交互，还是执行更复杂的在线协作命令，都是如此。本书中使用的所有练习都在存储库的环境中运行，您在日常生活中要做的所有工作也是如此。在存储库中开始工作有两种常见的方式。我们可以使用命令`git init`来初始化一个没有任何历史记录的新的本地存储库，并在那里开始我们的工作。这甚至可以在包含不受版本控制的内容的文件夹中完成。更常见的是，我们使用命令`git clone`来获得一个存储库的副本。存储库的来源通常是私有的(即本地的 Bitbucket)或公共的(即 GitHub cloud)存储库管理器。如果我们使用的是`clone`命令，我们通常称之为*克隆*一个存储库，我们称存储库的本地实例为*克隆*。

本地存储库通过一个名为 *remote* 的配置与源绑定在一起。除非您使用开源软件，否则您不太可能使用一个以上的遥控器。开源软件通常是用所谓的“基于分叉的”工作流开发的，我们将在后面的章节中介绍。协作通常是通过在本地和远程存储库之间推和拉变更来完成的。如何做到这一点将在后面介绍。

简而言之，存储库是软件项目历史的总和。这些都与元数据一起提交。存储库允许您在本地使用版本控制，并通过远程存储库与其他人协作。

> **Note**
> 一些商业软件开发在内部使用基于 fork 的工作流。这可能是由于软件工程部门中不同的信任级别或低成熟度造成的。我认为基于 fork 的工作流是一种反模式，或者在这种情况下最多是一种变通方法。基于 Google 的研究表明，感知开发人员生产力的一个关键因素是来自团队外部的源代码的可见性和可用性。

### 提交

Git 的基本单位是提交。直观地说，Git 提交代表了工作区在给定时间点的完整状态。提交还包含以下元数据:

*   在它之前有什么承诺

*   作者和委托人

*   时间戳

*   提交消息，包含提交内容的信息

> **Caution**
> 新的提交绝不会无缘无故地被创建。它们的创建由用户发起。这可能会给新用户带来一些挫折，他们不明白为什么在共享存储库中看不到他们的变更。经常发生的情况是，用户试图共享他们所有的新代码，但是没有创建新的提交，共享存储库已经是最新的，没有最新的更改。在分享之前，确保你提交了。

前一次提交被称为父提交。我们可以看到，我们创建了一个提交图，通过提交中的父指针连接在一起。提交可以有零个、一个或多个父级。

最常见的情况是只有一个父提交。当我们沿着一个单一的品系或链条前进时——创造一个又一个版本——就会发生这种情况。

存储库中的第一次提交是特殊的，因为它没有父提交。这是有意义的，因为在第一次提交之前什么都没有发生。第一次提交通常也称为初始提交。许多存储库的第一次提交具有消息“初始提交”,指示它是版本化历史的开始。如果我们看到大量的首次提交，这通常是开发人员在考虑版本控制之前做了太多工作的迹象。这是不好的，因为版本控制不应该是事后的想法。但是你在这里，所以你当然不会再在这种情况下结束。

一个提交也可以有任意多的父级。当分支合并时，提交以多个父代结束。我们稍后会谈到这一点，所以现在不用担心。我说提交可以有任意多的父类，这是真的。Linux 内核是一个有趣的地方，可以看到 Git 已经习惯了它的极限。Linux 和 Git 的发明者 Linus Torvalds 对章鱼合并有着臭名昭著的喜爱，在章鱼合并中许多分支被一次合并。这个工作流程显然适用于 Linux 内核和其他开源项目，但是我的建议是，如果您最终合并了两个以上的分支，那么您很可能做错了。

简而言之，Git commit 是一个表示工作空间的包，我们可以在任何时间点以闪电般的速度检索和研究它。

### 树枝和标签

Git 有两种类型的东西，对象和引用。我们之前描述的提交是不可变的，并且属于称为对象的类别。另一类有用的东西叫做引用，它要轻量级得多。

现在，我将介绍两种类型的引用，分支和标记。两者都指向我们使用提交构建的图中的特定提交，如前所述。

#### 标签

标签是 Git 中最简单的引用。它只是一个指向提交的指针。标记的提交用途是用以具体版本命名的标记来标记发布的提交。

在图 1-3 中，我们看到一个带有标签的提交；这允许我们引用这个提交，而不使用它的 sha。

![img/495602_1_En_1_Fig3_HTML.jpg](img/495602_1_En_1_Fig3_HTML.jpg)

图 1-3

一个标签指向提交`<sha>`

标签永远不会改变。这意味着我们在任何时候都可以通过一个名字返回到一个提交。讨论“1.0 版”发生的事情比一个龙沙更容易理解是怎么回事。

## 树枝

以我的经验来看，分支给开发人员带来了巨大的力量和挫折。然而，这种沮丧是没有理由的。没有经过适当的教育就简单地使用 Git，往往会缺乏心智模型。可视化 Git 图和分支是所有人都可以使用的强大动力。

一个分支就像一个标签，除了分支应该是移动的。当我们进行开发和创建提交时，当前活动的分支向前移动并指向我们创建的新提交。当前活动的分支也被称为我们已检出的分支。

> **Note**
>
> 虽然不一定要签出一个分支，但是这样做被认为是最佳实践，而且我认为在正常开发的所有情况下，您都要签出一个分支。当你已经检查出一个分支之外的东西时，你将最终处于所谓的超脱头状态，这听起来比它更危险。我们稍后将讨论如何结束这种状态以及如何安全地恢复。

在 Git 中，分支是非常轻量级的。它们的重量不超过 41 字节。这些字节代表一个提交 sha 和一个换行符。这意味着拥有许多分支的主要成本不是技术成本，而是受限于工程师在 Git 存储库中拥有许多指针所带来的认知开销。

在图 1-4 中，我们可以看到当我们创建多个提交时，当前活动的分支是如何移动的。我们将在第四章中讲述 Git 如何知道当前活动的分支是什么。

![img/495602_1_En_1_Fig4_HTML.jpg](img/495602_1_En_1_Fig4_HTML.jpg)

图 1-4

Git 分支随着更多提交的创建而移动

Git 使用名为 `master` 的分支作为默认分支。这意味着我们期望大师分支是真理的主要来源，也是最重要的分支。在其他版本控制系统中，这可以称为主干或主线。有一些约定期望默认分支被命名为 `master`，我强烈建议您不要将您的单一真理源分支命名为 `master` 以外的名称。这样做后果自负。解决任何实际问题的可能性极小。

在 Git 中，我们可以有许多分支，但是建议我们有少量的长期或永久分支。以我的经验来看，需要一个以上的永久分支机构是人为的和被曲解的。拥有许多分支通常会导致出现过于复杂的工作流，从而在开发过程中产生开销。复杂的工作流经常被引入，以创建更高质量、更安全的集成，以及类似的其他东西，但通常，它们最多是处理软件工作方式中更深层次问题的症状。

## 设置 Git 和 Git 表格

既然我们已经介绍了基础词汇，我们要确保一切都设置好了。然后，我们可以深入实际的 Git 库，在那里进行一些有意识的练习。我倾向于把所有东西都放在 Git 存储库中，所以你不会惊讶我们在本书中使用的练习是以 Git 存储库的形式交付给你的。

这就是为什么我们现在将介绍我们的第一个命令。如前所述，Git 是一个分布式版本控制系统。在您的日常生活中，您很可能会在云中托管的存储库或许多存储库管理器中的一个上进行协作。我们使用 `git clone` 命令来获取存储库的本地副本，以便在其中工作。

### Git 克隆

克隆是一个两步命令:首先，它下载 Git 存储库，然后，它将存储库的默认分支上最近的提交检出到工作区。

首先，这使您能够更改文件、编译代码和运行测试——所有这些任务都是您通常在带有源代码的工作空间中执行的。其次，当您在克隆期间下载整个存储库时，您可以比较代码的不同修订，并在存储库中以本地速度执行所有可能的版本控制命令。

克隆命令有许多变体，但就其基本形式而言，看起来是这样的:`git clone <remote-repository> <local-path>`。`git clone https://github.com/eficode-academy/git-katas.git git-katas`就是一个例子。这将把包含 git katas 的存储库下载到文件夹`git-katas/.git/`中，并将`master`分支上最新提交的工作区签出到文件夹`git-katas`中。

#### 那个。git 文件夹

我写这本书的一个目标是让 Git 变得不可思议，变成一个你可以使用的令人敬畏的工具。Git 的一个比许多人觉得烦恼的部分是。git 文件夹。虽然它感觉像一个神奇的文件夹出现在你的工作区，但它却是一个抽象世界的理智之源。

我们将不会深入到许多事情的细节。git 文件夹，但是出于直观的目的，让它包含以下内容就足够了

*   存储库的整个历史，包括数据

*   本地配置

*   指向当前已签出内容的指针

*   指向克隆来源的指针

这决不是一个完整的列表，但是它强调了非常重要的一点:当您克隆一个存储库时，您会在您的本地计算机上获得整个存储库。有很多方法可以获得一个较小的存储库子集，但是假设您获得了完整的存储库，并且它不会导致性能问题或不必要的空间使用。相反，它允许您脱机、异步工作，并以本地系统的速度工作。

随着克隆命令的引入，我们将进入第一个练习，并下载我们将使用的练习。

## SETTING UP GIT AND THE KATAS

是时候使用命令行了。我将展示在 Windows 中通过 Git Bash 执行的所有命令。这个命令行环境是随 Windows 一起安装的 Git 附带的，并且与 Linux 和 Mac 上的常见 shells 兼容，因此无论您选择什么平台，您都应该能够识别所有内容。一些用户报告了使用 zsh 命令行的问题。如果您遇到这种情况，请运行 bash 中的练习。

### 检查 Git 正在工作

首先，我们将打开一个命令行并运行`git --version`命令来检查一切是否按预期运行。

*   打开您喜欢的命令提示符。

*   在任何位置执行命令`git --version`。

*   您应该会在命令行中看到正在运行的 Git 版本的输出。

预期的结果应该如下所示:

```
$ git --version
git version 2.25.0.windows.1
```

我们得到的是 Git 的安装版本。我的情况是版本`2.25.0.windows.1`。在撰写本文时，这是 Git 的最新版本。我建议你更新到这个版本。Git 中发布了许多好东西，包括性能和 UX 智慧。所以要跟上版本。

### 检索 Git 卡塔

我们将要用来练习我们正在介绍的概念的练习叫做 Git katas，可以通过 GitHub 获得。

在我们开始使用 Git 进行具体练习之前，这个练习将带您完成克隆 Git katas 存储库的过程，并检查您是否有完整的练习集。如果您对基本的 shell 命令感到不舒服，那么现在正是阅读这些命令的好时机。

1.  启动命令行:打开您喜欢的终端，准备在其中执行命令。

2.  导航到您希望存储源代码的位置。我更喜欢将我的文件存储在`~/repos/organization/repo`中。

3.  使用 Clone 命令克隆 Git 卡塔:

    `git clone https://github.com/eficode-academy/git-katas.git`

4.  `cd`到`git-katas`文件夹，使用`ls`查看练习列表。

如果我运行上述命令，看起来如下所示:

```
$ cd ~/repos/randomsort

$ git clone https://github.com/eficode-academy/git-katas.git git-katas
Cloning into 'git-katas'...
remote: Enumerating objects: 34, done.
remote: Counting objects: 100% (34/34), done.
remote: Compressing objects: 100% (31/31), done.
remote: Total 1690 (delta 16), reused 7 (delta 3), pack-reused 1656
Receiving objects: 100% (1690/1690), 486.60 KiB | 1.72 MiB/s, done.
Resolving deltas: 100% (708/708), done.

$ cd git-katas

$ ls
3-way-merge/                  basic-staging/             ff-merge/        merge-driver/     rebase-interactive-autosquash/  test.ps1
advanced-rebase-interactive/  basic-stashing/            git-attributes/  merge-mergesort/  reorder-the-history/            test.sh
amend/                        bisect/                    git-tag/         objects/          reset/                          utils/
bad-commit/                   commit-on-wrong-branch/    ignore/          Overview.md       reverted-merge/
basic-branching/              commit-on-wrong-branch-2/  img/          pre-push/         save-my-commit/
basic-cleaning/               configure-git/             investigation/   README.md         SHELL-BASICS.md
basic-commits/                detached-head/             LICENSE.txt      rebase-branch/    squashing/
basic-revert/                 docs/                      merge-conflict/  rebase-exec/      submodules/

$
```

在这个小例子中有很多事情在发生。首先，我们从 `clone` 命令中得到很多输出，但幸运的是，我们可以忽略它，除非我们试图调试某些东西。其次，有两件事我们可以忽略，大多数人通常会忽略。我们经常会忽略。git 远程存储库的一部分，并让 Git 和存储库管理器对其进行分类。许多人忽略了命令的最后一部分。这将把存储库克隆到与存储库同名的文件夹中，如下例所示:

```
$ git clone https://github.com/eficode-academy/git-katas
Cloning into 'git-katas'...
remote: Enumerating objects: 34, done.
remote: Counting objects: 100% (34/34), done.
remote: Compressing objects: 100% (31/31), done.
remote: Total 1690 (delta 16), reused 7 (delta 3), pack-reused 1656
Receiving objects: 100% (1690/1690), 486.60 KiB | 1.72 MiB/s, done.
Resolving deltas: 100% (708/708), done.

$ ls git-katas
3-way-merge/                  basic-staging/             ff-merge/        merge-driver/     rebase-interactive-autosquash/  test.ps1
advanced-rebase-interactive/  basic-stashing/            git-attributes/  merge-mergesort/  reorder-the-history/            test.sh
amend/                        bisect/                    git-tag/         objects/          reset/                          utils/
bad-commit/                   commit-on-wrong-branch/    ignore/          Overview.md       reverted-merge/
basic-branching/              commit-on-wrong-branch-2/  img/          pre-push/         save-my-commit/
basic-cleaning/               configure-git/             investigation/   README.md         SHELL-BASICS.md
basic-commits/                detached-head/             LICENSE.txt      rebase-branch/    squashing/
basic-revert/                 docs/                      merge-conflict/  rebase-exec/      submodules/
```

正如您在前面的数据中看到的，在大多数情况下，这足以获得想要的结果。这将我们需要记住的命令减少到了 `git clone <repository>`。

故障排除:如果您正在键入克隆命令，并得到一个“权限被拒绝”的错误，这可能是因为您拼错了 URL。尝试复制粘贴命令，看看它是否有效。

现在你已经完成了我们的第一个练习，你已经确保你已经安装了 Git 并且正在运行，你也已经下载了 Git 表单，所以我们可以在本书的其余部分使用它们。

## 在仓库里找到我们的方向

现在，我们到了重要的部分:在 Git 存储库中工作。

在这一部分中，当我们与 Git 交互时，我们将使用几个 Git 命令来查看存储库内部，并使用几个 shell 命令来导航工作区。

我们将介绍命令:状态、日志和检验。

我们将深入讨论状态，但是日志和签出都是很大的命令，我们将在本书的过程中逐步介绍。

### Git 状态

当我教 Git 的时候，我总是告诉我的学生:“如果你对将要发生的事情或者你应该做什么有疑问，只要运行 `git status` Git 就会告诉你。”虽然这有点夸张，但所有查询都应该以 `git status` 开头。

`git status` 告诉您工作区的状态，以及它与当前签出的内容相比如何。如果工作区与检出的工作区相同，那么这个工作区就是干净的。如果工作区包含任何种类的变更，那么这个工作区就被称为脏的。可以修改、删除、添加或重命名文件。Git 还有一个被忽略路径的概念，从 Git 的角度来看，被忽略路径的变化不会使工作空间变脏。文件如何经历这些状态如图 1-5 所示。

![img/495602_1_En_1_Fig5_HTML.jpg](img/495602_1_En_1_Fig5_HTML.jpg)

图 1-5

文件可能处于的不同状态以及在这些状态之间转换的操作

### Git 日志

当我们处于版本控制的领域中时，能够查看存在什么版本以及它们如何相互关联是一个重要的特性。`git log` 是我们查看存储库历史的最基本的方式。虽然 `git log` 是一个基本命令，但它也是最容易配置的命令之一，而且标志和参数的数量可能会令人望而生畏。不要绝望，我会引导你自信地使用 `log`。

如果您查看下面的清单，您会看到一个没有任何命令和标志的 `log` 运行，配置了默认的 Git 2.25 安装。在这个存储库中，只有几个提交，在一个分支上，和一个标签。提交是按时间倒序进行的，这意味着最新的提交将首先打印，然后跟随每次提交的父指针，直到我们到达第一次提交。

在这个视图中，每个提交都包含大量信息。这里的所有数据都是在每次提交时打印的，这种行为对于大多数用途来说往往过于冗长。我们还可以看到它们指向的引用和提交。

```
$ git log
commit 335e019ac148297bd938f137ea9c7cf617c07576 (HEAD -> master, origin/master, origin/HEAD)
Author: Johan Sigfred Abildskov <randomsort@gmail.com>
Date:   Thu Feb 13 11:10:55 2020 +0100

    Clean up unused trainer-notes.md

commit c1514f22ebb31280d26b3062134a7066c59df737
Author: Alex Blanc <test@example.com>
Date:   Sat Oct 19 17:38:32 2019 +0200

    Add kata Rebase Interactive with autosquash

commit 032a8fcdef22a53f123f914a8b7b2d7d87cdd2e7
Author: Johan Abildskov <randomsort@gmail.com>
Date:   Mon Feb 10 14:35:27 2020 +0100

    Fix typos in submodule README
```

如前所述，`log`命令的冗长对于获得一个概述来说不是很有用，所以在接下来的几个清单中，我们将配置我们的`log`命令，使其更加简洁。首先，我们将对与前面相同的日志命令使用标志`--oneline`，以获得更精简的日志视图。整个命令变成了`git log --oneline`，得到的输出可以在下面的清单中看到（下一个清单！）。`--oneline`标志将提交消息截断为主题，并将`sha`截断为较短的前缀。这使得它更容易得到一个概述。

```
$ git log --oneline
335e019 (HEAD -> master, origin/master, origin/HEAD) Clean up unused trainer-notes.md
c1514f2 Add kata Rebase Interactive with autosquash
032a8fc Fix typos in submodule README
262c478 Fix three typos
1e07423 Expand  on  submodules kata
1ef8902 Use explicit numbering
dbfccc8 Added pointer to Overview also as Learning Path
1848caf Reordered katas on Overview and added missing ones
```

如果我们遗漏了前面视图中的引用，这可能是由于 Git 的一个过时版本。在这种情况下，我们可以使用标志`--decorate`让 Git 用相关的指针注释提交。我们的命令就变成了`git log --oneline --decorate`。在新版 Git 中，修饰是默认的`--oneline`行为。使用标志`--no-decoration`可以模拟一个旧版本 Git 的例子。

```
$ git log --oneline
335e019  Clean up unused trainer-notes.md
c1514f2 Add kata Rebase Interactive with autosquash
032a8fc Fix typos in submodule README
262c478 Fix three typos
1e07423 Expand  on  submodules kata
1ef8902 Use explicit numbering
dbfccc8 Added pointer to Overview also as Learning Path
1848caf Reordered katas on Overview and added missing ones
```

只要我们只使用一个分支，因此有一个线性的历史，没有不同的开发线程，这对我们来说就足够了。当我们在第三章中研究更复杂的历史时，我们会在日志命令中添加更多的工具。然而，有一个标志对于限制我们在日志输出中获得的提交数量非常有用。我们可以使用标志`-n <number>`将日志输出中的条目数量限制为`<number>`。对于小数字，我们可以使用文字数字作为标志。例如，`git log -3`将只输出三次提交。在清单 6 中，我们用标志`--oneline`、`--decorate`和`-n 2`运行。

```
335e019 (HEAD -> master, origin/master, origin/HEAD) Clean up unused trainer-notes.md
c1514f2 Add kata Rebase Interactive with autosquash
```

> **Note**
> 您可以使用`gitk`代替`git log`来获得更漂亮的基于 GUI 的输出。有些人更喜欢这样，很少有人知道不使用 Sourcetree 或 Git kraken 之类的成熟 GUI Git 客户端也能获得这样的概览。你可以不带参数的使用。

## 摘要

在本章中，我们介绍了我们正在处理的基本问题空间，即维护和关联文件和目录集合的多个版本。我们还确保安装了 Git，并使用命令`git clone`下载了 Git katas。然后，我们使用`git log`简要地查看了一个小型存储库的历史。