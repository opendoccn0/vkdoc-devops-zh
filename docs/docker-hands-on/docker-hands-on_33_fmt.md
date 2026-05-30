# Docker 部署工具

在本章中，我们将学习 Docker 部署工具，例如 fig、shipyard 和 panamax。

## Fig

Fig 是一个使用 Docker 运行开发环境的工具，特别适用于包含多个具有连接的容器项目，也可以用于生产环境。使用 fig，你可以拥有快速、隔离的、可随处复制的 Docker 环境。

![](img/00183.jpeg)

*图 10-1：Fig、Docker 架构*

例如，如果你想要使用代码构建你的镜像，你只需要创建一个包含所有容器链接的 `fig.yml` 文件，并在 Docker 主机上运行它。Fig 将自动部署所有包含 `fig.yml` 文件中指定链接的容器。此外，所有由 fig 管理的应用都有自己的生命周期，例如构建、运行、停止和扩展。

让我们开始在 Docker 主机上安装 fig。

### 安装 fig

Fig 适用于 Docker 1.0 或更高版本。在本节中，我们将在 Ubuntu 14.04 64 位服务器上安装 fig。

注意：确保你的服务器上已安装并配置了 Docker 1.0 或更高版本。

按照以下步骤安装和配置 fig。

1. 我们将使用 `curl` 从 github 二进制文件安装 fig。执行以下命令从 github 源下载并安装 fig。

```
curl -L https://github.com/docker/fig/releases/download/0.5.2/linux > /usr/local/bin/fig
```

![](img/00184.jpeg)

上述命令将 fig 安装到了 `/usr/local/bin/fig` 目录。

2. 使用以下命令更改该安装文件夹的读写权限。

```
chmod +x /usr/local/bin/fig
```

![](img/00185.jpeg)

3. 为了确保 fig 已按预期安装，运行以下命令检查 fig 的版本。

```
fig --version
```

![](img/00186.jpeg)

### Fig.yml

所有需要使用容器部署的服务都在 `fig.yml` 文件中声明为 YAML 哈希。

每个服务应关联一个镜像或构建规范。每个服务内部的参数是可选的，它们类似于 `docker run` 命令。

### Fig.yml 参考

`fig.yml` 有多种选项。我们将查看与 `fig.yml` 文件相关的每个选项。

#### Image

对于 yml 文件中指定的每个服务，此选项是必需的。镜像可以是私有的或公共的。如果镜像在本地不存在，fig 将自动从公共仓库拉取镜像。镜像可以使用以下格式定义。

```
image: centos
image: bibinwilson/squid
image: a5fj7d8
```

#### build

此选项在从 Dockerfile 构建镜像时使用。你需要在选项中提供 Dockerfile 的路径，如下所示。

```
build: /path/to/build/dir
```

#### Command

此选项用于在镜像上运行命令。其语法如下。

```
command: <要运行的命令>
```

#### links

此选项用于将容器链接到另一个服务，例如，将 web 容器链接到数据库容器。此选项的语法如下。

```
links:
  - db
  - db:database
  - postgres
```

#### Ports

此选项公开容器上的端口。你可以指定哪个主机端口必须与容器端口关联，或者你可以将主机端口留空，将选择一个随机端口用于主机到容器的映射。此选项有以下形式。

```
ports:
  - "8080"
  - "80:8080"
  - "3458:21"
  - "127.0.0.1:80:8080"
```

#### Expose

在此选项中指定的端口是容器内部的，只能由链接的服务访问。公开的端口不与主机关联。其语法如下。

```
expose:
  - "3000"
  - "8000"
```

#### Volumes

此选项用于将主机文件夹作为卷挂载到容器上。此选项的语法如下。

```
volumes:
  - /var/www/myapp
  - myapp/:/var/www/myapp
```

#### volumes_from

此选项用于从其他服务中的容器挂载卷。其语法如下。

```
volumes_from:
  - service_name
  - container_name
```

#### Environment

此选项用于设置容器的环境变量。你可以使用数组或字典来指定它。其语法如下。

