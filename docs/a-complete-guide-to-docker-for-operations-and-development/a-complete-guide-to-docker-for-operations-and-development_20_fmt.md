# 17. 安全测验

**注意**

请始终记得查阅第 12 章“额外资源”部分所列出的问题。

1.  DCT 的目的是什么？

    1.  对镜像标签进行签名和验证。

    2.  它与 TLS 相关。

    3.  对推送到注册表和从注册表拉取的镜像进行签名。

    4.  A 和 C

2.  你导出了环境变量 `DOCKER_CONTENT_TRUST=1`。如果你尝试拉取 `example/image:latest`（这是一个未签名的镜像），会发生什么？

    1.  Docker 阻止此命令。

    2.  `docker service creates example/image:latest`

    3.  Docker 将生成一个错误。

    4.  A 和 C

3.  要将经过验证的镜像推送到注册表，你需要导出哪个环境变量来对镜像进行签名？

    1.  `DOCKER_IMAGE_SIGN=1`

    2.  `NOTARY_ENABLE=1`

    3.  `DOCKER_CONTENT_TRUST=0`

    4.  `DOCKER_CONTENT_TRUST=1`

4.  关于 secrets，以下哪些是错误的？

    1.  使用标准输入和文件来创建 secrets。

    2.  你可以使用 `docker secret` 子命令创建和管理 secrets。

    3.  你可以通过向 `docker service create` 命令指定 `--secret` 标志将它们附加到服务。

    4.  以上所有

    5.  以上均无

## 答案

1.  D

2.  A

3.  D

4.  E