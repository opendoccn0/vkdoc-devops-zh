# 3. OpenStack API

本章介绍如何使用 OpenStack CLI 和仪表板。本章不涉及考试题目。



## 使用 OpenStack 命令行界面

OpenStack 附带了许多客户端实用程序。大多数服务都有自己的命令行界面（CLI）实用程序，其名称与该服务本身相同。其中一些实用程序将因通用 OpenStack CLI（本书主要使用）而被淘汰。

您可以使用包管理器来识别已安装的客户端。

```
# rpm -qa | grep python.*client
python3-keystoneclient-4.4.0-1.el9s.noarch
python3-cinderclient-8.3.0-1.el9s.noarch
python3-novaclient-17.7.0-1.el9s.noarch
python-openstackclient-lang-5.8.0-1.el9s.noarch
python3-neutronclient-7.8.0-1.el9s.noarch
python3-openstackclient-5.8.0-1.el9s.noarch
python3-glanceclient-3.6.0-1.el9s.noarch
python3-barbicanclient-5.3.0-1.el9s.noarch
python3-swiftclient-3.13.1-1.el9s.noarch
python3-designateclient-4.5.0-1.el9s.noarch
python3-heatclient-2.5.1-1.el9s.noarch
python3-mistralclient-4.4.0-1.el9s.noarch
python3-troveclient-7.2.0-1.el9s.noarch
python3-ironicclient-4.11.0-1.el9s.noarch
python3-zaqarclient-2.3.0-1.el9s.noarch
python3-saharaclient-3.5.0-1.el9s.noarch
python3-octaviaclient-2.5.0-1.el9s.noarch
python3-manilaclient-3.3.0-1.el9s.noarch
python3-magnumclient-3.6.0-1.el9s.noarch
python3-aodhclient-2.4.1-1.el9s.noarch
python3-gnocchiclient-7.0.4-2.el9s.noarch
```

