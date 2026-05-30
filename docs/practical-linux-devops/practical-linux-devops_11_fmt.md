# 6. 安装 MariaDB 并创建一个简单的 Web 应用

在第 5 章中，您部署了 LAMP 技术栈所需的四个组件中的三个，并了解了 Apache 和 PHP 如何在 Linux 主机上协同工作以提供动态内容。在本章中，您将添加数据库组件：MariaDB。您将创建的一个简单应用会从数据库表中读取一些信息并将其显示在浏览器中。

在本章中，您将首先了解一些 MariaDB 和结构化查询语言 (SQL) 的基础知识，了解数据如何存储在数据库中以及如何检索，这为您稍后执行和运行的 PHP 命令奠定了基础。由于在命令行和您的小型 PHP 应用中执行的 SQL 命令语法相同，因此您学到的关于 MariaDB 的一切知识都将适用于编程方面。

MariaDB 是一种流行的开源关系型数据库，为从小型脚本到大型云应用的广泛用例提供支持。它是 MySQL 的增强版（并且是它的“即插即用”替代品），MySQL 在 2008 年被甲骨文公司收购后蓬勃发展起来。

MariaDB 易于学习和使用，既可以独立运行，也可以与多种编程语言结合使用，非常适合任何需要关系型数据库的人——也就是说，数据存储在以行和列组成的表中，这些数据可以独立存在，也可以引用其他表中的数据。一旦定义，这些表就具有结构化和统一性，提供了一种内部完整性，允许您连接相关表并执行复杂的查询，从而一致地返回数据。关系型数据库最适合在您预先知道要存储的数据结构的情况下使用，例如姓名、地址、金额、日期等。

> **注：** 非关系型数据库，也称为 NoSQL 数据库，在您不确定数据结构时提供了灵活性。这被称为非结构化数据。当您试图存储大量包含预先未知的可变元素和大小的数据（例如 Twitter 推文）时，此类数据库非常有用。使用 NoSQL 数据库，您可以在使用过程中定义数据结构。

在本章的示例中，您将创建结构化数据，预先确定数据库中每个字段（或列）的大小和类型。

## 设置并登录到 MariaDB

在 Linux 上安装 MariaDB 很简单，它为您提供了从命令行访问数据库以及通过 PHP 脚本与之交互所需的一切。

登录到您的 Web 服务器并输入以下命令：

```
$ sudo apt update && sudo apt upgrade -y
$ sudo apt install mariadb-server
```

这将更新您的系统，并安装 `mysql` 和 `mysqladmin` 以及许多脚本和默认配置。`/usr/bin/mariadb` 的一个软链接将指向主数据库二进制文件 `/usr/bin/mysql`。即使您使用的是 MariaDB，在底层它通常仍沿用 MySQL 的命名约定。因此，从命令行执行 `mariadb` 或 `mysql` 的效果是相同的。

> **注：** 当您使用 MariaDB 时，您会注意到许多命令与 MySQL 中的类似，因为 MariaDB 基本遵循 SQL 命名约定。例如，您可以使用 `mariadb` 或 `mysql` 从命令行启动数据库。然而，某些 SQL 命令确实存在差异，因此，在本书中，您将使用 MariaDB SQL 语句。

要使用 MariaDB，您需要为数据库的 `root` 用户设置一个初始密码。如果不这样做，数据库将无法访问，您也就无法用它做太多事情。创建 `root` 用户后，您可以创建其他非 `root` 用户、数据库和表，并且能够运行任意数量的 SQL 查询来为用户创建和分配权限，以及插入、选择、更新和修改数据。虽然您最初会以 `root` 身份运行命令，但稍后您将创建一个权限较少的用户，以避免例行数据库查询都使用 `root` 账号——这是一种安全隐患，可能对您的数据库造成严重破坏。

登录到您的 `web.devops.lab` 服务器（您之前已在上面安装了 MariaDB 服务器），然后输入以下内容来设置 `root` 密码：

```
$ sudo mysql_secure_installation
```

此命令会提示您输入密码，并询问一些后续问题，旨在保护您的数据库安装安全，例如移除匿名用户、禁止远程 `root` 登录以及移除测试数据库。对这些问题的提示以及最后一个关于是否要重新加载权限表（这将应用并保存您的配置）的问题，请回答 **Y**。

> **注：** 请务必记下您使用的密码。虽然可以重置 `root` 密码，但如果忘记密码，处理起来会非常麻烦。

