# 7. OpenStack 计算服务

本章内容覆盖了认证 OpenStack 管理员考试要求的 35%。OpenStack 计算服务是 OpenStack 的核心，因此您必须认真学习本章内容才能顺利通过考试。

## Nova 的架构与组件

Nova，即 OpenStack 的计算服务，是 OpenStack 云的核心。其主要目标是管理基本的虚拟机功能，如创建、启动、停止等。让我们来看一下 Nova 的架构和通用组成部分。与其他服务一样，Nova 使用了消息代理和数据库。默认情况下，数据库是 MariaDB，消息代理是 RabbitMQ。支持 Nova 的主要服务包括：

*   **nova-api**：该服务接收来自其他服务和客户端的 REST API 调用，并对其进行响应。
*   **nova-scheduler**：这是 Nova 的调度服务。它从队列中获取启动实例的请求，并为运行虚拟机选择一个计算节点。管理程序的选择基于其权重和过滤器。过滤器可以包括内存量、请求的可用区以及一组主机。这些规则在实例启动或迁移到另一个管理程序时均会应用。
*   **nova-conductor**：这是数据库与`nova-compute`服务之间的代理服务。它有助于实现水平扩展。
*   **nova-compute**：这是 IaaS 系统的主要部分。此守护进程通常仅运行在计算节点上。其职责是通过其特定的 API 来管理管理程序。它被设计用于管理计算机资源池，并能与广泛使用的虚拟化技术协同工作。
*   **placement-api**：这是一个 REST API 堆栈和数据模型，用于跟踪资源提供者的库存、使用情况和不同类别的资源。它是在 OpenStack Newton 版本中引入的。
*   **nova-nonvncproxy** 和 **nova-spicehtml5proxy**：这些服务通过远程访问 VNC 和 SPICE 协议提供对实例控制台的访问。

图 7-1 和 7-2 说明了启动实例的过程。

![图 7-2 实例配置工作流——第二部分](img/418972_2_En_7_Fig2b_HTML.png)  
![图 7-1 实例配置工作流——第一部分](img/418972_2_En_7_Fig1_HTML.png)

在此示例中，使用了两个主机：计算主机（运行`nova-compute`服务，充当管理程序）和控制器节点（包含所有管理服务）。以下描述了启动实例的工作流程：

1.  客户端（在此特定示例中，客户端是 Horizon Web 客户端，但它也可以是`openstack` CLI 命令）向`keystone-api`请求认证并生成访问令牌。
2.  如果认证成功，客户端向`nova-api`发送运行实例的请求。这类似于`openstack server create`命令。
3.  Nova 验证令牌，并从`keystone-api`接收包含角色和权限的请求头。
4.  Nova 检查数据库是否存在与现有对象名称冲突的问题，并在其数据库中为此实例创建一个新条目。
5.  Nova API 向`nova-scheduler`服务发送用于调度实例的 RPC。
6.  `nova-scheduler`服务从消息队列中获取请求。
7.  `nova-scheduler`服务向`placement`服务查询资源。
8.  `placement`服务向`nova-scheduler`返回可用资源列表。
9.  `nova-scheduler`使用过滤器和权重来构建目标节点列表。然后调度器向`nova-compute`服务发送 RPC 调用以启动虚拟机。
10. `nova-compute`服务从消息队列中获取请求。
11. `nova-compute`服务请求`nova-conductor`获取有关实例的信息，例如主机 ID 和规格。
12. `nova-conductor`服务从消息队列中获取请求。
13. `nova-conductor`服务从数据库中获取有关实例的信息。



14.  `nova-compute` 从队列中获取实例信息。计算节点现在知道使用哪个镜像来启动实例。`nova-compute` 向 `glance-api` 服务请求特定镜像的 URL。

15.  `glance-api` 验证令牌，并返回镜像的元数据，包括 URL。

16.  `nova-compute` 服务向 `neutron-api` 传递令牌，并请求其为该实例配置网络。

17.  `Neutron` 验证令牌并配置网络。

18.  `nova-compute` 与 `cinder-api` 交互，将卷挂载到实例上。

19.  `nova-compute` 为虚拟机监控程序生成数据，并通过 `libvirt` 执行请求。

