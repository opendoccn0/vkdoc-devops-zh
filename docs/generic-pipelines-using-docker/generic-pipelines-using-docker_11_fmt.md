# 平台无关性

在 Docker 容器内运行 CI/CD 流水线能带来诸多好处。我们已经了解到，这可以让开发团队与其它运行时环境隔离，并赋予他们完全的自由度来决定容器内安装的内容。如果结合加载到容器中用于执行流水线代码的脚本，你现在就与底层平台解耦了。这意义重大。

许多企业级 CI/CD 平台已经允许你在流水线之间共享代码；这并非新概念。然而，大多数情况下，实现这一功能的机制都较为笨拙且不理想。以该领域的巨头 Jenkins 为例，它允许你配置包含共享代码的库，供流水线使用。这些库可以在本地（文件夹）级别或全局级别进行配置。图 3-10 展示了一个示例配置。

![../images/464323_1_En_3_Chapter/464323_1_En_3_Fig10_HTML.jpg](img/464323_1_En_3_Fig10_HTML.jpg)

**图 3-10** 共享库的文件夹级别配置

在此场景中，我们有一个名为 `my-library` 的 GitHub 仓库，其中包含一些共享代码。我们在 `Jenkinsfile` 中引用这个库，以便流水线加载它。Jenkins 有非常特定的目录结构来允许共享这些文件。`my-library` 仓库的结构应如清单 3-11 所示。

```
(root – "my-library")
+- vars
|   +- foo.groovy
|   +- bar.groovy
|   +- baz.groovy
```

**清单 3-11** 共享库的目录结构

这个目录下可能还有更多文件，但必须有一个名为 `vars` 的文件夹，其中只包含 Groovy 文件。虽然这是在流水线之间共享代码的一种有效方法，但仍有很多不尽如人意之处。这种模式也使得对代码进行适当的单元测试更加困难，尽管仍然可行。它还限制我们使用 Groovy 作为共享代码的语言，或者至少将其作为入口点，然后在底层调用其他语言。

通过使用更通用的脚本（如 Shell），即使没有 Docker，我们也可以开始摆脱平台限制。如果你使用 Windows，可以使用 PowerShell；甚至现在也可以考虑使用 Bash，这不仅能让你与平台解耦，还能与操作系统解耦。将 Docker 引入其中能提供同样的能力；现在唯一的要求就是安装 Docker。你也可以探索像 Python 这样的语言，它几乎可以在任何地方运行。

如果我们将 `my-library` 中的所有代码迁移到 Shell 脚本中，我们的 Jenkins 配置将会简单得多。事实上，之前的所有步骤都将消失。我们将使用一个加载了脚本的 Docker 容器，直接在 Jenkins 上运行它。清单 3-12 展示了在 Jenkins 中运行 Docker 镜像的示例。此示例使用 Groovy 编写，并且 Jenkins 平台已安装 Docker 插件。

```
docker.withRegistry('你的 DOCKER 注册表') {
    docker.image('你的自定义镜像').inside('参数') {
        stage('克隆') {
            sh("/stages/01_clone.sh")
        }
        stage('构建') {
            sh("/stages/02_build.sh")
        }
        stage("测试") {
            sh("/stages/03_test.sh")
        }
        stage("归档") {
            sh("/stages/04_archive.sh")
        }
    }
}
```

**清单 3-12** 在 Jenkins 中运行 Docker 容器

## 注意

上述阶段正是我们将在后续章节中构建的实际阶段。此示例假设你已经将脚本克隆或复制到了映射到 Jenkins 工作空间的容器根目录下。

现在，我们所有的共享代码都在 GitHub 仓库的脚本中了，我们可以通过 `Dockerfile` 将其复制进去，并使用前述命令来执行容器。你可以选择在构建容器时将脚本“烘焙”进去，也可以在容器运行时执行 `git clone` 命令来拉取脚本。关键在于，你拥有多种选择。

现在，假设你已经使用 Shell 脚本在 Docker 容器中构建了流水线，并已在 Jenkins 上成功运行。一切进展顺利，这时你的老板过来宣布，Jenkins 被淘汰了，要改用 Circle CI！在世界上大多数组织中，这将是一个重大事件。你所有的流水线都需要在 Circle CI 上重写。将所有内容迁移过来需要数月时间，更不用说测试和部署了，等等！我们已经将所有内容隔离在 Docker 容器中。这不会太糟糕。

