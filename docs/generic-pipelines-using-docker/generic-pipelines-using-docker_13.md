# 管道配置文件

在每个应用程序的源代码旁边，你都会找到一个名为 `pipeline.json` 的小型 JSON 文件，其中包含有关该应用程序的一些关键信息。管道将使用此文件来决定从如何构建应用程序到最终构建产物应存储在何处以供后续使用的所有事项。接下来的三个清单展示了每个示例项目的配置文件：

```
{
  "application": {
    "name": "Sample Java Application",
    "type": "java"
  },
  "build": {
    "path": null,
    "outputPath": null
  },
  "test": {
    "enabled": true,
    "path": null
  },
  "archive": {
    "registry": "docker.io",
    "repository": "edwardsdl/sample-java"
  },
  "deploy": {
    "containerPort": 8080
  }
}
清单 4-1
示例 Java 项目的管道配置文件
```

```
{
  "application": {
    "name": "Sample .NET Core App",
    "type": "netcore"
  },
  "build": {
    "path": null,
    "outputPath": "ValueApi/bin/Release/netcoreapp2.0"
  },
  "test": {
    "enabled": true,
    "path": "ValueTests/"
  },
  "archive": {
    "registry": "docker.io",
    "repository": "edwardsdl/sample-netcore"
  },
  "deploy": {
    "containerPort": 5000
  }
}
清单 4-2
示例 .NET Core 项目的管道配置文件
```

```
{
  "application": {
    "name": "Sample Node App",
    "type": "node"
  },
  "build": {
    "path": null,
    "outputPath": "dist/"
  },
  "test": {
    "enabled": true,
    "path": null
  },
  "archive": {
    "registry": "docker.io",
    "repository": " edwardsdl/sample-node"
  },
  "deploy": {
    "containerPort": 5000
  }
}
清单 4-3
示例 Node 项目的管道配置文件
```

我们的管道配置文件分为四个部分：`application`、`build`、`test` 和 `archive`。其中一些部分提供应用程序的信息，而另一些部分则对管道中的特定阶段进行精细控制。让我们仔细看看每个部分。

`application` 部分存储项目的高级信息。我们用它来存储应用程序的名称和类型。在本书中，我们处理三种类型：`node`、`java` 和 `netcore`。你需要决定要支持哪些应用程序类型以及为它们分配什么标识符。支持更多的技术栈将为你的开发人员提供更大的灵活性，但对他们来说也需要做更多的工作。如果发布了新版本的 .NET Core 框架并保持了向后兼容性，那么 `netcore1`、`netcore2` 和 `netcore3` 应用程序都可以共享一个构建镜像。这是一个有用的技巧，可以将你需要维护的镜像数量保持在最低限度。

`build` 部分包含两个元素：`path` 和 `outputPath`。`path` 元素用于让管道知道当它从源代码控制中拉取应用程序代码时在哪里可以找到它。对于大多数项目，源代码位于仓库的根目录，但我们发现有些团队喜欢将代码放在其他位置的灵活性。`outputPath` 元素让管道知道将构建命令的编译输出放在哪里。

`test` 部分包含管道测试阶段的配置设置。第一个属性 `enabled` 用于决定是否运行此阶段。随着你的管道因添加更多阶段和功能而变得更加健壮，你可能会发现自己也会将这个属性添加到其他部分。由于异常情况或针对非标准项目，能够开启或关闭管道的某些部分会非常有用。此部分中的 `path` 属性通知管道路径，即测试相对于项目根目录的位置。

## 注意

如果 `enabled` 属性拉响了警报，那其实是件好事！这对于那些*尚未*编写单元测试，或者需要在处理某个问题时*暂时*禁用该阶段的团队非常有用。但它有可能被当作一个拐杖来使用！

`archive` 部分让管道知道构建产物（在本例中是包含我们一个示例应用程序的 Docker 镜像）应该存储在哪里。`registry` 属性指示哪个 Docker 注册表将存储该镜像。在这种情况下，我们将把镜像存储在 Docker Hub（Docker 的公共注册表）上。如果你的组织正在托管自己的内部注册表，那么你可以在此处填写该地址。`repository` 属性是镜像的名称，不应包含任何标签；管道将自动处理所有标签。你的组织可能要求你将应用程序二进制文件和镜像分开存储。在这种情况下，你可以修改此部分以表示一个产物仓库数组。

## 克隆阶段

通常，任何管道的第一个步骤都是下载项目源代码的副本，这个管道也不例外。如果还没有这样做，现在是克隆或查看本书的 GitHub 示例的好时机。在 `stages` 目录中，你会找到一个名为 `01_clone.sh` 的文件，其中包含以下代码：

```
#!/usr/bin/env bash
echo
echo "Cloning Application"
git clone "${GITHUB_URL:?}" .
清单 4-4
克隆阶段 Shell 脚本
```

