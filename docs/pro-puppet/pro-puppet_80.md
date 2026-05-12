# 第 12 章 Hiera：将数据与代码分离

从 Puppet 3.0 开始，Puppet 内置了一个名为 Hiera（层次化数据存储的缩写）的工具。Hiera 于 2011 年开发，旨在让 Puppet 用户能够将配置与代码分离。Puppet 非常擅长描述状态，但使用 Puppet 代码来存储配置数据最终会变得不便。Hiera 通过对外部数据进行查找，然后将这些数据暴露给 Puppet 编译器来解决这个问题。通常，适合从 Puppet 代码中提取并放入 Hiera 的数据有两类：“特定于站点的任意字符串”和“事物列表”。

在本章中，我们将安装 Hiera，介绍其配置，熟悉命令行操作，并进行一些查找。然后，我们将介绍多种 Hiera 后端，包括 `mysql` 和 `gpg` 后端、Puppet 数据绑定、高级 Puppet 函数用法，以及一些使用 Hiera 的 Puppet 示例。

在开始安装 Hiera 及其高级功能之前，让我们快速回顾一下使用 Hiera 的效果以及它对管理员的好处。

## Hiera 的强大之处

清单 12-1 中的示例将创建一个 MySQL 数据库。

***清单 12-1***. 一个 `mysql::db` 示例

```
mysql::db { 'myapp':
  user     => 'appuser',
  password => 'hunter2',
  grant    => ['all'],
}
```

这里的站点特定字符串是数据库密码：`hunter2`。在前面的章节中，我们教导您将这些变量抽象到一个类或定义的类型中，并将它们作为参数传递，将 `mysql::db` 代码段改为 清单 12-2 所示。

***清单 12-2***. 抽象化参数后的 `mysql::db` 示例

```
mysql::db { $database:
  user     => $db_user,
  password => $db_password,
  grant    => ['all'],
}
```

但这只是将 `$db_password` 变量移到了一个更高级的类或节点定义中。尽管 `$db_password` 的字符串显然是配置*数据*，但它仍然紧挨着您的 Puppet 代码。

Hiera 为这些配置数据提供了一个存放位置。可以通过调用 `hiera()` 函数来提取数据。因此，我们的 `mysql::db` 代码段变为 清单 12-3 所示。

***清单 12-3***. 使用 Hiera 的 `mysql::db` 示例

```
mysql::db { $database:
  user     => $db_user,
  password => hiera('database_password'),
  grant    => ['all'],
}
```

通过这种方式，Hiera 成为诸如密码等数据的记录来源，而 Puppet 则成为确保 Hiera 指定状态得到执行的驱动程序。

您将在下一节中了解如何配置 Hiera 及其支持的数据存储，但现在让我们将注意力转向第二类数据：事物列表。

## 列表

最终，许多站点会得到类似 清单 12-4 所示的 Puppet 清单。

***清单 12-4***. 安装一个包列表

```
$pkgs_list = [
  'yelp',
  'notify-osd-icons',
  'libpeas-1.0-0',
  'linux-image-3.5.0-26-generic',
  'python-cairo',
  'python-pygame',
  'ubuntu-sso-client-qt',
  'evolution-data-server',
  'libghc-xmonad-dev',
  'librasqal3',
  'libgnome2-bin',
  'gettext',
  'gpgsm',
  'kde-telepathy-auth-handler',
  'libv4l-0:i386',
  'libqt5v8-5:amd64',
  'libsepol1:amd64',
  'gstreamer0.10-alsa:amd64',
  'libwmf0.2-7-gtk',
  'ipsec-tools',
]
package { $pkgs_list:
  ensure => latest,
}
```

虽然大多数守护进程需要一个完整的类来安装和配置，但通过包管理器安装的大多数文件只需要一个简单的包资源，最终它们会出现在类似的列表中。这个列表的存在是件好事；它意味着该站点已承诺使用 Puppet 进行配置管理。但那个包列表本身是数据。它不属于 Puppet 代码，而应属于外部数据存储，而 Hiera 就是我们用来提取它的工具。我们将把 清单 12-4 中的代码缩短为 清单 12-5 所示的内容。

