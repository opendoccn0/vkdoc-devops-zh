# 16. 处理永无止境的队列

随着你自管理的 GitLab 服务启动并运行，现在是时候专注于与该服务管理相关的管理任务了。首要任务涉及设置 Runner，以便用户可以为其 CI/CD 流水线运行作业。

## 管理共享 Runner

本节中，我们将探讨几种管理共享 Runner 的方法。

### 无所作为法

一种方法是什么都不做。没错，什么都不做。采用这种方法，你强制用户自行设置 Runner，他们可以在组或项目级别进行设置。毕竟，用户知道自己的构建和部署需求，那么为什么不让他们自己处理 Runner 呢？GitLab 通过提供 GitLab Runner 软件使这变得相对容易，用户可以将其安装在服务器上，并配置为使用你提供的 GitLab 服务。你可以坐享其成，无需费心管理那些烦人的 Runner。只不过你很可能会被要求帮助这些用户设置他们自己的 Runner，所以你也不能完全置身事外。



### 管理 GitLab Runner 集群

另一种方法是根据各种服务器特性（如 CPU/内存性能和操作系统类型）来设置一个 GitLab Runner 集群，甚至是一个由多个 GitLab Runner 子集群组成的超级集群。例如，如果你为需要开发 Windows 或 Mac 产品的开发者提供支持，最好的方法就是搭建一个他们可以使用的 Windows 和/或 Mac 服务器集群。你需要与他们协商这些服务器的 CPU/内存配置，但希望你能与他们就一个双方都满意的折中方案达成一致，并让他们自行管理用于需要高性能服务器任务的那些机器。

使用 GitLab Runner 集群的一个缺点是，这些服务器必须全天候（24/7）保持运行状态，考虑到有时它们可能闲置不用，这可能会很昂贵。我知道你们中有些人可能会想，完全可以通过计划任务让服务器在非高峰时段（例如深夜或周末）关机，这在 AWS 上很容易设置。但是，当某个计划要关闭的 Runner 上仍有作业在运行，或者在某些软件发布前的周末，该怎么办呢？你需要把这些因素都考虑进去。

### 管理自动扩缩容的 GitLab Runner

这引出了我们使用自动扩缩容共享 Runner 的方法，这些 Runner 可以根据需求动态启动或关闭。当你使用 `gitlab.com` 通过 Docker 容器运行作业时，你已经见识过自动扩缩容共享 Runner 的实际应用了；只不过你没看到它们在后台是如何工作的。在本章中，我将揭示这些 Runner 背后的运作原理，以便你可以自行搭建。和往常一样，我会在 AWS 中进行演示，但你也可以将其应用于其他常见的云服务。

首先，我们来明确一下术语，因为我可能会不小心把“自动扩缩容共享 Runner”简称为“共享 Runner”。^(¹⁷⁶) 从技术上讲，共享 Runner（也称为实例级 Runner）是任何可以运行作业的开发者都能使用的，无论他们属于哪个组或项目。这不同于组级或项目级 Runner，后者仅对特定组或项目中的成员开发者可用。自动扩缩容 Runner 则可以根据需求动态启动或关闭。这些 Runner 以池的形式管理，因此一个被启动的 Runner 可以按顺序处理多个作业；需要注意的是，一个 Runner 一次只能运行一个作业。当作业需求减少时（例如在晚上或周末），只要当前没有正在运行的作业，Runner 就会从池中移除并被关闭。

现在，组或项目也有可能搭建自己的自动扩缩容 Runner，但这并不常见，因为你很快就会发现，设置过程相当复杂。通常情况下，他们会搭建一个全天候（24/7）运行的独立 Runner 集群，因为这是自行管理 Runner 最简单的方法。我要说明的是，我曾帮助团队搭建过他们自己的自动扩缩容 Runner，但这并非我推崇的做法，因为它仍然需要我投入大量时间进行管理。

另一方面，我拒绝管理共享 Runner 集群，只管理自动扩缩容的共享 Runner。原因在于，这会导致 GitLab 服务管理员陷入无尽的麻烦。一旦你为一个组做了特殊的 Runner 设置，其他组也会纷纷效仿。随着时间的推移，跟踪所有这些配置并在需要时进行升级会变得异常困难。如果某个团队有特殊需求，他们可以使用组级和/或项目级 Runner 来管理自己的 Runner 设置。因此，当我提到共享 Runner 时，我实际上指的是自动扩缩容的共享 Runner。

说了这么多，我们来看看如何在 AWS 中设置自动扩缩容共享 Runner。

## 在 AWS 中设置自动扩缩容共享 Runner

自动扩缩容 Runner 的第一个秘诀是，它们使用了一个现已过时的 Docker 工具——`docker-machine`。^(¹⁷⁷) 这个工具运行在一个被称为 Runner 管理器的控制服务器上，当收到请求时，它会启动一个服务器（在 AWS 中即 EC2 服务器），在该服务器上安装 Docker Engine，并管理该服务器上的 Docker 容器；控制服务器本身从不直接运行作业。`docker-machine` 本身并不管理服务器的自动扩缩容；这是 GitLab 软件的工作。GitLab Runner 软件与 `docker-machine` 协同工作，共同管理服务器的扩缩容以及在其上运行 Docker 作业。

### AWS 前期准备

与设置 GitLab 服务本身类似，在创建 Runner 管理器服务器之前，我们需要在 AWS 中完成一些前期准备工作。

#### 为启动的 Runner 创建安全组

首先，我们需要为 Runner 管理器将要启动的那些 Runner 创建一个安全组。图 16-1 显示了我创建的 `gitlab-runner-sec-group` 的入站规则。我仿照 `gitlab-gitaly-sec-group` 创建了它，但将其中的 Gitaly 端口 8075 替换为了端口 2367。该安全组允许来自 VPC 内部以及堡垒主机的端口 22 的访问，以便在需要时对已扩缩容的 Runner 进行调试。

![一张 AWS 窗口截图。左侧是仪表板。右侧顶部是安全组下的表格。底部是入站规则下的另一个表格。顶部表格中高亮的第一行条目指向底部表格的行条目。](img/621646_1_En_16_Fig1_HTML.jpg)

**图 16-1** `gitlab-runner-sec-group` 的入站规则

#### 为 Runner 管理器创建 IAM 策略

对于 Runner 管理器，我创建了如图 16-2 所示的 IAM 策略 `gl-kms-policy`。这将允许 Runner 管理器使用我们专门为 S3 存储桶创建的 KMS 密钥。请注意，我将该策略限定为账户内的所有密钥；你可能需要一个更严格的策略来指定特定的 KMS 密钥。

![一张 AWS 窗口截图。左侧面板的仪表板有多个选项。右侧是策略详情部分，其中“权限”选项卡被高亮。选项卡下方是一段带有高亮代码段的代码片段。](img/621646_1_En_16_Fig2_HTML.jpg)

**图 16-2** Runner 管理器 `gl-kms-policy` IAM 策略

同时，我还为 Runner 管理器创建了如图 16-3 所示的 `gl-iam-policy`。在 GitLab Runner 文档中你不会看到这个策略，因为他们在 Runner 配置中使用了显式的 AWS 访问密钥。这并非好主意，因为这些密钥往往拥有完全的管理权限。更好的方法是使用 IAM 角色进行授权。然而，这需要特殊的 `iam:PassRole` 权限，该权限允许 Runner 管理器实例将该角色传递给 Runner 实例。请注意，我将此策略限定为账户中所有以“GitLab”开头的角色。为了更高的安全性，你可能需要将策略限定为特定的角色。

![一张 AWS 窗口截图。左侧的仪表板中，“策略”选项被高亮。右侧是策略详情部分，其中“权限”选项卡被高亮。选项卡下方是一段带有高亮代码段的代码片段。](img/621646_1_En_16_Fig3_HTML.jpg)

**图 16-3** Runner 管理器 `gl-iam-policy` IAM 策略



## 更新 S3 策略

关于策略还有一点：根据 `docker-machine` 的 S3 需求文档，我修改了现有的 `gl-s3-policy`，加入了 `GetObjectVersion` 权限。此更改如图 16-4 所示。请注意，此更改将应用于现有 S3 存储桶，但不会对它们生效。我认为使用单一的 S3 策略比创建一个仅有一项权限差异的新策略更好。

