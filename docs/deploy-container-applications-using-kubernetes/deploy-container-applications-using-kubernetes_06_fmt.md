# 10. 扩展计算节点

在本章中，我们将延续上一章的进度，向集群中添加额外的计算节点；我们将学习如何进行集群的水平扩展，以便能够向该集群添加更多的工作负载。

## 节点管理

到目前为止，我们一直在使用仅有一个节点的集群工作。如果我们要向集群添加更多节点该怎么办？

我们可以在`microk8s`自身中完成此操作。首先，我们需要准备另一台机器，无论是物理机还是虚拟机，然后通过执行以下步骤将第二台机器添加到集群中。

首先，创建两台新的 Ubuntu 22.04 LTS 虚拟机作为工作节点。就我而言，我创建了两台新的虚拟机，并将它们命名为`node02`（IP 地址为`192.168.0.191`）和`node03`（IP 地址为`192.168.0.149`）。`Node01`是运行集群的`wks01`虚拟机。

> **注意**
> 确保所有这些虚拟机都在同一个子网中，这样我们就不必担心路由、防火墙等问题。

以具有 root/sudo 权限的用户身份登录到`node02`。

在新节点`node02`和`node03`上安装与`wks01`上相同版本的`microk8s`；确保在这两个新节点上`microk8s`正在运行，如清单 10-1 所示。

```
microk8s status
shiva@node02:~$ microk8s status
microk8s is running
high-availability: no
datastore master nodes: 127.0.0.1:19001
datastore standby nodes: none
addons:
enabled:
dns                  # (core) CoreDNS

storage              # (core) Alias to hostpath-storage add-on, deprecated
shiva@node02:~$
清单 10-1
确认 microk8s 正在新节点 node02 上运行
```

确保在我们的主节点和工作节点上安装了**相同**版本的`microk8s`。

在主节点上，运行`kubectl version`命令以获取集群客户端和服务器版本，如清单 10-2 所示。

```
microk8s kubectl version --short
shiva@wks01:~$ microk8s kubectl version --short
Flag --short has been deprecated, and will be removed in the future. The --short output will become the default.
Client Version: v1.27.4
Kustomize Version: v5.0.1
Server Version: v1.27.4
shiva@wks01:~$
清单 10-2
确认 microk8s 版本 – 主节点
```

在工作节点`node02`上重复相同操作，如清单 10-3 所示，并且在`node03`上也是如此。

```
shiva@node02:~$ microk8s kubectl version --short
Flag --short has been deprecated, and will be removed in the future. The --short output will become the default.
Client Version: v1.27.4
Kustomize Version: v5.0.1
Server Version: v1.27.4
shiva@node02:~$
清单 10-3
确认 microk8s 版本 – 新节点 node02
```

现在我们可以继续将工作节点加入到集群中；首先，我们需要为`node02`添加一个主机条目，以便主机名能够解析，然后执行`microk8s add-node`命令，该命令会生成主-子节点集群关系所需的令牌；执行此命令，如清单 10-4 所示。

```
sudo bash -c "echo '192.168.0.191  node02' >> /etc/hosts"
microk8s add-node
shiva@wks01:~$ sudo bash -c "echo '192.168.0.191  node02' >> /etc/hosts"
shiva@wks01:~$
shiva@wks01:~$ microk8s add-node
From the node you wish to join to this cluster, run the following:
microk8s join 192.168.0.81:25000/421b127345456318a5aeed0685e5aaf2/81c1ddb1e5cb
Use the '--worker' flag to join a node as a worker not running the control plane, eg:
microk8s join 192.168.0.81:25000/421b127345456318a5aeed0685e5aaf2/81c1ddb1e5cb --worker
If the node you are adding is not reachable through the default interface you can use one of the following:
microk8s join 192.168.0.81:25000/421b127345456318a5aeed0685e5aaf2/81c1ddb1e5cb
microk8s join 172.17.0.1:25000/421b127345456318a5aeed0685e5aaf2/81c1ddb1e5cb
shiva@wks01:~$
清单 10-4
add-node 命令的输出 – 主节点
```

输出中显示了加入命令；复制该加入命令，然后回到`node02`终端，执行它，如清单 10-5 所示——注意我们在末尾添加了`--worker`标记，因为我们只想添加一个工作节点，而不是配置集群高可用（我们将在高级主题中处理该问题）。

