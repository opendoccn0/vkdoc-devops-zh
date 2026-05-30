# 九、使用 Couchbase

Couchbase 是一个基于 JSON 数据模型的分布式 NoSQL 数据库。Couchbase 比 MongoDB 和 Apache Cassandra 都快。Couchbase 提供了一些 MongoDB 和 Cassandra 中没有的特性，比如图形用户界面(GUI)，Couchbase Web 控制台。Couchbase 还提供了命令行工具，比如`couchbase-cli`、`cbbackup`、`cbrestore`和`cbtransfer`。作为一个分布式数据库，Couchbase 可以从 Kubernetes 集群管理器提供的集群管理中获益，这是我们将在本章中讨论的。本章包括以下几节。

*   设置环境

*   以声明方式创建 Couchbase 集群

*   强制创建 Couchbase 集群

## 设置环境

我们在 Amazon EC2 上使用了一个 Ubuntu 实例，它是使用其他章节中使用的相同 AMI 创建的，Ubuntu Server 14.04 LTS (HVM)，SSD 卷类型- `ami-d05e75b8`。如果从 AMI 创建的实例已经存在，则可以使用相同的实例。本章需要以下软件。

*   Docker 引擎(最新版本)

*   Kubernetes(1.01 版)

*   Couchbase 的 Docker 映像(最新版本)

首先，我们需要登录到 Ubuntu 实例。从 Amazon EC2 实例控制台获取 Ubuntu 实例的公共 IP 地址，如图 9-1 所示。

![A418863_1_En_9_Fig1_HTML.gif](img/A418863_1_En_9_Fig1_HTML.gif)

图 9-1。Getting Public IP Address

使用公共 IP 地址登录 Ubuntu 实例。

```
ssh -i "docker.pem" ubuntu@54.172.55.212
```

Ubuntu 实例被登录，如图 9-2 所示。

![A418863_1_En_9_Fig2_HTML.gif](img/A418863_1_En_9_Fig2_HTML.gif)

图 9-2。Logging into Ubuntu Instance on Amazon EC2

启动 Docker 引擎并验证其状态。

```
sudo service docker start
sudo service docker status
```

如图 9-3 所示，Docker 引擎应被列为正在运行。

![A418863_1_En_9_Fig3_HTML.gif](img/A418863_1_En_9_Fig3_HTML.gif)

图 9-3。Starting Docker Engine

列出正在运行的服务。

```
kubectl get services
```

`kubernetes` 服务应被列为正在运行，如图 9-4 所示。

![A418863_1_En_9_Fig4_HTML.gif](img/A418863_1_En_9_Fig4_HTML.gif)

图 9-4。Listing the “kubernetes” Service

列出节点。

```
kubectl get nodes
```

该节点应以“就绪”状态列出，如图 9-5 所示。

![A418863_1_En_9_Fig5_HTML.gif](img/A418863_1_En_9_Fig5_HTML.gif)

图 9-5。Listing the Single Node

## 以声明方式创建 Couchbase 集群

在下面的小节中，我们将使用定义文件创建一个 Couchbase Pod、一个复制控制器和一个服务。

### 创建 Pod

Pod 定义文件用于创建单个 Pod。一个 Pod 可以有 0 个或多个容器配置。创建一个定义文件`couchbase.yaml`。将以下(表 9-1 )字段添加到定义文件中。

表 9-1。Pod Definition File Fields

| 字段 | 描述 | 价值 |
| --- | --- | --- |
| `apiVersion` | 堆叠版本 | `v1` |
| `kind` | 定义文件的种类。 | `Pod` |
| `metadata` | Pod 元数据。 | |
| `metadata->labels` | POD 标签。服务选择器利用标签来选择要管理的 pod。 | `app: couchbaseApp` |
| `metadata->name` | Pod 名称。 | `couchbase` |
| `spec` | Pod 规格。 | |
| `spec->containers` | POD 里的容器。 | |
| `spec->containers->image` | 容器映像。对于 Couchbase 服务器，映像是“couchbase” | `couchbase` |
| `spec->containers->name` | 容器名称。 | `couchbase` |
| `spec->containers->ports` | 容器港口。 | |
| `spec->containers->ports->containerPort` | Couchbase 服务器的容器端口。 | `8091` |

列出`couchbase.yaml`定义文件。

