# 检查 OpenStack 版本

了解你所使用的 OpenStack 环境版本始终是件好事。在 Liberty 版本之前，除 Swift 外的所有项目都采用基于年份和月份的版本号。从 Liberty 版本开始，所有组件都采用了传统的版本结构 `X.Y.Z.`，其中 `X` 在同一发行版中保持一致。

以下是一个 Yoga 版本的示例。

```
# keystone-manage --version
21.0.0
# nova-manage --version
25.0.0
```

以下是 OpenStack Kilo 版本中使用的旧式版本约定的示例。

```
# keystone-manage --version
2015.1.0
# nova-manage --version
2015.1.0
```

此外，你还可以在页面右下角“管理”菜单的“系统信息”选项卡中找到版本信息。在表 10-2 中，列出了几个最新的 OpenStack 发行版。

表 10-2 OpenStack 发行版

| 系列 | 发行版 | 初始发布日期 |
| --- | --- | --- |
| Victoria | Nova 22.0; Keystone 18.0; Neutron 17.0; Swift 2.26 | 2020 年 10 月 14 日 |
| Wallaby | Nova 23.0; Keystone 19.0; Neutron 18.0; Swift 2.27 | 2021 年 4 月 14 日 |
| Xena | Nova 24.0; Keystone 20.0; Neutron 19.0; Swift 2.28 | 2021 年 10 月 6 日 |
| Yoga | Nova 25.0; Keystone 21.0; Neutron 20.0; Swift 2.29 | 2022 年 3 月 30 日 |
| Zed | Nova 26.0; Keystone 22.0; Neutron 21.0; Swift 2.29 | 2022 年 10 月 5 日 |

## 查找和分析日志文件

通常在 GNU/Linux 系统中，日志文件持久存储在 `/var/log` 目录中。这些文件可以使用常规文本工具（如 `less` 和 `tail`）查看。以下是来自 OpenStack 控制节点的该目录内容的示例。

```
# ls /var/log --group-directories-first -F
anaconda/    horizon/      puppet/             boot.log-20220714  dnf.rpm.log           secure
aodh/        httpd/        qemu-ga/            boot.log-20220717  firewalld             secure-20220717.gz
audit/       keystone/     rabbitmq/           boot.log-20220718  hawkey.log            spooler
ceilometer/  libvirt/      redis/              boot.log-20220720  hawkey.log-20220717   spooler-20220717.gz
chrony/      mariadb/      samba/              boot.log-20220721  kdump.log             tallylog
cinder/      neutron/      speech-dispatcher/  boot.log-20220722  lastlog               wtmp
cups/        nova/         sssd/               btmp               maillog
gdm/         openvswitch/  swift/              cron               maillog-20220717.gz
glance/      ovn/          swtpm/              cron-20220717.gz   messages
gnocchi/     placement/    tuned/              dnf.librepo.log    messages-20220717.gz
heat/        private/      boot.log            dnf.log            README@
```

如你所见，部分内容是目录，其他部分是文件。如果某个服务有多个日志文件，通常这些日志会被放置在其各自的子目录中。例如，`/var/log/cinder/` 目录包含用于多个 Cinder 子系统的五个文件。你会注意到文件名末尾带有 `-YYYYMMDD`。它们由 Gzip 工具压缩。通常，你的实验室环境运行一周后才会出现此类压缩文件。`logrotate` 工具负责重命名、轮转和压缩旧日志。`logrotate` 的指令存储在 `/etc/logrotate.d/` 目录中，而 `/etc/logrotate.conf` 则包含配置文件。

GNU/Linux 的日志子系统基于 `syslog` 协议。在现代发行版中，`rsyslog` 和 `journald` 服务负责日志记录。

