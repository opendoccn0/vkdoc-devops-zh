# 4. Docker 基础

> *必备基础、起点和基本原理*

在本章中，我们将探讨本书前几章中已经使用过、并且在后续章节中将继续使用的 `Docker` 术语。

你将了解 `Docker` 架构的不同组件，包括 `Docker Engine`、`Docker Hub`、`Docker 客户端`、`Docker 主机`和 `Docker 仓库`。你将看到 `Docker 守护进程`如何创建不同的 `Docker` 对象，以及如何使用 `Docker Hub` 拉取现有的 `Docker` 镜像，并免费购买、销售或分发镜像。

此外，你还将学习如何在 Mac 操作系统（OS）平台上安装 `Docker`。

我将更深入地研究一些基本的 `Docker` 命令，并为每个命令提供使用示例，以便你可以动手实践，然后跟随自己的示例进行操作。

## 术语

在开始学习 `Docker` 的基础知识之前，掌握相关术语非常重要。以下是你将经常遇到的一些关键词和短语，因为你正走在成为 `Docker` 专家的道路上！

- **镜像（Image）**：一个 Docker 镜像包含了应用成功运行所依赖的所有依赖项和配置的捆绑包。镜像是在容器内运行的打包文件。镜像一旦创建，便无法更改。换句话说，`Docker` 镜像是不可变的。

- **容器（Container）**：一个 Docker 容器是 Docker 镜像的一个轻量级实例。它是一个正在运行的进程，通过命名空间进行隔离，并使用镜像作为其根文件系统。

- **Dockerfile**：Dockerfile 是一个文本文件，包含了构建 `Docker` 镜像的指令。

- **构建 Dockerfile**：指执行 Dockerfile 中的指令，以创建一个可以在 `Docker` 容器中运行的 `Docker` 镜像。

- **Compose**：指一种命令行工具，它在某种意义上操作一个或多个文件，这些文件是由不同应用/服务的多个 `Dockerfile` 组合而成的。使用 `Compose` 工具，你可以运行单个 `YAML` 文件，构建镜像并让它们全部一起运行。

## 架构

在掌握 `Docker` 之前，让我们深入了解它幕后是如何工作的，以便扎实地理解它的真实运作方式及其不同组件如何相互交互。

首先，让我们看看 `Docker` 的不同组件：

- `Docker` 平台
- `Docker Engine`
- `Docker` 架构
  - `Docker` 客户端
  - `Docker` 守护进程
  - `Docker` 仓库
- `Docker` 对象
  - 镜像
  - 容器
  - 服务
- `Docker Hub`

正如你在前几章中所看到的，`Docker` 的一些优势包括进程和应用程序级别的隔离、可移植性，以及易于部署和测试。许多不同的组件协同工作来支持这些场景。那么，让我们逐一深入探讨这些组件。



### Docker 平台

Docker 提供了一个平台，用于将依赖项及其他信息（如环境变量、配置、设置等）捆绑到一个独立的隔离环境中。由于这种隔离性，不同应用程序的依赖项之间不会相互干扰，因此多个应用程序可以在各自的容器中运行。这些容器可以同时运行在同一台宿主机上。容器不同于虚拟机（VM），因为它们不需要管理程序层，可以直接在宿主机的内核上运行。因此，与使用虚拟机相比，单台硬件机器上可以运行更多的容器。

Docker 平台还提供了管理容器的能力，允许你使用容器开发和测试应用程序。准备就绪后，你也可以使用容器将应用程序部署到生产环境中。

### Docker 引擎

Docker 引擎是一个客户端-服务器应用程序。它由以下三个部分组成，如图 4-1 所示。

![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig1_HTML.jpg](img/465114_1_En_4_Fig1_HTML.jpg)

图 4-1

Docker 引擎架构

1. 一个服务器进程，也称为守护进程。这是一个持续运行的后台进程，不断监听 REST API 接口，等待处理命令。
2. 一个 REST API 接口，程序可以通过该接口与 Docker 守护进程通信。HTTP 客户端可以访问该接口。
3. 一个客户端，即命令行界面（CLI）。