```
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: couchbaseApp
  name: couchbase
spec:
  containers:
    -
      image: couchbase
      name: couchbase
      ports:
        -
          containerPort: 8091
```

可以在 `vi` 编辑器中创建`couchbase.yaml`文件，并用`:wq`命令保存，如图 9-6 所示。

![A418863_1_En_9_Fig6_HTML.gif](img/A418863_1_En_9_Fig6_HTML.gif)

图 9-6。Pod Definition file couchbase.yaml in vi Editor

运行以下命令从定义文件创建一个 Pod。

```
kubectl create -f couchbase.yaml
```

如图 9-7 中的“Pod/couch base”输出所示，创建一个 Pod。

![A418863_1_En_9_Fig7_HTML.gif](img/A418863_1_En_9_Fig7_HTML.gif)

图 9-7。Creating a Pod from the Definition File

随后列出 POD。

```
kubectl get pods
```

名为“couchbase”的 Pod 被列出，如图 9-7 所示。最初，状态可以不同于“正在运行”,并且就绪列可以是未就绪的；`1/1` 处于就绪状态，`0/1` 未就绪。

几秒钟后再次运行以下命令。

```
kubectl get pods
```

如图 9-8 所示`couchbase`吊舱被列为“运行中”和就绪-> `1/1`。

![A418863_1_En_9_Fig8_HTML.gif](img/A418863_1_En_9_Fig8_HTML.gif)

图 9-8。Listing the couchbase Pod

### 创建服务

在本节中，我们将使用服务定义文件创建一个服务。创建一个`couchbase-service.yaml`文件，并将以下(表 9-2 )字段添加到文件中。

表 9-2。Service Definition File couchbase-service.yaml

| 字段 | 描述 | 价值 |
| --- | --- | --- |
| `apiVersion` | 堆叠版本 | `v1` |
| `kind` | 定义文件的种类。 | `Service` |
| `metadata` | 服务元数据。 | |
| `metadata->labels` | 服务标签。 | `app: couchbaseApp` |
| `metadata->name` | 服务名称。 | `couchbase` |
| `spec` | 服务规范。 | |
| `spec->ports` | 服务公开的端口。 | |
| `spec->ports->port` | 服务公开的端口。 | `8091` |
| `spec->ports->targetPort` | 服务的目标端口，可以是端口号或后端端口的名称。目标端口设置增加了灵活性，因为端口号可以修改，而端口名称保持不变。 | `8091` |


| 规格->选择器 | Pod 选择器，可以是一个或多个标签键:值表达式/标签。选择器中的所有 key:value 表达式必须与服务要选择的 Pod 的标签相匹配。Pod 可以有额外的标签，但必须在服务选择的选择器中包含标签。服务将流量路由到标签与选择器表达式匹配的 pod。在示例服务定义文件中仅使用了一个选择器表达式。如果选择器为空，则选择所有窗格。`app: couchbaseApp` 设置默认为选择器 `app = couchbaseApp`。 | `app:couch app` |

| 规格->选择器->类型 | 服务类型。 | `LoadBalancer`(负载均衡器) |

`couchbase-service.yaml`已列出。

```
apiVersion: v1
kind: Service
metadata:
  labels:
    app: couchbaseApp
  name: couchbase
spec:
  ports:
    -
      port: 8091
      targetPort: 8091
  selector:
    app: couchbaseApp
  type: LoadBalancer
```

使用以下命令从定义文件创建服务。

```
kubectl create -f couchbase-service.yaml
```

随后列出正在运行的服务。

```
kubectl get services
```

如图 9-9 所示的“services/couchbase”输出表明`couchbase`服务已经被创建。“couchbase”服务被列出，如图 9-9 所示。

![A418863_1_En_9_Fig9_HTML.gif](img/A418863_1_En_9_Fig9_HTML.gif)

图 9-9。

Listing the couchbase Service

使用以下命令列出服务端点。

```
kubectl get endpoints
```

`couchbase`服务的服务端点如图 9-10 所示。

![A418863_1_En_9_Fig10_HTML.gif](img/A418863_1_En_9_Fig10_HTML.gif)

图 9-10。

Listing the Endpoints

### 创建复制控制器

在本节中，我们将使用一个定义文件创建一个复制控制器。创建一个`couchbase-rc.yaml`文件，并将以下(表 9-3 )字段添加到文件中。

表 9-3。

Definition File for Replication Controller

