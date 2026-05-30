# 数据库服务

我们集群的数据库系统将由一个 PostgreSQL 数据库来运行。同样地，Docker 有一个官方的 `postgres` 镜像可用。不过，这次我们需要进行一些配置。该镜像的文档说明，我们需要通过 `POSTGRES_PASSWORD` 环境变量来设置一个密码。此外，我们还需要更改数据存储的目录，原因稍后便会明了。这可以通过指定 `PGDATA` 环境变量来实现。

图 10-6 展示了数据库的 YAML 配置。有几个值得讨论的有趣特性：

- 数据存储在一个独立的卷上，该卷也将被单独管理，并在重启后依然存在。

- 部署的重新启动策略设置为 `Recreate`（默认是 `RollingUpdate`）。

- 我们从 Secret 中获取密码，该 Secret 将被单独管理（我们将在第 10.6 节中介绍 Secret）。

我们先来谈谈卷。对于 Memcache 服务，如果应用在不同 Pod 上重启或重新部署，我们并不真正关心整个服务是否被完全清除并重建，因为归根结底，缓存都是临时的。同样，对于我们实际的留言板 API 服务器，我们在各个 Pod 上也没有存储任何持久状态。然而，数据库的全部意义在于拥有一个持久且可靠的状态，即使数据库崩溃或重启，该状态也应继续存在。因此，我们需要一些可以附加到该 Pod 的外部存储。

Pod 模板中的 `volumes` 部分允许我们定义存储。我们将该卷命名为 `database-data-volume`，这仅仅是为了我们能在容器的 `volumeMounts` 部分引用它。这是一个 `persistentVolumeClaim`，这意味着实际的存储定义将在另一个 Kubernetes 对象中定义。这个对象将被称为 `database-volume-claim`。访问模式设置为 `ReadWriteOnce`，这意味着它可以被挂载并写入，但一次只能由一个 Pod 操作。²⁵

![图 10-7](img/535797_1_En_10_Fig7_HTML.png)

图 10-7：持久化存储定义：`storage.yaml`

![图 10-6](img/535797_1_En_10_Fig6_HTML.png)

图 10-6：PostgreSQL 数据库配置：`database.yaml`

这个代表持久卷声明（PVC）的文件（图 10-7）抽象地表示了卷，而这个声明要么与一个持久卷（代表预先配置好的存储）绑定，要么与一个存储类（告诉 Kubernetes *如何*分配新存储）绑定。在我们的案例中，我们既没有引用特定的持久卷，也没有引用存储类，这意味着 Kubernetes 将使用其默认的存储类来分配我们的卷。不同的云平台会有不同的默认存储类，但大多数云提供商都有一个符合最常见使用模式的默认存储类。你可以在附录 D 中找到更多关于存储的信息。

就个人而言，我喜欢将 PVC 定义放在一个独立的、特定于环境的文件夹中。在这种情况下，我将 `storage.yaml` 放在了 `environments/production` 文件夹中。这使我能够，例如，在本地和预演集群中请求更少的存储。我甚至可以使用不同的存储类。将集群特定的配置保存在一个独立的目录中，使得管理多个略有不同的集群变得更加容易。

> **扩展文件存储空间**

> 如果你需要更多存储空间，Linode 的默认存储类允许卷扩展，这意味着卷本身可以调整大小。有关如何调整卷大小的信息，请参见附录 D.2。

在创建了 PVC 之后，我们在卷列表中引用了它，并将其挂载到我们的容器中。然后我们将 `PGDATA` 环境变量指向了这个新卷。然而，我们实际上是将 `PGDATA` 变量指向了卷挂载点*下*的一个文件夹。这样做的原因是，PostgreSQL 首次初始化数据库需要一个完全空白的目录，而 Linux 卷通常在文件系统的挂载点包含一个或多个文件（例如 `lost+found` 目录），这会让 PostgreSQL 无法适应。因此，通过指定挂载点下的一个目录，PostgreSQL 可以创建该文件夹并使其以空状态启动。²⁶

由于我们使用了持久化存储，这意味着我们不能像平常那样复制实例甚至重启它。因此，我们必须将 `replicas` 设置为 `1`，并将 `strategy` 设置为 `Recreate`。通常，一个部署在执行更新时，会尝试在关闭旧 Pod 之前启动新 Pod。但是，如果 Kubernetes 尝试这样做，那么当新 Pod 启动时，卷可能正在被使用，因此新 Pod 永远无法成功部署。因此，我们要求部署在需要执行更新时，先关闭旧的 Pod。

