# 什么是 ReplicaSet 对象？

代码清单 4-3 展示了一个基本 `ReplicaSet` 的规范。

```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
name: ha-replicaset
labels:
ktype: ha-replicaset
spec:
replicas: 2
selector:
matchLabels:
ktype: ha-replicaset
template:
metadata:
labels:
ktype: ha-replicaset
spec:
containers:
- name: ha-replicaset-c-1
image: nginx:1.10.1
代码清单 4-3
一个 ReplicaSet 对象
```

以下是对代码清单 4-3 中提到的字段的详细说明：

* `kind` 字段用于指定它是哪种 Kubernetes 对象，在此例中为 `ReplicaSet`。
* `metadata.name` 字段用于指定此 `ReplicaSet` 的名称，在此例中为 `ha-replicaset`。
* `spec.replicas` 字段用于指定此 `ReplicaSet` 应维持多少个稳定运行的 Pod，在此例中为 2。
* `spec.template` 字段用于指定 Pod 模板。

你可以将代码清单 4-3 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` 命令执行它。对象创建后，你可以使用以下命令来检查是否已创建一个 `ReplicaSet` 对象以及为其创建的两个 Pod，如图 4-5 所示。

![](img/606829_1_En_4_Fig5_HTML.jpg)

执行日志显示了副本集的名称、期望数、当前数、就绪数和存在时间，以及 Pod 的名称、就绪状态、状态、重启次数和存在时间。三行高亮文本显示为波浪线、斜杠、第 4 章。

**图 4-5** 执行日志，展示了成功创建副本集及其 Pod

* `kubectl get replicasets`
* `kubectl get pods`

此外，如果要验证某个给定的 Pod 是否由创建的 `ReplicaSet` 控制，你可以使用 `kubectl describe pod <<<<<POD_NAME>>>>` 命令，如图 4-6 所示。

![](img/606829_1_En_4_Fig6_HTML.jpg)

执行日志显示了 Pod 的名称、命名空间、优先级、服务账户、节点、启动时间、标签、注解、状态、安全上下文配置文件、IP、控制者以及容器。

**图 4-6** 执行日志，展示了所创建的 Pod 由一个副本集控制

