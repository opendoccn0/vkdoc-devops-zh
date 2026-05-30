# 扩展 Facter 和 Puppet

Puppet 最强大的功能之一在于其灵活性和可扩展性。除了现有的事实、资源类型、提供者和函数之外，您还可以快速轻松地添加特定于您环境的自定义代码，以满足特定需求。

在本章的第一部分，我们将探讨如何添加您自己的自定义事实。添加自定义事实对于收集和利用特定于您环境的信息非常有用。实际上，本书中我们大量使用了 Facter 来提供有关主机、应用程序和服务的信息，并且您已经看到了跨多个平台可用的事实数组。但您可能已经注意到，Facter 并非无所不包；关于主机和环境的许多事实并不可用作为 Facter 事实。

在本章的第二部分，我们将探讨如何为 Puppet 添加您自己的自定义类型、提供者和函数，以及如何让 Puppet 分发这些项目，并讨论如何利用它们。自定义是 Puppet 最强大的功能之一，也是其灵活性和可扩展性的核心。除了现有的资源类型、提供者和函数之外，您还可以添加自己的增强功能，这意味着您可以快速轻松地添加特定于您环境的自定义代码，以满足特定需求。

## 编写和分发自定义事实

为 Puppet 创建您自己的自定义事实是一个简单的过程。实际上，它只需要对 Ruby 有基本的了解。幸运的是，Ruby 非常容易上手，并且有许多可用资源可以提供帮助（请参阅本章末尾的“资源”部分，获取一些有用的链接）。

在接下来的部分中，您将看到如何成功扩展 Facter。我们将首先配置 Puppet 以便能够编写自定义事实，然后测试我们的新事实，以确认它们工作正常。

![image](img/sq.jpg)

**注意** 如果学习任何 Ruby 的想法令您望而生畏，那么无需编写 Ruby 代码即可添加事实的快速替代方法是利用 Facter 对环境变量的支持。用户（运行 Facter 的用户，通常是 `root` 用户）设置的任何以 `FACTER_` 为前缀的环境变量都将作为事实添加到 Facter。因此，如果您设置一个值为 `Chicago` 的环境变量 `FACTER_datacenter`，它将成为一个名为 `datacenter` 的事实，其值为 `Chicago`。

### 为自定义事实配置 Puppet

分发自定义事实的最佳方式是将其包含在模块中，使用一个名为*模块中的插件*的 Puppet 概念。此概念允许您将自定义代码放置在现有或新的 Puppet 模块中，然后在您的 Puppet 环境中使用该模块。然后，自定义事实、自定义类型、提供者和函数将被分发到包含特定模块的任何主机。

分发事实的模块与其他模块并无不同，并且有两种常见的方法来执行此任务。有些人将与特定功能相关的事实放在用于配置该功能的模块中。例如，包含一些 Bind 数据的事实可能会与您用来配置 Bind 的模块一起分发。这将特定于某个功能的事实聚集在一起，并允许更大的可移植性。其他站点将所有自定义事实（和其他项目）放在一个单一的中央模块中，例如一个名为 `facts` 或 `plugins` 的模块。这可以将事实集中在一个位置，便于管理和维护。

每种方法各有利弊，您应选择适合您组织及其工作流程的方法。我们更喜欢前一种方法，因为它将自定义事实和其他项目限制在需要它们的客户端上，而不是所有主机上。对于某些环境，这可能是一种更简洁的方法，我们将在本节演示管理自定义事实时使用它。

那么，事实在我们的模块中应该放在哪里呢？让我们创建一个名为 `bind` 的简单模块作为示例：

```
bind/
bind/manifests
bind/manifests/init.pp
bind/files
bind/templates
bind/lib/facter
```

这里我们创建了标准的模块目录结构，但添加了另一个目录 `lib`。`lib` 目录包含我们想要添加到 Puppet 的任何*插件*或附加的事实、类型或函数。我们将重点添加事实；它们存储在 `lib/facter` 目录中。

