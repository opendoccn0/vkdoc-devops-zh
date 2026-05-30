# 4. 网络

在本章中，你将了解网络相关的内容，以及容器在默认情况下相互隔离后如何实现通信。这种隔离可以保护容器，防止其中一个容器登录到另一个容器内部并造成破坏。此外，容器默认情况下也与互联网隔离。你将学习容器如何相互通信、如何与主机通信，以及如何将其服务发布到互联网上。

因此，本章将涵盖以下主题：

- 使用桥接网络的 Docker 社区版 (CE) 网络
- 使用覆盖网络的 Swarm 网络
- Kubernetes 网络基础

## 容器的隔离网络

Docker 强大的安全特性之一是对各种命名空间进行隔离。在本章中，我们将仅关注网络命名空间。该模型依赖于每个容器都拥有自己的网络栈和资源，这些资源被隔离在一个沙箱中。*沙箱* 意味着默认情况下将容器与互联网、网络以及其他容器隔离开。沙箱包括以太网接口、端口、路由表和 DNS 配置。

每次创建容器时，它都会被分配一个唯一的 IP。你可以通过使用 `docker container inspect <容器名称或 ID>` 并滚动到 `网络设置` 来检查容器，或者通过添加格式选项 `docker inspect --format='{{.NetworkSettings.IPAddress}}' <容器名称/ID>` 来获取该 IP。

默认情况下，除非指定连接到用户定义的网络，否则容器会连接到桥接网络。要列出网络，请运行 `docker network ls`，如图 4-1 所示。

![](img/519734_1_En_4_Fig1_HTML.jpg)

图 4-1 列出网络

如果你在 Docker 社区版 (CE) 上运行上述命令，Docker 引擎会默认为你创建上述三个网络：`bridge`、`host` 和 `none`。

- `none`：用于容器内部本地通信的回环 (`lo`) 接口。
- `host`：容器会挂载到主机的网络栈上，并共享主机的 IP 地址和端口。
- `bridge`：如果未使用 `docker run` 子命令的 `--net` 选项配置网络，则为默认网络。

由于容器默认是隔离的，它们通过端点/虚拟以太网接口进行通信，数据包通过 `docker0` 网络传输。`docker0` 充当一个交换机，允许帧在容器和外部网络之间传输，如图 4-2 所示。

![](img/519734_1_En_4_Fig2_HTML.png)

图 4-2 桥接网络

## 用户定义的桥接网络

你可以将容器分组到用户定义的私有网络中。你可以明确选择哪些容器可以连接到哪个网络。例如，你有四个容器。其中两个连接到名为 `mynet` 的用户定义网络，一个连接到默认的桥接网络，还有一个同时连接到了这两个网络：`mynet` 和 `docker0`，如图 4-3 所示。

![](img/519734_1_En_4_Fig3_HTML.jpg)

图 4-3 用户定义的网络

要定义这四个容器，请运行清单 4-1。在清单 4-1 中，要创建一个新的用户定义的桥接网络，你需要使用 `docker network create` 子命令，并将 `driver` 指定为 `bridge`。要将容器连接到网络，请使用 `docker network connect`。使用 `-itd` 选项创建容器，以启用交互式终端守护进程模式。使用 `--net` 或 `--network` 指定网络，并使用 `--name` 为容器命名。这里使用的镜像是 `ubuntu`，命令是 `bash`。现在，这四个容器正在后台以守护进程模式运行。

接下来，检查两个网络 `mynet` 和 `bridge`，以获取容器的 IP。如前所述，你也可以通过检查每个容器来获取它们的 IP。

连接到 `c3`，并在该容器内安装 `ping` 工具，因为这个最新镜像（截至本书编写时）并未预装该工具。你可以通过运行 `apt-get update && apt-get install -y iputils-ping` 来更新内核并安装 `ping`。

现在，通过使用 `-c 2` 选项（后跟容器名称或 IP）向其他每个容器发送两个数据包来执行 `ping` 操作。对于 `c1`、`c2` 和 `c3`，使用名称或 IP 都可以，因为它们都连接到了一个用户定义的网络。

