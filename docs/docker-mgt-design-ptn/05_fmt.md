# 五、扩展服务

Docker Engine 适合开发运行在彼此隔离的 Docker 容器中的轻量级应用。Docker 容器能够提供自己的网络和文件系统。

## 问题

Docker 引擎(在原生群模式之前)被设计用来运行必须单独启动的 Docker 容器。考虑需要创建服务的多个副本或实例的用例。随着 Docker 容器中运行的应用的客户端负载增加，该应用可能需要在多个节点上运行。Docker 引擎的一个限制是，每次为 Docker 映像启动 Docker 容器时，必须运行`docker run`命令。如果 Docker 应用必须在三个节点上运行，那么`docker run <img>`命令也必须在每个节点上运行，如图 5-1 所示。Docker 引擎中不提供扩展应用或运行多个副本的功能(在 Docker 1.12 原生群模式支持之前)。

![A454123_1_En_5_Fig1_HTML.gif](img/A454123_1_En_5_Fig1_HTML.gif)

图 5-1。Docker engine without provision for scaling

## 解决方案

Docker 群模式提供了扩展 Docker 服务的功能。服务抽象与零个或多个副本(任务)相关联，每个任务为服务启动一个 Docker 容器。该服务可以根据需要扩大或缩小规模，以运行更多/更少的副本。只需一个`docker service scale <svc>=<replicas>`命令，服务就可以运行所需数量的副本，如图 5-2 所示。如果要跨分布式集群启动 10 个服务副本，那么一个命令就能够提供扩展。

![A454123_1_En_5_Fig2_HTML.gif](img/A454123_1_En_5_Fig2_HTML.gif)

图 5-2。Docker Swarm mode with provision for scaling

只有复制的服务才支持伸缩。全局服务在集群中的每个节点上运行一个服务任务。第三章介绍了扩展服务，在本章中，我们将讨论第三章中未讨论的扩展服务的其他一些方面。本章涵盖以下主题:

*   设置环境
*   创建复制的服务
*   扩大服务规模
*   缩小服务规模
*   移除服务
*   全球服务无法扩展
*   在同一命令中扩展多个服务
*   离开集群的节点上的服务副本替换

## 设置环境

在 Docker 上为 Swarm 创建一个三节点 Swarm，这在第三章讨论。你在另一章中为 AWS Swarm 创建的 Docker 可能在本章中使用。为 Swarm manager 获取 EC2 实例的公共 IP 地址。

使用用户“docker”通过 SSH 登录到 Swarm manager EC2 实例。

```
[root@localhost ∼]# ssh -i   "docker.pem"  docker@34.200.225.39
Welcome to Docker!
```

命令列出了集群中的节点。

```
∼ $ docker node ls
ID                         HOSTNAME                     STATUS  AVAILABILITY  MANAGER STATUS
ilru4f0i280w2tlsrg9hglwsj   ip-172-31-10-132.ec2.internal  Ready   Active             
w5to186ipblpcq390625wyq2e   ip-172-31-37-135.ec2.internal  Ready   Active             
zkxle7kafwcmt1sd93kh5cy5e * ip-172-31-13-155.ec2.internal  Ready   Active        Leader
```

## 创建复制的服务

正如第四章所讨论的，Docker Swarm 模式支持两种类型的服务——全局服务和复制服务。默认为复制模式。只有复制的服务可以扩展。接下来，使用`docker service create`命令为 MySQL 数据库创建一个复制服务，最初由一个副本组成，如`--replicas`选项中所指定的。如果没有指定`--replicas`选项，默认的副本数量也是一个。

```
∼ $ docker service create \
>   --env MYSQL_ROOT_PASSWORD='mysql'\
>   --replicas 1 \
>   --name mysql \
>  mysql
ndu4kwqk9ol7e7wxvv5bremr4
```

使用`docker service ls`列出服务。

