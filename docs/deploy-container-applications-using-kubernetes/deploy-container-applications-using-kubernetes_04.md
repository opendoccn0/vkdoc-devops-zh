# 在 Kubernetes 中部署我们的第一个应用

在本章中，我们将通过部署一个标准的 `nginx` 应用以及我们构建的 `mynginx` 镜像来进一步探索我们的 Kubernetes 集群；这将向我们介绍 Kubernetes 的各种功能，并让我们熟悉它们。


## 运行 Pod——公共 nginx

在 Kubernetes 集群中启动容器的操作很简单；我们只需告诉 Kubernetes 要启动哪个镜像、部署的名称是什么，以及任何用于暴露服务的附加参数等。这与我们在 Docker 世界中的做法非常相似。

要在我们的 Kubernetes 集群上运行标准 nginx 镜像并检查启动状态，我们需要执行两条命令：`kubectl run` 和 `kubectl get pods`，如代码清单 6-1 所示。

```
kubectl run myrun01 --image=nginx
kubectl get pods
shiva@wks01:~$ kubectl run myrun01 --image=nginx
pod/myrun01 created
shiva@wks01:~$ kubectl get pods
NAME      READY   STATUS    RESTARTS   AGE
myrun01   1/1     Running   0          11s
shiva@wks01:~$
代码清单 6-1
运行我们的第一个 Pod
```

你已经在 Kubernetes 集群中成功启动了一个 Pod。就是这么简单。

在 Kubernetes 中，大部分 CLI 操作都通过 `kubectl` 命令驱动；熟悉它非常有益。`kubectl run` 是第一个命令，其格式如下：

```
kubectl run <pod 名称> --image=<镜像名称>
```

`run` 是用于指示 `kubectl` 运行某个对象的命令。

`<pod 名称>` `myrun01` 是我们为首次运行赋予的名称；这是一个由用户提供的任意名称。

`--image=nginx` 是要在 Pod 上使用的容器镜像名称；我们选择了 nginx。还有大量其他容器镜像等待你去发掘——更多内容将在后续章节介绍。

```
kubectl get pods
```

这条命令自解释性强：我们指示 `kubectl` 在命令执行时获取所有正在运行的 Pod 的列表。

代码清单 6-1 中的输出解释如下：

- `READY` 表示正在运行的 Pod 数量；`1/1` 是默认值，因为我们没有要求启动多个 Pod。
- `STATUS` 表明我们的 Pod 正在运行。
- `RESTARTS` 表示 k8s 无论出于何种原因重启 Pod 的次数；由于期望状态是 1，如果 k8s 发现 Pod 发生故障，它会自动重启容器以达到期望状态，同时记录重启次数。
- `AGE` 表示 Pod 运行以来的存活时间。

我们还可以做更多操作来检查这个正在运行的 Pod，稍后将介绍；我们的目标是运行一个 Pod 以确保集群正常运行，而当前状态确认为正常。现在我们可以进入本章的下一阶段：运行我们自定义构建的容器镜像。

整个过程大致如下：

- 设置本地（容器）仓库；K8S 将从这里拉取容器来运行（`https://microk8s.io/docs/registry-images`）。
- 创建部署。
- 创建服务。
- 访问你的服务（此处为 Web 服务器/站点）。

让我们直接开始。

首先，将我们的 `mynginx` 镜像重新标记为 `local/mynginx`。我们可以将 `REPOSITORY` 命名为 `local/mynginx`，因为该镜像位于我们 VM 本地，并且它为我们提供 nginx 应用服务。你也可以将其命名为其他名称，例如 `local/<你的公司名>_nginx`。命名惯例为 `<仓库名称>/<描述性镜像名称>`。

`TAG` 的惯例通常是镜像的版本号。在我们的案例中，可以将其命名为 `1.0`，因为这是我们对该镜像的首次构建；让我们先使用 `docker images` 命令确认镜像存在，如代码清单 6-2 所示。

```
docker images *mynginx*
shiva@wks01:~$ docker images *mynginx*
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
mynginx      01        390c89ba092d   3 hours ago   86.1MB
shiva@wks01:~$
代码清单 6-2
列出我们的 Docker 镜像
```

将 `mynginx` 镜像重新标记为 `local/mynginx:01`，如代码清单 6-3 所示。

```
docker tag mynginx:01 local/mynginx:01
shiva@wks01:~$ docker tag mynginx:01 local/mynginx:01
shiva@wks01:~$
代码清单 6-3
标记我们的 Docker 镜像
```

我们来移除旧的标签以保持整洁，如代码清单 6-4 所示。

```
docker image rm mynginx:01
shiva@wks01:~$ docker image rm mynginx:01
Untagged: mynginx:01
shiva@wks01:~$
代码清单 6-4
移除旧标签
```

通过列出 Docker 镜像来最终确认重新标记已生效，如代码清单 6-5 所示。

```
docker images
shiva@wks01:~$ docker images
REPOSITORY      TAG       IMAGE ID       CREATED         SIZE
local/mynginx   01        390c89ba092d   3 hours ago     86.1MB
              aed4ca1695a0   3 hours ago     86.1MB
ubuntu/nginx    latest    c1c59dacd1ed   4 weeks ago     140MB
ubuntu          22.04     08d22c0ceb15   4 weeks ago     77.8MB
ubuntu          latest    08d22c0ceb15   4 weeks ago     77.8MB
ubuntu          20.04     1c5c8d0b973a   4 weeks ago     72.8MB
hello-world     latest    feb5d9fea6a5   18 months ago   13.3kB
shiva@wks01:~$
代码清单 6-5
确认镜像标签正确

你可以看到标签已按预期正确应用。

### 将容器镜像导入 microk8s

尽管 Docker 守护进程知道这个仓库，但我们的 microk8s 并不知道，因此我们需要将此容器镜像导入到 microk8s 生态系统中，以便 microk8s 能够识别该仓库/镜像。

首先，我们需要将容器镜像从 Docker 导出为一个 tar 文件，可以使用代码清单 6-6 中的命令完成此操作。

```
docker image save local/mynginx:01 > mynginx_1.0.tar
shiva@wks01:~$ docker image save local/mynginx:01 > mynginx_1.0.tar
shiva@wks01:~$
代码清单 6-6
将 Docker 镜像导出为 tar（磁带归档）文件

让我们确认 tar 文件已成功创建，如代码清单 6-7 所示。

```
shiva@wks01:~$ ls -l *.tar
-rw-rw-r-- 1 shiva shiva 88867840 Apr  7 22:56 mynginx_1.0.tar
shiva@wks01:~$
代码清单 6-7
确认 tar 文件存在

接下来，我们使用一条简单的命令将这个 tar 文件格式的镜像导入到 microk8s 环境中，如代码清单 6-8 所示。

```
microk8s ctr image import mynginx_1.0.tar
shiva@wks01:~$ microk8s ctr image import mynginx_1.0.tar
unpacking docker.io/local/mynginx:01 (sha256:2b2842c637eeafca0669660b5ba1d74fdc7ee5b301094383fa52176a0b00d11b)...done
shiva@wks01:~$
代码清单 6-8
将镜像导入 microk8s

目前，我们使用的是 microk8s 的内置仓库系统。在实际生产环境中，你会使用外部或专用的制品仓库，例如 JFrog Artifactory 或 Sonatype Nexus、AWS ECR、Google Cloud 的 GCR 等——更多内容将在后续介绍。

现在导入已完成，我们可以列出可用的镜像来确认镜像已成功导入并可供使用，如代码清单 6-9 所示。

```
microk8s ctr images list -q | grep [m]ynginx
shiva@wks01:~$ microk8s ctr images list -q | grep [m]ynginx
docker.io/local/mynginx:01
shiva@wks01:~$
代码清单 6-9
确认镜像成功导入

如预期，我们的 `local/mynginx:01` 已列示为可用；现在可以使用该镜像来运行 Pod 了。



### 运行 Pod – 我们的 nginx 镜像

现在，让我们在 `microk8s` Kubernetes 集群中使用我们自己的镜像启动一个容器，而不是使用本章前面启动的标准 nginx 镜像。因此，我们首先应删除之前创建的 Pod，然后使用我们自己的 nginx 容器镜像重新启动，如清单 6-10 所示。我们为 `kubectl run` 命令添加的唯一选项是 `--port 80`；这样做的目的是将 Pod 的 80 端口暴露给 Kubernetes 集群，进而再暴露给最终用户——本章后面会详细介绍。

```
kubectl delete pod myrun01
kubectl run myrun01 --port 80 --image local/mynginx:01
shiva@wks01:~$ kubectl delete pod myrun01
pod "myrun01" deleted
shiva@wks01:~$
shiva@wks01:~$ kubectl run myrun01 --port 80 --image local/mynginx:01
pod/myrun01 created
shiva@wks01:~$
清单 6-10
使用 local/mynginx:01 镜像启动 Pod
```

使用 `kubectl get pods` 命令验证 Pod 是否正常运行并处于健康状态，如清单 6-11 所示。

```
kubectl get pods
shiva@wks01:~$ kubectl get pods
NAME      READY   STATUS    RESTARTS   AGE
myrun01   1/1     Running   0          4m58s
shiva@wks01:~$
清单 6-11
验证 Pod 正在运行
```

### 暴露服务并测试我们的 Pod 服务（Web 服务器）

尽管我们已经将 Pod 的 80 端口暴露给了 Kubernetes 集群，但由于 Kubernetes Pod 运行在它们自己的内部网络上，我们需要将端口从本地工作站转发到 Kubernetes 集群，这样我们才能访问 Pod 的服务，即在 80 端口上运行的 nginx。最简单的方法是使用 Kubernetes 的 `port-forward` 命令，如清单 6-12 所示，该命令指示将本地工作站的 4567 端口（可任意选择，只要该端口在本地工作站上处于开放状态）转发到 Kubernetes 集群上的 80 端口。

```
kubectl port-forward pods/myrun01 4567:80
shiva@wks01:~$ kubectl port-forward pods/myrun01 4567:80
Forwarding from 127.0.0.1:4567 -> 80
Forwarding from [::1]:4567 -> 80
Handling connection for 4567
清单 6-12
暴露服务
```

`port-forward` 告诉 Kubernetes 设置端口转发。

`pods/myrun01` 指定流量将从外部转发到哪个 Pod 的端口。

`4567` 是本地主机端口，我们将通过 `curl` 等工具来定位该端口。

`80` 是 Pod 暴露的端口，即 nginx 的默认端口。

`port-forward` 是一个交互式命令；让它保持运行，并在同一工作站上打开另一个终端，使用熟悉的 `curl` 命令来访问该端口，如清单 6-13 所示。

```
curl localhost:4567
shiva@wks01:~$ curl localhost:4567

My own container image

Hello world!
This is my index file embedded in my first container image!!