> **StatefulSets**

> 如果出于某种原因我们想要复制实例（使用复制的数据库从服务器），我们需要使用 StatefulSet 而不是 Deployment。StatefulSet 允许对启动过程进行排序，以便允许主服务器在从服务器之前启动。它们还允许使用 PVC *模板*，以便可以为每个部署的 Pod 创建存储声明。在 StatefulSet 中，每个 Pod 作为集合的一部分都会获得一个可预测的名称，以便 Pod 之间可以相互找到。如果 StatefulSet 命名为 `myset`，那么第一个 Pod 将被命名为 `myset-0`，第二个为 `myset-1`，以此类推。此外，每个 Pod 将获得一个键为 `statefulset.kubernetes.io/pod-name`、值为 Pod 名称的标签。这允许你从 Service 的选择器中定位到单个 Pod。

更多关于 StatefulSet 的信息，请参见附录 D.4。

## 10.4 前端服务

前端服务由 Apache HTTP 服务器管理。其配置如图 10-8 所示。该配置的基本结构是，有一个 Deployment 使用标准的 `httpd` 镜像来提供静态文件。然而，在主 Pod 启动之前，它会先运行一个容器，该容器从 `git` 仓库中检出代码到正确的目录。只有当代码被复制完成后，才会运行主容器。

但是，由于 Pod 中的容器使用不同的容器镜像，它们之间如何进行通信呢？它们通过共享一个独立的挂载卷来实现通信。在这里，由于文件大小会很小（与数据库相比，网站通常相当小），我们无需配置存储，而仅使用主机上的一个空目录作为存储。在 `volumes` 键下，有一个名为 `website-data` 的卷。它没有引用 PVC，而是引用了一个没有附加选项的 `emptyDir`。这会使 Pod 从一个空目录创建一个卷，该卷可以在 Pod 内的容器之间共享。此目录被认为是临时性的，一旦 Pod 终止，它就会被删除。

Pod 的 `template` 包含一个 `initContainers` 部分。这里的唯一条目是一个容器（使用 `bitnami/git` 镜像），用于克隆包含网站代码的仓库。在这个例子中，仓库是一个公共仓库，因此不需要凭据。但是，如果你需要克隆一个安全仓库，`git` 使用 `GITHUB_TOKEN` 环境变量进行基于令牌的身份验证。使用 Secret 设置该变量将使你能够克隆私有仓库。要运行的命令由 `command` 和 `args` 键指定。

需要注意的一点是，初始化容器挂载卷的路径与主容器不同。在初始化容器上，卷挂载在 `/tmp/code`，而在主容器上，卷挂载在 `/usr/local/apache2/htdocs`。这样做仅仅是为了演示可以以这种方式操作。文件系统并不关心它们被挂载在哪里。即使它们被挂载到同一个 Pod 中多个同时运行的容器，这一点也成立。

![](img/535797_1_En_10_Fig8_HTML.png)

一段程序代码，代表程序前端数据库，其中包括 apiVersion apps、元数据、匹配标签、初始化容器、卷以及 80 端口。

图 10-8

前端服务配置：`frontend.yaml`

