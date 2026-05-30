# 五、使用 MongoDB

MongoDB 是最常用的 NoSQL 数据库。MongoDB 基于文档存储数据模型，将数据存储为 BSON(二进制 JSON)文档。MongoDB 提供了一种灵活的无模式存储格式，其中不同的记录可以有不同的字段，这意味着没有应用固定的数据结构。字段值没有关联的数据类型，不同的字段可能具有不同的数据类型。有了 JSON 格式，数据结构的层次变得可行，一个字段可以使用一个数组存储多个值。在本章中，我们将使用 Docker 映像在 Docker 容器中运行 MongoDB。本章包括以下几节。

*   设置环境
*   正在启动 MongoDB
*   启动交互式终端
*   启动 Mongo Shell
*   创建数据库
*   创建收藏
*   创建文档
*   查找文档
*   添加另一个文档
*   删除收藏
*   添加一批文档
*   更新文档
*   查询单个文档
*   查询所有文档
*   制作数据备份
*   停止和重新启动 MongoDB 数据库
*   删除文档
*   退出 Mongo Shell

## 设置环境

本章需要以下软件:

*   Docker 引擎(版本 1.8)
*   蒙戈布坞站映像

我们使用了一个 Amazon EC2 实例(Amazon Machine Image Red Hat Enterprise Linux 7.1(HVM)，SSD 卷类型- ami-12663b7a)来安装 Docker 映像，并在 Docker 容器中运行 MongoDB。到 Amazon EC2 实例的 SSH 登录。

`ssh -i "docker.pem" ec2-user@54.174.254.96`

启动 Docker 服务。

`sudo service docker start`

验证 Docker 服务状态。

`sudo service docker status`

Docker 服务应该是活动的(正在运行)，如图 5-1 所示。

![A978-1-4842-1830-3_5_Fig1_HTML.jpg](img/A978-1-4842-1830-3_5_Fig1_HTML.jpg)

图 5-1。Starting Docker Service and verifying Status

下载 MongoDB 数据库的官方 Docker 映像。

`sudo docker pull mongo:latest`

列出 Docker 映像。

`sudo docker images`

名为“mongo”的 Docker 映像被列出，如图 5-2 所示。

![A978-1-4842-1830-3_5_Fig2_HTML.jpg](img/A978-1-4842-1830-3_5_Fig2_HTML.jpg)

图 5-2。Downloading Docker Image mongo

## 正在启动 MongoDB

接下来，在 Docker 容器中启动 MongoDB。MongoDB 默认将数据存储在 Docker 容器的`/data/db`目录中。一个目录可以从底层主机系统挂载到运行 MongoDB 数据库的容器。例如，在主机上创建一个目录`/data`。

`sudo mkdir -p /data`

在 mongo 映像上使用`docker run`命令启动 Docker 容器，将容器中的`/data`目录挂载为主机上的`/data`目录。将容器名称指定为“mongodb”。

`sudo docker run -t -i -v /data:/data --name mongodb -d mongo`

Docker 容器和容器中的 MongoDB 服务器如图 5-3 所示启动。

![A978-1-4842-1830-3_5_Fig3_HTML.jpg](img/A978-1-4842-1830-3_5_Fig3_HTML.jpg)

图 5-3。Starting Docker Container for MongoDB

列出正在运行的 Docker 容器。

`sudo docker ps`

如图 5-4 所示，`mongodb`容器被列为在端口 27017 上运行。

![A978-1-4842-1830-3_5_Fig4_HTML.jpg](img/A978-1-4842-1830-3_5_Fig4_HTML.jpg)

图 5-4。Listing Docker Container for MongoDB

MongoDB 端口也可以使用`–p`选项显式指定。

`docker run -t -i -v /data:/data -p 27017:27017 --name mongodb -d mongo`

可以使用`docker logs`命令列出容器日志。

`sudo docker logs mongodb`

## 启动交互式终端

使用以下命令启动交互式终端(tty)。

`sudo docker exec -it mongodb bash`

## 启动 Mongo Shell

