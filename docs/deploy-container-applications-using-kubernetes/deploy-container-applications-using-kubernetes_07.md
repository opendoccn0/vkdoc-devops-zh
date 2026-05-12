# 11. Kubernetes 基于角色的访问控制（RBAC）

在本章中，我们将学习 Kubernetes 提供的基于角色的访问控制能力，以便我们能够基于最小权限原则，为各类业务用户和技术用户授予访问集群的权限，使他们能够完成各自的工作。

假设我们有三个用户类别：（1）K8S 管理员；（2）DevOps 用户，他们需要一定的（但非管理员）集群访问权限，例如部署应用并监控它们；（3）只读用户，他们只需偶尔检查集群状态。

为此，我们将首先创建相应的操作系统用户，如列表 11-1 所示。

```
sudo useradd -G microk8s -s /bin/bash -m k8sadmin01
sudo useradd -G microk8s -s /bin/bash -m k8sadmin02
sudo useradd -s /bin/bash -m k8sdevops01
sudo useradd -s /bin/bash -m k8sdevops02
sudo useradd -s /bin/bash -m k8sreadonly01
sudo useradd -s /bin/bash -m k8sreadonly02
shiva@eks01:~$ sudo useradd -G microk8s -s /bin/bash -m k8sadmin01
shiva@eks01:~$ sudo useradd -G microk8s -s /bin/bash -m k8sadmin02
shiva@eks01:~$ sudo useradd -s /bin/bash -m k8sdevops01
shiva@eks01:~$ sudo useradd -s /bin/bash -m k8sdevops02
shiva@eks01:~$ sudo useradd -s /bin/bash -m k8sreadonly01
shiva@eks01:~$ sudo useradd -s /bin/bash -m k8sreadonly02
列表 11-1
创建与角色相对应的操作系统用户
```

请注意，在添加用户时，我们只将`microk8s`组添加到了`k8sadmin01`和`k8sadmin02`用户中，这使得这两个用户拥有了对`microk8s`集群的管理员访问权限。我们并没有对`k8sdevops01`、`k8sdevops02`、`k8sreadonly01`和`k8sreadonly02`用户执行此操作；这是有意为之，因为我们接下来将要限制 DevOps 和只读用户的访问范围。

接下来，我们需要为 Kubernetes 设置这些用户。但首先，让我们确认用户已正确设置了操作系统组。你可以对所有其他用户执行相同操作以进行质量检查。

在一个新终端中，以`k8sadmin01`身份登录，可以通过`sudo su -`命令，或者为用户设置密码后登录，如列表 11-2 所示。

```
id
k8sadmin01@wks01:~$ id
uid=1001(k8sadmin01) gid=1002(k8sadmin01) groups=1002(k8sadmin01),1001(microk8s)
k8sadmin01@wks01:~$
列表 11-2
确认操作系统用户设置正确
```

请注意，我们已将该用户添加到`microk8s`组，这使得该用户可以与集群交互；同时，也将其添加到了一个名为`k8sadmins01`的组中，我们将在本章后面为该组授予基于角色的访问控制（RBAC）权限，以便其在集群内部执行操作时使用。

下一步重要操作是在集群中启用 RBAC 功能；至少在`microk8s`中，它默认未开启，因此我们需要以集群管理员身份执行此步骤；请使用一个以集群管理员身份登录的终端——在我的例子中，是`shiva`用户——如列表 11-3 所示。

```
microk8s kubectl config current-context
microk8s status
microk8s enable rbac
shiva@eks01:~$ microk8s kubectl config current-context
microk8s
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
disabled:
rbac                 # (core) Role-Based Access Control for authorisation
cert-manager         # (core) Cloud native certificate management

shiva@wks01:~$
shiva@wks01:~$ microk8s enable rbac
Infer repository core for addon rbac
Enabling RBAC
Reconfiguring apiserver
Adding argument --authorization-mode to nodes.
Restarting apiserver
Restarting nodes.
RBAC is enabled
shiva@wks01:~$
列表 11-3
确认 RBAC 状态并启用 RBAC
```

从上述输出可以看出，RBAC 现已启用。

## 角色

如前所述，Unix 用户`shiva`在我们设置的 Kubernetes 集群上拥有`admin`角色；作为初始/第一个设置集群的用户，`admin`角色会自动分配给创建集群的用户。

我们可以通过检查`kubectl config get-contexts`命令来确认这一点，如列表 11-4 所示。

```
microk8s kubectl config get-contexts
shiva@wks01:~$ microk8s kubectl config get-contexts
CURRENT   NAME       CLUSTER            AUTHINFO   NAMESPACE
*         microk8s   microk8s-cluster   admin
shiva@wks01:~$
列表 11-4
确认我们的角色
```

集群中还有哪些其他可用/预定义的角色？我们可以使用列表 11-5 所示的命令来列出所有可用的集群角色。

注意

我们现在已将管理员操作切换为用户`k8sadmin01`，因为该用户与用户`shiva`在`microk8s` Linux 组中拥有相同权限，这赋予了它们集群级别的访问权限。在下一个输出中，我们已将用户切换为`k8sadmin`，并且在后续操作中，管理员命令将通过`shiva`、`k8sadmin01`或`k8sadmin02`执行，因为从`microk8s`集群的角度来看，它们都是等价的。

