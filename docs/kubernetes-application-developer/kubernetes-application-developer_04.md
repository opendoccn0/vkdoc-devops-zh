# 2. 在 Kubernetes 上创建应用

在上一章中，你了解了 Kubernetes 及其架构，以及如何使用它和何时使用它。你还搭建了自己的 Kubernetes 集群，本书将全程使用该集群。如果你尚未创建集群，我强烈建议你返回上一章，尝试创建一个。

你已经搭建了集群，并安装了一个名为 `kubectl` 的命令行界面（CLI），它使你能够与集群交互并查看其运行状态。到目前为止，你只运行了构成集群的最基本服务。现在是时候在集群上部署一些应用了，还有什么比一个托管网页的简单 HTTP 服务器更好的选择呢？为此，我选择了一个基于 Apache 的 HTTP 服务器。

**注意：** 如果你已经在云上托管了一个 K8s 集群，那也是可行的，因为本质上它们是一样的。

现在，让我们进入本书最酷且有趣的部分：开始在 Kubernetes 上运行东西，并与之互动。你将慢慢起步，先创建小的独立应用，然后将其连接起来，最后达到一个阶段：每个应用都是一个运行着、用于完成特定任务的小型微服务。

## 创建 Apache HTTP 服务器

Apache HTTP 服务器是一个基于 HTTP 协议的开源服务器。它是一个非常简单但功能强大的应用，可以作为网站运行的引擎。图 2-1 展示了 HTTP 服务器的基本视图。

![]（images/511560_1_En_2_Chapter/511560_1_En_2_Fig1_HTML.jpg）

一幅服务器概览的插图。不同的浏览器，如 Chrome、Internet Explorer、Firefox 和 Oracle，通过 HTTP 连接到 HTTP 服务器。流量在 HTTP 连接中传输。

**图 2-1** HTTP 服务器概览

在开始之前，让我们遵循你已经学过的关于容器及其在 K8s 上运行的流程。该流程可总结如下。

* **容器镜像**用于运行容器（它是什么，以及如何获取它）。
* **CRE** 是*容器运行时环境*的缩写；它是容器驱动程序。
* **COE** 是*容器编排引擎*的缩写：它管理着成千上万的容器。

Apache HTTP 服务器是开源的，不属于任何组织；因此，它可以免费获取，并可以从 Docker Hub（[`https://hub.docker.com`]（https://hub.docker.com））下载，这是 Docker 组织提供的公共仓库，你可以从中获取所有流行的镜像。然而，组织通常避免从 Docker Hub 拉取镜像，因为他们有自己的私有仓库。私有仓库充当镜像的存储库，这些镜像包含工程团队开发的应用。

请注意，你不能完全信任从 Docker Hub 下载的镜像，因为任何人都可以创建账号并发布自己的镜像。要了解正在下载的是哪个镜像，请始终记住查看以下命令。

* `docker pull funfact` 命令从 Docker Hub 拉取镜像。它会找到一个名为 `funfact` 的镜像。该镜像是官方镜像，因为其前面没有任何用户名。因此，你可以完全信任此镜像。
* `docker pull Mario/funfact` 命令从 Docker Hub 拉取镜像，它会找到一个名为 `Mario/funfact` 的镜像。该镜像*不是*官方镜像，因为它是由 Mario 用户账号创建的，只有在你信任该用户时才应下载。
* `docker pull myplace.registry.com/funfact` 命令从第三方仓库 `myplace.registry.com` 拉取镜像。只有当你了解此仓库时才应下载该镜像。大多数私有仓库是锁定的，只有授权用户才能从中下载/上传镜像。

![]（images/511560_1_En_2_Chapter/511560_1_En_2_Fig2_HTML.jpg）

一幅展示 Docker 镜像中不同关系的插图。Docker Hub 与包含本地 MC 的节点 1 双向连接。节点 1 与包含私有 Docker 仓库的节点 2 双向连接。

**图 2-2** Docker 镜像

本书主要使用官方公共镜像，并将 Docker Hub 作为镜像的存储库。HTTP 服务器的官方镜像名称是 `HTTPD`，因此拉取 Docker 镜像的命令是 `docker pull httpd:2.4.46`。这里需要注意一件事：标签，它其实只是镜像的版本。由于你在冒号后指定了 `2.4.46`，因此此镜像的版本就是 `2.4.46`。这对应了其中服务器的版本。

你应该会得到类似这样的输出。如果你收到类似 *manifest not found* 的信息，则表示该镜像已不复存在，你可以尝试其他版本。即使你不指定任何版本，直接运行 `docker pull httpd`，它也能工作，因为会从名为 `latest` 的默认标签拉取镜像。输出类似于图 2-3。

![]（images/511560_1_En_2_Chapter/511560_1_En_2_Fig3_HTML.jpg）

一组用于运行 docker pull 程序的命令的显示。

**图 2-3** Docker pull



你已拥有在你的系统上运行所需软件的镜像。代码已存放在你的机器上，等待执行。

**注意**

如果在拉取镜像时，你的系统崩溃或网络中断会怎样？命令会失败，但当你重新联网后再次运行该命令时，它会重新拉取整个镜像吗？这个问题的答案是：一个镜像由多个层组成，每个层都是一个独立的镜像，拥有自己的摘要和 sha256 签名。当再次执行命令时，只会下载剩余的层/镜像。这是 Docker 最强大的特性之一。

请记住，K8s 是一个管理器，而 Docker 是 CRE 所支持的 K8s 运行时之一。你在这里执行的步骤有助于理解 K8s 的工作原理，但在实际环境中并非必需。了解了这一点，让我们看看如果通过 Docker 手动启动容器会发生什么。要启动容器，请运行 `docker run -it --rm httpd:2.4.46`，如图 2-4 所示。

![](img/511560_1_En_2_Fig4_HTML.jpg)

*图 2-4* Docker run

如果你看到了类似于图 2-3 的内容，那么恭喜你，你已经成功启动了本书中的第一个容器。尽管它没有做太多事情，但这没关系。运行该命令可能还会控制你的终端。要收回控制权，请按下 `Ctrl+C`，它就会优雅地退出并释放控制。`-it` 参数意味着容器的标准输入是你的键盘。另一方面，`-rm` 指的是在容器终止后将其移除（垃圾清理）。

由于你不再需要该镜像，请通过 `docker rmi` 命令将其移除，如图 2-5 所示。

![](img/511560_1_En_2_Fig5_HTML.jpg)

*图 2-5* Docker rmi

下面总结一下这些步骤。

1.  确定要为 HTTPD 拉取的镜像名称。
2.  从 Docker Hub 拉取镜像。
3.  为该镜像创建一个容器。
4.  终止容器。
5.  由于不再需要，移除该镜像。

哇，你在这里做了很多工作。拍拍自己的肩膀吧。:) 现在，让冠军 K8s 登场，用一个命令为你完成所有工作，抢尽风头。在 Kubernetes 上创建 HTTPD 容器/ Pod 的命令是 `kubectl run my apache --image=httpd:2.4.46`。

一旦你运行此命令，你应该会看到类似 `Pod myapache created` 的信息。在进一步学习之前，让我们了解一下什么是 Pod，以及它与容器的区别。Pod 本质上是一组志同道合的容器的集合。容器内运行的进程有时可能需要一些帮助，可能是在其整个生命周期内，也可能是在其启动时。此外，可能会出现多个进程需要彼此紧邻并像在同一个主机上一样进行通信的情况。你可以将多个服务打包到一个 Pod 中，每个服务在其自己的容器中运行，以提供此类功能。在不同容器内运行的每个服务都可以通过 localhost 进行通信。这难道不棒吗？

