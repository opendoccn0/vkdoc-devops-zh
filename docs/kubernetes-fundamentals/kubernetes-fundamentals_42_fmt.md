# 5. 对安全 Kubernetes 集群至关重要的对象

在上一章中，我们建立了对 `Deployment`、`ReplicaSet` 等工作负载资源的坚实基础。在本章中，我们将开始讨论对创建安全 Kubernetes 集群至关重要的对象。

首先，我们将学习 `Job` 和 `CronJob` 对象，它们用于在应用程序或集群中运行日终安全检查。我们将回答一系列关于作业的问题，例如如何创建并行和非并行作业、它们有何不同，以及如何控制作业的最大运行时间和最大重启尝试次数。

接下来，你将学习如何通过使用 Namespace 来创建安全集群。同样，我将回答一系列关于命名空间的重要问题，例如如何确保某个特定对象在特定命名空间中创建，以及当命名空间被删除时，该命名空间中的对象会发生什么？我们将列举每个 Kubernetes 集群默认存在的命名空间及其用途。

然后，我们将开始探索 Kubernetes 的过滤、选择和标记功能。我们将明确标签和标签选择器在 Kubernetes 集群中的重要性，以及如何使用它们来选择和过滤对象。你将理解什么是注解，以及它们与标签有何不同。你还将了解如何在 Kubernetes 集群中唯一标识对象。

最后，我将通过讨论 Kubernetes 中的访问控制来结束本章的讨论。你将学习 Kubernetes 中的三种准入控制机制：身份认证、授权和准入控制。我们将详细描述每一种机制。

现在开始吧！

## Job：确保任务完成

在本节中，我们将探讨与 `Job` 和 `CronJob` 相关的概念。

### Kubernetes 中的 Job 是什么？

`Job` 是一个重要的 Kubernetes 工作负载资源，用于执行任务。`Job` 对象的显著特征是作业控制器会确保作业成功完成。因此，作业被广泛用于在应用程序或集群中运行日终安全检查。

当创建一个 `Job` 时，作业控制器会创建一个或多个 Pod，并确保这些 Pod 成功终止。随着 Pod 终止，作业控制器会跟踪有多少 Pod 成功完成了它们的任务。一旦达到所需数量的成功完成次数，作业就会被标记为完成。

作业大致分为两种类型：非并行作业和并行作业。非并行作业是指只创建一个 Pod 来运行作业任务。并行作业是指创建多个 Pod 来运行作业任务。

### Job 与其他工作负载资源有何不同？

`Job` 与其他工作负载资源的不同之处在于，它们用于需要运行到完成的任务。作业的任务是有限的或有界的。

### 可以使用 Job 并行运行多个 Pod 吗？

可以，你可以使用 `Job` 并行运行多个 Pod。这可以通过 `Job` 模板/规约中的 `parallelism` 字段来实现。

### Kubernetes Job 可以用在哪些场景？

配置一个 `Job` 来可靠地运行一个 Pod 直到完成是 `Job` 的一个简单用例。如果第一个 Pod 崩溃或被删除，作业控制器会启动一个新的 Pod。如果 Pod 所在的节点被删除，作业控制器会知道作业尚未完成，因此会在另一个正常工作的节点上调度一个新 Pod（属于该 `Job`）。

`Job` 有很多实时用例，例如在一天结束后进行磁盘文件清理，或者在运行某个进程后进行数据库表清理。最常见的是，Kubernetes `Job` 被用于批量处理。

### Kubernetes Job 有哪些替代方案？

唯一与 `Job` 功能非常相似的 Kubernetes 对象是 `ReplicaSet`。

`ReplicaSet` 控制器确保其管理下的所有 Pod 始终在运行，这类似于作业控制器确保作业的所有 Pod 都能运行并在最后成功终止。如果整个任务已完成，作业控制器将不会重启 Pod；而 `ReplicaSet` 控制器的任务是确保一组 Pod 始终处于运行状态。

