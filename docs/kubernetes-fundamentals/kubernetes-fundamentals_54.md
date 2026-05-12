# 8. 高效管理你的 Kubernetes 集群

在过去的七章中，我们讨论了 Kubernetes 的所有基本概念。从本章开始，我们将转换节奏，进入其他重要主题，例如如何高效管理和监控 Kubernetes 集群、最佳实践，以及所有重要 `kubectl` 命令的详细总结。

具体来说，在本章中，我们将开始讨论探针。你将了解什么是探针，以及如何使用探针对应用程序和容器进行健康检查。我们将讨论 Kubernetes 探针的类型，并进一步探讨应在何种场景下使用何种探针。我们还将讨论执行探针的几种机制。

接下来，我们将讨论任何计算系统中的一个重要主题：资源管理。我们将详细讨论 Kubernetes 中管理资源的三种主要方式：请求（requests）、限制（limits）和配额（quotas）。你将学习如何使用请求和限制来管理容器所使用的资源。Kubernetes 集群中的一个常见挑战是，如何确保某个 Pod 或应用程序不会消耗集群或命名空间的所有资源。你将详细了解如何使用 `ResourceQuota` 和 `LimitRange` 来克服这一挑战。

最后，我们将讨论污点和容忍度：这是一种确保只有特定 Pod 能被调度到特定节点上的方法。你将学习如何使用污点和容忍度来优化你的节点使用。

带着这些高层期望，让我们开始吧！

## 探针：对容器进行健康检查

在本节中，我们将讨论使用不同类型的探针执行健康检查的几种方法。

### 什么是探针？

探针是一种由 `kubelet` 根据配置的探针执行的常规容器健康检查。如果你希望检查容器或容器内运行的应用程序的健康状况，可以配置一个探针。

`kubelet` 可以通过在容器内直接执行命令，或向容器发送探针请求来执行探针。

### 执行探针有哪几种机制？

`kubelet` 可以通过四种方式执行健康检查探针：`exec`、`httpGet`、`grpc` 和 `tcpSocket`。图 8-1 描述了这些探针机制。

![](img/606829_1_En_8_Fig1_HTML.jpg)

探针机制示意图。1，在容器内执行指定命令。2，向 Pod 发送 HTTP GET 请求。3，使用 gRPC 执行远程调用。4，尝试与 Pod 建立 TCP 连接。

图 8-1
探针机制

### 探针有哪些可能的结果？

探针可能产生三种结果之一。

- 成功（Success）：容器的所有健康检查均通过。
- 失败（Failure）：容器的一个或多个健康检查未通过。
- 未知（Unknown）：健康检查的结果未知，`kubelet` 将执行后续的健康检查。

### 探针有哪几种类型？

探针有三种类型：存活探针（liveness probe）、就绪探针（readiness probe）和启动探针（startup probe）。

#### 存活探针

存活探针用于检查容器是否正在运行。如果存活探针失败，`kubelet` 将杀死该容器，然后是否创建新容器取决于 Pod 规约的 `spec.restartPolicy` 字段。

如果你希望确保容器在探针失败时能够重启，则应考虑配置存活探针。如果你在容器内运行的进程能够自行崩溃而不是进入死锁或挂起状态，那么你就不需要存活探针来杀死并重启容器，因为 `kubelet` 会根据 Pod 规约的 `spec.restartPolicy` 字段自动处理容器重启。

存活探针的默认结果是 `Success`。

#### 就绪探针

就绪探针用于检查容器是否已准备好接受传入请求。如果就绪探针失败，`Service` 对象的 `Endpoints` 将被更新，移除该 Pod 的端点。

如果你希望确保 Pod 只有在准备好接受传入流量时才接收流量，则应考虑配置就绪探针。假设你有一个运行前端应用的 Pod P1 和一个运行后端应用的 Pod P2，且前端应用依赖于后端应用。在这种情况下，你可以为 P1 配置一个就绪探针，该探针不仅会检查 P1 是否正在运行，还会检查 P2 是否正在运行。

请理解存活探针和就绪探针之间的这些重要区别：

- 如果存活探针失败，Kubernetes 将重启容器（受重启策略约束）。但如果就绪探针失败，Kubernetes 将停止向该容器发送流量。
- 如果你只想检查容器本身是否健康，配置存活探针；然而，如果你还想确保当其任何依赖服务不可用时，该容器不接收任何流量，请配置就绪探针。

