# 八、Azure Kubernetes 服务的 Helm 图

部署在 Kubernetes 上的应用通常由多个部分组成。一种常见的做法是将多个组件组合成一个单独的 *yaml* 文件，该文件将使用带有`-f`开关的`kubectl apply`提交给集群。跨多个环境部署同一个应用也很常见，无论这些环境是独立的 Kubernetes 集群还是同一个集群中的不同名称空间。跨多个环境使用单个 *yaml* 文件和`kubectl`进行应用部署的方法有几个缺点。Helm 的创建就是为了解决这些缺点。

在本章中，我们将探索 Helm 的用例，以及它如何增强 Kubernetes 上的应用部署体验。我们将在开发和生产场景中回顾在 AKS 集群上安装 Helm 客户端和 Tiller 的过程。然后，我们将深入 Helm 图表的结构——Helm 中应用部署的基本构造。最后，我们将经历在 AKS 中部署和更新 Helm 图版本的过程。在本章结束时，您将对 Helm 有一个坚实的理解，以及它如何与 AKS 一起使用来简化和增强应用部署过程。

## Helm 概述

Helm 是一个开源项目，由云本地计算基金会与微软、谷歌、Bitnami 等合作维护。Helm 的主要目标是帮助管理基于 Kubernetes 的应用，包括这些应用的定义、安装和升级。一个有用的方式认为 Helm 是 Kubernetes 的一个包经理。与 `apt`、`yum` 或 `Chocolatey` 一样，Helm 也有包含可以本地复制和安装的包的存储库——本地意思是 Kubernetes。它还可以处理这些应用的升级和删除。

Helm 用于管理 Kubernetes 应用的基本结构是 Helm *图表*。该图表以标准化的格式定义了组成应用的组件，这些组件可以在源代码控制中共享和存储。当图表与配置信息结合并部署在 Kubernetes 集群上时，它被称为*版本*。

### 用例

Helm 旨在简化 Kubernetes 上的应用管理。在这方面，Helm 简化了几个主要用例。Kubernetes 应用往往由多种资源和组件组成。Helm charts 通过以声明的方式描述组件和依赖关系，帮助您管理这些应用的复杂性。

应用不是静态部署，而是定期更新。Kubernetes 上的更新过程可能会很棘手。Helm 提供了更简单的更新体验，将应用的修订和更新作为一个整体来管理，而不是作为其组成部分。新版本的图表可以包括验证测试、发布过程的定制挂钩，以及一个简单的回滚过程(如果最新的图表有问题的话)。

开发人员试图遵循“不要重复自己”的枯燥原则。Helm 将这一概念扩展到 Kubernetes 应用的部署。掌 Helm 图表可以引用其他图表以获得相关性，例如，单个 web 前端图表可以在一个环境中的多个应用中重复使用。图表的共享可以在公共或私有的存储库中进行，在 Azure Container Registry 的情况下，图表可以存储在与图表所使用的容器相同的注册表中。

### 优于 Kubectl

`Kubectl`是管理 Kubernetes 的首选 CLI 工具，Helm 并不打算在所有活动中取代`kubectl`。事实上，`kubectl`通常与 Helm CLI 配合使用，用于故障排除、调查和跟踪集群中的应用部署。`kubectl`和`helm`都与 Kubernetes API 交互来完成他们的工作。Helm 的优势是可以使用为 Helm 编写的模板，它有几个更高级别的命令，抽象出多个`kubectl`命令。例如，当使用`helm install`部署应用时，Helm 软件直接与 Kubernetes API 交互，并以一种需要多个`kubectl`命令的方式协调集群上的资源部署。

### 关键组件

为了简化 Kubernetes 应用的管理，Helm 提供了几个组成安装的关键组件。

### 注意

Helm 当前的主要版本是版本 2。Helm 的第 3 版正处于开发的 alpha 阶段，包含了 Helm 构建方式的几个大的变化。特别是，Tiller 组件将在版本 3 中被删除。为了本章的目的，我们将专门讨论版本 2。

#### Helm 客户端

