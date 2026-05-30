# 容器中的数据管理

在本章中，我们将学习如何在容器中管理数据。

容器内部的数据是无状态的。一旦容器被移除，容器内的所有数据都会丢失。Docker 提供了一种称为“卷（volumes）”的高效机制来持久化容器使用的数据。使用容器卷，可以持久化容器的所有数据和日志。

对于应用开发，推荐使用 Docker 卷，因为应用程序中快速的代码更改会立即反映在正在运行的容器上。否则，每次应用代码有变化时，你都需要启动一个新容器。

下图说明了 Docker 卷在容器中的工作原理。

![](img/00107.jpeg)

**图 7-1:** 容器中的数据卷。

有两种方法可以在容器中管理数据：

1.  使用数据卷

2.  数据卷容器

## Docker 数据卷

数据卷是在容器内部创建的特殊目录，它绕过了统一的文件系统，用于持久化卷内的数据。Docker 数据卷具有以下特性：

1.  数据卷是可共享和可重用的。

2.  可以直接对数据卷进行更改。

3.  在镜像更新期间，数据卷中的更改不会反映到镜像上。

## 向容器添加数据卷

在本节中，我们将学习如何向容器添加数据卷。可以使用 `-v` 标志向容器添加数据卷。执行以下命令，向 Python Flask 应用程序添加一个数据卷。

```
sudo docker run -d -P --name web -v /webapp training/webapp python app.py
```

![](img/00108.jpeg)

上述命令在 `web` 容器内部创建了一个 `/webapp` 卷。

**提示：** 你也可以使用 Dockerfile 向容器添加卷。Dockerfile 中的 `VOLUME` 指令会使用指定的名称创建卷。

## 来自主机目录的数据卷

如图 7-1 所示，主机目录可以作为卷挂载到容器中。创建主机挂载数据卷时，使用相同的 `-v` 标志，但语法有所变化。它采用以下形式：

```
-v /source-directory:/opt/directory
```

执行以下命令，为 `web1` 容器创建一个主机挂载卷。

```
sudo docker run -d -P --name web1 -v /src/webapp:/opt/webapp training/webapp python app.py
```

![](img/00109.jpeg)

上述命令会将主机目录 `/src/webapp` 挂载到容器的 `/opt/webapp` 目录。挂载主机目录对于快速应用开发非常有用。所有应用程序代码都可以复制到主机目录中，你可以从正在运行的容器中查看应用程序的变化。如果主机中指定的目录不存在，Docker 会自动创建它。

## 创建只读数据卷

创建数据卷时，默认情况下，Docker 会以读/写模式创建它。你也可以通过在命令中指定 `ro` 参数来创建只读数据卷。执行以下命令，在 `web2` 容器中创建一个只读数据卷。

```
sudo docker run -d -P --name web2 -v /src/webapp:/opt/webapp:ro training/webapp python app.py
```

![](img/00110.jpeg)

创建只读卷的唯一区别是在 `/opt/webapp` 后面添加了额外的 `ro` 参数。

## 来自主机文件的数据卷

主机中的文件也可以挂载到容器中，而不仅仅是目录。使用相同的 `-v` 标志来将主机文件作为卷挂载到容器中。执行以下命令，从主机文件 `bash_history` 创建一个数据卷。

```
sudo docker run --rm -it -v ~/.bash_history:/.bash_history ubuntu /bin/bash
```

上述命令启动了一个带有 bash shell 的容器。在容器中运行以下命令，检查文件是否已挂载。

```
ls .bash_history
```

![](img/00111.jpeg)

`bash_history` 文件包含了主机的 bash 历史记录。一旦你退出容器，主机上的 `bash_history` 文件将包含容器的 bash 历史记录。

## 容器作为数据卷

非持久化容器可以用作数据卷。当你想在许多容器之间共享持久化数据时，这非常有用。这些容器被称为**数据卷容器**。让我们尝试创建一个数据卷容器。

执行以下命令来创建一个数据卷容器。

```
sudo docker run -d -v /dbdata --name dbdata training/postgres echo data-only container for postgres
```

上述命令创建了一个名为 `dbdata` 的数据卷容器，其中 `/dbdata` 作为卷。

![](img/00112.jpeg)

现在，让我们尝试将这个数据卷容器挂载到另一个容器上。`--volumes-from` 标志用于从数据卷容器挂载卷。