```
environment:
  FB_USER: username
  PASSWORD_SECRET: S3CR3T
```

```
environment:
  - FB_USER=username
  - PASSWORD_SECRET=S3CR3T
```

## 使用 Fig 部署 Rails 应用

在本节中，我们将研究使用 Fig 进行 Rails 应用部署。

对于 Rails 应用设置，你需要一个配置了 Rails 环境的 Docker 镜像来创建我们的 web 容器。为此，你需要一个带有镜像配置的 Dockerfile。那么，让我们创建一个 Dockerfile 来为我们的 Rails 应用构建镜像。

1. 创建一个目录，例如 `railsapp`。

```
mkdir railsapp
```

2. `cd` 进入该目录并创建一个 Dockerfile。

```
touch Dockerfile
```

![](img/00187.jpeg)

3. 打开 Dockerfile 并复制以下内容。

```
FROM ruby
RUN apt-get update -qq && apt-get install -y build-essential libpq-dev
RUN mkdir /myapp
WORKDIR /myapp
ADD Gemfile /myapp/Gemfile
RUN bundle install
ADD . /myapp
```

上述 Dockerfile 在来自 Docker Hub 的 ruby 镜像上安装了 rails 的开发环境。我们不需要安装 ruby，因为 ruby 镜像自带了用于 Rails 应用的 ruby 环境。此外，我们创建了一个 `myapp` 文件夹来放置我们的 Rails 代码。

4. 我们需要一个 gemfile 用于初始配置，稍后它将被应用程序覆盖。在 `railsapp` 目录中创建一个 gemfile，并将以下内容复制到其中。

```
source 'https://rubygems.org'
gem 'rails', '4.0.2'
```

5. 让我们为 Rails 应用创建一个 `fig.yml` 文件。

```
touch fig.yml
```

6. 打开文件并复制以下用于 Rails 应用的 fig 配置。

```
db:
  image: postgres
  ports:
    - "5432"

web:
  build: .
  command: bundle exec rackup -p 3000
  volumes:
    - .:/myapp
  ports:
    - "3000:3000"
  links:
    - db
```

如果你查看上面的文件，我们有两个服务：一个 web 服务和一个 db 服务。这些服务是用 YAML 哈希声明的。

**Db 服务：**

```
db:
  image: postgres
  ports:
    - "5432"
```

Db 服务使用 postgres 公共 Docker 镜像并公开端口 5432。

**Web 服务：**

```
web:
  build: .
  command: bundle exec rackup -p 3000
  volumes:
    - .:/myapp
  ports:
    - "3000:3000"
  links:
    - db
```

Web 服务从我们在步骤 1 中创建的 Dockerfile 构建 web Docker 镜像（`build: .` 在当前目录中查找 Dockerfile）。此外，它在容器中创建了一个 `myapp` 文件夹，该文件夹将挂载到我们将放置 Rails 代码的当前目录。

7. 现在我们必须拉取 postgres 和 ruby 镜像来使用 fig 配置我们的应用。执行以下命令来拉取 fig 文件中指定的镜像，并在 web 容器上创建一个新的 Rails 应用程序。

```
fig run web rails new . --force --database=postgresql --skip-bundle
```

注意：我们将在本节后面部分介绍所有 fig 命令。

![](img/00188.jpeg)

8. 上述命令成功执行后，你可以看到在 `railsapp` 文件夹中创建的新 Rails 应用。这将被挂载到 web 容器的 `myapp` 文件夹。

![](img/00189.jpeg)

9. 现在我们必须取消注释 `gemfile` 中的 `rubytracer` gem 以获取 JavaScript 运行时，并使用以下 `fig` 命令重建镜像。

```
fig build
```

![](img/00190.jpeg)

10. 新的 Rails 应用需要连接到 postgres 数据库，因此编辑 `database.yml` 文件，将主机更改为 db 容器 `db_1`。将所有条目替换为以下配置。

```
development: &default
  adapter: postgresql
  encoding: unicode
  database: postgres
  pool: 5
  username: postgres
  password:
  host: db_1

test:
  <<: *default
  database: myapp_test
```

