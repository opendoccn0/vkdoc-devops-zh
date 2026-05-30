# Source: localnews-helm/templates/location-extractor-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
...
```

代码清单 6-6

状态部分报告的安装详情

已创建的 Pod 资源如代码清单 6-7 所示，可以通过熟悉的 `kubectl get pods` 命令获取。

```
NAME                                  READY   STATUS    feed-scraper-75b8c8bf54-8zw8h         1/1     Running
location-extractor-654664f599-xhrx6   1/1     Running
news-backend-648ccd5bff-6tdnc         1/1     Running
news-frontend-6558bd8d67-ms5lj        1/1     Running
postgis-8cdc94675-x6hgj               1/1     Running
```

代码清单 6-7

列出由 Operator 创建的资源

这运行得相当好！但我们必须承认，我们使用的自定义资源非常简单。现在，让我们在 `spec` 部分添加一些配置参数。

#### 通过添加 Helm 参数修改 CRD

如果我们想更改应用程序的配置该怎么办？也许我们想更新当前使用的新闻源，因为我们认为 CNN 比 BBC 更合适。这是一个很好的例子，可以探索 CRD 的 `spec` 部分中的值如何映射到 Helm 参数。现在，让我们通过清单 6-8 中所示的自定义资源 `LocalNewsApp` 添加 CNN 的 feeds URL，并将其作为更新应用到已部署的名为 `mynewsapp` 的自定义资源中。找出如何操作非常简单。我们只需要查看 Helm chart 中的 `values.yaml` 文件。

```yaml
apiVersion: kubdev.apress.com/v1alpha1
kind: LocalNewsApp
metadata:
  name: mynewsapp
spec:
  feedscraper:
    envVars:
      feeds:
        value: http://rss.cnn.com/rss/edition_world.rss
```

清单 6-8

通过自定义资源规范配置由 Operator 管理的资源

通过运行 `kubectl apply -f snippets/chapter6/news-sample2.yaml` 更新现有的自定义资源。此示例演示了如何从 CR 的 `spec` 部分设置 Helm 参数。`spec` 中的值会直接转换为相应的 Helm 参数。让我们通过检查 Operator 的日志（如清单 6-9 所示）来了解此更改所产生的影响。

```json
{"level":"info","ts":1639410376.32279,"logger":"helm.controller","msg":"已升级版本","namespace":"default","name":"mynewsapp","apiVersion":"kubdev.apress.com/v1alpha1","kind":"LocalNewsApp","release":"mynewsapp","force":false}
```

清单 6-9

修改自定义资源规范后的 Operator 日志

这也意味着我们的 Helm 安装必定有另一个修订版本。让我们通过再次运行 `helm list` 来验证这一点。结果如清单 6-10 所示。

```
NAME       NAMESPACE  REVISION  STATUS    CHART                 mynewsapp  default    2         deployed  localnews-helm-1.0.0
```

清单 6-10

更改自定义资源后的 Helm 修订版本

要检查应用程序现在是否确实使用 CNN 作为新的 RSS 源，你可以访问浏览器中的 News-Frontend。如果你点击地图上呈现的新闻，应该会找到来自 CNN 的新闻条目。虽然在本书的前几章中，我们向你介绍了通过 NodePort 暴露的 News-Frontend 的 Kubernetes Service，但这通常不是人们在*运行时阶段*会做的事情。Helm chart 已经配置为正确暴露应用程序：通过 Kubernetes Ingress。可以通过进一步配置 `LocalNewsApp` CR 的 `mynewsapp` 实例来激活 Ingress。你所要做的就是使用 Minikube 虚拟机的 IP 地址更新文件 `snippets/chapter6/news-sample3.yaml`。你可以通过在命令行上运行 `minikube ip` 来获取该 IP 地址。之后，运行 `kubectl apply -f snippets/chapter6/news-sample3.yaml` 来更新 CR。通过运行 `kubectl get ingress`，你可以获取 UI 暴露的 URL。你应该会在数据库中找到旧的 BBC 新闻条目，同时也能找到来自 CNN 的新条目！注意，如果你使用的是 Minikube，请确保已启用 ingress 插件（`minikube addons enable ingress`）。

让我们反思一下到目前为止实际发生的情况。我们更改了 CR，Operator 同步了其操作对象，即 Helm 根据新状态创建的资源。但这是如何工作的呢？控制器运行一个协调循环，当其中一个被监视的 CRD 发生更改时，该循环会被触发。在这种情况下，会执行一个 Helm 升级命令，该命令将升级当前的 Helm 版本。这是一个很好的功能，但另一个方向呢：如果有人更改了其管理的某个资源，即我们的 Operator 是否能够禁止所谓的配置漂移？

#### 修改 Operator 拥有的资源

为了回答这个问题，我们将手动删除由 Operator 管理的一个 Deployment。如果我们删除了一个 Pod，由于 ReplicaSet 会监视正在运行的 Pod，因此会启动一个新的 Pod。但是，如果我们删除了 Deployment 而 Operator 没有管理它，Kubernetes 不会创建新的 Deployment。为什么？因为没有告诉 Kubernetes 执行此操作的期望状态。这种情况随着我们的 Operator 的出现而改变，因为它通过所谓的所有者引用来监视所有被管理资源。每当一个由我们的 CRD 拥有的资源（例如，Deployment `location-extractor`）发生更改时，这将触发另一个协调循环，该循环会将资源与 Helm 版本中的清单进行比较。如果预期资源与实际资源之间存在任何偏差，Operator 将通过 Kube-API 创建缺失的资源或修补现有的资源。让我们通过删除 Location-Extractor Deployment 来演示这一点，运行命令 `kubectl delete deployment location-extractor`。如果你运行 `kubectl get deployments`，你会看到如清单 6-11 所示，已删除的 Deployment 立即被重新创建。

```
NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
feed-scraper         1/1     1            1           20m
location-extractor   1/1     1            1           5s
news-backend         1/1     1            1           20m
news-frontend        1/1     1            1           20m
postgis              1/1     1            1           20m
```

清单 6-11

Helm Operator 重新创建已删除的 Deployment

现在让我们看看更改 Deployment 规范会发生什么。要编辑 Deployment，请运行 `kubectl edit deployment location-extractor`。你的默认文本编辑器将弹出，你可以将 `spec.replicas` 属性从 1 更改为，比如说，2。命令 `kubectl describe deployments location-extractor` 显示，期望的副本数已从 2 重置为 1，如清单 6-12 所示。这是因为 Operator 修补了 Deployment，使其符合 Helm 版本的期望状态。

```
Events:
```

Type    Reason             Age  From                   Message

----    ------             ---  ----                   -------

Normal  ScalingReplicaSet  12s  deployment-controller  Scaled up replica set `location-extractor-c9767f4bd` to 2

Normal  ScalingReplicaSet  11s  deployment-controller  Scaled down replica set `location-extractor-c9767f4bd` to 1

清单 6-12

Helm Operator 修补漂移的副本配置

如果我们更改资源中未由相应 Helm 模板定义的部分，Operator 将忽略这些更改，并保持资源不变。一个关于 Kubernetes 标签未被 Operator 移除的示例可以在清单 6-13 中找到，你通过运行 `kubectl label deployments location-extractor untouched=true` 设置标签，然后通过运行 `kubectl get deployments location-extractor --show-labels` 查看它们。

```
NAME                READY  LABELS
location-extractor  1/1    app=location-extractor,untouched=true
清单 6-13
Helm Operator 忽略资源规范中不受管理的部分
```

我们在最后两节中体验到的内容总结在图 6-6 中。我们通过 CRD 使用了一个抽象，定义了期望状态，该状态在两个方向上进行同步。与使用普通 Helm 相比，这带来了真正的附加值。没有 Operator 的普通 Helm 部署是一个手动步骤，在模板或参数更改时不会自动触发，也无法禁止任何配置漂移。

![](img/514847_1_En_6_Fig6_HTML.png)

图 6-6

Helm Operator 协调 CRD 和受管资源

### 删除 CRD

还有什么需要检查的吗？没错，我们应该做一些清理工作，方法是删除 CR 并运行 `kubectl delete -f snippets/chapter6/news-sample3.yaml`。Operator 将触发 Helm 卸载 Chart，从而移除之前创建的所有资源。你可以通过再次查看正在运行的 Operator 日志来跟踪此过程，日志会输出 `Uninstalled release`。然后，`helm list` 命令将返回空结果。之后，你可以安全地使用 `Ctrl+C` 停止正在运行的 Operator。

### 一个 Chart 统治所有？

Operator SDK 让我们能够基于现有的 Helm Chart 快速生成一个 Operator。然而，Operator 的能力远不止于安装、修改、卸载以及协调本地新闻应用的期望状态与实际状态。让我们回顾一下在第 4 章中的讨论。我们展示了如何通过 CRD 为本地新闻应用的 Feed-Scraper 组件创建一个抽象。通过这种方式，我们能够使用 `FeedAnalysis` CRD 部署多个 Feed-Scraper 实例。

使用我们当前的 Helm Operator，我们同样可以生成 Feed-Scraper Deployment，并告诉它使用不同的 feed，例如 BBC 或 CNN。但是，BBC 和 CNN 始终由同一个 Feed-Scraper 组件覆盖。我们无法表达希望拥有多个读取不同 feed 的 Feed-Scraper 实例。显然，我们可以按照第 4 章中多次尝试的讨论来修改 Feed-Scraper 的代码。但由于维护起来更容易，让我们通过添加另一个 CRD 来扩展现有的 Operator，以实现图 6-7 所示的场景。该图展示了添加新 CRD 后 Operator 的内部结构。有一个控制器管理器，现在维护着两个控制器，每个 CRD 对应一个。

![](img/514847_1_En_6_Fig7_HTML.png)

图 6-7: 监视多个 CRD 的 Helm Operator

要向现有 Operator 添加另一个 CRD，我们使用 `create api` 命令。要为 `FeedAnalysis` CRD 创建这个新端点，请从 `k8s/operator/localnews-operator-helm` 文件夹运行 `operator-sdk create api --group kubdev --version v1alpha1 --kind FeedAnalysis`。

这会在 `k8s/operator/localnews-operator-helm/helm-charts/feedanalysis` 中生成一个新的 Helm Chart，并将我们的 CRD 添加到 `watches.yaml` 中。然后，Helm Operator 控制器管理器将运行一个名为 `feedanalysis-controller` 的附加控制器，负责管理新的 CRD。

生成的资源和代码对我们来说是一个很好的起点。但我们不需要所有内容。因此，删除所有不必要的资源：`hpa.yaml`、`ingress.yaml`、`service.yaml`、`deployment.yaml`、`NOTES.txt` 以及 `templates` 文件夹中的 `tests` 文件夹。然后，从我们已经生成的 Helm Chart 中复制 Feed-Scraper Deployment YAML。它位于 `helm-charts/localnews-helm/templates/feed-scraper-deployment.yaml`。将其复制到 `helm-charts/feedanalysis/templates` 文件夹中。此外，从 `values.yaml` 中删除除 `serviceAccount` 部分以外的所有内容，并从 `helm-charts/localnews-helm/values.yaml` 中添加 `feedscraper` 和 `localnews` 部分。你也可以参考我们完整的 Helm Operator。如前所述，你还可以在仓库的 `k8s/operator/news-operator-helm` 文件夹中找到示例。

在 Feed-Scraper Deployment YAML 中，我们现在必须确保部署的资源的命名对于每个 Helm 版本都是唯一的。这是必要的，因为我们希望能够并排运行多个 Feed-Scraper 部署在同一个命名空间中。对于这个任务，我们可以利用生成到 `_helpers.tpl` 文件中的命名模板。在代码清单 6-14 中，我们使用命名模板 `feedanalysis.fullname` 和 `feedanalysis.selectorLabels` 来设置 `metadata.name` 和 `matchLabels`。

> **注意：** Helm 命名模板，有时也称为局部模板或子模板，提供了定义功能的能力，这些功能可以使用 `include` 函数在不同的模板中重用。按照惯例，命名模板通常存放在名为 `_helpers.tpl` 的文件中。

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: {{ include "feedanalysis.fullname" . }}
...
spec:
...
selector:
matchLabels:
{{- include "feedanalysis.selectorLabels" . | nindent 6 }}
代码清单 6-14: 使 name 和 matchLabels 在每个 Helm 版本中唯一
```

