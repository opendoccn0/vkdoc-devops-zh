# Puppet 变量作用域与模块管理

理解关键概念：在早期版本的 Puppet 中，变量作用域是动态的，通常难以预测。在现代 Puppet（3.x 或更高版本）中，变量作用域变得更加静态，最佳实践要求所有变量都根植于顶级作用域，例如`$::ssh::params::sshd_package`。通过这些变更，非核心开发者无需深入了解变量作用域的细节。请使用参数化类、根作用域变量，并避免使用继承。

![image](img/sq.jpg) **注意** 你可以在`http://docs.puppetlabs.com/puppet/3/reference/lang_scope.html`了解更多关于变量作用域、变通方法及相关问题的信息。

## *Puppet 风格指南*

Puppet 现在有一个风格指南，访问地址为`http://docs.puppetlabs.com/guides/style_guide.html`。建议至少通读一遍，因为它能让你了解 Puppet 代码的正确风格，而且文档篇幅不长。重点内容如下：

*   使用两个空格缩进，不要使用制表符（`tab`）。
*   尽可能避免使用继承。
*   `=>`（哈希火箭或胖箭头）应保持对齐。
*   变量使用显式的顶级作用域，例如`$::osfamily`。

Puppet 还有一个用于强制执行风格指南的代码检查工具，名为`puppet-lint`，可通过`gem`安装。使用方式如代码清单 2-8 所示。

***代码清单 2-8***. Puppet lint 示例

```
root@pro-puppet4:∼ # puppet-lint parent-scope.pp
ERROR: ssh::params not in autoload module layout on line 2
ERROR: ssh not in autoload module layout on line 10
WARNING: top-scope variable being used without an explicit namespace on line 12
```

许多人会在开发时安装预置或后置钩子来自动运行`puppet-lint`。例如 OpenStack 基础设施团队，已将`puppet-lint`集成到其持续集成和代码审查系统中。

安装好 Puppet 并定义好节点后，我们现在可以为各主机创建模块了。但首先，让我们快速回顾一下模块的基础知识。

## 用模块创造更多魔法

在第 1 章中，我们学习了模块：包含资源、类、文件和配置模板的自包含集合。我们将使用多个模块来定义每个主机配置的各个方面。例如，使用一个模块管理 Web 服务器上的 Apache，另一个模块管理邮件服务器上的 Postfix。

模块是 Puppet 清单的结构化集合。Puppet 会搜索模块路径（默认是`/etc/puppet/modules/`和`/var/lib/puppet/modules`）来加载模块。这些路径由`modulepath`配置选项控制，该选项在`/etc/puppet/puppet.conf`中设置。这意味着我们无需手动将这些文件导入 Puppet——一切会自动完成。

![image](img/sq.jpg) **注意** 这些路径对于 Puppet Enterprise 用户会有所不同。Puppet Enterprise 使用复合的`modulepath`，从`/opt/puppet/share`引入标准模块，从`/etc/puppetlabs/modules`引入本地模块。

模块的结构至关重要。例如，`sudo`模块包含以下内容，如代码清单 2-9 所示。

***代码清单 2-9***. 模块文件结构

```
sudo/
sudo/manifests
sudo/manifests/init.pp
sudo/files
sudo/templates
```

在`init.pp`（代码清单 2-10）中，我们创建一个与模块同名的类。

***代码清单 2-10***. `init.pp`

```
class sudo {
configuration...
}
```

最后，我们可以使用`include`函数将模块（如我们在第 1 章中创建的`sudo`模块）应用到节点上，如代码清单 2-11 所示。

***代码清单 2-11***. `site.pp`片段

```
node 'puppet.example.com'
{
  include sudo
}
```

`include`函数将类或模块中的资源添加到节点，此示例中将`sudo`模块中的所有资源添加到`puppet.example.com`节点中。

![image](img/sq.jpg) **提示** 你并非必须自己创建模块。Puppet Forge（`http://forge.puppetlabs.com`）上包含大量现成的模块，你可以直接使用或根据环境进行修改。这使得 Puppet 入门变得非常简单快速。

Puppet 模块工具是 Puppet 的一部分。在本书编写时，模块工具是 Puppet 核心的一部分，但未来可能会独立出来，以便获得更紧密、更快速的开发周期。你不需要做任何特殊操作来获取该工具。你可以使用`puppet module generate name-name`语法生成一个空白的`puppet`模块，其中第一个名称是你或你组织的名称，第二个名称是你所管理的服务名称，如代码清单 2-12 中的`propuppet-amanda`。

***代码清单 2-12***. 生成 Puppet 模块模板

```
root@pro-puppet4:∼ # puppet module generate propuppet-amanda
Notice: Generating module at /root/propuppet-amanda
propuppet-amanda
propuppet-amanda/Modulefile
propuppet-amanda/README
propuppet-amanda/manifests
propuppet-amanda/manifests/init.pp
propuppet-amanda/spec
propuppet-amanda/spec/spec_helper.rb
propuppet-amanda/tests
propuppet-amanda/tests/init.pp
```

在第 8 章中，你将学习更多关于 Puppet 模块工具及其他加速模块开发和测试的工具。

现在，让我们学习如何使用版本控制工具管理模块内容，如第 1 章中所推荐的。

## 对模块进行版本控制

由于模块是自包含的配置集合，我们还需要适当管理这些模块的内容，以便执行变更控制。我们建议你使用版本控制系统（VCS）来管理内容。

版本控制是大多数开发者用来跟踪应用程序源代码变更的方法。版本控制记录一系列文件或对象的状态，并允许你以版本（`revision`）的形式定期捕获该状态。这使你能够跟踪文件和对象的变更历史，并在出错时恢复到之前的版本。这使得配置管理更加容易，避免错误修改或意外删除配置数据等问题。

在此，我们将展示如何使用 Git（一种分布式版本控制系统，DVCS）管理 Puppet 清单。分布式版本控制支持跨多个主机跟踪变更，使多人协作开发模块变得更加容易。Git 被许多大型开源项目（如 Linux 内核）使用，最初由 Linus Torvalds 为此目的开发。Git 功能强大，但学习基本步骤并不难。你可以使用任何适合你环境的版本控制系统，例如许多人使用 Subversion 或 CVS 实现相同目的。

首先，我们需要安装 Git。在大多数平台上，我们安装`git`包。例如，在 Red Hat 和 Ubuntu 上：

```
$ sudo yum install git
```

或

```
$ sudo apt-get install git
```

Git 安装完成后，我们需要向 Git 标识自己，以便跟踪操作者和操作详情：

```
$ git config --global user.name "Your Name"
$ git config --global user.email your@email.address.com
```



现在，让我们将包含模块的目录置于版本控制之下，在我们的例子中是`/etc/puppet/modules`。我们切换到该目录，然后执行`git`二进制程序来初始化新的 Git 仓库：

```
$ cd /etc/puppet/modules
$ git init
```

这会在`/etc/puppet/modules`目录中创建一个名为`.git`的目录，该目录将保存我们 Git 仓库的所有细节和跟踪数据。

现在，我们可以使用`git`二进制程序和`add`选项将文件添加到这个仓库中：

```
$ git add *
```

这会将当前工作目录中的所有内容添加到 Git。你也可以使用`git`和`rm`选项来移除你不希望保留在仓库中的项目：

```
$ git rm filename
```

然而，这并不意味着我们的模块已经完全被 Git 仓库跟踪。与 Subversion 和其他版本控制系统一样，我们需要“提交”我们想要跟踪的对象。提交过程会捕获要跟踪和管理的对象状态，并创建一个修订版来标记该状态。你也可以在目录中创建一个名为`.gitignore`的文件。该文件中指定的每个文件或目录都将被 Git 忽略，并且永远不会被添加。

不过，在提交之前，我们可以使用`git status`命令查看 Git 的当前状态：

```
$ git status
```

这会告诉我们，当我们提交时，Git 会将内容添加到仓库，并基于该状态创建一个修订版。

现在，让我们将修订版提交到仓库：

```
$ git commit –a –m "Initial commit"
```

