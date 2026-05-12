# 这个示例中的 `my_users` 表非常基础，但它包含了创建任何其他数据库表时会使用的相同结构。MariaDB 提供的选项远不止此处展示的这些。请访问 [`www.mariadb.org`](http://www.mariadb.org) 了解更多信息。

> **注意**  
> 我在示例中使用的字段名称是标准化的。下划线或驼峰命名法很常见，因为它们易于阅读和记忆。从一开始就保持一致可以帮助你避免日后遇到麻烦。

为了确认你的表是按预期创建的，请以 `webuser` 用户身份登录并输入以下命令：

```
$ sudo mysql -u webuser -p
MariaDB [(none)]> USE mydatabase;
MariaDB [mydatabase]> SHOW tables;
+----------------------+
| Tables_in_mydatabase |
+----------------------+
| my_users             |
+----------------------+
MariaDB [mydatabase]> DESCRIBE my_users;
+------------+-------------+------+-----+---------+----------------+
| Field      | Type        | Null | Key | Default | Extra          |
+------------+-------------+------+-----+---------+----------------+
| user_id    | int(3)      | NO   | PRI | NULL    | auto_increment |
| user_first | varchar(30) | NO   |     | NULL    |                |
| user_last  | varchar(30) | NO   |     | NULL    |                |
+------------+-------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)
```

`SHOW tables;` 命令用于显示数据库中所有表，类似于 `SHOW databases;` 命令显示所有数据库。`DESCRIBE my_users;` 命令输出表本身的结构，以便你检查一切是否符合预期。请务必在操作过程中随时确认，确保你的实验一切正常。

## 向表添加数据

数据库表灵活且强大，但如果没有数据行，它们就没什么价值。如前所述，MariaDB 表由行和列组成。创建表定义了列；`INSERT` 语句则负责添加行。

每个 `INSERT` 语句都会指明要添加的表、列和列数据，其形式如下：

```
INSERT INTO <table> (<column1>, <column2>) VALUES ('<value1>', '<value2>');
```

列名和列值之间存在明确的对应关系。MariaDB 会将 *value1* 插入到 *column1*，以此类推。每个列都被设置为特定的字段类型，例如 *text*、*integer* 或 *date*，类型不匹配可能会导致 SQL 查询无法执行。字符串和日期值需要用单引号括起来。整数则不需要。保持条理清晰，确保你正确插入所有数据。

以 `webuser` 身份登录 MariaDB，并连接到 `mydatabase` 来添加你的第一行数据：

```
MariaDB [none]> USE mydatabase;
MariaDB [mydatabase]> INSERT INTO my_users (user_first, user_last) VALUES ('John', 'Adams');
```

注意，`user_id` 并未包含在字段或值列表中。这是因为它被设置为自动递增——每当添加新行时，整数将增加一——并且会由 MariaDB 自动插入。

你可以使用上箭头键查看上一条命令，然后重复运行此查询几次，并相应更改 `VALUES` 项，如下所示：

```
INSERT INTO my_users (user_first, user_last) VALUES ('Betsy', 'Ross');
INSERT INTO my_users (user_first, user_last) VALUES ('George', 'Washington');
INSERT INTO my_users (user_first, user_last) VALUES ('Ben', 'Franklin');
INSERT INTO my_users (user_first, user_last) VALUES ('Thomas', 'Jefferson');
```

现在你已经有了一些数据行，使用 `SELECT` 语句来显示这些值。其形式为 `SELECT <字段名> FROM <表名> WHERE <条件>`，字段名可以是逗号分隔的列名列表，也可以是用来显示所有字段的星号：

```
MariaDB [mydatabase]> SELECT * FROM my_users;
+---------+------------+------------+
| user_id | user_first | user_last  |
+---------+------------+------------+
|       1 | John       | Adams      |
|       2 | Betsy      | Ross       |
|       3 | George     | Washington |
|       4 | Ben        | Franklin   |
|       5 | Thomas     | Jefferson  |
+---------+------------+------------+
```

