# 使用 fleet 在集群上启动容器

在本节中，我们将研究如何使用`fleet`单元文件在集群上启动容器。`Fleet`决定容器应部署在哪个主机上。按照以下步骤使用单元文件在我们的集群中启动一个容器。


```markdown

### 1. 创建并提交单元文件

1.  在 `core1` 上创建一个名为 `hello-world.service` 的单元文件，并复制“单元文件”部分中的代码片段。

2.  创建完成后，使用以下 `fleetctl` 命令将单元文件提交到集群中进行调度。

    **注意**：请确保在包含服务文件的目录下运行 `fleetctl` 命令，或者如果在其他位置运行，请提供文件的完整路径。

    ```bash
    fleetctl submit hello-world.service
    ```

    ![](img/00296.jpeg)

    现在，一个单元文件已提交给 `fleet`，等待被调度到集群中的某个主机上。

    运行以下 `fleetctl` 命令启动该服务。

    ```bash
    fleetctl start hello-world.service
    ```

    ![](img/00297.jpeg)

    我们已在集群上成功启动了一个服务。可以使用以下 `fleetctl` 命令列出正在运行的服务，该命令会显示有关该服务的所有信息及其所在的主机。

    ```bash
    fleetctl list-units
    ```

    ![](img/00298.jpeg)

    我们的 `hello-world` 服务会无限循环地输出 `hello world`。要检查该服务的输出，请在 `core1` 上运行以下 `fleetctl` 命令。

    ```bash
    fleetctl journal hello-world.service
    ```

### 2. 扩展 Fleet 单元

你可以扩展 Fleet 单元以实现高可用性服务。为此，需要创建同一服务的多个单元文件，并使用 `X-Fleet` 头部。在 `X-Fleet` 头部中，我们将定义这些单元之间的关系。

假设我们希望三个 Nginx 服务运行在不同的主机上。为此，我们需要在 `X-Fleet` 头部中指定一个参数 `X-Conflicts=nginx*.service`，这将确保这三个实例永远不会运行在集群中的同一台主机上。

下面查看一个以高可用模式运行 Nginx 容器的演示。

#### Nginx 单元文件

我们将通过单元文件使用 `Dockerfile/nginx` 公共镜像来运行 `nginx` 服务器。在该单元文件中，我们将添加 `X-Fleet` 头部（这在我们之前部署的 `hello-world` 服务中是未曾有的）。`X-Fleet` 确保所有 nginx 服务将分布在集群中。

按照以下步骤启动一个高可用性的 Nginx 服务。

1.  创建三个单元文件，分别命名为 `nginx.1.service`、`nginx.2.service` 和 `nginx.3.service`，并将以下代码片段的内容复制到这三个文件中。

    ```ini
    [Unit]
    Description=Hello World
    After=Docker.service
    Requires=Docker.service

    [Service]
    EnvironmentFile=/etc/environment
    ExecStartPre=/usr/bin/etcdctl set /test/%m ${COREOS_PUBLIC_IPV4}
    ExecStart=/usr/bin/Docker run -P --name nginx --rm Dockerfile/nginx
    ExecStop=/usr/bin/etcdctl rm /test/%m
    ExecStop=/usr/bin/Docker kill test

    [X-Fleet]
    X-Conflicts=nginx*.service
    ```

2.  我们应该有如下所示的三个单元文件。

    ![](img/00299.jpeg)

3.  为了启动这三个服务，我们将使用通配符来启动名称以 `nginx` 开头的服务。运行以下命令启动这三个服务。

    ```bash
    fleetctl start nginx*
    ```

    ![](img/00300.jpeg)

4.  你可以使用 `fleetctl journal` 命令查看服务的日志，如下所示。

    ```bash
    fleetctl journal nginx.1.service
    ```

    ![](img/00301.jpeg)

5.  要销毁所有 nginx 服务，请使用如下所示的 `destroy` 命令。

    ```bash
    fleetctl destroy nginx*
    ```

    ![](img/00302.jpeg)

### 3. 网络、安全与 API

在本章中，我们将学习 Docker 的高级网络、安全性和 API。

#### Docker 网络

当你创建一个容器时，Docker 会创建一个名为 `docker0` 的虚拟接口。Docker 会从地址池中查找一个尚未分配给其他容器的 IP 地址，并将其分配给 `docker0`。Docker 为容器分配的 CIDR 地址块是 `172.17.43.1/16`。

##### `docker0` 接口：

`docker0` 被视为一个虚拟以太网桥，能够向连接到它的任何网络接口发送和接收数据包。这是 Docker 容器能够与主机以及其他容器进行交互的方式。

创建一个容器时，Docker 会创建一对“对端”接口，它们就像一根管子的两端。如果你在一端发送数据包，它将到达接口的另一端。因此，当创建“对端”接口时，一端将充当容器的 `eth0`，另一端将暴露给具有唯一名称（以 `veth` 开头）的命名空间。这个 `veth` 接口连接到 `docker0` 桥接器，从而形成一个虚拟子网，供容器之间相互通信。

##### 网络配置选项：

Docker 提供了许多用于配置网络的选项。大多数命令仅在 Docker 服务器启动时有效，在 Docker 服务运行状态下不会生效。

以下是用于修改 Docker 网络设置的选项：

1.  `-b BRIDGE`: 此选项用于显式指定 Docker 桥接器。
2.  `--bip=CIDR`: 此选项更改分配给 Docker 的默认 CIDR。
3.  `--fixed-cidr=CIDR`: 用于限制来自 `docker0` 子网的 IP 地址。
4.  `-H SOCKET`: 使用此选项可以指定 Docker 守护进程应从哪个通道接收命令。例如，主机 IP 地址或通过 tcp 套接字。
5.  `--ip=IP_ADDRESS`: 用于设置 Docker 绑定地址。

##### DNS 配置

有四个选项可以修改容器的 DNS 配置。

1.  `-h HOSTNAME`: 此选项用于设置主机名。主机名将写入容器的 `/etc/hostname` 文件中。在容器外部无法查看该主机名。
2.  `--link=CONTAINER_NAME:ALIAS`: 此选项允许我们为容器创建另一个可用于链接的名称。该名称将指向容器的 IP 地址。
3.  `--dns=IP_ADDRESS`: 此选项将在 `/etc/resolv.conf` 文件中创建一个服务器条目。
4.  `--dns-search=DOMAIN`: 此选项用于设置 DNS 搜索域。

##### 容器与外部世界的通信

有一个因素决定了容器是否应该与外部世界通信，即 `ip_forward` 参数。该参数应设置为 `1`，以便在容器之间转发数据包。默认情况下，Docker 将 `--ip-forward` 参数设置为 `true`，并且 Docker 会将 `ip_forward` 参数设置为 `1`。

在 Docker 主机上执行以下命令，检查 `ip_forward` 参数的值。

```bash
cat /proc/sys/net/ipv4/ip_forward
```

![](img/00303.jpeg)

从输出中可以看到，`ip_forward` 值被设置为 `1`。

##### 容器间通信

默认情况下，所有容器都连接到 `docker0` 桥接器，这允许所有容器之间互相发送和接收数据包。

Docker 通过向 `iptables` 的 `FORWARD` 链添加 `ACCEPT` 策略来实现这一点。如果在 Docker 守护进程启动时设置值 `--icc=false`，Docker 将向 `FORWARD` 链添加 `DROP` 策略。

如果设置 `--icc=false`，Docker 容器将无法相互通信。你可以通过使用 `--link=container-name:alias` 将容器链接在一起来解决这个问题。

在你的 Docker 主机上执行以下命令，检查 `iptables` 的 `FORWARD` 策略。

```bash
sudo iptables -L -n
```

![](img/00304.jpeg)

上面的输出显示了默认的 `ACCEPT` 策略。

##### 构建你自己的桥接器

默认情况下，Docker 使用 `docker0` 桥接器。你可以使用 `-b BRIDGE` 参数为 Docker 使用自定义桥接器。

让我们看看如何为 Docker 分配自定义桥接器。

如果你的 Docker 主机正在运行，执行以下命令停止 Docker 服务器并关闭 `docker0` 桥接器。

**注意**：如果你的 Docker 主机上未安装 `bridge-utils`，请在执行以下命令前使用 `sudo apt-get install bridge-utils` 命令进行安装。

```bash
sudo service docker.io stop
sudo ip link set dev docker0 down
sudo brctl delbr docker0
```

![](img/00305.jpeg)

执行以下命令，创建新的桥接器并关联 CIDR 地址块。

```bash
sudo brctl addbr bridge0
sudo ip addr add 192.168.5.1/24 dev bridge0
sudo ip link set dev bridge0 up
```

![](img/00306.jpeg)

```


