# 三、使用自定义命令和环境变量

Kubernetes 编排 Docker 容器，Docker 映像的运行指令在`Dockerfile`中指定。`ENTRYPOINT`指令指定要运行的命令，而`CMD`指令指定了`ENTRYPOINT`命令的默认参数。Kubernetes 提供了两个字段，`"Command"`和`"Args"`，为 Pod 定义中的容器映像指定，以覆盖默认设置`ENTRYPOINT`和`CMD`。我们将在本章中讨论这些字段。我们还将讨论在 Pod 定义的容器映射中使用环境变量和`"env"`字段映射。

本章包括以下几节。

*   设置环境

*   入口点和 CMD 指令

*   Pod 定义中的命令和参数字段

*   环境变量

*   使用 Docker 映像中的默认入口点和 CMD

*   覆盖 Docker 映像中的入口点和 CMD

*   在命令映射中指定可执行文件和参数

*   指定 Args 映射中的可执行文件和参数

## 设置环境

本章使用了以下软件。

*   -Docker 引擎(最新版本)

*   -Kubernetes(1.01 版)

*   -Kubernetes(1.01 版)

按照第一章所述安装 Docker 引擎、Kubernetes 和 Kubectl。使用以下命令启动 Docker 引擎并验证其状态。

```
sudo service docker start
sudo service docker status
```

图 3-1 所示的输出表明 Docker 正在运行。

![A418863_1_En_3_Fig1_HTML.gif](img/A418863_1_En_3_Fig1_HTML.gif)

图 3-1。

Starting Docker and Verifying Its Status

## 入口点和 CMD 指令

Docker 映像的`Dockerfile`中的`ENTRYPOINT`指定映像运行时要运行的命令。`ENTRYPOINT`有两种形式，在表 3-1 中讨论。一只`Dockerfile`可能只有一只`ENTRYPOINT`。如果指定了多个`ENTRYPOINT`，则运行最后一个`ENTRYPOINT`条目。

表 3-1。

ENTRYPOINT Forms

| 形式 | 描述 | 格式 |
| --- | --- | --- |
| 执行表单 | 使用指定的参数运行可执行文件。如果不使用环境变量替换，exec 形式是首选形式。但是如果使用环境变量替换，就必须使用外壳形式。exec 表单不执行任何环境变量替换。 | `ENTRYPOINT ["可执行"、" param1 "、" param2"]` |
| 外壳形式 | 在 shell 中运行命令，并防止任何 CMD 或 run 命令行参数与 ENTRYPOINT 一起使用。shell 形式使用/bin/sh -c 启动 shell，即使没有显式调用 shell。 | `ENTRYPOINT 命令 param1 param2` |

`CMD`指令指定 exec 格式的`ENTRYPOINT`命令的参数。`CMD`有三种形式，如表 3-2 所述。一个 Dockerfile 可能只有一个`CMD`条目。如果指定了多个`CMD`，则运行最后一个`CMD`条目。`CMD`指令可以包括可执行程序。

表 3-2。

CMD Forms

| 形式 | 描述 | 格式 |
| --- | --- | --- |
| 执行表单 | exec 表单以 JSON 数组格式指定要调用的命令和命令参数。exec 表单不执行环境变量替换。如果要执行环境变量替换，请使用 shell 形式或在 exec 形式中显式调用 shell。在 JSONs 数组格式中，必须用双引号""将名称括起来。 | `CMD ["可执行文件"、"param1"、"param2"]` |
| 入口点的默认参数 | 指定 ENTRYPOINT 命令的默认参数。必须指定入口点和 CMD。必须使用 JSON 数组格式指定 ENTRYPOINT 和 CMD。在 JSONs 数组格式中，必须用双引号""将名称括起来。 | `CMD ["param1"，"param2"]` |
| 外壳形式 | 使用参数调用 shell 来调用指定的命令。该命令作为/bin/sh–c 的子命令调用。 | `CMD 命令 param1 param2` |

