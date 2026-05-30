# 七、即将到来的扩展点

> *眼睛盯着星星，脚踏实地。*
>
> —西奥多·罗斯福
>
> 美国第 26 任总统

Kubernetes 凭借其在云原生世界中的强大基础获得了成功。它提供了一组丰富的特性来管理容器化的应用，并提供了各种扩展点来添加新的功能。尽管如此，Kubernetes 并不是一个完成的项目；它可能是软件开发历史上最活跃的开源项目。因此，这最后一章将关注 Kubernetes 的未来趋势、扩展点和库。在这一章的最后，你将了解到更多关于 Kubernetes 世界的最新发展和未来趋势。Kubernetes 的光明未来会增加你的兴奋感，你会很高兴成为这个星空之旅的一部分。

在这最后一章中，将介绍两个即将到来的仍在开发中的扩展点。让我们从服务目录扩展 API 开始，使运行在 Kubernetes 中的应用能够使用外部托管服务。

## 服务目录

服务目录是 Kubernetes 中向其他托管服务敞开大门的扩展点。它支持在集群中运行的应用使用由云提供商运营的外部软件。假设您有一个 Kubernetes 集群和一个需要消息队列的应用。您基本上有两种选择:将消息队列部署到您的集群中，或者使用您的云提供商提供的消息队列服务。第一种选择非常灵活，但它带来了操作负担。对于后一种选择，您需要在 Kubernetes 集群和云提供商的消息队列服务之间找到一个*桥*。网桥是服务目录，具有图 7-1 中的以下架构。

![img/503015_1_En_7_Fig1_HTML.jpg](img/503015_1_En_7_Fig1_HTML.jpg)

图 7-1

服务目录概述

