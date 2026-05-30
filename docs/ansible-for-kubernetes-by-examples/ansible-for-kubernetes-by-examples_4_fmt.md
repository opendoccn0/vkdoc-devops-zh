# Ansible 语言代码

Ansible 是一种 IT 自动化工具，可实现基础设施即代码（IaC）。Michael DeHaan 发起了 Ansible 项目。Ansible 的第一个版本于 2012 年 2 月 20 日公开发布。Michael 从他编写过的几个工具以及当时配置管理状态的实践经验中汲取了灵感。Ansible 的一些独特属性，例如其基于模块的架构和无代理方法，迅速引起了开源世界的关注。其徽章让人联想到《星际迷航》中用于星际间即时通讯的通讯器设备。

## 什么是 Ansible？

Ansible 被归类为基础设施自动化工具；它允许你快速自动化系统管理员任务。基础设施即代码通过机器可读的定义文件来管理和提供计算机数据中心，而不是通过物理硬件配置或交互式配置工具。使用 Ansible，你可以在本地和知名的公共云提供商上部署你的基础设施即代码。

Ansible 用于在全球组织中应用 DevOps 原则。DevOps 是一组结合了软件开发（Dev）和 IT 运营（Ops）的实践。由于 DevOps 是一种跨职能的工作模式，实践该方法的人会使用不同的工具（称为“工具链”），而不是单一的工具。这些工具链属于一个或多个类别，反映了开发和交付流程的关键方面。

以下是使用 Ansible 的六大好处（且不仅限于此）：

* **简单**：代码使用 YAML 语言编写，这是一种人类可读的数据序列化语言。它广为人知且易于学习；常用于配置文件以及需要存储或传输数据的应用程序中。
* **强大**：Ansible 在配置管理、工作流编排和应用程序部署方面经过了严格的测试和实战检验，非常健壮。
* **跨平台**：Ansible 是无代理的，这意味着它支持所有主流操作系统，以及物理、虚拟、云和网络提供商。
* **与现有工具协同工作**：Ansible 可以与现有工具协同工作，从而轻松实现当前环境的同质化。
* **开箱即用**：Ansible 捆绑了许多模块，用于自动化最常见的任务。
* **社区驱动**：Ansible 每月下载量超过 25 万次，平均有 3500 名贡献者，IRC 上有超过 1200 名用户。

通过使用额外的资源和插件，可以轻松扩展 Ansible。最常用的分发方式是通过采用标准化格式的 Ansible 集合。超过 750 个模块包括用于集群、执行命令、加密、数据库、管理文件和目录、身份管理、清单、消息传递、监控、网络工具、网络、通知、打包、远程管理、源代码控制和版本管理、存储、系统、实用工具、Web 基础设施以及与 Windows 操作系统交互的云模块。

Ansible 的三个主要用例是资源调配、配置管理和应用程序部署。使用这项技术后，你可能会想出更多的用法！

## 资源调配

*资源调配*是搭建 IT 基础设施的过程：所有系统管理员都深知管理统一机器集群的重要性。有些人仍依赖软件来创建工作站镜像，但这存在一个缺陷——使用镜像技术时，你只是在特定时间点给机器拍了个快照。由于现代系统涉及关键激活机制或需要更新最新安全补丁，你必须每次都重新安装软件。`Ansible` 在自动化这一流程方面非常强大。

## 配置管理

*配置管理*是将系统和软件维持在所需且一致状态的过程。它能维护一个最新且一致的机器集群，包括协调滚动更新和安排停机时间。借助 `Ansible`，你可以验证受管主机的状态，并对其中一小部分主机执行操作。针对最常见的用例，有大量可用的模块可用，更不用说检查你的集群是否符合国际标准并应用解决方案这一典型用例了。

## 应用部署

*应用部署*是在测试、预发布和生产环境之间发布软件的过程。例如，`Ansible` 可以自动化你的 Web 应用的持续集成/交付工作流管线。你的 DevOps 团队一定会非常满意！

## Ansible 开源版与商业版选择

`Ansible` 是一个由社区驱动的项目，创新迭代迅速。它是开源软件，仅提供命令行工具。

`Ansible Inc.`（最初名为 `AnsibleWorks Inc.`）是 `Ansible` 项目创始人 `Michael DeHaan` 为支持和赞助该项目而成立的公司。2015 年 10 月，`Red Hat` 收购了 `Ansible Inc.`，并将其评估为一种“强大的 IT 自动化解决方案”，旨在帮助企业实现无障碍的 IT 运作。自 2016 年起，*AnsibleFest* 成为 `Ansible` 用户和贡献者社区的年度会议；此前几届分别在欧洲和美国举办。自 2023 年起，该活动成为每年五月举行的 `Red Hat Summit` 主活动的一部分。

`Red Hat Ansible Automation Platform` 是由 `Red Hat` 设计的商业框架。你可以通过 Web 用户界面、API、命令行界面和 `Ansible` 集合进行交互。它提供配置管理（CM）、CM 工具、图形用户界面、基于角色的访问控制（RBAC）以及第三方认证和集成，用于管理你的基础设施。`Red Hat Ansible Automation Controller` 之前名为 `Ansible Tower`。`Red Hat Ansible Automation Platform` 包含大量产品，如 `Ansible Automation Controller`、`Automation Hub`、`Automation Analytics` 等。

企业需要更多服务和一些稳定版本。例如，他们需要支持服务等级协议（SLA）。`Red Hat` 在 `Ansible Tower` 品牌下（现已更名为 `Ansible Automation Controller`）向企业提供这项服务。

`Ansible Tower` 是一个 REST API、Web 服务和基于 Web 的控制台，旨在让 `Ansible` 对拥有不同技术水平和技能组合成员的 IT 团队更易用。它是自动化任务的中心枢纽。`Tower` 是 `Red Hat Inc.` 支持的商业产品，但源于上游开源项目 `AWX`，后者自 2017 年 9 月起一直是开源项目。

`Red Hat` 维护着 `Ansible Core`（原名 `Ansible Engine`），明确意图是用于开源社区和作为企业 IT 平台。借助 `Ansible Core`，组织能够以经过加固的企业级方式，获取底层 `Ansible` 技术所提供的工具和创新。

## Ansible 架构

`Ansible` 通常需要两个或更多主机——一个执行自动化任务，称为 *Ansible 控制节点*；一个（或多个）接收操作，称为 *目标节点*。图 \[2-1\] 展示了其架构。

![Ansible 架构图]

**图 2-1** Ansible 架构

`Ansible 控制节点` 指挥自动化任务，并且实际上需要在其中完整安装 `Ansible`。`Ansible 目标节点` 只需要一个有效的登录凭据即可连接。

`Ansible 控制节点` 通常使用 `Ansible Playbook` 和 `清单文件`（参见图 \[2-2\]）来执行任务。`Ansible Playbook` 是自动化蓝图，包含对目标主机执行任务的逐步清单。

![Ansible 剧本和清单文件示意图]

**图 2-2** Ansible 剧本和清单文件

`Ansible Playbook` 使用 `YAML` 语言编写，因此易于编写且人类可读。

`Ansible 清单文件` 是采用 `INI`、`YAML` 或 `JSON` 格式的目标主机列表。为简单起见，你可以使用通用名称对主机进行分组。这样，你可以轻松指定要执行的组名。

下一节将介绍如何在最常见的操作系统上为 `Ansible` 安装和配置控制节点。

## UNIX 目标节点

你可以在以下 UNIX 目标节点中配置 `Ansible`：Linux 发行版、macOS 和 UNIX（`FreeBSD`、`OpenBSD` 等），如图 \[2-3\] 所示。

![UNIX 目标节点图]

**图 2-3** Ansible UNIX 目标节点

受支持的 `目标节点` 包括所有当前发布的兼容 UNIX 的桌面和服务器。

`Ansible` 只需要安装 `OpenSSH` 和 `Python`。`OpenSSH` 用于连接和一个登录用户。强烈建议使用 SSH 密钥而不是密码。目标节点上的本地 `Python` 解释器将执行 `Ansible` 命令。

## Windows 目标节点

支持的 Windows 目标节点涵盖所有现代 Windows 桌面版和服务器版。在编写本书时，该列表包含 Windows 7、8.1、10 和 11 以及 Windows Server 2008、2008 R2、2012、2012 R2、2016、2019 和 2022，但 Windows 支持具有前瞻性。参见图 2-4。

![](img/541143_1_En_2_Fig4_HTML.png)

流程图展示了通过 `w i`、`n r`、`m` 连接到 Windows 和 Windows Server 的 Ansible 控制节点。

**图 2-4** Ansible Windows 目标节点

Windows 主机需要 PowerShell 3.0 或更新版本以及 .NET 4.0 或更高版本。你只需要升级旧的 Windows 7 和 Windows Server 2008 节点。

WinRM 监听器负责在 Ansible 控制节点和目标节点之间接收并执行命令。Ansible 2.8 为 Windows 10+ 客户端和 Windows Server 2019+ 的 Windows 托管节点添加了实验性的 SSH 连接。

更简单、更直接的配置是使用带基本身份验证的 WinRM 连接方法。

你可以指定更高级的身份验证方法：基本、证书、NTLM、Kerberos 和 CredSSP。你可以对本地用户账户、Active Directory 账户、凭据委派和 HTTP 加密执行此操作，如表 2-1 所示。

**表 2-1** WinRM 身份验证方法

| 选项 | 本地账户 | Active Directory 账户 | 凭据委派 | HTTP 加密 |
| --- | --- | --- | --- | --- |
| 基本 | 是 | 否 | 否 | 否 |
| 证书 | 是 | 否 | 否 | 否 |
| Kerberos | 否 | 是 | 是 | 是 |
| NTLM | 是 | 是 | 否 | 是 |
| CredSSP | 是 | 是 | 是 | 是 |