如果向`docker run`命令提供命令行参数，这些参数会覆盖`CMD`指令中的默认参数。`ENTRYPOINT`指令也可以与帮助脚本结合使用。接下来，我们将讨论两个字段，“command”和“args ”,它们可以分别用于覆盖`Dockerfile`中的`ENTRYPOINT`和`CMD`指令。

## Pod 定义中的命令和参数字段

Kubernetes 可以覆盖 Dockerfile 文件中指定的`ENTRYPOINT`(命令)和`CMD`(参数)指令。Pod 定义文件中的两个字段映射可用于覆盖`ENTRYPOINT`和`CMD`指令。这些字段是“Command”和“Args”，它们分别覆盖 Dockerfile 的“ENTRYPOINT”和“CMD”指令。基于指定了这些指令和字段中的哪一个，覆盖适用。表 3-3 中讨论了一些超越的例子。

表 3-3。

Examples of Overriding ENTRYPOINT and CMD with Command and Args

|   | ENTRYPOINT(入口点) | 煤矿管理局 | 命令 | 一个参数名 | 二手的 |
| --- | --- | --- | --- | --- | --- |
| 示例 1 | 是 | 是 | 是 | 是 | Pod 定义文件中的命令和参数字段映射会覆盖 Dockerfile 中的 ENTRYPOINT 和 CMD 指令。 |
| 例 2 | 是 | 是 | 不 | 不 | 使用 Dockerfile ENTRYPOINT 命令和 CMD 参数。 |
| 例 3 | 是 | 是 | 是 | 不 | 只使用命令中的命令，忽略 Dockerfile ENTRYPOINT 和 CMD 指令。 |
| 例 4 | 是 | 是 | 不 | 是 | 入口点中指定的 Docker 映像命令与 Pod 定义的 args 中指定的 Args 一起使用。Dockerfile 的 CMD 中的参数被忽略。 |
| 例 5 | 不 | 是 | 不 | 不 | 运行 CMD 指令中的命令和参数。 |
| 例 6 | 不 | 是 | 是 | 是 | 使用 Pod 定义文件中的命令和参数字段映射。Dockerfile 中的 CMD 指令被覆盖。 |
| 例 7 | 不 | 是 | 不 | 是 | 使用 Pod 定义文件中的 Args 字段映射。Dockerfile 中的 CMD 指令被覆盖。 |
| 例 8 | 不 | 是 | 是 | 不 | 使用命令映射中的命令，忽略 Dockerfile CMD 指令。 |

## 环境变量

Pod 的模式具有指定环境变量的规定。环境变量被指定为“名称”和“值”字段映射，作为容器定义的“`env`”映射中的一个集合。指定环境变量的格式如下。

```
spec:
  containers:
    -
    image: "image name"
    name: "container name "
    env:
      -
        name: "env variable 1"
        value: " env variable 1 value"
      -
        name: "env variable 2"
        value: " env variable 2 value"
```

当 Docker 映像由 Kubernetes 运行时，使用`–e`将环境变量添加到`docker run`命令中。如果使用 shell 来运行 Docker image 命令，则使用环境变量替换也可以在“command”和“args”映射中使用环境变量。如果使用了以下一个或多个选项，将调用 shell:

*   -使用入口点或 CMD 的外壳形式

*   -外壳在 ENTRYPOINT 或 CMD 指令中显式调用

在接下来的部分中，我们将使用“Ubuntu”Docker 镜像来演示如何覆盖默认的`ENTRYPOINT`命令和默认的`CMD`参数。我们将从使用默认的`ENTRYPOINT`和`CMD`指令开始。

## 使用 Docker 映像中的默认入口点和 CMD

Ubuntu 镜像的`Dockerfile`不提供`ENTRYPOINT`指令，但是`CMD`指令被设置为`CMD ["/bin/bash"]`。在本节的示例中，我们将创建一个不覆盖 Docker 映像中的`ENTRYPOINT`或`CMD`指令的 Pod 定义。如下创建一个 Pod 定义文件，映像为“ubuntu ”,并设置一些环境变量。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "hello-world"
  labels:
    app: "helloApp"
