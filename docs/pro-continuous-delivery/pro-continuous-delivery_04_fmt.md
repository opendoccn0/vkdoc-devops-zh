# 使用 CoreOS、Docker 和 GlusterFS 搭建高可用 Jenkins 架构

上一章讨论的使用 Pacemaker、Corosync 和 DRBD 的高可用（主动/被动）架构是一个稳定且久经考验的解决方案。然而，在本章中，我们将尝试一些新颖且独特的方法；我们将使用 CoreOS、Docker 和 GlusterFS 构建一个高可用的 Jenkins 服务器。您将首次看到如何利用 CoreOS 的集群特性来实现 Jenkins 的高可用架构。本章开始，我们将讨论一个高可用设计以及几个故障转移场景。这将使您清楚了解如何进行操作，以及我们的高可用架构预期能达到什么效果。接下来，您将学习如何创建和启动 Jenkins 的高可用架构。最后，我们将通过模拟几个故障转移场景来测试我们的高可用架构。

## 为 Jenkins 设计高可用架构

故障可能发生在硬件层面（机器关机/重启/冻结）、应用服务器层面（应用服务器故障/重启）或服务层面（服务本身无法启动）。高可用性确保一个或多个服务能够持续不间断地可用。每个高可用系统都配备了一个故障转移机制。该机制确保如果主系统发生任何故障，主系统的控制权将转移到辅助系统（主系统的副本）。为了检测故障，每个高可用架构都具有一项功能来检查正在提供的硬件和应用程序的健康状况。图 3-1 是一个典型的高可用架构（主动/被动）。

![A429849_1_En_3_Fig1_HTML.jpg](img/A429849_1_En_3_Fig1_HTML.jpg)

图 3-1. 典型的主动/被动高可用架构

### Jenkins 的高可用架构

图 3-2 描绘了我们的 Jenkins 高可用架构的样子。有三台 CoreOS 机器：Host1、Host2 和 Host3。每台 CoreOS 机器都在一个容器内运行着一个 GlusterFS 服务器（标记为 G）。所有 GlusterFS 服务器保持同步，并且每个 GlusterFS 服务器都知道其他服务器的存在。其中一台主机上的一个容器内还运行着一个 Jenkins 服务器（标记为 J）。

![A429849_1_En_3_Fig2_HTML.jpg](img/A429849_1_En_3_Fig2_HTML.jpg)

图 3-2. Jenkins 高可用架构

Jenkins 服务器与运行在同一台主机上的其中一个 GlusterFS 服务器进行通信。这种通信是可行的，因为我们用于运行 Jenkins 服务器的 Docker 镜像也包含一个 GlusterFS 客户端。该 GlusterFS 客户端知晓所有三个 GlusterFS 服务器。

无论是构建还是配置更改，Jenkins 服务器上发生的一切都存储在 `jenkins_home` 目录中，因此使 `jenkins_home` 内的数据冗余至关重要。这就是我们结合使用 Jenkins 和 GlusterFS 的原因。

Jenkins 服务器可以通过一个虚拟 IP 供外部世界访问（图 3-2）。

### 故障切换场景

我们来了解一下高可用性（HA）设置应如何应对各种类型的故障。图 3-3 展示了一个故障切换场景，其中运行在 `Host2` 上的 `GlusterFS` 服务器发生故障或断开连接。在这种情况下，运行在 `Jenkins` 服务器上的 `Jenkins` 服务器，或者说是 `GlusterFS` 客户端，应自动连接到运行在 `Host1` 或 `Host3` 上的任何一个剩余的 `GlusterFS` 服务器。

![A429849_1_En_3_Fig3_HTML.jpg](img/A429849_1_En_3_Fig3_HTML.jpg)

图 3-3. 故障切换场景 1

图 3-4 展示了另一种故障切换场景，其中运行 `Jenkins` 服务器的 `CoreOS` Host2 以及其中一个 `GlusterFS` 服务器发生故障或断开连接。

![A429849_1_En_3_Fig4_HTML.jpg](img/A429849_1_En_3_Fig4_HTML.jpg)

图 3-4. 故障切换场景 2

在这种情况下，`Jenkins` 服务器应自动在任何一个剩余的 `CoreOS` 主机上启动，并且应连接到该主机上的 `GlusterFS` 服务器。发生故障的 `GlusterFS` 服务器无需在其他地方重新启动，因为剩余的 `CoreOS` 主机上已在运行其他 `GlusterFS` 服务器。

图 3-5 中的以下场景并不那么重要。不过，这也是一种故障情况。

![A429849_1_En_3_Fig5_HTML.jpg](img/A429849_1_En_3_Fig5_HTML.jpg)

图 3-5. 故障切换场景 3

## 为 Jenkins 创建高可用性集群

在下一节中，我们将实现上一节讨论的高可用性设置设计；见图 3-2 Jenkins 高可用性设置。我们将使用 `Vagrant` 和 `Oracle VirtualBox` 来创建三个 `CoreOS` 主机。一旦 `CoreOS` 主机（主机 1、主机 2 和主机 3）准备就绪，我们将分别为 `Jenkins` 和 `GlusterFS` 创建单元文件。当 `Jenkins` 的单元文件执行时，它将在一个 `CoreOS` 主机上的 Docker 容器内启动 `Jenkins` 服务器。类似地，当 `GlusterFS` 的单元文件执行时，它将在所有 `CoreOS` 主机上的 Docker 容器内启动 `GlusterFS` 服务器。这些 `systemd` 单元（`Jenkins` 服务器和 `GlusterFS` 服务器）将使用 `fleet` 进行管理。

