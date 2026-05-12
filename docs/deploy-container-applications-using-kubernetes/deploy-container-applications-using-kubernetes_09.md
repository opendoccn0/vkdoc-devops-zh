# 14. 管理 EKS 集群

在本章中，我们将学习如何管理上一章中建立的 EKS 集群。系统工程中的典型任务包括部署工作负载、添加和删除计算节点、设置额外用户以使用集群，等等；这些正是本章将详细介绍的内容。

我们首先要做的任务之一是为集群设置命令行访问，这使我们可以通过编程方式与集群交互。通过命令行管理集群的主要组件包括：(1) `aws cli` 和 (2) `eksctl` 程序。

为了区分已设置为使用 `microk8s` 集群的 Linux 用户 `shiva` 和将要管理 AWS EKS 中 Kubernetes 集群的用户，我们创建一个名为 `shiva-eks` 的新 Linux 用户，以避免客户端二进制文件、配置文件等相互冲突。

## 创建用于管理 AWS EKS 的新操作系统用户

在您的 Linux 工作站上，使用以下 Linux 命令创建用户并设置 `sudo` 权限：

```
sudo useradd -c "Shiva AWS EKS User" -s /bin/bash -m -k /etc/skel -G sudo shiva-eks
shiva@wks01:~$ sudo useradd -c "Shiva AWS EKS User" -s /bin/bash -m -k /etc/skel -G sudo shiva-eks
shiva@wks01:~$
```

您可以为该用户设置密码，或将其 SSH 密钥放置在 `~/.ssh/authorized_keys` 中以便以此用户身份登录。作者选择将他的 SSH 密钥放入新用户的 `~/.ssh/authorized_keys` 中以进行登录。使用此新用户登录并验证通过后，即可继续下一步。

## 安装和配置 AWS CLI v2

首先，您需要安装 `aws cli v2`。有关详细或自定义安装说明，请参阅 AWS 官方文档：[`https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html`](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)。

AWS CLI 的基本安装步骤包括：下载安装包、解压安装包，最后进行安装。这些基本步骤见代码清单 14-1。

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip -y  # 可选，如果需要安装 unzip
unzip awscliv2.zip
sudo ./aws/install
aws --version
shiva-eks@wks01:~$ aws --version
aws-cli/2.13.13 Python/3.11.4 Linux/5.15.0-69-generic exe/x86_64.ubuntu.22 prompt/off
shiva-eks@wks01:~$
代码清单 14-1
下载、安装和验证 AWS CLI 包
```

成功执行 `aws --version` 命令表明 AWS CLI 已安装并正常运行。

**注意：** AWS CLI 包会持续更新；因此您安装的版本可能比截图/文本中显示的版本更新。

## 安装和配置 `kubectl` 程序

官方安装和设置说明请访问 [`https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/`](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)。

这是一个单一二进制文件，我们需要下载它、使其可执行，并将其放入路径中。可通过代码清单 14-2 中的一系列指令完成。

```
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.27.4/2023-08-16/bin/linux/amd64/kubectl
mkdir bin
chmod 755 kubectl; mv kubectl bin/
export PATH=~/bin:$PATH
shiva-eks@wks01:~$ curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.27.4/2023-08-16/bin/linux/amd64/kubectl
% Total    % Received % Xferd  Average Speed   Time   Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 47.0M  100 47.0M    0     0  22.2M      0  0:00:02 0:00:02 --:--:-- 22.2M
shiva@ubuntu2004-02:~$ mkdir bin
shiva@ubuntu2004-02:~$ chmod 755 kubectl; mv kubectl bin/
shiva@ubuntu2004-02:~$ export PATH=~/bin:$PATH
shiva-eks@wks01:~$ ls -l bin/kubectl
-rwxr-xr-x 1 shiva-eks shiva-eks 49295360 Aug 30 01:56 bin/kubectl
shiva-eks@wks01:~$
代码清单 14-2
下载和配置 kubectl 可执行文件
```

现在 `kubectl` 二进制文件已下载、设置为可执行，并且其位置已添加到 `PATH` 变量中。下一步是验证该二进制文件是否按预期工作，可通过代码清单 14-3 中的指令完成。

```
which kubectl
kubectl version --short
shiva-eks@wks01:~$ which kubectl
/home/shiva-eks/bin/kubectl
shiva-eks@wks01:~$
shiva-eks@wks01:~$ kubectl version --short
Flag --short has been deprecated, and will be removed in the future. The --short output will become the default.
Client Version: v1.27.4-eks-8ccc7ba
Kustomize Version: v5.0.1
Error from server (NotFound): the server could not find the requested resource
shiva-eks@wks01:~$
代码清单 14-3
验证 kubectl 二进制文件是否按预期工作
```

**注意：** `kubectl` 需要配置才能与远程 AWS 托管的 k8s API 端点通信。此步骤尚未完成，因此输出显示连接被服务器拒绝/失败 —— 暂时忽略该问题。我们将在本章稍后添加 `.kube/config` 文件。



### 安装和配置 eksctl 程序

现在我们来安装 `eksctl`。

为什么需要 `eksctl`？这是一个简单的命令行工具，用于在 Amazon EKS 中创建和管理 Kubernetes 集群，与 `kubectl` 非常相似，但专为 Amazon EKS 进行了定制。你可以在 [`https://eksctl.io/`](https://eksctl.io/) 上阅读更多关于 `eksctl` 的通用信息，并在 [`https://eksctl.io/introduction/#for-unix`](https://eksctl.io/introduction/%2523for-unix) 查看详细的安装章节。

再次强调，安装过程遵循我们为 `kubectl` 程序使用的相同模式，即下载二进制文件、添加可执行权限，并将其放置在系统 `PATH` 所包含的目录中，如代码清单 14-4 所示。

```
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
shiva-eks@wks01:~$ eksctl version
0.154.0
shiva-eks@wks01:~$
清单 14-4
下载并配置 eksctl 可执行文件
```

至此，AWS CLI、`kubectl` 和 `eksctl` 的安装已完成。

### 配置 kubectl 以使用 AWS EKS

我们现在需要配置 `kubectl`，使其知道集群 API 服务器端点的位置、需要使用的认证参数等。

此配置信息保存在一个名为 `.kube/config` 的文件中。无需手动编辑，AWS CLI 提供了一种简单的方法，可以使用 `aws eks update-kubeconfig` 命令来填充此配置信息，运行方式如代码清单 14-5 所示。在运行之前，我们需要确保 AWS CLI 会话有效，我们可以先进行验证，然后按清单 14-5 所示运行 `update-kubeconfig` 命令。

```
aws configure
aws sts get-caller-identity
aws eks update-kubeconfig --region us-east-2 --name myeks01
kubectl version
shiva-eks@wks01:~$ aws configure
AWS Access Key ID [None]: 
AWS Secret Access Key [None]: 
Default region name [None]: us-east-2
Default output format [None]:
shiva-eks@wks01:~$
shiva-eks@wks01:~$ aws sts get-caller-identity
{
"UserId": "AIDAQAFVWO7Y2NBGEQR6K",
"Account": "000381057009",
"Arn": "arn:aws:iam::000381057009:user/shiva"
}
shiva-eks@wks01:~$
shiva-eks@wks01:~$ aws eks update-kubeconfig --region us-east-2 --name myeks01
Added new context arn:aws:eks:us-east-2:000381057009:cluster/myeks01 to /home/shiva-eks/.kube/config
shiva-eks@wks01:~$
shiva-eks@wks01:~$ kubectl version --short
Flag --short has been deprecated, and will be removed in the future. The --short output will become the default.
Client Version: v1.27.4-eks-8ccc7ba
Kustomize Version: v5.0.1
Server Version: v1.27.4-eks-2d98532
shiva-eks@wks01:~$
清单 14-5
通过 AWS CLI 更新 kubeconfig 文件
```

现在我们已经更新了 `kubeconfig` 文件，让我们通过运行代码清单 14-6 中的代码来验证。

```
kubectl get svc
shiva-eks@wks01:~$ kubectl get svc
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.100.0.1           443/TCP   10h
shiva-eks@wks01:~$
清单 14-6
验证 kubectl 到 EKS 集群的连接性
```

输出显示了关于我们集群的有效信息；因此，我们可以得出结论，`kubectl` 已正确设置并按预期工作。

我们现在可以开始执行常用的 `kubectl` 命令了，例如，我们可以验证在 AWS 控制台上看到的、通过命令行部署的 Pod 列表——即我们在控制台上看到的应该与通过 `kubectl` 命令行返回的信息一致，我们可以使用清单 14-7 中的命令进行验证。

```
kubectl get pods --all-namespaces
shiva-eks@wks01:~$ kubectl get pods --all-namespaces
NAMESPACE     NAME                       READY   STATUS    RESTARTS   AGE
kube-system   aws-node-bpbsn             1/1     Running   0          9h
kube-system   aws-node-r4rhw             1/1     Running   0          9h
kube-system   coredns-647484dc8b-5pfqr   1/1     Running   0          10h
kube-system   coredns-647484dc8b-qrrd4   1/1     Running   0          10h
kube-system   kube-proxy-cvqfp           1/1     Running   0          9h
kube-system   kube-proxy-mdgw9           1/1     Running   0          9h
shiva-eks@wks01:~$
清单 14-7
kubectl 列出在我们的 EKS 集群中运行的 Pod
```

此信息与我们在 AWS 控制台 EKS 服务页面上看到的信息一致，表明我们现在既可以通过 AWS Web 控制台，也可以通过命令行工具 `kubectl` 访问集群信息，后者允许我们以编程方式管理集群。

我们还可以通过 `kubectl get nodes` 命令从命令行查看节点信息，如代码清单 14-8 所示。请注意，输出中包含了关于节点的信息，与我们之前 setup microk8s 时看到的节点信息非常相似；它提供了关于节点内存压力、CPU 数量以及可供工作负载使用的内存等信息。

另外，请注意该节点是由 AWS 为我们设置的；我们无需寻找物理机或虚拟机、安装操作系统、连接到集群等。所有这些任务都由 AWS EKS 服务处理；我们所要做的就是定义 fargate 配置，其余的都是自动完成的。这就是 AWS EKS 托管服务的力量所在。

```
kubectl get nodes
shiva-eks@wks01:~$ kubectl get nodes
NAME                                          STATUS   ROLES    AGE   VERSION
ip-172-31-11-245.us-east-2.compute.internal   Ready       9h    v1.27.3-eks-a5565ad
ip-172-31-36-222.us-east-2.compute.internal   Ready       9h    v1.27.3-eks-a5565ad
shiva-eks@wks01:~$
清单 14-8
关于计算节点的详细信息

现在我们已经按需完成了所有配置，我将带你部署你的第一个 Pod。



### 在 EKS 中部署你的第一个 Pod

现在我们来部署第一个 Pod。操作方式与之前使用 `microk8s` 时相同：既可以使用 YAML 部署文件，也可以通过命令行完成。由于命令行方式简单直接，我们先尝试这种方法。

我们将使用经过实践检验的工作负载——`primeornot` 应用，在 EKS 上进行部署，如代码清单 14-9 所示。

```
kubectl create deployment primeornot --image=gitshiva/primeornot
shiva-eks@wks01:~$ kubectl create deployment primeornot --image=gitshiva/primeornot
deployment.apps/primeornot created
shiva-eks@wks01:~$
代码清单 14-9
在 EKS 集群中启动第一个 Pod
```

就是这么简单。现在我们可以像往常一样，使用 `get deployment` 命令来检查部署状态，如代码清单 14-10 所示。

```
kubectl get deployment
shiva-eks@wks01:~$ kubectl get deployment
NAME         READY   UP-TO-DATE   AVAILABLE   AGE
primeornot   1/1     1            1           25s
shiva-eks@wks01:~$
代码清单 14-10
获取部署详情
```

部署成功，我们可以看到 Pod 处于 `READY` 状态。为了确保无误，我们可以获取 Pod 信息，如代码清单 14-11 所示。

```
kubectl get pods
shiva-eks@wks01:~$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
primeornot-9d584fd7d-8zvl2   1/1     Running   0          47s
shiva-eks@wks01:~$
代码清单 14-11
获取 Pod 详情
```

现在，我们可以通过获取 Pod 日志来了解运行中应用的更多细节，操作方式与在 `microk8s` 集群中完全相同；命令没有差别，如代码清单 14-12 所示。

```
kubectl logs -f primeornot-9d584fd7d-8zvl2
shiva-eks@wks01:~$ kubectl logs -f primeornot-9d584fd7d-8zvl2
.   ____          _            __ _ _
/\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
\\/  ___)| |_)| | | | | || (_| |  ) ) ) )
'  |____| .__|_| |_|_| |_\__, | / / / /
=========|_|==============|___/=/_/_/_/
:: Spring Boot ::        (v2.2.6.RELEASE)
2023-08-27 13:56:50.640  INFO 7 --- [           main] us.subbu.Primeornot01Application         : Starting Primeornot01Application on primeornot-9d584fd7d-8zvl2 with PID 7 (/tmp/primeornot01-0.0.1-SNAPSHOT.jar started by root in /)

o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2023-08-27 13:56:53.959  INFO 7 --- [           main] us.subbu.Primeornot01Application         : Started Primeornot01Application in 4.481 seconds (JVM running for 5.339)
代码清单 14-12
获取 Pod 日志

由于我们使用了 `kubectl logs -f` 命令来跟踪日志，可能需要按 `CTRL+C` 退出。

从高亮显示的输出可以看出，Pod 内运行的应用已成功启动，并且 `tomcat` 进程正在 `tcp/8080` 端口上运行/监听。

与之前一样，我们需要将该端口作为 K8S 服务暴露出来，以便集群外部的用户可以访问此应用；执行代码清单 14-13 即可完成操作。

```
kubectl create service nodeport primeornot --tcp=80:8080
shiva-eks@wks01:~$ kubectl create service nodeport primeornot --tcp=80:8080
service/primeornot created
shiva-eks@wks01:~$
代码清单 14-13
创建服务端口
```

上述输出表明服务已创建。我们可以通过获取服务详情来得到服务端口，如代码清单 14-14 所示。

```
kubectl get service
shiva-eks@wks01:~$ kubectl get service
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.100.0.1               443/TCP        10h
primeornot   NodePort    10.100.220.151           80:32187/TCP   22s
shiva-eks@wks01:~$
代码清单 14-14
从服务详情中获取 NodePort

从输出中可以看到，我们的 `NodePort` 映射到了节点上的 `32187` 端口，这意味着我们应该能够通过格式 `http://<节点外部 IP>:<应用对应 NodePort>` 来访问该端口，目前对应的是 `http://<节点外部 IP>:32187`。我们还需要知道节点的外部 IP。节点的外部 IP 地址是什么？

可以通过代码清单 14-15 中的命令来查找节点的外部 IP。

```
kubectl describe nodes | grep -i ExternalIP
shiva-eks@wks01:~$ kubectl describe nodes | grep -i ExternalIP
ExternalIP:   3.129.14.199
shiva-eks@wks01:~$
代码清单 14-15
获取节点的外部 IP
```

找到了。因此，我们应用的完整 URL 是 `http://3.129.14.199:32187`。



#### 更新集群安全组以允许服务访问

然而，在通过 `NodePort` IP 访问服务之前，我们需要将服务端口添加到 AWS 中保护该节点的安全组。我们可以在 AWS 控制台中编辑安全组，以允许访问此端口。

回想一下，集群的安全组如图 14-1 所示。

![](img/529282_1_En_14_Fig1_HTML.png)

一张标题为 `My EKS 01` 的截图，顶部显示了集群信息。底部则展示了一组网络详细信息，包括 VPC 信息、集群 IP 地址族信息、服务 IPV4 范围、子网和 API 服务器端点。其中标明了集群安全组信息。

**图 14-1**  
EKS 集群详情页面显示的安全组信息

我们将编辑 `Cluster security group`（集群安全组），并通过单击 `Cluster security group` 下的超链接（会在新标签页中打开）添加一条入站规则，如图 14-2 所示。

![](img/529282_1_En_14_Fig2_HTML.jpg)

一张安全组信息的截图，展示了创建安全组的设置。中间的表格提供了名称、安全组 ID、安全组名称和 VPC ID 的详细信息。截图标明了 `Inbound Rules`（入站规则）选项卡和底部的 `Edit Inbound Rules`（编辑入站规则）按钮。

**图 14-2**  
编辑集群安全组

默认情况下，`Cluster Security Group`（集群安全组）不允许来自外部 IP 地址的任何流量，因此我们需要编辑 `Inbound rules`（入站规则），添加来自任意互联网源 `0.0.0.0/0` 且目标为 `:32187`（即我们的应用程序运行的端口）的流量。

因此，选择 `Inbound rules`（入站规则）选项卡，然后点击 `Edit inbound rules`（编辑入站规则），如图 14-3 所示，以添加入站规则。

![](img/529282_1_En_14_Fig3_HTML.png)

一张 `Edit Inbound Rules`（编辑入站规则）页面的截图，展示了安全组规则 ID 以及用于选择类型、协议、端口范围、源和描述的设置。截图底部标明了 `Add rule`（添加规则）按钮。

**图 14-3**  
编辑入站规则以允许外部访问

点击 `Add rule`（添加规则），然后为新规则选择或输入以下值：

- **类型：** `Custom TCP`（自定义 TCP）
- **端口范围：** `32187` [我们之前已确定这是应用程序的节点端口]
- **源：** `Anywhere-IPv4`（任意 IPv4 地址），`0.0.0.0/0` [允许来自世界任何地方的访问，如果您愿意，也可以选择限制此范围]
- **描述（可选）：** `PrimeorNot-App`

然后点击 `Save rules`（保存规则）。AWS 会确认规则已更新，如图 14-4 所示。

![](img/529282_1_En_14_Fig4_HTML.jpg)

一张消息截图，说明安全组的入站规则已成功修改。其中有一个标有 `Details`（详细信息）的下拉选项和一个标有 `New`（新建）的要点。

**图 14-4**  
安全组已成功更新

现在，我们可以尝试访问 URL `http://3.129.14.199:32187`；回想一下，完整的应用 URL 之前已通过公式 `http://<node external ip>:<nodeport for application>`（http://<节点外部 IP>:<应用节点端口>）确定。

成功了！就这样，我们的应用程序通过 AWS EKS 集群发布到了互联网上。现在，我们可以通过任何浏览器访问我们的应用程序，如图 14-5 所示。

![](img/529282_1_En_14_Fig5_HTML.jpg)

一张网页浏览器的截图，地址栏中显示了一个包含数字值的 URL。屏幕上的文字说明该 RESTful 服务将判断给定数字是否为质数。其中提供了几个示例 URL，以及一个用于记录问题的链接。

**图 14-5**  
访问我们通过 EKS 托管的应用程序

既然我们已经成功在 EKS 上启动了一个运行我们应用程序的 Pod，我们就可以进一步探索 EKS 上 Kubernetes 集群的其他功能。系统工程师/管理员的主要职责之一就是管理对 EKS 集群的访问。我们将在下一节中探讨这一点。

## EKS RBAC 与 AWS IAM

回想一下，在上一章关于 microk8s 的内容中，我们设置了操作系统用户并将它们映射到 K8S 角色，从而允许这些用户以足够完成其工作职责的最小权限访问 K8S。

AWS 允许使用多种方法进行身份验证，例如使用 IAM 用户；AWS 账户也可以启用 SSO，并通过 `AssumeRole` 功能授予访问权限。在我们的案例中，为了简单起见，我们将使用 IAM 用户。

### 创建三类 IAM 用户

本节的目的是创建三类不同的用户，具体如下：

1.  EKS 管理员，通常是您的同事
2.  DevOps/SRE 团队用户，通常需要维护工作负载的权限，但不需要集群管理员权限
3.  只读用户，通常供审计人员、业务用户等使用

目标：为 IAM 用户 `k8sadmin01` 授予部署权限。

通过我们 AWS 账户中的 IAM 服务创建以下三个用户组。现阶段不要附加任何权限；我们稍后会添加。