要启动 MongoDB shell，请运行以下命令。

`mongo`

MongoDB shell 启动，并显示>提示符，如图 5-5 所示。

![A978-1-4842-1830-3_5_Fig5_HTML.jpg](img/A978-1-4842-1830-3_5_Fig5_HTML.jpg)

图 5-5。Starting MongoDB Shell from TTY

MongoDB shell 也可以在特定的主机和端口上启动，如下所示。

`mongo –host localhost –port 27017`

MongoDB shell 在主机`localhost`，端口 27017 上启动，如图 5-6 所示。“测试”数据库实例被连接到。

![A978-1-4842-1830-3_5_Fig6_HTML.jpg](img/A978-1-4842-1830-3_5_Fig6_HTML.jpg)

图 5-6。Starting MongoDB Shell using Host and Port

或者，可以只指定主机或端口中的一个来启动 MongoDB shell。

`mongo –port 27017`

MongoDB shell 在`127.0.0.1:27071/test`启动并连接到 MongoDB 服务器，如图 5-7 所示。

![A978-1-4842-1830-3_5_Fig7_HTML.jpg](img/A978-1-4842-1830-3_5_Fig7_HTML.jpg)

图 5-7。Starting MongoDB Shell using only the Port

指定主机和端口的另一种形式是`host:port`。例如，用下面的命令启动 MongoDB shell 并连接到`localhost:27017`。

`mongo localhost:27017`

MongoDB Shell 连接到`localhost:27017/test`数据库，如图 5-8 所示。

![A978-1-4842-1830-3_5_Fig8_HTML.jpg](img/A978-1-4842-1830-3_5_Fig8_HTML.jpg)

图 5-8。Starting MongoDB Shell using host:port Format

## 创建数据库

使用下面的命令帮助方法(也称为命令助手)从 MongoDB shell 中列出数据库。

`show dbs`

当数据库名称设置为要创建的数据库时，会隐式创建一个新数据库。例如，用下面的命令将数据库设置为“mongodb”。

`use mongodb`

`show dbs`命令帮助方法在使用数据库之前不会列出`mongodb`数据库。使用`db.createCollection()`方法创建一个名为“catalog”的集合。随后，再次运行`show dbs`命令。

`show dbs`

`db.createCollection("catalog")`

`show dbs`

`show dbs`命令在创建“catalog”集合之前不列出“mongodb”数据库，但是在创建集合之后列出“mongodb”数据库，如图 5-9 所示。

![A978-1-4842-1830-3_5_Fig9_HTML.jpg](img/A978-1-4842-1830-3_5_Fig9_HTML.jpg)

图 5-9。Creating a Database

用下面的命令列出`mongodb`数据库中的集合。

`show collections`

除了系统集合`system.indexes`之外,“目录”集合也被列出，如图 5-10 所示。

![A978-1-4842-1830-3_5_Fig10_HTML.jpg](img/A978-1-4842-1830-3_5_Fig10_HTML.jpg)

图 5-10。Listing Collections

## 创建收藏

在上一节中，我们使用`db.createCollection`命令创建了一个名为“catalog”的集合。接下来，通过将`capped`选项字段设置为`true`，创建一个加盖的集合“catalog_capped”。`capped`集合是一个固定大小的集合，它在添加和获取文档时跟踪插入顺序，因此提供了高吞吐量。

```
db.createCollection("catalog_capped", {capped: true, autoIndexId: true, size: 64 * 1024, max: 1000} )
```

如图 5-11 所示，创建了一个名为“catalog_capped”的加盖集合。

![A978-1-4842-1830-3_5_Fig11_HTML.jpg](img/A978-1-4842-1830-3_5_Fig11_HTML.jpg)

图 5-11。

Creating a Capped Collection

也可以使用`db.runCommand`命令创建一个集合。使用`db.runCommand`命令创建另一个名为“catalog_capped_2”的`capped`集合。

```
db.runCommand( { create: "catalog_capped_2", capped: true, size: 64 * 1024, max: 1000 } )
```

`capped`集合`catalog_capped_2`被创建，如图 5-12 所示。

