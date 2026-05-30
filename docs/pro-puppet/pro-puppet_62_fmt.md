# LDIF 导出自: `ou=Hosts,dc=example,dc=com`

`dn: ou=Hosts,dc=example,dc=com`

`objectClass: organizationalUnit`

`objectClass: top`

`ou: Hosts`

`dn: cn=default,ou=Hosts,dc=example,dc=com`

`cn: default`

`description: 默认`

`objectClass: device`

`objectClass: top`

`objectClass: puppetClient`

`puppetclass: base`

`dn: cn=basenode,ou=Hosts,dc=example,dc=com`

`cn: basenode`

`description: 基础节点`

`objectClass: device`

`objectClass: top`

`objectClass: puppetClient`

`puppetclass: base`

`dn: cn=web,ou=Hosts,dc=example,dc=com`

`cn: web`

`description: 网络服务器`

`objectClass: device`

`objectClass: top`

`objectClass: puppetClient`

`parentnode: basenode`

`puppetclass: apache`

`dn: cn=web1.example.com , ou=Hosts,dc=example,dc=com`

`cn: web1`

`description: 网络服务主机`

`objectclass: device`

`objectclass: top`

`objectclass: puppetClient`

`objectclass: ipHost`

`parentnode: web`

`ipHostNumber: 192.168.1.100`

该清单包含一个 `default` 节点、一个名为 `basenode` 的节点以及一个名为 `web` 的模板节点。每个节点都分配了特定的类，且 `web` 节点将 `basenode` 定义为其父节点，因此也继承了其类。最后，我们定义了一个名为 `web1` 的客户端节点，它继承 `web` 节点作为其父节点。

## 总结

在本章中，我们探讨了如何使用外部节点分类和 LDAP 节点终端。这两种方法都可以让你扩展到大量节点，而无需在清单文件中维护大量节点。在第 7 章中，我们还将介绍如何使用 Puppet Dashboard 或 Foreman Dashboard 作为外部节点分类器。

## 资源

以下链接将带你查阅与外部节点相关的 Puppet 文档：

*   外部节点：`http://docs.puppetlabs.com/guides/external_nodes.html`
*   LDAP 节点：`http://projects.puppetlabs.com/projects/puppet/wiki/Ldap_Nodes`
*   Puppet 配置参考：`http://docs.puppetlabs.com/references/stable/configuration.html`

# 第 6 章

![image](img/frontdot.jpg)

## 导出和存储配置

到目前为止，本书介绍了 Puppet 如何在单个主机上建模配置。然而，在许多情况下，多个主机的配置之间存在关联；例如，监控系统需要了解被监控主机的配置。在本章中，我们将介绍三个有助于在多主机上建模资源的 Puppet 特性：虚拟资源、导出资源以及使用 PuppetDB 的存储配置。

*   **虚拟资源** 是一种管理可能被多个配置所需的资源的方法。例如，某个用户可能在某些主机上是必需的，而在另一些主机上则不是。虚拟资源允许你定义资源并选择在何处实例化该资源。
*   **导出资源** 允许你将在一个主机上定义的资源用于其他主机；例如，你可以向 Puppet 管理的负载均衡器告知其可用的每个工作节点。当配置运行时，Puppet 会收集并存储每个资源，然后在其他主机请求时，将资源及其信息提供给它们。
*   **存储配置** 提供了一种存储这些资源的机制。此特性允许 Puppet 将资源写入 SQL 数据库。随后 Puppet 会查询该数据库，收集所需的资源并将其包含在配置编目中。

在本章中，你将学习如何使用虚拟资源和导出资源，包括如何使用导出资源特性从存储配置中收集特定资源。我们将涵盖多个用例，包括 SSH 主机密钥的自动管理、负载均衡器的自动重新配置以及使用 Nagios 的自动化监控。

