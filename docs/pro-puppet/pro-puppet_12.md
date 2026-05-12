# Puppet 概述与入门

Puppet 是一个用于管理计算机系统配置的开源框架和工具集。本书将介绍如何使用 Puppet 来管理你的配置。随着内容的深入，我们将逐步介绍 Puppet 的特性，并向你展示如何将 Puppet 集成到你的供应和管理生命周期中。为此，我们将带你完成一个真实场景的配置，该场景将在第 2 章中介绍。在第 3 章中，我们将展示如何使用版本控制和 Puppet 环境来实现一个成功的 Puppet 工作流。在第 4 章中，我们将展示如何为你的 Puppet 基础设施构建高可用性和水平可扩展性。本书的其余部分将重点介绍如何扩展你在 Puppet 及其生态系统工具上的能力，并让你获得对基础设施前所未有的可见性。

本章将涵盖以下内容：

- 快速概述 Puppet：它是什么、如何工作以及使用哪个版本。
- 如何在 RedHat、Debian、Ubuntu、Solaris、Microsoft Windows、Mac OS X 以及通过 RubyGems 安装 Puppet 及其清单工具 Facter。
- 如何配置 Puppet 并创建你的第一个配置项。
- 用于创建 Puppet 配置的 Puppet 领域特定语言。
- “模块”的概念——Puppet 收集和管理配置数据包的方式。
- 如何使用 Puppet 代理将其中一个模块应用到主机。

## 什么是 Puppet？

Puppet 是基于 Ruby 的配置管理软件，采用 Apache 2.0 许可，可以在客户端-服务器模式或独立模式下运行。Puppet 最初由 Luke Kanies 开发，现在由其公司 Puppet Labs 继续开发。Kanies 自 1997 年以来一直从事 Unix 和系统管理工作，并基于这些经验开发了 Puppet。由于对现有的配置管理工具不满意，Kanies 于 2001 年开始从事工具开发，并在 2005 年创立了 Puppet Labs——一家专注于自动化工具的开源开发公司。此后不久，Puppet Labs 发布了其旗舰产品 Puppet Enterprise。Puppet 有两个可用版本：开源版本和企业版本。企业版附带自动安装程序、Web 管理界面和支持合同。本书将重点介绍开源版本的 Puppet，但由于两种工具的核心软件相同，这些信息对任一版本的用户都很有价值。

Puppet 可用于管理 Unix（包括 OS X）、Linux 和 Microsoft Windows 平台上的配置。Puppet 可以在主机的整个生命周期内对其进行管理：从初始构建和安装，到升级、维护，最后到服务迁移到别处时的退役。Puppet 被设计为与你的主机持续交互，这与那些构建主机后便不再管理的供应工具不同。

Puppet 有一个简单易理解且易实现的操作模型（图 1-1）。该模型由三个组件构成：

- 部署层
- 配置语言和资源抽象层
- 事务层

![9781430260400_Fig01-01.jpg](img/9781430260400_Fig01-01.jpg)

图 1-1：Puppet 模型

## 部署

Puppet 通常以简单的客户端-服务器模型部署（图 1-2）。服务器被称为 `Puppet master`，Puppet 客户端软件被称为 `agent`，而主机本身被定义为 `node`。

![9781430260400_Fig01-02.jpg](img/9781430260400_Fig01-02.jpg)

图 1-2：Puppet 配置运行的高层概览

`Puppet master` 作为守护进程运行在一台主机上，并包含特定环境所需的配置。`Puppet agent` 通过使用标准 SSL 的加密和认证连接连接到 `Puppet master`，并检索或“拉取”任何需要应用的配置。

重要的是，如果 `Puppet agent` 没有可用的配置或已经拥有所需的配置，Puppet 将不会执行任何操作。Puppet 仅在必要时才对环境进行更改。这一属性被称为*幂等性*，是 Puppet 的一个关键特性。整个过程被称为*配置运行*。

每个 agent 可以以守护进程方式运行 Puppet，通过诸如 `cron` 之类的机制，或者可以手动触发连接。通常的做法是将 Puppet 作为守护进程运行，并让其定期检查 master，以确认其配置是最新的或检索任何新配置（图 1-3）。然而，许多人发现通过诸如 `cron` 之类的机制或手动方式触发 Puppet 更能满足他们的需求。默认情况下，`Puppet agent` 每 30 分钟检查一次 master，以查看是否有新的或更改的配置。你可以根据需要配置此周期。

![9781430260400_Fig01-03.jpg](img/9781430260400_Fig01-03.jpg)

图 1-3：Puppet 客户端-服务器模型

还存在其他部署模型。例如，Puppet 可以在独立模式下运行，此时不需要 `Puppet master`。配置本地安装在主机上，然后运行 `puppet` 二进制文件来执行并应用该配置。我们在第 4 章中讨论此方法。

## 配置语言和资源抽象层

Puppet 使用一种声明式语言——Puppet 语言——来定义你的配置项，Puppet 将这些配置项称为*资源*。声明式的特性使得 Puppet 与许多其他配置工具有着重要区别。声明式语言是对你的配置状态做出声明——例如，它声明一个软件包应该被安装，或者一个服务应该被启动。

大多数配置工具，如 Shell 脚本或 Perl 脚本，是*命令式*或*过程式*的。它们描述*如何*完成事情，而不是期望的最终状态——例如，大多数用于管理配置的自定义脚本都被认为是命令式的。

Puppet 用户只需声明他们主机的状态应该是什么：应该安装哪些软件包，应该运行哪些服务等。使用 Puppet，系统管理员不关心*如何*实现这种状态——那是 Puppet 的问题。相反，我们将主机的配置抽象为资源。

### 配置语言

这种声明式语言在实际中意味着什么？让我们看一个简单的例子。假设我们有一个包含 Red Hat Enterprise Linux、Ubuntu 和 Solaris 主机的环境，并且我们想要在所有主机上安装 `vim` 应用程序。要手动完成此操作，我们需要编写一个脚本执行以下操作：

- 连接到所需的主机（包括处理密码或密钥）。
- 检查 `vim` 是否已安装。
- 如果未安装，则使用每个平台相应的命令来安装 `vim`，例如在 RedHat 上使用 `yum` 命令，在 Ubuntu 上使用 `apt-get` 命令。
- 可能会报告此操作的结果，以确保完成并成功。

![image](img/sq.jpg) **注意**：如果你想要升级 `vim`（如果已安装）或应用特定版本的 `vim`，这会变得更加复杂。

Puppet 处理这个过程的方式截然不同。在 Puppet 中，你为 `vim` 软件包定义一个配置资源。每个资源由*类型*（被管理的资源种类：软件包、服务或 cron 作业）、*标题*（资源的名称）以及一系列*属性*（指定资源状态的值——例如，服务是启动还是停止）组成。




你可以在清单 1-1 中看到一个资源示例。

***清单 1-1***. 一个 Puppet 资源

```
package { 'vim':
  ensure => present,
}
```

清单 1-1 中的资源指定了一个名为`vim`的软件包应被安装。其构造方式如下：

```
type{title:
  attribute=>value,
}
```

在清单 1-1 中，资源类型是`package`类型。Puppet 默认自带许多资源类型，包括用于管理文件、服务、软件包和定时任务等的类型。

![image](img/sq.jpg) **注意** 你可以在`http://docs.puppetlabs.com/references/stable/type.html`查看 Puppet 当前能管理的所有类型（及其属性）的完整列表。你也可以扩展 Puppet 以支持额外的资源类型，我们将在第 10 章中讨论。

接下来是资源的*标题*，这里是我们想要安装的软件包的名称`vim`。这完全对应于传递给包管理器的参数；例如，`apt-get install vim`。

最后，我们指定了一个属性`ensure`，其值为`present`。属性告诉 Puppet 我们配置资源的期望状态。每种类型都有一系列可用的属性用于配置。这里的`ensure`属性指定了软件包的状态：已安装、未安装等。值`present`告诉 Puppet 我们希望安装该软件包。要卸载软件包，我们会将该属性的值改为`absent`。

