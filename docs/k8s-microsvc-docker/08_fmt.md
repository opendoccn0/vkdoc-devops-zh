# 八、使用 Apache Cassandra 数据库

Apache Cassandra 是一个开源的宽列数据存储。Cassandra 是一个可伸缩的、可靠的、容错的、高度可用的 NoSQL 数据库。Cassandra 基于一种灵活的模式数据模型，在该模型中，数据存储在表的行中(也称为列族),主键标识一行。主键可以是单列或多列(复合)行键。关系数据库也在表行中存储数据，但 Cassandra 的不同之处在于表行不必遵循固定的模式。表中的每一行可能有不同的列，或者某些列可能与其他行相同。每行不必包含所有列或任何列数据。在这方面，Cassandra 提供了动态列规范。`keyspace` 是存储在 Cassandra 中的数据的名称空间容器。在本章中，我们将讨论在 Apache Cassandra 中使用 Kubernetes 集群管理器。本章包括以下几节。

*   设置环境

*   以声明方式创建 Cassandra 集群

*   创建 Cassandra 集群势在必行

## 设置环境

本章需要以下软件。

*   Docker 引擎(最新版本)

*   Kubernetes(1.01 版)

*   Apache Cassandra 的 Docker 映像(最新版本)

按照第一章所述，在从 Ubuntu Server 14.04 LTS (HVM)、SSD 卷类型- ami-d05e75b8 AMI 创建的 Amazon EC2 实例上安装软件。使用 Amazon EC2 实例的公共 IP 地址 SSH 登录到 Ubuntu 实例。

```
ssh -i "docker.pem" ubuntu@52.23.160.7
```

启动 Docker 引擎并验证其状态。

```
sudo service docker start
sudo service docker status
```

对接引擎应如图 8-1 所示运行。

![A418863_1_En_8_Fig1_HTML.gif](img/A418863_1_En_8_Fig1_HTML.gif)

图 8-1。Starting Docker

列出服务。

```
kubectl get services
```

应列出“kubernetes”服务，如图 8-2 所示。

![A418863_1_En_8_Fig2_HTML.gif](img/A418863_1_En_8_Fig2_HTML.gif)

图 8-2。Listing the “kubernetes” Service

使用以下命令列出窗格和节点。

```
kubectl get pods
kubectl get nodes
```

最初，唯一运行的 pod 是 Kubernetes pod，如图 8-3 所示。

![A418863_1_En_8_Fig3_HTML.gif](img/A418863_1_En_8_Fig3_HTML.gif)

图 8-3。Listing the Pod and Node for Kubernetes

Cassandra 集群可以通过声明和命令两种方式创建和管理，我们将讨论这两种方式。

## 以声明方式创建 Cassandra 集群

在下面的小节中，我们已经讨论了使用基于 YAML 格式的定义文件创建 Cassandra 集群。首先，创建一个代表 Cassandra 集群的服务。服务是 pod 集群的外部接口，在本章的上下文中称为 Apache Cassandra pods。

### 创建服务

创建一个名为 `cassandra-service.yaml` 的服务定义文件。添加表 8-1 中讨论的字段。

表 8-1。Fields in the Service Definition File

| 字段 | 描述 | 价值 |
| --- | --- | --- |
| `apiVersion` | API 版本。 | `v1` |
| `kind` | 类似于定义文件。 | `Service` |
| `metadata` | 服务的元数据。 |   |
| `metadata->name` | 服务名称。必填字段。 | `cassandra` |
| `metadata->labels` | 服务标签。标签可以是任何键->值对。一个服务标签设置为 `app:cassandra`。 | `app: cassandra` |
| `spec` | 服务规范。 |   |
| `spec->labels` | 规格标签。标签可以是任何键->值对。服务标签设置为 `app:Cassandra`。 | `app: cassandra` |
| `spec->selector` | 服务选择器。用于选择要管理的窗格。标签与选择器表达式相同的窗格由服务选择或管理。选择器表达式可以是任何键:值对。或者，可以使用','指定多个需求或表达式。`app:cassandra` 设置转换为服务选择器 `app = cassandra`。 | `app: cassandra` |
| `spec->ports` | 服务端口。端口字段是必需的。 |   |
| `spec->ports->port` | 一个服务端口，服务通过该端口公开，供外部客户端访问。 | `9042` |
| `spec->type` | 服务类型。 | `LoadBalancer` |

