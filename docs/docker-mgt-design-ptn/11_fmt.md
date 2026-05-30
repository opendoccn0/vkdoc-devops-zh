# 十一、日志和监控

Docker 包括几个内置的容器日志驱动，比如`json-file`、`syslog`、`journald`、`gelf`、`fluentd`和`awslogs`。Docker 还提供了`docker logs`命令来获取容器的日志。Docker 1.13 包括一个实验性的特性，使用`docker service logs`命令获取 Docker 服务日志。

## 问题

Docker Swarm 模式不包括针对 Docker 服务和容器的本地监控服务。此外，获取服务日志的实验性特性是一个命令行特性，并且每个服务都需要运行该特性。缺少一个日志记录服务，通过它可以收集所有服务的日志和指标，并在仪表板中查看。

## 解决方案

Sematext 是一个集成的数据分析平台，为指标和事件收集提供 SPM 性能监控，为日志收集提供 Logsene，包括性能指标、日志和事件之间的关联。Logsene 是一个托管的 ELK (Elasticsearch，Logtash，Kibana)栈。需要在群中的每个群节点上安装 Sematext Docker 代理，用于持续收集日志、指标和事件，如图 11-1 所示。

![A454123_1_En_11_Fig1_HTML.gif](img/A454123_1_En_11_Fig1_HTML.gif)

图 11-1。Sematext Docker agent on each Swarm node

本章涵盖以下主题：

*   设置环境
*   创建 SPM 应用
*   创建 Logsene 应用
*   将 Sematext Docker 代理部署为服务
*   在 Docker Swarm 上创建 MySQL 数据库部署
*   监控 Docker 群体指标
*   获取 Logsene 中的 Docker 群集日志

## 设置环境

使用 Docker for AWS 启动一个由一个管理器和两个工作者节点组成的三节点集群。(这将在第三章中讨论。)从 EC2 控制台获取 manager 节点实例的公共 IP 地址，并通过 SSH 登录到该实例。

```
[root@localhost ∼]# ssh -i "docker.pem" docker@54.227.123.67
Welcome to Docker!
```

使用 Sematext SPM 和 Logsene 通过 Docker Swarm 进行日志记录和监控的过程如下。