`user_id` 随着每一行新数据的添加而自动递增，提供了一个唯一的值。由于该表字段值被设置为 `INT(3)`，因此它可以自动递增到 999。

## 更新表条目

要更改 MariaDB 表中任何行的值，请使用 SQL `WHERE` 子句通过 `user_id`（主键）值引用特定行，以更新和删除条目。更新的形式如下：

```
UPDATE <table> SET <column>='<newvalue>' WHERE <column> = <value>;
```

在此示例中，`WHERE` 子句告诉 MariaDB 只更新具有指定主键值的行中的列值。如果你省略了 `WHERE` 子句，每条记录都会被更新，这通常不是你想要的。

将 `user_first` 的值从 *Thomas* 更改为 *Tom*，以测试更新表条目：

```
MariaDB [mydatabase]> UPDATE my_users SET user_first='Tom' WHERE user_id=5;
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

该行的主键值是 5，因此它被用于 SQL 语句中。由于 `user_first` 字段是字符串，该值用单引号括起来。

现在，当你运行 `SELECT` 语句时，你将看到更改：

```
MariaDB [mydatabase]> SELECT * FROM my_users WHERE user_id=5;
+---------+------------+------------+
| user_id | user_first | user_last  |
+---------+------------+------------+
|       5 | Tom        | Jefferson  |
+---------+------------+------------+
1 row in set (0.00 sec)
```

`WHERE` 子句将输出限制为单行数据，但你可以使用任何字段来限定查询，例如：

```
MariaDB [mydatabase]> SELECT * FROM my_users WHERE user_first LIKE 'T%';
+---------+------------+-----------+
| user_id | user_first | user_last |
+---------+------------+-----------+
|       5 | Tom        | Jefferson |
+---------+------------+-----------+
1 row in set (0.00 sec)
```

此查询通过使用 `LIKE` 命令和 MariaDB 通配符（`%`）将搜索范围限定在 `user_first` 列，表示名字的值必须以 **T** 开头，后面可以跟任意其他字符。可以将 `WHERE` 子句视为一个过滤器，用于将查询结果缩小到你想要的值或表条目。

## 删除表条目

删除行与更新行类似，但要小心。如果你没有使用 `WHERE` 子句限制 SQL 查询，很容易删除数据库表中的所有内容。语法如下所示：

```
DELETE FROM <table> WHERE <column> = <value>;
```

再次使用 `user_id` 列作为参考，来删除 Tom Jefferson 条目：

```
MariaDB [mydatabase]> DELETE FROM my_users WHERE user_id=5;
Query OK, 1 row affected (0.01 sec)
```

现在，当你重新运行 `SELECT` 查询以显示表中的所有值时，Tom Jefferson 消失了：

```
MariaDB [mydatabase]> SELECT * FROM my_users;
+---------+------------+------------+
| user_id | user_first | user_last  |
+---------+------------+------------+
|       1 | John       | Adams      |
|       2 | Betsy      | Ross       |
|       3 | George     | Washington |
|       4 | Ben        | Franklin   |
+---------+------------+------------+
4 rows in set (0.00 sec)
```

如果你执行一条新的 `INSERT` 语句将 Thomas Jefferson 重新添加回表中，并重新运行 `SELECT` 查询，你将看到该条目回来了，但它有了一个新的 `user_id` 值。MariaDB 会从自动递增中断的地方继续，并且永远不会重复使用先前的值，即使该记录后来被删除了。试试看吧！



## 使用 PHP 读取 MariaDB 数据

掌握一点 SQL 知识后，是时候创建一个简单的 PHP 脚本，让它能够查询 MariaDB 数据库并在网页上显示结果了。这项基本能力正是你的 LAMP 架构的核心所在。

在下面的示例中，你将不再创建静态的 HTML 文件，而是创建能够直接从数据库读取内容的 PHP 页面，从而实现基于浏览器的实时交互。

动态内容生成的工作原理是：让 PHP 连接并读取 MariaDB，执行数据库查询，然后将数据显示在网页上。PHP 提供编程逻辑，而结构化查询语言 (SQL) 命令则负责选择要返回的合适 MariaDB 数据。单个 PHP 文件可以根据你或应用程序用户定义的参数来呈现不同的内容。

到目前为止，你一直在使用 MariaDB 通过命令行来操作数据。现在，你将把这些命令交给 PHP（你已在第 5 章中安装并配置了 PHP），让 PHP 与数据库进行通信。你的 PHP 脚本将发起与 MariaDB 的连接，定义一条 SQL 查询，执行该查询，并在网页浏览器中显示结果。

打开一个 shell 并登录到你的 `web.devops.lab` 虚拟机。在这里，你需要在你 `myserver.devops.lab`（你在第 5 章中创建的第二个网站）的文档根目录下，创建一个名为 `index.php` 的 `.php` 文件，即 `/var/www/myserver/index.php`。你的整个应用程序将仅由这一个文件组成，充分运用你 LAMP 架构的强大功能。

将以下典型的 HTML 代码添加到 `index.php` 文件中：

```
➊
My Users