现在，让我们看看 `Nova` 的主配置文件 `/etc/nova/nova.conf`。表 7-1 列出了可用的选项。

**表 7-1** `/etc/nova/nova.conf` 中的主要配置选项

| 配置选项示例 | 描述 |
| --- | --- |
| `[DEFAULT]`<br>`my_ip = 192.168.122.10` | 控制节点的管理接口 IP 地址 |
| `[DEFAULT]`<br>`enabled_apis = osapi_compute,metadata` | 启用对计算服务和元数据 API 的支持 |
| `[api]`<br>`auth_strategy = keystone`<br>`[keystone_authtoken]`<br>`www_authenticate_uri = http://192.168.122.10:5000/`<br>`auth_url = http://192.168.122.10:5000/`<br>`memcached_servers = 192.168.122.10:11211`<br>`auth_type = password`<br>`project_domain_name = Default`<br>`user_domain_name = Default`<br>`project_name = service`<br>`username = nova`<br>`password = password` | 认证参数：端点及其他参数，如默认项目名、域名、服务项目名以及 `Nova` 用户的账户信息 |
| `[api_database]`<br>`connection=mysql+pymysql://nova_api:password@192.168.122.10/nova_api`<br>`[database]`<br>`connection=mysql+pymysql://nova:password@192.168.122.10/nova` | 用于连接 `Nova` 数据库的连接字符串 |
| `[DEFAULT]`<br>`transport_url = rabbit://openstack:password@192.168.122.10:5672/` | `RabbitMQ` 代理地址、端口、用户名和密码 |
| `[vnc]`<br>`enabled = true`<br>`vncserver_listen = $my_ip`<br>`vncserver_proxyclient_address = $my_ip` | `VNC` 代理的管理接口 IP 地址 |
| `[glance]`<br>`api_servers=192.168.122.10:9292`<br>`[placement]`<br>`region_name = RegionOne`<br>`project_domain_name = Default`<br>`project_name = service`<br>`auth_type = password`<br>`user_domain_name = Default`<br>`auth_url = http://192.168.122.10:5000/v3`<br>`username = placement`<br>`password = password` | 镜像服务 `API` 的位置<br>访问 `Placement` 服务的配置 |

## 管理规格（Flavors）

实例规格（Instance flavor）是一种虚拟机模板，用于描述主要参数。它也被称为实例类型。安装 `OpenStack` 云后，您可以直接选择几个预定义的规格。您也可以添加新规格并删除现有规格。使用以下命令列出规格。

```
$ openstack flavor list
+----+-----------+-------+------+-----------+-------+-----------+
| ID | Name      |   RAM | Disk | Ephemeral | VCPUs | Is Public |
+----+-----------+-------+------+-----------+-------+-----------+
| 1  | m1.tiny   |   512 |    1 |         0 |     1 | True      |
| 2  | m1.small  |  2048 |   20 |         0 |     1 | True      |
| 3  | m1.medium |  4096 |   40 |         0 |     2 | True      |
| 4  | m1.large  |  8192 |   80 |         0 |     4 | True      |
| 5  | m1.xlarge | 16384 |  160 |         0 |     8 | True      |
+----+-----------+-------+------+-----------+-------+-----------+
```

从列表中可以看出，一些规格是在 `OpenStack` 安装期间创建的。在某些发行版中，列表默认为空。要查看规格的详细信息，请使用以下命令。如您所见，`m1.tiny` 具有 1 个 vCPU 和 512 MB 内存。

```
$ openstack flavor show m1.tiny
+----------------------------+---------+
| Field                      | Value   |
+----------------------------+---------+
| OS-FLV-DISABLED:disabled   | False   |
| OS-FLV-EXT-DATA:ephemeral  | 0       |
| access_project_ids         | None    |
| description                | None    |
| disk                       | 1       |
| id                         | 1       |
| name                       | m1.tiny |
| os-flavor-access:is_public | True    |
| properties                 |         |
| ram                        | 512     |
| rxtx_factor                | 1.0     |
| swap                       |         |
| vcpus                      | 1       |
+----------------------------+---------+
```

默认情况下，只有管理员可以列出所有规格并创建新规格。以下是创建新公共可用规格的示例。