- `grp-k8s-admins` # 适用于系统或平台工程组
- `grp-k8s-devops` # 适用于 DevOps 团队，包括 SRE 类型的工程师
- `grp-k8s-readonly` # 适用于监控人员和只需要查看集群信息的人员

然后添加以下六个用户。**不要**直接将任何权限附加到用户身上；我们将通过用户组来授予权限。请为所有用户授予 API 密钥和控制台访问权限。

- `k8sadmin01` # 我们的 k8s 管理员用户 01，添加到 IAM 组 `grp-k8s-admins`
- `k8sadmin02` # 我们的 k8s 管理员用户 02
- `k8sdevops01` # 我们的 DevOps/SRE 团队用户 01，添加到 IAM 组 `grp-k8s-devops`
- `k8sdevops02` # 我们的 DevOps/SRE 团队用户 02
- `k8sreadonly01` # 只读用户，添加到 IAM 组 `grp-k8s-readonly`
- `k8sreadonly02` # 代表任何只需要只读权限的用户，例如生产环境中的开发者

我们将 `01` 用户添加到组中的原因是，为了展示当用户在执行集群操作时具备适当权限时集群的响应方式；由于我们将授予用户组权限，所有 `01` 用户将能够执行其权限允许的操作，而 `02` 用户尽管名称相似，但**不会**拥有权限，因为他们尚未加入授予权限的组。我们将执行与 `01` 用户相同的命令，并观察错误情况，以此作为学习经验。之后，我们可以将 `02` 用户添加到他们对应的组中。



### 授予 `grp-k8s-admins` EKS 全部权限

我们首先要做的是为 `grp-k8s-admins` 附加一个内联策略。编辑 `grp-k8s-admins` 组并进入权限选项卡，点击"添加权限"中的下拉菜单，然后选择"创建内联策略"，如图 14-6 所示。

![](img/))

*一张标题为 "grp k8s admins" 的截图，显示了用户组名称、创建时间和 ARN 的摘要。底部的"权限"选项卡被突出显示，表示权限策略下可以添加权限的选项。*

**图 14-6** 为 `grp-k8s-admins` 附加内联策略

在"指定权限"界面中，在"选择服务"下输入 `EKS`。`EKS` 会出现在结果中；选择 `EKS`，然后点击"下一步"，如图 14-7 所示。

![](img/))

*一张截图显示了指定权限的选项。有通过选择服务、操作、资源和条件来添加权限的选项。它指示了所选服务的名称和下一步按钮。该服务被标识为 "E K S"。*

**图 14-7** 为拟定的 EKS 管理员选择所有 EKS 选项

选择资源：所有资源，如图 14-8 所示。

![](img/))

*一张截图显示了指定权限的界面。它描述了策略编辑器下的详细信息，并指示所选操作为 "E K S"，手动操作为所有 "E K S" 操作，以及所选资源为全部资源。右下角标有下一步按钮。*

**图 14-8** 为拟定的 EKS 管理员选择"所有资源"

然后点击"查看策略"按钮；接下来会显示"查看策略"界面。

在"查看策略"界面中，选择如图 14-9 所示的选项：

![](img/))

*一张截图显示了审查和创建的界面。它指示了策略详细信息下的策略名称。策略中定义的权限下方的表格显示了服务、访问级别、资源和请求条件的详细信息。右侧标有创建策略按钮。*

**图 14-9** 创建策略界面

名称：`k8sadmins`

点击"创建策略"。

点击"创建策略"后，策略被创建，权限将在组描述中可见，我们可以在组摘要界面的"权限"选项卡下进行验证，如图 14-10 所示。

![](img/))

*一张截图显示了 "grp k8s admins" 下的摘要和权限策略。它指示了策略名称和 "k8s admins" 下的一段代码片段。*

**图 14-10** 已将包含所有 `eks*` 权限的 IAM 策略添加到 `grp-k8s-admins`

等待大约十分钟左右让策略生效；现在正是续杯咖啡的好时机。

现在我们需要切换成 `k8sadmin01` 用户的身份；为此，你可以在操作系统中创建一个新的本地用户以保持环境整洁，或者你也可以通过在 `~/.aws/credentials` 文件中设置多个配置文件来模拟。在本书中，我们将选择创建一个与 `k8sadmin` 对应的本地用户——这样能保持环境整洁。

作为 `k8sadmin01` 操作系统用户，根据需要设置 AWS CLI、`kubectl` 和 `eksctl`，同时配置 AWS CLI。

对 `k8sadmin02` 执行相同操作。

这里，我们已经成功设置，意味着操作系统用户 `k8sadmin01` 被配置为使用 IAM 用户 `k8sadmin01` 的凭证，从而在逻辑上保持了身份的连接性。操作系统用户 `k8sadmin01` 已使用来自 AWS IAM 用户 `k8sadmin01` 的 AWS CLI 凭证进行设置，并通过清单 14-16 中的方式进行了验证。

```
aws sts get-caller-identity
k8sadmin01@wks01:~$ aws sts get-caller-identity
{
"UserId": "AIDAQAFVWO7Y4JL5BTSTR",
"Account": "000381057009",
"Arn": "arn:aws:iam::000381057009:user/k8sadmin01"
}
k8sadmin01@wks01:~$
清单 14-16
验证操作系统用户已成功向 AWS 进行身份验证
```

现在，这个 `k8sadmin` IAM 用户在集群上还没有任何权限，因为我们还没有在已建立的 K8S 集群内授予该用户/组任何权限，这将在下一节中进行。

### 将 IAM 用户/组映射到集群角色

向 EKS 集群授予权限的操作与我们为基于 microk8s 的 Kubernetes 集群所做的方式类似；在这种情况下，我们使用 AWS 的 `iamidentitymapping` 功能将操作系统/AWS IAM 用户映射到 Kubernetes 集群内的一个角色。此步骤是 AWS 特有的；其他云提供商可能有所不同。

将 IAM 用户映射到 EKS 角色的操作通过清单 14-17 中所示的 `eksctl` 命令完成；基本上，它向 AWS 指出，对于使用 `--cluster` 选项指示的集群（位于使用 `--region` 选项指示的区域），针对使用 IAM 用户 ARN 指示的这个 IAM 用户，将其映射到使用 `--group` 选项指示的集群角色，同时使用 `--no-duplicate-arns` 以防止创建重复条目。完整命令如清单 14-17 所示。

```
eksctl create iamidentitymapping \
--cluster myeks01 \
--region=us-east-2 \
--arn arn:aws:iam::000381057009:user/k8sadmin01 \
--group system:masters \
--no-duplicate-arns
shiva@wks01:~$ eksctl create iamidentitymapping \
--cluster myeks01 \
--region=us-east-2 \
--arn arn:aws:iam::000381057009:user/k8sadmin01 \
--group system:masters \
--no-duplicate-arns
2023-08-27 14:35:59 [ℹ]  checking arn arn:aws:iam::000381057009:user/k8sadmin01 against entries in the auth ConfigMap
2023-08-27 14:35:59 [ℹ]  adding identity "arn:aws:iam::000381057009:user/k8sadmin01" to auth ConfigMap
shiva@wks01:~$
清单 14-17
将 IAM 用户映射到集群角色
```

输出表明命令已成功执行，如清单 14-17 中高亮显示的条目所示。



#### 以 `k8sadmin01` 用户身份进行测试

下一步是验证该用户现在能否与集群交互，如清单 14-18 所示。

```
kubectl get svc
k8sadmin01@wks01:~$ kubectl get svc
E0827 14:37:54.471855 1720778 memcache.go:265] couldn't get current server API group list: the server could not find the requested resource

Error from server (NotFound): the server could not find the requested resource
k8sadmin01@wks01:~$
清单 14-18
以用户 k8sadmin01 身份访问集群
```

如前所述，`kubectl` 命令不知道集群的端点，我们可以像之前所做以及清单 14-19 中所示那样，使用 `update-kubeconfig` 命令来更新它。

```
aws eks update-kubeconfig --name myeks01
k8sadmin01@wks01:~$ aws eks update-kubeconfig --name myeks01
Added new context arn:aws:eks:us-east-2:000381057009:cluster/myeks01 to /home/k8sadmin01/.kube/config
k8sadmin01@wks01:~$
清单 14-19
使用 AWS CLI 更新 .kube/config
```

执行 `update-kubeconfig` 之后，我们现在可以像清单 14-20 所示那样描述集群了。

```
aws eks update-kubeconfig --name myeks01
kubectl get svc
k8sadmin01@wks01:~$ aws eks update-kubeconfig --name myeks01
Added new context arn:aws:eks:us-east-2:000381057009:cluster/myeks01 to /home/k8sadmin01/.kube/config
k8sadmin01@wks01:~$
k8sadmin01@wks01:~$ kubectl get svc
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.100.0.1              443/TCP        12h
primeornot   NodePort    10.100.17.135           80:30969/TCP   11h
k8sadmin01@wks01:~$
清单 14-20
以 k8sadmin01 用户身份列出集群服务
```

我们可以看到，作为用户 `k8sadmin01`，我们能够描述服务并管理集群。让我们测试一下授予该用户 `k8sadmin01` 的管理权限。

一个简单的例子可能是创建命名空间，这是一个特权操作。我们先用用户 `k8sadmin02` 试一下，如清单 14-21 所示；尽管名字里带有 admin，但请注意该用户不在 `k8s` 组 `system:masters` 中；因此，预期结果是该操作会失败并返回未授权消息，而用用户 `k8sadmin01` 尝试应该会成功，因为该用户是 `k8s` 管理员组 `system:masters` 的成员。

```
aws sts get-caller-identity
kubectl create namespace k8sadmin02test
k8sadmin02@wks01:~$ aws sts get-caller-identity
{
"UserId": "AIDAQAFVWO7YQ3VMXLDWI",
"Account": "000381057009",
"Arn": "arn:aws:iam::000381057009:user/k8sadmin02"
}
k8sadmin02@wks01:~$
k8sadmin02@wks01:~$ kubectl create namespace k8sadmin02test
error: You must be logged in to the server (Unauthorized)
k8sadmin02@wks01:~$
清单 14-21
尝试以 k8sadmin02 用户身份创建命名空间 – 应失败
```

请注意预期结果。

让我们对 `k8sadmin01` 做同样的操作；这应该会成功，因为我们已经将该用户添加到集群内的 `system:masters` 角色，因此该用户拥有在集群中执行此操作所需的授权，如清单 14-22 所示。

```
aws sts get-caller-identity
kubectl create namespace test
k8sadmin01@wks01:~$ aws sts get-caller-identity
{
"UserId": "AIDAQAFVWO7Y4JL5BTSTR",
"Account": "000381057009",
"Arn": "arn:aws:iam::000381057009:user/k8sadmin01"
}
k8sadmin01@wks01:~$
k8sadmin01@wks01:~$ kubectl create namespace test
namespace/test created
k8sadmin01@wks01:~$
清单 14-22
尝试以 k8sadmin01 用户身份创建命名空间 – 应成功
```

成功！正如预期。

我们还可以执行其他检查，例如列出命名空间以确保该命名空间可见且可用，如清单 14-23 所示。

```
kubectl get namespaces
k8sadmin01@wks01:~$ kubectl get namespaces
NAME              STATUS   AGE
default           Active   33d
kube-node-lease   Active   33d
kube-public       Active   33d
kube-system       Active   33d
test              Active   113s
k8sadmin01@wks01:~$
清单 14-23
列出命名空间 – 以 k8sadmin01 身份
```

我们可以看到，我们创建的 "test" 命名空间是可见的，处于活动状态且可供使用。

#### 以 `k8sadmin02` 用户身份进行测试

对于用户 `k8sadmin02`，即使列出命名空间也是被禁止的，因为该用户没有任何关联的权限，这从清单 14-24 的输出中可以得到证实。

```
kubectl get namespaces
k8sadmin02@wks01:~$ kubectl get namespaces
error: You must be logged in to the server (Unauthorized)
k8sadmin02@wks01:~$
清单 14-24
列出命名空间 – 以 k8sadmin02 身份
```

轮到你了：将用户 `k8sadmin02` 添加到 EKS 的 `system:masters` 组，然后重试上述操作；创建和列出命名空间应该会成功！

如果之前的设置正确，以集群管理员（无论是 `shiva` 还是 `k8sadmin01`）身份列出 `iamidentitymapping`，我们的输出将如清单 14-25 所示。

```
eksctl get iamidentitymapping --cluster myeks01
shiva@wks01:~$ eksctl get iamidentitymapping --cluster myeks01
ARN                                          USERNAME GROUPS          ACCOUNT
arn:aws:iam::000381057009:user/k8sadmin01                      system:masters
arn:aws:iam::000381057009:user/k8sadmin02                      system:masters
shiva@wks01:~$
清单 14-25
列出 iamidentitymapping
```

> **注意：** 只要你完成了“轮到你了”中的操作，将用户 `k8sadmin02` 添加到 `system:masters` 角色，上述输出将与你的输出高度匹配。如果由于某种原因未成功，那么你很可能不会在上述输出中看到 `k8sadmin02` 用户。

现在让我们进入下一个角色，DevOps/SRE，我们希望该用户能够在现有命名空间上进行部署、回滚以及执行类似操作，但我们不希望他们成为集群本身的全权管理员。因此，我们将角色向下限定一级，只授予在命名空间级别操作现有资源的足够权限，但不能超出此范围。`k8s` RBAC 提供了什么？它提供了 `admin` 角色；回想一下，`k8sadmins` 被授予了 `cluster-admin` 角色；这只是一个限定在命名空间级别的 `admin` 角色。让我们利用那个！

我们使用相同的 `eksctl iamidentitymapping` 命令来执行此操作。



### DevOps 用户设置与映射

首先，让我们将 `k8sdevops01` 用户添加到 k8s 管理组中。使用创建集群的用户或 `k8sadmin` 用户身份，执行清单 14-26 所示的命令。

```
eksctl create iamidentitymapping \
--cluster myeks01 \
--region us-east-2 \
--arn arn:aws:iam::000381057009:user/k8sdevops01 \
--group admin \
--no-duplicate-arns
shiva-eks@wks01:~$ eksctl create iamidentitymapping \
--cluster myeks01 \
--region us-east-2 \
--arn arn:aws:iam::000381057009:user/k8sdevops01 \
--group admin \
--no-duplicate-arns
2023-08-27 14:48:27 [ℹ]  checking arn arn:aws:iam::000381057009:user/k8sdevops01 against entries in the auth ConfigMap
2023-08-27 14:48:27 [ℹ]  adding identity "arn:aws:iam::000381057009:user/k8sdevops01" to auth ConfigMap
shiva-eks@wks01:~$
清单 14-26
将 k8sdevops01 IAM 用户映射到集群管理员角色
```

现在，我们可以通过列出 `iamidentitymapping` 条目来验证上述命令是否成功执行，如清单 14-27 所示。

```
eksctl get iamidentitymapping --cluster myeks01
k8sadmin01@wks01:~$ eksctl get iamidentitymapping --cluster myeks01
ARN                                                USERNAME GROUPS                     ACCOUNT
arn:aws:iam::000381057009:role/myAWSEKSNodeRole    system:node:{{EC2PrivateDNSName}}   system:bootstrappers,system:nodes
arn:aws:iam::000381057009:user/k8sadmin01          system:masters
arn:aws:iam::000381057009:user/k8sdevops01                                         admin
k8sadmin01@wks01:~$
清单 14-27
验证 k8sdevops01 用户已映射到 admin 角色
```

请注意，在输出中，`k8sdevops01` 已被授权使用 `admin` 角色，这赋予了该用户在集群内的大部分权限，足以管理工作负载等，但并非完整的 `system:masters` 角色。

#### 以 k8sdevops01 用户身份进行测试

现在，让我们以 `k8sdevops01` 身份运行一些命令，测试我们能用这些权限做什么，如清单 14-28 所示。

```
kubectl get namespaces
aws eks list-clusters
k8sdevops01@wks01:~$ kubectl get namespaces
Error from server (Forbidden): namespaces is forbidden: User "" cannot list resource "namespaces" in API group "" at the cluster scope
k8sdevops01@wks01:~$ aws eks list-clusters
An error occurred (AccessDeniedException) when calling the ListClusters operation: User: arn:aws:iam::000381057009:user/k8sdevops01 is not authorized to perform: eks:ListClusters on resource: arn:aws:eks:us-east-2:000381057009:cluster/*
k8sdevops01@wks01:~$
清单 14-28
尝试以 k8sdevops01 用户身份操作集群
```

为什么会收到这个错误？细心的读者会注意到，尽管该用户在 K8S 集群中拥有管理员权限，但无权调用 AWS IAM 方面的相关 API；因此，必须将授予此访问权限的 AWS IAM 策略直接附加到此 IAM 用户或此用户所属的 IAM 组。让我们来完成这个操作。

在 AWS 控制台的 IAM 服务页面，以 root 用户或具有 IAM 权限的用户身份登录，转到 **用户组** ➤ **grp-k8s-devops** ➤ **权限**，如图 14-11 所示。

![](img/529282_1_En_14_Fig11_HTML.png)

截图显示了 grp-k8s-devops 下的摘要和权限策略。它指示了在右侧“添加权限”下拉菜单下创建内联策略的选项。

**图 14-11** 向 `grp-k8s-devops` 添加 AWS 权限策略

由于我们希望此 DevOps/SRE 组拥有所有 EKS 权限，让我们通过点击右侧的“添加权限”并选择“创建内联策略”来添加一个策略，如图 14-12 所示。

![](img/529282_1_En_14_Fig12_HTML.jpg)

截图显示了 EKS 下允许的 16 个操作列表。它指示了列表下选中的 6 个操作，读取下选中的 10 个操作，以及标记下选中的 2 个操作。已选择“全部”按钮来指定这些操作的资源 ARN。

**图 14-12** 授予 `grp-k8s-devops` EKS 权限

在此屏幕中，选择以下选项：

- **服务：** EKS
- **操作：** 除写入外的所有操作，因为我们不希望这些用户能够执行集群级别的操作
- **资源：** 全部
- **请求条件：** 本例中为无

然后点击 **审核策略**，为策略命名并创建它，如图 14-13 所示。

![](img/529282_1_En_14_Fig13_HTML.png)

截图显示了审核和创建的界面。它指示了策略详情下的策略名称。策略中定义的权限下的表格代表了 EKS、访问级别、资源和请求条件的详细信息。底部的“创建策略”按钮被高亮显示。

**图 14-13** 审核策略并创建它

在“创建策略”屏幕中选择以下选项，然后点击“创建策略”按钮，如图 14-13 所示。

- **名称：** `IAM-Policy-for-k8s-devopsrole`

然后点击“创建策略”按钮完成策略的创建。然后我们可以通过查看其详细信息来确认策略已成功附加到此组，如图 14-14 所示。

![](img/529282_1_En_14_Fig14_HTML.jpg)

截图显示了 grp-k8s-devops 下的摘要和权限策略。底部的一个表格显示了策略名称及其类型（客户内联）。

**图 14-14** 确认权限策略已附加到组 `grp-k8s-devops`

您可以看到，我们的组 `grp-k8s-devops` 现在有一个内联策略，授予了该组对集群的所有列出、读取和标记权限。



由于我们已经将 IAM 用户 `k8sdevops01` 添加到了 K8S 集群管理员角色中，让我们重新尝试这个操作，如清单 14-29 所示。

```
aws eks list-clusters
k8sdevops01@wks01:~$ aws eks list-clusters
{
"clusters": [
"myeks01"
]
}
k8sdevops01@wks01:~$
清单 14-29
以用户 k8sdevops01 身份列出 EKS 集群
```

瞧！正如预期，我们现在可以列出集群了。我们还能做什么？我们可以通过描述集群来获取其详细信息，命令如清单 14-30 所示。

