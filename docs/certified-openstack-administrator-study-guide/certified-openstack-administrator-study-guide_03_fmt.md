# 4. 身份管理

`Keystone` 是 OpenStack 的身份服务，它将其所有服务编入目录。它提供了认证和管理云环境中的用户账户、区域、域、项目和角色信息的能力。如果你熟悉微软 Windows Server 环境，可以将 `Keystone` 视为 OpenStack 云的"Active Directory 类比物"。通常，在启动 OpenStack 云时，`Keystone` 是第一个要安装的组件。`Keystone` 支持多种身份验证形式，包括登录名和密码、基于令牌的凭证、Amazon Web Services、REST API 登录等。

首先，我们来定义 `Keystone` 运行所涉及的一些术语。

*   一个**服务**是列在 `Keystone` 目录中的一个 OpenStack 云组件。这些服务包括 `Nova`、`Neutron`、`Glance` 和 `Keystone` 自身。服务提供一个或多个端点，用户可以通过这些端点访问服务的 API。

*   一个**端点**是服务可用的 URL。一个服务可以有三种端点：内部、公共和管理。它们可以有不同的 API 调用子集。一个端点可能看起来像这样：`https://controller.my-domain.com:8776/v3`。这里，服务监听端口 `8776` 上的传入调用，并且 API 是版本 3。OpenStack 服务的常见端口号如表 4-1 所示。你可以通过执行 `openstack catalog list` 命令来获取 OpenStack 安装的端点列表。

**表 4-1.** OpenStack 服务的常见端口号

| 网络端口号 | OpenStack 服务 |
| --- | --- |
| `5000` | Keystone 的公共 API 端点端口 |
| `35357` | Keystone 的管理 API 端点端口（可与 `5000` 共享） |
| `8776` | Cinder 块存储服务 |
| `9292` | Glance 镜像服务 |
| `8774` / `8778` | Nova 计算服务 / 资源放置服务 |
| `8080` 和 `6001`–`6003` | Swift 对象存储服务 |
| `9696` | Neutron 网络服务 |
| `8042` / `8041` | aodh 遥测告警服务 / 时序数据库即服务 |
| `8004` | Heat 编排服务 |

*   一个**项目**代表了 OpenStack 中的基本所有权单元。网络、虚拟机、用户、角色等都属于特定项目。在 OpenStack 中，存在一个特殊的 "admin" 项目用于管理操作。第二个实用项目是 "services" 项目。

*   一个**域**代表项目、组和用户的集合，它定义了管理 OpenStack 身份实体的管理边界。在初始的 OpenStack 部署中，唯一存在的域是默认域。

*   一个**区域**用于隔离 OpenStack 环境，它有专用的 API 端点，但共享同一个 `Keystone` 服务。在初始的 OpenStack 部署中，唯一存在的区域是 `RegionOne`。

*   一个**令牌**由 `Keystone` 服务颁发，然后传递给 API 请求，OpenStack 使用它来验证客户端是否有权限执行请求的操作。令牌的有效期有限，必要时也可能在到期前被撤销。要获取用户令牌，用户必须提供名称和密码，或者名称和访问 API 的密钥（API 密钥）。令牌还包含一个角色列表，该列表定义了该用户可用的角色。

*   一个**用户**是单个 API 消费者。用户可以与角色、项目或两者关联。在初始的 OpenStack 部署中，唯一存在的用户账户是 `admin`，它被分配了默认域中 `admin` 项目下的 `admin` 角色。PackStack 安装工具也可以创建带有演示项目的演示用户。

*   一个**角色**是与用户相关联的一组特定操作。角色包含一组权利和权限。

从架构角度来看，`Keystone` 是云服务中最简单的服务。与许多其他 OpenStack 服务一样，身份服务使用 MariaDB/MySQL 数据库。此外，也可以将信息存储在 LDAP（轻量级目录访问协议）服务器或微软 Active Directory 中。从 Mitaka 版本开始，`Keystone` 使用 Apache Web 服务器作为前端，因此你不再需要启动 `openstack-keystone.service`。在 Mitaka 版本之前，`Keystone` 默认在内置的 Eventlet Python 服务下运行。

