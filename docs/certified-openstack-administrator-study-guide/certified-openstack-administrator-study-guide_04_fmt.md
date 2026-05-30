# 5. 镜像管理

本章涵盖了认证 OpenStack 管理员考试要求的 5%。它描述了如何使用镜像管理服务。任何 OpenStack 安装都包含此服务。它对于运行虚拟机至关重要。

## Glance 的架构与主要组件

第 4 章提到了作为其他 OpenStack 服务目录的 Keystone 服务。本章将介绍几乎所有 OpenStack 部署中都包含的一个服务——Glance，其目的是充当“镜像即服务”提供者。首先，我们来拆解 Glance 的组件，如图 5-1 所示。

![](img/418972_2_En_5_Fig1_HTML.png)

该图展示了 Glance 架构，包含 OpenStack CLI、Horizon、数据库、nova-compute、Glance API、Keystone 以及存储插件。

**图 5-1** Glance 架构（为避免复杂性，未展示 Cinder 与 Glance 的集成）

Glance 包含两个主要组件。

-   `glance-api` 是一个作为 GNU/Linux 守护进程实现的服务。它接受用于镜像发现、检索和存储的镜像 REST API 调用。

-   **存储插件**用于访问各种类型的存储。

请注意，旧的 `glance-registry` 服务已被弃用。它曾经负责存储、处理和检索镜像元数据。

如图 5-1 所示，Glance 自身不存储镜像。它使用插件进行存储，这些后端可以是本地文件系统、Swift 对象存储、Ceph 存储、NFS（网络文件系统）或其他后端。镜像元数据通常作为 MariaDB 实例存储在 Glance 数据库中。

Glance 支持多种磁盘格式。表 5-1 描述了其中几种。

**表 5-1** Glance 支持的磁盘格式

| 磁盘类型 | 描述 |
| --- | --- |
| `aki` | 一种 Amazon 内核镜像 |
| `ami` | 一种 Amazon 机器镜像 |
| `ari` | 一种 Amazon RAM 磁盘镜像 |
| `iso` | 一种用于光盘（如 CD-ROM）数据内容的存档格式 |
| `qcow2` | 由 QEMU 模拟器支持，可动态扩展并支持写时复制 |
| `raw` | 一种非结构化的磁盘镜像格式（如果你的文件没有扩展名，它可能是 raw 格式） |
| `vdi` | 由 VirtualBox 虚拟机监视器和 QEMU 模拟器支持 |
| `vhd` | VMware、Xen、Microsoft 和 VirtualBox 等虚拟机监视器常用的磁盘格式 |
| `vmdk` | 许多常见虚拟机监视器支持的常用磁盘格式 |

检查一下 OpenStack 控制节点上的 Glance 服务。

```
# systemctl | grep glance
openstack-glance-api.service loaded active running   OpenStack Image Service (code-named Glance) API server
```

如您所见，该服务已启动并正在运行。

当计算服务 Nova 尝试创建新虚拟机时，它通常会向 URL `http://path_to_Glance_service/images/paticular_image_ID` 发送一个 GET 请求。如果 `glance-api` 找到了所请求的镜像，该服务会返回镜像所在的 URL。之后，Nova 将这个链接发送给虚拟机管理程序（Hypervisor）的驱动，虚拟机管理程序会直接下载该镜像。

然后，您需要查看 `glance-api` 的主配置文件 `/etc/glance/glance-api.conf`。

> **提示**
>
> 默认配置文件包含大量注释，是很好的信息来源。但有时，您需要仔细检查配置。您可以使用正则表达式的魔法来移除所有注释，使配置更简洁。例如，`grep -o '^[^#]*' /etc/glance/glance-api.conf` 命令可以将默认文件从 1200 行缩减到 29 行。这能让您的工作更轻松。

Glance 使用数据库来存储元数据。在两个配置文件中，您都能找到如下内容。

```
[database]
...
connection=mysql+pymysql://glance:password@192.168.122.10/glance
```

这是 Glance 数据库的连接 URL。接下来，您需要 Keystone 的认证参数。与其他服务一样，您需要定义基本的认证凭据。

```
[keystone_authtoken]
www_authenticate_uri=http://192.168.122.10:5000/v3
auth_url=http://192.168.122.10:5000
username=glance
password=password
project_name=services
project_domain_name=Default
user_domain_name=Default
[paste_deploy]
flavor=keystone
```