```
microk8s join 192.168.0.81:25000/421b127345456318a5aeed0685e5aaf2/81c1ddb1e5cb --worker
shiva@node02:~$ microk8s join 192.168.0.81:25000/421b127345456318a5aeed0685e5aaf2/81c1ddb1e5cb --worker
Contacting cluster at 192.168.0.81
The node has joined the cluster and will appear in the nodes list in a few seconds.
This worker node gets automatically configured with the API server endpoints.
If the API servers are behind a loadbalancer please set the '--refresh-interval' to '0s' in:
/var/snap/microk8s/current/args/apiserver-proxy
and replace the API server endpoints with the one provided by the loadbalancer in:
/var/snap/microk8s/current/args/traefik/provider.yaml
shiva@node02:~$
清单 10-5
在工作节点 node02 上执行 add-node 命令的输出
```

对`node03`重复相同操作；首先，在主节点上，为`node03`添加一个主机条目，然后创建一个新的`add-node`令牌，然后在`node03`上使用该令牌加入集群。

在主节点上，获取一个新的加入令牌，如清单 10-6 所示。

```
sudo bash -c "echo '192.168.0.149  node03' >> /etc/hosts"

microk8s add-node

shiva@wks01:~$ sudo bash -c "echo '192.168.0.149  node03' >> /etc/hosts"

shiva@wks01:~$

shiva@ubuntu2004-02:~$ microk8s add-node

From the node you wish to join to this cluster, run the following:

microk8s join 192.168.0.26:25000/dbf59cf2b0d45fa59060a597b73cebb1/4c64e74803d0
```

If the node you are adding is not reachable through the default interface you can use one of the following:

```
microk8s join 192.168.0.26:25000/dbf59cf2b0d45fa59060a597b73cebb1/4c64e74803d0
```

```
microk8s join 172.17.0.1:25000/dbf59cf2b0d45fa59060a597b73cebb1/4c64e74803d0
```

```
shiva@ubuntu2004-02:~$
```

清单 10-6

从主节点获取新的 `add-node` 令牌

将`node03`添加到集群中，如清单 10-7 所示。

```
microk8s join 192.168.0.81:25000/26c594bf521eb1d3ccb1cd16f51b54d0/81c1ddb1e5cb --worker
shiva@node03:~$ microk8s join 192.168.0.81:25000/26c594bf521eb1d3ccb1cd16f51b54d0/81c1ddb1e5cb --worker
Contacting cluster at 192.168.0.81
The node has joined the cluster and will appear in the nodes list in a few seconds.
This worker node gets automatically configured with the API server endpoints.
If the API servers are behind a loadbalancer please set the '--refresh-interval' to '0s' in:
/var/snap/microk8s/current/args/apiserver-proxy
and replace the API server endpoints with the one provided by the loadbalancer in:
/var/snap/microk8s/current/args/traefik/provider.yaml
shiva@node03:~$
```

清单 10-7

将新工作节点 `node03` 添加到集群

现在返回到主节点，我们可以通过查询集群上的节点来检查状态，如清单 10-8 所示。

```
microk8s kubectl get nodes

shiva@wks01:~$ microk8s kubectl get nodes

NAME     STATUS   ROLES    AGE     VERSION

node02   Ready       9m56s   v1.27.4

wks01    Ready       3h22m   v1.27.4

node03   Ready       51s     v1.27.4

shiva@wks01:~$
```

清单 10-8

主节点上确认新节点的输出

正如预期的那样，我们添加到集群的新节点被列为集群中的有效节点，并且已准备好接受传入的工作负载。如果我们尝试在工作节点上运行任何`kubectl`命令，我们会收到一条友好的提示，如清单 10-9 所示。

```
microk8s kubectl get nodes
shiva@node02:~$ microk8s kubectl get nodes
This MicroK8s deployment is acting as a node in a cluster. Please use the microk8s kubectl on the master.
shiva@node02:~$
shiva@node03:~$ microk8s kubectl get nodes
This MicroK8s deployment is acting as a node in a cluster. Please use the microk8s kubectl on the master.
shiva@node03:~$
```

清单 10-9

从工作节点 `node02` 和 `node03` 执行 `get nodes` 的输出

让我们重复上一章中的封锁操作，只是这次我们有更多节点可以转移工作负载。

让我们先封锁主节点，如清单 10-10 所示。

```
microk8s kubectl cordon wks01

microk8s kubectl get nodes

shiva@wks01:~$ microk8s kubectl cordon wks01

node/wks01 cordoned

shiva@wks01:~$

shiva@wks01:~$ microk8s kubectl get nodes

NAME     STATUS                     ROLES    AGE     VERSION

node03   Ready                         3m15s   v1.27.4

node02   Ready                         12m     v1.27.4

wks01    Ready,SchedulingDisabled      3h24m   v1.27.4

shiva@wks01:~$
```

