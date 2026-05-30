# 4. 在 Docker 和云平台上设置 Jenkins

在前面的章节中，我们学习了两种不同的技术，使用各种开源工具为 Jenkins 创建高可用性（HA）设置。这些所谓的 Jenkins 设置方法在方法上是渐进且直观的，但它们完全是全新的。考虑到这一点，在本章中，我们将借此机会探讨一些设置 Jenkins 主节点的主流方法。具体如下：

1.  在云平台（AWS）上部署 Jenkins。

2.  在 Docker 上部署 Jenkins。

Jenkins 主节点的底层基础设施可以决定你的持续集成（CI）或持续交付（CD）解决方案的可扩展性。

## 在 Docker 容器内运行 Jenkins

Jenkins 完全可以运行在 Docker 容器内。当使用持久卷时，情况会更好。使用持久卷时，`jenkins_home` 目录下的数据存储在 Docker 主机上的一个文件夹（数据卷）中，或者也可以映射到一个数据容器（数据卷容器）。这样，容器和数据（`jenkins_home`）成为两个独立但相互依赖的实体。如果运行 Jenkins 的 Docker 容器不复存在，可以立即生成一个新的 Docker 容器并连接到数据卷。

我们也可以使用 Docker 来托管作为容器运行的 Jenkins 从节点。图 4-1 描绘了在 Docker 主机/服务器上作为容器运行的 Jenkins 从节点。Jenkins 主节点可能不在 Docker 上，也可能在。Docker 主机/服务器通过插件与 Jenkins 主节点联系。在以下设置中，Jenkins 可以在 Docker 主机/服务器上按需生成 Jenkins 从节点。我们将在第 6 章详细了解这种设置。

![A429849_1_En_4_Fig1_HTML.jpg](img/A429849_1_En_4_Fig1_HTML.jpg)

图 4-1. 在 Docker 上使用 Docker 插件的 Jenkins 主从设置

单个 Jenkins 主节点可能不足以处理不断增长的项目数量，在这种情况下，项目可以在多个 Jenkins 主节点之间进行划分，每个 Jenkins 主节点在 Docker 主机/服务器上有自己的一套 Jenkins 从节点，如图 4-2 所示。

![A429849_1_En_4_Fig2_HTML.jpg](img/A429849_1_En_4_Fig2_HTML.jpg)

图 4-2. 在 Docker 上使用 Docker 插件的多个 Jenkins 主从设置

然而，使用多个 Docker 服务器会增加维护开销。另外，从图 4-2 中可以看出，Jenkins 主节点和 Docker 服务器之间存在一对一的连接。这意味着如果任何 Docker 服务器发生故障，Jenkins 主节点将完全丢失所有这些构建代理（Jenkins 从节点）。此外，某些 Jenkins 主节点可能会让运行构建代理的 Docker 服务器过载，而其他主节点有时可能根本不构建任何内容，导致其 Docker 服务器闲置。

对于上述所有问题，Kubernetes 似乎是一个更好的解决方案。图 4-3 显示了使用 Kubernetes 的 Jenkins 主从设置。在以下设置中，Kubernetes 负责管理 Docker 主机的多个实例。Jenkins 可能在 Kubernetes 上运行，也可能不在。Jenkins 主节点和 Kubernetes 集群都使用 Kubernetes 插件进行通信。Jenkins 可以在 Kubernetes 集群上按需创建 Jenkins 从节点。我们将在第 6 章详细了解这种设置。

![A429849_1_En_4_Fig3_HTML.jpg](img/A429849_1_En_4_Fig3_HTML.jpg)

图 4-3. 在 Docker 上使用 Kubernetes 插件的多个 Jenkins 主从设置

在本节中，我们将尝试在 Docker 主机/服务器上的一个容器内运行 Jenkins 主节点。

此练习需要一个 Docker 服务器。安装 Docker 很简单。你可以阅读以下“在 Ubuntu 上安装 Docker”部分来了解安装过程。对于其他操作系统，请参考注释。

**注意**

