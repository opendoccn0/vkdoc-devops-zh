# 不可变基础设施与 Docker 安装指南

## 概述

在不可变基础设施中，每一次部署都基于镜像。如果新部署出现任何问题，都可以从保存的历史记录中轻松回滚。例如，在 Docker 中，镜像的每次更新都会保存为一个层。如果新部署出现问题，你可以轻松回滚到之前的层。

## 最佳实践

实现完全的不可变性并不实际。你可以在基础设施中分离可变层和不可变层，以实现更佳的应用部署。

在规划不可变基础设施时，需要考虑以下两点：

1. 将`持久化`层与不可变基础设施的应用部署层分离

2. 使用诸如 `chef`、`puppet`、`saltstack` 等聚合工具来管理`持久化`层

## 安装

在第 1 章和第 2 章中，我们学习了 Docker 的基础知识、架构、工作原理及核心组件。在本章中，我们将学习以下内容：

1. 在 Linux 平台上安装 Docker

2. 使用 `boot2Docker` 在 Windows 上安装 Docker

3. 通过从 Docker 公共仓库下载镜像来测试安装

4. Docker Hub

### 支持的平台

Docker 可以安装在所有基于 Linux 和 UNIX 的操作系统上。对于 Windows 和 Mac，可以使用 `boot2Docker` 和 `vagrant` 等特殊封装工具来进行 Docker 部署。以下是 Docker 支持的主要平台：

1. Mac OS

2. Debian

3. RHEL

4. SUSE

5. Microsoft Azure

6. Gentoo

7. Amazon EC2

8. Google Cloud Platform

9. Arch Linux

10. Rackspace

11. IBM Softlayer

12. Digital ocean

## 在 Windows 上安装 Docker

Windows 不支持 Docker 原生安装。但为了使 Docker 能在 Windows 上运行，有一个轻量级的 Linux 发行版，名为 `boot2Docker`。`Boot2Docker` 使用 Oracle 的 VirtualBox 作为后端来操作 Docker 容器。`Boot2Docker` 以可直接安装的 `exe` 软件包形式提供。

在 Windows 机器上安装 `boot2Docker`：