### 什么是简单的非并行任务对象？

清单 5-1 展示了一个简单非并行任务的规范。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: ha-nginx-job-hello
spec:
  template:
    spec:
      containers:
      - name: ha-nginx-job-hello-c-1
        image: nginx:1.10.1
        command:
        - "/bin/bash"
        - "-c"
        - "echo hello from ha-nginx-job-hello"
      restartPolicy: Never
  backoffLimit: 2
```

清单 5-1 一个简单的非并行任务对象

以下是对清单 5-1 中各字段的详细说明：

*   `kind` 字段用于指定它是什么类型的 Kubernetes 对象，在本例中为 `Job`。

*   `metadata.name` 字段用于指定此任务的名称，在本例中为 `ha-nginx-job-hello`。

*   `spec.template` 字段用于指定 Pod 模板。在本例中，我们使用一个 nginx 镜像在由该任务创建的 Pod 中执行一条命令。

*   `spec.template.spec.restartPolicy` 字段用于指定 Pod 的重启策略。

*   `spec.backoffLimit` 字段用于指定任务的重试次数限制。

您可以将清单 5-1 中所示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，您可以运行以下命令来检查任务是否已成功创建并完成，如图 5-1 所示：

![图 5-1 展示任务成功完成的执行日志](img/606829_1_En_5_Fig1_HTML.jpg)

一张包含 9 行日志片段的截图。其中显示了 h agrawal 7777 在 cloudshell 中的操作、`kubectl get jobs` 和 `ha-nginx-job-hello` 等命令，以及返回的名称、完成次数、持续时间、年龄、就绪状态、状态和重启次数等信息。

*   `kubectl get jobs`

*   `kubectl get pods`

*   `kubectl logs job/ha-nginx-job-hello`

#### 任务对象中的 restartPolicy 是什么？

`spec.template.spec.restartPolicy` 字段指定是否应重启任务的 Pod。这与第 3 章中讨论的字段相同。与 Pod 对象不同，对于 `Job` 对象，`restartPolicy` 只能有两个可能的值：`Never` 和 `OnFailure`。

### 如何指定任务控制器应尝试完成任务的重试次数？

`spec.backoffLimit` 字段指定任务控制器在将任务标记为失败之前，应尝试重启 Pod 的次数。达到 `backoffLimit` 阈值后，任务控制器将不再尝试重启任务的 Pod。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: ha-nginx-job-backofflimit
spec:
  template:
    spec:
      containers:
      - name: ha-nginx-job-backofflimit-c-1
        image: nginx:1.10.1
        command:
        - "/bin/basher"
        - "-c"
        - "echo hello from ha-nginx-job-backofflimit"
      restartPolicy: Never
  backoffLimit: 3
```

清单 5-2 一个带有 `backoffLimit` 的任务对象

清单 5-2 是一个带有 `backoffLimit` 的 `Job` 对象示例，其值设置为 3。这意味着一旦任务的第一个 Pod 失败，任务控制器将尝试重新运行此任务三次，然后将任务标记为失败。从 Pod 数量的角度来看，这意味着在任务失败的情况下，任务控制器总共会创建四个 Pod。并且由于我们在任务对象中指定了错误的命令 — `/bin/basher` — 此任务将会失败。

您可以将清单 5-2 中所示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，您可以运行以下命令来检查任务控制器在尝试重启任务时是否总共创建了四个 Pod 对象，如图 5-2 所示：

![图 5-2 展示三次尝试重启任务的执行日志](img/606829_1_En_5_Fig2_HTML.jpg)

一张包含 10 行日志片段的截图。其中显示了 h agrawal 7777 在 cloudshell 中的操作、`kubectl get jobs` 和 `ha-nginx-job-backofflimit` 等命令，以及返回的名称、完成次数、持续时间、年龄、就绪状态和状态（显示为 start error）等信息。

*   `kubectl get jobs`

*   `kubectl get pods`

### 如何指定任务的最大运行时间？

