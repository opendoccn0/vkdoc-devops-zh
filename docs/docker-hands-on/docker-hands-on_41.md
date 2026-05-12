# 容器入口点

```
ENTRYPOINT ["/bin/launch.sh"]
```

上述 Dockerfile 将基于 CentOS 创建一个镜像，并使用配置文件和启动文件来配置 Consul 代理。

6. 现在，你的文件夹和文件结构应如下所示。

![](img/00224.jpeg)

## 构建 Consul 镜像

现在，我们已将 Dockerfile 和 Consul 配置文件放置到位。在 `consul` 目录下，运行以下 Docker 构建命令来构建 Consul 镜像。

```
docker build -t consul-image .
```

![](img/00225.jpeg)

## 创建单个 Consul 实例

成功构建 Consul 镜像后，运行以下命令在 Docker 主机上创建单个 Consul 实例，以检查一切是否正常工作。

```
docker run -p 8400:8400 -p 8500:8500 -p 8600:53/udp -h node1 consul-image \    -server –bootstrap
```

上述命令将使用本地的 `consul-image` 创建一个主机名为 `node1` 的容器。我们暴露了 8400（RPC）、8500（HTTP）和 8600（DNS）端口，以便尝试所有接口。

![](img/00226.jpeg)

容器创建后，你可以通过浏览器使用服务器 IP 加端口 8500 来访问 Consul 用户界面。

```
http://< 公有或私有 IP >:8500
```

![](img/00227.jpeg)

## 设置 Consul 集群

你可以在单节点和多节点上设置 Consul 集群。在本节中，我们将探讨单主机和多主机 Consul 集群的设置。

### 单主机 Consul 集群

在此设置中，我们将在同一台主机上启动三个 Consul 节点用于实验。我们将使用 `-bootstrap-expect 3` 参数启动第一个节点，该参数会等待另外两个节点加入以形成集群。我们将使用 Dockerfile 创建的 `consul-image` 来进行此单节点集群设置。

按照以下步骤创建单节点 Consul 集群。

1. 使用 `-bootstrap-expect 3` 参数启动第一个节点，以等待另外两个节点加入集群。运行以下命令启动第一个节点。

```
docker run -d --name node1 -h node1 consul-image -server -bootstrap-expect 3
```

![](img/00228.jpeg)

2. 接下来，我们将使用主机内部 IP 将另外两个节点加入到 `node1`。因此，使用以下命令将主机内部 IP 存储到 `JOIN_IP` 变量中。

```
JOIN_IP="$(docker inspect -f '{{ .NetworkSettings.IPAddress }}' node1)"
```

3. 使用以下命令，通过 `join` 参数和 `JOIN_IP` 启动第二个节点。

```
docker run -d --name node2 -h node2 consul-image -server -join $JOIN_IP
```

![](img/00229.jpeg)

4. 使用以下命令，通过 `join` 参数和 `JOIN_IP` 启动第三个节点。

```
docker run -d --name node3 -h node3 consul-image -server -join $JOIN_IP
```

![](img/00230.jpeg)

5. 现在，如果你检查第三个容器的 Docker 日志，你会看到消息 “leader elected”。至此，我们已拥有了一个正常运行的 Consul 集群。

```
docker logs <容器-id>
```

![](img/00231.jpeg)

现在我们有了一个包含三个节点的单主机集群，但由于我们没有为已创建的节点进行任何端口映射，因此无法访问集群的用户界面。我们可以通过以客户端模式启动另一个 Consul 代理节点来访问 Consul 用户界面。这意味着该节点不会参与共识仲裁，但我们可以用它来访问 Consul UI。

6. 因此，让我们再创建一个不带 `server` 参数的容器，使其以客户端模式运行，以便访问 Consul UI。运行以下命令创建第四个 Consul 客户端节点。

```
docker run -d -p 8400:8400 -p 8500:8500 -p 8600:53/udp -h node4  \     consul-image  -join $JOIN_IP
```

![](img/00232.jpeg)

7. 现在，我们可以使用主机 IP 加端口 8500 来访问 Consul UI。

```
http://hostip:8500
```

![](img/00233.jpeg)

### 多主机 Consul 集群

在本节中，我们将创建一个包含 3 节点的多主机 Consul 集群。

**注意：** 在此演示中，我们将使用三个启用了私有网络功能的 Amazon EC2 实例。这三个实例将能够通过其私有 IP 相互通信。


