# Docker 配置工具

在本章中，我们将学习如何使用 `vagrant` 和 `chef` 等工具来配置 Docker 容器。

## Docker vagrant 配置工具

Vagrant 是一个开源工具，用于使用各种操作系统创建可重现的开发环境。它使用 provider 来启动虚拟机。默认情况下，`vagrant` 使用 VirtualBox 作为其 provider。与 `boot2Docker` 类似，`vagrant` 也可以在没有 Linux 的平台上运行 Docker。

![](img/00165.jpeg)

*图 9-1：Vagrant、Docker 架构*

与 `boot2Docker` 等工具相比，Vagrant 有几个优势。如下所示：

1. 一次配置，随处运行：`vagrant` 是一个 Docker 包装器，可以在任何支持 Docker 的机器上运行，在不支持的平台上，它将启动一个虚拟机来部署容器，使用户无需担心他们的系统是否支持 Docker。

2. 在 `vagrant` 中，Docker 主机不限于像 `boot2Docker` 这样的单一发行版，它支持 Debian、CentOS、CoreOS 等。

3. Vagrant 可用于 Docker 编排。

Docker 配置工具用于自动安装 Docker、拉取 Docker 镜像以及配置容器在启动时运行。

Vagrant Docker 配置工具非常适合在开发中使用 Docker 并基于它构建分布式应用的团队。此外，如果你刚开始使用 Docker，`vagrant` 提供了一种有效的方法来自动化开发环境的容器构建和部署过程。

与其他 `vagrant` 配置工具一起，你可以使用 Docker 配置工具来测试你的应用程序，从而创建更好的开发工作流程。

例如，你可以使用 Chef 配置工具来安装和配置你的应用程序，并使用 Docker 作为应用程序运行时。你可以将 Chef 与 Docker 配置工具结合使用。

### Vagrantfile

任何 Vagrant 环境的主要配置是一个名为 `Vagrantfile` 的文件，你需要将其放置在项目文件夹中。`Vagrantfile` 是一个文本文件，包含项目所需的所有配置配置。每个项目应只有一个用于所有配置的 vagrant 文件。`Vagrantfile` 是可移植的，可以在任何支持 vagrant 的系统上使用。`Vagrantfile` 内部的配置遵循 Ruby 语法，但创建或修改 `Vagrantfile` 不需要 Ruby 知识。最好使用源代码控制系统对 `Vagrantfile` 进行版本控制。

### Vagrant 选项

Docker vagrant 配置工具有各种选项。这些选项可用于构建和配置容器。如果你不使用任何选项，`vagrant` 将仅在你的工作站上安装和设置 Docker。让我们看看 `vagrant` 提供的两个主要选项。

1. `Images`：此选项接收一个数组作为输入。你可以提供要拉取到你的 `vagrant` 虚拟机的镜像列表。

2. `Version`：你可以指定要安装的 Docker 版本。默认情况下，它会下载并安装最新的 Docker 版本。

除了上述两个选项之外，还有其他用于处理 Docker 的选项。

以下是用于构建、拉取和运行 Docker 容器的选项：

1. `build_image`：此选项用于从 Dockerfile 构建镜像。

2. `pull_images`：此选项用于从 Docker Hub 拉取镜像。

3. `run`：此选项用于运行容器。

让我们详细了解这些选项。

#### 构建镜像

可以使用配置工具自动构建镜像。镜像必须在运行容器之前构建。下面显示了构建镜像的语法。

```
Vagrant.configure("2") do |config|
  config.vm.provision "Docker" do |d|
    d.build_image "/vagrant/app"
  end
end
```

`build_image` 有一个参数 `"/vagrant/app"`，它是 Docker 构建的路径。此文件夹必须存在于客户机中。

#### 拉取镜像

Vagrant 可以自动将镜像拉取到你的 Docker 主机。你可以一次拉取多个镜像。有两种方法可以做到这一点：使用数组和使用 `pull_images` 函数。下面给出了使用数组的语法。

```
Vagrant.configure("2") do |config|
  config.vm.provision "Docker",
    images: ["centos"]
end
```

下面是使用 `pull_images` 函数拉取多个镜像的语法。

