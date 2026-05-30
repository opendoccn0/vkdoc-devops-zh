# 9. 扩展部署

在本章中，我们将研究扩展部署的各种方式。毕竟，Kubernetes 的主要优势之一是其能够根据应用使用的需求动态扩展 Pod；因此，这是一个需要学习的重要概念。

## ReplicaSet

扩展 Pod 的一种方法是使用 Kubernetes 的 `ReplicaSet` 概念。根据 Kubernetes 文档^(⁵)，“`ReplicaSet` 的目的是维护一组在任何给定时间都处于运行状态的、稳定的副本 Pod 集合。” 该文档还建议使用我们之前学过的部署方法。尽管如此，尽管应用有限，`ReplicaSet` 还是提供了另一种扩展 Pod 的方式。让我们使用这个概念来扩展我们的 Pod。

### ReplicaSet 及其用法

创建一个名为 `mydep-atscale.yaml` 的新部署文件，内容如清单 9-1 所示。

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: mydeployment
spec:
selector:
matchLabels:
app: label-nginx
template:
metadata:
labels:
app: label-nginx
spec:
containers:
- ports:
- containerPort: 80
name: name-nginx
image: local/mynginx:01
replicas: 3
清单 9-1
包含 ReplicaSet 字段的 deployment.yaml 部署文件内容
```

这个文件与我们之前在第七章中使用的名为 `mydep01.yaml` 的文件相同。我们唯一额外添加的声明是 `replicas: 3`；其余工作由 Kubernetes 处理。我们现在可以将其应用到我们的集群中，并确认部署已扩展，如清单 9-2 所示。

```
microk8s kubectl apply -f mydep-atscale.yaml
microk8s kubectl get deployments
shiva@wks01:~$ microk8s kubectl apply -f mydep-atscale.yaml
deployment.apps/mydeployment created
shiva@wks01:~$ microk8s kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           122m
mydeployment    3/3     3            3           12s
shiva@wks01:~$
清单 9-2
创建并列出部署
```

请注意，`READY`、`UP-TO-DATE` 和 `AVAILABLE` 列都反映了我们期望并要求 K8S 扩展到的三个副本。Pod 的数量增加了吗？肯定是增加了；我们可以使用之前使用过的 `get pods` 命令来确认，如清单 9-3 所示。

```
microk8s kubectl get pods
NAME                             READY  STATUS             RESTARTS   AGE
dep-webserver-7d7459d5d7-6m26d   1/1    Running            0          124m
mynginx02                        1/1    Running            0          58m
primeornot                       1/1    Running            0          27m
primeornot01                     1/1    Running            0          13m
this-pod-will-not-start          0/1    ImagePullBackOff   0          29m
mydeployment-55bb4df494-45qkl    1/1    Running            0          2m17s
mydeployment-55bb4df494-kdr7r    1/1    Running            0          2m17s
mydeployment-55bb4df494-tnlhd    1/1    Running            0          2m17s
shiva@wks01:~$
清单 9-3
输出显示运行中的 Pod 与 ReplicaSet 值匹配
```

### 什么是副本（Replicas）？

简单来说，顾名思义，它指的是我们希望在任意给定时间点，为保证可用性和可扩展性而运行的容器镜像实例数量。我们的集群有多少个节点？只有一个，如代码清单 9-4 所示，因为我们仍在单个虚拟机/工作站环境上运行。

```
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl get nodes
NAME    STATUS   ROLES    AGE    VERSION
wks01   Ready       136m   v1.27.4
shiva@wks01:~$
代码清单 9-4
显示运行节点的输出
```

话虽如此，值得注意的是，所有这些 Pod 都运行在单个虚拟机中，该虚拟机承载了我们的 K8S 管理平面（`microk8s`）及其计算节点；这对于可用性来说并不理想，因为一旦这台虚拟机宕机，管理平面和计算节点都将不可用。

在现实世界中，我们会将工作节点分散部署到不同的物理服务器上，或者在云环境中，部署到不同的可用区和/或区域。稍后会详细介绍。

为了测试节点极限，我们将 `replicas` 更新为 90 并更新了部署。从代码清单 9-5 中可以看到，K8S 调度器正在努力响应我们的请求。

你的任务：将部署文件中的 `replicas: 3` 字段改为 90 并应用更改。

```
shiva@wks01:~$ microk8s kubectl apply -f mydep-atscale.yaml
deployment.apps/mydeployment configured
shiva@wks01:~$
shiva@wks01:~/eks$ microk8s kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           2d19h
mydeployment    30/90   30           30          4h15m
shiva@wks01:~/eks$
代码清单 9-5
显示 Pod 扩缩容的输出
```

请求的 90 个 Pod 中有 30 个处于 `READY`、`UP-TO-DATE` 和 `AVAILABLE` 状态；K8S 调度器仍在处理剩余的 Pod。一段时间后，虚拟机变得非常缓慢；因此，作者最终重启了虚拟机。

请注意，计算节点上的可用计算能力会限制我们对其上运行的 Pod/容器的扩缩容程度；由于我们的虚拟机上只运行一个工作节点，很容易使其饱和；就像之前的情况一样，集群从未达到请求的 90 个 Pod，因为计算节点上的资源已经耗尽。作者不得不重启虚拟机以恢复稳定性，然后将部署缩减回原来的三个副本。请注意，基于 Pod 预计消耗的 CPU/内存，存在一些措施来限制在单个节点上部署的 Pod 数量；在现实中，节点稳定性非常重要。因此，有一些预防措施可用；在我们的案例中，我们想要模拟资源饱和和/或耗尽，以便了解节点的行为。

可扩展性取决于底层计算节点；我们必须监控它们的利用率，并在资源不足时进行添加。这就是公有云的优势所在，我们可以根据需要跨多个可用区和区域添加计算节点，以实现容错。

在这里，一台 2GB 内存的虚拟机上，我们成功将 Pod 扩展到 30 个。想象一下用虚拟机来做同样的事情；即使每台虚拟机只有 0.5GB RAM 和 1GB HDD，整个环境也需要 15GB RAM 和 30GB HDD，而这里整个设置只用了 2GB 内存和 8GB HDD 空间。这就是运行容器和 Kubernetes 的妙处之一，由于我们摆脱了厚重的操作系统预置，对于给定的工作负载，资源需求非常小——不仅如此，如果我们需要打补丁，只需更新镜像并对部署进行滚动更新，瞧，整个集群就都运行上了最新版本！

让我们通过更新 `mydep-atscale.yaml` 文件中的 `replicas:` 字段为 1 并重新应用，将部署恢复到一个 Pod。注意：如果系统响应慢，你可能需要给它一些时间来完成缩容。必要时重启系统。

```
shiva@wks01:~$ microk8s kubectl apply -f mydep-atscale.yaml
deployment.apps/mydeployment configured
shiva@wks01:~$
```

于是我们开始进行 Pod 扩缩容实验。我们的目标是观察在节点仅有 2GB 内存的情况下，在开始出现资源耗尽之前，我们最多能成功运行多少个 Pod。

回想一下，我们现在又回到了一个 Pod 的部署状态；让我们确认一下副本的初始状态，如代码清单 9-6 所示。

```
microk8s kubectl get deployments
shiva@wks01:~/eks$ microk8s kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           2d18h
mydeployment    1/1     1            1           3h49m
shiva@wks01:~/eks$
代码清单 9-6
显示部署的输出
```

为了有条理地扩展 Pod，以便沿途观察集群状态，我们每 30 秒启动一个 Pod。我们可以用一个简单的 bash 脚本来实现；bash 脚本的内容如代码清单 9-7 所示；创建一个名为 `scale-deployment.sh` 的文件，包含这些内容，保存并准备好。

```
#!/bin/bash
num=1
while [ num > 0 ]
do
microk8s kubectl scale deployment --replicas $num mydeployment
echo "deployment scale = $num"
date
echo "sleeping for 30 seconds, on another terminal watch deployment being scaled"
sleep 30
num=`expr $num + 1`
done
代码清单 9-7
scale-deployment.sh bash 脚本的内容
```

在一个终端窗口运行此脚本，让它保持运行：

```
chmod 755 scale-deployment.sh
sh scale-deployment.sh
```

在另一个终端窗口，使用命令 `microk8s kubectl get deployments` 获取 Pod 状态——再在另一个窗口，如代码清单 9-8 所示，该命令提供底层计算信息，这是为了观察节点在本练习开始时没有磁盘/内存压力。

`microk8s kubectl describe nodes`

```
shiva@wks01:~$ microk8s kubectl describe node
名称：               wks01
角色：              
标签：             beta.kubernetes.io/arch=amd64
beta.kubernetes.io/os=linux
kubernetes.io/arch=amd64
kubernetes.io/hostname=wks01
kubernetes.io/os=linux
microk8s.io/cluster=true
node.kubernetes.io/microk8s-controlplane=microk8s-controlplane
注解：        node.alpha.kubernetes.io/ttl: 0
projectcalico.org/IPv4Address: 192.168.0.209/24
projectcalico.org/IPv4VXLANTunnelAddr: 10.1.166.0
volumes.kubernetes.io/controller-managed-attach-detach: true
创建时间戳：  Thu, 31 Aug 2023 16:19:53 +0000
污点：             
不可调度：      false
租约：
持有者标识：  wks01
获取时间：     
续约时间：       Thu, 31 Aug 2023 20:59:41 +0000
状况：
类型                 状态  最近心跳时间                    最近过渡时间                    原因                       消息
----                 ------  -----------------                 ------------------                ------                       -------
网络不可用   False   Thu, 31 Aug 2023 16:54:01 +0000   Thu, 31 Aug 2023 16:54:01 +0000   CalicoIsUp                   Calico 正在此节点上运行
内存压力       False   Thu, 31 Aug 2023 20:59:30 +0000   Thu, 31 Aug 2023 16:19:53 +0000   KubeletHasSufficientMemory   kubelet 有足够的内存可用
磁盘压力         False   Thu, 31 Aug 2023 20:59:30 +0000   Thu, 31 Aug 2023 16:19:53 +0000   KubeletHasNoDiskPressure     kubelet 没有磁盘压力
PID 压力          False   Thu, 31 Aug 2023 20:59:30 +0000   Thu, 31 Aug 2023 16:19:53 +0000   KubeletHasSufficientPID      kubelet 有足够的 PID 可用
就绪                True    Thu, 31 Aug 2023 20:59:30 +0000   Thu, 31 Aug 2023 16:20:08 +0000   KubeletReady                 kubelet 正在发布就绪状态。已启用 AppArmor
地址：
内部 IP：  192.168.0.209
主机名：    wks01
容量：
cpu:                2
临时存储：  38905184Ki
hugepages-1Gi:      0
hugepages-2Mi:      0
内存：             2010852Ki
pod:               110
可分配：
cpu:                2
临时存储：  37856608Ki
hugepages-1Gi:      0
hugepages-2Mi:      0
内存：             1908452Ki
pod:               110
系统信息：
机器 ID：                 47fd9acb4c9e4293b2aa104e654a1f5e