`–m`选项指定了一条提交信息，允许我们记录即将提交的修订版。在这里详细说明你更改了什么以及为什么更改会很有用，这样更容易找出每个修订版中包含的内容，并在需要时更容易找到合适的回退点。如果你需要更多空间来编写提交信息，可以省略`–m`选项，Git 会打开你的默认编辑器，允许你输入更全面的信息。

现在，更改已提交到仓库，我们可以使用`git log`命令查看最近的提交：

```
$ git log
```

我们可以看到一些关于此次提交的信息。首先，Git 使用 SHA1 哈希值来跟踪修订版；例如，Subversion 使用数字编号——1、2、3 等等。每个提交都有一个唯一的哈希值分配给它。我们还会看到关于谁创建了此次提交的详细信息，以及告诉我们此次提交内容的提交信息。

每次添加新模块或文件时，你都需要使用`git add`命令将其添加到 Git，然后提交它以将其存储在仓库中。我们建议你定期添加和提交更改，以确保拥有足够细粒度的修订版，从而能够轻松回滚到更早的状态。

![image](img/sq.jpg) **提示** 如果你对 Git 感兴趣，我们强烈推荐 Scott Chacon 的优秀著作《Pro Git》，该书同样由 Apress 出版（2009 年）。这本书有纸质版和在线版，可分别于`www.apress.com`和`http://progit.org/book/`获取。Scott 同时也是 Git 托管网站 GitHub（`http://www.github.com`）的主要开发者之一，你可以在该网站上找到许多与 Puppet 相关的模块。

回到 Puppet，我们简单的`sudo`模块是一个很好的 Puppet 入门介绍，但它仅仅展示了 Puppet 的一小部分能力。现在是时候扩展我们的 Puppet 知识并开发一些新的、更高级的模块了，首先从用于管理主机上 SSH 的模块开始。然后，我们将创建一个模块来管理`mail.example.com`上的 Postfix，一个模块来管理 Solaris 主机`db.example.com`上的 MySQL，另一个模块来管理 Apache 和网站，最后创建一个模块来用 Puppet 自身管理 Puppet。

我们还将向你介绍一些关于组织、编写和管理模块及配置的最佳实践。

### 创建一个管理 SSH 的模块

我们首先需要创建一个合适的模块结构。我们将在 Puppet master 上的`/etc/puppet/modules`目录下执行此操作：

```
$ cd /etc/puppet/modules
$ puppet module generate propuppet-ssh
$ mv propuppet-ssh ssh
```

此处的`mv`命令是必需的，因为该模块将被引用为包含`ssh`类的`ssh`模块，并且需要命名为`ssh`以便 Puppet 正确加载它。如果该模块被推送到 Puppet Forge 或 GitHub，则应该保留完整的名称`propuppet-ssh`。

接下来，我们在模块内部创建一些类和一些初始资源，如清单 2-13 所示。一个存根的`ssh`类应该已经创建好了；你只需要修改它。

***清单 2-13***。`ssh`模块

```
ssh/manifests/init.pp

class ssh {
 class { '::ssh::package': } ->
 class { '::ssh::config': }  ->
 class { '::ssh::service':}  ->
 Class['ssh']
}

ssh/manifests/install.pp

class ssh::install {
  package { "openssh":
    ensure => present,
  }
}

ssh/manifests/config.pp

class ssh::config {
  file { "/etc/ssh/sshd_config":
    ensure  => present,
    owner   => 'root',
    group   => 'root',
    mode    => 0600,
    source  => "puppet:///modules/ssh/sshd_config",
    require => Class["ssh::package"],
    notify  => Class["ssh::service"],
  }
}

ssh/manifests/service.pp

class ssh::service {
  service { "sshd":
    ensure     => running,
    hasstatus  => true,
    hasrestart => true,
    enable     => true,
    require    => Class["ssh::config"],
  }
}
```

在清单 2-13 中，我们通过将所管理服务的组件划分为功能域（要安装的软件包、要配置的文件以及要执行或运行的服务）来创建一个功能结构。

我们创建了一个名为`ssh`的类（我们需要确保模块是有效的），并使用`include`函数将所有类添加到模块中。

我们创建了三个类：`ssh`、`ssh::install`、`ssh::config`和`ssh::service`。模块可以由多个类组成。我们使用`::`命名空间语法来在我们的模块中创建结构和组织。`ssh`前缀告诉 Puppet 每个类都属于`ssh`模块，并且类名是其后缀。

![image](img/sq.jpg) **提示** 我们还需要在`ssh/files/`目录中创建一个`sshd_config`文件，以便我们的`File["/etc/ssh/sshd_config"]`资源可以提供该文件。最简单的方法是复制一个现有的功能正常的`sshd_config`文件并使用它。稍后，我们将向你展示如何创建模板文件，这些文件允许你在文件中配置按主机定制的配置。如果没有这个文件，Puppet 将报告此资源的错误。

当 Puppet 加载`ssh`模块时，它会搜索`manifests`目录中以`.pp`为后缀的文件，在其中查找带命名空间的类，并自动导入它们。这意味着`ssh::config`和其他类会自动可用。

我们的`ssh`模块目录结构如清单 2-14 所示（其中大部分内容是在生成时由 Puppet 模块工具打印出来的）。

***清单 2-14***。SSH 模块目录结构

```
root@pro-puppet4:/etc/puppet/modules# find.
.
./ssh
./ssh/Modulefile
./ssh/README
./ssh/manifests
./ssh/manifests/init.pp
./ssh/manifests/service.pp
./ssh/manifests/config.pp
./ssh/manifests/package.pp
./ssh/spec
./ssh/spec/spec_helper.rb
./ssh/tests
./ssh/tests/init.pp
./ssh/files
./ssh/files/sshd_config
```

简洁明了。

![image](img/sq.jpg) **提示** 你可以通过另一层来嵌套类，例如`ssh::config::client`，并且我们自动导入的魔法仍然有效，只需将这个类放在`ssh/manifests/config/client.pp`文件中即可。

#### `ssh::install`类

现在我们已经创建了结构，让我们看看我们创建的类和资源。我们从包含`Package["openssh"]`资源的`ssh::install`类开始，该资源用于安装 OpenSSH 软件包。



看起来很简单，但我们很快就遇到了一个障碍——我们希望在 `Example.com` 的所有主机上管理 SSH，而在这些平台上，OpenSSH 包有不同的名称：

*   Red Hat：`openssh-server`
*   Ubuntu：`openssh-server`
*   Solaris：`openssh`

我们如何确保 Puppet 为每个平台安装正确命名的包？答案在于 **Facter**，Puppet 的系统清单工具。在每次 Puppet 运行时，Facter 会查询主机的数据并将其发送到 Puppet master。这些数据包括主机的操作系统，该数据在我们的 Puppet 清单中作为一个名为 `$osfamily` 的变量可用。现在我们可以使用此变量来为每个平台选择适当的包名称。让我们重写 `our ssh::package` 类，如 清单 2-15 所示。

***清单 2-15*** 重写 `ssh::package` 类

```
class ssh::install {

$package_name = $::osfamily  ?
    'RedHat'  => "openssh-server",
    'Debian'  => "openssh-server",
    'Solaris' => "openssh",
    },

package { 'ssh':
    ensure => present,
    name   => $package_name,
  }
}
```

在 `ssh::params` 类的前言中，我们使用了 Puppet 称之为*选择器*的条件语法。要构建一个选择器，我们将包含要选择值的变量（此处为 `$::osfamily`）指定为属性的值，并在其后跟一个问号（`?`）。然后我们在新行上列出一系列选择；例如，如果 `$::osfamily` 的值为 `Solaris`，则 `name` 属性的值将被设置为 `openssh`，以此类推。请注意，我们本可以用简单的正则表达式形式指定多个值，例如 `/(Solaris|Ubuntu|Debian)/`。然而，许多 Puppet 用户认为这会降低可读性，我们在 清单 2-15 中没有使用它。

你可以看到我们将包资源的标题更改为 `ssh`，并指定了一个名为 `name` 的新属性。正如我们在 第一章 中解释的，每个资源由一个类型、标题和一系列属性组成。每个资源的属性包括一个名称变量（即 namevar），该属性的值用于确定资源的名称。例如，Package 和 Service 资源使用 `name` 属性作为其 namevar，而 File 类型使用 `path` 属性作为其 namevar。大多数情况下，我们不需要指定 namevar，因为它与标题是同义词。例如，在这个资源中：