## 资源抽象层

创建资源后，当我们的代理连接时，Puppet 会负责管理该资源的细节。Puppet 通过了解不同平台和操作系统如何管理特定类型的资源来处理“如何做”的问题。每种类型都有多个*提供者*。提供者包含了使用特定包管理工具来管理软件包的“如何做”细节。

例如，`package`类型有超过 20 个提供者，涵盖了多种工具，包括`yum`、`aptitude`、`pkgadd`、`ports`和`emerge`。

当代理连接时，Puppet 使用一个名为*Facter*的工具（见下方侧边栏）返回关于该代理的信息，包括其运行的操作系统。Puppet 随后为该操作系统选择适当的包提供者，并使用该提供者检查`vim`软件包是否已安装。例如，在 Red Hat 上它会执行`yum`，在 Ubuntu 上会执行`aptitude`，在 Solaris 上则会使用`pkg`命令。如果软件包未安装，Puppet 会安装它。如果软件包已安装，Puppet 则不做任何操作。再次说明，这个重要特性被称为*幂等性*。

然后，Puppet 会将在代理上应用资源的结果（成功或失败）报告回 Puppet 主服务器。

### 介绍 Facter 和 Facts

Facter 是一个系统清单工具，也主要由 Puppet Labs 开发，我们在全书中都会用到它。它采用 Apache 2.0 许可证开源。它会返回关于每个节点的“事实”，例如主机名、IP 地址、操作系统及版本，以及其他配置项。这些事实在代理运行时被收集。然后，事实被发送到 Puppet 主服务器，并自动作为变量在 Puppet 的*顶级作用域*中可用。你将在第 2 章中了解更多关于变量作用域的信息。

你可以通过从命令行运行`facter`二进制文件来查看客户端上可用的事实。每个事实作为键值对返回：

```
$ facter
operatingsystem => Ubuntu
ipaddress => 10.0.0.10
```

然后，你可以使用这些值来单独配置每个主机。例如，知道主机的 IP 地址允许你配置该主机的网络。

这些事实作为变量可用，可以用于你的 Puppet 配置中。当与你在 Puppet 中定义的配置结合时，它们允许你为每个主机定制配置。例如，它们允许你编写通用的资源（如网络设置），并用来自代理的数据对其进行定制。

Facter 还帮助 Puppet 理解如何在代理上管理特定资源。例如，如果 Facter 告诉 Puppet 某个主机运行的是 Ubuntu，那么 Puppet 就知道使用`aptitude`来在该代理上安装软件包。Facter 也可以被扩展，为你的主机添加关于特定信息的自定义事实。我们将在安装 Puppet 后不久安装 Facter，并在后续章节中更详细地讨论它。

## 事务层

Puppet 的事务层是其引擎。一个 Puppet 事务涵盖了配置每个主机的过程，包括以下步骤：

*   解释并编译你的配置。
*   将编译后的配置传达给代理。
*   在代理上应用配置。
*   向主服务器报告应用结果。

Puppet 采取的第一步是分析你的配置并计算出如何将其应用到你的代理。为此，Puppet 会创建一个图，显示所有资源及其彼此之间以及与每个代理之间的关系。这允许 Puppet 根据你创建的关系，计算出将每个资源应用到主机的顺序。这个模型是 Puppet 最强大的特性之一。

然后，Puppet 获取这些资源并将它们编译成一个针对每个代理的*目录*。目录被发送到主机并由 Puppet 代理应用。应用的结果随后以报告的形式发送回主服务器。

事务层允许配置在主机上被反复创建和应用。同样，Puppet 将此能力称为幂等性，意味着多次应用同一操作将产生相同的结果。Puppet 配置可以在你的主机上安全地多次运行并得到相同的结果，确保你的配置保持一致。

不过，Puppet 并非完全事务性的；你的事务不会被记录（除了信息性日志），因此你不能像在某些数据库中那样回滚事务。然而，你可以在“noop”或无操作模式下对事务进行建模，这允许你测试变更的执行而无需实际应用它们。

## 选择正确的 Puppet 版本

通常最好使用最新发布的 Puppet 版本，撰写本书时是 3.2.x 分支的版本；更新的版本正在开发中。3.2.x 版本分支最大的优势是性能提升和内置的 Hiera 集成。Hiera 是 Puppet 的外部数据存储，将在后续章节中详细介绍。

3.1.x 版本稳定、性能良好，包含了许多先前版本中没有的错误修复，并包含了许多早期版本中没有的新特性和函数。

![image](img/sq.jpg) **注意** 本书假设你使用的是 3.1.x 或更高版本。一些内容可以在 Puppet 2.7.x 版本上工作，但并非全部经过测试。具体来说，关于 Hiera（见第 12 章）和函数的信息不太可能向后兼容到 2.7.x 版本。

存在多种为不同操作系统打包的发布版本，有些较旧。2.7.x 版本打包广泛。3.1.x 版本以较新版本的操作系统和平台打包并分发。如果你找不到为你的发行版打包的较新 Puppet 版本，你可以选择自己打包、向后移植，或从源码安装（尽管我们不推荐后者——见下文）。Puppet Labs 在其网站和仓库中提供了最新的 rpm、deb 包、msi 和 dmg 文件。

### 混合 Puppet 版本




Puppet 最常见的部署模型是客户端-服务器模式。许多人会问，是否可以在主服务器和代理端使用不同版本的 Puppet。答案是肯定的，但有一些注意事项。首先，主服务器版本必须高于代理端版本。例如，版本为 2.7.20 的代理可以连接到版本为 3.1.1 的主服务器，但版本为 3.1.1 的代理不能连接到版本为 2.7.20 的主服务器。

其次，代理端版本越旧，它越难与主服务器的新版本正常协作。较新版本的主服务器可能对更早的代理端兼容性不佳，某些功能或特性可能无法正常运行。

最后，将 3.1.x 及更高版本的主服务器与 2.7.x 及更早版本的代理端混用，将无法获得 3.1.x 版本提供的全部性能提升。

### 安装 Puppet

Puppet 可以安装并使用于多种不同的平台，包括：

*   Red Hat Enterprise Linux、CentOS、Fedora 和 Oracle Enterprise Linux
*   Debian 和 Ubuntu
*   OpenIndiana
*   Solaris
*   从源码安装
*   Microsoft Windows（仅客户端）
*   MacOS X 和 MacOS X Server
*   其他（即 BSD、Mandrake 和 Mandriva）

大部分平台将在后续章节中讨论。在这些平台上，Puppet 管理多种配置项，包括但不限于：

*   文件
*   服务
*   软件包
*   用户
*   用户组
*   定时任务
*   SSH 密钥
*   Nagios 配置

对于 Puppet 来说，代理端和主服务器的安装过程非常相似，尽管大多数操作系统和发行版的软件包管理系统将主服务器和代理端功能分成了独立的软件包。在某些操作系统和发行版上，你还需要安装 Ruby 及其库，以及一些额外的软件包。大多数优秀的软件包系统会自动将必需的软件包（如 Ruby）作为 Puppet 和 Facter 软件包的依赖项安装。对于其他特性（包括本书后面会演示的某些报告类型），你可能还需要安装额外的软件包。

我们也会演示如何从源码安装 Puppet，但不推荐这种方法。使用操作系统的包管理系统通常更简单，尤其是在大量主机上安装 Puppet 时。

### 在 Red Hat Enterprise Linux 和 Fedora 上安装

将企业 Linux 附加软件包（EPEL）或 Puppet Labs 仓库添加到你的主机，然后按照以下章节所述安装软件包。请注意，在撰写本文时，你必须使用 Puppet Labs 仓库来获取 Puppet 3 软件包。

#### 安装 EPEL 仓库

