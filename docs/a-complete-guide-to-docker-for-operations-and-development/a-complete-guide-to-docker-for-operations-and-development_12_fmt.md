# 11. 安全

在本章中，您将了解企业版中的安全特性。Docker 和 Kubernetes 中最重要的安全特性之一是`基于角色的访问控制`。您将通过动手实验进行练习。此外，本章还讨论了`密钥`、`Docker 内容信任`和`传输层安全`。考试中棘手的问题通常集中在 DCT、TLS 和密钥上。因此，本章将涵盖以下主题：

- 基于角色的访问控制 (RBAC)

- 密钥 (Secrets)

- Docker 内容信任 (DCT)

## 基于角色的访问控制

Docker EE 中的`基于角色的访问控制`是细粒度和强大的。它是通过创建`授权`来实现的。如图 11-1 所示，授权由以下部分组成：

![图 11-1](img/519734_1_En_11_Fig1_HTML.jpg)

授权由主体、角色和资源集组成

1. 主体 (Subject)

2. 集合 (Collection)

3. 角色 (Role)

`主体`是指将访问特定集合/资源并拥有细粒度角色/权限的一个或多个用户或团队。在分别创建前述三个对象之后，您创建一个将它们组合在一起的`授权`。您可以使用 UCP 或命令行来创建授权及其组件。RBAC 是每个人都必须遵循的最佳实践之一，并且在 Docker 和 Kubernetes 中的创建方式相同。您可以从 CNCF 了解更多关于 Kubernetes 安全的信息：[`www.cncf.io/blog/2019/01/14/9-kubernetes-security-best-practices-everyone-must-follow/`](http://www.cncf.io/blog/2019/01/14/9-kubernetes-security-best-practices-everyone-must-follow/)。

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

根据我们的计划，我们已经完成了用户和集合的创建。第三步是创建一个角色，它代表对某项资源的权限。我们将创建一个角色，为 `masters` 团队授予所有机密操作的权限。在左侧，依次选择`用户管理` ➤ `角色` ➤ `创建角色`，如图 11-23 所示。

The request was rejected because it was considered high risk

要配置 Docker 引擎使用一个未配置受信任 CA 颁发的 TLS 证书的注册表，请在运行时向 `dockerd` 守护进程传递 `--insecure-registry` 标志。同时，将证书放置在集群所有节点的 `/etc/docker/certs.d/dtr.example.com/ca.crt` 路径下。这两个步骤可以避免你收到 `x509: certificate signed by unknown authority` 的错误。

要了解更多关于 TLS 的信息，请查阅 Docker 官方文档中的以下链接：

*   [`https://docs.docker.com/engine/security/certificates/`](https://docs.docker.com/engine/security/certificates/)
*   [`https://docs.docker.com/engine/security/protect-access/#:~:text=Use%20TLS%20(HTTPS)%20to%20protect,to%20a%20trusted%20CA%20certificate`](https://docs.docker.com/engine/security/protect-access/#:~:text=Use%20TLS%20(HTTPS)%20to%20protect,to%20a%20trusted%20CA%20certificate)
*   [`https://docs.docker.com/registry/insecure/`](https://docs.docker.com/registry/insecure/)
*   [`https://docs.docker.com/engine/reference/commandline/dockerd/`](https://docs.docker.com/engine/reference/commandline/dockerd/)

## 总结

本章重点介绍了 DCA 考试中的安全部分。你需要学习更多主题，以确保你的 Docker 和 Kubernetes 环境是安全的。该考试通常会涉及 RBAC、TLS、DCA 和 Secrets。通过 UCP 用户界面可以非常轻松地完成 RBAC 配置。然而，你也可以通过 CLI 来执行所有这些步骤。考试时，请始终牢记 DCA 和 TLS 之间的区别。考试中会试图让你混淆它们。