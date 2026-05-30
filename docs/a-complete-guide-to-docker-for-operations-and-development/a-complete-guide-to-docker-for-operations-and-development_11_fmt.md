# 10. 编排

在本章中，你将了解如何将应用投入生产环境。这主要涉及服务定义和 YAML 文件的编写，无论你是使用 Docker Swarm 还是 Kubernetes 作为编排器。

因此，本章将涵盖以下主题：

- 从开发到生产的步骤

- 如何编写 `docker-compose` YAML 文件

- 如何编写 Kubernetes 清单 YAML 文件

## 从开发到生产

正如我们在前几章中所看到的，我们通过为每个容器独立编写代码及其 `Dockerfile` 来启动应用开发，以确保所需的依赖项和库能够正确安装并运行，如图 10-1 所示。

![](img/519734_1_En_10_Fig1_HTML.jpg)

图 10-1

从开发到生产的步骤

然后，我们将所有这些封装成一个镜像，并将其推送到镜像仓库。当我们想要将这些组件组合起来完成整个拼图时，会编写一个 YAML 文件来编排这些服务。当进入生产环境和进行水平扩展时，我们将层级提升一步到服务层。每个服务将由该镜像构建而成，并指定其他所需的选项以及满足客户需求所需的副本数量。

简而言之，服务就是生产环境中的容器。堆栈是一组相互关联的服务，它们共享依赖关系，并且可以一起进行水平扩展。这一层是分布式系统层次结构中的最高层。

在接下来的章节中，我们将学习如何为 Swarm 和 Kubernetes 编排器编写 YAML 文件。值得一提的是，市场上还有其他编排器，但 DCA 考试只涵盖这两种。

Swarm 服务和 Kubernetes 服务的 YAML 文件具有一个共同特点：它们都被划分为多个部分/顶级键。这些顶级键在每个部分前使用一个制表符或两个空格进行缩进（类似 Python），而子部分的格式为 `key: value`。该值可以是一个文件名，也可以跨越多行。对于 Swarm，我们通常编写一个文件来设置整个应用。另一方面，在 Kubernetes 中，我们会为每个对象编写一个文件。当然，我们也可以将它们合并到一个文件中，并在对象定义之间使用三个短横线进行分隔。

## 如何编写 Swarm 的 docker-compose YAML 文件？

Swarm 的 YAML 文件主要包含以下五个顶层键：

1. `version`：指定 Compose 文件格式的版本。要与 stacks 一起使用，值必须为 3.0 或更高版本。

2. `services`：所有操作发生的地方。我们在此定义构成 stack 的服务。

3. `networks`：列出所需的网络。

4. `secrets`：列出应用正常运行所需的密钥。

5. `volumes`：如果应用是有状态的，则在此键中定义服务所需的卷。

我们的 YAML 文件中不必包含所有这些键，只需包含应用正常运行所需的键即可。