您可能会遇到不希望任务无休止运行，并希望设置一个时间阈值的情况。在这种场景下，您可以使用任务规范的 `spec.activeDeadlineSeconds` 字段。此字段允许您定义任务的最大运行时间，一旦时间结束，任务控制器将终止该任务的所有 Pod。

此设置适用于任务级别，因此时间也是在任务级别计算，而非 Pod 级别。

**注意**：如果您同时指定了 `spec.backoffLimit` 和 `spec.activeDeadlineSeconds`，则 `spec.activeDeadlineSeconds` 将优先。这意味着如果 `activeDeadlineSeconds` 已过期，即使 `backoffLimit` 尚未达到，任务也会被标记为失败。

```
apiVersion: batch/v1
kind: Job
metadata:
name: ha-nginx-job-activedeadlineseconds
spec:
template:
spec:
containers:
- name: ha-nginx-job-activedeadlineseconds-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "date; sleep 10; date;"
restartPolicy: Never
backoffLimit: 3
activeDeadlineSeconds: 5
清单 5-3
一个带有 activeDeadlineSeconds 的任务对象
```

清单 5-3 是一个带有 `activeDeadlineSeconds` 的 `Job` 对象示例，其值设置为 5。这意味着此任务将只运行 5 秒，一旦时间过去，任务控制器会将此任务标记为失败，失败原因是 `DeadlineExceeded`。现在，由于我们在容器命令中配置了 10 秒的休眠时间，此任务将会失败。

您可以将清单 5-3 中所示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，您可以运行以下命令来检查任务是否因 `DeadlineExceeded` 原因而失败，如图 5-3 所示：

![](img/606829_1_En_5_Fig3_HTML.jpg)

一张包含多行日志片段的截图。其中显示了 h agrawal 7777 在 cloudshell 中的操作、`kubec t l get jobs` 和 `h a n g i n x job active deadline seconds` 等命令，以及返回的“在 default 命名空间中未找到资源”和“deadline exceeded”等信息。

图 5-3

展示因超过截止时间错误而导致 Pod 失败的执行日志

- `kubectl get jobs`
- `kubectl get pods`
- `kubectl get job ha-nginx-job-activedeadlineseconds -o jsonpath={.status}`

### 如何删除一个任务？

要删除一个任务，您可以使用 `kubectl delete job <<<<<JOB_NAME>>>>>` 命令，如图 5-4 所示。

此外，请注意，一旦任务对象被删除，相应的 Pod 对象也会被删除。

![](img/606829_1_En_5_Fig4_HTML.jpg)

一张包含多行日志片段的截图。其中显示了 h agrawal 7777 在 cloudshell 中的操作、`kubec t l get jobs`、`h a n g i n x job hello`、`kubec t l get pods` 和 `delete job h a n g i n x job hello` 等命令，以及返回的 `job.batch "ha-nginx-job-hello" deleted` 等信息。

图 5-4

展示成功删除任务的执行日志

### 什么是并行任务？

并行任务是指调度多个 Pod 来完成任务对象所指定任务的作业。并行任务与非并行任务相对，后者仅调度一个 Pod。并行任务可用于多种场景，例如更快地执行庞大且复杂的任务。

你可以通过在一个普通任务对象中指定 `spec.parallelism` 和 `spec.completions` 字段来创建并行任务。`spec.parallelism` 字段指定应创建多少个并行 Pod 来执行任务指定的工作。`spec.completions` 字段（完成次数）指定需要多少个 Pod 成功终止，才能认为该任务执行成功。

如果未对 `spec.completions` 进行任何指定，则将使用与 `spec.parallelism` 相同的值。

你可以同时指定 `parallelism` 和 `completions`，并将任务分解成更小的部分，这样每个 Pod 将执行任务的一部分，一旦所有 Pod 完成，任务即告完成，因此该任务将被视为成功完成。

#### 如何识别并行任务模板？