除了向将要分发事实的模块添加 `lib/facter` 目录外，您还需要在您的 Puppet 配置中启用*模块中的插件*。为此，请在 Puppet 主服务器的 `puppet.conf` 配置文件的 `[main]` 部分中启用 `pluginsync` 选项，如下一行所示：

```
[main]
pluginsync = true
```

当设置为 `true` 时，`pluginsync` 设置将开启模块中的插件功能。现在，当客户端连接到主服务器时，每个客户端将检查其模块以获取事实和其他自定义项目。Puppet 将获取这些事实和其他自定义项目，并将其同步到相关的客户端，以便它们可以在这些客户端上使用。

### 编写自定义事实

现在您已配置 Puppet 来交付自定义事实，是时候创建一些新事实了！每个事实都是一段 Ruby 代码片段，包装在 Facter 方法中，以将 Ruby 代码的结果添加为一个事实。让我们看看清单 10-1 中的一个简单示例。

**清单 10-1**。我们的第一个自定义事实

```
Facter.add("home") do
        setcode do
             ENV['HOME']
        end
end
```

在此示例中，我们的自定义事实将 `HOME` 环境变量的值作为一个名为 `home` 的事实返回，该事实随后可以在我们的清单中作为变量 `$::home` 使用。

`Facter.add` 方法允许我们指定新事实的名称。

我们随后使用 `setcode` 块来指定新事实的内容，在此例中，我们利用 Ruby 内置的 `ENV` 变量来访问一个环境变量。`Facter` 会根据此块内代码的执行结果来设置新事实的值。

在清单 10-2 中，你可以看到一个自定义事实，它通过读取文件来返回事实的值。

**清单 10-2**。 另一个自定义事实

```
Facter.add("tzname") do
     confine :osfamily => :debian
     setcode do
          File.readlines("/etc/timezone").to_a.last
     end
end
```

在这里，我们返回了 Debian 主机的时区。我们还做了两件有趣的事情。首先，我们指定了一个 `confine` 语句。如果某个特定条件不满足，该语句将限制此事实的执行。这种限制通常通过利用其他事实的值来实现。在此例中，我们指定了 `osfamily` 事实的值必须为 Debian，此事实才会被执行。请注意，与 Puppet 语言不同——在 Puppet 语言中，我们在清单中使用 `$osfamily`、在模板中使用 `@osfamily` 来引用 `osfamily` ——而在自定义事实中，我们需要使用 Ruby 符号，即在值前面添加一个冒号。我们也可以使用其他事实的值，例如：

```
confine :kernel => :linux
```

如上所示，`confine` 语句通常用于将特定事实的使用限制在具有基于 Linux 内核的节点上。

其次，我们使用了 File 的 `readlines` 方法来读取 `/etc/timezone` 文件的内容。这些内容将作为事实 `timezone` 返回，进而可以作为变量 `$::tzname` 使用。

```
tzname => Australia/Melbourne
```

我们已经了解了如何限制事实的执行，但我们也可以使用其他事实值来影响事实的判定，例如：

```
Facter.add("tzname") do
     setcode do
       if Facter.value(:osfamily) =='Debian'
          File.readlines("/etc/timezone").to_a.last
       else
          tz = Time.new.zone
       end
     end
end
```

在这里，如果 `osfamily` 是 Debian，它将通过返回 `/etc/timezone` 文件中的值来返回时区值。否则，该事实将使用 Ruby 内置的时间处理功能来返回时区。

你也可以使用 `case` 语句来选择不同的事实值，例如在清单 10-3 所示的 `operatingsystemrelease` 事实中使用的那样。

**清单 10-3**。 使用 `case` 语句选择事实值

