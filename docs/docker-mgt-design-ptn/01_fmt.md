# 一、Docker 入门

Docker 已经成为事实上的容器化平台。Docker 相对于虚拟机的主要吸引力在于它是轻量级的。虚拟机除了打包应用二进制文件外，还打包了完整的操作系统，而 Docker 容器是应用层的轻量级抽象，只打包运行应用所需的代码和依赖项。多个 Docker 容器在同一个底层操作系统内核上作为独立的进程运行。大多数常用的操作系统都支持 Docker，包括几个 Linux 发行版、Windows 和 MacOS。在这些平台上安装 Docker 需要运行几个命令并设置几个参数。CoreOS Linux 已经安装了 Docker。在本章中，我们将开始在 CoreOS 上使用 Docker 引擎。这一章为后面的章节设置了上下文，这些章节讨论了使用 Swarm 模式管理 Docker 引擎的设计模式。本章不使用 Swarm 模式，并提供了与使用 Swarm 模式的对比。本章包括以下几节:

*   设置环境

*   运行 Docker 应用

## 设置环境

我们将在亚马逊网络服务(AWS) EC2 上使用 CoreOS，您可以在 `https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#` 访问。单击“启动实例”以启动 EC2 实例。接下来，为 CoreOS 选择一个 Amazon 机器映像(AMI)。点击 AWS Marketplace 查找 CoreOS AMI。在搜索栏中键入 CoreOS 以查找 CoreOS AMI。选择容器 Linux by CoreOS (Stable)，如图 1-1 中 EC2 向导所示，启动一个实例。

![A454123_1_En_1_Fig1_HTML.jpg](img/A454123_1_En_1_Fig1_HTML.jpg)

图 1-1。

Selecting an AMI for CoreOS Linux

从选择实例类型中，选择 `t2.micro` 类型并单击下一步。在“配置实例详细信息”中，将实例数量指定为 1。选择一个网络或单击“创建新 VPC”来创建新的 VPC。选择一个子网或单击“创建新子网”来创建新子网。选择启用自动分配公共 IP。点击下一步。

从添加存储中，选择默认设置，然后单击下一步。在添加标签中，不需要添加任何标签。点击下一步。从配置安全组中，添加一个安全组，以允许来自任何来源(`0.0.0.0/0`)的所有端口范围内的任何协议的所有流量。点击查看和启动，然后点击启动。

选择一个密钥对，并在选择现有密钥对或创建新密钥对对话框中点击启动实例，如图 1-2 所示。

![A454123_1_En_1_Fig2_HTML.jpg](img/A454123_1_En_1_Fig2_HTML.jpg)

图 1-2。

Launch instances

带有 CoreOS 的 EC2 实例被启动。从 EC2 控制台获取 EC2 实例的公共 DNS 或 IPv4 公共 IP 地址，如图 1-3 所示，SSH 登录实例。

![A454123_1_En_1_Fig3_HTML.jpg](img/A454123_1_En_1_Fig3_HTML.jpg)

图 1-3。

Public DNS and public IPv4

SSH 以用户“core”的身份登录到 EC2 实例。

```
ssh -i "coreos.pem"  core@<public ip>
```

## 运行 Docker 应用

如前所述，Docker 预装在 CoreOS 上。运行 `docker` 命令来列出它的用法，如下面的 bash shell 所示:

```
core@ip-172-30-4-75 ∼ $ docker
Usage: docker [OPTIONS] COMMAND [arg...]
       docker [ --help | -v | --version ]
A self-sufficient runtime for containers.
Options:
  --config=∼/.docker              Location of client config files
  -D, --debug                     Enable debug mode
  -H, --host=[]                   Daemon socket(s) to connect to
  -h, --help                      Print usage
  -l, --log-level=info            Set the logging level
  --tls                           Use TLS; implied by --tlsverify
  --tlscacert=∼/.docker/ca.pem    Trust certs signed only by this CA
  --tlscert=∼/.docker/cert.pem    Path to TLS certificate file
  --tlskey=∼/.docker/key.pem      Path to TLS key file
  --tlsverify                     Use TLS and verify the remote
  -v, --version                   Print version information and quit

Commands:
    attach    Attach to a running container
    build     Build an image from a Dockerfile
    commit    Create a new image from a container's changes
    cp        Copy files/folders between a container and the local filesystem
    create    Create a new container
    diff      Inspect changes on a container's filesystem
```

使用 `docker version` 命令输出 Docker 版本。对于本机 Docker Swarm 支持，Docker 版本必须是 bash shell 输出中列出的 1.12 或更高版本。

```
core@ip-172-30-4-75 ∼ $ docker version
Client:
 Version:      1.12.6
 API version:  1.24
 Go version:   go1.7.5
 Git commit:   a82d35e
 Built:        Mon Jun 19 23:04:34 2017
 OS/Arch:      linux/amd64

Server:
 Version:      1.12.6
 API version:  1.24
 Go version:   go1.7.5
 Git commit:   a82d35e
 Built:        Mon Jun 19 23:04:34 2017
 OS/Arch:      linux/amd64
```

