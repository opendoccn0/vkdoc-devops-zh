# MCollective

Marionette Collective（MCollective）是一个与 Puppet 紧密相关的编排框架。Puppet 擅长管理系统状态；然而，Puppet 代理默认的 30 分钟运行间隔使其不适合实时的命令和控制。MCollective 以一种新颖独特的方式满足了在大量系统上实时执行命令的需求。MCollective 利用消息传递技术来处理节点间的集体通信。使用 MCollective，可以基于节点本身的信息（而非主机名）轻松地将节点划分为多个集合。使用元数据意味着你无需维护长长的主机名或 IP 地址列表。集合中的所有系统都可以按需实时报告自身信息。有了这些信息，整个机器群体可以被划分为多个集群。操作是针对整个集群远程执行的，而不是针对单个机器。

在本章中，你将学习如何安装 MCollective。安装完成后，你还将学习如何将 MCollective 与 Facter 集成，以提供大量元数据，这些元数据对于将机器群体划分为集群并对其进行控制非常有用。此外，你还将学习 Puppet 如何与 MCollective 良好配合，从而动态地、受控地编排和重新配置你的节点。



## MCollective 插件与 Puppet 集成

用于 MCollective 的插件提供了与 Puppet 的这些集成，特别是 Puppet Agent 插件。但首先，让我们更深入地了解这个框架。

## 关于 MCollective 的更多背景

MCollective 是为了提供一个 API 来执行系统工程师和开发人员经常需要执行的组织任务而创建的。指挥和控制工具数量众多，并且有效地提供了与 Unix shell 相同的功能。虽然 shell 功能强大，但它并不是一个理想的应用程序编程接口。此外，以这种方式发送到系统的命令很难使用与代码管理相同的工具和流程进行管理。通过一个强大的 API，组织操作可以作为小的 agent 插件来实现，并在软件开发生命周期中像其他代码一样被对待。MCollective agent 是可测试的、版本可控的，并且是可重复执行的。

MCollective 特别适合解决许多问题和使用场景。通过使用实时消息传递和元数据寻址，以前使用 `SSH` 或其他部署工具执行的许多任务现在可以通过 MCollective 更有效地解决。特别是，MCollective 非常好地处理了以下问题和操作：

-   有多少系统拥有 32GB 内存？
-   哪些系统当前在线？
-   将我的应用的 1.2.3 版本部署到所有系统。
-   将我的应用的 1.2.4 版本部署到质量保证系统。
-   将我的应用的 1.2.5rc2 版本部署到开发系统。
-   在所有系统上运行 `Puppet`，确保最多同时运行 10 次。
-   重启北美所有系统上的 Apache 服务。

除了 MCollective 已经处理的这些操作之外，用 Ruby 编写自定义 agent 来在所有系统上执行你自己的操作也是相当直接的。MCollective RPC 框架减轻了你本需要花费在编写代码以连接到你的机器、向它们发出命令以及处理日志记录和异常方面的大量工作。如果你需要对所有系统采取行动，通过 Puppet 分发的 MCollective agent 是快速解决问题的绝佳方式。

MCollective 使用发布/订阅消息传递技术。这些发布和订阅通常使用异步消息传递软件来实现，例如 Apache ActiveMQ 和 Pivotal 的 RabbitMQ。消息传递软件的广泛类别通常被称为消息中间件。MCollective 是使用 ActiveMQ 中间件开发和测试的；然而，对 Java 和 XML 配置文件的需求已经引起了对 RabbitMQ 中间件服务越来越多的关注和兴趣。

MCollective 使用 STOMP（简单文本导向消息传递协议）发送和接收消息。任何实现了健壮 STOMP 监听器的消息中间件都应该能与 MCollective 配合使用。然而，`ActiveMQ` 和 `RabbitMQ` 是与 MCollective 一起使用最广泛部署和测试的两个中间件服务。重要的是要记住，只需要在一个系统上运行一个消息服务就可以开始使用 MCollective。一个单一的 `RabbitMQ` 服务器可以轻松支持数百个连接的 MCollective 服务器进程。具有多个安全区和数万个节点的高级配置可以考虑部署多个联合消息服务以按需扩展。在多数据中心配置中，`ActiveMQ` 是一个极好的选择。`ActiveMQ` 和 `MCollective` 已经在多个数据中心和跨大洲的地理位置中以冗余和可靠的配置被部署在一起。