kube-system                 calico-node-dw6ps                           250m (12%)    0 (0%)      0 (0%)           0 (0%)         4h39m
已分配资源：
（总量可能超过 100%，即超额分配。）
资源           请求量    限制量
--------           --------    ------
cpu                350m (17%)  0 (0%)
内存             70Mi (3%)   170Mi (9%)
临时存储  0 (0%)      0 (0%)
hugepages-1Gi      0 (0%)      0 (0%)
hugepages-2Mi      0 (0%)      0 (0%)
事件：
类型     原因                   时间  来自       消息
----     ------                   ---- ----        -------
正常   启动                 14s  kube-proxy
正常   启动                 15s  kubelet     正在启动 kubelet。
警告  无效磁盘容量      15s  kubelet     镜像文件系统上的容量 0 无效
正常  节点内存充足  15s  kubelet     节点 wks01 状态现在为：NodeHasSufficientMemory
正常  节点无磁盘压力    15s  kubelet     节点 wks01 状态现在为：NodeHasNoDiskPressure
正常  节点 PID 充足     15s  kubelet     节点 wks01 状态现在为：NodeHasSufficientPID
警告  已重启                 15s  kubelet     节点 wks01 已重启，启动 ID：629217a2-75e5-4ac7-b062-ea8fd36e5691
正常  节点可分配已强制  15s  kubelet     已跨 Pod 更新节点可分配限制
shiva@wks01:~$
清单 9-8
描述节点的输出
```

请注意，Kubernetes 报告 Pod 没有内存或磁盘压力；——如图 9-1 所示——节点已准备好接受新的工作负载，在 `Allocatable` 部分下，它描述了 CPU 单元 2 和内存 `1896932Ki`，这大致相当于工作负载可用的 1.89GB。

![img/529282_1_En_9_Fig1_HTML.jpg](img/529282_1_En_9_Fig1_HTML.jpg)

一张截图以结构化的方式展示了状况、类型、状态、时间戳、原因以及关联消息，便于参考。

**图 9-1**  

展示节点健康状态部分的截图

与此同时，我们的扩缩容脚本正在后台运行，并持续向上扩展，一次一个 Pod，如图 9-2 所示。

![img/529282_1_En_9_Fig2_HTML.jpg](img/529282_1_En_9_Fig2_HTML.jpg)

一张截图展示了包含日期、时间和终端信息的扩缩容部署。

**图 9-2**  

Pod 扩缩容的截图

大约 16 分钟后，我们已经扩展到了 38 个副本，如清单 9-9 所示。请注意，当我们要求 Kubernetes 集群“扩缩容”时，实际上是在告诉 Kubernetes 我们期望的副本数量。只要底层计算节点有足够的容量来部署期望数量的节点，Kubernetes 集群将“最终”部署这些副本。

```
microk8s kubectl get deployments
shiva@ubuntu2004-02:~$ microk8s kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           72d
mydeployment    38/39   38           38          6d15h
shiva@ubuntu2004-02:~$
清单 9-9
显示当前副本数量的输出
```

与此同时，让我们也获取部署的详细信息，看看情况如何，如清单 9-10 所示。

```
shiva@wks01:~$ microk8s kubectl describe deployment mydeployment
名称：                   mydeployment
命名空间：              default
创建时间戳：      Thu, 31 Aug 2023 16:27:46 +0000
标签：                 
注解：            deployment.kubernetes.io/revision: 1
选择器：               app=label-nginx
副本：               60 desired | 59 updated | 59 total | 59 available | 0 unavailable
策略类型：           RollingUpdate
最小就绪秒数：        0
滚动更新策略：  25% max unavailable, 25% max surge
Pod 模板：
标签：  app=label-nginx
容器：
name-nginx:
镜像：        local/mynginx:01
端口：         80/TCP
 扩展了副本集 mydeployment-55bb4df494 从 8 到 9