如果任务模板中指定了 `spec.parallelism` 或 `spec.completions` 字段，则意味着这是一个并行任务的模板。如果这两个字段都未指定，则意味着这是一个非并行任务的模板。

#### 能否解释一个仅具有 Parallelism 属性的并行任务对象？

清单 5-4 展示了一个仅定义了 `spec.parallelism` 字段值的并行任务对象。这意味着，无论为 `spec.parallelism` 字段定义的值是什么，`spec.completions` 字段也将应用相同的值。

```
apiVersion: batch/v1
kind: Job
metadata:
name: ha-nginx-job-parallel
spec:
parallelism: 3
template:
spec:
containers:
- name: ha-nginx-job-parallel-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "date; echo hello from ha-nginx-job-parallel"
restartPolicy: Never
backoffLimit: 2
清单 5-4
一个仅定义了 Parallelism 的并行任务对象
```

你可以将清单 5-4 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。一旦对象创建完成，你可以运行以下命令来检查该任务是否创建了三个 Pod，并且所有三个 Pod 是否都成功完成，如图 5-5 所示：

![](img/606829_1_En_5_Fig5_HTML.jpg)

屏幕截图显示了多行日志的片段。其中包括 cloudshell 中 h agrawal 7777 的函数、kubec t l get jobs 和 h a n g i n x job parallel 等，它们返回了名称、完成次数、持续时间、存活时间、就绪状态和状态（已完成）。

图 5-5

描述并行任务的执行日志

- `kubectl get jobs`
- `kubectl get pods`

此外，你可以使用以下命令并检查 Pod 日志，以确保每个 Pod 都执行了任务模板中指定的命令，如图 5-6 所示。请注意，这些日志与我们之前在任务对象中指定的 Linux 命令 `"date; echo hello from ha-nginx-job-parallel"` 是一致的。

![](img/606829_1_En_5_Fig6_HTML.jpg)

屏幕截图显示了多行日志的片段。其中包括 cloudshell 中 h agrawal 7777 的函数和 kubec t l logs pod slash h a n g i n x job parallel 552 b f 等，它们返回了 hello from h a n g i n x job parallel。

图 5-6

描述任务运行所生成日志的执行日志

- `kubectl logs pod/ha-nginx-job-parallel-552bf`
- `kubectl logs pod/ha-nginx-job-parallel-mxssb`
- `kubectl logs pod/ha-nginx-job-parallel-z4qfj`

此外，你可以使用 `kubectl describe job ha-nginx-job-parallel` 命令来检查任务状态，并验证是否成功创建并完成了三个 Pod，如图 5-7 所示。

![](img/606829_1_En_5_Fig7_HTML.jpg)

屏幕截图显示了多行日志的片段。其中包括名称、命名空间、选择器、标签、注解、并行度、完成次数、完成模式、开始时间、完成时间和持续时间等，突出显示了 Pod 状态为“3 个已成功”。

图 5-7

描述为该任务创建的三个 Pod 的执行日志

### 你能解释一个同时具有 `parallelism` 和 `completions` 属性的并行 Job 对象吗？

清单 5-5 展示了一个同时定义了 `spec.parallelism` 和 `spec.completions` 值的并行 Job 对象。其中 `parallelism` 值定义为 4，`completions` 计数定义为 2。从 Pod 数量的角度来看，这意味着以下几点：

- 理论上，此 Job 将会创建四个 Pod。

- 实际上，此 Job 可能只会创建两个 Pod。这是因为 `completions` 计数为 2，所以有可能该 Job 由前两个 Pod 完成，而 Job 控制器将没有机会创建第三个和第四个 Pod。

```yaml
apiVersion: batch/v1
kind: Job
metadata:
name: ha-nginx-job-parallel-completion
spec:
completions: 2
parallelism: 4
template:
spec:
containers:
- name: ha-nginx-job-parallel-completion-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "date; echo hello from ha-nginx-job-parallel-completion"
restartPolicy: Never
backoffLimit: 2
```

