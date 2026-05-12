# 1. 从虚拟机到容器

在本章中，我们将阐明通过容器部署应用程序相较于传统使用虚拟机的方法的优势，同时观察容器在解决相同问题集时相较于虚拟机所提供的优势。

在大型环境中，例如企业环境中的典型情况，需要托管和支持成百上千个应用程序时，通过虚拟机部署和管理这些应用程序的问题主要可以分为两类，即：

1.  **依赖地狱**：共享库、操作系统和应用程序包之间的依赖问题
2.  **效率与成本控制**：计算资源的有效利用

## 依赖地狱

任何一个曾在运行多个应用程序的 Windows 虚拟机上安装过 Microsoft 运行时库，或者必须在 Linux 上升级包系统的人，都能告诉你这会有多复杂。

自计算机进入商业应用世界以来，为了支持现实世界的应用程序和解决问题，构成应用栈的各种组件（包括硬件和软件）之间一直存在依赖问题。

应用程序软件所基于的技术栈（例如 Java）有其版本；这个 Java 版本被设计为运行在特定的运行时库集之上，而这些库又运行在操作系统之上；这个特定的操作系统又运行在特定的硬件设备之上。任何出于安全和功能增强目的所做的更改和更新，都必须考虑各种互连关系，一旦某个环节破坏兼容性，我们就陷入了依赖地狱。

当 IT 系统采用垂直扩展方式时，更新系统组件的任务甚至更加复杂。那时有一个底层操作系统，上面运行着许多应用程序。每个应用程序可能都有自己的运行时库需求；操作系统升级可能与某些上层应用程序的依赖项不兼容，从而造成技术债务和运营复杂性。



## 效率与成本控制

系统管理员缓解第一个问题的一种方法是，为每个应用程序创建一个单独的虚拟机，然后进行扩展，从而降低软件包依赖的复杂性。虚拟机时代，每个虚拟机运行一个独立应用程序的做法非常普遍。如今依然如此。

此类解决方案的主要缺点是，它们会浪费大量资源，并增加运行大规模系统的操作复杂性。想象一下，你托管着一个静态网站，在高峰时段会收到数百万甚至上亿次点击。你如何快速地从运行 Web 服务器的 1 个虚拟机扩展到运行相同应用程序的 100 个虚拟机？即使你做到了，现在你还必须应用补丁并维护这 100 个虚拟机的 Web 服务器群。

这会降低效率、增加维护功能，并提高提供该解决方案的总体成本。

为了更详细地说明这个问题，并让我们能够比较使用容器解决相同问题的方法，首先让我们使用虚拟机部署一个简单的静态网站。

## 虚拟机方式

**任务**：假设开发人员开发了一个静态网站，并要求你将其托管在生产环境中。

作为一名经验丰富的系统工程师或管理员，你知道该怎么做。很简单！你说。我创建一个虚拟机，部署一个 Web 服务器，搞定！但这有什么意思呢？不过，我们还是用传统方式和容器方式来部署这个静态网站吧。这样，我们就能了解两种方法之间的异同。因此：

1.  我们将使用虚拟机技术运行一个简单的静态网站。
2.  我们将使用容器技术运行同一个简单的静态网站。

随着学习的深入，我们将逐步构建越来越复杂的容器应用程序。

使用虚拟机搭建一个静态网站。

**前提条件**

*   Ubuntu 22.04 LTS

**注意**

有几种可用的虚拟机技术，例如云、ESXi 主机、VMware Workstation、Parallels、KVM 等。根据所使用的虚拟化软件，安装 Linux 操作系统的说明会有很大差异；因此，我们假定系统工程师/管理员熟悉其工作站设置。

典型流程包括以下步骤：

1.  安装操作系统。
2.  安装 `nginx`（Web 服务器）应用程序。
3.  部署应用程序数据（网页）。

### 1. 安装操作系统。

我安装了一个原版 Ubuntu 22.04 LTS 操作系统，我们将使用它。

这是一个典型的虚拟机，配备 1 或 2 个 vCPU、2GB 内存和约 10GB 的 HDD。用户 `shiva` 是 VM 上的管理员；由于我们稍后将要安装许多软件包，请确保你使用的用户通过 `sudo` 等方式拥有 VM 的管理员权限。已安装的操作系统是 Ubuntu 22.04 LTS，如清单 1-1 所示。

我们通过运行以下命令来确认操作系统：

`lsb_release -s -d`

**注意**

作者选择仅在清单顶部列出纯命令，并在其下方列出执行输出和结果，以便于区分命令和作者展示的输出，如清单 1-1 所示。

```
    lsb_release -s -d
    shiva@wks01:~$ lsb_release -s -d
    Ubuntu 22.04 LTS
    shiva@wks01:~$
    清单 1-1
    版本确认及输出
```

### 2. 安装 `nginx`（Web 服务器）应用程序。