```
aws eks describe-cluster --name myeks01 --no-cli-pager
k8sdevops01@wks01:~$ aws eks describe-cluster --name myeks01 --no-cli-pager
{
"cluster": {
"name": "myeks01",
"arn": "arn:aws:eks:us-east-2:000381057009:cluster/myeks01",
"createdAt": "2023-08-27T03:08:43.597000+00:00",
"version": "1.27",
"endpoint": "https://6CACF45813FE620AF8DEC4020009AEC0.gr7.us-east-2.eks.amazonaws.com",
"roleArn": "arn:aws:iam::000381057009:role/eksClusterRole",
S0K"
},
"platformVersion": "eks.5",
"tags": {}
}
}
k8sdevops01@wks01:~$
清单 14-30
获取我们集群的详细信息

好，我们可以描述集群。那我们能进入集群内部查看工作负载吗？这原本就是此角色的目的。让我们尝试一下，如清单 14-31 所示。

```
kubectl get services
k8sdevops01@wks01:~$ kubectl get services
Error from server (Forbidden): services is forbidden: User "" cannot list resource "services" in API group "" in the namespace "default"
k8sdevops01@wks01:~$
清单 14-31
尝试列出我们集群中的服务
```

但我们有管理员角色，对吧？我们可以使用 `get iamindentitymapping` 命令来检查，如清单 14-32 所示。

```
eksctl get iamidentitymapping --cluster myeks01
shiva-eks@wks01:~$ eksctl get iamidentitymapping --cluster myeks01 -o json
[

},
{
"userarn": "arn:aws:iam::000381057009:user/k8sdevops01",
"groups": [
"admin"
]
}
]shiva-eks@wks01:~$
清单 14-32
确认 k8sdevops01 用户拥有管理员角色
```

确实，我们拥有，但为什么我们无法在集群内部执行任何操作，尽管我们以用户 `k8sdevops01` 的身份拥有管理员权限？这是因为我们还没有完成角色绑定，也就是说，我们还没有将管理员角色绑定到特定的命名空间；由于 K8S 有多个命名空间，它不知道应该将哪个命名空间的管理员权限授予该用户，因此拒绝了此请求。下面我们通过将管理员角色绑定到默认命名空间，来授予我们的 DevOps 用户对默认命名空间的访问权限。

我们使用 `rolebinding` 命令来实现，通过 `--clusterrole` 选项指定我们需要的集群角色，本例中为 admin；通过 `--group` 选项指定用户组，本例中为 admin；最后通过 `--namespace` 选项指定目标命名空间，本例中为 default。因此，完整命令如清单 14-33 所示。

```
kubectl create rolebinding devops-binding --clusterrole=admin --group admin --namespace=default
shiva-eks@wks01:~$kubectl create rolebinding devops-binding --clusterrole=admin --group admin --namespace=default
rolebinding.rbac.authorization.k8s.io/devops-binding created
shiva-eks@wks01:~$
清单 14-33
为管理员角色授予命名空间权限
```

现在该角色拥有了 default 命名空间的权限，我们能获取此命名空间中服务的信息吗？我们现在可以以 `k8sdevops01` 用户的身份进行测试，如清单 14-34 所示。

```
kubectl get services
k8sdevops01@wks01:~$ kubectl get services
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.100.0.1               443/TCP        12h
primeornot   NodePort    10.100.220.151           80:32187/TCP   73m
k8sdevops01@wks01:~$
清单 14-34
以 k8sdevops01 用户身份获取服务信息
```

现在这样就合理了；用户 `k8sdevops01` 属于 K8S 的 admin 组，该组绑定到了 `clusterRole` admin，并且该用户所属的 IAM 组拥有授予 EKS 服务访问权限的 IAM 策略，因此该用户现在能够在集群上执行操作。

我们可以通过另一种方式测试，即获取 default 命名空间中的 Pod 信息，如清单 14-35 所示。

```
kubectl get pods --namespace default
k8sdevops01@wks01:~$ kubectl get pods --namespace default
NAME                         READY   STATUS    RESTARTS   AGE
primeornot-9d584fd7d-mqh72   1/1     Running   0          70m
k8sdevops01@wks01:~$
清单 14-35
以用户 k8sdevops01 身份获取 default 命名空间中的 Pod 信息
```

逆向测试是尝试列出非 default 命名空间中的 Pod，用户 `k8sdevops01` 对该命名空间没有任何权限，因此应该会失败；我们可以通过尝试列出 kube-public 命名空间中的 Pod 来确认，如清单 14-36 所示。

```
kubectl get pods --namespace kube-public
k8sdevops01@wks01:~$ kubectl get pods --namespace kube-public
Error from server (Forbidden): pods is forbidden: User "" cannot list resource "pods" in API group "" in the namespace "kube-public"
k8sdevops01@wks01:~$
清单 14-36
以用户 k8sdevops01 身份尝试列出 kube-public 命名空间中的 Pod —— 应失败
```

注意，该用户被限制只能使用 "default" 命名空间，因为这是我们进行 `roleBinding` 的方式。如第一个命令所示，他们可以在 default 命名空间内执行操作，但第二个用于显示其他命名空间 Pod 的命令被拒绝，正如预期。

由于用户 `k8sdevops01` 对该命名空间拥有管理员权限，他们可以执行 Kubernetes 管理员在该命名空间内可以执行的常规操作，例如创建一个 deployment，我们可以像清单 14-37 那样进行测试。

```
kubectl create deployment primeornot02 --image=github/primeornot
k8sdevops01@wks01:~$ kubectl create deployment primeornot02 --image=github/primeornot
deployment.apps/primeornot02 created
k8sdevops01@wks01:~$
清单 14-37
以用户 k8sdevops01 身份在 default 命名空间中创建 deployment

任何在用户 `k8sdevops01` 没有权限的命名空间中创建 deployment 的尝试都会失败，如上文所示；为了加深学习，我们仍将使用 deployment 命令进行测试，如清单 14-38 所示。

```
kubectl create deployment primeornot02 --image=github/primeornot --namespace kube-public
k8sdevops01@wks01:~$
error: failed to create deployment: deployments.apps is forbidden: User "" cannot create resource "deployments" in API group "apps" in the namespace "kube-public"
k8sdevops01@wks01:~$
清单 14-38
以用户 k8sdevops01 身份在 kube-public 命名空间中创建 deployment —— 应失败
```

类似地，在 default 命名空间中的 deployment 操作成功了，但在我们无权访问的命名空间中的操作则按预期失败了。

你可以利用这种结构，根据业务需求创建多个命名空间和组，并划分管理员权限，使其仅能在为其创建/分配的命名空间内拥有管理能力。



### 只读用户设置、角色绑定与测试

最后，我们可以采用同样的方法创建只读用户，供审计人员或被授予生产集群读取权限的开发人员使用。

步骤与前文相同。

在 IAM 控制台上创建一个内联策略，仅包含`LIST`和`READ`操作，如图 14-15 所示，并将其附加到 IAM 组 `k8s-readonly`。

![](img/529282_1_En_14_Fig15_HTML.jpg)

该截图显示了 E K S 下允许的 16 项操作。其中，列表操作下选中 6 项，读取操作下选中 10 项。已选中“全部”按钮以指定这些操作的资源 A R N。

图 14-15
在 IAM 中为只读用户授予权限

此外，这次我们还需要移除标记权限。因为如果使用标签来管理账单结构等，我们不希望只读用户随意修改它们；仅保留列表和读取权限即可。点击“审查策略”按钮进入下一步“审查策略”界面：

- 名称：`IAM-Policy-for-k8sreadonly`

点击“创建策略”。

如图 14-16 所示，为策略命名、审查并完成创建。

![](img/529282_1_En_14_Fig16_HTML.jpg)

该截图显示了审查和创建界面。其中包含策略详情下的策略名称和“创建策略”按钮。底部的表格展示了服务、访问级别、资源和请求条件的详细信息。

图 14-16
命名并创建策略

策略创建完成后，您可以进入组描述的“权限”标签页，确认内联策略已正确应用，如图 14-17 所示。

![](img/529282_1_En_14_Fig17_HTML.jpg)

该截图显示了 g r p k 8 s read-only 下的摘要和权限策略。策略名称为 I A M policy for k 8 s read only，下方附有几行代码。

图 14-17
附加只读权限后确认权限策略

现在，在 K8S 集群本身上授予权限；这次，我们将使用名为 `view` 的集群角色，如清单 14-39 所示。

```
eksctl create iamidentitymapping --cluster myeks01 --arn arn:aws:iam::000381057009:user/k8sreadonly01 --group readonly --no-duplicate-arns
shiva-eks@wks01:~$ eksctl create iamidentitymapping --cluster myeks01 --arn arn:aws:iam::000381057009:user/k8sreadonly01 --group readonly --no-duplicate-arns
2023-08-27 15:21:57 [ℹ]  checking arn arn:aws:iam::000381057009:user/k8sreadonly01 against entries in the auth ConfigMap
2023-08-27 15:21:57 [ℹ]  adding identity "arn:aws:iam::000381057009:user/k8sreadonly01" to auth ConfigMap
shiva-eks@wks01:~$
清单 14-39
为 k8sreadonly01 用户创建 iamidentitymapping 以映射到集群角色 read-only
```

`iamidentitymapping` 创建成功；现在，我们可以使用清单 14-40 中的命令进行可视化的确认。

```
eksctl get iamidentitymapping --cluster myeks01 -o json
shiva-eks@wks01:~$ eksctl get iamidentitymapping --cluster myeks01 -o json
[

{
"userarn": "arn:aws:iam::000381057009:user/k8sreadonly01",
"groups": [
"readonly"
]
}
]shiva-eks@wks01:~$
清单 14-40
确认只读角色已正确映射
```

我们可以看到用户 `k8sreadonly01` 已正确映射到集群角色 `read-only`。现在，我们继续创建 `clusterrolebinding`，以便用户拥有集群内的权限，如清单 14-41 所示。

```
kubectl create clusterrolebinding readonly-binding --clusterrole=view --group=readonly
shiva@wks01:~$ kubectl create clusterrolebinding readonly-binding --clusterrole=view --group=readonly
clusterrolebinding.rbac.authorization.k8s.io/readonly-binding created
shiva@wks01:~$
清单 14-41
为只读用户创建 clusterrolebinding
```

#### 以 k8sreadonly01 用户身份进行测试

`clusterrolebinding` 已成功创建；现在我们可以进行测试。和之前一样，在工作站上以 `k8sreadonly01` 用户身份登录；假设我们已经像设置其他用户一样，为这个用户设置了 AWS CLI 以使用 IAM 用户 `k8sreadonly01`，我们现在应该能够在集群上执行操作，如清单 14-42 所示。

```
kubectl get services
k8sreadonly01@wks01:~$ kubectl get svc
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.100.0.1               443/TCP        12h
primeornot   NodePort    10.100.220.151           80:32187/TCP   84m
k8sreadonly01@wks01:~$
清单 14-42
以 k8sreadonly01 用户身份获取集群服务
```

由于 `get` 操作是只读操作，并且我们拥有所需的权限，因此成功执行了此命令。

创建部署（deployment）属于写操作；因为它会在集群内创建资源，用户 `k8sreadonly01` 执行部署命令将会失败，这与预期相符，如下所示：

```
kubectl create deployment test01 --image=gitshiva/primeornot
k8sreadonly01@wks01:~$ kubectl create deployment test01 --image=gitshiva/primeornot
error: failed to create deployment: deployments.apps is forbidden: User "" cannot create resource "deployments" in API group "apps" in the namespace "default"
k8sreadonly01@wks01:~$
```

## 本章小结

在本章中，我们学习了多种概念，例如为不同的业务目的设置 IAM 用户，并基于最小权限原则授予他们集群访问权限。我们还成功地将应用程序部署到了 EKS 集群，并从互联网访问了应用服务。

在下一章中，我们将学习数据持久化；由于容器镜像是不可变的，容器生命周期内存储的任何信息仅在容器运行时存在。如果容器被销毁，替代它的新容器将从容器镜像启动，而镜像中不包含前一个容器内存中可能持有的任何运行时信息；因此，数据持久化是 Kubernetes 中的一个重要概念，在 AWS 中，这是通过使用 EBS 附加组件来实现的——这正是我们下一章的核心内容。

# 15. EKS 中的数据持久化

在 Kubernetes 中需要关注的最重要事项之一就是数据持久化。因为每个容器及其内部的所有内容在容器被销毁时都会丢失，所以保存容器可能正在处理的事务数据变得至关重要。本章将介绍如何在容器运行时，将其内存中的事务数据存储到 AWS 中像 EBS 这样的持久化存储上。

## Kubernetes 的存储卷

与传统的操作系统类似，系统管理员通常为了存储数据而创建不同的挂载点。例如，在 Windows 中，系统管理员通常使用 `C:` 盘存放操作系统数据，使用 `D:` 盘存储数据；类似地，Linux 系统管理员通常将根文件系统 `/` 留给操作系统相关文件，并创建特定的挂载点（如 `/data`）来存储事务数据。

我们在 Kubernetes 中采用了类似的方法；简单来说，我们创建一个由底层持久化存储支持的持久卷（`PV`），然后允许 Pod 对持久存储上的 PV 提出声明（`PVC`），可以声明整个 PV 或其部分空间。



### 在 Pod 内部演示持久性缺失

假设我们在 microk8s Kubernetes 集群中有一个由多个 nginx Pod 组成的农场，我们的目标是外部化存储 HTML 文件（数据）的 web 根目录。通常，nginx 用于存放其内容文件的默认目录是 `/usr/share/nginx/html`，我们将从容器外部挂载此目录，以便对该目录所做的更改能够持久保存。

为此设置，我们首先要做的就是创建一个标准的 nginx 部署，我们可以通过创建一个 `mynginx.yaml` 文件来实现——该文件的内容如代码清单 15-1 所示。使用你喜欢的编辑器创建此文件；保存并准备好进行部署。

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: mydeployment-ch15
spec:
selector:
matchLabels:
app: mynginx
template:
metadata:
labels:
app: mynginx
spec:
containers:
- ports:
- containerPort: 80
name: mynginx
image: nginx
代码清单 15-1
创建一个标准的 nginx 部署
```

然后应用它以创建部署：

```
microk8s kubectl apply -f mynginx.yaml
shiva@wks01:~$ microk8s kubectl apply -f mynginx.yaml
deployment.apps/mydeployment-ch15 created
shiva@wks01:~$
```

现在部署已创建完毕，我们可以使用 `myservice01.yaml` 文件来暴露 web 服务，如代码清单 15-2 中的部署文件所示。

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
app: "mynginx"
代码清单 15-2
服务的部署文件内容
```

使用你喜欢的编辑器输入代码清单 15-2 中的内容，将其命名为 `myservice01.yaml`，然后使用代码清单 15-3 中所示的命令应用它。

```
microk8s kubectl apply -f myservice01.yaml
microk8s kubectl get service
shiva@wks01:~$ microk8s kubectl apply -f myservice01.yaml
service/myservice configured
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get service
NAME            TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes     ClusterIP     10.152.183.1         443/TCP       5h23m
dep-webserver  LoadBalancer  10.152.183.146    80:32151/TCP  5h18m
myservice      LoadBalancer  10.152.183.142    80:30439/TCP  5h13m
shiva@wks01:~$
代码清单 15-3
应用并确认服务部署
```

如前所述，端口 `30439` 是服务端口；因此，我们将能够使用端口 `30439` 访问 web 服务，如代码清单 15-4 所示。

```
curl -L localhost:30439
shiva@wks01:~$ curl -L localhost:30439

Welcome to nginx!

Thank you for using nginx.

shiva@wks01:~$
代码清单 15-4
使用服务端口确认与 web 服务器的连接
```

web 服务器可按预期访问。

现在，让我们登录到正在提供此内容的 Pod，并对包含 web 服务器内容的 `index.html` 文件进行一些编辑，如代码清单 15-5 所示。

```
microk8s kubectl get pods
microk8s kubectl exec -i -t mydeployment-ch15-74d9d4bc84-cx22h -- /bin/bash
shiva@wks01:~$ microk8s kubectl get pods
NAME                                READY  STATUS            RESTARTS     AGE
mydeployment-55bb4df494-bzmxn       1/1    Running           0            39m
dep-webserver-7d7459d5d7-cx9t9      1/1    Running           3 (44m ago)  5h19m
primeornot                          1/1    Running           2 (44m ago)  4h55m
mynginx02                           1/1    Running           2 (44m ago)  5h9m
mydeployment-ch15-74d9d4bc84-cx22h  1/1    Running           0            4m36s
this-pod-will-not-start             0/1    ImagePullBackOff  0            5h1m
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl exec -i -t mydeployment-ch15-74d9d4bc84-cx22h -- /bin/bash
root@mydeployment-ch15-74d9d4bc84-cx22h:/#
代码清单 15-5
编辑容器内的标准 index.html 文件
```

请注意，提示符已更改为 `root@mynginx-7dccfdf5c8-k77bn:/`，因为我们目前位于 Pod 内部，从命令提示符可以明显看出；现在我们可以使用此 bash 命令编辑 `index.html`，因为典型的编辑器工具（如 `ex` 或 `vim`）在容器内找不到，我们必须求助于使用 `echo` 命令并将其重定向到 `index.html` 文件，如代码清单 15-6 所示。

```
#### run this inside the container shell prompt
echo -e "\n\nnew title\n\n\nnew content\n\n" > /usr/share/nginx/html/index.html
代码清单 15-6
替换 index.html 文件内容的命令
```

执行完前面的命令后，我们已经在适当的位置更新了 `index.html`；现在让我们从容器内部注销，并从主机终端重复执行 CURL 命令（或使用新终端），如代码清单 15-7 所示。

```
exit # run inside container to get back to workstation
curl -L localhost:30439
root@mydeployment-ch15-74d9d4bc84-cx22h:/# exit
exit
shiva@wks01:~$ curl -L localhost:30439

new title

new content

shiva@wks01:~$
代码清单 15-7
访问 web 服务器——期待更新后的内容
```

我们注意到我们的内容已按预期更改。现在，让我们杀死 Pod 并观察结果，如代码清单 15-8 所示。

```
microk8s kubectl delete pod mydeployment-ch15-74d9d4bc84-cx22h
microk8s kubectl get deployment
microk8s kubectl get pods
shiva@wks01:~$ microk8s kubectl delete pod mydeployment-ch15-74d9d4bc84-cx22h
pod "mydeployment-ch15-74d9d4bc84-cx22h" deleted
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get deployment
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
mynginx   1/1     1            1           29m
#### A new pod is re-launched by kubernetes automatically
shiva@wks01:~$ microk8s kubectl get pods
NAME                                READY  STATUS            RESTARTS     AGE
mydeployment-55bb4df494-bzmxn       1/1    Running           0            46m
dep-webserver-7d7459d5d7-cx9t9      1/1    Running           3 (51m ago)  5h26m
primeornot                          1/1    Running           2 (51m ago)  5h2m
mynginx02                           1/1    Running           2 (51m ago)  5h16m
this-pod-will-not-start             0/1    ImagePullBackOff  0            5h8m
mydeployment-ch15-74d9d4bc84-fwnpd  1/1    Running           0            31s
shiva@wks01:~$
代码清单 15-8
删除包含我们更改的 Pod
```

我们可以看到一个新的 Pod 已被创建，新的 Pod 名称可以证明这一点；现在 `index.html` 看起来如何？检查它，如代码清单 15-9 所示。

```
shiva@wks01:~$ curl -L localhost:30439

Welcome to nginx!

Thank you for using nginx.

shiva@wks01:~$
代码清单 15-9
再次访问 web 服务器
```

正如预期的那样，内容已被替换；因为当我们杀死 Pod 时，我们的更改随 Pod 一起被丢弃，并且当 Pod 使用镜像文件重新创建时，原始的 `index.html` 被恢复，因为这是容器镜像中存储的内容。持久性丢失了。

但是我们需要能够保留对 `index.html` 的更改……不知何故，我们需要将 `/usr/share/nginx/html` 目录外部化到持久存储上，这样我们的更改就是永久性的。

让我们看看如何实现这一点。

### microk8s Kubernetes 集群中的持久卷

