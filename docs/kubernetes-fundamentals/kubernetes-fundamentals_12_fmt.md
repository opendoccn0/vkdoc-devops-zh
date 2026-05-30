# 3. Kubernetes 集群中的基本对象

在上一章了解了 Kubernetes 架构和对象管理之后，本章你将学习关于容器和 Pod 所需的一切知识。

我们将从容器开始讨论，包括什么是容器以及什么是容器镜像。我们将探讨几个重要问题，例如容器能否自我修复，以及容器能否保存任何应用状态？我们将探索容器生命周期钩子，以及如何利用它们在容器启动后和停止前执行一些重要操作。接下来，我们将讨论两类重要的容器：初始化容器和临时容器。最后，在了解多容器 Pod 模式之后，我们将结束关于容器的讨论。

一个 Pod 运行一个或多个容器，因此在扎实理解容器之后，我们将开始讨论 Pod。我们将探讨几个重要问题，例如 Pod 能否自我修复？一个 Pod 可以运行多少个容器？我们还将了解 Pod 的几个生命周期阶段，以及相关的 Pod 条件和 Pod 状态。

接着，我们将继续讨论 Pod 中的网络。由于透彻理解网络至关重要，本章你将从一个 Pod 的角度来看网络（第 6 章将详细讨论网络）。在本章中，我们还将讨论什么是节点选择、亲和性和反亲和性，以及如何确保某个 Pod 被创建在特定节点上。

以下是本书其余部分需要牢记的两个重要要点：

- YAML 文件对空白和缩进很敏感，并且不接受制表符进行缩进。我们在代码片段中已经注意了这一点，但当你复制粘贴代码时，仍有可能出现拼写错误，因此如果遇到任何问题，请仔细检查你的代码，确保空白和缩进正确无误。

- 无论命令中出现 Kubernetes 生成的名称，都应替换为你这边生成的对象名称，因为这些是系统特定的，会与我的不同。例如，如果命令指定为 `kubectl logs pod/ha-nginx-job-parallel-25qtn`，那么你需要将 `ha-nginx-job-parallel-25qtn` 替换为你这边生成的对象名称。如果对象名称在规范/模板文件中明确指定，则无需此操作。

带着这些期望，让我们开始吧！

## 容器

在本节中，我们将介绍几个与容器相关的概念。容器是应用运行的地方，因此理解如何控制和管理容器非常重要。

### 什么是容器和容器镜像？

简单来说，*容器镜像*是一个包含运行应用所需一切的盒子，这意味着容器镜像将包含应用代码、所有依赖的应用和系统库以及一个运行时。例如，一个简单 Java 程序的容器镜像将包含 Java 代码、所有依赖的库和 JVM。

简单来说，当你在容器运行时上运行一个容器镜像时，就会创建一个容器。容器在容器运行时之上运行，而容器运行时将应用与底层主机基础设施解耦，就像 JVM 使 Java 平台无关一样。由于容器将你的应用打包，并且仅依赖于容器运行时，你可以在任何平台（云端、桌面、本地）、任何操作系统（Linux、Windows）以及任何语言（Java、Python、Node）上运行你的应用。这种应用与底层基础设施的解耦极大地提高了应用的可移植性。

### 容器是不可变的且无状态的吗？

是的，容器是不可变的。这意味着一旦容器启动运行，而你想要任何代码更改，该容器上就无法进行任何操作。你需要重新创建容器镜像，然后从该镜像创建另一个容器。

是的，容器是无状态的。这意味着当容器被销毁时，存储在容器中的所有应用数据/状态都会丢失。如果你需要持久化应用数据/状态，请考虑使用 Kubernetes 卷。

### 容器可以自我修复吗？

是的，容器可以自我修复，这意味着如果 Pod 内的一个容器崩溃，Pod 将尝试重新启动该容器。但 Pod 是否会尝试重新启动该容器，取决于 Pod 规范的 `spec.restartPolicy` 字段。

### 哪个 Kubernetes 组件在 Pod 内创建容器？

