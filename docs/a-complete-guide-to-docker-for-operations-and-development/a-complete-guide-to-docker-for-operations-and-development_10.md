# 9. 微服务

在本章中，我们将了解 Docker 是如何推动微服务架构超越单体架构的。我们将讨论容器化应用的路线图，以及如何从单体架构切换到微服务架构。该路线图是通用的，与所使用的编程语言无关。为了说明这一点，我们将提供三种不同编程语言的示例。

因此，本章将涵盖以下主题：

- 微服务与单体架构对比
- 应用容器化的过程
- Python 示例
- Java 示例
- Visual Studio 链接

## 微服务与单体架构

单体应用通常由三个组件组成：客户端代码、服务端代码和数据库，如图 9-1 所示。某些系统使用数据访问对象（DAO）作为数据库的抽象接口。因此，当需要进行任何修改，哪怕是像更改某个应用页面上的字体颜色这样简单的操作，开发人员也必须停止服务进行维护，编辑代码，重新编译整个应用，然后重新启动。

![](img/519734_1_En_9_Fig1_HTML.png)

图 9-1. 单体架构与微服务架构对比

另一方面，微服务应用更加健壮和敏捷。顾名思义，它依赖于将应用拆分为多个小型服务。编辑这些服务无需停止应用，可以在运行时动态完成，从而实现零停机。此外，同一个服务可以同时被多个应用使用。数据库不再是中心化的，而是根据应用的数据库表进行划分。

让我们通过一个例子来说明这两种架构的区别。假设我们想设计一个人力资源系统。在单体架构中，所有代码相互关联，如图 9-2 所示，编辑起来非常复杂。而在微服务架构中，每个模块都是独立且轻量的，并且每个服务可以独立于应用的其他部分进行编辑。

![](img/519734_1_En_9_Fig2_HTML.png)

图 9-2. 单体架构与微服务架构下的人力资源系统

## 应用容器化的过程

从单体架构切换到微服务架构充满挑战；然而，为了更新过时的系统并能够使用 Docker 进行部署，这又是非常必要的。使用 Docker 的优势在于，你可以将服务与其依赖项一起封装，将其作为镜像推送到仓库，然后进行部署。第一步是分析你的应用代码以找到各个模块及其依赖项和需求。第二步是独立地拆分模块代码，并为每个服务编写一个 `Dockerfile`，以确保其正确运行。第三步是使用 `docker image build` 命令构建 `Dockerfile`。第四步是，如果你的应用包含多个服务，则为你的编排器编写一个 YAML 文件。第五步是将你的镜像推送到仓库。最后一步是将应用作为容器部署；如果容器有多个副本，则将其作为服务运行；如果有多个服务，则将其作为堆栈部署。

总结一下，将遗留应用容器化的步骤：

1. 从应用代码开始，对其进行分析。
2. 创建一个 `Dockerfile` 来描述应用、其依赖项以及如何运行它。
3. 使用 `docker image build` 命令构建 `Dockerfile`。
4. 如果只有一个容器，则无需编写 YAML 文件。但是，如果有多个服务，每个服务都有一个文件夹和一个 `Dockerfile`，那么我们应该编写一个 YAML 文件来编排它们。
5. 将一个或多个镜像推送到镜像仓库。
6. 将应用作为容器/服务/堆栈进行部署。

在接下来的章节中，我们将使用不同的语言逐步实践之前的步骤，以证明语言在容器化过程中并不重要。



## Python 示例

在本示例中，假设我们有一个简单的 Python 程序，用于将千克转换为磅，如代码清单 9-1 所示。我们计划将此应用转换为 Web 应用并进行容器化。

```python
kg=int(input())
print(pound_converter(kg))
def pound_converter(kg):
pounds = float(kg) * 2.2
pounds = round(pounds, 3)
return str(pounds)
```

第一步是分析代码正确运行所需的条件和依赖项。在此例中，我们需要使用 `Flask` 将其转换为 Web 应用。因此，这将是我们需要安装的依赖项。编写 `requirements.txt` 文件，如代码清单 9-2 所示。

```
FLASK
```

