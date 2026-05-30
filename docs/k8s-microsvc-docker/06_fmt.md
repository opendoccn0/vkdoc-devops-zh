# 六、使用 Oracle 数据库

Oracle 数据库是最常用的关系数据库(RDBMS)。安装和配置 Oracle 数据库通常包括下载软件、设置内核参数、安装和配置软件，所有这些都非常复杂。使用与 Kubernetes 相协调的 Docker 容器使得安装、配置和编排 Oracle 数据库集群的任务变得更加容易。由多个实例组成的 Oracle 数据库集群可以受益于 Kubernetes 容器集群管理器的可调度性、可伸缩性、分布性和故障转移特性。在本章中，我们将使用数据库的 Docker 映像来安装 Oracle 数据库。我们将使用复制控制器创建数据库 Pod 的多个副本，并将数据库作为服务公开。本章包括以下几节。

*   设置环境

*   强制创建 Oracle 数据库实例

*   以声明方式创建 Oracle 数据库实例

*   保持复制级别

*   扩展数据库

*   启动交互式 Shell

*   连接到数据库

*   创建用户

*   创建数据库表

*   退出交互式外壳

## 设置环境

本章需要以下软件。

*   Docker 引擎(最新版本)

*   Kubernetes(1.01 版)

*   Kubernetes(1.01 版)

*   Oracle 数据库的 Docker 映像(Oracle 数据库 XE 11g)

如果尚未安装，请按照第一章所述安装 Docker 引擎、Kubernetes 和 Kubectl。使用 EC2 实例的公共 IP 地址 SSH 登录 Amazon EC2 上的 Ubuntu 实例。

```
ssh -i "docker.pem" ubuntu@52.90.115.30
```

使用以下命令启动 Docker 实例并验证其状态。

```
sudo service docker start
sudo service docker status
```

图 6-1 中显示对接器正在运行。

![A418863_1_En_6_Fig1_HTML.gif](img/A418863_1_En_6_Fig1_HTML.gif)

图 6-1。Starting Docker and verifying its Status

列出正在运行的服务。

```
kubectl get services
```

在图 6-2 中，只有`kubernetes`服务被列为正在运行。

![A418863_1_En_6_Fig2_HTML.gif](img/A418863_1_En_6_Fig2_HTML.gif)

图 6-2。Listing the Kubernetes Service

## 强制创建 Oracle 数据库实例