***清单 12-5***. 使用 Hiera 安装一个包列表

```
$pkgs_list = hiera('packages')
package { $pkgs_list:
  ensure => latest,
}
```

将“事物列表”和“站点特定字符串”放在 Puppet 清单中的另一个问题是，这些数据通常因请求的节点而异。开发服务器的数据库密码可能是 `testpassword2`，但生产服务器的密码要复杂得多。Ubuntu Precise 服务器有一个包列表，而 Ubuntu Trusty 服务器有一个类似的列表，但少数包名会不同。Hiera 被设计为在数据源层次结构中搜索，从最具体开始，逐渐过渡到最通用，并返回它能找到的最具体的数据。Hiera 可以访问 Puppet 可用的任何变量，并据此进行数据拆分，还可以合并来自多个层次结构的数据。

## 在早期版本的 Puppet 上安装 Hiera

如果您正在运行 Puppet 3.0，则无需执行任何操作来安装 Hiera；它已经可用。您所需要做的就是在正确的位置创建一个 `hiera.yaml` 文件。我们将在配置 Hiera 的章节中讨论 `hiera.yaml`。如果您正在运行 Puppet 2.7.x，则需要按照一些步骤来安装 Hiera。

对于每个 Puppet 主服务器，请通过系统包管理器或 Gems 安装 Hiera 包。Hiera 不需要安装在客户端上。Hiera 可以通过系统包（清单 12-6）或 RubyGems（清单 12-7）进行安装。

***清单 12-6***. 通过包安装 Hiera

```
$ puppet resource package hiera ensure=present
$ puppet resource package hiera-puppet ensure=present
```

***清单 12-7***. 通过 RubyGems 安装 Hiera

```
$ gem install hiera
$ gem install hiera-puppet
```

请注意，`hiera-puppet` 包会将一个新的 Puppet 函数放入您的 Puppet 主服务器的 Puppet 自动加载路径中。这是因为在 2.7 时代，Hiera 是 Puppet 的一个外部工具。在 Puppet 3 中，`hiera-puppet` 现已完全集成到核心中。Hiera 是一个独立的开源项目，但 Puppet 为其开发了完整的钩子。这种情况的一个后果是 `hiera-puppet` 适配层不再维护。只有最关键的错误才会被修复。如果您使用的是 Puppet 2.7，仅为了 Hiera 的好处，您也应该考虑迁移到 3.0。

![image](img/sq.jpg) **注意** 如果您使用的是早于 3.x 的 Puppet Enterprise 版本，您将无法使用 Hiera。从 3.x 版本开始，Hiera 已经安装完毕，您只需配置它即可。

## 初始 Hiera 配置

如前所述，Hiera 通过 `hiera.yaml` 进行配置。



系统中有两个`hiera.yaml`文件：
- 系统 Hiera 配置文件（通常位于`/etc/hiera.yaml`），当用户通过`hiera`命令行工具请求 Hiera 查找时使用。
- Puppet Hiera 配置文件（通常位于`/etc/puppet/hiera.yaml`），当 Puppet 执行 Hiera 查找时使用（通常是在 Puppet master 编译目录的上下文中）。该文件的位置可以通过`puppet.conf`中的`hiera_config`指令配置，默认值为`$confdir/hiera.yaml`。

命令行工具是调试层级结构和数据目录行为的好方法，其用法将在后续章节中介绍。由于存在两个`hiera.yaml`文件，并且它们的内容应保持一致，我们将创建符号链接，将`/etc/hiera.yaml`链接到`/etc/puppet/hiera.yaml`。

首先将`/etc/hiera.yaml`文件移动到`/etc/puppet`目录，然后创建符号链接，如清单 12-8 所示。

***清单 12-8***：创建 Hiera 配置文件的符号链接
```
$ mv /etc/hiera.yaml /etc/puppet/hiera.yaml
$ ln -s /etc/puppet/hiera.yaml /etc/hiera.yaml
```

