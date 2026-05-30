# 移除 Python 容器

您可以使用 `docker rm` 命令移除 Python 容器。在执行移除命令前，需要先停止容器。我们先看看在不停止容器的情况下尝试移除会发生什么。

```
sudo docker rm tender_kowalevski
```

![image](img/00077.jpeg)

如图所示，它会显示一条提示停止容器的错误信息。这很有用，因为它可以避免意外删除容器。

现在我们将停止容器，并使用以下命令尝试移除它。

```
sudo docker stop tender_kowalevski
```

```
sudo docker rm tender_kowalevski
```

![image](img/00078.jpeg)

Python 容器现已移除。容器一旦被移除，就无法重启。您只能通过镜像重新创建容器。

如果您想在不停止容器的情况下移除它，可以在 `docker rm` 命令中使用强制标志 `-f`。但不建议强制移除容器。

```
docker rm -f tender_kowalevski
```

![image](img/00079.jpeg)

如果您想要停止并移除 Docker 主机上的所有容器，可以在 Linux 系统中使用以下命令。

```
docker stop $(docker ps -a -q)
```

```
docker rm $(docker ps -a -q)
```

![image](img/00080.jpeg)

在本章中，我们学习了以下内容：

1.  如何以交互模式和守护模式创建容器。

2.  如何创建 Python Flask 应用程序容器。

3.  如何获取关于 Python 容器的信息，如日志、网络设置等。

4.  如何停止、启动和移除容器。