# 十一、使用 Apache Solr

Apache Solr 是一个基于 Apache Lucene 的企业搜索平台，提供诸如全文搜索、近实时索引和数据库集成等功能。Apache Solr 在 servlet 容器中作为全文搜索服务器运行，缺省情况下是 Jetty，它包含在 Solr 安装中。在本章中，我们将讨论在 Apache Solr 中使用 Kubernetes 集群管理器。我们将只使用利用定义文件的声明性方法来创建和管理 Solr 集群。本章包括以下几节。

*   设置环境
*   创建服务
*   列出服务端点
*   描述服务
*   创建复制控制器
*   列出 POD
*   描述一个 Pod
*   列出日志
*   启动交互式 Shell
*   创建 Solr 核心
*   添加文档
*   使用 REST 客户端在命令行上访问 Solr
*   设置端口转发
*   在管理控制台中访问 Solr
*   扩展集群

## 设置环境

本章需要以下软件。

*   Docker 引擎(最新版本)
*   Kubernetes(1.01 版)
*   Apache Solr 的 Docker 映像(最新版本)

我们在其他章节中使用了相同的 Amazon EC2 实例 AMI。从本地机器 SSH 登录到 Ubuntu 实例。

```
ssh -i "docker.pem" ubuntu@54.152.82.142
```

按照第一章所述安装所需软件。启动 Docker 并验证其状态。

```
sudo service docker start
sudo service docker status
```

如图 11-1 所示 Docker 机应该正在运行。

![A418863_1_En_11_Fig1_HTML.gif](img/A418863_1_En_11_Fig1_HTML.gif)

图 11-1。Starting Docker and Verifying Status

列出服务。

```
kubectl get services
```

如图 11-2 所示，Kubernetes 服务应该正在运行。

![A418863_1_En_11_Fig2_HTML.gif](img/A418863_1_En_11_Fig2_HTML.gif)

图 11-2。Listing the “kubernetes” Service

要列出节点，请运行以下命令。

```
kubectl get nodes
```

`127.0.0.1` 节点被列出，如图 11-3 所示。

![A418863_1_En_11_Fig3_HTML.gif](img/A418863_1_En_11_Fig3_HTML.gif)

图 11-3。Listing a Single Node

使用以下命令列出端点。

```
kubectl get endpoints
```

最初只列出了 `kubernetes` 的终点，如图 11-4 所示。

![A418863_1_En_11_Fig4_HTML.gif](img/A418863_1_En_11_Fig4_HTML.gif)

图 11-4。Listing “kubernetes” Endpoint

## 创建服务

创建一个定义文件 `solr-service.yaml` 并将以下(表 11-1 )字段添加到定义文件中。

表 11-1。Service Definition File for Apache Solr

| 字段 | 描述 | 价值 |
| --- | --- | --- |
| `apiVersion` | 堆叠版本 | `v1` |
| `kind` | 定义文件的种类。 | `Service` |
| `metadata` | 服务元数据。 | |
| `metadata->labels` | 服务标签。不需要。 | `app: solrApp` |
| `metadata->name` | 服务名称。必选。 | `solr-service` |
| `spec` | 服务规范。 | |
| `spec->ports` | 服务公开的端口。 | |
| `spec->ports->port` | 服务公开的端口。 | `8983` |
| `spec->ports->targetPort` | 目标端口。 | `8983` |
| `spec->selector` | 吊舱选择器。服务将流量路由到标签与选择器表达式匹配的 pod。 | `app: solrApp` |

`solr-service.yaml` 已列出。

```
apiVersion: v1
kind: Service
metadata:
  labels:
    app: solrApp
  name: solr-service
spec:
  ports:
    -
      port: 8983
      targetPort: 8983
  selector:
    app: solrApp
```

`solr-service.yaml` 可以在 `vi` 编辑器中编辑，并用 `:wq` 保存，如图 11-5 所示。

![A418863_1_En_11_Fig5_HTML.gif](img/A418863_1_En_11_Fig5_HTML.gif)

图 11-5。Service Definition File in vi Editor

使用以下命令从定义文件创建服务。

```
kubectl create -f solr-service.yaml
```

随后列出服务。

```
kubectl get services
```

如图 11-6 所示的“服务/solr-service”输出表明服务已经创建。随后 `solr-service` 被列出。服务有标签 `app=solrApp` 和选择器 `app=solrApp`。

