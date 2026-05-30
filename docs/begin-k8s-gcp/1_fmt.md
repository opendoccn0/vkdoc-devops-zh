# 一、简介

2016 年，我的最终客户是一家全球物流公司，该公司正在升级一个使用了 15 年的整体清关系统，该系统基于应用服务器(`WebLogic`)、关系 SQL 数据库(`Oracle`)和消息队列(`TIBCO`)。每一层中的每个组件都是一个瓶颈。四节点 `WebLogic` 集群无法处理负载，最慢的 SQL 查询需要几秒钟才能处理完毕，将消息发布到 `TIBCO EMS` 队列类似于将羽毛扔进 100 米深的井中。这是一个任务关键型系统，使货物能够通过欧盟各地的清关中心进行转运。这个系统的崩溃(或显著减速)将意味着几个国家和办公室的空架子，等待隔夜文件，逐渐停止。

我被指派领导一个团队负责系统的重新架构。该团队由每个技术层的高度合格的主题专家组成。我们在有助于创建现代的、高度可伸缩的、高度可用的应用的大多数工具方面都有专业知识:用于 NoSQL 数据库的 `Cassandra`、用于消息传递的 `Kafka`、用于缓存的 `Hazelcast` 等等。但是 Java monolith 呢？我们已经将应用逻辑分解到合适的有界上下文中，并且有了一个可靠的微服务架构蓝图，但是无法获得一个容器——更不用说容器*编排*—专家来帮助我们进行设计。

我不愿意在我已经很忙的日程上增加更多的活动，但我非常渴望看到这个项目完成，我对自己说:“管它呢，我会自己处理的。”第一周，在我绞尽脑汁地思考了这个主题的文献之后，我认为我犯了一个大错误，我应该说服自己离开这个专业领域。市场上有大量自称为“容器编排者”的公司:`Docker Swarm`、`Apache Mesos`、`Pivotal Cloud Foundry`——客户的最爱——当然还有 `Kubernetes`。每一个都有完全不同的管理容器的概念、工具和工作流程。比如在 `Cloud Foundry`，纯 Docker 容器是二等公民；开发人员应该将代码直接“推入”平台，并通过一种称为“构建包”的机制，让代码在后台与其运行时相匹配。我对 `Pivotal Cloud Foundry` 的方法持怀疑态度，这种方法感觉就像 `WebLogic` 的翻版，在服务器端缺少一个依赖就会导致部署失败。

我试图用建筑师的眼光来处理这个问题，通过理解概念，查看图表，并找出组件如何一起工作，但我就是“不明白”。当遇到诸如“零停机迁移*确切地说是*是如何工作的？”这样的难题时我只能用模糊的词语来表达。因此，我决定，如果我想回答这些复杂的问题，并深入了解容器编排器，我必须卷起袖子。

在我动手之前，我必须选一个管弦乐队。我根本没有时间去修补每一个。`Docker Swarm` 在 2016 年感到过于简单，因为企业系统中还需要协调负载均衡器和存储系统之类的东西。`Mesos` 感觉像是一个通用的解决方案，其中 Docker 是在其开发的后期阶段被硬塞进去的。这给我留下了 `Kubernetes`，它的文献记录很少，只有它的谷歌遗产作为其看似独特的销售主张。尽管当时还处于起步阶段，但 `Kubernetes` 似乎关心的是实现高可扩展性和高可用性的一般战略，以及支持上述架构属性的网络和存储资源的复杂编排。`Kubernetes` 似乎试图解决*的权利问题*。

然而，在当时，库伯内特文学的复杂性是压倒性的。大多数文本开始解释支撑 `Kubernetes` 集群的所有内部组件(`Kubelet`、`Kube Proxy`、`etcd` 等。)以及他们是如何合作的。解释 `Kubernetes` 是如何工作的很好，但演示它如何帮助解决世俗问题并不理想。相反，一些其他文本以 30，000 英尺的概述开始，迅速抛出复杂的术语，一次全部:吊舱、复制控制器、扩音器等。

正如我一生中多次做过的那样，我决定把我的发现组织成一个简单的结构，让我原始的猿猴大脑能够理解；所以我开始了我的研究冒险，打算在博客上记录我的见解。但是在这个过程当中发生了意想不到的事情。

当我的实验室实验进行了几周后，我意识到我不再是在研究所谓的“容器编排器”意识到容器——或者更准确地说是 Docker 映像的使用——从架构的角度来看是无关紧要的。`Kubernetes` 远不止这些。这是一个更基本问题的答案；如何在操作系统级别，而不是在应用级别实现*通用的分布式计算。*

