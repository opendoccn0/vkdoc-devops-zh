# cat /usr/share/foreman-installer/foreman_installer/answers.yaml

foreman_proxy:
  tftp: false
puppet: true
foreman: true
puppetmaster: true

如果您的安装程序输出有任何错误，请尝试再次运行它：

```
$ echo include foreman_installer | puppet apply --modulepath /usr/share/foreman-installer -v
```

在 `Foreman` 安装程序运行后，`Foreman` 将在 `https://fqdn/` 处可访问，默认用户名为 `admin`，密码为 `changeme`。图 7-1 显示了打开屏幕。

![9781430260400_Fig07-01.jpg](img/9781430260400_Fig07-01.jpg)

图 7-1. `Foreman` 欢迎页面

## 配置 Foreman

要完成安装，请选择 More ![imade](img/arrow.jpg) Configuration ![imade](img/arrow.jpg) Smart Proxies，并添加一个新的代理，其 URL 为 `https://fqdn:8443/`，其中 `fqdn` 是 `Foreman` 服务器的完全限定域名，如图 7-2 所示。

![9781430260400_Fig07-02.jpg](img/9781430260400_Fig07-02.jpg)

图 7-2. 添加一个 `Puppet master` 智能代理

### 多 Puppet Master 环境

在具有多个 `Puppet master` 的环境中，您需要按照前面所述在每个 master 上添加 `Foreman` 仓库，然后安装 `foreman-proxy` 包：

```
$ puppet resource package foreman-proxy ensure=present
```

然后修改 `/etc/foreman-proxy/settings.yml`，并在 `trusted_hosts` 下添加您的 `foreman` 服务器。

你的 Foreman 服务器必须使用与你的 Puppet 主服务器相同的 CA 服务器；因此，在安装时，要么将其设置为 Puppet CA 服务器，要么确保禁用其 CA 功能。最后，按照之前所述，在 Foreman 配置菜单中将每个主服务器添加为代理。

下一步是禁用配置功能。在 `/etc/foreman/settings.yaml` 中将 `unattended` 设置为 `false`，如清单 7-7 所示，然后重启 Foreman 主机上的 Apache。

**清单 7-7.** 禁用 `unattended` 设置

```
root@pro-puppet-foreman:/etc/puppet# cat /etc/foreman/settings.yaml | grep unattended
:unattended: false
```

重启 Apache 后，“添加主机”页面上的配置选项卡应会消失。下一步是导入我们的 Puppet 模块。

## 从 Puppet 导入数据

要导入 Puppet 模块，在导航菜单中选择更多 ![imade](img/arrow.jpg) 配置 ![imade](img/arrow.jpg) 环境，然后点击从 *Puppetmaster* 导入，其中 *Puppetmaster* 是你的 Puppet 主服务器名称；在图 7-3 中，它被表示为 `pro-master`。

![9781430260400_Fig07-03.jpg](img/9781430260400_Fig07-03.jpg)

图 7-3. 从你的 Puppet 主服务器导入 Puppet 环境

然后按照说明导入你的环境。如果你刚开始使用，可以点击“新建环境”按钮并创建一个生产环境。

导入完成后，你所有的 Puppet 类应可供使用，如图 7-4 所示。每次添加新类或模块时，你都需要返回此页面进行导入。

![9781430260400_Fig07-04.jpg](img/9781430260400_Fig07-04.jpg)

图 7-4. 已导入的 Puppet 类

## 连接第一个客户端

导入环境后，你就可以开始将客户端连接到运行在 Foreman 服务器上的 Puppet 主服务器了。首先，按照第 1 章中的通用配置说明，将你的 Puppet 客户端配置为使用 Foreman 服务器作为其 Puppet 主服务器。然后请求一个证书，如清单 7-8 所示。

**清单 7-8.** 首次 Puppet 运行

```
root@pro-puppet-foreman-client1:∼# puppet agent -t
info: Creating a new SSL key for pro-puppet-foreman-client1.lan
info: Caching certificate for ca
info: Creating a new SSL certificate request for pro-puppet-foreman-client1.lan
info: Certificate Request fingerprint (md5): 5E:C6:A7:2C:27:5D:57:2A:AE:25:5E:18:C8:40:B8:A4
Exiting; no certificate found and waitforcert is disabled
```