> **提示：** 在现代文档中，OpenStack 社区更倾向于使用 *项目* 这个词。在较老的文档中，你仍然可以找到 *租户* 这个词。请记住，*项目* 和 *租户* 是同义词。

让我们快速浏览一下 `Keystone` 的主配置文件 `/etc/keystone/keystone.conf`。表 4-2 总结了配置文件中的主要配置选项。

**表 4-2.** `/etc/keystone/keystone.conf` 的主要配置选项

| 配置选项示例 | 描述 |
| --- | --- |
| `[DEFAULT]` `admin_token = ee224e8...` | 可用于引导和调试 `Keystone` 的"共享密钥"（此"令牌"不代表用户。） |
| `[DEFAULT]` `debug = True` | 将日志级别设置为 `DEBUG`，而不是日志中的默认 `INFO` 级别 |
| `[DEFAULT]` `log_dir = /var/log/keystone` | 日志文件使用的基础目录 |
| `[database]` `connection = mysql://keystone_admin:password@192.168.122.10/keystone` | 用于连接数据库的 SQLAlchemy 连接字符串 |
| `[token]` `expiration = 3600` | 令牌有效时长（以秒为单位）（默认 – 1 小时） |
| `[ssl]` `Enable=False` | 定义是否使用 SSL 连接 |

## 管理 Keystone 目录服务与端点

在开始使用 OpenStack 执行任何操作前，你必须先通过授权与认证流程。你可以使用 CLI 命令选项，但更好的做法是为 GNU/Linux 环境创建一个包含全局变量的文件，并通过 `source` 命令执行该文件。你需要在任意文本编辑器中创建类似以下代码的内容。

```
unset OS_SERVICE_TOKEN
export OS_AUTH_URL=http://192.168.122.10:5000/v3
export OS_TENANT_NAME=admin
export OS_REGION_NAME=RegionOne
export OS_USERNAME=admin
export OS_PASSWORD=openstack
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_IDENTITY_API_VERSION=3
```

如果你使用了第 2 章中介绍的任何安装程序，你将自动获得此文件。你需要使用自己环境的正确 IP 地址和管理员密码。现在你可以执行该脚本。

```
$ source keystonerc_admin
```

接下来，让我们在 Keystone 中为 OpenStack 的 Glance 镜像服务创建一个服务记录（该服务在第 5 章中介绍）。

```
$ openstack service create --name glance --description "OpenStack Image service" image
+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | OpenStack Image service          |
| enabled     | True                             |
| id          | 9d33c464f61749cd9f5811cda1ae5444 |
| name        | glance                           |
| type        | image                            |
+-------------+----------------------------------+
```

此命令中仅有两个必选参数：服务名称和服务类型。名称为`glance`，类型为`image`。你可以使用`openstack service list`命令查看现有的服务及其类型。

```
$ openstack service list
+----------------------------------+-----------+----------------+
| ID                               | Name      | Type           |
+----------------------------------+-----------+----------------+
| 1512e88885c84cfa8a1d54ade990712b | placement | placement      |
| 44cb0eddaae5494f83d07bb48278eed6 | nova      | compute        |
| 5ae88c354230480e9b4e071d11587ee7 | glance    | image          |
| 5f094c2dcd964f2bbbc44172cc5a7840 | cinderv3  | volumev3       |
| 6435972a40544279944c7cc72edda939 | heat      | orchestration  |
| 7c2aa7536caf43b5bf4ce51b96fea4a1 | keystone  | identity       |
| a1b61cc227394eebbcd6198a3994185c | aodh      | alarming       |
| ad15ba2dcedb4f90ae0f8fc43511153e | heat-cfn  | cloudformation |
| c355a9e2e6524d77afd8694d5ef326e0 | neutron   | network        |
| d7670dab054e43939c420c7c7f678a16 | gnocchi   | metric         |
| e0568d312dce42cc86b7ae25ac34d135 | swift     | object-store   |
+----------------------------------+-----------+----------------+
```

如果在创建服务时出错，你可以使用`openstack service delete`命令轻松删除它。在 Keystone 目录中创建服务记录后，你需要为此服务创建三个端点。这可以通过以下命令完成。