![A978-1-4842-1830-3_5_Fig12_HTML.jpg](img/A978-1-4842-1830-3_5_Fig12_HTML.jpg)

图 5-12。

Creating a Capped Collection using db.runCommand()

## 创建文档

接下来，我们将向 MongoDB 集合添加文档。最初，`catalog`集合是空的。运行 mongo shell 方法`db.<collection>.count()`对`catalog`集合中的文档进行计数。将`<collection>`替换为收藏名称“catalog”。

```
db.catalog.count()
```

`catalog`集合中的文档数被列为 0，如图 5-13 所示。

![A978-1-4842-1830-3_5_Fig13_HTML.jpg](img/A978-1-4842-1830-3_5_Fig13_HTML.jpg)

图 5-13。

Finding Document Count

接下来，我们将向`catalog`集合添加一个文档。创建一个 JSON 文档结构，包含字段`catalogId`、`journal`、`publisher`、`edition`、`title`和`author`。

```
doc1 = {"catalogId" : "catalog1", "journal" : 'Oracle Magazine', "publisher" : 'Oracle Publishing', "edition" : 'November December 2013',"title" : 'Engineering as a Service',"author" : 'David A. Kelly'}
```

使用`db.<collection>.insert()`方法将文档添加到`catalog`集合中。

```
db.catalog.insert(doc1)
```

随后再次输出文档计数。

```
db.catalog.count()
```

来自`db.catalog.insert()`方法的输出，如图 5-14 所示，是一个类型为`WriteResult`的对象，其中`nInserted`为 1，这意味着增加了一个文档。文档计数被列为 1。

![A978-1-4842-1830-3_5_Fig14_HTML.jpg](img/A978-1-4842-1830-3_5_Fig14_HTML.jpg)

图 5-14。

Adding a Document

## 查找文档

`db.collection.find(query, projection)`方法用于查找文档。`document`类型的`query`参数使用查询操作符指定选择标准。类型为`document`的`projection`参数指定了要返回的字段。这两个参数都是可选的。要选择所有文档，请不要指定任何参数或指定空文档`{}`。例如，查找`catalog`集合中的所有文档。

```
db.catalog.find()
```

先前添加的一个文档被列为 JSON 文档，如图 5-15 所示。如果没有明确指定，`_id`字段会自动添加到文档中。

![A978-1-4842-1830-3_5_Fig15_HTML.jpg](img/A978-1-4842-1830-3_5_Fig15_HTML.jpg)

图 5-15。

Running a Query using find() Method

## 添加另一个文档

类似地，为另一个文档创建 JSON 结构。如果`_id`是唯一的，可以再次添加相同的文档。在 JSON 中包含`_id`字段作为显式字段/属性。`_id`字段值必须是类型为`ObjectId`的对象，而不是字符串文字。

```
doc2 = {"_id": ObjectId("507f191e810c19729de860ea"), "catalogId" : "catalog1", "journal" : 'Oracle Magazine', "publisher" : 'Oracle Publishing', "edition" : 'November December 2013',"title" : 'Engineering as a Service',"author" : 'David A. Kelly'};
```

使用`db.<collection>.insert()`方法添加文档。

```
db.catalog.insert(doc2)
```

如图 5-16 中的`nInserted`值 1 所示，另一个文档被添加到`catalog`集合中。

![A978-1-4842-1830-3_5_Fig16_HTML.jpg](img/A978-1-4842-1830-3_5_Fig16_HTML.jpg)

图 5-16。

Adding Another Document

随后使用`db.<collection>.find()`方法查询`catalog`集合。

```
db.catalog.find()
```

添加到`catalog`集合中的两个文档被列出，如图 5-17 所示。这两个文档在 JSON 中都有相同的名称/值对，除了`_id`字段，它有一个惟一的值。

![A978-1-4842-1830-3_5_Fig17_HTML.jpg](img/A978-1-4842-1830-3_5_Fig17_HTML.jpg)

图 5-17。

Running the find() Method

## 查询单个文档