#### 启动探针

启动探针用于检查容器内运行的应用程序是否已完全加载。如果启动探针失败，`kubelet` 将杀死该容器，然后是否创建新容器取决于 Pod 规约的 `spec.restartPolicy` 字段。

如果你知道你的应用程序启动需要很长时间，则应考虑配置启动探针。这也可以通过为存活探针或就绪探针设置一个较大的 `initialDelaySeconds` 字段值来实现，但配置启动探针是更优的选择。

注意

如果你配置了所有探针，即存活探针、就绪探针和启动探针，那么存活探针和就绪探针将不会启动，直到启动探针成功为止。



## 探针的重要配置参数有哪些？

以下是对所有三种探针都适用的重要配置参数。

### 初始延迟

探针规范的 `initialDelaySeconds` 字段定义了初始延迟。你可以使用此字段配置探针在发送第一个探测请求之前应等待的时间。此字段的默认值和最小值均为 0 秒。

### 探测周期

探针规范的 `periodSeconds` 字段定义了探测周期。你可以使用此字段配置再次发送探针的时间间隔。此字段的默认值为 10 秒。

### 探测超时

探针规范的 `timeoutSeconds` 字段定义了探测超时。你可以使用此字段配置探针在自动超时前应等待的时间。此字段的默认值和最小值均为 1 秒。

### 成功阈值

探针规范的 `successThreshold` 字段定义了探测的成功阈值。你可以使用此字段配置探针需要连续成功多少次才能将探针标记为成功。此字段的默认值和最小值均为 1。

### 失败阈值

探针规范的 `failureThreshold` 字段定义了探测的失败阈值。你可以使用此字段配置探针需要连续失败多少次才能将容器标记为不健康，并在活跃探针或启动探针的情况下重启容器。

### 终止宽限期

探针规范的 `terminationGracePeriodSeconds` 字段定义了 `kubelet` 在向容器运行时发送停止容器消息之前应等待的时间。默认值为 1 分钟或从 Pod 规范的 `terminationGracePeriodSeconds` 字段继承的值。

**注意：** 自 Kubernetes 1.25 起，`terminationGracePeriodSeconds` 字段可以同时在 Pod 规范和探针规范中定义。如果两个规范中都定义了该字段，则探针规范中的值将优先。

## 可以创建 exec 活跃探针吗？

要使用 exec 机制创建活跃探针，你可以创建一个规范，如清单 8-1 所示。

```
apiVersion: v1
kind: Pod
metadata:
  name: ha-liveness-exec-pod
spec:
  containers:
  - name: ha-liveness-exec-pod-c-1
    image: nginx:1.10.1
    command: [ "/bin/sh", "-c", "touch /tmp/liveness; sleep 150; rm -f /tmp/liveness; sleep 600" ]
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/liveness
      initialDelaySeconds: 120
      periodSeconds: 50
```

*清单 8-1：一个 exec 活跃探针对象*

下面是对清单 8-1 中提及字段的详细描述。这是一个 `Pod` 对象，因此许多字段已在前面的章节中讨论过，我们只讨论与 exec 活跃探针相关的字段：

- `spec.containers.livenessProbe` 是用于指定活跃探针详细信息的父字段。
- `spec.containers.livenessProbe.exec.command` 字段用于指定需要作为探针一部分执行的命令。此处指定的命令将在容器内部执行。
- `spec.containers.livenessProbe.initialDelaySeconds` 字段用于指定在发送第一个探测请求之前的初始延迟，本例中为 120 秒。
- `spec.containers.livenessProbe.periodSeconds` 字段用于指定再次发送探针的时间间隔，本例中为 50 秒。

表 8-1 解释了使用 `spec.containers.command` 字段指定的命令。前两个参数 `/bin/sh` 和 `-c` 隐含地说明了使用的 shell 是 SH，其余部分在表 8-1 中解释。

**表 8-1：活跃探针容器命令说明**

| 命令 | 说明 |
| --- | --- |
| `touch /tmp/liveness;` | 在 `/tmp` 目录下创建一个名为 `liveness` 的文件 |
| `sleep 150;` | 休眠 150 秒 |
| `rm -f /tmp/liveness;` | 删除 `/tmp` 目录下名为 `liveness` 的文件 |
| `sleep 600` | 休眠 600 秒 |

以下是对我们使用清单 8-1 中提到的 `exec` 活跃探针所做操作的说明：