```
$ openstack endpoint create image public  http://192.168.122.10:9292 --region RegionOne
+--------------+----------------------------------+
| Field        | Value                            |
+--------------+----------------------------------+
| enabled      | True                             |
| id           | 2bf154ca232640288fc36acff35a8997 |
| interface    | public                           |
| region       | RegionOne                        |
| region_id    | RegionOne                        |
| service_id   | 71595091f7df4feea97c9925bf181269 |
| service_name | glance                           |
| service_type | image                            |
| url          | http://192.168.122.10:9292       |
+--------------+----------------------------------+
```

你必须重复该命令以创建另外两个端点：internal（内部）和 admin（管理）。

**注意**

该命令的语法在 Mitaka 版本中已发生变更。如果发现某些示例中一个命令即可创建所有三个端点，请不要感到困惑。

你可以对所有端点执行检查。

```bash
$ openstack endpoint list
+----------------------------------+-----------+--------------+-----------------------------------+
| ID                               | Region    | Service Name | Service Type   | Enabled | Interface | URL                                              |
+----------------------------------+-----------+--------------+-----------------------------------+
| 077925f6fc694aa78cd4ca84d6d24178 | RegionOne | glance       | image          | True    | admin     | http://192.168.122.10:9292                       |
| 094235849d0a41ac87f087334fb39fdc | RegionOne | glance       | image          | True    | internal  | http://192.168.122.10:9292                       |
| 0b36f879db4647568c29579f1347d386 | RegionOne | nova         | compute        | True    | public    | http://192.168.122.10:8774/v2.1                  |
| 13cd54246edd4bc290442042734e2b8a | RegionOne | swift        | object-store   | True    | public    | http://192.168.122.10:8080/v1/AUTH_%(tenant_id)s |
| 1c15ab54300a424c8697e42f69ad6f41 | RegionOne | swift        | object-store   | True    | internal  | http://192.168.122.10:8080/v1/AUTH_%(tenant_id)s |
| 2ad9097a0ebc43c19e86001569b0c31f | RegionOne | heat-cfn     | cloudformation | True    | admin     | http://192.168.122.10:8000/v1                    |
| 355e42ca7adf46b093ba86a401d04b55 | RegionOne | placement    | placement      | True    | internal  | http://192.168.122.10:8778                       |
| 457ad6e5831645d0969af094ccf6be2a | RegionOne | heat-cfn     | cloudformation | True    | internal  | http://192.168.122.10:8000/v1                    |
| 5435cb7957c142d89ed20123dd854eec | RegionOne | aodh         | alarming       | True    | internal  | http://192.168.122.10:8042                       |
| 551894b71129448eb9efc934f7d1a374 | RegionOne | nova         | compute        | True    | internal  | http://192.168.122.10:8774/v2.1                  |
| 56474f67106e42f49e7077f84af19d5e | RegionOne | keystone     | identity       | True    | public    | http://192.168.122.10:5000                       |
| 57d55ed6bac14ca79ac9f0d843c92359 | RegionOne | heat         | orchestration  | True    | public    | http://192.168.122.10:8004/v1/%(tenant_id)s      |
| 62e904bfa98642c4a1b170881b95b01d | RegionOne | swift        | object-store   | True    | admin     | http://192.168.122.10:8080/v1/AUTH_%(tenant_id)s |
| 6a59ce4050414804b727f36b021a1ed5 | RegionOne | glance       | image          | True    | public    | http://192.168.122.10:9292                       |
| 6dda1a447ede47e38fbaabb68f012967 | RegionOne | gnocchi      | metric         | True    | admin     | http://192.168.122.10:8041                       |
| 875f9b8d3ad74e8cbca45ab579e6ce6c | RegionOne | gnocchi      | metric         | True    | internal  | http://192.168.122.10:8041                       |
| 8b5aca21d1b343729f434aa47d902406 | RegionOne | heat-cfn     | cloudformation | True    | public    | http://192.168.122.10:8000/v1                    |
| 90ffbf140de6475c806725290ed7ed2b | RegionOne | cinderv3     | volumev3       | True    | internal  | http://192.168.122.10:8776/v3                    |
| 91822f8dbfed46a3a4b50d2c4c4b5e72 | RegionOne | cinderv3     | volumev3       | True    | admin     | http://192.168.122.10:8776/v3                    |
| 978ae5905a0549e68d7050c4aba797d7 | RegionOne | gnocchi      | metric         | True    | public    | http://192.168.122.10:8041                       |
| a4e0777b930e49a1b1d9736fed15d388 | RegionOne | keystone     | identity       | True    | admin     | http://192.168.122.10:5000                       |
| afbd7fd5c23849ba95776349e613101e | RegionOne | placement    | placement      | True    | public    | http://192.168.122.10:8778                       |
| b5ad13604eec4703aa4a2129ee286fd9 | RegionOne | placement    | placement      | True    | admin     | http://192.168.122.10:8778                       |
| c1a044e51e794cf09e672a7ec29619fd | RegionOne | nova         | compute        | True    | admin     | http://192.168.122.10:8774/v2.1                  |
| c4ec044916d74e1694f1ab54bc8706f3 | RegionOne | keystone     | identity       | True    | internal  | http://192.168.122.10:5000                       |
| cb2864864ba04da0935ab5a88fb34346 | RegionOne | cinderv3     | volumev3       | True    | public    | http://192.168.122.10:8776/v3                    |
| d5c4c54e90c34f83bed5a8c45c69e7b2 | RegionOne | neutron      | network        | True    | public    | http://192.168.122.10:9696                       |
| e0382c15ccd144f3baa3f2b1b62fe5f9 | RegionOne | neutron      | network        | True    | admin     | http://192.168.122.10:9696                       |
| e42eaca2b18f4d3b923d2d14c5e97d81 | RegionOne | neutron      | network        | True    | internal  | http://192.168.122.10:9696                       |
| f3c12a3e48c04d9ba107859ad4302283 | RegionOne | aodh         | alarming       | True    | public    | http://192.168.122.10:8042                       |
| f5d15ec7d0a04327b5d402c82a93799d | RegionOne | heat         | orchestration  | True    | admin     | http://192.168.122.10:8004/v1/%(tenant_id)s      |
| f6e689e9a0c8452ea4a976bc591d6355 | RegionOne | heat         | orchestration  | True    | internal  | http://192.168.122.10:8004/v1/%(tenant_id)s      |
| fe476aade04f45feaaf98779dc79c60b | RegionOne | aodh         | alarming       | True    | admin     | http://192.168.122.10:8042                       |
+----------------------------------+-----------+--------------+-------------------------------------+
```

