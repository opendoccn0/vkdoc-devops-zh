# 8. OpenStack 对象存储

本章涵盖认证 OpenStack 管理员考试要求的 5%。你可能会遇到少量与对象存储相关的任务。此外，并非所有 OpenStack 安装都拥有此类存储。但我建议仔细学习本章，以最大限度地提高通过 COA 考试的几率。

## Swift 对象存储概述

OpenStack Swift 是一个高可用、分布式、一致的软件定义对象存储系统。与文件存储相比，对象存储处理的是包含数据和元数据本身的对象。通常，对象存储通过 API 提供访问。对象可通过 URL 和 HTTP/HTTPS 协议访问。对象存储可以将请求分发到多个存储主机。所有对象都在一个单一命名空间中可访问，且对象存储系统通常具有高度可扩展性。

要通过认证 OpenStack 管理员考试，你只需要了解对象的基本操作。在 COA 的第一个版本中，该主题的权重为 10%。现在已缩减至仅 5%。

从逻辑上讲，Swift 由三个层级组成：账户、容器和对象。

Swift 中的账户对应于其他 OpenStack 服务中的项目/租户。Swift 用户主要是拥有用户名和密码的人。Swift 用户对应于其他 OpenStack 服务中的账户。对象存储在属于账户的容器中。你可以将账户想象成一个文件系统，容器是目录，对象是文件。图 8-1 说明了这一点。

![img/418972_2_En_8_Fig1_HTML.jpg](img/418972_2_En_8_Fig1_HTML.jpg)

一张图表展示了由账户、容器和对象组成的 Swift 对象存储。

**图 8-1** Swift 中的逻辑对象

你可以通过对象的路径来标识每个对象。

```
/账户名称/容器名称/对象名称
```

默认情况下，存储在 Swift 中的数据会被复制三份。Swift 的主要服务是对象服务、账户服务和容器服务。

使用`swift`命令，你可以在命令行中开始使用容器。该命令显示容器和对象的概要信息。

```
$ source keystonerc_demo
$ swift stat
账户: AUTH_9e0c535c2240405b989afa450681df18
容器数: 0
对象数: 0
字节数: 0
内容类型: text/plain; charset=utf-8
X-时间戳: 1658395297.47923
X-Put-时间戳: 1658395297.47923
Vary: Accept
X-事务 ID: tx661aafd252a347fcbb199-0062d91aa1
X-Openstack-请求 ID: tx661aafd252a347fcbb199-0062d91aa1
```

如你所见，目前还没有对象或容器。我们尝试上传一个文件到对象存储。作为上传命令的一部分，你需要定义一个容器。如果你指向一个不存在的容器，则会自动创建该容器。

```
$ swift upload apress_cont1 /etc/hosts
etc/hosts
$ swift stat | grep 容器数
容器数: 1
策略 "policy-0" 中的容器数: 1
```

使用`swift list`命令，你可以列出容器以及容器内的对象。

```
$ swift list
apress_cont1
$ swift list apress_cont1
etc/hosts
```

你可以使用`swift stat`命令来检查对象的状态。

```
$ swift stat apress_cont1 etc/hosts
账户: AUTH_9e0c535c2240405b989afa450681df18
容器: apress_cont1
对象: etc/hosts
内容类型: application/octet-stream
内容长度: 188
最后修改时间: Thu, 21 Jul 2022 09:23:24 GMT
ETag: ff986859745e2ad1f4be0a1136d0e82c
元数据 Mtime: 1658329953.245322
X-时间戳: 1658395403.32964
接收范围: bytes
X-事务 ID: tx07378f4a118240c69cf7b-0062d91b3e
X-Openstack-请求 ID: tx07378f4a118240c69cf7b-0062d91b3e
```

要下载容器中的内容，请使用如下所示的`swift download`命令。

```
$ swift download apress_cont1
etc/hosts [认证 0.248 秒, 标头 0.372 秒, 总计 0.372 秒, 0.002 MB/秒]
$ cat etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.122.10 rdo.test.local
```

你也可以指定容器中的特定对象。

```
$ swift download apress_cont1 etc/hosts
etc/hosts [认证 0.260 秒, 标头 0.387 秒, 总计 0.388 秒, 0.001 MB/秒]
```

图 8-2 展示了 Horizon Web 界面（项目 ➤ 对象存储 ➤ 容器）。

![img/418972_2_En_8_Fig2_HTML.png](img/418972_2_En_8_Fig2_HTML.png)

一张 OpenStack 仪表盘的截图显示了通往容器的路径。

**图 8-2** Horizon Web 客户端中的 Swift 用户界面

## 管理对象存储中容器的权限

用户可以在容器级别设置访问控制列表，并定义读写访问权限。要成功向容器写入，用户必须同时拥有读取和写入权限。

以下是为来自 demo 项目的用户（具体来说是来自`project1`的`user8`）设置“读取”ACL 的示例。