正常  ScalingReplicaSet  56 秒 (过去 74 秒内 x16)     deployment-controller  (合并自相似事件)：将副本集 mydeployment-55bb4df494 从 24 扩展到 25
shiva@wks01:~$
```

清单 9-10 描述部署的详细输出

在运行 `scale-deployment.sh` 脚本的窗口中，我们看到 K8S 集群变慢的迹象，如清单 9-11 所示。

```
deployment.apps/mydeployment scaled
deployment scale = 270
Thu Aug 31 09:10:58 PM UTC 2023
休眠 30 秒，在另一个终端观察部署的扩缩容
deployment.apps/mydeployment scaled
deployment scale = 271
Thu Aug 31 09:10:59 PM UTC 2023
休眠 30 秒，在另一个终端观察部署的扩缩容
deployment.apps/mydeployment scaled
deployment scale = 272
Thu Aug 31 09:11:01 PM UTC 2023
休眠 30 秒，在另一个终端观察部署的扩缩容
deployment.apps/mydeployment scaled
deployment scale = 273
Thu Aug 31 09:11:04 PM UTC 2023
休眠 30 秒，在另一个终端观察部署的扩缩容
deployment.apps/mydeployment scaled
deployment scale = 274
Thu Aug 31 09:11:06 PM UTC 2023
休眠 30 秒，在另一个终端观察部署的扩缩容
```

清单 9-11 来自运行 `scale-deployment.sh` 脚本的终端的输出

我们能看到系统变慢的迹象，Pod 并没有被创建，而是被排队了，如下所示：

`microk8s kubectl get deployments`

```
shiva@wks01:~$ microk8s kubectl get deployments
NAME            READY     UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1       1            1           4h46m
mydeployment    103/302   302          103         4h44m
shiva@wks01:~$
```

如果系统变得足够慢，你甚至可能会看到如下错误信息：

```
"The connection to the server 127.0.0.1:16443 was refused - did you specify the right host or port?"
```

这很可能是由于底层节点在努力应对扩容活动；不过，它仍然能够启动 Pod，并且系统仍在运行。我们暂时让它继续运行。

当副本数达到约 103 个时，系统变得越来越慢，并且系统已停止在该节点上调度更多的 Pod，因为正如节点的描述所示，该节点的 `Allocatable` Pod 数量为 110，如代码清单 9-12 所示。

```
microk8s kubectl describe nodes
shiva@wks01:~$ microk8s kubectl describe node
Name:               wks01
Roles:              
Labels:             beta.kubernetes.io/arch=amd64
beta.kubernetes.io/os=linux