```
Facter.add(:operatingsystemrelease) do
    confine :operatingsystem => %w{CentOS Fedora oel ovs RedHat MeeGo}
    setcode do
        case Facter.value(:operatingsystem)
        when "CentOS", "RedHat"
            releasefile = "/etc/redhat-release"
        when "Fedora"
            releasefile = "/etc/fedora-release"
        when "MeeGo"
            releasefile = "/etc/meego-release"
        when "OEL", "oel"
            releasefile = "/etc/enterprise-release"
        when "OVS", "ovs"
            releasefile = "/etc/ovs-release"
        end
        File::open(releasefile, "r") do |f|
            line = f.readline.chomp
            if line =∼ /\(Rawhide\)$/
                "Rawhide"
            elsif line =∼ /release (\d[\d.]*)/
                $1
            end
        end
    end
end
```

你可以将其他事实值用于任何你喜欢的目的，而不仅仅是确定如何检索一个事实。有些事实在无法找到确定正确值的方法时，会返回另一个事实的值。例如，如果 `Facter` 无法确定其运行所在的操作系统，`operatingsystem` 事实会返回当前内核 `Facter.value(:kernel)` 作为 `operatingsystem` 的值。

你可以创建更复杂的事实，甚至在你的 Ruby 代码片段中返回多个事实，如清单 10-4 所示。

### 清单 10-4。 一个更复杂的事实

```
      netname = nil
       netaddr = nil
       test = {}
       File.open("/etc/networks").each do |line|
            netname = $1 and netaddr = $2 if line  =∼ /^(\w+.?\w+)\s+([0-9]+\.[0-9]+\.[0-9]+\.[0-9]+)/
            if netname != nil && netaddr != nil
                 test["network_" + netname] = netaddr
                 netname = nil
                 netaddr = nil
                 end
       end
          test.each{|name,fact|
                 Facter.add(name) do
                     setcode do
                        fact
                     end
                 end
       }
```

这个事实创建了一系列事实，每个事实都取自从 `/etc/networks` 文件收集的信息。该文件将网络名称与网络关联起来。我们的代码片段解析了这个文件，并添加了一系列事实，每个事实对应文件中的一个网络。所以，如果我们的文件内容如下：

```
default    0.0.0.0
loopback    127.0.0.0
link-local    169.254.0.0
```

那么将返回三个事实：

```
network_default => 0.0.0.0
network_loopback => 127.0.0.0
network_link-local => 169.254.0.0
```

你可以对命令、文件或其他各种来源采用类似的方法。

## 测试事实

测试你的事实有一个简单流程：先将它们导入 `Facter`，并在用于 Puppet 之前使用它进行测试。为此，你需要搭建一个测试环境。创建一个目录结构来存放我们的测试事实——我们将其命名为 `lib/ruby/facter`。将这个结构置于 `root` 用户的家目录下。然后创建一个环境变量 `$RUBYLIB`，该变量引用此目录，并使 `Facter` 能够找到我们的测试事实：

```
# mkdir -p ∼/lib/ruby/facter
# export RUBYLIB=∼/lib/ruby
```

接下来，将你的事实代码片段复制到这个新目录中：

```
# cp /var/puppet/facts/home.rb $RUBYLIB/facter
```

之后，你可以使用刚创建的事实的名称调用 `Facter`。如果出现所需的输出，说明你的事实运行正确。在下面几行中，我们测试了 `home` 事实，并发现它返回了正确的值：

```
# facter home
/root
```

如果你的事实运行不正确，将会生成一条可供调试的错误信息。你可以使用 `Rspec` 框架构建自动化测试。有关示例，请参阅 `Facter` 中的 `spec` 文件夹 (`https://github.com/puppetlabs/facter/tree/master/spec`)。

## 外部事实

从 `Facter` 1.7.3 开始，你现在可以编写外部事实，它们有两种形式：可执行文件或结构化文件。

可执行事实允许你运行脚本或可执行程序来创建新事实。你需要将它们放入以下目录。

```
/etc/facter/facts.d/   # Puppet 开源版
/etc/puppetlabs/facter/facts.d/ # Puppet 企业版
```