shiva@wks01:~$
清单 6-13
访问并测试 Web 服务
```

我们可以看到我们的网站！这确认了我们的 Kubernetes 基础设施运行良好，能够启动 Pod，能够进行端口转发，并已准备好进行更多操作。关闭 `port-forward` 命令并删除该 Pod，为下一个练习做准备，如清单 6-14 所示。

```
kubectl get pods
kubectl delete pod myrun01
kubectl get pods
shiva@wks01:~$ kubectl get pods
NAME      READY   STATUS    RESTARTS   AGE
myrun01   1/1     Running   0          18m
shiva@wks01:~$ kubectl delete pod myrun01
pod "myrun01" deleted
shiva@wks01:~$ kubectl get pods
No resources found in default namespace.
shiva@wks01:~$
清单 6-14
删除 Pod 并确认
```

另一种创建和部署 Pod 的方法是使用 `create deployment` 命令，并验证部署状态，如清单 6-15 所示；使用 deployment 与直接使用 `run` 命令创建 Pod 相比的优点将在下一节描述。

```
kubectl create deployment dep-webserver --image local/mynginx:01
kubectl get deployment
shiva@wks01:~$ kubectl create deployment dep-webserver --image local/mynginx:01
deployment.apps/dep-webserver created
shiva@wks01:~$ kubectl get deployment
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           10s
shiva@wks01:~$
kubectl create deployment  --image 
清单 6-15
使用 Deployment 创建 Pod
```

在我们的例子中，我们选择的部署名称为 `dep-webserver`；这是用户任意提供的。我们选择前缀 `dep-` 来表示这是一个部署，并添加后缀 `webserver` 来表示这是一个 Web 服务器应用程序，因此是 `dep-webserver`。`image` 只是我们容器镜像的位置；回想一下，我们仍在使用的是 `local/mynginx:01`。

因此，我们所做的一切就是通过 `kubectl` 指示 K8S 使用镜像 `local/mynginx/01` 创建一个名为 `dep-webserver` 的新部署。



## 使用部署规范的好处

通过 `deployment` 规范部署应用的好处在于，`Kubernetes` 会确保部署始终健康；假设运行我们容器的节点变得不健康，`Kubernetes` 会自动将我们的 Pod/应用恢复到另一个健康节点上。直接启动 Pod 则不具备这些优势；如果节点宕机，我们的 Pod 也会随之消亡。由于 `Kubernetes` 并不知晓需要维护该容器，它不会尝试在其他地方重新启动该 Pod。

其语法是 `microk8s kubectl create deployment <你的部署名称> --image <待部署镜像的位置>`。

上述输出显示我们的部署成功，状态为 `READY`。关于副本等内容，稍后会详细介绍。

现在我们已经部署了容器，需要一种方法来访问服务。回顾一下，Pod 运行在它们自己的 IP 空间内；我们必须将外部（主机）端口映射到容器端口。为此，在 `K8S` 中，我们需要定义一个服务，类似于我们在纯 Docker 中使用 `-P` 选项的做法，如代码清单 6-16 所示。

```
kubectl expose deployment dep-webserver --type=LoadBalancer --port=80
shiva@wks01:~$ kubectl expose deployment dep-webserver --type=LoadBalancer --port=80
service/dep-webserver exposed
shiva@wks01:~$
代码清单 6-16
使用 LoadBalancer 暴露服务
```

就是这么简单。让我们看一下命令结构：

`kubectl expose deployment` 是暴露命令。

我们需要对外暴露的部署是 `dep-webserver`；这来源于我们上一步启动部署时使用的部署名称。

`--type=<服务类型>`：有几种不同的服务类型，例如 `ClusterIP`、`NodePort` 和 `LoadBalancer`；在我们的案例中，我们选择 `LoadBalancer`——关于服务类型的更多内容将在后续章节介绍。

现在 `Kubernetes` 已经创建了一个 `LoadBalancer` 服务并映射了端口，让我们使用它创建的服务的详细信息，找出 `K8S` 用来提供此服务的外部端口，如代码清单 6-17 所示。

```
kubectl get service dep-webserver
shiva@wks01:~$ kubectl get service dep-webserver
NAME            TYPE           CLUSTER-IP       EXTERNAL-IP      PORT(S)        AGE
dep-webserver   LoadBalancer   10.152.183.170           80:32491/TCP   35s
shiva@wks01:~$
代码清单 6-17
查找外部服务端口
```

外部端口是 `32491`，如 `PORTS` 列所示。让我们尝试使用熟悉的 `CURL` 命令访问我们的服务，如代码清单 6-18 所示。

```
curl localhost:32491
shiva@wks01:~$ curl localhost:32491

My own container image

Hello world!
This is my index file embedded in my first container image!!

shiva@wks01:~$
代码清单 6-18
访问并测试 Web 服务
```

瞧！我们的应用已部署在 `K8S` 中，并且可以从外部世界访问，至少从我们的主机可以访问；我们将在后续章节中学习如何通过 Ingress 控制器、`AWS Elastic Load Balancer (ELB)` 等导出这些服务。

现在，干得不错！！

## 总结

按照计划，我们将自定义容器镜像导入到 `Kubernetes` 环境中，启动了几个容器，并成功进行了测试。在下一章中，我们将学习部署文件，这是一种声明式的方式来定义部署应该是什么样子，以及如何使用它们来部署应用。

## 动手练习

如果你有 `apache2/httpd` 镜像，请将该镜像导入到 `Kubernetes` 环境中，暴露端口，并从工作站访问它。这样，我们就能知道集群运行良好，并准备好进行更多操作。

脚注 1

# 7. 部署文件与自动化

在上一章中，我们了解了如何使用命令行将我们的网站作为容器进行部署。

在本章中，我们将探讨如何编写部署文件来外部化各种配置选项并帮助实现自动化。使用部署和服务文件是配置你的服务、部署以及其他 `K8S` 组件的首选方式，因为它允许自动伸缩，让团队能够根据应用的事务需求快速扩容或缩容。


好的，这是根据您的指示和要求翻译的中文版本：


## 部署文件 – kind: Deployment

部署文件负责保持一组 Pod 运行。使用您喜欢的编辑器，在名为 `mydep01.yaml` 的文件中输入清单 7-1 中所示的内容，然后保存并备用。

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
Listing 7-1
Kubernetes deployment file
```

以下是部署文件中每一行的简要说明：

- **`apiVersion: apps/v1`**：这表示规范文件的版本。该值由 K8S 规范本身定义。目前，请坚持使用 `apps/v1`。

- **`kind`**：这表示此清单文件包含什么类型的资源。对于这一步，`Deployment` 是“类别”，还有其他类别，例如 `service`。

- **`metadata`**：顾名思义，它包含有关此部署的元数据。

- **`name`**：部署的名称；可以是任意的；这是为了让用户识别给定的部署。

- **`spec`**：此部分开始描述我们通过此部署期望达到的最终状态。

- **`selector`**：这告诉 K8S 哪些其他服务可以匹配此部署。

- **`matchLabels`**：顾名思义，它是将要被匹配的字符串。

- **`app`**：它命名了我们通过此部署正在部署的应用程序，在我们这里是 `label-nginx`。

- **`template`**：这是一个必需的部分。

- **`labels`**：这实际上是对部署进行标注；请注意，`matchLabels` 只是一个用于匹配的字符串，而 `labels` 才是部署的实际标签。要求标签必须与 `matchLabels` 字符串匹配；否则，会发生错误。更多信息请访问：[`https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/`](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)。

- **`app`**：应用程序的名称；它应该与 `matchLabels` 字段匹配。

- **`spec`**：必需部分。

- **`containers`**：必需字段，用于描述我们要作为此部署的一部分运行什么内容。

- **`ports`**：这告诉应用程序在容器内提供的服务端口，在我们的例子中是 80。

- **`name`**：容器的名称；可以是任意的，但建议使用描述性的名称。

- **`image`**：必需字段；它描述了容器的位置，在我们的例子中是 `local/mynginx:1.0`。这也可以指向一个远程仓库——稍后会详细介绍。

关于清单工件需要注意的几点：

- 基于 YAML
- 区分大小写
- 空格/制表符敏感