Puppet 客户端请求证书后，你可以在 Foreman 中对其进行签名。转到更多 ![imade](img/arrow.jpg) 配置 ![imade](img/arrow.jpg) 智能代理 ![imade](img/arrow.jpg) 证书。点击“证书”按钮将进入一个类似图 7-5 的菜单，你可以在其中签署、查看和撤销证书。

![9781430260400_Fig07-05.jpg](img/9781430260400_Fig07-05.jpg)

图 7-5. Foreman PuppetCA

当你的代理第二次连接时，如清单 7-9 所示，你应该会看到它出现在“主机”选项卡下（图 7-6）。

**清单 7-9.** 第二次 Puppet 运行

```
root@pro-puppet-foreman-client1:∼# puppet agent -t
info: Caching certificate for pro-puppet-foreman-client1.lan
info: Caching certificate_revocation_list for ca
info: Caching catalog for pro-puppet-foreman-client1.lan
info: Applying configuration version '1379704950'
info: Creating state file /var/lib/puppet/state/state.yaml
notice: Finished catalog run in 0.02 seconds
```

![9781430260400_Fig07-06.jpg](img/9781430260400_Fig07-06.jpg)

图 7-6. Foreman 主机页面

如果单击`hostname`，它将下钻至主机信息的详细视图（图 7-7）。在此页面中，您可以访问有关主机的报告，以及关于最近 Puppet 运行的事实、审计和指标。

![9781430260400_Fig07-07.jpg](img/9781430260400_Fig07-07.jpg)

图 7-7。Foreman 客户端下钻视图

## 将 Foreman 用作 ENC

现在已有代理连接至 Foreman，我们想对该节点应用一些配置。Foreman 扮演 ENC 角色（ENC 首次在第 5 章中介绍）。我们可以使用 Foreman 的 Web 界面为节点应用类和配置。此功能可与版本控制的`site.pp`文件协同使用，以管理您的基础设施。Foreman 原生支持此功能。

### 向节点添加类

要向节点添加类，请单击主机页面上的"编辑"按钮，然后选择"Puppet 类"选项卡。您导入 Puppet 代码时添加的所有类，现在都可以通过筛选框和下拉菜单调用（图 7-8）。

![9781430260400_Fig07-08.jpg](img/9781430260400_Fig07-08.jpg)

图 7-8。向 Foreman 客户端添加类

![image](img/sq.jpg) **注** 如需排除特定类（例如内部模块类），请参考官方文档，网址为`http://theforeman.org/manuals/1.2/index.html#4.2.2Classes`。

您可以看到我们在客户端上包含了`jenkins`类。`jenkins`类负责 Jenkins 服务的安装和配置。点击提交后，客户端将在下一次 Puppet 运行时安装`Jenkins`。安装完成后，我们就可以通过`http://pro-puppet-foreman-client1.lan:8080/`访问 Jenkins。

## 参数化类

如果您使用参数化类并希望更改默认值，可以在"参数"选项卡中进行设置（图 7-9）。勾选您要更改的参数的"覆盖"复选框，并为其赋予新的默认值。保存更改后，参数列表旁将出现一个标记，表明该值已从默认值更改。Foreman 支持多种参数类型，并支持主要的 Puppet 属性类型，如数组和哈希。

![9781430260400_Fig07-09.jpg](img/9781430260400_Fig07-09.jpg)

图 7-9。更改参数化类的默认值

既然您已经知道如何从 Foreman 向节点应用配置，接下来让我们来看看它的报告功能。

## 在 Foreman 中显示报告

Foreman 能够导入并显示您的 Puppet 报告。如果您使用 Foreman 安装程序，或者将 Foreman 用作 ENC，则报告功能已经为您设置好。您可以从"报告"选项卡访问报告。默认情况下，会显示包含事件报告的客户端，如图 7-10 所示。

![9781430260400_Fig07-10.jpg](img/9781430260400_Fig07-10.jpg)

图 7-10。Foreman 事件报告

从"报告"选项卡中，您可以深入查看不同的报告，以查看节点的日志。图 7-11 展示了一个包含错误和警告的节点。

![9781430260400_Fig07-11.jpg](img/9781430260400_Fig07-11.jpg)

图 7-11。事件节点对应的 Foreman 报告

## 在 Foreman 中搜索事实