![A418863_1_En_11_Fig6_HTML.gif](img/A418863_1_En_11_Fig6_HTML.gif)

图 11-6。Creating a Service from Definition File

## 列出服务端点

要列出端点，请运行以下命令。

```
kubectl get endpoints
```

由于 `solr-service` 最初没有管理任何 pod，因此没有列出端点，如图 11-7 所示。

![A418863_1_En_11_Fig7_HTML.gif](img/A418863_1_En_11_Fig7_HTML.gif)

图 11-7。Listing the Endpoint for the Solr Service

## 描述服务

要描述 `solr-service`，运行以下命令。

```
kubectl describe service solr-service
```

服务名称、名称空间、标签、选择器、类型、IP、端口、端点和事件被列出，如图 11-8 所示。

![A418863_1_En_11_Fig8_HTML.gif](img/A418863_1_En_11_Fig8_HTML.gif)

图 11-8。Describing the Apache Solr Service

## 创建复制控制器

为复制控制器创建一个定义文件 `solr-rc.yaml`，并将以下(表 11-2 )字段添加到定义文件中。

表 11-2。Replication Controller Definition File Fields

| 字段 | 描述 | 价值 |
| --- | --- | --- |
| `apiVersion` | 堆叠版本 | `v1` |
| `kind` | 定义文件的种类。 | `ReplicationController` |
| `metadata` | 复制控制器元数据。 | |
| `metadata->labels` | 复制控制器标签。 | `app: solrApp` |
| `metadata->name` | 复制控制器的名称。 | `solr-rc` |
| `spec` | 复制控制器规范。 | |
| `spec->replicas` | Pod 副本的数量。 | `2` |
| `spec->selector` | key:用于选择要管理的窗格的值表达式。标签与选择器表达式相同的窗格由复制控制器管理。对于单个标签/选择器表达式窗格/复制控制器组合，选择器表达式必须与 `spec->template->metadata->labels` 表达式相同。选择器默认为 `spec->template->metadata` 未指定标签。`app: solrApp` 设置转换为 `app=solrApp`。 | `app: solrApp` |
| `spec->template` | Pod 模板。 | |
| `spec->template->metadata` | Pod 模板元数据。 | |
| `spec->template->metadata->labels` | Pod 模板标签。 | `app: solrApp` |
| `spec->template->spec` | Pod 模板规范。 | |

# Kubernetes 中的 Solr 部署

## Pod 模板的容器配置

| 规格->模板->规格->容器 | Pod 模板的容器配置。 |   |
| --- | --- | --- |
| 规格->模板->规格->容器->映像 | Docker 的形象。 | 使用 |
| 规格->模板->规格->容器->名称 | 容器名称。 | 使用 |
| 规格->模板->规格->容器->端口 | 容器港口。 |   |
| 规格->模板->规格->容器->端口->容器端口 | Solr 服务器的容器端口。 | Eight thousand nine hundred and eighty-three |
| 规格->模板->规格->容器->端口->名称 | Solr 端口名称。 | 索拉普 |

`solr-rc.yaml`已列出。

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    app: solrApp
  name: solr-rc
spec:
  replicas: 2
  selector:
    app: solrApp
  template:
    metadata:
      labels:
        app: solrApp
    spec:
      containers:
        -
          image: solr
          name: solr
          ports:
            -
              containerPort: 8983
              name: solrApp
