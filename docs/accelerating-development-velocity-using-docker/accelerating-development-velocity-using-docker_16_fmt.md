# 5. Docker 镜像

> *Docker 镜像是一个不可变的只读文件系统，它是应用程序整个包（包括依赖项、配置和设置）的快照。*

在本章中，你将学习 `Dockerfile` 及其基础知识。我们将使用 `Dockerfile` 构建镜像，然后查看正在运行的镜像。然后，我们将在 Docker 容器中运行这些镜像，你将了解如何将容器附加到本地终端的输入/输出。

## Docker 镜像

如前所述，Docker 镜像是只读且不可变的，使用`docker image build`命令创建。它们存储在 Docker 仓库中，并在容器内运行。镜像可能会变得非常庞大。因此，它们被设计为由其他镜像的层组成，从而在通过网络传输镜像时只需发送最少的数据。因此，你可以在现有镜像之上构建自己的自定义镜像。修改该镜像时，会添加包含你更改内容的新层。

至于 Docker 容器，你将在本章后面更详细地了解它们，但可以用编程术语来总结：如果镜像是一个类，那么容器就是类的一个实例，即一个运行时对象。镜像是环境的一种轻量级、可移植的封装，而容器则是镜像的运行实例。

此外，Docker 镜像是使用 `Dockerfile` 创建的。让我们看看什么是 `Dockerfile`。稍后，你将学习如何从 `Dockerfile` 构建 Docker 镜像。

## Dockerfile

Docker 的一切都始于 `Dockerfile`。`Dockerfile` 是关于如何构建镜像的指令集。它是整个 Docker 容器构建的基础。它指定了所有配置设置、环境变量、要挂载的卷、要构建的基础镜像、依赖项列表等。所有这些都被捆绑到一个镜像中，然后在容器内运行。

必须构建 `Dockerfile` 才能创建应用程序的 Docker 镜像。镜像只是 `Dockerfile` 中源代码的“编译版本”。`Dockerfile` 是一个文本文件，包含一组指令或命令，这些指令随后被组装成一个镜像。

## 创建示例 Dockerfile

接下来，我们来创建一个示例 `Dockerfile`。首先，在名为 `docker` 的目录中创建一个名为 `Dockerfile` 的文件。

```
kinnaryjangla@dev-abc:~/code/docker$ vim Dockerfile
```

使用以下命令构建你的 `Dockerfile`。请将 `LABEL maintainer email` 替换为你的电子邮件地址。

```
#这是一个示例镜像
FROM ubuntu
LABEL maintainer="email@example.com"
RUN apt-get update
RUN apt-get install –y nginx
CMD ["echo", "Hello World!"]
```

让我们看看上述 `Dockerfile` 中的指令。

1. 第一行 `#This is a sample image` 是一个注释。你可以使用 `#` 命令在 `Dockerfile` 中添加其他注释以提高可读性。

2. `FROM` 关键字用于告知 Docker 你希望在哪个基础镜像之上构建自定义镜像。这条指令是强制性的。

3. `LABEL` 是一条非执行指令，用于指明 `Dockerfile` 的作者。

4. `RUN` 指令用于在现有镜像之上执行命令。这会在镜像之上创建一个新的层，其中包含命令执行的结果。例如，如果运行应用程序前需要先安装 PHP，你可以在基础镜像（比如 Ubuntu）上运行相应命令来安装 PHP，如下所示。

```
FROM ubuntu
RUN apt-get update && update apt-get install –y php
```

5. `CMD` 命令在构建期间不执行任何操作。它仅指定镜像的预期命令。`CMD` 与 `RUN` 命令的区别在于，`RUN` 在构建期间实际执行命令。如果 `Dockerfile` 中包含多条 `CMD` 指令，只有最后一条会生效。

以下是创建 `Dockerfile` 时可能用到的一些其他命令：

- `ENV`：此指令可用于在容器中设置环境变量，如下所示。

```
#运行服务所需的默认环境变量，可通过 docker run 覆盖
ENV CONFIG_FILE=config/config.service.test.properties \
HEAP_SIZE=6G \
LOG4J_CONFIG_FILE=config/log4j_local.xml \
NEW_SIZE=4G
```

- `COPY`：此指令用于将文件或目录从指定源复制到指定目标（容器的文件系统中），如下所示。

