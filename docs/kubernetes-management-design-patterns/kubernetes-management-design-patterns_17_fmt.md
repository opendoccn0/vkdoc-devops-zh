# 使用 ConfigMaps

在第 10 章及之前的一些章节中，我们使用 `spec: containers: env:` 字段为 MySQL 数据库的 Docker 镜像 `mysql` 指定了一个环境变量。

### 问题

考虑一个用例，诸如数据库的用户名和密码之类的某些环境变量需要在多个复制控制器或 Pod 定义文件中使用。用户名和密码值需要在每个定义文件中指定。如果用户名和密码发生变化，则需要更新所有定义文件，这可能非常繁琐。或者，可以在运行命令时向 `kubectl` 提供变量值，这涉及每次运行命令时指定命令行标志。

### 解决方案

ConfigMap 管理模式是一个配置属性映射，它可以在 Pod、复制控制器和其他 Kubernetes 对象的定义文件中使用，用于配置环境变量、命令参数以及配置文件（例如卷中的键值对），仅列举几个示例用途。单个 ConfigMap 可以将多个配置属性打包为键/值对。通过创建 ConfigMap，您可以在一个配置映射中指定配置属性，该映射可以根据需要更新，而无需更新使用该 ConfigMap 的每个定义文件。将容器与配置数据解耦提供了运行在容器中的应用程序的可移植性。

### 概述

ConfigMap 定义文件的模式提供了以下字段（表 11-1）。

表 11-1. ConfigMap 字段

| 字段 | 描述 |
| --- | --- |
| `kind` | 资源类型。必须设置为 `ConfigMap`。 |
| `apiVersion` | 模式的版本。 |
| `metadata` | 元数据，例如名称、标签、命名空间和注解。 |
| `data` | 作为键/值对的配置数据。 |

在本章中，我们将讨论 ConfigMap 及其一些常见用途。本章涵盖以下主题：

- `kubectl create configmap` 命令
- 设置环境
- 从目录创建 ConfigMap
- 从文件创建 ConfigMap
- 从字面值创建 ConfigMap
- 在卷中消费 ConfigMap

### Kubectl create configmap 命令

`kubectl create configmap` 命令用于从文件、目录或字面值创建 ConfigMap，语法如下：

```
kubectl create configmap NAME [--from-file=[key=]source] [--from-literal=key1=value1] [--dry-run]
```

从文件创建 ConfigMap 时，文件名构成 ConfigMap 中的键，文件内容构成值。从目录创建 ConfigMap 时，目录中的每个文件都会创建一个 ConfigMap 键值对，其中文件名是键，文件内容是值。只有目录中的常规文件用于创建 ConfigMap 条目，子目录和符号链接等其他目录内容将被忽略。从目录或文件创建 ConfigMap 的命令参数相同，均为 `--from-file`。

在接下来的章节中，我们将设置环境，从目录、文件和字面值创建 ConfigMap，并在 Pod 中将 ConfigMap 作为环境变量、命令行参数或卷中的配置文件使用。

### 设置环境

使用 AWS CloudFormation 创建一个 Kubernetes 集群。通过 SSH 登录到控制器实例，安装 `kubectl` 二进制文件，并列出节点，如第 2 章所述。集群中的节点数量是一个变量，默认为一个可调度的工作节点和一个控制器节点。`kubectl get nodes` 命令列出了六个工作节点和一个控制器节点。

![A436976_1_En_11_Fig1_HTML.jpg](img/A436976_1_En_11_Fig1_HTML.jpg)

图 11-1. Kubernetes 集群节点

### 从目录创建 ConfigMap

在本节中，我们将从目录中的文件创建 ConfigMap。首先创建一个目录 `/mysql/env`，并将目录权限设置为全局可读写执行（777）：

```
sudo mkdir /mysql/env
sudo chmod -R 777 /mysql/env
```

`/mysql/env` 目录创建完成，如图 11-2 所示。切换到 `/mysql/env` 目录。

![A436976_1_En_11_Fig2_HTML.jpg](img/A436976_1_En_11_Fig2_HTML.jpg)

图 11-2. 创建 `/mysql/env` 目录

创建五个文件，每个文件名将构成 ConfigMap 中配置属性的键，如表 11-2 所列。

表 11-2. ConfigMap 字段

| 文件名 | 文件内容 |
| --- | --- |
| `mysql.root.password` | mysql |
| `mysql.user` | mysql |
| `mysql.password` | mysql |
| `mysql.allow.empty.password` | no |
| `mysql.database` | mysql |