现在，让我们转到检查 Pod 状态的部分。要获取状态，请运行 `kubectl get pods myapache` 命令。你应该会得到类似于图 2-6 的输出。

![](img/511560_1_En_2_Fig6_HTML.jpg)

*图 2-6* 获取 Pod 状态

**注意**

如果你是 Kubernetes 新手，我建议你通读一下记录了 K8s 中所有常用命令的速查表。你可以在 [`https://kubernetes.io/docs/reference/kubectl/cheatsheet/`](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) 找到它。

此命令的输出会告诉你 Pod 的简要状态。大多数输出不言自明。`RESTARTS` 列显示的是 Pod 到目前为止的重启次数。`AGE` 列表示 Pod 创建以来经过的时间。让我们进入更详细的环节，通过 `kubectl describe pod myapache` 命令查看更多 Pod 的详细信息。你应该会看到类似于图 2-7（仅最后一部分）的输出。

![](img/511560_1_En_2_Fig7_HTML.jpg)

*图 2-7* 描述 Pod

输出的其他部分将在本书后面介绍，但现在，我们关注最后一部分，它为你提供了 Pod 的事件。总结这些事件，K8s 执行了你之前手动执行的操作：选择一个运行 Pod 的节点，从 Docker Hub 拉取镜像，并启动容器。

现在，让我们访问服务并检查它是否正常工作。让我们使用端口转发技术来访问 Pod。请注意，这种访问 Pod 内运行服务的方式仅用于开发目的，不应用于生产环境。K8s 使用端口转发技术将所有来自 localhost（你的机器）的流量转发到容器。尝试运行 `kubectl port-forward myapache 8080:80` 命令，该命令会将所有来自你机器 8080 端口的流量转发到容器的 80 端口。打开你的浏览器并尝试访问服务器。你应该会看到类似于图 2-8 的输出。

![](img/511560_1_En_2_Fig8_HTML.jpg)

*图 2-8* Apache 服务器

如果你看到了类似于图 2-7 的内容，恭喜你，你已成功访问了服务器。返回终端并按下 `Ctrl+C` 以优雅地退出 `kubectl` 的端口转发工具。最后，使用 `kubectl delete pod myapache` 删除你为本次练习创建的 Pod。



## 创建一个基于 Java Tomcat WAR 的服务器

现在你已经了解了 Kubernetes 如何创建一个 Pod，以及创建 Pod 所需执行的任务。K8s 为了让 Pod 进入运行状态而执行的任务对于理解至关重要，因为它们有助于调试 Pod 可能崩溃且无法启动的场景。当你继续创建其他服务时，可以跳过之前通过 Docker 命令手动执行的步骤，因为这些仅用于学习目的，并非必需。

Tomcat 是另一种流行的 Java 应用服务器。它运行一个 Java 虚拟机（JVM），并提供基于 Java 的 Web 应用的渲染功能。与 HTTPD 一样，它的镜像可以在 Docker Hub 上获得。本练习使用 `tomcat:10-jdk15` 镜像。让我们通过 `kubectl run mycat --image=tomcat:10-jdk15` 命令在 K8s 集群上部署一个 Tomcat 服务器。命令执行后，K8s 会使用命令中指定的镜像创建一个 Pod。

根据网速的不同，Pod 可能需要一些时间才能进入运行状态，因为拉取镜像需要时间。如果你使用 `kubectl get pods mycat`，可能会看到 `ContainerCreating` 状态，这意味着容器尚未启动。

如果你好奇 K8s 正在做什么，可以尝试运行 `kubectl get events` 命令。由于这是一个全局范围的命令，你会获得大量信息，但目前请只关注输出底部看到的信息。你应该会看到类似于图 2-9 的内容。

![](img/511560_1_En_2_Fig9_HTML.jpg)

显示 Kubernetes 事件命令的屏幕。

**图 2-9** Kubernetes 事件