![](img/621646_1_En_16_Fig4_HTML.jpg)

AWS 窗口截图，策略编辑器部分包含一个代码片段。代码的第 9 行已高亮显示。右侧面板中“编辑语句”下方有多个选项。

**图 16-4** 为 Runner 管理器更新 `gl-s3-policy`

## 为 Runner 管理器创建 IAM 角色

在创建了 `gl-kms-policy` 和 `gl-iam-policy` 并更新了 `gl-s3-policy` 之后，我们现在可以为 Runner 管理器创建一个特定的角色。这个新角色 `GitLabRunnerManagerRole` 如图 16-5 所示。该角色使用了四个策略：`gl-iam-policy`、`gl-kms-policy`、`gl-s3-policy` 和 `AmazonEC2FullAccess`^(¹⁷⁸)。采用这些策略的原因是为了让 Runner 管理器能够启动和停止 EC2 实例，并管理 S3 中的 Runner 缓存。

![](img/621646_1_En_16_Fig5_HTML.jpg)

AWS 窗口截图。左侧仪表板中“角色”选项已高亮。右侧“摘要”部分中“权限”选项卡已高亮，其下方表格包含 4 列：策略名称、类型和描述。

**图 16-5** 分配给 `GitLabRunnerManagerRole` 的策略

## 设置 S3 缓存存储桶

我们还需要设置 S3 缓存存储桶。它用于在作业运行之间保留缓存文件。由于作业可能在不同的 Runner 服务器上运行，因此需要一个共享位置来存放作业缓存。这可以通过 NFS 实现，但既然我们使用的是 AWS，更推荐使用 S3 存储桶。图 16-6 显示了基于上传存储桶创建的新缓存存储桶 `jpgitlab-poc-cache`。

![](img/621646_1_En_16_Fig6_HTML.jpg)

AWS 窗口截图。左侧仪表板中“存储桶”选项已高亮。右侧“存储桶”部分的表格包含 4 列：名称、AWS 区域、访问权限和创建日期。第二行条目已高亮。

**图 16-6** 为 Runner 作业缓存创建 S3 存储桶

## 创建专用于 Runner 的 SSH 密钥对

在启动 Runner 管理器服务器之前，还有最后一件事。由于 Runner 管理器将通过 SSH 与启动的 Runner 服务器通信，我们需要为此目的创建一个 SSH 密钥对。我们不想使用用于连接 GitLab 服务器的任何其他密钥，因为我们需要以明文形式将私钥和公钥都存储在 Runner 管理器上。为此，我使用 `openssh` 为 Runner 生成了密钥对^(¹⁷⁹)，命令如下：`ssh-keygen -t ed25519 -f ~/.ssh/runner`。在 Linux 系统中，这会在我的 home 目录下的 `.ssh` 文件夹中生成名为 `runner` 的私钥和名为 `runner.pub` 的公钥。使用 `runner.pub` 的内容，我成功地将该密钥对导入到 AWS 中，如图 16-7 所示。由于我计划使用 SSH 调试启动的 Runner 服务器，我还使用 `PuttyGen` 创建了一个对应的 `runner.ppk` 文件。

![](img/621646_1_En_16_Fig7_HTML.jpg)

AWS 窗口截图。左侧仪表板中“网络与安全”下的“密钥对”选项已高亮。右侧“导入密钥对”部分包含名称、密钥对文件和一个文本框。“名称”部分下填写的“runner”已高亮。

**图 16-7** 导入要由已启动 Runner 使用的密钥对

### 创建 Runner 管理器服务器

我们现在已准备好创建 Runner 管理器服务器。作为管理员，您此刻应该已有足够的经验来启动 EC2 服务器，因此我将省略逐步说明。由于 Runner 管理器只是一个作业协调器，我们只需要启动一个相对较小的 EC2 实例；在我的案例中，我使用了带有 Ubuntu 22.04 AMI 的 `t3.large` 实例类型。我将服务器放置在 `us-east-1b` 可用区内的私有子网中。磁盘大小方面，我使用了稍大的 10GB。如图 16-8 所示，我添加了安全组 `gitlab-loadbalancer-sec-group`，并将 IAM 角色设置为 `GitLabManagerRunnerRole`。对于密钥对，我使用了与其他 GitLab 服务器相同的密钥对 `jpgitlab`。

![](img/621646_1_En_16_Fig8_HTML.jpg)

AWS 窗口截图。左侧仪表板中“实例”选项已高亮。右侧“实例”部分的表格有 8 个可见列。一行条目已高亮。底部“安全”选项卡已高亮，显示了安全详细信息和组。

**图 16-8** 创建 Runner 管理器实例

### 在 Runner 管理器上安装 GitLab Runner 软件