```

可以在 `vi` 编辑器中创建并保存`solr-rc.yaml`定义文件，如图 11-9 所示。

![A418863_1_En_11_Fig9_HTML.gif](img/A418863_1_En_11_Fig9_HTML.gif)

图 11-9。Replication Controller Definition File in vi Editor

运行以下命令，从定义文件创建复制控制器。

```bash
kubectl create -f solr-rc.yaml
```

`solr-rc`复制控制器被创建，如图 11-10 所示。随后列出复制控制器。

![A418863_1_En_11_Fig10_HTML.gif](img/A418863_1_En_11_Fig10_HTML.gif)

图 11-10。Creating a Replication Controller from Definition File

```bash
kubectl get rc
```

`solr-rc`复制控制器列表如图 11-10 所示。

## 列出 POD

使用以下命令列出 pod。

```bash
kubectl get pods
```

由复制控制器创建的两个 pod 被列出，如图 11-11 所示。最初，一些 pod 可能没有运行，也没有准备好。

![A418863_1_En_11_Fig11_HTML.gif](img/A418863_1_En_11_Fig11_HTML.gif)

图 11-11。Listing the Pods, all of them not yet Ready

几秒钟后再次运行相同的命令，再次列出 pod。

```bash
kubectl get pods
```

如图 11-12 所示，pod 应列出状态“运行”和就绪状态 1/1。

![A418863_1_En_11_Fig12_HTML.gif](img/A418863_1_En_11_Fig12_HTML.gif)

图 11-12。Listing the Pods as Ready

要描述`solr-service`,运行以下命令。

```bash
kubectl describe svc solr-service
```

服务描述被列出，如图 11-13 所示。还列出了两个 pod 的服务端点。服务在其端点被访问。如前所述，在创建复制控制器之前，没有列出服务端点，如图 11-8 所示。

![A418863_1_En_11_Fig13_HTML.gif](img/A418863_1_En_11_Fig13_HTML.gif)

图 11-13。Describing the Solr Service including the Service Endpoints

端点也可以单独列出。

```bash
kubectl get endpoints
```

端点列表如图 11-14 所示。

![A418863_1_En_11_Fig14_HTML.gif](img/A418863_1_En_11_Fig14_HTML.gif)

图 11-14。Listing the Endpoints for Solr Service

## 描述复制控制器

要描述复制控制器`solr-rc`,运行以下命令。

```bash
kubectl describe rc solr-rc
```

复制控制器描述被列出，如图 11-15 所示。

![A418863_1_En_11_Fig15_HTML.gif](img/A418863_1_En_11_Fig15_HTML.gif)

图 11-15。Describing the Replication Controller

## 列出日志

要列出特定命令的日志，运行`kubectl logs`命令。例如，使用以下命令列出了`solr-rc-s82ip` Pod 的日志。

```bash
kubectl logs solr-rc-s82ip
```

在日志输出中，Solr 服务器正在启动，如图 11-16 所示。

![A418863_1_En_11_Fig16_HTML.gif](img/A418863_1_En_11_Fig16_HTML.gif)

图 11-16。Listing Logs for the Pod

服务器启动后，输出“服务器启动”得到如图 11-17 所示的输出。

![A418863_1_En_11_Fig17_HTML.gif](img/A418863_1_En_11_Fig17_HTML.gif)

图 11-17。Listing the Solr Server as started

## 启动交互式 Shell

由于“Solr”Docker 映像继承自“Java:open JDK-8-JRE”Docker 映像，而“Java:open JDK-8-JRE”Docker 映像又继承自“buildpack-deps:jessie-curl”映像，而“jessie-curl”映像又继承自 Linux 的 Docker 映像“debian ”,因此可以启动一个交互式 bash shell 来访问基于“Solr”Docker 映像的 Docker 容器。要访问 Solr 软件，我们需要为运行 Solr 的 Docker 容器启动一个交互式 bash shell。对于运行 Solr 的 Docker 容器，使用以下命令获取容器 if。

```bash
sudo docker ps
```

Docker 容器如图 11-18 所示。

![A418863_1_En_11_Fig18_HTML.gif](img/A418863_1_En_11_Fig18_HTML.gif)

图 11-18。Listing the Docker Container for Apache Solr

复制容器并启动一个交互式 shell。

```bash
sudo docker exec -it 2d4d7d02c05f bash
```

交互外壳启动，如图 11-19 所示。要列出 Solr 服务器的状态，请运行以下命令。

![A418863_1_En_11_Fig19_HTML.gif](img/A418863_1_En_11_Fig19_HTML.gif)

图 11-19。Listing the Solr Status in an Interactive Shell for the Docker Container

```bash
bin/solr status
```

找到一个 Solr 节点，如图 11-19 所示。

Solr 5.x 引入配置集。`configsets`目录由示例配置组成，可用作创建新 Solr 核心或集合的基础。`configsets`将 Solr 4.x. Cd(更改目录)中的`collection1`示例核心配置替换为`configsets`目录。

```bash
cd /opt/solr/server/solr/configsets
```

列出`configsets`目录中的文件和目录。

```bash
ls –l
```

如图 11-20 所示，列出了三种示例配置。

![A418863_1_En_11_Fig20_HTML.gif](img/A418863_1_En_11_Fig20_HTML.gif)

图 11-20。Listing the Example Configurations

当我们在本章后面创建 Solr 核心时，我们将使用 `basic_configs` 配置。列出`//configsets/ basic_configs/conf`目录中的文件。

```
cd conf
ls –l
```

