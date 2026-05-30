# 六、使用 Apache Cassandra

Apache Cassandra 是一个宽列、开源的 NoSQL 数据库，也是同类中最常用的 NoSQL 数据库。在 Apache Cassandra 中，数据容器相当于关系数据库中的数据库模式，是一个键空间。存储的基本单元是列族(也称为表)，表中的每条记录存储在一行中，数据存储在列中。一个列有一个名称、一个值和一个与之相关联的时间戳。存储值不需要列，该列可以是空的。Apache Cassandra 基于灵活的模式(或无模式或动态模式)数据模型，其中不同的行可以有不同的列，并且不需要在表定义中预先指定列。Apache Cassandra 支持列名(称为比较器)和列值(称为验证器)的数据类型，但不要求指定数据类型(验证器和比较器)。定义表(列族)后，可以添加或修改验证器和比较器。Apache Cassandra 为表上的 CRUD(添加、获取、更新、删除)操作提供了一种 Cassandra 查询语言(CQL)。Apache Cassandra 安装包括一个`cqlsh`实用程序，这是一个交互式 shell，可以从其中运行 CQL 命令。Apache Cassandra 的官方 Docker 映像是可用的，在本章中，我们将在 Docker 容器中运行 Apache Cassandra。

*   设置环境
*   启动 Apache Cassandra
*   启动 TTY
*   连接到 CQL Shell
*   创建密钥空间
*   更改密钥空间
*   使用密钥空间
*   创建表格
*   添加表格数据
*   查询表
*   从表格中删除
*   截断表格
*   放下一张桌子
*   删除一个键空间
*   退出 CQLSh
*   阻止 Apache 卡桑德拉
*   启动 Apache Cassandra 的多个实例

## 设置环境

本章需要以下软件。

*   Docker(版本 1.8)
*   apache cassandra 的 docker image

我们在其他章节中使用了 Amazon EC2 AMI 来安装 Docker 和 Docker 映像。首先，SSH 到 Amazon EC2 实例。

`ssh -i "docker.pem" ec2-user@54.86.243.122`

安装 Docker 在第一章中讨论。启动 Docker 服务。以下命令应该输出一条 OK 消息。

`sudo service docker start`

验证 Docker 服务是否已启动。以下命令应该在 active 字段中输出 Active(正在运行)。

`sudo service docker status`

前述命令的输出如图 6-1 所示。

![A978-1-4842-1830-3_6_Fig1_HTML.jpg](img/A978-1-4842-1830-3_6_Fig1_HTML.jpg)

图 6-1。Starting Docker Service and verifying Status

接下来，下载最新的`cassandra` Docker 图片。

`sudo docker pull cassandra:latest`

列出下载的 Docker 映像。

`sudo docker images`

`cassandra`映像应被列出，如图 6-2 所示。

![A978-1-4842-1830-3_6_Fig2_HTML.jpg](img/A978-1-4842-1830-3_6_Fig2_HTML.jpg)

图 6-2。Listing Docker Image cassandra

## 启动 Apache Cassandra

使用以下命令在 Docker 容器中启动 Apache Cassandra 服务器进程，其中节点间 Apache Cassandra 集群通信端口指定为 7000，Apache Cassandra 存储数据的目录为`/cassandra/data`。用`–name`选项指定容器名为`cassandradb`。以分离模式启动 Cassandra 实例的语法如下。

`docker run --name some-cassandra -d cassandra:tag`

`–d`参数以分离模式启动容器，这意味着即使指定了`–t –i`选项，交互式 shell 也不会连接到 docker run 命令。

`sudo docker run -t -i -v /cassandra/data:/var/lib/cassandra/data --name cassandradb -d -p 7000:7000 cassandra`

运行 Apache Cassandra 服务器进程的 Docker 容器启动，如图 6-3 所示。

![A978-1-4842-1830-3_6_Fig3_HTML.jpg](img/A978-1-4842-1830-3_6_Fig3_HTML.jpg)

图 6-3。Starting Docker Container for Apache Cassandra

用下面的命令列出正在运行的 Docker 容器。

`sudo docker ps`

运行 Apache Cassandra 服务器实例的`cassandradb`容器被列出。还列出了容器 id。默认情况下，端口 9042 是 Apache Cassandra 监听客户端连接的客户端端口。端口 9160 是节俭 API，如图 6-4 所示。

![A978-1-4842-1830-3_6_Fig4_HTML.jpg](img/A978-1-4842-1830-3_6_Fig4_HTML.jpg)

图 6-4。Listing Docker Containers that are Running

## 启动 TTY

使用以下命令启动交互式终端(tty)。

`sudo docker exec -it cassandradb bash`

