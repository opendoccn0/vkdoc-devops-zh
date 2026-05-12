# 如何在 Docker 上管理本地镜像

本文将介绍以下内容：

1. 如何在 Docker 宿主机上本地管理和操作镜像。
2. 如何创建一个基本的 Docker 镜像。
3. 如何将修改后的镜像上传到 Docker 注册表（Docker Hub）。

## 列出 Docker 镜像

您可以列出 Docker 宿主机上所有可用的镜像。运行以下命令来列出宿主机上的所有镜像：

```
sudo docker images
```

![images/00081.jpeg](img/00081.jpeg)

默认情况下，Docker 宿主机不会包含任何镜像。上图中显示的所有镜像都是在创建示例容器时从 Docker Hub 下载的。

让我们查看有关容器的重要信息。

1. **REPOSITORY**：表示镜像是从哪个 Docker Hub 仓库下载的。一个仓库会包含一个镜像的不同版本。
2. **TAG**：镜像的不同版本通过标签（tag）来标识。在上面的示例中，我们有一个 Ubuntu 仓库，包含两个不同的标签：`latest` 和 `14.04`。
3. **IMAGE ID**：表示镜像的唯一 ID。
4. **CREATED**：提供镜像在 Docker Hub 仓库中被用户创建的日期信息。
5. **VIRTUAL SIZE**：表示镜像在 Docker 宿主机上的虚拟大小。如前所述，Docker 镜像基于写时复制（copy-on-write）机制工作，因此相同的镜像不会被重复复制，只会被更新的层引用。因此，一个仓库可能包含镜像的多个变体，例如 `Ubuntu 12.04`、`13.10`、`14.04` 等。

在使用容器时，将镜像变体指定为标签是一种良好实践，因为这样您会知道启动容器时使用的是哪个版本的镜像。

如果您想运行一个基于 Ubuntu 14.04 版本的容器，`Docker run` 命令看起来如下：

```
sudo docker run -t -i ubuntu:14.04 /bin/bash
```

相反，如果您只提及镜像名称而不指定标签，Docker 将下载 Docker Hub 上可用的最新版本镜像。

在使用镜像时，您需要牢记以下几点：

1. 始终使用镜像标签，以便确切知道您使用的是哪个版本的镜像。
2. 始终从 Docker Hub 下载并使用官方和受信任的镜像，因为 Docker Hub 是一个公共注册表，任何人都可以上传镜像，这些镜像可能不符合您组织的策略和需求。

## 下载镜像

创建容器时，如果镜像在 Docker 宿主机上不存在，Docker 会从 Docker Hub 下载它。这可能会耗费一些时间。为了避免这种情况，您可以先将镜像从 Docker Hub 下载到宿主机，然后再用它创建容器。

因此，如果您想启动基于 CentOS 的容器，可以首先下载 CentOS 镜像。执行以下命令从 Docker Hub 拉取 CentOS 镜像：

```
sudo docker pull centos
```

![images/00082.jpeg](img/00082.jpeg)

上图显示 Docker 正在下载 CentOS 镜像，该镜像包含多个层。

一旦镜像下载完成，您就可以在几秒钟内创建一个容器。现在，使用以下 `Docker run` 命令从下载的 CentOS 镜像启动一个交互式容器：

```
sudo docker run -t -i centos /bin/bash
```

![images/00083.jpeg](img/00083.jpeg)

## 搜索镜像

Docker Hub 上有许多用户出于各种目的创建的镜像。您可以使用关键字搜索镜像，例如 `rails`。Docker Hub 将返回所有名称或标签为 `rails` 的镜像。您可以同时从 Docker 客户端和 Docker Hub 网页界面进行搜索。

### 从 Docker Hub 界面搜索镜像