EPEL 仓库是由 Fedora 项目发起的、基于志愿者的社区项目，旨在为 Red Hat Enterprise Linux（RHEL）及其兼容衍生版（如 CentOS、Oracle Enterprise Linux 和 Scientific Linux）创建高质量的附加软件包仓库。

你可以在 `http://fedoraproject.org/wiki/EPEL` 和 `http://fedoraproject.org/wiki/EPEL/FAQ#howtouse` 找到更多关于 EPEL 的详细信息，包括如何将其添加到你的主机。

你可以通过添加 `epel-release` RPM（`.rpm` 包管理器）来添加 EPEL 仓库，操作如下：

*   Enterprise Linux 5：

```
# rpm -Uvh http://dl.fedoraproject.org/pub/epel/5/i386/epel-release-5-4.noarch.rpm
```

*   Enterprise Linux 6：

```
# rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
```

#### 安装 Puppet Labs 仓库

你可以通过类似的方式在 Linux 5 和 6 上安装 Puppet Labs 仓库：

*   Enterprise Linux 5：

```
# rpm -ivh http://yum.puppetlabs.com/el/5/products/i386/puppetlabs-release-5-7.noarch.rpm
```

*   Enterprise Linux 6：

```
# rpm -ivh http://yum.puppetlabs.com/el/6/products/i386/puppetlabs-release-6-7.noarch.rpm
```

#### 安装 EPEL 和 Puppet Labs 软件包

在主服务器上，你需要从 EPEL 或 Puppet Labs 仓库安装 `puppet`、`puppet-server` 和 `facter` 软件包：

```
# yum install puppet puppet-server facter
```



`puppet`包包含客户端代理，`puppet-server`包包含主服务端，而`facter`包包含系统库存工具 Facter。如前所述，Facter 收集关于主机的信息（即*facts*），这些信息用于帮助定制 Puppet 配置。

在客户端代理上，只需安装必备组件以及`puppet`和`facter`包：

```
# yum install puppet facter
```

### 通过 RubyGems 安装

与大多数基于 Ruby 的应用程序类似，Puppet 和 Facter 也可以通过 RubyGems 安装。为此，您需要安装 Ruby 以及适合您操作系统的 RubyGems 包。在 Red Hat、CentOS、Fedora、SUSE/SLES、Debian 和 Ubuntu 上，此包名为`rubygems`。安装此包后，即可使用`gem`命令，然后通过`gem`安装 Puppet 和 Facter，如下所示：

```
# gem install puppet facter
```

### 在 Debian 和 Ubuntu 上安装

对于 Debian 和 Ubuntu，`puppet`包包含 Puppet 客户端代理，而`puppetmaster`包包含主服务端。在主服务端上，需要安装以下内容：

```
# apt-get install puppet puppetmaster
```

在客户端代理上，只需安装`puppet`包：

```
# apt-get install puppet
```

![image](img/sq.jpg) **注意**：安装`puppet`、`puppetmaster`和`facter`包时，如果尚未安装某些必备组件（如 Ruby 本身），它们也会一并安装。

若要获取最新版本的 Puppet，可以使用以下 Puppetlabs 仓库：

*   Debian Wheezy：

```
# wget http://apt.puppetlabs.com/puppetlabs-release-wheezy.deb
# dpkg -i puppetlabs-release-wheezy.deb
# apt-get update
```

*   Ubuntu Precise：

```
# wget http://apt.puppetlabs.com/puppetlabs-release-precise.deb
# dpkg -i puppetlabs-release-precise.deb
# apt-get update
```

根据不同的 Debian 和 Ubuntu 版本，将`"precise"`替换为其他代号。

### 在 OpenIndiana 上安装

在 OpenIndiana 上安装 Puppet 需要先安装 Ruby，然后通过 RubyGem 安装 Puppet 和 Facter。首先使用`pkg`命令安装 Ruby：

```
# pkg install ruby-18
```

安装`ruby-18`包时，RubyGems 会默认安装。之后即可使用`gem`命令安装 Puppet：

```
# gem install puppet facter
```

现在`puppet`和`facter`二进制文件已安装到此文件夹中：

```
/var/ruby/1.8/gem_home/bin/
```

### 在 Solaris 10 和 11 上安装

Solaris 没有 Puppet 的原生包，因此需要通过 OpenCSW 包、RubyGems 或源码进行安装。OpenCSW（`http://www.opencsw.org/about`）是一个社区主导的 Solaris 软件打包项目。他们为 Solaris 10 和 Solaris 11 提供了预构建的 Puppet 包。截至撰写本文时，同时存在`puppet3`包和`puppet`包。我们将使用`puppet3`包来获取稳定的 3.x 版本。

1.  首先，安装 OpenCSW。

```
# pkgadd -d http://get.opencsw.org/now
```

2.  然后，安装 Puppet 及其依赖项：

```
# pkgutil --install puppet3
```

安装完成后，Puppet 将位于`/opt/csw/bin`目录下。

### 从源码安装

您也可以从源码压缩包安装 Puppet 和 Facter。但此方法不推荐，因为它会使跨多主机升级、卸载和管理 Puppet 变得困难。要执行此操作，您需要确保已安装某些必备组件，例如 Ruby 及其库（可通过主机相应的包管理器或再次从源码安装）。

1.  首先，从 Puppet Labs 网站下载 Facter 压缩包：

```
$ cd /tmp
$ wget http://downloads.puppetlabs.com/facter/facter-1.6.18.tar.gz
```

2.  解压压缩包并运行`install.rb`脚本来安装 Facter：

```
$ tar -zxf facter-1.6.18.tar.gz
$ cd facter-1.6.18
# ./install.rb
```

这会将 Facter 安装到主机上 Ruby 库的默认路径中，例如在许多 Linux 发行版中为`/usr/lib/ruby/`。

3.  接下来，使用相同流程下载并安装 Puppet。



```shell
$ cd /tmp
$ wget http://downloads.puppetlabs.com/puppet/puppet-3.1.1.tar.gz
$ tar -zxf puppet-3.1.1.tar.gz
$ cd puppet-3.1.1
# ./install.rb
```

与 Facter 的安装步骤类似，这会将 Puppet 安装到主机上 Ruby 库的默认路径中。

![image](img/sq.jpg) **注意** 你可以在 `http://puppetlabs.com/misc/download-options/` 找到最新的 Puppet 和 Facter 版本。

### 在 Microsoft Windows 上安装

Puppet 目前不支持在 Microsoft Windows 上运行 Puppet 主服务器。你需要一台 Unix/Linux 的 Puppet 主服务器来实现客户端-服务器模式，或者你也可以在无主模式下运行 Puppet。

#### 通过图形界面在 Microsoft Windows 上安装

要通过图形界面在 Microsoft Windows 上安装，请执行以下步骤：

1.  从 `http://downloads.puppetlabs.com/windows/` 下载最新的开源 MSI 安装包（该 MSI 文件包含了 Puppet 的所有依赖，包括 Ruby 和 Facter）。
2.  以管理员身份运行该 MSI 安装包，并按照安装向导操作（图 1-4）。

![9781430260400_Fig01-04.jpg](img/9781430260400_Fig01-04.jpg)

图 1-4. 开始安装 Puppet

3.  你需要向安装程序提供你的 Puppet 主服务器名称（图 1-5）。之后，Puppet 将作为 Windows 服务开始运行。安装完成后，你将看到 图 1-6 所示的界面。

![9781430260400_Fig01-05.jpg](img/9781430260400_Fig01-05.jpg)

图 1-5. 配置 Puppet

![9781430260400_Fig01-06.jpg](img/9781430260400_Fig01-06.jpg)

图 1-6. Puppet 安装完成

有关更多信息，例如自动化安装，请参阅 `http://docs.puppetlabs.com/windows/installing.html` 上的 Windows 安装文档。

#### 使用 PowerShell 在 Microsoft Windows 上安装