`db.<collection>.findOne()`方法用于查找单个文档。从`catalog`集合中查找单个文档。

```
db.catalog.findOne()
```

其中一个文档通过查询得到输出，如图 5-18 所示。

![A978-1-4842-1830-3_5_Fig18_HTML.jpg](img/A978-1-4842-1830-3_5_Fig18_HTML.jpg)

图 5-18。

Using the findOne() Method

`db.collection.findOne(query, projection)`方法也接受两个类型都是`document`的参数，并且都是可选的。`query`参数指定查询选择标准，而`projection`参数指定要选择的字段。例如，选择`edition`、`title`和`author`字段，并将查询文档指定为`{}`。

```
db.catalog.findOne(
{  },
{ edition: 1, title: 1, author: 1 }
)
```

列出`edition`、`title`和`author`字段。`_id`字段总是由查询输出，如图 5-19 所示。

![A978-1-4842-1830-3_5_Fig19_HTML.jpg](img/A978-1-4842-1830-3_5_Fig19_HTML.jpg)

图 5-19。

Using a Query Projection

## 删除收藏

方法删除一个集合。例如，删除`catalog`集合。

```
db.catalog.drop()
```

随后，`show collections`方法不列出`catalog`集合，如图 5-20 所示。

![A978-1-4842-1830-3_5_Fig20_HTML.jpg](img/A978-1-4842-1830-3_5_Fig20_HTML.jpg)

图 5-20。

Dropping a Collection

## 添加一批文档

以前，我们一次添加一个文档。接下来，我们将添加一批文档。如果在前面的部分中还没有删除，则删除`catalog`集合。

```
db.catalog.drop()
```

使用`db.catalog.insert()`方法调用添加一个文档数组，其中`doc1`和`doc2`与前面相同。`writeConcern`选项指定了 MongoDB 提供的保证，值“majority”意味着`insert()`方法直到写入被传播到大多数节点后才返回。将`ordered`选项设置为`true`会按指定的顺序添加文件。

```
db.catalog.insert([doc1, doc2],  { writeConcern: { w: "majority", wtimeout: 5000 }, ordered:true })
```

在前面的方法调用中使用了`insert`方法的完整语法，如下所示。

```
db.collection.insert(
<document or array of documents>,
{
writeConcern: <document>,
ordered: <boolean>
}
)
```

第一个参数是单个文档或文档数组。第二个参数是一个带有字段`writeConcern`和`ordered`的文档。`writeConcern`指定了写问题或 MongoDB 在插入成功时提供的保证。`ordered`参数设置为`true`，这意味着按照指定的顺序添加文档，如果其中一个文档出现错误，则不添加任何文档。如图 5-21 所示，增加的两个文件，输出中的`nInserted`为 2。

![A978-1-4842-1830-3_5_Fig21_HTML.jpg](img/A978-1-4842-1830-3_5_Fig21_HTML.jpg)

图 5-21。Adding a Batch of Documents

运行`db.catalog.find()`方法查询`catalog`集合中的文档，如图 5-22 所示。

![A978-1-4842-1830-3_5_Fig22_HTML.jpg](img/A978-1-4842-1830-3_5_Fig22_HTML.jpg)

图 5-22。Running the find() Method to list Documents added in a Batch

## 更新文档

`db.collection.save()`方法具有以下语法，如果文档已经存在，则更新文档，如果文档不存在，则发布新文档。

```
db.collection.save(
<document>,
{
writeConcern: <document>
}
)
```

文档由类型`ObjectId`的唯一`_id`标识。接下来，我们将把`_id`更新为`ObjectId("507f191e810c19729de860ea")`。创建一个更新的 JSON 文档，修改一些字段值。

```
doc1 = {"_id": ObjectId("507f191e810c19729de860ea"), "catalogId" : 'catalog1', "journal" : 'Oracle Magazine', "publisher" : 'Oracle Publishing', "edition" : '11-12-2013',"title" : 'Engineering as a Service',"author" : 'Kelly, David A.'}
```

使用`catalog`集合中的`db.collection.save()`方法保存文档。