您可能想使用 YAML 的语法检查器和/或使用 [`https://monokle.kubeshop.io/`](https://monokle.kubeshop.io/) 来管理 K8S 集群的清单文件。

假设文件名为 `deployment.yaml`——我们现在已准备好应用此部署。

在应用新的部署之前，让我们先列出当前的部署，如清单 7-2 所示，使用 `get deployments` 命令。

```
microk8s kubectl get deployments
shiva@wks01:~$ microk8s kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           15m
shiva@wks01:~$
Listing 7-2
Getting the list of deployments
```

我们看到的唯一一个是之前创建的部署。很好，`mydep01.yaml` 文件中给出的部署名称不会与此冲突。现在，我们将使用刚创建的清单文件添加另一个相同性质的部署，并使用 `kubectl apply` 和 `get deployments` 命令验证该部署，如清单 7-3 所示。

> 注意：回想一下，我们之前将 `“microk8s kubectl”` 别名设置为 `“kubectl”`；因此，这两个命令是等效的，可以互换使用。在本书的这一点上，您可以使用任一命令。如前所述，在后面的章节中，我们还将安装独立的 `“kubectl”` 来与托管在 AWS 中的 Kubernetes 集群交互，但那是后话了。

```
kubectl apply -f mydep01.yaml
kubectl get deployments
shiva@wks01:~$ kubectl apply -f mydep01.yaml
deployment.apps/mydeployment created
shiva@wks01:~$ kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           18m
mydeployment    1/1     1            1           6s
shiva@wks01:~$
Listing 7-3
Creating a kubernetes deployment using the deployment definition file
```

您可以看到部署 `“mydeployment”` 已经 READY、UP-TO-DATE 并 AVAILABLE 可供使用。就这么简单。

我们还可以使用 `kubectl describe` 命令更详细地检查部署，如清单 7-4 所示；这将显示有关部署的附加信息。

```
kubectl describe deployment mydeployment
shiva@wks01:~$ kubectl describe deployment mydeployment
Name:                   mydeployment
Namespace:              default
CreationTimestamp:      Sat, 08 Apr 2023 00:00:13 +0000
Labels:                 
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=label-nginx
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=label-nginx
  Containers:
   name-nginx:
    Image:        local/mynginx:01
    Port:         80/TCP
    Host Port:    0/TCP
    Environment:  
    Mounts:       
  Volumes:        
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  
NewReplicaSet:   mydeployment-756d77bc56 (1/1 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  59s   deployment-controller  Scaled up replica set mydeployment-756d77bc56 to 1
shiva@wks01:~$
Listing 7-4
Describing the deployment
```

注意我们提供在清单文件中的所有相关信息都显示在这里：

```
Name = mydeployment, Selector = "app=label-nginx", Labels = "app=label-nginx", Container (name) =
name-nginx", Image (location) = "local/mynginx:1.0" and Port = "80/TCP".
```

所有其他字段都是默认的，并/或在部署创建期间添加的，例如 `Namespace = default`；由于我们未指定要部署到的命名空间，K8S 采用了默认值 `“default.”`。`Replicas` 也是如此，由于我们没有指定此部署需要运行多少个副本，因此使用了默认值 1；其他值，如 `CreationTimestamp` 和 `NewReplicaSet` 值，是在 K8S 设置部署时派生出来的。

此部署的底层是 Pod。我们还使用熟悉的 `get pods` 命令查看一下它们，如清单 7-5 所示。

```
kubectl get pods
shiva@wks01:~$ kubectl get pods
NAME                             READY   STATUS    RESTARTS   AGE
dep-webserver-7b5cb75775-xqfs7   1/1     Running   0          19m
mydeployment-756d77bc56-trgjx    1/1     Running   0          98s
shiva@wks01:~$
Listing 7-5
Listing the pods
```

注意这里 `NewReplicaSet` 名称与 Pod 名称匹配，后面带有一个后缀。

就像我们描述部署一样，使用相同的 `describe` 命令，我们也可以获得关于 Pod 的更多详细信息。让我们描述一下 `mydeployment` Pod，如清单 7-6 所示。



`kubectl describe pod mydeployment-756d77bc56-trgjx`

```
shiva@wks01:~$ kubectl describe pod mydeployment-756d77bc56-trgjx
Name:             mydeployment-756d77bc56-trgjx
Namespace:        default
Priority:         0
Service Account:  default
Node:             wks01/192.168.235.137
Start Time:       Sat, 08 Apr 2023 00:00:13 +0000
Labels:           app=label-nginx
pod-template-hash=756d77bc56
Annotations:      cni.projectcalico.org/podIP: 10.1.166.11/32
cni.projectcalico.org/podIPs: 10.1.166.11/32
Status:           Running
IP:               10.1.166.11
IPs:
IP:           10.1.166.11
Controlled By:  ReplicaSet/mydeployment-756d77bc56
Containers:
name-nginx:
Container ID:   containerd://3c3c546ba795eb50e50862ffe3e86a8d22b200246f9019a05c76eded4285c7ee
Image:          local/mynginx:01
Image ID:       sha256:390c89ba092dafeb232dca8ebc96a0d90ad0ff008661e17f8a51d2baaff73e00
Port:           80/TCP
Host Port:      0/TCP
State:          Running
Started:      Sat, 08 Apr 2023 00:00:14 +0000
Ready:          True
Restart Count:  0
Environment:    
Mounts:
/var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-5dx7z (ro)
Conditions:
Type              Status
Initialized       True
Ready             True
ContainersReady   True
PodScheduled      True
Volumes:
kube-api-access-5dx7z:
Type:                    Projected (a volume that contains injected data from multiple sources)
TokenExpirationSeconds:  3607
ConfigMapName:           kube-root-ca.crt
ConfigMapOptional:       
DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
Type     Reason             Age                  From                 Message
----     ------             ----                 ----                 -------
Normal   Scheduled          2m11s                default-scheduler    Successfully assigned default/mydeployment-756d77bc56-trgjx to wks01
Normal   Pulled             2m11s                kubelet              Container image "local/mynginx:01" already present on machine
Normal   Created            2m11s                kubelet              Created container name-nginx
Normal   Started            2m11s                kubelet              Started container name-nginx
Warning  MissingClusterDNS  55s (x5 over 2m12s)  kubelet               pod: "mydeployment-756d77bc56-trgjx_default(fa3973cb-940d-4ff3-bb6c-2cad90e6ad57)". kubelet does not have ClusterDNS IP configured and cannot create Pod using "ClusterFirst" policy. Falling back to "Default" policy.
shiva@wks01:~$
清单 7-6
描述一个 Pod
```

当我们在 Kubernetes 中“描述”某个对象时，会显示出我们期望的关于该 Pod 的所有细节，甚至更多，例如，`Image` 和 `ImageSHA` 与我们预期的一致，因为这正是我们请求的镜像，并且该镜像对系统可用。回想一下，你可以使用 `microk8s ctr images list | grep [m]ynginx` 命令列出镜像，这两个命令输出的名称和 `sha hashs` 会相互匹配。

请密切关注 `"IP: 10.1.166.11"` 这个值，因为这是容器端点的 IP 地址，容器内运行的应用程序（在本例中即 nginx 网站）正是通过此 IP 对外暴露。可以看到，当我们将服务映射到该部署或 Pod 时，会用到这个 IP。

部署已完成；底层的 Pod 正在运行。我们仍然没有访问它的途径，因为 `10.xx.xx.xx` 这类 IP 属于 K8S 网络平面的内部地址；我们无法从宿主机直接访问它。

为此，我们需要另一个类型为 service 的清单文件来定义我们想要对外暴露的服务，就像本章前面在命令行中所做的那样。在创建服务部署文件之前，让我们先使用 `get service` 命令观察集群中已有的服务，如清单 7-7 所示。

```
kubectl get service
shiva@wks01:~$ kubectl get service
NAME            TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes      ClusterIP      10.152.183.1             443/TCP        149m
dep-webserver   LoadBalancer   10.152.183.170        80:32491/TCP   19m
shiva@wks01:~$
清单 7-7
列出服务
```

请注意，`kubernetes` 是默认服务，唯一另一个服务是 `dep-webserver`，这是我们之前通过命令行创建的；现在我们将使用清单文件方法部署一个新服务，以公开我们在清单 7-3 中创建的部署。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的格式要求，将给定的英文文本翻译成中文。


## 部署文件 – kind: Service

Service 负责让我们的 Pod 集合能够通过网络访问。我们将此文件命名为 `mysvc01.yaml`；使用您喜欢的编辑器，按照清单 7-8 所示添加内容。

```
apiVersion: v1
kind: Service
metadata:
name: "myservice"
spec:
ports:
- port: 80
targetPort: 80
type: LoadBalancer
selector:
app: "label-nginx"
清单 7-8
Kubernetes Service 文件
```

让我们审视一下 Service 文件中的几行内容：

-   所有清单文件的前两行都是必需的，即 `apiVersion` 和 `kind`。
-   **metadata**：和之前一样；为 Service 添加元数据。在这里，我们添加了一个 `name`：我们将其命名为 `my service`。
-   **spec**：此部分描述了 Service 的期望状态，我们在这里指定了外部端口，希望它是 `80`，以及需要映射到的内部部署端口，在我们的例子中也是 `80`。
-   **type**：我们向 K8S 请求的 Service 类型；在本例中，它是一个 `LoadBalancer`，用作外部世界和内部端口之间的桥梁。
-   **selector**：此字段用于匹配对应的容器部署；回想一下，我们将部署命名为 `label-nginx`，所以这里我们使用相同的名称。如果它们不匹配，K8S 将不知道此 Service 应映射到哪个部署。

让我们使用 `apply` 命令创建 Service，并使用 `get service` 命令选项验证 Service，如清单 7-9 所示。

```
kubectl apply -f mysvc01.yaml
kubectl get service
shiva@wks01:~$ kubectl apply -f mysvc01.yaml
service/myservice created
shiva@wks01:~$ kubectl get service
NAME            TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes      ClusterIP      10.152.183.1             443/TCP        151m
dep-webserver   LoadBalancer   10.152.183.170        80:32491/TCP   22m
myservice       LoadBalancer   10.152.183.214        80:30331/TCP   21s
shiva@wks01:~$
清单 7-9
使用 Service 定义文件创建 Kubernetes Service
```

注意 `myservice` 服务已启动并正在运行，其类型正是我们请求的 `LoadBalancer`。暂时忽略 `EXTERNAL-IP` 字段，稍后会详细介绍。请注意 `PORT` 列，这是 Service 映射到的端口；在我们的例子中，`30331` 是 Service 外部映射的端口。

现在，让我们像清单 7-10 那样描述该 Service，使用 `describe service` 命令来获取有关我们刚创建的 Service 的更多详细信息。

```
kubectl describe service myservice
shiva@wks01:~$ kubectl describe service myservice
Name:                     myservice
Namespace:                default
Labels:                   
Annotations:              
Selector:                 app=label-nginx
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.152.183.214
IPs:                      10.152.183.214
Port:                       80/TCP
TargetPort:               80/TCP
NodePort:                   30331/TCP
Endpoints:                10.1.166.11:80
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   
shiva@wks01:~$
清单 7-10
描述 Kubernetes Service
```

与 Deployment 类似，这里有一些字段，例如 `Name`、`Selector`、`Type` 和 `Ports`，它们都与我们在清单文件中请求的内容相匹配；而 `Namespace` 和 `Endpoints` 等字段则由 K8S 自动确定。

其中最重要的是 `Endpoints: 10.1.166.11:80` 这个值（回想一下，我们在之前描述 `mydeployment` 创建的 Pod 时注意到了这个 IP！）。Service 是如何知道这个端点 IP 的呢？

它是通过 `Selector` 字段知道的。回想一下，我们要求 K8S 将 Service 映射到标记为 `label-nginx` 的容器部署上，K8S 也正是这样做的；它使用描述性标签进行映射，查找端点，并自动为我们完成映射。这是因为，当部署进行滚动更新、销毁、更新等操作时，我们不必担心具体的 IP 地址会发生变化，K8S 为我们承担了所有这些麻烦。正如刚才解释的那样，这也是 K8S 作为容器编排系统如此受欢迎的原因之一。

现在，我们可以像之前一样，使用 `CURL` 命令测试一下我们的网站是否可以从宿主机访问，如清单 7-11 所示。

```
curl localhost:30331
shiva@wks01:~$ curl localhost:30331

My own container image

Hello world!
This is my index file embedded in my first container image!!

shiva@wks01:~$
清单 7-11
连接并测试 Web 服务
```

连接成功！我们通过清单文件成功完成了部署。

这样做的好处是什么？你可以杀掉 Pod；Kubernetes 会自动重启，并确保 Service 按照部署文件声明的那样运行。让我们来试试看；杀掉属于该部署的正在运行的 Pod，然后观察 Kubernetes 集群重新启动 Pod，以匹配我们在部署中声明的期望状态。

这就是 Kubernetes 集群的职责和美妙之处；我们通过部署清单文件定义了一个“期望”状态。Kubernetes 持续监视运行状态，并在所有先决条件（如 CPU、内存、磁盘）都满足的情况下，确保达到“期望”状态。

在我们删除 Pod 之前，让我们观察一下集群上正在运行的 Pod，如清单 7-12 所示。

```
kubectl get pods
shiva@wks01:~$ kubectl get pods
NAME                             READY   STATUS    RESTARTS   AGE
dep-webserver-7b5cb75775-xqfs7   1/1     Running   0          27m
mydeployment-756d77bc56-trgjx    1/1     Running   0          9m29s
shiva@wks01:~$
清单 7-12
确认删除 Pod 之前的 Pod 状态

```

我们要删除的 Pod 名为 `mydeployment-756d77bc56-trgjx`；让我们使用 `delete pod` 命令删除该 Pod，如清单 7-13 所示，然后再次列出可用的 Pod。

```
kubectl delete pod mydeployment-756d77bc56-trgjx
kubectl get pods
shiva@wks01:~$ kubectl delete pod mydeployment-756d77bc56-trgjx
pod "mydeployment-756d77bc56-trgjx" deleted
shiva@wks01:~$ # 等待 5-10 秒
shiva@wks01:~$ kubectl get pods
NAME                             READY   STATUS    RESTARTS   AGE
dep-webserver-7b5cb75775-xqfs7   1/1     Running   0          28m
mydeployment-756d77bc56-j6gpq    1/1     Running   0          43s
shiva@wks01:~$
清单 7-13
删除 Pod 并确认服务已恢复
```

片刻之后，我们运行 `get pods` 命令，可以看到 Kubernetes 启动了一个新的 Pod，以确保运行状态与我们使用部署文件声明的状态相匹配。我们知道这是一个新的 Pod，因为新 Pod 的唯一标识符是 `mydeployment-756d77bc56-j6gpq`，与旧 Pod 不同。

## 总结

在本章中，我们学习了如何为不同的 Kubernetes 对象（如 Deployment 和 Service）编写 Kubernetes 清单文件（也称为部署文件），以便我们可以告知 Kubernetes 在任何给定时间集群应处于何种状态；其余的事情将由 Kubernetes 来处理。

## 动手实践

为您的 `apache2`/`httpd` 容器编写清单文件并进行部署。最终结果应该是一个基于您的 `apache2`/`httpd` 镜像运行的 Kubernetes Service。

脚注 [1]

# 8. 深入理解 Kubernetes

在本章中，我们将详细探讨上一章中介绍的各种 Kubernetes 概念。上一章我们所做的一切，就是使用各种系统默认配置，将一个容器部署到我们的 `microk8s` Kubernetes 集群中。在本章中，我们将回答以下问题：默认配置是什么？它们为什么重要？以及我们如何自定义这些默认配置以达到最佳设置？我们将学习这些内容以及更多，所以请做好准备。


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


```markdown
## 集群

Kubernetes 集群是一系列能力的集合，包括为我们提供各种 API 来配置和控制集群本身的管理平面，以及由运行工作负载的节点和类似结构组成的数据平面。

在我们对集群执行任何功能之前，首先必须向集群进行身份验证。但是，在前面的章节中，当我们部署了基于 `microk8s` 的集群时，我们立即开始通过列出节点和部署容器等方式与之交互。K8S 集群是如何知道我们是谁，以及我们是否有权执行这些功能的？相对于 Kubernetes 集群，我们是谁？

我们设置好集群就立即开始使用它了。与大多数其他软件（如数据库，我们先要进行身份验证）不同，在 Kubernetes 生态系统中我们并没有这样做。这是真的吗？让我们看看我们设置了哪些用户和组，如清单 8-1 所示。

```
whoami
id
shiva@wks01:~$ whoami
shiva
shiva@wks01:~$ id
uid=1000(shiva) gid=1000(shiva) groups=1000(shiva),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),116(lxd),117(docker),998(microk8s)
shiva@wks01:~$
```

*清单 8-1：确认当前登录的操作系统（Linux）用户*

这告诉我们，从操作系统的角度来看，我们是一个拥有某些权限的 Linux 用户，即 `sudo` 和 `microk8s` 用户组。

从 Kubernetes 集群的角度看，我们是以什么身份连接和/或认证的？要查看这些信息，我们首先需要知道连接到的是哪个集群，因为 `kubectl` 能够使用不同的信息来处理多个 Kubernetes 集群。目前，我们只有一个基于 `microk8s` 的 Kubernetes 集群，因此我们期望只看到一个集群；我们可以使用 `config get-clusters` 命令来实现，如清单 8-2 所示。

```
microk8s kubectl config get-clusters
shiva@wks01:~$ microk8s kubectl config get-clusters
NAME
microk8s-cluster
shiva@wks01:~$
```

*清单 8-2：列出 microk8s 集群信息*

这显示了我们所连接的集群。当安装 `microk8s` 时，它为我们创建了第一个集群，并恰当地命名为 `microk8s-cluster`。这告诉我们，我们的命令行知道这个集群的存在。

接下来，我们需要查明我们正在使用哪个上下文，使用 `config current-context` 命令，如清单 8-3 所示。

```
microk8s kubectl config current-context
shiva@wks01:~$ microk8s kubectl config current-context
microk8s
shiva@wks01:~$
```

*清单 8-3：列出当前正在使用的上下文*

这告诉我们，当前上下文被设置为 `microk8s`；我们稍后会解释上下文是什么。

对于 Kubernetes，没有像操作系统或数据库那样的交互式界面，你可以用用户名/密码登录，然后系统将你置于某种带有交互式 shell 的终端中，从而与系统进行交互。

Kubernetes 由各种微服务组成，这些微服务可通过那些 API 接口访问和定义。

命令行工具 `kubectl` 仅仅是将我们熟悉的命令行界面转换为 API 客户端调用，并在 Kubernetes API 服务上执行它们。

那么，我们如何进行身份验证和发送密码呢？

通常，任何 API 服务都通过使用用户名和令牌来对请求者进行身份验证。好吧，我正在使用哪个用户名和令牌来访问我们的 `microk8s`？

要找出答案，我们运行 `microk8s config` 命令，如清单 8-4 所示，并检查其输出。

```
microk8s config
shiva@wks01:~$ microk8s config
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUREekNDQWZlZ0F3SUJBZ0lVTGVnWExkV3VWZjhwZDJ2ell4WlAyc0JnV3hVd0RRWUpLb1pJaHZjTkFRRUwKQlFBd0Z6RVZNQk1HQTFVRUF3d01NVEF1TVRVeUxqRVJUSUZJQ0FURS0tLS0tCg==
    server: https://192.168.0.26:16443
  name: microk8s-cluster