脚本必须是可执行的，并以 `key=value` 格式输出到 `stdout`。以下是一个使用 `echo` 的简单 bash 脚本，但你也可以创建更复杂的脚本，只要它们返回键/值对即可。

```
$ cat /etc/facter/facts.d/test.sh
#!/bin/bash
echo "food=pizza"
echo "drink=tea"
echo "starship=true"
 
$ facter food drink starship
drink => tea
food => pizza
starship => true
```

结构化事实是直接来自 YAML、JSON 或 txt 文件的事实。将后缀为 `.yaml`、`.json` 或 `.txt` 的文件添加到 `facts.d` 目录，它们就会作为 Puppet 事实被添加。

```
$ cat /etc/facter/facts.d/test.yaml
---
icecream: chocolate
pie: cherry
cake: carrot
 
$ facter icecream pie cake
cake => carrot
icecream => chocolate
pie => cherry
```

事实只是触及了 Puppet 可扩展性的表面。正如你将在下一节中看到的，对类型、提供者和函数的扩展将增加更多的功能。

## 开发自定义类型、提供程序和函数

在开发自定义类型、提供程序和函数时，务必牢记 Puppet 和 Facter 是由 Puppet Labs 以及广大社区贡献者共同开发的开源工具。共享自定义事实和资源类型能惠及社区中的所有人，同时也意味着你可以从社区获得针对你工作的反馈。扩展 Puppet 或 Facter 也是回馈社区的绝佳方式。你可以通过将自定义代码作为模块上传到 Puppet Forge（`http://forge.puppetlabs.com`）来进行共享。

最后，切勿低估前人已开发的代码的实用性，这些代码你可以根据自身环境进行使用和调整。通过 Google 以及 GitHub 等资源平台，探索现有的 Puppet 模块、插件、事实以及其他代码。正如所有系统管理员所知，我们明白模仿是最真诚的赞美。

以下章节将演示如何配置 Puppet 以分发你自己的自定义代码。你还将看到如何编写各种自定义类型和提供程序，以及最后如何编写你自己的 Puppet 函数。

### 为类型、提供程序和函数配置 Puppet

分发自定义类型、提供程序和函数的最佳方式是将它们包含在模块中，即使用模块中的插件，这与本章前面介绍的分发自定义事实的概念相同。与自定义事实一样，你将自定义代码放入 Puppet 模块中，并在配置中使用该模块。Puppet 将负责将你的代码分发给你的 Puppet master 和 agent。

与自定义事实一样，你可以采取两种方法之一来管理自定义代码：将其放置在特定功能的模块中，或将其集中到一个单一的模块中。我们将演示在一个单一的、特定功能的模块中添加自定义代码。

那么，在我们的模块中，自定义代码应该放在哪里呢？我们创建一个名为 `apache` 的简单模块作为示例：

```
apache/
apache/manifests
apache/manifests/init.pp
apache/files
apache/templates
apache/lib/facter
apache/lib/puppet/type
apache/lib/puppet/provider
apache/lib/puppet/parser/functions
```

这里我们创建了标准的模块目录结构，但额外添加了一个 `lib` 目录。我们在本章前面将自定义事实放入其 Facter 子目录时已经见过 `lib` 目录。`lib` 目录还包含其他插件，例如类型、提供程序和函数，这些正是我们想要添加到 Puppet 中的内容。`lib/puppet/type` 和 `lib/puppet/provider` 目录分别存放自定义类型和提供程序。最后一个目录 `lib/puppet/parser/functions` 存放自定义函数。

正如我们为自定义事实配置 Puppet 时所做的那样，你需要在 Puppet 配置中启用模块中的插件功能。为此，请在 Puppet master 的 `puppet.conf` 配置文件的 `[main]` 部分启用 `pluginsync` 选项，如下所示：

```
[main]
pluginsync = true
```