操作系统已就绪，现在我们需要安装 `nginx` 应用程序；同样，根据 nginx 的文档网站 [`https://nginx.org/en/linux_packages.html`](https://nginx.org/en/linux_packages.html)，有多种安装 `nginx` 应用程序的方法——我们可以下载源代码进行编译，也可以利用操作系统可直接使用的软件包。本例中，我们将从软件包仓库安装。

我们首先运行清单 1-2 所示的命令来更新仓库；根据你的地理位置和最近的镜像，输出可能略有不同；只要仓库更新成功，就应该没问题。

```
    sudo apt-get update
    shiva@wks01:~$ sudo apt-get update
    Hit:1 http://us.archive.ubuntu.com/ubuntu jammy InRelease
    Hit:2 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease
    Get:3 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease [99.8 kB]
    Get:4 http://us.archive.ubuntu.com/ubuntu jammy-security InRelease [110 kB]
    Fetched 210 kB in 0s (521 kB/s)
    Reading package lists... Done
    shiva@wks01:~$
    清单 1-2
    软件包仓库更新及输出
```

`nginx` 的包名就是 nginx；因此，我们将使用标准的包管理器命令安装 `nginx`，如清单 1-3 所示。

**注意**

输出部分的 `<SNIP>` 表示已从清单中剪裁掉的部分输出，以保持简洁；它不影响我们正在学习的概念。

```
    sudo apt-get install nginx -y
    shiva@wks01:~$ sudo apt-get install nginx -y
    Reading package lists... Done
    Building dependency tree... Done
    Reading state information... Done
    The following additional packages will be installed:
    fontconfig-config fonts-dejavu-core libdeflate0 libfontconfig1 libgd3 libjbig0
    libjpeg-turbo8 libjpeg8 libnginx-mod-http-geoip2 libnginx-mod-http-image-filter

Setting up libnginx-mod-http-image-filter (1.18.0-6ubuntu14.4) ...
    Setting up nginx-core (1.18.0-6ubuntu14.4) ...
    * Upgrading binary nginx                                            [ OK ]
    Setting up nginx (1.18.0-6ubuntu14.4) ...
    Processing triggers for ufw (0.36.1-4build1) ...
    Processing triggers for man-db (2.10.2-1) ...
    Processing triggers for libc-bin (2.35-0ubuntu3) ...
    Scanning processes...
    Scanning linux images...
    Running kernel seems to be up-to-date.
    No services need to be restarted.
    No containers need to be restarted.
    No user sessions are running outdated binaries.
    No VM guests are running outdated hypervisor (qemu) binaries on this host.
    shiva@wks01:~$
    清单 1-3
    安装 nginx 及简略输出
```

请注意，由于所安装操作系统版本的差异，你的输出消息可能会有所不同。

确认 `nginx` 进程正在运行，如清单 1-4 所示。

```
    ps -ef | grep [n]ginx
    shiva@wks01:~$ ps -ef | grep [n]ginx
    root        2125       1  0 03:23 ?        00:00:00 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
    www-data    2128    2125  0 03:23 ?        00:00:00 nginx: worker process
    shiva@wks01:~$
    清单 1-4
    确认 nginx 正在运行
```

至此，步骤 2（安装 Web 服务器）结束；接下来是步骤 3。

### 3. 部署应用程序数据（网页）。

幸运的是，`nginx` 自带默认的 `index.html`；因此，我们无需为测试软件包而部署任何特殊内容。为了测试，我们可以使用 `curl` 确认 Web 服务器正在返回 Web 内容，如清单 1-5 所示。

```
    curl localhost
    shiva@wks01:~$ curl localhost

欢迎使用 nginx！

欢迎使用 nginx！
    如果您看到此页面，说明 nginx web 服务器已成功安装并
    正常运行。需要进行进一步配置。
    如需在线文档和支持，请参考
    nginx.org。
    商业支持请访问 nginx.com。
    感谢您使用 nginx。

shiva@wks01:~$
    清单 1-5
    使用命令行浏览 nginx 默认网站
```

我们已经使用虚拟机成功部署了静态网站。



### 虚拟机之道——问题总结

从部署应用的耗时角度来看，我们花费了约 **30 分钟**来安装操作系统，又花了约 **5 分钟**来更新包管理器数据并安装实际软件包。

从资源角度来看，我们占用了 2GB 内存和 10GB 硬盘空间。

假设我们要将此方案横向扩展到 10 台虚拟机，那将需要 20GB 内存（10 台虚拟机 × 2GB/台）和 100GB（10 台虚拟机 × 10GB/台）硬盘空间，而这一切只是为了托管一个静态网站，这无疑是一种巨大的资源浪费。

此外，还需承担管理这些虚拟机的系统管理开销，例如打补丁、用户管理、IP 地址管理等。

有没有更好的方法呢？

### 容器登场

欢迎来到美妙的容器世界。

容器解决了虚拟机方案相关的两大主要问题：

1.  **告别依赖地狱**

    容器为我们提供了一种自动化打包应用及其所有依赖项（包括底层操作系统）的方法。打包后的容器可以在容器运行时之上运行，并能快速进行水平扩展或缩减。打补丁？没问题。只需构建一个新的镜像，部署它，剩下的工作交给容器管理系统（`Kubernetes`）即可。发布新应用版本？也没问题。构建新镜像，测试，再通过 `Kubernetes` 部署新镜像。你明白我的意思了。

    将应用及其运行时环境自包含，构建镜像，部署镜像，并使用 `K8S` 管理镜像。

    这里，“容器”是一个通用术语，它抓住了该项技术的精髓：应用及其相关的依赖组件都是自包含的，不会影响另一个容器中应用的内容。这就像现实中的集装箱，一个集装箱里的货物不会影响到另一个集装箱里的货物，并且整个集装箱可以被轻松地吊起、搬运和移动。

    这里，“镜像”一词指的是技术容器的二进制格式或产物。

2.  **效率与控制成本**

    传统的虚拟机包含大量组件以支持通用应用开发，而容器则是为特定目的构建的，它仅包含运行应用进程所需的最少操作系统组件，例如内核和必要的共享库，不多也不少——这意味着容器镜像无论是在磁盘层面还是在内存占用层面都非常紧凑。

    就像虚拟机管理程序能够运行多台虚拟机一样，容器主机（节点）能够根据其 CPU、内存和磁盘容量运行尽可能多的容器镜像。区别在于，容器不会运行完整的虚拟机，而只运行应用所需的最少进程。

**有趣的事实**：Google 每周会启动数十亿个容器。^(¹)

**专家建议**：几乎没有技术控制措施能够阻止你在同一个容器中构建并运行两个应用。请注意，这是一种糟糕的设计，违背了容器的基本准则。不要害怕让每个应用运行在各自的容器中，因为运行一个容器所需的资源非常少；你并不会因此节省任何资源，反而会重新引入最初让我们困扰的依赖管理复杂性！

## 总结

在本章中，我们学习了部署和管理应用时面临的两大主要问题，以及容器如何承诺解决这两个问题，从而使系统工程师在通过容器托管应用时，能够降低复杂性，同时提高效率、可扩展性和可靠性。

在下一章中，我们将通过容器技术部署一个简单的静态应用，亲身感受通过容器部署和管理应用是多么容易。

脚注 1

## 2. 容器 Hello-World

承接上一章虚拟机世界的内容，本章的目标是在我们的工作站上设置容器技术，并运行我们的第一个容器 `hello-world` 以及 `nginx` 网页服务器，使用 `docker` 来学习容器的基础知识。

## Docker 技术

说到容器，很多人首先会想到 `Docker`，这并非没有理由。`Docker` 是一种流行的容器技术，允许用户和开发者构建并运行容器。由于它是一个很好的起点，能让我们更好地理解容器，我们将在使用 `Kubernetes` 之前，先基于 `docker` 技术构建并运行几个容器。

## 为 Docker 设置我们的工作站

先决条件

- 安装了 Ubuntu 22.04 的虚拟机
- 容器运行时（`docker`）
- 容器镜像（`Docker Hub`）

注意，我们说的是“容器运行时”。为什么需要容器运行时呢？容器只是一个保存的镜像，其中包含核心操作系统、任何共享库以及应用二进制文件等。这个容器随后会被容器运行时读取，并作为一个正在运行的进程启动，同时暴露必要的端口，以便从容器外部访问该应用——关于这一点，我们稍后会详细说明。现在，请先继续安装 CRI。

细心的读者会发现并问道：为什么我们还需要虚拟机？我以为我们要用容器了。简短的答案是：是的，我们仍然需要一台宿主机来提供计算资源，即 CPU、内存和磁盘，以供容器运行。然而，这台虚拟机可以被替换为经过精简、仅包含最基本组件的专用宿主机操作系统；我们将在后续章节中了解更多关于计算节点的内容。

首先，让我们将 `docker` 软件包安装到工作站上，如清单 2-1 所示。

```bash
sudo apt install docker.io -y
shiva@wks01:~$ sudo apt install docker.io -y
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
bridge-utils containerd dns-root-data dnsmasq-base git git-man iptables less liberror-perl libip6tc2
libnetfilter-conntrack3 libnfnetlink0 libnftnl11 netcat netcat-openbsd patch pigz runc ubuntu-fan
Suggested packages:
ifupdown aufs-tools cgroupfs-mount | cgroup-lite debootstrap docker-doc rinse   libip6tc2 libnetfilter-conntrack3 libnfnetlink0 libnftnl11 netcat netcat-openbsd patch pigz runc ubuntu-fan
0 upgraded, 20 newly installed, 0 to remove and 55 not upgraded.
Need to get 71.8 MB of archives.
After this operation, 312 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 pigz amd64 2.6-1 [63.6 kB]

Processing triggers for libc-bin (2.35-0ubuntu3) ...
debconf: unable to initialize frontend: Dialog
debconf: (No usable dialog-like program is installed, so the dialog based frontend cannot be used. at /usr/share/perl5/Debconf/FrontEnd/Dialog.pm line 78.)
debconf: falling back to frontend: Readline
Scanning processes...
Scanning linux images...
Running kernel seems to be up-to-date.
No services need to be restarted.
No containers need to be restarted.
No user sessions are running outdated binaries.
No VM guests are running outdated hypervisor (qemu) binaries on this host.
shiva@wks01:~$
```
*清单 2-1 通过 CLI 安装 Docker*

`Docker` 软件包已安装完成；为了确认这一点，请运行如清单 2-2 所示的命令。

```bash
dpkg -l docker.io
shiva@wks01:~$ dpkg -l docker.io
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name           Version           Architecture Description
+++-==============-=================-============-=================================
ii  docker.io      20.10.12-0ubuntu4 amd64        Linux container runtime
shiva@wks01:~$
```
*清单 2-2 确认 docker 软件包正在运行*



### 确认 Docker 服务正在运行

由于已安装 `docker.io` 软件包，我们现在可以启动 `docker` 服务，并通过清单 [2-3] 所示的命令确认其是否正在运行。请注意，在执行 `service docker status` 命令后，可能需要按下 `<q>` 键才能返回到提示符。

**注意：** 输出中的高亮部分显示了我们在输出段中要寻找的关键元素。

```
sudo service docker start
service docker status
shiva@wks01:~$ sudo service docker start
shiva@wks01:~$
shiva@wks01:~$ service docker status
● docker.service - Docker 应用容器引擎
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2023-01-19 03:34:56 UTC; 1min 42s ago
     Docs: https://docs.docker.com
 Main PID: 2637 (dockerd)
   Tasks: 7
   Memory: 29.8M
   CPU: 226ms
   CGroup: /system.slice/docker.service
           └─2637 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
Jan 19 03:34:56 wks01 dockerd[2637]: time="2023-01-19T03:34:56.066391104Z" v
Jan 19 03:34:56 wks01 dockerd[2637]: time="2023-01-19T03:34:56.334554201Z" level=info msg="API listen on /run/d>
NOTE - 如有需要，请按 <q> 键返回命令提示符
shiva@wks01:~$
清单 2-3
验证 Docker 守护进程正在运行
```

请注意 `docker` 处于 active (running) 状态；这很好。我们现在可以设置此用户来使用 `docker`。

### 设置用户以使用 Docker

由于我们通过 `sudo` 以 root 身份安装了 `docker`（且它需要 root 权限），我们需要授予普通用户（本例中为 `shiva`）使用该服务的权限。我们通过将自己添加到 `docker` 组来实现这一点。执行清单 [2-4] 中所示的命令。

**注意：** 除非另有说明，以 `#` 开头的注释并非系统输出的一部分；作者用它来强调某物是否存在，以此作为解释形式。

```
sudo usermod -a -G docker shiva
shiva@wks01:~$ sudo usermod -a -G docker shiva
shiva@wks01:~$ # 没有输出显示，下一个命令确认组的添加
清单 2-4
将普通用户添加到 docker 组
```

为使更改生效，您可以注销并重新登录，或使用清单 [2-5] 中所示的命令将新添加的组添加到当前会话中。

```
newgrp docker
shiva@wks01:~$ newgrp docker
shiva@wks01:~$ # 没有输出
清单 2-5
更改普通用户的有效主组
```

在继续之前，我们需要验证 `docker` 组是否出现在我们的会话中；我们可以通过执行清单 [2-6] 中所示的命令来做到这一点。

```
id
shiva@wks01:~$ id
uid=1000(shiva) gid=112(docker) groups=112(docker),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),110(lxd),1000(shiva)
shiva@wks01:~$
清单 2-6
验证 docker 组已添加到会话中

至此，我们已经满足了安装和运行 CRI 的第一个前提条件。

既然我们已经安装了容器运行时并且服务正在运行，我们需要一个镜像来运行。这种使用容器运行时运行镜像的行为通常被称为容器，而将应用程序打包以在容器内运行的过程通常被称为容器化应用程序。稍后会详细介绍。

容器世界里也有一个简单的 `hello-world` 应用程序；让我们运行它来确认我们的设置工作正常，然后再继续。

### 容器 Hello-World

运行命令启动我们的第一个容器，如清单 [2-7] 所示。该命令的作用是指示 `docker` 查找并运行一个名为 `hello-world` 的容器；不必担心，如果此镜像不存在，`docker` 足够智能，会从其默认容器仓库下载此镜像然后运行它。关于容器仓库的更多内容将在后续章节中介绍。

```
docker run hello-world
shiva@wks01:~$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db29710123e: Pull complete
Digest: sha256:aa0cc8055b82dc2509bed2e19b275c8f463506616377219d9642221ab53cf9fe
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

shiva@wks01:~$
清单 2-7
运行 hello-world 容器
```

请注意，在 `Status:` 行的正下方，输出显示“Hello from Docker!”。这确认了我们的 `docker` 设置工作正常。输出中的描述进一步阐述了后台发生了什么。Docker 服务从 Docker Hub 拉取了镜像并运行了它。容器镜像存储在容器仓库中，并由运行时在需要时“拉取”。稍后会详细介绍容器仓库。

恭喜！您刚刚运行了第一个容器！

现在我们的工作站已设置好，我们可以使用清单 [2-8] 中所示的命令运行 `nginx` 容器了。在此命令中，我们首先停止在第 [1] 章中启动的 Linux 工作站上运行的 `nginx`，然后指示 `docker` 运行 `nginx` 容器，并将本地主机的 80 端口映射到容器的 80 端口。

如果本地未找到容器镜像，`docker` 会自动下载并运行它。

端口 80 的映射是为了让我们能够从本地主机（即我们的 Linux 工作站）通过 80 端口访问容器的 80 端口。

目前，我们仅使用所有默认设置；我们可以更改映射的端口等；稍后会详细介绍。

请打开两个终端窗口，在一个窗口中运行清单 [2-8] 中所示的命令（`sudo` 和 `docker` 命令），在另一个窗口中运行清单 [2-9] 中所示的 `curl` 命令。

```
sudo service nginx stop # 停止我们在第 1 章安装的 nginx
sudo update-rc.d -f nginx disable # 禁用此实例在重启时启动
docker run -p 80:80 nginx
shiva@wks01:~$ sudo service nginx stop
shiva@wks01:~$ # 没有输出
shiva@wks01:~$ sudo update-rc.d -f nginx disable
shiva@wks01:~$ # 没有输出
shiva@wks01:~$ docker run -p 80:80 nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
faef57eae888: Pull complete
103501419a0a: Pull complete
Digest: sha256:08bc36ad52474e528cc1ea3426b5e3f4bad8a130318e3140d6cfe29c8892c7ef
Status: Downloaded newer image for nginx:latest
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
```

```log
/docker-entrypoint.sh: 正在执行 /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: 配置完成；准备启动
2023/07/23 18:29:25 [notice] 1#1: 使用 "epoll" 事件方法
2023/07/23 18:29:25 [notice] 1#1: nginx/1.25.1
2023/07/23 18:29:25 [notice] 1#1: 由 gcc 12.2.0 (Debian 12.2.0-14) 构建
2023/07/23 18:29:25 [notice] 1#1: 操作系统: Linux 5.15.0-76-generic
2023/07/23 18:29:25 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2023/07/23 18:29:25 [notice] 1#1: 启动工作进程
2023/07/23 18:29:25 [notice] 1#1: 启动工作进程 28
清单 2-8
通过 Docker 启动一个标准 nginx 容器，终端 1
```

注意 Docker 是如何启动 nginx 容器的；容器随后启动了 nginx 工作线程；Docker 也应该已映射了 80 端口，以便我们可以访问默认网站。我们可以使用之前打开的终端 2 中的 `curl` 命令来执行此操作，如清单 2-9 所示。

```sh
shiva@wks01:~$ curl localhost

Welcome to nginx!

Welcome to nginx!
If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.
For online documentation and support please refer to
nginx.org.
Commercial support is available at
nginx.com.
Thank you for using nginx.

shiva@wks01:~$
清单 2-9
通过 curl 访问在容器上运行的 nginx
```

请注意这是多么简单；我们仅用一个命令就部署了静态网站，而这项任务在上一章中需要我们完整安装虚拟机才能完成。与完整虚拟机相比，其内存和磁盘占用也非常小。现在，你可以在运行 `docker run` 命令的终端上按下 `CTRL+C`。

## 总结

在本章中，你学习了如何设置工作站以开始使用容器，安装了 Docker，并运行了前两个容器应用程序——hello-world 容器和一个 Web 服务器——使用了标准 nginx 容器镜像，以及如何将容器的端口映射到本地工作站，以便你可以访问容器提供的服务。

在下一章中，我们将基于你目前所学的内容，进一步学习更多使用 Docker 的容器基本命令和概念。

## 动手实践

无论你的工作站使用什么系统，请确保 Docker 已按照我们这里的方式设置并运行，同时运行两个示例容器，并确保我们获得预期结果。接下来的章节将基于我们在此设置的内容展开。

# 3. 使用 Docker 的容器基础

在本章中，我们将从上一章的内容展开，进一步了解容器，学习在哪里查找、下载、运行以及更重要的是如何配置容器，以便我们可以访问容器为我们提供的服务。例如，在上一章中，我们运行了命令 `docker run nginx`。幕后发生了什么？为什么我们必须映射端口 `80:80`？如果我想运行其他应用程序该怎么办？我在哪里可以找到该应用程序的容器镜像？我们将在本章中更详细地探讨这些主题。

让我们开始吧，首先了解在哪里可以找到预构建的容器。

## 查找预构建的容器

就像操作系统提供商为你提供包含各种应用程序包的软件仓库一样，容器也可以从各种仓库获得，例如 Docker Hub。为本练习的目的，我们将使用 Docker Hub，但还有很多其他仓库可用。

访问 [`https://hub.docker.com`](https://hub.docker.com)，你可以在图 3-1 中看到它。

![Docker Hub 网页截图。搜索栏中写有 nginx，下方列出内容。页面包含探索、定价、登录和注册选项，以及一个“今天开始免费使用”的区域，带有输入框和复选框。](img/529282_1_En_3_Fig1_HTML.png)

**图 3-1** Docker Hub 登录页面

> 注意：欢迎你注册一个免费账户（个人使用免费）。

在左上方搜索栏中输入 `nginx`；在“已验证内容”下选择第一个结果“nginx”，这将带你进入图 3-2 所示的对话框。

> 安全提示：与任何公共仓库一样，任何人都可以发布镜像；请谨慎下载和运行来自未知来源的镜像。在 Docker 仓库中，已知的良好镜像带有“DOCKER 官方镜像”徽章。

![Docker Hub 网页截图。搜索栏中写有 nginx，并选中了 nginx 选项卡。它显示了官方构建的 nginx 结果，包含快速参考信息、支持的标签以及概述下的相应 Docker 文件链接。](img/529282_1_En_3_Fig2_HTML.png)

**图 3-2** nginx 容器镜像

注意 `nginx` 名称字段旁边的徽章；这是 Docker 官方镜像，因此比非官方镜像更安全。选择“Tags”选项卡，如图 3-3 所示。

![nginx 窗口截图。它显示了官方构建的 nginx，并选中了标签选项卡。它包含标签 stable alpine 3.17-slime 和 stable alpine 3.17-perl，以及摘要、操作系统/架构、漏洞和压缩大小信息。](img/529282_1_En_3_Fig3_HTML.jpg)

**图 3-3** 显示所有可用的标签

你将看到此镜像可用的所有不同风格，例如，你可以在中间列看到各种操作系统/架构。要拉取特定镜像，命令快捷方式显示在容器镜像旁边；你可以将该快捷方式复制到剪贴板，并在我们准备下载时粘贴到终端中。现在，我们还不必下载此镜像——我们只是在识别 [`hub.docker.com`](http://hub.docker.com) 上可用的各种 `nginx` 容器镜像。

注意容器镜像的命名约定；`stable-<something>`，这在容器世界中很典型，它指示镜像是实验性、测试版分支、稳定版等，而 `alpine` 表示容器是基于 Alpine Linux 作为基础操作系统构建的。

> 专家提示：[`www.alpinelinux.org/`](http://www.alpinelinux.org/) 是一个为构建容器镜像而优化的基础操作系统，稍后将详细介绍。

现在，让我们看另一个内建了 `nginx` 应用程序的容器镜像。这次它来自 Ubuntu 软件供应商。再次搜索，在页面左上角的搜索栏中输入 `ubuntu/nginx`，并在“已验证内容”下选择结果，如图 3-4 所示。

![Docker Hub 截图。搜索栏中写有 ubuntu/nginx，下方列出内容。它还有官方构建的 nginx 页面，并选中了标签选项卡。](img/529282_1_En_3_Fig4_HTML.jpg)

**图 3-4** `ubuntu/nginx` 镜像的搜索结果

选择搜索栏中显示的 `ubuntu/nginx`；我们进入官方的 `ubuntu/nginx` 镜像页面，如图 3-5 所示。

![Docker Hub 上官方 ubuntu/nginx 镜像页面的截图。标签选项卡被选中，显示可用标签列表及相应的操作系统/架构、摘要和压缩大小信息。](img/529282_1_En_3_Fig5_HTML.jpg)
```


```markdown
Docker Hub 的截图显示，搜索栏中键入了 `ubuntu/nginx`。结果页面展示了 `nginx/ubuntu`、`nginx` 的概览，以及“标签”和“架构”。

图 3-5

官方 `ubuntu/nginx` 着陆页

这是由 Ubuntu 构建并发布的另一个容器镜像。由于这个 Nginx 容器是基于我们熟悉的 Ubuntu 操作系统构建的，我们将使用此镜像。

与你之前所做的类似，选择“标签”（Tags）选项卡，如图 3-6 所示，查看可供我们使用的容器版本。

![](img/529282_1_En_3_Fig6_HTML.jpg)

Ubuntu/nginx 窗口的截图。已选中“标签”选项卡，其中包含标签 `latest`，并显示了摘要、操作系统/架构、扫描结果以及压缩后的大小信息。

图 3-6

显示 `ubuntu/nginx` 所有可用标签的图片

注意中间列，“操作系统/架构”（OS/ARCH）；我们看到了所需的架构，即 `linux/amd64`。回顾第 1 章，我们的进程架构是 `x86_64`。这是我们将会使用的架构。

## 运行我们找到的镜像

拉取并使用此镜像所需的命令 `docker pull ubuntu/nginx:latest`，显示在图 3-6 所示屏幕的右侧。你可以使用复制图标直接从网站复制此命令，然后粘贴到终端，也可以自行输入该命令。

在终端窗口中输入清单 3-1 所示的命令；它告诉 Docker 从镜像仓库将 `ubuntu/nginx:latest` 镜像下载到你的本地工作站，以便你可以从工作站启动此容器镜像。

```
docker pull ubuntu/nginx:latest
shiva@wks01:~$ docker pull ubuntu/nginx:latest
latest: Pulling from ubuntu/nginx
e2e81a815547: Pull complete
7c0b7a3612f4: Pull complete
f7324d013584: Pull complete
3894566cf529: Pull complete
Digest: sha256:a27d1870851c03123e1b7f5f321a36578c711adc33508b365733c0182331339c
Status: Downloaded newer image for ubuntu/nginx:latest
docker.io/ubuntu/nginx:latest
shiva@wks01:~~
```

清单 3-1
下载基于 Ubuntu 的 Nginx 容器

输出表明 Docker 找到了该镜像并分块拉取；当所有块都显示“Pull complete”时，Docker 会计算摘要以确认镜像在下载过程中未被损坏，然后向我们确认状态并无错误退出。

到目前为止，我们所做的只是将容器镜像下载到我们的工作站。我们可以通过运行清单 3-2 所示的代码来验证镜像是否存在于本地工作站，该代码为我们提供了存储在此工作站上的容器镜像的相关信息。

```
docker image ls
shiva@wks01:~$ docker image ls
REPOSITORY     TAG       IMAGE ID       CREATED        SIZE
ubuntu/nginx   latest    047208ad86d4   6 days ago     142MB
nginx          latest    eea7b3dcba7e   7 days ago     187MB
hello-world    latest    9c7a54a9a43c   3 months ago   13.3kB
shiva@wks01:~$
```

清单 3-2
列出存储在本地虚拟机中的容器镜像

**注意**

这两个 Nginx 镜像是不同的；纯 `nginx` 镜像由 Nginx 供应商构建和维护，而 `ubuntu/nginx` 镜像则由 Ubuntu 构建和维护。在上一章中，我们使用了来自 nginx.com 的 Nginx 镜像，而在本章中，我们使用的是 `ubuntu/nginx` 镜像。两者之间没有偏好；作为系统工程师，你可以选择使用哪个镜像；我们选择继续使用 `ubuntu/nginx`。如早期的安全说明所述，必须注意镜像的来源；这里，nginx.com 和 Ubuntu 都是成熟的软件供应商。

请注意 `REPOSITORY`（仓库）列——它表示容器镜像的名称；`TAG`（标签）列表示版本，可以是一个数字或 `latest`（最新）；`IMAGE ID`（镜像 ID）是唯一标识符（哈希值）；`CREATED`（创建时间）表示容器最初创建的时间（而非在我们的工作站上本地创建的时间）；`SIZE`（大小）表示容器镜像的大小。

请注意，整个基于 Ubuntu 操作系统的 Nginx 容器只有 140MB。与我们在第 2 章中创建的虚拟机（大小为几 GB）相比——可见容器是多么紧凑！

敏锐的读者可能已经注意到，我们目前还不能运行这个容器，不像我们之前运行的 `hello-world` 容器，因为 `hello-world` 不提供任何运行中的服务或端口。这里，正如典型的 Web 服务器一样，我们需要暴露一个端口供 Web 服务器运行。如图 3-7 所示，“概览”页面上的“用法”部分提供了关于如何将端口号传递给容器的信息。

![](img/529282_1_En_3_Fig7_HTML.jpg)

Ubuntu/nginx Docker 镜像窗口截图，包含用法信息。其中包含一行命令行、一个参数表以及测试或调试命令。参数表包含“参数”和“描述”两列，共有 5 行命令及其描述。

图 3-7

关于如何在容器上暴露端口的用法说明
```


### 公开 Pod 需提供的端口（服务）

用于公开端口的命令与我们运行 `hello-world` 的方式类似：

- `-d`：在后台运行容器。
- `--name`：我们想给容器起的名称；可任意指定，你可以将其命名为 `nginx01` 以标识我们将要启动的第一个 `nginx` 实例。
- `-e`：要传递给容器的环境变量；此处传递的是 `TZ=UTC`。你可以跳过此项，保持原样，或根据本地时区自定义设置。
- `-p`：要公开的端口，格式为 `<本地主机端口>:<映射到此容器端口>`。

```
docker run
```

紧接着是我们想要启动的容器镜像名称。

因此，最终命令如下所示：

```
docker run -d --name nginx01 -e TZ=EDT -p 8080:80 ubuntu/nginx:latest
```

在运行此命令之前，我们先检查并确保本地机器上的 8080 端口是空闲的；清单 3-3 中的命令列出了 Linux 机器上所有正在监听的端口。如果在这里找到 8080，说明有其他进程正在使用该端口；如果没有看到 8080，则表示我们可以使用该端口。由于我们在清单 3-3 的输出中没有看到 8080，因此我们可以自由地将其用于容器。

```
ss -ntl
shiva@wks01:~$ ss -ntl
State    Recv-Q   Send-Q       Local Address:Port        Peer Address:Port   Process
LISTEN   0        4096         127.0.0.53%lo:53               0.0.0.0:*
LISTEN   0        128                0.0.0.0:22               0.0.0.0:*
LISTEN   0        4096             127.0.0.1:46433            0.0.0.0:*
LISTEN   0        511                0.0.0.0:80               0.0.0.0:*
LISTEN   0        128                   [::]:22                  [::]:*
LISTEN   0        511                   [::]:80                  [::]:*
shiva@wks01:~$
清单 3-3
使用 ss 命令确认 8080 端口未被占用
```

`lsof` 是另一种查看是否有进程在使用 8080 端口的常用方法；按清单 3-4 所示运行它。命令没有输出，表明没有其他进程在使用 8080 端口，因此我们可以使用此端口。

```
lsof -i:8080
shiva@wks01:~$ lsof -i:8080
shiva@wks01:~$
清单 3-4
通过 lsof 命令确认 8080 端口未被占用
```

最后，当我们启动容器时，将连接到 8080 端口，我们的 nginx 将在此端口上运行；在进行任何更改之前，我们先通过 `curl` 命令连接到 8080 端口，记录启动前的状态，如清单 3-5 所示。预期输出是一个错误，因为此时 8080 端口上不应运行任何内容。

```
curl localhost:8080
shiva@wks01:~$ curl localhost:8080
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Connection refused
shiva@wks01:~$
清单 3-5
在启动服务之前确认 8080 端口上没有任何可访问的内容，因为我们希望在启动容器后在此端口上看到网站
```

我们已经确认 8080 端口上没有运行任何内容，因此可以自由使用；同时确认 `curl` 目前还无法连接到 8080 端口。

现在我们准备启动容器并公开端口；运行我们刚刚学到的命令，包括所有命令行选项：为容器命名、传递要公开的端口、要运行的镜像，以及任何可选参数（如时区），如清单 3-6 所示。

```
docker run -d --name nginx01 -e TZ=EDT -p 8080:80 ubuntu/nginx:latest
shiva@wks01:~$ docker run -d --name nginx01 -e TZ=EDT -p 8080:80 ubuntu/nginx:latest
b51b6f4a593438c69b0c4ee234dd2b321f09adb2f026b1f564139ee6dfd1c664
shiva@wks01:~$
清单 3-6
启动 ubuntu/nginx 容器
```

清单 3-6 中的命令执行后显示了一个哈希值（即 `CONTAINER ID`），并且没有其他错误，表明命令已成功完成。现在我们可以使用 `docker ps` 命令确认容器是否按预期运行，如清单 3-7 所示，该命令显示所有正在运行容器的信息。

```
docker ps
shiva@wks01:~$ docker ps
CONTAINER ID   IMAGE                 COMMAND                    CREATED             STATUS          PORTS                                   NAMES
b51b6f4a5934   ubuntu/nginx:latest   "/docker-entrypoint...."   26 seconds ago   Up 25 seconds   0.0.0.0:8080->80/tcp, :::8080->80/tcp   nginx01
shiva@wks01:~$
清单 3-7
确认容器正在运行

在这里，我们可以看到启动的容器已运行 25 秒，并且已将本地主机的 8080 端口映射到容器的 80 端口（Web 服务器在此运行）。我们还可以通过比较启动容器时显示的哈希值与 `docker ps` 输出中的 `CONTAINER ID` 列来确认这是否是我们启动的容器，尽管由于显示空间限制，`CONTAINER ID` 列有所截断——但显示的字符是匹配的。


好的，作为一名高级文档工程师和翻译员，我将根据您提供的注意事项和示例，将以下英文文本翻译成符合规范的中文。


### 测试容器

如果容器成功启动，并且端口 `8080` 到 `80` 的映射成功，那么我们应该能看到工作站的端口 `8080` 正在监听，我们可以通过清单 3-8 所示的方法进行验证。

我们执行之前用于列出所有 LISTENing 端口的相同命令，如清单 3-8 所示。

```
ss -ntl | grep [8]080
shiva@wks01:~$ ss -ntl | grep [8]080
LISTEN 0      4096         0.0.0.0:8080       0.0.0.0:*
LISTEN 0      4096            [::]:8080          [::]:*
shiva@wks01:~$
Listing 3-8
确认端口 8080 正在监听
```

请注意，这次我们确实看到端口 `8080` 上有服务在监听，这正是我们要求 `docker` 做的事情——将本地主机的 `8080` 端口映射到容器的 `80` 端口；这在 `docker ps` 命令的输出中有显示：

```
0.0.0.0:8080->80/tcp
```

我们已经确认容器进程正在监听 `8080` 端口；现在，我们可以通过 CURL 连接到 `8080` 端口来进行一个端到端测试。如果 Web 服务器在容器中运行，我们应该能看到网站的默认首页，这可以通过我们熟悉的 `curl` 命令来实现，如清单 3-9 所示。

```
curl localhost:8080
shiva@wks01:~$ curl localhost:8080

Welcome to nginx!

html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }

Welcome to nginx!
If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.
For online documentation and support please refer to
nginx.org.
Commercial support is available at
nginx.com.
Thank you for using nginx.

shiva@wks01:~$
Listing 3-9
通过 curl 访问 nginx 容器 Web 服务器
```

Curl 连接到了 `8080` 端口，`docker` 将该请求重定向到正在运行的 `nginx` 容器的 `80` 端口，然后该容器提供了网页，并返回给了 `curl`，这就是我们在清单 3-9 中看到的输出！

想再启动一个 Web 服务器实例吗？很简单。让我们将容器实例命名为 `nginx02`，将 `8081` 映射到 `80`，然后启动——下面的命令可以完成此操作；我们只需更改名称和端口号以保持唯一性；因此，命令变为：

```
docker run -d --name nginx02 -e TZ=EDT -p 8081:80 ubuntu/nginx:latest
```

我们可以如清单 3-10 所示在我们的系统上运行它；请注意，只需一条命令就能轻松启动 `nginx` Web 服务器的另一个实例。

```
docker run -d --name nginx02 -e TZ=EDT -p 8081:80 ubuntu/nginx:latest
shiva@wks01:~$ docker run -d --name nginx02 -e TZ=EDT -p 8081:80 ubuntu/nginx:latest
5e25f3c059ece70e68360432d1ca481de36927c2ff95e853d689745d20b683eb
shiva@wks01:~$
Listing 3-10
启动 ubuntu/nginx 容器的第二个实例
```

命令已成功完成；现在让我们通过 `docker ps` 确认第二个容器正在运行，如清单 3-11 所示。

```
docker ps
shiva@wks01:~$ docker ps
CONTAINER ID   IMAGE                 COMMAND                    CREATED             STATUS          PORTS                                   NAMES
5e25f3c059ec   ubuntu/nginx:latest   "/docker-entrypoint...."   18 seconds ago   Up 17 seconds   0.0.0.0:8081->80/tcp, :::8081->80/tcp   nginx02
b51b6f4a5934   ubuntu/nginx:latest   "/docker-entrypoint...."   5 minutes ago   Up 5 minutes    0.0.0.0:8080->80/tcp, :::8080->80/tcp   nginx01
shiva@wks01:~$
Listing 3-11
确认两个 ubuntu/nginx 容器都在运行

我们现在看到两个实例正在运行；两者都处于 UP 状态，并且 `docker` 正在暴露我们要求它映射的端口。

我们用清单 3-12 所示的命令来确认 `8080` 和 `8081` 两个端口都在本地主机上监听。

```
ss -ntl4 | grep [8]08
shiva@wks01:~$ ss -ntl4 | grep [8]08
LISTEN 0      4096         0.0.0.0:8080       0.0.0.0:*
LISTEN 0      4096         0.0.0.0:8081       0.0.0.0:*
shiva@wks01:~$
Listing 3-12
确认两个服务端口都在监听
```

我们注意到 `8080` 和 `8081` 都在监听。

现在我们可以使用 CURL 连接到 `8080` 和 `8081`，以确认 Web 服务器在两个端口上都在运行，如清单 3-13 所示；这是一个简单的确认，表明两个容器都在运行，并通过 `nginx` 按预期提供内容。

```
curl localhost:8080
curl localhost:8081
shiva@wks01:~$ curl localhost:8080

Welcome to nginx!

html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
[SNIP]
nginx.com.
Thank you for using nginx.

shiva@wks01:~$ curl localhost:8081

Welcome to nginx!

html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
[SNIP]
nginx.com.
Thank you for using nginx.

shiva@wks01:~$
Listing 3-13
确认可以通过 curl 在两个服务端口上访问网站
```

两个 Web 服务器都在运行；无需重新安装操作系统或任何其他操作，只需运行容器即可。敏锐的读者可能会想，我也可以在操作系统中做到这一点，将 `nginx` 作为独立进程在不同的端口下启动并进行扩展。虽然这是可能的，但随着我们进一步学习后面的章节，我们将了解更多关于容器优势的内容。例如，如果一个容器崩溃，它不会影响其他容器；如果你想修补底层操作系统并需要重启，如果你在一个单独的虚拟机中运行所有 `nginx` 进程，你将不得不一次性重启所有 Web 服务器。然而，在容器中，你可以逐个滚动重启容器；因此，停机时间很短，仅举几例。

## 总结

在本章中，我们学习了如何从 [`hub.docker.com`](http://hub.docker.com) 找到我们想要运行的预构建容器，如何识别正确的架构，以及如何为镜像制定运行时参数并在 `docker` 下运行它们。

我们还实现了在以容器化方式在 `docker` 下启动静态网站的目标。

在下一章中，我将向你展示如何构建自己的容器镜像并运行它。

## 动手实践

另一个流行的 Web 服务器是 Apache HTTPD——与 `nginx` 非常相似。其镜像名称为 `ubuntu/apache2`。尝试在你的 `docker` 环境中运行它。

