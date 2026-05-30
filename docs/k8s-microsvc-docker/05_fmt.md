# 五、使用 PostgreSQL 数据库

PostgreSQL 是一个开源的对象关系数据库。PostgreSQL 在数据量和并发用户数量方面都是可伸缩的。PostgreSQL 在多个 Apache Hadoop 生态系统项目(如 Apache Sqoop)中受支持，并可用于 Apache Hive Metastore。PostgreSQL 9.5 提供了几个新特性，比如支持`UPSERT`、`BRIN`索引、更快的排序，以及用于获取大型表的统计样本的`TABLESAMPLE`子句。在本章中，我们将讨论使用 Kubernetes 集群管理器创建 PostgreSQL 9.5 集群。我们将讨论创建和扩展 PostgreSQL 集群的命令式方法和声明式方法。本章包括以下几节。

*   设置环境

*   以声明方式创建 PostgreSQL 集群

*   强制创建 PostgreSQL 集群

## 设置环境

我们在本章中使用了与其他章节相同类型的 Amazon EC2 实例，一个基于 Ubuntu Server 14.04 LTS (HVM)，SSD 卷类型- ami-d05e75b8 AMI 的实例。本章需要以下软件。

*   Docker 引擎(最新版本)

*   库服务器群集管理器 1.01 版

*   Kubernetes(1.01 版)

*   Docker 映像“postgres”(最新版本)

安装所需软件、启动 Docker 引擎和 Kubernetes 集群管理器的过程将在第一章中讨论。要安装软件，首先我们需要登录 Amazon EC2 实例。获取 Amazon EC2 实例的公共 IP 地址，如图 5-1 所示。

![A418863_1_En_5_Fig1_HTML.gif](img/A418863_1_En_5_Fig1_HTML.gif)

图 5-1。

Obtaining the Public IP Address

使用公共 IP 地址 SSH 登录到 Ubuntu 实例。

```
ssh -i "docker.pem" ubuntu@52.91.60.182
```

启动 Docker 引擎并验证其状态。

```
sudo service docker start
sudo service docker status
```

如图 5-2 所示，Docker 应显示为“正在运行”。

![A418863_1_En_5_Fig2_HTML.gif](img/A418863_1_En_5_Fig2_HTML.gif)

图 5-2。

Starting Docker

使用以下命令列出服务。

```
kubectl get services
```

kubernetes 服务应该被列出，如图 5-3 所示。

![A418863_1_En_5_Fig3_HTML.gif](img/A418863_1_En_5_Fig3_HTML.gif)

图 5-3。

Listing the Kubernetes Services

## 以声明方式创建 PostgreSQL 集群

在下面的小节中，我们将以声明的方式创建和管理 PostgreSQL 集群，这意味着我们将使用定义文件。定义文件可以基于 YAML 格式或 JSON 格式。我们将使用 YAML 格式。建议首先创建服务，以便随后创建的任何 pod 都有一个服务来代表它们。如果首先创建 RC(复制控制器),则在创建服务之前，pod 不可用。

### 创建服务

创建一个服务定义文件`postgres-service.yaml`，并将下面的清单复制到该文件中。服务的`"spec"`字段映射指定了服务的行为。服务公开的端口在`"ports"`字段映射中定义。只有端口 5432 是公开的，因为 PostgreSQL 在端口 5432 上运行。`selector`表达式被设置为`app: "postgres"`。所有带有标签`app=postgres`的 pod 都由该服务管理。

```
apiVersion: v1
kind: Service
metadata:
  name: "postgres"
  labels:
    app: "postgres"
spec:
  ports:
    - port: 5432
  selector:
    app: "postgres"
```

可以使用 vi 编辑器创建`postgres-service.yaml`文件，并使用:wq 命令保存，如图 5-4 所示。

![A418863_1_En_5_Fig4_HTML.gif](img/A418863_1_En_5_Fig4_HTML.gif)

图 5-4。

Service Definition File postgres-service.yaml

使用带有`postgres-service.yaml`定义文件的`kubectl create`命令创建服务。

```
kubectl create -f postgres-service.yaml
```