在代码清单 6-15 中，我们用它来相应地设置 Pod 的标签。此外，我们使用 Chart 名称作为容器名称。

```
template:
metadata:
labels:
{{- include "feedanalysis.selectorLabels" . | nindent 8 }}
spec:
containers:
- name: {{ .Chart.Name }}
代码清单 6-15: 使模板部分标签和容器名称在每个 Helm 版本中唯一
```

现在让我们测试新功能。首先，你必须重新安装 Operator。停止当前的 `make` 进程（如果仍在运行），然后运行 `make -C k8s/operator/localnews-operator-helm install run`。然后通过运行 `kubectl apply -f snippets/chapter6/news-sample4.yaml` 创建一个新的 Custom Resource，这次不包含 Feed-Scraper，如代码清单 6-16 所示，我们在其中关闭了它的部署。

```
apiVersion: kubdev.apress.com/v1alpha1
kind: LocalNewsApp
metadata:
  name: mynewsapp
spec:
  feedscraper:
    deployment: "off"
```
代码清单 6-16: 创建没有 Feed-Scraper 的 LocalNewsApp

很快，本地新闻应用应该会再次启动并运行，但这次没有 Feed-Scraper 组件。该组件的 Deployment 将通过应用诸如代码清单 6-17 中的 Custom Resource 来触发。

```
apiVersion: kubdev.apress.com/v1alpha1
kind: FeedAnalysis
metadata:
  name: cnn-feed
spec:
  feedscraper:
    envVars:
      feeds:
        value: http://rss.cnn.com/rss/edition_world.rss
```
代码清单 6-17: 创建两个 FeedAnalysis 资源（此处仅展示其中一个）

通过运行 `kubectl apply -f snippets/chapter6/feeds-sample1.yaml` 和 `kubectl apply -f snippets/chapter6/feeds-sample2.yaml` 部署其中两个。一个用于 CNN，另一个用于 BBC。你可以查找其他 RSS Feed URL 并创建更多 Custom Resource。但是请注意，某些 RSS Feed 可能具有专有格式，因此无法生效。

如果你使用 `kubectl get pods` 列出正在运行的 Pod，应该会看到代码清单 6-18 中的内容。两个 Feed-Scraper 正在运行，每个都使用各自的 feed URL。

```
NAME                                     READY   STATUS
bbc-feed-feedanalysis-5c9486bc6c-526nz   1/1     Running
cnn-feed-feedanalysis-76bd8c6556-tbn6g   1/1     Running
location-extractor-654664f599-mrt5j      1/1     Running
news-backend-648ccd5bff-8rdjs            1/1     Running
news-frontend-6558bd8d67-qwtc2           1/1     Running
postgis-8cdc94675-lxbhv                  1/1     Running
```
代码清单 6-18: 部署应用和两个 Feed-Scraper 后运行的 Pod

### 清理工作

在我们继续实际部署 Operator 到 Kubernetes 之前，请使用代码清单 6-19 中的命令从集群中删除这三个 Custom Resource 来进行清理。

```
kubectl delete -f snippets/chapter6/feeds-sample1.yaml
kubectl delete -f snippets/chapter6/feeds-sample2.yaml
kubectl delete -f snippets/chapter6/news-sample4.yaml
```
代码清单 6-19: 清理工作

之后，使用 `Ctrl+C` 停止机器上的 Operator 进程。

### 将 Operator 部署到 Kubernetes

到目前为止，我们都是直接从项目文件夹中将 Operator 作为本地进程运行，并通过 Kubernetes API 与集群通信。但正如我们在第 3 章和第 5 章所学到的，越接近目标环境，测试才越有意义。因此，让我们将 Operator 部署到 Kubernetes 集群中，并重复之前所执行的操作。

首先，我们需要构建并推送 Operator 的容器镜像，使其能在 Kubernetes 内部访问。通过运行 `make -C k8s/operator/localnews-operator-helm docker-build docker-push IMG=<registry>/<repo>/news-operator:0.0.1` 即可完成。此命令会触发容器镜像的构建并将其推送到你的容器仓库。默认情况下，这两步操作都使用 Docker。如果你尚未安装 Docker，请参考官方指南。^((103)) 在后续步骤中，我们将使用 `quay.io/k8snativedev/news-operator:0.0.1` 作为 `IMG` 变量。如果你想构建自己的 Operator 镜像，请将其替换为你自己的目标容器仓库，你可能已经在第 5 章中按要求设置好该仓库以运行流水线。

推送镜像后，我们就可以部署 Operator 了。运行部署脚本：`make -C k8s/operator/localnews-operator-helm deploy IMG=quay.io/k8snativedev/news-operator:0.0.1`。这将创建一个新的命名空间 `localnews-operator-helm-system`，并将所有必要的资源（例如 CRD 以及 Operator 所需的其他资源）部署到该命名空间中。

我们现在可以发现，之前直接在机器上作为进程运行的 Operator 控制器管理器，现在已作为 Pod 运行在集群中，如代码清单 6-20 所示。你可以通过运行 `kubectl -n localnews-operator-helm-system get pods` 自行验证。

```
NAME
localnews-operator-helm-controller-manager-768496b95f-pqfdw
```
代码清单 6-20: 控制器管理器作为 Pod 在 Kubernetes 中运行

```
如果你再次创建自定义资源，例如通过运行`kubectl apply -f snippets/chapter6/news-sample1.yaml`，你将看到 Operator Pod 执行其工作。你可以通过`kubectl -n localnews-operator-helm-system logs deployments/localnews-operator-helm-controller-manager manager -f`查看日志，或者观察 Local News 应用的 Pod 被重新创建的过程。

至此，我们完成了基于 Helm 的 Operator 开发介绍。我们展示了如何基于现有的 Helm Chart 快速构建 Operator，演示了如何使用 CRD 来控制基于 Helm 的发布，以及如何将不同的 CRD 与不同的资源关联起来，从而使 Local News 应用的管理更加便捷和富有表现力。此外，我们还拥有了一个能持续同步期望状态与实际状态的控制器管理器。因此，即使我们使用了 Helm，我们也能够在 CRD 发生变化或被管理的资源发生变化时，持续地调谐已部署的被管理资源。

然而，正如我们在讨论 Operator SDK 支持的不同语言时已经提到的，基于 Helm 的 Operator 最多只能达到第 2 级能力（基本安装 + 无缝升级）。它很难实现第 3 级能力，因为这需要编写自定义逻辑，而纯 Helm 无法实现。Helm 是一个带有模板引擎的包管理器，与通用编程语言相比，其灵活性较差。通用语言更适合实现复杂且个性化的控制器逻辑。因此，接下来让我们看看基于 Go 的 Operator。

### 清理

要清理环境，你可以通过`kubectl delete -f snippets/chapter6/news-sample1.yaml`删除自定义资源，然后运行`make -C k8s/operator/localnews-operator-helm undeploy`，这会移除包含所有资源的`localnews-operator-helm-system`命名空间。

## 进阶：基于 Go 语言和 Operator SDK 的 Operator

首先，请注意，本节内容需要具备 Go 语言的基础技能。如果你不熟悉 Go，可以跳过本节，直接跳转到“选择合适的 Operator 类型”一节。或者，你也可以绕道前往[`developers.redhat.com/topics/go`](https://developers.redhat.com/topics/go)了解更多关于 Go 的知识。

在开始之前，让我们先简要总结一下本节的内容。我们将：

1.  将`LocalNewsApp` CRD 的 YAML/JSON 映射到 Go 数据结构，以便控制器可以读取和写入其状态。
2.  编写控制器调谐逻辑，根据 CRD 创建资源，并在被管理资源偏离期望状态时更新它们。我们以一个被管理资源为例进行说明：News-Backend 的 Kubernetes Service。
3.  通过使用所有者引用，确保在删除自定义资源时清理被管理资源。
4.  通过`LocalNewsApp` CRD 报告 CR 的部署状态。同样，我们仅针对 News-Backend 的 Kubernetes Service 执行此操作。
5.  初步探讨如何提升 Operator 的能力级别。

要开始 Go 开发，你需要确保机器上已正确安装 Go。如果你想跟着操作但尚未安装，请访问官方安装指南。^((104)) 然后，为基于 Go 的 Operator 创建一个新的空文件夹，例如`k8s/operator/localnews-operator-go`，并按照代码清单 6-21 所示创建一个新的 go 模块。

```bash
export GO111MODULE=on

go mod init apress.com/m/v2
```

代码清单 6-21 创建 Go 模块

与 Helm Operator 类似，我们需要初始化项目，这将生成如代码清单 6-22 所示的项目结构。运行`operator-sdk init --domain apress.com`来初始化项目。

```
Writing kustomize manifests for you to edit...

Writing scaffold for you to edit...