Foreman 会收集每个节点的事实，并可以通过"事实"页面进行查询。在图 7-12 中，您可以看到我们可以通过输入`osfamily = Debian`来查询所有节点。您可以使用可用的运算符编写更复杂的查询，还可以通过搜索框中的下拉按钮使用书签保存查询。

![9781430260400_Fig07-12.jpg](img/9781430260400_Fig07-12.jpg)

图 7-12。搜索事实

![image](img/sq.jpg) **注** Foreman 还提供 REST API，您可以与其交互。它使用 JSON，并通过 Web 服务接口提供对其大部分功能的访问。您可以在`http://theforeman.org/api.html`查看有关 API 及其交互方式的完整详细信息。

Foreman 是一个大型项目，并且正在积极开发中。遗憾的是，本章篇幅有限无法覆盖所有可用功能，但官方文档是了解新特性的绝佳去处。下一节我们将介绍 Puppet Enterprise 控制台（PE Console），它与 Foreman 类似，提供 ENC 支持和先进的报告工具。

![image](img/sq.jpg) **注** Foreman 还集成了 MCollective，本章未涉及。如果您手动安装，可以启用支持，从 Foreman 仪表板启动 Puppet 运行。相关信息可在`http://theforeman.org/manuals/1.2/index.html#4.3.2SmartProxySettings`找到。

## Puppet Enterprise 控制台

Puppet Enterprise 控制台（`http://puppetlabs.com/puppet/puppet-enterprise`）由 Puppet Labs 开发，是其企业产品线和支持的一部分。与 Foreman 类似，PE 控制台是您 Puppet 基础设施的仪表板。它具有类似的报告、清单和 ENC 功能，可以访问 Puppet 收集的所有数据。与 Foreman 的一个关键区别在于，PE 控制台专注于 Puppet 及其相关产品；例如，它包含基于 MCollective 构建的实时管理功能（在第 11 章中介绍）。在本节中，我们将涵盖所有这些功能，以及如何将您的第一个 PE 代理连接到 PE 控制台。

### 安装 Puppet Enterprise

首先，从`http://info.puppetlabs.com/download-pe.html`为您使用的平台下载 Puppet Enterprise。Puppet Enterprise 免费支持最多 10 个节点；如果您有更大的部署，可以联系 Puppet Labs 销售团队获取许可证。

本节将在 Ubuntu 12.04 LTS 上运行安装，但安装说明应适用于 PE Puppet 支持的所有操作系统。下载后，解压 tar 文件并执行安装程序，如代码清单 7-11 所示。

***代码清单 7-11***。安装 Puppet Enterprise

```
$ wget --no-check-certificate  https://pm.puppetlabs.com/puppet-enterprise/3.0.1/puppet-enterprise-3.0.1-ubuntu-12.04-amd64.tar.gz

$ tar -xvf puppet-enterprise-3.0.1-ubuntu-12.04-amd64.tar.gz

$ cd puppet-enterprise-3.0.1-ubuntu-12.04-amd64

$ ./puppet-enterprise-installer
```

该安装程序将引导您完成设置 Puppet master、PuppetDB 和 PE 控制台的过程。我们选择了默认设置。按照安装程序中的说明操作后，您应该能够通过它提供的链接访问控制台（图 7-13）。

![image](img/sq.jpg) **注** Puppet Labs 提供了一份部署策略指南，网址为`http://docs.puppetlabs.com/guides/deployment_guide/index.html`

![9781430260400_Fig07-13.jpg](img/9781430260400_Fig07-13.jpg)

图 7-13。PE 控制台

接下来，在每个 Puppet 节点上运行安装程序，但这次仅启用 Puppet 代理角色。然后，通过运行`puppet agent --test`将您的 PE Puppet 客户端连接到 PE master。

### 将 PE 代理连接到 PE 控制台

在 PE 控制台中，"节点请求"链接中应显示要连接到 PE master 的 PE 客户端数量。您可以通过单击"接受"按钮来签署它们的证书，如图 7-14 所示。

![9781430260400_Fig07-14.jpg](img/9781430260400_Fig07-14.jpg)

图 7-14。在 PE 中接受节点请求

一旦我们的节点完成签入，我们就可以开始向它们应用配置了。

### 向节点添加类

接下来我们将使用 Puppet Console 将`mysql`类添加到节点。这会把`mysql`类引入节点，从而安装和配置`mysql`。首先点击“Add Class”按钮，并从某个模块中选择一个类的名称。然后点击“Add Group”按钮，将你的类添加到该组。如果你使用参数化类，可以通过“Group”页面添加默认参数，如图 7-15 所示。