<colgroup><col> <col> <col> <col></colgroup>

| 田 | 描述 | 价值 | 必填字段(包括默认设置) |

| --- | --- | --- | --- |

| `apiVersion`(堆叠版本) |   | 第五颅神经的眼支 | 是 |

| 种类 | 定义文件的种类。 | 复制控制器 | 是 |

| 元数据 | 复制控制器元数据。 |   | 是 |

| 元数据->标签 | 复制控制器标签。 | `app:couch app` | 不 |

| 元数据->名称 | 复制控制器的名称。 | 美洲狮号 | 是 |

| 投机 | 复制控制器规范。 |   | 是 |

| 规格->副本 | Pod 副本的数量。默认为 1 个副本。 | Two | 是 |

| 规格->选择器 | 一个或多个 key:value 表达式，用于选择要管理的窗格。包含具有与选择器表达式相同的表达式的标签的窗格由复制控制器管理。Pod 可以包括附加标签，但必须包括由复制控制器管理的选择器中的标签。如果未指定，选择器默认为规范->模板->元数据->标签键:值表达式。`app` 的一个设置:`couchbaseApp` 翻译成选择器 `app = couchbaseApp`。 | `app:couch app` | 是 |

| 规格->模板 | Pod 模板。 |   | 是 |

| 规格->模板->元数据 | Pod 模板元数据。 |   | 是 |

| 规格->模板->元数据->标签 | Pod 模板标签。 | `app:couch app` | 是 |

| 规格->模板->规格 | Pod 模板规范。 |   | 是 |

| 规格->模板->规格->容器 | Pod 模板的容器配置。 |   | 是 |

| 规格->模板->规格->容器->映像 | Docker 的形象。 | 美洲狮号 | 是 |

| 规格->模板->规格->容器->名称 | 容器名称。 | 美洲狮号 | 是 |

| 规格->模板->规格->容器->端口 | 容器港口。 |   | 不 |

| 规格->模板->规格->容器->端口->容器端口 | 容器港口。 | Eight thousand and ninety-one | 不 |

`couchbase-rc.yaml`已列出。

```
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    app: couchbaseApp
  name: couchbase
spec:
  replicas: 2
  selector:
    app: couchbaseApp
  template:
    metadata:
      labels:
        app: couchbaseApp
    spec:
      containers:
        -
          image: couchbase
          name: couchbase
          ports:
          -
            containerPort: 8091
```

可以在 vi 编辑器中创建`couchbase-rc.yaml`，如图 9-11 所示。

![A418863_1_En_9_Fig11_HTML.gif](img/A418863_1_En_9_Fig11_HTML.gif)

图 9-11。

Replication Controller Definition File couchbase-rc.yaml in vi Editor

使用以下命令创建复制控制器。

```
kubectl create -f couchbase-rc.yaml
```

随后，列出复制控制器。

```
kubectl get rc
```

如图 9-12 所示的“replication controllers/couchbase”的输出表明“couch base”复制控制器已经被创建。第二个命令列出了“couchbase”复制控制器。副本列为 2，但这并不意味着复制控制器创建了两个新副本。复制控制器基于匹配 Pod 标签的选择器表达式来管理 Pod。如果具有匹配标签的某个其他 Pod 已经在运行，它将计入副本设置。

![A418863_1_En_9_Fig12_HTML.gif](img/A418863_1_En_9_Fig12_HTML.gif)

图 9-12。

Creating and listing a Replication Controller from the Definition File

### 列出 POD

要列出窗格，请运行以下命令。

```
kubectl get pods
```

如图 9-13 所示，列出了两个 Pod，其中一个 Pod 是之前使用 Pod 定义文件创建的 Pod。Pod 定义文件中的标签是 `app:"couch base app"`，这也是复制控制器的选择器表达式。表达式 `app:"couch base app"` 翻译成 `app= couchbaseApp`。因此，当创建副本设置为 2 的复制控制器时，仅创建一个新的 Pod。

![A418863_1_En_9_Fig13_HTML.gif](img/A418863_1_En_9_Fig13_HTML.gif)

图 9-13。

Listing the Pods for Couchbase Server

### 列出日志

要列出一个 Pod 的日志，运行`kubectl logs`命令。pod 名称可以从前面的 pod 列表中复制。

```
kubectl logs couchbase-0hglx
```

输出如图 9-14 所示。输出表明 WEB UI 在`http://<ip>:8091`可用。

