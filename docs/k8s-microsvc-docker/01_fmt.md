# 一、使用 Docker 安装 Kubernetes

Kubernetes 是管理 Docker 容器集群的软件。Kubernetes 流程编排包括调度、分配工作负载和扩展。Kubernetes 通过引入 Pods 进一步发展了 Docker 提供的软件封装。Pod 是一个或多个 Docker 容器的集合，这些容器具有单个接口特性，例如在 Pod 级别而不是在容器级别提供网络和文件系统。Kubernetes 还引入了“标签”,服务和复制控制器(复制控制器用于扩展集群)使用这些标签来识别或选择它们管理的容器或单元。Kubernetes 是轻量级的、可移植的(适合云架构)和模块化的。

Kubernetes 几乎可以在任何平台上运行。本地机器解决方案包括基于本地 Docker 的、无虚拟机的本地集群。托管解决方案包括谷歌容器引擎。Kubernetes 支持的其他一些平台有 Fedora (Ansible 和 Manual)、Amazon Web Services、Mesos、vSphere 和 CoreOS。Kubernetes 是 Docker 容器的编排软件；推荐的安装解决方案是使用 Docker 引擎。本章我们将在 Docker 上安装 Kubernetes，Docker 运行在 Ubuntu 上。我们将使用托管 Ubuntu 的 Amazon EC2 实例作为操作系统。本章将讨论 Kubernetes 的单节点安装。Kubernetes 的多节点安装将在第十四章中讨论。本章包括以下几节。

*   设置环境

*   安装 Docker

*   正在安装 kubernetes

*   正在启动 etcd

*   启动 kubernetes master

*   正在启动服务代理

*   列出非库坞站容器

*   安装 kubectl

*   列表服务

*   列出节点

*   测试 Kubernetes 安装

## 设置环境

本章需要以下软件。

*   Docker 引擎(最新版本)

*   Kubernetes(1.01 版)

Linux 需要支持 64 位软件。我们使用了从 AMI Ubuntu Server 14.04 LTS (HVM)创建的 Amazon EC2 实例，SSD 卷类型- `ami-d05e75b8`。一个基于 Ubuntu AMI 的 Amazon EC2 实例如图 1-1 所示。

![A418863_1_En_1_Fig1_HTML.gif](img/A418863_1_En_1_Fig1_HTML.gif)

图 1-1。

Amazon EC2 Instance Based on Ubuntu AMI

如果满足 64 位架构的要求，可以使用不同的 Ubuntu 版本。最低内核版本要求是 3.10。内核版本可以用下面的命令来验证。

```
uname –r
```

对于不同的用户，公共 IP 将是不同的。多个 Amazon EC2 实例，因此书中使用了多个公共 IP 地址，因为每次启动 Amazon EC2 实例时都会分配不同的公共 IP。Amazon EC2 实例的私有 IP 地址在重启时是相同的。SSH 到 Amazon EC2 上的 Ubuntu 实例(在下面的命令中，公共 IP 是 52.91.80.173)。

```
ssh -i "docker.pem" ubuntu@52.91.80.173
```

Amazon EC2 实例被登录，如图 1-2 所示。命令提示符变成“`ubuntu@ip-172-30-1-190` ”,而不是 `root@localhost`。Ip `172.30.1.190` 是 Amazon EC2 实例的私有 Ip，对于不同的用户也是不同的。

![A418863_1_En_1_Fig2_HTML.gif](img/A418863_1_En_1_Fig2_HTML.gif)

图 1-2。

Loging into an Amazon EC2 instance

在下一节中，我们将在 Amazon EC2 实例上的 Ubuntu 上安装 Docker。

## 安装 Docker

Ubuntu 使用 `apt` 进行包管理；`apt` 将存储库列表存储在 `/etc/apt/sources.list` 列表中。Docker 的 `apt` 存储库保存在 `/etc/apt/sources.list.d/docker.list` 文件中。首先，使用下面的命令为 Docker 存储库添加新的存储库密钥(`gpg` 密钥)。