如果您现在从命令行运行 `systemctl status mariadb`，应该会看到数据库服务器已启动并正在运行。当您的服务器启动时，它也会自动启动，并且每次您启动或重启 `web.devops.lab` 服务器时，它都会在后台运行。

以 `root` 身份并使用刚刚创建的密码从命令行登录到 MariaDB：

```
$ sudo mysql -u root -p
Enter password:
```

`-p` 标志允许您私下输入密码，而不以明文形式显示。这比在可能被其他想通过使用 `history` 命令查看您命令的登录用户读取到的地方输入密码要安全得多。

登录后，命令行提示符会发生变化，表明您已不再处于 Bash shell 环境中，而是在 MariaDB 环境中：

```
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 48
--snip--
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MariaDB [(none)]>
```

MariaDB 提示符在 `(none)` 周围包含方括号，表示您尚未连接到特定的数据库，也称为 *模式 (schema)*。

## 基本 SQL 命令

从此刻起，你将作为 `root` 用户直接与不同的 MariaDB 数据库交互，并执行 SQL 命令。如果你不熟悉这门语言也不必担心。你只需要掌握少量命令，而且随时可以在 MariaDB 命令行中运行 `help` 获取帮助。

输入 SQL 命令时，字符大小写不影响执行，但最佳实践是将 SQL 命令用大写输入，参数用小写。请务必以分号（`;`）结束所有命令，以告知 MariaDB 你的查询输入完毕。如果在按回车键前遗漏了分号，系统会跳转到新行，意味着 MariaDB 正在等待你继续输入查询内容。

要显示 MariaDB 自动安装的可用数据库，可以输入 `SHOW` 命令并加上 `databases` 参数：

```
MariaDB [(none)]> SHOW databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
+--------------------+
3 rows in set (0.00 sec)
```

默认安装的三个主要数据库（`information_schema`、`mysql` 和 `performance_schema`）包含了 MariaDB 基础配置的数据。它们设定了数据库系统的默认参数，无需修改，但你可以像查询之后创建的任何数据库一样查询它们。

我们来对内置 `mysql` 数据库中的 `user` 表做一个简单查询，该表存储了所有现有 MariaDB 用户的数据。`SELECT` 命令是你经常使用的命令之一（与 `FROM` 配合使用），用于显示存储在一个或多个表中的数据：

```
MariaDB [(none)]> SELECT host, user FROM mysql.user;
+-----------+------+
| host      | user |
+-----------+------+
| localhost | root |
+-----------+------+
1 row in set (0.00 sec)
```

在 SQL 的 `SELECT` 语句中，`FROM` 指定了你想要查询的数据库和表，格式为 `database.table`。这个例子告诉 MariaDB 从 `mysql` 数据库的 `user` 表中选择 `host` 和 `user` 列的值。`SELECT` 语句的输出显示了这两列的标题以及值 `localhost` 和 `root`，这表明 `'root'@'localhost'` 用户已创建，并且其权限设置为仅接受来自 `localhost` 的请求。这很合理，因为你在之前的安装过程中已禁用了远程 `root` 登录。

要连接到特定数据库，请使用 `USE mysql;` 命令，这将使你进入 `mysql` 数据库的上下文。此后，运行 `SELECT` 命令时，`FROM` 参数中无需再加 `mysql.` 前缀。连接到特定数据库可以缩短你的命令，并让你清楚当前所在的位置。

运行 `USE` 命令，注意 MariaDB 提示符中所示的上下文如何变化：

```
MariaDB [(none)]> USE mysql;
MariaDB [mysql]> SELECT host, user FROM user;
```

`SELECT` 查询的输出将与之前稍长的查询相同。

## 创建 MariaDB 用户并设置权限

为你的数据库创建非 root 的 MariaDB 用户，与在 Linux 系统上创建非 root 用户同样重要。这些用户被允许运行常规的 SQL 命令，而不具备 root 用户的所有权限，这样更安全、更有保障。

与 Linux 系统的用户名类似，你可以为普通的 MariaDB 用户指定几乎任何名称。我喜欢创建能描述其用途的用户名。在这种情况下，你将创建用户 `webuser`，以便稍后用于你的 Web 应用程序。

语法包含 `username` 和 `hostname`，在此示例中，这将授予用户仅从 `localhost`（而非任何外部主机）连接到 MariaDB 的权限。以 root 用户身份重新登录 MariaDB，然后执行以下命令：