随后列出服务。

```
kubectl get services
```

也列出 POD。

```
kubectl get pods
```

第一个命令的输出`services/postgres`表示服务已经创建。第二个命令列出了在端口 5432 运行的`postgres`服务，如图 5-5 所示。还列出了服务的 IP 地址。单独创建一个服务并不会单独创建一个 Pod，只会列出 Kubernetes 的 Pod。一个服务只管理或提供一个 pod 接口，该 pod 的标签与服务中的`selector`表达式相匹配。

![A418863_1_En_5_Fig5_HTML.gif](img/A418863_1_En_5_Fig5_HTML.gif)

图 5-5。

Creating a Service and listing the Service

用下面的命令描述服务`postgres`。

```
kubectl describe svc postgres
```

服务名、名称空间、标签、选择器、类型、IP 地址、公开的端口和端点都会列出。因为没有 Pods 最初与服务相关联，所以没有列出端点，如图 5-6 所示。

![A418863_1_En_5_Fig6_HTML.gif](img/A418863_1_En_5_Fig6_HTML.gif)

图 5-6。

Describing the postgres Service

### 创建复制控制器

在本节中，我们将为复制控制器创建一个定义文件。创建一个名为`postgres-rc.yaml`的定义文件。定义文件具有表 5-1 中讨论的字段。

表 5-1。

Replication Controller Definition File postgres-rc.yaml

| 字段 | 值 | 描述 |
| --- | --- | --- |
| `apiVersion` | `v1` | API 版本。 |
| `kind` | `ReplicationController` | 将文件定义为复制控制器。 |
| `metadata` | | 复制控制器的元数据。 |
| `metadata->name` | | 复制控制器的名称。必须指定名称或 `generateName` 字段。`generateName` 字段是在自动生成的名称中使用的前缀。 |
| `spec` | | 复制控制器的规格。 |
| `spec->replicas` | `2` | 要创建的 Pod 副本的数量。 |
| `template` | | 为复制控制器管理的 Pod 指定模板。 |
| `template->metadata` | | Pod 的元数据，包括标签。标签用于选择由复制控制器管理的 Pod，并且如果服务要表示 Pod，则必须管理服务定义文件中的选择器表达式。 |
| `template->spec` | | Pod 规格或配置。 |
| `template->spec->containers` | | POD 里的容器。可以指定多个容器，但本章只指定了 PostgreSQL 的容器。 |
| `template->spec->containers->image` | | 要在容器中运行的 Docker 映像。对于 PostgreSQL，映像是“postgres”。 |
| `template->spec->containers->name` | | 指定容器名称。 |

可选地，可以指定复制控制器的`selector`字段映射。`selector`中的键:值映射必须与`template->metadata`字段映射中的标签相匹配，以便复制控制器管理模板中的 Pod。如果没有指定，`selector`字段映射默认为`template->metadata->labels`字段映射。在下面的列表中，`selector`是斜体，不包括在使用的定义文件中。Pod 的`template->metadata->labels`字段映射指定了一个表达式`app: "postgres"`， which translates to Pod label `app=postgres`。对于管理 Pod 的服务来说，`labels`字段表达式必须与服务定义文件中的`"selector"`字段表达式相同，这在上一节中已经讨论过。

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: "postgres"
spec:
  replicas: 2
  selector:
    - app: "postgres"
  template:
    metadata:
      labels:
        app: "postgres"
    spec:
      containers:
      - image: "postgres"
        name: "postgres"
