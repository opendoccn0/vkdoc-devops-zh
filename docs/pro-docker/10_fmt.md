# 十、使用 Apache HBase

Apache HBase 是 Apache Hadoop 数据库。Apache HBase 基于宽列数据存储模型，以表作为存储单位。一个表由一个或多个柱族组成。Apache HBase 是一个无模式的 NoSQL 数据库。默认情况下，HBase 将数据存储在 HDFS 中。在本章中，我们将使用 Docker 映像在 Docker 容器中运行 Apache HBase。我们将使用我们在第八章中介绍的 `svds/cdh` Docker 镜像。

*   设置环境
*   从 CDH 开始
*   启动交互式外壳
*   启动 HBase Shell
*   创建 HBase 表
*   列出 HBase 表
*   获取单个表格行
*   获取单行列
*   扫描表格
*   阻止 CDH

## 设置环境

本章需要以下软件。

*   Docker（使用 1.8 版）
*   `cdh` 的坞站映像

在其他章节中，我们已经在 Amazon EC2 实例上安装了软件。到 Amazon EC2 实例的 SSH 登录。

```bash
ssh -i "docker.pem" ec2-user@54.209.254.175
```

启动 Docker 服务。

```bash
sudo service docker start
```

验证 Docker 是否已启动。

```bash
sudo service docker status
```

下载 `svds/cdh` Docker 映像（如果尚未下载前一章的映像）。

```bash
sudo docker pull svds/cdh
```

下载 `svds/cdh:latest` Docker 镜像，如图 10-1 所示。

![A978-1-4842-1830-3_10_Fig1_HTML.jpg](img/A978-1-4842-1830-3_10_Fig1_HTML.jpg)

图 10-1。Downloading the svds/cdh Docker Image

列出 Docker 映像以验证 `svds/cdh` 映像是否已下载。

```bash
sudo docker images
```

## 从 CDH 开始

启动 Docker 容器来运行 Apache Hadoop 生态系统框架，其中包括 Apache HBase。运行带有 `–d` 选项的 `docker run` 命令，以分离模式启动容器。Docker 容器名是“cdh”，用 `–name` 选项指定。

```bash
sudo docker run -d --name cdh svds/cdh
```

Docker 容器启动如图 10-2 所示。

![A978-1-4842-1830-3_10_Fig2_HTML.jpg](img/A978-1-4842-1830-3_10_Fig2_HTML.jpg)

图 10-2。Starting Docker Container

列出正在运行的 Docker 容器。

```bash
sudo docker ps
```

“cdh”容器被列为正在运行，如图 10-3 所示。还列出了容器 id。

![A978-1-4842-1830-3_10_Fig3_HTML.jpg](img/A978-1-4842-1830-3_10_Fig3_HTML.jpg)

图 10-3。Listing the Running Docker Containers

## 启动交互式外壳

接下来，启动一个交互式终端（tty）来运行 HBase shell。

```bash
sudo docker exec -it cdh bash
```

交互终端启动，命令提示符变为 `root@86f0cf0a5c8d`，如图 10-4 所示。

![A978-1-4842-1830-3_10_Fig4_HTML.jpg](img/A978-1-4842-1830-3_10_Fig4_HTML.jpg)

图 10-4。Starting the Interactive Shell

也可以使用容器 id 而不是容器名称来启动交互式外壳。

```bash
sudo docker exec -it 86f0cfoa5c8d bash
```

## 启动 HBase Shell

接下来，在交互式终端中运行以下命令，启动 HBase shell。

```bash
bin/hbase shell
```

HBase shell 启动，如图 10-5 所示。

![A978-1-4842-1830-3_10_Fig5_HTML.jpg](img/A978-1-4842-1830-3_10_Fig5_HTML.jpg)

图 10-5。Starting the HBase Shell

## 创建 HBase 表

使用“创建”命令创建一个 HBase 表。除了表名之外，还要提供一个或多个列族以及每个列族的规范字典。或者，提供一个表配置字典。例如，创建一个名为“wlslog”的表，其中包含一个名为“log”的列族。

```bash
create 'wlslog', 'log'
```

HBase 表 `wlslog` 被创建，如图 10-6 所示。

![A978-1-4842-1830-3_10_Fig6_HTML.jpg](img/A978-1-4842-1830-3_10_Fig6_HTML.jpg)

图 10-6。Creating an HBase Table

使用 `put` 命令在表格/行/列坐标处添加单元格值。用下面的 `put` 命令添加 7 行数据。Apache HBase 和其他 Apache Hadoop 生态系统软件是为大量数据而设计的，这些数据可能有数百万行，但我们只添加了一个数据示例来演示 Apache HBase 的使用。