`basic_configs`示例的配置文件被列出，包括`schema.xml`和`solrconfig.xml`，如图 11-21 所示。

![A418863_1_En_11_Fig21_HTML.gif](img/A418863_1_En_11_Fig21_HTML.gif)

图 11-21。

Listing the Configuration Files in the basic_configs Example Configuration

## 创建 Solr 核心

也可以从命令行创建一个新的 Solr 内核。`solr create`命令用于创建一个新的核心或集合。例如，用`solr create_core`命令创建一个名为`wlslog`的内核。使用带有`–d`选项的配置集`basic_configs`。如果没有指定(使用`–d`选项),使用的默认配置集是`data_driven_schema_configs`。Cd 到`/opt/solr`目录，并运行下面的命令。

```
bin/solr create_core -c wlslog -d /opt/solr/server/solr/configsets/basic_configs
```

一个名为`wlslog`的 Solr 内核被创建，如图 11-22 所示。

![A418863_1_En_11_Fig22_HTML.gif](img/A418863_1_En_11_Fig22_HTML.gif)

图 11-22。

Creating a Solr Core called wlslog

## 索引文档

Apache Solr 提供了从命令行索引文档的`post`工具。`post`工具支持不同的输入文件格式，如 XML、CSV 和 JSON。我们将索引一个 XML 格式的文档，并将下面的 XML 文档保存到`wlslog.xml`文件中。

```
<add>
<doc>
<field name="id">wlslog1</field>
  <field name="time_stamp_s">Apr-8-2014-7:06:16-PM-PDT</field>
  <field name="category_s">Notice</field>
  <field name="type_s">WebLogicServer</field>
  <field name="servername_s">AdminServer</field>
  <field name="code_s">BEA-000365</field>
  <field name="msg_s">Server state changed to STANDBY</field>

</doc>

<doc>
<field name="id">wlslog2</field>

  <field name="time_stamp_s">Apr-8-2014-7:06:17-PM-PDT</field>
  <field name="category_s">Notice</field>
  <field name="type_s">WebLogicServer</field>

  <field name="servername_s">AdminServer</field>
  <field name="code">BEA-000365</field>
  <field name="msg_s">Server state changed to STARTING</field>

</doc>

<doc>
<field name="id">wlslog3</field>

  <field name="time_stamp_s">Apr-8-2014-7:06:18-PM-PDT</field>
  <field name="category_s">Notice</field>
  <field name="type_s">WebLogicServer</field>

  <field name="servername_s">AdminServer</field>
  <field name="code">BEA-000365</field>
  <field name="msg_s">Server state changed to ADMIN</field>
</doc>
<doc>
<field name="id">wlslog4</field>
  <field name="time_stamp_s">Apr-8-2014-7:06:19-PM-PDT</field>
  <field name="category_s">Notice</field>
  <field name="type_s">WebLogicServer</field>
  <field name="servername_s">AdminServer</field>
  <field name="code">BEA-000365</field>
  <field name="msg_s">Server state changed to RESUMING</field>

</doc>

<doc>
<field name="id">wlslog5</field>

  <field name="time_stamp_s">Apr-8-2014-7:06:20-PM-PDT</field>
  <field name="category_s">Notice</field>
  <field name="type_s">WebLogicServer</field>
  <field name="servername_s">AdminServer</field>
  <field name="code">BEA-000331</field>
  <field name="msg_s">Started WebLogic AdminServer</field>
</doc>
<doc>
<field name="id">wlslog6</field>

  <field name="time_stamp_s">Apr-8-2014-7:06:21-PM-PDT</field>
  <field name="category_s">Notice</field>

  <field name="type_s">WebLogicServer</field>
  <field name="servername_s">AdminServer</field>
  <field name="code">BEA-000365</field>
  <field name="msg_s">Server state changed to RUNNING</field>
</doc>
<doc>
<field name="id">wlslog7</field>
  <field name="time_stamp_s">Apr-8-2014-7:06:22-PM-PDT</field>
  <field name="category_s">Notice</field>
  <field name="type_s">WebLogicServer</field>
  <field name="servername_s">AdminServer</field>
  <field name="code">BEA-000360</field>
  <field name="msg_s">Server started in RUNNING mode</field>
</doc>
</add>
```

可以在 vi 编辑器中创建`wlslog.xml`文件，并用`:wq`命令保存，如图 11-23 所示。

![A418863_1_En_11_Fig23_HTML.gif](img/A418863_1_En_11_Fig23_HTML.gif)