`kubelet` 负责创建 Pod 和容器，为了在 Pod 内创建容器，`kubelet` 将使用容器运行时。

### 我们总是需要拉取容器镜像吗？

这取决于项目需求，但从技术角度来看，可以指定在每次创建容器时不拉取容器镜像。

`PodSpec` 的 `imagePullPolicy` 字段控制是否拉取镜像。该字段有三个可能的值。

- `IfNotPresent`：此策略值意味着如果镜像在系统上不存在，则从镜像仓库拉取它。

- `Always`：此策略值意味着无论镜像是否存在于系统上，都从镜像仓库拉取它。

- `Never`：此策略值意味着不应从镜像仓库拉取镜像。此时，如果镜像存在于系统上，则使用该镜像。否则，容器将无法启动。

### 如何创建一个包含单个容器的 Pod？

清单 3-1 展示了一个包含单个容器的 Pod 对象。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-pod
labels:
app: ha-nginx-p
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
清单 3-1
一个简单的 Pod 对象
```

以下是对每个字段的详细说明：

*   `kind` 字段用于指定它是什么类型的 Kubernetes 对象，在此例中为 `Pod`。

*   `metadata.name` 字段用于指定 Pod 的名称，在此例中为 `ha-nginx-pod`。

*   `metadata.labels` 字段用于指定标签。在此例中，我们关联了一个键值对为 `app=ha-nginx-p` 的标签。

*   `spec.containers` 字段用于指定此 Pod 的容器列表。你可以嵌套多个 `spec.containers.name` 元素来创建多个容器。在此例中，只定义了一个容器。清单 3-4 是一个包含多个容器的 Pod 示例。

*   `spec.containers.name` 字段用于指定容器的名称，在此例中为 `ha-nginx-c-1`。

*   `spec.containers.image` 字段用于指定容器的镜像名称。`kubelet` 将尝试从镜像仓库下载此镜像。

*   `spec.containers.ports.containerPort` 字段用于指定 Pod 内每个容器监听流量的端口。

你可以将清单 3-1 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。对象创建完毕后，可以执行 `kubectl get pod ha-nginx-pod` 命令来检查 Pod 是否正在运行，如图 3-1 所示。

![](img/606829_1_En_3_Fig1_HTML.jpg)

运行 Pod 的执行日志。第一行和最后一行高亮显示的文本为波浪号、斜杠、章节 3、斜杠和临时目录（tmp）。

**图 3-1** 显示 Pod 正在运行的执行日志

使用以下命令，你还可以尝试根据我们关联的标签来选择 Pod，或者显示与 Pod 关联的所有标签，如图 3-2 所示。

![](img/606829_1_En_3_Fig2_HTML.jpg)

显示名称、就绪状态、状态、重启次数、存活时间和标签的执行日志。四行高亮显示的文本为波浪号、斜杠、章节 3、斜杠和临时目录（tmp）。

**图 3-2** 命令执行日志

*   `kubectl get pods`

*   `kubectl get pod -l app=ha-nginx-p`

*   `kubectl get pods --show-labels`

### 什么是容器生命周期钩子？

有两种容器生命周期钩子：`PostStart` 和 `PreStop`。

#### PostStart

`PostStart` 钩子在容器创建后立即执行。假设你想在容器创建后立即执行某个命令；那么你可以使用 Pod 模板/规范中的 `spec.containers.lifecycle.postStart` 字段来指定该命令。

如果 `PostStart` 钩子失败，则会生成 `FailedPostStartHook` 事件。清单 3-2 展示了一个为容器配置了 `postStart` 和 `preStop` 钩子的 `Pod` 对象。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-pod-hooks
labels:
app: ha-nginx-p-h
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
lifecycle:
postStart:
exec:
command: ["/bin/sh", "-c", "echo postStart is executing> /tmp/message"]
preStop:
exec:
command: ["/bin/sh", "-c", "echo preStop is executing> /tmp/message"]
清单 3-2
一个为容器配置了 postStart 和 preStop 钩子的 Pod 对象
```

