# 用法：`MAINTAINER [作者姓名]`

`MAINTAINER` `Bibin Wilson`

## `RUN`

`RUN` 用于执行 shell 命令。该指令以 Linux 命令作为参数。它会在镜像之上添加一层，并且已提交的更改将可用于 Dockerfile 中的下一条指令。

**语法**

```
# 用法：MAINTAINER [作者姓名]
MAINTAINER Bibin Wilson
```

## `ENV`

`ENV` 用于设置环境变量，并以键值对作为参数。`ENV` 指令设置的变量可供容器内运行的脚本和应用程序使用。Dockerfile 中的这一功能为在 Docker 容器内运行程序提供了更好的灵活性。

**语法**

```
# 用法：ENV 键 值
ENV ACCESS_KEY 45dcdfrY
```

## `CMD`

`CMD` 与 `RUN` 类似，可用于执行特定命令。但是，它在镜像构建过程中不会执行，而是在基于构建的镜像创建容器时执行。例如，如果希望每次基于安装了 Apache 的镜像创建容器时都启动 Apache，可以在 `CMD` 指令中指定启动 Apache 的命令。此外，在一个 Dockerfile 中，只能指定一次 `CMD` 指令。如果指定多次，除了最后一条指令外，其他所有指令都将失效。

**语法**

```
语法：CMD ["可执行文件","参数 1","参数 2"]
CMD ["参数 1","参数 2"]
CMD 命令 参数 1 参数 2
CMD "echo" "Hello World"
```

## `ADD`

`ADD` 指令包含两个参数：源路径和目标路径。该指令将文件从源位置复制到容器的文件系统。如果源路径是 URL，则会从该 URL 下载文件到目标位置。还可以在源路径中使用通配符条目，以复制所有匹配的文件。

**语法**

```
# 用法：ADD [源目录或 URL] [目标目录]
ADD /source_folder /destination_folder
ADD *file* /destination_folder
```

## `COPY`

此指令也用于将文件和文件夹从源路径复制到容器的目标文件系统。但是，`COPY` 指令不支持将 URL 作为源路径。可以使用 `COPY` 指定多个源路径，并将它们复制到目标路径的一个文件夹中。`COPY` 的语法与 `ADD` 相同。

## `EXPOSE`

该指令用于关联指定端口，以实现 Docker 容器与外部世界之间的网络通信。无法使用 `EXPOSE` 定义主机可访问的默认容器端口。主机到容器的端口映射只能通过 `docker run` 命令的 `-p` 标志来完成。

**语法**

```
# 用法：EXPOSE [端口]
EXPOSE 443
EXPOSE [443, 80, 8080]
```

## `ENTRYPOINT`

使用此指令，可以将特定应用程序设置为默认程序，并在每次使用该镜像创建容器时自动启动。

**语法：** 有两种形式：

```
ENTRYPOINT ['可执行文件', '参数 1', '参数 2']
ENTRYPOINT 命令 参数 1 参数 2
```

`ENTRYPOINT` 可以与 `CMD` 配合使用，将“应用程序”从 `CMD` 中移除，只留下将传递给 `ENTRYPOINT` 的参数。

```
CMD "这是传递给 entrypoint 的参数"
ENTRYPOINT echo
```

## `USER`

用于设置运行基于该镜像的容器时需使用的 UID（用户名）。

**语法**

```
# 用法：USER [uid]
USER 543
```

## `VOLUME`

该指令用于将特定文件或目录挂载到容器中。指令中指定的主机目录或文件将在容器创建时被挂载。

**语法**

```
# 用法：VOLUME ["/目录 1", "/目录 2" ..]
VOLUME ["var/log"]
```

## `WORKDIR`

`WORKDIR` 用于为 `RUN`、`CMD` 和 `ENTRYPOINT` 指令设置工作目录。所有命令都将在 `WORKDIR` 指令指定的目录中执行。

**语法**

```
# 用法：WORKDIR /路径
WORKDIR /root
```

## `.dockerignore` 文件

`.dockerignore` 文件类似于 `.gitignore` 文件。所有需要排除的文件和目录均应放在 `.dockerignore` 文件中。它通过换行符分隔的文件和目录列表进行解析。

## Dockerfile 示例

一个典型的 Dockerfile 如下所示。这是一个用于创建 MongoDB 镜像的 Dockerfile。