执行以下命令，检查我们的新网桥是否已配置并正在运行：

`ip addr show bridge0`

![](img/00307.jpeg)

从输出中，您可以看到我们的新网桥已配置并正在运行。

现在，使用以下命令将新网桥配置添加到 Docker 默认配置中，并启动 Docker 服务：

`echo 'DOCKER_OPTS="-b=bridge0"' >> /etc/default/docker`

`sudo service docker.io start`

![](img/00308.jpeg)

## Docker 安全

在本节中，我们将讨论 Docker 重点关注的几个主要安全领域及其重要性。由于 Docker 使用 Linux 容器，我们也将结合 Linux 容器的上下文来讨论安全性。

在本书的前几章中，我们了解到通过执行 `docker run` 命令来启动和运行一个容器。然而，实际发生的过程如下：

1.  `docker run` 命令被发起。
2.  Docker 使用 `lxc-start` 来执行 `run` 命令。
3.  `Lxc-start` 为容器创建一组命名空间和控制组。

让我们回顾一下命名空间的含义。命名空间是第一层隔离机制，任何两个容器都无法看到或修改彼此内部运行的进程。每个容器都被分配了一个独立的网络栈，因此，一个容器无法访问另一个容器的套接字。

要允许容器之间的 IP 流量，您必须为容器指定公共 IP 端口。