前端 Deployment 运行两个副本，然后由 Service 使用一个基本的 ClusterIP 服务在 80 端口上进行负载均衡。本书中不会展示前端的代码，但它相当简单。如果你想查看，可以在 [`https://github.com/johnnyb/k8s-example-frontend`](https://github.com/johnnyb/k8s-example-frontend) 找到它。

## 10.5 留言板 API 服务器

留言板 API 的代码已在第 10.1 节中给出。此处假设它已被打包并推送到私有 Docker Hub 仓库 `johnnyb61820/k8s-example-api-private`。但这取决于设置对 Docker Hub 的认证访问。虽然我会告诉你*如何*做到这一点，但我不会让你访问我的账户！因此，如果你想自己运行这个示例，可以做以下两件事之一——(a) 将其推送到你自己的私有仓库并进行相应设置，或者 (b) 你可以将仓库更改为指向 `johnnyb61820/k8s-example-api`，这是一个公共的 Docker Hub 仓库。

图 10-9 和 10-10 展示了此 Service 的代码。其中有几个有趣的组成部分。首先要注意的是，我们使用了一个 Secret 来从私有 Docker Hub 仓库拉取镜像。这在 Pod 模板规范的 `imagePullSecrets` 部分中指定。我们将在第 10.6 节详细介绍 Secrets。

其次要注意的是，我们从外部配置（Secrets 或 ConfigMaps）中拉取环境变量（这两种配置都将在第 10.6 节中介绍）。这使我们能够在不同的集群和环境中使用不同的配置。例如，在本地开发中，我们可能只是在笔记本电脑上运行数据库，完全不使用集群。因此，我们的 ConfigMap 可能将主机名设置为 `localhost` 而不是服务名。从 ConfigMap 构建的环境变量是 `PG_HOST` 和 `CACHE_HOST`。`PG_PASS` 环境变量是从 Secret 构建的。

要从其他来源提取环境变量，使用 `valueFrom` 键而不是 `value` 键。通常，这指向一个 ConfigMap（使用 `configMapKeyRef`）或一个 Secret（使用 `secretKeyRef`），但它也可以指向关于 Pod 配置本身的信息（使用 `fieldRef`）或资源可用性（使用 `resourceFieldRef`），但这些情况较少见。当从 ConfigMap 或 Secret 提取值时，你需要指定配置的 `name`（记住，Kubernetes 中的一切都有名称）以及要从中提取值的 `key`。^(²⁷)

![](img/535797_1_En_10_Fig10_HTML.png)

一段用于留言板 API 服务的程序代码，其中包括 `apiVersion` 为 `v1`，`kind` 为 `Service`，`metadata` 中的 `name` 为 `mboard api service`，`spec` 中的 `selector` 的 `component` 为 `mboard api`，以及端口为 `4567`。

图 10-10

留言板 API 服务：`mboard-api.yaml`（第 2 部分）

![](img/535797_1_En_10_Fig9_HTML.png)

一段用于留言板 API 服务的程序代码，其中包括 `apiVersion` 为 `apps slash v1`，`kind` 为 `Deployment`，`metadata` 中的 `name` 为 `mboard api deployment`，`spec` 中的 `replicas` 为 `3`，`spec` 中的 `imagePullsecrets`，`container` 端口为 `4567`，以及 `cache host` 的值为 `11211`。

图 10-9

留言板 API 服务：`mboard-api.yaml`（第 1 部分）

接下来要注意的是，传递给容器的环境变量是*由*其他环境变量*构建*的。我们的容器需要一个完整的 PostgreSQL 连接字符串，而不仅仅是其中的片段。因此，在本示例中，我们从先前定义的环境变量中创建了 `PG_CONN_STR` 和 `CACHE_CONN_STR` 环境变量。将 `CACHE_CONN_STR` 的值设置为 `"$(CACHE_HOST):11211"` 会使 `CACHE_HOST` 的内容包含在此环境变量中。请务必将组合环境变量的定义*放在*其组成变量的*之后*，否则这些组成变量将为空。

最后要注意的是，我们将一个名为 `APP_ENV` 的环境变量设置为 `production`。这是一个 Sinatra 特定的配置，它使其绑定到主机上的所有 IP 地址，而不仅仅是 `localhost`，这样端口就可以被 Service 访问。

Service 本身很简单，尽管它监听的端口是 `4567`，这是 Sinatra 监听的默认端口。我们本可以将 Sinatra 设置为使用更标准的端口，但在我们的案例中，我们将在 Ingress（第 10.7 节）中将其映射到一个标准的 HTTP 端口。

![](img/535797_1_En_10_Fig11_HTML.png)

一段用于主 ConfigMap 的程序代码，其中包括 `apiVersion` 为 `v1`，`kind` 为 `ConfigMap`，`metadata` 中的 `name` 为 `mboard api config`，`data` 中的 `pg host` 为 `database service`，以及 `cache host` 为 `memcache service`。

图 10-11

主 ConfigMap：`mboard-api-config.yaml`

## 10.6 配置与机密

几乎每个应用程序都需要进行一定量的配置，其中部分配置涉及敏感信息，例如外部服务的密钥和密码。众所周知的数据配置存放在 `ConfigMap` 中，而敏感数据则存放在 `Secret` 中。整体而言，它们的管理方式差别不大。然而，对于多用户环境，Kubernetes 提供了选项，可以限制某些集群用户查看机密信息。因此，你可以授予监控工具查看集群状态的权限，而不授予其访问 `Secret` 的权限。此外，某些信息（如 `imagePullSecrets`）也必须将敏感数据保存在 `Secret` 中。

我们的应用程序的 `ConfigMap` 非常简单，如图 10-11 所示。如你所见，其格式非常直接。`ConfigMap` 被赋予一个名称，然后在该 `ConfigMap` 中，`data` 键下包含一个键/值对列表。或者，如果你需要在 `ConfigMap` 中存储二进制数据，可以使用 `binaryData` 键来指定。这些键仍然是常规键，但值是经过 base64 编码的二进制数据。

如前所述，`Secret` 的管理方式与 `ConfigMap` 几乎相同，但存在一些重要且微妙的区别：

![](img/535797_1_En_10_Fig12_HTML.png)

一个用于数据库密文的程序代码文件 `database-secret.yaml`，其中包含 `apiVersion` 为 `v1`，`kind` 为 `Secret`，`metadata` 中的名称为 `database-secret`，以及 `stringData` 中的密码为 `mypass`。

**图 10-12** 数据库密文：`database-secret.yaml`

- `Secret` 中的 `data` 键默认为 base64 编码的二进制数据。如果你想要常规的字符串数据，则需要使用 `stringData` 键。^((28))

- 某些密文有必须遵循的非常具体的格式，例如用于访问容器注册表的 `Secret`。Kubernetes 会确保这些 `Secret` 拥有正确的键，并在一定程度上确保这些键值具有正确的格式。

- Kubernetes 以更安全的方式处理 `Secret`。当存储在物理介质上时，它会对其进行加密，并对谁可以查看/编辑它们维持更多的控制。此外，`kubectl` 不会使用常规的 `get`/`describe` 命令显示 `Secret`（有关如何查看 `Secret` 的信息，请参见附录 C.10）。

我们定义了两个密文——一个用于数据库服务，另一个用于从我们的私有 Docker 仓库拉取镜像。数据库服务本来可以轻松地使用 `ConfigMap`。由于数据库在集群外无法访问，数据库密码不需要很高的安全性。尽管如此，将此类信息保存为 `Secret` 可能是一个好习惯。图 10-12 显示了作为密文的数据库密码。请注意，就像 `ConfigMap` 一样，你可以在一个 `Secret` 中存储多个值；我们这里只是没有这样做。

![](img/535797_1_En_10_Figd_HTML.jpg)一张照片显示一只手指指向右方。

### 将 ConfigMap 和 Secret 导出为文件

`ConfigMap` 或 `Secret` 中的数据不必像我们的示例这样简短，但使用这样的 `ConfigMap` 可以使管理更容易，因为它们可以轻松地通过环境变量传递给容器。然而，`Secret` 和 `ConfigMap` 的较大值可以通过卷传递给容器。

在为 Pod 定义卷时，你可以指定一个 `ConfigMap` 键，使该卷将这些键作为文件提供。默认情况下，所有键都将在卷上可用，但也可以使用 `items` 数组进行选择，其中每个所需的 `ConfigMap` 条目由 `key` 字段枚举，并且其应存储在卷上的路径由 `path` 字段指定。使用这种机制，你可以让 `ConfigMap` 存储较大的值，例如整个属性文件。

下面卷条目示例创建了一个卷，该卷将 `pg-host` 变量存储在一个名为 `mypghost.txt` 的文件中：

```
volumes:
- name: myConfigVolume
configMap:
- name: mboard-api-config
items:
- key: pg-host
path: mypghost.txt
```


如果我们完全省略`items`数组，它将使用键名作为文件名在卷中显示所有键。`Secret`可以以相同的方式挂载，只需在卷上使用键`secret`而不是`configMap`，并使用子键`secretName`而不是`name`。`items`数组的工作方式相同。

![](img/535797_1_En_10_Fig13_HTML.png)

一个用于 Docker Hub 密文的程序代码文件，其中包含`kind`为`Secret`，`metadata`定义了名称为`docker-token-secret`，`type`为`kubernetes.io/dockerconfigjson`，以及`stringData`描述 Docker Hub 认证信息。

**图 10-13** Docker Hub 认证密文：`docker-token-secret`

用于向我们的 Docker 注册表进行身份验证的密文存储方式略有不同。你可以在图 10-13 中看到这个密文。在这个`Secret`中，我们为其指定了一个`type`，Kubernetes 使用它来验证`Secret`。我们使用的类型是`kubernetes.io/dockerconfigjson`。请注意，YAML 清单文件中的值以管道符号（`|`）开头。这告诉 YAML 解析器这将是一个多行值。然后它使用缩进来确定值的长度，并为值本身去除该缩进。对于 Docker 登录密文，格式非常直接。键是`.dockerconfigjson`（不要忘记起始句点），值是一个 JSON 文件，描述了针对不同容器注册表的身份验证密钥。

所示的`Secret`用于 Docker Hub 注册表。对于 Docker Hub 注册表，该键只是`USER:PASS`的 Base64 编码，其中`USER`和`PASS`分别是你的 Docker Hub 用户名和密码。^((29)) 其他容器注册表可能有不同的创建身份验证令牌的方式，但`Secret`的格式是相同的。

要自行创建令牌，请在 Linux 或 Mac（或 Linux 容器）上使用以下命令，将`USER`和`PASS`替换为你自己的用户名和密码。请注意，`-n`标志可防止在要编码的数据中包含换行符。

```
echo -n USER:PASS | base64
```

根据密文的用途，我可以将密文放在集群配置的专用顶级目录（`secrets/`）中，或者，如果是环境特定的密文，则将它们放在各自的环境目录中。

## 10.7 创建 Ingress

现在，整个集群已完全启动并运行，但唯一的问题是无法从外部访问它。虽然你可以使用带有`LoadBalancer`的 Service 来允许访问你的服务，但问题在于每个 Service 都会有自己的`LoadBalancer`，从而拥有独立的 IP 地址，这也意味着你需要为每个 Service 配置一个主机名和一个 TLS/SSL 证书。

相反，我们想要做的是创建一个通往外部世界的统一网关，只需简单地将哪些服务映射到哪些 URL 路径即可。这个网关将是我们唯一需要操心 IP 地址、主机名和 TLS/SSL 证书的地方。此外，即使我们将应用程序拆分成由不同团队开发和管理的多个部分，对外部世界而言，它看起来仍像一个单一的应用程序。最后，通过将所有内容放在同一个主机名下，你可以省去 Web 应用程序和 CORS（一种浏览器框架，用于授权 JavaScript 应用程序发起网络请求）带来的许多麻烦。

在 Kubernetes 中，这样的网关被称为 Ingress。不幸的是，由于 Ingress 非常依赖于具体的云环境，Kubernetes 要求你指定一个`ingressClassName`来告知它 Ingress 应如何管理。不过，有一个你可以安装的 Ingress Class，它使用`nginx`（一款开源 Web 服务器）来运行，名为`ingress-nginx`。虽然`ingress-nginx`并非官方意义上的 Kubernetes 标准组件，但它由同一团队开发，并且是构建 Ingress 的常见方式之一。

你可以通过以下三种方式安装它：

1.  直接从 Web URL 应用 YAML 配置。这是最简单的方法。

2.  将 Web URL 复制到你的本地 Kubernetes 配置中，然后从中应用（这样它就成为你版本控制下的集群配置的一部分）。

3.  使用 Kubernetes 包管理器（如 Helm）进行安装。

为简单起见，我们将选择第一种方案。你可以使用以下命令安装此 Ingress Class：^(³⁰)

```
kubectl apply -f https://bit.ly/ingress_nginx_1_2_0
```

这会在 Kubernetes 中创建大量对象，包括 Pod 和 Service，但它们运行在一个不同的*命名空间*中，因此正常情况下你看不到它们。如果你运行`kubectl get pods -A`，你将看到所有命名空间中的所有 Pod，并且`-A`标志也可用于查看其他 Kubernetes 资源。

Ingress 的配置如图 10-14 所示。`ingressClassName`告诉 Ingress 使用已安装的`nginx-ingress` Ingress Class 来运行。应用配置后（等待几分钟让 Kubernetes 完成设置），你应该能够通过执行以下操作找到 Ingress 的 IP 地址：

```
kubectl describe ingress main-ingress
```

然后，你可以通过在浏览器中访问`http://显示的.IP.地址/`来打开该服务。恭喜——你拥有一个正在运行的集群了！

Ingress 由一组`rules`（规则）组成，这些规则告诉 Ingress 不同的端点应该指向何处。`path`键指定传入的路径，`backend`键指定要映射到的 Service/端口。除了在规则中设置路径，你还可以使用`host`键指定一个主机名。这使得你可以使用同一个 Ingress 来服务多个不同的主机名。位于`spec`下的`defaultBackend`（在规则之外）用于服务所有未被任何规则匹配的请求。

![](img/535797_1_En_10_Fig14_HTML.png)

**图 10-14**

Ingress 定义：`ingress.yaml`

在这里，任何未被我们的规则匹配到的请求都会调用前端的 HTML/JavaScript Service。我们设定的一条规则是将所有以`/api/`开头的请求映射到`mboard-api-service` Service。

TLS/SSL 的配置也是在 Ingress 中完成的。由于这需要具体的主机名，我无法给出一个可用的示例，但我们将描述如何实现。可以在`spec`键下创建一个`tls`部分，它是一个 TLS 配置的数组。每个配置都有一个`hosts`键（包含适用主机名列表）和一个`secretName`键（包含 TLS/SSL 密钥和证书信息）。图 10-15 展示了这样一个 Secret 的样子。

![](img/535797_1_En_10_Fig15_HTML.png)

**图 10-15**

TLS 示例 Secret：`tls-secret.yaml`

相应的 TLS 部分看起来像这样：

```
tls:
- hosts:
- myhost.example.com
secretName: tls-example-secret
```

此外，`nginx-ingress` Ingress Class 对 TLS/SSL 还有一些额外要求：^(³¹)

- `rules`部分*也需要*指定一个匹配的`host`（这与`http`键处于*同一层级*）。

- Secret 中的`tls.crt`键可以包含多个证书，但它们需要遵循特定顺序：先是叶子证书，然后是中间证书，最后是根证书。

`nginx-ingress` Ingress Class 还可以管理从 Let's Encrypt 或类似签发机构自动重新请求证书，但设置这一功能超出了本书的范围。

## 10.8 最终思考

这一章的篇幅很长，但我希望能够一次性带你完整地完成一个可运行的 Kubernetes 集群搭建过程，让你理解所有组件是如何协同工作的。现在，你应该已经对 Kubernetes 的工作原理以及规划 Kubernetes 集群时需要考虑的要点有了良好的感觉。对于你自己的集群，你可能需要在 Docker Hub 或其他能够存储私有容器镜像的仓库中创建一个账号。

在本章中，我对我们拉取的所有镜像都加入了版本标签。这是推荐做法，因为它能确保你始终清楚（并能控制）自己正在运行的版本。但请注意，在你阅读本书时，这些版本可能已经过时，甚至可能存在安全问题。如果你将此配置用于测试以外的任何目的，请务必更新版本号至最新版本。此外，我指定的版本号是主版本号（有时是次版本号），而非补丁号。这是为了确保在编写本书时这些版本仍然可用。对于生产集群，通常建议在指定版本号时尽可能精确。你也应该为你使用的任何公共镜像建立自己的镜像仓库，以确保它们在未来仍然可用，且标签保持稳定。^(³²)


请注意，除了可以在 Linode Kubernetes 集群上运行外，本章中的配置文件也可以在使用 Docker 安装的 Kubernetes 集群（需要先启用）上本地正常工作。不过，由此产生的 Ingress 只能获得一个 `localhost` IP 地址，而 Linode 集群则能提供一个从任何地方都能访问的 IP 地址。

另外需要注意的是，构建此类应用的结构方式不止一种，本章中的一些架构选择，在某种程度上也是为了展示 Kubernetes 的某些特性。例如，我们选择使用 `initContainer` 从 `git` 仓库中检出 HTML 文件，而不是将其包含在自定义 Docker 容器中。就我个人而言，我更喜欢将所有代码放入容器中，这样我就能确切知道正在部署什么，并且可以轻松回滚到不同版本。但我想通过这个例子展示 `initContainer` 是如何被使用以及它们是如何协同工作的。我的目标是用尽可能简单的呈现方式，让你对配置选项有最广泛的理解。

如果你在阅读本章的任何步骤时遇到问题，附录 F 提供了一些关于 Kubernetes 问题排查的技巧。

## 10.9 总结

在本章中，我们学到了以下内容：

- 应用程序通常由标准镜像和自定义镜像组合构建而成。

- 根据所涉及服务的需求，有多种不同的方式在集群上配置和部署 Pod。

- 即使一个服务只使用单个 Pod，它仍然需要一个 Deployment 来管理 Pod 的健康状态，以及一个 Service 来允许其他 Pod 连接它。

- 可以轻松配置外部存储空间，使得使用该存储空间的 Pod 在终止和重新创建后，数据得以持久保存。

- 用于配置 Pod 的环境变量可以由静态字符串、ConfigMap、Secret、Pod 信息或之前定义的环境变量构建而成。

- Kubernetes 使用 `imagePullSecrets` 来对私有容器镜像仓库进行身份验证。

- Ingress 协调应用程序的不同外部访问方面，并提供 TLS/SSL 终止的单一入口点。

- 总体而言，关于 Kubernetes 工作原理的大部分信息都在第 8 章中，但本章提供了具体的细节，说明了这些信息是如何被指定并协同工作，从而创建一个真正的 Kubernetes 应用程序。