你可以将清单 5-5 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。一旦对象创建成功，你可以运行以下命令来检查 Job 是否只创建了两个 Pod，并且这两个 Pod 都已成功终止，如图 5-8 所示。

![](img/606829_1_En_5_Fig8_HTML.jpg)

**图 5-8** – 展示并行 Job 的执行日志

- `kubectl get jobs`

- `kubectl get pods`

此外，你可以使用以下命令并检查 Pod 日志，以确保每个 Pod 都执行了 Job 模板中指定的命令，如图 5-9 所示。请注意，这些日志与我们为 Job 对象指定的 Linux 命令一致：`"date; echo hello from ha-nginx-job-parallel-completion"`。

![](img/606829_1_En_5_Fig9_HTML.jpg)

**图 5-9** – 展示 Job 运行产生的日志的执行日志

- `kubectl logs pod/ha-nginx-job-parallel-completion-b8jgs`

- `kubectl logs pod/ha-nginx-job-parallel-completion-sn8kz`

此外，你可以使用 `kubectl describe job ha-nginx-job-parallel-completion` 命令来检查 Job 状态，并验证该 Job 确实只创建了两个 Pod，如图 5-10 所示。

![](img/606829_1_En_5_Fig10_HTML.jpg)

**图 5-10** – 展示为该 Job 创建了两个 Pod 的执行日志

### 什么是 Cron Job？

Kubernetes 的 cron job 类似于 Java 的 quartz job 或 Linux 的 cron job。它们都服务于相同的目的：在特定时间调度执行特定的任务。通常，所有这些类型的任务都用于批处理和报告目的。所有日终任务通常都是某种类型的 cron job。