`systemd-journald` 服务基于操作系统事件日志架构。它从不同来源收集事件消息，例如 Linux 内核、守护进程的标准输出和标准错误、启动消息以及 syslog 事件。然后将其转换为通用格式，并写入结构化的、带索引的系统日志中。`rsyslog` 服务会读取 `systemd-journald` 从日志中接收到的 syslog 消息。然后根据其配置，将这些消息记录到 `/var/log` 目录下的日志文件中，或转发给其他服务。

有一些众所周知的系统级日志文件。

*   `messages:` 大多数 syslog 消息都存储在此文件中。
*   `secure:` 所有与身份验证和安全相关的消息都存储在此处。
*   `cron:` 与周期性执行任务相关的日志文件。

一般来说，所有 syslog 消息都按类型和优先级进行分类。优先级可以从 0（系统不可用）到 7（调试级别消息）。类型可以是 `mail`、`cron`、`authpriv` 等。配置文件 `/etc/rsyslog.conf` 的 `RULES` 部分包含定义日志消息保存位置的指令。规则包括类型、点符号、优先级和目的地。以下是包含规则的默认配置文件的一部分。

```
#### RULES ####
# Log all kernel messages to the console.
# Logging much else clutters up the screen.
#kern.*            /dev/console
# Log anything (except mail) of level info or higher.
# Don't log private authentication messages!
*.info;mail.none;authpriv.none;cron.none                /var/log/messages
# The authpriv file has restricted access.
authpriv.*         /var/log/secure
# Log all the mail messages in one place.
mail.*             -/var/log/maillog
# Log cron stuff
cron.*             /var/log/cron
# Everybody gets emergency messages
*.emerg            :omusrmsg:*
# Save news errors of level crit and higher in a special file.
uucp,news.crit                                          /var/log/spooler
```

日志文件中的所有日志条目都由 `rsyslog` 管理，并以标准格式存储。

```
2022-07-22 20:32:19.493 1388 INFO nova.compute.manager [req-15841da6-61ab-47cd-bfef-cf5b7179474e - - - - -] [instance: f6fda94b-a6d2-43cc-8e93-18a538759a22] VM Resumed (Lifecycle Event)
```

消息的第一部分是时间戳，然后是优先级、主机名、发送消息的程序名称，最后一部分是消息内容。

使用 `tail -f /var/log/logfilename` 命令对于实时监控日志非常有用。此命令会打印日志的最后十行，并在有新的行添加到该日志文件时继续输出。

## 备份 OpenStack 实例使用的数据库

在大多数常见情况下，所有 OpenStack 数据库都位于一个 MariaDB 服务器上。因此创建数据库备份非常容易。

```
# mysqldump --opt --all-databases > /tmp/all-openstack.sql
```

提示

`mysqldump` 命令会要求输入密码。你可以通过添加 `-p` 选项并附带密码来避免此提示；例如 `-p apress`。

如果你只想备份单个数据库，可以运行以下命令。

```
# mysqldump --opt neutron > /tmp/neutron.sql
```

要列出所有数据库名称，你可以使用 `mysql` 命令行界面。

```
# mysql
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 148482
Server version: 10.5.16-MariaDB MariaDB Server
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| aodh               |
| cinder             |
| glance             |
| gnocchi            |
| heat               |
| information_schema |
| keystone           |
| mysql              |
| neutron            |
| nova               |
| nova_api           |
| nova_cell0         |
| performance_schema |
| placement          |
| test               |
+--------------------+
15 rows in set (0.001 sec)
```

## 分析宿主机/客户机操作系统与实例状态

检查主机和实例等 OpenStack 组件状态的最简单方法是使用 Horizon Web 客户端。云环境最全面的视图位于管理员菜单的概览标签页。如果要查找有关虚拟机管理程序的信息，则需要使用管理员 ➤ 计算 ➤ 虚拟机管理程序下的视图。这两个视图分别如图 10-1 和图 10-2 所示。

![](img/418972_2_En_10_Fig2_HTML.png)

OpenStack 仪表盘截图展示了虚拟机管理程序摘要的导向。

图 10-2

虚拟机管理程序使用率摘要

