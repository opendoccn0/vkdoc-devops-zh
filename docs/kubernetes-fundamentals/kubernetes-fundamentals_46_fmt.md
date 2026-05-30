# 如何创建带标签的对象并演示基于标签的对象选择？

清单 5-10 展示了一个具有两个关联标签的 Pod 对象规范：`app=ha-label-pod` 和 `version=v1`。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-label-pod-v1
labels:
app: ha-label-pod
version: v1
spec:
containers:
- name: ha-label-v1-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
清单 5-10
一个带有两个标签的 Pod 对象：app=ha-label-pod 和 version=v1
```

清单 5-11 展示了一个具有两个关联标签的 Pod 对象规范：`app=ha-label-pod`（与清单 5-10 中的 Pod 规范标签相同）和 `version=v2`（与清单 5-10 中的 Pod 规范标签键相同，但值不同）。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-label-pod-v2
labels:
app: ha-label-pod
version: v2
spec:
containers:
- name: ha-label-v2-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
清单 5-11
一个带有两个标签的 Pod 对象：app=ha-label-pod 和 version=v2
```

您可以将清单 5-10 和 5-11 中展示的模板/规范代码分别放入 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它们。创建好这两个对象后，您可以执行以下操作，了解如何通过基于相等性和基于集合的标签选择器来选择 Pod。

首先，使用 `kubectl get pods --show-labels` 命令显示所有正在运行的 Pod 及其标签，如图 5-27 所示。

![](img/606829_1_En_5_Fig27_HTML.jpg)

一张截图显示了 5 行日志的片段。内容包括 cloudshell 中 h agrawal 7777 的函数和 `kubec t l get pods hyphen hyphen show labels`，返回了名称、就绪状态、状态、重启次数、运行时长和标签。

图 5-27

展示所有 Pod 及其关联标签的执行日志

接下来，使用 `kubectl get pods -l app=ha-label-pod` 命令选择所有关联了标签 `app=ha-label-pod` 的 Pod，如图 5-28 所示。这是一个基于相等性选择器的例子。

![](img/606829_1_En_5_Fig28_HTML.jpg)

一张截图显示了 6 行日志的片段。内容包括 cloudshell 中 h agrawal 7777 的函数和 `kubec t l get pods hyphen 1 version in v 1, v 2 within quotes`，返回了名称、就绪状态、状态、重启次数和运行时长。

图 5-28

展示使用基于相等性的标签选择器进行 Pod 选择的执行日志

接着，使用 `kubectl get pods -l 'version in (v1,v2)'` 命令选择所有标签键为 `version` 且标签值为 `v1` 或 `v2` 的 Pod，如图 5-29 所示。这是一个基于集合的选择器例子。

![](img/606829_1_En_5_Fig29_HTML.jpg)

一张截图显示了 6 行日志的片段。内容包括 cloudshell 中 h agrawal 7777 的函数和 `kubec t l get pods hyphen 1 version in v 1, v 2 within quotes`，返回了名称、就绪状态、状态、重启次数和运行时长。

图 5-29

展示使用基于集合的标签选择器进行 Pod 选择的执行日志

## 什么是注解？

在 Kubernetes 中，注解用于将任意元数据与对象关联。

标签服务于筛选和选择的特定目的，而注解则没有特定用途。它们只需用于捕获关于对象的一些信息。例如，如果您正在创建一个部署对象，您可以通过将构建版本、分支名称、提交编号、发布日期、JIRA 编号等作为注解来创建元数据。

清单 5-12 展示了一个以注解形式携带任意元数据的 Pod 对象规范。

```
apiVersion: v1
kind: Pod
metadata:
name: ha-annotation-pod
annotations:
chapter-number: five
section-name: labels-and-label-selectors
sub-section-name: annotation
spec:
containers:
- name: ha-annotation-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
清单 5-12
一个带有注解的 Pod 对象
```

您可以将清单 5-12 中展示的模板/规范代码放入 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。创建好对象后，您可以使用 `kubectl describe pod ha-annotation-pod` 命令检查这些注解是否已成功添加到 Pod 对象，如图 5-30 所示。

![](img/606829_1_En_5_Fig30_HTML.jpg)

一张截图显示了多行日志的片段。内容包括名称、命名空间、优先级、服务账户、节点、启动时间、标签、注解和状态。

图 5-30

展示指定注解已成功附加到 Pod 的执行日志

使用注解，您无法像使用标签那样选择对象。但是，使用像 `jq` 这样的外部 JSON 解析工具，您可以基于注解选择对象。您可以使用以下命令，并验证 Pod 可以基于注解被选中，如图 5-31 所示：

![](img/606829_1_En_5_Fig31_HTML.jpg)

一张截图显示了 7 行日志的片段。内容包括 cloudshell 中 h agrawal 7777 的函数和 `kubec t l get pods hyphen hyphen output = j son pipe j q hyphen r`，返回了类型、名称、UID 和状态。

图 5-31

展示基于指定注解进行 Pod 选择的执行日志

- `kubectl get pods --output=json | jq -r '["KIND","NAME","UID","STATUS"],(.items[]|[select(.metadata.annotations["chapter-number"]="five")|.kind,.metadata.name,.metadata.uid,.status.phase])|@tsv' | column --table --separator $'\t'`

## 认证、授权和准入控制

在本节中，我们将探讨 Kubernetes 中与访问控制相关的几个问题和概念。

### Kubernetes 中的访问控制如何工作？

在 Kubernetes 中，访问控制分为三个层级：认证、授权和准入控制，如图 5-32 所示。

![](img/606829_1_En_5_Fig32_HTML.jpg)

Kubernetes 生态系统的框图显示了以下流程：服务账号和普通用户、认证、授权、准入控制以及 etcd。认证、授权和准入控制位于 `kube-apiserver` 层内。

图 5-32

Kubernetes 中的访问控制

如果请求在任一层级失败，该请求将被拒绝，并且不会被 `kube-apiserver` 处理。如果请求通过了所有层级，则该请求会被持久化到 etcd 中。

`kube-apiserver` 可以运行一个或多个认证、授权和准入控制模块。

### 什么是认证？

在本节中，我们将讨论认证在 Kubernetes 中是如何工作的。