服务目录通过列出托管服务、提供实例和绑定到集群内运行的应用来扩展 Kubernetes API。外部服务使用由[开放服务代理 API](https://github.com/openservicebrokerapi/servicebroker) 定义的*服务代理*端点连接到集群。在 Kubernetes API 端，服务目录安装了一个扩展 API 服务器和一个控制器来管理`servicecatalog.k8s.io`组下的以下 API 资源:

*   `ClusterServiceBroker`:这是服务代理及其连接细节的定义。集群管理员使用`ClusterServiceBroker`资源安装新的代理。

*   `ClusterServiceClass`:由`ClusterServiceBroker`提供的托管服务。当一个新的`ClusterServiceBroker`添加到集群中时，服务目录连接到代理并检索托管服务的列表以创建相应的`ClusterServiceClass`资源。

*   `ClusterServicePlan`:描述`ClusterServiceClass`的具体提供，如免费层、付费层或特定版本。`ClusterServicePlan`资源是在新的代理安装后由服务目录创建的。

*   `ServiceInstance`:是`ClusterServiceClass`的预配实例。当您需要托管服务的新实例时，您需要创建一个`ServiceInstance`。然后，服务目录控制器连接到服务代理并提供服务实例。

*   `ServiceBinding`:在集群中的应用中使用`ServiceInstance`的访问凭证。当您创建一个新的`ServiceBinding`时，服务目录会创建一个带有到`ServiceInstance`的连接细节的秘密。您可以将这个秘密装载到您的应用中，并连接到外部托管服务。

API 资源和服务目录控制器确保外部托管服务和计划在集群中可用。此外，它还支持创建新的服务实例，并绑定到集群中运行的应用。在下面的练习中，您将看到服务目录的运行，并使用托管应用扩展 Kubernetes 集群。

### 练习 1：服务目录实战

在本练习中，您将浏览所有服务目录功能，并了解它如何扩展 Kubernetes。首先将服务目录部署到集群，安装 service broker，最后创建一些托管服务。

**注意**本练习的其余部分是基于向集群部署资源，它需要以下先决条件:`minikube`、`kubectl`和`helm`。

1.  使用 `minikube` 和以下命令创建一个 Kubernetes 集群:`minikube start --kubernetes-version v1.19.0`。

2.  服务目录有一个要安装的舵图。因此，您需要首先添加它的图表存储库，然后使用以下命令安装它:

    ```
    $ helm repo add svc-cat https://kubernetes-sigs.github.io/service-catalog
    "svc-cat" has been added to your repositories

    $ kubectl create namespace catalog
    namespace/catalog created
    $ helm install catalog svc-cat/catalog --namespace catalog
    ..
    NAME: catalog
    LAST DEPLOYED: ...
    NAMESPACE: catalog
    STATUS: deployed
    REVISION: 1
    TEST SUITE: None
    ```

    命令安装服务目录 API 资源和控制器。您可以使用以下命令查看定制资源列表:

    ```
    $ kubectl get crd | grep servicecatalog.k8s.io
    clusterservicebrokers.servicecatalog.k8s.io
    clusterserviceclasses.servicecatalog.k8s.io
    clusterserviceplans.servicecatalog.k8s.io
    servicebindings.servicecatalog.k8s.io
    servicebrokers.servicecatalog.k8s.io
    serviceclasses.servicecatalog.k8s.io
    serviceinstances.servicecatalog.k8s.io
    serviceplans.servicecatalog.k8s.io
    ```

3.  您需要安装 service broker 来管理第三方应用，并且它必须具有开放的 Service Broker API 来与服务目录进行交互。在`minikube`中已经有一个名为[小代理](https://github.com/kubernetes-sigs/minibroker)的服务代理在工作，您可以使用以下命令部署它:

    ```
    $ helm repo add minibroker https://minibroker.blob.core.windows.net/charts
    "minibroker" has been added to your repositories

    $ kubectl create namespace minibroker
    namespace/minibroker created

    $ helm install minibroker minibroker/minibroker ​--namespace minibroker
    NAME: minibroker
    LAST DEPLOYED: Fri Mar 26 12:21:27 2021
    NAMESPACE: minibroker
    STATUS: deployed
    REVISION: 1
    TEST SUITE: None
    ```

4.  Service Catalog controller creates `ClusterServiceClass` for each service that the broker provides. You can list the provided services with the following command:

```
$ kubectl get clusterserviceclasses
NAME            EXTERNAL-NAME  BROKER        AGE
mariadb         mariadb        minibroker    3m
mongodb         mongodb        minibroker    3m
mysql           mysql          minibroker    3m
postgresql      postgresql     minibroker    3m
rabbitmq        rabbitmq       minibroker    3m
redis           redis          minibroker    3m
```

在第3步中部署的代理服务提供了前面列出的服务。此外，这些服务应具有如下计划：

```
$ kubectl get clusterserviceplans
NAME             EXTERNAL-NAME   BROKER      CLASS       AGE
mariadb-10-1-26  10-1-26         minibroker  mariadb     9m
...
mongodb-3-4-10   3-4-10          minibroker  mongodb     8m
...
mysql-5-7-30       5-7-30        minibroker  mysql       8m
...
postgresql-9-6-2   9-6-2         minibroker  postgresql  8m
...
rabbitmq-3-6-10    3-6-10        minibroker  rabbitmq    8m
...
redis-5-0-7        5-0-7         minibroker  redis       8m
```

这个长列表由代理中可用的每个预先配置的服务计划组成。

5. 现在，是时候创建一些托管数据库实例了。在名为 `db-instance.yaml` 的文件中创建一个包含以下内容的 `ServiceInstance` 资源，并将其部署到集群：

```
apiVersion: servicecatalog.k8s.io/v1beta1
kind: ServiceInstance
metadata:
  name: db-instance
  namespace: test-db
spec:
  clusterServiceClassExternalName: mysql
  clusterServicePlanExternalName: 5-7-30
```

```
$ kubectl create namespace test-db
namespace/test-db created

$ kubectl apply -f db-instance.yaml
serviceinstance.servicecatalog.k8s.io/db-instance created
```

等待几秒钟，您的数据库实例就准备好了：

```
$ kubectl get serviceinstances -n test-db
NAME         CLASS                      PLAN    STATUS AGE
db-instance  ClusterServiceClass/mysql  5-7-30  Ready  2m53s
```

6. 创建一个 `ServiceBinding` 资源，以便在应用中使用托管数据库。当 `ServiceBinding` 资源被创建时，服务目录控制器将连接到代理并检索连接细节和凭证。使用以下内容创建一个 `ServiceBinding`，并将其放入名为 `db-binding.yaml` 的文件中：

```
apiVersion: servicecatalog.k8s.io/v1beta1
kind: ServiceBinding
metadata:
 name: db-binding
 namespace: test-db
spec:
 instanceRef:
  name: db-instance
```

```
$ kubectl apply -f db-binding.yaml
servicebinding.servicecatalog.k8s.io/db-binding created
```

几秒钟后，连接信息和凭证将被收集到一个秘密资源中，如下所示：

```
$ kubectl -n test-db describe secret db-binding
Name:     db-binding
Namespace:  test-db
Labels:    <none>
Annotations: <none>

Type: Opaque

Data
====
database:       0 bytes
mysql-password:    10 bytes
password:       10 bytes
username:       4 bytes
uri:         81 bytes
host:         52 bytes
mysql-root-password: 10 bytes
port:         4 bytes
protocol:       5 bytes
```

7. 创建一个 pod，用于连接到数据库并使用密码中的凭证。使用以下内容并保存到名为 `my-app.yaml` 的文件中：

```
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: test-db
spec:
  containers:
  - name: app
    image: mysql
    command: ["bash"]
    args: ["-c", "sleep infinity"]
    env:
      - name: MYSQL_HOST
        valueFrom:
          secretKeyRef:
            name: db-binding
            key: host
      - name: MYSQL_TCP_PORT
        valueFrom:
          secretKeyRef:
            name: db-binding
            key: port
      - name: MYSQL_USER
        valueFrom:
          secretKeyRef:
            name: db-binding
            key: username
      - name: MYSQL_PASSWORD
        valueFrom:
          secretKeyRef:
            name: db-binding
            key: password
  restartPolicy: Never
```

```
$ kubectl apply -f  my-app.yaml
pod/my-app created
```

8. 等待 `test-db` pod 处于 `Running` 状态，然后连接到 pod 并执行 MySQL 命令以验证托管数据库应用程序：


```
$ kubectl exec -n test-db my-app -it -- bash

root@my-app:/# mysql -u$MYSQL_USER -p$MYSQL_PASSWORD -e "select version()"
mysql: [Warning] Using a password on the command line interface can be insecure.
+-----------+
| version() |
+-----------+
| 5.7.30  |
+-----------+
```

它显示了在 Kubernetes 集群中运行的应用可以连接到数据库并运行查询。连接信息和凭证由服务目录创建的密码提供。

9. 您可以使用以下命令清理资源和安装:

```
$ kubectl delete namespace test-db
$ kubectl delete servicebinding db-binding
$ kubectl delete serviceinstances test-db
$ kubectl delete clusterservicebrokers minibroker
$ helm delete --purge minibroker
$ kubectl delete namespace minibroker
$ helm delete --purge catalog
$ kubectl delete namespace catalog
```

在上一个练习中，涵盖了服务目录扩展的所有方面。您已经开始安装服务目录 API 资源和控制器。然后，按照 Open service broker API 安装 Service Broker。接下来，创建一个托管数据库实例，并从 Kubernetes 集群中运行的应用进行连接。服务目录扩展了 Kubernetes，用于管理外部应用并在集群内部使用它们。它在集群内外运行的应用之间创建了一个强大的连接。

为了用服务目录扩展 Kubernetes，您需要为您的第三方外部应用开发和运行服务代理。服务目录 API 和控制器将使它们集成到集群中，以便集群中的应用可以连接和使用。

接下来，将介绍如何扩展 Kubernetes API 来提供、升级和操作多个 Kubernetes 集群。

## 集群 API

集群 API 是 Kubernetes 的一种本地方式，它提供了一种声明式 API 来提供、升级和操作 Kubernetes 集群。换句话说，它是 Kubernetes 管理 Kubernetes 集群的扩展点。Kubernetes 集群和基础设施，如虚拟机、网络、存储或负载平衡器，可以定义为任何其他 Kubernetes 本地资源，如部署或 pods。在集群中运行的平台操作者自动执行集群和底层基础设施的生命周期。这种方法的主要优势是跨不同云或基础架构提供商的可重复且一致的集群管理。

运行 Kubernetes 集群并不简单，因为它需要正确配置多个组件。对于 Kubernetes 生态系统中的新手来说，这是一个很高的准入门槛。此外，还有超过 [60 个 Kubernetes 认证的发行版和安装程序](https://www.cncf.io/certification/software-conformance/)以及它们的配置和风格。`kubeadm`是 Kubernetes 社区对遵循最佳实践的引导集群的回应。虽然`kubeadm`解决了集群安装的复杂性，但是它没有解决集群生命周期管理的问题。集群 API 是填补日常集群管理操作相关空白的解决方案，例如配置新虚拟机、负载平衡器和自动化。Cluster API 在 Kubernetes API 中创建一个扩展点，以声明的方式定义和管理 Kubernetes 集群。您可以连接到任何基础设施或云系统来提供资源，或者连接到 bootstrap provider 来安装 Kubernetes 控制平面。

集群 API 中有两种类型的集群:

*   **工作负载集群**是通过集群 API 管理的 Kubernetes 集群。

*   **管理集群**通过已安装的提供者管理工作负载集群的生命周期。管理集群拥有集群 API CRDs，并遵循控制器模式来管理工作负载集群的生命周期。

两种类型的提供者管理工作负载集群的生命周期:

*   **基础设施提供商**负责创建计算、存储和网络等基础设施资源。

*   **引导提供者**负责安装 Kubernetes 控制平面，并将工作节点加入集群。

供应商和集群之间的关系可以总结如下，如图 7-2 所示。

![img/503015_1_En_7_Fig2_HTML.jpg](img/503015_1_En_7_Fig2_HTML.jpg)

图 7-2

集群 API 概述

您可以使用带有两个扩展点的集群 API 来扩展 Kubernetes 集群管理:*添加新的基础设施提供者*和*添加新的引导提供者*。您可以添加新的基础架构提供商，以根据您的定制需求创建裸机节点、虚拟机或任何其他虚拟化实例。类似地，您可以开发和部署新的引导提供程序来实现 Kubernetes 内部操作的定制需求。然而，随着集群 API 资源和控制器的不断更新，您应该查看最新的参考文档和[集群 API 手册](https://cluster-api.sigs.k8s.io/introduction.html)。

## 关键要点

*   Kubernetes 不是成品；它正处于积极发展阶段。

*   为了进一步扩展 Kubernetes，还有一些扩展点正在开发中。

*   服务目录是将外部服务纳入集群的扩展点。

*   集群 API 提供了一个声明性的 API 来管理其他 Kubernetes 集群的生命周期。

## 结论

Kubernetes 是一个带有扩展点的复杂容器编排器，本书通过对功能和底层扩展模式进行分组，涵盖了所有可用的扩展点。在每一章中，你都从技术的角度学习了扩展点，并且亲自动手。根据您在整本书中获得的信息和经验，我希望您对 Kubernetes 的未来以及您将如何扩展 Kubernetes 以丰富其生态系统更有雄心。