控制组是一个关键组件，具有以下功能：

1.  负责资源核算和限制。
2.  提供与 CPU、内存、I/O 和网络相关的指标。
3.  尝试避免某些拒绝服务（DoS）攻击。
4.  为多租户平台启用特性。

## Docker 守护进程的攻击面

Docker 守护进程以 root 权限运行，这意味着存在一些需要特别关注的方面。以下是关于安全性的几点说明：

1.  应将 Docker 守护进程的控制权仅授予授权用户，因为 Docker 允许在没有限制访问权限的情况下与客户容器共享目录。
2.  REST API 端点现在支持 UNIX 套接字，从而防止跨站脚本攻击。
3.  REST API 可以通过 HTTP 暴露，但需使用适当的受信任网络和 VPN。
4.  将 Docker 专门运行在一台服务器上（完成后），隔离所有其他服务。
5.  当进程在容器中以非特权用户运行时，可以保持良好的安全级别。
6.  可以使用 AppArmor、SELinux、GRSEC 解决方案来提供额外的安全层。
7.  可以继承其他容器化系统的安全特性。

Docker 中需要考虑的一个重要方面是，在 Linux 中并非所有内容都是命名空间化的。如果您想访问运行虚拟机的宿主内核，您需要突破虚拟机、虚拟机监控程序，然后才是内核。但在容器中，您直接与内核通信。

## 将容器视为常规服务

容器应该像运行常规服务一样对待。如果您在系统中运行 Apache Web 服务器，您会遵循一些安全实践来确保服务安全运行。如果您在容器中运行相同的服务，您需要遵循同样的安全措施来保护您的应用程序。仅仅因为它在容器中运行，并不意味着它是安全的。在容器中运行应用程序时，请考虑以下几点：

1.  尽快放弃特权。
2.  所有服务应尽可能以非 root 用户身份运行。
3.  将容器内的 root 视为与容器外的 root 同等对待。
4.  不要从公共注册表中运行随机的容器，这可能会破坏您的系统。始终使用官方和受信任的镜像。建议开始为容器部署构建您自己的镜像。

## 是什么让 Docker 安全

以下是使 Docker 变得安全的特性：



1.  只读挂载点：诸如`/sys`、`/proc/sys`、`/proc/irq`等文件在容器中以只读模式挂载。
2.  **权限**：容器中被移除了一些特定的 Linux 内核**权限**，以确保其不会修改系统内核的任何内容。例如，`CAP_NET_ADMIN`权限被移除，从而保证无法在容器内部对网络设置或 IPtables 进行任何修改。

## Docker 的安全问题