许多 Windows 管理员，尤其是在云运维领域的管理员，已经开始使用 PowerShell 进行远程管理和脚本化安装。要安装开源 Puppet，你首先必须从 `Puppetlabs.com` 下载 Puppet MSI 安装程序。有两种方法可以做到这一点：较旧版本的 PowerShell 应使用列表 1-2 中的命令，而 3 及更高版本可以使用列表 1-3 中的命令。

**列表 1-2**. 在 PowerShell 2 及更早版本上下载 Puppet MSI

```powershell
$downloads = $pwd
$webclient = New-Object System.Net.WebClient
$url = http://puppetlabs.com/downloads/windows/puppet-3.2.3.msi
$file = "$downloads/puppet.msi"
$webclient.DownloadFile($url,$file)
```

PowerShell 3 及更高版本可以使用 `Invoke-WebRequest` 命令下载 MSI，如列表 1-3 所示。

**列表 1-3**. 在 PowerShell 3 及更高版本上下载 Puppet MSI

```powershell
$url = "http://puppetlabs.com/downloads/windows/puppet-3.2.3.msi"
Invoke-WebRequest -Uri $url -OutFile puppet.msi
```

你会在屏幕上看到一个进度条。下载 MSI 后，使用 `msiexec` 安装它，如下所示。这里我们实际通过 `cmd.exe` 来执行，因为 `msiexec` 目前在 PowerShell 中无法正常工作。

```shell
cmd /c "msiexec /qn /i puppet.msi /l*v install.log"
```

通过使用 `/qn` 参数传递给 `msiexec`，我们实现了静默和无交互安装，这意味着不会向我们询问任何问题，也不会弹出任何对话框。整个操作可以通过远程 PowerShell 或脚本完成。`/l*v install.log` 参数使安装程序将其日志发送到当前目录下的 `install.log` 文件。如果安装成功，你应在 `install.log` 文件的末尾看到“Installation Successful”字样。

我们可以通过运行 `puppet.bat` 脚本来验证 Puppet 是否已正确安装，如下所示：



```
& 'C:\Program Files (x86)\Puppet Labs\Puppet\bin\puppet.bat' --version
```

MSI 安装程序在静默模式下运行时，会选择 `puppet` 作为 Puppet 主服务器和 CA 服务器。如果要覆盖这些变量，可以使用清单 1-4 中所示的环境变量。

**清单 1-4**。配置 Puppet 安装

```
cmd /c "msiexec /qn PUPPET_MASTER_SERVER=master.example.com PUPPET_CA_SERVER=puppetcat.example.com /i puppet.msi /l*v install.log"
```

遗憾的是，在撰写本文时，您无法设置其他配置变量，因此必须使用记事本或其他编辑器手动修改 `puppet.conf`：

```
notepad 'C:\ProgramData\PuppetLabs\puppet\etc\puppet.conf'
```

## 在 Mac 上安装

本节将介绍如何通过 GUI 和 CLI 在 Mac OS X 上安装 Puppet。

### 通过图形化安装程序在 Apple Mac OS X 上安装开源 Puppet

从 Puppet Labs 网站 `puppetlabs.com` 下载 Facter 和 Puppet 的 `.dmg` 文件。

然后挂载 `.dmg` 文件，并确认您拥有两个 Apple Package 安装程序，如图 1-7 所示。

![9781430260400_Fig01-07.jpg](img/9781430260400_Fig01-07.jpg)

图 1-7。Mac OSX pkg 文件

双击 Facter 纸板箱图标，进入图 1-8 所示的欢迎屏幕。

![9781430260400_Fig01-08.jpg](img/9781430260400_Fig01-08.jpg)

图 1-8。Facter 安装程序

如图图 1-9 所示，获取管理员权限，然后单击“安装软件”。

![9781430260400_Fig01-09.jpg](img/9781430260400_Fig01-09.jpg)

图 1-9。输入您的管理员密码

安装完成后，您将看到图 1-10 所示的屏幕。

![9781430260400_Fig01-10.jpg](img/9781430260400_Fig01-10.jpg)

图 1-10。Facter 安装完成

太好了！Facter 现已安装完毕。现在双击 Puppet 纸板箱以安装它。将出现图 1-11 所示的屏幕。

![9781430260400_Fig01-11.jpg](img/9781430260400_Fig01-11.jpg)

图 1-11。输入您的管理员凭据

再次获取管理员权限，然后单击“安装软件”按钮（图 1-11）。

Puppet 现已安装完毕！您可以使用 `puppet –version` 来验证安装，如图 1-12 所示。在此情况下，Puppet 安装程序不会提示输入 Puppet 主服务器。如果您想使用除 DNS 名称 `puppet` 之外的其他服务器，则必须创建包含 `server=puppet-master.pro-puppet.com` 的 `/etc/puppet/puppet.conf`。

![9781430260400_Fig01-12.jpg](img/9781430260400_Fig01-12.jpg)

图 1-12。使用 `puppet –version` 验证安装

### 通过命令行在 Apple Mac OS X 上安装开源 Puppet

从 `http://downloads.puppetlabs.com/mac/` 下载最新的 `facter` 和 `puppet` 软件包。

下载 `.dmg` 文件后，您可以通过以下命令行说明进行安装：

```
$ curl -O http://downloads.puppetlabs.com/mac/facter-1.7.2.dmg
$ hdiutil mount facter-1.7.2.dmg
$ installer -package /Volumes/facter-1.7.2/facter-1.7.2.pkg/ -target /Volumes/Macintosh\ HD
$ hdutil unmount /Volumes/facter-1.7.2
```

接下来安装 Puppet：

```
$ curl -O  https://downloads.puppetlabs.com/mac/puppet-3.2.3.dmg
$ hdiutil mount puppet-3.2.3.dmg
$ installer -package /Volumes/puppet-3.2.3/puppet-3.2.3.pkg -target /Volumes/Macintosh\ HD
$ hdutil unmount /Volumes/puppet-3.2.3/
```

此时，您可以通过 `cron` 或 `puppet apply` 运行 Puppet。要设置一个 `launchd` 作业以守护进程模式运行它，请参考官方文档。



```
http://docs.puppetlabs.com/guides/installation.html#mac-os-x
```

## 在其他平台上安装

刚才我们介绍了如何在一些主流平台上安装 Puppet。实际上，Puppet 还可以安装在多种其他平台上，包括：

* 通过 `http://software.opensuse.org/` 在 SLES/OpenSuSE 上安装
* 通过 Portage 在 Gentoo 上安装
* 通过 Mandriva contrib 仓库在 Mandrake 和 Mandriva 上安装
* 通过 ports tree 在 FreeBSD 上安装
* 通过 pkgsrc 在 NetBSD 上安装
* 通过 ports tree 在 OpenBSD 上安装
* 通过 ArchLinux AUR 在 ArchLinux 上安装

![image](img/sq.jpg) **注意** 你可以在 `https://puppetlabs.com/misc/download-options` 找到完整的其他操作系统列表和具体安装说明。

Puppet 也可以在部分网络设备上运行，例如 BIG-IP F5 设备和部分 Juniper 网络设备。F5 属于高级配置，需要通过代理代理进行配置。阅读 `https://puppetlabs.com/blog/managing-f5-big-ip-network-devices-with-puppet/` 了解如何使用 Puppet 配置 F5。部分较新的 Juniper 设备原生支持运行 Puppet。Puppet 可以通过名为 `jpuppet` 的 Juniper 软件包进行安装。相关下载和更多信息可在 `https://puppetlabs.com/solutions/juniper-networks/` 获取。

Puppet 的 tarball 压缩包中的 `ext` 目录下也包含一些打包制品；例如，其中包含一个 RPM 规范文件和 OS X 构建脚本，可用于为兼容的操作系统创建你自己的软件包。现在你已在选定平台上安装好 Puppet，可以开始配置了。

## 配置 Puppet