我们将演示如何使用 PuppetDB 为存储配置配置 Puppet，以及如何从 SQL 数据库中清理旧的配置数据，以防止其他系统收集过时的资源。

## 虚拟资源

虚拟资源与导出资源这个主题密切相关。由于它们之间的相似性，首先介绍虚拟资源以为了解导出资源提供基础非常重要。

虚拟资源旨在解决多个类需要管理同一个资源的情况。这个单一资源并不明确“属于”任何一个类，并且将每个资源分解为单独的类会很麻烦。虚拟资源也有助于解决 Puppet 中重复资源声明错误的问题。

为了说明这个问题，假设你是`Example.com`的运营商。你需要能够声明用户资源来管理同事的账户，但每个人的账户应仅在部分系统上被管理。例如，所有开发人员账户需要在所有开发与测试系统上管理，但生产系统上不应存在这些账户。相反，系统管理员账户需要存在于每个系统上。最后，还有服务账户，例如，由多个 Puppet 类（如`apache`类、`mysql`类和`webapp`类）所需的`apache`和`mysql`用户及组。`webapp`类需要`mysql`和`apache`服务账户，但它不应自行声明资源，因为`mysql`类可能包含冲突的资源声明。

虚拟资源使你能够，在管理`Example.com`这样的站点时，在某个地方定义一大组用户资源，并有选择地将这些用户的较小子集添加到配置目录中。你无需担心重复的资源声明，因为这些资源只会被声明一次，然后被实例化（或称为“实现”）一次或多次。

声明虚拟资源很简单；只需在资源声明的开头添加`@`字符，即可使资源变为虚拟资源。然后你可以使用以下两种方法之一来实现你的虚拟资源：

*   “太空船”语法`<| |>`¹
*   `realize()`函数

### 声明与实现一个虚拟资源

让我们看看在示例 6-1 中，你如何声明和实现`Example.com`的用户和服务账户。

***示例 6-1***. 虚拟用户资源 `<modulepath>/accounts/virtual.pp`

```puppet
class accounts::virtual {

  @user { 'mysql':

    ensure    => present,

    uid       => '27',

    gid       => '27',

    home      => '/var/lib/mysql',

    shell     => '/bin/bash',

  }

  @user { 'apache':

    ensure    => present,

    uid       => '48',

    gid       => 'apache',

    home      => '/var/www',

    shell     => '/sbin/nologin',

  }

}
```

虚拟声明的资源在实现之前不会被管理。仅仅声明`accounts::virtual`类会使这些虚拟资源可用，但这不足以管理`mysql`和`apache`用户账户。示例 6-2 展示了如何确保`mysql`用户账户存在于系统上。

***示例 6-2***. 使用太空船运算符实现虚拟资源

```puppet
class webapp {

  include accounts::virtual

  package { 'webapp': ensure => present }

  User <| title == 'mysql' |>

}
```

此`webapp`类的最后一行使用太空船运算符来查找标题为`mysql`的用户资源。此语法指定了一个非常具体的资源来实现；然而，如果没有标题为`mysql`的虚拟用户资源，Puppet 将不会抛出错误。太空船运算符类似于搜索函数，其中返回零个结果是完全有效的。在需要特定资源的情况下，如果未找到虚拟资源，可以使用`realize()`函数来生成错误。

### 应用`realize()`函数

`realize()`函数提供了另一种实现虚拟资源的方法。必须将由其类型和标题标识的特定资源作为参数传递给`realize()`函数。这种对特定资源的要求使得`realize()`函数比集合语法和太空船运算符灵活性差得多。当应在目录中未声明虚拟资源时抛出错误的情况下，`realize()`函数更适用。例如，你可能希望，如果没有`mysql`用户资源，则目录编译失败，如示例 6-3 所示。

***示例 6-3***. `realize()`函数

```puppet
```

class webapp {

  realize(User['mysql'])

  package { 'webapp':

    ensure => present,

  }

}