```
COPY conditions.txt /usr/tmp
```

- `ADD`：`ADD` 指令与 `COPY` 指令类似。它提供了一些额外的功能，例如支持远程 URL。`COPY` 指令可读性更高，因此如果你不需要 `ADD` 提供的额外支持功能，建议使用 `COPY` 指令。请参考如下用法。当你将 tar 或 zip 文件添加到源目标时，此类文件会自动解压。

```
ADD http://www.xyz.com/sample.tar.xz /usr/src
```

- `WORKDIR`：此指令用于为其他指令（如 `RUN`、`CMD`、`ENTRYPOINT`、`COPY` 和 `ADD`）设置当前工作目录。以下段落给出了用法示例。

如果你为 `WORKDIR` 提供相对路径，则该路径会相对于上一条 `WORKDIR` 指令的路径。

```
WORKDIR /user
WORKDIR home
```

- `USER`：此指令用于设置运行镜像或后续任何命令时使用的 UID（或用户名）。请参考如下用法。

```
USER daemon
```

- `VOLUME`：此指令指定一个路径，该路径中的数据应比容器的生命周期更持久地保存。请参考如下用法。

```
VOLUME /data
```

- `ENTRYPOINT`：此命令是你的 Docker 镜像的主要命令。

此命令的设置方式使得每次运行该镜像时，`ENTRYPOINT` 命令都会被执行。

你也可以在此处传递参数，但这是可选的。你可以在运行镜像时通过类似 `docker run <image-name>` 的方式传递它们。

此外，除了参数之外，所有通过 `CMD` 指定的元素都会被覆盖。这些参数会被传递给 `ENTRYPOINT` 中指定的命令。以下是一个用法示例。

```
CMD "Hello World!"
ENTRYPOINT echo
```

保存此文件，在下一节中，你将看到如何通过这个 `Dockerfile` 构建一个镜像。

## 使用 Dockerfile 构建镜像

截至目前，你已经了解到 Docker 镜像是不可变的、只读的文件系统。镜像可以基于其他现有镜像构建，这些镜像可以从 `Dockerfile` 中拉取。这大大简化了修改过程，因为唯一变化的是被修改的层。同时，这也避免了镜像变得过于庞大。

在上一节中，我们创建了一个名为 `Dockerfile` 的文件，其中包含一些基本指令，并将其保存在名为 `docker` 的目录中。

现在，让我们继续从上一节创建的 `Dockerfile` 构建一个镜像。在 `docker` 目录中，运行命令 `docker image build`。这里的 `.` 表示构建当前目录中的 `Dockerfile`。

当你首次运行此命令时，会看到一长串拉取的软件包列表，因为我们的镜像是基于 Ubuntu 镜像构建的。

我将输出分成多个部分，以便于阅读。如果镜像成功构建，你应该能够看到完整的输出。

根据 `Dockerfile` 的指示，每条指令都是按顺序执行的。在接下来的序列中，你首先会看到（`Step 1/5`）一些镜像成功地从基础 Ubuntu 镜像中拉取。`Step 2/5` 为镜像指定了作者。在 `Step 3/5` 中，`apt-get update` 命令在基础 Ubuntu 镜像之上运行。

```
kinnaryjangla@dev-abc:~/code/docker$ docker image build .
Sending build context to Docker daemon  2.048kB
Step 1/5 : FROM ubuntu
latest: Pulling from library/ubuntu
124c757242f8: Pull complete
9d866f8bde2a: Pull complete
fa3f2f277e67: Pull complete
398d32b153e8: Pull complete
afde35469481: Pull complete
Digest: sha256:de774a3145f7ca4f0bd144c7d4ffb2931e06634f11529653b23eba85aef8e378
Status: Downloaded newer image for ubuntu:latest
---> cd6d8154f1e1
Step 2/5 : LABEL maintainer "kijangla@example.com"
---> Running in 2d6e3abeff60
---> b7df3b688aca
Removing intermediate container 2d6e3abeff60
Step 3/5 : RUN apt-get update
---> Running in 8bd46979c5fa
```

继续推进，作为 `Step 3/5` 的一部分，当 `apt-get update` 执行时，会安装一系列其他软件包。