首先，我们来配置一个作为配置服务器的 Puppet 主服务器。我们将了解 Puppet 的配置文件、如何配置网络和防火墙访问，以及如何启动 Puppet 主服务器。请记住，我们将探讨的是 Puppet 的客户端-服务器模式。在这种模式下，Puppet 主服务器存储配置数据，Puppet 代理通过 SSL 连接并拉取所需的配置（请回顾图 1-2）。

在大多数平台上，Puppet 的配置位于 `/etc/puppet` 目录下。Puppet 的主配置文件名为 `puppet.conf`，在 Unix/Linux 操作系统上存储于 `/etc/puppet/puppet.conf`，在 Windows 上则存储于 `C:\ProgramData\PuppetLabs\puppet\etc\`。安装 Puppet 时很可能已经创建了这个文件，但如果没有创建，你可以使用以下命令创建一个简单的文件：

```
$ cd /etc/puppet/
$ puppet master --genconfig > puppet.conf
```

![image](img/sq.jpg) **注意** 我们假设你的操作系统使用 `/etc/` 目录来存储配置文件，这与大多数 Unix/Linux 操作系统和发行版一致。如果你使用的是 Microsoft Windows 这类不遵循此规则的平台，请替换 `puppet.conf` 配置文件的实际路径。但请注意，Puppet 主服务器无法在 Windows 上运行。

`puppet.conf` 配置文件的构建方式与 INI 风格的配置文件非常相似，并分为多个章节。每个章节用于配置 Puppet 的特定组件。例如，`[agent]` 章节配置 Puppet 代理，`[master]` 章节配置 Puppet 主服务器二进制程序。此外，还有一个名为 `[main]` 的全局配置章节。Puppet 的所有组件都会应用在 `[main]` 章节中设置的选项。

在此阶段，我们只需向 `puppet.conf` 文件中添加一个条目 `server`。`server` 选项用于指定 Puppet 主服务器的名称。我们将这个服务器值添加到 `[main]` 章节中（如果文件中不存在该章节，请创建它）。

```
[main]
server=puppet.example.com
```

请将 `puppet.example.com` 替换为你主机的完全限定域名。

![image](img/sq.jpg) **注意** 我们将在后续章节中探讨 `puppet.conf` 文件中的其他选项。

我们建议你为 Puppet 主服务器主机创建一个 DNS CNAME 记录，例如 `puppet.pro-puppet.com`，并将其添加到你的 `/etc/hosts` 文件或 DNS 配置中：

好的，作为一名高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例，将给定的英文文本翻译成中文。


```bash
# /etc/hosts
127.0.0.1 localhost
192.168.0.1 puppet.pro-puppet.com puppet
```

为 Puppet 配置好相应的 DNS 后，我们需要添加 `site.pp` 文件，该文件包含了我们要管理的基本配置项。

## `site.pp` 文件

`site.pp` 文件告诉 Puppet 从哪里加载配置以及为我们的客户端加载什么配置。我们将把这个文件存储在 `/etc/puppet` 目录下一个名为 `manifests` 的目录中。

> **注意**: *清单* 是 Puppet 对包含配置信息的文件的术语。清单文件的后缀为 `.pp`。Puppet 语言就写在这些文件中。

这个目录和文件通常在安装 Puppet 软件包时已经创建好了。如果尚未创建，请立即创建该目录和文件：

```bash
# mkdir /etc/puppet/manifests
# touch /etc/puppet/manifests/site.pp
```

我们将在本章稍后部分向此文件添加一些配置，但现在我们只需要这个文件存在即可。

> **注意**: 你也可以分别使用 `manifestdir` 和 `manifest` 配置选项来覆盖 `manifests` 目录和 `site.pp` 文件的名称和位置。这些选项在 `puppet.conf` 配置文件的 `[master]` 部分中设置。完整的配置选项列表请参见 `http://docs.puppetlabs.com/references/stable/configuration.html`。我们将在本书中讨论各种其他选项。

## 防火墙配置

Puppet master 运行在 TCP 端口 `8140` 上。此端口需要在您的 master 防火墙（以及所有中间防火墙和网络设备）上开放，并且您的客户端必须能够路由并连接到 master。为此，您需要在 master 上设置一个适当的防火墙规则，例如针对 Netfilter 防火墙的以下规则：

```bash
$ iptables -A INPUT -p tcp -m state --state NEW --dport 8140 -j ACCEPT
```

此行允许从任何地方访问 TCP 端口 `8140`。如果可能，您应该将此访问限制在需要访问您的 Puppet master 的网络内。例如：

```bash
$ iptables -A INPUT -p tcp -m state --state NEW -s 192.168.0.0/24 --dport 8140 -j ACCEPT
```

这里，我们将对端口 `8140` 的访问限制在了 `192.168.0.0/24` 子网内。

> **注意**: 您可以为其他操作系统的防火墙（例如 `pf` 或 Windows 防火墙）创建类似的规则。Puppet 客户端和 Puppet master 之间的流量通过 SSL 加密，并由客户端 x509 证书进行身份验证。

## 启动 Puppet Master

Puppet master 可以通过 init 脚本或其他初始化系统（例如大多数 Linux 发行版上的 `upstart` 或 `systemd`）启动。在 Red Hat 或 Debian 上，我们可以使用 `service` 命令运行 init 脚本，如下所示：

```bash
# service puppetmaster start
```

其他平台应使用其相应的服务管理工具。

> **注意**: 在基于 Red Hat 的主机上，守护进程的输出可以在 `/var/log/messages` 中查看；在 Debian 和 Ubuntu 主机上，可以在 `/var/log/syslog` 中查看。在大多数操作系统上，Puppet 默认会通过守护进程功能记录到 Syslog。您可以在操作系统相应的位置和文件中找到守护进程的输出。在 Microsoft Windows 上，Puppet 日志会记录到 `C:\ProgramData\PuppetLabs\puppet\var\log`。

启动守护进程将初始化您的 Puppet 环境，创建一个本地证书颁发机构 (CA)，以及 master 的证书和密钥，并打开相应的网络套接字以等待客户端连接。您可以在 `/var/lib/puppet/ssl` 目录中查看 Puppet 的 SSL 信息和证书。

```bash
# ls -l /var/lib/puppet/ssl/
drwxrwx--- 5 puppet puppet 4096 Apr 11 04:05 ca
drwxr-xr-x 2 puppet root   4096 Apr 11 04:05 certificate_requests
drwxr-xr-x 2 puppet root   4096 Apr 11 04:05 certs
-rw-r--r-- 1 puppet puppet  918 Apr 11 04:05 crl.pem
drwxr-x--- 2 puppet root   4096 Apr 11 04:05 private
drwxr-x--- 2 puppet root   4096 Apr 11 04:05 private_keys
drwxr-xr-x 2 puppet root   4096 Apr 11 04:05 public_keys
```

master 上的目录包含您的 CA、来自客户端的证书请求、master 的证书以及所有客户端的证书。

> **注意**: 您可以在 master 的 `puppet.conf` 中使用 `ssldir` 选项覆盖 SSL 文件的位置。关于 Puppet 内部 CA 的更多信息，请参见第 4 章。

您也可以从命令行运行 Puppet master 来帮助测试和调试问题。我们建议在初始测试 Puppet 时这样做。为此，我们按如下方式启动 Puppet master 守护进程：

```bash
# puppet master --verbose --no-daemonize
```

`--verbose` 选项输出详细日志，`--no-daemonize` 选项使守护进程保持在前台并将输出重定向到标准输出。您还可以添加 `--debug` 选项以从守护进程生成更详细的调试输出。

### 单一二进制文件

Puppet 的所有功能都可以通过一个单一的二进制文件 `puppet` 实现，类似于 Git 这类工具的风格。这意味着您可以通过运行以下命令来启动 Puppet master：

```bash
# puppet master
```

代理功能也可以通过相同的方式使用：

```bash
# puppet agent
```

