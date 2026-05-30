# puppet agent --test

info: Caching catalog for monitor1

info: Applying configuration version '1294374100'

notice: /Stage[main]/Nagios::Monitor/Nagios_service[check_ping_puppet]/ensure: created

info: /Stage[main]/Nagios::Monitor/Nagios_service[check_ping_puppet]: Scheduling refresh of Service[nagios]

notice: /Stage[main]/Nagios::Monitor/Nagios_host[ target1.example.com ]/ensure: created

info: /Stage[main]/Nagios::Monitor/Nagios_host[ target1.example.com ]: Scheduling refresh of Service[nagios]

notice: /Stage[main]/Nagios::Monitor/Service[nagios]: Triggered 'refresh' from 2 events

notice: monitor

notice: /Stage[main]//Node[monitord]/Notify[monitor]/message: defined 'message' as 'monitor'

notice: Finished catalog run in 0.87 seconds

正如我们所期望的，在 `target1` 登记后，在 `monitor1` 上运行 `puppet agent` 会导致资源从存储配置数据库中被收集。回顾列表 6-18 中的 `nagios::monitor` 类，你还可以看到 `notify` 参数，添加它是为了确保 Nagios 服务在收集完所有资源后自动重新加载新的配置信息。

在 `Example.com` 上线新系统时，你只需要确保它们的目录中包含 `nagios::target` 类，Puppet 将自动负责重新配置中心化的 Nagios 监控系统。此外，如果你想用多个系统监控所有这些节点，你只需要在其他监控器的目录中包含 `nagios::monitor` 类，它们就会自动从存储配置数据库中收集所有主机和服务资源。

下一节将介绍如何扩展存储配置以支持大量节点，并减少每个 `puppet agent` 向 `puppet master` 提交其配置副本所需的时间。

## 过期陈旧资源

使用存储配置的一个潜在陷阱是，已退役节点仍有配置资源存储在 `PuppetDB` 中。除非你定期清理配置数据库，否则这些陈旧资源将无限期残留，污染剩余节点的配置。`puppet node` 命令可用于从 `PuppetDB` 中停用节点（列表 6-22）。

**列表 6-22**. 从 `PuppetDB` 中移除已退役的节点

```
$ puppet node deactivate mail.example.com

Submitted 'deactivate node' for mail.example.com with UUID aa3d34df-b84b-4fd1-a449-711ac06c9f3c
```

在 `puppet master` 上运行此命令后，该节点导出的任何资源将不再被你的 Puppet 客户端收集。

![image](img/sq.jpg) **注意** 已停用节点的资源不会从收集它们的系统中移除。你需要手动清理那些配置；或者，可以使用 `resource` 元类型清除某些资源。

如果你启用了 `node-ttl` 设置，`PuppetDB` 将自动停用节点。语法和配置文件描述如下：

```
http://docs.puppetlabs.com/puppetdb/latest/configure.html#node-ttl
```

## 总结

导出资源和存储配置是 Puppet 中两个非常强大的功能。利用中心化的存储配置数据库，当新主机上线时，每个 `puppet master` 系统都能够导出和收集资源。

在本章中，你学习了虚拟资源的基础知识，以及如何从一个目录导出资源并在另一个目录中收集它们。你看到了三个如何使用导出资源的示例：

*   SSH 公共主机密钥被轻松集中存储和分发
*   向 Apache 配置添加负载均衡成员
*   使用导出资源使 Nagios 能够自动添加新系统

## 资源

## 虚拟资源

- 虚拟资源 `http://docs.puppetlabs.com/guides/virtual_resources.html`
- 导出资源 `http://docs.puppetlabs.com/guides/exported_resources.html`
- `PuppetDB` `http://docs.puppetlabs.com/puppetdb/latest`

¹命名原因是语法看起来像一艘飞船。

# 第 7 章

![image](img/frontdot.jpg)

# Puppet 控制台

Puppet 有三个控制台产品：`Foreman`、`Puppet Enterprise Console` 和 `Puppetboard`。`Foreman` 是一个集成 Puppet 的配置工具，可充当外部节点分类器（ENC）并具有报告功能；`Puppet Enterprise Console`（`PE Console`）是 Puppet Labs 的商业产品；`Puppetboard` 是一个用于 `PuppetDB` 的报告仪表板。

![image](img/sq.jpg) **注意**：本书第一版中介绍的 `Puppet Dashboard` 现在是一个社区项目。目前尚不清楚它还能维护多久，因此我们认为最好不要在新安装中向读者推荐它。

## The Foreman

`Foreman`，或简称为 `Foreman`（`http://theforeman.org/`），是一个集成的数据中心生命周期管理工具，提供配置、配置管理和报告功能。`Foreman` 专注于配置和管理数据中心能力，例如与引导工具、`PXE` 启动服务器、`DHCP` 服务器和配置工具的集成。