```
Step 3/5 : RUN apt-get update
---> Running in 8bd46979c5fa
Get:1 http://security.ubuntu.com/ubuntu bionic-security InRelease [83.2 kB]
Get:2 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
Get:3 http://security.ubuntu.com/ubuntu bionic-security/universe Sources [17.4 kB]
Get:4 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:5 http://security.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [1363 B]
Get:6 http://security.ubuntu.com/ubuntu bionic-security/main amd64 Packages [203 kB]
Get:7 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Get:8 http://archive.ubuntu.com/ubuntu bionic/universe Sources [11.5 MB]
Get:9 http://security.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [69.0 kB]
Get:10 http://archive.ubuntu.com/ubuntu bionic/main amd64 Packages [1344 kB]
Get:11 http://archive.ubuntu.com/ubuntu bionic/universe amd64 Packages [11.3 MB]
Get:12 http://archive.ubuntu.com/ubuntu bionic/multiverse amd64 Packages [186 kB]
Get:13 http://archive.ubuntu.com/ubuntu bionic/restricted amd64 Packages [13.5 kB]
Get:14 http://archive.ubuntu.com/ubuntu bionic-updates/universe Sources [70.4 kB]
Get:15 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [226 kB]
Get:16 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [401 kB]
Get:17 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse amd64 Packages [3925 B]
Get:18 http://archive.ubuntu.com/ubuntu bionic-backports/universe amd64 Packages [2807 B]
Fetched 25.9 MB in 3s (8072 kB/s)
Reading package lists...
---> e8081b840106
Removing intermediate container 8bd46979c5fa
```

接下来，执行 `Step 4/5`，其中运行了 `apt-get install -y nginx` 命令。作为此运行命令的一部分，它会构建依赖树并安装更多软件包。

```
Step 4/5 : RUN apt-get install –y nginx
---> Running in 4e8613ee2337
Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
fontconfig-config fonts-dejavu-core geoip-database libbsd0 libexpat1
libfontconfig1 libfreetype6 libgd3 libgeoip1 libicu60 libjbig0
libjpeg-turbo8 libjpeg8 libnginx-mod-http-geoip
libnginx-mod-http-image-filter libnginx-mod-http-xslt-filter
libnginx-mod-mail libnginx-data libxau6 libxdmcp6 libxml libxpm4
libxslt1.1 multiarch-support nginx-common nginx-code ucf
Suggested packages:
Libgd-tools geoip-bin fcgiwrap nginx-doc ssl-cert
The following NEW packages will be installed:
fontconfig-config fonts-dejavu-core geoip-database libbsd0 libexpat1
libfontconfig1 libfreetype6 libgd3 libgeoip1 libicu60 libjbig0
libjpeg-turbo8 libjpeg8 libnginx-mod-http-geoip
libnginx-mod-http-image-filter libnginx-mod-http-xslt-filter
libnginx-mod-mail libnginx-data libxau6 libxdmcp6 libxml libxpm4
libxslt1.1 multiarch-support nginx-common nginx-code ucf 0 upgraded, 35 newly installed, 0 to remove and 8 no upgraded.
Need to get 16.1 MB of archives.
```

不久之后，它将安装一些额外的归档文件。