这个阶段做的事情不多。脚本首先输出一个阶段的简短描述，然后执行 `git clone`，将应用程序的源代码放到当前工作目录中。注意我们这里使用了一个环境变量——`GITHUB_URL`。这个变量以及后续阶段中类似的变量，应该在管道运行的任何地方都存在。各个阶段也会从 `pipeline.json` 文件中获取信息。你将在下一阶段看到一个例子。我们将在本章后面详细介绍 `pipeline.json` 文件。

## 构建阶段

在第二阶段，管道将构建应用程序。每个技术栈的处理方式会有所不同，但最终目标是一样的：创建一个我们可以部署到容器中的产物。在 `stages` 目录中，你会找到一个名为 `02_build.sh` 的文件，其中包含以下代码：

```
#!/usr/bin/env bash
echo
echo "Building Application"
application_type=$(jq -r .application.type pipeline.json)
case "${application_type}" in
"java")
mvn clean package
;;
"netcore")
dotnet restore
dotnet build -c Release
;;
"node")
npm install
;;
*)
echo "Unable to build application type ${application_type}"
exit 1
;;
esac
清单 4-5
Netcore 构建阶段 Shell 脚本
```

这个脚本使用 `jq` 从 `pipeline.json` 文件中提取 `application.type` 的值，并将其赋给 `application_type`。如果 `pipeline.json` 文件配置正确，这*应该*被设置为 `java`、`netcore` 或 `node`。如果 `application_type` 不等于这些值中的任何一个，脚本将以退出码 1 终止。

## 注意