```bash
put 'wlslog', 'log1', 'log:time_stamp', 'Apr-8-2014-7:06:16-PM-PDT'
put 'wlslog', 'log1', 'log:category', 'Notice'
put 'wlslog', 'log1', 'log:type', 'WeblogicServer'
put 'wlslog', 'log1', 'log:servername', 'AdminServer'
put 'wlslog', 'log1', 'log:code', 'BEA-000365'
put 'wlslog', 'log1', 'log:msg', 'Server state changed to STANDBY'
put 'wlslog', 'log2', 'log:time_stamp', 'Apr-8-2014-7:06:17-PM-PDT'
put 'wlslog', 'log2', 'log:category', 'Notice'
put 'wlslog', 'log2', 'log:type', 'WeblogicServer'
put 'wlslog', 'log2', 'log:servername', 'AdminServer'
put 'wlslog', 'log2', 'log:code', 'BEA-000365'
put 'wlslog', 'log2', 'log:msg', 'Server state changed to STARTING'
put 'wlslog', 'log3', 'log:time_stamp', 'Apr-8-2014-7:06:18-PM-PDT'
put 'wlslog', 'log3', 'log:category', 'Notice'
put 'wlslog', 'log3', 'log:type', 'WeblogicServer'
put 'wlslog', 'log3', 'log:servername', 'AdminServer'
put 'wlslog', 'log3', 'log:code', 'BEA-000365'
put 'wlslog', 'log3', 'log:msg', 'Server state changed to ADMIN'
put 'wlslog', 'log4', 'log:time_stamp', 'Apr-8-2014-7:06:19-PM-PDT'
put 'wlslog', 'log4', 'log:category', 'Notice'
put 'wlslog', 'log4', 'log:type', 'WeblogicServer'
put 'wlslog', 'log4', 'log:servername', 'AdminServer'
put 'wlslog', 'log4', 'log:code', 'BEA-000365'
put 'wlslog', 'log4', 'log:msg', 'Server state changed to RESUMING'
put 'wlslog', 'log5', 'log:time_stamp', 'Apr-8-2014-7:06:20-PM-PDT'
put 'wlslog', 'log5', 'log:category', 'Notice'
```


`put 'wlslog', 'log5', 'log:type', 'WeblogicServer'`

`put 'wlslog', 'log5', 'log:servername', 'AdminServer'`

`put 'wlslog', 'log5', 'log:code', 'BEA-000331'`

`put 'wlslog', 'log5', 'log:msg', 'Started Weblogic AdminServer'`

`put 'wlslog', 'log6', 'log:time_stamp', 'Apr-8-2014-7:06:21-PM-PDT'`

`put 'wlslog', 'log6', 'log:category', 'Notice'`

`put 'wlslog', 'log6', 'log:type', 'WeblogicServer'`

`put 'wlslog', 'log6', 'log:servername', 'AdminServer'`

`put 'wlslog', 'log6', 'log:code', 'BEA-000365'`

`put 'wlslog', 'log6', 'log:msg', 'Server state changed to RUNNING'`

`put 'wlslog', 'log7', 'log:time_stamp', 'Apr-8-2014-7:06:22-PM-PDT'`

`put 'wlslog', 'log7', 'log:category', 'Notice'`

`put 'wlslog', 'log7', 'log:type', 'WeblogicServer'`

`put 'wlslog', 'log7', 'log:servername', 'AdminServer'`

`put 'wlslog', 'log7', 'log:code', 'BEA-000360'`

`put 'wlslog', 'log7', 'log:msg', 'Server started in RUNNING mode'`

数据被添加到“wlslog”表中，如图 10-7 所示。

![A978-1-4842-1830-3_10_Fig7_HTML.jpg](img/A978-1-4842-1830-3_10_Fig7_HTML.jpg)

图 10-7。

Adding Data to HBase Table

## 列出 HBase 表

使用在 HBase shell 中运行的以下命令列出这些表。

`list`

一个表格，即“wlslog”表格，如图 10-8 所示。

![A978-1-4842-1830-3_10_Fig8_HTML.jpg](img/A978-1-4842-1830-3_10_Fig8_HTML.jpg)

图 10-8。

Listing HBase Tables

## 获取单个表格行

`get`命令用于获取行或列单元格中的数据。运行下面的`get`命令获取表‘WLS log’中‘log 7’行的数据。

`get 'wlslog', 'log7'`

单列数据被列出，如图 10-9 所示。

![A978-1-4842-1830-3_10_Fig9_HTML.jpg](img/A978-1-4842-1830-3_10_Fig9_HTML.jpg)

图 10-9。

Getting a Single Table Row

## 获取单行列

可选地，列的字典可以被提供给`get`命令。例如，从`log.msg`列中的“log5”行获取`wlslog`表中的列数据。

`get  'wlslog', 'log5', {COLUMNS=>['log:msg']}`

表‘WLS log’中‘log5’行的`log.msg`列数据得到如图 10-10 所示的输出。

![A978-1-4842-1830-3_10_Fig10_HTML.jpg](img/A978-1-4842-1830-3_10_Fig10_HTML.jpg)

图 10-10。

Getting a Single Row Column Value

## 扫描表格

`scan`命令用于扫描一个表，以获取表中的所有数据。可选地，可以提供扫描仪规范的字典，这在下面的命令中省略了。

`scan 'wlslog'`

每行的行➤列数据得到输出，如图 10-11 所示。

![A978-1-4842-1830-3_10_Fig11_HTML.jpg](img/A978-1-4842-1830-3_10_Fig11_HTML.jpg)

图 10-11。

Scanning a HBase Table

7 行数据得到如图 10-12 所示的输出。

![A978-1-4842-1830-3_10_Fig12_HTML.jpg](img/A978-1-4842-1830-3_10_Fig12_HTML.jpg)

图 10-12。

Output from the scan Command

## 阻止 CDH

要停止 Docker 容器，请对“cdh”容器运行`docker stop`命令。

`sudo docker stop cdh`

或者，可以指定容器 id。

`sudo docker stop  86f0cfoa5c8d`

## 摘要

在这一章中，我们使用了一个 Docker 镜像来运行 Docker 容器中的 CDH 框架。我们启动了一个交互式终端，并在 tty 中启动了一个 HBase shell。在 HBase shell 中，我们使用了`create`命令来创建一个表。我们使用`put`命令将数据放入表中。随后，我们使用`get`命令来添加数据。我们还运行了`scan`命令来扫描整个表并列出表中的所有数据。在下一章，我们将在 Docker 容器中运行 Apache Sqoop。
