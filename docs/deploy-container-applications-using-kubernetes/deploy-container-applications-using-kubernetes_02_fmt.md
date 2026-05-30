# 构建我们的第一个容器镜像

在本章中，我们将学习如何构建我们自己的容器。这很重要，因为公开可用的容器通常包含流行的开源软件，如 `nginx` 或 `apache2`/`httpd`，而我们的企业软件通常是闭源和/或专有的。因此，学习如何构建我们自己的容器将有助于我们打包企业软件，以便在容器范式中进行部署。

这个过程在逻辑上类似于从源代码构建二进制文件。其中，源代码用高级编程语言定义逻辑，编译器将其转换为机器语言，从而生成我们可以在给定操作系统中执行的二进制文件。类似地，我们在所谓的 `Dockerfile`（源代码）中定义容器镜像构建步骤，然后执行 `docker build` 命令，该命令根据 `Dockerfile` 中的指令创建容器镜像，然后可以由 `docker`/容器运行时运行。

## 构建我们的容器镜像

让我们继续我们的静态网站示例，在该示例中，我们需要一个定制的容器镜像来发布我们自己的 `index.html` —— 这一次，不是使用预构建的 `docker` 镜像，而是通过构建我们自己的容器镜像，使用我们自己的 `index.html` 文件。

我们的原料包括：

-   一个容器化的基础操作系统

-   Ubuntu 的 `nginx` 包

-   我们自己的 `index.html` 文件

-   将所有这些组合在一起的 `Dockerfile`

### 容器化基础操作系统

