# 9. 块存储

本章涵盖了认证 OpenStack 管理员考试要求的 10% 内容。块存储是私有云中数据可靠性的关键主题。正如你将在这章中了解到的，如果不使用块存储，你就无法构建高可用的静态解决方案。

## Cinder 的架构与组件

实例默认使用临时卷。这类卷不会保存对它所做更改，在当前用户放弃控制后，会恢复至原始状态。在 OpenStack 云中永久存储数据的方法之一是使用名为 `Cinder` 的块存储服务。该服务在功能上与 Amazon EBS 服务类似。

图 9-1 展示了 `Cinder` 的主要组件。

![Cinder 架构图](img/418972_2_En_9_Fig1_HTML.jpg)

**图 9-1** `Cinder` 架构

OpenStack 块存储服务由四个作为 GNU/Linux 守护进程实现的服务组成。

- `cinder-api` 是一个 API 服务，为 API 请求提供 HTTP 端点。在撰写本文时，云环境支持并要求使用两个 API 版本。`Cinder` 提供了六个端点。`cinder-api` 会验证传入请求的身份要求，然后通过消息代理将它们路由到 `cinder-volume` 以执行操作。

- `cinder-scheduler` 从消息队列中读取请求，并选择最佳的存储提供者节点来创建或管理卷。

- `cinder-volume` 通过驱动程序与存储后端协同工作。`cinder-volume` 从调度器获取请求，并响应发送到块存储服务以维护状态的读写请求。您可以同时使用多个后端。对于每个后端，您需要一个或多个专用的 `cinder-volume` 服务。

- `cinder-backup` 通过驱动程序架构与备份后端协同工作。