我们可以使用与 Jenkins 中相同的 Docker 镜像，并轻松地在另一个平台上运行它。清单 3-13 展示了同样的设置在 Circle CI 中可能的样子。

```
version: 2
jobs:
  build:
    docker:
      - image: 你的 DOCKER 注册表/你的自定义镜像
    steps:
      - setup_remote_docker:
          docker_layer_caching: true
      - run:
          name: 克隆
          command: /stages/01_clone.sh
      - run:
          name: 构建
          command: /stages/02_build.sh
      - run:
          name: 测试
          command: /stages/03_test.sh
      - run:
          name: 归档
          command: /stages/04_archive.sh
```

**清单 3-13** 在 Circle CI 中运行 Docker 容器

至此，这种模式的美妙之处应该已经清晰可见。虽然我们只是在查看配置文件，但你应该能轻易看出它们的相似之处。在两个平台上，我们都使用 Docker 镜像作为运行流水线的基础。定义了阶段或步骤，并赋予名称，如克隆、构建、测试等。接着，在每个部分执行一个 Shell 脚本。由于一切都在容器内运行，执行流水线时不会出现意外。它在每个平台上的运行结果都相同！

## 注意

此时你可能会觉得这太简单了。虽然这种模式使得迁移代码并在另一个平台上执行变得异常简单，但你仍然需要牢记运行 CI/CD 平台的其他方面。每个平台都有其自身的配置方式、网络处理方式等。然而，如果你需要切换平台，无需担心如何移植流水线，这将为你提供很大的喘息空间。

为了进一步说明平台无关性这一点，让我们看看此流水线在另一个平台上的样子。清单 3-14 展示了同样的设置在 Travis CI 中可能的样子。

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
      --name MY-PIPELINE \
      你的 DOCKER 注册表/你的自定义镜像
script:
  - docker exec MY-PIPELINE /stages/01_clone.sh
  - docker exec MY-PIPELINE /stages/02_build.sh
  - docker exec MY-PIPELINE /stages/03_test.sh
  - docker exec MY-PIPELINE /stages/04_archive.sh
```

**清单 3-14** 在 Travis CI 中运行 Docker 容器

在后续章节中，我们将使用 Circle CI 和 Travis CI 构建一个非常简单的流水线。我们将在两个平台上使用相同的 Docker 容器和 Shell 脚本来构建、测试和归档一个应用程序。事实上，上述 YAML 文件将在那些示例中直接使用！

## 本章小结

本章我们涵盖了许多内容和模式！让我们快速回顾一下讨论过的主要内容。

### Shell 脚本

Shell 脚本为我们提供了一种将流水线逻辑集中到更小的、易于共享的代码块中的方法。我们可以为非常特定的功能编写脚本，然后在 `Stage` 或 `Step` 脚本中使用它们，将它们拼接在一起。通过这样做，我们创建的脚本更容易测试，也更容易在多个流水线实现之间共享。此外，使用 Shell 可以保证它们能在任何平台上运行。这种模式也为我们打开了使用其他脚本（如 Python 或 PowerShell）的大门。

### Docker

Docker 为我们提供了所需的隔离环境，从而简化了开发团队在平台上运行时的需求。过去，平台需要全局安装所有运行时环境和插件，才能供任何人使用。有了 Docker，唯一的要求就是安装好 Docker，即可供所有人使用。

### 构建容器

构建容器在平台上提供了一定程度的隔离。每个团队都可以在容器中安装自己的运行时环境和依赖项，从而将自身需求与其他团队隔离开来。这也为他们提供了灵活性，可以使用任何他们想要的东西，而无需担心影响平台。如果某个团队想使用某个运行时环境的最新版本，他们完全可以这样做。他们拥有该构建容器（或者由 DevOps 团队负责），并对其中的内容负责。这使得团队能够以比依赖平台团队时快得多的速度前进。

在接下来的章节中，我们将脱离理论和讨论，进入实际实现。我们将创建一个简单的演示应用程序，用于部署。我们将研究如何构建我们的构建容器，以及如何在 `Circle CI` 和 `Travis CI` 中实现它。你将运用到目前为止学到的所有知识，并以实践的方式应用它们。那么，让我们开始吧！