table, th, td {
border: solid 1px #eee;
border-collapse: collapse;
padding: 5px;
}
th {
width: 200px;
background-color: #eee;
}

query($SQL); ➎
echo "\n";
echo "First nameLast name\n"; ➏
while ($row = mysqli_fetch_assoc($result)) { ➐
$user_id = $row['user_id'];
$user_first = $row['user_first'];
$user_last = $row['user_last'];
echo "$user_first$user_last\n"; ➑
};
echo "\n";
?>

```

头部区域与标准 `.xhtml` 页面的头部相同 ➊。我添加了一些可选的层叠样式表 (CSS) 代码，以使输出看起来更美观。在主体部分，`<?php` ➋ 标志着 PHP 代码的开始。在它和结束标记 `?>` 之间的所有内容都是 PHP 代码，包括用于通过 `mysqli_connect()` 连接数据库的 `$host`、`$user`、`$password` 和 `$database` 变量，并将该连接赋值给一个名为 `$link` 的变量 ➌。这些凭证值与你在上一步中创建的凭证和数据库相匹配。内置的 PHP 函数 `mysqli_connect()` 负责协商与 MariaDB 的连接。

下一个元素将你在上一个练习中执行的一条简单 SQL 语句赋值给一个 `$SQL` 变量 ➍，然后该变量与 `$link` 变量一起用于查询数据库，并创建一个存储在名为 `$rs` 的变量中的结果集 ➎。这意味着 PHP 脚本将以 `webuser` 的身份连接到 `mydatabase` 并执行该查询。查询输出作为一个数组存储在 `$rs` 变量中，下一步将格式化内容，使其能够在浏览器中查看。

在迭代并呈现存储在 `$rs` 中的数据之前，我添加了一个标准的 HTML 表格头部 ➏，以使表格看起来更美观。迭代通过一个 PHP `while` 循环 ➐ 完成，并将存储在 `$rs` 数组中的每个值赋值给 PHP 可以使用的变量。这个 `while` 语句相当于告诉脚本：“只要 `$rs` 中还有要显示的数据行，就一直显示它们，直到显示完毕。”每次循环处理数组中的一个新元素时，它都会根据 `my_users` 数据库表中的列，将其值赋值给一个新的变量。

最后，PHP 脚本在变量周围包裹一些 HTML 代码，以整齐的行和列形式呈现输出 ➑。HTML 表格元素用 `</table>` 闭合，PHP 部分用 `?>` 闭合，文件以标准的 HTML 标签 `</body>` 和 `</html>` 结束。

为了简化这个文件，我省略了一些错误检查，但它包含了查看数据库表内容所需的所有必要元素。打开浏览器，访问 [`myserver.devops.lab`](http://myserver.devops.lab) 即可看到结果。

## 容器化

如果你只需要一个独立的数据库，那么制作一个 MariaDB 容器可能很简单。但对于这个示例，你既需要 MariaDB，也需要一个带有 PHP 的 Apache 服务器。这可以通过创建两个能够相互通信并共享持久卷的 Docker 容器来实现。尽管每个容器都是独立的，但最终结果——一个完整的 LAMP 架构——将是最终产物。

与第 5 章的示例一样，你将能够把这些容器部署在你的 `docker.devops.lab` 主机上。但与之前的示例不同的是，你将使用原始的 Docker 镜像（直接从 Docker Hub 下载）以及一个定制的容器。

### 创建 PHP 容器

可以为 PHP 和 Apache 分别创建独立的容器，但也有一个 Docker 镜像将两者结合在了一起。你将在 Dockerfile 中使用这个镜像。对于 MariaDB，你将使用公共镜像，这意味着你无需为其创建单独的 Dockerfile。你还需要创建一个配套容器来运行 Adminer，这是一个可用于与 MariaDB 数据库交互的图形工具。

在你的工作目录中，在你的主目录下创建一个名为 `lamp` 的新文件夹，并在其中创建一个名为 `php` 的子目录：

```
$ cd ~
$ mkdir -p lamp/php
```

在 `lamp/php` 文件夹中，创建一个包含以下内容的 Dockerfile：

```
FROM php:8.0-apache
RUN docker-php-ext-install mysqli
WORKDIR /var/www/html
COPY index.php index.php
EXPOSE 80
```

如 `FROM` 语句所示，这将使用内置了 Apache 的 PHP 8.0 镜像。`RUN` 命令安装并启用 `mysqli` 模块，你应当还记得，这是你在虚拟机上手动设置服务器时安装的 Apache 模块之一。如果没有这条 `RUN` 语句，`index.php` 脚本将因缺少此模块而运行失败。

Dockerfile 的其余部分不言而喻。它将 `/var/www/html` 设置为工作目录，你将把 `index.php` 文件从你的工作站目录复制到此目录。暴露端口 80 可确保你的小型 Web 应用能够被访问到。



### 创建 MariaDB 和 Adminer

保存你的 *php* Dockerfile，并复制之前示例中使用的 `index.php` 文件，创建一个新的 `index.php` 文件。除了一处编辑外，其余内容完全相同。将以下行：

```
$host = "localhost";
改为
$host = "db";
```

这很有必要，因为该容器将使用 `db` 作为其主机名（而非 `localhost`）。将此 `index.php` 文件保存到 `lamp/php/` 目录中。

完成这两个文件后，在你的 `/lamp` 文件夹根目录下创建一个新的 `docker-compose.yml` 文件。该文件将定义容器化 LAMP 堆栈的其余部分。文件内容应如下所示：

```yaml
version: '3.3'
volumes:
wwwroot:
database:
services:
php:
build: ./php
container_name: php-apache
privileged: true
volumes:
- wwwroot:/var/www/html
networks:
- frontend
- backend
ports:
- 80:80
db:
image: mariadb
container_name: db
environment:
- MYSQL_ROOT_PASSWORD: "mypassword"
- MYSQL_DATABASE: "mydatabase"
volumes:
- database:/var/lib/mysql
networks:
- backend
adminer:
image: adminer
container_name: adminer
ports:
- 8080:8080
networks:
- frontend
- backend
networks:
frontend:
backend:
```

请注意，文件以 `volumes:` 条目开头，定义了你在此示例中需要的两个持久化卷。`wwwroot` 卷用于存储你想要保留的 `php-apache` 容器内容；`database` 卷用于保存 MariaDB 数据文件。持久化卷即使在容器停止并重新启动后也能保留其内容。如果没有这些，你的数据库和 `/var/www/html` 目录每次都会被清空。如果你计划即使关闭后也保留这些内容，这可能不是你想要的。

在 `services:` 部分，你定义了三个容器：`php-apache`、`db` 和 `adminer`。第一个容器基于你在上一步创建的 `Dockerfile` 内容构建镜像。它被赋予了一个名称（`php-apache`），设置为特权容器，并分配了两个网络：`frontend` 和 `backend`。当你稍后构建镜像时，Docker 将创建这些网络，并使容器能够相互通信。`frontend` 网络用于外部流量（例如有人访问你的应用程序），而 `backend` 网络仅用于本地容器间的通信。这是一项很好的安全措施，意味着 MariaDB 服务器永远不会在 Docker 主机外部直接可用，但使用它的容器——`php-apache` 和 `adminer`——可以访问它。

`db` 服务略有不同。它没有使用 `build:` 指令引用本地 Dockerfile，而是使用 `image:` 指令获取并使用最新版本的 MariaDB。在生产环境中，你还可以使用像 `mariadb:10.7.1` 这样的标签来设置你想要的版本。为了清晰起见，我将其省略了。容器被赋予一个名称，然后标识了一些环境变量。这些变量将被传递给 MariaDB，以便为你设置密码和 `mydatabase` 值。以这种格式输入的条目并不安全。在生产环境中，你应该使用 Docker secrets 或 secrets 文件来混淆你的敏感数据。

容器的 `volumes:` 指令使用之前创建的卷，该卷指向容器内部的 `/var/lib/mysql` 目录。这是 MariaDB 存储数据文件的地方。通过添加这一行，你告诉 Docker 创建一个卷，即使容器关闭并重新启动后，该卷仍对容器保持可用。请注意，该容器的 `networks:` 仅设置为 `backend`。

第三个容器构建并部署 Adminer。与 MariaDB 容器类似，它直接从 Docker Hub 镜像构建。无需本地 Dockerfile 来配置它。容器被赋予一个名称；由于 Adminer 运行在 8080 端口上，因此开放了该端口。请注意，此容器同时定义了 `frontend` 和 `backend` 网络，这允许用户访问基于 Web 的管理面板，并允许 Adminer 内部与 `db` 容器化数据库进行通信。

`docker-compose.yml` 中的最后一项定义了网络。格式与定义卷非常相似。这些网络将在接下来的 `docker-compose` 步骤中被创建。

### 启动你的容器化堆栈

所有工作完成后，你现在就可以启动容器化堆栈和你的小型 PHP 应用程序了。请记住，首次执行此操作时，Docker 将需要下载你本地机器上尚不可用的任何镜像，因此首次启动需要一些时间。一旦这些镜像在本地，未来所有启动都会快得多。

在 `docker.devlops.lab` 主机上，输入以下命令：

```
$ cd ~/lamp
$ docker-compose up -d
```

这将下载容器所需的镜像，配置它们，复制你的 `index.php` 文件，并启动容器。如果你将浏览器指向你的 Docker VM，应该会看到一个带有些 PHP 错误的基本页面。这是因为你的 MariaDB 容器中尚未创建数据库、表或内容。你现在可以通过 Adminer 界面，或者在 Docker 主机上执行以下命令来完成此操作，该命令将导入所有必要的 SQL 语句，以创建和填充你的数据库，文件名称为 `mydatabase.sql`。

如代码清单 6-1 所示，`mydatabase.sql` 包含你之前在虚拟机示例中使用的所有命令。

```sql
SET NAMES utf8;
SET time_zone = '+00:00';
SET foreign_key_checks = 0;
SET sql_mode = 'NO_AUTO_VALUE_ON_ZERO';
SET NAMES utf8mb4;
DROP DATABASE IF EXISTS `mydatabase`;
CREATE DATABASE `mydatabase` /*!40100 DEFAULT CHARACTER SET utf8mb4 */;
USE `mydatabase`;
DROP TABLE IF EXISTS `my_users`;
CREATE TABLE `my_users` (
`user_id` int(3) NOT NULL AUTO_INCREMENT,
`user_first` varchar(30) NOT NULL,
`user_last` varchar(30) NOT NULL,
PRIMARY KEY (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
INSERT INTO `my_users` (`user_id`, `user_first`, `user_last`) VALUES
(1,    'Betsy',    'Ross'),
(2,    'George',   'Washington'),
(3,    'Ben',      'Franklin'),
(4,    'Thomas',   'Jefferson');
CREATE USER 'webuser'@'%' IDENTIFIED BY 'mypassword';
GRANT CREATE, SELECT, INSERT, UPDATE, DELETE ON mydatabase.* TO 'webuser'@'%';
FLUSH PRIVILEGES;
代码清单 6-1
mydatabase.sql 文件的内容
```

Docker 有一种无需实际为你启动 shell 即可与正在运行的容器交互的方式。以下命令登录到容器并运行一个 MySQL 命令，即导入本地的 `mydatabase.sql` 内容：

```
$ docker exec -i db mysql -uroot -ppassword mydatabase < mydatabase.sql
```



### 试用 Adminer

由于 `Adminer` 被设置为监听 `8080` 端口，请在浏览器中访问 [`http://docker.devops.lab:8080`](http://docker.devops.lab:8080)。你将看到登录页面，如图 6-1 所示。

![](img/523999_1_En_6_Fig1_HTML.jpg)

一个简单的登录界面，包含系统信息、服务器、用户名、密码、数据库字段，以及一个带有“永久登录”选项的登录按钮。

图 6-1

Adminer 登录界面

与前面的示例类似，在服务器字段输入容器名称（`db`），用户名输入 `root`，密码输入 `password`。这些值与你在 `docker-compose.yml` 文件中设置的值相同。

登录后，你可以创建一个名为 `mydatabase` 的新数据库，创建一个名为 `my_users` 的表，并插入数据行。你可以使用本章前面提供的 SQL 命令，也可以使用 `Adminer` 的图形界面来执行这些操作。此处不再赘述 `Adminer` 的具体细节，欢迎自行探索其功能。它是一个用于操作 `MariaDB` 及其他数据库的便捷易用工具。

创建好数据库和表，并授予 `webuser` 用户访问权限后，返回浏览器并访问 [`http://docker.devops.lab`](http://docker.devops.lab)。结果应如图 6-2 所示，显示与你在虚拟机示例中看到的相同内容。

![](img/523999_1_En_6_Fig2_HTML.jpg)

一个包含名字和姓氏列的表，包含以下姓名：Betsy、Ross；George、Washington；Ben、Franklin；Thomas、Jefferson。

图 6-2

使用来自 MariaDB 数据的简易 PHP 应用的结果

操作完成后，你可以在 `lamp/` 目录下使用 `docker-compose` 销毁整个堆栈：

```
$ docker-compose down
```

该命令将停止正在运行的容器，并断开网络和卷的连接。如果你想完全清理系统，可以运行 `docker system prune [-a]`，添加 `-a` 选项以删除所有内容——请谨慎操作！

## 结论

在本章中，你学习了如何使用 `MariaDB` 存储数据，以及如何创建用户、数据库和表。你还学习了如何在命令行中以及通过简单的 PHP 脚本来操作这些数据。最后，你使用 Docker 容器部署了该应用。

这些示例应能帮助你很好地理解 LAMP 堆栈如何用于创建动态应用程序。理解这个基本框架将让你掌握创建各类 Web 应用的感觉；它们不必局限于 LAMP 堆栈。你可以将相同的概念应用于其他编程语言（如 Python）和其他数据库（如 PostgreSQL 或 MongoDB）。

在下一章中，你将学习如何扩展你的简单 PHP 脚本，以便直接从 Web 应用中插入、更新和删除 `MariaDB` 表中的数据库字段和行。

