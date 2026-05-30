# Kubernetes 中的就绪探针与资源管理

这里需要注意一个重要事项：在 `initialDelaySeconds` 周期结束且第一次就绪探针被触发之前，容器不会进入 `Ready` 状态，此时你会看到容器的 `READY` 状态显示为 `0/1`，如图 8-7 所示。请注意图中的 `AGE` 列数值。

回顾一下，容器在第一次就绪探针执行并通过之前，不会接收传入流量。如果后续的任何一次就绪探针失败，容器将回到未就绪状态，并停止接收任何传入流量。

![展示未就绪容器的执行日志](img/606829_1_En_8_Fig7_HTML.jpg)

**图 8-7** 展示未就绪容器的执行日志

执行日志显示了 Pod 的名称、就绪状态、状态、重启次数和存活时间。第一行和最后一行中高亮显示的文本包含波浪号、斜杠和第 8 章。

![展示未就绪容器的执行日志](img/606829_1_En_8_Fig6_HTML.jpg)

**图 8-6** 展示未就绪容器的执行日志

![展示正在运行的 Pod 和容器的执行日志](img/606829_1_En_8_Fig5_HTML.jpg)

**图 8-5** 展示正在运行的 Pod 和容器的执行日志

你可以将清单 8-4 中的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，你可以运行以下命令来检查探针是否在一段时间后失败，以及容器是否进入未就绪状态，如图 8-8 和 8-9 所示：

*   `kubectl describe pod ha-readiness-exec-pod`

*   `kubectl get pods`

![展示未就绪容器的执行日志](img/606829_1_En_8_Fig9_HTML.jpg)

**图 8-9** 展示未就绪容器的执行日志

![展示失败的就绪探针的执行日志](img/606829_1_En_8_Fig8_HTML.jpg)

**图 8-8** 展示失败的就绪探针的执行日志

你也可以执行 `kubectl exec -it ha-readiness-exec-pod -- /bin/bash` 命令，并确认 `"readiness"` 文件已从容器磁盘中删除，如图 8-10 所示。

![展示已删除的 /tmp/readiness 文件的执行日志](img/606829_1_En_8_Fig10_HTML.jpg)

**图 8-10** 展示已删除的 `/tmp/readiness` 文件的执行日志

现在，让我们将这个概念再推进一步，演示在探针失败后，如果手动创建了 `"readiness"` 文件，就绪探针将被标记为成功完成。为此，你可以执行以下命令，然后等待下一次探针触发。你会注意到容器将回到 `Ready` 状态，并且 `READY` 列的值显示为 `1/1`，如图 8-11 所示。

*   `kubectl get pods`

*   `kubectl exec -it ha-readiness-exec-pod -- /bin/bash`

*   `cd tmp`

*   `touch readiness`

*   `ls`

*   `exit`

*   `kubectl get pods`

![展示手动创建文件后成功进行就绪探针的执行日志](img/606829_1_En_8_Fig11_HTML.jpg)

**图 8-11** 展示手动创建文件后成功进行就绪探针的执行日志

## 资源管理：请求、限制和配额

在本节中，我们将讨论与资源管理相关的概念。你将学习如何使用请求、限制和配额来高效地管理集群资源。

### 什么是请求和限制？

在 Kubernetes 中，控制容器资源使用的两种主要方式是 `Requests` 和 `Limits`。使用 `Requests` 和 `Limits`，你可以控制 CPU 和内存等计算资源的使用。`Requests` 和 `Limits` 都在 Pod 规范的容器部分中指定，如清单 8-5 和 8-6 所示；因此，它们适用于容器级别。你可以为 Pod 的一个、两个或所有容器指定它们。

假设你想确保每个容器都以特定数量的内存和/或 CPU 时间启动。你可以通过 `requests` 来实现。你可以使用 Pod 规范的 `spec.containers[*].resources.requests` 字段为容器配置 `requests` 详细信息。清单 8-5 展示了一个示例 `request` 配置。

在清单 8-5 中，`resources.requests.memory` 字段指定容器应以 256 MB 内存启动。`resources.requests.cpu` 字段指定容器应以 200 毫核 CPU 启动。

```yaml
apiVersion: v1
kind: Pod
[...]
spec:
containers:
[...]
resources:
requests:
memory: "256M"
cpu: ".2"
[...]
清单 8-5
一个示例 Pod 请求配置
```

假设你想确保容器在其生命周期内永远不会超过一定数量的内存和/或 CPU 时间。你可以通过 `limits` 来实现。你可以使用 Pod 规范的 `spec.containers[*].resources.limits` 字段为容器配置 `limits` 详细信息。清单 8-6 展示了一个示例 `limits` 配置。

在清单 8-6 中，`resources.limits.memory` 字段指定容器在其生命周期内不应消耗超过 512 MB 的内存。`resources.limits.cpu` 字段指定容器在其生命周期内不应消耗超过 1 个 CPU（1000 毫核）。

```yaml
apiVersion: v1
kind: Pod
[...]
spec:
containers:
[...]
resources:
limits:
memory: "512M"
cpu: "1.0"
[...]
清单 8-6
一个示例 Pod 限制配置
```

**注意：** 如果你已指定了 `limits` 配置但未指定 `requests` 配置，且没有添加默认 `requests` 配置的准入控制器，那么 `limits` 配置指定的值将用作 `requests` 配置的默认值。

#### Kubernetes 控制器如何处理请求和限制？

当你指定了 `requests` 配置时，`kube-scheduler` 会确保 Pod 仅在能够提供所请求计算资源的节点上被调度。如果 `kube-scheduler` 找不到匹配所请求计算资源的节点，则 Pod 将不会被调度。

当你指定了 `limits` 配置时，`kubelet` 会确保容器在其生命周期内永远不会超过指定的限制。

**注意：** 如果节点有足够的可用资源，容器可以使用比 `requests` 配置所指定的更多的计算资源。但容器不能超过 `limits` 配置所指定的限制。