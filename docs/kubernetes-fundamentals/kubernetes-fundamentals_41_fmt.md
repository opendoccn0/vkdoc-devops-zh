# 每次创建部署时是否都会创建一个新的 ReplicaSet？

是的，每次创建 `Deployment` 时，都会创建一个新的 `ReplicaSet` 来启动 Pod。一旦新 `ReplicaSet` 中的所有 Pod 都启动并运行，旧 `ReplicaSet` 就会被删除。

## 什么是部署推出和修订？

一个 `Deployment` 对象的 `Rollout` 指的是，要么你正在创建一个新的 `Deployment`，要么正在更新一个已有的 `Deployment`。每当触发一次 `Deployment Rollout`，就会创建一个 `Deployment Revision`。这里需要注意的重要一点是，即使你创建一个新的 `Deployment`，也会触发一次 `Rollout`。

### 如何更新一个部署？

你可以通过更改 `Deployment` 模板中的 Pod 模板来更新一个 `Deployment`。

### 什么会触发部署推出？

对部署的更新会触发一次部署推出。如果你对 `Deployment` 的 Pod 模板，即 `.spec.template` 元素进行了更改，那么就认为是对部署进行了更新。更准确地说，如果你更改了 `.spec.template.metadata.labels` 元素或 `.spec.template.spec.containers` 元素，则会触发一次 `Deployment Rollout`。

任何其他更新，例如对部署进行扩缩容，都不会触发 `Deployment Rollout`。

### 如何检查推出状态？

你可以使用 `kubectl rollout status deployments <<<<<DEPLOYMENT_NAME>>>>>` 命令来检查推出状态（见图 4-12）。

![](img/606829_1_En_4_Fig12_HTML.jpg)

执行日志显示了部署的名称、就绪数、最新数、可用数和已存在时间。六行高亮文字读作波浪线、斜杠、第 4 章。

图 4-12 展示成功推出的执行日志

图 4-12 演示了以下内容：

1.  使用 `kubectl get deployments` 命令，我们检查了部署中的 Pod 数量，有 2 个。

2.  使用 `kubectl rollout status deployments ha-nginx-deployment` 命令，我们检查了该部署的推出状态，由于该部署已经推出，状态为“已成功推出”。

3.  使用 `kubectl scale --replicas=4 deployment ha-nginx-deployment` 命令，我们将部署的 Pod 数量从 2 个扩缩到 4 个。

4.  使用 `kubectl rollout status deployments ha-nginx-deployment` 命令，我们再次检查了该部署的推出状态，它正在推出，随后推出成功完成。

5.  使用 `kubectl get deployments` 命令，我们再次检查了部署中的 Pod 数量，现在 Pod 数量增加到了 4 个。

## 部署的生命周期状态有哪些？

一个 `Deployment` 有三个主要的生命周期状态：进行中、完成和失败。

可以使用 `kubectl rollout status` 命令来监控 `Deployment` 的进度。

### 进行中的部署

在以下情况下，`Deployment` 可能处于 `progressing`（进行中）状态：

*   部署创建了一个新的 `ReplicaSet`。

*   最新的 `ReplicaSet` 正在被扩容。

*   之前的某个 `ReplicaSet` 正在被缩容。

*   新的 Pod 变为可用或就绪。

### 完成的部署

在以下情况下，`Deployment` 可以被标记为 `complete`（完成）：

*   `Deployment` 的所有 `ReplicaSet` 都已更新到最新版本，这意味着所有更新都已完成。

*   `Deployment` 的所有 `ReplicaSet` 都可用。

*   没有为 `Deployment` 运行的其他较旧 `ReplicaSet`。

### 失败的部署

在以下情况下，`Deployment` 可以被标记为 `failed`（失败）：

*   配额或权限不足

*   就绪探测期间失败

*   拉取镜像时出错

*   限制范围

*   应用程序运行时配置错误

你可以在部署模板中通过指定进度截止参数（`.spec.progressDeadlineSeconds`）来检测失败状态。

## 如何重启一个部署？

有三种方法可以重启 Kubernetes 部署。

*   使用 `kubectl rollout restart deployment [deployment_name]` 命令。

*   使用以下环境变量：

    ```
    kubectl set env deployment [deployment_name] DEPLOY_DATE="$(date)"
    ```

