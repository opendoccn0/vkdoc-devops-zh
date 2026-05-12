# 3. 镜像创建、管理与仓库

在本章中，您将学习如何通过一个简单的流程来创建镜像和容器。考试中的难题通常集中在多阶段构建、Dockerfile 命令、Dockerfile 中的健康检查、`inspect` 命令选项以及用于管理镜像的客户端命令上。

因此，本章将涵盖以下主题：

*   包含用于管理镜像和容器的 CLI 命令的流程
*   流程中的 Dockerfile 命令
*   `inspect` 命令
*   多阶段构建以及如何优化您的镜像

## Docker 流程

Docker 流程始于客户端（CLI）使用 `docker pull` 子命令拉取镜像，如图 3-1 所示。Docker 引擎会检查镜像是否存在于本地主机上。如果没有，引擎将从仓库中拉取它。然后运行该镜像，并使用 `docker run` 子命令从该镜像创建一个容器。您可以将镜像视为一系列层的堆叠。容器是最顶层的那个层，您可以在基础镜像之上对其进行操作并添加任何命令和软件包。您可以使用 `docker commit` 子命令或 Dockerfile 来保存这个包含旧父镜像和所有新增内容的新镜像。流程的最后一步是使用 `docker push` 子命令将镜像推送到仓库。

![](img/519734_1_En_3_Fig1_HTML.png)

图 3-1

Docker 流程

Docker 中有两套命令：旧命令和新命令。旧（或旧版）命令集只有两个层级。第一个层级是 `docker`，第二个层级是子命令，例如 `docker pull <image name>`。新的标准命令集有三个层级。第一个层级是 `docker`，第二个层级是对象，第三个层级是子命令。镜像、容器、网络、节点和数据卷都是 Docker 对象的例子。在这种情况下，拉取镜像的命令是 `docker image pull <image name>`。考试中使用的是新的三级命令。因此，在本书中，我们将使用新的标准命令集。

### 拉取镜像

现在让我们按照图 3-2 所示的流程逐步进行操作。我们将从拉取镜像开始。

![](img/519734_1_En_3_Fig2_HTML.png)

图 3-2

拉取镜像

在 shell 提示符下，如清单 3-1 所示，输入 `docker image pull alpine`。Docker 引擎将为您拉取 alpine 镜像。要验证其是否已正确拉取，请使用 `docker image ls` 列出存储在 Docker 主机上的镜像。恭喜！您刚刚下载了您的第一个镜像！

```
$ docker image pull alpine
Using default tag: latest
latest: Pulling from library/alpine
5843afab3874: Pulling fs layer
5843afab3874: Verifying Checksum
5843afab3874: Pull complete
Digest: sha256:234cb88d3020898631af0ccbbcca9a66ae7306ecd30c9720690858c1b007d2a0
Status: Downloaded newer image for alpine:latest
docker.io/library/alpine:latest
$ docker image ls
REPOSITORY    TAG          IMAGE ID          CREATED            SIZE
alpine        latest       d4ff818577bc      3 weeks ago        5.6MB
```

清单 3-1：拉取镜像并列出主机上的所有镜像

`docker image ls` 的输出显示以下内容：

*   `REPOSITORY`：这是镜像的名称。在此示例中，仓库名称为 `alpine`。
*   `TAG`：这是镜像标签或版本。任何镜像都可以有多个标签对应同一个镜像 ID。Docker 引擎将 `latest` 指定为默认标签。
*   `IMAGE ID`：每个镜像可以有多个标签，但只有一个唯一的 64 位十六进制 ID。由 Docker 引擎自动生成。在默认显示中，Docker 仅显示前 12 位。要显示全部 64 位，请在 shell 中输入：`docker image ls --no-trunc`。
*   `CREATED`：显示镜像的创建时间。
*   `SIZE`：显示镜像的大小。

**注意**：如果您使用的是 Ubuntu 并收到以下错误：

`Error response from daemon: Get` `https://registry-1.docker.io/v2/:` `dial tcp: lookup registry-1.docker.io on 192.168.65.1:53: serv`

请输入 `sudo nano /etc/resolv.conf`。

将 nameserver 更改为 `8.8.8.8`。

保存，然后重试下载镜像。



### 构建容器