执行以下命令，创建一个从 `dbdata` 容器挂载卷的容器。

```
sudo docker run -d --volumes-from dbdata --name db1 training/postgres
```

![](img/00113.jpeg)

您可以从`db3`容器挂载`dbdata`到其他容器。让我们尝试通过挂载`db1`容器中的`dbdata`卷来创建一个`db2`容器。

```bash
sudo docker run -d --name db3 --volumes-from db1 training/postgres
```

![](img/00114.jpeg)

这样您就可以将数据卷链接到多个容器。容器数据卷的优势在于，如果您删除了任何挂载了卷并链接到其他容器的容器，该卷不会被删除。

这实现了将数据卷迁移到另一个容器。如果您想删除该卷，需要使用`docker rm –v`命令并指定卷名。

执行以下命令以删除`dbdata`数据卷。

```bash
sudo docker rm -v dbdata
```

![](img/00115.jpeg)

## 备份数据卷

卷可以被备份、恢复和迁移。对于所有这些操作，都使用`--volumes-from`标志。让我们尝试通过启动一个容器来备份`dbdata`卷。

执行以下命令以启动一个容器来备份`dbdata`卷。

```bash
sudo docker run --volumes-from dbdata -v $(pwd):/backup ubuntu tar cvf /backup/backup.tar /dbdata
```

![](img/00116.jpeg)

上述命令创建了一个挂载了`dbdata`卷的容器。同时，它也通过挂载主机目录创建了一个卷。最后，它在主机挂载的卷中创建了一个`dbdata`的`tar`归档。一旦容器执行完所有命令，它会停止运行，并在主机目录中留下备份数据。

您可以通过创建一个新容器，挂载主机目录并从`backup.tar`归档中提取文件来恢复数据。

![](img/00117.jpeg)

所有上述备份机制都可迁移，并使用各种工具进行备份自动化。

## 使用 Docker Hub

我们已经了解了 Docker Hub 的基础知识及其用途。在本节中，我们将更深入地学习 Docker Hub。

Docker Hub 是由 Docker Inc.创建的 Docker 公共镜像仓库。它包含由 Docker Hub 用户创建的数千个镜像。除了仅提供镜像之外，它还提供各种其他功能，如身份验证、构建触发器、自动构建和 Webhooks。

### Webhooks

当仓库成功推送时，webhooks 会自动触发基于 REST 的操作到其他应用程序。当 webhook 被调用时，它会生成一个带有 JSON 负载的 HTTP POST 方法。

生成的 JSON 将如下所示。

```json
{
  "push_data": {
    "pushed_at": 12385123110,
    "images": [
      "image1",
      "image2",
      "image3"
    ],
    "pusher": "<username>"
  },
  "repository": {
    "status": "Active",
    "description": "descritpion of Docker repository",
    "is_automated": false,
    "full_description": "full description of repo",
    "repo_url": "https://registry.hub.Docker.com/u/user-name/repo-name/",
    "owner": "<username>",
    "is_official": false,
    "is_private": false,
    "name": "<reponame>",
    "namespace": "<username>",
    "star_count": 2,
    "comment_count": 3,
    "date_created": 1370344400,
    "Dockerfile": "Docker file contents",
    "repo_name": "<username>/<reponame>"
  }
}
```

Docker Hub 是 Docker 生态系统中简化 Docker 工作流程的重要组成部分。此外，用户可以创建私有仓库来拥有其他用户无法搜索和访问的私有镜像。

### Docker Hub 命令

Docker 有以下命令来操作 Docker Hub。

1.  `Docker login`

2.  `Docker search`

3.  `Docker pull`

4.  `Docker push`

让我们逐一了解这些命令。

#### `Docker login`

`Docker login`命令可用于在命令行注册和登录 Docker Hub。如果您在命令行中使用`Docker login`命令，它会提示输入用户名和密码。

![](img/00118.jpeg)

一旦您通过 Docker Hub 的身份验证，一个包含 Docker Hub 认证令牌的配置文件（`.Dockercfg`）将被创建并放置在您主机的 home 目录中。此文件用于后续的登录。

注意：用于 Docker Hub 的用户名将作为您从已验证的 Docker 主机创建的所有镜像的命名空间。

例如，`bibinwilson/Jekyll:v1`。