由示例 6-3 中定义的`webapp`类生成的配置目录，与示例 6-2 中`webapp`类生成的配置目录相同。你已经了解了如何实现一个特定的资源（`mysql`用户），但如何处理你需要实现多个虚拟资源的情况？Puppet 提供了一种便捷的方式来解决这个问题，而无需你逐个指定每个资源。

### 实现虚拟资源

当使用太空船运算符时，你可以使用任何参数来收集资源。此特性允许以简洁清晰的风格管理大量关系。例如，如果有多个以`apache`为主要组的用户账户，你可以用一条语句实现所有这些账户：

```puppet

User <| gid == 'apache' |>

```

到目前为止，你已经了解了如何使用太空船运算符实现虚拟资源的集合，以及使用`realize()`函数实现特定资源。Puppet 模型的一个关键方面是指定资源之间的关系，而我们尚未讨论如何与已实现的虚拟资源建立关系。资源集合也可以关联一个块，用于添加额外参数。在实现虚拟资源时，你可以指定关系元参数，以确保资源按正确顺序管理。示例 6-4 展示了如何确保`Example.com`中的`mysql`用户账户始终在`webapp`包之前被管理。

**示例 6-4.** 在集合中指定参数

```puppet

class webapp {

  User <| title == mysql |> { before => Package['webapp'] }

  package { 'webapp':

    ensure => present,

  }

}

```

如你所见，在集合后附加一个包含参数的块，会将此参数添加到所有已实现的资源中。这也适用于包含多个资源的集合，例如：

```puppet

User <| gid == 'apache' |> { before => Package['apache'] }

```

除了与集合关联的块之外，Puppet 还支持关系链接语法。这种语法允许在不使用`before`、`require`、`subscribe`和`notify`元参数的情况下声明关系，我们将在下一节中看到。

### 关系链接语法

关系链接语法允许你使用箭头运算符替换`before`、`require`、`subscribe`和`notify`参数。这些新运算符允许在声明资源的块外部声明关系。

例如，两个资源可以在彼此没有任何关系的情况下声明，然后在稍后的时间建立它们的关系（示例 6-5）。

**示例 6-5.** 箭头关系语法示例

```puppet

define apache::account($ensure=present) {

  user { 'apache':

    ensure => $ensure,

    gid    => 48,

  }

  group { "apache":

    ensure => $ensure,

    gid    => 48,

  }

  if ($ensure == present) {

    Group['apache'] -> User['apache']

  } else {

    User['apache'] -> Group['apache']

  }

}

```

在这个代码示例中，如果`apache`账户存在，Puppet 将先管理组，再管理用户。然而，如果`apache`账户不存在，则先管理用户，后管理组，以防止操作系统报错：当存在具有相同`gid`的用户时，无法删除组。

语法箭头是`->`和`∼->`。波浪箭头向关系添加通知，就像`subscribe`和`notify`参数所做的那样。

```puppet

Group['apache'] -> User['apache']

```

`apache`组在`apache`用户之前。

```text

File[‘httpd.conf’] ∼> Service[‘httpd’]

```

`httpd.conf` 文件通知了 `httpd` 服务。

![image](img/sq.jpg) **注意**：你可能会看到使用 `<-` 和 `<~` 语法箭头的情况。不过，Puppet 风格指南不鼓励使用它们。

有关关系链式语法的更多信息，可在线查阅 `http://docs.puppetlabs.com/guides/language_tutorial.html`。

在下一节中，我们将扩展虚拟资源的概念，使资源能够在各个节点和配置目录之间使用。可供跨节点收集的资源被称为*导出*资源，但重要的是要从它们旨在模仿的虚拟资源特性角度来理解它们。

## 导出配置与存储配置入门

既然你已经准备好利用我们在虚拟资源中介绍的基础知识来研究导出资源和存储配置，那么让我们从数据库服务器开始。

