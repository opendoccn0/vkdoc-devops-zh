# wget -q http://nginx-service -O -
[... nginx 响应 ...]
```

# 第 11 章 安全

使用第一个 `NetworkPolicy`，你可以禁止所有流向 Pod 的入站流量：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: netpol
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

你可以看到，你无法再从 box Pod 连接到 apache 和 nginx Pod：

```bash
$ kubectl exec -it box-deployment-xxxxxxxxxx-yyyyy sh