```
$ source keystonerc_admin
$ openstack flavor create --public --ram 400 --disk 3 --vcpus 1 m10.tiny
+----------------------------+---------+
| Field                      | Value   |
+----------------------------+---------+
| OS-FLV-DISABLED:disabled   | False   |
| OS-FLV-EXT-DATA:ephemeral  | 0       |
| access_project_ids         | None    |
| description                | None    |
| disk                       | 1       |
| id                         | 1       |
| name                       | m1.tiny |
| os-flavor-access:is_public | True    |
| properties                 |         |
| ram                        | 512     |
| rxtx_factor                | 1.0     |
| swap                       |         |
| vcpus                      | 1       |
+----------------------------+---------+
```

在此示例中，创建了一个名为 `m10.tiny` 的新规格，它具有 3 GB 磁盘、400 MB RAM 和 1 个 vCPU。您可以使用以下命令删除该规格。

```
$ openstack flavor delete m10.tiny
```

要在 `Horizon` 中管理规格，请转到 **Admin** ➤ **Compute** ➤ **Flavors**（见图 7-3）。

![](img/418972_2_En_7_Fig3_HTML.png)

OpenStack 仪表板截图，展示了规格。

**图 7-3** 在 Horizon 中管理规格



## 使用密钥对管理并访问实例

在启动实例之前，您应当了解如何使用 OpenSSH 密钥对。基于 OpenSSH 密钥认证访问虚拟机，对于在云计算环境中使用 GNU/Linux 至关重要。

SSH（安全外壳协议）允许您通过公私钥对来验证用户身份。您需要生成一对加密密钥：公钥和私钥。公钥可以分发给任何人，而私钥必须保存在安全位置——它只属于您。运行着 OpenSSH 服务器并持有您公钥的实例，可以发出仅由持有私钥的系统才能回答的挑战。因此，系统可通过您密钥的存在来完成身份验证。这使您无需密码即可访问虚拟机。

OpenStack 可以存储公钥，并在实例启动时将其注入其中。保护私钥安全是您的责任。如果您丢失了密钥，将无法恢复。此时，您应从 OpenStack 云中移除公钥并生成新的密钥对。如果有人窃取了私钥，他们就能访问您的实例。

> **提示**  
> 在 GNU/Linux 系统中，公钥存储在 `~/.ssh/authorized_keys` 文件中。

让我们从创建密钥对开始，对应的命令如下：

```
$ openstack keypair create apresskey1 > key1
```

使用此命令创建一个密钥对，私钥会存储在工作站的 `key1` 文件中。

```
$ cat key1
-----BEGIN RSA PRIVATE KEY-----
FliElAoNnAoKvQaELyeHnPaLwb8KlpnIC65PunAsRz5FsoBZ8VbnYhD76DON/BDVT
...
gdYjBM1CqqmUw54HkMJp8DLcYmBP+CRTwia9iSyY42Zw7eAi/QTIbQ574d8=
-----END RSA PRIVATE KEY-----
```

公钥会存储在您的 OpenStack 云中，并随时可用。您可以使用以下命令检查您可访问的公钥列表。

```
$ openstack keypair list
+------------+-------------------------------------------------+------+
| 名称       | 指纹                                            | 类型 |
+------------+-------------------------------------------------+------+
| apresskey1 | 1a:29:52:3c:19:cc:9d:61:c4:f1:98:03:02:85:b3:40 | ssh  |
+------------+-------------------------------------------------+------+
```

在 SSH 客户端使用私钥之前，请确保该文件具有正确的 GNU/Linux 权限。

```
$ chmod 600 key1
$ ls -l key1
-rw------- 1 andrey andrey 1676 Jul 20 15:44 key1
```

如果您希望在 Horizon 中创建和删除密钥对，请进入 **项目** ➤ **计算** ➤ **密钥对**（见图 7-4）。

![](img/418972_2_En_7_Fig4_HTML.png)

*此截图展示了 OpenStack 仪表盘中的密钥对界面。*

**图 7-4** 在 Horizon 中管理密钥对

当实例运行并拥有浮动 IP 时，您可以使用类似以下命令连接到实例。

```
$ ssh -i key1 cirros@10.100.1.103
```