```
sudo apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
```

添加新的 `gpg` 密钥，如图 1-3 所示。

![A418863_1_En_1_Fig3_HTML.gif](img/A418863_1_En_1_Fig3_HTML.gif)

图 1-3。

Adding a new gpg key

接下来，根据 Ubuntu 发行版更新 `/etc/apt/sources.list.d/docker.list` 文件中 Docker 存储库的 `apt` 源代码，可以使用以下命令找到它。

```
lsb_release –a
```

对于 Ubuntu Trusty，在 `/etc/apt/sources.list.d/docker.list` 文件中添加以下行；`docker.list` 文件可以用 `sudo vi /etc/apt/sources.list.d/docker.list` 打开。

```
deb https://apt.dockerproject.org/repo ubuntu-trusty main
```

如果 `/etc/apt/sources.list.d/docker.list` 文件不存在，则创建该文件。更新后的文件如图 1-4 所示。如果在 `vi` 编辑器中打开文件，用 `:wq` 命令保存文件。

![A418863_1_En_1_Fig4_HTML.gif](img/A418863_1_En_1_Fig4_HTML.gif)

图 1-4。

Creating the docker.list file

如表 1-1 所列，对于不同的 Ubuntu 发行版，要添加的条目会有所不同。

表 1-1。

The docker.list file Entry Based on Ubuntu Distribution

| Ubuntu 发行版 | 进入 |
| --- | --- |
| Ubuntu Precise 12.04 (LTS) | `deb https://apt.dockerproject.org/repo ubuntu-precise main` |
| Ubuntu trust 14.04(lt) | `deb https://apt.dockerproject.org/repo ubuntu-trusty main` |
| Ubuntu 生动 15.04 | `deb https://apt.dockerproject.org/repo ubuntu-vivid main` |

在更新 `/etc/apt/sources.list.d/docker.list` 文件以更新 `apt` 包索引后，运行以下命令。

```
sudo apt-get update
```

`Apt` 包索引得到更新，如图 1-5 所示。

![A418863_1_En_1_Fig5_HTML.gif](img/A418863_1_En_1_Fig5_HTML.gif)

图 1-5。

Updating Ubuntu Package List

使用以下命令清除旧的存储库(如果存在)。

```
sudo apt-get purge lxc-docker*
```

图 1-6 中的输出表明旧包 `lxc-docker` 和 `lxc-docker-virtual-package` 没有安装，因此没有删除。

![A418863_1_En_1_Fig6_HTML.gif](img/A418863_1_En_1_Fig6_HTML.gif)

图 1-6。

Purging the Old Repository

运行以下命令来验证 `apt` 是否正在从 Docker 的更新存储库中进行提取。

```
sudo apt-cache policy docker-engine
```

图 1-7 中的输出表明正在使用 `/etc/apt/sources.list.d/docker.list` 中指定的新存储库 `ubuntu-trusty`。

![A418863_1_En_1_Fig7_HTML.gif](img/A418863_1_En_1_Fig7_HTML.gif)

图 1-7。

# Using the Updated Repository verification

接下来，安装 Ubuntu 的必备组件，但是首先用下面的命令更新包管理器。

```
sudo apt-get update
```

包管理器得到更新，如图 1-8 所示。

![A418863_1_En_1_Fig8_HTML.gif](img/A418863_1_En_1_Fig8_HTML.gif)

图 1-8。Updating the Package Manager

使用以下命令安装必备的 `linux-image-extra` 包。

```
sudo apt-get install linux-image-generic-lts-trusty
```

运行上述命令时，如果出现以下消息提示，请选择 `Y`。执行此操作后，将使用 281 MB 的额外磁盘空间。您想继续吗？【是/否】

信息提示如图 1-9 所示。

![A418863_1_En_1_Fig9_HTML.gif](img/A418863_1_En_1_Fig9_HTML.gif)

图 1-9。Message Prompt to Continue

随后，在该命令完成之前，软件包配置对话框可能会提示以下消息:

> The new version of `/boot/grub/menu.lst` is available, but the currently installed version has been modified locally. What do you want to do with `menu.lst`?

选择默认选项“保持当前安装的本地版本”,点击回车，如图 1-10 所示。

![A418863_1_En_1_Fig10_HTML.gif](img/A418863_1_En_1_Fig10_HTML.gif)

图 1-10。Selecting the Default Package Configuration

使用以下命令重新启动系统。

```
sudo reboot
```

当 `sudo reboot` 命令运行时，AmazonEC2 实例退出。使用与之前相同的 `ssh` 命令重新连接 Amazon EC2 Ubuntu 实例。

```
ssh -i "docker.pem" ubuntu@52.91.80.173
```

主机系统重新引导后，使用以下命令再次更新软件包管理器。

```
sudo apt-get update
```

包管理器得到更新，如图 1-11 所示。

![A418863_1_En_1_Fig11_HTML.gif](img/A418863_1_En_1_Fig11_HTML.gif)

图 1-11。Updating Package Manager List after Reboot

用下面的命令安装 Docker。

```
sudo apt-get install docker-engine
```

如果显示，在以下提示中选择 `Y`，如图 1-12 所示。

> After this operation, 60.3 MB of extra disk space will be used. Do you want to continue? [Yes/No]

![A418863_1_En_1_Fig12_HTML.gif](img/A418863_1_En_1_Fig12_HTML.gif)

图 1-12。Message Prompt about the additional disk space being added

对接引擎的安装如图 1-13 所示。

![A418863_1_En_1_Fig13_HTML.gif](img/A418863_1_En_1_Fig13_HTML.gif)

图 1-13。Installing the Docker Engine

使用以下命令启动 Docker 服务。

```
sudo service docker start
```

要验证 Docker 服务的状态，请运行以下命令。

```
sudo service docker status
```

前述命令的输出如图 1-14 所示。`docker` 引擎被指示为作为进程 2697 运行。

![A418863_1_En_1_Fig14_HTML.gif](img/A418863_1_En_1_Fig14_HTML.gif)

图 1-14。Starting Docker and verifying its Status

安装了 Docker 之后，接下来我们将安装 Kubernetes。

## 正在安装 kubernetes

Kubernetes 是一个开源的容器集群管理器。Kubernetes 的主要成分如下:

`etcd`   `Kubernetes master`   `Service proxy`   `kubelet`  

`etcd` 是一个简单、安全、快速和可靠的分布式键值存储。

`Kubernetes master` 公开了 Kubernetes API，使用它在节点上运行容器来处理任务。

`kubelet` 是一个运行在每个节点上的代理，用于监控节点上运行的容器，如果需要保持复制级别，可以重新启动它们。

服务代理在每个节点上运行，为客户机提供 Kubernetes 服务接口。服务是对服务所代表的单元的逻辑集合的抽象，服务选择器用于选择服务所代表的单元。服务代理将客户端流量路由到匹配的 pod。标签用于将服务与 pod 相匹配。

可以选择创建一个目录(`/kubernetes`)来安装 kubernetes，并将其权限设置为 global (777)。

```
sudo mkdir /kubernetes
sudo chmod -R 777 /kubernetes
```

前述命令的输出如图 1-15 所示。

![A418863_1_En_1_Fig15_HTML.gif](img/A418863_1_En_1_Fig15_HTML.gif)

图 1-15。Creating a Directory to install Kubernetes

将目录切换到`/kubernetes`目录并启动 Docker 引擎。

```
cd /kubernetes
sudo service docker start
```

如果 Docker 引擎没有运行，它就会启动。图 1-16 显示 Docker 引擎已经运行。

![A418863_1_En_1_Fig16_HTML.gif](img/A418863_1_En_1_Fig16_HTML.gif)

图 1-16。Starting Docker if not already running

作为先决条件，我们需要设置一些 Linux 内核参数，如果还没有设置的话。添加对内存和交换记帐的支持。应该在内核中打开以下配置。