```
∼ $ docker service ls
ID              NAME          MODE                REPLICAS            IMAGE          PORTS
ndu4kwqk9ol7    mysql         replicated          1/1                 mysql:latest        
```

由于服务副本需要一段时间(尽管只有几秒钟)才能启动，最初 0/1 个副本可能会列在`REPLICAS`列中，这意味着运行一个服务副本的理想状态还没有达到。几秒钟后运行相同的命令，并且`1/1 REPLICAS`应该被列为正在运行。

可选地，也可以通过设置`--mode`选项来运行`docker service create`命令。如果先前创建了`mysql`服务，则删除该服务，并按如下方式使用`--mode`选项。

```
∼ $ docker service rm mysql
mysql
∼ $ docker service create \
>   --mode replicated \
>   --env MYSQL_ROOT_PASSWORD='mysql'\
>   --replicas 1 \
>   --name mysql \
>  mysql

rl2s2ptgbs9z2t7fy5e63wf2j
```

创建的`mysql`服务没有`--mode`复制选项。用`docker service ps mysql`列出服务副本或任务。将列出一个副本。

```
∼ $ docker service ps mysql
ID            NAME    IMAGE   NODE              DESIRED STATE  CURRENT STATE  ERROR   PORTS
yrikmh7mciv7  mysql.1 mysql:  ip-172-31-13-     Running        Running 21                       latest  155.ec2.internal                 seconds ago                         
```

如果省略了`--replicas`选项，默认情况下会创建一个服务副本。应该提到的是，运行 MySQL 数据库的多个副本并不自动意味着它们共享数据，因此访问一个副本不会给你与另一个副本相同的数据。使用挂载共享数据将在第六章中讨论。

## 扩大服务规模

具有以下语法的`docker service scale`命令可用于扩大/缩小服务，这改变了服务的期望状态。

```
docker service scale SERVICE=REPLICAS [SERVICE=REPLICAS...]
```

首先，将服务扩展到三个副本。

```
∼ $ docker service scale mysql=3
mysql scaled to 3
```

随后，三个任务被按计划列在群中的三个节点上。

```
∼ $ docker service ps mysql
ID            NAME     IMAGE   NODE             DESIRED STATE CURRENT STATE    ERROR   PORTS
yrikmh7mciv7  mysql.1  mysql:  ip-172-31-13-    Running       Running 37                       latest  155.ec2.internal               seconds ago
3zxmotmy6n2t  mysql.2  mysql:  ip-172-31-37-    Running       Running 7                       latest  135.ec2.internal               seconds ago
rdfsowttd3b9  mysql.3  mysql:  ip-172-31-10-    Running       Running 7                       latest  132.ec2.internal               seconds ago
```

除了 manager 节点上的一个副本之外，两个 worker 节点上还各启动了一个副本。如果在管理器节点上运行`docker ps`命令，那么只列出一个用于`mysql` Docker 映像的 Docker 容器。

```
∼ $ docker ps
CONTAINER ID  IMAGE   COMMAND           CREATED        STATUS  PORTS     NAMES
6d2161a3b282  mysql:  "docker-          50 seconds ago Up 49   3306/tcp  mysql.1.yrikmh7mci              latest   entrypoint..."                  seconds           v7dsmql1nhdi62l
```

还可以使用带有`--replicas`选项的`docker service update`命令来扩展服务。例如，将其扩展到 50 个副本。

```
∼ $ docker service update --replicas=50  mysql
mysql
```

该服务扩展到 50 个副本，随后列出了 50 个服务任务。

