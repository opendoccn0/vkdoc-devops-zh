# 8. Docker Trusted Registry (DTR)

在上一章中，我们学习了如何使用 UCP UI。因此，在本章中，我们将学习 Docker Trusted Registry (DTR)。当你安装 UCP 时，你可以通过 UCP 的“Admin Settings”（管理员设置）来安装 DTR。关于本章的问题通常包含在考试的安全部分中。

因此，本章将涵盖以下主题：

*   从 UCP 安装 DTR

*   启用/禁用镜像扫描

*   将镜像推送到 DTR 仓库

*   不可变镜像

*   镜像修剪

## 从 UCP 安装 DTR

要安装 DTR，你的集群中必须至少有两个节点。我们已在一个节点上安装了 UCP，并将在另一个节点上安装 DTR。如果你将两者安装在同一节点上，Docker 守护进程不会报错或生成错误。但是，你将永远无法访问 DTR，因为它使用了与 UCP 相同的 443 端口。因此，当你尝试访问时，将显示 UCP。

图 8-1 显示了如何安装 DTR：

![](img/519734_1_En_8_Fig1_HTML.png)

图 8-1

使用 UCP UI 安装 DTR

1.  在左侧菜单中，依次单击 admin ➤ Admin Settings ➤ Docker Trusted Registry。

2.  在 DTR 外部 URL 中写入第二个节点的 IP。

3.  在 UCP 节点中选择第二个节点。

4.  选择 PEM-CA。

5.  复制生成的代码。它应如图 8-2 所示。

    ![](img/519734_1_En_8_Fig2_HTML.png)

    图 8-2

    将生成的代码复制到剪贴板

6.  运行 `docker-machine ssh <用于 DTR 的第二个节点>`。

7.  然后粘贴生成的代码。

![](img/519734_1_En_8_Fig3_HTML.jpg)

图 8-3

TLS 证书

8.  DTR 应使用 `<第二个节点 URL>` 的 TLS 进行安装。它应如图 8-3 所示。

当 DTR 成功安装后，再次转到 admin ➤ Admin Settings ➤ Docker Trusted Registry。它将显示第二个节点的 IP 地址，如图 8-4 所示。复制并在浏览器中粘贴。将显示 DTR IP。你将不再看到 DTR 安装选项。

![](img/519734_1_En_8_Fig4_HTML.png)

图 8-4

DTR IP 地址

你可以通过从两个节点登录 CLI 来验证 DTR 的安装：

![](img/519734_1_En_8_Fig5_HTML.jpg)

图 8-5

从 CLI 验证登录 UCP 和 DTR

1.  输入 `docker login <DTR IP>`。

2.  输入用户名、密码。

3.  它应显示登录成功。图 8-5 就是一个示例。在此示例中，两个节点分别称为 `trial1` 和 `trial2`，其中 UCP 安装在 `trial1` 上，DTR 安装在 `trial2` 上。

## 启用/禁用镜像扫描

在 DTR 中，启用和禁用镜像扫描很容易，只需单击左侧菜单 System ➤ Security 标签页 ➤ Enable Scanning，如图 8-6 所示。

![](img/519734_1_En_8_Fig6_HTML.png)

图 8-6

镜像扫描

## 将镜像推送至 DTR 仓库

您在 UCP 中所做的组织和团队更改将同步至 DTR，反之亦然，因为它们共享同一个用户数据库。在本示例中，我们将使用 admin 用户，并且不会在本章中创建新用户。后续将在第 11 章中学习如何创建组织、团队和用户。

若要尝试将镜像推送到 DTR，如代码清单 8-1 所示，您可以首先使用 `docker pull <image name>` 拉取一个镜像，然后通过 `docker tag <image name> <IP/user/image name>` 为其重新打上包含 DTR URL 或 IP 地址的标签。接着，使用命令行工具通过 `docker login <DTR IP address>` 登录 DTR。最后一步是使用 `docker push <IP/user/image name>` 推送镜像。

```
docker pull busybox
docker tag busybox 172.19.126.247/admin/firstimage
docker login 172.19.126.247
docker push 172.19.126.247/admin/firstimage
代码清单 8-1
向 DTR 推送一个镜像
```

通过点击左侧菜单中的 **仓库** ➤ **标签** 或 **镜像** 来验证镜像是否已成功提交。

这些选项卡会根据 DTR 版本的不同而有所差异。某些版本中它位于“标签”下，而较旧的版本则在“镜像”选项卡下显示此数据。

## 不可变镜像

将镜像设置为不可变可以防止其被覆盖或删除。此选项通常在镜像被扫描和升级后选中。如果有任何用户尝试删除此镜像，系统会生成一个错误。要启用不可变性，请从左侧菜单中选择 **仓库** ➤ **设置** ➤ **不可变性** 选项卡，如图 8-7 所示。

![](img/519734_1_En_8_Fig7_HTML.png)

图 8-7

不可变镜像

## 镜像清理

清理功能通过设置清理策略来自动移除未使用的镜像。为此，请从左侧菜单中选择 **仓库** ➤ **清理** 选项卡，如图 8-8 所示。

![](img/519734_1_En_8_Fig8_HTML.png)

图 8-8

清理策略

## 总结

Docker 可信仓库（DTR）是 Docker EE 自带的镜像仓库。市面上还有许多其他镜像仓库。不过，DCA 认证会考察 DTR 的界面和选项。它用户友好且易于使用。本章讨论了其中一些选项，例如如何启用镜像扫描、如何在扫描后推送镜像、不可变镜像以及镜像清理。此外，还有更多可用的选项。请随意探索它们，并从 Docker 文档中了解更多信息。