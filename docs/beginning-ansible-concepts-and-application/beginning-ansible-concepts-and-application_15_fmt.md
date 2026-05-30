# 1. 开始设置与运行

## 内容概览

在正式开始深入学习 Ansible 之前，你需要先安装、配置并熟悉几个工具。这是因为我们将要在自己的电脑上构建一整套 Web 技术栈。此时，你可能会想：“为什么要自己搭建 Web 技术栈？”，紧接着又会问：“为什么不在云基础设施上搭建，比如 AWS、GCP、Azure 等？”

我们的答案很简单。

我们首要目标是学习 Ansible，而学习它的一个好方法是从简单的基础入手，一层层向上构建，直到拥有一个功能完备、可运行且略微复杂的技术栈。这并不是一种新的系统构建方式。高尔定律指出：*一个能正常运行的复杂系统，总是从一个能正常运行的简单系统演化而来*（约翰·高尔，《系统论：系统如何工作以及特别地，它们如何失败》）。

其次，我们想先解决云基础设施的问题。我们特意决定不依赖任何外部资源，原因如下：

-   搭建环境需要编排，而编排正是我们即将学习的内容。我们不想一开始就依赖大量“先相信我们，这是对的” Ansible 代码。

-   外部资源需要免费试用和/或付费。我们不想因为创建需要额外花钱的任务（当然，不包括使用电脑的费用）而让任何人处于不利地位。

但这并不是说 Ansible 不能与上述所有服务一起使用。它完全可以管理各种云服务。但现在，我们想专注于学习 Ansible——并在很大程度上让底层基础设施不成为障碍。考虑到这一点，让我们来了解一下贯穿本书我们将要非常熟悉的几个基础工具。然后，我们将继续为你的 Ansible 学习之旅安装和配置这些工具。

### 你将使用的工具

#### 互联网连接

本书中几乎所有实践步骤都需要能够访问可用的互联网连接。这是因为我们将要管理服务器。虽然它们是我们电脑上的虚拟机，但我们需要为虚拟机引导操作系统并安装软件，这两者主要都来自在线资源。

#### 虚拟机管理器：VirtualBox

在构建基础设施时，我们将拥有许多执行不同操作的服务器。它们组成了一个相当有弹性的网站托管技术栈。为了实现这一点，我们需要能够创建、启动和管理运行 Linux 操作系统的虚拟机。

我们选择 VirtualBox 有多种原因：

1.  它是免费的。你只需要从网站上下载并安装。

2.  它是跨平台的。无论你使用 Windows、Linux 还是 Mac，都有适合你的 VirtualBox 下载版本。

3.  它可以由名为 Vagrant 的有用工具进行编排，我们稍后会介绍它。

为什么不用 Docker？我们将使用 Ansible 来编排这些虚拟机。Ansible 访问主机的主要方法是通过 SSH，我们将在这些主机之上配置多个服务。Docker 根本不是为这种用例设计的。再次强调，这并不是说你不能使用 Ansible 来编排 Docker 容器；但这并非我们的目标。

#### Vagrant

Vagrant 是一个简单而强大的命令行工具，它允许我们通过一个描述虚拟机参数（CPU、内存、网络设置等）、操作系统以及核心软件包安装和配置的配置文件来声明式地搭建基础设施。它自动完成了操作系统初始配置，并允许我们使用简单的命令来管理由多个主机组成、类似生产环境的环境。它也是跨平台的，可以在 Windows、Linux 和 Mac 上运行。

这将是你直接与之交互的顶层工具。它抽象了虚拟机的细节。我们还使用它来确保使用 Ansible 工具的路径顺畅无阻，方法是创建一个名为 `controller` 的专用虚拟机，通过它，无论你的电脑运行什么操作系统，都可以构建和执行你的 Ansible 环境。

#### Ansible