Cron Job 内部使用了普通 Job 的模板，只是增加了更多与调度相关的参数。清单 5-6 是一个简单的 cron job 模板，它将每分钟触发一次 Job 运行。

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
name: ha-nginx-cronjob
spec:
schedule: "* * * * *"
jobTemplate:
spec:
template:
spec:
containers:
- name: ha-nginx-cronjob-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "date; echo hello from ha-nginx-cronjob"
restartPolicy: Never
```

你可以将清单 5-6 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。一旦对象创建成功，你可以运行以下命令来检查 cron job 是否创建成功，以及它是否正在创建新的 Pod 来运行 cron job 中指定的任务，如图 5-11 所示。

![](img/606829_1_En_5_Fig11_HTML.jpg)

**图 5-11** – 展示 cron job 及相应 Pod 的执行日志

- `kubectl get cronjobs`

- `kubectl get pods`

此外，你可以使用以下命令并检查 Pod 日志，以确保每个 Pod 都执行了 cron job 模板中指定的命令。在图 5-12 所示的日志中，请注意这些命令的执行间隔为 1 分钟，这与我们在 cron job 中指定的任务调度一致。同时，请注意这些日志与我们为 Job 对象指定的 Linux 命令一致：`"date; echo hello from ha-nginx-cronjob"`。

![](img/606829_1_En_5_Fig12_HTML.jpg)

**图 5-12** – 展示 Job 运行产生的日志的执行日志

- `kubectl logs pod/<<POD_NAME>>`

- `kubectl logs pod/<<POD_NAME>>`

### 如何删除一个 Cron Job？

要删除一个 cron job，你可以使用 `kubectl delete cronjob <<<CRON_JOB_NAME>>>` 命令，如图 5-13 所示。

![](img/606829_1_En_5_Fig13_HTML.jpg)

**图 5-13** – 展示成功删除 cron job 的执行日志

### 如果上一个 Cron Job 还在运行，又到了下一个任务的执行时间，会发生什么？

假设你将一个 cron job 设置为每小时运行一次，而上一小时的任务仍在运行。在这种场景下，默认情况下，Job 控制器会触发下一个任务的执行。

但是，要控制此行为，你可以使用 cron job 模板的 `.spec.concurrencyPolicy` 属性。此字段有三个可能的值：

- **Allow**：这是默认值，意味着下一个 Job 运行将按计划被触发。

- **Forbid**：这意味着如果上一个 Job 仍在运行，则不会触发下一个 Job 运行。

- **Replace**：这意味着如果上一个 Job 仍在运行，则它将由下一个 Job 运行替换。

### 如何控制 CronJob 执行的历史记录？

如果你想控制 CronJob 执行的历史记录，可以使用 `.spec.successfulJobsHistoryLimit` 和 `.spec.failedJobsHistoryLimit` 这两个字段。

前者控制成功执行的 CronJob 历史记录数，而后者控制失败执行的 CronJob 历史记录数。它们的默认值分别是 3 和 1。如果将它们设置为 0，则意味着你不想保留任何历史记录。

## 命名空间：Kubernetes 集群内的虚拟集群

在本节中，我们将介绍几个与命名空间相关的概念。

### 什么是命名空间？

简单来说，命名空间就是 Kubernetes 集群内的虚拟集群。

假设你有一个大箱子，里面要放很多固态或液态的物体。现在，你想确保如果液体洒了，不会弄坏箱子里的其他物体。所以，你决定把所有液态物体放在一个盒子里，所有固态物体放在另一个盒子里，或者为每个物体单独放一个完全不同的盒子。现在，类比到 Kubernetes，你可以把这个大箱子想象成一个 Kubernetes 集群，把小盒子想象成 Kubernetes 命名空间。

在 Kubernetes 中创建逻辑命名空间有多种方法，但最常见的方法是为每个应用程序创建一个独立的命名空间。

命名空间是设置资源配额和限制资源使用的绝佳方式，因为这些限制可以在命名空间级别定义，并适用于该命名空间内运行的所有资源。

### 同一个命名空间中可以有多个同名对象吗？

不可以，你不能在同一个命名空间中有多个同名对象。在一个命名空间内，所有对象都必须有不同的名称。而两个不同命名空间中的对象可以具有相同的名称。

### 如何创建一个新的命名空间？

在 Kubernetes 中，命名空间也是对象的一种，因此你可以使用其模板/规范文件来创建命名空间。清单 5-7 展示了一个简单命名空间对象的规范。

```
apiVersion: v1
kind: Namespace
metadata:
  name: ha-namespace-n1
  labels:
    ktype: ha-namespace
清单 5-7
一个命名空间对象
```

以下是清单 5-7 中提及字段的详细说明：

*   `kind` 字段用于指定这是哪种 Kubernetes 对象，此处为 `Namespace`。

*   `metadata.name` 字段用于指定此命名空间的名称，此处为 `ha-namespace-n1`。

*   `metadata.label` 字段用于将标签与此命名空间关联。在此示例中，我们关联了标签 `ktype=ha-namespace`。

你可以将清单 5-7 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。对象创建完成后，你可以使用以下命令检查命名空间是否成功创建，如图 5-14 所示：

![](img/606829_1_En_5_Fig14_HTML.jpg)

一张截图显示了一个 4 行日志的片段。其中包含了 h agrawal 7777 在 cloudshell 中的函数，以及返回名称、状态和存活的 `kubectl get ns ha-namespace-n1` 命令。

**图 5-14** - 展示新命名空间成功创建的执行日志

*   `kubectl get ns ha-namespace-n1`

### 如何在特定的命名空间中创建对象？

要在特定的命名空间中创建对象，你可以使用 `metadata.namespace` 字段来指定命名空间的名称。请注意，在使用此字段之前，你需要确保该命名空间已存在。清单 5-8 展示了一个 Pod 对象，它将被创建在我们于清单 5-7 中创建的 `ha-namespace-n1` 命名空间中。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-namespace-pod
  namespace: ha-namespace-n1
  labels:
    app: ha-nginx-p
spec:
  containers:
  - name: ha-namespace-c-1
    image: nginx:1.10.1
    ports:
    - containerPort: 80
清单 5-8
一个具有用户定义命名空间的 Pod 对象
```

