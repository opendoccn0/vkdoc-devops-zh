# 第 3 章

![image](img/frontdot.jpg)

## 开发和部署 Puppet

我们已经向你介绍了如何安装 Puppet 以及 Puppet 语言的基础知识。在本章中，我们将向你展示如何开发新的 Puppet 代码、测试它并部署它。这将使你能够使用 Puppet 以合乎逻辑且稳定的方式进行更改并管理你的基础设施。

为此，我们将介绍并开发一些新的 Puppet 概念，包括环境、`puppet apply` 工具以及以调试模式运行 master。

环境允许你定义、维护你的基础设施，并将其划分为适当的区域。在大多数组织中，你已经拥有其中一些区域：开发、测试、预发布、试运行等。就像一组相互隔离的生产、测试和开发系统，以有效隔离有风险的变化以保护生产服务一样，Puppet 环境旨在隔离配置的变化，并防止它们影响关键的生产基础设施。

`puppet apply` 是 Puppet 软件的独立版本。它直接读取清单文件并进行更改。使用 `puppet apply` 进行开发和测试是快速 Puppet 开发的重要组成部分。

大多数组织会为其生态系统中的所有节点设置一个或多个集中的 Puppet master，但在开发 Puppet 时，在开发机器上本地运行 Puppet master 进程可能很有用。我们将探讨如何做到这一点以及如何从中提高生产力。第 4 章将展示如何设置一个可用于生产的 Puppet master 安装。

然后，我们将展示如何使用本地 Puppet master 和 Vagrant 虚拟化工具来进一步开发和测试 Puppet 代码。在本章中，我们还将在第 1 章和第 2 章中介绍的模块概念基础上进行构建。我们向你展示如何在你的 Puppet master 上配置环境以及如何控制哪些 agent 连接到哪个环境。每个 agent 都可以连接到一个包含特定配置的特定环境。

最后，我们将实践使用版本控制系统（VCS）进行更改的工作流程，以安全且简单的方式测试小的开发更改，然后将测试通过的更改部署到 Puppet 的生产环境中。我们将逐步提高环境基础设施的灵活性和复杂性，以及它与 VCS 的集成。

我们并非从新测试邮件服务器的配置更改开始，而是像开发人员一样，从本地工作站开始。我们将使用 `puppet apply` 进行初始模块开发。

## `puppet apply` 命令与操作模式



Puppet 包含几个子命令。你在第 1 章中已经见过 `agent` 和 `master` 子命令了。`apply` 子命令则结合了 `master` 子命令的目录编译逻辑和 `agent` 子命令的状态确保行为。

## 使用 Puppet 实现 Printf 功能

首先，我们将使用 `apply` 子命令来实现 Puppet 中类似于 `printf` 或 `echo` 语句的功能，如代码清单 3-1 所示，其中展示了两种替代方法。

***代码清单 3-1***.  使用 `puppet apply` 实现 Printf

```
root@pro-puppet:∼# puppet apply -e 'notify {"Hello World": }'
Notice: Hello World
Notice: /Stage[main]//Notify[Hello World]/message: defined 'message' as 'Hello World'
Notice: Finished catalog run in 0.05 seconds

root@pro-puppet:∼# puppet apply -e 'notice ("Hello World")'
Notice: Scope(Class[main]): Hello World
Notice: Finished catalog run in 0.04 seconds
```

这两个示例都会产生输出。第一个示例通过创建一个 `notify` 资源来实现，这是一个仅向输出日志发送消息的虚拟资源。第二个示例通过调用 `notice()` 函数来产生输出，该函数会将输出写入日志。两者的区别在于，第一个示例会在运行报告中显示一个正在运行的资源，并且 `notify` 函数对其输入的容错性要高得多。

## 使用 Notify 测试 Puppet 行为

大多数 Puppet 专家都非常习惯在命令行中使用 `puppet apply` 来测试语法。Puppet 语言充满了各种小陷阱，而测试是验证行为和积累经验的最佳方式。例如，可以看一下代码清单 3-2 中的简单测试。

***代码清单 3-2***.  使用 `puppet apply` 测试 Puppet 行为

```
root@pro-puppet5:∼# puppet apply -e 'if "Puppet" == "puppet" { notify { "true!?": } }'
Notice: true!?
Notice: /Stage[main]//Notify[true!?]/message: defined 'message' as 'true!?'
Notice: Finished catalog run in 0.04 seconds
```

Puppet 中的 `==` 运算符不区分大小写。我们使用 `puppet apply` 来检查该运算符的行为。

## 将 Puppet Apply 与清单文件一起使用