```
FROM ubuntu
MAINTAINER Bibin Wilson
RUN apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
RUN echo "deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen" | tee -a /etc/apt/sources.list.d/10gen.list
RUN apt-get update
RUN apt-get -y install apt-utils
RUN apt-get -y install mongodb-10gen
CMD ["/usr/bin/mongod", "--config", "/etc/mongodb.conf"]
```

现在，我们将使用上述 Dockerfile 创建一个普通的 MongoDB 镜像。按照下面给出的步骤从 Dockerfile 构建镜像。

1. 创建一个名为 `mongodb` 的目录，`cd` 进入该目录，创建一个名为 `Dockerfile` 的文件，并将上述 Dockerfile 内容复制到该文件中。

```
mkdir mongodb && cd mongodb
touch Dockerfile
nano Dockerfile
```

![](img/00124.jpeg)

2. `docker build` 命令用于构建镜像。要列出与 `docker build` 命令关联的所有选项，请执行以下命令。

```
docker build --help
```

![](img/00125.jpeg)

3. 让我们使用以下命令来构建我们的 MongoDB 镜像。

```
docker build -t mongodb .
```

**注意：** `docker build` 命令关联了一些选项。你可以使用 `docker build --help` 命令查看这些选项。在上述构建命令中，我们使用 `-t` 将镜像命名为 `mongodb`，`.` 表示 Dockerfile 位于当前目录。如果 Dockerfile 位于其他位置，则需要提供 Dockerfile 的绝对路径，而不是 `.`。

![](img/00126.jpeg)

到目前为止，我们已经了解了 Dockerfile 及其选项。我们还学习了如何从 Dockerfile 构建镜像。在下一节中，我们将探讨编写 Dockerfile 的一些最佳实践。

## Dockerfile 最佳实践

在处理 Dockerfile 时，请遵循以下最佳实践。

* 始终让 Dockerfile 的配置尽可能精简。

* 使用 `.dockerignore` 文件排除所有不会包含在构建过程中的文件和目录。例如 `.git` 文件夹。你可以通过将 `.git` 文件夹包含在 `.dockerignore` 文件中来排除它。

* 避免安装所有不必要的软件包，以保持镜像体积最小。

* 每个容器只运行一个进程。为了更好地水平扩展和容器复用，最佳实践是将应用程序解耦。例如，将 Web 应用程序和数据库运行在不同的容器中，并使用 `--link` 标志将它们连接起来。

* Docker Hub 上的许多基础镜像都过于臃肿。为你的 Dockerfile 使用小型基础镜像，并确保使用官方且受信任的最小体积基础镜像。

* 在构建镜像以及在 `FROM` 指令中使用镜像时，使用特定的镜像标签。

* 将所有常见操作分组。例如，使用 `apt-get update` 和 `apt-get install` 配合 `\` 来跨多行编写安装命令。

例如，

```
RUN apt-get update && apt-get install -y \
    git \
    libxml2-dev \
    python \
    build-essential \
    make \
    gcc \
    python-dev \
    locales \
    python-pip
```

* 在构建镜像时使用构建缓存。Docker 在构建镜像时会查找现有镜像以重复使用，而不是构建重复的镜像。如果不想使用构建缓存，可以显式指定 `--no-cache=true` 标志来不使用缓存。

## 使用 Apache 搭建静态网站

在本节中，我们将创建一个 Docker 镜像，并根据该镜像创建运行静态网站的容器。要运行包含静态网站的 Apache 容器，我们需要以下内容。

1.  包含运行 Apache 所需所有规格的 `Dockerfile`。
2.  静态网站文件。
3.  用于配置 Apache 以运行静态网站的 Apache 配置文件。

按照下面给出的步骤启动并运行 Apache 容器。

### 注意事项

注意：你可以从我的 GitHub 仓库中获取上述演示中的 Docker 文件及相关文件。以下是仓库链接：[`github.com/Dockerdemo/apache`](https://github.com/dockerdemo/apache)

### 1. 创建名为 `apache` 的文件夹并进入该目录

`mkdir apache && cd apache`

![](img/00127.jpeg)

### 2. 创建 Docker 文件

`touch Dockerfile`

### 3. 创建名为 `apache-config.conf` 的文件并将以下内容复制到该文件中

```
<VirtualHost *:80>
ServerAdmin admin@yourdomain.com
DocumentRoot /var/www/website
<Directory /var/www/website/>
Options Indexes FollowSymLinks MultiViews
AllowOverride All
Order deny,allow
Allow from all
</Directory>
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

### 4. 从 GitHub 链接将静态网站文件下载到 `apache` 文件夹中