所有 Docker 容器都以 **root** 权限启动，并允许容器与主机共享文件系统。以下是让 Docker 更安全需要考虑的事项。

1.  将容器的 **root** 用户映射到主机的非 root 用户，以缓解从容器到主机的权限提升问题。
2.  允许 Docker 守护进程在无 root 权限下运行。

Linux 命名空间的最新改进使得 Linux 容器可以在没有 root 权限的情况下启动，但这一功能尚未在 Docker 中实现（截至本书写作时）。

## Docker 远程 API（版本 v1.15）

Docker 远程 API 取代了远程命令行界面（`rcli`）。为了演示 API 的工作方式，我们将使用 `curl` 工具来处理 `GET` 和 `POST` 方法。让我们来看一下各个 API 操作。

### 列出容器

REST 语法：`GET /containers/JSON`

要列出 Docker 主机中的所有容器，请运行以下命令。

```
curl  http://localhost:5000/containers/JSON?all=1
```

### 创建容器

要创建一个容器，请运行以下命令。

```
curl -X POST -H "Content-Type: application/JSON" -d \
'{"Hostname":"","Domainname": "","User":"","Memory":0,\
"MemorySwap":0,"CpuShares": 512,"Cpuset": "0,1","AttachStdin":false,\
"AttachStdout":true,"AttachStderr":true,"PortSpecs":null,"Tty":false,\
"OpenStdin":false,"StdinOnce":false,"Env":null,"Cmd":["date"],\
"Image":"Dockerfile/redis","Volumes":{"/tmp": {}},"WorkingDir":"",\
"NetworkDisabled": false,"ExposedPorts":{"22/tcp": {}},"RestartPolicy": \
{ "Name": "always" }}' http://localhost:5000/containers/create
```

### 检查容器

语法：`GET /containers/<container-id>/JSON`

您可以使用以下 API 请求来检查一个容器。

```
curl  http://localhost:5000/containers/d643811d3707/JSON
```

### 列出容器进程

语法：`GET /containers/<container-id>/top`

您可以使用以下 API 请求列出容器内部运行的进程。

```
curl  http://localhost:5000/containers/cc3c1f577ae1/top
```

### 获取容器日志

语法：`GET /containers/<container-id>/logs`

```
curl  http://localhost:5000/containers/cc3c1f577ae1/logs?stderr=1&stdout=1&timestamps=1&follow=1
```

### 导出容器

语法：`POST /containers/<container-id>/export`

您可以使用以下 API 请求导出容器的内容。

```
curl -o rediscontainer-export.tar.gz http://localhost:5000/containers/cache/export
```

### 启动容器

语法：`POST /containers/<container-id>/start`

您可以使用以下 API 请求启动一个容器。

```
curl -v -X POST  http://localhost:5000/containers/cache/start
```

### 停止容器

语法：`POST /containers/<container-id>/stop`

您可以使用以下 API 请求停止一个容器。

```
curl -v -X POST  http://localhost:5000/containers/cache/stop
```

### 重启容器

语法：`POST /containers/<container-id>/restart`

您可以使用以下 API 请求重启一个容器。

```
curl -v -X POST  http://localhost:5000/containers/cache/restart
```



### 终止容器

**语法：** `POST /containers/<容器 ID>/kill`

您可以通过以下 API 请求来终止一个容器。

```
curl -v -X POST http://localhost:5000/containers/cache/kill
```

![](img/00318.jpeg)

### 创建镜像

**语法：** `POST /images/create`

您可以通过以下 API 请求来创建一个镜像。

```
curl -v -X POST http://localhost:5000/images/create?fromImage=base&tag=latest
```

![](img/00319.jpeg)

### 检查镜像

**语法：** `GET /images/<镜像名称>/JSON`

您可以通过以下 API 请求来检查一个镜像。

```
http://localhost:5000/images/Dockerfile/redis/JSON
```

![](img/00320.jpeg)

### 获取镜像历史

**语法：** `GET /images/<镜像名称>/history`

您可以通过以下 API 请求来获取一个镜像的历史记录。

```
curl http://localhost:5000/images/Dockerfile/redis/history
```

![](img/00321.jpeg)

### 列出所有镜像

**语法：** `GET /images/<镜像名称>/history`

您可以通过以下 API 请求来列出 Docker 主机上的所有镜像。