*   先将副本数缩减到 0，然后再恢复到正常数量。如果我们想完全关闭应用程序然后重启，那么这是一个理想的方法。

### 如何重启一个 Pod？

与重启部署不同，重启 Pod 并非直截了当。重启 Pod 的唯一方法是用新的 Pod 替换旧的 Pod，这可以使用 `kubectl replace --force` 命令来完成，如图 4-13 所示。

![](img/606829_1_En_4_Fig13_HTML.jpg)

执行日志显示了 Pod 名称和警告。四行高亮文字读作波浪线、斜杠、第 3 章。

图 4-13 展示重启 Pod 的执行日志

图 4-13 演示了以下内容：

1.  使用 `kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_UID:.metadata.uid'` 命令，我们捕获了当前的 Pod 名称和 Pod UID。回想一下，UID 是任何 Kubernetes 对象的全局标识符。

2.  使用 `kubectl get pod ha-nginx-pod | kubectl replace --force -f listing31.yaml` 命令，我们用新的 Pod 替换了旧的 Pod。

3.  再次使用 `kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_UID:.metadata.uid'` 命令，我们捕获了新的 Pod 名称和 Pod UID。我们可以看到 Pod UID 已经改变，这表明 Pod 已被替换。

## 什么是滚动更新？

滚动更新是一种 Kubernetes 部署策略，旨在无需停机即可更新 Kubernetes 工作负载资源。滚动更新部署策略会逐步用新 Pod 替换旧 Pod。当部署的 Pod 模板（即 `.spec.template`）发生更改时，会执行滚动更新。并且，当触发滚动更新时，会发生两件事。

*   触发 `Rollout`，这意味着创建了一个新的 `Revision`。

*   创建一个新的 `ReplicaSet` 来启动所需数量的 Pod。

### 哪些 Kubernetes 工作负载资源可以使用滚动更新进行更新？

以下工作负载资源可以使用滚动更新部署策略进行更新：

*   `DaemonSet`

*   `Deployment`

*   `StatefulSet`

### 什么是最大不可用数？

在部署更新期间，当推出正在进行时，不是一次性停止所有 Pod，而是每次只停止一定百分比的 Pod，这样应用在任何时候都不会宕机。最大不可用参数指定了这个不可用 Pod 的百分比。最大不可用参数（`maxUnavailable`）定义了在更新过程中可以停止的最大 Pod 数量。

你可以使用 `.spec.strategy.rollingUpdate.maxUnavailable` 字段来设置最大不可用参数。此字段的值可以指定为绝对数值（例如，10）或百分比（例如，10%）。如果你以百分比指定值，则通过向下取整来计算绝对值。这是一个可选字段，该字段的默认值为 25%。

> **注意**
> 如果 `.spec.strategy.rollingUpdate.maxSurge` 设置为零，则 `.spec.strategy.rollingUpdate.maxUnavailable` 字段的值不能为零。

假设你有一个运行着 10 个 Pod 的部署，并且你触发的滚动更新将 `.spec.strategy.rollingUpdate.maxUnavailable` 设置为 30%。这意味着一旦推出开始，可以立即停止 7 个 Pod，而必须保持 3 个 Pod 运行以满足最大不可用参数。

在清单 4-5 的说明中，这也有体现。

### 什么是最大超出值？

在部署更新过程中，当滚动更新正在进行时，可能会出现旧 Pod 和新 Pod 同时运行的情况（以满足 `maxUnavailable` 字段指定的值）。因此，为了控制 Pod 总数，可以使用最大超出值参数。最大超出值（`maxSurge`）参数定义了在期望 Pod 数量之上可以额外创建的最大 Pod 数量。

你可以使用 `.spec.strategy.rollingUpdate.maxSurge` 字段来设置最大超出值参数。该字段的值可以指定为绝对数值（例如 10）或百分比（例如 10%）。如果你指定了百分比值，则会通过向下取整来计算绝对数值。这是一个可选字段，其默认值为 25%。

**注意**

如果 `.spec.strategy.rollingUpdate.maxUnavailable` 设置为零，则 `.spec.strategy.rollingUpdate.maxSurge` 字段的值不能为零。