```
$ swift post apress_cont1 -r "demo:demo, project1:user8"
$ swift stat apress_cont1
账户: AUTH_9e0c535c2240405b989afa450681df18
容器: apress_cont1
对象数: 1
字节数: 188
读取 ACL: demo:demo,project1:user8
写入 ACL:
同步至:
同步密钥:
内容类型: text/plain; charset=utf-8
X-时间戳: 1658395402.67076
最后修改时间: Thu, 21 Jul 2022 09:32:45 GMT
接收范围: bytes
X-存储策略: Policy-0
Vary: Accept
X-事务 ID: tx00ddf13d043e424aa5680-0062d91d48
X-Openstack-请求 ID: tx00ddf13d043e424aa5680-0062d91d48
```

处理“写入”ACL 的方式类似。

```
$ swift post apress_cont1 -w "demo:demo"
$ swift stat apress_cont1
账户: AUTH_9e0c535c2240405b989afa450681df18
容器: apress_cont1
对象数: 1
字节数: 188
读取 ACL: demo:demo,project1:user8
写入 ACL: demo:demo
同步至:
同步密钥:
内容类型: text/plain; charset=utf-8
X-时间戳: 1658395402.67076
最后修改时间: Thu, 21 Jul 2022 09:34:19 GMT
接收范围: bytes
X-存储策略: Policy-0
Vary: Accept
X-事务 ID: tx9f19a5f891fa4e5faddfd-0062d91da5
X-Openstack-请求 ID: tx9f19a5f891fa4e5faddfd-0062d91da5
```

## 使用 cURL 工具操作 Swift

操作对象存储的一种常用方法是使用 `cURL` 命令行工具。`cURL` 请求通常包含一个 HTTP 动词（如 `GET`、`PUT`）、认证信息、存储 URL、数据以及元数据。要获取认证信息和存储 URL，请使用 `swift auth` 命令。

```
$ swift auth
export OS_STORAGE_URL=http://192.168.122.10:8080/v1/AUTH_9e0c535c2240405b989afa450681df18
export OS_AUTH_TOKEN=gAAAAABi2R3waCe9Wkj_oUMmyxCgDGwpG0o9mytrjxfd_2J_APg_3z4RHDKTPxQgemrDXrkp5F4Hqj1UBEQ6C9z0Er0pgL0KGv_sHusxSyiBqbpITZgohA3ko1rSAc-oUFfTaZ6aPcsoyidsOaO4eT0ObUFlWveCsLadEmFLlyX0X7bkh1a1onc
```

你可以使用 `PUT` 动词创建一个新容器。

```
$ curl -X PUT -H 'X-Auth-Token:gAAAAABi2R3waCe9Wkj_oUMmyxCgDGwpG0o9mytrjxfd_2J_APg_3z4RHDKTPxQgemrDXrkp5F4Hqj1UBEQ6C9z0Er0pgL0KGv_sHusxSyiBqbpITZgohA3ko1rSAc-oUFfTaZ6aPcsoyidsOaO4eT0ObUFlWveCsLadEmFLlyX0X7bkh1a1onc' http://192.168.122.10:8080/v1/AUTH_9e0c535c2240405b989afa450681df18/apress_cont2
```

为简单起见，最好使用由 `swift auth` 命令构建的 shell 变量。我们将之前的命令重写如下。

```
$ $(swift auth)
$ curl -X PUT -H X-Auth-Token:$OS_AUTH_TOKEN $OS_STORAGE_URL/apress_cont2
```

下面是一个与使用 `swift list` 命令类似的示例。

```
$ curl -X GET -H X-Auth-Token:$OS_AUTH_TOKEN $OS_STORAGE_URL
apress_cont1
apress_cont2
```

接下来，你可以将文件 `/etc/networks` 放入 `apress_cont2` 容器中。

```
$ curl -X PUT -H X-Auth-Token:$OS_AUTH_TOKEN $OS_STORAGE_URL/apress_cont2/ -T /etc/networks
```

要检查 `apress_cont2` 容器的内容，请使用以下命令。

```
$ curl -X GET -H X-Auth-Token:$OS_AUTH_TOKEN $OS_STORAGE_URL/apress_cont2/
networks
```

最后，你可以获取该对象的内容。

```
$ curl -X GET -H X-Auth-Token:$OS_AUTH_TOKEN $OS_STORAGE_URL/apress_cont2/networks
default 0.0.0.0
loopback 127.0.0.0
link-local 169.254.0.0
```

## 管理过期对象

Swift 对象存储可以调度删除对象。为此，你必须在对象的 `PUT` 或 `POST` 命令中添加 `X-Delete-At` 或 `X-Delete-After` 头。删除的日期和时间应为 Unix Epoch 时间戳格式。你可以使用 `date` 命令以 Unix Epoch 时间戳格式获取当前日期和时间，或进行转换。

```
$ date +%s

$ date -d @1658398821
Thu Jul 21 12:20:21 PM CEST 2022
```