contexts:
- context:
    cluster: microk8s-cluster
    user: admin
  name: microk8s
current-context: microk8s
kind: Config
preferences: {}
users:
- name: admin
  user:
    token: YktrYUZEMUYwT0h4NTlweVVjY21EQ3c0WXpialEzTFltMmVEZ1FPTGhKST0K
shiva@wks01:~$
```

*清单 8-4：描述 microk8s 集群配置详情*

从上面的输出中，你可以看到这一行：

`server: https://192.168.0.26:16443`

我们的 Kubernetes 控制平面 API 正在本地服务器的 `16443` 端口上运行（`192.168.0.26` 是 Linux 虚拟机的 IP；你的屏幕可能因 Linux 虚拟机或主机的 IP 而异）。

然后，由于 API 端点已加密，以保护诸如令牌之类的敏感数据免受窥探。想象一下，你正在访问托管在公有云上的 Kubernetes 控制平面；你不会希望你的用户名、令牌等通过未加密的通道发送。

我们可以通过 `openssl` 命令连接到 API 端点并查看加密参数来确认这一点，如清单 8-5 所示。

```
openssl s_client -connect localhost:16443
shiva@wks01:~$ openssl s_client -connect localhost:16443
CONNECTED(00000003)
Can't use SSL_get_servername
depth=0 C = GB, ST = Canonical, L = Canonical, O = Canonical, OU = Canonical, CN = 127.0.0.1
verify error:num=20:unable to get local issuer certificate
verify return:1
depth=0 C = GB, ST = Canonical, L = Canonical, O = Canonical, OU = Canonical, CN = 127.0.0.1
verify error:num=21:unable to verify the first certificate
verify return:1

Certificate chain
 0 s:C = GB, ST = Canonical, L = Canonical, O = Canonical, OU = Canonical, CN = 127.0.0.1
   i:CN = 10.152.183.1

Server certificate
-----BEGIN CERTIFICATE-----
MIIESzCCAzOgAwIBAgIUBisVJNtBrfRL+94jdhkh7T5Rai0wDQYJKoZIhvcNAQEL
BQAwFzEVMBMGA1UEAwwMMTAuMTUyLjE4My4xMB4XDTIyMDUwMTAwMzAzM1oXDTIz
Gw5SSRUQiG8asp3gyQVBi4MXk+N+REcnOK2sb4PtrFI7p3gV45inb5dVc4tLiq4=
-----END CERTIFICATE-----
subject=C = GB, ST = Canonical, L = Canonical, O = Canonical, OU = Canonical, CN = 127.0.0.1
Verification error: unable to verify the first certificate

New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 2048 bit
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 21 (unable to verify the first certificate)

Post-Handshake New Session Ticket arrived:
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
    Session-ID: 340EEA5A4F6FD5735DC1FD12A0D9F0BCD31DB5605CB16E268AD3D9CF5A2BC0E2
Session-ID-ctx:

read R BLOCK
closed
shiva@wks01:~$
```

*清单 8-5：连接到 Kubernetes API 服务器*

重点关注中间这部分；我们使用的是 TLSv1.3 作为协议版本，并使用基于 AES 256 的密码进行加密，如下所示：

```
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
```

忽略关于证书的错误，因为 OpenSSL 无法验证链中的证书，这是由于它使用的是自签名证书，所以它会报错，但我们知道这是一个自签名证书，因此目前可以安全地忽略这些错误。在生产环境中，我们将在后面的章节中学习如何管理和处理此问题。

让我们回到 `microk8s kubectl config` 的输出。

```
contexts:
- context:
    cluster: microk8s-cluster
    user: admin
  name: microk8s
current-context: microk8s
kind: Config
preferences: {}
users:
- name: admin
  user:
    token: YktrYUZEMUYwT0h4NTlweVVjY21EQ3c0WXpialEzTFltMmVEZ1FPTGhKST0K
shiva@wks01:~$
```

*清单 8-6：来自清单 8-4 的输出片段*

还有两个部分值得关注。
```


### 上下文

在本节中，我们将逐行详细分析清单 8-6 的输出。

此输出显示了所有可供使用的**上下文**。在本例中，只有一个，名为：

```
name: microk8s
```

此上下文所关联的用户是：

```
user: admin
```

此上下文所连接的集群是：

```
cluster: microk8s-cluster
```

下一行显示的是`kubectl`客户端程序当前正在使用或**活动**的上下文：

```
current-context: microk8s
```

因此，我们知道当前正在使用用户名`"admin"`向`microk8s-cluster`进行身份验证，并将这个组合或上下文命名为`microk8s`。

密码在哪里？如前所述，我们使用的是令牌，这些令牌也出现在配置输出中：

```
users:
- name: admin
user:
token: YktrYUZEMUYwT0h4NTlweVVjY21EQ3c0WXpialEzTFltMmVEZ1FPTGhKST0K
```

上下文名称是任意的；我们可以将其更改为任何我们喜欢的名称，当管理多个 K8S 集群时，我们将需要在不同上下文之间进行切换等操作。更多内容将在后续章节介绍。

总而言之，我们使用前面显示的令牌以`"admin"`身份向集群`"microk8s-cluster"`进行身份验证，并将这个组合（上下文）命名为`"microk8s"`，而这也是目前唯一可供我们使用的上下文。

你始终可以通过执行`config current-context`命令来了解当前操作的 K8S 上下文，如清单 8-7 所示。

```
microk8s kubectl config current-context
shiva@wks01:~$ microk8s kubectl config current-context
microk8s
shiva@wks01:~$
清单 8-7
列出当前上下文
```

你可以通过执行`config get-contexts`命令列出所有可用的上下文，如清单 8-8 所示；这在处理多个集群时非常有用。

```
microk8s kubectl config get-contexts
shiva@wks01:~$ microk8s kubectl config get-contexts
CURRENT   NAME       CLUSTER            AUTHINFO   NAMESPACE
*         microk8s   microk8s-cluster   admin
shiva@wks01:~$
清单 8-8
列出所有可用的上下文
```

注意，`*`表示当前上下文，并且它是唯一可用的上下文。

现在我们想重命名我们的上下文——`microk8s`这个名字不太令人兴奋。我们可以使用`config rename-context`命令轻松执行此操作，如清单 8-9 所示。

```
microk8s kubectl config rename-context microk8s myfirstk8scluster
shiva@wks01:~$ microk8s kubectl config rename-context microk8s myfirstk8scluster
Context "microk8s" renamed to "myfirstk8scluster".
shiva@wks01:~$
microk8s kubectl config rename-context  
清单 8-9
将上下文重命名为更友好的名称
```

就像 Linux 的`mv`或 Windows 的`ren`命令一样，先输入旧名称，再输入新名称即可完成。让我们使用`config get-contexts`命令选项确认重命名是否成功，如清单 8-10 所示。

```
microk8s kubectl config get-contexts
shiva@wks01:~$ microk8s kubectl config get-contexts
CURRENT   NAME                CLUSTER            AUTHINFO   NAMESPACE
*         myfirstk8scluster   microk8s-cluster   admin
shiva@wks01:~$
清单 8-10
列出上下文，显示新名称
```

只有上下文的名称改变了，其他一切不变；我们连接的集群、身份验证信息（用户名）等保持不变。

现在让我们将其改回旧值，作为练习，如清单 8-11 所示。

```
microk8s kubectl config rename-context myfirstk8scluster microk8s
microk8s kubectl config get-contexts
shiva@wks01:~$ microk8s kubectl config rename-context myfirstk8scluster microk8s
Context "myfirstk8scluster" renamed to "microk8s".
shiva@wks01:~$ microk8s kubectl config get-contexts
CURRENT   NAME       CLUSTER            AUTHINFO   NAMESPACE
*         microk8s   microk8s-cluster   admin
shiva@wks01:~$
清单 8-11
将上下文重命名为原始值

就这样改回来了。

利用这些客户端信息（上下文），我们连接到集群，其信息可以使用命令选项`cluster-info`查看，如清单 8-12 所示。

