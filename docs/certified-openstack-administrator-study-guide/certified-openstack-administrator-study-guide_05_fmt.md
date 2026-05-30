# 6. OpenStack 网络

本章涵盖了认证 OpenStack 管理员考试要求的 30%。它是本书中最重要的主题之一。如果没有扎实的网络组件知识，你将无法完成大部分考试任务。

## Neutron 的架构与组件

Neutron 是最复杂的 OpenStack 服务之一。让我们先来了解一下它的架构和基本概念。图 6-1 展示了 OpenStack 网络服务中的对象。

![](img/418972_2_En_6_Fig1_HTML.jpg)

图 6-1 — OpenStack 网络服务中的逻辑对象

下面介绍最重要的组件。

*   **租户网络**是一种提供实体间连接的虚拟网络。网络由子网组成，每个子网是一个 IP 网络的逻辑细分。子网可以是私有的，也可以是公有的。虚拟机可以通过公有子网访问外部世界。如果虚拟机仅连接到私有子网，那么只有该网络中的其他虚拟机才能访问它。只有拥有管理员角色的用户才能创建公有网络。

*   **路由器**是一种虚拟网络设备，用于在不同网络之间传递网络流量。一个路由器可以有一个网关和多个连接的子网。

*   **安全组**是一组可以应用于一台或多台虚拟机的入站和出站防火墙规则。可以在运行时更改安全组。

*   **浮动 IP 地址**是一个可以与虚拟机关联的 IP 地址，这样实例每次启动时都会从公有网络获得相同的 IP。

*   **端口**是 OpenStack 网络服务内的一个虚拟网络端口。它是子网与 vNIC 或虚拟路由器之间的连接点。

*   **vNIC（虚拟网络接口卡）**或 **VIF（虚拟网络接口）**是插入网络端口的接口。

让我们通过进一步了解 Neutron 架构来继续探讨（见图 6-2）。

![](img/418972_2_En_6_Fig2_HTML.jpg)

图 6-2 — Neutron 架构（OVS 示例）

来自 `docs.openstack.org` 的上游文档定义了多种类型的 OpenStack 节点。Neutron 通常分布于其中三类节点上。API 服务通常存在于控制节点。Open vSwitch 和客户端 Neutron 代理通常在虚拟机监控程序或计算节点上启动。而 OpenStack 网络服务的所有服务端组件则在网络节点上工作，这些节点可以作为通往外部网络的网关。

Neutron 由多个作为标准 GNU/Linux 守护进程实现的服务组成。

*   `neutron-server` 是 Neutron 的主要服务。它接收 API 请求并通过消息总线路由到 OpenStack 网络插件以执行操作。

*   `neutron-openvswitch-agent` 接收来自 `neutron-server` 的命令，并将其发送到 Open vSwitch（OVS）执行。`neutron-openvswitch-agent` 使用本地 GNU/Linux 命令进行 OVS 管理。

*   `neutron-l3-agent` 使用标准的 GNU/Linux 技术（如 Linux 路由和网络命名空间）提供路由和网络地址转换（NAT）。

*   `neutron-dhcp-agent` 管理 `dnsmasq` 服务，这是一种轻量级的动态主机配置协议（DHCP）和缓存 DNS 服务器。此外，`neutron-dhcp-agent` 还为元数据服务器启动代理。

*   `neutron-metadata-agent` 允许实例获取诸如主机名、SSH 密钥等信息。虚拟机可以在启动时请求像 `http://169.254.169.254` 这样的 HTTP 协议信息。这通常通过诸如 `cloud-init`（`https://launchpad.net/cloud-init`）之类的脚本完成。该代理充当 `nova-api` 的代理以检索元数据。

Neutron 也使用 Open vSwitch。其配置将在本章下一节中讨论。一些现代的 OpenStack 发行版已迁移到使用开放虚拟网络（OVN）而非 OVS。OVN 包含 DHCP 服务、L3 路由和 NAT。它用 OVN ML2 驱动程序取代了 OVS ML2 驱动程序和 Neutron 代理。OVN 完全不需要使用 Neutron 代理。在启用了 OVN 的 OpenStack 中，`ovn-controller` 服务实现了所有功能。与 ML2/OVS 相比仍存在一些差距（请参见 `https://docs.openstack.org/neutron/yoga/ovn/gaps.xhtml`）。请注意，当前的 OpenStack 安装指南仍指向 OVS，但如果你安装最新版本的 DevStack 或 PackStack，你会得到 OVN。

你不会在考试中测试这些知识。你可以直接跳到“管理网络资源”部分。从考试的角度来看，你的体验应该是相同的。

表 6-1 列出了每类节点（计算、网络或控制）上启动的服务以及它们配置文件的存放位置。

表 6-1 — OpenStack Neutron 服务及其部署位置

| 服务 | 节点类型 | 配置文件 |
| --- | --- | --- |
| `neutron-service` | 控制节点 | `/etc/neutron/neutron.conf` |
| `neutron-openvswitch-agent` | 网络节点和计算节点 | `/etc/neutron/plugins/ml2/openvswitch_agent.ini` |
| `neutron-l3-agent` | 网络节点 | `/etc/neutron/l3_agent.ini` |
| `neutron-dhcp-agent` | 网络节点 | `/etc/neutron/dhcp_agent.ini` |
| `neutron-metadata-agent` | 网络节点 | `/etc/neutron/metadata_agent.ini` |
| 模块化第 2 层代理（不作为守护进程运行） | 网络节点 | `/etc/neutron/plugins/ml2/ml2_conf.ini` 和 `/etc/neutron/plugin.ini`（到 `ml2_conf.ini` 的符号链接） |

## Open vSwitch 架构解析