- 容器创建后，我们执行由 `spec.containers.command` 字段指定的命令。该命令在表 8-1 中进行了分解和说明。基本上，我们做的是创建一个文件，休眠 150 秒，然后删除该文件，以便当探针命令（`cat /tmp/liveness`）尝试访问该文件时，它会失败。
- 接下来，通过 `spec.containers.livenessProbe.initialDelaySeconds` 字段，我们指定了在发送第一个探测请求之前等待 120 秒。因此，第一个请求在 120 秒后发送，此时 `sleep 150;` 命令仍然生效，`rm -f /tmp/liveness;` 尚未执行，因此第一个探测请求（将执行 `cat /tmp/liveness` 命令）将会通过。
- 接下来，通过 `spec.containers.livenessProbe.periodSeconds` 字段，我们指定了每隔 50 秒发送后续的探测请求，因此第二个探测请求将在第一个探测请求之后 50 秒发出。此时，150 秒的休眠已经结束，`rm -f /tmp/liveness;` 已经执行，因此第二个探测请求（将执行 `cat /tmp/liveness` 命令）将会失败，因为 `/tmp/liveness` 文件已被删除。你可以使用 `kubectl exec -it ha-liveness-exec-pod -- /bin/bash` 命令登录到容器的 shell 来确认这一点，如图 8-4 所示。

你可以将清单 8-1 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，你可以运行以下命令来检查探针是否在一段时间后失败，以及容器因此重启了几次，如图 8-2 和图 8-3 所示。

![显示已删除 /tmp/liveness 文件的执行日志](img/606829_1_En_8_Fig4_HTML.jpg)
*图 8-4：显示已删除 /tmp/liveness 文件的执行日志*

![显示因探针失败而重启 Pod 的执行日志](img/606829_1_En_8_Fig3_HTML.jpg)
*图 8-3：显示因探针失败而重启 Pod 的执行日志*

![显示活跃探针失败的执行日志](img/606829_1_En_8_Fig2_HTML.jpg)
*图 8-2：显示活跃探针失败的执行日志*

- `kubectl describe pod ha-liveness-exec-pod`
- `kubectl get pods`



### 什么是 `httpGet` 存活探针？

使用 `httpGet` 机制创建存活探针与 `exec` 机制类似，区别在于探针规范中，你将使用 `spec.containers.livenessProbe.httpGet` 字段，而不是 `spec.containers.livenessProbe.exec` 字段。清单 8-2 展示了一个使用 `httpGet` 机制的存活探针示例规范。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-liveness-http-get-pod
spec:
containers:
[...]
livenessProbe:
httpGet:
path: /livenessCheck
port: 8080
httpHeaders:
- name: ha-header
value: 10
initialDelaySeconds: 120
periodSeconds: 30
[...]
清单 8-2
一个 httpGet 存活探针对象
```

以下是清单 8-2 中提到的字段的详细说明。这是一个 `Pod` 对象，因此许多字段已在前面章节中讨论过，这里我们仅讨论与基于 `httpGet` 的存活探针相关的字段。

*   `spec.containers.livenessProbe` 是用于指定存活探针详情的父字段。
*   `spec.containers.livenessProbe.httpGet.path` 和 `spec.containers.livenessProbe.httpGet.port` 字段指定了 HTTP GET 探针应发送到的服务器详情。在本例中，应检查运行在 8080 端口上的应用程序的 `/livenessCheck` 资源。如果返回的响应码是 HTTP 2xx 或 HTTP 3xx，则表示探针成功；否则，表示探针失败。
*   `spec.containers.livenessProbe.httpGet.httpHeaders` 字段用于指定你可能希望随探针请求发送的额外 HTTP 头。
*   `spec.containers.livenessProbe.initialDelaySeconds` 字段用于指定在发送第一个探针请求之前的初始延迟时间，本例中为 120 秒。
*   `spec.containers.livenessProbe.periodSeconds` 字段用于指定探针再次发送的时间间隔，本例中为 30 秒。

如果你拥有一个 Web 应用程序，那么使用 `httpGet` 存活探针会更合理。你可以创建一个简单的、未受保护（位于你的 `WEB-INF` 目录之外）的 Web 资源，并将其用于探针请求。该资源通常也可用于检查应用程序是否正在运行。

### 什么是 `tcpSocket` 存活探针？

使用 `tcpSocket` 机制创建存活探针与我们目前讨论的另外两种机制类似。使用 `tcpSocket` 存活探针时，`spec.containers.livenessProbe.tcpSocket` 字段用于指定探针详情。

在 `tcpSocket` 存活探针中，探针请求会尝试与容器建立 TCP 连接，如果连接建立成功，则探针被视为成功；否则，探针被视为失败。清单 8-3 展示了一个使用 `tcpSocket` 机制的存活探针示例规范。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-liveness-tcp-socket-pod
spec:
containers:
[...]
livenessProbe:
tcpSocket:
port: 8080
initialDelaySeconds: 120
periodSeconds: 30
[...]
清单 8-3
一个 tcpSocket 存活探针对象
```