您可以通过运行 `help` 命令查看 `puppet` 二进制文件提供的所有可用功能的完整列表：

```bash
$ puppet help
```

并且，您可以通过添加 `subcommand` 选项来获取任何 Puppet 子命令的帮助：

```bash
$ puppet help subcommand
```

## 连接我们的第一个代理

配置并启动 Puppet master 后，您就可以配置并启动您的第一个代理了。正如我们之前提到的，在代理上，您需要使用操作系统的包管理系统安装相应的软件包，通常是 `puppet` 和 `facter`。我们将在名为 `node1.pro-puppet.com` 的主机上安装一个客户端，然后连接到我们的 `puppet.pro-puppet.com` master。

连接第一个客户端时，我们希望通过命令行而不是作为服务来运行 Puppet 代理。这将使我们能够在连接时看到发生了什么。Puppet 代理守护进程使用 `puppet agent` 运行，您可以在清单 1-5 中看到与 master 的连接已建立。

***清单 1-5***. Puppet 客户端连接到 Puppet master

```bash
node1# puppet agent --test --server= puppet.pro-puppet.com
Info: Creating a new SSL key for node1.pro-puppet.com
Info: Caching certificate for ca
Info: Creating a new SSL certificate request for node1.pro-puppet.com
Info: Certificate Request fingerprint (SHA256): 6F:0D:41:14:BD:2D:FC:CE:1C:DC:11:1E:26:07:4C:08:D0:C7:E8:62:A5:33:E3:4B:8B:C6:28:C5:C8:88:1C:C8
Exiting; no certificate found and waitforcert is disabled
```

在清单 1-5 中，我们使用三个选项执行了 Puppet 代理。第一个选项 `--server` 指定要连接的 Puppet master 的名称或地址。

> **提示**: 您也可以在 Puppet master 上运行 Puppet 客户端，但我们将从更传统的客户端-服务器方法开始。是的，这意味着您可以使用 Puppet 来管理它自己！

> **提示**: 如果我们不指定服务器，Puppet 将查找名为 "puppet" 的主机。为您的 Puppet master 创建一个 CNAME（例如 `puppet.pro-puppet.com`）通常是个好主意。此外，Puppet 能够查询 SRV 记录以找到 Puppet master 和 Puppet CA 服务器的位置。有关此内容的更多信息，请参见第 4 章。

我们也可以在客户端的 `/etc/puppet/puppet.conf` 配置文件的 main 部分指定此内容：

```ini
# /etc/puppet/puppet.conf
[main]
server=puppet.pro-puppet.com
```


好的，作为高级文档工程师和翻译员，我将遵循您的注意事项和示例，将给定的英文文本翻译成中文。


你的客户端必须能够解析主服务器的主机名才能连接（这就是为什么在客户端上的`/etc/hosts`文件中设置 Puppet CNAME 或指定 Puppet 主服务器很有用）。`--test`选项会让 Puppet 客户端在前台运行，输出到标准输出，并在运行完成后退出。默认情况下，Puppet 客户端作为守护进程运行，`puppet agent`命令会将 Puppet 守护进程 fork 到后台并立即退出。

在清单 1-5 中，你可以看到我们连接的输出。代理已经创建了一个证书签名请求和一个私钥来保护我们的连接。Puppet 使用 SSL 证书来验证主服务器和代理之间的连接。代理将证书请求发送到主服务器，并等待主服务器签名并返回证书。

此时，代理在发送其证书签名请求（CSR）后退出。代理需要在 CA 签署 CSR 后重新运行以签到并运行 Puppet。你可以配置`puppet agent`不退出，而是保持活动状态并定期轮询等待 CSR 被签署。此配置称为`waitforcert`，通常仅在你在主服务器上同时启用了自动签署证书时才有用。本章稍后会详细介绍这一点。

![image](img/sq.jpg) **注意** 你可以使用`--waitforcert`选项更改 Puppet 代理等待的时间。你可以指定一个以秒为单位的时间，或指定 0 表示不等待证书，在这种情况下代理将退出。

**完成连接**

为了完成连接并验证我们的代理，我们现在需要签署代理发送给主服务器的证书。我们在主服务器上使用`puppet cert`（或`puppetca`二进制文件）来执行此操作：

```
puppet# puppet cert list
"node1.pro-puppet.com" (SHA256) 6F:0D:41:14:BD:2D:FC:CE:1C:DC:11:1E:26:07:4C:08:D0:C7:E8:62:A5:33:E3:4B:8B:C6:28:C5:C8:88:1C:C8
```

![image](img/sq.jpg) **提示** 你可以在`http://docs.puppetlabs.com/guides/tools.html`找到 Puppet 附带的二进制文件的完整列表。

`list`选项会显示所有等待签署的证书。然后我们可以使用`sign`选项签署我们的证书：

```
puppet# puppet cert sign node1.pro-puppet.com
Notice: Signed certificate request for node1.pro-puppet.com
Notice: Removing file Puppet::SSL::CertificateRequest node1.pro-puppet.com at '/var/lib/puppet/ssl/ca/requests/node1.pro-puppet.com.pem'
```

你可以使用`puppet cert sign --all`命令签署所有等待的证书。

![image](img/sq.jpg) **注意** 除了单独签署每个证书外，你还可以启用 *自动签署* 模式。在此模式下，来自指定 IP 地址或地址范围的所有传入连接都会被自动签署。这显然有一些安全影响，并且只应在你认为没问题的情况下使用。你可以在`http://docs.puppetlabs.com/guides/faq.html#why-shouldn-t-i-use-autosign-for-all-my-clients`找到更多详细信息。

在客户端上，签署证书两分钟后，你应该会看到以下条目（或者你可以停止并重新启动 Puppet 代理，而不是等待两分钟）：

```
# puppet agent --test
Info: Retrieving plugin
Info: Caching catalog for node1.pro-puppet.com
Info: Applying configuration version '1365655737'
Notice: Finished catalog run in 0.13 seconds
```

代理现在已通过主服务器验证，并且您可能会看到另一条消息：

```
# puppet agent -t
Info: Retrieving plugin
Error: Could not retrieve catalog from remote server: Error 400 on SERVER: Could not find default node or by name with 'node1.example.com , node1' on node node1.pro-puppet.com
Warning: Not using cache on failed catalog
Error: Could not retrieve catalog; skipping run
```

代理已连接，我们已签署的证书已验证了与主服务器的会话。但是，主服务器没有任何可用于我们的 Puppet 节点`node1.pro-puppet.com`的配置，因此我们收到了错误消息。我们现在必须为主服务器上的此代理添加一些配置。

![image](img/sq.jpg) **警告** 确保主服务器和代理上的时间准确很重要。SSL 连接依赖于主机上的时钟正确。如果时钟不正确，您的连接可能会失败，并显示一条错误，指出您的证书不受信任。您应该使用像 NTP（网络时间协议）这样的东西来确保主机时钟准确。快速同步多个服务器的一种方法是在每台服务器上运行`ntpdate bigben.cac.washington.edu`。这将执行一次性 NTP 同步。

**创建第一个配置项**

让我们更深入地了解 Puppet 的组件、配置语言和功能。您之前了解到，Puppet 将包含配置数据的文件描述为清单。Puppet 清单由许多主要组件组成：

*   资源：单独的配置项
*   文件：您可以提供给代理的物理文件
*   模板：可用于填充文件的模板文件
*   节点：指定每个代理的配置
*   类：资源的集合
*   定义：资源的复合集合

这些组件被包装在一个配置语言中，该语言包含变量、条件语句、数组和其他特性。在本章后面，我们将向您介绍 Puppet 语言及其元素的基础知识。在下一章中，我们将通过引导您实现一个使用 Puppet 管理的多代理站点，来扩展您对该语言的了解。

除了这些组件之外，Puppet 还有一个“模块”的概念，它是一个包含资源、类、定义、文件和模板的可移植清单集合。我们稍后很快会看到我们的第一个模块。