11. 现在一切都已就绪，我们可以使用以下 `fig` 命令启动 Rails 应用。

```
fig up
```

![](img/00191.jpeg)

12. 打开一个新终端并使用以下命令创建数据库。

```
fig run web rake db:create
```

13. 现在你已拥有一个正在运行的 Rails 应用。你可以通过主机 IP 在端口 3000 上访问该应用。

![](img/00192.jpeg)

我们使用 Rails 和 PostgreSQL 构建了一个双容器的 Rails 应用。

现在我们将看到如何使用 HAproxy、Serf、Apache 和 MySQL 设置一个四容器的复杂自动负载均衡应用。

### 什么是 Serf？

Serf 是一个集群成员资格工具，它是去中心化的、高可用的和容错的。Serf 基于 gossip 协议工作。例如，`serf` 可用于在负载均衡器下扩展 Web 服务器，以维护负载均衡器下的 Web 服务器列表。Serf 通过维护一个集群成员列表来实现这一点，每当成员资格发生变化时，它会运行处理程序脚本来在负载均衡器中注册或注销 Web 服务器。

我们将在此自动负载均衡的 `fig` 应用中使用 `serf`，在 HAproxy 下注册和注销 Web 服务器容器。

## 使用 Fig 部署四容器自动负载均衡应用

在本节中，我们将使用 `fig` 部署一个四容器应用。我们的应用将运行带有 MySQL 数据库的 WordPress，并使用 HAproxy 作为负载均衡器。

注意：我们将使用来自 Docker 注册表的预配置镜像，这些镜像包含预构建的 serf 配置。你也可以构建自己的带有 serf 配置的镜像。

创建一个 `fig.yml` 文件，并复制以下内容以启动我们的自动负载均衡应用。

```
serf:
  image: ctlc/serf
  ports:

lb:
  image: ctlc/haproxy-serf
  ports:
    - 80:80
  links:
    - serf
  environment:
    HAPROXY_PASSWORD: qa1N76pWAri9

web:
  image: ctlc/wordpress-serf
  ports:
  environment:
    DB_PASSWORD: qa1N76pWAri9
  links:
    - serf
    - db
  volumes:
    - /root/wordpress:/app

db:
  image: ctlc/mysql
  ports:
  volumes:
    - /mysql:/var/lib/mysql
  environment:
    MYSQL_DATABASE: wordpress
    MYSQL_ROOT_PASSWORD: qa1N76pWAri9
```

上面的 yml 文件包含了 serf、HAproxy (`lb`)、WordPress (`web`)、MySQL (`db`) 的服务描述。

为了使 WordPress 可安装，你需要在 `fig` 主机上拥有 WordPress 设置文件。然后我们将该 WordPress 文件夹挂载到 web 容器的 `/app` 文件夹。在 yml 文件中，我们已按如下方式指定。

```
volumes:
  - /root/wordpress:/app
```

我们将 WordPress 文件放在 root 文件夹中。它可以在包含 `fig` 的 Docker 主机内的任何位置。按照以下步骤设置应用程序。

1. 一旦你准备好 `fig.yml` 文件，就可以使用以下命令启动容器。

```
fig up -d
```

注意：确保从你拥有 `fig.yml` 文件的目录运行上述命令。

![](img/00193.jpeg)

2. 启动容器后，你可以使用你的 Docker 主机的 IP 在浏览器中查看 WordPress 配置。

![](img/00194.jpeg)

3. 使用 `fig.yml` 文件中的凭据继续正常的 WordPress 安装。在主机条目中使用 `db_1`。安装完成后，你将拥有一个正在运行的 WordPress 应用。

![](img/00195.jpeg)

4. 现在你可以向上和向下扩展 web 容器，新启动的容器将使用 `serf` 自动注册到 HAproxy。要向上扩展 web 容器，请运行以下 `fig` 命令。

```
fig scale web=3
```

![](img/00196.jpeg)

5. 你可以使用 `fig kill` 命令停止自动负载均衡应用的所有正在运行的容器。