```

将前面的清单复制到`postgres-rc.yaml`文件中。可以在`vi`编辑器中打开`postgres-rc.yaml`文件，并用`:wq`保存，如图 5-7 所示。

![A418863_1_En_5_Fig7_HTML.gif](img/A418863_1_En_5_Fig7_HTML.gif)

图 5-7。Replication Controller Definition File

使用定义文件`postgres-rc.yaml`创建一个复制控制器。

```
kubectl create -f postgres-rc.yaml
```

随后列出复制控制器。

```
kubectl get rc
```

如图 5-8 所示的第一个命令的输出`replicationcontrollers/postgres`表示复制控制器`postgres`已经创建。第二个命令列出了`postgres`复制控制器。如前所述，复制控制器选择器列设置为与 Pod 标签相同的值，`app=postgres`。

![A418863_1_En_5_Fig8_HTML.gif](img/A418863_1_En_5_Fig8_HTML.gif)

图 5-8。Creating and listing the Replication Controller for PostgreSQL Database

用下面的命令描述复制控制器`postgres`。

```
kubectl describe rc postgres
```

复制控制器的名称、命名空间、与`rc`相关联的映像、选择器(如果有)、标签、副本数量、pod 状态和事件会被列出，如图 5-9 所示。

![A418863_1_En_5_Fig9_HTML.gif](img/A418863_1_En_5_Fig9_HTML.gif)

图 5-9。Describing the Replication Controller for PostgreSQL Database

### 拿到 POD

要获取并列出窗格，请运行以下命令。

```
kubectl get pods
```

由复制控制器创建的两个 pod 被列出，如图 5-10 所示。pod 应处于运行状态，并且就绪列值为 1/1。

![A418863_1_En_5_Fig10_HTML.gif](img/A418863_1_En_5_Fig10_HTML.gif)

图 5-10。Listing the Pods for PostgreSQL Database

### 启动交互式命令外壳

为了能够创建 PostgreSQL 表，我们需要启动一个交互式 bash shell 来访问 Docker 容器中运行的 PostgreSQL 服务器，并为 PostgreSQL 启动`psql` SQL shell。但是，首先我们需要找到运行 PostgreSQL 数据库的 Docker 容器的容器 id。运行以下命令列出 Docker 容器。

```
sudo docker ps
```

其中两个 Docker 容器基于“postgres”映像，如图 5-11 所示。从容器 id 列中复制第一个 Docker 容器的容器 ID。

![A418863_1_En_5_Fig11_HTML.gif](img/A418863_1_En_5_Fig11_HTML.gif)

图 5-11。Listing the Docker Containers

使用容器 id 启动交互式 shell。

```
sudo docker exec -it a786960b2cb6 bash
```

交互外壳启动，如图 5-12 所示。

![A418863_1_En_5_Fig12_HTML.gif](img/A418863_1_En_5_Fig12_HTML.gif)

图 5-12。Starting an Interactive Shell

### 启动 PostgreSQL SQL 终端

接下来，为 PostgreSQL 启动`psql` SQL shell。将用户设置为`postgres`。

```
su –l postgres
```

使用以下命令启动`psql`命令行 shell。

```
psql postgres
```

`psql`应如图 5-13 所示启动。

![A418863_1_En_5_Fig13_HTML.gif](img/A418863_1_En_5_Fig13_HTML.gif)

图 5-13。Starting the psql CLI Shell

关于`psql`命令的一般命令语法，请参考 [`http://www.postgresql.org/docs/9.5/static/app-psql.html`](http://www.postgresql.org/docs/9.5/static/app-psql.html)。

### 创建数据库表

在`psql` shell 中运行以下 sql 语句，创建一个名为`wlslog`的数据库表，并向该表添加数据。

```
CREATE TABLE wlslog(time_stamp VARCHAR(255) PRIMARY KEY,category VARCHAR(255),type VARCHAR(255),servername VARCHAR(255),code VARCHAR(255),msg VARCHAR(255));
INSERT INTO wlslog(time_stamp,category,type,servername,code,msg) VALUES('Apr-8-2014-7:06:16-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to STANDBY');
INSERT INTO wlslog(time_stamp,category,type,servername,code,msg) VALUES('Apr-8-2014-7:06:17-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to STARTING');
INSERT INTO wlslog(time_stamp,category,type,servername,code,msg) VALUES('Apr-8-2014-7:06:18-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000360','Server started in RUNNING mode');
```

创建数据库表`wlslog`并添加一行数据，如图 5-14 所示。

![A418863_1_En_5_Fig14_HTML.gif](img/A418863_1_En_5_Fig14_HTML.gif)

图 5-14。Creating a Database Table