第二步是编写 `Dockerfile` 文件，如代码清单 9-3 所示。基础镜像将使用 `python`，设置并添加工作目录，并将主机地址设置为 `0.0.0.0`，以便能够从互联网访问，而不受本地主机的限制。然后安装我们在 `requirements` 文件中编写的库和依赖项。暴露容器端口，最后通过 `CMD` 命令传递运行应用的参数。此应用将只有一个 Web 界面，后端不含数据库。

```dockerfile
### 使用官方 Python 运行时作为父镜像
FROM python
### 将工作目录设置为 /app
WORKDIR /app
Add . /app
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
EXPOSE 5000
COPY . .
CMD ["flask", "run"]
```

此 `Dockerfile` 是为在 Windows Server 2016 上运行而编写的。如果要在 Linux 上运行，则会存在一些差异。在 Linux 中，我们可以使用 `python:slim` 版本，因为它是基于 Linux 的镜像，体积更小。但如果我们尝试在 Windows 上快速运行此 Python 镜像，Docker 守护进程将给出清单错误，如图 9-3 所示。

现在，我们需要将 Python 应用代码改为 Web 应用，并导入 `Flask`，如代码清单 9-4 所示，并将其保存为 `app.py`。

```python
from flask import Flask
from flask import request
app = Flask(__name__)
@app.route("/")
def index():
kg= request.args.get("kg", "")
if kg:
pounds= pounds_from(kg)
else:
pounds= ""
return (
"""

"""
+ "pounds= "+ pounds
)
def pounds_from(kg):
pounds= float(kg) * 2.2
pounds= round(pounds, 3)
return str(pounds)
if __name__ == "__main__":
app.run(host="0.0.0.0", port=5000, debug=True)
```

现在，我们有了三个文件：`requirements.txt`、`Dockerfile` 和 `app.py`。下一步是构建 `Dockerfile` 并使用 `docker build -t kgpoundconverter .` 命令运行它，如图 9-4 所示。

使用 `docker run --rm -p 4000:5000 --name test kgpoundconverter` 命令运行应用，如图 9-5 所示。

在图 9-5 中，Docker 守护进程为运行中的容器生成了 IP 地址。复制该地址并粘贴到浏览器中以测试应用。如果您使用的是 MacOS 和 Linux，请打开 `localhost:4000` 进行测试。输入任意千克重量并点击提交。应用会将其转换为磅，如图 9-6 所示。

请记住，如果您尝试将主机设置为 `localhost` 或 `127.0.0.1` 而不是 `0.0.0.0`，并且在 Windows 机器（而非 Linux）上进行测试，那么 `localhost` 将无法解析，如图 9-7 所示，尽管容器在后台正常运行。请尝试使用 `docker container ls` 或 `docker ps` 命令检查。

再次强调，Windows 和 Linux 在网络方面存在一些差异：

*   没有桥接网络。
*   `localhost` 必须被显式发布。

如果您尝试运行 `docker network ls` 命令，输出内容如图 9-8 所示。

如果您以后台守护进程的方式运行容器，将不会像图 9-5 那样显示 IP 地址。您可以通过 `docker inspect test` 命令检查容器的 IP 地址。在 Networks 部分，会显示 IP 地址，如图 9-9 所示。

## Java 示例

如前所述，编程语言不是问题。然而，根据我自 2017 年以来教授 *面向开发者的 Docker 企业版* 课程的经验，开发人员更倾向于使用他们熟悉的语言来查看示例。您可以用 Java 编写千克到磅的转换器，替换上一个示例中的 `app.py` 文件，并用 Java 重新运行。请注意，`Java` 基础镜像已弃用。它仍然可以工作，但最好在 `Dockerfile` 中使用 `openjdk` 作为基础镜像。

