# 10. 一个完整的 Kubernetes 云示例

现在我们了解了 Kubernetes 工作的基本知识，并已经使用过一个简单的测试应用，我们将看看一个完整的应用程序是如何组合起来的。该应用程序将是一个简单的留言板。

这个应用将有四个主要组件：

*   一个数据库（PostgreSQL）
*   留言板 API 的后端服务器
*   一个缓存服务器（Memcache）
*   一个 HTML/JavaScript 前端

为了将注意力集中在集群结构上，这些组件都将很简单。我们将使用 Ruby Sinatra 作为服务器，使用基本的 HTML/JavaScript 作为前端，以便使实现尽可能直接。

留言板 API 将有两个端点：

*   **GET** **`/api/messages/list`** 返回发布到留言板的所有消息。
*   **POST** **`/api/messages/create`** 创建一条新消息。

`/api/messages/list` 端点将在 `Memcache` 服务器中缓存 15 秒，但最终的数据源在数据库中。前端将是一个简单的 HTML 文件，并引入一些 JavaScript。它会在加载时通过留言板 API 检索消息。当请求时，它还会在留言板上创建一条新消息，然后重新加载消息列表。

图 10-1 展示了 Kubernetes 应用程序的结构。传入的流量到达 Ingress，我们在集群中称之为 `main-ingress`。根据目标，流量被路由到两个目的地之一——留言板 API 服务（`mboard-api-service`）或我们的 HTML/JavaScript 前端服务（`frontend-service`）。请注意，该图显示服务由 Deployments 支持，但为了简化图表，我们省略了 Pod 本身。留言板 API 服务本身使用了另外两个服务——缓存（`memcache-service`）和数据库（`database-service`）。

我们的 Kubernetes 集群定义将允许我们完全通过反复在我们的不同文件上调用 `kubectl apply` 命令来启动整个应用程序。此外，由于 Kubernetes 自动管理依赖关系，我们部署 YAML 清单文件的顺序甚至无关紧要。^(²²)

---
**图 10-1** 应用程序的基本请求流



## 10.1 应用程序代码

在开始查看 Kubernetes 部署信息之前，我想先快速浏览一下代码本身。API 服务是一个用 Ruby Sinatra 编写的小型应用程序，之所以特意选择它，是因为我们能够以最少的代码连接数据库、连接缓存服务并实现两个 API 端点。本练习的目标是演示 Kubernetes 的工作原理，而非如何编写一个优秀的应用程序。

图 10-2 展示了主应用程序代码。它首先加载所需的库——`sinatra`（应用程序框架）、`pg`（PostgreSQL 的数据库客户端库）和 `dalli`（Memcache 的缓存客户端库）。然后定义了一个辅助函数 `with_db`，该函数用于连接数据库、执行一个函数（由后续提供），然后关闭数据库连接。通过每次打开和关闭连接，该应用程序对数据库重启具有更强的弹性。^(²³) 缓存库对重启已经具有足够的弹性，无需为此添加额外代码。

请注意，代码依赖于一些环境变量来进行配置。具体来说，`PG_CONN_STR` 保存 PostgreSQL 连接字符串，`CACHE_CONN_STR` 保存 Memcache 连接字符串。Kubernetes 试图使应用程序不需要了解关于 Kubernetes 的任何信息。相反，关于 Kubernetes 集群的配置信息是通过普通方式（例如环境变量或文件）传递给应用程序的。

当服务器启动时，它会创建底层表（如果该表尚不存在）。它还会建立与缓存服务的连接。然后定义了两个端点——一个 GET 和一个 POST。

GET 端点将数据库访问封装在缓存请求中。`fetch` 命令会检查缓存，如果键不存在，它将执行代码块并将结果值存储在缓存中。如果键存在，它将直接返回找到的值。该值在 15 秒后过期。该值会以 JSON 格式的数组形式返回，包含表的全部内容。

POST 端点接收两个 POST 参数——`title` 和 `message`——并将它们存储在数据库中。存储数据后，它会使缓存失效，以确保下一次请求获取到新鲜数据。最后，它返回一个简单的成功消息。

此应用程序依赖于另外两个文件——`Gemfile`（图 10-3），它描述了库依赖关系（在 Ruby 语言中称为 gems）；以及 `Dockerfile`（图 10-4），它描述了如何将应用程序构建到 Docker 镜像中。

如果你在本地安装了 Ruby，只需输入以下命令即可自行运行代码：

```
bundle install
bundle exec ruby server.rb
```

然而，我们更关心的是构建容器。因此，我们可以通过以下方式进行：

```
docker build -t DOCKERREPO:TAG -f Dockerfile .
```

这里，`DOCKERREPO` 是你的一个 Docker 仓库，`TAG` 是要使用的标签（可能是 `latest`）。然后，你需要将镜像推送到你的 Docker 仓库，以便 Kubernetes 能够找到它。Kubernetes 可以与任何容器注册表一起工作，但 Docker Hub 注册表（[`hub.docker.com`](http://hub.docker.com)）可能是最容易使用的，并且是本书中假设使用的。对于应用程序代码，你需要确保将其推送到*私有* Docker 仓库。有关如何向 Kubernetes 提供访问凭据的信息将在本章后面提供，同时还会提供一个替代的公共仓库，如果你想直接使用公共 Docker Hub 镜像开始操作的话。

现在我们已经了解了代码的样子，接下来的每个部分将描述如何创建部署此应用程序所需的 Kubernetes 对象。

### 图 10-2——主应用程序代码：`server.rb`

![程序代码展示了应用程序代码，包括 require sinatra, pg, dalli、用于数据库连接的函数、在需要时创建表、连接到 memcache，以及如果为真则返回成功。](img/535797_1_En_10_Fig2_HTML.png)

### 图 10-3——应用程序依赖关系：`Gemfile`

![Gemfile 的应用程序依赖关系程序代码，包括源 https://rubygems.org、gem sinatara 应用程序、gem pg 数据库、gem dalli memcache 以及 gem puma 网络服务器。](img/535797_1_En_10_Fig3_HTML.png)

### 图 10-4——Docker 构建设置：`Dockerfile`

![Dockerfile 的 Docker 构建设置程序代码，包括 FROM platform linux/amd64 ruby:3.1.2、COPY、RUN bundle install、CMD bundle exec ruby server.rb 以及 EXPOSE 4567。](img/535797_1_En_10_Fig4_HTML.png)



