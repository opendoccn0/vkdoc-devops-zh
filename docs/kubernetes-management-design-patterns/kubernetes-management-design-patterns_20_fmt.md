# 14. 配置日志记录

日志记录是收集和存储由系统（即 Kubernetes 集群）的不同组件以及集群上运行的应用程序生成的日志消息的过程。

## 问题

与日志记录相关的问题之一是划分生成日志消息的组件和应用程序。另一个问题是将日志记录与组件/应用程序解耦。在 Kubernetes 应用程序中，生成日志的组件是 Pod 中的容器。

## 解决方案

容器在 Docker 引擎上隔离运行，它是一种对象，借此可以运用单容器管理模式来追踪容器中运行的应用程序，包括针对特定应用的日志记录。同样地，Pod 是一个会生成自身日志消息的对象，复制控制器和 Service 也是如此。

在 Brendan Burns 和 David Oppenheimer 近期发表的论文《基于容器的分布式系统设计模式》（`https://www.usenix.org/node/196347`）中，引入了一种称为边车模式（Sidecar Pattern）的单节点多容器应用设计模式。利用此模式，一个主容器（例如生成 Web 服务器日志的容器）可以与一个“日志保存”边车容器配对，如图 14-1 所示，该边车容器从本地磁盘文件系统收集 Web 服务器的日志，并将其流式传输到集群存储系统。边车容器之所以可行，是因为同一台机器上的容器能够共享本地磁盘卷。

![A436976_1_En_14_Fig1_HTML.gif](img/A436976_1_En_14_Fig1_HTML.gif)

图 14-1. 用于日志记录的边车容器

另一种称为适配器模式（Adapter Pattern）的单节点多容器应用模式，可用于创建一个适配器容器（图 14-2），从而为节点上运行相同或不同应用的多个容器（或 Pod）提供统一的日志聚合接口。

![A436976_1_En_14_Fig2_HTML.gif](img/A436976_1_En_14_Fig2_HTML.gif)

图 14-2. 列出 Kubernetes 节点

使用专门用于日志记录的容器实现关注点分离，这是一种模块化设计原则。

## 概述

默认情况下，`apiserver` 和 `kubelet` 等 Kubernetes 组件使用 `glog` 日志库。对于集群级日志记录，有多种可用选项，其中两种如下：

*   记录到 Google Cloud Logging

*   记录到 Elasticsearch 和 Kibana

在本章中，我们将讨论如何获取单个 Pod/容器的日志，以及如何使用 Elasticsearch 和 Kibana 进行集群级日志记录。使用 Elasticsearch 和 Kibana 进行集群级日志记录的步骤如下：

1.  启动 Elasticsearch。

2.  启动一个需要收集日志的复制控制器。

3.  启动 Fluentd 和 Elasticsearch 来收集日志。

4.  启动 Kibana 来查看日志。

本章涵盖以下主题：

*   设置环境

*   获取默认日志记录器生成的日志

*   Docker 日志文件

*   使用 Elasticsearch 和 Kibana 进行集群级日志记录

*   启动 Elasticsearch

*   启动复制控制器

*   启动 Fluentd 和 Elasticsearch 来收集日志

*   启动 Kibana

## 设置环境

使用基于 CoreOS 的 AWS CloudFormation 创建一个 Kubernetes 集群。使用 `kubectl get nodes` 列出节点。控制器节点和工作节点应被列出；我们使用的是一个单控制器、三工作节点的集群，如图 14-3 所示。

![A436976_1_En_14_Fig3_HTML.jpg](img/A436976_1_En_14_Fig3_HTML.jpg)

图 14-3. 列出 Kubernetes 节点

## 获取默认日志记录器生成的日志

运行中的 Pod 生成的日志可以通过 `kubectl logs <POD>` 命令获取。如果一个 Pod 有多个容器，则可以使用 `kubectl logs <POD> <container>` 命令获取特定容器的日志。Kubernetes 会执行日志轮换，`kubectl logs` 仅能获取到最新的日志。

首先，创建一个示例 Pod 以便从中获取日志。使用以下清单创建一个 Pod 定义文件 `counter-pod.yaml`；该 Pod 使用计数器生成消息。