### 5. 将以下代码片段复制到 Docker 文件中

```
FROM ubuntu:latest
MAINTAINER Bibin Wilson <bibin.w@hcl.com>
RUN apt-get update
RUN apt-get -y upgrade
RUN apt-get -y install apache2
ENV APACHE_RUN_USER www-data
ENV APACHE_RUN_GROUP www-data
ENV APACHE_LOG_DIR /var/log/apache2
ENV APACHE_LOCK_DIR /var/lock/apache2
ENV APACHE_PID_FILE /var/run/apache2.pid
EXPOSE 80
ADD website /var/www/website
ADD apache-config.conf /etc/apache2/sites-enabled/000-default.conf
CMD /usr/sbin/apache2ctl -D FOREGROUND
```

以下是对上述 Docker 文件的说明：

-   如果本地服务器上没有基础镜像 `Ubuntu`，则从公共仓库拉取它。
-   更新镜像并使用 `RUN` 安装 `apache2`。
-   设置一些 apache 特定的环境变量，这些变量将被我们使用的自定义 apache 配置文件使用。
-   暴露端口 80。
-   将主机上的 `website` 文件夹添加到容器中的 `/var/www` 位置。
-   将我们创建的自定义 apache 配置文件添加到容器中。
-   最后启动 `apache2` 服务。

### 6. 我们的项目将包含如下图所示的树形结构中的文件

![](img/00128.jpeg)

### 7. 现在我们已经准备好了 Docker 文件、网站文件和 apache 配置文件。下一步是从 Docker 文件构建一个镜像。运行以下 Docker 构建命令，从我们的 `Dockerfile` 构建 apache 镜像

`docker build –t apachedemo .`

![](img/00129.jpeg)

### 8. 现在我们的 apache 镜像已经准备好，我们可以从中创建容器。运行以下 Docker 命令来创建一个新的 apache 容器

`docker run -d -p 80:80 --name staticwebsite apachedemo`

![](img/00130.jpeg)

### 9. 我们有一个正在运行的 apache 容器，其中包含我们的静态网站，端口映射到了 80。你可以通过浏览器使用主机的 IP 或 DNS 在端口 80 上访问该网站

`http://hostip:80`

![](img/00131.jpeg)

该图片显示了我们在 `website` 文件夹中的静态网站。

### 10. 运行 `docker ps` 命令以查看有关该容器的更多信息

![](img/00132.jpeg)

如果你不想每次更新静态网站文件时都重新创建容器，你可以挂载一个包含网站文件的主机文件夹到容器中，而不是将文件复制到容器中。这样，每次你对文件进行更改时，更改都会反映在运行的容器中。

现在，让我们通过将 `website` 文件夹挂载到容器中来创建一个容器。

`-v` 标志用于将卷挂载到容器。执行以下命令，将主机上的 `website` 文件夹作为容器的挂载点创建一个新容器：

`docker run -p 8080:80 -d apachedemo -v /root/apache/website:/var/www/website`

### 创建 MySQL 镜像和容器

在本节中，我们将从一个基础镜像 `Ubuntu` 创建一个 MySQL Docker 镜像。我们将执行以下操作来创建我们的 MySQL 容器：

1.  创建一个包含安装和配置 MySQL 服务器命令的 Docker 文件。
2.  创建一个用于创建用户、数据库和启动服务器的 shell 脚本。
3.  从创建的文件构建一个名为 `mysql` 的镜像。
4.  从 `mysql` 镜像创建一个容器。