![image](img/sq.jpg) **注意**：如果使用 PE，符号链接的指令会有所不同。

接下来是`hiera.yaml`文件的内容（清单 12-9）。

***清单 12-9***：默认的`hiera.yaml`文件
```
---
:backends:
  - yaml
:hierarchy:
  - defaults
  - %{clientcert}
  - %{environment}
  - global
:yaml:
  # datadir 此处为空，因此 hiera 使用其默认值：
  # - 在 *nix 上为 /var/lib/hiera
  # - 在 Windows 上为 %CommonAppData%\PuppetLabs\hiera\var
  # 指定 datadir 时，请确保目录存在。
  :datadir:
```

![image](img/sq.jpg) **注意**：本章大量使用 YAML。在继续之前，建议先熟悉 YAML（访问`http://yaml.org/`）。

请注意，文件以三个破折号（`---`）开头。这是 YAML 文件的标准格式，必须存在。

第一个块是已启用后端的 YAML 列表。Hiera 本身并非数据存储，而是具有可插拔的后端系统。目前最常用且通用的后端是 YAML 后端，它将数据存储在 YAML 文本文件中。本章后续部分将讨论启用其他后端。

第二个块是层级结构配置。此配置从上到下读取。执行查找时，会首先尝试在第一个元素上查找。如果未找到任何内容，则会在第二个元素上重试，并继续此过程，直到命中层级结构中的每个元素或查找成功。通常，如果 Hiera 在层级结构的任何级别都未找到任何内容，则会返回错误，并且 Puppet 运行将失败。

第三个块是 YAML 后端的配置。如注释所示，如果未指定默认值，它将使用`/var/lib/hiera`目录。我们的首要任务是为该配置添加一个数据目录。

## 配置 Hiera 数据目录

首先创建数据目录：
```
# mkdir /etc/puppet/data
```

然后将 YAML 配置选项修改为如清单 12-10 所示。

***清单 12-10***：YAML 后端配置
```
:yaml:
  :datadir: /etc/puppet/data
```

我们加载的每个后端都将拥有自己的配置块。现在，我们将使用 YAML 后端和`datadir`创建第一个数据文件。

## Hiera 命令行工具

有了基本配置后，我们可以通过 Hiera 运行第一个完整示例。

## 填充 Hiera 数据文件

使用清单 12-11 所示的内容创建`global.yaml`文件。

***清单 12-11***：YAML 数据文件
```
root@puppet-master-hiera-ubuntu:/etc/puppet# cat data/global.yaml
---
puppetmaster: 'puppetmaster.pro-puppet.com'
```

这将键`puppetmaster`设置为值`puppetmaster.pro-puppet.com`。

## 执行 Hiera 查找

代码就绪后，我们可以通过命令行上的 Hiera 查找来提取此数据（清单 12-12）。

***清单 12-12***：使用`hiera`命令进行查找
```
root@puppet-master-hiera-ubuntu:/etc/puppet# hiera puppetmaster
puppetmaster.pro-puppet.com
```

我们可以使用`debug`标志运行它，以查看清单 12-13 中更详细的信息。

***清单 12-13***：启用调试功能使用`hiera`命令
```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -d puppetmaster
DEBUG: Mon Sep 09 02:58:38 +0000 2013: Hiera YAML backend starting
DEBUG: Mon Sep 09 02:58:38 +0000 2013: Looking up puppetmaster in YAML backend
DEBUG: Mon Sep 09 02:58:38 +0000 2013: Looking for data source defaults
DEBUG: Mon Sep 09 02:58:38 +0000 2013: Looking for data source global
DEBUG: Mon Sep 09 02:58:38 +0000 2013: Found puppetmaster in global
puppetmaster.pro-puppet.com
```

## 使用 Puppet 执行 Hiera 查找

我们还可以在清单 12-14 中看到来自 Puppet 的目录运行。

***清单 12-14***：Puppet 中的 Hiera 查找
```
root@puppet-master-hiera-ubuntu:/etc/puppet# puppet apply -e '$foo = hiera("puppetmaster") notify { $foo: }'
Notice:puppetmaster.pro-puppet.com
Notice: /Stage[main]//Notify[puppetmaster.pro-puppet.com ]/message: defined 'message' as 'puppetmaster.pro-puppet.com'
Notice: Finished catalog run in 0.03 seconds
```

