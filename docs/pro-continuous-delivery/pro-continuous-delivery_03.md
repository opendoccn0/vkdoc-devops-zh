# 2. 使用 Pacemaker、Corosync 和 DRBD 搭建高可用 Jenkins 环境

在接下来的章节中，我们将使用 Pacemaker、Corosync 和 DRBD 构建一个高可用（HA）的 Jenkins 服务器。我们将从讨论高可用设计方案以及故障转移场景开始本章。接下来，我们将使用 Pacemaker、Corosync 和 DRBD 构建并启动 Jenkins 的高可用性设置。在本章结束时，我们将通过模拟故障转移场景来测试我们的高可用性设置。



## 为 Jenkins 设计高可用性方案

故障可能出现在硬件层面（机器关机/重启/死机）、应用服务器层面（应用服务器故障）或服务层面（服务无法启动或挂起）。高可用性（HA）可确保某项服务或一组服务持续可用，不出现任何中断。每个 HA 系统都具备故障转移机制。该机制确保当主系统出现故障时，主系统的控制权能转移到辅助系统（主系统的副本）。为了检测故障，每个 HA 设置都具备检查硬件和所服务应用程序健康状态的功能。

图 2-1 展示了一个典型的 HA 设置（主/备模式）。这是一个双节点 HA 设置，其中一个节点承担主角色，另一个作为辅助（备份）节点。用户通过固定的虚拟 IP 访问服务。如果主节点因某种原因宕机，或主节点上的服务发生故障，辅助节点将立即被激活（连同其服务一起），静态虚拟 IP 也会转移到辅助节点上。

![A429849_1_En_2_Fig1_HTML.jpg](img/A429849_1_En_2_Fig1_HTML.jpg)

图 2-1. 典型的主/备 HA 设置

由于用户使用静态虚拟 IP 访问 HA 服务，他们在切换过程中只会察觉到短暂的小故障。

### Jenkins 的 HA 设置

图 2-2 展示了我们的 Jenkins HA 设置应有的样貌。我们有两台 Ubuntu 机器，分别是 `node1` 和 `node2`。每台机器上都运行着 `Pacemaker`、`Corosync` 和 `DRBD`。这两个节点还都在 Apache Tomcat 服务器内运行着 Jenkins。

![A429849_1_En_2_Fig2_HTML.jpg](img/A429849_1_En_2_Fig2_HTML.jpg)

图 2-2. Jenkins HA 设置

无论是构建还是配置更改，Jenkins 服务器上发生的一切都存储在 Jenkins 主目录中。因此，使 Jenkins 主目录内的数据具有冗余性至关重要。我们为此目的使用 `DRBD`，因此在每个节点上都有一个额外的磁盘（`sdb`）。这些额外磁盘上有两个文件系统 `drbd1` 和 `drbd2`，分别运行在 `/dev/sdb1` 和 `/dev/sdb2` 分区上。这些磁盘通过 `DRBD` 保持同步。

Jenkins 服务器通过浮动 IP 可供外部世界访问。

### 故障转移场景

让我们了解一下我们的 HA 设置应如何应对故障。图 2-3 描述了一个故障转移场景，其中运行我们 Jenkins 服务器的 `node1` 机器发生故障或断开连接。在这种情况下，`Pacemaker`/`Corosync` 应检测到节点故障，并自动在辅助节点（即 `node2`）上启动 Jenkins 服务器以及浮动 IP。

![A429849_1_En_2_Fig3_HTML.jpg](img/A429849_1_En_2_Fig3_HTML.jpg)

图 2-3. 故障转移场景

## 为 Jenkins 创建 HA 集群

在接下来的部分中，我们将实现图 2-2 中讨论的 HA 设置设计。我们将使用 `Vagrant` 配合 Oracle VirtualBox 来创建两个节点（Ubuntu 16.04 机器）。一旦这些节点（`node1` 和 `node2`）就绪，我们将为其安装 Apache Tomcat 服务器和 Jenkins。之后，我们将安装并配置集群软件 `Pacemaker` 和 `Corosync`。

设置完成后，我们将为浮动 IP 和 Tomcat 创建集群资源。为使 Jenkins 服务器数据和 Tomcat 服务器数据持久化，我们将安装并配置 `DRBD`。随后，我们还将为 `DRBD` 设备和文件系统创建集群资源。

**注意**：在编写本章时，我选择了一台运行 Ubuntu 16.04 的机器来托管我们的双节点 HA 设置。不过，您也可以选择使用 Windows 7/8/10，不会出现任何问题。

为简单起见，我使用 `Vagrant` 配合 Oracle VirtualBox 来为我们的 HA 设置创建两个节点。然而，在实际环境中，您可以选择在两台裸金属机器上，或是在像 AWS 这样的云平台上创建这两个节点。

### 安装 Vagrant

请确保您以 root 用户身份或使用具有 root 权限（`sudo` 访问权）的账户执行以下步骤。