![](img/418972_2_En_10_Fig1_HTML.png)

一张截图展示了 OpenStack 的网页界面，其中在管理员标签下的主菜单中，选中了概览选项，并解释了使用率摘要。

图 10-1

OpenStack 使用率摘要

通常，用户可以在项目菜单中找到他们的实例。管理员可以在管理员 ➤ 计算 ➤ 实例菜单的实例标签页中查看几乎所有实例。图 10-3 展示了实例页面的示例。

![](img/418972_2_En_10_Fig3_HTML.png)

OpenStack 仪表盘的截图，展示了右侧的实例。

图 10-3

所有实例摘要

当然，你也可以使用命令行获取相同的信息。首先从收集主机的信息开始。你可以使用以下命令获取所有虚拟机管理程序的列表。

```
$ openstack host list
+----------------+-----------+----------+
| Host Name      | Service   | Zone     |
+----------------+-----------+----------+
| rdo.test.local | conductor | internal |
| rdo.test.local | scheduler | internal |
| rdo.test.local | compute   | nova     |
+----------------+-----------+----------+
```

或者

```
$ nova hypervisor-list
+--------------------------------------+---------------------+-------+---------+
| ID                                   | Hypervisor hostname | State | Status  |
+--------------------------------------+---------------------+-------+---------+
| f29a98d2-389d-49b5-8582-dce34b0e89c1 | rdo.test.local      | up    | enabled |
+--------------------------------------+---------------------+-------+---------+
```

如果要获取关于特定主机的更多信息，可以使用 `openstack host show` 命令。

```
$ openstack host show rdo.test.local
+----------------+----------------------------------+-----+-----------+---------+
| Host           | Project                          | CPU | Memory MB | Disk GB |
+----------------+----------------------------------+-----+-----------+---------+
| rdo.test.local | (total)                          |   8 |     32063 |      59 |
| rdo.test.local | (used_now)                       |   2 |      1536 |       2 |
| rdo.test.local | (used_max)                       |   2 |      1024 |       2 |
| rdo.test.local | 9e0c535c2240405b989afa450681df18 |   2 |      1024 |       2 |
+----------------+----------------------------------+-----+-----------+---------+
```

使用 `nova` 命令，你可以获取每个主机上托管的所有实例列表。以下是一个示例。

```
$ nova hypervisor-servers rdo.test.local
+--------------------------------------+-------------------+----------------------------------------+---------------------+
| ID                                   | Name              | Hypervisor ID                         | Hypervisor Hostname |
+--------------------------------------+-------------------+----------------------------------------+---------------------+
| b360f5a5-b528-4f77-bdc7-3676ffcf0dff | instance-00000005 | f29a98d2-389d-49b5-8582-dce34b0e89c1 | rdo.test.local      |
| 51ee0c05-242f-41a5-ba20-b10dc4621fdb | instance-00000006 | f29a98d2-389d-49b5-8582-dce34b0e89c1 | rdo.test.local      |
+--------------------------------------+-------------------+----------------------------------------+---------------------+
```

要打印虚拟机列表，你可以使用 `openstack` 命令。

```
$ openstack server list
+--------------------------------------+-----------------+--------+---------------------+---------------------+---------+
| ID                                   | Name            | Status | Networks             | Image               | Flavor  |
+--------------------------------------+-----------------+--------+---------------------+---------------------+---------+
| 51ee0c05-242f-41a5-ba20-b10dc4621fdb | apressinst_snap | ACTIVE | demo-net=172.16.0.25 | apressinst3_snap    | m1.tiny |
| b360f5a5-b528-4f77-bdc7-3676ffcf0dff | apressinst3     | ACTIVE | demo-net=172.16.0.48 | cirros-0.5.2-x86_64 | m1.tiny |
+--------------------------------------+-----------------+--------+----------------------+---------------------+------------+
```

如果你想要获取关于特定实例的所有信息，请使用以下命令。