pods:               110
Allocatable:
cpu:                2
ephemeral-storage:  37856608Ki
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             1908452Ki
pods:               110
System Info:
Machine ID:                 47fd9acb4c9e4293b2aa104e654a1f5e

hugepages-1Gi      0 (0%)      0 (0%)
hugepages-2Mi      0 (0%)      0 (0%)
Events:              
shiva@wks01:~$
```

代码清单 9-12 描述节点的输出，显示正在运行和可分配的 Pod 数量

让我们停止正在对部署进行扩容的 `scale-deployment.sh` 脚本，看看系统是否会得到缓解——在运行扩容脚本的终端上，按下 `^C` 中断其执行，如代码清单 9-13 所示。

```
Thu Aug 31 09:19:44 PM UTC 2023
sleeping for 30 seconds, on another terminal watch deployment being scaled
deployment.apps/mydeployment scaled
deployment scale = 533
Thu Aug 31 09:19:47 PM UTC 2023
sleeping for 30 seconds, on another terminal watch deployment being scaled
^C
shiva@wks01:~$
```

代码清单 9-13 停止 `scale-deployment.sh` 脚本

我们按下 `CTRL+C` 中断了脚本。

即使在 15 分钟后，我们似乎仍然停留在 103 个副本，如代码清单 9-14 所示，并且由于我们已经达到了节点资源的限制，无法在此处继续扩容。

```
microk8s kubectl get pods -A | egrep "Running|ImagePull" | wc -l
shiva@wks01:~$ microk8s kubectl get pods -A | egrep "Running|ImagePull" | wc -l

shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get deployments
NAME            READY     UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1       1            1           4h57m
mydeployment    103/533   533          103         4h54m
shiva@wks01:~$
```

代码清单 9-14 `get pods` 命令的输出

请注意，我们期望的 Pod 数量已增加至 533，而 Kubernetes 仅能为这个部署启动 103 个 Pod，再加上系统上已有的 7 个其他 Pod，总共可分配 110 个 Pod。此后，底层计算节点的可分配资源耗尽；因此，集群将无法将 Pod 数量扩容至与我们期望的状态匹配。

**重要的是**要认识到，这是一种反模式，即在一个节点上无限制地加载 Pod；Kubernetes 具有内置控制机制，可防止因资源耗尽而导致系统不稳定；集群只会扩容到我们“期望”的状态，前提是资源允许此类操作。

这个练习旨在说明两件事：

1. **Pod 规模与 VM 规模的对比**：想象一下，46 个每个 2GB 的 VM 至少需要 46x2 = 96GB 的内存；然而，我们仅用 2GB 内存就能将 Pod 的规模扩展到这种程度——这就是容器化的好处。

2. **Pod 使用的资源与底层计算节点可用资源之间的关系**：容器资源受底层计算节点容量的限制；因此，我们必须密切关注并监控它。

那么，我们现在该怎么办？是时候对底层计算节点进行扩容了。

我们有以下两种方式之一来实现：

1. 垂直扩容
    1. 将底层计算 VM 的大小从 2GB 增加到 8GB，因为在我们的场景中，内存似乎是主要的瓶颈。

2. 水平扩容
    1. 我们可以在另一台物理/VM 服务器上添加更多节点；由于此 VM 的 CPU 似乎是瓶颈，回想一下，我们单台 VM 只有 2 个 vCPU 和 2GB 内存，并且它已经扩容到了这个程度，在同一台宿主机上添加另一个 VM 意味着我们仍然在底层竞争同一个物理 CPU；因此，需要一台单独的物理 VM。

让我们尝试水平扩容。在我们的实验室中，我们将找另一台物理机器作为集群的节点；如果你在测试机器中有充足的算力，那么为此启动一个新的 VM 也无妨，但要记住你仍然是在竞争/共享底层的 CPU。

回想一下，这就是公有云的魅力所在，我们可以随时利用公有云的容量添加一个**节点**，并立即进行扩容。

通过应用 `mydep-atscale.yaml` 文件，将部署的副本数恢复为一个，确保 `mydep-atscale.yaml` 中的副本数设置为 1，如代码清单 9-15 所示。

```
microk8s kubectl apply -f mydep-atscale.yaml
microk8s kubectl get deployments
shiva@wks01:~$ microk8s kubectl apply -f mydep-atscale.yaml
deployment.apps/mydeployment configured
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get deployments
Unable to connect to the server: net/http: TLS handshake timeout
shiva@wks01:~$ microk8s kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           5h3m
mydeployment    1/1     1            1           5h
shiva@wks01:~$
代码清单 9-15
输出显示部署已恢复到 1 个副本
```

## 总结

在本章中，我们学习了如何对部署进行扩容，底层节点的资源可用性如何影响扩容能力，以及有哪些可用的选项可以对底层计算节点进行扩容，即垂直扩容和水平扩容。

在下一章中，我们将如前所述，添加额外的计算节点，以学习如何扩展 Kubernetes 计算集群，从而扩大节点的资源可用性和冗余性，并容纳更多工作负载。

当我们把集群部署到公有云上时，这些技术将会派上用场。

脚注 1