需要获取 16.1 MB 的归档文件
获取:1 http://security.ubuntu.com/ubuntu bionic-security InRelease [83.2 kB]
获取:2 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
获取:3 http://security.ubuntu.com/ubuntu bionic-security/universe Sources [17.4 kB]
获取:4 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
获取:5 http://security.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [1363 B]
获取:6 http://security.ubuntu.com/ubuntu bionic-security/main amd64 Packages [203 kB]
获取:7 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
获取:8 http://archive.ubuntu.com/ubuntu bionic/universe Sources [11.5 MB]
获取:9 http://security.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [69.0 kB]
获取:10 http://archive.ubuntu.com/ubuntu bionic/main amd64 Packages [1344 kB]
获取:11 http://archive.ubuntu.com/ubuntu bionic/universe amd64 Packages [11.3 MB]
获取:12 http://archive.ubuntu.com/ubuntu bionic/multiverse amd64 Packages [186 kB]
获取:13 http://archive.ubuntu.com/ubuntu bionic/restricted amd64 Packages [13.5 kB]
获取:14 http://archive.ubuntu.com/ubuntu bionic-updates/universe Sources [70.4 kB]
获取:15 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [226 kB]
获取:16 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [401 kB]
获取:17 http://archive.ubuntu.com/ubuntu bionic-updates/multiverse amd64 Packages [3925 B]
获取:18 http://archive.ubuntu.com/ubuntu bionic-backports/universe amd64 Packages [2807 B]
获取:19 http://security.ubuntu.com/ubuntu bionic-security InRelease [83.2 kB]
获取:20 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
获取:21 http://security.ubuntu.com/ubuntu bionic-security/universe Sources [17.4 kB]
获取:22 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
获取:23 http://security.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [1363 B]
获取:24 http://security.ubuntu.com/ubuntu bionic-security/main amd64 Packages [203 kB]
获取:25 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
获取:26 http://archive.ubuntu.com/ubuntu bionic/universe Sources [11.5 MB]
获取:27 http://security.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [69.0 kB]
获取:28 http://archive.ubuntu.com/ubuntu bionic/main amd64 Packages [1344 kB]
获取:29 http://archive.ubuntu.com/ubuntu bionic/universe amd64 Packages [11.3 MB]
获取:30 http://archive.ubuntu.com/ubuntu bionic/multiverse amd64 Packages [186 kB]
获取:31 http://archive.ubuntu.com/ubuntu bionic/restricted amd64 Packages [13.5 kB]
获取:32 http://archive.ubuntu.com/ubuntu bionic-updates/universe Sources [70.4 kB]
获取:33 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [226 kB]
获取:34 http://archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [401 kB]
获取:35 http://archive.ubuntu.com/ubuntu bionic/main amd64 nginx all 1.14.0-ubuntu[3596 B]

它将继续解压部分已安装的依赖项。

```
命中 http://ppa.launchpad.net trusty InRelease
获取:1 https://ubuntu-archive.pinadmin.com trusty InRelease
忽略 https://ubuntu-archive.pinadmin.com trusty InRelease
获取:2 https://artifacts.pinadmin.com trusty InRelease
忽略 https://artifacts.pinadmin.com trusty InRelease
获取:3 https://puppetlabs.pinadmin.com trusty InRelease
忽略 https://puppetlabs.pinadmin.com trusty InRelease
命中 https://ubuntu-archive.pinadmin.com trusty-security InRelease
获取:4 https://debrepo-trusty.pinadmin.com trusty InRelease
命中 https://download.docker.com trusty InRelease
忽略 https://debrepo-trusty.pinadmin.com trusty InRelease
命中 https://saltrepo.pinadmin.com trusty InRelease
命中 https://artifacts.pinadmin.com trusty-security InRelease
命中 https://puppetlabs.pinadmin.com trusty Release.gpg
命中 https://debrepo-trusty.pinadmin.com trusty Release.gpg
命中 https://deb.nodesource.com precise InRelease
命中 https://puppetlabs.pinadmin.com trusty Release
命中 https://download.docker.com trusty/stable amd64 Packages
命中 https://debrepo-trusty.pinadmin.com trusty Release
命中 https://saltrepo.pinadmin.com trusty/main amd64 Packages
命中 https://deb.nodesource.com precise/main Sources
命中 https://deb.nodesource.com precise/main amd64 Packages
命中 https://puppetlabs.pinadmin.com trusty/puppet amd64 Packages
命中 https://debrepo-trusty.pinadmin.com trusty/main all Packages
命中 https://debrepo-trusty.pinadmin.com trusty/main amd64 Packages
命中 https://ubuntu-archive.pinadmin.com trusty-updates InRelease
命中 http://ppa.launchpad.net trusty/main amd64 Packages
命中 https://artifacts.pinadmin.com trusty-updates InRelease
命中 https://ubuntu-archive.pinadmin.com trusty Release.gpg
命中 https://artifacts.pinadmin.com trusty Release.gpg
忽略 http://binaries.erlang-solutions.com trusty InRelease
命中 https://ubuntu-archive.pinadmin.com trusty-security/main amd64 Packages
命中 https://artifacts.pinadmin.com trusty-security/main amd64 Packages
命中 https://ubuntu-archive.pinadmin.com trusty-security/universe amd64 Packages
命中 http://binaries.erlang-solutions.com trusty Release.gpg
命中 https://artifacts.pinadmin.com trusty-security/restricted amd64 Packages
命中 https://ubuntu-archive.pinadmin.com trusty-security/universe amd64 Packages
命中 https://ubuntu-archive.pinadmin.com trusty-updates/main amd64 Packages
命中 https://artifacts.pinadmin.com trusty-updates/main amd64 Packages
命中 http://binaries.erlang-solutions.com trusty Release
命中 https://artifacts.pinadmin.com trusty-updates/universe amd64 Packages
命中 https://ubuntu-archive.pinadmin.com trusty Release
命中 https://artifacts.pinadmin.com trusty-updates/universe amd64 Packages
命中 http://binaries.erlang-solutions.com trusty/contrib amd64 Packages
命中 https://ubuntu-archive.pinadmin.com trusty/main amd64 Packages
命中 https://artifacts.pinadmin.com trusty Release
命中 https://ubuntu-archive.pinadmin.com trusty/restricted amd64 Packages
命中 https://artifacts.pinadmin.com trusty/main amd64 Packages
命中 https://ubuntu-archive.pinadmin.com trusty/universe amd64 Packages
命中 https://artifacts.pinadmin.com trusty/restricted amd64 Packages
命中 https://artifacts.pinadmin.com trusty/universe amd64 Packages
```