```
$ openstack server show apressinst3
+-----------------------------+------------------------------------------+
| Field                       | Value                                    |
+-----------------------------+------------------------------------------+
| OS-DCF:diskConfig           | MANUAL                                   |
| OS-EXT-AZ:availability_zone | nova                                     |
| OS-EXT-STS:power_state      | Running                                  |
| OS-EXT-STS:task_state       | None                                     |
| OS-EXT-STS:vm_state         | active                                   |
| OS-SRV-USG:launched_at      | 2022-07-21T12:25:22.000000               |
| OS-SRV-USG:terminated_at    | None                                     |
| accessIPv4                  |                                          |
| accessIPv6                  |                                          |
| addresses                   | demo-net=172.16.0.48                     |
| config_drive                |                                          |
| created                     | 2022-07-21T12:25:19Z                     |
| flavor                      | m1.tiny (1)                              |
| hostId                      | 1ea0155a80f503a2aad8752d0e77968a5f96a9975c97a6985389a988                 |
| id                          | b360f5a5-b528-4f77-bdc7-3676ffcf0dff     |
| image                       | cirros-0.5.2-x86_64 (7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20)                  |
| key_name                    | apresskey1                               |
| name                        | apressinst3                              |
| progress                    | 0                                        |
| project_id                  | 9e0c535c2240405b989afa450681df18         |
| properties                  |                                          |
| security_groups             | name='apress-sgroup'                     |
| status                      | ACTIVE                                   |
| updated                     | 2022-07-22T07:48:32Z                     |
| user_id                     | a20b5a5995b740ff90034297335b330a         |
| volumes_attached            |                                          |
+-----------------------------+------------------------------------------+
```

## 分析消息服务器

如前所述，几乎所有 OpenStack 服务都会使用消息服务器。目前，OpenStack 最常用的消息服务器是 RabbitMQ。其替代方案包括 Qpid 和 ZeroMQ。为了在 OpenStack 服务之间传输信息，这些服务器使用了 AMQP（高级消息队列协议）。下面我们简要介绍一下 RabbitMQ 的功能。

要检查 RabbitMQ 的状态，可以使用以下命令。

```
# rabbitmqctl status
Status of node rabbit@rdo ...
Runtime
OS PID: 1430
OS: Linux
Uptime (seconds): 20151
Is under maintenance?: false
RabbitMQ version: 3.9.10
Node name: rabbit@rdo
Erlang configuration: Erlang/OTP 24 [erts-12.1.5] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]
Erlang processes: 1656 used, 1048576 limit
Scheduler run queue: 1
Cluster heartbeat timeout (net_ticktime): 60
...
Data directory
Node data directory: /var/lib/rabbitmq/mnesia/rabbit@rdo
Raft data directory: /var/lib/rabbitmq/mnesia/rabbit@rdo/quorum/rabbit@rdo
Config files
* /etc/rabbitmq/rabbitmq.config
Log file(s)
* /var/log/rabbitmq/rabbit@rdo.log
* /var/log/rabbitmq/rabbit@rdo_upgrade.log
* 
Memory
Total memory used: 0.3656 gb
Calculation strategy: rss
Memory high watermark setting: 0.4 of available memory, computed to: 13.4485 gb
...
Free Disk Space
Low free disk space watermark: 0.05 gb
Free disk space: 54.596 gb
Totals
Connection count: 104
Queue count: 116
Virtual host count: 1
Listeners
Interface: [::], port: 25672, protocol: clustering, purpose: inter-node and CLI tool communication
Interface: [::], port: 5672, protocol: amqp, purpose: AMQP 0-9-1 and AMQP 1.0
```

要列出所有用户，请使用以下命令。

```
# rabbitmqctl list_users
Listing users ...
User    tags
Guest   [administrator]
```

正如在这个演示环境中看到的，只有 `guest` 用户拥有管理员权限。所有 OpenStack 服务都使用该特定用户来发送和接收消息。检查是否可以在服务配置文件中找到 RabbitMQ 设置。