你可以将清单 5-8 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。对象创建完成后，你可以使用以下命令检查 Pod 是否已在指定命名空间中创建，如图 5-15 所示：

![](img/606829_1_En_5_Fig15_HTML.jpg)

一张截图显示了一个 9 行日志的片段。其中包含了 h agrawal 7777 在 cloudshell 中的函数、`kubectl get pods --namespace=ha-namespace-n1` 以及 `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Namespace name: " + .metadata.namespace' | grep ha-` 等命令，返回了名称、就绪状态、状态、重启次数和存活时间。

**图 5-15** - 展示 Pod 已在指定命名空间中创建的执行日志

*   `kubectl get pods --namespace=ha-namespace-n1`

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Namespace name: " + .metadata.namespace' | grep ha-`

### 如何删除一个命名空间？

要删除一个命名空间，你可以使用 `kubectl delete namespace <<<NAMESPACE_NAME>>>` 命令。

#### 命名空间被删除后，其中的资源会怎样？

这是一个有趣的问题，答案是：这些资源会被 Kubernetes 自动删除。

假设你在一个用户定义的命名空间中创建了一个 Pod，之后又删除了这个命名空间。一旦命名空间被删除，Kubernetes 将自动触发删除该 Pod 的过程。在图 5-16 中，你可以看到 Pod `ha-namespace-pod` 属于命名空间 `ha-namespace-n1`，一旦该命名空间被删除，Pod 也在没有任何用户显式操作的情况下被自动删除。

![](img/606829_1_En_5_Fig16_HTML.jpg)

一张截图显示了多行日志的片段。其中包含了 h agrawal 7777 在 cloudshell 中的函数、`kubectl get ns ha-namespace-n1` 和 `kubectl delete namespace ha-namespace-n1` 等命令，并返回了 `namespace "ha-namespace-n1" deleted`。

**图 5-16** - 展示命名空间被删除后 Pod 被自动删除的执行日志

### 如何列出所有命名空间？

你可以使用以下命令列出所有命名空间：

*   `kubectl get namespaces`

*   `kubectl get ns`

此外，如果你想检查某个特定的命名空间是否存在，可以使用 `kubectl get ns <<<NAMESPACE_NAME>>>` 命令。在图 5-17 中，你可以看到，如果命名空间不存在，你会得到一个错误提示。

![](img/606829_1_En_5_Fig17_HTML.jpg)

一张截图显示了一个 6 行日志的片段。其中包含了 h agrawal 7777 在 cloudshell 中的函数、`kubectl get ns ha-namespace-n1` 和 `kubectl get ns ha-namespace-n2` 等命令，并返回了 `Error from server (NotFound): namespaces "ha-namespace-n2" not found`。

**图 5-17** - 展示当命名空间未找到时出现错误的执行日志

### Kubernetes 系统中默认存在哪些命名空间？

Kubernetes 系统中默认存在四个命名空间：`default`、`kube-public`、`kube-node-lease` 和 `kube-system`。

`default` 命名空间是当你创建 Kubernetes 对象时，如果没有指定特定命名空间，系统会默认应用的命名空间。因此，如果你创建对象时没有指定任何命名空间，它将被创建在 `default` 命名空间中。

`kube-public` 命名空间是公共命名空间，对所有访问集群的用户开放，即使未经身份验证也能查看此命名空间中的对象。理想情况下，你绝不应在此命名空间中创建你的应用资源。

`kube-node-lease` 命名空间被 Kubernetes 用来创建租赁对象。理想情况下，你绝不应在此命名空间中创建你的应用资源。

`kube-system` 命名空间被 Kubernetes 用来创建其内部对象。理想情况下，你绝不应在此命名空间中创建你的应用资源。

#### 是否应该始终在默认命名空间中创建对象？