```
microk8s kubectl get clusterRole
k8sadmin01@wks01:~$ microk8s kubectl get clusterRole
NAME                                                                   CREATED AT
coredns                                                2023-08-27T23:57:00Z
calico-kube-controllers                                2023-08-27T23:57:03Z
calico-node                                            2023-08-27T23:57:03Z
cluster-admin                                          2023-08-29T21:38:00Z
system:discovery                                       2023-08-29T21:38:00Z
system:monitoring                                      2023-08-29T21:38:00Z
system:basic-user                                      2023-08-29T21:38:00Z
system:public-info-viewer                              2023-08-29T21:38:00Z

system:controller:ttl-after-finished-controller        2023-08-29T21:38:00Z
system:controller:root-ca-cert-publisher               2023-08-29T21:38:00Z
view                                                   2023-08-29T21:38:00Z
edit                                                   2023-08-29T21:38:00Z
admin                                                  2023-08-29T21:38:00Z
k8sadmin01@wks01:~$
列表 11-5
列出所有可用的集群角色

有许多默认角色可用。请注意列表 11-5 底部的`view`角色；该角色授予对集群的只读权限，因此我们的目标是将 Linux 用户`k8sreadonly02`添加到集群的`view`角色中。按照惯例，这需要设置认证和授权；认证涉及在服务器和用户端都进行设置，授权则涉及将用户映射到集群中可用的角色。此设置过程如下：

1.  创建一个用作认证令牌的 base64 字符串。#认证
2.  将认证令牌添加到 Kubernetes API 服务器的静态令牌^(⁶)文件中。#认证
3.  设置 Linux 用户的`.kube/config`文件以使用上述令牌。#认证
4.  更新集群中的`rolebinding`。#授权
5.  测试。

我们一步一步来。

**第 1 步：创建一个用作认证令牌的 base64 字符串。**

生成此令牌有几种不同的方法；我们将以集群管理员用户身份，用几种不同的方式生成令牌。

一种方法是让计算机自动为我们生成，使用列表 11-6 所示的命令。



### 使用 `/dev/urandom` 生成 Token

另一种方式是让用户通过 `echo` 字符串随机输入字符来生成此字符串，如清单 11-7 所示。

```
echo `dd if=/dev/urandom bs=128 count=1 2>/dev/null | base64 | tr -d "=+/" | dd bs=32 count=1 2>/dev/null`
shiva@wks01:~$ echo `dd if=/dev/urandom bs=128 count=1 2>/dev/null | base64 | tr -d "=+/" | dd bs=32 count=1 2>/dev/null`
nDl8pdPHiNIV9dLFAB6UyqinmWeEKe0W
shiva@wks01:~$
清单 11-6
为 Token 值创建 base64 字符串
```

```
echo 'hdfUJgds537Hsg373$&jsg1!lkshfdjshGj&6sd3k2bs' | base64 -i
shiva@wks01:~$ echo 'hdfUJgds537Hsg373$&jsg1!lkshfdjshGj&6sd3k2bs' | base64 -i
aGRmVUpnZHM1MzdIc2czNzMkJmpzZzEhbGtzaGZkanNoR2omNnNkM2syYnMK
shiva@wks01:~$
清单 11-7
使用随机用户输入字符创建 base64 字符串
```

`echo` 内部的字符串是我随意输入的字符，长度为 45 个字符。您可以选择任意随机字符；毕竟，这将用于生成您的机密 Token。

您也可以使用 `/dev/urandom` 生成随机字符串，方法如下；这与第一种方法相同，只是将生成的 Token 文件保存到名为 `mytoken.txt` 的文件中，如清单 11-8 所示。

```
dd if=/dev/urandom bs=48 count=1 2> /dev/null | base64 -i | cut -b 1-61 | tee mytoken.txt
shiva@wks01:~$ dd if=/dev/urandom bs=48 count=1 2> /dev/null | base64 -i | cut -b 1-61 | tee mytoken.txt
UvcnmLKJuzobAWypIJZouuN6/XtpmEr76xbUCStpQ/HRJlNVmMIlG4h9azAKf
shiva@wks01:~$
清单 11-8
生成并保存 Token 文件的命令
```

无论您选择哪种方法生成 Token，务必记下此 Token。

### 第 2 步：将 Auth Token 添加到 Kubernetes API-Server 的静态 Token 文件中

首先，我们需要找到 `microk8s` Kubernetes 集群的配置文件；可以通过查看用于启动集群的启动参数来找到它，如清单 11-9 所示。

```
ps -ef | grep [k]ube-apiserver
k8sadmin01@wks01:~$ ps -ef | grep [k]ube-apiserver
root     1634081       1  5 21:37 ?        00:00:49 /snap/microk8s/5643/kubelite --scheduler-args-file=/var/snap/microk8s/5643/args/kube-scheduler --controller-manager-args-file=/var/snap/microk8s/5643/args/kube-controller-manager --proxy-args-file=/var/snap/microk8s/5643/args/kube-proxy --kubelet-args-file=/var/snap/microk8s/5643/args/kubelet --apiserver-args-file=/var/snap/microk8s/5643/args/kube-apiserver --kubeconfig-file=/var/snap/microk8s/5643/credentials/client.config --start-control-plane=true
k8sadmin01@wks01:~$
清单 11-9
查找配置目录和文件的位置
```

默认的 `microk8s` Kubernetes 集群的静态 Token 文件位于清单 11-9 输出中高亮显示的目录下：

```
/var/snap/microk8s/5643/credentials/
```

文件名是 `known_tokens.csv`，如清单 11-10 所示。

```
k8sadmin01@wks01:/var/snap/microk8s/5643/credentials$ pwd
/var/snap/microk8s/5643/credentials
k8sadmin01@wks01:/var/snap/microk8s/5643/credentials$ ll
total 36
drwxrwx--- 2 root  microk8s 4096 Aug 28 03:09 ./
drwxr-xr-x 9 root  root     4096 Aug 27 23:56 ../
-rw------- 1 root  root       65 Aug 28 03:09 callback-token.txt
-rw-rw---- 1 root  microk8s    0 Aug 28 03:18 certs-request-tokens.txt
-rw-rw---- 1 root  microk8s 1870 Aug 28 00:38 client.config
-rw-rw---- 1 shiva microk8s    0 Aug 28 03:18 cluster-tokens.txt
-rw-rw---- 1 root  microk8s 1880 Aug 27 23:56 controller.config
-rw-rw---- 1 root  microk8s  480 Aug 27 23:56 known_tokens.csv
-rw-rw---- 1 root  microk8s 1874 Aug 27 23:56 kubelet.config
-rw-rw---- 1 root  microk8s 1878 Aug 27 23:56 proxy.config
-rw-rw---- 1 root  microk8s 1878 Aug 27 23:56 scheduler.config
k8sadmin01@wks01:/var/snap/microk8s/5643/credentials$
清单 11-10
`known_tokens.csv` 文件所在位置
```

编辑 `known_tokens.csv` 文件，并在文件底部添加一行，如图 11-1 所述。

![known_tokens.csv 文件的截图。它显示了 admin、kube proxy、system node、controller manager 和 kube scheduler。](img/529282_1_En_11_Fig1_HTML.jpg)

**图 11-1** `known_tokens.csv` 文件截图

该行的格式是：

```
, , 
```

因此，对我们来说，它构建如下：

```
No6sy49awQnHRLmrBmn/kt0ucSLvFYNnPpKcFCpxZ6Yw1Ye2QNop9OybP6Iac,k8sreadonly01,k8sreadonly02,view
```

这意味着对于用户 `k8sreadonly01` 和 `k8sreadonly02`，我们希望授予他们 `clusterrole` "view"，前提是他们携带/使用第一个字段中的这个 Token 进行身份验证。将此行添加到文件底部，保存并退出。

让集群感知这个新 Token 条目的唯一方法是停止集群并重新启动它。

因此，按清单 11-11 所示停止集群。

停止和启动 `microk8s` 需要 root 权限，通常通过 `sudo` 授予；如果您尚未为 `k8sadmin01` 和 `k8sadmin02` 用户授予 `sudo`，您将需要切换到另一个拥有 `sudo` 权限的用户——在我的例子中是 `shiva`。这意味着用户 "shiva" 同时拥有操作系统级别和 `microk8s` 集群级别的管理员权限，而用户 `k8sadmin01` 和 `k8sadmin02` 仅拥有 `microk8s` 集群的管理员权限；从操作系统的角度来看，他们是普通用户。

```
microk8s stop
shiva@wks01:~$ microk8s stop
Stopped.
shiva@wks01:~$
清单 11-11
停止 Kubernetes 集群
```

确保没有残留的 `microk8s` 进程，如清单 11-12 所示。

```
ps -ef | grep [k]ube
shiva@wks01:~$ ps -ef | grep [k]ube
shiva@wks01:~$
#### 没有输出表示没有残留进程，如果有任何进程显示，等待它们自行关闭或终止进程
清单 11-12
确认所有 microk8s 进程已停止
```

然后重新启动 `microk8s` 集群并验证 RBAC 已启用，如清单 11-13 所示。

```
microk8s start
microk8s status
shiva@wks01:~$ microk8s start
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
rbac                 # (core) Role-Based Access Control for authorisation
disabled:
cert-manager         # (core) Cloud native certificate management

registry             # (core) Private image registry exposed on localhost:32000
storage              # (core) Alias to hostpath-storage add-on, deprecated
shiva@wks01:~$
清单 11-13
重新启动 microk8s 集群并检查状态
```

RBAC 已启用，如清单 11-13 的输出所示。

### 第 3 步：设置 Linux 用户的 `.kube/config` 文件以使用前述 Token

在一个新的终端窗口，以 Linux 用户 `k8sreadonly01` 身份登录，如清单 11-14 所示。

```
id
microk8s kubectl config current-context
k8sreadonly01@wks01:~$ id
uid=1005(k8sreadonly01) gid=1006(k8sreadonly01) groups=1006(k8sreadonly01)
k8sreadonly01@wks01:~$
k8sreadonly01@wks01:~$ microk8s kubectl config current-context
Insufficient permissions to access MicroK8s.
You can either try again with sudo or add the user k8sreadonly01 to the 'microk8s' group:
sudo usermod -a -G microk8s k8sreadonly01
sudo chown -R k8sreadonly01 ~/.kube
After this, reload the user groups either via a reboot or by running 'newgrp microk8s'.
k8sreadonly01@wks01:~$
清单 11-14
设置 k8sreadonly01 用户
```

**重要**



在这里，我们不能使用`microk8s`自带的`kubectl`，因为它会不断抱怨未将其添加到`microk8s`用户组（添加后该用户将被授予管理员权限）。因此，我们需要一个独立的`kubectl`客户端程序（即来自 Kubernetes 基金会的同一客户端程序）。

我们不会使用 Ubuntu SNAP 提供的`kubectl`二进制文件（如清单 11-15 所示），而是选择从 Kubernetes 基金会下载并使用该版本。

```
kubectl
k8sreadonly01@wks01:~$ kubectl
Command 'kubectl' not found, but can be installed with:
snap install kubectl
Please ask your administrator.
k8sreadonly01@wks01:~$
清单 11-15
kubectl 二进制文件的可用性
```

我们不要使用安装包，而是直接从此位置安装客户端，此处也包含详细的操作说明：

`https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/`

下载并安装`kubectl`二进制文件的命令如清单 11-16 所示。

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod 755 kubectl
./kubectl version
k8sreadonly01@wks01:~$ curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
% Total    % Received % Xferd  Average Speed  Time     Time     Time  Current
Dload  Upload  Total    Spent    Left  Speed
100   138  100   138    0     0  823    0 --:--:-- --:--:-- --:--:--   826
100 47.5M  100 47.5M    0     0  11.7M  0    0:00:04  0:00:04 --:--:-- 13.2M
k8sreadonly01@wks01:~$
k8sreadonly01@wks01:~$ chmod 755 kubectl
k8sreadonly01@wks01:~$ ./kubectl version
Client Version: v1.28.1
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
The connection to the server localhost:8080 was refused - did you specify the right host or port?
k8sreadonly01@wks01:~$
清单 11-16
安装并执行 kubectl 客户端二进制文件
```

