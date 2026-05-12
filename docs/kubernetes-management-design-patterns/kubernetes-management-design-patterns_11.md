# 5. 使用 Tectonic 控制台

Tectonic 是一个商业化的企业级 Kubernetes 平台，提供企业级的安全性、可扩展性和可靠性。Tectonic 提供了一个基于 Kubernetes 和 CoreOS Linux 的集成平台。Tectonic 架构由 Kubernetes 集群管理器组成，协调在 CoreOS 上运行的 rkt 容器。Tectonic 通过对整个环境（从硬件到集群）进行加密验证，提供了分布式可信计算。Tectonic 增强了开源的 Kubernetes，应用程序可以部署在云和数据中心环境之间。

### 问题

CoreOS Linux 确实提供了一个适合开发容器化应用程序的平台，但仍然需要使用命令行界面来运行 Kubernetes 命令，以创建和管理副本控制器、部署、Pod 或服务。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，对给定的英文文本进行翻译。


### 解决方案

Tectonic Console 是一个图形用户界面（GUI），用于从 Web 浏览器管理 Kubernetes 集群。该控制台可用于部署新应用、为部署创建滚动升级，以及创建 Pod、复制控制器和服务。Tectonic Console 的一些优势如下：

-   开箱即用的 Kubernetes 集群
-   授权框架
-   企业级身份认证
-   改进的可扩展性
-   用户友好的仪表盘
-   集群软件的定期更新
-   灵活的架构
-   自动负载均衡和服务
-   回滚
-   更好的机器利用率
-   跨团队的环境一致性
-   内置凭证存储和分发
-   操作系统与应用之间的划分
-   基于 LDAP 的安全认证

### 概述

该控制台可用于部署新应用、为部署创建滚动升级，以及创建 Pod、复制控制器和服务。我们将探讨以下主题：

-   设置环境
-   下载拉取密钥和 Tectonic Console 清单
-   安装拉取密钥和 Tectonic Console
-   访问 Tectonic Console
-   使用 Tectonic Console
-   移除 Tectonic Console

### 设置环境

前提条件是安装一个 Kubernetes 集群。第 2 章讨论了在 AWS 云提供商上的 CoreOS 上安装 Kubernetes。简要复述一下，首先创建一个 Amazon EC2 实例，以便为 Kubernetes 集群启动一个 AWS CloudFormation。EC2 实例的 AMI 应为 Amazon Linux，因为 Amazon 客户端界面（CLI）已预装在基于 Amazon Linux AMI 的实例上。获取 EC2 实例的公网 IP 地址，并通过 SSH 登录到该实例。为包含一个主节点和三个工作节点的 Kubernetes 集群创建一个 CloudFormation，如图 5-1 所示。

![A436976_1_En_5_Fig1_HTML.jpg](img/A436976_1_En_5_Fig1_HTML.jpg)

图 5-1. Kubernetes 集群的 CloudFormation EC2 实例

从 EC2 控制台获取控制器的公网 IP 地址，并为该 IP 地址添加一条 A 记录到用于初始化 CloudFormation 堆栈的公网 DNS，如图 5-2 所示。

![A436976_1_En_5_Fig2_HTML.jpg](img/A436976_1_En_5_Fig2_HTML.jpg)

图 5-2. 为控制器的公网 IP 地址添加 A 记录

通过 SSH 登录到控制器实例并安装 `kubectl`，如图 5-3 所示。

![A436976_1_En_5_Fig3_HTML.jpg](img/A436976_1_En_5_Fig3_HTML.jpg)

图 5-3. SSH 登录到 CoreOS 控制器实例

运行以下命令列出二进制文件。

```
kubectl get nodes
```

将列出单个主节点和三个工作节点，如图 5-4 所示。

![A436976_1_En_5_Fig4_HTML.jpg](img/A436976_1_En_5_Fig4_HTML.jpg)

图 5-4. 列出节点

Tectonic 为用户集群中部署的应用提供以下服务：Tectonic Console、Tectonic Identity、Tectonic Support、Tectonic Wizard 和 Tectonic Manager。Tectonic Console 是一个用于 Kubernetes 集群的 Web 管理控制台。Tectonic Identity 用于管理 Kubernetes 集群上服务的用户。Tectonic Support 是来自团队的支持。Tectonic Wizard 是 Tectonic 的安装和配置向导。Tectonic Manager 用于管理 Tectonic 服务本身。