```
microk8s kubectl cluster-info
shiva@wks01:~$ microk8s kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:16443
CoreDNS is running at https://127.0.0.1:16443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
shiva@wks01:~$
清单 8-12
显示集群信息

Kubernetes 集群的其他重要方面包括集群 API 版本和 API 客户端工具（`kubectl`）版本；它们必须匹配或非常接近，才能协同工作以获取版本信息。我们可以使用`version`选项，如清单 8-13 所示。

```
microk8s kubectl version
shiva@wks01:~$ microk8s kubectl version
WARNING: This version information is deprecated and will be replaced with the output from kubectl version --short.  Use --output=yaml|json to get the full version.
Client Version: version.Info{Major:"1", Minor:"27", GitVersion:"v1.27.4", GitCommit:"fa3d7990104d7c1f16943a67f11b154b71f6a132", GitTreeState:"clean", BuildDate:"2023-07-21T14:00:31Z", GoVersion:"go1.20.6", Compiler:"gc", Platform:"linux/amd64"}
Kustomize Version: v5.0.1
Server Version: version.Info{Major:"1", Minor:"27", GitVersion:"v1.27.4", GitCommit:"fa3d7990104d7c1f16943a67f11b154b71f6a132", GitTreeState:"clean", BuildDate:"2023-07-21T14:01:24Z", GoVersion:"go1.20.6", Compiler:"gc", Platform:"linux/amd64"}
shiva@wks01:~$
清单 8-13
显示正在使用的 Kubernetes 版本的命令及输出

这些信息太多了；我们可以通过在此命令后添加`--short`选项来获取简略版本，如清单 8-14 所示。

```
microk8s kubectl version --short
shiva@wks01:~$ microk8s kubectl version --short
Flag --short has been deprecated, and will be removed in the future. The --short output will become the default.
Client Version: v1.27.4
Kustomize Version: v5.0.1
Server Version: v1.27.4
shiva@wks01:~$
清单 8-14
显示简略（缩写）版本的输出

总的来说，我们需要确保客户端版本与服务器版本的小版本号相差不超过一个版本。^(⁴)

由于客户端和服务器版本都是由`microk8s`安装的，因此它们完全匹配。



### 节点

回顾一下，K8S 集群由“控制平面”和运行工作负载的“节点”组成。我们已经对控制平面进行了初步了解；现在让我们更深入地研究集群的其他组件，包括“节点”。要获取节点信息，我们可以使用命令选项 `get nodes`，如代码清单 8-15 所示。

```
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl get nodes
NAME    STATUS   ROLES    AGE   VERSION
wks01   Ready       43m   v1.27.4
shiva@wks01:~$
代码清单 8-15
显示 Kubernetes 节点信息的命令及输出
```

目前只有一个节点可供我们部署工作负载，我们知道，这是因为这是一个单实例的管理平面+工作节点。

* `NAME` 与虚拟机名称相同。
* `STATUS` 显示为 `Ready`（可接受工作负载）。
* `ROLES`：当前未明确定义。
* `AGE`：该节点在该集群中已运行的时间。

你可以手动标记一个节点使其进入隔离状态，例如，为维护窗口做准备。接下来我们就来执行此操作，即隔离我们的节点并验证状态变更，使用命令选项 `cordon` 后跟 `get nodes`，如代码清单 8-16 所示。

```
microk8s kubectl cordon wks01
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl cordon wks01
node/wks01 cordoned
shiva@wks01:~$ microk8s kubectl get nodes
NAME    STATUS                     ROLES    AGE   VERSION
wks01   Ready,SchedulingDisabled      44m   v1.27.4
shiva@wks01:~$
代码清单 8-16
显示节点被停止服务的命令及输出

