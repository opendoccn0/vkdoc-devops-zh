# 11. 安全

在本章中，您将了解企业版中的安全特性。Docker 和 Kubernetes 中最重要的安全特性之一是**基于角色的访问控制**。您将通过动手实验进行练习。此外，本章还讨论了**密钥**、**Docker 内容信任**和**传输层安全**。考试中棘手的问题通常集中在 DCT、TLS 和密钥上。因此，本章将涵盖以下主题：

- 基于角色的访问控制 (RBAC)
- 密钥 (Secrets)
- Docker 内容信任 (DCT)

## 基于角色的访问控制

Docker EE 中的**基于角色的访问控制**是细粒度和强大的。它是通过创建**授权**来实现的。如图 11-1 所示，授权由以下部分组成：

![图 11-1](img/519734_1_En_11_Fig1_HTML.jpg)

授权由主体、角色和资源集组成

1. 主体 (Subject)
2. 集合 (Collection)
3. 角色 (Role)

**主体**是指将访问特定集合/资源并拥有细粒度角色/权限的一个或多个用户或团队。在分别创建前述三个对象之后，您创建一个将它们组合在一起的**授权**。您可以使用 UCP 或命令行来创建授权及其组件。RBAC 是每个人都必须遵循的最佳实践之一，并且在 Docker 和 Kubernetes 中的创建方式相同。您可以从 CNCF 了解更多关于 Kubernetes 安全的信息：[`www.cncf.io/blog/2019/01/14/9-kubernetes-security-best-practices-everyone-must-follow/`](http://www.cncf.io/blog/2019/01/14/9-kubernetes-security-best-practices-everyone-must-follow/)。



### 创建主题

本例中，我们将创建一个名为“masters”的团队，该团队需要访问所有 swarm 密钥的操作。首先，我们需要创建一些用户，将他们分组到一个团队中，并命名为 masters。在左侧面板中，点击`用户管理` ➤ `用户`。在右侧面板中，点击`创建用户`，如图 11-2 所示。

![Figure 11-2](img/519734_1_En_11_Fig2_HTML.png)

*创建新用户*

在接下来的界面中，输入用户名、密码和全名。将用户名和全名设为`master1`。然后点击`创建`，如图 11-3 所示。

![Figure 11-3](img/519734_1_En_11_Fig3_HTML.png)

*输入用户凭证*

`UCP` 界面会显示包含新用户的用户列表，并显示一条用户已成功创建的消息。如果出现任何错误，`UCP` 会为您生成一条错误消息。重复这些步骤，创建另一个用户`master2`，如图 11-4 所示。

![Figure 11-4](img/519734_1_En_11_Fig4_HTML.png)

*创建另一个用户*

现在，让我们创建一个组织和团队。然后将这两个用户添加到该团队。在左侧，点击`用户管理` ➤ `组织与团队` ➤ `创建组织`。将组织名称写为`kuber-masters`，然后点击`创建`按钮，如图 11-5 所示。`UCP` 界面会自动列出组织名称，并显示一条消息，说明组织已成功创建。

![Figure 11-5](img/519734_1_En_11_Fig5_HTML.png)

*创建新组织*

在组织名称右侧，点击三个竖直点。在菜单中选择`添加团队`，如图 11-6 所示。

![Figure 11-6](img/519734_1_En_11_Fig6_HTML.png)

*向组织添加团队*

输入团队详细信息：团队名称和描述，如图 11-7 所示。在此练习中，我们将团队命名为`masters`。

![Figure 11-7](img/519734_1_En_11_Fig7_HTML.png)

*创建新团队*

和之前一样，`UCP` 会显示组织的团队列表，并说明团队已成功创建，如图 11-8 所示。

![Figure 11-8](img/519734_1_En_11_Fig8_HTML.png)

*团队列表*

现在我们已经创建了组织和团队，需要将开始时创建的用户添加到此团队。点击团队名称右侧的三个竖直点，然后从菜单中选择`添加用户`，如图 11-9 所示。

![Figure 11-9](img/519734_1_En_11_Fig9_HTML.png)

*向团队添加用户*

选择要添加到团队的用户，然后点击`添加用户`，如图 11-10 所示。

![Figure 11-10](img/519734_1_En_11_Fig10_HTML.png)

*从列表中选择要添加到团队的用户*

同样，`UCP` 会显示一条提示，说明用户已添加到团队中。

### 创建集合

现在，我们完成了创建授权 (grant) 的第一步。计划是创建用户、集合、角色和授权。最佳实践不是将角色和集合分配给用户，而是分配给团队。因此，我们创建了一个组织和一个团队，并将用户添加到其中。

第二步是创建集合。在左侧面板中，点击`共享资源` ➤ `集合`。在右侧，点击`创建集合`，如图 11-11 所示。

![Figure 11-11](img/519734_1_En_11_Fig11_HTML.png)

*创建集合*

将集合的名称输入为`masters`，如图 11-12 所示。集合可以以树状结构创建，父级可以访问其所有子级，反之则不行。此示例中，我们将创建一个父级和一个子级，并将密钥分配给子级。

![Figure 11-12](img/519734_1_En_11_Fig12_HTML.png)

*创建父集合*

点击`查看子集`，如图 11-13 所示，以创建子集。

![Figure 11-13](img/519734_1_En_11_Fig13_HTML.jpg)

*点击查看子集*

如图 11-14 所示，`UCP` 显示它没有任何子集。点击`创建集合`来创建一个。

![Figure 11-14](img/519734_1_En_11_Fig14_HTML.png)

*创建子集合*

创建一个名为`kubeadmins`的子集合。然后点击`创建`，如图 11-15 所示。

![Figure 11-15](img/519734_1_En_11_Fig15_HTML.png)

*命名子集合*

您可以根据需要创建任意多的孙集合。如图 11-16 所示，您可以点击`查看子集`并创建更多的子集合。但是，此示例将在此步骤停止。RBAC 的粒度非常细。

![Figure 11-16](img/519734_1_En_11_Fig16_HTML.png)

*您可以创建孙集合*

此示例中，资源是一个密钥，我们将把它添加到`kubeadmins`集合中。通过在左侧面板中点击`Swarm`选项卡来创建密钥。展开后，点击`密钥`。`UCP` 将列出您拥有的所有密钥（如果有的话）。在我们的示例中，如图 11-17 所示，我们没有密钥。点击`创建密钥`。

![Figure 11-17](img/519734_1_En_11_Fig17_HTML.png)

*创建密钥*

输入密钥名称，例如`masterssecret`，如图 11-18 所示。同时，输入密钥的内容，可以是任何您想要保存的敏感数据。密钥内容在创建后会被加密，并且无法解密。此示例中，输入任意随机字母。请记住，此内容在创建后将无法检索。如果您忘记了这些数据，唯一的解决办法是删除该密钥并创建一个新的。

![Figure 11-18](img/519734_1_En_11_Fig18_HTML.png)

*输入密钥信息*

在左侧，点击`集合`，然后点击`Swarm` ➤ `查看子集`，直到到达您想要的层级，如图 11-19 所示。在我们的例子中，`kubeadmins` 就是我们的目标层级。

![Figure 11-19](img/519734_1_En_11_Fig19_HTML.png)

*将资源添加到集合分支层级*

点击`masters`前面的`查看子集`，如图 11-20 所示。

![Figure 11-20](img/519734_1_En_11_Fig20_HTML.png)

*点击查看子集*

当您到达想要的层级后，点击`选择集合`，如图 11-21 所示。不要忘记点击底部的`创建`来创建密钥。

![Figure 11-21](img/519734_1_En_11_Fig21_HTML.png)

*选择集合并创建密钥*

`UCP` 会显示一条提示，说明密钥已成功创建，如图 11-22 所示。

![Figure 11-22](img/519734_1_En_11_Fig22_HTML.png)

*我们的密钥已添加到集合中并创建成功*



### 创建角色

根据我们的计划，我们已经完成了用户和集合的创建。第三步是创建一个角色，它代表对某项资源的权限。我们将创建一个角色，为 `masters` 团队授予所有机密操作的权限。在左侧，依次选择 **用户管理** ➤ **角色** ➤ **创建角色**，如图 11-23 所示。

![](img/519734_1_En_11_Fig23_HTML.png)

**图 11-23** 创建角色

输入角色名称为 `masterssecrets`，如图 11-24 所示。

![](img/519734_1_En_11_Fig24_HTML.png)

**图 11-24** 输入角色名称

在左侧，选择 **操作** 以选择权限。在本例中，我们将授予所有机密操作权限。完成操作后，点击 **创建**，如图 11-25 所示。

![](img/519734_1_En_11_Fig25_HTML.png)

**图 11-25** 选择所有机密操作

同样，UCP 会显示角色已成功创建，如图 11-26 所示。

![](img/519734_1_En_11_Fig26_HTML.png)

**图 11-26** 角色已成功创建

### 创建授权

既然我们已经准备好了主体、集合和角色，现在就将它们组合成一个授权。这是我们在 RBAC 中的最后一步。在左侧，依次选择 **用户管理** ➤ **授权**。你可能会发现一些为管理目的而已经创建的授权。在右侧，点击 **创建授权** 以创建一个新的授权，如图 11-27 所示。

![](img/519734_1_En_11_Fig27_HTML.png)

**图 11-27** 创建授权

UCP 会为你显示一段帮助说明：“授权定义了谁（主体）对一组资源（集合）拥有多少访问权限（角色）。每个授权都是主体、角色和集合的 1:1:1 映射。” 在我们的示例中，`masters` 团队将拥有对 `kubeadmins` 集合中所有机密操作的访问权限。

图 11-28 在左侧显示了这三个选项：**资源集**、**角色** 和 **主体**。授权类型是 `COLLECTIONS`。点击 **查看子项** 以查看 swarm 子集合，并从中选择我们的集合。

![](img/519734_1_En_11_Fig28_HTML.png)

**图 11-28** 在资源集中，选择集合

集合列表将被显示。点击 `masters` 的 **查看子项**，如图 11-29 所示。

![](img/519734_1_En_11_Fig29_HTML.png)

**图 11-29** 查看 masters 子集合

通过点击 **选择集合**，从列表中选择 `kubeadmins`，如图 11-30 所示。

![](img/519734_1_En_11_Fig30_HTML.png)

**图 11-30** 选择子集合

在左侧，点击 **角色**，并从下拉菜单中选择 `masterssecrets`，如图 11-31 所示。

![](img/519734_1_En_11_Fig31_HTML.png)

**图 11-31** 选择 masterssecrets

最后，在左侧点击 **主体**，并从下拉菜单中选择 `kuber-masters` 组织和 `masters` 团队，然后点击 **创建**，如图 11-32 所示。

![](img/519734_1_En_11_Fig32_HTML.png)

**图 11-32** 选择一个组织和团队并点击创建

UCP 会弹出一条消息，提示授权已成功创建，如图 11-33 所示。

![](img/519734_1_En_11_Fig33_HTML.png)

**图 11-33** 授权已成功创建

正如你在本节所见，你可以为 Docker 和 Kubernetes 的各个对象分配非常精细和精确的权限给各个团队。始终记住，最佳实践是将角色分配给团队，而不是像我们示例中所做的分配给单个用户。

## Docker 内容信任 (DCT)

DCT 用于在发送方（带有附加 Notary 服务器的 Docker 注册表）和接收方之间对内容进行数字签名和验证。这些签名增加了客户端对镜像的信任和验证。

Docker 使用三个密钥：

*   根密钥/离线密钥
*   仓库密钥/标签密钥
*   时间戳密钥

有两种方式/命令集可以创建这些密钥。让我们通过两个示例来演示它们。

### 示例 1

1.  打开你的 Git Bash 窗口 (MinGW64)，并通过输入 `$docker-machine ssh <VM name>` SSH 到你的任意一个节点，然后按回车。提示符将变为 `docker@<VM name>:~$`。

2.  在设置 DCT 值之前，拉取任意镜像，例如 `alpine` 或 `busybox`，一个小镜像：

    ```
    $ docker image pull busybox
    ```

3.  使用你的 Docker 用户名标记该镜像，以便能将其推送到你的 Docker Hub 仓库：

    ```
    $ docker image tag alpine:latest /trial:v2
    ```

4.  将环境变量 `DOCKER_CONTENT_TRUST` 导出为 `1`：

    ```
    $ export DOCKER_CONTENT_TRUST=1
    ```

    此变量区分大小写。

5.  使用以下命令登录你的 Docker 账户：

    ```
    $ docker login
    ```

6.  将你的新镜像推送到你的 Docker Hub，如图 11-34 所示：

    ```
    $ docker image push /trial:v2
    ```

    ![](img/519734_1_En_11_Fig34_HTML.png)

    **图 11-34** 将 `DOCKER_CONTENT_TRUST` 环境变量导出为 1 后推送镜像

    Docker 主机将要求你创建根密钥和仓库密钥，以附加到镜像上。

由于设置了 `DOCKER_CONTENT_TRUST=1`，所有拉取或推送的镜像都必须进行签名，如上一步所示，除非这些镜像是官方镜像或经过验证的镜像，如图 11-35 所示。

![](img/519734_1_En_11_Fig35_HTML.jpg)

**图 11-35** 拉取一个官方镜像并观察与签名镜像的区别

如果你尝试拉取一个未经验证的镜像，Docker 主机将拒绝并生成错误，如图 11-36 所示。

![](img/519734_1_En_11_Fig36_HTML.jpg)

**图 11-36** 拉取未经验证的镜像

现在要禁用 DCT，请将其值设置为除 `1` 之外的任何数字，例如：

```
$ export DOCKER_CONTENT_TRUST=0
```

根密钥是最关键的密钥。不要丢失它，否则你将需要 Docker 支持人员手动干预才能重置，这将非常麻烦，并会导致你的系统和客户延迟。它属于一个人或一个组织。

仓库密钥与镜像仓库相关联。最后一个密钥，即时间戳密钥，用于确保镜像的新鲜度。

> **注意** 有些人可能试图通过禁用 DCT 来绕过限制：`$ docker image pull --disable-content-trust`。他们将能够拉取未经验证的镜像。但是，他们将无法运行它们来创建容器。

### 示例 2

在此示例中，我们将使用 `$ docker trust` 子命令来创建密钥：

```
$ docker trust key generate
$ docker trust signer add --key cert.pem  //:
$ export DOCKER_CONTENT_TRUST=1
$ docker push //:
```

要删除远程信任数据，请使用 `$docker trust revoke` 子命令。

你可以从 Docker 文档中了解更多关于第二种方法的信息：[`https://docs.docker.com/engine/security/trust/#signing-images-with-docker-content-trust`](https://docs.docker.com/engine/security/trust/%2523signing-images-with-docker-content-trust)。

总之，Docker 内容信任的目的是对从 Docker 注册表拉取和推送的镜像进行签名。



## 传输层安全协议 (TLS)

本节不会详细解释传输层安全协议 (TLS)，仅会聚焦于 DCA 考试中涉及的知识点。TLS 确保注册表端点的真实性，并且保证进出注册表的流量经过加密。

你可以使用 TLS (HTTPS) 来保护 Docker 守护进程套接字。如果需要以安全的方式通过 HTTP 而非 SSH 访问 Docker，可以通过指定 `tlsverify` 标志，并将 Docker 的 `tlscacert` 标志指向一个受信任的 CA 证书来启用 TLS (HTTPS)。

要配置 Docker 引擎使用一个未配置受信任 CA 颁发的 TLS 证书的注册表，请在运行时向 `dockerd` 守护进程传递 `--insecure-registry` 标志。同时，将证书放置在集群所有节点的 `/etc/docker/certs.d/dtr.example.com/ca.crt` 路径下。这两个步骤可以避免你收到 `x509: certificate signed by unknown authority` 的错误。

要了解更多关于 TLS 的信息，请查阅 Docker 官方文档中的以下链接：

*   [`https://docs.docker.com/engine/security/certificates/`](https://docs.docker.com/engine/security/certificates/)

*   [`https://docs.docker.com/engine/security/protect-access/#:~:text=Use%20TLS%20(HTTPS)%20to%20protect,to%20a%20trusted%20CA%20certificate`](https://docs.docker.com/engine/security/protect-access/#:~:text=Use%20TLS%20(HTTPS)%20to%20protect,to%20a%20trusted%20CA%20certificate)

*   [`https://docs.docker.com/registry/insecure/`](https://docs.docker.com/registry/insecure/)

*   [`https://docs.docker.com/engine/reference/commandline/dockerd/`](https://docs.docker.com/engine/reference/commandline/dockerd/)

## 总结

本章重点介绍了 DCA 考试中的安全部分。你需要学习更多主题，以确保你的 Docker 和 Kubernetes 环境是安全的。该考试通常会涉及 RBAC、TLS、DCA 和 Secrets。通过 UCP 用户界面可以非常轻松地完成 RBAC 配置。然而，你也可以通过 CLI 来执行所有这些步骤。考试时，请始终牢记 DCA 和 TLS 之间的区别。考试中会试图让你混淆它们。