在我们的设置中，Keystone 服务器的 IP 地址是 `192.168.122.10`，您可以看到公共身份 API 端点和管理员身份 API 端点的定义。Glance 用户名、服务租户和密码在配置文件中是明文显示的。为所有配置文件设置正确的权限非常重要，因为其中许多文件都包含明文密码。

此安装的后端使用以下文件。

```
[glance_store]
default_backend=file
[file]
filesystem_store_datadir=/var/lib/glance/images/
```

## 向 OpenStack 实例部署新镜像

您可以从互联网下载各种云就绪镜像。大多数主流 Linux 发行版已为 OpenStack 准备了镜像。表 5-2 列举了几个示例。

**表 5-2** 云就绪镜像

| Linux 发行版或操作系统 | URL |
| --- | --- |
| CirrOS | [`http://download.cirros-cloud.net/`](http://download.cirros-cloud.net/) |
| Ubuntu | [`http://cloud-images.ubuntu.com/`](http://cloud-images.ubuntu.com/) |
| Debian | [`http://cdimage.debian.org/images/cloud/`](http://cdimage.debian.org/images/cloud/) |
| Fedora | [`https://getfedora.org/cloud/download/`](https://getfedora.org/cloud/download/) |
| CentOS Linux 和 Stream | [`http://cloud.centos.org/centos/`](http://cloud.centos.org/centos/) |
| 面向 OpenStack 的 Windows Server 2012 R2 评估版 | [`https://cloudbase.it/windows-cloud-images/`](https://cloudbase.it/windows-cloud-images/) |

出于测试目的，您可以使用 CirrOS，这是一个为在云上进行镜像测试而设计的最小 Linux 发行版。首先，您需要下载镜像：

```
$ wget -P /tmp http://download.cirros-cloud.net/0.5.2/cirros-0.5.2-x86_64-disk.img
```

> **提示**
>
> 在 CirrOS 镜像中，现有帐户的用户名是 `cirros`。密码是 `cubswin`。

在将镜像引入 OpenStack 之前，了解其信息是有益的。使用同名的软件包中的 `qemu-img` 命令。

```
$ qemu-img info /tmp/cirros-0.5.2-x86_64-disk.img
image: /tmp/cirros-0.5.2-x86_64-disk.img
file format: qcow2
virtual size: 112 MiB (117440512 bytes)
disk size: 15.5 MiB
cluster_size: 65536
Format specific information:
compat: 1.1
compression type: zlib
lazy refcounts: false
refcount bits: 16
corrupt: false
extended l2: false
```

您可以从输出中获得以下信息。

-   **file format** 是磁盘格式。

-   **virtual size** 是虚拟机的磁盘大小。

-   **disk size** 是文件的大小。

-   `cluster_size` 是 `qcow2` 的块大小。

-   格式特定信息意味着，在我们的示例中，使用 `qcow2` 时，指定了 `compat: 1.1`；这特指一个新版本的 `qcow2` 镜像，由 QEMU 1.1 版本支持。

然后，您就可以在云中部署镜像了。

```shell
$ openstack image create --file /tmp/cirros-0.5.2-x86_64-disk.img --disk-format qcow2 --container-format bare --public cirros-0.5.2-x86_64
+------------------+-----------------------------------------------------------------+
| 字段             | 值                                                              |
+------------------+-----------------------------------------------------------------+
| container_format | bare                                                            |
| created_at       | 2022-07-14T13:46:20Z                                            |
| disk_format      | qcow2                                                           |
| file             | /v2/images/7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20/file            |
| id               | 7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20                            |
| min_disk         | 0                                                               |
| min_ram          | 0                                                               |
| name             | cirros-0.5.2-x86_64                                             |
| owner            | 27cdeded89d24fb49c11030b8cc87f15                                |
| properties       | os_hidden='False', owner_specified.openstack.md5='',            |
|                  |  owner_specified.openstack.object='images/cirros-0.5.2-x86_64', |
|                  |  owner_specified.openstack.sha256=''                            |
| protected        | False                                                           |
| schema           | /v2/schemas/image                                               |
| status           | queued                                                          |
| tags             |                                                                 |
| updated_at       | 2022-07-14T13:46:20Z                                            |
| visibility       | public                                                          |
+------------------+-----------------------------------------------------------------+
```

在上述命令中，`--public` 表示该镜像可被 OpenStack 云中的每个用户在项目/租户之间使用。要获取镜像的信息，可以使用 `openstack image show` 命令，后跟镜像的 ID 或名称。在此例中，ID 为 `7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20`，名称为 `cirros-0.5.2-x86_64`。

要获取当前用户可用的所有镜像列表，请使用以下命令。

```shell
$ openstack image list
+--------------------------------------+---------------------+--------+
| ID                                   | Name                | Status |
+--------------------------------------+---------------------+--------+
| cb14ee7c-02e4-4274-bd3f-8d81cd139593 | CentOS9             | active |
| ff8ebfb3-7a6e-446c-8fe7-2466b8ebd29b | Ubuntu2210          | active |
| 7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20 | cirros-0.5.2-x86_64 | active |
+--------------------------------------+---------------------+--------+
```

作为管理员，您可以查看云中的所有镜像。

您可以通过 Web 界面（Horizon）在 OpenStack 中创建镜像。请转到 **项目 ➤ 计算 ➤ 镜像**。点击**创建镜像**按钮（见图 5-2）。只有镜像名称、格式和文件是必填项。

![OpenStack 仪表盘截图，说明如何在 Web 界面中创建镜像。](img/418972_2_En_5_Fig2_HTML.png)

**图 5-2** 在 Horizon Web 界面中创建镜像

作为用户管理员，您也可以在 **管理员 ➤ 计算 ➤ 镜像** 页面上查看所有镜像。您可以在此处编辑或添加一些元数据。图 5-3 展示了镜像的项目视图（**项目 ➤ 计算 ➤ 镜像**）。

![OpenStack 仪表盘截图，展示了访问镜像的路径。](img/418972_2_En_5_Fig3_HTML.png)

**图 5-3** Horizon Web 界面中的镜像项目视图

## 管理镜像

表 5-3 列出了 Glance 管理中最常用的命令。在旧版 OpenStack 中，您只能使用 `glance` 命令。此命令将来可能会被废弃。要搜索选项和命令描述，请在子命令末尾添加 `--h`。

**表 5-3** 用于 Glance 管理的 CLI 命令

| 命令 | 命令用途 |
| --- | --- |
| `openstack image create` 或 `glance image-create` | 创建/上传镜像 |
| `openstack image delete` 或 `glance image-delete` | 删除镜像 |
| `openstack image add project` 或 `glance member-create` | 将项目与镜像关联 |
| `openstack image remove project` 或 `glance member-delete` | 解除项目与镜像的关联 |
| `openstack image list` 或 `glance image-list` | 列出可用镜像 |
| `openstack image save` 或 `glance image-download` | 将镜像保存到本地磁盘 |

| `openstack image show` 或 `glance image-show` | 显示镜像详情 |
| `openstack image set` | 设置镜像属性 |
| `glance image-update` | 设置镜像元数据 |

```shell
$ openstack image add project -h
usage: openstack image add project [-h]
[-f {html,json,json,shell,table,value,yaml,yaml}]
[-c COLUMN] [--max-width ]
[--noindent] [--prefix PREFIX]
[--project-domain ]

Associate project with image
positional arguments:
               Image to share (name or ID)
             Project to associate with image (name or ID)
...
```

表 5-3 展示了一些命令的工作方式。

设置好镜像后，您可以下载它。一个简单的示例如下所示。

```shell
$ openstack image save Ubuntu2210 > local_image.img
$ ls -l local_image.img
-rw-rw-r-- 1 andrey andrey 658309120 Jul 14 16:44 local_image.img
```

您可以向镜像添加自己的元数据。例如，以下命令向现有镜像添加了两个新属性。

```shell
$ glance image-update ff8ebfb3-7a6e-446c-8fe7-2466b8ebd29b --property os_name=linux --property contact_person="andrey.markelov@ericsson.com"
+------------------+--------------------------------------+
| Property         | Value                                |
+------------------+--------------------------------------+
| checksum         | e605f3167a2a63e4e7562c6f4b80c28d     |
| contact_person   | andrey.markelov@ericsson.com         |
| container_format | bare                                 |
| created_at       | 2022-07-14T14:29:54Z                 |
| description      | Ubuntu Server 22.10 (Kinetic Kudu)   |
| disk_format      | qcow2                                |
| id               | ff8ebfb3-7a6e-446c-8fe7-2466b8ebd29b |
| min_disk         | 0                                    |
| min_ram          | 0                                    |
| name             | Ubuntu2210                           |
| os_hash_algo     | sha512                               |
| os_hash_value    | 118a3bb84e31e91ad9d957fc07b94e39f... |
| os_hidden        | False                                |
| os_name          | linux                                |
| owner            | 27cdeded89d24fb49c11030b8cc87f15     |
| protected        | False                                |
| size             | 658309120                            |
| status           | active                               |
| stores           | file                                 |
| tags             | []                                   |
| updated_at       | 2022-07-14T14:48:00Z                 |
| virtual_size     | 2361393152                           |
| visibility       | shared                               |
+------------------+--------------------------------------+
```

要删除一个属性，请使用以下命令。

```shell
$ glance image-update ff8ebfb3-7a6e-446c-8fe7-2466b8ebd29b --remove-property contact_person
```

如果您愿意，可以删除该镜像。

```shell
$ openstack image delete Ubuntu2210
$ openstack image list
+--------------------------------------+---------------------+--------+
| ID                                   | Name                | Status |
+--------------------------------------+---------------------+--------+
| cb14ee7c-02e4-4274-bd3f-8d81cd139593 | CentOS9             | active |
| 7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20 | cirros-0.5.2-x86_64 | active |
+--------------------------------------+---------------------+--------+
```

几乎对于所有命令，你可以使用镜像名称或 ID。`glance` 和 `openstack` 工具都提供了 `--debug` 选项，用于显示 CLI 背后的细节。这对于故障排除或深入了解 API 非常有用。

```
$ openstack image list --debug
START with options: ['image', 'list', '--debug']
...
REQ: curl -g -i -X GET http://192.168.122.10:9292/v2/images -H "Accept: application/json" -H "User-Agent: openstacksdk/0.61.0 keystoneauth1/4.5.0 python-requests/2.25.1 CPython/3.9.13" -H "X-Auth-Token: {SHA256}b9043a5b261b01359dc91e6585209c89cdcfaa73ff7139ed9feb0826b83f8b2f"
http://192.168.122.10:9292 "GET /v2/images HTTP/1.1" 200 1876
RESP: [200] Connection: keep-alive Content-Length: 1876 Content-Type: application/json Date: Thu, 14 Jul 2022 14:55:40 GMT X-Openstack-Request-Id: req-85c98971-36db-4e58-810f-9fc862e43a1a
...
GET call to image for http://192.168.122.10:9292/v2/images used request id req-85c98971-36db-4e58-810f-9fc862e43a1a
+--------------------------------------+---------------------+--------+
| ID                                   | Name                | Status |
+--------------------------------------+---------------------+--------+
| cb14ee7c-02e4-4274-bd3f-8d81cd139593 | CentOS9             | active |
| 7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20 | cirros-0.5.2-x86_64 | active |
+--------------------------------------+---------------------+--------+
clean_up ListImage:
END return value: 0
```

## 管理镜像后端

Glance 支持多种数据存储后端，例如 Swift、Ceph、NFS、本地文件系统等。像 EMC 或 NetApp 这样的存储厂商会为其硬件提供插件。你可以在 `/etc/glance/glance-api.conf` 配置文件的 `[glance_store]` 部分定义每个后端。

以下是本地文件系统的最简单示例。

```
[glance_store]
...
default_store = file
filesystem_store_datadir = /var/lib/glance/images/
```

如果查看此目录，你可以找到文件名与镜像 ID 相同的文件。

```
# ls -l /var/lib/glance/images/
total 871552
-rw-r-----. 1 glance glance  16300544 Jul 14 15:46 7ffe1b43-7e86-4ad0-86b6-9fffa38b3c20
-rw-r-----. 1 glance glance 876164096 Jul 14 16:29 cb14ee7c-02e4-4274-bd3f-8d81cd139593
```

Glance 可以同时提供多个后端。在这种情况下，Glance 会根据可用空间和优先级选择特定的后端。例如，如果你在 `/var/lib/glance/images/` 下有两个挂载的磁盘，你可以添加如下配置。

```
[glance_store]
filesystem_store_datadirs = /var/lib/glance/images/mountA/:10
filesystem_store_datadirs = /var/lib/glance/images/mountB/:20
...
```

要限制镜像大小，你需要在 `glance-api` 配置文件中添加 `image_size_cap` 参数和最大字节数，然后重启 `glance-api` 服务。

以下是添加 1 GB 参数的示例。

```
[default]
image_size_cap = 1073741824
...
# systemctl restart openstack-glance-api
```

如果需要在 Glance 中限制每个用户的存储量，请使用另一个选项。

```
[default]
user_storage_quota = 500MB
...
# systemctl restart openstack-glance-api
```

## 验证镜像服务的运行

让我们检查 Keystone 服务目录中是否存在 Glance 服务。你可以使用传统命令 `keystone` 或新命令 `openstack` 来执行此操作。最好尽可能使用 `openstack` CLI，因为它很可能会成为唯一的命令行客户端。

```
$ source keystonerc_admin
$ openstack service show glance
+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | OpenStack Image Service          |
| enabled     | True                             |
| id          | 5ae88c354230480e9b4e071d11587ee7 |
| name        | glance                           |
| type        | image                            |
+-------------+----------------------------------+
```

看起来一切正常。为了进行故障排除，你可能还需要知道 `glance-api` 端点在哪里。

```
$ openstack endpoint list | grep glance
| 077925f6fc694aa78cd4ca84d6d24178 | RegionOne | glance       | image          | True    | admin     | http://192.168.122.10:9292
| 094235849d0a41ac87f087334fb39fdc | RegionOne | glance       | image          | True    | internal  | http://192.168.122.10:9292
| 6a59ce4050414804b727f36b021a1ed5 | RegionOne | glance       | image          | True    | public    | http://192.168.122.10:9292
```

在此环境中，Glance 服务在 IP 地址 `192.168.122.10` 和端口 `9292` 上监听传入连接。所有通信都通过 HTTP 进行。在实际环境中，也可以通过 HTTPS 协议进行。管理接口、公共接口和内部接口的 URL 也可能不同。

你可能还想检查 Glance 的 `/var/log/glance/api.log` 日志文件。要调整日志的详细程度，你可以在 Glance 的配置文件中添加选项。

```
[DEFAULT]
...
verbose = True
debug = True
```

## 总结

本章讨论了如何使用镜像管理服务。虽然从考试角度来看，这个主题仅占 5% 的权重，但这些知识对于像计算管理这样的其他主题至关重要。

在下一章中，你将学习 OpenStack 网络。

## 复习题

1.  使用默认的本地文件系统时，镜像存储在哪里？

    1.  `/var/cache/glance/`

    2.  `/var/lib/glance/store/`

    3.  `/var/log/glance/`

    4.  `/var/lib/glance/images/`
```

2.  哪个主要守护进程负责 Glance？

    1.  `glance-endpoint`

    2.  `glance-registry`

    3.  `glance-backend`

    4.  `glance-api`

3.  Glance 配置文件中哪个参数用于定义存储文件的后端？

    1.  `default_store`

    2.  `default_backend`

    3.  `preferred_store`

    4.  `preferred_backend`

4.  如何使用 CLI 在 OpenStack 云中存储一个镜像？

    1.  `openstack image create --file image.img --disk-format qcow2 --container-format bare --public image`

    2.  `openstack image add --file image.img --disk-format qcow2 --container-format bare --public image`

    3.  `openstack image create --file image.img --disk qcow2 --container-format bare --public image`

    4.  `openstack image add --file image.img --disk qcow2 --container-format bare --public image`

5.  如何在 Glance 中限制每个用户的存储容量？

    1.  将 `image_size_cap` 选项放入 `/etc/glance/glance-api.conf`

    2.  将 `image_size_cap` 选项放入 `/etc/glance/glance.conf`

    3.  将 `user_storage_quota` 选项放入 `/etc/glance/glance-api.conf`

    4.  将 `user_storage_quota` 选项放入 `/etc/glance/glance.conf`

### 答案

1. D

2. D

3. B

4. A

5. C