```
∼ $ docker service ps -f desired-state=running mysql
ID                  NAME                IMAGE               NODE                DESIRED STATE       CURRENT STATE              ERROR               PORTS
t026kjbsgzmq        mysql.1             mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 11 seconds ago                        
f3tx2kbe55dh        mysql.2             mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 20 seconds ago                        
5mzej75us115        mysql.3             mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 13 seconds ago                        
wluix1b3z863        mysql.4             mysql:latest        ip-172-31-13-155.ec2.internal   Running             Preparing 13 seconds ago                      
9ld8smvahk9g        mysql.5             mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 47 seconds ago                        
3tgw8ni5mfi1        mysql.6             mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
1gm8e7pxkg0o        mysql.7             mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 46 seconds ago                        
iq5p2g48oagq        mysql.8             mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
i4yh072h1gs6        mysql.9             mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 46 seconds ago                        
r1z5tgu0dg13        mysql.10            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
mekfjvxi9pds        mysql.11            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
nd8f2pr4oivc        mysql.12            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
xou9hztlj637        mysql.13            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
t95flokvca2y        mysql.14            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
rda5shwwfmsc        mysql.15            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
ibb2fk2llm3w        mysql.16            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 47 seconds ago                        
st4ofpvrfaip        mysql.17            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
iw4daunt6s63        mysql.18            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 47 seconds ago                        
vk4nzq7utyl2        mysql.19            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
oj59qjcy51qw        mysql.20            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
wiou769z8xeh        mysql.21            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 47 seconds ago                        
5exwimn64w94        mysql.22            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 48 seconds ago                        
agqongnh9uu3        mysql.23            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
ynkvjwgqqqlx        mysql.24            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 47 seconds ago                        
yf87kbsn1cga        mysql.25            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 10 seconds ago                        
xxqj62007cxd        mysql.26            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
50ym9i8tjwd5        mysql.27            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
7btl2pga1l5o        mysql.28            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
62dqj60q1ol8        mysql.29            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
psn7zl4th2zb        mysql.30            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Preparing 16 seconds ago                      
khsj2an2f5gk        mysql.31            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
rzpndzjpmuj7        mysql.32            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
9zrcga93u5fi        mysql.33            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
x565ry5ugj8m        mysql.34            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 48 seconds ago                        
o1os5dievj37        mysql.35            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
dritgxq0zrua        mysql.36            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                         
n8hs01m8picr        mysql.37            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 47 seconds ago                        
dk5w0qnkfb63        mysql.38            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
joii103na4ao        mysql.39            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
db5hz7m2vac1        mysql.40            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 46 seconds ago                        
ghk6s12eeo48        mysql.41            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 45 seconds ago                        
jbi8aksksozs        mysql.42            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 47 seconds ago                        
rx3rded30oa4        mysql.43            mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 47 seconds ago                        
c3zaacke440s        mysql.44            mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 45 seconds ago                        
l6ppiurx4306        mysql.46            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
of06zibtlsum        mysql.47            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
kgjjwlc9zmp8        mysql.48            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
rw1icgkyw61u        mysql.49            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 46 seconds ago                        
j5jpl9a5jgbj        mysql.50            mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 47 seconds ago                         
```

小规模的 MySQL 数据库服务可能不会从扩展到 50 个副本中受益，但是企业规模的应用可以使用 50 个甚至更多的副本。

## 缩小服务规模

一项服务可以在扩大的同时缩小。一个服务甚至可以缩减到没有复制品。通过使用`docker service update`或`docker service scale`命令将副本数量设置为`0`，可以将`mysql`服务缩小到没有副本。

```
∼ $ docker service scale mysql=0
mysql scaled to 0
```

服务缩减到没有副本。没有列出正在运行的服务副本。

```
∼ $ docker service ps -f desired-state=running mysql
ID               NAME                IMAGE               NODE         DESIRED STATE       CURRENT STATE       ERROR               PORTS
```

实际的服务任务可能需要一段时间才能关闭，但是所有任务的期望状态都被设置为`Shutdown`。

将服务扩展为无任务不会运行任何任务，但服务不会被删除。例如，`mysql`服务可以再次从无任务扩大到三个任务。

```
∼ $ docker service scale mysql=3
mysql scaled to 3
```

三个服务任务开始运行。