Tectonic 提供三个订阅级别：入门版（Starter）、实验室版（Lab）和企业版（Enterprise）。入门版仅包含 Tectonic Console，不提供安全（SSO）功能；适合作为初始入门级别。实验室版包含带有 Quay Enterprise Basic 的 Tectonic Console，但不包含安全功能。企业版除了包含带有 Quay Enterprise Basic 的 Tectonic Console 外，还包含用于可信计算的 Tectonic Identity，适用于生产环境。虽然实验室版和企业版是收费的，但入门版是免费的。本章我们将使用 Tectonic 入门版订阅级别。Tectonic 入门版不对用户进行身份验证。

接下来，在 [`https://tectonic.com/starter/`](https://tectonic.com/starter/) 注册 Tectonic Starter 账户。

### 下载拉取密钥和 Tectonic Console 清单

Tectonic 主要是一个基础设施平台，使企业能够安全可靠地在任何地方使用 Kubernetes 运行容器。Kubernetes 集群使用拉取密钥来下载 Tectonic Console 镜像。拉取密钥是一个 Kubernetes 格式的文件，包含下载 Tectonic Console 镜像所需的凭据。创建 Tectonic Starter 项目后，点击“账户资产”（Account Assets），然后点击“下载 Kubernetes 密钥”（Download Kubernetes Secret）以获取拉取密钥文件 `coreos-pull-secret.yml`，如图 5-5 所示。

![A436976_1_En_5_Fig5_HTML.jpg](img/A436976_1_En_5_Fig5_HTML.jpg)

图 5-5. 下载 Kubernetes 密钥

如果拉取密钥文件下载到了本地机器，则使用 `scp` 将该文件复制到 Kubernetes 控制器的 CoreOS 实例。首先，可能需要将密钥对复制到本地机器：

```
scp -i docker.pem ec2-user@ec2-52-201-216-175.compute-1.amazonaws.com:~/kubernetes-coreos.pem ~/kubernetes-coreos.pem
```

用于 SSH 登录控制器 CoreOS 实例的密钥对被复制到本地机器。

接下来，将 `coreos-pull-secret.yml` 文件复制到控制器实例：

```
scp -i kubernetes-coreos.pem /media/sf_VMShared/kubernetes/tectonic/coreos-pull-secret.yml core@ec2-23-20-52-23.compute-1.amazonaws.com:~/coreos-pull-secret.yml
```

Tectonic Console 所需的另一个文件是 Tectonic Console 清单文件 `tectonic-console.yaml`，它定义了在 Kubernetes 集群上为 Tectonic Console 运行容器所需的 Kubernetes 部署。从 [`https://tectonic.com/enterprise/docs/latest/deployer/files/tectonic-console.yaml`](https://tectonic.com/enterprise/docs/latest/deployer/files/tectonic-console.yaml) 下载 Tectonic Console 清单。将 Tectonic Console 清单复制到控制器 CoreOS 实例。

```
scp -i kubernetes-coreos.pem /media/sf_VMShared/kubernetes/tectonic/tectonic-console.yaml core@ec2-23-20-52-23.compute-1.amazonaws.com:~/tectonic-console.yaml
```

Tectonic Console 清单被复制到控制器 CoreOS 实例。

如果在控制器的 CoreOS 实例上运行 `ls –l` 命令，应列出 `coreos-pull-secret.yml` 和 `tectonic-console.yaml` 文件，如图 5-6 所示。

![A436976_1_En_5_Fig6_HTML.jpg](img/A436976_1_En_5_Fig6_HTML.jpg)

图 5-6. 列出控制器 CoreOS 实例中的文件

### 安装拉取密钥和 Tectonic Console 清单

接下来，在 Kubernetes 集群上安装拉取密钥：

```
kubectl create -f coreos-pull-secret.yml
```

将创建一个名为 `coreos-pull-secret` 的 Kubernetes Secret；Kubernetes 将使用它来拉取和安装 Tectonic Console 的镜像。

接下来，使用 Tectonic Console 清单安装 Tectonic Console，利用拉取密钥来拉取和安装 `tectonic-console` 的镜像。以下命令创建一个名为 `tectonic-console` 的复制控制器。

```
kubectl create -f tectonic-console.yaml
```

列出 Pod，应仅列出 `tectonic-console` Pod：

```
kubectl get pods -l tectonic-app=console
```

如果 Tectonic Console 安装成功，上述命令的输出应类似于图 5-7。

![A436976_1_En_5_Fig7_HTML.jpg](img/A436976_1_En_5_Fig7_HTML.jpg)

图 5-7. 为 Tectonic Console 创建复制控制器和 Pod



### 访问 Tectonic 控制台

由于 `Tectonic Starter` 不认证用户，因此该接口不会暴露在集群外部，必须从控制器机器设置端口转发到 `Tectonic 控制台` 的 `9000` 服务端口。以下命令设置了从 `127.0.0.1:9000` 到标记为 `app=tectonic-console` 的 Pod 的 `9000` 端口的端口转发：

```
kubectl get pods -l tectonic-app=console -o template --template="{{range.items}}{{.metadata.name}}{{end}}" | xargs -i{} kubectl port-forward {} 9000
```

端口转发将从运行上述命令的机器（即控制器实例）设置到运行 `Tectonic 控制台` 容器的 Pod，如图 5-8 所示。

![A436976_1_En_5_Fig8_HTML.jpg](img/A436976_1_En_5_Fig8_HTML.jpg)

图 5-8. 设置端口转发

要在 Web 浏览器中调用 `Tectonic 控制台`，我们仍需要设置从本地机器到控制器机器的另一个端口转发，该控制器机器具有公有 IP `23.20.52.23` 和公有 DNS `ec2-23-20-52-23.compute-1.amazonaws.com`。可以在本地机器上使用 `9000` 以外的端口来转发到 `Tectonic 控制台` 端口。命令如下所示：

```
ssh -i kubernetes-coreos.pem -f -nNT -L 9001:127.0.0.1:9000 core@ec2-23-20-52-23.compute-1.amazonaws.com
```

端口转发将从运行上述命令的本地机器设置到控制器实例。在本地机器的浏览器中通过 URL `http://localhost:9001` 访问 `Tectonic 控制台`，如图 5-9 所示。如果转发到不同的本地主机端口，则该端口可能不同。

![A436976_1_En_5_Fig9_HTML.jpg](img/A436976_1_En_5_Fig9_HTML.jpg)

图 5-9. 访问 Tectonic 控制台

### 使用 Tectonic 控制台

`Tectonic 控制台` 可用于查看不同的 Kubernetes 对象，例如部署、复制控制器、副本集、Pod 和服务，或创建新的 Kubernetes 对象。要显示部署，请单击 `Deployments` 选项卡。要创建新部署，请单击 `Create a New Deployment` 链接，如图 5-10 所示。

![A436976_1_En_5_Fig10_HTML.jpg](img/A436976_1_En_5_Fig10_HTML.jpg)

图 5-10. 首先单击 `Create a New Deployment` 链接

例如，通过指定标签、Pod 选择器、副本数和 Pod 标签来为 `nginx` 服务器创建一个部署，如图 5-11 所示。

![A436976_1_En_5_Fig11_HTML.jpg](img/A436976_1_En_5_Fig11_HTML.jpg)

图 5-11. 为 `nginx` 应用程序指定部署详细信息

指定容器名称、镜像和版本/标签，然后单击 `Launch Deployment`，如图 5-12 所示。

![A436976_1_En_5_Fig12_HTML.jpg](img/A436976_1_En_5_Fig12_HTML.jpg)

图 5-12. 启动部署

你可以使用 `Replica Sets` 选项卡列出副本集，如图 5-13 所示。

![A436976_1_En_5_Fig13_HTML.jpg](img/A436976_1_En_5_Fig13_HTML.jpg)

图 5-13. 列出副本集

要列出 Pod，请单击 `Pods` 选项卡。要创建新 Pod，请单击 `Create a New Pod` 链接，如图 5-14 所示。

![A436976_1_En_5_Fig14_HTML.jpg](img/A436976_1_En_5_Fig14_HTML.jpg)

图 5-14. 首先单击 `Create a New Pod` 链接

要列出复制控制器，请单击 `Replication Controllers` 选项卡。要创建新的复制控制器，请单击 `Create a New Replication Controller` 链接，如图 5-15 所示。

![A436976_1_En_5_Fig15_HTML.jpg](img/A436976_1_En_5_Fig15_HTML.jpg)

图 5-15. 首先单击 `Create a New Replication Controller` 链接

指定控制器名称、控制器标签、Pod 标签选择器和副本数，如图 5-16 所示。

![A436976_1_En_5_Fig16_HTML.jpg](img/A436976_1_En_5_Fig16_HTML.jpg)

图 5-16. 指定复制控制器详细信息

指定容器名称、容器镜像和容器版本/标签。单击 `Launch Replication Controller`，如图 5-17 所示。

![A436976_1_En_5_Fig17_HTML.jpg](img/A436976_1_En_5_Fig17_HTML.jpg)

图 5-17. 启动复制控制器

一个新的复制控制器创建完成，如图 5-18 所示。

![A436976_1_En_5_Fig18_HTML.jpg](img/A436976_1_En_5_Fig18_HTML.jpg)

图 5-18. 一个新的复制控制器

要修改复制控制器设置，右键单击该 RC 并选择图 5-19 所示的选项之一。

![A436976_1_En_5_Fig19_HTML.jpg](img/A436976_1_En_5_Fig19_HTML.jpg)

图 5-19. 修改或删除 RC

单击 RC 以列出其详细信息。你可以使用 `Pods` 选项卡列出 RC 中的 Pod，如图 5-20 所示。

![A436976_1_En_5_Fig20_HTML.jpg](img/A436976_1_En_5_Fig20_HTML.jpg)

图 5-20. 列出 RC 中的 Pod

由 RC 管理的 Pod 被列出，如图 5-21 所示。

![A436976_1_En_5_Fig21_HTML.jpg](img/A436976_1_En_5_Fig21_HTML.jpg)

图 5-21. RC `nginx-rc` 中的 Pod

要修改 Pod 的标签或删除它，请右键单击 Pod 并选择图 5-22 所示的选项之一。单击 `Delete Pod` 以删除该 Pod。

![A436976_1_En_5_Fig22_HTML.jpg](img/A436976_1_En_5_Fig22_HTML.jpg)

图 5-22. 修改 Pod 的标签或删除 Pod

在确认对话框中，单击 `Delete Pod`，如图 5-23 所示。

![A436976_1_En_5_Fig23_HTML.jpg](img/A436976_1_En_5_Fig23_HTML.jpg)

图 5-23. 删除 Pod

如果正在运行的 Pod 数量不等于为 RC 指定的副本数，则将为已删除的 Pod 启动新的 Pod，Pod 数量再次变为 `3`，如图 5-24 所示。

![A436976_1_En_5_Fig24_HTML.jpg](img/A436976_1_En_5_Fig24_HTML.jpg)

图 5-24. 重新启动的 Pod

要列出服务，请单击 `Services` 选项卡。要创建新服务，请单击 `Create a New Service` 链接，如图 5-25 所示。

![A436976_1_En_5_Fig25_HTML.jpg](img/A436976_1_En_5_Fig25_HTML.jpg)

图 5-25. 首先单击 `Create a New Service` 链接

在 `Create New Service` 表单中指定服务详细信息，例如服务名称、标签、端口和路由方法，如图 5-26 所示。

![A436976_1_En_5_Fig26_HTML.jpg](img/A436976_1_En_5_Fig26_HTML.jpg)

图 5-26. 为新服务指定详细信息

选择 `Assign Any Available Port`（默认）来分配任意端口。指定 `Pod Label Selector` 和 `Target Port`，然后单击 `Create Service`，如图 5-27 所示。

![A436976_1_En_5_Fig27_HTML.jpg](img/A436976_1_En_5_Fig27_HTML.jpg)

图 5-27. 创建新服务

一个新的服务创建完成，如图 5-28 所示。

![A436976_1_En_5_Fig28_HTML.jpg](img/A436976_1_En_5_Fig28_HTML.jpg)

图 5-28. 在 Tectonic 控制台中创建的新服务

### 移除 Tectonic 控制台

要删除 `Tectonic 控制台`，请运行以下命令：

```
kubectl delete replicationcontrollers tectonic-console
```

要删除 Kubernetes Pull Secret，请运行以下命令：

```
kubectl delete secrets coreos-pull-secret
```



### 总结

本章我们安装了图形化界面 Tectonic Console，它是商业级 Kubernetes 平台 Tectonic 免费 Starter 版本的一部分。我们在浏览器中访问了该控制台，并创建了一个示例复制控制器和服务。最后，我们删除了 Tectonic Console。下一章将讨论如何使用 Kubernetes 存储卷。

