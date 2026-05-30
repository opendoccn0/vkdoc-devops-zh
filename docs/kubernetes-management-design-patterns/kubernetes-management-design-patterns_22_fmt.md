# 15. 在 OpenShift 中使用高可用主节点

平台即服务（PaaS）是一种云平台，应用程序可以在其上开发、运行和管理，几乎无需配置，因为平台提供了包括网络、存储、操作系统、运行时中间件、数据库和其他依赖服务在内的应用程序基础设施。Kubernetes 是最常用的容器集群管理器，可用作开发 PaaS 的基础。OpenShift 就是 PaaS 的一个示例。

OpenShift Origin 是一个开源的容器应用平台，提供完整的应用生命周期管理。OpenShift 通过容器化提供了标准化。OpenShift 包含一个嵌入式的 Kubernetes 集群管理器，用于编排 Docker 容器。

### 问题

Kubernetes 集群中的单个主节点是单点故障（SPOF）。运行主控制器的节点故障会导致 Kubernetes 集群故障并变得不可访问。在编写本书时，CoreOS 默认不支持高可用（HA）控制器。CoreOS 确实提供了自动扩缩组和启动配置，因此如果工作节点停止或发生故障，将启动另一个工作节点。

### 解决方案

使用高可用（HA）主节点（由多个配置了故障转移的 Kubernetes 主节点组成）为集群提供高可用性，单个主节点故障不会导致集群故障。基于 CoreOS Linux 的集群的替代方案是使用 OpenShift 平台，它可以配置多个主节点。Amazon Elastic Load Balancers 可用于提供从一个可用区运行的控制器节点到另一个可用区运行的控制器节点的故障转移，这属于跨 AWS 区域高可用性架构。AWS 不支持 Elastic Load Balancers 的跨 AWS 区域高可用性架构。HA 主节点是一种 Kubernetes 设计模式，仅由部分工具实现，例如基于 Kubernetes 的 PaaS OpenShift。OpenShift HA 主节点基于主动-主动（Active-Active）架构模式，其中两个主节点都处于活动状态并提供冗余。Elastic Load Balancer 用于在两个主节点之间分配负载。HA 主控制器 API 服务器暴露在 Load Balancer 上，如图 15-1 所示，而不是直接暴露在主节点上。

![A436976_1_En_15_Fig1_HTML.gif](img/A436976_1_En_15_Fig1_HTML.gif)

图 15-1. OpenShift HA 主节点

### 概述

一个典型的生产级 OpenShift Origin 集群由一个高可用主机构成。本章将讨论这样一个高可用主机的 OpenShift Origin 集群。步骤如下：

*   设置环境

*   安装凭据

*   安装网络管理器

*   安装 OpenShift Ansible

*   配置 Ansible

*   运行 Ansible Playbook

*   测试集群

*   测试高可用性

### 设置环境

我们将创建的 OpenShift 集群包含以下 EC2 实例。

*   1 个 Ubuntu 实例用于 OpenShift Ansible

*   2 个 CentOS 7 实例用于 OpenShift 主机

*   1 个 CentOS 7 实例用于 HAProxy

*   1 个 CentOS 7 实例用于 OpenShift 工作节点

*   1 个 CentOS 7 实例用于 etcd