下面列出了 `cassandra-service.yaml`。使用 YAML Lint ( [`http://www.yamllint.com/`](http://www.yamllint.com/) )来验证语法。

```
apiVersion: v1
kind: Service
metadata:
  name: cassandra
  labels:
    app: cassandra
spec:
  labels:
    app: cassandra
  selector:
    app: cassandra
  ports:
    -
      port: 9042
  type: LoadBalancer
```

可以在 `vi` 编辑器中创建 `cassandra-service.yaml` 文件，并使用 `:wq` 命令保存，如图 8-4 所示。

![A418863_1_En_8_Fig4_HTML.gif](img/A418863_1_En_8_Fig4_HTML.gif)

图 8-4。Service Definition File in vi Editor

要创建服务，请运行以下命令。

```
kubectl create -f cassandra-service.yaml
```

随后列出服务。

```
kubectl get services
```

`cassandra` 服务列表如图 8-5 所示。

![A418863_1_En_8_Fig5_HTML.gif](img/A418863_1_En_8_Fig5_HTML.gif)

图 8-5。Creating and listing a Service for Apache Cassandra

用下面的命令描述 `cassandra` 服务。

```
kubectl describe svc cassandra
```

服务名称、名称空间、标签、选择器、类型、IP、端口、节点端口和端点被列出，如图 8-6 所示。最初没有列出服务端点，因为尚未创建 Pod。

![A418863_1_En_8_Fig6_HTML.gif](img/A418863_1_En_8_Fig6_HTML.gif)

图 8-6。Describing the Service for Apache Cassandra

### 创建复制控制器

接下来，我们将为 Cassandra 创建一个复制控制器。复制控制器定义容器的配置和它们在 Pod 中各自的 Docker 映像。创建一个定义文件 `cassandra-rc.yaml` 并添加以下(表 8-2 )字段。

表 8-2。Fields in the Replication Controller Definition File

| 字段 | 描述 | 价值 |
| --- | --- | --- |
| `apiVersion` | API 版本。 | `v1` |
| `kind` | 定义文件的种类。 | `ReplicationController` |
| `metadata` | 复制控制器元数据。 |   |
| `metadata->labels` | 复制控制器标签。`key:value pair app:cassandra` 被设置为复制控制器上的一个标签。 | `app: cassandra` |
| `spec` | 复制控制器规范。 |   |
| `spec->replicas` | 副本的数量。 | `1` |

# Kubernetes 复制控制器配置与操作

## 规格字段说明

| 规格->选择器 | 复制控制器的选择器表达式。必须与规格->模板->元数据->标签字段中的标签之一相同。必填字段，但不需要明确设置，默认为规格->模板->元数据->标签字段中的标签。如果在选择器中设置了多个要求，Pod 模板标签中的多个标签必须匹配。例如，如果`selector`是`app=cassandra,name=cassandra`，则 Pod 模板标签`spec->template->metadata->标签`必须包括这两个标签。 |   |
| --- | --- | --- |
| 规格->模板 | Pod 模板。必填字段。 |   |
| 规格->模板->元数据 | 模板元数据。 |   |
| 规格->模板->元数据->标签 | 模板标签。关键:值对`app:cassandra`设置为 Pod 上的标签。必须在模板上设置标签。标签设置翻译成 Pod 标签`app=cassandra`。 | 应用:卡珊德拉 |
| 规格->模板->规格 | 容器规格。 |   |
| 规格->模板->规格->容器 | POD 里的容器。 |   |
| 规格->模板->规格->容器->映像 | 容器的 Docker 映像。 | 凶事预言家 |
| 规格->模板->规格->容器->名称 | 容器名称。 | 凶事预言家 |
| 规格->模板->规格->容器->端口 | 容器港口。 |   |
| 规格->模板->规格->容器->端口->容器端口 | CQL 命令 shell 的容器端口。 | Nine thousand and forty-two |
| 规格->模板->规格->容器->端口->名称 | 端口名称。 | 持续查询语言 |
| 规格->模板->规格->容器->端口->容器端口 | 节俭客户的容器港口。 | Nine thousand one hundred and sixty |
| 规格->模板->规格->容器->端口->名称 | 端口名称。 | 节约 |

## 创建复制控制器

`cassandra-rc.yaml`已列出。

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: cassandra-rc
  labels:
    app: cassandra
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: cassandra
    spec:
      containers:
        -
        image: cassandra
        name: cassandra
        ports:
          -
            containerPort: 9042
            name: cql
          -
            containerPort: 9160
            name: thrift
```

可以在 vi 编辑器中创建`cassandra-rc.yaml`字段，并用`:wq`命令保存，如图 8-7 所示。

![A418863_1_En_8_Fig7_HTML.gif](img/A418863_1_En_8_Fig7_HTML.gif)

图 8-7。Replication Controller Definition File in vi Editor

使用以下命令创建一个复制控制器。

```
kubectl create -f cassandra-rc.yaml
```

随后列出复制控制器。

```
kubectl get rc
```

`cassandra-rc`复制控制器被创建并列出，如图 8-8 所示。

![A418863_1_En_8_Fig8_HTML.gif](img/A418863_1_En_8_Fig8_HTML.gif)

图 8-8。Creating a Replication Controller from Definition File

列出由复制控制器创建的窗格。

```
kubectl get pods
```

当复制控制器定义文件中的副本数量设置为 1 时，会创建一个 Pod，并在图 8-9 中列出。前面的命令可能需要运行多次才能将 Pod 列为正在运行和就绪。或者，在创建复制控制器几秒钟后第一次运行该命令；到一分钟时，所有的吊舱都应该已经启动了。

![A418863_1_En_8_Fig9_HTML.gif](img/A418863_1_En_8_Fig9_HTML.gif)

图 8-9。Listing Pod/s for Apache Cassandra

描述一下卡珊德拉服务。

```
kubectl describe svc cassandra
```

为 Pod 列出一个端点，如图 8-10 所示。当在创建复制控制器之前列出服务描述时，没有列出任何端点。

![A418863_1_En_8_Fig10_HTML.gif](img/A418863_1_En_8_Fig10_HTML.gif)

图 8-10。Describing the Service after creating the Replication Controller

在前面的示例中，我们创建了一个复制控制器，副本数量设置为 1。复制控制器不必一开始就创建副本。为了进行演示，我们将再次创建复制控制器，但使用不同的副本设置。删除先前创建的复制控制器。

```
kubectl delete rc cassandra-rc
```

修改`cassandra-rc.yaml`将副本字段设置为 0，如图 8-11 所示。

![A418863_1_En_8_Fig11_HTML.gif](img/A418863_1_En_8_Fig11_HTML.gif)

图 8-11。Setting Replicas to 0

使用修改后的定义文件再次创建复制控制器。

```
kubectl create -f cassandra-rc.yaml
```

随后列出副本。

```
kubectl get rc
```

`cassandra-rc`复制控制器被创建并列出，如图 8-12 所示。

![A418863_1_En_8_Fig12_HTML.gif](img/A418863_1_En_8_Fig12_HTML.gif)

图 8-12。Creating the Replication Controller with Modified Definition File

列出 POD。

```
kubectl get pods
```

因为副本字段被设置为 0，所以副本被列为 0，如图 8-13 所示。

![A418863_1_En_8_Fig13_HTML.gif](img/A418863_1_En_8_Fig13_HTML.gif)

图 8-13。With Replicas as 0 no Pod gets created

## 扩展数据库

从创建了 0 个副本的复制控制器开始，我们应该将群集扩展到单个副本。运行以下命令将 Pod 集群扩展到 1 个副本。

```
kubectl scale rc cassandra-rc --replicas=1
```

随后列出 POD。

```
kubectl get pods
```

前述命令的输出如图 8-14 所示。"scaled"输出表示群集已被缩放。单个 Pod 可能需要一段时间(几秒钟)才能启动并准备就绪。

![A418863_1_En_8_Fig14_HTML.gif](img/A418863_1_En_8_Fig14_HTML.gif)

图 8-14。Scaling the Replication Controller to 1 Pod

再次描述一下`cassandra`服务。

```
kubectl describe svc cassandra
```

如图 8-15 所示，添加的 Pod 应列出一个端点。

![A418863_1_En_8_Fig15_HTML.gif](img/A418863_1_En_8_Fig15_HTML.gif)

图 8-15。Describing the Service after Scaling the Cluster

## 描述 Pod

要描述 Pod，请运行以下命令。

```
kubectl describe pod cassandra-rc-tou4u
```

输出有关 Pod 的详细信息，如名称、名称空间、映像、节点、标签、状态、IP 地址和事件，如图 8-16 所示。Pod 标签是复制控制器定义文件中指定的`app=cassandra`。

![A418863_1_En_8_Fig16_HTML.gif](img/A418863_1_En_8_Fig16_HTML.gif)

图 8-16。Describing the single Pod

## 启动交互式 Shell

由于“cassandra”Docker 映像继承自“debian”Docker 映像，因此可以使用交互式 bash shell 来访问基于 Cassandra 映像的 Docker 容器。要启动一个交互式 bash shell 来访问 Docker 容器中运行的 Cassandra 服务器，我们需要获取容器 id。列出正在运行的容器。

```
sudo docker ps
```

所有正在运行的容器被列出，如图 8-17 所示。复制`cassandra`映像容器的容器 id。

![A418863_1_En_8_Fig17_HTML.gif](img/A418863_1_En_8_Fig17_HTML.gif)

图 8-17。Listing the Docker Containers

使用容器 id 启动一个交互式 bash shell。

```
sudo docker exec -it e8fc5e8ddff57 bash
```

如图 8-18 所示，启动一个交互式外壳。

![A418863_1_En_8_Fig18_HTML.gif](img/A418863_1_En_8_Fig18_HTML.gif)

图 8-18。Starting the Interactive Shell

### 启动 CQL Shell

Cassandra 查询语言(CQL)是 Apache Cassandra 的查询语言。在下面几节中，我们将运行 CQL 命令来创建一个键空间和一个表。使用以下命令启动 CQL Shell。

```
cqlsh
```

CQL 壳牌 5.0.1 启动如图 8-19 所示。

![A418863_1_En_8_Fig19_HTML.gif](img/A418863_1_En_8_Fig19_HTML.gif)

图 8-19。Starting the cqlsh Shell

### 创建密钥空间

接下来，使用复制类 `SimpleStrategy` 和复制因子 3 创建一个名为 `CatalogKeyspace` 的键空间。

```
CREATE KEYSPACE CatalogKeyspace
            WITH replication = {'class': 'SimpleStrategy', 'replication_factor' : 3};
```

创建一个键空间，如图 8-20 所示。

![A418863_1_En_8_Fig20_HTML.gif](img/A418863_1_En_8_Fig20_HTML.gif)

图 8-20。Creating a Keyspace

### 更改密钥空间

可以使用 `ALTER KEYSPACE` 命令更改密钥空间。运行以下命令，将密钥空间设置复制因子更改为 1。

```
ALTER KEYSPACE CatalogKeyspace
          WITH replication = {'class': 'SimpleStrategy', 'replication_factor' : 1};
```

如图 8-21 所示，键空间被改变。

![A418863_1_En_8_Fig21_HTML.gif](img/A418863_1_En_8_Fig21_HTML.gif)

图 8-21。Altering a Keyspace

### 使用密钥空间

要使用`CatalogKeyspace`键区，运行以下命令。

```
use CatalogKeyspace;
```

键区`CatalogKeyspace`的设置如图 8-22 所示。

![A418863_1_En_8_Fig22_HTML.gif](img/A418863_1_En_8_Fig22_HTML.gif)

图 8-22。Setting a Keyspace to be used

### 创建表格

表也称为柱族。`CREATE TABLE`和`CREATE COLUMN FAMILY`子句都可以用来创建一个表(列族)。使用下面的 CQL 语句创建一个名为`catalog`的表。

```
CREATE TABLE catalog(catalog_id text,journal text,publisher text,edition text,title text,author text,PRIMARY KEY (catalog_id)) WITH compaction = { 'class' : 'LeveledCompactionStrategy' };
```

使用以下 CQL 语句向表中添加两行数据。

```
INSERT INTO catalog (catalog_id, journal, publisher, edition,title,author) VALUES ('catalog1','Oracle Magazine', 'Oracle Publishing', 'November-December 2013', 'Engineering as a Service','David A. Kelly') IF NOT EXISTS;
INSERT INTO catalog (catalog_id, journal, publisher, edition,title,author) VALUES ('catalog2','Oracle Magazine', 'Oracle Publishing', 'November-December 2013', 'Quintessential and Collaborative','Tom Haunert') IF NOT EXISTS;
```

前述命令的输出如图 8-23 所示。创建一个 Cassandra 表并添加两行数据。

![A418863_1_En_8_Fig23_HTML.gif](img/A418863_1_En_8_Fig23_HTML.gif)

图 8-23。Creating an Apache Cassandra Table

运行以下 CQL 查询语句从`catalog`表中选择数据。

```
SELECT * FROM catalog;
```

添加的两行数据被列出，如图 8-24 所示。

![A418863_1_En_8_Fig24_HTML.gif](img/A418863_1_En_8_Fig24_HTML.gif)

图 8-24。Querying an Apache Cassandra Table

### 从表格中删除

要删除数据行，运行`DELETE` CQL 语句。主键列值不能用`DELETE`删除。用下面的 CQL 语句删除`catalog_id`为“目录”的行的其他列值。

```
DELETE journal, publisher, edition, title, author from catalog WHERE catalog_id='catalog1';
```

随后运行下面的 CQL 查询，从`catalog`表中选择数据。

```
SELECT * FROM catalog;
```

如图 8-25 所示，只有一行完整的数据被输出。另一行只列出了`catalog_id`列的值，其他所有列的值都是`null`。

![A418863_1_En_8_Fig25_HTML.gif](img/A418863_1_En_8_Fig25_HTML.gif)

图 8-25。Querying Table after deleting Data from a Row

### 截断表格

截断表意味着删除包括主键列值在内的所有表数据。运行下面的`TRUNCATE` CQL 语句删除所有行。

```
TRUNCATE catalog;
```

随后再次运行 CQL 查询语句。

```
SELECT * from catalog;
```

没有列出如图 8-26 所示的行；运行一个`TRUNCATE`语句后，甚至不会列出空值。

![A418863_1_En_8_Fig26_HTML.gif](img/A418863_1_En_8_Fig26_HTML.gif)

图 8-26。Querying a Table after Truncating a Table

### 删除表和键空间

要删除一个表，请运行带有`DROP TABLE`子句的 CQL 语句。如果该表存在，则`IF EXISTS`子句删除该表，但如果该表不存在，则不返回错误。

```
DROP TABLE IF EXISTS catalog;
```

使用`DROP KEYSPACE`子句语句删除`CatalogKeyspace`键空间。如果键空间存在，则`IF EXISTS`子句删除该键空间，但是如果键空间不存在，则不返回错误。

```
DROP KEYSPACE IF EXISTS CatalogKeyspace;
```

要验证密钥空间`CatalogKeyspace`是否已被删除，请运行以下语句。

```
use CatalogKeyspace;
```

由于`CatalogKeyspace`键区不存在，产生如图 8-27 所示的错误。

![A418863_1_En_8_Fig27_HTML.gif](img/A418863_1_En_8_Fig27_HTML.gif)

图 8-27。

Dropping a Table

### 创建卷

在第七章中，我们介绍了卷，如何使用卷挂载将它们挂载到 Pod 中，以及如何在容器中访问它们。我们介绍了各种类型的卷，并演示了`emptyDir`类型的卷。在本节中，我们将使用另一种类型的卷，即`hostPath`卷。`hostPath`卷将一个目录从主机装载到 Pod 中。Pod 中的所有容器和基于使用`hostPath`类型卷的 Pod 模板的所有 Pod 都可以访问主机上的目录。作为对前面使用的复制控制器的修改，我们将向`cassandra-rc.yaml`文件添加一个类型为`hostPath`的卷。例如，如果主机目录`/cassandra/data`要安装在 Pod 中，则在 spec- >模板字段中添加以下卷。

```
volumes:
  -
    hostPath:
      path: /cassandra/data
    name: cassandra-storage
```

使用与`emptyDir`卷相同的字段将卷安装在 Pod 中。修改后的`cassandra-rc.yaml`被列出。

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: cassandra-rc
  labels:
    app: cassandra
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: cassandra
    spec:
      containers:
        -
        image: cassandra
        name: cassandra
        ports:
          -
            containerPort: 9042
            name: cql
          -
            containerPort: 9160
            name: thrift
        volumeMounts:
          -
            mountPath: /cassandra/data
            name: cassandra-storage
      volumes:
        -
          hostPath:
            path: /cassandra/data
          name: cassandra-storage
```

`cassandra-rc.yaml`定义文件可以在 vi 编辑器中编辑，并用`:wq`命令保存，如图 8-28 所示。建议在字段值中添加引号。

![A418863_1_En_8_Fig28_HTML.gif](img/A418863_1_En_8_Fig28_HTML.gif)

图 8-28。

Replication Controller Definition File with a Volume of type hostPath

装载到 Pod 中的主机目录必须预先存在。创建`/cassandra/data`目录并将其权限设置为全局(777)。

```
sudo mkdir –p /cassandra/data
sudo chmod –R 777 /cassandra/data
```

前述命令的输出如图 8-29 所示。创建了`/cassandra/data`目录。

![A418863_1_En_8_Fig29_HTML.gif](img/A418863_1_En_8_Fig29_HTML.gif)

图 8-29。

Creating the Directory for the Volume

将目录(`cd`)更改为主机上的`/cassandra/data`目录。

```
cd /cassandra/data
```

列出`/cassandra/data`目录中的文件和目录。

```
ls –l
```

最初`/cassandra/data`为空，如图 8-30 所示。使用 vi 编辑器将示例文件`cassandra.txt`添加到目录中。随后再次列出目录文件和目录。

![A418863_1_En_8_Fig30_HTML.gif](img/A418863_1_En_8_Fig30_HTML.gif)

图 8-30。

Adding a file in the hostPath Volume Directory

```
vi cassandra.txt
ls –l
```

如图 8-30 所示`cassandra.txt`文件被列出。`hostPath`卷的作用是使`/cassandra/data`目录对 Pod 中的所有容器可用。

按照前面对定义文件的讨论，创建一个复制控制器。应该创建一个 Pod。列出 Docker 容器。

```
sudo docker ps
```

复制映像“cassandra”的 Docker 容器的容器 id，如图 8-31 所示。

![A418863_1_En_8_Fig31_HTML.gif](img/A418863_1_En_8_Fig31_HTML.gif)

图 8-31。

Listing the Docker Containers

使用容器 id 启动一个交互式 shell。

```
sudo docker exec -it 11a4b26d9a09 bash
```

交互外壳启动，如图 8-32 所示。

![A418863_1_En_8_Fig32_HTML.gif](img/A418863_1_En_8_Fig32_HTML.gif)

图 8-32。

Starting an Interactive Shell

将目录(`cd`)更改为`/cassandra/data`目录，并列出目录中的文件。

```
cd /cassandra/data
ls –l
```

如图 8-33 所示，`cassandra.txt`文件被列出。`/cassandra/data`目录存在于主机上，但可以从容器中访问。

![A418863_1_En_8_Fig33_HTML.gif](img/A418863_1_En_8_Fig33_HTML.gif)

图 8-33。

Accessing the Volume in a Docker Container

类似地，可以创建其他类型的卷。以下是 AWS 卷的`volumeMounts`和`volumes fields`设置。`volumeID`字段的格式为`aws://zone/volume` id。

```
    volumeMounts:
        -
          mountPath: /aws-ebs
          name: aws-volume
  volumes:
      -
        name: aws-volume
        awsElasticBlockStore:
              volumeID: aws://us-east-ib/vol-428ba3ae
              fsType: ext4
```

更完整的`cassandra-rc.yaml`文件如图 8-34 所示。

![A418863_1_En_8_Fig34_HTML.gif](img/A418863_1_En_8_Fig34_HTML.gif)

图 8-34。

Volume of type awsElasticBlockStore in a Replication Controller Definition File

## 创建 Cassandra 集群势在必行

如果要使用大多数字段的默认设置，强制创建一个复制控制器是更好的选择。

### 创建复制控制器

要在命令行上创建复制控制器，请使用`kubectl run`命令。对于基于 Docker 映像“cassandra”的复制控制器，运行以下命令，其中复制控制器名称为“cassandra ”,端口为 9042。副本设置为 1，也是默认值。

```
kubectl run cassandra --image=cassandra --replicas=1 --port=9042
```

随后列出复制控制器。

```
kubectl get rc
```

“cassandra”复制控制器被创建并列出，如图 8-35 所示。

![A418863_1_En_8_Fig35_HTML.gif](img/A418863_1_En_8_Fig35_HTML.gif)

图 8-35。

Creating a Replication Controller Imperatively

要列出窗格，请运行以下命令。

```
kubectl get pods
```

创建的单个 Pod 被列出，如图 8-36 所示。

![A418863_1_En_8_Fig36_HTML.gif](img/A418863_1_En_8_Fig36_HTML.gif)

图 8-36。

Listing the single Pod

要描述复制控制器，请运行以下命令。

```
kubectl describe rc cassandra
```

复制控制器的名称、命名空间、映像、选择器、标签、副本、pod 状态和事件会被列出，如图 8-37 所示。对于`cassandra`复制控制器，选择器默认为“run=cassandra”。

![A418863_1_En_8_Fig37_HTML.gif](img/A418863_1_En_8_Fig37_HTML.gif)

图 8-37。

Describing the Replication Controller

### 创建服务

要将复制控制器`cassandra`作为服务公开，请运行`kubectl expose`命令。需要指定端口，并为该服务设置为 9042。

```
kubectl expose rc cassandra --port=9042 --type=LoadBalancer
```

`cassandra`服务被创建，如图 8-38 所示。

![A418863_1_En_8_Fig38_HTML.gif](img/A418863_1_En_8_Fig38_HTML.gif)

图 8-38。

Creating a Service for Apache Cassandra Imperatively

用下面的命令描述服务。

```
kubectl describe service cassandra
```

如图 8-39 所示，列出了服务名称、名称空间、标签、选择器、类型、IP、端口、节点端口和端点。服务选择器`run=cassandra`必须与要管理的 Pod 上的标签相同。

![A418863_1_En_8_Fig39_HTML.gif](img/A418863_1_En_8_Fig39_HTML.gif)

图 8-39。

Describing the Service

### 扩展数据库

要扩展集群，运行`kubectl scale`命令。扩展 Cassandra 复制控制器的一个重要原因是运行更多的 Cassandra 节点，并让它们加入集群，我们演示了如何扩展集群。但是并不总是需要扩展集群。集群也可以缩小。要将群集缩减到 0 个副本，请运行以下命令。

```
kubectl scale rc cassandra --replicas=0
```

图 8-40 中的“scaled”输出表示组合仪表已经缩小。

![A418863_1_En_8_Fig40_HTML.gif](img/A418863_1_En_8_Fig40_HTML.gif)

图 8-40。

Scaling Down the Database Cluster to 0 Replicas

列出 POD。

```
kubectl get pods
```

没有 pod 被列出，如图 8-41 所示。

![A418863_1_En_8_Fig41_HTML.gif](img/A418863_1_En_8_Fig41_HTML.gif)

图 8-41。

Listing the Pods after Scaling Down

使用以下命令列出服务。

```
kubectl get services
```

将集群扩展到 0 个副本将不会为服务留下要管理的 Pod，但服务仍在运行，如图 8-42 所示。

![A418863_1_En_8_Fig42_HTML.gif](img/A418863_1_En_8_Fig42_HTML.gif)

图 8-42。

Listing the Services after Scaling Down

但是该服务没有任何与之关联的端点，如图 8-43 中的`kubectl describe`命令所示。

![A418863_1_En_8_Fig43_HTML.gif](img/A418863_1_En_8_Fig43_HTML.gif)

图 8-43。

Describing the Service after Scaling Down

### 删除复制控制器和服务

要删除复制控制器“cassandra ”,请运行以下命令。

```
kubectl delete rc cassandra
```

随后列出复制控制器。

```
kubectl get rc
```

要删除服务“cassandra ”,请运行以下命令。

```
kubectl delete service cassandra
```

随后列出服务。

```
kubectl get services
```

前面命令的输出如图 8-44 所示。复制控制器和服务将被删除，但不会列出。

![A418863_1_En_8_Fig44_HTML.gif](img/A418863_1_En_8_Fig44_HTML.gif)

图 8-44。

Deleting the Replication Controller and the Service

## 摘要

在本章中，我们使用 Kubernetes 创建了一个 Apache Cassandra 集群。我们同时使用了声明式和命令式方法。我们在前一章中介绍了卷，在本章中，我们讨论了使用另外两种类型的卷:hostPath 和 AWS 卷。我们不仅扩大了集群，还缩小了集群。我们演示了复制控制器不需要 Pod 运行，并且可以指定 0 个副本。在下一章中，我们将讨论使用 Kubernetes 集群管理器和另一个 NoSQL 数据库 Couchbase。