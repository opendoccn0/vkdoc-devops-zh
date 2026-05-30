# 三、使用 Oracle 数据库

Oracle 数据库是最常用的关系数据库。关系数据库基于固定的模式，存储的基本单位是表。Docker Hub 在公共存储库中有几个针对 Oracle 数据库的 Docker 映像。在本章中，我们将使用 Oracle 数据库的 Docker 映像在 Linux 上安装和使用数据库。本章包括以下几节。

*   设置环境
*   启动 Oracle 数据库
*   列出容器日志
*   正在启动 SQL* Plus
*   创建用户
*   创建数据库表
*   正在删除 Oracle 数据库

## 设置环境

本章需要以下软件。

*   Docker 引擎(使用 1.8 版)
*   oracle 数据库的 docker image

我们使用了一个 Amazon EC2 实例，使用 Red Hat Linux 7 作为操作系统。首先，SSH 登录到 Amazon EC2 实例。对于不同的用户，IP 地址是不同的。

`ssh -i "docker.pem" ec2-user@54.175.172.33`

查找 Docker 引擎的状态。

`sudo service docker status`

如果 Docker 引擎没有运行，请启动 Docker 服务。

`sudo service docker start`

下载`sath89/oracle-xe-11g` Docker 映像。

`sudo docker pull sath89/oracle-xe-11g`

下载`sath89/oracle-xe-11g`的最新映像，如图 3-1 所示。

![A978-1-4842-1830-3_3_Fig1_HTML.jpg](img/A978-1-4842-1830-3_3_Fig1_HTML.jpg)

图 3-1。Downloading Docker Image for Oracle Database

列出 Docker 映像。

`sudo docker images`

`sath89/oracle-xe-11g` 映像被列出，如图 3-2 所示。

![A978-1-4842-1830-3_3_Fig2_HTML.jpg](img/A978-1-4842-1830-3_3_Fig2_HTML.jpg)

图 3-2。Listing Docker Images

## 启动 Oracle 数据库

接下来，用`docker run`命令在 Docker 容器中启动一个 Oracle 数据库实例。为 Oracle Application Express 管理控制台指定 8080 端口，为 Oracle 数据库监听程序指定 1521 端口。用`–name`选项指定容器名称。

`docker run --name orcldb -d -p 8080:8080 -p 1521:1521 sath89/oracle-xe-11g`

Oracle 数据库在 Docker 容器中启动，如图 3-3 所示。

![A978-1-4842-1830-3_3_Fig3_HTML.jpg](img/A978-1-4842-1830-3_3_Fig3_HTML.jpg)

图 3-3。Starting Oracle Database in a Docker Container

用下面的命令列出 Docker 容器。

`sudo docker ps`

`orcldb`容器被列出，如图 3-4 所示。

![A978-1-4842-1830-3_3_Fig4_HTML.jpg](img/A978-1-4842-1830-3_3_Fig4_HTML.jpg)

图 3-4。Listing Docker Containers that are Running

Oracle 数据库的主机名、端口、SID、用户名和口令如下。

`hostname: localhost`
`port: 1521`
`sid: xe`
`username: system`
`password: oracle`

## 列出容器日志

要列出容器日志，运行`docker logs`命令。

`sudo docker logs -f c0fa107a43d2`

容器日志列表如图 3-5 所示。Oracle 数据库日志包括数据库初始化和配置。

![A978-1-4842-1830-3_3_Fig5_HTML.jpg](img/A978-1-4842-1830-3_3_Fig5_HTML.jpg)

图 3-5。Listing Docker Container Log

更详细的 Docker 容器日志如下。

```
[ec2-user@ip-172-30-1-192 ∼]$ sudo docker logs -f c0fa107a43d2
Database not initialized. Initializing database.
Setting up:
processes=500
sessions=555
transactions=610
If you want to use different parameters set processes, sessions, transactions env variables and consider this formula:
processes=x
sessions=x*1.1+5
transactions=sessions*1.1
Oracle Database 11g Express Edition Configuration
-------------------------------------------------
This will configure on-boot properties of Oracle Database 11g Express
Edition.  The following questions will determine whether the database should
be starting upon system boot, the ports it will use, and the passwords that
will be used for database accounts.  Press <Enter> to accept the defaults.
Ctrl-C will abort.
Specify the HTTP port that will be used for Oracle Application Express [8080]:
Specify a port that will be used for the database listener [1521]:
Specify a password to be used for database accounts.  Note that the same
password will be used for SYS and SYSTEM.  Oracle recommends the use of
different passwords for each database account.  This can be done after
initial configuration:
Confirm the password:
Do you want Oracle Database 11g Express Edition to be started on boot (y/n) [y]:
Starting Oracle Net Listener...Done
Configuring database...Done
Starting Oracle Database 11g Express Edition instance...Done
Installation completed successfully.
Database initialized. Please visit http://#containeer:8080/apex to proceed with configuration
Oracle Database 11g Express Edition instance is already started
Database ready to use. Enjoy! ;)
[ec2-user@ip-172-30-1-192 ∼]$
```