但是，对 `c4` 使用名称进行 ping 操作将无法生效，因为它连接到了桥接网络。请使用其 IP 进行 ping 操作。这会正常工作。这就是默认桥接网络和用户定义桥接网络之间的一个区别。尝试在其他容器上重复此操作。点击退出序列：`Ctrl+P` 后跟 `Ctrl+Q`。当容器仍在守护进程模式下运行时，shell 提示符会显示出来。如果你使用 `exit` 命令退出了容器，则需要先启动容器才能继续。要启动容器，请运行 `docker start <容器名称/ID>`。

例如，如果你连接到 `c2`，它将能够使用名称或 IP ping 通 `c1` 和 `c3`，但根本无法 ping 通 `c4`，因为它们不在同一个网络上。同样地，`c1` 也无法连接到 `c4`，无论是通过名称还是 IP。

总之，连接到两个网络的 `c3` 可以连接到用户定义网络上的所有其他容器，也可以连接到 `c4`，因为它们都连接在默认的桥接网络上。

```markdown
# Docker 网络与端口暴露

## 用户自定义网络示例

```bash
$ docker network create --driver bridge mynet
$ docker run -itd --net mynet --name c1 ubuntu bash
$ docker run -itd --net mynet --name c2 ubuntu bash
$ docker run -itd --net mynet --name c3 ubuntu bash
$ docker run -itd --name c4 ubuntu bash
$ docker network connect bridge c3
$ docker container ls
CONTAINER ID   IMAGE    COMMAND  CREATED       STATUS       PORTS NAMES
90eba8eced2b   ubuntu   "bash"   2 hours ago   Up 2 hours         c4
7a78595543fd   ubuntu   "bash"   2 hours ago   Up 2 hours         c3
d2a4afbe0a72   ubuntu   "bash"   2 hours ago   Up 2 hours         c2
2a7204098f1c   ubuntu   "bash"   2 hours ago   Up 2 hours         c1
$ docker network inspect mynet
--truncated—
"Containers": {
"2a7204098f1c3d7691b7266197f0b490322eec1e6d94034d22eea924be9e7f45": {
"Name": "c1",
"EndpointID": "fddc539c7509129c635092e2efce7f39163b8bea0de8a5652d2d993e49d8230e",
"MacAddress": "02:42:ac:13:00:02",
"IPv4Address": "172.19.0.2/16",
"IPv6Address": ""
},
"7a78595543fd104ac684b96ebe3b6f8be3a342ca738ae45b8ca019ea1698b0f6": {
"Name": "c3",
"EndpointID": "e6076bf274887966a41b8e4a445d73c048ddc671be2199d73a1c61d7981a4b00",
"MacAddress": "02:42:ac:13:00:04",
"IPv4Address": "172.19.0.4/16",
"IPv6Address": ""
},
"d2a4afbe0a72c0cacdebb262cf0f62058f9a9ad161705013533a179579d803eb": {
"Name": "c2",
"EndpointID": "a67ef9cce48bed6d6126745298e1ce23a9e1f8ab5d2d2de2034095ea353ab88f",
"MacAddress": "02:42:ac:13:00:03",
"IPv4Address": "172.19.0.3/16",
"IPv6Address": ""
}
$ docker network inspect bridge
--truncated--
"Containers": {
"7a78595543fd104ac684b96ebe3b6f8be3a342ca738ae45b8ca019ea1698b0f6": {
"Name": "c3",
"EndpointID": "c4112d7b0eaca58d2874b7fa2e4e3bc9551ebb2f4bc316ff9d44b506cbdb03c2",
"MacAddress": "02:42:ac:11:00:03",
"IPv4Address": "172.17.0.3/16",
"IPv6Address": ""
},
"90eba8eced2be1396c8817a1a686cd3481950c320fb232617e40cf8275dccc04": {
"Name": "c4",
"EndpointID": "d308c8a316569c3f123c51c4f5725cadbaafc6956ea25cc658039a05a88ead6a",
"MacAddress": "02:42:ac:11:00:02",
"IPv4Address": "172.17.0.2/16",
"IPv6Address": ""
}
$ docker attach c3
# apt-get update && apt-get install -y iputils-ping
# ping -c 2 c1
PING c1 (172.19.0.2) 56(84) bytes of data.
64 bytes from c1.mynet (172.19.0.2): icmp_seq=1 ttl=64 time=0.177 ms
64 bytes from c1.mynet (172.19.0.2): icmp_seq=2 ttl=64 time=0.124 ms
--- c1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.124/0.150/0.177/0.026 ms
# ping -c 2 c2
PING c2 (172.19.0.3) 56(84) bytes of data.
64 bytes from d2a4afbe0a72 (172.19.0.3): icmp_seq=1 ttl=64 time=0.061 ms
64 bytes from d2a4afbe0a72 (172.19.0.3): icmp_seq=2 ttl=64 time=0.061 ms
--- c2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.061/0.061/0.061/0.000 ms
# ping -c 2 c4
ping: c4: No address associated with hostname
# ping -c 2 
root@7a78595543fd:/# ping -c 2 172.17.0.2
PING 172.17.0.2 (172.17.0.2) 56(84) bytes of data.
64 bytes from 172.17.0.2: icmp_seq=1 ttl=64 time=0.196 ms
64 bytes from 172.17.0.2: icmp_seq=2 ttl=64 time=0.117 ms
--- 172.17.0.2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1000ms
rtt min/avg/max/mdev = 0.117/0.156/0.196/0.039 ms
```

*清单 4-1：用户自定义网络示例*

## 暴露容器端口

在前一节中，你了解了容器之间如何进行通信。在本节中，你将学习如何从外部主机访问容器内部的服务。这通过暴露容器端口来实现。暴露容器服务并进行端口映射有两种方式：

1.  在命令行中使用 `run` 命令的 `-p` 或 `--publish` 选项进行绑定。

2.  在 `Dockerfile` 中暴露端口，然后使用 `-P` 选项。

`-p` 选项的一个示例是 `docker run -d -p 80 nginx`。在这种情况下，Docker 引擎会将容器内的端口 80 绑定到主机上的一个随机有效端口。因此，容器内的服务将被暴露并可以被访问。要查找端口绑定信息，可以使用 `docker container ls -a`。在 `PORTS` 列下，你将会找到系统生成的主机端口和你指定的容器端口。此外，你还可以使用 `docker port <容器名称/ID>` 或 `docker inspect --format='{{.NetworkSettings.Ports}}' <容器名称/ID>`，如清单 4-2 所示。

在这个例子中，Docker 引擎生成了端口 49153。这个主机端口被绑定到了 `nginx` 容器内部的端口 80。你也可以像 `nginx1` 容器那样指定主机端口为 81，而不让引擎自动分配，使用命令 `-p 81:81`。然而，如果你这样做了，必须自行跟踪所分配的主机端口。如果你将一个已被使用的主机端口分配给另一个容器，新容器将会失败，因为该端口已经被绑定。你可以通过在浏览器中输入 `http://localhost:81` 来访问运行在容器内的 `nginx` 服务。
```

对于 `-p` 选项，完整的语法是 `<IP>:<主机端口>:<容器端口>`。不过，只有容器端口是必填参数；IP 地址和主机端口是可选的。因此，我们可以找到以下各种变体示例：

*   `docker run -p 195.23.0.15:80:80`（在此示例中指定了 IP 地址、主机端口和容器端口）

*   `docker run -p 80:80`（在此示例中指定了主机端口和容器端口；IP 地址将为 `0.0.0.0`，表示该服务可公开访问）

*   `docker run -p 80`（在此示例中只指定了容器端口，让引擎为你生成一个空闲的主机端口；IP 地址将为 `0.0.0.0`）

*   `docker run -p 195.23.0.15::80`（在此示例中指定了 IP 地址和容器端口；守护进程将为你生成主机端口）

```bash
$ docker run -d --name nginx -p 80 nginx
f9ed674b9790a6eef02416de3f8cede65b62a60179ef054919addafd9b7f472c
$ docker container ls -a
CONTAINER ID   IMAGE     COMMAND                   CREATED          STATUS                   PORTS                    NAMES
f9ed674b9790   nginx     "/docker-entrypoint...."  2 seconds ago    Up Less than a second    0.0.0.0:49153->80/tcp    nginx
$ docker port nginx
80/tcp -> 0.0.0.0:49153
$ docker inspect --format='{{.NetworkSettings.Ports}}' nginx
map[80/tcp:[{0.0.0.0 49153}]]
$ docker run -d --name nginx1 -p 81:81 nginx
6f54b50dd1ac21f4df8d3969f33641ff3198ece3cbd8ed6802258864024f308e
$ docker container ls
CONTAINER ID  IMAGE  COMMAND                    CREATED        STATUS                  PORTS                        NAMES
6f54b50dd1ac  nginx   "/docker-entrypoint...."  1 second ago   Up Less than a second   80/tcp, 0.0.0.0:81->81/tcp   nginx1
f9ed674b9790  nginx   "/docker-entrypoint...."  4 seconds ago  Up 2 seconds            0.0.0.0:49153->80/tcp        nginx
```

*清单 4-2：容器端口绑定*

接下来让我们尝试第二种方式：使用 `Dockerfile` 和 `-P` 选项。我们首先创建 `Dockerfile`。第二步是将此 `Dockerfile` 构建成一个镜像。最后一步是使用 `-P` 选项基于此镜像运行一个容器。

现在，执行 `vi Dockerfile` 来编写你的 `Dockerfile`。正如第 3 章所述，`Dockerfile` 必须没有任何扩展名，并且必须使用大写字母 D。你可以使用 `vi`、`nano`、记事本或任何文字处理软件来编写 `Dockerfile`，如代码清单 4-3 所示。

```dockerfile
FROM nginx

EXPOSE 80
```

*代码清单 4-3：暴露容器端口的 Dockerfile*

现在，按照代码清单 4-4 所示，构建镜像并将其命名为 `nginx2`，并且不要忘记在 `build` 子命令末尾添加 `.`，以指示 `Dockerfile` 位于当前路径，而不是在子目录中。我们将使用 `-P` 选项从这个镜像创建一个名为 `nginx2` 的容器。你可以在 `Dockerfile` 中的同一条 `EXPOSE` 指令中暴露多个端口。`-P` 选项告诉 Docker 将每个已暴露的容器端口绑定到主机接口上的一个随机端口。然后，列出你当前拥有的所有正在运行的容器，并检查它们的主机和容器端口。

```bash
$ docker build -t nginx2 .

Sending build context to Docker daemon     47MB

Step 1/2 : from nginx

---> dd34e67e3371

Step 2/2 : expose 80

---> Running in d78648314b32

Removing intermediate container d78648314b32

---> 230c445ba6e9

Successfully built 230c445ba6e9

Successfully tagged nginx2:latest

$ docker run -d --name nginx2 -P nginx2

a5ee663cb23c47b73f12b796f02f4bafa9575e03217878cdbbfb23b6619fa6a9

$ docker container ls

CONTAINER ID   IMAGE     COMMAND                    CREATED          STATUS          PORTS                        NAMES

a5ee663cb23c   nginx2    "/docker-entrypoint...."   17 seconds ago   Up 16 seconds   0.0.0.0:49154->80/tcp        nginx2

6f54b50dd1ac   nginx     "/docker-entrypoint...."   25 minutes ago   Up 25 minutes   80/tcp, 0.0.0.0:81->81/tcp   nginx1

f9ed674b9790   nginx     "/docker-entrypoint...."   25 minutes ago   Up 25 minutes   0.0.0.0:49153->80/tcp        nginx
```

*代码清单 4-4：在 Dockerfile 中暴露容器端口*

## Windows 与 Linux 之间网络方面的一些差异

如果你是在 Windows 而非 Linux 上运行前面的代码清单，你会发现一些差异：

![](img/519734_1_En_4_Fig4_HTML.jpg)
图 4-4
Windows 主机上的网络

*   没有桥接网络，如图 4-4 所示。
*   `localhost`必须被显式发布。由于 Windows 无法解析`localhost`，你不能像上一节那样使用`http://localhost:81`。有关更多信息，请访问[`https://docs.docker.com/v17.09/docker-for-windows/#explore-the-application-and-run-examples`](https://docs.docker.com/v17.09/docker-for-windows/)。

![](img/519734_1_En_4_Fig5_HTML.jpg)
图 4-5
使用`ipconfig`获取容器的 IP 地址

*   要访问 Windows Docker 主机上的站点，你需要使用`ipconfig`命令通过容器的 IP 地址发起请求，如图 4-5 所示。有关更多信息，请访问[`https://blog.sixeyed.com/published-ports-on-windows-containers-dont-do-loopback/`](https://blog.sixeyed.com/published-ports-on-windows-containers-dont-do-loopback/)。

在图 4-5 输出的第二部分，在交换机以太网适配器信息中，检查 IPv4 地址。你会找到 IP 地址，例如`172.19.118.11`。假设我们正在运行一个统计网站点击次数的 Web 应用程序。该应用程序使用 Python、Redis 和 Flask。现在，在浏览器中使用该 IP 地址代替`localhost`以及主机端口，如图 4-6 所示。

![](img/519734_1_En_4_Fig6_HTML.png)
图 4-6
使用 IP 地址代替`localhost`

## Swarm 网络

在前面的章节中，我们提到了 Docker CE 默认创建的三个网络，分别是`none`、`host`和`bridge`。它们分别使用`null`、`host`和`bridge`驱动。这些并不是 Docker 中唯一可用的驱动。还有`overlay`和`macvlan`驱动。

使用`macvlan`驱动的网络会为容器添加一个 MAC 地址。因此，它在网络上表现为一个物理设备，并且 Docker 根据 MAC 地址路由数据包。

在本节中，我们将重点介绍使用`overlay`驱动的网络。当你初始化一个 swarm 时，Docker 会默认为你创建一个使用`overlay`驱动的`ingress`网络。你也可以创建自己的用户定义的`overlay`网络。当你需要在多个 Docker 守护进程主机之间建立分布式网络，并且需要在不同主机上的多个容器之间通信时，你应该使用`overlay`网络。同样，当你有需要相互交互的 swarm 服务时，也需要使用它。

让我们来看一个例子。首先，我们将构建一个包含一个管理节点和一个工作节点的简单 swarm。我们可以使用 Docker playground（[`https://labs.play-with-docker.com`](https://labs.play-with-docker.com)）来进行这个动手实验。在左侧面板上，点击`CREATE NEW INSTANCE`两次，创建`node1`和`node2`。我们将通过运行`$docker swarm init --advertise-addr <Node IP>`将`node1`设置为管理节点。你可以从页面顶部获取节点 IP。如果你想向 swarm 添加一个工作节点，会生成一个长令牌，如代码清单 4-5 所示。这个生成的长令牌也是 Docker 的安全特性之一。

```
$ docker swarm init --advertise-addr 192.168.0.8

Swarm initialized: current node (ovkaxux7f04vt74sc3hduj8vk) is now a manager.

To add a worker to this swarm, run the following command:

docker swarm join --token SWMTKN-1-47hqnq5eivhk6g1jk9owyt4tuy7y9v8p8p4co0loaie7z6mys2-5wkplsmi7hlrwbfig67ly43yx 192.168.0.8:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

代码清单 4-5

初始化一个 Swarm

要添加一个工作节点，请复制这个命令`$docker swarm join`以及长令牌。要在 Docker playground 中进行复制和粘贴，你可以使用`Ctrl+Insert`进行复制，使用`Shift+Insert`进行粘贴。将此命令粘贴到`node2`上，使其作为工作节点加入 swarm，如下所示：

```
$ docker swarm join --token SWMTKN-1-47hqnq5eivhk6g1jk9owyt4tuy7y9v8p8p4co0loaie7z6mys2-5wkplsmi7hlrwbfig67ly43yx 192.168.0.8:2377

This node joined a swarm as a worker.
```

现在，返回`node1`并列出节点，如代码清单 4-6 所示。列出节点并观察`MANAGER STATUS`。你会看到一个是`Leader`，另一个是空的，这表明我们有一个管理节点（也是领导者）和一个工作节点。然后，我们将创建一个名为`mynet`的新网络，该网络使用`overlay`驱动。接下来，我们将创建一个在 swarm 上运行的服务，该服务暴露端口`80:80`，并在 swarm 的两个节点上创建两个服务副本。

因此，正如你所看到的，管理节点除了像对待 swarm 中其余节点一样为自己分配任务外，还承担了调度和负载均衡的额外任务。

```markdown
覆盖网络动手实验

现在，让我们将副本数扩展到五个。Docker 练习场只允许五个实例。最佳实践是始终使用奇数个管理节点。因此，我们新集群将由三个管理节点和两个工作节点组成。通过点击 **创建新实例** 创建三个新的实例 – node3、node4 和 node5。再次在 node1 上运行清单 4-7。

在 node3 和 node4 上运行生成的管理节点令牌。在 node5 上运行工作节点令牌指令。这样我们将拥有 node1、node3 和 node4 作为管理节点，node2 和 node5 作为工作节点。在 node1 上，再次列出节点，如清单 4-8 所示。列表显示五个节点，其中 node1 是 Leader，node3 和 node4 是 Reachable 管理节点，node2 和 node5 是工作节点。现在通过在 node1 上运行 `docker service scale nginx=5` 将服务扩展到五个副本。你也可以使用 `docker service update --replicas=5 nginx` 来扩展服务数量。

```bash
$ docker node ls
ID                            HOSTNAME   STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
ovkaxux7f04vt74sc3hduj8vk *   node1      Ready     Active         Leader           20.10.0
7gjlk7nbtc324n95d5rr5o5ze     node2      Ready     Active                          20.10.0
[node1] (local) root@192.168.0.8 ~
$ docker network create -d overlay mynet
7ga090ot7f092ptmz55axn1z9
[node1] (local) root@192.168.0.8 ~
$ docker service create --name nginx --network mynet --publish published=80,target=80,mode=host --replicas 2 nginx
7a05l9x2stuz50e7haz0ahwax
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service converged
[node1] (local) root@192.168.0.8 ~
$ docker service ls
ID             NAME      MODE         REPLICAS   IMAGE          PORTS
7a05l9x2stuz   nginx     replicated   2/2        nginx:latest
[node1] (local) root@192.168.0.8 ~
$ docker service ps nginx
ID             NAME      IMAGE          NODE      DESIRED STATE   CURRENT STATE           ERROR     PORTS
jekdowhdp01w   nginx.1   nginx:latest   node1     Running         Running 5 seconds ago   *:80->80/tcp
m1fihs281x21   nginx.2   nginx:latest   node2     Running         Running 5 seconds ago   *:80->80/tcp
```

清单 4-6

```bash
$ docker swarm join-token manager
To add a manager to this swarm, run the following command:
docker swarm join --token SWMTKN-1-47hqnq5eivhk6g1jk9owyt4tuy7y9v8p8p4co0loaie7z6mys2-237avlt7d2vdu351a5mkrv8lm 192.168.0.8:2377
[node1] (local) root@192.168.0.8 ~
$ docker swarm join-token worker
To add a worker to this swarm, run the following command:
docker swarm join --token SWMTKN-1-47hqnq5eivhk6g1jk9owyt4tuy7y9v8p8p4co0loaie7z6mys2-5wkplsmi7hlrwbfig67ly43yx 192.168.0.8:2377
```

清单 4-7

Swarm 加入命令
```

```
$ docker node ls
ID                            HOSTNAME   STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
ovkaxux7f04vt74sc3hduj8vk *   node1      Ready     Active         Leader           20.10.0
7gjlk7nbtc324n95d5rr5o5ze     node2      Ready     Active                          20.10.0
y31zv4hne3649e7ehu6teuezp     node3      Ready     Active         Reachable        20.10.0
w8h9gs7vr3egfatlvxy96iwfx     node4      Ready     Active         Reachable        20.10.0
36iorue55dunpszh7xc8tkmjp     node5      Ready     Active                          20.10.0
$docker service scale nginx=5
nginx scaled to 5
overall progress: 5 out of 5 tasks
1/5: running   [==================================================>]
2/5: running   [==================================================>]
3/5: running   [==================================================>]
4/5: running   [==================================================>]
5/5: running   [==================================================>]
$ docker service ps nginx
ID             NAME      IMAGE          NODE      DESIRED STATE   CURRENT STATE                ERROR          PORTS
jekdowhdp01w   nginx.1   nginx:latest   node1     Running         Running 43 minutes ago       *:80->80/tcp
m1fihs281x21   nginx.2   nginx:latest   node2     Running         Running 43 minutes ago       *:80->80/tcp
qunzv1l30dbe   nginx.3   nginx:latest   node3     Running         Running about a minute ago   *:80->80/tcp
thitxktooge8   nginx.4   nginx:latest   node4     Running         Running about a minute ago   *:80->80/tcp
tisjgp4p4lcy   nginx.5   nginx:latest   node5     Running         Running about a minute ago   *:80->80/tcp
[node1] (local) root@192.168.0.8 ~
$ docker service rm nginx
nginx
[node1] (local) root@192.168.0.8 ~
$ docker network rm mynet
mynet
清单 4-8
将服务副本扩展到五个
```

## 管理节点的最佳数量是多少？

- 三个、五个或七个管理节点。为什么？

可以将其视为一个投票过程。如果我们有偶数个（例如四个），其中两个投赞成票，另外两个投反对票，就会发生脑裂情况，无法做出决定。换句话说，任何一方都不拥有法定人数/多数。

- 不建议超过七个，因为达成共识所需的时间会更长。

- Swarm 管理节点原生支持高可用性（HA）。

- 这意味着一个或多个管理节点可以发生故障，而其他管理节点将保持 Swarm 集群运行。

- 管理节点要么是领导者，要么是追随者。这是 Raft 术语。

- 一个 N 管理节点集群最多能容忍丢失 (N – 1)/2 个管理节点。

## 数据中心拓扑

为了达到最佳容错能力，也需要注意数据中心拓扑。将管理节点分布到至少三个可用区以支持高可用性。更多信息，请查看 Swarm 管理指南：[`docs.docker.com/engine/swarm/admin_guide/`](https://docs.docker.com/engine/swarm/admin_guide/)。

管理节点总数     重新分区（三个可用区）

3                    1-1-1

5                    2-2-1

7                    3-2-2

9                    3-3-3

考试题：这几乎是 DCA 考试中必考的问题。

当一个 Swarm 集群中有七个管理节点时，它们应该如何分布在三个数据中心或可用区？

选择 3-2-2。

## 复制服务与全局服务

-   **复制服务**：默认的副本模式，会部署所需数量的副本，并在集群中尽可能均匀地分布。

-   **全局服务**：在 Swarm 中的每个节点上运行一个单独的副本。要部署全局服务，你需要在 `docker service create` 命令中传递 `--mode global` 标志。

## 端口发布模式

-   **Ingress**：默认模式，将端口发布到 Swarm 中的每个节点，即使是未运行服务副本的节点。

-   **Host**：仅在运行副本的 Swarm 节点上发布服务。

一个流行的 DCA 问题：什么命令可以确保服务任务之间的覆盖网络流量被加密？

答案：`$ docker network create -d overlay -o encrypted=true <network-name>`

## Kubernetes 网络

Kubernetes 的网络与常规网络略有不同。Kubernetes 使用`Service`为运行`Pod`的`Deployment`提供一个静态接口。`Service`提供了三个主要特性：

1.  稳定的 IP 地址

2.  DNS 名称

3.  端口

有三种类型的`Service`。可以将它们看作层层叠加的结构，如图 4-7 所示。`ClusterIP`用于在集群内部提供服务。`NodePort`用于使服务可以从集群外部访问。`LoadBalancer`用于集成云提供商。

![](img/519734_1_En_4_Fig7_HTML.jpg)

**图 4-7**

Kubernetes 服务

*   `ClusterIP` 类型的`Service`具有稳定的 IP 地址和端口，仅能从集群内部访问。它会在集群 DNS 中注册一个 DNS 名称、一个虚拟 IP 和一个端口。

*   `NodePort` 类型的`Service`构建在`ClusterIP`之上，允许从集群外部访问。它增加了一个名为`NodePort`的新端口，用于从集群外部访问该服务。

*   `LoadBalancer` 类型的`Service`构建在`NodePort`之上，并与云提供商的负载均衡器（例如 Azure）集成。

这些`Service`使用 YAML 文件定义，如 4-9 所示。此`Service`将发送到端口`8080`的请求流量路由到具有标签`app: nginx`的`Pod`中的端口`80`。

```
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 8080
      targetPort: 80
    - port: 4515
      targetPort: 443
```

**代码清单 4-9**

ClusterIP YAML 示例

## 总结

网络是 Docker 和 Kubernetes 中的一个关键概念。本章讨论了在独立网络和覆盖网络中，容器如何进行通信。由于 DCA 考试侧重于`Swarm`和`Kubernetes`编排器，本章也涵盖了这两部分内容。