`jq` 是一个功能强大的出色工具！你可以在官方网站 [`https://stedolan.github.io/jq/`](https://stedolan.github.io/jq/) 上找到一个很棒的教程。

对于 `java` 应用程序，我们将使用 Maven 清理工作空间，确保没有残留的缓存或过时文件，然后编译应用程序。重要的是要记住，我们要求所有通过管道的 `java` 应用程序都支持 Maven。

如果 `application_type` 是 `netcore`，我们将使用 .NET Core CLI 通过执行命令 `dotnet restore app` 来执行 NuGet 包还原。然后，我们将调用 `dotnet build app -c Release` 使用 `Release` 配置来编译源代码。

最后，如果 `application_type` 设置为 `node`，我们将使用 Node 包管理器下载并安装任何必需的依赖项。之后，我们发出 `npm run build` 命令来编译所有内容。



### 测试阶段

管道的第三阶段负责测试执行。你可以在 `03_test.sh` 中找到它。

```
#!/usr/bin/env bash
echo
echo "测试应用程序"
application_type=$(jq -r .application.type pipeline.json)
enabled=$(jq -r .test.enabled pipeline.json)
test_path=$(jq -r .test.path pipeline.json)
if "${enabled}"
then
echo "已跳过"
exit 0
fi
case "${application_type}" in
"java")
mvn test
;;
"netcore")
# 必须设置测试项目的路径，直到
# https://github.com/Microsoft/vstest/issues/1129
# 问题得以解决。
dotnet test "${test_path}"
;;
"node")
npm run test
;;
*)
echo "无法测试应用程序类型 ${application_type}"
exit 1
;;
esac
代码清单 4-6
测试阶段 Shell 脚本
```

测试阶段采用与构建阶段相同的模式，但有一个例外。在启动任何测试之前，它会检查管道配置文件中的 `test.enabled` 属性。如果该属性设置为 `false`，则跳过此阶段。

假设该阶段在配置文件中启用，则会评估 `application_type` 并执行相应的命令来运行测试套件。与构建阶段一样，未知的应用程序类型将导致阶段失败，并返回错误代码 1。

使用我们的示例项目，实现这一阶段相对简单。不过，根据我们的经验，它的复杂性往往会增加，甚至会衍生出全新的阶段。例如，你的组织可能希望报告代码覆盖率，或要求一定比例的测试通过。也许你的团队在多个不同的仓库中拥有各种测试套件。如果你的团队同时编写单元测试和端到端测试，将它们放在不同的阶段可能是合理的。

### 归档阶段

现在，项目已成功构建并通过测试，是时候将其打包成一个构件并将其存放在安全的地方了。在你的组织中，这可能是 Artifactory、Nexus、GitHub 或任何其他数量的仓库。对于我们的示例项目，我们使用的是 Docker Hub。如果你不熟悉 Docker Hub，它只是一个免费的公共仓库，任何人都可以在其中存储 Docker 镜像。归档阶段可以在 `05_archive.sh` 中找到。

```
#!/usr/bin/env bash
echo
echo "归档应用程序"
registry=$(jq -r .archive.registry pipeline.json)
repository=$(jq -r .archive.repository pipeline.json)
image="${registry}/${repository}:latest"
docker login \
-u "${DOCKER_USERNAME?:}" \
-p "${DOCKER_PASSWORD?:}" \
"${registry}"
docker build -t "${image}" .
docker push "${image}"
代码清单 4-7
归档阶段 Shell 脚本
```

与构建和测试阶段一样，归档阶段首先从管道配置文件中提取一些信息。我们获取 `registry` 和 `repository` 值，然后组合它们以获得包含应用程序的镜像名称。目前，我们只应用了 `latest` 标签，但在下一章中，我们将讨论如何对构件进行版本控制，这样它们就不会被覆盖，并且以后可以唯一地标识。

现在我们已经有了一个名称，就可以构建和推送镜像了。第一步是登录到管道配置文件中指定的仓库。与 `GITHUB_URL` 一样，`DOCKER_USERNAME` 和 `DOCKER_PASSWORD` 变量将作为环境变量传入容器内。因为这些是凭据，属于敏感信息，所以不应存储在管道配置文件中。

假设我们能够成功登录，下一步就是构建镜像。正如我们之前提到的，每个示例应用程序都设计为在容器内部署，因此每个应用程序都有一个关联的 Dockerfile。我们的管道期望每个应用程序的 Dockerfile 都位于项目的根目录下。当然，你总可以通过在管道配置文件中引入一个新的 `docker.dockerfilePath` 变量来提供更大的灵活性。然而，根据我们的经验，这被证明是没有必要的。为了启动构建，我们执行 `docker build` 命令，并传入镜像名称和构建上下文。

### 部署阶段

最后，我们进入部署阶段。这里要覆盖的部署目标太多了；每个组织都不同。为了本书的目的，`05_deploy.sh` 将通过简单地运行新创建的镜像来“部署”到你的本地机器。

```
#!/usr/bin/env bash
echo
echo "部署应用程序"
container_port=$(jq -r .deploy.containerPort pipeline.json)
registry=$(jq -r .archive.registry pipeline.json)
repository=$(jq -r .archive.repository pipeline.json)
image="${registry}/${repository}:latest"
docker run -dp "${container_port}:${container_port}" "${image}"
代码清单 4-8
部署阶段 Shell 脚本
```

如前所述，我们的每个示例应用程序都设计为在容器内部署。为此，我们需要从管道配置文件中获取一些信息：`archive.registry`、`archive.namespace` 和 `archive.repository`。我们将这些信息组合起来形成一个镜像名称，例如 `docker.io/edwardsdl/sample-netcore:latest`。这是我们在归档阶段创建的镜像。接下来，我们执行命令 `docker run -dp "${container_port}:${container_port}" "${image}"`。这将以“分离”模式——即在后台——运行包含我们应用程序的最新版本镜像，并发布应用程序正在监听的端口。完成后，部署脚本终止，由于这是最后一个阶段脚本，会导致管道容器退出。

### 提示

虽然将应用程序容器化对于创建通用管道并非必需，但它确实使事情变得更简单。如果你的组织尚未探索容器化应用程序的想法，我*强烈*建议这样做。

### 审视我们的构建容器

我们管道的关键特性之一是它完全在 Docker 容器内执行。这使我们能够完全控制我们的构建环境。我们可以轻松地添加或更新依赖项，根据需要设置环境变量，或者在自定义位置安装软件——所有这些都不会干扰其他应用程序的构建环境或工作流程。当然，为了拥有一个构建容器，你必须有一个 Dockerfile。在本节中，我们将查看为三种技术栈使用的三个 Dockerfile。

首先，让我们看看 `Dockerfile.java` 的内部。你可能已经猜到，这是用于构建 Java 容器镜像的 Dockerfile。

```
FROM maven:3-jdk-8
RUN curl -fsSL get.docker.com | sh
RUN apt-get update && apt-get install -y jq zip
COPY stages stages
WORKDIR /app
代码清单 4-9
Java 构建容器的 Dockerfile
```

这个 Dockerfile 相对简单。我们使用 `maven:3-jdk-8` 作为基础镜像，因为它开箱即用，同时包含 Java 8 JDK 和 Maven 3。诚然，这个基础镜像会使容器有些臃肿，但根据我们的经验，这些容器通常都会变得相当大，所以不值得担心额外的几兆字节。

接下来，我们在容器内安装 Docker。这听起来可能很奇怪——我们第一次也觉得奇怪！原因很简单：我们的应用程序设计为*作为容器*部署，因此它们本身也有 Dockerfile。这意味着我们需要从*构建容器内部*发出 `docker build` 和 `docker push` 命令。

### 警告

我们选择使用这种方法安装 Docker，因为它简洁且易于理解。然而，不先检查脚本就运行脚本从来都不是一个好主意。你可以在 [`https://docs.docker.com/install/`](https://docs.docker.com/install/) 找到更安全的 Docker 安装方法。



### 注意事项

在 Docker 内部使用 Docker 正成为一种非常常见的场景。不过，如果你对这个概念还不熟悉，可以在这里了解更多：`https://blog.docker.com/2013/09/docker-can-now-within-docker/`。

我们 Dockerfile 的第三行安装了两个包：`jq` 和 `zip`。第一个包 `jq` 是一个命令行工具，非常适合解析和转换 JSON 数据。正如你之前在章节中看到的，它在我们的阶段脚本中被广泛使用。第二个是 `zip`。我相信你能猜到它是做什么的。

接下来，我们将流水线的阶段脚本复制到容器中。请注意：现在复制你的代码意味着，当你的阶段脚本发生变化时，你需要重新创建构建镜像。在你的实现中，你也可以选择在容器启动时克隆你的阶段脚本。这样你总能运行最新的代码，但确定哪个版本的流水线产生了某个构件会更加困难。

最后，我们将工作目录设置为 `/app`。流水线将以此作为其主工作区。应用程序代码将被克隆、构建、测试和打包，所有这些操作都在此目录内完成。

我们使用 `Dockerfile.netcore` 为 .NET Core 项目创建构建容器，它与对应的 Spring Boot 版本非常相似。在这个案例中，我们使用 `microsoft/netcore:2-sdk` 作为基础镜像，而不是 `maven:3-jdk-8`。除此之外，这个文件完全相同。

```
FROM microsoft/dotnet:2-sdk
RUN curl -fsSL get.docker.com | sh
RUN apt-get update && apt-get install -y jq zip
COPY stages stages
WORKDIR /app
清单 4-10
.NET Core 流水线镜像的 Dockerfile
```

Angular 技术栈的 Dockerfile 遵循与前两个相同的模式。在这个案例中，我们的基础镜像将是 `node:9-stretch`，它使用了一个较新的 Debian Linux 版本，并且可以方便地访问 Node.js 和 NPM。我们还安装了两个额外的依赖项：`chromium` 和 `chromium-driver`。它们被我们应用程序的测试套件所使用。我们将这个文件命名为 `Dockerfile.node`。

```
FROM node:9-stretch
RUN curl -fsSL get.docker.com | sh
RUN apt-get update && apt-get install -y \
chromium \
chromium-driver \
jq \
zip
COPY stages stages
WORKDIR /app
清单 4-11
Angular 流水线镜像的 Dockerfile
```

## 运行流水线

现在我们已经介绍了示例应用程序、阶段脚本和 Dockerfile，是时候运行我们的流水线了。首先，我们将在本地运行它。之后，我们将向你展示如何将其移植到几个流行的 CI 工具上。

在继续之前，我们建议你复刻(fork)我们的一个示例项目。这些应用程序已经过全面测试，只需进行一些简单的修改，你就能在本地*以及*云端通过流水线运行它们。此外，作为注册流程的一部分，Travis CI 和 CircleCI 都会请求访问你的 GitHub 账户，以便简化设置过程，并在新代码提交到关联仓库时启动构建。最后，我们认为使用我们的一个应用程序会比你自己构建要容易得多。

在本章的剩余部分，我们将使用我们的示例 .NET Core 项目。你可以在 `https://github.com/Apress/generic-pipelines-using-docker` 找到它。如果你使用的是 GitHub，复刻我们的示例项目非常简单！只需导航到其在 GitHub 上的仓库，然后点击右上角的“Fork”按钮即可。这将在你的账户中创建一个该仓库的副本。

### 使用命令行

从命令行运行流水线相当直接。首先，你通过执行 `docker build` 命令来为你想要使用的流水线构建 Docker 镜像。接着，你运行该镜像，并传入所有必要的参数以挂载 Docker 套接字和设置相应的环境变量。例如，如果你想构建示例 .NET Core 应用程序，你需要从包含应用程序的目录根目录执行以下命令：

```
docker build -t pipeline -f  .
docker run \
-v /var/run/docker.sock:/var/run/docker.sock \
--env GITHUB_URL=https://github.com/edwardsdl/sample-netcore.git \
--env DOCKER_USERNAME=AzureDiamond \
--env DOCKER_PASSWORD=hunter2 \
pipeline \
/stages/00_run.sh
清单 4-12
构建并运行流水线
```

显然，`GITHUB_URL`、`DOCKER_USERNAME` 和 `DOCKER_PASSWORD` 的值是占位符。你需要将它们替换为你的复刻仓库路径和你的 Docker Hub 凭据。记得也要使用你的 Docker 仓库 URL！一旦你运行了 `docker run` 命令，你将看到流水线依次执行我们之前描述的每个阶段。你的输出应该类似于图 4-4 所示。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig4_HTML.jpg](img/464323_1_En_4_Fig4_HTML.jpg)

图 4-4

从命令行运行流水线

在最后一个阶段，流水线将在本地“部署”示例 .NET Core 应用程序。当你像图 4-5 那样执行 `docker ps` 命令时，你会看到一个容器正在运行——就是运行着示例应用程序的那个！使用你的浏览器，导航到 `http://localhost:5000/api/values` 来验证它是否工作正常。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig5_HTML.jpg](img/464323_1_En_4_Fig5_HTML.jpg)

