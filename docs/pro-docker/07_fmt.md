# 七、使用 Couchbase 服务器

Couchbase 服务器是一个分布式 NoSQL 数据库。Couchbase 是一个基于 JSON (JavaScript Object Notation)的文档库。像其他 NoSQL 数据存储一样，Couchbase 没有固定的数据存储模式。Couchbase 与 MongoDB 的不同之处在于，MongoDB 基于 BSON(二进制 JSON)文档数据模型。Couchbase 提供了一个 Web 控制台，用于从图形用户界面(GUI)访问 Couchbase 服务器。Couchbase 还提供了一个命令行界面(CLI ),包括几个在 CLI 中运行的工具。在本章中，我们将在 Docker 容器中运行 Couchbase 服务器。

*   设置环境
*   启动 Couchbase
*   访问 Couchbase Web 控制台
*   配置 Couchbase 服务器
*   添加文档
*   启动交互式终端
*   运行 Couchbase CLI 工具
*   停止 Couchbase 服务器

## 设置环境

本章需要以下软件。

*   Docker(版本 1.8)
*   Couchbase 的 Docker 映像(最新版本)

我们在本章中使用了图 7-1 所示的 Ubuntu 服务器 AMI 来运行软件。附录 a 中讨论了 Amazon EC2 实例的安装和配置。

![A978-1-4842-1830-3_7_Fig1_HTML.jpg](img/A978-1-4842-1830-3_7_Fig1_HTML.jpg)

图 7-1。Ubuntu Server AMI

使用用户“Ubuntu”和 Amazon EC2 实例的公共 IP 地址 SSH 登录到 Ubuntu Amazon EC2 实例。对于不同的用户，公共 IP 地址会有所不同(根据所讨论的示例的多次运行，本章还使用了多个公共 IP 地址)。

```bash
ssh -i "docker.pem" ubuntu@54.152.90.139
```

我们需要修改主机 IP 地址文件`/etc/hosts`中`localhost`的 IP 地址设置。将 IP 地址设置为 Amazon EC2 实例的公共 IP 地址。获取 Amazon EC2 实例的公共 IP 地址在附录 a 中讨论。在 vi 编辑器中打开`/etc/hosts`文件。

```bash
sudo vi /etc/hosts
```

将“127.0.0.1”替换为公有 IP 地址；替换以下行:

```text
127.0.0.1 localhost
```

与:

```text
54.152.90.139 localhost
```

按照第一章中的讨论在 Ubuntu 上安装 Docker。运行`hello-world` Docker 映像来测试 Docker 安装。

```bash
sudo docker run hello-world
```

`hello-world`应用的输出如图 7-2 所示。

![A978-1-4842-1830-3_7_Fig2_HTML.jpg](img/A978-1-4842-1830-3_7_Fig2_HTML.jpg)

图 7-2。Output from hello-world

下载名为“Couchbase”的官方 Couchbase Docker 图片。

```bash
sudo docker pull couchbase
```

下载最新的 Docker 映像，如图 7-3 所示。

![A978-1-4842-1830-3_7_Fig3_HTML.jpg](img/A978-1-4842-1830-3_7_Fig3_HTML.jpg)

图 7-3。Downloading Docker Image couchbase

## 启动 Couchbase

接下来，运行 Docker 映像“couchbase”的 Docker 容器，这将在 Docker 容器中启动一个 Couchbase 服务器进程。运行以下 docker 命令，其中 Couchbase Web 控制台连接到 Couchbase 服务器的端口被指定为 8091。容器名被指定为“couchbasedb”。

```bash
sudo docker run --name couchbasedb -d -p 8091:8091 couchbase
```

Couchbase 服务器可能需要非默认的 ulimit 设置。

| Ulimit 设置 | 价值 | 描述 |
| --- | --- | --- |
| mmit -n | Forty thousand nine hundred and sixty | nofile:打开文件的最大数量 |
| 乌利米特-c | One hundred million | 核心:最大核心文件大小。100000000 设置相当于“无限制”，不直接支持。 |
| 尤利姆-l | One hundred million | memlock:最大锁定内存地址空间。100000000 设置相当于“无限制”，不直接支持。 |