我们还可以使用 `puppet apply` 来评估简短的 Puppet 清单。在下面的清单中，我们编写了两个文件资源。我们正在测试文件资源的 `autorequires` 属性。也就是说，我们正在检查被管理目录下的文件资源是否会自动要求该目录。代码清单 3-3 展示了代码，代码清单 3-4 展示了输出。

***代码清单 3-3***.  测试 autorequire 行为的代码

```
[root@pro-puppet ∼]# cat autorequires.pp

file { '/tmp/redshirt':
  ensure => directory,
}

file { '/tmp/redhsirt/logan':
  ensure => file,
}
```

***代码清单 3-4***.  测试 autorequires

```
[root@pro-puppet ∼]# puppet apply autorequires.pp
Notice: /Stage[main]//File[/tmp/redshirt]/ensure: created
Notice: /Stage[main]//File[/tmp/redshirt/logan]/ensure: created
Notice: Finished catalog run in 0.06 seconds
```

因为这段 Puppet 代码在没有对 `/tmp/redshirt/logan` 文件资源添加 `require => File['/tmp/redshirt']` 的情况下也能正常工作，所以我们可以确信 autorequire 行为实际上是有效的。请注意，显式声明依赖关系总是比让 `autorequires` 来处理要好。

我们也可以将 `puppet apply` 命令与模块一起使用。首先，我们从 GitHub 拉取 `puppetlabs-stdlib`，然后使用它提供的一个函数。代码清单 3-5 展示了从 GitHub 拉取模块的过程，代码清单 3-6 展示了使用该工具的测试清单内容。

***代码清单 3-5***.  从 GitHub 拉取模块

```
[root@pro-puppet testing]# git clone https://github.com/puppetlabs/puppetlabs-stdlib
Cloning into 'puppetlabs-stdlib'...
remote: Counting objects: 4313, done.
remote: Compressing objects: 100% (2485/2485), done.
remote: Total 4313 (delta 1676), reused 3883 (delta 1293)
Receiving objects: 100% (4313/4313), 746.01 KiB | 325 KiB/s, done.
Resolving deltas: 100% (1676/1676), done.
[root@pro-puppet testing]# ls
puppetlabs-stdlib
[root@pro-puppet testing]# mv puppetlabs-stdlib/ stdlib
```

***代码清单 3-6***.  测试使用了 `stdlib` 模块中功能的清单

```
 [root@pro-puppet testing]# ls
puppet_example.pp  stdlib
[root@pro-puppet testing]# cat puppet_example.pp

$array1 = ['one','two','three']
$array2 = ['four','five','six']

$concatenated_array = concat($array1, $array2)

notify { $concatenated_array: }
```

代码清单 3-6 中的 Puppet 代码使用了来自 `puppetlabs-stdlib` 模块的 `concat` 函数。我们需要通过在 `puppet apply` 命令行中设置 `-modulepath` 来加载该模块，如代码清单 3-7 所示。

***代码清单 3-7***.  使用 `modulepath` 的 `puppet apply`

```
[root@pro-puppet testing]# puppet apply --modulepath=/root/testing puppet_example.pp
Notice: five
Notice: /Stage[main]//Notify[five]/message: defined 'message' as 'five'
Notice: six
Notice: /Stage[main]//Notify[six]/message: defined 'message' as 'six'
Notice: one
Notice: /Stage[main]//Notify[one]/message: defined 'message' as 'one'
Notice: four
Notice: /Stage[main]//Notify[four]/message: defined 'message' as 'four'
Notice: three
Notice: /Stage[main]//Notify[three]/message: defined 'message' as 'three'
Notice: two
Notice: /Stage[main]//Notify[two]/message: defined 'message' as 'two'
Notice: Finished catalog run in 0.03 seconds
[root@pro-puppet testing]#
```

请注意，Puppet 的评估顺序是随机的。我们创建了六个 `notify` 资源，但它们以随机顺序出现。确保顺序的唯一方法是使用 `require`、`before`、`subscribe` 和 `notify` 元参数。还要注意 Puppet 中的一个行为：将一个数组传递给像 `notify`（或任何其他类型，包括用户定义类型）这样的类型时，会为数组中的每个元素生成一个该类型的资源。

我们还可以使用 `puppet apply` 和 `modulepath` 选项来开发模块。假设我们正在开发一个 `ssh` 模块，我们可以像代码清单 3-8 那样设置一个开发环境。

***代码清单 3-8***.  创建模块测试环境

```
 [root@pro-puppet development]# ls
site.pp  ssh
[root@pro-puppet development]# cat site.pp

node default {

class { 'ssh': }

}
[root@pro-puppet development]# cat ssh/manifests/init.pp
class ssh {

package { 'ssh':
    ensure => present,
  }

}
```