当 `pluginsync` 设置设为 `true` 时，即可开启模块中的插件功能。现在，当 agent 连接到 master 时，每个 agent 都会检查其模块中的自定义代码。Puppet 会获取这些自定义代码并将其同步到相关的 agent 上。然后这些代码就可以在这些 agent 上使用了。唯一的例外是自定义函数。函数在 Puppet master 上运行，而不是在 Puppet agent 上，因此它们不会被同步到 agent。仅当 Puppet agent 在 Puppet master 上运行时（即当你使用 Puppet 管理 Puppet 时），它们才会被同步。

### 编写 Puppet 类型和提供程序

Puppet 类型用于管理单个配置项。Puppet 有软件包类型、服务类型、用户类型以及所有其他可用类型。每种类型都有一个或多个提供程序。

每个提供程序处理在不同平台或工具上对该配置的管理：例如，软件包类型具有 `aptitude`、`yum`、`RPM` 和 `DMG` 提供程序（以及其他 22 个提供程序）。

我们将向你展示一个简单示例，说明如何创建一个额外的类型和提供程序，该类型用于管理版本控制系统（VCS），我们将其命名为 `repo`。在本例中，我们将创建该类型以及两个提供程序，一个用于 Git，另一个用于 Subversion。我们的类型将允许你创建、管理和删除 VCS 仓库。

一个 Puppet 类型包含我们所描述的配置项的特征；例如，VCS 管理类型具有以下特征：

- 被管理的仓库名称

- 仓库的来源

相应地，Puppet 提供程序指定了管理配置项状态所需的操作。显然，每个提供程序都有一组相似的操作，告诉它如何：

- 创建资源

- 删除资源

- 检查资源的存在性或状态

- 修改资源的内容

#### 创建我们的类型

让我们从创建类型开始。首先，我们创建一个名为 `custom` 的模块来存储它：

```
custom/
custom/manifests/init.pp
custom/lib/puppet/type
custom/lib/puppet/provider
```

在 `lib/puppet/type` 目录中，我们创建一个名为 `repo.rb` 的文件来存储我们的类型定义：

```
custom/lib/puppet/type/repo.rb
```

你可以看到该文件位于清单 10-5。

***[清单 10-5]（#9781430260400_Ch10.xhtml#_list5）***。`repo` 类型

```ruby
Puppet::Type.newtype(:repo) do
    @doc = "Manage repos"
    ensurable

    newparam(:source) do
        desc "The repo source"

        validate do |value|
            if value =∼ /^git/
                resource[:provider] = :git
            else
                resource[:provider] = :svn
            end
        end
        
        isnamevar
    end

    newparam(:path) do
        desc "Destination path"
        
        validate do |value|
            path = Pathname.new(value)
            unless path.absolute?
               raise ArgumentError, "Path must be absolute: #{path}"
            end
        end
    end
end
```

在此示例中，我们以 `Puppet::Type.newtype` 块开始我们的类型，并指定要创建的类型的名称 `repo`。你还可以看到一个 `@doc` 字符串，这是我们指定新类型文档的地方。我们建议你提供清晰的文档，包括如何使用该类型的示例；一个好的示例可以在 `https://github.com/puppetlabs/puppet/blob/master/lib/puppet/type/cron.rb` 上查看 `cron` 类型提供的文档。

下一个语句 `ensurable` 是一个有用的快捷方式，它告诉 Puppet 为此类型创建一个 `ensure` 属性。`ensure` 属性决定了配置项的状态，例如：

```puppet
service { 'sshd':
    ensure => present,
}
```

`ensurable` 语句告诉 Puppet 在我们的提供程序中期望三个方法：`create`、`destroy` 和 `exists?`（你将在清单 10-6 中看到相关代码）。这些方法分别是：

- 创建资源的命令

- 删除资源的命令

- 检查资源是否存在的命令