Docker 容器将所有持久数据存储在`/opt/couchbase/var`目录中，可以使用`–v`命令参数从主机挂载这些数据。`–ulimit`命令参数用于设置`docker run`命令。运行以下命令来运行 Docker 容器以运行 Couchbase 服务器，如图 7-4 所示。

```bash
sudo docker run --name couchbasedb -v ∼/couchbase/data:/opt/couchbase/var -d --ulimit nofile=40960:40960 --ulimit core=100000000:100000000 --ulimit memlock=100000000:100000000 -p 8091:8091 couchbase
```

随后，列出正在运行的 Docker 容器。

```bash
sudo docker ps
```

couchbasedb 容器被列出，如图 7-4 所示。

![A978-1-4842-1830-3_7_Fig4_HTML.jpg](img/A978-1-4842-1830-3_7_Fig4_HTML.jpg)

图 7-4。Running Docker Container for Couchbase

用`docker logs`命令输出容器的日志。

```bash
sudo docker logs couchbasedb
```

显示如图 7-5 所示的信息。

![A978-1-4842-1830-3_7_Fig5_HTML.jpg](img/A978-1-4842-1830-3_7_Fig5_HTML.jpg)

图 7-5。Listing Docker Container Log

## 访问 Couchbase Web 控制台

接下来，我们将从`logs:` `http://<ip>:8091`中指示的 URL 访问 Couchbase Web 控制台。使用的`<ip>`地址会因 Web 控制台访问的主机系统而异。如果在运行 Docker 容器的主机上，使用主机 Amazon EC2 实例的公共 IP 地址。如果在我们访问的远程主机系统上，使用 Amazon EC2 实例的公共 DNS。获取公共 IP 地址和公共 DNS 在附录 a 中讨论。如果公共 DNS 是`ec2-54-152-90-139.compute-1.amazonaws.com,`，则访问 Couchbase WebConsole 的 URL 变为如下。