选项 `-i` 指向您的私钥。下一节将解释如何运行实例以及如何将公钥注入其中。

## 启动、关闭与终止实例

如果项目中只有一个网络，您至少需要三个参数来启动实例：实例名称、规格和实例源。实例源可以是镜像、快照或块存储卷。在启动时，您可以指定可选参数，例如密钥对、安全组、用户数据文件和用于持久存储的卷。以下示例中有两个网络。

```
$ openstack network list
+--------------------------------------+----------+--------------------------------------+
| ID                                   | 名称     | 子网                                 |
+--------------------------------------+----------+--------------------------------------+
| 5ee4e933-de9b-4bcb-9422-83cc0d276d33 | demo-net | 18736455-80f6-4513-9d81-6cedbfe271fe |
| 5f18929b-70f6-4729-ac05-7bea494b9c5a | ext-net  | d065c027-bb60-4464-9619-7d9754535c5c |
+--------------------------------------+----------+--------------------------------------+
```

在这种情况下，您需要指定网络。可以尝试以下示例。

```
$ openstack server create --image cirros-0.5.2-x86_64 --flavor m1.tiny --network demo-net --security-group apress-sgroup --key-name apresskey1 apressinst3
+-----------------------------+-------------------------------------------+
| 字段                        | 值                                        |
+-----------------------------+-------------------------------------------+
| OS-DCF:diskConfig           | MANUAL                                    |
| OS-EXT-AZ:availability_zone |                                           |
| OS-EXT-STS:power_state      | NOSTATE                                   |
| OS-EXT-STS:task_state       | scheduling                                |
| OS-EXT-STS:vm_state         | building                                  |
| OS-SRV-USG:launched_at      | None                                      |
| OS-SRV-USG:terminated_at    | None                                      |
| accessIPv4                  |                                           |
| accessIPv6                  |                                           |
| addresses                   |                                           |
| adminPass                   | Gp4VWJ7ZYpk7                              |
| config_drive                |                                           |
| created                     | 2022-07-20T14:50:34Z                      |
| flavor                      | m1.tiny (1)                               |
| hostId                      |                                           |
| id                          | e69b0560-0441-4ee4-b97c-35a05bc833c2      |
| image                       | cirros-0.5.2-x86_64 (7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20)    |
| key_name                    | apresskey1                                |
| name                        | apressinst3                               |
| progress                    | 0                                         |
| project_id                  | 9e0c535c2240405b989afa450681df18          |
| properties                  |                                           |
| security_groups             | name='7748dc9f-1573-4225-a51e-8fc6328aafc0'                                        |
| status                      | BUILD                                     |
| updated                     | 2022-07-20T14:50:34Z                      |
| user_id                     | a20b5a5995b740ff90034297335b330a          |
| volumes_attached            |                                           |
+-----------------------------+-------------------------------------------+
```



本示例尝试使用名为`cirros-0.5.2-x86_64`的镜像，通过`m1.tiny`规格运行名称为`apressinst3`的实例。你还需要指定名为`apress-sgroup`的安全组和密钥对`apresskey1`。若要查看可用实例的当前状态，请使用以下命令。

```
$ openstack server list
+--------------------------------------+-------------+--------+-----------------------+---------------------+---------+
| ID                                   | Name        | Status | Networks              | Image               | Flavor  |
+--------------------------------------+-------------+--------+-----------------------+---------------------+---------+
| e69b0560-0441-4ee4-b97c-35a05bc833c2 | apressinst3 | ACTIVE | demo-net=172.16.0.125 | cirros-0.5.2-x86_64 | m1.tiny |
+---------+-------------+--------+-----------------------+---------------------+---------+
```

你可能希望使用 noVNC 客户端（一个支持加密的基于 HTML5 的 VNC 客户端）在浏览器中连接到实例控制台。要获取 URL，请使用以下命令。

```
$ openstack console url show apressinst3
+----------+-----------------------------------------------------------+
| Field    | Value                                                     |
+----------+-----------------------------------------------------------+
| protocol | vnc                                                       |
| type     | novnc                                                     |
| url      | http://192.168.122.10:6080/vnc_auto.xhtml?path=%3Ftoken%3D622f9d39-e362-4a1f-b280-467eac740155 |
+----------+-----------------------------------------------------------+
```