图 4-5

检查已部署的应用程序

### 使用 IntelliJ IDEA CE

如果你更习惯使用 IDE，Intellij IDEA 对构建 Docker 镜像提供了出色的支持。你可以使用“Docker Integration”插件，它非常有帮助。设置过程稍微复杂一些，但一旦完成，一个强大的开发环境将触手可及。

### 提示

如果在添加新的 Docker 配置配置文件时遇到问题，请查看 JetBrains 的帮助页面：`www.jetbrains.com/help/idea/run-debug-configuration-docker.html`。

首先，我们将在 IDE 中创建一些新的配置。在右上角，点击“Select Run/Debug Configuration”下拉框，然后像图 4-6 那样点击“Edit Configurations…”。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig6_HTML.jpg](img/464323_1_En_4_Fig6_HTML.jpg)

图 4-6

创建新配置

在“Run/Debug Configuration”窗口中，点击左上角的“Add New Configuration”按钮来创建一个新的 Docker 配置。在“Docker”菜单项下，选择“Dockerfile”，如图 4-7 所示。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig7_HTML.jpg](img/464323_1_En_4_Fig7_HTML.jpg)

图 4-7

添加新的 Dockerfile 配置

我们要创建的第一个配置将允许我们运行 .NET Core 流水线。我们将把这个新配置命名为“Run .NET Core Pipeline”。在 Dockerfile 下拉框中，选择 `Dockerfile.netcore`。接着，选中标记为“Run built image”的复选框，并将容器名称设置为 `netcore-pipeline`。然后，在可执行文件部分，将命令设置为 `/stages/00_run.sh`。