图 11-23。

The wlslog.xml File

Cd 到`/opt/solr`目录，并运行 post 工具将`wlslog.xml`文件中的文档添加到 Solr 服务器。

```
bin/post -c wlslog ./wlslog.xml
```

一个文件被编入索引，如图 11-24 所示。

![A418863_1_En_11_Fig24_HTML.gif](img/A418863_1_En_11_Fig24_HTML.gif)

图 11-24。

Posting the wlslog.xml File to the Solr Index

## 使用 REST 客户端在命令行上访问 Solr

Solr 请求处理器命令如`/update`、`/select`可以使用 REST 客户端如 curl 和 wget 运行。在这一节中，我们将使用 curl 工具运行一些`/select`请求处理程序命令。例如，使用下面的 curl 命令查询所有文档。

```
curl http://localhost:8983/solr/wlslog/select?q=*%3A*&wt=json&indent=true
```

卷曲命令如图 11-25 所示。

![A418863_1_En_11_Fig25_HTML.gif](img/A418863_1_En_11_Fig25_HTML.gif)

图 11-25。

Using curl to send a Request to Solr Server with Request Handler `/select`

添加的 7 个文件列表如图 11-26 所示。

![A418863_1_En_11_Fig26_HTML.gif](img/A418863_1_En_11_Fig26_HTML.gif)

图 11-26。

Listing the Documents returned by the `/select` Request Handler

作为另一个例子，运行`/select`请求处理程序来查询 id 为`wlslog7`的文档。

```
curl http://localhost:8983/solr/wlslog/select?q=id:wlslog7&wt=json&indent=true
```

id 为`wlslog7`的文件被列出，如图 11-27 所示。

![A418863_1_En_11_Fig27_HTML.gif](img/A418863_1_En_11_Fig27_HTML.gif)

图 11-27。

Querying for a Single Document with id `wlslog7` using `/select` Request Handler and `curl`

可用`post`工具删除文件。例如，使用下面的命令删除 id 为`wlslog1`的文档。

```
bin/post -c wlslog -d "<delete><id>wlslog1</id></delete>"
```

id 为`wlslog1`的文档被删除，如图 11-28 所示。

![A418863_1_En_11_Fig28_HTML.gif](img/A418863_1_En_11_Fig28_HTML.gif)

图 11-28。

Deleting a Document using `post` Tool

随后运行下面的 `curl` 命令，列出`wlslog`索引中的文档。

```
curl http://localhost:8983/solr/wlslog/select?q=*%3A*&wt=json&indent=true
```

id 为`wlslog1`的文件未被列出，如图 11-29 所示。

![A418863_1_En_11_Fig29_HTML.gif](img/A418863_1_En_11_Fig29_HTML.gif)

图 11-29。

Querying after Deleting a Document

`/update`请求处理程序可以用来删除文档，如下面的 `curl` 命令，它删除了`wlslog`核心中的所有文档。

```
curl http://localhost:8983/solr/wlslog/update --data '<delete><query>*:*</query></delete>' -H 'Content-type:text/xml; charset=utf-8'
```

如果尚未配置自动提交，则必须运行以下 `curl` 命令来提交更改。

```
curl http://localhost:8983/solr/wlslog/update --data '<commit/>' -H 'Content-type:text/xml; charset=utf-8'
```

随后运行 `curl` 命令来调用`/select`请求处理程序。

```
curl http://localhost:8983/solr/wlslog/select?q=*%3A*&wt=json&indent=true
```

如图 11-30 所示，所有文件都被删除，没有列出任何文件。

![A418863_1_En_11_Fig30_HTML.gif](img/A418863_1_En_11_Fig30_HTML.gif)

图 11-30。

Deleting all Documents in Solr Index with `/update`

## 设置端口转发

如果我们在本地机器上运行 Kubernetes，我们可以使用 url `http://localhost:8983`打开 Solr 管理控制台，但是因为我们使用的是 Amazon EC2 实例，所以我们需要在本地机器上使用 web 浏览器从 `localhost:8983` 到 `172.17.0.2:8983` 设置端口转发。从本地机器运行以下命令，从`localhost`端口 8983 设置端口转发。

```
ssh -i key-pair-file -f -nNT -L 8983:172.17.0.2:8983 ubuntu@ec2-54-152-82-142.compute-1.amazonaws.com
```

前面的命令将`localhost:8983 URL to endpoint 172.17.0.2:8983`向前，如图 11-31 所示。