其中一些软件包不属于 OpenStack。例如，`Prometheus-client` 或 `google-api-client` 就不属于。但大多数 RPM 的包名中都包含了 OpenStack 服务的名称。有关完整列表，请参考 [`https://wiki.openstack.org/wiki/OpenStackClients`](https://wiki.openstack.org/wiki/OpenStackClients)。在撰写本文时，只有 `Keystone` 客户端被标记为已弃用。大多数客户端都有一个内部帮助部分，可以通过 `help` 选项后跟一个子命令来打印。示例如下。

```
$ glance help image-create
用法: glance image-create [--architecture ]
[--protected [True|False]] [--name ]
...
```

通用的 `python3-openstackclient` 有一个交互模式。该模式通过 `(openstack)` 提示符表示。

```
$ openstack
(openstack) help
Shell 命令 (输入 help ):
===================================
cmdenvironment  edit  hi       l   list  pause  r    save  shell      show
ed              help  history  li  load  py     run  set   shortcuts
未记载的命令:
======================
EOF  eof  exit  q  quit
应用程序命令 (输入 help ):
=========================================
aggregate add host              object list                   volume unset
aggregate create                object save
aggregate delete                object show
...
```

使用以下代码获取 `keypair create` 子命令的帮助信息。

```
(openstack) help keypair create
用法: keypair create [-h] [-f {html,json,json,shell,table,value,yaml,yaml}]
[-c COLUMN] [--max-width ] [--noindent]
[--prefix PREFIX] [--public-key ]

创建新的公钥
位置参数:
                新的公钥名称
...
```

## Horizon 的架构

我假设您从第 1 章开始就使用过 OpenStack 的仪表板 Horizon。对于第一次使用 OpenStack 的用户来说，它可能比使用 CLI 更简单。但是，您需要知道 Horizon 仅能访问其全部功能的 70% 到 80%。在某些情况下，您只能使用 CLI。图 3-1 显示了 OpenStack 仪表板的登录页面。

但它是什么呢？

![](img/418972_2_En_3_Fig1_HTML.png)

截图显示的是 OpenStack 仪表板登录界面。

**图 3-1** OpenStack 的仪表板登录界面

Horizon 是一个 Python 项目，它提供了一个完整的仪表板和一个用于构建新仪表板的可扩展框架。Horizon 依赖于 Django Web 框架。该仪表板旨在支持所有核心 OpenStack 项目。运行中的 OpenStack 服务所需的最小集合包括 `Keystone`、`Nova`、`Neutron` 和 `Glance`。如果某个服务的 `Keystone` 端点已配置，Horizon 会检测到并启用对可选服务（例如 `Cinder`、`Swift` 和 `Heat`）的支持。Horizon 也可以与超出认证 OpenStack 管理员考试及本书范围的服务一起使用，例如 `Ceilometer`、`Sahara` 和 `Trove`。

OpenStack 的 Horizon 仪表板运行在 Web 服务器下，通常是 Apache 或 NGINX。对于大规模部署，建议您在 Horizon 前端配置一个缓存层；例如，`memcached` 守护进程。

在使用 Horizon 时，您需要使用支持 JavaScript 和 HTML5 的 Web 浏览器。其主要测试和支持的浏览器是最新版本的 Firefox、Chrome 和 Microsoft Edge。

**提示** 您可以使用 `packstack` 安装工具为仪表板启用 SSL 支持。为此，您需要在应答文件中提供 `CONFIG_HORIZON_SSL=y` 选项。

## 验证仪表板的操作

当您开始使用 Horizon 时，应将服务器 IP 或名称输入 Web 浏览器地址栏，并连接到端口 80；如果您的 Horizon 服务器部署启用了 SSL，则连接到端口 443。它可以是一个独立的服务器，也可以是其中一个控制节点。

仪表板的主配置文件是 `/etc/openstack-dashboard/local_settings`。这个配置文件有很多选项；然而，`Keystone` 服务器 URL 是最重要的。

`OPENSTACK_KEYSTONE_URL = "http://192.168.122.10:5000/v3"`

另一个有趣的选项是以秒为单位定义的会话超时时间。

```
SESSION_TIMEOUT=3600
```

在某些情况下，增加此参数可能是有益的。例如，如果您计划通过慢速连接上传大型虚拟机镜像。

以下是另一个选项。

```
ALLOWED_HOSTS = ['*', ]
```

这列出了 Horizon 接受连接的 IP 地址或 FQDN。默认的星号符号表示接受所有服务器 IP。

**提示** 某些供应商在安装 Horizon 仪表板时会提供自己的主题。如果您的安装是标准外观，您可以删除带有品牌主题的附加包。对于 Ubuntu，使用 `apt-get remove --auto-remove openstack-dashboard-ubuntu-theme`。对于 Red Hat OpenStack 平台，使用 `rpm -e openstack-dashboard-theme --nodeps`。

Horizon 日志文件位于 `/var/log/horizon/horizon.log` 文件中。

## 创建和管理 RC 文件以通过 Keystone 进行命令行身份验证

在命令行下工作时，建议使用运行控制环境文件（每个用户和项目组合一个）来设置身份验证参数。如果您使用 `PackStack` 或 `DevStack` 等部署工具之一安装了 OpenStack，系统会为您提供一个 RC 文件。

获取 RC 文件的另一种方法是从 Horizon 仪表板下载。成功登录后，点击右上角的用户名（见图 3-2），然后点击 **OpenStack RC 文件**。该文件已准备好使用，但里面缺少一个参数。该文件不包含您的密码。表 3-1 提供了一些 RC 文件配置选项。

![](img/418972_2_En_3_Fig2_HTML.png)

OpenStack 仪表板的截图展示了如何下载 RC 文件。

**图 3-2** 如何使用 OpenStack 仪表板下载 RC 文件

**表 3-1** RC 文件主要配置选项

| 配置选项示例 | 描述 |
| --- | --- |
| `OS_AUTH_URL=http://192.168.122.10:5000/v3` | Keystone 服务 URL |
| `OS_REGION_NAME=RegionOne` | 区域名称 |
| `OS_USERNAME=admin` | 用户名 |
| `OS_PASSWORD=openstack` | 明文密码 |
| `OS_PROJECT_NAME=admin` | 项目名称 |
| `OS_USER_DOMAIN_NAME=Default` | 域名 |
| `OS_IDENTITY_API_VERSION=3` | Keystone API 版本 |

## 总结

本章描述了如何使用 OpenStack 的 CLI 和仪表板，这些将在后续所有章节中使用。

下一章将探讨身份管理。



## 复习题

1. 以下哪一个是 OpenStack 仪表板的主配置文件？
    1. `/var/www/html/openstack-dashboard/local_settings`
    2. `/etc/openstack-dashboard/local_settings`
    3. `/etc/horizon/horizon.conf`
    4. `/etc/horizon/local_settings`

2. 如何设置半小时的会话超时？
    1. `TIMEOUT=30`
    2. `SESSION_TIMEOUT=3600`
    3. `SESSION_TIMEOUT=1800`
    4. `TIMEOUT=300`

### 答案

1. B
2. C