`OVS` 是 OpenStack 云环境中网络功能的重要组成部分。`OVS` 的官方网站（包含文档和源代码）为 [`https://www.openvswitch.org/`](https://www.openvswitch.org/)。`Open vSwitch` 并非 OpenStack 项目的组成部分，但大多数 OpenStack 云实现中都使用了 `OVS`。它还被集成到许多其他虚拟化管理系统中，包括 OpenQRM、OpenNebula 和 oVirt。`Open vSwitch` 支持 `OpenFlow`、`GRE`、`VLAN`、`VXLAN`、`NetFlow`、`sFlow`、`SPAN`、`RSPAN` 和 `LACP` 等协议。它可以在中心控制器管理的分布式配置中运行。

`Open vSwitch` 本身由以下几个组件构成：

*   `openswitch_mod.ko` 是一个 GNU/Linux 内核模块，在硬件交换机中扮演 `ASIC`（专用集成电路）的角色。此模块是流量处理引擎。

*   `ovs-vswitchd` 是一个守护进程，负责数据传输的管理和逻辑处理。

*   `ovsdb-server` 是一个用于内部数据库的守护进程。它还为一个或多个 `Open vSwitch` 数据库（`OVSDBs`）提供 `RPC`（远程过程调用）接口。

在考试时，您可能不需要管理 `Open vSwitch`，但掌握相关命令会很有帮助。我们来看一些使用 `ovs-vsctl` 管理工具与 `OVS` 交互的示例。首先，检查 `Open vSwitch` 的版本。

```
# ovs-vsctl -V
ovs-vsctl (Open vSwitch) 2.4.0
编译于 2015 年 10 月 7 日 18:01:06
数据库模式 7.12.1
```

您可以通过以下命令创建新的网桥并删除它。

```
# ovs-vsctl add-br br-new
# ovs-vsctl del-br br-new
```

向网桥添加或从其移除物理接口的操作类似。

```
# ovs-vsctl add-port br-ex enp0s3
# ovs-vsctl del-port br-ex enp0s3
```

最有趣的命令是 `ovs-vsctl show`。以下输出来自一个包含三个节点的实验环境。

# ovs-vsctl show
```
22a0e0a2-7ac2-493a-9398-65e5683835e9
网桥 br-int
故障模式: 安全
端口 br-int
接口 br-int
类型: internal
端口 "tap7fd27c60-32"
标签: 1
接口 "tap7fd27c60-32"
类型: internal
端口 patch-tun
接口 patch-tun
类型: patch
选项: {peer=patch-int}
端口 int-br-ex
接口 int-br-ex
类型: patch
选项: {peer=phy-br-ex}
端口 "qr-8d2a382b-01"
标签: 1
接口 "qr-8d2a382b-01"
类型: internal
网桥 br-ex
端口 "eth1"
接口 "eth1"
端口 br-ex
接口 br-ex
类型: internal
端口 "qg-dbd535f0-05"
接口 "qg-dbd535f0-05"
类型: internal
端口 phy-br-ex
接口 phy-br-ex
类型: patch
选项: {peer=int-br-ex}
网桥 br-tun
故障模式: 安全
端口 "gre-c0a87ad2"
接口 "gre-c0a87ad2"
类型: gre
选项: {df_default="true", in_key=flow, local_ip="10.0.2.15", out_key=flow, remote_ip="10.0.2.20"}
端口 br-tun
接口 br-tun
类型: internal
端口 patch-int
接口 patch-int
类型: patch
选项: {peer=patch-tun}
端口 "gre-c0a87ad7"
接口 "gre-c0a87ad7"
类型: gre
选项: {df_default="true", in_key=flow, local_ip="10.0.2.15", out_key=flow, remote_ip="10.0.2.30"}
ovs_version: "2.4.0"
```

如您所见，存在三个网桥。

- `br-int` 是集成网桥。每个节点上都有一个。此网桥充当虚拟交换机，所有来自虚拟机的虚拟网卡都连接至此。`OVS Neutron` 代理会自动创建集成网桥。

- `br-ex` 是用于与外部网络互连的外部网桥。在我们的示例中，物理接口 `eth1` 连接到此网桥。

- `br-tun` 是隧道网桥。它是一个类似于 `br-int` 的虚拟交换机。它连接 `GRE` 和 `VXLAN` 隧道的端点。正如我们示例中所示，它连接了 IP 地址为 `10.0.2.15` 的节点以及另外两个 IP 分别为 `10.0.2.20` 和 `10.0.2.30` 的节点。在我们的示例中，使用了 `GRE` 隧道。

以下是一个来自 `neutron-openvswitch-agent` 配置文件的代码示例。

```
# grep -o '^[^#]*' /etc/neutron/plugins/ml2/openvswitch_agent.ini
[DEFAULT]
[agent]
tunnel_types =vxlan,gre
vxlan_udp_port = 4789
l2_population = False
drop_flows_on_start = False
[ovs]
integration_bridge = br-int
tunnel_bridge = br-tun
local_ip = 10.0.2.15
enable_tunneling=True
[securitygroup]
firewall_driver = neutron.agent.linux.iptables_firewall.OVSHybridIptablesFirewallDriver
```

第 5 章中的提示解释了如何在 `grep` 命令中使用 `RegEx`。

## 开放式虚拟网络（OVN）

`OVN` 是由 `Open vSwitch` 团队发起的一个开源项目。`Open vSwitch`（`OVS`）从 2.5 版本开始内置了 `OVN`。自 2.13 版本起，`OVN` 作为一个独立项目发布。

它不再使用 `Neutron` 代理，而是通过 `ovn-controller` 和 `OVS` 流表来支持所有功能。

`OVN` 北向（`NB`）数据库存储从 `OVN ML2` 插件获取的逻辑配置。该插件运行在控制节点上，并监听 `6641/TCP` 端口。

北向服务将北向数据库中的逻辑网络配置转换为逻辑路径流表。`ovn-northd` 服务将逻辑路径流表填充到 `OVN` 南向数据库中。该服务运行在控制节点上。

南向（`SB`）数据库监听 `6642/TCP` 端口。`ovn-controller` 连接南向数据库以控制和监控网络流量。该服务运行在所有计算节点上。

`OVN` 元数据代理运行 `HAProxy` 实例。这些实例负责管理 `HAProxy` 实例、`OVS` 接口和命名空间。它运行在所有计算节点上。

`OpenFlow` 协议配置 `Open vSwitch` 并定义网络流量走向。`OpenFlow` 可以动态重写流表，从而根据需要添加或移除网络功能。

表格 6-2 对比了使用 `OVS` 的 `ML2` 与 `OVN` 之间的一些差异。

**表 6-2 OVS 与 OVN 的差异**

| 功能区域 | OVS | OVN |
| --- | --- | --- |
| DHCP 服务 | 由每个 `dhcp-xxx` 命名空间中的 `dnsmasq` 服务提供 | `ovn-controller` 提供的 `OpenFlow` 规则 |
| 数据平面高可用性 | 通过创建 `qrourer` 命名空间实现 | `ovn-controller` 提供的 `OpenFlow` 规则 |
| 通信机制 | `RabbitMQ` 消息代理 | `Ovsdb` 协议 |
| 数据平面组件 | `Veth`、`iptables`、命名空间 | `OpenFlow` 规则 |
| 元数据服务 | 控制节点上的 `DHCP` 命名空间 | 计算节点上的 `Ovnmeta-xxx` 命名空间 |

```
$ openstack network agent list
+--------------------------------------+----------------------+----------------+-------+-------+----------------------------+
| ID                                   | Agent Type           | Host           | Alive | State | Binary                |
+--------------------------------------+----------------------+----------------+-------+-------+----------------------------+
| dff0df04-e035-42cc-98a6-d2aee745b9bf | OVN Controller agent | rdo.test.local | :-)   | UP    | ovn-controller             |
| 238f88a3-f9c6-5d22-89bb-6b9b8f369d25 | OVN Metadata agent   | rdo.test.local | :-)   | UP    | neutron-ovn-metadata-agent |
+--------------------------------------+----------------------+----------------+-------+-------+----------------------------+
$ openstack network agent list
+------+--------------------+------------------------+---------+-------+-------+---------------------------+
| ID   | Agent Type         | Host                   | Av Zone | Alive | State | Binary                   |
+------+--------------------+------------------------+---------+-------+-------+---------------------------+
| 02.. | Metadata agent     | network.test.local     | None    | :-)   | UP    | neutron-metadata-agent    |
| 25.. | Open vSwitch agent | network.test.local     | None    | :-)   | UP    | neutron-openvswitch-agent |
| 40.. | L3 agent           | network.test.local     | nova    | :-)   | UP    | neutron-l3-agent          |
| 59.. | DHCP agent         | network.test.local     | nova    | :-)   | UP    | neutron-dhcp-agent        |
+------+--------------------+------------------------+---------+-------+-------+---------------------------+
```

## 管理网络资源

现在，我们逐步介绍为将实例连接到外部世界所需创建的所有必要网络资源。为此，你可以使用 `openstack` 或 `neutron` 命令。这两个命令都内置了帮助信息。请注意，`Neutron CLI` 已被弃用，并将在后续的 `OpenStack` 版本中移除。本书仅使用 `OpenStack CLI`。首先，我们创建一个扁平外部网络。执行此操作前，你需要拥有管理员角色。

```
$ source keystonerc_demo
$ openstack network create  --share --external --provider-physical-network provider --provider-network-type flat ext-net
+---------------------------+--------------------------------------+
| Field                     | Value                           |
+---------------------------+--------------------------------------+
| admin_state_up            | UP                              |
| availability_zone_hints   |                                     |
| availability_zones        |                                   |
| created_at                | 2022-07-17T17:43:17Z                 |
| description               |                                  |
| dns_domain                | None                                 |
| id                        | 5f18929b-70f6-4729-ac05-7bea494b9c5a |
| ipv4_address_scope        | None                                 |
| ipv6_address_scope        | None                                 |
| is_default                | False                                |
| is_vlan_transparent       | None                               |
| mtu                       | 1500                            |
| name                      | ext-net                          |
| port_security_enabled     | True                                |
| project_id                | 27cdeded89d24fb49c11030b8cc87f15     |
| provider:network_type     | flat                                |
| provider:physical_network | provider                             |
| provider:segmentation_id  | None                                 |
| qos_policy_id             | None                              |
| revision_number           | 1                                   |
| router:external           | External                          |
| segments                  | None                          |
| shared                    | True                           |
| status                    | ACTIVE                          |
| subnets                   |                                      |
| tags                      |                              |
| updated_at                | 2022-07-17T17:43:17Z                 |
+---------------------------+--------------------------------------+
```

**提示**

如果你无法创建类型为 `flat` 的网络，请将 `flat` 添加到 `/etc/neutron/plugins/ml2/ml2_conf.ini` 配置文件中的 `type_drivers` 选项里。更改后，你需要重启 `Neutron` 服务。

下一步是为该网络创建一个子网。这是一个现有的外部网络。你需要为此网络禁用 `DHCP`。

```shell
$ openstack subnet create --network ext-net --no-dhcp --allocation-pool start=192.168.122.200,end=192.168.122.220 --gateway 192.168.122.1 --subnet-range 192.168.122.0/24 ext-subnet
+----------------------+--------------------------------------+
| Field                | Value                                |
+----------------------+--------------------------------------+
| allocation_pools     | 192.168.122.200-192.168.122.220      |
| cidr                 | 192.168.122.0/24                   |
| created_at           | 2022-07-17T17:56:32Z              |
| description          |                                  |
| dns_nameservers      |                                     |
| dns_publish_fixed_ip | None                                 |
| enable_dhcp          | False                               |
| gateway_ip           | 192.168.122.1                       |
| host_routes          |                                  |
| id                   | d065c027-bb60-4464-9619-7d9754535c5c |
| ip_version           | 4                                   |
| ipv6_address_mode    | None                                 |
| ipv6_ra_mode         | None                              |
| name                 | ext-subnet                      |
| network_id           | 5f18929b-70f6-4729-ac05-7bea494b9c5a |
| project_id           | 27cdeded89d24fb49c11030b8cc87f15     |
| revision_number      | 0                                    |
| segment_id           | None                                 |
| service_types        |                                   |
| subnetpool_id        | None                                 |
| tags                 |                                    |
| updated_at           | 2022-07-17T17:56:32Z              |
+----------------------+--------------------------------------+
```

如果你使用 Horizon 创建网络和子网，请转到 **项目** ➤ **网络** ➤ **网络**，然后点击 **创建网络** 按钮。随后你将看到如图 6-3 所示的窗口。点击 **下一步** 按钮，进入 **子网** 选项卡。

![img/418972_2_En_6_Fig3_HTML.png](img/418972_2_En_6_Fig3_HTML.png)

一张展示创建网络流程的截图。

**图 6-3** Horizon 中的网络创建对话框

现在可以检查已完成的工作了。首先，让我们查看所有网络的列表。

```shell
$ openstack network list
+--------------------------------------+---------+--------------------------------------+
| ID                                   | Name    | Subnets                             |
+--------------------------------------+---------+--------------------------------------+
| 5f18929b-70f6-4729-ac05-7bea494b9c5a | ext-net | d065c027-bb60-4464-9619-7d9754535c5c |
+--------------------------------------+---------+--------------------------------------+
```

然后，你可能想要查看 `ext-net` 的详细信息。

```shell
$ openstack network show ext-net
+---------------------------+--------------------------------------+
| Field                     | Value                           |
+---------------------------+--------------------------------------+
| admin_state_up            | UP                              |
| availability_zone_hints   |                                     |
| availability_zones        |                                   |
| created_at                | 2022-07-17T17:43:17Z                 |
| description               |                                  |
| dns_domain                | None                                 |
| id                        | 5f18929b-70f6-4729-ac05-7bea494b9c5a |
| ipv4_address_scope        | None                                 |
| ipv6_address_scope        | None                                 |
| is_default                | False                                |
| is_vlan_transparent       | None                               |
| mtu                       | 1500                            |
| name                      | ext-net                          |
| port_security_enabled     | True                                |
| project_id                | 27cdeded89d24fb49c11030b8cc87f15     |
| provider:network_type     | flat                                |
| provider:physical_network | provider                             |
| provider:segmentation_id  | None                                 |
| qos_policy_id             | None                              |
| revision_number           | 2                                   |
| router:external           | External                          |
| segments                  | None                          |
| shared                    | True                           |
| status                    | ACTIVE                          |
| subnets                   | d065c027-bb60-4464-9619-7d9754535c5c |
| tags                      |                              |
| updated_at                | 2022-07-17T17:56:32Z                 |
+---------------------------+--------------------------------------+
```

Horizon 中对应的网络界面如图 6-4 所示。

![img/418972_2_En_6_Fig4_HTML.png](img/418972_2_En_6_Fig4_HTML.png)

一张 OpenStack 仪表盘截图，展示 `ext-net` 网络的概览。

**图 6-4** Horizon 中所选网络的属性

剩余的工作你可以作为 demo 项目下的 demo 用户来完成。唯一需要管理员角色的操作是当你将网络命名为外部网络时。现在让我们创建租户网络。

```bash
$ source keystonerc_demo
$ openstack network create demo-net
+---------------------------+--------------------------------------+
| Field                     | Value                                |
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
| is_default                | False                                |
| is_vlan_transparent       | None                                 |
| mtu                       | 1442                                 |
| name                      | demo-net                             |
| port_security_enabled     | True                                 |
| project_id                | 9e0c535c2240405b989afa450681df18     |
| provider:network_type     | None                                 |
| provider:physical_network | None                                 |
| provider:segmentation_id  | None                                 |
| qos_policy_id             | None                                 |
| revision_number           | 1                                    |
| router:external           | Internal                             |
| segments                  | None                                 |
| shared                    | False                                |
| status                    | ACTIVE                               |
| subnets                   |                                      |
| tags                      |                                      |
| updated_at                | 2022-07-17T18:12:02Z                 |
+---------------------------+--------------------------------------+
```

你还需要为你的网络创建一个子网。

```bash
$ openstack subnet create --network demo-net --gateway 172.16.0.1 --subnet-range 172.16.0.0/24 demo-subnet
+----------------------+--------------------------------------+
| Field                | Value                                |
+----------------------+--------------------------------------+
| allocation_pools     | 172.16.0.2-172.16.0.254             |
| cidr                 | 172.16.0.0/24                       |
| created_at           | 2022-07-17T18:14:52Z                |
| description          |                                      |
| dns_nameservers      |                                      |
| dns_publish_fixed_ip | None                                 |
| enable_dhcp          | True                                 |
| gateway_ip           | 172.16.0.1                          |
| host_routes          |                                      |
| id                   | 18736455-80f6-4513-9d81-6cedbfe271fe |
| ip_version           | 4                                    |
| ipv6_address_mode    | None                                 |
| ipv6_ra_mode         | None                                 |
| name                 | demo-subnet                          |
| network_id           | 5ee4e933-de9b-4bcb-9422-83cc0d276d33 |
| project_id           | 9e0c535c2240405b989afa450681df18     |
| revision_number      | 0                                    |
| segment_id           | None                                 |
| service_types        |                                      |
| subnetpool_id        | None                                 |
| tags                 |                                      |
| updated_at           | 2022-07-17T18:14:52Z                |
+----------------------+--------------------------------------+
```

然后，你需要创建一个虚拟路由器来路由流量。

```bash
$ openstack router create demo-router
+-------------------------+--------------------------------------+
| Field                   | Value                                |
+-------------------------+--------------------------------------+
| admin_state_up          | UP                                   |
| availability_zone_hints |                                      |
| availability_zones      |                                      |
| created_at              | 2022-07-17T18:16:19Z                |
| description             |                                      |
| external_gateway_info   | null                                 |
| flavor_id               | None                                 |
| id                      | 3daad728-4075-49a4-ad05-3b279de738fa |
| name                    | demo-router                          |
| project_id              | 9e0c535c2240405b989afa450681df18     |
| revision_number         | 0                                    |
| routes                  |                                      |
| status                  | ACTIVE                               |
| tags                    |                                      |
| updated_at              | 2022-07-17T18:16:19Z                |
+-------------------------+--------------------------------------+
```

现在，将路由器与租户子网的一侧连接起来。

```bash
$ openstack router add subnet demo-router demo-subnet
```

在另一侧，你需要将`ext-net`设置为路由器的网关。

```bash
$ openstack router set --external-gateway ext-net demo-router
```

你可以在 Horizon 中通过导航至项目 ➤ 网络 ➤ 路由器选项卡来创建虚拟路由器。如图 6-5 所示。

![一个 OpenStack 仪表盘截图，展示了 demo-router 的概览信息。](img/418972_2_En_6_Fig5_HTML.png)

**图 6-5** Horizon 中虚拟路由器的属性

现在，你可以检查所有端口。请记住，端口是子网与 vNIC（或虚拟路由器）之间的连接。

```bash
$ source keystonerc_admin
$ openstack port list
+--------------------------------------+------+-------------------+----------------------------------------+--------+
| ID                                   | Name | MAC Address       | Fixed IP Addresses                     | Status |
+--------------------------------------+------+-------------------+----------------------------------------+--------+
| 29b05750-0c52-4fb2-88c0-f6fc7a87ecb4 |      | fa:16:3e:b6:88:ea | ip_address='172.16.0.2', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe' | DOWN   |
| 2f0ef8d7-0219-46f8-b874-19b308dc29dd |      | fa:16:3e:24:49:cc |                                         | DOWN   |
| 5bcc90fc-9a54-4c91-9e6a-988ac0a4a4a8 |      | fa:16:3e:2d:7b:4d | ip_address='172.16.0.1', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe' | ACTIVE |
| d3838abc-14ec-4025-b808-3fe6e5ace51b |      | fa:16:3e:53:11:2c | ip_address='192.168.122.208', subnet_id='d065c027-bb60-4464-9619-7d9754535c5c' | ACTIVE |
+--------------------------------------+------+-------------------+----------------------------------------+--------+
```

然后，你可以获取任意选定端口的详细信息。

`openstack port show 5bcc90fc-9a54-4c91-9e6a-988ac0a4a4a8`

```
+-------------------------+-----------------------------------------------+
| 字段                    | 值                                            |
+-------------------------+-----------------------------------------------+
| admin_state_up          | UP                                            |
| allowed_address_pairs   |                                                |
| binding_host_id         |                                                |
| binding_profile         |                                                |
| binding_vif_details     |                                                |
| binding_vif_type        | unbound                                       |
| binding_vnic_type       | normal                                        |
| created_at              | 2022-07-17T18:17:36Z                          |
| data_plane_status       | None                                          |
| description             |                                                |
| device_id               | 3daad728-4075-49a4-ad05-3b279de738fa          |
| device_owner            | network:router_interface                      |
| device_profile          | None                                          |
| dns_assignment          | None                                          |
| dns_domain              | None                                          |
| dns_name                | None                                          |
| extra_dhcp_opts         |                                                |
| fixed_ips               | ip_address='172.16.0.1', subnet_id='18736455-80f6-4513-9d81-6cedbfe271fe' |
| id                      | 5bcc90fc-9a54-4c91-9e6a-988ac0a4a4a8          |
| ip_allocation           | None                                          |
| mac_address             | fa:16:3e:2d:7b:4d                             |
| name                    |                                                |
| network_id              | 5ee4e933-de9b-4bcb-9422-83cc0d276d33          |
| numa_affinity_policy    | None                                          |
| port_security_enabled   | False                                         |
| project_id              | 9e0c535c2240405b989afa450681df18              |
| propagate_uplink_status | None                                          |
| qos_network_policy_id   | None                                          |
| qos_policy_id           | None                                          |
| resource_request        | None                                          |
| revision_number         | 3                                             |
| security_group_ids      |                                                |
| status                  | ACTIVE                                        |
| tags                    |                                                |
| trunk_details           | None                                          |
| updated_at              | 2022-07-17T18:17:37Z                          |
+-------------------------+-----------------------------------------------+
```

此时，您可以启动实例，并通过导航至**项目 ➤ 网络 ➤ 网络拓扑**来查看已配置网络的整体情况，如图 6-6 所示。

![](img/418972_2_En_6_Fig6_HTML.png)

这是一张 OpenStack 仪表盘的截图，右侧展示了网络拓扑。

**图 6-6**  

Horizon 中的网络拓扑选项卡

目前，您只缺少一个部分。租户网络内的实例可以相互连接，但没有任何实例能够连接到外部网络。您需要从`ext-net`为虚拟机添加一个浮动 IP。

首先，让我们创建浮动 IP。浮动 IP 数量的默认配额是 10 个，任何拥有管理员权限的人都可以调整这个配额。

```
$ openstack floating ip create ext-net
+---------------------+--------------------------------------+
| 字段                | 值                                   |
+---------------------+--------------------------------------+
| created_at          | 2022-07-17T18:35:34Z                 |
| description         |                                      |
| dns_domain          |                                      |
| dns_name            |                                      |
| fixed_ip_address    | None                                 |
| floating_ip_address | 192.168.122.215                      |
| floating_network_id | 5f18929b-70f6-4729-ac05-7bea494b9c5a |
| id                  | e41419bf-7642-4cc5-9569-cd7d546e0f62 |
| name                | 192.168.122.215                      |
| port_details        | None                                 |
| port_id             | None                                 |
| project_id          | 9e0c535c2240405b989afa450681df18     |
| qos_policy_id       | None                                 |
| revision_number     | 0                                    |
| router_id           | None                                 |
| status              | DOWN                                 |
| subnet_id           | None                                 |
| tags                | []                                   |
| updated_at          | 2022-07-17T18:35:34Z                 |
+---------------------+--------------------------------------+
```

花点时间从输出中找到新浮动 IP 的地址。您很快就会用到这个 IP。接下来，确定虚拟机当前关联的是哪个 IP。

```
$ openstack server list
+--------------------------------------+-------------+--------+-----------------------+--------------------------+---------+
| ID                                   | 名称        | 状态   | 网络                  | 镜像                     | 规格    |
+--------------------------------------+-------------+--------+-----------------------+--------------------------+---------+
| f6fda94b-a6d2-43cc-8e93-18a538759a22 | apressinst1 | ACTIVE | demo-net=172.16.0.224 | N/A (从卷启动)           | m1.tiny |
+--------------------------------------+-------------+--------+-----------------------+--------------------------+---------+
```

现在，您可以将浮动 IP 关联到服务器。

```
$ openstack server add floating ip apressinst1 192.168.122.215
```

让我们确认虚拟机已获取到新的 IP。以下显示了第二个外部 IP 和虚拟机属性。

```
$ openstack server list
+--------------------------------------+-------------+--------+----------------------------------------+--------------------------+----------+
| ID                                   | 名称        | 状态   | 网络                                   | 镜像                     | 规格     |
+--------------------------------------+-------------+--------+----------------------------------------+--------------------------+----------+
| f6fda94b-a6d2-43cc-8e93-18a538759a22 | apressinst1 | ACTIVE | demo-net=172.16.0.224, 192.168.122.215 | N/A (从卷启动)           | m1.tiny  |
+--------------------------------------+-------------+--------+----------------------------------------+--------------------------+----------+
```

您可以通过导航至 **项目 ➤ 网络 ➤ 浮动 IP** 在 Horizon 中查找浮动 IP 的相关信息（见图 6-7）。

![](img/418972_2_En_6_Fig7_HTML.png)

这是一张 OpenStack 仪表盘的截图，右侧展示了浮动 IP 地址。

**图 6-7**  

Horizon 中的浮动 IP 选项卡

## 管理项目安全组规则

安全组是能够过滤虚拟机入站和出站流量的防火墙规则。在 OVS 中，它们通过 ML2 配合 `iptables` 规则来实现。`iptables` 规则只能使用 Linux 桥接应用，并通过 tap 设备连接到内核。OVN 使用 `conntrack` 模块来实现这些规则。同样，从用户视角和考试视角来看，两者并无差异。要创建安全组，请使用以下命令。

```
$ openstack security group create apress-sgroup
+-----------------+-------------------------------------------------------+
| Field           | Value                                                |
+-----------------+-------------------------------------------------------+
| created_at      | 2022-07-18T09:05:16Z                                  |
| description     | apress-sgroup                                         |
| id              | 7ec1083a-05c9-4df9-8b8e-941f0718e7b8                                                                       |
| name            | apress-sgroup                                         |
| project_id      | 27cdeded89d24fb49c11030b8cc87f15                                                      |
| revision_number | 1                               |
| rules           | created_at='2022-07-18T09:05:16Z', direction='egress', ethertype='IPv4', id='4a5c9c50-e8f2-4196-8d20-bf66435de42e', standard_attr_id='47', tenant_id='27cdeded89d24fb49c11030b8cc87f15', updated_at='2022-07-18T09:05:16Z'                                             |
|                 | created_at='2022-07-18T09:05:16Z', direction='egress', ethertype='IPv6', id='7481b436-eabb-4358-8b72-968290929722', standard_attr_id='48', tenant_id='27cdeded89d24fb49c11030b8cc87f15', updated_at='2022-07-18T09:05:16Z'                     |
| stateful        | True                                               |
| tags            | []                                                    |
| updated_at      | 2022-07-18T09:05:16Z                                  |
+-----------------+-------------------------------------------------------+
```

然后您可以添加一条规则。该规则提供 SSH 访问（TCP 端口 22）。

```
$ openstack security group rule create --protocol tcp --dst-port 22 apress-sgroup
+-------------------------+--------------------------------------+
| Field                   | Value                          |
+-------------------------+--------------------------------------+
| created_at              | 2022-07-18T09:55:23Z                |
| description             |                                |
| direction               | ingress                              |
| ether_type              | IPv4                               |
| id                      | 87291f07-420d-4b99-8eb2-edc3f8fd5082 |
| name                    | None                           |
| port_range_max          | 22                                 |
| port_range_min          | 22                                 |
| project_id              | 27cdeded89d24fb49c11030b8cc87f15     |
| protocol                | tcp                                 |
| remote_address_group_id | None                                 |
| remote_group_id         | None                              |
| remote_ip_prefix        | 0.0.0.0/0                          |
| revision_number         | 0                                    |
| security_group_id       | 7ec1083a-05c9-4df9-8b8e-941f0718e7b8 |
| tags                    | []                            |
| tenant_id               | 27cdeded89d24fb49c11030b8cc87f15     |
| updated_at              | 2022-07-18T09:55:23Z                |
+-------------------------+--------------------------------------+
```

您还可以在启动实例时应用安全组。

```
$ openstack server create --image cirros-0.5.2-x86_64 --flavor m1.tiny --network demo-net --security-group apress-sgroup apressinst2
+-----------------------------+-------------------------------------------+
| Field                       | Value                                 |
+-----------------------------+-------------------------------------------+
| OS-DCF:diskConfig           | MANUAL                                  |
| OS-EXT-AZ:availability_zone |                                          |
| OS-EXT-STS:power_state      | NOSTATE                                 |
| OS-EXT-STS:task_state       | scheduling                               |
| OS-EXT-STS:vm_state         | building                                |
| OS-SRV-USG:launched_at      | None                                     |
| OS-SRV-USG:terminated_at    | None                                    |
| accessIPv4                  |                                       |
| accessIPv6                  |                                        |
| addresses                   |                                         |
| adminPass                   | 47Fcbt3ZiCxv                             |
| config_drive                |                                    |
| created                     | 2022-07-18T10:13:02Z                       |
| flavor                      | m1.tiny (1)                            |
| hostId                      |                                     |
| id                          | b031aa84-ca26-4a17-b302-8929bb18f647      |
| image                       | cirros-0.5.2-x86_64 (7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20)    |
| key_name                    | None                                     |
| name                        | apressinst2                              |
| progress                    | 0                                  |
| project_id                  | 9e0c535c2240405b989afa450681df18          |
| properties                  |                                       |
| security_groups             | name='7748dc9f-1573-4225-a51e-8fc6328aafc0' |
| status                      | BUILD                                   |
| updated                     | 2022-07-18T10:13:02Z                     |
| user_id                     | a20b5a5995b740ff90034297335b330a          |
| volumes_attached            |                                           |
+-----------------------------+-------------------------------------------+
```

您可以动态添加或移除安全组。

```
$ openstack server add security group apressinst1 apress-sgroup
$ openstack server remove security group apressinst1 apress-sgroup
```

以下命令用于列出规则。

```
$ openstack security group rule list apress-sgroup
+--------------------------------------+-------------+-----------+-----------+------------+-----------+-----------------------+----------------------+
| ID                                   | IP Protocol | Ethertype | IP Range  | Port Range | Direction | Remote Security Group | Remote Address Group |
+--------------------------------------+-------------+-----------+-----------+------------+-----------+-----------------------+----------------------+
| 73ed6fac-0cc4-4a30-8fe6-a113d7c84b03 | None        | IPv6      | ::/0      |            | egress    | None                 | None                 |
| 94c8ba4c-e9e0-49e4-8e9f-b1fef14d030e | None        | IPv4      | 0.0.0.0/0 |            | egress    | None                 | None                 |
| fa9b7ece-2370-4060-9c2d-649dd3b13064 | tcp         | IPv4      | 0.0.0.0/0 | 22:22      | ingress   | None                  | None                |
+--------------------------------------+-------------+-----------+-----------+------------+-----------+-----------------------+----------------------+
```

您可以通过导航到“项目 ➤ 网络 ➤ 安全组”在 Horizon 中找到安全组信息，如图 6-8 所示。

![](img/418972_2_En_6_Fig8_HTML.png)

一个 OpenStack 仪表盘截图显示了右侧的安全组。

**图 6-8** Horizon 中的安全组选项卡

## 管理配额

配额用于限制可用资源的数量。管理员可以通过 `openstack quota list` 命令获取每个项目默认允许的资源数量。示例如下。

```
$ openstack quota list --network --detail
+----------------------+--------+----------+-------+
| Resource             | In Use | Reserved | Limit |
+----------------------+--------+----------+-------+
| floating_ips         |      1 |       0 |    50 |
| networks             |      1 |       0 |   100 |
| ports                |      1 |       0 |   500 |
| rbac_policies        |      2 |        0 |    10 |
| routers              |      0 |       0 |    10 |
| subnets              |      1 |       0 |   100 |
| subnet_pools         |      0 |       0 |    -1 |
| security_group_rules |      7 |       0 |   100 |
| security_groups      |      2 |       0 |    10 |
+----------------------+--------+----------+-------+
```

Horizon 界面中对应的部分如图 6-9 所示。您可以通过依次点击“管理员”➤“系统”➤“默认值”，然后选择“网络配额”选项卡找到它。

![](img/418972_2_En_6_Fig9_HTML.png)

一个开放栈仪表板的屏幕截图，展示了网络配额的访问路径。

`图 6-9` 默认网络配额

普通用户可以使用`openstack quota show`和`openstack quota show --default`命令查看其项目配额。

```
$ openstack quota show
+-----------------------+-------------------------------------------------+
| Field                 | Value                                        |
+-----------------------+-------------------------------------------------+
| backup-gigabytes      | 1000                                           |
| backups               | 10                                            |
| cores                 | 20                                          |
| fixed-ips             | -1                                             |
| floating-ips          | 50                                            |
| gigabytes             | 1000                                            |
| gigabytes___DEFAULT__ | -1                                              |
| gigabytes_iscsi       | -1                                             |
| groups                | 10                                           |
| injected-file-size    | 10240                                           |
| injected-files        | 5                                               |
| injected-path-size    | 255                                            |
| instances             | 10                                             |
| key-pairs             | 100                                             |
| location              | Munch({'cloud': '', 'region_name': 'RegionOne', 'zone': None, 'project': Munch({'id': '9e0c535c2240405b989afa450681df18', 'name': 'demo', 'domain_id': None, 'domain_name': 'Default'})})                                   |
| networks              | 100                                             |
| per-volume-gigabytes  | -1                                              |
| ports                 | 500                                         |
| project               | 9e0c535c2240405b989afa450681df18                |
| project_name          | demo                                            |
| properties            | 128                                            |
| ram                   | 51200                                        |
| rbac_policies         | 10                                             |
| routers               | 10                                            |
| secgroup-rules        | 100                                          |
| secgroups             | 10                                             |
| server-group-members  | 10                                              |
| server-groups         | 10                                             |
| snapshots             | 10                                             |
| snapshots___DEFAULT__ | -1                                              |
| snapshots_iscsi       | -1                                             |
| subnet_pools          | -1                                             |
| subnets               | 100                                            |
| volumes               | 10                                            |
| volumes___DEFAULT__   | -1                                              |
| volumes_iscsi         | -1                                            |
+-----------------------+-------------------------------------------------+
```

管理员也可以执行相同操作，只需加上项目名称，即可查看任何项目的配额。如果管理员需要更改特定项目的配额，可以使用 `openstack quota set` 命令。

```
$ openstack quota set
usage: openstack quota set [-h] [--class] [--cores ] [--fixed-ips ] [--injected-file-size ]
[--injected-path-size ] [--injected-files ] [--instances ]
[--key-pairs ] [--properties ] [--ram ] [--server-groups ]
[--server-group-members ] [--backups ] [--backup-gigabytes ]
[--gigabytes ] [--per-volume-gigabytes ] [--snapshots ] [--volumes ]
[--floating-ips ] [--secgroup-rules ] [--secgroups ] [--networks ]
[--subnets ] [--ports ] [--routers ] [--rbac-policies ]
[--subnetpools ] [--volume-type ] [--force] [--check-limit]

$ openstack quota set --secgroups 99 apress
```

在 Horizon 中，管理员可以通过依次点击“身份”➤“项目”➤ 项目名称右侧下拉菜单中的“修改配额”，来管理基于项目的配额。网络配额编辑页面的一部分如图 6-10 所示。用户可以通过依次点击“项目”➤“计算”➤“概述”选项卡，在 Horizon 中查看整体限制，包括 Neutron 配额。

![](img/418972_2_En_6_Fig10_HTML.png)

一个开放栈仪表板的屏幕截图，展示了编辑配额的弹出菜单。

**图 6-10** 在 Horizon 中检查配额

## 验证网络服务的运行

Neutron 由多个组件组成。其配置文件已在本章开头列出。Neutron API 服务绑定在端口 9696 上。Neutron 服务器的日志文件位于 `/var/log/neutron/server.log`。

您可以使用以下命令检查 Neutron 支持的扩展。

```bash
$ openstack extension list --network

+--------------------------------------------------------------------------------+---------------------------------------------+---------------------------------------------------------------------------------+
| 名称                                                                           |    别名                                    | 描述                                                                        |
+--------------------------------------------------------------------------------+---------------------------------------------+---------------------------------------------------------------------------------+
| 地址组                                                                          |    address-group                            | 支持地址组                                                               |
| 地址范围                                                                        |    address-scope                            | 地址范围扩展。                                                                    |
| 代理                                                                           |    agent                                    | 代理管理扩展。                                                                     |
| 允许的地址对                                                                    |    allowed-address-pairs                    | 提供允许的地址对                                                                 |
| 自动分配拓扑服务                                                                |  auto-allocated-topology                  | 自动分配拓扑服务。                                                                |
| 可用区                                                                         |    availability_zone                        | 可用区扩展。                                                                        |
| 默认子网池                                                                      |   default-subnetpools                      | 提供标记并使用子网池作为默认值的能力。                                                    |
| DNS 集成                                                                        |    dns-integration                          | 提供与 DNS 的集成。                                                             |
| 端口的 DNS 域名                                                                |    dns-domain-ports                         | 允许为网络端口指定 DNS 域名。                                                   |
| 允许使用关键字的 DNS 域名                                                       |    dns-integration-domain-keywords          | 允许使用 ``, ``, `<keyword>` 和 `<region>` 等关键字作为 DNS 域名                                                  |
| Neutron 外部网络                                                                |     external-net                             | 向网络资源添加外部网络属性。                                                            |
| Neutron 额外 DHCP 选项                                                          |    extra_dhcp_opt                           | DHCP 的额外选项配置。例如，可以为 DHCP 客户端指定 PXE 启动选项（如 tftp-server, server-ip-address, bootfile-name）   |
| Neutron 额外路由                                                                |     extraroute                               | L3 路由器的额外路由配置                                                              |
| 筛选参数验证                                                                     |    filter-validation                        | 提供对筛选参数的验证。                                                                  |
| 浮动 IP 端口详情扩展                                                              |    fip-port-details                         | 向浮动 IP 资源添加 port_details 属性                                                    |
| Neutron 服务风格                                                                |    flavors                                  | Neutron 高级服务的风格规范。                                                              |
| 浮动 IP 池扩展                                                                  |    floatingip-pools                         | 提供浮动 IP 池 API。                                                             |
| Neutron L3 路由器                                                               |    router                                   | 用于在 L2 Neutron 网络之间进行基本 L3 转发，并通过 NAT 网关访问外部网络的路由器抽象。                                 |
| Neutron L3 可配置外部网关模式                                                    |    ext-gw-mode                              | 用于指定是否应在外部网关上执行 SNAT 的路由器抽象扩展                                                       |
| 多提供商网络                                                                    |    multi-provider                           | 将虚拟网络映射到多个物理网络                                                            |
| 网络 MTU                                                                        |     net-mtu                                  | 为网络资源提供 MTU 属性。                                                               |
| 网络 MTU（可写）                                                                 |    net-mtu-writable                         | 为网络资源提供可写的 MTU 属性。                                                            |
| 网络可用区                                                                      |    network_availability_zone                | 网络的可用区支持。                                                                   |
| 网络 IP 可用性                                                                  |    network-ip-availability                  | 提供每个网络和子网的 IP 可用性数据。                                                       |
| 分页支持                                                                        |    pagination                               | 指示已启用分页的扩展。                                                                 |
| 端口设备配置文件                                                                 |    port-device-profile                      | 公开端口设备配置文件（Cyborg）                                                       |
| Neutron 端口 MAC 地址重新生成                                                    |    port-mac-address-regenerate              | 网络端口 MAC 地址重新生成                                                         |
| 端口 NUMA 亲和策略                                                              |    port-numa-affinity-policy                | 公开端口 NUMA 亲和策略                                                              |
| 端口资源请求                                                                     |    port-resource-request                    | 将资源请求公开到端口                                                             |
| 端口资源请求组                                                                    |    port-resource-request-groups             | 支持在 resource_request 中从同一 RP 子树请求多组资源和特征                                                |
| 端口绑定                                                                        |    binding                                  | 将虚拟端口的端口绑定公开给外部应用程序                                                       |
| 端口绑定（扩展）                                                                   |    binding-extended                         | 将虚拟端口的端口绑定公开给外部应用程序                                                       |
| 端口安全                                                                        |    port-security                            | 提供端口安全                                                                     |
| project_id 字段已启用                                                           |    project-id                               | 指示已启用 project_id 字段的扩展。                                                       |
| 提供商网络                                                                      |    provider                                 | 将虚拟网络映射到物理网络                                                             |
| 服务质量                                                                        |    qos                                      | 服务质量扩展。                                                                       |
| QoS 带宽限制规则的定向                                                           |    qos-bw-limit-direction                   | 允许使用特定方向配置 QoS 带宽限制规则：入站或出站                                                                     |
| QoS 最小带宽规则的入站方向                                                       |    qos-bw-minimum-ingress                   | 允许使用入站方向配置 QoS 最小带宽规则。                                                           |
| QoS 默认策略                                                                    |    qos-default                              | 公开每个项目的 QoS 默认策略                                                           |
| 浮动 IP QoS                                                                    |    qos-fip                                  | 浮动 IP 服务质量扩展                                                                    |
| QoS 端口网络策略 ID                                                             |    qos-port-network-policy                  | 向端口定义添加 QoS 网络 ID                                                         |
| QoS 最小包速率规则                                                              |    qos-pps-minimum                          | 允许配置 QoS 最小包速率规则。                                                             |
| QoS 最小包速率规则别名                                                            |    qos-pps-minimum-rule-alias               | 用于在未指定策略 ID 的情况下对 QoS 最小包速率规则执行 GET、PUT 和 DELETE 操作的 API                                                  |
| QoS 规则类型：每秒包数量扩展                                                       |    qos-pps                                  | 添加 QoS 规则类型：每秒包数量                                                             |
| QoS 规则类型详情                                                                 |    qos-rule-type-details                    | 公开所加载的后端驱动程序支持的 QoS 规则类型的详细信息                                               |
| 服务质量规则别名 API                                                             |    qos-rules-alias                          | 用于在未指定策略 ID 的情况下对 QoS 策略规则执行 GET、PUT 和 DELETE 操作的 API                                                    |
| 配额引擎限制检查                                                                  |    quota-check-limit                        | 支持在应用新配额限制前检查资源使用情况                                                           |
| 配额管理支持                                                                     |    quotas                                   | 公开每个项目的配额管理功能                                                         |
| 配额详情管理支持                                                                  |    quota_details                            | 公开每个项目的配额使用统计信息                                                         |
| RBAC 策略                                                                       |    rbac-policies                            | 允许创建和修改控制租户对资源访问的策略。                                                             |
| 向 RBAC 添加 address_scope 类型                                                  |    rbac-address-scope                       | 向 RBAC 添加 address_scope 类型                                                       |
| 向网络 RBAC 添加 security_group 类型                                            |    rbac-security-groups                     | 向网络 RBAC 添加 security_group 类型                                                 |
| 基于 revision_number 的 If-Match 约束                                          |    revision-if-match                        | 指示支持基于 revision_number 的 If-Match 的扩展。                                       |
| 资源修订号                                                                      |    standard-attr-revisions                  | 此扩展将显示 neutron 资源的修订号。                                                           |
| 路由器可用区                                                                     |    router_availability_zone                 | 路由器的可用区支持。                                                                  |
| 安全组规则的规范化 CIDR 字段                                                     |    security-groups-normalized-cidr          | 在安全组规则中添加具有规范化 remote_ip_prefix cidr 的新字段                                                   |
| 安全组规则的远程地址组 ID 字段                                                    |    security-groups-remote-address-group     | 在安全组规则中添加远程地址组 ID 的新字段                                                            |
| 基于共享字段的安全组筛选                                                         |    security-groups-shared-filtering         | 支持基于共享字段筛选安全组                                                           |
| 安全组                                                                          |    security-group                           | 安全组扩展。                                                                       |
| Neutron 服务类型管理                                                             |    service-type                             | 用于检索 Neutron 高级服务的服务提供商的 API                                                |
| 排序支持                                                                        |    sorting                                  | 指示已启用排序的扩展。                                                                  |
| 标准属性描述                                                                     |    standard-attr-description                | 为标准属性添加描述的扩展                                                               |
| 有状态安全组                                                                     |    stateful-security-group                  | 指示安全组是否为有状态                                                                 |
| 子网 DNS 发布固定 IP                                                            |    subnet-dns-publish-fixed-ip              | 支持选择为来自子网的 IP 发布 DNS 记录                                                    |
| 子网服务类型                                                                     |    subnet-service-types                     | 提供设置子网 service_types 字段的能力                                                    |
| 子网分配                                                                        |        subnet_allocation                    | 允许从子网池分配子网                                                              |
| 具有标准属性的资源的标签支持：port, subnet, subnetpool, network, security_group, router, floatingip, policy, trunk, network_segment_range |    standard-attr-tag                        | 允许在具有标准属性的资源上设置标签。                                                         |
| 资源时间戳                                                                      |    standard-attr-timestamp                  | 向所有具有 Neutron 标准属性的 Neutron 资源添加 created_at 和 updated_at 字段。                                                |
| 中继扩展                                                                        |    trunk                                    | 提供对中继端口的支持                                                     |
| 中继端口详情                                                                     |    trunk-details                            | 公开端口详情                                                                   |
+--------------------------------------------------------------------------------+---------------------------------------------+---------------------------------------------------------------------------------+
```

您可以运行以下命令检查运行中的代理状态：

```bash
$ openstack network agent list
+--------------------------------------+----------------------+----------------+-------------------+-------+-------+----------------------------+
| ID                                   | Agent Type           | Host           | Availability Zone | Alive | State | Binary                |
+--------------------------------------+----------------------+----------------+-------------------+-------+-------+----------------------------+
| dff0df04-e035-42cc-98a6-d2aee745b9bf | OVN Controller agent | rdo.test.local |                   | :-)   | UP    | ovn-controller             |
| 238f88a3-f9c6-5d22-89bb-6b9b8f369d25 | OVN Metadata agent   | rdo.test.local |                   | :-)   | UP    | neutron-ovn-metadata-agent |
+--------------------------------------+----------------------+----------------+-------------------+-------+-------+----------------------------+
```

## 总结

要顺利通过考试，必须认真学习本章内容。您可能无需深入探究 OVS 与 OVN 之间的差异，但必须掌握在 OpenStack 中使用网络的实际操作知识。

下一章将介绍 OpenStack 的计算服务。

## 复习题

1.  在启用 OVS 的 OpenStack 中，哪个服务提供路由和 NAT 功能？

    1.  `neutron-server`

    2.  `neutron-openvswitch-agent`

    3.  `neutron-l3-agent`

    4.  `neutron-metadata-agent`

2.  哪个命令用于检查正在运行的 Neutron 代理的状态？

    1.  `neutron agent-list`

    2.  `openstack network agent show`

    3.  `openstack network agent list`

    4.  `neutron agents-list`

3.  哪个是 Neutron API 服务的配置文件？

    1.  `/etc/neutron/neutron.conf`

    2.  `/etc/neutron.conf`

    3.  `/etc/neutron/plugin.ini`

    4.  `/etc/neutron/api-server.conf`

4.  哪个命令能正确地向现有安全组添加新规则？

    1.  `openstack security group rule create --protocol tcp --dst-port 22 apress-sgroup`

    2.  `openstack sgroup rule create --protocol tcp --dst-port 22 apress-sgroup`

    3.  `openstack sgroup rule create apress-sgroup --protocol tcp --dst-port 22`

    4.  `openstack security-group rule create --protocol tcp --dst-port 22 apress-sgroup`

5.  Neutron API 的日志文件位于何处？

    1.  `/var/log/neutron/neutron.log`

    2.  `/var/log/neutron/server.log`

    3.  `/var/log/neutron/api.log`

    4.  `/var/log/neutron/api-server.log`

### 答案

1.  B

2.  B

3.  A

4.  A

5.  B