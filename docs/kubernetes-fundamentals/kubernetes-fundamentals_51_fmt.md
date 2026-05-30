# Kubernetes 中的卷是什么，为什么需要它？

在任何计算系统或软件中，存储文件都是一个常见需求，Kubernetes 也不例外。在 Kubernetes 中，应用程序运行在容器内，因此我们可以在容器中创建磁盘文件，但容器和 Pod 都是临时性的。这带来一个挑战：如果容器或 Pod 重启，容器内创建的所有文件都会丢失。另一个主要挑战是如何在容器之间共享存储在文件中的数据。Kubernetes 卷正是解决这两个挑战的方案。

在 Kubernetes 中，你可以将数据和文件存储在卷上。卷类似于计算机上的目录。就像你访问计算机上的目录来存储数据和文件一样，容器使用 Kubernetes 卷来存储数据和文件。使用 Kubernetes 卷，你可以存储那些在 Pod 和容器生命周期结束后仍能持久保留的数据和文件。

## 一个 Pod 可以拥有多个卷吗？

可以，一个 Pod 可以拥有多个卷。

## 卷是挂载到 Pod 还是容器上？

卷的类型有多种，但无论哪种类型，卷总是挂载到 Pod 而非容器上。卷允许 Pod 内的容器共享数据。

## 如何声明一个卷？

卷在 Pod 模板中声明。你可以使用 Pod 模板的`.spec.volumes`字段来指定卷，并使用`.spec.containers[*].volumeMounts`字段来指定该卷的挂载位置。清单 7-1 展示了一个指定卷配置的 Pod 示例。

```
[...]
spec:
containers:
- name: ha-volume-c-1
image: nginx:1.10.1
volumeMounts:
- mountPath: /var
name: ha-volume-v1
volumes:
- name: ha-volume-v1
emptyDir: {}
[...]
清单 7-1
Pod 模板中的卷配置
```

## 可以将一个卷挂载到另一个卷之上吗？

不可以，你不能将一个卷挂载到另一个卷之上。

## Kubernetes 卷有哪些不同的分类？

Kubernetes 中的卷分为两类：临时卷和持久卷。每个类别都包含不同类型的卷。所有类型的临时卷都是非持久性的，所有类型的持久卷都是持久性的。持久卷通过不同的插件来实现。图 7-1 展示了不同类别的卷及其类型。

![Kubernetes 卷类型](img/606829_1_En_7_Fig1_HTML.jpg)

一张 Kubernetes 卷类型的图表。它分为临时卷和持久卷。临时卷分为 5 种类型：`emptyDir`、`downwardAPI` 等。持久卷分为 7 种类型。

图 7-1

Kubernetes 卷类型