现在我们需要将主机的 Docker 套接字挂载到容器内部。这是使我们在*容器内部*执行 Docker 命令成为可能的关键。为此，请点击绑定挂载文本框右侧标记为“…”的按钮。在“Bind Mounts”窗口中，添加一个新的绑定挂载，将主机路径和容器路径都设置为 `/var/run/docker.sock`（图 4-8）。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig8_HTML.jpg](img/464323_1_En_4_Fig8_HTML.jpg)

图 4-8

挂载 Docker 套接字


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成高质量的中文。

---


### 提示

如果你想了解更多关于在容器内部执行 Docker 命令以及挂载 Docker Socket 的历史，Jérôme Petazzoni 在 [`https://jpetazzo.github.io/2015/09/03/do-not-use-docker-in-docker-for-ci/`](https://jpetazzo.github.io/2015/09/03/do-not-use-docker-in-docker-for-ci/) 撰写了一篇优秀的博文。

接下来，我们需要添加一些环境变量（图 4-9），具体是 `GITHUB_URL`、`DOCKER_USERNAME` 和 `DOCKER_PASSWORD`。`GITHUB_URL` 的值将是 `DOCKER_PASSWORD` 将分别是你的 Docker Hub 用户名和密码。我们在这里使用的值是占位符，对你无效。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig9_HTML.jpg](img/464323_1_En_4_Fig9_HTML.jpg)

图 4-9：添加环境变量

## 注意

如果你已经克隆了示例 GitHub 仓库，请记得在这些示例中使用你自己的 `GITHUB_URL`！

添加完环境变量后，单击“OK”按钮返回到“Run/Debug Configurations”屏幕。确认你的设置与图 4-10 一致，然后单击“Apply”。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig10_HTML.jpg](img/464323_1_En_4_Fig10_HTML.jpg)

图 4-10：添加“Run .NET Core Pipeline”配置

接下来，我们将重复此过程，为我们的 Java 和 Node 管道创建额外的配置档案。大部分过程是相同的，但你需要确保选择了正确的 Dockerfile 和 `GITHUB_URL` 值。请参考图 4-11 和图 4-12 以确保你的设置正确。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig12_HTML.jpg](img/464323_1_En_4_Fig12_HTML.jpg)

图 4-12：添加“Run Node Pipeline”配置

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig11_HTML.jpg](img/464323_1_En_4_Fig11_HTML.jpg)

图 4-11：添加“Run Java Pipeline”配置

添加完最后一个配置档案后，单击“OK”按钮关闭窗口。现在，“Select Run/Debug Configuration”下拉框应包含三项内容：“Run .NET Core Pipeline”、“Run Java Pipeline”和“Run Node Pipeline”（图 4-13）。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig13_HTML.jpg](img/464323_1_En_4_Fig13_HTML.jpg)

图 4-13：列出新创建的配置档案

## 迁移到云端

既然我们已经看到了管道在本地机器上的工作方式，是时候让它使用真正的持续集成工具来工作了。我们将从在 GitHub 上克隆我们的一个示例项目开始。接下来，我们将向你展示如何通过将 `00_run.sh` 脚本转换为 `.travis.yml` 文件，在 Travis CI 中运行我们的管道。最后，我们将引导你完成将管道从 Travis CI 迁移到 CircleCI 的过程。

### 将管道迁移到 Travis CI

如前所述，我们将向你展示如何在两个持续集成平台上使用这个管道。首先，我们来看一下 Travis CI。

Travis CI 是第一批（如果不是*第一个*）CI/CD SaaS 产品。它提供了直观的界面、针对开源项目的免费账户、良好的文档以及大量的集成。因此，Travis CI 非常受欢迎，尤其是在开源项目中。

#### 创建 Travis CI 账户