```
CONFIG_RESOURCE_COUNTERS=y
CONFIG_MEMCG=y
CONFIG_MEMCG_SWAP=y
CONFIG_MEMCG_SWAP_ENABLED=y
CONFIG_MEMCG_KMEM=y
```

当 Ubuntu 系统引导并且内核配置文件在`/boot`目录中时，内核配置被启用。将目录(`cd`)更改为`/boot`目录，并列出文件/目录。

```
cd /boot
ls –l
```

`/boot`目录中的文件被列出，如图 1-17 所示。内核配置在 `config-3.13.0-48-generic` 文件中进行配置。对于不同的用户，内核版本可能不同；例如，内核配置文件可以是`/boot/config-3.13.0-66-generic`。

![A418863_1_En_1_Fig17_HTML.gif](img/A418863_1_En_1_Fig17_HTML.gif)

图 1-17。Listing the Files in the /boot Directory

在 `vi` 编辑器中打开 `config-3.13.0-48-generic` 文件。

```
sudo vi /boot/config-3.13.0-48-generic
```

内核配置参数被列出，如图 1-18 所示。

![A418863_1_En_1_Fig18_HTML.gif](img/A418863_1_En_1_Fig18_HTML.gif)

图 1-18。Kernel Configuration Parameter

前面列出的大多数配置已经打开，如图 1-19 所示。未设置 `CONFIG_MEMCG_SWAP_ENABLED` 配置。

![A418863_1_En_1_Fig19_HTML.gif](img/A418863_1_En_1_Fig19_HTML.gif)

图 1-19。Most of the Required Kernel Parameters are already Set

设置 `CONFIG_MEMCG_SWAP_ENABLED = y`，保存内核配置文件，如图 1-20 所示。

![A418863_1_En_1_Fig20_HTML.gif](img/A418863_1_En_1_Fig20_HTML.gif)

图 1-20。

# Setting the CONFIG_MEMCG_SWAP_ENABLED Kernel Parameter

接下来，我们需要为内核添加对内存和交换记账的支持。提供给内核的命令行参数可以用下面的命令列出。

```
cat /proc/cmdline
```

如图 1-21 所示，内存和交换记账未打开。

![A418863_1_En_1_Fig21_HTML.gif](img/A418863_1_En_1_Fig21_HTML.gif)

图 1-21。

## Listing the Command-Line Parameters

Grub 2 是 Ubuntu 的默认引导加载程序。要打开内存和交换记帐，请在 `vi` 编辑器中打开`/etc/default/grub`文件。`GRUB_CMDLINE_LINUX`设置为空字符串，如图 1-22 所示。

![A418863_1_En_1_Fig22_HTML.gif](img/A418863_1_En_1_Fig22_HTML.gif)

图 1-22。

## The /etc/default/grub file

如下设置`GRUB_CMDLINE_LINUX`，这将在启动时启用内核中的内存和交换记帐。

```
GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"
```

修改后的`/etc/default/grub`文件如图 1-23 所示。用`:wq`命令保存文件。

![A418863_1_En_1_Fig23_HTML.gif](img/A418863_1_En_1_Fig23_HTML.gif)

图 1-23。

## Modified /etc/default/grub file

使用以下命令更新`grub.cfg`文件。

```
sudo update-grub
```

grub 配置文件的生成如图 1-24 所示。

![A418863_1_En_1_Fig24_HTML.gif](img/A418863_1_En_1_Fig24_HTML.gif)

图 1-24。

## Generating an Updated Grub Configuration file

重启系统。

```
sudo reboot
```

到 Ubuntu Amazon EC2 实例的连接被关闭，如图 1-25 所示。

![A418863_1_En_1_Fig25_HTML.gif](img/A418863_1_En_1_Fig25_HTML.gif)

图 1-25。

## Rebooting Ubuntu Instance

SSH 重新登录到 Ubuntu 实例。重新运行命令以列出命令行内核参数。

```
cat /proc/cmdline
```