```
file { "/etc/passwd":
  ...
}
```

我们不需要指定 namevar，因为该值将从标题 `"/etc/passwd"` 中获取。但通常我们会在许多地方引用资源，并且可能想要一个简单的别名，所以我们可以给资源一个标题，并按如下方式指定其 namevar：

```
file { "passwd":
  path => "/etc/passwd",
  ...
}
```

现在我们可以将此资源引用为 `File["passwd"]`，作为一个别名简写。

![image](img/sq.jpg) **注意** 您还应该阅读关于 `alias` 元参数的内容，它提供了类似的功能，详见 `http://docs.puppetlabs.com/references/latest/metaparameter.html#alias`。

在我们当前的示例中，我们正在管理的包的名称在不同主机上有所不同。因此，我们希望为资源指定一个通用名称，并为要安装的实际包指定一个由平台选择的值。

![image](img/sq.jpg) **警告** 选择器匹配不区分大小写。您还可以在 `http://docs.puppetlabs.com/puppet/latest/reference/lang_conditional.html#selectors` 看到选择器中正则表达式的一些其他示例。

我们还可以指定一个名为 `default` 的值：

```
default => "ssh",
```

如果没有其他列出的选择匹配，则使用此值。如果我们不指定 `default` 值且没有选择匹配，则 `name` 属性将被设置为 nil 值。*Puppet 风格指南*对 `case` 语句和选择器的默认值有几个要求：

1.  所有选择器和 case 语句必须有一个默认值。
2.  如果默认行为在大多数平台上存在疑问，则默认值应调用 `fail()` 函数。
3.  如果作者意图实现无效果的穿透，则 `default: { }` 是可接受的。

这里的默认值 `ssh` 有效吗？在 Ubuntu 上安装 `ssh` 是可行的，但 Ubuntu 被 `$::osfamily` Debian 所覆盖，那么还有其他什么操作系统会运行这段代码？在 FreeBSD 上，没有 `ssh` 端口可以安装。OS X 同样如此；因此，这个默认值并不明智。我们应该将其替换为：

```
default => fail("Module propuppet-ssh does not support osfamily: ${::osfamily}")
```

可以想象，这种为特定平台选择适当值的要求经常出现。这意味着我们最终可能会在 Puppet 代码中分散大量非常相似的条件语句。这相当混乱；作为最佳实践，我们建议将所有条件检查移动到一个单独的类中。这大大提高了代码的可读性。

我们通常将这个类称为 *module*`::params`，因此在当前案例中，它应该被命名为 `ssh::params`。和之前一样，我们将把这个类存储在一个单独的文件中。让我们创建该文件：

```
$ touch ssh/manifests/params.pp
```

我们可以在 清单 2-16 中看到该类。

***清单 2-16*** `ssh::params` 类

```
class ssh::params {
  case $::osfamily {
    Solaris: {
      $ssh_package_name = 'openssh'
    }
    Debian: {
      $ssh_package_name = 'openssh-server'
    }
    RedHat: {
      $ssh_package_name = 'openssh-server'
    }
    default: {
      fail("Module propuppet-ssh does not support osfamily: ${::osfamily}")
    }
  }
}
```

你可以看到，在我们的 `ssh::params` 类内部，我们创建了另一种条件语句：`case` 语句。与选择器非常相似，`case` 语句操作于一个变量的值，此处是 `$::osfamily`。与选择器不同，`case` 语句允许我们指定一组操作，如果变量的值匹配某个分支，则执行这些操作。在我们的案例中，我们正在设置我们创建的一个新变量 `$ssh_package_name` 的值。你也可以在这里执行其他操作，例如包含一个类或一个资源，或者执行其他一些函数。

现在我们需要打开我们的 `ssh::package` 类，并对其进行修改以便与 `ssh::params` 类一起使用，如 清单 2-17 所示。

***清单 2-17*** SSH Package 类

```
class ssh::package {
  include ssh::params
  package { 'ssh':
    ensure => present,
    name   => $::ssh::params::ssh_package_name,
  }
}
```

你可以看到，我们的命名空间对其他事情也很有用，这里我们使用了来自其他类的变量。我们可以通过将变量名前缀上其所属的类来引用另一个类中的变量，此处是 `ssh::params`。在这种情况下，无需处理混乱的条件语句，要安装的包名称将使用 `$::ssh::params::ssh_package_name` 参数的值。我们的资源现在更加整洁、简单且易于阅读。如果需要回顾，你可以参考本章前面关于变量作用域的讨论。

![image](img/sq.jpg) **提示** 那么如何引用命名空间资源呢？就像其他资源一样；例如，`Package[$::ssh::params::ssh_package_name]`。

![image](img/sq.jpg) **注意** 你可以在 `http://docs.puppetlabs.com/puppet/latest/reference/lang_conditional.html` 阅读更多关于 case 语句和选择器的信息。

最后，我们需要在我们的 `ssh` 类中包含这个新类。



```puppet
class ssh {
  class { '::ssh::package': } ->
  class { '::ssh::config': }  ->
  class { '::ssh::service':}  ->
  Class['ssh']
}
```

这些类资源告诉 Puppet，当你包含`ssh`模块时，你将获得所有这些类。它们还通过`->`语法构建了一个内部依赖关系。

## 函数

我们用于包含类和模块的`include`指令被称为*函数*。函数是在 Puppet master 上运行以执行操作的命令。Puppet 还有许多其他函数，包括用于调用外部命令并返回结果的`generate`函数，以及用于在 master 上记录消息并有助于测试配置的`notice`函数。例如：

`notice("这是一条通知消息，其中包含了 $ssh_package 变量的值")`

函数仅在 Puppet master 上运行，不能在客户端上运行，因此只能使用 master 上可用的资源。

你可以在`http://docs.puppetlabs.com/references/stable/function.html`查看完整的函数列表，我们将在后续章节中介绍其他各种函数。你还可以在`http://docs.puppetlabs.com/guides/custom_functions.html`找到关于如何编写自定义函数的文档，我们将在第 10 章中讨论开发函数。

我们将回到`ssh::params`类，并在发现 OpenSSH 配置中其他特定于平台的元素时添加更多变量。

## `ssh::config` 类

现在让我们进入下一个类`ssh::config`，我们可以在清单 2-18 中看到它。

***清单 2-18***。 `ssh::config` 类

```puppet
class ssh::config {
  file { "/etc/ssh/sshd_config":
    ensure  => present,
    owner   => 'root',
    group   => 'root',
    mode    => 0440,
    source  => 'puppet:///modules/ssh/sshd_config',
    require => Class['ssh::install'],
    notify  => Class['ssh::service'],
  }
}
```

注意清单 2-18 中`file`资源的`source`参数。这是 Puppet 的语法，表示“从 Puppet master 复制此文件”。此处的路径表示在`ssh`类中的`files`目录下查找名为`sshd_config`的文件。语法：

```puppet
source => 'puppet:///modules/ldap/ldap.conf',
```

表示在`ldap`模块的`files`目录下查找名为`ldap.conf`的文件。

我们知道`sshd_config`文件的位置在不同操作系统上会有所不同。因此，我们需要为文件的名称和位置添加另一个条件。让我们回到示例 2-16 中的`ssh::params`类并添加一个新变量：

```puppet
class ssh::params {
  case $::osfamily {
    Solaris: {
      $ssh_package_name = 'cswopenssh'
      $ssh_service_config = '/etc/opt/csw/ssh/sshd_config'
    }
    Debian: {
      $ssh_package_name = 'openssh-server'
      $ssh_service_config = '/etc/ssh/sshd_config'
    }
    RedHat: {
      $ssh_package_name = 'openssh-server'
      $ssh_service_config = '/etc/ssh/sshd_config'
    }
    default: {
      fail("模块 propuppet-ssh 不支持 osfamily: ${::osfamily}")
    }
  }
}
```

我们将`$ssh_service_config`变量添加到条件判断的每个分支中，然后更新`ssh::config`类中的 file 资源：

