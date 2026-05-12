# 安装

在本节中，我们将学习如何在 Google Compute Engine 上启动一个 Kubernetes 集群。你需要有一个 Google Compute Engine 帐户来尝试以下步骤。

## 配置工作站

你可以在笔记本电脑上配置工作站。工作站应具备以下条件：

1. 已配置 Google Cloud SDK，用于启动实例。
2. 对 Compute Engine 所有资源 API 的访问权限。
3. 已安装 Go 版本大于 1.2。
4. Kubernetes 启动脚本。

## 在工作站上配置 Google Cloud SDK

使用 SSH 客户端（如 Putty）以及首次启动实例时生成的密钥连接到实例，然后按照以下步骤操作。

1. 使用以下命令在工作站实例上安装 Google Cloud SDK。

```
curl https://sdk.cloud.google.com | bash
```

![](img/00275.jpeg)

2. 使用以下命令向 Google Cloud 服务进行身份验证。

```
gcloud auth login
```

![](img/00276.jpeg)

3. 通过使用 CLI 列出实例来检查 SDK 身份验证。

```
gcutil listinstances
```

![](img/00277.jpeg)

4. 使用以下命令通过`gvm`安装最新的 Go。你需要 Go 1.3 版本才能与 Kubernetes CLI 配合使用。

```
sudo apt-get install curl git mercurial make binutils bison gcc build-essential
bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)
gvm install go1.3
```

![](img/00278.jpeg)

**注意**：在启动 Kubernetes 集群之前，请从你的工作站或 Web 界面在 Google Compute 中启动一个实例，并使用`gcutil ssh <servername>`命令生成一个私钥。因为启动脚本需要你工作站中的 SSH 密钥才能在 Compute Engine 中创建实例。

## 从工作站启动 Kubernetes 集群

Kubernetes 集群可以使用 Kubernetes 源代码中的启动脚本文件来启动。默认脚本使用工作站内的私钥启动一个 Kubernetes 主节点和四个小实例的 Minion。这些配置可以在启动配置文件中更改。

按照以下步骤启动 Kubernetes 集群。

1. 使用以下 URL 从 GitHub 克隆 Kubernetes 源代码文件。



`git clone https://github.com/GoogleCloudPlatform/kubernetes.git`

![](img/00279.jpeg)

2. 集群实例的配置位于 `/kubernetes/cluster/config-default.sh` 文件中。

![](img/00280.jpeg)

3. 执行以下命令以启动 Kubernetes 集群。

```
hack/dev-build-and-up.sh
```

上述命令将启动一个包含一个主节点（master）和四个工作节点（minions）的 Kubernetes 集群。`dev-build-and-up.sh` 脚本会配置 Kubernetes 集群，使其使用 Docker 和 Kubernetes 代理。

![](img/00281.jpeg)

在计算引擎控制台中，你可以看到已启动的实例。

![](img/00282.jpeg)

## 在 Kubernetes 集群上使用 Docker 部署多层应用

在本示例中，将使用预配置的 Docker 容器部署一个多层留言板应用（包括前端、Redis 从库和主库）。

用于部署此应用的 Pod 描述文件（JSON 文件）位于 Kubernetes 源码文件目录下的 `/kubernetes/examples/guestbook` 中。

注意：本示例中执行的所有命令均在 Kubernetes 根目录下执行。

在部署 Pod 之前，你需要通过执行以下命令来设置 Go 工作区。

```
hack/build-go.sh
```

![](img/00283.jpeg)

### Pod 配置文件

Pod 配置文件可以格式化为 JSON 模板。该配置文件支持以下字段。

```
{
  "id": string,
  "kind": "Pod",
  "apiVersion": "v1beta1",
  "desiredState": {
    "manifest": {
      manifest object
    }
  },
  "labels": { string: string }
}
```

其中，

- `id`：表示 Pod 的名称
- `kind`：始终为 `Pod`。
- `apiVersion`：在撰写本文时，该值为 `v1beta1`。
- `desiredState`：是一个包含子对象 manifest 的对象。
- `Manifest`：清单包含下表中提到的字段。

| 字段名 | 类型 | 描述 |
|------------|------|-------------|
| `Version` | string | 清单的版本。必须为 `v1beta1`。 |
| `containers[]` | List | 要启动的容器列表。 |
| `containers[].name` | string | 用户为容器定义的名称 |
| `containers[].image` | string | 用于运行容器的镜像 |
| `containers[].command[]` | list | 容器启动时运行的命令 |
| `containers[].volumeMounts[]` | List | 需公开的数据卷 |
| `containers[].ports[]` | List | 需公开的容器端口列表 |
| `containers[].env[]` | List | 设置容器的环境变量 |
| `containers[].env[].name` | string | 环境变量的名称 |
| `containers[].env[].value` | string | 环境变量的值 |
| `containers[].ports[].hostPort` | Int | 主机到容器的映射端口号 |

### 开始使用

Kubernetes 调度器将决定 Pod 部署在哪个主机上。

按照以下步骤在 Kubernetes 集群上部署容器。

1. 以下 JSON 文件将在 Kubernetes 集群上创建一个 Redis 主库 Pod。JSON 文件中使用的属性不言自明。它使用 Docker 公共仓库中的 `Dockerfile/redis` 预配置 Docker 镜像，在 Kubernetes 集群上部署 Redis 主库。

