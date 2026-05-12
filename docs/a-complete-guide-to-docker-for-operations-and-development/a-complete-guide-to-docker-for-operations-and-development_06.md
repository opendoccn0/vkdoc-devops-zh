# 5. 存储与卷

在本章中，你将学习为有状态的 Docker 容器和 Kubernetes`Pod`创建存储以及挂载卷的相关知识。对于 Docker 容器，有两种类型的卷：持久卷和临时卷。此外，还有一种数据卷。而且，在将容器提交为镜像时，将数据保存在卷上和使用文件系统之间存在着关键区别。

因此，本章将涵盖以下主题：

*   如何为有状态容器创建持久卷，以及如何删除包含该卷的容器
*   容器之间共享的临时卷
*   数据卷
*   文件系统 vs. 卷
*   Kubernetes 卷

## 持久卷

你可以通过将选项`-v`或`--volume`添加到`docker run`命令中，轻松地为任何容器创建一个卷，如 5-1 所示。此外，你也可以通过在`Dockerfile`和`docker-compose` YAML 文件中添加`VOLUME`指令来挂载任何需要的卷。另一种方式是使用`services`定义卷。在本节中，我们将演示前两种方法：在`docker run`子命令中使用`-v`选项，以及使用`Dockerfile`。

在 5-1 中，我们尝试了第一种方法，使用`-v`选项。当从`ubuntu`镜像创建容器时，Docker 守护进程会自动为我们创建卷。在此示例中，我们将容器命名为`test`，以便于我们跟踪，而不是使用容器 ID。不过，你也可以互换使用容器名称和 ID。

为了验证卷是否已创建，我们使用`docker inspect --format='{{.Config.Volumes}}' <container name or ID>`命令，将会显示卷名称。要获取卷 ID，我们使用`docker inspect --format='{{.Mounts}}' <container name or ID>`命令。将显示容器卷的所有信息，包括主机和容器内部的路径，以及其读/写标志是否等于`true`。

从主机上，我们可以使用`docker volume ls`命令获取已创建的卷，卷 ID 将显示在列表中。最后一步是使用`docker rm -v <container name or ID>`命令删除包含卷的容器。再次使用`docker volume ls`命令列出卷；如果没有其他容器在运行，列表将为空。

```
$ docker run -v /vol1 --name test ubuntu
$ docker inspect --format='{{.Config.Volumes}}' test
map[/vol1:{}]
$ docker inspect --format='{{.Mounts}}' test
[{volume 563e1ff87f6acc76911713ac15f5edf163d1d2206ef98a57a1dc2de3be44baed /mnt/sda1/var/lib/docker/volumes/563e1ff87f6acc76911713ac15f5edf163d1d2206ef98a57a1dc2de3be44baed/_data /vol1 local  true }]
$ docker volume ls
DRIVER              VOLUME NAME
local               563e1ff87f6acc76911713ac15f5edf163d1d2206ef98a57a1dc2de3be44baed
$ docker container ls -a
CONTAINER ID  IMAGE   COMMAND  CREATED        STATUS                PORTS  NAMES
e13ecdbcddf5  ubuntu  "bash"   2 minutes ago  Exited (0) About a minute ago         test
$ docker rm -v test
test
$ docker volume ls
DRIVER              VOLUME NAME
```
**代码清单 5-1**
在`docker run`子命令中使用`-v`选项

另一种方法是在`Dockerfile`中定义卷。在 5-2 中，我们编写一个`Dockerfile`来创建一个包含卷的镜像，并构建它。请记住将文件保存为`Dockerfile`，使用大写 D 且不带任何扩展名。然后，与之前的示例一样，我们使用`docker build`子命令和`-t`选项为此镜像创建一个容器并为其命名/标记。不要忘记`docker build`子命令末尾的`.`，它表示`Dockerfile`位于当前路径，而不是子目录中。

我们重复与之前示例完全相同的步骤，以验证容器内是否创建了卷。验证将同时使用`docker inspect`子命令和主机上的`docker volume ls`子命令。

同样，为了验证卷是否已创建，我们使用`docker inspect --format='{{.Config.Volumes}}' <container name or ID>`命令，将会显示卷名称。要获取卷 ID，我们使用`docker inspect --format='{{.Mounts}}' <container name or ID>`命令。将显示容器卷的所有信息，包括主机和容器内部的路径，以及其读/写标志是否等于`true`。