```

你可以看到 `STATUS` 已更改为 `Ready,SchedulingDisabled` —— 这意味着该节点将不接受任何新的 Pod 创建；该节点上正在运行的 Pod 在其被清空或终止之前不会受到干扰。我们可以通过尝试使用 `run` 命令启动一个新的 Pod 来证实这一点，就像我们之前所做的那样，如代码清单 8-17 所示；预期结果是 Pod 创建将进入等待（Pending）状态。

```
microk8s kubectl run mynginx02 --image=local/mynginx:01
microk8s kubectl get pods
shiva@wks01:~$ microk8s kubectl run mynginx02 --image=local/mynginx:01
pod/mynginx02 created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pods
NAME                             READY   STATUS    RESTARTS   AGE
dep-webserver-7d7459d5d7-6m26d   1/1     Running   0          34m
mydeployment-55bb4df494-9w5mp    1/1     Running   0          22m
mynginx02                        0/1     Pending   0          6s
shiva@wks01:~$
代码清单 8-17
显示 Pod 卡在 Pending 状态的命令及输出
```

注意，尽管 Pod 创建命令成功，但 POD 的实际创建处于 `PENDING` 状态，并且不会成功，因为集群中没有其他节点可以接管该工作负载。在接下来的章节中，我们将讨论向集群添加更多节点并进行检查。让我们给 Pod 创建操作五到十分钟时间，看看 Pod 是否以某种方式成功启动；等待时间（耐心）过后，我们可以运行 `get pods` 命令来更新状态，如代码清单 8-18 所示。

```
sleep 600; microk8s kubectl get pods
shiva@wks01:~$ sleep 600; microk8s kubectl get pods
NAME                             READY   STATUS    RESTARTS   AGE
mydeployment-7996856fc9-5ltf2    1/1     Running   1          11d
dep-webserver-6f44d8ff66-x8gsn   1/1     Running   1          11d
mydeployment-7996856fc9-6242q    1/1     Running   0          3d22h
mydeployment-7996856fc9-ltdck    1/1     Running   0          3d22h
mynginx02                        0/1     Pending   0          10m
shiva@wks01:~$
代码清单 8-18
延时后 Pod 状态的命令及输出
```

我们等了五分钟，Pod 仍然处于等待创建状态。节点状态改变了吗？让我们通过 `get nodes` 命令获取节点详细信息来验证，如代码清单 8-19 所示。

```
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl get nodes
NAME    STATUS                     ROLES    AGE   VERSION
wks01   Ready,SchedulingDisabled      46m   v1.27.4
shiva@wks01:~$
代码清单 8-19
显示节点状态的命令及输出
```

这是合乎情理的，因为该节点仍然不可用于调度。除非我们更改节点的状态，否则节点自身不会改变其状态。

让我们使该节点可用于调度；我们使用 `uncordon` 命令选项来执行此操作，如代码清单 8-20 所示。

```
microk8s kubectl uncordon wks01
shiva@wks01:~$ microk8s kubectl uncordon wks01
node/wks01 uncordoned
shiva@wks01:~$
代码清单 8-20
显示节点恢复服务的命令及输出
```

然后我们可以使用 `get nodes` 命令确认节点状态是否已更改，如代码清单 8-21 所示。

```
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl get nodes
NAME    STATUS   ROLES    AGE   VERSION
wks01   Ready       47m   v1.27.4
shiva@wks01:~$
代码清单 8-21
显示节点状态的命令及输出
```

注意，节点的 `STATUS` 已更新为 `Ready`，这意味着它可以再次接受工作负载了。



### 排空节点

当需要对某个`NODE`进行维护时，我们需要将运行在该节点上的工作负载迁移到另一个节点，以维持可用性。我们首先使用`drain`命令选项来排空节点；其格式如下：

```
microk8s kubectl drain
```

让我们尝试排空节点，如清单 8-22 所示，并观察会发生什么。

```
microk8s kubectl drain wks01
shiva@wks01:~$ microk8s kubectl drain wks01
node/wks01 cordoned
error: unable to drain node "wks01" due to error:[cannot delete DaemonSet-managed Pods (use --ignore-daemonsets to ignore): kube-system/calico-node-dn5pc, cannot delete Pods declare no controller (use --force to override): default/mynginx02], continuing command...
There are pending nodes to be drained:
wks01
cannot delete DaemonSet-managed Pods (use --ignore-daemonsets to ignore): kube-system/calico-node-dn5pc
cannot delete Pods declare no controller (use --force to override): default/mynginx02
shiva@wks01:~$
```
*清单 8-22：排空节点上的工作负载，通常是为维护做准备*

有关守护进程集的更多内容将在后续介绍。由于我们运行的是单节点集群，因此无法成功排空它。那么当前节点的状态如何？让我们使用`get nodes`命令进行检查，如清单 8-23 所示。

```
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl get nodes
NAME    STATUS                     ROLES    AGE   VERSION
wks01   Ready,SchedulingDisabled      49m   v1.27.4
shiva@wks01:~$
```
*清单 8-23：显示节点状态的命令及输出*

请注意，`STATUS`已被`DRAIN`命令自动更新为`"SchedulingDisabled"`，因为我们的意图是排空此节点进行维护。`Drain` = `cordon` + 将工作负载迁移到其他节点。`Cordon`操作成功，但集群无法移动工作负载，因为没有其他节点可以接收这些工作负载（回忆一下：我们运行的是单节点集群）。

让我们通过取消节点隔离来将其恢复正常状态，并验证其状态，如清单 8-24 所示。

```
microk8s kubectl uncordon wks01
microk8s kubectl get nodes
shiva@wks01:~$ microk8s kubectl uncordon wks01
node/wks01 uncordoned
shiva@wks01:~$ microk8s kubectl get nodes
NAME    STATUS   ROLES    AGE   VERSION
wks01   Ready       49m   v1.27.4
shiva@wks01:~$
```
*清单 8-24：显示节点恢复服务状态的命令及输出*

节点已恢复原状，并准备好再次接收工作负载。我们还可以对节点进行`TAINT`操作——具体内容将在后续介绍。

到目前为止，我们已经了解了集群、`NODES`等概念。那么其他概念如`NAMESPACES`、日志记录、调试等呢？

## 命名空间

命名空间是一个边界，我们可以任意定义它来对工作负载进行分段。

例如，假设有三个业务单元（BU）：`BU01`、`BU02`和`BU03`。我们希望根据应用程序的所有权来划分工作负载；我们可以使用命名空间来实现这一点。

在创建这三个 BU 所属的命名空间之前，让我们先使用`get namespaces`命令检查集群中现有的命名空间，如清单 8-25 所示，并查看它们。

```
microk8s kubectl get namespaces
shiva@wks01:~$ microk8s kubectl get namespaces
NAME              STATUS   AGE
kube-system       Active   87d
kube-public       Active   87d
kube-node-lease   Active   87d
default           Active   87d
shiva@wks01:~$
```
*清单 8-25：显示集群中所有命名空间的输出*

`kube-system`和`kube-node-lease`是与系统相关的命名空间；最好将它们留给 Kubernetes 集群管理平面的工作负载使用。

`kube-public`和`default`是通用的命名空间，适合部署任何工作负载。当我们部署第一个工作负载`mydeployment`时，由于没有指定任何命名空间，Kubernetes 会将其部署在`"default"`命名空间中。让我们使用清单 8-26 所示的命令来确认这一点。

```
microk8s kubectl get deployments
shiva@wks01:~$ microk8s kubectl get deployments
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
dep-webserver   1/1     1            1           40m
mydeployment    1/1     1            1           36m
shiva@wks01:~$
```
*清单 8-26：显示所有部署的输出*

虽然默认输出不显示命名空间，但我们可以通过以下三种方式之一获取它。

第一种方法是使用`--output json`选项，并过滤出我们只需要检查的字段。这可以通过执行清单 8-27 所示的命令来完成。

```
sudo apt install jq -y
microk8s kubectl get deployments --output json | jq '.items | {name: .metadata.name, namespace: .metadata.namespace}'
shiva@wks01:~$ sudo apt install jq -y
Reading package lists... Done
No VM guests are running outdated hypervisor (qemu) binaries on this host.
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get deployments --output json | jq '.items | {name: .metadata.name, namespace: .metadata.namespace}'
{
  "name": "dep-webserver",
  "namespace": "default"
}
{
  "name": "mydeployment",
  "namespace": "default"
}
shiva@wks01:~$
```
*清单 8-27：显示部署描述中仅选定字段的命令及输出*

**专家提示**

学习 jQuery 对于处理 JSON 对象非常有用，尤其是在 Kubernetes 环境中。正如您在前面的第一种方法中所见，仅仅提取与我们相关的两个字段就使得操作变得非常简单和简洁。

第二种简单的方法是使用`get deployments`命令的`-A`标志，如清单 8-28 所示。

```
microk8s kubectl get deployments -A
shiva@wks01:~$ microk8s kubectl get deployments -A
NAMESPACE     NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   coredns                  1/1     1            1           53m
kube-system   calico-kube-controllers  1/1     1            1           53m
default       dep-webserver            1/1     1            1           42m
default       mydeployment             1/1     1            1           39m
shiva@wks01:~$
```
*清单 8-28：显示在输出中包含命名空间的另一种方式的命令及输出*

您也可以描述部署并从中查看命名空间。虽然添加`-A`很方便，但有时我们需要的输出字段深深嵌入在 JSON 输出中，并且没有像`-A`这样的命令行选项来仅获取所需的输出；这就是学习一些 JSON 和 jQuery 知识会派上用场的原因。



第三种方法是描述部署对象；如前所述，`describe`命令能提供我们要求 Kubernetes 描述的对象的详细信息，这里我们的对象是部署，它也会包含命名空间的详细信息，只需运行如代码清单 8-29 中所示的 `describe deployment` 命令即可。

```
microk8s kubectl describe deployment dep-webserver
microk8s kubectl describe deployment mydeployment
shiva@wks01:~$ microk8s kubectl describe deployment dep-webserver
Name:                   dep-webserver
Namespace:              default
CreationTimestamp:      Fri, 18 Feb 2022 00:40:40 +0000
Labels:                 app=dep-webserver
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=dep-webserver
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
Labels:  app=dep-webserver
Containers:
mynginx:
Image:        local/mynginx:1.0
Port:         
Host Port:    
Environment:  
Mounts:       
Volumes:        
Conditions:
Type           Status  Reason
----           ------  ------
Progressing    True    NewReplicaSetAvailable
Available      True    MinimumReplicasAvailable
OldReplicaSets:  
NewReplicaSet:   dep-webserver-6f44d8ff66 (1/1 replicas created)
Events:          
shiva@wks01:~$ microk8s kubectl describe deployment mydeployment
Name:                   mydeployment
Namespace:              default
CreationTimestamp:      Sun, 24 Apr 2022 22:37:22 +0000
Labels:                 app=website
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=label-nginx
Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
Labels:  app=label-nginx
Containers:
name-nginx:
Image:        local/mynginx:1.0
Port:         80/TCP
Host Port:    0/TCP
Environment:  
Mounts:       
Volumes:        
Conditions:
Type           Status  Reason
----           ------  ------
Progressing    True    NewReplicaSetAvailable
Available      True    MinimumReplicasAvailable
OldReplicaSets:  
NewReplicaSet:   mydeployment-7996856fc9 (3/3 replicas created)
Events:          
shiva@wks01:~$
代码清单 8-29
显示包含命名空间字段的部署详细信息的输出
```

注意，我们不得不仔细查找唯一关心的那个字段 `namespace`，它此时被埋没在一大堆我们并不关心的其他细节中。

因此，两个部署都在 `default` 命名空间中；现在，让我们继续创建计划中的额外命名空间，并确认它们已成功创建，如代码清单 8-30 所示。

### 创建新的命名空间

```
microk8s kubectl create namespace bu01
microk8s kubectl create namespace bu02
microk8s kubectl create namespace bu03
microk8s kubectl get namespaces
shiva@wks01:~$ microk8s kubectl create namespace bu01
namespace/bu01 created
shiva@wks01:~$ microk8s kubectl create namespace bu02
namespace/bu02 created
shiva@wks01:~$ microk8s kubectl create namespace bu03
namespace/bu03 created
shiva@wks01:~$ microk8s kubectl get namespaces
NAME              STATUS   AGE
kube-system       Active   87d
kube-public       Active   87d
kube-node-lease   Active   87d
default           Active   87d
bu01              Active   19s
bu02              Active   16s
bu03              Active   15s
shiva@wks01:~$
代码清单 8-30
创建命名空间的命令与输出
```

操作就是这么简单；Kubernetes 已经设置好了新的命名空间，可供我们立即使用。



### 删除命名空间

删除命名空间同样简单；我们先创建一个名为 `by04` 的新命名空间，然后删除该命名空间并验证，如清单 8-31 所示。

```
microk8s kubectl create namespace by04
microk8s kubectl get namespaces
kubectl delete namespace by04
microk8s kubectl get namespaces
shiva@wks01:~$ microk8s kubectl create namespace by04
namespace/by04 created
shiva@wks01:~$ microk8s kubectl get namespaces
NAME              STATUS   AGE
kube-system       Active   87d
kube-public       Active   87d
kube-node-lease   Active   87d
default           Active   87d
bu01              Active   110s
bu02              Active   107s
bu03              Active   106s
by04              Active   6s
shiva@wks01:~$ microk8s kubectl delete namespace by04
namespace "by04" deleted
shiva@wks01:~$ microk8s kubectl get namespaces
NAME              STATUS   AGE
kube-system       Active   87d
kube-public       Active   87d
kube-node-lease   Active   87d
default           Active   87d
bu01              Active   2m7s
bu02              Active   2m4s
bu03              Active   2m3s
shiva@wks01:~$
清单 8-31 创建、删除和列出命名空间的命令及输出
```

系统确认已删除该命名空间。

系统创建的默认命名空间无法删除。如果我们尝试删除它们，会收到一个错误，如清单 8-32 所示。

```
microk8s kubectl delete namespace default
shiva@wks01:~$ microk8s kubectl delete namespace default
Error from server (Forbidden): namespaces "default" is forbidden: this namespace may not be deleted
shiva@wks01:~$
清单 8-32 显示删除系统命名空间时出错的输出
```

如果该命名空间内有部署（deployments）会怎样？我们模拟一个场景，尝试删除一个内部有 Pod 正在运行的命名空间。

首先，我们需要一个内部有 deployment/pod 运行的命名空间；我们像之前一样使用 `run` 命令启动一个 Pod，如清单 8-33 所示。

```
microk8s kubectl run mynginx-different-namespace-01 --image=local/mynginx:01 --namespace=bu01
shiva@wks01:~$ microk8s kubectl run mynginx-different-namespace-01 --image=local/mynginx:01 --namespace=bu01
pod/mynginx-different-namespace-01 created
shiva@wks01:~$
清单 8-33 在用户定义的命名空间中启动 Pod
```

在命令后添加 `--namespace=<我们想要部署的命名空间名称>` 参数，在我们的例子中，我们使用了 `bu01` 命名空间——如清单 8-34 所示，瞧，Pod 就在该命名空间内启动了，我们可以使用带 `--namespace=bu01` 选项的 `get pods` 命令来确认。

```
microk8s kubectl get pods --namespace=bu01
shiva@wks01:~$ microk8s kubectl get pods --namespace=bu01
NAME                             READY   STATUS    RESTARTS   AGE
mynginx-different-namespace-01   1/1     Running   0          6m43s
shiva@wks01:~$
清单 8-34 显示来自特定命名空间的 Pod 的命令及输出
```

这样，你就可以将 Pod 部署到任意已存在的命名空间中；如果你尝试部署到一个不存在的命名空间，Kubernetes 会抛出错误，如清单 8-35 所示，这里我们故意尝试在一个不存在的命名空间中启动一个 Pod。

```
microk8s kubectl run mynginx-different-namespace-01 --image=local/mynginx:10 --namespace=buu01
shiva@wks01:~$ microk8s kubectl run mynginx-different-namespace-01 --image=local/mynginx:10 --namespace=buu01
Error from server (NotFound): namespaces "buu01" not found
shiva@wks01:~$
清单 8-35 显示在不存在命名空间中启动时出错的命令及输出
```

注意命名空间有一个拼写错误。像我们之前做的那样，现在我们可以使用带 `-A` 选项的 `get pods` 命令列出**所有** Pod 及其命名空间；由于我们现在有多个命名空间中有 Pod 在运行，这时候开始在我们获取 Pod 时加入 `-A` 选项，以了解哪个 Pod 运行在哪个命名空间中会很有帮助，如清单 8-36 所示。

```
microk8s kubectl get pods -A
shiva@wks01:~$ microk8s kubectl get pods -A
NAMESPACE     NAME                                       READY   STATUS    RESTARTS   AGE
kube-system   calico-node-dn5pc                          1/1     Running   0          78m
kube-system   coredns-7745f9f87f-5wfv8                   1/1     Running   0          78m
kube-system   calico-kube-controllers-6c99c8747f-2bblj   1/1     Running   0          78m
default       dep-webserver-7d7459d5d7-6m26d             1/1     Running   0          68m
default       mydeployment-55bb4df494-9w5mp              1/1     Running   0          56m
default       mynginx02                                  1/1     Running   0          118s
bu01          mynginx-different-namespace-01             1/1     Running   0          41s
shiva@wks01:~$
清单 8-36 显示 Pod 及关联命名空间的命令及输出
```

使用 `-A` 选项，你可以看到新增了一个名为 NAMESPACE 的列，它告诉我们 Pod `mynginx-different-namespace-01` 部署在命名空间 `bu01` 中。

为了以防万一，我们也创建一个正式的部署（deployment）；创建一个名为 `deployment-bu01.yaml` 的部署文件，内容如清单 8-37 所示。

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mydeployment
  namespace: bu01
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
      - image: local/mynginx:01
        name: name-nginx
        ports:
        - containerPort: 80
清单 8-37 部署文件 deployment-bu01.yaml 的内容
```

使用 `apply` 命令进行部署，如清单 8-38 所示。

```
microk8s kubectl apply -f deployment-bu01.yaml
shiva@wks01:~$ microk8s kubectl apply -f deployment-bu01.yaml
deployment.apps/mydeployment created
shiva@wks01:~$
清单 8-38 使用我们刚创建的部署文件来部署 Pod
```

使用 `get deployments -A` 命令确认部署成功，如清单 8-39 所示。

```
microk8s kubectl get deployments -A
shiva@wks01:~$ microk8s kubectl get deployments -A
NAMESPACE     NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   coredns                  1/1     1            1           93m
kube-system   calico-kube-controllers  1/1     1            1           93m
default       dep-webserver            1/1     1            1           83m
default       mydeployment             1/1     1            1           79m
bu01          mydeployment             1/1     1            1           75s
shiva@wks01:~$
清单 8-39 显示我们刚创建的部署的输出
```

我们可以看到 `mydeployment` 正在命名空间 `bu01` 中运行。

现在我们可以尝试删除这个命名空间，如清单 8-40 所示。

```
microk8s kubectl delete namespace bu01
microk8s kubectl get deployments -A
microk8s kubectl get pods -A
shiva@wks01:~$ microk8s kubectl delete namespace bu01
namespace "bu01" deleted
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get deployment -A
NAMESPACE     NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   coredns                  1/1     1            1           95m
kube-system   calico-kube-controllers  1/1     1            1           95m
default       dep-webserver            1/1     1            1           85m
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pods -A
NAMESPACE     NAME                                       READY   STATUS    RESTARTS   AGE
kube-system   calico-node-dn5pc                          1/1     Running   0          95m
kube-system   coredns-7745f9f87f-5wfv8                   1/1     Running   0          95m
kube-system   calico-kube-controllers-6c99c8747f-2bblj   1/1     Running   0          95m
default       dep-webserver-7d7459d5d7-6m26d             1/1     Running   0          84m
default       mynginx02                                  1/1     Running   0          18m
shiva@wks01:~$
清单 8-40 删除一个命名空间
```

