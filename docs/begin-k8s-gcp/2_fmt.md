# 二、Pods

Pods 是 Kubernetes 集群中最基本的工作单元。一个 Pod 包含一个或多个容器，这些容器将一起部署在同一台机器上，因此可以使用本地数据交换机制（Unix 套接字、TCP 回送设备，甚至内存支持的共享文件夹）来实现更快的通信。

分组在 Pods 中的容器不仅通过避免网络往返来实现更快的通信，它们还可以使用共享资源，比如文件系统。

Pod 的一个关键特征是，一旦部署，它们就共享相同的 IP 地址和端口空间。与 vanilla Docker 不同，Kubernetes Pod 中的容器不在孤立的虚拟网络中运行。

从概念的角度来看，值得理解的是，*pod 是位于特定节点*中的运行时对象。部署到 Kubernetes 中的 Pod 不是“映像”或“磁盘”，而是实际的、有形的、消耗 CPU 周期的、网络可访问的资源。

在这一章中，我们将首先看看如何启动 Pods 并与之交互，就像它们是本地 Linux 进程一样；我们将学习如何指定参数、通过流水线输入和输出数据，以及连接到公开的网络端口。然后，我们将研究 Pod 管理的更高级的方面，例如与多容器 Pod 交互、设置 CPU 和 RAM 约束、挂载外部存储以及检测健康状况。最后，我们将展示*标签*和*注释*的用处，它们不仅有助于标记、组织和选择窗格，还有助于标记、组织和选择大多数其他 Kubernetes 对象类型。

## 发射逃生舱的最快方法

使用最少的键击启动 Pod 的最快方法是发出`kubectl run <NAME> --image=<URI>`命令，其中`<NAME>`是 *Pod 的前缀*（稍后将详细介绍），而`<URI>`要么是一个 Docker Hub 映像，如`nginx:1.7.9`，要么是在其他 Docker 注册表中完全合格的 Docker URI，如谷歌自己的；例如，谷歌的 *Hello World* Docker 图片位于`gcr.io/google-samples/hello-app:1.0`。

为简单起见，让我们从 Docker Hub 启动一个运行最新版本 Nginx web 服务器的 Pod:

```
$ kubectl run nginx --image=nginx
deployment.apps/nginx created
```

现在，尽管这是运行 Pod 最简单的方法，但它实际上会产生比我们可能需要的更复杂的设置。具体来说，它创建了一个部署控制器和一个复制集控制器（将在第三章中介绍）。反过来，ReplicaSet 控制器恰好控制一个被分配了随机名称的 Pod:`nginx-8586cf59-8t9z9`。我们可以使用`kubectl get <RESOURCE-TYPE>`命令检查生成的部署、复制集和 Pod 对象，其中`<RESOURCE-TYPE>`分别是`deployment`、`replicaset`（对于复制集）和`pod`:

```
$ kubectl get deployment
NAME   DESIRED CURRENT UP-TO-DATE AVAILABLE AGE
nginx  1       1       1          1         0s

$ kubectl get replicaset
NAME             DESIRED  CURRENT  READY  AGE
nginx-8586cf59   1        1        1      5m

$ kubectl get pod
NAME                 READY STATUS  RESTARTS AGE
nginx-8586cf59-8t9z9 1/1   Running 0        12s
```

虽然这是运行 Pod 的最简单的方法，但是从简洁的角度来说，Pod 被分配了随机的名称，我们需要使用`kubectl get pod`或其他机制（如标签选择器）来解决这个问题——这将在本章末尾介绍。此外，我们不能在完成后直接删除 Pod，因为部署和复制集控制器会再次创建它。事实上，要处置我们刚刚创建的 Pod，我们需要删除 Pod 的部署对象，而不是 Pod 本身:

```
$ kubectl delete deployment/nginx
deployment.extensions "nginx" deleted
```

默认情况下，`kubectl run`命令创建部署的原因是因为它的重启策略，重启策略由`--restart=<VALUE>`标志控制，如果不指定，它将被设置为`Always`。相反，如果我们将`<VALUE>`设置为`OnFailure`，那么 Pod 只有在失败时才会重启。然而，`OnFailure`策略也没有创造一个干净的容器。创建了一个作业对象（一个控制器，就像一个部署），我们将在到达第六章时讨论它。第三个也是最后一个可能的值是`Never`，它只创建一个单独的 Pod，其他什么都不创建；这正是我们在本章范围内所需要的。

### 注意

Kubernetes 将来会反对这样的行为，即无论何时省略了`--restart`标志，`kubectl run`命令都会“意外地”创建一个部署。当我们到达第三章时，我们将再次讨论这个话题。

## 发射单个吊舱

`kubectl run <NAME> --image<IMAGE> --restart=Never`命令（请注意`--restart=Never`标志）创建一个单独的 Pod，不创建其他对象。产生的 Pod 将完全按照提供的`<NAME>`参数命名:

```
$ kubectl run nginx --image=nginx --restart=Never
pod/nginx created

$ kubectl get pod
NAME      READY     STATUS    RESTARTS   AGE
nginx     1/1       Running   0          0s
```

如何访问 Nginx web 服务器本身是我们将在前面几节讨论的内容。现在，知道 Nginx 按照 Dockerfile 初始化设置运行就足够了。我们可以通过指定一个命令作为`kubectl run`的最后一个参数来覆盖输入命令。例如:

```
# Clean up the environment first
$ kubectl run nginx --image=nginx --restart=Never \
    /usr/sbin/nginx
pod/nginx created
```

然而，这里的问题是，默认情况下，`nginx`启动容器内部的进程，并以一个成功状态代码退出，从而结束 Pod 的执行——因此 Nginx web 服务器本身:

```
$ kubectl get pod
NAME      READY     STATUS      RESTARTS   AGE
nginx     0/1       Completed   0          0s
```

当强制运行 Pods 时，我们必须始终记住，无论是 web 服务器还是其他应用，进入过程都必须在某种循环中保持暂停，而不是立即完成并退出。在 Nginx 的情况下，我们需要传递`-g 'daemon off;'`标志。然而，将一个命令作为最后一个参数传递在这里不起作用，因为这些标志将被解释为`kubectl run`的额外参数。这里的解决方案是使用`--command`标志和双连字符语法:`kubectl run ... --command -- <CMD> [<ARG1> ... <ARG2>]`。在双连字符`--`之后，我们可以写一个带有参数的长命令:

```
# Clean up the environment first
$ kubectl run nginx --image=nginx --restart=Never \
    --command -- /usr/sbin/nginx -g 'daemon off;'
pod/nginx created

$ kubectl get pod
NAME      READY     STATUS    RESTARTS   AGE
nginx     1/1       Running   0          0s
```

如果`--command`标志不存在，那么`--`之后的参数将被认为是适用于映像‘docker file’命令的参数。然而，请注意，大多数映像没有入口命令，所以`--command`标志很少是必要的。换句话说，`--`之后的第一个参数通常被解释为一个命令，即使没有`--command`标志，因为公共 Docker 映像，比如 Docker Hub 上的映像，很少声明一个`ENTRYPOINT`属性。在前面的几节中会有更多的介绍。

### 注意

所展示的例子显示了 HTTP 日志，它需要一个 HTTP 客户端，比如`curl`首先与 Pod 进行交互。否则，当使用 Nginx 映像连接到 Pod 时，阅读器将不会体验到任何输出。Pod 网络端口的暴露及其与外部 TCP 客户端的交互将在本章前面的几个章节中解释，并在第四章中深入介绍。

使用前面显示的简单语法运行 Pods 的另一个结果是，Pods 被发送到后台，我们看不到它们的输出。我们可以通过发出`kubectl attach <POD-NAME>`命令连接到正在运行的容器的第一个进程。例如:

```
$ kubectl attach nginx
Defaulting container name to nginx.
127.0.0.1 - [12:16:00] "GET / HTTP/1.1" 200 612
127.0.0.1 - [12:16:01] "GET / HTTP/1.1" 200 612
127.0.0.1 - [12:16:01] "GET / HTTP/1.1" 200 612
...
```

`Ctrl+C`会把控制权还给我们。我们也可以使用`kubectl logs <POD-NAME>`，我们将在后面单独讨论。要从后台运行的 Pod 进行处置，使用`kubectl delete pod/<NAME>`命令。

## 启动单个 Pod 来运行命令

默认情况下，窗格在后台运行。调试它们需要我们连接到它们，查询它们的日志，或者在它们内部运行一个 shell 在它们终止之前。然而，我们可以发射一个吊舱，并与它保持连接，这样我们就可以立即看到它的输出。这是通过添加`--attach`标志来实现的:

```
$ kubectl run nginx --image=nginx --restart=Never \
    --attach
127.0.0.1 - [13:11:03] "GET / HTTP/1.1" 200 612
127.0.0.1 - [13:11:04] "GET / HTTP/1.1" 200 612
127.0.0.1 - [13:11:05] "GET / HTTP/1.1" 200 612
```

请注意，如前所述，除非我们访问 nginx web 服务器，否则我们不会看到流量日志，稍后我们将对此进行解释。

诸如由 HTTP 服务器生成的那些日志通常是连续生成的；如果我们只想简单地运行一个命令，然后忘记 Pod 会怎么样？嗯，原则上我们只需要使用`--attach`标志并将所需的命令传递给 Pod 的容器。例如，让我们使用 Docker Hub 中的`alpine` Docker 映像来运行`date`命令:

```
$ kubectl run alpine --image=alpine \
    --restart=Never --attach date
Fri Sep 21 13:25:02 UTC 2018
```

### 票据

Docker 映像基于 Alpine Linux。它的大小只有 5 MB，比普通的`ubuntu`映像小一个数量级——普通映像是 Docker 初学者的首选。`alpine`映像的好处是，无论何时需要额外的实用程序，它都提供对相当完整的包存储库的访问。

考虑到我们没有向`date`传递参数，我们可以将它作为`kubectl`的最后一个参数，而不是使用双连字符`--`语法。然而，如果我们想再次知道日期和时间，会发生什么呢？

```
$ kubectl run alpine --image=alpine \
    --restart=Never --attach date
Error from server (AlreadyExists): pods "alpine"
already exists
```

哦，这当然很烦人；我们不能使用相同的名称第二次运行 Pod。这个问题可以通过使用`kubectl delete pod/alpine`命令删除 Pod 来解决，但是过一会儿就会变得乏味。幸运的是，Kubernetes 团队考虑到了这个用例，并添加了一个可选标志，`--rm` (remove)，这导致 Pod 在命令结束后被删除:

```
$ kubectl run alpine --image=alpine \
    --restart=Never --attach --rm date
Fri Sep 21 13:30:35 UTC 2018
pod "alpine" deleted

$ kubectl run alpine --image=alpine --restart=Never --attach --rm date
Fri Sep 21 13:30:40 UTC 2018
pod "alpine" deleted
```

请注意，`--rm`仅在以附加模式启动 Pod 时起作用，如果 Pod 在循环中运行，`Ctrl+C`不会终止 Pod，就像 Nginx 进程默认情况下所做的那样。

目前为止一切顺利。现在我们知道了如何在 Kubernetes 中运行一次性命令，就好像它是一个本地 Linux 机器一样。不过，我们的本地 Linux 机器不仅运行“一劳永逸”的命令，还允许通过流水线向它们输入数据。例如，假设我们想要运行`wc`(字数统计)命令，并提供一个作为输入的*本地* `/etc/resolv.conf`文件:

```
$ wc /etc/resolv.conf
  4  24 182 /etc/resolv.conf

$ cat /etc/resolv.conf | \
    kubectl run alpine --image=alpine \
     --restart=Never --attach --rm wc
        0         0         0
pod "alpine" deleted
```

前面的例子不成立。为什么呢？这是因为`--attach`标志仅将 Pod 的容器 *STDOUT* (标准输出)连接到控制台，而不是 *STDIN* (标准输入)。为了将 STDIN 传输到我们基于 Alpine 的 Pod，需要一个不同的标志，简称为`--stdin`或`-i`。`-i`标志还会自动将`--attach`设置为真，因此不需要同时使用这两个标志:

```
$ cat /etc/resolv.conf | \
    kubectl run alpine --image=alpine \
    --restart=Never -i --rm wc
        4        24       182
pod "alpine" deleted
```

## 交互式运行 Pod

到目前为止，我们已经看到了如何运行后台应用，如 web 服务器和一次性命令。如果我们希望通过 shell 或者通过启动一个命令(如`mysql`客户机)来交互执行命令，该怎么办？然后，我们所要做的就是指定我们想要一个使用`--tty`标志或`-t`的终端。我们可以将`-t`和`-i`组合在一个标志中，得到`-ti`:

```
$ kubectl run alpine --image=alpine \
    --restart=Never -ti --rm sh
If you don't see a command prompt, try pressing enter.
/ # ls
bin    etc    lib    mnt    root   sbin   sys    usr
dev    home   media  proc   run    srv    tmp    var
/ # date
Fri Sep 21 16:16:03 UTC 2018
/ # exit
pod "alpine" deleted
```

## 与现有 Pod 交互

正如我们之前提到的，我们可以使用`kubectl attach`命令来访问 Pod 的容器主进程，但是这不允许运行其他命令:我们只能被动地考虑已经在运行的进程的输出。运行一个 shell 并附加到它是行不通的，因为 shell 会立即退出，除非我们创建一个人工循环:

```
$ kubectl run alpine --image=alpine \
    --restart=Never sh
pod/alpine created

$ kubectl attach alpine
error: cannot attach a container in a completed pod; current phase is Succeeded
```

现在让我们继续，创建一个人工循环，并尝试再次连接:

# Clean up the environment first

```
$ kubectl run alpine --image=alpine \
    --restart=Never -- \
    sh -c "while true; do echo 'doing nothing' ; \
    sleep 1; done"
pod/alpine created

$ kubectl attach alpine
Defaulting container name to alpine.
Use 'kubectl describe pod/alpine -n default' to see
all of the containers in this pod.
If you don't see a command prompt, try pressing enter.
doing nothing
doing nothing
doing nothing
...
```

现在，容器停留在*运行*状态（我们可以使用`kubectl get pod`来确保万无一失），因此可以使用`kubectl exec <POD-NAME> <COMMAND>`命令对其运行命令：

```
$ kubectl get pod
NAME      READY     STATUS    RESTARTS   AGE
alpine    1/1       Running   0          30s

$ kubectl exec alpine date
Fri Sep 21 16:50:58 UTC 2018
```

与`kubectl run`类似，`kubectl exec`命令采用`-i`标志，这样它可以将 STDIN 通过流水线传输到 Pod 的容器中：

```
$ cat /etc/resolv.conf | kubectl exec alpine -i wc
        4        24       182
```

`-t`标志可用于打开一个控制台并运行一个新的 shell，以便我们可以执行故障排除练习和/或直接在 Pod 的容器内运行新命令：

```
$ kubectl exec alpine -ti sh
/ # ps
PID USER     TIME  COMMAND
  1 root     0:00 sh -c while true; do ...
408 root     0:00 sh
417 root     0:00 sleep 1
418 root     0:00 ps
/ # exit
```

## 检索和跟踪 Pod 的日志

在 Kubernetes 中，Pod 的日志是容器的第一个进程（使用 PID 1 运行）的输出，而不是物理日志文件（例如，`/var/log`中某处带有`.log`扩展名的文件）。原则上，我们可以只使用`kubectl attach`，但是这个命令不记得在发出它之前产生的输出。我们只能看到从连接开始的输出。

相反，`kubectl logs <POD-NAME>`显示了默认容器的第一个进程自启动以来在 STDOUT 上转储的所有内容——不包括本书范围之外的缓冲限制：

```
$ kubectl logs alpine
doing nothing
doing nothing
doing nothing
...
```

如果我们数一数`kubectl logs alpine`发出的谱线，我们会看到它们会不断增加：

```
$ kubectl logs alpine | wc
   1431    2862   20034

# Wait one second
$ kubectl logs alpine | wc
   1432    2864   20048
```

然而，在大多数情况下，我们想要类似于`kubectl attach`的行为。是的，我们想知道在之前*发生了什么，但是一旦我们赶上了，我们想继续关注新的变化，类似于`tail -f` Unix 命令。嗯，就像在`tail`的情况下一样，`-f`标志允许我们随着更多的输出产生而“跟随”日志：

```
$ kubectl logs -f alpine
doing nothing
doing nothing
...
```

在本例中，直到我们按 Ctrl+C 中止会话，命令提示符才会出现。

## 与 Pod 的 TCP 端口交互

在前面的章节中，我们已经看到了启动包含 Nginx web 服务器的 Pod 的例子：

```
# Clean up the environment first

$ kubectl run nginx --image=nginx \
    --restart=Never --rm --attach
127.0.0.1 - [06:22:08] "GET / HTTP/1.1" 200 612
127.0.0.1 - [06:22:44] "GET / HTTP/1.1" 200 612
127.0.0.1 - [06:22:45] "GET / HTTP/1.1" 200 612
```

现在，我们首先如何访问 web 服务器，比方说，通过使用`curl`命令，以便我们可以生成我们在所示输出中看到的请求？嗯，这取决于我们是想从本地计算机还是从 Kubernetes 集群中的另一个 Pod 访问 Pod。

让我们从第一种情况开始。当从我们的本地计算机访问一个 Pod 时，我们需要创建一个从某个本地可用端口（比如说`1080`）到`nginx` Pod（默认为`80`）的桥（称为端口转发）。用于此目的的命令是`kubectl port-forward <POD-NAME> <LOCAL-PORT>:<POD-PORT>`

```
# Assume the nginx Pod is still running

$ kubectl port-forward nginx 1080:80
Forwarding from 127.0.0.1:1080 -> 80
Forwarding from [::1]:1080 -> 80
```

现在，在一个不同的窗口中，我们可以通过访问当前的本地端口 1080 与`nginx` Pod 进行交互：

```
# run on a different window, tab or shell
$ curl http://localhost:1080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

第二种情况是从另一个 Pod 内部访问 Pod 的 TCP 端口，而不是我们的本地计算机。这里的挑战是，除非我们设置一个服务（在第四章中讨论），否则 Pod 名称不会自动成为可访问的主机名：

```
$ kubectl run alpine --image=alpine \
    --restart=Never --rm -ti sh
