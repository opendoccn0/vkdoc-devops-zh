# 网络命令

以下命令用于列出默认命名空间中运行的所有服务：

```
kubectl get services
kubectl get svc
```

以下命令用于列出任意命名空间中运行的所有服务：

```
kubectl get services --all-namespaces
```

以下命令用于列出 `kube-system` 命名空间中运行的所有服务：

```
kubectl get services --namespace=kube-system
```

以下命令用于获取名为 `ha-service` 的服务：

```
kubectl get service ha-service
```

以下命令用于显示名为 `ha-service` 的服务的详细信息。这些命令输出的末尾会显示事件，这些事件对于调试很有帮助。

```
kubectl describe service ha-service
```

以下命令用于删除名为 `ha-service` 的服务：

```
kubectl delete service ha-service
```

以下命令用于显示某个服务的端点：

```
kubectl describe endpoints ha-service
```

以下命令用于列出所有 `Ingress` 对象：

```
kubectl get ingress
```

以下命令用于描述名为 `ha-ingress-fanout` 的 `Ingress`：

```
kubectl describe ingress ha-ingress-fanout
```

以下命令用于删除名为 `ha-ingress-fanout` 的 `Ingress`：

```
kubectl delete ingress ha-ingress-fanout
```

以下命令用于显示某个服务的 DNS 信息。请注意，要使用此命令，您需要有一个带有 `thefenns/jessie-dnsutils:1.3` 容器镜像或类似网络镜像的特殊 pod。在此情况下，`dnsutils` 是这个 pod 的名称。

```
kubectl exec dnsutils -- nslookup ha-service
```