## 正在启动 SQL* Plus

使用以下命令启动交互式 shell。容器 ID 很可能不同。

`sudo docker exec -it c0fa107a43d2 bash`

关于 bash 的更多细节请参考 [`http://www.gnu.org/software/bash/manual/bash.html#Bash-Startup-Files`](http://www.gnu.org/software/bash/manual/bash.html#Bash-Startup-Files)。在 tty 中运行以下命令。术语“tty”、“交互式外壳”和“交互式终端”可以互换使用。

`sqlplus`

当提示输入如图 3-6 所示的用户名时，指定“系统”。

![A978-1-4842-1830-3_3_Fig6_HTML.jpg](img/A978-1-4842-1830-3_3_Fig6_HTML.jpg)

图 3-6。Starting SQL*Plus

当提示输入密码时，请指定“oracle”。与 Oracle Database 11g Express 建立连接。SQL*Plus 启动，显示 SQL >提示符，如图 3-7 所示。

![A978-1-4842-1830-3_3_Fig7_HTML.jpg](img/A978-1-4842-1830-3_3_Fig7_HTML.jpg)

图 3-7。SQL*Plus Shell Prompt

我们使用容器 id 来启动交互式 tty 终端。或者，容器名称可以如下使用。

`sudo docker exec -it orcldb bash`

## 创建用户

要创建一个名为`OE`的用户，在`SYSTEM`表空间上拥有无限配额，密码为“OE ”,运行以下命令。

`SQL> CREATE USER OE QUOTA UNLIMITED ON SYSTEM IDENTIFIED BY OE;`

`Grant the CONNECT and RESOURCE roles to the OE user.`

`GRANT CONNECT, RESOURCE TO OE;`

创建用户“OE”并授予角色，如图 3-8 所示。

![A978-1-4842-1830-3_3_Fig8_HTML.jpg](img/A978-1-4842-1830-3_3_Fig8_HTML.jpg)

图 3-8。Creating User OE

## 创建数据库表

使用以下 SQL 语句在“OE”模式中创建一个名为“Catalog”的数据库。

`SQL> CREATE TABLE OE.Catalog(CatalogId INTEGER PRIMARY KEY,Journal VARCHAR2(25),Publisher VARCHAR2(25),Edition VARCHAR2(25),Title VARCHAR2(45),Author VARCHAR2(25));`

表格“目录”被创建，如图 3-9 所示。

![A978-1-4842-1830-3_3_Fig9_HTML.jpg](img/A978-1-4842-1830-3_3_Fig9_HTML.jpg)

图 3-9。Creating Oracle Database Table OE.Catalog

使用下面的`INSERT` SQL 语句将数据添加到目录表中。

`SQL> INSERT INTO OE.Catalog VALUES('1','Oracle Magazine','Oracle Publishing','November December 2013','Engineering as a Service','David A. Kelly');`

增加一行数据，如图 3-10 所示。

![A978-1-4842-1830-3_3_Fig10_HTML.jpg](img/A978-1-4842-1830-3_3_Fig10_HTML.jpg)

图 3-10。Adding Data to OE.Catalog Table

使用下面的`SELECT`语句运行 SQL 查询。

`SQL> SELECT * FROM OE.CATALOG;`

添加的一行数据被列出，如图 3-11 所示。

![A978-1-4842-1830-3_3_Fig11_HTML.jpg](img/A978-1-4842-1830-3_3_Fig11_HTML.jpg)

图 3-11。Running a SQL Query

要退出 SQL*Plus，指定退出命令，如图 3-12 所示。

![A978-1-4842-1830-3_3_Fig12_HTML.jpg](img/A978-1-4842-1830-3_3_Fig12_HTML.jpg)

图 3-12。Exiting SQL*Plus

## 正在删除 Oracle 数据库

要删除运行 Oracle 数据库实例的容器，运行下面的`docker rm`命令。

`sudo docker rm c0fa107a43d2`

要删除 Docker 映像 sath89/oracle-xe-11g，请运行以下命令。

`sudo docker rmi sath89/oracle-xe-11g`

Docker 容器和映像被移除，如图 3-13 所示。

![A978-1-4842-1830-3_3_Fig13_HTML.jpg](img/A978-1-4842-1830-3_3_Fig13_HTML.jpg)

图 3-13。Removing Docker Image

## 摘要

在本章中，我们使用 Docker 映像在 Amazon EC2 实例上安装 Oracle Database 11g XE。我们登录到 SQL*Plus 并创建了一个数据库表来演示 Docker 容器中运行的 Oracle 数据库的使用。在下一章，我们将在 Docker 容器中运行 MySQL 数据库。