运行以下 SQL 语句来查询数据库表`wlslog`。

```
SELECT * FROM wlslog;
```

添加的 3 行数据被列出，如图 5-15 所示。

![A418863_1_En_5_Fig15_HTML.gif](img/A418863_1_En_5_Fig15_HTML.gif)

图 5-15。Querying the Database Table

### 退出交互式命令外壳

要退出`psql` shell，请运行以下命令。

```
\q
```

要退出交互式终端，请运行以下命令。

```
exit
```

`psql`外壳和交互外壳退出，如图 5-16 所示。

![A418863_1_En_5_Fig16_HTML.gif](img/A418863_1_En_5_Fig16_HTML.gif)

图 5-16。Exiting the psql Shell and Docker Container Interactive Shell

### 扩展 PostgreSQL 集群

Kubernetes 集群管理器的主要优点之一是能够根据需要扩展集群。最初，我们创建了两个副本。例如，要将 PostgreSQL 实例的数量增加到 4 个，请运行以下命令。

```
kubectl scale rc postgres --replicas=4
```

前一个命令的“scaled”输出表明集群已经被缩放，如图 5-17 所示。

![A418863_1_En_5_Fig17_HTML.gif](img/A418863_1_En_5_Fig17_HTML.gif)

图 5-17。

Scaling the number of Pod Replicas to 4

随后使用以下命令列出 pod。

```
kubectl get pods
```

如图 5-18 所示，列出 4 个吊舱。最初，一些容器可能被列为未“运行”和/或未处于就绪(1/1)状态。

![A418863_1_En_5_Fig18_HTML.gif](img/A418863_1_En_5_Fig18_HTML.gif)

图 5-18。

Listing the Pods after Scaling

几秒钟后再次运行前面的命令。

```
kubectl get pods
```

如图 5-19 所示，添加到集群中的新单元也被列为“正在运行”并处于就绪状态 1/1。

![A418863_1_En_5_Fig19_HTML.gif](img/A418863_1_En_5_Fig19_HTML.gif)

图 5-19。

Listing all the Pods as running and ready

再次描述一下`postgres`服务。

```
kubectl describe svc postgres
```

最初，当服务最初启动时，没有端点被列为与服务相关联。4 个 pod 运行时，列出 4 个端点，如图 5-20 所示。

![A418863_1_En_5_Fig20_HTML.gif](img/A418863_1_En_5_Fig20_HTML.gif)

图 5-20。

Describing the postgres Service

### 列出日志

要列出 Pod 的日志数据，例如`postgres-v0k42` Pod，请运行以下命令。

```
kubectl logs postgres-v0k42
```

图 5-21 中的输出列出了 PostgreSQL 启动。

![A418863_1_En_5_Fig21_HTML.gif](img/A418863_1_En_5_Fig21_HTML.gif)

图 5-21。

Listing the Logs for a Pod running PostgreSQL Database

当 PostgreSQL 数据库完全启动时,“数据库系统已准备好接受连接”的消息会输出，如图 5-22 所示。

![A418863_1_En_5_Fig22_HTML.gif](img/A418863_1_En_5_Fig22_HTML.gif)

图 5-22。

PostgreSQL Database listed as Started and subsequently Shutdown in the Logs

### 删除复制控制器

要删除复制控制器`postgres`并因此删除由复制控制器管理的所有 pod，请运行以下命令。

```
kubectl delete rc postgres
```

`postgres`复制控制器被删除，如图 5-23 中的`replicationcontrollers/postgres`输出所示。随后，运行以下命令列出复制控制器。

![A418863_1_En_5_Fig23_HTML.gif](img/A418863_1_En_5_Fig23_HTML.gif)

图 5-23。

Deleting a Replication Controller

```
kubectl get rc
```

`postgres`复制控制器未列出，如图 5-23 所示。删除复制控制器不会删除管理复制控制器的服务。要演示，请列出服务。

```
kubectl get services
```

`postgres`服务仍在列表中，如图 5-23 所示。

### 停止服务

要停止服务`postgres`,请运行以下命令。

```
kubectl stop service postgres
```