现在，你将基于之前下载的 `alpine` 镜像创建你的第一个容器，如图 3-3 所示。在终端中输入以下命令：`docker container run alpine echo "hello my first container"`。

![](img/519734_1_En_3_Fig3_HTML.png)

图 3-3

运行你的第一个容器

Docker 引擎将为你输出这条语句，如清单 3-2 所示。要列出你拥有的所有容器，请运行 `docker container ls -a`。在此命令中，`ls` 用于列出所有正在运行的容器。`-a` 选项用于列出所有容器，无论其状态如何。恭喜！你已经成功运行了第一个容器！

```
$ docker container run alpine echo "hello my first container"
$ docker container ls -a
CONTAINER ID  IMAGE   COMMAND                   CREATED         STATUS     PORTS           NAMES
d99b153cf127  alpine  "echo 'hello my firs..."  22 minutes ago  Exited (0) 22 minutes ago  xenodochial_stonebraker
```
清单 3-2
运行容器

输出结果说明如下：

-   **CONTAINER ID**：引擎自动生成的唯一 ID。与镜像 ID 类似，它也是 64 位十六进制数。为便于阅读，默认仅显示前 12 位。Docker 中的所有对象都将遵循类似的规则。

-   **IMAGE**：显示构建此容器所基于的基础镜像。

-   **COMMAND**：运行容器时发送的初始命令。

-   **CREATED**：容器的创建时间戳。

-   **STATUS**：显示容器的当前状态。可以是“正在运行”或“已退出”（如此示例所示）、“已创建”、“正在运行（已暂停）”。你可以通过使用命令 `docker container stop`、`docker container pause`、`docker container unpause`、`docker container start`、`docker container attach` 和 `docker container start -a` 来更改容器状态，以遍历容器的生命周期。

-   **PORTS**：显示该容器使用的端口。我们将在本书后面的第 4 章中讨论。

-   **NAMES**：显示容器的昵称。Docker 引擎会自动为容器生成一个文本名称，你可以将其与容器 ID 互换使用。此昵称的格式为 `形容词 _ 名词`。你可以在 `run` 子命令中使用 `--name` 选项设置你想要的名称，例如 `docker container run alpine --name myfirstcontainer`。

-   要清理本次实验，可使用 `docker image rm alpine` 删除镜像。类似地，要删除容器，请运行 `docker container rm d99b153cf127` 或 `docker container rm xenodochial_stonebraker`。你可以将多个 Docker 命令串联起来。例如，要删除你拥有的所有镜像，请使用 `docker image rm -f $(docker image ls -q)`。`-f` 选项用于强制删除镜像，因为如果存在基于某个镜像的容器，Docker 引擎默认会拒绝删除该镜像。`-q` 选项用于静默模式。Docker 引擎会先执行括号内的命令；因此，`docker image ls -q` 的输出将作为 `docker image rm -f` 的输入。类似地，要删除主机上的所有容器，请使用 `docker container rm -f $(docker container ls -aq)`。

### 容器生命周期

现在，我们尝试控制容器并更改其状态，如图 3-4 所示。在一个终端中，尝试以下操作：

![](img/519734_1_En_3_Fig4_HTML.png)

图 3-4

管理你的容器

```
docker container run -it --name test ubuntu /bin/bash
root@812ac3501f30:/# while true; do date;sleep 5;done
```

`-it` 代表交互式终端，用于与容器交互并在其中运行命令。它们属于 `run` 命令的选项，你可以根据需要组合多个选项。`-it` 与 `-i -t`、`-t -i` 或 `-ti` 等效。

在另一个终端中，尝试暂停这个每 5 秒打印一次日期的无限循环：

```
docker container pause test
```

第一个终端将暂停运行。输入 `docker container ls`。

要取消暂停，可输入 `docker container unpause test`。

要停止，请使用 `docker container stop test`。

停止容器后，容器将退出且不再运行。要验证这一点，请运行 `docker container ls`。你将不会在列表中找到 `test` 容器。同样，如果你想列出主机上的所有容器（包括已退出的），请运行 `docker container ls -a`。现在 `test` 会列出。但是，该容器仍然在主机上，并未被删除。要将其从主机上完全移除，请运行 `docker container rm test`。再次运行 `docker container ls -a`，`test` 已被移除，不在输出列表中。