使用 `vi` 编辑器创建每个文件，例如：

```
sudo vi mysql.root.password
```

指定要用作 root 密码的值，并使用 `:wq` 保存文件，如图 11-3 所示。

![A436976_1_En_11_Fig3_HTML.jpg](img/A436976_1_En_11_Fig3_HTML.jpg)

图 11-3. 文件 `mysql.root.password`

类似地，存储在 `mysql.allow.empty.password` 中的值将是 `no`，如图 11-4 所示。

![A436976_1_En_11_Fig4_HTML.jpg](img/A436976_1_En_11_Fig4_HTML.jpg)

图 11-4. 文件 `mysql.allow.empty.password`

这些文件将在目录 `/mysql/env` 中创建，如图 11-5 所示。

![A436976_1_En_11_Fig5_HTML.jpg](img/A436976_1_En_11_Fig5_HTML.jpg)

图 11-5. 用于生成 ConfigMap 的文件

从目录 `/mysql/env` 创建一个名为 `mysql-config` 的 ConfigMap。

```
./kubectl create configmap mysql-config --from-file=/mysql/env
```

ConfigMap `mysql-config` 创建完成，如图 11-6 所示。

![A436976_1_En_11_Fig6_HTML.jpg](img/A436976_1_En_11_Fig6_HTML.jpg)

图 11-6. 从目录创建 ConfigMap

描述 ConfigMap：

```
./kubectl describe configmaps mysql-config
```

ConfigMap 中存储的配置数据（本质上是由目录中的文件创建的键值对）被列出，如图 11-6 所示。

您可以使用以下命令列出 ConfigMap 的 YAML 定义：

```
./kubectl get configmaps mysql-config -o yaml
```

`mysql-config` 定义文件被列出，如图 11-7 所示。

![A436976_1_En_11_Fig7_HTML.jpg](img/A436976_1_En_11_Fig7_HTML.jpg)

图 11-7. ConfigMap 定义文件

接下来，在复制控制器中使用 ConfigMap；为此，创建一个定义文件 `mysql.yaml`：

```
sudo vi mysql.yaml
```

使用 ConfigMap `mysql-config` 为 MySQL 数据库 Docker 镜像 `mysql` 获取环境变量值。

```
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    app: mysql-app
  name: mysql
spec:
  replicas: 3
  selector:
    app: mysql-app
  template:
    metadata:
      labels:
        app: mysql-app
    spec:
      containers:
        -
          env:
            -
              name: MYSQL_ROOT_PASSWORD
              valueFrom:
                configMapKeyRef:
                  key: mysql.root.password
                  name: mysql-config
            -
              name: MYSQL_DATABASE
              valueFrom:
                configMapKeyRef:
                  key: mysql.database
                  name: mysql-config
            -
              name: MYSQL_USER
              valueFrom:
                configMapKeyRef:
                  key: mysql.user
                  name: mysql-config
            -
              name: MYSQL_PASSWORD
              valueFrom:
                configMapKeyRef:
                  key: mysql.user
                  name: mysql-config
            -
              name: MYSQL_ALLOW_EMPTY_PASSWORD
              valueFrom:
                configMapKeyRef:
                  key: mysql.allow.empty.password
                  name: mysql-config
          image: mysql
          name: mysql
          ports:
            -
              containerPort: 3306
```

`mysql.yaml`在`vi`编辑器中显示，如图 11-8 所示。

![A436976_1_En_11_Fig8_HTML.jpg](img/A436976_1_En_11_Fig8_HTML.jpg)

图 11-8. 在 RC 定义文件中使用 ConfigMap 键引用

ConfigMap 的键不能是任意名称，必须遵循特定的正则表达式。为了演示，使用与环境变量名称相同的键，如图 11-9 所示。

![A436976_1_En_11_Fig9_HTML.jpg](img/A436976_1_En_11_Fig9_HTML.jpg)

图 11-9. ConfigMap 键引用设置为与环境变量名称相同的值

产生一个错误，如图 11-10 所示。

![A436976_1_En_11_Fig10_HTML.jpg](img/A436976_1_En_11_Fig10_HTML.jpg)

图 11-10. 指示 ConfigMap 键引用值无效的错误

如果`mysql` RC 已存在，请删除它，并使用有效的`ConfigMapKeyRef`（如图 11-8 所示）从定义文件创建复制控制器。

