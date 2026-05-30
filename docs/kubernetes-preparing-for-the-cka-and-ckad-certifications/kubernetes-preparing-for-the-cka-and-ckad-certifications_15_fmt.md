# 排版后的内容

`location / {`
`root /data/www;`
`}`

`location /images/ {`
`root /data;`
`}`

`EOF`

`$ kubectl create configmap config --from-file=nginx.conf configmap/config created`

然后，你可以将 ConfigMap 挂载到容器中：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      volumes:
      - name: config-volume
        configMap: config
      containers:
      - image: nginx
        name: nginx
        volumeMounts:
        - name: config-volume
          mountPath: /etc/nginx/conf.d/
```

最后，容器中的文件 `/etc/nginx/conf.d/nginx.conf` 将包含 ConfigMap 中 `nginx.conf` 键的值。

### 来自 Secret 的配置文件

同样地，也可以挂载 Secret 的内容。首先，以声明式形式创建一个 Secret：

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: passwords
stringData:
  password: foobar
```

或者使用命令式形式：

`$ kubectl create secret generic passwords \`
`--from-literal=password=foobar`
`secret/passwords created`

然后将 Secret 挂载到容器中：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      volumes:
      - name: passwords-volume
        secret:
          secretName: passwords
      containers:
      - image: nginx
        name: nginx
        volumeMounts:
        - name: passwords-volume
          mountPath: /etc/passwords
```

最后，容器中的文件 `/etc/passwords/password` 将包含 `foobar`。

### 来自 Pod 字段的配置文件

可以声明式地挂载一个包含 Pod 值的文件卷：

- `metadata.name`
- `metadata.namespace`
- `metadata.uid`
- `metadata.labels`
- `metadata.annotations`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: nginx
        volumeMounts:
        - name: pod-info
          mountPath: /pod
          readOnly: true
      volumes:
      - name: pod-info
        downwardAPI:
          items:
          - path: metadata/name
            fieldRef:
              fieldPath: metadata.name
          - path: metadata/namespace
            fieldRef:
              fieldPath: metadata.namespace
          - path: metadata/uid
            fieldRef:
              fieldPath: metadata.uid
          - path: metadata/labels
            fieldRef:
              fieldPath: metadata.labels
          - path: metadata/annotations
            fieldRef:
              fieldPath: metadata.annotations
```

结果，在容器中，你可以找到 `/pod/metadata` 目录下的文件：

`$ kubectl exec nginx-xxxxxxxxxx-yyyyy bash -- -c \`
`'for i in /pod/metadata/*; do echo $i; cat -n $i; echo ; done'`

`/pod/metadata/annotations`

```
1 kubernetes.io/config.seen="2020-01-
11T17:21:40.497901295Z"
2 kubernetes.io/config.source="api"
```

`/pod/metadata/labels`

```
1 app="nginx"
2 pod-template-hash="789ccf5b7b"
```

`/pod/metadata/name`

```
1 nginx-xxxxxxxxxx-yyyyy
```

`/pod/metadata/namespace`

```
1 default
```

`/pod/metadata/uid`

```
1 631d01b2-eb1c-49dc-8c06-06d244f74ed4
```

## 来自容器的配置文件

### 资源字段

可以声明式地挂载一个包含容器资源请求和限制值的文件卷。你可以使用 `divisor` 字段将值除以指定的除数：

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: nginx
        resources:
          requests:
            cpu: "500m"
            memory: "500Mi"
          limits:
            cpu: "1"
            memory: "1Gi"
        volumeMounts:
        - name: resources-info
          mountPath: /resources
          readOnly: true
      volumes:
      - name: resources-info
        downwardAPI:
          items:
          - path: limits/cpu
            resourceFieldRef:
              resource: limits.cpu
              divisor: "0.001"
              containerName: nginx
          - path: limits/memory
            resourceFieldRef:
              resource: limits.memory
              containerName: nginx
          - path: requests/cpu
            resourceFieldRef:
              resource: requests.cpu
              divisor: "0.001"
              containerName: nginx
          - path: requests/memory
            resourceFieldRef:
              resource: requests.memory
              containerName: nginx
```