在宿主机上，我们可以通过 `docker volume ls` 查看已创建的卷，列表中会显示卷的 ID。最后一步是使用 `docker rm -v <容器名称或 ID>` 命令将卷随容器一同删除。再次使用 `docker volume ls` 列出卷时，如果没有其他容器在运行，列表将为空。

```
docker@dtr:~$ vi Dockerfile
docker@dtr:~$ cat Dockerfile
FROM ubuntu
VOLUME /vol1
docker@dtr:~$ docker build -t test_image .
Sending build context to Docker daemon  19.46kB
Step 1/2 : FROM ubuntu
---> ba6acccedd29
Step 2/2 : VOLUME /vol1
---> Running in db907f905682
Removing intermediate container db907f905682
---> ba87cee1213b
Successfully built ba87cee1213b
Successfully tagged test_image:latest
docker@dtr:~$ docker run -it --name test test_image
root@bd277de2e378:/# cd /vol1
root@bd277de2e378:/vol1# exit
exit
docker@dtr:~$ docker inspect --format='{{.Config.Volumes}}' test
map[/vol1:{}]
docker@dtr:~$ docker inspect --format='{{.Mounts}}' test
[{volume ec59f0aa60d1457c48a9046e1d9986c043e154c92ff20abb6d912de217eb7e74 /mnt/sda1/var/lib/docker/volumes/ec59f0aa60d1457c48a9046e1d9986c043e154c92ff20abb6d912de217eb7e74/_data /vol1 local  true }]
docker@dtr:~$ docker volume ls
DRIVER              VOLUME NAME
local               ec59f0aa60d1457c48a9046e1d9986c043e154c92ff20abb6d912de217eb7e74
docker@dtr:~$ docker rm -v test
test
docker@dtr:~$ docker volume ls
DRIVER              VOLUME NAME
docker@dtr:~$
Listing 5-2
使用 Dockerfile 在容器内创建卷
```

上述所有定义卷的方式都会挂载一个持久卷，因为数据是在容器与 Docker 宿主机之间共享的。因此，在使用 `docker rm` 子命令中的 `-v` 选项删除容器及其卷时，我们必须格外小心，除非我们确信不需要宿主机保留这些数据。然而，如果我们忘记这样做，并发现空间不足，可以使用 `docker volume prune` 命令来删除所有在容器被删除时未被移除的匿名卷。

## 临时卷

这种临时性存储类型出现在容器之间共享卷时。只要至少有一个容器在使用该卷，它就会持续存在。当所有使用该卷的容器退出后，该卷及其数据会一同消失。

要在容器之间共享卷，我们可以在 `docker run` 子命令中使用 `--volumes-from` 选项，如清单 5-3 所示。始终将卷视为共享文件夹，所有参与者都可以在其中更新和编辑内容。在此场景中，我们将创建一个带有卷的 `first` 容器，然后创建第二个容器，该容器使用 `--volumes-from` 共享 `first` 容器的卷。第三步是使用 `-v` 选项删除 `first` 容器。该容器将被删除，但由于 `second` 容器仍在使用，其卷会保留。只要还有容器在使用该卷，这个临时卷就会持续存在。第四步是从 `second` 容器内部检查该卷是否存在。第五步是创建共享该卷的 `third` 容器。第六步是删除 `second` 容器及其卷。第七步是从 `third` 容器和宿主机再次检查该卷是否存在。最后一步是删除最后一个 `third` 容器及其卷。最后一步是检查卷，我们会发现它已经消失得**无影无踪**！它之所以消失，是因为没有容器再使用它。