当硬币落下时，我既兴奋又害怕。《这就是未来》像一张破唱片一样在我脑海里不停播放。`Kubernetes` 不再是一个“选择”;我处理的问题不是什么样的容器编制器风格最适合实现基于 clearance 微服务的应用。我站在一种技术的前面，这种技术可能会在几年后改变每个人进行通用分布式计算的方式。这就像我第一次在一台只能说 MS-DOS 和 Windows 的电脑上启动 Slackware Linux 的那一刻。

看，在 20 世纪 80 年代，运行 MS-DOS 的 Intel PC 允许一个用户一次运行一个程序。当 GNU/Linux 出现时——承认当时存在其他类似 Unix 的操作系统，如 Xenix、SCO 和 MINIX——像我这样的普通用户第一次有能力在一台计算机上同时运行多个程序。`Kubernetes` 在进化的道路上更进一步，增加了在不同的计算机上同时运行多个程序的能力。

换句话说，除了硬件抽象之外，现代操作系统的“魔力”在于它有助于并行运行程序，并以水平方式管理它们，从每个程序占用多少 CPU 周期、哪个 CPU 和/或内核支持它们等等中抽象出来。当你启动一个将音频文件压缩成 MP3 的任务时，比方说，通过使用蹩脚的编码器并键入`lame equinoxe.wav -o equinoxe.mp3`，你*不需要关心*进程将被分配到哪个 CPU 或内核。想象一下，如果你有 1000 台电脑，而你不必担心哪台电脑会接手这项工作？您可以同时运行多少个 MP3(或视频编码)作业？这正是 `Kubernetes` 允许您以无缝的方式做到的，这种方式从根本上来说并不比普通 Linux 将用户与任务切换和 CPU/内核分配的不确定性隔离开来更难。

为了解决最初的困境，“`Kubernetes` 是一个容器编排者吗？”。是的，就 Linux 是可执行和可链接格式(`ELF`)文件的编排者而言。`Kubernetes` 不仅仅是运行在多个机器上的 Docker 主机——事实上，它还可以编排 Windows 容器和其他容器类型，如 *rkt* (Rocket)。此外，`Kubernetes` 如今已经是通用分布式计算(包括网络和存储资源)的事实上的平台，每个大型云和本地供应商对其无处不在的支持就证明了这一点。

## 为什么 Kubernetes 在谷歌云平台上

`Kubernetes` 最初由谷歌设计，并于 2014 年公布。谷歌于 2015 年 7 月 21 日首次发布了 `Kubernetes 1.0`，当时它将其捐赠给了云原生计算基金会(`CNCF`)。`CNCF` 最初成立的主要目的是使 `Kubernetes` 的供应商中立，由 Linux 基金会管理。`Kubernetes` 的设计受到了 `Borg` 的影响，`Borg` 是谷歌用来运行其数据中心的专有系统。

在其白金会员中，`CNCF` 包括每一个主要的云供应商(谷歌本身、亚马逊、微软、IBM、甲骨文和阿里巴巴)以及在内部部署领域更熟悉的公司，如 RedHat、英特尔、VMWare、三星和华为。`Kubernetes` 穿不同的皮肤——它是不同的品牌——取决于供应商。以 AWS 为例，它被称为“亚马逊弹性 `Kubernetes` 服务”(`EKS`)；在 Azure 中，它被称为“Azure `Kubernetes` 服务”(`AKS`)。几乎每个主要的公共和私有云提供商都提供了 `Kubernetes` 的化身，但是我们选择了谷歌容器引擎(`GKE`)。为什么呢？

读者不应该妄下结论说“如果它是谷歌制造的，它在谷歌上运行得更好。”这种推理有两点是错误的。首先，`Kubernetes` 项目自 2015 年开源并移交给 `CNCF` 以来，除了来自个人爱好者的捐助外，还收到了来自各个赞助商的重大捐助。其次，`Kubernetes` 是否被认为“运行良好”取决于无数的背景因素:用户与最近的谷歌数据中心的距离、特定的存储和网络需求、特定云供应商的产品目录中可能提供或不提供的特殊云原生服务的选择，等等。

相反，作者选择谷歌云平台(`GCP`)是因为它的*教学*便利性，换句话说，它给那些在 `Kubernetes` 世界迈出第一步的读者带来的好处:

*   为读者提供 300 美元(美元)或等值的当地货币，让他们体验真实世界的生产级云平台。