1. 打开终端，输入以下命令下载 `Vagrant`。或者，您也可以从 Vagrant 网站（图 2-4）下载最新的 `Vagrant` 包：[`https://www.vagrantup.com/downloads.html`](https://www.vagrantup.com/downloads.html)

   ![A429849_1_En_2_Fig4_HTML.jpg](img/A429849_1_En_2_Fig4_HTML.jpg)

   图 2-4. Vagrant 下载网页

   ```
   wget https://releases.hashicorp.com/vagrant/1.8.5/vagrant_1.8.5_x86_64.deb
   ```

   **注意**：请使用最新版本的 `Vagrant` 和 `VirtualBox`。将旧版本的 `Vagrant` 与新版本的 `VirtualBox` 搭配使用，或反之亦然，可能会导致在创建虚拟机（`node1` 和 `node2`）时出现问题。

2. 当下载完成后，您应在下载文件夹中看到一个 `.deb` 文件。

3. 切换到您下载 `Vagrant` 包的位置，并执行以下命令来安装 `Vagrant`。系统可能会提示您输入密码。

   ```
   sudo dpkg -i vagrant_1.8.5_x86_64.deb
   sudo apt-get install -f
   ```

4. 安装完成后，通过执行以下命令检查已安装的 `Vagrant` 版本。

   ```
   vagrant --version
   ```

5. 您应该会看到如图 2-5 所示的 `Vagrant` 版本信息。

   ![A429849_1_En_2_Fig5_HTML.jpg](img/A429849_1_En_2_Fig5_HTML.jpg)

   图 2-5. 检查 Vagrant 版本



### 安装 VirtualBox

Vagrant 需要 Oracle VirtualBox 来创建虚拟机。不过，它并不局限于 Oracle VirtualBox，你也可以使用 VMware 和 AWS。

**注意**

要配合 VMware 或 AWS 使用 Vagrant，请访问以下网页：[`https://www.vagrantup.com/docs/getting-started/providers.html`](https://www.vagrantup.com/docs/getting-started/providers.html)

按照以下步骤在你的机器上安装 Oracle VirtualBox。

1.  将以下一行内容添加到你的 `/etc/apt/sources.list` 文件中。

    ```
    deb http://download.virtualbox.org/virtualbox/debian xenial contrib
    ```

    **注意** 根据你的 Ubuntu 发行版，将 `'xenial'` 替换为 `'vivid'`、`'utopic'`、`'trusty'`、`'raring'`、`'quantal'`、`'precise'`、`'lucid'`、`'jessie'`、`'wheezy'` 或 `'squeeze'`。

2.  通过依次执行以下命令来下载并注册密钥。这些命令的输出如图 2-6 所示。

    ![A429849_1_En_2_Fig6_HTML.jpg](img/A429849_1_En_2_Fig6_HTML.jpg)

    图 2-6. 下载并注册 VirtualBox 密钥

    ```
    wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
    wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
    ```

3.  使用以下命令更新你的 `apt-get` 软件包索引。

    ```
    sudo apt-get update
    ```

4.  要安装 VirtualBox，请执行以下命令。

    ```
    sudo apt-get install virtualbox-5.1
    ```

5.  执行以下命令检查 VirtualBox 版本。该命令的输出如图 2-7 所示。

    ![A429849_1_En_2_Fig7_HTML.jpg](img/A429849_1_En_2_Fig7_HTML.jpg)

    图 2-7. 检查 VirtualBox 版本

    ```
    VBoxManage --version
    ```

**注意**

Ubuntu/Debian 用户可能需要安装 `dkms` 软件包，以确保在下次 `apt-get upgrade` 期间 Linux 内核版本发生变化时，VirtualBox 主机内核模块（`vboxdrv`、`vboxnetflt` 和 `vboxnetadp`）能够正确更新。对于 Debian，该软件包在 Lenny backports 以及 Squeeze 及更高版本的普通仓库中可用。可以通过 Synaptic 包管理器或以下命令安装 `dkms` 软件包：

```
sudo apt-get install dkms
```

#### 创建虚拟机

使用 Vagrant 创建虚拟机很简单。我们将使用一个简单的 `Vagrantfile` 来创建两个 Ubuntu 节点。

1.  在你的 `/home` 目录下创建一个名为 `vagrant-ubuntu` 的目录并进入该目录。

    ```
    mkdir vagrant-ubuntu
    cd vagrant-ubuntu
    ```

2.  使用以下命令下载 Ubuntu 的官方 vagrant box 镜像（`ubuntu/trusty64`）。这需要一些时间才能完成。

    ```
    sudo vagrant box add ubuntu/trusty64
    ```

3.  创建一个 `Vagrantfile`，操作如下。

    ```
    sudo nano Vagrantfile
    ```

4.  将以下代码粘贴到 `Vagrantfile` 中。

    ```
    # -*- mode: ruby -*-
    # vi: set ft=ruby :
    Vagrant.configure(2) do |config|
    config.vm.box = "ubuntu/trusty64"
    config.vm.define :node1 do |node1_config|
    node1_config.vm.host_name = "node1"
    node1_config.vm.network "private_network", ip:"172.17.8.104"
    node1_config.vm.provider :virtualbox do |vb|
    vb.customize ["modifyvm", :id, "--memory", "1024"]
    vb.customize ["modifyvm", :id, "--cpus", "1"]
    end
    end
    config.vm.define :node2 do |node2_config|
    node2_config.vm.host_name = "node2"
    node2_config.vm.network "private_network", ip:"172.17.8.105"
    node2_config.vm.provider :virtualbox do |vb|
    vb.customize ["modifyvm", :id, "--memory", "1024"]
    vb.customize ["modifyvm", :id, "--cpus", "1"]
    end
    end
    end
    ```

5.  我已将两个节点分别命名为 `node1` 和 `node2`，IP 地址分别为 `172.17.8.104` 和 `172.17.8.105`。但是，你可以自由选择 IP 地址。同样，你可以自由选择节点名称、CPU 数量和内存大小。
6.  键入 `Ctrl+x`，然后按 `Y` 保存并退出文件。

#### 启动虚拟机

启动虚拟机很简单。

1.  进入 `ubuntu-vagrant` 目录并运行 `vagrant up` 命令来启动虚拟机。

    ```
    cd ubuntu-vagrant
    vagrant up
    ```

2.  `vagrant up` 命令应能无错误执行。
3.  要检查虚拟机的状态，请执行命令 `vagrant status`。该命令的输出如图 2-8 所示。

    ![A429849_1_En_2_Fig8_HTML.jpg](img/A429849_1_En_2_Fig8_HTML.jpg)

    图 2-8. 列出正在运行的虚拟机

4.  要登录到其中任意一台虚拟机（比如 `node1`），请使用 `vagrant ssh` 命令，如图 2-9 所示。

    ![A429849_1_En_2_Fig9_HTML.jpg](img/A429849_1_En_2_Fig9_HTML.jpg)

    图 2-9. 登录到 `node1`

    ```
    vagrant ssh node1 -- -A
    ```

5.  要查看 `node1` 的 IP 地址，请执行 `ip route` 命令。注意图 2-10 中高亮显示的 IP 地址，那就是我们 `node1` 机器的 IP。

    ![A429849_1_En_2_Fig10_HTML.jpg](img/A429849_1_En_2_Fig10_HTML.jpg)

    图 2-10. 获取 `node1` 的 IP 地址

6.  打开另一个终端，使用 `vagrant ssh` 命令登录到 `node2`。

    ```
    vagrant ssh node2 -- -A
    ```

7.  要查看 `node2` 的 IP 地址，请执行 `ip route` 命令。注意图 2-11 中高亮显示的 IP 地址。那就是我们 `node2` 机器的 IP。

    ![A429849_1_En_2_Fig11_HTML.jpg](img/A429849_1_En_2_Fig11_HTML.jpg)

    图 2-11. 获取 `node2` 的 IP 地址

### 配置 `node1` 与 `node2` 之间的通信

现在我们已经完成了 HA 节点机器的创建。让我们配置它们，使它们能够相互通信。

1.  执行 `ping` 命令检查 `node1` 和 `node2` 是否能互相 ping 通。图 2-12 显示了从 `node1` ping 到 `node2` 的测试。

    ![A429849_1_En_2_Fig12_HTML.jpg](img/A429849_1_En_2_Fig12_HTML.jpg)

    图 2-12. Ping 测试

2.  重复上一步，从 `node2` ping `node1`。
3.  现在检查机器（`node1` 和 `node2`）是否可以使用其主机名进行通信。如果你有 DNS 服务器，请为这两台机器添加额外条目。否则，你需要在两个节点上将机器的主机名添加到 `/etc/hosts` 文件中。图 2-13 描述了 `node1` 上我的 `/etc/hosts` 文件的内容。

    ![A429849_1_En_2_Fig13_HTML.jpg](img/A429849_1_En_2_Fig13_HTML.jpg)

    图 2-13. 列出 `node1` 上 `/etc/hosts` 文件的内容

4.  打开 `/etc/hosts` 文件并添加以下条目。

    ```
    172.17.8.104    node1   node1
    172.17.8.105    node2   node2
    ```

5.  最终 `node1` 上的 `/etc/hosts` 文件应该如图 2-14 所示。

    ![A429849_1_En_2_Fig14_HTML.jpg](img/A429849_1_En_2_Fig14_HTML.jpg)

    图 2-14. 更新后 `node1` 上 `/etc/hosts` 文件的内容

6.  类似地，通过添加步骤 3 中提到的相同行来修改 `node2` 上的 `/etc/hosts` 文件。最终，`node2` 上的 `/etc/hosts` 文件应该如图 2-15 所示。

    ![A429849_1_En_2_Fig15_HTML.jpg](img/A429849_1_En_2_Fig15_HTML.jpg)

    图 2-15. 更新后 `node2` 上 `/etc/hosts` 文件的内容

7.  现在检查 `node1` 和 `node2` 是否能够使用其主机名进行通信。图 2-16 是从 `node1` ping 到 `node2` 的测试结果。

    ![A429849_1_En_2_Fig16_HTML.jpg](img/A429849_1_En_2_Fig16_HTML.jpg)

    图 2-16. 使用主机名进行 Ping 测试

8.  重复上一步，从 `node2` ping `node1`。



#### 配置 SSH 密钥

SSH 是一种便捷且安全的远程复制文件和执行命令的方式。我们将创建一个无密码的密钥（使用 `-N` 选项）。

1.  在 `node1` 节点上，使用以下命令创建一个新密钥。命令的输出如图 2-17 所示。

    ![A429849_1_En_2_Fig17_HTML.jpg](img/A429849_1_En_2_Fig17_HTML.jpg)

    图 2-17. 生成 SSH 密钥

    ```
    ssh-keygen -t dsa -f ∼/.ssh/id_dsa -N ""
    ```

2.  使用以下命令将密钥复制到授权密钥文件夹。

    ```
    cp ∼/.ssh/id_dsa.pub ∼/.ssh/authorized_keys
    ```

3.  使用以下命令在其他节点上安装密钥。命令的输出如图 2-18 所示。

    ![A429849_1_En_2_Fig18_HTML.jpg](img/A429849_1_En_2_Fig18_HTML.jpg)

    图 2-18. 使用 `scp` 命令从 `node1` 在 `node2` 上安装密钥

    ```
    scp -r ∼/.ssh node2:
    ```

4.  测试你现在可以从 `node1` 远程在 `node2` 上执行命令，而无需输入密码。如图 2-19 所示。

    ![A429849_1_En_2_Fig19_HTML.jpg](img/A429849_1_En_2_Fig19_HTML.jpg)

    图 2-19. 使用 SSH 从 `node1` 在 `node2` 上执行命令

#### 配置时区

为使我们的高可用（HA）设置正常工作，两个节点处于同一时区非常重要。

1.  在两个节点（`node1` 和 `node2`）上，使用以下命令打开时区选择器。

    ```
    sudo dpkg-reconfigure tzdata
    ```

2.  系统将呈现一个选项列表供你选择。请按照屏幕上的指示操作。例如，我选择了 `Asia/Kolkata`，如图 2-20 所示。

    ![A429849_1_En_2_Fig20_HTML.jpg](img/A429849_1_En_2_Fig20_HTML.jpg)

    图 2-20. 设置时区

3.  然后使用以下命令安装 `ntp` 软件包。`ntp` 用于通过网络同步时钟。

    ```
    sudo apt-get -y install ntp
    ```

#### 配置防火墙

Corosync 使用 UDP 传输，端口范围为 5404 至 5406。如果你正在运行防火墙，请确保允许服务器之间在这些端口上进行通信。在两个节点（`node1` 和 `node2`）上执行以下命令。

```
sudo iptables -A INPUT  -i eth1 -p udp -m multiport --dports 5404,5405,5406 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A OUTPUT  -o eth1 -p udp -m multiport --sports 5404,5405,5406 -m conntrack --ctstate ESTABLISHED -j ACCEPT
```

##### 安装 Apache Tomcat 服务器

在本节中，我们将在两个节点（`node1` 和 `node2`）上安装 Tomcat 8。开始之前，请确保你以 root 用户或具有 `sudo` 权限的非 root 用户身份登录。

> **注意：** 请在这两个节点（`node1` 和 `node2`）上执行以下各节中提到的步骤。

##### 安装 Java

Tomcat 需要在服务器上安装 Java。

1.  使用以下命令更新你的 `apt-get` 软件包索引。

    ```
    sudo apt-get update
    ```

2.  然后使用以下命令安装 Java 开发工具包（JDK）软件包。

    ```
    sudo apt-get install default-jdk
    ```

##### 创建 Tomcat 用户

出于安全目的，Tomcat 应以非特权用户身份运行。我们将创建一个新的用户和组来运行 Tomcat 服务。

1.  首先，使用以下命令创建一个新的 `tomcat` 组。

    ```
    sudo groupadd tomcat
    ```

2.  现在，使用以下命令创建一个新的 `tomcat` 用户。

    ```
    sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
    ```

> **注意：** `-s /bin/false` 用于禁止任何人登录该账户。`-d /opt/tomcat` 用作我们将安装 Tomcat 的位置。

##### 安装 Apache Tomcat 服务器

1.  从 Apache Tomcat 网站查找 Tomcat 8 的最新版本：[`tomcat.apache.org/`](https://tomcat.apache.org/)，并获取 `tar.gz` 的链接地址，如图 2-21 所示。

    ![A429849_1_En_2_Fig21_HTML.jpg](img/A429849_1_En_2_Fig21_HTML.jpg)

    图 2-21. 获取 `tar.gz` 链接地址

2.  切换到服务器上的 `/tmp` 目录。这是下载临时文件的好地方。

    ```
    cd /tmp
    ```

3.  使用 `wget` 下载你从 Tomcat 网站复制的链接。

    ```
    wget http://redrockdigimark.com/apachemirror/tomcat/tomcat-8/v8.5.5/bin/apache-tomcat-8.5.5.tar.gz
    ```

4.  我们将把 Tomcat 安装在 `/opt/tomcat` 目录下。创建该目录，然后使用以下命令将存档解压到该目录。

    ```
    sudo mkdir /opt/tomcat
    sudo tar xzvf apache-tomcat-8*tar.gz -C /opt/tomcat --strip-components=1
    ```

> **注意：** 我使用的是 Apache Tomcat 8.5.5。但你可以使用任何可用的后续稳定版本。为了安装 Jenkins，Apache Tomcat Server 5.0 或更高版本就足够了。

##### 更新权限

我们设置的 `tomcat` 用户需要对 Tomcat 安装目录拥有访问权限。

1.  切换到我们解压 Tomcat 安装文件的目录。

    ```
    cd /opt/tomcat
    ```

2.  将整个安装目录的所有权授予 `tomcat` 组。

    ```
    sudo chgrp -R tomcat /opt/tomcat
    ```

3.  接下来，授予 `tomcat` 组对 `conf` 目录及其所有内容的读取权限，以及对该目录本身的执行权限。

    ```
    sudo chmod -R g+r conf
    sudo chmod g+x conf
    ```

4.  将 `webapps`、`work`、`temp` 和 `logs` 目录的所有者设为 `tomcat` 用户。

    ```
    sudo chown -R tomcat webapps/ work/ temp/ logs/
    ```

##### 调整防火墙并测试 Tomcat 服务器

在启动 Tomcat 之前，我们需要调整防火墙以允许请求到达该服务。Tomcat 使用端口 8080 接受请求。

1.  通过输入以下命令允许对该端口的流量。

    ```
    sudo ufw allow 8080
    ```

2.  现在运行 `startup.sh` 脚本来启动 Tomcat。它位于 `/opt/tomcat/bin` 目录下。

    ```
    cd /opt/tomcat/bin
    ./startup.sh
    ```

3.  现在你可以通过以下地址在两个节点上访问默认的 Tomcat 仪表板：`node1` 使用 `http://172.17.8.104:8080`，`node2` 使用 `http://172.17.8.105:8080`。

4.  你将能够在两个节点上看到默认的 Tomcat 仪表板。但是，如果你点击 Manager App 的链接，访问将被拒绝。



## 配置 Tomcat Web 管理界面

要使用 Tomcat 自带的 manager 管理 Web 应用，我们需要为 Tomcat 服务器添加一个登录账号。

1. 如果 Tomcat 正在运行，首先使用 `/opt/tomcat/bin` 目录下的 `shutdown.sh` 脚本将其关闭。

    ```
    cd /opt/tomcat/bin
    ./shutdown.sh
    ```

2. 打开 `tomcat-users.xml` 文件进行编辑。

    ```
    sudo nano /opt/tomcat/conf/tomcat-users.xml
    ```

3. 打开文件后，删除 `<tomcat-users> </tomcat-users>` 标签之间的所有内容。
4. 现在，添加一个能够访问 `manager-gui` 和 `admin-gui`（Tomcat 自带的 Web 应用）的用户。你可以像下面这样定义一个用户来实现。
5. 输入 `Ctrl+x`，然后按 `Y` 保存并退出文件。默认情况下，较新版本的 Tomcat 会限制从 Tomcat 服务器外部发起的连接到 Manager 和 Host Manager 应用。由于我们要从远程机器（非 Tomcat 服务器的其他机器）访问 Tomcat 仪表板页面，你可能需要移除或修改此限制。要更改这些应用的 IP 地址限制，请逐一打开 `context.xml` 文件。
6. 对于 Manager 应用，执行以下操作：

    ```
    sudo nano /opt/tomcat/webapps/manager/META-INF/context.xml
    ```

7. 对于 Host Manager 应用，执行以下操作：

    ```
    sudo nano /opt/tomcat/webapps/host-manager/META-INF/context.xml
    ```

8. 在这些文件中，注释掉（禁用）IP 地址限制以允许来自任何地方的连接。

    ```
    -->
    ```

9. 或者，如果你只想允许来自特定 IP 地址或 IP 地址集的连接，你可以将自己的 IP 地址添加到列表中。下面是一个允许从 `172.17.8.101` IP 地址访问 Tomcat 仪表板的示例。
10. 输入 `Ctrl+x`，然后按 `Y` 保存并退出文件。
11. 执行 `startup.sh` 脚本来启动 Tomcat。

    ```
    cd /opt/tomcat/bin
    ./startup.sh
    ```

12. 使用 URL 再次在 Web 浏览器中访问 Web 管理界面：对于节点 1，访问 `http://172.17.8.104:8080`；对于节点 2，访问 `http://172.17.8.105:8080`。

### 在 Apache Tomcat 服务器上将 Jenkins 安装为服务

在 Apache Tomcat 服务器上将 Jenkins 安装为服务很简单。你可以选择将 Jenkins 与 Apache Tomcat 服务器上已有的其他服务一起使用，也可以将 Apache 服务器专门用于 Jenkins。

注意：请在两个节点（node1 和 node2）上执行以下部分中提到的步骤。

1. 前往主节点（node1）并切换到 `/tmp` 目录。

    ```
    cd /tmp
    ```

2. 使用 `wget` 命令下载 `jenkins.war` 文件。

    ```
    sudo wget http://mirrors.jenkins-ci.org/war-stable/latest/jenkins.war
    ```

    注意：以下是下载 Jenkins 的链接：
    - 最新 LTS 版本：`http://mirrors.jenkins-ci.org/war-stable/latest/jenkins.war`
    - 最新每周版本：`http://mirrors.jenkins-ci.org/war/latest/jenkins.war`

3. 或者，你也可以从 Jenkins 网站下载 `jenkins.war`，如图 2-22 所示。

    ![A429849_1_En_2_Fig22_HTML.jpg](img/A429849_1_En_2_Fig22_HTML.jpg)

    图 2-22. Jenkins 下载页面

4. 点击 Download Jenkins 按钮后，你将看到下载 LTS 版本和每周版本的选项。
5. 点击 `2.19.1.war` 链接，选择 LTS 版本。如图 2-23 所示，不要点击下拉菜单。点击下拉按钮会提供适用于各种操作系统的独立软件包。

    ![A429849_1_En_2_Fig23_HTML.jpg](img/A429849_1_En_2_Fig23_HTML.jpg)

    图 2-23. 下载最新的 LTS 版本

### 在 Apache Tomcat 服务器上将 Jenkins 与其他服务一起安装（不推荐）

如果组织不希望为 Jenkins Master 单独设置一台服务器，可以采用当前方法。但是，如果他们希望将其与 Apache Tomcat 服务器上已经运行的其他服务一起托管，该怎么办呢？

1. 只需将下载的 `jenkins.war` 文件从 `/tmp` 文件夹移动到 Apache Tomcat 服务器安装目录下的 `webapps` 文件夹中。在我们的案例中，该目录是 `/opt/tomcat/webapps`。

    ```
    sudo cp /tmp/jenkins.war /opt/tomcat/webapps/
    ```

2. 你会注意到，一旦将 `jenkins.war` 包移动到 `webapps` 文件夹（假设 Tomcat 服务器正在运行），就会自动创建一个名为 `jenkins` 的文件夹。见图 2-24。

    ![A429849_1_En_2_Fig24_HTML.jpg](img/A429849_1_En_2_Fig24_HTML.jpg)

    图 2-24. 列出 `webapps` 目录的内容

3. 这样就完成了。通过这种方式，你可以使用 URL `http://172.17.8.104:8080/jenkins` 访问在 node1 上运行的 Jenkins。

### 在 Apache Tomcat 服务器上单独安装 Jenkins（推荐）

另一方面，如果你选择将 Apache Tomcat 服务器专门用于 Jenkins，请遵循以下步骤：

1. 使用 `move` 命令将下载的 `jenkins.war` 包重命名为 `ROOT.war`。

    ```
    move /tmp/jenkins.war /tmp/ROOT.war
    ```

2. 接下来，使用 `rm -r` 命令删除 `webapps` 文件夹中的 `ROOT` 目录。

    ```
    sudo rm -r /opt/tomcat/webapps/ROOT
    ```

3. 现在，使用 `move` 命令将 `ROOT.war`（已重命名）包移动到 `webapps` 文件夹。

    ```
    sudo move /tmp/ROOT.war /opt/tomcat/webapps/
    ```

4. 通过这种方式，你可以使用 URL `http://172.17.8.104:8080/` 访问在 node1 上运行的 Jenkins，无需任何额外路径。显然，Apache 服务器现在变成了 Jenkins 服务器。

注意：始终建议为 Jenkins 单独使用一个专用的 Web 服务器。

删除 `webapps` 文件夹中的内容（只保留 `ROOT` 目录和 `ROOT.war`），然后将 `jenkins.war` 文件移动到 `webapps` 文件夹，这也足以将 Apache Tomcat 服务器专门用于 Jenkins。只有当你想要将 `http://localhost:8080/` 作为 Jenkins 的标准 URL 时，才需要将 `jenkins.war` 重命名为 `ROOT.war` 然后移动到 `webapps` 文件夹的步骤。

## 设置 Jenkins 主目录路径

在开始使用 Jenkins 之前，还有一件重要的事情需要配置，那就是 `JENKINS_HOME` 路径。这是所有 Jenkins 配置、日志和构建产物的存储位置。你在 Jenkins 仪表板上创建和配置的所有内容都存储在这里。

在我们的案例中，默认情况下 `JENKINS_HOME` 被设置为 `/root/.jenkins/`。我们需要将其设置为更易于访问的位置，比如 `/opt/jenkins/`。

1. 确保停止 Apache Tomcat 服务器。
2. 打开 `/opt/tomcat/conf/context.xml` 文件进行编辑。

    ```
    sudo nano /opt/tomcat/conf/context.xml
    ```

3. 在 `<Context></Context>` 之间添加以下行。
4. 输入 `Ctrl+x`，然后按 `Y` 保存并退出文件。
5. 现在启动 Apache Tomcat 服务器。
6. 现在，根据你的配置，你将能够使用以下地址访问在 node1 上运行的 Jenkins：`https://172.17.8.104:8080/jenkins` 或 `https://172.17.8.104:8080/`。图 2-25 和图 2-26 分别显示了 node1 和 node2 上的 Jenkins 启动页面。

    ![A429849_1_En_2_Fig26_HTML.jpg](img/A429849_1_En_2_Fig26_HTML.jpg)

    图 2-26. 在 node2 上运行的 Jenkins

    ![A429849_1_En_2_Fig25_HTML.jpg](img/A429849_1_En_2_Fig25_HTML.jpg)

    图 2-25. 在 node1 上运行的 Jenkins

7. 现在，关闭两个节点（node1 和 node2）上的 Apache Tomcat 服务器。



### 安装集群软件

1.  在两个节点（`node1` 和 `node2`）上，使用 `apt-get` 命令安装 Corosync 和 Pacemaker。

    ```
    sudo apt-get install pacemaker
    ```

**注意：** Corosync 会作为 Pacemaker 软件包的依赖项自动安装。

请按照以下章节中的步骤，在两个节点（`node1` 和 `node2`）上执行操作。

### 配置 Corosync

Corosync 和 Pacemaker 现已安装，但需要进行配置。必须配置 Corosync，以便我们的服务器能够以集群方式运行。

**注意：** 请按照以下章节中的步骤在两个节点（`node1` 和 `node2`）上执行操作，但“创建集群授权密钥”小节除外，该步骤仅在 `node1` 上执行。

#### 创建集群授权密钥

为允许节点（`node1` 和 `node2`）加入集群，Corosync 要求每个节点都拥有一个相同的集群授权密钥。

1.  在 `node1` 上，安装 `haveged` 软件包。该软件包允许我们轻松增加服务器上的熵值，这是 `corosync-keygen` 脚本所必需的。

    ```
    sudo apt-get install haveged
    ```

2.  在 `node1` 上，运行 `corosync-keygen` 脚本。这将生成一个 128 字节的集群授权密钥，并将其写入 `/etc/corosync/authkey`。如图 2-27 所示。

    ![A429849_1_En_2_Fig27_HTML.jpg](img/A429849_1_En_2_Fig27_HTML.jpg)

    **图 2-27.** 生成 128 字节的集群授权密钥

    ```
    sudo corosync-keygen
    ```

3.  现在已不再需要 `haveged` 软件包，让我们从 `node1` 上将其移除。

    ```
    sudo apt-get remove --purge haveged
    sudo apt-get clean
    ```

4.  从 `node1` 使用以下命令将 `authkey` 复制到 `node2`。

    ```
    sudo scp /etc/corosync/authkey vagrant@node2:/tmp
    ```

5.  现在从 `node1` SSH 登录到 `node2`，并执行以下命令。

    ```
    sudo mv /tmp/authkey /etc/corosync
    sudo chown root: /etc/corosync/authkey
    sudo chmod 400 /etc/corosync/authkey
    ```

6.  现在，两个节点在 `/etc/corosync/authkey` 文件中应拥有相同的授权密钥。

#### 配置 Corosync 集群

为了使我们所需的集群启动并运行，必须进行以下设置。

1.  在两个节点（`node1` 和 `node2`）上，打开 `corosync.conf` 文件进行编辑。

    ```
    sudo nano /etc/corosync/corosync.conf
    ```

2.  将 `corosync.conf` 的内容替换为以下代码。请确保相应地更改高亮显示的代码。

    ```
    # Please read the openais.conf.5 manual page
    totem {
    version: 2
    cluster_name: HA cluster for Jenkins
    transport: udpu
    # How long before declaring a token lost (ms)
    token: 3000
    # How many token retransmits before forming a new configuration
    token_retransmits_before_loss_const: 10
    # How long to wait for join messages in the membership protocol (ms)
    join: 60
    # How long to wait for consensus to be achieved before starting a new round of membership configuration (ms)
    consensus: 3600
    # Turn off the virtual synchrony filter
    vsftype: none
    # Number of messages that may be sent by one processor on receipt of the token
    max_messages: 20
    # Limit generated nodeids to 31-bits (positive signed integers)
    clear_node_high_bit: yes
    # Disable encryption
    secauth: off
    # How many threads to use for encryption/decryption
    threads: 0
    # Optionally assign a fixed node id (integer)
    # nodeid: 1234
    # This specifies the mode of redundant ring, which may be none, active, or passive.
    rrp_mode: none
    interface {
    # The following values need to be set based on your environment
    ringnumber: 0
    bindnetaddr: 172.17.8.104
    mcastaddr: 226.94.1.1
    mcastport: 5405
    }
    }
    amf {
    mode: disabled
    }
    quorum {
    # Quorum for the Pacemaker Cluster Resource Manager
    provider: corosync_votequorum
    expected_votes: 1
    }
    aisexec {
    user:   root
    group:  root
    }
    nodelist {
    node {
    ring0_addr: 172.17.8.104
    name: primary
    nodeid: 1
    }
    node {
    ring0_addr: 172.17.8.105
    name: secondary
    nodeid: 2
    }
    }
    logging {
    fileline: off
    to_stderr: yes
    to_logfile: yes
    logfile: /var/log/corosync/corosync.log
    to_syslog: yes
    syslog_facility: daemon
    debug: off
    timestamp: on
    logger_subsys {
    subsys: AMF
    debug: off
    tags: enter|leave|trace1|trace2|trace3|trace4|trace6
    }
    }
    ```

3.  `totem` 部分定义了集群成员之间应如何通信。在我们的设置中，重要的设置包括 `transport: udpu`（指定单播模式），以及 `node1` 的 `bindnetaddr: 172.17.8.104` 和 `node2` 的 `bindnetaddr: 172.17.8.105`（指定 Corosync 应绑定的网络地址）。

4.  `quorum` 部分定义了这是一个双节点集群，因此只需要一个节点即可达到法定人数（`expected_votes: 1`）。此设置将允许我们的双节点集群选举一个协调器 (DC)，该协调器是在任何给定时间控制集群的节点。

5.  `nodelist` 部分定义了集群中的节点以及如何访问每个节点。在此处，我们配置了主节点和辅助节点，并指定可以通过它们各自的私有 IP 地址进行访问。

6.  `logging` 部分定义了 Corosync 日志应写入 `/var/log/corosync/corosync.log`。您可以根据需要更改此路径（目录）为任何位置。

7.  输入 `Ctrl+x`，然后输入 `Y` 以保存并退出文件。

8.  在两个节点（`node1` 和 `node2`）上，在 Corosync 服务目录中创建 `pcmk` 文件。

    ```
    sudo nano /etc/corosync/service.d/pcmk
    ```

9.  然后将 Pacemaker 服务添加到文件中，如下所示。

    ```
    service {
    name: pacemaker
    ver: 1
    }
    ```

10.  输入 `Ctrl+x`，然后输入 `Y` 以保存并退出文件。

11.  默认情况下，Corosync 服务是禁用的。在两个节点（`node1` 和 `node2`）上，通过编辑 `/etc/default/corosync` 文件来启用 Corosync 服务。

    ```
    sudo nano /etc/default/corosync
    ```

12.  在文件内部，将 `START` 的值更改为 `yes`。注意此项区分大小写。

    ```
    START=yes
    ```

13.  输入 `Ctrl+x`，然后输入 `Y` 以保存并退出文件。

14.  现在我们可以启动 Corosync 服务。在两个节点上，使用以下命令启动 Corosync。您应该会得到类似于图 2-28 所示的输出。

    ![A429849_1_En_2_Fig28_HTML.jpg](img/A429849_1_En_2_Fig28_HTML.jpg)

    **图 2-28.** 启动 Corosync 服务

    ```
    sudo service corosync start
    ```

15.  一旦 Corosync 在两个节点上运行，它们应该会组成集群。我们可以通过运行以下命令来验证这一点。响应应类似于图 2-29。

    ![A429849_1_En_2_Fig29_HTML.jpg](img/A429849_1_En_2_Fig29_HTML.jpg)

    **图 2-29.** 验证 Corosync 集群成员

    ```
    sudo corosync-cmapctl | grep members
    ```

16.  如果未列出成员，请使用以下命令重启 Corosync。

    ```
    sudo service corosync restart
    ```



### 启动和配置 Pacemaker

Pacemaker 现已准备就绪，可以启动。Pacemaker 服务需要 Corosync 处于运行状态，而 Corosync 默认是禁用的。

1.  在两个节点上，使用以下命令启用 Pacemaker，使其在系统启动时运行。

    ```
    sudo update-rc.d pacemaker defaults 20 01
    ```

2.  我们将 Pacemaker 的启动优先级设置为 20。指定一个高于 Corosync（默认为 19）的启动优先级非常重要，这样可以确保 Pacemaker 在 Corosync 之后启动。
3.  如图 2-30 所示，使用以下命令启动 Pacemaker。

    ![A429849_1_En_2_Fig30_HTML.jpg](img/A429849_1_En_2_Fig30_HTML.jpg)

    图 2-30. 启动 Pacemaker 服务

    ```
    sudo service pacemaker start
    ```

4.  要检查 Pacemaker 版本，请执行以下命令，如图 2-31 所示。

    ![A429849_1_En_2_Fig31_HTML.jpg](img/A429849_1_En_2_Fig31_HTML.jpg)

    图 2-31. 获取 Pacemaker 版本

    ```
    pacemakerd --version
    ```

5.  要与 Pacemaker 交互，我们将使用 `crm` 工具。使用以下命令检查集群状态。查看命令输出，如图 2-32 所示。

    ![A429849_1_En_2_Fig32_HTML.jpg](img/A429849_1_En_2_Fig32_HTML.jpg)

    图 2-32. `crm status`

    ```
    sudo crm status
    ```

    **注意：** 要获取有关 `crm` 命令的更多信息，请访问以下链接：[`http://crmsh.nongnu.org/crm.8.html`](http://crmsh.nongnu.org/crm.8.html)。所有 `crm` 命令都可以从任一节点运行，因为它会自动在所有成员节点之间同步所有与集群相关的更改。在上面的输出中，请注意当前 DC（指定协调器）的值。它应该被设置为 primary（主节点，1）或 secondary（备用节点，2）。当前有 2 个节点和 0 个资源。两个节点都已在线。
6.  您还可以使用 `crm_mon` 工具实时获取每个节点的状态更新以及每个资源的运行位置。

    ```
    sudo crm_mon
    ```

7.  此命令的输出与 `crm status` 的输出看起来完全相同，只是它会持续运行。
8.  如果要退出，请按 `Ctrl-C`。

### 配置集群属性

1.  对于双节点集群，我们不需要启用 STONITH。执行以下命令以禁用 STONITH。

    ```
    sudo crm configure property stonith-enabled=false
    ```

    **注意：** STONITH 用于移除故障节点——因为我们正在搭建一个双节点集群，所以不需要它。
2.  我们还希望禁用日志中与仲裁相关的消息。为此，请执行以下命令。同样，此设置仅适用于双节点集群。

    ```
    sudo crm configure property no-quorum-policy=ignore
    ```

3.  要验证您的 Pacemaker 配置，请运行以下命令。

    ![A429849_1_En_2_Fig33_HTML.jpg](img/A429849_1_En_2_Fig33_HTML.jpg)

    图 2-33. 集群配置

    ```
    sudo crm configure show
    ```

图 2-33 展示了您所有活跃的 Pacemaker 设置。目前，这仅会包含两个节点，以及您刚刚设置的 STONITH 和仲裁属性。

### 创建浮动 IP 资源代理

Pacemaker 和 Corosync 已运行并配置完毕；现在我们需要添加资源供其管理。资源是集群负责使其高可用的服务。在 Pacemaker 中，添加资源需要使用资源代理。资源代理充当被管理服务的接口。Pacemaker 为常见服务附带了几个资源代理，并允许添加自定义资源代理。

**注意：** 要获取可用资源代理列表，请访问链接：[`http://www.linux-ha.org/wiki/Resource_Agents`](http://www.linux-ha.org/wiki/Resource_Agents)

在我们的设置中，我们希望确保由主、备 Tomcat 服务器提供的服务在主动/被动设置中具有高可用性，这意味着我们需要一种方法来确保我们的浮动 IP 始终指向可用的服务器。

我们的第一个资源将是一个唯一的 IP 地址，集群可以将其放在任一节点（node1 和 node2）上。无论集群服务运行在何处，最终用户都需要一个一致的地址来联系它们。我们将选择 `172.17.8.200` 作为浮动地址，将其命名为 `ClusterIP`，并告诉集群每 30 秒检查一次它是否正在运行。

1.  为此，请执行以下命令。

    ```
    sudo crm configure primitive ClusterIP ocf:heartbeat:IPaddr2 params ip=172.17.8.200 cidr_netmask=32 op monitor interval=30s
    ```

    **注意：** `ocf:heartbeat:IPaddr2` 是 `ClusterIP` 的资源代理。
2.  使用 `crm status` 命令检查集群状态，您应该会看到 `ClusterIP` 资源已在您的一个节点上启动。如图 2-34 所示。

    ![A429849_1_En_2_Fig34_HTML.jpg](img/A429849_1_En_2_Fig34_HTML.jpg)

    图 2-34. `ClusterIP` 资源在其中一个节点上运行

### 创建 Tomcat 资源代理

类似地，我们需要创建一个 Tomcat 资源代理，用于启动、停止和监控我们的 Apache Tomcat 服务器（Jenkins 服务）。

1.  使用以下命令获取 Java 主目录路径，如图 2-35 所示：

    ![A429849_1_En_2_Fig35_HTML.jpg](img/A429849_1_En_2_Fig35_HTML.jpg)

    图 2-35. 获取 Java 主目录路径

    ```
    sudo update-java-alternatives -l
    ```

2.  确保 tomcat 未运行。
3.  执行以下命令以创建 tomcat 资源。

    ```
    sudo crm configure primitive ApacheTomcat ocf:heartbeat:tomcat params java_home="/usr/lib/jvm/java-1.7.0-openjdk-amd64/jre" catalina_home="/opt/tomcat" op start timeout=60s op stop timeout=120s op status timeout=60s interval=30s op monitor timeout=30s interval=10s
    ```

    **注意：** `java_home` 应设置为 Java 的安装路径。 `catalina_home` 是 Tomcat 的安装目录。 `op`（操作）值极其重要；如果未能设置它们可能导致失败。 `ocf:heartbeat:tomcat` 是 `ApacheTomcat` 的资源代理。
4.  使用 `crm status` 命令检查集群状态。您应该会看到 `ApacheTomcat` 资源已在您的一个节点上启动，如图 2-36 所示。

    ![A429849_1_En_2_Fig36_HTML.jpg](img/A429849_1_En_2_Fig36_HTML.jpg)

    图 2-36. `ApacheTomcat` 资源在其中一个节点上运行

**注意：** 请注意，`ApacheTomcat` 资源与我们 `ClusterIP` 资源不在同一个节点上运行。

### 确保 ClusterIP 和 Apache Tomcat 在同一个节点上运行

现在，我们需要告诉集群在运行 `ClusterIP` 的主机上运行 Apache Tomcat。为此，我们将使用一个共置约束。共置约束的重要部分通过使用 INFINITY 分数来指示。INFINITY 分数意味着如果 `ClusterIP` 在任何地方都未处于活动状态，则 `ApacheTomcat` 将不被允许运行。

1.  要为 `ApacheTomcat` 和 `ClusterIP` 创建共置约束，请执行以下命令。

    ```
    sudo crm configure colocation ApacheTomcat-with-ClusterIP INFINITY: ApacheTomcat ClusterIP
    ```

2.  使用 `crm status` 命令检查集群状态。您应该会看到 `ApacheTomcat` 资源现在运行在主节点（node1）上。参见图 2-37。

    ![A429849_1_En_2_Fig37_HTML.jpg](img/A429849_1_En_2_Fig37_HTML.jpg)

    图 2-37. Apache Tomcat 与 `ClusterIP` 一起在主节点上运行



### 确保 ClusterIP 在 Apache Tomcat 之前启动

我们需要确保 `ClusterIP` 和 Apache Tomcat 不仅运行在同一节点上，而且 `ClusterIP` 要在 Apache Tomcat 之前启动。**协同定位约束**只能确保资源在同一个节点上运行，但无法保证它们启动和停止的顺序。

为了实现顺序控制，我们将使用**顺序约束**。默认情况下，所有顺序约束都是强制性的，这意味着 `ClusterIP` 的恢复也会触发 Apache Tomcat 的恢复。

1.  要创建顺序约束，请执行以下命令。

    ```
    sudo crm configure order ApacheTomcat-after-ClusterIP mandatory: ClusterIP ApacheTomcat
    ```

### 使用 DRBD 复制 Jenkins 主目录

在主节点发生故障时，运行在 node1 上的 Jenkins Server 将在备用节点（node2）上启动。在这种情况下，我们还需要确保 node2 上的 Jenkins Server 能够访问由 node1 上运行的 Jenkins Server 创建和使用的相同配置和数据（Jenkins 主目录内容）。为此，我们可以选择使用 NAS（网络附加存储），或者选择一种可靠且经济高效的解决方案——DRBD。

#### 安装 DRBD 软件包

1.  执行以下命令安装 DRBD。请在两台节点上均执行此操作。

    ```
    sudo apt install drbd8-utils
    ```

#### 准备分区

设置 DRBD 的第一步是准备要用作 DRBD 设备的分区。我们假设两台节点（node1 和 node2）上都有一个大小相同的额外磁盘（`sdb`）。我们将为 DRBD 设备（`drbd1` 和 `drbd2`）各创建一个 20 GB 的分区表（`sdb1` 和 `sdb2`）。

1.  使用以下命令列出您拥有的磁盘。图 2-38 展示了 node1 上的额外磁盘（`sdb`）。

![A429849_1_En_2_Fig38_HTML.jpg](img/A429849_1_En_2_Fig38_HTML.jpg)

图 2-38. 列出磁盘

```
sudo lsblk
```

2.  要创建第一个主分区，请执行以下命令。

```
sudo fdisk /dev/sdb
```

3.  您将看到以下输出。出现提示 `命令（输入 m 获取帮助）：` 要求您输入。

```
该设备不包含有效的 DOS 分区表，也不包含 Sun、SGI 或 OSF 磁盘标签。
正在使用磁盘标识符 0x4527506d 构建一个新的 DOS 磁盘标签。
更改将仅保留在内存中，直到您决定写入它们。
当然，之后之前的内容将无法恢复。
警告：分区表 4 的无效标志 0x0000 将在写入（w）时被更正。
命令（输入 m 获取帮助）：
```

注意：以下是可作为 `命令（输入 m 获取帮助）：` 值的有效输入（不区分大小写）：`p` 打印分区表；`n` 创建新分区；`d` 删除分区；`q` 退出且不保存更改；`w` 写入新分区表并退出。

4.  输入“P”以列出当前分区表。输出将为空，如图 2-39 所示。

![A429849_1_En_2_Fig39_HTML.jpg](img/A429849_1_En_2_Fig39_HTML.jpg)

图 2-39. 列出 `/dev/sdb` 上的现有分区表

5.  接下来，选择“N”（创建新分区），然后选择 P（选择主分区），然后选择 1（这是我们的第一个主分区），然后按 Enter 键选择起始扇区的默认值，最后输入 `+20480M` 作为结束扇区并按 Enter 键，如图 2-40 所示。

![A429849_1_En_2_Fig40_HTML.jpg](img/A429849_1_En_2_Fig40_HTML.jpg)

图 2-40. 创建一个新的主分区

6.  选择“P”以列出分区表。从图 2-41 中，您可以看到最近创建的主分区 `/dev/sdb1`。

![A429849_1_En_2_Fig41_HTML.jpg](img/A429849_1_En_2_Fig41_HTML.jpg)

图 2-41. 列出 `/dev/sdb` 上的分区表

7.  再次选择“N”（创建新分区），然后选择 P（选择主分区），然后选择 2（这是我们的第二个主分区），然后按 Enter 键选择起始扇区的默认值，最后按 Enter 键选择结束扇区的默认值，如图 2-42 所示。

![A429849_1_En_2_Fig42_HTML.jpg](img/A429849_1_En_2_Fig42_HTML.jpg)

图 2-42. 创建一个新的主分区

8.  最后按“W”保存配置。参见图 2-43。

![A429849_1_En_2_Fig43_HTML.jpg](img/A429849_1_En_2_Fig43_HTML.jpg)

图 2-43. 保存对 `/dev/sdb` 所做的分区设置

9.  选择“P”以列出分区表。从图 2-44 中，您可以看到最近创建的主分区 `/dev/sdb1` 和 `/dev/sdb2`。

![A429849_1_En_2_Fig44_HTML.jpg](img/A429849_1_En_2_Fig44_HTML.jpg)

图 2-44. 列出 `/dev/sdb` 上的分区表

10. 现在再次使用 `lsblk` 命令列出您拥有的磁盘。您可以看到两个新分区 `sdb1` 和 `sdb2`，如图 2-45 所示。

![A429849_1_En_2_Fig45_HTML.jpg](img/A429849_1_En_2_Fig45_HTML.jpg)

图 2-45. 列出 node1 上的磁盘和分区

```
sudo lsblk
```

11. 在 node2 上也重复上述所有步骤。对分区使用相同的名称和大小。

#### 配置 DRBD

只需在两台节点（node1 和 node2）上运行以下命令。

1.  在 `/etc/drbd.d/` 目录下创建一个名为 `data.res` 的文件。

    ```
    sudo nano /etc/drbd.d/data.res
    ```

2.  将以下代码添加到新文件中。

    ```
    resource data {
        protocol C;
        volume 0 {
            device /dev/drbd1;
            disk /dev/sdb1;
            meta-disk internal;
        }
        volume 1 {
            device /dev/drbd2;
            disk /dev/sdb2;
            meta-disk internal;
        }
        syncer {
            verify-alg sha1;
        }
        net {
            allow-two-primaries;
        }
        on node1 {
            address  172.17.8.104:7789;
        }
        on node2 {
            address  172.17.8.105:7789;
        }
    }
    ```

3.  我们将配置 DRBD 使用端口 7789，因此需要允许该端口在各主机之间通信。

    ```
    sudo ufw allow 7789
    ```



#### 初始化 DRBD

现在我们已经配置好了 DRBD，接下来尝试运行它。在下面的章节中，我们将为 DRBD 资源创建本地元数据，并确保已加载 DRBD 内核模块。然后我们将启动 DRBD 资源。

1. 在主节点（node1）上执行以下步骤。您应看到类似图 2-46 所示的输出。

   ![A429849_1_En_2_Fig46_HTML.jpg](img/A429849_1_En_2_Fig46_HTML.jpg)

   图 2-46. 为 DRBD 资源创建元数据

   ```
   sudo drbdadm create-md data
   ```

2. 接下来，按顺序执行以下命令。

   ```
   sudo apt-get install linux-image-extra-virtual
   sudo depmod -a
   sudo modprobe drbd
   ```

3. 现在，执行以下命令来启动 DRBD 资源。

   ```
   sudo drbdadm up data
   ```

4. 我们可以使用以下命令确认此节点（node1）上 DRBD 的状态。

   ```
   cat /proc/drbd
   ```

   在图 2-47 中，您可以看到 `ds: Inconsistent/Inconsistent`。这是因为我们尚未初始化数据。

   ![A429849_1_En_2_Fig47_HTML.jpg](img/A429849_1_En_2_Fig47_HTML.jpg)

   图 2-47. 同步状态

   并且因为我们尚未在第二个节点上初始化 DRBD，所以伙伴节点的状态被标记为 `Unknown`。

5. 现在，在 node2 上重复步骤 1、2 和 3。

6. 在 node2 上成功执行这些步骤后，在 node1 上执行以下命令以检查同步状态。

   ```
   cat /proc/drbd
   ```

   从图 2-48 中，我们可以看到状态已更改为 `cs:Connected`，这意味着两个 DRBD 节点正在通信。我们还可以看到两个节点都处于辅助角色，且数据不一致。

   ![A429849_1_En_2_Fig48_HTML.jpg](img/A429849_1_En_2_Fig48_HTML.jpg)

   图 2-48. 同步状态

7. 为了使数据一致，我们需要告诉 DRBD 哪个节点应拥有正确的数据。为此，请执行以下命令将 node1 设置为拥有正确数据的主节点。

   ```
   sudo drbdadm primary --force data
   ```

8. 如果立即检查状态，我们会看到类似如下内容。

   ```
   cat /proc/drbd
   ```

   在图 2-49 中，我们可以看到节点（node1）具有主角色，而伙伴节点具有辅助角色。此外，node1 上的数据是最新的，而伙伴节点的数据仍然不一致，并且有一个进度条显示伙伴节点同步的进度。

   ![A429849_1_En_2_Fig49_HTML.jpg](img/A429849_1_En_2_Fig49_HTML.jpg)

   图 2-49. 同步状态

9. 执行以下命令，稍后您将看到如图 2-50 所示的内容。

   ![A429849_1_En_2_Fig50_HTML.jpg](img/A429849_1_En_2_Fig50_HTML.jpg)

   图 2-50. 同步状态

   ```
   cat /proc/drbd
   ```

   现在两组数据都已是最新的，我们可以继续为我们的 Apache Tomcat 和 Jenkins 创建并填充文件系统。

#### 填充 DRBD 磁盘

在具有主角色的节点（node1）上，在 DRBD 设备 `/dev/drbd1` 和 `/dev/drbd2` 上分别创建两个文件系统。

> **注意：** 仅在主节点（node1）上执行本小节的操作。

1. 执行以下命令在 `/dev/drbd1` 上创建文件系统。如图 2-51 所示。

   ![A429849_1_En_2_Fig51_HTML.jpg](img/A429849_1_En_2_Fig51_HTML.jpg)

   图 2-51. 在 `/dev/drbd1` 上创建文件系统

   ```
   sudo mkfs.ext3 /dev/drbd1
   ```

2. 类似地，执行以下命令在 `/dev/drbd2` 上创建文件系统。

   ```
   sudo mkfs.ext3 /dev/drbd2
   ```

3. 要列出我们刚刚创建的文件系统，请执行 `lsblk` 命令。从图 2-52 中，我们可以看到文件系统列表。

   ![A429849_1_En_2_Fig52_HTML.jpg](img/A429849_1_En_2_Fig52_HTML.jpg)

   图 2-52. 列出文件系统

   ```
   sudo lsblk
   ```

   > **注意：** 在此示例中，我们创建了 ext3 文件系统，没有使用特殊选项。在生产环境中，您应选择适合您应用程序的文件系统类型和选项。

4. 挂载新创建的文件系统，并用 `/opt/tomcat/webapps` 和 `/opt/jenkins` 的内容填充它们。

5. 为此，请首先执行以下命令将 `/dev/drbd1` 文件系统挂载到 `/mnt`。

   ```
   mount /dev/drbd1 /mnt
   ```

6. 切换到 `/mnt` 目录，并使用以下命令将 `webapps` 文件夹的内容复制到其中。

   ```
   cd /mnt
   sudo cp -R /opt/tomcat/webapps/. /mnt
   ```

7. 复制文件后，列出 `/mnt` 目录的内容，如图 2-53 所示。

   ![A429849_1_En_2_Fig53_HTML.jpg](img/A429849_1_En_2_Fig53_HTML.jpg)

   图 2-53. 列出 `/mnt` 目录的内容

8. 现在卸载 `/dev/drbd1` 文件系统。

   ```
   sudo umount /dev/drbd1
   ```

9. 类似地，执行以下命令将 `/dev/drbd2` 文件系统挂载到 `/mnt`。

   ```
   sudo mount /dev/drbd2 /mnt
   ```

10. 切换到 `/mnt` 目录，并使用以下命令将 `/opt/jenkins` 文件夹的内容复制到其中。

    ```
    cd /mnt
    sudo cp -R /opt/jenkins/. /mnt
    ```

11. 复制文件后，列出 `/mnt` 目录的内容，如图 2-54 所示。

    ![A429849_1_En_2_Fig54_HTML.jpg](img/A429849_1_En_2_Fig54_HTML.jpg)

    图 2-54. 列出 `/mnt` 目录的内容

12. 现在卸载 `/dev/drbd2` 文件系统。

    ```
    sudo umount /dev/drbd2
    ```

### 为 DRBD 设备创建集群资源

现在，就像 ClusterIP 和 ApacheTomcat 一样，我们将为 DRBD 设备创建一个集群资源，以及一个额外的克隆资源，以允许该资源同时在两个节点上运行。

1. 为此，请按顺序执行以下命令。

   ```
   sudo crm configure primitive Data ocf:linbit:drbd  params drbd_resource=data op monitor interval=60s
   sudo crm configure ms DataClone WebappsData params master-max=1 master-node-max=1 clone-max=2 clone-node-max=1 notify=true
   ```

2. 让我们通过执行 `crm status` 命令来查看新配置。

   ```
   sudo crm status
   ```

从图 2-55 中，我们可以看到 `DataClone`（我们的 DRBD 设备）在 node1 上以主节点（DRBD 的主角色）运行，在 node2 上以从节点（DRBD 的辅助角色）运行。

![A429849_1_En_2_Fig55_HTML.jpg](img/A429849_1_En_2_Fig55_HTML.jpg)

图 2-55. `crm status`



### 为文件系统创建集群资源

现在我们已经拥有了一个可用的 DRBD 设备，接下来让我们挂载其上的文件系统。

1.  要为文件系统 `/dev/drbd1` 创建集群资源，请执行以下命令。

    ```
    sudo crm configure primitive WebappsFS Filesystem params device="/dev/drbd1" directory="/opt/tomcat/webapps" fstype="ext3" op start timeout=60s op stop timeout=60s op notify timeout=60s op monitor timeout=40s interval=20s
    ```

2.  让我们通过执行 `crm status` 命令来查看新的配置。图 2-56 描绘了我们的新配置。

    ![A429849_1_En_2_Fig56_HTML.jpg](img/A429849_1_En_2_Fig56_HTML.jpg)

    图 2-56.

    `crm status`

    ```
    sudo crm status
    ```

3.  类似地，为文件系统 `/dev/drbd2` 创建集群资源，并执行以下命令。

    ```
    sudo crm configure primitive JenkinsHomeFS Filesystem params device="/dev/drbd2" directory="/opt/jenkins" fstype="ext3" op start timeout=60s op stop timeout=60s op notify timeout=60s op monitor timeout=40s interval=20s
    ```

4.  让我们通过执行 `crm status` 命令来查看新的配置。请参见图 2-57。

    ![A429849_1_En_2_Fig57_HTML.jpg](img/A429849_1_En_2_Fig57_HTML.jpg)

    图 2-57.

    `crm status`

    ```
    sudo crm status
    ```

5.  我们将把这两个文件系统组合在一起。为此，请执行以下命令：

    ```
    sudo crm configure group FileSystem WebappsFS JenkinsHomeFS
    ```

6.  让我们通过执行 `crm status` 命令来查看新的配置。由图 2-58 可见，两个文件系统 `WebappsFS` 和 `JenkinsHomeFS` 已组合为 `FileSystem` 资源组。

    ![A429849_1_En_2_Fig58_HTML.jpg](img/A429849_1_En_2_Fig58_HTML.jpg)

    图 2-58.

    `crm status`

    ```
    sudo crm status
    ```

7.  我们希望将文件系统（`WebappsFS` 和 `JenkinsHomeFS`）运行在与 `DataClone` (Master) 相同的节点上。为此，请执行以下共置约束命令。

    ```
    sudo crm configure colocation FileSystem-with-DataClone INFINITY: FileSystem DataClone:Master
    ```

8.  此外，我们还需要创建一个顺序，规定资源 `FileSystem`（`WebappsFS` 和 `JenkinsHomeFS`）与 `DataClone` 的启动和停止顺序。`Data` 资源应先启动，然后提升为 Master，之后资源 `FileSystem`（`WebappsFS` 和 `JenkinsHomeFS`）再启动。为此，请执行以下顺序约束命令。

    ```
    sudo crm configure order FileSystem-after-DataClone mandatory: DataClone:promote FileSystem:start
    ```

9.  我们还需要告知集群：`ApacheTomcat` 需要与 `FileSystem`（`WebappsFS` 和 `JenkinsHomeFS`）运行在同一个节点上，并且该文件系统必须在 `ApacheTomcat` 启动之前处于活跃状态。为此，请依次执行以下共置约束和顺序约束命令。

    ```
    sudo crm configure colocation ApacheTomcat-with-FileSystem INFINITY: ApacheTomcat FileSystem
    sudo crm configure order ApacheTomcat-after-FileSystem mandatory: FileSystem ApacheTomcat
    ```

### 检查 Apache Tomcat 服务器

根据目前的配置，Apache Tomcat 服务器应该运行在 node1 上。我们应该能够通过 `http://172.17.8.200:8080/jenkins` 访问它。

1.  访问 Apache Tomcat 服务器仪表盘，然后点击仪表盘上的“Manager App”按钮进入 Tomcat Web 应用程序管理器页面。您可能需要使用我们在上一节中创建的用户“admin”登录。

2.  进入 Tomcat Web 应用程序管理器页面后，向下滚动到“服务器信息”部分。您将看到我们当前正在访问的是 node1 的 Apache Tomcat 服务器。请参见图 2-59。

    ![A429849_1_En_2_Fig59_HTML.jpg](img/A429849_1_En_2_Fig59_HTML.jpg)

    图 2-59.

    Tomcat Web 应用程序管理器页面中的服务器信息

3.  在活动节点（node1）上执行以下命令以查看挂载点。

    ```
    df -h
    ```

从图 2-60 中，您可以看到 `drbd1` 文件系统已挂载到 `/opt/tomcat/webapps`，`drbd2` 文件系统已挂载到 `/opt/jenkins`。

![A429849_1_En_2_Fig60_HTML.jpg](img/A429849_1_En_2_Fig60_HTML.jpg)

图 2-60.

列出挂载点



## 模拟故障转移

现在让我们验证基于 Pacemaker、Corosync 和 DRBD 的 Jenkins 高可用架构是否正常工作。我们将访问运行在主节点（`node1`）上的 Jenkins，并进行一些初次使用 Jenkins 时的常规基础配置。然后我们将关闭 `node1`，并检查当 Jenkins 在 `node2` 上启动后，所有更改是否完好无损。

1.  使用 `http://172.17.8.200:8080/jenkins/` 访问 Jenkins 服务器，如图 2-61 所示。

![A429849_1_En_2_Fig61_HTML.jpg](img/A429849_1_En_2_Fig61_HTML.jpg)

图 2-61. 使用集群 IP 访问 Jenkins 服务器

2.  我们知道当前正在访问的 Jenkins 服务器运行在 Apache Tomcat 服务器中，而该 Tomcat 服务器运行在 `node1` 上。因此，在 `node1` 上执行以下命令。这将打印出 `initialAdminPassword` 文件的内容，如图 2-62 所示。

![A429849_1_En_2_Fig62_HTML.jpg](img/A429849_1_En_2_Fig62_HTML.jpg)

图 2-62. 获取初始管理员密码密钥

```
sudo cat /opt/jenkins/secrets/initialAdminPassword
```

3.  复制该密钥并将其粘贴到“管理员密码”字段中。

4.  在下一个屏幕上，系统会要求您选择是安装推荐的插件，还是安装您自己选择的插件。选择您喜欢的任何选项。

5.  我选择了安装推荐的插件，如图 2-63 所示。

![A429849_1_En_2_Fig63_HTML.jpg](img/A429849_1_En_2_Fig63_HTML.jpg)

图 2-63. 选择推荐的插件

6.  从图 2-64 中可以看到，安装程序正在安装 Jenkins 社区推荐的所有必需插件。

![A429849_1_En_2_Fig64_HTML.jpg](img/A429849_1_En_2_Fig64_HTML.jpg)

图 2-64. 插件安装进行中

7.  插件安装完成后，系统会要求您创建一个管理员账户，如图 2-65 所示。

![A429849_1_En_2_Fig65_HTML.jpg](img/A429849_1_En_2_Fig65_HTML.jpg)

图 2-65. 创建第一个管理员用户

8.  管理员账户创建完成后，安装过程结束，Jenkins 即可使用，如图 2-66 所示。

![A429849_1_En_2_Fig66_HTML.jpg](img/A429849_1_En_2_Fig66_HTML.jpg)

图 2-66. 完成 Jenkins 安装

9.  点击“开始使用 Jenkins”按钮，您将进入 Jenkins 仪表盘，如图 2-67 所示。

![A429849_1_En_2_Fig67_HTML.jpg](img/A429849_1_En_2_Fig67_HTML.jpg)

图 2-67. Jenkins 仪表盘

10. 在主节点（`node1`）上，执行以下命令以检查 `/opt/jenkins/users` 目录下是否存在名为 `jenkins_admin` 的目录，如图 2-68 所示。

![A429849_1_En_2_Fig68_HTML.jpg](img/A429849_1_En_2_Fig68_HTML.jpg)

图 2-68. 列出 Jenkins 主目录中新创建的管理员用户

11. 接下来，为了模拟故障转移，我们将使主节点（`node1`）进入待机状态。处于待机状态的节点将继续运行 Corosync 和 Pacemaker，但不允许运行资源。任何在待机节点上处于活动状态的资源都将被迁移到其他地方。此功能在执行系统管理任务时非常有用。

12. 使用以下命令将活动节点（`node1`）置于待机模式，并观察集群将所有资源迁移到另一个节点（`node2`）。该节点的状态将发生变化，表明它不能再托管资源。

```
sudo crm node standby primary
```

13. 执行 `crm status` 命令来检查集群状态。您很快就会看到，所有之前在 `node1`（主节点）上运行的内容都已迁移到 `node2`（辅助节点）。参见图 2-69。

![A429849_1_En_2_Fig69_HTML.jpg](img/A429849_1_En_2_Fig69_HTML.jpg)

图 2-69. `crm status`

14. 现在，让我们检查 Jenkins 主目录（`/opt/jenkins`）中的数据是否完好。为此，请访问 Jenkins URL：`https://172.17.8.200:8080/jenkins`，如图 2-70 所示。系统会要求您登录。

![A429849_1_En_2_Fig70_HTML.jpg](img/A429849_1_En_2_Fig70_HTML.jpg)

图 2-70. Jenkins 登录页面

15. 使用您在上一节中创建的用户登录。

16. 如果您能够使用相同的凭据成功登录，如图 2-71 所示，则表明数据完好无损。

![A429849_1_En_2_Fig71_HTML.jpg](img/A429849_1_En_2_Fig71_HTML.jpg)

图 2-71. Jenkins 仪表盘

## 总结

在本章中，我们学习了如何使用 Pacemaker、Corosync 和 DRBD 为 Jenkins 创建一个高可用（HA）架构。这是为 Jenkins 创建 HA 解决方案的一种经典方法。在下一章中，我们将采用一种现代方法，使用 CoreOS、Docker 和 GlusterFS 为 Jenkins 创建一个高可用架构。