如果你想展示某个特定端点的详细信息，需要通过其 ID 来引用。

```bash
$ openstack endpoint show f5d15ec7d0a04327b5d402c82a93799d
+--------------+---------------------------------------------+
| Field        | Value                                       |
+--------------+---------------------------------------------+
| enabled      | True                                        |
| id           | f5d15ec7d0a04327b5d402c82a93799d            |
| interface    | admin                                       |
| region       | RegionOne                                   |
| region_id    | RegionOne                                   |
| service_id   | 6435972a40544279944c7cc72edda939            |
| service_name | heat                                        |
| service_type | orchestration                               |
| url          | http://192.168.122.10:8004/v1/%(tenant_id)s |
+--------------+---------------------------------------------+
```

`Horizon` 可以处理大约 70% 的可用 OpenStack 功能。因此，虽然你可以查看服务列表及其当前状态，但无法通过 Web 客户端创建服务和端点。以管理员身份登录，然后进入 管理员 ➤ 系统 ➤ 系统信息（见图 4-1）。

![OpenStack 仪表盘截图展示了系统信息，列标题包括名称、服务、区域和端点。](img/418972_2_En_4_Fig1_HTML.png)

**图 4-1** Horizon 中的服务列表

## 管理/创建域、项目、用户和角色

借助 `openstack` CLI 命令，您可以轻松创建项目、用户和角色。我们从一个新域开始。此操作需要使用管理员凭据。

```
$ source keystonerc_admin
$ openstack domain create --description "测试域" newdomain
+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | 测试域                           |
| enabled     | True                             |
| id          | 2eb7949c140f4c6f9da639fb4ff3b292 |
| name        | newdomain                        |
| options     | {}                               |
| tags        | []                               |
+-------------+----------------------------------+
```