以下是清单 8-3 中提到的字段的详细说明。这是一个 `Pod` 对象，因此许多字段已在前面章节中讨论过，这里我们仅讨论与基于 `tcpSocket` 的存活探针相关的字段：

*   `spec.containers.livenessProbe` 是用于指定存活探针详情的父字段。
*   `spec.containers.livenessProbe.tcpSocket` 字段用于指定 TCP 套接字连接详情。

### 你能创建就绪探针吗？

创建就绪探针与创建存活探针类似，区别在于探针规范中，你将使用 `spec.containers.readinessProbe` 字段，而不是 `spec.containers.livenessProbe` 字段。清单 8-4 展示了一个使用 `exec` 机制的就绪探针规范。

注意

与 `liveness` 探针一样，就绪探针也可以使用 `httpGet` 和 `tcpSocket` 机制执行。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-readiness-exec-pod
spec:
containers:
- name: ha-readiness-exec-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "touch /tmp/readiness; sleep 150; rm -f /tmp/readiness; sleep 600;" ]
readinessProbe:
exec:
command:
- cat
- /tmp/readiness
initialDelaySeconds: 120
periodSeconds: 50
清单 8-4
一个 exec 就绪探针对象
```

以下是清单 8-4 中提到的字段的详细说明。这是一个 `Pod` 对象，因此许多字段已在前面章节中讨论过，这里我们仅讨论与基于 `exec` 的就绪探针相关的字段：

*   `spec.containers.readinessProbe` 是用于指定就绪探针详情的父字段。
*   `spec.containers.readinessProbe.exec.command` 字段用于指定需要作为探针一部分执行的命令。此处指定的命令将在容器内部执行。
*   `spec.containers.readinessProbe.initialDelaySeconds` 字段用于指定在发送第一个探针请求之前的初始延迟时间，本例中为 120 秒。
*   `spec.containers.readinessProbe.periodSeconds` 字段用于指定探针再次发送的时间间隔，本例中为 50 秒。

以下是对我们在清单 8-4 中提到的 `exec` 就绪探针所做操作的解释：

*   容器创建后，我们执行 `spec.containers.command` 字段中指定的命令。该命令已分解并在表 8-1 中解释过；唯一的区别是，在表 8-1 中我们提到一个名为 `liveness` 的文件，但在此上下文中，文件名是 `readiness`。
*   接下来，通过 `spec.containers.readinessProbe.initialDelaySeconds` 字段，我们指定在发送第一个请求前等待 120 秒。因此，第一个请求在 120 秒后发送，此时 `sleep 150;` 命令仍处于生效状态，`rm -f /tmp/readiness;` 尚未执行，因此第一个探针请求（将执行 `cat /tmp/readiness` 命令）将通过。由于第一个探针请求通过，Pod 将开始接收传入流量，您将看到 Pod 状态为 `Running` 且容器就绪状态为 1/1，如图 8-5 所示。
*   接下来，通过 `spec.containers.readinessProbe.periodSeconds` 字段，我们指定以 50 秒的间隔发送后续探针请求，因此第二个探针请求将在第一个探针请求后 50 秒发出。此时，150 秒的休眠已经结束，`rm -f /tmp/readiness;` 应该已执行，因此第二个探针请求（将执行 `cat /tmp/readiness` 命令）将失败，因为 `/tmp/readiness` 文件已被删除。因此，容器将从就绪状态变为未就绪状态，您将看到容器的 `READY` 状态变为 `0/1`，如图 8-6 所示。注意图中 `AGE` 列的值。

至此，我们演示了当就绪探针成功时，容器将被标记为 `READY`，并且 Pod 将接收流量。但如果任何后续的就绪探针失败，则容器将被标记为未就绪，并且 Pod 将不会接收任何流量。