管理容器的最后两个最重要命令是分离和附加容器。要以守护进程或分离模式运行容器，你可以在 `run` 子命令中使用 `-d` 选项。输入 `docker container run -d -it --name test1 ubuntu /bin/bash`，如清单 3-3 所示。此时会显示一个容器 ID，并且 Shell 会返回到你的控制台，但如果你运行 `docker container ls`，你会发现容器 `test1` 正在后台运行。如果你想与之交互，你需要通过运行 `docker container attach test1` 将交互式终端附加到它。例如，让我们在容器内安装 `curl` 作为新的一层。输入 `#apt-get update`，`#apt-get -y install curl`。现在，我们已安装了 `curl` 包。`ubuntu` 基础镜像始终保持不变。但是，要保存你的更改，你需要将此容器提交为一个新镜像，我们将在下一节中看到。

要退出交互模式，请输入 `exit`。容器已停止且不再运行。如果你想以后台分离模式重新运行，请输入 `docker container start test1`。如果你想以交互模式启动它，请输入 `docker container start -a test1`。这里的 `-a` 选项代表附加（attach），因此你可以一步完成启动容器并附加到它。最后这个命令等同于两个命令：先执行 `docker container start test1`，再执行 `docker container attach test1`。如果你想退出交互模式但保持容器在后台以分离模式运行而不退出，请使用转义序列：先按 `Ctrl+P`，然后按 `Ctrl+Q`。

要了解容器中执行的所有操作，你可以使用 `docker logs test1`。

图 3-5 总结了本小节中的所有命令并展示了容器的生命周期。

![](img/519734_1_En_3_Fig5_HTML.png)

图 3-5

容器生命周期

### 创建你的第一个镜像

要将此容器提交为新镜像，你可以使用 `docker commit` 子命令或通过 Dockerfile 来完成，如图 3-6 所示。在现实世界中，Dockerfile 是更实用的方法。不过，我们将会介绍这两种方式。

![](img/519734_1_En_3_Fig6_HTML.png)

图 3-6

创建你的第一个镜像



### 使用 Commit

在 Shell 中，输入 `docker container commit test1 testimage`。这将创建一个新镜像。

要检查镜像是否已创建，请运行 `docker image ls`。

```
$ docker container run -d -it --name test1 ubuntu /bin/bash
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
a31c7b29f4ad: Pull complete
Digest: sha256:b3e2e47d016c08b3396b5ebe06ab0b711c34e7f37b98c9d37abe794b71cea0a2
Status: Downloaded newer image for ubuntu:latest
50450d0d3643768ae6d7b4753a96c923866ddaca28f3fd204c249416c15e73fe
[node3] (local) root@192.168.0.16 ~
$ docker container ls
CONTAINER ID   IMAGE     COMMAND       CREATED          STATUS          PORTS     NAMES
50450d0d3643   ubuntu    "/bin/bash"   15 seconds ago   Up 13 seconds               test1
[node3] (local) root@192.168.0.16 ~
$ docker container attach test1
root@50450d0d3643:/# apt-get update
Get:1 http://security.ubuntu.com/ubuntu focal-security InRelease [114 kB]
[truncated]
Get:18 http://archive.ubuntu.com/ubuntu focal-backports/universe amd64 Packages [6303 B]
Fetched 18.4 MB in 2s (7886 kB/s)
Reading package lists... Done
root@50450d0d3643:/# apt-get install curl
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
ca-certificates krb5-locales libasn1-8-heimdal libbrotli1 [truncated]
libsqlite3-0 libssh-4 libssl1.1 libwind0-heimdal openssl publicsuffix
0 upgraded, 32 newly installed, 0 to remove and 0 not upgraded.
Need to get 5445 kB of archives.
After this operation, 16.7 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 libssl1.1 amd64 1.1.1f-1ubuntu2.4 [1319 kB]
[truncated]
Setting up curl (7.68.0-1ubuntu2.5) ...
Processing triggers for libc-bin (2.31-0ubuntu9.2) ...
Processing triggers for ca-certificates (20210119~20.04.1) ...
Updating certificates in /etc/ssl/certs...
0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done .
root@50450d0d3643:/# exit
exit
[node3] (local) root@192.168.0.16 ~
$ docker container commit test1 testimage
sha256:46e21a42b3cc374a43047527c6050832d25f6addbc2698d359355ed9687da2ae
[node3] (local) root@192.168.0.16 ~
$ docker image ls
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
testimage    latest    46e21a42b3cc   40 seconds ago   118MB
ubuntu       latest    c29284518f49   27 hours ago     72.8MB
代码清单 3-3
在容器内安装软件包并将其提交为新镜像
```

