# `config.vm.box_url = "http://domain.com/path/to/above.box"`

结束

唯一未被注释的选项是用于构建环境的基础盒子的名称，也就是我们刚刚添加到系统中的 Ubuntu 盒子。可以看到，这里还可以添加一个 URL，用于指定基础盒子的下载来源。特别是当你认为会在团队中使用 Vagrant 时，这是一个让 Vagrant 文件具备可移植性的重要选项。如果其他人在使用该 Vagrant 文件时，其系统中尚未拥有该基础盒子，Vagrant 会自动下载它。

#### Vagrant 盒子

“盒子”是使用 Vagrant 创建虚拟环境的基础镜像。它是一个可移植文件，可供其他人（无论使用哪种 Vagrant 支持的平台）用于启动一个可运行的虚拟环境。

就一开始而言，这些就已经足够了。尽管目前你的虚拟 Ubuntu 盒子只是刚搭好，但你现在就可以通过输入以下命令启动它：

```
> vagrant up
```

这应该会产生类似于代码清单 9-2 所示的输出。

**代码清单 9-2. 启动 Vagrant 后的示例输出**

```
[default] Importing base box 'lucid32'. . .
[default] The guest additions on this VM do not match the
install version of VirtualBox! This may cause things such as
forwarded ports, shared folders, and more tonot work properly.
If any of those things fail on this machine, please update the
guest additions and repackage the box.
Guest Additions Version: 4.1.0
VirtualBox Version: 4.1.10
[default] Matching MAC address for NAT networking. . .
[default] Clearing any previously set forwarded ports. . .
[default] Forwarding ports. . .
[default] -- 22 => 2222 (adapter 1)
[default] Creating shared folders metadata. . .
[default] Clearing any previously set network interfaces. . .
[default] Booting VM. . .
[default] Waiting for VM to boot. This can take a few minutes.
[default] VM booted and ready for use!
[default] Mounting shared folders. . .
[default] -- v-root: /vagrant
```

可以看到，Vagrant 首先导入并检查了基础盒子（请暂时忽略那个警告），设置了端口转发和共享文件夹，然后启动了虚拟机。包含 Vagrant 文件的文件夹会被挂载为虚拟机内的一个共享文件夹，路径为 `/vagrant`。

恭喜你，你已经成功创建了第一个 Vagrant 虚拟环境！现在你可能想登录进去做一些有趣的事情了。正如我们在代码清单 9-2 的日志输出中看到的，Vagrant 创建了一条从客户机（虚拟机，简称 VM）的端口 22 到宿主机（你的机器）端口 2222 的端口转发规则，因此，你可以通过 Vagrant 的默认账户登录（每个 Vagrant 盒子都有一个用户 `vagrant`，密码也是 `vagrant`）。更标准的登录任何 Vagrant 盒子的方式是在命令行中输入：

```
> vagrant ssh
```

然后你就会登录成功。

在默认设置下，除了默认的端口转发，你的盒子对外部是不可见的。然而，要将其用作测试系统，你需要让更多组件能够被你访问。实现这一目标的一种方法是定义你自己的端口转发规则。假设我们想在盒子上设置一个 Web 服务器，并通过宿主机的端口 8001 来访问它。在 Vagrant 文件中，这应该像下面这样配置：

```
Vagrant::Config.run do |config|
config.vm.box = "lucid32"
config.vm.forward_port 80, 8001
end
```

为了使这个配置更改生效，需要重新加载你的 Vagrant 环境：

```
> vagrant reload
```