假设你有一个运行着 10 个 Pod 的部署，并且你触发了一次滚动更新，其中 `.spec.strategy.rollingUpdate.maxSurge` 设置为 30%。这意味着在任何时间点，此部署在系统中的 Pod 总数不能超过 13 个。

这一点在清单 4-5 的说明中也进行了演示。

#### 如何配置滚动更新部署策略？

你可以通过在部署模板中使用 `.spec.strategy.type==RollingUpdate` 将部署策略设置为滚动更新。清单 4-5 展示了一个使用了滚动更新部署策略的部署模板。

```
apiVersion: apps/v1
kind: Deployment
metadata:
labels:
ktype: deployment
name: ha-nginx-deployment
spec:
replicas: 10
selector:
matchLabels:
ktype: deployment
strategy:
rollingUpdate:
maxSurge: 20%
maxUnavailable: 20%
type: RollingUpdate
template:
metadata:
labels:
ktype: deployment
spec:
containers:
- image: nginx:1.10.1
name: ha-nginx-c-1
ports:
- containerPort: 80
清单 4-5
一个包含滚动更新规范的部署
```

通过清单 4-5，我们创建了一个包含 10 个 Pod 的部署，并指定了 `maxUnavailable` 和 `maxSurge` 的值为 20%。这意味着当触发新的滚动更新时，始终至少有 2 个 Pod 可用，并且一次最多会创建 12 个 Pod。

你可以将清单 4-5 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。一旦对象创建完成，你可以运行以下命令进行验证：

1. 使用 `kubectl get pods | grep ha-nginx-deployment` 命令，你可以检查与该部署关联的可用 Pod 数量，如图 4-14 所示。你可以看到有 8 个 Pod 正在运行，而另外 2 个 Pod 的容器正在创建中。

2. 使用 `kubectl set image deployment/ha-nginx-deployment ha-nginx-c-1=nginx:1.10.2` 命令，你可以更新部署以设置一个新的镜像版本，从而触发一次新的部署滚动更新。

3. 使用 `kubectl get pods | grep ha-nginx-deployment` 命令，你可以检查 Pod 的数量，如图 4-15 所示。你可以看到 8 个 Pod 处于 `Running` 状态，2 个 Pod 处于 `Terminating` 状态，4 个 Pod 处于 `Pending` 状态。现在让我们看看它如何与我们指定的最大不可用值和最大超出值协调一致：

    * 首先回顾一下，我们将 Pod 数量指定为 10。

    * 我们指定 `maxUnavailable` 为 20%（这意味着至少应有 2 个 Pod 始终运行），我们可以看到有 8 个在运行，因此我们的最大不可用条件已满足。

    * 我们指定 `maxSurge` 为 20%（这意味着一次最多可以有 12 个 Pod 运行），我们可以看到只有 12 个 Pod 处于 `Running` 或 `Pending` 状态，因此我们的最大超出条件也已满足。

#### 如何记录对部署的更新？

每当你对正在运行的部署进行更改（例如设置新的镜像）时，最好使用某种方法记录该更改。自 Kubernetes v1.25 起，你可以在命令中使用 `--record` 标志，这会将命令记录为 `kubernetes.io/change-cause` 注解的一部分。图 4-16 显示了 `kubectl set image` 命令的执行被捕获为 `kubernetes.io/change-cause` 注解的一部分，这是因为在命令末尾使用了 `--record` 标志。

请注意，此标志已弃用但尚未移除，不过未来会被移除。因此，一旦被移除，你将需要切换到替代它的标志/方法。

### 如何回滚部署？

假设您正在更新一个部署，但在部署模板中，您将镜像名称拼写错误。此时，当您推出此部署更新时，由于该镜像在镜像仓库中不存在，部署将会卡住。在这种情况下，您可以按照以下步骤来回滚有问题的部署：

![](img/606829_1_En_4_Fig17_HTML.jpg)

**图 4-17** 展示滚动历史的执行日志

1. 使用 `kubectl rollout history deployment/ha-nginx-deployment` 命令，检查部署当前的修订历史，如图 4-17 所示。此时，部署运行正常。

![](img/606829_1_En_4_Fig18_HTML.jpg)

**图 4-18** 展示部署卡住的执行日志