```
docker@dtr:~$ docker run -it -v /vol1 --name first ubuntu bash
root@8edef4d9cb32:/# date > /vol1/file1
root@8edef4d9cb32:/# cat /vol1/file1
Sat Mar  5 01:05:53 UTC 2022
root@8edef4d9cb32:/# exit
exit
docker@dtr:~$ docker run -it --volumes-from first --name second ubuntu bash
root@e455ff1b30bb:/# cat /vol1/file1
Thu Jan  6 20:17:13 UTC 2022
root@e455ff1b30bb:/# echo more_data > /vol1/file2
root@e455ff1b30bb:/# cd /vol1
root@e455ff1b30bb:/vol1# ls
file1  file2
root@e455ff1b30bb:/vol1# exit
exit
docker@dtr:~$ docker rm -v first
first
docker@dtr:~$ docker volume ls
DRIVER              VOLUME NAME
local               7666b9af989a706398f813496b287e9479539b8d663f25fb7340221161d96aa7
docker@dtr:~$ docker run -it --volumes-from second --name third ubuntu bash
root@0da0a4d76c41:/# cd /vol1
root@0da0a4d76c41:/vol1# ls
file1  file2
root@0da0a4d76c41:/vol1# exit
exit
docker@dtr:~$ docker rm -v second third
second
third
docker@dtr:~$ docker volume ls
DRIVER              VOLUME NAME
docker@dtr:~$
Listing 5-3
使用 --volumes-from 创建临时卷
```

## 纯数据卷

到目前为止，我们展示了在创建容器时定义卷的方法。然而，在实际应用中，卷的生存期是超出容器的。在本节中，我们将创建容器作用域之外的卷，并学习如何将它们挂载到容器中，如清单 5-4 所示。

在清单 5-4 中，我们首先使用 `docker volume create` 子命令将卷创建为独立对象。要像之前示例中那样列出所有卷，我们使用 `docker volume ls` 子命令。要获取该卷在宿主机上的路径，我们使用 `docker volume inspect` 子命令来检查卷。

要将卷挂载到容器，我们在 `docker run` 子命令中使用 `-v <宿主卷名称>:/<容器卷名称>` 选项。在容器内部，我们通过在容器内的文件中添加日期来编辑该卷。然后我们删除容器及其卷。然而，当我们使用 `docker volume ls` 检查宿主卷时，我们发现宿主卷及其数据仍然保存着。因此，这个数据卷 `vol` 的生存期超出了容器。要删除这个数据卷，我们使用 `docker volume rm` 子命令。为了验证卷已被删除，我们使用 `docker volume ls` 子命令。

```
docker@dtr:~$ docker volume create vol
vol
docker@dtr:~$ docker volume ls
DRIVER              VOLUME NAME
local               vol
docker@dtr:~$ docker inspect vol
[
{
"CreatedAt": "2022-01-06T23:09:41Z",
"Driver": "local",
"Labels": {},
"Mountpoint": "/mnt/sda1/var/lib/docker/volumes/vol/_data",
"Name": "vol",
"Options": {},
"Scope": "local"
}
]
docker@dtr:~$ docker run -it -v vol:/inside_container --name test ubuntu bash
root@1aa9c9357f50:/# date > /inside_container/file1
root@1aa9c9357f50:/# cat /inside_container/file1
Thu Jan  6 23:16:24 UTC 2022
root@1aa9c9357f50:/# exit
exit
docker@dtr:~$ docker rm -v test
test
docker@dtr:~$ sudo cat /mnt/sda1/var/lib/docker/volumes/vol/_data/file1
Thu Jan  6 23:16:24 UTC 2022
docker@dtr:~$ docker volume rm vol
vol
docker@dtr:~$ docker volume ls
DRIVER              VOLUME NAME
docker@dtr:~$
Listing 5-4
创建一个数据卷
```



## 文件系统 vs. 卷

将数据持久化混淆为卷中的数据而非镜像中刻录的文件是常见问题。让我们通过代码清单 5-5 和 5-6 中的示例来演示。

代码清单 5-5 将日期数据保存到了容器卷 `/vol1` 下的 `file1` 文件中。然而，在将容器提交为镜像后，`file1` 及其内容就消失了。假设我们想要在将镜像推送到仓库之前，将某些关键信息（而非日期数据）刻录进镜像。为此，需要将这些数据作为容器内的文件系统进行刻录，再提交为镜像，如代码清单 5-6 所示。

```
docker@dtr:~$ docker run -it -v /vol1 --name vol_container ubuntu bash
root@6c372a638dd9:/# date >/vol1/file1
root@6c372a638dd9:/# cd /vol1
root@6c372a638dd9:/vol1# ls
file1
root@6c372a638dd9:/vol1# cat file1
Thu Jan  6 15:57:23 UTC 2022
root@6c372a638dd9:/vol1# exit
exit
docker@dtr:~$ docker commit vol_container vol_image
sha256:a8b3116a15eaba61544f1ae335838497183016edb37b3f206c2e7ae4134c4d02
docker@dtr:~$ docker run -it vol_image
root@e98393f665d0:/# cd /vol1
root@e98393f665d0:/vol1# ls
root@e98393f665d0:/vol1# exit
exit
代码清单 5-5
编辑容器卷后提交镜像
```