### 使用 Dockerfile

通过 Dockerfile 从容器创建镜像只需两步：

*   编写 Dockerfile。
*   构建 Dockerfile。

要验证镜像是否已构建并创建，可以列出镜像。要确认更改已刻录到镜像中，请将新镜像运行到一个新容器中。让我们通过一个逐步示例来了解。

*   打开您的文本编辑器（例如，Ubuntu 上的 vi 或 nano，或 Windows 上的记事本），并编写代码清单 3-4 中的代码。
*   保存为 `Dockerfile`，使用大写字母 `D` 且不带扩展名，例如，`vi Dockerfile`，如代码清单 3-5 所示。

```
FROM ubuntu:latest
RUN apt-get update && apt-get install curl -y
代码清单 3-4
创建您的第一个 Dockerfile
```

我们将使用以下命令构建镜像：`docker image build -t testimagedockerfile .`，如代码清单 3-5 所示，使用 `build` 子命令。`-t` 用于为镜像添加标签，末尾的 `.` 表示当前路径，而不是子目录。

```
[node4] (local) root@192.168.0.15 ~
$ vi Dockerfile
[node4] (local) root@192.168.0.15 ~
$ docker image build -t testimagedockerfile .
Sending build context to Docker daemon     47MB
Step 1/2 : FROM ubuntu:latest
---> c29284518f49
Step 2/2 : RUN apt-get update && apt-get install curl -y
---> Running in e5f44b8a41c9
Get:1 http://security.ubuntu.com/ubuntu focal-security InRelease [114 kB]
[truncated]
Running hooks in /etc/ca-certificates/update.d...
done.
Removing intermediate container e5f44b8a41c9
---> 849ccbc12892
Successfully built 849ccbc12892
Successfully tagged testimagedockerfile:latest
[node4] (local) root@192.168.0.15 ~
$ docker image ls
REPOSITORY            TAG       IMAGE ID       CREATED              SIZE
testimagedockerfile   latest    849ccbc12892   About a minute ago   118MB
ubuntu                latest    c29284518f49   27 hours ago         72.8MB
[node4] (local) root@192.168.0.15 ~
$ docker container run -it testimagedockerfile
root@ba9d24780c10:/# which curl
/usr/bin/curl
root@ba9d24780c10:/# exit
exit
代码清单 3-5
构建 Dockerfile
```

应显示一个路径，表明 `curl` 已安装在 `ubuntu` 中。要了解您下载的任何镜像层，请使用 `docker history testimagedockerfile`。

**注意**

如果您使用 `docker image build .` 构建镜像而不指定标签，镜像将成为未命名镜像，称为悬空镜像。您可以稍后使用 `docker image tag <镜像 ID> <镜像名称>` 为其命名。要删除所有悬空镜像，请使用 `docker image prune`。

### 推送您的镜像

这一步是 Docker 流程中的最后一步，如图 3-7 所示。现在，创建镜像后，您应将它们推送到仓库。在本例中，我们将使用 Docker Hub 作为我们的仓库。还有很多其他仓库，您也可以创建自己的本地仓库。如果您使用 Docker EE，则 DTR 就是您的本地仓库。您可以在 Docker Hub (`http://hub.docker.com`) 上创建一个免费帐户，并将您的镜像推送到那里。这些镜像也将可供公众使用。

![图 3-7](img/519734_1_En_3_Fig7_HTML.png)

图 3-7

推送您的镜像

要成功推送镜像，它们必须包含您在 Docker Hub 上的用户名。因此，我们需要使用 `docker image tag testimagedockerfile <您的用户名>/testimagedockerfile` 子命令来重命名镜像，如代码清单 3-6 所示。然后输入 `docker login` 并输入您的 Docker 用户名和密码。成功登录后，运行 `docker image push <您的用户名>/testimagedockerfile`。在浏览器中打开 Docker Hub 网站，刷新页面，找到已正确推送的镜像，如图 3-8 所示。对 `testimage` 镜像也执行相同操作。