```puppet
include ssh::params

file { ::$ssh::params::ssh_service_config:
  ensure = > present,
  ...
}
```

同样，我们不需要在资源中添加混乱的条件判断；我们只需引用`$::ssh::params::ssh_service_config`变量。

我们还可以看到 file 资源包含两个元参数，即`require`和`notify`。这两个元参数都指定了资源与类之间的关系。你会注意到这两个元参数都引用了类，而不是单个资源。它们告诉 Puppet，应该在此 file 资源与被引用类中的每个资源之间建立关系。

![image](img/sq.jpg) **提示**  最佳实践是与整个类建立关系，而不是与另一个类中包含的某个资源建立关系，因为这允许类的内部结构发生变化，而无需重构与该类相关的资源声明。

例如，`require`元参数告诉 Puppet，指定类中的所有资源必须先于当前资源处理。在我们的示例中，必须在 Puppet 尝试管理服务的配置文件之前安装 OpenSSH 软件包。

`notify`元参数创建了一个通知关系。如果当前资源（服务的配置文件）被更改，则 Puppet 应通知`ssh::service`类中包含的所有资源。在当前情况下，“通知”将导致`ssh::service`类中的服务资源重新启动，确保如果我们更改了配置文件，服务将重新启动并运行正确的、更新后的配置。

![image](img/sq.jpg) **提示**  存在一种称为*链接*的简写方法，用于指定元参数关系，例如`require`和`notify`。你可以在`http://docs.puppetlabs.com/guides/language_tutorial.html#chaining_resources`阅读关于链接的内容。

那么，为什么要指定整个`ssh::service`类，而不仅仅是`Service['sshd']`资源呢？这是另一个最佳实践，使我们能够简化类的维护以及类之间的关系。想象一下，如果我们不是只有一个软件包，而是有二十个软件包。如果我们不要求整个类，那么就需要在`require`语句中指定每个单独的软件包，就像这样：

```puppet
require => [ Package['package1'], Package['package2'], Package['package3']
],
```

![image](img/sq.jpg) **提示**  在列表四周加上方括号[]会创建一个 Puppet 数组。你可以将数组指定为变量和许多属性的值；例如，你可以在单个资源中指定多个项目：

`package { [ 'package1', 'package2', 'package3' ]: ensure => installed }`

除了数组，Puppet 还支持哈希语法，你可以通过`http://docs.puppetlabs.com/guides/language_tutorial.html#hashes`查看。

我们需要为每个需要依赖软件包的资源都这样做，这使得我们的`require`语句变得冗长且容易出错，最重要的是，每次添加新的软件包需求时，都需要更新所有关联的资源。

由于我们要求了整个类，因此无论我们向`ssh::install`类中添加多少个软件包都没有关系——Puppet 知道在管理配置文件之前先安装软件包，而且我们不必每次更改时都更新大量资源。这意味着我们的类成为了模块的公共 API，增强了可用性，并使得在不破坏兼容性的情况下进行小的更新成为可能。



![image](img/sq.jpg) **提示** 在当前的例子中，我们可以利用数组来扩展 `ssh::params` 类中的变量。例如，将 `$ssh_package_name` 改为数组后，我们就能指定多个需要安装的软件包，而无需在 `ssh::install` 类中创建另一个 `Package` 资源。Puppet 足够智能，能够识别出当你指定一个值为数组的变量时，它应当展开该数组；因此，将 `$ssh_package_name` 变量的值改为 `[ openssh, package2, package3 ]` 后，`ssh::install` 类将安装全部三个软件包。这极大地简化了 `ssh` 模块的维护工作，因为我们只需在一个地方修改值，就能管理多个配置项。

## `ssh::service` 类

现在来看我们的最后一个类 `ssh::service`，并更新它以体现我们的新实践：

```
class ssh::service {
  include ssh::params
  service { $::ssh::params::ssh_service_name:
    ensure      => running,
    hasstatus   => true,
    hasresstart => true,
    enable      => true,
    require     => Class['ssh::config'],
  }
}
```

我们还将新变量 `$ssh_service_name` 添加到了 `ssh::params` 类中：

```
class ssh::params {
  case $::osfamily {
    Solaris {
      $ssh_package_name = 'cswopenssh'
      $ssh_service_config = '/etc/opt/csw/ssh/sshd_config'
      $ssh_service_name = 'cswopensshd'
  }
...
}
```

接下来，我们再审视一下 `Service[$::ssh::params::ssh_service_name]` 资源（位于本节开头），这是我们首次看到被管理的服务。你会注意到两个重要的属性：`ensure` 和 `enable`，它们分别指定资源的状态和运行级别。资源的状态指明服务是正在运行还是已停止；运行级别则指明服务是否会在开机时启动，例如通过 `chkconfig` 或 `enable-rc.d` 命令控制。

Puppet 能够管理多种服务框架，如 SMF 和 init 脚本，并能执行启动、停止和重启服务等操作。它通过尝试识别平台所使用的服务框架并执行相应命令来实现这一点。例如，在 Red Hat 上它可能会执行：

```
$ service sshd restart
```

如果 Puppet 无法识别你的服务框架，它将退而求其次，通过简单解析进程表来查找与它尝试管理的服务同名的进程。这显然不是理想方案，因此最好是向 Puppet 提供更多关于你服务的信息，以确保它能妥善管理。我们在 `ssh::service` 类中指定的 `hasstatus` 和 `hasrestart` 属性，就是向 Puppet 传达服务重要信息的方式之一。如果我们将 `hasstatus` 设置为 true，那么 Puppet 就知道该服务框架支持某种状态查询命令。例如，在 Red Hat 上它知道可以执行以下命令：

```
$ service sshd status
```

这样它就能准确判断服务是已启动还是已停止。`hasrestart` 属性也遵循同样的原理，它指明服务拥有重启命令。

现在，如果我们将新的 `ssh` 模块包含到 Puppet 节点中，就能看到 Puppet 管理完整服务的情况，如清单 2-19 所示。

***清单 2-19*** 添加 `ssh` 模块

```
class base {
  include sudo
  include ssh
}

node 'puppet.example.com' {
  include base
}

node 'web.example.com' {
  include base
}

node 'db.example.com' {
  include base
}

node 'mail.example.com' {
  include base
}
```

这里我们创建了一个名为 `base` 的类，用于放置那些所有节点共用的基础或通用模块。目前，这些模块包括 `sudo` 和 `ssh`。接着，我们在每个 `node` 语句中通过 `include` 引入了这个类。

## 创建管理 Postfix 的模块

现在，我们来创建一个模块，用于管理 `mail.example.com` 上的 Postfix。我们从一个与 SSH 模块类似的结构开始。本例中，我们已知要安装邮件服务器的平台，因此无需包含任何条件逻辑。不过，如果我们在不同平台上有多个邮件服务器，利用刚才展示的例子，可以轻松调整模块以适应不同的操作系统。

```
root@pro-puppet4:/etc/puppet/modules# puppet module generate propuppet-postfix
Notice: Generating module at /etc/puppet/modules/propuppet-postfix
propuppet-postfix
propuppet-postfix/Modulefile
propuppet-postfix/README
propuppet-postfix/manifests
propuppet-postfix/manifests/init.pp
propuppet-postfix/spec
propuppet-postfix/spec/spec_helper.rb
propuppet-postfix/tests
propuppet-postfix/tests/init.pp
root@pro-puppet4:/etc/puppet/modules# mv propuppet-postfix postfix
```

然后，我们需要添加一个 `files` 目录和几个文件：

```
root@pro-puppet4:/etc/puppet/modules# cd postfix
root@pro-puppet4:/etc/puppet/modules# mkdir files
root@pro-puppet4:/etc/puppet/modules# mkdir templates
root@pro-puppet4:/etc/puppet/modules# touch files/master.cf
root@pro-puppet4:/etc/puppet/modules# touch manifests/package.pp
root@pro-puppet4:/etc/puppet/modules# touch manifests/config.pp
root@pro-puppet4:/etc/puppet/modules# touch manifests/service.pp
root@pro-puppet4:/etc/puppet/modules# touch templates/main.cf.erb
```

### `postfix::package` 类