最后但同样重要的是，我们将非常熟悉 Ansible。我们将在我们的环境中运行它，它将负责与我们设置中的所有虚拟机进行通信、配置和管理它们。

## 开始设置

闲话少说，让我们开始吧。以下说明将展示使用 Windows 的截图，因为它是一个更流行的平台；但同样的说明也适用于 Mac。对于 Linux 用户，我们将提供针对 Ubuntu 使用的命令。如果你使用的不是基于 Debian 的发行版，请查阅提供的项目网站以获取安装说明。

### 下载 VirtualBox

#### Windows 和 Mac

访问 VirtualBox 网站 [`www.virtualbox.org/`](https://www.virtualbox.org/)，然后点击左侧的“下载”链接（参见图 1-1）。

![](img/497007_1_En_1_Fig1_HTML.jpg)

图 1-1

VirtualBox 的下载页面

在此页面，您将看到一系列“平台软件包”，它们按您的主机操作系统分类。主机指的是您电脑正在运行的操作系统。对于 Windows，选择“Windows hosts”；对于 Mac，则选择“OS X hosts”。点击相关的主机操作系统将立即开始将 VirtualBox 下载到您的电脑。

在撰写本书时，VirtualBox 的最新版本是 v6.1。我们建议始终下载 VirtualBox 的最新稳定版本并保持更新。

下载完成后，您应该按照安装说明进行操作。默认选项是完全合适的。

在安装过程进行到一半时，您将看到图 1-2 中的确认对话框。这是在要求您确认安装一个设备驱动程序，该程序使虚拟机能够正常运行。确保发布者为截图中的“Oracle Corporation”，然后点击“安装”。

![](img/497007_1_En_1_Fig2_HTML.jpg)

图 1-2

设备驱动程序安装对话框

安装 VirtualBox 会导致短暂的互联网连接中断，因为它正在配置新的网络驱动程序以供虚拟机使用。

安装完成后，您将看到一个最终屏幕，询问您是否要立即运行 VirtualBox（参见图 1-3）。您可以在点击“完成”之前取消选中该复选框，因为现在无需进入 VirtualBox。

![](img/497007_1_En_1_Fig3_HTML.jpg)

图 1-3

VirtualBox 安装完成

#### Linux

从图 1-1 所示的下载页面，您可以点击“Linux distributions”。然后，您将看到一个支持的 Linux 发行版列表。只需点击相关链接并按照显示的说明操作即可。

对于 Ubuntu，点击链接后，Debian 软件包 `.deb` 文件将下载到您的电脑。然后可以在本地使用以下命令安装：

```
sudo apt install ~/Download/virtualbox-*.deb
```

为了保持 VirtualBox 最新，您可以将 Debian 软件仓库添加到您的源列表中。说明可以在网站主 Linux 下载页面上找到。

### 安装 Vagrant

#### Windows 与 Mac

使用 Vagrant 前必须先安装 VirtualBox。完成 VirtualBox 安装后，即可下载并安装 Vagrant。您可通过访问其官网（[`www.vagrantup.com/`](https://www.vagrantup.com/)）点击“Download”链接进行下载——参见图 1-4。

![](img/497007_1_En_1_Fig4_HTML.jpg)

图 1-4

HashiCorp Vagrant 主页

撰写本文时，Vagrant 最新版本为 2.2.19，如图 1-4 所示；但我们建议您始终下载最新的稳定版本并保持更新，以便获得最新的安全性、功能及互操作性。请确保为您的计算机下载正确版本；通常为 64 位版本，但部分读者可能仍在使用 32 位 Windows。

若不确定当前 Windows 系统是 32 位还是 64 位，可通过搜索“关于你的电脑”并查看“系统类型”来确认。

与 VirtualBox 类似，Vagrant 安装过程非常简单，默认选项也合理。安装完成后，系统会提示您重启计算机。您必须完成重启才能使用 Vagrant。

#### Linux

要在基于 Debian 的 Linux 发行版（包括 Ubuntu）上安装最新版 Vagrant，应导航至图 1-4 中标记为“Debian”的选项卡。

在此处，您需要选择 32 位或 64 位软件包。如果不确定当前运行的是哪个版本，可通过以下简单命令查看：

```
$ lscpu
Architecture:                    x86_64
CPU op-mode(s):                  32-bit, 64-bit
Byte Order:                      Little Endian
```

如果显示如上所示的 `x86_64` 和 `64-bit`，则应使用 64 位安装包。反之，如果仅看到 `32-bit`，则需使用 32 位安装包。

下载 Debian 软件包后，可使用以下命令进行安装：

```
sudo apt install ~/Download/vagrant-*.deb
```

为保持 Vagrant 更新，您可以将 Debian 仓库添加到源列表中。相关说明可在网站的 Linux 选项卡中找到。

### 设置 Ansible

为了搭建虚拟机环境，我们建议您从源码 Git 仓库下载预构建的 `Vagrantfile`。该文件位于仓库根目录：

```
chapter_01    chapter_05    chapter_09    Vagrantfile
chapter_02    chapter_06    chapter_10
chapter_03    chapter_07    chapter_11
chapter_04    chapter_08    chapter_12
```

使用 Vagrant 需要打开终端。对于 Linux 用户，操作方式因发行版而异，但通常可在应用程序中搜索 *Terminal* 来找到。

对于 Windows 用户，可按以下步骤找到终端：

1.  点击开始/Windows 菜单。

2.  开始输入 *Command Prompt*，直到看到应用程序“命令提示符”。

3.  点击该应用程序图标。

现在需要使用 `cd` 命令浏览到下载源文件的目录。例如，如果将该目录保存到用户的 Downloads 文件夹，路径为：

```
> cd C:\Users\[username]\Downloads\beginning_ansible\
```

对于 Linux 或 Mac 用户，需使用正斜杠（`/`）而非反斜杠（`\`），且下载文件的存放位置会有所不同。

进入正确目录后，只需运行 `vagrant up` 命令即可启动虚拟环境。

在此过程中，您需要授予 Vagrant 通过 VirtualBox 接口修改计算机的权限。这是预期行为，必须允许。

```
> vagrant up
Bringing machine 'controller' up with 'virtualbox' provider...
Bringing machine 'web-001' up with 'virtualbox' provider...
Bringing machine 'web-002' up with 'virtualbox' provider...
Bringing machine 'lb-001' up with 'virtualbox' provider...
Bringing machine 'db-001' up with 'virtualbox' provider...
```

这将需要几分钟时间。首次运行时，您会看到一些关于未找到 Box “ubuntu/focal” 的消息。这没问题；Vagrant 会自动从互联网下载相关文件以帮助您启动。

#### 排除 VirtualBox 错误

首次尝试启动虚拟机环境时，您可能会收到以下错误信息：

```
Stderr: VBoxManage.exe: error: Not in a hypervisor partition (HVP=0) (VERR_NEM_NOT_AVAILABLE).
VBoxManage.exe: error: VT-x is disabled in the BIOS for all CPU modes (VERR_VMX_MSR_ALL_VMX_DISABLED)
VBoxManage.exe: error: Details: code E_FAIL (0x80004005), component ConsoleWrap, interface IConsole
```

此错误提示您的计算机尚未启用虚拟化。要启用它，您需要重启进入 BIOS（即在启动时按下特殊键，如 `DEL` 或 `F1`）进入 BIOS 配置界面。然后，您需要启用虚拟化。该选项通常位于名为“CPU”的选项下，常被命名为“Intel Virtualization Technologies”、“VT-x”或“AMD-V”。具体操作方法因制造商而异，因此我们建议您使用类似“Enable hardware virtualization [计算机型号]”的搜索词在线查找说明（将“计算机型号”替换为您计算机的品牌和型号）。

### 使用 Vagrant 环境

#### 状态

要确认所有 Vagrant 管理的虚拟机状态：

```
> vagrant status
```

您会注意到其中一台虚拟机名为 `controller`。我们提供这台标准 Linux 机器，其中已安装 Ansible，以便简化安装说明，并为本书读者提供一致的环境。如果您愿意，也可以删除控制器虚拟机，并直接在自己的机器上设置 Ansible。操作方法因操作系统而异，但可在 Ansible 官网找到说明：[`https://docs.ansible.com/ansible/latest/installation_guide`](https://docs.ansible.com/ansible/latest/installation_guide)。

启动虚拟机时，您可能会看到如下错误：

*Release file for <> is not valid yet. Updates for this repository will not be applied.*

这通常发生在笔记本电脑使用 WSL2 时，因为睡眠期间时间会发生漂移。要解决此问题，只需在 WSL2 机器内运行以下命令，从硬件时钟同步时间：

`sudo hwclock -s`

#### 登录

一旦通过 Vagrant 运行虚拟机环境，就可以登录并熟悉工具。可以使用特殊的 vagrant 命令登录任意由 vagrant 管理的虚拟机——因此此时无需任何额外工具，只需运行：

```
> vagrant ssh controller
```

随后您将进入控制器机器的 shell。通过查看提示符中的主机名即可确认。尝试运行 `ansible` 并确保其按预期工作：

```
vagrant@ansible-controller:~$
vagrant@ansible-controller:~$ ansible --version
ansible 2.9.6
config file = /etc/ansible/ansible.cfg
configured module search path = ['/home/vagrant/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
ansible python module location = /usr/lib/python3/dist-packages/ansible
executable location = /usr/bin/ansible
python version = 3.8.10 (default, Sep 28 2021, 16:10:42) [GCC 9.3.0]
```

要退出并返回工作站，可以输入 `exit` 后按 Enter 键，或按下 `ctrl+d` 组合键。

```
vagrant@ansible-controller:~$ exit [enter]
logout
Connection to 127.0.0.1 closed.
>
```

您可以重复上述命令，将控制器名称替换为其他机器名称（如 `web-001`），从而登录任意虚拟机。

#### 暂停虚拟环境

当你不使用虚拟环境时，最好关闭虚拟机。这可以节省计算机资源和电池（对于笔记本电脑而言）。为此，我们将 `halt`（暂停）机器，而不是 `destroy`（销毁）它们。`Halt` 类似于关闭笔记本电脑，你可以快速重新启动它们。而 `Destroy` 则会完全删除文件和虚拟机，这意味着下次你想使用它们时，需要经历漫长的设置过程。

要暂停所有虚拟机，只需运行：

```
vagrant halt
```

如果你只想暂停部分虚拟机，只需将目标虚拟机的名称传递给此命令：

```
vagrant halt controller
```

如需有关使用 Vagrant 的帮助或更高级的主题，请参阅其详尽的文档：[`www.vagrantup.com/docs`](https://www.vagrantup.com/docs)。

### 使用你自己的环境

当然，你不必使用所提供的虚拟环境。你可以在任何云计算平台（如 AWS、Google Cloud 或 Azure）上搭建 Ubuntu Linux 宿主机。

为确保使用本书的过程顺利，你应确保所使用的节点符合以下要求：

-   至少 4GiB 内存

-   运行 Ubuntu 20.04（Focal）

-   从你的工作站通过 SSH 进行公共网络访问

-   已安装以下软件包：`python3-minimal python3-apt`

你将在本书中使用总共四个节点：

-   1 台数据库服务器

-   1 台负载均衡器服务器（我们将自行配置，而非使用云提供的负载均衡器，如 ELB）

-   2 台 Web 服务器，用于模拟冗余

每当我们在讨论清单文件、访问已部署的网页或需要直接与你的节点通信的其他命令时，你都需要将 IP 地址或主机名替换为目标节点的相应信息。