![图 3-8](img/519734_1_En_3_Fig8_HTML.png)

图 3-8

在 Docker Hub 上检查您的镜像

```
$ docker image tag testimagedockerfile engyfouda/testimagedockerfile
[node4] (local) root@192.168.0.15 ~
$ docker image ls
REPOSITORY                     TAG      IMAGE ID     CREATED         SIZE
engyfouda/testimagedockerfile   latest   849ccbc12892  11 minutes ago   118MB
testimagedockerfile            latest   849ccbc12892  11 minutes ago   118MB
ubuntu                        latest   c29284518f49  27 hours ago    72.8MB
[node4] (local) root@192.168.0.15 ~
$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: engyfouda
Password:
Login Succeeded
[node4] (local) root@192.168.0.15 ~
$ docker image push engyfouda/testimagedockerfile
Using default tag: latest
The push refers to repository [docker.io/engyfouda/testimagedockerfile]
7e0a236b04b9: Pushed
a70daca533d0: Mounted from library/ubuntu
latest: digest: sha256:b2f94dcb21a700c9a87b3721abd4ffd4b14869782307d6723d7529488dd80e15 size: 741
代码清单 3-6
将您的镜像推送到 Docker Hub
```



## Dockerfile 指令详解

Dockerfile 是一个文本文件，**不区分大小写**。但按照惯例，指令通常使用大写字母书写。部分指令会创建新的镜像层，而其他指令则为镜像添加元数据。

- 创建新层的指令示例：`FROM`、`RUN`、`COPY`
- 添加元数据的指令示例：`EXPOSE`、`WORKDIR`、`ENV`、`ENTRYPOINT`

本节将重点介绍 DCA 考试中涉及的指令，而非 Dockerfile 中可用的全部指令。如需更多细节，可查阅 Docker 官方文档。

### FROM 指令

- 你必须在 Dockerfile 中以 `FROM` 指令开头，以指定基础镜像。如果要创建一个没有父镜像的全新镜像，请使用 `FROM scratch`。
- `FROM` 指令可以使用任意次数，我们将在后面的多阶段构建中看到这一点。
- 示例：`FROM ubuntu`

### MAINTAINER 指令

- 这是一个元数据指令，用于注明 Dockerfile 作者的联系方式。
- 示例：`MAINTAINER Engy <efoda@ieee.org>`

### COPY 指令

- 该指令用于将本地主机上的文件和目录复制到容器中。
- 示例：`COPY test /newdir/test`

### ADD 指令

`COPY` 和 `ADD` 指令的区别是 DCA 考试中几乎必考的陷阱题。具体区别如下：

- `ADD` 支持 URL 处理，而 `COPY` 不支持。
- `ADD` 支持额外的功能，例如本地 tar 包自动解压。
- `ADD` 支持正则表达式处理，而 `COPY` 不支持。
- 示例：`ADD http://www.mysite.com/file.tar.gz/code/source`

### ENV 指令

- 该指令用于设置容器中的环境变量，例如，设置一个不同于 Docker 引擎默认长路径的日志路径。
- 示例：`ENV log_dir /var/log`

### USER 指令

- 默认情况下，Docker 引擎会将容器用户设置为 root，这可能会带来安全风险。实际上，不应轻易授予 root 权限。因此，你应该为容器设置用户 ID 和用户名。
- 示例：`USER 75 engy`

### WORKDIR 指令

- 使用 `WORKDIR` 来设置你的工作目录。
- 这里常出现的陷阱题是：`WORKDIR` 指令中提供的路径会拼接在一起。我们通过一个例子来说明这一点。
- 示例：如下配置中，`RUN` 指令将在 `/var/source` 路径下执行。

```
WORKDIR /var
WORKDIR source
RUN apt-get update
```

### VOLUME 指令

- `VOLUME` 指令会在镜像文件系统中创建一个目录，该目录之后可用于挂载来自 Docker 主机或其他容器的卷。我们将在第 5 章详细讨论。
- 示例：`VOLUME vol`

### EXPOSE 指令