那么现在，根据这个输出，可以非常清楚地了解 K8s 当前正在做什么，以及每个步骤具体花费了多长时间。现在让我们让这个练习变得有趣一些。在上一个练习中，你运行了一个 HTTPD 服务器，但并没有在上面托管任何内容，所以对于 Tomcat，让我们添加一个包含示例 Web 应用的 WAR（Web 应用归档）文件。你可以在 [`https://tomcat.apache.org/tomcat-7.0-doc/appdev/sample/sample.war`](https://tomcat.apache.org/tomcat-7.0-doc/appdev/sample/sample.war) 获取示例 WAR 文件。

你可以下载 WAR 文件并将其放在本地机器的某个位置。请记下 WAR 文件在你机器上的存放位置。在继续之前，让我们讨论几个事情。

1.  运行 Pod 的镜像是 Tomcat 服务器的原始镜像，不包含示例 WAR 应用。
2.  你希望在此用例中，WAR 示例应用存在于容器内部。如何实现？

解决这个问题的一种方法是创建一个包含 Tomcat 和示例应用 WAR 文件的新镜像。但如果需要更改 WAR 文件，或者你想在 Tomcat 上托管另一个应用（WAR 文件），那该怎么办？那时你需要再创建一个包含那个 WAR 文件的新镜像。显然，这种方法不具备可扩展性。

为了解决这个问题，你可以利用 Kubernetes 中的卷（Volumes）概念。使用卷，你可以将所需的文件挂载到 Pod 上。这种方法将容器镜像与特定的应用文件解耦，因为镜像是标准的 Tomcat 服务器，而应用文件则通过卷挂载成为容器的一部分。

让我们在 K8s 中创建一个卷，然后将其与 Pod 关联。首先，你必须在 K8s 中创建一个持久卷（PersistentVolume）。你可以通过一个类似如下的 YAML 文件来做到这一点。

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-vol
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: ""
```

这里你正在创建一个具有 `hostPath` 的持久卷（PV）。请注意，在测试和开发场景中，允许使用 `hostPath`，但它不适合用于生产环境。随着学习的深入，我也会解释 PV 的来源。在 `path` 键中，值应该是你想要挂载的系统路径。现在运行 `kubectl create -f PV.yaml` 命令，其中 `PV.yaml` 是 YAML 文件的名称。PV 创建完成后，让我们创建一个声明（Claim）你刚刚创建的 PV 的持久卷声明（PersistentVolumeClaim）。

这是一个 PVC YAML 示例。

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```

如果你仔细观察，会发现 PVC 中无需任何修改。你可以直接复制并创建它。K8s 负责寻找一个满足此 PVC 要求的 PV。这是通过匹配 `storageClassName` 字段来完成的。你可以通过 `kubectl create -f PVC.yaml` 命令来创建此 PVC，其中 `PVC.yaml` 是包含相同内容的文件名。让我们检查一下新创建的 PV 和 PVC 的状态。

![](img/511560_1_En_2_Fig10_HTML.jpg)

显示持久卷内容的屏幕。内容为名称、容量、访问模式、回收策略、状态、声明、存储类、原因和存在时间。

**图 2-10** 持久卷

*   `kubectl get PV local-vol`：在这段代码片段中，注意 STATUS 列的值为 Bound，这意味着某个 PVC 已经声明了该 PV。图 2-10 展示了这一点。

![](img/511560_1_En_2_Fig11_HTML.jpg)

显示持久卷声明内容的屏幕。内容为名称、状态、卷、容量、访问模式、存储类和存在时间。这些内容的值分别是：local-pv-claim、Bound、local-vol、10Gi、RWO、manual 和 7m15s。

**图 2-11** 持久卷声明

*   `kubectl get PVC local-pv-claim`：在这段代码片段中，注意 VOLUME 列的值为 `local-vol`，这表明 K8s 能够通过 STORAGECLASS 字段在 PV 和 PVC 之间建立链接。图 2-11 展示了这一点。

你已经完成了为 K8s 集群设置一个指向本地系统 `hostPath` 的卷。让我们尝试将它挂载到你之前创建的 Tomcat Pod 上；但首先你必须学习另一个概念。使用 YAML 文件来创建 Pod，就像你之前通过 YAML 文件（而非命令）创建 PV 和 PVC 一样。虽然使用命令听起来不错，但试想一下，当一个应用需要安装到数百个 K8s 集群上时，每个集群上运行的应用都有不同的值和环境变量。那么，你将为每个环境创建不同的命令集，这就成了一个可扩展性问题。

为了克服这个问题，你可以创建一组 YAML 文件和一个利用 `sed` 和 `awk` 命令强大功能的脚本。这种组合可以根据环境在 YAML 文件中更改值。这样，你的部署系统再次变得可扩展。自己开发这样的模板系统是一种方法，另一种方法是使用另一个强大的工具，叫做 Helm。

Helm 是一个开源工具，它将应用 YAML 以图表的形式存储，这些图表的值在应用部署时提供。Helm 仓库包含大量图表，每个图表代表一个可以部署在 Kubernetes 集群上的应用。Helm 自带自己的 CLI，其用法与 `kubectl` 非常相似。



Kubernetes 生态系统接受通过基于 YAML 的文件来部署对象（如 Pod）。这些 YAML 文件是声明式的，部署实体（可以是 CI（持续集成）系统或工程师）在其中提供要部署的应用程序以及支持部署的其他必要参数。

YAML 可以被模板化并具有可扩展性，提供给变量的值可以被解耦，并通过诸如`sed`或`awk`之类的字符串操作工具注入。你可以自由地为自定义应用程序维护 YAML 文件，或为其创建 Helm Chart，并使用 Helm 框架进行模板化。

**注意**：本章开头创建了一个示例 Tomcat Pod。在通过 YAML 创建 Pod 之前，请使用`kubectl delete pod mycat`命令删除现有的 Pod。

通过了解 YAML 在 K8s 生态系统中的使用方式，让我们为带有 PVC 挂载的 Tomcat Pod 创建一个 YAML。

```
apiVersion: v1
kind: Pod
metadata:
  name: mycat
spec:
  volumes:
  - name: war-files
    persistentVolumeClaim:
      claimName: local-pv-claim
  containers:
  - name: mycat
    image: tomcat:10-jdk15
    ports:
    - containerPort: 8080
      name: "tomcat-server"
    volumeMounts:
    - mountPath: "/usr/local/tomcat/webapps"
      name: war-files
```

以下描述了每个字段。

- `apiVersion` 是找到此对象（Pod）所使用的 Kubernetes API 版本。
- `kind` 是提供详细信息的对象类型。本例中为 Pod。
- `metadata` 包含诸如 Pod 名称等详细信息。它还可以包含 Pod 应在的命名空间（思考一下什么是命名空间）。这将在本书后面出现，所以现在不必担心这部分。:)
- `spec` 是“实打实”的部分，描述了 Pod 的规格。`containers`部分必不可少，并且由于你想要挂载卷，因此也有该部分。
    - `volumes` 包含需用作卷的 PVC 的详细信息。
- `containers` 包含诸如创建容器所需的镜像名称等详细信息。`ports`部分指明了需要暴露哪个容器端口（Tomcat 运行在 8080 端口）。`volumeMounts`部分引用了你在`volumes`部分（第 4.a 点）定义的卷名称，而`mountPath`则指明了卷在容器内的挂载路径。由于 Tomcat 从`/usr/local/tomcat/webapps`读取 WAR 文件，因此我们将卷挂载到了该目录。

现在你已经了解了 Tomcat Pod 的 YAML，并且由于 PV 和 PVC 已在集群上创建好，让我们运行`kubectl create -f pod.yaml`命令，其中`pod.yaml`包含了 Pod 的规格。

将你之前下载的示例 WAR 应用程序复制到本地系统目录。请记住，此目录作为卷挂载到了容器上。一旦 Pod 状态显示为“运行中”，你就可以看到一切正常运作。让我们使用端口转发，通过`kubectl port-forward mycat 8080:8080`命令访问本地主机的 Tomcat 服务器。打开浏览器并输入`http://127.0.0.1:8080/sample/`。你应该会看到类似于图 [2-12]（#511560_1_En_2_Chapter.xhtml#Fig12）的内容。

![](img/511560_1_En_2_Fig12_HTML.jpg)

一个显示 Tomcat 服务器的屏幕。显示的内容如下：Sample Hello World 应用程序。这是用于演示源代码的示例应用程序的主页。下面提供了用于执行 JSP 页面和 Servlet 的链接。

**图 2-12** 在 Tomcat 上运行的示例应用程序

恭喜！你已经成功在运行于 K8s 的 Tomcat 服务器上托管了一个示例应用程序。

可以认为，你现在已经知道如何在 Kubernetes 集群上部署应用程序，以及如何使用持久卷的概念为应用程序挂载卷。但是，当工作负载以容器形式运行时，不同的工作负载通常希望在彼此之间发送和接收信息。在原生编程语言中，这被称为进程间通信（IPC），即一个进程从另一个进程获取信息。与此类似，在容器世界中，当每个容器代表一个微服务时，它们可能需要相互通信以共享信息。对于这种情况，有 RPC（远程过程调用），调用者发出请求，并从接收者那里得到包含某些数据的响应。gRPC 是一个功能强大、高效、语言无关且快速的 RPC 系统。



## 创建 gRPC 服务器

在创建 gRPC 服务器之前，我们先讨论一下 gRPC 及其与基于 REST 的服务器的不同之处。gRPC 基于 proto 概念工作，用户必须创建一个文件来描述 RPC 以及 RPC 所需的输入和输出消息。

可以把它看作是 RPC 开发者描述 RPC 名称和属性的蓝图。一旦开发者创建了 proto 文件，protoc 编译器就可以用任何所需语言生成客户端和服务器。关于 RPC，可以总结如下几点：

-   它与编程语言无关。
-   它抽象了代码生成过程，因为客户端/服务器是自动生成的。
-   proto 文件是人类可读的，注释可以使其更加友好。

客户端可以是 Python 库，服务器可以是 Golang。gRPC 运行在 HTTP2 上，支持 TLS 进行安全通信，速度比 REST 快八倍。数据格式不是 JSON，而是协议缓冲区，它会转换为开发者在 proto 中定义的消息。无论开发者为 RPC 创建何种消息，协议缓冲区都会相应地序列化/反序列化。此系统的一个缺点是，服务器无法通过像 `CURL` 这样的工具进行测试（而 REST 服务器可以）。gRPC 服务器始终需要客户端库才能与之通信。图 2-13 概览了 gRPC。