因此，在容器中，你可以在 `/resources` 目录下找到以下文件：

```
$ kubectl exec nginx-85d7c97f64-9knh9 bash -- -c \
'for i in /resources/*/*; do echo $i; cat -n $i; echo ; done'
/resources/limits/cpu
1 1000
/resources/limits/memory
1 1073741824
/resources/requests/cpu
1 500
/resources/requests/memory
1 524288000
```

### 来自不同来源的配置文件

可以将包含来自 `ConfigMap`、`Secret`、Pod 字段和容器资源字段混合信息的文件挂载为卷。

与之前示例的主要区别在于，这里可以将来自这些不同来源的值混合到同一个目录中：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: values
data:
  cpu: "4000"
  memory: "17179869184"
```

### 第 6 章 配置应用程序

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: nginx
        resources:
          requests:
            cpu: "500m"
            memory: "500Mi"
          limits:
            cpu: "1"
            memory: "1Gi"
        volumeMounts:
        - name: config
          mountPath: /config
          readOnly: true
      volumes:
      - name: config
        projected:
          sources:
          - configMap:
              name: values
              items:
              - key: cpu
                path: cpu/value
              - key: memory
                path: memory/value
          - downwardAPI:
              items:
              - path: cpu/limits
                resourceFieldRef:
                  resource: limits.cpu
                  divisor: "0.001"
                  containerName: nginx
              - path: memory/limits
                resourceFieldRef:
                  resource: limits.memory
                  containerName: nginx
              - path: cpu/requests
                resourceFieldRef:
                  resource: requests.cpu
                  divisor: "0.001"
                  containerName: nginx
              - path: memory/requests
                resourceFieldRef:
                  resource: requests.memory
                  containerName: nginx
```

因此，在容器中，你可以在 `/config` 目录下找到以下文件：

```
$ kubectl exec nginx-7d797b5788-xzw79 bash -- -c \
'for i in /config/*/*; do echo $i; cat -n $i; echo ; done'
/config/cpu/limits
1 1000
/config/cpu/requests
1 500
/config/cpu/value
1 4000
/config/memory/limits
1 1073741824
/config/memory/requests
1 524288000
/config/memory/value
1 17179869184
```

## 第 7 章 扩展应用程序

我们在 `ReplicaSet` 和 `Deployment` 的规范中看到了 `replicas` 字段。该字段指示应运行多少个 Pod 副本。

### 手动扩展

在声明式形式中，可以编辑 `Deployment` 的规范来更改此字段的值：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 4
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: nginx
```

在命令式形式中，使用命令 `kubectl scale` 来更改此值：

```
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl scale deployment nginx --replicas=4
deployment.apps/nginx scaled
```

### 自动扩展

`HorizontalPodAutoscaler` 资源（通常称为 `HPA`）可用于根据当前副本的 CPU 使用率自动扩展 Deployment。

`HPA` 依赖于集群上 Kubernetes Metrics Server 的安装。

要安装它，请运行：

```
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.3.7/components.yaml
```

您必须编辑 `metrics-server` Deployment，以便在容器启动的命令中添加 `--kubelet-insecure-tls` 和 `--kubelet-preferred-address-types=InternalIP` 标志，并添加 `hostNetwork: true`：

```
$ kubectl edit deployment metrics-server -n kube-system
spec:
  hostNetwork: true    ## 添加此行
  containers:
  - args:
    - --cert-dir=/tmp
    - --secure-port=4443
    - --kubelet-insecure-tls   # 添加此行
    - --kubelet-preferred-address-types=InternalIP   ## 添加此行
```

您可以检查 `v1beta1.metrics.k8s.io` 的状态。