再次强调，从容器提交镜像后，卷中的数据不会被保存。因此，我们必须使用文件系统来保存任何关键数据。如代码清单 5-6 所示，我们不再使用卷，而是创建一个名为 `new` 的新目录，然后将日期数据保存在 `new` 目录下的 `file1` 文件中。提交镜像后，当我们从这个 `file_image` 镜像运行一个容器时，会发现该文件及其内容存在，而不再是一个目录。

```
docker@dtr:~$ docker run -it --name file_container ubuntu bash
root@6cd663a24b33:/# mkdir new
root@6cd663a24b33:/# cd new
root@6cd663a24b33:/new# date > file1
root@6cd663a24b33:/new# ls
file1
root@6cd663a24b33:/new# cat file1
Thu Jan  6 16:00:07 UTC 2022
root@6cd663a24b33:/new# exit
exit
docker@dtr:~$ docker commit file_container file_image
sha256:c27561595c45d2a6b74c2ca8af5780504b543097f2aa539fda530bb38a10912e
docker@dtr:~$ docker run -it file_image
root@9acf66163a9f:/# cd new
root@9acf66163a9f:/new# ls
file1
root@9acf66163a9f:/new# cat file1
Thu Jan  6 16:00:07 UTC 2022
root@9acf66163a9f:/new# exit
exit
代码清单 5-6
编辑容器文件系统后提交镜像
```

经验法则：在构建期间切勿使用卷来存储任何数据，应使用文件系统以便将其刻录到镜像中。

## Kubernetes 中的存储

Kubernetes 中的存储定义分为几个阶段，如图 5-1 所示。第一阶段是将物理存储连接到集群并定义其驱动/插件。该插件称为供应器/容器存储接口 (CSI)，由存储磁盘的提供商提供。第二阶段是让 Kubernetes 集群感知这些存储磁盘。为此，你需要定义一个持久卷 (PV) YML 文件。第三阶段是使用这些卷。Pod 或 Deployment 通过发出一个工单来注册卷；我们通过创建一个名为持久卷申领 (PVC) 的新对象来实现这一点。我们同样通过编写一个 PVC YML 文件来创建它。

![](img/519734_1_En_5_Fig1_HTML.jpg)

图 5-1

Kubernetes 存储

我们可以将 YML 文件写成两个文件，一个用于 PV，另一个用于 PVC，或者将它们写成一个 YML 文件，中间用三个破折号分隔，如代码清单 5-7 所示。

```
apiVersion: v1
kind: PersistentVolume
metadata:
name: 
spec:
accessModes:
- ReadWriteOnce
storageClassName: 
capacity:
storage: 
persistentVolumeReclaimPolicy: Retain

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: 
spec:
accessModes:
- ReadWriteOnce
storageClassName: 
resources:
requests:
storage: 
代码清单 5-7
PV 和 PVC YML 文件模板示例
```

为了使用存储进行扩展并采用更稳健的方法，Kubernetes 还有另一个对象称为存储类 (SC)。代码清单 5-8 是 SC 模板的一个示例。存储类动态地创建 PV。因此，我们不需要单独定义 PV。这类似于 Kubernetes 中创建 Pod 的 Deployment；这是一种类似的范式。

```
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
name: 

代码清单 5-8
存储类 YML 文件模板示例
```

## 总结

存储是 Docker 和 Kubernetes 中的另一个关键概念。存储、网络和编排构成了理解容器以及 Docker 化应用如何工作的基石。卷是保存所有数据的地方。本章讨论了容器内部的持久性卷和临时卷。此外，还讨论了作为独立对象而非在容器内工作的数据卷。同时，展示了一个常见错误：人们将数据保存在容器内的持久卷上，然后将这些容器提交为镜像，认为数据会被刻录到新镜像中。然而，卷中的数据永远不会被上传到镜像中。在这种情况下，这类数据必须保存在容器文件系统而非卷中，才能被刻录到镜像中。最后，本章讨论了 Kubernetes 存储对象以及如何编写它们的清单文件。