如前几章所述，我们访问 [`https://hub.docker.com`](https://hub.docker.com/) 并搜索 Ubuntu 22.04。在左上角的搜索栏中搜索 "Ubuntu" 并按下回车键（图 4-1）。

![](img/529282_1_En_4_Fig1_HTML.jpg)

一张 Docker Hub 网页的截图，显示搜索栏中的文本 Ubuntu。弹出菜单显示了 164 个经过验证的内容和 10,000 个社区的结果。左侧面板包含产品和受信任内容的过滤器。

图 4-1

搜索 ubuntu 镜像

我们看到了"Ubuntu DOCKER 官方镜像"。像往常一样，让我们通过查看摘要和标签页面来进一步了解，如图 4-2 所示。

![](img/529282_1_En_4_Fig2_HTML.jpg)

一张截图展示了 Docker 官方镜像中的 Ubuntu 标志。它列出了快速参考、支持的标签及对应的 Docker 文件链接、近期标签，以及"概览"选项卡下对官方镜像的描述。

图 4-2

显示可用镜像及相关标签的着陆页

太好了，我们看到了熟悉的操作系统版本；我们将使用 22.04，并且"Latest"标签指向该版本。因此我们可以使用这个标签：`ubuntu/latest`。

将 `ubuntu/latest` 容器镜像下载到您的工作站，并确认它已可供我们使用，如清单 4-1 所示；这只是为了让我们初步了解典型的 Linux 虚拟机是如何被精简以供容器世界使用的。

```
docker run ubuntu:latest
docker ps
docker ps -a
shiva@wks01:~$ docker run ubuntu:latest
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
2ab09b027e7f: Pull complete
Digest: sha256:67211c14fa74f070d27cc59d69a7fa9aeff8e28ea118ef3babc295a0428a6d21
Status: Downloaded newer image for ubuntu:latest
shiva@wks01:~$ docker ps
CONTAINER ID   IMAGE                 COMMAND                    CREATED          STATUS          PORTS                                   NAMES
5e25f3c059ec   ubuntu/nginx:latest   "/docker-entrypoint...."   51 minutes ago   Up 51 minutes   0.0.0.0:8081->80/tcp, :::8081->80/tcp   nginx02
b51b6f4a5934   ubuntu/nginx:latest   "/docker-entrypoint...."   56 minutes ago   Up 56 minutes   0.0.0.0:8080->80/tcp, :::8080->80/tcp   nginx01
shiva@wks01:~$ docker ps -a
CONTAINER ID   IMAGE                 COMMAND                    CREATED          STATUS                      PORTS                                   NAMES
8875710cd050   ubuntu:latest         "/bin/bash"                12 seconds ago   Exited (0) 11 seconds ago                                           vibrant_snyder
5e25f3c059ec   ubuntu/nginx:latest   "/docker-entrypoint...."   51 minutes ago   Up 51 minutes               0.0.0.0:8081->80/tcp, :::8081->80/tcp   nginx02
b51b6f4a5934   ubuntu/nginx:latest   "/docker-entrypoint...."   56 minutes ago   Up 56 minutes               0.0.0.0:8080->80/tcp, :::8080->80/tcp   nginx01
febfee14ae9b   hello-world           "/hello"                   2 hours ago      Exited (0) 2 hours ago                                              hardcore_lalande
shiva@wks01:~$
清单 4-1
将 Ubuntu 操作系统作为容器运行
```

刚刚发生了什么？在第一个命令中，我们运行了 ubuntu 镜像，但它并没有保持运行状态，因为与我们的 nginx 容器（其中 nginx 进程持续运行）不同，ubuntu 容器镜像不包含任何能使容器保持运行的守护进程，因此它优雅地退出了，如下一条命令所示：

```
docker ps -a
```

专家提示

我们可以获取运行中容器的命令行，前提是它包含某种 shell；但这并非对所有容器都成立。Ubuntu 容器预装了 `bash`；因此，我们可以通过执行清单 4-2 中所示的命令来利用它。`-i` 选项表示以交互方式运行此容器，`-t` 用于分配伪 TTY，以便我们的键盘输入可以到达容器，而 `-e` 用于传递环境变量以及容器启动后我们想要执行的命令，此处即为 `/bin/bash`。

```
docker run -i -t -e /bin/bash ubuntu:latest
dpkg -l nginx # 在容器提示符下运行
shiva@wks01:~$ docker run -i -t -e /bin/bash ubuntu:latest
root@53ba8a318efa:/# dpkg -l nginx
dpkg-query: no packages found matching nginx
root@53ba8a318efa:/#
清单 4-2
使用交互式 shell 运行 Ubuntu 容器
```

注意提示符的变化，从 `wks01` 变为 `root@53ba8a318efa`；这是因为我们要求 docker 在容器 `ubuntu:latest` 上运行 `/bin/bash` 并将其呈现给我们，它正是这样做的。`53ba8a318efa` 是主机名，它通常是容器 ID 哈希的一部分。在另一个终端上，运行 `docker ps` 命令进行确认，如清单 4-3 所示。

```
docker ps
shiva@wks01:~$ docker ps
CONTAINER ID  IMAGE                COMMAND                   CREATED            STATUS             PORTS                                        NAMES
53ba8a318efa  ubuntu:latest        "/bin/bash"               2 minutes ago      Up 2 minutes                                                    practical_roentgen
5e25f3c059ec  ubuntu/nginx:latest  "/docker-entrypoint...."  57 minutes ago     Up 57 minutes      0.0.0.0:8081->80/tcp, :::8081->80/tcp        nginx02
b51b6f4a5934  ubuntu/nginx:latest  "/docker-entrypoint...."  About an hour ago   Up About an hour   0.0.0.0:8080->80/tcp, :::8080->80/tcp        nginx01
shiva@wks01:~$
清单 4-3
确认容器内外哈希签名相同
```

注意容器 ID `53ba8a318efa` 正在运行 `/bin/bash`，而这恰好也是此容器的主机名。回到之前的终端，我们还注意到 `nginx` 软件包并未预装。我们需要先下载它，然后才能将其打包进镜像。

### 集成 nginx 软件包

在开始下载之前，我们先为此容器构建过程创建一个项目目录；请参考以下命令：

```
mkdir container-static-website && cd container-static-website
mkdir ubuntupkgs && cd ubuntupkgs
```

访问 [`https://packages.ubuntu.com`](https://packages.ubuntu.com/)，选择 22.04，搜索 `nginx-light`，如图 4-3 所示，然后下载该软件包及其**所有**依赖包。如果你在我们的工作站环境下操作，也可以直接访问此链接：[`https://packages.ubuntu.com/jammy/nginx-light`](https://packages.ubuntu.com/jammy/nginx-light)。

![](img/529282_1_En_4_Fig3_HTML.jpg)

Ubuntu 软件包网页截图展示了 nginx light 软件包的详细信息。它列出了与 nginx light 相关的软件包列表。右侧提供了 nginx light 的有用链接。

图 4-3

显示所有依赖项的软件包描述页面

要下载 `nginx-light` 及其依赖包，请使用如代码清单 4-4 所示的命令，这些是我们满足 `nginx-light` 软件包所有依赖关系所需的文件。

```
curl -L -s http://security.ubuntu.com/ubuntu/pool/universe/n/nginx/nginx-light_1.18.0-6ubuntu14.3_amd64.deb -o nginx-light_1.18.0-6ubuntu14.3_amd64.deb
shiva@wks01:~/container-static-website/ubuntupkgs$ curl -s http://security.ubuntu.com/ubuntu/pool/universe/n/nginx/nginx-light_1.18.0-6ubuntu14.3_amd64.deb -o nginx-light_1.18.0-6ubuntu14.3_amd64.deb
shiva@wks01:~/container-static-website/ubuntupkgs$ ls
nginx-light_1.18.0-6ubuntu14.3_amd64.deb
shiva@wks01:~/container-static-website/ubuntupkgs$
代码清单 4-4
下载所有依赖的 Ubuntu 软件包
```

为什么需要这样做？因为 `nginx-light` 软件包（即 nginx 应用程序）还有其他必须满足的依赖项，也就是说，需要提供这些依赖包的副本才能成功安装 `nginx-light` 软件包。你可以从之前给出的软件包链接中的软件包描述中了解这些依赖关系。有关软件包管理和/或解读软件包依赖关系的论述超出了本书的范围。

满足 `nginx-light` 软件包所需的最少软件包列表以及下载所有软件包的命令如代码清单 4-5 所示；请下载所有文件并准备好。总共应有 14 个文件，包括之前下载的 `nginx-light_1.18.0-6ubuntu14.3_amd64.deb`。

```
curl -L -s http://mirrors.kernel.org/ubuntu/pool/main/i/iproute2/iproute2_5.15.0-1ubuntu2_amd64.deb -o iproute2_5.15.0-1ubuntu2_amd64.deb
curl -L -s http://security.ubuntu.com/ubuntu/pool/main/libb/libbpf/libbpf0_0.5.0-1ubuntu22.04.1_amd64.deb -o libbpf0_0.5.0-1ubuntu22.04.1_amd64.deb
curl -L -s http://mirrors.kernel.org/ubuntu/pool/main/libb/libbsd/libbsd0_0.11.5-1_amd64.deb -o libbsd0_0.11.5-1_amd64.deb
curl -L -s http://security.ubuntu.com/ubuntu/pool/main/libc/libcap2/libcap2_2.44-1ubuntu0.22.04.1_amd64.deb -o libcap2_2.44-1ubuntu0.22.04.1_amd64.deb
curl -L -s http://mirrors.kernel.org/ubuntu/pool/main/e/elfutils/libelf1_0.186-1build1_amd64.deb -o libelf1_0.186-1build1_amd64.deb
curl -L -s http://mirrors.kernel.org/ubuntu/pool/main/libm/libmaxminddb/libmaxminddb0_1.5.2-1build2_amd64.deb -o libmaxminddb0_1.5.2-1build2_amd64.deb
curl -L -s http://mirrors.kernel.org/ubuntu/pool/main/libm/libmd/libmd0_1.0.4-1build1_amd64.deb -o libmd0_1.0.4-1build1_amd64.deb
curl -L -s http://mirrors.kernel.org/ubuntu/pool/main/libm/libmnl/libmnl0_1.0.4-3build2_amd64.deb -o libmnl0_1.0.4-3build2_amd64.deb
curl -L -s http://security.ubuntu.com/ubuntu/pool/universe/n/nginx/libnginx-mod-http-echo_1.18.0-6ubuntu14.3_amd64.deb -o libnginx-mod-http-echo_1.18.0-6ubuntu14.3_amd64.deb
curl -L -s http://security.ubuntu.com/ubuntu/pool/main/n/nginx/libnginx-mod-http-geoip2_1.18.0-6ubuntu14.3_amd64.deb -o libnginx-mod-http-geoip2_1.18.0-6ubuntu14.3_amd64.deb
curl -L -s http://security.ubuntu.com/ubuntu/pool/main/n/nginx/nginx-common_1.18.0-6ubuntu14.3_all.deb -o nginx-common_1.18.0-6ubuntu14.3_all.deb
curl -L -s http://mirrors.kernel.org/ubuntu/pool/main/i/iptables/libxtables12_1.8.7-1ubuntu5_amd64.deb -o libxtables12_1.8.7-1ubuntu5_amd64.deb
curl -L -s http://security.ubuntu.com/ubuntu/pool/main/libc/libcap2/libcap2-bin_2.44-1ubuntu0.22.04.1_amd64.deb -o libcap2-bin_2.44-1ubuntu0.22.04.1_amd64.deb
```

```
cd ..
shiva@wks01:~/container-static-website/ubuntupkgs$ ls -1
iproute2_5.15.0-1ubuntu2_amd64.deb
libbpf0_0.5.0-1ubuntu22.04.1_amd64.deb
libbsd0_0.11.5-1_amd64.deb
libcap2_2.44-1ubuntu0.22.04.1_amd64.deb
libcap2-bin_2.44-1ubuntu0.22.04.1_amd64.deb
libelf1_0.186-1build1_amd64.deb
libmaxminddb0_1.5.2-1build2_amd64.deb
libmd0_1.0.4-1build1_amd64.deb
libmnl0_1.0.4-3build2_amd64.deb
libnginx-mod-http-echo_1.18.0-6ubuntu14.3_amd64.deb
libnginx-mod-http-geoip2_1.18.0-6ubuntu14.3_amd64.deb
libxtables12_1.8.7-1ubuntu5_amd64.deb
nginx-common_1.18.0-6ubuntu14.3_all.deb
nginx-light_1.18.0-6ubuntu14.3_amd64.deb
shiva@wks01:~/container-static-website/ubuntupkgs$
shiva@wks01:~/container-static-website/ubuntupkgs$ cd ..
shiva@wks01:~/container-static-website$
```

代码清单 4-5
所有依赖包已下载并列出

至此，组装安装 `nginx-light` 所需的所有软件包的工作就完成了。

### 集成我们的自定义内容 (`index.html`)

由于我们想要替换 `nginx` 软件包自带的默认 `index.html`，因此需要使用我们的内容创建该文件。使用你喜欢的编辑器，创建 `~/container-static-website/index.html` 文件，内容如代码清单 4-6 所示。

```
My own container image 

Hello world!

This is my index file embedded in my first container image!!
```

代码清单 4-6
`~/container-static-website/index.html` 的文件内容

至此，组装我们想要发布的 `index.html` 文件的工作就完成了。现在，我们可以继续构建容器镜像了。

### 整合一切的 `Dockerfile`

`Dockerfile` 是一组用于构建容器镜像的命令，该镜像将包含我们选择的应用程序，在本例中是 `nginx`，构建完成后会生成一个可运行的容器镜像制品。

`Dockerfile` 的语法在此处有详细文档：[`https://docs.docker.com/engine/reference/builder/`](https://docs.docker.com/engine/reference/builder/)。

[Dockerfile 参考 | Docker 文档](https://docs.docker.com/engine/reference/builder/)

在项目目录 `container-static-website` 中创建 `Dockerfile`，首先确认当前位于正确的工作目录，如代码清单 4-7 所示。

```
shiva@wks01:~/container-static-website$ pwd

/home/shiva/container-static-website

shiva@wks01:~/container-static-website$
```

代码清单 4-7
确认当前工作目录

使用你喜欢的编辑器，创建一个名为 `Dockerfile` 的文件，内容如代码清单 4-8 所示。

```
FROM ubuntu:22.04

COPY ubuntupkgs/*.deb /tmp/

RUN dpkg -i /tmp/*.deb

ENTRYPOINT ["/usr/sbin/nginx", "-g", "daemon off;"]

EXPOSE 80/tcp
```

代码清单 4-8
名为 `Dockerfile` 的文件内容

`FROM` 语句指定了从哪个基础容器镜像开始构建；在本例中，它将是精简版的 `ubuntu:22.04`。请注意，虽然名称表明是 Ubuntu 22.04 操作系统，但这并非我们安装在虚拟机中的那种典型完整操作系统，例如，容器镜像要小得多，它剥离了所有不需要、不必要的组件；我们需要自己决定只将必要的组件放回镜像中，以将资源消耗降到最低。

`COPY` 语句告诉 Docker 客户端，将本地虚拟机中 `pkgs/` 目录下的文件复制到我们正在构建的容器镜像内部。

`RUN` 语句告诉 Docker 在容器内执行什么操作；因为我们希望在创建容器镜像之前安装软件包，这正是我们在此处所做的。

`ENTRYPOINT` 配置了容器启动时将运行的默认命令，在本例中，是带那些参数运行的 `/usr/sbin/nginx`，就像我们在传统虚拟机上启动 `nginx` 一样，只是去掉了守护进程部分，因为容器本身充当了守护进程的角色。

`EXPOSE` 告诉 Docker 容器内的哪个端口需要暴露给外部，在本例中是 `80`，因为那是 `nginx` 的默认端口。

细心的读者会注意到，我们还没有处理 `index.html` 文件。我们将在本章后面部分将该文件整合进来。首先，让我们使用“原版”`nginx` 来构建并运行容器。在构建我们的容器镜像之前，我们先记录一下系统上可用的镜像列表，如代码清单 4-9 所示。

```
docker images

shiva@wks01:~/container-static-website$ docker images

REPOSITORY     TAG       IMAGE ID       CREATED         SIZE

ubuntu/nginx   latest    c1c59dacd1ed   4 weeks ago     140MB

ubuntu         22.04     08d22c0ceb15   4 weeks ago     77.8MB

ubuntu         latest    08d22c0ceb15   4 weeks ago     77.8MB

ubuntu         20.04     1c5c8d0b973a   4 weeks ago     72.8MB

hello-world    latest    feb5d9fea6a5   18 months ago   13.3kB

shiva@wks01:~/container-static-website$
```

代码清单 4-9 显示现有 Docker 镜像的输出

我们注意到，之前运行过的所有容器都出现在这里，这很常见。

现在，我们可以继续将所有材料，例如 Ubuntu 软件包和输入文件（如 `Dockerfile`）整合在一起，构建包含我们所有自定义配置的实际容器镜像。

### 构建镜像

在包含 `Dockerfile` 的项目目录中，我们使用 `docker build` 命令来构建容器，如代码清单 4-10 所示。

```
docker build .

shiva@wks01:~/container-static-website$ docker build .

Sending build context to Docker daemon  1.967MB

Step 1/5 : FROM ubuntu:22.04

---> 08d22c0ceb15

Step 2/5 : COPY ubuntupkgs/*.deb /tmp/

---> 1bfeb9969945

Step 3/5 : RUN dpkg -i /tmp/*.deb

---> Running in e605f0b8f80a

Selecting previously unselected package iproute2.

(Reading database ... 4395 files and directories currently installed.)

Preparing to unpack .../iproute2_5.15.0-1ubuntu2_amd64.deb ...

invoke-rc.d: policy-rc.d denied execution of start.

Processing triggers for libc-bin (2.35-0ubuntu3.1) ...

Removing intermediate container e605f0b8f80a

---> 0feb1cd39cf6

Step 4/5 : ENTRYPOINT ["/usr/sbin/nginx", "-g", "daemon off;"]

---> Running in cffe2f1c97ef

Removing intermediate container cffe2f1c97ef

---> b3e15d67f40a

Step 5/5 : EXPOSE 80/tcp

---> Running in 50d3a0c75018

Removing intermediate container 50d3a0c75018

---> aed4ca1695a0

Successfully built aed4ca1695a0

shiva@wks01:~/container-static-website$
```

代码清单 4-10 构建我们自己的容器镜像

**注意**

```
debconf: unable to initialize frontend: Dialog

debconf: (TERM is not set, so the dialog frontend is not usable.)

debconf: falling back to frontend: Readline

debconf: unable to initialize frontend: Readline

debconf: (Can't locate Term/ReadLine.pm in @INC (you may need to install the Term::ReadLine module) (@INC contains: /etc/perl /usr/local/lib/x86_64-linux-gnu/perl/5.34.0 /usr/local/share/perl/5.34.0 /usr/lib/x86_64-linux-gnu/perl5/5.34 /usr/share/perl5 /usr/lib/x86_64-linux-gnu/perl-base /usr/lib/x86_64-linux-gnu/perl/5.34 /usr/share/perl/5.34 /usr/local/lib/site_perl) at /usr/share/perl5/Debconf/FrontEnd/Readline.pm line 7.)

debconf: falling back to frontend: Teletype
```

如上所示，构建过程中会出现关于缺少基于终端的配置对话框的错误；这些错误可以安全地忽略。

刚才发生了什么？Docker 遵循了 `Dockerfile` 中的指令：

步骤 1：它使用了我们已有的 `ubuntu:22.04` 镜像。

步骤 2：它将所有 `*.deb` 软件包文件复制到正在运行的容器内的 `/tmp` 目录中。

步骤 3：它运行了从容器内部安装软件包的命令 [readline 错误可以忽略，因为这不是交互式安装]。

步骤 4：它指定了容器启动时要运行的二进制文件/服务，并使用了完整路径及其参数。

步骤 5：它暴露了端口 `80`，因为那是 `nginx` Web 服务器使用的默认端口。

最后，它构建了哈希值为 `aed4ca1695a0` 的容器。

现在，我们应该能在工作站上看到新构建的容器镜像，如代码清单 4-11 所示，使用命令 `docker images`。

```
docker images

shiva@wks01:~/container-static-website$ docker images

REPOSITORY     TAG       IMAGE ID       CREATED         SIZE

             aed4ca1695a0   4 minutes ago   86.1MB

ubuntu/nginx   latest    c1c59dacd1ed   4 weeks ago     140MB

ubuntu         22.04     08d22c0ceb15   4 weeks ago     77.8MB

ubuntu         latest    08d22c0ceb15   4 weeks ago     77.8MB

ubuntu         20.04     1c5c8d0b973a   4 weeks ago     72.8MB

hello-world    latest    feb5d9fea6a5   18 months ago   13.3kB
```


shiva@wks01:~/container-static-website$

代码清单 4-11

确认构建的容器镜像已存在于系统中

```
```

我们注意到，新镜像已存在于本地机器的 Docker 容器仓库中。我们还没有给它打标签；稍后我们会进行标记。首先，让我们运行容器以确保其按预期工作。

### 运行我们的镜像

由于我们尚未为其标记一个友好的名称，这里使用哈希值 `aed4ca1695a0` 作为容器 ID 来运行，如清单 4-12 所示；请确保将 `<image ID>` 更新为 `docker images` 输出中对应的镜像名称。

```
docker run -d --name mynginx01 -p 8082:80 aed4ca1695a0

shiva@wks01:~/container-static-website$ docker run -d --name mynginx01 -p 8082:80 aed4ca1695a0

10686bdb60fbb7b83622cd555b6b8cd4e0dfbf4574d7c8c088a26d8b1f2ea8ce

shiva@wks01:~/container-static-website$
```

清单 4-12

运行我们刚刚构建的容器

其语法与我们在上一章中使用的方法类似：

- `-d` 用于在后台运行容器。
- `--name` 用于为容器命名，本例中命名为 `mynginx01`。
- `-p 8082:80` 用于将本地机器的 8082 端口映射到容器的 80 端口。
- `aed4ca1695a0` 是来自 `docker images` 输出的容器 ID；请记住将其更新为你的 ID。

请注意，8080 和 8081 端口在本地机器上已被占用，而 80 端口是我们暴露在容器上的端口。现在我们已经启动了容器，可以使用 `docker ps` 命令确认它已启动并正在运行，如清单 4-13 所示。

```
docker ps

shiva@wks01:~/container-static-website$ docker ps

CONTAINER ID   IMAGE                 COMMAND                    CREATED         STATUS         PORTS                                   NAMES

10686bdb60fb   aed4ca1695a0          "/usr/sbin/nginx -g ..."   2 minutes ago   Up 2 minutes   0.0.0.0:8082->80/tcp, :::8082->80/tcp   mynginx01

5e25f3c059ec   ubuntu/nginx:latest   "/docker-entrypoint...."   3 hours ago     Up 3 hours     0.0.0.0:8081->80/tcp, :::8081->80/tcp   nginx02

b51b6f4a5934   ubuntu/nginx:latest   "/docker-entrypoint...."   3 hours ago     Up 3 hours     0.0.0.0:8080->80/tcp, :::8080->80/tcp   nginx01

shiva@wks01:~/container-static-website$
```

清单 4-13

确认启动的容器正在运行

很好，容器已按预期运行。

### 测试我们的镜像

为了测试我们的镜像，我们只需像之前一样，向 `localhost` 的 8082 端口发送 `curl` 请求，如清单 4-14 所示。

```
curl localhost:8082

shiva@wks01:~/container-static-website$ curl localhost:8082

Welcome to nginx!

nginx.org.

Commercial support is available at

nginx.com.

Thank you for using nginx.

shiva@wks01:~/container-static-website$
```

清单 4-14

输出显示我们可以连接到 nginx 网络服务器

回想一下，这仍然是默认的 `index.html` 文件；稍后我们将把这个默认的 `index.html` 文件替换为我们自己创建的文件。

我们现在正处于持续集成这一过程的起点，因为我们将把构建和维护容器镜像的过程编码化，这样，当有新的基础镜像或应用程序版本可用时，就可以持续构建镜像。欢迎来到 CI/CD 流水线中的 CI 部分。

### 将我们的 index.html 文件整合到镜像中

Nginx 的默认 `index.html` 文件通常位于此路径：`/var/www/html/index.nginx-debian.html`；因此，如果我们用我们的 `index.html` 文件替换该文件，它将在构建过程中被整合到镜像中。我们通过在容器镜像构建过程中运行几个命令来实现这一点；更新后的 `Dockerfile` 内容如清单 4-15 所示。我们添加了一个 `rm` 命令来删除默认的 `index.nginx-debian.html` 文件；然后使用 `copy` 命令将我们在清单 4-6 中创建的 `index.html` 文件复制到 Docker 镜像中；仅此而已。

```
FROM ubuntu:22.04

COPY ubuntupkgs/*.deb /tmp/

RUN dpkg -i /tmp/*.deb

RUN rm -rf /var/www/html/index.nginx-debian.html

COPY index.html /var/www/html/

ENTRYPOINT ["/usr/sbin/nginx", "-g", "daemon off;"]

EXPOSE 80/tcp
```

清单 4-15

更新后的 Dockerfile

我们唯一添加的操作是删除由 `nginx-light` 软件包安装的默认 `index.nginx-debian.html` 文件，并用我们的 `index.html` 文件替换它，该文件放在 nginx 默认查找的位置。

然后，我们可以使用熟悉的 `docker build` 命令重新构建容器镜像，如清单 4-16 所示。

```
docker build .

shiva@wks01:~/container-static-website$ docker build .

Sending build context to Docker daemon  1.968MB

Step 1/7 : FROM ubuntu:22.04

---> 08d22c0ceb15

Step 2/7 : COPY ubuntupkgs/*.deb /tmp/

---> Using cache

---> 1bfeb9969945

Step 3/7 : RUN dpkg -i /tmp/*.deb

---> Using cache

---> 0feb1cd39cf6

Step 4/7 : RUN rm -rf /var/www/html/index.nginx-debian.html

---> Using cache

---> f1154c7b40a8

Step 5/7 : COPY index.html /var/www/html/

---> 0b06c88e4552

Step 6/7 : ENTRYPOINT ["/usr/sbin/nginx", "-g", "daemon off;"]

---> Running in 52a0f6c74a3b

Removing intermediate container 52a0f6c74a3b

---> 623180dcc6a1

Step 7/7 : EXPOSE 80/tcp

---> Running in 8be2c5e7e0e9

Removing intermediate container 8be2c5e7e0e9

---> 390c89ba092d

Successfully built 390c89ba092d

shiva@wks01:~/container-static-website$
```

清单 4-16

重新构建我们的容器镜像

记下容器 ID。然后我们使用该 ID 启动另一个容器来测试这个新镜像，如清单 4-17 所示；这次我们将本地端口更新为 8083，因为这是下一个可用的本地端口。

```
docker run -d --name mynginx02 -p 8083:80 390c89ba092d

curl localhost:8083

shiva@wks01:~/container-static-website$ docker run -d --name mynginx02 -p 8083:80 390c89ba092d
```


9da0cfa8be2200ccd976a888acd3c1fe1c67ec6f6e81ab697223ff6bed270847

shiva@wks01:~/container-static-website$ `curl localhost:8083`

My own container image

Hello world!

This is my index file embedded in my first container image!!

shiva@wks01:~/container-static-website$

清单 4-17

启动更新后的容器镜像，并通过一个未使用的端口暴露网络服务器

如我们所见，现在我们自己的 `index.html` 文件已经成功暴露出来！

### 为容器镜像添加标签

由于记忆和/或使用镜像 ID 非常不便，我们可以通过标签的形式为容器镜像赋予一个友好的名称。本节将具体执行此操作——为我们的容器镜像添加标签。首先，通过`docker images`命令查找要打标签的镜像的`IMAGE ID`，如代码清单 4-18 所示。

```
docker images

shiva@wks01:~/container-static-website$ docker images

REPOSITORY     TAG       IMAGE ID       CREATED          SIZE

             390c89ba092d   11 minutes ago   86.1MB

             aed4ca1695a0   38 minutes ago   86.1MB

ubuntu/nginx   latest    c1c59dacd1ed   4 weeks ago      140MB

ubuntu         22.04     08d22c0ceb15   4 weeks ago      77.8MB

ubuntu         latest    08d22c0ceb15   4 weeks ago      77.8MB

ubuntu         20.04     1c5c8d0b973a   4 weeks ago      72.8MB

hello-world    latest    feb5d9fea6a5   18 months ago    13.3kB

shiva@wks01:~/container-static-website$
```

代码清单 4-18

显示当前容器镜像列表的输出

直接使用`IMAGE ID`非常不便；让我们为它们添加标签，使其更友好。标记镜像的命令很简单，其格式如下：

```
Usage:  docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

就我们而言，我们希望将`IMAGE ID` `390c89ba092d`命名为`mynginx:01`，因为该镜像包含我们构建的 nginx 网络服务器，如代码清单 4-19 所示。

容器镜像标签支持友好的`TARGET_IMAGE[:TAG]`格式；通常`TARGET_IMAGE`保持不变，而`[:TAG]`字段则用作版本字段，常用递增数字，因为在容器镜像的生命周期中，我们会不断进行修改、应用更新等操作；因此，版本控制将非常有用！由于这是我们的第一个版本，我们选择`01`作为`[:TAG]`的值，并将`mynginx`作为镜像的`TARGET_IMAGE`（友好）名称。

```
docker tag 390c89ba092d mynginx:01

shiva@wks01:~/container-static-website$ docker tag 390c89ba092d mynginx:01

shiva@wks01:~/container-static-website$
```

代码清单 4-19

为容器镜像添加标签

然后使用`docker images`命令进行验证，如代码清单 4-20 所示。

```
docker images

shiva@wks01:~/container-static-website$ docker images

REPOSITORY     TAG       IMAGE ID       CREATED          SIZE

mynginx        01        390c89ba092d   13 minutes ago   86.1MB

             aed4ca1695a0   40 minutes ago   86.1MB

ubuntu/nginx   latest    c1c59dacd1ed   4 weeks ago      140MB

ubuntu         22.04     08d22c0ceb15   4 weeks ago      77.8MB

ubuntu         latest    08d22c0ceb15   4 weeks ago      77.8MB

ubuntu         20.04     1c5c8d0b973a   4 weeks ago      72.8MB

hello-world    latest    feb5d9fea6a5   18 months ago    13.3kB

shiva@wks01:~/container-static-website$
```

代码清单 4-20

输出显示我们的容器镜像及其应用的新标签

注意，`IMAGE ID` `390c89ba092d`现在已拥有名称`mynginx`和标签`01`；我们现在可以使用这个友好的名称启动容器，如代码清单 4-21 所示。

```
docker run -d --name mynginx04 -p 8084:80 mynginx:01

shiva@wks01:~/container-static-website$ docker run -d --name mynginx04 -p 8084:80 mynginx:01

20d136c66141942f167a5f3cf24a3d30a68d0bc8559ab8ff17b1f788d16d3886

shiva@wks01:~/container-static-website$
```

代码清单 4-21

启动容器镜像并通过未使用的端口暴露网络服务器

容器成功启动；然后我们可以使用熟悉的`docker ps`命令进行验证，如代码清单 4-22 所示。

```
docker ps

shiva@wks01:~/container-static-website$ docker ps

CONTAINER ID   IMAGE                 COMMAND                    CREATED          STATUS          PORTS                                   NAMES

20d136c66141   mynginx:01            "/usr/sbin/nginx -g ..."   18 seconds ago   Up 17 seconds   0.0.0.0:8084->80/tcp, :::8084->80/tcp   mynginx04

9da0cfa8be22   390c89ba092d          "/usr/sbin/nginx -g ..."   15 minutes ago   Up 15 minutes   0.0.0.0:8083->80/tcp, :::8083->80/tcp   mynginx02

50231cd5dd48   aed4ca1695a0          "/usr/sbin/nginx -g ..."   22 minutes ago   Up 22 minutes   0.0.0.0:8082->80/tcp, :::8082->80/tcp   mynginx01

5e25f3c059ec   ubuntu/nginx:latest   "/docker-entrypoint...."   3 hours ago      Up 3 hours      0.0.0.0:8081->80/tcp, :::8081->80/tcp   nginx02

b51b6f4a5934   ubuntu/nginx:latest   "/docker-entrypoint...."   3 hours ago      Up 3 hours      0.0.0.0:8080->80/tcp, :::8080->80/tcp   nginx01

shiva@wks01:~/container-static-website$
```

代码清单 4-22

确认容器成功启动

注意，镜像名称已在整个 Docker 生态系统中得到体现。

## 本章小结

在本章中，我们学习了如何创建自己的容器镜像。掌握这一过程至关重要，因为企业级应用通常具有多项依赖；可能需要反复尝试才能正确完成。如果你的大部分工作依赖于为自研或企业级应用构建容器，请花时间深入学习这一过程。有时，构建自己的容器可能比使用预构建容器更容易，因为自己的容器可以让你摆脱预构建容器的限制。

由于这个过程可以通过你喜爱的 CI 工具（例如 Jenkins）实现自动化，最终你的容器构建过程将变得可靠，因为人工干预将降到最低，并且构建过程本身是代码驱动的，从而在 DevOps 或 DevSecOps 运维范式中走向成熟。

## 动手实践

与之前的练习类似，尝试使用`apache2/httpd`服务器构建自己的容器，包含自定义的`index.html`，并完成构建、发布和运行。