spec:
  restartPolicy: Never
  containers:
    -
      image: "ubuntu"
      name: "hello"
      ports:
  containerPort: 8020
      env:
        -
          name: "MESSAGE1"
          value: "hello"
        -
          name: "MESSAGE2"
          value: "kubernetes"
```

可以在 vi 编辑器中创建`env.yaml`文件，并用`:wq`命令保存，如图 3-2 所示。

![A418863_1_En_3_Fig2_HTML.gif](img/A418863_1_En_3_Fig2_HTML.gif)

图 3-2。

A Pod definition file env.yaml to demonstrate Environment Variables

运行以下命令，从定义文件`env.yaml`创建一个 Pod。

```bash
kubectl create –f env.yaml
```

`hello-world` pod 被创建，如图 3-3 所示。运行以下命令列出窗格。

![A418863_1_En_3_Fig3_HTML.gif](img/A418863_1_En_3_Fig3_HTML.gif)

图 3-3。

Creating and listing a Pod

```bash
kubectl get pods
```

`hello-world` pod 被创建，但创建的 Docker 容器被列为“正在创建”，如图 3-3 所示。

当 Docker 容器被创建时,`STATUS`列值转变为“运行中”,`READY`列值变为 1/1，这表示 Pod 中的 1 个容器中的 1 个准备好了，这在图 3-4 中没有示出，因为此后`READY`状态迅速转变为 0/1。Pod 命令/参数运行后，Pod 终止，`STATUS`变为`ExitCode:0`，如图 3-4 所示。

![A418863_1_En_3_Fig4_HTML.gif](img/A418863_1_En_3_Fig4_HTML.gif)

图 3-4。

After the Command/Args have run, a Pod terminates and the Pod’s Status becomes ExitCode:0

运行以下命令列出 Pod 的输出。

```bash
kubectl logs hello-world
```

由于“Ubuntu”Docker 镜像中的默认`CMD ["/bin/bash"]`只是使用`/bin/bash,`对 bash shell 的调用，所以不会产生任何输出，如图 3-5 所示。

![A418863_1_En_3_Fig5_HTML.gif](img/A418863_1_En_3_Fig5_HTML.gif)

图 3-5。

No output generated with Default CMD [“/bin/bash”] in “ubuntu” Docker Image

## 覆盖入口点和 CMD

在第二个例子中，我们将使用 Pod 定义文件中的`Command`和`Args`映射来覆盖`Dockerfile`中的`ENTRYPOINT`和`CMD`。结合使用`ENTRYPOINT`和 CMD 将有助于我们为映像指定默认的可执行文件，并且它还将为该可执行文件提供默认的参数。环境变量替换用于带有`$(VARIABLE_NAME)`语法的`MESSAGE1`和`MESSAGE2`环境变量。

```yaml
command: ["/bin/echo"]
args: [" $(MESSAGE1)", " $(MESSAGE2)"]
```

列出`env.yaml` Pod 定义文件:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "hello-world"
  labels:
    app: "helloApp"
spec:
  restartPolicy: Never
  containers:
    -
      image: "ubuntu"
      name: "hello"
      ports:
          -
          containerPort: 8020
      env:
        -
          name: "MESSAGE1"
          value: "hello"
        -
          name: "MESSAGE2"
          value: "kubernetes"
      command: ["/bin/echo"]
      args: [" $(MESSAGE1)", " $(MESSAGE2)"]
```

可以在 vi 编辑器中打开和修改`env.yaml`文件，并使用`:wq`命令保存，如图 3-6 所示。

![A418863_1_En_3_Fig6_HTML.gif](img/A418863_1_En_3_Fig6_HTML.gif)

图 3-6。

Modifying env.yaml in a vi Editor

首先，我们需要用下面的命令删除第一个例子中创建的`hello-world` pod。

```bash
kubectl delete pod hello-world
```