使用 Docker 完成任何操作的方式都是通过 Docker 客户端，即通过 CLI 或由命令组成的脚本。然后，客户端通过 REST API 将这些命令传送给作为服务器的 Docker 守护进程。接着，Docker 守护进程执行任务，并创建诸如镜像、容器、卷等 Docker 对象。

让我们更深入地了解 Docker 的客户端-服务器架构。

### Docker 架构

Docker 系统主要由 Docker 客户端、守护进程和仓库组成（图 4-2）。

![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig2_HTML.jpg](img/465114_1_En_4_Fig2_HTML.jpg)

图 4-2

Docker 客户端-服务器架构

#### Docker 客户端

Docker 客户端是大多数用户与 Docker 交互的主要方式。当你使用 CLI 运行命令时，这些命令会通过 Docker API 接口发送给 Docker 守护进程。然后，Docker 守护进程（即 `dockerd`）执行这些命令并创建相关的 Docker 对象。Docker 客户端能够与多个 Docker 守护进程通信。

#### Docker 守护进程

Docker 守护进程是一个服务器进程，本质上是持久存在的，并在后台运行。它持续监听 REST API 接口，查找并处理传入的命令请求。守护进程可以通过不同类型的 socket 监听 API 接口，例如 Unix、TCP（传输控制协议）和 FD（文件描述符）。

#### Docker 仓库

Docker 守护进程创建的镜像必须存储在某个位置以便于访问。Docker 仓库就是这样一个位置。存在像 Docker Hub 这样的公共仓库，任何人都可以使用。默认情况下，Docker 会在 Docker Hub 上查找镜像，但也可以配置为使用你自己的私有仓库。

诸如 `Docker pull` 之类的命令会从你配置的仓库中检索所需的镜像，而 `Docker push` 则会将镜像推送到相同的已配置仓库。

在 Docker Store 中，你可以免费购买、销售或分发镜像。然后，你可以使用这些镜像在测试或生产环境中部署应用程序。

让我们继续前进，看看到目前为止本书中多次提及的 Docker 的各种对象。

### Docker 对象

使用 Docker 会生成不同的对象，这些对象大部分由 Docker 守护进程创建。其中一些对象包括 `images`（镜像）、`containers`（容器）、`services`（服务）和 `storage`（存储）。

#### 镜像

Docker 镜像是一个只读文件系统，包含用于创建可运行应用程序的容器的指令。大多数情况下，Docker 镜像基于另一个镜像并进行定制。你可以使用发布在公共仓库（如 Docker Hub）中的现有镜像，也可以创建自己的镜像。

`Dockerfile` 用于构建 Docker 镜像。`Dockerfile` 包含 Docker 守护进程能够理解的简单指令，用于创建镜像并运行它。

Docker 镜像是与 `Dockerfile` 中每条指令相对应的层。Docker 镜像之所以非常轻量，部分原因在于，当你修改 `Dockerfile` 的一部分时，只会修改那一层，而不是整个镜像。

#### 容器

Docker 容器是镜像的一个实例。镜像在容器内运行。你可以使用 `stop`、`start` 和 `delete` 命令来管理容器。多个容器可以通过网络相互连接。它们可以连接到存储，并且可以相互通信。

正如你在第 1 章所见，容器比虚拟机轻量得多，因为它们的启动时间非常快。

为了创建容器，除了容器的配置和设置外，还需要提供一个镜像。当容器被删除时，与容器相关的所有内容（包括状态和存储）也会被删除。

Docker `run` 命令用于运行容器。当你运行此命令时，会发生以下事情：

1. 从配置的仓库中拉取 Docker 镜像。
2. 创建一个新的 Docker 容器。
3. 为该容器分配一个本地文件系统，以便在其本地文件系统中创建和修改文件和目录。
4. 将容器连接到默认网络，除非你配置了网络选项。容器会被分配一个 IP 地址。
5. Docker 开始运行该容器，并将其附加到你的本地终端。这使你能够与该容器进行交互。
6. 你可以随时使用终端输入停止或移除该容器。

#### 服务