![9781430260400_Fig07-15.jpg](img/9781430260400_Fig07-15.jpg)

图 7-15 编辑参数化类

![image](img/sq.jpg) **注意**：目前默认参数仅适用于基于字符串的值。不支持哈希和数组。作为替代方案，你可以将这些数据类型放入`Hiera`中，然后在 PE Console 中包含该类。

## 清单服务

在“Inventory”选项卡（图 7-16）下，PE Console 提供了查询基础设施中事实（facts）的能力。如果你想查询所有运行特定操作系统的宿主机列表，这非常有用。这里我们正在搜索所有已向 PE Console 注册的 Debian 机器。

![9781430260400_Fig07-16.jpg](img/9781430260400_Fig07-16.jpg)

图 7-16 PE Console 清单服务

![image](img/sq.jpg) **注意**：清单服务是区分大小写的。因此，你必须使用`Facter`返回的值的大小写形式。

## 实时管理

实时管理功能让你可以直接访问节点，允许你查询节点、在节点上运行命令，甚至触发 Puppet 运行。其底层使用的是`MCollective`，这在第 11 章中会详细介绍。

从“Live Management”选项卡中，选择“Control Puppet”![imade](img/arrow.jpg) “Run Once”。在右侧你可以选择要更改的节点组，在左侧你可以为 Puppet 运行输入参数。一旦点击“Run”，通知将发送到所有选定的节点以运行 Puppet（图 7-17）。

![9781430260400_Fig07-17.jpg](img/9781430260400_Fig07-17.jpg)

图 7-17 PE Console 实时管理

在“Advanced Tasks”选项卡下，你可以从多种操作中选择，例如安装包、启动和停止服务，甚至更新机器。

## Puppetboard

创建 Puppetboard 的目的是提供 Puppet Dashboard 的替代方案。其目标是取代 Puppet Dashboard 的报告功能，并让你访问 PuppetDB 代表你存储的数据。

Puppetboard 在以下几个关键点上与 Puppet Dashboard 不同：

*   它使用 Python 编写，而非 Ruby，借助了 Flask 微框架和`requests`HTTP 库。
*   它自身不存储任何数据；所有内容都是从 PuppetDB 实时查询的。
*   它不能在没有 PuppetDB 的情况下运行。
*   它不提供外部节点分类器（External Node Classifier）功能。

PuppetDB 能够非常高效地存储关于基础设施的大量信息。每个运行的节点及其事实都会被 PuppetDB 记录。如果启用了此功能，它还可以让你访问节点上发生的事件和完整的报告。在 PuppetDB 1.5 之前，报告和事件存储被认为是实验性的。现在情况已不同，我们建议你开启这些功能，因为它们将极大地提升 PuppetDB 和 Puppetboard 的实用性。

### 安装

由于 Puppetboard 是一个非常年轻的项目，其安装步骤和文档并非十分友好。不幸的是，目前你还必须从源代码运行 Puppetboard。

你可以选择从 GitHub 克隆仓库，或下载 0.0.1 版本的 tarball 压缩包。你还需要 Apache 配合`mod_wsgi`，或其他 HTTP 服务器（如 Nginx）将请求代理到运行在`uwsgi`（或任何其他支持 WSGI 的应用服务器，如 Passenger）上的 Puppetboard。你甚至可以使用类似 Python FastCGI 的东西并代理到它。

由于 Puppetboard 仍在不断演进，我们预计包括安装说明在内的许多内容都会发生变化，因此我们决定不在此处包含它们。请查阅 Puppetboard 附带的 Readme 文件，其中包含入门说明。如果你无法使其正常工作，请随时联系作者或在 GitHub 上提交 issue，他会很乐意帮助你。

### 审查仪表板选项卡

Puppetboard 的设计理念是自解释的。当你访问 Puppetboard 时，会看到如图 7-18 所示的仪表板，在“Overview”选项卡中展示了一些关于 PuppetDB 和环境的统计信息。同时还会显示已更改、失败以及最近未报告的节点。

![9781430260400_Fig07-18.jpg](img/9781430260400_Fig07-18.jpg)

图 7-18 Puppetboard 概览选项卡

#### 节点