`cgroup_enable=memory swapaccount=1`设置的输出如图 1-26 所示。

![A418863_1_En_1_Fig26_HTML.gif](img/A418863_1_En_1_Fig26_HTML.gif)

图 1-26。

## Updated Settings

设置好必备的内核参数后，接下来我们将启动 Kubernetes 组件 `etcd`、`master` 和服务代理。

## 正在启动 etcd

使用以下`docker run`命令运行`etcd`。

```
sudo docker run --net=host -d gcr.io/google_containers/etcd:2.0.12 /usr/local/bin/etcd --addr=127.0.0.1:4001 --bind-addr=0.0.0.0:4001 --data-dir=/var/etcd/data
```

`docker run`命令参数如下(表 1-2 )。

表 1-2。

## The docker run Command Parameters to start etcd

| 参数 | 描述 |
| --- | --- |
| `--net=host` | 利用容器内部的主机容器网络将 Docker 容器连接到网络 |
| `-d` | 在后台启动容器 |
| `gcr.io/google_containers/etcd:2.0.12` | 容器映像 |
| `/usr/local/bin/etcd --addr=127.0.0.1:4001 --bind-addr=0.0.0.0:4001 --data-dir=/var/etcd/data` | 要运行的命令 |

前面命令的输出如图 1-27 所示。

![A418863_1_En_1_Fig27_HTML.gif](img/A418863_1_En_1_Fig27_HTML.gif)

图 1-27。

## Starting etcd

每次启动 Kubernetes 集群管理器时，都需要运行`docker run`命令来启动`etcd`。后续启动`etcd`不需要下载如图 1-28 所示的容器镜像。

![A418863_1_En_1_Fig28_HTML.gif](img/A418863_1_En_1_Fig28_HTML.gif)

图 1-28。

## Subsequent Start of etcd does not need to download the container Image again

## 启动 kubernetes master

Kubernetes 主机使用`kubelet`启动，`kubelet`还启动其他主机组件`apiserver`、调度器、控制器和暂停，这些组件在表 1-3 中讨论。

表 1-3。

## The docker run Command Parameters to start etcd

| 主组件 | 描述 |
| --- | --- |
| `apiserver` | `apiserver`接受 API 请求，处理它们，如果需要的话，将结果存储在`etcd`中，并返回结果。 |
| 调度程序 | 调度程序监控 API 以发现未调度的 pod，并在节点上调度它们运行，还将同样的情况通知 API。 |
| 控制器 | 控制器管理单元的复制级别，在扩大事件中启动新单元，在缩小事件中停止一些单元。 |
| 中止 | 暂停会保留 pod 中所有容器或 pod 网络端点的端口映射。 |

用下面的命令运行 Kubernetes master。

```
sudo docker run \
    --volume=/:/rootfs:ro \
    --volume=/sys:/sys:ro \
    --volume=/dev:/dev \
    --volume=/var/lib/docker/:/var/lib/docker:ro \
    --volume=/var/lib/kubelet/:/var/lib/kubelet:rw \
    --volume=/var/run:/var/run:rw \
    --net=host \
    --pid=host \
    --privileged=true \
    -d \
    gcr.io/google_containers/hyperkube:v1.0.1 \
    /hyperkube kubelet --containerized --hostname-override="127.0.0.1" --address="0.0.0.0" --api-servers=http://localhost:8080 --config=/etc/kubernetes/manifests
```

表 1-4 中讨论了`docker run`命令参数。

表 1-4。

## The docker run Command Parameters to start etcd

| 参数 | 描述 |
| --- | --- |
| `--volume=/:/rootfs:ro`<br>`--volume=/sys:/sys:ro`<br>`--volume=/dev:/dev`<br>`--volume=/var/lib/docker/` | 要使用的 Docker 卷 |
| `--net=host` | 利用容器内部的主机容器网络将 Docker 容器连接到网络 |
| `--pid=host` | 设置 pid 名称空间 |
| `--privileged=true` | 在内核特性和主机访问方面，提供对主机大部分功能的访问 |
| `-d` | 在后台启动容器 |
| `gcr.io/google_containers/hyperkube:v1.0.1` | 容器映像 |
| `/hyperkube kubelet --containerized --hostname-override="127.0.0.1" --address="0.0.0.0" --api-servers=http://localhost:8080 --config=/etc/kubernetes/manifests` | 该命令运行 |