在我们将管道迁移到 Travis CI 之前，我们需要创建一个新的账户。如果你不需要帮助，请跳到下一节。

打开浏览器并导航到 [`https://travis-ci.org`](https://travis-ci.org)，然后点击标有“Sign Up”的按钮（图 4-14）。如果系统提示，请输入你的 GitHub 用户名和密码。如果你已经登录到 GitHub，则不会再次要求你输入。

### 警告

检查顶级域名！你需要的是 [`https://travis-ci.org`](https://travis-ci.org) **而不是** [`https://travis-ci.com`](https://travis-ci.com)。后者仅用于付费项目！

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig14_HTML.jpg](img/464323_1_En_4_Fig14_HTML.jpg)

图 4-14：Travis CI 主页

授予 Travis CI 访问你的电子邮件地址以及向你的仓库添加新 webhook 的权限。该服务将利用此权限帮助你设置新的构建，在将新代码提交到你的仓库时触发构建，并在出现问题时通知你。

授予 Travis CI 访问权限后，你将被引导至一个“Getting Started”页面。花点时间阅读此页面。它详细说明了添加新仓库并开始构建所需的步骤。

#### 添加新仓库

现在你的账户已创建，你可以准备向 Travis CI 添加一个新仓库了。这是所有环节汇集之处。完成仓库设置后，你将看到通用管道的实际运行。

使用说明中的链接进入你的个人资料页面。或者，你可以单击导航栏右上角下拉菜单中的“Profile”链接，如图 4-15 所示。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig15_HTML.jpg](img/464323_1_En_4_Fig15_HTML.jpg)

图 4-15：“Getting Started”页面

在你的个人资料页面上，搜索“sample”。这将返回你克隆的所有示例项目的列表。单击“sample-netcore”左侧的灰色切换开关，以允许 Travis CI 与该仓库集成（图 4-16）。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig16_HTML.jpg](img/464323_1_En_4_Fig16_HTML.jpg)

图 4-16：将 .NET Core 示例仓库添加到 Travis CI

现在，单击切换开关右侧的“Settings”按钮，导航到此仓库的设置页面。在我们开始第一次构建之前，需要告诉 Travis CI 要将哪些环境变量传递给我们的容器（图 4-17）。这些值应与你在本地运行管道时使用的值相同：`DOCKER_USERNAME`、`DOCKER_PASSWORD` 和 `GITHUB_URL`。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig17_HTML.jpg](img/464323_1_En_4_Fig17_HTML.jpg)

图 4-17：向构建中添加环境变量

### 警告

确保将 `DOCKER_PASSWORD` 环境变量的“Display value in build log”开关切换到“OFF”位置。你不希望你的密码显示在构建日志中！

现在一切就绪，我们可以开始第一次构建了！单击页面右上角的“More options”按钮，然后从下拉菜单中选择“Trigger build”（图 4-18）。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig18_HTML.jpg](img/464323_1_En_4_Fig18_HTML.jpg)

图 4-18：触发第一次构建

系统会提示你选择一个分支，并添加自定义提交消息和自定义配置。本质上，Travis CI 是在*模拟*一次对你的 Git 仓库的提交；实际上并没有推送任何内容。这实际上是一个非常实用的功能，尤其是在你刚开始的时候！它允许你快速测试配置文件的更改，而无需一遍又一遍地经历“修改、提交、推送”循环。现在，只需单击底部的“Trigger custom build”按钮即可（图 4-19）。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig19_HTML.jpg](img/464323_1_En_4_Fig19_HTML.jpg)

图 4-19：触发自定义构建



## 注意

有关此功能的更多信息，请查看发布此功能的博文：[`https://blog.travis-ci.com/2017-08-24-trigger-custom-build`](https://blog.travis-ci.com/2017-08-24-trigger-custom-build)。

你会被重定向到一个页面，该页面会展示你的第一个构建详细且实时的状态（图 4-20）。如果向下滚动查看底部的日志，你会发现一些熟悉的消息！应用正像你在本地运行流水线时一样被克隆、构建、测试和归档！

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig20_HTML.jpg](img/464323_1_En_4_Fig20_HTML.jpg)

**图 4-20** – 在 Travis CI 中运行流水线

### Travis CI 配置文件概览

那么 Travis 是如何知道如何运行我们的流水线的呢？它使用的是位于 Git 仓库根目录下的 `.travis.yml` 文件。让我们来看看里面的内容！

```
services:
- docker
before_script:
- |
docker run -it -d \
-v /var/run/docker.sock:/var/run/docker.sock \
-e DOCKER_USERNAME=${DOCKER_USERNAME} \
-e DOCKER_PASSWORD=${DOCKER_PASSWORD} \
-e GITHUB_URL=${GITHUB_URL} \
--name netcore-pipeline \
edwardsdl/netcore-pipeline:latest
script:
- docker exec netcore-pipeline /stages/01_clone.sh
- docker exec netcore-pipeline /stages/02_build.sh
- docker exec netcore-pipeline /stages/03_test.sh
- docker exec netcore-pipeline /stages/04_archive.sh
```