```
apiVersion: v1
kind: Pod
metadata:
name: counter
spec:
containers:
-
args:
- bash
- "-c"
- "for ((i = 0; ; i++)); do echo \"$i: $(date)\"; sleep 1; done"
image: "ubuntu:14.04"
name: count
```

Pod 定义文件在 `vi` 编辑器中如图 14-4 所示。

![A436976_1_En_14_Fig4_HTML.jpg](img/A436976_1_En_14_Fig4_HTML.jpg)

图 14-4. 计数器 Pod 定义文件

根据 Pod 定义文件创建 Pod：

```
./kubectl create -f  counter-pod.yaml
```

`counter` Pod 已生成。列出 Pod。获取 `counter` Pod 的日志：

```
./kubectl logs counter
```

日志列出如图 14-5 所示。

![A436976_1_En_14_Fig5_HTML.jpg](img/A436976_1_En_14_Fig5_HTML.jpg)

图 14-5. 创建计数器 Pod 并获取 Pod 日志

## Docker 日志文件

默认情况下，Docker 容器的日志文件目录位于 `/var/lib/docker/containers` 目录下。切换到 `/var/lib/docker/containers` 目录并列出文件和目录。每个 Docker 容器都有一个对应的日志目录，如图 14-6 所示。

![A436976_1_En_14_Fig6_HTML.jpg](img/A436976_1_En_14_Fig6_HTML.jpg)

图 14-6. Docker 容器日志目录

要访问容器目录，我们需要使用 `chmod +x` 设置权限，如图 14-7 所示。然后切换到此容器目录。

![A436976_1_En_14_Fig7_HTML.jpg](img/A436976_1_En_14_Fig7_HTML.jpg)

图 14-7. 设置 Docker 容器日志目录的权限

列出容器目录中的文件，如图 14-8 所示。`containerid-json.log` 文件是容器生成的日志文件。

![A436976_1_En_14_Fig8_HTML.jpg](img/A436976_1_En_14_Fig8_HTML.jpg)

图 14-8. 列出 Docker 容器的日志文件

在 `vi` 编辑器中打开 `-json.log` 文件。JSON 格式的日志应如图 14-9 所示。

![A436976_1_En_14_Fig9_HTML.jpg](img/A436976_1_En_14_Fig9_HTML.jpg)

图 14-9. JSON 格式的 Docker 容器日志

系统组件的日志位于 `/var/log` 目录，如图 14-10 所示。

![A436976_1_En_14_Fig10_HTML.jpg](img/A436976_1_En_14_Fig10_HTML.jpg)

图 14-10. 系统组件日志

## 使用 Elasticsearch 和 Kibana 进行集群级日志记录

集群级日志记录会收集容器中运行应用程序的标准输出和标准错误日志。为了聚合容器内运行应用程序的日志文件，可以使用 Fluentd 聚合器。在本节中，我们将配置并使用 Fluentd、Elasticsearch 和 Kibana 进行集群级日志记录。Fluentd 是一个用于统一日志层的开源数据收集器。统一日志意味着 Fluentd 将数据源与后端系统解耦。本例中的数据源将是 Kubernetes 集群中生成的日志，后端将是 Elasticsearch。Elasticsearch 是一个为云环境设计、基于 Lucene 构建的开源分布式、高可用、面向文档的 RESTful 搜索引擎。Kibana 是用于 Elasticsearch 的开源分析和搜索仪表板，可通过 Web 浏览器访问。集群级日志记录的三个组件如图 14-11 所示。

![A436976_1_En_14_Fig11_HTML.jpg](img/A436976_1_En_14_Fig11_HTML.jpg)

图 14-11. 集群级日志记录组件

要配置日志记录，请使用以下步骤：

1.  启动 MySQL 复制控制器和 Pod。

2.  启动 Elasticsearch 服务。

3.  启动 Fluentd。

4.  启动 Kibana。

5.  在 Kibana 中访问日志。

以下各节将详细讨论前述每个步骤。

### 启动副本控制器