使用此链接访问 Docker 公共注册表界面：[`registry.hub.docker.com/`](https://registry.hub.docker.com/) 并搜索镜像。例如，如果您搜索 `MySQL`，它将列出所有名称和标签为 `MySQL` 的镜像。您可以从界面获取镜像名称，并与 Docker 客户端一起使用，以便从该镜像创建容器。

![images/00084.jpeg](img/00084.jpeg)

### 从 Docker 命令行搜索镜像

也可以从 Docker 命令行搜索 Docker Hub 上的镜像。假设您想搜索一个配置了 Sinatra 的镜像，您可以使用 `docker search` 命令。

搜索语法：`docker search [image name]`

执行以下命令搜索所有 `sinatra` 镜像：

```
sudo docker search sinatra
```

![images/00085.jpeg](img/00085.jpeg)

搜索命令返回了所有标签为 `Sinatra` 的镜像。所有镜像都有创建它的用户提供的描述。星号表示镜像的受欢迎程度。星号越多，表示该镜像越受用户信任。

Docker Hub 上的所有官方镜像都由 Stackbrew 项目维护。

对于我们在本书中创建的示例，我们使用了来自 `Ubuntu` 和 `training/webapp` 镜像的容器。`Ubuntu` 镜像是由 Docker Inc. 维护的基础镜像。这些镜像经过验证和测试。通常，基础镜像会有单一的名称，例如 `Ubuntu`、`centos`、`fedora` 等。

`training/webapp` 镜像是由 Docker Hub 上的一个用户创建的。用户创建的镜像会包含用户名。在 `training/webapp` 中，`training` 是用户名。

在我们的下一个示例中，我们将使用在搜索结果中排在首位的 `training/sinatra` 镜像。该镜像中配置了 Sinatra。让我们尝试将该镜像拉取到我们的 Docker 宿主机上。运行以下命令将 Sinatra 镜像拉取到我们的 Docker 宿主机：

```
sudo docker pull training/sinatra
```

![images/00086.jpeg](img/00086.jpeg)

现在我们的宿主机上有了 Sinatra 镜像。让我们使用 `Docker run` 命令从该镜像创建一个交互式 Sinatra 容器：

```
sudo docker run -t -i training/sinatra /bin/bash
```

![images/00087.jpeg](img/00087.jpeg)

我们已经学会了如何搜索镜像、将其拉取到 Docker 宿主机，并从该镜像启动容器。您可以从 Docker Hub 下载任何其他镜像，并尝试从中创建容器。

## 创建自己的镜像

到目前为止，我们一直使用其他用户创建的镜像。尽管这些镜像很有用，但它们可能并不包含我们为 Sinatra 应用所需的所有功能。在本节中，我们将学习如何修改和创建我们自己的镜像。

有两种方式可以获得自己的镜像：

1. 通过提交对从预配置镜像创建的容器所做的更改。
2. 使用 `Dockerfile`，根据 `Dockerfile` 中指定的指令从头创建镜像。

让我们看看这两种方法。

### 从预配置镜像创建

在本节中，我们将学习如何修改和更新一个容器，以创建一个新的镜像。要更新镜像，我们需要有一个在交互模式下运行的容器。

执行以下命令从 `training/sinatra` 镜像创建一个交互式容器：

```
sudo docker run -t -i training/sinatra /bin/bash
```

![images/00087.jpeg](img/00087.jpeg)

如您所见，它为容器创建了一个唯一 ID（`c054ad6ec080`）。要提交更改，我们需要容器的唯一 ID 或名称。记下为您容器创建的 ID。您也可以通过运行 `sudo docker ps -l` 命令获取容器详细信息。

我们需要对容器进行一些更改，以创建新的镜像。让我们使用以下 `gem` 命令在新的容器中安装一个 JSON gem：

```
gem install json
```

![images/00088.jpeg](img/00088.jpeg)

安装完成后，通过运行 `exit` 命令退出容器。

现在，我们拥有了一个安装了 JSON gem 的容器，这是下载的镜像中不具备的。

要提交对容器的更改，Docker 提供了一个名为 `docker commit` 的命令。

语法：`sudo docker commit -m="<your commit message here>" -a="<maintainer name here>" <container id> <docker hub username>/<image name>:<tag>`

执行以下命令将更改提交到我们的 Sinatra 容器：

**注意**：将 `-a` 标签内的参数替换为您的名字，将 `hcldevops` 替换为您的 Docker Hub 用户名，将 `c054ad6ec080` 替换为您的容器 ID。

```
sudo docker commit -m="Added JSON gem" -a="bibin wilson" \
  c054ad6ec080 hcldevops/sinatra:v2
```

![images/00089.jpeg](img/00089.jpeg)




*   `-m` 标志代表提交信息，就像我们在 git 等版本控制系统中所使用的那样。
*   `-a` 代表维护者。
*   `c054ad6ec080` 代表要被提交的容器 ID。
*   `hcldevops/Sinatra` 是用户名/镜像名。
*   `v2` 是镜像的标签。

我们可以使用 `docker images` 命令查看新创建的 `hcldevops/Sinatra` 镜像。执行以下命令查看你新创建的镜像。

```
sudo docker images
```

![](img/00090.jpeg)

Docker 在最上方展示了我们新创建的镜像及其所有信息。

现在，让我们尝试从新镜像启动一个容器。

语法：`sudo docker run -t -i username/imagename:tag /bin/bash`

执行以下命令，从 `hcldevops/sinatra` 镜像创建容器。

注意：将 `hcldevops` 替换为你自己的 Docker hub 用户名。

```
sudo docker run -t -i ouruser/sinatra:v2 /bin/bash
```

![](img/00091.jpeg)

我们已经成功地从新创建的镜像创建了一个容器。你可以按照上述步骤，通过修改交互模式下运行的容器来尝试创建一个新镜像。

### 从头构建镜像

在上一节中，我们学习了如何通过修改容器来创建镜像。如果我们要为开发团队创建一个定制的镜像，提交一个预配置的镜像会很繁琐且不推荐。在本节中，我们将学习如何使用 `Dockerfile` 为特定开发任务从头构建 Docker 镜像。

#### Dockerfile

`Dockerfile` 是一个普通的文本文件，其中包含配置镜像的指令。指令包括创建目录、将文件从主机复制到容器等任务。

让我们使用 `Dockerfile` 创建一个 sinatra 镜像。使用以下命令创建一个目录并在其中创建 `Dockerfile`。

```
mkdir sinatra
cd sinatra
touch Dockerfile
```

![](img/00092.jpeg)

`Dockerfile` 中的每一行都以一个指令开头，后跟一个语句。当根据 `Dockerfile` 构建镜像时，每条指令都会在镜像上创建一个层。

语法：`INSTRUCTION statement`

让我们看一下用于 sinatra 的 `Dockerfile`。将以下代码片段复制到我们创建的 Docker 文件中。

```
FROM ubuntu:14.04
MAINTAINER bibin wilson <bibin.w@hcl.com>
RUN apt-get update && apt-get install -y ruby ruby-dev
RUN gem install sinatra
```

我们来分解一下这个 `Dockerfile`，看看它的作用。

*   `FROM`：它告诉 Docker 守护进程新镜像应该基于哪个基础镜像构建。在我们的示例中，是 `Ubuntu: 14.04`。
*   `MAINTAINER`：这表示维护此镜像的用户。
*   `RUN`：该指令处理所有应用程序的安装以及需要在镜像上执行的其他脚本。在我们的例子中，我们使用命令来安装 Ruby 开发环境和 Sinatra 应用程序。

让我们尝试使用我们创建的 Docker 文件来构建镜像。可以使用 `Docker build` 命令从 Docker 文件构建镜像。其语法如下所示。

```
sudo Docker build –t="username/imagename:tag" .
```

*   `-t` 标志用于标识属于该用户的镜像。
*   `.` 标志表示 Docker 文件存在于当前目录中。如果 Docker 文件不在当前目录中，你也可以指明其路径。

执行以下命令，从 Docker 文件构建 sinatra 镜像。

注意：将 `hcldevops` 替换为你的用户名。如果你已经有了一个同标签的镜像，也请使用不同的标签。

```
sudo docker build -t="hcldevops/sinatra:v2" .
```

![](img/00093.jpeg)

正如你在输出中所看到的，Docker 客户端将构建上下文发送给 Docker 守护进程，并且在每一步中，它都会在执行命令时创建一个中间容器，并在镜像之上创建一个层。

在最后一步，它创建了一个 ID 为 `b7065749275a` 的镜像，并删除了所有中间容器。现在我们有了一个 ID 为 `b7065749275a` 的镜像。

让我们从这个新镜像启动一个容器。

注意：一个 Docker 镜像最多可以有 147 层。

执行以下命令创建一个新的 Sinatra 容器。

```
sudo docker run -t -i hcldevops/sinatra:v2 /bin/bash
```




![](img/00094.jpeg)

**镜像标记：**

我们可以使用不同的名称来标记新镜像。这可以通过 `Docker tag` 命令完成。使用以下命令标记我们的新镜像。

注意：请将镜像 ID 和名称替换为您的容器 ID 和名称。

```
sudo docker tag b7065749275a hcldevops/sinatra:devel
```

现在我们已经标记了新镜像，让我们使用 `Docker images` 命令查看它。

执行以下命令查看名为 `hcldevops/Sinatra` 的镜像：

```
sudo docker images hcldevops/sinatra
```

![](img/00095.jpeg)

**上传镜像到 Docker Hub：**

我们已经从零开始构建了一个 Docker 镜像，并成功从它启动了一个容器。为了让团队中的所有开发人员都能访问配置好的镜像，您需要将其上传到 Docker Hub（公共或私有）。在此示例中，我们将上传到公共仓库。您可以使用 `Docker push` 命令将镜像推送到 Docker Hub。

语法：`docker push <username>/<imagename>`

使用您的用户名/镜像名执行以下命令，将镜像推送到 Docker Hub。

推送镜像前，您必须已从命令行登录到 Docker Hub。

```
sudo docker push bibinwilson/sinatra
```

![](img/00096.jpeg)

我们已经成功地将镜像推送到 Docker Hub，并且它现在是公开可访问的。现在，您或您的团队可以通过指定镜像名称在任何 Docker 主机上访问该镜像。例如：

```
sudo docker pull bibinwilson/sinatra
```

**从 Docker 主机删除镜像：**

我们已经学习了如何创建镜像并将其推送到 Docker Hub。如果您认为不需要 Docker 主机上的某个特定镜像，您可以像删除容器一样将其删除。您可以使用 `Docker rmi` 命令来删除镜像。让我们尝试使用以下命令从主机删除 `training/Sinatra` 镜像。

注意：在删除镜像之前，请确保所有基于该镜像的容器都已停止或删除。

```
sudo docker rmi training/sinatra
```

![](img/00097.jpeg)

如果您想从 Docker 主机删除所有镜像，可以在 Linux 系统上使用一行命令。执行以下命令以从主机删除所有镜像。

```
docker rmi $(docker images -q)
```

在本章中，我们学习了以下内容：

1.  如何从 Docker Hub 搜索 Docker 镜像。
2.  如何将 Docker 镜像拉取到 Docker 主机。
3.  如何从现有镜像和 Dockerfile 构建镜像。
4.  如何将 Docker 镜像推送到 Docker 主机。
5.  如何标记 Docker 镜像以及如何从 Docker 主机删除镜像。

**容器链接**

在前面的章节中，我们学习了如何使用主机到容器的端口映射来连接容器内的服务。在本章中，我们将学习关于链接容器在一起的更高级选项。

**容器端口映射：**

可以通过将主机端口映射到容器端口来访问容器内的应用程序。考虑以下 Docker 命令。

```
sudo docker run -d -P training/webapp python app.py
```

在上述命令中，使用 `-P` 标志会将一个随机的主机端口映射到容器的暴露端口 5000。每个容器都关联有自己的网络配置和 IP 地址。

让我们考虑另一个 Docker 命令。

```
sudo docker run -d -p 5000:5000 training/webapp python app.py
```

在上述命令中，主机端口 5000 被映射到容器端口 5000。这是使用 `-p` 标志进行的手动分配。

注意：对于随机端口分配，标志为 `-P`（大写字母）；对于手动端口分配，标志为 `-p`（小写字母）。

让我们考虑另一个示例：

```
sudo docker run -d -p 127.0.0.1:5000:5000 training/webapp python app.py
```

在上面的示例中，`-p` 标志将主机的端口 5000 映射到 localhost 接口。如果您没有明确指定任何接口，默认情况下，Docker 会将 `-p` 标志指定的端口分配给主机上的所有接口。

比方说，您希望将本地主机接口的动态端口绑定到容器端口，则 Docker 命令将采用以下形式。

```
sudo docker run -d -p 127.0.0.1::5000 training/webapp python app.py
```

**绑定 UDP 端口：**

您也可以将 UDP 端口绑定到您的容器。让我们看一个将 localhost 接口与 UDP 端口 5000 绑定的示例。

```
sudo docker run -d -p 127.0.0.1:5000:5000/udp training/webapp python app.py
```

上述命令会将 localhost 接口的 UDP 端口 5000 与容器端口 5000 绑定。

提示：要为容器配置多个端口，您可以在 Docker 命令中多次使用 `-p` 标志。

**链接容器在一起：**

端口映射并不是容器间通信的唯一方式。Docker 有一个有趣的链接功能，它允许容器被链接在一起，并在彼此之间传递信息。在链接时，某些源容器信息将被发送到目标容器。这样，目标容器可以从源容器访问所需的信息。

**命名容器：**

Docker 需要容器的名称才能将它们链接在一起。当启动一个容器时，会为其分配一个随机名称。Docker 提供了一个选项，可以在启动时命名容器。建议在启动时命名容器，因为它有两个用途：

1.  您可以记住容器的名称，并将其用于所有容器操作，例如启动、停止、检查等。
2.  名称被用作链接容器在一起的参考。例如，链接一个 Web 服务器和一个数据库容器。

可以使用 `--name` 标志为容器命名。让我们创建一个名为 "web" 的 Python 容器。

执行以下命令来创建一个名为 "web" 的 Python 容器。

```
sudo docker run -d -P --name web training/webapp python app.py
```

![](img/00098.jpeg)

上述命令启动了一个名为 "web" 的容器。运行以下命令来查看 web 容器。

```
sudo docker ps -l
```

![](img/00099.jpeg)

另一种获取容器名称的方法是使用 `Docker inspect` 命令。

执行以下命令，使用容器 ID 获取容器的名称。

```
sudo docker inspect -f "{{ .Name }}" ae6bcece4532
```

![](img/00100.jpeg)

所有容器名称都必须是唯一的。不能有两个容器具有相同的名称。如果您想创建一个同名的容器，您应该先删除正在运行的同名容器，然后创建一个新的。

让我们考虑一个场景：您希望在 Docker 主机上有一个 web 容器和一个数据库容器。通过 Docker 端口映射，您可以让 web 容器与数据库容器通信。但更有效的方法是使用 Docker 的链接功能。

对于从源端到目的端传递数据而言，链接更加安全。我们将看一个将 web 容器与数据库容器链接起来的示例。

要链接容器在一起，Docker 使用 `--link` 标志。执行以下命令创建一个命名的数据库容器。

```
sudo docker run -d --name db training/postgres
```

![](img/00101.jpeg)

现在我们有一个正在运行的名为 "db" 的数据库容器。该容器是从 Docker Hub 下载的 `training/postgres` 镜像创建的。现在让我们创建一个名为 "web" 的 web 容器。

执行以下命令，从 `training/webapp` 镜像创建 web 容器，并使用 `--link` 标志将其链接到 db 容器。

```
sudo docker run -d -P --name web --link db:db training/webapp python app.py
```

![](img/00102.jpeg)

链接标志的语法如下：

语法：`--link name:alias`

`name` 是要链接的容器的名称，`alias` 是链接名称的别名。

现在让我们使用 `docker ps` 命令查看已启动的 web 和 db 容器。

```
sudo docker ps
```

![](img/00103.jpeg)

从输出中可以看到，容器被命名为 "web" 和 "db"。对于 db 容器，您可以看到 "web/db" 参数，这意味着 web 容器已链接到 db 容器。现在，web 容器可以与 db 容器通信并从中访问信息。



