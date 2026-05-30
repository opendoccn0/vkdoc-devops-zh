# 二、安装 Linux

安装 Linux 是大多数开发人员和所有 Linux 管理员都熟悉的任务。有几种 Linux 发行版，包括 Red Hat Linux、Ubuntu、openSuse 和 Oracle Linux。安装 Linux 的一些选项包括使用 Amazon Linux AMIs、ISO 映像和虚拟机映像。Linux 也可以使用 Docker 镜像来安装。Docker 公共存储库（[`https://hub.docker.com/`](https://hub.docker.com/)）提供了几个用于 Linux 发行版的 Docker 映像。在本章中，我们将使用 Docker 映像安装 Oracle Linux。

*   设置环境
*   下载 Docker 映像
*   列出 Docker 映像
*   以分离模式运行容器
*   在前台运行容器
*   列出 Docker 容器
*   查找 Oracle Linux 容器信息
*   列出容器进程
*   启动交互式 Shell
*   创建容器
*   停止容器
*   移除容器

## 设置环境

本章需要以下软件:

*   Docker（使用 1.8.x 版本）
*   适用于 Oracle Linux 的 docker image
*   主机 Linux 操作系统（使用 Amazon EC2 AMI）

对于主机操作系统，我们在 Amazon EC2 上使用了 Red Hat Enterprise Linux 7.1 (HVM)，SSD 卷类型- ami-12663b7a。使用以下命令登录 Amazon EC2 实例；不同用户的 IP 地址（54.165.251.73）会有所不同，可以按照附录 a 中的说明获取。

`ssh -i "docker.pem" ec2-user@54.165.251.73`

按照第一章中的说明安装 Docker。用下面的命令启动 Docker。

`sudo service docker start`

一条 OK 消息表明 Docker 已经启动。要确认 Docker 已经开始运行以下命令。

`sudo service docker status`

如果 `Active:` 标签具有如图 2-1 所示的活动（运行）值，则 Docker 已经启动并准备在 Docker 容器中部署应用。

![A978-1-4842-1830-3_2_Fig1_HTML.jpg](img/A978-1-4842-1830-3_2_Fig1_HTML.jpg)

图 2-1。Finding Docker Status

## 下载 Docker 映像

我们使用了 Docker Hub 存储库中的 Docker 映像 `oraclelinux`（[`Hub . Docker . com/_/Oracle Linux/`](https://hub.docker.com/_/oraclelinux/)）。使用以下命令下载最新版本的 `oraclelinux` Docker 映像。

`sudo docker pull oraclelinux`

Docker 映像被标记到映像名称，以区分映像的变体（或版本）。例如，要下载 `oraclelinux` 6.6 版本，运行以下命令。

`sudo docker pull oraclelinux:6.6`

要下载 `oraclelinux` 7 版本，运行以下命令。

`sudo docker pull oraclelinux:7`

如图 2-2 中的输出所示，下载 `oraclelinux` 6.6 和 7 版本的 Docker 映像。

![A978-1-4842-1830-3_2_Fig2_HTML.jpg](img/A978-1-4842-1830-3_2_Fig2_HTML.jpg)

图 2-2。Downloading Docker Images

## 列出 Docker 映像

可以使用以下命令列出下载并可用于运行应用的 Docker 映像。

`sudo docker images`

两张 `oraclelinux` 图片；版本 6.6 和 7 如图 2-3 所示。标签列列出了映像的版本（或变体）。

![A978-1-4842-1830-3_2_Fig3_HTML.jpg](img/A978-1-4842-1830-3_2_Fig3_HTML.jpg)

图 2-3。Listing Docker Images

## 以分离模式运行容器

`docker run` 命令用于运行容器中的进程。`docker run` 命令可以在分离模式或连接模式下运行。在分离模式下，容器与命令行分离，I/O 通过网络和共享卷完成。下面的命令语法将以分离模式运行 Docker 容器，如 `–d` 选项所示。`–name` 选项设置容器的名称。

`sudo docker run –d --name <container-name> <image-name>`

如果使用 `–d` 选项指定 `–I–t` 选项，则不会启动交互式终端或 shell。例如，运行以下命令，使用标签为 6.6 的 `oraclelinux` Docker 映像以分离模式启动名为 `oraclelinux` 的容器。

`sudo docker run –i –t –d --name oraclelinux6 oraclelinux:6.6`

即使指定了 `–i` 和 `–t` 选项，容器还是以分离模式运行，如图 2-4 所示。

![A978-1-4842-1830-3_2_Fig4_HTML.jpg](img/A978-1-4842-1830-3_2_Fig4_HTML.jpg)

图 2-4。Starting Docker Container in Detached Mode

在分离模式下，Docker 容器与 STDIN、STDOUT 和 STDERR 流分离。`–RM` 选项不能在分离模式下使用。关于 `docker run` 命令语法的详细信息，请参考 [`docs . docker . com/engine/reference/run/`](https://docs.docker.com/engine/reference/run/)。

## 在前台运行容器

要在附加模式下运行 Docker 容器，省略 `–d` 选项。

`sudo docker run <image-name>`

在附加模式下，启动一个容器进程并将其附加到所有标准流（STDIN、STDOUT 和 STDERR）。`–name` 选项也可在附加模式下用于指定容器名称。要启动一个交互式终端，使用 `–i` 和 `–t` 选项，这将为容器进程分配一个 tty。如果指定了 `–RM` 选项，则会在容器退出后清理容器资源，包括分配给容器的文件系统。运行以下命令，使用 `oraclelinux:7.0` Docker 映像运行容器进程；`–name` 选项为容器指定一个名称，`–i –t` 选项启动一个交互终端（tty），`–rm` 选项在容器退出后清理容器。

`sudo docker run –i –t –rm –name oraclelinux7 oraclelinux:7.0`

使用 `oracleinux` 映像的 Docker 容器进程启动并连接到一个交互式 shell 或 tty，如图 2-5 所示。

![A978-1-4842-1830-3_2_Fig5_HTML.jpg](img/A978-1-4842-1830-3_2_Fig5_HTML.jpg)

图 2-5。Starting Docker Container in Attached Mode

容器名称必须唯一。如果启动了与正在运行的容器同名的容器，则会产生如图 2-6 所示的错误。

![A978-1-4842-1830-3_2_Fig6_HTML.jpg](img/A978-1-4842-1830-3_2_Fig6_HTML.jpg)

图 2-6。Container Name must be Unique

## 列出 Docker 容器

Docker 容器可以运行，也可以不运行。运行以下命令列出正在运行的 Docker 容器。

`sudo docker ps`

唯一运行的容器 `oraclelinux:6.6` 和 `oraclelinux:7.0` 如图 2-7 所示。“状态”列指示容器是“启动”并正在运行还是“已退出”。容器 ID 列列出了容器 ID。

![A978-1-4842-1830-3_2_Fig7_HTML.jpg](img/A978-1-4842-1830-3_2_Fig7_HTML.jpg)

图 2-7。Listing Running Docker Containers

要列出所有正在运行或已退出的容器，请运行以下命令。

`sudo docker ps –a`

已经退出的容器也会被列出，如图 2-8 所示。

![A978-1-4842-1830-3_2_Fig8_HTML.jpg](img/A978-1-4842-1830-3_2_Fig8_HTML.jpg)

图 2-8。Listing All Docker Containers

## 查找 Oracle Linux 容器信息

可以用`docker inspect`命令列出一个容器的信息。运行以下命令列出有关容器`oraclelinux7`的信息。

```
sudo docker inspect oraclelinux7
```

容器细节以 JSON 格式列出，如图 2-9 所示。

![A978-1-4842-1830-3_2_Fig9_HTML.jpg](img/A978-1-4842-1830-3_2_Fig9_HTML.jpg)

图 2-9。Output from docker inspect

## 列出容器进程

用`docker top`命令列出容器正在运行的进程。下面的命令列出了由`oraclelinux6`容器运行的进程。

```
sudo docker top oraclelinux6
```

如图 2-10 所示，UID 和 PID 在为进程列出的列中。

![A978-1-4842-1830-3_2_Fig10_HTML.jpg](img/A978-1-4842-1830-3_2_Fig10_HTML.jpg)

图 2-10。Listing Container Processes

## 启动交互式 Shell

当使用附加模式和`–i –t`选项使用`docker run`命令启动容器进程时，可以启动交互式 shell 或 tty，以指示交互式终端。

```
sudo docker run –i –t --rm <image-name>
```

运行以下命令来运行`oraclelinux:7.0`映像的容器并启动 tty 终端。

```
sudo docker run –i –t --rm –name oraclelinux7 oraclelinux:7.0
```

如图 2-11 所示，一个交互式 shell 启动，容器进程连接到终端。

![A978-1-4842-1830-3_2_Fig11_HTML.jpg](img/A978-1-4842-1830-3_2_Fig11_HTML.jpg)

图 2-11。The interactive shell gets started when a Docker container is started in Attached Mode

如果已经使用`–d`选项在分离模式下启动了容器进程，可以使用以下命令语法启动交互式终端。

```
docker exec -i -t <container> bash
```

`–i`和`–t`选项可以合并成`–it`。运行下面的命令为`oraclelinux6`容器启动一个 tty。

```
sudo docker exec –it oraclelinux6 bash
```

交互式 tty 启动，如图 2-12 所示。

![A978-1-4842-1830-3_2_Fig12_HTML.jpg](img/A978-1-4842-1830-3_2_Fig12_HTML.jpg)

图 2-12。Starting an Interactive Terminal for a Docker Docker Container running in Detached Mode

无论 tty 是在使用`–rm`、`-it`选项启动容器进程时启动，还是随后使用前面的命令启动，容器命令都可以在交互式 shell 中运行。在交互式外壳中运行的命令指向在容器中运行的软件或应用。例如，如果 Docker 容器运行 Oracle Linux，则 tty 命令适用于 Oracle Linux 平台。例如，使用以下命令输出 Oracle 版本。

```
cat /etc/oracle-release
```

Oracle Linux Server 版如图 2-13 所示。

![A978-1-4842-1830-3_2_Fig13_HTML.jpg](img/A978-1-4842-1830-3_2_Fig13_HTML.jpg)

图 2-13。Outputting Oracle Release

运行其他一些 Linux 命令来创建一个目录，设置该目录的权限，并列出文件和目录。

```
mkdir /orcl
chmod 777 /orcl
ls -l
```

`/orcl`目录被创建并被列出，如图 2-14 所示。

![A978-1-4842-1830-3_2_Fig14_HTML.jpg](img/A978-1-4842-1830-3_2_Fig14_HTML.jpg)

图 2-14。Listing Files and Directories

运行`exit`命令退出交互 shell，如图 2-15 所示。

![A978-1-4842-1830-3_2_Fig15_HTML.jpg](img/A978-1-4842-1830-3_2_Fig15_HTML.jpg)

图 2-15。Running the exit Command

## 创建容器

`docker create`命令用于创建一个容器。运行以下命令为`oraclelinux:6.6`映像创建一个名为`orcl6`的容器。即使指定了`–i –t`选项，交互式 shell 也不会启动。

```
docker create -i -t --name orcl6 oraclelinux:6.6 /bin/bash
```

要启动 Docker 容器`orcl6`和用于`orcl6`容器的交互式 shell，运行`docker start`命令。`-a`和`-i`选项将当前 shell 的标准输入、标准输出和标准错误流附加到容器中。所有信号都被转发到容器。

```
sudo docker start –a –i orcl6
```

Docker 容器`orcl6`和一个交互 shell 开始如图 2-16 所示。

![A978-1-4842-1830-3_2_Fig16_HTML.jpg](img/A978-1-4842-1830-3_2_Fig16_HTML.jpg)

图 2-16。Starting an Interactive Shell with docker start

## 停止容器

要停止正在运行的容器，运行`docker stop`命令。运行以下命令来停止`orcl6`容器。

```
sudo docker stop orcl6
```

`orcl6`容器停止，如图 2-17 所示。

![A978-1-4842-1830-3_2_Fig17_HTML.jpg](img/A978-1-4842-1830-3_2_Fig17_HTML.jpg)

图 2-17。Stopping a Docker Container

随后，`docker ps –a`命令会将`orcl6`容器列为“已退出”，如图 2-18 所示。

![A978-1-4842-1830-3_2_Fig18_HTML.jpg](img/A978-1-4842-1830-3_2_Fig18_HTML.jpg)

图 2-18。Listing an Exited Container

## 移除容器

要移除容器，运行`docker rm`命令。移除前必须先停止容器，否则`docker rm`命令不会移除容器。运行以下命令删除`orcl6`容器。

```
sudo docker rm orcl6
```

`orcl6`容器被移除，如图 2-19 所示。

![A978-1-4842-1830-3_2_Fig19_HTML.jpg](img/A978-1-4842-1830-3_2_Fig19_HTML.jpg)

图 2-19。Removing A Docker Container

## 摘要

在本章中，我们在 Docker 容器中安装了 Oracle Linux。我们讨论了如何下载 Docker 映像并运行容器进程。我们还讨论了使用不同的映像标签、启动交互式 shell、运行容器的不同模式，以及启动、停止和删除容器。在下一章，我们将讨论在 Docker 容器中运行 Oracle 数据库。