基本身份验证是最简单的验证选项，但也是最不安全的，因为它通过 base64 编码加密传输密码。

以下示例展示了 Ansible Inventory 中为基本身份验证配置的 WinRM 主机变量：

```
ansible_connection: winrm
ansible_winrm_transport: basic
ansible_user: LocalUsername
ansible_password: Password
```

WinRM 证书身份验证使用 PEM 格式的证书作为公钥/私钥对。以下示例展示了如何在 Ansible Inventory 中为证书身份验证配置 WinRM 主机变量：

```
ansible_connection: winrm
ansible_winrm_transport: certificate
ansible_winrm_cert_pem: /path/to/certificate/public/key.pem
ansible_winrm_cert_key_pem: /path/to/certificate/private/key.pem
```

对于所有其他安装方案和详尽配置细节，请参考 Ansible 官方网站上的文档：[`https://docs.ansible.com/`](https://docs.ansible.com/)。

### Ansible 安装

Ansible 软件包必须仅安装在 Ansible 控制节点上（参见图 2-5）。Ansible 适用于多种现代操作系统。你可以在多种 UNIX 操作系统中配置 Ansible 控制节点：Linux 发行版、macOS、UNIX（FreeBSD、OpenBSD 等）。

![](img/541143_1_En_2_Fig5_HTML.png)

框图显示了一个带有软件包的 Ansible 控制节点。

**图 2-5** Ansible 控制节点

支持的控制节点包括当前的 UNIX 兼容桌面版和服务器版。

Ansible 工程团队发布了一个名为 `ansible-core` 的极简语言和运行时（在 2.10 版本中称为 `ansible-base`），而 Ansible 社区团队则有一个名为 `ansible` 的社区软件包。

选择符合你特定需求或你操作系统中可用的 Ansible 风格和版本。

Ansible Core（`ansible-core` 软件包）主要面向那些只想安装基本 Ansible 语言和运行时，并额外添加任意 Ansible Collection 的开发者与用户。它仅包含 `ansible.builtin` 模块和插件，允许安装其他 Ansible Collection。Ansible Core 类似于不含任何内容的 Ansible 2.9；其内容已迁移到外部 Collection，因此磁盘上的软件包更小。在编写本书时，Ansible Core 当前的发布周期为每年两个主要版本。

`ansible` 社区软件包包含 Ansible Core 以及 85 多个社区精选的 Collection，这些 Collection 包含数千个模块和插件。它在磁盘上以更大的软件包形式重现并扩展了 Ansible 2.9 中包含的功能。在编写本书时，Ansible 社区软件包当前的发布周期为每年两个主要版本，其灵活的发布周期紧随 `ansible-core` 软件包的发布。

安装 Ansible 最简单的方式是在包管理器中安装 `ansible` 或 `ansible-core`，或者使用 Python 的 `pip` 工具。

在 Red Hat Enterprise Linux、Fedora、CentOS、Rocky Linux、Alma Linux、Oracle Linux 或 Amazon Linux 系统上，使用以下命令（需要 root 权限）安装 Ansible：

```
yum install ansible
```

在 Debian 和 Ubuntu Linux 系统上，使用此命令（需要 root 权限，通常使用 `sudo`）：

```
apt-get install ansible
```

PyPI 是最大的 Python 模块存档，你可以使用流行的 `pip` 命令行工具与其交互。使用 `pip` 命令行工具，你可以从 PyPI 网站下载并将最新版本安装到你的系统上。系统管理员通常配置一个 Python 虚拟环境，以便将 Ansible 安装及其可能需要的附加组件（例如 roles 和 collection）所需的库与系统库分离开。

使用 Python `pip` 工具，你可以通过以下命令安装 Ansible（根据你的环境，可能需要或不需要 root 权限）：

```
pip install ansible
```

`pip` 工具在许多操作系统中都可以在 `python-pip` 或 `python3-pip` 系统包中找到。Python 3 有一些变体可用：`pip3` 或特定版本的 Python，例如 Python 3.10：`pip3.10`。

在系统上成功安装 Ansible 后，你可以使用 `ansible --version` 命令来检查系统上 Ansible 的当前版本，当然，也可以检查安装是否成功。

`ansible --version` 命令输出的第一行显示了已安装的 Ansible 的完整版本：

```
ansible [core 2.13.4]
```

用 Ansible 的行话来说，完整的版本号解读为 2.13.4，其中 2 是主版本号，13 是次版本号，4 是修订号。

### Ansible 入门

在本节中，你将学习如何针对一组主机执行简单的 Ansible 临时命令。

#### 运行你的第一条 Ansible 临时命令

每条命令都由 `ansible` 命令行工具执行（该工具在你系统上随 Ansible 一同安装）。尝试运行 Ansible 的 `ping` 命令。在 Ansible 术语中，一个命令被称为一个 *模块*。其目的是测试控制节点和目标节点之间的连接。

预期的结果是在屏幕上打印信息 `"ping: pong"`。如果你看到这条信息，说明连接成功，并且 Ansible 代码执行顺利。当连接不成功时，屏幕上会显示一条错误信息。

运行 `ping` 命令后的预期输出如下所示：

```
$ ansible localhost -m ping
localhost | SUCCESS => {
"changed": false,
"ping": "pong"
}
```

有时，你需要以 root 用户或管理员的身份执行命令。Ansible 集成了适当的权限提升机制。

向命令行添加额外参数，可以让你指定连接用户 `devops`，并通过 `sudo` 机制（默认）表明你需要 `root` 权限。

```
ansible localhost -m ping -u devops --become
```

此命令以 `root` 用户的权限执行，并提供 `sudo` 密码。你必须验证系统的配置和策略，以便当前用户能够执行 `sudo` 命令。这是执行后的结果。某些模块对普通用户和 `root` 用户会产生不同的结果。`ping` 模块的结果相同，但安装软件包或执行系统级配置的模块会有不同的结果。

#### 创建基础清单

每次执行都需要一个目标主机列表。Ansible 需要知道执行操作的目标节点。你可以在命令行中通过清单文件指定目标主机列表。清单是默认 Ansible 清单文件中的一个简单目标主机列表。如果在命令行中未指定 Ansible 清单，Ansible 会依赖默认的 `/etc/ansible/hosts` 文件。它只是一个包含主机名或 IP 地址列表的文本文件，遵循 INI 格式。

清单文件存储了目标节点的列表。例如，你可以只指定一个名为`localhost`的主机，其内容如下所示：

```
localhost anisble_connection=local
web1.example.com ansible_connection=ssh ansible_user=devops ansible_ssh_private_key_file=~/.ssh/id_rsa
```

此清单中有两个主机。第一个是`localhost`，因此你可以针对控制节点执行自动化操作；另一个主机是`web1.example.com`，使用用户名`devops`，通过SSH连接，并使用密钥文件`~/.ssh/id_rsa`。

## Ansible 代码语言

Ansible 是一种声明式语言，这意味着它关注的是执行的结果，而非像传统编程语言那样关注实现结果的步骤。当你想要执行多个命令（例如在 Ansible 临时命令中那样）时，代码会被组织成 Ansible Playbook。

Ansible 并不是一种完整的计算机编程语言，而是为每个代码段依赖于多种常见的计算机编程语句。每个任务在条件满足时按顺序执行并进行迭代，并使用模块结构。可以把模块想象成自动化的乐高蓝图；它们可以根据需要组合起来，以实现出色的结果。某些模块的一个重要特性是*幂等性*，这意味着仅在必要时才对目标主机执行某些操作，并在不必要时跳过执行。

Ansible 底层依赖于 Python 语言，因此它拥有极其丰富的库和工具。Ansible 语言称为*Playbook*，使用 YAML 编写，并利用了许多 Jinja2 函数和过滤器。

Ansible 可以通过插件进行扩展，这些插件可以扩展并推动与许多云提供商以及更多功能、模块等的集成。Ansible 非常强调代码复用，分发和消费 Ansible 代码的标准方式是使用 Ansible Roles 和 Ansible Collections。

### Ansible 清单

Ansible 清单是目标 Ansible 自动化的受管主机列表。你还可以将清单组织成组或模式，以便选择主机或组。

`ansible-inventory`命令行工具包含在每个 Ansible 安装中，其目的是显示当前的 Ansible 清单信息。它对于验证 Ansible 清单的当前状态非常有用。它支持 INI、YAML 和 JSON 格式的 Ansible Vault 和 Ansible 清单。你可以使用`--help`获取完整的参数列表。一个方便的功能是使用`--list`参数以列表形式显示主机，或使用`--graph`参数以树形视图显示。

INI 清单是最简单的清单类型。你可以插入所有目标主机或 IP 地址。清单的默认位置是`/etc/ansible/hosts`，但大多数命令行工具都接受使用`-i`参数指定的自定义路径。

此外，还可以在其中定义多个组，在 INI 格式中，用方括号`[group]`指定组名；在 YAML 格式中，则放在`children`节点下。显然，主机可以在同一个清单中属于多个组。

特殊关键字`all`包含清单中的所有主机。唯一的例外是`localhost`，你需要显式指定它。`all`关键字很重要，它会针对你的所有 Ansible 示例清单。

一个特殊的主机是`localhost`。你有时可能希望将本地机器作为目标来执行 Ansible 代码。你可以通过指定`ansible_connection`属性为`"local"`来实现这一点。默认情况下，Ansible 假定对任何目标节点都应使用 SSH 连接；通过这种方式，你可以强制它改用本地连接。

#### INI 清单

最直接的 Ansible 清单格式是 INI。INI 格式已经存在多年，在 Windows 和 Linux 配置文件中非常流行。INI 清单文件内部可以包含一些`name=value`字段。显然，`name`是属性名称，`value`是属性值。清单 2-1 中的示例展示了一个未分组的主机`bastion.example.com`，以及`[web]`组内的两个主机`web1.example.com`和`web2.example.com`。

```
bastion.example.com ansible_user=ansible
[web]
web[1:2].example.com
[web:vars]
ansible_user=devops
清单 2-1
example.ini 文件
```

你可以直接使用主机名或额外的`[web]`组来指定目标主机。请注意，此示例在方括号内指定了一个范围的主机名，通过数字和字母的交替来指定第一个和最后一个元素。

你还可以为每个主机指定一些变量。这个示例场景很常见，因为它为不同的主机定义了不同的连接方式。例如，对 localhost 使用本地连接，而对所有其他主机使用默认的 SSH 连接。对于每个主机，你可以自定义登录用户。此示例对`bastion.example.com`使用了`ansible`用户，对`web1.example.com`和`web2.example.com`使用了`devops`用户。你可能希望将主机变量移动到`host_vars/bastion.example.com`文件中，该文件包含主机`bastion.example.com`的变量。类似地，你可以将组变量存储在`group_vars/web`文件中，该文件包含 web 组的变量。

#### YAML 清单

YAML 格式是一种简单易读的格式，常用于替代 INI 格式编写 Ansible 清单。在此格式中，每一行的缩进都至关重要。主机或 IP 地址列表从根`all`节点开始。每个主机都必须位于`hosts`字段下。你可以在`children`关键字下指定组。

与`example-ini`清单等效的 YAML 表达方式如清单 2-2 所示。

```
all:
  hosts:
    bastion.example.com:
      vars:
        ansible_user: ansible
  children:
    web:
      hosts:
        web1.example.com
        web2.example.com
      vars:
        ansible_user: devops
清单 2-2
example.yaml 文件
```

YAML 清单与 INI 格式完全等效。如你所见，你可以指定组名、该组下的部分主机以及一些主机变量和组变量。

### Ansible Playbook

Ansible Playbook 是一组要针对清单执行的剧本。代码采用 YAML 文本语法格式编写，使得文件易于编写且可读性强。每个 YAML 文件以三个破折号（`---`）开头，以三个点（`...`）结尾。三个点（`...`）通常可以省略。请务必注意缩进；大多数情况下，缩进不正确是导致故障的原因。你可以使用井号（`#`）进行注释，这与许多编程语言中的用法相同。

Ansible 使用大量字符串变量；你可以直接指定值，也可以使用单引号或双引号。我们建议*通常*使用双引号。使用竖线（`|`）可以定义多行字符串，该字符串会保留换行符；使用大于号（`>`）则不会保留。

本书中的第一个 Ansible Playbook 会在屏幕上显示一条简单的`"Hi"`消息。清单 2-3 展示了完整的 Ansible 代码。

```
- name: Hi example
  hosts: all
  tasks:
    - name: Hi message
      ansible.builtin.debug:
        msg: "Hi!"
...
清单 2-3
hi.yml 文件
```

以下是对`hi.yml`Ansible Playbook 的逐行解释：

1.  YAML 文件开始（`---`）

2.  剧本名称（`"Hi example"`）

3.  执行的目标主机（清单中的`all`）

4.  任务开始

5.  第一个任务命名为`Hi message`

6.  `ansible.builtin.debug`模块在屏幕上显示消息

7.  `debug`模块的`msg`参数是你要显示的消息

8.  文件结束（`...`）

你可以使用每个 Ansible 安装中都包含的`ansible-playbook`命令行工具来执行此代码。完整的命令需要在其后指定剧本名称，如图 2-6 所示。

![](img/541143_1_En_2_Fig6_HTML.png)

该框图展示了 Ansible 控制器、剧本、清单、客户机操作系统剧本、类型 1 原生、连接以及虚拟机管理程序目标主机。

图 2-6

ansible-playbook 流程

```
$ ansible-playbook hi.yml
```

执行后在屏幕上显示 “Hi” 消息，并显示执行状态为 OK。Ansible playbook 可以包含多个针对不同主机的剧本，例如，执行不同的任务。

一种良好的安全实践是尽可能以标准用户权限执行代码。然而，某些操作仅在根/管理员权限级别下才可能完成。Ansible 内置了在两种用户（通常是普通用户和管理员用户）之间切换的能力，并支持许多最流行的权限提升系统。

你可以使用以下 Ansible 语句在 Ansible Playbook 中启用权限提升：

*   `become` 指定需要进行权限提升
*   `become_method` 选择提升方法
*   `become_user` 指定目标用户（默认为 `root`）

清单 2-4 中所示的 Ansible playbook 会安装流行的 `fail2ban` 程序，首先以普通用户身份访问目标主机，然后切换到 root 用户。

```yaml
- name: install fail2ban
  hosts: all
  become: true
  become_method: sudo
  become_user: root
  tasks:
    - name: install fail2ban
      ansible.builtin.apt:
        name: fail2ban
        status: present
        update_cache: true
```

清单 2-4 `fail2ban.yml` 文件

`ansible-playbook` 命令的 `--check` 参数允许你在目标节点上执行只读操作，通常用作该剧本的空运行。

Ansible 没有完善的调试系统，但你可以将 Ansible `debug` 模块与详细程度参数（1-4）结合使用。`debug` 模块允许你在执行期间在屏幕上打印文本，并且你可以指定每条消息的 `verbosity` 参数。`ansible-playbook` 命令的 `verbosity` 参数通过 `-v`（1 级）、`-vv`（2 级）、`-vvv`（3 级）和 `-vvvv`（4 级）来表示。

#### Ansible 变量

与每种编程语言一样，变量允许你使代码在未来可重用。以下是 Ansible 语言中可用的变量：

*   用户定义的变量
*   额外变量
*   主机和组变量（请参阅前面的 Ansible 清单部分）
*   注册变量

用户定义的变量使用 `vars` 语句声明，后跟每个变量及其值的列表。变量类型与 Python 中的相同：字符串、数字、布尔值、列表、字典等。你可以通过在双大括号内指定 `名称` 来在 Ansible playbook 的任何部分检索变量值，例如：`{{ name }}`。

额外变量是一种从命令行传递值的方法。当你尝试将 Ansible 集成到当前工具链中，或者只是想从命令行参数化你的剧本时，这非常有用。它会覆盖你的 Ansible Playbook 中与 `ansible-playbook` 命令的 `-e` 参数相关的任何值。

当你想要指定适用于多个对象的某些属性时，数组变量非常有用。例如，清单 2-5 包含了一些汽车及其属性。

```yaml
cars:
  bmw:
    model: M1
    fuel: petrol
  tesla:
    model: Model S
    fuel: electric
```

清单 2-5 变量数组片段

你可以像在 Python 中一样，使用点（`.`）或中括号 `[]` 表示法来访问每个属性。例如，`cars.bmw.fuel` 和 `cars[bmw][fuel]` 都指向值 `petrol`。

注册变量将任何命令的输出保存在注册变量中。当你想要将一个模块的输出与另一个模块的输出结合起来时，这非常有用。

#### Ansible 过滤器

你可以使用 Ansible 过滤器对 Ansible 变量执行一些更改。这些是源自 Jinja2 过滤器的原生函数。它们扩展了 Ansible 语言的功能。Ansible 过滤器在变量层面操作数据。最常见的过滤器如下：

*   分配默认必需值：`{{ variable_name | default(5) }}`
*   使变量可选：`{{ variable_name | default(omit) }}`
*   分配三元值：`{{ status | ternary('restart', 'continue') }}`
*   管理数据类型：`{{ variable_name | items2dict }}`
*   将数据格式化为 JSON 和 YAML：`{{ variable_name | to_json }}` 或 `{{ variable_name | to_nice_yaml }}`
*   使用正则表达式：`{{ "ansible" | regex_replace('^.', 'A') }}`

## 条件语句

与所有编程语言一样，条件语句使开发者能够检查条件并相应地改变程序行为。在 Ansible 中，条件语句的形式是 `when` 语句。

`when` 语句根据以下内容的布尔运算结果，来决定任务是否执行：

- 使用括号 `()` 的复杂表达式
- 比较运算符 `==`、`>=`、`<=`、`!=`
- Ansible 事实（`ansible_facts['os_family'] == "Debian"`）

清单 2-6 中的示例在变量 `reload_ssh` 为 `true` 时重新加载 ssh 服务。

```yaml
- name: ssh reload
  hosts: all
  vars:
    reload_ssh: false
  tasks:
    - name: reload ssh
      ansible.builtin.service:
        name: nginx
        state: reloaded
      when: reload_ssh
```

清单 2-6：`reload_ssh.yml` 文件

运行该代码时，对于语句结果为 `false` 的任务，会生成一个 `skipped`（跳过）状态。当你将变量 `reload_ssh` 切换为 `true` 时，该任务状态将变为已执行。

### 处理器

Ansible 处理器是一种特殊的条件语句，仅当第一个任务报告状态变更时才会执行操作。处理器仅在前一个任务报告 `changed`（已变更）状态时执行。如果前一个任务报告的状态为 `ok`（正常），则处理器不会执行。

在清单 2-7 中，仅当检测到变更时，处理器代码才会执行。请注意，`notify` 语句指明了要运行的处理器名称。此剧本会检查所有主机上 HTTPD Web 服务器的最新版本；如果有可用更新，`yum` 模块将执行升级并在屏幕上显示消息。如果无需升级，则不会执行处理器代码。

```yaml
- name: handler demo
  hosts: all
  become: true
  tasks:
    - name: latest package
      ansible.builtin.yum:
        name: httpd
        state: latest
      notify: httpd update
  handlers:
    - name: httpd update
      ansible.builtin.debug:
        msg: "Webserver updated!"
```

清单 2-7：`httpd.yml` 文件

### 循环

计算机擅长执行重复性任务。循环语句可在 Ansible Playbook 中自动化重复性任务。循环变量 `item` 在迭代过程中可用，用于表示每次迭代中的当前值。

以下是最常用的 Ansible 循环语句：

- `loop`：`loop` 语句被添加到任务中，其值是一个列表，任务将对该列表中的每一项进行迭代。
- `with_items` 语句：与 `loop` 类似，用于简单列表、字符串列表或哈希/字典列表。如果提供的是列表的列表，则会将其扁平化。
- `with_file` 语句：此关键字需要一个控制节点文件名列表。循环变量 `item` 保存文件内容。
- `with_sequence` 语句：此关键字需要参数，用于生成基于数字序列的值列表。
- `with_fileglob` 语句：此语句用于列出与模式匹配的文件。例如，你可以指定 `*.txt` 参数来列出目标节点上所有扩展名为 `txt` 的文件，如清单 2-8 所示。

```yaml
- name: Check services
  hosts: all
  tasks:
    - name: services running
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
      loop:
        - apache2
        - sshd
```

```
*清单 2-8：`checkservices.yml` 文件*

此示例向你展示了如何遍历一个元素列表，并将其作为单个项传递给 `service` 模块，使用 `loop` 这个 Ansible 语句逐一处理。

### Ansible 事实

与远程系统相关的变量被称为 *facts（事实）*。它们非常强大，因为你可以获取当前主机、操作系统、使用的发行版、IP 地址、网络配置、存储配置等的全面信息。利用 Ansible 事实，你可以将一个系统的行为或状态用作其他系统的配置。

请注意，这需要在 `Play` 部分启用 `gather_facts`（请参见清单 2-9）。`gather_facts` 变量默认是启用的，它会在每次 Ansible Playbook 执行开始时添加一个额外的“事实收集”任务。当你不想从目标机器获取任何 Ansible 事实并在 Ansible Playbook 中使用它们时，可以使用 `gather_facts: false` 语句禁用它。在 Ansible Playbook 中显式声明 `gather_facts` 变量是一个好习惯。

```yaml
- name: print facts
  hosts: all
  gather_facts: true
  tasks:
    - name: print facts
      ansible.builtin.debug:
        var: ansible_facts
```

*清单 2-9：`facts.yml` 文件*

`facts.yml` 剧本会打印目标系统的所有 Ansible 事实。例如，`ansible_date_time` 事实会在屏幕上显示当前日期和时间。

### Ansible 魔术变量

魔术变量是 Ansible 的内部变量，在某些情况下会很有用。以下是最常见的五个魔术变量：

- `hostvars`：访问为任何主机定义的变量
- `groups`：列出清单中的所有组
- `group_names`：列出当前主机所属的组
- `inventory_hostname`：在清单中配置的主机名
- `ansible_version`：Ansible 版本信息

完整的列表和用法请参阅 Ansible 手册。

### Ansible Vault

Ansible Vault 允许你存储加密的变量和文件，然后在 Playbook 或角色中通过指定密码来使用它们。在最新版本的 Ansible 中，AES 256 加密算法以强加密方式保护文件。你可以通过在终端中使用 `ansible-vault` 命令来管理 Ansible vault，该命令在所有 Ansible 安装中都包含。

创建一个新的 Ansible Vault 非常简单：

```
$ ansible-vault create secret.yml
```

你可以通过在任何 Ansible Playbook 的命令行中指定 `--vault-id @prompt` 参数来使用 Ansible Vault。

### Ansible 模板

Ansible 模板有助于将变量值应用到配置文件中。Ansible 模板利用 Jinja2 编程语言和 Ansible 内置的模板模块（`template module`）来工作。

清单 2-10 中所示的示例使用 `example` 变量的值填充 `hi.txt.j2` 模板，并将其保存到 `/tmp/hi.txt` 文件中。

```jinja
{{ example }}
```

*清单 2-10：`templates/hi.txt.j2` 文件*

```yaml
- name: template demo
  hosts: all
  vars:
    example: Hi
  tasks:
    - name: apply template
      ansible.builtin.template:
        src: templates/hi.txt.j2
        dest: /tmp/hi.txt
```

*清单 2-11：`template.yml` 文件*

结果是一个包含以下内容的文件：

```
Hi
```

#### Ansible 插件

插件将 Ansible 的功能扩展到更多的服务和应用程序领域。每个 Ansible 插件都在 Ansible 控制节点上执行。Ansible 插件类型的完整列表包括以下内容：

- `action`：在模块执行前在后台执行
- `become`：扩展权限提升系统
- `cache`：缓冲收集的事实或清单源数据
- `callback`：在响应事件时扩展行为
- `connection`：扩展连接到目标主机的可能性
- `docs`：用于记录多个插件或模块通用参数的片段
- `filter`：数据操作——提取值、转换数据类型和格式、执行数学计算、拆分和连接字符串、插入日期和时间等
- `httpapi`：与远程设备的基于 HTTP 的 API 交互
- `inventory`：Ansible 目标主机的数据源
- `lookup`：对 Jinja2 模板语言的扩展
- `module`：最常见、基础的 Ansible 插件
- `module_utils`：帮助编写 Ansible 模块的工具
- `shell`：扩展 Ansible 执行任务的方式
- `strategy`：控制剧本执行的流程
- `test`：评估表达式并返回 `true` 或 `false`
- `vars`：向 Ansible 添加变量数据

某些插件类型特定于 Ansible for Network 用例：

- `cliconf`：网络设备的 CLI 接口
- `netconf`：网络设备的接口
- `terminal`：初始化网络设备的 SSH shell

有关更多详细信息，请参考官方“Ansible 使用插件”指南。最常用的是 `lookup` 插件，它允许您扩展 Jinja2，以便在剧本中从外部源访问数据。

著名的 Ansible `lookup` 插件用例包括以下内容：

- 从 Windows INI 样式文件读取（`ini`）
- 从 CSV 文件读取（`csvfile`）
- 监听匹配 shell 表达式的文件（`fileglob`）
- 从标准输出读取行（`lines`）
- 生成随机密码（`password`）
- 从 UNIX 管道读取（`pipe`）
- 通过 HTTP 或 HTTPS 从 URL 返回内容（`url`）

### Ansible 角色

Ansible 角色为 Ansible 实现了代码重用，创建了一种分发剧本代码的标准格式。标准结构将 Ansible 剧本的语句拆分为本地文件系统中的文件夹。

您可以使用每个 Ansible 安装中都包含的 `ansible-galaxy` 命令行工具来管理 Ansible 的角色。

首先，使用 `ansible-galaxy` 命令和以下参数创建 `role-example` Ansible 角色：

- `role`，因为您想要与 Ansible 角色交互
- `init`，因为您想要初始化一个新角色
- `role-example`，新角色的名称

以下是创建 `role-example` 的完整命令：

```
$ ansible-galaxy role init role-example
```

创建了以下目录：

- `defaults`，此目录中的 `main.yml` 文件包含角色变量的默认值，用户在使用角色时可以覆盖这些值。这些变量优先级较低，旨在在剧本中进行更改和自定义。
- `files`。此目录包含角色任务引用的静态文件。
- `handlers`。此目录中的 `main.yml` 文件包含角色的处理程序定义。
- `meta`。此目录中的 `main.yml` 文件包含有关角色的信息，包括作者、许可证、平台和可选的角色依赖项。
- `tasks`。此目录中的 `main.yml` 文件包含角色的任务定义。
- `templates`。此目录包含角色任务引用的 Jinja2 模板。
- `tests`。此目录可以包含可用于测试角色的清单和 `test.yml` 剧本。
- `vars`。此目录中的 `main.yml` 文件定义角色的变量值。这些变量通常用于角色内部的用途。这些变量优先级较高，不适合在剧本中使用时更改。

并非每个角色都会包含所有这些目录。最重要的文件是 `tasks` 目录中的 `main.yml`。此文件的内容是其中一个 Ansible 剧本的任务内容。

在最简单的 Ansible 角色中，您可以在屏幕上打印文本。您可以在 `role-example` 角色的 `tasks` 目录下的 `main.yml` 文件中编写以下代码，如清单 2-12 所示。

```yaml
---
- name: role-example demo
  ansible.builtin.debug:
    msg: "role-example"
```

*清单 2-12：`role.yml` 文件*

您可以使用 `roles` 语句将角色包含在 Ansible 剧本中，如清单 2-12 所示。

```yaml
---
```

- name: role example

  hosts: all

  roles:

    - role-example

清单 2-13

`tasks/main.yml` 文件的内容

```
- name: role example
  hosts: all
  roles:
    - role-example
```

如清单 2-12 所示，您无需了解 Ansible 角色的实现细节即可利用 Ansible 的代码重用。

这种与其他开发者共享代码的概念是 [Ansible Galaxy](https://galaxy.ansible.com/) 的基石。这是一个公共目录，您可以在其中找到可用的 Ansible 资源。有一个搜索引擎可以快速找到合适的 Ansible 角色或集合。每个资源都显示作者、下载次数、支持的操作系统，以及有关使用和内部变量的更多信息。

您可以通过两种方式轻松地从 Ansible Galaxy 下载并使用 Ansible 角色：

1.  手动安装角色。

以下命令从 Ansible Galaxy 网站下载并安装最新版本的 `geerlingguy.redis` Ansible 角色：

```
$ ansible-galaxy role install geerlingguy.redis
```

2.  通过 `requirements.yml` 安装角色。

当您想要安装多个角色或自动执行所有操作时，可以创建一个 `requirements.yml` 文件。请参见清单 2-14。

```
roles:
  - src: geerlingguy.redis
```

清单 2-14

`requirements.yml` 文件

您可以使用以下 `ansible-galaxy` 命令执行您的 `requirements.yml` 角色文件：

```
$ ansible-galaxy role install -r roles/requirements.yml
```

使用以下参数：

- `role install` 参数，用于安装角色
- `-r` 指定使用 `roles` 目录下的 `requirements.yml` 文件

Ansible 角色是分发 Ansible 代码的好方法，但 Ansible 集合更加强大。每个 Ansible 角色可能具有不同的许可证，并由创建它的作者或组织提供支持。

### Ansible 集合

一个 *Ansible* *集合*（collection）是在多个平台间以标准方式分发 Ansible 代码（角色、模块和插件）最现代、最完整的方法。Ansible 集合可以存储在私有仓库中，也可以存储在像 Ansible Galaxy 网站这样的公共存档中。

最全面的 Ansible 集合是 `community.general`。它包含大量有价值的 Ansible 资源。该集合在 [Ansible Galaxy](https://galaxy.ansible.com/) 网站上以社区许可证分发。在编写本书时，最新版本 6.0.1 中已有超过 500 个模块和 100 个插件。

你可以使用 `ansible-galaxy` 命令通过两种方式轻松下载和使用 Ansible 集合：

1.  手动安装单个集合。

    以下命令从 Ansible Galaxy 网站下载并安装 `community.general` 集合的最新版本：

    ```
    $ ansible-galaxy collection install community.general
    ```

2.  通过 `requirements.yml` 文件安装集合。

    当你想安装多个角色或自动执行所有操作时，可以创建一个 `requirements.yml` 文件（参见清单 2-15）。

    ```
    collections:
    - name: community.general
      source: https://galaxy.ansible.com
    ```

    Listing 2-15

    The `requirements.yml` File

    你可以使用 `ansible-galaxy` 命令执行 `requirements.yml` 集合文件：

    ```
    $ ansible-galaxy collection install -r collections/requirements.yml
    ```

    包括以下参数：

    *   `collection install` 参数用于安装集合
    *   `-r` 指定使用 `collections` 目录中的 `requirements.yml` 文件

### Ansible 执行环境

为你的 Ansible 代码创建容器的最新方法称为 Ansible Execution Environment。这是为了解决一个日益严重的问题。组织采用 Ansible 的程度越深，依赖树就越庞大，每段代码的依赖关系也越多。维护每段代码变得复杂。此外，开发环境可能与生产环境不一致，导致意外结果。

Ansible Execution Environment 的主要优势在于，开发者可以在生产环境中使用与本地相同的容器，并拥有相同的版本和库依赖。

`ansible-builder` 和 `ansible-runner` 命令行工具有助于创建和执行 Ansible Execution Environment。

`ansible-builder` 命令行工具于 2022 年引入，用于简化 Ansible Execution Environment 的创建。它包含在 Red Hat Ansible Automation 订阅的 Ansible 工具链包中：

```
$ dnf install ansible-builder
```

`ansible-builder` 命令行工具也可在 PyPI 仓库中找到（通过 `pip` 工具）：

```
$ pip install ansible-builder
```

假设你想创建一个名为 `my_ee` 的自定义 Ansible Execution Environment，其中包含使用 Ansible 管理 Amazon Web Services 所需的所有工具。

以下代码创建了一个用于运行 Amazon Web Services 集合和依赖的 Ansible Execution Environment。*集合* 是一组连接到 Amazon Web Services 的 Ansible 资源。用于与 Amazon Web Services 交互的 Ansible 集合是 `community.aws`，它需要系统安装 `boto3` 和 `botocore` Python 库。

主文件是 `execution-environment.yml`，它描述了使用 `ansible-builder` 命令行工具构建 Ansible Execution Environment 的步骤，如图 2-7 和清单 2-16 所示。

![](img/541143_1_En_2_Fig7_HTML.png)

该流程图描述了执行环境 dot y m l、requirements dot y m l、bind e p dot t x t，指向 ansible builder 和 my e e。

Figure 2-7
The `ansible-builder` process

```
version: 1
dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt
additional_build_steps:
  prepend: |
    RUN pip3 install --upgrade pip setuptools
  append:
    - RUN ls -al /
```

Listing 2-16

The `execution-environment.yml` File

Ansible 集合的依赖在 `requirements.yml` 文件中指定，并由内部的 `pip` 命令解析。参见清单 2-17。

```
collections:
- name: community.aws
```

Listing 2-17

The `requirements.yml` File

Python 库的依赖在 `requirements.txt` 文件中指定，并由内部的 `pip` 命令解析。参见清单 2-18。

```
botocore>=1.18.0
boto3>=1.15.0
boto>=2.49.0
```

Listing 2-18

The `requirements.txt` File

额外的操作系统依赖可以在 `bindep.txt` 文件中指定。请注意，你可以为 RPM（Red Hat 类系统）或 DPKG（Debian 类系统）指定不同的包名。参见清单 2-19。

```
git [platform:rpm]
git [platform:dpkg]
```

Listing 2-19

The `bindep.txt` File

Ansible Execution Environment 只有在执行 `ansible-builder` 命令时才会被创建：

```
$ ansible-builder build -t my_ee -v 3
```

使用以下变量：

*   `build`，用于指定构建操作
*   `-t my_ee`，用于指定所需的 Execution Environment 名称，此处为 `my_ee`
*   `-v 3`，用于指定构建的详细程度，此处为级别 3，表示相当详细

当你使用 RHEL UBI8 基础镜像并拥有 Red Hat Ansible Automation 订阅（Red Hat 门户的用户名和密码）时，此工具可能需要访问 Red Hat Container Registry。

```
$ podman login registry.redhat.io
```

运行 `ansible-builder` 命令后，如果执行成功，会显示容器的名称：

```
Successfully tagged localhost/my_ee:latest
```

如果出现问题，则会显示具体的错误信息。

在底层，`ansible-builder` 工具会执行以下步骤：

1.  在 `context` 目录中生成一个 Containerfile（Dockerfile 的通用标准版本，可与不同的容器引擎配合使用）。
2.  在上下文中运行 `docker build` 或 `podman build` 来构建 `ansible-builder` 容器，进而生成最终镜像。
3.  从 `registry.redhat.io` 获取基础镜像（通常是 `ee-minimal-rhel8:latest`）。
4.  使用 `ansible-galaxy` 工具下载 `requirements.yml` 文件中指定的 Ansible 集合及其依赖项。
5.  在 Red Hat Enterprise Linux 中使用 `microdnf` 包管理器安装 `bindep.txt` 文件中指定的包及其依赖项。
6.  使用 Python 包管理器 (PIP) 安装 `requirements.txt` 文件中指定的 Python 包及其依赖项。
7.  仅使用必要的文件构建最终镜像。

执行 `ansible-builder` 工具后，你将获得包含所有构建指令的 `context` 目录，以及用于执行 Ansible 代码的 `my_ee` 容器。

构建容器后，你可以使用 `ansible-runner` 命令在 Ansible 执行环境中运行 Ansible Playbook（参见图 2-8）。

![](img/541143_1_En_2_Fig8_HTML.png)

该框图展示了 `ping.yml`、`inventory`、`ansible-builder`、`my_ee`、`web1.example.com` 和 `web2.example.com`。

图 2-8

`ansible-runner` 过程

`ansible-runner` 命令行工具于 2022 年添加，旨在简化 Ansible 执行环境 (EE) 的创建。它包含在 Red Hat Ansible 自动化订阅的 Ansible 工具链包中：

```
$ dnf install ansible-runner
```

`ansible-runner` 命令行工具也可在 PyPI 仓库中找到（通过 `pip` 工具）：

```
$ pip install ansible-runner
```

Ansible Runner 使你能够将 Ansible 执行环境作为容器在当前机器上运行。使用以下命令：

```
$ ansible-runner run -p ping.yml --inventory inventory --container-image=my_ee .
```

这些变量的含义如下：

*   `run`，指定运行操作
*   `-p ping.yml`，指定要执行的 Ansible Playbook
*   `--inventory inventory`，指定清单名称，本例中为清单文件
*   `--container-image=my_ee`，指定 Ansible 执行环境的名称
*   `. (点)`，指定基础路径的目录，在此示例中为当前目录

`ansible-runner` 工具模拟了 `ansible-playbook` 命令的行为，并在屏幕上返回 Ansible 的输出。

在底层，`ansible-runner` 在你偏好的容器引擎（Docker 或 Podman）中的 Ansible 执行环境内运行你的 Ansible Playbook。

使用 Ansible 执行环境的主要优势在于，你可以将其部署到 Kubernetes 控制平面，并根据需要扩展资源。

## 关键要点

Ansible 是一种用于基础设施即代码 (IaC) 的强大计算机语言。本章首先快速概述了所有操作系统（裸机上的 macOS、Windows 和 Linux）以及虚拟机、私有和公有云计算、容器的架构和配置。Ansible 包含了预期的类型化变量、条件语句和循环语句，并针对 DevOps 用例提供了一些额外特性，例如处理器、事实、主机和组以及魔术变量。在本章中，你学习了该语言的基础知识；在下一章中，你将把所学知识应用于容器和 Kubernetes 环境。

# 3. Ansible for Containers

在组织中管理容器可能是一项相当艰巨的任务。尤其是当您手动执行并处理重复性任务时。有时，您需要在自己的工作站或服务器集群中运行容器。

Ansible 可以简化此工作流程，并自动完成这些枯燥且艰巨的任务。您还可以创建一些新方法，以独立于平台的格式分发您的应用程序。此外，一个常见的安全用例是将 Web 服务器作为容器运行，从而确保内容免受任何篡改。

## Ansible for Containers

Ansible 是简化容器运行之旅的绝佳帮手。在接下来的页面中，您将了解如何简化 Docker 容器引擎的安装，以及如何在工作站上自动化安装 flatpak 和 snap。

作为容器引擎，Podman 在 Linux 上是首选方案，因为它与 Docker 相比具有多项优势，尤其是它可以免 root 运行。然而，Mac 上的 Podman 需要一台额外的机器来运行代码，而 Windows 则需要虚拟化的 Windows Subsystem for Linux (WSL)。

## 在 Linux 和 Windows 上安装 Docker

Docker 是许多平台的首选容器引擎。您可以通过自动化安装 Docker 来开始您的 Ansible 之旅。这在您启动新的虚拟机时非常有用。在本书的后续章节中，我将重点介绍作为运行容器一部分的 Docker 引擎。

供您参考，还有一个名为 Docker Desktop 的产品，它具有一个在大多数操作系统上运行的精美 GUI。表 3-1 列出了 Docker Desktop 支持的平台。

**表 3-1**

**Docker Desktop 支持的平台**

| 平台 | x86_64 / amd64 | arm64 / aarch64 |
| --- | --- | --- |
| Debian | 支持 | |
| Fedora | 支持 | |
| Ubuntu | 支持 | |
| 二进制文件 | 支持 | |
| Windows | 支持 | |
| MacOS | 支持 | 支持 |

本章重点介绍容器引擎 Docker Engine，仅关注称为 `docker-engine` 的 Docker 运行时，其支持情况如表 3-2 所示。

**表 3-2**

**Docker Engine 支持的平台**

| 平台 | x86_64 / amd64 | arm64 / aarch64 | arm32 | s390x |
| --- | --- | --- | --- | --- |
| CentOS | 支持 | 支持 | | |
| Debian | 支持 | 支持 | 支持 | |
| Fedora | 支持 | 支持 | | |
| Raspbian | | | 支持 | |
| RHEL (1) | | | | 支持 |
| SLES (2) | | | | 支持 |
| Ubuntu | 支持 | 支持 | 支持 | 支持 |
| 二进制文件 | 支持 | 支持 | 支持 | |

*(1) RHEL: Red Hat Enterprise Linux*

*(2) SLES: SUSE Linux Enterprise Linux*

大多数 Linux 发行版，尤其是企业级 Linux 发行版（例如 Red Hat Enterprise Linux 或 SUSE Linux Enterprise Linux）更倾向于使用 Podman 作为容器引擎。它通常包含在系统仓库中或开箱即用。

提示

`community.docker.docker` 连接 Ansible 连接插件将 Docker 容器转换为 Ansible 目标。只需在 Ansible 清单中使用容器名称作为条目即可。Docker 容器必须在 Ansible 控制器上运行，但也可以远程连接到另一台主机上的 Docker 引擎。这需要安装 `community.docker` Ansible 集合和 Docker Python 库。

### 在 Debian Linux 中安装 Docker

以下步骤适用于所有 Debian 和 Ubuntu 衍生版 Linux 发行版。您正尝试使用 Ansible 将以下三个步骤自动化：

- 添加 Docker GPG 密钥
- 添加 Docker 仓库
- 更新 `apt cache` 并安装 Docker

第一步是下载仓库的 GPG 签名密钥。使用 `ansible.builtin.apt_key` Ansible 模块。

此加密密钥可验证软件包和仓库的真实性，并保证软件与 Docker 发行版一致。对于 `ansible.builtin.apt_key` Ansible 模块，您需要使用两个参数：`url` 和 `state`。`url` 参数指定仓库 GPG 签名密钥的 URL，`state` 参数则确保执行后该密钥存在于您的系统中。

第二步是将 Docker 仓库添加到发行版中。这是一个额外的网站，您的发行版包管理器 `apt` 会在此处查找软件。您将使用 `ansible.builtin.apt_repository` Ansible 模块。对于此 Ansible 模块，您需要使用两个参数：`repo` 和 `state`。`repo` 参数指定仓库参数，`state` 参数确保执行后该仓库存在于您的系统中。

第三步是更新可用软件包的 `apt cache`，并使用 `ansible.builtin.apt` Ansible 模块安装 Docker (`docker-ce`)。对于此 Ansible 模块，您需要使用三个参数：`name`、`state` 和 `update_cache`。`name` 参数指定软件包名称（在本例中为 Docker），`state` 参数则确保执行后该软件包存在于您的系统中。在安装软件包之前，`update_cache` 参数会执行一次 `apt-cache` 更新，以确保下载最新版本的软件包。

**提示：** 您可以使用 Ansible 魔法变量 `ansible_distribution`，它会自动包含当前的操作系统。可能的取值有 Alpine、Altlinux、Amazon、Archlinux、ClearLinux、Coreos、Debian、Gentoo、Mandriva、NA、OpenWrt、OracleLinux、Red Hat、Slackware、SMGL、SUSE 和 VMwareESX。

代码清单 3-1 显示了完整的 Ansible Playbook 代码。

```yaml
- name: install Docker
  hosts: all
  become: true
  tasks:
    - name: Install apt-transport-https
      ansible.builtin.apt:
        name:
          - apt-transport-https
          - ca-certificates
          - lsb-release
          - gnupg
        state: latest
        update_cache: true
    - name: Add signing key
      ansible.builtin.apt_key:
        url: "https://download.docker.com/linux/{{ ansible_distribution | lower }}/gpg"
        state: present
```

# 在不同操作系统中安装 Docker

## 在 Debian/Ubuntu 中安装 Docker

```yaml
- name: Add repository into sources list
  ansible.builtin.apt_repository:
    repo: "deb [arch={{ ansible_architecture }}] https://download.docker.com/linux/{{ ansible_distribution | lower }} {{ ansible_distribution_release }} stable"
    state: present
    filename: docker

- name: Install Docker
  ansible.builtin.apt:
    name:
      - docker-ce
      - docker-ce-cli
      - containerd.io
      - docker-compose-plugin
    state: latest
    update_cache: true
```

代码清单 3-1 — `install_docker_deb.yml`

与往常一样，您可以使用每个 Ansible 安装中都包含的 `ansible-playbook` 命令行工具来执行该代码。

验证 Docker 是否成功安装的一种常见方法是在目标主机上执行以下命令：

```bash
$ docker run hello-world
```

当 Docker 安装成功时，它会从库中下载 `hello-world` 镜像，下载其最新标签，验证 sha256 摘要文件，并打印屏幕信息：`Hello from Docker!`

## 在 Red Hat Linux 中安装 Docker

以下步骤适用于所有 Fedora 或 Red Hat 衍生版 Linux 发行版。

自动化步骤与 Debian 非常相似，但您需要使用不同的 Ansible 模块来处理 `rpm` 软件包：

- 添加 Docker GPG 密钥
- 添加 Docker 仓库
- 更新 yum 缓存并安装 Docker

第一步是下载仓库的 GPG 签名密钥。您将使用 `ansible.builtin.rpm_key` Ansible 模块。对于此 Ansible 模块，您需要使用两个参数：`key` 和 `state`。`key` 参数指定仓库 GPG 签名密钥的 URL 或密钥 ID，`state` 参数则确保执行后该密钥存在于您的系统中。此加密密钥可保证代码未被篡改，并且与 Docker 发行版一致。

第二步是将 Docker 仓库添加到发行版中。这是一个额外的网站，您的发行版包管理器 YUM 或 DNF 会在此处查找软件。您将使用 `ansible.builtin.yum_repository` Ansible 模块。对于此 Ansible 模块，您需要使用四个参数：`name`、`baseurl`、`gpgcheck` 和 `gpgkey`。`name` 参数指定仓库参数，`baseurl` 参数是其 URL。`gpgcheck` 参数启用 GPG 验证，使用 `gpgkey` 参数中指定的 URL。

第三步是更新可用软件包的 yum 缓存，并使用 `ansible.builtin.yum` Ansible 模块安装 Docker。

对于此 Ansible 模块，您需要使用三个参数：`name`、`state` 和 `update_cache`。`name` 参数指定软件包名称（在本例中为 Docker），`state` 参数则确保 Ansible 执行后该软件包存在于您的系统中。在安装软件包之前，`update_cache` 会更新 yum 缓存，以确保将下载最新版本的软件包。

完整的 Ansible Playbook 如代码清单 3-2 所示。

```yaml
- name: install Docker
  hosts: all
  become: true
  tasks:
    - name: set mydistribution
      ansible.builtin.set_fact:
        mydistribution: "{{ 'rhel' if (ansible_distribution == 'Red Hat Enterprise Linux') else (ansible_distribution | lower) }}"

    - name: Add signing key
      ansible.builtin.rpm_key:
        key: "https://download.docker.com/linux/{{ mydistribution }}/gpg"
        state: present

    - name: Add repository into repo.d list
      ansible.builtin.yum_repository:
        name: docker
        description: docker repository
        baseurl: "https://download.docker.com/linux/{{ mydistribution }}/$releasever/$basearch/stable"
        enabled: true
        gpgcheck: true
        gpgkey: "https://download.docker.com/linux/{{ mydistribution }}/gpg"

    - name: Install Docker
      ansible.builtin.yum:
        name:
          - docker-ce
          - docker-ce-cli
          - containerd.io
        state: latest
        update_cache: true

    - name: Start Docker
      ansible.builtin.service:
        name: "docker"
        enabled: true
        state: started
```

代码清单 3-2 — `install_docker_rpm.yml`

与之前的代码一样，您可以使用每个 Ansible 安装中都包含的 `ansible-playbook` 命令行工具来执行该 Ansible Playbook。

在目标主机上运行命令行 Docker：

```bash
$ docker run hello-world
```

与之前的 Debian 代码一样，预期此命令将返回相同的屏幕信息：`Hello from Docker!`

## 在 Windows 上安装 Docker

你也可以使用 Ansible Playbook 和 Chocolatey 包管理器，在 Windows 10 和 11 系统中自动安装 Docker Desktop。Chocolatey 是 Windows 最大的包存档库；在撰写本书时，它包含 9583 个由社区维护的包。它还提供了一个包管理器工具，该工具使用 NuGet 打包基础设施和 Windows PowerShell 来简化下载和安装软件的过程。

本节重点介绍名为 `win_chocolatey` 的 Ansible 模块，用于自动化软件安装过程。它的完整名称是 `chocolatey.chocolatey.win_chocolatey`，这意味着它属于由 `chocolatey` 直接分发的集合的一部分。最棒的是，如果目标系统没有安装 `chocolatey`，它会先安装包管理器，然后再执行安装。

`win_chocolatey` Ansible 模块的参数列表相当全面，但对于此用例，最重要的选项如下：

- 在 `name` 参数中，你可以指定包的名称或包列表。
- 如果你想安装特定版本，可以在 `version` 参数中指定。
- `state` 指定你想要执行的操作。在本例中，安装对应 `present`，而使用 `latest` 则可以获取最新版本并最终进行升级。

清单 3-3 使用 Ansible Playbook 在类 Windows 系统中自动化安装 Docker。

```yaml
- name: install Docker
  hosts: all
  become: false
  gather_facts: false
  tasks:
    - name: Install Docker
      chocolatey.chocolatey.win_chocolatey:
        name: "docker-desktop"
        state: present
```

Listing 3-3

`install_docker_win.yml`

一次成功的 Windows 安装如图 3-1 所示。

![](img/541143_1_En_3_Fig1_HTML.png)

一个展示了 Windows 上 docker 安装过程的截图。一个标题为 docker 的窗口，其侧面板包含菜单选项：容器或应用、镜像、卷和开发环境。右侧面板显示文本“docker desktop starting”。

**图 3-1** 通过 Ansible 在 Windows 上安装的 Docker Desktop

现在，你可以在你的 Windows 目标主机上执行任何 Docker 容器。

## Linux 上的 Flatpak

容器技术的目的是简化 Linux 中应用程序的开发和维护，使应用程序能够轻松地交付给每个 Linux 用户和发行版。传统上，不同发行版之间的库差异使得向用户交付应用程序、控制更新和错误报告过程变得困难。Flathub 是一个存档库，你可以从中找到适用于任何 Linux 操作系统的数百个应用程序。

Flatpak 由 Red Hat、Endless Computers 和 Collabora 于 2015 年开发。在撰写本书时，Flatpak 可在 36 个发行版上运行，并且有 1889 个可用应用程序。该应用程序的主要目标是面向桌面的应用程序。请注意，某些 flatpak 可能仅适用于某些架构。

在这里，你将设置 Podman Desktop Flatpak。使用 `flatpak` Ansible 模块在目标系统中安装 Flatpak 非常轻松，该模块负责管理目标系统中的 Flatpak。其完整名称是 `community.general.flatpak`；它是 Ansible 社区维护的 `community.general` Ansible 集合的一部分。

在深入了解 `flatpak` Ansible 模块之前，你需要准备好系统以管理 Flatpak 容器。

首先，你需要确保 Flatpak 二进制文件已正确安装在你的系统中。`flatpak` 命令行工具在所有主要发行版的系统仓库中都可用。使用 Ansible 安装包的最简单方法是使用 `package` 模块，在 `name` 参数中指定包名（本例中为 `flatpak`），将 `state` 设置为 `present` 以进行安装，或者设置 `latest` 进行升级以获取最新版本。

其次，你需要配置软件源 Flathub。这个存档库通过使用 `flatpak` 命令行工具被视作一个额外的仓库。Ansible 模块 `community.general.flatpak_remote` 负责处理这项枯燥的任务，它会验证 `flathub` 仓库是否已成功为你的工作站配置好。

第三，你可以使用 `community.general.flatpak` 来安装你的应用程序。唯一必需的参数是 `name`，你可以在其中指定 Flatpak 名称。在示例中，`io.podman_desktop.PodmanDesktop` 是从 Flathub 网站获取的。`state` 参数指定要执行的操作：执行安装操作（`present` 选项）还是执行移除操作（`absent` 选项）。`method` 参数指定你是想系统范围地安装 Flatpak（`system` 值）还是仅为当前用户安装（`user` 值）。

还有更高级的参数可用：

-   `remote`，指定软件源的名称；默认为 `flathub`
-   `no_dependencies`，忽略依赖安装（需要手动解决）
-   `executable`，flatpak 可执行文件路径，默认为 Flatpak 程序

完整的 Ansible Playbook 如清单 3-4 和图 3-2 所示。

![](img/541143_1_En_3_Fig2_HTML.png)

一个包含 2 个窗口的截图展示了 Podman 桌面。1, 活动选项卡有一个 flatpak 列表的表格，包含 6 列和 11 行。2, 仪表盘屏幕显示，顶部面板显示“podman version 4.2.0 is running”，底部面板显示“docker is running”。

**图 3-2** 最新 Fedora 桌面上的 Podman Desktop Flatpak

```yaml
- name: flatpak module demo
  hosts: all
  become: true
  tasks:
    - name: flatpak present
      ansible.builtin.package:
        name: flatpak
        state: present
    - name: flathub repo
      community.general.flatpak_remote:
        name: flathub
        state: present
        flatpakrepo_url: https://flathub.org/repo/flathub.flatpakrepo
        method: system
    - name: install Podman Desktop via flatpak
      community.general.flatpak:
        name: io.podman_desktop.PodmanDesktop
        state: present
        method: system
```

Listing 3-4

`flatpak.yml`

一旦 Flatpak 成功安装到你的系统中，你将继续使用相同的版本。Flatpak 没有自动更新机制。你可以使用 Ansible `command` 模块自动化更新系统中所有 Flatpak 的过程。当没有可用的原生模块时，会使用 Ansible `command` 模块；它直接在目标主机上执行你的命令。你可能明白，这可能有风险，因为你在某种程度上脱离了 Ansible 的沙箱机制。实际上，`shell` 模块也通过完整的 shell 执行命令。区别在于，`shell` Ansible 模块支持完整的变量如 `$HOME` 以及像 `<`、`>`、`|`、`;` 和 `&` 这样的操作，而 `command` Ansible 模块则不支持。用于更新 Flatpak 的 Ansible Playbook 如清单 3-5 所示。

```yaml
- name: flatpak update demo
  hosts: all
  become: true
  tasks:
    - name: update flatpak(s)
      ansible.builtin.command: "flatpak update --noninteractive"
```

Listing 3-5

`flatpak_update.yml`

## Linux 中的 Snap

Snap 是另一种 Linux 分发格式，它由 Ubuntu 背后的公司 Canonical 推广，将应用程序以容器形式分发。相关文档数量非常庞大，因此将你的应用程序打包成 snap 形式相当容易。

一个令人兴奋的特性是能够为物联网使用场景发布你的应用程序。事实上，它支持任何类别的 Linux 应用程序，例如桌面应用、服务器工具、物联网应用、系统服务和打印机驱动程序。Snap 应用会自动更新。在底层，`snapd` 守护进程每天使用所谓的空中下载 `refresh` 机制检查更新四次。其显著优势是，在新 snap 成功安装之前，旧的 snap 不会被替换。文件使用 SquashFS 压缩文件系统分发，因此占用的空间非常小。Snapcraft 是供开发者打包其应用程序的工具。

Snap 受到 41 种 Linux 发行版的支持。其最大优势之一是采用了应用程序沙箱，因此应用程序隔离运行，最大限度地降低了安全风险。

应用程序可在全球 Snap Store 中获取，应用程序存档由 Canonical 托管和管理，但下载是免费的。在撰写本书时，Snap Store 中已有 7885 个 snap，但其中大约 800 个似乎是测试或 hello-world 类型的 snap。

Snap 的**限制**机制允许设置与系统的隔离程度。有三个选项——**严格**、**经典**和**开发者模式**。**严格**模式限制最为严格，以完全隔离的方式运行。**经典**模式是折中方案，允许像你的操作系统一样访问系统资源。**开发者模式**仅适用于开发者。

`community.general.snap` Ansible 模块可以实现任何 Snap 应用的平滑安装。例如，你可以安装 `microk8s`，这是一个适用于工作站和设备的轻量、快速、安全且经过认证的 Kubernetes 发行版。

在代码清单 3-6 中，Ansible Playbook 在 Ubuntu 发行版中安装了一个 snap。

```yaml
- name: snap module demo
  hosts: all
```

# 在容器中部署 Web 服务器

容器的最佳特性之一是其能够将应用程序与数据分离。让我们将此隔离原则应用于你的服务。例如，在容器中运行你的 Web 服务器可以降低攻击面，并使服务能够平滑更新，同时将数据保留在文件系统中。

好消息是，Apache 以名为 `httpd` 的容器镜像形式存在于最著名的容器注册表中。它支持所有架构：`amd64`、`arm32v5`、`arm32v6`、`arm32v7`、`arm64v8`、`i386`、`mips64le`、`ppc64le` 和 `s390x`。在撰写本书时，标准镜像基于 Debian Linux 11 "Bullseye"（`latest` 或 `bullseye` 标签）或 Alpine Linux（`alpine` 标签）。

如果你的团队更喜欢使用 Web 服务器 Nginx，则可以简单地切换到 `nginx` 容器镜像。

假设你想提供来自 `/webroot` 目录的文件服务。

## 在类 Debian 系统上使用 Docker 运行 Apache

运行 Apache Web 服务器容器的完整过程需要六个步骤，你可以使用不同的 Ansible 模块来自动执行这些步骤：

1.  首先，你需要使用 `ansible.builtin.apt` Ansible 模块安装一些 Python 包和依赖项。
2.  然后，你需要使用 `ansible.builtin.pip` Ansible 模块安装适用于 Python 的 Docker 模块。
3.  接下来，你需要使用 `community.docker.docker_image` Ansible 模块从 Docker Hub 注册表拉取镜像。
4.  现在，使用 `ansible.builtin.file` 模块使用正确的权限创建文档根目录。
5.  然后，使用 `ansible.builtin.copy` Ansible 模块创建自定义的 `index.html` 文件。你可以使用 `template` 模块升级此步骤。
6.  最后，你可以使用 `community.docker.docker_container` Ansible 模块运行 `webserver` 容器，并设置正确的端口和卷设置。

此 Ansible 模块需要在系统上安装 `community.docker` Ansible 集合。如果尚未安装，你可以使用以下命令进行安装：

```
$ ansible-galaxy collection install community.docker
```

完整的 Ansible Playbook 如代码清单 3-8 所示。

```yaml
- name: deploy httpd on container
  hosts: all
  become: true
  vars:
    webroot: "/webroot/"
  tasks:
    - name: system packages present
      ansible.builtin.apt:
        name:
          - python3-pip
          - virtualenv
          - python3-setuptools
        state: latest
        update_cache: true
    - name: Docker Module for Python
      ansible.builtin.pip:
        name: docker
    - name: pull image
      community.docker.docker_image:
        name: httpd
        source: pull
        tag: latest
    - name: webroot present
      ansible.builtin.file:
        path: "{{ webroot }}"
        state: directory
    - name: custom index.html
      ansible.builtin.copy:
        dest: "{{ webroot }}index.html"
        content: |
          <html>
          <body>
          <h1>Custom Web Page</h1>
          </body>
          </html>
    - name: run httpd container
      community.docker.docker_container:
        name: webserver
        image: httpd
        state: started
        detach: true
        exposed_ports:
          - 80
        ports:
          - 8080:80
        volumes: "{{ webroot }}:/usr/local/apache2/htdocs/"
```

*代码清单 3-8*  
`deploy_httpd_container.yml`

## 在 Fedora 上使用 Snap 安装 MicroK8s

在 Fedora 上安装 `microk8s` 需要先安装 `snapd`。由于 Fedora 默认不包含 `snapd`，你需要手动安装并配置它。

```yaml
- name: snap module demo
  hosts: all
  become: true
  tasks:
    - name: snapd present
      ansible.builtin.yum:
        name:
          - snapd
          - fuse
          - squashfs-tools
          - squashfuse
          - kernel-modules
        state: present
    - name: symlink /snap
      ansible.builtin.file:
        src: "/var/lib/snapd/snap"
        dest: "/snap"
        state: link
    - name: load squashfs module
      community.general.modprobe:
        name: "squashfs"
        state: present
    - name: install microk8s via snap
      community.general.snap:
        name: microk8s
        state: present
```

*代码清单 3-7*  
`snap_fedora.yml`

执行结果是一个完整的 `microk8s`，可以在你的 Fedora 机器上使用（见图 3-3）。

![一个标题为“root@fedora”的窗口截图，在活动终端中显示 33 行代码。](img/541143_1_En_3_Fig3_HTML.png)

*图 3-3* Fedora 桌面上的 `microk8s`

如前所述，snap 具有自动更新功能，因此 `snapd` 守护进程会在后台负责更新和安装机制。

## 在 Ubuntu 上使用 Snap 安装 MicroK8s

在 Ubuntu 上安装 `microk8s` 更为直接，因为 `snapd` 通常已预装。

```yaml
- name: snap module demo
  hosts: all
  become: true
  tasks:
    - name: snapd present
      ansible.builtin.apt:
        name: snapd
        state: present
    - name: install microk8s via snap
      community.general.snap:
        name: microk8s
        state: present
        classic: true
```

*代码清单 3-6*  
`snap_ubuntu.yml`

你可以使用每个 Ansible 安装都附带的 `ansible-playbook` 命令来执行此 Ansible Playbook。

```
*代码清单 3-8*  
`httpd_debian.yml`

### 适用于 Red Hat 系列系统的 Apache 与 Podman

在 Red Hat 系统中，使用 Podman 容器引擎可以获得与上一场景相同的结果。整个过程需要四个步骤，你可以通过不同的 Ansible 模块来自动化完成：
1.  首先，你需要使用 `ansible.builtin.yum` Ansible 模块，验证 `podman` 及其依赖项是否已成功安装在目标系统上。
2.  其次，你需要使用 `ansible.builtin.copy` Ansible 模块创建自定义的 `index.html` 文件。你可以使用 `template` 模块来升级此步骤。请注意，现代 Red Hat 系统默认启用了 SELinux，因此你需要设置 `container_share_t` SELinux 上下文；否则，文件无法在宿主机和客户机之间共享。
3.  第三，你需要使用 `containers.podman.podman_image` Ansible 模块从容器中心仓库拉取镜像。
4.  最后，你可以使用 `containers.podman.podman_container` Ansible 模块运行 `webserver` 容器，并设置正确的端口和配置。

此模块需要额外的 `containers.podman` Ansible 集合，你可以使用以下命令进行安装：
```
$ ansible-galaxy collection install containers.podman
```

完整的 Ansible Playbook 如代码清单 3-9 所示。
```
- name: deploy httpd container
  hosts: all
  become: true
  gather_facts: false
  vars:
    webroot: "/webroot"
  tasks:
    - name: podman installed
      ansible.builtin.yum:
        name: podman
        state: latest
    - name: pull image
      containers.podman.podman_image:
        name: docker.io/library/httpd
        pull: true
        tag: latest
    - name: webroot present
      ansible.builtin.file:
        path: "{{ webroot }}"
        state: directory
        owner: "root"
        group: "root"
        mode: '0777'
        setype: "container_share_t"
    - name: custom index.html
      ansible.builtin.copy:
        dest: "{{ webroot }}/index.html"
        content: |
          Custom Web Page
        setype: "container_share_t"
    - name: run httpd container
      containers.podman.podman_container:
        name: webserver
        image: httpd
        state: started
        detach: true
        expose:
        ports:
          - 8080:80
        volume:
          - "{{ webroot }}:/usr/local/apache2/htdocs/:exec"
```

代码清单 3-9  
`httpd_redhat.yml`

你可以使用每个 Ansible 安装中都包含的 `ansible-playbook` 命令行工具来执行你的 Ansible Playbook。参见图 3-4。

![网页截图。地址栏显示 demo dot example dot com colon 8080。下方文本显示，自定义网页。](img/541143_1_En_3_Fig4_HTML.png)

图 3-4 Fedora Linux 容器中的 Web 服务器

提示

`containers.podman.podman` Ansible 连接插件可将 Podman 容器转变为 Ansible 目标。只需在 Ansible 清单中将容器名称作为条目即可。Podman 容器必须在 Ansible 控制器上运行。它需要安装 `containers.podman` Ansible 集合。

## 使用 Vagrant 和 Packer

Vagrant 和 Packer 是由 HashiCorp 开发并以开源方式分发的两个工具。在创建用于集成测试的复杂环境时，它们旨在简化你使用虚拟机镜像的流程。HashiCorp 还开发了一个名为 Nomad 的容器管理软件，该软件在云原生计算基金会（CNCF）中是开源的。Nomad 项目安装非常简单，并且具有可移植性，因为它采用了轻量级的客户端-服务器设计。

## Vagrant

Vagrant 是一个用于创建可快速使用、重用和清理环境的工具。它与虚拟机监控程序（VirtualBox、KVM、Hyper-V、libvirt、Docker 容器、VMware、Parallels 和 AWS）交互，从镜像快速创建临时虚拟机。Vagrant 使用一个“box”模板镜像来启动你的虚拟机。你可以在公共的 Vagrant Cloud 网站上搜索常见的 box。Vagrant box 通常只安装最少的软件。你可以定义一个 *Vagrantfile* 来告诉 Vagrant 要使用哪个 box，包括 CPU、内存、网络、转发端口和共享目录。Vagrant 支持在同一个 Vagrantfile 中定义多台机器，该文件使用 Ruby 编程语言编写。在 Vagrantfile 中，你还可以将 Ansible 作为 provisioner 执行，以便在首次启动时自动运行自动化脚本。Vagrant 会自动为所有定义的机器生成 Ansible 清单。你还可以定义 Ansible 组。这让你可以在工作站上创建一个逼真的集成测试环境。代码清单 3-10 中展示的 Vagrantfile 使用 VirtualBox 虚拟机监控程序创建了两台虚拟机（`host01` 属于 database 组，`host02` 属于 web 组），并为它们分配了不同的 CPU 和内存资源，并使用 `playbook.yaml` Ansible Playbook 进行配置。
```