要开始使用 `Foreman`，您将学习如何执行以下操作：

- 安装 `Foreman`。
- 配置 `Foreman`。
- 将 `Foreman` 与 `Puppet` 集成。
- 连接您的第一个客户端。
- 将 `Foreman` 用作 `ENC`。
- 在 `Foreman` 中显示报告。
- 在 `Foreman` 中搜索事实。

## 安装 Foreman

`Foreman` 可以使用其自己的安装程序或系统包进行安装。我们将使用安装程序，因为这是开始使用 `Foreman` 的最简单方法。`Foreman` 安装程序当前支持 `RedHat` 包（`RPM`）和 `Debian` 包（`DEB`）。根据您的操作系统，选择清单 7-1 或 7-2 中的说明。

![image](img/sq.jpg) **注意**：请确保您已按照第 1 章的说明启用了 `Puppetlabs` 仓库，然后再继续。

***清单 7-1***. `Foreman` 的 `rpm` 安装程序

```
$ yum -y install http://yum.theforeman.org/releases/1.2/el6/x86_64/foreman-release.rpm

$ yum -y install foreman-installer
```

***清单 7-2***. `Foreman` 的 `deb` 安装程序

```
$ echo "deb http://deb.theforeman.org/ precise stable" > /etc/apt/sources.list.d/foreman.list

$ wget -q http://deb.theforeman.org/foreman.asc -O- | apt-key add -

$ apt-get update && apt-get install foreman-installer
```

## 运行 Foreman 安装程序

`Foreman` 安装程序是一个打包的 `Puppet` 模块集合，可以设置一个完整的 `Foreman` 安装以及正在运行的 `Puppet master`。要开始，请运行清单 7-3 中的命令。

![image](img/sq.jpg) **注意**：`Foreman` 安装程序当前不支持 `MCollective` 或 `PuppetDB` 安装。如果您希望启用这些功能，需要手动进行。

***清单 7-3***. 启动 `Foreman` 安装程序

```
$ ruby /usr/share/foreman-installer/generate_answers.rb

Welcome to the Foreman Installer!
```

This installer will help you set up Foreman and the associated extra configuration necessary to get you up and running. There is an interactive shell which will ask you questions, but if you just want to get up and running as fast as possible, answer 'yes' to the all-in-one install at the beginning.

Ready to start? (y/n)

y

我们将修改默认配置，因为我们希望专注于 `Puppet` 集成。选择菜单项 2，配置 `Foreman_proxy` 设置，并在 `Foreman` 代理设置中禁用 `TFTP`，如清单 7-4 所示。

***清单 7-4***. 在 `Foreman` 安装程序中禁用 `TFTP`

```
Do you want to use the default all-in-one setup?

This will configure Foreman, Foreman-Proxy, Puppet (including a puppetmaster),
several puppet environments, TFTP (for provisioning) and sudo (for puppet
certificate management) (y/n)

n

Main Config Menu

1\. Configure Foreman settings
2\. Configure Foreman_proxy settings
3\. Configure Puppet settings
4\. Configure Puppetmaster settings
5\. Display current config
6\. Save and Exit
7\. Exit without Saving

Choose an option from the menu... 2

Current config is:

Foreman_proxy is enabled with defaults

Foreman_proxy Config Menu

1\. Enable foreman_proxy with all defaults
2\. Disable foreman_proxy completely
3\. Should Foreman_proxy manage Puppet (needed for puppet classes)? (default: true)
4\. Should Foreman_proxy manage DNS? (default: false)
5\. Should Foreman_proxy be installed from the stable,rc, or nightly repo? (default: stable)
6\. Should Foreman_proxy manage DHCP? (default: false)
7\. Should Foreman_proxy manage TFTP? (default: true)
8\. Should Foreman_proxy manage PuppetCA (needed for certificates)? (default: true)
9\. Add other key/value pair to the config
10\. Go up to main menu

Choose an option from the menu... 7

y/n?

n

Current config is:

Foreman_proxy is enabled with overrides:

tftp: false
```

![image](img/sq.jpg) **注意**：如果您想使用动态环境，如第 3 章所述，请转到 `Puppet master` 菜单并启用该功能。

一旦您对配置满意，输入“y”让 `Foreman` 安装程序运行，如清单 7-5 所示，`Foreman` 将被安装。

***清单 7-5***. `Foreman` 安装程序保存并退出

```
Do you want to run Puppet now with these settings? (y/n)

Y
```

![image](img/sq.jpg) **注意**：要从包或源代码安装 `Foreman`，请参考以下站点提供的文档：`http://theforeman.org/manuals/latest/index.html#3.InstallingForeman`。

安装程序将生成一个应答文件（清单 7-6），您可以将其用于将来的升级或安装。

***清单 7-6***. 一个 `Foreman` 应答文件