`hello-world` pod 被删除，如图 3-7 所示。

![A418863_1_En_3_Fig7_HTML.gif](img/A418863_1_En_3_Fig7_HTML.gif)

图 3-7。

Deleting the hello-world Pod

运行`kubectl create`命令，从定义文件`env.yaml`创建一个 Pod。

```bash
kubectl create –f env.yaml
```

`hello-world` Pod 被创建，如图 3-8 所示。

![A418863_1_En_3_Fig8_HTML.gif](img/A418863_1_En_3_Fig8_HTML.gif)

图 3-8。

Creating the hello-world Pod from definition file env.yaml

运行`kubectl get`命令列出窗格。

```bash
kubectl get pods
```

`hello-world`吊舱被列出，如图 3-9 所示。如图 3-9 所示，Pod 从“运行”的`STATUS`快速转换到`ExitCode:0`。

![A418863_1_En_3_Fig9_HTML.gif](img/A418863_1_En_3_Fig9_HTML.gif)

图 3-9。

Listing the Pods with transitioning STATUS value

运行以下命令列出 Pod 的输出。

```bash
kubectl logs hello-world
```

使用替换从环境变量`MESSAGE1`和`MESSAGE2`创建的消息如图 3-10 所示。

![A418863_1_En_3_Fig10_HTML.gif](img/A418863_1_En_3_Fig10_HTML.gif)

图 3-10。

Outputting Message Generated from Environment Variables using Value Substitution

## 在命令映射中指定可执行文件和参数

在第三个示例中，指定可执行文件和参数都在 Pod 定义文件的命令映射中指定。环境变量替换用于`MESSAGE1`和`MESSAGE2`环境变量。如果使用了环境变量语法`$(VARIABLE_NAME)`，就不需要显式地调用/启动 shell，这正是我们所使用的。

```yaml
command: ["/bin/echo", " $(MESSAGE1)", " $(MESSAGE2)"]
```

列出`env.yaml` Pod 定义文件:

```
apiVersion: v1
kind: Pod
metadata:
  name: "hello-world"
  labels:
    app: "helloApp"
spec:
  restartPolicy: Never
  containers:
    -
      image: "ubuntu"
      name: "hello"
      ports:
          -
          containerPort: 8020
      env:
        -
          name: "MESSAGE1"
          value: "hello"
        -
          name: "MESSAGE2"
          value: "kubernetes"
      command: ["/bin/echo", " $(MESSAGE1)", " $(MESSAGE2)"]
```

可以在 `vi` 编辑器中打开和修改 `env.yaml` 文件，并使用 `:wq` 命令保存，如图 3-11 所示。

![A418863_1_En_3_Fig11_HTML.gif](img/A418863_1_En_3_Fig11_HTML.gif)

图 3-11。

The Command mapping with both the Command Executable and the Parameters

运行 `kubectl create` 命令，从定义文件 `env.yaml` 创建一个 Pod。

```
kubectl create –f env.yaml
```

`hello-world` pod 被创建，如图 3-12 所示。运行 `kubectl get` 命令列出 pod。

![A418863_1_En_3_Fig12_HTML.gif](img/A418863_1_En_3_Fig12_HTML.gif)

图 3-12。

Creating and Listing the Pod with Definition file from Figure 3-11

```
kubectl get pods
```

如图 3-12 所示，`hello-world` pod 被列出，尽管最初 Pod `STATUS` 未被列为“运行中”。Pod 快速转换到 1/1 的 `READY` 值，然后是 0/1。图 3-12 中未显示 1/1 就绪值，因为它快速转换到 0/1。命令运行后，Pod 终止，`STATUS` 变为 `ExitCode:0`，如图 3-12 所示。

随后调用以下命令列出 Pod 生成的输出。

```
kubectl get logs
```

环境变量 `MESSAGE1` 和 `MESSAGE2` 创建的消息被列出，如图 3-13 所示。

![A418863_1_En_3_Fig13_HTML.gif](img/A418863_1_En_3_Fig13_HTML.gif)