CentOS 7 实例可从 [`https://aws.amazon.com/marketplace/pp/B00O7WM7QW`](https://aws.amazon.com/marketplace/pp/B00O7WM7QW) 启动。选择一个区域，然后点击继续。在出现的“在 EC2 上启动：CentOS 7 (x86_64) - 带有更新的 HVM”对话框中，选择 `m3.large` 或更大的 EC2 实例类型。对于 VPC，选择 EC2 Classic。对于密钥对，选择一个现有的密钥对（示例中为 `docker.pem`）。点击“一键启动”按钮。CentOS 实例如图 15-2 所示。

![A436976_1_En_15_Fig2_HTML.jpg](img/A436976_1_En_15_Fig2_HTML.jpg)

图 15-2. 启动 CentOS 实例

基于 Ubuntu AMI 启动一个 EC2 实例。OpenShift 集群所需的实例如图 15-3 所示。可以添加更多的主机、工作节点和 Etcd 实例，但我们使用了最少数量的实例来定义一个高可用主机集群。

![A436976_1_En_15_Fig3_HTML.jpg](img/A436976_1_En_15_Fig3_HTML.jpg)

图 15-3. OpenShift 集群的 CentOS 实例

需要安装以下软件：

*   每个 CoreOS 实例上的 Docker

*   etcd 实例上的 Etcd

*   负载均衡器实例上的 HAProxy

*   每个 CentOS 实例上的网络管理器

除网络管理器外，上述所有软件都在我们运行 Ansible playbook 时自动安装。我们还需要在每个 CoreOS 实例和用于 OpenShift Ansible 的 Ubuntu 实例上安装 `docker.pem` 凭据，我们接下来将进行安装。

### 安装凭据

从本地机器通过 SCP 将 `docker.pem` 复制到 Ubuntu 实例，该实例是用于启动 OpenShift 集群的客户端实例，使用公共 IP 地址或公共 DNS（可从 EC2 控制台获取）：

```
scp -i docker.pem docker.pem ubuntu@ec2-52-87-178-15.compute-1.amazonaws.com:∼
```

同样，获取每个 CentOS 实例（包括主机、工作节点、Etcd 和负载均衡器实例）的公共 DNS。通过 SCP 将 `docker.pem` 文件复制到每个 CentOS 实例。以下 `scp` 命令将 `docker.pem` 文件复制到主机实例：

```
scp -i docker.pem docker.pem centos@ec2-54-90-107-98.compute-1.amazonaws.com:∼
scp -i docker.pem docker.pem centos@ec2-54-221-182-68.compute-1.amazonaws.com:∼
```

以下 `scp` 命令将 `docker.pem` 复制到工作节点实例：

```
scp -i docker.pem docker.pem centos@ec2-54-159-26-13.compute-1.amazonaws.com:∼
```

以下 `scp` 命令将 `docker.pem` 复制到负载均衡器实例：

```
scp -i docker.pem docker.pem centos@ec2-54-226-7-241.compute-1.amazonaws.com:∼
```

以下 `scp` 命令将 `docker.pem` 复制到 Etcd 实例：

```
scp -i docker.pem docker.pem centos@ec2-54-160-210-253.compute-1.amazonaws.com:∼
```

`scp` 命令不会产生任何输出，如图 15-4 所示。

![A436976_1_En_15_Fig4_HTML.jpg](img/A436976_1_En_15_Fig4_HTML.jpg)

图 15-4. 将 `docker.pem` 复制到每个 CoreOS 实例

### 安装网络管理器

为了实现网络连接，OpenShift 集群使用网络管理器，我们需要在每个 CentOS 实例上安装它。SSH 登录到每个 CentOS 实例：

```
ssh -i docker.pem centos@ec2-54-90-107-98.compute-1.amazonaws.com
ssh -i docker.pem centos@ec2-54-221-182-68.compute-1.amazonaws.com
ssh -i docker.pem centos@ec2-54-159-26-13.compute-1.amazonaws.com
ssh -i docker.pem centos@ec2-54-226-7-241.compute-1.amazonaws.com
ssh -i docker.pem centos@ec2-54-160-210-253.compute-1.amazonaws.com
```

在每个 CentOS 实例上运行以下命令来安装、启动并启用网络管理器，并查看其状态：

```
sudo yum install NetworkManager
sudo systemctl start NetworkManager
sudo systemctl enable NetworkManager
sudo systemctl status NetworkManager
```

### 在客户端机器上通过 Ansible 安装 OpenShift

我们将使用 Ansible 软件自动化平台，从 Ubuntu 实例远程安装 OpenShift 软件。除了我们已经安装的网络管理器之外，我们无需登录到每个 OpenShift 集群实例来启动任何软件。SSH 登录到 Ubuntu 实例：

```
ssh -i "docker.pem" ubuntu@ec2-52-87-178-15.compute-1.amazonaws.com
```

Ansible 的 Ubuntu 构建版本可在 Ubuntu 个人软件包存档中找到。要配置 PPA 并安装 Ansible，首先运行以下命令：

```
sudo apt-get install software-properties-common
sudo apt-add-repository ppa:ansible/ansible
```

Ansible PPA 被添加到仓库中，如图 15-5 所示。

![A436976_1_En_15_Fig5_HTML.jpg](img/A436976_1_En_15_Fig5_HTML.jpg)

图 15-5. 安装 Ansible PPA

更新仓库并安装 Ansible：

```
sudo apt-get update
sudo apt-get install ansible
```

Ansible 已安装在 Ubuntu 实例上。

下载 `openshift-ansible` git 仓库。CD（切换目录）到 `openshift-ansible` 目录：

```
git clone https://github.com/openshift/openshift-ansible.git
cd openshift-ansible
```

要列出 IP 地址和主机名的默认设置，请运行以下命令：

```
ansible-playbook playbooks/byo/openshift_facts.yml
```

命令输出如图 15-6 所示。

![A436976_1_En_15_Fig6_HTML.jpg](img/A436976_1_En_15_Fig6_HTML.jpg)

图 15-6. 列出 IP 地址和主机名的默认设置

默认的 IP 地址/主机名设置输出如图 15-7 所示。

![A436976_1_En_15_Fig7_HTML.jpg](img/A436976_1_En_15_Fig7_HTML.jpg)

图 15-7. 默认 IP 地址/主机名设置

### 配置 Ansible

部分 Ansible 配置设置可在 `/etc/ansible/ansible.cfg` 配置文件中进行修改。我们需要为 OpenShift Ansible 修改其中的一些设置。使用 `vi` 编辑器打开 `/etc/ansible/ansible.cfg` 文件。

```
sudo vi /etc/ansible/ansible.cfg
```

在 `[defaults]` 标题下添加/修改以下设置。

```
sudo= yes
ask_sudo_pass=False
ask_pass=False
remote_user = centos
host_key_checking = False
timeout=0
private_key_file= ∼/docker.pem
```

部分设置如图 15-8 中的 `ansible.cfg` 所示。

![A436976_1_En_15_Fig8_HTML.jpg](img/A436976_1_En_15_Fig8_HTML.jpg)

图 15-8. 配置 `ansible.cfg`

这些属性分布在文件各处，并非集中在一起，如图 15-9 所示。

![A436976_1_En_15_Fig9_HTML.jpg](img/A436976_1_En_15_Fig9_HTML.jpg)

图 15-9. `ansible.cfg` 配置属性并非集中分布

Ansible 使用的默认库存文件是 `/etc/ansible/hosts`，它用于配置 OpenShift 主节点、工作节点、etcd 节点和负载均衡器节点。使用 `vi` 编辑器打开 `/etc/ansible/hosts` 文件。

```
sudo vi /etc/ansible/hosts
```

在文件顶部配置以下内容：

```
[OSEv3:children]
masters
etcd
lb
nodes
```

接下来，指定一些变量：

```
[OSEv3:vars]
ansible_user=centos
ansible_sudo=true
deployment_type=origin
ansible_ssh_private_key_file=∼/docker.pem
```

`/etc/ansible/hosts` 文件的顶部区域如图 15-10 所示。

![A436976_1_En_15_Fig10_HTML.jpg](img/A436976_1_En_15_Fig10_HTML.jpg)

图 15-10. `/etc/ansible/hosts` 文件

还支持其他几个集群变量（见表 2。集群变量，网址：[`https://docs.openshift.org/latest/install_config/install/advanced_install.html#multiple-masters`](https://docs.openshift.org/latest/install_config/install/advanced_install.html#multiple-masters)），但我们只使用了所需的最小量。对于多个主节点，支持原生 HA（高可用性）方法，该方法利用在 `hosts` 文件中配置了 `[lb]` 主机的负载均衡器，或使用预配置的负载均衡器。

```
openshift_master_cluster_method=native
```

我们将在 `/etc/ansible/hosts` 文件中为负载均衡器指定一个主机。从 EC2 控制台获取负载均衡器实例的主机名或公共 DNS 或公共 IP，并在 `/etc/ansible/hosts` 文件的以下设置中指定相同的信息：

```
openshift_master_cluster_hostname=ec2-54-226-7-241.compute-1.amazonaws.com
openshift_master_cluster_public_hostname=ec2-54-226-7-241.compute-1.amazonaws.com
```

接下来，在 `/etc/ansible/hosts` 文件中指定主节点。

支持多个主机变量（见上述 URL 中的表 1。主机变量），但我们仅使用了表 15-1 中针对主节点、工作节点、etcd 和 lb 所示的主机变量。

表 15-1. 主机变量

| 主机变量 | 描述 | 示例值 |
| --- | --- | --- |
| `openshift_ip` | 可从 EC2 控制台获取的私有 IP | `10.156.14.183` |
| `openshift_public_ip` | 可从 EC2 控制台获取的公共 IP | `54.90.107.98` |
| `openshift_hostname` | 主机的主机名，可从 EC2 控制台的私有 DNS 获取 | `ip-10-156-14-183.ec2.internal` |
| `openshift_public_hostname` | 主机的公共主机名，可从 EC2 控制台的公共 DNS 获取 | `ec2-54-90-107-98.compute-1.amazonaws.com` |

类似地配置 `[etcd]`、`[lb]` 和 `[nodes]` 部分。主节点也会列在 `[nodes]` 中，但通过将 `openshift_schedulable` 设置为 `false` 使其不可调度，并使用 `openshift_node_labels` 添加标签。`hosts` 设置应与以下类似；对于不同用户，主机名和 IP 地址会不同。

```
[masters]
ec2-54-90-107-98.compute-1.amazonaws.com openshift_ip=10.156.14.183 openshift_public_ip=54.90.107.98 openshift_hostname=ip-10-156-14-183.ec2.internal openshift_public_hostname=ec2-54-90-107-98.compute-1.amazonaws.com
ec2-54-221-182-68.compute-1.amazonaws.com openshift_ip=10.154.46.153 openshift_public_ip=54.221.182.68 openshift_hostname=ip-10-154-46-153.ec2.internal openshift_public_hostname=ec2-54-221-182-68.compute-1.amazonaws.com
[etcd]
ec2-54-160-210-253.compute-1.amazonaws.com openshift_ip=10.153.195.121 openshift_public_ip=54.160.210.253 openshift_hostname=ip-10-153-195-121.ec2.internal openshift_public_hostname=ec2-54-160-210-253.compute-1.amazonaws.com
[lb]
ec2-54-226-7-241.compute-1.amazonaws.com openshift_ip=10.154.38.224 openshift_public_ip=54.226.7.241 openshift_hostname=ip-10-154-38-224.ec2.internal openshift_public_hostname=ec2-54-226-7-241.compute-1.amazonaws.com
[nodes]
ec2-54-90-107-98.compute-1.amazonaws.com openshift_ip=10.156.14.183 openshift_public_ip=54.90.107.98 openshift_hostname=ip-10-156-14-183.ec2.internal openshift_public_hostname=ec2-54-90-107-98.compute-1.amazonaws.com openshift_node_labels="{'region': 'primary', 'zone': 'east'}" openshift_schedulable=false
ec2-54-221-182-68.compute-1.amazonaws.com openshift_ip=10.154.46.153 openshift_public_ip=54.221.182.68 openshift_hostname=ip-10-154-46-153.ec2.internal openshift_public_hostname=ec2-54-221-182-68.compute-1.amazonaws.com openshift_node_labels="{'region': 'primary', 'zone': 'east'}" openshift_schedulable=false
ec2-54-159-26-13.compute-1.amazonaws.com  openshift_ip=10.113.176.99 openshift_public_ip=54.159.26.13 openshift_hostname=ip-10-113-176-99.ec2.internal openshift_public_hostname=ec2-54-159-26-13.compute-1.amazonaws.com openshift_node_labels="{'region': 'primary', 'zone': 'east'}"
```

### 运行 Ansible Playbook

默认库存文件是 `/etc/ansible/hosts`，但也可以在 `ansible.cfg` 中使用 `inventory` 设置配置另一个文件，例如：

```
inventory = /etc/ansible/inventory/hosts
```

我们已经配置了默认库存文件 `/etc/ansible/hosts`。通过运行 Ansible playbook 启动 OpenShift 集群：

```
ansible-playbook ∼/openshift-ansible/playbooks/byo/config.yml
```

OpenShift 软件（如 Docker、HAProxy 等）会在已配置的主机上安装并启动，如图 15-11 所示。

![A436976_1_En_15_Fig11_HTML.jpg](img/A436976_1_En_15_Fig11_HTML.jpg)

图 15-11. 运行 Ansible Playbook

通过 SSH 登录其中一个主节点实例，并列出 OpenShift 集群中的节点：

```
oc get nodes
```

这三个节点（其中两个不可调度）如图 15-12 所示。

![A436976_1_En_15_Fig12_HTML.jpg](img/A436976_1_En_15_Fig12_HTML.jpg)

图 15-12. OpenShift 集群中的节点

### 测试集群

要测试 OpenShift 集群，请登录集群。

```
oc login
```

将用户名指定为 system，密码指定为 admin。此时 OpenShift 集群已登录。起初未创建任何项目，如图 15-13 所示。

![A436976_1_En_15_Fig13_HTML.jpg](img/A436976_1_En_15_Fig13_HTML.jpg)

图 15-13. 登录 OpenShift 集群

创建一个新项目，例如使用 `oc new-project` 命令创建 `hello-openshift`：

```
oc new-project hello-openshift
```

`hello-openshift` 项目已创建，如图 15-14 所示。

![A436976_1_En_15_Fig14_HTML.jpg](img/A436976_1_En_15_Fig14_HTML.jpg)

图 15-14. 创建 `hello-openshift` 项目

查看项目状态：

```
oc status
```

使用 `oc new-app` 命令创建一个新的 OpenShift 应用程序。

```
oc new-app openshift/ruby-20-centos7~https://github.com/openshift/ruby-hello-world.git
```

一个新的 OpenShift 应用程序已创建。

要删除应用程序的所有对象，请运行以下命令：

```
oc delete all -l app=appName
```

例如，要删除 `hello-world` 应用程序的所有对象，请运行以下命令：

```
oc delete all -l app=hello-world
```

使用 `oc new-app` 命令创建其他应用程序。可以指定镜像标签，例如 `openshift/deployment-example` Docker 镜像。

```
oc new-app openshift/deployment-example:v1
```

一个 OpenShift 应用程序已创建。起初，`oc get pods` 命令可能会列出状态为未运行的 Pod，但状态为 ContainerCreating，如图 15-15 所示。

![A436976_1_En_15_Fig15_HTML.jpg](img/A436976_1_En_15_Fig15_HTML.jpg)

图 15-15. 列出 Pod

可以同时启动基于同一 Docker 镜像的多个应用程序；例如，再次运行相同的命令：

```
oc new-app openshift/deployment-example:v1
```

当两个应用程序都启动后，会列出两个 Pod，如图 15-16 所示。

![A436976_1_En_15_Fig16_HTML.jpg](img/A436976_1_En_15_Fig16_HTML.jpg)

图 15-16. 同时运行多个应用程序

可以使用以下命令列出 Pod 所在的节点：

```
oc get -o wide pods
```

Pod 所在的节点也会被列出，如图 15-17 所示。

![A436976_1_En_15_Fig17_HTML.jpg](img/A436976_1_En_15_Fig17_HTML.jpg)

图 15-17. 列出包括节点在内的 Pod

`oc describe` 命令用于描述部署：

```
oc describe dc/deployment-example
```

使用以下命令列出服务：

```
oc get services
```

使用以下命令列出所有 OpenShift 对象：

```
oc get all
```

### 测试高可用性

在配置了原生方法的多主节点和高可用性后，负载均衡器将主节点负载分布在各个主节点之间。主节点 API 服务器暴露在负载均衡器的 IP 地址上，但实际上每个主节点上都运行着一个 API 服务器。两个主实例和单个工作实例如图 15-18 所示。

![A436976_1_En_15_Fig18_HTML.jpg](img/A436976_1_En_15_Fig18_HTML.jpg)

图 15-18. 运行 OpenShift 主节点和工作节点的 EC2 实例

为了演示集群的高可用性，关闭其中一个主节点。在 EC2 控制台中选择该主实例，然后在“操作”中选择“实例状态” → “停止”，如图 15-19 所示。

![A436976_1_En_15_Fig19_HTML.jpg](img/A436976_1_En_15_Fig19_HTML.jpg)

图 15-19. 停止 OpenShift 主节点

在“停止实例”对话框中点击“是，停止”，如图 15-20 所示。

![A436976_1_En_15_Fig20_HTML.jpg](img/A436976_1_En_15_Fig20_HTML.jpg)

图 15-20. “停止实例”对话框

其中一个主节点开始关闭，如图 15-21 所示。

![A436976_1_En_15_Fig21_HTML.jpg](img/A436976_1_En_15_Fig21_HTML.jpg)

图 15-21. 其中一个 OpenShift 主节点正在停止

主节点关闭后，负载均衡器和其他主节点应继续运行，如图 15-22 所示。

![A436976_1_En_15_Fig22_HTML.jpg](img/A436976_1_En_15_Fig22_HTML.jpg)

图 15-22. OpenShift 负载均衡器和其他主节点仍在运行

运行以下命令列出集群的 `kubeconfig` 配置。

```
kubectl config view
```

集群 API 服务器被列为负载均衡器的公共 DNS，如图 15-23 所示。

![A436976_1_En_15_Fig23_HTML.jpg](img/A436976_1_En_15_Fig23_HTML.jpg)

图 15-23. 列出集群的 `kubeconfig` 配置

或者，运行以下命令列出集群信息。

```
kubectl cluster-info
```

列出的 Kubernetes 主节点 URL 由负载均衡器的公共 DNS 构建而成，如图 15-24 所示。

![A436976_1_En_15_Fig24_HTML.jpg](img/A436976_1_En_15_Fig24_HTML.jpg)

图 15-24. 列出集群信息

通过 SSH 登录到另一个主实例，并使用 `oc get nodes` 列出节点。其中一个主节点状态为 NotReady，而另一个主节点状态为 Ready，如图 15-25 所示。如果已停止的主节点重新启动，它将再次显示为 Ready。

![A436976_1_En_15_Fig25_HTML.jpg](img/A436976_1_En_15_Fig25_HTML.jpg)

图 15-25. 列出节点（可调度和不可调度）

### 总结

在本章中，我们介绍了另一个名为 OpenShift 的平台，它是一个嵌入了 Kubernetes 的 PaaS 平台。单个主节点是单点故障（SPOF）。我们讨论了使用 OpenShift 创建高可用性主节点。下一章将讨论创建高可用性网站。