我们的 Postfix 模块中也有一些与 SSH 模块类似的资源。例如，在 `postfix::package` 类中，我们安装了两个软件包：`postfix` 和 `mailx`：

```
class postfix::package {
  package { [ "postfix", "mailx" ]:
    ensure => present,
  }
}
```

![image](img/sq.jpg) **注意** 我们使用数组在单个资源语句中指定了两个软件包。这是一个有用的快捷方式，允许你在单个资源中指定多个项目。

### `postfix::config` 类

接下来是 `postfix::config` 类，我们将用它来配置 Postfix 服务器。

```
class postfix::config {
  File {
    owner => 'postfix',
    group => 'postfix',
    mode  => 0644,
  }

file { '/etc/postfix/master.cf':
    ensure  => present,
    source  => 'puppet:///modules/postfix/master.cf',
    require => Class['postfix::install'],
    notify  => Class['postfix::service'],
  }

file { '/etc/postfix/main.cf':
    ensure  => present,
    content => template('postfix/main.cf.erb'),
    require => Class['postfix::install'],
    notify  => Class['postfix::service'],
  }
}
```

你可能注意到了一些新语法：我们指定了首字母大写的 `File` 资源类型，且没有指定标题。这种语法被称为*资源默认值*，它允许我们为特定资源类型指定默认值。在本例中，`postfix::config` 类内的所有 `File` 资源都将由用户 `postfix` 和组 `postfix` 拥有，权限模式为 `0644`。资源默认值仅适用于当前作用域。

全局默认值的一个常见用途是定义一个全局的“文件桶”（filebucket），用于备份被 Puppet 修改的文件。你可以在 `http://docs.puppetlabs.com/references/stable/type.html#filebucket` 查看 `filebucket` 类型以及如何全局使用它的示例。

我们还在 `File['/etc/postfix/main.cf']` 资源中引入了一个新属性——`content`。你已经见过 `source` 属性，它允许 Puppet 提供文件服务，并且我们已经将其用在了其中一个 `File` 资源 `File['/etc/postfix/master.cf']` 上。`content` 属性允许我们将文件资源的内容指定为一个字符串，但它也允许我们为文件指定一个模板。模板通过一个名为 `template` 的函数来指定。




如前所述，函数是在 Puppet 主服务器上运行并返回值的命令。在本例中，`template` 函数允许我们指定一个嵌入式 Ruby（ERB）模板（`http://ruby-doc.org/stdlib/libdoc/erb/rdoc/`），从而为我们的配置文件创建模板化内容。我们这样指定模板：

```
content => template('postfix/main.cf.erb'),
```

我们指定了函数名称 `template`，并在括号内放置了包含该模板的模块名称以及模板文件的名称。当 Puppet 知道我们指定了模块名称时，它会到 `postfix/templates` 目录下查找所需的文件——此处为 `main.cf.erb`。

## `require` 函数

除了 `include` 函数之外，Puppet 还有一个名为 `require` 的函数。`require` 函数的工作方式与 `include` 类似，区别在于它引入了资源包含的某种顺序。使用 `include` 函数时，资源不会按任何顺序被包含。唯一的例外是单个资源，它们通过关系（例如，使用元参数）来强制规定某些顺序。`require` 函数告诉 Puppet，所有被 require 的资源都必须先处理。例如，如果我们指定了以下内容：

```
class ssh {
  require ssh::params
  include ssh::install
  include ssh::config
  include ssh::service
}
```

那么 `ssh::params` 的内容将在 `ssh` 类中的任何其他 include 或资源之前被处理。这是一种简单的方法，用于指定比元参数关系粒度更低的清单顺序，但不建议将其作为常规方法。这是因为 Puppet 通过在 required 类中的所有资源与当前类之间创建关系来实现此功能。这可能导致资源之间的循环依赖。如果使用元参数来指定需要排序的资源之间的关系，那么代码会更清晰、更优雅，也更易于调试。

在清单 2-20 中，你可以看到我们的模板文件。

**清单 2-20**。Postfix 的 `main.cf` 模板

```
soft_bounce = no
command_directory = /usr/sbin
daemon_directory = /usr/libexec/postfix
mail_owner = postfix
myhostname = <%= @hostname %>
mydomain = <%= @domain %>
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
unknown_local_recipient_reject_code = 550
relay_domains = $mydestination
smtpd_reject_unlisted_recipient = yes
unverified_recipient_reject_code = 550
smtpd_banner = $myhostname ESMTP
setgid_group = postdrop
```

你可以看到一个相当典型的 Postfix `main.cf` 配置文件，其中添加了两个使用 Facter 事实来正确填充文件的 ERB 变量。每个变量都包含在 `<%=` 和 `%>` 括号内，并在 Puppet 运行时被替换为事实值。你可以在模板中以这种方式指定任何变量。当前作用域中的 Puppet 变量可作为 Ruby 实例变量 `@varname` 和 Ruby 局部变量 `varname` 使用。变量 `$mydomain` 是一个 Postfix 变量，因为它没有包含在 `<%=` 和 `%>` ERB 括号内，并且不会被 Ruby 解释。

较旧的模板可能会使用局部变量语法，而较新的模板应使用实例变量语法。实例变量语法更优越，因为局部变量语法可能与 Ruby 语言中的保留关键字冲突。

这是一个非常简单的模板，而 ERB 拥有许多与 Ruby 相同的能力，因此你可以构建利用迭代、条件判断和其他功能的模板。你可以在 `http://docs.puppetlabs.com/guides/templating.html` 了解更多关于如何使用模板的信息。

**提示** 你可以使用以下命令轻松检查 ERB 模板的语法是否正确：

`erb -x -T '-'`*`mytemplate`*`.erb | ruby –c`

将 *`mytemplate`*`.erb` 替换为你想要检查语法的模板名称。

## `postfix::service` 类

接下来是 `postfix::service` 类，它管理我们的 Postfix 服务：

```
class postfix::service {
  service { 'postfix':
    lensure      => running,
    hasstatus   => true,
    hasrestart  => true,
    enable      => true,
    require     => Class['postfix::config'],
  }
}
```

最后，我们有了核心的 `postfix` 类，在该类中我们包含了 `postfix` 模块中的所有其他类：

```
class postfix {
  include postfix::install
  include postfix::config
  include postfix::service
}
```

然后，我们可以将 `postfix` 模块应用到 `mail.example.com` 节点：

```
node 'mail.example.com' {
  include base
  include postfix
}
```

现在，当 `mail.example.com` 节点连接时，Puppet 将应用 `base` 和 `postfix` 模块中的配置。

## 使用 `mysql` 模块管理 MySQL

我们的下一个挑战是在 Solaris 主机 `db.example.com` 上管理 MySQL。为此，我们将创建第三个模块，名为 `mysql`。我们按如下方式创建模块结构：

```
root@pro-puppet4:/etc/puppet/modules# puppet module generate propuppet-mysql
Notice: Generating module at /etc/puppet/modules/propuppet-mysql
propuppet-mysql
propuppet-mysql/Modulefile
propuppet-mysql/README
propuppet-mysql/manifests
propuppet-mysql/manifests/init.pp
propuppet-mysql/spec
propuppet-mysql/spec/spec_helper.rb
propuppet-mysql/tests
propuppet-mysql/tests/init.pp
root@pro-puppet4:/etc/puppet/modules# mv propuppet-mysql mysql
```

并添加文件：

```
mysql/files/my.cnf
mysql/manifests/install.pp
mysql/manifests/config.pp
mysql/manifests/service.pp
mysql/templates/
```

### `mysql::install` 类

我们的第一个类是 `mysql` 类，包含在 `init.pp` 文件中，我们在其中加载此模块所需的所有类：

```
class mysql (
  $group                  = 'mysql',
  $service_enabled  = true,
  $service_running  = true,
  $user                     = 'mysql'
){
  class { 'mysql::install':
    user  => $user,
    group => $group,
  }
  class { 'mysql::config':
    user  => $user,
    group => $group,
  }
  class { 'mysql::service':
    ensure  => $service_running,
    enabled => $service_enabled,
  }
}
```

