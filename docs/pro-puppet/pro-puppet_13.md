# 排版后的内容

在第 1 章中，我们安装并配置了 Puppet，创建了第一个模块，并通过 Puppet 代理将该模块及其配置应用到了一台主机上。在本章中，我们将扩展这一流程，为一家虚构的公司`Example.com` Pty Ltd，使用 Puppet 构建更完整的模块和主机。我们将构建的每台主机功能都将引入新的 Puppet 概念和思路。

`Example.com` Pty Ltd 有四台需要我们通过 Puppet 管理的主机：一台 Web 服务器、一台数据库服务器、一台邮件服务器，以及我们的 Puppet 主服务器，它们位于一个扁平网络中。您可以在图 2-1 中看到该网络。

![9781430260400_Fig02-01.jpg](img/9781430260400_Fig02-01.jpg)

图 2-1. `Example.com` Pty Ltd 网络

然而，和许多组织一样，`Example.com`的环境并非完全同质化，每台主机都使用了不同的操作系统，具体如下：

*   `mail.example.com`：Red Hat Enterprise Linux 6
*   `db.example.com`：Solaris 11
*   `web.example.com`：Ubuntu 10.04
*   `puppet.example.com`：Ubuntu 12.04

为了解决这个问题，我们将首先探讨如何在多操作系统环境中使用 Puppet。请确保你已按照第 1 章的描述在这些主机上安装了基础操作系统，因为我们将在这些主机上执行一些基本配置。我们将从为每台主机配置 SSH 开始。然后，我们将为主机安装并配置一些特定于角色的应用程序，内容如下：

*   Postfix（`mail.example.com`）
*   MySQL（`db.example.com`）
*   Apache 和一个网站（`web.example.com`）
*   Puppet master（`puppet.example.com`）

在配置每台主机的过程中，我们将介绍 Puppet 中可用的不同特性与功能。到本章结束时，您将对基础知识有扎实的掌握。在后续章节中，我们将基于这些知识进行扩展，并介绍 Puppet 的一些更高级的特性。

## 入门准备

在继续之前，我们必须进行正确的设置。让我们安装 Puppet master 和 agent，然后为我们的每台主机创建节点定义。

![image](img/sq.jpg) **注意** 正如我们在第 1 章中提到的，Puppet 客户端软件被称为*agent*。Puppet 将主机本身的定义称为*node*。Puppet 服务器被称为*master*。

### 安装 Puppet

首先，我们需要安装 Puppet master 和 agent。我们将在`puppet.example.com`上安装 Puppet master，并在所有主机（包括`puppet.example.com`）上安装 Puppet agent。我们在 Puppet master 上安装 agent，是因为我们将使用 Puppet 来管理它自身！接着，我们需要为每台主机连接、创建并签署证书。为此，您应该在这四台主机上分别按照第 1 章中相关操作系统的安装说明进行操作。例如，要在 Red Hat Enterprise Linux 主机上安装，请使用“在 Red Hat Enterprise Linux 和 Fedora 上安装”部分的说明。然后，您可以继续配置节点。

![image](img/sq.jpg) **注意** 如果您使用像 Kickstart 或 Preseed 这样的自动化部署工具，您也可以将 Puppet 的安装和证书签署作为构建过程的一部分。

#### 使用 Kickstart 集成和引导 Puppet

按您环境的正常方式配置主机。将列表 2-1 中所示的行添加到您的 Kickstart 文件的`%post`部分。

**列表 2-1**。用于引导 Puppet 的 Kickstart 配置

```
# 添加 Puppetlabs apt-repo gpg 密钥
gpg --keyserver pgp.mit.edu --recv-keys 4BD6EC30 && gpg --export --armor 4BD6EC30 | apt-key add -
# 添加 Puppetlabs apt 仓库
cat > /etc/apt/sources.list.d/puppetlabs.list <<-EOF
# puppetlabs
deb http://apt.puppetlabs.com precise main
deb-src http://apt.puppetlabs.com precise main
EOF
# 安装 puppet
/usr/bin/apt-get -y install puppet
# 使 puppet 可启动
/bin/sed -i 's/START\=no/START\=yes/' '/etc/default/puppet'
# 创建 puppet.conf 文件
cat > /etc/puppet/puppet.conf <<-EOF
[main]
logdir=/var/log/puppet
vardir=/var/lib/puppet
ssldir=/var/lib/puppet/ssl
rundir=/var/run/puppet
factpath=$vardir/lib/facter
pluginsync=true
runinterval=1380
configtimeout=600
splay=true
report=true
server = puppet.example.com
ca_server = puppetca.example.com
EOF
```

### 配置节点

安装完 Puppet master 和相关的 agent 后，我们需要在`site.pp`文件中为每台主机创建节点定义。我们在第 1 章中已经在`/etc/puppet/manifests/`目录下创建了这个文件。如列表 2-2 所示，我们已经为我们网络中的每个节点创建了空的节点定义。

**列表 2-2**。`site.pp`中的节点定义

```
node  'puppet.example.com'
{
# Puppet 代码将放在这里
}

node  'web.example.com'
{
# Puppet 代码将放在这里
}

node  'db.example.com'
{
# Puppet 代码将放在这里
}

node  'mail.example.com'
{
# Puppet 代码将放在这里
}
```

我们没有在节点定义中包含任何配置——Puppet 只会识别到连接进来的节点，然后什么也不做。

可以想象，如果您有大量节点，`site.pp`文件可能会变得相当庞大和复杂。Puppet 有一些简单的方法可以处理这个问题，如下所述。

### 处理相似的主机

第一种方法最适用于大量相似的主机，例如 Web 服务器，这些主机的配置基本是相同的。例如，如果我们的环境有多个名为`web1`、`web2`、`web3`等的主机，我们可以像列表 2-3 那样指定它们。

**列表 2-3**。具有相同定义的多个节点

```
node
 'web1.example.com',
 'web2.example.com',
 'web3.example.com'
{
# Puppet 代码放在这里
}
```

请注意，这些主机之间用逗号分隔，最后一个主机末尾没有逗号。我们也可以使用正则表达式的形式来指定这些节点：

```
node /^web\d+\.example\.com$/
{
# Puppet 代码放在这里
}
```

这将匹配任何以`webx`开头的主机，其中`x`是一位或多位数字，例如`web1`或`web20`。

### 使用外部数据源

Puppet 还具备使用外部数据源来提供节点数据的能力。这些数据源可以包括 LDAP 目录、数据库或其他外部存储库。这允许您利用环境中已有的信息源，例如资产管理或身份存储系统。此功能称为外部节点分类（ENC），我们将在第 5 章中更详细地讨论。

### 默认节点

您还可以指定一个名为`default`的特殊节点。顾名思义，这是一个默认节点。如果不存在其他节点定义，则该节点的内容将被应用到主机上。当您正在自动签署证书时，这一点尤其有用。

```
node default {
    include defaultclass
}
```

### 节点继承



