# .env

key1=value1

key2=value2

```

- 从文件（`--from-file`）：键为文件名或指定的键，值为文件内容（适用于指定文件或指定目录下的所有文件）：

```

--from-file=dir --from-file=file1.txt --from-file=key=file2.txt

```

- 从字面值（`--from-literal`）：

```

--from-literal=key1=value1 --from-literal=key2=value2

```

#### `kubectl create secret`

创建 Secret 资源。有三种可用形式：

- `create secret generic`：与 `create configmap` 非常相似，从环境变量风格的文件、文件和字面值中添加键值对。

- `create secret docker-registry`：创建用作 `imagePullSecrets` 的 Secret（详见第 11 章“使用私有 Docker 仓库”一节）。有两种形式：基于 Docker 配置文件（`--from-file`）或通过指定仓库信息（`--docker-server`、`--docker-username`、`--docker-password` 和 `--docker-email`）。

- `create secret tls`：基于存储在文件中的公钥/私钥对（`--cert` 和 `--key`）创建 TLS Secret。

### 暴露 Pod

#### `kubectl create service`

创建 Service 资源。有四种可用形式，分别对应每种 Service 类型：

- `create service clusterip` 创建 ClusterIP Service，通过 `--tcp` 标志指定端口：

```

kubectl create service clusterip my-svc \

  --tcp=8084:80

```

将添加选择器 `app=my-svc`，以匹配具有该标签的 Pod。你可能需要编辑该选择器以匹配目标 Pod 的标签。

你可以通过 `--clusterip=x.y.z.a` 为 Service 指定自定义 IP，或通过 `--clusterip=None` 创建无头 Service。

- `create service nodeport` 创建 NodePort Service。除了 `clusterip` 的变体之外，还可以通过 `--node-port` 标志指定节点端口：

```

kubectl create service nodeport my-svc \

```



# `kubectl` 命令参考

## 创建 Service

- `--tcp=8084:80 --node-port=30080`

- `create service loadbalancer`：创建一个 LoadBalancer 类型的 Service，使用 `--tcp` 标志指定集群 IP 端口：
  ```

  kubectl create service loadbalancer my-svc \

  --tcp=8084:80

  ```
  注意：无法为底层节点端口指定端口号。

- `create service externalname`：创建一个 ExternalName 类型的 Service：
  ```

  kubectl create service externalname my-svc \

  --external-name=an-svc.domain.com

  ```

#### `kubectl expose`

暴露一个可应用的资源（Service、Pod、ReplicaSet、Deployment）并创建一个新的 Service 资源。

### 授权

- `kubectl create role`
- `kubectl create clusterrole`
- `kubectl create rolebinding`
- `kubectl create clusterrolebinding`
- `kubectl create serviceaccount`
- `kubectl auth`

以上所有命令用于创建和验证授权。详情见第 11 章的“授权”部分。

### 注释和标签

- `kubectl annotate`：为任何类型的资源附加元数据，这些元数据不被 Kubernetes 使用，而是供工具或系统扩展使用。

- `kubectl label`：编辑任何类型资源上的标签，这些标签用作选择器。

### 与应用程序交互

- `kubectl attach`：附加到现有容器中正在运行的进程，并显示其输出。

- `kubectl exec`：在现有容器中执行新命令。

- `kubectl cp`：在现有容器和本地计算机之间复制文件。

  源文件和目标文件的语法如下：
  - `/path/to/file`：本地计算机上的文件
  - `pod:/path/to/file`：Pod 容器中的文件
  - `namespace/pod:/path/to/file`：命名空间中 Pod 容器中的文件

  `-c container` 标志指定 Pod 中目标的具体容器。

- `kubectl describe`：显示资源的详细信息。

- `kubectl logs`：打印 Pod 中容器的日志。

- `kubectl port-forward`：将本地端口转发到 Pod：
  ```

  kubectl port-forward type/name local-port:remote-port