这是我们在模块中首次使用参数化类的示例。这种类型的类在被调用时会接收参数，从而使模块具有更大的灵活性和可复用性。理想情况下，你的基础模块中不应包含任何特定于站点的配置，所有配置都应作为参数暴露给模块的基类。在刚开始时，你不需要在模块中构建这种抽象级别；然而，当你通过 Puppet Module Forge 或 GitHub 与世界共享模块时，请尽量构建尽可能通用的模块。

请注意，参数化类看起来与定义的类型非常相似。还要注意，我们使用了 `=` 符号而不是 `=>` 符号，并且最后一个参数后面有一个尾随逗号。在 Puppet 2.7 中，最后一行的尾随逗号会导致错误，但你应该包含它，因为大多数新代码都应为 Puppet 3 编写。按照惯例，必需参数（没有默认值的参数）放在最前面，其他参数随后，两个列表各自按字母顺序排序。同样值得指出的是，这个示例有些刻意；更有价值的是暴露那些构成模板值（用于创建 `my.conf`）的参数。

让我们快速浏览一下要创建的其他类，从 `mysql::install` 开始。

```
class mysql::install (
  $user,
  $group
){
  $mysql_pkgs = ['mysql5',
                 'mysql5client',
                 'mysql5rt',
                 'mysql5test',
                 'mysql5devel' ]
  package { $mysql_pkgs:
    ensure  => present,
    require => User[$user],
  }
}
```




```puppet
user { $user:
    ensure     => present,
    comment => 'MySQL user',
    gid           => $group,
    shell         => '/bin/false',
    require     => Group[$group],
  }

group { $group:
    ensure => present,
  }
}
```

可以看到，我们在`mysql::install`类中使用了两种新的资源类型：`User`和`Group`。我们还创建了一个`mysql`组，然后创建了一个用户，并通过`gid`属性将该用户添加到我们创建的组中。接着，我们添加了相应的`require`元参数，以确保用户和组按正确的顺序创建。

### `mysql::config`类

接下来，我们添加`mysql::config`类：

```puppet
class mysql::config (
  $user,
  $group,
){
  file { '/opt/csw/mysql5/my.cnf':
    ensure  => present,
    source  => 'puppet:///modules/mysql/my.cnf',
    owner   => $user,
    group    => $group,
    require  => Class['mysql::install'],
    notify     => Class['mysql::service'],
  }

file { '/opt/csw/mysql5/var':
    group     => $user,
    owner    => $group,
    recurse  => true,
    require   => File['/opt/csw/mysql5/my.cnf'],
  }
}
```

可以看到，我们添加了一个`File`资源来管理`/opt/csw/mysql5`目录。通过将目录指定为资源的标题并将`recurse`属性设置为`true`，我们让 Puppet 递归遍历该目录及其下的所有子目录，并将其中所有对象的所属用户和组都改为`mysql`。

### `mysql::service`类

然后我们添加`mysql::service`类：

```puppet
class mysql::service (
  enabled,
  ensure,
){

service { 'cswmysql5':
    ensure     => $ensure,
    hasstatus  => true,
    hasrestart => true,
    enabled    => $enabled,
    require    => Class['mysql::config'],
  }
}
```

值得注意的是，`ensure =>`可以接受`true`和`false`值，并且它会按你预期的方式对其进行解释。

最后，我们可以将`mysql`模块应用到`db.example.com`节点上：

```puppet
node 'db.example.com' {
  include base
  include mysql
}
```

现在，当`db.example.com`节点连接时，Puppet 将应用`base`和`mysql`模块中的配置。

由于`mysql`模块的所有参数都有合理的默认值，我们无需为其指定任何参数。然而，如果我们想要修改其配置或行为，只需像下面这样简单地修改节点定义即可：

```puppet
node 'db.example.com' {
  include base
  class { 'mysql':
    user                    => 'staging-mysql',
    service_running => false,
    service_enabled => false,
  }

}
```

## **审计**

除了修改配置的正常模式（以及用于模拟提议配置的`--noop`模式）之外，Puppet 还提供了一种审计模式。一个常规的 Puppet 资源用于控制你希望某个配置项所处的状态，例如：

```puppet
file { '/etc/hosts':
  owner => 'root',
   group => 'root',
  mode  => '0660',
}
```

这个文件资源指定了`/etc/hosts`文件的所属用户应为 root，所属组应为 root，权限应设置为 0660。每次 Puppet 运行时，它都会检查该文件的设置是否正确，如果不正确则会进行修改。然而，在审计模式下，Puppet 仅检查资源的状态并报告差异。它是通过`audit`元参数来配置的。

使用这个新的元参数，我们可以按如下方式指定资源：

```puppet
file { '/etc/hosts':
   audit => [ owner, group, mode ],
}
```

现在，Puppet 不会再更改每个值（不过如果你愿意，也可以添加并混合使用其他属性来进行更改），而是会生成审计日志消息，这些消息可以在 Puppet 报告中获取（参见第 9 章）：

```
audit change: previously recorded value owner root has been changed to owner daemon
```

这使你能够追踪主机上受管理资源发生的任何变更。你可以对任何资源及其所有属性指定这个`audit`元参数，并追踪用户、组、文件、服务以及 Puppet 可以管理的其他各种资源。



您可以将`all`指定为特殊值，让 Puppet 审计资源的所有属性，而不必列出所有可能的属性，例如：

```
file { '/etc/hosts':
   audit => all,
}
```

您还可以将审计资源与托管资源结合使用，从而能够管理某些配置项并仅跟踪其他项。不过，请务必记住，与许多文件完整性系统不同，此方法不会通过校验和等方式保护审计状态，并且状态存储在客户端上。未来的版本计划对此状态数据进行保护并集中存储。

## 管理 Apache 和网站

当您开始更全面地了解我们的 Puppet 配置时，我们开始管理 Apache、Apache 虚拟主机及其网站。我们首先从模块布局开始：

```
root@pro-puppet4:/etc/puppet/modules# puppet module generate propuppet-apache
Notice: Generating module at /etc/puppet/modules/propuppet-apache
propuppet-apache
propuppet-apache/Modulefile
propuppet-apache/README
propuppet-apache/manifests
propuppet-apache/manifests/init.pp
propuppet-apache/spec
propuppet-apache/spec/spec_helper.rb
propuppet-apache/tests
propuppet-apache/tests/init.pp
root@pro-puppet4:/etc/puppet/modules# mv propuppet-apache apache
```

然后添加一些额外的文件：

```
root@pro-puppet4:/etc/puppet/modules# mkdir apache/files
root@pro-puppet4:/etc/puppet/modules# mkdir apache/templates
root@pro-puppet4:/etc/puppet/modules# touch apache/manifests/install.pp
root@pro-puppet4:/etc/puppet/modules# touch apache/manifests/service.pp
root@pro-puppet4:/etc/puppet/modules# touch apache/manifests/vhost.pp
root@pro-puppet4:/etc/puppet/modules# touch apache/templates/vhost.conf.erb
```

![image](img/sq.jpg) **注意** 我们在本章中介绍了许多模块。我们使用 Puppet 管理的几个服务，尤其是 Apache，已经在 Puppet Forge 上有了优秀的模块。我们向您展示如何使用您希望已经熟悉的服务来创建自己的模块，以便您可以学习模式，然后继续使用 Puppet 管理社区尚未管理的其他组件。如果您想使用 Puppet 管理 Apache 服务器，请不要使用我们在此构建的模块；请使用 Forge 中的`puppetlabs-apache`模块。但是，接下来的页面中有关于 Puppet 语言的重要课程，因此您不应忽视阅读它们。

## `apache::install`类

首先，我们通过`apache::install`类安装 Apache：

```
class apache::install {
  package { [ 'apache2' ]:
    ensure => present,
  }
}
```

此类当前仅在 Ubuntu 主机上安装 Apache；我们可以轻松地按照 SSH 模块的风格添加一个`apache::params`类来支持多个平台。

## `apache::service`类

对于此模块，我们将跳过配置类，因为我们可以直接使用默认的 Apache 配置。让我们直接进入`apache::service`类来管理 Apache 服务本身：

```
class apache::service {
  service { "apache2":
    ensure     => running,
    hasstatus  => true,
    hasrestart => true,
    enable     => true,
    require    => Class['apache::install'],
  }
}
```