随后再次运行以下命令。

```
kubectl get services
```

`postgres`服务未列出，如图 5-24 所示。

![A418863_1_En_5_Fig24_HTML.gif](img/A418863_1_En_5_Fig24_HTML.gif)

图 5-24。

Stopping the postgres Service

## 强制创建 PostgreSQL 集群

对定义文件使用声明性方法可以更好地控制服务和复制控制器。但是复制控制器和服务也可以在命令行上用`kubectl`命令创建。在下面的小节中，我们将创建一个复制控制器和一个服务。

### 创建复制控制器

要为映像“postgres”创建名为`postgres`的复制控制器，副本数量为 2，Post as 为 5432，请运行以下命令。

```
kubectl run postgres --image=postgres --replicas=2 --port=5432
```

带有映像`postgres`和`selector`表情`run=postgres`的 Pod 的 2 个副本的`postgres`复制控制器被创建，如图 5-25 所示。

![A418863_1_En_5_Fig25_HTML.gif](img/A418863_1_En_5_Fig25_HTML.gif)

图 5-25。

Creating a Replication Controller Imperatively

使用以下命令列出复制控制器。

```
kubectl get rc
```

`postgres`复制控制器列表如图 5-26 所示。

![A418863_1_En_5_Fig26_HTML.gif](img/A418863_1_En_5_Fig26_HTML.gif)

图 5-26。

Listing the Replication Controllers

### 拿到 POD

要列出由复制控制器管理的 pod，请运行以下命令。

```
kubectl get pods
```

如图 5-27 所示，两个吊舱被列出。最初，一些 pod 可能被列为未就绪，如 0/1 就绪列值所示。再次运行前面的命令，列出就绪列值为 1/1 的窗格。

![A418863_1_En_5_Fig27_HTML.gif](img/A418863_1_En_5_Fig27_HTML.gif)

图 5-27。

Listing the Pods

### 创建服务

要创建服务，我们需要运行`kubectl expose`命令。最初只有`kubernetes`服务在运行。要进行演示，请运行以下命令。

```
kubectl get services
```

如图 5-28 所示，只列出了`kubernetes`服务。

![A418863_1_En_5_Fig28_HTML.gif](img/A418863_1_En_5_Fig28_HTML.gif)

图 5-28。

Listing the “kubernetes” Service

要为复制控制器`"postgres"`创建服务，请运行以下命令，其中`–port`参数指定服务公开的端口。服务类型设置为`LoadBalancer`。

```
kubectl expose rc postgres --port=5432 --type=LoadBalancer
```

随后列出服务。

```
kubectl get services
```

postgres 服务被列出，如图 5-29 所示。

![A418863_1_En_5_Fig29_HTML.gif](img/A418863_1_En_5_Fig29_HTML.gif)

图 5-29。

Creating a Service exposed at Port 5432

### 创建数据库表

创建数据库表的过程与前面针对声明性部分所讨论的过程相同，在本部分中只简单讨论一下。用下面的命令列出 Docker 容器。

```
sudo docker ps
```

如图 5-30 所示，其中两个 Docker 容器的映像列为`postgres`。从容器 id 列中复制这些列之一的容器 ID。

![A418863_1_En_5_Fig30_HTML.gif](img/A418863_1_En_5_Fig30_HTML.gif)

图 5-30。

Listing the Docker Containers

使用以下命令启动交互式 shell。

```
sudo docker exec -it af0ac629b0e7d bash
```

交互终端启动，如图 5-31 所示。

![A418863_1_En_5_Fig31_HTML.gif](img/A418863_1_En_5_Fig31_HTML.gif)

图 5-31。

Starting the TTY

将用户设置为`postgres`。

```
su –l postgres
```

启动`psql`命令行外壳。

```
psql postgres
```

`psql`壳体如图 5-32 所示。

![A418863_1_En_5_Fig32_HTML.gif](img/A418863_1_En_5_Fig32_HTML.gif)

图 5-32。Starting the psql Shell

运行以下 SQL 语句创建一个名为`wlslog`的数据库表，并向该表添加数据。

