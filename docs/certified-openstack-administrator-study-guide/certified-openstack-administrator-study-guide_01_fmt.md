# 1. 入门指南

## 什么是认证 OpenStack 管理员考试？

认证 OpenStack 管理员（`COA`）是 OpenInfra 基金会提供的首个专业认证。OpenStack 官网指出，该项认证旨在帮助企业识别行业顶尖人才，并帮助求职者展示自身技能。

`COA` 认证面向所有通过考试的人员开放，无需强制性的学习要求。然而，认证 OpenStack 管理员通常是具有至少六个月 OpenStack 使用经验的专业人士。在参加考试前掌握实践技能至关重要。如果你只阅读本书或任何其他书籍，或观看视频课程而不动手实践，很可能会考试失败。实践，实践，再实践——这是成功达成考试目标的唯一途径。

以下是关于该考试的一些基本信息。

- 考试时长：三小时。
- 考试费用（截至撰写本文时）：`$400`。
- 考试形式为实操考核，可使用图形界面或命令行。
- 考试可通过互联网在全球任何地点进行。
- 考试期间，监考员会通过流媒体音频、视频和屏幕共享功能对考生进行远程监控。
- 认证自通过之日起有效期为 36 个月。

本书涵盖所有`COA`考试要求，这些要求可公开查阅于 [`www.openstack.org/coa/requirements`](http://www.openstack.org/coa/requirements)。图 1-1 也以简略形式展示了这些要求。

![img/418972_2_En_1_Fig1_HTML.png](img/418972_2_En_1_Fig1_HTML.png)

此表格展示了`COA`考试主题、权重及对应章节编号，涵盖 OpenStack API、网络、计算和对象存储。

**图 1-1** OpenStack COA 考试要求

考试目标可能随时变更。请访问`COA`考试官网获取最新的考试目标列表。即使你不打算参加`COA`考试，本书也可作为 OpenStack 运维人员的有用教程。

## COA 考试准备小贴士

在成功掌握本书内容后，你应当阅读《OpenStack 基金会认证开放栈管理员 (COA) 考生手册》。本指南可从 COA 官网 [`www.openstack.org/coa/`](http://www.openstack.org/coa/) 获取，其中包含参加考试前需要了解的所有说明和条件。

考试前一天，最好休息放松，不要学习到深夜。尽量将考试安排在当天头脑最清醒的前半段时间。

手册要求你打开 [`http://docs.openstack.org`](http://docs.openstack.org) 访问技术文档。花些时间研究一下这些信息。你不需要记住所有内容，但最好了解文档网站包含哪些内容。

考试时，最好不要手动输入过长的项目、卷、目录等名称，而是从考试任务列表中复制到命令行。这样可以避免拼写错误和输入错误。

考生应确保自己的网络摄像头可以移动，以备监考人员要求考生扫描周围环境以检查是否有违反考试规定的行为。

强烈建议使用终端复用器，因为考试终端只有一个控制台。你可以使用 `screen` 命令或更高级的 `tmux`。花些时间练习使用其中一种。使用 `tmux`，可以通过以下命令启动一个新会话。

```
# tmux new
```

如果连接中断，可以使用以下命令重新加入会话。

```
# tmux attach
```

图 1-2 展示了 `tmux` 的显示界面。表 1-1 列出了 `tmux` 命令最常用的快捷键。

表 1-1 部分 `tmux` 命令按键绑定

| 命令按键绑定 | 操作 |
| --- | --- |
| `Ctrl-B ?` | 显示帮助屏幕。 |
| `Ctrl-B d` | 从会话中分离。 |
| `Ctrl-B s` | 列出会话。 |
| `Ctrl-B c` | 创建新窗口。 |
| `Ctrl-B n` | 切换到下一个窗口。 |
| `Ctrl-B p` | 切换到上一个窗口。 |
| `Ctrl-B 0…9` | 选择窗口 0 到 9。 |
| `Ctrl-B %` | 创建水平窗格。 |
| `Ctrl-B "` | 创建垂直窗格。 |
| `Ctrl-B ↑↓→←` | 移动到窗格。 |

![img/418972_2_En_1_Fig2_HTML.png](img/418972_2_En_1_Fig2_HTML.png)

一张截图显示了包含 0、1 和 2 的 `tmux` 屏幕，以及分别位于顶部和底部的窗格 0 和 1。

图 1-2 `tmux` 屏幕复用器

## 其他 OpenStack 认证 (红帽)

本书可能有助于你准备其他 OpenStack 认证，但除 COA 考试内容外，不包含任何特定信息。考试目标可能不同。表 1-2 中的比较仅供参考。该信息在撰写时是准确的，但随时可能发生变化。

表 1-2 OpenStack 认证对比

| 厂商 | COA | 红帽 |
| --- | --- | --- |
| 认证名称 | 认证开放栈管理员 | 红帽认证红帽 OpenStack 专家 |
| 考试可用性 | 全球 (通过互联网连接) | 全球 (通过互联网连接) |
| 基于实践 | 是 | 是 |
| 厂商中立 | 是 | 否 |
| 认证有效期 | 3 年 | 3 年 |
| 及格分数 | 70% | 300 分中取得 210 分 |
| 美国考试价格 | $400 | $400 |
| 信息来源 | [`www.openstack.org/coa/`](http://www.openstack.org/coa/) | [`www.redhat.com/en/services/training/ex210-red-hat-certified-system-administrator-red-hat-openstack-exam`](http://www.redhat.com/en/services/training/ex210-red-hat-certified-system-administrator-red-hat-openstack-exam) |

本书第一版中提到了 Mirantis 认证 OpenStack 管理员，但该认证已不复存在。2019 年 10 月，Mirantis 成为升级版认证开放栈管理员 (COA) 考试的新管理者。

在深入探讨 OpenStack 之前，让我们先明确*云计算*的含义。美国国家标准与技术研究院 (NIST) 的定义被认为是业界公认的定义。

> *云计算是一种模型，用于实现对可配置计算资源（例如网络、服务器、数据存储、应用程序和服务）共享池的按需网络访问，只需最少的管理工作或与服务提供商的交互即可快速供应和释放资源。*

图 1-3 中所示的服务模型由五个基本特征、三种服务模型和四种部署模型定义。它包括自助服务、通用网络接入、共享资源池、快速弹性伸缩和可计量服务。服务模型根据客户对所提供基础设施的控制级别而有所不同，包括以下几种。

![img/418972_2_En_1_Fig3_HTML.jpg](img/418972_2_En_1_Fig3_HTML.jpg)

该模型描绘了云服务，包括应用程序设置、编程环境、操作系统、虚拟机管理程序和硬件。

图 1-3 云服务模型

- 在**基础设施即服务 (IaaS)** 中，用户对云平台之上的所有软件层级拥有控制权——包括提供给用户的虚拟机、网络和数据存储系统中的空间容量。用户是操作系统及其之上直至应用程序的所有工作的管理员。OpenStack 是 IaaS 的一个例子。
- 在**平台即服务 (PaaS)** 中，云可以存在于 IaaS 模型的“云”内部。在这种情况下，用户控制所构建的平台应用程序的层级，例如应用程序服务器、库、编程环境和数据库。用户不控制也不管理虚拟机及其上部署的操作系统、数据存储系统和网络。Pivotal Cloud Foundry 和 Red Hat OpenShift 是 PaaS 的例子。
- 在**软件即服务 (SaaS)** 中，用户控制级别仅限于应用程序本身。用户不了解虚拟机或操作系统，仅与应用程序交互。此类产品的例子包括 Google Docs 和 Microsoft Office 365。

以下是云平台实现的四种部署模型。

- 在**私有云**中，所有基础设施都部署在数据中心内，并被定义为一个公司或一组公司的部门。
- 在**公有云**中，任何公司甚至个人都可以成为云服务的客户。这是云服务提供商使用的集成模型。
- 当具有共同任务（共同任务可以是使命、安全要求、策略或遵守不同要求）的公司社区成为客户时，会使用**社区云**。
- **混合云**是两种或三种云类型的组合，其中不同的负载可以位于私有云、公有云或社区云中。

OpenStack 可以作为这四种部署模型中云的基石。

## 理解构成云的组件

OpenStack 项目，也被称为*云操作系统*，由多个开发独立子系统的项目组成（见图 1-4）。任何 OpenStack 安装都可以只包含其中一部分。有些子系统可以单独使用，也可以作为任何其他开源项目的一部分。随着 OpenStack 项目版本的更新，子系统的数量不断增加，这既源于新子系统的出现，也源于对现有子系统功能的拆分。例如，`nova-volume` 服务就被分离出来，成为了一个独立的 `Cinder` 项目。

![img/418972_2_En_1_Fig4_HTML.jpg](img/418972_2_En_1_Fig4_HTML.jpg)

一个模型描绘了 OpenStack 的架构和组件，其中包括 `horizon`、`keystone`、`heat`、`Oslo`、`ceilometer`、`nova`、`cinder` 和 `glance`。

图 1-4 OpenStack 架构与组件

每个项目都有其文档化的*具象状态传输应用程序编程接口*（REST API）、命令行实用程序和“原生”Python 接口集合，提供与命令行实用程序类似的功能。

其中一个基础服务是 `Nova`，即 OpenStack 的计算服务，它安装在所有集群计算节点上。它管理着虚拟设备的抽象层级（处理器、内存、块设备、网络适配器）。`Nova` 提供对虚拟机实例的管理，与虚拟机监控程序交互，并给出启动和停止等命令。

需要重点注意的是，OpenStack 技术与虚拟机监控程序无关。其支持是通过 `Nova` 项目中相应的驱动程序来实现的。OpenStack 的开发和测试主要针对基于内核的虚拟机（KVM）。大部分执行也是在 KVM 虚拟机监控程序之上进行的。

自 2007 年起，KVM 就成为 Linux 内核的一部分，它要求标准架构（AMD-V 或 Intel VT-x）的服务器具备虚拟化硬件支持。目前，KVM 已适配多种不同平台，例如 PowerPC。QEMU（*快速模拟器*的简称）用于在 GNU/Linux 中仿真输入/输出设备。

你可以通过执行以下命令来检查是否开启了支持以及处理器是否支持其中一项技术。

```
$ grep -E ' svm | vmx' /proc/cpuinfo
```

你应该会在处理器支持的标志列表中看到 `svm` 或 `vmx`。此外，如果执行该命令，你应该会看到两个内核模块被加载到内存中。

```
$ lsmod | grep kvm
kvm_intel           143187  3
kvm                 455843  1 kvm_intel
或
$ lsmod | grep kvm
kvm_amd             60314   3
kvm                 461126  1 kvm_amd
```

`kvm` 是与供应商无关的模块，而 `kvm_intel` 或 `kvm_amd` 分别执行 VT-x 或 AMD-V 功能。请注意，虚拟化硬件支持可能在基本输入/输出系统（BIOS）中默认被禁用。关于 AMD 和 Intel 处理器的相应设置示例，请见图 1-5 和 1-6。

![](img/418972_2_En_1_Fig6_HTML.jpg)

一个截图展示了 ThinkPad 设置，其中安全包含虚拟化和项目特定帮助，并且 Intel 虚拟化技术已启用。

图 1-6 在 BIOS 中启用虚拟化硬件支持的示例（Intel CPU）

![](img/418972_2_En_1_Fig5_HTML.jpg)

一个截图代表了基于 ROM 的设置实用程序，其中包括高级 CPU 配置，以及启用或禁用安全虚拟机模式的选项。

图 1-5 在 BIOS 中启用虚拟化硬件支持的示例（AMD CPU）

`Neutron`，OpenStack 的网络服务，负责网络连接。用户可以创建虚拟网络和路由器，并设置互联网提供商（IP）地址。`Neutron` 提供的一种机制被称为*浮动 IP*。借助这种机制，虚拟机可以获得固定的外部 IP 地址。此类功能具有作为服务的网络能力负载均衡器、作为服务的防火墙以及作为服务的虚拟专用网络（VPN），这些都可以通过连接模块获得。

`Keystone`，OpenStack 的身份识别服务，是一个集中的用户目录以及用户可以访问的服务目录。`Keystone` 充当云操作系统的统一身份验证系统。`Keystone` 验证用户帐户的有效性，以及用户与 OpenStack 项目和角色的符合性。如果符合，它会发放用于访问其他服务的令牌。`Keystone` 也运行着一个服务目录。

`Glance`，OpenStack 的镜像服务，运行着虚拟机镜像的目录，用户可以将这些镜像用作模板，在云中启动虚拟机实例。该服务还提供备份功能和快照创建功能。`Glance` 支持多种格式，包括 `vhd`、`vmdk`、`vdi`、`iso`、`qcow2` 和 `ami`。

`Cinder`，OpenStack 的块存储服务，可供正在运行的虚拟机实例使用。这是虚拟机的永久性数据存储。快照可用于数据保存、恢复或克隆。大多数情况下，基于 GNU/Linux 服务器的数据存储与 `Cinder` 一起使用。不过，也存在用于硬件存储的连接模块。

`Swift`，OpenStack 的对象存储服务，是最初的 OpenStack 项目之一。它最初被称为 Rackspace Cloud Files。该服务允许用户存储文件。`Swift` 采用分布式架构，支持横向扩展、冗余和用于故障转移的复制。`Swift` 主要面向静态数据，例如虚拟机副本、备份副本和归档数据。

`Ceilometer`，OpenStack 的遥测服务，是一个基于云指标的集中式信息源，用于监控数据。该组件为 OpenStack 提供计费能力。

`Heat`，OpenStack 的编排服务，其主要任务是在云基础设施中提供应用程序生命周期管理。使用 AWS CloudFormation 格式的模板，该服务管理所有其他 OpenStack 服务，允许创建大多数类型的资源（虚拟机、卷、浮动 IP、用户、安全组等）。`Heat` 还可以利用来自 `Ceilometer` 服务的数据自动进行应用程序伸缩。模板描述了资源之间的关系，允许 `Heat` 服务以正确的顺序调用 OpenStack API，例如，先创建服务器，再为其连接卷。

`Horizon`，OpenStack 的仪表盘服务，允许通过 Web 控制台管理云资源。

## OpenStack 项目的历史

`OpenStack` 是一种云操作系统，于 2010 年 6 月确立为项目，它连接了 NASA 的 `Nova` 虚拟服务器开发系统和 Rackspace 的 `Swift` 数据存储系统。首个版本代号为 `Austin`，于 2010 年 10 月发布。

`Glance` 镜像存储服务以及 `Nova` 和 `Swift` 出现在 `Bexar` 版本中。`Essex` 版本新增了 `Horizon` 管理 Web 控制台和 `Keystone` 标识服务。`Folsom` 版本新增了网络服务（最初名为 `Quantum`）和 `Cinder` 云块存储服务。`Heat` 编排服务和 `Ceilometer` 服务在 `Havana` 版本中添加。

需要明确的是，`OpenStack` 是一个**开发项目**。网站 [`www.openstack.org`](http://www.openstack.org) 不提供任何发行版的参考；否则，不同的供应商可以基于此项目代码创建自己的发行版。

目前，`OpenStack` 在 `OpenInfra Foundation`（2021 年前名为 `OpenStack Foundation`）的管理下开发，该基金会拥有来自 187 个国家的 110,000 名成员。

若要轻松评估各供应商对 `OpenStack` 项目的贡献，请访问 [`www.stackalytics.com`](http://www.stackalytics.com)。`Mirantis` 公司创建了此服务，用于获取统计数据并衡量其公司工程师对项目及其各个部分的贡献。随后，所有其他 `OpenStack` 开发者也开始使用它。排名前五的贡献者是 `Red Hat`、`IBM`、`HP`、`Rackspace`、`Mirantis` 和 `Huawei`。

在深入之前，浏览门户网站 ([`www.openstack.org/enterprise/`](http://www.openstack.org/enterprise/)) 可能会很有趣，你可以在其中找到一些企业在其生产环境中使用 `OpenStack` 的示例。

如前所述，`OpenStack` 是一个云基础设施开发项目，而不是一个产品。然而，许多参与 `OpenStack` 开发的公司基于其代码创建自己的产品和发行版，通常还会使用其专有组件。这种情况类似于 `GNU/Linux` 发行版的创建。表 1-3 列出了一些 `OpenStack` 发行版的示例及其下载链接。

**表 1-3** `OpenStack` 发行版下载链接

| OpenStack 发行版 | URL |
| --- | --- |
| `Red Hat OpenStack Platform`（60 天试用版） | [`www.redhat.com/en/technologies/linux-platforms/openstack-platform`](http://www.redhat.com/en/technologies/linux-platforms/openstack-platform) |
| Red Hat 的 `RDO` | [`www.rdoproject.org`](http://www.rdoproject.org) |

| `Mirantis OpenStack for Kubernetes` | [`www.mirantis.com/software/mirantis-openstack-for-kubernetes/`](http://www.mirantis.com/software/mirantis-openstack-for-kubernetes/) |
| `Ubuntu OpenStack` | [`https://ubuntu.com/openstack`](https://ubuntu.com/openstack) |

你可以在 `OpenStack` 官网的“Marketplace”选项卡中找到主要发行版的最新完整列表，地址为 [`www.openstack.org/marketplace/distros/`](http://www.openstack.org/marketplace/distros/)。

对于实验环境，我推荐使用 `RDO`。`RDO` (`OpenStack` 的 RPM 发行版) 是一个由 `Red Hat` 赞助的开放 `OpenStack` 发行版创建项目。与 `Red Hat` 的商业发行版不同，`RDO` 无法像 `Red Hat OpenStack Platform` (`RH OSP`) 那样提供付费支持。`RH OSP` 和 `RDO` 之间的关系与 `Red Hat Enterprise Linux` (`RHEL`) 和 `Fedora` 之间的关系非常相似。`RDO` 旨在为 `Red Hat` 的开发创建一个社区。在 `RDO` 的最新版本中，建议使用基于 `OpenStack Ironic` 和 `OpenStack TripleO` 项目的 `Manager` 进行安装。`RDO` 可以部署在 `RHEL` 及其衍生版（`CentOS`、`Oracle Linux` 等）之上。

## 总结

本章讨论了 `COA` 考试和备考技巧，并提供了 `OpenStack` 及其历史的高级概览。

在下一章中，你将学习如何创建自己的虚拟测试环境。

## 如何搭建你自己的虚拟测试环境

本章介绍如何安装虚拟实验室，以备考 `Certified OpenStack Administrator` 考试。你将使用 `DevStack`、`PackStack` 或 `MicroStack` 工具进行安装。本章涉及考试题目。

### 使用 DevStack 工具安装原生 OpenStack

你有多种选择来创建你的测试环境。我在本章中介绍其中的几种。首先，让我们看看最通用的 `OpenStack` 安装方法。在这种情况下，你将在一台 PC 或虚拟机上从零开始安装所有服务。你可以使用常见的 `GNU/Linux` 发行版之一，例如 `Ubuntu`、`Fedora` 或 `CentOS`。由于此方法非常通用，你可能需要针对你的特定环境进行一些调整。本章后面会给出更具体的示例。

我建议使用虚拟桌面环境，例如 `VirtualBox`、`VMware Workstation` 或带有 `Virtual Machine Manager`（也称为 `virt-manager`）的 `KVM`（见图 2-1）。如果你使用 `GNU/Linux` 作为宿主机，`Virtual Machine Manager` 可能是最佳选择。我建议为要安装所有 `OpenStack` 服务的虚拟机分配至少 16 GB 内存。

![一个虚拟机管理器窗口的截图，显示了 CentOS 的安装过程。](img/418972_2_En_2_Fig1_HTML.png)

**图 2-1** 虚拟机管理器

首先，你需要安装操作系统并能够访问标准软件仓库。然后，你需要从 `GitHub` 获取 `DevStack` 工具。该工具的主要目的是为 `OpenStack` 开发者准备环境，但你可以使用它来创建这个学习环境。以下说明适用于最新的 `Ubuntu LTS` 版本。

下面的操作会创建一个 `stack` 用户来运行 `DevStack`，方法是将 `/opt/devstack` 的所有权更改为 `stack` 用户，安装 `Git` 工具，并下载 `DevStack`。

```
user@devstack:~$ sudo useradd -s /bin/bash -d /opt/stack -m stack
user@devstack:~$ sudo chmod +x /opt/stack
user@devstack:~$ echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
stack ALL=(ALL) NOPASSWD: ALL
user@devstack:~$ sudo -u stack -i
stack@devstack:~$ git clone https://opendev.org/openstack/devstack
Cloning into 'devstack'...
remote: Enumerating objects: 25233, done.
remote: Counting objects: 100% (25233/25233), done.
remote: Compressing objects: 100% (3470/3470), done.
remote: Total 49012 (delta 24602), reused 21763 (delta 21763), pack-reused 2377
Receiving objects: 100% (49012/49012), 9.60 MiB | 8.30 MiB/s, done.
Resolving deltas: 100% (34874/34874), done.stack@devstack:~$ cd devstack
```

`DevStack` 使用位于根目录下的一个特殊文件，其中包含描述如何配置 OpenStack 服务的指令。你可以在 `DevStack` 网站 ([`http://docs.openstack.org/developer/devstack/`](http://docs.openstack.org/developer/devstack/)) 上找到几个示例，或者你也可以使用以下 `local.conf` 文件的最小示例。

```
[[local|localrc]]
ADMIN_PASSWORD="apress"
SERVICE_PASSWORD="apress"
RABBIT_PASSWORD="apress"
DATABASE_PASSWORD="apress"
SWIFT_HASH=s0M3hash1sh3r3
SWIFT_REPLICAS=1
LOGFILE=/opt/stack/logs/stack.sh.log
SCREEN_LOGDIR=/opt/stack/logs
```

现在，你需要从 `devstack` 目录运行 `stack.sh` 脚本，并等待其加载完成。

以下是一个示例。

```
stack@devstack:/opt/devstack$ ./stack.sh
...
=========================
DevStack Component Timing
(times are in seconds)
=========================
wait_for_service      12
pip_install          172
apt-get              254
run_process           25
dbsync                 6
git_timed            989
apt-get-update         1
test_with_retry        4
async_wait            82
osc                  213
```

`未计入时间     183`

`总运行时间        1941`

`异步摘要`

`后台运行时间减去等待时间：361 秒`

`经过时间：1941 秒`

`如果串行执行一切所需时间：2302 秒`

`加速比：1.18599`

这是您的主机 IP 地址：`192.168.122.7`

这是您的主机 IPv6 地址：`::1`

Horizon 现在可通过 `http://192.168.122.7/dashboard` 访问

Keystone 在 `http://192.168.122.7/identity/` 提供服务

默认用户为：`admin` 和 `demo`

密码为：`apress`

服务在 systemd 单元文件下运行。

更多信息请参阅：

`https://docs.openstack.org/devstack/latest/systemd.xhtml`

DevStack 版本：`zed`

变更：`bd6e5205b115fb0cafed7f50a676699a4b9fc0fe` 增加等待 OVN 启动的超时时间 2022-07-03 22:30:41 +0200

操作系统版本：`Ubuntu 20.04 focal`

安装可能需要一些时间。最后，您可以在 shell 中加载 OpenRC 文件，然后使用 OpenStack 命令行工具管理您的环境。不同环境或不同操作系统版本的过程可能有所不同。您可能需要调试一些错误。如需更可预测的安装方式，请参阅下一节。

### 使用 PackStack 安装 RDO OpenStack 发行版

PackStack (`https://wiki.openstack.org/wiki/Packstack`) 是另一个可用于安装 OpenStack 的工具。PackStack 的主要目的是在基于 rpm 的发行版上准备 OpenStack 的测试环境。底层上，PackStack 使用 Puppet 模块来部署一个或多个 OpenStack 节点。使用 PackStack 最简单且最可预测的方式是搭配 CentOS Stream 9。另一个与 PackStack 配合使用的选项是 Red Hat Enterprise Linux。

让我们从操作系统准备开始。首先，您必须安装带 `Minimal` 或 `Server with GUI` 选项的 CentOS Stream 9。我建议选择 `Server with GUI` 选项，这样可以在本地拥有浏览器，以便访问默认情况下不对外公开的服务。例如，您可以提到 RabbitMQ 控制台。

接下来，添加包含最新版本 OpenStack 及一些补充软件包的额外仓库。

```
# dnf config-manager --enable crb
# dnf install -y centos-release-openstack-yoga
```

添加仓库后，您应更新软件包并重启测试服务器。

```
# dnf -y update
# reboot
```

使用较旧版本的 CentOS 或 RHEL 时，您必须禁用 Network Manager 并启用 Network 服务。但由于使用的是 CentOS Stream 9，可以跳过此步骤。现在一切就绪，您可以安装 PackStack 工具。

```
# dnf install -y openstack-packstack
```

在编写本章时，存在已知的 SELinux 策略问题。作为临时解决方案，请禁用 SELinux 强制模式。

```
# setenforce 0
```

要在重启后保持 SELinux 为宽容模式，您必须编辑 `/etc/sysconfig/selinux` 文件。其内容应包含以下行。

```
SELINUX=permissive
```

现在，您可以运行 `packstack --allinone` 命令，但我建议进行另一项更改，以便为 PackStack 生成答案文件。

```
# packstack --gen-answer-file answer-file.txt
```

现在您已准备好编辑 `answer-file.txt`。此文件包含许多不同的选项。其中一些在表 2-1 中有所说明。

**表 2-1**

PackStack 选项

| 选项及示例 | 定义 |
| --- | --- |
| `CONFIG_<组件名称>_INSTALL=y` | 指定 `y` 以安装 OpenStack 组件。`<组件名称>` 可以是 `CINDER`、`GLANCE`、`NOVA`、`NEUTRON` 等；例如 `CONFIG_SWIFT_INSTALL=y`。 |
| `CONFIG_DEFAULT_PASSWORD=password` | 这是各处使用的默认密码（可被为单个服务或用户设置的密码覆盖）。 |
| `CONFIG_NTP_SERVERS=192.168.1.1,192.168.1.2` | 这是一个逗号分隔的 NTP 服务器列表。 |
| `CONFIG_CONTROLLER_HOST= 192.168.122.10` | 这是一个逗号分隔的服务器列表，用于安装控制器角色的特定 OpenStack 服务。 |
| `CONFIG_COMPUTE_HOSTS= 192.168.122.10` | 这是一个服务器列表，用于安装计算服务。 |
| `CONFIG_NETWORK_HOSTS= 192.168.122.10` | 这是一个服务器列表，用于安装网络服务。 |
| `CONFIG_AMQP_BACKEND=rabbitmq` | 这是用作 AMQP 代理的服务；通常为 `rabbitmq`。 |
| `CONFIG_AMQP_HOST= 192.168.122.10` | 这是用于安装 AMQP 服务的服务器 IP 地址。 |
| `CONFIG_AMQP_ENABLE_SSL=n` | 指定 `y` 为 AMQP 服务启用 SSL。 |
| `CONFIG_USE_EPEL=y` | 指定 `y` 以启用 EPEL 仓库（企业版 Linux 的额外软件包）。如果您使用 CentOS 或 Oracle Linux，则需要这样做。 |
| `CONFIG_KEYSTONE_ADMIN_PW=password` | 这是身份服务 `admin` 用户的密码。 |
| `CONFIG_KEYSTONE_DEMO_PW=password` | 这是身份服务 `demo` 用户的密码。 |
| `CONFIG_GLANCE_BACKEND=file` | 这是镜像服务的存储后端（控制其存储磁盘映像的方式）。有效选项为 `file` 或 `swift`。 |
| `CONFIG_CINDER_BACKEND=lvm` | 这是块存储服务的存储后端。有效选项为 `lvm`、`gluster`、`nfs`、`vmdk` 或 `netapp`。 |
| `CONFIG_CINDER_VOLUMES_CREATE=y` | 指定 `y` 以创建块存储卷组。PackStack 会在 `/var/lib/cinder` 中创建一个原始磁盘映像，并使用回环设备挂载它。 |
| `CONFIG_CINDER_VOLUMES_SIZE=20G` | 这是块存储卷组的大小。 |
| `CONFIG_NEUTRON_FWAAS=y` | 指定 `y` 以配置 OpenStack 网络的防火墙即服务（FWaaS）。 |
| `CONFIG_NEUTRON_VPNAAS=y` | 指定 `y` 以配置 OpenStack 网络的 VPN 即服务（VPNaaS）。 |
| `CONFIG_SAHARA_INSTALL=y` | 指定 `y` 以安装 OpenStack 数据处理服务（Sahara）。 |
| `CONFIG_HEAT_INSTALL=y` | 指定 `y` 以安装 OpenStack 编配服务（Heat）。 |
| `CONFIG_TROVE_INSTALL=n` | 指定 `y` 以安装 OpenStack 数据库服务（Trove）。 |
| `CONFIG_SWIFT_STORAGE_SIZE=2G` | 这是对象存储回环文件存储设备的大小。 |
| `CONFIG_PROVISION_DEMO=y` | 指定 `y` 以配置用于演示用途和测试。 |

最好至少更改以下选项。

```
CONFIG_DEFAULT_PASSWORD=password
CONFIG_KEYSTONE_ADMIN_PW=password
CONFIG_KEYSTONE_DEMO_PW=password
CONFIG_PROVISION_DEMO=y
```

您当然应该使用自己的密码替代 `password`。如果您想尝试 OpenStack 的编配服务 Heat，我建议您启用它。Heat 对于较新版本的 COA 考试并非必需，但您仍可在本书附录中找到相应的实验室练习。

```
CONFIG_HEAT_INSTALL=y
```

将您的主机指向外部 NTP 服务器也是明智之举，特别是如果您未来会添加额外节点。所有节点之间的时间必须同步。

```
CONFIG_NTP_SERVERS=
```

现在您已准备好运行 PackStack。

```
# packstack --answer-file answer-file.txt
```

您必须等待 PackStack 完成所有任务。这可能需要 10 到 20 分钟。在该工具运行时，它会报告每个阶段发生的情况。以下是一个示例。

欢迎使用 Packstack 安装工具
安装日志文件位于：`/var/tmp/packstack/20220711-154722-0ggeuec9/openstack-setup.log`
正在安装：
清理中                                              [ 完成 ]
发现 IP 协议版本                                   [ 完成 ]
设置 SSH 密钥                                      [ 完成 ]
...
应用 Puppet 清单                                   [ 完成 ]
最终处理                                           [ 完成 ]
**** 安装成功完成 ******
附加信息：
* 参数 `CONFIG_NEUTRON_L2_AGENT`：您选择了 OVN Neutron 后端。请注意，此后端不支持 VPNaaS 插件。将使用 Geneve 作为租户网络的封装方法。
* 时间同步安装已跳过。请注意，服务器实例上的时间不同步可能会导致某些 OpenStack 组件出现问题。
* 警告：NetworkManager 在 `192.168.122.10` 上处于活动状态。OpenStack 网络当前在启用了 Network Manager 服务的系统上无法正常工作。
* 文件 `/root/keystonerc_admin` 已在 OpenStack 客户端主机 `192.168.122.10` 上创建。要使用命令行工具，您需要加载该文件。
* 要访问 OpenStack 仪表板，请浏览至 `http://192.168.122.10/dashboard`。
请找到存储在您主目录 `keystonerc_admin` 中的登录凭据。
* 安装日志文件位于：`/var/tmp/packstack/20220711-154722-0ggeuec9/openstack-setup.log`
* 生成的清单文件位于：`/var/tmp/packstack/20220711-154722-0ggeuec9/manifests`

提示

如果您需要更新配置，可以使用选项 `-d` 重新运行 PackStack。

PackStack 日志输出包含 OpenStack 仪表板的 IP 地址和 URL，您可以使用 admin 或 demo 用户名及密码进行连接。

使用命令行时，您可以加载其中一个 RC 文件，`/root/keystonerc_admin` 或 `/root/keystonerc_demo`，并执行一些测试命令。例如，让我们获取虚拟机监控程序列表。

```
# source keystonerc_admin
# openstack hypervisor list
+----+---------------------+-----------------+----------------+-------+
| ID | Hypervisor Hostname | Hypervisor Type | Host IP        | State |
+----+---------------------+-----------------+----------------+-------+
|  1 | rdo.test.local      | QEMU            | 192.168.122.10 | up    |
+----+---------------------+-----------------+----------------+-------+
```

如果您有足够的资源用于额外的计算虚拟机，您可以在 PackStack 配置中添加一台服务器并重新运行安装。对于第二台新服务器，您可以重复为第一台服务器执行的一些步骤。

```
# dnf config-manager --enable crb
# dnf install -y centos-release-openstack-yoga
# dnf -y update
# reboot
# setenforce 0
```

并且，为了在重启后保持 SELinux 为宽松模式，您必须编辑 `/etc/sysconfig/selinux` 文件。

```
SELINUX=permissive
```

在您最初部署 PackStack 的第一台服务器上，您需要将第二台服务器的 IP 添加到 `CONFIG_COMPUTE_HOSTS` 配置参数中。

```
CONFIG_COMPUTE_HOSTS=,
```

确保密钥 `CONFIG_NETWORK_HOSTS` 存在并设置为第一台主机的 IP 地址。

在第一台服务器上再次运行 PackStack，并指定您修改过的应答文件。这次，系统还会要求您输入第二台服务器的 root 密码。

```
# packstack --answer-file answer-file.txt
Welcome to the Packstack setup utility
The installation log file is available at: /var/tmp/packstack/20220728-142909-5oau1d25/openstack-setup.log
Installing:
Clean Up                                             [ DONE ]
Discovering ip protocol version                      [ DONE ]
root@192.168.122.84's password: 
```

第二次运行后，确保您有两个计算节点。

```
# source keystonerc_admin
# openstack hypervisor list
+----+---------------------+-----------------+----------------+-------+
| ID | Hypervisor Hostname | Hypervisor Type | Host IP        | State |
+----+---------------------+-----------------+----------------+-------+
|  1 | rdo.test.local      | QEMU            | 192.168.122.10 | up    |
|  2 | rdo2.test.local     | QEMU            | 192.168.122.84 | up    |
+----+---------------------+-----------------+----------------+-------+
```

### 使用 MicroStack 安装 Ubuntu OpenStack

MicroStack (`https://microstack.run/`) 允许您创建一个 OpenStack 测试实验室。它是一个基于 snap 工具 (`https://snapcraft.io/`) 的 Canonical 项目。MicroStack 可在单台机器上快速安装 OpenStack。支持的服务包括 Glance、Horizon、Keystone、Neutron（使用 OVN）和 Nova。

注意

您无法使用 MicroStack 运行本书中的所有实验！对于本书中的 Cinder、Swift 和 Heat 示例，您必须使用其他选项。

安装步骤仅包括安装一个 MicroStack snap。

```
user@microstack:~$ sudo snap install microstack --beta
[sudo] password for user:
microstack (beta) ussuri from Canonical✓ installed
```

下一步是初始化。它会自动部署、配置并启动 OpenStack 服务。

# sudo microstack init --auto --control
...
2022-07-17 16:09:48,508 - microstack_init - INFO - Adding cirros image ...
2022-07-17 16:09:51,217 - microstack_init - INFO - Creating security group rules ...
2022-07-17 16:09:59,982 - microstack_init - INFO - Configuring the Cinder services...
2022-07-17 16:10:50,669 - microstack_init - INFO - Running Cinder DB migrations...
2022-07-17 16:11:04,620 - microstack_init - INFO - restarting libvirt and virtlogd ...
2022-07-17 16:11:30,231 - microstack_init - INFO - Complete. Marked microstack as initialized!

为了更好的可用性，为 `microstack.openstack` 命令添加一个别名。

```
user@microstack:~$ sudo snap alias microstack.openstack openstack
[sudo] password for user:
Added:
- microstack.openstack as openstack
```

现在您可以运行一些 OpenStack 命令了。

```
user@microstack:~$ openstack hypervisor list
+----+---------------------+-----------------+-----------------+-------+
| ID | Hypervisor Hostname | Hypervisor Type | Host IP         | State |
+----+---------------------+-----------------+-----------------+-------+
|  1 | microstack          | QEMU            | 192.168.122.100 | up    |
+----+---------------------+-----------------+-----------------+-------+
```

## 总结

本章讨论了为准备 Certified OpenStack Administrator 考试而安装虚拟实验室的步骤。您可以选择 DevStack、PackStack 或 MicroStack 工具进行此安装。

下一章将深入探讨 OpenStack API。