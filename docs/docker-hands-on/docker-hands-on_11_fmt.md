# Docker 注册表的工作原理

Docker 注册表用于存储 Docker 镜像。可以从 Docker 注册表推送和拉取镜像以启动容器。有两种类型的 Docker 注册表。

1. **公共注册表**（Docker Hub）：它包含官方 Docker 镜像和用户创建的镜像。

2. **私有注册表**：由用户创建的注册表，用于在你的数据中心中存储私有 Docker 镜像。你也可以在 Docker Hub 中创建私有注册表。

注册表中的所有镜像都可以通过 Docker 客户端进行搜索。这些镜像可以拉取到 Docker 主机上，以创建容器和新镜像。

![Fig 2-6: Docker Registry](img/00016.jpeg)

**图 2-6：Docker 注册表**

## 要点注意

1. 任何注册到 Docker Hub 的用户都可以搜索和拉取公共镜像。镜像可以通过 Docker 客户端和 Docker Hub Web UI 进行搜索。

2. 私有镜像仅可由注册表所有者访问，并且不会出现在公共注册表的搜索结果中。

3. 你可以在 Docker Hub 中创建私有注册表。你可以免费创建一个私有注册表，要在 Docker Hub 上创建多个私有注册表则需要付费订阅。