图 3-13。

Message output by Pod created in Figure 3-12

## 指定 Args 映射中的可执行文件和参数

在第四个例子中，指定可执行文件和 Pod 定义文件中的 `Args` 映射中的参数，作为覆盖 `Dockerfile` 中的 `CMD` 指令的结果。环境变量替换用于环境变量语法为 `$(VARIABLE_NAME)` 的 `MESSAGE1` 和 `MESSAGE2` 环境变量。

```
args: ["/bin/echo", " $(MESSAGE1)", " $(MESSAGE2)"]
```

列出 `env.yaml` Pod 定义文件:

```
apiVersion: v1
kind: Pod
metadata:
  name: "hello-world"
  labels:
    app: "helloApp"
spec:
  restartPolicy: Never
  containers:
    -
      image: "ubuntu"
      name: "hello"
      ports:
          -
          containerPort: 8020
      env:
        -
          name: "MESSAGE1"
          value: "hello"
        -
          name: "MESSAGE2"
          value: "kubernetes"
      args: ["/bin/echo", " $(MESSAGE1)", " $(MESSAGE2)"]
```

可以在 `vi` 编辑器中打开和修改 `env.yaml` 文件，并使用 `:wq` 命令保存，如图 3-14 所示。

![A418863_1_En_3_Fig14_HTML.gif](img/A418863_1_En_3_Fig14_HTML.gif)

图 3-14。

The args Mapping in the Pod definition file specifies both the Command Executable and the Parameters

必须删除前一示例中创建的 `hello-world` Pod，否则在运行 `kubectl create` 命令时会产生如图 3-15 所示的错误。

![A418863_1_En_3_Fig15_HTML.gif](img/A418863_1_En_3_Fig15_HTML.gif)

图 3-15。

Error Generated if hello-world Pod already exists

运行 `kubectl create` 命令，从定义文件 `env.yaml` 创建一个 Pod。

```
kubectl create –f env.yaml
```

该命令的输出如图 3-16 所示。

![A418863_1_En_3_Fig16_HTML.gif](img/A418863_1_En_3_Fig16_HTML.gif)

图 3-16。

Creating a Pod from definition file in Figure 3-14

`hello-world` pod 被创建，如图 3-17 所示。运行 `kubectl get` 命令列出 pod。

![A418863_1_En_3_Fig17_HTML.gif](img/A418863_1_En_3_Fig17_HTML.gif)

图 3-17。

The Pod terminates and its Status transitions to ExitCode:0 after the command has run

```
kubectl get pods
```

`hello-world` 吊舱被列出，如图 3-17 所示。Pod 快速转换到就绪值 1/1，然后是 0/1。图 3-17 中未显示 1/1 就绪值，因为它快速过渡到 0/1。命令运行后，Pod 终止，状态变为 `ExitCode:0`，如图 3-17 所示。

随后调用以下命令列出 Pod 生成的输出。

```
kubectl get logs
```

用 `MESSAGE1` 和 `MESSAGE2` 的环境变量替换创建的消息被列出，如图 3-18 所示。

![A418863_1_En_3_Fig18_HTML.gif](img/A418863_1_En_3_Fig18_HTML.gif)

图 3-18。

Outputting the Message Generated by Pod

## 摘要

在本章中，我们讨论了 Docker 映像 `Dockerfile` 中的 `ENTRYPOINT` 和 `CMD` 指令:当映像在 Kubernetes Pod 中运行时，这些指令用于运行带有默认参数的默认命令。我们还讨论了 Pod 定义文件中的 `Command` 和 `Args` 映射，它们可以用来覆盖 `ENTRYPOINT` 和 `CMD` 指令。我们讨论了用 Pod 定义文件中的“command”和“args”字段映射覆盖“Ubuntu”Docker 映像的默认指令的各种例子。我们还演示了在 Pod 定义文件中使用环境变量。在下一章，我们将讨论在 Kubernetes 中使用 MySQL 数据库。