如果你将此 URL 放入浏览器的地址栏，就可以连接到该机器，如图 7-5 所示。

![](img/418972_2_En_7_Fig5_HTML.png)

截图展示了运行中实例的控制台。

**图 7-5** 浏览器中运行实例的控制台示例

**提示** 如果使用 PackStack 安装时遇到错误，请检查 OpenStack 服务器的主机名是否存在于 `/etc/hosts` 文件中。

如果你更喜欢在图形用户界面中操作实例，可以使用 Horizon 网页界面。为此，请进入**项目** ➤ **计算** ➤ **实例**。创建实例的系列对话框示例如图 7-6 所示。使用**下一步**按钮依次浏览各个步骤。

![](img/418972_2_En_7_Fig6_HTML.png)

截图展示了启动实例对话框。

**图 7-6** 启动实例对话框示例

如果出现错误，你可能会看到类似以下的内容。

```
$ openstack server list
+--------------------------------------+-------------+----------+---------------------+--------+------------+
| ID                                   | Name        | Status   | Networks | Image               | Flavor    |
+--------------------------------------+-------------+----------+--------------------+---------+------------+
| c9831978-a84c-4df4-8c45-005c533fbf8b | apressinst3 | ERROR    |         | cirros-0.5.2-x86_64 | m1.xlarge |
+--------------------------------------+-------------+----------+---------------------+--------+------------+
```

要获取实例的详细信息，可以运行以下命令。

```
$ openstack server show apressinst3
+-----------------------------+-------------------------------------------+
| Field                       | Value                                     |
+-----------------------------+-------------------------------------------+
| OS-DCF:diskConfig           | MANUAL                                    |
| OS-EXT-AZ:availability_zone |                                           |
| OS-EXT-STS:power_state      | NOSTATE                                   |
| OS-EXT-STS:task_state       | None                                      |
| OS-EXT-STS:vm_state         | error                                     |
| OS-SRV-USG:launched_at      | None                                      |
| OS-SRV-USG:terminated_at    | None                                      |
| accessIPv4                  |                                           |
| accessIPv6                  |                                           |
| addresses                   |                                           |
| config_drive                |                                           |
| created                     | 2022-07-21T12:20:43Z                      |
| fault                       | {'code': 500, 'created': '2022-07-21T12:20:43Z', 'message': 'No valid host was found. '}                  |
| flavor                      | m1.xlarge (5)                             |
| hostId                      |                                           |
| id                          | c9831978-a84c-4df4-8c45-005c533fbf8b      |
| image                       | cirros-0.5.2-x86_64 (7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20)                   |
| key_name                    | apresskey1                                |
| name                        | apressinst3                               |
| project_id                  | 9e0c535c2240405b989afa450681df18          |
| properties                  |                                           |
| status                      | ERROR                                     |
| updated                     | 2022-07-21T12:20:43Z                      |
| user_id                     | a20b5a5995b740ff90034297335b330a          |
| volumes_attached            |                                           |
+-----------------------------+-------------------------------------------+
```

以下是启动此实例的命令。

```
$ openstack server create --image cirros-0.5.2-x86_64 --flavor m1.xlarge --network demo-net --security-group apress-sgroup --key-name apresskey1 apressinst3
```

从输出中可以很容易看出，没有足够的资源来容纳规格为 `m1.xlarge` 的如此大的实例。规格 `m1.xlarge` 需要 16 GB 的 RAM。

接下来的命令将完全删除此实例。

```
$ openstack server delete apressinst3
```

如果需要重启虚拟机，请使用以下命令。

```
$ openstack server reboot apressinst3
```

要对服务器进行硬重置，可以添加 `--hard` 选项。需要时，你也可以停止和启动实例。