为了在 Pod 中生成一些应用日志，我们将启动一个示例副本控制器。为基于 `mysql` Docker 镜像的容器创建一个 RC 定义文件。该 RC 将在 `kube-system` 命名空间中创建。

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    app: mysqlapp
  name: mysql-rc
  namespace: kube-system
spec:
  replicas: 3
  selector:
    app: mysqlapp
  template:
    metadata:
      labels:
        app: mysqlapp
    spec:
      containers:
        -
          env:
            -
              name: MYSQL_ROOT_PASSWORD
              value: mysql
          image: mysql
          name: mysql
          ports:
            -
              containerPort: 3306
```

RC 定义文件如图 14-12 所示，显示在 `vi` 编辑器中。

![A436976_1_En_14_Fig12_HTML.jpg](img/A436976_1_En_14_Fig12_HTML.jpg)

图 14-12. 副本控制器定义文件

使用定义文件通过 `kubectl create` 创建 RC：

```bash
./kubectl create -f  mysql-rc.yaml
```

列出 RC：

```bash
./kubectl get rc --namespace=kube-system
```

`mysql-rc` RC 应被列出，如图 14-13 所示。

![A436976_1_En_14_Fig13_HTML.jpg](img/A436976_1_En_14_Fig13_HTML.jpg)

图 14-13. 在 `kube-system` 命名空间中创建并列出副本控制器

列出 `kube-system` 命名空间中的 Pod，`mysql` Pod 应被列出，如图 14-14 所示。

![A436976_1_En_14_Fig14_HTML.jpg](img/A436976_1_En_14_Fig14_HTML.jpg)

图 14-14. 列出 `kube-system` 命名空间中的 Pod

### 启动 Elasticsearch

在本节中，我们将使用 Docker 镜像 `gcr.io/google_containers/elasticsearch:1.9` 为 Elasticsearch 创建一个副本控制器和服务。创建一个 RC 定义文件 `es-controller.yaml`，并将以下清单复制到其中。

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    k8s-app: elasticsearch-logging
    kubernetes.io/cluster-service: "true"
    version: v1
  name: elasticsearch-logging-v1
  namespace: kube-system
spec:
  replicas: 2
  selector:
    k8s-app: elasticsearch-logging
    version: v1
  template:
    metadata:
      labels:
        k8s-app: elasticsearch-logging
        kubernetes.io/cluster-service: "true"
        version: v1
    spec:
      containers:
        -
          image: "gcr.io/google_containers/elasticsearch:1.9"
          name: elasticsearch-logging
          ports:
            -
              containerPort: 9200
              name: db
              protocol: TCP
            -
              containerPort: 9300
              name: transport
              protocol: TCP
          resources:
            limits:
              cpu: "0.1"
            requests:
              cpu: "0.1"
          volumeMounts:
            -
              mountPath: /data
              name: es-persistent-storage
      volumes:
        -
          emptyDir: {}
          name: es-persistent-storage
```

使用定义文件创建 RC：

```bash
./kubectl create -f  es-controller.yaml
```

为 Elasticsearch RC 创建一个服务定义文件 `es-service.yaml`。在端口 9200 上暴露该服务。选择器标签应与 Pod 中的标签匹配。

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    k8s-app: elasticsearch-logging
    kubernetes.io/cluster-service: "true"
    kubernetes.io/name: Elasticsearch
  name: elasticsearch-logging
  namespace: kube-system
spec:
  ports:
    -
      port: 9200
      protocol: TCP
      targetPort: db
  selector:
    k8s-app: elasticsearch-logging