![A418863_1_En_11_Fig31_HTML.gif](img/A418863_1_En_11_Fig31_HTML.gif)

图 11-31。

Setting Port Forwarding to `localhost`

## 在管理控制台中访问 Solr

在端口转发之后，Solr 管理控制台可以使用 url `http://localhost:8983`从本地机器访问，如图 11-32 所示。在型芯选择器中选择`wlslog`型芯，如图 11-32 所示。

![A418863_1_En_11_Fig32_HTML.gif](img/A418863_1_En_11_Fig32_HTML.gif)

图 11-32。

Displaying the Solr Admin Console

选择文档选项卡，将`/update`请求处理器的文档类型设置为 XML，如图 11-33 所示。复制并粘贴前面在文档字段中列出的 XML 文档 `wlslog.xml`，然后单击提交文档。

![A418863_1_En_11_Fig33_HTML.jpg](img/A418863_1_En_11_Fig33_HTML.jpg)

图 11-33。

Adding Document to the `wlslog` Core

如图 11-34 所示的“成功”输出表示文档已被索引。

![A418863_1_En_11_Fig34_HTML.gif](img/A418863_1_En_11_Fig34_HTML.gif)

图 11-34。

Response from adding Documents

接下来，我们将查询`wlslog`索引。选择查询选项卡，如图 11-35 所示。

![A418863_1_En_11_Fig35_HTML.gif](img/A418863_1_En_11_Fig35_HTML.gif)

图 11-35。

Selecting the Query Tab

请求处理程序为`/select`时，查询默认为“*:*”，如图 11-36 所示。

![A418863_1_En_11_Fig36_HTML.gif](img/A418863_1_En_11_Fig36_HTML.gif)

图 11-36。

Using the Request Handler `/select` to Query Solr index `wlslog`

点击执行查询，如图 11-37 所示。

![A418863_1_En_11_Fig37_HTML.gif](img/A418863_1_En_11_Fig37_HTML.gif)

图 11-37。

Submitting a Query to select all Documents in the `wlslog` Index

因为我们没有设置自动提交，所以添加的文档还没有被索引。因此，没有文件被列出，如图 11-38 所示。

![A418863_1_En_11_Fig38_HTML.gif](img/A418863_1_En_11_Fig38_HTML.gif)

图 11-38。

Response from the Query

我们需要重新加载核心，以便为添加的文档建立索引。或者，我们可以重启 Solr 服务器，但是重新加载内核是一个更快的选择。选择核心管理员并点击重新加载，如图 11-39 所示。

![A418863_1_En_11_Fig39_HTML.gif](img/A418863_1_En_11_Fig39_HTML.gif)

图 11-39。

Reloading the Core

再次运行查询，如图 11-40 所示，添加的 7 个文档被列出。

![A418863_1_En_11_Fig40_HTML.gif](img/A418863_1_En_11_Fig40_HTML.gif)

图 11-40。

Query Response with 7 Documents

Solr 服务器已经自动将`_version_`字段添加到每个文档中，如图 11-41 所示。

![A418863_1_En_11_Fig41_HTML.gif](img/A418863_1_En_11_Fig41_HTML.gif)

图 11-41。

`_version_` 字段由 Solr 服务器自动添加到存储在 Solr 索引中的每个文档中。

## 扩展集群

要缩放 Solr pod 集群，运行`kubectl scale`命令。例如，要扩展到 4 个单元，请将副本设置为 4。

```
kubectl scale rc solr-rc --replicas=4
```

输出“scaled”表示 Solr 集群已经被缩放。随后运行以下命令来列出窗格。

```
kubectl get pods
```

如图 11-42 所示，列出的吊舱数量为 4 个，而不是开始时的 2 个。一些 pod 可能没有运行或最初没有准备好。

![A418863_1_En_11_Fig42_HTML.gif](img/A418863_1_En_11_Fig42_HTML.gif)

图 11-42。

将 Apache Solr 集群扩展到 4 个 Pod。

## 摘要

Apache Solr 是一个索引和搜索引擎，它利用本地文件系统来存储数据。在本章中，我们使用 Docker 映像“solr”和 Kubernetes 集群管理来创建和管理 Solr 实例集群。我们演示了如何从 Docker 容器的交互式 shell 访问 Solr 实例，以及如何使用管理控制台。在下一章中，我们将使用库伯涅特斯和 ApacheKafka。