...
```

代码清单 6-22 使用 Operator SDK 初始化 Go Operator

图 6-8 概述了生成的项目结构。

![图 6-8 Go Operator 项目结构](img/514847_1_En_6_Fig8_HTML.png)

让我们仔细看看生成的文件和文件夹。其中有：

1.  `config`文件夹，其子文件夹与使用 Helm Operator 生成的项目结构相同。
2.  `Dockerfile`，用于构建 Operator 镜像。
3.  `Makefile`，定义了各种有用的`build`、`run`和`push`命令，我们将在后续使用。
4.  `PROJECT`文件，包含为 Operator SDK 生成的项目结构的元数据。
5.  `main.go`文件，包含初始化控制器管理器及其组件（如指标、健康检查和就绪检查）的主函数。
6.  `hack`文件夹，包含一个`boilerplate.go.txt`文件，用于向生成的源文件添加文件头。

接下来，我们将利用生成的这个项目结构，构建一个基础的 Operator，使其能够基于 CRD 创建、更新和删除资源，并报告部署状态。为简洁起见，我们仅针对一种资源进行操作：News-Backend 的 Kubernetes Service。在我们的 Git 仓库^((105))的`k8s/operator/news-operator-go`文件夹中，你可以找到该 Operator 的完整版本以供参考。

### Go-Based Operator 目标设计

图 6-9 展示了我们将在后续代码片段中引用的结构概览。`LocalNewsAppSpec`和`LocalNewsAppStatus`结构体将被扩展以包含更多元素，我们将创建一个额外的文件`model/backend_service.go`来覆盖创建和协调新闻后端服务（News-Backend Service）的逻辑。顶部的元素来自外部包中的嵌入类型，例如 Kubernetes Apimachinery^(106)（导入为`metav1`，是一个用于处理 Kubernetes API 对象的 Go 库）和 Kubernetes Controller Runtime^(107)（导入为`client`，是用于访问 Kubernetes API 的客户端代码，属于 Kubernetes Controller Runtime 库的一部分）。

![图 6-9 Go 操作器的目标设计](img/514847_1_En_6_Fig9_HTML.png)

> **注意**
> 项目结构和资源生成是使用 Kubebuilder^(108) 框架实现的，该框架旨在降低在 Go 中构建和发布 Kubernetes API 的复杂性。这就是为什么你会看到多个以`//+kubebuilder`开头的所谓标记注释（marker comments），它们用于为 Kubebuilder 的代码和 YAML 生成器提供元数据或配置。

### 使用 Go 结构体实现 CRD

对于每个 CRD，操作器 SDK（Operator SDK）会生成一个表示 CRD 的 Go 结构体类型，以及一个封装控制器逻辑的结构体类型。这是通过指示操作器 SDK 创建一个 API 来实现的，如清单 6-23 所示。运行这个你应该已经从基于 Helm 的操作器中熟悉的命令。

```bash
operator-sdk create api --group kubdev --version v1alpha1 --kind LocalNewsApp --resource --controller
```

清单 6-23 使用操作器 SDK 生成基于 Go 的控制器和 CRD

生成的 CRD 类型可以在子文件夹`api/<version>/<crd_name>_types.go`中找到。对于清单 6-23 中的命令，我们会在`api/v1alpha1/localnewsapp_types.go`找到新文件。该文件只生成一次，因此可以被编辑。生成的代码仅包含 CRD 的骨架，必须由我们所需的数据结构进行扩展。例如，如果我们希望能够配置本地新闻应用的各个组件，我们必须为每个组件添加一个数据结构，并将其添加到 CRD 的`spec`部分。清单 6-24 展示了我们如何将生成的`Foo`属性替换为代表本地新闻应用组件的属性，例如`FeedScraper`。对于每个属性，我们使用单独的结构体类型来捕获其配置的数据结构。为简洁起见，我们只展示了包含一个类型为`int32`的`ServicePort`属性的`NewsBackend`结构体。

```go
```

package v1alpha1

import (
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

type LocalNewsApp struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec   LocalNewsAppSpec   `json:"spec,omitempty"`
    Status LocalNewsAppStatus `json:"status,omitempty"`
}

type LocalNewsAppSpec struct {
    NewsBackend  NewsBackend  `json:"newsbackend,omitempty"`
    FeedScraper  FeedScraper  `json:"feedscraper,omitempty"`
    NewsFrontend NewsFrontend `json:"newsfrontend,omitempty"`
    Postgis      Postgis      `json:"postgis,omitempty"`
    Extractor    LocationExtractor `json:"locationextractor,omitempty"`
}

type NewsBackend struct {
    // +kubebuilder:default:=8080
    ServicePort int32 `json:"servicePort,omitempty"`
    ...
}

...

```

**清单 6-24** `LocalNewsApp` 结构体类型

由嵌套类型结构体定义的数据结构可以映射为 JSON 结构，该 JSON 结构也可以表示为 YAML。这就是为什么我们在不同属性的右侧看到字符串字面量，例如 `json:"feedsUrl,omitempty"`，它定义了一个标签，指定该属性映射到 JSON 中的键 `feedsUrl`。`omitempty` 定义空值应从 JSON 中省略。

每当你更改这个 Go 文件时，都应运行的命令 `make manifests` 会将 CRD 的 YAML 表示生成到 `config/crd/bases` 中。在我们的示例中，文件名为 `kubdev.apress.com_localnewsapps.yaml`。该文件的摘录显示在清单 6-25 中。你可以看到 Go 数据结构已被映射到 `LocalNewsApp` CRD 的 schema 部分。

```yaml
...
spec:
  description: LocalNewsAppSpec defines the desired state of LocalNewsApp
  properties:
    newsbackend:
      properties:
        servicePort:
          default: 8080
          format: int32
          type: integer
      type: object
    feedscraper:
      ...
```

**清单 6-25** 生成的 `LocalNewsApp` CRD YAML 摘录

在与 `localnewsapp_types.go` 相同的文件夹中，有一个名为 `zz_generated.deepcopy.go` 的对应文件，其中包含创建类型深拷贝的逻辑（复制所有属性，如果属性是复杂类型，则也复制其属性，以此类推）。我们将在实现的下一部分中使用它。这个深拷贝逻辑可以通过运行命令 `make generate` 重新生成，因为我们更改了 `localnewsapp_types.go` 文件，所以应该执行此操作。

### 编写控制器协调逻辑

接下来，我们将实现控制器的协调逻辑，这与我们之前为基于 Helm 的运算符讨论的逻辑类似。在 `controllers` 文件夹中，我们会找到一个名为 `localnewsapp_controller.go` 的文件，该文件由我们之前在 6-23 清单 中执行的 `create api` 命令生成。因此，最终每个 CRD 都会对应一个控制器。该文件同样只生成一次，因此我们可以通过自定义逻辑对其进行扩展。但在开始之前，让我们先简要看一下已经生成并展示在 6-26 清单 中的代码骨架。

```go
type LocalNewsAppReconciler struct {
	client.Client
	Scheme *runtime.Scheme
}

func (r *LocalNewsAppReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	_ = log.FromContext(ctx)
	// 在此处写入你的逻辑
	return ctrl.Result{}, nil
}

func (r *LocalNewsAppReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&kubdevv1alpha1.LocalNewsApp{}).
		Complete(r)
}
```

**清单 6-26** 生成的 `LocalNewsApp` 控制器

首先，我们有一个 `LocalNewsAppReconciler` 结构体，它嵌入了来自 Controller-Runtime 项目 Go 库的 Kubernetes 客户端。这允许我们与 Kubernetes API 进行交互。`Reconcile` 方法包含一个占位符，我们可以在其中放置自定义的协调逻辑。这个函数是 Kube-Controller-Manager 中主 Kubernetes 协调循环的一部分，如图 6-10 所示。`SetupWithManager` 方法使用一个控制器构建器，通过其 `For` 函数来定义哪些 CRD 需要被协调。在我们的例子中，这是代表我们 CRD 的 Go 结构体类型（来自 6-23 清单）。每当其状态发生变化时，Kube-Controller-Manager 都会调用我们的 `Reconcile` 函数。

![图 6-10](img/514847_1_En_6_Fig10_HTML.png)

**图 6-10** 调用控制器协调函数的协调循环

以此作为起点，我们将管理 News-Backend 的 Kubernetes Service 资源，以此作为创建、更新和删除资源的典型示例。代码如 6-27 清单 所示，并插入到 6-26 清单 中 `// 在此处写入你的逻辑` 的注释部分。

```go
log := ctrllog.FromContext(ctx)
localnewsapp := &kubdevv1alpha1.LocalNewsApp{}
err := r.Get(ctx, req.NamespacedName, localnewsapp)
if err != nil {
	if errors.IsNotFound(err) {
		log.Info("未找到 LocalNewsApp 资源")
		return ctrl.Result{}, nil
	}
	log.Error(err, "获取 LocalNewsApp 失败")
	return ctrl.Result{}, err
}
err = r.reconcileBackendService(ctx, localnewsapp)
if err != nil {
	log.Error(err, "协调后端服务失败")
	return ctrl.Result{}, err
}
```

**清单 6-27** 将我们自己的逻辑插入到清单 6-26 的 `Reconcile` 方法中

在这段代码片段中，我们使用 Kubernetes 客户端来获取一个类型为 `LocalNewsApp` 且与请求的 `NamespacedName`（命名空间+名称）匹配的资源。如果找不到该资源，我们直接返回结果，不执行任何操作。如果出现其他类型的错误，我们则返回该错误。最后，如果我们找到了请求的资源，我们就调用协调逻辑，例如，用于管理 News-Backend 的 Service 资源。至于其他资源，请查看该书的 Git 仓库中 `k8s/operator/news-operator-go` 目录下的完整运算符代码。6-28 清单 展示了 `reconcileBackendService` 函数的内容。

```go
import (
	...
	model "apress.com/m/v2/model"
	...
)
```

func (r *LocalNewsAppReconciler) reconcileBackendService(ctx context.Context, app *kubdevv1alpha1.LocalNewsApp) error {
    found := &v1.Service{}
    backendService := model.BackendService(app)
    err := r.Get(ctx, types.NamespacedName{Name: backendService.Name, Namespace: app.Namespace}, found)
    if err != nil && errors.IsNotFound(err) {
        ctrl.SetControllerReference(app, backendService, r.Scheme)
        return r.Create(ctx, backendService)
    } else {
        reconciled := model.ReconcileBackendService(app, found)
        return r.Update(ctx, reconciled)
    }
}

**清单 6-28** 协调 News-Backend 服务

第一步，我们创建一个新的 Kubernetes Service 实例，其中包含所有期望的属性，例如名称、命名空间、标签和端口。我们将其存储在本地变量 `backendService` 中。清单 6-29 展示了 `BackendService` 函数。在我们的示例中，它已被移入一个新文件 `model/backend_service.go`。它仅仅填充了 Kubernetes Service 资源的期望属性。我们本可以从作为参数 `cr` 传入的 CR 中读取属性，但我们尚未实现这一点。