```
∼ $ docker service ps -f desired-state=running mysql
ID               NAME           IMAGE         NODE                   DESIRED STATE    CURRENT STATE           ERROR               PORTS
py7aqwy2reku     mysql.1        mysql:latest  ip-172-31-37-135.ec2.internal   Running          Running 9 seconds ago  
re1l3q3iwmvo     mysql.2        mysql:latest  ip-172-31-37-135.ec2.internal   Running          Running 9 seconds ago   
h7my2ucpfz3u     mysql.3        mysql:latest  ip-172-31-37-135.ec2.internal   Running          Running 9 seconds ago  
```

## 移除服务

可以使用`docker service rm`命令删除服务。

```
∼ $ docker service rm mysql
mysql
```

`mysql`服务被删除后不再列出。

```
∼ $ docker service ls
ID            NAME         MODE                REPLICAS            IMAGE               PORTS
```

使用`docker service rm`命令可以删除多个服务。为了进行演示，您可以创建两个服务，`hello-world`和`nginx`。

```
∼ $ docker service create \
>   --name hello-world \
>   --publish 8080:80 \
>   --replicas 2 \
>   tutum/hello-world
t3msb25rc8b6xcm30k0zoh4ws
∼ $ docker service create --name nginx nginx
ncn4aqkgzrcjc8w1uorjo5jrd
∼ $ docker service ls
ID             NAME         MODE         REPLICAS   IMAGE                    PORTS
ncn4aqkgzrcj   nginx        replicated   1/1        nginx:latest              
t3msb25rc8b6   hello-world   replicated   2/2        tutum/hello-world:latest  *:8080->80/tcp
```

随后，用一个`docker service rm`命令删除这两个服务。如果命令成功，则输出删除的服务。

```
∼ $ docker service rm nginx hello-world
nginx
hello-world
```

## 全球服务无法扩展

全局服务在群中的每个节点上创建一个服务任务，并且不能扩展。使用`docker service create`命令为 MySQL 数据库创建一个全局服务。该命令的显著区别是`--mode`被设置为`global`，并且不包括`--replicas`选项。

```
∼ $ docker service create \
>   --mode global \
>   --env MYSQL_ROOT_PASSWORD='mysql'\
>   --name mysql-global \
>  mysql

nxhnrsiulymd9n4171cie9a8j
```

创建了全局服务，并且列出服务应该指示设置为`global`的`Mode`。

```
∼ $ docker service ls
ID                NAME            MODE            REPLICAS            IMAGE          PORTS
nxhnrsiulymd      mysql-global    global          3/3                 mysql:latest        
```

在群中的每个节点上创建一个服务任务。

```
∼ $ docker service ps mysql-global
ID                  NAME                                     IMAGE              NODE                           DESIRED STATE    CURRENT STATE           ERROR      PORTS
nfbmkqdh46k0        mysql-global.zkxle7kafwcmt1sd93kh5cy5e   mysql:latest        ip-172-31-13-155.ec2.internal  Running          Running 22 seconds ago                      
t55ba3bobwzf        mysql-global.w5to186ipblpcq390625wyq2e   mysql:latest        ip-172-31-37-135.ec2.internal  Running          Running 22 seconds ago                      
kqg656m30lj3        mysql-global.ilru4f0i280w2tlsrg9hglwsj   mysql:latest        ip-172-31-10-132.ec2.internal  Running          Running 22 seconds ago                      
```

如果将另一个节点添加到群中，服务任务会在新节点上自动开始。

如果对全局服务运行`docker service scale`命令，则服务不会扩展。相反，会输出以下消息。

```
∼ $ docker service scale mysql-global=5
mysql-global: scale can only be used with replicated mode
```

使用`docker service rm`命令，可以像删除复制服务一样删除全局服务。

```
∼ $ docker service rm mysql-global
mysql-global
```

## 使用同一命令扩展多个服务

