# 六、配置应用

可以用不同的方式配置应用:

*   通过向命令传递参数
*   通过定义环境变量
*   使用配置文件

## 命令的参数

我们在第五章“容器规范”一节中已经看到，我们可以用容器规范的`Args`字段来定义命令的参数。

不能通过使用`kubectl`命令`run`或`create`来强制定义命令的参数。

根据映像的定义，您可能还必须指定`Command`值(尤其是当 Dockerfile 没有定义`ENTRYPOINT`而只定义了一个`CMD`)。

您必须在定义容器的模板中指定参数:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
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
        command: ["nginx"]
        args: ["-g", "daemon off; worker_priority 10;"]
```

## 环境变量

可以为容器定义环境变量，方法是直接声明它们的值，或者从`ConfigMaps`、`Secrets`或所创建对象的字段(部署等)中引用它们的值。

### 直接声明值

#### 以声明的形式

以声明方式，您可以将环境变量添加到容器的定义中:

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
        env:
        - name: VAR1
          value: "value1"
        - name: VAR2
          value: "value2"
```

#### 以命令的形式

强制性地，使用`kubectl run`命令，您可以从命令行定义环境变量:

```
$ kubectl run nginx --image=nginx \
  --env VAR1=value1 \
  --env VAR2=value2
pod/nginx created
```

请注意，不推荐使用用于创建部署的`kubectl run`命令的变体，而推荐使用`kubectl create deployment`命令。不幸的是，这个命令不接受`--env`旗。您可以在创建部署后使用`kubectl set env`命令添加环境变量:

```
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl set env deployment nginx \
  --env VAR1=value1 \
  --env VAR2=value2
deployment.apps/nginx env updated
```

### 从配置映射和机密中引用特定值

#### 以声明的形式

以声明方式，当声明环境变量时，您可以指示应该从 ConfigMap 或 Secret 中逐个提取值:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: vars
data:
  var1: value1
  var2: value2
---
apiVersion: v1
kind: Secret
metadata:
  name: passwords
stringData:
  pass1: foo
---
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
        env:
        - name: VAR1
          valueFrom:
            configMapKeyRef:
                key: var1
                name: vars
        - name: VAR2
          valueFrom:
            configMapKeyRef:
                key: var2
                name: vars
        - name: PASS1
          valueFrom:
            secretKeyRef:
                key: pass1
                name: passwords
```

请注意，如果在引用的配置映射或机密中找不到引用的密钥，部署的创建将会失败。如果您想要创建部署，即使值不存在(在这种情况下，相应的环境变量将不会被定义)，您可以使用`optional`字段:

```
- name: PASS2
  valueFrom:
    secretKeyRef:
        key: pass2
        name: passwords
        optional: true
```

#### 以命令的形式

强制性地，您也可以使用带有`--from`和`keys`标志的`kubectl set env`命令。在本例中，您只引用了 ConfigMap 和 Secret 中定义的一些密钥:

```
$ kubectl create configmap vars \
  --from-literal=var1=value1 \
  --from-literal=var2=value2 \
  --from-literal=var3=value3
configmap/vars created
$ kubectl create secret generic passwords \
  --from-literal=pass1=foo \
  --from-literal=pass2=bar
secret/passwords created
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl set env deployment nginx \
  --from=configmap/vars \
  --keys="var1,var2"
deployment.apps/nginx env updated
$ kubectl set env deployment nginx \
  --from=secret/passwords \
  --keys="pass1"
deployment.apps/nginx env updated
```

### 引用配置映射和机密中的所有值

#### 以声明的形式

您还可以将配置映射或机密的所有条目作为环境变量注入(在这种情况下，您还可以使用`optional`字段来指示操作应该成功，即使所引用的配置映射或机密不存在):

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: vars
data:
  var1: value1
  var2: value2
---
apiVersion: v1
kind: Secret
metadata:
  name: passwords
stringData:
  pass1: foo
---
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
        envFrom:
        - configMapRef:
            name: vars
        - secretRef:
            name: passwords
        - secretRef:
            name: notfound
            optional: true
```

### 以命令的形式

强制性地，您也可以使用带有`--from`标志的`kubectl set env`命令:

```
$ kubectl create configmap vars \
  --from-literal=var1=value1 \
  --from-literal=var2=value2
configmap/vars created
$ kubectl create secret generic passwords \
  --from-literal=pass1=foo
secret/passwords created
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl set env deployment nginx \
  --from=configmap/vars
deployment.apps/nginx env updated
$ kubectl set env deployment nginx \
  --from=secret/passwords
deployment.apps/nginx env updated
```

## 从 Pod 字段引用值

以声明方式，可以引用 Pod 的某些字段的值:

*   `metadata.name`
*   `metadata.namespace`
*   `metadata.uid`
*   `spec.nodeName`
*   `spec.serviceAccountName`
*   `status.hostIP`
*   `status.podIP`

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
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: POD_UID
          valueFrom:
            fieldRef:
              fieldPath: metadata.uid
        - name: POD_NODENAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: POD_SERVICEACCOUNTNAME
          valueFrom:
            fieldRef:
              fieldPath: spec.serviceAccountName
        - name: POD_HOSTIP
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
        - name: POD_PODIP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