```
$ sudo mysql -u root -p
MariaDB [(none)]> CREATE USER 'webuser'@'localhost' IDENTIFIED BY 'mypassword';
Query OK, 0 rows affected (0.00 sec)
```

这将创建 `webuser` 用户，设置 `mypassword` 为密码，并将连接限制为仅限 `localhost`。如果你希望从具有不同 IP 地址的其他虚拟机或服务器执行数据库查询，可以将 `localhost` 替换为单个 IP 地址、整个 IP 范围（如 `10.128.1.0/24`）或使用 `%` 通配符允许来自任何地方的连接。最后一种选项以及将密码设置为 `mypassword` 的做法并不安全，不应在生产环境中使用。

你可以创建具有不同主机的相同用户，例如 `'webuser'@'localhost'` 和 `'webuser'@'10.128.1.10'`，以授予从两个特定主机访问数据库的权限。这种组合是保护数据访问安全的好方法。

要创建一个能访问整个实验室网络的用户（本例中显示为 `jadams`），请输入以下命令：

```
MariaDB [(none)]> CREATE USER 'jadams'@'10.128.1.0/24' IDENTIFIED BY 'mypassword';
Query OK, 0 rows affected (0.00 sec)
```

如果你重新运行之前执行的 SQL 查询，将会看到你创建的新用户：

```
MariaDB [(none)]> SELECT host, user FROM mysql.user;
+---------------+----------+
| host          | user     |
+---------------+----------+
| 10.128.1.0/24 | jadams   |
| localhost     | root     |
| localhost     | webuser  |
+---------------+----------+
3 rows in set (0.00 sec)
```

输出显示我现在拥有 `root`、`webuser` 和 `jadams` 用户。注意，`jadams` 拥有从实验室子网 `10.128.1.0/24` 上任何机器连接的权限。此查询结果中的行和列展示了 MariaDB 呈现表数据的方式。

下一步是运行 `FLUSH PRIVILEGES;` 以提交更改，然后注销 `root` 用户，并以 `webuser` 用户身份重新登录：

```
MariaDB [(none)]> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.000 sec)
MariaDB [(none)]> EXIT;
Bye
$ sudo mysql -u webuser -p
Enter password:
```

当你返回 MariaDB 后，重新运行 `SHOW databases;` 查询。你将只看到 `information_schema` 数据库。这是因为 `webuser` 还没有查看或访问其他任何内容的权限。我们来改变这一状况，创建一个新数据库并授予 `webuser` 使用它的权限。

## 创建测试用 MariaDB 数据库

现在，你将创建一个自定义数据库，为 `webuser` 授予权限，并构建你的第一个数据库表。你可以重复执行这些步骤，创建任意数量的数据库来满足需求。由于 `webuser` 目前没有任何操作权限，你需要先 `EXIT;` 退出 MariaDB，然后以 root 用户身份重新登录来执行这些步骤。

以 MariaDB 的 `root` 用户身份，执行一个 `CREATE` 查询来创建新数据库。数据库的名称无关紧要，但如果你没有按照我的示例操作，请记住你设定的名称。创建新数据库后，再次运行 `SHOW` 查询，确认新数据库已创建：

```
MariaDB [(none)]> CREATE DATABASE mydatabase;
MariaDB [(none)]> SHOW databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mydatabase         |
| mysql              |
| performance_schema |
+--------------------+
4 rows in set (0.00 sec)
```

输出结果确认你已成功创建名为 `mydatabase` 的新数据库。

这很好，但请记住，你是以 MariaDB `root` 用户身份创建的该数据库；`webuser` 并没有使用它的权限。你需要显式地授予权限，以便 `webuser` 能够对该新数据库进行写入、读取及其他操作。

使用 `USE` 查询连接到 `mydatabase`，然后运行 `GRANT` 查询来分配权限：

```
MariaDB [(none)]> USE mydatabase;
MariaDB [mydatabase]> GRANT CREATE, SELECT, INSERT, UPDATE, DELETE ON mydatabase.* TO 'webuser'@'localhost';
```

SQL 语句中的 `GRANT CREATE`, `SELECT`, `INSERT`, `UPDATE`, `DELETE` 部分授予了 `webuser` 创建表的权限，以及在 `mydatabase` 中查看、添加、更改和删除数据的权限。这意味着 `webuser` 可以按照你的 Web 应用程序所需的所有方式操作数据库，包括创建表以及向表中插入数据。

这只是你可以为用户分配权限的一个示例。你也可以使用 `GRANT ALL` 为用户分配 MariaDB 的所有权限，或者使用通配符（例如 `*.*`）替换特定的数据库名称，以将权限应用于所有现有数据库，例如：