[`http://ec2-54-152-90-139.compute-1.amazonaws.com:8091`](http://ec2-54-152-90-139.compute-1.amazonaws.com:8091/)

在前面的 URL 打开浏览器。床座控制台显示如图 7-6 所示。在下一节中，我们将设置一个 Couchbase 服务器集群。

![A978-1-4842-1830-3_7_Fig6_HTML.jpg](img/A978-1-4842-1830-3_7_Fig6_HTML.jpg)

图 7-6。Accessing Couchbase Admin Console

如果已经配置了 Couchbase 集群，Couchbase 控制台 URL 将显示如图 7-7 所示的登录页面。

![A978-1-4842-1830-3_7_Fig7_HTML.jpg](img/A978-1-4842-1830-3_7_Fig7_HTML.jpg)

图 7-7。Login Page

指定用户名(管理员)和密码，点击登录，如图 7-8 所示。

![A978-1-4842-1830-3_7_Fig8_HTML.jpg](img/A978-1-4842-1830-3_7_Fig8_HTML.jpg)

图 7-8。Specifying Username and Password

## 配置 Couchbase 服务器群集

在本节中，我们将配置 Couchbase 服务器集群。如前所述访问 Couchbase Web 控制台，如图 7-6 所示，URL 为 `http://ec2-54-152-90-139.compute-1.amazonaws.com:8091`。单击 Web 控制台中的设置；只有首次访问 Web 控制台时，才会显示“设置”页面。随后，配置完集群后，将显示登录页面，如前一节所述。

使用配置磁盘存储部分的默认设置。在 Configure Server Hostname 中，将主机名指定为 Amazon EC2 实例的公共 IP 地址，这对于不同的用户是不同的，如图 7-9 所示。主机名字段不接受短名称，主机名中至少需要一个点。

![A978-1-4842-1830-3_7_Fig9_HTML.jpg](img/A978-1-4842-1830-3_7_Fig9_HTML.jpg)

图 7-9。Configuring Server

“加入集群/启动新集群”部分提供了两个选项。由于我们正在配置一个新的集群，选择启动一个新的集群，如图 7-10 所示。选择默认设置或修改设置，同时考虑每台服务器可配置的总 RAM。点击下一步。

![A978-1-4842-1830-3_7_Fig10_HTML.jpg](img/A978-1-4842-1830-3_7_Fig10_HTML.jpg)

图 7-10。Starting a New Cluster

Couchbase 服务器将数据存储在数据桶中。样本桶部分列出了样本桶。不需要选择样本桶。点击下一步。在创建默认存储桶屏幕中，存储桶名称被预先指定为“默认”。选择铲斗类型为“Couchbase”。选择默认的内存大小和副本设置。还要选择默认的磁盘 I/O 优化设置。

![A978-1-4842-1830-3_7_Fig11_HTML.jpg](img/A978-1-4842-1830-3_7_Fig11_HTML.jpg)

图 7-11。Configuring the Default Cluster

在 Flush 中选择 Enable 并点击 Next，如图 7-12 所示。为了能够从存储桶中刷新(删除)数据，必须启用“刷新”。

![A978-1-4842-1830-3_7_Fig12_HTML.jpg](img/A978-1-4842-1830-3_7_Fig12_HTML.jpg)

图 7-12。Enabling Flush

在通知中，选择默认设置和“我同意…”复选框，然后单击下一步，如图 7-13 所示。

![A978-1-4842-1830-3_7_Fig13_HTML.jpg](img/A978-1-4842-1830-3_7_Fig13_HTML.jpg)

图 7-13。Configuring Notifications

在 Secure this Server 屏幕中，将用户名指定为 Administrator(默认设置)，如图 7-14 所示。在密码字段中指定密码，并在验证密码字段中指定相同的密码。点击下一步。

![A978-1-4842-1830-3_7_Fig14_HTML.jpg](img/A978-1-4842-1830-3_7_Fig14_HTML.jpg)

图 7-14。Specifying Username and Password

点击集群概述选项卡，显示集群摘要，包括分配和使用的 RAM，以及分配和使用的磁盘存储，如图 7-15 所示。

![A978-1-4842-1830-3_7_Fig15_HTML.jpg](img/A978-1-4842-1830-3_7_Fig15_HTML.jpg)

图 7-15。Displaying Cluster Summary

在图 7-16 中，一个存储桶显示为活动的，一个服务器显示为活动的。

![A978-1-4842-1830-3_7_Fig16_HTML.jpg](img/A978-1-4842-1830-3_7_Fig16_HTML.jpg)

图 7-16。Displaying Servers Summary

单击服务器节点以列出服务器节点。运行在 IP 地址`172.17.0.1`的服务器列表如图 7-17 所示。

![A978-1-4842-1830-3_7_Fig17_HTML.jpg](img/A978-1-4842-1830-3_7_Fig17_HTML.jpg)

图 7-17。Listing Server IP Address

单击“数据桶”选项卡。“默认”铲斗被列出，如图 7-18 所示。

![A978-1-4842-1830-3_7_Fig18_HTML.jpg](img/A978-1-4842-1830-3_7_Fig18_HTML.jpg)

图 7-18。Listing the Default Buckets

## 添加文档

在这一节中，我们将从 Couchbase 控制台向 Couchbase 服务器添加文档。点击默认桶的文档按钮，如图 7-19 所示。

![A978-1-4842-1830-3_7_Fig19_HTML.jpg](img/A978-1-4842-1830-3_7_Fig19_HTML.jpg)

图 7-19。Clicking on the Documents button

在默认的➤文档中，一开始没有列出任何文档。点击创建文件按钮，如图 7-20 所示。

![A978-1-4842-1830-3_7_Fig20_HTML.jpg](img/A978-1-4842-1830-3_7_Fig20_HTML.jpg)

图 7-20。Clicking on ‘Create Document’

在创建文档对话框中指定一个文档 ID，例如目录 1，然后点击创建，如图 7-21 所示。

![A978-1-4842-1830-3_7_Fig21_HTML.jpg](img/A978-1-4842-1830-3_7_Fig21_HTML.jpg)

图 7-21。Creating a Document

Id 为`catalog1`的 JSON 文档被添加到默认桶中，如图 7-22 所示。新文档有一些默认字段，可能需要修改。

![A978-1-4842-1830-3_7_Fig22_HTML.jpg](img/A978-1-4842-1830-3_7_Fig22_HTML.jpg)

图 7-22。New Document with ID as catalog1

用下面的 JSON 文档替换示例 JSON 文档。

```json
{
  "journal": "Oracle Magazine",
  "publisher": "Oracle Publishing",
  "edition": "November-December 2013",
  "title": "Quintessential and Collaborative",
  "author": "Tom Haunert"
}
```

点击【保存】，保存修改后的 JSON 文档，如图 7-23 所示。

![A978-1-4842-1830-3_7_Fig23_HTML.jpg](img/A978-1-4842-1830-3_7_Fig23_HTML.jpg)

图 7-23。Saving a Couchbase Document

JSON 文档在 Couchbase 控制台中保存并格式化，如图 7-24 所示。

![A978-1-4842-1830-3_7_Fig24_HTML.jpg](img/A978-1-4842-1830-3_7_Fig24_HTML.jpg)

图 7-24。Formatted JSON Document

在 Couchbase 存储桶中，“默认”存储桶的项目计数被列为 1，如图 7-25 所示。单击“文档”按钮，在默认存储桶中显示文档。

![A978-1-4842-1830-3_7_Fig25_HTML.jpg](img/A978-1-4842-1830-3_7_Fig25_HTML.jpg)

图 7-25。Item Count for default Bucket

`catalog1`文件列表如图 7-26 所示。如果需要，单击编辑文档按钮显示文档 JSON。

![A978-1-4842-1830-3_7_Fig26_HTML.jpg](img/A978-1-4842-1830-3_7_Fig26_HTML.jpg)

图 7-26。Listing Documents in the default Bucket

类似地，添加文档 id 为 catalog2 的另一个文档。`catalog2`文档的 JSON 如下。

```json
{
  "journal": "Oracle Magazine",
  "publisher": "Oracle Publishing",
  "edition": "November December 2013",
  "title": "Engineering as a Service",
```

## 启动交互式终端

要从命令行访问 Couchbase 服务器，请启动交互式终端(tty)。

```
sudo docker exec -it couchbasedb bash
```

交互外壳启动，如图 7-29 所示。

![A978-1-4842-1830-3_7_Fig29_HTML.jpg](img/A978-1-4842-1830-3_7_Fig29_HTML.jpg)

图 7-29。

Starting the Interactive Shell

也可以使用容器 id 而不是容器名称来启动交互式终端。

```
sudo docker exec -it bff916e55a52 bash
```

## 运行 Couchbase CLI 工具

Couchbase Server 提供了几个命令行界面工具(CLI)来监控和管理 Couchbase 服务器桶、节点和集群。

这些 CLI 工具包括用于整个集群操作的`couchbase-cli`工具、用于创建备份的`cbbackup`工具、用于加载 JSON 文档的`cbdocloader`工具以及用于在集群和主机上的数据文件之间传输数据的`cbtransfer`工具。

例如，使用下面的命令从 tty 运行，运行`cbtransfer`工具将数据从 Couchbase 服务器传输到 stdout。

```
cbtransfer http://ec2-54-152-90-139.compute-1.amazonaws.com:8091/
```

之前从 Couchbase 控制台添加到 Couchbase 集群的两个 JSON 文档获得了 stdout 输出，如图 7-30 所示。

![A978-1-4842-1830-3_7_Fig30_HTML.jpg](img/A978-1-4842-1830-3_7_Fig30_HTML.jpg)

图 7-30。

Running cbtransfer

## 停止 Couchbase 服务器和容器

要停止 Couchbase 服务器和容器，使用`exit`命令退出交互终端，如图 7-31 所示。

![A978-1-4842-1830-3_7_Fig31_HTML.jpg](img/A978-1-4842-1830-3_7_Fig31_HTML.jpg)

图 7-31。

Stopping Couchbase Server

在主机系统中，运行`docker stop`命令来停止 Docker 容器。

```
sudo docker stop couchbasedb
```

随后，列出正在运行的 Docker 容器。

```
sudo docker ps
```

`couchbasedb`容器未列出，如图 7-32 所示。

![A978-1-4842-1830-3_7_Fig32_HTML.jpg](img/A978-1-4842-1830-3_7_Fig32_HTML.jpg)

图 7-32。

The Docker Container for couchbasedb does not get listed

## 摘要

在本章中，我们使用 Couchbase Server 的官方 Docker 映像在 Docker 容器中运行一个 Couchbase Server 实例。我们从 Couchbase 控制台访问 Couchbase 服务器，并添加了一些 JSON 文档。随后，我们使用`cbtransfer` CLI 工具将存储的文档输出到 stdout。在下一章，我们将讨论如何使用 Apache Hadoop。