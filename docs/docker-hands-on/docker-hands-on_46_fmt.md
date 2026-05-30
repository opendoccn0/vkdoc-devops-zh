# CoreOS 架构

在本节中，我们将学习`CoreOS`架构中的各个组件。

## Etcd

`Etcd`是一个像`Consul`和`ZooKeeper`一样的分布式配置存储。`Etcd`运行在集群中的所有主机上。当集群启动时，其中一个`etcd`实例会成为主节点，并与其它主机共享日志；如果主节点宕机，另一个正常运行的`etcd`实例将成为主节点。所有在`CoreOS`集群中运行的应用程序都可以写入`etcd`。这使得应用程序能够在分布式环境中发现它所需的服务。关于服务的信息由`etcd`全局分发，因此应用程序可以连接到`etcd`接口并查询所需的服务。集群管理工具（如`Kubernetes`）也使用`etcd`进行服务发现和集群协调。

## Systemd

`Systemd`是系统管理守护进程。它不仅仅用于管理服务，还可以用于运行计划任务。以下是`systemd`的特性：

1.  它能够非常快速地启动系统。

2.  它的日志系统称为`journal`，具有诸如`JSON`导出和索引等优秀功能。

## Fleet

`Fleet`工作在`systemd`之上，它为集群调度任务。假设你想在集群上运行三个`Web`容器实例，`fleet`无需太多配置即可在集群中启动这些实例。

你可以将`fleet`视为`CoreOS`的集群管理工具。你还可以定义条件，例如任何主机都不应运行相同的`Web`容器实例，而应将其分发到不同的主机上。

`fleet`的另一个重要特性是，当运行服务的主机发生故障时，`fleet`会自动将该服务重新调度到集群中的另一台机器上。

## Units

一个`Unit`是一个`systemd`文件及其引用的单元文件。一旦这些单元文件被推送到集群，它们将变得不可变。对于已推送的单元文件的任何修改，只能通过删除并重新提交该单元文件到集群来完成。

## Fleetd

每个`fleet`集群上都会运行一个`fleetd`守护进程。每个守护进程都关联着引擎（engine）和代理（agent）角色。引擎负责在集群中调度单元。引擎使用最少负载调度算法来决定将单元部署到哪个主机。代理负责在主机上执行单元，并将单元的状态报告给`etcd`。

## 单元文件

在集群中启动容器之前，我们应该了解单元文件。单元文件是`fleet`的基本单元，用于描述服务以及管理服务的命令。一个典型的单元文件如下所示。

```
[Unit]
Description=Hello World
After=Docker.service
Requires=Docker.service

[Service]
EnvironmentFile=/etc/environment
ExecStartPre=/usr/bin/etcdctl set /test/%m ${COREOS_PUBLIC_IPV4}
ExecStart=/usr/bin/Docker run --name test --rm busybox /bin/sh -c "while true; do echo Hello World; sleep 1; done"
ExecStop=/usr/bin/etcdctl rm /test/%m
ExecStop=/usr/bin/Docker kill test
```

我们来分解一下这个单元文件，看看每个部分具体是什么意思。

### Unit

```
[Unit]
Description=Hello World
After=Docker.service
Requires=Docker.service
```

1.  单元头部（`[Unit]`）保存了关于该单元及其依赖关系的通用信息。

2.  `Description`可以是任何用户定义的描述。

3.  `After=Docker.service`告知`systemd`在`Docker.service`之后启动此单元。

4.  `Requires=Docker.service`告知系统此单元的正常运行需要`Docker.service`。

### Service

```
[Service]
EnvironmentFile=/etc/environment
ExecStartPre=/usr/bin/etcdctl set /test/%m ${COREOS_PUBLIC_IPV4}
ExecStart=/usr/bin/Docker run --name test --rm busybox /bin/sh -c "while true; do echo Hello World; sleep 1; done"
ExecStop=/usr/bin/etcdctl rm /test/%m
ExecStop=/usr/bin/Docker kill test
```

服务头部（`[Service]`）与启动和停止命令相关联。下面解释服务头部中使用的参数。

- `EnvironmentFile=/etc/environment` – 用于为单元文件暴露环境变量。

- `ExecStartPre` – 在服务启动前运行，用于在`etcd`中创建一个键。

- `ExecStart` – 启动实际的服务。在我们的例子中，我们将启动一个运行无限循环`echo`命令的`busybox`容器。

- `ExecStop` – 停止其参数中指定的操作。

到目前为止，我们已经了解了`CoreOS`的特性和组件。

在下一节中，你将学习如何将`Docker`容器部署到`CoreOS`集群上。