使用单个`docker service scale`命令可以扩展多个服务。为了演示，创建两个服务:`nginx`和`mysql`。

```
∼ $ docker service create \
>   --replicas 1 \
>   --name nginx \
>   nginx
u6i4e8eg720dwzz425inhxqrp
∼ $ docker service create \
>   --env MYSQL_ROOT_PASSWORD='mysql'\
>   --name mysql \
>  mysql
1umb7e2gr68s54utujr6khjgd
```

请列出这两种服务。每个服务应该运行一个副本。

```
∼ $ docker service ls
ID                 NAME         MODE             REPLICAS         IMAGE           PORTS
1umb7e2gr68s       mysql        replicated       1/1              mysql:latest         
u6i4e8eg720d       nginx        replicated       1/1              nginx:latest         
```

用一个命令扩展`nginx`服务和`mysql`服务。不同的服务可以扩展到不同数量的副本。

```
∼ $ docker service scale mysql=5 nginx=10
mysql scaled to 5
nginx scaled to 10
```

`mysql`服务扩展到 5 个任务，而`nginx`服务扩展到 10 个副本。最初，服务的一些新任务可能还没有开始，比如`nginx`服务，它只列出了 10 个任务中的 8 个正在运行。

```
∼ $ docker service ls
ID                  NAME          MODE                REPLICAS        IMAGE          PORTS
1umb7e2gr68s        mysql         replicated          5/5             mysql:latest        
u6i4e8eg720d        nginx         replicated          8/10            nginx:latest        
```

过一会儿，所有服务任务都应该被列为正在运行，如`nginx`服务的`10/10`所示。

```
∼ $ docker service ls
ID                  NAME          MODE                REPLICAS        IMAGE          PORTS
1umb7e2gr68s        mysql         replicated          5/5             mysql:latest        
u6i4e8eg720d        nginx         replicated          10/10           nginx:latest        
```

可以使用单个`docker service ps`命令列出两个服务的服务任务。

```
∼ $ docker service ps nginx mysql
ID                  NAME                IMAGE               NODE                         DESIRED STATE       CURRENT STATE                ERROR               PORTS
f9g1tw88nppk        mysql.1             mysql:latest        ip-172-31-26-234.ec2.internal   Running             Running about a minute ago                      
zcl1qfdiqrvu        nginx.1             nginx:latest        ip-172-31-10-132.ec2.internal   Running             Running about a minute ago                      
vu4xo99xr0y4        nginx.2             nginx:latest        ip-172-31-13-155.ec2.internal   Running             Running 40 seconds ago                           
xvxgfoacxjos        mysql.2             mysql:latest        ip-172-31-37-135.ec2.internal   Running             Running 41 seconds ago                           
yw0opq5y0x20        nginx.3             nginx:latest        ip-172-31-13-155.ec2.internal   Running             Running 41 seconds ago                           
vb92hkua6eyo        mysql.3             mysql:latest        ip-172-31-13-155.ec2.internal   Running             Running 40 seconds ago                           
1cnqwtb24zvy        nginx.4             nginx:latest        ip-172-31-13-155.ec2.internal   Running             Running 41 seconds ago                           
hclu53xkosva        mysql.4             mysql:latest        ip-172-31-26-234.ec2.internal   Running             Running 40 seconds ago                           
2xjcw4i9xw89        nginx.5             nginx:latest        ip-172-31-10-132.ec2.internal   Running             Running 41 seconds ago                           
ocvb2qctuids        mysql.5             mysql:latest        ip-172-31-10-132.ec2.internal   Running             Running 41 seconds ago                           
l8mlu3jpp9cx        nginx.6             nginx:latest        ip-172-31-10-132.ec2.internal   Running             Running 41 seconds ago                           
p84m8yh5if5t        nginx.7             nginx:latest        ip-172-31-37-135.ec2.internal   Running             Running 41 seconds ago                           
7yp8m7ytt7z4        nginx.8             nginx:latest        ip-172-31-26-234.ec2.internal   Running             Running 24 seconds ago                           
zegs90r015nn        nginx.9             nginx:latest        ip-172-31-37-135.ec2.internal   Running             Running 41 seconds ago                           
qfkpvy28g1g6        nginx.10            nginx:latest        ip-172-31-26-234.ec2.internal   Running             Running 24 seconds ago                           
```