请注意，`puppet apply`命令已在第 3 章中介绍。

## 探索层级结构

现在，让我们创建一个新的 Hiera 键，并将其放在两个位置（清单 12-15 和 12-16）。

***清单 12-15***：`/etc/puppet/data/global.yaml`文件
```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat global.yaml
---
puppetmaster: 'puppetmaster.pro-puppet.com'
ntp_servers: clock4.pro-puppet.com
```

***清单 12-16***：`/etc/puppet/data/defaults.yaml`文件
```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat defaults.yaml
---
ntp_servers:
  -clock1.pro-puppet.com
  -clock2.pro-puppet.com
  - clock3.pro-puppet.com
```

我们创建了两个定义了相同键的数据文件。由于`defaults`在层级结构中位于`global`之前，因此我们看到了清单 12-17 中所示的行为。

***清单 12-17***：查找`ntp_servers`的 Hiera 结果
```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -d ntp_servers
DEBUG: Mon Sep 09 02:58:16 +0000 2013: Hiera YAML backend starting
DEBUG: Mon Sep 09 02:58:16 +0000 2013: Looking up ntp_servers in YAML backend
DEBUG: Mon Sep 09 02:58:16 +0000 2013: Looking for data source defaults
DEBUG: Mon Sep 09 02:58:16 +0000 2013: Found ntp_servers in defaults
["clock1.pro-puppet.com", "clock2.pro-puppet.com", "clock3.pro-puppet.com"]
```

返回了来自`defaults.yaml`文件的 NTP 服务器数组。这很合理，因为 Hiera 的默认行为是返回第一个成功查找的结果。但是，由于默认层级和全局层级都是静态的，这并不太有趣。让我们改用动态层级结构。

## 构建动态层级结构

回顾我们的层级结构：
```
:hierarchy:
  - defaults
  - %{clientcert}
  - %{environment}
  - global
```

`%{environment}`变量的语法意味着 Puppet 变量`$environment`将用作层级结构的一部分。



环境（Environments）和 `environment` 变量首次在第 3 章中引入。为环境创建两个文件（代码清单 12-18 和 12-19）。

**代码清单 12-18**. `/etc/puppet/data/prod.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat prod.yaml
---
syslog_server: 'loghost.pro-puppet.com'
```

**代码清单 12-19**. `/etc/puppet/data/dev.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat dev.yaml
---
syslog_server: 'badlogs.pro-puppet.com'
```

我们在这里看到的是，`syslog_server` 变量被定义了两次，一次用于生产环境，一次用于开发环境。

### 使用变量的 Hiera 查找

我们可以使用简单的命令行语法与 Hiera 一起探索此配置的行为，如代码清单 12-20 和 12-21 所示。

**代码清单 12-20**. 查找 `syslog_server` 的 Hiera 命令

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -d syslog_server environment=prod
DEBUG: Mon Sep 09 03:37:42 +0000 2013: Hiera YAML backend starting
DEBUG: Mon Sep 09 03:37:42 +0000 2013: Looking up syslog_server in YAML backend
DEBUG: Mon Sep 09 03:37:42 +0000 2013: Looking for data source defaults
DEBUG: Mon Sep 09 03:37:42 +0000 2013: Looking for data source prod
DEBUG: Mon Sep 09 03:37:42 +0000 2013: Found syslog_server in prod
loghost.pro-puppet.com
```

**代码清单 12-21**. 在开发环境中查找 `syslog_server` 的 Hiera 命令

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -d syslog_server environment=dev
DEBUG: Mon Sep 09 03:37:46 +0000 2013: Hiera YAML backend starting
DEBUG: Mon Sep 09 03:37:46 +0000 2013: Looking up syslog_server in YAML backend
DEBUG: Mon Sep 09 03:37:46 +0000 2013: Looking for data source defaults
DEBUG: Mon Sep 09 03:37:46 +0000 2013: Looking for data source dev
DEBUG: Mon Sep 09 03:37:46 +0000 2013: Found syslog_server in dev
badlogs.pro-puppet.com
```