```
`type` 可以是 Pod、管理 Pod 的工作负载（ReplicaSet、Deployment 等），或暴露 Pod 的 Service。

`--address ip` 标志指定要监听的本地地址，默认为 `127.0.0.1`。

- `kubectl proxy`：在本地机器上运行一个代理，连接到 Kubernetes API 服务器。

- `kubectl top`：显示节点或 Pod 的资源使用情况（CPU/内存/存储）。

### 管理集群

- `kubectl taint`：编辑节点的污点。

- `kubectl uncordon`：将节点标记为可调度。

- `kubectl cordon`：将节点标记为不可调度。

- `kubectl drain`：通过将节点标记为不可调度并驱逐该节点上的 Pod，为节点维护做准备。

- `kubectl certificate`：批准/拒绝证书签名请求。

- `kubectl cluster-info`：显示主节点和服务的地址。`dump` 子命令转储所有适合调试和诊断集群问题的信息。

- `kubectl version`：显示客户端和服务器的版本。

### 获取文档

- `kubectl api-versions`：显示服务器上支持的 API 版本。

- `kubectl api-resources`：显示服务器上支持的 API 资源。

- `kubectl explain`：列出并记录资源的字段。

- `kubectl options`：显示所有命令支持的通用标志。

- `kubectl help`：显示关于 `kubectl` 的内置帮助。

### Helm

Helm 是 Kubernetes 的包管理器。Helm charts 是帮助定义、安装和升级 Kubernetes 应用程序的包，这些 charts 存储在 Helm 仓库中。您可以使用 `helm` 命令来搜索、安装、升级、回滚和卸载 charts。

#### 在开发机上安装 Helm

Helm 由一个二进制文件 `helm` 组成。您可以通过手动下载该二进制文件或使用系统的包管理器来安装它。以下是针对不同操作系统下载和安装二进制文件的说明。您可以在 [`github.com/helm/helm/`](https://github.com/helm/helm/releases) 获取最新版本。

[发布版本](https://github.com/helm/helm/releases)

##### Linux

```bash
curl -LO https://get.helm.sh/helm-v3.3.0-linux-amd64.tar.gz
tar zxvf helm-v3.3.0-linux-amd64.tar.gz
sudo mv ./linux-amd64/helm /usr/local/bin/helm
```

测试是否安装正确：

```bash
helm version --short
v3.3.0+g8a4aeec
```

##### macOS

```bash
curl -LO https://get.helm.sh/helm-v3.3.0-darwin-amd64.tar.gz
tar zxvf helm-v3.3.0-linux-amd64.tar.gz
sudo mv ./linux-amd64/helm /usr/local/bin/helm
```

测试是否安装正确：

```bash
helm version --short
v3.3.0+g8a4aeec
```

##### Windows

```bash
curl -LO https://get.helm.sh/helm-v3.3.0-windows-amd64.zip
```

解压下载的文件，然后将 `helm` 二进制文件移动到您的 `PATH` 中：

```bash
helm version --short
v3.3.0+g8a4aeec
```

#### 安装 Charts

Charts 存储在 Helm 仓库中。您可以使用 Helm Hub ([`hub.helm.sh/`](https://hub.helm.sh/)) 来发现新的仓库。

`helm repo` 命令帮助您管理有访问权限的仓库。安装后，您会发现自己没有任何可访问的仓库：

```bash
helm repo list
Error: no repositories to show
```

您可以使用 `helm repo add` 命令添加一个新的仓库，例如：

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
"bitnami" has been added to your repositories
```

```bash
helm repo list
NAME URL
bitnami https://charts.bitnami.com/bitnami
```

现在，您可以从此仓库安装一个 chart：

```bash
helm install my-wp-install bitnami/wordpress
[...]
```

稍后，当有新版本发布时，您可以使用 `helm upgrade` 命令升级您的安装：

```bash
helm upgrade my-wp-install bitnami/wordpress
Release "my-wp-install" has been upgraded. Happy Helming!
[...]
```

您可以使用 `helm history` 管理已部署版本的修订历史：

```bash
helm history my-wp-install
REVISION UPDATED STATUS CHART APP VERSION DESCRIPTION
1 Sat Aug 10 10:39:04 2020 superseded wordpress-9.4.2 5.4.1 Install complete
2 Sat Aug 15 10:46:54 2020 deployed wordpress-9.4.3 5.4.2 Upgrade complete
```

如有必要，您可以回滚到之前的版本：

```bash
helm rollback my-wp-install 1
Rollback was a success! Happy Helming!
```