接下来是“Nodes”选项卡，它会为你提供 PuppetDB 已知的所有（活跃）节点列表，以及一个可用于筛选表格的搜索框（图 7-19）。根据你的节点数量，此页面可能需要几秒钟加载。如果你遇到超时错误，应增加设置中的`PUPPETDB_TIMEOUT`值（请参阅 Readme）。

![9781430260400_Fig07-19.jpg](img/9781430260400_Fig07-19.jpg)

图 7-19 “节点”选项卡

从“Nodes”选项卡，你可以访问单个节点的基本信息，以及关于该宿主机已知的所有事实。如果你已启用报告功能，如图 7-20 所示，它还会让你查看最近的十条报告。

![9781430260400_Fig07-20.jpg](img/9781430260400_Fig07-20.jpg)

图 7-20 节点概览

#### 事实

“Facts”选项卡发挥着类似的作用，列出了 PuppetDB 当前已知的所有事实。点击某个事实将带你进入一个页面，显示哪些节点关联了这个事实以及它们的具体值。

#### 报告

“Reports”选项卡（图 7-21）允许你查看 Puppet 运行的报告。当前宿主机存档的所有运行都会被列出。你可以通过点击报告的唯一 ID 来深入查看（图 7-22）。

![9781430260400_Fig07-21.jpg](img/9781430260400_Fig07-21.jpg)

图 7-21 “报告”选项卡

![9781430260400_Fig07-22.jpg](img/9781430260400_Fig07-22.jpg)

图 7-22 单个报告。已更改的资源会显示更改前后的状态

#### 查询

“Query”选项卡（图 7-23）需谨慎使用。它允许你针对 PuppetDB 的任何 API 端点执行自由格式、用户提交的查询。你的查询必须符合 API 语法，并将原样传递给 PuppetDB。根据 PuppetDB 是否能理解该查询，这将返回一个结果页面或错误页面。这是一个非常强大的功能，可以让你完全访问 PuppetDB 中的所有数据，并允许你在其他脚本中测试想要对 PuppetDB 执行的查询。

![9781430260400_Fig07-23.jpg](img/9781430260400_Fig07-23.jpg)

图 7-23 “查询”选项卡是测试 PuppetDB 查询的地方，因为其语法有些晦涩难懂

## Puppetboard 的未来

随着我们努力跟上 PuppetDB 发布和新特性，Puppetboard（及其底层库`pypuppetdb`）仍在经历大量变化。

# 工具与集成

Puppet 社区已为 Puppet 编写了许多工具。本章将涵盖其中的多种工具，以帮助您编写更优质的模块并提高生产力。我们将介绍 Puppet Forge，它是 Puppet 社区成员发布和下载可重用模块的中央平台。接下来，我们将介绍模块部署工具，例如 `librarian-puppet` 和 `r10k`，它们有助于管理 Puppet 模块的依赖关系。之后，我们将探索测试工具，如 `rspec-puppet`、`rspec-system`，以及如何将这些测试与持续集成工具 `TravisCI` 集成。最后，我们将学习如何使用 `Geppetto`，这是一个用于 Puppet 模块开发的集成开发环境（IDE）。

## Puppet Forge 与模块工具

Puppet Forge 位于 `http://forge.puppetlabs.com/`（图 8-1），提供了一个 Puppet 模块的在线仓库。该服务提供了发布和查找常用管理服务（如 `iptables`、`Apache` 和 `NTP`）模块的途径。此外，还有一些针对特定用例的模块，例如 `Hadoop` 和 `OpenStack`。

![9781430260400_Fig08-01.jpg](img/9781430260400_Fig08-01.jpg)

**图 8-1.** Puppet Forge

如果您需要快速部署像 `Hadoop` 这样复杂的基础设施，Puppet Forge 将为您节省大量时间和精力。Forge 上的模块提供了参考配置，必要时可轻松修改。Puppet 模块可以使用标准网页浏览器从 Forge 手动下载，但通过使用 Puppet 模块工具，这一过程会变得更加简便。

Puppet 的 `module` 命令提供了与 Forge API 的接口。这个命令行界面允许您为自己的工作创建 Puppet 模块骨架、在 Forge 中搜索现有模块，并将它们安装到您的配置中。在本节中，我们将介绍下载现有模块和向 Forge 发布新模块的流程。Puppet 模块工具与 Puppet 捆绑在一起，可通过 `module` 子命令访问（见清单 8-1）。