![A418863_1_En_9_Fig14_HTML.gif](img/A418863_1_En_9_Fig14_HTML.gif)

图 9-14。

Listing Pod Logs

### 描述服务

要描述`couchbase`服务，请运行以下命令。

```
kubectl describe svc couchbase
```

服务名、名称空间、标签、选择器、类型、IP、端口、节点端口和端点被列出，如图 9-15 所示。将`selector`列为`app=couchbaseApp`。


![A418863_1_En_9_Fig15_HTML.gif](img/A418863_1_En_9_Fig15_HTML.gif)

图 9-15。

Describing the Service for Couchbase

### 列出端点

再次列出端点。

```
kubectl get endpoints
```

之前列出端点时，因为只有一个 Pod 在运行，所以只列出了一个端点。两个吊舱运行时，两个端点被列出，如图 9-16 所示。

![A418863_1_En_9_Fig16_HTML.gif](img/A418863_1_En_9_Fig16_HTML.gif)

图 9-16。

Listing the Endpoints for Couchbase

### 设置端口转发

当我们列出 Couchbase Pod 的日志时，调用 web 控制台的 URL 被列为`http://<ip>:8091`。`<ip>`是 Pod 的服务端点。上一节列出了两个服务端点。例如，在主机浏览器上调用`http://172.17.0.2:8091`将打开 web 控制台。默认情况下，Amazon EC2 Ubuntu 实例不会安装 web 浏览器。或者，我们将端口转发设置到本地机器，并从本地机器上的浏览器打开 web 控制台，这需要有一个可用的浏览器。要设置端口转发，我们需要知道运行 Kubernetes 的 Amazon EC2 实例的公共 DNS。公共 DNS 可以从亚马逊 EC2 控制台获得，如图 9-17 所示。

![A418863_1_En_9_Fig17_HTML.gif](img/A418863_1_En_9_Fig17_HTML.gif)

图 9-17。

Obtaining the Public DNS

本地计算机上要转发到的端口必须是打开的，并且尚未绑定。例如，使用以下命令将一个端点绑定到`localhost`上的端口 8093，将另一个端点绑定到`localhost`上的端口 8094。

```
ssh -i "docker.pem" -f -nNT -L 8093:172.17.0.3:8091 ubuntu@ec2-54-172-55-212.compute-1.amazonaws.com
ssh -i "docker.pem" -f -nNT -L 8094:172.17.0.2:8091 ubuntu@ec2-54-172-55-212.compute-1.amazonaws.com
```

从服务端点到`localhost`端口的端口转发如图 9-18 所示。

![A418863_1_En_9_Fig18_HTML.gif](img/A418863_1_En_9_Fig18_HTML.gif)

图 9-18。

Setting Port Forwarding to localhost:8093 and localhost:8094

### 登录 Couchbase Web 控制台

本地机器上有两个端口可用于打开 Couchbase web 控制台，8093 和 8094。这两种方法中的一种或两种都可以用来打开 Couchbase web 控制台。例如，在网络浏览器中打开 URL `http://localhost:8093`。如图 9-19 所示，治疗床控制台打开。点击设置来设置 Couchbase 服务器。

![A418863_1_En_9_Fig19_HTML.gif](img/A418863_1_En_9_Fig19_HTML.gif)

图 9-19。

Setting Up Couchbase Server

### 配置 Couchbase 服务器

在这一节中，我们将配置 Couchbase 服务器，这与使用 Kubernetes 没有直接关系，但为了完整起见会进行讨论。当点击设置按钮时，显示配置服务器窗口，如图 9-20 所示。

![A418863_1_En_9_Fig20_HTML.gif](img/A418863_1_En_9_Fig20_HTML.gif)

图 9-20。

Configuring Server Disk Storage, Hostname

保留默认设置，向下滚动选择 Start a new cluster。如果没有足够的 RAM 可用，可能必须降低 RAM 设置。点击下一步，如图 9-21 所示。

![A418863_1_En_9_Fig21_HTML.gif](img/A418863_1_En_9_Fig21_HTML.gif)

图 9-21。

Starting New Cluster

列出了一些样本桶，但不要求选择样本桶。点击下一步，如图 9-22 所示。

![A418863_1_En_9_Fig22_HTML.gif](img/A418863_1_En_9_Fig22_HTML.gif)

图 9-22。