```bash
helm history my-wp-install
REVISION UPDATED STATUS CHART APP VERSION DESCRIPTION
1 Sat Aug 10 10:39:04 2020 superseded wordpress-9.4.2 5.4.1 Install complete
2 Sat Aug 15 10:46:54 2020 superseded wordpress-9.4.3 5.4.2 Upgrade complete
3 Sat Aug 15 10:50:59 2020 deployed wordpress-9.4.2 5.4.1 Rollback to 1
```

您可以使用 `helm uninstall` 命令卸载软件包：

```bash
helm uninstall my-wp-install
release "my-wp-install" uninstalled
```

#### 创建您自己的 Charts

`helm create` 命令用于创建您自己的软件包。运行此命令时，它会为您创建一个包含默认应用程序的新目录结构：

```bash
helm create my-nginx
Creating my-nginx
```

```bash
tree my-nginx
my-nginx
├── charts
├── Chart.yaml
├── templates
│   ├── deployment.yaml
│   ├── _helpers.tpl
│   ├── hpa.yaml
│   ├── ingress.yaml
│   ├── NOTES.txt
│   ├── serviceaccount.yaml
│   ├── service.yaml
│   └── tests
│       └── test-connection.yaml
└── values.yaml
```

`Chart.yaml` 文件包含有关软件包的元数据。

`templates` 目录包含 Kubernetes 清单，这些清单将用于部署构成应用程序的不同资源（如 Deployment、Service、Ingress、ServiceAccount 和 Horizontal Pod Autoscaler）。如果您查看其中一个文件，会发现这些清单是模板化的。

`values.yaml` 文件包含用于个性化最终清单的值，这些清单由模板创建。

Helm 使用 Go 模板引擎，您可以在 [`helm.sh/docs/chart_template_guide/`](https://helm.sh/docs/chart_template_guide/) 找到相关语言的详细信息。

您完全可以自由删除 `templates` 目录和 `values.yaml` 中的文件，并创建自己的模板和值文件；如果您的应用程序与默认配置相似，也可以直接编辑这些文件。

当您完成对模板和值文件的编辑后，可以使用 `helm package` 命令打包您的 Chart：

```bash
```


`$ helm package my-nginx/`

```
Successfully packaged chart and saved it to: my-nginx-0.1.0.tgz
```

此命令会创建一个包含您模板的归档文件。您可以将此 Chart 分发给 Helm 仓库，也可以在本地通过以下命令使用它：

```bash
$ helm install test-my-nginx ./my-nginx-0.1.0.tgz
```

[...]

### Kustomize

与基于模板的`Helm`不同，`Kustomize`基于定制化思想。当您需要在有限数量的环境中复用清单文件来部署应用时，此工具非常有用。

为此，您首先定义包含所有环境公共基础的`base`清单；然后创建`overlays`，通过向这些基础清单应用`patches`和`transformers`，为每个环境定制化基础清单。

## 第 16 章 命令行工具

#### 开发与生产环境示例

对于这个典型场景，我们将创建一个`base`目录，其中包含两个环境共用的基础清单，然后创建`dev`和`production`目录，分别用于部署到开发环境和生产环境。

我们将创建以下文件结构：

```bash
$ tree .

.

├─ base

│   ├─ deployment.yaml

│   ├─ kustomization.yaml

│   └─ service.yaml

├─ dev

│   ├─ kustomization.yaml

│   ├─ namespace.yaml

│   └─ resources-patch.yaml

└─ production

    ├─ kustomization.yaml

    ├─ namespace.yaml

    └─ resources-patch.yaml
```

```yaml
// base/deployment.yaml

apiVersion: apps/v1

kind: Deployment

metadata:

  labels:

    app: nginx

  name: nginx

spec:

  selector:

    matchLabels:

      app: nginx

  template:

    metadata:

      labels:

        app: nginx

    spec:

      containers:

      - image: nginx

        name: nginx
```

```yaml
// base/service.yaml

apiVersion: v1

kind: Service

metadata:

  labels:

    app: nginx

  name: nginx

spec:

  ports:

  - name: http

    port: 80

    protocol: TCP

    targetPort: 80

  selector:

    app: nginx

  type: ClusterIP
```

```yaml
// base/kustomization.yaml

resources:

- deployment.yaml

- service.yaml
```

从`base`目录下，您可以使用以下命令：

```bash
$ cd base

$ kubectl apply -k .

service/nginx created

deployment.apps/nginx created
```

```bash
