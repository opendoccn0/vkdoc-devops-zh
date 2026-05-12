# 更新过时的包列表

`exec { "refresh-packages":
  command => "/usr/bin/apt-get update",
  before => Package["apache2"],
}`

`package { "apache2":
  ensure => installed,
}`

`service { "apache2":
  ensure => running,
  require => Package["apache2"],
}`

`file { "/var/www/index.html":
  ensure => file,
  content => "<html><body><h1>Vagrant and Puppet rocks!</h1></body></html>",
  require => Service["apache2"],
}`

第一个资源声明了一个名为`puppet`的组应该存在于目标系统上。如果不是这种情况，`Puppet`将继续创建该组。`ensure`参数可以在许多`Puppet`资源中找到，用于指定资源的期望状态。下一个资源是一个命令执行，用于刷新 Ubuntu 包仓库列表。接下来的两个资源告诉`Puppet`，操作系统的底层包管理器应该安装`apache2`包（如果尚未安装），并且相关服务应该正在运行。最后，最后一个资源修改了默认 Apache 索引页的内容。

你可能注意到某些资源具有`before`和`require`等参数，这些是所谓的元参数。它们指示`Puppet`中资源之间的依赖关系，因为`Puppet`本身对其资源没有保证的执行顺序。包和服务之间的依赖关系是典型的，因为显然在`Puppet`可以检查相关服务是否正在运行之前，需要先安装包。

如果你现在启动这个虚拟机，与运行没有配置的`Vagrant`相比，你会看到更多的输出，并且在所有操作完成后，你可以访问`http://33.33.33.10`并查看修改后的索引页。

#### 使用 Vagrant 进行持续集成

阅读以上内容时，你可能已经想到将这些工具集成到你的持续集成设置中，以便动态创建测试环境。如果你使用流行的 Jenkins CI 服务器，已经有由 Tyler Croy 编写的插件。它为 Jenkins 添加了新的构建步骤，以便在构建作业期间运行和配置 Vagrant 盒子。只需使用 Jenkins 插件管理页面安装该插件，然后创建一个新作业并按图 9-2 所示进行配置。

![9781430245698_Fig09-01.jpg](img/9781430245698_Fig09-02.jpg)

**图 9-2**：*将 Vagrant 配置为 Jenkins 构建作业*

你可以看到我们勾选了告诉 Jenkins 在作业期间运行`Vagrant`的框，并告诉它在哪里找到`Vagrantfile`。然后，在构建本身中，执行了`Vagrant`的配置步骤（这里不是在启动盒子时执行），最后，我们使用`cURL`（一个用于传输数据的命令行工具，参见`http://curl.haxx.se`）检查 Web 服务器是否正在运行并提供我们的演示索引页。

如果你运行此作业并转到 Jenkins 中的控制台输出，你可以看到以上所有步骤的执行，如图 9-3 所示。

![9781430245698_Fig09-02.jpg](img/9781430245698_Fig09-03.jpg)

**图 9-3**：*Jenkins 构建作业输出*

在现实场景中，你可能会在此构建中混合几个项目：一个包含你的基础设施规范和`Vagrantfile`的项目，一个你想测试的应用程序，另一个可能包含某种部署自动化（例如，使用`Maven`和`cargo-plug-in`）的项目，以及最后某种针对虚拟环境执行的验收或集成测试项目。

通过这种设置，可以及早发现所有环境配置的差异，并在它们以后引发问题之前消除它们。

在撰写本文时，用于 Jenkins 的 Vagrant 插件仍处于早期开发阶段。在测试中，仅主机网络在其开发的早期阶段不能可靠工作，但该插件仍然可以非常有助于为开发人员和系统管理员提供更快的反馈。此外，由于它是开源的，如果你发现任何错误，只需前往 GitHub 并开始贡献。

#### 补充工具

关于 Vagrant 还有什么要说的？到目前为止，我们只使用了 Vagrant 网站上提供的 Ubuntu 基础盒子，但你可能想使用其他操作系统来设置自己的环境。有关于如何使用 VirtualBox 构建自己的盒子并将其打包以供以后重用的文档，这些文档位于 Vagrant 主页上。另一个选择是查看`http://vagrantbox.es`，这是一个列出由 Vagrant 社区成员构建并发布供下载的盒子（即不同操作系统的模板）的网站。

第三个选择是使用开源工具 Veewee，它使构建 Vagrant 的新基础盒子更加容易。从 1.0 版本开始，Vagrant 也提供了对编写插件的支持，并且其后续发展尚待观察。请查看 Vagrant 页面以获取更多信息（参见`http://vagrantup.com/`）。还有指向互联网中继聊天频道和 Google 小组的链接，在那里你会找到愿意提供帮助的志同道合的人。

你可以使用简单的文本编辑器编辑 Puppet 清单和模块，但为了获得自动完成和其他不错的功能，你可能更喜欢使用基于 Eclipse 构建的 Geppetto。你可以使用`puppet-lint`检查 Puppet 清单是否符合风格指南。另一个有用的工具是`guard-puppet`，它有助于自动重新应用 Puppet 配置。

像`Cucumber-Puppet`和`puppet-rspec`这样的工具有助于测试你的清单。它们让你为你的清单编写 Cucumber 和 RSpec 测试，以确保所有清单都符合你的清单策略。使用`puppet-rspec`，测试遵循以下结构：