```

从定义文件创建服务：

```bash
./kubectl create -f  es-service.yaml
```

Elasticsearch 的 RC、Pod 和服务在 `kube-system` 命名空间中创建，可以列出并描述，如图 14-15 所示。

![A436976_1_En_14_Fig15_HTML.jpg](img/A436976_1_En_14_Fig15_HTML.jpg)

图 14-15. 为 Elasticsearch 创建 RC 和服务

描述 Elasticsearch 服务以列出服务端点，如图 14-16 所示。

![A436976_1_En_14_Fig16_HTML.jpg](img/A436976_1_En_14_Fig16_HTML.jpg)

图 14-16. 描述 Elasticsearch 服务

调用服务端点以调用 Elasticsearch 服务，如图 14-17 所示。

![A436976_1_En_14_Fig17_HTML.jpg](img/A436976_1_En_14_Fig17_HTML.jpg)

图 14-17. 对 Elasticsearch 服务进行调用测试

`kubectl cluster info` 应将 Elasticsearch 列为正在运行，如图 14-18 所示。

![A436976_1_En_14_Fig18_HTML.jpg](img/A436976_1_En_14_Fig18_HTML.jpg)

图 14-18. 在 Kubernetes 集群信息中，Elasticsearch 服务被列为正在运行

### 启动 Fluentd 收集日志

在启动了数据源（Kubernetes 集群应用程序）和后端数据库（Elasticsearch）之后，接下来我们将启动两者之间的统一层 Fluentd。为 Fluentd 创建一个 Pod 定义文件 `fluentd-es.yaml`，并将以下清单复制到定义文件中。Pod 的容器中使用了 Docker 镜像 `fabric8/fluentd-kubernetes:v1.9`。同时指定了要连接的 Elasticsearch 端点 URL 和端口。Pod 从主机路径挂载了系统日志目录 `/var/log` 和 Docker 容器目录 `/var/lib/docker/containers`。使用了类型为 `hostPath` 的卷。也可以挂载不同的日志目录。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fluentd-elasticsearch
spec:
  containers:
    -
      env:
        -
          name: ELASTICSEARCH_HOST
          value: "10.2.15.2"
        -
          name: ELASTICSEARCH_PORT
          value: "9200"
      image: "fabric8/fluentd-kubernetes:v1.9"
      name: fluentd-elasticsearch
      resources:
        limits:
          cpu: "0.1"
      securityContext:
        privileged: true
      volumeMounts:
        -
          mountPath: /var/log
          name: varlog
        -
          mountPath: /var/lib/docker/containers
          name: varlibdockercontainers
          readOnly: true
  volumes:
    -
      hostPath:
        path: /var/log
      name: varlog
    -
      hostPath:
        path: /var/lib/docker/containers
      name: varlibdockercontainers
```

Pod 定义文件如图 14-19 所示，显示在 `vi` 编辑器中。

![A436976_1_En_14_Fig19_HTML.jpg](img/A436976_1_En_14_Fig19_HTML.jpg)

图 14-19. `fluentd` 的 Pod 定义文件

为 Fluentd 创建 Pod：

```bash
./kubectl create -f  fluentd-es.yaml
```

Pod 在 `kube-system` 命名空间中创建，如图 14-20 所示。

![A436976_1_En_14_Fig20_HTML.jpg](img/A436976_1_En_14_Fig20_HTML.jpg)

图 14-20. 创建并列出 fluentd 的 Pod

#### 启动 Kibana