此类允许我们管理 Apache，但我们如何配置单个网站呢？为此，我们将使用一种新的语法——*定义*（definition）。

## Apache 定义

定义是资源的集合，类似于类，但与类不同的是，它们可以被指定并在主机上多次评估。它们也接受参数。

![image](img/sq.jpg) **提示** 请记住，类是单例的。它们可以在一个节点上被多次包含，但只会被评估一次。定义因为接受参数，可以被多次声明，并且每次新的声明都会被评估。

我们使用`define`语法创建一个定义，如清单 2-21 所示。

***清单 2-21.*** 第一个定义

```
define apache::vhost(
  $docroot,
  $port,
  $priority,
  $ssl=true,
  $serveraliases = '',
  $template='apache/vhost.conf.erb',
){

include apache

file {"/etc/apache2/sites-enabled/${priority}-${name}":
    content => template($template),
    owner   => 'root',
    group   => 'root',
    mode    => '0640',
    require => Class['apache::install'],
    notify  => Class['apache::service'],
  }
}
```

我们给这个定义指定了一个标题（`apache::vhost`），然后指定了一个潜在变量的列表。变量可以指定为一个列表，也可以指定任何默认值；例如，`$ssl=true`。如果在使用定义时指定了参数，默认值将被覆盖。

在定义内部，我们可以指定额外的资源或类；例如，这里我们包含了`apache`类，以确保在我们评估定义之前，所有必需的 Apache 配置都已执行。这是因为如果没有安装 Apache 并准备好提供内容，创建 Apache 虚拟主机是没有意义的。

除了`apache`类，我们还添加了一个基本的文件资源，用于管理`/etc/apache2/sites-enabled`目录中包含的 Apache 站点文件。每个文件的标题使用`priority`参数构建，而我们的定义的标题则使用`$name`变量指定。

Puppet 只允许系统中存在一个给定类型和名称的资源。如果它在目录中发现两个具有相同类型和名称的资源，它将无法编译目录，整个 Puppet 运行将失败。类是单例的，因此多次包含类不会导致重复定义错误，但定义类型不是单例的，如果在 Puppet 代码中多次使用相同参数调用，将导致重复定义错误。

![image](img/sq.jpg) **提示** `$name`变量包含已声明的定义资源的名称，也称为标题。这是声明定义资源时冒号前的字符串值。`$title`变量通常具有相同的值，也可用。

更糟糕的是——许多新的 Puppet 用户会遇到这个问题——在定义类型内部创建的资源可能与其他资源冲突。这就是为什么我们在清单 2-21 中的文件资源中使用了`$name`变量。除了满足不同虚拟主机在文件系统中存在于不同文件中的隐式需求外，在定义类型内部的资源名称中使用`$name`变量有助于我们避免重复定义错误。当定义类型包含一个`exec`资源时，这个问题尤其棘手。第二次在系统上使用定义类型时，Puppet 目录将因重复定义错误而编译失败。将`$name`变量作为`exec`资源名称的一部分将解决此问题。

此文件资源的`content`属性由模板指定，该特定模板是`$template`参数的值。让我们看一个相当简单的 Apache 虚拟主机 ERB 模板，如清单 2-22 所示。

***清单 2-22***. 虚拟主机模板

```
NameVirtualHost *:<%= @port %>
<VirtualHost *:<%= @port %>>
  ServerName <%= @name %>
<%if @serveraliases.is_a? Array -%>
<% @serveraliases.each do |name| -%><%= "  ServerAlias #{@name}\n" %><% end
-%>
<% elsif @serveraliases != '' -%>
<%= "  ServerAlias #{@serveraliases}" -%>
<% end -%>
  DocumentRoot <%= @docroot %>
  <Directory <%= @docroot %>>
    Options Indexes FollowSymLinks MultiViews
    AllowOverride None
    Order allow,deny
    allow from all
  </Directory>
  ErrorLog /var/log/apache2/<%= @name %>_error.log
  LogLevel warn
  CustomLog /var/log/apache2/<%= @name %>_access.log combined
  ServerSignature On
</VirtualHost>
```



定义中指定的每个参数都会被使用，包括用于命名我们正在创建的虚拟主机的 `$name` 变量。

在我们的 ERB 模板中，你还可以看到一些嵌入式 Ruby 代码：

```
<%if @serveraliases.is_a? Array -%>
<% @serveraliases.each do |name| -%><%= "  ServerAlias #{@name}\n" %><% end
-%>
<% elsif @serveraliases != '' -%>
<%= "  ServerAlias #{@serveraliases}" -%>
<% end -%>
```

这里，我们为 `serveraliases` 参数添加了一些逻辑。如果该参数是一个值数组，那么就将每个值创建为一个新的服务器别名；如果它是一个单一的值，则只创建一个别名。

现在，我们来看看如何使用这个定义，并将我们的定义和模板结合起来：

```
apache::vhost { 'www.example.com':
  port          => '80',
  docroot       => '/var/www/ www.example.com',
  ssl           => false,
  priority      => '10',
  serveraliases => 'home.example.com',
}
```

在这里，我们使用定义的方式与我们声明一个资源非常相似：通过声明 `apache::vhost` 定义，并向其传递一个名称 `www.example.com`（这也是 `$name` 变量的值）。我们还为必需参数指定了值。除非某个参数已指定了默认值，否则你需要为定义的每个参数都指定一个值。否则，Puppet 会返回一个错误。我们也可以覆盖参数，例如通过指定一个不同的模板：

```
template => 'apache/another_vhost_template.erb',
```

因此，在我们当前的示例中，该模板将生成一个类似于清单 2-23 所示的 VirtualHost 定义。

**清单 2-23**.  VirtualHost 配置文件

```
NameVirtualHost *:80
<VirtualHost *:80>
  ServerName www.example.com
  ServerAlias home.example.com
  DocumentRoot /var/www/www.example.com
  <Directory /var/www/www.example.com>
    Options Indexes FollowSymLinks MultiViews
    AllowOverride None
    Order allow,deny
    allow from all
  </Directory>
  ErrorLog /var/log/apache2/www.example.com_error.log
  LogLevel warn
  CustomLog /var/log/apache2/www.example.com_access.log combined
  ServerSignature On
</VirtualHost>
```

我们模块中的最后一个类是 `init.pp` 文件中的 `apache` 类，它包含了我们的 Apache 类：

```
class apache {
  include apache::install
  include apache::service
}
```

你可以看到我们包含了两个类，但没有包含定义 `apache::vhost`。这是因为有一种称为*自动加载*的模块魔法。Puppet 会扫描你的模块，并加载 `manifests` 目录中任何以其中包含的类命名的 `.pp` 文件；例如，`install.pp` 文件包含了 `apache::install` 类，因此会被自动加载。

同样的机制也适用于定义：`vhost.pp` 文件包含了定义 `apache::vhost`，Puppet 会将其自动加载。然而，当我们声明定义时，例如在需要的地方调用 `apache::vhost`，我们不需要执行 `include apache::vhost`，因为调用它本身就意味着包含。

接下来，我们将这些类包含到 `www.example.com` 节点中，并调用 `apache::vhost` 定义来创建 `www.example.com` 网站：

```
node 'www.example.com' {
  include base

apache::vhost { 'www.example.com':
    port                 => '80',
    docroot           => '/var/www/ www.example.com',
    ssl                  => false,
    priority            => '10',
    serveraliases => 'home.example.com',
  }
}
```

请注意，我们不需要在节点定义中包含 `apache` 类，因为定义类型会处理这个问题。现在，我们可以轻松地添加额外的 Web 服务器，并通过再次调用 `apache::vhost` 定义来创建额外的 Apache VirtualHost，例如：

```
apache::vhost { 'another.example.com':
    port     => '80',
    docroot  => '/var/www/another.example.com',
    ssl      => false,
    priority => '10',
}
```

## 使用 Puppet 模块管理 Puppet

在我们的最后一个模块中，我们将向你展示 Puppet 的自我引用，因此你可以用 Puppet 本身来管理 Puppet。为此，我们创建另一个名为 `puppet` 的模块，其结构如下：