`kubectl`运行正常。注意`./kubectl`命令中的`./`，因为我们是从这个特定的安装目录调用它；接下来，我们使用这个`kubectl`二进制文件运行第一个集群命令`get pods`，如清单 11-17 所示。

```
./kubectl get pods
k8sreadonly01@wks01:~$ ./kubectl get pods

The connection to the server localhost:8080 was refused - did you specify the right host or port?
k8sreadonly01@wks01:~$
清单 11-17
使用新安装的 kubectl 命令以 k8sreadonly01 用户身份获取 Pod 列表
```

注意

`kubectl`二进制文件输出的错误信息可能因版本略有不同，因为该二进制文件在不断更新。

`kubectl`还尚未识别我们的`microk8s`集群；这就是它尝试连接`localhost:8080`的原因——细心的读者会想起，我们的`microk8s` Kubernetes API 服务器运行在`https://localhost:16443`上——我们将此 URL 作为选项传递给命令行，并尝试通过这种方式获取 Pod 信息，如清单 11-18 所示。

```
./kubectl get pods --server https://localhost:16443
k8sreadonly01@wks01:~$ ./kubectl get pods --server https://localhost:16443
Please enter Username: k8sreadonly01
Please enter Password: E0829 22:05:56.175752 1654951 memcache.go:265] couldn't get current server API group list: Get "https://localhost:16443/api?timeout=32s": tls: 
localhost
k8sreadonly01@wks01:~$
清单 11-18
连接到 microk8s API 服务端口

这似乎也不奏效；尽管这次我们成功连接到了 Kubernetes API 服务器，但无法成功通过服务器认证。这是因为虽然我们在服务器端设置了`known_tokens.csv`，但在运行`kubectl`命令的客户端，我们还没有进行配置，而这正是我们接下来几步要做的。

我们需要一个合适的 kube 配置文件供这个`kubectl`使用；首先，在家目录下创建`.kube`目录，继续以`k8sreadonly01`用户身份，使用`mkdir`命令创建一个：

```
mkdir ~/.kube
k8sreadonly01@wks01:~$ mkdir ~/.kube
k8sreadonly01@wks01:~$
```

在另一个终端窗口中，以 Kubernetes 管理员身份（在我的环境中是 Linux 用户`shiva`或`k8sadmin01`，即 Kubernetes“管理员”)，生成 kube 配置所需的集群配置文件。`kubectl`需要的大部分信息，比如服务器 URL 和服务器证书，都包含在`microk8s config`的输出中，因此我们可以利用这一点，如清单 11-19 所示。

```
microk8s config > /tmp/config
cat /tmp/config
shiva@wks01:~$ microk8s config > /tmp/config
shiva@wks01:~$
k8sadmin01@wks01:~$ cat /tmp/config
apiVersion: v1
clusters:
- cluster:
certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUREekNDQWZlZ0F3SUJBZ0lVWmd4TXlNS2JJOHJLcVgyeUdCVSt
YkE9PQotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==
server: https://192.168.0.81:16443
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
token: UUtuZz0K
k8sadmin01@wks01:~$
清单 11-19
kube 配置文件

注意，`microk8s config`提供的是 admin 用户的信息；我们将在后续步骤中更改这些字段，并为`k8sreadonly01`用户进行定制。

切换回 Linux 用户`k8sreadonly01`的窗口；现在我们以`k8sreadonly01`用户的身份，将这个`/tmp/config`文件复制作为我们`.kube/config`文件的起点，如清单 11-20 所示。

```
cp /tmp/config .kube/config
k8sreadonly01@wks01:~$:~$ cp /tmp/config .kube/config
k8sreadonly01@wks01:~$:~$
清单 11-20
将 kube 配置文件复制到目标用户和目录

为了参考，我们在进行任何更改前列出了`~k8sreadonly01/.kube/config`文件，如清单 11-21 所示。现在，我们需要针对`k8sreadonly01`用户定制此配置文件，因为它最初是为 admin 用户准备的。

我们通过编辑文件并更新三个字段来实现；它们分别是：

1.  **user**: 上下文(context)下的字段：

2.  **name**: 用户(users)下的字段：

3.  **token**: 同样位于用户(users)下的字段：

对于字段 1 和 2，名称将从`admin`更改为`k8sreadonly01`；由于原始文件是从 admin 用户复制而来，配置文件会引用 admin，我们将其更改为`k8sreadonly01`，因为这是将要使用此配置文件的用户。

对于字段 3，token 是我们为此特定用户生成的 token（回想一下我们保存在文件`mytoken.txt`中的那个 base64 编码的 token），因此将原始字段（属于 admin 用户的 token）替换为我们为`k8sreadonly01`用户生成的 token 值。更新后的文件如清单 11-22 所示，以供参考。大功告成！现在，kube 配置文件已准备好供`k8sreadonly01`用户使用。

更改前（您的文件可能会有所不同）：

```
shiva@wks01:~$ cat .kube/config
apiVersion: v1
clusters:
- cluster:
certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUREekNDQWZlZ0F3SUJBZ0lVQzZubUZ5ZWxWUy94V2N2NnMxTG5TGc9PQotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==
server: https://192.168.0.81:16443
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
token: WX0K
shiva@wks01:~$
清单 11-21
更改前的 .kube/config 文件

更改后（更改部分已高亮）：


```yaml
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUREekNDQWZlZ0F3SUJBZ0lVQzZubUZ5ZWxWUy94V2N2NnMxTG5TGc9PQotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==
    server: https://192.168.0.81:16443
  name: microk8s-cluster
contexts:
- context:
    cluster: microk8s-cluster
    user: k8sreadonly01
  name: microk8s
current-context: microk8s
kind: Config
preferences: {}
users:
- name: k8sreadonly01
  user:
    token: Dwrf
```

列表 11-22：修改后的 `.kube/config` 文件

另一种审视方式是使用 Linux 的 `diff -y` 命令；图 11-2 高亮显示了仅有的三个差异。

![图 11-2](img/529282_1_En_11_Fig2_HTML.png)

两张命令行界面窗口截图，显示 `diff` 的 `-y` 参数输出。字段 `user`、`name` 和 `token` 已更新并高亮显示。

**图 11-2**  
高亮显示为 `k8sreadonly01` 用户更新的字段的截图

就是这样；`./kube/config` 文件对于 `shiva/admin` 和 `k8sreadonly01/k8sreadonly01`（Linux 用户/K8s 用户）看起来非常相似——主要区别在于他们使用的 K8s 用户名和令牌。现在是时候通过在该集群上执行任何操作来测试这个文件了，让我们尝试获取 Pod，如列表 11-23 所示。

**专家提示**  
Linux 用户名和 K8s 用户名不必匹配。在 `shiva/admin` 的情况下，`shiva` 是 Linux 用户名，而 `admin` 是 K8s 用户名；在 `k8sreadonly01` 的情况下，我们将 Linux 用户名和 K8s 用户名设置为相同，但这并非必须。

```
k8sreadonly01@wks01:~$ ./kubectl get pods
Error from server (Forbidden): pods is forbidden: User "k8sreadonly01" cannot list resource "pods" in API group "" in the namespace "default"
k8sreadonly01@wks01:~$
```

列表 11-23：以 `k8sreadonly01` 用户身份获取 Pod 信息

这次，我们遇到了不同的错误，因为虽然能够通过 K8s API 服务器的身份验证，但还没有任何权限。这些权限将来自下一步，即 `RoleBinding`；以任意管理员用户（如 `shiva` 或 `k8sadmin01/02`）的身份执行 `clusterrolebinding` 步骤，如列表 11-24 所示。