这个问题的正确答案是“视情况而定”。如果你在本地开发环境或研发环境中工作，那么将所有对象创建在同一个命名空间中并无大碍。但是一旦你迁移到客户端测试环境或生产环境，你就应该具备一个命名空间设计方案，以便对 Kubernetes 资源进行隔离和更好的管理。

#### 何时应考虑创建新的命名空间？

简单的答案是：如果你处于客户端测试环境或生产环境，就应该使用命名空间来隔离和管理 Kubernetes 对象。

这个问题较难的部分在于决定应该创建多少个命名空间，以及如何在它们之间划分对象。这个问题的答案是“视情况而定”。这将取决于你的整体应用生态系统是如何设计的。一些架构师选择按团队创建命名空间；一些选择按项目创建；一些选择按应用创建；还有一些选择按环境创建。这些做法在自己的上下文中都是正确的。因此，这个问题没有直接的答案，只有在了解了应用生态系统的所有细节后才能回答。

但是，使用默认命名空间或仅使用一个命名空间的明显缺点是，你无法利用已定义的策略来分配资源，也无法实施资源配额和限制。

### 所有 Kubernetes 资源都属于某个命名空间吗？

不，并非所有 Kubernetes 资源都属于某个命名空间。一些高级对象，例如节点和持久卷，不属于任何类别。所有低级对象，例如 Pod、任务、定时任务、服务等，都属于某个命名空间。

### 如何检查哪些资源属于命名空间，哪些不属于？

你可以使用以下命令来列出属于命名空间的资源和不属于命名空间的资源：

- `kubectl api-resources --namespaced=true`
- `kubectl api-resources --namespaced=false`

第一个命令将列出那些属于命名空间的资源，第二个命令将列出那些不属于命名空间的资源。

在图 5-18 中，你可以看到节点、命名空间、持久卷等对象不属于任何命名空间。

![图 5-18 展示不属于任何命名空间的对象执行日志](img/606829_1_En_5_Fig18_HTML.jpg)

### 如何显式设置默认命名空间？

要显式设置默认命名空间，你可以使用 `kubectl config set-context --current --namespace=<<<NAMESPACE_NAME>>>` 命令。让我们看看实际操作。

首先，执行 `kubectl get pods --namespace=ha-namespace-n1` 命令，并确认 `ha-namespace-n1` 命名空间中不存在任何 Pod，如图 5-19 所示。

![图 5-19 展示指定命名空间中不存在 Pod 的执行日志](img/606829_1_En_5_Fig19_HTML.jpg)

接着，使用以下命令将默认命名空间设置为 `ha-namespace-n1`，并验证默认命名空间已正确设置，如图 5-20 所示。

![图 5-20 展示成功设置默认命名空间的执行日志](img/606829_1_En_5_Fig20_HTML.jpg)

- `kubectl config view --minify | grep namespace`
- `kubectl config set-context --current --namespace=ha-namespace-n1`
- `kubectl config view --minify | grep namespace`

接下来，在未显式设置命名空间的情况下创建一个 Pod，如图 5-21 所示。

![图 5-21 展示在未显式设置命名空间情况下成功创建 Pod 的执行日志](img/606829_1_En_5_Fig21_HTML.jpg)

然后，再次执行 `kubectl get pods --namespace=ha-namespace-n1` 命令，并确认新创建的 Pod 已被创建在 `ha-namespace-n1` 命名空间中，如图 5-22 所示。

![图 5-22 展示 Pod 成功在默认命名空间中创建的执行日志](img/606829_1_En_5_Fig22_HTML.jpg)

最后，要切换回默认命名空间，你可以使用 `kubectl config set-context --current --namespace=default` 命令，如图 5-23 所示。

![图 5-23 展示默认命名空间切换的执行日志](img/606829_1_En_5_Fig23_HTML.jpg)

## 标签和标签选择器：关于过滤和选择的一切

在本节中，我们将探讨与标签和标签选择器相关的几个问题和概念。你还将了解对象名称和对象 UID 与标签有何不同，以及 Kubernetes 中的注解是什么。