```go
import (
    kubdevv1alpha1 "apress.com/m/v2/api/v1alpha1"
    v1 "k8s.io/api/core/v1"
    v12 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/apimachinery/pkg/util/intstr"
)

func BackendService(cr *kubdevv1alpha1.LocalNewsApp) *v1.Service {
    return &v1.Service{
        ObjectMeta: v12.ObjectMeta{
            Name:      "news-backend",
            Namespace: cr.Namespace,
            Labels: map[string]string{
                "app": "news-backend",
            },
        },
        Spec: getBackendSpec(cr),
    }
}

func getBackendSpec(cr *kubdevv1alpha1.LocalNewsApp) v1.ServiceSpec {
    spec := v1.ServiceSpec{}
    spec.Type = v1.ServiceTypeNodePort
    spec.Selector = map[string]string{
        "app": "news-backend",
    }
    if cr.Spec.NewsBackend.ServicePort < 1 {
        cr.Spec.NewsBackend.ServicePort = 8080
    }
    spec.Ports = []v1.ServicePort{
        {
            Port:       cr.Spec.NewsBackend.ServicePort,
            TargetPort: intstr.FromInt(8080),
            NodePort:   30000,
        },
    }
    return spec
}

func ReconcileBackendService(cr *kubdevv1alpha1.LocalNewsApp, currentState *v1.Service) *v1.Service {
    reconciled := currentState.DeepCopy()
    reconciled.Spec = getBackendSpec(cr)
    return reconciled
}
```

**清单 6-29** `model/backend_service.go` 提供用于 News-Backend 服务的函数

然后，让我们回到清单 6-28 中 `reconcileBackendService` 函数的主体部分。我们尝试通过 Kubernetes 客户端按名称 `news-backend` 获取 Service 资源。如果找不到它，我们会设置一个控制器引用，即新创建的 Service 资源将由我们的 CRD 所拥有。我们稍后会讨论这意味着什么。最后，我们指示 Kubernetes 客户端创建新的 Service 资源。

另一方面，如果资源已存在，我们会确保设置期望的状态，例如，如果有人更改了 Service 端口，我们将确保它会被期望的端口覆盖。这是在清单 6-29 中展示的 `ReconcileBackendService` 函数中实现的。它只是对已找到的当前 Service 进行深拷贝，并用期望的 spec 部分替换原有的 spec。

最后，我们指示 Kubernetes 客户端更新 Service 资源。要使此功能正常工作，一个前提条件是确保控制器不仅要协调 CRD，还要协调其所拥有的资源类型，在我们的示例中是 Kubernetes Service（以及当我们讨论运算符完整版本时的 Deployment、Ingress 等）。清单 6-30 展示了我们如何通过在清单 6-26 的 `SetupWithManager` 函数中使用控制器构建器来表达这一点。

```go
return ctrl.NewControllerManagedBy(mgr).
    For(&kubdevv1alpha1.LocalNewsApp{}).
    Owns(&v1.Service{}).
    Complete(r)
```

**清单 6-30** 扩展控制器中 `SetupWithManager` 函数的主体

让我们现在通过在我们的 Kubernetes 集群上运行它（像使用 Helm Operator 一样从集群外本地运行）来实际操作新的 Operator，命令为：`make install run`。如果 Go 抱怨缺少依赖项，例如 Kubernetes API 包，你可以通过 `go get -d k8s.io/api@v0.22.1` 安装它们。当 Operator 运行时，你可以在另一个终端中使用 `kubectl apply -f snippets/chapter6/news-sample1.yaml` 创建一个新的 `LocalNewsApp`，从而轻松测试 Operator 的行为。

我们将看到 Operator 使用命令 `kubectl get svc news-backend -o yaml` 创建了一个新的 Service 资源。我们可以运行与 Helm Operator 相同的配置漂移测试：删除 Service 或更改 `NodePort`，你将看到我们的 Operator 会立即重新创建或更新它。

### 设置 Status 字段

当我们回顾图 6-2 中展示的 Operator 模式时，我们可以看到，我们基于 Go 的 Operator 已经解决了两个方面的问题：通过 CRD 声明式地定义期望状态，以及管理部署和运行应用程序所需的资源（更具体地说，是 News-Backend 的 Service 资源）。该模式的第三个方面是报告当前状态。因此，让我们用一个简单的例子来演示。我们在资源被协调时报告其类型和名称。

为了报告托管资源，我们需要扩展 `LocalNewsApp` 结构体，更具体地说是 `localnewsapp_types.go` 中的 `LocalNewsAppStatus` 结构体。我们添加一个名为 `ManagedResources` 的新属性，其类型为字符串数组，如清单 6-32 所示。添加此属性后，我们需要运行 `make generate manifests` 来重新生成深拷贝函数和 YAML 文件。

```go
type LocalNewsAppStatus struct {
    ManagedResources []string `json:"managedResources,omitempty"`
}
```

**清单 6-32** `LocalNewsApp` 结构体类型（续）

至此，我们已经定义了用于保存报告信息的数据结构。下一步是用相应信息填充此数据。因此，我们将以下语句添加到 `LocalNewsAppReconciler` 结构体的 `reconcileBackendService` 函数中，如清单 6-33 所示。

```go
...
```


err := r.Get(ctx, types.NamespacedName{Name: backendService.Name, Namespace: app.Namespace}, found)

app.Status.ManagedResources[0] = "svc/" + backendService.Name