**步骤 4：更新集群中的 RoleBinding。**

```
microk8s kubectl create clusterrolebinding crole-k8sreadonly --clusterrole view --user k8sreadonly01 --user k8sreadonly02
k8sadmin01@wks01:~$ microk8s kubectl create clusterrolebinding crole-k8sreadonly --clusterrole view --user k8sreadonly01 --user k8sreadonly02
clusterrolebinding.rbac.authorization.k8s.io/crole-k8sreadonly created
k8sadmin01@wks01:~$
```

列表 11-24：`RoleBinding` 的命令和输出

这里我们做的，是让用户 `k8sreadonly01` 和 `k8sreadonly02` 在集群级别承担“`view`”角色；这个“`view`”角色允许读取对象，但不能创建/更新/删除任何东西。

这就完成了用户设置；我们已经设置了 Linux/OS 用户，安装了 `kubectl` 二进制文件，配置了 `kubectl` 客户端包，以从用户的 `.kube/config` 文件中获取配置和认证信息，最后授予了该用户在集群内的只读权限。现在是测试的时候了。

**步骤 5：测试。**

像往常一样，以用户 `k8sreadonly01/02` 的身份，我们将运行一个只读操作，即获取 Pod 信息，如列表 11-25 所示。

```
./kubectl get pods
k8sreadonly01@wks01:~$ ./kubectl get pods
NAME                            READY  STATUS            RESTARTS       AGE
mydeployment-55bb4df494-tp4vw   1/1    Running           1 (104m ago)   44h
dep-webserver-7d7459d5d7-5z8qb  0/1    ImagePullBackOff  0              44h
k8sreadonly01@wks01:~$
```

列表 11-25：以用户 `k8sreadonly01` 身份获取 Pod 信息

现在让我们尝试执行一个破坏性操作，该操作需要此集群中的写入类型权限，而此用户没有；因此，预期结果是操作将失败，如列表 11-26 所示。

```
./kubectl delete pod this-pod-will-not-start
k8sreadonly01@wks01:~$ ./kubectl delete pod dep-webserver-7d7459d5d7-5z8qb
Error from server (Forbidden): pods "dep-webserver-7d7459d5d7-5z8qb" is forbidden: User "k8sreadonly01" cannot delete resource "pods" in API group "" in the namespace "default"
k8sreadonly01@wks01:~$
```

列表 11-26：尝试以用户 `k8sreadonly01` 身份删除 Pod

**你的任务**  
你可以为用户 `k8sreadonly02` 设置相同的环境并进行测试。

请注意，当我们创建 `clusterrole` 时，已经授予了该用户绑定权限，正如你看到我们还添加了 `k8sreadonly02` 用户，因此你不需要重复该步骤。

我们的下一个目标是做同样的事情，但这次是针对 DevOps 用户。我们假设 `k8sdevops01` 用户属于 `bu01`，而 `k8sdevops02` 用户属于 `bu02`。

因此，我们希望 `k8sdevops01` 用户在命名空间 `BU01` 内拥有完全权限，而 `k8sdevops02` 用户在命名空间 `BU02` 内拥有完全权限。

因为这是他们的操作边界。

让我们来这样做。设置认证令牌的所有步骤保持不变，除了 `rolebinding`；在命名空间级别管理员的情况下，我们将使用"`edit`"集群角色，它授予这些用户对给定命名空间的创建/读取/更新/删除权限。

1. 以任意管理员用户身份，创建一个 base64 字符串，用作 `k8sdevops01` 和 `k8sdevops02` 用户的令牌，如列表 11-27 所示。

2. 将令牌添加到 Kubernetes API 服务器上的静态令牌文件中，如列表 11-28 所示。

```
dd if=/dev/urandom bs=48 count=1 2> /dev/null | base64 -i | cut -b 1-61 | tee k8sdevops01-token.txt
dd if=/dev/urandom bs=48 count=1 2> /dev/null | base64 -i | cut -b 1-61 | tee k8sdevops02-token.txt
shiva@eks01:~$ dd if=/dev/urandom bs=48 count=1 2> /dev/null | base64 -i | cut -b 1-61 | tee k8sdevops01-token.txt
4Vig
shiva@eks01:~$ dd if=/dev/urandom bs=48 count=1 2> /dev/null | base64 -i | cut -b 1-61 | tee k8sdevops02-token.txt
5ia8
shiva@eks01:~$
```

列表 11-27：为 `k8sdevops01` 和 `k8sdevops02` 用户创建令牌文件

```
echo "4Vig,k8sdevops01,edit" >> /var/snap/microk8s/current/credentials/known_tokens.csv
echo "5ia8,k8sdevops02,edit" >> /var/snap/microk8s/current/credentials/known_tokens.csv
shiva@eks01:~$ echo "4Vig,k8sdevops01,edit" >> /var/snap/microk8s/current/credentials/known_tokens.csv
shiva@eks01:~$ echo "5ia8,k8sdevops02,edit" >> /var/snap/microk8s/current/credentials/known_tokens.csv
```

列表 11-28：将新生成的令牌添加到 `known_tokens.csv` 文件中

**注意**  
确保你使用了正确的令牌值；此处，为了安全，我们截断了所有令牌值，因为它们是敏感信息，应如此对待。

3. 现在，以拥有 `sudo` 权限的用户 `shiva` 身份，我们可以停止和启动 `microk8s` Kubernetes 集群，以使新用户和令牌生效，如列表 11-29 所示。

4. 设置 Linux 用户的 `.kube/config` 文件以使用上述令牌。

切换到 `k8sdevops01` 用户的终端，然后像我们之前所做的那样下载 `kubectl` 二进制文件，如列表 11-30 所示。

```
microk8s stop; sleep 30; microk8s start; sleep 30; microk8s status
shiva@wks01:~$ microk8s stop; sleep 30; microk8s start; sleep 30; microk8s status
Stopped.
microk8s is running
high-availability: no
datastore master nodes: 192.168.0.81:19001
datastore standby nodes: none
addons:
enabled:
dns                  # (core) CoreDNS
localhost:32000
storage              # (core) Alias to hostpath-storage add-on, deprecated
shiva@wks01:~$
```

列表 11-29：重启 `microk8s` 集群


