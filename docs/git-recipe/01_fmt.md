# 一、Git 入门

计算机软件制造商正面临着由微不足道的原因引起的困难挑战。一个典型的应用是由一个开发团队在很短的时间内处理成百上千个文件而产生的。每个文件都需要随时可供所有开发人员修改。当我们用时间线来补充这个场景时，情况就更加复杂了。任何开发人员都可以在任何时候修改每个文件。以下三个简单的因素使得源代码管理成为一项重要的任务:

*   文件的数量
*   开发者的数量
*   时间线

这些问题很多年前就已经知道了，正如你所预料的，有各种各样的软件工具可以使团队处理文本文件变得更加容易。这些工具通常被称为*版本控制软件*或*版本控制软件*。而 git 就属于这个家族。

git 是什么？

Git 是一个分布式版本控制系统，旨在支持 Linux 内核的开发。它由 Linus Torvalds 于 2005 年 4 月创建，现在由 Junio C. Hamano 维护。

git 区别于其他版本控制系统的主要特性是:

*   分支
*   数据完整性
*   位置
*   分布式的计算机系统
*   开放源码
*   最后但同样重要的是——受欢迎程度

*分支*模型是 git 最惊人的特性。我认为这本身就是切换到 git 的充分理由。使用 git，几乎可以瞬间创建分支，并且可以很容易地与其他开发人员合并和共享。虽然有许多复杂的操作可以在分支上执行，但是基本的用法是简单明了的。这鼓励了分支的广泛使用，我认为我说 git 分支模型改变了开发人员的工作方式并不夸张。

*数据完整性* 意味着 git 跟踪项目的所有文件和目录，这样就不可能引入未被注意到的更改。即使你想改变一个字节，你也必须创建一个版本。当你创建一个版本时，没有办法隐藏里面的东西。这是一个无法关闭的内置功能。因此，您可以完全信任 git:所有的更改都是作为修订版引入的，并且每个修订版都可以被检查。

Locality 提高了 git 的效率，并允许您即使在网络中断的情况下也能执行许多 git 命令。当您使用 git 时，您没有连接到任何服务器。大多数命令，比如 `commit`、`branch`、`merge` 和 `rebase`，都是以类似于 `mkdir`、`ls`、`rm` 等典型文件系统命令的方式在本地执行的。他们不进行任何数据传输。

因为 git 是一个*分布式*版本控制系统，所以每个存储库都是完全功能性的，既可以作为发送者也可以作为接收者。如果计算机之间有通信通道，它们的存储库可以双向交换内容。因此，您可以创建比集中式修订控制系统使用的客户机/服务器模式更复杂的工作流。

此外，git 是一个*开源*项目的事实，它正在成为世界上最*流行的*版本控制系统——你会发现有很好的理由开始学习 git。

## 1-1.在 Windows 上安装 git

问题

你想在 Windows 上安装 git。

解决办法

转到`http://msysgit.github.io/`并下载最新版本的 git for Windows 安装程序。在撰写本文时，这是版本 1.8.3。安装者名叫:`Git-1.8.3-preview20130601.exe`。运行安装程序，将所有选项设置为默认值。之后，git 就可以在您的系统上运行了。

它是如何工作的

在 Windows 上安装 git 有两种方法:

*   使用位于`http://www.cygwin.com`的 Cygwin 包
*   使用名为 msysgit 的独立安装程序。

在这个过程中，我们使用 msysgit 包。

当您运行从`http://code.google.com/p/msysgit/`下载的 msysgit 安装程序时，您会被问到两个问题:

*   如何配置路径？
*   如何配置行尾字符的转换？

标题为*调整路径环境*的对话框设置路径环境变量。Msysgit 安装程序不仅包含 git 二进制文件，还包含许多 Linux 程序，如`ssh`、`curl`、`ls`、`mkdir`、`rm`和`find`。使用默认设置，安装程序将 git 和这些程序复制到以下目录:

```
C:\Program Files (x86)\Git\bin
```

该文件夹包含`ls, mkdir, ssh, curl, find`等。

```
C:\Program Files (x86)\Git\cmd
```

该文件夹包含 git 二进制文件和运行 git 的 shell 脚本

对话框中的第一个选项是*仅使用 Git Bash】。使用此设置，path 变量不会被修改。当您启动 Windows 命令行并键入 git 时，命令行将响应一条消息，指出 git 命令不存在。*

第二个选择是*从 Windows 命令提示符*运行 Git，将 `C:\Program Files (x86)\Git\cmd` 文件夹添加到您的路径中。因此，您可以在 windows 命令行中使用 git 命令。但是，当您在 windows 命令行中键入 ssh 时，系统将会响应一条未知的命令消息。