**注意：** 在编写本章时，我选择了一台搭载 Ubuntu 16.04 操作系统的机器。你可以在 Windows 7/8/10 上执行本章中提到的设置，不会出现任何问题。

为简单起见，我使用 `Vagrant` 和 `Oracle VirtualBox` 来创建三个 `CoreOS` 主机虚拟机。然而，在实际应用中，你可以选择在三台裸机硬件上创建这三个 `CoreOS` 主机，或者使用像 AWS 这样的云平台。

### 安装 Vagrant

要在 Ubuntu 上安装 `Vagrant`，请按照以下步骤操作。确保以 root 用户或拥有 root 权限（`sudo` 访问权限）的账户执行这些步骤。

1.  打开终端并输入以下命令来下载 `Vagrant`。

    ```
    wget https://releases.hashicorp.com/vagrant/1.8.5/vagrant_1.8.5_x86_64.deb
    (或)
    ```

    你也可以从 Vagrant 网站下载最新的 `Vagrant` 包（图 3-6）：[`https://www.vagrantup.com/downloads.html`](https://www.vagrantup.com/downloads.html)

    ![A429849_1_En_3_Fig6_HTML.jpg](img/A429849_1_En_3_Fig6_HTML.jpg)

    图 3-6. Vagrant 下载页面

    **注意：** 请使用最新版本的 `Vagrant` 和 `VirtualBox`。将旧版本的 `Vagrant` 与新版本的 `VirtualBox` 配合使用，或者反之，可能会导致创建虚拟机时出现问题。

2.  下载完成后，你应该会看到一个 `.deb` 文件。

3.  执行以下命令，使用下载的包文件安装 `Vagrant`。系统可能会提示你输入密码。

    ```
    sudo dpkg -i vagrant_1.8.5_x86_64.deb
    sudo apt-get install -f
    ```

4.  安装完成后，通过执行以下命令检查已安装的 `Vagrant` 版本。

    ```
    vagrant --version
    ```

5.  你应该会看到类似图 3-7 中所示的 `Vagrant` 版本。

    ![A429849_1_En_3_Fig7_HTML.jpg](img/A429849_1_En_3_Fig7_HTML.jpg)

    图 3-7. 检查 Vagrant 版本

### 安装 VirtualBox

`Vagrant` 需要 `Oracle VirtualBox` 来创建虚拟机。不过，它并不局限于 `Oracle VirtualBox`；你也可以使用 `VMware` 和 AWS。

**注意：** 要与 `VMware` 或 AWS 一起运行 `Vagrant`，请访问以下网页：[`https://www.vagrantup.com/docs/getting-started/providers.html`](https://www.vagrantup.com/docs/getting-started/providers.html)

请按照以下步骤在你的机器上安装 `Oracle VirtualBox`。

1.  将以下行添加到位于 `/etc/apt` 目录下的 `sources.list` 文件中：

### 安装 VirtualBox

1.  添加 VirtualBox 仓库。编辑 `/etc/apt/sources.list` 文件，添加以下行：

    ```
    deb http://download.virtualbox.org/virtualbox/debian xenial contrib
    ```

    **注意：** 根据你的 Ubuntu 发行版，将 `xenial` 替换为 `vivid`、`utopic`、`trusty`、`raring`、`quantal`、`precise`、`lucid`、`jessie`、`wheezy` 或 `squeeze`。

2.  下载并注册密钥。这些命令的输出应类似于图 3-8 所示。

    ![A429849_1_En_3_Fig8_HTML.jpg](img/A429849_1_En_3_Fig8_HTML.jpg)

    图 3-8. 下载并注册 VirtualBox 密钥

    ```
    wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
    wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
    ```

3.  要安装 `VirtualBox`，请执行以下命令。

    ```
    sudo apt-get update
    sudo apt-get install virtualbox-5.1
    ```

4.  执行以下命令查看已安装的 `VirtualBox` 版本，如图 3-9 所示。

    ![A429849_1_En_3_Fig9_HTML.jpg](img/A429849_1_En_3_Fig9_HTML.jpg)

    图 3-9. 检查 VirtualBox 版本

    ```
    VBoxManage --version
    ```

**注意：** Ubuntu/Debian 用户可能需要安装 `dkms` 包，以确保在下次 `apt-get upgrade` 期间 Linux 内核版本发生变化时，VirtualBox 主机内核模块（`vboxdrv`、`vboxnetflt` 和 `vboxnetadp`）能够得到正确更新。对于 Debian，它可从 Lenny backports 以及 Squeeze 及更高版本的常规仓库中获得。`dkms` 包可以通过 Synaptic 包管理器或以下命令安装：

```
sudo apt-get install dkms
```

### 创建 CoreOS 宿主机

为了使用 `Vagrant` 创建 CoreOS 主机，我们需要下载 CoreOS 的 `Vagrantfile`。`Vagrantfile` 是一份描述如何构建虚拟机的文件。请按照以下步骤下载 CoreOS 的 `Vagrantfile`。

1.  确保你的机器上已安装 `GIT`。如果没有，请使用以下命令安装 `GIT`。

    ```
    sudo apt-get update
    sudo apt-get install git
    ```

2.  执行以下命令，从 GitHub 克隆 `coreos-vagrant` 仓库。

    ```
    git clone https://github.com/coreos/coreos-vagrant.git
    ```

3.  进入 `coreos-vagrant` 目录，并列出其中的文件。参见图 3-10。

    ![A429849_1_En_3_Fig10_HTML.jpg](img/A429849_1_En_3_Fig10_HTML.jpg)

    图 3-10. 列出 `coreos-vagrant` 文件夹内的文件

    ```
    cd coreos-vagrant
    ls -lrt
    ```

    需要修改 `Vagrantfile`、`user-data.sample` 和 `config.rb.sample` 这三个文件。

4.  将文件 `config.rb.sample` 重命名为 `config.rb`，并打开进行编辑。

5.  搜索变量 `$num_instances`，将其值从 1 改为 3，如下所示。

    ```
    # Vagrant 创建的 CoreOS 集群规模
    $num_instances=3
    ```

6.  搜索变量 `$update_channel`，取消注释，并将其值从 `alpha` 改为 `stable`，如下所示。

    ```
    # 下载更新的官方 CoreOS 频道
    $update_channel='stable'
    ```

7.  搜索变量 `$expose_docker_tcp`，并取消注释，如下所示。

    ```
    $expose_docker_tcp=2375
    ```

8.  保存并退出文件 `config.rb`。

9.  现在，将文件 `user-data.sample` 重命名为 `user-data`，并打开进行编辑。

10. 搜索变量 `discovery`：并取消注释。

    ```
    discovery: https://discovery.etcd.io/
    ```

11. 在浏览器中访问地址 [`https://discovery.etcd.io/new?size=3`](https://discovery.etcd.io/new?size=3)，并复制返回的结果，如图 3-11 所示。

    ![A429849_1_En_3_Fig11_HTML.jpg](img/A429849_1_En_3_Fig11_HTML.jpg)

    图 3-11. 发现令牌

12. 用获得的令牌替换 `<token>`，如下所示。 [`https://discovery.etcd.io/7b2ba3d5c89938b886d2fa4d2ddda8de`](https://discovery.etcd.io/7b2ba3d5c89938b886d2fa4d2ddda8de)

13. 保存并退出文件 `user-data`。

#### 启动虚拟机

启动虚拟机很简单。

1.  进入 `coreos-vagrant` 目录并运行 `vagrant` 命令来启动虚拟机。

    ```
    cd coreos-vagrant
    vagrant up
    ```

2.  `vagrant up` 命令应无错误地执行完毕。

3.  要检查虚拟机的状态，请执行命令 `vagrant status`。`vagrant status` 命令的输出如图 3-12 所示。

    ![A429849_1_En_3_Fig12_HTML.jpg](img/A429849_1_En_3_Fig12_HTML.jpg)

    图 3-12. 列出正在运行的虚拟机

4.  要登录其中任意一台虚拟机，请使用 `Vagrant ssh` 命令，如图 3-13 所示。

    ![A429849_1_En_3_Fig13_HTML.jpg](img/A429849_1_En_3_Fig13_HTML.jpg)

    图 3-13. 登录 CoreOS 主机

    ```
    vagrant ssh core-01 -- -A
    ```

5.  要了解新虚拟机的 IP 地址，请执行 `ip route` 命令。注意图 3-14 中高亮显示的 IP。这就是新 `core-01` 主机的 IP。

    ![A429849_1_En_3_Fig14_HTML.jpg](img/A429849_1_En_3_Fig14_HTML.jpg)

    图 3-14. 列出新 CoreOS 主机的 IP 地址

6.  所有三台 CoreOS 宿主机都属于同一个集群，并且能够感知彼此。这可以通过执行以下 `fleetctl` 命令来确认。见图 3-15。

    ![A429849_1_En_3_Fig15_HTML.jpg](img/A429849_1_En_3_Fig15_HTML.jpg)

    图 3-15. 使用 `fleetctl` 命令列出机器

    ```
    fleetctl list-machines
    ```

7.  要列出正在运行的单元，请执行 `fleetctl list-units` 命令，如图 3-16 所示。目前，所有 CoreOS 虚拟机上都没有运行任何单元，因此列表为空。

    ![A429849_1_En_3_Fig16_HTML.jpg](img/A429849_1_En_3_Fig16_HTML.jpg)

    图 3-16. 列出单元

8.  要查看 `docker` 版本，请执行命令 `docker –version`，如图 3-17 所示。

    ![A429849_1_En_3_Fig17_HTML.jpg](img/A429849_1_En_3_Fig17_HTML.jpg)

图 3-17. 打印 docker 版本

9.  要列出网络接口，请执行 `ifconfig` 命令。注意图 3-18 中的 IP 地址。

    ![A429849_1_En_3_Fig18_HTML.jpg](img/A429849_1_En_3_Fig18_HTML.jpg)

    图 3-18. 列出网络接口

### 创建单元文件

单元文件描述了如何运行和监控服务等更多内容。服务可以是一个脚本、一个简单的命令或一个 docker 容器。

#### 为 Jenkins 服务器创建单元文件

对于 Jenkins 服务器，我们将创建两个单元文件，分别命名为 `jenkins_a@.service` 和 `jenkins_b@.service`。第一个单元文件将用于在 docker 容器内运行 Jenkins 服务器。第二个单元将用于对第一个单元文件创建的 docker 容器进行配置。

1.  使用 `vagrant ssh` 命令登录到 `core-01` 主机。

    ```
    vagrant ssh core-01 -- -A
    ```

2.  CoreOS 是一个功能极简的轻量级 Linux 操作系统。因此，我们必须使用 `VI` 编辑器来进行操作。要创建一个文件，请执行以下命令。

    ```
    vi jenkins_a@.service
    ```

3.  按下 Insert 键，然后将以下代码粘贴到文件中。

    ```
    [Unit]
    Description=带有 GlusterFS 客户端的 Jenkins Master 服务器
    After=docker.service
    Requires=docker.service
    Before=jenkins_b@%i.service
    Wants=jenkins_b@%i.service
    [Service]
    TimeoutStartSec=0
    ExecStartPre=-/usr/bin/docker kill jenkins%i
    ExecStartPre=-/usr/bin/docker rm jenkins%i
    ExecStartPre=/usr/bin/docker pull nikhilpathania/jenkins_glusterfs_client
    ExecStartPre=/usr/bin/sudo /usr/bin/ip addr add 172.17.8.200/24 dev eth1
    ExecStart=/usr/bin/docker run --privileged --name jenkins%i -p 8080:8080 nikhilpathania/jenkins_glusterfs_client
    ExecStop=/usr/bin/docker stop jenkins%i
    ExecStopPost=/usr/bin/sudo /usr/bin/ip addr del 172.17.8.200/24 dev eth1
    [X-Fleet]
    Conflicts=jenkins_a@*.service
    ```

4.  点击 `Ctrl+x`，然后输入 `:wq!` 保存并退出文件。

5.  现在使用 `vi` 命令创建 `jenkins_b@.service` 文件。

    ```
    vi jenkins_b@.service
    ```

6.  按下 Insert 键，然后将以下代码粘贴到文件中。

    ```
    [Unit]
    Description=将 /var/jenkins_home 挂载到 /volume1
    After=docker.service
    Requires=docker.service
    After=jenkins_a@%i.service
    Requires=jenkins_a@%i.service
    BindsTo=jenkins_a@1.service
    [Service]
    TimeoutStartSec=0
    ExecStart=/usr/bin/docker exec -u root jenkins%i /bin/bash -c 'cp -R /var/jenkins_home /var/jenkins_home_backup && mount.glusterfs 172.17.8.101:/volume1 /var/jenkins_home && if [ "$(ls -A /var/jenkins_home)" ]; then echo "jenkins_home 目录与 GlusterFS 服务器同步"; else cp -R /var/jenkins_home_backup/. /var/jenkins_home; fi && chown -R jenkins:jenkins /var/jenkins_home'
    RestartSec=30
    Restart=on-failure
    [X-Fleet]
    MachineOf=jenkins_a@%i.service
    ```

7.  点击 `Ctrl+x`，然后输入 `:wq!` 保存并退出文件。

#### 为 GlusterFS 服务创建单元文件

我们将为 GlusterFS 服务创建一个单独的文件 `glusterfs_a@.service`。该单元文件将用于在三个 CoreOS 主机上的 Docker 容器内运行 GlusterFS 服务。

1.  使用 `vagrant ssh` 命令登录到 `core-01` 主机。

    ```
    vagrant ssh core-01 -- -A
    ```

2.  执行以下命令来创建一个文件。

    ```
    vi glusterfs_a@.service
    ```

3.  按下 Insert 键，然后将以下代码粘贴到文件中。

    ```
    [Unit]
    Description=Glusterfs Server
    After=docker.service
    Requires=docker.service
    Before=glusterfs_b@%i.service
    Wants=glusterfs_b@%i.service
    [Service]
    TimeoutStartSec=0
    ExecStartPre=-/usr/bin/docker kill glusterfs%i
    ExecStartPre=-/usr/bin/docker rm glusterfs%i
    ExecStartPre=/bin/bash -c 'if [[ $(docker images --format "{{.Repository}}" gluster/gluster-centos:latest) ]]; then echo "image gluster/gluster-centos:latest already exists"; else /usr/bin/docker pull gluster/gluster-centos:latest; fi'
    ExecStart=/usr/bin/docker run --privileged --name glusterfs%i --net=host -p 22:22 gluster/gluster-centos:latest
    ExecStop=/usr/bin/docker stop glusterfs%i
    ExecStopPost=-/usr/bin/docker rmi gluster/gluster-centos:last
    ExecStopPost=/bin/bash -c '/usr/bin/docker tag gluster/gluster-centos:latest gluster/gluster-centos:last && /usr/bin/docker rmi gluster/gluster-centos:latest && /usr/bin/docker commit glusterfs%i gluster/gluster-centos:latest'
    [X-Fleet]
    Conflicts=glusterfs_a@*.service
    ```

4.  点击 `Ctrl+x`，然后输入 `:wq!` 保存并退出文件。

5.  使用 `ls` 命令列出我们创建的所有文件，如图 3-19 所示。

    ![A429849_1_En_3_Fig19_HTML.jpg](img/A429849_1_En_3_Fig19_HTML.jpg)

    图 3-19. 列出单元文件

## 启动集群

我们的单元文件已准备就绪。我们将使用 `fleetctl` 命令来启动 GlusterFS 服务和 Jenkins 单元。首先，我们将在每个 CoreOS 主机上启动 GlusterFS 服务。然后我们将在其中一个 GlusterFS 服务上进行一些简单配置。当所有 GlusterFS 服务启动并配置完成后，我们将启动 Jenkins 服务。

### 启动 GlusterFS 服务

我们已经完成了 Jenkins 和 GlusterFS 的单元文件创建。现在，让我们在每个集群节点上启动 GlusterFS 服务。

1. 执行以下命令启动 GlusterFS 服务，如图 3-20 所示。

    ![A429849_1_En_3_Fig20_HTML.jpg](img/A429849_1_En_3_Fig20_HTML.jpg)

    图 3-20. 启动 GlusterFS 服务

    ```
    fleetctl start glusterfs_a@{1,2,3}.service
    ```

2. 要检查我们刚启动的单元的状态，请执行：

    ```
    fleetctl list-units
    ```

3. 从图 3-21 中，我们可以看到所有三个单元的状态仍为“正在激活”。这需要一些时间（取决于您的网络速度），因为 `fleet` 正在从 Docker Hub 下载 GlusterFS 的 Docker 镜像。

    ![A429849_1_En_3_Fig21_HTML.jpg](img/A429849_1_En_3_Fig21_HTML.jpg)

    图 3-21. 列出单元

4. 要了解后台发生了什么，请执行以下命令。您应该会看到类似于图 3-22 所示的输出。

    ![A429849_1_En_3_Fig22_HTML.jpg](img/A429849_1_En_3_Fig22_HTML.jpg)

    图 3-22. Fleetctl 状态命令

    ```
    fleetctl status glusterfs_a@2.service
    ```

5. 您还可以使用以下命令获取单元的实时状态。

    ```
    fleetctl journal -f glusterfs_a@2.service
    ```

6. 或者您可以使用以下命令从日志文件中列出最后 50 行，这将使您对单元状态有所了解。

    ```
    fleetctl journal –lines 50 glusterfs_a@2.service
    ```

7. 再次运行 `fleetctl list-units` 命令，现在您可以看到所有已启动并处于活动状态的 GlusterFS 服务。如图 3-23 所示。

    ![A429849_1_En_3_Fig23_HTML.jpg](img/A429849_1_En_3_Fig23_HTML.jpg)

    图 3-23. 列出单元

8. 再次运行 `fleetctl status glusterfs_a@2.service` 命令。您应该会看到类似于图 3-24 所示的内容。

    ![A429849_1_En_3_Fig24_HTML.jpg](img/A429849_1_En_3_Fig24_HTML.jpg)

    图 3-24. Fleetctl 状态命令

9. 执行以下命令查看 `core-01` 主机上正在运行的容器列表。从图 3-25 中，您可以看到一个名为 `gluster/gluster-centos:latest` 的 Docker 镜像。

    ![A429849_1_En_3_Fig25_HTML.jpg](img/A429849_1_En_3_Fig25_HTML.jpg)

    图 3-25. 列出 Docker 容器

    ```
    docker ps
    ```

练习：

登录到其余的 CoreOS 主机并执行上述命令，检查输出。

### 配置 GlusterFS 服务

我们的 GlusterFS 服务已启动并运行。现在我们将手动配置三个 GlusterFS 服务中的一个。

1. 使用 `vagrant ssh` 命令登录到 `core-01` 主机。

    ```
    vagrant ssh core-01 -- -A
    ```

2. 现在，我们将使用 `docker exec` 命令访问在 `core-01` 上运行的名为 `glusterfs2` 的 GlusterFS 服务。您将以 root 用户身份登录到 `glusterfs2` 服务器，如图 3-26 所示。

    ![A429849_1_En_3_Fig26_HTML.jpg](img/A429849_1_En_3_Fig26_HTML.jpg)

    图 3-26. 访问 GlusterFS 服务容器

    ```
    docker exec -it glusterfs2 /bin/bash
    ```

3. 要探测在 `core-02` 和 `core-03` 上运行的其他 GlusterFS 服务，我们将使用 `gluster peer probe` 命令。

4. 首先探测在 `core-02` 上运行的 GlusterFS 服务。

    ```
    gluster peer probe 172.17.8.102
    ```

5. 这应该返回以下内容。

    ```
    peer probe: success.
    ```

6. 同样地，探测在 `core-03` 上运行的 GlusterFS 服务。

    ```
    gluster peer probe 172.17.8.103
    ```

7. 尝试探测您当前所在的 GlusterFS 服务。

    ```
    gluster peer probe 172.17.8.101
    ```

8. 它应该返回以下内容。

    ```
    peer probe: success. Probe on localhost not needed
    ```

9. 要查看对等探测的状态，请执行 `gluster peer status` 命令，如图 3-27 所示。

    ![A429849_1_En_3_Fig27_HTML.jpg](img/A429849_1_En_3_Fig27_HTML.jpg)

    图 3-27. Gluster 对等状态

10. 现在我们将创建一个将在 GlusterFS 服务之间复制的卷。为此，请执行以下命令。

    ```
    gluster volume create volume1 replica 3 transport tcp 172.17.8.101:/gluster 172.17.8.102:/gluster 172.17.8.103:/gluster force
    ```

11. 您应该会看到类似的输出：

    ```
    volume create: volume1: success: please start the volume to access data
    ```

12. 启动卷，执行以下操作：

    ```
    gluster volume start volume1
    ```

13. 这应输出：

    ```
    volume start: volume1: success
    ```

14. 要查看卷的状态，请执行以下命令。您应该会看到与图 3-28 类似的输出。

    ![A429849_1_En_3_Fig28_HTML.jpg](img/A429849_1_En_3_Fig28_HTML.jpg)

    图 3-28. Gluster 卷信息

    ```
    gluster volume info
    ```

15. 您也可以执行以下命令。图 3-29 显示了卷状态的不同视图。

    ![A429849_1_En_3_Fig29_HTML.jpg](img/A429849_1_En_3_Fig29_HTML.jpg)

    图 3-29. Gluster 卷状态

    ```
    gluster volume status
    ```

16. 输入 `exit` 退出容器。

### 启动 Jenkins 服务器

GlusterFS 服务现在已在所有三个节点上运行。接下来，我们将使用之前创建的单元文件来启动 Jenkins 服务。

1. 要启动 Jenkins 单元，请执行以下命令。您应该会看到单元上的启动状态，如图 3-30 所示。

    ![A429849_1_En_3_Fig30_HTML.jpg](img/A429849_1_En_3_Fig30_HTML.jpg)

    图 3-30. 启动 Jenkins 服务器

    ```
    fleetctl start jenkins_a@1.service
    ```

2. 我们可以使用命令 `fleetctl list-units` 来检查单元的状态，如图 3-31 所示。

![A429849_1_En_3_Fig31_HTML.jpg](img/A429849_1_En_3_Fig31_HTML.jpg)

图 3-31. 列出单元

3.  打开一个新的终端，登录到 Jenkins 即将启动的主机，在我们的例子中是 `core-02`。见图 3-32。

![A429849_1_En_3_Fig32_HTML.jpg](img/A429849_1_En_3_Fig32_HTML.jpg)

图 3-32. 登录到运行 Jenkins 服务器的 CoreOS 主机

```
vagrant ssh core-02 -- -A
```

4.  通过执行以下命令检查 Jenkins 单元的状态。您应该会看到类似于图 3-33 所示的输出。

![A429849_1_En_3_Fig33_HTML.jpg](img/A429849_1_En_3_Fig33_HTML.jpg)

图 3-33. `fleetctl status` 命令

```
fleetctl status jenkins_a@1.service
```

5.  或者，您也可以尝试：

```
fleetctl journal –lines 50 jenkins_a@1.service
```

(或者)

```
fleetctl journal -f jenkins_a@1.service
```

6.  持续使用 `fleetctl list-units` 命令检查单元状态，直到看到 Jenkins 单元处于活动并运行状态，如图 3-34 所示。

![A429849_1_En_3_Fig34_HTML.jpg](img/A429849_1_En_3_Fig34_HTML.jpg)

图 3-34. 列出单元

7.  一旦 Jenkins 单元启动并运行，通过运行以下命令检查详细状态，如图 3-35 所示。

![A429849_1_En_3_Fig35_HTML.jpg](img/A429849_1_En_3_Fig35_HTML.jpg)

图 3-35. `fleetctl status` 命令

```
fleetctl status jenkins_a@1.service
```

8.  输入 `:q` 退出。

### 配置 Jenkins 主节点

我们的 Jenkins 服务已启动并正在运行。现在我们需要运行第二个单元文件 `jenkins_b@1.service`。此单元文件将用于配置 Jenkins 服务（`jenkins_a@1.service`）。

1.  要运行 `jenkins_b@1.service`，请执行以下命令，如图 3-36 所示。

![A429849_1_En_3_Fig36_HTML.jpg](img/A429849_1_En_3_Fig36_HTML.jpg)

图 3-36. 启动 Jenkins 配置单元文件

```
fleetctl start jenkins_b@1.service
```

2.  这应该不会花费太多执行时间。通过运行 `fleetctl list-units` 命令检查状态。您应该会看到类似于图 3-37 所示的内容。

![A429849_1_En_3_Fig37_HTML.jpg](img/A429849_1_En_3_Fig37_HTML.jpg)

图 3-37. 列出单元

3.  最后，您应该会看到类似于图 3-38 所示的内容。

![A429849_1_En_3_Fig38_HTML.jpg](img/A429849_1_En_3_Fig38_HTML.jpg)

图 3-38. 列出单元

4.  我们可以通过输入以下命令来检查 `jenkins_b@1.service` 的状态。

```
fleetctl status jenkins_b@1.service
```

5.  快速打开一个新的终端，并使用 `vagrant ssh` 命令登录到 `core-02` 主机。

```
vagrant ssh core-02 -- -A
```

6.  执行以下命令检查正在运行的容器，如图 3-39 所示。

![A429849_1_En_3_Fig39_HTML.jpg](img/A429849_1_En_3_Fig39_HTML.jpg)

图 3-39. 列出正在运行的容器

```
docker ps --format  "{{.Names}}"
```

7.  您可以看到 `jenkins1` 容器正在 `core-02` 上运行。让我们进入正在运行的容器内部查看一下。在 `core-02` 机器上执行以下命令，如图 3-40 所示。

![A429849_1_En_3_Fig40_HTML.jpg](img/A429849_1_En_3_Fig40_HTML.jpg)

图 3-40. 访问 Jenkins 服务器容器

```
docker exec -it -u root jenkins1 /bin/bash
```

8.  进入容器后，执行以下命令列出 `jenkins_home` 目录中的文件，如图 3-41 所示。

![A429849_1_En_3_Fig41_HTML.jpg](img/A429849_1_En_3_Fig41_HTML.jpg)

图 3-41. 列出 `jenkins_home` 目录内的文件

```
cd  /var/jenkins_home
ls -lrt
```

9.  执行命令 `df -h` 检查挂载是否成功，如图 3-42 中高亮部分所示。

![A429849_1_En_3_Fig42_HTML.jpg](img/A429849_1_En_3_Fig42_HTML.jpg)

图 3-42. 检查挂载状态

10.  我们的 Jenkins 已启动并运行。让我们使用以下地址 `http://172.17.8.200:8080/` 访问它。见图 3-43。

![A429849_1_En_3_Fig43_HTML.jpg](img/A429849_1_En_3_Fig43_HTML.jpg)

图 3-43. Jenkins 初始登录页面

11.  要从文件 `/var/jenkins_home/secrets/initialAdminPassword` 获取密码，请在运行 Jenkins 服务器容器的 CoreOS 主机上执行以下命令。

```
docker exec -u root jenkins1 /bin/bash -c 'cat /var/jenkins_home/secrets/initialAdminPassword'
```

12.  执行此操作将获取 `initialAdminPassword` 文件中的密码。见图 3-44。

![A429849_1_En_3_Fig44_HTML.jpg](img/A429849_1_En_3_Fig44_HTML.jpg)

图 3-44. 获取 `initialAdminPassword`

13.  提供密码后，下一个屏幕将要求您选择并安装插件，如图 3-45 所示。

![A429849_1_En_3_Fig45_HTML.jpg](img/A429849_1_En_3_Fig45_HTML.jpg)

图 3-45. 安装插件

14.  选择任意一个选项。我选择了安装 Jenkins 社区建议的插件。图 3-46 中的下一个屏幕将向您显示安装进度。

![A429849_1_En_3_Fig46_HTML.jpg](img/A429849_1_En_3_Fig46_HTML.jpg)

图 3-46. Jenkins 插件正在安装

15.  所有插件安装完成后，下一个屏幕将要求您创建一个帐户，见图 3-47。您可以选择创建一个，也可以继续使用现有的默认管理员帐户。我尝试创建一个管理员帐户，如下所示。完成后，点击 **保存并完成** 按钮，或者如果您选择继续而不创建新帐户，则点击 **以 admin 身份继续** 按钮。

![A429849_1_En_3_Fig47_HTML.jpg](img/A429849_1_En_3_Fig47_HTML.jpg)

图 3-47. 创建第一个管理员帐户

16.  完成后，Jenkins 即可使用。点击 **开始使用 Jenkins** 按钮，如图 3-48 所示。

![A429849_1_En_3_Fig48_HTML.jpg](img/A429849_1_En_3_Fig48_HTML.jpg)

图 3-48. Jenkins 安装完成

17.  图 3-49 显示了 Jenkins 仪表板。

![A429849_1_En_3_Fig49_HTML.jpg](img/A429849_1_En_3_Fig49_HTML.jpg)

图 3-49. Jenkins 仪表板

## 模拟故障转移

现在我们有三台机器：`core-01`、`core-02` 和 `core-03`。我们的服务状态如下所示：

```
Jenkins    运行在 core-02 上
Glusterfs2 运行在 core-01 上
Glusterfs1 运行在 core-02 上
Glusterfs3 运行在 core-03 上
```

在前面的步骤中，我们在 Jenkins 中创建了一个管理员用户，并在设置 Jenkins 时安装了一些基本的 Jenkins 插件。所有这些更改都将存储在 `jenkins_home` 目录中。让我们先看看这些更改是否已反映在我们的 glusterfs 服务器集群中。

1.  为此，打开三个终端，并使用 `vagrant ssh` 命令登录到每个 CoreOS 主机。

2.  首先，我们将查看 `/var/jenkins_home/users` 目录中的内容。执行以下命令，如图 3-50 所示。

    ![A429849_1_En_3_Fig50_HTML.jpg](img/A429849_1_En_3_Fig50_HTML.jpg)

    图 3-50. 列出 Jenkins 用户

    ```
    docker exec -it jenkins1 /bin/bash -c 'cd /var/jenkins_home/users && ls -lrt'
    ```

3.  现在，在同一台机器上执行下面的命令，如图 3-51 所示。

    ![A429849_1_En_3_Fig51_HTML.jpg](img/A429849_1_En_3_Fig51_HTML.jpg)

    图 3-51. Jenkins 用户反映在 gluster 卷上

    ```
    docker exec -it glusterfs1 /bin/bash -c 'cd /gluster/users && ls -lrt'
    ```

4.  切换到您已登录 `core-01` 机器的终端。执行以下命令，如图 3-52 所示。

    ![A429849_1_En_3_Fig52_HTML.jpg](img/A429849_1_En_3_Fig52_HTML.jpg)

    图 3-52. Jenkins 用户反映在 gluster 卷上

    ```
    docker exec -it glusterfs2 /bin/bash -c 'cd /gluster/users && ls -lrt'
    ```

5.  切换到您已登录 `core-03` 机器的终端。执行以下命令，如图 3-53 所示。

    ![A429849_1_En_3_Fig53_HTML.jpg](img/A429849_1_En_3_Fig53_HTML.jpg)

    图 3-53. Jenkins 用户反映在 gluster 卷上

    ```
    docker exec -it glusterfs3 /bin/bash -c 'cd /gluster/users && ls -lrt'
    ```

## 故障转移场景 1

运行在 `core-02` 上的 GlusterFS 服务（`glusterfs1`）停止，Jenkins 连接到运行在另一个节点上的 GlusterFS 服务，保持一切完好无损。

1.  为此，使用 `fleetctl` 命令停止 `core-02` 上的 `glusterfs1` 服务，如图 3-54 所示。

    ![A429849_1_En_3_Fig54_HTML.jpg](img/A429849_1_En_3_Fig54_HTML.jpg)

    图 3-54. 停止 `glusterfs1` 单元

    ```
    fleetctl stop glusterfs_a@1.service
    ```

2.  要检查 `glusterfs1` 服务状态，请运行 `fleetctl list-units` 命令，如图 3-55 所示。

    ![A429849_1_En_3_Fig55_HTML.jpg](img/A429849_1_En_3_Fig55_HTML.jpg)

    图 3-55. 列出单元

3.  执行以下命令，查看与 `glusterfs1` 服务相关的容器是否仍在运行，如图 3-56 所示。

    ![A429849_1_En_3_Fig56_HTML.jpg](img/A429849_1_En_3_Fig56_HTML.jpg)

    图 3-56. 列出正在运行的容器

    ```
    docker ps -a –format='{{.Names}} {{.Status}}' 或直接输入 docker ps -a
    ```

4.  我们也可以从其他 glusterfs 服务器检查 `glusterfs1` 服务。打开一个终端，使用 `vagrant ssh` 命令登录到 `core-01`。

5.  使用以下命令以交互模式打开 `glusterfs2` 容器。

    ```
    docker exec -it glusterfs2 /bin/bash
    ```

6.  进入容器后，执行以下命令，如图 3-57 所示。

    ![A429849_1_En_3_Fig57_HTML.jpg](img/A429849_1_En_3_Fig57_HTML.jpg)

    图 3-57. Gluster 卷状态

    ```
    glusterfs volume status
    ```

7.  要检查 gluster 对等状态，请执行以下命令，如图 3-58 所示。

    ![A429849_1_En_3_Fig58_HTML.jpg](img/A429849_1_En_3_Fig58_HTML.jpg)

    图 3-58. Gluster 对等状态

    ```
    gluster peer status
    ```

8.  打开 Jenkins 主服务器，您会看到它仍然处于运行状态。但是，用户会话已过期。您将被带到登录页面。

9.  使用我们在上一节中创建的管理员帐户登录，如图 3-59 所示。

    ![A429849_1_En_3_Fig59_HTML.jpg](img/A429849_1_En_3_Fig59_HTML.jpg)

    图 3-59. Jenkins 登录界面

10.  如果您能成功登录，您将看到 Jenkins 仪表盘，如图 3-60 所示。这证明我们在上一节中创建的用户帐户仍然完好无损。

    ![A429849_1_En_3_Fig60_HTML.jpg](img/A429849_1_En_3_Fig60_HTML.jpg)

    图 3-60. Jenkins 仪表盘

11.  现在，再次使用 `fleetctl start` 命令在 `core-02` 上启动 `glusterfs1` 容器，如下所示。

    ```
    fleetctl start glusterfs_a@1.service
    ```

12.  执行 `fleetctl list-units` 命令查看 `glusterfs1` 单元状态，如图 3-61 所示。

    ![A429849_1_En_3_Fig61_HTML.jpg](img/A429849_1_En_3_Fig61_HTML.jpg)

    图 3-61. 列出单元

13.  现在让我们看看 `glusterfs1` 是否重新连接到了 gluster 集群。为此，登录到 `core-02` 并执行以下命令进入 `glusterfs2` 容器。

    ```
    docker exec -it glusterfs2 /bin/bash
    ```

14.  从 `glusterfs2` 容器内部，执行 gluster 命令获取对等状态，如图 3-62 所示。

    ![A429849_1_En_3_Fig62_HTML.jpg](img/A429849_1_En_3_Fig62_HTML.jpg)

    图 3-62. Gluster 对等状态

    ```
    gluster peer status
    ```

## 故障转移场景 2

包含 Jenkins 和 `glusterfs2` 的 `core-02` 机器关闭。Jenkins 被迁移到其他主机。

1.  要完全停止（关闭）`core-02` 主机，请执行以下命令，如图 3-63 所示。

    ![A429849_1_En_3_Fig63_HTML.jpg](img/A429849_1_En_3_Fig63_HTML.jpg)

    图 3-63. 关闭 `core-02` 机器

    ```
    vagrant halt core-02
    ```

2.  登录到 `core-01` 主机并运行 `fleectl` 命令以列出机器，如图 3-64 所示。

    ![A429849_1_En_3_Fig64_HTML.jpg](img/A429849_1_En_3_Fig64_HTML.jpg)

    图 3-64. 使用 `fleetctl` 命令列出机器

    ```
    fleetctl list-machines
    ```

3.  执行 `fleetctl list-units` 命令，你将看到 Jenkins 正在 `core-01` 上启动。起初可能会花费一些时间，因为 docker 正在下载 Jenkins 服务器镜像。参见图 3-65。

    ![A429849_1_En_3_Fig65_HTML.jpg](img/A429849_1_En_3_Fig65_HTML.jpg)

    图 3-65. 列出单元

4.  持续执行 `fleetctl list-units` 命令，直到你看到 Jenkins 单元处于活动状态并正在运行，如图 3-66 所示。

    ![A429849_1_En_3_Fig66_HTML.jpg](img/A429849_1_En_3_Fig66_HTML.jpg)

    图 3-66. 列出单元

5.  现在一切就绪后，访问 Jenkins 主服务器。

6.  你将看到登录界面，使用我们之前创建的管理员用户登录。

7.  这次点击 **选择要安装的插件** 选项。

8.  在下一个屏幕上，你将看到一个插件列表。已经安装的选项会被勾选。参见图 3-67。这再次证实了我们 `JENKINS_HOME` 目录中的数据是完好的。

    ![A429849_1_En_3_Fig67_HTML.jpg](img/A429849_1_En_3_Fig67_HTML.jpg)

    图 3-67. 安装插件

9.  选择选项 **无**，不选择任何插件。然后点击 **安装** 按钮，如图 3-68 所示。

    ![A429849_1_En_3_Fig68_HTML.jpg](img/A429849_1_En_3_Fig68_HTML.jpg)

    图 3-68. Jenkins 插件正在安装

## 总结

在本章中，我们了解了如何利用 CoreOS 的集群功能为 Jenkins 创建高可用性（HA）解决方案。我们还了解了 GlusterFS 在跨集群节点复制 `JENKINS_HOME` 数据方面的重要性。

下一章，我们将学习如何在 Docker 和 AWS 等云解决方案上设置 Jenkins 主节点。