*   一个集成的 Shell(`Google Cloud Shell` ),它将读者从设置复杂工作站配置的负担中解放出来。端到端的学习之旅只需要一个网络浏览器:Chromebook 或平板电脑就足够了。

*   高度集成的网络(负载均衡器)和存储资源的可用性，这些资源在本地/本地环境(如 `Minikube` 或 RedHat `OpenShift`)中可能不存在或难以设置。

最后，`GKE` 是一款可供生产的世界级产品，被飞利浦等蓝筹股公司所采用。如果 `GCP` 的服务产品适合眼前的需求，读者可能会选择将他们公司的工作负载直接迁移到 `GCP`，而不是——必须——重新投资 AWS 或 Azure 的具体技能。

## 这本书是给谁的

这本书是为绝对初学者而写的，他们希望将 Kubernetes 带来的*基础*功能内在化，如动态扩展、零停机部署和外部化配置。初级 Linux 管理员、操作工程师、用*任何*语言开发基于单片 Linux 的应用的开发人员以及解决方案架构师——他们乐于卷起袖子——都是理想的候选人。

这本书是独立的，不需要云计算、虚拟化或编程等领域的高级知识。甚至不需要精通 Docker。由于 Kubernetes 实际上是一个 Docker 主机，读者可以在谷歌云平台上首次试验 Docker Hub 中的 Docker 和公共 Docker 映像，而无需在本地机器上安装 Docker 运行时。

读者只需要对 Linux 的命令行界面和使用简单 shell 脚本*的能力有最低限度的了解，但不一定要写*。第九章是一个例外，其中 Python 被广泛用于示例中——鉴于演示 StatefulSets 的动态性的挑战，这是必要的——然而，读者只需要理解*如何运行*提供的 Python 脚本，而不是它们确切的内部工作方式。

## 这本书有什么不同

这本书不同于其他看似相似的出版物，因为它优先考虑理解而不是覆盖广泛的大纲，并且它是以严格的自下而上的方式编写的，通常使用小代码示例。

由于这是一本注重教学的书，所以涵盖的主题较少。所选的主题是在循序渐进的基础上慢慢探索的，并使用例子来帮助读者观察、证明和内化【Kubernetes 如何帮助解决问题，而不是它的内部是什么。

自下而上的方法使读者从第一章开始就能提高工作效率，而不必“提前阅读”或等到书的末尾才设置基于 Kubernetes 的工作负载。这种方法也减少了读者在任何给定时间必须在脑海中闪现的概念的数量。

## 如何使用这本书

这本书有两种阅读方式:被动阅读和主动阅读。

被动方法包括远离电脑阅读书籍。20 世纪 70 年代和 80 年代的许多书都是以被动风格写成的，因为读者家里通常没有电脑。

鉴于作者是在这个时代阅读书籍长大的，本文将被动读者视为一等公民。这意味着所有相关的结果都呈现在书上；读者很少需要自己运行命令或脚本来理解它们的效果。同样，所有代码都在书中重现——除了用文字描述变化的小变化。使用这种方法的唯一问题是，读者可能会倾向于读得太快而忽略重要的细节。避免陷入这个陷阱的一个有效方法是使用荧光笔并在空白处写笔记，这将导致一种自然而有益的减速。

主动阅读模式是指读者在阅读时运行建议的命令和脚本。这种方法有助于以更快的方式内化示例，并且还允许读者尝试他们自己对所提供的代码的修改。如果遵循这种方法，作者建议使用 Google Cloud Shell，而不是与一个潜在的有问题的本地环境进行斗争。

最后，不管读者是选择被动阅读还是主动阅读，作者建议每次阅读“一次完成”一整章。一章中的每一节都介绍了一个重要的新概念，作者希望读者在阅读下一章时能记住这个新概念。表 1-1 以小时为单位提供了每章的预计阅读时间。

表 1-1

每章的预计阅读时间(小时)

| 章节 | 被动阅读 | 主动阅读 |
| --- | --- | --- |
| 第 1 章 | 01 时 | 02 时 30 分 |
| 第 2 章 | 02 时 | 04 时 30 分 |
| 第 3 章 | 01 时 30 分 | 03 时 30 分 |
| 第 4 章 | 01 时 30 分 | 03 时 30 分 |
| 第 5 章 | 01 时 | 02 时 30 分 |
| 第 6 章 | 01 时 | 02 时 30 分 |
| 第 8 章 | 01 时 | 02 时 30 分 |
| 第 9 章 | 02 时 | 04 时 30 分 |

## 约定

本书使用了以下印刷惯例:

*   *斜体*引入一个新的术语或概念，值得读者关注。

