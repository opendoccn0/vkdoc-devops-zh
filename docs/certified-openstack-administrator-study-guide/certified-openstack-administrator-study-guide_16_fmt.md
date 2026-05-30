# 11. 结论

如果你已经读到这里并理解了所呈现的内容，那么你已经接近可以参加认证 OpenStack 管理员考试的水平了。下一步应该是研究位于 [`http://docs.openstack.org`](http://docs.openstack.org) 的 OpenStack 官方文档（见图 11-1），该文档包含以下内容。

![一张屏幕截图，显示了欢迎使用 OpenStack 文档，内容为 2022 年 4 月的 Yoga 版本文档，包括发行说明、安装指南、用户指南和项目特定指南。](img/418972_2_En_11_Fig1_HTML.png)

*图 11-1* OpenStack 文档站点

-   面向三种 GNU/Linux 发行版的安装指南：SUSE Linux、CentOS/RHEL 和 Ubuntu Linux

-   按部署工具分类的部署指南：Charms（Canonical 的方案）、TripleO（Red Hat 驱动的工具）和 Ansible

-   管理员指南

-   运维指南

-   安全指南

-   虚拟机镜像指南

-   架构指南

-   配置参考

-   完整的 API 参考

在 GNU/Linux 的世界里，有一个名为 Linux From Scratch (LFS) 的项目。它是一份关于如何从零开始构建你自己的 GNU/Linux 系统直至其可以运行的指南。通常，它不适合生产环境，仅用于学习目的。OpenStack 网站上的安装指南就像是“从零开始搭建 OpenStack”。这些资料对于学习非常有用。你将逐步构建自己的云，一个配置文件接一个配置文件地搭建。我强烈建议你在不使用任何自动化工具的情况下，至少跟随这些指南操作一次。

另一个有价值的信息来源是邮件列表。请查阅 [`https://wiki.openstack.org/wiki/Mailing_Lists`](https://wiki.openstack.org/wiki/Mailing_Lists)。这个邮件列表的存档引擎具有内部搜索功能，因此在提问之前，请先查看之前的讨论。大多数有趣的列表被称为 *operators*（运维人员列表），用于云运维人员的讨论、公告以及项目公告。

我还推荐 *Superuser*，这是 OpenStack 市场团队推出的一本在线杂志，可在 [`http://superuser.openstack.org`](http://superuser.openstack.org) 获取。OpenInfra 基金会创建该出版物是为了促进在运行 OpenStack 云以及跨行业云基础设施的个人之间的知识共享和协作解决问题。

更多的文档由特定的 OpenStack 供应商提供，这些文档是供应商特有的，描述了特定的发行版。

完整的 Red Hat 文档，包括知识库和参考架构，仅对客户开放，但基础的产品文档可以从 [`https://access.redhat.com/products`](https://access.redhat.com/products) 下载。在登录页面上选择 Red Hat OpenStack Platform 文档。你可以在线阅读，也可以下载 EPUB 或 PDF 格式。

我在表 11-1 和表 11-2 中分别列出了 OpenStack 的支持服务以及 OpenStack 使用的网络端口。

**表 11-2** OpenStack 使用的网络端口

| 服务 | 端口号 |
| --- | --- |
| `Keystone` 管理 API 端点 | `35357` |
| `Keystone` 公共 API 端点 | `5000` |
| `Glance` API 端点 | `9292` |
| `Cinder` 块存储和 `iSCSI` 目标 | `8776`, `3260` |
| `Nova` 计算服务 | `8774` |
| `Nova` API | `8773`, `8775` |
| 通过 VNC 协议访问实例 | `5900–5999` |
| 用于浏览器访问的 VNC 代理 | `6080` |
| 用于浏览器访问的 HTML5 代理 | `6082` |
| `Swift` 对象存储和 `rsync` | `8080`, `6000`, `6001`, `6002`, `873` |
| `Heat` 编排服务 | `8004` |
| `Neutron` 网络服务 | `9696` |
| `RabbitMQ` AMQP 消息代理 | `5672` |
| `MariaDB` 数据库 | `3306` |

**表 11-1** OpenStack 及其支持服务

| 服务 | 描述 |
| --- | --- |
| `rabbitmq-server` | RabbitMQ：AMQP 消息代理。 |
| `mariadb` | MariaDB：最流行的数据库服务器之一。被大多数 OpenStack 服务使用。 |
| `glance-api` | Glance API：提供对镜像服务 REST API 的访问。 |
| `cinder-api` | Cinder API：提供对块存储服务 REST API 的访问。 |
| `cinder-scheduler` | Cinder 调度器：选择用于创建卷的最佳存储提供程序节点。 |
| `cinder-volume` | Cinder 卷：响应发送到块存储服务的读写请求以维护状态。通过驱动程序架构与各种存储提供程序交互。 |
| `cinder-backup` | Cinder 备份：将任意类型的卷备份到备份存储提供程序。 |
| `nova-api` | Nova API：接受并响应最终用户的计算 API 调用。 |
| `nova-scheduler` | Nova 调度器：从队列中获取虚拟机实例请求，并确定其在哪个计算服务器主机上运行。 |
| `nova-conductor` | Nova 协调器：协调 `nova-compute` 服务与数据库之间的交互。 |
| `nova-consoleauth` | Nova 控制台授权：为控制台代理提供的用户授权令牌。 |
| `nova-novncproxy` | Nova noVNC 代理：提供通过 VNC 连接访问正在运行的实例的代理。 |
| `nova-compute` | Nova 计算：一个工作守护进程，通过虚拟机管理程序 API 创建和终止虚拟机实例。 |
| `mongodb` | 用于 `Ceilometer` 服务的 NoSQL 数据库。 |
| `ceilometer-central` | Ceilometer 中央服务：运行在中央管理服务器上，轮询不绑定到实例或计算节点的资源利用统计信息。 |
| `httpd` | Apache Web 服务器：用于 Horizon 和 Keystone。 |
| `heat-engine` | Heat 引擎：编排模板的启动，并向 API 消费者提供事件回传。 |
| `heat-api` | Heat API：一个 OpenStack 原生 REST API，通过远程过程调用 (RPC) 将 API 请求发送到 Heat 引擎进行处理。 |
| `heat-api-cfn` | Heat 云形成 API：一个与 AWS CloudFormation 兼容的 AWS Query API。它通过 RPC 将 API 请求发送到 Heat 引擎进行处理。 |
| `neutron-server` | Neutron 服务器：接受 API 请求并将其路由到适当的 OpenStack 网络插件以执行操作。 |
| `neutron-l3-agent` | Neutron 三层代理：负责路由和 NAT 服务的代理。 |
| `neutron-dhcp-agent` | Neutron DHCP 代理：借助 `dnsmasq` 进程，为实例提供 DHCP 服务。 |
| `neutron-metadata-agent` | Neutron 元数据代理：与 Nova 配合，向正在运行的实例提供元数据信息。 |
| `openvswitch` | Open vSwitch：分布式虚拟多层交换机的开源实现。 |
| `neutron-openvswitch-agent` | Neutron Open vSwitch 代理：与 `neutron-server` 协作，通过消息代理向 OVS 发送命令。 |
| `openstack-swift-proxy` | OpenStack Swift 代理：接受 OpenStack 对象存储 API 和原始 HTTP 请求以上传文件、修改元数据和创建容器。 |
| `openstack-swift-account` | OpenStack Swift 账户：管理在对象存储中定义的账户。 |
| `openstack-swift-container` | OpenStack Swift 容器：管理对象存储中容器或文件夹的映射。 |
| `openstack-swift-object` | OpenStack Swift 对象：管理存储节点上的实际对象，例如文件。 |


我想感谢所有的读者。我希望你们觉得这本书有趣且有用，并且像我享受写作过程一样享受阅读的乐趣。