## MCollective 消息传递架构

MCollective 采用异步消息中间件服务来广播消息并收集来自节点的响应。此消息传递架构的概述可在线查看：

`http://docs.puppetlabs.com/mcollective/reference/basic/messageflow.html`

如果你有多个安全区域或数据中心，你可能对运行多个中间件服务器来联合和分发消息请求感兴趣。有关使用 `ActiveMQ` 进行此配置的信息可在线查看：

`http://docs.puppetlabs.com/mcollective/reference/integration/activemq_clusters.html`

此外，关于发布/订阅中间件的一般信息可在线查看：

`http://en.wikipedia.org/wiki/Publish/subscribe`

现在，让我们开始安装 MCollective。

## 安装和配置 MCollective

我们将使用 `puppetlabs/mcollective` 模块来安装和配置 MCollective 安装所需的所有组件。它可以从 `http://forge.puppetlabs.com/puppetlabs/mcollective` 的 Puppet Forge 下载，或者通过 `puppet module` 工具安装，如 清单 11-1 所示。

**清单 11-1.** 通过 `puppet` 模块安装 `mcollective`

![image](img/pg250-251.jpg)

在撰写本文时，`mcollective` 模块同时支持基于 Debian 和 Enterprise Linux 的操作系统家族。该模块为三种不同的角色提供支持。`broker` 角色是运行中间件的节点；这可以是 `ActiveMQ`、`RabbitMQ` 或 `Redis`。第二个角色是 MCollective 服务器的角色，这些节点是我们基础设施中的节点。这些节点将运行 `mcollective` 守护程序。最后一个节点是 MCollective 客户端节点；这是你的管理员用户管理 MCollective 的地方。我们将运行 `ActiveMQ` 作为我们的中间件，这是该模块的默认设置。在 清单 11-2 中，你可以看到我们如何使用 `mcollective` 模块将我们的名为 `mco-master` 的节点配置为 `broker`。我们使用的 `mco-master` 节点已经被配置为 Puppet master，但如果你愿意，你可以在一个单独的节点上运行中间件。

**清单 11-2.** 配置中间件节点

``` puppet
node 'mco-master.lan' {
  class { '::mcollective':
    middleware         => true,
    middleware_hosts   => [ 'mco-master.lan' ],
    middleware_ssl     => true,
    securityprovider   => 'ssl',
    ssl_client_certs   => 'puppet:///modules/site_mcollective/client_certs',
    ssl_ca_cert        => 'puppet:///modules/site_mcollective/certs/ca.pem',
    ssl_server_public  => 'puppet:///modules/site_mcollective/certs/mco-master.lan.pem',
    ssl_server_private => 'puppet:///modules/site_mcollective/private_keys/mco-master.lan.pem',
  }
}
```

如果你希望改用 `RabbitMQ`，可以将 `connector` 参数设置为如 清单 11-3 所示。

**清单 11-3.** 使用 RabbitMQ 配置中间件节点

``` puppet
class { '::mcollective':
  middleware         => true,
  connector          => 'rabbitmq',
  middleware_hosts   => [ 'mco-master.lan' ],
  middleware_ssl     => true,
  securityprovider   => 'ssl',
  ssl_client_certs   => 'puppet:///modules/site_mcollective/client_certs',
  ssl_ca_cert        => 'puppet:///modules/site_mcollective/certs/ca.pem',
  ssl_server_public  => 'puppet:///modules/site_mcollective/certs/mco-master.lan.pem',
  ssl_server_private => 'puppet:///modules/site_mcollective/private_keys/mco-master.lan.pem',
}
```

## 生成和存储证书

我们将为我们的 MCollective 安装使用 SSL，因此我们需要为 `mcollective` 模块提供一些证书。我们还需要为我们的管理员用户生成一个证书。我们可以在 Puppet CA 服务器上使用 `puppet cert` 命令来做到这一点。我们的管理员用户名是 `mike`，因此我们创建一个名为 `mike` 的证书：

``` bash
$ puppet cert generate mike
```

公钥和私钥将分别放置在 `/var/lib/puppet/ssl/certs` 和 `/var/lib/puppet/private_keys` 目录中。



让我们创建一个名为 `site_mcollective` 的模块来存储我们的证书。在实际环境中，你可能会将这些文件放入自己的站点模块或 Hiera 中（清单 11-4）。