```
fig kill
```

![](img/00197.jpeg)

6. 停止后，你可以使用 `fig rm` 命令移除所有容器。

```
fig rm
```

![](img/00198.jpeg)

## Shipyard

Shipyard 是一个简单的 Docker UI，构建在 Docker 集群管理器 citadel 之上。使用 `shipyard`，你可以从 Web 界面部署 Docker 容器。此外，`shipyard` 可以与 Jenkins 一起用于在构建过程中管理容器。这很有用，因为失败的容器可能会占用你的磁盘空间。Shipyard 是一个非常轻量级的应用，没有任何依赖项。你可以将其托管在任何服务器上，作为用于本地和远程管理容器的 Docker 客户端 UI。

### 设置 shipyard

Shipyard 有两个组件：

1. RethinkDB 和

2. API

这两个组件都以容器形式从 Docker Hub 提供。

#### RethinkDB

1. 运行以下命令在你的 Docker 主机上设置 `rethinkDB` 容器。

```
docker run -it -P -d --name rethinkdb shipyard/rethinkdb
```

![](img/00199.jpeg)

2. Docker 主机上的 API 容器会链接到 `rethinkDB`。在此演示中，我们使用单主机设置，因此我们必须将 API 容器与 Docker 套接字绑定。

3. 在你的 Docker 主机上运行以下命令来创建 API 容器并将其与 Docker 套接字绑定。

```
docker run -it -p 8080:8080 -d \
  -v /var/run/Docker.sock:/Docker.sock \
  --name shipyard --link shipyard-rethinkdb:rethinkdb \
  shipyard/shipyard
```

![](img/00200.jpeg)

4. 现在你将能够在 Docker 主机的 8080 端口上访问 `shipyard` 仪表板。

![](img/00201.jpeg)

注意：默认情况下，`shipyard` 创建用户 `admin` 和密码 `shipyard` 用于登录应用程序。

5. 登录后，你将能够查看你的 Docker 主机上的所有容器。

![](img/00202.jpeg)

#### 部署容器

你可以使用容器下的部署选项从 `shipyard` 仪表板启动容器。

点击部署选项并填写新容器的参数。下面解释了容器部署中涉及的参数。

部署容器时，你在 `shipyard` 中有以下选项。

**Name：** 要从中部署容器的镜像名称。

**CPUs：** 容器所需的 CPU 资源。

**Memory：** 容器所需的内存。

**Type：** `shipyard` 中有三种类型的容器：`service`、`unique` 和 `host`。`Service` 容器使用容器主机上引擎使用的标签。`Unique` 容器仅当该主机上没有可用的容器实例时才会启动。`Host` 将在指定的主机上部署容器。

**Hostname：** 主机名设置容器的主机名。

**Domain：** 域选项设置容器的域名。

**Env：** 此参数用于设置容器的环境变量。

**Arg：** 此选项用于向容器传递参数。

**Label：** 命名标签用于容器调度。

**Port：** 端口确定必须在容器上公开的端口。

**Pull：** 当必须从容器中心拉取最新容器镜像时使用此选项。

**Count：** 这确定在单个部署过程中要启动的容器数量。

![](img/00203.jpeg)

输入如上图所示的必要参数，然后点击部署选项来部署容器。

### 使用 `shipyard` CLI 部署容器

可以使用 `shipyard` CLI 部署容器。为了使用 CLI，你必须启动一个 `shipyard` CLI 容器实例。

1. 使用以下命令启动一个 `shipyard` CLI 实例。

```
docker run -it shipyard/shipyard-cli
```

![](img/00204.jpeg)

2. 你可以使用以下命令查看可用的 `shipyard` 命令列表。

```
shipyard help
```

![](img/00205.jpeg)

#### 使用 CLI

1. 使用以下命令登录到 `shipyard`。

```
shipyard login
```

![](img/00206.jpeg)

2. 使用以下命令查看你的 Docker 主机中的容器。

```
shipyard containers
```

![](img/00207.jpeg)

3. 你可以使用以下命令检查容器。