# 你能解释部署规范的几个要素吗？

与所有 Kubernetes 对象一样，`Deployment` 对象也应包含三个基本字段：`.apiVersion`、`.kind`、`.metadata` 和 `.spec`。

## Pod 模板

在 `.spec` 元素下，`.spec.template` 和 `.spec.selector` 是 `Deployment` 对象的必填字段。

`.spec.template` 字段定义了 `Pod` 规范或模板，而 `.spec.selector` 字段定义了查找待管理 Pod 的选择标准。只有那些按照 `.spec.template` 定义且其 `.spec.template.metadata.labels` 与 `.spec.selector` 匹配的 Pod 才会被选中。

## 副本数

`.spec.replicas` 字段定义了 `Deployment` 对象中 Pod 副本的数量。其默认值为 1。

## 策略

`.spec.strategy` 字段定义了部署策略。默认情况下，有两种可能的部署策略：`Recreate` 和 `RollingUpdate`。默认值为 `RollingUpdate`。

根据 `Recreate` 部署策略，会先终止所有现有 Pod，然后创建一组新的 Pod。你可以通过设置 `.spec.strategy.type==Recreate` 将部署策略设置为 `Recreate`。

根据 `RollingUpdate` 部署策略，不会一次性终止所有现有 Pod；而是通过指定 `.spec.strategy.rollingUpdate.maxUnavailable` 和 `.spec.strategy.rollingUpdate.maxSurge` 的值，以可控的方式逐步终止现有 Pod 并创建新 Pod。你可以通过设置 `.spec.strategy.type==RollingUpdate` 将部署策略设置为 `RollingUpdate`。

## 进度截止秒数

`.spec.progressDeadlineSeconds` 字段定义了在 Kubernetes 报告部署失败之前，等待部署进展的秒数。部署控制器将持续重试部署。此字段的默认值为 600 秒。

这是一个可选字段，但如果为该字段指定了值，则该值必须大于 `.spec.minReadySeconds` 的值。

请记住，部署停滞只会导致状态条件中出现 `ProgressDeadlineExceeded` 原因。

## 最小就绪秒数

`.spec.minReadySeconds` 字段定义了一个 Pod 在可以被视为已准备好为传入请求提供服务之前，必须经过的、且没有容器崩溃或失败的最短秒数。此字段的默认值为零，这意味着一旦 Pod 创建完成，它就被视为就绪。

## 修订历史限制

`.spec.revisionHistoryLimit` 字段定义了为支持回滚而保留的旧 `ReplicaSet` 对象数量。此字段的默认值为 10，这意味着默认情况下你可以回滚到最近 10 个部署。如果你将此字段的值设置为 0，则表示你无法回滚部署。

每次部署的修订详细信息都存储在副本集中。因此，一旦删除了一个 `ReplicaSet`，你就无法再回滚到该次特定的部署修订版本。