#### 为 `k8sdevops01` 用户安装 `kubectl`

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
mkdir .kube
##### 假设您仍在同一台虚拟机中，且 /tmp/config 文件存在
cp /tmp/config .kube/config
```

```bash
k8sdevops01@wks01:~$ curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
Dload  Upload   Total   Spent    Left  Speed
100   138  100   138    0     0  978    0 --:--:-- --:--:-- --:--:--   985
100 47.5M  100 47.5M    0     0  49.0M  0 --:--:-- --:--:-- --:--:-- 36.0M
k8sdevops01@wks01:~$ chmod 755 kubectl
k8sdevops01@wks01:~$ mkdir .kube
k8sdevops01@wks01:~$ cp /tmp/config .kube/config
```
*列表 11-30*：为用户安装 `kubectl` 二进制文件

编辑 `~/.kube/config` 文件，并按照我们之前为 `k8sreadonly01` 用户所做的，更新相同的三个字段。

*   `user`：（两处）
*   `token`

现在，我们可以测试 `kubectl` 二进制文件是否已为 `k8sdevops01` 用户正确配置，如列表 11-31 所示；预期结果是“禁止”，因为我们尚未在集群内为此用户授予任何权限。

```bash
./kubectl version
./kubectl get pods
```

```bash
k8sdevops01@wks01:~$ ./kubectl version
Client Version: v1.28.1
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
Server Version: v1.27.4
k8sdevops01@wks01:~$
k8sdevops01@wks01:~$ ./kubectl get pods
Error from server (Forbidden): pods is forbidden: User "k8sdevops01" cannot list resource "pods" in API group "" in the namespace "default"
k8sdevops01@wks01:~$
```
*列表 11-31*：为 `kubectl` 授予执行权限并测试进度

同上，`kubectl` 二进制文件运行良好，版本匹配，并且能够连接到 `microk8s` API 服务器——到目前为止一切顺利。下一步是在 Kubernetes 中为此用户设置授权。

1.  **更新 `rolebinding`。**  
    在 K8s 管理员终端上，运行列表 11-32 中所示的 `rolebinding` 命令；请注意，这次我们使用了内置的 `clusterrole` `edit`，它提供几乎等同于管理员的权利，足以让 DevOps 用户执行大多数与集群相关的活动。

```bash
microk8s kubectl create rolebinding nrole-bu01-devops --clusterrole=edit --user k8sdevops01 --namespace bu01
```

```bash
k8sadmin01@wks01:~$ microk8s kubectl create rolebinding nrole-bu01-devops --clusterrole=edit --user k8sdevops01 --namespace bu01
rolebinding.rbac.authorization.k8s.io/nrole-bu01-devops created
k8sadmin01@wks01:~$
```
*列表 11-32*：通过 `RoleBinding` 在集群上授予权限

请注意我们的操作；我们使用了 `clusterrole` `edit`，这是一个预定义的角色，但我们在 `bu01` 命名空间上创建了绑定，这将用户的作用域限定在该命名空间中。

2.  **测试。**  
    在 `k8sdevops01` 用户的终端上，在我们有权访问的命名空间内以及我们**没有**任何访问权限的命名空间内分别运行几个命令，以观察结果，如列表 11-33 所示。

```bash
./kubectl get pods --namespace bu01
./kubectl get pods --namespace default
```

```bash
k8sdevops01@wks01:~$ ./kubectl get pods --namespace bu01
No resources found in bu01 namespace.
k8sdevops01@wks01:~$ ./kubectl get pods --namespace default
Error from server (Forbidden): pods is forbidden: User "k8sdevops01" cannot list resource "pods" in API group "" in the namespace "default"
k8sdevops01@wks01:~$
```
*列表 11-33*：测试访问权限

在命名空间上，我们得到了 `No resources found`，这是一个正常/已授权的响应，因为我们在那里拥有权限，但在 `default` 命名空间上没有权限，因此我们在那里被禁止——两种情况均表现良好。

`GET` 是一个只读操作；让我们进一步扩展测试，以 `k8sdevops` 用户身份在我们拥有特权的命名空间和**没有**特权的命名空间上启动一个容器，并观察结果，如列表 11-34 所示。

```bash
./kubectl run testrun --image nginx --namespace bu01
./kubectl get pods --namespace bu01
./kubectl get pods --namespace bu02
```

```bash
k8sdevops01@wks01:~$ ./kubectl run testrun --image nginx --namespace bu01
pod/testrun created
k8sdevops01@wks01:~$
k8sdevops01@wks01:~$ ./kubectl get pods --namespace bu01
NAME      READY   STATUS    RESTARTS   AGE
testrun   1/1     Running   0          33s
k8sdevops01@wks01:~$
k8sdevops01@wks01:~$ ./kubectl get pods --namespace bu02
Error from server (Forbidden): pods is forbidden: User "k8sdevops01" cannot list resource "pods" in API group "" in the namespace "bu02"
k8sdevops01@wks01:~$
```
*列表 11-34*：用户无权访问的命名空间被拒绝访问

我们还作为一个测试在 `bu01` 内启动了一个容器，并且也是成功的，然后我们尝试列出 `bu02` 中的容器/实例，但立即被拒绝。到目前为止一切顺利。

**您的任务**  
设置 `k8sdevops02` 用户，使其仅拥有对 `bu02` 命名空间的 `edit` 访问权限。

我们已经完成了既定目标；我们创建了三类 K8s 用户，即 `k8s-admins`、`k8s-devops` 和 `k8s-readonly` 用户，并根据在 Kubernetes 集群中完成任务所需的最低权限原则，授予了他们相应的集群权限。但这并非终点；您还可以创建自定义角色并在集群中使用它们；这是另一个日子的高级主题。

## 总结

在本章中，我们学习了 `microk8s` 以及 Kubernetes 总体上提供的基于角色的访问控制（Role-Based Access Control）功能。理解 Kubernetes 提供的各种内置角色非常重要，这样作为管理员，您可以在安全地将各种任务委派给同事和其他集群用户组时充分利用它们。

既然我们已经通过 `microk8s` 的实现掌握了 Kubernetes 的基础知识，是时候开始关注公有云了。运行 Pod 的关键要素之一是容器镜像。

在下一章中，我们将探索一些可用的容器镜像仓库软件和/或服务，因为容器镜像管理是维护和管理基于 Kubernetes 的应用程序的重要组成部分。

# 12. 制品仓库与容器注册表

在本章中，我们将了解一些可用的制品仓库和容器注册表软件和/或服务。这很重要，因为在 Kubernetes 集群中运行工作负载所需的关键要素之一就是容器镜像。我们需要一个集中的地方来存储和管理这些镜像。

## 什么是制品仓库？

正如我们之前所见，一旦软件/应用程序被构建成容器镜像，我们就需要一个地方来存储它。然后，当 Kubernetes 尝试部署工作负载时，它会引用存储容器镜像的位置；然后它会尝试从特定仓库中检索镜像。这是 Kubernetes 正常运行所需的关键能力或支持系统。

在通用的 CI/CD 术语中，这被称为制品仓库；在容器特定的术语中，它被称为容器注册表或容器仓库。如今，许多制品仓库软件既支持包含诸如 Maven、NuGet、Conan 等流行制品类型的传统制品仓库，也支持容器，所有这些都在一个软件包中；其他一些则有单独的软件来托管特定类型的制品。

其他一些容器仓库软件允许对容器进行安全漏洞扫描，并具有广泛的漏洞管理和与安全平台集成的应用，从而推动了 DevSecOps 运动。

关于哪种方案适合每种用例的讨论超出了本书的范围。我们将了解一些可用的流行选项。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

---


### 容器的存储与检索的不同选项

让我们熟悉一下在 Kubernetes 之旅中，可以用来存储和检索容器的常用位置，其基础用例就是容器的存储和检索。

-   **AWS – Elastic Container Registry（弹性容器注册表，简称 ECR）**（[`https://aws.amazon.com/ecr/`](https://aws.amazon.com/ecr/)）：是一项来自 AWS 的云原生服务，我们可以用它来存储和检索我们的容器。
-   **Docker Hub**（[`https://hub.docker.com/`](https://hub.docker.com/)）：类似于 AWS ECR，对于在 Docker 生态系统中工作的人来说会更熟悉。
-   **GCP – Google Container Registry（Google 容器注册表）**（[`https://cloud.google.com/container-registry`](https://cloud.google.com/container-registry)）：“不仅仅是一个私有的 Docker 仓库。容器注册表是为您的团队管理 Docker 镜像、执行漏洞分析，并通过细粒度的访问控制决定谁能访问什么的单一场所。现有的 CI/CD 集成让您可以设置完全自动化的 Docker 流水线，从而获得快速反馈。”

就像我们之前提到的，这些增值功能超出了本书的范围；我们只会学习从这些服务中存储和检索容器的基础用例。

-   **Azure – Azure Container Registry（Azure 容器注册表）**（[`https://azure.microsoft.com/en-us/services/container-registry/`](https://azure.microsoft.com/en-us/services/container-registry/)）：“一个用于 Docker 和开放容器倡议（OCI）镜像的注册表，支持所有 OCI 制品。”
-   **Sonatype Nexus**（[`www.sonatype.com/products/nexus-repository`](http://www.sonatype.com/products/nexus-repository)）：“在您的软件供应链中管理二进制文件和构建制品。”
-   **JFrog Artifactory**（[`https://jfrog.com/pricing/#sass`](https://jfrog.com/pricing/%2523sass)）

还有很多其他的。

这里的关键点是，其中一些制品仓库是自托管的，系统工程师必须预配一台虚拟机或容器，部署该应用程序，并像管理任何其他软件应用程序一样管理它。另一种是容器管理应用程序的 SaaS 版本，例如 ECR、GCR、Docker Hub 等，它们学习曲线短，部署快速。

## Docker Hub

让我们从 Docker Hub 开始。

**前提条件**

-   一个 Docker Hub 账户

首先，让我们从托管容器的 VM 登录到 docker，如清单 12-1 所示。回想一下，在前面章节中，我们创建了 `docker login`，它允许我们推送到任何我们想要存储的仓库。

```
docker login
shiva@wks01:~$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: gitshiva
Password:
WARNING! Your password will be stored unencrypted in /home/shiva/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
Login Succeeded
shiva@wks01:~$
清单 12-1
登录 Docker Hub
```

确认我们构建的容器镜像存在，如清单 12-2 所示。

```
docker images local/mynginx
shiva@wks01:~$ docker images local/mynginx
REPOSITORY      TAG       IMAGE ID       CREATED      SIZE
local/mynginx   01        a5a63ffd59d3   2 days ago   86.2MB
shiva@wks01:~$
清单 12-2
本地机器上的 Docker 镜像列表
```

这里，我们希望将 `local/mynginx:01` 容器上传到 Docker Hub。

我们需要做的第一件事是创建一个新标签，以匹配我们在 Docker Hub 账户上的仓库名称，如图 12-1 所示。

![](img/529282_1_En_12_Fig1_HTML.jpg)

Docker 窗口的截图。从下拉列表中选择了账户名称 Gitshiva。Docker Hub 徽标和搜索栏位于页面顶部。

**图 12-1** – 显示登录 Docker Hub

对我来说，是 `gitshiva`；请使用您自己的 Docker Hub 仓库名称。然后我们可以重新标记镜像，使其与 Docker Hub 仓库名称匹配以保持一致性，如清单 12-3 所示。

```
shiva@wks01:~$ docker image tag local/mynginx:01 gitshiva/mynginx:1.0
shiva@wks01:~$
清单 12-3
重新标记容器镜像
```

让我们确认新标签已添加，如清单 12-4 所示。

```
docker images gitshiva/mynginx
shiva@wks01:~$ docker images gitshiva/mynginx
REPOSITORY         TAG       IMAGE ID       CREATED      SIZE
gitshiva/mynginx   1.0       a5a63ffd59d3   2 days ago   86.2MB
shiva@wks01:~$
清单 12-4
确认标记已生效

在这里，我们可以看到 `gitshiva/mynginx` 被添加为同一 Image ID 的标签；注意 `gitshiva/mynginx` 和 `local/mynginx` 的 Image ID 是相同的。

现在我们准备上传。让我们使用 `docker push` 命令进行上传，如清单 12-5 所示。

```
docker push gitshiva/mynginx:1.0
shiva@wks01:~$ docker push gitshiva/mynginx:1.0
The push refers to repository [docker.io/gitshiva/mynginx]
1e114fab9eb6: Pushed
f7a3d80adbc5: Pushed
49760d369cb5: Pushed
f553c6316d8a: Pushed
bce45ce613d3: Mounted from library/ubuntu
1.0: digest: sha256:36247036a7b0c3c058523935c4596b41ccd1150e677adc45e7ebc14405823a6b size: 1365
shiva@wks01:~$
清单 12-5
上传容器镜像到 Docker Hub
```

你可以看到推送成功了，并且 docker 为上传的镜像提供了一个 SHA256 签名。

我们也在 Docker Hub 门户上确认这一点，如图 12-2 所示。

![](img/529282_1_En_12_Fig2_HTML.jpg)

Docker 窗口的截图。菜单栏上有探索、仓库、组织和帮助。选择了 Gitshiva 账户。它有一个搜索框用于搜索仓库名称和一个创建仓库按钮。显示了已上传镜像的状态。

**图 12-2** – 显示已上传的容器镜像

注意，该镜像仅在 15 分钟前上传，并且是公开的。

**注意：**  
由于此镜像是公开的，该镜像将出现在 Docker Hub 搜索结果中，Docker Hub 的用户将能够下载该容器；因此，请谨慎操作。

另外，请注意镜像在 Docker Hub 上的状态显示为“未扫描”；这是 Docker Hub 的一项付费功能，它将扫描容器是否存在安全漏洞并显示出来。如前所述，我们目前不会对此进行探讨。

现在，这个镜像已准备好被任何 Kubernetes 集群使用；通过适当的引用，集群可以下载此镜像并将其用作其工作负载的一部分。

接下来，我们将在 AWS ECR 上执行相同的操作。



## AWS Elastic Container Registry (ECR)

### 前置要求

-   一个 AWS 账户
-   您可以在`https://aws.amazon.com`注册免费账户。

请注意，在公有云中运行或保持运行中的服务或工作负载可能会产生费用。我们将尽量保持在免费套餐限制内；实际费用可能有所不同。

### 开始使用 ECR

在顶部服务搜索栏中搜索"ECR"，如图 12-3 所示。

![图 12-3：选择 AWS Elastic Container Registry 服务](img/529282_1_En_12_Fig3_HTML.jpg)

上图显示 AWS 管理控制台网页的屏幕截图。在服务中，搜索栏中输入了"ecr"，结果列出了弹性容器注册表、密钥管理服务和密钥管理服务等服务。

**图 12-3** 选择 AWS Elastic Container Registry 服务

进入 Elastic Container Registry 着陆页后，点击"Get Started"按钮创建一个仓库，如图 12-4 所示。

![图 12-4：创建仓库](img/529282_1_En_12_Fig4_HTML.jpg)

上图显示 Amazon 弹性容器注册表的屏幕截图。右侧有一个"Get Started"按钮用于创建仓库。

**图 12-4** 创建一个仓库

当"Create repository"屏幕出现时，我们需要填写详细信息，如图 12-5 所示。

![图 12-5：创建仓库详细信息页面](img/529282_1_En_12_Fig5_HTML.jpg)

上图显示 AWS 中创建仓库页面的屏幕截图。它包含有关可见性设置（选择公开或私有）的常规设置，以及填写仓库名称信息的详细内容。

**图 12-5** 创建仓库详细信息页面

输入您的仓库名称；我将使用`mynginx`，以保持与之前仓库名称的一致性。

**专家提示**：默认的注册表别名将由 AWS 随机生成，之后可以通过"注册表设置"页面进行自定义。

其他选项保留默认值。点击屏幕右下角的"Create repository"按钮，如图 12-6 所示。

![图 12-6：创建仓库的最后一步](img/529282_1_En_12_Fig6_HTML.jpg)

上图显示在 AWS 中创建仓库的最后一步的屏幕截图。它有两个文本框，标题分别为"关于"和"用法"，用于输入仓库的详细描述以及如何使用其中的镜像。

**图 12-6** 创建仓库的最后一步

仓库创建成功，如图 12-7 所示。

![图 12-7：仓库页面显示我们刚刚创建的仓库](img/529282_1_En_12_Fig7_HTML.png)

上图显示 Amazon ECR 仓库列表的屏幕截图。在公有仓库中，列出了仓库名称、URI 和创建时间等详细信息。

**图 12-7** 仓库页面显示我们刚刚创建的仓库

如您所见，仓库已创建，我们可以看到其 URI。

### 安装并配置 AWS CLI

在将镜像上传到仓库之前，我们需要先向 AWS 服务进行身份验证。

为此，我们需要在 Linux 虚拟机上安装 AWS CLI v2。让我们开始吧。各种操作系统的详细安装说明请参阅：[`https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html`](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)。

由于 Linux 是我们工作站的 OS，我们将使用 Linux 安装说明。使用具有`sudo`权限的用户（本例中为`shiva`）安装 AWS CLI v2，如清单 12-6 所示。图 12-8 显示正在下载`awscli`二进制包，图 12-9 显示正在解压包，图 12-10 显示正在安装`awscli`包。

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
```
**清单 12-6** 安装 AWS CLI v2

![图 12-8：下载 AWS CLI v2](img/529282_1_En_12_Fig8_HTML.png)

上图显示 Linux 终端屏幕截图，显示一个 URL 以及数据总量、百分比、接收数据量、传输百分比、平均下载速度、上传速度、总时间、已用时间、剩余时间和当前速度。

**图 12-8** 下载 AWS CLI v2

![图 12-9：解压 AWS CLI v2](img/529282_1_En_12_Fig9_HTML.jpg)

上图显示 Linux 窗口中解压 AWS CLI v2 的屏幕截图。它列出了创建和解压文件的过程。

**图 12-9** 解压 AWS CLI v2

![图 12-10：安装 AWS CLI](img/529282_1_En_12_Fig10_HTML.jpg)

上图显示 Linux 窗口中安装 AWS CLI 的屏幕截图。它包含三行代码来安装和运行程序。

**图 12-10** 安装 AWS CLI

让我们通过运行一个简单的 AWS CLI 命令来确认 AWS CLI 已正确安装，如图 12-11 所示。

![图 12-11：确认 AWS CLI 已正确安装](img/529282_1_En_12_Fig11_HTML.jpg)

上图显示 Linux 窗口中三行程序代码的屏幕截图。它显示了 AWS CLI 命令。

**图 12-11** 确认 AWS CLI 已正确安装

```bash
/usr/local/bin/aws --version
shiva@wks01:~$ /usr/local/bin/aws --version
aws-cli/2.13.13 Python/3.11.4 Linux/5.15.0-79-generic exe/x86_64.ubuntu.22 prompt/off
shiva@wks01:~$
```

### 获取访问密钥

我们现在需要返回 AWS 控制台，获取一个访问密钥 ID 和一个秘密访问密钥，以便 AWS CLI 可以使用它们向 AWS 服务进行身份验证。

以您的 IAM 用户身份登录您的 AWS 账户（本示例中为`shiva`），然后访问以下 URL（您可以复制粘贴此 URL）：

```text
https://us-east-1.console.aws.amazon.com/iam/home#/security_credentials
```

或者访问您的个人资料，然后选择"安全凭证"，如图 12-12 所示。

![图 12-12：浏览到安全凭证页面](img/529282_1_En_12_Fig12_HTML.jpg)

上图显示安全凭证窗口的屏幕截图。账户"Shiva at Gitshiva 2"已登录。列表中包含账户、组织、服务配额、账单仪表板、安全凭证和设置。

**图 12-12** 浏览到安全凭证页面

在页面中间部分，找到"访问密钥"部分。点击"创建访问密钥"来创建您的访问密钥，如图 12-13 所示。

![图 12-13：找到"访问密钥"部分](img/529282_1_En_12_Fig13_HTML.jpg)

上图显示一个包含"访问密钥"标题和一行文本的屏幕截图。它有一个创建访问密钥的按钮。

**图 12-13** 找到"访问密钥"部分

出现一个三步向导；在第 1 步中，选择如图 12-14 所示的选项。

![图 12-14：访问密钥创建向导](img/529282_1_En_12_Fig14_HTML.png)

上图显示访问密钥创建向导窗口的屏幕截图。在"访问密钥最佳实践和替代方案"中，选择了 CLI 单选按钮。已选中协议复选框，下一页按钮位于页面右下角。

**图 12-14** 访问密钥创建向导

第 2 步：保留默认设置，点击"下一步"。

第 3 步：下载您的凭证，如图 12-15 所示。

![图 12-15：最后一步 – 检索访问密钥](img/529282_1_En_12_Fig15_HTML.jpg)

上图显示检索访问密钥窗口的屏幕截图。秘密访问密钥以星号显示。下方列出了访问密钥最佳实践。底部右侧有下载 CSV 文件和完成按钮。

**图 12-15** 最后一步 – 检索访问密钥

现在，让我们回到终端，使用`aws configure`命令配置 AWS CLI 以使用此访问密钥，如图 12-16 所示。

![图 12-16：配置 AWS CLI 以使用访问密钥](img/529282_1_En_12_Fig16_HTML.jpg)

上图显示 Linux 窗口中六行程序代码的屏幕截图。它显示了 AWS 访问密钥 ID、AWS 秘密访问密钥、默认区域名称和默认输出格式的数据。

**图 12-16** 配置 AWS CLI 以使用访问密钥



您可以通过执行 `sts get-caller-identity` 命令来验证配置是否生效，如代码清单 12-7 所示；如果一切设置正确且工作正常，该命令将返回 AWS 账户编号以及您当前登录用户的 ARN（Amazon 资源名称），表明一切正常。

```
aws sts get-caller-identity
shiva@wks01:~$ aws sts get-caller-identity
{
"UserId": "AIDAQAFVWO7Y2NBGEQR6K",
"Account": "000381057009",
"Arn": "arn:aws:iam::000381057009:user/shiva"
}
shiva@wks01:~$
代码清单 12-7
确认 AWS CLI 已完全配置并可正常工作
```

我们可以验证 AWS CLI 能够成功调用 AWS 服务，服务返回了我们的身份信息，表明现在已经完全通过认证。如果由于某种原因未能成功认证，我们本应收到一条错误消息。

如果我们没有传入正确的访问密钥，就会收到错误提示。

很好，现在我们可以使用 AWS CLI 将我们的容器镜像推送到 AWS Elastic Container Registry（ECR）服务。

首先，我们通过执行代码清单 12-8 所示的命令登录 ECR 服务。请记得更新你的公有仓库的 URI：

```
aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/p3e7a3j8
代码清单 12-8
登录 AWS ECR 服务
```

```
aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin 
```

如果登录成功，您应该会收到一条 `Login Succeeded`（登录成功）消息，如图 12-17 所示。

![](img/529282_1_En_12_Fig17_HTML.jpg)

一个命令行界面窗口的截图。其中包含一条警告消息和一个网址。底部显示消息“Login succeeded”（登录成功）。

图 12-17

成功登录 AWS ECR 服务

再次提醒，推荐使用凭据助手（credential helper）。

现在我们需要标记容器镜像，然后将其推送到 AWS ECR，如代码清单 12-9 所示。图 12-18 展示了容器镜像正在被推送到 AWS ECR 的过程。

```
docker images local/mynginx
docker tag local/mynginx:01 public.ecr.aws/c1b1n8j4/mynginx:latest
docker push public.ecr.aws/c1b1n8j4/mynginx:latest
shiva@wks01:~$ docker images local/mynginx
REPOSITORY      TAG       IMAGE ID       CREATED      SIZE
local/mynginx   01        a5a63ffd59d3   2 days ago   86.2MB
shiva@wks01:~$ docker tag local/mynginx:01 public.ecr.aws/c1b1n8j4/mynginx:latest
shiva@wks01:~$ docker push public.ecr.aws/c1b1n8j4/mynginx:latest
The push refers to repository [public.ecr.aws/c1b1n8j4/mynginx]
1e114fab9eb6: Pushed
bce45ce613d3: Pushed
latest: digest: sha256:2b6bbd1eb493138b1eff4732d8f6eb39e6bcda3c90aaa25a76b4a3285c22e2d0 size: 1365
shiva@wks01:~$
代码清单 12-9
标记容器镜像并推送到 AWS ECR
```

![](img/529282_1_En_12_Fig18_HTML.jpg)

一个命令行界面窗口的截图。显示推送到仓库的五个项目，总大小为 1365。

图 12-18

成功标记容器镜像并推送到 AWS ECR

现在，我们可以在 AWS Elastic Container Registry 页面中进行验证，如图 12-19 所示。

![](img/529282_1_En_12_Fig19_HTML.png)

一个 Amazon ECR 仓库页面的截图。在"Mynginx"仓库中，镜像 1 有一个表格，表格列标题为：镜像标签（Image tag）、工件类型（Artifact type）、推送时间（Pushed at）、大小（Size）、图片 URI（Picture URI）和摘要（Digest）。

图 12-19

上传的容器镜像在 AWS ECR 中可见，随时可供使用

专家提示

Docker 镜像 ID **并不同**于 AWS 控制台显示的 Digest SHA256 值。

你可以通过比较 SHA256 签名来验证正确的镜像是否已上传：从 AWS ECR 页面复制 SHA256 值，然后在本地镜像上使用 `grep` 命令进行搜索，如代码清单 12-10 所示。

```
docker image inspect local/mynginx:01 | grep sha256:2b6bbd1eb493138b1eff4732d8f6eb39e6bcda3c90aaa25a76b4a3285c22e2d0
shiva@wks01:~$ docker image inspect local/mynginx:01 | grep sha256:2b6bbd1eb493138b1eff4732d8f6eb39e6bcda3c90aaa25a76b4a3285c22e2d0
"public.ecr.aws/c1b1n8j4/mynginx@sha256:2b6bbd1eb493138b1eff4732d8f6eb39e6bcda3c90aaa25a76b4a3285c22e2d0"
shiva@wks01:~$
代码清单 12-10
比较容器镜像的 SHA256 哈希值
```

注意，此时 SHA256 已匹配。

这确认了正确的容器镜像已上传到 AWS ECR 服务，并且该容器镜像现在可供任何 Kubernetes 集群使用。

接下来，我们将在 JFrog Container Registry 上执行相同的操作。



## JFrog 容器注册表

首先，我们需要在 JFrog 上创建一个账户；访问

```
https://jfrog.com/container-registry/cloud-registration/
```

并注册一个账户。

在注册过程中，我们首先要做出选择是关于云服务提供商，如图 12-20 所示。

![](img/529282_1_En_12_Fig20_HTML.png)

一张 JFrog 注册界面的截图。它有一个标题“软件供应链平台”。它显示一个注册页面，包含电子邮件、名和姓文本框。

**图 12-20** JFrog 注册界面

点击 `Proceed` 进入下一个界面，即“设置你的 JFrog 平台环境”，如图 12-21 所示。

![](img/529282_1_En_12_Fig21_HTML.png)

一张 JFrog 平台环境设置页面的截图。它有主机名、公司、电话和云区域的文本框。托管偏好选项列出了 AWS、Google Cloud 和 Microsoft Azure。

**图 12-21** 提供主机名和托管偏好

现在选择 `AWS`，并选择一个仓库前缀。在我的例子中，我使用的是 `gitshiva`；你可以选择你自己的。

一封激活邮件会被发送；激活它。然后我们就可以开始使用仓库了。

使用你的登录凭据登录 JFrog Web 控制台，然后选择“Docker”作为容器仓库，如图 12-22 所示。

![](img/529282_1_En_12_Fig22_HTML.jpg)

一张 JFrog 窗口的截图，用于选择一个仓库或创建一个新仓库。类型和仓库有下拉菜单。`Set Me Up` 和 `Create a New Repository` 是页面底部的按钮。

**图 12-22** 在 JFrog 容器注册表服务上创建仓库

点击“Set Me Up”；设置进度界面会出现，如图 12-23 所示。

![](img/529282_1_En_12_Fig23_HTML.jpg)

一张显示 DevOps 设置进度的窗口截图。列出了位于北弗吉尼亚州的亚马逊位置和服务器名称 Gitshiva 2。百分比进度条显示为 45%。

**图 12-23** 正在设置中

一旦设置完成，最后一步是设置你的密码；按图 12-24 所示进行设置。

![](img/529282_1_En_12_Fig24_HTML.jpg)

一张密码设置窗口的截图。它有用于输入和验证密码以创建或登录的文本框。`Create a Password` 和 `login` 按钮位于页面底部。

**图 12-24** 设置你的密码

设置好密码并登录后，仓库创建过程就开始了，如图 12-25 所示。

![](img/529282_1_En_12_Fig25_HTML.jpg)

一张 JFrog 欢迎页面的截图。它有一个搜索框，用于查找和选择包类型。显示消息“docker repository was successfully created”。页面底部有 2 个按钮：`I will do it later` 和 `Continue`。

**图 12-25** 仓库创建界面

选择“I'll Do It Later”，然后在左侧导航栏中选择 `Repositories`，如图 12-26 所示。

![](img/529282_1_En_12_Fig26_HTML.png)

一张 JFrog 仓库窗口的截图。左侧列出了 Get Started、Artifactory、X-rays、Distribution 和 Pipelines。选中了 Artifactory 中的仓库。它显示一个表格，表头列有 Key、Type、Project 和 Environment。

**图 12-26** 显示仓库状态

点击图 12-26 中屏幕右侧的“Set Up Client”，这会弹出“What Would You Like To Connect To?”界面，如图 12-27 所示。点击“Docker Client”；会显示拉取和推送一个 hello-world 容器镜像的说明。

![](img/529282_1_En_12_Fig27_HTML.jpg)

一张用于连接到 Docker 客户端的窗口截图。Docker 客户端设置的预估时间为 6 分钟。

**图 12-27** 选择“Docker Client”设置

一旦你点击了“Docker Client”按钮，说明会显示在屏幕上，如列表 12-11 所示；按照这些说明来测试设置。

```
docker login -u shiva@ gitshiva2.jfrog.io
docker pull gitshiva2.jfrog.io/docker/hello-world:latest
docker tag gitshiva2.jfrog.io/docker/hello-world gitshiva2.jfrog.io/docker/hello-world:1.0.0
docker push gitshiva2.jfrog.io/docker/hello-world:1.0.0
shiva@wks01:~$ docker login -u shiva@ gitshiva2.jfrog.io
Password:
WARNING! Your password will be stored unencrypted in /home/shiva/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store
Login Succeeded
shiva@wks01:~$
shiva@wks01:~$ docker pull gitshiva2.jfrog.io/docker/hello-world:latest
latest: Pulling from docker/hello-world
Digest: sha256:dcba6daec718f547568c562956fa47e1b03673dd010fe6ee58ca806767031d1c
Status: Downloaded newer image for gitshiva2.jfrog.io/docker/hello-world:latest
gitshiva2.jfrog.io/docker/hello-world:latest
shiva@wks01:~$ docker tag gitshiva2.jfrog.io/docker/hello-world gitshiva2.jfrog.io/docker/hello-world:1.0.0
shiva@wks01:~$ docker push gitshiva2.jfrog.io/docker/hello-world:1.0.0
The push refers to repository [gitshiva2.jfrog.io/docker/hello-world]
01bb4fce3eb1: Pushed
1.0.0: digest: sha256:7e9b6e7ba2842c91cf49f3e214d04a7a496f8214356f41d81a6e6dcad11f11e3 size: 525
shiva@wks01:~$
```

**列表 12-11** 登录 JFrog Artifact 仓库并用 hello-world 进行测试

> **专家提示** 使用凭证助手来提高安全性。

我们想要上传的镜像是 `local/mynginx`，如列表 12-12 所示。

```
docker image ls local/mynginx
shiva@wks01:~$ docker image ls local/mynginx
REPOSITORY      TAG       IMAGE ID       CREATED      SIZE
local/mynginx   01        a5a63ffd59d3   2 days ago   86.2MB
shiva@wks01:~$
```

**列表 12-12** 列出我们想要上传的容器镜像

像之前一样，我们首先给它打一个容易识别的标签，如列表 12-13 所示。

```
docker tag local/mynginx:01 gitshiva2.jfrog.io/docker/mynginx:latest
shiva@wks01:~$ docker tag local/mynginx:01 gitshiva2.jfrog.io/docker/mynginx:latest
shiva@wks01:~$
```

**列表 12-13** 标记我们的 `local/mynginx` 镜像

然后，我们使用列表 12-14 中所示的命令，将容器镜像推送到远程仓库，这和之前的操作是一样的。

```
shiva@wks01:~$ docker push gitshiva2.jfrog.io/docker/mynginx:latest
The push refers to repository [gitshiva2.jfrog.io/docker/mynginx]
1e114fab9eb6: Pushed
f7a3d80adbc5: Pushed
49760d369cb5: Pushed
f553c6316d8a: Pushed
bce45ce613d3: Pushed
latest: digest: sha256:2b6bbd1eb493138b1eff4732d8f6eb39e6bcda3c90aaa25a76b4a3285c22e2d0 size: 1365
shiva@wks01:~$
```

**列表 12-14** 将镜像推送到 JFrog Artifact 仓库

我们可以通过在 JFrog 仓库中查看容器镜像来确认推送操作是否成功，如图 12-28 所示。

![](img/529282_1_En_12_Fig28_HTML.png)

一张 JFrog 仓库窗口的截图。Artifactory 中的 Artifact 被选中。在 docker 文件夹下选中了 Mynginx 文件夹。它显示了一般信息，如名称、仓库路径、文件 URL、创建时间、包信息和依赖项。

**图 12-28** 容器镜像已准备好使用

这确认了正确的容器镜像已上传到 JFrog 的容器注册表服务，并且该容器镜像现在可供任何 Kubernetes 集群使用。



## 总结

在本章中，我们学习了三种不同的容器仓库解决方案，以及如何为镜像打标签并将其上传到这些容器仓库解决方案中，以供任何`kubernetes`集群使用。市场上有很多容器仓库解决方案；这里只是列举了一些流行的解决方案及其使用方法。

现在，我们已经通过`microk8s`的`kubernetes`解决方案掌握了`kubernetes`的基础知识，学习了容器、`容器注册表`、`RBAC`和节点管理等概念，我们已经准备好进入下一阶段了。

在下一章中，我们将开始探索 AWS Elastic Kubernetes Service（Amazon 弹性 Kubernetes 服务），这是一个流行的解决方案，因为它简化了我们在前几章中遇到的许多管理负担，例如节点管理和工作负载管理等。