你可以将清单 3-2 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。对象创建完毕后，使用以下命令，你可以登录到你的容器中，查看 `postStart` 钩子是否成功执行，如图 3-3 所示。请注意，`kubectl exec` 命令用于在容器内执行命令。

![](img/606829_1_En_3_Fig3_HTML.jpg)

显示名称、就绪状态、状态、重启次数和存活时间的执行日志。它还指示了 post-start 的执行。三行高亮显示的文本为波浪号、斜杠和章节 3。

**图 3-3** 显示钩子触发的执行日志

*   `kubectl get pods`

*   `kubectl get pod ha-nginx-pod-hooks`

*   `kubectl exec -it ha-nginx-pod-hooks -- /bin/bash`

#### PreStop

在容器终止（可能由于某些外部 API 请求或存活探针失败而发生）之前，任何配置的 `PreStop` 钩子都会被调用。假设你想在容器终止前执行某个命令；那么你可以使用 Pod 模板/规范中的 `spec.containers.lifecycle.preStop` 字段来指定该命令。

如果 `PreStop` 钩子失败，则会生成 `FailedPreStopHook` 事件。

### 容器可能处于哪些生命周期状态？

一个容器可能处于三种生命周期状态。

*   等待（waiting）状态

*   运行（running）状态

*   已终止（terminated）状态

最初，容器将处于 `等待` 状态，随后是 `运行` 状态，最后是 `已终止` 状态。

#### Waiting

这是任何容器的初始状态，如果容器处于此状态，则表示容器运行时仍在执行创建容器所需的某些步骤。假设容器运行时正在拉取镜像；这意味着此类容器的状态将显示为 `waiting`。

#### Running

如果容器处于此状态，则表示容器的等待状态已结束，现在容器运行正常。任何指定的 `postStart` 钩子都已成功完成。

#### Terminated

如果容器处于此状态，则表示容器的运行状态已结束，随后容器要么成功完成，要么由于某些问题而失败。

### 什么是 Init 容器？

Init 容器是一种特殊类型的容器。与普通容器不同，它们的设计目标始终是运行至完成并成功终止。Init 容器总是在 Pod 中的任何普通容器之前执行。

一个 Pod 可以包含一个或多个普通容器，以及一个或多个 Init 容器。如果你指定了多个 Init 容器，它们将按顺序一个一个地依次执行。

#### 如何将容器标记为 Init 容器？

在 Pod 模板/规格中，你可以通过指定 `spec.initContainers` 字段来添加一个 Init 容器。

#### Init 容器与普通容器有何不同？

如前所述，普通容器可以无限期运行，而 Init 容器则必须成功终止。一旦所有 Init 容器完成，普通容器才会启动。

你使用普通容器来托管你的应用程序。你使用 Init 容器在你的应用程序（或任何普通容器）启动之前运行设置任务。

#### 创建一个包含 Init 容器的 Pod

清单 3-3 展示了一个包含一个普通容器和一个 Init 容器的 Pod 对象。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-nginx-pod-init
  labels:
    app: ha-nginx-p-i
spec:
  containers:
  - name: ha-nginx-c-1
    image: nginx:1.10.1
    ports:
    - containerPort: 80
  initContainers:
  - name: ha-init-c-1
    image: busybox:1.28
    command: ['sh', '-c', 'echo ha-init-c-1 initContainers is running!']