`Cinder` 使用块存储提供者进行存储。支持的驱动程序列表位于 [`https://docs.openstack.org/cinder/latest/reference/support-matrix.xhtml`](https://docs.openstack.org/cinder/latest/reference/support-matrix.xhtml)。`Cinder` 有许多存储提供者，例如 LVM/iSCSI、Ceph、NFS、Swift，以及来自 EMC、HPE、IBM 等厂商的专有存储。

让我们来看看 OpenStack 节点上的这些服务。

```
# systemctl | grep cinder | grep running
openstack-cinder-api.service                                                        loaded active running   OpenStack Cinder API Server
openstack-cinder-backup.service                                                     loaded active running   OpenStack Cinder Backup Server
openstack-cinder-scheduler.service                                                  loaded active running   OpenStack Cinder Scheduler Server
openstack-cinder-volume.service                                                     loaded active running   OpenStack Cinder Volume Server
```

您可以使用 `openstack volume service list` 命令来查询 `Cinder` 服务的状态。

```
$ source keystonerc_admin
$ openstack volume service list
+------------------+--------------------+------+---------+-------+---------------------------+
| Binary           | Host               | Zone | Status  | State | Updated At                 |
+------------------+--------------------+------+---------+-------+---------------------------+
| cinder-scheduler | rdo.test.local     | nova | enabled | up    | 2022-07-25T11:49:23.000000 |
| cinder-volume    | rdo.test.local@lvm | nova | enabled | up    | 2022-07-25T11:49:25.000000 |
| cinder-backup    | rdo.test.local     | nova | enabled | up    | 2022-07-25T11:49:29.000000 |
+------------------+--------------------+------+---------+-------+---------------------------+
```

检查环境后，您可以看到所有服务都在一台主机上运行。在生产环境中，更常见的是将 `cinder-volume` 服务运行在独立的存储节点上。在测试环境中，`Cinder` 使用 Linux 逻辑卷管理器（LVM）后端以及由 Targetcli ([`http://linux-iscsi.org/wiki/Targetcli`](http://linux-iscsi.org/wiki/Targetcli)) 提供的 iSCSI 目标。

```
# systemctl | grep target.service
target.serviceloaded active exited    Restore LIO kernel target configuration
```

现在让我们浏览一下 `Cinder` 的主配置文件 `/etc/cinder/cinder.conf`。表 9-1 展示了该配置文件中的主要配置选项。

**表 9-1** `/etc/cinder/cinder.conf` 中的主要配置选项

| 配置选项示例 | 描述 |
| --- | --- |
| `[DEFAULT] my_ip = 192.168.122.10` | 默认的 `Cinder` 主机名或 IP |
| `backup_driver=cinder.backup.drivers.swift.SwiftBackupDriver` | 用于备份的驱动程序 |
| `[keystone_authtoken] www_authenticate_uri=http://192.168.122.10:5000/ auth_type=password auth_url=http://192.168.122.10:5000 username=cinder password=password user_domain_name=Default project_name=services project_domain_name=Default` | 认证参数：端点以及其他参数，如默认项目名称、域名、服务的项目名称以及 `Cinder` 用户的账户信息 |
| `[DEFAULT] backup_swift_url=http://192.168.122.10:8080/v1/AUTH_ backup_swift_container=volumebackups backup_swift_object_size = 52428800 backup_swift_retry_attempts = 3 backup_swift_retry_backoff = 2` | Swift 端点的 URL 和其他 Swift 参数，例如要使用的 Swift 容器名称、最大对象大小、Swift 操作的重试次数以及 Swift 重试之间的回退时间（秒） |
| `[DEFAULT] enabled_backends = lvm` | 要使用的后端名称列表 |
| `[database] connection = mysql+pymysql:// cinder:password@10.0.2.15/cinder` | 用于连接数据库的连接字符串 |

| `transport_url=rabbit://guest:guest@192.168.122.10:5672/` | RabbitMQ 代理地址、端口、用户名和密码 |

| `[lvm] target_helper=lioadm` | 要使用的 iSCSI 目标用户空间工具（较旧的`tgtadm`是默认的；`lioadm`用于现代 LIO iSCSI 支持） |

| `[lvm] volume_group=cinder-volumes target_ip_address=192.168.122.10 volume_driver=cinder.volume.drivers.lvm.LVMVolumeDriver volumes_dir=/var/lib/cinder/volumes volume_backend_name=lvm` | LVM 后端选项：LVM 卷组名称、iSCSI 目标 IP 地址、卷驱动程序、卷配置文件存储目录以及给定驱动程序实现的后端名称 |

## 管理卷并将其挂载到 Nova 实例

让我们从创建卷开始示例。可以使用两个 CLI 命令：`openstack`或`cinder`。此外，还可以使用 Horizon Web 客户端。以下是使用`cinder`命令的示例。

```
$ source keystonerc_demo
$ cinder create --display-name apresstest1 1
+--------------------------------+--------------------------------------+
| Property                       | Value                                |
+--------------------------------+--------------------------------------+
| attachments                    | []                                   |
| availability_zone              | nova                                 |
| bootable                       | false                                |
| cluster_name                   | None                                 |
| consistencygroup_id            | None                                 |
| consumes_quota                 | True                                 |
| created_at                     | 2022-07-25T12:56:57.000000           |
| description                    | None                                 |
| encrypted                      | False                                |
| group_id                       | None                                 |
| id                             | 0f812c6f-5531-42e5-b0ff-e9f2e6492e19 |
| metadata                       | {}                                   |
| migration_status               | None                                 |
| multiattach                    | False                                |
| name                           | apresstest1                          |
| os-vol-host-attr:host          | None                                 |
| os-vol-mig-status-attr:migstat | None                                 |
| os-vol-mig-status-attr:name_id | None                                 |
| os-vol-tenant-attr:tenant_id   | 27cdeded89d24fb49c11030b8cc87f15     |
| provider_id                    | None                                 |
| replication_status             | None                                 |
| service_uuid                   | None                                 |
| shared_targets                 | True                                 |
| size                           | 1                                    |
| snapshot_id                    | None                                 |
| source_volid                   | None                                 |
| status                         | creating                             |
| updated_at                     | None                                 |
| user_id                        | a037e26c68ba406eaf6c3a1ec87227de     |
| volume_type                    | iscsi                                |
| volume_type_id                 | c046dd89-6319-4486-bdf1-455cbb2099f9 |
+--------------------------------+--------------------------------------+
```

下一个示例展示了通用`openstack`命令的使用方法。


```
$ openstack volume create --size 1 apresstest2
+---------------------+--------------------------------------+
| Field               | Value                                |
+---------------------+--------------------------------------+
| attachments         | []                                   |
| availability_zone   | nova                                 |
| bootable            | false                                |
| consistencygroup_id | None                                 |
| created_at          | 2022-07-25T12:57:56.570242           |
| description         | None                                 |
| encrypted           | False                                |
| id                  | 2f223049-85da-4d72-a18d-d3212a173b94 |
| migration_status    | None                                 |
| multiattach         | False                                |
| name                | apresstest2                          |
| properties          |                                      |
| replication_status  | None                                 |
| size                | 1                                    |
| snapshot_id         | None                                 |
| source_volid        | None                                 |
| status              | creating                             |
| type                | iscsi                                |
| updated_at          | None                                 |
| user_id             | a037e26c68ba406eaf6c3a1ec87227de     |
+---------------------+--------------------------------------+
```

现在你可以检查两个卷是否已创建并可用。

```
$ openstack volume list
+--------------------------------------+-------------+-----------+------+-------------+
| ID                                   | Name        | Status    | Size | Attached to |
+--------------------------------------+-------------+-----------+------+-------------+
| 2f223049-85da-4d72-a18d-d3212a173b94 | apresstest2 | available |    1 |             |
| 0f812c6f-5531-42e5-b0ff-e9f2e6492e19 | apresstest1 | available |    1 |             |
+--------------------------------------+-------------+-----------+------+-------------+
```

如前所述，Cinder 在测试环境中使用 Linux LVM。你可以使用 `lvs` 命令轻松验证这一事实。如下所示，`cinder-volumes` 组中存在两个 LVM 卷，其名称包含 OpenStack 卷的 ID。

```
# lvs
...
volume-0f812c6f-5531-42e5-b0ff-e9f2e6492e19 cinder-volumes Vwi-a-tz--   1.00g cinder-volumes-pool        0.00
volume-2f223049-85da-4d72-a18d-d3212a173b94 cinder-volumes Vwi-a-tz--   1.00g cinder-volumes-pool        0.00
...
```

注意

`lvs` 命令报告有关逻辑卷的信息。对于现代 GNU/Linux 发行版而言，LVM 是创建块设备抽象层的常用方法。LVM 可以创建、删除、调整大小、镜像或快照逻辑卷。逻辑卷由卷组创建，而卷组通常由物理设备创建。如果你不熟悉 LVM，可以从 LVM 的手册页开始了解（在 Linux 提示符下输入 `man lvm`）。

你也可以在 Horizon Web 界面中管理现有卷和创建新卷。如果你以用户身份操作，请转到 **项目** ➤ **卷** ➤ **卷**；如果你希望以管理员身份查看所有卷，请转到 **管理** ➤ **卷** ➤ **卷**。每种情况下，可用的选项子集各不相同。不同 Web 界面截图的示例如图 9-2 和图 9-3 所示。

![OpenStack 仪表板截图，显示了面向管理员的卷视图。](img/418972_2_En_9_Fig3_HTML.png)

图 9-3 Horizon Web 界面中面向管理员的卷视图

![OpenStack 仪表板截图，显示了面向普通用户的卷视图。](img/418972_2_En_9_Fig2_HTML.png)

图 9-2 Horizon Web 界面中面向普通用户的卷视图

删除卷就像创建卷一样简单。例如，`openstack` CLI 命令可以删除一个卷，如下列代码所示。

```
$ openstack volume delete apresstest2
```

图 9-4 展示了 Horizon 用户界面中使用的卷创建对话框。在下拉菜单中，你可以看到用于创建镜像的额外选项。你可以通过从头创建卷的方式，从另一个卷或从镜像创建卷。对于这些操作，会使用 `openstack` CLI 命令的 `--image` 和 `--source` 选项。

![一张 OpenStack 仪表板的截图，显示了创建卷的弹出菜单。](img/418972_2_En_9_Fig4_HTML.png)

图 9-4 从 Horizon Web 界面视图创建卷

以下是从 Glance 镜像创建卷的示例。


```
$ openstack volume create --size 1 --image cirros-0.5.2-x86_64 apresstest3
+---------------------+--------------------------------------+
| Field               | Value                                |
+---------------------+--------------------------------------+
| attachments         | []                                   |
| availability_zone   | nova                                 |
| bootable            | false                                |
| consistencygroup_id | None                                 |
| created_at          | 2022-07-25T13:19:09.353608           |
| description         | None                                 |
| encrypted           | False                                |
| id                  | d5e3b873-44ed-4235-a492-8acef2807d67 |
| multiattach         | False                                |
| name                | apresstest3                          |
| properties          |                                      |
| replication_status  | None                                 |
| size                | 1                                    |
| snapshot_id         | None                                 |
| source_volid        | None                                 |
| status              | creating                             |
| type                | iscsi                                |
| updated_at          | None                                 |
| user_id             | a20b5a5995b740ff90034297335b330a     |
+---------------------+--------------------------------------+
```

你可以使用 `openstack volume show` 命令并指定镜像名称或 ID 来查看卷的属性。

卷本身是无用的。让我们尝试启动一个新的虚拟机实例，并从该虚拟机内部访问一个卷。

```
$ openstack server create --image cirros-0.5.2-x86_64 --flavor m1.tiny --network demo-net --security-group apress-sgroup --key-name apresskey1 apressinst
...
$ openstack server list
+--------------------------------------+------------+--------+----------------------+---------------------+---------+
| ID                                   | Name       | Status | Networks             | Image               | Flavor  |
+--------------------------------------+------------+--------+----------------------+---------------------+---------+
| 2f1c85bd-c680-4e7b-afa4-2367b15c9fb8 | apressinst | ACTIVE | demo-net=172.16.0.42 | cirros-0.5.2-x86_64 | m1.tiny |
+--------------------------------------+------------+--------+----------------------+---------------------+---------+
```

现在，你可以将 `apresstest1` 卷附加到 `apresstestinstance1` 实例上。

```
$ openstack server add volume apressinst apresstest3
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| ID                    | d5e3b873-44ed-4235-a492-8acef2807d67 |
| Server ID             | 2f1c85bd-c680-4e7b-afa4-2367b15c9fb8 |
| Volume ID             | d5e3b873-44ed-4235-a492-8acef2807d67 |
| Device                | /dev/vdb                             |
| Tag                   | None                                 |
| Delete On Termination | False                                |
+-----------------------+--------------------------------------+
$ openstack volume list
+--------------------------------------+-------------+-----------+------+-------------------------------------+
| ID                                   | Name        | Status    | Size | Attached to                         |
+--------------------------------------+-------------+-----------+------+-------------------------------------+
| d5e3b873-44ed-4235-a492-8acef2807d67 | apresstest3 | in-use    |    1 | Attached to apressinst on /dev/vdb  |
+--------------------------------------+-------------+-----------+------+-------------------------------------+
```

你可以使用 `openstack server remove volume` 命令之一来分离卷，如下所示。

```
$ openstack server remove volume apressinst apresstest3
```

## 为块存储创建卷组

认证的 OpenStack 管理员考试目标之一是创建用于块存储的 LVM 卷组。这非常简单，但你需要了解硬盘分区和 LVM 层级结构。

# 添加新块设备与管理配额

假设你当前的存储中没有空闲空间。首先，你需要向控制器虚拟机添加一个新的块设备（本例中为虚拟硬盘）。通常，之后你需要重启虚拟机。

然后，你需要找到新的设备名称。设备名称指的是整个磁盘。当使用支持虚拟化的磁盘驱动程序时，设备名称可以是`/dev/sda`、`/dev/sdb`等。例如，如果你在 GNU/Linux 中使用原生的基于 KVM 的虚拟化，以下代码会显示相应的设备名称。

```
# fdisk -l | grep [vs]d
Disk /dev/vda: 100 GiB, 107374182400 bytes, 209715200 sectors
/dev/vda1  *       2048   2099199   2097152   1G 83 Linux
/dev/vda2       2099200 209715199 207616000  99G 8e Linux LVM
Disk /dev/vdb: 20 GiB, 21474836480 bytes, 41943040 sectors
```

你可以看到新的 20 GB 磁盘`/dev/vdb`没有分区。让我们为整个磁盘创建一个分区。

```
# fdisk /dev/vdb
Welcome to fdisk (util-linux 2.37.4).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.
Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0x26a41428.
Command (m for help): n [ENTER]
Partition type:
p   primary (0 primary, 0 extended, 4 free)
e   extended
Select (default p): p  [ENTER]
Partition number (1-4, default 1): [ENTER]
First sector (2048-41943039, default 2048): [ENTER]
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-41943039, default 41943039): [ENTER]
Partition 1 of type Linux and of size 96.7 GiB is set
```

在将更改保存到分区表之前，你必须将分区类型编号从 83（Linux）更改为 8e（Linux LVM）。

```
Command (m for help): t  [ENTER]
Selected partition 1
Hex code (type L to list all codes): 8e  [ENTER]
Changed type of partition 'Linux' to 'Linux LVM'
Command (m for help): w
The partition table has been altered!
Calling ioctl() to re-read partition table.
Syncing disks.
# partprobe
```

现在，你可以为 LVM 后端创建新的卷组。

```
# vgcreate cinder-volumes-2 /dev/vdb1
Physical volume "/dev/vdb1" successfully created
Volume group "cinder-volumes-2" successfully created
```

新的卷组`cinder-volumes-2`将在本章后面使用。

## 管理配额

可以为 Cinder 卷添加配额。新项目的默认配额在 Cinder 配置文件中设置。表 9-2 列出了部分配置项。

**表 9-2** `/etc/cinder/cinder.conf`中的配额配置选项

| 配置选项示例 | 描述 |
| --- | --- |
| `quota_volumes = 10` | 每个项目允许的卷数量 |
| `quota_snapshots = 10` | 每个项目允许的卷快照数量 |
| `quota_gigabytes = 1000` | 每个项目允许用于卷和快照的总存储容量（以吉字节为单位） |
| `quota_backups = 10` | 每个项目允许的卷备份数量 |
| `quota_backup_gigabytes = 1000` | 每个项目允许用于备份的总存储容量（以吉字节为单位） |

你可以使用`cinder` CLI 命令或 Horizon 网页界面来查看或修改 Cinder 配额。在 Horizon 中，可以通过导航到**身份** ➤ **项目**来查看所有已存在项目的配额。然后，你需要从项目名称右侧的下拉菜单中选择**修改配额**。如果使用命令行操作，你需要知道项目 ID。

```
$ openstack project list
+----------------------------------+----------+
| ID                               | Name     |
+----------------------------------+----------+
| 27cdeded89d24fb49c11030b8cc87f15 | admin    |
| 3a9a59175cce4a74a72c882947e8bc86 | apress   |
| 53d4fd6c5b1d44e89e604957c4df4fc2 | services |
| 9e0c535c2240405b989afa450681df18 | demo     |
+----------------------------------+----------+
```

然后你可以查看 demo 项目的配额。

```
$ cinder quota-show 9e0c535c2240405b989afa450681df18
+-----------------------+-------+
| Property              | Value |
+-----------------------+-------+
| backup_gigabytes      | 1000  |
| backups               | 10    |
| gigabytes             | 1000  |
| gigabytes___DEFAULT__ | -1    |
| gigabytes_iscsi       | -1    |
| groups                | 10    |
| per_volume_gigabytes  | -1    |
| snapshots             | 10    |
| snapshots___DEFAULT__ | -1    |
| snapshots_iscsi       | -1    |
| volumes               | 10    |
| volumes___DEFAULT__   | -1    |
| volumes_iscsi         | -1    |
+-----------------------+-------+
```

结果显示了 demo 项目配额的当前使用情况。

# Cinder 配额管理与备份恢复

## 配额查询与更新

查看指定项目的 Cinder 服务配额使用情况：

```
$ cinder quota-usage 9e0c535c2240405b989afa450681df18
+-----------------------+--------+----------+-------+-----------+
| Type                  | In_use | Reserved | Limit | Allocated |
+-----------------------+--------+----------+-------+-----------+
| backup_gigabytes      | 0      | 0        | 1000  |           |
| backups               | 0      | 0        | 10    |           |
| gigabytes             | 2      | 0        | 1000  |           |
| gigabytes___DEFAULT__ | 0      | 0        | -1    |           |
| gigabytes_iscsi       | 2      | 0        | -1    |           |
| groups                | 0      | 0        | 10    |           |
| per_volume_gigabytes  | 0      | 0        | -1    |           |
| snapshots             | 0      | 0        | 10    |           |
| snapshots___DEFAULT__ | 0      | 0        | -1    |           |
| snapshots_iscsi       | 0      | 0        | -1    |           |
| volumes               | 2      | 0        | 10    |           |
| volumes___DEFAULT__   | 0      | 0        | -1    |           |
| volumes_iscsi         | 2      | 0        | -1    |           |
+-----------------------+--------+----------+-------+-----------+
```

你需要提供配额名称和建议值来更新指定项目的 Cinder 服务配额。

```
$ cinder quota-update --snapshots 17 9e0c535c2240405b989afa450681df18
+-----------------------+-------+
| Property              | Value |
+-----------------------+-------+
| backup_gigabytes      | 1000  |
| backups               | 10    |
| gigabytes             | 1000  |
| gigabytes___DEFAULT__ | -1    |
| gigabytes_iscsi       | -1    |
| groups                | 10    |
| per_volume_gigabytes  | -1    |
| snapshots             | 17    |
| snapshots___DEFAULT__ | -1    |
| snapshots_iscsi       | -1    |
| volumes               | 10    |
| volumes___DEFAULT__   | -1    |
| volumes_iscsi         | -1    |
+-----------------------+-------+
```

要移除该项目的所有配额，请使用 `quota-delete` 命令。

```
$ cinder quota-delete 9e0c535c2240405b989afa450681df18
```

## 备份与恢复卷和快照

你可以创建完整卷备份或增量备份（从 Liberty 版本开始支持）。如果备份的关联元数据存在于 Cinder 数据库中，则可以从备份中恢复卷。

你可以使用 `openstack volume backup create` 命令。

```
$ openstack volume backup create apresstest1
+-------+--------------------------------------+
| Field | Value                                |
+-------+--------------------------------------+
| id    | 9dffa586-53b4-40d4-967a-87b910dd3dbb |
| name  | None                                 |
+-------+--------------------------------------+
```

可以使用以下命令检查现有备份的状态。

```
$ openstack volume backup list
+--------------------------------------+------+-------------+-----------+------+
| ID                                   | Name | Description | Status    | Size |
+--------------------------------------+------+-------------+-----------+------+
| 9dffa586-53b4-40d4-967a-87b910dd3dbb | None | None        | creating  |    1 |
+--------------------------------------+------+-------------+-----------+------+
$ openstack volume backup list
+--------------------------------------+------+-------------+-----------+------+
| ID                                   | Name | Description | Status    | Size |
+--------------------------------------+------+-------------+-----------+------+
| 9dffa586-53b4-40d4-967a-87b910dd3dbb | None | None        | available |    1 |
+--------------------------------------+------+-------------+-----------+------+
```

默认情况下，所有备份都会存储到 Swift 对象存储中。你可以检查 `volumesbackup` 容器及其内部的对象。

```
$ swift list
apress_cont1
apress_cont2
volumebackups
$ swift list volumesbackup
volume_41b8ab16-a8e0-412f-8d37-f235f3036264/20220726121502/az_nova_backup_9dffa586-53b4-40d4-967a-87b910dd3dbb-00001
volume_41b8ab16-a8e0-412f-8d37-f235f3036264/20220726121502/az_nova_backup_9dffa586-53b4-40d4-967a-87b910dd3dbb-00002
...
```

恢复现有备份的过程与备份过程类似。

```
$ openstack volume backup restore 9dffa586-53b4-40d4-967a-87b910dd3dbb apresstest1
+-------------+--------------------------------------+
| Field       | Value                                |
+-------------+--------------------------------------+
| backup_id   | 9dffa586-53b4-40d4-967a-87b910dd3dbb |
| volume_id   | 41b8ab16-a8e0-412f-8d37-f235f3036264 |
| volume_name | apresstest1                          |
+-------------+--------------------------------------+
```

## 管理卷快照

使用卷快照是创建现有卷备份的另一种方法。卷快照提供了一种获取卷的非中断副本的方式。快照存储在`Cinder`的后端存储系统中，与备份存储在`Swift`对象存储中不同。在默认安装中，`LVM`负责创建快照。不要将`Cinder`快照与`Nova`快照混淆。当虚拟机使用卷时，你也可以使用快照，但从一致性角度来看，最好在创建快照时卷未连接到任何实例。此外，也可以从快照创建新卷。

让我们看一些如何使用`Cinder`快照的示例。首先，你需要知道卷的 ID 或名称。

```
$ openstack volume list
+--------------------------------------+-------------+-----------+------+-------------+
| ID                                   | Name        | Status    | Size | Attached to |
+--------------------------------------+-------------+-----------+------+-------------+
| 41b8ab16-a8e0-412f-8d37-f235f3036264 | apresstest1 | available |    1 |             |
+--------------------------------------+-------------+-----------+------+-------------+
```

接下来，可以输入命令来创建快照。

```
$ openstack volume snapshot create --volume apresstest1 apresstest1_snap1
+-------------+--------------------------------------+
| Field       | Value                                |
+-------------+--------------------------------------+
| created_at  | 2022-07-26T13:04:23.663393           |
| description | None                                 |
| id          | 1c2daa2e-8b23-4992-acb9-286c0a8c589a |
| name        | apresstest1_snap1                    |
| properties  |                                      |
| size        | 1                                    |
| status      | creating                             |
| updated_at  | None                                 |
| volume_id   | 41b8ab16-a8e0-412f-8d37-f235f3036264 |
+-------------+--------------------------------------+
```

然后，你需要确认快照已创建。

```
$ openstack volume snapshot list
+--------------------------------------+-------------------+-------------+-----------+------+
| ID                                   | Name              | Description | Status    | Size |
+--------------------------------------+-------------------+-------------+-----------+------+
| 1c2daa2e-8b23-4992-acb9-286c0a8c589a | apresstest1_snap1 | None        | available |    1 |
+--------------------------------------+-------------------+-------------+-----------+------+
```

现在，你可以查看快照的详细信息。

```
$ openstack volume snapshot show apresstest1_snap1
+--------------------------------------------+--------------------------------------+
| Field                                      | Value                                |
+--------------------------------------------+--------------------------------------+
| created_at                                 | 2022-07-26T13:04:23.000000           |
| description                                | None                                 |
| id                                         | 1c2daa2e-8b23-4992-acb9-286c0a8c589a |
| name                                       | apresstest1_snap1                    |
| os-extended-snapshot-attributes:progress   | 100%                                 |
| os-extended-snapshot-attributes:project_id | 9e0c535c2240405b989afa450681df18     |
| properties                                 |                                      |
| size                                       | 1                                    |
| status                                     | available                            |
| updated_at                                 | 2022-07-26T13:04:24.000000           |
| volume_id                                  | 41b8ab16-a8e0-412f-8d37-f235f3036264 |
+--------------------------------------------+--------------------------------------+
```

最后，你可以从快照创建新卷。在创建过程中，你可以以 GB 为单位指定新卷的大小。


## 创建卷

```
$ openstack volume create --snapshot apresstest1_snap1 --size 1 apresstest2_from_snap
+---------------------+--------------------------------------+
| Field               | Value                                |
+---------------------+--------------------------------------+
| attachments         | []                                   |
| availability_zone   | nova                                 |
| bootable            | false                                |
| consistencygroup_id | None                                 |
| created_at          | 2022-07-26T13:24:52.301501           |
| description         | None                                 |
| encrypted           | False                                |
| id                  | f7960041-ca6e-4b11-ade3-2df2b81d02a2 |
| multiattach         | False                                |
| name                | apresstest2_from_snap                |
| properties          |                                      |
| replication_status  | None                                 |
| size                | 1                                    |
| snapshot_id         | 1c2daa2e-8b23-4992-acb9-286c0a8c589a |
| source_volid        | None                                 |
| status              | creating                             |
| type                | iscsi                                |
| updated_at          | None                                 |
| user_id             | a20b5a5995b740ff90034297335b330a     |
+---------------------+--------------------------------------+
```

如有需要，你也可以删除快照。

```
$ openstack volume snapshot delete apresstest1_snap1
```

图 9-5 展示了 Horizon Web 用户界面中的“卷快照”选项卡。

![img/418972_2_En_9_Fig5_HTML.png](img/418972_2_En_9_Fig5_HTML.png)

一张 OpenStack 仪表盘的截图展示了右侧的卷快照。

**图 9-5** 在 Horizon Web 界面视图中使用快照

## 设置存储池

`Cinder`允许你同时使用多个存储池和存储驱动。你可以在`Cinder`的支持矩阵网页（[`https://docs.openstack.org/cinder/latest/reference/support-matrix.xhtml`](https://docs.openstack.org/cinder/latest/reference/support-matrix.xhtml)）上找到包含超过 50 个存储驱动的列表。

当使用两个或更多相同或不同类型驱动的后端时，你必须在`cinder.conf`配置文件的`[DEFAULT]`部分中列举所有后端。

```
[DEFAULT]
enabled_backends = lvmA, lvmB, nfsA
```

你需要为每个后端添加包含特定后端信息的部分。以下是一个包含两个 LVM 后端和一个 NFS 后端的示例。

```
[lvmA]
volume_group=cinder-volumes-1
volume_driver=cinder.volume.drivers.lvm.LVMISCSIDriver
volume_backend_name=LVM
[lvmB]
volume_group=cinder-volumes-2
volume_driver=cinder.volume.drivers.lvm.LVMISCSIDriver
volume_backend_name=LVM
[nfsA]
nfs_shares_config=/etc/cinder/shares.txt
volume_driver=cinder.volume.drivers.nfs.NfsDriver
volume_backend_name=NFS
```

如果你希望授予用户选择在哪个后端创建其卷的权限，那么管理员必须定义一个卷类型。

```
$ source ∼/keystonerc_admin
$ cinder type-create lvm1
$ cinder type-create lvm2
$ cinder type-create nfs1
$ cinder type-key lvm1 set volume_backend_name=lvmA
$ cinder type-key lvm2 set volume_backend_name=lvmB
$ cinder type-key nfs1 set volume_backend_name=nfsA
```

## 总结

你不会找到任何一个没有块存储服务的生产级 OpenStack 部署。掌握这项服务知识，在通过考试后的实际工作中将非常有用。

下一章将探讨一些故障排除技术。

## 复习题

1.  在典型的安装中，存在多少个`cinder-volume`服务？

    1.  一个

    2.  至少三个

    3.  每个存储后端一个

    4.  每个数据库实例一个

2.  哪个命令会创建一个名为`test`、大小为 1 GB 的卷？

    1.  `openstack volume create test 1`

    2.  `cinder create --name test`

    3.  `openstack volumes create --size 1 test`

    4.  `cinder create --display-name test 1`

3.  Linux LVM 的分区号是多少？

    1.  82

    2.  8e

    3.  83

    4.  1F

4.  Cinder 备份与快照有何不同？（选择两项。）

    1.  备份存储在 Glance 中。

    2.  备份存储在 Swift 中。

    3.  备份不能是增量的。

    4.  备份可以是增量的。

### 答案

1.  C

2.  D

3.  B

4.  B 和 D