然后，您可以在 `newdomain` 域中创建一个新项目。

```
$ openstack project create --description "测试项目" --domain newdomain apress
+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | 测试项目                         |
| domain_id   | 2eb7949c140f4c6f9da639fb4ff3b292 |
| enabled     | True                             |
| id          | 8850cf87ed6e463d91c6096687e236bf |
| is_domain   | False                            |
| name        | apress                           |
| options     | {}                               |
| parent_id   | 2eb7949c140f4c6f9da639fb4ff3b292 |
| tags        | []                               |
+-------------+----------------------------------+
```

您可以获取所有项目的列表以及每个项目的详细信息。

```
$ openstack project list
+----------------------------------+----------+
| ID                               | Name     |
+----------------------------------+----------+
| 27cdeded89d24fb49c11030b8cc87f15 | admin    |
| 53d4fd6c5b1d44e89e604957c4df4fc2 | services |
| 8850cf87ed6e463d91c6096687e236bf | apress   |
| 9e0c535c2240405b989afa450681df18 | demo     |
+----------------------------------+----------+
$ openstack project show apress
+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | 测试项目                         |
| domain_id   | 2eb7949c140f4c6f9da639fb4ff3b292 |
| enabled     | True                             |
| id          | 8850cf87ed6e463d91c6096687e236bf |
| is_domain   | False                            |
| name        | apress                           |
| options     | {}                               |
| parent_id   | 2eb7949c140f4c6f9da639fb4ff3b292 |
| tags        | []                               |
+-------------+----------------------------------+
```

第一条命令显示了来自 `default` 域的三个项目和来自 `newdomain` 域的一个项目。您可以在另一个域（即 `default` 域）中创建第二个 Apress 项目。这种情况下，您将看到两个 Apress 项目。

```
$ openstack project create --description "测试项目" --domain default apress
+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | 测试项目                         |
| domain_id   | default                          |
| enabled     | True                             |
| id          | 3a9a59175cce4a74a72c882947e8bc86 |
| is_domain   | False                            |
| name        | apress                           |
| options     | {}                               |
| parent_id   | default                          |
| tags        | []                               |
+-------------+----------------------------------+
$ openstack project list
+----------------------------------+----------+
| ID                               | Name     |
+----------------------------------+----------+
| 27cdeded89d24fb49c11030b8cc87f15 | admin    |
| 3a9a59175cce4a74a72c882947e8bc86 | apress   |
| 53d4fd6c5b1d44e89e604957c4df4fc2 | services |
| 8850cf87ed6e463d91c6096687e236bf | apress   |
| 9e0c535c2240405b989afa450681df18 | demo     |
+----------------------------------+----------+
```

您可以通过添加 `--domain` 选项来区分项目。

```
$ openstack project list --domain default
+----------------------------------+----------+
| ID                               | Name     |
+----------------------------------+----------+
| 27cdeded89d24fb49c11030b8cc87f15 | admin    |
| 3a9a59175cce4a74a72c882947e8bc86 | apress   |
| 53d4fd6c5b1d44e89e604957c4df4fc2 | services |
| 9e0c535c2240405b989afa450681df18 | demo     |
+----------------------------------+----------+
$ openstack project list --domain newdomain
+----------------------------------+--------+
| ID                               | Name   |
+----------------------------------+--------+
| 8850cf87ed6e463d91c6096687e236bf | apress |
+----------------------------------+--------+
```

现在，您可以创建一个新用户 `apressadmin`，并在 Apress 项目中授予其 `_member_` 角色。

```
$ openstack user create --password-prompt --domain newdomain apressuser
用户密码：
重复用户密码：
+---------------------+----------------------------------+
| Field               | Value                            |
+---------------------+----------------------------------+
| domain_id           | 2eb7949c140f4c6f9da639fb4ff3b292 |
| enabled             | True                             |
| id                  | b61d2670f55f425e9a8e5eabb8deeeda |
| name                | apressuser                       |
| options             | {}                               |
| password_expires_at | None                             |
+---------------------+----------------------------------+
$ openstack role add --project apress --user apressuser _member_
+-------+----------------------------------+
| Field | Value                            |
+-------+----------------------------------+
| id    | 9fe2ff9ee4384b1894a90878d3e92bab |
| name  | _member_                         |
+-------+----------------------------------+
```