```
$ openstack server stop apressinst3
$ openstack server list
+--------------------------------------+-------------+---------+----------------------+---------------------+---------+
| ID                                   | Name        | Status  | Networks             | Image               | Flavor  |
+--------------------------------------+-------------+---------+----------------------+---------------------+---------+
| b360f5a5-b528-4f77-bdc7-3676ffcf0dff | apressinst3 | SHUTOFF | demo-net=172.16.0.48 | cirros-0.5.2-x86_64 | m1.tiny |
+--------------------------------------+-------------+---------+----------------------+---------------------+---------+
$ openstack server start apressinst3
$ openstack server list
+--------------------------------------+-------------+--------+----------------------+---------------------+---------+
| ID                                   | Name        | Status | Networks             | Image               | Flavor  |
+--------------------------------------+-------------+--------+----------------------+---------------------+---------+
| b360f5a5-b528-4f77-bdc7-3676ffcf0dff | apressinst3 | ACTIVE | demo-net=172.16.0.48 | cirros-0.5.2-x86_64 | m1.tiny |
+--------------------------------------+-------------+--------+----------------------+---------------------+---------+
```



## 管理实例快照

OpenStack 可以为实例创建快照，即使虚拟机正在运行。在这种情况下，用户必须保持数据的一致性。需要注意的是，快照并非实例的恢复点。快照与常规的 Glance 镜像相同。你可以从另一个虚拟机的快照启动一个新的虚拟机。

让我们检查 Glance 中是否至少有一个镜像和一个实例。

```
$ openstack image list
+--------------------------------------+---------------------+--------+
| ID                                   | Name                | Status |
+--------------------------------------+---------------------+--------+
| 7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20 | cirros-0.5.2-x86_64 | active |
+--------------------------------------+---------------------+--------+
```

并且至少有一个正在运行的服务器。

```
$ openstack server list
+--------------------------------------+-------------+--------+----------------------+---------------------+---------+
| ID                                   | Name        | Status | Networks             | Image               | Flavor  |
+--------------------------------------+-------------+--------+----------------------+---------------------+---------+
| b360f5a5-b528-4f77-bdc7-3676ffcf0dff | apressinst3 | ACTIVE | demo-net=172.16.0.48 | cirros-0.5.2-x86_64 | m1.tiny |
+--------------------------------------+-------------+--------+----------------------+---------------------+---------+
```

现在你可以从正在运行的实例创建一个快照。

```
$ openstack server image create --name apressinst3_snap apressinst3
```

之后，你可以列出可用的镜像。

```
$ openstack image list
+--------------------------------------+---------------------+--------+
| ID                                   | Name                | Status |
+--------------------------------------+---------------------+--------+
| 81d0b487-6384-4759-82b2-f0cfff075897 | apressinst3_snap    | active |
| 7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20 | cirros-0.5.2-x86_64 | active |
+--------------------------------------+---------------------+--------+
```

如你所见，快照已添加到列表中。你可以自由地从这个快照创建一个新的实例。

```
$ openstack server create --image apressinst3_snap --flavor m1.tiny --network demo-net --security-group apress-sgroup --key-name apresskey1 apressinst_snap
+-----------------------------+-------------------------------------------+
| Field                       | Value                                     |
+-----------------------------+-------------------------------------------+
| OS-DCF:diskConfig           | MANUAL                                    |
| OS-EXT-AZ:availability_zone |                                           |
| OS-EXT-STS:power_state      | NOSTATE                                   |
| OS-EXT-STS:task_state       | scheduling                                |
| OS-EXT-STS:vm_state         | building                                  |
| OS-SRV-USG:launched_at      | None                                      |
| OS-SRV-USG:terminated_at    | None                                      |
| accessIPv4                  |                                           |
| accessIPv6                  |                                           |
| addresses                   |                                           |
| adminPass                   | 6ZtJ2okTBG28                              |
| config_drive                |                                           |
| created                     | 2022-07-21T13:22:29Z                      |
| flavor                      | m1.tiny (1)                               |
| hostId                      |                                           |
| id                          | 51ee0c05-242f-41a5-ba20-b10dc4621fdb      |
| image                       | apressinst3_snap (81d0b487-6384-4759-82b2-f0cfff075897)                        |
| key_name                    | apresskey1                                |
| name                        | apressinst_snap                           |
| progress                    | 0                                         |
| project_id                  | 9e0c535c2240405b989afa450681df18          |
| properties                  |                                           |
| security_groups             | name='7748dc9f-1573-4225-a51e-8fc6328aafc0' |
| status                      | BUILD                                     |
| updated                     | 2022-07-21T13:22:29Z                      |
| user_id                     | a20b5a5995b740ff90034297335b330a          |
| volumes_attached            |                                           |
+-----------------------------+-------------------------------------------+
```