它还会解压 `nginx` 软件包。

```
正在读取软件包列表... 完成
正在构建依赖关系树
正在读取状态信息... 完成
以下软件包为自动安装且不再需要：
fonts-cabin fonts-comfortaa fonts-dejavu-extra fonts-droid
fonts-font-awesome fonts-freefont-otf fonts-gfs-artemisia
fonts-gfs-complutum fonts-gfs-didot fonts-gfs-neohellenic fonts-gfs-olga
fonts-gfs-solomos fonts-inconsolata fonts-junicode fonts-lato
fonts-linuxlibertine fonts-lmodern fonts-lobster fonts-lobstertwo
fonts-oflb-asana-math fonts-sil-gentium fonts-sil-gentium-basic fonts-stix
libcupsfilters1 libcupsimage2 libfile-basedir-perl libfile-desktopentry-perl
libfile-mimeinfo-perl libijs-0.35 libjbig2dec0 libkpathsea6 libpaper-utils
libpaper1 libpoppler44 libptexenc1 lmodern luatex pinterest-nginx-common
poppler-data tcl tex-common tk ttf-adf-accanthis ttf-adf-gillius
x11-xserver-utils xdg-utils
请使用 'apt-get autoremove' 来移除它们。
将额外安装下列软件包：
nginx-common nginx-core
建议安装的软件包：
fcgiwrap nginx-doc
下列软件包将被 **移除**：
pinterest-nginx
下列 **新** 软件包将被安装：
nginx nginx-common nginx-core
共升级 0 个，新安装 3 个，移除 1 个，未升级 148 个。
需要下载 349 kB 的归档文件。
此操作后，将释放 6,641 kB 的磁盘空间。
获取:1 https://artifacts.pinadmin.com/artifactory/ubuntu-archive-remote/ trusty-security/main nginx-common all 1.4.6-1ubuntu3.8 [19.1 kB]
获取:2 https://artifacts.pinadmin.com/artifactory/ubuntu-archive-remote/ trusty-security/main nginx-core amd64 1.4.6-1ubuntu3.8 [325 kB]
获取:3 https://artifacts.pinadmin.com/artifactory/ubuntu-archive-remote/ trusty-security/main nginx all 1.4.6-1ubuntu3.8 [5,394 B]
已获取 349 kB，耗时 0 秒 (1,887 kB/s)
正在预配置软件包 ...
(正在读取数据库 ... 当前共 168260 个文件和目录。)
正在移除 pinterest-nginx (1.9.2) ...
正在选中未选择的软件包 nginx-common。
(正在读取数据库 ... 当前共 168258 个文件和目录。)
正在解压 .../nginx-common_1.4.6-1ubuntu3.8_all.deb ...
正在解压 nginx-common (1.4.6-1ubuntu3.8) ...
dpkg: 处理归档文件 /var/cache/apt/archives/nginx-common_1.4.6-1ubuntu3.8_all.deb (--unpack) 时出错：
尝试覆盖 '/lib/systemd/system/nginx.service'，该文件也属于软件包 pinterest-nginx-common 1.9.2
正在选中未选择的软件包 nginx-core。
正在解压 .../nginx-core_1.4.6-1ubuntu3.8_amd64.deb ...
正在解压 nginx-core (1.4.6-1ubuntu3.8) ...
正在选中未选择的软件包 nginx。
正在解压 .../nginx_1.4.6-1ubuntu3.8_all.deb ...
正在解压 nginx (1.4.6-1ubuntu3.8) ...
```