1. 接下来，使用 `kubectl set image deployment/ha-nginx-deployment ha-nginx-c-1=nginx:222.10.1` 命令，更新部署以设置一个错误的镜像名称。现在，由于镜像名称不正确，您会发现创建了一个新的部署修订，但部署回滚被卡住，如图 4-18 所示。

![](img/606829_1_En_4_Fig19_HTML.jpg)

**图 4-19** 展示成功回滚已卡住部署的执行日志

1. 接下来，使用 `kubectl rollout undo deployment/ha-nginx-deployment --to-revision=2` 命令，将部署回滚到修订版本 #2（最后一个稳定的部署）。然后您可以检查部署推出状态，您会发现它成功了，并且为此次部署回滚创建了一个新修订版本 (#4)，如图 4-19 所示。

![](img/606829_1_En_4_Fig20_HTML.jpg)

**图 4-20** 展示部署成功运行的执行日志

1. 最后，一切完成后，您可以确认您的部署已启动并正常运行，如图 4-20 所示。

### 如何扩缩部署？

可以使用 `kubectl scale` 命令来扩缩部署。例如，要将部署的 Pod 副本数量扩展到 10 个，可以使用以下命令：

```
kubectl scale >> --replicas=10
```

您可能需要根据传入的请求流量来扩容或缩容部署。

### 什么是水平自动扩缩？

水平自动扩缩是 Kubernetes 的一项功能，它能够根据传入流量自动扩缩部署。在水平扩缩中，Pod 的数量会根据传入流量增加（或减少）。这与垂直扩缩形成对比，垂直扩缩不会增加 Pod 数量，而是增加现有 Pod 的资源限制。通常，水平扩缩被认为比垂直扩缩更优。

#### 哪些工作负载资源可以被自动扩缩？

水平自动扩缩可以与 `Deployment` 和 `StatefulSet` 工作负载资源一起使用。

#### 如何自动扩缩部署？

在您的 Kubernetes 集群中，如果启用了水平自动扩缩，您可以使用 `kubectl autoscale` 命令配置自动扩缩。

以下命令将设置自动扩缩，以在所有 Pod 之间维持 40% 的平均 CPU 利用率。此自动扩缩器配置将创建最多 15 个 Pod 和最少 10 个 Pod，以维持 40% 的 CPU 利用率。

```
kubectl autoscale >> --min=10 --max=15 --cpu-percent=40
```

如果您在任何时候想检查自动扩缩器的当前状态，则可以使用 `kubectl get hpa` 命令。

### 如何暂停和恢复部署？

您可能想要暂停部署，对部署对象进行一些更改，然后再恢复部署，这种情况并不少见。

您可以使用 `kubectl rollout pause` 命令暂停部署，然后使用 `kubectl rollout resume` 命令恢复部署。一旦您执行了暂停命令，部署将被暂停，此后，对部署的任何更新都不会触发推出（回想一下，在正常情况下，如果您更新部署，它会立即触发推出）。当您完成后，可以执行 `resume` 命令来开始推出部署。

### 可以从正在运行的部署中删除一个 Pod 吗？删除后会发生什么？

从技术上讲，是的，可以从正在运行的部署中删除一个 Pod。但是，一旦您删除了该 Pod，部署控制器将会确保创建一个新的 Pod，以维持部署模板的 `specs.replicas` 字段指定的 Pod 数量。

### 可以在现有部署正在推出时更新部署吗？

是的，可以在现有部署正在进行时更新部署。在这种情况下，根据旧 `ReplicaSet` 进行的 Pod 进一步扩缩将立即停止，并会创建一个新的 `ReplicaSet` 来推出新 `ReplicaSet` 的新 Pod。最终，旧 `ReplicaSet` 中的所有 Pod 将缩至零，而新 `ReplicaSet` 中的所有 Pod 将被启动并运行。

假设您为一个 `nginx:1.10.1` 镜像创建了一个包含五个副本的部署，并且推出正在进行中。现在，虽然已经从该部署创建了三个 Pod，但触发了对 `nginx:1.10.2` 镜像的部署更新。那么，接下来会发生的情况是：不会再为 `nginx:1.10.1` 镜像创建 Pod，并且现有的三个 Pod 也会被停止。与此同时，为 `nginx:1.10.2` 镜像创建的新 Pod 将开始创建。