请注意，部署和 Pod 在这个过程中都被销毁了。

**注意**  
请注意，你并没有收到任何关于你试图删除的命名空间中存在 Pod 和部署的警告。在发出 `delete` 命令之前，要**注意**命名空间内部正在运行什么。

你已经知道如何使用 `describe` 命令来描述一个 Kubernetes 资源：

```
microk8s kubectl describe /
```

例如，让我们详细列出我们的 `mydeployment`，如清单 8-41 所示。

```
microk8s kubectl describe deployment/dep-webserver
shiva@wks01:~$ microk8s kubectl describe deployment/dep-webserver
Name:                   dep-webserver
Namespace:              default
CreationTimestamp:      Mon, 28 Aug 2023 00:07:45 +0000
Labels:                 app=dep-webserver
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=dep-webserver
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=dep-webserver
  Containers:
   mynginx:
    Image:        local/mynginx:01
    Port:         
    Host Port:    
    Environment:  
    Mounts:       
  Volumes:        
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  
NewReplicaSet:   dep-webserver-7d7459d5d7 (1/1 replicas created)
Events:          
shiva@wks01:~$
清单 8-41 描述部署的命令及输出
```

你可以使用 `describe` 命令来描述各种类型的 Kubernetes 对象和资源，以获取关于它们的详细信息。



## Pods

### 在 Pod 内运行命令

Kubernetes 允许我们在容器内运行命令。我们使用以下命令格式来实现：

```
microk8s kubectl exec <pod 名称> -- <命令>
```

为了演示这一点，让我们在容器内运行一个简单的 `ps -efl` 命令，如清单 8-42 所示。

```
microk8s kubectl exec dep-webserver-7d7459d5d7-6m26d -- ps -efl
shiva@wks01:~$ microk8s kubectl exec dep-webserver-7d7459d5d7-6m26d -- ps -efl
F S UID          PID    PPID  C PRI  NI ADDR SZ WCHAN  STIME TTY          TIME CMD
4 S root           1       0  0  80   0 -  2558 sigsus 00:07 ?        00:00:00 nginx: master process /usr/sbin/nginx -g daemon off;
5 S www-data       7       1  0  80   0 -  2638 -      00:07 ?        00:00:00 nginx: worker process
5 S www-data       8       1  0  80   0 -  2638 -      00:07 ?        00:00:00 nginx: worker process
4 R root           9       0  0  80   0 -  1765 -      01:36 ?        00:00:00 ps -efl
shiva@wks01:~$
清单 8-42
在运行中的 Pod 内执行命令
```

我们刚刚执行了命令，就好像我们置身于容器内运行 `ps -efl` 命令一样。注意容器内只运行了工作负载进程——本例中是 `nginx`；与 Linux 虚拟机不同，这里没有其他典型的进程，例如 `initd`、`cups`、`dbus` 等。这就是容器的魅力所在——进程虚拟化。

你能在容器内执行任意 Linux 命令吗？简短的回答是：只要相应的二进制文件存在于容器内，就可以。让我们通过列出 `/usr/bin` 目录下的文件，来检查我们的容器是否包含 `/usr/bin/bash`，如清单 8-43 所示。

```
microk8s kubectl exec dep-webserver-7d7459d5d7-6m26d -- ls -l /usr/bin
shiva@wks01:~$ microk8s kubectl exec dep-webserver-7d7459d5d7-6m26d -- ls -l /usr/bin
total 23136
-rwxr-xr-x 1 root root     51632 Feb  7  2022 [
-rwxr-xr-x 1 root root     14712 Feb 21  2022 addpart

-rwxr-xr-x 1 root root     35328 Feb  7  2022 base32
-rwxr-xr-x 1 root root     35328 Feb  7  2022 base64
-rwxr-xr-x 1 root root     35328 Feb  7  2022 basename
-rwxr-xr-x 1 root root     47616 Feb  7  2022 basenc
-rwxr-xr-x 1 root root   1396520 Jan  6  2022 bash
-rwxr-xr-x 1 root root      6818 Jan  6  2022 bashbug

-rwxr-xr-x 1 root root      4577 Sep  5  2022 znew
shiva@wks01:~$
清单 8-43
在容器内部运行 ls 命令查找 /bin/bash
```

看起来 `bash` 存在于容器磁盘镜像中；让我们尝试启动它，如清单 8-44 所示。这与我们之前执行命令的方式相同，只是这次我们将在容器上获得一个交互式 Shell，如清单 8-44 所示。

```
microk8s kubectl exec dep-webserver-7d7459d5d7-6m26d -i -t -- /usr/bin/bash
shiva@wks01:~$ microk8s kubectl exec dep-webserver-7d7459d5d7-6m26d -i -t -- /usr/bin/bash
root@dep-webserver-7d7459d5d7-6m26d:/#
清单 8-44
在 Pod 上启动 Shell
```

搞定！我们现在拥有了容器内的交互式 Shell。我们能运行典型的 Linux 命令吗？让我们在交互式 Shell 中运行 `"hostname"` 命令，如清单 8-45 所示。

```
hostname
root@dep-webserver-7d7459d5d7-6m26d:/# hostname
dep-webserver-7d7459d5d7-6m26d
root@dep-webserver-7d7459d5d7-6m26d:/#
清单 8-45
显示 Pod 内 Shell 提示符的输出
```

我们刚刚运行了 `hostname` 命令；返回的主机名是 `dep-webserver-7d7459d5d7-6m26d`，它恰好也是这个 Pod 的名称。

让我们在 Pod 内再运行几个命令，纯粹是为了演示，如清单 8-46 所示。

```
uptime
netstat -tan
root@dep-webserver-7d7459d5d7-6m26d:/# uptime
01:40:13 up  2:50,  0 users,  load average: 0.67, 0.55, 0.53
root@dep-webserver-7d7459d5d7-6m26d:/# netstat -tan
bash: netstat: command not found
root@dep-webserver-7d7459d5d7-6m26d:/#
清单 8-46
在 Pod 内运行几个 Linux 命令

注意，有些命令如 `netstat` 在容器镜像中找不到。

### 专家建议

尽管你能够像在普通 Linux 系统上一样启动一个 bash，但除非是进行极端的故障排除，否则你不应该这样做。我们应该将容器视为**不可变**的基础设施，就好像你无法登录到系统一样——因为许多镜像的系统镜像中甚至没有 `bash`（或其他 Shell），唯一的进出途径是通过 Kubernetes 集群管理工具。这是最佳实践。不要落入将容器视为虚拟机的反模式中。

我们已经完成了对容器内可执行操作的检查；现在可以退出了。



#### Pod 日志

Kubernetes 提供了用于显示资源所记录信息的 `logs` 命令。这在故障排查期间非常有用。要从一个部署（deployment）获取日志，我们使用 `logs <类型>:<资源名称>` 命令，如清单 8-47 所示。

```
microk8s kubectl logs deployment/dep-webserver
shiva@wks01:~$ microk8s kubectl logs deployment/dep-webserver
shiva@wks01:~$ # 无日志条目可显示，因此输出为空
清单 8-47
显示 Pod 日志的命令和输出
```

当给定部署存在多个 Pod 时，Kubernetes 会告诉你它正在显示哪个 Pod 的日志，如上面的输出所示。要从特定 Pod 获取日志，我们可以直接对其进行寻址，如下所示：

```
microk8s kubectl logs dep-webserver-7d7459d5d7-6m26d
shiva@wks01:~$ microk8s kubectl logs dep-webserver-7d7459d5d7-6m26d
shiva@wks01:~$
##### 无日志条目可显示，因此输出为空
```

这里没什么特别的，因为部署是成功的。

让我们创建一个故障场景并观察日志。

回想一下，我们的容器镜像名称是 `local/mynginx:01`；现在让我们故意尝试运行一个使用错误镜像名称的 Pod，如清单 8-48 所示。

```
microk8s kubectl run this-pod-will-not-start --image=local/mynginx02:1.0
shiva@wks01:~$ microk8s kubectl run this-pod-will-not-start --image=local/mynginx02:1.0
pod/this-pod-will-not-start created
shiva@wks01:~$
清单 8-48
尝试使用错误的镜像名称启动 Pod
```

注意镜像名称中的拼写错误。尽管 Pod 已创建，但它找不到镜像，因此它会创建一些日志条目供我们检查。首先，我们获取 Pod 状态，如清单 8-49 所示。

```
microk8s kubectl get pods
shiva@wks01:~$ microk8s kubectl get pods
NAME                             READY   STATUS         RESTARTS   AGE
dep-webserver-7d7459d5d7-6m26d   1/1     Running        0          95m
mynginx02                        1/1     Running        0          29m
this-pod-will-not-start          0/1     ErrImagePull   0          30s
shiva@wks01:~$
清单 8-49
Pod 状态输出