这个示例包含一个非常简单的 `ssh` 类和一个示例性的 `site.pp` 文件。我们可以使用代码清单 3-9 中的 Puppet 命令行来测试代码。

***代码清单 3-9***.  测试 Puppet 模块

```
[root@pro-puppet development]# puppet apply --modulepath=. --noop site.pp
Notice: /Stage[main]/Ssh/Package[ssh]/ensure: current_value absent, should be present (noop)
Notice: Class[Ssh]: Would have triggered 'refresh' from 1 events
Notice: Stage[main]: Would have triggered 'refresh' from 1 events
Notice: Finished catalog run in 0.30 seconds
```

那么这是怎么回事呢？我们创建了一个非常基础的 `site.pp` 文件，它仅仅包含了 `ssh` 类。然后我们在 `noop`（即模拟）模式下，针对 `site.pp` 文件运行了 Puppet。这种模式不会对我们的系统进行任何更改。现在我们可以返回 `ssh` 类进行额外的修改，再次在 `noop` 模式下运行 Puppet，并重复这个循环，直到达到我们的开发目标。代码清单 3-10 演示了这个过程。



### 测试 Puppet 清单

**清单 3-10**. 对`ssh`类的更改

```bash
[root@pro-puppet development]# cat ssh/manifests/init.pp
class ssh {

package { 'ssh':
    ensure => present,
  }

service { 'ssh':
    ensure  => running,
    enabled => true,
  }

}
```

然后我们可以像清单 3-11 中所示，在`noop`模式下再次运行`puppet apply`。

**清单 3-11**. 在 noop 模式下运行`puppet apply`

```bash
[root@pro-puppet development]# puppet apply --modulepath=. --noop site.pp
Error: Invalid parameter enabled at /root/development/ssh/manifests/init.pp:10 on node box1.pro-puppet.com
Error: Invalid parameter enabled at /root/development/ssh/manifests/init.pp:10 on node box1.pro-puppet.com
```

`puppet apply`运行出错了。参数`enabled`不正确；正确的值应该是`enable`。我们可以进行更改（清单 3-12），然后再次运行代码（清单 3-13）。

**清单 3-12**. 对`ssh`类的更改

```bash
...
  service { 'ssh':
    ensure => running,
    enable => true,
  }
...
```

**清单 3-13**. 测试`ssh`类

```bash
[root@pro-puppet development]# puppet apply --modulepath=. --noop site.pp
Notice: /Stage[main]/Ssh/Package[ssh]/ensure: current_value absent, should be present (noop)
Notice: /Stage[main]/Ssh/Service[ssh]/ensure: current_value stopped, should be running (noop)
Notice: Class[Ssh]: Would have triggered 'refresh' from 2 events
Notice: Stage[main]: Would have triggered 'refresh' from 1 events
Notice: Finished catalog run in 0.31 seconds
```

由于代码在`noop`模式下成功运行，我们可以相当确定它没有问题。使用`rspec-puppet`和`rspec-system`进行高级测试将在第 8 章中介绍。我们也可以使用`puppet parser validate`来发现语法错误，该命令可以集成到预接收或预提交钩子中。这种编码/测试开发周期是一个紧密的迭代循环，可以完全离线进行。此过程或与之非常相似的过程，是大多数 Puppet 清单开发的基础。

### 前台 Puppet Master

也可以在开发机器上本地运行 Puppet master 进程。这对于进行更改和测试更广泛的 Puppet 代码集合的行为非常有用。让我们看看清单 3-14 中一个可能的情景。这个情景包含一个 Hiera 组件；Hiera 将在第 12 章中全面介绍，如果您愿意，现在就可以阅读该章。首先，验证您已在`/etc/hosts`中为 Puppet DNS 名称设置了别名，如下所示：

```
127.0.0.1 puppet localhost
```

**清单 3-14**. `/etc/puppet`的布局

```bash
root@pro-puppet-dev:/etc/puppet# ls
data  environments  hiera.yaml  puppet.conf
root@pro-puppet-dev:/etc/puppet# ls environments/
development  production  staging
root@pro-puppet-dev:/etc/puppet# ls environments/development/
manifests  modules
root@pro-puppet-dev:/etc/puppet# ls environments/development/modules/
apache  collectd  concat  nrpe  postfix  stdlib  sudo
root@pro-puppet-dev:/etc/puppet# ls environments/production/modules/
apache  collectd  concat  nrpe  postfix  stdlib  sudo
root@pro-puppet-dev:/etc/puppet# ls environments/staging/modules/
apache  collectd  concat  nrpe  postfix  stdlib  sudo
root@pro-puppet-dev:/etc/puppet# ls environments/development/manifests/site.pp
environments/development/manifests/site.pp
root@pro-puppet-dev:/etc/puppet# ls data/
common.yaml  env
root@pro-puppet-dev:/etc/puppet# ls data/env/
development.yaml  production.yaml  staging.yaml
```