启动主机的 `docker run` 命令的输出如图 1-29 所示。

![A418863_1_En_1_Fig29_HTML.gif](img/A418863_1_En_1_Fig29_HTML.gif)

图 1-29。The `docker run` Command to start Kubernetes Master

每次启动 Kubernetes 集群管理器时，都需要启动主服务器。仅在第一次运行命令时下载容器映像，在随后的运行中不下载映像，如图 1-30 所示。

![A418863_1_En_1_Fig30_HTML.gif](img/A418863_1_En_1_Fig30_HTML.gif)

图 1-30。Subsequent starts of Kubernetes Master do not need to download Container image again

## 正在启动服务代理

要启动服务代理，它是 Kubernetes 服务的代理，使用带有标签的服务选择器提供 pod/s 接口，通过运行以下 `docker run` 命令启动服务代理。

```
sudo docker run -d --net=host --privileged gcr.io/google_containers/hyperkube:v1.0.1 /hyperkube proxy -- master=http://127.0.0.1:8080 --v=2
```

前面命令的命令参数在表 1-5 中讨论。

表 1-5。The `docker run` Command Parameters to start service proxy

| 参数 | 描述 |
| --- | --- |
| `-d` | 在后台运行容器 |
| `--net=host` | 将容器的网络设置为主机的网络 |
| `--privileged` | 在内核特性和主机访问方面，提供对主机大部分功能的访问 |
| `gcr.io/google_containers/hyperkube:v1.0.1` | 容器映像 |
| `/hyperkube proxy -- master=http://127.0.0.1:8080 --v=2` | 要运行的命令。主 url 被设置为`http://127.0.0.1:8080`。 |

前面 `docker run` 命令的输出如图 1-31 所示。

![A418863_1_En_1_Fig31_HTML.gif](img/A418863_1_En_1_Fig31_HTML.gif)

图 1-31。Starting the Service proxy

## 列出非库坞站容器

为 Kubernetes 集群管理器启动的 Docker 容器可以用下面的命令列出。

```
sudo docker ps
```

列出的 Docker 容器包括用于服务代理的容器；库伯莱的容器；用于 etcd 的容器；以及分别用于主调度器、控制器和 apiserver 的容器，并暂停如图 1-32 所示。

![A418863_1_En_1_Fig32_HTML.gif](img/A418863_1_En_1_Fig32_HTML.gif)

图 1-32。Listing the Docker Containers

可以使用对接容器 id 找到对接容器信息。例如，获取运行控制器的 Docker 容器的容器 id，如图 1-33 所示。

![A418863_1_En_1_Fig33_HTML.gif](img/A418863_1_En_1_Fig33_HTML.gif)

图 1-33。Obtaining the Docker Container Id

运行以下命令来查找 Docker 容器的详细信息。

```
sudo docker inspect 37971b53f2c1
```

诸如主 ip 和关于运行控制器管理器的 Docker 容器的细节得到如图 1-34 所示的输出。

![A418863_1_En_1_Fig34_HTML.gif](img/A418863_1_En_1_Fig34_HTML.gif)

图 1-34。Listing Docker Container Information

## 安装 kubectl

`kubectl` 用于控制 Kubernetes 集群管理器，包括运行映像、获取 pod、获取复制控制器、将应用作为服务在指定端口公开，以及扩展集群。用下面的命令下载 `kubectl` 二进制文件。

```
sudo wget https://storage.googleapis.com/kubernetes-release/release/v1.0.1/bin/linux/amd64/kubectl
```

`kubectl` 二进制文件被下载，如图 1-35 所示。

![A418863_1_En_1_Fig35_HTML.gif](img/A418863_1_En_1_Fig35_HTML.gif)