Sample Buckets are not required to be selected

创建默认存储桶设置包括存储桶类型，它应该是 Couchbase，如图 9-23 所示。应通过“启用”复选框启用副本。

![A418863_1_En_9_Fig23_HTML.gif](img/A418863_1_En_9_Fig23_HTML.gif)

图 9-23。

Configuring Default Bucket

向下滚动，使用“启用”复选框启用冲洗模式。点击下一步，如图 9-24 所示。

![A418863_1_En_9_Fig24_HTML.gif](img/A418863_1_En_9_Fig24_HTML.gif)

图 9-24。

Enabling Flush Mode and completing Server Configuration

接下来，接受如图 9-25 所示的条款和条件，并点击下一步。

![A418863_1_En_9_Fig25_HTML.gif](img/A418863_1_En_9_Fig25_HTML.gif)

图 9-25。

Accepting Terms and Conditions

如图 9-26 所示，为确保服务器安全，指定一个密码，并在验证密码字段中指定相同的密码。

![A418863_1_En_9_Fig26_HTML.gif](img/A418863_1_En_9_Fig26_HTML.gif)

图 9-26。

Securing the Server with Username and Password

Couchbase 服务器得到配置。选择“服务器节点”页签，列出服务器节点名称，如图 9-27 所示。服务器节点名称是服务端点之一。

![A418863_1_En_9_Fig27_HTML.gif](img/A418863_1_En_9_Fig27_HTML.gif)

图 9-27。

Server Node Name is the same as a Service Endpoint

### 添加文档

接下来，我们将向 Couchbase 服务器添加一些文档。选择数据桶选项卡，如图 9-28 所示。

![A418863_1_En_9_Fig28_HTML.gif](img/A418863_1_En_9_Fig28_HTML.gif)

图 9-28。

Selecting Data Buckets Tab

默认存储桶被列出，如图 9-29 所示。点击文档。

![A418863_1_En_9_Fig29_HTML.gif](img/A418863_1_En_9_Fig29_HTML.gif)

图 9-29。

Clicking on Documents Button for the default Bucket

最初，“默认”铲斗是空的，如图 9-30 所示。

![A418863_1_En_9_Fig30_HTML.gif](img/A418863_1_En_9_Fig30_HTML.gif)

图 9-30。

Initially no Documents are present in the default Data Bucket

点击创建文档，添加一个文档，如图 9-31 所示。

![A418863_1_En_9_Fig31_HTML.gif](img/A418863_1_En_9_Fig31_HTML.gif)

图 9-31。

Clicking on Create Document

在创建文档对话框中指定一个文档 Id 并点击创建，如图 9-32 所示。

![A418863_1_En_9_Fig32_HTML.gif](img/A418863_1_En_9_Fig32_HTML.gif)

图 9-32。

Specifying Document ID

添加一个带有默认字段的新 JSON 文档，如图 9-33 所示。

![A418863_1_En_9_Fig33_HTML.gif](img/A418863_1_En_9_Fig33_HTML.gif)

图 9-33。

The catalog1 Document gets created with Default Fields

将下面的 JSON 文档复制粘贴到`catalog1`文档中。

```
{
  "journal": "Oracle Magazine",
  "publisher": "Oracle Publishing",
  "edition": "November-December 2013",
  "title": "Quintessential and Collaborative",
  "author": "Tom Haunert"
}
```

点击保存更新`catalog1`文件，如图 9-34 所示。

![A418863_1_En_9_Fig34_HTML.gif](img/A418863_1_En_9_Fig34_HTML.gif)

图 9-34。Saving a JSON Document

如图 9-35 所示，当选择“默认”存储桶的文档链接时，`catalog1`文档被保存并被列出。

![A418863_1_En_9_Fig35_HTML.gif](img/A418863_1_En_9_Fig35_HTML.gif)

图 9-35。The catalog1 Document in default Bucket

类似地，添加文档 ID 为`catalog2`的另一个文档，并将下面的清单复制并粘贴到该文档中。

```
{
"journal": "Oracle Magazine",
"publisher": "Oracle Publishing",
"edition": "November December 2013",
"title": "Engineering as a Service",
"author": "David A. Kelly",
}
```

`catalog2`文件如图 9-36 所示。

![A418863_1_En_9_Fig36_HTML.gif](img/A418863_1_En_9_Fig36_HTML.gif)

