# 17. Kubernetes 工具

在本章中，我们将回顾一些流行且常用的工具，用于管理和操作 Kubernetes 集群，让您作为 Kubernetes 工程师的工作稍微轻松一些。

## K9S

第一款工具是 `K9S`，可用于管理 Kubernetes 集群。可从 [https://k9scli.io/](https://k9scli.io/) 下载。二进制发行版可从 [https://github.com/derailed/k9s/releases](https://github.com/derailed/k9s/releases) 下载。

让我们在我们的 Linux 工作站上安装 Linux x86_64 版本，也就是我们安装了 `microk8s` 的同一个工作站。

感谢：[https://frontside.com/blog/2021-01-29-kubernetes-wet-your-toes/](https://frontside.com/blog/2021-01-29-kubernetes-wet-your-toes/)。

要安装 `K9S` 的 Linux x86_64 版本，请运行清单 17-1 中所示的命令。

```
curl -L https://github.com/derailed/k9s/releases/download/v0.26.7/k9s_Linux_x86_64.tar.gz -o k9s_Linux_x86_64.tar.gz
shiva@mk8s-01:~$ curl -L https://github.com/derailed/k9s/releases/download/v0.26.7/k9s_Linux_x86_64.tar.gz -o k9s_Linux_x86_64.tar.gz
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
Dload  Upload   Total   Spent    Left  Speed
0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100 16.8M  100 16.8M    0     0  35.5M      0 --:--:-- --:--:-- --:--:-- 35.5M
shiva@mk8s-01:~$
清单 17-1
下载 K9S 包
```

下载的文件保存为 `k9s_Linux_x86_64.tar.gz`；我们需要解压该文件，然后像清单 17-2 所示那样执行它。

```
tar zxvf k9s_Linux_x86_64.tar.gz
shiva@mk8s-01:~$ tar zxvf k9s_Linux_x86_64.tar.gz
LICENSE
README.md
k9s
shiva@mk8s-01:~$
清单 17-2
解压 k9s 包
```

注意 `k9s` 文件；这就是 `K9S` 工具的二进制文件。你可以通过运行清单 17-3 中所示的命令，将其移动到 `/usr/local/bin` 目录，这样该文件就在你的 `PATH` 环境变量中，便于执行。

```
sudo mv k9s /usr/local/bin/
shiva@mk8s-01:~$ sudo mv k9s /usr/local/bin/
shiva@mk8s-01:~$
清单 17-3
将 k9s 二进制文件移动到 /usr/local/bin
```

和之前一样，`K9S` 需要连接到我们的集群，因此我们需要设置上下文；由于 `microk8s` 是自包含的，所以没有默认写入的 `~/.kube/config` 文件。我们通过执行清单 17-4 中的命令来完成此操作，该命令会显示集群信息，我们可以将其复制下来，用于配置 `K9S` 以连接到集群。

```
microk8s config
shiva@mk8s-01:~$ microk8s config
apiVersion: v1
clusters:
- cluster:
certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUREekNDQWZlZ0F3SUJBZ0lVZlFkREpXS1p1TlUxOG
RVJUSUZJQ0FURS0tLS0tCg==
server: https://192.168.235.224:16443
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
token: WE0K
shiva@mk8s-01:~$
清单 17-4
显示 microk8s Kubernetes 配置
```

我们需要将这些信息放入 `~/.kube/config` 文件中，可以通过运行清单 17-5 中所示的命令来完成。

```
mkdir ~/.kube
microk8s config > ~/.kube/config
k9s
shiva@wks01:~$ mkdir ~/.kube
shiva@wks01:~$ microk8s config >> ~/.kube/config
shiva@wks01:~$ k9s
清单 17-5
写入 .kube/config 文件
```

现在，通过执行二进制文件 `/usr/local/bin/k9s` 或直接执行 `k9s`（因为 `/usr/local/bin` 通常在系统路径中）来启动 `k9s`，该工具将启动并显示其初始页面，如图 17-1 所示。

![](img/529282_1_En_17_Fig1_HTML.png)

K9S 工具的屏幕截图，顶部显示了上下文、集群、用户、CPU、内存以及 K9S 和 K8S 版本的数据。底部的表格展示了命名空间、名称、PF、就绪、重启状态、IP、节点和存续时间的详细信息。

**图 17-1** K9S 工具运行效果

在这里，你可以在一个屏幕上看到所有正在运行的 Pod；让我们在另一个屏幕上启动更多的 Pod 并观察其更新。打开另一个终端窗口或通过 SSH 连接到你的 `microk8s` 服务器，然后像清单 17-6 所示那样启动一个标准的 `nginx`。

```
microk8s kubectl run stocknginx01 --image nginx
shiva@wks01:~$ microk8s kubectl run stocknginx01 --image nginx
pod/stocknginx01 created
shiva@wks01:~$
清单 17-6
将 mynginx 重新部署到集群
```

回到`k9s`屏幕，你应该会看到新的 Pod 出现在显示中，如图 17-2 所示。

![](img/529282_1_En_17_Fig2_HTML.png)

K9S 工具屏幕截图，顶部显示了上下文、集群、用户、CPU、内存以及 K9S 和 K8S 版本的数据。底部的表格在第四行高亮显示了名为`stocknginx01`的默认命名空间的详细信息。

**图 17-2** 更新的 k9s 屏幕，显示新的 Pod

我们可以按`d`键来描述这个 Pod；描述详情会弹出，如图 17-3 所示。

![](img/529282_1_En_17_Fig3_HTML.png)

K9S 工具屏幕截图，顶部显示了上下文、集群、用户、CPU、内存和版本的数据。底部则显示了名为`stocknginx01`的默认命名空间的优先级、服务账户、节点、启动时间、标签、注解以及其他一些详细信息。

**图 17-3** Pod 描述屏幕

按`<ESC>`键返回原始的 Pod 列表屏幕，然后按`<l>`键查看日志，再按`<0>`键跟踪日志；你就可以看到 Pod 的日志，如图 17-4 所示。

![](img/529282_1_En_17_Fig4_HTML.png)

K9S 工具屏幕截图，显示了命名空间`default`下名为`stocknginx01`的 Pod 的日志。日志显示了自动滚动、全屏、时间戳和换行的状态。顶部则显示了一组不同操作的快捷键。

**图 17-4** 所选 Pod 的日志

现在我们可以看到完整的日志流，这使得无需键入一大堆命令就能轻松获取 Pod 的详细信息，让你的生活，Kubernetes 工程师的生活，更轻松！

这个工具对于命令行驱动以及基于简单终端的面板来说非常实用，可用来管理我们的 K8S 集群。

## Open Lens for Kubernetes

`Open Lens for Kubernetes`是可视化和管理 Kubernetes 集群的又一强大工具。你可以从[`https://k8slens.dev/desktop.html`](https://k8slens.dev/desktop.html)下载桌面版`Open Lens`——这需要你注册一个免费的个人许可证（请确保遵守其许可条款），或者购买副本，也可以使用`Open Lens Core`（可从[`https://github.com/lensapp/lens`](https://github.com/lensapp/lens)获取）。在此，我们使用的是`Open Lens Desktop Personal Edition`。

下载、安装并完成注册流程后，你就可以看到如图 17-5 所示的欢迎界面。

![](img/529282_1_En_17_Fig5_HTML.png)

仪表盘的截图显示，左侧面板上有目录图标，分类下显示了集群设置。主屏幕呈现一个空白表格，包含名称、来源、标签、版本、发行版和状态这几列。底部有一个加号图标。

**图 17-5** – Lens – Kubernetes 默认登录界面

在点击“+”号之前，请确保运行此 Lens 应用程序的工作站上，已为你想要添加的集群配置了有效的`.kube/config`文件。在我们的案例中，我们将继续使用用于管理 AWS EKS 集群的`.kube/config`文件；因此，工作站的`.kube/config`文件中已包含所有有效信息。

点击右下角的“+”号，如图 17-6 所示。

![](img/529282_1_En_17_Fig6_HTML.jpg)

部分截图显示了垂直排列的三个图标。顶部有一个标注为“同步 Kube 配置”的图标。

**图 17-6** – 向 Lens – Kubernetes 添加 kube 上下文

然后选择“同步 kubeconfig(s)”；选择你的`.kube/config`文件的位置（通常位于用户主目录下），即可添加集群。在我们的案例中，AWS EKS 集群会显示出来，因为 Lens 从`.kube/config`文件中获取了该集群的上下文，如图 17-7 所示。

![](img/529282_1_En_17_Fig7_HTML.png)

仪表盘截图高亮显示了目录下的集群选项。主屏幕显示了集群下的一个表格，包含名称、来源、标签、版本、发行版和状态的详细信息。状态显示为“已断开连接”。

**图 17-7** – 添加上下文后 Kubernetes 集群可见

点击集群名称以连接。Lens 将连接到集群，如图 17-8 所示。

![](img/529282_1_En_17_Fig8_HTML.jpg)

截图显示了一列消息，描述了连接状态、认证代理、刷新连接以及刷新集群可访问性。最后一行文字显示“已连接，等待视图加载”。

**图 17-8** – Lens 正在连接 K8s 集群

一旦 Lens 连接到集群，我们就能以可视化的方式查看集群信息，类似于我们在 AWS Web 控制台中看到的内容：节点、Pod 和详细信息都清晰可见。如果你正在管理多个集群，你可以轻松连接并切换正在使用的不同集群。对于节点组中的节点操作，节点屏幕非常有用；你可以查看节点及其详细信息，甚至可以通过 GUI 执行诸如封锁（cordon）之类的操作，如图 17-9 所示。

![](img/529282_1_En_17_Fig9_HTML.png)

仪表盘截图显示了左侧面板上的节点选项。主屏幕显示了节点名称，以及 Pod 下的创建日期和标签。顶部标有“封锁”图标。

**图 17-9** – Lens 屏幕显示集群中节点的详细信息

关闭节点详情，选择左侧导航栏中的`工作负载` ➤ `Pod`选项，如图 17-10 所示。所有 Pod 及其信息都将集中展示。

![](img/529282_1_En_17_Fig10_HTML.png)

仪表盘截图显示了左侧面板工作负载下的 Pod 选项。主屏幕显示了 Pod 下的一个表格，包含名称、命名空间、容器、CPU、内存、重启次数、控制器、节点、QoS、存活时长和状态等详细信息。

**图 17-10** – 集群中所有 Pod 一览无余

所有与存储相关的信息都集中在一个位置，包括我们在前面章节中设置的 PVC，如图 17-11 所示。

![](img/529282_1_En_17_Fig11_HTML.png)

仪表盘截图显示了左侧面板上的存储选项。主屏幕包含持久卷声明的名称和命名空间。右侧对话框显示了创建时间、注解、终结器、访问模式、存储类名称、存储、Pod 和状态。

**图 17-11** – 所有存储相关信息集中展示

请随意进一步探索此工具，以最大限度地利用它，让你的工作更轻松。接下来，我们将介绍`helm`，这是 Kubernetes 的一个流行包管理器。

## HELM

Kubernetes 世界的另一个流行工具集是`HELM`，它是 Kubernetes 的包管理器。就像有 Debian 或 RedHat 软件包一样，`HELM`包适用于 Kubernetes，你可以使用它们以容器的形式安装软件；你可以在其官方网站[`https://helm.sh`](https://helm.sh)上阅读更多关于`HELM`的详细信息。

### HELM3 基础

要列出 HELM3 图表（包）仓库列表，执行如清单 17-7 所示的`repo list`命令。

```
microk8s helm3 repo list

shiva@wks01:~$ microk8s helm3 repo list

Error: no repositories to show

shiva@wks01:~$

Listing 17-7

Listing the known helm3 repos
```

要列出已安装的 HELM 包，使用如清单 17-8 所示的命令。

```
microk8s helm3 list

shiva@wks01:~$ microk8s helm3 list

NAME  NAMESPACE  REVISION    UPDATED    STATUS    CHART      APP VERSION

shiva@wks01:~$

Listing 17-8

Obtaining information about installed helm charts
```

要添加仓库，使用如清单 17-9 所示的`repo add`命令；一个流行的 HELM 图表来源是`bitnami`，其地址为[`https://charts.bitmani.com/bitnami`](https://charts.bitmani.com/bitnami) —— 按清单 17-9 所示将其添加到您的 HELM 仓库中。

> **注意**：添加第三方仓库时请务必自行判断，因为始终存在注入未知软件并可能带来网络风险的可能性。

```
microk8s helm3 repo add bitnami https://charts.bitnami.com/bitnami

microk8s helm3 repo update
```


### 在 microk8s 中使用 HELM3 部署 PostgreSQL

为了观察在我们的 `microk8s` 集群上部署 `postgresql` 数据库服务器有多么容易，让我们来完成这个练习。

首先，我们需要在 `microk8s` 中启用 `hostpath-storage` 插件，这允许 `microk8s` 为需要持久卷（PV）的部署提供 PV。回顾前几章，我们在节点上创建了一个目录作为 PV，然后创建了一个存储类并部署它，以便容器可以使用此存储——我们将其用作 `nginx` 容器的持久存储。`hostpath-storage` 的工作方式与此非常相似，自动化了底层 PV 的配置。您可以在这里获取更多详细信息：[`https://microk8s.io/docs/addon-hostpath-storage`](https://microk8s.io/docs/addon-hostpath-storage)。启用 `hostpath-storage` 的方法如清单 17-11 所示。

```
shiva@wks01:~$ microk8s enable hostpath-storage
Infer repository core for addon hostpath-storage
Enabling default storage class.
WARNING: Hostpath storage is not suitable for production environments.
A hostpath volume can grow beyond the size limit set in the volume claim manifest.
deployment.apps/hostpath-provisioner created
storageclass.storage.k8s.io/microk8s-hostpath unchanged
serviceaccount/microk8s-hostpath unchanged
clusterrole.rbac.authorization.k8s.io/microk8s-hostpath unchanged
clusterrolebinding.rbac.authorization.k8s.io/microk8s-hostpath unchanged
Storage will be available soon.
shiva@wks01:~$ microk8s status
microk8s is running
high-availability: no
datastore master nodes: 192.168.0.81:19001
datastore standby nodes: none
addons:
  enabled:
    dns                  # (core) CoreDNS
    ha-cluster           # (core) Configure high availability on the current node
    helm                 # (core) Helm - the package manager for Kubernetes
    helm3                # (core) Helm 3 - the package manager for Kubernetes
    hostpath-storage     # (core) Storage class; allocates storage from host directory
    rbac                 # (core) Role-Based Access Control for authorisation
    storage              # (core) Alias to hostpath-storage add-on, deprecated
  disabled:
    cert-manager         # (core) Cloud native certificate management
    registry             # (core) Private image registry exposed on localhost:32000
shiva@wks01:~$
```

*清单 17-11：在 microk8s 中启用 hostpath 插件*

要搜索此仓库中可用的 HELM 图表，使用如清单 17-10 所示的命令。

```
shiva@wks01:~$ microk8s helm3 search repo postgresql
NAME                      CHART VERSION    APP VERSION    DESCRIPTION
bitnami/postgresql        12.10.0          15.4.0         PostgreSQL (Postgres) is an open source object-...
bitnami/postgresql-ha     11.9.0           15.4.0         This PostgreSQL cluster solution includes the P...
bitnami/supabase          0.4.1            0.23.6         Supabase is an open source Firebase alternative...
shiva@wks01:~$
```

*清单 17-10：搜索 helm 图表*

首先，我们需要添加一个 helm 仓库。如清单 17-9 所示。

```
shiva@wks01:~$ microk8s helm3 repo add bitnami https://charts.bitnami.com/bitnami
"bitnami" has been added to your repositories
shiva@wks01:~$ microk8s helm3 repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "bitnami" chart repository
Update Complete. ⎈Happy Helming!⎈
shiva@wks01:~$
```

*清单 17-9：添加 bitnami 作为 helm 仓库*

由于我们将要部署一个 PostgreSQL 服务器，因此也明智的做法是在我们的工作站上安装 PSQL 客户端软件，因为我们将需要它来连接到 PGSQL 服务器进行测试。按清单 17-12 所示进行安装。

```
shiva@wks01:~$ sudo apt-get install postgresql-client-common -y
Reading package lists... Done
The following NEW packages will be installed:
  postgresql-client-common
0 upgraded, 1 newly installed, 0 to remove and 102 not upgraded.
Need to get 29.6 kB of archives.
No VM guests are running outdated hypervisor (qemu) binaries on this host.
shiva@wks01:~$
shiva@wks01:~$ sudo apt-get install postgresql-client -y
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libpq5 postgresql-client-14
Suggested packages:
  postgresql-14 postgresql-doc-14
The following NEW packages will be installed:
  libpq5 postgresql-client postgresql-client-14
```

*清单 17-12：安装 PSQL 客户端*


0 upgraded, 3 newly installed, 0 to remove and 102 not upgraded.

No VM guests are running outdated hypervisor (qemu) binaries on this host.

shiva@wks01:~$

Listing 17-12

Installing PostgreSQL client binaries

现在开始通过 HELM 图表部署 PGSQL 服务器，如清单 17-13 所示。

#### 在 Kubernetes 中通过 Helm 安装 PostgreSQL

```bash
microk8s helm3 install bitnami/postgresql --generate-name
```

```bash
shiva@wks01:~$ microk8s helm3 install bitnami/postgresql --generate-name

NAME: postgresql-1693397974

LAST DEPLOYED: Wed Aug 30 12:19:36 2023

NAMESPACE: default

STATUS: deployed

REVISION: 1

TEST SUITE: None

NOTES:

CHART NAME: postgresql

CHART VERSION: 12.10.0

APP VERSION: 15.4.0

** Please be patient while the chart is being deployed **

PostgreSQL can be accessed via port 5432 on the following DNS names from within your cluster:

postgresql-1693397974.default.svc.cluster.local - Read/Write connection

To get the password for "postgres" run:

export POSTGRES_PASSWORD=$(kubectl get secret --namespace default postgresql-1693397974 -o jsonpath="{.data.postgres-password}" | base64 -d)

To connect to your database run the following command:

kubectl run postgresql-1693397974-client --rm --tty -i --restart='Never' --namespace default --image docker.io/bitnami/postgresql:15.4.0-debian-11-r10 --env="PGPASSWORD=$POSTGRES_PASSWORD" \

--command -- psql --host postgresql-1693397974 -U postgres -d postgres -p 5432

> NOTE: If you access the container using bash, make sure that you execute "/opt/bitnami/scripts/postgresql/entrypoint.sh /bin/bash" in order to avoid the error "psql: local user with ID 1001} does not exist"

To connect to your database from outside the cluster execute the following commands:

kubectl port-forward --namespace default svc/postgresql-1693397974 5432:5432 &

PGPASSWORD="$POSTGRES_PASSWORD" psql --host 127.0.0.1 -U postgres -d postgres -p 5432

WARNING: The configured password will be ignored on new installation in case when previous PostgreSQL release was deleted through the helm command. In that case, old PVC will have an old password, and setting it through helm won't take effect. Deleting persistent volumes (PVs) will solve the issue.
```

Listing 17-13

Installing PostgreSQL in Kubernetes via HELM

## 测试 PGSQL 部署

在其中一个终端窗口中，让我们设置端口转发以通过`kubectl`命令将 PGSQL 端口暴露到集群外部，如清单 17-14 所示。

```bash
microk8s kubectl get services
```

```bash
microk8s kubectl port-forward service/postgresql-1693397974
```

```bash
shiva@wks01:~$ microk8s kubectl get services

NAME                      TYPE          CLUSTER-IP      EXTERNAL-IP  PORT(S)       AGE

kubernetes                ClusterIP     10.152.183.1           443/TCP       2d18h

dep-webserver             LoadBalancer  10.152.183.230      80:30332/TCP  2d18h

myservice                 LoadBalancer  10.152.183.244      80:32246/TCP  2d18h

postgresql-1693397974     ClusterIP     10.152.183.203         5432/TCP      5h53m

postgresql-1693397974-hl  ClusterIP     None                   5432/TCP      5h53m

shiva@wks01:~$

shiva@wks01:~$ microk8s kubectl port-forward service/postgresql-1693397974 5432:5432

Forwarding from 127.0.0.1:5432 -> 5432

Forwarding from [::1]:5432 -> 5432
```

Listing 17-14

Obtaining the PostgreSQL port and setting up port-forwarding

端口转发正在运行。现在我们可以获取数据库用户`postgresql`的密码，以便连接到数据库，如清单 17-15 中的指示所示。

```bash
export POSTGRES_PASSWORD=$(kubectl get secret --namespace default postgresql-1693397974 -o jsonpath="{.data.postgres-password}" | base64 -d)
```

```bash
export PGPASSWORD=$POSTGRES_PASSWORD
```

```bash
postgres=# \db
```

```bash
postgres=# \q
```

```bash
shiva@wks01:~$ export POSTGRES_PASSWORD=$(kubectl get secret --namespace default postgresql-1693397974 -o jsonpath="{.data.postgres-password}" | base64 -d)

shiva@wks01:~$ echo $POSTGRES_PASSWORD

L5E7

shiva@wks01:~$ export PGPASSWORD=$POSTGRES_PASSWORD
```

Listing 17-15

Obtaining the db user password

### PGSQL 连接测试

我们已经安装了`psql`客户端，并且环境变量中保存了数据库用户`postgresql`的密码；现在可以继续进行数据库连接，如清单 17-16 所示。

```bash
psql --host=localhost --port=5432 -U postgres
```

```bash
postgres=# \db # 列出默认数据库
```

```bash
postgres=# \q # 退出 psql 客户端程序
```


shiva@wks01:~$ `psql --host=localhost --port=5432 -U postgres`

```
psql (14.9 (Ubuntu 14.9-0ubuntu0.22.04.1), server 15.4)

WARNING: psql major version 14, server major version 15.

Some psql features might not work.

Type "help" for help.

postgres=# \db

List of tablespaces

Name    |  Owner   | Location

------------+----------+----------

pg_default | postgres |

pg_global  | postgres |

(2 rows)

postgres=# \q

shiva@wks01:~$
```

**Listing 17-16** Connecting to the database via the psql client

当我们部署这个`Helm`图表时，底层发生了什么？它配置了一个`PVC`用作`postgresql` Pod 的永久/持久存储，如清单 17-17 所示。

```
shiva@wks01:~$ microk8s kubectl get pvc

NAME                          STATUS VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS        AGE

data-postgresql-1693397974-0  Bound  pvc-46783c92-2487-4858-b947-3dc44bda842b   8Gi        RWO            microk8s-hostpath   6h6m

shiva@wks01:~$
```

**Listing 17-17** PVC setup by the helm chart for PostgreSQL install

`Helm`图表还部署了一个服务来暴露`postgresql`端口，如清单 17-18 所示。

```
shiva@wks01:~$ microk8s kubectl get service

NAME                      TYPE          CLUSTER-IP      EXTERNAL-IP  PORT(S)       AGE

kubernetes                ClusterIP     10.152.183.1           443/TCP       2d18h

dep-webserver             LoadBalancer  10.152.183.230      80:30332/TCP  2d18h

myservice                 LoadBalancer  10.152.183.244      80:32246/TCP  2d18h

postgresql-1693397974     ClusterIP     10.152.183.203         5432/TCP      6h7m

postgresql-1693397974-hl  ClusterIP     None                   5432/TCP      6h7m

shiva@wks01:~$
```

**Listing 17-18** postgresql service setup by helm


所有这些都是一次性完成的，使得以标准化格式部署常用软件变得简单。您可以在互联网上找到更多图表，并酌情使用。再次提醒，使用未知仓库时请保持谨慎。

## CNCF

最后，`CNCF`本身不是一个工具，而是一个云原生开发者社区，包括`Kubernetes`，大家一起学习、交流思想，并寻找部署、管理和利用`Kubernetes`的创新方法。您可以访问他们的网站：[`https://cncf.io`](https://cncf.io)。

通过访问他们的`CNCF` Cloud Native Interactive Landscape 页面[`https://landscape.cncf.io/?project=graduated,member`](https://landscape.cncf.io/%253Fproject%253Dgraduated,member)，您可以获得关于该生态系统最令人印象深刻的信息之一，该页面类似于图 17-12 中的截图，突出显示了我们在本书中遇到的一些工具。还有更多工具、供应商、服务和软件等待您去发现；快去看看吧！

![](img/529282_1_En_17_Fig12_HTML.png)

`CNCF`网页的截图展示了一系列工具。左侧面板指示`CNCF`毕业项目。主屏幕显示在景观选项卡中应用程序定义、平台、流媒体和消息、服务代理以及容器运行时下的不同徽标。

**图 17-12** 展示了`CNCF` Interactive Landscape

## 更多工具

供您探索的更多工具：

[`https://monokle.io/`](https://monokle.io/)

[`https://collabnix.github.io/kubetools/`](https://collabnix.github.io/kubetools/)

[`www.rancher.com/`](http://www.rancher.com/)

## 总结

在本章中，我们探讨了一些可用于创建、维护和管理 Kubernetes 集群的工具。由于 Kubernetes 生态系统正处于活跃的开发阶段，还有更多工具可供使用，并且每天都有新的工具被开发出来并引入。请探索“更多工具”部分中的工具以进行更深入的了解，并利用那些能让您更轻松地维护和管理 Kubernetes 集群的工具。

## 索引

- **A**
    - 访问密钥
    - `AmazonEC2ContainerRegistryReadOnly`
    - Amazon EFS
    - `AmazonEFSCSIDriverPolicy`
    - `AmazonEKSClusterPolicy`
    - `AmazonEKS_CNI_Policy`
    - `AmazonEKSServiceRolePolicy`
    - `AmazonEKSWorkerNodePolicy`
    - API 客户端实用工具
    - `apiVersion`
    - 制品仓库
    - CI/CD 术语
    - Docker Hub
    - ECR
    - JFrog
    - 容器镜像仓库
    - 容器的存储与检索
    - 自动化
    - AWS CLI
    - AWS CLI v2
    - AWS 控制台
    - AWS Elastic Container Registry (ECR)
    - AWS Elastic Kubernetes Service (EKS) 集群
    - 另请参见 集群
    - 部署
    - EFS, nginx 内容
    - EFS 测试
    - 文件系统
    - 筛选策略
    - IAM 角色
    - IAM 用户
    - 入站规则
    - Kubernetes 集群
    - NFS 访问
    - nginx 容器
    - nginx 部署
    - 节点
    - 操作系统用户
    - 另请参见 Elastic Kubernetes Service (EKS)
    - AWS IAM 用户访问密钥向导
    - API 密钥
    - 创建用户
    - IAM 服务登录页面
    - 登录详情
    - `PowerUserAccess` 策略
    - 超级用户权限
    - 检索访问密钥
    - 根用户凭证
    - 用户向导
    - AWS 托管节点组
    - Azure Container Registry
- **B**
    - 业务单元 (BU)
- **C**
    - `calico-node-tkzbg`
    - CenOS
    - 集群
        - 添加节点组
        - 管理员访问权限
        - 管理员角色
        - 计算标签页
        - 创建
        - EKS
        - EKS 屏幕
        - EKS 服务端点
        - 访问
        - `IAM PassRole`
        - IAM 角色, 节点组
        - microK8s 部署
        - 网络信息
        - 父节点
        - 安全组
        - 单节点
        - VPC, 子网和安全组
        - 工作节点
        - `rolebinding`
    - CNCF Cloud Native Interactive Landscape
    - 命令行界面 (CLI)
    - 连接测试
    - 容器镜像仓库
    - 容器仓库
    - 容器运行时接口 (CRI)
    - 容器
        - API 服务器
        - 自定义内容 (`index.html`)
        - Docker Hub
        - `Hello-World` 命令
        - 镜像
        - 镜像, 命令
        - K8S 集群
        - `k8sdevops`
        - `kubectl get pods`
        - kubernetes
        - 内存
        - microk8s
        - nginx
        - 操作系统
        - 端口 (服务)
        - 仓库软件
        - 资源
        - 单静态网站应用
        - 标准 nginx
        - 存储与检索
        - 标记镜像
        - 标签
        - 测试
        - 故障排除
        - `ubuntu/nginx`
        - 另请参见 Dockerfile
    - 上下文
    - Coredns pod
    - 创建仓库屏幕
    - `CURL` 命令
- **D**
    - 部署
        - microk8s 中的 HELM3
        - microk8s 中用于 EKS 的 Ingress 控制器
        - PGSQL pod
        - 扩缩 Pod
        - ReplicaSets
        - 参见 ReplicaSets
        - 部署文件
        - 配置选项
        - kubernetes 服务
    - `Dep-webserver`
    - DevOps
        - `iamidentitymapping` 条目
        - `k8sdevops01` 用户测试
    - Docker 镜像
        - 命令
        - Kubernetes 关系
        - 参见 Kubernetes (K8S)
        - tar 文件
        - 技术
        - 活跃（运行中）
        - 描述
        - 用户工作站
    - Docker 客户端
    - Dockerfile
        - 命令
        - `COPY` 语句
        - `ENTRYPOINT` 语句
        - `FROM` 语句
        - 镜像构建命令
        - 包含 `index.html`
        - 运行镜像命令
        - 测试镜像
    - Docker Hub
    - `DRAIN` 命令
- **E**
    - 生态系统
    - EKS 集群
        - AWS CLI v2 部署 Pod
        - `eksctl` 程序
        - 配置 `kubectl`
        - `kubectl` 程序
        - 新操作系统用户
        - `eksctl` 程序
        - `eksPassRoleAccess`
        - EKS RBAC DevOps 组到集群角色
        - `grp-k8s-admins` 映射
        - IAM 用户
        - 三类 IAM 用户
    - Elastic Container Registry (ECR)
    - Elastic Kubernetes Service (EKS) 集群
        - `IAM PassRole`
        - IAM 角色
        - 插件设置
        - 插件版本兼容性问题
        - `AmazonEKSServiceRolePolicy`
        - 集群屏幕
        - 集群服务创建
        - 启动
        - 日志屏幕
        - 导航
        - 审查屏幕
        - 角色名称字段
        - 用例选择
        - VPC, 子网和安全组
        - IAM 用户登录页面
        - Pod
        - `ErrImagePull`
        - `EXTERNAL-IP` 字段
- **F**
    - `FileSystemId`
- **G**
    - GithHub
    - Google Cloud 的 GCR
    - Google Container Registry (GCP)
    - `grp-k8s-admins`
- **H**
    - `Hello-World` 命令
    - HELM3 (包)
        - 与 PGSQL 的连接测试
        - 部署 postgresql
        - 测试 PGSQL 部署
    - 水平缩放
    - `HTTPProxy` 构造
- **I**
    - `IAM PassRole`
    - IAM 用户类别
    - `IMAGE ID`
    - AWS EKS 上的 Ingress
        - 通过 NodePort 连接 Pod
        - 连接测试
        - 在 microk8s 上部署 EKS
    - 内联策略
- **J**
    - Java
    - JFrog Artifactory
    - JFrog Container Registry
        - 云提供商
        - Docker 客户端
        - 主机名
        - 密码设置
        - 注册屏幕
        - 仓库创建设置
- **K**
    - `k8sadmin01` 用户测试
    - `k8sdevops01` 用户测试
    - `k8sreadonly01` 用户
    - `k8sreadonly02` 用户
    - K9S
    - Kubelet
    - Kubernetes (K8S)
        - api-server
        - 集群命令行
        - 上下文
        - 发行版
        - Docker 关系
        - 文档
        - 腾空节点
        - Kubelet
        - microk8s
        - 节点
        - pod-public
        - nginx Pod
        - 参见 Pod
        - 和 PV
        - 参见 持久卷 (PV)
        - RBAC
        - 参见 基于角色的访问控制 (RBAC)
        - 重新部署
        - 资源可用性
        - 资源需求
        - 服务与测试
        - 存储卷
        - 工具
            - CNCF
            - HELM
            - 参见 HELM3 (包)
            - 和 K9S
            - Open Lens
            - 工作站
        - `kube-system`
- **L**
    - `label-nginx`
    - `LifeCycleState` 字段值
    - Linux
    - `LoadBalancer` 服务
- **M**
    - 映射 IAM 用户
        - `k8sadmin01` 用户
        - `k8sadmin02` 用户测试
    - 元数据
    - Microk8s
        - 管理员用户上下文
        - HELM3 (包)
        - Ingress 服务
        - 终端窗口
    - 微服务
    - `mkdir` 命令
    - `mkdir container-static-website`
    - `myAWSEKSNodeRole`
    - `mydep01.yaml`
    - `mydeployment` pod
    - `myEKSNodeGroup01`
    - `myEKSNodeGroup02`
    - `mynginx`
    - `myservice02.yaml` 文件
- **N**
    - 命名空间
        - 业务单元
        - 创建
        - 删除
        - 运行命令
        - 工作负载
    - 网络
        - NodePort
        - Web 应用
    - nginx
        - 应用安装
        - 容器
        - 容器镜像包集成
        - pod-public
        - 运行中的 pod-public
        - PVC
        - 标准应用
        - `nginx-light` 包
    - 节点组
        - 添加
        - IAM 角色
        - 缩放配置
    - `NODENAME` 列
    - NodePort
        - Ingress 连接
    - 节点
        - 命令选项
        - 腾空
        - 管理
        - Pod 创建
- **O**
    - Open Lens
    - 开源系统
    - 操作系统 (OS)
        - 架构
        - 容器化基础
        - 包仓库视角
        - 用户虚拟机
- **P, Q**
    - 父节点
    - `PassRole` 权限
    - 持久卷声明 (PVC)
        - 创建
        - nginx 内容
        - 和 PV
    - 持久卷 (PV)
        - AWS EKS 创建
        - 存储卷
        - microk8s Pod
    - Pod
        - 命令行
        - 用于故障排除的连接容器
        - 创建
        - 部署
        - EKS 信息
        - `kubectl` 二进制文件
        - 日志
        - `mydeployment` 选项
        - `port-forward`
        - postgresql
        - PV
        - 自解释的 Web 服务器服务
    - 端口 4567
    - 端口 8080
    - 端口 8083
    - Power node03
    - `PowerUsers`
    - `Projectcontour`
    - 公有子网
- **R**
    - `ReadOnlyMany`
    - 只读用户设置
    - `ReadWriteMany`
    - `ReadWriteOnce`
    - `ReadWriteOncePod`
    - ReplicaSets
        - 可用性和可伸缩性
        - 容器资源
        - 部署
        - 磁盘压力
        - 水平缩放
        - K8S 管理平面
        - Kubernetes 集群
        - `mydep-atscale.yaml`
        - 节点
        - 单 Pod 部署
        - Pod 命令
        - 伸缩系数
        - `scale-deployment.sh` 脚本
        - 垂直缩放
        - 虚拟机
        - 工作节点
    - 仓库创建
    - `REPOSITORY` 列
    - 检索访问密钥
    - 基于角色的访问控制 (RBAC)
        - 管理员角色
        - 认证
        - 授权
        - 可用/预定义
        - 集群管理员
        - `echo` 字符串
        - `get-contexts` 命令
        - Linux 用户
        - microk8s
        - 操作系统用户
        - 质量检查
        - `rolebinding` 更新
        - 静态令牌
        - 测试用户类别
    - `RoleBinding`
- **S**
    - 安全凭证
    - 安全组
    - 服务访问
    - 服务命令
    - 服务文件
    - 部署
    - K8S 服务
    - Sonatype Nexus
    - Spring Boot 应用
    - `storageClassName`
    - `Sync kubeconfig(s)`
- **T**
    - `TARGET_IMAGE`
- **U**
    - Ubuntu
        - docker 官方镜像
        - nginx 包服务器
        - Ubuntu 22.04
        - Ubuntu 22.04 LTS
- **V, W, X, Y, Z**
    - 垂直缩放
    - 虚拟机 (VM)
        - 容器
        - 容器技术
        - 依赖地狱
        - 效率与成本控制
        - Linux
        - nginx (web 服务器) 应用安装
        - 操作系统
        - `ps` 命令
        - 重启
        - Pod 规模
        - 静态网站
        - 部署时间视角
    - 可视化编辑器
    - `volumeHandle`