```
db.catalog.save(doc1,{ writeConcern: { w: "majority", wtimeout: 5000 } })
```

通过更新现有文档来保存文档。返回的`WriteResult`对象中`nMatched`为 1、`nUpserted`为 0、`nModified`为 1，如图 5-23 所示。`nUpserted`字段指的是相对于修改现有文档而言添加的新文档的数量。

![A978-1-4842-1830-3_5_Fig23_HTML.jpg](img/A978-1-4842-1830-3_5_Fig23_HTML.jpg)

图 5-23。Using the save() Method to Update a Document

使用`find()`方法查询`catalog`集合。

```
db.catalog.find()
```

更新后的文档被列为图 5-24 所示的文档之一。

![A978-1-4842-1830-3_5_Fig24_HTML.jpg](img/A978-1-4842-1830-3_5_Fig24_HTML.jpg)

图 5-24。Querying Updated Document

## 将文档输出为 JSON

`db.collection.find(query, projection)`方法返回查询选择的文档上的光标。调用游标上的`forEach(printjson)`方法，以 JSON 格式输出文档。

```
db.catalog.find().forEach(printjson)
```

文件以 JSON 的形式输出，如图 5-25 所示。

![A978-1-4842-1830-3_5_Fig25_HTML.jpg](img/A978-1-4842-1830-3_5_Fig25_HTML.jpg)

图 5-25。Outputting JSON

## 制作数据备份

`mongodump`实用程序用于创建数据库中数据的二进制导出。`mongorestore`实用程序与`mongodump`结合使用，从备份中恢复数据库。`mongorestore`实用程序要么创建一个新的数据库实例，要么添加到一个现有的数据库中。

运行下面的`mongodump`命令，将测试数据库导出到`/data/backup`目录。

```
mongodump --db test --out /data/backup
```

测试数据库被导出到`/data/backup`目录，如图 5-26 所示。

![A978-1-4842-1830-3_5_Fig26_HTML.jpg](img/A978-1-4842-1830-3_5_Fig26_HTML.jpg)

图 5-26。Exporting the test Database

列出`/data/backup`目录中的目录。`test`数据库目录被列出，如图 5-27 所示。

![A978-1-4842-1830-3_5_Fig27_HTML.jpg](img/A978-1-4842-1830-3_5_Fig27_HTML.jpg)

图 5-27。Listing the test Database

运行下面的`mongorestore`命令，将从`/data/backup/test`导出的数据恢复到`testrestore`数据库。

```
mongorestore --db testrestore /data/backup/test
```

`/data/backup/test`目录数据被恢复到`testrestore`数据库中，如图 5-28 所示。

![A978-1-4842-1830-3_5_Fig28_HTML.jpg](img/A978-1-4842-1830-3_5_Fig28_HTML.jpg)

图 5-28。Restoring a Database

使用以下命令连接到 MongoDB shell。

```
mongo localhost:27017/testrestore
```

MongoDB shell 的启动如图 5-29 所示。

![A978-1-4842-1830-3_5_Fig29_HTML.jpg](img/A978-1-4842-1830-3_5_Fig29_HTML.jpg)

图 5-29。Connecting to the Restored Database

使用以下命令列出数据库。

```
show dbs
```

当我们将备份恢复到`testrestore`数据库时，之前导出的`mongodb`数据库会被列出，如图 5-30 所示。

![A978-1-4842-1830-3_5_Fig30_HTML.jpg](img/A978-1-4842-1830-3_5_Fig30_HTML.jpg)

图 5-30。Listing the Restored Database

将数据库名称设置为`mongodb`。

```
use mongodb
```

列出收藏。

```
show collections
```

查询`catalog`集合中的文档。

```
db.catalog.find()
```

前述命令的输出如图 5-31 所示。

![A978-1-4842-1830-3_5_Fig31_HTML.jpg](img/A978-1-4842-1830-3_5_Fig31_HTML.jpg)

图 5-31。Listing and Querying the Restored Collection

## 删除文档

`db.collection.remove`方法用于删除文档，其语法如下。

