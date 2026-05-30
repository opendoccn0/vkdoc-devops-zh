# 十三、创建多容器 Pod

Pod 是由 Kubernetes 管理的应用的原子单位。一个 Pod 有一个文件系统和 IP 地址；Pod 中的容器共享文件系统和网络 IP。一个 Pod 可以由一个或多个容器组成。使用 Pod 规范（[`http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_podspec`](http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_podspec)）在 Pod 或复制控制器的定义文件中定义 Pod。使用容器规范（[`http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_container`](http://kubernetes.io/v1.1/docs/api-reference/v1/definitions.html#_v1_container)）指定 Pod 中的单个容器。在前面章节中讨论的所有应用中，使用了单个容器箱。在本章中，我们将开发一个多容器 Pod。我们已经为多容器 Pod 使用了`tutum/hello-world`和`postgres` Docker 映像。在前面的章节中，这些映像中的每一个都在单个容器窗格中使用过。本章将涵盖以下主题。

*   如何找到一个箱中的容器数量？
*   使用多容器箱的应用类型
*   设置环境
*   创建服务
*   描述服务
*   创建复制容器
*   列出 POD
*   列出 Docker 容器
*   创建复制控制器后描述服务
*   在命令行上调用 Hello World 应用
*   启动交互式 Shell
*   正在启动 PostgreSQL Shell
*   设置端口转发
*   在浏览器中打开 Hello World 应用
*   扩展集群
*   描述扩展后的服务
*   描述一个 Pod
*   设置端口转发
*   在浏览器中打开 Hello World 应用
*   从命令行调用 Hello World 应用
*   删除复制控制器
*   删除服务

## 如何找到一个箱中的容器数量？

如前所述，可以使用以下命令列出 pod。

```
kubectl get pods
```

Kubernetes Pod `k8s-master-127.0.0.1` Pod 有 3/3 在就绪列中，如图 13-1 所示。3/3 表示 Pod 有 3 个容器，并且这三个容器都准备好了。任何箱的就绪栏中的 n/n 表示容器总数中就绪的容器数。所有容器都运行在一个节点上，如后面的节点列表所示。

![A418863_1_En_13_Fig1_HTML.gif](img/A418863_1_En_13_Fig1_HTML.gif)

图 13-1。Listing the Pods and the Number of Containers in the Pods

## 使用多容器 Pod 的应用类型

各种类型的应用可以利用多容器 Pod。一些例子如下:

*   Apache Sqoop 应用利用 CDH Docker 基于映像的容器和 MySQL 数据库 Docker 基于映像的容器将数据从 MySQL 数据库批量传输到 HDFS。
*   Apache Flume 应用利用基于 CDH Docker 映像的容器和基于 Kafka 的容器将数据从 Kafka 源传输到 HDFS。
*   Apache Solr 应用利用基于 Oracle 数据库的容器和 Solr 容器将数据从 Oracle 数据库导入 Solr。
*   一个 Apache Hive 应用使用一个 CDH 容器和一个 MongoDB 容器，通过 MongoDB 存储处理程序创建一个 Hive 表。
*   需要一个 Apache Solr 容器和一个 CDH 容器来将 Solr 数据存储在 HDFS，而不是本地文件系统。

## 设置环境

我们已经使用了从 AMI Ubuntu Server 14.04 LTS (HVM)，SSD 卷类型- ami-d05e75b8 创建的 Amazon EC2 实例来安装以下所需的软件。

*   Docker 引擎（最新版本）
*   Kubernetes（1.01 版）
*   Kubernetes（1.01 版）
*   Docker image `tutum/hello-world`（最新版本）
*   Docker 映像 `postgres`（最新版本）

按照第一章所述安装 Docker、Kubernetes 和 Kubectl。要登录 Ubuntu 实例，可以从亚马逊 EC2 控制台获取公共 IP 地址，如图 13-2 所示。

![A418863_1_En_13_Fig2_HTML.gif](img/A418863_1_En_13_Fig2_HTML.gif)

图 13-2。Obtaining the Public IP Address

SSH 登录到 Ubuntu 实例。

```
ssh -i "docker.pem" ubuntu@52.90.62.35
```

安装 Docker 后，启动 Docker 并验证其状态。

```
sudo service docker start
sudo service docker status
```

如图 13-3 所示，Docker 应被列为“正在运行”。

![A418863_1_En_13_Fig3_HTML.gif](img/A418863_1_En_13_Fig3_HTML.gif)

图 13-3。Starting Docker

## 创建服务

创建一个服务定义文件`hello-postgres-service.yaml`来配置服务端口。我们将配置两个服务端口，一个用于`hello-world`应用，另一个用于`postgres`应用。服务定义文件中的字段在表 13-1 中讨论。

表 13-1。Fields in the Service Definition File

| 田 | 描述 | 价值 |
| --- | --- | --- |
| apiVersion(堆叠版本) |   | 第五颅神经的眼支 |
| 种类 | 定义文件的种类。 | 服务 |
| 元数据 | 服务元数据。 |   |
| 元数据->标签 | 服务标签。该设置转换为标签 app = MultiContainerApp | app:多容器面板 |
| 元数据->名称 | 服务名称。 | 你好-波斯特格里斯 |
| 投机 | 服务规范。 |   |
| 规格->端口 | 服务公开的端口。公开了两个端口，一个用于 hello-world 应用，另一个用于 postgres 应用。 | 名称:hello-world 端口:8080 名称:postgres 端口:5432 |
| 规格->选择器 | 吊舱选择器。服务将流量路由到标签与选择器表达式匹配的 pod。该设置转换为选择器 app = MultiContainerApp | app:多容器面板 |
| 规格->选择器->类型 | 服务类型。 | LoadBalancer(负载均衡器) |

列出了`hello-postgres-service.yaml`:

```
apiVersion: v1
kind: Service
metadata:
  labels:
    app: MultiContainerApp
  name: hello-postgres
spec:
  ports:
    -
      name: hello-world
      port: 8080
    -
      name: postgres
      port: 5432
  selector:
    app: MultiContainerApp
  type: LoadBalancer
```

从定义文件创建服务。

```
kubectl create -f hello-postgres-service.yaml
```

随后列出服务。

```
kubectl get services
```

`hello-postgres`服务被创建并列出，如图 13-4 所示。

![A418863_1_En_13_Fig4_HTML.gif](img/A418863_1_En_13_Fig4_HTML.gif)

图 13-4。Creating a Service from the Definition File

## 描述服务

可以用下面的命令描述`hello-postgres`服务。

```
kubectl describe service hello-postgres
```

服务描述包括名称、命名空间、标签、选择器、类型、IP、端口和端点，如图 13-5 所示。最初，该服务不管理任何 pod，因此没有列出任何端点。

![A418863_1_En_13_Fig5_HTML.gif](img/A418863_1_En_13_Fig5_HTML.gif)

图 13-5。

## 描述服务

## 创建复制容器

为复制控制器创建一个定义文件`hello-postgres-rc.yaml`。将以下（表 13-2）字段添加到定义文件中。

表 13-2。

复制控制器定义文件中的字段

| 字段 | 描述 | 值 |
| --- | --- | --- |
| `apiVersion` | API 版本。 | `v1` |
| `kind` | 定义文件的种类。 | `ReplicationController` |
| `metadata` | 复制控制器元数据。 | |
| `metadata.labels` | 复制控制器标签。 | `app: "MultiContainerApp"` |
| `metadata.name` | 复制控制器的名称。 | `"hello-postgres"` |
| `spec` | 复制控制器规范。 | |
| `spec.replicas` | Pod 副本的数量。 | `1` |
| `spec.selector` | 用于选择要管理的 Pod 的键值对表达式。标签与选择器表达式相同的 Pod 由复制控制器管理。选择器表达式必须与 `spec.template.metadata.labels` 表达式相同。如果没有指定，选择器默认为 `spec.template.metadata.labels` 键值对表达式。 | `app: "MultiContainerApp"` |
| `spec.template` | Pod 模板。 | |
| `spec.template.metadata` | Pod 模板元数据。 | |
| `spec.template.metadata.labels` | Pod 模板标签。如果未指定选择器，则默认为该设置。服务选择器必须与代表 Pod 的服务的 Pod 模板标签相同。服务选择器没有默认为与标签相同的值，我们已经将服务选择器设置为 `app: MultiContainerApp`。 | `app: "MultiContainerApp"` |
| `spec.template.spec` | Pod 模板规范。 | |
| `spec.template.spec.containers` | Pod 模板的容器配置。 | |
| `spec.template.spec.containers.image` | `hello-world` 容器的 Docker 镜像。 | `tutum/hello-world` |
| `spec.template.spec.containers.name` | `hello-world` 容器的容器名。 | `hello-world` |
| `spec.template.spec.containers.ports` | 指定 `hello-world` 容器的容器端口。 | `containerPort: 8080` |
| `spec.template.spec.containers.image` | `postgres` 容器的 Docker 镜像。 | `postgres` |
| `spec.template.spec.containers.name` | `postgres` 容器的容器名称。 | `postgres` |
| `spec.template.spec.containers.ports` | `postgres` 容器的容器端口。 | `containerPort: 5432` |

列出了`hello-postgres-rc.yaml`:

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    app: "MultiContainerApp"
  name: "hello-postgres"
spec:
  replicas: 1
  selector:
    app: "MultiContainerApp"
  template:
    metadata:
      labels:
        app: "MultiContainerApp"
    spec:
      containers:
        -
          image: "tutum/hello-world"
          name: "hello-world"
          ports:
            -
              containerPort: 8080
        -
          image: "postgres"
          name: "postgres"
          ports:
            -
              containerPort: 5432
```

从定义文件创建一个复制控制器。

```bash
kubectl create -f hello-postgres-rc.yaml
```

随后列出复制控制器。

```bash
kubectl get rc
```

如图 13-6 所示，`hello-postgres`复制控制器被创建并列出。

![A418863_1_En_13_Fig6_HTML.gif](img/A418863_1_En_13_Fig6_HTML.gif)

图 13-6。

从定义文件创建复制控制器

## 列出 Pod

要列出 Pod，请运行以下命令。

```bash
kubectl get pods
```

当复制控制器中的`replicas`字段被设置为 1 时，只有一个 Pod 被创建，如图 13-7 所示。“就绪”列列出了 0/2，这表示 Pod 中的两个容器都没有就绪。最初，容器可能被列为未运行和正在创建。几秒钟后运行前面的命令，Pod 状态应该是“正在运行”，就绪状态应该是 2/2，这意味着两个容器中有两个正在运行。

![A418863_1_En_13_Fig7_HTML.gif](img/A418863_1_En_13_Fig7_HTML.gif)

图 13-7。

列出 Pod

## 列出 Docker 容器

要列出已启动的 Docker 容器，请运行以下命令。

```bash
sudo docker ps
```

列出的两个容器，基于`postgres`镜像的容器和基于`tutum/hello-world`镜像的容器，如图 13-8 所示，由复制控制器`hello-postgres`启动。

![A418863_1_En_13_Fig8_HTML.gif](img/A418863_1_En_13_Fig8_HTML.gif)

图 13-8。

列出 Docker 容器

## 创建复制控制器后描述服务

在我们创建复制控制器之前，服务`hello-postgres`没有与任何端点相关联。创建复制控制器和 Pod 后，再次运行以下命令来描述服务。

```bash
kubectl describe service hello-postgres
```

为服务公开的每个端口列出一个端点，如图 13-9 所示。

![A418863_1_En_13_Fig9_HTML.gif](img/A418863_1_En_13_Fig9_HTML.gif)

图 13-9。

描述服务

## 在命令行上调用 Hello World 应用

使用 `curl` 调用服务端点`172.17.0.2`，如下所示。

```bash
curl 172.17.0.2
```

应用生成的 HTML 得到如图 13-10 所示的输出。

![A418863_1_En_13_Fig10_HTML.gif](img/A418863_1_En_13_Fig10_HTML.gif)

图 13-10。

调用服务的端点

## 启动交互式 Shell

要为安装的软件启动一个交互式 Shell，可使用多容器 Pod 的任何一个 Docker 容器，如前面图 13-8 中所列。两个容器访问相同的文件系统和 IP。使用以下命令启动交互式 Shell。

```bash
sudo docker exec -it 2e351a609b5b bash
```

如图 13-11 所示，启动一个交互式 Shell。

![A418863_1_En_13_Fig11_HTML.gif](img/A418863_1_En_13_Fig11_HTML.gif)

图 13-11。

启动交互式 Shell

## 启动 PostgreSQL Shell

要启动名为`psql`的 PostgreSQL 命令 Shell，请在交互式 Shell 中运行以下命令。

```bash
psql postgres
```

启动`psql`并显示`postgres`命令提示符，如图 13-12 所示。

![A418863_1_En_13_Fig12_HTML.gif](img/A418863_1_En_13_Fig12_HTML.gif)

图 13-12。

启动 `psql` Shell

第五章讨论了带有 Kubernetes 的 PostgreSQL。

## 设置端口转发

我们之前调用了服务端点来输出在命令行上使用 `curl` 生成的 HTML，但是 HTML 最好在浏览器中显示。由于 Amazon EC2 实例在默认情况下不提供浏览器，我们需要设置本地机器的端口转发，以便能够在浏览器中访问服务端点。使用以下命令将`172.17.0.2:80`的端口转发设置为`localhost:80`。

```
ssh -i "docker.pem" -f -nNT -L 80:172.17.0.2:80 ubuntu@ec2-52-90-62-35.compute-1.amazonaws.com
```

转发到`localhost`的端口设置如图 13-13 所示。

![A418863_1_En_13_Fig13_HTML.gif](img/A418863_1_En_13_Fig13_HTML.gif)

图 13-13。

Setting Port Forwarding

Amazon EC2 实例的公共 DNS 可以从 Amazon EC2 控制台获得，如图 13-14 所示。

![A418863_1_En_13_Fig14_HTML.gif](img/A418863_1_En_13_Fig14_HTML.gif)

图 13-14。

Obtaining Public DNS

## 在浏览器中打开 Hello World 应用

设置端口转发后，可以在 url 为`http://localhost`的本地机器上的浏览器中打开应用，如图 13-15 所示。除了主机名之外，`HELLO_POSTGRES`监听的两个端口也被列出。

![A418863_1_En_13_Fig15_HTML.gif](img/A418863_1_En_13_Fig15_HTML.gif)

图 13-15。

Invoking the Service Endpoint in a Browser

## 扩展集群

要将群集扩展到 3 个副本或单元，请运行以下命令。

```
kubectl scale rc hello-postgres --replicas=3
```

随后列出 POD。

```
kubectl get pods
```

三个吊舱被列出，如图 13-16 所示。一些 pod 可能没有运行或最初没有准备好。几秒钟后再次运行前面的命令，列出所有状态为“正在运行”且就绪状态为 2/2 的 pod。

![A418863_1_En_13_Fig16_HTML.gif](img/A418863_1_En_13_Fig16_HTML.gif)

图 13-16。

Scaling the Cluster to 3 Replicas

可使用`kubectl describe` pod 命令描述一个 Pod。例如，用下面的命令描述`hello-postgres-jliem` pod。

```
kubectl describe pod hello-postgres-jliem
```

如图 13-17 所示，Pod 描述被列出。

![A418863_1_En_13_Fig17_HTML.gif](img/A418863_1_En_13_Fig17_HTML.gif)

图 13-17。

Describing a Pod

### 列出 Docker 容器

由于每个单元由两个容器组成，将集群扩展到 3 个单元或副本会启动 4 个新容器，两个新单元各有 2 个容器。在扩展集群后，运行以下命令，使用默认输出格式再次列出正在运行的 Docker 容器。

```
sudo docker ps
```

总共列出了 3 个基于`postgres`映像的容器和 3 个基于`tutum/hello-world`映像的容器，如图 13-18 所示。

![A418863_1_En_13_Fig18_HTML.gif](img/A418863_1_En_13_Fig18_HTML.gif)

图 13-18。

Listing the Docker Containers

### 描述扩展后的服务

在扩展集群后再次描述服务。

```
kubectl describe service hello-postgres
```

服务公开的每个端口都与三个端点相关联，因为有 3 个 Pods 正在运行，如图 13-19 所示。

![A418863_1_En_13_Fig19_HTML.gif](img/A418863_1_En_13_Fig19_HTML.gif)

图 13-19。

Describing the Service including the Service Endpoints

### 设置端口转发

为了能够在浏览器中打开应用，我们需要将端口转发设置为 locahost。将端口转发设置为先前未绑定的端口。在之前创建的单个 Pod 的端口转发中，`localhost:80` beind 地址已经用完。要为两个新的 pod 设置端口转发，请使用本地主机上的端口 81 和 82。

```
ssh -i "docker.pem" -f -nNT -L 81:172.17.0.3:80 ubuntu@ec2-52-90-62-35.compute-1.amazonaws.com
ssh -i "docker.pem" -f -nNT -L 82:172.17.0.4:80 ubuntu@ec2-52-90-62-35.compute-1.amazonaws.com
```

前面的命令不产生任何输出，但是端口被转发到`localhost`，如图 13-20 所示。

![A418863_1_En_13_Fig20_HTML.gif](img/A418863_1_En_13_Fig20_HTML.gif)

图 13-20。

Setting Port Forwarding

### 在浏览器中打开 Hello World 应用

该应用可以在每个转发端口的浏览器中打开；比如在`http://localhost:81`打开一个浏览器。应用 HTML 显示如图 13-21 所示。`HELLO_POSTGRES`服务正在监听两个端口 8020 和 5432。

![A418863_1_En_13_Fig21_HTML.gif](img/A418863_1_En_13_Fig21_HTML.gif)

图 13-21。

Invoking a Service Endpoint in a Browser

类似地，用 url `http://localhost:82`在浏览器中打开另一个服务端点。监听同一端口的不同主机名被转发到`localhost`上的不同端口。服务端点 HTML 得到如图 13-22 所示的输出。

![A418863_1_En_13_Fig22_HTML.gif](img/A418863_1_En_13_Fig22_HTML.gif)

图 13-22。

Invoking another Service Endpoint in a Browser

### 从命令行调用 Hello World 应用

对于单个容器 Pod，可以在命令行上调用两个新服务端点中的每一个。例如，用下面的 curl 命令调用`172.17.0.3`端点。

```
curl 172.17.0.3
```

服务端点的 HTML 得到如图 13-23 所示的输出。

![A418863_1_En_13_Fig23_HTML.gif](img/A418863_1_En_13_Fig23_HTML.gif)

图 13-23。

Invoking a Service Endpoint with curl

用下面的 curl 命令调用`172.17.0.4`端点。

```
curl 172.17.0.4
```

服务端点的 HTML 得到如图 13-24 所示的输出。

![A418863_1_En_13_Fig24_HTML.gif](img/A418863_1_En_13_Fig24_HTML.gif)

图 13-24。

Invoking another Service Endpoint with curl

### 删除复制控制器

要删除`hello-postgres`复制控制器，请运行以下命令。

```
kubectl delete rc hello-postgres
```

随后使用以下命令列出 pod。

```
kubectl get pods
```

图 13-25 中没有列出`hello-postgres`复制控制器的吊舱。

![A418863_1_En_13_Fig25_HTML.gif](img/A418863_1_En_13_Fig25_HTML.gif)

图 13-25。

Deleting the Replication Controller

### 删除服务

要删除服务`hello-postgres`,运行以下命令。

```
kubectl delete service hello-postgres
```

随后运行以下命令列出服务。

```
kubectl get services
```

未列出`hello-postgres`服务，如图 13-26 所示。

![A418863_1_En_13_Fig26_HTML.gif](img/A418863_1_En_13_Fig26_HTML.gif)

图 13-26。

Deleting the Service

## 摘要
```

在本章中，我们讨论了在一个 Pod 中使用多个容器。我们讨论了多容器 Pod 的用例，并使用`tutum/hello-world`和`postgres` Docker 映像来创建多容器 Pod。多容器 pod 为每个 Pod 启动多个 Docker 容器，即使 Pod 是原子单位。Pod 中的多个容器共享相同的 IP 地址和文件系统。缩放多容器单元时，将为每个新单元启动多个容器。在下一章，我们将讨论在多节点集群上安装 Kubernetes。