**清单 11-4**。创建一个 `site_mcollective` 模块。

```
$ mkdir -p /etc/puppet/modules/site_mcollective/files/certs
$ mkdir -p /etc/puppet/modules/site_mcollective/files/client_certs
$ mkdir -p /etc/puppet/modules/site_mcollective/files/private_keys
```

接下来，将证书从 Puppet 主服务器的 `ssl` 目录复制到你的模块中。你需要管理用户的公钥/私钥、代理服务器的公钥/私钥以及公共 CA 证书（清单 11-5）。

**清单 11-5**。将 SSL 证书复制到你的模块中。

```
cp /var/lib/puppet/ssl/certs/mike.pem /etc/puppet/modules/site_mcollective/files/certs
cp /var/lib/puppet/ssl/private_keys/mike.pem /etc/puppet/modules/site_mcollective/files/private_keys
cp /var/lib/puppet/ssl/private_keys/mco-master.lan.pem /etc/puppet/modules/site_mcollective/files/private_keys
cp /var/lib/puppet/ssl/certs/mco-master.lan.pem /etc/puppet/modules/site_mcollective/files/certs
cp /var/lib/puppet/ssl/certs/ca.pem /etc/puppet/modules/site_mcollective/files/certs
```

然后，你的 `site_mcollective` 模块应如清单 11-6 所示，并与我们节点定义中的 SSL 参数匹配。

**清单 11-6**。`site_mcollective` 模块的布局

![image](img/pg252.jpg)

### 验证权限

接下来，确保将文件复制到我们的 `site_mcollective` 模块后，权限设置正确：

```
$ chown -R puppet:puppet /etc/puppet/modules/site_mcollective
```

此时，我们可以在 `mco-master` 节点上运行 `puppet`，我们的 `mcollective` 中间件将被安装和配置。

下一步是将客户端和 MCollective 服务器连接到中间件。在你希望运行 MCollective 的所有节点上应用清单 11-7 中的 Puppet 代码。

**清单 11-7**。MCollective 服务器配置

```
node /mco-client[0-9].lan/ {
  class { '::mcollective':
    middleware_hosts   => [ 'mco-master.lan' ],
    middleware_ssl     => true,
    securityprovider   => 'ssl',
    ssl_client_certs   => 'puppet:///modules/site_mcollective/client_certs',
    ssl_ca_cert        => 'puppet:///modules/site_mcollective/certs/ca.pem',
    ssl_server_public  => 'puppet:///modules/site_mcollective/certs/mco-master.lan.pem',
    ssl_server_private => 'puppet:///modules/site_mcollective/private_keys/mco-master.lan.pem',
  }
}
```

这些节点将运行 `mcollective` 守护进程，并可以接受来自一个或多个 MCollective 客户端节点的查询。我们的客户端配置与服务器类似，不同之处在于 `client` 参数设置为 `true`。我们还将使用 `mcollective::user` 定义来配置管理员用户。`mcollective::user` 定义不会创建系统用户。在清单 11-8 中，我们将在为 `mike` 创建 `mcollective::user` 之前，先创建一个名为 `mike` 的系统用户。

**清单 11-8**。MCollective 客户端配置

```
node 'mco-commander.lan' {
  class { '::mcollective':
    client             => true,
    middleware_hosts   => [ 'mco-master.lan' ],
    middleware_ssl     => true,
    securityprovider   => 'ssl',
    ssl_client_certs   => 'puppet:///modules/site_mcollective/client_certs',
    ssl_ca_cert        => 'puppet:///modules/site_mcollective/certs/ca.pem',
    ssl_server_public  => 'puppet:///modules/site_mcollective/certs/mco-master.lan.pem',
    ssl_server_private => 'puppet:///modules/site_mcollective/private_keys/mco-master.lan.pem',
  }

  user { 'mike':
    ensure     => present,
    managehome => true,
    shell      => '/bin/bash',
  } ->
  mcollective::user { 'mike':
    certificate => 'puppet:///modules/site_mcollective/client_certs/mike.pem',
    private_key => 'puppet:///modules/site_mcollective/private_keys/mike.pem',
  }
}
```

运行 Puppet 后，客户端和服务器节点应该已完成 MCollective 配置并可供使用。

### 测试