要在 Windows 上安装 Docker，请参阅 Windows Docker 入门（ [`docs.docker.com/docker-for-windows/`](https://docs.docker.com/docker-for-windows/) ）。

要在 Linux 上（Red Hat）安装 Docker，请参阅获取适用于 Red Hat Enterprise Linux 的 Docker（ [`docs.docker.com/engine/installation/linux/rhel/`](https://docs.docker.com/engine/installation/linux/rhel/) ）。

要在 Linux 上（Fedora）安装 Docker，请参阅获取适用于 Fedora 的 Docker（ [`docs.docker.com/engine/installation/linux/fedora/`](https://docs.docker.com/engine/installation/linux/fedora/) ）。

如果你已有正在运行的 Docker 服务器，请跳过本节。

### 在 Ubuntu 上安装 Docker

要安装 Docker，你需要以下任一 Ubuntu 操作系统（64 位）。确保也已安装 `curl`。

*   Yakkety 16.10

*   Xenial 16.04

*   Trusty 14.04

#### 设置仓库

按照以下步骤设置仓库：

1. 执行以下命令，让 `apt` 使用某个仓库：

```
sudo apt-get install apt-transport-https ca-certificates
```

2. 添加 Docker 的官方 GPG 密钥：

```
curl -fsSL https://yum.dockerproject.org/gpg | sudo apt-key add -
```

3. 使用以下命令验证密钥 ID 是否准确为 `58118E89F3A912897C070ADBF76221572C52609D`。

   1. 您应该会得到如下所示的输出。

```
pub   4096R/2C52609D 2015-07-14
Key fingerprint = 5811 8E89 F3A9 1289 7C07  0ADB F762 2157 2C52 609D
uid                  Docker Release Tool (releasedocker) docker@docker.com
```

```
apt-key fingerprint 58118E89F3A912897C070ADBF76221572C52609D
```

4. 使用以下命令设置稳定版仓库以下载 Docker：

```
sudo add-apt-repository "deb https://apt.dockerproject.org/repo/ ubuntu-$(lsb_release -cs) main"
```

> **注意：** 建议始终使用仓库的稳定版本。

#### 安装 Docker

设置好仓库后，请执行以下步骤来安装 Docker：

1. 使用以下命令更新 `apt` 包索引：

```
sudo apt-get update
```

2. 要安装最新版本的 Docker，请执行此操作：

```
sudo apt-get -y install docker-engine
```

3. 但是，如果您希望安装特定版本的 Docker，请执行此操作：

   1. 使用以下命令列出可用的版本：

```
apt-cache madison docker-engine
```

   2. 输出应该类似于如下所示：

```
docker-engine | 1.16.0-0∼trusty | https://apt.dockerproject.org/repo ubuntu-trusty/main amd64 Packages
docker-engine | 1.13.3-0∼trusty | https://apt.dockerproject.org/repo ubuntu-trusty/main amd64 Packages
.
.
.
```

> **注意：** 上述命令的输出取决于上一节（“设置仓库”）中配置的仓库类型。

4. 接下来，执行以下命令安装特定版本的 Docker：

```
sudo apt-get -y install docker-engine=
```

> **注意：** 示例：`sudo apt-get -y install docker-engine=1.16.0-0∼trusty`

5. Docker 服务会自动启动。要验证 Docker 是否已安装并正在运行，请执行以下操作：

```
sudo docker run hello-world
```

6. 如果上述命令运行无误，并且您看到了 hello-world 消息，则表示 Docker 已安装并正在运行。

### 从包安装

如果出于某种原因，您无法使用上述仓库方法安装 Docker，则可以下载 `.deb` 包。

1. 从 [`https://apt.dockerproject.org/repo/pool/main/d/docker-engine/`](https://apt.dockerproject.org/repo/pool/main/d/docker-engine/) 下载您选择的 `.deb` 包。

2. 要安装下载的包，请执行此操作：

```
sudo dpkg -i <path>/<filename>.deb
```

3. 通过运行以下命令验证您的 Docker 安装：

```
sudo docker run hello-world
```

4. 您应该会看到类似于下面的内容：

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### 创建 Jenkins 容器

以下部分演示的步骤在运行 Docker 服务器的 Ubuntu 机器上执行。此后，该机器称为 Docker 主机。在容器内运行 Jenkins 非常简单。

1. 安装 Docker 后，运行以下命令来启动一个运行 Jenkins 的 Docker 容器：

```
docker run -d -name <container-name> -p 8080:8080 -p 50000:50000 jenkins
```

> **注意：** 上述容器运行最新稳定 Jenkins LTS 版本的副本。Docker 容器内的 Jenkins 主目录是 `/var/jenkins_home`。不建议使用上述方法，因为一旦删除容器，`jenkins_home` 目录内的数据（插件、作业、配置等）将不复存在。对于最新的每周发布版本，请使用 Docker 镜像 `jenkinsci/jenkins` 而不是 `Jenkins`。

2. 我们不会使用上述命令来运行 Jenkins 容器。相反，我们将创建一个 Jenkins 容器，并将其 `jenkins_home` 目录映射到 Docker 主机上的一个目录。

3. 为此，请在您的 Docker 主机上使用以下命令创建一个名为 `jenkins_home_directory` 的目录。如图 4-4 所示。

![A429849_1_En_4_Fig4_HTML.jpg](img/A429849_1_En_4_Fig4_HTML.jpg)

**图 4-4.** 在 Docker 主机上创建目录

```
mkdir jenkins_home_directory
chmod 777 jenkins_home_directory
```

4. 现在使用以下命令启动一个 Jenkins 容器。参见图 4-5。

![A429849_1_En_4_Fig5_HTML.jpg](img/A429849_1_En_4_Fig5_HTML.jpg)

**图 4-5.** 使用持久卷运行 Jenkins 容器的 Docker 命令

```
sudo docker run -d –name <container-name> -p 8080:8080 -p 50000:50000 -v <path>//jenkins_home_directory:/var/jenkins_home jenkins
```

5. 从图 4-5 中，我们可以看到正在创建一个 Jenkins 容器。`jenkins_home` 目录内的数据与 Docker 主机上的 `jenkins_home_directory` 目录保持同步。这是备份 Jenkins 数据的好方法。

6. 使用以下命令列出 Docker 主机上 `jenkins_home_directory` 目录的内容。

```
cd <path>//jenkins_home_directory/
ls -lrt
```

7. 从图 4-6 中，您可以看到 Docker 主机上 `jenkins_home_directory` 内列出了 `jenkins_home` 目录的内容。

![A429849_1_En_4_Fig6_HTML.jpg](img/A429849_1_En_4_Fig6_HTML.jpg)

**图 4-6.** Docker 主机上 `jenkins_home_directory` 的内容

8. 执行以下命令以交互方式处理我们新的 Jenkins 容器。这将暴露 Jenkins 容器内的 `bash` 工具。

```
sudo docker exec -it <container-instance-name> /bin/bash
```

> **注意：** 要以 root 身份登录，请在上述命令中使用 `-u root` 参数。示例：`sudo docker exec -it -u root <container instance name> /bin/bash`

9. 进入容器后，运行 `ip route` 命令以了解容器的 IP 地址，如图 4-7 所示。

![A429849_1_En_4_Fig7_HTML.jpg](img/A429849_1_En_4_Fig7_HTML.jpg)

**图 4-7.** `ip route` 命令

```
ip route
```

10. 现在我们已经知道了运行 Jenkins 的容器的 IP 地址，我们可以使用 URL `http:<IP address of the container>:8080` 访问 Jenkins，如图 4-8 所示。

![A429849_1_En_4_Fig8_HTML.jpg](img/A429849_1_En_4_Fig8_HTML.jpg)

**图 4-8.** Jenkins 登录页面

11. 要从文件 `/var/jenkins_home/secrets/initialAdminPassword` 获取密码，请执行以下命令：

```
docker exec -u root <container-instance-name> /bin/bash -c 'cat /var/jenkins_home/secrets/initialAdminPassword'
```

12. 这将打印 `initialAdminPassword` 文件中的密码。

13. 同样，您也可以从 Docker 主机上的 `jenkins_home_directory` 获取密码。

```
cat <path>//jenkins_home_directory/secrets/initialAdminPassword
```

> **注意：** Docker 主机上 `jenkins_home_directory` 目录内的任何更改都将反映在容器内的 `jenkins_home` 目录中。

## 在 Ubuntu 上安装 Jenkins

在 Ubuntu 上安装 Jenkins 非常简单。请确保机器上已安装 Java。

### 安装最新稳定版 Jenkins

1. 首先通过执行以下命令将密钥添加到系统中：

```
sudo wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
```

2. 现在，使用以下命令将仓库 [`http://pkg.jenkins.io/debian-stablebinary/`](http://pkg.jenkins.io/debian-stablebinary/) 添加到位于 `/etc/apt` 的 `sources.list` 文件中：

```
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
```

3. 更新软件包索引：

```
sudo apt-get update
```

4. 最后，使用以下简单命令安装 Jenkins：

```
sudo apt-get install jenkins -y
```

### 安装最新版 Jenkins

1. 首先通过执行以下命令将密钥添加到系统中：

```
sudo wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
```

2. 现在，使用以下命令将仓库 [`http://pkg.jenkins.io/debianbinary/`](http://pkg.jenkins.io/debianbinary/) 添加到位于 `/etc/apt` 的 `sources.list` 文件中：

# 在 Debian/Ubuntu Linux 上安装 Jenkins

1.  首先，添加 Jenkins 软件源的 GPG 密钥：

    ```
    curl -fsSL https://pkg.jenkins.io/debian/jenkins.io.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
    ```

2.  接下来，将 Jenkins 软件源添加到 `sources.list.d`：

    ```
    sudo sh -c 'echo deb http://pkg.jenkins.io/debian binary/ > /etc/apt/sources.list.d/jenkins.list'
    ```

3.  更新软件包索引：

    ```
    sudo apt-get update
    ```

4.  最后，使用以下简单命令安装 Jenkins：

    ```
    sudo apt-get install jenkins -y
    ```

Jenkins 安装成功后，它将自动作为守护进程运行。默认情况下，Jenkins 运行在 `8080` 端口。要访问 Jenkins，请打开网址 `http://<服务器 IP 地址>:8080`。

## 在 Fedora/Red Hat Linux 上安装 Jenkins

在 Red Hat Linux 和 Fedora 上安装 Jenkins 的过程是相同的。为此，请打开终端。确保机器上已安装 Java。

### 安装最新稳定版 Jenkins

1.  如果你更倾向于安装稳定版 Jenkins，那么请按顺序执行以下命令。

    ```
    sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
    sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
    sudo yum install Jenkins
    ```

### 安装最新版 Jenkins

1.  要安装最新版 Jenkins，请按顺序执行以下命令。

    ```
    sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat/jenkins.repo
    sudo rpm --import https://pkg.jenkins.io/redhat/jenkins.io.key
    sudo yum install Jenkins
    ```

如果因为某些原因无法访问 Jenkins，请检查防火墙设置。这是因为默认情况下，防火墙会阻止端口。要启用它们，请执行以下命令。你可能需要管理员权限。

```
firewall-cmd --zone=public --add-port=8080/tcp –permanent
firewall-cmd --zone=public --add-service=http –permanent
firewall-cmd –-reload
```

Jenkins 安装成功后，它将自动作为守护进程运行。默认情况下，Jenkins 运行在 `8080` 端口。要访问 Jenkins，请打开网址 `http://<服务器 IP 地址>:8080`。

## 在云平台（AWS）上安装 Jenkins

在云平台（如 AWS）上运行 Jenkins 需要设置一个具有一定容量（CPU、内存、存储和网络）的实例，并选择合适的操作系统（AMI）。

AWS 上提供了多种类型的实例。为你的 Jenkins 主节点找到最佳实例主要取决于你计划如何设置 Jenkins 的主从架构。鉴于 AWS 中的工具和功能，Jenkins 主从架构将属于以下类别之一，如下所示：

### Jenkins 主从设置的类型

这里展示了一个非常简单的 Jenkins 主从设置。有一个 Jenkins 主节点运行在 EC2 实例（`M4.large`）上，而 Jenkins 从节点实例则根据构建需求自动生成。使用此策略的优势在于，你只需要维护一个 Jenkins 主节点（维护工作包括更新 Jenkins、更新插件、管理日志、管理 Jenkins 主节点配置等）。但是，随着项目数量的增长超过 AWS 实例所能处理的容量，你可能需要重新考虑此策略。

### 用于 Jenkins 从节点的集群类型

我们可以在普通的 EC2 实例上配置 Jenkins 从节点。这些实例可以根据特定 Jenkins 主节点上正在运行的构建数量进行水平扩展。EC2 实例可以使用 Jenkins 的 Amazon EC2 插件自动生成（图 4-9）。

![A429849_1_En_4_Fig9_HTML.jpg](img/A429849_1_En_4_Fig9_HTML.jpg)

图 4-9. 使用 EC2 实例的可扩展 Jenkins 从节点集群

除了使用普通 EC2 实例，我们还可以采用 Docker 方式进行构建。Amazon ECS 提供了一种创建 Docker 容器集群的方法，用于运行构建、测试等。这些 Docker 容器可以使用 Jenkins 的 Amazon EC2 容器服务插件从 Jenkins 主节点自动生成。它兼顾了两方面的优势（Docker + 云）（见图 4-10）。

![A429849_1_En_4_Fig10_HTML.jpg](img/A429849_1_En_4_Fig10_HTML.jpg)

图 4-10. 使用 ECS 实例的可扩展 Jenkins 从节点集群

Jenkins 还可以使用 Amazon EC2 舰队插件自动生成一批 EC2 竞价型实例（图 4-11）。请在 [`https://aws.amazon.com/ec2/spot/`](https://aws.amazon.com/ec2/spot/) 上阅读更多关于 AWS 竞价型实例的信息。

![A429849_1_En_4_Fig11_HTML.jpg](img/A429849_1_En_4_Fig11_HTML.jpg)

图 4-11. 使用竞价型实例的可扩展 Jenkins 从节点集群

## 为 Jenkins 主节点寻找最佳实例类型

这个问题并没有标准答案。找出答案的唯一最佳方法是对前面讨论过的 Jenkins 主从架构进行基准测试。只有这样，我们才能确定 Jenkins 主节点和从节点各自的合适实例类型。不过，我们可以根据 Jenkins 主节点和从节点的特性，来缩小实例应该具备的规格范围。

假设所有构建任务都在 Jenkins 从节点上执行，Jenkins 主节点不执行任何构建。那么，我们可以稳妥地认为，Jenkins 从节点应该具备充足的存储空间和相当不错的 CPU 性能。

Jenkins 主节点主要会有频繁的用户访问其仪表板；因此，我们需要一个具备良好网络带宽和出色 CPU 性能的实例，同时要考虑 HTTP 请求的数量。

> **注意**: 要了解更多关于 AWS 实例类型的信息，请参阅 [`https://aws.amazon.com/ec2/instance-types/`](https://aws.amazon.com/ec2/instance-types/)。

以下是 Jenkins 主节点的基准测试示例（来自 AWS）：

这是五种不同实例类型的基准测试结果：`T2.large`、`M3.medium`、`M4.large`、`M4.XL` 和 `M4.2XL`。每个基准测试都模拟了来自 100 个并发用户的流量，这些用户在 Jenkins 仪表板内持续加载多个页面，持续时间为 10 分钟。

总体而言，我们发现 `M4.large` 是最具性价比的选择。在负载测试期间，其平均 CPU 利用率未超过 3%，平均响应时间为 220 毫秒。正如预期，`XL` 和 `2XL` 规格性能表现良好，但每小时成本较低；因此，`M4.large` 仍然是我们需求的最佳选择。`M3.medium` 虽然对许多应用来说是个不错的选择，但性能不如 `M4.large`，在测试期间的平均 CPU 利用率超过了 80%。

`T2.large` 在测试开始的前几分钟表现良好。然而，由于 `T2` 实例提供可突增性能，持续的每分钟透支了 100 个用户频繁流量产生的 CPU 积分，导致性能显著下降。针对较少用户（即 10 个用户）的进一步测试则看到了改善的结果。因此，如果你的团队规模相对较小，并且预计 Jenkins 主节点不会有频繁或大量的使用需求，那么 `T2` 系列对你来说可能是个不错的选择。

在下一节中，我们将使用 [Amazon EC2](https://aws.amazon.com/ec2/) 启动一个虚拟应用服务器来托管 Jenkins 主节点。你需要一个 AWS 账户。当前章节演示的练习使用了 [AWS 免费套餐](https://aws.amazon.com/free/) 限额内的一个 EC2 实例。

### 选择区域

请按以下步骤操作：

1.  登录你的 AWS 账户。

2.  在导航栏中，确认已选择适当的区域，如图 4-12 所示。我选择了离我位置最近的一个区域。

    ![A429849_1_En_4_Fig12_HTML.jpg](img/A429849_1_En_4_Fig12_HTML.jpg)

    图 4-12. 选择区域

### 创建安全组

使用安全组，你可以定义和控制对 AWS 实例的访问。它更像一个防火墙。你可以在 AWS 中创建多个安全组。一个 AWS 实例可以映射到多个安全组。

### 在 AWS 上创建安全组

1.  从导航栏中打开 Amazon EC2 控制台，点击 **服务** ➤ **EC2（计算）**，如图 4-13 所示。

    ![A429849_1_En_4_Fig13_HTML.jpg](img/A429849_1_En_4_Fig13_HTML.jpg)

    图 4-13. 定位 EC2 控制台

    > **注意**: 你也可以通过访问以下链接打开 EC2 控制台：[`https://console.aws.amazon.com/ec2/`](https://console.aws.amazon.com/ec2/)。

2.  在左侧导航栏中，**网络与安全**下，点击 **安全组**，然后点击 **创建安全组** 按钮来创建一个新的安全组，如图 4-14 所示。

    ![A429849_1_En_4_Fig14_HTML.jpg](img/A429849_1_En_4_Fig14_HTML.jpg)

    图 4-14. 创建安全组

3.  在 **安全组名称** 字段中输入名称，并在 **描述** 字段下添加一些描述。为 **VPC** 字段选择默认值，如图 4-15 所示。

    ![A429849_1_En_4_Fig15_HTML.jpg](img/A429849_1_En_4_Fig15_HTML.jpg)

    图 4-15. 配置安全组

4.  点击 **入站规则** 标签页，然后点击 **添加规则**。将 **类型** 选择为 **SSH**，如图 4-16 所示。

    ![A429849_1_En_4_Fig16_HTML.jpg](img/A429849_1_En_4_Fig16_HTML.jpg)

    图 4-16. 为 SSH 添加规则 - 自定义

5.  在 **来源** 下，你有三个选项可供选择（自定义、任意位置和我的 IP）。

    1.  选择 **自定义**，并在文本框中输入公共 IP 地址范围。如果你想为一系列 IP 地址（例如你组织中的一组团队成员）提供访问权限，请选择此选项。

    2.  选择 **任意位置**，并输入 `0.0.0.0`，如果你想允许来自任何 IP 地址的 SSH 请求（不推荐），如图 4-17 所示。

        ![A429849_1_En_4_Fig17_HTML.jpg](img/A429849_1_En_4_Fig17_HTML.jpg)

        图 4-17. 为 SSH 添加规则 - 任意位置

    3.  选择 **我的 IP**，AWS 将自动检测你的 IP。但是，只有以下 IP 才能获得对 AWS 实例的 SSH 访问权限，如图 4-18 所示。

        ![A429849_1_En_4_Fig18_HTML.jpg](img/A429849_1_En_4_Fig18_HTML.jpg)

        图 4-18. 为 SSH 添加规则 - 我的 IP

6.  接下来，点击 **添加规则**，然后将 **类型** 选择为 **HTTP**。在 **来源** 下，你有相同的三个选项。在 **来源** 下，选择 **自定义**，并给出一个 IP 地址范围。你可能只想让你的团队或组织访问 Jenkins 仪表板，如图 4-19 所示。

    ![A429849_1_En_4_Fig19_HTML.jpg](img/A429849_1_En_4_Fig19_HTML.jpg)

    图 4-19. 为 HTTP 添加规则

7.  接下来，再次点击 **添加规则**，然后将 **类型** 选择为 **自定义 TCP 规则**。在 **端口范围** 下，输入 `8080`。在 **来源** 下，选择 **自定义**，并给出一个 IP 地址范围。你可能只想让你的团队或组织访问 Jenkins 仪表板，如图 4-20 所示。

    ![A429849_1_En_4_Fig20_HTML.jpg](img/A429849_1_En_4_Fig20_HTML.jpg)

    图 4-20. 为 TCP 添加规则

8.  接下来，点击 **创建** 按钮。

### 在 AWS 上创建 EC2 实例

1. 在左侧导航栏中，在 `实例` 下选择 `实例`，然后点击 `启动实例`。如图 4-21 所示。

   ![A429849_1_En_4_Fig21_HTML.jpg](img/A429849_1_En_4_Fig21_HTML.jpg)

   图 4-21. 创建实例

2. 在 `选择 Amazon 系统映像 (AMI)` 页面上，选择一个你偏好的 AMI。在下面的演示中，我选择了 HVM 类型的 Amazon Linux AMI。如图 4-22 所示。

   ![A429849_1_En_4_Fig22_HTML.jpg](img/A429849_1_En_4_Fig22_HTML.jpg)

   图 4-22. 选择 AMI

3. 在 `选择实例类型` 页面上，选择你希望用于 Jenkins Master 的实例类型。在下面的演示中，我选择了 `t2.micro` 类型的实例。如图 4-23 所示。

   ![A429849_1_En_4_Fig23_HTML.jpg](img/A429849_1_En_4_Fig23_HTML.jpg)

   图 4-23. 选择实例类型

4. 点击 `下一步`。

5. 在 `配置实例详情` 页面上，按图 4-24 所示完全配置各项设置。

   ![A429849_1_En_4_Fig24_HTML.jpg](img/A429849_1_En_4_Fig24_HTML.jpg)

   图 4-24. 配置实例详情

6. 点击 `下一步：添加存储`。

7. 在 `添加存储` 页面上，在 `大小 (GiB)` 字段下选择存储大小。你也可以通过选择 `添加新卷` 来添加额外的卷。如图 4-25 所示。

   ![A429849_1_En_4_Fig25_HTML.jpg](img/A429849_1_En_4_Fig25_HTML.jpg)

   图 4-25. 配置存储

8. 点击 `下一步：添加标签`。

9. 在 `添加标签` 页面上，你可以定义一个键/值对。此处留空，如图 4-26 所示。

   ![A429849_1_En_4_Fig26_HTML.jpg](img/A429849_1_En_4_Fig26_HTML.jpg)

   图 4-26. 配置标签

10. 点击 `下一步：配置安全组`。

11. 在 `配置安全组` 页面，选择 `选择现有安全组` 选项。然后从结果列表中选择我们在上一节创建的安全组，如图 4-27 所示。你这里的值可能和我的不同。

    ![A429849_1_En_4_Fig27_HTML.jpg](img/A429849_1_En_4_Fig27_HTML.jpg)

    图 4-27. 配置安全组

12. 接下来，点击 `审核和启动`。

13. 在 `审核实例启动` 页面上，检查所有配置。如果满意，点击 `启动`。

14. 系统会提示你选择现有密钥对或创建新的密钥对。由于我没有密钥对，我选择创建一个新的密钥对，如图 4-28 所示。此密钥对将用于通过 SSH 连接到 AWS 实例。

    ![A429849_1_En_4_Fig28_HTML.jpg](img/A429849_1_En_4_Fig28_HTML.jpg)

    图 4-28. 创建新密钥对

15. 使用 `密钥对名称` 部分为新创建的密钥对命名。然后点击 `下载密钥对` 按钮下载密钥对。参见图 4-28。

16. 接下来，点击 `启动实例`。执行此操作后，将会显示 `启动状态` 页面。点击 `查看实例` 按钮。

17. 或者，你可以通过点击左侧导航栏中的 `实例` 来查看你的实例。最初，实例状态为 `待处理`，稍后将变为 `运行中`。如图 4-29 所示。

    ![A429849_1_En_4_Fig29_HTML.jpg](img/A429849_1_En_4_Fig29_HTML.jpg)

    图 4-29. 实例状态

18. 一旦状态变为运行中，你的实例就可供使用了。

### 连接到 AWS 实例

要连接到你的实例，需要知道实例的 `公有 DNS` 或 `公有 IP`。你可以在 `实例` 页面的 `描述` 选项卡下找到这些详细信息。参见图 4-30。

![A429849_1_En_4_Fig30_HTML.jpg](img/A429849_1_En_4_Fig30_HTML.jpg)

图 4-30. 实例详情

你还需要使用你的密钥对通过 SSH 连接到你的实例。

#### 从 Windows 连接到 AWS 实例

请确保你的机器上安装了 `PuTTY` 和 `PuTTYgen` 应用程序。按照以下步骤使用 `PuTTY` 连接到你的实例。

1. 密钥对文件是 `.pem` 文件。`PuTTY` 不支持这种私钥格式 (`.pem`)。因此，我们将使用 `PuTTYgen` 将 (`.pem`) 密钥转换为 `PuTTY` 所需的格式 (`.ppk`)。

2. 打开`PuTTYgen`应用程序。按照图 4-31 操作。

   1. 从菜单中，点击`文件` ➤ `载入私钥`来加载`.pem`文件。

   2. 确保将`要生成的密钥类型：`选为`SSH-2 RSA`。

   3. 不要设置任何密码短语。

   4. 点击`保存私钥`按钮下载`.ppk`文件。

      ![A429849_1_En_4_Fig31_HTML.jpg](img/A429849_1_En_4_Fig31_HTML.jpg)

      图 4-31. 将`.pem`文件转换为`.ppk`文件

3. 现在再次打开`PuTTY`应用程序。按照图 4-32 和图 4-33 操作。

   1. 在`类别`窗格中，进入`连接` ➤ `SSH` ➤ `认证`。在`认证参数`部分，点击`浏览`按钮选择我们在上一步生成的`.ppk`文件。

      ![A429849_1_En_4_Fig32_HTML.jpg](img/A429849_1_En_4_Fig32_HTML.jpg)

      图 4-32. 选择`.ppk`文件

   2. 在`主机名（或 IP 地址）`字段中，输入`<用户名>@<公有 DNS>`。

   3. 确保将`端口`值设置为`22`。

      ![A429849_1_En_4_Fig33_HTML.jpg](img/A429849_1_En_4_Fig33_HTML.jpg)

      图 4-33. 添加主机名和端口

   4. 点击`打开`以访问 AWS 实例。

#### 从 Linux 机器连接到 AWS 实例

确保你将要访问 AWS 实例的机器上存有`.pem`文件。

1. 运行以下命令连接到你的 AWS 实例，如图 4-34 所示。

   ![A429849_1_En_4_Fig34_HTML.jpg](img/A429849_1_En_4_Fig34_HTML.jpg)

   图 4-34. 使用 SSH 连接到 AWS 实例

   ```
   ssh -i /path/my-key-pair.pem <username>@<Public DNS>
   ```

#### 安装 Jenkins 的最新稳定版本

在此处安装 Jenkins 与在任何 Ubuntu 机器上安装 Jenkins 的方法相同。

1. 首先，通过执行以下命令将密钥添加到你的系统：

   ```
   sudo wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
   ```

2. 现在，使用以下命令将仓库`http://pkg.jenkins.io/debian-stablebinary/`添加到位于`/etc/apt`的`sources.list`文件中：

   ```
   sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
   ```

3. 更新包索引：

   ```
   sudo apt-get update
   ```

4. 最后，使用以下简单命令安装 Jenkins：

   ```
   sudo apt-get install jenkins -y
   ```

5. 现在你可以使用以下 URL 访问 Jenkins：`http://<公有 DNS>:8080/`。或者使用`http://<公有 IP>:8080/`

## 小结

在本章中，我们学习了如何在基于类 Unix 操作系统的 Docker、云和裸机机器上安装 Jenkins Master。由于 Jenkins 在 Windows 上的安装非常简单，因此略过不提。

在下一章中，我们将详细了解如何使用 Jenkins Pipeline Job 实现流水线即代码，以及使用多分支 Pipeline Job 实现 Jenkins 多分支支持。