好的，作为一名高级文档工程师和翻译员，我将遵循您的注意事项和示例，将给定的英文文本翻译成中文。


我们有三个 Docker 主机（`node1`、`node2`和`node3`），将在其上安装 `consul` agent 以形成一个集群。这三个 Docker 主机都可以通过私有 IP 相互通信。

本演示中使用的 Docker 镜像来自 Docker 仓库（`progrium/consul`），它是一个预配置了 `consul` agent 的公共镜像。如果你想使用我们在单主机设置中创建的镜像，则需要将该镜像提交并发布到你的 Docker 仓库。

以下是启动多主机集群的要求：

*   每个主机应具有一个私有 IP，并且能够使用该私有 IP 与其他主机通信。
*   必须在每个主机上打开所有必要的端口。
*   一个配置了 `consul` agent 的镜像。

以下是集群设置命令中使用的标志：

*   `-bootstrap-expect 3`：此标志将使主机等待，直到三个主机连接在一起形成一个集群。此参数仅用于第一个节点。
*   `-advertise`：此标志将私有 IP 传递给 `consul`。
*   `-join`：第二个和第三个节点将使用此标志加入集群。

现在让我们开始设置。按照以下步骤设置多主机集群。

1.  在 `node1` 上运行以下命令（将 `172.0.0.87` 替换为 `node1` 的私有 IP，将 `172.17.42.1` 替换为 Docker 桥接的 IP）：
    ````
    docker run -d -h node1 -v /mnt:/data \
    -p 172.0.0.87:8300:8300 \
    -p 172.0.0.87:8301:8301 \
    -p 172.0.0.87:8301:8301/udp \
    -p 172.0.0.87:8302:8302 \
    -p 172.0.0.87:8302:8302/udp \
    -p 172.0.0.87:8400:8400 \
    -p 172.0.0.87:8500:8500 \
    -p 172.17.42.1:53:53/udp \
    progrium/consul -server -advertise 172.0.0.87 -bootstrap-expect
    ````
    ![](img/00234.jpeg)

2.  在 `node2` 上运行下面给出的命令，并使用其私有 IP。`-join` 标志中提到的 IP 是 `node1` 的 IP。
    ````
    docker run -d -h node2 -v /mnt:/data  \
    -p 172.0.0.145 :8300:8300 \
    -p 172.0.0.145 :8301:8301 \
    -p 172.0.0.145 :8301:8301/udp \
    -p 172.0.0.145 :8302:8302 \
    -p 172.0.0.145 :8302:8302/udp \
    -p 172.0.0.145 :8400:8400 \
    -p 172.0.0.145 :8500:8500 \
    -p 172.17.42.1:53:53/udp \
    progrium/consul -server -advertise 172.0.0.145  -join 172.0.0.87
    ````
    ![](img/00235.jpeg)

3.  在 `node3` 上运行以下命令，并带上相应的私有 IP 地址。
    ![](img/00236.jpeg)

4.  现在，你可以使用任何主机 IP 后跟端口 `8500` 访问 `consul` UI：
    `http://hostip:8500`
    ![](img/00237.jpeg)

5.  你可以使用以下 Docker 命令检查集群的日志：
    `docker logs <container id>`
    你可以通过停止一个节点或停止 Docker 服务来检查日志。如果服务失败，你可以在日志和 Web UI 中查看它，如下面的图片所示。
    `docker logs  1020570f03e0`
    ![](img/00238.jpeg)
    ![](img/00239.jpeg)

注意：如果领导者节点失败，另一个节点将根据 `consul` 的算法选举自己为领导者。

到目前为止，我们已经在单主机和多主机上设置了集群。接下来，我们将研究如何使用 `registrator` 工具将容器自动注册到 `consul`。该工具监听主机上的 Docker 事件，并在容器启动或终止时进行注册和注销。

### 使用 Registrator 注册服务

如果你使用的是 `consul`，则每个启动的容器都应注册到 `consul` 注册中心。你可以在每个容器上运行 `consul` agent，或者使用 `registrator` 工具自动注册容器服务。

`Registrator` 是 Docker 的一个服务注册中心桥接器，用于自动将新容器注册到 `consul` 注册中心。通过在 Docker 主机上运行一个 `registrator` 容器，`Registrator` 使这变得非常容易，无需在每个容器上运行 `consul` agent。

`Registrator` 被建模成一个容器。我们只需在 `consul` 集群中的 Docker 主机上运行该容器即可。我们也可以在多主机 `consul` 集群上运行 `registrator` 容器。我们将使用公共的 `registrator` Docker 镜像（`progrium/registrator`）进行设置。