### 任何对象的模板中的 matchLabels 和 labels 字段有什么区别？

在许多 Kubernetes 工作负载资源的规范中，您会看到多处使用了 `label` 和 `matchLabels` 字段。

每当您需要将标签与任何 Kubernetes 对象关联时，都需要使用 `metadata.labels` 字段，但它们嵌套的位置将决定该标签与哪个对象关联。在图 4-21 中，第 3 行到第 5 行之间的标签（`metadata.labels`）是与主部署对象关联的标签。而第 13 行到第 15 行之间的标签（`metadata.labels`）是与该部署的 Pod 关联的标签。

![](img/606829_1_En_4_Fig21_HTML.jpg)

**图 4-21** 展示 `matchLabels` 和 `labels` 的部署模板

然后，这些标签会通过 `spec.selector.matchLabels` 字段被选择。

### 常见的部署策略有哪些？

Kubernetes 使用部署模板的 `.spec.strategy` 字段提供了两种内置的部署策略。如前所述，两个可能的值为 `RollingUpdate` 和 `Recreate`。除此之外，还有两种业界流行的部署策略：蓝绿部署和金丝雀部署。

### 什么是蓝绿部署策略？

回顾一下，`Recreate` 是一种部署策略类型，它会在创建新 Pod 之前删除所有旧 Pod。这显然会影响应用的可用性，因此，这种部署策略不适用于任何不能承受停机时间的应用。

`蓝绿部署策略`是一种部署策略，首先将应用的新版本完全部署，一旦确认一切正常，所有流量便会从应用的旧版本切换到新版本。蓝绿部署策略允许你快速地从应用的旧版本过渡到新版本，因此不存在停机时间。

图 4-22 展示了两个部署：蓝色部署和绿色部署。蓝色部署是应用的旧版本 (v1)，绿色部署是应用的新版本 (v2)。在某个时间点，蓝色和绿色部署中的所有 Pod 都将在 Kubernetes 集群中启动并运行。虚线箭头表示最初所有流量都指向蓝色部署。实线箭头表示之后，一旦绿色部署中的应用测试成功，所有流量都将指向绿色部署。

![](img/606829_1_En_4_Fig22_HTML.jpg)

*图 4-22：蓝绿部署策略*

从应用的旧版本到新版本的快速过渡是如何实现的？答案是使用 Kubernetes Service。Kubernetes Service 是一种抽象方式，用于将运行在一组 Pod 上的应用暴露为网络服务。图 4-23 展示了最初 Service 被配置为选择带有标签 `app=ha-dep-v1` 和 `version=v1`（蓝色部署）的 Pod，之后，当需要从旧部署切换到新部署时，`Service` 对象被更新（使用 `kubectl patch service` 命令），以选择标签为 `app=ha-dep-v1` 和 `version=v2`（绿色部署）的 Pod。请注意，应用标签保持不变，即 `app=ha-dep-v1`，但版本标签从 `version=v1` 更新为 `version=v2`。

![](img/606829_1_En_4_Fig23_HTML.jpg)

*图 4-23：作为蓝绿部署一部分的 Service 对象切换*

#### 蓝绿部署的优缺点是什么？

蓝绿部署的一个明显优点是应用停机时间可以降至零。另一个优点是在新应用向最终用户开放之前，有时间运行冒烟测试来确保一切按预期运行。

蓝绿部署最大的缺点是部署期间集群的资源利用率会翻倍，因为蓝色部署（旧版本）和绿色部署（新版本）的 Pod 会同时运行。通常，这种资源利用率的峰值是可以接受的，因为生产应用部署在容量较高的服务器上，并且这个峰值只会持续很短的时间，直到蓝色部署缩减至零。

### 什么是金丝雀部署？

`金丝雀部署策略`基于蓝绿部署策略，但不同之处在于流量是逐步迁移到应用的新版本，而不是像蓝绿部署那样快速切换。

在金丝雀部署中，最初并不会创建应用新版本的所有 Pod。相反，只创建一小部分 Pod，并且只有一小部分用户被路由到应用的新版本。通过这种方式，你有机会在向更广泛的用户开放之前测试新版本应用的功能。一旦测试成功，便逐步创建应用新版本的所有 Pod，同时逐步停用旧版本的 Pod。