为了测试安装，以用户 `mike` 的身份登录到 MCollective 客户端节点，然后运行 `mco ping` 命令。你应该会看到与清单 11-9 类似的结果。

**清单 11-9**。验证安装

```
mike@mco-commander:∼$ mco ping
mco-client1                              time=122.27 ms
mco-master                               time=125.95 ms
mco-client2                              time=137.08 ms
mco-commander                            time=139.84 ms

 ---- ping statistics ----
4 replies max: 139.84 min: 122.27 avg: 131.29
```

`mco ping` 命令告诉我们 MCollective 服务器正在运行，并对我们所有服务器上的消息做出响应。此命令验证了中间件、MCollective 服务器和客户端配置文件中的配置设置是否有效。另一个验证步骤是在一个节点上运行 `mco inventory` 命令（清单 11-10）。它将返回服务器统计信息、已安装的插件以及节点拥有的事实。

**清单 11-10**。运行 `mco inventory`

```
mike@mco-commander:∼$ mco inventory mco-client1
Inventory for mco-client1:

   Server Statistics:
                       Version: 2.2.4
                   Start Time: Fri Sep 27 17:52:50 +0000 2013
                   Config File: /etc/mcollective/server.cfg
                   Collectives: mcollective
               Main Collective: mcollective
                   Process ID: 1019
                Total Messages: 9
        Messages Passed Filters: 9
              Messages Filtered: 0
               Expired Messages: 0
                   Replies Sent: 8
           Total Processor Time: 0.44 seconds
                    System Time: 0.02 seconds

    Agents:
        discovery       rpcutil

    Data Plugins:
        agent           fstat
```

配置好 MCollective 服务器和客户端进程后，我们现在可以开始安装插件了。

### 安装 MCollective 插件

MCollective 在多个方面具有可扩展性。扩展 MCollective 最常用的方式是复用已有的代理插件。这些小型 Ruby 库使 MCollective 能够在整个集群上执行自定义命令。

一个代理插件通常包含一个 Ruby 库，该库必须分发到所有运行 MCollective 代理的节点上。此外，一个数据定义文件提供了该插件所接受的输入参数的描述。这个 DDL 文件应安装在 MCollective 客户端系统上。最后，一个用于使用指定代理插件执行 MCollective 的脚本也应安装在所有 MCollective 客户端系统上。

在本节中，你将学习一些 MCollective 代理插件。更多插件也可在 `https://github.com/puppetlabs/mcollective-plugins` 上获取。这些插件提供了很好的示例，说明如何为你需要管理的特定任务编写自己的 MCollective 代理插件，以执行额外的命令。

### Puppet Agent MCollective 插件

MCollective 默认不包含 Puppet 的代理。不过，在 `https://github.com/puppetlabs/mcollective-puppet-agent` 上提供了一个代理插件。该插件允许你按需执行 Puppet 代理运行。你将无需等待 Puppet 代理的运行间隔，或使用其他工具来触发任务。

`mcollective` 模块包含一个用于安装插件的 `define` 资源。



```puppet
`puppet`插件提供了适用于 DEB 和 RPM 的软件包，因此我们需要将`package`参数设置为`true`。请在所有 MCollective 节点上包含清单 11-11 中的 Puppet 代码。

**清单 11-11** 安装插件

```
mcollective::plugin { 'puppet':
  package => true,
}
```

`mcollective::plugin`资源将在 MCollective 服务器节点上安装代理包，并在 MCollective 客户端节点上同时安装代理和客户端包。Puppet 完成`puppet`插件的安装后，我们可以通过`help`命令后跟插件名称来访问帮助页面（清单 11-12）。

**清单 11-12** 运行`mco help`

```
mike@mco-commander:~$ mco help puppet
计划运行、启用、禁用和查询 Puppet 代理
用法: mco puppet [选项] [过滤器] <操作> [并发数|消息]
用法: mco puppet <count|enable|status|summary>
用法: mco puppet disable [消息]
用法: mco puppet runonce [PUPPET 选项]
用法: mco puppet resource 类型 名称 属性 1=值 属性 2=值
用法: mco puppet runall [--rerun 秒数] [PUPPET 选项]

 操作可以是以下之一：

    count    - 返回正在运行、启用和禁用节点的总数
    enable   - 启用之前被禁用的 Puppet 代理
    disable  - 禁用 Puppet 代理，阻止应用目录
    resource - 使用 Puppet 类型（RAL）系统管理单个资源
    runall   - 在匹配节点上调用 Puppet 运行，确保每次只运行
               并发数指定数量的节点
    runonce  - 在匹配节点上调用 Puppet 运行
    status   - 显示每个 Puppet 代理状态的简短摘要
    summary  - 显示资源和运行时间摘要