**清单 8-1.** Puppet 模块帮助信息

```
```

$ puppet help module

操作:

  build        构建模块发布包。

  changes      显示已安装模块的修改文件。

  generate     为新模块生成样板文件。

  install      从 Puppet Forge 或发布存档安装模块。

  list         列出已安装的模块。

  search       在 Puppet Forge 中搜索模块。

  uninstall    卸载一个 Puppet 模块。

  upgrade      升级一个 Puppet 模块。

### 从 Forge 搜索并安装模块

下载并安装 Puppet 模块的第一步是搜索提供所需配置的模块名称。例如，许多应用栈中都会管理的服务是 `MySQL`。在着手编写您自己的 Puppet 模块来管理 `MySQL` 之前，您可以在 Puppet Forge 上搜索（图 8-2），或者使用清单 8-2 中的 `puppet module search` 命令，查看是否已经有相关模块发布到 Forge 上。

![9781430260400_Fig08-02.jpg](img/9781430260400_Fig08-02.jpg)

**图 8-2.** 使用 Forge 搜索 MySQL 模块

**清单 8-2.** 使用 `puppet-module` 搜索 MySQL 模块

```
$ puppet module search mysql

名称                   描述                   作者             关键词

puppetlabs-mysql       Mysql 模块            @puppetlabs       database mysql

DavidSchmitt-mysql                           @DavidSchmitt     resources database mysql

bjoernalbers-mysql_osx 管理 MySQL            @bjoernalbers     osx apple mac db database mysql

brucem-ezpublish       eZ Publish 模块       @brucem           apache mysql php cms ezpublish
```

Forge 上有许多用于管理 `MySQL` 的模块，但目前缺少评分系统；因此，找到优秀的模块颇具挑战性。邮件列表和 IRC 频道上的推荐是一个好的起点，但您应该通过检查每个模块的质量及其是否能满足您的需求来做出选择。衡量模块质量的一个良好指标是其下载量以及该模块在 GitHub 页面上的贡献者数量。您可以使用 Forge 网页按下载量搜索模块，而基于过滤器的搜索计划在未来的 Forge 版本中推出。

我们将安装由 Puppetlabs 编写的模块，因为它支持多种操作系统，并且由 Puppet 模块团队和社区积极维护。要自动下载并安装该模块，请使用清单 8-3 中的 `install` 操作，或者通过网页从 Forge 下载 tar 文件。如果您是 root 用户，该模块将被安装到 `/etc/puppet/modules` 目录下；否则，它将被安装到您 home 目录下的 `.puppet/modules` 目录中。

**清单 8-3.** 使用 `puppet module` 安装模块

![image](img/pg194.jpg)

如您所见，Puppet 模块工具下载并解压了 MySQL 模块，同时处理了对其他模块的依赖关系（本例中为 `puppetlabs/stdlib`）。安装完成后，模块内容表明文档位于 `README.md` 文件中。

---

## 总结

在本章中，我们探讨了如何将 Foreman、Puppet Console 和 Puppetboard 作为基于 Web 的前端工具用于管理您的 Puppet 环境。我们研究了如何安装、配置、使用和管理每个工具，并了解了它们各自的功能。每个工具都提供了强大的额外可视化和管理能力，这些能力在您管理环境时会非常有用，并能让您为团队提供图表展示。

## 资源

以下链接将带您访问与我们涵盖的 Puppet 控制台及相关主题的文档：

- Foreman：`http://theforeman.org/projects/foreman`
- Foreman 邮件列表：`http://groups.google.com/group/foreman-users`
- Foreman IRC 频道：Freenode 上的 `#theforeman`
- Foreman 论坛：`http://theforeman.org/projects/foreman/boards`
- 外部节点：`http://docs.puppetlabs.com/guides/external_nodes.html`
- Puppet 配置参考：`http://docs.puppetlabs.com/references/stable/configuration.html`
- Puppet Enterprise 概述：`http://puppetlabs.com/puppet/puppet-enterprise`
- 安装 Puppet Enterprise：`http://docs.puppetlabs.com/pe/latest/install_basic.html`
- Puppetboard：`https://github.com/nedap/puppetboard`

---