```
# grep 'transport_url=rabbit' /etc/glance/glance-api.conf
transport_url=rabbit://guest:guest@192.168.122.10:5672/
# grep 'transport_url=rabbit' /etc/nova/nova.conf
transport_url=rabbit://guest:guest@192.168.122.10:5672/
# grep 'transport_url=rabbit' /etc/cinder/cinder.conf
transport_url=rabbit://guest:guest@192.168.122.10:5672/
# grep 'transport_url=rabbit' /etc/neutron/neutron.conf
transport_url=rabbit://guest:guest@192.168.122.10:5672/
```

这是大多数配置文件的常见部分。要管理和监控 RabbitMQ 服务器，可以启用图形化 Web 控制台。

```
# /usr/lib/rabbitmq/bin/rabbitmq-plugins enable rabbitmq_management
Enabling plugins on node rabbit@rdo:
rabbitmq_management
The following plugins have been configured:
rabbitmq_management
rabbitmq_management_agent
rabbitmq_web_dispatch
Applying plugin configuration to rabbit@rdo...
The following plugins have been enabled:
rabbitmq_management
rabbitmq_management_agent
rabbitmq_web_dispatch
set 3 plugins.
Offline change; changes will take effect at broker restart.
# systemctl restart rabbitmq-server.service
```

然后打开 Web 浏览器，在 RabbitMQ 服务器主机上访问 `http://name-of-server:15672`。控制台的截图如图 10-4 所示。默认登录名是 `guest`，密码也是 `guest`。

![](img/418972_2_En_10_Fig4_HTML.png)

RabbitMQ Web 插件仪表盘的截图展示了概览信息。

**图 10-4** RabbitMQ Web 插件

## 分析网络状态

首先，你可以检查构成 Neutron 服务的进程列表。

```
# pgrep -l neutron
971 neutron-meterin
984 neutron-server
988 neutron-metadat
1731 neutron-l3-agen
1732 neutron-openvsw
1734 neutron-dhcp-ag
1825 neutron-rootwra
2164 neutron-ns-meta
```

或者

```
# pgrep -l neutron
1371 neutron-ovn-met
...
2813 neutron-server:
...
```

具体的进程列表可能有所不同，取决于主机配置和所使用的 SDN 类型。如你所知，Neutron 通过大量代理或插件来工作。在 Horizon 中，这些插件的状态列在“系统信息”视图的“网络代理”选项卡下，如图 10-5 所示。

![](img/418972_2_En_10_Fig5_HTML.png)

OpenStack 仪表盘的截图展示了右侧的系统信息。

**图 10-5** OpenStack Neutron 代理列表

同样的信息也可以通过命令行使用 `neutron` 命令来检索。

```
$ openstack network agent list
+--------------------------------------+----------------------+----------------+-------------------+-------+-------+----------------------------+
| ID                                   | Agent Type           | Host           | Availability Zone | Alive | State | Binary                     |
+--------------------------------------+----------------------+----------------+-------------------+-------+-------+----------------------------+
| 238f88a3-f9c6-5d22-89bb-6b9b8f369d25 | OVN Metadata agent   | rdo.test.local |                   | :-)   | UP    | neutron-ovn-metadata-agent |
| dff0df04-e035-42cc-98a6-d2aee745b9bf | OVN Controller agent | rdo.test.local |                   | :-)   | UP    | ovn-controller             |
+--------------------------------------+----------------------+----------------+-------------------+-------+-------+----------------------------+
```

Neutron 在每个代理和 OVN 的独立目录下都有日志文件。

```
# ls /var/log/neutron/ /var/log/ovn
/var/log/neutron/:
neutron-ovn-metadata-agent.log  server.log
/var/log/ovn:
ovn-controller.log              ovsdb-server-nb.log
ovn-northd.log                  ovsdb-server-sb.log
```