```
./kubectl create -f mysql.yaml
```

列出 RC 和 Pod：

```
./kubectl get rc
./kubectl get pods
```

RC 和 Pod 创建完成，如图 11-11 所示。

![A436976_1_En_11_Fig11_HTML.jpg](img/A436976_1_En_11_Fig11_HTML.jpg)

图 11-11. 使用有效定义文件创建复制控制器

### 从文件创建 ConfigMap

接下来，我们将仅使用 `/mysql/env` 目录中的部分文件来创建一个 ConfigMap。其中 `MYSQL_ROOT_PASSWORD` 环境变量是必填项。例如，从 `mysql.allow.empty.password` 和 `mysql.root.password` 这两个文件创建一个名为 `mysql-config-2` 的 ConfigMap。

```
/kubectl create configmap mysql-config-2 --from-file=/mysql/env/mysql.root.password --from-file=/mysql/env/mysql.allow.empty.password
```

如图 11-12 所示，`mysql-config-2` ConfigMap 已创建完成。接下来，描述该 ConfigMap，会列出两个键值对。该 ConfigMap 也可以以 YAML 格式列出。

![A436976_1_En_11_Fig12_HTML.jpg](img/A436976_1_En_11_Fig12_HTML.jpg)

图 11-12. 从文件创建 ConfigMap

接下来，在副本控制器定义文件 `mysql.yaml` 中引用该 ConfigMap。

```
apiVersion: v1
kind: ReplicationController
metadata:
  labels:
    app: mysql-app
  name: mysql
spec:
  replicas: 3
  selector:
    app: mysql-app
  template:
    metadata:
      labels:
        app: mysql-app
    spec:
      containers:
      -
        env:
        -
          name: MYSQL_ROOT_PASSWORD
          valueFrom:
            configMapKeyRef:
              key: mysql.root.password
              name: mysql-config-2
        -
          name: MYSQL_ALLOW_EMPTY_PASSWORD
          valueFrom:
            configMapKeyRef:
              key: mysql.allow.empty.password
              name: mysql-config-2
        image: mysql
        name: mysql
        ports:
        -
          containerPort: 3306
```

`mysql.yaml` 定义文件在 `vi` 编辑器中如图 11-13 所示。

![A436976_1_En_11_Fig13_HTML.jpg](img/A436976_1_En_11_Fig13_HTML.jpg)

图 11-13. 引用 ConfigMap

根据定义文件创建一个副本控制器：

```
./kubectl create -f mysql.yaml
```

列出 RC 和 Pod：

```
./kubectl get rc
./kubectl get pods
```

如图 11-14 所示，RC 和 Pod 已被创建并列出。

![A436976_1_En_11_Fig14_HTML.jpg](img/A436976_1_En_11_Fig14_HTML.jpg)

图 11-14. 创建副本控制器并列出 Pod

描述一个 Pod，其中应包含带有数据的 ConfigMap `mysql-config-2`，如图 11-15 所示。

![A436976_1_En_11_Fig15_HTML.jpg](img/A436976_1_En_11_Fig15_HTML.jpg)

图 11-15. Pod 描述包含引用 ConfigMap 的环境变量值

### 从字面值创建 ConfigMap

在本节中，我们将使用命令行中通过 `--from-literal` 选项指定的字面键值对来创建并引用 ConfigMap。例如，创建一个名为 `hello-config` 的 ConfigMap，包含两个键值对：`message1=hello` 和 `message2=kubernetes`。

```
kubectl create configmap hello-config --from-literal=message1=hello --from-literal=message2=kubernetes
```

如图 11-16 所示，创建了一个包含两个键值对的 ConfigMap `hello-config`。通过 `describe configmap` 命令可以列出键值对。

![A436976_1_En_11_Fig16_HTML.jpg](img/A436976_1_En_11_Fig16_HTML.jpg)

图 11-16. 从字面值创建 ConfigMap

创建一个 Pod 定义文件 `hello-world.yaml` 来引用 ConfigMap `hello-world`。该 Pod 基于 Ubuntu Docker 镜像，并运行 `/bin/echo` 命令，将 ConfigMap 中的两个配置属性作为参数。