tty 被连接，命令提示符被设置为`user@containerid`。如果用户是 root，容器 id 是`dfade56f871`，命令提示符变成`root@dfade56f871`，如图 6-5 所示。

![A978-1-4842-1830-3_6_Fig5_HTML.jpg](img/A978-1-4842-1830-3_6_Fig5_HTML.jpg)

图 6-5。Starting the TTY

## 连接到 CQL Shell

cqlsh 终端用于连接 Apache Cassandra 实例并运行 CQL 命令。使用以下命令启动 cqlsh 终端。

`cqlsh`

在`127.0.0.1:9042`建立到测试集群的连接。Apache Cassandra 版本的输出为 2.2.2，CQL 规范版本的输出为 3.3.1。显示`cqlsh>`命令提示符，如图 6-6 所示。

![A978-1-4842-1830-3_6_Fig6_HTML.jpg](img/A978-1-4842-1830-3_6_Fig6_HTML.jpg)

图 6-6。Connecting the CQL Shell

我们使用容器名启动了交互式终端，但是 tty 也可以使用容器 id 启动。无论 tty 是如何启动的，cqlsh shell 都是用`cqlsh`命令启动的。

`sudo docker exec –it dfade56f871 bash`

`cqlsh`

`cqlsh>`命令提示符显示如前，如图 6-7 所示。

![A978-1-4842-1830-3_6_Fig7_HTML.jpg](img/A978-1-4842-1830-3_6_Fig7_HTML.jpg)

图 6-7。Connecting to CQL Shell using the Container ID

## 创建密钥空间

键空间是应用数据的容器，用于对列族进行分组。复制是基于每个键空间设置的。创建密钥空间的 DDL 命令如下。

`CREATE KEYSPACE (IF NOT EXISTS)? <identifier> WITH <properties>`

默认情况下，密钥空间名称不区分大小写，可以只包含字母数字字符，最大长度为 32。要使密钥空间名称区分大小写，请添加引号。创建顶级键空间的`CREATE KEYSPACE`语句支持的属性是 replication，用于指定复制策略和选项，而`durable_writes`用于指定提交日志是否用于键空间上的更新，replication 属性是强制的。例如，创建一个名为`CatalogKeyspace`的键空间，复制策略类为`SimpleStrategy`，复制因子为 3。

`CREATE KEYSPACE CatalogKeyspace WITH replication = {'class': 'SimpleStrategy', 'replication_factor' : 3};`

`CatalogKeyspace keyspace`被创建，如图 6-8 所示。

![A978-1-4842-1830-3_6_Fig8_HTML.jpg](img/A978-1-4842-1830-3_6_Fig8_HTML.jpg)

图 6-8。

## 更改密钥空间

`ALTER KEYSPACE`语句用于改变密钥空间，其语法如下，支持的属性与`CREATE KEYSPACE`语句相同。

```
ALTER KEYSPACE <identifier> WITH <properties>
```

例如，改变`CatalogKeyspace`键空间，使复制因子为 1。

```
ALTER KEYSPACE CatalogKeyspace
WITH replication = {'class': 'SimpleStrategy', 'replication_factor' : 1};
```

复制因子被设置为 1，如图 6-9 所示。

![A978-1-4842-1830-3_6_Fig9_HTML.jpg](img/A978-1-4842-1830-3_6_Fig9_HTML.jpg)

图 6-9。

## 使用密钥空间

`USE`语句用于设置当前密钥空间，其语法如下。

```
USE <identifier>
```

所有后续命令都在用`USE`语句设置的密钥空间的上下文中运行。例如，将当前密钥空间设置为`CatalogKeyspace`。

```
use CatalogKeyspace;
```

`cqlsh>`命令提示符变为`cqlsh:catalogkeyspace>`，如图 6-10 所示。

![A978-1-4842-1830-3_6_Fig10_HTML.jpg](img/A978-1-4842-1830-3_6_Fig10_HTML.jpg)

图 6-10。

## 创建表格

表也称为`COLUMN FAMILY`，`CREATE TABLE`或`CREATE COLUMN FAMILY`语句用于创建表(列族)。

```
CREATE ( TABLE | COLUMNFAMILY ) ( IF NOT EXISTS )? <tablename>
'(' <column-definition> ( ',' <column-definition> )* ')'
( WITH <option> ( AND <option>)* )?
```