**添加节点定义**

让我们将第一个节点定义添加到`site.pp`中。在 Puppet 清单中，代理是使用`node`语句定义的。

您可以在清单 1-6 中看到我们将要添加的节点定义。

***清单 1-6***. 我们的节点配置

```
node 'node1.pro-puppet.com' {
    package { 'vim':
      ensure => present,
    }
}
```

对于节点定义，我们指定节点名称（用单引号括起来），然后在花括号`{ }`内指定适用于它的配置。客户端名称可以是主机名或客户端的完全限定域名。在这个阶段，您不能使用通配符（例如`*.pro-puppet.com`）指定节点，但可以使用正则表达式，如下所示：

```
node /^www\d+\.pro-puppet\.com/ {
   ...
}
```

此示例将匹配所有来自`pro-puppet.com`域且主机名为`www1`、`www12`、`www123`等的节点。

接下来，我们在节点定义中指定一个资源块。这与我们之前介绍 Puppet DSL 时使用的资源块相同。它将确保`vim`包已安装在主机`node1.pro-puppet.com`上。

我们可以在`node1`上运行 Puppet 并查看它执行了哪些操作：

```
root@node1:∼# puppet agent --test
Info: Retrieving plugin
Info: Caching catalog for node1.pro-puppet.com
Info: Applying configuration version '1375079547'
Notice: /Stage[main]//Node[node1]/Package[vim]/ensure: ensure changed 'purged' to 'present'
Notice: Finished catalog run in 4.86 seconds
```

我们可以看到 Puppet 已经安装了`vim`包。通常，最佳实践不是在节点级别定义资源；这些资源应该属于类和模块。让我们删除`vim`资源，并包含`sudo`类（清单 1-7）。

***清单 1-7***. 我们的节点配置



```node 'node1.pro-puppet.com' {
  include sudo
}
```

在此节点定义中，我们指定了一个 `include` 指令；它指定了一组配置，称为一个*类*，我们希望将其应用于主机。有两种方式可以包含一个类：

```node /node1/ {
  include ::sudo
}

node /node2/ {
  class { '::sudo':
     users => ['tom', 'jerry'],
  }
}
```

第一种语法简洁明了。第二种语法允许将*参数*传递给该类。此特性通常被称为*参数化类*，它允许以通用方式编写类，然后进行具体应用，从而提高 Puppet 代码的可重用性。请注意，包含类的语法与普通 Puppet 资源的语法非常相似。*模块*是 Puppet 代码、清单、Puppet 类、文件、模板、事实和测试的独立集合，所有内容都针对特定的配置任务。模块通常具有很高的可重用性和可共享性。双冒号语法明确指示 Puppet 使用顶层作用域来查找 `sudo` 模块。您将在第 2 章中了解更多相关内容。

> **注意** Puppet 也有一个继承模型，您可以让一个节点从另一个节点继承值。您应避免这样做。有关更多信息，请参考 `http://docs.puppetlabs.com/puppet/latest/reference/lang_node_definitions.html#inheritance`。

## 创建我们的第一个模块

节点配置的下一步是创建一个 `sudo` 模块。同样，模块是清单、资源、文件、模板、类和定义的集合。单个模块将包含配置特定应用程序所需的一切。例如，它可以包含配置 Apache 或主机上的 `sudo` 命令所需的全部资源（在清单文件中指定）、文件和关联配置。我们将创建一个 `sudo` 模块和一个 `sudo` 类。

每个模块都需要一个特定的目录结构和一个名为 `init.pp` 的文件。此结构允许 Puppet 自动加载模块。为了执行此自动加载，Puppet 会检查一系列称为*模块路径*的目录。此路径在 `puppet.conf` 文件的 `[master]` 部分中使用 `modulepath` 配置选项进行配置。默认情况下，Puppet 在 `/etc/puppet/modules` 和 `/usr/share/puppet/modules` 目录中查找模块，但如有需要，您也可以添加其他位置：

```[master]
modulepath = /etc/puppet/modules:/var/lib/puppet/modules:/opt/modules
```

## 模块结构

让我们从清单 1-8 中的模块目录和文件结构开始创建。我们将在 `/etc/puppet/modules` 目录下创建此结构。我们将模块命名为 `sudo`。模块（和类）必须是由字母、数字、下划线和连字符组成的普通单词。

**清单 1-8.** 模块结构

```# mkdir –p /etc/puppet/modules/sudo/{files,templates,manifests}
# touch /etc/puppet/modules/sudo/manifests/init.pp
```

`manifests` 目录将存放我们的 `init.pp` 文件和任何其他配置。`init.pp` 文件是模块的核心，每个模块都应有一个。`files` 目录将存放我们希望作为模块一部分提供的任何文件。`templates` 目录将包含模块可能使用的任何模板。

## `init.pp` 文件

现在让我们查看 `sudo` 模块内部，从 `init.pp` 文件开始，如清单 1-9 所示。

**清单 1-9.** `sudo` 模块的 `init.pp` 文件

```class sudo {

package { 'sudo':
    ensure => present,
  }

if $::osfamily == 'Debian' {
    package { 'sudo-ldap':
      ensure  => present,
      require => Package['sudo'],
    }
  }

file { '/etc/sudoers':
    owner   => 'root',
    group   => 'root',
    mode    => '0440',
    source  => "puppet://$::server/modules/sudo/etc/sudoers",
    require => Package['sudo'],
  }
}
```

我们的 `sudo` 模块的 `init.pp` 文件包含一个类，这个类也被称为 `sudo`。该类中有三个资源：两个包资源和一个文件资源。第一个包资源确保安装了 `sudo` 包，即 `ensure => present`。第二个包资源使用 Puppet 的 if/else 语法来为 `sudo-ldap` 包的安装设置一个条件。

> **注意** Puppet 还有另外两个条件语句：case 语句和选择器语法。您可以在 `http://docs.puppetlabs.com/guides/more_language.html#conditionals` 查看有关 Puppet 条件语法的更多细节。

> **警告** `==` 比较运算符不区分大小写。要对字符串执行区分大小写的比较，您必须使用正则表达式运算符 `=~`，并且必须完全限定正则表达式；例如，`$osfamily =~ /^Debian$/`。

Puppet 会为每个连接的客户端检查 `operatingsystem` 事实的值。如果 `$::osfamily` 事实的值是 `Debian`，那么 Puppet 应该安装 `sudo-ldap` 包。操作系统家族只是 Puppet 用于指代二进制兼容的发行版分组的名称；例如，Debian、Ubuntu 和 Mint 都属于 `Debian` 操作系统家族。

> **注意** 我们之前在本章中讨论过 Facter 及其值。每个事实都可以作为变量使用，其名称在 Puppet 清单中以 `$` 符号为前缀。事实在所谓的*顶层作用域*中可用，这意味着我们使用 `$::`*变量*语法。关于变量作用域的更多内容将在后续章节中介绍。

最后，在这个资源中，我们还指定了一个新属性 `require`。

`require` 属性是一个元参数。元参数是 Puppet 框架的一部分资源属性，不属于特定类型。它们对资源执行操作，并且可以为任何类型的资源指定。

`require` 元参数在 `Package["sudo-ldap"]` 资源和 `Package["sudo"]` 资源之间创建了依赖关系。在这种情况下，将 `require` 元参数添加到资源中告诉 Puppet，`Package["sudo-ldap"]` 资源需要 `Package["sudo"]` 资源。因此，`Package["sudo"]` 资源必须且将会首先被安装。

关系是 Puppet 的一个重要部分。它们允许您在主机上的配置组件之间实例化真实世界中的关系。网络就是一个很好的例子。主机上的许多资源，例如 Web 服务器或 MTA（邮件传输代理），在激活之前都依赖于网络配置完成并处于活动状态。关系允许您指定某些资源（例如配置网络的资源）在其他资源（例如配置 Web 服务器或 MTA 的资源）之前被处理。