在分布式应用程序中，应用的不同功能构成了不同的服务。例如，如果你正在构建一个基于用户输入的关键字提供建议的应用程序，你可能需要一个前端服务来接收单词并将其发送到验证该单词合法性的服务。而这个过程可能又会转到另一个执行算法以生成建议等的服务，最后将结果返回给原服务。

这些都是位于不同 Docker 容器上的不同服务，而这些容器又位于不同的 Docker 守护进程之后。这些 Docker 守护进程通过网络连接并相互交互。对用户来说，这看起来可能像一个单一的应用程序在运行，但在幕后，是多个服务共同实现了整个应用程序的功能。

所有这些服务作为一个集群协同工作，由不同的管理节点和工作节点管理。每个集群都包含一个 Docker 守护进程。这些守护进程使用 Docker API 相互通信。

使用 Docker Compose YAML 文件可以让所有这些服务一起启动并运行。稍后，在第 6 章中，你将看到如何详细使用 Docker Compose 工具。



### Docker Hub

`Docker Hub` 是存储 Docker 镜像的主要位置。它是一个基于云的公共注册中心，你可以从中拉取镜像或将镜像推送到其中。它还链接到 `Docker Cloud`。它是镜像发现和分发的集中式存储库。默认情况下，Docker 被配置为使用这个公共注册中心。

用户可以在 `Docker Hub` 上购买或出售 Docker 镜像。或者，用户也可以在 Hub 上免费分发 Docker 镜像。用户可以使用 `Docker Hub` 用户界面或 `CLI` 搜索 Docker 镜像。

```
kinnaryjangla@dev-abc: docker search alpine
NAME                                   DESCRIPTION                                         STARS    OFFICIAL    AUTOMATED
alpine                                 A minimal Docker image based on Alpine Linux...     4203     [OK]
mhart/alpine-node                      Minimal Node.js built on Alpine Linux               379
anapsix/alpine-java                    Oracle Java 8 (and 7) with GLIBC 2.28 over A...     346                  [OK]
gliderlabs/alpine                      Image based on Alpine Linux will help you wi...     177
frolvlad/alpine-glibc                  Alpine Docker image with glibc (~12MB)              162                  [OK]
alpine/git                             A  simple git container running in alpine li...     46                   [OK]
kiasaki/alpine-postgres                PostgreSQL docker image based on Alpine Linux       42                   [OK]
zzrot/alpine-caddy                     Caddy Server Docker Container running on Alp...     32                   [OK]
easypi/alpine-arm                      AlpineLinux for RaspberryPi                         30
davidcaste/alpine-tomcat               Apache Tomcat 7/8 using Oracle Java 7/8 with...     30                   [OK]
byrnedo/alpine-curl                    Alpine linux with curl installed and set as ...     17                   [OK]
etopian/alpine-php-wordpress           Alpine WordPress Nginx PHP-FPM WP-CLI               15                   [OK]
hermsi/alpine-sshd                     Dockerize your OpenSSH-server upon a lightwe...     12                   [OK]
davidcaste/alpine-java-unlimited-jce   Oracle Java 8 (and 7) with GLIBC 2.21 over A...     11                   [OK]
hermsi/alpine-fpm-php                  Dockerize your FPM PHP 7.2 upon a lightweigh...     10                   [OK]
alpine/socat                           Run socat command in alpine container               10                   [OK]
graze/php-alpine                       Smallish php7 alpine image with some common ...     9                    [OK]
yobasystems/alpine-xen-orchestra       Xen Orchestra running on Alpine Linux [docke...     8                    [OK]
masterroshi/xmrig-alpine               Cryptonote CPU Miner wrapped in a Alpine Doc...     8
spotify/alpine                         Alpine image with `bash` and `curl`.                5                    [OK]
tenstartups/alpine                     Alpine linux base docker image with useful p...     5                    [OK]
functions/alpine                       Alpine Linux / BusyBox with the OpenFaaS wat...     4
govuk/gemstash-alpine                  Gemstash server running on Alpine                   3                    [OK]
casept/alpine-amd64                    A basic alpine linux image.                         0
smartentry/alpine                      alpine with smartentry                              0                    [OK]
```

现在我们已经了解了 Docker 实际运作的幕后情况，让我们来看看如何安装它。