**注意**

如果省略 `--domain` 选项，则用户将在默认域中创建。如果存在多个名称为 `apress` 的项目，则命令会失败。您必须添加 `--domain` 选项来指定域。

`admin` 角色是全局性的，而非仅针对单个项目，因此在任何项目中授予用户 `admin` 角色，都会赋予该用户在整个环境中的管理权限。

如果您使用多域模型，则必须在 `/etc/openstack-dashboard/local_settings` 文件中启用 `OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True` 选项；否则，非默认域的用户将无法登录 Horizon 仪表板。图 4-2 左侧截图展示的是禁用状态；右侧截图展示的是启用状态。

![img/418972_2_En_4_Fig2_HTML.png](img/418972_2_En_4_Fig2_HTML.png)

## Horizon 仪表板登录页面

截图展示了两个 OpenStack 仪表板登录页面，第一个登录页面包含用户名、密码和登录按钮，第二个登录页面包含用户名、密码、域和登录按钮。

**图 4-2** Horizon 仪表板登录页面

如果你想列出 OpenStack 云环境中的所有角色，请使用以下命令。

```
$ openstack role list
+----------------------------------+------------------+
| ID                               | Name             |
+----------------------------------+------------------+
| 1911ed7a60dd4747b1fa6acc5f92a043 | _member_         |
| 2fedf0797f424044bcab955aec0eab3d | ResellerAdmin    |
| 4954a6475ba9486db1a71d9a7c80678a | reader           |
| 5cee5adb606f46178d5afe98875d73b7 | heat_stack_user  |
| 90d2e65c22d44414a5f4426cc475be25 | heat_stack_owner |
| ac25b92ce9474945831685b249a4a07b | admin            |
| d88c81ae7b354abb9a2960115cff07a6 | SwiftOperator    |
| f7722f79327f40b7845899cef62c8b0a | member           |
+----------------------------------+------------------+
```

如你所见，要在身份服务中创建区域或域，你需要管理员角色。如果当前策略不允许执行该命令，你将收到 HTTP 403 错误代码。

创建新用户后，你可能希望为其创建一个新的 `keystonerc` 文件。你可以将 `keystonerc_admin` 文件作为模板。在这种情况下，你需要更改 `OS_PROJECT_NAME`、`OS_USERNAME` 和 `OS_PASSWORD` 变量。

如果你需要删除用户或项目，可以使用相同的 `openstack` 命令，但子命令为 `delete`。示例如下。

```
$ openstack user delete apressuser
$ openstack project delete apress
```

在 OpenStack 的 Web 界面（Horizon）中，可以创建、删除和编辑用户和项目。请前往 **身份管理 ➤ 用户** 或 **身份管理 ➤ 项目**。编辑项目和创建用户的示例分别如图 4-3 和图 4-4 所示。

![一个截图展示了如何在 OpenStack 中创建新用户。](img/418972_2_En_4_Fig4_HTML.png)

**图 4-4** 在 Horizon 中创建新用户

![OpenStack 仪表板的截图显示了编辑项目的弹出菜单。](img/418972_2_En_4_Fig3_HTML.png)

**图 4-3** 在 Horizon 中管理项目成员

## 管理与验证身份服务的运行

为了性能，现代 OpenStack 部署通常使用 Apache HTTP 服务器配合 `mod_wsgi` 包来处理请求，并使用 Memcached 前端来存储令牌。CentOS、Scientific Linux、Oracle Linux 以及其他 Red Hat Enterprise Linux 衍生版使用服务管理系统发行版。你可以检查 Memcached 和 Apache 服务器是否已启动并处于活动状态。

