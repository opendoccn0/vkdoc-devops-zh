# 2. 安装与配置

Docker 有两个版本：社区版（CE，完全免费）和企业版（EE，非免费）。本章将重点介绍 Docker 社区版（CE）的安装。第 6 章、第 7 章和第 8 章将详细展示如何安装、配置和使用 Docker 企业版及其组件。本章列出了两个版本通用的配置命令。许多考试题目会测试你对这些通用命令的掌握程度。

必须指出的是，安装与配置的考试部分由本章及前述章节共同覆盖。此外，本章各小节之间并非相互关联，但均属于安装与配置的考试范畴。

本章将涵盖以下主题：

1. 如何为各种操作系统安装 Docker CE
2. 容器化与虚拟化的区别
3. 如何搭建本地注册表
4. 日志驱动程序的配置
5. 如何设置集群、配置管理节点、添加工作节点以及扩展系统
6. 命名空间和`cgroups`的用法

## 如何为各种操作系统安装 Docker CE

Docker 提供了可安装于多种操作系统的版本。你可以在 Docker Hub 上找到它们：[`https://hub.docker.com/search?type=edition&offering=community`](https://hub.docker.com/search%253Ftype%253Dedition%2526offering%253Dcommunity)。

对于 Ubuntu，使用以下命令：`wget –qO-` `https://get.docker.com/` `| sh`。

对于 Microsoft Windows，请启用 Hyper-V 并开启虚拟化功能。如果虚拟化未启用，请进入计算机 BIOS 并启用它。对于 Windows 10 专业版或企业版 64 位，或安装了 WSL 2 的 Windows 10 家庭版 64 位，请安装 Docker Desktop for Windows。步骤非常直接：下载 exe 文件并按照说明操作。

然而，对于 Windows 7、8 和 10 家庭版，请使用 Docker Toolbox 和 Oracle VirtualBox。每次你都需要点击 Kitematic (Alpha) 图标，如图 2-1 所示。

![](img/519734_1_En_2_Fig1_HTML.jpg)

图 2-1 Kitematic (Alpha) 图标

Kitematic 成功启动后，双击 Docker Quickstart Terminal 图标，如图 2-2 所示。

![](img/519734_1_En_2_Fig2_HTML.jpg)

图 2-2 Docker Quickstart Terminal

如果宿主操作系统是 Windows，并且在其上方的虚拟机中安装了 Ubuntu，请通过以下链接避免 Ubuntu VirtualBox 客户机上的 "VboxClient Fail To Start" 错误：

[`https://websiteforstudents.com/how-to-fix-vboxclient-fail-to-start-error-on-ubuntu-virtalbox-guest-machines/`](https://websiteforstudents.com/how-to-fix-vboxclient-fail-to-start-error-on-ubuntu-virtalbox-guest-machines/)

DCA 考试中不会涉及这一点，但它可能导致安装问题，使你无法完成本书后续的实践实验。

## 容器化与虚拟化的区别

虚拟机代表硬件级别的虚拟化，即在宿主操作系统之上再下载一个操作系统。因此，它们体积庞大且完全隔离。无法使用 SSH 或 TTY，并且是完全安全的。

另一方面，容器代表操作系统级别的虚拟化。你可以根据应用需求，在容器中下载任意数量的不同操作系统。容器轻量且快速；然而，它们并非完全隔离，而是安全的，详见第 11 章。

## 如何搭建一个本地仓库

Docker 仓库（registry）是一个可以推送、拉取和存储 Docker 镜像的位置。注册用户在仓库中拥有自己的空间。这个以用户名命名的空间称为仓库（repository）。仓库是用于存储镜像的命名空间。例如，假设一个用户有一个名为 `firstapp` 的公共镜像，并已推送到 Docker Hub。要访问此镜像，必须使用镜像仓库名，即 `<username>/<image name>`。在这个例子中，假设我是镜像所有者，那么镜像仓库就是 `engyfouda/firstapp`。

仓库可以由第三方托管，作为公共或私有仓库。Docker Hub 就是一个例子。在本书后面，我们将学习 Docker Trusted Registry 以及如何安装它并将其与 Docker EE 一起使用。此外，还有 Google Container Registry 和 AWS Container Registry。

让我们看看如何搭建和使用一个本地仓库。搭建过程简单快速。正如我们将看到的，它只需要一条命令。为了测试它，我们将从 Docker Hub 拉取任意镜像，然后将其推送到我们的本地仓库，删除所有本地镜像，再从本地仓库拉取它。

要搭建一个没有图形用户界面（GUI）的本地仓库，我们将使用 Docker Hub 上一个名为 Registry 且标签为 2（`registry:2`）的仓库镜像。安装命令是 `docker run -d -p 5000:5000 --restart=always --name registry registry:2`。基本上，我们基于 `registry:2` 镜像创建一个容器。`-d` 选项用于以后台守护进程模式运行。`-p` 用于设置 <host port="">：<container port="">；我们将在第 4 章详细讨论端口。我们将 `restart` 策略设置为 `always`，并将容器名称设置为 `registry`。

为了测试这个仓库，我们从 Docker Hub 拉取任意镜像，例如 `docker pull busybox`。然后使用 `docker tag busybox localhost:5000/firstapp` 将其重命名，添加本地仓库名。现在，使用 `docker push localhost:5000/firstapp` 将其推送到本地仓库。使用 `docker image remove busybox` 和 `docker image remove localhost:5000/firstapp` 删除所有本地镜像。为了确保没有这些镜像的痕迹，使用 `docker image ls` 列出镜像，我们将发现列表中不再有这些镜像。从我们的本地仓库拉取镜像：`docker pull localhost:5000/firstapp`。

要移除本地仓库，请使用 `docker container stop registry && docker container rm -v registry` 停止并移除它。

要添加 GUI，请按照此网站上的步骤操作：[`http://joxit.github.io/docker-registry-ui/`](http://joxit.github.io/docker-registry-ui/)。

## 日志驱动程序的配置

默认情况下，Docker 使用 json-file 日志驱动程序，它在内部将容器日志缓存为 JSON 格式。要获取日志，请使用 `docker logs <Container ID or name>` 子命令。

Docker 还可以使用其他驱动程序，例如 `splunk`、`journald`，以及用于禁用日志记录的 `none`。要配置日志驱动程序，请执行 `docker run -it --log-driver <log driver> <image>` 子命令。

要获取驱动程序类型，请执行 `docker inspect -f '{{.HostConfig.LogConfig.Type}}' <CONTAINER>`。

## 命名空间和 Cgroups 的用途

每个容器与其他容器隔离，并拥有自己的资源。这些资源称为命名空间（namespaces），例如 PID（进程 ID）、PPID（父进程 ID）、网络、挂载点等。容器之间的完全隔离确保了安全性，并阻止一个容器进入另一个容器并将其搞乱。

Docker 中另一个基本的安全特性是 cgroups，它代表容器之间共享的资源，例如 CPU、内存和磁盘 I/O。Docker 有合理的默认设置，不允许一个容器占用所有共享资源，也不允许其他容器无法使用它们。

## 如何搭建 Swarm、配置管理器、添加节点并扩展系统

本节将初步介绍如何使用 Docker swarm 进行生产部署。我们将在本书后面详细学习。首先，我们将学习如何构建包含一个管理节点和一个工作节点的最简单的 swarm。然后在后面的实践实验中，我们将学习如何扩展节点数量，如何配置它，以及如何指定哪些节点是管理节点，哪些是工作节点。

### 首先，构建一个包含一个管理节点和一个工作节点的简单 Swarm


# Docker Swarm 集群搭建与服务管理

1.  访问 [`https://labs.play-with-docker.com`](https://labs.play-with-docker.com)。在第 6、7 和 8 章中，我们将学习如何使用 `docker-machine` 在同一台机器上创建多个节点。在现实世界中，每个节点可以是一台服务器、一个树莓派、一台个人电脑或一台手持设备。

2.  新增两个实例：节点 1 为管理节点，节点 2 为工作节点。

3.  注意：常用的复制粘贴快捷键将不起作用。复制请使用 `Ctrl+Insert`，粘贴请使用 `Shift+Insert`。

4.  要初始化一个 swarm，请运行 `docker swarm init --advertise-addr <IP>`。IP 地址位于 Docker Playground 页面的顶部。系统会生成一个用于添加更多节点的 token 指令，请复制该指令。

5.  在节点 2 上粘贴并运行该指令，将其作为工作节点添加到集群中。

6.  返回第一个节点。要列出集群中的所有节点，请运行 `docker node ls`。

7.  使用 `docker network create -d overlay mynet` 创建一个新的 overlay 网络。在第 4 章中，我们将了解更多关于网络类型的内容。

8.  要运行一个服务，请运行 `docker service create --name myservice --network mynet --publish published=80,target=80,mode=host --replicas 2 engyfouda/kgpoundconverter:linux`。

9.  要列出所有服务，请运行 `docker service ls`。

10. 运行 `docker service ps myservice`。

## 其次，让我们扩展到五个副本

1.  假设业务正在蓬勃发展，我们需要更多节点来满足客户需求。在本示例中，我们将仅扩展到五个节点，因为 Docker Playground 只允许五个实例。

2.  最好始终使用奇数个管理节点。我们将在第 4 章中讨论最佳实践。

3.  因此，我们的新集群将包含三个管理节点和两个工作节点。

4.  通过点击 `Create new instance` 按钮，再创建三个实例——节点 3、4、5。

5.  在节点 1 上，运行 `docker swarm join-token manager` 以获取添加管理节点的 token。在节点 3 和节点 4 上运行此指令。

6.  同样，要获取添加工作节点的 token，请运行 `docker swarm join-token worker`。

7.  在节点 5 上运行 token 指令。

8.  要列出所有节点，请运行 `docker node ls`。

9.  它将显示五个节点，其中节点 1 是主节点，节点 3 和节点 4 是管理节点。

10. 在节点 1 上，运行 `docker service scale myservice=5` 以将服务扩展到五个副本。

11. 要查看每个副本运行在哪个节点上，请运行 `docker service ps myservice`。

12. 在节点 1 上，运行 `docker service rm myservice` 以移除该服务。

13. 要移除网络，请运行 `docker network rm mynet`。

## 总结

本书的多个章节涵盖了安装与配置的考试部分。本章是第一章，仅涉及 Docker CE 的安装。此外，本章还涵盖了容器化与虚拟化之间的区别、如何设置本地仓库以及日志驱动程序的配置。此外，还介绍了如何设置 swarm、配置管理节点、添加节点、扩展系统以及命名空间和 cgroups 的使用。