```

正如预期的那样，Pod 的 `STATUS` 显示 `ErrImagePull` – 这意味着在尝试拉取将用于启动容器的镜像时，Pod 创建过程出错。

现在日志显示什么？让我们获取此部署的日志，如清单 8-50 所示。

```
microk8s kubectl logs this-pod-will-not-start
shiva@wks01:~$ microk8s kubectl logs this-pod-will-not-start
来自服务器的错误（错误请求）：Pod "this-pod-will-not-start" 中的容器 "this-pod-will-not-start" 正在等待启动：尝试拉取镜像失败
shiva@wks01:~$
清单 8-50
Pod 日志输出
```

描述更详细了一些，但我们之前已经知道了。这个例子说明了如何获取 Pod 日志以辅助日常操作以及故障排查。

让我们部署一个应用程序，它会生成一些正常的日志，有助于观察应用程序日志。

为此，我们将使用 GitHub 上的一个镜像；镜像名称是 `gitshiva/primeornot`。这是一个简单的 Java/Spring Boot 应用程序，运行在容器中并提供简单的 Web 服务。给定一个数字，它可以判断该数字是否为质数并输出结果。

让我们使用之前使用的 `kubectl run` 命令将此应用程序作为 Pod 启动到我们的集群中，如清单 8-51 所示。

```
microk8s kubectl run primeornot --image=gitshiva/primeornot --port 8080
microk8s kubectl get pods
shiva@wks01:~$ microk8s kubectl run primeornot --image=gitshiva/primeornot --port 8080
pod/primeornot created
shiva@wks01:~$ microk8s kubectl get pods
NAME                             READY   STATUS         RESTARTS   AGE
dep-webserver-7d7459d5d7-6m26d   1/1     Running        0          97m
mynginx02                        1/1     Running        0          31m
this-pod-will-not-start          0/1     ErrImagePull   0          113s
primeornot                       1/1     Running        0          8s
shiva@wks01:~$
清单 8-51
从公共容器镜像启动 Pod
```

镜像 `gitshiva/primeornot` 是作者的示例 Spring Boot 应用程序，它会显示一些错误。你也可以部署它，因为它是一个公开可用的镜像。

现在 Pod 已部署，让我们使用 `kubectl logs` 命令检查日志，如清单 8-52 所示。

```
microk8s kubectl logs primeornot
shiva@wks01:~$ microk8s kubectl logs primeornot
.   ____          _            __ _ _
/\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
\\/  ___)| |_)| | | | | || (_| |  ) ) ) )
'  |____| .__|_| |_|_| |_\__, | / / / /
=========|_|==============|___/=/_/_/_/
:: Spring Boot ::        (v2.2.6.RELEASE)
2023-08-28 01:45:03.495  INFO 7 --- [           main] us.subbu.Primeornot01Application         : Starting Primeornot01Application on primeornot with PID 7 (/tmp/primeornot01-0.0.1-SNAPSHOT.jar started by root in /)
2023-08-28 01:45:03.500  INFO 7 --- [           main] us.subbu.Primeornot01Application         : No active profile set, falling back to default profiles: default
2023-08-28 01:45:04.860  INFO 7 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2023-08-28 01:45:04.880  INFO 7 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2023-08-28 01:45:04.882  INFO 7 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.33]
2023-08-28 01:45:04.950  INFO 7 --- [           main] o.a.c.c.C.[Tomcat].[localhost].       : Initializing Spring embedded WebApplicationContext
2023-08-28 01:45:04.951  INFO 7 --- [           main] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 1363 ms
2023-08-28 01:45:05.228  INFO 7 --- [           main] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing ExecutorService 'applicationTaskExecutor'
2023-08-28 01:45:05.340  INFO 7 --- [           main] o.s.b.a.w.s.WelcomePageHandlerMapping    : Adding welcome page: class path resource [static/index.html]
2023-08-28 01:45:05.454  INFO 7 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2023-08-28 01:45:05.459  INFO 7 --- [           main] us.subbu.Primeornot01Application         : Started Primeornot01Application in 2.743 seconds (JVM running for 3.664)
shiva@wks01:~$
清单 8-52
Pod 日志输出
```

你可以看到此 Pod 内运行的容器的日志。除了其他信息外，它还显示 Spring Boot 应用程序已成功启动（最后一条消息）。

该 Spring Boot 应用程序是一个基于 RESTful API 的简单应用程序。输入一个数字，它返回该数字是否为质数。查询参数 URL 的格式为：

```
/determineprime?number=
```

但是我们需要在容器内部执行此操作，因为端口是容器内的 `:8080`，我们尚未将其暴露给外界。

幸好，我们有 `exec` 命令，所以首先让我们从容器的内部运行 `CURL` 命令，看看它是否能成功执行。我们可以这样做，如清单 8-53 所示。


```sh
microk8s kubectl exec primeornot -- curl -s localhost:8080/determineprime?number=111
shiva@wks01:~$ microk8s kubectl exec primeornot -- curl -s localhost:8080/determineprime?number=111
111 不是质数 shiva@wks01:~$
清单 8-53
访问 Pod 内运行的 Web 服务的命令及输出
```

这是符合预期的，因为已知 `111` 能被 `3` 整除，所以它不是质数。

我们再试另一个数字，并在容器内执行，如清单 8-54 所示，以生成更多日志条目。

```sh
microk8s kubectl exec primeornot -- curl -s localhost:8080/determineprime?number=73
shiva@wks01:~$ microk8s kubectl exec primeornot -- curl -s localhost:8080/determineprime?number=73
73 是质数 shiva@wks01:~$
清单 8-54
生成更多日志的命令
```

这也是符合预期的结果，因为 `73` 是质数。

现在来看日志，如清单 8-55 所示，我们来获取日志并检查。

```sh
microk8s kubectl logs primeornot
shiva@wks01:~$ microk8s kubectl logs primeornot
Started Primeornot01Application in 2.743 seconds (JVM running for 3.664)
2023-08-28 01:46:55.357  INFO 7 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2023-08-28 01:46:55.358  INFO 7 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2023-08-28 01:46:55.367  INFO 7 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 9 ms
收到请求..

2023-08-28 01:46:55.418  INFO 7 --- [nio-8080-exec-1] us.subbu.PrimeOrNot01                    : number to check for prime is: 111
111 不是质数
2023-08-28 01:46:55.427  INFO 7 --- [nio-8080-exec-1] us.subbu.PrimeOrNot01                    : We are about to return (in next line of code) 111 不是质数
收到请求..

2023-08-28 01:47:18.739  INFO 7 --- [nio-8080-exec-2] us.subbu.PrimeOrNot01                    : number to check for prime is: 73
73 是质数
2023-08-28 01:47:18.739  INFO 7 --- [nio-8080-exec-2] us.subbu.PrimeOrNot01                    : We are about to return (in next line of code) 73 是质数
shiva@wks01:~$
清单 8-55
查看 Pod 日志
```

可以看到，容器生成了更多日志，因为应用收到的每一个传入请求都被记录下来，随后通过 `logs` 命令即可查看。

能实时跟踪日志吗？当然可以！`--tail=<要显示的条目数>` 选项正好适用。`-1` 选项用于显示所有内容，如清单 8-56 所示。

```sh
microk8s kubectl logs --tail=10 primeornot
shiva@wks01:~$ microk8s kubectl logs --tail=10 primeornot
收到请求..

2023-08-28 01:46:55.418  INFO 7 --- [nio-8080-exec-1] us.subbu.PrimeOrNot01                    : number to check for prime is: 111
111 不是质数
2023-08-28 01:46:55.427  INFO 7 --- [nio-8080-exec-1] us.subbu.PrimeOrNot01                    : We are about to return (in next line of code) 111 不是质数
收到请求..

2023-08-28 01:47:18.739  INFO 7 --- [nio-8080-exec-2] us.subbu.PrimeOrNot01                    : number to check for prime is: 73
73 是质数
2023-08-28 01:47:18.739  INFO 7 --- [nio-8080-exec-2] us.subbu.PrimeOrNot01                    : We are about to return (in next line of code) 73 是质数
shiva@wks01:~$
清单 8-56
实时跟踪 Pod 日志
```

能否保持实时跟踪持续运行？当然可以！使用 `-f`（跟踪）选项，还可以与 `--tail` 选项结合使用，如清单 8-57 所示。

```sh
microk8s kubectl logs -f --tail=10 primeornot
shiva@wks01:~$ microk8s kubectl logs -f --tail=10 primeornot
收到请求..

2022-05-14 18:34:18.848  INFO 6 --- [nio-8080-exec-3] us.subbu.PrimeOrNot01                    : number to check for prime is: 77
77 不是质数
2022-05-14 18:34:18.855  INFO 6 --- [nio-8080-exec-3] us.subbu.PrimeOrNot01                    : We are about to return (in next line of code) 77 不是质数
收到请求..

2022-05-14 18:34:25.840  INFO 6 --- [nio-8080-exec-4] us.subbu.PrimeOrNot01                    : number to check for prime is: 73
73 是质数
2022-05-14 18:34:25.842  INFO 6 --- [nio-8080-exec-4] us.subbu.PrimeOrNot01                    : We are about to return (in next line of code) 73 是质数
清单 8-57
实时跟踪 Pod 日志并持续监控
```

注意，在一个窗口中，我们打开了日志跟踪（由于使用了 `-f` 选项，命令提示符未返回）。在另一个终端窗口中，运行 `microk8s kubectl exec primeornot -- curl -s localhost:8080/determineprime?number=1097`，然后观察 Pod 日志的更新情况。在排查 Pod 问题时，这是一个非常实用的排错工具。

#### 附加到容器进程

为了排错或调试，你也可以使用 `attach` 命令附加到容器内运行的主进程；这与 `logs` 命令略有不同，因为你直接连接到了容器内正在运行的进程。除非主进程是一个 Shell 或被编程为提供 Shell，否则通常只会进入附加状态，而不会出现常见的 Shell 提示符，例如清单 8-58 所示的例子。

```sh
microk8s kubectl attach primeornot
shiva@wks01:~$ microk8s kubectl attach primeornot
如果没有看到命令提示符，请尝试按回车键。
收到请求..

2022-05-14 18:45:12.286  INFO 6 --- [nio-8080-exec-8] us.subbu.PrimeOrNot01                    : number to check for prime is: 1096
1096 不是质数
2022-05-14 18:45:12.286  INFO 6 --- [nio-8080-exec-8] us.subbu.PrimeOrNot01                    : We are about to return (in next line of code) 1096 不是质数
清单 8-58
附加到一个正在运行的 Pod
```

执行 `attach` 命令后，我们已附加到容器，但因为没有 Shell 提示符，因为正在运行的主进程是 `nginx`，它没有被配置为向用户提供 Shell。在另一个窗口中，我们运行了清单 8-59 中的命令。

```sh
microk8s kubectl exec primeornot -- curl -s localhost:8080/determineprime?number=1096
清单 8-59
访问 Web 服务
```

Web 应用为该访问请求生成了日志，这些日志会显示在运行 `microk8s kubectl attach` 命令的窗口中。这就是为什么可能需要附加到容器的一个用例——调试。按 `CTRL+C` 退出附加状态。


#### 端口转发

之前，我们曾考虑暴露容器的 `:8080` 端口；但在执行端口转发（暴露）操作前，无法从我们的工作站访问该端口；因此，我们最终使用了 `exec` 命令作为替代方案。现在，让我们像之前做过的那样，继续将 Web 服务暴露到集群外部；首先，获取 Pod 的详细信息，如清单 8-60 所示。

```
microk8s kubectl describe pod primeornot
shiva@wks01:~$ microk8s kubectl describe pod primeornot01
Name:             primeornot01
Namespace:        default
Priority:         0

Image:          gitshiva/primeornot
Image ID:       docker.io/gitshiva/primeornot@sha256:1a67bfc989b98198c91823dec0ec24f25f1c8a7e78aa773a4a2e47afe240bd4b
Port:           8080/TCP
Host Port:      0/TCP
State:          Running
Started:      Mon, 28 Aug 2023 01:59:14 +0000

Normal  Started    72s   kubelet            Started container primeornot01
shiva@wks01:~$
清单 8-60
描述 Pod 的详细信息
```

我们注意到容器的端口 `8080` 是面向集群内部的。如果我们想将此端口映射到容器外部，以便容器外部的人可以访问此 Web 服务器/服务，该怎么办？

端口转发允许我们做到这一点，至少是临时性的，因为正规的配置应该是定义一个服务来导出该端口。

端口转发很简单；我们执行以下命令：

```
microk8s kubectl port-forward  :
```

在我们的案例中，该命令变为如清单 8-61 所示。

```
microk8s kubectl port-forward pod/primeornot :8080
shiva@wks01:~$ microk8s kubectl port-forward pod/primeornot :8080
Forwarding from 127.0.0.1:34651 -> 8080
Forwarding from [::1]:34651 -> 8080
Handling connection for 34651
清单 8-61
端口转发的命令与输出，用于暴露 Pod 提供的服务
```

Kubernetes 任意地在我们所在的工作站上选择了端口 `34651`，并将其映射到容器的 `8080` 端口。

我们可以在工作站的另一个窗口中，使用我们熟悉的 `curl` 命令来确认这一点，如清单 8-62 所示。

```
curl -s localhost:34651/determineprime?number=3753
shiva@wks01:~$ curl -s localhost:34651/determineprime?number=3753
3753 is NOT primeshiva@wks01:~$
清单 8-62
通过 Kubernetes 服务端口访问 Web 服务

```

请注意，我们没有使用 `exec` 命令；相反，我们仅通过端口 `34651` 上的 `localhost` 就访问到了我们的服务，这正是 Kubernetes 之前分配给我们的端口。

## 本章小结

在本章中，我们学习了如何调查我们正在使用的 K8S 集群、它的端点、上下文，如何切换上下文，以及如何处理节点和命名空间。我们还学习了如何获取 Pod 的日志信息，如何在运行中的 Pod 内部执行命令并附加到它，以及如何利用端口转发技术来访问 Pod 提供的服务。

## 动手实践

使用本章中的命令，调查你自己的 K8S 集群。你在任何云提供商那里碰巧有一个测试集群吗？请随意调查并了解它们。

另一个任务可以是安装并运行流行的 *2048* 游戏。这里有一个公开的容器镜像：[`https://github.com/bin2bin-applications/2048-game/pkgs/container/2048-game`](https://github.com/bin2bin-applications/2048-game/pkgs/container/2048-game) – 进行部署，检查容器和日志，然后附加到并检查该 Pod。

脚注 1

