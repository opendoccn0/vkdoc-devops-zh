# 启动 CoreOS 集群

在此演示中，我们将使用`Google Compute Engine`来启动我们的`CoreOS`集群。以下是此设置的要求。

1.  一个`Google Compute Engine`账户。

2.  在本地工作站上配置并验证了`Google Cloud SDK`，以连接到`Compute Engine`账户。

注意：本演示使用的是`Windows`工作站。按照以下步骤启动一个三节点的`CoreOS`集群。

1.  为了在启动时启动`fleet`和`etcd`服务，我们将使用一个名为`cloud-config.yaml`的`yaml`配置文件。在此文件中，我们将指定一个发现令牌（discovery token），以便机器使用`etcd`在集群中互相发现。你可以通过访问以下链接创建自己的发现令牌：

    [`discovery.etcd.io/new`](https://discovery.etcd.io/new)

2.  打开`gcloud SDK`目录，创建一个`cloud-config.yaml`文件，并将以下内容复制到文件中。

    注意：从第 1 步的链接创建一个新令牌，并用该令牌替换以下片段中提到的令牌。

    ```yaml
    #cloud-config
    coreos:
      etcd:
        discovery: https://discovery.etcd.io/<token>
        # multi-region and multi-cloud deployments need to use $public_ipv4
        addr: $private_ipv4:4001
        peer-addr: $private_ipv4:7001
      units:
        - name: etcd.service
          command: start
        - name: fleet.service
          command: start
    ```

3.  打开`gcloud SDK shell`，运行以下`gcloud CLI`命令来启动包含节点`core1`、`core2`和`core3`的集群。请确保`cloud-config`文件位于你运行命令的同一目录中。

    注意：以下片段中使用的是`n1-standard-1`实例类型。你可以根据需求将其修改为小型或微型实例类型。

    ```bash
    gcloud compute instances create core1 core2 core3 --image \
    https://www.googleapis.com/compute/v1/projects/coreos-cloud/global/images/coreos-stable-410-2-0-v20141002 \
    --zone us-central1-a --machine-type n1-standard-1 \
    --metadata-from-file user-data=cloud-config.yaml
    ```

    ![](img/00293.jpeg)

    成功执行以上命令后，你将拥有一个已配置好`fleet`和`etcd`的工作三节点集群。

4.  我们可以使用`fleetctl`命令通过`fleet`来控制集群。`SSH`登录到集群中的任意一个主机，例如`core1`，并执行以下命令来列出可用的`fleetctl`命令。

    ```bash
    fleetctl
    ```

    ![](img/00294.jpeg)

5.  为确保一切按预期工作，在`core1`上运行以下`fleet`命令来列出集群中的服务器。

    ```bash
    fleetctl list-machines
    ```

    ![](img/00295.jpeg)