使用 `tutum/hello-world` Docker 映像运行 Hello World 应用。

```
docker run -d -p 8080:80 --name helloapp tutum/hello-world
```

提取 Docker 映像并创建 Docker 容器，如下面的清单所示。

```
core@ip-172-30-4-75 ∼ $ docker run -d -p 8080:80 --name helloapp tutum/hello-world
Unable to find image 'tutum/hello-world:latest' locally
latest: Pulling from tutum/hello-world
658bc4dc7069: Pull complete
a3ed95caeb02: Pull complete
af3cc4b92fa1: Pull complete
d0034177ece9: Pull complete
983d35417974: Pull complete
Digest: sha256:0d57def8055178aafb4c7669cbc25ec17f0acdab97cc587f30150802da8f8d85
Status: Downloaded newer image for tutum/hello-world:latest
1b7a85df6006b41ea1260b5ab957113c9505521cc8732010d663a5e236097502
```

使用`docker ps`命令列出 Docker 容器。

```
core@ip-172-30-4-75 ∼ $ docker ps                                                 
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS              PORTS                  NAMES
1b7a85df6006   tutum/hello-world   "/bin/sh -c 'php-fpm "   19 minutes ago   Up 19 minutes0.0.0.0:8080->80/tcp   helloapp
```

Docker 容器的端口映射也使用`docker ps`命令列出，但是也可以使用`docker port <container>`命令获得。

```
core@ip-172-30-4-75 ∼ $ docker port helloapp
80/tcp -> 0.0.0.0:8080
```

使用 8080 端口和`localhost`，通过`curl`调用 Hello World 应用。

```
curl localhost:8080
```

Hello World 应用的 HTML 标记输出如下所示。

```
core@ip-172-30-4-75 ∼ $ curl localhost:8080
<html>
<head>
        <title>Hello world!</title>

        <link href='http://fonts.googleapis.com/css?family=Open+Sans:400,700' rel='stylesheet' type='text/css'>
        <style>
        body {
                background-color: white;
                text-align: center;
                padding: 50px;
                font-family: "Open Sans","Helvetica Neue",Helvetica,Arial,sans-serif;
        }
        #logo {
                margin-bottom: 40px;
        }
        </style>
</head>
<body>
        <img id="logo" src="logo.png" />
        <h1>Hello world!</h1>
        <h3>My hostname is 1b7a85df6006</h3>
</body>
</html>
```

使用 EC2 实例的公共 DNS，Hello World 应用也可以在浏览器中调用。这显示在图 1-4 的网络浏览器中。

![A454123_1_En_1_Fig4_HTML.jpg](img/A454123_1_En_1_Fig4_HTML.jpg)

图 1-4。

Invoking the Hello World application in a web browser

命令停止一个 Docker 容器。`docker rm <container>`命令删除一个 Docker 容器。您可以使用`docker images`命令列出 Docker 图片。可以使用`docker rmi <image>`命令删除 Docker 映像。

```
core@ip-172-30-4-75 ∼ $ docker stop helloapp
helloapp
core@ip-172-30-4-75 ∼ $ docker rm helloapp
helloapp
core@ip-172-30-4-75 ∼ $ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
tutum/hello-world   latest              31e17b0746e4        19 months ago       17.79 MB
core@ip-172-30-4-75 ∼ $ docker rmi tutum/hello-world
Untagged: tutum/hello-world:latest
Untagged: tutum/hello-world@sha256:0d57def8055178aafb4c7669cbc25ec17f0acdab97cc587f30150802da8f8d85
Deleted: sha256:31e17b0746e48958b27f1d3dd4fe179fbba7e8efe14ad7a51e964181a92847a6
Deleted: sha256:e1bc9d364d30cd2530cb673004dbcdf1eae0286e41a0fb217dd14397bf9debc8
Deleted: sha256:a1f3077d3071bd3eed5bbe5c9c036f15ce3f6b4b36bdd77601f8b8f03c6f874f
Deleted: sha256:ff7802c271f507dd79ad5661ef0e8c7321947c145f1e3cd434621fa869fa648d
Deleted: sha256:e38b71a2478cad712590a0eace1e08f100a293ee19a181d5f5d5a3cdb0663646
Deleted: sha256:5f27c27ccc6daedbc6ee05562f96f719d7f0bb38d8e95b1c1f23bb9696d39916
Deleted: sha256:fab20b60d8503ff0bc94ac3d25910d4a10f366d6da1f69ea53a05bdef469426b
Deleted: sha256:a58990fe25749e088fd9a9d2999c9a17b51921eb3f7df925a00205207a172b08
core@ip-172-30-4-75 ∼ $ 
```

## 摘要

本章通过在 CoreOS 上使用单个 Docker 引擎为后续章节奠定了基础。随后的章节探讨了在集群中管理分布式 Docker 应用的不同设计模式。下一章介绍 Docker Swarm 模式。