清单 10-10

将父节点标记为不可调度并确认状态

现在让我们看看工作负载运行在哪里，如清单 10-11 所示。

```
microk8s kubectl get pods -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP

shiva@wks01:~$ microk8s kubectl get pods -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP

NAME                             NAMESPACE   NODENAME   HOSTIP

mynginx02                        default     wks01      192.168.0.81

mydeployment-55bb4df494-q52w2    default     wks01      192.168.0.81

primeornot                       default     wks01      192.168.0.81

dep-webserver-7d7459d5d7-6m26d   default     wks01      192.168.0.81

primeornot01                     default     wks01      192.168.0.81

this-pod-will-not-start          default     wks01      192.168.0.81

shiva@wks01:~$
```

清单 10-11

显示在就绪节点中运行的工作负载的输出

你也可以运行 `microk8s kubectl get pods -o wide` 命令来获得类似的输出，其中包含 Pod 运行所在的节点，如图 10-1 所示。

![](img/529282_1_En_10_Fig1_HTML.png)

该截图显示了在父节点上运行的工作负载的输出。列标题依次为名称、就绪、状态、重启次数、年龄、IP、节点、提名节点和就绪门控。包含 6 行数据。

图 10-1

显示工作负载仍在父节点上运行的输出

你可以看到 `nodeName` 为 `wks01` 的节点运行着所有 Pod，因为这是我们开始此练习时唯一可用的节点。现在，我们将排空此节点，以触发工作负载的重新分配，如清单 10-12 所示。

```
microk8s kubectl drain wks01

shiva@wks01:~$ microk8s kubectl drain wks01

node/wks01 already cordoned
```


error: unable to drain node "wks01" due to error:[cannot delete Pods declare no controller (use --force to override): default/mynginx02, default/primeornot, default/primeornot01, default/this-pod-will-not-start, cannot delete DaemonSet-managed Pods (use --ignore-daemonsets to ignore): kube-system/calico-node-5q6x6], continuing command...

There are pending nodes to be drained:

wks01

cannot delete Pods declare no controller (use --force to override): default/mynginx02, default/primeornot, default/primeornot01, default/this-pod-will-not-start

cannot delete DaemonSet-managed Pods (use --ignore-daemonsets to ignore): kube-system/calico-node-5q6x6

shiva@wks01:~$

清单 10-12

排空父节点

排空操作遇到了错误。发生了什么？

```
microk8s

cannot delete Pods declare no controller (use --force to override): default/mynginx02, default/primeornot, default/primeornot01, default/this-pod-will-not-start
```

这是因为这些 Pod 是使用 `run` 命令启动的，也就是说，它们并非正式的部署；`run` 更像是一个启动 Pod 用于测试等的快捷方式（生成器）；由于它们不是以声明式（使用部署文件）创建的，kubernetes 报告了此问题并导致命令失败。

它还报告了

```
microk8s

cannot delete DaemonSet-managed Pods (use --ignore-daemonsets to ignore): kube-system/calico-node-5q6x6
```

目前可以安全地忽略此问题；我们将使用 `--force-daemonsets` 来忽略此错误。

但请注意，`drain` 命令已经将两个 Pod 转移到了其他节点，并且它出色地实现了负载均衡——从前面的输出可以看出，它将每个 Pod 放置在了不同的节点上，也就是说，它将一些 Pod 放到了 `node02` 上，另一些放到了 `node03` 上，充分利用了所有可用节点。

让我们尝试再次使用 `--force` 和 `--ignore-daemonsets` 选项从父节点排空 Pod，如清单 10-13 所示。

```
microk8s

shiva@wks01:~$ microk8s kubectl drain wks01 --force --ignore-daemonsets

node/wks01 already cordoned

Warning: deleting Pods that declare no controller: default/mynginx02, default/primeornot, default/primeornot01, default/this-pod-will-not-start; ignoring DaemonSet-managed Pods: kube-system/calico-node-5q6x6

evicting pod default/dep-webserver-7d7459d5d7-6m26d

evicting pod default/mynginx02

evicting pod default/mydeployment-55bb4df494-q52w2

evicting pod default/primeornot

evicting pod kube-system/calico-kube-controllers-6c99c8747f-2bblj

evicting pod default/primeornot01

evicting pod kube-system/coredns-7745f9f87f-5wfv8

evicting pod default/this-pod-will-not-start

pod/calico-kube-controllers-6c99c8747f-2bblj evicted

pod/this-pod-will-not-start evicted

pod/mydeployment-55bb4df494-q52w2 evicted

pod/mynginx02 evicted

pod/dep-webserver-7d7459d5d7-6m26d evicted

pod/coredns-7745f9f87f-5wfv8 evicted

pod/primeornot evicted

pod/primeornot01 evicted

node/wks01 drained

shiva@wks01:~$

清单 10-13

使用附加选项排空节点
```

