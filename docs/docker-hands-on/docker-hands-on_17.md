# 容器操作

在本章中，我们将介绍一些高级容器操作。

在上一章中，我们学习了以下 `docker` 命令：

1.  `docker ps` – 用于列出所有正在运行的容器。
2.  `docker logs` – 返回正在运行容器的 `STDOUT`。
3.  `docker stop` – 停止正在运行的容器。

`docker` 命令与多个参数和标志相关联。`docker` 命令的标准用法如下所示。

用法：`[sudo] docker [flags] [command] [arguments]`

例如：

```
sudo docker run -i –t centos /bin/sh
```

让我们首先使用以下 `docker` 命令查找 `docker` 的版本。

```
sudo docker version
```

上述命令将为您提供有关 `docker` 的所有信息，包括 API 版本、Go 版本等。

## Docker 命令

`docker` 客户端关联了许多命令。要列出所有命令，请在终端上运行以下命令。

```
sudo docker
```