你可以使用 Horizon 创建实例快照，如图 7-7 的对话框所示。

![](img/418972_2_En_7_Fig7_HTML.png)

截图展示了用于创建快照的弹出菜单。

**图 7-7** – 创建快照示例



## 管理配额

配额限制了可用资源的数量。每个租户允许的默认资源数量在主配置文件 `/etc/nova/nova.conf` 中定义。以下是一个示例。

```
[quota]
# 配额选项允许在 OpenStack 部署中管理配额。
# 每个项目允许的实例数量。
# 最小值：-1
instances=10
# 每个项目允许的实例核心数或 vCPU 数量。
# 最小值：-1
cores=20
# 每个项目允许的实例 RAM 大小（以兆字节计）。
# 最小值：-1
ram=51200
# 每个实例允许的元数据项数量。
# 最小值：-1
metadata_items=128
# 允许注入的文件数量。
# 最小值：-1
injected_files=5
# 每个注入文件允许的字节数。
# 最小值：-1
injected_file_content_bytes=10240
# 注入文件路径的最大允许长度。
# 最小值：-1
injected_file_path_length=255
# 每个用户允许的最大密钥对数量。
# 最小值：-1
key_pairs=100
# 每个项目允许的最大服务器组数量。
# 最小值：-1
server_groups=10
# 每个服务器组允许的最大服务器数量。
# 最小值：-1
server_group_members=10
```

管理员可以使用 `openstack quota list` 命令检索每个项目允许的默认资源数量。以下是一个示例。

```
$ openstack quota list --compute --detail
+-----------------------------+--------+----------+-------+
| 资源                        | 使用中 | 已预留   | 限制  |
+-----------------------------+--------+----------+-------+
| cores                       |      0 |        0 |    20 |
| fixed_ips                   |      0 |        0 |    -1 |
| floating_ips                |      0 |        0 |    -1 |
| injected_file_content_bytes |      0 |        0 | 10240 |
| injected_file_path_bytes    |      0 |        0 |   255 |
| injected_files              |      0 |        0 |     5 |
| instances                   |      0 |        0 |    10 |
| key_pairs                   |      0 |        0 |   100 |
| metadata_items              |      0 |        0 |   128 |
| ram                         |      0 |        0 | 51200 |
| security_group_rules        |      0 |        0 |    -1 |
| security_groups             |      0 |        0 |    -1 |
| server_group_members        |      0 |        0 |    10 |
| server_groups               |      0 |        0 |    10 |
+-----------------------------+--------+----------+-------+
```

用户可以在项目的“概览”页面上以图形视图查看部分当前配额，如图 7-8 所示。

![](img/418972_2_En_7_Fig8_HTML.png)

一张 OpenStack 控制面板的截图，展示了当前配额状态的概览。

**图 7-8** 用户当前配额状态的概览

管理员可以在 Horizon 中按项目管理配额，方法是导航到“身份” ➤ “项目” ➤ “修改配额”，然后访问项目名称右侧的下拉菜单。

## 获取 Nova 统计信息

首先，我们获取所有虚拟机管理程序的列表。

```
$ openstack hypervisor list
+----+---------------------+-----------------+----------------+-------+
| ID | 管理程序主机名       | 管理程序类型    | 主机 IP        | 状态  |
+----+---------------------+-----------------+----------------+-------+
|  1 | rdo.test.local      | QEMU            | 192.168.122.10 | up    |
+----+---------------------+-----------------+----------------+-------+
```

要获取主机上运行的所有实例的资源使用情况摘要，请使用以下命令。