安装 PuppetDB 最简单的方法是通过 Puppet Forge 上的 puppetlabs 的 `puppetdb` 模块。确保如第 1 章所述，为你的发行版启用了 puppetlabs 仓库。

你可以通过 `puppet` 模块工具安装 `the puppetlabs/puppetdb` 模块，或者从 `https://forge.puppetlabs.com/puppetlabs/puppetdb` 下载它。你的安装对话框应类似于清单 6-6。

**清单 6-6.** 从 Forge 下载 `puppetdb` 模块

![image](img/pg159.jpg)

接下来，在你的 `puppetmaster` 节点定义中添加以下内容：

```puppet

node 'puppetmaster' {

  include puppetdb

  include puppetdb::master::config

}

```

如果你的 Puppet 主服务器当前未配置为节点，你可以改用 `puppet apply`：

```bash

$ puppet apply -e 'include puppetdb'

$ puppet apply -e 'include puppetdb::master::config'

```

`puppetdb` 类将安装 `puppetdb` 包、配置服务，并安装 PostgreSQL 作为其数据库后端。`puppetdb::master::config` 类将配置你的 `puppetmaster` 以使用 `puppetdb`，并启用存储配置。

现在你应该能在日志中看到 puppet 代理连接到 `puppetdb` 的信息（清单 6-7）。

**清单 6-7.** PuppetDB 日志

```text

$ tail -f /var/log/puppetdb/puppetdb.log

2013-05-19 01:29:22,483 INFO  [pool-2-thread-1] [cli.services] Starting sweep of stale reports (threshold: 7 days)

2013-05-19 01:29:22,486 INFO  [pool-2-thread-1] [cli.services] Finished sweep of stale reports (threshold: 7 days)

2013-05-19 01:35:12,577 INFO  [command-proc-56] [puppetdb.command] [dce6599f-d10d-4a01-87dc-6b9d8aea6357] [replace facts] pro-master.lan

2013-05-19 01:35:17,896 INFO  [command-proc-58] [puppetdb.command] [6bbc81f0-793c-469a-b408-55b28f662408] [replace catalog] pro-master.lan

2013-05-19 01:38:12,306 INFO  [command-proc-55] [puppetdb.command] [a3873da2-ffe4-4306-b3de-5b72989dd0ae] [replace facts] pro-client.lan

2013-05-19 01:38:15,590 INFO  [command-proc-57] [puppetdb.command] [34785404-8508-450b-9374-d48ce3f650ea] [replace catalog] pro-client.lan

```

你也可以选择在单独的机器上运行 PuppetDB 或 PostgreSQL：

```text

http://docs.puppetlabs.com/puppetdb/latest/install_via_module.html

```

如果你想通过软件包安装 PuppetDB，请参考官方文档。

http://docs.puppetlabs.com/puppetdb/latest/install_from_packages.html

除了支持导出资源外，PuppetDB 还会收集所有节点的 facts 和目录，并提供 API 来查询这些元数据。官方文档中有更多关于如何查询 API 的信息。

http://docs.puppetlabs.com/puppetdb/latest/api/index.html

## 使用导出资源

在 Puppet 主服务器中启用存储配置后，你就可以从节点的目录中导出资源。这些导出的资源随后可以在另一个节点上被收集，从而使节点能够动态、自动地交换配置信息。在本节中，我们将研究导出资源的一些常见用例。

第一个示例将从每个由 Puppet 管理的节点导出公共 SSH 主机标识密钥，并将资源集中存储在 PuppetDB 中。然后，每个节点可以收集所有其他节点的所有公共主机密钥。这种配置提高了安全性，并消除了首次通过 SSH 登录时常见的“未知主机”警告。

第二个示例使用导出资源，在额外的 Puppet 主服务器工作进程上线时动态地重新配置负载均衡器。

最后，你将看到如何动态、自动地重新配置 Nagios 监控系统，以检查新的由 Puppet 管理的系统的可用性。