```
{
  "id": "redis-master-2",
  "desiredState": {
    "manifest": {
      "version": "v1beta1",
      "id": "redis-master-2",
      "containers": [{
        "name": "master",
        "image": "Dockerfile/redis",
        "ports": [{
          "containerPort": 6379,
          "hostPort": 6379
        }]
      }]
    }
  },
  "labels": {
    "name": "redis-master"
  }
}
```

2. 执行以下命令以在集群中部署主库 Pod。

```
cluster/kubecfg.sh -c examples/guestbook/redis-master.JSON create pods
```

![](img/00284.jpeg)

3. 你可以通过使用 `kubecfg` 命令行工具运行以下命令来列出 Pod 并查看 Pod 部署在哪个主机上。

```
cluster/kubecfg.sh list /pods
```

![](img/00285.jpeg)

如你所见，主库 Pod 已部署在工作节点-1（minion-1）上。

4. 一旦主库 Pod 启动，你需要为主库创建一个服务（称为负载均衡器），以便从库节点可以将流量路由到主库。

主库的服务描述如下 JSON 文件所示：

```
{
  "id": "redismaster",
  "port": 10000,
  "selector": {
    "name": "redis-master"
  }
}
```

5. 执行以下命令为主库创建一个服务。

```
cluster/kubecfg.sh -c examples/guestbook/redis-master-service.JSON create services
```

![](img/00286.jpeg)

6. 使用以下 Pod 描述创建 2 个 Redis 从库。

```
{
  "id": "redisSlaveController",
  "desiredState": {
    "replicas": 2,
    "replicaSelector": {"name": "redis-slave"},
    "podTemplate": {
      "desiredState": {
        "manifest": {
          "version": "v1beta1",
          "id": "redisSlaveController",
          "containers": [{
            "image": "brendanburns/redis-slave",
            "ports": [{"containerPort": 6379, "hostPort": 6380}]
          }]
        }
      },
      "labels": {"name": "redis-slave"}
    }
  },
  "labels": {"name": "redis-slave"}
}
```

7. 执行以下命令在集群上部署 2 个从库 Pod。

```
cluster/kubecfg.sh -c examples/guestbook/redis-slave-controller.JSON create replicationControllers
```

上述命令使用 `brendanburns/redis-slave` Docker 镜像来部署从库 Pod。

![](img/00287.jpeg)

8. Redis 从库需要一个服务（称为负载均衡器），以便其能与前端 Pod 通信。这可以通过以下服务描述来创建。

```
{
  "id": "redisslave",
  "port": 10001,
  "labels": {
    "name": "redis-slave"
  },
  "selector": {
    "name": "redis-slave"
  }
}
```

9. 执行以下命令创建从库服务。

```
cluster/kubecfg.sh -c examples/guestbook/redis-slave-service.JSON create services
```

![](img/00288.jpeg)

10. 前端 Redis 描述文件创建了 3 个前端副本。Redis 前端的 Pod 描述如下所示。

```
{
  "id": "frontendController",
  "desiredState": {
    "replicas": 3,
    "replicaSelector": {"name": "frontend"},
    "podTemplate": {
      "desiredState": {
        "manifest": {
          "version": "v1beta1",
          "id": "frontendController",
          "containers": [{
            "image": "brendanburns/php-redis",
            "ports": [{"containerPort": 80, "hostPort": 8000}]
          }]
        }
      },
      "labels": {"name": "frontend"}
    }
  },
  "labels": {"name": "frontend"}
}
```

11. 前端 Pod 使用 `brendanburns/php-redis` Docker 镜像来部署 Redis 前端副本。使用前端 Pod 描述文件执行以下命令来部署前端 Pod。

```
cluster/kubecfg.sh -c examples/guestbook/frontend-controller.JSON create replicationControllers
```

![](img/00289.jpeg)

12. 如果你列出 Kubernetes 集群中的 Pod，你可以看到前端 Pod 部署在哪些工作节点上。

```
cluster/kubecfg.sh list /pods
```

![](img/00290.jpeg)

上图显示前端 Pod 已部署在工作节点 1、3 和 4 上。

你可以通过获取部署了前端的任意工作节点的公共 IP 地址之一，在浏览器中查看已部署的留言板应用。你将能够从所有三个部署了前端的工作节点访问该前端。

下图显示了最终部署的 Redis 三层应用。

![](img/00291.jpeg)

## 删除集群

通过删除集群，你将删除与集群关联的所有计算引擎配置。所有网络、实例和路由都将从项目中删除。

可以使用以下命令关闭集群。

```
cluster/kube-down.sh
```

![](img/00292.jpeg)

## 使用 CoreOS 和 fleet 进行 Docker 编排

CoreOS 官网将 CoreOS 定义为“用于大规模服务器部署的 Linux。CoreOS 在最小的现代操作系统之上实现了仓库级规模的计算”。

CoreOS 是一个基于 Linux 发行版的系统，旨在以容器形式运行服务，并旨在运行高可用性集群。CoreOS 的整体设计目标是集群化和容器化。

CoreOS 具有以下特性：