图 4-24 展示了两个部署：蓝色部署和绿色部署。蓝色部署是应用的旧版本 (v1)，绿色部署是应用的新版本 (v2)。蓝色部署上方的虚线以及绿色部署上方的实线表示，当蓝色部署处理 70% 的流量时，绿色部署处理 30% 的流量。类似地，蓝色部署下方的虚线和绿色部署下方的实线表示，最终，100% 的流量都切换到了绿色部署（应用的新版本）。

同样，问题来了：这种流量路由是如何实现的？答案是使用服务网格，例如 Linkerd、Istio 等。

![](img/606829_1_En_4_Fig24_HTML.jpg)

*图 4-24：金丝雀部署策略*

冷知识

`canary`（金丝雀）这个词源于一种鸟类。金丝雀是一种对气体非常敏感的鸟类。这就是为什么在过去，许多国家会将它们用作一氧化碳 (CO) 和甲烷 (CH4) 等有害气体的早期预警系统。

#### 金丝雀部署的优缺点是什么？

金丝雀部署策略的主要优点是最小化了部署期间的资源利用率峰值。

金丝雀部署的一个缺点是，对于同一个用户，他的第一个请求可能会被发送到应用的新版本，而第二个请求可能会被发送到应用的旧版本（反之亦然）。在使用金丝雀部署时，需要缓解这个问题。一种常用的解决方案是在 Service 的规约中设置会话亲和性。

#### 金丝雀发布和金丝雀部署有什么区别？

金丝雀发布只是应用的早期构建版本，通过拆分应用开发分支和稳定分支来实现。金丝雀发布是开源项目中的常见做法。项目发布其应用或产品的金丝雀版本，让一些懂技术或高级用户使用并提供反馈。

金丝雀部署意味着使用金丝雀部署策略来部署你的应用，即最初只向一小部分用户开放应用的新版本。

### 如何在 Kubernetes 中实现零停机部署功能？

一种方法是使用 Kubernetes 框架内置的 `RollingUpdate` 部署策略，同时指定 `.spec.strategy.rollingUpdate.maxUnavailable` 和 `.spec.strategy.rollingUpdate.maxSurge` 的值，以便在任何时间点都有至少特定数量的 Pod 在运行。

使用专门设计的部署策略（如蓝绿部署和金丝雀部署）是实现此目标的另一种方法。

## 总结

工作负载资源是 Kubernetes 中用于运行应用程序或以某种方式支持应用程序运行的对象。Kubernetes 内置了多种工作负载资源，例如 `Deployment`、`ReplicaSet`、`StatefulSet`、`DaemonSet`、`Job` 和 `CronJob`。

`DaemonSet` 允许我们在 Kubernetes 集群中创建的每个节点上运行特定的 Pod。`StatefulSet` 允许我们运行和管理有状态应用程序。`StatefulSet` 与 `Deployment` 的相似之处在于，它们都负责管理具有相同容器规格的 Pod。但与 Deployment 不同，`StatefulSet` 保证了这些 Pod 的顺序和唯一性。`ReplicaSet` 用于维持稳定数量的运行中 Pod；它保证了指定数量的 Pod 的可用性。当创建 `Deployment` 对象时，会自动创建一个 `ReplicaSet` 对象。

`Deployment` 是用于运行生产应用程序的工作负载资源。通过使用 `Deployment` 对象，你可以描述应用程序的期望状态，然后在运行时，部署控制器将确保实际状态与期望状态匹配。`Deployment` 的 Rollout（发布）无非是创建一个新的 `Deployment` 或更新现有的 `Deployment`。每当触发 `Deployment` Rollout 时，就会创建一个 `Deployment` Revision（修订版本）。

有两种内置的部署策略，可以通过 `Deployment` 模板的 `.spec.strategy.type` 字段来指定：`RollingUpdate` 和 `Recreate`。使用 `RollingUpdate` 部署策略，你可以实现零停机部署。另外还有两种明确设计的部署策略：蓝绿部署和金丝雀部署。

在下一章中，我们将讨论用于创建安全集群的 Kubernetes 对象。在创建安全集群方面，`Namespace` 是一个重要的 Kubernetes 对象。