- 该指令用于使容器端口可从浏览器访问（即容器外部），以便外界可以向容器服务发送请求。我们将在第 4 章详细讨论。
- 你可以在单行中指定多个端口。
- 默认情况下，Docker 引擎会将 TCP 分配为协议。
- 示例：`EXPOSE 8081 80/udp`
- 此示例将暴露 8081 端口作为 TCP 端口，80 端口作为 UDP 端口。

### RUN 指令

- `RUN` 是 Dockerfile 中最常用的指令之一。你可以在构建镜像时使用它在镜像内安装任何软件包，并创建一个新的镜像层。例如，你的应用程序需要更新 `ubuntu` 并安装 `curl`。
- 在这种情况下，你的 Dockerfile 将如下所示：

```
FROM ubuntu
RUN apt-get update && apt-get install curl
```

### CMD 指令

同样，你可能会遇到关于 `RUN` 和 `CMD` 指令区别的问题。区别如下：

- 正如我们在前面的例子中看到的，`CMD` 是在你从镜像运行容器时执行的；而 `RUN` 指令，如我们之前所述，是在镜像构建过程中执行的。
- 一个 Dockerfile 中只能有一条 `CMD` 指令。如果你添加了多条，只有最后一条会生效。而同一个 Dockerfile 中你可以根据需要添加任意多条 `RUN` 指令。
- 你可以为 `CMD` 指令添加健康检查，例如 `HEALTHCHECK CMD curl --fail http://localhost/health || exit 1`，这告诉 Docker 引擎，如果容器健康检查失败，则退出容器并返回状态码 1。
- 当 `CMD` 与 `ENTRYPOINT` 指令结合使用时，其语法应使用此形式：`["param", "param", "param"]`。如果单独使用，则应为 `CMD ["executable", "param1", "param2"...]` 的形式。
- 示例：`CMD "echo" "Hello World!"`

### ENTRYPOINT 指令

- 要在一个镜像创建容器后立即运行一个可执行命令，请使用 `ENTRYPOINT` 指令。
- 同样，你可能会遇到关于 `ENTRYPOINT` 和 `CMD` 的陷阱题；请记住，`ENTRYPOINT` 会覆盖 `CMD` 指令，并且 `CMD` 的参数会被用作 `ENTRYPOINT` 的参数。
- 例如，你的 Dockerfile 包含以下两条指令：
- 当你基于此镜像运行一个容器时，Docker 引擎会将其执行为 `ENTRYPOINT echo "This is my container"`，并输出 `This is my container`。

```
CMD "This is my container"
ENTRYPOINT echo
```

### inspect 命令

你可以使用 `inspect` 子命令来获取 Docker 中任何对象的所有详细信息。考试重点关注 `--filter` 和 `--format` 选项。这些选项同样是 `docker image ls` 命令中的选项。

让我们尝试检查你的 `testimage`；运行 `docker image inspect testimage`。输出内容会非常长，由多个部分和子部分组成。如果你想要特定的值，可以在 `--format` 选项后按顺序添加它们。例如，要获取镜像兼容的架构和操作系统，可以运行 `docker image inspect –format='{{.Architecture}} {{.Os}}' <image-id>`。其中 `Architecture` 是主要部分，`OS` 是其内部的子部分。

`--filter` 选项的一个例子是仅过滤出悬空镜像。你可以通过运行 `docker image ls --filter dangling=true` 来实现。

### 多阶段构建

多阶段镜像构建的主要目的是通过选择性地从先前阶段复制构建产物来优化镜像，保持镜像较小。在这种情况下，Dockerfile 将包含多条 `FROM` 指令。你也可以为各个阶段命名。

以下是一个多阶段 Dockerfile 的示例，其中第一阶段被命名为 `builder`：

```
FROM golang:1.16 AS builder
WORKDIR /go/src/github.com/alexellis/href-counter/
RUN go get -d -v golang.org/x/net/html
COPY app.go    .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o app .
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /go/src/github.com/alexellis/href-counter/app .
CMD ["./app"]
```

以上示例来自以下链接的 Docker 官方文档：[`docs.docker.com/develop/develop-images/multistage-build/`](https://docs.docker.com/develop/develop-images/multistage-build/)。

## 总结

本章详细讨论了 Docker 工作流和容器生命周期。这些概念是理解和运用 Docker 的基石。此外，还讨论了如何使用多阶段构建来优化镜像并减小其大小这一关键概念。