![](img/511560_1_En_2_Fig13_HTML.jpg)

gRPC 概览示意图。公共的 proto 文件通过 protoc 生成两组自动生成的客户端库。Python gRPC 客户端通过请求 protobuf 消息连接到 Go gRPC 服务器，从服务器到客户端的连接通过响应 protobuf 消息发生。

**图 2-13** gRPC 概览

了解了这些概念之后，让我们尝试创建一个基础的 gRPC 服务器，其中包含一个 RPC，当客户端调用它时，该 RPC 会返回一条 "Hello world" 消息。此完整示例可从 GitHub 仓库克隆，地址为 [`https://github.com/prateek2408/BookExamples/tree/main/gRPC`](https://github.com/prateek2408/BookExamples/tree/main/gRPC)。

由于 proto 是一切的基础，让我们尝试创建一个包含以下内容的 proto 文件：

```
syntax = "proto3";
package myfirstrpc;
// 一个包含所有 RPC 的示例服务。
Service MyService{
// RPC 的定义。
rpc MyFunc() returns (StringMessage) {}
// RPC 被调用时返回的消息。
message StringMessage {
string  reply = 1;
}
```

这个 proto 很简单：创建一个服务。在该服务内部，创建一个名为 `MyFunc` 的 RPC，它不接受任何输入。当被调用时，它会返回一个 `StringMessage`。

proto 部分完成后，让我们为其创建一个服务器。对于服务器，我们使用 Golang。请记住使用 `protoc 编译器`将此 proto 转换为 Golang 代码。由于本书专注于云实践，我们不浪费时间安装 protoc 及其依赖项。相反，我们使用一个已为您安装好所有内容的 Docker 镜像。假设在您的 `PWD`（当前工作目录）中有一个名为 `hello-world.proto` 的 proto 文件。`PWD` 是终端中的一个特殊环境变量。它包含用户当前指向的目录的绝对路径。运行以下命令：

```
docker run -it --rm -v $PWD:/opt/helloworld -w /opt/helloworld prateek2408/protoc-go
```

该镜像来自 Docker Hub，位于我的用户名下。如果您好奇此镜像包含什么，请前往 [`https://github.com/prateek2408/DockerImages/blob/main/protoc-go/Dockerfile`](https://github.com/prateek2408/DockerImages/blob/main/protoc-go/Dockerfile) 查看详情。运行此命令后，您会进入容器，您的 proto 文件会被挂载到 `/opt/` 目录。运行以下命令为 `hello-world.proto` 生成 Go 库：

```
protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=.  hello-world.proto
```

此命令只需几秒钟；完成后，您会看到目录中创建了许多文件。protoc 部分已完成，您可以安全地关闭容器并通过输入 `exit` 返回。

![](img/511560_1_En_2_Fig14_HTML.jpg)

协议缓冲区输出的命令内容展示。

**图 2-14** 协议缓冲区输出

图 2-14 显示创建的文件都包含相似的字符串 `pb`，它代表 *protocol buffer（协议缓冲区）*。

在继续之前，关于 proto 有一件事需要注意：它并非与 gRPC 绑定。协议缓冲区可用于所有支持它的应用程序，gRPC 只是其中之一。这就是为什么您添加了包含 gRPC 的标志，以告诉 protoc 生成特定的 gRPC 库。

现在您已完成自动代码生成部分。让我们编写一个 `main.go` 文件来调用 gRPC 服务器并启动它。您可以从 GitHub 仓库获取 `main.go` 文件，地址为 [`https://github.com/prateek2408/BookExamples/blob/main/gRPC/server/main.go`](https://github.com/prateek2408/BookExamples/blob/main/gRPC/server/main.go)。

这是一个基础示例，您尝试通过 protoc 创建的文件调用 gRPC 服务器，并在 2408 端口以不安全的方式启动它。如果您有 SSL 证书，则可以创建一个支持 SSL 的 gRPC 服务器。现在让我们看看能否运行您创建的服务器。一个 Docker 镜像构建了 Go 代码。我们来运行它：

```
docker run -it --rm -v $PWD:/opt/myrpc -w /opt/myrpc golang bash
```

由于您再次位于 Docker 容器 shell 中，让我们通过 `go build -o myserver server/main.go` 命令构建应用程序。命令完成后，您会在目录中获得一个名为 `myserver` 的二进制文件。尝试通过 `./myserver` 执行它，看看是否工作。如果一切顺利，您会看到类似图 2-15 的内容。

![](img/511560_1_En_2_Fig15_HTML.jpg)

Golang 服务器的命令和内容展示。

**图 2-15** Golang 服务器

恭喜，您的服务器已经启动并运行。按 `Ctrl+C` 终止它，然后退出容器 shell 并返回您的系统环境。您已经拥有了一个由 proto 创建的 gRPC 服务器。左侧部分展示了如何将其打包并在 K8s 中作为容器运行。现在是时候构建一个镜像了，为此，您需要创建一个 Docker 实用程序能够理解的 Dockerfile。

以下是 Dockerfile 的内容：

```
FROM golang
ADD . /opt/myrpc
WORKDIR /opt/myrpc
RUN  go build -o myserver server/main.go
FROM ubuntu
WORKDIR /myrpc/
COPY  --from=0 /opt/myrpc/myserver .
EXPOSE 2408
CMD ["./myserver"]
```

注意这里做了什么。它在 Dockerfile 中使用了多阶段构建。多阶段构建是一个过程，您在其中创建一个临时容器来构建您的项目。在此案例中，二进制文件是最终生成的产物。Golang 是一种低级编程语言，运行应用程序只需要二进制文件，而不需要源代码。这个临时 Docker 容器正在执行您之前手动构建二进制文件时所做的工作。

一旦二进制文件构建完成，使用一个非常小且不包含其他任何内容的 Ubuntu 镜像来承载该二进制文件。通过 `docker build -t myrpc -f Dockerfile` 命令构建此镜像。

默认情况下，`docker build` 会在您的目录中搜索名为 `Dockerfile` 的文件。如果您的文件名不同，可以通过 `-f` 命令行参数指定它。指定文件名以确定构建镜像时使用的是哪个文件，这是一个好习惯。

构建镜像可能需要一些时间。完成后，运行 `docker images` 命令，您应该能够看到如图 2-16 所示的镜像。

![](img/511560_1_En_2_Fig16_HTML.jpg)

Docker 镜像的展示。文本分成四组，如下所示：`myrpc`，`latest`，`2d8444f980e8` 和 `5`。

**图 2-16** Docker 镜像



如果你能够看到图 2-16 中所示的图片，那么恭喜你终于成功了。你已经亲手从零开始创建了本书中的第一个应用，并将其打包为 Docker 容器。验证镜像总是一个好习惯，让我们通过 `docker run -d --name mycon myrpc` 命令来运行该镜像。这将在分离模式下创建一个容器，因此控制台会立即交还给你。让我们通过运行 `docker logs mycon` 命令来查看容器的日志。你应该会看到类似于图 2-17 所示的日志。

![](img/511560_1_En_2_Fig17_HTML.jpg)

Docker 容器的显示。内容为：`root@dummy-machine:$ docker logs mycon`，gRPC 服务器在端口 `2408` 上启动。

**图 2-17** Docker 容器

这表明 gRPC 服务器已经在容器中启动并运行。由于验证已完成，让我们通过 `docker rm -f mycon` 命令删除容器。所有验证都已完成。接下来，让我们进入最核心的部分：将其作为 Pod 在 K8s 中运行。

开始为其创建 YAML。该 YAML 可以在 [`https://github.com/prateek2408/BookExamples/tree/main/gRPC/pod.yaml`](https://github.com/prateek2408/BookExamples/tree/main/gRPC/pod.yaml) 找到。

在创建 Pod 之前，你应该做的第一件事是进行预演（dry run）。预演是一个模拟创建对象整个流程的过程，目的是确保 YAML 没有问题。在 K8s 中创建对象之前进行预演是一个好习惯。要执行预演，只需在命令中添加 `--dry-run=client`，使其看起来像这样：`kubectl create --dry-run=client -f pod.yaml`。

![](img/511560_1_En_2_Fig18_HTML.jpg)

预演的部分截图。截图由多行代码组成。在第一条注释 `cat pod.yaml` 之后（该注释列出了应用版本和元数据），显示了预演的命令行。命令如下：`kubectl create --dry-run=client -f pod.yaml`，输出为 `pod/myrpc created (dry run)`。

**图 2-18** Kubectl 预演（Dry run）

一切都很标准，但请注意，你已经将镜像拉取策略（`imagePullPolicy`）设置为 `IfNotPresent`。这是因为你指定容器的镜像已在系统上存在，因此 K8s 不必在任何注册中心（本例中为 Docker Hub）中搜索该镜像。如果你不更改此设置，K8s 可能会提示在注册中心中未找到该镜像，因为这是你在本地创建的，不会存在于 Docker Hub 中。

让我们运行 `kubectl create -f pod.yaml` 命令，让 K8s 为其创建一个 Pod。通过 `kubectl get pods myrpc` 命令验证 Pod 的状态。一旦状态变为 `Running`，你可以通过 `kubectl logs myrpc` 命令查看日志，这些日志与你之前通过 Docker 手动创建容器时看到的日志相同。

![](img/511560_1_En_2_Fig19_HTML.jpg)

Kubernetes Pod 的部分截图。列标题分别是：`NAME`、`READY`、`STATUS`、`RESTARTS` 和 `AGE`。每列对应的值为：`myrpc`、`1/1`、`Running`、`0`、`16s`。

**图 2-19** Kubernetes Pods

你现在已经了解了 Docker 和 Kubernetes 及其各自的角色和职责。但旅程尚未结束。客户端还未创建。gRPC 客户端正在向此服务器在端口 `2408` 上发起请求，并收到 `hello-world` 作为响应。因此，我们现在进入客户端创建部分。

要创建客户端，你需要再次使用 `protoc`。运行 Docker 容器，并挂载 proto 文件所在的路径。

```
docker run -it --rm $PWD:/opt/ protoc bash
```

这一次的区别在于，你需要告诉 `protoc` 二进制文件生成 Python 库，而不是 Golang 库。以下是生成 Python gRPC 文件的命令。

```
python3 -m grpc_tools.protoc -I.  --python_out=. --grpc_python_out=. hello-world.proto
```

你之前已经创建了许多 `pb` 文件，但这次文件扩展名为 `.py`，表明它们是 Python 文件。让我们创建一个简单的 Python 文件，调用生成的客户端库，并将从 RPC 获取的内容打印为输出。一个示例 Python 客户端位于 [`https://github.com/prateek2408/BookExamples/tree/main/gRPC/client/client.py`](https://github.com/prateek2408/BookExamples/tree/main/gRPC/client/client.py)。

既然你已经知道如何验证，那么我们来创建 `Dockerfile`，用于构建包含 Python gRPC 客户端的镜像。`Dockerfile` 位于 `Dockerbuild-client` 仓库下。通过以下命令为客户端构建 Docker 镜像。

```
docker build -t myrpc-client -f Dockerbuild-client
```

镜像已构建完成，接下来我们将其作为 Pod 托管到 K8s 中。让我们为客户端 Pod 创建另一个 YAML。

```
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  containers:
  - name: client
    image: myrpc-client
    env:
    - name: SERVER_URL
      value: "CLUELESS"
```

请注意 `SERVER_URL` 环境变量，它被设置为 `CLUELESS`，因为你现在还不清楚这里应该设置什么。:）别担心。让我们现在修复这个问题。要修复它，我们需要讨论一下 K8s 中 Pod 之间如何进行通信。

在 K8s 中，存在一个称为服务（Service）的概念。服务是你给 Pod 起的一个名称，你可以通过该服务名称从集群内部访问该 Pod。每个 K8s 集群中都部署了 Kube-DNS 服务，它能够将服务名称解析为其内部 IP 地址。例如，如果你的服务名称是 `Mario`，那么它可以通过 `Mario.svc.kubernetes.cluster.local` 访问。很简洁，对吧！但有一个问题：你从未为 gRPC 服务器 Pod 创建过服务。既然现在你知道了服务，那么让我们来创建一个。你的用例需要用到它。

```
apiVersion: v1
kind: Service
metadata:
  name: mycat-service
spec:
  selector:
    app: mycat
  ports:
  - protocol: TCP
    port: 80
    targetPort: 9376
```

这个 YAML 为你的 Pod 在 K8s 集群中创建了一个服务，K8s 通过匹配标签（Labels）来映射一切。请注意，你已经设置了与服务器 Pod 相同的标签，这样 K8s 就能匹配它并将此服务对象附加到该 Pod 上。听起来合理，对吧？让我们通过 `kubectl create -f mycat-service-svc.yaml` 命令创建服务 YAML。然后，运行 `kubectl get svc mycat-service` 查看服务的状态。根据你在 Pod 和服务 YAML 中指定的端口，TCP 协议的 `2408` 端口被暴露，K8s 的职责就是将到达该服务 `2408` 端口的流量路由到相应的容器。

如果你有兴趣了解更多关于 K8s 中服务的信息，请访问 [`https://kubernetes.io/docs/concepts/services-networking/service/`](https://kubernetes.io/docs/concepts/services-networking/service/)。

现在回到 `CLUELESS` 这个问题上，因为你知道这里应该设置什么了。以下是更新后的 YAML。

```
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  containers:
  - name: client
    image: myrpc-client
    env:
    - name: SERVER_URL
      value: "mycat-service.svc.kubernetes.cluster.local"
```

直接通过 `kubectl create -f python-hello-world.yaml` 命令创建此 Pod，并通过 `kubectl get pods python-client-hello-world` 命令检查其状态。如果它正在运行，使用 `kubectl logs python-client-hello-world` 命令查看日志。日志应该会显示 RPC 响应，如图 2-20 所示。

![](img/511560_1_En_2_Fig20_HTML.jpg)

`kubectl logs` 的截图。输出为：`root@dummy-machines:$ kubectl logs python-client-hello-world -- Hey there`。

**图 2-20** kubectl logs

恭喜你，你刚刚亲手用 Golang 创建了一个 gRPC 服务器，用 Python 创建了一个客户端，并将它们托管到了你的集群上。你现在已经是个专家了！



## 为 Kubernetes 创建应用的差异

到目前为止，你已经在 Kubernetes 上开发和部署了多个应用程序。如果你留意步骤和流程，就会发现所有应用都大同小异。但这并不意味着始终如此。让我们通过用例策略来理解这一点。在本章的上一节中，你创建了一个 Python gRPC 客户端。该客户端一直运行，并每隔 5 秒持续向服务器发送请求。这意味着客户端持续要求从服务器获取结果。如果 Python 客户端只需要调用服务器一次，那会怎样呢？

在 K8s 中，每个实体都被视为一个对象。Kubernetes 支持多种不同类型的对象。每个 YAML 中的 `Kind` 字段定义了要创建的对象类型。你已学习过的对象包括 `Pods`、`Services`、`PV` 和 `PVC`。现在，让我们更深入地进入对象世界，看看有哪些可用对象以及它们的目的。

![](img/511560_1_En_2_Fig21_HTML.png)

**图 2-21** – 对象

### 对象

*   **Pod**：这是最基本的粒度单位，它可以包含一组需要托管在 K8s 集群上的容器。几乎所有其他对象都间接使用 `Pod`，因为它是所有事物的核心。
*   **Service**：该对象不创建容器，而是创建一个映射，以便通过为指定协议定义的端口上的名称来访问另一个对象。
*   **ReplicaSets**：在旧版本的 K8s 中，用户创建 `ReplicationControllers` 来确保运行多个重复的 `Pod`，以处理故障转移并为应用程序提供弹性。`ReplicationControllers` 不再对用户暴露，而是作为 `Deployment` 的一部分。
*   **Deployment**：该对象位于 `ReplicationController` (`RC`) 之上，用于创建 YAML 中定义的多个 `RC`。`RC` 在内部创建 `Pods`，因此概念仍然相同（即为 `Pod` 中运行的应用程序提供高可用性和弹性）。
*   **PersistentVolume (PV)**：你在前面的子章节中创建了 `PV`，用于将主机系统上的路径作为卷挂载到 `Pod`。
*   **PersistentVolumeClaim (PVC)**：要声明一个 `PV`，你使用 `PVC`，并且无论你在 `storage class` 字段中提供什么值，都会根据该值选择合适的 `PV`。
*   **Job**：该对象创建一个 `Pod`，其目标是 `Pod` 内部的服务只需运行一次，类似于一次性任务。
*   **CronJob**：类似于 `Job`，但内置了 Linux cron 系统。它有助于在用户指定运行的时候运行该任务。当你希望每天或每小时调度 `Pod` 运行时，可以考虑使用它。
*   **ConfigMap**：所有应用程序都需要一个配置或初始化文件来启动。这些文件包含特定于环境的内容，例如数据库详情、日志级别和应用特定标志。K8s 提供了一个内部系统来将你的应用配置存储在 `ConfigMap` 对象中。
*   **Secrets**：敏感值应存储在加密系统中。为此，你可以使用 `Secrets`。（加密方式是 base64，因此并非十分高级。如果信息高度敏感，建议改用外部 vault 服务。）
*   **Namespaces**：这个 Kubernetes 对象会隔离为一个软件栈创建的所有对象。你可以使用 `Namespaces` 来创建多个环境，例如预发布环境、开发环境和生产环境。你可以使用命名空间来隔离不同的部门。在一个组织中，部门可以是人力资源、行政、财务和研发，每个部门都可以有一个命名空间。可以基于角色访问控制（RBAC）在命名空间级别进行设置。如何使用完全由你决定，但核心概念是将所有相似的对象分组到一个命名空间中。

所有重要的对象都已列出；如果试图列出所有可用的对象，那将是无穷无尽的列表。请记住，`Pod` 是 K8s 的构建块，因此你可能会在许多对象内部找到 `Pod`。既然你对对象有了一定了解，让我们回到问题陈述（即，是否可以为基于 Python 的 gRPC 客户端选择更好的对象）。工程团队已决定，针对 Hello World 应用程序，Python gRPC 客户端只需运行一次，你需要做出更改。让我们创建一个不同类型的对象来满足我们的需求。

基于你对对象的了解，最合适的是 `Job` 对象，因为它运行一个 `Pod`，其意图是执行一次性任务。让我们对 Python 客户端 YAML 进行如下修改。

```yaml
apiVersion: v1
kind: Job
metadata:
name: client
restarts: 2
spec:
containers:
- name: client
image: myrpc-client
env:
- name: SERVER_URL
value: "mycat-service.svc.kubernetes.cluster.local"
```

如你所见，对象种类现在已更改为 `Job`。此外，YAML 中的 `RestartCount` 指定了如果对象中指定的 `Pod` 失败，K8s 是否需要重试运行该任务。你将其设置为 6，这意味着如果 `Pod` 在执行期间崩溃，K8s 会重新启动它，但最多六次。之后，它将被标记为失败。另请注意，已经存在一个 `Pod`，因此让我们通过 `kubectl delete -f python-gRPC-client.yaml` 命令删除旧的。最后，通过 `kubectl create -f python-gGRPC-client-job.yaml` 命令创建一个 `Job` 对象。

![](img/511560_1_En_2_Fig23_HTML.jpg)

**图 2-23** – Pod 概况（运行中）

![](img/511560_1_En_2_Fig22_HTML.jpg)

**图 2-22** – Job 概况

太棒了，现在全部完成了。通过 `kubectl get jobs python-grpc-client-job` 命令检查状态，你应该会看到类似于图 2-22 的内容。一切正常，因为 job 正处于运行阶段，但尚未完成。请记住，由于 job 内部会创建一个 `Pod`，因此当你使用 `kubectl get pods` 时，你会看到该 job 对应的 Pod。但是当系统中有许多 `Pods` 时，如何确保哪个 `Pod` 代表你的 job 呢？让我们来建立映射关系。

要开始将你的 job 与其对应的 `Pod` 进行映射，你必须像遍历树一样遍历系统，请遵循以下步骤。

1.  运行 `kubectl describe pod python-grpc-client` 命令。重点关注图 2-24 中显示的部分。

这里显示的是附加到你创建的 job 上的 `Pod`。

1.  运行 `kubectl get pod` 命令并查看 `Pod` 的状态。

![](img/511560_1_En_2_Fig24_HTML.jpg)

**图 2-24** – Job 描述

它正在运行，一切正常。

既然你已经找到了这棵树，并确定了哪个 `Pod` 与该 job 相关联，那么让我们查看日志，看看应用程序在做什么。运行 `kubectl logs python-grpc-client-job-4dvtm` 命令，你应该会看到类似于图 2-25 的内容。

![](img/511560_1_En_2_Fig25_HTML.jpg)



### Pod 日志与状态管理

#### Pod 日志显示

以下是 `kubectl logs` 命令的输出内容。第一行为 `user@my-machine:kubectl logs python-grpc-client-job-4dvtm`。在此行之后，文本 `Greeter client received: Hey there` 重复了 12 次。

**图 2-25**

Pod 日志

#### 问题分析与修复

根据日志信息，客户端正在反复尝试获取响应，导致服务无限运行。回想一下，我们的工程团队要求修改客户端，使其仅获取一次响应。为实现此目标，您已将对象类型从 `Pod` 改为 `Job`，但显然仅这样做是不够的。

如果仔细检查代码，您会发现逻辑中存在一个循环，该循环不断尝试连接 `gRPC` 服务器。连接成功后，它会获取响应。该循环位于第 10 行，具体代码请参见 [`https://github.com/prateek2408/BookExamples/blob/main/gRPC/client/client.py#L10`](https://github.com/prateek2408/BookExamples/blob/main/gRPC/client/client.py%2523L10)。在 `Pod` 对象中运行此代码完全正常。但对于 `Job` 对象而言，容器应执行指定任务并完成。在这种情况下，代码逻辑存在问题，因为进程会永远运行。为满足要求，您必须执行以下操作：

1.  修改客户端代码，使其只运行一次，而不是无限循环。
2.  使用更新后的代码构建镜像。

#### 代码修改

我们将客户端代码修改为如下所示：

```
server_addr = os.getenv("SERVER_URL")
channel = grpc.insecure_channel(server_addr)
stub = hello_world_pb2_grpc.MyServiceStub(channel)
response = stub.MyFunc(hello_world_pb2_grpc.Request())
print("Greeter client received: " + response.message)
```

您已从代码中移除了 `while` 循环，使客户端仅获取一次响应。现在使用 **`docker build -t <IMAGE_NAME> -f Dockerfile`** 命令构建镜像。

#### 重新创建 Job

镜像构建完成后，必须删除旧的 `Job` 并重新创建，以便使用最新镜像创建 `Pod`。运行以下命令以新镜像重新创建 `Job`：

- **`kubectl delete -f PYTHON_CLIENT_JOB_gRPC.yaml`**
- **`kubectl create -f PYTHON_CLIENT_JOB_gRPC.yaml`**

好的，这确实需要一些操作。现在通过运行 **`kubectl get jobs`** 命令查看 `Job` 状态。请注意，`Job` 状态显示为 `finished`，而 `Pod` 显示为 `completed`。现在您已明白，`Pod` 不会再无限运行，并且由于它是一个 `Job`，`K8s` 将其标记为已完成。

> **注意**：如果您没有修改代码，这将毫无意义，因为 `Job` 永远不会完成。这不仅仅是您选择何种 `K8s` 对象的问题，应用程序本身也需要支持这种对象类型。

#### 开发人员的职责

作为开发人员和云系统设计人员，您必须了解哪些对象适用于哪些类型的应用程序，因为每个对象的工作方式不同。为 24/7 运行的应用程序创建 `Job` 是无用的，而为每天只运行一次的服务创建 `Deployment` 也没有意义。您的职责是架构集群上运行的服务，使一切协调一致。根据应用程序的性质和需求，在 `K8s` 中创建适当的对象。

当应用程序运行时，您始终需要考虑：如果它崩溃了会发生什么？应用程序崩溃是不可避免的，重新启动应用程序也必然会发生。开发人员总是以某种方式维护应用程序的状态。它可以是简单的平面文件，应用程序读取该文件以了解当前状态；也可以是数据库。在 `K8s` 中，所有应用程序都托管在 `Pod` 中，这引出了另一个讨论问题：`Pod` 的状态是什么？当应用程序 `Pod` 重启时，它会得到相同的 `Pod` 吗？

#### Pod 的状态

默认情况下，`Pod` 及其内部的容器是无状态的。这意味着它们可以重启、崩溃，而没有任何与之关联的状态。此外，当 `Pod` 重启时，它会使用相同的镜像创建，但容器 ID 和 IP 会更改。甚至它与其他服务建立的连接也是全新的。因此，如果您正在部署需要在集群中运行多个实例的有状态应用程序，且每个实例都有与之关联的状态，请记住，主机名和 IP 等因素在其中起着至关重要的作用。为解决 `Pod` 内运行的应用程序需要状态的问题，`StatefulSets` 对象确保创建的 `Pod` 具有静态主机名，并且其 IP 在重启时不会改变。

`StatefulSets` 对象还为 `Pod` 提供身份标识。该标识与 `Pod` 绑定，无论它被（重新）调度到哪个节点。`StatefulSets` 对象的一个典型示例是在 `Kubernetes` 上以高可用性模式运行数据库软件系统。让我们看一下 `MySQL` 数据库，您希望创建多个数据库副本以实现高可用。由于是数据库，当您访问它时，需要一个主节点/副本提供输出，而所有其他副本之间进行数据同步。这可以通过使用 `StatefulSets` 对象来实现。

首先，我们先不使用 `StatefulSets` 对象来部署，看看效果如何。图 2-26 展示了未使用 `StatefulSets` 部署的 `MySQL` 集群。

![](img/511560_1_En_2_Fig26_HTML.jpg)

在 `Kubernetes` 中不同 `MySQL` 的示意图。`Kubernetes` 服务分支为 `Pod abc`、`Pod def`、`Pod ghi`、`Pod xyz`。第一个和第三个 `Pod` 属于同一类别，第二个和第四个 `Pod` 属于另一类别。

**图 2-26**

`MySQL` 在 `Kubernetes` 中

这会创建一个 `MySQL` 的 `Deployment` 和一个用于访问该 `Deployment` 的 `Service`。最后，您将副本数增加到四个，以实现数据库的高可用。为了使应用程序以集群方式工作，每个实例都应能够唯一标识其他实例。但在这种情况下这是不可能的，因为如果 `Pod-abc` 挂了，它会以不同的随机 ID 重新创建，例如 `Pod-jkl`。因此，这种 `Deployment` 无法工作。让我们使用 `StatefulSets` 重新创建 `MySQL` 部署，如图 2-27 所示。

![](img/511560_1_En_2_Fig27_HTML.jpg)

在 `Kubernetes` 中不同 `MySQL` 的示意图。`Kubernetes` 服务分支为 `mysql-0`、`mysql-1`、`mysql-3` 和 `mysql-4`。

**图 2-27**

`MySQL` 在 `Kubernetes` 中（`StatefulSets`）

您会注意到一个显著的不同：现在每个 `Pod` 都有自己唯一的身份标识，并且永不改变。即使在 `Pod` 重启期间，例如 `mysql-0`，主机名也永不改变。`Kubernetes` 的这一特性使得像 `MySQL` 这样的应用程序的部署成为可能，因为它们现在可以以集群方式运行。您可能会想，在这种情况下，数据库仍然位于 `Pod` 内部，并且在重启后，身份标识保持不变。那么数据呢？您还可以添加持久卷，并与 `Pod` 建立一对一映射。图 2-28 展示了将 `PV` 添加到 `Pod` 的情景。

![](img/511560_1_En_2_Fig28_HTML.jpg)

在 `Kubernetes` 中不同 `MySQL` 的示意图。`Kubernetes` 服务分支为 `mysql-0` 连接到 `PV0`、`mysql-1` 连接到 `PV1`、`mysql-3` 连接到 `PV2` 和 `mysql-4` 连接到 `PV3`。

**图 2-28**

`MySQL` 在 `Kubernetes` 中（`StatefulSets`，`PVs`）

#### 关键要点

- 如果需要托管多个微服务到 `K8s` 上，那么需要识别每个微服务的性质，确定它们应放置在 `K8s` 中的哪个位置，以及使用哪个对象类型。



*   如果只有一个能完成所有功能的胖二进制文件，K8s 可能无法解决您的用例。在过渡阶段，请考虑创建低级设计（LLD）或高级设计（HLD），将单体应用转换为微服务，以利用 K8s 及其潜力。

*   在生产级服务中，微服务始终作为 `Deployment` 对象部署，该对象创建副本并充当 `Pod` 的管理器。

*   应用需要与系统融合以发挥其全部潜力。开发应用时应始终考虑系统行为。

集群中运行的应用需要被外界访问，这样最终用户才能利用其功能。想象一下，在您的 K8s 集群中运行着数千个 `Pod`，但无人可以访问，或者系统没有内置任何方法让用户能够访问到它。这使得整个解决方案毫无用处。讨论 Kubernetes 如何让最终用户能够访问其应用非常重要。

## Ingress Controller

随着您在学习、创建服务以及了解 K8s 中可用对象方面的进步，您对系统越来越有信心，并掌握了关于事物如何运作的相当知识。但在您的学习旅程中，仍有一个关键环节尚未涉及：访问。作为开发者，您可以执行以下操作。

1.  开发您的微服务。
2.  构建一个 Docker 镜像。
3.  部署到您的开发 K8s 集群。
4.  使用 `port-forward` 工具访问应用来运行/测试它。
5.  将应用镜像推送到公共或私有仓库。

作为开发者的工作就完成了。

现在让我问您一个问题。在实际场景中，如果 K8s 集群上托管了一个 Web UI，它如何通过浏览器从公共世界被访问？您感到困惑，对吧？

有一个我尚未涉及的组件：`ingress` 控制器。`Ingress` 控制器是所有入站流量到达的服务。一旦流量到达，它会根据规则被转发到相应的应用。

![](img/511560_1_En_2_Fig29_HTML.jpg)

一个 `ingress` 控制器中信息流的流程图。数据从用户流向浏览器，再到 `ingress` 控制器，到 Kubernetes 服务，最后到应用。

**图 2-29** Ingress 控制器

听起来很简单，对吧？让我们开始创建一个 `ingress` 控制器。我们坚持使用 Nginx `ingress` 控制器，它在这种情况下非常流行且被广泛使用。

### 安装步骤

`Ingress` 控制器基于域来路由流量。当一个 `ingress` 控制器启动时，它会绑定到一个域，比如 `*.mario.com`，其中 `mario.com` 是一个域，而您是它的所有者。字段中的 `*` 是一个通配符，表示整个子域。这个通配符（`*`）是 `ingress` 控制器的工作范围。因此，如果有一个请求到达 `app1.mario.com`，`ingress` 控制器会处理它。首先，它会检查是否为此地址配置了规则。如果找到规则，它会将流量转发到为 `app1.mario.com` 配置的服务；否则，它会返回一个 `404 NOT FOUND` 错误。图 2-30 展示了这个流程。

![](img/511560_1_En_2_Fig30_HTML.jpg)

来自 `app1.mario.com` 网站的信息流算法图。数据从用户流向浏览器，再到 DNS 条目，到 `ingress` 控制器，到 Kubernetes 服务，最后到应用。

**图 2-30** `app1.mario.com` 的流程

让我们继续在您的集群上安装一个 `ingress` 控制器。本练习使用 Nginx `ingress` 控制器，但如果您使用的是托管版本的 Kubernetes（如 GKE、AKS 和 EKS），您可以选择任何其他 `ingress` 控制器。要安装 Nginx `ingress` 控制器，请运行 `kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.3/deploy/static/provider/cloud/deploy.yaml` 命令。如果您在 minikube 上运行所有内容，启用 `ingress` 就像运行 `minikube addons enable ingress` 命令一样简单。配置并启动一个 `ingress` 控制器可能比较棘手，因为它大致涉及以下事项。

1.  安装 `ingress` 控制器（简单的部分）。
2.  将 `Controller` 服务对象公开到一个公共 IP（服务类型为负载均衡器）。
3.  配置控制器以绑定到一个域（例如，`*.mario.com`）。
4.  配置 DNS 提供商，添加一个条目将域映射到控制器的公共 IP（即 `*.mario.com` 映射到 `17.5.7.8`）。

一旦这些步骤完成，您的 `ingress` 控制器就应该启动并运行，准备好用于将外部流量路由到集群上运行的应用。如果您在启动 `ingress` 控制器时遇到困难，我建议您坚持使用 minikube，因为它很简单。

### 通过 Ingress 控制器访问应用

安装完成后，根据您的 K8s 环境，您会得到 `ingress` 控制器监听的 URL。

既然 `ingress` 控制器作为一个 `Pod` 运行起来了，让我们看看是否可以创建一些规则并访问部署在集群中的应用。还记得您创建过一个 Apache 服务器吗？我们在这里使用它。如果您删除了那个 `Pod`，别担心；您可以按照相同的步骤创建一个新的。

假设您的 Apache 服务器正在运行，让我们首先通过以下 YAML 为其创建一个服务。

```
apiVersion: v1
kind: Service
metadata:
  name: apache-svc
spec:
  selector:
    app: apache
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
```

通过 `kubectl create -f apache-svc.yaml` 命令创建服务。然后继续创建 `ingress` 规则。以下是其 YAML。

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: apache
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx-example
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: apache-svc
            port:
              number: 8080
```

请注意，在 YAML 中，`ingress` 是一个对象（在 K8s 中，一切皆对象）。一旦创建了这个对象，`ingress` 控制器被告知：所有发往域 `apache.mario.com` 的流量都应被路由到 `apache-svc` 服务。就这样。您已经准备就绪。`Ingress` 控制器持续监听更新，并用新规则更新自身。前往您的浏览器，输入 `http://apache.mario.com`。

**注意**

您可能会收到一个警告，因为 SSL 证书是自签名的。在实际场景中，证书由已知的权威机构签名，因此不会出现此警告。

![](img/511560_1_En_2_Fig31_HTML.jpg)

Apache 2 Debian 默认页面的截图。Debian 标志位于标题左侧。它由四个部分组成，每个部分都有文字描述。第一部分标题为“It works!”，第二部分为“Configuration Overview”，第三部分为“Document Roots”，第四部分为“Reporting Problems”。部分文本被高亮强调。配置概述部分包含一个代码块，列出了 Apache 2 Web 服务器安装的配置布局。

**图 2-31** 通过 `ingress` 控制器访问 Apache 服务器

万岁，您的应用流量正在从 `ingress` 控制器路由到 `Pod`。是不是很酷？现在完全可以说，`ingress` 控制器（Nginx）充当了反向代理的角色。它正等待接收发往集群中所有已配置微服务的流量。它是处理所有入站流量的网关。



## 总结

本章主要讲解如何在 Kubernetes 集群上开发应用程序。你学习了如何从零开始启动一切、如何挂载卷、在哪里创建任务以及何时需要部署。本章还解释了入口控制器，演示了在生产级系统中如何访问应用程序，并为你运行在 K8s 上的应用程序创建了入口规则。

此前的内容忽略了软件生命周期中一个重要部分：测试。我们往往忽视它，但事实证明，每次向软件添加功能或代码时，都会引入错误。如果应用程序拥有合适的测试系统，且代码覆盖率超过 85%，那么软件中运行时错误的发现概率将大幅降低。你忽视测试的原因如下：

*   测试是重复性的。
*   编写测试用例很枯燥。
*   测试耗时，而代码需要尽快合并。
*   测试是手动的，且令人疲惫。

原因可能多种多样，取决于工作和项目的性质。但我们必须承认，测试是必要的，并且应该成为软件开发生命周期（SDLC）的一部分。我之所以涵盖测试话题，是为了帮助你理解工程师绝不应忽视测试。由于测试本身就是一个大主题，本书未做展开。不过，在后续章节中会使用像 `PyTest` 这样的框架来展示如何将单元测试集成到 CI（持续集成）流水线中，确保所有代码在推送前都经过测试。