*注意：在撰写本文时，PuppetDB 1.5 刚刚发布，引入了新版本的 PuppetDB API。这个新的 API 版本为大多数端点引入了分页功能以及许多其他特性，使构建良好用户界面变得更加容易。它还包括对报告和事件端点的重大改进，Puppetboard 将从中受益匪浅。因此，Puppetboard 和 `pypuppetdb` 在未来几个月将会发生相当大的变化，以充分利用所有这些强大的新功能，并且随着 PuppetDB 功能的扩展，它们将继续演进。*

示例也位于 `tests/` 目录中。这些示例提供了一种快速上手使用该模块提供的新的 `mysql::server` 类和 `mysql::db` 提供程序的方法。

现在你已经从 Forge 安装了一个模块，可以立即开始使用它。如果你已在 Puppet Master 上安装它，就可以在你的清单中使用 MySQL 类；如果你在本地安装它，则可以创建一个 MySQL 服务器，如清单 8-4 所示。

**清单 8-4**. 使用 MySQL 模块

```
$ puppet apply -e 'class { 'mysql::server': config_hash => { 'root_password' => 'changeme' } }'

notice: /Stage[main]/Mysql::Server/Package[mysql-server]/ensure: ensure changed 'purged' to 'present'

notice: /Stage[main]/Mysql/Package[mysql_client]/ensure: ensure changed 'purged' to 'present'

notice: /Stage[main]/Mysql::Config/File[/etc/mysql/my.cnf]/content: content changed '{md5}77f15d6c87f9c136c4efcda072017f71' to '{md5}471b6c669c3b45a4d490c3dd60c0788e'

notice: /Stage[main]/Mysql::Config/Exec[set_mysql_rootpw]/returns: executed successfully

notice: /Stage[main]/Mysql::Config/File[/root/.my.cnf]/ensure: defined content as '{md5}103cbbe23adebafb38d7e074b3951e0d'

notice: /Stage[main]/Mysql::Config/Exec[mysqld-restart]: Triggered 'refresh' from 2 events

notice: Finished catalog run in 24.23 seconds
```

### 生成模块

现在你知道了如何使用 Forge 中的模块，接下来我们创建自己的模块。我们将使用 Puppet Module 工具来为我们生成默认结构：

```
$ puppet module generate propuppet-demoapp

Generating module at /root/propuppet-demoapp

propuppet-demoapp

propuppet-demoapp/Modulefile
```

propuppet-demoapp/tests

propuppet-demoapp/tests/init.pp

propuppet-demoapp/manifests

propuppet-demoapp/manifests/init.pp

propuppet-demoapp/spec

propuppet-demoapp/spec/spec_helper.rb

propuppet-demoapp/README

你也可以使用自己的模板来添加特定于组织的样板文件。在清单 8-5 中，你可以看到我们克隆了 Puppet 社区成员 Gareth Rushgrove 的一个模板。

**清单 8-5**. 一个 Puppet 模块模板

```
$ git clone https://github.com/garethr/puppet-module-skeleton

$ cd puppet-module-skeleton

$ find skeleton -type f | git checkout-index --stdin --force --prefix="$HOME/.puppet/var/puppet-module/" --
```

现在，当我们生成一个模块时，我们将获得更多的样板文件和辅助文件来辅助我们的 Puppet 开发，如清单 8-6 所示。本章后面你将了解更多关于其中一些文件的信息。

**清单 8-6**. 使用模板生成的 Puppet 模块

```
$ puppet module generate propuppet/demoapp

Notice: Generating module at /home/vagrant/propuppet-demoapp

propuppet-demoapp

propuppet-demoapp/templates

propuppet-demoapp/templates/.gitkeep

propuppet-demoapp/CONTRIBUTORS

propuppet-demoapp/Modulefile

propuppet-demoapp/.nodeset.yml

propuppet-demoapp/Rakefile

propuppet-demoapp/LICENSE

propuppet-demoapp/tests

propuppet-demoapp/tests/init.pp

propuppet-demoapp/files

propuppet-demoapp/files/.gitkeep

propuppet-demoapp/Gemfile

propuppet-demoapp/manifests

propuppet-demoapp/manifests/install.pp

propuppet-demoapp/manifests/params.pp

propuppet-demoapp/manifests/config.pp

propuppet-demoapp/manifests/service.pp

propuppet-demoapp/manifests/init.pp

propuppet-demoapp/CHANGELOG

propuppet-demoapp/spec

propuppet-demoapp/spec/spec_helper_system.rb

propuppet-demoapp/spec/spec_helper.rb

propuppet-demoapp/spec/system

propuppet-demoapp/spec/system/basic_spec.rb

propuppet-demoapp/spec/classes

propuppet-demoapp/spec/classes/example_spec.rb

propuppet-demoapp/.travis.yml

propuppet-demoapp/.fixtures.yml

propuppet-demoapp/README.markdown

propuppet-demoapp/lib

propuppet-demoapp/lib/puppet

propuppet-demoapp/lib/puppet/provider

propuppet-demoapp/lib/puppet/provider/.gitkeep

propuppet-demoapp/lib/puppet/type

propuppet-demoapp/lib/puppet/type/.gitkeep

propuppet-demoapp/.gitignore
```