```

`puppet`插件有许多有用的选项，可帮助我们管理环境中的 Puppet。要在所有节点上运行`puppet`，我们可以使用`mco puppet runonce`命令（清单 11-13）。

**清单 11-13** 运行`mco puppet runonce`

```
mike@mco-commander:~$ mco puppet runonce

 * [ ============================================================> ] 4 / 4
 mco-master                               请求已终止
  Puppet 当前正在应用目录，现在无法运行
  摘要: Puppet 当前正在应用目录，现在无法运行
```

当 MCollective 无法应用任务时会发出警告，如清单 11-13 所示。在本例中，Puppet 代理已经在`mco-master`节点上应用目录。发送 Puppet 任务后，可以使用`mco puppet status`命令检查其状态（清单 11-14）。

**清单 11-14** 运行`mco puppet status`

```
mike@mco-commander:~$ mco puppet status

 * [ ============================================================> ] 4 / 4

    mco-master: 正在应用目录；上次完成运行在 37 秒前
    mco-client1: 当前空闲；上次完成运行在 2 分 51 秒前
    mco-client2: 正在应用目录；上次完成运行在 2 分 57 秒前
  mco-commander: 当前已停止；上次完成运行在 03 秒前
 应用状态摘要:

    正在应用 = 2
    未应用 = 2
 守护进程运行状态摘要:

      正在运行 = 3
      已停止 = 1
 启用状态摘要:

      已启用 = 4
 空闲状态摘要:

      非空闲 = 3
      空闲 = 1
 状态摘要:

      正在应用目录 = 2
      空闲 = 1
      已停止 = 1
```

我们可以看到其中一个节点已完成，一个空闲，两个正在应用目录。我们甚至可以向 MCollective 请求 Puppet 代理的摘要以及应用资源所花费的时间（清单 11-15）。

**清单 11-15** 运行`mco puppet summary`

![image](img/pg257.jpg)

接下来，我们将探讨用于从基础设施收集实时信息的 Facter 插件。

## MCollective 的 Facter 插件

MCollective 除了通过系统主机名寻址外，还允许通过每个系统的元数据进行寻址。这提供了更大的灵活性，因为每个节点的任何相关信息都可以用来将系统分组到集合中。MCollective 与 Facter 库集成，可按需在每个服务器上收集这些元数据。默认情况下，MCollective 使用的元数据静态定义在`/etc/mcollective/facts.yaml`文件中。在大多数情况下，应该使用类似 Facter 的库来为每个系统动态生成元数据。

这些元数据可以通过`facts`命令访问，该命令随`mcollective`包一起提供（清单 11-16）。

**清单 11-16** 运行`mco facts`

```
mike@mco-commander:~$ mco facts lsbdistcodename
事实报告: lsbdistcodename

        lucid                                   找到 1 次
        precise                                 找到 4 次
```

你可以使用`find`命令按元数据搜索主机（清单 11-17）。例如，如果我们想定位 Precise 盒子，可以将`lsbdistcodename=precise`作为键值对传递给`mco find`命令。

**清单 11-17** 运行`mco find`

```
mike@mco-commander:~$ mco find -F lsbdistcodename=precise
mco-client2
mco-master
mco-client1
mco-commander
```

`mco find`命令可以让你实时了解基础设施的当前状态。

## MCollective 的 NRPE 插件

Nagios 远程插件执行器（NRPE）插件是在部署或基础设施变更后汇总 Nagios 检查结果的绝佳方式。在这些事件发生后，你可能希望快速检查节点是否恢复正常；NRPE 允许你快速检查所有感兴趣的节点。首先，该插件可通过软件包获得，源代码位于`https://github.com/puppetlabs/mcollective-nrpe-agent`；但我们需要先在所有节点上安装 NRPE 守护进程。

我们将使用`pdxcat/nrpe`模块来完成这项工作。首先从 Forge 下载它，如清单 11-18 所示。

**清单 11-18** 安装`nrpe`模块

