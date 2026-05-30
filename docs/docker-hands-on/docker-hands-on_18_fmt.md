# Docker 命令与容器操作

它会列出所有可用于 Docker 操作容器的命令。

![](img/00064.jpeg)

## 命令用法

每个 Docker 命令都有自己的一组标志和参数。要查看特定 Docker 命令的用法，请使用特定命令运行 Docker。

语法：`Docker [command name]`

例如：

```
sudo docker run
```

它将返回 `run` 命令的用法及其关联的标志，如下方图片所示。

![](img/00065.jpeg)

到目前为止，本章我们已经学习了如何使用 Docker 命令以及如何获取每个命令的帮助。在下一节中，我们将学习如何在容器内运行一个基本的 Python 应用程序。

## Python Web 应用程序容器

我们之前创建的容器仅仅在其中运行了一个 shell 脚本。在本节中，我们将学习如何在容器内运行一个 Python Flask 应用程序。

我们将使用来自 Docker Hub 的预配置镜像（`training/webapp`），其中已配置了 Python Flask 应用程序。让我们从 `Docker run` 命令开始。

```
sudo docker run -d -P training/webapp python app.py
```

![](img/00066.jpeg)

那么当我们运行上述命令时发生了什么？让我们分解来看：

1. `Docker run`：用于创建容器的命令

2. `–d`：我们已经见过此标志的用法。它使容器在后台运行。

3. `–P`：此标志用于将主机端口映射到容器端口，以便访问容器应用程序。由于我们没有指定任何端口号，Docker 会将主机和容器映射到随机端口。

4. `training/webapp`：这是包含 Python Flask 应用程序的镜像名称。Docker 从 Docker Hub 下载此镜像。

5. `python app.py`：这是容器创建后将在其中执行的命令。它在容器内启动 Python 应用程序。

现在，让我们使用以下命令检查我们的 Python 容器是否正在运行。

```
sudo docker ps -l
```

我们之前已经见过 `Docker ps` 命令的用法。`-l` 标志将列出最后创建并正在运行的容器。

![](img/00067.jpeg)

上述命令的输出显示，主机端口 `49153` 被映射到了容器中的端口 `5000`。

```
PORTS
0.0.0.0:49155->5000/tcp
```

端口映射是随机完成的。当命令中没有显式指定端口时，Docker 会在 `49000` 到 `49900` 范围内分配主机端口。

让我们尝试从浏览器访问端口 `49153` 上的 Python 应用程序。

注意：主机端口可能因您的应用程序而异。因此，请从 `Docker ps` 输出中获取 IP 地址，并在浏览器中尝试。

示例：`http://<Docker-host-ip-here>:49154`

![](img/00068.jpeg)

您将在浏览器中看到一个示例的 Hello World 应用程序。

端口映射也可以手动配置。让我们创建相同的 Python 应用程序容器，并手动配置端口。运行以下命令启动一个容器，将主机端口 `5000` 映射到容器端口 `5000`。

```
sudo docker run -d -p 5000:5000 training/webapp python app.py
```

![](img/00069.jpeg)

现在，如果您从浏览器访问端口 `5000` 上的 Python 应用程序，您将看到相同的应用程序。这就是 Docker 不采用一对一端口映射的优势所在。

因此，您可以在不同的端口上运行应用程序的多个实例。

`Docker ps` 的输出有些杂乱，所以如果您想知道容器映射到了哪个主机端口，可以使用 `Docker port` 命令以及容器名称或 ID 来查看端口信息。

例如：

```
sudo docker port tender_kowalevski 5000
```

![](img/00070.jpeg)

现在我们已经有了一个可运行的 Python 应用程序，可以执行以下操作来获取有关容器的更多信息：

1. `Docker logs` – 查看运行中容器的日志

2. `Docker top` – 查看容器内运行的所有进程

3. `Docker inspect` – 查看网络、名称、ID 等完整信息

## Python 容器日志

运行以下命令查看正在运行的 Python 容器的日志：

```
sudo docker logs -f tender_kowalevski
```

它将列出容器内部发生的所有操作的日志。