### 安装 Docker

有两种 Docker 版本可供安装。

*   *Docker 社区版 (CE)* ：适用于希望入门并尝试 Docker 的小型社区或个人开发者。

*   *Docker 企业版 (EE)* ：专为使用 Docker 交付需要扩展的业务关键型应用程序的企业而设计。

为了本书的目的，我们来看看如何安装 `Docker CE`。

`Docker CE` 适用于 Mac 和 Windows 操作系统。它也适用于 Amazon Web Services 和 Microsoft Azure。

让我们看看如何在 Mac OS 平台上安装 `Docker CE`。在你的机器上安装 Docker 之前，需要满足一些系统要求。你需要一台至少是 2010 年或之后生产的 Mac 机型。此外，你还需要至少 4GB 的 RAM。

![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig5_HTML.jpg](img/465114_1_En_4_Fig5_HTML.jpg)

图 4-5

“应用程序”文件夹中看到的 Docker 图标

1.  访问 Docker 商店 [`https://store.docker.com/editions/community/docker-ce-desktop-mac`](https://store.docker.com/editions/community/docker-ce-desktop-mac) ，然后点击右侧窗格中的“获取 Docker”，如图 4-3 所示。

    ![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig3_HTML.jpg](img/465114_1_En_4_Fig3_HTML.jpg)

    图 4-3

    为 Mac 获取 Docker 社区版

2.  一旦你的机器上有了 `dmg` 文件，双击它，然后将 Moby the whale 拖拽到“应用程序”文件夹，如图 4-4 所示。

    ![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig4_HTML.jpg](img/465114_1_En_4_Fig4_HTML.jpg)

    图 4-4

    将 Moby the whale 拖拽到你的“应用程序”文件夹

3.  在“应用程序”文件夹中，双击 Docker 应用，如图 4-5 所示。

启动 `Docker.app` 后，使用你的系统密码进行授权。你需要管理员权限才能启动不同的 Docker 组件。

![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig7_HTML.jpg](img/465114_1_En_4_Fig7_HTML.jpg)

图 4-7

Docker 安装成功会显示一个包含后续步骤的弹出窗口

4.  顶部状态栏上的 Moby the whale 图标（如图 4-6 所示）表示 Docker 正在运行。

    ![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig6_HTML.jpg](img/465114_1_En_4_Fig6_HTML.jpg)

    图 4-6

    状态栏上的 Docker 图标

5.  如果你已成功安装应用，你还会看到一个包含成功消息、后续步骤和提示的弹出窗口，如图 4-7 所示。

要关闭此弹出窗口，请点击顶部状态栏上的鲸鱼图标。

6.  检查“关于 Docker”，以确保你拥有最新版本。

7.  右键点击状态栏上的鲸鱼图标，将提供设置或修改偏好的选项，如图 4-8 所示。

    ![../images/465114_1_En_4_Chapter/465114_1_En_4_Fig8_HTML.jpg](img/465114_1_En_4_Fig8_HTML.jpg)

    图 4-8

    右键点击状态栏图标上的 Docker 菜单

现在我们已经将 Docker 安装并运行在我们的机器上，让我们来看一些基本的 Docker 命令，这样你就可以进行尝试和实验。

### 基本 Docker 命令

以下是一些你可以开始使用的基本 Docker 命令。


好的，作为一名高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


### `docker container run`

该命令用于在新的容器中运行命令。当用户运行 Docker `run` 命令时，它会将容器隔离在其环境中，并将配置隔离在其本地文件系统中。

Docker `run` 命令指定一个镜像，以便在该镜像内部运行一个容器。

基本的 `docker container run` 命令格式如下：

```
docker container run  [OPTIONS]  IMAGE  [COMMAND]  [ARG...]
```

`Image` 是您希望在容器内运行的现有镜像。通过 `docker container run [OPTIONS]`，开发者可以修改镜像的默认设置。一些选项类型包括：

*   `-d`：您可以选择让容器在后台（分离模式）或前台运行。默认情况下，当未指定 `-d` 时，容器在前台运行。
*   `-a`：前台模式允许您将本地控制台附加到（容器内运行的）进程的标准输入输出上。

### `docker container create`

`docker container create` 命令允许您从先前构建的现有镜像创建新容器。如下所示。`-t` 命令代表 “tty”，它为容器设置一个伪生命周期，而 `-i` 命令代表 “interactive”（交互式），它保持标准输入打开，即使它没有被附加。

用法：

```
docker container create  [OPTIONS]  IMAGE [COMMAND]  [ARG...]
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker container create –t -i myApp bash
38001kjhasd7qhs8whs7sh38729wajsh352191j888dhasg2
kinnaryjangla@dev-abc:~/code/test$
```

### `docker container start`

`docker container start` 命令允许您启动一个新容器或一个先前已停止的容器，如下所示。`-t` 标志代表 “tty”，用于给容器一个伪生命周期。`-i` 标志保持标准输入打开，即使它没有被附加。

用法：

```
docker container start [OPTIONS] CONTAINER [CONTAINER...]
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker container create –t -i myApp bash 38001kjhasd7qhs8whs7sh38729wajsh352191j888dhasg20
kinnaryjangla@dev-abc:~/code/test$ docker start –a -i 38001kjhasd
root@38001kjhasd:/mnt/myApp #
```

### `docker container stop`

`docker container stop` 命令允许您停止当前正在运行的容器。

用法：

```
docker container stop [OPTIONS] CONTAINER [CONTAINER...]
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker container stop 38001kjhasd
```

### `docker image build`

`docker image build` 命令使用 Dockerfile 中的指令构建 Docker 镜像。

用法：

```
docker image build [OPTIONS] PATH | URL | -
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker image build myApp/.
Sending build context to Docker daemon  1.649MB
Step 1/6 : FROM openjdk:8
---> ef09cb43251e
Step 2/6 : ENV CONFIG_FILE config/myApp.dev.properties HEAP_SIZE 4G LOG4J_CONFIG_FILE config/log4j.dev.properties NEW_SIZE 2G JAVA_COMMAND java
---> Using cache
---> 09c7e98f7c49
Step 3/6 : WORKDIR /opt/myApp
---> Using cache
---> 3c29b8fa2f25
Step 4/6 : ARG ARTIFACT_PATH=target/myApp-0.1-SNAPSHOT-bin.tar.gz
---> Using cache
---> c563d2e7990c
Step 5/6 : ADD $ARTIFACT_PATH /opt/myApp/
Successfully built bd6110589d1b
```

### `docker image pull`

`docker image pull` 命令用于从 Docker 注册表中拉取镜像。

用法：

`docker image pull [OPTIONS] NAME[:TAG|@DIGEST]`

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker image pull alpine
Using default tag: latest
latest: Pulling from library/alpine
8e3ba11ec2a2: Pull complete
Digest: sha256:7043076348bf5040220df6ad703798fd8593a0918d06d3ce30c6c93be117e430
Status: Downloaded newer image for alpine:latest
kinnaryjangla@dev-abc:~/code/test$
```

### `docker search`

您可以使用 `docker search` 命令搜索 Docker 镜像。

用法：

```
docker search  [OPTIONS]  TERM
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker search alpine
NAME                                   DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
alpine                                 A minimal Docker image based on Alpine Lin...   4203      [OK]
mhart/alpine-node                      Minimal Node.js built on Alpine Linux           379
anapsix/alpine-java                    Oracle Java 8 (and 7) with GLIBC 2.28 over...   346                  [OK]
gliderlabs/alpine                      Image based on Alpine Linux will help you ...   177
frolvlad/alpine-glibc                  Alpine Docker image with glibc (~12MB)          162                  [OK]
alpine/git                             A  simple git container running in alpine ...   46                   [OK]
kiasaki/alpine-postgres                PostgreSQL docker image based on Alpine Linux   42                   [OK]
zzrot/alpine-caddy                     Caddy Server Docker Container running on A...   32                   [OK]
easypi/alpine-arm                      AlpineLinux for RaspberryPi                     30
davidcaste/alpine-tomcat               Apache Tomcat 7/8 using Oracle Java 7/8 wi...   30                   [OK]
byrnedo/alpine-curl                    Alpine linux with curl installed and set a...   17                   [OK]
etopian/alpine-php-wordpress           Alpine WordPress Nginx PHP-FPM WP-CLI           15                   [OK]
hermsi/alpine-sshd                     Dockerize your OpenSSH-server upon a light...   12                   [OK]
davidcaste/alpine-java-unlimited-jce   Oracle Java 8 (and 7) with GLIBC 2.21 over...   11                   [OK]
hermsi/alpine-fpm-php                  Dockerize your FPM PHP 7.2 upon a lightwei...   10                   [OK]
alpine/socat                           Run socat command in alpine container           10                   [OK]
graze/php-alpine                       Smallish php7 alpine image with some commo...   9                    [OK]
yobasystems/alpine-xen-orchestra       Xen Orchestra running on Alpine Linux [doc...   8                    [OK]
masterroshi/xmrig-alpine               Cryptonote CPU Miner wrapped in a Alpine D...   8
spotify/alpine                         Alpine image with `bash` and `curl`.            5                    [OK]
tenstartups/alpine                     Alpine linux base docker image with useful...   5                    [OK]
functions/alpine                       Alpine Linux / BusyBox with the OpenFaaS w...   4
govuk/gemstash-alpine                  Gemstash server running on Alpine               3                    [OK]
casept/alpine-amd64                    A basic alpine linux image.                     0
smartentry/alpine                      alpine with smartentry                          0                    [OK]
```

### `docker image ls`

`docker image ls` 命令用于列出宿主机上的所有 Docker 镜像。

用法：

```
docker image ls  [OPTIONS]  [REPOSITORY[:TAG]]
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker image ls
REPOSITORY    TAG          IMAGE ID      CREATED         SIZE
ubuntu        latest       cd6d8154f1e1   3 days ago     84.1MB
openjdk       7            bd6110589d1b   4 days ago     472MB
alpine        latest       11cd0b38bc3c   2 months ago   4.41MB
```

### `docker container ps`

`docker container ps` 命令用于列出在宿主机上运行的所有容器。

用法：

```
docker container ps  [OPTIONS]
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker container ps
CONTAINER ID    IMAGE    COMMAND                 CREATED
e55ce4b2e4f5    alpine   "./bin/docker_run_..."  6 days ago
119b4b5eed95    ubuntu   "./bin/docker_run_..."  6 days ago
```



### `docker container rm`

`docker container rm`命令用于移除一个或多个容器。除非使用`-f`标志强制移除，否则无法移除正在运行的容器，该操作会先停止容器，然后将其移除。要移除正在运行的容器，必须先使用`docker container stop <container-id>`命令将其停止。该命令的执行如下所示：

用法：

`docker container rm [OPTIONS] CONTAINER [CONTAINER...]`

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker container stop e55ce4b2e4f5
kinnaryjangla@dev-abc:~/code/test$ docker image rm 119b4b5eed95
```

### `docker container inspect`

该命令允许你查看容器的详细信息。

用法：

```
docker container inspect [OPTIONS] CONTAINER [CONTAINER...]
```

示例：

```
kinnaryjangla@dev-abc:~/code/test$ docker container inspect f9d4b5c9aa49
[
{
"Id": "f9d4b5c9aa49fb22b23ae0d377236e1da80ceebc14c67550e36f6c0345eb2062",
"Created": "2018-08-03T06:11:54.181815872Z",
"Path": "/test/bin/entry_point.sh",
"Args": [],
"State": {
"Status": "running",
"Running": true,
"Paused": false,
"Restarting": false,
"OOMKilled": false,
"Dead": false,
"Pid": 30163,
"ExitCode": 0,
"Error": "",
"StartedAt": "2018-08-03T06:11:58.414063235Z",
"FinishedAt": "0001-01-01T00:00:00Z"
},
"Image": "sha256:b657c637b59170b7ea275d0af93fed7b89b1c286aeacd5438052955911a89d7a",
"ResolvConfPath": "/var/lib/docker/containers/f9d4b5c9aa49fb22b23ae0d377236e1da80ceebc14c67550e36f6c0345eb2062/resolv.conf",
"HostnamePath": "/var/lib/docker/containers/f9d4b5c9aa49fb22b23ae0d377236e1da80ceebc14c67550e36f6c0345eb2062/hostname",
"HostsPath": "/var/lib/docker/containers/f9d4b5c9aa49fb22b23ae0d377236e1da80ceebc14c67550e36f6c0345eb2062/hosts",
"LogPath": "/var/lib/docker/containers/f9d4b5c9aa49fb22b23ae0d377236e1da80ceebc14c67550e36f6c0345eb2062/f9d4b5c9aa49fb22b23ae0d377236e1da80ceebc14c67550e36f6c0345eb2062-json.log",
"Name": "/webapp_selenium-chrome_1",
"RestartCount": 0,
"Driver": "overlay",
"MountLabel": "",
```

这些是一些可供你开始探索的基础命令。让我们通过一个端到端的 Hello World 小示例来深入理解。

在以下示例中，我们将拉取一个现有的 Hello World 镜像，运行它，并查看镜像和容器。

1.  首先，拉取`hello-world` Docker 镜像。这将从 Docker Hub 仓库中拉取该镜像。

    ```
    kinnaryjangla@dev-abc:~/code/test$ docker image pull hello-world
    Using default tag: latest
    Latest: Pulling from library/hello-world
    9bbdshfg673e39ja: Pull complete
    Digest: sha256: fkjdh7t6dauadubiadadia8dya98777da9fiudfhd9a86fidfbdfid8fydisch
    Status: Downloaded newer image for hello-world:latest
    ```

2.  使用`docker images`查看刚刚拉取的镜像，如下所示。

    ```
    kinnaryjangla@dev-abc:~/code/test$ docker image ls
    REPOSITORY    TAG      IMAGE ID      CREATED    SIZE
    Hello-world   latest   ekjad89sjdfd 2 months ago
    1.85kB
    ```

3.  现在运行`hello-world`镜像，这将在新容器中运行该镜像，如下所示。

    ```
    kinnaryjangla@dev-abc:~/code/test$ docker container run hello-world
    latest: Pulling from library/hello-world
    d1725b59e92d: Pull complete
    Digest: sha256:0add3ace90ecb4adbf7777e9aacf18357296e799f81cabc9fde470971e499788
    Status: Downloaded newer image for hello-world:latest
    Hello from Docker!
    This message shows that your installation appears to be working correctly.
    To generate this message, Docker took the following steps:
    1\. The Docker client contacted the Docker daemon.
    2\. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
    3\. The Docker daemon created a new container from that image which runs the executable that produces the output you are currently reading.
    4\. The Docker daemon streamed that output to the Docker client, which sent it to your terminal.
    To try something more ambitious, you can run an Ubuntu container with:
    $ docker run -it ubuntu bash
    Share images, automate workflows, and more with a free Docker ID:
    https://hub.docker.com/
    For more examples and ideas, visit:
    https://docs.docker.com/get-started/
    ```

前面的示例让你经历了一个端到端的场景：拉取一个现有的 Docker 镜像、查看镜像并运行镜像。

在下一章中，我们将更详细地介绍如何使用 Dockerfile 创建 Docker 镜像，并在 Docker 容器中运行这些镜像。

## 总结

在本章中，我们详细介绍了 Docker 术语，这些术语在本书前面的章节中已常用，并将在后续章节中继续使用。

我们还研究了 Docker 架构的不同组件，包括 Docker 引擎、Docker Hub、Docker 客户端、Docker 主机和 Docker 仓库。我们还了解了 Docker 守护进程如何创建不同的 Docker 对象。我们看到了如何使用 Docker Hub 来拉取现有的 Docker 镜像，并免费购买、出售或分发镜像。

此外，你还详细了解了如何在 Mac OS 平台上安装 Docker。

我们研究了一些基本的 Docker 命令，包括每个命令的示例用法和实例，以便你可以进一步探索。然后，我们完成了一个简单的端到端示例：拉取现有的 Hello World 镜像并运行它。

在下一章中，我将更详细地讲解如何从 Dockerfile 构建镜像并在容器中运行它。

