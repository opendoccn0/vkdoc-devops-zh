# 四、使用 MySQL 数据库

MySQL 数据库是最常用的开源数据库。Docker 映像“mysql”可用于创建运行 MySQL 数据库实例的 Docker 容器。为单个 MySQL 实例或多个实例单独运行 Docker 缺乏调度多个实例、伸缩和为外部客户机提供服务的功能。在本章中，我们将讨论如何使用 Kubernetes 容器集群管理器来克服所有这些缺陷。

*   设置环境
*   创建服务
*   创建复制控制器
*   列出 POD
*   列出日志
*   描述服务
*   启动交互式 Shell
*   启动 MySQL CLI
*   创建数据库表
*   退出 MySQL CLI 和交互式 Shell
*   缩放副本
*   删除复制控制器

## 设置环境

本章需要以下软件。

*   Docker 引擎(最新版本)
*   库服务器群集管理器 1.01 版
*   Kubernetes(1.01 版)
*   MySQL dock image(最新版本)

我们使用了从 AMI Ubuntu Server 14-04 LTS (HVM)创建的 Amazon EC2 实例，SSD 卷类型- ami-d05e75b8 来安装所需的软件。安装 Docker、Kubernetes 和 Kubectl 的过程在第一章中讨论。获取 Amazon EC2 实例的公共 IP 地址，如图 4-1 所示。

![A418863_1_En_4_Fig1_HTML.gif](img/A418863_1_En_4_Fig1_HTML.gif)

图 4-1。Obtaining the Public IP Address

SSH 使用公共 IP 地址登录 Ubuntu 实例，对于不同的用户，这个地址是不同的。

```
sh -i "docker.pem" ubuntu@52.90.43.0
```

启动 Docker 引擎并验证其状态。

```
sudo service docker start
sudo service docker status
```

Docker 引擎应被列为“正在运行”，如图 4-2 所示。

![A418863_1_En_4_Fig2_HTML.gif](img/A418863_1_En_4_Fig2_HTML.gif)

图 4-2。Starting Docker and Verifying Its Status

## 创建服务

在本节中，我们将使用一个定义文件创建一个 Kubernetes 服务。我们使用了 YAML 格式的定义文件，但是也可以使用 JSON。创建一个名为`mysql-service.yaml`的服务定义文件，并将下面的清单复制到该文件中。在服务的`spec`字段映射中,“选择器”表达式被设置为`app: "mysql-app,"`,它被翻译为服务选择器`app=mysql-app`，这意味着服务将流量路由到标签为`app=mysql-app`的 pod。如果`selector`表达式为空，则选择所有窗格。在端口列表中，公开服务的端口被设置为 3306。并且该服务有一个标签`app: "mysql-app"`。`kind field`映射必须有值“服务”

```
apiVersion: v1
kind: Service
metadata:
  name: "mysql"
  labels:
    app: "mysql-app"
spec:
  ports:
    # the port that this service should serve on
    - port: 3306
  # label keys and values that must match in order to receive traffic for this service
  selector:
    app: "mysql-app"
```

服务模式在 [`http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_service`](http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_service) 可用。将 YAML 定义文件中的`selector`字段设置为`app: "mysql-app"`意味着所有具有 YAML 定义文件标签设置`app: "mysql-app"`的 pod 都由该服务管理。使用定义文件和`kubectl create`命令创建服务。

```
kubectl create -f mysql-service.yaml
```

创建了`mysql`服务，输出是“服务/mysql ”,如图 4-3 所示。

![A418863_1_En_4_Fig3_HTML.gif](img/A418863_1_En_4_Fig3_HTML.gif)

图 4-3。Creating a Service for MySQL Database

使用以下命令列出服务。

```
kubectl get services
```

`mysql`服务列表如图 4-4 所示。

![A418863_1_En_4_Fig4_HTML.gif](img/A418863_1_En_4_Fig4_HTML.gif)

图 4-4。Listing the mysql Service

## 创建复制控制器

在本节中，我们将创建一个复制控制器，该控制器由上一节中创建的服务管理。创建一个名为`mysql-rc.yaml`的复制控制器定义文件，并将下面/下一个清单复制到该文件中。`kind`字段映射必须具有值“ReplicationController”复制控制器在`metadata`字段映射中有一个标签`app: "mysql-app"`。如果标签为空，则默认为复制控制器管理的单元的标签。`"spec"`字段映射定义了复制控制器，并包括用于要创建的副本数量的`"replicas"`字段映射。在下面/下一个清单中,`replicas`被设置为 1。默认的副本数量也是 1。`spec`包括一个名为`app: "mysql-app,"`的`selector field`映射，它选择所有标签为`app: "mysql-app"`的 pod，供复制控制器管理并计入“副本”设置。除了选择器之外，Pod 还可以有其他标签，但是必须包括要由复制控制器管理的复制控制器的选择器表达式。类似地，复制控制器可以管理不以复制控制器定义文件启动的 pod。