按照以下步骤在 `consul` 集群上设置 `registrator`。

1.  在 `node1` 上运行以下命令：
    ````
    docker run -d \
    -v /var/run/docker.sock:/tmp/docker.sock \
    -h $HOSTNAME progrium/registrator consul://172.0.0.87:8500
    ````
    ![](img/00240.jpeg)
    在其他两个节点上使用相应的 `consul` IP 运行 `registrator` 容器。

2.  现在，你可以使用容器 ID 检查 Docker 日志，以确认 `registrator` 是否按预期工作。
    `docker logs \ 1e6022e5db3483e1029a7178c9d9b53d78926ab790d4bcafc2b4255a8ad3ba72`
    ![](img/00241.jpeg)
    日志的最后一行显示 `registrator` 正在监听 Docker 事件。这意味着我们的 `registrator` 容器运行正常，没有任何错误。一旦它开始运行，你基本上可以启动任何 Docker 容器，无需额外操作即可将其注册到 `consul` 注册中心。`Registrator` 将通过监听 Docker 事件来处理注册过程。

3.  现在，我们使用公共镜像（`Dockerfile/redis`）运行一个 `redis` 容器，以检查它是否会自动注册到 `consul` 注册中心。该 `redis` 镜像没有为服务发现做任何特殊处理，它只是一个普通的 `redis` 镜像。运行以下命令来部署一个 `redis` 容器。
    `docker run -d -P Dockerfile/redis`
    ![](img/00242.jpeg)

4.  现在，如果你检查 `consul` UI，你将看到 `redis` 服务已自动注册到我们的 `consul` 集群，无需任何额外工作。
    ![](img/00243.jpeg)

5.  现在在 `node2` 上运行相同的 `redis` 容器，以检查它是否使用相同的服务名称在其他节点上注册。一旦 `redis` 容器部署在 `node2` 上，检查 `consul` UI 并点击 `redis` 服务。你将看到两个 `redis` 实例在两个主机上运行，服务名称为 `redis`，如下图所示。
    ![](img/00244.jpeg)

6.  默认情况下，`registrator` 使用作者指定的镜像名称作为服务名称。你可以通过在部署容器时指定服务名称、服务标签作为环境变量来覆盖此设置。我们使用以下命令部署一个具有不同服务名称的相同 `redis` 容器。
    `docker run -d -P -e "SERVICE_NAME=db" dockerfile/redis`
    ![](img/00245.jpeg)
    容器启动后，你可以在 `consul` UI 中检查新注册的、服务名称为 `db` 的 `redis` 容器。
    ![](img/00246.jpeg)

7.  现在，让我们在 `node1` 上运行一个带有服务标签 `primary` 和服务名称 `db` 的 `db` 服务。
    `docker run -d -P -e "SERVICE_NAME=db" -e "SERVICE_TAGS=primary" \ dockerfile/redis`
    ![](img/00247.jpeg)
    现在，如果你在 `consul` UI 中查看 `db` 服务，你将会发现一个 `redis` 实例带有 `primary` 标签。标签在诸如数据库等服务中非常有用，可用于区分主服务和辅助服务。
    ![](img/00248.jpeg)

现在，我们拥有一个带有自动注册容器服务的集群。接下来，我们将研究如何发现已注册的服务以供其他应用程序容器使用。`consul` 中的服务可以通过 DNS 或 HTTP API 发现。

**示例 HTTP 请求：**

使用 HTTP 请求，你可以获取服务详细信息并在你的应用程序中使用。运行以下命令以获取我们之前部署的 `db` 服务的详细信息。
`curl -s http://54.169.114.179:8500/v1/catalog/service/db`
![](img/00249.jpeg)

**示例 DNS 请求：**

与 HTTP 类似，使用 `consul` 的 DNS 服务，你可以获取在 `consul` 上注册的特定服务的详细信息。在集群中的任何节点上运行以下命令，以使用 DNS 获取服务详细信息。
`dig @$BRIDGE_IP -t SRV db.service.consul`
![](img/00250.jpeg)

你还可以通过指定标签来查找服务。我们在本节前面创建了一个带有 `primary` 标签的 `db` 服务。
运行以下命令以查找带有 `primary` 标签的 `db` 服务。
![](img/00251.jpeg)

### 使用 Mesos 进行 Docker 集群管理



