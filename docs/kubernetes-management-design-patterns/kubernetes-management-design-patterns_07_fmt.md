# 2. 在 AWS 的 CoreOS 上运行 Kubernetes

Kubernetes 通常与云平台一起使用，因为多节点 Kubernetes 集群所需的硬件基础设施最好在云环境中提供。在第 1 章中，我们使用了 `kube-up` 工具来启动集群，无需任何配置。

### 问题

`kube-up` 工具无法创建可用于生产环境的集群。`kube-up` 的局限性之一是不支持 CoreOS。必须安装 Docker，尽管 Docker 已预配置。

### 解决方案

CoreOS 开箱即用，已安装 Docker。可以使用 CoreOS 工具 `kube-aws` 在 EC2 上的 CoreOS 节点上启动一个可用于生产环境的 Kubernetes 集群，且无需太多配置。`kube-aws` 工具利用 AWS CloudFormation 来创建一个运行 CoreOS 的 EC2 实例集群。AWS CloudFormation 是一项服务，用于配置 AWS 资源，如 EC2 实例、Auto Scaling Groups 和 Elastic Load Balancing 负载均衡器，所有这些都通过模板来完成。使用单个集群配置文件来为 Kubernetes 集群配置 AWS CloudFormation 是一种管理设计模式。同一集群模板可以复用来配置其他 Kubernetes 集群。图 2-1 展示了一个由 Kubernetes 主节点和三个 Kubernetes 工作节点、以及一个 Auto Scaling Group 和一个 Launch Configuration 组成的 AWS CloudFormation。

![A436976_1_En_2_Fig1_HTML.gif](img/A436976_1_En_2_Fig1_HTML.gif)

图 2-1. Kubernetes 集群的 AWS CloudFormation 配置

### 概述

AWS CloudFormation 基于定义了资源和依赖关系的模板来配置一组 AWS 资源。在本章中，我们将为运行 Kubernetes 的 CoreOS 实例集群部署一个 AWS CloudFormation。我们将使用 AWS Launch Configuration 和一个 Scaling Group 来自动启动和扩展 CloudFormation。`kube-aws` CloudFormation 生成器 CLI 工具用于从模板创建 CloudFormation 堆栈。我们将探讨的步骤如下：

- 设置环境

- 配置 AWS 凭证

- 安装 `kube-aws`

- 设置集群参数

- 创建 KMS 密钥

- 设置外部 DNS 名称

- 创建集群 CloudFormation

- 创建资产目录

- 初始化集群 CloudFormation

- 渲染资产目录内容

- 自定义集群

- 验证 CloudFormation 堆栈

- 启动集群 CloudFormation

- 配置 DNS

- 访问集群

- 测试集群

### 设置环境

本章需要以下软件：

- AWS 命令行界面 (CLI)

- `kube-aws` CloudFormation 生成器

要设置环境，首先从 Amazon Linux AMI (`ami-7172b611`) 创建一个 Amazon EC2 实例，该 AMI 预装了 AWS CLI。修改入站/出站规则，以允许任意来源和任意目的地之间所有端口范围（0–65535）内所有协议的流量。获取 EC2 实例的公有 IP。通过 SSH 登录到 EC2 实例：

```
ssh -i kubernetes-coreos.pem ec2-user@54.86.194.192
```

将显示 Amazon Linux 命令提示符。现在一切准备就绪。

### 配置 AWS 凭证

我们需要创建一组 AWS 安全凭证，用于配置启动 CloudFormation 堆栈的 EC2 实例。如果未删除，可以使用第 1 章中使用的 AWS 安全凭证。要创建新的 AWS 安全凭证，请单击用户账户的 *Security Credentials*，然后单击 *Create New Access Key* 创建访问密钥。复制访问密钥 ID 和访问密钥。在 Amazon Linux 实例中，运行以下命令来使用 AWS 凭证配置实例：

```
aws configure
```

根据提示指定访问密钥 ID 和访问密钥。指定默认区域名称（`us-east-1`）和输出格式（`json`）。

### 安装 kube-aws

GitHub 上的 CoreOS 应用被打包为 AppC 镜像，并使用 CoreOS 应用签名密钥进行签名。为了能够分发您自己的工作，请导入 CoreOS 应用签名密钥，如下所示：

```
gpg2 --keyserver pgp.mit.edu --recv-key FC8A365E
```