接下来，我们来看看 OpenStack 配置中的虚拟网络部分。同样，你可以在 Horizon 中探索它们，如图 10-6 所示，或者使用命令行。

![OpenStack 仪表盘的截图展示了右侧的系统信息。](img/418972_2_En_10_Fig6_HTML.png)

**图 10-6** OpenStack 网络页面

```
$ openstack network list
+--------------------------------------+----------+--------------------------------------+
| ID                                   | Name     | Subnets                              |
+--------------------------------------+----------+--------------------------------------+
| 5ee4e933-de9b-4bcb-9422-83cc0d276d33 | demo-net | 18736455-80f6-4513-9d81-6cedbfe271fe |
| 5f18929b-70f6-4729-ac05-7bea494b9c5a | ext-net  | d065c027-bb60-4464-9619-7d9754535c5c |
+--------------------------------------+----------+--------------------------------------+
```

你可以点击网络名称来获取特定网络的更多信息。展示这一点的相关截图是图 10-7。如果你更喜欢 CLI，请使用以下命令。

![OpenStack 仪表盘的截图展示了右侧 `ext-net` 网络的子网。](img/418972_2_En_10_Fig7_HTML.png)

**图 10-7** 网络概览详情

```
$ openstack network show demo-net
+---------------------------+--------------------------------------+
| 字段                      | 值                                   |
+---------------------------+--------------------------------------+
| admin_state_up            | UP                                   |
| availability_zone_hints   |                                      |
| availability_zones        |                                      |
| created_at                | 2022-07-17T18:12:02Z                 |
| description               |                                      |
| dns_domain                | None                                 |
| id                        | 5ee4e933-de9b-4bcb-9422-83cc0d276d33 |
| ipv4_address_scope        | None                                 |
| ipv6_address_scope        | None                                 |
| is_default                | None                                 |
| is_vlan_transparent       | None                                 |
| mtu                       | 1442                                 |
| name                      | demo-net                             |
| port_security_enabled     | True                                 |
| project_id                | 9e0c535c2240405b989afa450681df18     |
| provider:network_type     | geneve                               |
| provider:physical_network | None                                 |
| provider:segmentation_id  | 30                                   |
| qos_policy_id             | None                                 |
| revision_number           | 2                                    |
| router:external           | Internal                             |
| segments                  | None                                 |
| shared                    | False                                |
| status                    | ACTIVE                               |
| subnets                   | 18736455-80f6-4513-9d81-6cedbfe271fe |
| tags                      |                                      |
| updated_at                | 2022-07-17T18:14:52Z                 |
+---------------------------+--------------------------------------+
```

在上一条命令中，你可以使用网络名称（本例中为 `demo-net`）或网络 ID。图 10-8 提供了虚拟路由器列表。

![](img/418972_2_En_10_Fig8_HTML.png)

OpenStack 仪表盘截图显示了网络状态。

**图 10-8** OpenStack 路由器

查找路由器列表的相应 CLI 命令是：


```
$ openstack router list
+--------------------------------------+-------------+--------+-------+-----------------------------------+
| ID                                   | 名称        | 状态   | 运行状态| 项目                              |
+--------------------------------------+-------------+--------+-------+-----------------------------------+
| 3daad728-4075-49a4-ad05-3b279de738fa | demo-router | ACTIVE | UP    | 9e0c535c2240405b989afa450681df18  |
+--------------------------------------+-------------+--------+-------+-----------------------------------+
$ openstack router show demo-router
+-------------------------+---------------------------------------------------------------+
| 字段                    | 值                                                            |
+-------------------------+---------------------------------------------------------------+
| admin_state_up          | UP                                                            |
| availability_zone_hints |                                                               |
| availability_zones      |                                                               |
| created_at              | 2022-07-17T18:16:19Z                                          |
| description             |                                                               |
| external_gateway_info   | {"network_id": "5f18929b-70f6-4729-ac05-7bea494b9c5a", "external_fixed_ips": [{"subnet_id": "d065c027-bb60-4464-9619-7d9754535c5c", "ip_address": "192.168.122.208"}], "enable_snat": true}                     |
| flavor_id               | None                                                          |
| id                      | 3daad728-4075-49a4-ad05-3b279de738fa                          |
| interfaces_info         | [{"port_id": "5bcc90fc-9a54-4c91-9e6a-988ac0a4a4a8", "ip_address": "172.16.0.1", "subnet_id": "18736455-80f6-4513-9d81-6cedbfe271fe"}]                      |
| name                    | demo-router                                                   |
| project_id              | 9e0c535c2240405b989afa450681df18                              |
| revision_number         | 3                                                             |
| routes                  |                                                               |
| status                  | ACTIVE                                                        |
| tags                    |                                                               |
| updated_at              | 2022-07-17T18:21:55Z                                          |
+-------------------------+---------------------------------------------------------------+
```