```
root@mco-master:~# puppet module install pdxcat/nrpe
注意: 准备安装到 /etc/puppet/modules ...
注意: 正在从 https://forge.puppetlabs.com 下载 ...
注意: 正在安装 -- 请勿中断 ...
/etc/puppet/modules
    pdxcat-nrpe (v0.0.3)
```

然后将清单 11-19 中的代码添加到你的 Puppet 清单中，并将 10.0.3.69 替换为 MCollective 客户端的名称或 IP 地址。`mcollective::plugin`定义将处理`mcollective`代理，`nrpe`类将安装和配置`nrpe`守护进程。接下来，为你感兴趣的检查添加一些`nrpe::command`资源。

**清单 11-19** 配置 NRPE

```
  mcollective::plugin { 'nrpe':
    package => true,
  }

  class { 'nrpe':
    allowed_hosts => ['127.0.0.1', '10.0.3.69'],
    purge         => true,
    recurse       => true,
  }

  nrpe::command {
      'check_users':
        command => 'check_users -w 5 -c 10';
      'check_load':
        command => 'check_load -w 55,55,55 -c 100,90,80';
      'check_root':
        command => 'check_disk -w 10% -c 3% -p /';
      'check_var':
        command => 'check_disk -w 10% -c 3% -p /var';
  }
```

在节点上运行 Puppet 后，`nrpe`插件就可以使用了。
```


在 Listing 11-20 中，你可以看到如何检查所有节点的负载。

**Listing 11-20**. 运行`mco nrpe check_load`

```
mike@mco-commander:∼$ mco nrpe check_load
   * [ ============================================================> ] 4 / 4
 Summary of Exit Code:
             OK : 4
      CRITICAL : 0
       WARNING : 0
       UNKNOWN : 0
 Finished processing 4 / 4 hosts in 147.02 ms
```

此外，我们还可以对机器子集进行 Nagios 检查过滤。在 Listing 11-21 中，我们只检查包含`webserver`Puppet 类的节点。这是一个非常强大的功能，我们将在下一节深入探讨`package`和`service`插件时进一步研究。

**Listing 11-21**. 运行带过滤的`mco nrpe check_load`

```
mike@mco-commander:∼$ mco nrpe check_load -C webserver
   * [ ============================================================> ] 2 / 2
 Summary of Exit Code:
             OK : 2
       UNKNOWN : 0
      CRITICAL : 0
       WARNING : 0
 Finished processing 2 / 2 hosts in 153.82 ms
```

## 通过元数据定位主机

在前面的章节中，您学习了如何使用带有 Facter 的 MCollective 来获取每个系统的元数据，并且在使用 NRPE 插件时看到了 MCollective 过滤功能的一瞥。这种动态信息提供了一种在大量系统上执行命令的独特方式。也可以选择匹配确切条件的特定系统来执行 MCollective 命令。您不再需要维护包含所有系统主机名的繁琐电子表格。如果需要执行命令，MCollective 提供了一种简单直接的方法，而不是通过 SSH 依次连接到每台机器。当 Facter 与 Puppet 和 MCollective 一起使用时，可以通过任何 Facter 值或主机从 Puppet 分配的任何类来定位主机。这些类从`/var/lib/puppet/state/classes.txt`文件中读取（该文件在您的系统上可能位于不同位置，可以使用命令`puppet agent --configprint classfile`找到）。

我们将通过`package`和`service`插件来演示此功能。首先，让我们重构之前的插件代码，如 Listing 11-22 所示。然后在您的节点上运行 Puppet 来安装新的插件。

**Listing 11-22**. 安装`service`和`package`插件

```
$plugins = [ 'service', 'package', 'puppet', 'nrpe' ]
 mcollective::plugin { $plugins:
   package => true,
 }
