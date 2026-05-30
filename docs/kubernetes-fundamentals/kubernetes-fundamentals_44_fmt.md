# 标签

在本节中，我们将探讨几个与标签相关的问题。

## 什么是标签？它的用途是什么？

标签用于将键值对附加到对象上，以便日后用于过滤、分组和选择。你可以将标签附加到所有类型的 Kubernetes 对象上。

将标签附加到对象有两种方式：在创建对象时定义它们，或者之后通过修改对象来附加它们。

关于如何定义标签，没有严格的规则。你可以根据你的应用设计，选择你认为合适的标签。

## 标签有命名约定吗？

以下是命名约定：

-   标签键和值都必须少于 63 个字符。

-   标签键和值都可以包含字母数字字符（`[a-z0-9A-Z]`）、下划线（`_`）、短横线（`-`）和点号（`.`）。

-   标签键可以由两部分组成：一个前缀，后跟一个正斜杠（`/`），然后是实际的键，例如 `apps.abc.com/name`。如果标签键有前缀，那么完整的键必须少于 63 个字符。

## 标签能为对象提供唯一性吗？不同的对象可以有相同的标签吗？

不，标签不是为了提供对象的唯一性而设计的。

是的，同一个命名空间中的不同对象也可以拥有相同的标签。

## 什么是推荐标签？

推荐标签是 `kubernetes.io` 推荐每个应用都拥有的一组标签。假设你的公司名称是 ABC：那么你可以使用以下标签：

-   `apps.abc.com/name`：指定应用的名称。

-   `apps.abc.com/version`：指定应用的发布版本。

-   `apps.abc.com/environment`：指定应用部署的环境。

-   `apps.abc.com/component-type`：指定组件的类型，例如，该对象是内存缓存、前端服务还是后端服务。

-   `apps.abc.com/deployment-type`：指定使用的部署策略，例如设置为 `RollingUpdate`、`Recreate`、`Blue-Green` 等。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ha-label-pod
  labels:
    apps.abc.com/name: ha-frontend-app
    apps.abc.com/version: 23.22.05
    apps.abc.com/environment: prod
    apps.abc.com/component-type: frontend-service
    apps.abc.com/deployment-type: rolling-update
spec:
  containers:
  - name: ha-label-c-1
    image: nginx:1.10.1
    ports:
    - containerPort: 80
```

*清单 5-9：一个包含所有推荐标签的 Pod 对象*

你可以将清单 5-9 中显示的模板/规范代码放入一个 YAML 文件中，并使用 `kubectl create -f <<<YAML_FILE_NAME>>>` 命令执行它。对象创建后，你可以使用 `kubectl describe pod <<<<<POD_NAME>>>>>` 命令来检查 Pod 是否已使用指定的推荐标签创建，如图 5-24 所示。

![显示所有指定标签已成功附加到 Pod 的执行日志](img/606829_1_En_5_Fig24_HTML.jpg)

*图 5-24：显示所有指定标签已成功附加到 Pod 的执行日志*