要枚举端口列表，请使用 `openstack port list` 命令。而 `openstack port show` 命令则显示按端口 ID 划分的端口详细信息。

```
$ openstack port list
+--------------------------------------+------+-------------------+--------------------------------------------------------------------------------+--------+
| ID                                   | 名称 | MAC 地址          | 固定 IP 地址                                                                    | 状态   |
+--------------------------------------+------+-------------------+--------------------------------------------------------------------------------+--------+
| 01ea5959-6d71-4761-bb9d-4a7fdada1125 |      | fa:16:3e:37:cc:c8 | ip_address='172.16.0.48', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe'     | DOWN   |
| 29b05750-0c52-4fb2-88c0-f6fc7a87ecb4 |      | fa:16:3e:b6:88:ea | ip_address='172.16.0.2', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe'      | DOWN   |
| 2f0ef8d7-0219-46f8-b874-19b308dc29dd |      | fa:16:3e:24:49:cc |                                                                                | DOWN   |
| 46050c0c-a2cb-4e56-9ad1-639f58e9e32a |      | fa:16:3e:19:3d:f9 | ip_address='172.16.0.25', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe'     | DOWN   |
+--------------------------------------+------+-------------------+--------------------------------------------------------------------------------+--------+
```



| 5bcc90fc-9a54-4c91-9e6a-988ac0a4a4a8 |      | fa:16:3e:2d:7b:4d | ip_address='172.16.0.1', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe'      | ACTIVE |

| 5c2d527f-2230-4ddf-a4cd-27e71683f9aa |      | fa:16:3e:fb:f7:7e | ip_address='192.168.122.215', subnet_id='d065c027-bb60-4464-9619-7d9754535c5c' | N/A    |

| d3838abc-14ec-4025-b808-3fe6e5ace51b |      | fa:16:3e:53:11:2c | ip_address='192.168.122.208', subnet_id='d065c027-bb60-4464-9619-7d9754535c5c' | ACTIVE |

| ed4d0736-827e-4700-9594-41bb775e820f |      | fa:16:3e:18:49:7c | ip_address='192.168.122.213', subnet_id='d065c027-bb60-4464-9619-7d9754535c5c' | N/A    |

+--------------------------------------+------+-------------------+--------------------------------------------------------------------------------+--------+

```
openstack port show 5bcc90fc-9a54-4c91-9e6a-988ac0a4a4a8
```

+-------------------------+-------------------------------------------------------------+

| 字段                    | 值                                                          |

+-------------------------+-------------------------------------------------------------+

| admin_state_up          | UP                                                          |

| allowed_address_pairs   |                                                             |

| binding_host_id         |                                                             |

| binding_profile         |                                                             |

| binding_vif_details     |                                                             |

| binding_vif_type        | unbound                                                     |

| binding_vnic_type       | normal                                                      |

| created_at              | 2022-07-17T18:17:36Z                                        |

| data_plane_status       | None                                                        |

| description             |                                                             |

| device_id               | 3daad728-4075-49a4-ad05-3b279de738fa                        |

| device_owner            | network:router_interface                                    |