**清单 4-13** – Travis CI 配置文件

原来这个配置文件看起来和我们之前的 `00_run.sh` 脚本非常相似。这是有意为之！这种架构的一个主要优点是，你可以在不同的 CI 平台之间轻松迁移。

`services` 部分描述了你的构建所需的任何自定义服务——比如 MongoDB、Memcached 或 RabbitMQ。Travis CI 会将这些服务包含在你的构建环境中。在我们的例子中，我们要求安装 Docker。

`before_script` 部分允许我们在构建*真正*开始之前运行任何临时的命令。我们将用它来拉取并运行最新版本的 `netcore-pipeline` Docker 镜像。就像我们在本地运行时一样，我们挂载 Docker 套接字，并将 `DOCKER_USERNAME`、`DOCKER_PASSWORD` 和 `GITHUB_URL` 环境变量传递给容器。

## 注意

你可能注意到我们的 `docker run` 命令前面有一个竖线（`|`）。这被称为*字面块标量风格*，它允许我们的命令跨越多行。如果你对形式语言语法感兴趣，可以查阅 YAML 规范：[`http://yaml.org/spec/1.2/spec.html#id2795688`](http://yaml.org/spec/1.2/spec.html#id2795688)。

`script` 部分是我们指示 Travis CI 运行容器中包含的各阶段的区域。从 `01_clone.sh` 开始，我们依次运行每个脚本直到完成。如果任何阶段失败，Travis 将停止执行并将该构建标记为失败。

## 注意

有关配置 Travis CI 构建的更多信息，请访问：[`https://docs.travis-ci.com/user/customizing-the-build/`](https://docs.travis-ci.com/user/customizing-the-build/)。

### 在 CircleCI 中运行流水线

组织从一个 CI/CD 平台迁移到另一个平台的情况并不少见。即使是升级版本也可能是一项艰巨的任务。在本节中，我们将了解将流水线从 Travis CI 迁移到 CircleCI 需要做些什么。

CircleCI 是世界上最流行的 CI/CD 平台之一。与 Travis CI 一样，CircleCI 托管在云端，提供免费账户，并且*非常*容易上手和运行。除此之外，它可能甚至比 Travis CI 更适合我们的流水线，因为它本身就是为容器化流水线而设计的！

#### 创建 CircleCI 账户

### 提示

有关 CircleCI 入门的更多信息，请访问 2.0 文档页面：[`https://circleci.com/docs/2.0/`](https://circleci.com/docs/2.0/)。

本部分将指导你完成创建账户的过程。这个过程相当直接，与 Travis CI 非常相似。如果你有使用 CircleCI 的经验，或者确信不需要帮助，可以随意跳到下一节。

首先，打开浏览器并导航至 [`https://circleci.com`](https://circleci.com)。在右上角，点击标有“Sign Up”的按钮（图 4-21）。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig21_HTML.jpg](img/464323_1_En_4_Fig21_HTML.jpg)

**图 4-21** – CircleCI 主页

CircleCI 会要求你决定使用 GitHub 还是 BitBucket 进行注册（图 4-22）。我们将使用 GitHub；但如果你想使用 BitBucket，跟随教程应该也很容易，因为过程几乎相同。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig22_HTML.jpg](img/464323_1_En_4_Fig22_HTML.jpg)

**图 4-22** – 注册 CircleCI

如果出现提示，请输入你的 GitHub 用户名和密码（图 4-23）。如果你已经登录 GitHub，则不会再次被要求输入。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig23_HTML.jpg](img/464323_1_En_4_Fig23_HTML.jpg)

**图 4-23** – 使用 GitHub 注册

接下来，CircleCI 将请求访问你的电子邮件地址以及对你仓库的读取权限（图 4-24）。与 Travis CI 类似，这些信息将用于帮助设置你的项目，并在你的构建失败时通知你。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig24_HTML.jpg](img/464323_1_En_4_Fig24_HTML.jpg)

**图 4-24** – 授权 CircleCI 访问 GitHub 仓库

#### 创建新的 CircleCI 项目

创建账户后，你会被发送到你的仪表盘。这是你查看所有构建最新信息的地方。但是，目前你还没有任何项目。所以你不会看到构建信息，而是看到一个欢迎你使用该平台并指引你添加新项目的页面（图 4-25）。这听起来是个好主意！

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig25_HTML.jpg](img/464323_1_En_4_Fig25_HTML.jpg)

**图 4-25** – 构建界面

首先，点击页面中央的蓝色“Add projects”按钮。这将带你进入你的 GitHub 或 BitBucket 账户中的仓库列表。

在仓库列表中，找到你创建的示例 .NET Core 仓库的分支，然后点击“Set Up Project”按钮（图 4-26）。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig26_HTML.jpg](img/464323_1_En_4_Fig26_HTML.jpg)

**图 4-26** – 添加新项目



### 提示