这一次，你可以看到 kubernetes 确实按照我们的要求驱逐了 Pod，并沿途提供了状态。那么 Pod 的当前状态如何，即哪个 Pod 运行在哪个节点上？让我们使用 `-A` 选项和仅选定的字段来获取节点信息，如清单 10-14 所示。

```
microk8s

microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP

shiva@wks01:~$ microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP

NAME                                       NAMESPACE     NODENAME   HOSTIP

calico-node-5q6x6                          kube-system   wks01      192.168.0.81

calico-node-xwwbc                          kube-system   node02     192.168.0.191

calico-node-tkzbg                          kube-system   node03     192.168.0.149

calico-kube-controllers-6c99c8747f-7xb6p   kube-system   node02     192.168.0.191

coredns-7745f9f87f-5bjbk                   kube-system   node03     192.168.0.149

dep-webserver-7d7459d5d7-5z8qb             default       node02     192.168.0.191

mydeployment-55bb4df494-7c8zz              default       node03     192.168.0.149

shiva@wks01:~$

清单 10-14

Pod 和节点状态
```

注意 `NODENAME` 这一列——很好！除了名为 `calico-node-5q6x6` 的那个 Pod 之外，所有其他 Pod 都均匀地分布在其他节点上。

现在让我们将父节点重新上线，如清单 10-15 所示。

```sh
microk8s kubectl uncordon wks01

microk8s kubectl get nodes

microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP

shiva@wks01:~$ microk8s kubectl uncordon wks01

node/wks01 uncordoned

shiva@wks01:~$
```



shiva@wks01:~$ `microk8s kubectl get nodes`

```
NAME     STATUS   ROLES    AGE     VERSION
node03   Ready       11m     v1.27.4
node02   Ready       20m     v1.27.4
wks01    Ready       3h33m   v1.27.4
```

shiva@wks01:~$

shiva@wks01:~$ `microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP`

```
NAME                                       NAMESPACE     NODENAME   HOSTIP
calico-node-5q6x6                          kube-system   wks01      192.168.0.81
calico-node-xwwbc                          kube-system   node02     192.168.0.191
calico-node-tkzbg                          kube-system   node03     192.168.0.149
calico-kube-controllers-6c99c8747f-7xb6p   kube-system   node02     192.168.0.191
coredns-7745f9f87f-5bjbk                   kube-system   node03     192.168.0.149
mydeployment-55bb4df494-7c8zz              default       node03     192.168.0.149
dep-webserver-7d7459d5d7-5z8qb             default       node02     192.168.0.191
```

shiva@wks01:~$

### 清单 10-15

将父节点重新上线并获取状态

注意清单 10-15 输出中的 `NODENAME` 列；尽管父节点 `wks01` 已重新上线，但 kubernetes 并未将任何 Pod 放回父节点，因为它没有理由再次进行负载均衡；没有任何故障、告警或系统压力，因此它保持了各节点上的工作负载不变。

现在让我们如清单 10-16 所示腾空 `node03`。回想一下，我们现在有另外两个节点 `wks01` 和 `node02` 准备好接收工作负载；因此，这次我们期望这些节点接管工作负载，并且集群仍将保持稳定运行……

```sh
microk8s kubectl drain node03 --ignore-daemonsets
microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP
```

```
shiva@wks01:~$ microk8s kubectl drain node03 --ignore-daemonsets
node/node03 cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/calico-node-tkzbg
evicting pod default/mydeployment-55bb4df494-7c8zz
evicting pod kube-system/coredns-7745f9f87f-5bjbk
pod/mydeployment-55bb4df494-7c8zz evicted
pod/coredns-7745f9f87f-5bjbk evicted
node/node03 drained
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP
NAME                                       NAMESPACE     NODENAME   HOSTIP
calico-node-5q6x6                          kube-system   wks01      192.168.0.81
calico-node-xwwbc                          kube-system   node02     192.168.0.191
calico-node-tkzbg                          kube-system   node03     192.168.0.149
calico-kube-controllers-6c99c8747f-7xb6p   kube-system   node02     192.168.0.191
dep-webserver-7d7459d5d7-5z8qb             default       node02     192.168.0.191
mydeployment-55bb4df494-tp4vw              default       wks01      192.168.0.81
coredns-7745f9f87f-cjlpv                   kube-system   wks01      192.168.0.81
shiva@wks01:~$
```