清单 3-3
一个带有 Init 容器的 Pod
```

以下是每个字段的详细说明：

- `kind` 字段用于指定它是哪种 Kubernetes 对象，在本例中为 `Pod`。

- `spec.containers` 字段用于指定普通容器。

- `spec.initContainers` 字段用于指定 Init 容器。

你可以将清单 3-3 中显示的模板/规格代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。创建对象后，你可以执行以下命令来验证 Init 容器是否已启动，如图 3-4 所示：

![](img/606829_1_En_3_Fig4_HTML.jpg)

一个执行日志指示容器正在运行。两行高亮文本显示为波浪号、斜杠和第 3 章。

**图 3-4** 描述 Init 容器启动的执行日志

- `kubectl logs ha-nginx-pod-init -c ha-init-c-1`

此外，以下命令可用于验证 Init 容器是在普通容器之前创建的。在图 3-5 中，你可以看到 `ha-init-c-1` 容器（即 Init 容器）是在 `ha-nginx-c-1` 容器（即普通容器）之前创建的。

![](img/606829_1_En_3_Fig5_HTML.jpg)

一个标题为 events 的执行日志，指示容器的创建和启动过程。列标题依次为类型、原因、时间、来源和消息。

**图 3-5** 描述 Init 容器在普通容器之前启动的执行日志

- `kubectl describe pod ha-nginx-pod-init`

### 解释 Ephemeral 容器

Ephemeral 容器是特殊的容器，可以添加到正在运行的 Pod 中。

然而，在你考虑使用它们向正在运行的 Pod 添加另一个应用程序之前，请注意 Ephemeral 容器不适合运行应用程序，原因有两个：

- 它们不会自动重启。

- 无法保证它们会被分配所有必需的资源，也无法保证它们会被执行。

#### 指定 Ephemeral 容器的用途

Ephemeral 容器有很多用途。例如，你可以将它们添加到 Pod 中以执行管理任务，如调试、审计等。

在实际场景中，你可能需要检查容器或 Pod 内部发生了什么，以便更好地理解问题的根本原因。在这种情况下，Ephemeral 容器就非常方便，因为它们可以在运行时被添加到 Pod 中以进行调试。

#### Ephemeral 容器可以有自己的资源分配限制吗？

不可以，Ephemeral 容器不能拥有自己的资源分配限制。它们在 Pod 现有的资源限制内运行，并共享容器命名空间。

### 有哪些不同的多容器 Pod 模式？

有三种主要的多容器 Pod 模式：Sidecar、Adapter 和 Ambassador。

#### 什么是 Sidecar 容器，为什么需要 Sidecar 容器？

Sidecar 容器与主容器一起运行，允许你在不修改主容器代码库的情况下扩展其功能。此外，Sidecar 容器应用程序可以用与主容器应用程序不同的语言编写，从而提供了更大的灵活性。

这两个容器（主容器和 Sidecar 容器）共享诸如 Pod 网络接口、Pod 存储等资源。由于它们之间可以共享存储卷，主容器可以访问 Sidecar 容器的数据。

#### 什么是 Adapter 容器？

Adapter 容器的作用与适配器设计模式相同。它们用于转换主容器的输出。它们可以检查应用程序文件的内容、执行更新，然后将更新写回文件。

#### 什么是 Ambassador 容器？

Ambassador 容器用于代理从应用程序容器到其他服务的连接。Ambassador 容器在服务消费者和服务之间创建一个虚拟链接。

例如，与其从你的应用程序直接调用外部服务，不如让一个 Ambassador 容器位于你的应用程序和外部服务之间。你的应用程序调用 Ambassador 容器，然后由它去调用外部服务。这样做的好处是，如果你需要更改外部服务，则无需更改应用程序中的代码，从而提高了可移植性。

## Pods

在本节中，我们将介绍几个与 Pod 相关的问题和概念。Pod 是任何 Kubernetes 集群中最基本的单元，因此了解如何控制和管理它们非常重要。

### 什么是 Pod？

在 Kubernetes 中，Pod 是**最小且最基础的可部署单元**。在一个 Pod 内，你可以找到一个或多个容器，并且所有容器共享与该 Pod 关联的网络和存储。

**注意：** Pod 不是进程。相反，请将 Pod 视为一个环境或围栏，许多容器可以在其中运行。

### 一个 Pod 可以包含多个容器并在其内部运行吗？

是的，许多容器可以在同一个 Pod 中运行。在一个 Pod 内，你可以运行一个或多个普通容器、一个或多个 Init 容器以及一个或多个 Ephemeral 容器。