接下来，我们将启动 Kibana 来查看日志。创建一个 RC 定义文件 `kibana-rc.yaml`，并将以下内容复制到该文件中。Kibana 的容器镜像为 `gcr.io/google_containers/kibana:1.3`，并且需要指定 Elasticsearch 的 URL。

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
labels:
k8s-app: kibana-logging
kubernetes.io/cluster-service: "true"
version: v1
name: kibana-logging-v1
namespace: kube-system
spec:
replicas: 1
selector:
k8s-app: kibana-logging
version: v1
template:
metadata:
labels:
k8s-app: kibana-logging
kubernetes.io/cluster-service: "true"
version: v1
spec:
containers:
-
env:
-
name: ELASTICSEARCH_URL
value: "http://10.2.15.2:9200"
image: "gcr.io/google_containers/kibana:1.3"
name: kibana-logging
ports:
-
containerPort: 5601
name: ui
protocol: TCP
resources:
limits:
cpu: "0.1"
requests:
cpu: "0.1"
```

RC 定义文件在 `vi` 编辑器中如图 14-21 所示。

![A436976_1_En_14_Fig21_HTML.jpg](img/A436976_1_En_14_Fig21_HTML.jpg)

图 14-21. Kibana 的复制控制器定义文件

为该 RC 创建一个服务定义文件 `kibana-service.yaml`，并将以下内容复制到该文件中。Kibana 服务暴露在 5601 端口。

```yaml
apiVersion: v1
kind: Service
metadata:
labels:
k8s-app: elasticsearch-logging
kubernetes.io/cluster-service: "true"
kubernetes.io/name: Kibana
name: kibana-logging
namespace: kube-system
spec:
ports:
-
port: 5601
protocol: TCP
selector:
k8s-app: kibana-logging
```

`vi` 编辑器中的服务定义文件如图 14-22 所示。

![A436976_1_En_14_Fig22_HTML.jpg](img/A436976_1_En_14_Fig22_HTML.jpg)

图 14-22. Kibana 的服务定义文件

为 Kibana 创建 RC：

```bash
./kubectl create -f  kibana-rc.yaml
```

同时，创建 Kibana 服务：

```bash
./kubectl create -f  kibana-service.yaml
```

Kibana RC 和服务创建完成，如图 14-23 所示。列出位于 `kube-system` 命名空间中的 RC 和服务。

![A436976_1_En_14_Fig23_HTML.jpg](img/A436976_1_En_14_Fig23_HTML.jpg)

图 14-23. 创建并列出 Kibana 的 RC 和服务

描述服务以获取服务端点，即 `10.2.15.4:5601`，如图 14-24 所示。

![A436976_1_En_14_Fig24_HTML.jpg](img/A436976_1_En_14_Fig24_HTML.jpg)

图 14-24. 描述 Kibana 日志记录服务

要从 Web 浏览器访问 Kibana Dashboard，需要从本地机器设置端口转发。首先，我们需要复制 CoreOS Kubernetes 控制器实例的密钥对，以便能够通过 SSH 连接到控制器实例来设置端口转发：

```bash
scp -i docker.pem ec2-user@ec2-54-208-177-36.compute-1.amazonaws.com:~/kubernetes-coreos.pem ~/kubernetes-coreos.pem
ssh -i kubernetes-coreos.pem -f -nNT -L 5601:10.2.15.4:5601:5601 core@ec2-52-207-33-106.compute-1.amazonaws.com
```

端口转发已设置。

在本地机器的浏览器中使用 URL `http://localhost:5601` 访问 Kibana Dashboard。Kibana Dashboard 启动成功，如图 14-25 所示。

![A436976_1_En_14_Fig25_HTML.jpg](img/A436976_1_En_14_Fig25_HTML.jpg)

图 14-25. Kibana Dashboard

关于 Kibana 的使用，请参考 Kibana 文档。可以配置索引模式用于搜索，如图 14-26 所示。

![A436976_1_En_14_Fig26_HTML.jpg](img/A436976_1_En_14_Fig26_HTML.jpg)

图 14-26. 配置索引模式

通过 Fluentd 从 Kubernetes 集群收集的日志以及 Fluentd 自身生成的日志消息显示如图 14-27 所示。

![A436976_1_En_14_Fig27_HTML.jpg](img/A436976_1_En_14_Fig27_HTML.jpg)

图 14-27. 在 Kibana 中显示日志消息

可以从“热门字段”(Popular Fields)列表中导航字段，如图 14-28 所示。

![A436976_1_En_14_Fig28_HTML.jpg](img/A436976_1_En_14_Fig28_HTML.jpg)

图 14-28. 索引中的热门字段

除了 Elasticsearch 服务外，Kubernetes 集群信息中还应列出 Kibana，如图 14-29 所示。

![A436976_1_En_14_Fig29_HTML.jpg](img/A436976_1_En_14_Fig29_HTML.jpg)

图 14-29. Kibana 显示为运行中

MySQL、Elasticsearch、Fluentd 和 Kibana 的 Pods 均列在 `kube-system` 命名空间中，如图 14-30 所示。

![A436976_1_En_14_Fig30_HTML.jpg](img/A436976_1_En_14_Fig30_HTML.jpg)

图 14-30. MySQL、Elasticsearch、Fluentd 和 Kibana 的 Pods

### 总结

本章介绍了日志记录，包括默认的日志记录器和 Docker 日志文件。随后，我们演示了如何使用集群级日志记录，通过 Elasticsearch、Fluentd 和 Kibana 收集和监控日志。下一章我们将讨论如何使用 OpenShift 实现高可用主节点。