#### `Docker search`

`Docker search`命令是通过关键字或镜像名称查找镜像的好方法。您也可以使用 Docker Hub 的搜索界面查找镜像。您可以从那里获取镜像名称，并将其与`Docker pull`命令一起使用，将其拉取到您的 Docker 主机。

让我们使用`Docker search`命令搜索`centos`镜像。

```bash
docker search centos
```

上述命令将列出 Docker Hub 中所有`centos`镜像。

![](img/00119.jpeg)

#### `Docker pull`

`Docker pull`命令用于从 Docker Hub 拉取镜像。该命令的语法如下。

语法：`Docker pull <image name>`

让我们使用以下命令拉取一个`rhel`镜像。

```bash
sudo docker pull rhel
```

此命令将从 Docker Hub 拉取`rhel`镜像。

![](img/00120.jpeg)

#### `Docker push`

`Docker push`命令用于将仓库推送到 Docker Hub。如果您从 Dockerfile 创建了一个镜像，或者从容器提交了一个镜像，那么您可以将该镜像推送到 Docker Hub。

让我们尝试通过提交一个 RHEL 容器来将镜像推送到 Docker Hub。

执行以下命令以创建一个交互式的`rhel`容器。

```bash
sudo docker run -i -t --name rhel rhel /bin/bash
```

![](img/00121.jpeg)

使用`exit`命令退出容器。

```bash
exit
```

使用以下命令提交`rhel`容器。将`bibinwilson`替换为您的 Docker Hub 用户名。

```bash
docker commit rhel bibinwilson/rhel:v1
```

这里`v1`是镜像的标签。

![](img/00122.jpeg)

现在我们在`bibinwilson/rhel:v1`名称下拥有一个已提交的镜像。执行以下命令将该镜像推送到 Docker Hub。

```bash
docker push bibinwilson/rhel:v1
```

![](img/00123.jpeg)

我们已成功将`rhel`镜像推送到 Docker Hub。

## 从零开始构建和测试容器

在本章中，我们将学习如何从头开始 Docker 化应用程序。您可以为自己的应用程序使用 Docker 公共仓库中的镜像，但为了深入理解 Docker 化应用程序，我们将从头开始构建镜像。

在本节中，我们将创建以下内容：

1.  一个运行在 Apache 上的静态 Web 应用程序

2.  一个 MySQL 镜像

3.  带有 MySQL 数据库的 WordPress 应用程序

4.  在单个 Docker 主机上托管多个网站

5.  使用 Jenkins CI 构建和测试容器

通过手动执行命令来构建 Docker 镜像是一个繁琐的过程。当可以使用 Dockerfile 自动化构建时，就没有必要手动创建镜像了。在本节中，我们将讨论什么是 Dockerfile，它的能力，以及如何使用 Dockerfile 构建一个基本的镜像。

### Dockerfile

Dockerfile 是一个纯文本文件，由各种指令（命令）和参数按顺序组成，用于自动化镜像构建过程。通过执行`docker build`命令并指定 Dockerfile 的路径，将按顺序执行 Dockerfile 中的一系列指令来创建一个 Docker 镜像。在开始从 Dockerfile 构建镜像之前，您应该了解 Dockerfile 中所有可用的指令。

Dockerfile 中的每条指令都具有以下语法。

```
INSTRUCTION argument
```

Dockerfile 支持以下指令。

*   `FROM`

*   `MAINTAINER`

*   `RUN`

*   `ENV`

*   `CMD`

*   `ADD`

*   `EXPOSE`

*   `ENTRYPOINT`

*   `USER`

*   `VOLUME`

*   `WORKDIR`

让我们看看每条指令的功能。

#### `FROM`

每个 Dockerfile 都应以`FROM`指令开头。它表示新镜像将基于的基础镜像（如基础 Ubuntu、CentOS、RHEL 等）。基础镜像可以是任何镜像，包括您在 Docker 主机上创建并提交的镜像。如果`FROM`指令中指定的镜像在主机上不可用，Docker 将从 Docker Hub 拉取它。

语法：

```
# Usage: FROM [image name]
FROM centos
```

#### `MAINTAINER`

该指令设置镜像的作者。它可以放在 Dockerfile 的任何位置，因为它不会对镜像构建过程执行任何操作。

语法：

```
MAINTAINER <author name>
```