在本节中，我们将在命令行上使用`kubectl`创建一个 Oracle 数据库集群。Oracle 数据库有几种 Docker 映像，我们将使用`sath89/oracle-xe-11g`映像( [`https://hub.docker.com/r/sath89/oracle-xe-11g/`](https://hub.docker.com/r/sath89/oracle-xe-11g/) )。运行下面的`kubectl`命令创建一个 Oracle 数据库集群，该集群包含 2 个副本，端口设置为 1521。

```
kubectl run oradb --image=sath89/oracle-xe-11g --replicas=2 --port=1521
```

图 6-3 中命令的输出列出了一个名为`oradb`的复制控制器，一个名为`oradb`的 Docker 容器，一个用于选择包含复制控制器副本的 pod 的选择器(`run=oradb`，以及副本的数量(2)。Pod 标签也被设置为`run=oradb`。

![A418863_1_En_6_Fig3_HTML.gif](img/A418863_1_En_6_Fig3_HTML.gif)

图 6-3。Creating a Replication Controller and Pod Replicas for Oracle Database

使用以下命令列出复制控制器。

```
kubectl get rc
```

图 6-4 所示的`oradb`复制控制器上市。

![A418863_1_En_6_Fig4_HTML.gif](img/A418863_1_En_6_Fig4_HTML.gif)

图 6-4。Listing the Replication Controllers

使用以下命令列出窗格。

```
kubectl get pods
```

除了 Kubernetes Pod `k8s-master-127.0.0.1`之外，Oracle 数据库还列出了另外两个 Pod，如图 6-5 所示。最初，pod 可能被列为“未准备好”，如图 6-5 所示。在几秒钟后运行前面的命令，如果需要，可以多次运行，以列出两个 pod 正在运行并准备就绪(1/1)。

![A418863_1_En_6_Fig5_HTML.gif](img/A418863_1_En_6_Fig5_HTML.gif)

图 6-5。Listing the Pods in various stages of running

使用以下命令获取节点。

```
kubectl get nodes
```

并使用下面的命令获得 Kubernetes 服务。

```
kubectl get services
```

只有`kubernetes`服务被列出，如图 6-6 所示，因为我们还没有为 Oracle 数据库创建服务。

![A418863_1_En_6_Fig6_HTML.gif](img/A418863_1_En_6_Fig6_HTML.gif)

图 6-6。Creating a Replication Controller does not create a Service

### 列出日志

使用以下命令列出其中一个 pod 的日志。

```
kubectl logs oradb-ea57r
```

由一个已启动的 Oracle 数据库实例生成的日志得到如图 6-7 所示的输出。Oracle Net 监听程序显示为已启动。

![A418863_1_En_6_Fig7_HTML.gif](img/A418863_1_En_6_Fig7_HTML.gif)

图 6-7。Listing Logs for a Pod

### 创建服务

接下来，在端口 1521 上公开复制控制器`oradb`作为 Kubernetes 服务。随后列出 Kubernetes 服务。

```
kubectl expose rc oradb --port=1521 --type=LoadBalancer
kubectl get services
```

前面两个命令中的第一个启动了`oradb`服务。随后，服务被列出，如图 6-8 所示。服务选择器是`run=oradb`，它与复制控制器选择器相同。

![A418863_1_En_6_Fig8_HTML.gif](img/A418863_1_En_6_Fig8_HTML.gif)

图 6-8。Creating a Service Imperatively

用下面的命令描述服务。

```
kubectl describe svc oradb
```

服务名称、名称空间、标签、选择器、类型、IP、端口、节点端口和端点被列出，如图 6-9 所示。

![A418863_1_En_6_Fig9_HTML.gif](img/A418863_1_En_6_Fig9_HTML.gif)

图 6-9。Describing the oradb Service

### 扩展数据库

运行`kubectl scale`命令来缩放副本。例如，将副本数量减少到 1。

```
kubectl scale rc oradb --replicas=1
```

“已缩放”的输出表示复制品已被缩放，如图 6-10 所示。

![A418863_1_En_6_Fig10_HTML.gif](img/A418863_1_En_6_Fig10_HTML.gif)

图 6-10。Scaling the Replicas to 1

随后列出正在运行的 pod。

```
kubectl get pods
```

仅列出一个 Oracle 数据库 Pod，因为另一个已停止，以将复制级别降至一级，如图 6-11 所示。随后，描述服务。

![A418863_1_En_6_Fig11_HTML.gif](img/A418863_1_En_6_Fig11_HTML.gif)

图 6-11。Listing and Describing the Single Pod

```
kubectl describe svc oradb
```

因为集群已经缩减到一个副本，所以端点的数量也减少到一个，如图 6-11 所示。

### 删除复制控制器和服务

在后续部分中，我们将使用定义文件以声明方式创建一个 Oracle 数据库实例集群。因为我们将使用相同的配置参数，所以用下面的命令删除`"oradb"`复制控制器和`"oradb"`服务。

```
kubectl delete rc oradb
kubectl delete svc oradb
```

复制控制器和服务都被删除，如图 6-12 所示。

![A418863_1_En_6_Fig12_HTML.gif](img/A418863_1_En_6_Fig12_HTML.gif)

图 6-12。Deleting the Replication Controller and Service

## 以声明方式创建 Oracle 数据库实例

在本节中，我们将使用 Pod、复制控制器和服务的定义文件以声明方式创建 Oracle 数据库集群。我们在定义文件中使用了 YAML 格式，但是也可以使用 JSON 格式。

### 创建 Pod

为名为`oradb.yaml`的 Pod 创建一个定义文件。复制下面的清单，其中定义了一个名为“oradb”的 Pod，标签设置为`name: "oradb"`，转换为 Pod label `name=oradb`。容器映像设置为“sath89/oracle-xe-11g”，容器端口设置为 1521。

```
apiVersion: v1
kind: Pod
metadata:
  name: "oradb"
  labels:
    name: "oradb"
spec:
  containers:
    -
      image: "sath89/oracle-xe-11g"
      name: "oradb"
      ports:
        -
          containerPort: 1521
  restartPolicy: Always
```

可以在 vi 编辑器中创建`oradb.yaml`文件，并用`:wq`命令保存，如图 6-13 所示。

![A418863_1_En_6_Fig13_HTML.gif](img/A418863_1_En_6_Fig13_HTML.gif)

图 6-13。Pod Definition File

使用定义文件`oradb.yaml`和`kubectl create`命令创建一个 Pod。

```
kubectl create -f oradb.yaml --validate
```

图 6-14 中“Pod/oradb”的输出表明`oradb` Pod 已经创建。

![A418863_1_En_6_Fig14_HTML.gif](img/A418863_1_En_6_Fig14_HTML.gif)

图 6-14。Creating a Pod from a Definition File

随后，使用以下命令列出正在运行的 pod。

```
kubectl get pods
```

单个吊舱`oradb`被列出，如图 6-15 所示。最初，`oradb` Pod 可以在启动的不同阶段列出，例如映像“准备好，容器正在创建”或者就绪值可以是 0/1，表示 Pod 尚未准备好。当状态栏变为“正在运行”且就绪栏变为 1/1 时，Pod 启动并就绪。前面的命令可能需要运行多次才能将 Pod 列为正在运行和就绪。

![A418863_1_En_6_Fig15_HTML.gif](img/A418863_1_En_6_Fig15_HTML.gif)

图 6-15。Listing the Pod/s, which could initially be not Running and not Ready

### 创建服务

接下来，为 Oracle 数据库集群创建一个服务。该服务不指定有多少 Oracle 数据库映像实例(副本)正在运行或应该运行。副本由复制控制器控制。该服务只定义了一个用于公开服务的端口、一个用于服务的标签和一个用于匹配由该服务管理的 pod 的选择器。选择器设置是 `app:"oradb"`，翻译过来就是服务选择器 `app=oradb`。创建一个服务定义文件`oradb-service.yaml`，并将下面的清单复制到定义文件中。

```
apiVersion: v1
kind: Service
metadata:
  name: "oradb"
  labels:
    app: "oradb"
spec:
  ports:
    -
      port: 1521
  selector:
    app: "oradb"
```

可以在 vi 编辑器中创建`oradb-service.yaml`定义文件，并用`:wq`保存，如图 6-16 所示。

![A418863_1_En_6_Fig16_HTML.gif](img/A418863_1_En_6_Fig16_HTML.gif)

图 6-16。Service Definition File

运行以下命令从服务定义文件创建服务。

```
kubectl create -f oradb-service.yaml
```

如图 6-17 中的“服务/oradb”输出所示，`oradb`服务被创建。随后列出服务。

![A418863_1_En_6_Fig17_HTML.gif](img/A418863_1_En_6_Fig17_HTML.gif)

图 6-17。Creating a Service from a Service Definition File

```
kubectl get services
```

`oradb`服务列表如图 6-17 所示。

用下面的命令描述`oradb`服务。

```
kubectl describe svc oradb
```

没有列出如图 6-18 所示的服务端点，因为服务选择器与已经运行的 Pod 上的标签不匹配。服务选择器 `app=oradb` 必须与 Pod 标签相匹配，服务才能管理 Pod。在下一节中，我们将创建一个带有匹配标签的复制控制器。

![A418863_1_En_6_Fig18_HTML.gif](img/A418863_1_En_6_Fig18_HTML.gif)

图 6-18。Describing a Service for Oracle Database

### 创建复制控制器

创建一个名为`oradb-rc.yaml`的复制控制器定义文件，并将下面定义复制控制器的清单复制到定义文件中。为了让复制控制器管理在 spec 字段中定义的 Pod，复制控制器中选择器的 key:value 表达式必须与 Pod 模板映射中的标签相匹配。`oradb-rc.yaml`中省略了`selector`，但是必须指定`spec->template->metadata->labels`。选择器默认为与`spec->template->metadata->labels`相同的设置。`template->spec->containers`映射定义了 Pod 中的容器。仅定义了 Oracle 数据库容器“sath89/oracle-xe-11g”。

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: "oradb"
  labels:
    app: "oradb"
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: "oradb"
    spec:
      containers:
        -
          image: "sath89/oracle-xe-11g"
          name: "oradb"
```

可以在 vi 编辑器中编辑`oradb-rc.yaml`文件，并用`:wq`命令保存，如图 6-19 所示。

![A418863_1_En_6_Fig19_HTML.gif](img/A418863_1_En_6_Fig19_HTML.gif)

图 6-19。Replication Controller Definition File

接下来，运行下面的命令，从定义文件`oradb-rc.yaml`创建一个复制控制器。

```
kubectl create -f oradb-rc.yaml
```

复制控制器的创建如图 6-20 所示。使用以下命令列出复制控制器。

![A418863_1_En_6_Fig20_HTML.gif](img/A418863_1_En_6_Fig20_HTML.gif)

图 6-20。Creating and listing a Replication Controller from a Definition File

```
kubectl get rc
```

`oradb`复制控制器被创建，如图 6-20 所示。

由复制控制器创建的 pod 用以下命令列出。

```
kubectl get pods
```

如图 6-21 所示，列出了三个 Oracle 数据库单元。为什么即使复制控制器副本设置为 2，也会列出三个 pod？因为开始使用 Pod 定义文件`oradb.yaml`的 Pod 不包括与复制控制器中的选择器相匹配的标签。复制控制器选择器是`app: "oradb"`，而盒上的标签是`name: "oradb"`。两个副本由复制控制器启动，一个 pod 由 Pod 定义文件提前启动。

![A418863_1_En_6_Fig21_HTML.gif](img/A418863_1_En_6_Fig21_HTML.gif)

图 6-21。

Listing the Pod Replicas

用下面的命令描述服务`oradb`。

```
kubectl describe svc oradb
```

服务端点被列出，如图 6-22 所示。只列出了两个端点，因为服务选择器应用:“oradb”与复制控制器中的 Pod 标签匹配，有两个副本。先前创建的 Pod 不包含与选择器表达式匹配的标签。

![A418863_1_En_6_Fig22_HTML.gif](img/A418863_1_En_6_Fig22_HTML.gif)

图 6-22。

Describing the Service after creating the Replication Controller

### 保持复制级别

复制控制器的任务是维护 pod 的复制级别。因为复制控制器规范中的`replicas`字段映射为 2，所以在复制控制器运行时，Pod 规范中配置的 Pod 的两个副本必须一直运行。要证明复制级别保持不变，请删除一个单元。

```
kubectl delete pod oradb-5ntnj
```

随后列出正在运行的 pod。

```
kubectl get pods
```

两个副本中的一个被`kubectl delete` pod 命令删除，但另一个副本在图 6-23 中被列为开始。副本可能需要几秒钟才能达到复制级别。多次运行上述命令，将复制副本列为正在运行。复制品的数量回到 2。

![A418863_1_En_6_Fig23_HTML.gif](img/A418863_1_En_6_Fig23_HTML.gif)

图 6-23。

Maintaining the Replication Level

`"oradb"` Pod 与复制控制器没有关联，因此它不被算作复制控制器管理的副本之一。复制控制器不管理`oradb`箱，因为如前所述，`oradb`箱上的标签与复制控制器上的标签不匹配。为了证明`oradb` pod 不受复制控制器管理，请删除该 pod。

```
kubectl delete pod oradb
```

随后列出正在运行的 pod。

```
kubectl get pods
```

如图 6-24 所示，`oradb` Pod 被删除，替换 Pod 未启动，也未在运行 Pod 中列出。

![A418863_1_En_6_Fig24_HTML.gif](img/A418863_1_En_6_Fig24_HTML.gif)

图 6-24。

The oradb Pod is not managed by the Replication Controller

### 扩展数据库

复制控制器可用于扩展为 Oracle 数据库运行的 pod 的数量。例如，将 Pod 副本的数量从 2 个增加到 3 个。

```
kubectl scale rc oradb --replicas=3
```

“缩放”输出表示副本已被缩放。随后运行以下命令，如果需要可以多次运行，以将新的 Pod 复制副本列为正在运行和就绪。

```
kubectl get pods
```

如图 6-25 所示，列出了 Pod 的三个副本。

![A418863_1_En_6_Fig25_HTML.gif](img/A418863_1_En_6_Fig25_HTML.gif)

图 6-25。

Scaling the Cluster to 3 Replicas

再次描述服务。

```
kubectl describe svc oradb
```

如图 6-26 所示，列出了三个端点，而不是两个。该服务只有一个 IP 地址。

![A418863_1_En_6_Fig26_HTML.gif](img/A418863_1_En_6_Fig26_HTML.gif)

图 6-26。

Listing the 3 Endpoints in the Service

### 启动交互式 Shell

在本节中，我们将启动一个交互式 tty (shell)来连接软件，该软件是 Oracle 数据库，运行在由 Kubernetes 启动和管理的 Docker 容器中。首先，用下面的命令列出 Docker 容器。

```
sudo docker ps
```

复制`sath89/oracle-xe-11g`映像的一个 Docker 容器的容器 id，如图 6-27 所示。

![A418863_1_En_6_Fig27_HTML.gif](img/A418863_1_En_6_Fig27_HTML.gif)

图 6-27。

Copying the Container Id for a Docker Container

使用容器 id，通过以下命令启动一个交互式 shell。

```
sudo docker exec -it 9f74a82d4ea0 bash
```

交互外壳启动，如图 6-28 所示。

![A418863_1_En_6_Fig28_HTML.gif](img/A418863_1_En_6_Fig28_HTML.gif)

图 6-28。

Starting an Interactive Shell

### 连接到数据库

在交互式 tty 中，将用户改为“oracle”

```
su -l oracle
```

`su oracle`和`su - oracle`的区别在于，后者使用`oracle`用户的环境变量登录，并将当前目录设置为 oracle 主目录，而前者使用`oracle`登录，但环境变量和当前目录保持不变。

随后启动 SQL*Plus。使用`/nolog`选项不会建立与数据库的初始连接。

```
sqlplus /nolog
```

运行以下命令将`SYS`连接为`SYSDBA`。

```
CONNECT SYS AS SYSDBA
```

出现提示时，将密码指定为“oracle”。启动 SQL*Plus 和连接`SYS`的上述命令的输出如图 6-29 所示。建立了一个连接。

![A418863_1_En_6_Fig29_HTML.gif](img/A418863_1_En_6_Fig29_HTML.gif)

图 6-29。

Starting SQL*Plus

### 创建用户

要创建一个名为 OE 的用户，并向该用户授予`CONNECT`和`RESOURCE`角色，请运行以下命令。

```
CREATE USER OE QUOTA UNLIMITED ON SYSTEM IDENTIFIED BY OE;
GRANT CONNECT, RESOURCE TO OE;
```

用户`OE`被创建，角色被授予，如图 6-30 所示。

![A418863_1_En_6_Fig30_HTML.gif](img/A418863_1_En_6_Fig30_HTML.gif)

图 6-30。

Connecting as SYSDBA and creating a User

### 创建数据库表

用下面的 SQL 语句创建一个名为`OE.Catalog`的数据库表。

```
CREATE TABLE OE.Catalog(CatalogId INTEGER PRIMARY KEY,Journal VARCHAR2(25),Publisher VARCHAR2(25),Edition VARCHAR2(25),Title VARCHAR2(45),Author VARCHAR2(25));
```

向 OE 添加一行数据。包含以下 SQL 语句的目录表。

```
INSERT INTO OE.Catalog VALUES('1','Oracle Magazine','Oracle Publishing','November December 2013','Engineering as a Service','David A. Kelly');
```

创建`OE.Catalog`表并添加一行数据，如图 6-31 所示。

![A418863_1_En_6_Fig31_HTML.gif](img/A418863_1_En_6_Fig31_HTML.gif)

图 6-31。

Creating a Database Table

运行以下 SQL 语句来查询`OE.CATALOG`表。

```
SELECT * FROM OE.CATALOG;
```

添加的单行数据被列出，如图 6-32 所示。

![A418863_1_En_6_Fig32_HTML.gif](img/A418863_1_En_6_Fig32_HTML.gif)

图 6-32。

Querying the Database Table

### 退出交互式外壳

使用“退出”命令退出 SQL*Plus 命令，使用“退出”命令退出“oracle”用户，使用“退出”命令退出交互终端，也如图 6-33 所示。

![A418863_1_En_6_Fig33_HTML.gif](img/A418863_1_En_6_Fig33_HTML.gif)

图 6-33。

Exiting the Interactive Shell

## 摘要

在本章中，我们使用 Kubernetes 创建和编排了一个 Oracle 数据库集群。我们讨论了创建和管理集群的命令式和声明式方法。使用命令式方法，可以直接使用`kubectl`命令而无需定义文件来创建复制控制器和服务。对于 Pod 的声明性方法定义文件，必须使用复制控制器和服务。我们演示了如何扩展集群。我们还使用 Docker 容器登录到 SQL*Plus 并创建一个数据库表。在下一章中，我们将讨论在 Kubernetes 中使用 MongoDB。