这将关闭并使用新配置重启该盒子。现在，登录到你的盒子，安装 Apache，然后你就可以在 [`localhost:8001`](http://localhost:8001) 看到 Web 服务器的默认页面了。

```
> vagrant shh
lucid32> sudo apt-get update
lucid32> sudo apt-get install apache2
lucid32> nano /var/www/index.html
```

最后，如果你不再需要这个环境了，你可以将其关闭、挂起或销毁：

```
> vagrant halt|suspend|destroy
```

关闭和挂起操作会保留虚拟机的状态（例如，底层的 VirtualBox 虚拟机不会被移除）。如果你销毁了一个盒子，你做的所有更改都会丢失。

#### 仅主机网络与多虚拟机环境

你可能已经想到，为测试系统上的每个组件设置端口转发并不是很高效，而你的想法是对的。除此之外，我们最初的目标之一是创建类生产环境，以便尽早消除配置错误。说到“类生产环境”，认为所有服务都只运行在一台宿主机上是不现实的。因此，能够用一个 Vagrant 文件管理多个虚拟机也会很方便。幸运的是，Vagrant 通过仅主机网络和多虚拟机环境解决了所有这些问题。

顾名思义，多虚拟机环境允许你用一个 Vagrant 文件管理多个盒子。如果你在 Vagrant 中定义了多个盒子，则需要将盒子的名称添加到 Vagrant 命令中，以便 Vagrant 知道要启动、销毁、`ssh` 登录的是哪个盒子，等等。大多数命令可以不指定名称运行，此时它们将应用于当前 Vagrant 文件中定义的所有盒子。

另一个特性是仅主机网络，它允许你为虚拟机分配静态 IP 地址，这些地址仅能从宿主机访问。只要你不为这些盒子配置单独的子网掩码，它们之间也能相互通信。

代码清单 9-3 展示了这两个特性的一个示例。

**代码清单 9-3. 仅主机网络与多虚拟机环境示例**

```
Vagrant::Config.run do |config|
   config.vm.box = "lucid32"
   config.vm.box_url = "http://files.vagrantup.com/lucid32.box"
   config.vm.define :web do |web|
      web.vm.network :hostonly, "33.33.33.11"
   end
   config.vm.define :db do |db|
      db.vm.network :hostonly, "33.33.33.12"
   end
end
```

运行 `Up` 命令会创建两个虚拟机。你可以使用以下命令登录到它们：

```
> vagrant ssh web|db
```

这两台虚拟机都可以在你的计算机上通过指定的 IP 地址访问到。

### 使用 Puppet 进行配置

既然我们已经涵盖了基础内容，现在终于可以进入核心主题了：将基础设施的设置作为代码来管理。到目前为止，我们只创建了一些轻量级的虚拟机。这很方便，但最终，我们希望创建安装了软件和配置的完整机器。

由于 Vagrant 也提供了一种配置配置管理的机制，我们将用它来介绍下一个工具：Puppet。如前所述，Puppet 是一个基于 Ruby 的配置管理工具。它允许你创建所谓的清单（manifest），其中包含对当前系统的描述。

Vagrant 也允许你使用其他配置工具，比如 Chef，或者使用 Shell 脚本进行配置，但此处我们将重点介绍 Puppet。

让我们回到上面用来检查虚拟机是否正常运行的那个小型 Apache Web 服务器示例，并借助 Puppet 重新构建它。首先，我们需要告诉 Vagrant，它应该使用 Puppet 进行配置，以及在哪里可以找到 Puppet 清单，如代码清单 9-4 所示：

**代码清单 9-4. 在 Vagrant 中配置 Puppet**

```
Vagrant::Config.run do |config|
  config.vm.box = "lucid32"
  config.vm.box_url = "http://files.vagrantup.com/lucid32.box"
  config.vm.network :hostonly, "33.33.33.10"
  config.vm.provision :puppet do |puppet|
  puppet.manifests_path = "manifests"
  puppet.manifest_file = "webserver.pp"
end
```

我们告诉 Vagrant 在 `manifests` 文件夹中查找 Puppet 清单，并使用其中的 `webserver.pp` 文件。在仔细查看此清单的内容之前，让我们先快速了解一下 Puppet 的工作原理。Puppet 使用一种领域特定语言，以资源的形式来描述系统。一个资源几乎可以是任何东西，从普通的文件、软件包、服务，甚至到命令执行。这些资源可以进一步分组为类、模块和节点定义。更多信息，请访问 Puppet 的优秀在线文档。

一个 Puppet 资源看起来像这样：

```
<resource type> { "resource-name":
 attribute_name => attribute_value,
 .  .  .
}
```

它由特定的资源类型（例如 `file`、`group`）、一个名称以及一系列键值对形式的属性组成。牢记这些基础知识后，让我们来看看我们的 Web 服务器清单，如代码清单 9-5 所示：

**代码清单 9-5. 配置 Web 服务器的 Puppet 清单**



