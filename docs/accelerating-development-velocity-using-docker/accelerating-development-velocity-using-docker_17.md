# 6. Docker Compose

> *“组合：将各个部分或元素结合起来形成一个整体的行为。”*  
> *[Dictionary.​com](http://dictionary.com), 词条“composition,” [`www.dictionary.com/browse/composition`](http://www.dictionary.com/browse/composition)，访问于 2018 年 10 月 2 日。*

在上一章中，我们学习了 Dockerfile 和 Docker 镜像，如何构建镜像，以及如何在 Docker 容器中运行它们。但如果你思考一下实际的日常工作流程，它们很少会只发生在单一服务上。一个工作流程通常是多个服务或微服务组合而成的。因此，为了让一个应用在 Docker 上端到端地运行，你必须以某种方式链接多个运行不同服务的 Docker 容器，使得它们能够相互通信。

在本章中，你将看到我们如何高效地同时启动并运行多个承载不同服务的 Docker 容器，以便使用 Docker 来启动并运行一个端到端的应用程序。



## 什么是 Docker Compose

在前面的章节中，你已经看到了在 Docker 容器中运行服务的优势。这些优势包括一致的环境变量、依赖隔离，以及能够对这些服务进行持续部署。

如今，大多数软件应用程序都由多个相互通信的服务组成。为了让这类应用程序正常运行，你需要将多个 Docker 容器相互连接，并使它们能够同时在生产环境的 Docker 中运行。接下来，让我们看看如何连接多个 Docker 容器。

`Docker Compose` 是用于运行多容器 Docker 应用程序的工具。本质上，它是一个 YAML 文件，可以被看作是多个 `Dockerfile` 容器运行的命令组合到一个文件中。这个 Docker Compose YAML 文件包含了多个服务的配置。然后，通过一条命令，你就可以让所有服务同时启动并在 Docker 容器中运行。

你还可以对这些服务进行配置，使它们能够相互通信。

因此，`Docker Compose` 要求你完成以下三件事：

1.  在 `Dockerfile` 中定义运行容器的配置。
2.  创建一个 Docker Compose YAML 文件，其中包含你想要启动和运行的所有服务的配置。
3.  运行命令 `docker-compose up`，该命令会执行 YAML 文件并启动你的整个应用程序。

`Docker Compose` 可用于创建这种微服务架构并连接各容器，也可用于单个服务。此外，`Docker Compose` 还可以构建镜像、扩缩容器以及重新运行已停止的容器。所有这些功能都是 Docker 的一部分。`docker-compose` 只是容器 `run` 命令的一个更高级抽象。你可以使用纯 Docker 命令完成在 Compose 文件中能做的所有事情，只是这样做需要更多内存，并且执行所有额外命令、连接到网络等会耗费更多精力。`docker-compose` 有助于简化这个过程。

让我们看一个示例 Docker Compose YAML 文件，如下所示：

```
version: '3'
services:
myapp:
build: .
ports:
- "5001:8887"
command: "bash scripts/local_test_server.sh"
container_name: myApp
volumes:
- "/home/{{USER}}/code/services/myApp:/var/src/myApp"
- "/var/serverset:/var/serverset"
- "/var/config:/var/config"
environment:
- HEAP_SIZE=4G
- CLASSPATH=/code/services/myApp-0.1-SNAPSHOT
redis:
image: "redis:alpine"
ports:
- "5001:9020"
command: "bash scripts/run_in_container.sh"
container_name: redis
volumes:
- "/home/{{USER}}/code/redis:/var/src/redis"
- "/var/serverset:/var/serverset"
- "/var/config:/var/config"
environment:
- HEAP_SIZE=4G
networks:
default:
driver: my-driver-1
```

在这个示例中，Docker Compose YAML 文件包含了两个服务的配置，即 myApp 和 Redis，其中 myApp 是一个应用程序服务，Redis 是一个数据库。让我们看看 YAML 文件中一些字段的含义。首先，Docker Compose YAML 文件告诉 Docker 为服务（myApp 和 Redis）构建镜像。`build` 指令要求查找 `myApp` 文件夹中的 `Dockerfile-dev` 文件。

你也可以不使用 `build` 键，而是指定镜像。如果使用 `image`，则指定镜像名称。这将会拉取指定的镜像。

接着，`ports` 指令表示将宿主机的 `5001` 端口映射到 service1 Docker 容器的 `8887` 端口。

`command` 指令指定了为了启动和运行服务而首先执行的命令。

`container_name` 很好理解。它指定了 myApp 将在其中运行的 Docker 容器的名称。这用于标识哪些服务在哪个 Docker 容器内运行。然而，大多数 Compose 文件并不定义容器名称。名称必须是唯一的。一旦指定了名称，你就失去了扩展服务所用副本数量的能力。当 `docker-compose` 工具在没有指定名称的情况下启动容器时，生成的名称有助于标识服务。

`volumes` 指令允许你将宿主机上的某些文件和文件夹映射到 Docker 容器。例如，`/home/{{USER}}/code/services/service1:/var/src/myApp` 表示将文件夹 `code/services/service1` 映射到 Docker 容器中的文件夹 `var/src/myApp`。这条命令在 Docker 容器内进行调试时非常有用，这样你可以使用宿主机上存在的文件。

`environment` 指令主要用于配置服务的环境变量。

`networks` 键允许你定义一个每个服务想要连接的网络。你也可以指定一个可用于整个应用程序的默认网络。如果存在你想要容器加入的现有网络，可以使用 `external` 选项。

除了上述示例 Docker Compose YAML 文件中的指令外，你还可以使用 `deploy` 来指定部署规范，例如副本数量、资源、这些资源上的 CPU 和内存限制、重启策略等。`deploy` 键仅在部署到 Swarm 时适用。我们将在后续章节中更详细地介绍这一点。

接下来，让我们看看如何在你的机器上安装 Docker Compose。

## 安装 Docker Compose

Docker Compose 依赖于 Docker 引擎，因此在安装 Compose 之前，请确保你的机器上已经安装了 Docker。

Docker Desktop 工具包含了 `docker-compose` 工具。

要为 Mac 系统获取 Docker，请参考第 4 章的“安装 Docker”一节。对于较旧的机器，你可以获取 Docker Toolbox。Docker Toolbox 帮助你快速在 Mac 或 Windows 机器上设置和安装 Docker 环境。Docker Toolbox 包含 `docker-machine`、`docker`、`docker-compose`、Docker GUI 和 Docker CLI。

除非你通过 Docker Desktop 安装了 Docker Compose 工具，否则可以通过两种方式卸载 Docker Compose。在这种情况下，你必须卸载 Docker Desktop。

使用 `curl` 安装 Docker Compose 快速且简单。如果你通过 `curl` 安装了它，可以使用以下命令卸载它：

```
sudo rm /usr/local/bin/docker-compose
```

如果你通过 `pip` 安装了 Docker Compose，可以使用以下命令卸载它：

```
pip uninstall docker-compose
```

## 使用方法

让我们看一些基本的 Docker Compose 命令。

### docker-compose up

在使用 Docker Compose 时，需要记住的主要命令是 `docker-compose up`。此命令会根据你在 Docker Compose YAML 文件中指定的配置启动你所有的服务。

用法：

```
up [options] [--scale SERVICE=NUM...] [SERVICE...]
```

你可以将此命令与多个选项一起使用，例如：

* `-d` 或 `--detach`：允许你在分离模式下运行 Docker Compose，这意味着在后台运行容器。
* `--quiet-pull`：拉取镜像时不打印进度信息。
* `--no-deps`：指示系统不启动链接的服务。
* `--build`：在启动容器之前构建镜像。
* `--remove-orphans`：移除未在此 `docker-compose` YAML 文件中指定的所有其他容器。

### docker-compose build

此命令允许你构建 YAML 文件中定义的所有服务，之后所有构建的镜像都会被打上镜像名称的标签。如果你更改了服务的 Dockerfile，请确保再次运行 `docker-compose build` 以构建新的镜像。

用法：

```
build [options] [--build-arg key=val...] [SERVICE...]
```

与此命令一起使用的一些选项包括：

* `--compress`：使用 gzip 压缩构建。
* `--force-rm`：始终移除中间容器。
* `--no-cache`：构建镜像时禁用缓存。
* `--pull`：如果存在，拉取较新版本的镜像。



### `docker-compose config`

创建 Docker Compose 配置文件后，对其进行验证是个好主意。此命令可用于此目的。

用法：

```
config [options]
```

与此命令配合使用的一些选项包括：

*   `-q`, `--quiet`：静默验证，不打印任何内容。
*   `--services`：打印服务名称，每行一个。
*   `--volumes`：打印卷名称，每行一个。

### `docker-compose kill`

此命令通过发送 `SIGKILL` 信号强制停止所有正在运行的命令。

用法：

```
kill [options] [SERVICE...]
```

### `docker-compose restart`

此命令重新启动所有以前停止或当前正在运行的服务。

用法：

```
restart [options] [SERVICE...]
```

您可以在此命令中使用 `timeout` 选项，使用 `-t` 或 `--timeout`。

### `docker-compose ps`

此命令列出所有已成功启动的容器。

用法：

```
ps [options] [SERVICE...]
```

### `docker-compose logs`

此命令输出所有服务的日志。

用法：

```
logs [options] [SERVICE...]
```

与此命令配合使用的一些选项包括：

*   `-f`, `--follow`：跟踪日志输出。
*   `-t`, `--timestamps`：显示时间戳。
*   `--tail="all"`：要显示的每个 Docker 容器日志末尾的行数。

### `docker-compose start`

此命令启动所有服务的现有容器。

用法：

```
start [SERVICE...]
```

### `docker-compose stop`

此命令停止正在运行的容器，但不会删除它们。您可以使用 `docker-compose start` 重新启动容器。

用法：

```
stop [options] [SERVICE...]
```

### `docker-compose pause`

此命令暂停正在运行的服务。可以使用 `docker-compose unpause` 取消暂停。

用法：

```
pause [SERVICE...]
```

### `docker-compose run`

此命令为命令中指定的特定服务运行一次命令。

用法：

```
run [options] [-v VOLUME...] [-p PORT...] [-e KEY=VAL...] SERVICE [COMMAND] [ARGS...]
```

例如，`docker-compose run service1 bash` 会启动 `service1` 服务并运行 `bash` 作为其命令。

您可以与此命令一起使用的一些选项包括：

*   `-d`, `--detach`：在后台运行容器。
*   `--name NAME`：为容器指定一个名称。
*   `--entrypoint CMD`：覆盖该镜像的给定入口点。
*   `-e KEY=VAL`：设置一个名为 `KEY` 的环境变量，并将其值设为 `VAL`。
*   `-u`, `--user`：以指定用户身份运行。
*   `--rm`：运行结束后删除容器。

当您运行 `docker-compose run` 时，与 `run` 一起使用的命令会使用选项中指定的配置启动新的 Docker 容器。需要注意的是，与 `run` 命令一起传递的命令会覆盖 Docker Compose YAML 文件中的配置。另一个需要注意的是，`docker-compose run` 命令会创建或使用 Docker Compose YAML 文件中指定的任何端口，以避免端口冲突。如果您想指定一个端口，可以在 `docker-compose run` 命令中使用 `--service-ports` 标志。

现在我们已经了解了一些基本的 `docker-compose` 用法，让我们看看 Docker Compose 幕后真正发生的事情。

## 幕后与示例

在前面的章节中，您看到了如何将一个 Dockerfile 构建成一个 Docker 镜像。类似地，一个 Docker Compose YAML 文件也可以构建成一堆镜像。这堆镜像也被称为分布式应用程序包（DAB）。

Docker 堆栈和 Docker 包是 Docker 和 Docker Compose 中的功能。

创建 Docker 包的最简单方法是通过 Docker Compose。使用 `docker-compose bundle` 可以构建 YAML 文件中所有服务的镜像并创建一个包。为了部署这个包，您必须创建一个 Docker 堆栈。这可以通过 `docker deploy` 完成。您可以使用 `docker stack` 命令来管理这个堆栈。

接下来，让我们通过一个简单的 `docker-compose` 示例来实际操作一下，在这个示例中我们将链接两个服务。

作为第一步，让我们创建一个名为 `test` 的目录，然后进入该目录。

```
kinnaryjangla@dev-abc:~/code$ mkdir test
kinnaryjangla@dev-abc:~/code$ cd test
kinnaryjangla@dev-abc:~/code/test$
```

接下来，在 `test` 目录中创建一个名为 `myapp.py` 的文件，并将以下内容粘贴进去：

```
import time
import redis
from flask import Flask
app = Flask(__name__)
cache = redis.Redis(host='redis', port=6379)
def get_page_count():
retries = 3
while True:
try:
return cache.incr('hits')
except redis.exceptions.ConnectionError as exc:
if retries == 0:
raise exc
retries -= 1
time.sleep(0.5)
@app.route('/')
def helloWorld():
count = get_page_count()
return 'Hello World! You have been here {} times.\n'.format(count)
if __name__ == "__main__":
app.run(host="0.0.0.0", debug=True)
```

在此示例中，`redis` 指的是 Redis Docker 容器，我们使用了 Redis 的默认端口 6379。

请注意，Flask 和 Redis 是这个文件的依赖项。因此，接下来，在 `test` 目录中创建一个 `requirements.txt` 文件，并粘贴以下内容：

```
flask
redis
```

作为下一步，让我们为此服务创建一个 Dockerfile。在您的 `test` 项目目录中创建一个名为 `Dockerfile` 的文件，并粘贴以下内容：

```
FROM python:3.4-alpine
WORKDIR /code
ADD . /code
RUN pip install -r requirements.txt
CMD ["python", "myapp.py"]
```

让我们看看此 Dockerfile 中每条指令的含义。`FROM` 指令从 Docker 注册表中拉取 alpine 镜像并构建镜像。接着，`ADD` 指令表示将当前目录 `.` 添加到镜像中的 `/code` 目录。`WORKDIR` 命令将容器中的工作目录设置为 `/code`。`RUN` 指令安装 Python 依赖项，即 `requirements.txt` 文件中定义的 Flask 和 Redis。`CMD` 指令随后将 Docker 容器的默认命令设置为 `python myapp.py`。

现在我们已经为服务创建好了 Dockerfile，让我们启动一个 Redis 服务，以便我们的应用程序可以与之通信，该服务会从 Docker 注册表中拉取现有的 Redis 镜像。在实践中，这可以替换为我们之前创建的另一个类似的服务。

让我们在 `test` 项目目录中创建一个名为 `docker-compose.yml` 的文件。然后粘贴以下内容：

```
version: '3'
services:
myapp:
build: .
ports:
- "5000:5000"
redis:
image: "redis:alpine"
```

这由两个服务组成，其中一个名为 `myapp`，由我们自己定义，由当前项目目录中的 Dockerfile 构建。此配置将主机上的端口 5000 映射到运行此服务的 Docker 容器上的端口 5000。另一个服务是 Redis，它从默认的 Docker Hub 注册表中拉取现有的 Redis 镜像。

现在，从您的项目目录运行 `docker-compose up`。

您应该会看到以下内容：

1.  首先，它会拉取 Python 3.4 镜像来构建我们在之前的 Dockerfile 中指定的镜像。



```bash
kinnaryjangla@dev-abc:~/code/test$ docker-compose up
Creating network "test_default" with the default driver
Pulling redis (redis:alpine)...
alpine: Pulling from library/redis
8e3ba11ec2a2: Pull complete
1f20bd2a5c23: Pull complete
782ff7702b5c: Pull complete
82d1d664c6a7: Pull complete
69f8979cc310: Pull complete
3ff30b3bc148: Pull complete
Digest: sha256:43e4d14fcffa05a5967c353dd7061564f130d6021725dd219f0c6fcbcc6b5076
Status: Downloaded newer image for redis:alpine
Building myapp
Step 1/5 : FROM python:3.4-alpine
3.4-alpine: Pulling from library/python
8e3ba11ec2a2: Already exists
4001a9c615cb: Pull complete
5bbb3a9b8d5e: Pull complete
5adcac484e5a: Pull complete
ffd089d04f72: Pull complete
Digest: sha256:9ecfc28113e3e0299e82fbfbbf37851b9c84efbf931eae22ccd69d2ad1562c91
Status: Downloaded newer image for python:3.4-alpine
---> 0c5cb9a7cbd2
Step 2/5 : ADD . /code
---> 494ffafb0dbd
Removing intermediate container 56496ef21df6
Step 3/5 : WORKDIR /code
---> 3fee363b7d90
Removing intermediate container 08dc071a5e33
```

2. 接下来，根据 `requirements.txt` 文件中指定的要求，安装 Flask 和 Redis。

```bash
Step 4/5 : RUN pip install -r requirements.txt
---> Running in 4f3c397dedd1
Collecting flask (from -r requirements.txt (line 1))
Downloading https://files.pythonhosted.org/packages/7f/e7/08578774ed4536d3242b14dacb4696386634607af824ea997202cd0edb4b/Flask-1.0.2-py2.py3-none-any.whl (91kB)
Collecting redis (from -r requirements.txt (line 2))
Downloading https://files.pythonhosted.org/packages/3b/f6/7a76333cf0b9251ecf49efff635015171843d9b977e4ffcf59f9c4428052/redis-2.10.6-py2.py3-none-any.whl (64kB)
Collecting Jinja2>=2.10 (from flask->-r requirements.txt (line 1))
Downloading https://files.pythonhosted.org/packages/7f/ff/ae64bacdfc95f27a016a7bed8e8686763ba4d277a78ca76f32659220a731/Jinja2-2.10-py2.py3-none-any.whl (126kB)
Collecting click>=5.1 (from flask->-r requirements.txt (line 1))
Downloading https://files.pythonhosted.org/packages/34/c1/8806f99713ddb993c5366c362b2f908f18269f8d792aff1abfd700775a77/click-6.7-py2.py3-none-any.whl (71kB)
Collecting itsdangerous>=0.24 (from flask->-r requirements.txt (line 1))
Downloading https://files.pythonhosted.org/packages/dc/b4/a60bcdba945c00f6d608d8975131ab3f25b22f2bcfe1dab221165194b2d4/itsdangerous-0.24.tar.gz (46kB)
Collecting Werkzeug>=0.14 (from flask->-r requirements.txt (line 1))
Downloading https://files.pythonhosted.org/packages/20/c4/12e3e56473e52375aa29c4764e70d1b8f3efa6682bef8d0aae04fe335243/Werkzeug-0.14.1-py2.py3-none-any.whl (322kB)
Collecting MarkupSafe>=0.23 (from Jinja2>=2.10->flask->-r requirements.txt (line 1))
Downloading https://files.pythonhosted.org/packages/4d/de/32d741db316d8fdb7680822dd37001ef7a448255de9699ab4bfcbdf4172b/MarkupSafe-1.0.tar.gz
Building wheels for collected packages: itsdangerous, MarkupSafe
Running setup.py bdist_wheel for itsdangerous: started
Running setup.py bdist_wheel for itsdangerous: finished with status 'done'
Stored in directory: /root/.cache/pip/wheels/2c/4a/61/5599631c1554768c6290b08c02c72d7317910374ca602ff1e5
Running setup.py bdist_wheel for MarkupSafe: started
Running setup.py bdist_wheel for MarkupSafe: finished with status 'done'
Stored in directory: /root/.cache/pip/wheels/33/56/20/ebe49a5c612fffe1c5a632146b16596f9e64676768661e4e46
Successfully built itsdangerous MarkupSafe
Installing collected packages: MarkupSafe, Jinja2, click, itsdangerous, Werkzeug, flask, redis
Successfully installed Jinja2-2.10 MarkupSafe-1.0 Werkzeug-0.14.1 click-6.7 flask-1.0.2 itsdangerous-0.24 redis-2.10.6
---> a8a506f87306
Removing intermediate container 4f3c397dedd1
```

3. 最后，它执行最后一条指令，运行 Python `myapp.py` 命令。

```bash
Step 5/5 : CMD python myapp.py
---> Running in c2113e2877dc
---> 104b362fbe0b
Removing intermediate container c2113e2877dc
Successfully built 104b362fbe0b
Successfully tagged test_myapp:latest
WARNING: Image for service myapp was built because it did not already exist. To rebuild this image you must use `docker-compose build` or `docker-compose up --build`.
Creating test_myapp_1 ...
Creating test_redis_1 ...
Creating test_redis_1
Creating test_redis_1 ... done
Attaching to test_myapp_1, test_redis_1
redis_1  | 1:C 01 Sep 21:04:35.245 # oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
redis_1  | 1:C 01 Sep 21:04:35.245 # Redis version=4.0.11, bits=64, commit=00000000, modified=0, pid=1, just started
redis_1  | 1:C 01 Sep 21:04:35.245 # Warning: no config file specified, using the default config. In order to specify a config file use redis-server /path/to/redis.conf
redis_1  | 1:M 01 Sep 21:04:35.246 * Running mode=standalone, port=6379.
redis_1  | 1:M 01 Sep 21:04:35.247 # WARNING: The TCP backlog setting of 511 cannot be enforced because /proc/sys/net/core/somaxconn is set to the lower value of 128.
redis_1  | 1:M 01 Sep 21:04:35.247 # Server initialized
redis_1  | 1:M 01 Sep 21:04:35.247 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
redis_1  | 1:M 01 Sep 21:04:35.247 * Ready to accept connections
myapp_1  |  * Serving Flask app "myapp" (lazy loading)
myapp_1  |  * Environment: production
myapp_1  |    WARNING: Do not use the development server in a production environment.
myapp_1  |    Use a production WSGI server instead.
myapp_1  |  * Debug mode: on
myapp_1  |  * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
myapp_1  |  * Restarting with stat
myapp_1  |  * Debugger is active!
myapp_1  |  * Debugger PIN: 310-933-049
```

如上代码所示，两个服务都已启动并正在运行。

接下来，查看你的浏览器。在浏览器中导航到 `http://0.0.0.0:5000/`，即可看到你的应用程序正在运行，如图 6-1 所示。此时 Web 应用程序应已在你的 Docker 守护进程上监听 5000 端口。

![../images/465114_1_En_6_Chapter/465114_1_En_6_Fig1_HTML.jpg](img/465114_1_En_6_Fig1_HTML.jpg)

**图 6-1** 在浏览器中测试的示例应用程序

如果你刷新页面，会看到计数从 1 增加到 2，如图 6-2 所示。

![../images/465114_1_En_6_Chapter/465114_1_En_6_Fig2_HTML.jpg](img/465114_1_En_6_Fig2_HTML.jpg)

**图 6-2** 示例应用程序计数增加到 2

如果你留意到显示服务已准备好接受连接请求的终端，你会在那个终端窗口中看到 HTTP 请求，如下所示。

```bash
myapp_1     |    * Serving Flask app "myapp" (lazy loading)
myapp_1     |    * Environment production
myapp_1     |      WARNING: Do not use the development server in a production environment.
myapp_1     |      Use a production WSGI server instead.
myapp_1     |    * Debug mode: on
myapp_1     |    * Running on http://0.0.0.0:5000/ (Press STRL+C to quit)
myapp_1     |    * Restarting with stat
myapp_1     |    * Debugger is active!
myapp_1     |    * Debugger PIN: 333-632-146
myapp_1     |    172.16.8.199 - - [14/Jul/2018 23.56:30] "GET /  HTTP/1.1" 200 -
myapp_1     |    172.16.8.199 - - [14/Jul/2018 23.56:39] "GET /  HTTP/1.1" 200 -
```

在另一个终端窗口中，运行 `docker-compose ps`，查看正在运行的容器列表，如下所示。




```
kinnaryjangla@dev-abc~/code/test$ docker container ps
CONTAINER ID IMAGE COMMAND CREATED STATUS
PORTS NAMES
d121c440051b test_myapp "bash scripts/loca..." 3 hours ago Up 20 seconds
0.0.0.0-5000->5001/tcp test_myapp_1
c7f77318fa0c redis:alpine "bash scripts/loca..." 3 hours ago Up 10 seconds
6379/tcp    test/redis_1
```

现在你已经看到了 `docker-compose` 的运行示例，我们来总结一下本章内容。

## 总结

在本章中，我们探讨了 Docker Compose 及其用途。我们了解到，运行不同服务的 Docker 容器可以通过 `docker-compose` 相互连接。

你看到了如何安装和卸载 `docker-compose` 工具，以及 `docker-compose` 的不同用途。接着，你了解了 `docker-compose` 如何创建容器镜像并启动它们。我带你逐步完成了一个 Docker Compose 的真实世界示例。我们为一个服务创建了 `Dockerfile`，并编写了一个 `docker-compose` 文件，将该服务与我们从 Docker Hub 仓库拉取的 Redis 镜像连接起来。我们一起完成了构建并运行整个应用的过程。我们查看了浏览器，观察应用的运行情况，然后查看了运行该应用所包含的两个服务的 Docker 容器。

在下一章中，我将通过一个真实世界的示例，讲解如何使用 Docker 调试由微服务组成的真实应用。

## 第七章：使用 Docker 调试微服务

> *调试是从计算机软件中识别并移除错误的艺术。*

在前一章中，你学会了如何使用和安装 Docker Compose，并了解了如何在真实场景中使用它的一些示例。你还了解了 Docker Compose 在容器相互通信时的幕后工作原理。

在本章中，你将学习如何调试这些在 Docker Compose 帮助下协同运行的微服务。我们将探讨分布式系统的挑战，以及如何利用 Docker 克服与调试相关的一些挑战，这反过来有助于加速工程师的开发进度。

在第 3 章中，我们探讨了单体架构与微服务架构之间的差异。我们还探讨了微服务架构所面临的挑战。微服务架构继承了分布式环境中的挑战。我们来更深入地探讨这一点。

## 分布式环境

究竟什么是分布式系统？用最简单的术语来说，它是一组相互协作的独立计算机，对外部用户而言呈现为一个单一系统。如果实现得当，这些计算机具有共享状态、并发行为和故障处理属性。

分布式系统的一些显著优势包括共享、协作、可扩展性、可靠性和可用性。万维网就是一个绝佳的分布式系统示例。

## 分布式系统的优势

### 可扩展性

每个项目都是从小处开始的。随着项目成功推进，它必须在多个维度上进行扩展，包括空间、网络带宽、CPU 资源、数据库大小等。最简单的解决方案是将你的计算机替换为更大、更强大的 CPU。然而，这样做效率极低，因为你抛弃了之前的资源，而且未来的可扩展性也未被考虑。

理想的解决方案是随着产品的增长而添加资源。这正是分布式系统能够非常轻松且高效地进行扩展的用武之地。

有两种扩展方法，即水平扩展和垂直扩展。在水平扩展中，你增加更多的机器；在垂直扩展中，你增加更多的资源，例如内存、CPU 等。

### 可靠性和可用性

单点故障可能导致整个网站宕机。然而，如果应用程序架构正确，当多个服务在分布式系统中不同的服务器上独立运行时，其他网站仍能继续运行，单个站点的故障不一定导致系统停机。

### 自治性

分布式系统中的数据共享允许站点访问驻留在其他站点的数据，同时，共享数据也使得每个站点能对本地存储的数据保持一定程度的控制。这样，本地数据库管理员就能拥有完全的自主权来决定如何操作这些数据库。

基于这些原因，分布式系统在当今的商业环境中确实大放异彩。但设计分布式系统也伴随着其自身的一系列挑战，并非那么简单直接。

## 分布式系统的挑战

让我们来看看使用分布式系统时会面临的一些主要挑战。

### 异构性

分布式系统的一个优势在于，不同的组件和服务可以使用不同的技术栈编写。这赋予了开发者使用他们最熟悉平台的独立性。

但是，当服务使用不同的语言编写、运行在不同的操作系统（OS）上、使用不同的网络协议和硬件设备时，程序之间无法相互通信，除非建立一些通用标准。例如，不同的语言使用不同的方式来表示字符和数据结构。为了让用不同语言编写的服务能够通信，必须以某种方式弥合这种差异。

因此，必须存在某种中间件层，以弥合不同平台之间的差距，同时掩盖底层一切的异构性。实现这一点的一些方法包括围绕 REST 或 `gRPC`（一种最初由 Google 开发的远程过程调用）进行标准化。

### 隐藏复杂性

如前所述，分布式系统具有许多底层复杂性，例如数据表示的差异、资源的可访问性和位置、多个组件对资源的共享、资源的故障与恢复等。最好向用户屏蔽这些复杂性，以便系统被视为一个单一系统，而非一组独立的组件。

### 并发性

分布式系统的一个优势在于服务和应用程序可以访问公共资源。这种数据共享带来了多个服务可能同时尝试访问同一资源的可能性。因此，在这种场景下，对象必须能够在同步模式下高效运行，同时保持数据一致性。这通常通过使用标准的并发技术（如信号量）来实现。例如，在数字股票市场中，多人会在同一时间点进行买卖操作。

### 可扩展性

对于一个成长中的产品，分布式系统必须高效地扩展，以解决诸如网络带宽增加、延迟增加（这可能是用户流量增加的结果）、数据读写量增加、待处理的资源数量增加、服务器过载等问题。出于所有这些原因，高效地扩展分布式系统是一个非常重要的问题，像亚马逊和谷歌这样的公司一直在致力于解决这个问题。


## 故障处理

如前所述，单点故障可能导致整个系统崩溃。整个服务失效对服务可用性危害极大。但在分布式系统中，我们对此可以少些担忧，因为单个组件仍能继续运行。不过，部分故障在分布式系统中非常常见。例如，交换机故障可能干扰部分节点的通信，而其他节点不受影响；某些网络消息可能丢失；部分节点崩溃，而其他节点继续运行。在分布式系统中，这些故障的处理尤为困难。相反，在单体系统中，判断哪个进程已终止或退出则相对简单。在分布式系统中，唯一判断的方法是注意到原来运行的节点停止了信号接收。这也可能难以调试，因为它可能是致命信号，也可能是网络延迟响应。更严重的是，它甚至可能产生错误结果或不完整结果。对此类问题诊断错误，可能导致我们得出错误结论，从而解决错误问题。

## 调试

鉴于分布式系统有多个相互关联的服务，处理上述故障会变得棘手。调试这些故障则更加困难。要调试问题，首先必须让所有服务启动并运行。设想多个服务依赖不同版本的库。要让这些服务在同一台机器上运行，不使用某种虚拟化技术将非常困难，甚至不可能。

## 实际端到端用例示例

分布式环境中的部分挑战可以通过 Docker 解决。我们来看看如何具体调试一个使用 Docker Compose 运行服务的端到端应用。

设想一个网站，它接收用户输入的兴趣列表，并据此在用户信息流中展示图片。如果考虑用户信号，这会变得极其复杂。这包括从用户信号中学习，根据用户已知点击最多的类别或兴趣展示图片，并从用户不常点击的类别或兴趣中减少图片展示。这会很快变得复杂。为保持简洁，本示例中我不会考虑用户信号。

那么，让我们看看我们的应用做什么。我们的应用基本上包含一个将用户 ID 映射到兴趣列表的表格，以及一个 MySQL 数据库中将兴趣反向映射到图片的倒排索引。当用户登录其账户时，会向一个服务发出 HTTP 请求，以获取用户的兴趣列表。然后，这个列表被发送到另一个服务，该服务接着查询数据库，从兴趣列表中每个兴趣获取五张图片。一旦数据返回，此服务便根据最近创建的图片对列表排序，并通过 HTTP 响应将其发送回客户端。

这意味着，我们的应用由三个服务组成。

1.  一个使用用户 ID 发出 HTTP 请求的服务。我们称此服务为`Client`。
2.  一个调用 MySQL 数据库以获取用户 ID 兴趣列表的服务。我们称此服务为`DB`。
3.  一个接收兴趣列表作为输入，并向 MySQL 数据库调用以获取每个兴趣五张图片列表的服务。当收到结果时，此服务根据最新创建的顺序对图片排序，并将它们返回给`Client`服务。我们称此服务为`Api`。

我不会详细说明每个服务如何完成其工作或数据库的模式。为了本示例的目的，我们将查看每个服务的 Dockerfile、能让所有这些服务同时启动并运行的 Docker Compose 文件，最后，我们向我们的服务发出 HTTP 请求，查看收到的响应和渲染的图片。

让我们开始吧。我们将我们的应用称为`FunFeed`。图 7-1 显示了它的样子。

![../images/465114_1_En_7_Chapter/465114_1_En_7_Fig1_HTML.jpg](img/465114_1_En_7_Fig1_HTML.jpg)

**图 7-1**  

`FunFeed`应用及其微服务，即`Client`、`DB`和`Api`，以及 MySQL 数据库

现在让我们阐明所有三个服务的角色。

1.  `Client`：当用户登录`FunFeed`应用时，此服务向`DB`服务发出 HTTP 请求，请求中包含用户 ID，并等待`DB`服务的响应。
    - HTTP 请求输入：用户 ID  
    - 收到的 HTTP 响应：要在浏览器上渲染的图片列表

2.  `DB`：此服务接收来自`Client`服务的 HTTP 请求，将用户 ID 作为输入，并发出数据库请求以获取该用户 ID 的兴趣列表。然后它将此兴趣列表发送给`Api`服务并等待响应。
    - 数据库输入：用户 ID  
    - 从数据库收到的响应：兴趣列表  
    - 向兴趣服务发出的 HTTP 请求输入：用户兴趣列表  
    - 收到的 HTTP 响应：图片列表

3.  `Api`：此服务接收来自`DB`服务的兴趣列表作为输入，将此列表发送给数据库，并从数据库获取图片列表作为响应。然后它对此列表进行排序，并将其发送回`DB`服务，`DB`服务再将该响应发送回`Client`服务。
    - 收到的 HTTP 请求输入：兴趣列表  
    - 向数据库发出的请求：兴趣列表  
    - 从数据库收到的响应：图片列表



### 4. 对数据库服务的响应：镜像列表

现在，让我们更仔细地看看`Client`服务。

如前所述，该服务负责用户登录并将用户 ID 发送给 `DB` 服务（图 7-2）。

![../images/465114_1_En_7_Chapter/465114_1_En_7_Fig2_HTML.jpg](img/465114_1_En_7_Fig2_HTML.jpg)

**图 7-2** Client 服务输入/输出

让我们来看一下`Client`服务的`Dockerfile`。

```
# Refer https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/
# for best practices maintaining this file
# Base image from https://phabricator.pinadmin.com/diffusion/BDI
FROM openjdk:7
# Default environment variables required to run service, can be overridden by docker run
ENV CONFIG_FILE=config/client.dev.properties \
HEAP_SIZE=4G \
LOG4J_CONFIG_FILE=config/log4j.dev.properties \
NEW_SIZE=2G \
JAVA_COMMAND=java
# Create and set current directory
WORKDIR /opt/client
# Add the build artifact under /opt, can be overridden by docker build
ARG ARTIFACT_PATH=target/client-server-0.1-SNAPSHOT-bin.tar.gz
ADD $ARTIFACT_PATH /opt/client/
# Default command to run service, do not override it in docker run unless have a good reason
# Use "docker logs ID" to view stdout and stderr
CMD ["scripts/run_in_container.sh"]
```

让我们看看这个`Dockerfile`的指令。

1. `FROM` 指令为后续所有指令设置基础镜像。在此例中，我们将基础镜像设置为 `openjdk:7`。
2. `ENV` 指令为容器设置环境变量。在此例中，我们将配置文件设置为 `config/client.dev.properties`，堆大小设置为 `4G`，日志配置文件设置为 `config/log4j.dev.properties`，Java 命令设置为 `java`。
3. 接着，使用 `WORKDIR` 指令将容器内的工作目录设置为 `/opt/client`。这意味着当你登录到容器时，你将位于 `/opt/client` 文件夹中。
4. 使用 `ADD` 指令将文件夹复制到容器中。首先，使用 `ARG` 指令将参数 `ARTIFACT_PATH` 设置为 `target/client-server-0.1-SNAPSHOT-bin.tar.gz`，然后将此 `client-server-0.1-SNAPSHOT-bin.tar.gz` 文件复制到容器内的 `/opt/client` 文件夹中。
5. 最后，使用 `CMD` 指令为镜像指定命令，该命令在构建时不会执行。在此例中，镜像的命令是 `scripts/run_in_container.sh`。这意味着此脚本 `run_in_container.sh` 用于启动并运行 `Client` 服务。

简而言之，`Client`服务的`Dockerfile`设置了后续指令所需的基础镜像，为客户端容器设置了一些环境变量，设置了工作目录并复制了一些文件，最后为镜像运行设置了命令。

接下来，让我们看看`DB`的`Dockerfile`。

```
# Refer https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/
# for best practices maintaining this file
# Base image from https://phabricator.pinadmin.com/diffusion/BDI
FROM openjdk:7
# Default environment variables required to run service, can be overridden by docker run
ENV CONFIG_FILE=config/db.dev.properties \
HEAP_SIZE=4G \
LOG4J_CONFIG_FILE=config/log4j.dev.properties \
NEW_SIZE=2G \
JAVA_COMMAND=java
# Create and set current directory
WORKDIR /opt/db
# Add the build artifact under /opt, can be overridden by docker build
ARG ARTIFACT_PATH=target/db-server-0.1-SNAPSHOT-bin.tar.gz
ADD $ARTIFACT_PATH /opt/db/
ADD target target
ADD scripts scripts
ADD config config
# Default command to run service, do not override it in docker run unless have a good reason
# Use "docker logs ID" to view stdout and stderr
CMD ["scripts/run_in_container.sh"]
```

让我们来看一下`DB`的`Dockerfile`的指令。

1. `FROM` 指令为后续所有指令设置基础镜像。在此例中，我们将基础镜像设置为 `openjdk:7`。
2. `ENV` 指令为容器设置环境变量。在此例中，我们将配置文件设置为 `config/db.yaml`，堆大小设置为 `4G`，日志配置文件设置为 `config/log4j.dev.properties`。
3. 接着，使用 `WORKDIR` 指令将容器内的工作目录设置为 `/opt/db`。这意味着当你登录到容器时，你将位于 `/opt/db` 文件夹中。
4. 使用 `ADD` 指令将文件夹复制到容器中。首先，使用 `ARG` 指令将参数 `ARTIFACT_PATH` 设置为 `target/db-0.1-SNAPSHOT-bin.tar.gz`，然后将此 `db-0.1-SNAPSHOT-bin.tar.gz` 文件复制到容器内的 `/opt/db` 文件夹中。我们还将主机上的 `target`、`scripts` 和 `config` 文件夹复制到容器内的 `target`、`scripts` 和 `config` 文件夹中。
5. 最后，使用 `CMD` 指令为镜像指定命令，该命令在构建时不会执行。在此例中，镜像的命令是 `scripts/run_in_container.sh`。这意味着此脚本 `run_in_container.sh` 用于启动并运行 `DB` 服务。

接下来，让我们看一下`Api`服务的`Dockerfile`。

```
# Refer https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/
# for best practices maintaining this file
# Base image from https://phabricator.pinadmin.com/diffusion/BDI
FROM openjdk:7
# Default environment variables required to run service, can be overridden by docker run
ENV CONFIG_FILE=config/api.dev.properties \
HEAP_SIZE=4G \
LOG4J_CONFIG_FILE=config/log4j.dev.properties \
NEW_SIZE=2G \
JAVA_COMMAND=java
# Create and set current directory
WORKDIR /opt/api
# Add the build artifact under /opt, can be overridden by docker build
ARG ARTIFACT_PATH=target/api-server-0.1-SNAPSHOT-bin.tar.gz
ADD $ARTIFACT_PATH /opt/api/
# Default command to run service, do not override it in docker run unless have a good reason
# Use "docker logs ID" to view stdout and stderr
CMD ["scripts/run_in_container.sh"]
```

让我们来看一下`Api`服务的`Dockerfile`的指令。

1. `FROM` 指令为后续所有指令设置基础镜像。在此例中，我们将基础镜像设置为 `openjdk:7`。
2. `ENV` 指令为容器设置环境变量。在此例中，我们将配置文件设置为 `config/api.test.properties`，堆大小设置为 `4G`，日志配置文件设置为 `config/log4j_local.xml`。
3. 接着，使用 `WORKDIR` 指令将容器内的工作目录设置为 `/opt/api`。这意味着当你登录到容器时，你将位于 `/opt/api` 文件夹中。
4. 使用 `ADD` 指令将文件夹复制到容器中。首先，使用 `ARG` 指令将参数 `ARTIFACT_PATH` 设置为 `target/api-0.1-SNAPSHOT-bin.tar.gz`，然后将此 `api-0.1-SNAPSHOT-bin.tar.gz` 文件复制到容器内的 `/opt/api` 文件夹中。我们还将主机上的 `target`、`scripts` 和 `config` 文件夹复制到容器内的 `target`、`scripts` 和 `config` 文件夹中。
5. 最后，使用 `CMD` 指令为镜像指定命令，该命令在构建时不会执行。在此例中，镜像的命令是 `scripts/run_in_container.sh`。这意味着此脚本 `run_in_container.sh` 用于启动并运行 `Api` 服务。

现在我们已经查看了所有三个服务各自的 `Dockerfile`，让我们来看看这些服务的一些依赖项。

首先，让我们更仔细地查看`Client`服务及其依赖项。

```
4.0.0
funFeed
client
jar
0.1-SNAPSHOT

1.8
1.8

client
client
0.1-SNAPSHOT

com.twitter.common
args
0.2.41

junit
junit
4.11
test
```

如果你仔细查看前面的代码片段，你会看到`Client`服务依赖于 `JUnit` 版本 `4.11` 和 Twitter 的 `com.twitter.common` 版本 `0.2.41`，如下所示。

```
com.twitter.common
args
0.2.41

junit
junit
4.11
test
```


好的，作为高级文档工程师和翻译员，我将遵循您的注意事项和示例，精准地翻译这篇技术文档。


此外，`Client` 服务也依赖于一些特定插件，例如 `Puppycrawl`。

```
org.apache.maven.plugins
maven-checkstyle-plugin
2.12.1

verify-style
process-classes

check

com.puppycrawl.tools
checkstyle
7.5.1

```

正如你在上述代码片段中所见，除了 `JUnit` 和 `Twitter` 依赖之外，`Client` 服务还依赖于 `Puppycrawl` 工具的 `7.5.1` 版本。

现在，让我们来看看 `DB` 服务的需求。

```

4.0.0
funFeed
db
jar
0.1-SNAPSHOT

1.8
1.8

db
db
0.1-SNAPSHOT

```

正如你在上述代码中所见，`DB` 服务同样依赖于 `JUnit` 和 `com.twitter.common` 库，但使用的是这些库的不同版本。

```
com.twitter.common
args
0.2.39

junit
junit
4.12
test

```

我们已经遇到了 `JUnit` 和 `com.twitter.common` 库的版本冲突问题，因为这两个库都被 `Client` 和 `DB` 服务所使用，但这两个服务分别使用了它们的不同版本。如果你要在同一台机器的同一个应用服务器上运行这些服务，你就必须让它们兼容相同版本的 `JUnit` 和 `Twitter`。试想一下，对于大型服务来说，可能需要处理 `50` 个这样的依赖项冲突。再想象一下，当你新添加一个依赖于最新版 `JUnit` 的服务时，你就必须让所有旧服务都升级到最新版本的 `JUnit`。此外，`JUnit` 是一个测试范围内的依赖，它甚至不会包含在最终产物中。如果某个旧服务使用了一个在最新版 `JUnit` 中可能不再支持的特性，那么你的服务就会崩溃，你还得重写部分代码来适配最新版的 `JUnit`。这简直是一场噩梦！不是吗？

接下来，让我们看看 `Api` 服务及其依赖项。

```
org.apache.maven.plugins
maven-checkstyle-plugin
2.10.1

verify-style
process-classes

check

com.puppycrawl.tools
checkstyle
6.0.1

```

尽管 `Api` 服务运行不需要 `JUnit` 或 `Twitter`，但它依赖于 `Apache Maven` 插件和 `Puppycrawl` 工具插件，如代码片段所示，这两个插件的版本与 `Client` 服务所用的版本均不相同。

尽管这三个服务的依赖关系都存在冲突，但 `Docker` 可以利用其应用隔离的特性优雅地处理这一问题。这意味着在这些 `Docker` 容器中单独运行这些服务，不会导致它们相互冲突。相反，它们可以在各自独立的环境中运行，并且可以同时运行。

好了，既然我们已经明确了为什么要在 `Docker` 容器中运行这些服务（为了让它们在隔离环境中运行，避免依赖冲突），那么接下来我们看看如何将它们全部整合起来运行，以便一次性端到端地运行整个应用。

在上一章中，我们了解了 `Docker Compose` 工具及其使用方式和时机。为了端到端地运行我们的应用，我们需要同时启动并运行所有三个服务：`Client`、`DB` 和 `Api`。为此，我们将使用 `Docker Compose`。

```
version: '3.8'
services:
client:
build:
context: ./client
dockerfile: Dockerfile-dev
ports:
- "5001:8887"
command: "bash scripts/local_test_server.sh"
container_name: client
volumes:
- "/home/{{USER}}/code/funFeed/client:/var/src/client"
- "/var/serverset:/var/serverset"
- "/var/config:/var/config"
environment:
- LOG4J_CONFIG_FILE=config/log4j.dev.properties
- CONFIG_FILE=config/config_test.yaml
- HEAP_SIZE=4G
- NEW_SIZE=2G
- CLASSPATH=/opt/client/cilent-0.1-SNAPSHOT
db:
build:
context: ./db
dockerfile: Dockerfile-dev
ports:
- "5004:9020"
command: "bash scripts/run_in_container.sh"
container_name: db
volumes:
- "/home/{{USER}}/code/funFeed/db:/var/src/db"
- "/var/serverset:/var/serverset"
- "/var/config:/var/config"
environment:
- LOG4J_CONFIG_FILE=config/log4j_local.xml
- CONFIG_FILE=config/db.test.properties
- HEAP_SIZE=4G
- NEW_SIZE=2G
api:
build:
context: ./api/server
dockerfile: Dockerfile-dev
ports:
- "5005:8821"
command: "bash scripts/run_dev_server.sh"
container_name: api
volumes:
- "/home/{{USER}}/code/funFeed/api:/var/src/api"
- "/var/serverset:/var/serverset"
- "/var/config:/var/config"
environment:
- LOG4J_CONFIG_FILE=server/config/log4j.dev.properties
- CONFIG_FILE=server/config/api.dev.properties
- HEAP_SIZE=4G
- NEW_SIZE=2G
- CLASSPATH=/opt/api/api-server-0.1-SNAPSHOT
```

正如你在上述代码片段中所见，`FunFeed` 应用的 `docker-compose` 文件包含了所有三个服务 `Client`、`DB` 和 `Api` 的配置。

让我们逐一解读该文件中的每个指令。

1. `services`：`services` 键告诉 Docker 引擎构成该应用的所有服务。在本例中，`docker-compose.yaml` 文件位于 `FunFeed` 文件夹内，如前述代码片段所示，它包含了三个服务：`Client`、`DB` 和 `Api`。

2. `build`：`build` 键指定了每个服务的上下文路径和 `Dockerfile` 的路径。

3. `ports`：`ports` 键指定了容器上的哪个端口映射到主机上的哪个端口。在上述代码片段中，`Client` 服务下，可以看到 `Docker` 容器上的端口 `8887` 映射到了主机上的端口 `5001`。

4. `command`：此键指定了镜像运行时的命令。在 `Api` 服务下，可以看到 `Api` 服务镜像运行的命令是 `bash scripts/run_dev_server.sh`。

5. `container_name`：此键是运行该服务的容器的名称。例如，`Client` 的容器名称是 `client`，`DB` 的是 `db`，`Api` 的是 `api`。

6. `volumes`：此键指定了你希望从主机映射到每个服务的 `Docker` 容器的数据卷。

7. `environment`：此键为你的 `Docker` 容器指定了环境变量。

现在我们已经查看完 `docker-compose` 文件，让我们继续运行它，看看效果如何。

上述 `docker-compose.yaml` 文件存储在 `FunFeed` 目录下，该目录也包含了构成此应用的所有三个服务。为了运行你的 `docker-compose` 文件，你需要进入 `FunFeed` 目录并执行 `docker-compose up` 命令。



```shell
kinnaryjangla@dev-abc:~/code/FunFeed$ docker-compose up
kinnaryjangla@dev-abc:~/code/FunFeed$ docker-compose up
启动 client . . .
启动 client . . . 完成
启动 db . . .
启动 db . . . 完成
启动 api . . .
启动 api . . . 完成
正在连接到 client, db 和 api
api          | 信息: 管理 HTTP 接口已在端口 8821 上启动。
db           |  SLF4J: 类路径包含多个 SLF4J 绑定。
db           |  SLF4J: 在 [jar:file:/opt/db/db-0.1-SNAPSHOT/lib/logback-classic-1.jar!/org/slf4j/impl/StaticLoggerBinder.class] 中找到绑定
db           |  SLF4J: 在 [jar:file:/opt/db/db-0.1-SNAPSHOT/lib/slf4j-log4j12-1.6r!/org/slf4j/impl/StaticLoggerBinder.class] 中找到绑定
db           |  SLF4J: 详情请参见 http://www.slf4j.org/codes.html#multiple_bindings
db           |  SLF4J: 实际绑定类型为 [ch.qos.logback.classic.util.ContextSelectorStaticBinder]
db           |  用法: java db config log4j_config
db           |  信息: 管理 HTTP 接口已在端口 9020 上启动。
client       |  2018 年 6 月 13 日 上午 12:08:59 com.twitter.ostrich.admin.BackgroundProcess start
client       |  信息:  正在启动 PeriodicStatsLogger_delta_stats
client       |  2018 年 6 月 13 日 上午 12:08:59 com.twitter.ostrich.admin.BackgroundProcess start
client       |  信息:  正在启动 PeriodicStatsLogger_delta_stats
client       |  2018 年 6 月 13 日 上午 12:09:00 com.twitter.finagle.Init$$anonfun$1
client       |  信息:  Finagle 版本 6.25.0-p2 (修订版: 4963a777kag872691bdfsh92563vd72f4262)19
client       |  2018 年 6 月 13 日 上午 12:09:10 com.twitter.ostrich.admin.BackgroundProcess start
client       |  信息:  正在启动 PeriodicConfigLoader
client       |  2018 年 6 月 13 日 上午 12:09:10 com.twitter.common.zookeeper.Group$ActiveMembership join
client       | 信息:  将组成员 ID 设置为 00062c65282gdnkadhff82-87
client       |  2018 年 6 月 13 日 上午 12:09:10 com.twitter.ostrich.admin.BackgroundProcess start
client       | 信息: 正在启动 LatchedStatsListener
client       |  2018 年 6 月 13 日 上午 12:09:10 com.twitter.ostrich.admin.start
client       | 信息: 管理 HTTP 接口已在端口 9996 上启动。
```

如您所见，到目前为止，`Api` 和 `Client` 服务已成功运行。接下来，让我们验证 `Api`、`DB` 和 `Client` Docker 容器是否正在运行。

让我们运行 `docker container ps` 命令，查看主机上由 `docker-compose` 启动的正在运行的容器。

```shell
kinnaryjangla@dev-abc~/code/FunFeed$ docker container ps
容器 ID            镜像      命令                  创建时间 状态                 端口                       名称
d121c440051b          api       "bash scripts/loca..."   3 小时前  已启动 20 秒       0.0.0.0-5001->8821/tcp        api
c7f77318fa0c          client    "bash scripts/loca..."   3 小时前    已启动 10 秒       0.0.0.0-5001->8887/tcp        Client
ddfd9c2a35c4          db        "bash scripts/loca..."   3 小时前.已启动 10 秒       0.0.0.0-5001->9020/tcp           db
```

现在，我们应用程序所有服务的 Docker 容器都已启动并运行，正如您在之前的代码片段中看到的那样。接下来，让我们看看如何查看日志以及如何进入这些 Docker 容器内部。

`docker container logs` 命令用于显示运行中容器的日志。

```shell
docker logs [OPTIONS] CONTAINER
```

此外，您可以通过容器 ID 或其名称登录到 Docker 容器。

```shell
$ docker exec -I –t fa3cf9ad344c /bin/bash #通过 ID
$ docker exec -I –t api /bin/bash #通过名称
$ root @fa3cf9ad344c:/opt/api:
```

请注意，如您所见，`Api` 服务的 Dockerfile 将工作目录设置为 `/opt/api`，这就是容器启动时位于该目录的原因。

现在，我们了解了如何进入 Docker 容器内部，接下来让我们查询整个 `FunFeed` 应用程序。

`FunFeed` 应用程序的服务通过在 `docker-compose` 文件中定义的共用网络相互通信。`Client` 服务与 `DB` 服务通信，`DB` 服务与 `Api` 服务通信。这意味着，从 `Client` 服务发往 `DB` 服务的任何传入请求将不再到达生产环境的 `DB` 服务。相反，该请求将由在名为 `db` 的 Docker 容器内运行的 `DB` 服务处理。同样，从 `DB` 服务发往 `Api` 服务的任何传入请求将到达在名为 `api` 的 Docker 容器内运行的 `Api` 服务。

现在我们已经清楚了请求的处理方式，是时候迎来终章了！让我们查询 `FunFeed` 应用程序，看看会得到什么结果。

为了查询我们的应用程序，请确保您位于 `FunFeed ➤ client` 目录下。请记住：`client` 是我们的 `Client` 服务，它将接收此请求，对用户进行身份验证，将用户 ID 发送给 `DB` 服务以获取该用户的兴趣列表，然后将该列表发送给 `Api` 服务以获取响应中的图像列表。

现在，让我们将此请求发送到 `Client` 服务。

```shell
kinnaryjangla@dev-abc:~/code/FunFeed/client$ bash server/scripts/client.sh -user_id=3456 -num_results=30
```

让我们看一下上述请求的含义。

`server/local_test_serversh` 是启动 `Client` 服务服务器的脚本，以便服务器准备好接收传入请求。`user_id` 是作为输入传递给此脚本的参数。`user_id` 前面的 `"--"` 是脚本识别输入参数的方式。`num_results` 是一个参数，用于指定返回的结果数量。

现在，让我们回顾一下前面的代码片段。观察发现，所有三个服务都已准备好接收传入请求。

既然我们已经发出了请求，让我们回到 Web 浏览器查看结果，因为我们的所有服务都已连接到正确的端口（图 7-3）。

![../images/465114_1_En_7_Chapter/465114_1_En_7_Fig3_HTML.jpg](img/465114_1_En_7_Fig3_HTML.jpg)

图 7-3

浏览器上显示的 `FunFeed` 应用程序结果

现在，让我们梳理一下向 `Client` 服务发送请求后所发生的事情。

1.  `Client` 服务接收请求，解析用户输入（`user_id` 和 `num_results`），并将此请求发送给 `DB` 服务。
2.  `DB` 服务随后对用户 ID 进行身份验证。
3.  `DB` 服务接着查询 MySQL 数据库，并在 `userIdToInterests` SQL 表中查找该用户 ID，该表包含了用户 ID 到 `Interests` 表的映射。
4.  查询结果返回一个兴趣列表，其形式为字符串，例如 `animals`、`architecture`、`nature`。
5.  一旦 `DB` 服务收到此列表，它便向 `Api` 服务发起一个新请求，并将此兴趣列表作为输入参数。
6.  `Api` 服务查询 MySQL 数据库中的 `DbToImages` 表，并返回一个图像列表。
7.  `Api` 服务对从查询中获取的图像列表进行排序。
8.  `Api` 服务随后将此图像列表发送回 `DB` 服务。
9.  `DB` 服务将这些图像发送回 `Client` 服务。
10. `Client` 服务随后在浏览器上渲染这些图像。

### 注意

此应用程序架构中还可以进行许多优化，例如，将图像存储在基于云的存储或 CDN 中，使用 HTTP 加速器或简单缓存来降低延迟，将 `DB` 服务拆分为一个身份验证服务和一个负责获取兴趣列表的服务等。但所有这些优化已超出本文范围。此应用程序仅用于演示如何高效地使用 Docker 来渲染存在依赖冲突的应用程序。




此外，如果你在运行`client` Docker 容器的终端中执行`docker container logs`命令，应该能看到每个容器内部发生的一切。你应该能看到所有的`post`和`get`请求以及接收到的所有数据。请记住：你在日志中看到的内容，源于你的服务和脚本在输出终端上记录的信息。因此，如果你希望日志更详细，请确保你的服务脚本记录了你想在日志中看到的请求或数据。如果这些服务中的任何一个出现故障，这也会使调试变得更加容易。

## 调试

现在我们已经了解了端到端应用程序如何在 Docker 上成功运行，接下来我们看看如果出现故障该如何调试，以及在开发过程中可能遇到的潜在障碍。

正如你目前所看到的，要让完整的应用程序端到端运行，有多个环节必须正确无误。因此，问题可能在多个地方出现。让我们看看几个常见问题，以及如果发生该如何调试。

* 单个服务的 Dockerfile 存在构建错误。
  * `apt-get` 可能是几乎所有 Dockerfile 都会用到的命令。因此，请确保已安装它。它可能已经过时，你需要进行升级，所以运行`apt-get upgrade`来升级版本。
* 另一个原因可能是你使用了`ADD`而不是`COPY`。在这种情况下，首先要尝试理解两者之间的区别。`COPY`是一个更简单的命令，因为它只是将文件从宿主机复制到容器中。`ADD`增加了复杂性，因为它包含了更多功能，比如能够从远程 URL 添加文件以及自动解压`zip`、`tar`等压缩文件。如果你不需要这些功能，请使用`COPY`。
* 如果你在`FROM`命令中使用了`:latest`，最新的镜像可能已经更新。为避免这种情况，你可以使用特定的版本标签来更精确地指定基础镜像的来源构建版本。
* 你可能有多个`FROM`语句。Docker 将始终使用最后一个。
* `docker-compose.yaml`文件存在构建错误。
  * 确保你的 Docker 引擎已更新，并且你有正确的权限来运行脚本和访问文件。
* 确保`docker-compose.yaml`文件位于项目目录的根目录下。
* 确保你的资源名称中没有使用点、破折号或其他非法字符。
* 确保你有从根目录访问资源的权限。
* 你可能会看到来自 Docker 守护进程的错误，如下所示。你的解决方法将是运行`chmod +x scripts/run_in_container.sh`，将该脚本设置为可执行文件。然后重新构建模块。
* 其中一个服务可能以特定的错误代码退出
  * 当你运行`docker-compose up`时，一个或多个服务可能无法成功启动。
* 它可能以如下所示的退出代码报错。
* 错误代码 0 实际上可能表示任何问题。你可以首先尝试直接从你的`service`目录使用`bash`命令单独运行你的脚本，确保脚本能运行并且服务能成功启动。如果你无法让脚本单独成功运行，那么要么是服务启动的方式有问题，要么是脚本本身有错误。缩小范围，判断是否是脚本的问题，可能会很有帮助。

```
kinnaryjangla@dev-abc:~/code/FunFeed$ Error response from doemon: oci runtime error: container_linux.go:247: starting container process caused "exec: \"script/run_in_container.sh\": permission denied".
```

* `service`可能在 Docker 容器内部崩溃。
  * 如果其他一切看起来都正常，但你的服务仍然以错误代码退出，那么你的服务有可能在它所运行的 Docker 容器内部崩溃了。
* 你可以使用`docker logs <container-name>`命令查看容器的日志，或者登录到 Docker 容器内部，然后检查卷是否已正确挂载，配置是否符合规范等。
* 进入 Docker 容器后，你也可以运行脚本来启动服务，并确保它没有权限问题。
* 未使用的 Docker 容器
  * 由于你可以非常快速地启动 Docker 容器，需要注意的一点是，许多未使用的 Docker 容器只会不断地消耗你机器上的大量空间。
* 如果你不需要这些容器和镜像，请随意删除它们，这样它们就不会占用所有空间。
* `docker system prune`，无论是否带选项，都可以帮助删除未使用的 Docker 容器、网络或可能是悬空的镜像，甚至可以选择性地删除卷。可以使用的一些选项包括`--all`，它会删除所有容器，以及`--volumes`，它会清理卷。

![../images/465114_1_En_7_Chapter/465114_1_En_7_Figa_HTML.jpg](img/465114_1_En_7_Figa_HTML.jpg)

* 执行上述操作会提示你确认，如下所示。

```
db           |  SLF4J: Class path container multiple SLF4J bindings.
db           |  SLF4J: Found binding in [jar:file:/opt/db/db-0.1-SNAPSHOT/lib/logback-classic-1.jar!/org/slf4j/impl/StaticLoggerBinder.class]
db           |  SLF4J: Found binding in [jar:file:/opt/db/db-0.1-SNAPSHOT/lib/slf4j-log4j12-1.6r!/org/slf4j/impl/StaticLoggerBinder.class]
db           |  SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
db           |  SLF4J: Actual binding is of type [ch.qos.logback.classic.util.ContextSelectorStaticBinder]
db           |  Usage: java db config log4j_config
db exited with code 0
```

* 服务发现增加了开销
  * 多租户领域带来了发现所有这些服务的额外开销。在我们的 FunFeed 示例中，我略过了这一点，因为它超出了我们的范围。
* 为了成功启动运行在微服务架构上的应用程序，你必须实现某种服务发现。
* 在当今这个 Docker 被迅速采用的时代，有多种解决方案可以做到这一点，例如 ZooKeeper、Consul 等。
* 这种开销也可能在运行`docker-compose`时导致问题。

```
kinnaryjangla@dev-abc:~/code/FunFeed$ docker system prune
WARNING! This will remove:
- all stopped containers
- all volumes not used by at least one container
- all networks not used by at least one container
- all dangling images
Are you sure you want to continue? [y/N]
```

最后，`docker-compose`在理论上是一个功能非常强大且极其直观的工具，用于运行多容器应用程序。对于由多个微服务组成的应用程序，无论是在开发环境还是在生产环境中，用它来启动和运行都非常方便。

如今，许多公司，如 Pinterest、Lyft、Yelp 等，都在 Docker 容器上运行它们的服务。为了让 Docker 容器大规模运行（以计算运行容器所需的资源），像 Amazon Web Services (AWS) 或任何其他公有云这样的选项就非常实用了。AWS 让你能够非常快速地部署容器。

此外，为了在这些大公司中大规模地运行服务，这些服务的自动化部署（也称为编排）需要不同的解决方案。我们将在下一章也是最后一章中更详细地探讨这个问题。



## 总结

呼，内容真不少！本章我们探讨了分布式环境及其优势与挑战。你深入了解到，异构性、并发性、可扩展性、透明性和故障处理仅仅是分布式环境相关问题的冰山一角。

随后，我们通过 Docker Compose 工具，了解了由微服务组成的端到端应用程序的运行方式。我们逐一分析了每个服务、其职责、各自的 Dockerfile、用于运行整个应用程序的 `docker-compose` 文件，最后，在所有 Docker 容器启动并运行后，我们向整个端到端应用程序发出了请求。我们在浏览器中看到了该请求的响应结果。最后，我们探讨了在 Docker 上运行完整应用程序时可能遇到的一些障碍。

下一章，我们将探讨 Docker 在生产环境中的工作方式、如何扩展 Docker 容器，以及这一切最终如何帮助我们加速软件开发工程师的开发效率。