你可以在清单 8-6 中看到，`generate` 操作会创建相当多的样板文件供我们填充并用作指南。`puppet-module` 工具为每个模块添加类作者的名称作为前缀，因此该模块实际上被命名为 `demoapp`。

此时，你需要修改样板文件来安装和配置你想要管理的应用程序。之后，我们可以使用清单 8-7 所示的命令构建模块。

**清单 8-7** 构建 Puppet 模块

```
$ puppet module build

Notice: Building /home/vagrant/propuppet-demoapp for release

Module built: /home/vagrant/propuppet-demoapp/pkg/propuppet-demoapp-0.0.1.tar.gz
```

现在我们的模块已经构建完成，让我们把它移动到 `/etc/puppet/modules/demoapp`：

```
$ sudo mv pkg/propuppet-demoapp-0.0.1 /etc/puppet/modules/demoapp
```

最后，应用我们的新模块：

```
$ sudo puppet apply -e 'include demoapp'
```

![image](img/sq.jpg) **注意** 如果你没有修改 `demoapp` 模块中的 `params.pp` 文件，并将包名和服务名替换为你平台的有效名称，那么 `puppet apply` 将会失败。

此时，你需要验证模块是否正常工作，如果还没有将其添加到版本控制系统中，请添加。如果这是一个公共模块，你现在可以通过 Web 界面将 `pkg/propuppet-demoapp-0.0.1.tar.gz` 中的 `pkg` 文件上传到 Forge。

### 管理模块依赖关系

在接下来的几节中，我们将探讨一些方法来管理你从 Puppet Forge 使用的所有公共模块。

#### Puppet Librarian

Puppet librarian (`http://librarian-puppet.com/`) 是由 Puppet 社区成员 Tim Sharpe (rodjek) 编写的一个工具，用于管理 Puppet 模块依赖关系。它可以从 Puppet Forge 或直接从 GitHub 拉取依赖。

要开始使用，你可以通过 RubyGems 安装它：

```
$ gem install librarian-puppet
```

Puppet librarian 将坚持管理 `/etc/puppet/modules`，因此如果你当前在版本控制中有该文件夹，则需要移除其内容。要开始使用，请运行 `librarian-puppet init`，如清单 8-8 所示。

**清单 8-8**. 运行 `librarian-puppet init`

```
$ librarian-puppet init

      create  Puppetfile
```

让我们检查一下新创建的 Puppetfile。第一行告诉 `librarian-puppet` 使用 Puppet Forge。

```
forge "http://forge.puppetlabs.com"
```

下一行指示 `librarian-puppet` 从 Puppet Forge 安装最新版本的 `puppetlabs/stdlib`。

```
mod 'puppetlabs/stdlib'
```

你可以通过在模块名称后添加版本号来指定版本：

```
mod 'puppetlabs/stdlib', '4.1.0'
```

如果要改为从 Git 获取，我们将使用以下语法：

```
mod 'puppetlabs/stdlib', :git => 'git://github.com/puppetlabs/puppetlabs-stdlib'
```

让我们将 Apache 模块添加到我们的 Puppetfile 中：

```
$ cat Puppetfile

forge "http://forge.puppetlabs.com"

  mod 'puppetlabs/apache'
```

然后运行 `librarian-puppet install`，观察该模块及其依赖项如何被安装到我们的模块文件夹中（清单 8-9）。

**清单 8-9**. 运行 `librarian puppet install`

```

$ `librarian-puppet install`

$ `ls modules/`

apache  concat  stdlib

```

我们可以通过运行 `librarian-puppet show` 来显示模块名称和版本（清单 8-10）。

**清单 8-10**.

```markdown