```
curl http://localhost:5000/images/JSON
```

![](img/00322.jpeg)

### 删除镜像

**语法：** `DELETE /images/<镜像名称>`

您可以通过以下 API 请求来删除一个镜像。

```
curl -v -X DELETE http://localhost:5000/images/base
```

![](img/00323.jpeg)

### 搜索镜像

**语法：** `GET /images/search`

您可以通过以下 API 请求来搜索一个镜像。

```
curl http://localhost:5000/images/search?term=mongodb
```

![](img/00324.jpeg)

---

## 云容器服务

在本章中，我们将了解以下基于云的容器服务：

1. Google 容器引擎
2. Amazon 容器服务 (ECS)

### Google 容器引擎

Google 多年来一直在运营容器。容器引擎项目的灵感来源于 Google 在分布式环境中运行基于容器的应用程序的经验。在本书编写时，它仍处于 Alpha 阶段，因此暂不建议用于生产环境。

容器引擎在后台使用 `kubernetes` 集群来调度和管理容器。我们在上一章中已经学习了如何使用 `kubernetes`。容器引擎是构建在 `kubernetes` 集群之上的封装，通过它，您可以通过 Web 界面和 Google Cloud CLI 来创建 `kubernetes` 集群。

在本节中，我们将学习如何创建一个集群，并在容器引擎上部署一个示例 WordPress 应用程序。

**注意：** 要使用容器引擎，您需要拥有一个计算引擎账户并完成工作站的身份验证。如果您尚未配置工作站，可以参考前几章中的 `kubernetes` 部分。

#### 创建集群

在本节中，我们将学习如何通过 Web 界面和使用 `gcloud` CLI 来创建一个容器引擎集群。

##### 使用 Web 界面

通过 Web 界面创建集群非常简单，只需点击几次即可。按照以下步骤通过 Web 界面设置一个集群。

1. 登录计算引擎，在“计算”选项卡下找到“容器引擎”选项。点击该选项，您将看到“创建集群”选项。点击“创建集群”选项。

   ![](img/00325.jpeg)

2. 在下一个窗口中，输入集群配置所需的凭据。例如，集群大小和机器类型。输入所有必要信息后，点击“创建”选项。

   ![](img/00326.jpeg)

3. 系统将使用给定的凭据创建一个集群，集群的创建需要几分钟时间。

   ![](img/00327.jpeg)

##### 使用 `gcloud` CLI

另一种创建容器引擎集群的方法是通过 `gcloud` CLI。按照以下步骤通过命令行创建一个集群。



1.  当你安装 `google cloud sdk` 时，预览版组件并不会被包含在内。因此，你需要使用以下命令来更新预览版组件。

`sudo gcloud components update preview`

![](img/00328.jpeg)

2.  我们已经通过 Web 界面创建了一个集群。现在，让我们尝试使用以下命令通过 CLI 获取该集群的信息。

注意：请将 "Docker" 替换为你创建的集群名称，并将 "asia-east1-a" 替换为创建集群所在的区域名称。这些信息可以从 Web 界面获取。

`sudo gcloud preview container clusters describe docker --zone asia-east1-a`

![](img/00329.jpeg)

3.  设置两个环境变量 `$CLUSTER_NAME` 和 `$ZONE`，用于通过 CLI 创建集群，使用以下命令。

`gcloud preview container clusters create $CLUSTER_NAME --num-nodes 1 \`

`--machine-type g1-small --zone $ZONE`

![](img/00330.jpeg)

## 安装 kubecfg 客户端

工作节点需要安装 `kubecfg` 客户端，以便在集群上部署 Kubernetes Pod。

使用以下命令下载 `kubecfg` Linux 客户端。

`wget http://storage.googleapis.com/k8s/linux/kubecfg`

![](img/00331.jpeg)

使用以下命令更改 `kubecfg` 文件夹的权限，并将其移动到 `/usr/local/bin` 文件夹。

`chmod -x kubecfg`

`mv kubecfg /usr/local/bin`

![](img/00332.jpeg)

现在，我们已经完成了从 CLI 部署容器的所有配置。执行以下 `gcloud` 命令，从 `tutum/wordpress` 镜像部署一个 WordPress 容器。

