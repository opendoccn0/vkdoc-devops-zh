# 你是否曾思考过基础设施？

你是否曾从某个 ASF（Apache 软件基金会）项目下载过 `.jar` 文件，从 `kernel.org` 下载过 Debian 的 `.iso` 镜像，或者只是在维基百科上读过一篇文章？你是否曾停下来想过，这些比特数据是如何从某个地方传输到你这边的？是谁在运行那些机器，搭建那些网络，又在这一切出问题时接收那些页面？

功能完善的基础设施是一个常被忽视，但却是蓬勃发展的开源生态系统中必不可少的组成部分。在上述例子中，可能有一些人，他们的兼职或全职工作就是照料和维护这些系统。

不过，那些都是大型的重要项目，那我们这些其他项目该怎么办呢？

#### 从 Jenkins 的视角看需求

对于像 Jenkins（[`jenkins-ci.org`](http://jenkins-ci.org)）这样的项目来说，其基础设施的需求已经变得非常庞大，以至于无法再安放在某个“代码托管平台”上，或者舒适地托管在某位社区成员的 `Linode` 实例上。Jenkins 在多个地点拥有多台机器，例如 OSUOSL（[`osuosl.org`](http://osuosl.org)），甚至还有亚马逊的 EC2 上。

起初，Jenkins 采用的是老式方法，也就是错误的方法：手动一台接一台地打造机器，调整配置，直到机器在生产环境中看似能正常工作。这种情况一直持续到一次（非常）代价高昂的配置错误，导致一台机器无意中提供了远超其应该服务的数 TB 数据，而 Jenkins 只有在收到超额账单后才注意到并纠正了这个昂贵的错误。

在这次“事件”之后，Jenkins 开始将 Puppet 纳入其管理工具包，以实现几个关键目标。基础设施应该是：

- 可测试的（当然，是在生产环境之外）
- 可审计的
- 透明的

不幸的是，将现有的、手工打造的基础设施迁移到由 Puppet 管理，是一个漫长而乏味的过程。想象一下在飞行途中重建喷气发动机，同时还要努力保持飞行高度稳定；这很难。

#### Jenkins 的具体做法

从一开始，Jenkins 的 Puppet 工作就与 Vagrant 紧密结合。Vagrant 能与 Puppet 很好地集成，允许用户轻松地启动一个基于 Linux 的虚拟机，并使用 Puppet 对其进行配置。让我们深入了解不同方面的细节。

##### 运行 Puppet

Puppet 可以通过两种方式之一运行：客户端-服务器架构和“独立模式”，前者是更常见的用例。客户端-服务器模型有其优点，例如能够立即推送更改，或者从所有节点收集所谓的 facts（事实），但 Jenkins 使用的是独立模式。

Jenkins 想引入一种方法来消除额外的服务依赖；由于拥有多个地点，在使用客户端-服务器模型时，你只有两个选择：在一个地点引入单点故障，或者在每个地点部署一个 Puppet master。

这还涉及一个简单性的问题；由于 Vagrant 通过使用这种独立模式与 Puppet 集成，Jenkins 实际上是在本地以与生产环境更一致的方式测试他们的 manifest（清单）。

##### 权衡取舍

正如你可能预料到的，放弃客户端-服务器模型意味着 Jenkins 必须自己复制某些功能。例如，由于 Jenkins 无法向机器推送更新，Jenkins 有一个模块用于从 Git 自动更新每台机器。这个模块，如代码清单 9-9 所示，管理着从 Git 仓库定期拉取更新并运行每台机器的根 manifest 的过程：

***代码清单 9-9.** 管理 Git 拉取请求并运行根 Manifest*

```
class autoupdate {

include autoupdate::setup

Class["autoupdate::setup"] -> Class["autoupdate"]

cron {

"pull puppet updates" :
  command    => "(cd /root/infra-puppet && sh run.sh)",
  user       => root,
  minute      => 15,
  ensure      => present;

# 不妨在某个时候清理这些文件
"clean up old puppet logs" :
  command    => "rm -f /root/infra-puppet/puppet.*.log",
  user       => root,
  hour       => 4,
  minute      => 30,
  weekday    => '*',
  ensure      => present;

} }

class autoupdate::setup {

exec {

"setup_git_repo" :
  cwd    => "/root",
  creates => "/root/infra-puppet",
  command => "git clone git://github.com/jenkinsci/infra-puppet.git",
  require => Package["git-core"],
  # 对于新机器的情况，我们可能已经拥有这个目录
  unless => "test -d /root/infra-puppet/.git",
  path    => ["/usr/bin", "/usr/local/bin"],

}
```

此外，由于 Jenkins 没有使用客户端-服务器模块，这意味着 Jenkins 无法利用 Puppet 模块依赖管理方面的一些最新进展（示例用法：[`puppetlabs.com/blog/using-puppet-modules-to-install-and-manage-wordpress`](http://puppetlabs.com/blog/using-puppet-modules-to-install-and-manage-wordpress)）。所采取的方法是使用 Git 子模块来管理对其他可重用模块的依赖，例如：

- `puppetlabs-stdlib`：许多 Puppet Labs 模块的公共依赖项
- `puppetlabs-firewall`：用于管理 `iptables` 规则
- `puppetlabs-ntp`：用于自动设置 `ntp`、`crons` 等
- `puppet-sshd`：用于管理 `sshd_configs` 并保持守护进程运行
- `puppet-concat`：用于管理或拼接不支持 `conf.d/` 风格目录的服务的配置
- `puppet-postgres`：用于设置 PostgreSQL 权限、数据库等

使用 `puppet-module-tool`，Puppet 可以在 Puppet Forge（参见[`forge.puppetlabs.com`](http://forge.puppetlabs.com)）上创建、安装和搜索模块，这是寻找和共享 Puppet 模块的地方。从 Puppet 版本 2.7.12 开始，`puppet-module-tool` 已被移入核心功能。

大多数 Puppet 模块都发布到 Puppet Forge，但它们的源代码通常托管在 Github 上，这使得将它们添加为子模块变得很容易，例如：

```
> cd project-root
> git submodule add git://github.com/puppetlabs/puppetlabs-firewall.git modules/firewall
> git commit -m "添加防火墙模块以管理 iptables"
```

将其添加到目录树后，在特定机器上使用它就相当简单了（注意：防火墙模块会添加一些资源，某些模块可能需要使用 `include` 才能正确使用），如代码清单 9-10 所示：

***代码清单 9-10.** 通过添加防火墙设置来扩展我们的配置*

```
firewall {

'000 接受所有 icmp 请求' :
  proto => 'icmp',
  action => 'accept';

'001 接受入站 ssh 请求' :
  proto => 'tcp',
  port   => 22,
  action => 'accept';

# 等等，等等

}
```

子模块方法可能是一把双刃剑，如果不小心，可能会伤到自己。一方面，添加子模块能在一定程度上内置版本冻结功能。但另一方面，如果子模块更新过于频繁，或者处于持续的迭代中，那么你会让父项目中充斥着只是为了更新子模块引用的提交。

无论使用客户端-服务器模式还是独立模式，重用 Puppet Forge 中的现有模块都是一个好决定，可以帮助快速启动项目，让你专注于自己的特定需求，而不是重新发明轮子。

#### 真相之源

这种独立设置与客户端-服务器模型相比的另一个主要区别在于由 Puppet 管理的机器的“真相之源”。在传统的客户端-服务器架构中，Puppet master 是老大，老大说了算。在 Jenkins 的设置中，GitHub 是我们唯一的真相之源。这意味着，无论我们仓库中“master”分支的状态如何，那就是机器的状态（大概有 15 分钟的延迟）。



这种方法的第二个主要好处是，Jenkins 能够通过 GitHub 的拉取请求轻松接受对基础设施的贡献。你可以（理论上）提交一个拉取请求，在 Jenkins 基础设施上添加一个全新的服务，该请求可以被审查并合并，而无需“核心”团队向你提供硬件本身的访问权限。

#### 使用 Vagrant 进行测试

Jenkins 从我们的 Puppet 设置中获得的许多灵活性，并非完全来自 Puppet，而是 Puppet 与 Vagrant 的结合。很难想象有比这更方便的方式，能在不到 40 分钟内搭建一个完整的 BIND9 名称服务器¹⁸。

Jenkins 需要一个名称服务器，而且它需要快速搞定。幸运的是，它已经有了一套现有的 Puppet 基础设施，所以添加一个名称服务器的工作量并不大。

首先，Jenkins 创建了一个分支来开展工作，然后设置了一些文件夹（为了保密，部分路径已修改）：

***列表 9-11.** 将 BIND9 添加到我们的配置中*

> `git checkout -b build-a-nameserver-quick`

> `mkdir -p modules/bind/manifests modules/bind/files`

> `vim modules/bind/manifests/init.pp`

经过大约 10 分钟查找软件包名称后，他们定义了一组基本资源，构成了一个基于 BIND9 的简单名称服务器，如列表 9-11 所示：

```
package {
     'bind' :
      ensure => present, # 确保软件包已安装在 Ubuntu 上
      name    => 'bind9';
}

service {
     "bind" :
      ensure => running, # 确保它在开机时启动并运行
      require => Package['bind'],
      name     => 'bind9';
}

# 开放我们的防火墙（由 puppetlabs-firewall 提供），允许
# TCP 和 UDP 的 DNS 流量
firewall {
"900 accept tcp DNS queries" :
proto => "tcp",
port    => 53,
action => "accept";
"901 accept udp DNS queries" :
proto => "udp",
port    => 53,
action => "accept";
}
```

如果你曾经设置过 BIND，就会知道安装和运行起来并不难。真正困难的是那些令人困惑、反复无常的配置文件。使用 Vagrant，我们会进入一个紧密的绑定-挫败-迭代循环：

```
> vagrant up # 同时会在虚拟机上线时进行配置
> vagrant ssh # 登录到我们的虚拟机
# 检查一切是否正常，哦，等等，不，不正常，
# 你为什么要那样做，BIND？为什么！啊！你太蠢了！别那样
# 表现，否则我就关掉你，就这样！
> vagrant destroy # 我要让 BIND 看看谁才是老大！
> vim init.pp # 好吧，我们哪里出错了。
```

在你的情况中，你可能不像 Jenkins 那样频繁使用 `vagrant destroy` 命令，但很难长时间不彻底清理（`destroy` 命令所做的）并仅凭纯粹的 Puppet 清单重新开始。

在“快速构建名称服务器”项目进行到大约第 35 分钟时，Jenkins 已经让一切运行起来，并在本地机器上针对 Vagrant 虚拟机内运行的名称服务器执行 `dig(1)` 命令，进行最终检查以确保所有功能完全正常，然后将代码发送到 GitHub：

```
> git commit modules/bind -m "此处应填写详细且有描述性的提交信息"
> git push origin
```

在 15 分钟内，相应的机器上线，成为一个经过全面测试、代码审查、可重现且功能正常的名称服务器。

#### 回到起点

不幸的是，Jenkins 项目的目标不是构建一个教科书式的基础设施，而是构建一个能工作并持续工作的基础设施，这样 Jenkins 就能专注于打造一个一流的 CI 服务器（我们可以在此补充说明，Puppet Labs 正在使用它：[`jenkins.puppetlabs.com`](http://jenkins.puppetlabs.com)）。我们可以每天回顾，弄清楚事情为何如此以及如何变成这样，而所有这些都记录在 Git 仓库中。

多亏了 Puppet，再加上一点 Vagrant，很多事情都能“直接运行”而无需过多干预，这就是 Jenkins 能够在不投入大量时间的情况下拥有庞大基础设施的原因。

#### 下一步看什么？

Puppet 可以与 Augeas¹⁹ 结合使用，让你无需使用模板就能修改现有文件。

如果你开始在多个主机上使用 Puppet，你可能想进一步了解 Puppet Dashboard，这是一个网络应用程序，可以让你监控所有 Puppet 管理节点的状态。

你可能还想查看 PuppetDB，²⁰ 它是一个 Puppet 数据仓库，用于管理、存储和检索所有平台生成的数据。

社区还创建了许多现有的 Puppet 模块，你可以在 Puppet Forge（一个可重用 Puppet 模块的仓库）中找到它们。

所有提到的工具都在其网页上提供了丰富的文档，并设有邮件列表、Google 群组、互联网中继聊天频道，甚至三者兼备。请访问他们的网站以获取更多信息。

如果你正在寻找关于 Puppet 的进一步文献，有两本近期出版的书籍可供参考：James Turnbull 和 Jeffrey McCune 合著的 *Pro Puppet*（Apress, 2011）以及 John Arundel 所著的 *Puppet 2.7 Cookbook*（Packt Publishing, 2011）。前者对 Puppet 进行了很好的整体介绍，也涵盖了高级主题和大量最佳实践。后者包含了许多小型且易于复用的方案，可解决你日常使用 Puppet 时遇到的问题。

#### 替代方案

通过 Vagrant 和 Puppet，我们研究了两种有助于开发、测试和运维的工具。然而，选择这两个工具完全是基于我个人的偏好，市面上还有许多其他配置管理框架，另外两个重要的开源工具是 CFEngine²¹ 和 Chef。