## 自动化 SSH 公共主机密钥管理

当在大型网络中引入新系统时，所有其他系统的 `known_hosts` 文件会变得陈旧过时，导致用户使用 SSH 登录时出现“未知主机”警告。Puppet 通过使用存储配置和导出资源，为这个问题提供了一个简单而优雅的解决方案。当新系统上线时，Puppet 通过添加新系统的公共主机密钥来更新所有其他系统上的 `known_hosts` 文件。这种对 `known_hosts` 文件的自动化管理还提高了安全性，降低了“中间人”攻击不被注意的可能性。

在本章中你已经了解到，任何资源都可以通过在资源声明前使用 `@` 符号来虚拟声明。当资源需要被虚拟声明并导出到使用存储配置的其他所有节点时，则需要使用类似的语法 `@@`。使用 `@@` 允许任何节点的目录收集该资源。清单 6-8 展示了 SSH 公钥的这种情况。

**清单 6-8.** 导出 `sshkey` 资源

```
class ssh::hostkeys {

@@sshkey { "${::fqdn}_dsa":

    host_aliases => [ $::fqdn, $::hostname, $::ipaddress ],

    type         => dsa,

    key          => $::sshdsakey,

  }

@@sshkey { "${::fqdn}_rsa":

    host_aliases => [ $::fqdn, $::hostname, $::ipaddress ],

    type         => rsa,

    key          => $::sshrsakey,

  }

}
```

与我们目前处理过的代码相比，这段 Puppet 代码片段看起来有点奇怪。

类 `ssh::hostkeys` 应包含在网络中所有节点的目录中，以便它们的 SSH 公共主机密钥能被导出和收集。所有资源和参数都设置为来自 Facter fact 值的变量。在清单 6-8 中，两个 `sshkey` 资源已被声明为虚拟资源，并导出到中央存储配置数据库，如 `@@` 符号所示。每个资源的标题都包含后缀 `_dsa` 或 `_rsa`，以防止这两个资源相互冲突。为了确保在整个网络中每个资源都有唯一的标题，标题中还包含了导出公共主机密钥节点的完全限定域名。

`host_aliases` 参数提供了可从其他位置访问该节点的额外名称和地址。此信息很重要，可以防止从其他系统连接到该节点时出现“未知主机”警告。在此示例中，我们提供了系统的完全限定域名、短主机名和 IP 地址。每个值都来自 Facter 并且是自动提供的。

`type` 和 `key` 参数提供了公钥信息本身。`$::sshdsakey` 和 `$::sshrsakey` 的值也来自 Facter，并且在每个主机上自动可用。

导出这两个 `sshkey` 资源并不足以配置每个节点上的 `known_hosts` 文件。您还必须收集所有导出的 `sshkey` 资源，以便 Puppet 能够完全管理并保持清单 6-9 所示的 `known_hosts` 文件为最新状态。

**清单 6-9**. 收集导出的 `sshkey` 资源

```
class ssh::knownhosts {

  Sshkey <<| |>> { ensure => present }

}
```

`ssh::knownhosts` 类应包含在 Puppet 应管理 `known_hosts` 文件的所有节点的目录中。注意，我们使用了双尖括号来从 PuppetDB 收集资源。其语法与收集虚拟资源类似；然而，虚拟资源仅使用一对尖括号。同时，在收集导出的 `sshkey` 资源时，我们指定 `ensure` 参数应取值为 `present`。

配置好这两个类并将其添加到网络中每台主机的节点分类后，您可以验证主机密钥是否已在网络中的每个节点上被收集。

首先，在 `mail.example.com` 主机上运行 Puppet 代理。由于这是第一台运行 Puppet 代理的主机，您预计只会收集到两个 SSH 密钥：即邮件主机自身导出的密钥，如清单 6-10 所示。

**清单 6-10**. 在 `mail.example.com` 上首次运行 Puppet 代理

```