`gcloud preview container pods --cluster-name $CLUSTER_NAME create wordpress \`

`--image=tutum/wordpress --port=80 --zone $ZONE`

![](img/00333.jpeg)

要获取刚刚创建的容器的信息，请执行以下 `gcloud describe` 命令。

`sudo gcloud preview container pods --cluster-name $CLUSTER_NAME describe wordpress`

![](img/00334.jpeg)

从输出中，你可以查看容器的 IP、状态和其他信息。状态显示它正在运行。

让我们尝试从浏览器访问 WordPress 应用程序。

注意：在集群中实例的网络设置中打开 80 端口，以便在浏览器中查看应用程序。

![](img/00335.jpeg)

现在，我们在容器引擎上运行了一个 WordPress 应用程序。

## Amazon 容器服务 (ECS)

Amazon Web Services 提供了一种名为 `ec2 container service` 的容器服务。在撰写本书时，它仍处于预览模式。在本节中，我们将讨论 `ec2 container service` 及其特性。

`EC2 container service` 是一个高度可扩展的容器管理服务。`ECS` 支持 Docker，并且可以管理任意规模的容器。该服务使得在集群中部署容器以运行分布式应用程序变得简单。`ECS` 具有以下特性。

1.  管理你的容器（元数据、实例类型等）
2.  将容器调度到你的集群上。
3.  将容器从几个扩展到数百个
4.  高性能，集群在 VPC 内运行。
5.  管理集群状态。使用简单的 API 调用，你可以启动和终止容器
6.  你可以通过从集中式服务查询集群来获取容器的状态。
7.  除了容器之外，你还可以利用其他 AWS 功能，例如安全组、ECS 卷、策略等，以增强安全性。
8.  你可以将集群中的容器分布到多个可用区
9.  无需第三方容器集群管理工具。
10. `ECS` 是一项免费服务，你只需为你使用的后端 `ec2` 资源付费。

## Docker 兼容性

`ec2 container service` 支持 Docker 平台。你可以在 ECS 集群中运行和管理你的 Docker 容器。`ECS` 集群中的所有 `ec2` 机器都预装了 Docker 守护进程。因此，无需额外配置服务器来设置 Docker 守护进程。你可以无缝地将容器从开发环境部署到 `ECS` 集群。

## 托管集群

Docker 容器部署中的一个挑战部分是集群管理和监控。`ECS` 通过处理所有复杂的集群配置，让你的工作变得异常轻松。你可以专注于容器部署及其任务，将所有复杂的集群配置交给 `ECS`。

## 编程控制

你可以使用 `ECS` 丰富的 API 特性将其与任何应用程序集成。集群管理和容器操作可以通过 `ECS API` 以编程方式进行管理。

## 调度器

`ECS` 拥有一个高效的调度器，负责将容器调度到集群上。调度器决定容器应该部署在哪个主机上。另一个有趣的 `ECS` 特性是，你可以开发自己的调度器，或者使用其他第三方调度器。

## Docker 仓库

你可以使用 Docker 公共注册表、你自己的私有注册表以及第三方注册表来进行镜像管理和容器部署。计划与 `ECS` 一起使用的注册表需要在用于容器部署的任务文件中指定。

现在，让我们来看看 `ECS` 的核心组件。

`Ec2 container service` 有四个主要组件：

1.  任务
2.  容器
3.  集群
4.  容器实例

## 任务

任务是用于调度容器的声明式 JSON 模板。任务是一组相关容器的分组。一个任务可以包含一到多个容器，这些容器之间可以存在链接、共享卷等关系。以下是一个任务定义的示例。

```
{

“family” : “Docker-website”,

“version” : “1.0”

“contianers” : [

<container definitions>

]}
```

## 容器定义

一个容器定义包含以下内容：

1.  容器名称
2.  镜像
3.  运行时属性（端口、环境变量等）

以下是一个容器定义的示例：

```
{

“name” : “dbserver” ,

“image” : “Ubuntu:latest”,

“portmappings” : [ { “contianerport” “ 3306 , “hostport” : 3308

}
```

## 集群

集群为你的任务提供资源池。它将所有容器实例分组。

## 容器实例

容器实例是一个安装了 `ECS` 代理的 `EC2` 实例，或者一个预装了 `ECS` 代理的 AMI。每个容器实例在启动时都会向集群注册自身。