一旦服务器正确启动并运行，请通过 `ssh` 登录并按照 [`https://docs.gitlab.com/runner/install/linux-repository.html#installing-gitlab-runner`](https://docs.gitlab.com/runner/install/linux-repository.html#installing-gitlab-runner) 的说明安装 `gitlab-runner` 软件。这包括下载并运行一个准备 Linux 软件包存储库的脚本。在 Ubuntu 上执行此操作的结果如图 16-9 所示。确保 Runner 版本与 GitLab 版本兼容非常重要。对于 Ubuntu，这需要运行图中所示的 `apt-cache madison gitlab-runner` 命令。由于我目前运行的 GitLab 版本是 16.1.2，我需要找到 16.1.x 系列中的最新 Runner 版本^(¹⁸⁰)，在本例中是 16.1.1。

![](img/621646_1_En_16_Fig9_HTML.jpg)

命令行界面截图，显示 `gitlab-runner` 软件包存储库的安装过程。命令和输出表明设置成功。两条命令已高亮。

**图 16-9** 在 Runner 管理器上安装 `gitlab-runner` 软件包存储库

一旦我们知道了 GitLab Runner 软件的正确版本，就可以安装该指定版本。图 16-10 显示了在 Ubuntu 上安装 16.1.1 版本 Runner 软件包的结果。请注意，安装过程中会返回大量消息。由于这是首次安装该软件包，会有消息提示 Docker 尚未安装，并且没有现有版本的软件。这是正常的。当将来更新 GitLab Runner 软件时，这些消息将会改变。

![](img/621646_1_En_16_Fig10_HTML.jpg)

命令行界面截图，显示 `gitlab-runner` 软件包存储库的安装过程。一条高亮命令为 `sudo apt-get install gitlab-runner=16.1.1`。

**图 16-10** 在 Runner 管理器上安装 `gitlab-runner` 软件


好的，遵照您的指示，以下是翻译后的中文文本：


#### 在 Runner Manager 上安装 Docker Engine

说到 Docker，我们需要在 runner manager 上安装 Docker Engine。请注意，在 runner manager 上安装 Docker Engine 仅仅是为了运行 `docker-machine`，而不是为了运行用于 GitLab 任务的 Docker 容器。由 `docker-machine` 启动的服务器将自行安装 Docker Engine 软件；正是这个 Docker 软件将负责在 Docker 容器中运行 GitLab 任务。由于 Docker Engine 的安装因操作系统而异，且涉及相当多的步骤，我将直接引导您访问描述如何安装它的页面：[`https://docs.docker.com/engine/install/#server`](https://docs.docker.com/engine/install/#server)。安装完成后，您可以通过运行 `sudo docker run hello-world` 来测试您的安装。如果一切顺利，您应该会看到图 16-11 中高亮显示的消息。

![](img/621646_1_En_16_Fig11_HTML.jpg)

一张命令行的屏幕截图，显示了 Docker Engine 的安装过程。其中一条高亮显示的命令是 `sudo docker run hello-world`。一条高亮显示的消息是：hello from Docker。这条消息表明您的安装似乎工作正常。

图 16-11：在 runner manager 上测试 Docker Engine 安装

#### 在 Runner Manager 上安装 docker-machine 包

需要在 runner manager 服务器上安装的最后一个包是 `docker-machine`。如前所述，GitLab 现在维护着 `docker-machine` 项目的一个分支；您需要安装 GitLab 提供的 `docker-machine` 软件的最新版本。您可以在此处找到该 GitLab 项目：[`https://gitlab.com/gitlab-org/ci-cd/docker-machine`](https://gitlab.com/gitlab-org/ci-cd/docker-machine)。在该项目的 README 部分，您会找到一个关于“安装和文档”的链接。在撰写本文时，最新版本是 `v0.16.2-gitlab.11`^(¹⁸¹)。图 16-12 显示了用于安装此版本的命令及其结果。请注意，使用了 `sudo`^(¹⁸²) 来复制和更改 `docker-machine` 的执行权限。

![](img/621646_1_En_16_Fig12_HTML.jpg)

一张命令行的屏幕截图，显示了下载 Docker Machine 的命令。其中提到了平均下载和上传速度、时间及日期等详细信息。

图 16-12：在 runner manager 上安装 `docker-machine` 包

### 使用 docker-machine 启动一个测试 Runner

现在，我们可以将注意力转向配置 `gitlab-runner`。当 `gitlab-runner` 包被安装时，它会创建目录 `/etc/gitlab-runner`，该目录归属于 root 用户，并且仅 root 用户可访问。这样做的目的是为了保持配置文件中的秘密（secrets）的私密性；我们稍后也会在此存储 SSH 密钥。在登录到 runner manager 服务器后，通过运行 `sudo su` 成为超级用户，然后 `cd` 到 `/etc/gitlab-runner` 目录。在此，通过复制并粘贴您之前创建的本地 SSH 密钥文件的内容，来创建 runner 私钥文件和 `runner.pub` 公钥文件。确保 runner 私钥文件仅对 root 用户可读（`chmod 0600 runner`）。图 16-13 显示了创建 SSH 密钥文件后该目录的外观。

![](img/621646_1_En_16_Fig13_HTML.jpg)

一张命令行的屏幕截图，其中包含一些高亮显示的命令。

图 16-13：在 runner manager 上准备 runner SSH 密钥文件

您会在 `/etc/gitlab-runner` 目录中看到一个生成的 `config.toml` 文件。这是 `gitlab-runner` 的配置文件。默认情况下，它不执行任何操作。我们稍后会更新它，但在那之前，现在是一个测试 `docker-machine` 以确保它能正常启动和关闭服务器的好时机。之所以将此项测试与 GitLab runner 配置分开进行，是为了帮助隔离 runner 配置中的任何问题；如果我们无法让 `docker-machine` 创建和销毁 EC2 服务器，那么 `gitlab-runner` 也做不到。

#### 创建并运行 docker-machine 的测试脚本

由于在调试 GitLab runner 问题时，测试 `docker-machine` 是我经常做的事情，所以我会在 `/etc/gitlab-runner` 目录中添加一个名为 `testme.sh` 的 shell 脚本来运行 `docker-machine create` 命令。该文件的内容如下所示。您可以随意复制这些内容到您自己的脚本文件中，但请务必将 `REPLACEME` 替换为您 AWS 环境的详细信息。请注意，您需要是 root 用户（通过 `sudo su`）才能创建此文件。同时，确保 `testme.sh` 是可执行的（`chmod +x testme.sh`）。

```bash
#!/bin/bash
docker-machine create -d amazonec2 \
--amazonec2-iam-instance-profile GitLabRunnerManagerRole \
--amazonec2-region us-east-1 \
--amazonec2-vpc-id vpc-REPLACEME \
--amazonec2-subnet-id subnet-REPLACEME \
--amazonec2-zone b \
--amazonec2-private-address-only \
--amazonec2-security-group gitlab-runner-sec-group \
--amazonec2-instance-type "t2.micro" \
--amazonec2-keypair-name runner \
--amazonec2-ssh-keypath /etc/gitlab-runner/runner \
--amazonec2-tags "runner-manager-name,gitlab-aws-autoscaler,gitlab,true,gitlab-runner-autoscale,true" \
runner-test
```

这里需要特别注意的一点是，`docker-machine` 只能在特定的可用区内创建服务器。在上述脚本中，它在 `us-east-1` 区域的 `b` 区创建服务器。您的 `subnet-id` 需要引用与您 GitLab 私有 VPC 内该区域关联的私有子网。如果您需要管理另一个区域中的 GitLab runner，则需要为该区域创建另一个 runner manager 服务器；这个 runner manager 通常与其将要启动的 runner 服务器位于同一个区域。由于 region、`vpc-id`、`subnet-id` 和 zone 选项之间存在依赖关系，使用 `testme.sh` 脚本有助于确保它们都能协同工作。

图 16-14 显示了以 root 用户身份运行 `testme.sh` 脚本的结果。如果一切顺利，当 `docker-machine create` 完成时，您将看到 “Docker is up and running!” 消息。在此过程中，您将看到它设置 `runner-test` 服务器所采取的各个步骤。您可能会注意到，在运行此脚本时，其中一个耗时较长的步骤是安装 Docker。如果您想优化这一点，可以创建自己的预装了 Docker 的 AMI；此处我不打算深入讲解，但至此，您应该能够自行解决这个问题。

![](img/621646_1_En_16_Fig14_HTML.jpg)

一张命令行的屏幕截图，高亮显示的输出包括系统检查和更新、检测操作系统、安装 Docker 以及检查与 Docker 的连接。

图 16-14：运行 `testme.sh` 脚本的示例结果



### 调试 `testme.sh` 脚本的失败问题

如果 `testme.sh` 脚本执行失败，通常意味着某些配置没有正确对齐。在这种情况下，您需要仔细检查 `docker-machine create` 的选项以及角色和策略。不过，有时 `docker-machine create` 选项成功创建了 EC2 实例，但未能对其进行初始化。图 16-15 展示了其中一个示例。在此例中，EC2 实例已创建并建立了 SSH 连接；然而，在运行 `sudo apt-get update` 时发生了故障。`apt-get update` 命令有时确实会不太稳定。这并非 `docker-machine` 的过错，尽管它或许可以更好地检测这种情况。如果这对您来说成了一个难题，我建议您创建一个已预装 Docker 的 AMI，这样 `docker-machine` 命令就不会再尝试安装它。

![](img/621646_1_En_16_Fig15_HTML.jpg)

一张命令行界面的截图，其中高亮显示了创建机器错误下的命令和错误，以及名称、活动状态、驱动程序、状态、URL、Swarm、Docker 和错误等详细信息。

**图 16-15**  
`testme.sh` 错误示例

### 验证测试 Runner 服务器正在运行

当 `testme.sh` 脚本成功完成后，您将能在 EC2 实例列表中看到新的 runner，如图 16-16 所示。如您所见，新实例的名称为 `runner-test`，这正是 `testme.sh` 脚本中传递的名称。图中还显示了脚本中定义的标签；如果您好奇的话，这些标签并没有什么特别之处。这只是为了说明如何使用 `docker-machine create` 命令创建标签。如果您担心 `t2.micro` 类型的问题，它用于调试是完全可以的，因为 `runner-test` 服务器不会用于运行任何 GitLab 作业。

![](img/621646_1_En_16_Fig16_HTML.jpg)

一张 AWS 窗口的截图。左侧，仪表板上有一个高亮选项“实例”。右侧，实例部分有一个包含 8 列可见列的表格。某一行条目被高亮。底部，一个高亮的“标签”选项卡下有一个包含“键”和“值”两列的高亮表格。

**图 16-16**  
显示 `runner-test` 实例的 EC2 实例列表

### 使用 `docker-machine` 终止测试 Runner 服务器

此时，您可能会想通过 AWS 控制台停止或终止 `runner-test` 实例。重要的是要认识到，`docker-machine` 正在管理此服务器；停止或终止 `runner-test` 服务器会干扰 `docker-machine` 的正常运行。因此，趁现在，让我们来看看其他一些有用的 `docker-machine` 命令。

最有用的 `docker-machine` 命令是 `ls`。它列出了此 runner 管理器上由 `docker-machine` 管理的所有 runner 服务器。图 16-17 展示了运行 `docker-machine ls` 的示例。在此示例中，您可以看到 `runner-test` 服务器正在运行。它还显示了已安装的 Docker 版本以及 Docker URL。当其他服务器正在创建时，您也能看到它们的状态。如果创建失败，这些信息也会在此列出。

![](img/621646_1_En_16_Fig17_HTML.jpg)

一张命令行界面的截图，其中高亮显示了名称、活动状态、驱动程序、状态、URL、Swarm、Docker 和错误等详细信息。

**图 16-17**  
通过 `docker-machine ls` 命令列出 runner

另一个有用的命令是 `rm`。它可以移除由 `docker-machine` 管理的 runner 服务器。图 16-18 展示了运行 `docker-machine rm runner-test` 的结果。请注意，当您运行此命令时，会收到一条通知，提醒您继续执行此命令将终止 EC2 runner 实例（如果存在）。即使 `docker-machine create` 命令未能成功创建 EC2 实例，您也需要运行此命令。

![](img/621646_1_En_16_Fig18_HTML.jpg)

一张命令行界面的截图，其中高亮显示了命令 `docker-machine rm runner-test`，并高亮了一个问题询问：“您确定吗？”

**图 16-18**  
通过 `docker-machine rm` 命令移除 runner

您应该知道，同一名称只能有一个 runner 服务器。因此，如果您运行两次 `testme.sh` 脚本，第二次运行将会失败，因为 `docker-machine` 已经有一个名为 `runner-test` 的服务器。您必须在使用 `docker-machine rm` 将其移除后才能再次运行脚本。还需切记，当 `gitlab-runner` 代表自身使用 `docker-machine` 创建 runner 时，您不应使用 `docker-machine rm` 命令删除该服务器，因为这会干扰在该服务器上运行的任何 GitLab 作业。但是，有时由 `gitlab-runner` 管理的 `docker-machine` 可能会失败；在这些情况下，您将需要使用 `docker-machine rm` 命令删除那些“孤立”的服务器。

### 通过 SSH 登录 Runner 服务器

在切换到配置 `gitlab-runner` 之前，我们先花点时间看看如何通过 SSH 登录到已启动的 runner 实例。首先，如果您使用 Pageant 管理 SSH-agent 密钥，请确保将 `runner.ppk` 密钥添加到 Pageant 中，如图 16-19 所示。您可能需要停止 Pageant 并重新启动以加载该密钥，或手动添加密钥。

![](img/621646_1_En_16_Fig19_HTML.jpg)

一个标题为“Pageant 属性”的对话框，其中高亮显示了“快捷方式”选项卡，包含目标类型、位置、目标、起始位置、快捷键、运行方式和备注等详细信息。底部有三个按钮：“确定”、“取消”和“应用”。

**图 16-19**  
将 `runner.ppk` 密钥添加到 Putty 的 Pageant 启动配置中

设置好新的 SSH-agent 密钥后，重新登录到其中一个堡垒机服务器，以使这些密钥生效。现在，如果您终止了 `runner-test`，请再次运行 `testme.sh` 以启动一个新服务器，然后记下新的 IP 地址。为了通过 SSH 登录到已启动的服务器，您需要退出到堡垒机服务器；您无法从 runner 管理器服务器直接通过 SSH（至少不能使用 SSH-agent）连接到已启动的 runner 实例。从堡垒机服务器，您可以 SSH 登录到 `runner-test` 实例，如图 16-20 所示。在此示例中，`10.0.0.152` 是我的 runner 管理器服务器，`10.0.0.29` 是我的堡垒机服务器。此示例中已启动的 runner 实例是 `10.0.0.150`。登录到 `runner-test` 实例后，请注意 Linux 提示符使用 `runner-test` 而非 IP 地址；这是我判断自己位于 `runner-test` 实例上的方法之一。运行 `sudo docker info` 可以确认 runner 实例上安装的 Docker 版本与 `docker-machine ls` 命令返回的版本一致。

![](img/621646_1_En_16_Fig20_HTML.jpg)

一张命令行界面的截图，其中高亮显示了以下详细信息：`TCP://10.0.0.150:2376`、`v24.0.5`、`SSH ubuntu@10.0.0.150`、`ubuntu@runner-test` 和 `24.0.5`。

**图 16-20**  
使用 SSH 从堡垒机服务器登录到已启动的 runner 实例

### 从管理 GUI 创建实例 Runner 条目

解决了 `docker-machine` 的问题后，我们现在可以开始查看 `gitlab-runner` 的配置。由于 `gitlab-runner` 是一个独立于 GitLab 服务的服务，我们需要一种方法来向 GitLab 注册 `gitlab-runner` 服务，以确保其有权代表 GitLab 运行作业。从 `gitlab-runner` 的 15.0 版本开始，注册过程的启动方式发生了变化。我在管理时代使用的流程现已弃用，因此我将在此重点介绍新流程。我必须说，这相对于早期版本 `gitlab-runner` 的注册方式是一个改进。



### 注册 Runner 管理器

注册过程从 GitLab 管理界面开始。图 16-21 展示了如何设置共享运行器，也称为实例运行器。从“管理区域”菜单中，选择 CI/CD 子菜单下的“Runners”。在这里，您将看到当前可用的运行器列表；在本示例中，尚未设置任何运行器。选择“新实例运行器”按钮即可开始注册过程。请注意，我们并非在此处实际创建运行器，而只是为其创建一个条目。

![Firefox 窗口截图，仪表盘突出显示了管理区域下的 CI/CD 和运行器，屏幕显示一条消息：开始使用运行器。](img/621646_1_En_16_Fig21_HTML.jpg)

**图 16-21** 初始共享运行器管理页面

图 16-22 展示了“新实例运行器”表单的顶部。在此处，我们选择用于实际运行器的操作系统类型或 Docker 容器服务。由于我们正通过 EC2 实施自动缩放运行器服务，因此我们选择 Linux 操作系统作为平台。

![窗口截图，标题为“新实例运行器”，提供 3 个操作系统选项和 2 个容器选项。操作系统下的 Linux 选项被高亮显示。](img/621646_1_En_16_Fig22_HTML.jpg)

**图 16-22** 为启动的运行器选择操作系统

### 设置 GitLab Runner 标签

“新实例运行器”表单的进一步下方是标签部分，如图 16-23 所示。需要注意的是，这些不是 AWS 标签，而是 CI/CD 脚本中的 GitLab 任务标签，用于过滤允许执行任务的运行器。在此示例中，我添加了两个标签 `shared` 和 `us-east-1b`；您可以根据开发环境使用任何有意义的标签。我还选择了“运行未标记的任务”选项，允许这些运行器执行任何未标记的 GitLab 任务；这是共享实例运行器的常见选项。

![窗口截图，包含“标签”和“详细信息（可选）”部分。标签下的一个字段被高亮显示。“运行未标记的任务”选项被高亮显示。“详细信息”下的一个部分被高亮显示，内容如下：us-east-1b 上的共享自动缩放运行器。](img/621646_1_En_16_Fig23_HTML.jpg)

**图 16-23** 运行器标签和运行器描述的设置

### 防止 Runner 管理器接受任务

表单上的下一项是一些额外的运行器配置选项，如图 16-24 所示。由于我们使用的是运行器管理器，我选择了“已暂停”选项，这样当我们从运行器管理器服务器注册该运行器时，任务就不会被分配给它。这样做是因为自动缩放运行器的运行器配置很复杂。我们稍后会看到这点。配置完成后，我们可以返回管理界面并取消暂停该运行器，以便它可以开始接受新的任务请求。我取消了“受保护”选项的勾选，并未指定最大任务超时时间。

![窗口截图，包含“配置（可选）”下的选项和部分。“已暂停”选项被勾选。底部的“创建运行器”按钮被高亮显示。](img/621646_1_En_16_Fig24_HTML.jpg)

**图 16-24** 额外的运行器配置选项

### 检索 Runner 身份验证令牌

选择“创建运行器”将显示“运行器已创建”页面，如图 16-25 所示。此页面提供了一组需要在运行器服务器端执行的步骤。其中重要的信息是步骤一中提供的运行器身份验证令牌；它以 `glrt-` 前缀开头，用于让 `gitlab-runner` 软件知道这是新注册过程的一部分。请务必复制此令牌（包括 `glrt-` 前缀），因为一旦离开此网页，您将无法再访问它。您可以忽略此处提供的步骤，因为它们对于自动缩放运行器来说略有不同。

![截图顶部有一条消息：运行器已创建。下方是“在 us-east-1b 运行器上注册共享自动缩放运行器”下的步骤一区域。](img/621646_1_En_16_Fig25_HTML.jpg)

**图 16-25** 包含已生成运行器身份验证令牌的说明

### 从管理界面查看实例运行器条目

在配置运行器管理器服务器上的 `gitlab-runner` 之前，让我们先查看一下刚才填写的表单所创建的运行器条目。图 16-26 显示了我们的实例运行器的条目。请注意，它被标记为实例运行器，而不是组或项目运行器。另外，请注意运行器描述下方的 GitLab 标签与我们填写在表单中的内容一致。顺便提一下，如果您想更改这些标签，可以通过在 UI 中编辑运行器来实现。我们还可以通过“状态”列下方的标签看到运行器处于“已暂停”状态。一旦在运行器管理器上完成配置，我们可以选择右侧的播放按钮来取消暂停它。

![截图高亮显示了名为“全部”和“实例”的标签页。屏幕显示一个表格，列标题为“状态”、“运行器”和“所有者”。状态下的“已暂停”选项以及运行器下的“实例”、“共享”和“us-east-1b”按钮被高亮显示。](img/621646_1_En_16_Fig26_HTML.jpg)

**图 16-26** 系统范围实例运行器的列表

### 在 Runner 管理器上创建 `register-me` 脚本

在 UI 端创建了运行器条目后，我们现在切换到运行器管理器服务器。与我创建 `testme.sh` 脚本类似，我在 `/etc/gitlab-runner` 下创建了一个 `register-me.sh` 脚本以简化操作。以下是该脚本的副本（已隐去机密信息）。请注意，该脚本所有者是 root 用户，并已被标记为可执行文件（`chmod 0755`）。如果您使用此脚本，请确保相应地更改 URL 和名称，并复制您的运行器身份验证令牌：

```
#!/bin/bash
## register-config.toml 文件包含由 gitlab-runner register.register-me.sh 生成的初始 config.toml 设置
## 如果该文件不存在，则 gitlab-runner 将向 GitLab 服务器注册并创建 register-config.toml 文件。
## 如果该文件存在，则此脚本会跳过注册过程。
## 无论哪种情况，该脚本都会返回所有包含 token 一词的设置。
#
if [ ! -f /etc/gitlab-runner/register-config.toml ]; then
gitlab-runner register \
--non-interactive \
--config /etc/gitlab-runner/register-config.toml \
--url "https://poc.jpgitlab.com" \
--token "glrt-REDACTED" \
--executor "docker+machine" \
--docker-image alpine:latest \
--name "aws-autoscaler-1b" \
&> /etc/gitlab-runner/register-me.log
fi
grep "token" /etc/gitlab-runner/register-config.toml
```



### 运行 `register-me` 脚本的结果

图 16-27 展示了在我的 Runner 管理器服务器上运行 `register-me.sh` 脚本的结果。运行该脚本会创建两个文件：`register-config.toml` 和 `register-me.log`。日志文件仅显示 `gitlab-runner register` 命令生成的输出，对于调试问题非常有用。`register-config.toml` 文件是由 `register` 命令生成的配置文件；原始的 `config.toml` 文件保持不变。`register-me.sh` 脚本创建 `register-config.toml` 文件而不是替换 `config.toml` 文件的原因是，生成的 toml 文件不适用于我们的自动扩展配置。相反，我们将使用从 `register-config.toml` 文件中提取的信息显式创建 `config.toml` 文件。

![](img/621646_1_En_16_Fig27_HTML.jpg)

一张命令行界面的截图高亮了以下细节：`./register-me.sh`、`register-config.toml`、`register-me.log` 和 `register-me.sh`。

图 16-27
在 Runner 管理器上运行 `register-me.sh` 脚本的结果

### 创建 `config.toml` 文件

在 Runner 管理器上的最后一步是设置 `config.toml` 文件。使用自动扩展功能时，这会变得有点复杂，因此我们将依次介绍各个部分。下面是我经过脱敏处理的 `config.toml` 文件副本：

```toml
#
## 实用链接：
#
## https://docs.gitlab.com/runner/configuration/advanced-configuration.html
## https://docs.gitlab.com/runner/configuration/runner_autoscale_aws/
## https://docs.gitlab.com/runner/executors/docker_machine.html
## https://docs.docker.com/machine/drivers/aws/
#
concurrent = 3
check_interval = 0
#log_level = "debug"
[[runners]]
name = "runner-manager-1b"
url = "https://poc.jpgitlab.com"
clone_url = "https://poc.jpgitlab.com"
token = "glrt-REDACTED"
token_obtained_at = 2023-08-18T17:08:05Z
token_expires_at = 0001-01-01T00:00:00Z
executor = "docker+machine"
limit = 3
output_limit = 204800
environment = ["DOCKER_TLS_CERTDIR="]
[runners.docker]
image = "alpine:latest"
tls_verify = false
privileged = true
disable_cache = true
shm_size = 0
volumes = ["/cache"]
[runners.cache]
Type = "s3"
Shared = true
[runners.cache.s3]
ServerAddress = "s3.amazonaws.com"
BucketName = "jpgitlab-poc-cache"
BucketLocation = "us-east-1"
ServerSideEncryption = "KMS"
ServerSideEncryptionKeyID = "alias/gitlab-s3-key"
[runners.machine]
IdleCount = 1
IdleTime = 1800
MaxBuilds = 50
MachineDriver = "amazonec2"
MachineName = "jpgitlab-poc-1b-%s"
MachineOptions = [
"engine-label=my-name=jpgitlab-poc-1b",
"amazonec2-region=us-east-1",
"amazonec2-vpc-id=vpc-REPLACEME",
"amazonec2-subnet-id=subnet-REPLACEME",
"amazonec2-zone=b",
"amazonec2-private-address-only=true",
"amazonec2-tags=runner-manager-name,runner-manager-1b,gitlab,true,gitlab-runner-autoscale,true",
"amazonec2-security-group=gitlab-runner-sec-group",
"amazonec2-iam-instance-profile=GitLabRunnerManagerRole",
"amazonec2-instance-type=m6a.large",
"amazonec2-keypair-name=runner",
"amazonec2-ssh-keypath=/etc/gitlab-runner/runner",
"amazonec2-root-size=50",
]
[[runners.machine.autoscaling]]
Periods = ["* * 9-17 * * mon-fri *"]
IdleCount = 1
IdleTime = 1800
Timezone = "America/Chicago"
[[runners.machine.autoscaling]]
Periods = ["* * * * * sat,sun *"]
IdleCount = 0
IdleTime = 1200
Timezone = "America/Chicago"
```

#### `config.toml` 文件概览

查看 `config.toml` 文件的内容，您的第一印象是它像一个 `INI` 配置文件。实际上，`TOML`（代表“Tom 的显而易见的最小语言”）是作为 `INI` 的替代品而编写的。它被用作配置的格式（因此得名 `config.toml`）。该格式有一些微妙之处，例如用单括号括起来的项目（如 `[runners.docker]`）和用双括号括起来的项目（如 `[[runners]]`）之间的区别。前者表示一个字典的开始，后者表示与数组相关的项目。^(¹⁸⁴) 好消息是，您不必手动创建它；您可以直接复制并编辑文件内容。

#### 全局选项部分

作为管理员，我喜欢在文件顶部放置实用链接，以便维护人员可以找到关于内容的关联信息。^(¹⁸⁵) 这些信息以井号（`#`）字符作为注释输入。第一组行表示适用于文件内所有其他内容的全局选项。`concurrent` 选项决定了此 Runner 管理器可以同时管理的最大作业数。在这里，我将其值设置为三，因为这是一个 POC 环境，我预计不会有大量作业运行。请记住，对于自动扩缩容 Runner，一个作业相当于一台启动的 Runner 服务器，因此该值也决定了可能启动的 Runner 服务器数量。`check_interval` 选项决定了检查新作业的时间间隔（以秒为单位）；这里的值为零表示应使用默认的三秒时间间隔。我注释掉了调试用的 `log_level` 选项，因为它会在 `/var/log/syslog` 中生成大量数据；我把它留在这里，以防事情不能正常工作而我们需要进行一些调试。

#### Runners 部分

全局选项部分之后是 `runners` 部分。双括号表示这是一个数组。换句话说，我们可以有多个拥有各自配置的 `runners` 部分。在这里，我们只为位于 `us-east-1b` 可用区的 Runner 服务器定义了一个这样的配置。如果需要，我们可以添加额外的部分来控制位于不同可用区或使用不同实例类型的 Runner。

在 `runners` 部分中，`name` 选项只是一个不参与实际使用的描述。^(¹⁸⁶) 在 `name` 选项之后是 `url` 和 `clone_url` 选项，两者都设置为独立的 GitLab 服务器。根据我的经验，将两个选项设置为相同的 URL 可以减少启动的 Runner 服务器出现问题。`token`、`token_obtained_at` 和 `token_expired_at` 选项与从 `register-config.toml` 文件中检索到的选项相同。在过去，令牌是一个与 `gitlab-runner register` 命令生成的 Runner 身份验证令牌不同的值；随着最新的更改，令牌与 Runner 身份验证令牌相同。

这里最重要的选项是 `executor` 选项。将其设置为 `"docker+machine"` 会告诉 `gitlab-runner` 使用 `docker-machine` 来启动实际的 Runner。`limit` 选项类似于全局的 `concurrent` 选项，它设置了可以为此 Runner 配置运行的最大作业数。由于我们只有一个 `runners` 部分，`limit` 值应与全局并发值匹配。`output_limit` 选项控制作业日志的最大大小。依我愚见，默认值设置得相当低（为 4Mb），所以我在这里将其设置为大约 200Mb。

使用 `environment` 选项，我们可以在启动的 Runner 服务器中设置系统变量。在这里，我将 `DOCKER_TLS_CERTDIR` 系统变量设置为空（即未设置）。我这样做是为了在 Runner 管理器连接到 Runner 服务器上的 Docker 守护进程时禁用 TLS 检查。对此的解释可以在这里找到：[`https://about.gitlab.com/blog/2019/07/31/docker-in-docker-with-docker-19-dot-03/`](https://about.gitlab.com/blog/2019/07/31/docker-in-docker-with-docker-19-dot-03/)。简而言之，采取这种变通方法是为了让用户能够运行需要 Docker-in-Docker（即 dind）的作业。



## Runner 部分的子章节

在 Runner 部分之下包含三个子章节：`runners.docker`、`runners.cache` 和 `runners.machine`。从宏观角度来看，`runners.docker` 子章节包含特定于 Docker 的配置选项；`runners.cache` 子章节包含特定于 Runner 缓存环境的选项；`runners.machine` 子章节则包含 `docker-machine` 的选项。我们将逐一审视每个子章节。

### `runners.docker` 子章节

在 `runners.docker` 子章节中，我们将默认 Docker 镜像设置为 `alpine` 的最新版本；这仅在 CI/CD 作业配置中未指定镜像时生效。我们通过将 `tls_verify` 选项设置为 `false` 来禁用 TLS。为了对作业启用 `dind` 服务，我们将 `privileged` 选项设置为 `true`；注意，以特权模式运行 Docker 存在安全风险，但在企业环境中应该是可以的。将 `disable_cache` 设置为 `true` 会禁用 Runner 文件系统上的本地缓存；这不会影响全局的 S3 缓存。我加入了 `shm_size` 选项，以展示您可以预留 Runner 上的一些内存，供该 Runner 上的容器共享；这对于需要设置协调容器的测试环境非常有用。最后，我使用 `volumes` 选项为 `/cache` 设置了一个 Docker 卷。

### `runners.cache` 子章节

S3 缓存的选项在 `runners.cache` 子章节中定义。这里，我们将 "type" 选项设置为 "s3"，并将 "shared" 设置为 `true`，以指示 S3 存储桶将由此 Runner 配置管理的所有 Runner 共享。在 `runners.cache` 子章节内，还有一个 `runners.cache.s3` 子章节，它定义了特定于 AWS S3 的选项。这些选项包括指定用于缓存的 S3 存储桶的名称和位置（在本例中，是 `us-east-1` 区域的 `jpgitlab-poc-cache` 存储桶）。此外，还包括指向我们创建的别名为 `gitlab-s3-key` 的 KMS 密钥的加密选项。

### `runners.machine` 子章节

最后一个子章节 `runners.machine` 包含了特定于 `docker-machine` 的选项。正是在这里，我们告诉 `docker-machine` 我们正在使用 `MachineDriver` `amazonec2`。`MachineName` 选项决定了与此配置关联的 Runner 的名称。请注意，此名称必须包含 "%s"，以便每个启动的 Runner 都能获得唯一的名称。`IdleCount` 为零是默认的最小服务器数量，用于保持启动并准备好接收作业；值为零意味着在接受作业之前不会启动任何 Runner。`IdleTime` 表示服务器在被关闭前需要保持空闲状态的时间（以秒为单位）。此处，我将空闲时间设置为 30 分钟。`MaxBuilds` 选项设置了 Runner 可以执行的最大作业数；一旦达到此数量，Runner 将被终止并由另一个 Runner 替代。

查看 `MachineOptions`，您会认出我们在 `testme.sh` 脚本中使用的相同类型的选项。这里，我们不再使用诸如 `--amazonec2-region us-east-1` 之类的 Linux 选项，而是采用 `amazonec2-region=us-east-1` 形式的键值对。`testme.sh` 脚本中使用的值应在此处使用，但有几处差异。在 `MachineOptions` 下，我将 `amazonec2-instance-type` 设置为 `m6a.large`，这对于共享 Runner 运行的大多数 Docker 作业来说应该是足够的。我还将 `amazonec2-root-size` 设置为 `50`，以确保有足够的磁盘空间（50Gb）用于生成的构建产物等。您可能需要根据自己的开发环境调整这些值。

`MachineOptions` 下一个比较特别的选项是 `engine-label`。在 `docker-machine` 文档中对此描述不多，但在进行度量时它可能很有用。`engine-label` 中的 "engine" 部分指的是 Docker 引擎，"label" 部分指的是 Docker 对象标签。对象标签是作为元数据添加到 Docker 对象上的键值对。在此示例中，我将键 "my-name" 设置为值 "jpgitlab-poc-1b"。稍后当 Runner 启动后，我将展示它是如何体现的。

### `runners.machine.autoscaling` 子章节

最后，还有两个标题为 `runners.machine.autoscaling` 的子章节。每个章节都基于特定时间段设置了覆盖选项。例如，第一组自动缩放选项定义了在正常工作时间内使用的选项。第二组则定义了周末的选项。您可能会认出 `Periods` 的值是 cron 表达式。与自动缩放一起使用的最常见选项是 `IdleCount` 和 `IdleTime`。这里的权衡在于提高高峰时段的性能与降低非高峰时段的成本之间。在生产环境中，您会发现需要反复调整这些值，以便找到满足需求的正确平衡点。

## 其他配置选项

您可以在 `config.toml` 文件中设置很多其他配置选项。我只包含了那些在我的开发环境中觉得有用，并且您可以作为起点的选项。您可以在前面 `config.toml` 文件顶部的第一个 advanced-configuration html 链接中找到完整的选项列表。我认为最好的做法是从一个能正常工作的配置开始，然后迭代地调整选项，直到找到最适合您的配置。

## 应用新的 Gitlab-Runner 配置

好了，我们前面介绍了很多内容，但现在您应该能够将前面的 `config.toml` 文件复制并编辑到您的 Runner 管理器的 `/etc/gitlab-runner` 目录中。一旦更改被检入，`gitlab-runner` 通常不需要很长时间（通常在 3 分钟内）就能应用这些更改。如果您像我一样等不及，可以直接运行 `gitlab-runner restart` 来启动一切。完成后，首先要做的事情就是查看 `/var/log/syslog` 文件。图 16-28 展示了运行 `tail -f /var/log/syslog | grep gitlab-runner` 的示例输出。如果一切顺利，您应该会看到类似于运行 `testme.sh` 时看到的消息。如果不是，您很可能会看到错误消息，指出 `gitlab-runner` 在抱怨什么，通常是 `config.toml` 文件中的语法错误或无法识别的选项。

![一张命令行界面的截图，显示 GitLab-runner 日志，包含时间戳、作业 ID 和状态消息的详细信息。](img/621646_1_En_16_Fig28_HTML.jpg)

*图 16-28：Runner 管理器上的系统日志输出示例*

## 检查 Gitlab-Runner 状态

下一步是检查 `gitlab-runner status` 并执行 `docker-machine ls`，如图 16-29 所示。对于 `gitlab-runner status`，您应该看到它正在运行；如果没有，请执行 `gitlab-runner start`来启动它。对于 `docker-machine ls`，您应该看到 Runner 服务器已启动并正在运行，如图所示。如果在服务器启动过程中运行 `ls`，您可能会看到关于无法连接等的错误消息。这些都是预期行为。等待大约一分钟让服务器完全准备好。

![一张命令行界面的截图，突出显示以下细节：服务正在运行。Runner hyphen v w f b bayt hyphen j p g it lab hyphen p o c l b hyphen l 692639334 hyphen f 07372 d a.](img/621646_1_En_16_Fig29_HTML.jpg)

*图 16-29：检查 `gitlab-runner` 状态*



### 查看已启动的 Runner EC2 实例

接下来，在 AWS 控制台中查看 EC2 列表，如图 16-30 所示。在这里，我们可以看到已启动的 runner 服务器，其名称以 `runner-` 开头。假设 `gitlab-runner` 一切正常，该实例应在可用区 `us-east-1b` 中启动并运行，实例类型为 `m6a.large`。同时，请注意这些标签与 `config.toml` 中 `MachineOptions` 下指定的值相匹配。

![](img/621646_1_En_16_Fig30_HTML.jpg)

一张 AWS 窗口的截图，左侧是仪表板，其中实例（instances）选项被高亮显示。右侧是实例下方的表格，其中一行条目被高亮显示。底部是标签下方的表格，有两列，标题分别为键（Key）和值（Value）。键名为 name 的值条目被高亮显示。

**图 16-30** 显示已启动 runner 实例的 EC2 实例列表

请特别注意 runner 名称的构成方式。后缀 `-jpgitlab-poc-1b-169...` 基于 `runners.machine` 下的 `MachineName` 选项；`1b-` 之后的十六进制数字由 `gitlab-runner` 生成。前缀是 `runner-` 与认证令牌转换结果的组合。在此示例中，我的 runner 令牌初始为 `vwF_BBaYt`；它被转换成了 `vwfbbayt`。^(¹⁸⁹) 此前缀使来自不同 runner 管理器的多个 runner 能够在同一实例名称空间中共存而不会相互冲突。这一点很重要，因为 `docker-machine` 通过该名称来标识特定的服务器；如果有两台服务器同名，`docker-machine` 将会混淆哪台服务器受其控制。

### 窥探已启动 Runner 的内部

让我们快速窥探一下已启动 runner 的内部情况。图 16-31 显示了在新启动的 runner 内部运行 `docker info` 的结果。我们可以看到 runner 的名称和 `my-name` 对象标签。您还可以看到由 `gitlab-runner` 设置的对象标签 `amazonec2`。

![](img/621646_1_En_16_Fig31_HTML.jpg)

一张命令行界面的截图，其中名称（name）和标签（labels）的详细信息被高亮显示。其他详细信息包括内核版本（kernel version）、操作系统类型（OS type）、架构（architecture）、CPU、总内存（total memory）、提供者（provider）以及不安全仓库（insecure registries）。

**图 16-31** `docker info` 命令的输出示例

### 从管理界面查看 Runner 实例列表

从管理界面查看 runner 实例列表，我们看到了 runner 管理器的状态，如图 16-32 所示。现在，当我们查看共享 runner 时，可以看到 `Online` 图标。这告诉我们 runner 管理器现在已与 GitLab 服务器建立联系。同时，请注意 `Last contact` 消息，它告诉您 GitLab 服务器上次与 runner 服务器联系的时间。此时，可以安全地取消暂停 runner，以便它可以开始接收任务。您可以通过点击铅笔图标进入编辑模式并取消选中暂停选项，或者通过点击播放图标来完成此操作。

![](img/621646_1_En_16_Fig32_HTML.jpg)

一张截图高亮显示了名为“全部（all）”和“实例（instance）”的标签页。屏幕显示了一个表格，列标题为状态（status）、runner 和所有者（owner）。状态下的在线（online）选项和 runner 下的最后联系（last contact）被高亮显示。

**图 16-32** 与 GitLab 服务器成功连接后的 Runner 管理器状态

### 使用我们的共享 Runner 服务测试运行任务

这时，您可能认为作为管理员的工作已经完成。我们已经验证了 runner 管理器正在启动 runner 服务器，并且 GitLab 服务器显示 runner 管理器在线且能够接收任务。没什么可做的了，对吧？实际上，我们仍然需要验证我们的 runner 管理器是否能够实际运行任务。^(¹⁹⁰) 如果这是您设置的第一个自动缩放 runner 服务，尤其如此。那么，让我们来测试一下我们的配置。

#### 创建测试项目

首先要做的是创建一个简单的测试项目。在我的服务器上，我首先创建了一个名为 `AdminTestProjects` 的新 GitLab 组，并在其下创建了一个名为 `TestRunners` 的新项目。我创建了一个空白项目 `TestRunners`，并附有一个简单的 `README` 文件。然后，我添加了一个包含以下内容的 `.gitlab-ci.yml` 文件：

```
build-job:
  stage: build
  script:
    - echo "Building something"
test-job:
  stage: test
  script:
    - echo "Testing something"
deploy-prod:
  stage: deploy
  script:
    - echo "Deploying something"
```

将 `.gitlab-ci.yml` 文件检入 `master` 分支后，我触发了一个流水线运行，如图 16-33 所示。这是个好消息。所有三个流水线任务都成功运行，并且总共只花了 15 秒，这表明它使用了空闲的 runner 服务器来运行任务。如果您亲自运行此流水线，可以自由检查每个任务，查看 `echo` 语句是否按预期显示。同时，请注意每个任务中如何识别 runner 服务器。^(¹⁹¹)

![](img/621646_1_En_16_Fig33_HTML.jpg)

一张窗口的截图，仪表板中流水线（pipelines）选项被高亮显示。屏幕高亮显示了更新点 gitlab 连字符 c i 点 y m l 文件下的一个细节。该细节显示：主分支的 3 个任务耗时 15 秒，并排队等待了 2 秒。

**图 16-33** 使用共享 runner 成功运行的测试流水线

#### 从管理界面查看 Runner 详情

让我们从管理角度查看 runner 的详细信息。图 16-34 显示了从 runner 列表中选择 `vwF_BBaYt` 链接后的 runner 详情。这提供了 runner 管理器的概览。这里的大部分信息，如版本（Version）、执行器（Executor）和平台（Platform），都符合预期。一个奇怪的地方是 IP 地址。它实际上指的是 `us-east-1b` 中堡垒机的公共 IP 地址。^(¹⁹²)

![](img/621646_1_En_16_Fig34_HTML.jpg)

一张窗口的截图，仪表板中 runner 选项被高亮显示。屏幕显示了井号 1 左括号 v w f 下划线 B B a Y t 右括号下的详细信息。底部有一个表格，列标题为系统 ID、状态、版本、IP 地址、执行器、架构和最后联系。

**图 16-34** 共享 runner 的详情页面

更有趣的是任务（Job）标签页的内容，如图 16-35 所示。在此，您可以查看由给定 runner 管理器运行的所有任务。在此示例中，有三个任务，分别对应我们刚刚运行的流水线的构建、测试和部署任务。请注意，只有管理员才能看到此信息；运行这些任务的开发者看不到。作为管理员，此信息对于识别 runner 的问题非常有用。如果您注意到大量故障并非由正常的流水线故障引起，则需要调查 runner 管理器配置和系统日志，以查看是否有配置错误的地方。

![](img/621646_1_En_16_Fig35_HTML.jpg)

一张窗口的截图，仪表板中 runner 选项被高亮显示。屏幕高亮显示了井号 1 左括号 v w f 下划线 B B a Y t 右括号下的任务（jobs）标签页。一个表格列出了状态、任务、项目、提交、完成时间、持续时间、排队时间和标签。

**图 16-35** 共享 runner 运行的任务状态



## 显示作业运行后的 `docker-machine` 状态

现在管道作业已运行，让我们来看看在运行器管理器上 `docker-machine` 显示了什么。图 16-36 展示了运行 `docker-machine ls` 的结果。请注意，现在有两个由 `docker-machine` 管理的运行器服务器。一旦管道作业开始运行，`gitlab-runner` 就启动了一个新的服务器。为什么？嗯，我们将运行器管理器配置为保持一个服务器处于空闲状态。当作业开始在当时运行的空闲服务器上运行时，它需要启动另一个服务器作为空闲服务器。请记住，GitLab 运行器不知道作业会在给定服务器上运行多久。可能像这里一样只需要几秒钟，也可能需要一小时。因此，为了准备处理进入队列的新作业，GitLab 运行器会启动一个新的空闲服务器来处理这些作业。^(¹⁹³)

![](img/621646_1_En_16_Fig36_HTML.jpg)

一张命令行界面的截图，显示了名称错误、活动状态、驱动程序、状态、URL、Swarm 和 Docker 的详细信息。

**图 16-36** — 管道作业执行后 `docker-machine ls` 的输出

从 AWS 的角度来看，我们可以在 EC2 列表中看到这两个实例，如图 16-37 所示。此处未显示实例启动的时间。如果你查看自己的设置，你会看到最初的空闲服务器已按照 `config.toml` 文件中的要求在早晨启动，而新服务器刚刚启动。

![](img/621646_1_En_16_Fig37_HTML.jpg)

一张 AWS 窗口的截图，左侧有一个仪表板，其中高亮显示了“实例”选项。在右侧，实例下的表格包含名称、实例 ID、实例状态、实例类型、告警状态和可用区等列。有两行名称被高亮显示。

**图 16-37** — 用于执行管道作业的已启动运行器的 EC2 实例列表

### 验证 S3 对象缓存

到目前为止，一切顺利。我们已经验证了作业正在我们的自动扩展配置上运行。不过，我们还没有完全完成。我们应该验证作业是否将缓存存储到 `config.toml` 文件中设置的 S3 缓存存储桶中。因此，让我们更新 TestRunner 作业以包含缓存。图 16-38 显示了对 `.gitlab-ci.yml` 文件所做的更改，以测试缓存。在这个项目中，我创建了一个 `mycache` 目录，其中包含一个 `.gitignore` 文件，用于忽略除 `.gitignore` 文件本身之外的所有内容。然后，我添加了对 `mycache` 目录的缓存，并更新了构建、测试和部署作业，以便从 `testcache.txt` 文件存储和检索数据。

![](img/621646_1_En_16_Fig38_HTML.jpg)

一张截图，左侧有一个仪表板，其中高亮显示了“项目概览”选项。屏幕上显示了一段 23 行的代码片段，位于 `.gitlab-ci.yml` 下。某些部分被高亮显示。

**图 16-38** — 使用缓存更新的测试作业

### 查看 S3 缓存存储桶

一旦更改被提交并且新的管道运行后，让我们看看 AWS 中的 S3 缓存存储桶里有什么。图 16-39 显示了在 `jpgitlab-poc-cache` 存储桶中深入查看项目 1 的情况。这里，我们看到一个名为 `default-protected` 的 S3 对象，它基于 GitLab 缓存键 `project/1/default-protected`。这一切表明，我们的运行器管理器确实在将缓存数据存储到我们的 S3 缓存存储桶中。请注意，如果你下载了 `default-protected` 对象并尝试直接查看它，你会看到一堆二进制字符。这是因为该对象实际上是一个 zip 文件。如果你想查看 `default-protected`（或任何其他缓存）内部的内容，请使用 `zip` 命令来访问其内容。^(¹⁹⁴)

![](img/621646_1_En_16_Fig39_HTML.jpg)

一张 AWS 窗口的截图，左侧有一个仪表板，其中高亮显示了“存储桶”选项。屏幕高亮显示了 `default-protected` 下的“属性”选项卡。该选项卡下的“对象概览”部分中，高亮显示了“键”和“S3 URL”的详细信息。

**图 16-39** — 深入查看 S3 作业缓存存储桶

### 在部署日志中查看缓存详情

现在，让我们通过 GitLab 查看部署作业的日志内部，如图 16-40 所示。在这里，你可以看到部署作业正在从 S3 缓存存储桶恢复缓存。请注意，它提供了完整的 URL 供你使用。你应该注意，只有那些被授予 S3 存储桶访问权限的人才能查看它；普通用户无法通过该 URL 查看。`cat` 命令验证了 `testcache.txt` 文件包含通过构建和测试作业添加的消息。至此，我们知道我们的 S3 缓存设置正在按预期工作。

![](img/621646_1_En_16_Fig40_HTML.jpg)

一张显示部署过程日志的命令行界面截图。它包含时间戳、执行的命令和指示缓存及部署步骤进度的状态消息。右侧的一个部分标题为“deploy-prod”。

**图 16-40** — 显示作业缓存位置的部署作业输出

### 查看 S3 工件存储桶

顺便说一下，既然我们正在查看 S3 存储桶，让我们快速浏览一下 S3 工件存储桶，看看里面有什么。你可能会认为，由于我们没有在管道作业中显式创建工件，那么这个项目的 S3 工件存储桶里应该不会有任何东西。那么，让我们看看吧。图 16-41 显示了 `jpgitlab-poc-artifacts` 存储桶的内容，深入查看到了最新的一组对象。事实证明，里面确实有东西：一个 `job.log` 文件。GitLab 将作业的日志视为隐式工件。只要作业最终得以运行，它总是会被上传。由于 `job.log` 是一个文本文件，你可以直接点击链接来查看它。顺便说一下，如果你在 S3 工件存储桶中看不到任何内容，你需要仔细检查 GitLab 主机服务器上的 `/etc/gitlab/gitlab.rb` 文件。

![](img/621646_1_En_16_Fig41_HTML.jpg)

一张 AWS 窗口的截图，仪表板上高亮显示了“存储桶”选项。屏幕在“对象”选项卡下显示了详细信息。一个表格列出了名称、类型、上次修改时间、大小和存储类。名称列下的 `job.log` 条目被高亮显示。

**图 16-41** — 深入查看 S3 作业工件存储桶

## 检查已启动运行器服务器中的 Docker 状态

最后，在结束本章之前，让我们快速查看一下运行器服务器内部的情况。图 16-42 显示了在运行 GitLab 作业的运行器服务器上运行 `sudo docker images` 的结果。有趣的是，在所有作业运行完毕后，有两个镜像保留了下来。一个是 `alpine:latest` 镜像，这是我们在 `config.toml` 文件中配置的默认镜像，所以这合情合理。另一个是 `gitlab-runner-helper` 镜像。那么，这又是什么？这是 `gitlab-runner` 自动下载的一个镜像，用于帮助管理 Docker 中的作业环境。它包含了下载项目 Git 仓库到作业 Docker 容器所需的 Git 工具，以及用于管理作业的 GitLab 工件、缓存等内容的 `docker-runner-helper` 二进制文件。顺便说一下，保留这些镜像是为运行器服务器设置最大作业运行限制的原因之一；这些镜像可能会开始占用磁盘空间，从而可能干扰将来在该运行器上执行的作业。

![](img/621646_1_En_16_Fig42_HTML.jpg)

一张命令行界面的截图，其中高亮显示了 `sudo docker images`。仓库、标签、镜像 ID、创建时间和大小等详细信息均被高亮显示。

**图 16-42** — 作业运行后，在已启动的运行器服务器上列出的 Docker 镜像



## 总结

本章我们涵盖了以下主题：

- 讨论了设置共享运行器服务的必要性
- 描述了如何为共享运行器服务准备 AWS 环境
- 回顾了如何使用 `docker-machine` 管理 AWS 运行器实例
- 学习了如何设置运行器管理服务并将其注册到 GitLab
- 演示了如何使用新的共享运行器服务测试作业运行

共享运行器服务的问题解决后，您可能认为服务配置已经完成。但遗憾的是，还有一些服务不会随着我们的自托管设置自动配置。我们将在下一章讨论这些内容。

脚注 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19