```ruby
require 'spec_helper'
describe '<name of the thing being tested>' do
  # Your tests go in here
end
```

所有这些精巧的工具都有助于将测试驱动开发（TDD）实践应用于 Puppet 清单，并将 Puppet 清单添加到你的持续集成和持续交付系统中。

### 使用 Puppet 进行配置

我们看到了使用 Puppet 与 Vagrant 一起管理虚拟环境的好处。这对于开发团队已经非常有用，也可以用于根据需要搭建和拆除 QA 环境。但 Puppet 的功能远不止于此，它的实际作用是管理每种类型的环境，无论是开发环境还是生产环境。让我们看看如何设置一个 Puppet 服务器，该服务器将所有被管理节点的配置存储在一个中心位置，并根据需要分发它们。

#### 设置 Puppet 主服务器

首先，我们需要在本地系统上安装 Puppet，这将是我们的 Puppet 主服务器。这是以服务器模式运行 Puppet 并监听 Puppet 代理从那里拉取配置的主机。在 Ubuntu 中，安装非常简单：

```bash
> sudo apt-get install puppet
```

这将在你的本地机器上安装 Puppet，并将配置文件放入`/etc/puppet`。为了简化示例，我们启用新 Puppet 客户端的自动签名，以避免在 Puppet 主服务器和客户端之间签名和交换证书。在生产环境中，你不应该这样做。要启用自动签名，将文件`autosign.conf`放入`/etc/puppet`，内容如下：

```
*.example.com
```



这将自动签署所有来自具有匹配主机名（例如 `web01.example.com`）的客户端的证书请求，并省去在主服务器和客户端能够互相通信之前进行证书交换的额外步骤。现在，重启 Puppet 主服务器以使我们的更改生效：

```
> sudo /etc/init.d/puppetmaster restart
```

#### 设置 Puppet 客户端

现在，我们准备设置一个充当 Puppet 客户端的主机。我们再次使用 Vagrant 来设置一个主机。只需创建一个新的 Vagrant 文件，内容如清单 9-6 所示：

***清单 9-6.**  配置 Puppet 客户端*

```
Vagrant::Config.run do |config|
  config.vm.box = "lucid32"
  config.vm.box_url = "http://files.vagrantup.com/lucid32.box"
  config.vm.network :hostonly, "33.33.33.33"
  config.vm.host_name = "node01.example.com"
end
```

启动这个虚拟机并通过 `ssh` 登录。为了最终使其能够连接到 Puppet 主服务器，我们必须在虚拟机的 `/etc/hosts` 中添加一条包含 Puppet 主服务器 IP 地址和主机名的条目。此外，我们需要在系统中添加一个 `puppet` 组，这在 `lucid32` 虚拟机中是缺失的。现在，你的虚拟主机就可以运行 Puppet 代理了。通常情况下，代理会守护化并在后台定期运行，向主服务器请求最新的配置。为了说明幕后发生的事情，我们将在此手动执行操作。

```
> puppet agent --test --server <puppetmaster hostname>
```

这应该会产生类似于清单 9-7 的输出：

***清单 9-7.**  测试 Puppet 代理的输出*

```
info: Creating a new SSL key for node01.example.com
warning: peer certificate won't be verified in this SSL session
info: Caching certificate for ca
warning: peer certificate won't be verified in this SSL session
info: Creating a new SSL certificate request for
node01.example.com
info: Certificate Request fingerprint (md5):
1F:7D:07:3E:FC:0E:8F:67:18:A6:DC:8D:DE:E7:4A:2E
warning: peer certificate won't be verified in this SSL session
info: Caching certificate for node01.example.com
info: Caching certificate_revocation_list for ca
err: Could not retrieve catalog from remote server: Error 400 on
SERVER: Could not find default node or by name with
'node01.example.com, node01.example, node01' on node
node01.example.com
warning: Not using cache on failed catalog
err: Could not retrieve catalog; skipping run
```

你可以看到代理和主服务器交换证书，并且主服务器尝试为请求节点查找目录。由于我们尚未配置任何内容，代理没有收到任何信息并中止了运行。如果代理是守护化并在后台运行，它会在配置的时间间隔内轮询主服务器，询问是否有新的或更改过的目录可用。如果有，目录将在客户端上执行。

现在，让我们编写一个简单的节点定义。在你的本地机器上，转到 `/etc/puppet/manifests` 并为节点创建一个文件夹。然后编辑文件 `/etc/puppet/manifests/site.pp` 并添加以下行：

```
import 'nodes/*'
```

这会告诉 Puppet 导入 `nodes` 文件夹中的所有文件，我们将在此处放置节点定义。创建一个文件 `nodes/node01.pp`，内容如清单 9-8 所示：

***清单 9-8.**  使用 Puppet 创建节点*

```
node 'node01.example.com' {
  file { "/tmp/test.txt":
    ensure => file,
    content => "It works!",
  }
}
```

如果在代理主机上重新运行 Puppet，你会看到 Puppet 主服务器向客户端交付一个目录，并在客户端上执行。在这个简单例子中，执行后我们将看到文件 `test.txt`。

在了解了 Vagrant 和 Puppet 的功能与优势之后，我们现在准备探索一个实际项目——Jenkins CI 构建服务器——是如何在 DevOps 方法中运行这些工具的。

#### 用例：使用 Puppet 的开源基础设施