1. 从此处下载最新的 `boot2Docker` 应用程序 [`github.com/boot2Docker/windows-installer/releases`](https://github.com/boot2docker/windows-installer/releases)

   如果链接地址已经变更，请搜索最新的版本和位置。

2. 双击下载的应用程序，启动安装程序，然后点击下一步。

   ![](img/00020.jpeg)

3. 选择安装文件夹，然后点击下一步。

   ![](img/00021.jpeg)

4. 选择你想要安装的组件。如果 VirtualBox 已经安装在你的工作站上，请取消选择它并安装其他两个组件；否则，请安装所有组件。

   ![](img/00022.jpeg)

5. 选择下方列出的附加任务，用于创建桌面快捷方式和 `PATH` 变量。点击下一步继续。

   ![](img/00023.jpeg)

6. 点击安装选项。

   ![](img/00024.jpeg)

7. 这需要一些时间。等待安装完成。

   ![](img/00025.jpeg)

8. 安装完成后，点击完成。

   ![](img/00026.jpeg)

9. 点击并运行桌面创建的快捷方式中的 `boot2Docker` 脚本。它将打开 Docker 终端，该终端会连接到 VirtualBox 中的 `boot2Docker` 虚拟机。

   ![](img/00027.jpeg)

10. 一旦终端连接到 `boot2Docker` 虚拟机，运行以下 Docker 命令，通过创建一个 busybox 容器来测试安装。

    ```
    docker run -i -t busybox /bin/sh
    ```

    上述命令将下载 busybox 镜像并启动一个带有 `sh` shell 的容器。

    ![](img/00028.jpeg)

11. 现在，如果你运行 `docker ps` 命令，可以查看到已创建的容器。

    ```
    docker ps –a
    ```

    ![](img/00029.jpeg)

## 在 Ubuntu 上安装 Docker

我们将在 Ubuntu 14.04 (LTS) (64 位) 服务器上安装 Docker。请按照以下步骤在 Ubuntu 服务器上安装和配置 Docker。

**注意：** 本书中的大部分 Docker 演示都使用 Ubuntu 服务器。因此，我们建议你使用 Ubuntu 工作站来尝试所有示例。

1. 要安装最新的 Ubuntu 软件包（可能不是最新的 Docker 发行版），请执行以下命令。

   ```
   sudo apt-get install -y docker.io
   ```

   ![](img/00030.jpeg)

   ```bash
   sudo ln -sf /usr/bin/docker.io /usr/local/bin/docker
   ```

   ![](img/00031.jpeg)

   ```bash
   sudo sed -i '$acomplete -F _docker docker' /etc/bash_completion.d/docker.io
   ```

   ![](img/00032.jpeg)

2. 要验证一切是否按预期工作，运行以下命令，该命令应下载 `Ubuntu` 镜像，然后在容器中启动 `bash`。

   ```bash
   sudo docker run -i -t ubuntu /bin/bash
   ```

   ![](img/00033.jpeg)

   如上图所示，`Docker` 从 `Docker` 公共注册表（`Docker Hub`）下载了 `Ubuntu` 镜像，并在容器 `1a2ff1406d35` 中启动了 `bash`。

3. 键入 `exit` 退出容器。

   ```bash
   exit
   ```

   ![](img/00034.jpeg)

4. 你可以使用以下命令检查 `Docker` 组件的版本。

   ```bash
   sudo docker version
   ```

   ![](img/00035.jpeg)

仓库安装不会包含最新的 `Docker` 版本。要获得最新版本的 `Docker`，你需要从源码安装。如果你想尝试最新版本，执行以下 `curl` 命令。它将下载并运行脚本，从源码安装最新版本的 `Docker`。

```bash
curl -sSL https://get.docker.com/ubuntu/ | sudo sh
```

### RedHat Linux 7

要在 `RedHat 7` 上安装 `Docker`，请按照以下步骤操作。

1. 使用以下命令启用额外通道。

   ```bash
   sudo subscription-manager repos --enable=rhel-7-server-extras-rpms
   ```

2. 使用以下命令安装 `Docker`。

   ```bash
   sudo yum install docker
   ```

### RedHat 6

你可以从 `EPEL` 仓库在 `RedHat 6` 上安装 `Docker`。在你的服务器上启用 `EPEL` 仓库，并按照以下说明安装 `Docker`。

1. 使用 `yum` 安装软件包。

   ```bash
   sudo yum install docker
   ```

2. 如果你的系统上已经安装了某个版本的 `Docker`，请执行以下命令将 `Docker` 更新到最新版本。

   ```bash
   sudo yum install docker
   ```

### CentOS 7

无需添加额外的仓库即可在 `CentOS 7` 上安装 `Docker`。执行以下命令安装 `Docker`。

```bash
sudo yum install docker
```

### CentOS 6

`CentOS 6` 需要启用 `EPEL` 仓库才能安装 `Docker`。在你的系统上启用 `EPEL` 仓库后，执行以下命令。

```bash
sudo yum install docker
```

注意：尽管本书中的所有教程都基于 `Ubuntu Docker` 主机，但它们也适用于安装了 `Docker` 的其他 `Linux` 发行版。

现在我们的服务器上有了一个可用的 `Docker` 应用程序。在进行更多 `Docker` 操作之前，我们先了解一下 `Docker Hub`。

## Docker Hub

在本节中，我们将学习 `Docker Hub` 的基础知识，以便开始创建容器。

`Docker Hub` 是一个用于上传和下载 `Docker` 镜像的仓库。使用 `Docker Hub`，你可以通过共享 `Docker` 镜像与其他开发者协作。

在 `Docker Hub` 上，你可以搜索并使用其他用户创建的镜像。如果你是注册用户，你可以将自己创建的镜像推送到 `Docker Hub`。创建 `Docker Hub` 帐户是免费的。

你可以通过两种方式创建 `Docker Hub` 帐户：使用网站或通过命令行。

按照以下步骤创建一个帐户，并让你的 `Docker` 主机通过 `Docker Hub` 进行身份验证。

1.  要使用网站创建帐户，请使用以下链接并使用你的凭据注册。一封用于激活帐户的电子邮件将发送到你的电子邮件帐户。以下链接的位置可能发生变化，你可能需要搜索它。

    [`hub.Docker.com/account/signup/`](https://hub.docker.com/account/signup/)

2.  要从命令行创建帐户，请在安装了 `Docker` 的服务器上执行以下命令。

    ```bash
    sudo docker login
    ```

    ![](img/00036.jpeg)

3.  使用发送到你电子邮件帐户的确认邮件激活你的帐户。

到目前为止，我们已经设置了 `Docker` 主机并创建了一个 `Docker Hub` 帐户。

接下来，我们将学习如何创建 `Docker` 容器。

## 启动 Docker 容器

在本节中，我们将学习如何使用 `Docker` 启动新容器。

我们通过启动一个不包含任何应用程序的容器来测试 `Docker` 安装。`Docker` 的主要目标是在容器内运行应用程序。用于运行容器的命令是 `docker run`。它接受各种参数，例如镜像、命令等。

让我们尝试创建一个输出 `hello world` 的容器。执行以下命令创建一个 `hello world` 容器。

```bash
sudo docker run ubuntu:14.04 /bin/echo 'Hello world'
```

![](img/00037.jpeg)

让我们看看上述 `Docker` 命令执行的每一步：

1.  `docker run`：`Docker` 二进制文件与 `run` 命令一起告诉 `Docker` 守护进程运行一个容器。

2.  `ubuntu:14.04`：这是要从中创建容器的镜像名称。`Docker` 会尝试在本地找到此镜像。如果本地不存在，它会从 `Docker Hub` 拉取该镜像。

3.  `/bin/echo 'hello world'`：这是我们指定在容器内运行的命令。该命令在容器创建后执行。结果如上图所示。

在 `/bin/echo` 命令之后，容器没有其他命令可以执行，因此它停止了。如果你想在容器上安装或配置任何东西，则应以交互模式创建它。在下一节中，我们将学习如何创建一个交互式容器。

## 创建交互式容器

要创建交互式容器，必须在 `docker run` 命令中使用 `-i` 标志。

执行以下命令以交互模式创建容器。

```bash
sudo docker run -t -i ubuntu:14.04 /bin/bash
```

![](img/00038.jpeg)

如上图所示，上述命令将创建一个交互式容器。你现在可以在容器中运行所有特定于 `Ubuntu` 的命令。

让我们了解上述命令中的每个选项。

1.  `-t` 标志为容器分配一个终端会话。

2.  `-i` 标志通过获取容器的 `STDIN` 为容器分配一个交互式会话。

3.  `ubuntu:14.04` 是镜像名称。

4.  `/bin/bash` 是容器启动后要执行的命令。它为交互式会话打开一个 `bash shell`。

现在，尝试在我们的交互式容器上执行以下基本的 `Linux` 命令，以列出当前工作目录及其中的内容。

```bash
pwd
ls
```

![](img/00039.jpeg)

如上图所示，它显示当前工作目录为 `root`，并列出 `root` 下的所有目录。你可以像在任何正常的 `Ubuntu` 机器上一样在容器中安装应用程序和创建目录。

要退出容器，可以使用 `exit` 命令。这将停止容器内 `/bin/bash` 命令的执行并停止容器。

```bash
exit
```

![](img/00040.jpeg)

交互式容器在你退出时会停止。这对于运行应用程序没有帮助，因为你希望机器保持运行状态。

要使容器保持在运行模式，我们需要将其守护化。在下一节中，我们将探讨如何守护化一个容器。

## 创建守护化容器

可以使用 `-d` 标志创建守护化容器。这就是我们创建大多数 `Docker` 应用程序的方式。以下命令将在守护化模式下创建一个容器。

```bash
sudo docker run -d ubuntu:14.04 /bin/sh -c "while true; do echo hello world; sleep 1; done"
```

![](img/00041.jpeg)

这次我们没有使用 `-t` 和 `-i` 标志，因为我们使用了 `-d` 标志，它会在后台运行容器。此外，我们向 `Docker` 命令添加了以下包含 shell 脚本的命令。

`/bin/sh -c "while true; do echo hello world; sleep 1; done"`

在守护化容器中，`hello world` 将通过 shell 脚本中的无限循环不断输出。你可以使用容器 ID 查看容器内发生的一切。执行 `Docker` 命令后立即返回的长 ID 就是容器 ID。

`a109c69e1d88b73448e473b2eae1b3959db5066de7fd6662254fa1536e79b705`

上面这一长串字符串表示唯一的容器 ID。这个 ID 可用于查看容器内的情况。要确保容器正在运行，请执行以下 Docker 命令。

```bash
docker ps
```

![](img/00042.jpeg)

`docker ps` 命令会请求 Docker 守护进程返回所有正在运行的容器。如输出所示，它会显示容器短 ID、容器内运行的命令以及其它与容器相关的信息。

由于我们没有为容器指定任何名称，Docker 守护进程会自动为容器分配一个随机名称。在我们的例子中是 `hungry_goodall`。当你运行相同的命令时，名称可能会不同。

**注意：** 你可以显式指定容器的名称。我们将在后续章节中讨论这一点。

我们在容器内添加了一个无限循环的 `echo` 命令。你可以通过使用容器的唯一 ID 或名称查看容器日志，来看到容器内正在运行的命令的输出。

执行以下命令，查看容器内部的情况。

```bash
sudo docker logs hungry_goodall
```

![](img/00043.jpeg)

从日志输出可以看出，容器正在无限循环地执行 `echo` 命令。`logs` 命令会请求 Docker 守护进程查看容器内部，并获取容器的标准输出。

现在，我们有了一个正在运行指定命令的容器。要停止这个正在运行的容器，请执行以下命令。

```bash
sudo docker stop hungry_goodall
```

![](img/00044.jpeg)

`docker stop` 命令加上容器名称，会优雅地停止正在运行的容器，并返回它停止的容器名称。现在，如果你运行 `docker ps` 命令，将看不到任何正在运行的容器。

```bash
sudo docker ps
```

![](img/00045.jpeg)

我们已经成功停止了 `hungry_goodall` 容器。

## 使用 Docker 客户端连接远程 Docker 主机

默认情况下，Docker 安装会在主机内使用 UNIX 套接字 `unix:///var/run/docker.sock` 设置 Docker 服务器。你也可以设置 Docker 服务器来接受来自远程客户端的连接。Docker 远程客户端使用 REST API 来执行命令和检索容器信息。在本节中，我们将学习如何设置 Docker 客户端，使其在远程 Docker 服务器上运行命令。

按照以下说明配置 Docker 客户端，以进行 Docker 服务器的远程执行。

**注意：** 客户端机器必须已安装 Docker，才能在客户端模式下运行。

### 在 Docker 服务器上：

1.  使用以下命令停止 Docker 服务。

    ```bash
    sudo service docker.io stop
    ```

2.  通过执行以下命令，在端口 `5000` 和 Unix 套接字 `docker.sock` 上启动 Docker 服务。

    ```bash
    docker -H tcp://0.0.0.0:5000 -H unix:///var/run/docker.sock -d &
    ```

    ![](img/00046.jpeg)

上述命令将接受来自远程 Docker 客户端（通过端口`5000`）以及主机内通过`docker.sock` Unix 套接字的客户端的连接。

**注意：** 上述命令中提到的端口可以是任何 TCP 端口。`0.0.0.0`表示 Docker 服务器接受来自所有传入 Docker 客户端连接的连接。开放所有连接不是一个好做法。你可以指定一个具体的 IP 地址，而不是`0.0.0.0`，这样 Docker 服务器只会接受来自该特定 IP 地址的连接。

### 在 Docker 客户端上：

3. 现在，从作为客户端的宿主机上执行以下命令，从远程 Docker 服务器获取正在运行的容器列表。将 IP 地址（`10.0.0.4`）替换为运行 Docker 服务器的宿主机 IP 地址。

   ```
   sudo docker -H 10.0.0.4:5000 ps
   ```

   ![](img/00047.jpeg)

   你可以像执行`ps`命令一样，在远程服务器上运行所有 Docker 命令。

4. 现在，让我们尝试从远程客户端创建一个名为`test-container`的交互式容器。执行以下`docker run`命令，在远程 Docker 服务器上创建一个容器。

   ```
   docker -H <host-ip>:5000 run -it --name test-container ubuntu
   ```

   ![](img/00048.jpeg)