```
db.collection.remove(
<query>,
<justOne>
)
```

例如，删除带有`ObjectId("561ff033380a18f6587b0aa5")`的文档。

```
db.catalog.remove({ _id: ObjectId("561ff033380a18f6587b0aa5") })
```

`WriteResult`中的`nRemoved`为 1，表示有一个文档被移除。在`db.catalog.remove()`方法调用前后运行`db.catalog.find()`方法。在调用`db.catalog.remove()`方法之前，先列出两个文档，之后只列出一个文档，如图 5-32 所示。

![A978-1-4842-1830-3_5_Fig32_HTML.jpg](img/A978-1-4842-1830-3_5_Fig32_HTML.jpg)

图 5-32。

Removing a Single Document

要删除所有文档，向`db.catalog.remove()`方法调用提供一个空文档`{}`。

```
db.catalog.remove({})
```

如图 5-33 所示`nRemoved`值为 2 表示多个文件被移除。

![A978-1-4842-1830-3_5_Fig33_HTML.jpg](img/A978-1-4842-1830-3_5_Fig33_HTML.jpg)

图 5-33。

Removing All Documents

必须为`db.catalog.remove()`方法调用提供一个空的查询文档。如果没有提供空文档`{}`，则会产生一个错误，指示需要进行查询，如图 5-34 所示。

![A978-1-4842-1830-3_5_Fig34_HTML.jpg](img/A978-1-4842-1830-3_5_Fig34_HTML.jpg)

图 5-34。

An empty document must be provided to the remove() method to remove all documents

## 停止和重新启动 MongoDB 数据库

运行 MongoDB 实例的 Docker 容器可以用`docker stop`命令停止。

```
sudo docker stop mongo
```

用下面的命令列出正在运行的 Docker 容器。

```
sudo docker ps
```

用`docker start`命令再次启动 Docker 容器。

```
sudo docker start mongo
```

再次运行以下命令以列出正在运行的容器。

```
sudo docker ps
```

前述命令的输出如图 5-35 所示。停靠容器`mongodb`再次被列为正在运行。

![A978-1-4842-1830-3_5_Fig35_HTML.jpg](img/A978-1-4842-1830-3_5_Fig35_HTML.jpg)

图 5-35。

Listing a Docker Container after Restarting the Container

使用以下命令启动交互式终端，其中使用容器 ID 而不是容器名称。

```
sudo docker exec -it 68fe88ca79fe bash
```

在交互 shell 中用`mongo`命令启动 MongoDB shell，如图 5-36 所示。

![A978-1-4842-1830-3_5_Fig36_HTML.jpg](img/A978-1-4842-1830-3_5_Fig36_HTML.jpg)

图 5-36。

Starting the MongoDB Shell

将数据库设置为`local`并用`show collections`命令列出集合。随后将数据库设置为`mongodb`，并列出收藏。`db.catalog.find()`方法不列出任何文件，如图 5-37 所示。

![A978-1-4842-1830-3_5_Fig37_HTML.jpg](img/A978-1-4842-1830-3_5_Fig37_HTML.jpg)

图 5-37。

Listing Documents in the catalog Collection in local Database

## 退出 Mongo Shell

要退出交互终端，使用“exit”命令，并使用“exit”命令退出 MongoDB shell，也如图 5-38 所示。

![A978-1-4842-1830-3_5_Fig38_HTML.jpg](img/A978-1-4842-1830-3_5_Fig38_HTML.jpg)

图 5-38。

Exiting MongoDB Shell and TTY

## 摘要

在本章中，我们使用 MongoDB 的 Docker 映像在 Docker 容器中运行 MongoDB 实例。我们创建了一个数据库，将集合添加到数据库中，并将文档添加到集合中。我们还查询了 MongoDB 中的文档。我们演示了停止和启动 Docker 容器。我们还备份了一个 MongoDB 数据库，并随后从备份中恢复了数据库。在下一章，我们将讨论在 Docker 容器中运行另一个 NoSQL 数据库 Apache Cassandra。