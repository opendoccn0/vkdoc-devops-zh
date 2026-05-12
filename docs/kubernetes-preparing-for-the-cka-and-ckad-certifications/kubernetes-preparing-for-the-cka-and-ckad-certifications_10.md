# Kubernetes 资源

Kubernetes 以声明式方式工作：您通过 Kubernetes API 创建 **资源**，这些对象存储在 etcd 中，控制器（controllers）负责确保您在对象中声明的内容已正确部署到您的基础设施中。

大多数资源由三部分组成：**元数据**（metadata）、**规约**（spec）和 **状态**（status）。

**规约**是您向集群提供的规范。控制器将检查它以了解要执行的操作。

**状态**表示基础设施中资源的当前状态，由 **控制器** 观测得到。您可以通过检查它来了解资源在基础设施中的部署情况。

**元数据**包含其他信息，如资源名称、所属命名空间、标签、注解等。

### 命名空间

某些资源（称为命名空间作用域资源）属于一个命名空间。命名空间是一种逻辑隔离，资源名称在命名空间中必须唯一。

基于角色的访问控制（RBAC）授权使用命名空间来定义基于资源命名空间的授权。

© Philippe Martin 2021
P. Martin，*Kubernetes*，https://doi.org/10.1007/978-1-4842-6494-2_4

您可以使用以下命令创建新的命名空间：

```bash
kubectl create namespace my-ns
namespace/my-ns created
```

然后，当运行`kubectl`命令时，您可以使用标志`--namespace`指定命令操作的命名空间，或者使用`--all-namespaces`（简写为`-A`）在所有命名空间中操作。

您也可以指定要使用的默认命名空间，使用：

```bash
kubectl config set-context \
--current --namespace=my-ns
Context "minikube" modified.
```

### 标签与选择器