图 9-36。Adding another Document catalog2

如图 9-37 所示，“默认”存储桶的文档链接链接添加的两个文档。

![A418863_1_En_9_Fig37_HTML.gif](img/A418863_1_En_9_Fig37_HTML.gif)

图 9-37。Listing the two Documents in the default Bucket

### 启动交互式 Shell

接下来，我们将启动一个交互式 bash shell 来从命令行访问 Couchbase 服务器。根据 Docker 映像“couchbase”获取其中一个 Docker 容器的容器 id，如图 9-38 所示。

![A418863_1_En_9_Fig38_HTML.gif](img/A418863_1_En_9_Fig38_HTML.gif)

图 9-38。Obtaining the Container Id

使用容器 id，启动一个交互式 shell。

```
sudo docker exec -it e1b2fe2f24bd bash
```

如图 9-39 所示，启动一个交互式外壳。

![A418863_1_En_9_Fig39_HTML.gif](img/A418863_1_En_9_Fig39_HTML.gif)

图 9-39。Starting an Interactive Shell

### 使用 cbtransfer 工具

从交互式外壳中，可以运行命令行工具来访问 Couchbase 服务器。例如，运行`cbtransfer`工具，该工具用于在集群之间和文件之间传输数据，将服务器`http://172.17.0.3:8091`的默认存储桶中的文档输出到`stdout`。

```
cbtransfer http://172.17.0.3:8091/ stdout:
```

从 web 控制台添加的两个文档得到如图 9-40 所示的输出。

![A418863_1_En_9_Fig40_HTML.gif](img/A418863_1_En_9_Fig40_HTML.gif)

图 9-40。Using the cbtransfer Tool

在下一节中，我们将在命令行上强制使用 Kubernetes 创建一个 Couchbase 集群。因为我们将使用相同的复制控制器名称和服务名称，所以删除复制控制器“couchbase”并删除名为“couchbase”的服务。

```
kubectl delete rc couchbase
kubectl delete svc couchbase
```

## 强制创建 Couchbase 集群

在下面的小节中，我们将在命令行上创建一个 Couchbase 集群。

### 创建复制控制器

使用 Docker 映像“couchbase”创建一个名为“couchbase”的复制控制器，带有两个副本和容器端口 as 8091，使用以下命令。

```
kubectl run couchbase --image=couchbase --replicas=2 --port=8091
```

复制控制器的创建如图 9-41 所示。默认的选择器是“run=couchbase”，这意味着带有标签“run=couchbase”的 pod 应该由复制控制器来管理。Pod 标签被设置为“run=couchbase”。

![A418863_1_En_9_Fig41_HTML.gif](img/A418863_1_En_9_Fig41_HTML.gif)

图 9-41。Creating a Replication Controller Imperatively

使用以下命令列出复制控制器。

```
kubectl get rc
```

`couchbase`复制控制器列表如图 9-42 所示。

![A418863_1_En_9_Fig42_HTML.gif](img/A418863_1_En_9_Fig42_HTML.gif)

图 9-42。Listing the Replication Controllers

### 列出 POD

要列出窗格，请运行以下命令。

```
kubectl get pods
```

如图 9-43 所示，两个吊舱被列出。

![A418863_1_En_9_Fig43_HTML.gif](img/A418863_1_En_9_Fig43_HTML.gif)

图 9-43。Listing the Pods

要描述任何特定的 Pod，运行`kubectl describe` pod 命令，例如，Pod `couchbase-rd44o`用以下命令描述。

```
kubectl describe pod couchbase-rd44o
```

吊舱细节得到如图 9-44 所示的输出。Pod 标签列为`run=couchbase`。

![A418863_1_En_9_Fig44_HTML.gif](img/A418863_1_En_9_Fig44_HTML.gif)

图 9-44。Describing a Pod

### 创建服务

要从在端口 8091 公开的复制控制器创建服务，请运行以下命令，该命令还指定了服务类型。

```
kubectl expose rc couchbase --port=8091 --type=LoadBalancer
```

随后列出服务。

```
kubectl get services
```

`couchbase`服务被创建并列出，如图 9-45 所示。

![A418863_1_En_9_Fig45_HTML.gif](img/A418863_1_En_9_Fig45_HTML.gif)

图 9-45。Creating a Service for Couchbase Imperatively

要描述`couchbase`服务，请运行以下命令。