图 1-35。Installing Kubectl

通过应用 `+x` 权限使 `kubectl` 应用可执行。

```
sudo chmod +x kubectl
```

将 `kubectl` 二进制文件移动到 `/usr/local/bin/` 目录。

```
sudo mv kubectl /usr/local/bin/
```

前述命令的输出如图 1-36 所示。

![A418863_1_En_1_Fig36_HTML.gif](img/A418863_1_En_1_Fig36_HTML.gif)

图 1-36。Moving and making kubectl Binaries executable

`kubectl` 命令列出了如图 1-37 所示的用法。

![A418863_1_En_1_Fig37_HTML.gif](img/A418863_1_En_1_Fig37_HTML.gif)

图 1-37。Kubectl Command Usage

命令参数也被列出，如图 1-38 所示。

![A418863_1_En_1_Fig38_HTML.gif](img/A418863_1_En_1_Fig38_HTML.gif)

图 1-38。Command Parameters for Kubectl

## 列表服务

以下命令应该列出 Kubernetes 服务。

```
kubectl get services
```

kubernetes 服务被列出，如图 1-39 所示。

![A418863_1_En_1_Fig39_HTML.gif](img/A418863_1_En_1_Fig39_HTML.gif)

图 1-39。Listing the Kubernetes Service

## 列出节点

以下命令应该列出 Kubernetes 节点。

```
kubectl get nodes
```

集群中的单个节点被列出，如图 1-40 所示。

![A418863_1_En_1_Fig40_HTML.gif](img/A418863_1_En_1_Fig40_HTML.gif)

图 1-40。Listing the Nodes

## 测试 Kubernetes 安装

要测试 Kubernetes 集群管理器，使用以下命令运行 `nginx` 应用。

```
kubectl -s http://localhost:8080 run nginx --image=nginx --port=80
```

`kubectl run` 命令的输出列出了复制控制器、容器、映像/sm 选择器和副本，如图 1-41 所示。

![A418863_1_En_1_Fig41_HTML.gif](img/A418863_1_En_1_Fig41_HTML.gif)

图 1-41。Running he nginx Application on Kubernetes Cluster

使用 `kubectl expose` 命令将 `nginx` 应用复制控制器作为服务公开。

```
kubectl expose rc nginx --port=80
```

`nginx` Kubernetes 服务在端口 80 上运行，如图 1-42 所示。

![A418863_1_En_1_Fig42_HTML.gif](img/A418863_1_En_1_Fig42_HTML.gif)

图 1-42。Creating a Kubernetes Service for nginx Application

用 `kubectl get svc` 命令列出 `nginx` 服务的详细信息。

```
kubectl get svc nginx
```

`nginx` 服务详情如图 1-43 所示。

![A418863_1_En_1_Fig43_HTML.gif](img/A418863_1_En_1_Fig43_HTML.gif)

图 1-43。Listing the Kubernetes Service nginx

可以使用以下命令获取集群 IP。

```
kubectl get svc nginx --template={{.spec.clusterIP}}
```

集群 IP 被列为 `10.0.0.146`，如图 1-44 所示。

![A418863_1_En_1_Fig44_HTML.gif](img/A418863_1_En_1_Fig44_HTML.gif)

图 1-44。

Listing the Cluster IP

可以使用以下命令调用 web 服务器来利用集群 IP。

```
curl 10.0.0.146
```

文本形式的 HTML 输出如图 1-45 所示。

![A418863_1_En_1_Fig45_HTML.gif](img/A418863_1_En_1_Fig45_HTML.gif)

图 1-45。

Using curl to invoke Application

## 摘要

在本章中，我们使用 Docker 安装了 Kubernetes。运行 Ubuntu 的 Amazon EC2 实例用于安装 Docker 和 Kubernetes。运行 nginx 应用只是为了测试 Kubernetes 集群管理器的安装。创建应用、复制控制器和服务的 `kubectl` 命令将在下一章详细讨论。
```