```sql
CREATE TABLE wlslog(time_stamp VARCHAR(255) PRIMARY KEY,category VARCHAR(255),type VARCHAR(255),servername VARCHAR(255),code VARCHAR(255),msg VARCHAR(255));

INSERT INTO wlslog(time_stamp,category,type,servername,code,msg) VALUES('Apr-8-2014-7:06:16-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to STANDBY');
INSERT INTO wlslog(time_stamp,category,type,servername,code,msg) VALUES('Apr-8-2014-7:06:17-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to STARTING');
INSERT INTO wlslog(time_stamp,category,type,servername,code,msg) VALUES('Apr-8-2014-7:06:18-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000360','Server started in RUNNING mode');
```

数据库表`wlslog`被创建，如图 5-33 所示。

![A418863_1_En_5_Fig33_HTML.gif](img/A418863_1_En_5_Fig33_HTML.gif)

图 5-33。Creating a Database Table

运行以下 SQL 语句来查询`wlslog`表。

```sql
SELECT * FROM wlslog;
```

添加的三行数据被列出，如图 5-34 所示。

![A418863_1_En_5_Fig34_HTML.gif](img/A418863_1_En_5_Fig34_HTML.gif)

图 5-34。Querying the wlslog Database Table

要退出运行 PostgreSQL 的 Docker 容器的`psql` shell 和交互式 shell，请运行以下命令。

```bash
\q

exit
```

psql shell 和 tty 退出，如图 5-35 所示。

![A418863_1_En_5_Fig35_HTML.gif](img/A418863_1_En_5_Fig35_HTML.gif)

图 5-35。Exiting the Shells

### 扩展 PostgreSQL 集群

最初创建集群时，我们将副本数设置为 2。如下列出 pod。

```bash
kubectl get pods
```

仅列出两个吊舱，如图 5-36 所示。

![A418863_1_En_5_Fig36_HTML.gif](img/A418863_1_En_5_Fig36_HTML.gif)

图 5-36。Listing the Pods

使用以下命令将集群扩展到 4 个副本。

```bash
kubectl scale rc postgres --replicas=4
```

如图 5-37 所示的“已缩放”输出表明该集群已被缩放。

![A418863_1_En_5_Fig37_HTML.gif](img/A418863_1_En_5_Fig37_HTML.gif)

图 5-37。Scaling the Pod Replicas to 4

随后列出 POD。

```bash
kubectl get pods
```

如图 5-38 所示，前面的命令可能需要运行多次才能将所有的 pod 列为“运行中”并处于就绪状态 1/1。

![A418863_1_En_5_Fig38_HTML.gif](img/A418863_1_En_5_Fig38_HTML.gif)

图 5-38。Listing the Pods in various states of starting

### 删除复制控制器

要删除复制控制器，请运行以下命令。

```bash
kubectl delete rc postgres
```

删除 rc 后列出 pod。

```bash
kubectl get pods
```

列出服务。

```bash
kubectl get services
```

如图 5-39 所示，`postgres`复制控制器被删除并且没有在后面列出。图 5-39 中也显示了`postgres`服务仍然被列出。

![A418863_1_En_5_Fig39_HTML.gif](img/A418863_1_En_5_Fig39_HTML.gif)

图 5-39。Deleting the Replication Controller

### 停止服务

要停止该服务，请运行以下命令。

```bash
kubectl stop service postgres
```

`postgres`服务停止，如图 5-40 所示。随后运行以下命令。

![A418863_1_En_5_Fig40_HTML.gif](img/A418863_1_En_5_Fig40_HTML.gif)

图 5-40。Stopping the Service

```bash
kubectl get services
```

`postgres`服务也没有列出，如图 5-40 所示。

## 摘要

在本章中，我们使用 Kubernetes 集群管理器来启动和管理 PostgreSQL 服务器集群。我们演示了在命令行上强制创建集群和使用定义文件以声明方式创建集群。我们使用复制控制器扩展集群，并使用 Kubernetes 服务公开集群的服务。在下一章中，我们将讨论创建和管理 Oracle 数据库集群。