```
kubectl describe svc couchbase
```

服务名称、名称空间、标签、选择器、类型、Ip、端口、节点端口和端点会被列出，如图 9-46 所示。因为服务管理两个 pod，所以列出了两个端点。

![A418863_1_En_9_Fig46_HTML.gif](img/A418863_1_En_9_Fig46_HTML.gif)

图 9-46。Describing a Service

### 扩展集群

使用 Kubernetes 集群管理器可以扩大或缩小 Couchbase 集群。例如，要将名为“couchbase”的复制控制器缩减为 1 个副本，运行下面的`kubectl scale`命令。

```
kubectl scale rc couchbase --replicas=1
```

“scaled”输出表示 rc 已被缩放。但是“缩放”输出并不总是意味着缩放数量的副本正在运行并准备就绪。运行以下命令列出窗格。

```
kubectl get pods
```

如图 9-47 所示，列出一个床座箱。

![A418863_1_En_9_Fig47_HTML.gif](img/A418863_1_En_9_Fig47_HTML.gif)

图 9-47。
```

# Scaling Down the Couchbase Cluster to a Single Pod

运行以下命令列出复制控制器，如图 9-48 所示`couchbase` rc 与副本一起列为 1。

![A418863_1_En_9_Fig48_HTML.gif](img/A418863_1_En_9_Fig48_HTML.gif)

图 9-48。

## Scaling Up the Couchbase Cluster

```
kubectl get rc
```

要将 rc 缩放回 2 个 pod，请运行以下命令。

```
kubectl scale rc couchbase --replicas=2
```

随后列出 POD。

```
kubectl get pods
```

最初，要添加的新 Pod 可能未运行或未就绪，但几秒钟后，两个 Pod 会被列为运行和就绪，如图 9-48 所示。

### 保持复制级别

复制控制器的主要目的是将副本的数量保持在配置的水平。在`couchbase` rc 中配置了 2 个副本的情况下，pod 的数量保持在 2。例如，删除其中一个窗格。

```
kubectl delete pod couchbase-4z3hx
```

一个单元被删除，但单元总数为 1，低于配置的副本数。因此，复制控制器启动一个新的副本。随后列出 POD。

```
kubectl get pods
```

最初，新的 Pod 可能没有运行和/或没有准备好，但几秒钟后，两个 Pod 正在运行并准备好，如图 9-49 所示。

![A418863_1_En_9_Fig49_HTML.gif](img/A418863_1_En_9_Fig49_HTML.gif)

图 9-49。

Running the `kubectl get pods` Command Multiple Times until all Pods are Running and Ready

描述`couchbase`服务。

```
kubectl describe svc couchbase
```

列出两个端点，如图 9-50 所示。

![A418863_1_En_9_Fig50_HTML.gif](img/A418863_1_En_9_Fig50_HTML.gif)

图 9-50。

Describing the `couchbase` Service

### 设置端口转发

将服务端点的端口转发设置为一个`localhost`端口，例如端口 8095，如前所述。

```
ssh -i "docker.pem" -f -nNT -L 8095:172.17.0.2:8091 ubuntu@ec2-52-91-80-177.compute-1.amazonaws.com
```

前面的命令不产生任何输出，如图 9-51 所示。

![A418863_1_En_9_Fig51_HTML.gif](img/A418863_1_En_9_Fig51_HTML.gif)

图 9-51。

Setting Port Forwarding

### 登录 Couchbase 管理控制台

使用`localhost`上的转发端口登录 Couchbase Web 控制台。

```
http://localhost:8095/index.html
```

Couchbase Web 控制台显示如图 9-52 所示。

![A418863_1_En_9_Fig52_HTML.gif](img/A418863_1_En_9_Fig52_HTML.gif)

图 9-52。

Displaying the Couchbase Console

## 摘要

在本章中，我们使用 Kubernetes 集群管理器创建了一个 Couchbase 集群。我们讨论了声明式和命令式方法。声明性方法利用定义文件，命令性方法利用命令行配置参数。我们演示了使用端口转发从本地主机浏览器访问 Couchbase Web 控制台。我们还在运行 Couchbase server 的 Docker 容器的交互式 shell 中使用了 `cbtransfer` 工具。Docker 映像“couchbase”用于创建一个 Couchbase 服务器。在下一章中，我们将讨论在 Apache Hadoop 集群中使用 Kubernetes 集群管理器。