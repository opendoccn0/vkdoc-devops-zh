# APIService

使用以下命令查看`v1beta1.metrics.k8s.io`的API服务：

```bash
kubectl get apiservice v1beta1.metrics.k8s.io -o yaml
```

输出结果如下：

```yaml
[...]
status:
  conditions:
  - lastTransitionTime: "2020-08-15T15:38:44Z"
    message: all checks passed
    reason: Passed
    status: "True"
    type: Available
```

现在，您应该能够从以下命令获取结果：

```bash
kubectl top nodes
```

```
NAME         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
Controller   95m          9%     1256Mi          34%
worker-0     34m          3%     902Mi           25%
worker-1     30m          3%     964Mi           26%
```