### 清单 10-16

腾空 `node03`

请注意，除了那个 `calico-node-tkzbg` 之外，所有 Pod 都已迁移到其他节点。

这是因为 `calico-node` 的部署需要三个 Pod；由于有三个节点，kubernetes 在每个节点上放置了一个 Pod，从而实现了如清单 10-17 所示的期望状态。

```sh
microk8s kubectl get daemonsets --namespace kube-system
```

```
shiva@wks01:~$ microk8s kubectl get daemonsets --namespace kube-system
NAME          DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
calico-node   3         3         3       3            3           kubernetes.io/os=linux   3h35m
shiva@wks01:~$
```

### 清单 10-17

获取 `calico-node` 守护进程集信息

即使我们下线 `node03`，守护进程集也会存活，因为 kubernetes 会在健康节点上重新启动另一个 Pod；为了说明这一点，我们先通过获取当前状态（如清单 10-18 所示）来关闭 `node03` VM。

```sh
microk8s kubectl get nodes
```

```
shiva@wks01:~$ microk8s kubectl get nodes
NAME     STATUS                     ROLES    AGE     VERSION
node02   Ready                         23m     v1.27.4
wks01    Ready                         3h36m   v1.27.4
node03   Ready,SchedulingDisabled      14m     v1.27.4
shiva@wks01:~$
```

### 清单 10-18

集群中节点的当前状态

让我们如清单 10-19 所示关闭 `node03`，并观察其对集群的影响。

```sh
sudo shutdown now -h
```

```
shiva@node03:~$ sudo shutdown now -h
Connection to 192.168.0.149 closed by remote host.
Connection to 192.168.0.149 closed.
shiva@ShivasMBP16-01 ~ %
```

### 清单 10-19

关闭工作节点 `node03`


集群是否识别出 `node03` 现在不可用于运行工作负载？Pod 是如何分布在剩余节点上的？让我们从 `wks01` 节点获取 Pod 状态，如清单 10-20 所示。

```sh
microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP
shiva@wks01:~$ microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP
NAME                                       NAMESPACE     NODENAME   HOSTIP
calico-node-5q6x6                          kube-system   wks01      192.168.0.81
calico-node-xwwbc                          kube-system   node02     192.168.0.191
calico-kube-controllers-6c99c8747f-7xb6p   kube-system   node02     192.168.0.191
mydeployment-55bb4df494-tp4vw              default       wks01      192.168.0.81
coredns-7745f9f87f-cjlpv                   kube-system   wks01      192.168.0.81
dep-webserver-7d7459d5d7-5z8qb             default       node02     192.168.0.191
calico-node-tkzbg                          kube-system   node03     192.168.0.149
shiva@wks01:~$
### 这里等待几分钟
shiva@wks01:~$ microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP
NAME                                       NAMESPACE     NODENAME   HOSTIP
calico-node-5q6x6                          kube-system   wks01      192.168.0.81
calico-node-xwwbc                          kube-system   node02     192.168.0.191
calico-kube-controllers-6c99c8747f-7xb6p   kube-system   node02     192.168.0.191
mydeployment-55bb4df494-tp4vw              default       wks01      192.168.0.81
coredns-7745f9f87f-cjlpv                   kube-system   wks01      192.168.0.81
dep-webserver-7d7459d5d7-5z8qb             default       node02     192.168.0.191
calico-node-tkzbg                          kube-system   node03     192.168.0.149
shiva@wks01:~$
```

清单 10-20 显示跨节点 Pod 分布的输出

从 Pod 的角度来看，没有实际的工作负载需要迁移，因为除了 `calico-node` 之外，所有其他用户工作负载已经迁移到其他健康节点。Calico 服务不会受到影响，因为它在健康节点上还有另外两个节点在工作。`microk8s` 识别出工作节点 `node03` 不再可达，因此将其标记为 `NotReady, SchedulingDisabled`，如下所示：

### 注意节点 node03 进入 NotReady 状态