我们所需要的只是指定这些方法及其内容，Puppet 会围绕它们创建支持性的基础设施。类型有两种值——属性和参数。属性“做事情”。它们告诉我们提供程序如何工作。我们只定义了一个属性 `ensure`，通过使用 `ensurable` 语句。Puppet 期望属性通常会在提供程序中有对应的方法；我们将在本章后面看到这些方法。参数是变量，包含与配置类型所管理的资源相关的信息，而不是“做事情”。

接下来，我们定义了一个名为 `source` 的参数：

```ruby
newparam(:source) do
  desc "The repo source"

  validate do |value|
    if value =~ /^git/
      resource[:provider] = :git
    else
      resource[:provider] = :svn
    end
  end
  isnamevar
end
```

`source` 参数将告诉 `repo` 类型去哪里检索、克隆或签出我们的源代码仓库。

在 `source` 参数中，我们还使用了一个名为 `validate` 的钩子。它通常用于检查参数值的合理性；在这里，我们用它来猜测要使用哪个提供程序（`provider`）。

![image](img/sq.jpg)

**注意**：除了 `validate` 钩子，Puppet 还有 `munge` 钩子，你可以用它来调整参数值，而不是在传递给提供程序之前进行验证。

我们的 `validate` 代码指定：如果 `source` 参数以 `git` 开头，Puppet 应使用 Git 提供程序；否则，默认使用 Subversion 提供程序。这是一种相当粗略的默认设置，你可以通过在资源中定义 `provider` 属性来覆盖它，如下所示：

```ruby
repo { 'puppet':
  ensure   => present,
  source   => 'git://github.com/puppetlabs/puppet.git',
  path     => '/home/puppet',
  provider => git,
}
```

我们还使用了另一个 Puppet 自动魔法方法`isnamevar`，使该参数成为此类型的“名称”变量，从而将其值用作资源的名称。

最后，我们定义了另一个参数`path`：

```ruby
newparam(:path) do
  desc "Destination path"

  validate do |value|
    unless value =~ /^\/[a-z0-9]+/
      raise ArgumentError, "%s is not a valid file path" % value
    end
  end
end
```

这是一个参数值，指定了`repo`类型应该将克隆/签出的仓库放在哪里。在这个参数中，我们再次使用了`validate`钩子来创建一个检查值合理性的块。在这个例子中，我们只是非常粗略地检查目标路径看起来是否是一个有效的、完整限定的文件路径。我们也可以对`source`参数使用此验证，以确认提供了有效的源 URL/位置。

### 创建 Subversion 提供程序

接下来，我们需要为我们的类型创建一个 Subversion 提供程序。我们创建该提供程序并将其放在以下位置：

```
custom/lib/puppet/provider/repo/svn.rb
```

你可以在清单 10-6 中看到 Subversion 提供程序。

***清单 10-6***。Subversion 提供程序

```ruby
require 'fileutils'

Puppet::Type.type(:repo).provide(:svn) do
  desc "Provides Subversion support for the repo type"

  commands :svncmd => "svn"
  commands :svnadmin => "svnadmin"

  def create
    svncmd "checkout", resource[:name], resource[:path]
  end

  def destroy
    FileUtils.rm_rf resource[:path]
  end

  def exists?
    File.directory? resource[:path]
  end
end
```

在提供程序代码中，我们首先引入了`fileutils`库，我们将使用其中的一些方法。接下来，我们定义了提供程序块本身：

```ruby
Puppet::Type.type(:repo).provide(:svn) do
```

我们指定提供程序名称为`svn`，并且它是名为`repo`的类型的提供程序。

然后，我们使用了`desc`方法，允许我们为提供程序添加一些文档。

接下来，我们定义了这个提供程序将要使用的命令，即`svn`和`svnadmin`二进制文件，以操作我们资源的配置：

```ruby
commands :svncmd => "svn"
commands :svnadmin => "svnadmin"
```