/ # ping nginx
ping: bad address 'nginx'
```

相反，我们需要的是找出 Pod 的 IP 地址。每个 Pod 都分配有一个唯一的 IP 地址，这样不同的 Pod 之间就不会发生端口冲突。找出一个 Pod 的 IP 地址的最快方法是发出带有包含`IP`列的`-o wide`标志的`kubectl get pod`命令：

```
$ kubectl get pod -o wide
NAME   READY STATUS  RESTARTS AGE IP
alpine 1/1   Running 0        2m  10.36.2.8
nginx  1/1   Running 0        7m  10.36.1.5
```

现在我们可以返回到我们的`alpine`窗口，使用`10.36.1.5`而不是`nginx`：

```
/ # ping 10.36.1.5
PING 10.36.1.5 (10.36.1.5): 56 data bytes
64 bytes from 10.36.1.5: seq=0 ttl=62 time=1.370 ms
64 bytes from 10.36.1.5: seq=1 ttl=62 time=0.354 ms
64 bytes from 10.36.1.5: seq=2 ttl=62 time=0.364 ms
...
```

在 Alpine 上，`wget`是预装的，而不是`curl`，但它的作用是一样的：

```
# wget -q http://10.36.1.5 -O -
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

将`-o wide`标志应用到`kubectl get pod`对于简单的手工检查来说很好，但是在脚本化的自动化场景中，我们可能希望以编程的方式获得 Pod 的 IP 地址。在这种情况下，我们可以使用以下命令从其 JSON 表示中查询 Pod 的`pod.status.podIP`字段：

```
$ kubectl get pod/nginx -o jsonpath \
    --template="{.status.podIP}"
10.36.1.5
```

我们将在本章的后面讨论 Pod 的 JSON 表示。关于 JSONPath 查询的更多信息可以从 [`http://goessner.net/articles/JsonPath/`](http://goessner.net/articles/JsonPath/) 获取。

## 从 Pod 传输文件或将文件传输到 Pod

除了通过 TCP 连接到 Pods，通过流水线将数据传入和传出它们，并在它们内部打开 shells 之外，我们还可以下载和上传文件。文件传输(用 Kubernetes 的行话来说，复制或`cp`)是通过使用`kubectl cp <FROM-FILE> <TO-FILE>`命令来实现的，只要使用了`<POD-NAME>:path`格式，`<*-FILE>`就会变成一个 Pod 源或接收器。

例如，nginx 的`index.html`文件被下载到我们当前的目录，如下所示:

```
$ kubectl cp \
    nginx:/usr/share/nginx/html/index.html \
    index.html
$ head index.html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

现在让我们覆盖这个文件，并将其上传回`nginx` Pod

```
$ echo "<html><body>Hello World</body></html>" > \
    index.html
$ kubectl cp \
    index.html \
    nginx:/usr/share/nginx/html/index.html
```

最后，搭建一座桥梁来证明我们文件传输的结果:

```
$ kubectl port-forward nginx 1080:80
Forwarding from 127.0.0.1:1080 -> 80
# In a different window or tab

$ curl http://localhost:1080
<html><body>Hello World</body></html>
```

## 选择 Pod 的容器

如引言中所述，一个 Pod 可以容纳多个容器。在我们到目前为止看到的所有例子中，特别是在运行命令或从现有 Pod 获取日志时，似乎 Pod 和 Docker 映像之间存在`1:1`关系。例如，当我们发出命令`kubectl logs nginx`时，似乎`nginx`舱和容器是同一个东西:

```
$ kubectl logs nginx
127.0.0.1 - [06:22:08] "GET / HTTP/1.1" 200 612
127.0.0.1 - [06:22:44] "GET / HTTP/1.1" 200 612
127.0.0.1 - [06:22:45] "GET / HTTP/1.1" 200 612
...
```

嗯，这只是 Kubernetes 很好，为我们自动选择了第一个也是唯一的容器。其实`kubectl logs nginx`可以认为是`kubectl logs nginx -c nginx`的简化版。标志`-c`是`--container`的快捷方式:

```
$ kubectl logs nginx -c nginx
127.0.0.1 - [06:22:08] "GET / HTTP/1.1" 200 612
127.0.0.1 - [06:22:44] "GET / HTTP/1.1" 200 612
127.0.0.1 - [06:22:45] "GET / HTTP/1.1" 200 612
...
```

现在，我们如何判断一个 Pod 是否有多个容器？最简单的方法就是发出一个`kubectl get pod`命令，并在`READY`列下查看运行/声明的值。例如，每个 Kubernetes 的 DNS pod 由四个容器组成，在下面的示例中，每个容器都已启动并运行(如`4/4`值所示):

```
$ kubectl get pod --all-namespaces
NAMESPACE    NAME             READY  STATUS
default      nginx            1/1    Running
kube-system  fluentd-*-tr69s  2/2    Running
kube-system  heapster-*-5rks2 3/3    Running
kube-system  kube-dns-*-48wxf 4/4    Running
...
```

现在不需要关心*名称空间*，因为我们将在本章末尾讨论这个问题，但是只要我们引用非用户创建的 Pod，我们就需要指定`kube-system`名称空间(通过`-n kube-system`标志)。除非另有说明，用户创建的 pod(如`nginx`)位于`default`名称空间中。

### 注意

如第一章所述，长标识符可以通过用星号替换所述标识符中的样板词片段来缩短。在这个特定的部分中，每当空间受限时，名为`kube-dns-5dcfcbf5fb-48wxf`的 Pod 也被称为`kube-dns-*-48wxf`。请注意，这不是通配符语法；pod 必须始终以其全名引用。

回到最初的讨论，如果我们试图获取四容器 Pod(如`kube-dns-5dcfcbf5fb-48wxf`)的日志(或执行命令),那么 Pod 和容器之间 1:1 映射的假象就会消失:

```
$ kubectl logs -n kube-system pod/kube-dns-*-48wxf
Error from server (BadRequest):
  a container name must be specified
  for pod kube-dns-*-48wxf, choose one of:
[kubedns dnsmasq sidecar prometheus-to-sd]
```

从显示的结果中可以看出，我们被要求指定一个特定的 Pod，这是使用`-c`标志完成的。接下来，我们再次运行`kubectl logs`，但是使用`-c sidecar`标志指定`sidecar`容器:

```
$ kubectl logs -n kube-system -c sidecar \
    pod/kube-dns-*-48wxf
I0922 06:14:50 1 main.go:51] Version v1.14.8.3
I0922 06:14:50 1 server.go:45] Starting server ...
...
```

在这种情况下，该命令已经足够友好地通知我们哪些容器是可用的，但是并不是所有的命令都必须这样做。我们可以通过运行`kubectl describe pod/<NAME>`并查看`Containers`下面第一个缩进的名称来找出容器的名称:

```
$ kubectl describe -n kube-system \
    pod/kube-dns-*-48wxf
...
Containers:
  kubedns:
    ...
  dnsmasq:
    ...
  sidecar:
    ...
  prometheus-to-sd:
    ...
...
```

更程序化的方法是使用 JSONPath 查询 Pod 的 JSON `pod.spec.containers.name`字段:

```
$ kubectl get -n kube-system pod/kube-dns-*-48wxf \
  -o jsonpath --template="{.spec.containers[*].name}"
kubedns dnsmasq sidecar prometheus-to-sd
```

## 故障排除窗格

到目前为止，在我们检查的所有 Pod 交互用例中，假设一直是考虑中的 Pod 至少运行过一次。如果 Pod 根本不启动，没有日志，也没有像 web 服务器这样的 TCP 服务可供我们使用，那该怎么办？一个 Pod 可能由于各种原因而无法运行:它可能具有不稳定的启动配置，它可能需要过多的 CPU 和 RAM，而这些在 Kubernetes 集群中目前是不可用的，等等。然而，Pods 经常无法初始化的一个常见原因是引用的 Docker 映像不正确。例如，在下面的例子中，我们故意将我们最喜欢的 web 服务器拼错为`nginex`(在`x`前加上一个`e`)而不是`nginx:`

# Clean up the environment first

```
$ kubectl run nginx --image=nginex \
    --restart=Never
pod/nginx created

$ kubectl get pod
NAME      READY     STATUS             RESTARTS   AGE
nginx     0/1       ErrImagePull       0          2s
nginx     0/1       ImagePullBackOff   0          15s
```

尽管`ImagePullBackOff`告诉了我们一些关于映像的信息，但是我们可以使用`kubectl describe pod/<NAME>`命令找到更多的细节。该命令提供了一个全面的报告，并在最后说明了相关的 Pod 生命周期事件:

```
$ kubectl describe pod/nginx
...
Type    Reason  Age     Message
----    ------  ----    -------
...
Normal  Pulling 1m (x3) pulling image "nginex"
Warning Failed  1m (x3) Failed to pull image "nginex"

rpc error: code = Unknown desc =
   Error response from daemon:
     repository nginex not found:
       does not exist or no pull access
  ...
