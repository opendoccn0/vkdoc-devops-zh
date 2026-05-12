# Docker 企业版/Mirantis Kubernetes 引擎安装

在本章中，你将学习如何安装 Docker 企业版 (Docker EE)。由于 Mirantis 收购了 Docker，它正在将其重新命名为 Mirantis Kubernetes Engine (MKE)。安装过程非常复杂且步骤众多。通常在某一步你会收到一个错误。不要惊慌。在本章中，你将学习如何解决它并正确安装。

Docker EE 包含三个组件：

* Docker EE
* UCP（统一控制平面）
* DTR（Docker 可信仓库）

在本章中，你将学习如何安装所有这三个组件。因此，本章将涵盖以下主题：

* 安装 Docker EE 引擎。这是一个简单的步骤，仅需两条命令。
* 安装带 Kubernetes 的 UCP。这是比较棘手的部分。
* 安装 DTR。同样，这是一个简单的步骤。

## 在 Windows Server 2016 上安装 Docker EE

我选择在 Windows Server 2016 或更高版本上安装 Docker EE，因为 Docker EE 是免费安装的。对于其他操作系统，你必须购买计划才能安装引擎。你可以查看 Docker 文档以获得相关信息，网址是 [`https://docker-docs.netlify.app/install/windows/docker-ee/`](https://docker-docs.netlify.app/install/windows/docker-ee/)。

要安装 Docker EE，你可以在 Windows PowerShell 窗口或（如果你安装了）GIT 窗口中运行以下两条命令，如代码清单 6-1 所示。

```
Install-Module DockerProvider -Force
Install-Package Docker -ProviderName DockerProvider -Force
代码清单 6-1
在 Windows Server 2016 或更高版本上安装 Docker EE 的命令
```

如果 Docker 守护进程没有自动启动，请在 PowerShell 中运行以下命令：

`& 'C:\Program Files\Docker\dockerd.exe'`

### 测试安装

让我们测试安装，以确保 Docker 引擎已正确安装。你可以通过运行一个容器来做到这一点，如代码清单 6-2 所示。图 6-1 显示了输出结果。

![](img/519734_1_En_6_Fig1_HTML.jpg)

图 6-1

测试安装

```
$ docker container run hello-world:nanoserver
代码清单 6-2
运行 hello-world 容器以验证引擎安装正确
```

注意

你不会直接与 Docker EE 交互。相反，你将使用 UCP。



## 安装 UCP

在安装 UCP 之前，你需要先在 swarm 中创建几个节点。因此，我们需要下载 Docker Machine，以便在同一台计算机上创建节点。请从此处下载 Docker Machine：[`https://github.com/docker/machine/releases/`](https://github.com/docker/machine/releases/)。将下载的文件添加到你的文件夹中，并将其重命名为 `docker-machine`。接下来，在 Hyper-V 上创建一个集群。在 Hyper-V 管理器中创建一个外部虚拟交换机。你可以按照以下教程在 Hyper-V 上创建外部交换机：[`https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines`](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines)。

在接下来的章节中，你将学习如何使用 Docker Machine 逐步创建虚拟机（VM），并附有截图。

现在，我们将继续在 UCP 中安装 Kubernetes 的步骤。我们首先安装一台虚拟机，并在其上创建 UCP 节点，如步骤 1 所示，之后会再添加更多虚拟机来安装 DTR。

### 步骤 1：创建第一台虚拟机

我们必须将 Hyper-V 的内存增加到 4GB 以上；否则 UCP 将无法安装。如果我们没有指定内存大小而使用默认值，Docker 会报错，提示内存不足，无法安装 UCP。要创建虚拟机，请运行以下命令。

```
$ docker-machine create -d hyperv --hyperv-virtual-switch "" --hyperv-memory 15000 
$ docker-machine ls
清单 6-3
创建一个内存大于默认值的虚拟机，然后列出这些虚拟机
```

在清单 6-3 中，我们使用 `docker-machine create` 命令创建虚拟机。为了指定虚拟机驱动，我们使用了 `-d hyperv` 选项。然后，使用 `--hyperv-virtual-switch "<外部交换机名称>"` 指定我们之前创建的外部交换机名称。最关键的一步是通过添加 `--hyperv-memory 15000` 来增加内存。最后，给这台机器命名，例如 `kuber1`、`myvm1` 或 `trial1`。当你运行清单 6-3 时，输出结果将如图 6-2 所示。

![](img/519734_1_En_6_Fig2_HTML.png)

图 6-2

创建你的第一台虚拟机

Docker 引擎将为你创建这台机器并为其生成一个 IP。为了验证机器创建成功并获取其 IP，请运行 `docker-machine ls` 列出集群中的所有虚拟机。

如需更多信息，请查阅 Docker 文档，地址是 [`https://docs.docker.com/machine/drivers/hyper-v/`](https://docs.docker.com/machine/drivers/hyper-v/)。

如果你想为虚拟机指定一个特定的 IP 而不是使用自动生成的 IP，你可以使用 `sudo ifconfig` 命令，如清单 6-4 所示。然后使用 `regenerate-certs` 重新生成机器证书。最后，再次使用 `docker-machine ls` 列出虚拟机，以验证你分配的 IP。

```
$ docker-machine ssh  "sudo ifconfig eth0 "
$ docker-machine regenerate-certs 
$ docker-machine ls
清单 6-4
为你的虚拟机设置特定 IP
```

如果执行 `ifconfig` 后耗时过长，请点击 `Ctrl+C` 或 `Ctrl+X` 或 `Ctrl+Z` 退出并继续后续步骤。如需更多信息，可以查阅以下网站：

[`https://stackoverflow.com/questions/34336218/is-there-a-way-to-force-docker-machine-to-create-vm-with-a-specific-ip`](https://stackoverflow.com/questions/34336218/is-there-a-way-to-force-docker-machine-to-create-vm-with-a-specific-ip)

适用于 VirtualBox（而非 Hyper-V）：[`https://stackoverflow.com/questions/32639765/how-do-i-create-a-docker-machine-with-a-specific-url-using-docker-machine-and-vi/32649678`](https://stackoverflow.com/questions/32639765/how-do-i-create-a-docker-machine-with-a-specific-url-using-docker-machine-and-vi/32649678)

### 步骤 2：初始化 Swarm 并添加节点

创建好虚拟机后，让我们开始创建我们的集群。我们将 `ssh` 登录到虚拟机，并使用 `docker swarm init` 初始化 swarm，如清单 6-5 所示。

```
$ docker-machine ssh  "docker swarm init --advertise-addr "
$ docker-machine ssh  "docker node ls"
清单 6-5
初始化一个 swarm
```

要指定虚拟机，我们必须使用其 IP 地址作为 `--advertise-addr` 选项的输入。Docker 引擎会标明此节点当前为管理节点，如图 6-3 所示。同时，它还会生成一个长令牌，用于将工作节点添加到你的 swarm。我们稍后将使用此命令在另一台虚拟机上创建另一个节点，并在其上安装 DTR。请记住，我们不能在同一节点上同时安装 UCP 和 DTR。

![](img/519734_1_En_6_Fig3_HTML.jpg)

图 6-3

初始化一个 swarm

为了验证此步骤是否执行成功，请使用 `docker node ls` 命令列出集群中的节点。

要添加另一个节点（我们稍后将用来安装 Docker 可信仓库），请运行 `docker-machine create -d hyperv --hyperv-virtual-switch "<外部交换机名称>" <机器名称>` 来创建一台新的虚拟机。请注意，这次你不需要增加内存大小，因此请移除 `--hyperv-memory 15000 <机器名称>` 选项。

要将第二个节点添加到集群，请复制图 6-3 中生成的令牌，然后使用 `docker-machine ssh <机器名称> "docker swarm join –token <令牌> <机器 IP>"` 粘贴它。Docker 守护进程将显示一条消息，表明此节点已作为工作节点添加到 swarm 中。

### 步骤 3：安装 UCP 3.0.0 版本

现在，我们已在第一台虚拟机上有了第一个节点。因此我们已准备好安装 UCP。UCP 只是一个容器，我们将从 [`http://hub.docker.com`](http://hub.docker.com) 的镜像中运行它。拉取 UCP 镜像并运行它，如清单 6-6 所示。如果你没有先拉取镜像，也没问题；引擎会在从中创建容器之前自动为你拉取。

```
$ docker-machine ssh 
$ docker container run --rm -it --name ucp  -v /var/run/docker.sock:/var/run/docker.sock docker/ucp:3.0.0 install  --swarm-port 2400 –interactive
清单 6-6
从 docker/ucp:3.0.0 运行 UCP 容器
```

我们将使用 `docker-machine ssh <机器名称>` 来 `ssh` 登录虚拟机。拉取 UCP 镜像 `docker/ucp:3.0.0` 并运行它。`--rm` 选项用于在容器停止运行时自动移除它。`-it` 选项用于交互式终端。`--name` 选项用于为容器命名，而不是使用 Docker 默认自动生成的 `形容词 _ 名词` 格式名称。`-v` 选项用于指定主机和容器内的卷路径。然后使用 `docker/ucp:3.0.0` 镜像中的 `install` 命令。你可以使用 3.0.0 或更高版本。在此之前，UCP 只有一个编排器——swarm。从 3.0.0 版本开始，Kubernetes 被添加为 UCP 中的另一个编排器。然后在 `--swarm-port` 选项中指定 swarm 端口为 2400。`-interactive` 选项用于能够输入登录名、密码以及集群中其他节点的 IP 等值。

然而，会生成一个挂载错误，如图 6-4 所示。不要惊慌；在步骤 4 中，我们将解决这个挂载错误。解决起来很容易。

![](img/519734_1_En_6_Fig4_HTML.jpg)

图 6-4

运行 UCP，将生成一个挂载错误。



### 步骤 4：挂载问题

要解决此挂载错误，您需要共享一些将安装 Kubernetes 的文件夹。您可以通过运行列表 6-7 中的命令来实现。您可以在 [`https://github.com/kubernetes/kubernetes-anywhere/issues/88`](https://github.com/kubernetes/kubernetes-anywhere/issues/88) 阅读更多关于此挂载问题的信息。

```
$ sudo mount -o bind /var/lib/kubelet /var/lib/kubelet
$ sudo mount --make-shared /var/lib/kubelet
$ sudo mount --make-shared /
列表 6-7
共享文件夹
```

列表 6-7 的输出如图 6-5 所示。

![](img/519734_1_En_6_Fig5_HTML.jpg)

**图 6-5** 解决挂载问题。

### 步骤 5：重新安装 UCP 版本 3.0.0

通过共享文件夹解决挂载问题后，从 `docker/ucp:3.0.0` 镜像重新创建 UCP 容器，如列表 6-8 所示。这与我们在步骤 3 中使用的命令相同。在安装过程中，当系统提示时，请输入您的用户名和密码。

```
$ docker container run --rm -it --name ucp  -v /var/run/docker.sock:/var/run/docker.sock   docker/ucp:3.0.0 install  --swarm-port 2400 –interactive
列表 6-8
重新创建 UCP 容器
```

列表 6-8 的输出如图 6-6 所示。

![](img/519734_1_En_6_Fig6_HTML.png)

**图 6-6** 安装 UCP

恭喜！您已正确安装 UCP。您可以通过在浏览器中输入 `http://<UCP node IP>/443` 访问它。您可以通过 UCP 容器的 443 端口访问 UCP 界面/服务。输入您的用户名和密码。系统会要求您上传许可证或跳过。您可以跳过，但登录后，您会发现并非所有功能都已启用。因此，请继续执行步骤 6。

### 步骤 6：上传许可证

在 Mirantis 收购 Docker 之前，您可以下载一个 30 天的免费试用许可证来体验 Docker EE。现在，直到编写本书时，此选项已不再可用。也许很快，Mirantis 会改变其营销计划并恢复此选项。目前，您可以从 [`http://engyfoda.com/docker_subscription.lic`](http://engyfoda.com/docker_subscription.lic) 下载我的许可证并使用它。

### 步骤 7：安装 Kubernetes CLI

现在，您可以开始使用图形用户界面（GUI）了。然而，最佳实践是安装 Kubernetes 客户端（CLI），以便能够在 shell 中编写 Kubernetes 命令。要安装 Kubernetes CLI，请在左侧菜单中，单击 **admin** ➤ **My Profile** ➤ **New Client Bundle**，如图 6-7 所示。一个 ZIP 文件将被下载到您的 Windows `Downloads` 文件夹中。

![](img/519734_1_En_6_Fig7_HTML.png)

**图 6-7** 生成新的客户端捆绑包

要将此 ZIP 文件从您的本地 Windows 机器传输到虚拟机，您需要使用 `SCP` 命令，如列表 6-9 所示。系统会要求您输入密码。始终输入 `tcuser`。

一条消息将表明文件已传输。要验证这一点，请使用 `SSH` 登录到您的虚拟机，并使用 `ls` 命令列出虚拟机上的所有文件。ZIP 文件会列出来。现在，使用 `unzip` 命令解压它，并运行保存在 ZIP 文件中的 shell 文件 `env.sh`。

```
cd Downloads/
docker-machine scp ucp-bundle-admin.zip :~
docker-machine ssh 
ls
unzip ucp-bundle-admin.zip
eval "$(<env.sh)"
列表 6-9
使用 SCP 将 ZIP 文件从 Windows 传输到虚拟机
```

如果没有错误，您可以继续执行步骤 8。但是，如果 `SCP` 产生错误，如图 6-8 所示，您需要使用 `ssh-keygen -R <VM IP>` 为虚拟机重新生成密钥，如列表 6-10 所示。从 `SCP` 命令开始重新运行上一步，并输入密码 `tcuser`。最后，解压文件。

![](img/519734_1_En_6_Fig8_HTML.png)

**图 6-8** SCP 错误

您可以通过运行 `docker-machine ls` 命令来获取管理节点的 IP 地址。它将列出节点及其 IP 地址。

```
$ ssh-keygen -R 
docker-machine scp ucp-bundle-admin.zip :~
docker-machine ssh 
ls
unzip ucp-bundle-admin.zip
eval "$(<env.sh)"
列表 6-10
解决 SCP 错误
```

### 步骤 8：通过 curl 安装 kubectl 二进制文件

安装 Kubernetes CLI 后，使用 `curl` 命令安装 `kubectl` 二进制文件，如列表 6-11 所示。有关更多信息，您可以查看 [`https://v1-11.docs.kubernetes.io/docs/tasks/tools/install-kubectl/`](https://v1-11.docs.kubernetes.io/docs/tasks/tools/install-kubectl/) 上的文档。在列表 6-11 中，有两个指向不同站点的 `curl` 命令。您可以使用其中一个来安装 `kubectl`。

```
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.8.3/bin/linux/amd64/kubectl
$ chmod +x ./kubectl
$ sudo mv ./kubectl /usr/local/bin/kubectl
$ kubectl cluster-info
列表 6-11
通过 curl 安装 kubectl 二进制文件
```

运行 `curl` 命令后，运行 `chmod` 命令，如列表 6-11 所示。然后将二进制文件移动到文件夹 `/usr/local/bin/kubectl`。最后，通过获取集群信息来验证 `kubectl` 是否已正确安装，如图 6-9 所示。如果您同时收到了 `Kubernetes master` 和 `KubeDNS` 的地址，则安装正确。

![](img/519734_1_En_6_Fig9_HTML.jpg)

**图 6-9** 通过 curl 安装 kubectl 二进制文件

如果不是，并且您只收到了 `Kubernetes master` 的地址而未显示 `KubeDNS`，请从尝试另一个 `curl` 路径开始，重新运行列表 6-11 中的步骤。

通过运行两个 `kubectl` 命令来获取其版本并获取帮助，以验证您是否正确安装了 `kubectl`，如列表 6-12 所示。

```
$ kubectl version
$ kubectl --help
列表 6-12
验证 kubectl 安装
```

列表 6-12 的输出如图 6-10 所示。

![](img/519734_1_En_6_Fig10_HTML.png)

**图 6-10** 验证您是否正确安装了 kubectl



## 安装 DTR

如前所述，我们无法在 UCP 所在节点上安装 DTR。因此，你的 Swarm 必须拥有多个节点才能安装 UCP 和 DTR。要在 Swarm 中创建另一个工作节点，需要运行初始化 Swarm 时生成的命令，如图 6-3 所示。请在 Shell 中运行。

拥有另一个节点后，请前往 UCP Web 界面 ➤ admin（管理） ➤ Admin Settings（管理设置） ➤ DTR。在 DTR external URL（DTR 外部 URL）中填写第二个节点的 IP。在 UCP node（UCP 节点）中选择第二个节点。勾选 PEM-CA。然后复制生成的代码。它应如下所示：

```
docker run -it --rm docker/dtr install  --dtr-external-url 172.19.96.242  --ucp-username admin  --ucp-url https://172.19.96.245  --ucp-ca "-----BEGIN CERTIFICATE-----
MIIBgDCCASegAwIBAgIUUl8U5EBlbgYqM21rJtiMBQlL2IswCgYIKoZIzj0EAwIw
HTEbMBkGA1UEAxMSVUNQIENsaWVudCBSb290IENBMB4XDTE4MTIyMDAyMDMwMFoX
DTIzMTIxOTAyMDMwMFowHTEbMBkGA1UEAxMSVUNQIENsaWVudCBSb290IENBMFkw
EwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEmWoEwB0NKbFOkaHTJCkmP/D15uJBnCYN
2ArYZGfvhOKwP9kWUsGXkjNPuc1Wik4M+/GVLYeqYPepQUO8Roe0xqNFMEMwDgYD
VR0PAQH/BAQDAgEGMBIGA1UdEwEB/wQIMAYBAf8CAQIwHQYDVR0OBBYEFJaNEWv6
gqTsvIWHsansdoxeZZJtMAoGCCqGSM49BAMCA0cAMEQCIGdkztU1MNNDVl3hxELw
vlK5zo4WBpcGAnFDW0jz9toTAiAIFLTOLsfef0v/Cj5ha787FLG9ifefJH4IP7iM
YQepkg==
-----END CERTIFICATE-----
"
```

前往 Shell，使用 `docker-machine ssh <用于 DTR 的第二个节点>` SSH 登录到第二个节点，并粘贴上一步生成的包含证书编码的代码。此命令会从 DTR 镜像 `docker/dtr` 运行一个容器。该命令的其余部分包含了我们在 UCP Web 界面中所做的选择。DTR 应使用 TLS 针对 `<second node url=""` 进行安装，如图 6-11 所示。

![](img/519734_1_En_6_Fig11_HTML.jpg)

图 6-11

安装 DTR

### 从两个节点的 CLI 验证登录

成功安装 DTR 后，我们需要确保能够使用步骤 5 中创建的用户名和密码登录到 UCP 和 DTR 这两个节点。使用 Docker login `$docker login <DTR IP>`。输入用户名和密码。应显示登录成功，如图 6-12 所示。

![](img/519734_1_En_6_Fig12_HTML.png)

图 6-12

从两个节点的 CLI 验证登录

然后，通过打开一个新的 Shell 窗口并使用 `docker login <UCP IP>` 来验证您可以登录到 UCP 节点。输入用户名和密码。应显示登录成功，如图 6-12 所示。

### 从 UCP Web 界面验证 DTR 安装

我们还需要从 UCP Web 界面验证 DTR 是否正确安装。为此，请前往之前打开 UCP 的浏览器。点击左侧菜单 Admin Settings（管理设置） ➤ DTR。您应该会看到 DTR IP，而不是菜单项（如图 6-13 所示），这表明 DTR 已在该 URL 下安装。复制此 URL。然后在浏览器中打开一个新标签页并粘贴。

![](img/519734_1_En_6_Fig13_HTML.png)

图 6-13

从 UCP Web 界面验证 DTR 安装

在该新标签页中，DTR 应能打开并显示如图 6-14 所示。

![](img/519734_1_En_6_Fig14_HTML.png)

图 6-14

DTR

## 本章小结

本章介绍了在 Windows Server 和 Hyper-V 上安装 Docker EE、UCP 和 DTR 的步骤。DCA 考试不包含这些步骤的问题。但是，如果这三个组件没有成功运行，就无法继续后续章节的学习。到目前为止，我还没有找到一本涵盖安装步骤以及如何解决生成的错误（Docker 文档中也未提及）的书籍。我是在实践中艰难地学到本章内容和这些步骤的。因此，我决定在本章中记录下来，以省去读者可能遇到的麻烦。