### 使用 Puppet 变量进行 Hiera 查找

如代码清单 12-22 和 12-23 所示，我们也可以使用 Puppet 客户端来执行查找。在两个清单中，我们都使用 `puppet apply` 来分配一个变量，该变量的值来自 Hiera，然后使用 `notify` 资源将其打印出来。不同之处在于，当 Puppet 在不同环境中运行时，Hiera 的行为会有所不同，这由 `--environment` 命令行参数指定。

**代码清单 12-22**. 使用 `puppet apply` 查找 `syslog_server`

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# puppet apply --environment=prod -e '$syslog = hiera("syslog_server") notify { $syslog: }'
Notice:loghost.pro-puppet.com
Notice: /Stage[main]//Notify[loghost.pro-puppet.com ]/message: defined 'message' as 'loghost.pro-puppet.com'
Notice: Finished catalog run in 0.04 seconds
```

**代码清单 12-23**. 在开发环境中使用 `puppet apply` 查找 `syslog_server`

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# puppet apply --environment=dev -e '$syslog = hiera("syslog_server") notify { $syslog: }'
Notice:badlogs.pro-puppet.com
Notice: /Stage[main]//Notify[badlogs.pro-puppet.com ]/message: defined 'message' as 'badlogs.pro-puppet.com'
Notice: Finished catalog run in 0.04 seconds
```

从 `prod` 环境连接并执行 `$syslog = hiera('syslog_server')` 的 Puppet 代理将获得运行在 `loghost.pro-puppet.com` 上的真实 syslog 服务器。而从 `dev` 环境连接的 Puppet 代理将得到一个指向运行在 `badlogs.pro-puppet.com` 上的非生产日志服务器的 `$syslog`。

结合一些像代码清单 12-24 这样的 Puppet 代码，这意味着完全相同的代码可以在生产环境和开发服务器上运行，但产生不同的结果。这保持了生产日志的干净和内容充实，并确保在开发环境中运行的 Puppet 代码是对生产环境中运行的 Puppet 代码的良好模拟。

**代码清单 12-24**. 在 Puppet 清单中查找 `syslog_server`

```
class { 'syslog-ng':
  loghost => hiera('syslog_server'),
}
```

### 层级组织

我们可以根据在目录编译时可用的任何事实或变量来划分层级。由于 RedHat 衍生版和 Debian 衍生版之间存在巨大差异，根据 `$osfamily` 事实进行划分非常常见。你可以在下面的清单中看到一个非常复杂的层级。

```
:hierarchy:
  - environments/%{environment}/data/fqdn/%{fqdn}
  - environments/%{environment}/data/osfamily/%{osfamily}/%{lsbdistcodename}
  - environments/%{environment}/data/osfamily/%{osfamily}/%{lsbmajdistrelease}
  - environments/%{environment}/data/osfamily/%{osfamily}/%{architecture}
  - environments/%{environment}/data/osfamily/%{osfamily}/common
  - environments/%{environment}/data/modules/%{cname}
  - environments/%{environment}/data/modules/%{caller_module_name}
  - environments/%{environment}/data/modules/%{module_name}
  - environments/%{environment}/data/common
```

我们现已学习了如何创建数据文件并从中获取数据，并介绍了 Hiera 的分层骨架是如何有用的。现在让我们看看如何将更具结构化的数据放入 Hiera。

### 复杂数据结构

到目前为止，我们已经看到 Hiera 返回字符串和字符串数组，而没有过多考虑类型。但 Hiera 也可以返回任意结构化的数据。数组、哈希和复合数据结构也可以被返回。这些数据结构也可以被合并。这意味着我们可以配置 Hiera，为一个键返回一个数组，该数组的元素来自层级的不同级别。这是一个非常强大的特性，我们将投入大量时间来讨论它。

#### 返回结构化数据