然后它设置`nginx`软件包并移除中间容器。

```
Debconf: 回退到前端: Teletype
正在设置 libnginx-mod-mail (1.14.0-0ubuntu1) . . .
正在设置 libxdmcp6:amd64 (1:1.1.2-3) . . .
正在设置 libnginx-mod-http-geoip (1.14.0-0ubuntu1) . . .
正在设置 libx11-data (2:1.6.4-3) . . .
正在设置 libxau6:amd64 (1:1.0.8-1) . . .
正在设置 libwebp6:amd64 (0.6.1-2) . . .
正在设置 libjpeg8:amd64 (8c-2ubuntu8) . . .
正在设置 libnginx-mod-mail (1.14.0-0ubuntu1) . . .
正在设置 libnginx-mod-http-geoip (1.14.0-0ubuntu1) . . .
正在设置 libx11-data (2:1.6.4-3) . . .
正在设置 libxau6:amd64 (1:1.0.8-1) . . .
正在设置 libwebp6:amd64 (0.6.1-2) . . .
正在设置 nginx (1.14.0-0ubuntu1) . . .
正在处理 libc-bin (2.27-3ubuntu1) 的触发器 . . .
---> 3e5c6069eaf3
正在移除中间容器 5bae8841a2ac
```

最后，执行 `CMD` 命令并成功构建镜像。

```
步骤 5/5: CMD echo Hello World!
---> 运行于 171dfcbaks42ka
---> 35c2e82eajd416
正在移除中间容器 171hsbva624bs9
成功构建 35c2e82eajd416
```

要查看刚构建的镜像，请运行命令 `docker image ls`，你应该能在列表中看到上述成功构建的镜像。

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker image ls
REPOSITORY    TAG      IMAGE ID       CREATED          SIZE
Ubuntu        latest   113a43faa138   4 周前          81.1MB
```

在下一节中，我们将在一个容器内运行此镜像。

## Docker 容器

现在我们已经成功构建了 Docker 镜像，接下来我们将了解什么是 Docker 容器，并在容器中运行此镜像。

正如我们之前所见，Docker 容器提供了一种与虚拟机不同的隔离形式。它们是一种轻量级平台，用于打包整个微服务应用，并让其在容器内运行。

让我们在容器内运行刚才成功构建的镜像。有多种方式可以在容器中运行 Docker 镜像。

在下面的代码中，我们看到 Docker 镜像的镜像 ID 和标签名称。

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker image ls
REPOSITORY    TAG      IMAGE ID        CREATED          SIZE
Ubuntu        latest   113a43faa138    4 周前          81.1MB
```

你可以使用两者之一或同时使用两者来在容器中运行镜像。

结合使用名称和标签 ID，可以按如下方式运行镜像：

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container run -I –t ubuntu:latest /bin/bash root@cffbfc9312: /#
```

或者，你可以在不使用标签名、仅使用镜像 ID 的情况下按如下方式运行镜像：

```
kinnaryjangla@dev-abc:~/code/demo/docker$  docker container run -i –t 113a43faa138   /bin/bash root@cffbfc9312
```

现在，在我们探讨如何探索容器之前，首先确认容器已启动并运行。在另一个窗口中，运行 `docker container ls` 命令，你应该能查看容器列表中显示的该容器。

```
kinnaryjangla@dev-abc:~/code/demo/docker$  docker container ls
CONTAINER ID   IMAGE         COMMAND      CREATED           STATUS
PORTS                             NAMES
d121c440051b   113a43faa138  "/bin/bash"  8 秒前       已运行 7 秒
0.0.0.0-5001->8821/tcp            dreamy_clean
```

现在让我们查看容器内部。你的容器的 ID 是 `1c3e3baace92`。

有多种方法可以使用 `docker exec`、`docker attach` 等方式进入正在运行的容器内部。

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container attach dreamly_clean
root@517s27n525fs: /#
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container exec -t -i dreamy_clean  /bin/bash
root@517s27n525fs: /# ls
bin   host   dev   src   home   lib   lib64   media   mnt   opt   proc   root   run   sbin   srv   sys   tmp   usr   var
root@517s27n525fs: /#
```