Helm 客户端是用 Go 编写的二进制文件，运行在用户的本地机器上或某种 CI/CD 平台上。在那方面，它相当于`kubectl`。客户端可以安装在多种操作系统上，包括 Windows、MacOS 和 Linux。最新版本的 Helm 客户端二进制文件总是可以在 Helm GitHub 发布页面上找到( [`https://github.com/helm/helm/releases`](https://github.com/helm/helm/releases) )。要在本地安装客户端，您可以使用 Chocolately for Windows、Homebrew for Mac 或 Snap for 某些 Linux 发行版。清单 8-1 展示了一个用 Chocolately 在 Windows 机器上安装 Helm 客户端的例子。

```
#Install the client
$  choco install kubernetes-helm -y

Chocolatey v0.10.3
Installing the following packages:
kubernetes-helm
By installing you accept licenses for the packages.
...
The install of kubernetes-helm was successful.
  Software installed to 'C:\ProgramData\chocolatey\lib\kubernetes-helm\tools'

#Check the client version after installation
$  helm version

Client: &version.Version{SemVer:"v2.14.2", GitCommit:"a8b13cc5ab6a7dbef0a58f5061bcc7c0c61598e7", GitTreeState:"clean"}

Listing 8-1Installing the Helm client on a Windows machine
```

由于我们还没有配置到 Kubernetes 集群的连接，服务器版本将返回一个错误。

#### Helm 柄

Tiller 是 Helm 的服务器端组件，它接收 Helm 客户端发出的命令，并通过 Kubernetes API 在集群上执行这些命令。Tiller 组件通常部署在 Kubernetes 集群上，它将在那里部署应用，尽管这不是完全必要的。也可以在 Kubernetes 集群之外运行 Tiller 组件。Helm 杆部件主要负责四件事情:

1.  监听来自 Helm 客户端的请求

2.  将图表和配置信息部署为版本

3.  在发布的整个生命周期中跟踪发布

4.  从集群中升级或删除版本

Tiller 可以使用带有 RBAC 规则的服务帐户运行，这些规则定义了 Tiller 可以访问哪些名称空间。Tiller 将有能力在 Kubernetes 集群上创建和销毁应用；因此，使用角色来限制 Tiller 实例可以采取的操作是有意义的。在生产环境中，或者实际上在任何非开发环境中，Tiller 应该使用一个具有适当限制的服务帐户来控制它可以在集群中管理哪些资源。

当 Tiller 安装在集群上时，它会创建一个集群内 gRPC 端点，默认情况下该端点未经身份验证。基本上，这意味着集群中的任何进程都可以向 Tiller 端点发出命令，并执行这些命令。对于开发集群来说，这可能是可以接受的。所有其他群集环境都应该努力使用 TLS 来保护 Tiller 端点上的身份验证。当 TLS 与 Tiller 一起启用时，与 Tiller 端点的所有通信都通过可信根证书颁发机构颁发的 TLS 证书进行相互身份验证。

#### Helm 库

Helm 使用的图表可以存储在存储库中。存储库可以是私有的，也可以是公共的。Helm 项目在他们的 GitHub 网站( [`https://github.com/helm/charts`](https://github.com/helm/charts) )上维护着一个官方的公共图表库。这是一个很好的起点来寻找普通应用的官方版本的掌 Helm 图，例如 *Wordpress* 、 *FluentD* 和 *Jenkins* 。

图表存储库只是一个 web 服务器，带有一个`index.yaml`文件，该文件列出了存储在存储库中的所有图表，以及关于每个图表的一些信息。建立一个 Helm 知识库超出了本书的范围，但是这个过程相对简单，可以使用 *ChartMuseum* 、 *GitHub Pages* 或者一个简单的 web 服务器来完成。

Azure Container Registry 也能够存储 Helm 图。本章后面将给出一个使用 ACR 存储 Helm 角图的例子。

### 云原生应用捆绑包

云原生应用捆绑包(CNAB)是由微软和 Docker 创建的一个开源项目，用于处理应用的打包，这些应用不仅仅利用容器和 Kubernetes 进行部署。例如，一个三层 web 应用可以使用 Azure CosmosDB 提供数据库服务，使用 AKS 提供应用和 web 层，使用 Azure 函数进行业务逻辑处理。CNAB 捆绑包将能够部署和管理所有这些组件。Helm 只关注部署在 Kubernetes 环境中的应用组件。虽然形势仍在变化，CNAB 和赫尔姆完成了两个不同的，相关的目标。

## 安装 AKS 上的 Helm

正如在 Helm 组件一节中提到的，安装 Helm 有两个基本组件。Helm 客户端运行在本地工作站上，Tiller 服务器端组件运行在 Kubernetes 集群上。要设置 Helm 使用 AKS，需要满足几个要求。

### 要求

Azure Kubernetes 集群部署时默认启用了 RBAC。要让 Tiller 组件在集群上与 RBAC 一起正常工作，需要创建一个服务帐户并将其与集群角色相关联。对于非开发环境，启用 TLS 也是最佳实践。在接下来的两节中，我们将介绍设置服务帐户和提供必要证书的过程，以便在 Tiller 和 Helm 客户端之间启用 TLS 身份验证。

### RBAC 和服务帐户

Kubernetes 中基于角色的访问控制包括几个不同的组件。*角色*定义了一组动作，被分配的实体可以对集群中的资源执行这些动作。集群有内置的角色，如*集群管理*、*管理*、*编辑*和*查看*。角色可以是两种类型之一，`Role`是特定于名称空间的，`ClusterRole`是集群范围的。通过使用`RoleBinding`或`ClusterRoleBinding`类型，可以将角色分配给服务帐户、用户和组。在清单 8-2 中，我们定义了一个用于 Tiller 的服务帐户。

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tiller
  namespace: kube-system

Listing 8-2Definition for a Tiller service account
```

创建服务帐户后，可以为其分配角色。在清单 8-3 中，我们将使用`ClusterRoleBinding`类型将 *tiller* 服务帐户与内置的`ClusterRole` *cluster-admin* 关联起来。

```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: tiller
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: tiller
    namespace: kube-system

Listing 8-3Binding the cluster-admin role to the Tiller service account
```

根据环境的需求，还可以创建一个定制的`Role`并使用`RoleBinding`将其绑定到一个特定的名称空间，Tiller 将被允许在该名称空间中部署资源。出于我们的目的，Tiller 将被允许跨集群中的所有名称空间部署资源。在清单 8-4 中，这两个配置都已经保存到文件`helm-rbac.yaml,`中，并且`kubectl apply`正在将要配置 Tiller 的 AKS 集群上运行。

```
$  kubectl apply -f helm-rbac.yml

serviceaccount "tiller" created
clusterrolebinding.rbac.authorization.k8s.io "tiller" created

Listing 8-4Binding the cluster-admin role to the Tiller service account
```

Tiller 的服务帐户现在可用，并绑定到*集群管理*角色。

### TLS 注意事项

部署完整的公钥基础设施(PKI)超出了本书的范围。事实上，整本书都是关于这个话题的。如果您的组织已经建立了内部 PKI，那么利用它是有意义的。在下面的例子中，我们将使用`openssl`来创建证书。这里有三个证书:根证书颁发机构、tiller 证书和 helm 客户端证书。tiller 和 helm 客户端证书将由根 CA 证书批准和签名，Tiller 和 Helm 将被配置为信任根 CA 证书。由于他们都信任根 CA，他们将信任由根 CA 签署的证书，这意味着 Tiller 和 Helm 将信任彼此的证书是有效的。

清单 8-5 中的所有命令将在当前工作目录中创建证书和密钥。

```
#First we must create the root CA.

#Big thanks to this article: https://medium.com/google-cloud/install-secure-helm-in-gke-254d520061f7
$SUBJECT = "/C=US/ST=Pennsylvania/L=Springfield/O=IAKS, Inc./OU=IT/CN=iaks.sh"

#Create a CA key
openssl genrsa -out ca.key.pem 4096

#Creata a CA certificate
openssl req -key ca.key.pem -new -x509 -days 7300 -sha256 -out ca.cert.pem -extensions v3_ca -subj $SUBJECT

#Then we need to create the certificate request for the Tiller certificate and process it.

#Create a key for the tiller cert
openssl genrsa -out tiller.key.pem 4096

#Create a new certificate request
openssl req -new -sha256 -key tiller.key.pem -out tiller.csr.pem -subj $SUBJECT

#Create the certificate from the request
openssl x509 -req -days 365 -CA ca.cert.pem -CAkey ca.key.pem -CAcreateserial -in tiller.csr.pem -out tiller.cert.pem

#Finally, we need to create the certificate request for the Helm client certificate and process it.

#Create a key for the helm client
openssl genrsa -out helm.key.pem 4096

#Create a new certificate request
openssl req -new -sha256 -key helm.key.pem -out helm.csr.pem -subj $SUBJECT

#Create the certificate from the request
openssl x509 -req -days 365 -CA ca.cert.pem -CAkey ca.key.pem -CAcreateserial -in helm.csr.pem -out helm.cert.pem

Listing 8-5Creating TLS certificates for Tiller and Helm communication
```

现在我们有了所有必需的证书和它们匹配的私钥。在当前目录中，我们应该看到清单 8-6 中的文件。

```
Mode             LastWriteTime         Length Name
----             -------------         ------ ----
-a----     7/16/2019   1:39 PM           2070 ca.cert.pem
-a----     7/16/2019   1:39 PM           3298 ca.key.pem
-a----     7/16/2019   1:40 PM             18 ca.srl
-a----     7/16/2019   1:40 PM           1946 helm.cert.pem
-a----     7/16/2019   1:40 PM           1736 helm.csr.pem
-a----     7/16/2019   1:40 PM           3298 helm.key.pem
-a----     7/16/2019   1:40 PM           1946 tiller.cert.pem
-a----     7/16/2019   1:40 PM           1736 tiller.csr.pem
-a----     7/16/2019   1:39 PM           3294 tiller.key.pem
```

Listing 8-6 Directory listing of TLS certificates and private keys

将使用 Helm 客户端进行连接的每个用户都应该获得他们自己的证书，包括在 CI/CD 流水线中运行的任何自动化帐户。在生产场景中，证书的颁发将通过证书颁发机构来处理。虽然可以使用第三方证书颁发机构，但在这种情况下，内部 CA 更有意义。Kubernetes 集群可能会使用内部名称，并由内部用户访问。没有必要花钱购买可信第三方的证书。

### init 头盔

一旦 Tiller 安装的先决条件得到满足，下一步就是运行命令`helm init`来初始化集群。在开发环境中，只需使用命令暗示的所有默认值运行`helm init`就足够了。因为我们将使用服务帐户和证书，所以我们需要给`helm init`命令添加参数。

清单 8-7 中的命令使用`tiller`服务帐户，并安装 tiller 私钥、证书和根 CA 证书。此外，Tiller 的证书信息默认保存在`ConfigMap`中。由于信息的敏感性，最佳实践是覆盖默认设置，而使用一个`Secret`类型的资源来保存数据。

```
$ helm init /
  --override 'spec.template.spec.containers[0].command={/tiller,--storage=secret}' /
  --tiller-tls /
  --tiller-tls-cert ".\tiller.cert.pem" /
  --tiller-tls-key ".\tiller.key.pem" /
  --tiller-tls-verify /
  --tls-ca-cert ".\ca.cert.pem" /
  --service-account tiller
```

Listing 8-7 Initializing Tiller on the AKS cluster

蒂勒是作为一个部署安装在 Kubernetes。默认情况下，它在一个副本集中运行一个 pod，并包含一个与`ClusterIP`相关联的服务。pod 和服务都在清单 8-8 中进行了描述。

```
$ kubectl describe pod tiller-deploy-6656966795-7sxqx --namespace kube-system

Name:               tiller-deploy-6656966795-7sxqx
Namespace:          kube-system
Priority:           0
PriorityClassName:  <none>
Node:               aks-agentpool-28083664-0/10.240.0.4
Start Time:         Tue, 16 Jul 2019 14:01:20 -0400
Labels:             app=helm
                    name=tiller
                    pod-template-hash=6656966795
Annotations:        <none>
Status:             Running
IP:                 10.244.0.8
Controlled By:      ReplicaSet/tiller-deploy-6656966795
Containers:
  tiller:
    Container ID:  docker://fd05f519da5911b07e0d2aa476b0c9661fe3181ee63a043ca5188eb675bbb64b
    Image:         gcr.io/kubernetes-helm/tiller:v2.14.2
    Image ID:      docker-pullable://gcr.io/kubernetes-helm/tiller@sha256:be79aff05025bd736f027eaf4a1b2716ac1e09b88e0e9493c962642519f19d9c
    Ports:         44134/TCP, 44135/TCP
    Host Ports:    0/TCP, 0/TCP
    Command:
      /tiller
       --storage=secret
    State:          Running
      Started:      Tue, 16 Jul 2019 14:01:32 -0400
    Ready:          True
    Restart Count:  0
    Liveness:       http-get http://:44135/liveness delay=1s timeout=1s period=10s #success=1 #failure=3
    Readiness:      http-get http://:44135/readiness delay=1s timeout=1s period=10s #success=1 #failure=3
    Environment:
      TILLER_NAMESPACE:    kube-system
      TILLER_HISTORY_MAX:  0
      TILLER_TLS_VERIFY:   1
      TILLER_TLS_ENABLE:   1
      TILLER_TLS_CERTS:    /etc/certs
    Mounts:
      /etc/certs from tiller-certs (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from tiller-token-2dbcn (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             True
  ContainersReady   True
  PodScheduled      True
Volumes:
  tiller-certs:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  tiller-secret
    Optional:    false
  tiller-token-2dbcn:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  tiller-token-2dbcn
    Optional:    false
QoS Class:       BestEffort
Node-Selectors:  <none>

$ kubectl describe svc tiller-deploy --namespace kube-system

Name:              tiller-deploy
Namespace:         kube-system
Labels:            app=helm
                   name=tiller
Annotations:       <none>
Selector:          app=helm,name=tiller
Type:              ClusterIP
IP:                10.0.84.117
Port:              tiller  44134/TCP
TargetPort:        tiller/TCP
Endpoints:         10.244.0.8:44134
Session Affinity:  None
Events:            <none>

Listing 8-8 Tiller pod and service details
```

运行初始化后，可以通过运行清单 8-9 中的命令来测试从 Helm 客户端到 Tiller 的连接。

```
$ helm version --tls --tls-ca-cert ca.cert.pem \
  --tls-cert helm.cert.pem --tls-key helm.key.pem

Client: &version.Version{SemVer:"v2.14.2", GitCommit:"a8b13cc5ab6a7dbef0a58f5061bcc7c0c61598e7", GitTreeState:"clean"}
Server: &version.Version{SemVer:"v2.14.2", GitCommit:"a8b13cc5ab6a7dbef0a58f5061bcc7c0c61598e7", GitTreeState:"clean"}

Listing 8-9 Testing helm client connectivity to Tiller
```

在该命令中，我们指定我们想要使用 TLS，并且还传递了 CA 证书、`helm`客户端证书和`helm`客户端密钥。显然，我们不想在每次运行`helm`命令时都指定这些选项。当使用`--tls`标志时，`helm`客户端将在用户主目录的`.helm`目录中查找 TLS 文件。清单 8-10 中的命令会将文件复制到正确的路径，并提供`helm`客户端所需的文件名。

```
copy ca.cert.pem "~\.helm\ca.pem"
copy helm.cert.pem "~\.helm\cert.pem"
copy helm.key.pem "~\.helm\key.pem"

Listing 8-10 Copying the helm TLS certs and keys to the .helm directory
```

复制这些文件后，只需在运行`helm`客户端命令时指定`--tls`。如果命令中没有设置`--tls`标志，那么`helm`客户端将会无限期挂起。

Helm 柄服务启动并运行，准备接受 Helm 柄命令。现在是时候构建一个图表提交给 Tiller 了。

## 头盔图表

Helm 图表是 Helm 用来部署应用的基本结构。该图表与配置设置相结合，并提交给 Tiller。Tiller 将把图表和设置合成到一个版本中，并在 Kubernetes 集群上提供该版本。图表是文件和目录的明确集合。有些文件和目录是必需的，比如`Chart.yaml`文件。根据图表，其他文件和目录是可选的。

在本章的剩余部分，我们将引用一个名为`iaks`的现有图表，该图表部署了一个投票应用，它具有 node.js 前端和 redis 后端。

### 图表内容

清单 8-11 显示了 Helm 图表的标准文件和文件夹结构。所需文件以**粗体**显示。

```
ChartName (parent directory)

Listing 8-11 Standard chart file and folder structure
```

*   `Chart.yaml` :包含关于图表的信息

*   许可证:图表的人类可读许可证

*   `README.md`:人类可读的降价文件

*   `requirements.yaml`:图表依赖列表

*   `values.yaml` :图表的默认配置值

*   图表:该图表所依赖的图表目录

*   模板:模板目录

*   `templates/NOTES.txt`:带有用法说明的可读文件

虽然*图表*和*模板*目录不是必需的，但它们是保留给 Helm 使用的。添加到图表中的任何其他文件都将包括在内，但不一定有任何特殊意义。

清单 8-12 显示了 **iaks** 图表的结构。

```
C:.
│   .helmignore
│   Chart.yaml
│   values.yaml
│
└───templates
        NOTES.txt
        vote-back-deployment.yaml
        vote-back-service.yaml
        vote-front-deployment.yaml
        vote-front-service.yaml

Listing 8-12iaks chart structure
```

#### 图表. yaml

`Chart.yaml`文件定义了 Helm 将用来解释图表的值。列表 8-13 包含潜在的文件条目，所需条目以**粗体**显示。

*   **apiVersion** :现在总是设置为 v1

*   **名称**:图表的名称

*   **版本**:该图表的 SemVer 2 版本

*   kubeversion:永远范围相容于 kubeversion

*   描述:描述图表及其目的的单句话

*   关键词:关键词列表

*   主页:项目主页 URL

*   来源:项目的源代码 URL

*   维护者:项目维护者的列表

*   引擎:模板引擎的名称(默认为 gotpl)

*   icon: SVG or PNG 影像网址

*   appVersion:应用的版本号

*   已弃用:布尔值，指示图表是否已弃用

*   tillerVersion:兼容 Tiller 版本的永久范围

```
file entries

Listing 8-13Chart.yaml
```

清单 8-14 显示了 **iaks** 图表的`Chart.yaml`文件的内容。

```
apiVersion: v1
appVersion: "1.0"
description: A Helm chart for deploying the IAKS Voting App
name: iaks
version: 0.1.0

Listing 8-14iaks Chart.yaml contents
```

请注意，`appVersion`和`version`条目并不相同。图表的版本可能会改变，但应用的版本不会改变。

#### 价值观. yaml

`values.yaml`文件定义了项目中图表和模板使用的默认设置。所有图表和模板都可以访问顶层`values.yaml`文件中定义的设置。也可以在模板和图表子目录中提供`values.yaml`文件。在部署图表时，可以通过提供一个额外的带有值的 *yaml* 文件或者使用`--set`标志并在命令行提供设置来覆盖`Values.yaml`文件中定义的设置。

模板和图表将通过使用名称空间样式引用符号来引用在`values.yaml`中定义的设置。名称空间以代表名称空间顶部的`.`开始，然后其他字符串向下钻取文件中的值。例如，`values.yaml` 文件可能有一个类似于清单 8-15 中的条目。

```
  image:
    repository: iaks/azure-voting-app
    tag: v1-alpine

Listing 8-15Example values.yaml snippet
```

模板将通过使用符号`.Values.image.tag`来引用标签。

除了文件或命令行提供的值之外，图表和模板还可以访问预定义的值。这些包括关于版本、图表和文件的信息。Helm 文档中提供了预定义值的详尽列表。

清单 8-16 显示了 **iaks** 图表的`values.yaml`文件的内容。

```
# Default values for iaks.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

voteBack:
  replicaCount: 1
  appName: azure-vote-back
  image:
    repository: redis
    tag: 5.0.5
    pullPolicy: IfNotPresent
    ports:
      name: redis
      port: 6379
  service:
    port: 6379

voteFront:
  replicaCount: 1
  appName: azure-vote-front
  image:
    repository: iaks/azure-voting-app
    tag: v1-alpine
    pullPolicy: IfNotPresent
    ports:
      name: http
      port: 80
  vote1Value: "Chocolate"
  vote2Value: "Peanut Butter"
  title: "IAKS Voting App"
  service:
    type: LoadBalancer
    port: 80
    targetPort: http
    name: http

Listing 8-16iaks values.yaml contents
```

#### 许可证

`LICENSE`文件是以纯文本格式编写的，旨在展示图表中安装的应用所包含的软件许可证。Helm 客户端不读取许可证。如果用户选择使用图表，它就在那里供用户解析和默认。

**iaks** 图表没有许可证文件。

#### README.md

`README.md`是用 markdown 写的，旨在帮助用户正确使用图表。至少，它应该描述图表的作用、运行图表的先决条件、包含在`values.yaml`文件中的设置以及默认设置。本文档中还应包含部署图表的任何其他有用信息。如果图表在某些存储库上发布，将显示`README`文件。

如果有一些快速入门说明需要在部署后显示给用户，它们可以包含在*模板*目录下的`NOTES.txt`文件中。`NOTES.txt`文件将被评估为模板，然后显示在命令行上。

清单 8-17 显示了从 **iaks** 图表`README.md`中截取的文本。

```
# IAKS Voting App

Example application for the Helm chapter of the Introducing Azure Kubernetes Service book.

## Install Chart

To install the IAKS Chart into your Kubernetes cluster :

Clone the chart down to your local file system.

```bash

helm install --namespace "iaks" --name "iaksv1" ./iaks

```
...

Listing 8-17iaks README.md contents
```

#### 需求. yaml

正在定义的图表可能使用其他图表作为其部署的一部分。这些图表可以手动复制到*图表*目录并保存在那里。对于需要严格控制依赖图表的版本和内容的团队来说，将它们直接复制到*图表*目录中可能是有意义的。但是，这使得图表是静态的，需要手动更新。

当运行`helm dependency update`命令时，包含在`requirements.yaml`文件中的图表被动态提取。由此产生的图表以压缩图表的形式存储在*图表*目录中。在 `requirements.yaml` 文件中，每个图表都在依赖关系中列出，如清单 8-18 所示。

```
dependencies:
  - name: chart_name
    version: 1.2.3
    repository:  http://mycharts.com/charts

Listing 8-18Example requirements.yaml entry
```

当新版本可用时，可以在依赖关系中更新版本号，并再次运行`helm dependency update`命令。这将提取图表的新版本，并将其存储在*图表*目录中。

有几个附加的可选字段可以添加到依赖项列表中。这些可选字段用于更高级的部署情况，您可能在初次尝试使用 Helm 时不需要它们。

如果一个应用需要同一图表的多个副本，或者同一图表的不同版本，可以包括的`alias`字段。`alias`字段将改变下载图表的名称以匹配别名值。

`condition`字段指定了顶层父`values.yaml`中的`yaml`实体的逗号分隔列表，每个实体解析为一个布尔值。将该值设置为`false`将阻止图表作为依赖项包含在图表中。

`tags`字段是与图表相关联的标签列表。在顶层父值中，可以使用标签和一个布尔值来启用或禁用每个`tag`。如果某个依赖图表的任何`tag`被启用，它将被包括在依赖关系中。

`iaks`图表没有`requirements.yaml`文件。

#### 图表目录

`charts`目录将包含要作为父图表的依赖项包含的图表。正如`Requirements.yaml`一节中提到的，图表可以通过手动复制文件来填充，或者通过使用`requirements.yaml`文件来动态填充。包含在`charts`目录中的图表可以是未打包的图表，也可以是图表档案。如果使用归档文件，每个图表应该是它自己单独的文件；如果图表被解压缩，每个图表应该是它自己的目录。

`iaks`图表不使用任何其他图表作为依赖项。

#### 模板目录

`templates`目录包含 Helm 图模板。当 Helm 为一个版本渲染图表时，它会评估包含在`templates`文件夹中的所有文件。模板文件的大部分功能都使用 Go 模板语言。Helm 还借用了 Sprig 库中的一些函数，包括一些 Helm 特有的特殊函数。

`templates`目录中的文件用于在 yaml 中创建可行的 Kubernetes 定义文件。模板语言用于操作文件内容，动态生成有效的 yaml 文件，合并由`values.yaml`文件提供的值或由用户在运行`helm install`时提供的值。

`iaks`图表有前端和后端部署和服务的模板，以及一个`NOTES.txt`。我们将在处理模板函数的部分更详细地检查这些文件。

### 图表存储库

Helm 处理存储在存储库中的图表。helm 客户端有一个命令子集，用于处理本地存储的图表和远程存储库。让我们从查看默认安装的 Helm 中可用的图表库列表开始，如清单 8-19 所示。

```
$ helm repo list
NAME            URL
stable          https://kubernetes-charts.storage.googleapis.com
local           http://127.0.0.1:8879/charts
incubator       http://storage.googleapis.com/kubernetes-charts-incubator

Listing 8-19Listing of Helm repositories
```

如你所见，Helm 从官方 Helm 库的`stable`和`incubator`图表开始。它还创建了一个监听端口 8879 的本地存储库。默认情况下，`local`存储库没有图表。我们可以通过运行清单 8-20 中的命令来确认这一点。

```
$ helm search /local
No results found

Listing 8-20Contents of the local repository
```

对清单 8-21 中所示的`stable`库运行相同的命令会产生大约 278 个图表！

```
$ helm search stable/
NAME                                    CHART VERSION   APP VERSION                     DESCRIPTION
stable/acs-engine-autoscaler            2.2.2           2.1.1                           DEPRECATED Scales worker nodes within agent pools
stable/aerospike                        0.2.7           v4.5.0.5                        A Helm chart for Aerospike in Kubernetes
stable/airflow                          2.8.2           1.10.2                          Airflow is a platform to programmatically author, schedul...

Listing 8-21Contents of the stable repository
```

图表列表缓存在本地。要更新存储库的内容，可以执行命令`helm repo update`。将图表打包并推送到存储库的过程将在本章的后面介绍。

### 部署流程

将 Helm chart 部署为 Kubernetes 集群上的运行应用是通过命令`helm install`执行的。install 命令允许以附加 yaml 文件的形式或使用命令中的`--set`标志提交值。运行时提交的值中的设置与图表中的`values.yaml`文件合并，生成一个更新的`values.yaml`文件，其中包含将在安装过程中使用的最终配置数据。

例如，假设`helm install -f myvalues.yaml ./mychart`正在运行。图表中已有的`values.yaml`文件的内容如清单 8-22 所示。

```
voteBack:
  replicaCount: 1
  appName: azure-vote-back
  image:
    repository: redis
    tag: 5.0.5
    pullPolicy: IfNotPresent
    ports:
      name: redis
      port: 6379

Listing 8-22values.yaml file with default configuration
```

`myvalues.yaml`文件的内容如清单 8-23 所示。

```
voteBack:
  replicaCount: 2
  label: mylabel

Listing 8-23Contents of myvalues.yaml
```

这两个文件将合并在一起，`myvalues.yaml`文件的内容优先于`values.yaml`文件的内容。清单 8-24 有结果文件的内容。

```
voteBack:
  replicaCount: 2
  label: mylabel
  appName: azure-vote-back
  image:
    repository: redis
    tag: 5.0.5
    pullPolicy: IfNotPresent
    ports:
      name: redis
      port: 6379

Listing 8-24Contents of the new values.yaml file
```

Tiller 接受图表和值，并创建一组有效的 Kubernetes 定义，这些定义通过 Kubernetes API 提交给集群。按照 Helm 的说法，提交的部署被称为`release`。

Helm 版本包含几条描述版本的信息，包括以下内容:

*   `AppVersion`: 基于`Chart.yaml`中`AppVersion`设置的版本号

*   `Chart`: `Chart.yaml`中附加版本号的图表名称

*   `Name`: 安装时给版本起的名字

*   `Namespace`: 安装该版本的名称空间

*   `Revision`: 第一次安装时从 1 开始，每次执行更新或回滚时递增

*   `Status`: 版本的当前状态，通常为已经完成安装的版本部署

*   `Updated`: 最后一次版本的某些方面发生变化

可以通过运行`helm list`或缩短版本`helm ls`来检索当前的发布列表。默认情况下，该命令只显示状态为`DEPLOYED`的版本。可以添加标志`--all`来查看任何状态的所有发布。

可以使用以下命令之一更新 Helm 版本:

*   `helm delete`: 从集群中删除发布，并将发布状态更改为已删除

*   `helm upgrade`: 用提交的值升级当前版本

*   `helm rollback`: 将当前版本恢复为提交的修订号

### 创建 Helm 图

有许多优秀的图表已经可以作为创建自己的 Helm 图的起点。Helm 还包括从预定义模板开始绘制图表的工具。

#### 掌 Helm 创建

Helm 使为新图表设置文件和目录结构变得简单。`helm create`命令将在指定的路径下创建一个新的目录，并在该目录下创建几个 Helm 图的必需和可选文件。命令`helm create iaks-chart`将创建一个名为`iaks-chart`的新 Helm 图。

该命令在当前路径中创建一个名为`iaks-chart`的目录，并用清单 8-25 中所示的文件和目录填充它。

```
C:.
│   .helmignore
│   Chart.yaml
│   values.yaml
│
├───charts
└───templates
    │   deployment.yaml
    │   ingress.yaml
    │   NOTES.txt
    │   service.yaml
    │   _helpers.tpl
    │
    └───tests
            test-connection.yaml

Listing 8-25 Contents of the new iaks-chart Helm chart
```

这些文件包含一个基本的 *nginx* 应用，包括一个入口控制器，一个用于 *nginx* pod 的服务，以及一个 *nginx* pod 的部署。它还包括一个测试来验证 *nginx* 应用的部署是否成功。

#### 模板功能

Helm 图表中的模板结合使用了 Go 模板语言函数、Sprig 函数和 Helm 中的自定义函数。这些函数获取模板文件的内容和安装期间提交的值，并呈现出有效的 Kubernetes 定义。

Go 模板语言是一个高级主题，超出了本章的范围，但是这里有一些入门的指导。

*   模板文件中应该由模板引擎评估的任何值都将以双花括号 `{{ }}` 开始和结束。

*   `values.yaml` 文件中的值使用命名空间路径表示法引用，例如 `.Values.dockerTag`。

*   Helm 有一本关于模板开发入门的入门书。你可以在这个链接了解更多（[`https://helm.sh/docs/chart_template_guide/#getting-started-with-a-chart-template`](https://helm.sh/docs/chart_template_guide/%2523getting-started-with-a-chart-template)）。

看一个例子将有助于说明模板语言是如何使用的。清单 8-26 显示了 **iaks** 图表中 `vote-back-service.yaml` 文件的内容。

```
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.voteBack.appName }}
spec:
  ports:
    - port: {{ .Values.voteBack.service.port }}
  selector:
    app: {{ .Values.voteBack.appName }}

Listing 8-26 Contents of the new vote-back-service.yaml file
```

`{{ }}` 调用模板引擎来评估双花括号中的内容。在清单中，`metadata.name` 正在评估表达式 `.Values.voteBack.appName`。指的是发布提交的 `values.yaml` 文件中的设置。该设置的默认设置是 *azure-vote-back*，因此模板引擎将呈现文件的这一部分，如清单 8-27 所示。

```
metadata:
  name: azure-vote-back

Listing 8-27 Rendered value for metadata.name
```

可以将函数添加到流水线中的评估中，以操作该值。例如，假设名称需要全部小写。清单 8-28 展示了如何通过流水线将值传递给 `lower` 来操作文本。

```
metadata:
  name: {{ .Values.voteBack.appName | lower }}

Listing 8-28 Using the lower function on a value
```

这是一个使用模板函数的简单例子。根据应用的需要，更复杂的评估是可能的。

#### 图表测试

Helm 不知道图表中定义的应用应该做什么。如果发布的所有组件都创建成功，那么 Helm 认为发布是成功的。图表测试为用户提供了一种验证应用组件功能是否正常的方法。它们也可以在自动化环境中使用，以验证流水线中的发布。

图表测试是驻留在 *templates* 目录中的模板文件，或者更常见的是驻留在 *templates* 目录中的 *tests* 子目录中。每个测试都是一个 *pod* 定义。pod 应该运行一些操作，然后以一个值退出，`0` 被认为是成功，任何其他值被认为是失败。pod 定义可以是单个 *yaml* 文件的一部分，也可以分成多个 *yaml* 文件，每个测试一个。

Helm 有两个指示测试是否成功的测试挂钩，`test-success` 和 `test-failure`。这些钩子被添加到吊舱的注释中，如清单 8-29 所示。

```
metadata:
  annotations:
  "helm.sh/hook": test-success

Listing 8-29 Helm test hooks
```

注释向 Helm 表明这些 pod 定义是测试，而不是应用的一部分。通过使用要测试的发布名称运行 `helm test` 来调用测试。

#### 打包图表

一旦图表可供使用，就可以打包并上传到图表存储库中。打包图表会创建该图表的版本化存档。图表的内容被压缩成一个 tgz 文件。可以通过使用 `helm package` 命令并将该命令指向包含图表的目录来打包图表。

清单 8-30 显示了包装 **iaks** 图表的过程。

```
$ helm package .\iaks\
Successfully packaged chart and saved it to: C:\gh\Introducing-Azure-Kubernetes-Service\Helm\aks\iaks-0.1.0.tgz

Listing 8-30 Packaging the iaks chart
```

文件的名称是图表名称和图表版本的组合。这两个值都可以在 `Chart.yaml` 文件中找到。

将图表存档上传到存储库的过程将取决于存储库的类型。上传图表时，必须更新存储库的 `index.yaml` 文件，以便将它包含在存储库搜索和列表中。Azure Container Registry (ACR) 可以托管打包的 Helm 图表。第一步是登录到一个现有的 ACR 存储库，并将其添加为 Helm 的存储库，如清单 8-31 所示。

```
$ az acr login --name iaks0
$ az acr helm repo add
"iaks0" has been added to your repositories

$ helm repo list
NAME            URL
stable          https://kubernetes-charts.storage.googleapis.com
local           http://127.0.0.1:8879/charts
incubator       http://storage.googleapis.com/kubernetes-charts-incubator
iaks0           https://iaks0.azurecr.io/helm/v1/repo

Listing 8-31 Adding the ACR repo to Helm
```

一旦存储库被添加到 Helm 中，将图表存档推送到 ACR 存储库就很简单了，如清单 8-32 所示。然后，必须更新存储库的本地索引，以便它将显示在搜索结果中。

```
$ az acr helm push .\iaks-0.1.0.tgz
{
  "saved": true
}

$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Skip local chart repository
...Successfully got an update from the "incubator" chart repository
...Successfully got an update from the "iaks0" chart repository
...Successfully got an update from the "stable" chart repository
Update Complete.

$ helm search iaks0
NAME            CHART VERSION   APP VERSION     DESCRIPTION
iaks0/iaks      0.1.0           1.0             A Helm chart for deploying the IAKS Voting App

Listing 8-32 Pushing a package to the ACR repo
```

图表存档现在可供任何其他具有访问权限的用户通过 ACR 存储库使用。

### 部署 Helm 图

使用`helm install`命令展开 Helm 图。该命令将获取图表、默认值和命令中提交的值，并将它们发送给 Tiller。Tiller 会将它们合成为一个版本，并在 Kubernetes 集群上实例化该版本。

## Helm 安装

清单 8-33 显示了在 aks 集群的*默认*名称空间中安装`iaks`图表的过程。

```
$ helm install --tls --name iaksv1 ./iaks
NAME:   iaksv1
LAST DEPLOYED: Wed Jul 17 11:40:30 2019
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/Pod(related)
NAME                              READY  STATUS             RESTARTS  AGE
azure-vote-back-78d97d47df-2hjbr  0/1    ContainerCreating  0         0s
azure-vote-front-948444d79-m2ms2  0/1    ContainerCreating  0         0s

==> v1/Service
NAME              TYPE          CLUSTER-IP    EXTERNAL-IP  PORT(S)       AGE
azure-vote-back   ClusterIP     10.0.40.25    <none>       6379/TCP      1s
azure-vote-front  LoadBalancer  10.0.212.114  <pending>    80:30829/TCP  0s

==> v1beta1/Deployment
NAME              READY  UP-TO-DATE  AVAILABLE  AGE
azure-vote-back   0/1    1           0          0s
azure-vote-front  0/1    1           0          0s

NOTES:
1\. Get the application URL by running these commands:
     NOTE: It may take a few minutes for the LoadBalancer IP to be available.
           You can watch the status of by running 'kubectl get --namespace default svc -w azure-vote-front'
  export SERVICE_IP=$(kubectl get svc --namespace default azure-vote-front -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
  echo http://$SERVICE_IP:80

Listing 8-33Installing the iaks chart
```

安装过程显示正在创建的资源，并打印出`templates`文件夹中呈现的`NOTES.txt`文件。`NOTES.txt`文件由模板引擎评估，可以为应用的开始提供简单的指导。

图 8-1 显示了负载均衡器的外部 IP 完成配置后可用的网页。

![img/484429_1_En_8_Fig1_HTML.jpg](img/484429_1_En_8_Fig1_HTML.jpg)

图 8-1

投票应用网页

## 掌 Helm 状态

命令`helm status`将获得一个发布的当前状态。清单 8-34 显示了`iaksv1`版本的当前状态。

```
$ helm status --tls iaksv1
LAST DEPLOYED: Wed Jul 17 11:40:30 2019
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/Pod(related)
NAME                              READY  STATUS   RESTARTS  AGE
azure-vote-back-78d97d47df-2hjbr  1/1    Running  0         4m36s
azure-vote-front-948444d79-m2ms2  1/1    Running  0         4m36s

==> v1/Service
NAME              TYPE          CLUSTER-IP    EXTERNAL-IP   PORT(S)       AGE
azure-vote-back   ClusterIP     10.0.40.25    <none>        6379/TCP      4m37s
azure-vote-front  LoadBalancer  10.0.212.114  40.85.173.41  80:30829/TCP  4m36s

==> v1beta1/Deployment
NAME              READY  UP-TO-DATE  AVAILABLE  AGE
azure-vote-back   1/1    1           1          4m36s
azure-vote-front  1/1    1           1          4m36s

NOTES:
1\. Get the application URL by running these commands:
     NOTE: It may take a few minutes for the LoadBalancer IP to be available.
           You can watch the status of by running 'kubectl get --namespace default svc -w azure-vote-front'
  export SERVICE_IP=$(kubectl get svc --namespace default azure-vote-front -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
  echo http://$SERVICE_IP:80

Listing 8-34Status of the iaksv1 release
```

该状态提供了与初始安装基本相同的信息，包括`NOTES.txt`部分。

### 更新版本

在版本的生命周期中，可能需要更新图表、应用或设置。命令`helm upgrade`用于执行这样的更新。清单 8-35 显示了用投票按钮的新值更新`iaksv1`版本的过程。

```
$ helm upgrade --tls --set voteFront.vote1Value=Cats,voteFront.vote2Value=Dogs iaksv1 ./iaks
Release "iaksv1" has been upgraded.
LAST DEPLOYED: Wed Jul 17 11:50:14 2019

Listing 8-35Upgrade of the iaksv1 release
```

为简洁起见，输出被截断。通过运行清单 8-36 中的`helm ls`，我们可以检索发布的状态，并看到修订号已经增加。

```
$ helm ls --tls iaksv1
NAME    REVISION        UPDATED                         STATUS          CHART           APP VERSION   NAMESPACE
iaksv1  2               Wed Jul 17 11:50:14 2019        DEPLOYED        iaks-0.1.0      1.0           default

Listing 8-36Listing of the iaksv1 release
```

查看图 8-2 中更新的网页，显示按钮的更新内容。

![img/484429_1_En_8_Fig2_HTML.jpg](img/484429_1_En_8_Fig2_HTML.jpg)

图 8-2

投票应用网页已更新

也可以通过使用`helm rollback`命令回滚到先前版本。清单 8-37 显示了回滚一个发布的输出。

```
$ helm rollback --tls iaksv1 1
Rollback was a success.

$ helm ls --tls iaksv1

NAME    REVISION        UPDATED                         STATUS          CHART           APP VERSION   NAMESPACE
iaksv1  3               Wed Jul 17 11:54:45 2019        DEPLOYED        iaks-0.1.0      1.0           default

Listing 8-37Rollback of the iaksv1 release
```

通过查看版本的修订号，我们可以看到修订现在是在`3`而不是`1`。无论版本是升级还是回滚，版本号都会随着版本的改变而增加。

再次查看图 8-3 中的网站，我们可以看到投票按钮已经恢复到之前的值。

![img/484429_1_En_8_Fig3_HTML.jpg](img/484429_1_En_8_Fig3_HTML.jpg)

图 8-3

投票应用网页回滚

### 删除版本

在每个版本的生命周期中都有一个不再需要它的时候。删除发布的命令是`helm delete`。清单 8-38 显示了删除 iaksv1 的输出。

```
$ helm delete --tls iaksv1
release "iaksv1" deleted

Listing 8-38Delete of the iaksv1 release
```

Kubernetes 集群中的资源将被移除，但是发布版并没有完全消失。清单 8-39 显示了所有的版本，包括被删除的版本。

```
$ helm ls --tls --all
NAME    REVISION        UPDATED                         STATUS      CHART           APP VERSION     NAMESPACE
iaksv1  3               Wed Jul 17 11:54:45 2019        DELETED     iaks-0.1.0      1.0             default

Listing 8-39Listing of all releases
```

可以使用`helm rollback`来撤销从 Kubernetes 集群中删除发布。

### 注意

Helm 不会从删除的版本中恢复确切的 pod 和卷。Helm 将只重新部署 rollback 命令中指定的版本。在删除一个版本的过程中，任何没有通过其他方式保存的数据都将丢失。

为了从 Helm 杆上永久移除释放，必须使用清单 8-40 中所示的`--purge`标志。

```
$ helm delete --tls iaksv1 --purge
release "iaksv1" deleted

Listing 8-40Purge of the iaksv1 release
```

## CI/CD 集成

持续集成和持续交付——通常缩写为 CI/CD——是创建自动化流水线的实践，该流水线将代码从开发人员的提交移动到部署到一个或多个环境中。Helm 可以整合到 CI/CD 流程中，作为一种工具，用于向 Kubernetes 集群部署新版本或更新现有版本。

### 自动化部署

当代码被提交到存储库时，它可能会引发一系列事件。使用我们的 **iaks** 图表示例，该图表利用了容器映像 *iaks/azure-voting-app。*当开发人员提交构建该映像的`Dockerfile`的新版本时，可能会触发一个流水线。一旦映像被更新并通过流水线中的必要测试， **iaks** Helm 图可以用新的映像版本进行测试。假设所有的测试都通过了， **iaks** Helm chart 可以被更新以使用新的映像作为`values.yaml`文件中的默认标签。

图 8-4 展示了潜在的流水线。

![img/484429_1_En_8_Fig4_HTML.jpg](img/484429_1_En_8_Fig4_HTML.jpg)

图 8-4

潜在的 CI/CD 渠道

### 测试 Helm 图

Helm 图可以用几种方法测试。可以使用`helm lint`命令运行一个测试来验证图表在语法上是正确的。清单 8-41 显示了对照 **iaks** 图表运行`helm lint`的输出。

```
$ helm lint .\iaks\
==> Linting .\iaks\
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, no failures

Listing 8-41Linting the iaks chart
```

输出应该是人类可读的，但是在将图表转移到下一个测试阶段之前，它可以被机器解析以查看是否有任何错误或警告。

下一个测试步骤可能是用几个不同的可能值在本地呈现模板，并验证生成的 Kubernetes 定义是有效的。清单 8-42 显示了针对 iaks 图表中的模板运行`helm template`的输出。为简洁起见，输出被截断。

```
helm template .\iaks\
---
# Source: iaks/templates/vote-back-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: azure-vote-back
spec:
  ports:
    - port: 6379
  selector:
    app: azure-vote-back

---

Listing 8-42Helm template rendering
```

这个命令的输出可以通过流水线传输到`kubectl`来验证内容。

```
$ helm template .\iaks | kubectl apply --dry-run --validate -f -
```

可以对输出进行错误扫描，以确定是否有任何 Kubernetes 定义无效。

一旦图表根据需求得到验证，就可以对其进行进一步的测试，以验证应用是否正常运行。一些测试可以使用本章前面提到的 Helm 测试功能嵌入到图表中。除了 Helm 执行的基本测试之外，大多数自动化流水线还会对应用执行额外的测试。Helm 图中包含的测试旨在测试基本功能，而不是更高级的场景。

有一个与 Helm 相关的开源项目，专门围绕测试 Helm 图。这个项目叫做*图表测试*，可以在 GitHub ( [`https://github.com/helm/chart-testing`](https://github.com/helm/chart-testing) )上找到。*图表测试*软件能够执行林挺、模板验证，甚至可以针对某个版本运行图表中包含的 Helm 测试。

### 无人值守 Helm 图安装

在 Kubernetes 集群上安装 Helm 图可以以自动化的方式执行。用于定制给定版本的值可以作为 CI/CD 流水线中的工件生成，然后作为文件或通过`--set`标志传递给 Helm 客户端。

相同的过程可用于执行现有版本的升级，包括随后运行 Helm 测试，并准备在测试失败或发现其他问题时运行回滚操作。流水线应在升级前记录 Helm 版本的当前修订号，以便在必要时协助回滚过程。

### 将 Helm 与 Azure DevOps 集成

Azure DevOps (ADO)有许多与 Helm 集成的服务来帮助自动化开发流水线。ADO 中的 Repos 可以作为 Helm 图开发时的源控件。*工件*可以用来存储生成的数值进行 Helm 释放。*流水线*可用于建立 CI/CD 流水线，该流水线使用 Helm 在 AKS 集群上部署发布。

Azure DevOps 的*流水线*部分包括多个任务，支持将 Helm 用于 AKS 服务。 *Helm 工具安装程序*任务将在运行作业的代理机器上安装 Helm 二进制文件。*打包和部署 Helm charts* 任务允许运行基本上任何 Helm 客户端命令，包括使用 TLS 认证的选项。该任务以 AKS 集群为目标，使得在 AKS 集群上安装 Helm 图表相对简单。清单 8-43 展示了 Azure DevOps 中的示例 *yaml* 构建流水线。

# Helm deployment pipeline

```yaml
trigger:
- master

pool:
  vmImage: 'ubuntu-latest'

steps:
- task: HelmInstaller@1
  inputs:
    helmVersionToInstall: 'latest'

- task: DownloadSecureFile@1
  inputs:
    secureFile: 'ca.cert.pem'

- task: DownloadSecureFile@1
  inputs:
    secureFile: 'helm.cert.pem'

- task: DownloadSecureFile@1
  inputs:
    secureFile: 'helm.key.pem'

- task: HelmDeploy@0
  inputs:
    connectionType: 'Azure Resource Manager'
    azureSubscription: 'MAS(4d8e572a-3214-40e9-a26f-8f71ecd24e0d)'
    azureResourceGroup: 'iaks'
    kubernetesCluster: 'iaks1'
    namespace: 'iaks'
    command: 'install'
    chartType: 'FilePath'
    chartPath: 'Helm/aks/iaks'
    releaseName: '$(releaseName)'
    enableTls: true
    caCert: 'ca.cert.pem'
    certificate: 'helm.cert.pem'
    privatekey: 'helm.key.pem'
```

Listing 8-43 ADO Pipeline definition

流水线从构建库的安全文件部分提取 TLS 文件，在代理机器上安装 Helm，然后使用路径`Helm/aks/iaks`中的图表在命名的 AKS 集群上运行`helm install`。

## 摘要

Helm 是一个帮助管理 Kubernetes 上的应用的工具。通过提供图表，Helm 提高了应用的可重用性，并允许通过明确定义的配置值为不同的环境定制应用。Helm 基于 CLI，可以轻松融入现有的自动化流水线和源代码控制。本章是对头盔的介绍，也是在 AKS 上开始使用头盔的指南。

在本章中，您了解了什么是 Helm，以及它如何提供优于 Kubernetes 上的`kubectl`和传统应用部署的优势。我们回顾了准备 AKS 集群以使用 Helm 进行应用管理的过程。然后，我们讨论了 Helm 图的结构以及一个正常工作的 Helm 图包含的内容。借助功能图，您学习了在 Kubernetes 集群上部署和维护 Helm 版本的过程。最后，我们简要回顾了 Helm 如何融入自动化和 CI/CD 的世界。