关于`CREATE TABLE`语句的完整语法，请参考 [`cassandra.apache.org/doc/cql3/CQL.html#createTableStmt`](https://cassandra.apache.org/doc/cql3/CQL.html#createTableStmt)。例如，创建一个名为“catalog”的表，其中包含类型为 text 的列`catalog_id`、`journal`、`publisher`、`edition`、`title`和`author`。指定主键为`catalog_id`，设置压缩类为`LeveledCompactionStrategy`。

```
CREATE TABLE catalog(catalog_id text,journal text,publisher text,edition text,title text,author text,PRIMARY KEY (catalog_id)) WITH  compaction = { 'class' : 'LeveledCompactionStrategy' };
```

`catalog`表被创建，如图 6-11 所示。

![A978-1-4842-1830-3_6_Fig11_HTML.jpg](img/A978-1-4842-1830-3_6_Fig11_HTML.jpg)

图 6-11。

## 添加表格数据

`INSERT` DML 语句用于向表中添加数据，其语法如下。

```
INSERT INTO <tablename>
'(' <identifier> ( ',' <identifier> )* ')'
VALUES '(' <term-or-literal> ( ',' <term-or-literal> )* ')'
( IF NOT EXISTS )?
( USING <option> ( AND <option> )* )?
```

关于`INSERT`语句的完整语法，请参考 [`https://cassandra.apache.org/doc/cql3/CQL.html#insertStmt`](https://cassandra.apache.org/doc/cql3/CQL.html#insertStmt)。例如，向目录表中添加两行数据，并包含`IF NOT EXISTS`子句，以便在主键标识的行不存在时添加一行。

```
INSERT INTO catalog (catalog_id, journal, publisher, edition,title,author) VALUES ('catalog1','Oracle Magazine', 'Oracle Publishing', 'November-December 2013', 'Engineering as a Service','David A.  Kelly') IF NOT EXISTS;
```

```
INSERT INTO catalog (catalog_id, journal, publisher, edition,title,author) VALUES ('catalog2','Oracle Magazine', 'Oracle Publishing', 'November-December 2013', 'Quintessential and Collaborative','Tom Haunert') IF NOT EXISTS;
```

如`[applied] True`输出所示，两行数据相加，如图 6-12 所示。

![A978-1-4842-1830-3_6_Fig12_HTML.jpg](img/A978-1-4842-1830-3_6_Fig12_HTML.jpg)

图 6-12。

## 查询表

具有以下语法的`SELECT`语句用于查询一个表。

```
SELECT <select-clause>
FROM <tablename>
( WHERE <where-clause> )?
( ORDER BY <order-by> )?
( LIMIT <integer> )?
( ALLOW FILTERING )?
```

关于`SELECT`语句的完整语法，请参考 [`cassandra.apache.org/doc/cql3/CQL.html#selectStmt`](https://cassandra.apache.org/doc/cql3/CQL.html#selectStmt)。例如，从`catalog`表中选择所有列。

```
SELECT * FROM catalog;
```

先前添加的两行数据被列出，如图 6-13 所示。

![A978-1-4842-1830-3_6_Fig13_HTML.jpg](img/A978-1-4842-1830-3_6_Fig13_HTML.jpg)

图 6-13。

## 从表格中删除

`DELETE`语句用于删除列和行，其语法如下。

```
DELETE ( <selection> ( ',' <selection> )* )?
FROM <tablename>
( USING TIMESTAMP <integer>)?
WHERE <where-clause>
( IF ( EXISTS | ( <condition> ( AND <condition> )*) ) )?
```

关于`DELETE`语句的完整语法，请参考 [`cassandra.apache.org/doc/cql3/CQL.html#deleteStmt`](https://cassandra.apache.org/doc/cql3/CQL.html#deleteStmt)。例如，从带有`catalog_id`作为`catalog1`的行中删除所有列。

```
DELETE catalog_id, journal, publisher, edition, title, author from catalog WHERE catalog_id='catalog1';
```

随后，用`SELECT`语句查询`catalog`表。

```
SELECT * FROM catalog;
```

带有作为`catalog1`的`catalog_id`的行的列值被删除，但是包括主键列值的行本身没有被删除，即使主键`catalog_id`被列为要删除的列之一。后续查询列出了主键列值，但将其他列的列值列为空，如图 6-14 所示。

![A978-1-4842-1830-3_6_Fig14_HTML.jpg](img/A978-1-4842-1830-3_6_Fig14_HTML.jpg)

图 6-14。

## 删除表数据

### 截断表格

`TRUNCATE`语句从表中删除所有数据，其语法如下。

`TRUNCATE <tablename>`

例如，截断`catalog`表。随后，使用`SELECT`语句运行查询。

`TRUNCATE catalog;`

`SELECT * from catalog;`

如查询输出所示，没有列出任何数据，因为`TRUNCATE`语句已经删除了所有数据，如图 6-15 所示。

![A978-1-4842-1830-3_6_Fig15_HTML.jpg](img/A978-1-4842-1830-3_6_Fig15_HTML.jpg)

图 6-15。

### 放下一张桌子

`DROP TABLE`或`DROP COLUMN FAMILY`语句用于删除表，其语法如下。

`DROP TABLE ( IF EXISTS )? <tablename>`

例如，删除`catalog`表。

`DROP TABLE IF EXISTS catalog;`

如果没有指定`IF EXISTS`子句，并且该表不存在，则会生成一个错误。但是有了`IF EXISTS`子句，如图 6-16 中包含的 IF `EXISTS`子句的两个连续运行的`DROP TABLE`语句所示，不会产生错误。

![A978-1-4842-1830-3_6_Fig16_HTML.jpg](img/A978-1-4842-1830-3_6_Fig16_HTML.jpg)

图 6-16。

### 删除一个键空间

具有以下语法的`DROP KEYSPACE`语句删除指定的键空间，包括键空间中的列族和列族中的数据，并且键空间在被删除之前不必为空。

`DROP KEYSPACE ( IF EXISTS )? <identifier>`

例如，删除`CatalogKeyspace`键空间。

`DROP KEYSPACE IF EXISTS CatalogKeyspace;`

如果没有指定`IF EXISTS`子句，并且密钥空间不存在，则会生成一个错误。但是有了`IF EXISTS`子句，如图 6-17 所示，包含`IF EXISTS`子句的两个连续运行的`DROP KEYSPACE`语句所指示的错误不会产生。

![A978-1-4842-1830-3_6_Fig17_HTML.jpg](img/A978-1-4842-1830-3_6_Fig17_HTML.jpg)

图 6-17。

### 退出 CQL 壳牌

要退出`cqlsh` shell，指定退出命令，如图 6-18 所示。随后也用`exit`命令退出 tty。

![A978-1-4842-1830-3_6_Fig18_HTML.jpg](img/A978-1-4842-1830-3_6_Fig18_HTML.jpg)

图 6-18。

### 阻止 Apache 卡桑德拉

要停止 Apache Cassandra，请停止运行 Apache Cassandra 服务器的 Docker 容器。

`sudo docker stop cassandradb`

随后，运行以下命令列出正在运行的容器。

`sudo docker ps`

如图 6-19 所示，`cassndradb`容器未被列为运行中。

![A978-1-4842-1830-3_6_Fig19_HTML.jpg](img/A978-1-4842-1830-3_6_Fig19_HTML.jpg)

图 6-19。

### 启动 Apache Cassandra 的多个实例

可以启动多个运行 Apache Cassandra 实例的 Docker 容器，但是容器名必须是唯一的。例如，启动一个新的 Docker 容器，也称为`cassandradb`来运行 Apache Cassandra 数据库的另一个实例。

`sudo docker run -t -i -v /cassandra/data:/var/lib/cassandra/data --name cassandradb -d -p 7000:7000  cassandra`

因为之前已经创建了一个同名(`cassandradb`)的 Docker 容器，所以即使容器已经停止，也会产生错误，如图 6-20 所示。必须用`docker rm`命令删除一个容器，才能创建一个同名的新容器。

![A978-1-4842-1830-3_6_Fig20_HTML.jpg](img/A978-1-4842-1830-3_6_Fig20_HTML.jpg)

图 6-20。

例如，可以启动另一个具有不同名称`cassandradb2`的容器。

`sudo docker run -t -i -v /cassandra/data:/var/lib/cassandra/data --name cassandradb2 -d -p 7000:7000  cassandra`

启动第三个容器，并指定用于运行集群中多个节点的 IP 地址的`CASSANDRA_SEEDS`环境变量(如果需要)。

`sudo docker run -t -i -v /cassandra/data:/var/lib/cassandra/data --name cassandradb3 -d -p 7000:7000 -e CASSANDRA_SEEDS=52.91.214.50,54.86.243.122,54.86.205.95 cassandra`

随后，运行以下命令列出正在运行的容器。

`sudo docker ps`

`cassandradb2`和`cassandradb3`容器被列为运行中，如图 6-21 所示。

![A978-1-4842-1830-3_6_Fig21_HTML.jpg](img/A978-1-4842-1830-3_6_Fig21_HTML.jpg)

图 6-21。

## 摘要

在本章中，我们使用 Apache Cassandra 的 Docker 映像在 Docker 容器中运行 Apache Cassandra。我们在`cqlsh` shell 中使用不同的 CQL 语句来创建一个键空间，在键空间中创建一个表，并向表中添加数据。我们还运行了 CQL 语句来查询表、删除表中的数据、截断表、删除表和删除键空间。我们还演示了如何创建多个 Docker 容器来运行 Apache Cassandra 的多个实例。在下一章，我们将在 Docker 中运行 Couchbase 服务器。