```
Vagrant.configure("2") do |config|
  config.vm.provision "Docker" do |d|
    d.pull_images "fedora"
    d.pull_images "centos"
  end
end
```

#### 启动容器

拉取镜像后，`vagrant` 可以自动从该镜像配置容器。下面显示了启动容器的语法。

```
Vagrant.configure("2") do |config|
  config.vm.provision "Docker" do |d|
    d.run "redis"
  end
end
```

我们已经学习了用于构建和启动容器的基本概念和 `vagrant` 文件函数。现在让我们看看使用 `vagrant` 构建容器的实际方法。

### 在 Ubuntu 上安装 vagrant

按照以下步骤在 Ubuntu 机器上安装 `vagrant`。

1. 访问 `http://www.vagrantup.com/downloads`。

![](img/00166.jpeg)

2. 获取 Ubuntu 64 位的下载链接并下载 `vagrant` 安装文件。

![](img/00167.jpeg)

3. 安装下载的软件包。

```
dpkg -i  vagrant_1.6.5_x86_64.deb
```

![](img/00168.jpeg)

注意：最新版本的 Docker 自带了 Docker provider，因此你无需专门安装 provider。此外，如果你在非 Linux 平台（如 Mac）上运行 `vagrant` Docker，`vagrant` 能够自动找到它，并会创建一个虚拟环境来运行 Docker 容器。这只会在第一次运行时发生，后续的 `vagrant` 运行将使用已经创建的虚拟环境。

现在让我们创建一个 `vagrant` 文件来处理 Docker 镜像和容器。

### 创建 vagrant 文件

构建镜像和容器的配置在 `vagrant` 文件中指定。

按照以下步骤创建 `vagrant` 文件。

1. 创建一个目录，例如 `docker`。

2. `cd` 进入该目录并创建一个名为 `Vagrantfile` 的文件，或者使用 `vagrant init` 命令来创建 `vagrant` 文件。

```
vagrant init
```

![](img/00169.jpeg)

### Docker 的 Vagrant 文件配置

在此演示中，我们将使用 `vagrant` 文件配置一个 web 和一个 db Docker 容器。Web 容器将使用我们在上一节中创建的 Dockerfile 构建，而 db 容器将使用 Docker 注册表中的公共镜像构建。

打开 `Vagrantfile`，删除该文件中的所有内容，因为我们除了 Docker 之外不会使用任何其他配置工具或虚拟机。

将下面提到的配置复制到 `vagrant` 文件中。

```
Vagrant.configure("2") do |config|
  config.vm.define "web" do |app|
    app.vm.provider "Docker" do |d|
      d.image = "olibuijr/ubuntu_apache2"
      d.link "db:db"
    end
  end

  config.vm.define "db" do |app|
    app.vm.provider "Docker" do |d|
      d.image = "paintedfox/postgresql"
      d.name = "db"
    end
  end
end
```

请注意，上述两个 `vagrant` 配置分别用于一个 web 和一个 db 容器，它们将被链接在一起。

### 使用 vagrant 构建 db 镜像

现在我们已准备好 `vagrant` 文件来构建两个镜像。让我们先构建 db 镜像，以便 web 镜像可以链接到 db。

1. 运行以下 `vagrant` 命令来配置 db 镜像。

```
vagrant up db
```

![](img/00170.jpeg)

2. 现在运行以下命令来配置 web 镜像。

```
vagrant up web
```

![](img/00171.jpeg)

现在我们有两个正在运行的容器，它们来自两个不同的镜像：一个带有 Apache 的 web 容器，另一个带有 PostgreSQL 的 db 容器，它们已链接在一起用于数据库连接。

3. 运行 `docker ps` 来查看我们使用 vagrant 启动的正在运行的容器。

![](img/00172.jpeg)

### Vagrant 命令

Docker 有三个特定的 vagrant 命令用于与容器交互。

1. `vagrant docker-logs`：使用此命令可以查看正在运行的容器的日志。

```
vagrant docker-logs
```

![](img/00173.jpeg)

2. `vagrant docker-run`：此命令用于在容器上运行命令。运行此命令的语法如下所示。

```
vagrant docker run db -- echo "这是一个测试"
```

![](img/00174.jpeg)