```

在本例中，我们看到没有找到`nginex`，Pod 控制器尝试了三次(`x3`)来获取映像，但没有成功。

`kubectl describe`命令的主要优点是它在一个人可读的报告中总结了 Pod 最重要的细节。当然，每当我们想要捕获一个特定的细节时，这是没有用的，比如 Pod 被分配到的节点或者它的 IP 地址。

包括 Pods 在内的所有 Kubernetes 对象都被表示为一个对象，其属性可以用 JSON 和 YAML 两种格式呈现。为了获得所述对象结构，我们必须使用常规的`kubectl get pod/<NAME>`命令并分别添加`-o json`或`-o yaml`标志:

```
$ kubectl get pod/nginx -o json | head
{
    "apiVersion": "v1",
    "kind": "Pod",
    "metadata": {
        "annotations": {
            "kubernetes.io/limit-ranger":
               "LimitRanger plugin set:
                cpu request for container nginx"
        },
        "creationTimestamp": "2018-09-22T10:19:10Z",
        "labels": {
            "run": "nginx"

$ kubectl get pod/nginx -o yaml | head
apiVersion: v1
kind: Pod
metadata:
  annotations:
    kubernetes.io/limit-ranger:
        'LimitRanger plugin set:
           cpu request for container nginx'
  creationTimestamp: 2018-09-22T10:19:10Z
  labels:
    run: nginx
  name: nginx
```

所有属性都遵循 JSON 格式的层次结构，可以使用`kubectl explain <RESOURCE-TYPE>[.x][.y][.z]`命令进行查询，其中`x.y.z`是嵌套属性。例如:

```
$ kubectl explain pod
$ kubectl explain pod.spec
$ kubectl explain pod.spec.containers
$ kubectl explain pod.spec.containers.ports
```

一般来说，大多数 Kubernetes 对象遵循相当一致的结构:

```
apiVersion: v1 # The object's API version
kind: Pod      # The object/resource type.
metadata:      # Name, label, annotations, etc.
   ...
spec:          # Static properties (e.g. containers)
   ...
status:        # Runtime properties (e.g. podIP)
   ...
```

可以使用使用`--template={}`标志指定的 JSONPath 查询检索特定字段，并使用`-o jsonpath`标志将输出类型更改为`jsonpath`。例如:

```
$ kubectl get pod/nginx -o jsonpath \
    --template="{.spec.containers[*].image}"
nginex
```

## Pod 清单

Pod 清单是以声明方式描述 Pod 属性的文件。所有的 POD 都被公式化为一个对象结构。每当我们使用诸如`kubectl run`这样的命令时，我们实际上是在动态地创建一个 Pod 清单。事实上，我们可以通过向大多数命令添加`--dry-run`和`-o yaml`标志来查看结果清单。例如:

```
# Clean up the environment first

$ kubectl run nginx --image=nginx --restart=Never \
    --dry-run=true -o yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: nginx
  name: nginx
spec:
  containers:
  - image: nginx
    imagePullPolicy: IfNotPresent
    name: nginx
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Never
status: {}
```

我们可以将这个输出保存到一个文件中，比如`nginx.yaml`，并通过发出`kubectl apply -f <MANIFEST>`命令从这个文件中创建 Pod:

```
$ kubectl run nginx --image=nginx --restart=Never \
    --dry-run=true -o yaml > nginx.yaml

$ kubectl apply -f nginx.yaml
pod/nginx created

$ kubectl get pods
NAME      READY     STATUS    RESTARTS   AGE
nginx     1/1       Running   0          0s
```

我们还可以稍微清理一下`nginx.yaml`,删除空属性，那些有合理默认值的属性，以及那些只在运行时填充的属性——所有属性和值都在`.status`下。下面的版本叫做`nginx-clean.yaml`，是一个由最少的强制属性组成的 Pod 清单:

```
# nginx-clean.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
```

使用`kubectl apply -f <MANIFEST>`创建的 Pod 可以通过引用对象名(例如`kubectl delete pod/nginx`来删除，但是 Kubernetes 可以在使用`kubectl delete -f <MANIFEST>`语法时直接从清单文件中提取对象名:

```
$ kubectl delete -f nginx-clean.yaml
pod "nginx" deleted
```

### 注意

原则上，应该通过发出`kubectl create -f <MANIFEST>`命令来创建一个全新的 Pod，而不是本教材中使用的基于`apply`的表单。我们更喜欢基于`apply`的表单的原因是，如果它已经在运行，它还会更新现有的 Pod(或其他资源类型)。

## 声明容器的网络端口

Pod 内的所有容器共享相同的端口空间。同样，尽管指定端口号（并命名它们）不是强制性的，但只要声明了两个或更多端口，就必须命名端口。此外，当端口在 pod 清单上正式声明时，服务公开（第四章 ??）需要的步骤更少。底线是声明网络端口是良好的 Pod 清单卫生，所以让我们在下面名为`nginx-port.yaml`的清单示例中看看如何做

```yaml
# nginx-port.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
    ports:
    - containerPort: 80
      name: http
      protocol: TCP
```

`.containerPort`属性是强制的。默认情况下，`.protocol`属性的值是`TCP`。只有在有一个端口被声明的情况下，`.name`属性才是可选的。如果有多个端口，则每个端口都必须有一个不同的名称。使用`kubectl explain pod.spec.containers.ports`可以列出其他可选属性。

## 设置容器的环境变量

许多 Docker 应用映像期望以环境变量的形式定义设置。Mysql 就是一个很好的例子，它至少需要有`MYSQL_ROOT_PASSWORD` env 变量。环境变量在`pod.spec.containers.env`被定义为一个数组，其中每个元素由`name`和`value`属性组成：

```yaml
# mysql.yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql
spec:
  containers:
  - image: mysql
    name: mysql
    ports:
    - containerPort: 3306
      name: mysql
      protocol: TCP
    env:
    - name: MYSQL_ROOT_PASSWORD
      value: mypassword
```

即使在使用内部`mysql`客户端时，连接 MySQL 服务器也确实需要密码：

```bash
$ kubectl apply -f mysql.yaml
pod/mysql created

# Wait until mysql transitions to Running

$ kubectl get pod/mysql
NAME    READY   STATUS    RESTARTS   AGE
mysql   1/1     Running   0          105s
$ echo "show databases" | kubectl exec -i mysql \
    -- mysql --password=mypassword
Database
information_schema
mysql
performance_schema
sys
```

## 覆盖容器的命令

在本章的前面，我们已经看到了`kubectl run`命令允许我们覆盖 Docker 映像的默认命令。这也是我们用来运行由可任意处理的 Docker 映像支持的任意命令的机制。例如，如果我们只想检查 UTC 的日期，我们可以如下进行：

```bash
$ kubectl run alpine --image=alpine \
    --restart=Never --rm --attach -- date --utc
Sun Sep 23 11:32:03 UTC 2018
pod "alpine" deleted
```

同样的机制也可以用于执行简单的 shell 脚本，并且不限于运行一次性命令。例如，以下 shell 脚本在无限循环中每秒打印一次当前日期：

```bash
$ kubectl run alpine --image=alpine \
    --restart=Never --attach -- \
    sh -c "while true; do date; sleep 1; done"
Sun Sep 23 11:40:59 UTC 2018
Sun Sep 23 11:41:00 UTC 2018
Sun Sep 23 11:41:01 UTC 2018
...
```

在这两种情况下，`kubectl run`所做的是用一个数组填充`spec.containers.args`属性，该数组的第一个元素是命令，第二个和随后的参数是命令的参数。我们可以通过运行`kubectl get pod/<POD-NAME> -o yaml`并查看下面的内容`pod.spec`来检查这一点：

```bash
$ kubectl get pod/alpine -o yaml | \
    grep "spec:" -A 5
spec:
  containers:
  - args:
    - sh
    - -c
    - while true; do echo date; sleep 1; done
```

当从头开始创建 Pod 清单时，我们可以使用尖括号数组符号，例如，`args: ["sh","-c","while true; do date; sleep 1; done"]`。然而，对于长脚本，除了前面显示的数组元素的 YAML 连字符语法之外，我们还可以使用 YAML 流水线语法。我们经常在本文中使用这种方法来提高可读性。这是可用的多线 YAML 选项方法之一。欲了解更多信息，请参考 [`https://yaml-multiline.info/`](https://yaml-multiline.info/) ，这有助于找出每个给定多线用例的最佳策略。

这个功能很有用，因为它允许我们以更容易阅读的方式嵌入脚本，如清单`alpine-script.yaml`所示：

```yaml
# alpine-script.yaml
apiVersion: v1
kind: Pod
metadata:
 name: alpine
spec:
  containers:
  - name: alpine
    image: alpine
    args:
    - sh
    - -c
    - |
      while true;
        do date;
        sleep 1;
      done
```

我们仍然必须记住，脚本将作为单个参数传递，因此分号之类的语句结束标记仍然是必要的。我们可以检查`alpine-script.yaml`脚本的 JSON 表示，看看它是如何翻译的，如下所示：

```bash
$ kubectl apply -f alpine-script.yaml
pod/alpine created

$ kubectl get pod/alpine -o json | \
    grep "\"args\"" -A 4
    "args": [
        "sh",
        "-c",
        "while true;\n  do date;\n  sleep 1;\ndone\n"
    ],
```

在我们结束本节之前，值得一提的是，Docker 映像有一个使用`ENTRYPOINT`声明在 Docker 文件中定义的*入口点*命令的概念。由于历史原因以及 Kubernetes 和 Docker 之间的术语差异，`pod.spec.containers.args`属性以及在`kubectl run ... --`或`kubectl exec ... --`之后提供的参数会覆盖 Dockerfile 的`CMD`声明。就其本身而言，`CMD`既声明了命令，也可能声明了它的参数，例如`CMD ["sh", "-c", "echo Hello"]`。然而，如果还存在一个`ENTRYPOINT`声明，这对开发人员来说是一个诅咒，那么规则会以一种扭曲的方式改变：`CMD`将成为任何入口点命令的默认参数，从而成为 Kubernetes 的`pod.spec.container.args`属性的默认参数。

大多数现成的 Docker Hub 映像，如`nginx`、`busybox`、`alpine`等，*不包含*声明。但是如果存在，那么我们需要使用`pod.spec.containers.command`来覆盖它，然后将`pod.spec.containers.args`作为所述命令的参数。希望表 2-1 中的例子有助于澄清区别。

表 2-1

Docker 和 Kubernetes 指定命令的结果

| 煤矿管理局 | ENTRYPOINT(入口点) | K8S(消歧义)。args | K8S。命令 |
| :--- | :--- | :--- | :--- |

# 管理容器的 CPU 和 RAM 需求

每当我们启动一个 Pod 时，Kubernetes 都会找到一个具有足够 CPU 和 RAM 资源的节点来运行在该 Pod 中声明的容器。同样，每当 Pod 容器运行时，Kubernetes 通常不允许它接管整个节点的 CPU 和内存资源，以免损害同一节点上运行的其他容器。

如果我们不指定任何 CPU 或内存界限，Pod 的容器通常会被赋予默认值，这些值通常是使用名称空间范围的 `LimitRanger` 对象定义的——这超出了本书的范围。

为什么有必要对计算资源进行细粒度控制，而不是让 Kubernetes 使用默认值？因为当涉及到我们的 Kubernetes 的计算资源时，我们想要节俭。每个节点通常由整个虚拟机(或者在极端情况下甚至是物理机)支持，即使没有容器在其上运行，也必须为其提供资金。

这意味着对于一个生产系统来说，让 Kubernetes 为我们的 Pods 容器分配任意的 CPU 和内存边界并不是一个好的成本和利用率策略。例如，一个小的 C 或 Golang 应用可能需要几兆字节，而一个单一的、容器化的 Java 应用本身可能需要 1GB 以上。在第一种情况下，我们希望告诉 Kubernetes 只分配最少的所需资源:换句话说，在所有条件相同的情况下，为 C 或 Golang 应用分配比 Java 应用小得多的计算资源更好。

现在让我们切入正题，展示 Pod 清单是什么样子的，它包括 CPU 和内存的明确界限:

```yaml
# nginx-limited.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
    - image: nginx
      name: nginx
      # Compute Resource Bounds
      resources:
        requests:
          memory: "64Mi"
          cpu: "500m"
        limits:
          memory: "128Mi"
          cpu: "500m"
```

我们可以看到，在`nginx-limited.yaml`上，我们指定了两次`.memory`和`.cpu`属性，一次在`pod.spec.resources.requests`下，然后又一次在`pod.spec.resources.limits`下。有什么区别？区别在于，第一个是*先决条件*绑定，而第二个是*运行时*绑定。*请求*定义了在 Kubernetes 部署 Pod 和相关容器之前，节点*中必须可用的最低计算资源级别。*限制*，相反，在*Kubernetes 将容器部署到一个节点之后，建立允许容器使用*的最大计算资源级别。*

现在让我们更详细地讨论一下 CPU 和内存界限的表达方式。

CPU 资源以 *cpu 单位*来衡量，这与 AWS 和 Azure 使用的数量级相同(分别是 vCPU 和 vCore)。然而，它也相当于英特尔 CPU 上的一个超线程——在这种情况下，它可能不是一个物理内核。

Kubernetes 使用的默认度量是*毫微微核*，值的后缀是 *m* 。一个毫核心(1000m)正好分配一个 CPU 单元。一些例子如表 2-2 所示。

表 2-2 示例 millipore 值的 cpu 分配

| 例子 | 结果 | 意义 |
| --- | --- | --- |
| 64m | 64/1000 = 0.064 | CPU 核心的 6.4% |
| 128 米 | 128/1000 = 0.128 | CPU 内核的 12.8% |
| 500 米 | 500/1000 = 0.5 | CPU 核心的 50% |
| 1000 米 | 1000/1000 = 1 | 恰好一个 CPU 内核 |
| 2000 米 | 2000/1000 = 2 | 正好两个 CPU 内核 |
| 2500 米 | 2500/1000 = 2.5 | 两个 CPU 内核+另一个 CPU 内核的 50% |

也允许分数，例如，0.5 的值将被解释为 500m。然而，从大多数在线例子来看，millicores 似乎是 Kubernetes 社区的首选。

现在让我们把注意力转向记忆。与 CPU 不同，内存总是定义一个绝对值，而不是相对值。内存最终以字节为单位，但通常使用更大的度量单位。可以用十进制和二进制形式指定值:见表 2-3 。

表 2-3 样本内存值的结果，以字节为单位

| 后缀 | 价值 | 例子 | 以字节为单位的示例 |
| --- | --- | --- | --- |
| 不适用的 | Five hundred and twelve | Five hundred and twelve | Five hundred and twelve |
| 千公斤 | One thousand | 128K | One hundred and twenty-eight thousand |
| 谁(kibi) | One thousand and twenty-four | 128Ki | One hundred and thirty-one thousand and seventy-two |
| 百万英镑 | 1000² | 128 米 | One hundred and twenty-eight million |
| 米(mebi) | 1024² | 128 米 | One hundred and thirty-four million two hundred and seventeen thousand seven hundred and twenty-eight |

## 附录：Dockerfile ENTRYPOINT 与 kubectl 命令

每当需要覆盖 Dockerfile 的`ENTRYPOINT`以及命令形式`kubectl run`和`kubectl exec`时，必须添加`--command`标志，以便双连字符`--`之后的第一个参数被视为命令，而不是入口点的第一个参数。例如，下面的祈使句

```bash
# Clean up the environment first

$ kubectl run alpine --image=alpine \
    --restart=Never --command -- sh -c date
pod/alpine created

$ kubectl logs alpine
Tue Sep 25 20:28:22 UTC 2018
```

等效于下面的声明性代码:

```yaml
# alpine-mixed.yaml
apiVersion: v1
kind: Pod
metadata:
 name: alpine
spec:
  containers:
  - name: alpine
    image: alpine
    command:
    - sh
    args:
    - -c
    - date
```

```bash
$ kubectl apply -f alpine-mixed.yaml
pod/alpine created

$ kubectl logs alpine
Tue Sep 25 20:30:10 UTC 2018
```

在实践中，如前所述，很少需要处理表 2-1 中呈现的排列，因为大多数 Docker 映像不声明麻烦的`ENTRYPOINT`参数，因此，习惯上简单地使用`pod.spec.containers.args`作为数组，其中第一个元素是命令，第二个和后面的元素是它的参数。

表 2-1 ENTRYPOINT 与命令的排列

| 尝试 | `n/a` | `n/a` | `n/a` | 尝试 |
| --- | --- | --- | --- | --- |
| 尝试 | `n/a` | ["嘘"] | `n/a` | 嘘 |
| `n/a` | ["bash"] | `n/a` | `n/a` | 尝试 |
| [" c "，" ls"] | ["bash"] | `n/a` | `n/a` | 巴沙尔·c·ls |
| `n/a` | ["bash"] | ["-c "，"日期"] | `n/a` | bash -c 日期 |
| [" c "，" ls"] | ["bash"] | ["-c "，"日期"] | `n/a` | bash -c 日期 |
| [" c "，" ls"] | ["bash"] | ["-c "，"日期"] | ["嘘"] | sh -c 导弹 |

| 千兆克 | 1000³ | 第一代 | One billion |

| Gi(如) | 1024³ | 1Gi | One billion seventy-three million seven hundred and forty-one thousand eight hundred and twenty-four |

关于*请求*和*限制*的最后一点评论是，它们并不相互排斥。*请求*指定了容器在*正常情况下运行的界限*，而限制代表了*最大上限*。就 CPU 而言，包括 GKE 在内的大多数 Kubernetes 实现通常会对容器进行节流，但是超过限制值的内存消耗可能会导致突然终止。

### 注意

指定一个过于悲观的`pod.spec.resources.limits`值可能会导致灾难性的后果；整个舰队的吊舱可能会不断被杀死和重建，因为他们一再超过指定的上限。在决定使用哪些值之前，最好先在现实条件下对适用应用的运行时行为进行采样。

## Pod 卷和卷装载

Kubernetes 中的卷是一种抽象，用于使类似 Unix 的文件系统可以从 Pod 的容器中访问。容器自己的文件系统和卷之间的主要区别在于，大多数卷类型超越了容器的生命周期。换句话说，每当容器崩溃、存在或重新启动时，写入容器文件系统的文件就会丢失。

类似于 Unix 中的`mount`命令，卷提供了封装实际存储机制及其位置的抽象。就容器而言，卷只是一个本地目录。但是，卷的实施和属性可能会有很大差异:

*   它可能只是一个临时文件系统，这样单个 Pod 中的容器就可以交换数据。这样的卷类型称为`emptyDir`。

*   它可能是*节点的文件系统*中的一个目录，例如`hostPath`——如果 Pod 被调度到不同的节点，将无法访问该目录。

*   可能是*网络存储设备*比如*谷歌云存储*卷(简称`gcePersistentVolume`)或者 NFS 服务器。

让我们从最常见、最简单的卷开始:Pod 中的临时文件系统，称为`emptyDir`。`emptyDir`卷类型与 Pod 生命周期密切相关，可以使用 tmpfs(一种 RAM 支持的文件系统)来获得更快的读/写速度。这是同一 Pod 中两个或更多容器交换数据的默认卷类型。声明 Pod 卷涉及两个方面:

1.  在`spec.volumes`下声明并*命名*(我们将使用`data`)Pod 级别的卷，并指定卷类型:在我们的例子中为`emptyDir`

2.  *在`spec.containers.volumeMounts`下的每个适当的容器中安装*相关的卷，并在容器中指定将用于访问引用卷的路径(我们选择了`/data/`)

我们现在将把`data`的`spec.volumes`和`spec.containers.volumeMounts`声明组装成一个完整的 Pod 清单文件，称为`alpine-emptyDir.yaml`:

```yaml
# alpine-emptyDir.yaml
apiVersion: v1
kind: Pod
metadata:
 name: alpine
spec:
  volumes:
    - name: data
      emptyDir:
  containers:
  - name: alpine
    image: alpine
    args:
    - sh
    - -c
    - |
      date >> /tmp/log.txt;
      date >> /data/log.txt;
      sleep 20;
      exit 1; # exit with error
    volumeMounts:
      - mountPath: "/data"
        name: "data"
```

`alpine-emptyDir.yaml`清单将运行一个 shell 脚本，将`date`命令的输出记录到`/tmp/log.txt`和`/data/log.txt`中。然后，它将等待 20 秒并出错退出，这将强制容器重启，除非`pod.spec.restartPolicy`属性被设置为`Never`。

目标是运行 Pod 并让它“崩溃”至少两次:

```bash
$ kubectl apply -f alpine-emptyDir.yaml
pod/alpine created

$ kubectl get pod -w
NAME    READY STATUS             RESTARTS  AGE
alpine  1/1   Running            0          0s
alpine  0/1   Error              0         18s
alpine  1/1   Running            1         19s
alpine  0/1   Error              1         39s
alpine  0/1   CrashLoopBackOff   1         54s
alpine  1/1   Running            2         54s
...
```

在第三次重启时，我们查询`/tmp/log.txt`和`/data/log.txt:`的内容

```bash
$ kubectl exec alpine -- \
    sh -c "cat /tmp/log.txt ; \
    echo "---" ; cat /data/log.txt"
Wed Sep 26 07:20:38 UTC 2018
---
Wed Sep 26 07:19:43 UTC 2018
Wed Sep 26 07:20:04 UTC 2018
Wed Sep 26 07:20:38 UTC 2018
```

正如所料，`/tmp/log.txt`只显示了日期时间戳的一个实例，而`/data/log.txt`显示了三个实例，尽管容器已经崩溃了三次。这是因为，如前所述，`emptyDir`与 POD 的生命周期息息相关。事实上，删除并重启 Pod 将会删除`emptyDir`，因此在重启 Pod 后立即查询`/data/log.txt`将只显示一个条目:

```bash
$ kubectl delete -f alpine-emptyDir.yaml
pod "alpine" deleted

$ kubectl apply -f alpine-emptyDir.yaml
pod/alpine created

$ kubectl exec alpine -- cat /data/log.txt
Wed Sep 26 11:25:09 UTC 2018
```

一种*似乎是`emptyDir`卷型的*更稳定的替代品是`hostPath`卷型。这种类型的卷会在节点的文件系统中装入一个实际目录:

```yaml
# alpine-hostPath.yaml
...
spec:
  volumes:
    - name: data
      hostPath:
        path: /var/data
...
```

`hostPath`卷类型对于以只读方式访问 Kubernetes 文件(如`/var/log/kube-proxy.log`)很有用，但对于存储我们自己的文件来说，它不是一个好的卷类型。主要有两个原因。首先，除非我们指定一个节点选择器(在前面的几节中有更多关于标签和选择器的内容)，否则 Pods 可能会被安排在任何随机的节点上运行。这意味着一个 Pod 可能最初在节点`6m9k`上运行，但是在删除和重建事件之后在`7tck`上运行:

```bash
$ kubectl get pods -o wide
NAME   READY STATUS  RESTARTS AGE IP         NODE
alpine 1/1   Running 8        23m 10.36.0.10 *-6m9k

$ kubectl delete pod/alpine
pod/alpine deleted
$ kubectl apply -f alpine-hostPath.yaml
pod/alpine created

$ kubectl get pods -o wide
NAME   READY STATUS  RESTARTS AGE IP         NODE
alpine 1/1   Running 1        23m 10.36.0.11 *-7tck
```

不鼓励使用`hostPath`存储用户文件的第二个原因是 Kubernetes 节点本身可能会因为升级、打补丁等原因而被破坏和重新创建。，对用户创建的数据的保存和/或稳定名称的使用没有任何保证。同样，一般故障也可能阻止节点恢复。在这种情况下，无论何时恢复和/或重新创建新节点，都不会保留或回收其系统卷。

## 外部卷和 Google 云存储

我们在上一节中看到的`emptyDir`和`hostPath`卷类型仅适用于 Kubernetes 集群。前者绑定到 Pod 的生命周期，而后者绑定到节点的分配。

对于严重的长期数据持久性，我们经常需要访问完全独立于 Pod 和整个 Kubernetes 集群本身的企业级存储。一种这样的存储是 GCP 的谷歌云存储，我们在其中定义的卷被简单地称为 ?? 磁盘。

让我们继续使用`gcloud command:`创建一个 1GB 的磁盘

```
$ gcloud compute disks create my-disk --size=1GB \
    --zone=europe-west2-a
Created
NAME     ZONE            SIZE_GB  TYPE         STATUS
my-disk  europe-west2-a  1        pd-standard  READY
```

现在，我们在 Pod 清单中要做的就是使用`pdName`属性声明一个`gcePersistentDisk`卷类型和引用`my-disk`。由于磁盘是通用的块设备，我们还需要使用`fsType`属性指定特定的文件系统类型:

```
# alpine-disk.yaml
...
spec:
  volumes:
    - name: data
      gcePersistentDisk:
        pdName: my-disk
        fsType: ext4
...
```

除了更改卷类型之外，我们还将修改 shell 脚本，以便它能够跟踪`/data/log.txt`,而不是以错误结束:

```
# alpine-disk.yaml
...
spec:
  containers:
  - name: alpine
    image: alpine
    args:
    - sh
    - -c
    - date >> /data/log.txt; cat /data/log.txt
...
```

Pod 将运行一次并完成，生成一个日期条目，现在可以使用`kubectl logs`进行检查:

```
$ kubectl apply -f alpine-disk.yaml
pod/alpine created

# Wait until the pod's status is Running first

$ kubectl logs alpine
Fri Sep 28 15:26:08 UTC 2018
```

我们现在将删除*Kubernetes 群集*本身，并开始一个新的、全新的群集，以证明存储具有分离的生命周期:

```
$ ~/kubernetes-gcp/chp1/destroy.sh
# Wait a couple of minutes
$ ~/kubernetes-gcp/chp1/create.sh
Creating cluster...
```

如果我们应用`alpine-disk.yaml` Pod 清单，我们将看到除了刚才生成的日期条目之外，上次运行的日期条目仍然存在:

```
$ kubectl apply -f alpine-disk.yaml
pod/alpine created

$ kubectl logs alpine
Fri Sep 28 15:26:07 UTC 2018
Fri Sep 28 15:46:11 UTC 2018
```

其他云供应商也有类似的卷类型。比如 AWS 里有`awsElasticBlockStorage`而 Azure 里有`azureDisk`。Kubernetes 团队几乎在每个新版本中都不断增加对其他存储机制的支持。如需最新名单，请查看 [`https://kubernetes.io/docs/concepts/storage/volumes/`](https://kubernetes.io/docs/concepts/storage/volumes/) 。

有关每种卷类型的设置和字段的更多信息，也可以使用`kubectl explain`命令，例如`kubectl explain pod.spec.volumes.azureDisk`。

## Pod 健康和生命周期

Kubernetes 能够通过一种叫做*探针*的机制持续监控 Pod 的健康状态。可以在两个不同的类别下声明探测:*就绪*和*存活*:

*   **准备就绪** **:** 容器*准备就绪*以服务用户请求，以便 Kubernetes 可以决定是否*添加*或*从服务*负载均衡器*中移除*Pod。

*   **活跃度** **:** 容器正在按照设计者的意图运行*，以便 Kubernetes 可以决定容器是否“卡住”并且必须*重启。**

    ```
    # Pod manifest file snippet
    spec:
      containers:
         - image: ...
           readinessProbe:
             # configuration here
           livenessProbe:
             # configuration here
    ```

在`readinessProbe`和`livenessProbe`下声明了相同类型的探针，其中典型的有基于*命令的*、 *HTTP* 和 *TCP* :

*   **基于命令的** **:** Kubernetes 在容器内运行命令，检查结果是否成功(返回代码= 0)。

*   **HTTP** **:** Kubernetes 查询一个 HTTP URL，检查返回码是否大于等于 200 但小于 400。

*   **TCP** **:** Kubernetes 只是检查它是否设法打开了一个指定的 TCP 端口。

让我们从基于命令的探测开始。这是最容易实现的，因为它涉及到运行任意命令；只要退出状态代码为 0，容器就被认为是健康的。例如:

```
# Pod manifest file snippet
spec:
  containers:
    - image: ...
      livenessProbe:
        exec:
          command:
          - cat
          - /tmp/healthy
        initialDelaySeconds: 5
        periodSeconds: 5
```

在这个代码片段中，只有当`/tmp/healthy`存在时，`cat /tmp/healthy`才会返回退出代码 0。这种方法允许向不暴露网络接口的应用添加健康探测器，或者即使暴露了网络接口，这种接口也不能被检测以提供健康状态信息。

现在让我们来看看 HTTP 探针。最基本的 HTTP 探测只是查看 web 服务器的 HTTP 响应状态，检查它是否在 200 和 399 之间；它不要求任何特定的返回主体。任何其他代码都会导致错误。例如，下面的代码片段可以看作是运行`curl -I http://localhost:8080/healthy`命令并检查`HTTP`头的状态:

```
# Pod manifest file snippet
spec:
  containers:
     - image: ...
       livenessProbe:
         httpGet:
           path: /healthy
           port: 8080
         initialDelaySeconds: 5
         timeoutSeconds: 1
```

其他属性包括

*   `host`:托管 URL 的主机名；默认情况下，这是 Pod IP。

*   `scheme` : HTTP(默认)或 HTTPS(将跳过证书验证)。

*   `httpHeaders`:自定义 HTTP 头。

最后一种探针是 TCP。在最基本的配置中，TCP 探测器只是测试 TCP 端口是否可以打开。从这个意义上说，它甚至比 HTTP 探测更原始，因为它不需要特定的响应。要实现 TCP 探测，我们只需要指定`tcpSocket`探测类型及其`port`属性:

```
# Pod manifest file snippet
spec:
  containers:
     - image: ...
       livenessProbe:
         tcpSocket:
           port: 9090
         initialDelaySeconds: 15
         periodSeconds: 20
```

既然我们已经介绍了三种不同的探测类型，那么让我们来看看在就绪性和活性上下文中使用它们之间的区别，以及其他附加属性的含义，比如我们还没有讨论过的`initialDelaySeconds`和`periodSeconds`。

就绪探测器和活跃度探测器的区别在于，就绪探测器告诉 Kubernetes 容器是否应该从服务对象中移除，而服务对象通常通过负载均衡器向外部消费者公开（参见第四章），而活跃度探测器告诉 Kubernetes 容器是否必须重启。从配置的角度来看，两种情况下的低级检查是相同的。只需将特定的探测命令（如`httpGet`）放在`livenessProbe`或`readinessProbe`下即可：

```
# Pod manifest file snippet
spec:
  containers:
     - image: ...
       # A health check failure will result in a
       # container restart
       livenessProbe:
         httpGet:
         ...
# Pod manifest file snippet
spec:
  containers:
     - image: ...
       # A health check failure will result in the
       # container being taken off the load balancer
       readinessProbe:
         httpGet:
         ...
```

单个容器定义通常同时具有就绪性和活性探测。它们并不相互排斥。

在我们结束这一部分之前，剩下要讨论的是*如何频繁*以及在何种*条件下*一个探测将导致声明一个 Pod 为无响应，或者不能服务请求，分别是在活跃度和就绪上下文的情况下。使用`initialDelaySeconds`、`timeoutSeconds`、`periodSeconds`和`failureThreshold`属性来实现对探测器的细粒度行为控制。例如：

```
# Pod manifest file snippet
spec:
  containers:
     - image: ...
       livenessProbe:
         httpGet:
           path: /healthy
           port: 8080
         initialDelaySeconds: 5
         timeoutSeconds: 1
         periodSeconds: 10
         failureThreshold: 3
         successThreshold: 1
```

让我们一次看一个属性：

```
initialDelaySeconds: 5
```

这里我们说，我们希望在探测开始之前至少等待五秒钟。例如，对于启动可能需要一段时间的 web 服务器，这很有用：

```
timeoutSeconds: 1
```

如果我们的服务响应有点慢，我们可能希望给它额外的时间。在这种情况下，我们在端口 8080 上的 http 服务器几乎必须立即响应（在一秒钟内）：

```
periodSeconds: 10
```

我们不能每一秒钟都发垃圾邮件。我们应该做一个检查，对结果满意，然后回来做另一个测试。该属性控制探测器运行的频率：

```
failureThreshold: 3
```

我们应该仅仅因为一个错误就认为探测检查失败吗？肯定不会。此属性控制需要多少次失败才能认为容器对外部世界失败：

```
successThreshold: 1
```

这很奇怪。成功门槛有什么用？嗯，有了`failureThreshold`，我们可以控制需要多少*个连续的*故障来解释一个容器故障（无论是在就绪性还是活性上下文中）。这就像一个计数器：一次失败，两次失败，三次失败，然后…砰！。但是我们如何重置这个计数器呢？通过计数成功的探测检查。默认情况下，只需要一个成功的结果就可以将计数器重置为零，但我们可能会更悲观，等待两个或更多。

表 2-4 总结了所讨论的属性，并显示了它们的默认值和最小值。

表 2-4 探测器属性的默认值和最小值

| 探测属性名称 | 默认 | 最低限度 |
| :--- | :--- | :--- |
| `initialDelaySeconds` | 不适用的 | 不适用的 |
| `periodSeconds` | Ten | one |
| `timeoutSeconds` | one | one |
| `successThreshold` | 1* | one |
| `failureThreshold` | three | one |

我们还可以看看这些属性是如何在一些关键阶段适应 Pod 生命周期的。这一分类可能有助于从另一个角度阐明它们的适用性：

1.  **容器已创建：** 此时，探测器还没有运行。在转换到由`initialDelaySeconds`属性设置的（2）之前有一个等待状态。
2.  **探测开始：** 这是当失败和成功计数器被设置为零并且转换到（3）时发生的。
3.  **运行探测检查：** 当执行特定检查（如 HTTP）时，由`timeoutSeconds`属性设置的超时计数器启动。如果检测到故障或超时，则转换到（4）。如果没有超时并且检测到成功状态，则转移到（5）。
4.  **失败：** 这种情况下，失败计数器递增，成功计数器置零。然后，有一个到（6）的过渡。
5.  **成功：** 在这种情况下，成功计数器递增，并转换到（6）。如果成功计数器大于或等于`successThreshold`属性，则失败计数器被设置为零。
6.  **确定故障：** 如果故障计数器大于或等于由`failureThreshold`属性指定的值，探测器报告故障——该动作将取决于它是就绪还是活动探测器。否则，将有一个由`periodSeconds`属性确定的等待状态，然后将发生到（3）的转换。

这个关于 Pod 生命周期的视图是以探针的行为为中心的。第九章对 Pod 生命周期进行了更全面的描述，有助于理解其在服务控制器和有状态服务方面的含义。

## 名称空间

名称空间是 Kubernetes 中的一个通用概念，而不是 Pods 的专有概念，但是在 Pods 的上下文中了解它们很方便，因为最终，Kubernetes 中的所有工作负载都位于 Pods 中，并且所有 Pods 都位于一个名称空间中。

名称空间是 Kubernetes 用来按照用户定义的标准隔离资源的机制。例如，名称空间可以隔离开发生命周期环境，如开发、测试、登台和生产。他们还可以帮助组织相关资源，而不一定打算建立一个中国墙；例如，一个名称空间可能用于将“产品目录”组件组合在一起，而另一个名称空间用于“订单履行”组件。

让我们以一种相当经验性的方式来看待名称空间。运行`kubectl get pod`时，似乎什么都没有，除非我们启动自己的 Pod，如`alpine`：

```
$ kubectl get pod
NAME      READY     STATUS    RESTARTS   AGE
alpine    1/1       Running   0          31m
```

这是一种错觉，因为大多数 Kubernetes 命令的目标是用户第一个对象运行的名称空间`default`。事实上，大多数 Kubernetes 命令都可以被认为隐含了标志`-n default`，这是`--namespace=default`的快捷方式：

```
$ kubectl get pod -n default
NAME      READY     STATUS    RESTARTS   AGE
alpine    1/1       Running   0          33m
```

正如我们之前提到的，Kubernetes 中几乎所有的工作负载都位于 pod 中。这不仅适用于用户创建的工件，也适用于 Kubernetes 基础设施组件。Kubernetes 自己的大部分实用程序和进程都是作为常规的 Pods 实现的，但是它们在默认情况下看起来是不可见的，因为它们恰好位于一个名为`kube-system`的独立名称空间中。

```
$ kubectl get pod -n kube-system
NAME                    READY STATUS   RESTARTS   AGE
event-exporter-*-vsmlb  2/2   Running  0          2d
fluentd-gcp-*-gz4nc     2/2   Running  0          2d
fluentd-gcp-*-lq2lx     2/2   Running  0          2d
fluentd-gcp-*-srg92     2/2   Running  0          2d
heapster-*-xwmvv        3/3   Running  0          2d
kube-dns-*-p95tp        4/4   Running  0          2d
kube-dns-*-wjzqz        4/4   Running  0          2d
...
```

这些都是普通的 Pod。我们可以对它们运行我们目前所学的所有命令。我们只需要记住给我们使用的每个命令添加`-n kube-system`标志。否则 Kubernetes 会假设`-n default`。例如，让我们看看在名为`kube-dns-*-p95tp`的 Pod 中找到的第一个容器内部正在运行什么进程:

```
$ kubectl exec -n kube-system kube-dns-*-p95tp ps
Defaulting container name to kubedns.
PID USER TIME COMMAND
  1 root 4:35 /kube-dns --domain=cluster.local. ...
 12 root 0:00 ps
```

如果我们想要识别给定 Pod 被分配到的名称空间，我们可以将标志`--all-namespaces`与`kubectl get`命令一起使用。例如:

```
$ kubectl get pod --all-namespaces
NAMESPACE    NAME                   READY STATUS
default      alpine                 1/1   Running
kube-system  event-exporter-*-vsmlb 2/2   Running
kube-system  fluentd-gcp-*-gz4nc    2/2   Running
...
```

请注意在这个输出中，第一列是如何标识定义每个 Pod 的名称空间的。我们还可以使用`kubectl get namespaces`列出现有的名称空间本身:

```
$ kubectl get namespace
NAME          STATUS    AGE
default       Active    2d
kube-public   Active    2d
kube-system   Active    2d
```

名称空间是 Kubernetes 对象之间最难的逻辑分离形式。假设我们定义了三个不同的名称空间，分别叫做`ns1`、`ns2`和`ns3`:

```
$ kubectl create namespace ns1
namespace/ns1 created
$ kubectl create namespace ns2
namespace/ns2 created
$ kubectl create namespace ns3
namespace/ns3 created
```

我们现在可以在每个名称空间中运行一个名为`nginx`的 Pod，而不会有任何 Pod 名称冲突:

```
$ kubectl run nginx --image=nginx --restart=Never \
    --namespace=ns1
pod/nginx created
$ kubectl run nginx --image=nginx --restart=Never \
    --namespace=ns2
pod/nginx created
$ kubectl run nginx --image=nginx --restart=Never \
    --namespace=ns3
pod/nginx created

$ kubectl get pod –-all-namespaces | grep nginx
ns1       nginx   1/1   Running     0    1m
ns2       nginx   1/1   Running     0    1m
ns3       nginx   1/1   Running     0    1m
```

## 标签

标签只是用户定义的(或 Kubernetes 生成的)键/值对，它们与一个 Pod(以及任何其他 Kubernetes 对象)相关联。它们对于描述元信息的小元素(键和值都限制在 63 个字符以内)非常有用，例如

*   一系列相关对象(例如，同一 Pod 的副本)

*   版本号

*   环境(例如，开发、试运行、生产)

*   部署类型(例如，canary 发布或 A/B 测试)

标签是 Kubernetes 中的一个基本概念，因为它是促进编排的机制。当多个 pod(或其他对象类型)被“编排”时，控制器对象(如部署)管理一群 pod 的方式是选择它们的标签，我们将在第三章中看到。

例如，`kubectl run`命令为每个 Pod 添加一个名为“run”的标签，其值为 Pod 的给定的名称:

```
$ kubectl run nginx --image=nginx --restart=Never
pod/nginx created

$ kubectl get pods --show-labels
NAME   READY  STATUS    RESTARTS   AGE    LABELS
nginx  1/1    Running   0          44s    run=nginx
```

正如在这个输出中看到的，`--show-labels`标志显示了已经为列出的对象声明的标签。标签既可以强制设置，也可以声明设置。例如，下面的 Pod 清单将标签`env`和`author`分别设置为`prod`和`Ernie`:

```yaml
# nginx-labels.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    env: prod
    author: Ernie
spec:
  containers:
  - image: nginx
    name: nginx
  restartPolicy: Never
```

这相当于以下命令式语法:

```
$ kubectl run nginx --image=nginx --restart=Never \
    -l "env=prod,author=Ernie"
```

`-l`标志是`--labels="<LABELS>"`的快捷方式，其中`<LABELS>`是逗号分隔的键/值对列表。通过运行`kubectl apply -f nginx-labels.yaml`和使用之前看到的命令性命令，我们可以观察到两个用户定义的标签`author`和`env`已经被设置，而不是默认的`run=nginx`标签:

```
$ kubectl get pods --show-labels
NAME  READY STATUS  AGE LABELS
nginx 1/1   Running 3m  author=Ernie,env=prod
```

在我们继续之前，让我们通过创建两个标签略有不同的 nginx Pods 来增加一点复杂性:

```
$ kubectl run nginx1 --image=nginx --restart=Never \
    -l "env=dev,author=Ernie"
pod/nginx1 created

$ kubectl run nginx2 --image=nginx --restart=Never \
    -l "env=dev,author=Mohit"
pod/nginx2 created
```

标签的用处不仅仅在于向离散对象添加任意元数据(目前只是 Pods，因为我们还没有涉及其他资源类型)，还在于处理它们的集合。尽管标签是与模式无关的，但是认为我们是在数据库中定义列类型还是有帮助的。例如，现在我们知道了 pod`nginx`、`nginx1`和`nginx2`有一个共同点，即它们分别通过`env`和`author`标签声明了它们的环境和作者，我们可以使用`-L <LABEL1,LABEL2,...>`标志指定我们希望这些值被列为特定的列:

```
$ kubectl get pods -L env,author
NAME    READY   STATUS  RESTARTS  AGE   ENV   AUTHOR
nginx   1/1     Running 0         11m   prod  Ernie
nginx1  1/1     Running 0         6m    dev   Ernie
nginx2  1/1     Running 0         5m    dev   Mohit
```

如果我们不能制定诸如“给我作者是 Ernie 的对象”或“那些有`caution`标签的对象”这样的查询，标签就没有用了。这种表达式被称为*选择器表达式*。第一个问题是基于等式的表达式，而第二个问题是基于集合的表达式。选择器表达式或简称为*选择器*在许多控制器对象的清单中声明，以将它们与它们的依赖项连接起来，但它们也可以通过`-l <SELECTOR-EXPRESSION>`标志强制表达，这是`--selector=<SELECTOR-EXPRESSION>`的快捷方式。

例如，第一个问题表述如下:

```
$ kubectl get pods -l author=Ernie
NAME      READY     STATUS    RESTARTS   AGE
nginx     1/1       Running   0          30m
nginx1    1/1       Running   0          24m
```

我们也可以否定等式表达式，并要求那些 Pods 的作者*不是* Ernie:

```
$ kubectl get pods -l author!=Ernie
NAME      READY     STATUS    RESTARTS   AGE
nginx2    1/1       Running   0          24m
```

基于集合的问题是关于成员资格的。几分钟前，我们曾询问过标签名为`caution`的吊舱。在这种情况下，我们只需指定标签名称:

```
$ kubectl get pods -l caution
No resources found.
```

的确，我们还没有定义一个`caution`标签。要询问那些没有标签的对象，我们只需在标签前加上感叹号，如下所示:

```
$ kubectl get pods -l \!caution
NAME      READY     STATUS    RESTARTS   AGE
nginx     1/1       Running   0          37m
nginx1    1/1       Running   0          32m
nginx2    1/1       Running   0          31m
```

一种更高级的基于集合的选择器是我们使用`<LABEL> in (<VALUE1>,<VALUE2>,...)`语法测试多个值的选择器(`notin`用于求反)。例如，让我们列出那些作者是 Ernie 或 Mohit 的 pod:

```
$ kubectl get pods -l "author in (Ernie,Mohit)"
NAME      READY     STATUS    RESTARTS   AGE
nginx     1/1       Running   0          50m
nginx1    1/1       Running   0          44m
nginx2    1/1       Running   0          43m
```

也可以在运行时使用`kubectl label <RESOURCE-TYPE>/<OBJECT-IDENTIFIER> <KEY>=<VALUE>`命令更改标签。如果我们正在改变一个现有的标签，还必须添加`--overwrite`标志。例如:

```
$ kubectl label pod/nginx author=Bert --overwrite
pod/nginx labeled

$ kubectl get pods -L author
NAME   READY  STATUS    RESTARTS   AGE    AUTHOR
nginx  1/1    Running   0          51m    Bert
nginx1 1/1    Running   0          46m    Ernie
nginx2 1/1    Running   0          45m    Mohit
```

现在，我们可以通过请求那些作者既不是 Ernie 也不是 Mohit 的 pod 来再次运行基于集合的查询:

```
$ kubectl get pods -l "author notin (Ernie,Mohit)"
NAME      READY     STATUS    RESTARTS   AGE
nginx     1/1       Running   0          54m
```

最后，可以使用`kubectl label <RESOURCE-TYPE>/<OBJECT-IDENTIFIER> <KEY>-`移除标签(注意末尾的减号)。以下两条语句添加和删除`nginx`的`caution`标签:

```
$ kubectl label pod/nginx caution=true
pod/nginx labeled

$ kubectl label pod/nginx caution-
pod/nginx labeled
```

## 释文

注释类似于标签，因为它们是一种基于键/值的元数据。但是，它们的目的是存储不可识别、不可选择的数据—选择表达式对注释不起作用。

在大多数情况下，注释是静态的，而不是易变的元数据。它们在`pod.metadata.annotations`内声明:

```
# Pod manifest file snippet
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  annotations:
    author: Michael Faraday
    e-mail: michael@faraday.com
```

此外，注释不像标签值那样有 63 个字符的限制。它们可能包含无结构的长字符串。

注释的检索通常是通过 JSONPath 来完成的，因为这并不是针对选择器表达式的。例如，如果`author`被定义为`nginx`上的注释字段，我们可以使用以下命令:

```
$ kubectl get pod/nginx -o jsonpath \
    --template="{.metadata.annotations.author}"
Michael Faraday
```

## 摘要

在本章中，我们学习了如何使用 Kubernetes Pods 启动、交互和管理容器化的应用。这包括参数的传递、数据的进出以及网络端口的暴露。然后，我们探讨了更高级的特性，比如 CPU 和 RAM 约束的设置、外部存储的安装以及使用探针进行健康检查的工具。最后，我们展示了标签和注释如何帮助标记、组织和选择窗格——以及几乎任何其他 Kubernetes 对象类型。

本章中所获得的理解足以将 Kubernetes 集群视为一台拥有大量 CPU 和 RAM 的巨型计算机，可以在其中部署整体工作负载。从这个意义上说，这一章是独立的。例如，以一种整体的方式安装一个传统的三层应用，如 WordPress——禁止在公共互联网上公开，在第四章中讨论——不需要我们在这里讨论的特性。

接下来的章节都是关于通过使用 Kubernetes 控制器来超越传统单片的特性，这些控制器为我们提供了高级功能，如高可用性、容错、服务发现、作业调度和分布式数据存储的工具。