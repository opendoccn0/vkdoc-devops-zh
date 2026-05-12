# 使用 Chef 管理 Docker

Chef 与 Docker 结合可用于以下用途：

1. 创建 Docker 镜像和部署容器。
2. 在启动时配置 Docker 容器。
3. 设置 Docker 主机。

![](img/00175.jpeg)

*图 9-2：Chef、Docker 架构*

用于管理 Docker 容器的 Chef 有两个主要组件：

1. `chef-container`
2. `knife-container`

### Chef-container

`chef-container` 是一个版本的 Chef 客户端，可以在 Docker 容器内部运行。`chef-container` 使用 `runit` 和 `chef-init` 作为初始系统（init system）和容器入口点。Chef 容器可以像配置其他任何软件一样配置容器。

### Knife-container

`knife-container` 是一个 knife 插件，用于使用 Chef 构建和管理 Docker 容器。要使用 Chef 管理 Docker，你的主机上需要安装最新版本的 Chef 客户端和 `chefdk`。

按照以下步骤使用 Chef 管理 Docker 容器。

1. 使用以下命令安装 `knife-container`。

```
chef gem install knife-container
```

![](img/00176.jpeg)

2. 你必须创建一个 Docker 上下文来初始化 Docker 镜像的所有必要配置。在此演示中，我们将为 `demo/apache2` 镜像创建一个上下文，它将使用 Docker 索引中的默认 `ubuntu:latest` 镜像。
3. 如果你想要另一个镜像，你需要使用 `knife[:berksfile_source]` 参数覆盖 `knife.rb` 文件中的默认配置。使用以下命令为我们的 `demo/apache2` 镜像创建 Docker 上下文。

```
knife container docker init demo/apache2 -r 'recipe[apache2]' -z -b
```

![](img/00177.jpeg)

4. 打开 `/var/chef/demo/apache2/chef` 目录下的 `first-boot.json` 文件，并将以下内容添加到 JSON 文件中。

```
"container_service": {
  "apache2": {
    "command": "/usr/sbin/apache2 -k start"
  }
}
```

最终的 `first-boot.json` 文件应该如下所示。

```
{
  "run_list": [
    "recipe[apache2]"
  ],
  "container_service": {
    "apache2": {
      "command": "/usr/sbin/apache2 -k start"
    }
  }
}
```

5. 现在我们已准备好用于构建 `demo/apache2` 镜像的配置文件。cookbook `apache2` 将从 Chef 市场下载，所有依赖都使用 berkshelf 解决。
6. 你也可以在 `chef-repo` cookbooks 目录中配置自己的 cookbook。运行以下命令以配置了 `chef-container` 的镜像。

```
knife container docker build demo/apache2
```

![](img/00178.jpeg)

7. 现在我们的镜像已构建，你可以使用以下 Docker 命令查看该镜像。

```
docker images demo/apache2
```

![](img/00179.jpeg)

8. 使用以下命令从 `demo/apache2` 镜像创建一个 `apache2` 容器。

```
docker run -d --name apache2 demo/apache2
```

![](img/00180.jpeg)

9. 如果你执行 `docker ps` 命令，可以查看正在运行的 `apache2` 容器。

```
docker ps
```

![](img/00181.jpeg)

10. 你可以使用以下命令检查 Apache 容器内部正在运行的进程。

```
docker top apache2
```

![](img/00182.jpeg)