if err != nil && errors.IsNotFound(err) {

...

```

清单 6-33 在 `LocalNewsAppReconciler` 中设置 Status

我们需要在调用 `ReconcileBackendService` 函数之前初始化 `ManagedResources` 属性，最后必须更新状态。这两步操作都可以在清单 6-34 中看到。

```go
if app.Status.ManagedResources == nil {
    app.Status.ManagedResources = []string{""}
}

err := r.reconcileBackendService(ctx, localnewsapp)

...

err = r.Status().Update(ctx, localnewsapp)
```

清单 6-34 在 `Reconcile` 函数中初始化和更新 Status

为了测试我们的新功能，让我们再次构建并运行 Operator，使用命令 `make install run`，并像清单 6-35 所述显示 `LocalNewsApp` 的状态。运行 `kubectl describe LocalNewsApp` 来获取状态。

```
...

Status:
  Managed Resources:
    svc/news-backend
```


清单 6-35 打印 `LocalNewsApp` 资源的状态

通过管理资源、使用 CRD 作为定义期望状态的来源以及设置状态字段，我们演示了基于 Go 实现 Operator 模式的基础。我们还有很多工作要做，因为所有为 `News-Backend` Service 所做的工作都需要为其他资源重复进行。然而，这属于常规工作。让我们讨论一下如何扩展此代码框架以提升 Operator 的能力级别。

### 提升能力级别

让我们回顾一下"什么是能力级别？"一节中的能力级别，并讨论基于前面描述的 Go 代码，需要做什么才能达到相应的级别：

-   **Level 1，基础安装** – 要达到 Level 1，我们需要为所有资源类型创建协调逻辑，例如，Operator 应拥有的 Local News 应用程序包括数据库在内的各组件的 `Deployment`、`Service` 和 `Ingress`。为了与基于 Helm 的 Operator 功能对等，我们还应为 `FeedAnalysis` 资源生成 API，并编写一个带有相应协调逻辑的额外控制器来管理 `Feed-Scraper` 组件。我们还应该使用 `FeedAnalysis` 的状态字段来报告 Feed 抓取过程的进度。

-   **Level 2，无缝升级** – 为了简化更新过程，我们可以将被管理应用程序的版本与 Operator 的版本绑定。其优点是我们的 Operator 随后只需管理其资源的一个版本。为了处理升级过程中的特殊情况，我们可以添加额外的逻辑，例如，如果我们切换到另一个版本的 PostgreSQL 并需要迁移数据。

-   **Level 3，完整生命周期** – 此级别需要备份、恢复和故障转移能力。我们可以添加额外的 CRD 来控制期望的行为，例如，备份过程的运行频率。为了实现实际任务，我们可以生成新的 Pod、Job 或 CronJob，例如，一个执行 PostgreSQL 转储并将其存储到卷或对象存储中的 Job。

-   **Level 4，深度洞察，以及 Level 5，自动驾驶** – 这也可以通过结合新的 CRD、新的托管资源（例如，仪表盘）以及实现指标收集或其他更高级运维任务的新 Go 代码来实现。由于我们使用 Go 作为一种通用语言，原则上没有限制。

## 选择合适的操作器类型

到目前为止，我们已经对 Helm 操作器和 Go 操作器有了很多了解。对于这两种操作器，我们都可以通过 Operator SDK 生成类似的项目结构，并附带配置文件、代码等各种构建产物。这些构建产物是我们进行自定义开发的起点。然而，它们在生成物方面仍然存在巨大差异。

一方面，基于 Helm 的操作器会生成一个可直接使用的二级操作器。只要你有一个成熟的 Helm Chart，就只需要进行少量额外的自定义，例如扩展 CRD 的模式。另一方面，你必须依赖 Helm 来定义操作器的逻辑：因此它的灵活性较低，并且很难编写功能等级高于二级的操作器。

而基于 Go 的操作器则处于另一个极端。它只生成一个基本的代码骨架，因此你几乎需要从零开始：你只有一个代表 CRD 的 Go 数据结构，以及一个用于添加代码的控制器骨架。然而，这段代码可以实现各种运维任务，从而有可能让我们编写出最终能够以自动驾驶模式运行（五级）的操作器。

现在你可能会说，我喜欢用通用编程语言来编写操作器逻辑的想法，但我对 Go 语言的了解较少，难道不能使用 Java 或 Python 吗？——或者任何其他偏好的语言？当然可以。例如，如果你更喜欢 Java，你可以使用 Java Operator SDK^(¹⁰⁹)，这是另一个受 Operator SDK 启发的开源项目。它允许你生成不同风格的 Java 代码，例如纯 Java、Quarkus 或 Spring Boot。

另一种方法是在没有任何 SDK 的情况下从头编写操作器。这通常被称为裸语言操作器。在第 4 章中，我们开始使用 Fabric8 Kubernetes 客户端编写控制器。我们可以将其用作操作器的基础。

最后，值得一提的是，诸如 Ansible 之类的自动化工具也非常适合用于实现操作器逻辑。Ansible 允许你以声明式的方式编写自动化代码，并且有各种针对 Kubernetes 的 Ansible 集合，可以帮助你快速提高生产力。

### 进阶：操作器生命周期管理器——谁来管理操作器？

到目前为止，我们了解到操作器可以自动化安装和升级等运维任务。此外，我们还实现了一个简单的基于 Helm 的操作器和一个基于 Go 的操作器。但是，操作器本身由谁来安装、管理和升级呢？

这正是操作器生命周期管理器（OLM）发挥作用的地方。OLM 负责以下任务：

*   通过目录使操作器在你的 Kubernetes 集群中可用
*   通过自动更新保持你的操作器为最新版本
*   检查操作器与其环境的兼容性以及与其他操作器的依赖关系
*   防止拥有相同 CRD 的操作器之间发生冲突
*   提供用户界面来控制操作器

#### OLM 打包格式

要通过 OLM 管理操作器，我们需要提供一个包含元数据的包来描述我们的操作器。文件夹结构如图 6-11 所示。该图显示了操作器项目上下文中的包文件夹。它有两个子文件夹 `manifests` 和 `metadata`。`metadata` 文件夹包含一个用于注释元数据的配置，我们将稍后解释。`manifests` 文件夹可能包含各种文件，如下所述。请注意，名称可能会有所不同。我们选择了一些名称来表达清单的资源类型。

![](img/514847_1_En_6_Fig11_HTML.png)

图 6-11

OLM 包结构和内容

描述应由 OLM 管理的操作器的主要入口点是一个名为 `ClusterServiceVersion` 的 CRD。在此文件中，我们可以定义以下元数据：

*   **描述性元数据** – 包含名称、描述、关键词、维护者、提供者、成熟度、版本和 `minKubeVersion` 等信息。
*   **安装元数据** – 描述操作器的运行时组件及其需求。例如，你定义了操作器 Pod 的部署以及所需的（集群）权限。另一个关键属性是支持的安装模式：`OwnNamespace`、`SingleNamespace`、`MultiNamespace` 和 `AllNamespaces`（详情请参见以下信息框）。
*   **拥有的 API** – 列出操作器拥有的所有 CRD。例如，这对于防止与管理相同 CRD 的其他操作器发生冲突很重要。
*   **必需的 API** – 列出操作器所需的所有 CRD。这允许 OLM 解析对其他操作器的依赖关系，然后可以自动安装这些操作器。
*   **原生 API** – 列出我们的操作器在 OLM 范围之外所需的所有（自定义）资源定义。例如，这可能是原生的平台资源定义，如 `Deployment` 或 `Pod`。

除了此文件之外，你还可以在操作器包中打包其他清单，例如 `ConfigMap`、`Secret`、`Service`、（Cluster）`Role`、（Cluster）`RoleBinding`、`ServiceAccount`、`PrometheusRule`、`ServiceMonitor`、`PodDisruptionBudget`、`PriorityClass` 和 `VerticalPodAutoscaler`。请注意，我们在本书中没有讨论所有这些资源类型，因为它们超出了范围。大多数是 Kubernetes 核心资源，但 `PrometheusRules` 和 `ServiceMonitors` 是 Prometheus 特有的资源。此处列出它们只是为了完整性。

除了前面描述的清单之外，还有一个 `metadata` 文件夹。在该文件夹中，有另一个名为 `annotations.yaml` 的 YAML 文件。此文件中列出的注释帮助 OLM 确定如何将你的包添加到包目录中，该目录是操作器的不同包版本的集合。我们稍后会了解更多相关信息。一个例子是名为 `operators.operatorframework.io.bundle.channels.v1` 的注释，它定义了包应该出现在哪个目录通道中。

注意

通道允许为不同用户定义不同的升级路径。每个通道可能包含操作器的不同版本。例如，你可以提供 alpha、beta 和 stable 通道。

最后，所有内容都必须打包成一个容器镜像，其中包含清单、元数据和一个可选的 `test` 文件夹。该容器镜像将使用 `annotations.yaml` 中的注释进行标记，并推送到你选择的容器仓库中。发布和分享操作器的另一种方式是所谓的 OperatorHub。它托管了一个可搜索的操作器集合。Kubernetes OperatorHub 是发布你自己的操作器以供他人使用的绝佳场所。^(¹¹⁰)

注意

操作器有四种可能的安装模式：

*   `OwnNamespace` – 操作器可以管理与其安装所在命名空间相同的资源。
*   `SingleNamespace` – 操作器可以管理与其安装所在命名空间不同的单个命名空间中的资源。
*   `MultiNamespace` – 操作器可以管理集群中多个命名空间中的资源。
*   `AllNamespaces` – 操作器可以管理集群中所有命名空间中的资源。这是我们的基于 Helm 的操作器所支持的模式。

### 通过 OLM 部署我们的 Operator

通过 `make install run` 运行 Operator 是开发和测试 Operator 的好方法。使用 `make deploy`，我们可以轻松地将 Operator 部署到 Kubernetes 集群。然而，在生产环境中，我们更希望依赖 OLM 来安装和管理我们的 Operator，因为它简化了 Operator 的安装、更新和管理流程。因此，以 OLM 可处理的格式发布我们的 Operator 至关重要。接下来，我们将针对基于 Helm 的 Operator 执行此操作。同样的方法也适用于基于 Go 的 Operator。

首先，为了确保您从一个干净的状态开始，请依次运行 `minikube delete` 和 `minikube start --addons=ingress --vm=true --kubernetes-version='v1.22.3' --memory='8g' --cpus='4' --disk-size='25000mb'`。

然后，我们可以将 OLM 本身安装到集群中。这并非我们的 Operator，而仅是我们用来管理 Operator 的 OLM 工具。通过运行命令 `operator-sdk olm install --version v0.19.1` 即可完成安装。该命令会生成几个 `CustomResourceDefinitions`，例如 `ClusterServiceVersion`，以及几个 Pod：`olm-operator`、`catalog-operator`、一个用于 OperatorHub 的 Catalog 和 `packageservers`，所有这些都部署在 `olm` 命名空间中。

#### 为我们的 Operator 生成 OLM Bundle

下一步，我们需要按照"OLM 打包格式"一节中的定义，为我们的 Operator 生成一个 OLM bundle。请注意将 registry URL 更改为您的目标 registry。命令 `make -C k8s/operator/localnews-operator-helm bundle IMG=quay.io/k8snativedev/news-operator:0.0.1` 会提示输入多项信息，如清单 6-36 所示。

```
```

操作的显示名称 (必填): > Local News Operator

操作的描述 (必填):> 这是一个用于管理 Local News 应用的 Operator

操作提供者名称 (必填): apress.com

提供者名称的相关 URL (可选): apress.com

操作的逗号分隔关键字列表 (必填): news, nlp, rss

逗号分隔的维护者列表及其邮箱: benandmax@k8snativedev.com

INFO[0001] 正在创建 bundle.Dockerfile

INFO[0001] 正在创建 bundle/metadata/annotations.yaml

INFO[0001] Bundle 元数据生成成功 operator-sdk bundle validate ./bundle

INFO[0000] 所有验证测试均已成功完成

清单 6-36

创建一个 OLM Bundle

此命令会在项目文件夹 `k8s/operator/localnews-operator-helm` 中生成几个额外的文件。让我们查看一下生成的内容，并将其与 OLM 打包部分所述内容进行比较：

- `config/manifest/bases/news-operator-helm.clusterserviceversion.yaml` – 生成的 ClusterServiceVersion 清单
- `bundle/manifests` – 一个文件夹，包含我们的 CRD、生成的 ClusterServiceVersion 资源的扩展版本、用于暴露指标的 Service、用于配置控制器管理器的 ConfigMap，以及用于获取读取指标权限的 ClusterRole
- `bundle/metadata` – 一个生成的注释 YAML 文件，包含核心 bundle 注释以及用于测试的注释
- `tests/scorecard` – 一个 scorecard 测试配置 YAML 文件
- `config/manifests` – 将 ClusterServiceVersion 添加到此文件夹中
- `bundle.Dockerfile` – 用于构建包含元数据、清单和测试文件夹的 bundle 容器镜像的 Dockerfile

#### 构建并推送 OLM Bundle 镜像

接下来，我们使用命令 `make -C k8s/operator/localnews-operator-helm bundle-build BUNDLE_IMG=quay.io/k8snativedev/news-operator-bundle:v0.0.1`，基于新的 Dockerfile 构建我们的 bundle 容器镜像。同样，请将 URL 相应替换为您的容器镜像仓库。为了能够从 Kubernetes 拉取镜像，我们还必须将其推送到集群可以访问的容器镜像仓库。请确保它是一个公共的容器镜像仓库。运行 `make -C k8s/operator/localnews-operator-helm bundle-push BUNDLE_IMG=quay.io/k8snativedev/news-operator-bundle:v0.0.1` 即可将容器镜像推送到您的容器镜像仓库中。

**注意**：变量 `IMG` 和 `BUNDLE_IMG` 也可以在 Makefile 中定义或导出为环境变量。这样，您就不需要在每个命令中指定它们。`IMG` 指向您的 Operator 控制器管理器镜像。这是必需的，因为 ClusterServiceVersion 包含 Operator 控制器管理器的 Deployment。`BUNDLE_IMAGE` 指向 bundle 镜像。

#### 安装 OLM Bundle

现在我们准备好在 Kubernetes 集群上运行 OLM bundle。运行命令 `operator-sdk run bundle quay.io/k8snativedev/news-operator-bundle:v0.0.1` 即可。同样，请将容器镜像仓库 URL 替换为您自己的。否则，如果之前出现问题，或者您不想自己构建镜像，可以保持原样，使用本书准备好的 bundle 镜像。

这会指示 OLM 创建所有必要的资源来安装和推出我们的 Operator。图 6-12 概述了它们之间的关系。让我们简单了解一下它们的职责。

![](img/514847_1_En_6_Fig12_HTML.png)

图 6-12 参与 OLM 管理 Operator 的资源

当我们使用命令 `kubectl get pods`（如清单 6-37 所示）检查时，会发现有两个新的 Pod 正在运行。

```
NAME

localnews-operator-helm-controller-manager-b956666d4-hp65r          quay-io-k8snativedev-news-operator-bundle-v0-0-1
```

清单 6-37

在 Kubernetes 中运行的 Local News Operator Pod

第一个是我们的 Operator 控制器管理器。它是由 OLM 部署的。我们可以通过运行 `kubectl logs deployments/localnews-operator-helm-controller-manager manager -f` 来跟踪其日志。结果与我们运行 `make deploy` 时类似，但 Pod 的部署方式完全不同，我们将在后续内容中看到。在深入探讨细节之前，让我们先创建一个新的 LocalNewsApp 资源，以验证一切按预期工作。运行命令 `kubectl apply -f snippets/chapter6/news-sample2.yaml` 来创建它。您应该会看到 Local News 应用启动运行。

##### 我们的 Bundle 发生了什么？

现在让我们检查第二个 Pod。Bundle Pod 是一个注册表，提供指向 Operator 清单内容的数据库指针。但这是怎么可能的呢？我们之前构建并推送的 bundle 镜像只是一组清单文件。当我们查看 Pod 使用的容器镜像时，会发现它**不是**我们的 `BUNDLE_IMG`，而是 `quay.io/operator-framework/opm:latest`。我们将在“不使用 Operator SDK 通过 OLM 部署 Operator”一节中更深入地讨论 OPM。目前，只需知道容器是通过一个命令启动的，该命令将我们的 `BUNDLE_IMG` 添加到了该注册表中。

如果我们使用支持 gRPC 协议的客户端（例如 `grpcurl`），就可以看到注册表的实际运行情况。^(¹¹¹) 首先，通过运行 `kubectl port-forward quay-io-k8snativedev-news-operator-bundle-v0-0-1 50051:50051` 进行端口转发，然后按照清单 6-38 中的定义进行访问。请注意，你的 bundle 名称包含注册表 URL；因此，除非你使用了本书预定义的 bundle 镜像，否则你会看到一个略有不同的名称。我们可以看到 Pod 提供了一份 ClusterServiceVersion 条目列表（目前只有一个，因为只有一个版本的 Operator 存在）。

```
grpcurl -plaintext localhost:50051 api.Registry/ListPackages

{ "name": "localnews-operator-helm" }

grpcurl -plaintext -d '{"name":"localnews-operator-helm"}' localhost:50051   api.Registry/GetPackage

{

"name": "localnews-operator-helm",

"channels": [

{

"name": "alpha",

"csvName": "localnews-operator-helm.v0.0.1"

}

],

"defaultChannelName": "alpha"

}

grpcurl -plaintext -d '{"pkgName":"localnews-operator-helm","channelName":"alpha"}' localhost:50051 api.Registry/GetBundleForChannel

// 返回 ClusterServiceVersion 对象
```

清单 6-38

通过 CRD Spec 配置 Operator 管理的资源

##### OLM 如何安装我们的 Operator？

除了这两个 Pod 之外，还创建了几个自定义资源，用于指示 OLM 执行相应操作。我们将在下面探讨它们。

首先，生成了一个 `CatalogSource`，它是 OLM 的元数据索引。这是发现和安装我们的 Operator 所必需的。在我们的案例中，它指向 bundle Pod 提供的内部 gRPC API 地址。这是因为我们使用了 Operator SDK 通过 OLM 安装 Operator。当不使用 Operator SDK 安装时，索引通常存储在可由 `CatalogSource` 引用的容器镜像中。我们可以通过运行 `kubectl get catalogsources` 来查看生成的 `CatalogSource`。结果如清单 6-39 所示。

```
NAME                             显示                类型   发布者        存活时间
localnews-operator-helm-catalog  localnews-operator-helm  grpc operator-sdk  3 分钟
```

清单 6-39 `CatalogSource`

其次，创建了一个 `Subscription`，它表达了安装 Operator 的意图。`Subscription` 引用了频道（例如 `alpha`、`beta`、`stable`）、`CatalogSource`、安装计划批准方式（`manual` 或 `automatic`）以及起始 `ClusterServiceVersion`。可以通过运行 `kubectl get subscription` 来查看 `Subscription`。如清单 6-40 所示。

```
NAME                                来源                               频道
localnews-operator-helm-v0-0-1-sub  localnews-operator-helm-catalog   alpha
```

清单 6-40 `Subscription`

第三，`Subscription` 会触发创建一个 `InstallPlan`，它定义批准的类型和状态（`approved`，因为我们是通 Operator SDK 部署的）以及可用的 `ClusterServiceVersion` 名称。可以使用命令 `kubectl get installplans` 检查 `InstallPlan`，如清单 6-41 所示。

```
NAME           CSV                             批准方式  已批准
install-v2tlp  localnews-operator-helm.v0.0.1  Manual    true
```

清单 6-41 `InstallPlan`

最后，创建了一个我们的 `ClusterServiceVersion` (CSV) 实例。这就是由 `make bundle` 命令生成的 `bundle/manifests` 文件夹中的 CSV 清单所描述的资源。通过运行 `kubectl get clusterserviceversion` 进行检查。清单 6-42 提供了该命令的输出。

```
NAME                             显示                 版本      替代者   阶段
localnews-operator-helm.v0.0.1  本地新闻运营商  0.0.1              Succeeded
```

清单 6-42 `ClusterServiceVersion`

请注意，为了完整性起见，我们在此提及了另外两个 CRD。`OperatorCondition` 是一个由 CSV 拥有的资源，我们的 Operator 可以使用它向 OLM 传达诸如可以 `upgradeable` 之类的条件。`OperatorGroup` 可用于通过为 Operator 部署选择特定命名空间来提供多租户配置。如果 CSV 与 `OperatorGroup` 位于同一命名空间，并且 CSV 的安装模式支持该组的目标命名空间，那么该 CSV 就是 `OperatorGroup` 的成员。在我们的示例中，`OperatorCondition` 和 `OperatorGroup` 这两个资源都已被创建，并且可以通过相应的 `kubectl get …` 命令发现。

##### 清理

要清理通过 OLM 进行的 Operator 安装，我们需要执行以下步骤：

1. 删除我们的自定义资源以卸载应用程序：`kubectl delete LocalNewsApp mynewsapp`。
2. 取消订阅 Operator，以避免 OLM 重新安装它：`kubectl delete subscription localnews-operator-helm-v0-0-1-sub`。
3. `ClusterServiceVersion` 资源表示 Operator 当前已安装。通过删除它，我们可以卸载 operator：`kubectl delete clusterserviceversion localnews-operator-helm.v0.0.1`。
4. 删除你的 Operator 拥有的 CRD。在我们的案例中，需要删除一个 CRD：`kubectl delete customresourcedefinition localnewsapps.kubdev.apress.com`。

### 无需 Operator SDK，通过 OLM 部署 Operator

我们描述了如何使用 Operator SDK 通过 OLM 部署 Operator。在开发 Operator 时，这是一种很好的方法。然而，我们的用户（他们通常不使用 Operator SDK）将如何将我们的 Operator 部署到他们的 Kubernetes 环境中呢？最简单的方法是使用 **Operator Hub**。^(¹¹²)

如果我们已将 Operator 发布到 OperatorHub，那么安装将非常简单。用户只需将 OLM 安装到他们的集群中即可，我们之前（使用 Operator SDK）已经做过，通过运行 `operator-sdk olm install --version v0.19.1`。这将创建一个指向 OperatorHub 的 `CatalogSource`。由于我们已经在集群中安装了 OLM，我们可以像清单 6-43 所示，通过运行 `kubectl -n olm get catalogsources` 来检查这一点。

```
NAME                   DISPLAY              TYPE  PUBLISHER
operatorhubio-catalog  Community Operators  grpc  OperatorHub.io
```

清单 6-43 OLM 如何连接到 OperatorHub

如果您不将 Operator 发布到 OperatorHub，您的用户必须首先为您的 Operator 创建相应的 `CatalogSource`。为了让我们自己的 Operator 能够实现这一点，我们必须首先使用以下命令构建并推送目录镜像：`make -C k8s/operator/localnews-operator-helm catalog-build catalog-push CATALOG_IMG=quay.io/k8snativedev/news-operator-catalog:0.0.1 BUNDLE_IMGS=quay.io/k8snativedev/news-operator-bundle:0.0.1`。然后，我们可以使用通过 `operator-sdk run` 运行 bundle 时创建的 `CatalogSource` 资源的副本，并将 `spec.address` 属性替换为指向新目录容器镜像的 `spec.image` 属性。或者，您可以使用 `snippets/chapter6/olm/localnews-catalogsource.yaml` 中的资源，如清单 6-44 所示。如果您想使用之前构建的目录容器镜像，请将 `spec.image` 替换为您的仓库 URL，然后使用 `kubectl apply -f snippets/chapter6/olm/localnews-catalogsource.yaml` 创建 CatalogSource。

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: localnews-catalog
  namespace: operators
spec:
  sourceType: grpc
```

image: `quay.io/k8snativedev/news-operator-catalog:0.0.1`

displayName: Localnews Operator Catalog

publisher: apress.com

updateStrategy:

registryPoll:

interval: 30m

清单 6-44

指向您目录镜像的 `CatalogSource` 资源

```
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: localnews-catalog
  namespace: operators
spec:
  sourceType: grpc
  image: quay.io/k8snativedev/news-operator-catalog:0.0.1
  displayName: Localnews Operator Catalog
  publisher: apress.com
  updateStrategy:
    registryPoll:
      interval: 30m
```

然后，可以通过创建指向目录源的相应 `Subscription` 资源（使用 `spec.source` 属性）来安装 Operator。这如清单 6-45 所示。您可以再次使用代码片段并运行 `kubectl apply -f snippets/chapter6/olm/localnews-subscription.yaml`。

```
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: localnews-operator-sub
  namespace: operators
spec:
  channel: alpha
  name: news-operator-helm
  source: localnews-catalog
  sourceNamespace: operators
```

清单 6-45

`Subscription` 资源

**注意**

目录镜像构建（我们通过 `make catalog-build catalog-push` 完成）依赖于 `opm`^(¹¹³)，它用于生成注册表数据库。在 Operator 项目的 `Makefile` 中，您将找到它如何安装在您的 `bin` 文件夹中。我们使用的 Operator SDK 版本 v1.15.0 依赖于 `opm` 的 v1.15.1 版本。macOS 用户应将他们的 `opm` 二进制文件替换为 v1.15.4 或更高版本，因为存在一个阻止其执行的错误。

现在，Operator 再次安装完毕，其所有 CRD 都可用，我们可以通过创建一个 `kind LocalNewsApp` 的 CR 来轻松部署我们的应用程序。但请稍等，我们实际上在这里做什么？在第 5 章的 **GitOps** 部分中，我们了解到有一种更好的方式来部署资源，因为通过 GitOps 我们可以使它们可重现。这引出了另一个有趣的问题：我们如何将 GitOps 方法与 Operator 结合起来？

### Operator 与 GitOps 的完美结合

好消息是 Operator 和 GitOps 是完美的搭配。为什么？因为 Operator 允许我们通过 YAML 清单描述所需状态，以声明式的方式管理我们的软件，包括操作任务。这是 GitOps 方法的理想输入，该方法会获取这些 YAML 文件并将其部署到我们的 Kubernetes 集群，同时使它们的状态与 Git 仓库中定义的状态保持同步。

换句话说，GitOps 中的所需状态位于 Git 仓库中，由 YAML 清单/Helm Chart 定义。GitOps 确保清单与集群中的资源保持同步。每当我们更改 Git 仓库中的清单时，更改将应用于 Kubernetes 中的资源。然而，像 ArgoCD 这样的 GitOps 工具无法做到的是理解 YAML 文件内部的语义。这正是 Kubernetes 和 Operator 控制器发挥作用的地方。对于它们来说，YAML 的内容定义了所需状态，并且这些控制器中的逻辑试图通过编排和运行某些操作以及五个 Operator 能力级别来达到此状态。至此，我们声明式地定义了所需状态应该是什么，控制器解释这一点，将其与集群中的实际状态进行比较，最后调用必要的操作来将状态更改为所需状态。

让我们重新审视自动补货冰箱这个比喻示例。GitOps 确保我们的冰箱始终装满购物清单上的物品。然而，GitOps 不知道如何处理冰箱里的物品。Operator，或者更一般地说是控制器（无论是内置的 Kubernetes 控制器还是与 Operator 一起部署的自定义控制器），在我们的场景中扮演了厨师的角色。它们将物品解释为食材，并从中准备一顿美味的饭菜，如图 6-13 所示。虽然厨师太多反而坏事，但我们确实需要许多厨师来代表众多的不同控制器。每个厨师专门负责某些类型的菜肴，因此只对冰箱中的部分食材感兴趣。这类似于我们的控制器所监视的不同资源类型或 CRD。结果是为我们的客人——开发人员和运维人员——端上一道美味的菜肴：他们都可以用声明式的方式使用 Kubernetes 工作。大部分复杂性已转移到专门的控制器中；剩下的就是描述所需状态。

![Figure 6-13](img/514847_1_En_6_Fig13_HTML.png)

厨师从自动补货冰箱中取出食材来准备饭菜

如果您现在没有感到饥饿，让我们回到我们的 **Local News** 应用程序。GitOps 将我们的 CRD 清单 `FeedAnalysis` 和 `LocalNewsApp` 部署到我们的集群；嵌入在 Operator 中的控制器将开始工作，以达到这些 CRD 所描述的所需状态。这可能涉及诸如监视集群中的其他资源、创建或修改资源以及报告状态等操作。该过程如图 6-14 所示。

![Figure 6-14](img/514847_1_En_6_Fig14_HTML.png)

GitOps 和 Operator 的协同工作

同样的原则也适用于 Operator 本身的部署，而不仅仅是 CR，即使它由 OLM 管理。如图 6-15 所示。Operator 的 `Subscription` 以及相应的 `CatalogSource` 通过 GitOps 控制器部署到集群。OLM 利用这些资源来创建控制器、bundle Pod 以及管理 Operator 状态所需的其他 CRD。

![Figure 6-15](img/514847_1_En_6_Fig15_HTML.png)

通过 GitOps 部署由 OLM 管理的 Operator

### Local News 青睐 GitOps 与 Operator

让我们来执行图 6-14 和图 6-15 中描述的操作。这是本书的最后一个例子，但也是一个精彩的例子。它表明我们在本章（以及整本书）中付出的所有努力和应对的复杂性最终都会得到丰厚的回报。因此，让我们从一个运维团队的角度来看待问题，这个团队想要部署和管理 Local News 应用。该团队希望遵循我们“Operator 青睐 GitOps”的方法。那么，还有哪些任务需要完成？首先，是一些准备工作：

1.  确保清理环境，特别是如果你已经按照 OLM 章节中的示例操作过。你可以再次运行 `minikube delete` 和 `minikube start --addons=ingress --vm=true --kubernetes-version='v1.22.3' --memory='8g' --cpus='4' --disk-size='25000mb'`。

2.  使用 `operator-sdk olm install --version v0.19.1` 安装 OLM，或者使用清单 6-46 中描述的步骤（不使用 `operator-sdk`）进行安装。

3.  按照第 5 章清单 5-26 中的描述，使用 `kubectl create namespace argocd` 和 `kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.1.7/manifests/install.yaml` 安装 ArgoCD。

```
curl -L https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.19.1/install.sh -o install.sh
chmod +x install.sh
./install.sh v0.19.1
```

清单 6-46

安装 OLM（不使用 Operator SDK）

既然 ArgoCD 和 Operator OLM 已安装完毕，我们就可以部署并运行我们的应用了。剩下要做的只有两件事：安装 Operator，并通过 CR 触发它来部署 Local News 应用。首先，创建 `CatalogSource`，它包含了我们的 Operator 资源所在位置的信息；以及 `Subscription`，它订阅了我们 `localnews` Operator 的特定版本和频道。但这一次，我们不会直接创建它们，而是告诉 ArgoCD 在哪里可以找到 Git 仓库中的这两个清单，并让 ArgoCD 执行部署。运行 `kubectl -n argocd apply -f snippets/chapter6/gitops/olm-application.yaml`，这将创建一个 ArgoCD `application`，它会监视该 Git 仓库，并部署文件夹 `k8s/operator/gitops/olm` 中的内容。不出所料，这个文件夹里只有两个资源：`Subscription` 和 `CatalogSource`。它们都将被安装到 `operators` 命名空间中。这将指示 OLM 将相关的元数据资源以及控制器管理器 Pod 和目录 Pod 安装到同一个命名空间中（参见图 6-13）。

最后一部分是通过 ArgoCD 部署 CRD。使用 `kubectl -n argocd apply -f snippets/chapter6/gitops/crd-application.yaml` 创建另一个 ArgoCD `application`。这个 ArgoCD 应用引用了 `k8s/operator/gitops/crd`，并部署了 `kind` 为 `LocalNewsApp` 的自定义资源，这将触发整个 Local News 应用的部署。命名空间将是 `localnews-gitops-operators`，ArgoCD 会自动创建它。此后，对自定义资源的任何更改都必须通过 `git push` 提交到 Git 仓库。ArgoCD 仪表盘提供了已部署内容的出色概览。图 6-16 展示了 Local News 应用的 Kubernetes 资源层级，从触发了 `CustomResource` 部署的 ArgoCD 应用开始，该资源又依次部署了应用组件。

![](img/514847_1_En_6_Fig16_HTML.png)

图 6-16

显示 Local News 应用的 ArgoCD 仪表盘

上一章的清单 5-27 展示了如何访问它。一旦这两个 ArgoCD `application` 完成同步，Local News 应用也应该启动并运行，可以通过 `minikube -n localnews-gitops-operators service news-frontend` 访问。

## 总结

在本章的最后，我们仅用几个简单的 YAML 文件就将应用的配置完全置于 Git 的控制之下，让 ArgoCD 处理它们的部署，并将运维任务转移到 Operator 中，该 Operator 通过一个专用的自定义 Kubernetes 控制器来管理 Local News 应用。然而，这并非没有代价，代价是需要做大量的准备工作，甚至需要进行软件开发，而 Local News 应用本身则保持不变。但将运维知识编码化的好处，远不止我们讨论过的五个 Operator 能力等级相关的内容，还在于它是有文档记录的、可大规模复制的。一个编写良好的 Operator 可以交给任何人，让他们能够在云端或私有数据中心快速上手并运行你的软件。

我们不想让本书前五章的内容变得完美混乱，但刚才所说的正是 ArgoCD、Tekton 或 Eclipse Che 不仅通过 Kubernetes 清单或 Helm Chart 提供软件安装，而且还以 Kubernetes Operator 的形式提供安装的原因。你可以在 OperatorHub^(¹¹⁴) 上找到所有这些。

# 结语与展望

至此，我们即将结束 Kubernetes 原生开发世界的旅程。这段旅程引导我们经历了典型开发生命周期的各个阶段。

在规划与设计阶段，我们必须对应用的架构和技术做出根本性的决策。在定义源代码结构的软件架构层面，我们发现六边形架构是绝佳选择。它定义了一种灵活的结构，在实现领域逻辑的核心与其周边的技术细节之间划清了清晰的界限。在系统架构层面，领域驱动设计方法帮助我们识别出限界上下文和聚合，这些是很好地将应用拆分为可独立部署组件的候选单元。这些组件可能有不同的大小，这也引出了我们对微服务的讨论。

除了架构，应用所基于的技术也扮演着重要角色。因此，我们讨论了不同语言、运行时和框架对运行在 Kubernetes 上的应用的影响。此外，我们还探讨了各种打包方法。

在开发阶段，开发人员根据先前选择的架构和技术编写应用代码。在此过程中，他们可以在不同层面采用 Kubernetes。他们可以选择忽略它，像预容器时代一样开发；可以将容器集成到开发中；或者全面采用 Kubernetes 进行开发。现代开发中最大的挑战之一是弥合开发与生产环境之间的差距；因此，前两种方法最有可能导致问题在部署到生产环境时才首次出现。然而，采用 Kubernetes 开发并不一定意味着我们必须在 Kubernetes 上开发——虽然这也是可行的——但至少要能在 Kubernetes 环境中部署和测试。我们可以在本地编码，也可以使用诸如 Eclipse Che 之类的容器化 IDE 在 Kubernetes 中编码。

关于开发方式的决策同样适用于需要开发的内容。我们是应该开发与 Kubernetes 无关的应用，还是应该利用我们的应用将在 Kubernetes 上运行这一事实？正如我们讨论过的，与 Kubernetes 的集成有不同层级。如果全面集成，我们可以访问 Kubernetes API 来检查和管理应用运行的环境。这有助于我们自动化某些任务，并提高与 Kubernetes 交互的抽象层级。通过自定义资源定义，我们可以使用 Kubernetes 预定义的扩展机制来编写自己的资源类型。

代码已经编写、构建、验证，并最终推送至代码仓库。我们如何以持续的方式将这段代码交付到生产环境？我们可以创建持续集成流水线，在独立且集成的环境中构建、测试和部署代码。这可以通过使用像 Tekton 这样的 Kubernetes 原生工具来实现。Tekton 允许我们在由 Kubernetes 编排的独立容器中运行流水线的各个步骤。对于部署环节，Helm 是将应用打包和部署到 Kubernetes 的事实标准。这使得我们可以将应用部署到测试环境以运行集成测试。

然而，Helm 并非终点。部署本身仍然是指令式的且不可重复，因为它由 CLI 命令触发。因此，我们引入了 GitOps 方法，它使我们能够将 Git 仓库作为单一事实源，并将 Kubernetes 资源与 Git 仓库中的清单文件同步。部署完成后，我们的应用最终在 Kubernetes 上运行。第一天结束，第二天开始。通过 Operator，我们描述了一种将运维的第二天经验转化为代码的方法。Operator 在流水线和包管理器完成工作后开始行动。根据其能力级别，Operator 甚至可以让您的应用以自动驾驶模式运行。运维代码与其所管理的应用共存，因此可以捆绑在一起。优秀的 Operator 可以为提供类似软件的竞争对手带来差异化优势。

因此，在读完本书后，您应当已有充分的准备来编写出色的 Kubernetes 原生应用，充分利用 Kubernetes 的优势和能力。这极有可能提升您软件的整体质量，并在编写新的容器化应用时提高您的生产力。然而，特别是最后一章表明，Kubernetes 及其上层的工具集虽然能带来巨大价值，但也不乏复杂性。因此，本书应为您提供很好的判断力，让您了解在 Kubernetes 原生开发之旅中可以走多快、走多远。

然而，本书的旅程远未结束。还有许多东西有待发现，而且这个生态系统正在快速发展。只需看看云原生计算基金会（CNCF）的全景图，就能感受到其发展速度之快。^(¹¹⁵) 进一步探索的良好起点包括：用于更好管理分布式应用的服务网格，以及用于实现灵活扩展和进一步从平台抽象化的无服务器计算——这两者都有助于让您的应用更专注于业务逻辑。这两个主题在其他书籍中都有所涉及。^(¹¹⁶) 虽然本书侧重于编写新的 Kubernetes 原生应用，但市面上仍有许多现有的应用需要现代化改造，并且它们是迁移到 Kubernetes 的绝佳候选对象，而且也有大量优秀的资源可供入门。^(¹¹⁷)

脚注 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28

### A

- 提前编译（AOT）
- 应用程序编程接口（API）访问，信息开发模式，环境变量/卷文件，News-Backend 组件，News-Frontend 组件，应用程序问题
- 能力，客户端库，认证/授权，清理，前端调用，语言和平台，News-Backend 组件，POST 请求，`ScraperController` 类，服务账号，用户界面
- CRD，参见自定义资源定义（CRD）
- 开发生命周期交互，自动化更新，客户端库，基础设施资源，RESTful 资源，检索/修改资源，应用程序

### 架构决策

- DDD，参见领域驱动设计（DDD）
- 分布式系统
- 六边形架构，参见六边形架构
- 微服务子组件，访问模块，方法，前端、后端和数据库，水平和垂直分布，模块和层，表示层，垂直/水平可扩展性

### ArgoCD

- 应用程序，Helm Chart 安装，本地新闻
- 应用程序检索，密码和访问设置，命令，更新过程

### C

- 云原生计算基金会（CNCF）
- 集群方法
- 集群服务版本（CSV）
- 命令行界面（CLI）
- 公共漏洞披露（CVE）
- 持续集成/持续部署（CI/CD）
- 自定义资源定义（CRD）分析，控制器监听，后端监听，清理过程，`CrdRoute` 文件，自定义控制器，定义，删除选项，`FeedAnalysis` 类，`Feed-Scraper` Go 结构体类型，作业创建，`kubectl` vs. 用户界面，修改，News-Backend 逻辑，模型，流水线，资源类型，`apiVersion`，关键优势，部署配置，`FeedAnalysis`，Feed 抓取功能，提升表达力和简洁性，模式属性，`watchOnCrd` 方法，YAML 文件

### D, E

- 依赖倒置原则（DIP）
- 开发阶段
- 开发过程，敏捷/DevOps 团队，DevOps 和运维角色
- Dev-to-Docker
- Dev-to-K8s，参见 Dev-to-K8s
- 不同方法
- Docker-Less 内部开发循环，本地新闻应用，动机，技术栈
- Dev-to-Docker 优势，优点，方法，挑战，编码过程，`compose` 文件，容器镜像，`Dockerfile`，内部循环，News-Frontend，生产环境，单一组件
- Dev-to-K8s，CI/CD 工具，代码执行，开发优势，基于浏览器的 IDE Che，Devfile 表示，清理，Eclipse Che，本地新闻应用，News-Backend 连接，News-Frontend 优化，工作空间，混合执行，清理，组件，Helm Chart，混合执行方法，拦截器库，spaCy 位置提取组件，内部开发循环，内部循环，本地机器/执行，清理，`devfile.yaml`，暴露应用程序，文件系统，`helm chart`，News-Backend 组件，NodePort，`odo`，开源项目，手动部署，清理环境，声明式部署，演示目的，命令式 vs. 声明式，`kubectl` 工具，手动构建/推送/部署过程，多阶段构建，选项，Minikube 操作，优势步骤
- Docker-Less 优势，编码过程，容器，开发挑战，内部循环，News-Frontend 组件，节点包管理器（npm）
- 领域驱动设计（DDD），聚合形式，限界上下文，类图，上下文映射，设计模式，领域事件，实体，`findById` 方法，本地新闻应用，模块，仓储，服务，软件开发方法，战略建模阶段，子域，战术设计，值对象
- 域名系统（DNS）
- 领域特定语言（DSL）

### F

- 完全限定域名（FQDN）

### G

- GitOps 方法，ArgoCD，清理，部署，端到端工作流，`EventListener`，Flux/ArgoCD，Git 仓库，说明图，News-Backend 组件，运算符，自动补货冰箱仪表盘，声明式，Git 仓库，本地新闻部署，修改资源，准备任务，原则，任务创建，更新后的应用

### H

- 六边形架构，适配器，应用核心，组件，控制流，核心/持久化依赖，依赖倒置和适配器，领域模型/服务类，前端和 Feed 适配器，独立控制流，通过端口互联，`LocationExtractorClient`，新闻后端组件，端口/适配器，仓储方法，RSS Feed 场景

### I

- 集成开发环境（IDE）

### J

- Java 本地接口（JNI）
- Java 虚拟机（JVM）

### K

- Kubernetes 应用生命周期阶段，架构，自动化/扩展功能，概念，`ConfigMap`，容器，隔离进程依赖，命名空间/cgroups，`CronJobs`，`DaemonSet`，`database.url`，定义，部署概念，配置选项，特性，`ReplicaSet`，滚动更新，Web 服务器，WildFly 应用服务器，YAML 文件，设计阶段，HTTP 方法，入口，作业，本地新闻应用，主节点组件，仪表盘，`Etcd`，`Kube-apiserver`，`Kube-Controller-Manager`，`Kube-Scheduler`，Minikube，命名空间，`NetworkPolicies`，NodePort，目标/先决条件，运算符，`PersistentVolume(PV)/PersistentVolumeClaims (PVC)`，动态存储，`hostPath`，`index.html` 文件，需求，资源类型，共享文件系统，卷/卷挂载，Web 服务器部署 YAML 文件，规划/设计阶段，Pod 容器，`localhost` 共享，元数据，Nginx，资源，虚拟机，Web 服务器 YAML 文件，`ReplicaSet`，概念，定义，含义，Nginx 副本，真正创新，资源类型，Web 服务器工作过程，密文，服务资源，`StatefulSets`，时间调度，工作节点组件，容器注册表，`DaemonSet`，`Kubelet`，代理，工作节点

### L

- 本地新闻应用组件，开发过程，GitHub 仓库，Git 仓库，逻辑组件，News-Backend，用户界面，Web 应用

### M

- 微服务，清晰边界，组件，服务独立性，优势，容器，进程间通信，松耦合，软件开发，团队更新，本地新闻应用，远程通信，服务规模

### Minikube

### N

- 自然语言处理（NLP）
- 非功能性需求（NFR）属性，清理，解耦应用，模块化，云原生景观图，契约，横切关注点，接口，OpenTracing，平台服务，需求，职责，调度和编排，独立单元，跟踪请求，透明平台，响应时间/可用性，应用服务器镜像，事件，GraalVM，代码，镜像层和大小，Location-Extractor 组件，News-Backend，优化过程，拉取时间优化，启动时间，可扩展性，云环境，组件，电子商务应用，预留服务器 vs. 所需服务器，资源，规则，安全性，容器镜像，不同影响，Sidecar 容器，紧密集成平台

### O

- 开放容器倡议（OCI）
- 运维备份过程，能力，自动飞行，备份/恢复，深度洞察，安装过程，级别，生命周期，指标，重新配置和修复，扩展资源，无缝升级级别，升级设计模式开发过程，Ansible 角色，Go 代码骨架，Helm Charts，初始设计，语言，`LocalNewsApp`，GitOps，Go 语言，能力级别，配置文件和代码，控制器协调，删除被管理资源，文件和文件夹，初始化，学习过程，`LocalNewsApp` 控制器，`LocalNewsApp` CRD，`LocalNewsAppReconciler`，`LocalNewsApp` 资源，`LocalNewsApp` 结构体，模块，News-Backend 服务，项目结构，代表，状态字段，`SetupWithManager` 函数，结构体类型，目标设计，`helm chart` 方法，清理，CRD，修改，删除部署，`FeedAnalysis` 资源，Feed-Scraper 组件，生成的项目布局，初始化，实例创建，内部结构，学习过程，列出资源，`LocalNewsApp` 创建，项目文件夹，协调资源，状态部分，命令式且非重复，Kubernetes 监控和跟踪，OLM 参见 Operator Lifecycle Manager (OLM)，操作数，运算符，含义，任务，版本
- Operator Lifecycle Manager (OLM)，构建/推送镜像，`bundle` 创建，`bundle` 结构和内容，`CatalogSource`，`CatalogSource` 资源，`ClusterServiceVersion`，部署，描述性元数据，开发，gRPC 协议，安装，安装步骤，`InstallPlan`，本地新闻运算符，管理运算符，清单，运算符 `bundle`，OperatorHub，`OwnNamespace/SingleNamespace/MultiNamespace`，打包格式，打包选项，订阅，订阅资源，任务

### P, Q

- 流水线，ArgoCD，组装过程，访问控制和认证，`buildah` 和 `helm` 任务，构建和推送镜像，克隆源代码，`Task`，凭证，Git 仓库，Git 仓库/配置，Helm Chart，News-Backend 任务，开源工具，参数，运行过程，安全方法，服务账号，源包，规格，Tekton 仪表盘，自动补货冰箱容器，构建，定义，部署环境，每个环境一个集群，集群/命名空间，开发，集成环境，命名空间，预发布，生产，渐进式组织阶段，测试，独立环境，泛型，GitOps 参见 GitOps，Helm Chart，内部循环，Jenkins，News-Backend 组件，Tekton，触发选项元素，`EventListener`，HMAC 签名，News-Backend 部署，POST 请求，Tekton 安装，Webhook，庞大生态系统

### 规划与设计阶段

### R

- RESTful
- 基于角色的访问控制（RBAC）

### S

- 软件架构 vs. 系统架构

### T

- 技术决策，框架，应用指标，容器部署，事实标准，健康检查，微服务，远程开发模式，软件开发，启动时间，打包方法，应用依赖，精简镜像，`Dockerfile`，镜像层级，问题，多层应用镜像，资源职责，场景，自包含可执行文件，传统应用，传统 Web 归档，编程语言，领域特定语言，通用语言，命令式和声明式编程，关键技术决策，混合不同层级，原生开发，多语言编程，技术领域，TIOBE 指数，运行时环境，提前编译，应用服务器，比较，不同选项，不同类型，企业 Java Bean，解释型语言，即时编译，机器码优化，运行时环境
- Tekton CI/CD 流水线，仪表盘，安装，流水线，安装，服务，任务调度，定义，Git 克隆任务，Maven 创建，参数化，持久卷声明，Pod，编码，`repo` 参数，表示，`TaskRun`，工作空间，触发器，YAML 文件

### U

- 通用基础镜像（UBI）

### V, W, X, Y, Z

- 虚拟化服务器 vs. 非虚拟化服务器
- 虚拟机（VM）