代码清单 12-25 提供了一个 YAML 格式的数组和哈希类型的示例。代码清单 12-26 显示了对这两个键的查找。

**代码清单 12-25**. `/etc/puppet/data/defaults.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat defaults.yaml
---
ntp_servers:
  - clock1
  - clock2
  - clock3
testuser:
  gid: 1001
  uid: 1001
  gecos: Puppet Test User
  shell: /bin/bash
```

**代码清单 12-26**. 查找 `ntp_servers` 的 Hiera 命令

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera ntp_servers
["clock1", "clock2", "clock3"]root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera testuser
{"uid"=>1001, "gecos"=>"Puppet Test User", "gid"=>1001, "shell"=>"/bin/bash"}
```

#### 数组合并

Hiera 也可以执行来自多个层级的数组合并。您必须在 `hiera.conf` 中全局配置 Hiera 的 `:merge_behavior:`，如代码清单 12-27 所示。

**代码清单 12-27**. `/etc/puppet/hiera.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat ../hiera.yaml  | grep merge
:merge_behavior: native
```

确保 `global.yaml` 包含代码清单 12-28 所示的内容，并且 `defaults.yaml` 包含代码清单 12-25 的内容。然后我们可以在代码清单 12-29 中展示合并行为。

**代码清单 12-28**. `/etc/puppet/data/global.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat global.
```



`yaml`
```
ntp_servers:
  - clock4
```

***列表 12-29***. 使用 Hiera 合并对 `ntp_servers` 进行 Hiera 查询

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -a ntp_servers
["clock1", "clock2", "clock3", "clock4"]
```

该数组已从层级结构的所有层级合并而来。请注意，这里我们使用了 `-a` 标志来强制进行数组查找。

我们也可以将其用于动态层级结构。列表 12-30 至 12-32 展示了数据文件应如何配置。列表 12-33 和 12-34 展示了 Hiera 在不同环境中的行为。

***列表 12-30***. `/etc/puppet/data/prod.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat prod.yaml
---
syslog_server: 'loghost.pro-puppet.com'
```

***列表 12-31***. `/etc/puppet/data/dev.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat dev.yaml
---
syslog_server: 'badlogs.pro-puppet.com'
users:
  - 'dev1'
  - 'dev2'
```

***列表 12-32***. `/etc/puppet/data/global.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat global.yaml
---
ntp_servers:
  - clock4
users:
  - 'admin1'
  - 'admin2'
```

***列表 12-33***. 在生产环境中对 users 进行 Hiera 查询

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -a users environment=prod
["admin1", "admin2"]
```

***列表 12-34***. 在开发环境中对 users 进行 Hiera 查询

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -a users environment=dev
["dev1", "dev2", "admin1", "admin2"]
```

如您所见，我们可以将“谁被允许访问机器”这个问题交由 Hiera 数据服务处理，而不是在 Puppet 逻辑中实现。相同的 Puppet 代码可同时处理这两种情况，如列表 12-35 所示。

***列表 12-35***. Hiera `localusers` Puppet 类

```
class localusers {
  $users = hiera('users)

  localusers::user { $users: }
 }
```

## 哈希合并

通过在 `hiera.yaml` 中设置 `merge_behavior`（列表 12-36）并安装 RubyGem `deep_merge`（列表 12-37），Hiera 可以对哈希进行合并。

***列表 12-36***. `/etc/puppet/hiera.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat ../hiera.yaml  | grep merge
:merge_behavior: deep
```

***列表 12-37***. 安装 `deep_merge` Gem

```
$ gem install deep_merge
Fetching: deep_merge-1.0.0.gem (100%)
Successfully installed deep_merge-1.0.0
1 gem installed
Installing ri documentation for deep_merge-1.0.0...
Installing RDoc documentation for deep_merge-1.0.0...
```

另外需对您的 Hiera 数据做一些进一步修改（列表 12-38 至 12-41）。

***列表 12-38***. `/etc/puppet/data/defaults.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat defaults.yaml
---
ntp_servers:
  - clock1
  - clock2
  - clock3
backup_class:
  backup_server: 'backup.pro-puppet.com'
```