Puppet 使用这些命令来确定该提供程序是否适用于某个代理。如果 Puppet 在本地路径中找不到这些命令，它将禁用该提供程序。任何使用此提供程序的资源都将失败，Puppet 会报告错误。

接着，我们定义了三个方法：`create`、`destroy`和`exists?`，它们是`ensurable`语句期望在提供程序中找到的方法。

`create`方法确保我们的资源被创建。它使用`svn`命令签出由`resource[:name]`指定的仓库。这引用了类型中`name`参数的值。在我们的例子中，类型中的`source`参数同时也是类型的名称变量，因此我们也可以指定`resource[:source]`。我们还使用`resource[:path]`哈希指定了签出的目标路径。

`delete`方法确保资源的删除。在本例中，它删除由`resource[:path]`参数指定的目录和文件。

最后，`exists?`方法检查资源是否存在。它的操作非常简单，并且与资源中`ensure`属性的值紧密相关：

*   如果`exists?`为`false`且`ensure`设置为`present`，则将调用`create`方法。

*   如果`exists?`为`true`且`ensure`设置为`absent`，则将调用`destroy`方法。

在我们的方法中，`exists?`通过检查`resource[:path]`参数指定的位置是否已经存在一个目录来工作。

我们还可以在这里添加另一个提供程序，用于 Git：

```
custom/lib/puppet/provider/repo/git.rb
```

我们可以在清单 10-7 中看到这个提供程序。

***清单 10-7***。Git 提供程序

```ruby
require 'fileutils'
Puppet::Type.type(:repo).provide(:git) do

  desc "Provides Git support for the repo provider"

  commands :gitcmd => "git"

  def create
    gitcmd "clone", resource[:name], resource[:path]
  end

  def destroy
    FileUtils.rm_rf resource[:path]
  end

  def exists?
    File.directory? resource[:path]
  end
end
```

你可以看到这个提供程序与清单 10-3 中的 Subversion 提供程序几乎相同。我们使用了`git`命令及其`clone`函数，而不是 Subversion 的对应命令，但你可以看到`destroy`和`exists?`方法是相同的。

### 使用你的新类型

一旦你配置好了类型和提供程序，就可以运行 Puppet 并将它们分发到你希望使用`repo`类型的代理上，并创建使用该类型的资源，如下例所示：

```ruby
repo { 'wordpress':
  ensure   => present,
  source   => 'http://core.svn.wordpress.org/trunk/',
  path     => '/var/www/wp',
  provider => svn,
}
```

![image](img/sq.jpg)

**注意**：你可以在`https://github.com/puppetlabs/puppetlabs-vcsrepo`找到更复杂的`repo`类型版本，带有额外的提供程序。

### 编写解析的文件类型和提供程序

你刚刚看到了一个非常简单的类型和提供程序，它们使用命令来创建、删除和检查资源的状态。除了这些类型的提供程序之外，Puppet 还附带了一个帮助程序，允许你解析和编辑简单的配置文件。这个帮助程序叫做`ParsedFile`。

不幸的是，你只能使用`ParsedFile`管理简单的文件，通常是像`/etc/hosts`文件这样包含单行配置的文件，或者我们将要研究的这个例子。这是一个管理`/etc/shells`文件的类型，而不是管理多行配置文件。

要使用`ParsedFile`类型和提供程序，我们需要包含其功能。让我们从`/etc/shells`管理类型开始，我们将其命名为`shells`。该文件将位于：

```
custom/lib/puppet/type/shells.rb
```

#### Shells 类型

让我们从清单 10-8 中的类型开始。

***清单 10-8***。`shells`类型

```ruby
Puppet::Type.newtype(:shells) do
  @doc = "Manage the contents of /etc/shells
  shells { "/bin/newshell":
              ensure => present,
  }"
  ensurable
  newparam(:shell) do
    desc "The shell to manage"
    isnamevar
  end
  newproperty(:target) do
    desc "Location of the shells file"
    defaultto {
      if @resource.class.
```

（文本在此处截断）