在容器内部时，你可以查看日志、已挂载的卷等等。在调试错误时，进入 Docker 容器内部非常有用。

因为我们启动了一个 shell，要退出容器，只需使用 `exit` 命令关闭 shell，即可返回到本地终端的命令提示符下。

```
root@517s27n525fs: /# exit
exit
kinnaryjangla@dev-abc:~/code/demo/docker$
```

### 附加与分离一个 Docker 容器

附加到一个 Docker 容器意味着将本地的标准输入/输出附加到该 Docker 容器。分离则意味着将本地的输入/输出从该 Docker 容器中分离。现在你将学习如何附加到 Docker 容器以及如何从中分离。

为了附加到 Docker 容器，首先运行 Docker 镜像，并为其指定一个名称，例如 `testdemo`。

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container run -d –-name testdemo ubuntu /usr/bin/tap -b easjhf7ejbadgsvkaid888sagdhabgfks555
```

```
kinnaryjangla@dev-abv:~/code/demo/docker$
```

接下来，让我们使用 `docker container attach` 将本地终端的标准输入/输出附加到容器，如图 5-1 所示。

![../images/465114_1_En_5_Chapter/465114_1_En_5_Fig1_HTML.jpg](img/465114_1_En_5_Fig1_HTML.jpg)

*图 5-1. 附加到 Docker 容器*

你应该会看到你的终端现在已经附加到了容器的输入/输出上。

让我们做另一个快速示例，在其中你可以看到容器的退出代码出现在本地终端输出中。

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container run –name test -d -it ubuntu
easjhf7ejbadgsvkaid888sagdhabgfks555
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container attach test
root@ksjhdf6t3uqe: /# exit 13
exit
kinnaryjangla@dev-abc:~/code/demo/docker$ echo $?
13
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container ls -a | grep test
ksjhdf6t3uqe   ubuntu    "/bin/bash"    28 seconds ago    Exited(13) 15 seconds ago
```

在这个示例中，我们在一个容器中运行镜像，并将其命名为 `test`。然后我们将该容器附加到本地标准输入/输出。在容器内部，我们设置了一个退出码 13，这会导致容器退出。在你的本地终端上，当你执行 `echo` 时，你会看到输出为 13。在你的容器列表中，你会看到该容器因为退出码 13 而退出。

你也可以基于某个镜像创建一个新的容器。当你想预先设置容器配置时，这非常有用。

要基于我们的 Ubuntu 镜像创建一个容器，让我们使用 `docker container create -t -I ubuntu bash`。

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container create -t -I ubuntu bash cee13y299o1hkjasd462e4jhdasi7673242hbd76gdewu
```

然后启动这个容器，使用先前创建的容器 ID 的前几个字符。

```
kinnaryjangla@dev-abc:~/code/demo/docker$ docker container start -a -i cee13y299
root@ cee13y299: /#
```

这会将你带入新创建的容器内部。

在创建容器时，你可以做各种事情，例如初始化卷，甚至可以使用 `-v` 选项删除它们。

现在我们已经了解了如何创建 Dockerfile，如何通过 Dockerfile 构建镜像，以及如何将这些镜像在容器中运行，在下一章中，让我们看看如何链接多个容器，以便在 Docker 上启动并运行一个完整的微服务应用程序。

## 总结

在本章中，我们了解了什么是 Dockerfile，并逐步创建了一个基本的 Dockerfile。你学到了 Dockerfile 是任何 Docker 操作的第一步。

之后，我们使用此 Dockerfile 构建了一个镜像。我们了解了如何列出主机上的所有镜像。

接着，我们在一个容器中运行了这个镜像，并学习了如何将容器附加到本地终端输入/输出。我们执行了几个示例，并进行了容器与本地终端的附加和分离操作。你还学习了如何列出机器上所有正在运行的容器。

在下一章中，我们将学习如何链接多个容器，从而将多个服务连接到一起，并使用 Docker 创建一个真实的微服务应用程序。