```
# systemctl status memcached.service
● memcached.service - Memcached
Loaded: loaded (/usr/lib/systemd/system/memcached.service; enabled; vendor preset: disabled)
Active: active (running) since Wed 2022-07-13 15:12:19 CEST; 20min ago
Main PID: 1347 (memcached)
Tasks: 14 (limit: 204820)
Memory: 9.4M
CPU: 192ms
CGroup: /system.slice/memcached.service
└─1347 /usr/bin/memcached -p 11211 -u memcached -m 3206 -c 8192 -l 0.0.0.0 -U 0 -t 8 ">>" /var/log/memcached.log "2>&1"
Jul 13 15:12:19 rdo.test.local systemd[1]: Started memcached daemon.
# systemctl status httpd.service
● httpd.service - The Apache HTTP Server
Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; vendor preset: disabled)
Drop-In: /usr/lib/systemd/system/httpd.service.d
└─openstack-dashboard.conf
Active: active (running) since Wed 2022-07-13 15:12:49 CEST; 20min ago
...
```

> **注意：** Keystone 支持三种访问令牌：PKI 令牌（已弃用）、UUID 和 Fernet 令牌。前两种是非持久化、轻量级的，减少了运行云环境所需的运营开销。Fernet 令牌不需要运行 Memcached 守护进程。

标准的 GNU/Linux `ps` 命令可以显示八个名称包含 `keystone` 的进程。

```
# ps aux | grep keystone
keystone    4305  0.2  0.3 255984 111544 ?       Sl   15:12   0:03 keystone        -DFOREGROUND
keystone    4306  0.1  0.3 254192 109248 ?       Sl   15:12   0:02 keystone        -DFOREGROUND
...
```

这些守护进程是为了通过 Apache HTTP 服务器的 WSGI 模块运行而创建的。你可以在 `/etc/httpd/conf.d/` 目录下找到它们的配置文件。

```
# ls /etc/httpd/conf.d/*keystone*
/etc/httpd/conf.d/10-keystone_wsgi.conf
```

以下是此虚拟主机配置文件的简化示例。

```
ServerName rdo.test.local
## Vhost docroot
DocumentRoot "/var/www/cgi-bin/keystone"
## Directories, there should at least be a declaration for /var/www/cgi-bin/keystone

Options -Indexes +FollowSymLinks +MultiViews
AllowOverride None
Require all granted

## Logging
ErrorLog "/var/log/httpd/keystone_wsgi_error.log"
ServerSignature Off
CustomLog "/var/log/httpd/keystone_wsgi_access.log" combined
SetEnvIf X-Forwarded-Proto https HTTPS=1
## WSGI configuration
WSGIApplicationGroup %{GLOBAL}
WSGIDaemonProcess keystone display-name=keystone group=keystone processes=8 threads=1 user=keystone
WSGIProcessGroup keystone
WSGIScriptAlias / "/var/www/cgi-bin/keystone/keystone"
WSGIPassAuthorization On
```

如果需要故障排除，你可能还需要通过 ID 检查端点。

```
$ openstack endpoint show
```

调试时，你可能希望使用 `/var/log/httpd/keystone_*` 和 `/var/log/keystone/keystone.log` 检查登录情况。

## 总结

本章讨论了 Keystone 的架构和主要组件。你学习了如何管理目录服务、端点、用户和域。

下一章将深入探讨镜像管理。

## 复习题

1. 以下哪项命令将用户 `apressuser` 以 member 角色添加到唯一的 Apress 项目中？


1. `openstack role add --project apress --user apressuser _member_`

2. `openstack role add --project apress --user apressuser member`

3. `openstack role add --project apress --user _member_ apressuser`

4. `openstack role add --project apress --user member apressuser`

2. 哪个系统服务应该启动以确保 Keystone 正常运行？

   1. `httpd`

   2. `keystone-admin`

   3. `memcached`

   4. `keystone`

3. 如何在 OpenStack 云环境中定义一个新角色？（选择所有适用项）

   1. 执行 `openstack role create newrole` 命令。

   2. 重启 `httpd` 服务。

   3. 创建一个新的 `keystonerc` 文件。

   4. 在 `policy.json` 文件中添加定义。

4. 如何分离两个或多个云实例，但使用一个 Keystone 实例进行管理？

   1. 使用域功能。

   2. 使用区域功能。

   3. 使用可用区。

   4. 每个云实例应使用自己的 Keystone 实例功能。

5. 如果 Keystone 令牌过期，你会收到哪个 HTTP 错误代码？

   1. ERROR 404

   2. ERROR 403

   3. ERROR 401

   4. 以上皆是

### 答案

1. A

2. D

3. A

4. A

5. C