```

我们有两个新节点，名为`mco-web1`和`mco-web2`。为了演示，假设我们想在这两个节点上安装 Apache，但不在其他客户端上安装。您可以使用主机名的正则表达式在系统子集上执行操作。通过使用此正则表达式，您可以轻松地排除某些系统，并仅从您感兴趣的系统获取信息。

主机过滤器在 MCollective 中几乎随处可用。过滤器的普遍性是 MCollective 与其他命令和控制工具之间的一个关键区别。请注意在 Listing 11-23 中，`mco package`命令是如何通过主机过滤来执行代理插件的。

这种实时的正则表达式匹配允许您编写能够考虑新增系统的脚本。除了当前服务器之外，将来可能还会有`mco-web3`和`mco-web4`上线。通过能够按主机名、任何 Facter 值或包含的 Puppet 类进行过滤，并组合多个过滤器，您可以自动考虑系统数量来执行操作。当主机从网络中添加或移除时，脚本不再需要更新。

**Listing 11-23**. 运行`mco package install`

```
mike@mco-commander:∼$ mco package install apache2 -W /web/
   * [ ============================================================> ] 2 / 2
 Summary of Ensure:
    2.2.22-1ubuntu1.4 = 2
 Finished processing 2 / 2 hosts in 48173.38 ms
```

过滤语法在所有插件中保持一致。例如，在 Listing 11-24 中，您可以使用类似的命令语法重启 Apache 服务。

**Listing 11-24**. 运行`mco service restart`

```
mike@mco-commander:∼$ mco service restart apache2 -W /web/
   * [ ============================================================> ] 2 / 2
 Summary of Service Status:
     running = 2
 Finished processing 2 / 2 hosts in 3204.57 ms
```

您可以链式组合过滤器，如 Listing 11-25 所示，我们仅在名称中包含`web`并且运行 Precise 的节点上重启 Apache。

**Listing 11-25**. 运行带链式过滤器的`mco service restart`

```
mike@mco-commander:∼$ mco service restart apache2 -W /web/ -F lsbdistcodename=precise
   * [ ============================================================> ] 2 / 2
 Summary of Service Status:
     running = 2
 Finished processing 2 / 2 hosts in 2905.33 ms
```

## 其他插件

本章提到的 MCollective 插件包含了许多有用的 MCollective 代理插件。但是，您可能会发现需要编写自己的代理和操作来在系统上执行部署或管理任务。请访问最新的 MCollective 文档`http://docs.puppetlabs.com/`，以了解更多关于为 MCollective 编写代理的信息。

我们还建议您在 GitHub 上复刻`mcollective-plugins`，并将一些小代理插件作为编写自己插件的参考。`filemgr.rb`插件是开始使用 MCollective 的一个很好的起点。如果您确实编写了一个新的代理，请随时提交 pull request，与 MCollective 社区的其他人分享您的工作。

## 总结

在本章中，您学习了 MCollective 如何提供实时的、元数据驱动的命令和控制来管理由 Puppet 管理的系统。MCollective 在处理大量系统编排问题时，采用了一种创新且独特的方法。MCollective 并未使用主机名来唯一标识和访问系统，而是与 Facter 集成，允许您过滤掉不希望对其执行操作的机器。

除了通过元数据寻址机器的独特方法外，MCollective 还使用 STOMP 消息协议进行通信。MCollective 客户端（通过`mco`命令访问）和 MCollective 服务器利用了异步消息服务经过验证的可扩展性和性能。

MCollective 使您能够实时获取系统信息，而无需为网络上的每个主机名编写繁琐的 SSH 连接脚本。系统可以快速地从网络中添加或移除，而无需更新与这些系统通信的脚本或其他程序。此外，MCollective 与 Facter 和 Puppet 配合得非常好，可以轻松控制 Puppet 代理并通过 Facter 过滤主机。

## 资源

*   MCollective 作者 R.I. Pienaar 的博客：`http://devco.net/`。
*   MCollective 文档位于 Puppet Labs 策划的文档站点：`http://docs.puppetlabs.com/`。
*   关于消息如何在 MCollective 中从客户端进程传输到服务器进程的架构概述：`http://docs.puppetlabs.com/mcollective/reference/basic/messageflow.html`。
*   关于为 MCollective 设置多个 ActiveMQ 中间件服务的信息（可能对跨多个数据中心或地理位置的部署有用）：`http://docs.puppetlabs.com/`。



## 参考资源

- MCollective 使用的发布-订阅方法概述：`http://en.wikipedia.org/wiki/Publish/subscribe`
- MCollective 的 `puppet` 模块可通过 `puppet-module` 工具从 Puppet Forge 安装：`http://forge.puppetlabs.com/`
- MCollective 的包和源代码可从 Puppet Labs 网站下载：`http://puppetlabs.com/downloads/`
- MCollective 的许多代理插件位于 GitHub 上的 `mcollective-plugins` Git 仓库中：`https://github.com/puppetlabs/mcollective-plugins`