1.  在 [`https://apps.sematext.com/ui/registration`](https://apps.sematext.com/ui/registration) 开户。
2.  在 [`https://apps.sematext.com/ui/login`](https://apps.sematext.com/ui/login) 登录用户账号。
3.  从 [`https://apps.sematext.com/ui/integrations?newUser`](https://apps.sematext.com/ui/integrations?newUser) 中选择集成(Logsene app 和 SPM Docker app)，如步骤 4 和 5 所列。
4.  创建一个 SPM(一个性能监控应用)。应用就像是数据的命名空间。生成 SPM 令牌，用于在每个群节点上安装 Sematext 代理。
5.  创建一个 Logsene 应用。生成一个 Logsene 令牌，该令牌也用于在每个群节点上安装 Sematext 代理。
6.  在每个群节点上安装一个 Sematext 代理。在 SPM 仪表板和 Logsene 仪表板中开始收集 Docker 群体指标、日志和事件。

## 创建 SPM 应用

在 [`https://apps.sematext.com/ui/integrations?newUser`](https://apps.sematext.com/ui/integrations?newUser) 登录 Sematext 账户，显示整合页面。对于 SPM Docker 应用，请从基础架构和应用性能监控中选择 Docker。在添加 SPM Docker App 对话框中，指定一个应用名称(`DockerSwarmSPM`)，如图 11-2 所示。点击创建应用。

![A454123_1_En_11_Fig2_HTML.jpg](img/A454123_1_En_11_Fig2_HTML.jpg)

图 11-2。Adding a SPM Docker app

创建一个 SPM App，如图 11-3 所示。列出了几种客户端配置。

![A454123_1_En_11_Fig3_HTML.jpg](img/A454123_1_En_11_Fig3_HTML.jpg)

图 11-3。SPM app is created

点击 Docker Swarm 的客户端配置选项卡，如图 11-4 所示。Docker Swarm 选项卡显示`docker service create`命令，为 Sematext Docker 代理创建服务；复制命令。该命令包含一个`SPM_TOKEN`，它对于每个 SPM 应用都是唯一的。

![A454123_1_En_11_Fig4_HTML.jpg](img/A454123_1_En_11_Fig4_HTML.jpg)

图 11-4。Docker Swarm configuration

SPM app 被添加到仪表盘中，如图 11-5 所示。单击应用链接导航至应用报告，其中显示了 SPM 应用收集的监控数据、指标和事件，以及根据这些数据生成的图表。

![A454123_1_En_11_Fig5_HTML.jpg](img/A454123_1_En_11_Fig5_HTML.jpg)

图 11-5。DockerSwarmSPM app on the dashboard

如图 11-6 所示，app 还没有收到任何数据。所有度量图形最初都是空的，但是当开始接收数据时，它们会显示图形。

![A454123_1_En_11_Fig6_HTML.jpg](img/A454123_1_En_11_Fig6_HTML.jpg)

图 11-6。The DockerSwarmSPM app has not received any data

## 创建 Logsene 应用

要创建 Logsene app，在 [`https://apps.sematext.com/ui/integrations?newUser`](https://apps.sematext.com/ui/integrations?newUser) 的集成页面中选择 Logs App，如图 11-7 所示。

![A454123_1_En_11_Fig7_HTML.jpg](img/A454123_1_En_11_Fig7_HTML.jpg)

图 11-7。Selecting the Logs app

在添加登录应用对话框中，指定应用名称(`DockerSwarmLogsene`)并点击创建应用，如图 11-8 所示。

![A454123_1_En_11_Fig8_HTML.jpg](img/A454123_1_En_11_Fig8_HTML.jpg)

图 11-8。Adding the Logsene app

一个名为`DockerSwarmLogsene`的新 Logsene 应用被创建，如图 11-9 所示。复制生成的`LOGSENE_TOKEN`，我们将使用它在 Docker 群中创建一个 Sematext Docker 代理服务。

![A454123_1_En_11_Fig9_HTML.jpg](img/A454123_1_En_11_Fig9_HTML.jpg)

图 11-9。The Logsene app is added and LOGSENE_TOKEN is generated

一个名为`DockerSwarmLogsene`的新 Logsene 应用被添加到仪表板中，如图 11-10 所示。

![A454123_1_En_11_Fig10_HTML.jpg](img/A454123_1_En_11_Fig10_HTML.jpg)

图 11-10。The DockerSwarmLogsene app

点击`DockerSwarmLogsene` app 链接，显示 app 采集的日志数据。最初，应用没有接收到任何数据，如图 11-11 中的消息所示，因为我们还没有在 Docker Swarm 上配置 Sematext Docker 代理服务。Logsene UI 与 Kibana 仪表板集成在一起。

![A454123_1_En_11_Fig11_HTML.jpg](img/A454123_1_En_11_Fig11_HTML.jpg)

图 11-11。The app does not receive any data at first

## 连接 SPM 和 Logsene 应用

接下来，连接 SPM 和 Logsene 应用，以便 SPM 收集的指标和事件与 Logsene 应用集成。选择集成➤互联应用，如图 11-12 所示。

![A454123_1_En_11_Fig12_HTML.jpg](img/A454123_1_En_11_Fig12_HTML.jpg)

图 11-12。

Choosing Integrations ➤ Connected Apps

选择 `DockerSwarmSPM` 作为第一个 app，`DockerSwarmLogsene` 作为第二个 app，如图 11-13 所示。然后点击连接应用。

![A454123_1_En_11_Fig13_HTML.jpg](img/A454123_1_En_11_Fig13_HTML.jpg)

图 11-13。

DockerSwarmLogsene

已连接的应用被列出，如图 11-14 所示。

![A454123_1_En_11_Fig14_HTML.jpg](img/A454123_1_En_11_Fig14_HTML.jpg)

图 11-14。

The connected apps

## 将 Sematext Docker 代理部署为服务

之前复制的 `docker service create` 命令只包含了 `SPM_TOKEN` 令牌。添加从 Logsene 应用获得的 `–e LOGSENE_TOKEN`。在群管理器节点上运行 `docker service create` 命令。

```
∼ $ docker service create --mode global \
> --restart-condition any \
> --name sematext-agent-docker \
> --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
> --mount type=bind,src=/,dst=/rootfs,readonly=true \
> -e SPM_TOKEN=9b5552fd-001d-44f0-9452-76046d4a3413 \
> -e LOGSENE_TOKEN=81ac5395-fe8f-47d9-93b2-dc00c649116a \
>   sematext/sematext-agent-docker

oubjk53mpdnjgak5dgfdxs4ft

```

为语义对接代理创建服务；使用 `docker service ls` 列出。

```
∼ $ docker service ls
ID            NAME                   MODE    REPLICAS  IMAGE      PORTS
oubjk53mpdnj  sematext-agent-docker  global  3/3       sematext/sematext-agent-docker:latest   

```

列出服务任务。因为这是一个全局服务，所以在每个节点上启动一个任务。

```
∼ $ docker service ps sematext-agent-docker
ID             NAME                                                 IMAGENODE                            DESIRED STATE   CURRENT STATE           ERROR   PORTS
5jvl7gnvl0te   sematext-agent-docker.8d0qv1epqu8xop4o2f94i8j40      sematext/sematext-agent-docker:latest
ip-172-31-8-4.ec2.internal      Running         Running 2 minutes ago
y53f20d3kknh   sematext-agent-docker.xks3sw6qgwbcuacyypemfbxyj      sematext/sematext-agent-docker:latest   
ip-172-31-31-117.ec2.internal   Running         Running 2 minutes ago                      
t5w2pxy4fc9l       sematext-agent-docker.r02ftwtp3n4m0cl7v2llw4gi8   sematext/sematext-agent-docker:latest   
ip-172-31-44-8.ec2.internal     Running         Running 2 minutes ago                      

```

如果额外的节点被添加到群中，则 Sematext Docker 代理在新节点上启动服务任务。例如，更新 CloudFormation 栈，将管理节点的数量增加到 3 个，将工作节点的数量增加到 5 个，如图 11-15 所示。

![A454123_1_En_11_Fig15_HTML.jpg](img/A454123_1_En_11_Fig15_HTML.jpg)

图 11-15。

Increasing the number of worker nodes

当栈更新完成时，群节点增加到三个管理节点和五个工作节点。

```
∼ $ docker node ls
ID                          HOSTNAME                      STATUS AVAILABILITY MANAGER STATUS
8d0qv1epqu8xop4o2f94i8j40   ip-172-31-8-4.ec2.internal    Ready  Active              
9rvieyqnndgecagbuf73r9gs5   ip-172-31-35-125.ec2.internal Ready  Active       Reachable
j4mg3fyzjtsdcnmr7rkiytltj   ip-172-31-18-156.ec2.internal Ready  Active              
mhbbunhl358chah1dmr0y6i71   ip-172-31-7-78.ec2.internal   Ready  Active       Reachable
r02ftwtp3n4m0cl7v2llw4gi8   ip-172-31-44-8.ec2.internal   Ready  Active              
vdamjjjrz7a3ri3prv9fjngvy   ip-172-31-6-92.ec2.internal   Ready  Active              
xks3sw6qgwbcuacyypemfbxyj * ip-172-31-31-117.ec2.internal Ready  Active       Leader
xxyy4ys4oo30bb4l5daoicsr2   ip-172-31-21-138.ec2.internal Ready  Active      

```

向群组添加节点会在添加的节点上启动一个语义代理。

```
∼ $ docker service ps sematext-agent-docker
ID                 NAME                                            IMAGE                                    NODE                             DESIRED STATE CURRENT STATE         ERROR              PORTS
cgaturw05p59       sematext-agent-docker.xxyy4ys4oo30bb4l5daoicsr2 sematext/sematext-agent-docker:latest    ip-172-31-21-138.ec2.internal    RunningRunning 2 minutes ago                        
lj4f46q3ydv1        sematext-agent-docker.j4mg3fyzjtsdcnmr7rkiytltj   sematext/sematext-agent-docker:latest    ip-172-31-18-156.ec2.internal    RunningRunning 2 minutes ago     
v54bjs3c8u5r        sematext-agent-docker.vdamjjjrz7a3ri3prv9fjngvy   sematext/sematext-agent-docker:latest    ip-172-31-6-92.ec2.internal      Running   Running 2 minutes ago      
s7arohbeoake       sematext-agent-docker.9rvieyqnndgecagbuf73r9gs5   sematext/sematext-agent-docker:latest    ip-172-31-35-125.ec2.internal    Running    Running 3 minutes ago                        
ixpri65xwpds       sematext-agent-docker.mhbbunhl358chah1dmr0y6i71   sematext/sematext-agent-docker:latest    ip-172-31-7-78.ec2.internal      Running    Running 4 minutes ago                        
5jvl7gnvl0te       sematext-agent-docker.8d0qv1epqu8xop4o2f94i8j40   sematext/sematext-agent-docker:latest    ip-172-31-8-4.ec2.internal       Running    Running 15 minutes ago                       
y53f20d3kknh       sematext-agent-docker.xks3sw6qgwbcuacyypemfbxyj   sematext/sematext-agent-docker:latest    ip-172-31-31-117.ec2.internal    Running    Running 15 minutes ago                       
t5w2pxy4fc9l       sematext-agent-docker.r02ftwtp3n4m0cl7v2llw4gi8   sematext/sematext-agent-docker:latest    ip-172-31-44-8.ec2.internal      Running    Running 15 minutes ago                       
```

## 在 Docker Swarm 上创建 MySQL 数据库服务

在本节中，我们将创建一个 MySQL 数据库服务，使用我们安装的 Sematext Docker 代理，通过 Sematext SCM 和 Logsene 从该服务中收集指标、日志和事件。首先，运行下面的命令来创建一个有 10 个副本的`mysql`服务。

```
∼ $ docker service create \
>   --env MYSQL_ROOT_PASSWORD='mysql'\
>   --replicas 10 \
>   --name mysql \
>  mysql

rmy45fpa31twkyb3dowzpc74a
```

除了 Sematext Docker 代理服务之外，还会创建并列出该服务。

```
∼ $ docker service ls
ID           NAME                  MODE       REPLICAS IMAGE                     PORTS
oubjk53mpdnj sematext-agent-docker global     8/8      sematext/sematext-agent-docker:latest
rmy45fpa31tw mysql                 replicated 10/10    mysql:latest
```

还列出了`mysql`服务的服务任务。

```
∼ $ docker service ps mysql
ID               NAME      IMAGE           NODE                               DESIRED STATECURRENT STATE          ERROR      PORTS
x8j221ws4kx2     mysql.1   mysql:latest    ip-172-31-21-138.ec2.internal      Running     Running 13 seconds ago                       
98rbd6nwspqz     mysql.2   mysql:latest    ip-172-31-44-8.ec2.internal        Running     Running 11 seconds ago                       
vmq0lylni8or     mysql.3   mysql:latest    ip-172-31-8-4.ec2.internal         Running    Running 24 seconds ago                       
0vb6oda3yh3d     mysql.4   mysql:latest    ip-172-31-7-78.ec2.internal        Running   Running 23 seconds ago                       
vdpplkyxy1uy     mysql.5   mysql:latest    ip-172-31-6-92.ec2.internal        Running   Running 23 seconds ago                       
9ser7fwz6998     mysql.6   mysql:latest    ip-172-31-18-156.ec2.internal      Running   Running 17 seconds ago                       
vfsfvanghns0     mysql.7   mysql:latest    ip-172-31-18-156.ec2.internal      Running   Running 17 seconds ago                       
v71qwpvjhhzn     mysql.8   mysql:latest    ip-172-31-6-92.ec2.internal        Running   Running 23 seconds ago                       
j7172i5ml43d     mysql.9   mysql:latest    ip-172-31-31-117.ec2.internal      Running   Running 24 seconds ago                       
5p5mg2wnbb0o     mysql.10  mysql:latest    ip-172-31-35-125.ec2.internal      Running  Running 20 seconds ago                       
```

在 Swarm 上启动 Sematext Docker 代理服务和 MySQL 数据库服务后，SPM 和 Logsene 应用都开始接收数据，如仪表板中的`Data Received`列所示。参见图 11-16。

![A454123_1_En_11_Fig16_HTML.jpg](img/A454123_1_En_11_Fig16_HTML.jpg)

图 11-16。DockerSwarmSPM overview

## 监控 Docker 群体指标

在 Swarm 上启动`mysql`服务后，服务的指标开始加载到 SPM——性能监控仪表板中。一旦安装了 Sematext Docker 代理，并且部署中的新指标可用，就会出现这种情况。显示不同指标的图表，包括主机 CPU、容器 CPU、容器内存、容器计数、容器内存故障计数器、容器交换、容器 I/O 吞吐量、容器网络流量和容器网络错误，如图 11-17 所示。

![A454123_1_En_11_Fig17_HTML.jpg](img/A454123_1_En_11_Fig17_HTML.jpg)

图 11-17。Docker Swarm SPM overview

通过在导航中选择 Docker，可以显示 Docker 容器指标，包括容器计数、容器 CPU、容器磁盘、容器内存和容器网络。Docker 容器计数指标如图 11-18 所示。

![A454123_1_En_11_Fig18_HTML.jpg](img/A454123_1_En_11_Fig18_HTML.jpg)

图 11-18。Docker metrics

Docker ➤容器网络选项显示接收和传输的网络流量、接收速率和传输速率。通过选择操作系统➤磁盘，可以显示已使用的操作系统磁盘空间。指标收集粒度可以设置为自动粒度(默认)、按月、按周、按天、按小时、按 5 分钟或按 1 分钟。可以使用日志按钮显示日志概述。

如果图表未设置为默认的自动刷新，请单击刷新图表按钮刷新图表。

使用 Logsene UI 或 Kibana 4 显示详细的日志，我们将在下一节中讨论。

## 获取 Logsene 中的 Docker 群集日志

在利润导航中选择日志 dockerswarmLogsene 以显示 logsene 收集的日志。显示日志计数、日志事件和过滤字段，如图 11-19 所示。要搜索由`mysql`服务生成的日志，请将“`mysql`”添加到搜索字段，然后单击搜索按钮。显示由`mysql` Docker 服务生成的日志，包括状态消息，如`"mysqld ready for connections"`。单击刷新按钮刷新日志。

![A454123_1_En_11_Fig19_HTML.jpg](img/A454123_1_En_11_Fig19_HTML.jpg)

图 11-19。Logs generated by the mysql Docker Service

Logsene 收集所有的 Docker 事件，例如`mysql:latest`映像的 Docker pull 事件，如图 11-20 所示。

![A454123_1_En_11_Fig20_HTML.jpg](img/A454123_1_En_11_Fig20_HTML.jpg)

图 11-20。Logs for Docker event for mysql image pull

另一个 Docker 事件(卷装载)的日志如图 11-21 所示。

![A454123_1_En_11_Fig21a_HTML.jpg](img/A454123_1_En_11_Fig21a_HTML.jpg) ![A454123_1_En_11_Fig21b_HTML.jpg](img/A454123_1_En_11_Fig21b_HTML.jpg)

图 11-21。Logs for Docker event volume mount

## 摘要

本章讨论了使用 Sematext SPM 性能监控和 Logsene 日志管理对 Docker 群进行连续日志记录和监控。首先，您学习了如何创建 SPM 应用和 Logsene 应用。然后，您在每个群节点上安装了 Sematext 代理服务，并在 SPM 仪表板中监控指标和事件。您还了解了如何在 Logsene UI 或 Kibana 4 仪表板中监控日志。下一章将讨论 Docker 集群中的负载均衡。