```
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: helloApp
  name: hello-world
spec:
  containers:
  -
    args:
    - " $(MESSAGE1)"
    - " $(MESSAGE2)"
    command:
    - /bin/echo
    env:
    -
      name: MESSAGE1
      valueFrom:
        configMapKeyRef:
          key: message1
          name: hello-config
    -
      name: MESSAGE2
      valueFrom:
        configMapKeyRef:
          key: message2
          name: hello-config
    image: ubuntu
    name: hello
```

Pod 定义文件 `hello.yaml` 在 `vi` 编辑器中如图 11-17 所示。

![A436976_1_En_11_Fig17_HTML.jpg](img/A436976_1_En_11_Fig17_HTML.jpg)

图 11-17. 引用 ConfigMap 的 Pod 定义文件

列出 ConfigMap `hello-world`。该 ConfigMap 包含两个数据键值对。根据定义文件创建一个 Pod：

```
./kubectl create –f hello-world.yaml
```

列出 Pod：

```
./kubectl get pods
```

如图 11-18 所示，`hello-world` Pod 的状态为 `Completed`（已完成）。

![A436976_1_En_11_Fig18_HTML.jpg](img/A436976_1_En_11_Fig18_HTML.jpg)

图 11-18. 创建引用 ConfigMap 的 Pod

列出该 Pod 生成的日志：

```
./kubectl logs hello-world
```

由两个键值对生成的消息应如图 11-19 所示输出。

![A436976_1_En_11_Fig19_HTML.jpg](img/A436976_1_En_11_Fig19_HTML.jpg)

图 11-19. Pod 日志包含使用 ConfigMap 生成的消息

### 在卷中引用 ConfigMap

在本节中，我们将创建一个 ConfigMap 来存储证书键值对，并在卷中引用该 ConfigMap。创建一个 ConfigMap 的定义文件 `cert.yaml`，用于指定证书。

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-cert
data:
  cert.pem: |-
    -----BEGIN CERTIFICATE-----
    abc
    -----END CERTIFICATE-----
  privkey.pem: |-
    -----BEGIN PRIVATE KEY-----
    abc
    -----END PRIVATE KEY-----
```

ConfigMap 定义文件在 `vi` 编辑器中如图 11-20 所示。

![A436976_1_En_11_Fig20_HTML.jpg](img/A436976_1_En_11_Fig20_HTML.jpg)

图 11-20. 用于存储证书键值对的 ConfigMap

根据定义文件创建一个 ConfigMap，如图 11-21 所示。

![A436976_1_En_11_Fig21_HTML.jpg](img/A436976_1_En_11_Fig21_HTML.jpg)

图 11-21. 创建并列出存储键值对的 ConfigMap

```
./kubectl create -f cert.yaml
```

如图 11-21 所示，描述该 ConfigMap 以列出两个键值对。

接下来，在一个 Pod 中引用该 ConfigMap。从 `nginx-cert` ConfigMap 创建一个 ConfigMap 类型的卷。将该卷挂载到 Pod 内的某个目录 `cert`（例如 `/etc/config/`），以便从中检索证书。

```
apiVersion: v1
kind: Pod
metadata:
  name: configmap-volume
spec:
  containers:
  -
    image: nginx
    name: nginx
    volumeMounts:
    -
      mountPath: /etc/config/cert
      name: config-volume
      readOnly: true
  volumes:
  -
    configMap:
      name: nginx-cert
    name: config-volume
```

Pod 定义文件在 `vi` 编辑器中如图 11-22 所示。

![A436976_1_En_11_Fig22_HTML.jpg](img/A436976_1_En_11_Fig22_HTML.jpg)

图 11-22. 在卷挂载中引用 ConfigMap 的 Pod

根据定义文件创建一个 Pod，并列出 Pod，如图 11-23 所示。

![A436976_1_En_11_Fig23_HTML.jpg](img/A436976_1_En_11_Fig23_HTML.jpg)

图 11-23. 创建并列出 Pod

描述该 Pod，以列出 ConfigMap 类型的卷，如图 11-24 所示。

![A436976_1_En_11_Fig24_HTML.jpg](img/A436976_1_En_11_Fig24_HTML.jpg)

图 11-24. Pod 描述列出了 ConfigMap 类型的卷

### 本章小结

本章介绍了 ConfigMap，它是配置属性的映射，可用于 Pod、副本控制器等 Kubernetes 对象定义中，也可用于设置环境变量和命令参数。随后，我们讨论了从目录、文件和字面值创建 ConfigMap，并最终引用了这些 ConfigMap。下一章将讨论设置资源配额。