```

应用此模板后，您可以将环境变量的值检查到容器中:

```
$ kubectl exec -it nginx-xxxxxxxxxx-yyyyy bash -- -c "env | grep POD_"
```

## 从容器资源字段引用值

以声明方式，可以引用容器的资源请求和限制的值。您可以使用`divisor`字段将该值除以给定的除数:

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
        env:
        - name: M_CPU_REQUEST
          valueFrom:
            resourceFieldRef:
              resource: requests.cpu
              divisor: "0.001"
        - name: MEMORY_REQUEST
          valueFrom:
            resourceFieldRef:
              resource: requests.memory
        - name: M_CPU_LIMIT
          valueFrom:
            resourceFieldRef:
              resource: limits.cpu
              divisor: "0.001"
        - name: MEMORY_LIMIT
          valueFrom:
            resourceFieldRef:
              resource: limits.memory
```

变量将获得以下值:

```
M_CPU_REQUEST=500
MEMORY_REQUEST=524288000
M_CPU_LIMIT=1000
MEMORY_LIMIT=1073741824
```

## 来自配置映射的配置文件

可以在容器文件系统中挂载 ConfigMap 内容。挂载的配置映射的每个键/值将是一个文件名及其在挂载目录中的内容。

例如，您可以以声明形式创建此配置映射:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: config
data:
  nginx.conf: |
    server {
      location / {
        root /data/www;
      }

      locatioimg/ {
        root /data;
      }
    }
```

或以命令的形式:

```
$ cat > nginx.conf <<EOF
server {
    location / {
        root /data/www;
    }

    locatioimg/ {
        root /data;
    }
}
EOF
$ kubectl create configmap config --from-file=nginx.conf
configmap/config created
```

然后，您可以在容器中挂载配置映射:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx
  name: nginx
spec:
  replicas:  1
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

最后，容器中的文件`/etc/nginx/conf.d/nginx.conf`将包含 ConfigMap 的`nginx.conf`键的值。

## 来自 Secret 的配置文件

同样，也可以挂载秘密的内容。首先，以声明的形式创建一个秘密

```
apiVersion: v1
kind: Secret
metadata:
  name: passwords
stringData:
  password: foobar
```

或祈使句:

```
$ kubectl create secret generic passwords \
  --from-literal=password=foobar
secret/passwords created
```

然后在容器中装入秘密:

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

最后，容器中的文件`/etc/passwords/password`将包含 foobar。

## Pod 字段中的配置文件

以声明方式，可以装入包含 Pod 值的文件的卷:

*   `metadata.name`

*   `元数据.命名空间`

*   `元数据. uid`

*   `元数据.标签`

*   `元数据.注释`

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

因此，在容器中，您可以在`/pod/metadata`中找到文件:

```
$ kubectl exec nginx-xxxxxxxxxx-yyyyy bash -- -c \
  'for i in /pod/metadata/*; do echo $i; cat -n $i; echo ; done'
/pod/metadata/annotations
     1  kubernetes.io/config.seen="2020-01-11T17:21:40.497901295Z"
     2  kubernetes.io/config.source="api"
/pod/metadata/labels
     1  app="nginx"
     2  pod-template-hash="789ccf5b7b"
/pod/metadata/name
     1  nginx-xxxxxxxxxx-yyyyy
/pod/metadata/namespace
     1  default
/pod/metadata/uid
     1  631d01b2-eb1c-49dc-8c06-06d244f74ed4
```

## 容器资源字段中的配置文件

以声明的方式，可以用包含资源请求值和容器限制的文件来挂载卷。您可以使用`divisor`字段将该值除以给定的除数:

因此，在容器中，您可以在`/resources`中找到文件:

```
$ kubectl exec nginx-85d7c97f64-9knh9 bash -- -c \
  'for i in /resources/*/*; do echo $i; cat -n $i; echo ; done'
/resources/limits/cpu
     1  1000
/resources/limits/memory
     1  1073741824
/resources/requests/cpu

     1  500
/resources/requests/memory
     1  524288000
```

## 不同来源的配置文件

可以使用包含配置映射、机密、Pod 字段和容器资源字段混合信息的文件来装载卷。

与前面示例的主要区别在于，这里可以在同一目录中混合来自这些不同来源的值:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: values
data:
  cpu: "4000"
  memory: "17179869184"
---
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

因此，在容器中，您可以在`/config`中找到文件:

```
$ kubectl exec nginx-7d797b5788-xzw79 bash -- -c \
  'for i in /config/*/*; do echo $i; cat -n $i; echo ; done'
/config/cpu/limits
     1  1000
/config/cpu/requests
     1  500
/config/cpu/value
     1  4000
/config/memory/limits
     1  1073741824
/config/memory/requests
     1  524288000
/config/memory/value
     1  17179869184
```