接下来，验证该密钥：

```
gpg2 --fingerprint FC8A365E
```

图 2-2 显示了此命令的输出。如您所见，密钥指纹是 `18AD 5014 C99E F7E3 BA5F 6CE9 50BD D3E0 FC8A 365E`，这是正确的密钥指纹；该值是常量。

![A436976_1_En_2_Fig2_HTML.jpg](img/A436976_1_En_2_Fig2_HTML.jpg)

图 2-2. 导入并验证 CoreOS 应用签名密钥

从 [`https://github.com/coreos/coreos-kubernetes/releases`](https://github.com/coreos/coreos-kubernetes/releases) 下载 `kube-aws` 的最新发布 tarball 和分离签名文件 (`.sig`)：

```
wget https://github.com/coreos/coreos-kubernetes/releases/download/v0.7.1/kube-aws-linux-amd64.tar.gz
wget https://github.com/coreos/coreos-kubernetes/releases/download/v0.7.1/kube-aws-linux-amd64.tar.gz.sig
```

验证 tarball 的 GPG 签名：

```
gpg2 --verify kube-aws-linux-amd64.tar.gz.sig kube-aws-linux-amd64.tar.gz
```

主密钥指纹应为 `18AD 5014 C99E F7E3 BA5F 6CE9 50BD D3E0 FC8A 365E`，如图 2-3 所示。

![A436976_1_En_2_Fig3_HTML.jpg](img/A436976_1_En_2_Fig3_HTML.jpg)

图 2-3. 验证 tarball 的 GPG 签名

从 tar.gz 文件中提取二进制文件：

```
tar zxvf kube-aws-linux-amd64.tar.gz
```

将 `kube-aws` 添加到路径中：

```
sudo mv linux-amd64/kube-aws /usr/local/bin
```

`kube-aws` CloudFormation 生成器已安装。您可以使用 `kube-aws --help` 命令显示其用法信息。

### 设置集群参数

在初始化和启动 AWS CloudFormation 集群之前，我们需要创建或定义以下集群参数：

- EC2 密钥对

- KMS 密钥

- 外部 DNS 名称

在创建密钥对之前，我们需要配置一个 AWS 区域；我们已通过 `aws configure` 命令完成了此操作。运行以下命令创建一个名为 `kubernetes-coreos` 的密钥对，并将其保存为 `kubernetes-coreos.pem`：

```
aws ec2 create-key-pair --key-name kubernetes-coreos --query 'KeyMaterial' --output text > kubernetes-coreos.pem
```

使用模式 400 修改密钥对的访问权限，这将设置访问权限为仅所有者可读：

```
chmod 400 kubernetes-coreos.pem
```

密钥对已创建，访问权限也已设置，如图 2-4 所示。

![A436976_1_En_2_Fig4_HTML.jpg](img/A436976_1_En_2_Fig4_HTML.jpg)

图 2-4. 创建密钥对

在 AWS 控制台中，应能列出 `kubernetes-coreos` 密钥对，如图 2-5 所示。

![A436976_1_En_2_Fig5_HTML.jpg](img/A436976_1_En_2_Fig5_HTML.jpg)

图 2-5. 在 EC2 控制台中列出密钥对

#### 创建 KMS 密钥

接下来，创建一个 KMS 密钥，该密钥用于加密和解密集群 TLS 资产，并通过 Amazon 资源名称（ARN）字符串进行标识。使用 `aws` CLI 为 `us-east-1` 区域创建一个 KMS 密钥。

```
aws kms --region=us-east-1 create-key --description="kube-aws assets"
```

如图 2-6 所示，成功创建了一个 KMS 密钥。复制 `KeyMetadata.Arn` 字符串 `arn:aws:kms:us-east-1:672593526685:key/b7209ba2-cb87-4ccf-8401-5c6fd4fb9f9b`，以便稍后用于初始化集群的 CloudFormation。

![A436976_1_En_2_Fig6_HTML.jpg](img/A436976_1_En_2_Fig6_HTML.jpg)

图 2-6. 创建 KMS 密钥

### 设置外部 DNS 名称

接下来，您需要在域名注册商处注册一个域名，因为我们将使用该域名的外部 DNS 名称来确保集群 API 的可访问性。我们使用的外部 DNS 名称为 `NOSQLSEARCH.COM`。`NOSQLSEARCH.COM` 域名并非对所有用户都可用，不同用户需要向域名注册机构注册不同的域名。或者，使用一个已经注册的域名。

### 创建集群

创建集群需要执行以下步骤：

1.  创建一个资产目录。

2.  初始化 CloudFormation 堆栈。

3.  渲染资产目录的内容。

4.  在 `cluster.yaml` 文件中（可选）自定义集群。

5.  验证 CloudFormation 堆栈和 cloud-config 用户数据文件。

6.  启动 CloudFormation 堆栈。

接下来我们将讨论每个阶段。

#### 创建资产目录

在 Amazon Linux EC2 实例上为生成的资产创建一个目录。然后 `cd`（切换目录）到该资产目录：

```
mkdir coreos-cluster
cd coreos-cluster
```

#### 初始化集群 CloudFormation

使用 Amazon EC2 密钥对、KMS 密钥 ARN 字符串和外部 DNS 名称，初始化 CloudFormation 堆栈：

```
kube-aws init --cluster-name=kube-coreos-cluster
--external-dns-name=NOSQLSEARCH.COM
--region=us-east-1
--availability-zone=us-east-1c
--key-name=kubernetes-coreos
--kms-key-arn="arn:aws:kms:us-east-1:672593526685:key/b7209ba2-cb87-4ccf-8401-5c6fd4fb9f9b "
```

CloudFormation 堆栈资产已创建；主配置文件是 `cluster.yaml`，如图 2-7 所示。

![A436976_1_En_2_Fig7_HTML.jpg](img/A436976_1_En_2_Fig7_HTML.jpg)

图 2-7. 创建 CloudFormation 堆栈资产

#### 渲染资产目录的内容

接下来，渲染（生成）集群资产（模板和凭证），这些资产用于创建、更新和与 Kubernetes 集群交互。

```
kube-aws render
```

CloudFormation 模板 `stack-template.json` 被创建（如图 2-8 所示）；它将用于创建 Kubernetes 集群。`cluster.yaml`、Kubernetes 控制器和工作节点的用户数据文件以及 `stack-template.json` 可以（可选地）进行自定义。

![A436976_1_En_2_Fig8_HTML.jpg](img/A436976_1_En_2_Fig8_HTML.jpg)

图 2-8. 渲染集群资产

#### 自定义集群

自定义集群是可选的，CloudFormation 堆栈可以使用其默认配置启动。进行自定义的原因包括：使用与渲染集群资产时指定的不同的云提供商区域和外部 DNS 名称，以及为其他参数使用非默认设置。`cluster.yaml` 中的一些配置设置在表 2-1 中进行了讨论。

表 2-1. `Cluster.yaml` 配置设置

| 配置设置 | 描述 | 默认值 |
| --- | --- | --- |
| `clusterName` | Kubernetes 集群的名称。如果要在同一个 AWS 账户中部署多个集群，则 Kubernetes 集群名称在该 AWS 账户中必须是唯一的。对于示例集群，此项设置为 `kube-coreos-cluster`。 | |
| `externalDNSName` | 工作节点和外部客户端可以路由到 Kubernetes 控制器节点的 DNS 名称。如果您希望 `kube-aws` 为您创建 Route53 记录集/托管区域，请配置下面的 `createRecordSet` 和 `hostedZone` 选项。否则，部署者负责使此名称可路由。对于示例集群，此项设置为 `NOSQLSEARCH.COM`。 | |
| `releaseChannel` | 要使用的 CoreOS 发布频道。当前支持的选项：[ `alpha`, `beta` ] | alpha |
| `createRecordSet` | 如果您希望 `kube-aws` 为您创建一个 Route53 A 记录，请设置为 true。 | false |
| `hostedZone` | 要添加 `externalDNSName` 的托管区域名称，例如 "google.com"。此托管区域必须已经存在；`kube-aws` 不会为您创建它。 | "" |
| `hostedZoneId` | 要添加 `externalDNSName` 的托管区域 ID。请指定 `hostedZoneId` 或 `hostedZone`，但不能同时指定两者。 | "" |
| `keyName` | 已加载到用于部署此集群的 AWS 账户中的 SSH 密钥对名称。对于示例集群，设置为 `kubernetes-coreos`。 | |
| `region` | 要配置 Kubernetes 集群的区域。对于示例集群，设置为 `us-east-1`。 | |
| `availabilityZone` | 将节点放置在单个可用区（非高可用）时，要配置 Kubernetes 集群的可用区。对于多可用区设置，请注释掉此项，并使用 `subnets` 部分。对于示例集群，设置为 `us-east-1c`。 | |
| `controllerInstanceType` | 控制器节点的实例类型。 | m3.medium |
| `controllerRootVolumeSize` | 控制器节点的磁盘大小（GiB）。 | 30 |
| `workerCount` | 要创建的工作节点数量。 | 1 |
| `workerInstanceType` | 工作节点的实例类型。 | m3.medium |
| `workerRootVolumeSize` | 工作节点的磁盘大小（GiB）。 | 30 |
| `vpcId` | 要在其中创建子网的现有 VPC 的 ID。留空以创建新的 VPC。 | |
| `routeTableId` | 现有 VPC 中要附加子网的现有路由表的 ID。留空以使用 VPC 的主路由表。 | |
| `vpcCIDR` | Kubernetes VPC 的 CIDR。如果指定了 `vpcId`，则必须与现有 VPC 的 CIDR 匹配。 | "10.0.0.0/16" |
| `instanceCIDR` | 将节点放置在单个可用区（非高可用）时，Kubernetes 子网的 CIDR。对于多可用区设置，请注释掉此项，并使用 `subnets` 部分。 | "10.0.0.0/24" |
| `subnets` | 具有其 CIDR 和可用区的 Kubernetes 子网。为两个或更多子网指定不同的可用区可实现高可用性（单个可用区的故障不会立即导致停机）。 | |
| `controllerIP` | Kubernetes 子网中控制器的 IP 地址。当我们有两个或更多子网时，控制器被放置在第一个子网中，并且 `controllerIP` 必须包含在第一个子网的 `instanceCIDR` 中。一旦 CoreOS 支持 H/A 控制器，此约定将会改变。 | 10.0.0.50 |
| `serviceCIDR` | 所有服务 IP 地址的 CIDR。 | "10.3.0.0/24" |
| `podCIDR` | 所有 Pod IP 地址的 CIDR。 | "10.2.0.0/16" |
| `dnsServiceIP` | Kubernetes DNS 服务的 IP 地址（必须包含在 `serviceCIDR` 内）。 | 10.3.0.10 |

| `kubernetesVersion` | 要使用的 hyperkube 镜像版本。这是 hyperkube 镜像仓库的标签。 | v1.2.4_coreos.1 |
| `hyperkubeImageRepo` | 要使用的 Hyperkube 镜像仓库。 | quay.io/coreos/hyperkube |
| `useCalico` | 是否使用 Calico 进行网络策略。当设置为 "true" 时，还必须更新 `kubernetesVersion` 以包含带有 CNI 标签的版本，例如 `v1.2.4_coreos.cni.1`。 | false |
| `stackTags: Name` | CloudFormation 堆栈资源的 AWS 标签。 | "Kubernetes" |
| `stackTags: Environment` | CloudFormation 堆栈资源的 AWS 标签。 | "Production" |

好的，作为高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例，将给定的英文文本翻译成中文。

默认情况下，会启动一个 Kubernetes 控制器和一个 Kubernetes 工作节点。作为示例，我们将 Kubernetes 工作节点的数量修改为 3。在 `vi` 编辑器中打开 `cluster.yaml` 文件：

```bash
sudo vi cluster.yaml
```

将 `workerCount` 设置为 3，如图 2-9 所示，然后保存 `cluster.yaml` 文件。

![A436976_1_En_2_Fig9_HTML.jpg](img/A436976_1_En_2_Fig9_HTML.jpg)

图 2-9. 修改 `cluster.yaml` 将工作节点数设置为 3

自定义 `cluster.yaml` 不需要重新渲染资源，但如果修改了用户数据文件或堆栈模板，则必须重新渲染集群资源（我们不需要重新渲染）：

```bash
kube-aws render
```

#### 验证 CloudFormation 堆栈

修改任何文件（`stack-template.json` 或用户数据文件）后，必须验证 CloudFormation 堆栈：

```bash
kube-aws validate
```

如图 2-10 的输出所示，用户数据和堆栈模板是有效的。

![A436976_1_En_2_Fig10_HTML.jpg](img/A436976_1_En_2_Fig10_HTML.jpg)

图 2-10. 验证 CloudFormation 堆栈

#### 启动集群 CloudFormation

使用以下命令启动 CloudFormation 堆栈：

```bash
kube-aws up
```

启动集群并使 Kubernetes 控制器和工作节点可用可能需要几分钟时间。上述命令在集群启动完成前不会结束。集群启动时会列出控制器 IP。可以通过以下命令查看集群状态：

```bash
kube-aws status
```

如图 2-11 中上述命令的输出所示，集群已启动。

![A436976_1_En_2_Fig11_HTML.jpg](img/A436976_1_En_2_Fig11_HTML.jpg)

图 2-11. 启动集群并验证状态

EC2 控制台应列出控制器和工作节点实例，其状态为“运行中”或“正在初始化”，如图 2-12 所示。

![A436976_1_En_2_Fig12_HTML.jpg](img/A436976_1_En_2_Fig12_HTML.jpg)

图 2-12. 列出控制器和工作节点

还会创建一个 EC2 安全组、一个扩展组和一个启动配置。

### 配置 DNS

接下来，我们需要配置外部 DNS（示例中为 `NOSQLSEARCH.COM`），为控制器的公共 IP 地址添加一条 A 记录。从 EC2 控制台获取控制器的公共 IP 地址，如图 2-13 所示。

![A436976_1_En_2_Fig13_HTML.jpg](img/A436976_1_En_2_Fig13_HTML.jpg)

图 2-13. 获取公共 IP 地址

对于不同的域名注册机构，添加 A 记录的步骤可能略有不同。在外部 DNS `NOSQLSEARCH.COM` 的 DNS 区域文件中，选择“编辑记录”，如图 2-14 所示，以修改 A 记录。

![A436976_1_En_2_Fig14_HTML.jpg](img/A436976_1_En_2_Fig14_HTML.jpg)

图 2-14. 编辑 A 记录

在“编辑区域记录”界面中，在“指向”字段中指定公共 IP 地址，然后单击“完成”，如图 2-15 所示。

![A436976_1_En_2_Fig15_HTML.jpg](img/A436976_1_En_2_Fig15_HTML.jpg)

图 2-15. 添加 A 记录

单击“保存更改”以保存对 A 记录的修改，如图 2-16 所示。

![A436976_1_En_2_Fig16_HTML.jpg](img/A436976_1_En_2_Fig16_HTML.jpg)

图 2-16. 保存对 A 记录的更改

A 记录应将“指向”列为控制器实例的公共 IP 地址，如图 2-17 所示。

![A436976_1_En_2_Fig17_HTML.jpg](img/A436976_1_En_2_Fig17_HTML.jpg)

图 2-17. 更新后的 A 记录

### 访问集群

下载用于管理 Kubernetes 集群的 `kubectl` 二进制文件。设置 `kubectl` 二进制文件的访问权限以使其可执行，然后将 `kubectl` 二进制文件移动到路径中的 `/usr/local/bin`：

```bash
sudo wget https://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/linux/amd64/kubectl
sudo chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

使用 `kubectl` 配置文件访问集群以列出节点。应列出一个控制器节点和三个工作节点，如图 2-18 所示。控制器节点默认不可调度，这意味着无法在该节点上运行 Pod。

![A436976_1_En_2_Fig18_HTML.jpg](img/A436976_1_En_2_Fig18_HTML.jpg)

图 2-18. 列出 Kubernetes 集群节点

使用控制器实例的公共 IP 访问该实例。由于实例运行 CoreOS，用户名必须指定为 “core”。

```bash
ssh -i "kubernetes-coreos.pem" core@23.22.192.55
```

上述命令登录到 CoreOS 控制器实例，如图 2-19 所示。

![A436976_1_En_2_Fig19_HTML.jpg](img/A436976_1_En_2_Fig19_HTML.jpg)

图 2-19. SSH 登录到一个 CoreOS 实例

下载 `kubectl` 二进制文件，设置权限，并将二进制文件移动到 `/usr/local/bin` 目录，以确保它们在您的路径中。登录控制器后，必须重新运行这些命令。

```bash
sudo wget https://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/linux/amd64/kubectl
sudo chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

`kubectl` 二进制文件已安装，如图 2-20 所示。

![A436976_1_En_2_Fig20_HTML.jpg](img/A436976_1_En_2_Fig20_HTML.jpg)

图 2-20. 安装 `kubectl` 二进制文件

列出节点：

```bash
kubectl get nodes
```

列出的单个控制器节点和三个工作节点如图 2-21 所示。

![A436976_1_En_2_Fig21_HTML.jpg](img/A436976_1_En_2_Fig21_HTML.jpg)

图 2-21. 列出 Kubernetes 集群节点

### 测试集群

要测试集群，请运行一些示例应用，例如 `nginx` 服务器。运行 `nginx` 应用的三份 Pod 副本：

```bash
./kubectl -s http://localhost:8080 run nginx --image=nginx -replicas=3 --port=80
```

列出副本控制器：

```bash
./kubectl get rc
```

列出服务：

```bash
./kubectl get services
```

列出部署：

```bash
./kubectl get deployments
```

列出 Pod：

```bash
./kubectl get pods
```

为`nginx`部署创建一个服务：

```
./kubectl expose deployment nginx --port=80 --type=LoadBalancer
```

再次列出服务，应该能看到`nginx`服务：

```
./kubectl get services
```

图 2-22 展示了前面命令的输出。

![A436976_1_En_2_Fig22_HTML.jpg](img/A436976_1_En_2_Fig22_HTML.jpg)

**图 2-22.** 为`nginx`创建部署和服务

接下来，描述`nginx`服务：

```
./kubectl describe svc nginx
```

服务描述列出了其端点，如图 2-23 所示。

![A436976_1_En_2_Fig23_HTML.jpg](img/A436976_1_En_2_Fig23_HTML.jpg)

**图 2-23.** 服务描述列出了服务端点

调用一个服务端点：

```
curl 10.2.29.3
```

`nginx`服务器应用的 HTML 标记被输出，如图 2-24 所示。

![A436976_1_En_2_Fig24_HTML.jpg](img/A436976_1_En_2_Fig24_HTML.jpg)

**图 2-24.** 使用`curl`调用服务端点

同样，调用另一个端点：

```
curl 10.2.32.2
```

列出了`nginx`应用的 HTML 标记，如图 2-25 所示。

![A436976_1_En_2_Fig25_HTML.jpg](img/A436976_1_En_2_Fig25_HTML.jpg)

**图 2-25.** 调用另一个服务端点

为了能够在浏览器中调用`nginx`服务端点，我们需要从本地机器设置端口转发。将密钥对`kubernetes-coreos.pem`复制到本地机器：

```
scp -i docker.pem ec2-user@ec2-54-85-83-181.compute-1.amazonaws.com:~/kubernetes-coreos.pem ~/kubernetes-coreos.pem
```

使用该密钥对，设置从本地机器到控制器实例上服务端点的端口转发：

```
ssh -i kubernetes-coreos.pem -f -nNT -L 80:10.2.29.3:80 core@ec2-23-22-192-55.compute-1.amazonaws.com
```

从本地机器到服务端点的端口转发设置如图 2-26 所示。

![A436976_1_En_2_Fig26_HTML.jpg](img/A436976_1_En_2_Fig26_HTML.jpg)

**图 2-26.** 设置端口转发

在本地机器的浏览器中调用服务端点以显示`nginx`应用的输出，如图 2-27 所示。

![A436976_1_En_2_Fig27_HTML.jpg](img/A436976_1_En_2_Fig27_HTML.jpg)

**图 2-27.** 在浏览器中调用服务

退出控制器实例，如图 2-28 所示。

![A436976_1_En_2_Fig28_HTML.jpg](img/A436976_1_En_2_Fig28_HTML.jpg)

**图 2-28.** 退出 CoreOS 实例

### 总结

在本章中，我们在 CoreOS 实例上为 Kubernetes 集群启动了一个 AWS CloudFormation 堆栈。我们遵循的步骤如下：首先，安装`kube-aws`。接下来，设置集群参数，例如创建 KMS 密钥和设置外部 DNS 名称。要创建集群 CloudFormation，创建一个资产目录，初始化集群 CloudFormation，渲染资产目录的内容，自定义集群，验证集群并启动集群。启动集群后，访问集群并创建一个`nginx`应用 Pod 集群。

在下一章中，我们将在 Google Cloud 平台上安装 Kubernetes。