# 你能解释一个简单的 Deployment 对象吗？

清单 4-4 展示了一个基本部署的规范。

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: ha-nginx-deployment
spec:
selector:
matchLabels:
app: ha-nginx-d
replicas: 2
template:
metadata:
labels:
app: ha-nginx-d
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 4-4
A Deployment Object
```

以下是清单 4-4 中提到字段的详细说明：

*   `kind` 字段用于指定它是什么类型的 Kubernetes 对象，在这里是 `Deployment`。

*   `metadata.name` 字段用于指定此部署的名称，在此例中是 `ha-nginx-deployment`。

*   `spec.replicas` 字段用于指定此部署应维护的稳定运行 Pod 数量，在此例中是 2。

*   `.spec.selector` 字段用于指定查找待管理 Pod 的选择标准。此处定义，标签键值对为 `app=ha-nginx-d` 的 Pod 应被选中进行部署。

*   `spec.template` 字段用于指定 Pod 模板。在此例中，定义如下：

    *   所有 Pod 都应具有标签键值对 `app=ha-nginx-d`。

    *   Pod 的容器应运行 `nginx:1.10.1` 镜像。

你可以将清单 4-4 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建对象后，可以运行以下命令来检查 Kubernetes 部署是否成功创建，如图 4-9 所示。

![](img/606829_1_En_4_Fig9_HTML.jpg)

一个执行日志，指示了部署的名称、就绪数、最新版本数、可用数和存在时间，以及 Pod 的名称、就绪数、状态、重启次数和存在时间。四行高亮文本显示为 tilde, forward slash, chapter 4。

图 4-9

展示了部署及其 Pod 成功创建的执行日志

*   `kubectl get deployments`

*   `kubectl get deployment ha-nginx-deployment`

*   `kubectl get pods`