你可以使用 [`www.epochconverter.com`](http://www.epochconverter.com) 进行转换。以下是一个示例，演示如何在 2022 年 7 月 21 日星期四中欧夏令时下午 12:40:00（1658400000）自动删除 `apress_cont1` 容器中的 `etc/sysctl.conf` 对象。

```
$ curl -X POST -H X-Auth-Token:$OS_AUTH_TOKEN -H 'X-Delete-At:1658400000' $OS_STORAGE_URL/apress_cont2/networks AcceptedThe request is accepted for processing.
```

**注意**

你应该将建议的时间日期更改为当前时间加上额外几分钟。你可能希望使用类似 `X-Delete-At:$(expr $(date +%s) + 60)` 这样的表达式。

## Swift 集群监控

对于账户、容器和对象服务器的 Swift 集群监控，使用了特殊的 Swift Recon 服务器中间件和 `swift-recon` 工具。如果你使用 PackStack 工具安装了 OpenStack 实验室环境，则需要额外配置中间件服务器。你应该在三个配置文件中更改 `[pipeline:main]` 部分的现有 `pipeline` 选项，并添加新的 `[filter:recon]` 部分。

以下是在 `/etc/swift/object-server.conf` 中进行的更改示例。

```
[pipeline:main]
pipeline = recon object-server
[filter:recon]
use = egg:swift#recon
recon_cache_path = /var/cache/swift
```

以下是在 `/etc/swift/container-server.conf` 中进行的更改示例。

```
[pipeline:main]
pipeline = recon container-server
[filter:recon]
use = egg:swift#recon
recon_cache_path = /var/cache/swift
```

以下是在 `/etc/swift/account-server.conf` 中进行的更改示例。

```
[pipeline:main]
pipeline = recon account-server
[filter:recon]
use = egg:swift#recon
recon_cache_path = /var/cache/swift
```

之后，你需要检查缓存目录是否存在且具有正确的权限。

```
# ls -ld /var/cache/swift/
drwxr-xr-x. 2 swift swift 70 Jul 21 12:56 /var/cache/swift/
```

为了跟踪对象服务器上的异步挂起任务，你需要在 cron 中添加一个作业来运行 `swift-recon-cron` 脚本。

```
# crontab -e
*/5 * * * * swift /usr/bin/swift-recon-cron /etc/swift/object-server.conf
```

然后，你必须重新加载 Swift 服务。现在，你可以尝试获取集群的平均负载统计信息。

```
# swift-recon -l
===========================================================================
--> Starting reconnaissance on 1 hosts (object)
===========================================================================
[2022-07-21 11:28:03] Checking load averages
[1m_load_avg] low: 2, high: 2, avg: 2.4, total: 2, Failed: 0.0%, no_result: 0, reported: 1
[5m_load_avg] low: 1, high: 1, avg: 1.2, total: 1, Failed: 0.0%, no_result: 0, reported: 1
[15m_load_avg] low: 0, high: 0, avg: 0.8, total: 0, Failed: 0.0%, no_result: 0, reported: 1
===========================================================================
```

要获取磁盘使用情况统计信息，请使用 `-d` 选项。

```
# swift-recon -d
===========================================================================
--> Starting reconnaissance on 1 hosts (object)
===========================================================================
[2022-07-21 11:29:01] Checking disk usage now
Distribution Graph:
6%    1 *****************************************************************
Disk usage: space used: 124612608 of 1939709952
Disk usage: space free: 1815097344 of 1939709952
Disk usage: lowest: 6.42%, highest: 6.42%, avg: 6.4242908003598265%
===========================================================================
```

有关完整的选项列表，请参阅 `swift-recon(1)` 的主页面。

## 总结

本章可能是最直接的一章。如果你按照本章中的示例进行操作，将能够轻松通过考试中的相应题目。不要忘记你可以使用 Horizon 仪表板。它会使任务更加简单。

下一章将介绍块存储。

## 复习题

1.  哪个命令将 `~user` 目录中的所有文件上传到 `tempcontainer` 容器？

    1.  `swift upload tempcontainer ~user/all`

    2.  `swift upload tempcontainer ~user/*`

    3.  `swift upload ~user/* tempcontainer`

    4.  `swift upload ~user/* tempcontainer all`

2.  哪个命令检查 `cont` 容器中 `test` 对象的状态？

    1.  `swift stat test cont`

    2.  `swift cont test stat`

    3.  `swift stat cont test`

    4.  `swift test cont stat`

3.  哪个命令在 Swift 中获取磁盘使用情况统计信息？

    1.  `recon -l`

    2.  `swift-recon -d`

    3.  `swift-recon -l`

    4.  `recon -d`

4.  哪个命令获取 test 容器中所有对象的列表？

    1.  `swift list test`

    2.  `swift test list`

    3.  `swift list`

    4.  `swift list container test`

5.  哪个命令使用 `curl` 命令获取对象？

    1.  `curl -X GET -H 'X-Auth-Token: token' http://server:port/AUTH_User/container/object`

    2.  `curl -X GET -H 'X-Auth-Token: token' http://server:port/v1/AUTH_User/ -c container -o object`

    3.  `curl -X GET -H 'X-Auth-Token: token' http://server:port/v1/AUTH_User/container/object`

    4.  `curl -X GET -H 'X-Auth-Token: token' http://server:port/AUTH_User/container object`

### 答案

1.  B

2.  C

3.  B

4.  A

5.  C