这是 Puppet master 上`/etc/puppet`的一个相当典型的布局。我们在这里使用了 Puppet 环境，这个特性将在本章后面详述。目前，只需注意我们在每个环境子目录中都有完整的`site.pp`和所有模块的副本。这些模块通常是源代码管理的检出点，代表了开发时间线上的不同节点：development（开发），代码正在积极开发中；staging（预发布），代码在通过质量控制和性能测试；以及 production（生产），代码正在运行并维护生产服务。当然，您可以根据自己的需要来划分这些环境。

由于我们已经在开发者的工作站上设置了代码，我们可以以调试模式运行 master（清单 3-15），并在另一个窗口中用 agent 连接到它（清单 3-15）。

**清单 3-15**. 前台 Puppet master 的输出

```bash
root@pro-puppet-dev:/etc/puppet# puppet master --no-daemonize --verbose
dnsdomainname: Name or service not known
Info: Creating a new SSL key for ca
Info: Creating a new SSL certificate request for ca
Info: Certificate Request fingerprint (SHA256): 98:B2:A7:07:0B:55:F7:04:B2:72:DE:7E:B6:83:95:E9:AE:C9:C2:09:6C:64:7E:63:
3D:FA:25:EE:B2:87:3C:DE
Notice: Signed certificate request for ca
Notice: Rebuilding inventory file
Info: Creating a new certificate revocation list
Info: Creating a new SSL key for pro-puppet-dev
Info: Creating a new SSL certificate request for pro-puppet-dev
Info: Certificate Request fingerprint (SHA256): DA:F9:16:08:8F:63:40:01:80:54:57:FD:54:15:46:21:D0:13:3C:70:83:54:BC:E4:
8A:55:D8:C1:42:BA:0F:98
Notice: pro-puppet-dev has a waiting certificate request
Notice: Signed certificate request for pro-puppet-dev
Notice: Removing file Puppet::SSL::CertificateRequest pro-puppet-dev.hsd1.or.comcast.net  at '/etc/puppet/ssl/ca/requests
/pro-puppet-dev'
Notice: Removing file Puppet::SSL::CertificateRequest pro-puppet-dev.hsd1.or.comcast.net  at '/etc/puppet/ssl/certificate
_requests/pro-puppet-dev'
Notice: Starting Puppet master version 3.1.1
```

此命令不会终止；相反，当我们连接到它时，它会打印输出，包括任何错误。请注意，在首次运行时，master 会建立自己的证书链。这对于开发来说是可以的。对于生产部署，请参考第 4 章。

接下来，在另一个窗口中，运行`puppet agent`命令（清单 3-16）。

**清单 3-16**. `puppet agent`连接到 localhost

```bash
root@pro-puppet-dev:/etc/puppet# puppet agent --test --server=puppet
Info: Retrieving plugin
Info: Loading facts in /etc/puppet/environments/production/modules/stdlib/lib/facter/puppet_vardir.rb
Info: Loading facts in /etc/puppet/environments/production/modules/stdlib/lib/facter/root_home.rb
Info: Loading facts in /etc/puppet/environments/production/modules/stdlib/lib/facter/facter_dot_d.rb
Info: Loading facts in /etc/puppet/environments/production/modules/stdlib/lib/facter/pe_version.rb
Info: Loading facts in /etc/puppet/environments/production/modules/concat/lib/facter/concat_basedir.rb
Info: Loading facts in /var/lib/puppet/lib/facter/concat_basedir.rb
Info: Loading facts in /var/lib/puppet/lib/facter/puppet_vardir.rb
Info: Loading facts in /var/lib/puppet/lib/facter/root_home.rb
Info: Loading facts in /var/lib/puppet/lib/facter/facter_dot_d.rb
Info: Loading facts in /var/lib/puppet/lib/facter/pe_version.rb
Info: Caching catalog for pro-puppet-dev.hsd1.or.comcast.net
Info: Applying configuration version '1382354758'
Notice: Puppet is running
Notice: /Stage[main]//Node[default]/Notify[Puppet is running]/message: defined 'message' as 'Puppet is running'
Notice: Finished catalog run in 0.05 seconds
```