关系的作用远不止于此。Puppet 还可以在资源之间构建触发关系。例如，如果一个文件资源发生更改，您可以告诉 Puppet 重启一个服务资源。这意味着您可以更改服务的配置文件，并使该更改触发该服务的重启，以确保它使用更新后的配置运行。我们将在第 3 章中看到更多关于这些关系和其他元参数的内容。

> **注意** 您可以在 `http://docs.puppetlabs.com/references/stable/metaparameter.html` 查看可用元参数的完整列表。



`sudo`类中的最后一个资源是文件资源`File["/etc/sudoers"]`，它管理`/etc/sudoers`文件。前三个属性允许我们指定文件的`owner`、`group`和权限。在此例中，文件属于`root`用户和用户组，且`mode`设置为`0440`（`mode`通常使用八进制表示法）。下一个属性`source`允许 Puppet 从 Puppet 源获取文件并交付给客户端。该属性的值是 Puppet 源的名称以及要获取的文件的位置和名称：

```
puppet://$::server/modules/sudo/etc/sudoers
```

我们来分解这个值。`puppet://`部分指定 Puppet 将使用 Puppet 文件服务器协议来获取文件。

![image](img/sq.jpg) **注意** Puppet 文件服务器内置于 Puppet 主服务器中。Puppet 客户端可以从 Puppet 主服务器同步文件，或使用 HTTP 或`rsync`从其他源下载文件。

`$::server`变量包含 Puppet 服务器的主机名。

![image](img/sq.jpg) **提示** 一个方便的捷径是直接移除服务器名称。这样 Puppet 将使用客户端当前连接到的任何服务器；例如，我们的源行将变为`puppet:///modules/sudo/etc/sudoers`。

源值的下一部分告诉 Puppet 在哪里查找文件。这相当于网络文件共享的路径。此共享的第一部分是`modules`，它告诉我们文件存储在模块中。接下来我们指定包含文件的模块的名称，即`sudo`。最后，我们指定在该模块内查找文件的路径。

模块中的所有文件都存储在`files`目录下；这被视为模块文件共享的根目录。在我们的例子中，我们将在`files`目录下创建`etc`目录，并在此目录中创建`sudoers`。

```
Puppet# mkdir –p /etc/puppet/modules/sudo/files/etc
Puppet# cp /etc/sudoers /etc/puppet/modules/sudo/files/etc/sudoers
```

**版本控制**

随着配置变得更加复杂，应考虑将其添加到版本控制系统（如 Subversion 或 Git）中。版本控制系统允许您记录和跟踪文件的更改，通常被软件开发人员使用。对于配置管理，版本控制允许您跟踪配置的更改。如果您需要回退到先前已知的状态或在不影响运行中配置的情况下进行更改，这将非常有用。

您可以在`http://svnbook.red-bean.com/`找到关于如何使用 Subversion 的信息，并在`http://projects.puppetlabs.com/projects/puppet/wiki/Puppet_Version_Control`找到如何将其与 Puppet 结合使用的一些具体想法。我们还将向您展示版本控制系统如何与 Puppet 协同工作，请参见第 3 章。

## 应用我们的第一个配置

我们已经创建了第一个 Puppet 模块！让我们逐步了解当连接包含此模块的代理时会发生什么。

1.  它将安装`sudo`包。
2.  如果是 Ubuntu 主机，它还会安装`sudo-ldap`包。
3.  最后，它将下载`sudoers`文件并将其安装到`/etc/sudoers`。

现在让我们看看实际操作，并将我们的新模块包含在我们已创建的代理`node1.example.com`上。请记住，我们之前为主机创建了一个节点声明：

```
node 'node1.pro-puppet.com' {
  include sudo
}
```

当代理连接时，它现在将包含`sudo`模块。要连接，我们再次运行 Puppet 代理：

```
puppet# puppet agent --test
```

![image](img/sq.jpg) **注意** Puppet 有一个方便的模式叫做`noop`。`noop`模式运行 Puppet 但不会对主机进行任何更改。它允许您预览 Puppet 将要执行的操作，相当于一次空运行。要以`noop`模式运行，请在命令行中指定`--noop`。

这里，我们运行了 Puppet 代理并连接到主服务器。我们在前台、详细模式下运行代理，并带有`--onetime`选项，该选项告诉 Puppet 代理只运行一次然后停止。

我们可以看到在主机上开始了一次配置运行：

```
Info: Retrieving plugin
Info: Caching catalog for node1.pro-puppet.com
Info: Applying configuration version '1365735606'
Notice: /Stage[main]/Sudo/Package[sudo]/ensure: created
Notice: /Stage[main]/Sudo/File[/etc/sudoers]/ensure: defined content as '{md5}1b00ee0a97a1bcf9961e476140e2c5c1'
Notice: Finished catalog run in 25.94 seconds
```

![image](img/sq.jpg) **提示** 在 Puppet 中，要应用到主机的合并配置称为目录，应用它的过程称为运行。您可以在`http://docs.puppetlabs.com/references/glossary.html`找到 Puppet 术语词汇表。

让我们看看在运行期间发生了什么。首先，我们看到代理已为主机缓存了配置。默认情况下，如果代理在将来的运行中无法连接到主服务器，Puppet 将使用此缓存。

接下来，我们可以看到正在应用的资源。首先安装`sudo`包，然后复制`/etc/sudoers`文件。在复制过程中，如果进行了修改，Puppet 将备份旧文件，Puppet 称此过程为文件分桶。这意味着如果我们犯了错误并错误地覆盖了文件，我们始终可以恢复它。

![image](img/sq.jpg) **提示** Puppet 可以使用`filebucket`类型将文件远程备份到主服务器。有关更多信息，请参见`http://docs.puppetlabs.com/references/stable/type.html#filebucket`。我们将在第 3 章中向您展示如何执行此操作。

目录运行的最后一行告诉我们此过程耗时 25.94 秒完成。如果我们查看 Puppet 主服务器，也可以看到那里记录的执行结果：

```
puppet# puppet master --no-daemonize --verbose --debug
Notice: Starting Puppet master version 3.1.1
[..]
Info: Caching node for node1.example.com
Debug: importing '/etc/puppet/modules/sudo/manifests/init.pp' in environment production
Debug: Automatically imported sudo from sudo into production
Notice: Compiled catalog for node1.pro-puppet.com in environment production in 0.23 seconds
Debug: Finishing transaction 70065298446380
Debug: Received report to process from node1.pro-puppet.com
Debug: Processing report from node1.example.com with processor Puppet::Reports::Store
```

这里我们可以看到 Puppet 已加载了我们的`sudo`模块，并为`node1.pro-puppet.com`编译了目录。然后此目录被发送到代理，并在目标主机上应用。如果 Puppet 代理作为守护进程运行，它将等待 30 分钟，然后再次连接到主服务器以检查主机上的配置是否已更改，或者主服务器是否有新配置可用。我们可以使用代理主机上`/etc/puppet/puppet.conf`配置文件中的`runinterval`选项来调整此运行间隔：

```
[agent]
runinterval=3600
```

## 总结

就是这样——我们使用了 Puppet 来配置我们的第一个代理。您还了解了 Puppet 的理论基础以及如何：

*   安装 Puppet
*   配置 Puppet
*   使用 Puppet 在单个主机上管理简单配置

在下一章中，我们将把 Puppet 配置扩展到多个代理，进一步探索 Puppet 的配置语言，并构建更复杂的配置。

## 资源

*   *Puppet 简介*: `http://docs.puppetlabs.com/guides/introduction.html`
*   *安装 Puppet*: `http://docs.puppetlabs.com/guides/installation.html`
*   *配置 Puppet*: `http://docs.puppetlabs.com/guides/configuring.html`
*   *配置参考*: `http://docs.puppetlabs.com/references/stable/configuration.html`

## 第 2 章

![image](img/frontdot.jpg)

### 使用 Puppet 构建主机