最后一个选择是*从 Windows 命令提示符*运行 Git 和包含的 Unix 工具。该选项将两个文件夹 `C:\Program Files (x86)\Git\bin` 和 `C:\Program Files (x86)\Git\cmd` 添加到您的路径中。现在，您可以在 Windows 命令行中使用所有包含的工具:ssh、git、ls、curl 等等。但是 `C:\Program Files (x86)\Git\bin` 中的一些命令，如 find，与 Windows 中原来可用的命令重叠。原来的查找现在在命令行中不可用。

当我写这本书的时候，我的意图是展示可以在所有平台上以完全相同的方式工作的命令。因此，我决定使用 bash 命令行。如果您在 Windows 上工作并且想要使用 bash 命令行，那么您可以保留默认的首选*只使用 Git Bash】。*

第二个对话框名为*配置行尾转换*，将名为`core.autocrlf`的配置选项设置为以下值之一:`true`、`input`或`false`。该设置的含义总结在表 1-1 中。

表 1-1 。`core.autocrlf` 选项的所有值及其对签出和提交操作的影响

| 价值 | 检验 | 犯罪 |
| --- | --- | --- |
| `True` | `LF => CRLF` | `CRLF => LF` |
| `input` | 没有人 | `CRLF => LF` |
| `false` | 没有人 | 没有人 |

当您选择第一个设置值`true`时，git 将在签出和提交操作期间转换文件中的行尾字符。当您签出文件时，git 会将 LF 转换为 CRLF，当您提交时，git 会将 CRLF 转换为 LF。

第二个选择是`input`，只有在提交时才转换新行。在本例中，git 将行尾从 CRLF 转换为 LF。

第三个设置(`false`)关闭所有转换。

行尾字符的转换在配方 13-2 到 13-6 中有更详细的解释。无论您当前选择哪一个，您都可以使用以下命令之一来更改设置:

```
$ git config --global core.autocrlf true
$ git config --global core.autocrlf input
$ git config --global core.autocrlf false
```

安装完成后，运行开始菜单中的 git bash 应用。要验证安装是否成功，您可以运行以下命令:

```
$ git --version
```

它应该打印出您的系统上安装的 git 版本。

![image](img/sq.jpg) **提示**如果您想将当前目录更改为 c 盘的根目录，请使用以下命令:`$ cd /c`

这相当于命令:`c:`

## 1-2.在 Linux 上安装 git

问题

你想在 Linux 上安装 git。

解决办法

根据您的系统，运行以下命令之一:

```
# for Ubuntu
$ sudo apt-get install git

# for Fedora
$ sudo yum install git
```

它是如何工作的

在 Linux 上安装 git 最简单的方法是使用可用的包。如果你想使用 git 的源代码来编译和安装 git，请遵循方法 11-3 中描述的步骤。

要验证安装是否成功，您可以运行以下命令:

```
$ git --version
```

它应该打印出您的系统上安装的 git 版本。

## 1-3.在 OS X 上安装 git

问题

你想在 OS X 上安装 git。

解决办法

访问`http://code.google.com/p/git-osx-installer/`站点并下载 git 的最新可用版本。运行下载的安装程序，将所有选项设置为默认值。

它是如何工作的

在 OS X 上安装 git 最简单的方法是使用图形化安装程序。要验证安装是否成功，您可以运行以下命令:

```
$ git --version
```

它应该打印出您的系统上安装的 git 版本。

## 1-4.访问手册


# 问题

你想访问 git 手册。

# 解决办法

运行以下命令:

```
$ git help
$ git help -a
$ git help -g

$ git help commit
$ git commit --help

$ git help merge
$ git merge --help
```

# 它是如何工作的

Git 命令分为两大类:

*   瓷器命令

*   管道命令

命令是日常使用的高级命令。除其他外，这一群体包括:

```
$ git add
$ git commit
$ git help
$ git push
```

另一组称为*管道* ，包含低级命令。以下是一些例子:

```
$ git receive-pack
$ git update-index
$ git upload-pack
```

默认情况下，命令`$ git help`只列出了瓷瓶命令。如果你想列出管道命令和瓷器命令，使用`-a`开关`$ git help -a`。

您可以使用以下语法访问特定 git 子命令的文档:

```
$ git help [COMMAND]
$ git [COMMAND] --help
```

以下是访问`$ git commit`命令文档的命令:

```
$ git help commit
$ git commit --help
```

# 1-5.配置 git

# 问题

您希望配置 git 以准备工作。

# 解决办法

运行以下命令:

```
$ git config --global user.name
```

它应该打印出空的结果。这是因为在安装之后，用户名没有被配置。使用以下命令设置 `user.name` 配置选项:

```
$ git config --global user.name "John Doe"
```

输入你的姓名，而不是无名氏。

接下来，运行命令:

```
$ git config --global user.email john.doe@example.net
```

此命令将设置您的电子邮件。

# 它是如何工作的

如果您想在 git 存储库中创建提交，您必须配置两个设置:`user.name` 和 `user.email`。用作 `user.name` 和 `user.email` 值的字符串将存储在您创建的每个提交中。