要尝试 Java 中更高级的、包含 `docker-compose` 文件的示例，请尝试以下示例：`dockersamples/javarr-demo`，这是一个公共存档。链接是 [`https://github.com/dockersamples/javaee-demo`](https://github.com/dockersamples/javaee-demo)。此示例需要 Linux 机器，因此我们将在虚拟机（例如第 6 章创建的虚拟机）上运行它。

首先，我们需要使用 `docker-machine ssh <machine name, e.g. again>` 命令 SSH 连接到虚拟机。要克隆代码，请使用 `git clone https://github.com/dockersamples/javaee-demo.git`。列出文件夹内容并打开 `javaee-demo` 文件夹，如图 9-10 所示。

使用 `cat docker-stack.yml` 命令查看堆栈 YML 文件，如图 9-11 所示。

图 9-11 显示该应用有两个服务：`movieplex7` 和 `react-client`。第一个服务使用 `movieplex7-tomee` 镜像，第二个服务使用 `react-client` 镜像。复制代码，转到 UCP，点击创建堆栈，然后粘贴代码。UCP 将下载镜像并为我们创建服务，如图 9-12 所示。

点击检查服务，复制 IP 地址，并将其粘贴到浏览器中，如图 9-13 所示。您也可以使用 `CURL` 命令进行检查。

要验证 Tomcat 是否安装正确，请在浏览器中输入 `http://<VM IP address>:8080`，如图 9-14 所示。

## .NET 示例

如果您感兴趣，请遵循以下教程：

[`www.youtube.com/watch?v=a8Z3MncihLg`](http://www.youtube.com/watch%253Fv%253Da8Z3MncihLg)



### .NET 工具的其他资源

- [`https://docs.docker.com/engine/examples/dotnetcore/`](https://docs.docker.com/engine/examples/dotnetcore/)
- [`https://docs.microsoft.com/en-us/dotnet/core/docker/docker-basics-dotnet-core`](https://docs.microsoft.com/en-us/dotnet/core/docker/docker-basics-dotnet-core)
- [`https://developercommunity.visualstudio.com/content/problem/313297/visual-studio-not-creating-docker-compose-project.html`](https://developercommunity.visualstudio.com/content/problem/313297/visual-studio-not-creating-docker-compose-project.html)
- [`https://docs.microsoft.com/en-us/dotnet/standard/containerized-lifecycle-architecture/design-develop-containerized-apps/visual-studio-tools-for-docker`](https://docs.microsoft.com/en-us/dotnet/standard/containerized-lifecycle-architecture/design-develop-containerized-apps/visual-studio-tools-for-docker)
- [`https://github.com/dotnet-architecture/eShopModernizing/wiki/02.-How-to-containerize-the-.NET-Framework-web-apps-with-Windows-Containers-and-Docker`](https://github.com/dotnet-architecture/eShopModernizing/wiki/02.-How-to-containerize-the-.NET-Framework-web-apps-with-Windows-Containers-and-Docker)
- Docker 参考架构 – 使用 Docker EE 的最佳开发流水线实践： [`https://success.docker.com/article/dev-pipeline`](https://success.docker.com/article/dev-pipeline)

### 电子书

- [`https://blogs.msdn.microsoft.com/cesardelatorre/2017/05/10/free-ebookguide-on-net-microservices-architecture-for-containerized-net-applications/`](https://blogs.msdn.microsoft.com/cesardelatorre/2017/05/10/free-ebookguide-on-net-microservices-architecture-for-containerized-net-applications/)

## 其他示例

- [`https://github.com/docker/labs`](https://github.com/docker/labs)
- [`https://github.com/dockersamples`](https://github.com/dockersamples)
- [`https://runnable.com/docker/java/dockerize-your-java-application`](https://runnable.com/docker/java/dockerize-your-java-application)
- [`https://github.com/docker/labs/blob/master/developer-tools/java/chapters/ch03-build-image.adoc`](https://github.com/docker/labs/blob/master/developer-tools/java/chapters/ch03-build-image.adoc)
- [`https://alexandrnikitin.github.io/blog/running-java-inside-windows-container-on-windows-server/`](https://alexandrnikitin.github.io/blog/running-java-inside-windows-container-on-windows-server/)
- [`www.atlassian.com/blog/git/deploy-java-apps-with-docker-awesome`](http://www.atlassian.com/blog/git/deploy-java-apps-with-docker-awesome)
- [`https://docs.docker.com/engine/swarm/secrets/#simple-example-use-secrets-in-a-windows-service`](https://docs.docker.com/engine/swarm/secrets/#simple-example-use-secrets-in-a-windows-service)

## 本章小结

本章内容不包含在 DCA 考试范围内。然而，理解单体架构与微服务架构是 Docker 的基础，也是大家将应用程序容器化的主要原因。本章演示了如何实现这一过程。根据我的经验，我的学生和客户经常会问到本章中列出的语言相关示例。