## 离开群体的节点上的服务任务替换

Docker 群模式中的期望状态协调确保了如果资源可用，期望数量的副本正在运行。如果一个节点离开群，在该节点上运行的副本被调度到另一个节点上。从运行在三节点集群中每个节点上的`mysql`服务副本开始，您可以让一个工作节点离开集群。

```
∼ docker swarm 1eave
Node left the swarm.
```

运行在`shutdown`节点上的服务任务的替换服务任务被调度到另一个节点上。

```
∼ s docker service ps mysql

NAME IMAGE NODE DESIRED STATE CURRENT STATE ERROR

6zu7a59ejdxip3y9oeu548hv5 mysql.l mysql ip-10-0-0-46.ec2.internal Running Running 3 minutes ago
441cuufa7sa9möeatqbiq7vi3 mysql.2 mysql ip-10-0-0-28.ec2.internal Running Running about a minute ago
blcdm8Bh6v86gl..pwp6zx3janv mysql.3 mysql ip-10-0-0-28.ec2.internal Running Running 4 seconds ago
Or3oki4acf3d6ils5iazmg425 \_ mysql.3 mysql ip-10-0-0-106.ec2.internal Shutdown Running about a minute ago
```

使其他工人节点也离开蜂群。另一个工作节点上的服务副本也被关闭，并被调度到群中唯一剩余的节点上。

```
∼ s docker service ps mysql

NAME IMAGE NODE DESIRED STATE CURRENT STATE ERROR

6zu7a59ejdxip3y9oeu548hv5 mysql.1 mysql ip-10-0-0-46.ec2\. internal Running Running 5 minutes ago

dbdaxvl6lohlxrsxh5aobjxi8 mysq.2 mysql ip-10-0-0-46.ec2.internal Running Running 7 seconds ago

44tcuufa7sa9m6eatqbiq7vi3 \_ mysql.2 mysql ip-10-0-0-28.ec2.internal Shutdown Running 2 minutes ago

216iu28xh5hztm3bgtvy7ttk8 mysql.3 mysql ip-10-0-0-46.ec2.internal Running Running 7 seconds ago

blcdm88h6v86gLpwp6zx3janv \_ mysql.3 mysql ip-10-0-0-28.ec2.internal Shutdown Running about a minute ago

Or3oki4acf3d6ils5iazmg425 \_ mysql.3 mysql ip-10-0-0-106.ec2.internal Shutdown Running 2 minutes ago
```

如果仅列出所需状态为正在运行的复制副本，则所有复制副本都会在管理器节点上显示为正在运行。

```
∼s docker service ps -f desired-state=running mysql

ID NAME IMAGE NODE DESIRED STATE CURRENT STATE ERROR

6zu7a59ejdxip3y9oeu548hv5 mysql.1 mysql ip-10-0-0-46.ec2.internal Running Running 7 minutes ago

dbdaxvl6lohlxrsxh5aobjxi8 mysql.2 mysql ip-10-0-0-46.ec2.internal Running Running 2 minutes ago

216iu28xh5hztm3bgtvy7ttk8 mysql.3 mysql ip-10-0-0-46.ec2.internal Running Running 2 minutes ago
```

## 摘要

本章讨论了群模式下的服务扩展。只能扩展复制的服务，而不能扩展全局服务。一个服务可以扩展到资源可以支持的尽可能多的副本，也可以缩减到没有副本。使用同一命令可以扩展多个服务。期望状态协调确保期望数量的服务副本正在运行。下一章将介绍 Docker 服务挂载。