请确保勾选了“显示复刻”复选框，否则你的仓库将不会出现在列表中。

在“添加项目”页面中，选择 Linux 作为操作系统，并在“语言”部分选择“其他”（图 4-27）。CircleCI 默认具备智能构建和测试使用一些流行技术编写的项目的能力。虽然这是一项出色的功能，但我们在此示例应用以及其他示例应用中都不会使用它。我们所有的项目都包含一个配置文件，用于精确告诉 CircleCI 需要执行哪些命令。稍后我们将详细查看这个文件。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig27_HTML.jpg](img/464323_1_En_4_Fig27_HTML.jpg)

图 4-27  
设置示例 .NET Core 项目

配置完项目后，点击“开始构建”按钮来创建 CircleCI 项目并启动构建。

启动构建后，你将进入一个新页面，其中显示构建的状态（图 4-28）。构建首先会拉取我们的流水线镜像，在此例中为 `edwardsdl/netcore-pipeline:latest`，然后开始执行示例项目 `config.yml` 文件中的指令。然而，构建几乎立刻就会失败！检查“克隆”部分的输出，问题显而易见：`stages/01_clone.sh: line 6: GITHUB_URL: parameter null or not set`。我们从未设置过 `GITHUB_URL` 环境变量！

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig28_HTML.jpg](img/464323_1_En_4_Fig28_HTML.jpg)

图 4-28  
示例 .NET Core 项目的首次构建

要解决此问题，你需要导航到项目的构建设置，并设置几个环境变量（图 4-29）。点击右上角的齿轮形状图标按钮，进入设置页面。然后点击“构建设置”部分下的“环境变量”链接（图 4-30）。接着，使用“添加变量”按钮添加三个新的环境变量：`GITHUB_URL`、`DOCKER_USERNAME` 和 `DOCKER_PASSWORD`。与 Travis CI 不同，此处设置的值不能以纯文本形式暴露。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig30_HTML.jpg](img/464323_1_En_4_Fig30_HTML.jpg)

图 4-30  
添加环境变量

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig29_HTML.jpg](img/464323_1_En_4_Fig29_HTML.jpg)

图 4-29  
CircleCI 中的项目页面

现在我们已经设置了环境变量，点击左侧导航栏顶部的“构建”按钮，返回构建列表。你应该能看到一行摘要，概述了我们失败的构建（图 4-31）。找到该行上的“重建”链接并点击它。

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig31_HTML.jpg](img/464323_1_En_4_Fig31_HTML.jpg)

图 4-31  
重建项目

点击“重建”链接后，你将返回构建详情页面（图 4-32）。这次构建应该会成功完成！如果你检查构建操作列表，输出应该看起来很熟悉。所有阶段都已列出，输出与我们在本地运行流水线时看到的一致！

![../images/464323_1_En_4_Chapter/464323_1_En_4_Fig32_HTML.jpg](img/464323_1_En_4_Fig32_HTML.jpg)

图 4-32  
再次运行任务

### 了解 CircleCI 配置文件

那么，CircleCI 是如何知道如何执行我们的阶段的呢？查看其中一个示例项目，你会发现一个名为 `.circleci` 的隐藏目录。在这个目录中，你会找到一个名为 `config.yml` 的文件。这就是 CircleCI 的配置文件，它告诉 CircleCI 所需的一切信息。在示例 .NET Core 应用中，这个 YAML 文件如下所示：

```
version: 2
jobs:
build:
docker:
- image: edwardsdl/netcore-pipeline:latest
steps:
- setup_remote_docker:
docker_layer_caching: true
- run:
name: Clone
command: /stages/01_clone.sh
- run:
name: Build
command: /stages/02_build.sh
- run:
name: Test
command: /stages/03_test.sh
- run:
name: Archive
command: /stages/04_archive.sh
清单 4-14
sample-netcore 的 config.yml 文件
```

该文件首先指定了执行流水线步骤时要使用的 Docker 镜像。这些步骤在接下来的部分定义。其中大部分内容应该很熟悉——首先运行克隆阶段，然后是构建、测试和归档阶段。不过，`setup_remote_docker` 步骤是新增的。这使我们能够在容器内运行 Docker 命令。

### 说明

你可以在 [`https://circleci.com/docs/2.0/configuration-reference/`](https://circleci.com/docs/2.0/configuration-reference/) 找到关于 CircleCI 的 `config.yml` 文件的更多信息。

## 概述

在本章中，我们深入探讨了构建一个简单但功能完备的通用流水线所需的所有组件。我们给出了几个关键流水线阶段的示例：克隆、构建、测试、归档和部署。然后，我们查看了用于创建构建环境的 Dockerfile。

接着，我们将所有内容整合在一起，并使用我们的流水线在本地机器上构建和部署了几个示例应用。更进一步，我们向您展示了将流水线从本地机器迁移到 Travis CI，再迁移到 CircleCI 是多么容易。

在下一章中，我们将介绍更高级的主题，并展示如何解决在实际应用中经常出现的一些问题。