```
MariaDB [mydatabase]> GRANT ALL ON *.* TO 'webuser'@'localhost';
MariaDB [mydatabase]> FLUSH PRIVILEGES
```

退出 MariaDB，然后以 `webuser` 身份重新登录，并执行 `SHOW databases;` 命令，确认该用户拥有正确的权限：

```
MariaDB [(none)]> SHOW databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mydatabase         |
+--------------------+
2 rows in set (0.01 sec)
```

如果你看到类似上面的结果，说明你已成功创建数据库，并且 `webuser` 拥有使用它的正确权限。

## 创建并填充数据库表

在创建 MariaDB 表时，你必须定义每个列的类型和长度。例如，该列是整数类型？文本类型？日期类型？还是其他类型？MariaDB 提供了不同的字段类型，以便你维护数据的完整性。例如，你不能将文本插入到整数字段中，也不能将浮点值（十进制数）插入到整数字段中。在后台，MariaDB 使用这些字段定义来跟踪信息，并保持查询和数据的速度和准确性。

通过定义字段的长度，你就是在告诉 MariaDB 该字段可以容纳的最大字符数。例如，如果你有一个用于存储美国州的表列，那么该字段的长度应不少于 13 个字符，以便能够容纳 Massachusetts（字母数最多的州）中的所有字母。如果你有一个用于存储美国城市的列，则应为其分配长度为 17，以便能够容纳缅因州的 Mooselookmeguntic。字段大小应符合你的意图。太小会导致数据被截断。太长则会导致 MariaDB 预留不必要的空间，从而可能降低查询速度并增加数据库的不必要负担。

考虑到这一点，以 `webuser` 身份登录 MariaDB，并执行命令 `USE mydatabase`，以便你可以在 `mydatabase` 中创建一个名为 `my_users` 的简单表，用于存储名和姓。如果你没有先切换到 `mydatabase`，将会收到错误信息。请记住，表位于数据库内部，MariaDB 需要知道在哪里创建表。在此示例中，该表将包含 `user_id`、`user_first` 和 `user_last` 列。输入以下 SQL 命令：

```
$ sudo mysql -u webuser -p
MariaDB [(none)]> USE mydatabase;
MariaDB [(mydatabase)]> CREATE TABLE my_users (
user_id INT(3) NOT NULL AUTO_INCREMENT, ➊
user_first VARCHAR(30) NOT NULL, ➋
user_last VARCHAR(30) NOT NULL, ➌
PRIMARY KEY ( user_id ) ➍
);
Query OK, 0 rows affected (0.08 sec)
```

对于 `my_users` 表，`user_id` 字段 ➊ 标识每一行数据，因此你需要定义一个自增整数，用于存储引用该行的唯一值。自增意味着每次插入新行数据时，系统会自动为该字段填充一个新的整数值。在某种程度上，它就像一个计数器，因此该字段的长度应足够容纳你最终预计存储在表中的总行数。例如，如果你计划向表中输入 200 个姓名，则定义一个 `INT(3)` 字段，确保 `user_id` 字段至少有三个字符长（200 的每一位数字占一个字符），这可以容纳最大为 999 的整数。如果你将其设置为 `INT(2)`，则该字段能容纳的最大数字是 99。

`my_users` 表中的接下来两个字段将用于存储名和姓的文本：`user_first` ➋；和 `user_last` ➌。列的类型为 `VARCHAR`，长度为 `30`，告诉 MariaDB 确保输入到这些列中的姓名是可变长度字符串，最多 30 个字符。数据库不会为所有 30 个字符预留空间；它只会使用达到该数量所需的空间。这意味着它比使用固定长度的 `CHAR` 字符串类型消耗更少的资源，并且更灵活（也更常见）。

创建 `my_users` 表的 SQL 命令还应定义一个 `PRIMARY KEY` ➍，它是该行数据的唯一标识符，用于确保没有两行可以共享相同的主键值。不允许重复，这保证了不会有两行的 `user_id` 值相同。主键可以由一个字段创建（如此示例中的 `user_id` 整数），也可以由多个列值创建（例如 `user_id`、`user_first` 和 `user_last`）。

示例中每个字段定义中添加的 `NOT NULL` 短语告诉 MariaDB，每当插入新行数据时，这些字段不能为空。如果 SQL 查询缺少这些字段的值，操作将失败，这有助于 MariaDB 确保数据的完整性。