让我们通过一个示例来演示所有这些信息。该应用名为示例投票应用：[`https://github.com/dockersamples/example-voting-app`](https://github.com/dockersamples/example-voting-app)。此示例已获得公共使用许可。它是一个简单的分布式应用，运行在多个 Docker 容器之上，并准备使用 swarm 和 Kubernetes 进行编排。该应用允许用户在猫和狗之间投票，并显示结果。

该应用由五个服务组成，如架构图 10-2 所示。有一个用 Python 编写的前端 Web 应用 `voting-app`，它允许我们在猫和狗之间投票。可通过端口 5000 访问。一个 Redis 服务收集投票。一个 .NET Core worker 服务消费投票并进行存储。一个由 Docker 卷支持的后端 PostgreSQL 数据库对投票进行统计。另一个用 Node.js 编写的前端 Web 应用实时显示投票结果，可通过端口 5001 访问。如我们所见，我们可以组合使用不同编程语言编写的服务。

![](img/519734_1_En_10_Fig2_HTML.jpg)

**图 10-2** 示例投票应用架构

现在，让我们查看 `docker-compose.yml` 文件，如清单 10-1 所示。在此文件中，我们有三个顶层键：`services`、`volumes` 和 `networks`。在 `services` 中，我们有 `vote`、`result`、`worker`、`redis` 和 `db`。在所有这些服务中，我们都指定了 `image`。在开发环境中，我们可以像这里所示的那样使用 `build` 关键字。然而，在生产环境中，我们必须构建镜像，将其推送到镜像仓库，并用 `image` 关键字替换 `build`。

我们不会详细解释所有服务的子键。以 `vote` 服务为例；该应用指定了命令、依赖项、卷、主机上的端口 5000 和容器上的端口 80，以及网络。其余服务几乎不言自明。

```
services:
  vote:
    build: ./vote
    # 本地开发使用 python 而非 gunicorn
    command: python app.py
    depends_on:
      redis:
        condition: service_healthy
    volumes:
      - ./vote:/app
    ports:
      - "5000:80"
    networks:
      - front-tier
      - back-tier
  result:
    build: ./result
    # 本地开发使用 nodemon 而非 node
    command: nodemon server.js
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./result:/app
    ports:
      - "5001:80"
      - "5858:5858"
    networks:
      - front-tier
      - back-tier
  worker:
    build:
      context: ./worker
    depends_on:
      redis:
        condition: service_healthy
      db:
        condition: service_healthy
    networks:
      - back-tier
  redis:
    image: redis:5.0-alpine3.10
    volumes:
      - "./healthchecks:/healthchecks"
    healthcheck:
      test: /healthchecks/redis.sh
      interval: "5s"
    ports: ["6379"]
    networks:
      - back-tier
  db:
    image: postgres:9.4
    environment:
      POSTGRES_USER: "postgres"
      POSTGRES_PASSWORD: "postgres"
    volumes:
      - "db-data:/var/lib/postgresql/data"
      - "./healthchecks:/healthchecks"
    healthcheck:
      test: /healthchecks/postgres.sh
      interval: "5s"
    networks:
      - back-tier
volumes:
  db-data:
networks:
  front-tier:
  back-tier:
```

**清单 10-1** 示例投票应用的 `docker-compose.yml` 文件

## 如何编写 Kubernetes 清单 YAML 文件？

在 Kubernetes 术语中，swarm 中的服务被称为应用。图 10-2 中提到的应用架构中的每个应用都必须有两个清单 YAML 文件来定义其对象。一个对象是 `deployment`，另一个是 `service`，如图 10-3 所示。所有应用都必须具有相同的命名空间。因此，如图 10-2 所示，只有一个命名空间文件。此文件夹的链接为[`https://github.com/dockersamples/example-voting-app/tree/master/k8s-specifications`](https://github.com/dockersamples/example-voting-app/tree/master/k8s-specifications)。

![](img/519734_1_En_10_Fig3_HTML.jpg)

**图 10-3** Kubernetes 文件规范

Kubernetes 清单 YML 文件中的主要顶层键是以下四个：

1. `apiVersion`：指示清单文件的版本。

2. `kind`：指定对象类型，例如 `pod`、`deployment`、`service`、`namespace`、`persistent volume`、`persistent volume claim` 或 `storage class`。

3. `metadata`：此键至关重要，因为它定义了标签。应用的名称是其中一个标签。我们可以为对象定义多个标签。同时，在 `metadata` 中，我们定义命名空间名称。

4. `spec`：这是操作发生的地方。在此顶层键中，我们定义副本数、选择器和模板。在模板内部，我们可以定义用于创建容器的镜像、端口以及运行应用所需的任何其他规范。

让我们检查一个应用 `vote` 的代码，并在清单 10-2、10-3 和 10-4 中查看其命名空间、部署和服务清单文件。其他应用 `redis`、`result`、`worker` 和 `db` 的格式与 `vote` 类似。

我们使用命名空间来允许多个项目共享同一个 Kubernetes 集群。因此，Kubernetes 需要命名空间来识别相互通信的互联应用，并将它们与其他项目隔离开来。换句话说，命名空间将集群划分为互联的子集群。

要定义它，如清单 10-2 所示，我们只需要前面列出的四个顶层键中的三个。我们定义 `apiVersion`，此对象的 `kind` 为 `namespace`，而 `metadata` 有一个子键 `name`，其值为 `vote`，该值将用于所有其他文件，稍后我们将看到示例。

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: vote
```

**清单 10-2** `vote` 命名空间 YML 文件

通常，部署负责自我修复和可伸缩性。Kubernetes 会在后台自动创建 Pod 副本和 ReplicaSet，而无需我们显式编写它们的代码。部署管理 ReplicaSet，而 ReplicaSet 管理 Pod。

要定义部署 YML 文件，如清单 10-3 所示，我们需要定义上述所有顶层键。这次 `kind` 是 `deployment`。在 `metadata` 键中，我们定义 `labels`，使其 `namespace` 为 `vote`，`app` 名称和 `name` 为 `vote`。然而，当我们检查 `redis` 文件时，例如，`app` 名称和 `name` 是 `redis`，而不是 `vote`。`redis` 部署文件的链接是 [`https://github.com/dockersamples/example-voting-app/blob/master/k8s-specifications/redis-deployment.yaml`](https://github.com/dockersamples/example-voting-app/blob/master/k8s-specifications/redis-deployment.yaml)。对于 `spec`，`replicas` 仅为 1，`selector` 包含 `matchLabels` `➤` `labels` `➤` `app` 为 `vote`。子部分 `spec` 标识了用于创建 `container` 的 `image`、container 的 `name` 和 `port`。

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，对给定的英文文本进行专业翻译。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
labels:
app: vote
name: vote
namespace: vote
spec:
replicas: 1
selector:
matchLabels:
app: vote
template:
metadata:
labels:
app: vote
spec:
containers:
- image: dockersamples/examplevotingapp_vote:before
name: vote
ports:
- containerPort: 80
name: vote
```

Kubernetes 服务使用标签作为身份标记来识别 Pod，并且可以基于这些标签进行查询，以实现服务发现和负载均衡。在第 4 章中，我们详细讨论了 Kubernetes 服务。

```yaml
apiVersion: v1
kind: Service
metadata:
labels:
app: vote
name: vote
namespace: vote
spec:
type: NodePort
ports:
- name: "vote-service"
port: 5000
targetPort: 80
nodePort: 31000
selector:
app: vote
```

现在，在了解了所有这些组件如何协同工作之后，让我们运行代码，实际查看项目效果，在浏览器中进行投票，并查看投票结果。为此，我们需要 `git clone` 代码，安装 `docker-compose`，并使用 `docker-compose up` 命令来运行应用程序，如清单 10-5 所示。之后，我们将在浏览器中检查输出结果。

```
git clone https://github.com/dockersamples/example-voting-app
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose up
```

当我们运行 `docker-compose up` 时，Docker 会为我们构建镜像并运行容器。这一步是在部署到生产环境之前，在开发环境中进行测试，以检查是否可能出现任何故障、任何代码是否生成错误，以及是否缺少库。输出将如图 10-4 所示开始；对于这一步，我们不需要 Swarm，可以使用 Docker CE 来完成。

![图 10-4](img/519734_1_En_10_Fig4_HTML.jpg)

运行 `docker-compose up`

当所有服务都启动并运行后，如图 10-5 所示，我们会看到几个服务的副本，如 `db_1`、`result_1`、`vote_1` 和 `worker_1`。过了一会儿，还会显示 `redis_1`，这些服务将等待来自浏览器的任何请求以开始执行。

![图 10-5](img/519734_1_En_10_Fig5_HTML.png)

每个服务一个副本

要访问该项目，请打开浏览器，如图 10-6 所示，在地址栏中输入 `http://<机器 IP>/5000`。如果机器是 Linux 系统，`http://localhost:5000` 这个地址也同样有效。

![图 10-6](img/519734_1_En_10_Fig6_HTML.jpg)

端口 5000 上的投票 Web 前端

要查看结果，请打开一个新标签页，输入地址 `http://<机器 IP>:5001`，如图 10-7 所示。

![图 10-7](img/519734_1_En_10_Fig7_HTML.jpg)

端口 5001 上的结果 Web 前端

要关闭整个项目，请运行 `docker-compose down`。守护进程将为我们删除网络并移除主机上的所有对象。正如我们在本项目中所见，我们通常会编写多个 YAML 文件，以适应开发、测试以及生产环境中的 Swarm/Kubernetes 编排。

## 本章小结

本章讨论了如何在应用程序的容器之间进行编排。市场上有多种编排器。然而，DCA 考试只关注 Swarm 和 Kubernetes。因此，本章讨论了从编码到生产的整个过程，以及如何编写 `docker-compose` YAML 文件和 Kubernetes 清单 YAML 文件。