```
root@pro-puppet4:/etc/puppet/modules# puppet module generate propuppet-puppet
Notice: Generating module at /etc/puppet/modules/propuppet-puppet
propuppet-puppet
propuppet-puppet/Modulefile
propuppet-puppet/README
propuppet-puppet/manifests
propuppet-puppet/manifests/init.pp
propuppet-puppet/spec
propuppet-puppet/spec/spec_helper.rb
propuppet-puppet/tests
propuppet-puppet/tests/init.pp
root@pro-puppet4:/etc/puppet/modules# mv propuppet-puppet puppet
```

然后添加我们需要的额外文件：

```
root@pro-puppet4:/etc/puppet/modules# mkdir puppet/files/
root@pro-puppet4:/etc/puppet/modules# mkdir puppet/templates/
root@pro-puppet4:/etc/puppet/modules# touch puppet/manifests/install.pp
root@pro-puppet4:/etc/puppet/modules# touch puppet/manifests/config.pp
root@pro-puppet4:/etc/puppet/modules# touch puppet/manifests/params.pp
root@pro-puppet4:/etc/puppet/modules# touch puppet/manifests/service.pp
root@pro-puppet4:/etc/puppet/modules# touch puppet/templates/puppet.conf.erb
```

### `puppet::install` 类

这个类负责安装 Puppet 客户端软件。

```
class puppet::install {
  package { 'puppet' :
    ensure => present,
  }
}
```

我们安装的所有操作系统都将 Puppet 软件包称为 `puppet`，因此这里我们不使用变量。然而，我们的 Puppet 模块确实需要一些变量，所以我们添加一个 `puppet::params` 类。

```
class puppet::params {
  $puppetserver = "puppet.example.com"
}
```

目前，这个类只包含一个 Puppet 服务器变量，该变量指定了我们 Puppet master 的完全限定域名（FQDN）。

现在我们创建 `puppet::config` 类：

```
class puppet::config {

include puppet::params

file { '/etc/puppet/puppet.conf':
    ensure  => present,
    content => template('puppet/puppet.conf.erb'),
    owner   => 'puppet',
    group   => 'puppet',
    require => Class['puppet::install'],
    notify  => Class['puppet::service'],
  }
}
```

这个类包含一个文件资源，用于加载 `puppet.conf.erb` 模板。它还包含了 `puppet::params` 类，以便使用该类中定义的变量。我们再来看看模板的内容：

```
[main]
    user = puppet
    group = puppet
    report = true
    reports = log,store

[master]
    certname = <%= @puppetserver %>

[agent]
    pluginsync = false
    report = true
    server = <%= @puppetserver %>
```

这是一个非常简单的模板，我们可以在其基础上扩展，或者你可以轻松地修改它以添加选项或根据自己的目的进行定制。你会注意到我们包含了 master 和 client 的配置。我们将管理一个 `puppet.conf` 文件，而不是为 master 和 client 分别管理一个独立的文件。这主要是因为这样做很简单，并且不会给我们的模板增加太多额外负担。

然后，我们可以添加 `puppet::service` 类来管理 Puppet 客户端守护进程。

```
class puppet::service {
  service { 'puppet':
    ensure     => running,
    hasstatus  => true,
    hasrestart => true,
    enable     => true,
    require    => Class['puppet::install'],
  }
}
```

然后，我们可以创建一个 `init.pp` 文件，其中包含 `puppet` 类以及我们刚刚创建的子类：

```
class puppet {
  include puppet::install
  include puppet::config
  include puppet::service
}
```

停在这里将创建一个管理所有客户端上 Puppet 的模块。那么，我们所要做的就是在所有客户端节点上包含这个模块，Puppet 就能自我管理了。但我们还要扩展我们的模块，以便也能管理 Puppet master。为此，我们将稍微偏离当前的设计，将所有管理 Puppet master 所需的资源放入一个名为 `puppet::master` 的单一类中：

```
class puppet::master {
```



```puppet
include puppet
include puppet::params

package { 'puppet-server':
  ensure => installed,
}

service { 'puppetmasterd':
  ensure     => running,
  hasstatus  => true,
  hasrestart => true,
  enable     => true,
  require    => File['/etc/puppet/puppet.conf'],
}
```

可以看到，我们的类`puppet::master`包含了类`puppet`和`puppet::params`。这意味着除了我们在此类中定义的新软件包和服务资源外，之前所有的 Puppet 配置也都会被应用。

现在，让我们回到`puppet::params`类，以便讨论 Puppet 中另一个重要的概念：Hiera。Puppet Labs 项目的页面将其描述为“一个简单、可插拔的分层数据库”。它为 Puppet 提供了代码和数据的分离与接口。再看一下`puppet::parameters`类：

```puppet
class puppet::params {
  $puppetserver = "puppet.example.com"
}
```

这里我们有一个变量`$puppetserver`，它将在我们 Puppet 清单的其他地方被用到，以及该变量中的数据，即字符串`"puppet.example.com"`。这个类的目的是将这两个实体结合在一起，并为键值对提供一个平面文件数据存储。

Hiera 就是用来存放这类变量的地方。它通过函数调用的方式呈现给 Puppet。Hiera 的配置和扩展将在第 12 章中介绍，但 YAML 后端是介绍其用法的一个好方法。这是一个用 YAML 编写的 Hiera 数据文件示例：

```yaml
puppetserver = 'puppet.example.com'
```

这允许我们将`puppet::params`类重写为：

```puppet
class puppet::params {
  $puppetserver = hiera('puppetserver')
}
```

在这个例子中，Puppet 会使用`hiera`函数获取字符串值`'puppet.example.com'`，并将其放入变量`$puppetserver`中。在 Puppet 3（而非 Puppet 2.7）中，参数化类中的参数会自动查找。我们可以进一步使用这个特性来重写`puppet::params`类：

```puppet
class puppet::params (
  $puppetserver,
){
}
```

当不带参数调用此函数时，Puppet 3 会尝试在 Hiera 中查找`puppet::params::puppetserver`键并相应地填充它。除非 Hiera 查找失败，否则不会出错。Hiera 有多个后端和一套完整的分层查找系统，这些将在第 12 章中讨论。现在需要理解的重要事情是，Hiera 帮助我们分离配置和数据。它帮助我们创建可互换的、类似库的模块，这些模块可以通过将配置的细节（即数据）放入 Hiera，而将模块的逻辑保留在 Puppet 清单中，来实现任何配置。

现在，我们可以将`puppet`模块添加到我们的节点中，使其看起来像这样：

```puppet
class base {
  include sudo
  include ssh
  include puppet
}

node 'puppet.example.com' {
  include base
  include puppet::master
}

node 'web.example.com' {
  include base
  include apache

  apache::vhost { 'www.example.com':
    port          => '80',
    docroot       => '/var/www/ www.example.com',
    ssl           => false,
    priority      => '10',
    serveraliases => 'home.example.com',
  }
}

node 'db.example.com' {
  include base
  include mysql
}

node 'mail.example.com' {
  include base
  include postfix
}
```

我们已将`puppet`模块添加到了之前创建的`base`类中。这意味着它会被添加到所有包含`base`的节点中。我们还添加了`puppet::master`类，该类为`puppet.example.com`节点添加了配置 Puppet master 所需的额外资源。

## 总结

在本章中，你了解了 Puppet 的许多基本特性和语言元素，包括：

*   如何构建模块，包括管理 SSH、Postfix、MySQL、Apache 和 Puppet 本身的模块示例
*   如何使用选择器、数组和 case 语句等语言结构
*   对文件和模板的更深入理解
*   允许你管理配置的定义，例如 Apache 虚拟主机
*   变量作用域
*   参数化类
*   一个使用 Hiera 的简单示例

你还看到了如何在简单环境中构建基本 Puppet 配置，包括一些用于管理配置的简单模块。此外，Puppet Forge 包含大量现有模块，你可以直接使用或修改以适应你的环境。

在下一章中，我们将研究如何使用 Passenger 和 Unicorn 等工具将 Puppet 扩展到基本的 Webrick 服务器之外，从而管理更多的主机。

## 参考资料

*   Puppet 文档：`http://docs.puppetlabs.com`
*   Puppet Forge：`http://forge.puppetlabs.com`