*   大写的名词如“服务”或“部署”指的是 Kubernetes 对象类型，而不是它们在英语中的常规含义。

*   文本用于指代语法元素，如 YAML 或 JSON、命令或参数。后者还包括用户自定义的名称，如`my-cluster`。

*   `<IN-BRACKETS-FIXED-WIDTH>`文本是指命令参数。

*   `dot.separated.fixed-width-text`用于指各种 Kubernetes 对象类型中的属性。可以通过运行`kubectl explain <PROPERTY>`命令获得这些属性的详细描述，例如`kubectl explain pod.spec.containers`。运行`kubectl`要求我们首先设置一个 Kubernetes 集群，我们将在下面的小节中介绍这个集群。在某些情况下，如果上下文暗示父属性，则可以跳过父属性。例如，有时可以使用`spec.containers`或简单的`containers`，而不是`pod.spec.containers`。

此外，为了简洁起见，并使该文本更容易理解，命令的输出(`kubectl`在大多数情况下)可以修改如下:

*   如果一个命令生成一个包含多列的表格显示，那么与当前讨论无关的列可能会被忽略。

*   如果命令产生与上下文无关的警告(例如，它们警告用户新 API 中的特性)，则这样的警告可能不会被显示。

*   只要能改进格式，就可以添加或删除空白。

*   长标识符可以通过用星号替换所述标识符内的样板词片段来缩短。例如，标识符`gke-my-cluster-default-pool-4ff6f64a-6f4v`代表一个 Kubernetes 节点。我们可以将这样的标识符显示为`gke-*-4ff6f64a-6f4v`，其中`*`代表`my-cluster-default-pool`。

*   每当日期部分使示例超出书的列长度和/或当包括整个日期时间字符串无助于手头的讨论时，可以省略日期部分。例如，像`Wed Aug 28 09:17:27 DST 2019 – Started`这样的日志行可以简单地显示为`17:27 - Started`。

最后，源代码清单和命令可能会使用反斜杠`\`来表示多个参数，否则这些参数可能会使用一个长行来编写:

```
$ gcloud container clusters create my-cluster \
    --issue-client-certificate \
    --enable-basic-auth
```

读者可以随意忽略反斜线(从而忽略回车),如有必要，可以将由多行组成的示例写成一个长行。

## 设置 GCP 环境

截至本书付印时，谷歌为其平台上的新账户提供 300 美元的信用额度。300 美元足够多次尝试本书中的例子，甚至运行一些额外的宠物项目一段时间。创建帐户的步骤如下:

1.  前往 [`https://cloud.google.com/`](https://cloud.google.com/) 。

2.  单击“免费试用”按钮。

3.  按照提示和问题进行操作。

4.  询问时输入地址和信用卡。

信用卡在信用用完之前不会被扣费，但是需要验证用户的身份。当信用额度用完时，它还可以用来支付谷歌服务。

一旦建立了帐户，下一步就是启用谷歌 Kubernetes 引擎(GKE) API，这样我们就可以从命令行与它进行交互。步骤如下:

1.  前往 [`https://console.google.com`](https://console.google.com) 。

2.  点击左上角的汉堡按钮菜单，显示主菜单。

3.  选择位于“计算”标题下的“Kubernetes 引擎”，它会将浏览器重定向到 [`https://console.cloud.google.com/kubernetes`](https://console.cloud.google.com/kubernetes) 。

4.  选择“集群”

5.  寻找一条消息说“Kubernetes 引擎 API 正在被启用。”

请不要单击“创建集群”、“部署容器”或其他类似选项，因为我们将严格按照下一节中的说明从命令行工作。

## 使用谷歌云外壳

谷歌遵循代码优先的哲学。这是因为无论我们在 GCP 上执行什么操作——比如启动 Kubernetes 集群——我们都更喜欢编写脚本，以避免将来重复。因此，学习基于 GUI 的工作流，然后使用命令行重新学习相同的等效工作流，是不必要的重复工作。为了拥抱代码优先的方法，我们将使用 Google Cloud Shell 作为本书中所有示例的*实际环境。*

Google Shell 环境，作为一个一流的公民功能，总是可以在顶部菜单的左侧使用一个命令提示符图标，如图 1-1 所示。读者可能想知道，就学习一项只与谷歌捆绑在一起的技术而言，使用谷歌云外壳是否是一种虚假的经济。一点也不。

![img/486631_1_En_1_Fig1_HTML.jpg](img/486631_1_En_1_Fig1_HTML.jpg)

图 1-1

左上角菜单栏上的 Google Cloud Shell 图标

与微软的`PowerShell`不同，谷歌的云 Shell 并不是 Bash 的替代品。这是一个基于网络的终端——想想运行在网络浏览器上的 Putty 或 iTerm。它自动连接到一个小型的全功能 Linux 虚拟环境。所述虚拟机为我们提供了一个主目录，用于存储我们的文件，以及我们需要用于本书的预安装和预认证的所有实用程序和命令：

*   `gcloud`命令，它是 Google SDK 的一部分，已经通过验证，并且在我们登录时指向我们的默认项目
*   `kubectl`命令，它是 Kubernetes 客户端套件的一部分，一旦创建，就会被认证并指向我们基于 Google 的集群
*   `python3`命令，在第九章中用于演示状态集
*   `curl`命令，用于与 web 服务器交互
*   `git`命令，从 GitHub 下载代码示例

在本地机器上安装所述软件包的步骤取决于读者的机器运行的是 Windows、macOS 还是 Linux——以及在后一种情况下的具体发行版。谷歌在 [`https://cloud.google.com/sdk/install`](https://cloud.google.com/sdk/install) 为每个操作系统提供指令。我们建议读者在读完这本书后只设置一个本地环境。同样，如果读者运行的是微软 Windows 10，我们强烈建议使用 Linux (WSL)的 *Windows 子系统，而不是 Cygwin 或其他伪 Unix 环境。有关 WSL 的好处以及如何安装的更多信息，请参考 [`https://docs.microsoft.com/en-us/windows/wsl/`](https://docs.microsoft.com/en-us/windows/wsl/) 。

### 注意

本书中的许多例子提示读者打开多个窗口或标签来观察各种 Kubernetes 对象的实时行为。Google Cloud Shell 允许打开多个标签页，但是它们对于“并排”比较没有用。使用 TMUX 通常更方便，它是预先安装的，默认情况下正在运行。TMUX 是一个终端复用器，它允许将一个屏幕分成多个面板，还有许多其他功能。对于本书的范围，以下 TMUX 命令应该足够了：

**水平分割屏幕**

`Ctrl+B`(一次)然后`"`(双引号字符)

**垂直分割屏幕**

`Ctrl + B`(一次)，然后是`%`(百分比字符)

**在打开的面板间移动(因此它们被选中)**

`Ctrl + B`(一次)和箭头键

**增大/减小所选面板的尺寸**

`Ctrl + B`(一次)，然后 `Ctrl +`箭头键

**关闭面板**

在选定的面板上键入`exit`

有关 TMUX 的更多信息，请键入`man tmux`

## 下载源代码并运行示例

本书中包含的大型程序清单包括一个注释，其文件名通常位于第一行或第二行，这取决于第一行是否用于调用命令——使用 *shebang* 符号——如下所示：

```
#!/bin/sh
# create.sh
gcloud container clusters create my-cluster \
  --issue-client-certificate \
  --enable-basic-auth \
  --zone=europe-west2-a
```

本书包含的所有文件的源代码位于 GitHub 上的 [`https://github.com/egarbarino/kubernetes-gcp`](https://github.com/egarbarino/kubernetes-gcp) 。Google Cloud Shell 默认安装了 Git。以下命令序列将存储库克隆到本地主目录，并提供文件夹列表，一章一个文件夹：

```
$ cd ~ # Be sure we are in the home directory
$ git clone \
    https://github.com/egarbarino/kubernetes-gcp.git
$ cd kubernetes-gcp
$ ls
chp1  chp2  chp3  chp4  chp5  chp6  chp7  chp8 ...
```

为简洁起见，本文中的代码清单不包括章节号作为文件名的一部分。比如之前看到的代码显示的是`create.sh`而不是`chp1/create.sh`；读者应该在执行给定章节的代码之前切换到相关目录。例如：

```
$ cd chp1
$ ls
create.sh  destroy.sh
```

## 创建和销毁 Kubernetes 集群

在创建 Kubernetes 集群之前，我们必须决定要运行它的地理位置。谷歌使用术语*区域*来指代地理位置(例如，都柏林相对于伦敦),而*区域*则代表隔离区域(在电力供应、网络、计算等方面)的环境。然而，区域*标识符*包括地区和区域。例如，`europe-west2-a`选择了`europe-west2`内的区域`a`，这反过来标识了英国伦敦的一个谷歌数据中心。这里，我们将使用`gcloud config set compute/zone <ZONE>`命令。

```
$ gcloud config set compute/zone europe-west2-a
Updated property [compute/zone]:
```

同样的设置也可以作为一个标志提供，我们稍后会了解到。现在我们准备使用`gcloud container clusters create <NAME>`命令启动我们的 Kubernetes 集群：

```
$ gcloud container clusters create my-cluster \
    --issue-client-certificate \
    --enable-basic-auth
Creating cluster my-cluster in europe-west2-a...
Cluster is being health-checked (master is healthy)
done
kubeconfig entry generated for my-cluster.
NAME       LOCATION       MASTER_VERSION NUM_NODES
my-cluster europe-west2-a 1.12.8-gke.10  3
```

默认集群由三个虚拟机组成(称为*节点*)。在 Kubernetes 1.12 之前，`gcloud container clusters create`命令本身就足以创建一个简单的 Kubernetes 集群，但是现在，有必要使用显式标志，以便让用户知道默认设置不一定是最安全的。特别

*   为了避免设置自定义证书的复杂性，有必要使用`--issue-client-certificate`标志。
*   `--enable-basic-auth`标志对于避免建立更健壮的认证机制是必要的。

其他标志可能是必要的，也可能不是必要的，这取决于我们是否有全局默认值：

*   `--project=<NAME>`标志表示我们是否想要在其他项目中而不是默认项目中创建集群。Google Cloud Shell 通常会自动指向默认项目。如果有疑问，我们可以通过发出`gcloud project lists`命令来列出项目的数量。同样，如果我们想永久改变默认项目，我们可以使用`gcloud config set project <NAME>`命令。
*   `--zone=<ZONE>`标志指示将在其中创建群集的计算区域。可用区域的完整列表可以通过发出`gcloud compute zones list`命令获得。然而，对于更人性化的列表，包括设施所在的实际城市和国家，URL [`https://cloud.google.com/compute/docs/regions-zones/`](https://cloud.google.com/compute/docs/regions-zones/) 更有用。可以预先使用`gcloud config set compute/zone <ZONE>`命令指定默认区域，这正是我们在前面的例子中所做的。本章文件夹下提供的脚本，`create.sh`和`destroy.sh,`使用此标志设置区域。读者可以根据自己的喜好修改这些脚本。
*   `--num-nodes=<NUMBER>`标志设置 Kubernetes 集群将包含的虚拟机(节点)数量。这有助于试验更小和更大的集群，尤其是在高可用性场景中。

*   `--cluster-version=<VERSION>`标志指定了主节点和从节点的 Kubernetes 版本。命令`gcloud container get-server-config`列出了当前可用的版本。这本书已经过 ?? 版本的检验。如果忽略此标志，服务器将选择最新的稳定版本。如果一些例子因为新版本中引入的向后破坏的变化而失败，那么当运行`gcloud container get-server-config`命令时，读者可以指定哪个是`1.13`版本下的最新版本。或者，读者可以使用本章文件夹下提供的`misc/create_on_v13.sh`脚本。

一旦我们完成了 Kubernetes 集群，我们就可以通过发出`gcloud container clusters delete <NAME>`命令来处理它。添加`--async`和`--quiet`标志也是有用的，这样删除过程就可以在后台进行，而不会让文本污染屏幕:

```
$ gcloud container clusters delete my-cluster \
    --async --quiet
```

作者建议，只要有必要运行示例，就运行 Kubernetes 集群，以充分利用分配的信用。让一个三节点的 Kubernetes 集群运行几天，由于失误，可以很容易地增加一个价值超过 100 美元的账单，在这个过程中蒸发掉三分之一的免费信用。

本文中的所有例子都假设一个名为`my-cluster`的 Kubernetes 集群。为了方便起见，脚本`create.sh`和`destroy.sh`包含在本章的文件夹下。还有一个叫做`misc/create_on_v13.sh`的脚本，如果 GKE 选择了一个与 1.13 太不一致的默认版本，就不可能重现例子了。

## 在库伯内特斯思考

在 Kubernetes 中，几乎每个组件类型都被实现为通用的*资源*，在本文中，我们也经常称之为 *Kubernetes 对象*，或简称为*对象*——因为资源具有我们可以检查和更改的属性。以相对水平的方式管理资源；使用`kubectl`命令的大多数日常操作包括

*   列出现有对象

*   检查对象的属性

*   创建新对象和改变现有对象的属性

*   删除对象

让我们从对象列表开始。我们可以使用`kubectl api-resources`命令列出支持的资源类型。这些还不是实例本身，而是 Kubernetes 世界中存在的对象类型:

```
$ kubectl api-resources
NAME          SHORTNAMES  NAMESPACED  KIND
...
configmaps    cm          true        ConfigMap
endpoints     ep          true        Endpoints
events        ev          true        Event
limitranges   limits      true        LimitRange
namespaces    ns          false       Namespace
nodes         no          false       Node
...
```

注意，其中一种资源类型叫做`nodes`。节点是支持我们的 Kubernetes 集群的计算资源，所以这个类的对象保证预先存在——除非我们已经决定建立一个没有工作节点的集群。为了列出对象实例，我们使用`kubectl get <RESOURCE-TYPE>`命令。在这种情况下，`<RESOURCE-TYPE>`就是`nodes`:

```
$ kubectl get nodes
NAME                 STATUS  AGE   VERSION
gke-*-4ff6f64a-6f4v  Ready   92m   v1.12.8-gke.10
gke-*-4ff6f64a-d8nx  Ready   92m   v1.12.8-gke.10
gke-*-4ff6f64a-nw0m  Ready   92m   v1.12.8-gke.10
```

`<RESOURCE-TYPE>`还有一个*的简称*，是`nodes`的`no`。Kubectl 通常也接受同一个资源类型的单数(以及复数)版本。例如，在节点的情况下，`kubectl get nodes`、`kubectl get node,`和`kubectl get no`都是等价的。

一旦我们获得了对象实例的列表，我们就可以检查给定的选定对象的特定属性。这里我们使用命令`kubectl describe <RESOURCE-TYPE>/<OBJECT-IDENTIFIER>`来获得一个快速的屏幕摘要。我们选择第一个节点，因此`<RESOURCE-TYPE>`将是`nodes,`，而`<OBJECT-IDENTIFIER>`将是`gke-*-4ff6f64a-6f4v`:

```
$ kubectl describe nodes/gke-*4ff6f64a-6f4v
...
Addresses:
  InternalIP:   10.154.0.23
  ExternalIP:   35.197.220.185
  ...
System Info:
  Machine ID:       af2b11a0b29eb76e2592b4dd64f16308
  System UUID:      AF2B11A0-B29E-B76E-*-B4DD64F16308
  Boot ID:          22ba7558-7748-45f4-*-789d16d343d2
  Kernel Version:   4.14.127+
  Operating System: linux
  Architecture:     amd64
...
```

实际对象的底层逻辑属性结构可以通过添加`-o json`或`-o yaml`标志，使用`kubectl get <RESOURCE-TYPE>/<OBJECT-IDENTIFIER>`命令以 JSON 或 YAML 格式获得。例如:

```
$ kubectl get nodes/gke-*-4ff6f64a-6f4v -o yaml
kapiVersion: v1
kind: Node
metadata:
  name: gke-my-cluster-default-pool-4ff6f64a-6f4v
  resourceVersion: "19152"
  uid: 89b70bf4-c330-11e9-9bab-42010a9a0178
  ...
spec:
  podCIDR: 10.0.0.0/24
  ...
status:
  addresses:
  - address: 10.154.0.23
    type: InternalIP
  - address: 35.197.220.185
    type: ExternalIP
...
```

每个属性的语法和描述可以使用`kubectl explain <PROPERTY>`命令学习，其中`<PROPERTY>`由点分隔的字符串组成，其中第一个元素是资源类型，随后的元素是各种嵌套属性。例如:

```
$ kubectl explain nodes.status.addresses.address
KIND:     Node
VERSION:  v1

FIELD:    address <string>

DESCRIPTION:
     The node address.
```

就改变一个对象的属性而言，大多数命令如`kubectl scale`(在第三章中讨论)最终会改变一个或多个对象的属性。然而，我们可以使用`kubectl patch <RESOURCE-TYPE>/<OBJECT-IDENTIFIER> -p '<NEW-JSON>'`命令直接修改属性。在下面的例子中，我们将一个名为`greeting`的新标签的值`hello`添加到`gke-*-4ff6f64a-6f4v`:

```
$ kubectl patch nodes/gke-*-4ff6f64a-6f4v \
    -p '{"metadata":{"labels":{"greeting":"hello"}}}'
node/gke-*-4ff6f64a-6f4v patched
```

使用刚才显示的`kubectl get command`可以检查结果。然而，在大多数情况下，很少需要使用`kubectl patch`,因为要么有一个专门的命令来间接产生预期的变化——比如`kubectl scale`——要么我们将使用`kubectl apply`命令刷新对象的整个属性集。这个命令和`kubectl create`一样，将在本书中广泛讨论。

最后，处理对象包括运行`kubectl delete <RESOURCE-TYPE>/<OBJECT-IDENTIFIER>`命令。假设名为`gke-*-4ff6f64a-6f4v`的节点被视为任何其他常规对象，我们可以继续删除它:

```
$ kubectl delete nodes/gke-*-6f4v
node "gke-*-4ff6f64a-6f4v" deleted
```

添加`--force`标志将加快进程，当`<OBJECT-IDENTIFIER>`被省略时可以使用`--all`标志，以便删除声明的资源类型下的所有对象实例。或者，`kubectl delete all --all`可以用来清除*默认名称空间*中所有用户创建的资源，但是它不会销毁与名称空间无关的节点。大多数对象类型是在特定的命名空间中声明的；由于 pod 是驻留在名称空间中的对象的典型类型，我们将在第二章的末尾讨论这个主题。

### 注意

这本书经常会提示读者“清理环境”，或者从“新鲜的环境”开始这种请求也可以以意见的形式包括在内。例如:

```
# Clean up the environment first
$ kubectl apply -f server.yaml
```

还有一个隐含的假设是，读者也将以一个干净的环境开始每一章。清理环境意味着删除先前在 Kubernetes 集群中创建的所有对象，这样它们就不会占用当前示例所需的资源，同时也避免了名称冲突。

读取器可以通过发出`kubectl get all –all`命令列出默认名称空间中所有用户创建的对象，并逐个删除每个对象，或者使用`kubectl delete all –all`命令。如果这不起作用，或者读者觉得环境可能仍然被以前的工件污染，解决方案是关闭 Kubernetes 集群并启动一个新的集群。

## 这本书是如何组织的

这本书由九章组成。图 1-2 提供了一个高层次的架构图，可作为章节指南:

*   第一章，“简介”，包括使用 Google Cloud Shell、下载源代码示例和设置 Kubernetes 集群的说明。

*   第二章“Pod”介绍了 Pod 资源类型，这是 Kubernetes 中最基本的构建块。读者将学习如何引导 Pods 运行，从简单的一次性命令到 web 服务器。操作方面，如设置 CPU 和 RAM 约束，以及使用标签和注释组织 pod，也将包括在内。在本章结束时，读者将能够运行 Kubernetes 集群中运行的应用并与之交互，就像它们运行在本地机器上一样。

*   第三章，“部署和扩展”，通过引入部署控制器帮助读者将 Pod 提升到一个新的水平，部署控制器允许按需扩展 Pod 和无缝迁移，包括升级 Pod 版本时的蓝/绿部署和回滚。此外，使用水平 Pod 自动缩放(HPA)控制器演示了自动缩放的动态特性。

*   第四章“服务发现”，教读者如何在公共互联网上以及在 Kubernetes 集群中使用 Pods。此外，本章还解释了服务控制器如何与部署控制器交互，以促进零停机部署以及应用的正常启动和关闭。

*   第五章，“配置映射和秘密”，展示了如何通过使用配置映射或秘密控制器来存储配置，从而将配置从应用中外部化出来。同样，还将检查 Secrets controller 存储 Docker 注册表凭证和 TLS 证书的能力。

*   第六章“作业”着眼于使用作业控制器运行批处理进程的情况——不同于稳定的 web 服务器。Kubernetes 的并行化能力有助于减少大型、计算成本高的多项目批处理作业的总处理时间，这一点也受到了特别关注。

*   第七章“cron Jobs”描述了 CronJob 控制器，它可以以循环方式运行作业，并且依赖于大多数类 Unix 系统中 cron 守护程序的 crontab 文件所使用的相同语法。

*   第八章“DaemonSets”解释了如何在 Kubernetes 集群的每个节点上部署本地可用的 pod，以便消费 pod 可以通过本地 TCP 连接或本地文件系统从更快的访问时间中受益。

*   第九章，即最后一章“StatefulSets”，通过带领读者完成使用 StatefulSet 控制器实现原始键/值存储的过程，展示了高度可伸缩的有状态支持服务的本质。在本章结束时，读者将理解为什么云原生(托管)数据存储提供了几乎无与伦比的优势，以及如果读者选择推出自己的数据存储，StatefulSet 控制器提供的工具机制。

请注意，图 1-2 中的箭头表示逻辑流，而不是网络连接。同样，所描绘的节点是*工作者节点*。主节点，以及在其中运行的对象，由 GCP 管理，不在本初学者手册的范围之内。

![img/486631_1_En_1_Fig2_HTML.jpg](img/486631_1_En_1_Fig2_HTML.jpg)

图 1-2

Kubernetes 高级架构和章节指南