**注意：** 你可以从我的 GitHub 仓库获取本教程中的 Docker 文件及相关文件。以下是仓库链接：[`github.com/Dockerdemo/mysql`](https://github.com/dockerdemo/mysql)

让我们开始创建 MySQL 镜像。

1.  创建一个名为 `mysql` 的目录，并进入该目录

    `mkdir mysql && cd mysql`

    ![](img/00133.jpeg)

2.  创建一个名为 `start.sh` 的文件，并将以下 shell 脚本复制到该文件中。此脚本通过读取 `Dockerfile` 中指定的环境变量来创建用户和数据库，然后重启 MySQL 服务器。

```bash
#!/bin/bash

/usr/sbin/mysqld &

sleep 5

echo "Creating user"
echo "CREATE USER '$user' IDENTIFIED BY '$password'" | mysql --default-character-set=utf8
echo "REVOKE ALL PRIVILEGES ON *.* FROM '$user'@'%'; FLUSH PRIVILEGES" | mysql --default-character-set=utf8
echo "GRANT SELECT ON *.* TO '$user'@'%'; FLUSH PRIVILEGES" | mysql --default-character-set=utf8
echo "finished"

if [ "$access" = "WRITE" ]; then
  echo "GRANT ALL PRIVILEGES ON *.* TO '$user'@'%' WITH GRANT OPTION; FLUSH PRIVILEGES" | mysql --default-character-set=utf8
fi

mysqladmin shutdown
/usr/sbin/mysqld
```

上述脚本会创建一个用户，该用户的密码在 `Dockerfile` 中以环境变量的形式指定。你可以在 `if` 块中为用户设置访问权限。在上面的文件中，我们设置了 `WRITE` 权限，即为用户授予了所有权限。最后，脚本会重启 MySQL 服务器。

3.  创建一个 `Dockerfile` 文件，并将以下代码片段复制到该文件中。

```dockerfile
FROM ubuntu:latest

MAINTAINER Bibin Wilson

RUN apt-get update
RUN apt-get upgrade -y
RUN apt-get -y install mysql-client mysql-server curl
RUN sed -i -e"s/^bind-address\s*=\s*127.0.0.1/bind-address = 0.0.0.0/" /etc/mysql/my.cnf

ENV user Docker
ENV password root
ENV access WRITE

ADD ./start.sh /usr/local/bin/start.sh
RUN chmod +x /usr/local/bin/start.sh

EXPOSE 3306
```

以下是 `Dockerfile` 的具体功能说明。

- 更新镜像。

- 安装 MySQL 服务器和客户端。

- 将 `my.cnf` 文件中的绑定地址修改为 `0.0.0.0`，以便实现远程访问。

- 设置一些环境变量，供 `start.sh` 脚本使用。

- 将 `start.sh` 文件添加到镜像中。

- 执行 `start.sh` 脚本。

- 在容器中开放端口 `3306`。

4. 现在我们已经准备好了 `Dockerfile` 和启动脚本。运行以下 Docker 构建命令来创建我们的 MySQL 镜像。

   `docker build –t mysql .`

   ![](img/00134.jpeg)

5. 我们的 MySQL 镜像已经成功构建。你可以使用以下 Docker 命令启动一个 MySQL 容器。

   `docker run -d -p 3306:3306 --name db mysql`

   ![](img/00135.jpeg)

6. 现在，如果你运行 `docker ps` 命令，就能看到正在运行的名为 `db` 的 MySQL 容器。

   `docker ps`

   ![](img/00136.jpeg)

7. 现在，你可以通过容器的 IP 地址来访问数据库。你可以使用 `docker inspect` 命令获取容器的完整信息。通过以下命令可以获取 `db` 容器的 IP 地址。

   `docker inspect --format '{{ .NetworkSettings.IPAddress }}' db`

   其中 `db` 是容器的名称。

   ![](img/00137.jpeg)

8. 要访问 `db` 容器上运行的 MySQL 服务器，你需要在 Docker 宿主机上安装 MySQL 客户端。运行以下 MySQL 命令来访问数据库。请确保使用 `Dockerfile` 中设置的正确用户名和密码。

   ![](img/00138.jpeg)

你可以将此容器作为应用程序的后端数据库使用，只需提供容器 IP 和数据库凭据即可。

如前所述，另一种链接容器的方式是使用 Docker 链接，我们将在后续章节的另一个示例中介绍这种方法。

## 创建 WordPress 容器

在本教程中，我们将演示如何创建 WordPress 镜像来运行 WordPress 容器。

你可以将后端数据库运行在同一个容器中，也可以为数据库使用单独的容器。我们将使用之前创建的独立 MySQL 容器来运行我们的 WordPress 应用。

我们将通过以下步骤来准备好 WordPress 容器。

1. 创建 `Dockerfile`，其中包含安装并运行 WordPress CMS 所需的所有必要组件的规范。

2. 构建 `wordpress` 镜像。

3. 运行 `wordpress` 容器。

注意：你可以从我的 GitHub 仓库中获取示例中的 `Dockerfile` 及相关文件。仓库链接如下：[`github.com/Dockerdemo/wordpress`](https://github.com/dockerdemo/wordpress)

一个典型的 WordPress 安装应满足以下要求：

1. 一个 Web 服务器 – 我们将使用 Apache Web 服务器来运行我们的 WordPress 应用程序。

2. PHP 运行时环境。

3. 后端 SQL 数据库 – 我们将使用之前创建的 `mysql` 容器作为 WordPress 的后端数据库。

让我们开始构建 WordPress 镜像。

1. 创建一个名为 `wordpress` 的目录，并使用以下命令进入该目录：

```
mkdir wordpress && cd wordpress
```

![](img/00139.jpeg)

2. 创建 `Dockerfile`，并将以下代码片段复制到文件中。

```
FROM ubuntu:latest

MAINTAINER Bibin Wilson <bibin.w@hcl.com>

RUN apt-get update

RUN apt-get -y upgrade

RUN apt-get -y install apache2 libapache2-mod-php5 pwgen python-setuptools vim-tiny php5-mysql php5-ldap

RUN apt-get -y install php5-curl php5-gd php5-intl php-pear php5-imagick php5-imap php5-mcrypt php5-memcache php5-ming php5-ps php5-pspell php5-recode php5-sqlite php5-tidy php5-xmlrpc php5-xsl

ENV APACHE_RUN_USER www-data

ENV APACHE_RUN_GROUP www-data

ENV APACHE_LOG_DIR /var/log/apache2

ENV APACHE_LOCK_DIR /var/lock/apache2

ENV APACHE_PID_FILE /var/run/apache2.pid

EXPOSE 80

ADD http://wordpress.org/latest.tar.gz /wordpress.tar.gz

RUN tar xvzf /wordpress.tar.gz

RUN rm -rf /var/www/

RUN mv /wordpress /var/www/

ADD apache-config.conf /etc/apache2/sites-enabled/000-default.conf

CMD /usr/sbin/apache2ctl -D FOREGROUND
```

上述 `Dockerfile` 执行了以下操作：

- 更新镜像。

- 安装 WordPress 所需的 Apache2 和 PHP 组件。

- 为 Apache 设置一些环境变量，这些变量将被与 `Dockerfile` 关联的 Apache 配置文件使用。

- 在容器上暴露端口 80。

- 下载最新的 WordPress 安装文件并将其复制到目标文件夹。

- 将 Apache 配置文件从主机添加到容器。

- 启动 Apache 服务器。

3. 创建 `apache-config.conf` 文件，并将以下代码片段复制到文件中。

```
<VirtualHost *:80>

ServerAdmin admin@yourdomain.com

DocumentRoot /var/www/wordpress

<Directory /var/www/wordpress/>

Options Indexes FollowSymLinks MultiViews

AllowOverride All

Order deny,allow

Allow from all

</Directory>

ErrorLog ${APACHE_LOG_DIR}/error.log

CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

上述配置文件与我们第一个 Apache 演示中创建的配置文件相同。

4. 使用以下命令从 `Dockerfile` 构建 WordPress 镜像。

```
docker build -t wordpress .
```

![](img/00140.jpeg)

现在我们有了一个 WordPress 镜像。为了安装和配置 WordPress，你需要一个后端 SQL 数据库。在我们的 WordPress 容器中，我们还没有配置任何数据库。

我们将使用 `mysql` 容器作为 WordPress 应用的后端数据库。

有两种方式可以将 `mysql` 容器链接到 `wordpress` 容器：

1. 运行 `mysql` 容器时将端口映射到主机，并使用容器的 IP 地址将 WordPress 链接到数据库。在这种情况下，你可以将另一台主机的 WordPress 容器链接到运行 `mysql` 容器的主机。

2. 运行`mysql`容器时不映射到主机端口，然后使用 Docker 的`--link`标志并指定`mysql`容器名称来链接 WordPress 容器。

## 运行双容器 WordPress 应用

在本节中，我们将学习如何使用 WordPress 容器和`mysql`容器来设置一个双容器 WordPress 应用。你可以在同一个容器中设置 WordPress 和`mysql`，但建议将数据库和应用程序的组件分开。让我们看一下这个应用的一些示例配置。

在本文中，我们将使用`MySQL`容器作为数据库来运行一个`WordPress`应用。

1.  运行以下命令，通过将主机端口`3306`映射到容器端口`3306`，从`MySQL`镜像创建一个容器。

```
docker run -d -p 3306:3306 --name db mysql
```

![images/00141.jpeg](img/00141.jpeg)

2.  使用`--link`标志，将我们刚创建的`db`容器链接到`WordPress`容器，运行以下命令。

```
docker run -d -p 80:80 --name web --link db:db wordpress
```

![images/00142.jpeg](img/00142.jpeg)

3.  如果你运行`docker ps`命令，可以看到`web`容器已与`db`容器链接。

```
docker ps
```

![images/00143.jpeg](img/00143.jpeg)

现在，你可以使用主机 IP 地址访问`WordPress`设置页面。进入设置页面，填写数据库名称、密码和主机名（`db`容器名称），然后继续`WordPress`安装。

![images/00144.jpeg](img/00144.jpeg)

4.  安装完成后，你的`Docker`主机上将会运行着一个由两个容器构成的`WordPress`应用。

![images/00145.jpeg](img/00145.jpeg)

5.  如果你想要更多已配置好的`WordPress`实例，可以提交该容器并从提交的镜像启动新容器。运行以下命令提交`web`容器，并创建一个名为`wordpress-configured`的新已配置`WordPress`镜像。

```
docker commit web wordpress-configured
```

![images/00146.jpeg](img/00146.jpeg)

6.  现在，如果你列出`Docker`主机上的镜像，你会看到新创建的`wordpress-configured`镜像。运行以下命令列出该`WordPress`镜像。

```
docker images wordpress-configured
```

![images/00147.jpeg](img/00147.jpeg)

7.  现在，你可以直接从`wordpress-configured`镜像创建一个已配置好的`WordPress`。为了测试这一点，先停止并移除`web`容器，然后从提交的镜像创建一个新的`WordPress`容器，将其链接到`db`容器，并检查你是否获得了已配置好的`WordPress`应用。

```
docker rm -f web
docker run -d -p 80:80 --name web --link db:db wordpress-configured
```

![images/00148.jpeg](img/00148.jpeg)

现在，你可以无需初始配置，直接从浏览器访问`WordPress`应用。

## 使用 Docker 在单个主机上运行多个网站

在本节中，我们将学习如何使用反向代理`HAProxy`在单个主机上运行多个网站。下图展示了架构的外观。

![images/00149.jpeg](img/00149.jpeg)

**图 8-1：Docker 多网站托管**

注意：为了演示，我们将使用`hosts`文件中主机内部的域名。你也可以通过将不同域名映射到`Docker`主机来进行测试。

我们已经有一个可用的`wordpress-configured`和`mysql`镜像。为了演示，我们将从名为`Dockerfile/haproxy`的公共`HAProxy`镜像创建一个`HAProxy`容器，并使用`tutum/hello-world`镜像创建一个基本的`Hello World` PHP 应用。

按照以下步骤设置一个多网站的`Docker`主机。

1.  使用以下命令从`mysql`镜像创建一个`MySQL`容器。

```
docker run -d --name db mysql
```

![images/00150.jpeg](img/00150.jpeg)

2.  使用以下命令从`wordpress-configured`镜像创建一个名为`wordpress1`的`WordPress`容器，并将其链接到`db`容器。

```
docker run -d --name wordpress1 --link db:db wordpress-configured
```

![images/00151.jpeg](img/00151.jpeg)

3.  使用以下命令，利用公共镜像`tutum/hello-world`创建一个`Hello World` PHP 应用容器。

```
docker run -d --name hello-world tutum/hello-world
```

![images/00152.jpeg](img/00152.jpeg)

4.  在`/etc/hosts`文件中创建两个内部 DNS 条目`test1.domain.com`和`test2.domain.com`，使用`Docker`主机的 IP 地址，以便将流量从`HAProxy`路由到相应的后端应用。

5.  创建一个`haproxy-config`目录，并在该目录中创建一个`haproxy.cfg`文件。`haproxy.cfg`文件内容如下。在此文件中，我们将更新`wordpress1`和`hello-world`应用的 IP 地址。

6.  `HAProxy`容器将监听`Docker`主机的`80`端口。在下面的文件中，`test1.domain.com`映射到`wordpress1`，`test2.domain.com`映射到`hello-world`容器。

```
global
    log 127.0.0.1   local0
    log 127.0.0.1   local1 notice
    user haproxy
    group haproxy

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    option forwardfor
    option http-server-close
    contimeout 5000
    clitimeout 50000
    srvtimeout 50000
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 403 /etc/haproxy/errors/403.http
    errorfile 408 /etc/haproxy/errors/408.http
    errorfile 500 /etc/haproxy/errors/500.http
    errorfile 502 /etc/haproxy/errors/502.http
    errorfile 503 /etc/haproxy/errors/503.http
    errorfile 504 /etc/haproxy/errors/504.http

stats enable
stats auth username:password
stats uri /haproxyStats

frontend http-in
    bind *:80
```