| device_profile          | None                                                        |

| dns_assignment          | None                                                        |

| dns_domain              | None                                                        |

| dns_name                | None                                                        |

| extra_dhcp_opts         |                                                             |

| fixed_ips               | ip_address='172.16.0.1', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe'                                          |

| id                      | 5bcc90fc-9a54-4c91-9e6a-988ac0a4a4a8                        |

| ip_allocation           | None                                                        |

| mac_address             | fa:16:3e:2d:7b:4d                                           |

| name                    |                                                             |

| network_id              | 5ee4e933-de9b-4bcb-9422-83cc0d276d33                        |

| numa_affinity_policy    | None                                                        |

| port_security_enabled   | False                                                       |

| project_id              | 9e0c535c2240405b989afa450681df18                            |

| propagate_uplink_status | None                                                        |

| qos_network_policy_id   | None                                                        |

| qos_policy_id           | None                                                        |

| resource_request        | None                                                        |

| revision_number         | 3                                                           |


| security_group_ids      |                                                             |

| status                  | ACTIVE                                                      |

| tags                    |                                                             |

| trunk_details           | None                                                        |

| updated_at              | 2022-07-17T18:17:37Z                                        |

+-------------------------+-------------------------------------------------------------+

```

> **注意**
>
> 在实际网络问题的排查和故障处理中，`plotnetcfg` 工具非常有用。它能生成网络配置图，并借助 `dot` 工具进行可视化。更多信息请访问项目网站（[`https://github.com/jbenc/plotnetcfg`](https://github.com/jbenc/plotnetcfg)）。

**网络拓扑**选项卡可能是查看项目级网络概览的最佳位置。图 10-9 展示了该页面提供的信息示例。

![OpenStack 仪表盘截图中右侧显示了相关图表。](img/418972_2_En_10_Fig9_HTML.png)

**图 10-9** — 项目网络拓扑选项卡
```

## 剖析 OpenStack 环境

所有 OpenStack 服务均以 GNU/Linux 守护进程的形式部署。这些服务中，一部分表现为单个守护进程，另一部分则由两个或多个服务组成。查看服务状态的最佳位置是“管理员”菜单上的“系统信息”选项卡，如图 10-10 所示。

![](img/418972_2_En_10_Fig10_HTML.png)

一张展示系统信息的 OpenStack 仪表盘截图。

图 10-10

OpenStack 服务信息

所有服务的信息和状态都会显示出来。对于基于 CentOS Stream 的演示环境，若要通过命令行实现相同操作，可以使用 `systemctl` 命令。

```
# systemctl | grep openstack
openstack-aodh-evaluator.service               loaded active running   OpenStack Alarm evaluator service
openstack-aodh-listener.service                loaded active running   OpenStack Alarm listener service
openstack-aodh-notifier.service                loaded active running   OpenStack Alarm notifier service
openstack-ceilometer-notification.service                                           loaded active running   OpenStack ceilometer notification agent
openstack-ceilometer-polling.service           loaded active running   OpenStack ceilometer polling agent
openstack-cinder-api.service                   loaded active running   OpenStack Cinder API Server
...
```

在 Horizon Web 客户端中，你也可以在“系统信息”选项卡的独立子选项卡下，查看计算服务和块存储服务的状态。相关示例如图 10-11 和图 10-12 所示。

![](img/418972_2_En_10_Fig12_HTML.png)

一张展示系统信息的 OpenStack 仪表盘截图。

图 10-12

OpenStack 块存储服务

![](img/418972_2_En_10_Fig11_HTML.png)

一张展示系统信息的 OpenStack 仪表盘截图。

图 10-11

OpenStack 计算服务

## 总结

排错这一主题内容庞大，远超单个章节甚至单本书籍所能涵盖的范围。扎实的 GNU/Linux 知识是必需的。过去，排错是考试中的一个独立主题。总体而言，你仍然需要掌握排错技能，因为它是考试的一部分。