首先，我们将在 microk8s 集群中设置 PV，然后在 AWS 中扩展相同的概念。

我们要做的第一件事是创建一个特定大小的持久卷；在本例中，我们将使用一个现有的文件系统作为此设置的持久存储（PV）。关于在 Kubernetes 上设置存储卷的一篇好文章在这里：[`https://codeburst.io/kubernetes-storage-by-example-part-2-a8fbebf82c23`](https://codeburst.io/kubernetes-storage-by-example-part-2-a8fbebf82c23)。



#### 创建持久卷（PV）

接着，我们先删除之前名为 `mynginx` 的部署，然后在主机（节点）上创建一个名为 `/nginxdata` 的文件夹，如清单 15-10 所示。该文件夹将作为持久卷，用于存储所有 Web 内容。

```
microk8s kubectl delete deployment mydeployment-ch15
sudo mkdir /nginxdata
shiva@wks01:~$ microk8s kubectl delete deployment mydeployment-ch15
deployment.apps "mydeployment-ch15" deleted
shiva@wks01:~$
shiva@wks01:~$ sudo mkdir /nginxdata
shiva@wks01:~$
清单 15-10
创建目录作为持久卷
```

首先，请确保主机文件系统中有超过 2GB 的可用空间，因为我们打算定义一个大小为 2GB 的持久卷；否则，操作会因磁盘空间不足而失败。我们可以使用 Linux 的 `df` 命令来检查，如清单 15-11 所示。

```
df -h /
shiva@wks01:~$ df -h /
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   38G   12G   25G  32% /
shiva@wks01:~$
清单 15-11
确认主机文件系统可用空间大于 2GB
```

`Avail` 为 2.8GB，因此没问题。用于创建持久卷的清单文件如清单 15-12 所示；使用您喜欢的编辑器，根据清单 15-12 中的内容创建文件，并将其命名为 `pv.yaml`，保存后即可应用。

```
apiVersion: v1
kind: PersistentVolume
metadata:
name: nginxdata
spec:
accessModes:
- ReadWriteOnce
capacity:
storage: 2Gi
hostPath:
path: /nginxdata
storageClassName: webcontent
清单 15-12
持久卷的部署文件
```

各字段说明如下：

- `apiVersion` 为标准版本 `v1`。
- `kind` 与 Service 类似，为 `PersistentVolume`，因为我们想创建一个类型为 `PersistentVolume` 的资源。
- `metadata` 部分供我们自己参考：
  - `name`：我们将持久卷命名为 `nginxdata`，与其预期的用途一致。
- `spec`
  - `accessModes` → `ReadWriteOnce`
    - 根据 [`kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes`](https://kubernetes.io/docs/concepts/storage/persistent-volumes/%2523access-modes) 上的 Kubernetes 文档，访问模式包括：
      - **ReadWriteOnce**：卷可以被单个节点以读写方式挂载。当 Pod 运行在同一节点上时，ReadWriteOnce 访问模式仍然允许多个 Pod 访问该卷。
      - **ReadOnlyMany**：卷可以被多个节点以只读方式挂载。
      - **ReadWriteMany**：卷可以被多个节点以读写方式挂载。
      - **ReadWriteOncePod**：卷可以被单个 Pod 以读写方式挂载。如果您希望确保整个集群中只有一个 Pod 能读取或写入该 PVC，请使用 ReadWriteOncePod 访问模式。此模式仅支持 CSI 卷和 Kubernetes 1.22 及以上版本。
    - 在我们的 microk8s 案例中，由于只涉及一个节点，因此使用 `ReadWriteOnce` 没问题；其他类型供您参考。
  - `capacity` → 2GB，即我们向集群表明此持久卷大小为 2GB。
  - `hostPath` → `path: /nginxdata`，该卷在主机上的位置；在我们的案例中，这是我们在运行 microk8s 的主机上创建的目录。
  - `storageClassName`
    - 同样，根据 [`kubernetes.io/docs/concepts/storage/storage-classes/`](https://kubernetes.io/docs/concepts/storage/storage-classes/) 上的 Kubernetes 文档：“简介 – StorageClass 为管理员提供了一种描述他们提供的存储“类别”的方法。不同的类别可能映射到不同的服务质量等级、备份策略或由集群管理员决定的任意策略。Kubernetes 本身对于类别代表什么没有特定意见。在其他存储系统中，这个概念有时被称为‘配置文件’。”
    - 因此，此字段的值似乎有些随意，我们可以将所有 SSD 归入名为“fast”的 StorageClass，将所有磁存储设备归入“slow”；在我们的案例中，由于只想在卷中存储 Web 内容，我们将 StorageClass 命名为“webcontent”，以表明该目录的用途。

现在，通过应用如清单 15-13 所示的部署文件来创建持久卷。

```
microk8s kubectl apply -f pv.yaml
microk8s kubectl get pv
shiva@wks01:~$ microk8s kubectl apply -f pv.yaml
persistentvolume/nginxdata created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pv
NAME        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   REASON   AGE
nginxdata   2Gi        RWO            Retain           Available           webcontent              7s
shiva@wks01:~$
清单 15-13
应用部署文件创建持久卷并进行确认
```

您可以看到持久卷的状态为 `STATUS Available`，那么 `RECLAIM POLICY` 呢？稍后会详细介绍。您还可以看到 `ACCESS MODES` 显示为 `RWO`，这是 `ReadWriteOnce` 的缩写。

根据 K8S 文档，在命令行中，访问模式的缩写如下：

- `RWO` – `ReadWriteOnce`
- `ROX` – `ReadOnlyMany`
- `RWX` – `ReadWriteMany`
- `RWOP` – `ReadWriteOncePod`



#### 创建 PVC

现在我们已经创建了 PV 并且它已可供集群使用，是时候从 Pod 发起一次声明了，以便 Pod 可以使用这个存储空间。清单 15-14 展示了持久卷声明（PVC）部署文件的内容；使用你喜欢的编辑器创建该文件，并将其命名为 `pvc.yaml`，如清单 15-14 所示。

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: webdata
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: webdata
清单 15-14
PVC 的部署文件内容
```

请注意，这里的存储请求应小于 PV 中的可用空间；否则，集群将无法满足该声明，因为资源不可用。

应用 `pvc.yaml` 文件，然后检查 PVC 的状态，如清单 15-15 所示。

```
microk8s kubectl apply -f pvc.yaml
microk8s kubectl get pvc
shiva@wks01:~$ microk8s kubectl apply -f pvc.yaml
persistentvolumeclaim/webdata created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pvc
NAME      STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
webdata   Pending                                      webdata        19s
shiva@wks01:~$
清单 15-15
获取 PVC 的状态
```

状态一直处于 **Pending**（待处理）。细心的读者可能已经注意到，PV 可用的存储类（`webcontent`）与这里请求的存储类（`webdata`）不匹配——我们来检查一下，如清单 15-16 所示。

```
microk8s kubectl get pv
shiva@wks01:~$ microk8s kubectl get pv
NAME        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   REASON   AGE
nginxdata   2Gi        RWO            Retain           Available           webcontent              2m15s
shiva@wks01:~$
清单 15-16
获取 PV 的 STORAGECLASS 名称
```

注意 PV 中的 `STORAGECLASS = webcontent`。

而通过 PVC 请求的存储类是 `webdata`；这就是 PVC 卡住的原因，它会一直卡住，直到我们创建一个名为 `webdata` 的存储类，或者修复 `pvc.yaml` 文件中的错误并重新部署。我们选择后者，更新 PVC 部署文件以匹配 PV 的存储类名称，然后重新部署。

首先，我们删除错误的 PVC 部署，然后更新 `pvc.yaml` 文件，之后重新部署，如清单 15-17 所示。

```
microk8s kubectl delete pvc webdata
microk8s kubectl delete -f pv.yaml
vi pvc.yaml
cat pvc.yaml
microk8s kubectl apply -f pv.yaml
microk8s kubectl apply -f pvc.yaml
microk8s kubectl get pvc
shiva@wks01:~$ microk8s kubectl delete pvc webdata
persistentvolumeclaim "webdata" deleted
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl delete -f pv.yaml
persistentvolume "nginxdata" deleted
shiva@wks01:~$
shiva@wks01:~$ vi pvc.yaml # 修复：将 webdata 更改为 webcontent
shiva@wks01:~$ cat pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: webcontent
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: webcontent
shiva@wks01:~$ microk8s kubectl apply -f pv.yaml
persistentvolume/nginxdata created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl apply -f pvc.yaml
persistentvolumeclaim/webdata created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pvc
NAME      STATUS   VOLUME      CAPACITY   ACCESS MODES   STORAGECLASS   AGE
webdata   Bound    nginxdata   2Gi        RWO            webcontent     21s
shiva@wks01:~$
清单 15-17
删除错误的 PVC 和 PV 部署，更新 pvc.yaml，并重新部署
```

修复错误并重新应用后，我们可以看到 PVC 创建成功，状态显示为 `BOUND`（已绑定）。这意味着此 PVC 可以被 Pod 使用。

现在，是时候在 Pod 中实际使用这个 PVC 了。我们该怎么做？我们需要在部署文件中添加一些额外的参数。创建一个新的 `mynginx-pvc.yaml` 文件，其中包含部署配置以及要使用的 PVC，如清单 15-18 所示；使用你喜欢的编辑器创建此文件；保存并准备好进行部署。

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mydeployment-ch15pvc
spec:
  selector:
    matchLabels:
      app: mynginx
  template:
    metadata:
      labels:
        app: mynginx
    spec:
      containers:
      - ports:
        - containerPort: 80
        name: mynginx
        image: nginx
        volumeMounts:
        - name: nginxdata
          mountPath: /usr/share/nginx/html
      volumes:
      - name: nginxdata
        persistentVolumeClaim:
          claimName: webcontent
清单 15-18
包含 PVC 的 mynginx-pvc.yaml 部署文件内容

```

上述 nginx 部署文件与我们之前章节使用的非常相似。请注意，我们在该部署文件中添加了几行，用于指示 `volumeMounts`（卷挂载点）以及卷本身的信息，以便 Pod 能够使用持久化存储；我们来分析一下它们。

`volumeMounts` 是一个部分，其中的 `name` 是卷的名称，`mountPath` 表示需要将该卷挂载到 Pod 内部给定的路径中。因此，本质上我们是将 `/usr/share/nginx/html` 目录外部化到基于 PVC 的存储；这样一来，即使 Pod 被销毁，PVC 的内容也会被保存。当 Kubernetes 重新启动 Pod 以满足部署的期望状态时，它将从持久的 PVC 中读取 `/usr/share/nginx/html/index.html` 的内容。

`volumes` 是一个部分，其中的 `name` 是卷的名称，`persistentVolumeClaim` 指示了我们创建的用于存储 webdata 的 PVC 的名称。

**注意**

如果你之前部署过我们创建的 `mynginx`，请先删除该部署和服务，以保持系统干净。

现在我们已经对 `mynginx.yaml` 文件进行了必要的更新以包含 PVC，接下来我们使用这个更新后的文件进行部署，如清单 15-19 所示。

```
microk8s kubectl apply -f mynginx-pvc.yaml
shiva@wks01:~$ microk8s kubectl apply -f mynginx-pvc.yaml
deployment.apps/mydeployment-ch15pvc created
shiva@wks01:~$
清单 15-19
使用 PVC 重新部署 mynginx.yaml
```

让我们重新创建 LoadBalancer 服务。清单文件没有变化，所以只需重新运行命令，如清单 15-20 所示。

```
microk8s kubectl apply -f myservice01.yaml
microk8s kubectl get service
shiva@wks01:~$ microk8s kubectl apply -f myservice01.yaml
service/myservice unchanged
shiva@wks01:~$ microk8s kubectl get service
NAME          TYPE          CLUSTER-IP    EXTERNAL-IP PORT(S)       AGE
kubernetes    ClusterIP    10.152.183.1         443/TCP       5h39m
dep-webserver LoadBalancer 10.152.183.146    80:32151/TCP  5h34m
myservice     LoadBalancer 10.152.183.142    80:30439/TCP  5h29m
shiva@wks01:~$
清单 15-20
重新创建 LoadBalancer 服务
```



#### 从基于 PVC 的文件系统放置和服务 nginx 内容

`LoadBalancer` 创建完成后，我们可以看到 Web 服务器的外部端口是 `:32614`；我们可以通过此端口访问 Web 服务器。访问方式如清单 15-21 所示。

```
curl -L localhost:30439
shiva@wks01:~$ curl -L localhost:30439

403 Forbidden

403 Forbidden
nginx/1.23.3

shiva@wks01:~$
清单 15-21
访问从 PVC 提供内容的 Web 服务器
```

哎呀！`403 Forbidden`！！为什么呢？Web 管理员可能会想起，指定的挂载点还没有 `index.html` 文件；`nginx` 由于找不到 `index.html` 而抛出此错误。因此，我们需要在主机目录 `/nginxdata` 中创建 `index.html` 文件，如清单 15-22 所示。

```
sudo chown shiva:shiva /nginxdata
sudo chmod 755 /nginxdata
echo -e "\n\nnew title\n\n\nnew content\n\n" > /nginxdata/index.html
shiva@wks01:~$ sudo chown shiva:shiva /nginxdata # 或者本地用户所属的任何组
shiva@wks01:~$ sudo chmod 755 /nginxdata
##### 如果所有其他方法都失败，可以使用 777 权限进行 chown - 但不建议这样做。
shiva@wks01:~$ echo -e "\n\nnew title\n\n\nnew content\n\n" > /nginxdata/index.html
shiva@wks01:~$
清单 15-22
在持久化存储层中创建 index.html 文件
```

现在我们已经持久化存储中创建了 `index.html` 文件，该文件随后会通过 PVC 共享给 Pod，`nginx` Pod 可以读取此文件并提供服务；我们可以按清单 15-23 所示进行测试。

```
curl localhost:30439
shiva@wks01:~$ curl localhost:30439

new title

new content

shiva@wks01:~$
清单 15-23
访问从 PVC 提供内容的 Web 服务器
```

成功了！`nginx` 从我们的挂载点返回了新的 `index.html`，而不是容器内部的默认文件。

我们可以通过扩展 Pod 并使用同一个 PVC 来进行更多测试；所有 Pod 应该返回相同的内容。首先，我们检查此部署中有多少个 Pod，如清单 15-24 所示。

```
microk8s kubectl get deployments
shiva@wks01:~$ microk8s kubectl get deployments
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
mydeployment-ch15pvc   1/1     1            1           54m
shiva@wks01:~$
清单 15-24
检查当前部署中的 Pod 数量
```

目前只有一个 Pod；现在，让我们将 Pod 扩展到三个副本，如清单 15-25 所示。

```
microk8s kubectl scale --replicas 3 deployment mydeployment-ch15pvc
microk8s kubectl get deployments
shiva@wks01:~$ microk8s kubectl scale --replicas 3 deployment mydeployment-ch15pvc
deployment.apps/mydeployment-ch15pvc scaled
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get deployments
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
mydeployment-ch15pvc   3/3     3            3           56m
shiva@wks01:~$
清单 15-25
扩展部署
```

让我们确认部署已按预期扩展成功，如清单 15-26 所示。

```
microk8s kubectl get pods
shiva@wks01:~$ microk8s kubectl get pods
NAME                                   READY   STATUS    RESTARTS   AGE
mydeployment-ch15pvc-fb65494b8-rmtst   1/1     Running   0          57m
mydeployment-ch15pvc-fb65494b8-6j8x8   1/1     Running   0          85s
mydeployment-ch15pvc-fb65494b8-p9bph   1/1     Running   0          85s
shiva@wks01:~$
清单 15-26
确认扩展操作成功
```

我们还可以通过描述服务并统计 `Endpoints` 数量来确认，该数量应与所需的副本数一致，如清单 15-27 所示。

```
microk8s kubectl describe service myservice
shiva@wks01:~$ microk8s kubectl describe service myservice
Name:                     myservice
Namespace:                default
Labels:                   
Annotations:              
Selector:                 app=mynginx
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.152.183.191
IPs:                      10.152.183.191
Port:                       80/TCP
TargetPort:               80/TCP
NodePort:                   30439/TCP
Endpoints:                10.1.166.3:80,10.1.166.4:80,10.1.166.5:80
Session Affinity:         None
<SNIP
shiva@wks01:~$
清单 15-27
确认扩展操作成功 – 替代方法

请注意，`Endpoints` 已增加到三个，与我们所请求的副本数量一致。

让我们访问 Web 服务器并查看其提供的内容。我们可以使用命令行的简单 bash 脚本完成此操作，如清单 15-28 所示。

```
i=0; while [ $i -le 13 ]; do curl localhost:32614; ((i=i+1)); echo -e "count: $i \n"; done
shiva@wks01:~$ i=0; while [ $i -le 13 ]; do curl localhost:30439; ((i=i+1)); echo -e "count: $i \n"; done

new title

new content

count: 1

new title

new content

count: 2

new title

new content

count: 14
shiva@wks01:~$
清单 15-28
通过命令行访问 Web 服务器
```

现在我们已经访问了 Web 服务器大约 14 次，内容保持不变，但我们是否访问了所有 Web 服务器/Pod？我们可以通过检查每个 Pod 的 `access.log` 来确认，如清单 15-29 所示。请注意，您的 Pod 名称可能不同；如果您在自己的系统上跟着操作，请使用您的 Pod 名称，如清单 15-29 所示。



```
microk8s kubectl logs mydeployment-ch15pvc-fb65494b8-rmtst --tail 7
microk8s kubectl logs mydeployment-ch15pvc-fb65494b8-6j8x8 --tail 7
microk8s kubectl logs mydeployment-ch15pvc-fb65494b8-p9bph --tail 7
shiva@wks01:~$ microk8s kubectl logs mydeployment-ch15pvc-fb65494b8-rmtst --tail 7
2023/08/27 16:59:46 [notice] 1#1: start worker process 28
2023/08/27 16:59:46 [notice] 1#1: start worker process 29
192.168.0.81 - - [27/Aug/2023:17:00:02 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
shiva@wks01:~$ microk8s kubectl logs mydeployment-ch15pvc-fb65494b8-6j8x8 --tail 7
2023/08/27 17:01:07 [notice] 1#1: start worker process 30
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
shiva@wks01:~$ microk8s kubectl logs mydeployment-ch15pvc-fb65494b8-p9bph --tail 7
2023/08/27 17:01:07 [notice] 1#1: start worker processes
2023/08/27 17:01:07 [notice] 1#1: start worker process 29
2023/08/27 17:01:07 [notice] 1#1: start worker process 30
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
192.168.0.81 - - [27/Aug/2023:17:04:16 +0000] "GET / HTTP/1.1" 200 69 "-" "curl/7.81.0" "-"
shiva@wks01:~$
清单 15-29
通过 Pod 日志查看 nginx 日志，确认我们访问了所有 Pod
```

可以看出，所有 Pod 都收到了 Web 请求，并且它们都返回了相同的内容，因为所有 Pod 都使用相同的挂载点，而该挂载点由同一个底层 PVC 提供服务。回想一下，我们刚刚使用相同的清单文件扩展了部署。

#### 释放 PVC 和 PV

现在，让我们释放 PVC 和 PV，以了解清理过程。首先，所有使用该 PVC 的 Pod 必须被销毁——销毁部署，如清单 15-30 所示。

```
microk8s kubectl delete deployment mydeployment-ch15pvc
shiva@wks01:~$ microk8s kubectl delete deployment mydeployment-ch15pvc
deployment.apps "mydeployment" 已删除
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pvc
名称         状态    卷          容量     访问模式    存储类        时长
webcontent   绑定    nginxdata   2Gi      RWO        webcontent    9h
shiva@wks01:~$
清单 15-30
销毁 mynginx 部署
```

接下来，由于没有 Pod 使用此声明，我们可以直接删除 PVC 本身，如清单 15-31 所示。

```
microk8s kubectl delete pvc webcontent
microk8s kubectl get pvc
shiva@wks01:~$ microk8s kubectl delete pvc webcontent
persistentvolumeclaim "webcontent" 已删除
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get pvc
在默认命名空间中未找到资源。
shiva@wks01:~$
清单 15-31
删除 PVC 并确认
```

接下来，由于针对此 PV 没有关联的 PVC，我们可以直接删除 PV 本身。删除 PV 如清单 15-32 所示。

```
microk8s kubectl get pv
microk8s kubectl delete pv nginxdata
microk8s kubectl get pv
shiva@wks01:~$ microk8s kubectl get pv
名称        容量     访问模式   回收策略   状态      声明                     存储类        原因   时长
nginxdata   2Gi      RWO       Retain     已发布    default/webcontent       webcontent              9h
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl delete pv nginxdata
persistentvolume "nginxdata" 已删除
shiva@wks01:~$ microk8s kubectl get pv
未找到资源
shiva@wks01:~$
清单 15-32
删除 PV 并确认
```

很好！那么，我们如何在 AWS 中执行此操作？过程非常相似。



### AWS EKS 中的持久卷

首先，我们部署一个标准的 `nginx` 容器并访问它，以确保我们已满足所有先决条件。在配置了 `kubectl` 和 `aws` 命令行工具的工作站上，使用清单 15-33 的内容创建一个部署文件，并准备部署。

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
image: nginx
清单 15-33
用于 AWS EKS 的 mydeployment.yaml 文件内容
```

部署文件准备就绪后，部署过程与之前一样简单；以 "shiva"、"shiva-eks" 或其他在 AWS EKS 集群上拥有管理员权限的管理员用户身份运行部署命令，如清单 15-34 所示 – 注意切换到使用已经了解 EKS 集群的 `kubectl` 命令。

```
shiva@wks01:~/git/myeks01$ kubectl apply -f mydeployment.yaml
deployment.apps/mydeployment created
shiva@wks01:~/git/myeks01$
清单 15-34
将标准 nginx 部署到 AWS EKS
```

与之前一样，我们需要创建一个服务来访问 Web 服务器；因此，我们通过命令行创建服务，并获取端口详细信息，如清单 15-35 所示。

```
kubectl create service nodeport label-nginx --tcp=80:80
kubectl get services
shiva@wks01:~/git/myeks01$ kubectl create service nodeport label-nginx --tcp=80:80
service/label-nginx created
shiva@wks01:~/git/myeks01$
shiva@wks01:~/git/myeks01$ kubectl get services
NAME          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes    ClusterIP   10.100.0.1              443/TCP        40d
label-nginx   NodePort    10.100.117.28           80:31747/TCP   116s
primeornot    NodePort    10.100.17.135           80:30969/TCP   40d
shiva@wks01:~/git/myeks01$
清单 15-35
创建服务并验证
```

我们可以看到服务已创建，并在端口 `:30969` 上暴露；现在剩下的唯一事情就是访问该网站，为此我们还需要节点的外部 IP。与之前一样，我们可以通过清单 15-36 中显示的命令找到节点的外部 IP。

```
kubectl describe nodes | grep -i ExternalIP
shiva@wks01:~/git/myeks01$
ExternalIP:   3.141.29.3
shiva@wks01:~/git/myeks01$
清单 15-36
获取节点的外部 IP
```

现在我们已经有了节点的外部 IP，访问 Web 服务器的格式与之前一样，即 `http://<节点的外部 IP>:<服务暴露的 NodePort>`；在我们这个例子中，就是 [`http://3.141.29.3:31747`](http://3.141.29.3:31747)。我们可以按照清单 15-37 所示进行访问。

```
shiva@wks01:~/git/myeks01$ curl 3.141.29.3:31747
curl: (28) Failed to connect to 3.141.29.3 port 31747 after 130711 ms: Connection timed out
shiva@wks01:~/git/myeks01$
清单 15-37
访问 Web 服务器
```

请记住，需要更新安全组以允许端口 `31747` 的入站流量，因此我们按图 15-1 所示进行更新。转到 EKS ➤ 集群 ➤ myeks01 ➤ 网络选项卡，然后点击“集群安全组”下的“安全组”，这将打开一个新的浏览器选项卡；在那里，选择“入站规则”选项卡。

![](img/529282_1_En_15_Fig1_HTML.jpg)

一张 Amazon AWS 控制台的截图，显示了安全组部分下的一个表格，提供了名称、组 ID、组名称、VPC ID 和所有者的详细信息。入站规则下的一个表格显示了安全组规则、IP 版本、类型、协议、端口范围和源。

图 15-1
编辑集群安全组的入站规则

注意只允许了 `30969` 端口，这是我们之前做的；由于这个新服务现在运行在端口 `:31747` 上，我们需要通过点击“编辑入站规则”，将 `:31747` 添加到开放端口列表中，如图 15-2 所示。

![](img/529282_1_En_15_Fig2_HTML.jpg)

一张截图展示了编辑入站规则的界面。它包含用于编辑类型、协议、端口范围、源和描述的设置。

图 15-2
添加新规则

与之前一样，点击“添加规则”，并填入以下详细信息：

类型：自定义 TCP

端口范围：`31747`

源：自定义，`0.0.0.0/0`

描述（可选）：service mynginx

然后点击“保存规则”来更新此安全组，现在它应该允许对运行我们 nginx 部署的 `:31747` 端口的入站规则。更新后的规则如图 15-3 所示。

![](img/529282_1_En_15_Fig3_HTML.jpg)

一张 Amazon AWS 控制台的截图，显示了安全组和入站规则的详细信息。顶部有一条消息说明入站安全组规则已成功修改。

图 15-3
更新后的入站规则，包括端口 `:31747`

一旦这个安全组更新完毕，我们可以重试我们的 `curl` 命令，如清单 15-38 所示。

```
curl 3.141.29.3:31747
shiva@wks01:~/git/myeks01$ curl 3.141.29.3:31747

Welcome to nginx!

Thank you for using nginx.

shiva@wks01:~/git/myeks01$
清单 15-38
访问运行在 AWS EKS 集群上的 nginx
```

我们也可以在浏览器中执行同样的操作，结果应该是一样的，尽管浏览器方式稍微用户友好一些，如图 15-4 所示。

![](img/529282_1_En_15_Fig4_HTML.jpg)

一张 Web 浏览器的截图，显示了 NGINX 的欢迎界面。标题下的一组文本说明 NGINX Web 服务器已成功安装。还有几个用于在线文档和商业支持的链接。

图 15-4
通过浏览器访问运行在 AWS EKS 集群上的 nginx

现在我们已经部署了一个 nginx 容器，并且可以从互联网访问它，我们观察到 `index.html` 是标准版本；我们需要将其从容器中外部化，这样我们就可以更新 `index.html`，而无需将 html 文件烧录到容器中，并在每次需要更改内容时替换它们。

问题在于，持久卷的底层存储机制从何而来？回想一下，在我们的 `microk8s` 实例中，我们只是在主机上创建了一个目录来充当持久化存储；这在 AWS EKS 实例中是行不通的，因为我们通常无法访问底层计算节点。

Kubernetes 支持多种底层存储机制，例如 NFS、iSCSI 或特定于云提供商的存储系统。

AWS 也为我们提供了几种不同的选项。

根据 [`https://aws.amazon.com/premiumsupport/knowledge-center/eks-persistent-storage/`](https://aws.amazon.com/premiumsupport/knowledge-center/eks-persistent-storage/) 上的 AWS 文档，我们有两种选择：我们可以使用 EBS 或 EFS 来提供持久化存储；在我们的案例中，我们将使用 EFS，因为它提供了一个类似于 NFS 的文件系统，我们可以在其上存储我们的 Web 内容（nginx html 文件）。

因此，我们应该部署 Amazon EFS CSI 驱动程序；这里的 CSI 代表容器存储接口 (Container Storage Interface)，这个驱动程序是让 Kubernetes 了解底层存储所必需的 – 可以将其想象为早期连接后端存储设备时光纤通道连接所需安装的驱动程序。



该驱动程序的详细规格和限制在此列出：[`https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html`](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)——就我们的目的而言，`EFS CSI`驱动程序即可满足需求。

由于我们决定使用`EFS`，我们将按照此处给出的说明进行操作：

[`https://aws.amazon.com/premiumsupport/knowledge-center/eks-persistent-storage/`](https://aws.amazon.com/premiumsupport/knowledge-center/eks-persistent-storage/)

首先，我们需要一个`IAM`角色，允许`CSI`驱动程序服务账号代表我们进行调用。我们可以按照清单 15-39 所示以及前述说明集中给出的方式，下载策略文件。

```bash
curl -o iam-policy-example.json https://raw.githubusercontent.com/kubernetes-sigs/aws-efs-csi-driver/v1.2.0/docs/iam-policy-example.json
shiva@wks01:~$ curl -o iam-policy-example.json https://raw.githubusercontent.com/kubernetes-sigs/aws-efs-csi-driver/v1.2.0/docs/iam-policy-example.json
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
Dload  Upload   Total   Spent    Left  Speed
0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--  100   732  100   732    0     0   3306      0 --:--:-- --:--:-- --:--:--  3312
shiva@wks01:~$
清单 15-39
下载 IAM 策略
```

您也可以编辑示例策略和/或自行创建，但遵循`DRY`（不要重复自己）原则，我们将直接使用既有的、非常适合我们使用场景的策略。然后，我们使用`aws iam create-policy`命令，借助上述输入文件创建`IAM`策略，如清单 15-40 所示。

```bash
aws iam create-policy \
--policy-name AmazonEKS_EFS_CSI_Driver_Policy \
--policy-document file://iam-policy-example.json
shiva@wks01:~$ aws iam create-policy \
--policy-name AmazonEKS_EFS_CSI_Driver_Policy \
--policy-document file://iam-policy-example.json
{
"Policy": {
"PolicyName": "AmazonEKS_EFS_CSI_Driver_Policy",
"PolicyId": "ANPAQAFVWO7YRV4CIXPPM",
"Arn": "arn:aws:iam::000381057009:policy/AmazonEKS_EFS_CSI_Driver_Policy",
"Path": "/",
"DefaultVersionId": "v1",
"AttachmentCount": 0,
"PermissionsBoundaryUsageCount": 0,
"IsAttachable": true,
"CreateDate": "2022-12-25T22:42:34+00:00",
"UpdateDate": "2022-12-25T22:42:34+00:00"
}
}
shiva@wks01:~$
清单 15-40
创建 CSI 驱动程序所需的 IAM 策略
```

策略已创建，策略`ID`和`ARN`作为该命令的输出给出。请记录好它们；我们稍后会用到。现在，我们将继续创建`iamserviceaccount`，其格式如清单 15-41 所示。

```bash
eksctl create iamserviceaccount \
--cluster my-cluster \
--namespace kube-system \
--name efs-csi-controller-sa \
--attach-policy-arn  \
--approve \
--region region-code
清单 15-41
创建所需 iamserviceaccount 的命令
```

参数`my-cluster`、`policy-arn`和`region`需要更新以匹配我们的`Kubernetes`集群实例；因此，该命令变为如清单 15-42 所示，我们还需要先将`EKS`集群与`AWS OIDC`提供者关联起来。

```bash
eksctl utils associate-iam-oidc-provider --region=us-east-2 --cluster=myeks01 --approve
eksctl create iamserviceaccount \
--cluster myeks01 \
--namespace kube-system \
--name efs-csi-controller-sa \
--attach-policy-arn arn:aws:iam::000381057009:policy/AmazonEKS_EFS_CSI_Driver_Policy \
--approve \
--region us-east-2
shiva-eks@wks01:~/eks$ eksctl utils associate-iam-oidc-provider --region=us-east-2 --cluster=myeks01 --approve
2023-08-27 17:19:04 [ℹ]  will create IAM Open ID Connect provider for cluster "myeks01" in "us-east-2"
2023-08-27 17:19:04 [✔]  created IAM Open ID Connect provider for cluster "myeks01" in "us-east-2"
shiva-eks@wks01:~/eks$
shiva@wks01:~$ eksctl create iamserviceaccount \
--cluster myeks01 \
--namespace kube-system \
--name efs-csi-controller-sa \
--attach-policy-arn arn:aws:iam::000381057009:policy/AmazonEKS_EFS_CSI_Driver_Policy \
--approve \
--region us-east-2 # 按回车
#### 系统开始输出，执行上述命令
2022-12-25 22:59:53 [ℹ]  1 existing iamserviceaccount(s) (kube-system/efs-csi-controller-sa) will be excluded
2022-12-25 22:59:53 [ℹ]  1 iamserviceaccount (kube-system/efs-csi-controller-sa) was included (based on the include/exclude rules)
2022-12-25 22:59:53 [!]  serviceaccounts that exist in Kubernetes will be excluded, use --override-existing-serviceaccounts to override
2022-12-25 22:59:53 [ℹ]  1 task: {
2 sequential sub-tasks: {
create IAM role for serviceaccount "kube-system/efs-csi-controller-sa",
create serviceaccount "kube-system/efs-csi-controller-sa",
} }2022-12-25 22:59:53 [ℹ]  building iamserviceaccount stack "eksctl-myeks01-addon-iamserviceaccount-kube-system-efs-csi-controller-sa"
2022-12-25 22:59:54 [ℹ]  deploying stack "eksctl-myeks01-addon-iamserviceaccount-kube-system-efs-csi-controller-sa"
2022-12-25 22:59:54 [ℹ]  waiting for CloudFormation stack "eksctl-myeks01-addon-iamserviceaccount-kube-system-efs-csi-controller-sa"
2022-12-25 23:00:24 [ℹ]  waiting for CloudFormation stack "eksctl-myeks01-addon-iamserviceaccount-kube-system-efs-csi-controller-sa"
2022-12-25 23:00:24 [ℹ]  created serviceaccount "kube-system/efs-csi-controller-sa"
shiva@wks01:~$
清单 15-42
为 CSI 驱动程序创建 iamserviceaccount
```

从清单 15-42 的输出部分，我们可以观察到`IAM`服务账号是通过一个`CloudFormation`堆栈创建的，并且命令已完成。我们通过`eksctl`执行的大多数操作都会导致创建一个`CloudFormation`堆栈并执行，因此将来如果需要，您始终可以进入`CloudFormation`堆栈并读取执行日志。

我们可以通过清单 15-43 所示的命令，验证`IAM`服务账号是否已在`kube-system`命名空间中创建。

```bash
kubectl get serviceaccounts --namespace kube-system --field-selector metadata.name=efs-csi-controller-sa
shiva@wks01:~$ kubectl get serviceaccounts --namespace kube-system --field-selector metadata.name=efs-csi-controller-sa
NAME                    SECRETS   AGE
efs-csi-controller-sa   1         6h18m
shiva@wks01:~$
清单 15-43
确认服务账号已创建
```

我们还可以通过描述该服务账号来确认注解是否已完成，如清单 15-44 所示。


`kubectl describe serviceaccount efs-csi-controller-sa --namespace kube-system`

```
shiva@wks01:~$ kubectl describe serviceaccount efs-csi-controller-sa --namespace kube-system
Name:                efs-csi-controller-sa
Namespace:           kube-system
Labels:              app.kubernetes.io/managed-by=eksctl
app.kubernetes.io/name=aws-efs-csi-driver
Annotations:         eks.amazonaws.com/role-arn: arn:aws:iam::000381057009:role/eksctl-myeks01-addon-iamserviceaccount-kube-Role1-15QIY5YYT6E9K
Image pull secrets:  
Mountable secrets:   efs-csi-controller-sa-token-fntd5
Tokens:              efs-csi-controller-sa-token-fntd5
Events:              
shiva@wks01:~$
清单 15-44
确认注解已注册
```

**注意**

该注解包含的是角色 ARN（Amazon 资源名称），而非我们在步骤 1 中创建的策略 ARN；当我们运行`eksctl`命令时，它创建了该角色，获取了该角色的 ARN，并为我们做了注解。

下一步是安装 Amazon EFS 驱动程序；我们有三种选择：(1) 通过 Helm 图表，(2) 使用私有注册表的清单文件，以及(3) 使用公共注册表的清单文件。在我们的示例中，我们将使用选项 3。

使用清单 15-45 所示的命令，下载清单文件并将其保存为`public-ecr-driver.yaml`文件。

```
kubectl kustomize \
"github.com/kubernetes-sigs/aws-efs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.4" > public-ecr-driver.yaml
shiva-eks@wks01:~/eks$ kubectl kustomize "github.com/kubernetes-sigs/aws-efs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.6" > public-ecr-driver.yaml
#### Warning: 'bases' is deprecated. Please use 'resources' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
shiva-eks@wks01:~/eks$
清单 15-45
下载 EFS 驱动程序
```

然后，我们应用该文件以将 Amazon EFS 驱动程序安装到集群上，如清单 15-46 所示。

```
kubectl apply -f public-ecr-driver.yaml
shiva@wks01:~/git/myeks01$ kubectl apply -f public-ecr-driver.yaml
serviceaccount/efs-csi-node-sa created
clusterrole.rbac.authorization.k8s.io/efs-csi-external-provisioner-role created
clusterrolebinding.rbac.authorization.k8s.io/efs-csi-provisioner-binding created
deployment.apps/efs-csi-controller created
Warning: spec.template.spec.nodeSelector[beta.kubernetes.io/os]: deprecated since v1.14; use "kubernetes.io/os" instead
daemonset.apps/efs-csi-node created
csidriver.storage.k8s.io/efs.csi.aws.com unchanged
shiva@wks01:~/git/myeks01$
shiva-eks@wks01:~/eks$ kubectl apply -f public-ecr-driver.yaml
Warning: resource serviceaccounts/efs-csi-controller-sa is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by kubectl apply. kubectl apply should only be used on resources created declaratively by either kubectl create --save-config or kubectl apply. The missing annotation will be patched automatically.
serviceaccount/efs-csi-controller-sa configured
serviceaccount/efs-csi-node-sa created
clusterrole.rbac.authorization.k8s.io/efs-csi-external-provisioner-role created
clusterrole.rbac.authorization.k8s.io/efs-csi-node-role created
clusterrolebinding.rbac.authorization.k8s.io/efs-csi-node-binding created
clusterrolebinding.rbac.authorization.k8s.io/efs-csi-provisioner-binding created
deployment.apps/efs-csi-controller created
daemonset.apps/efs-csi-node created
csidriver.storage.k8s.io/efs.csi.aws.com configured
shiva-eks@wks01:~/eks$
清单 15-46
在集群上创建 EFS 驱动程序
```

使用清单 15-47 所示的命令，删除 EBS 驱动程序 Pod（如果有）。

```
kubectl delete pods \
-n kube-system \
-l=app=ebs-csi-controller
清单 15-47
删除 ebs-csi-controller Pod（如果有）
```

现在，我们可以继续开始设置 EFS 文件系统并进行测试。首先，我们需要创建一个授予 NFS 访问权限的安全组，因为 EFS 基于 NFS v4 协议运行。^(⁸) 让我们获取集群所在 VPC 的`vpc-id`，因为 EFS 也应在同一 VPC 内设置，如清单 15-48 所示。

```
aws eks describe-cluster --name myeks01 --query "cluster.resourcesVpcConfig.vpcId" --output text
shiva@wks01:~/git/myeks01$ aws eks describe-cluster --name myeks01 --query "cluster.resourcesVpcConfig.vpcId" --output text
vpc-0170477d07283a976
shiva@wks01:~/git/myeks01$
清单 15-48
获取需要设置 EFS 的 VPC ID
```

现在我们需要该 VPC 内正在使用的 CIDR 块；我们可以通过清单 15-49 所示的命令获取它。

```
aws ec2 describe-vpcs --vpc-ids vpc-0170477d07283a976 --query "Vpcs[].CidrBlock" --output text
shiva@wks01:~/git/myeks01$ aws ec2 describe-vpcs --vpc-ids vpc-0170477d07283a976 --query "Vpcs[].CidrBlock" --output text
172.31.0.0/16
shiva@wks01:~/git/myeks01$
清单 15-49
获取我们 VPC 的 CIDR
```

现在创建安全组，这需要我们事先知道 VPC ID，使用清单 15-50 中的命令。

```
aws ec2 create-security-group --description efs-test-sg --group-name efs-sg --vpc-id vpc-0170477d07283a976
shiva@wks01:~/git/myeks01$ aws ec2 create-security-group --description efs-test-sg --group-name efs-sg --vpc-id vpc-0170477d07283a976
sg-0799e325100e750b8
shiva@wks01:~/git/myeks01$
清单 15-50
创建安全组
```

安全组已创建；记下安全组 ID，下一个命令需要通过该组授予 NFS 访问权限，该命令将需要这个 ID，如清单 15-51 所示。

```
aws ec2 authorize-security-group-ingress --group-id sg-0799e325100e750b8 --protocol tcp --port 2049 --cidr 172.31.0.0/16
#使用上面命令获取的 CIDR 以及新创建的安全组的-group-id，端口 2049 保持不变，即 NFS 端口。
{
"Return": true,
"SecurityGroupRules": [
{
"SecurityGroupRuleId": "sgr-01ed191f59cb54771",
"GroupId": "sg-0799e325100e750b8",
"GroupOwnerId": "000381057009",
"IsEgress": false,
"IpProtocol": "tcp",
"FromPort": 2049,
"ToPort": 2049,
"CidrIpv4": "172.31.0.0/16"
}
]
}
清单 15-51
向安全组添加入站规则

注意系统输出，其中`Return`字段为`true` – 已授予访问权限！接下来，创建实际的 EFS 文件系统，如清单 15-52 所示。

```
aws efs create-file-system --creation-token eks-efs
shiva@wks01:~/git/myeks01$ aws efs create-file-system --creation-token eks-efs
{
"OwnerId": "000381057009",
"CreationToken": "eks-efs",
"FileSystemId": "fs-013a347478dfa307c",
"FileSystemArn": "arn:aws:elasticfilesystem:us-east-2:000381057009:file-system/fs-013a347478dfa307c",
"CreationTime": "2022-12-25T18:20:29+00:00",
"LifeCycleState": "creating",
"NumberOfMountTargets": 0,
"SizeInBytes": {
"Value": 0,
"ValueInIA": 0,
"ValueInStandard": 0
},
"PerformanceMode": "generalPurpose",
"Encrypted": false,
"ThroughputMode": "bursting",
"Tags": []
}
清单 15-52
创建 EFS 文件系统
```

在创建 EFS 文件系统的同时，我们可以快速执行另一项任务。我们需要将`AmazonEFSCSIDriverPolicy`添加到角色`myAWSEKSNodeRole`；这样做是必需的，以便节点组中的节点能够访问基于 EFS 的文件系统。转到 IAM ➤ 角色 ➤ `myAWSEKSNodeRole` ➤ 附加策略。

![一张标题为“my a w s E K S node role”的截图，显示了摘要和权限策略。摘要包括创建日期、ARN 和实例配置文件 ARN。权限策略表示您可以附加最多 10 个托管策略。右侧显示了“附加策略”选项。](img/529282_1_En_15_Figa_HTML.png)


在`Filter Policies`搜索框中输入`EFSCSI`；结果会显示`AmazonEFSCSIDriverPolicy`，选中它，然后点击“Add permissions”。

![](img/529282_1_En_15_Figb_HTML.jpg)

该截图展示了将策略附加到 AWS EKS 节点角色的界面。它显示了所选定的策略名称`AmazonEFSCSIDriverPolicy`，以及其类型和描述。底部的`Add Permissions`按钮已标示。

如果根据`LifeCycleState`字段的值，文件系统仍处于“creating”状态，那么正好可以去喝杯咖啡。

片刻之后……我们的文件系统就可以使用了！我们可以通过执行清单 15-53 中的命令来确认`EFS`文件系统已准备就绪。

```
aws efs describe-file-systems --file-system-id fs-013a347478dfa307c
shiva@wks01:~/git/myeks01$ aws efs describe-file-systems --file-system-id fs-013a347478dfa307c
{
"FileSystems": [
{
"OwnerId": "000381057009",
"CreationToken": "eks-efs",
"FileSystemId": "fs-013a347478dfa307c",
"FileSystemArn": "arn:aws:elasticfilesystem:us-east-2:000381057009:file-system/fs-013a347478dfa307c",
"CreationTime": "2022-12-25T18:20:29+00:00",
"LifeCycleState": "available",
"NumberOfMountTargets": 1,
"SizeInBytes": {
"Value": 1255424,
"Timestamp": "2022-12-27T00:22:16+00:00",
"ValueInIA": 0,
"ValueInStandard": 1255424
},
"PerformanceMode": "generalPurpose",
"Encrypted": false,
"ThroughputMode": "bursting",
"Tags": []
}
]
}
shiva@wks01:~/git/myeks01$
清单 15-53
描述并确认 EFS 文件系统已准备就绪
```

记下清单 15-53 输出中的`FileSystemId`；我们稍后会用到它。

### 使用 EKS 集群测试 EFS

我们现在将通过两种方式进行测试：第一种是 Amazon KT 文章的方法，然后是我们的方法——将其挂载到我们的`nginx`服务器上！

AWS KT 方法：

Amazon KT 文章中给出的示例要求我们使用仓库中的示例，因此我们需要克隆仓库，如清单 15-54 所示。

> **注意**
> 此示例要求我们的 Linux 工作站上安装了`git`二进制文件；如果尚未安装，请使用操作系统包管理器，或者从[`https://git-scm.com/downloads`](https://git-scm.com/downloads)下载。

```
git clone https://github.com/kubernetes-sigs/aws-efs-csi-driver.git
shiva@wks01:~/git/myeks01$ git clone https://github.com/kubernetes-sigs/aws-efs-csi-driver.git
Cloning into 'aws-efs-csi-driver'...
remote: Enumerating objects: 14907, done.
remote: Counting objects: 100% (223/223), done.
remote: Compressing objects: 100% (134/134), done.
remote: Total 14907 (delta 95), reused 166 (delta 66), pack-reused 14684
Receiving objects: 100% (14907/14907), 15.50 MiB | 22.57 MiB/s, done.
Resolving deltas: 100% (7145/7145), done.
shiva@wks01:~/git/myeks01$
清单 15-54
克隆 Amazon aws-efs-csi-driver 仓库
```

示例位于清单 15-55 所示的文件夹内；请切换到该文件夹。

```
cd aws-efs-csi-driver/examples/kubernetes/multiple_pods/
shiva@wks01:~/git/myeks01$ cd aws-efs-csi-driver/examples/kubernetes/multiple_pods/
shiva@wks01:~/git/myeks01/aws-efs-csi-driver/examples/kubernetes/multiple_pods$
清单 15-55
切换到示例文件夹
```

使用你喜欢的编辑器，编辑`specs/pv.yaml`文件，并将`specs.csi.volumeHandle`字段的值更新为之前创建 EFS 文件系统时获得的`FileSystemId`值（即清单 15-56 中的最后一行）。

```
apiVersion: v1
kind: PersistentVolume
metadata:
name: efs-pv
spec:
capacity:
storage: 5Gi
volumeMode: Filesystem
accessModes:
- ReadWriteMany
persistentVolumeReclaimPolicy: Retain
storageClassName: efs-sc
csi:
driver: efs.csi.aws.com
volumeHandle: fs-013a347478dfa307c
清单 15-56
更新 volumeHandle 字段值后的 specs/pv.yaml 文件内容
```

同样，请注意更新后的`volumeHandle`字段值。

文件已准备好；保存、退出，然后应用！

> **注意**
> AWS 示例目录`specs/`中有多个文件；所有文件都需要被应用。因此，与其逐个部署文件，不如像清单 15-57 所示，通过指向目录而不是目录内的单个文件来让`kubernetes`应用该目录中的所有文件。

```
kubectl apply -f specs/
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$ kubectl apply -f specs/
persistentvolumeclaim/efs-claim created
pod/app1 created
pod/app2 created
persistentvolume/efs-pv created
storageclass.storage.k8s.io/efs-sc created
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$
清单 15-57
应用 AWS 示例中的部署文件
```

我们可以看到`storageclass`、`PV`、`PVC`和`pod`一次性全部创建完成！

现在，大约一分钟后，我们可以检查任一 pod 中的`/data/out1.txt`文件，让 pod 有时间写入时间戳，如清单 15-58 所示。

```
kubectl exec -it app1 -- tail /data/out1.txt
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$ kubectl exec -it app1 -- tail /data/out1.txt
Tue Dec 27 00:50:40 UTC 2022
Tue Dec 27 00:50:45 UTC 2022
Tue Dec 27 00:50:50 UTC 2022
清单 15-58
从 pod/app1 中查看位于 EFS 存储的/data/目录下的日志文件尾部
```

让我们对`pod/app2`也进行同样的操作，如清单 15-59 所示。



```
kubectl exec -it app2 -- tail /data/out1.txt
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$ kubectl exec -it app2 -- tail /data/out1.txt
Tue Dec 27 00:50:40 UTC 2022
Tue Dec 27 00:50:45 UTC 2022
Tue Dec 27 00:50:50 UTC 2022
Tue Dec 27 00:50:55 UTC 2022
Tue Dec 27 00:51:00 UTC 2022
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$
```
清单 15-59：追踪 pod/app2 中位于 `/data/` 目录下的日志文件，该目录存储在 EFS 中

两个 Pod 都在向文件 `/data/out1.txt` 写入时间戳，但这作用不大，因为很难区分哪个 Pod 写入了哪些条目。

由于这是 EFS，也就是 NFS，我们从 pod/app1 向 `/data/` 写入的任何内容，都应该能在 pod/app2 的 `/data` 文件夹中看到，因为它们都指向同一个 EFS。现在，我们从 pod/app1 向该文件写入其他内容，以确认能从 pod/app2 看到此输出，如清单 15-60 所示。

```
kubectl exec -it app1 -- /bin/sh -c 'echo "this is pod1/app1 writing" >> /data/out1.txt'
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$ kubectl exec -it app1 -- /bin/sh -c 'echo "this is pod1/app1 writing" >> /data/out1.txt'
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$
```
清单 15-60：从 app/pod1 写入自定义消息

等待 10 到 20 秒后，为 pod2 写入相同的消息（进行相应更新），如清单 15-61 所示。

```
kubectl exec -it app2 -- /bin/sh -c 'echo "this is pod2/app2 writing" >> /data/out1.txt'
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$ kubectl exec -it app2 -- /bin/sh -c 'echo "this is pod2/app2 writing" >> /data/out1.txt'
```
清单 15-61：从 app/pod2 写入自定义消息

现在，我们可以从两个 Pod 追踪该文件，并使用与之前相同的命令验证内容是否按预期显示，如清单 15-62 和 15-63 所示。

```
kubectl exec -it app2 -- tail /data/out1.txt
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$ kubectl exec -it app2 -- tail /data/out1.txt
Tue Dec 27 00:51:35 UTC 2022
Tue Dec 27 00:51:40 UTC 2022
this is pod1/app1 writing
Tue Dec 27 00:51:45 UTC 2022
Tue Dec 27 00:51:50 UTC 2022
Tue Dec 27 00:51:55 UTC 2022
this is pod2/app2 writing
Tue Dec 27 00:52:00 UTC 2022
Tue Dec 27 00:52:05 UTC 2022
Tue Dec 27 00:52:10 UTC 2022
```
清单 15-63：从 pod/app2 观察到的结果

```
kubectl exec -it app1 -- tail /data/out1.txt
shiva@wks01:~/git/myeks01/aws-efs-csi-driver.orig/examples/kubernetes/multiple_pods$ kubectl exec -it app1 -- tail /data/out1.txt
Tue Dec 27 00:51:25 UTC 2022
Tue Dec 27 00:51:30 UTC 2022
Tue Dec 27 00:51:35 UTC 2022
Tue Dec 27 00:51:40 UTC 2022
this is pod1/app1 writing
Tue Dec 27 00:51:45 UTC 2022
Tue Dec 27 00:51:50 UTC 2022
Tue Dec 27 00:51:55 UTC 2022
this is pod2/app2 writing
Tue Dec 27 00:52:00 UTC 2022
```
清单 15-62：从 pod/app1 观察到的结果

从两个 Pod 中，我们都能看到写入的消息，这表明 EFS 文件系统已挂载到两个 Pod 上，并在它们之间共享！现在，是时候为我们的 nginx Pod 重新配置这个 PV 了！

### 使用 EFS 提供 nginx 内容

我们将保持 PVC 和 PV 不变，并让我们的 nginx Pod 使用它们。首先，删除我们的 mydeployment（nginx）—— 这是为了确保无误，因为我们将使用 PVC 重新启动它们，如清单 15-64 所示。

```
kubectl delete deployment/mydeployment
shiva@wks01:~/git/myeks01$ kubectl delete deployment/mydeployment
deployment.apps "mydeployment" deleted
shiva@wks01:~/git/myeks01$
```
清单 15-64：删除旧的 mydeployment

更新后的 `mydeployment.yaml` 文件包含了 PVC 字段，如清单 15-65 所示；这与之前在 microk8s 示例中的做法非常相似。由于 microk8s 和 EKS 都是 Kubernetes 的实现，部署文件的语法保持一致。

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
image: nginx
volumeMounts:
- name: persistent-storage
mountPath: /usr/share/nginx/html
volumes:
- name: persistent-storage
persistentVolumeClaim:
claimName: efs-claim
```
清单 15-65：更新了 PVC 字段后的 `mydeployment-eks-pvc.yaml` 内容

请注意此部署将使用的挂载路径和卷；我们只是重用了之前示例中的卷。回想一下，EFS 仍然通过 pod/app1 挂载着；我们将利用它来写入我们的 `index.html` 文件，如清单 15-66 所示。请注意那些烦人的单引号和双引号；它们必须出现在准确的位置，此命令才能按清单 15-66 所示的方式工作。

```
kubectl exec -it app1 -- /bin/sh -c 'echo "Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx! How cool, eh!" > /data/index.html'
shiva@wks01:~$ kubectl exec -it app1 -- /bin/sh -c 'echo "Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx! How cool, eh!" > /data/index.html'
shiva@wks01:~$
```
清单 15-66：通过现有 Pod 创建 `index.html` 文件

现在，我们可以重新部署 `mydeployment-eks-pvc.yaml` 文件，如清单 15-67 所示。

```
kubectl apply -f mydeployment-eks-pvc.yaml
shiva@wks01:~/git/myeks01$ kubectl apply -f mydeployment-eks-pvc.yaml
deployment.apps/mydeployment created
shiva@wks01:~/git/myeks01$
```
清单 15-67：部署包含 PVC 的 `mydeployment-eks-pvc.yaml`

回想一下节点端口的外部 IP，我们可以使用相同的 URL 访问我们的 nginx 网站（在我的例子中是 `http://3.141.29.3:31747`），瞧！网站正在提供来自 EFS `index.html` 文件的内容，如图 15-5 所示。

![](img/529282_1_En_15_Fig5_HTML.jpg)

图 15-5：浏览器显示我们在 EFS 中创建的 `index.html` 内容

为了进一步证实这一点，可以对 `index.html` 进行编辑；不进行其他任何更改。我们应该能在浏览器上看到更新后的内容，所以让我们对 `index.html` 文件进行一次更改并刷新页面；再次使用现有的 Pod 来更新此文件，使用清单 15-68 中所示的命令。



```bash
kubectl exec -it app1 -- /bin/sh -c 'echo "Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx!  we just inserted brs in this file How cool, eh!" > /data/index.html'
```

```text
shiva@wks01:~$ kubectl exec -it app1 -- /bin/sh -c 'echo "Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx!  we just inserted brs in this file How cool, eh!" > /data/index.html'
shiva@wks01:~$
清单 15-68
更新 index.html 文件
```

刷新浏览器，新的输出如图 15-6 所示。

![A screenshot of a web browser exhibits a few lines of text, which read that this content is served to you by the E F S that is mounted on this pod that is running this n g i n x. We just inserted b r s in this file.](img/529282_1_En_15_Fig6_HTML.jpg)

**图 15-6**  
浏览器显示更新后的`index.html`内容

很好！为了进一步测试，我们可以删除 Pod 并让 Deployment 重新创建 Pod。这次，由于持久化特性，`index.html`来自 EFS，该 EFS 在 Pod 创建时被挂载到 Pod 上，因此信息不会丢失；我们来测试一下。

首先删除 Pod 并让它自动重新创建（测试持久化），如清单 15-69 所示。

```bash
kubectl get pods
kubectl delete pod mydeployment-559c5c446b-9jgfm
sleep 30; kubectl get pods
```

```text
shiva@wks01:~$ kubectl get pods
NAME                            READY   STATUS    RESTARTS   AGE
app1                            1/1     Running   0          36m
app2                            1/1     Running   0          36m
mydeployment-559c5c446b-9jgfm   1/1     Running   0          5m54s
primeornot-79f775bb8c-7vc5n     1/1     Running   0          42d
shiva@wks01:~$
#### 上述显示了 Pod 名称，接下来删除它们
shiva@wks01:~$ kubectl delete pod mydeployment-559c5c446b-9jgfm
pod "mydeployment-559c5c446b-9jgfm" deleted
#### 等待片刻，检查 Pod 是否已重新创建
shiva@wks01:~/git/myeks01/aws-efs-csi-driver/examples/kubernetes/multiple_pods/specs$ sleep 30; kubectl get pods
NAME                            READY   STATUS    RESTARTS   AGE
app1                            1/1     Running   0          37m
app2                            1/1     Running   0          37m
mydeployment-559c5c446b-jbcpk   1/1     Running   0          50s
primeornot-79f775bb8c-7vc5n     1/1     Running   0          42d
shiva@wks01:~/git/myeks01/aws-efs-csi-driver/examples/kubernetes/multiple_pods/specs$
清单 15-69
获取 Pod 名称并删除 Pod 以测试持久化
```

从清单 15-69 的输出可以看出，Pod 已自动重新创建；现在检查浏览器，输出如图 15-7 所示。

![A screenshot of a web browser exhibits a few lines of text, which read that this content is served to you by the E F S that is mounted on this pod that is running this n g i n x. We just inserted b r s in this file.](img/529282_1_En_15_Fig7_HTML.jpg)

**图 15-7**  
浏览器显示 Pod 重新创建后更新后的`index.html`内容

这证实了持久化按预期工作；非常酷，确实如此！

## 总结

在本章中，我们了解了如何在 AWS EKS 中实现持久化：通过创建 EFS，将该 EFS 挂载到基于 EKS 的集群，然后在工作负载中使用该文件系统。这一概念可以扩展到生产工作负载，在生产环境中，您需要将事务性数据存储在持久化层上。无论持久化/持久存储由 EFS 还是 EBS 支持，其概念都是相同的。EKS 需要插件才能使用存储层；一旦插件配置好，工作负载就可以使用 Kubernetes 的常规 PV 和 PVC 概念来访问该存储。

AWS 的妙处在于 EFS 和 EBS 的弹性特性依然适用；您可以在不必担心存储空间不足的情况下扩展工作负载。这些 EBS 和/或 EFS 卷可以按需扩展，从而为 Kubernetes 工程师减轻负担。

在下一章中，我们将学习 Ingress 和 Ingress 控制器；对于需要利用负载均衡技术实现容错的生产级工作负载来说，这些是重要的主题。

# 16. 网络与 Ingress

在本章中，我们将学习应用于 AWS EKS 的网络和 Ingress 概念。这很重要，因为当今世界的大多数应用程序都面向互联网且紧密互联，尤其是随着微服务的普及。Kubernetes 是一个托管众多微服务的优秀平台，允许每个微服务随着事务需求的变化而扩展或缩减。网络和 Ingress 是集群设置和运行的重要组成部分。



## 通过 NodePort 暴露服务的问题

到目前为止，我们一直将 Web 应用暴露为`NodePort`服务，并通过公式`http://<节点外部 IP>:<应用 NodePort>`来访问它们；只要节点的外部 IP 不变，这种方式就能正常工作。

但这并非一个可靠的保证，因为节点可能会离线，集群可能会调配新节点，Pod 也可能会迁移到其他节点，这意味着我们无法将节点的外部 IP 作为 Web 应用的长期有效 IP 来发布。

为了说明这个问题，我们来做一个简单的实验：删除`primeornot`应用所在的节点组，并重新创建一个新的节点组，强制我们的集群将部署迁移到新节点上。这意味着节点的外部 IP 将会改变，我们将无法再通过旧的节点 IP 地址访问我们的应用。

让我们继续使用上一章中的 nginx 示例。

创建一个新的节点组，以替代我们即将删除的节点和节点组，这样工作负载将会迁移；命令格式如下：

```
aws eks create-nodegroup \
--cluster-name myeks01 \
--nodegroup-name myng02 \
--subnets subnet-046606aaf23a20416 subnet-068ac163d2cbd074b subnet-0f03119b46d02a63a \
--instance-types t3.medium \
--scaling-config minSize=1,maxSize=2,desiredSize=1 \
--ami-type AL2_x86_64 \
--node-role arn:aws:iam::000381057009:role/myAmazonEKSNodeRole
```

各选项的含义如下：

*   `--cluster-name` 指定我们要在其中创建节点组的集群。
*   `--nodegroup-name` 是要创建的新节点组的提议名称。
*   `--subnets` 是我们 VPC 中三个公共子网 ID 的列表，因为在本练习中我们只使用公共子网。
*   `--instance-types` 是要启动的计算实例列表；我们使用的是 `t3.medium`。
*   `--scaling-config` 是节点组的扩缩容配置；我们选择保持在一到两个节点之间。
*   `--node-role` 是我们之前创建的 `EKSNodeRole` 的 ARN。

该命令的执行过程如代码清单 16-1 所示。

```
aws eks create-nodegroup --cluster-name myeks01 --nodegroup-name myEKSNodeGroup02 --subnets subnet-046606aaf23a20416 subnet-068ac163d2cbd074b subnet-0f03119b46d02a63a --instance-types t3a.medium --scaling-config minSize=1,maxSize=2,desiredSize=1 --ami-type AL2_x86_64 --node-role arn:aws:iam::000381057009:role/myAWSEKSNodeRole
shiva-eks@wks01:~/eks$ aws eks create-nodegroup --cluster-name myeks01 --nodegroup-name myEKSNodeGroup02 --subnets subnet-046606aaf23a20416 subnet-068ac163d2cbd074b subnet-0f03119b46d02a63a --instance-types t3a.medium --scaling-config minSize=1,maxSize=2,desiredSize=1 --ami-type AL2_x86_64 --node-role arn:aws:iam::000381057009:role/myAWSEKSNodeRole
{
    "nodegroup": {
        "nodegroupName": "myEKSNodeGroup02",
        "nodegroupArn": "arn:aws:eks:us-east-2:000381057009:nodegroup/myeks01/myEKSNodeGroup02/dcc51c1a-47f2-f3f4-feae-b93bc0015a99",
        "clusterName": "myeks01",
        "version": "1.27",
        "releaseVersion": "1.27.3-20230816",
        "createdAt": "2023-08-27T18:14:44.223000+00:00",
        "modifiedAt": "2023-08-27T18:14:44.223000+00:00",
        "status": "CREATING",
        "capacityType": "ON_DEMAND",
        "scalingConfig": {
            "minSize": 1,
            "maxSize": 2,
            "desiredSize": 1
        },
        "instanceTypes": [
            "t3a.medium"
        ],
        "subnets": [
            "subnet-046606aaf23a20416",
            "subnet-068ac163d2cbd074b",
            "subnet-0f03119b46d02a63a"
        ],
        "amiType": "AL2_x86_64",
        "nodeRole": "arn:aws:iam::000381057009:role/myAWSEKSNodeRole",
        "diskSize": 20,
        "health": {
            "issues": []
        },
        "updateConfig": {
            "maxUnavailable": 1
        },
        "tags": {}
    }
}
shiva-eks@wks01:~/eks$
代码清单 16-1
通过 AWS CLI 创建新节点组
```

现在我们已经启动了一个任务来创建名为`myEKSNodeGroup02`的新节点组，接下来可以删除名为`myEKSNodeGroup01`的现有节点组，以便工作负载进行迁移；删除命令如代码清单 16-2 所示。

```
aws eks delete-nodegroup --cluster-name myeks01 --nodegroup-name myEKSNodeGroup01
shiva-eks@wks01:~/eks$ aws eks delete-nodegroup --cluster-name myeks01 --nodegroup-name myEKSNodeGroup01
{
    "nodegroup": {
        "nodegroupName": "myEKSNodeGroup01",
        "nodegroupArn": "arn:aws:eks:us-east-2:000381057009:nodegroup/myeks01/myEKSNodeGroup01/58c51a92-a13a-cbb7-b29b-57a56b40843d",
        "clusterName": "myeks01",
        "version": "1.27",
        "releaseVersion": "1.27.3-20230816",
        "createdAt": "2023-08-27T03:59:09.596000+00:00",
        "modifiedAt": "2023-08-27T18:16:00.299000+00:00",
        "status": "DELETING",
        "capacityType": "ON_DEMAND"
    }
}
shiva-eks@wks01:~/eks$
代码清单 16-2
删除节点组 myEKSNodeGroup01
```

代码清单 16-2 中的输出显示节点组的状态为`DELETING`；我们也可以从 AWS 控制台确认这一点，如图 16-1 所示。

![](img/529282_1_En_16_Fig1_HTML.jpg)

一张截图，显示了一个包含两个节点组详细信息的表格。列标题包括组名、期望大小、A M I 发行版本、启动模板和状态。组 1 的状态显示为正在删除，而组 2 的状态显示为活动。

图 16-1
节点组的状态

在`myng02`节点组创建完成后，我们可以通过描述节点来找出其外部 IP，如代码清单 16-3 所示。

```
kubectl get nodes
kubectl describe node ip-172-31-45-58.us-east-2.compute.internal | grep -i [E]xternalIP
shiva@wks01:~$ kubectl get nodes
NAME                                          STATUS   ROLES    AGE     VERSION
ip-172-31-46-137.us-east-2.compute.internal   Ready   <none>   3d23h   v1.22.15-eks-fb459a0
shiva-eks@wks01:~/eks$ kubectl describe node ip-172-31-45-58.us-east-2.compute.internal | grep -i [E]xternalIP
ExternalIP:   52.15.199.187
shiva-eks@wks01:~/eks$
代码清单 16-3
描述节点
```

由于 Kubernetes 会将我们的部署重新部署到这个新节点上，我们的`primeornot`服务应该运行在这个新 IP 的`30969`端口上，我们可以通过旧的公式`http://<节点外部 IP>:<应用的 NodePort>`来访问它；因此，在我们的例子中，它将是`http://52.14.201.94:30969`；这可以通过图 16-2 得到确认。

![](img/529282_1_En_16_Fig2_HTML.jpg)

一张网页截图，地址栏中显示了一系列数字。屏幕上的文字说明该 Restful 服务将判断给定的数字是否为质数。它提供了两个 URL 作为示例，以及一个记录问题的链接。

图 16-2
使用新的节点外部 IP 地址访问应用

然而，这给应用带来了一个问题：每次我们更新节点组/节点（因为节点的外部 IP 会改变），我们都需要找到那个 IP 来访问我们的服务，这对于需要一致 DNS 名称/IP 地址的生产型应用来说是不利的。

此外，如果节点是在私有子网上启动的，它们可能也没有外部 IP 地址。那么，我们该如何解决这个问题呢？



## 解决方案：Ingress 和 LoadBalancer

欢迎来到 Ingress 和 LoadBalancer 服务。在 Kubernetes 中，通常使用 Ingress 和/或 LoadBalancer 结构来暴露服务。

首先，我们将了解 Ingress 结构。根据 [`https://kubernetes.io/docs/concepts/services-networking/ingress/`](https://kubernetes.io/docs/concepts/services-networking/ingress/) 上的 Kubernetes 文档，Ingress 被定义为“一个管理集群中服务的外部访问的 API 对象，通常是 HTTP。”并且“Ingress 将来自集群外部的 HTTP 和 HTTPS 路由暴露给集群内的服务。”

因此，在其最简单的形式中，Ingress 依赖一个 ingress 控制器和一组路由规则，以允许外部访问集群内运行的服务。

与前面章节不同，在本章中，我们将使用 Ingress 控制器暴露服务。我们将在 `microk8s` Kubernetes 环境中开始操作。

### 在 `microk8s` 服务上进行连接测试

在启用 `microk8s` Kubernetes 上的 ingress 控制器之前，让我们从不同位置（即集群网络内、Pod 内等）连接到 web 服务器，以研究连接在何处有效、在何处无效，以及 ingress 和 ingress 控制器如何帮助实现从集群外部到集群内部的连接。

为此，首先检查当前部署，如清单 16-4 所示。

```
microk8s kubectl get deployments
shiva@wks01:~$ microk8s kubectl get deployments
No resources found in default namespace.
shiva@wks01:~$
清单 16-4
列出 microk8s 中的部署
```

回想一下，我们在清理 PVC 和 PV 时删除了 `microk8s` 中的所有部署。我们可以快速重新创建它们，使我们的 nginx web 服务器重新上线，以便尝试使用 LoadBalancer 服务的访问方法。我们使用清单 16-5 中给出的命令执行此操作。

```
microk8s kubectl apply -f pv.yaml
microk8s kubectl apply -f pvc.yaml
microk8s kubectl apply -f mynginx-pvc.yaml
microk8s kubectl get service
curl -L localhost:32614
shiva@:~$ microk8s kubectl apply -f pv.yaml
persistentvolume/nginxdata created
shiva@:~$
shiva@:~$ microk8s kubectl apply -f pvc.yaml
persistentvolumeclaim/webcontent created
shiva@wks01:~$ microk8s kubectl apply -f mynginx-pvc.yaml
deployment.apps/mydeployment created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get service
NAME         TYPE          CLUSTER-IP     EXTERNAL-IP  PORT(S)       AGE
kubernetes   ClusterIP     10.152.183.1          443/TCP       29h
myservice    LoadBalancer  10.152.183.43      80:32614/TCP  153m
shiva@wks01:~$
shiva@wks01:~$ curl -L localhost:32614

new title

new content

shiva@wks01:~$
清单 16-5
创建 PV、PVC、部署 nginx 以及确认
```

让我们描述此集群上运行的服务，如清单 16-6 所示。

```
microk8s kubectl get services
microk8s kubectl describe service myservice
shiva@wks01:~$ microk8s kubectl get services
NAME        TYPE           CLUSTER-IP      EXTERNAL-IP  PORT(S)       AGE
kubernetes  ClusterIP      10.152.183.1           443/TCP       48d
myservice   LoadBalancer   10.152.183.43       80:32614/TCP  153m
shiva@wks01:~$ microk8s kubectl describe service myservice
Name:                     myservice
Namespace:                default
Labels:                   
Annotations:              
Selector:                 app=mynginx
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.152.183.43
IPs:                      10.152.183.43
Port:                       80/TCP
TargetPort:               80/TCP
NodePort:                   32614/TCP
Endpoints:                10.1.139.86:80
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   
shiva@wks01:~$
清单 16-6
描述 microk8s 上运行的服务
```

#### 通过 NodePort 连接

并且只有一个 LoadBalancer 服务在运行，它通过节点端口暴露 `mynginx` 应用；让我们验证是否仍能通过 NodePort 访问 web 服务器内容，如清单 16-7 所示。

```
shiva@wks01:~$ curl localhost:32614

new title

new content

shiva@wks01:~$
清单 16-7
通过 NodePort 访问 nginx web 服务器
```

如预期，我们能够通过 NodePort 访问 web 服务器。

现在，让我们使用 ingress 作为前端重新部署服务；为此，我们首先需要删除 `myservice` 并确认 `curl` 已停止工作，如清单 16-8 所示。

```
microk8s kubectl delete service myservice
shiva@wks01:~$ microk8s kubectl delete service myservice
service "myservice" deleted
shiva@wks01:~$
shiva@wks01:~$ curl -L localhost:32614
curl: (7) Failed to connect to localhost port 32614 after 0 ms: Connection refused
shiva@wks01:~$
清单 16-8
删除 myservice
```

使用您喜欢的编辑器创建一个新的 `myservice02.yaml`，保存并备用；`myservice02.yaml` 的内容如清单 16-9 所示。

```
apiVersion: v1
kind: Service
metadata:
name: "myservice"
spec:
ports:
- port: 80
targetPort: 80
selector:
app: "mynginx"
清单 16-9
新的 myservice02.yaml 文件内容
```

请注意，此服务中未定义类型 `LoadBalancer`；然后我们应用此部署，如清单 16-10 所示。

```
microk8s kubectl apply -f myservice02.yaml
microk8s kubectl get service myservice
curl localhost:80
shiva@wks01:~$ microk8s kubectl apply -f myservice02.yaml
service/myservice created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get service myservice
NAME        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
myservice   ClusterIP   10.152.183.153           80/TCP    3m37s
shiva@wks01:~$
shiva@wks01:~$ curl localhost:80
##### 超时。
清单 16-10
应用新的 myservice02.yaml 部署并进行测试
```

尽管该服务在集群内 80 端口可用，但我们无法从集群外部访问它。



#### 从 Pod 内部连接

在运行 `nginx` 的容器内部执行 `curl`——这会成功，因为无论怎样，`nginx` 都会在本地 Pod 的 `80` 端口上监听，因此使用 `localhost` 能够且应当正常工作，如清单 16-11 所示。

```
microk8s kubectl exec -it mydeployment-ch15pvc-fb65494b8-mjkdn -- curl localhost:80
shiva@wks01:~$ microk8s kubectl exec -it mydeployment-ch15pvc-fb65494b8-mjkdn -- curl localhost:80

new title

new content

shiva@wks01:~$
清单 16-11
从 Pod 内部访问 Web 服务器
```

这如预期那样成功了。接着，我们尝试使用集群服务 IP 来访问 Web 服务器，如清单 16-12 所示。

```
microk8s kubectl exec -it mydeployment-ch15pvc-fb65494b8-mjkdn -- curl 10.152.183.153:80
shiva@wks01:~$ microk8s kubectl exec -it mydeployment-ch15pvc-fb65494b8-mjkdn -- curl 10.152.183.153:80

new title

new content

shiva@wks01:~$
清单 16-12
从 Pod 内部通过 ClusterIP 访问 Web 服务器
```

这也如预期正常工作了，因为 `ClusterIP` 可以从集群内运行的容器中访问。

我们再进一步测试，从当前运行的另一个 Pod 中执行相同的命令；这也应该成功，因为另一个 Pod 也在集群内部。在我们的当前部署中找到任意一个 Pod，并使用该 Pod，如清单 16-13 所示。

```
shiva@wks01:~$ microk8s kubectl exec -it mydeployment-8566b984cc-c7b79 -- curl 10.152.183.153:80

new title

new content

shiva@wks01:~$
清单 16-13
从另一个 Pod 内部通过 ClusterIP 访问 Web 服务器
```

这也如预期正常工作了，正如我们之前提到的，`ClusterIP` 可以从集群内部访问。只是我们无法从位于不同网络的本地工作站访问该服务。这就是为什么我们需要 Ingress 控制器和 Ingress 服务来将服务暴露到集群外部的原因。

### microk8s 上的 Ingress

在我们使用 `microk8s` Kubernetes 的 Ingress 功能之前，首先需要启用 `microk8s` 中的 Ingress 插件。让我们执行命令检查它当前是启用还是禁用状态，如清单 16-14 所示。

```
microk8s status
shiva@mk8s-01:~$ microk8s status
microk8s is running
high-availability: no
datastore master nodes: 127.0.0.1:19001
datastore standby nodes: none
addons:
enabled:
ha-cluster           # (core) Configure high availability on the current node
helm                 # (core) Helm - the package manager for Kubernetes
helm3                # (core) Helm 3 - the package manager for Kubernetes
disabled:
directory
ingress              # (core) Ingress controller for external access
kube-ovn             # (core) An advanced network fabric for Kubernetes
mayastor             # (core) OpenEBS MayaStor

shiva@mk8s-01:~$
清单 16-14
检查 Ingress 插件的状态
```

我们可以看到 Ingress 服务是可用的，但没有被启用，因此我们执行命令来启用它，如清单 16-15 所示。

```
microk8s enable ingress
shiva@wks01:~$ microk8s enable ingress
Infer repository core for addon ingress
Enabling Ingress
ingressclass.networking.k8s.io/public created
ingressclass.networking.k8s.io/nginx created
namespace/ingress created
serviceaccount/nginx-ingress-microk8s-serviceaccount created
clusterrole.rbac.authorization.k8s.io/nginx-ingress-microk8s-clusterrole created
role.rbac.authorization.k8s.io/nginx-ingress-microk8s-role created
clusterrolebinding.rbac.authorization.k8s.io/nginx-ingress-microk8s created
rolebinding.rbac.authorization.k8s.io/nginx-ingress-microk8s created
configmap/nginx-load-balancer-microk8s-conf created
configmap/nginx-ingress-tcp-microk8s-conf created
configmap/nginx-ingress-udp-microk8s-conf created
daemonset.apps/nginx-ingress-microk8s-controller created
Ingress is enabled
shiva@wks01:~$
清单 16-15
启用 Ingress 插件

注意，这个单一命令做了两件事：它启用了 Ingress 服务，并部署了 Ingress 控制器，使其随时可供我们使用。现在我们可以获取该集群上正在运行的服务的更新信息，如清单 16-16 所示。

```
microk8s kubectl get service myservice
shiva@wks01:~$ microk8s kubectl get service myservice
NAME        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
myservice   ClusterIP   10.152.183.153           80/TCP    7m22s
shiva@wks01:~$
清单 16-16
获取服务的当前状态
```

没有任何变化，但我们尚未创建 `Ingress` 资源，所以现在让我们创建 Ingress 部署文件；使用你喜欢的编辑器，复制 `myingress01.yaml` 文件的内容，如清单 16-17 所示，然后创建并保存该文件为 `myingress01.yaml`。

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: myingress01
spec:
defaultBackend:
service:
name: myservice
port:
number: 80
清单 16-17
myingress01.yaml 文件的内容
```

字段说明：

*   **`apiVersion`**：这表示我们使用的 API 版本，与所有其他部署文件一样。

*   **`kind`**：这表示我们希望集群创建的服务类型，本例中为 `Ingress`。

*   **`metadata`**：该服务的名称，`myingress01`——可以根据你的命名约定任意设定。

*   **`spec`**：
    *   **`defaultBackend`**：这一部分表示我们试图暴露的服务，本例中为 `myservice01`。

端口是外部站点将用来访问此服务的端口。

现在我们已经准备好部署这个 `Ingress` 服务了；我们按照清单 16-18 所示进行操作。



```
microk8s kubectl apply -f myingress01.yaml
microk8s kubectl get service myservice
microk8s kubectl get ingress
shiva@wks01:~$ microk8s kubectl apply -f myingress01.yaml
ingress.networking.k8s.io/myingress01 created
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get service myservice
NAME        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
myservice   ClusterIP   10.152.183.153           80/TCP    8m34s
shiva@wks01:~$
shiva@wks01:~$ microk8s kubectl get ingress
NAME          CLASS    HOSTS   ADDRESS   PORTS   AGE
myingress01   public   *                 80      17s
shiva@wks01:~$
清单 16-18
部署 myingress01.yaml 文件并获取状态
```

请注意，我们的服务没有发生变化，但现在有了一个入口（Ingress）服务，它正在将流量代理到集群服务。现在该通过本地主机上的一个简单`curl`命令进行测试了，如清单 [16-19] 所示。

```
shiva@wks01:~$ curl localhost:80

new title

new content

shiva@wks01:~$
清单 16-19
通过 Ingress 端口访问 Web 服务器
```

完美！部署 Ingress 服务后，我们可以直接从 Linux 工作站访问该服务了。

这是否意味着我们可以从同一网络中的其他机器访问这个 Ingress？

为了测试，我们先找出工作站的 IP 地址；它是 `ens160`，如清单 [16-20] 所示。

```
ip -br -p -4 address
shiva@wks01:~$ ip -br -p -4 address
lo               UNKNOWN        127.0.0.1/8
ens160           UP             192.168.0.81/24 metric 100
docker0          DOWN           172.17.0.1/16
vxlan.calico     UNKNOWN        10.1.166.0/32
shiva@wks01:~$
清单 16-20
获取工作站的 IP 地址
```

所以集群位于 IP 地址为 `192.168.0.81` 的机器上。登录到这个网络上的另一台机器；我找到了一台。让我们通过执行与之前相同的命令来确认其 IP 不同且位于正确的网络中，因为这同样是一台 Linux 虚拟机，如清单 [16-21] 所示。

```
ip -br -p -4 address
shiva@wks07:~$ ip -br -p -4 address
lo               UNKNOWN        127.0.0.1/8
ens160           UP             192.168.0.209/24 metric 100
docker0          DOWN           172.17.0.1/16
vxlan.calico     UNKNOWN        10.1.166.0/32
shiva@wks07:~$
清单 16-21
确认另一台机器位于同一网络中
```

请注意，另一台机器拥有不同的 IP 地址，但位于同一网络中；让我们尝试访问 nginx Web 服务器，如清单 [16-22] 所示。

```
shiva@wks07:~$ curl 192.168.0.81

new title

new content

shiva@wks07:~$
清单 16-22
从另一台机器访问 Web 服务器
```

太棒了！我们的 Ingress 运行良好。我们已经掌握了如何通过 Ingress 服务将内部集群资源发布到集群外部。现在，我们可以在 AWS EKS 中做同样的事情了。

## AWS EKS 上的 Ingress

切换到 AWS EKS 环境，让我们获取当前已定义的服务列表，如清单 [16-23] 所示。

```
kubectl get services
shiva@wks01:~$ kubectl get services
NAME          TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes    ClusterIP   10.100.0.1               443/TCP        47d
label-nginx   NodePort    10.100.5.40              80:30969/TCP   27m
primeornot    NodePort    10.100.171.157           80:31747/TCP   26m
shiva@wks01:~$
清单 16-23
获取当前在 AWS EKS 集群上运行的服务列表

```

它和我们之前的状态相同，即有两个服务 `label-nginx` 和 `primeornot`。在切换到 Ingress 之前，让我们确认可以通过 NodePort 的外部 IP 访问这两个服务。首先，通过描述部署来确保 `mydeployment` 仍然健康，如清单 [16-24] 所示。

```
kubectl describe deployment mydeployment
shiva@wks01:~$ kubectl describe deployment mydeployment
Name:                   mydeployment
Namespace:              default
CreationTimestamp:      Sat, 31 Dec 2022 17:16:46 +0000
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
Image:        public.ecr.aws/nginx/nginx:stable
Port:         80/TCP
Host Port:    0/TCP
Environment:  
Mounts:
/usr/share/nginx/html from persistent-storage (rw)
Volumes:
persistent-storage:
Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
ClaimName:  efs-claim
ReadOnly:   false
Conditions:
Type           Status  Reason
----           ------  ------
Available      True    MinimumReplicasAvailable
Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  
NewReplicaSet:   mydeployment-64845ffdff (1/1 replicas created)
Events:
Type    Reason             Age   From                   Message
----    ------             ----  ----                   -------
Normal  ScalingReplicaSet  36m   deployment-controller  Scaled up replica set mydeployment-64845ffdff to 1
shiva@wks01:~$
清单 16-24
描述部署
```

副本可用且仍然健康！由于两个服务都通过 NodePort 暴露，我们可以也应当能通过节点的外部 IP 访问它们；让我们找出节点的外部 IP，如清单 [16-25] 所示。

```
kubectl describe nodes | grep -i ExternalIP
shiva@wks01:~$ kubectl describe nodes | grep -i ExternalIP
ExternalIP:   18.218.183.7
shiva@wks01:~$
清单 16-25
获取节点的外部 IP
```

使用旧公式 `http://<节点的外部 IP>:<应用的 NodePort>`，结合 `ExternalIP` 和每个服务的 `NodePort`（即 `31747` 和 `30969`），我们得到：

```
http://18.218.183.7:31747
http://18.218.183.7:30969
```

我们可以通过 `curl` 访问这些地址，如清单 [16-26] 所示，或通过浏览器访问。两种方式我们都会演示。

```
curl 18.218.183.7:30969
shiva@wks01:~$ curl 18.218.183.7:30969
Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx!  we just inserted brs in this file How cool, eh!
shiva@wks01:~$
清单 16-26
通过 CURL 访问 Web 服务器
```

通过浏览器访问同一个 Web 服务器如图 [16-3] 所示。

![](img/529282_1_En_16_Fig3_HTML.jpg)
*一张网页截图显示以下文本。此内容由挂载在运行 nginx 的 Pod 上的 EFS 提供。我们刚刚在此文件中插入了 br。很酷吧。*

图 16-3



### 通过浏览器访问 Web 服务器

我们将对另一个应用 `primeornot` 服务重复同样的操作，如代码清单 16-27 所示。

```
curl 18.218.183.7:31747
shiva@wks01:~$ curl 18.218.183.7:31747

This RESTful service will determine whether a given number is prime or not.

shiva@wks01:~$
代码清单 16-27
通过 CURL 访问 primeornot 应用
```

通过浏览器访问 `primeornot` 应用的效果如图 16-4 所示。

![](img/529282_1_En_16_Fig4_HTML.jpg)

网页截图中，地址栏显示了一系列数字。屏幕上的文字说明该 RESTful 服务将判断给定数字是否为质数，并提供了两个示例 URL 以及一个用于记录问题的链接。

**图 16-4**  
通过浏览器访问 `primeornot` 应用

现在，让我们为 `nginx` 服务创建一个 Ingress 资源，以便将 nginx 服务器暴露给外部世界。部署文件的内容如代码清单 16-28 所示；请使用你喜欢的编辑器，将清单内容放入其中，保存为 `eks-myingress01.yaml`，并准备好该文件。

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myingress01
spec:
  defaultBackend:
    service:
      name: label-nginx
      port:
        number: 80
代码清单 16-28
eks-myingress01.yaml 文件的内容
```

现在，我们通过部署来创建 Ingress 资源，如代码清单 16-29 所示。

```
kubectl apply -f eks-myingress01.yaml
shiva@wks01:~$ kubectl apply -f eks-myingress01.yaml
ingress.networking.k8s.io/myingress01 created
shiva@wks01:~$
代码清单 16-29
部署 Ingress 资源
```

Ingress 资源已创建并运行；我们可以通过代码清单 16-30 所示的方式进行确认。

```
kubectl get ingress
shiva@wks01:~$ kubectl get ingress
NAME          CLASS    HOSTS   ADDRESS   PORTS   AGE
myingress01      *                 80      24s
shiva@wks01:~$
代码清单 16-30
获取新创建的 Ingress 资源的详细信息
```

现在，让我们尝试连接 Web 服务器，如代码清单 16-31 所示。

```
curl localhost
shiva@wks01:~$ curl localhost
curl: (7) Failed to connect to localhost port 80 after 0 ms: Connection refused
shiva@wks01:~$
代码清单 16-31
尝试连接 Web 服务器

操作失败了。这是因为工作节点位于 AWS VPC 网络中，而我们的工作站处于本地网络中；这两台机器之间没有网络路径或连接。

回想一下，类似的设置在 `microk8s` 环境中是成功的，因为 Ingress 资源和工作站处于同一网络中，所以能够正常工作。但在 AWS 环境下，网络不同，因此无法工作。

不过，有一种方法可以确认服务是否按预期运行，那就是在 Pod 内部执行相同的命令。让我们先获取 Pod 名称，以便在其中执行命令，如代码清单 16-32 所示。

```
kubectl get pods
shiva@wks01:~$ kubectl get pods
NAME                            READY   STATUS    RESTARTS   AGE
mydeployment-64845ffdff-c2677   1/1     Running   0          48m
primeornot-79f775bb8c-8hjq2     1/1     Running   0          92m
代码清单 16-32
获取 Pod 名称
```

在任意 Pod 中执行 `curl` 命令即可；我们选择 `mydeployment-64845ffdff-c2677` 这个 Pod，并在其内部执行 `curl` 命令，如代码清单 16-33 所示。

```
kubectl exec -i -t mydeployment-64845ffdff-c2677 -- curl localhost
shiva@wks01:~$ kubectl exec -i -t mydeployment-64845ffdff-c2677 -- curl localhost
Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx!  we just inserted brs in this file How cool, eh!
shiva@wks01:~$
代码清单 16-33
从 Pod 内部访问 nginx Web 服务器

不出所料，它在容器内部是正常工作的。

那么，我们如何将这个服务暴露到互联网上呢？请注意，在代码清单 16-30 的 Ingress 输出中，没有定义地址；ADDRESS 字段是空的。这是因为我们还没有部署 ingress-controller。

回想一下，当我们在 `microk8s` 中启用 ingress 插件时，它做了两件事。首先，它启用了 ingress 服务模块；其次，它也自动为我们部署了 ingress-controller – 在 AWS 中，这是一个两步流程 – 虽然我们已经启用了 ingress 服务，这也是我们定义 ingress 服务后它能工作的原因，但 ingress-controller 尚未部署，这就是我们定义的 ingress 服务没有外部地址的原因。现在让我们继续部署一个 ingress-controller。



#### 为 EKS 部署 Ingress Controller

接下来的问题就是可以选择哪些 Ingress 控制器？根据 [`https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/`](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) 的文档，有非常多的选择。出于我们的目的，我们将使用 contour ingress-controller；它易于上手，并且随着我们需求的深入，它也能提供强大的功能。我们将按照 [`https://projectcontour.io/getting-started/`](https://projectcontour.io/getting-started/) 上的说明进行操作。

首先，我们需要部署所有必要的角色、角色绑定和 Deployment；我们可以通过执行清单 16-34 所示的部署文件，一次性完成所有这些操作。

```
kubectl apply -f https://projectcontour.io/quickstart/contour.yaml
shiva@wks01:~$ kubectl apply -f https://projectcontour.io/quickstart/contour.yaml
namespace/projectcontour created
serviceaccount/contour created
serviceaccount/envoy created
configmap/contour created
customresourcedefinition.apiextensions.k8s.io/contourconfigurations.projectcontour.io created
customresourcedefinition.apiextensions.k8s.io/contourdeployments.projectcontour.io created
customresourcedefinition.apiextensions.k8s.io/extensionservices.projectcontour.io created
customresourcedefinition.apiextensions.k8s.io/httpproxies.projectcontour.io created
customresourcedefinition.apiextensions.k8s.io/tlscertificatedelegations.projectcontour.io created
serviceaccount/contour-certgen created
rolebinding.rbac.authorization.k8s.io/contour created
role.rbac.authorization.k8s.io/contour-certgen created
job.batch/contour-certgen-v1.23.2 created
clusterrolebinding.rbac.authorization.k8s.io/contour created
rolebinding.rbac.authorization.k8s.io/contour-rolebinding created
clusterrole.rbac.authorization.k8s.io/contour created
role.rbac.authorization.k8s.io/contour created
service/contour created
service/envoy created
deployment.apps/contour created
daemonset.apps/envoy created
shiva@wks01:~$
清单 16-34
部署 contour ingress-controller 的前置要求
```

这会创建一个名为 `projectcontour` 的命名空间，并且 contour 的 Pod 将在其中运行；我们可以通过清单 16-35 来确认这一点。

```
kubectl get pods -n projectcontour
shiva@wks01:~$ kubectl get pods -n projectcontourur
NAME                            READY   STATUS      RESTARTS   AGE
contour-684bc99dd9-9ls8s        1/1     Running     0          12m
contour-684bc99dd9-ln4dm        1/1     Running     0          12m
contour-certgen-v1.23.2-fr25g   0/1     Completed   0          12m
envoy-f9tq9                     2/2     Running     0          12m
shiva@wks01:~$
清单 16-35
确认 contour Ingress 控制器的 Pod 正在运行

请注意，这里运行着两个 contour Pod 和一个 envoy Pod；`certgen` Pod 的状态为 Completed 是正常的，因为它只在初始化期间使用，之后就不再需要了。

注意，在部署完 contour Ingress 控制器后，我们会立即获得一个可以从外部访问的 Ingress 服务的外部地址，如清单 16-36 所示。

```
kubectl get ingress
shiva@wks01:~$ kubectl get ingress
NAME        CLASS  HOSTS  ADDRESS                         PORTS   AGE
myingress01  *      aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com   80      35m
shiva@wks01:~$
清单 16-36
获取 Ingress 资源的详细信息
```

我们获得了一个 ADDRESS，即 `aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com`，对应我们正在运行的 Ingress。这意味着我们可以通过这个地址访问我们的服务；我们可以使用 `curl` 命令来测试一下，如清单 16-37 所示。请注意，DNS 名称的复制可能需要五到十分钟；这时候正好可以再去喝一杯你最喜欢的饮料。

```
curl aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com
shiva@wks01:~$ curl aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com
Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx!  we just inserted brs in this file How cool, eh!
shiva@wks01:~$
清单 16-37
通过 Ingress 控制器提供的外部地址访问 nginx
```

很好，我们已经提供了一种方式，让集群内部的服务可以通过 Ingress 和 Ingress Controller 资源暴露给集群外部。现在让我们描述一下 Ingress 以获取更多信息，如清单 16-38 所示。

```
kubectl describe ingress
shiva@wks01:~$ kubectl describe ingress
Name:             myingress01
Namespace:        default
Address:          aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com
Default backend:  label-nginx:80 (172.31.7.31:80)
Rules:
Host        Path  Backends
----        ----  --------
*           *     label-nginx:80 (172.31.7.31:80)
Annotations:  
Events:       
shiva@wks01:~$
清单 16-38
描述我们的 Ingress 资源

我们可以看到，所有路径都指向运行着我们 nginx 服务的后端。如果我们还想暴露 `primeornot` 服务呢？让我们来试试。使用你最喜欢的编辑器，创建 `eks-myingress02.yaml` 文件，内容如清单 16-39 所示，然后保存并应用它，如清单 16-40 所示。

```
kubectl apply -f eks-myingress02.yaml
shiva@wks01:~$ kubectl apply -f eks-myingress02.yaml
ingress.networking.k8s.io/myingress02 created
shiva@wks01:~$
清单 16-40
应用 myingress02.yaml
```

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: myingress02
spec:
defaultBackend:
service:
name: primeornot
port:
number: 8080
清单 16-39
eks-myingress02.yaml 文件的内容
```

由于我们需要通过单个 LoadBalancer 暴露两个虚拟主机，我们将使用 `HTTPProxy` 结构，它的工作方式类似于 nginx 和/或 apache2/httpd 等 http 服务器中的虚拟主机结构。

让我们通过 `HTTPProxy` 结构来暴露这两个服务；部署文件如清单 16-41 所示；创建该文件并应用它。请确保将第一个 `fqdn` 更新为你从清单 16-38 获得的输出。

```
apiVersion: projectcontour.io/v1
kind: HTTPProxy
metadata:
name: myingress01
spec:
virtualhost:
fqdn: 
routes:
- conditions:
- prefix: /
services:
- name: primeornot
port: 80

apiVersion: projectcontour.io/v1
kind: HTTPProxy
metadata:
name: myingress02
spec:
virtualhost:
fqdn: myeksnginx.example.org
routes:
- conditions:
- prefix: /
services:
- name: label-nginx
port: 80
清单 16-41
eks-myingress03.yaml 文件的内容
```

删除旧的 Ingress，应用这个新的 Ingress，并获取 Ingress 地址，如清单 16-42 所示。



```
kubectl delete ingress myingress01 myingress02
kubectl apply -f eks-myingress03.yaml
kubectl get ingress
kubectl get httpproxy
```

```
shiva-eks@wks01:~/eks$ kubectl delete ingress myingress01 myingress02
ingress.networking.k8s.io "myingress01" deleted
ingress.networking.k8s.io "myingress02" deleted
shiva-eks@wks01:~/eks$
#### 应用部署文件
shiva@wks01:~$ kubectl apply -f eks-myingress03.yaml
httpproxy.projectcontour.io/myhttppxy01 created
httpproxy.projectcontour.io/myhttppxy02 created
shiva@wks01:~$
#### 确认未创建 ingress 资源
shiva@wks01:~$ kubectl get ingress
No resources found in default namespace.
#### 获取外部地址
shiva@wks01:~$ kubectl get httpproxy
NAME          FQDN                                                                     TLS SECRET   STATUS   STATUS DESCRIPTION
myingress01   aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com                valid    Valid HTTPProxy
myingress02   nginx.labs.subbu.us                                                                   valid    Valid HTTPProxy
shiva@wks01:~$
清单 16-42
删除旧的 ingress 并应用基于 HTTPProxy 的 ingress
```

请注意，现在我们有两个定义了地址的虚拟主机，每个服务一个；`myingress01` 指向 `primeornot` 服务，`myingress02` 指向 `nginx` Web 服务器：

```
myingress01 映射到此外部地址 aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com
```

以及

```
myingress02 映射到此外部地址 myeksnginx.example.org
```

`aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com` 是公开可解析的：

```
shiva@wks01:~$ host aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com
aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com has address 3.139.126.72
aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com has address 18.219.103.230
shiva@wks01:~$
```

`nginx.labs.subbu.us` 则不可解析，因此我们要么为 `nginx.labs.subbu.us` 创建一条新的 DNS 记录，要么为其创建一个主机条目；在我们的例子中，为了节省时间，我们只需为其创建一个主机条目即可。DNS 方法同样有效。

在您的 Linux 工作站上，使用从负载均衡器 DNS 解析中获取的一个 IP 地址执行命令，如清单 16-43 所示，以添加主机条目。

```
sudo bash -c "echo '3.139.126.72 myeksnginx.example.org' >> /etc/hosts"
清单 16-43
为第二个服务添加主机条目
```

现在我们可以进行测试了；我们应该能够使用 `amazonaws.com` DNS 条目访问 `primeornot` 服务，并使用 `nginx.labs.subbu.us` DNS 名称访问 `nginx` Web 服务器，如清单 16-44 所示。

```
shiva@wks01:~$ curl myeksnginx.example.org
Hello from EFS! This content is served to you by the EFS that is mounted on this pod that is running this nginx!  we just inserted brs in this file How cool, eh!
shiva@wks01:~$
清单 16-44
通过 DNS 访问 nginx 服务
```

现在访问 `primeornot` 服务，如清单 16-45 所示。

```
shiva@wks01:~$ curl aa1555cf26850457789cb252f01a8e1b-851197561.us-east-2.elb.amazonaws.com

This RESTful service will determine whether a given number is prime or not. 
send number like so ... /determineprime?number=&ltsome number> to try 
for e.g.

document.getElementById("eglink").innerHTML = y1;
document.getElementById("readme").innerHTML = z1;

shiva@wks01:~$
清单 16-45
通过 DNS 访问 primeornot 服务
```

瞧！我们现在有两个集群服务通过 `httpproxy`/`ingress` 服务暴露给互联网流量！

通过这种方式，您可以发布多个服务后端到互联网，以满足您的应用程序需求。

## 总结

在本章中，我们学习了如何使用负载均衡器、Ingress 控制器和 Service，为集群内部服务提供路径，使其能够暴露给集群外部用户。在此过程中，我们部署了一个流行的开源 Ingress 控制器，即 `contour`。`contour` 的功能远不止本章所探索的内容；请阅读 contour 项目的网站以获取更多信息。

在下一章中，我们将介绍一些流行的 Kubernetes 管理工具，这些工具可以提高 Kubernetes 工程师的生产力，并简化日常运维任务。