```
$ openstack hypervisor show rdo.test.local
+----------------------+-------------------------------------+
| 字段                 | 值                                 |
+----------------------+-------------------------------------+
| current_workload     | 0                                   |
| aggregates           | []                                  |
| cpu_info             | arch='x86_64', features=''smep',.. |
| disk_available_least | 49                                  |
| free_disk_gb         | 57                                  |
| free_ram_mb          | 30527                               |
| host_ip              | 192.168.122.10                      |
| host_time            | 16:02:08                            |
| hypervisor_hostname  | rdo.test.local                      |
| hypervisor_type      | QEMU                                |
| hypervisor_version   | 7000000                             |
| id                   | 1                                   |
| load_average         | 0.69, 0.57, 0.45                    |
| local_gb             | 59                                  |
| local_gb_used        | 2                                   |
| memory_mb            | 32063                               |
| memory_mb_used       | 1536                                |
| running_vms          | 2                                   |
| service_host         | rdo.test.local                      |
| service_id           | 8                                   |
| state                | up                                  |
| status               | enabled                             |
| uptime               | 1:50                                |
| users                | 1                                   |
| vcpus                | 8                                   |
| vcpus_used           | 2                                   |
+----------------------+-------------------------------------+
```

你可以使用 `--all-projects` 选项以管理员身份搜索所有项目中的所有虚拟机。

```
$ openstack server list --all-projects
+--------------------------------------+-----------------+--------+----------------------+---------------------+---------+
| ID                                   | 名称            | 状态   | 网络                 | 镜像                | 规格    |
+--------------------------------------+-----------------+--------+----------------------+---------------------+---------+
| 51ee0c05-242f-41a5-ba20-b10dc4621fdb | apressinst_snap | ACTIVE | demo-net=172.16.0.25 | apressinst3_snap    | m1.tiny |
| b360f5a5-b528-4f77-bdc7-3676ffcf0dff | apressinst3     | ACTIVE | demo-net=172.16.0.48 | cirros-0.5.2-x86_64 | m1.tiny |
+--------------------------------------+-----------------+--------+----------------------+---------------------+---------+
```

作为管理员，你可以在 Horizon 中看到所有虚拟机管理程序的总体视图，如图 [7-9 所示。

![](img/418972_2_En_7_Fig9_HTML.png)

一张 OpenStack 控制面板的截图，右侧展示了虚拟机管理程序摘要。

**图 7-9** 虚拟机管理程序摘要图片示例

对于一些底层操作，你可能希望使用旧的 `nova` 命令。如果需要，你可以轻松获取任何实例的诊断信息。


```
```
$ nova diagnostics 51ee0c05-242f-41a5-ba20-b10dc4621fdb
+----------------+----------------------------------------------+
| 属性           | 值                                           |
+----------------+----------------------------------------------+
| config_drive   | False                                        |
| cpu_details    | [{"id": 0, "time": 13890000000, "utilisation": null}]                        |
| disk_details   | [{"read_bytes": 29513728, "read_requests": 5022, "write_bytes": 450560,                 |
|                | "write_requests": 56, "errors_count": -1}]   |
| driver         | libvirt                                      |
| hypervisor     | qemu                                         |
| hypervisor_os  | linux                                        |
| memory_details | {"maximum": 0, "used": 0}                    |
| nic_details    | [{"mac_address": "fa:16:3e:19:3d:f9", "rx_octets": 11097, "rx_errors": 0,          |
|                | "rx_drop": 0, "rx_packets": 123, "rx_rate": null, "tx_octets": 9746,                     |
|                | "tx_errors": 0, "tx_drop": 0, "tx_packets": 83, "tx_rate": null}]                        |
| num_cpus       | 1                                            |
| num_disks      | 1                                            |
| num_nics       | 1                                            |
| state          | running                                      |
| uptime         | 66626                                        |
+----------------+----------------------------------------------+
```

最后，您可以获取每个租户的统计数据摘要。

```
$ nova usage-list
Usage from 2022-06-24 to 2022-07-23:
+-----------+---------+---------------+-----------+----------------+
| 租户 ID                         | 服务器数 | RAM MiB-小时  | CPU 小时  | 磁盘 GiB-小时  |
+-----------+---------+---------------+-----------+----------------+
| 9e0c535c2240405b989afa450681df18 | 3       | 30456.67      | 59.49     | 59.49          |
+-----------+---------+---------------+-----------+----------------+
```

## 验证操作并管理 Nova 计算服务器

您可以使用 `systemctl` 命令检查所有 Nova 服务器是否已启动并处于活动状态。

```