```sh
shiva@wks01:~$ microk8s kubectl get nodes
NAME     STATUS                        ROLES    AGE     VERSION
wks01    Ready                            3h37m   v1.27.4
node03   NotReady,SchedulingDisabled      16m     v1.27.4
node02   Ready                            25m     v1.27.4
shiva@wks01:~$
```

现在让我们重新启动 `node03`。这会对集群产生什么影响？`calico-node` 或其他 Pod 会回到这个节点吗？原来在 `node03` 上运行的 `calico` Pod 又会如何？通过检查节点和 Pod 的状态，我们发现 `node03` 上的 `calico` Pod 在集群识别到 `node03` 重新上线后自动重启，如清单 10-21 所示。

```sh
microk8s kubectl get nodes
kubectl get pods --namespace kube-system
shiva@wks01:~$ microk8s kubectl get nodes
NAME     STATUS                     ROLES    AGE   VERSION
wks01    Ready                         45h   v1.27.4
node02   Ready                         42h   v1.27.4
node03   Ready,SchedulingDisabled      42h   v1.27.4
shiva@wks01:~$
shiva@wks01:~$ kubectl get pods --namespace kube-system
NAME                                       READY   STATUS    RESTARTS      AGE
calico-node-5q6x6                          1/1     Running   0             42h
calico-node-xwwbc                          1/1     Running   0             42h
calico-kube-controllers-6c99c8747f-7xb6p   1/1     Running   0             41h
coredns-7745f9f87f-cjlpv                   1/1     Running   0             41h
calico-node-tkzbg                          1/1     Running   1 (82s ago)   42h
shiva@wks01:~$
```

*清单 10-21* — 重新启动 `node03` 后的节点状态

稍等片刻，无需我们进行任何操作（因为 `node03` 已启动，并且 `microk8s` 自动在该节点上启动了服务），集群便会识别到该情况，并将节点重新添加为 `Ready` 状态。由于我们之前对节点执行了封锁（cordon）操作，调度功能已被禁用；下面我们将按照清单 10-22 所示来解除封锁（uncordon）。

```sh
microk8s kubectl uncordon node03
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl uncordon node03
node/node03 uncordoned
shiva@wks01:~$ microk8s kubectl get nodes
NAME     STATUS   ROLES    AGE   VERSION
node02   Ready       42h   v1.27.4
wks01    Ready       45h   v1.27.4
node03   Ready       42h   v1.27.4
shiva@wks01:~$
```

*清单 10-22* — 使 `node03` 可用于运行工作负载

`node03` 已完全准备好重新托管工作负载。

正如我们之前提到的，Kubernetes 不会自动平衡任何节点上的负载，因为集群没有这样做的必要——系统并未承受压力。通过获取 Pod 状态，我们可以再次确认这一点，如清单 10-23 所示。

```sh
microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP
microk8s kubectl get daemonsets
shiva@wks01:~$ microk8s kubectl get pods -A -o custom-columns=NAME:metadata.name,NAMESPACE:metadata.namespace,NODENAME:spec.nodeName,HOSTIP:status.hostIP
NAME                                       NAMESPACE     NODENAME   HOSTIP
calico-node-5q6x6                          kube-system   wks01      192.168.0.81
calico-node-xwwbc                          kube-system   node02     192.168.0.191
calico-kube-controllers-6c99c8747f-7xb6p   kube-system   node02     192.168.0.191
mydeployment-55bb4df494-tp4vw              default       wks01      192.168.0.81
coredns-7745f9f87f-cjlpv                   kube-system   wks01      192.168.0.81
calico-node-tkzbg                          kube-system   node03     192.168.0.149
dep-webserver-7d7459d5d7-5z8qb             default       node02     192.168.0.191
shiva@wks01:~$
```

*清单 10-23* — 获取 Pod 列表及其所在节点的名称

## 本章小结

在本章中，我们学习了节点管理，包括如何添加和调度节点、这对 Pod 的影响、Pod 如何分布到各个节点、节点宕机时会发生什么，以及 Kubernetes 如何自动检测此类状况并将 Pod 迁移到其他健康节点，以维持集群运行并确保部署保持预期状态。

在下一章中，我们将开始学习一个新概念：基于角色的访问控制（RBAC）。到目前为止，我们一直以管理员用户身份连接到集群。RBAC 是一个重要概念，它允许我们根据工作角色授予最低权限的集群访问权限；为此，我们需要了解 Kubernetes 的 RBAC 功能，这正是我们下一章的主题。