***列表 12-39***. `/etc/puppet/data/dev.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat dev.yaml
---
syslog_server: 'badlogs.pro-puppet.com'
users:
  - 'dev1'
  - 'dev2'
backup_class:
  backup_dirs:
```

***列表 12-40***. `/etc/puppet/data/global.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat global.yaml
---
ntp_servers:
  - clock4
users:
  - 'admin1'
  - 'admin2'
backup_class:
  backup_dirs:
    - '/etc'
```

***列表 12-41***. `/etc/puppet/data/prod.yaml` 文件

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# cat prod.yaml
---
syslog_server: 'loghost.pro-puppet.com'
backup_class:
  backup_dirs:
    - '/var/'
    - '/app/'
    - '/opt/app/'
```

我们可以在列表 12-42 至 12-44 中看到这些查找的结果。

***列表 12-42***. 在既非生产也非开发的某些环境中对 `backup_class` 进行 Hiera 查询

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -h backup_class environment=dev
{"backup_dirs"=>["/etc"], "backup_server"=>"backup.pro-puppet.com"}
```

***列表 12-43***. 在生产环境中对 `backup_class` 进行 Hiera 查询

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -h backup_class environment=prod
{"backup_server"=>"backup.pro-puppet.com", "backup_dirs"=>["/"], "backup_dir"=>["/var/", "/app/", "/opt/app/", /etc/"]}
```

***列表 12-44***. 在开发环境中对 `backup_class` 进行 Hiera 查询

```
root@puppet-master-hiera-ubuntu:/etc/puppet/data# hiera -h backup_class environtment=development
{"backup_dirs"=>["/etc"], "backup_server"=>"backup.pro-puppet.com"}
```

这里我们看到哈希中的某些键（例如 `backup_server`）对所有查找都是全局设置的。但 `backup_dirs` 数组则是根据客户端签到（check-in）的环境来设置的。如果客户端从未被记录的环境签到，默认仅备份该服务器上的 `/etc`。请注意，我们使用了 `-h` 标志来强制进行哈希查找。如果客户端从生产环境签到，则会备份额外的目录。

Hiera 让我们能够将配置与 Puppet 代码分离，这有助于简化 Puppet 代码并聚焦于数据。

## 其他后端（Backend）

Hiera 具有可插拔的后端系统，允许同时加载多个后端，但本节中我们仅介绍几个最常用的后端：

- `file` 后端
- JSON 后端
- MySQL 后端
- `gpg` 后端

这些后端会影响您的查找行为，我们将在介绍到它们时进行说明。将字符串放入 Hiera 可以帮助您避免在 Puppet 模块中硬编码特定于站点的字符串，而 `file` 后端则使您能够从模块的 `files` 目录中提取特定于站点的文件。

以 `openvpn` 模块为例。该模块应包含当前模块应有的内容——模板化的配置文件、包-文件-服务模式，等等。它还应包含用于私钥和证书的文件资源。这些文件通常以 `.pem` 格式存储在文件系统中，用于建立 VPN 的加密组件。该类的 `manifests/init.pp` 文件示例如列表 12-45 所示。

***列表 12-45***. `modules/openvpn/manifests/init.pp` 文件

```
class openvpn(
  $local_net   = '10.0.5.0/24',
  $full_tunnel = false,
){
  # 包
  package { 'openvpn-server':
    ensure => present,
  }

  # 文件
  file { '/etc/openvpn/openvpn.conf':
    ensure  => file,
    content => template('openvpn/openvpn.conf.erb'),
    require => Package['openvpn-server'],
  }

  file { '/etc/openvpn/openvpn.crt':
    ensure => present,
    source => 'puppet:///puppet/openvpn/openvpn.crt',
  }

  file { '/etc/openvpn/openvpn.key':
    ensure => present,
    source => 'puppet:///puppet/openvpn/openvpn.key',
  }

  # 服务
  service { 'openvpn':
    ensure  => running,
    enabled => true,
    require => File['/etc/openvpn/openvpn.conf'],
  }
 }
```

总体来看，这个类写得不错。