YAML 定义文件中的标签和选择器表达式设置并不这样使用，而是通过用“=”替换“:”来转换为标签/选择器。比如服务/复制控制器选择器设置`app:“MySQL-app”`变成选择器`app = mysql-app`选择器和标签设置`app:“MySQL-app”`变成标签`app = mysql-app`。

如果未指定`selector`，模板上的标签将用于匹配 pod，并计入“副本”设置。`"template"`字段映射定义了由复制控制器管理的 Pod。在`template`字段中的`spec`字段映射指定了 Pod 的行为。在`"spec"`字段中的`"containers"`字段映射定义了要创建的容器的集合/列表，包括映像、环境变量(如果有的话)以及用于每个容器的端口。

我们需要为 MySQL 数据库复制控制器使用一个环境变量。Docker 映像“mysql”需要(强制)环境变量`MYSQL_ROOT_PASSWORD`来运行 MySQL 数据库的 Docker 容器。变量`MYSQL_ROOT_PASSWORD`为`root`用户设置密码。环境变量通过`containers`字段列表中的`"env"`映射来设置。一个`env`映射由一个`name`映射和一个`value`映射组成。环境变量`MYSQL_ROOT_PASSWORD`的设置如下所示。`"ports"`字段集合包括端口 3306 的`containerPort`映射。YAML 文件中的缩进和连字符必须格式良好，下面的列表应被复制并在 YAML Lint ( [`http://www.yamllint.com/`](http://www.yamllint.com/) )中进行语法验证。YAML lint 只验证语法，不验证 pod 定义字段是否符合 Pod 的模式。Pod 模式在 [`http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_podspec`](http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_podspec) 可用。

```
---
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    app: "mysql-app"
spec:
  replicas: 1
  selector:
    app: "mysql-app"
  template:
    metadata:
      labels:
        app: "mysql-app"
    spec:
      containers:
      -
        env:
          -
            name: "MYSQL_ROOT_PASSWORD"
            value: "mysql"
        image: "mysql"
        name: "mysql"
        ports:
          -
            containerPort: 3306
```

可以在 `vi` 编辑器中创建 `mysql-rc.yaml` 定义文件，并用 `:wq` 命令保存，如图 4-5 所示。

![A418863_1_En_4_Fig5_HTML.gif](img/A418863_1_En_4_Fig5_HTML.gif)

图 4-5。Definition File for Replication Controller

用 `kubectl create` 命令从服务定义文件创建一个复制控制器。

```
kubectl create -f mysql-rc.yaml
```

如图 4-6 中的输出所示，`mysql` 复制控制器被创建。

![A418863_1_En_4_Fig6_HTML.gif](img/A418863_1_En_4_Fig6_HTML.gif)

图 4-6。Creating a Replication Controller for MySQL Database

使用以下命令列出复制。

```
kubectl get rc
```

`mysql` 复制控制器包括容器名、映像名、选择器表达式 (`app=mysql-app`) 和副本数量，如图 4-7 所示。

![A418863_1_En_4_Fig7_HTML.gif](img/A418863_1_En_4_Fig7_HTML.gif)

图 4-7。Listing the MySQL Replication Controller

要描述 `mysql` 复制控制器，运行以下命令。

```
kubectl describe rc mysql
```

复制控制器名称、命名空间、映像、选择器、标签、副本、pod 状态和事件会被列出，如图 4-8 所示。

![A418863_1_En_4_Fig8_HTML.gif](img/A418863_1_En_4_Fig8_HTML.gif)

图 4-8。Describing the MySQL Replication Controller

## 列出 POD

可以使用以下命令列出创建的 pod。

```
kubectl get pods
```

如图 4-9 所示，复制控制器创建的 2 个副本被列出。最初，pod 可能不会被列为就绪 1/1。几秒钟后运行前面的命令，如果需要可以多次运行，以列出所有准备就绪的单元。

![A418863_1_En_4_Fig9_HTML.gif](img/A418863_1_En_4_Fig9_HTML.gif)

图 4-9。Listing the Pod/s for MySQL Database

## 列出日志

使用以下命令列出一个 pod 的 Pod 日志:例如, `mysql-wuo7x` pod。

```
kubectl logs mysql-wuo7x
```

Pod 日志列表如图 4-10 所示。

![A418863_1_En_4_Fig10_HTML.gif](img/A418863_1_En_4_Fig10_HTML.gif)

图 4-10。Listing the Logs generated by the Pod for MySQL Database

如图 4-11 所示，MySQL 服务器被列为已启动并“准备连接”。

![A418863_1_En_4_Fig11_HTML.gif](img/A418863_1_En_4_Fig11_HTML.gif)

图 4-11。Listing mysqld as Ready for Connections

## 描述服务

要描述 `mysql` 服务，请运行以下命令。

```
kubectl describe svc mysql
```

服务名称、命名空间、标签、选择器、类型、Ip、端口和端点都会列出。因为副本数量设置为 1，所以仅列出一个端点，如图 4-12 所示。

![A418863_1_En_4_Fig12_HTML.gif](img/A418863_1_En_4_Fig12_HTML.gif)

图 4-12。Describing the MySQL Service

## 启动交互式 Shell

Bash 是随 Linux 和 GNU 操作系统(OS)发布的 Bourne shell 的免费版本。对于在 `Dockerfile` 中的 `FROM` 指令中指定的以 Linux OS 映像作为基础映像的 Docker 映像，可以使用 Bash shell 访问 Docker 容器中运行的软件。`"mysql"` Docker 映像基于 `"debian"` 映像，因此支持通过 bash 交互式 shell 访问 Docker 容器中运行的软件。

接下来，我们将启动一个交互式 shell 来启动 MySQL CLI。但是首先我们需要获得一个运行 MySQL 的容器的容器 id。运行以下命令列出 Docker 容器。

```
sudo docker ps
```

图 4-13 中列出了 `mysql` 映像的 Docker 容器。

![A418863_1_En_4_Fig13_HTML.gif](img/A418863_1_En_4_Fig13_HTML.gif)

图 4-13。Listing the Docker Containers

使用前面命令输出中的 Docker 容器 id，启动一个交互式 shell。

```
sudo docker exec -it 526f5d5f6c2e bash
```

交互式 shell 或 tty 启动，如图 4-14 所示。

![A418863_1_En_4_Fig14_HTML.gif](img/A418863_1_En_4_Fig14_HTML.gif)

图 4-14。Starting the Interactive Terminal

## 启动 MySQL CLI

在交互式 shell 中运行以下命令，以 root 用户身份启动 MySQL CLI。

```
mysql –u root –p
```

当提示输入密码时:将密码设置为环境变量 `MYSQL_ROOT_PASSWORD` 的值，在 `mysql-rc.yaml` 定义文件中设置为“mysql”。MySQL CLI 启动，如图 4-15 所示。

![A418863_1_En_4_Fig15_HTML.gif](img/A418863_1_En_4_Fig15_HTML.gif)

图 4-15。Starting the MySQL CLI Shell

使用以下命令列出数据库。

```
show databases;
```

图 4-16 中显示的默认数据库包括 `"mysql"` 数据库，我们将用它来创建一个数据库表。其他数据库是系统数据库，不应用于用户表。

![A418863_1_En_4_Fig16_HTML.gif](img/A418863_1_En_4_Fig16_HTML.gif)

图 4-16。Listing the Databases

使用以下命令将数据库“mysql”设置为当前数据库。

```
use mysql
```

如图 4-17 中的“数据库已更改”输出所示，数据库被设置为 `mysql`。

![A418863_1_En_4_Fig17_HTML.gif](img/A418863_1_En_4_Fig17_HTML.gif)

图 4-17。Setting the Database

## 创建数据库表

接下来，用下面的 SQL 语句创建一个名为 `Catalog` 的数据库表。

```
CREATE TABLE Catalog(CatalogId INTEGER PRIMARY KEY,Journal VARCHAR(25),Publisher VARCHAR(25),Edition VARCHAR(25),Title VARCHAR(45),Author VARCHAR(25));
```

使用下面的 SQL 语句向 `Catalog` 表添加一行数据。

```
INSERT INTO Catalog VALUES('1','Oracle Magazine','Oracle Publishing','November December 2013','Engineering as a Service','David A. Kelly');
```

创建`Catalog`表并添加一行数据，如图 4-18 所示。

![A418863_1_En_4_Fig18_HTML.gif](img/A418863_1_En_4_Fig18_HTML.gif)

图 4-18。

Creating a MySQL Database Table

随后运行以下 SQL 语句来查询数据库表`Catalog`。

```
SELECT * FROM Catalog;
```

添加的单行数据被列出，如图 4-19 所示。

![A418863_1_En_4_Fig19_HTML.gif](img/A418863_1_En_4_Fig19_HTML.gif)

图 4-19。

Querying the Database Table

## 退出 MySQL CLI 和交互式 Shell

使用“quit”命令退出 MySQL CLI。

```
quit
```

使用“退出”命令退出交互终端。

```
exit
```

前面命令的输出如图 4-20 所示。

![A418863_1_En_4_Fig20_HTML.gif](img/A418863_1_En_4_Fig20_HTML.gif)

图 4-20。

Exiting the MySQL CLI Shell and Docker Container Interactive Shell

## 缩放副本

Kubernetes 的主要优势之一是能够扩展集群中 MySQL 实例的数量。运行下面的`kubectl scale`命令将副本从 1 扩展到 4。

```
kubectl scale rc mysql --replicas=4
```

随后运行以下命令来列出窗格。

```
kubectl get pods
```

MySQL 数据库的 Pods 数量增加到 4 个，如图 4-21 所示。一些吊舱可能被列为就绪- > 0/1，这意味着吊舱尚未就绪。当 READY 变为 1/1 时，可以访问 Pod。0/1 值意味着箱中的 1 个 Docker 容器中的 0 个准备好了，类似地，1/1 值意味着 1 个容器中的 1 个准备好了。如果 Pod 中的所有 n 个容器都在运行，则就绪列值的一般语法是 n/n 形式。Pod 的状态必须是“正在运行”才能被视为可用。

![A418863_1_En_4_Fig21_HTML.gif](img/A418863_1_En_4_Fig21_HTML.gif)

图 4-21。

Scaling the Pod Replicas to Four

要描述`mysql`服务，运行以下命令。

```
kubectl describe svc mysql
```

服务描述与之前相同，只是端点的数量增加到了 4 个，如图 4-22 所示。

![A418863_1_En_4_Fig22_HTML.gif](img/A418863_1_En_4_Fig22_HTML.gif)

图 4-22。

Describing the MySQL Service After Scaling the Pod Replicas

命令“scale”还允许我们为所需的缩放操作指定一个或多个前提条件。支持以下(表 4-1 )前提条件。

表 4-1。

Preconditions for the ‘kubernetes scale’ command

| 前提 | 描述 |
| --- | --- |
| -当前副本 | 要执行的缩放的当前副本数。 |
| -资源-版本 | 与要执行的缩放匹配的资源版本。 |

## 删除复制控制器

要删除复制控制器`mysql`，请运行以下命令。

```
kubectl delete rc mysql
```

复制控制器被删除，如图 4-23 所示。每当用于创建或删除工件(Pod、服务或复制控制器)的`kubectl`命令输出具有工件类型/工件名称的形式时，这意味着该命令已经成功创建/删除了 Pod/服务/复制控制器。

![A418863_1_En_4_Fig23_HTML.gif](img/A418863_1_En_4_Fig23_HTML.gif)

图 4-23。

Deleting the Replication Controller

随后运行以下命令来获取复制控制器。`mysql` rc 未列出，如图 4-24 所示。

![A418863_1_En_4_Fig24_HTML.gif](img/A418863_1_En_4_Fig24_HTML.gif)

图 4-24。

Describing the Service after Deleting the Replication Controllers

```
kubectl get rc
```

用下面的命令再次描述服务`mysql`。

```
kubectl describe svc mysql
```

没有如图 4-24 所示的“端点”被列出，因为当管理它们的复制控制器被删除时，所有的 pod 也被删除。

## 摘要

在本章中，我们讨论了使用 Kubernetes 集群管理器编排 MySQL 数据库集群。我们创建了一个 Kubernetes 服务来代表一个基于 MySQL 的 Pod。“MySQL”Docker 映像用于创建一个 Pod。我们使用复制控制器为 MySQL base Pods 创建副本。最初，副本的数量设置为 1。我们使用一个运行 MySQL 实例的 Docker 容器来启动 MySQL CLI 并创建一个数据库表。随后，我们使用复制控制器将副本数量扩展到 4 个。缩放后，副本的数量以及 MySQL 实例的数量变为 4。复制控制器在复制失败或复制被用户关闭时维持复制级别。本章还演示了环境变量的使用。运行 Docker 映像“mysql”的容器需要使用`MYSQL_ROOT_PASSWORD`环境变量，我们在复制控制器的 Pod 规范中设置了`MYSQL_ROOT_PASSWORD`环境变量。在下一章，我们将讨论使用另一个开源数据库，PostgreSQL 数据库。