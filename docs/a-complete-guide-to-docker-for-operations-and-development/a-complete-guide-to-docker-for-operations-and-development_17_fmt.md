# 14. 镜像创建、管理与仓库测验

注意

请务必查阅第 12 章“额外资源”部分中列出的问题。

1. Dockerfile 中存在以下健康检查：`HEALTHCHECK CMD curl --fail http://localhost/health || exit 1`。下列哪项描述了其用途？

   1. 定义容器健康检查失败时采取的操作，本例中将以退出状态 1 终止容器

   2. 定义 localhost 接口上的健康检查端点，供外部监控工具监控 Docker 引擎的健康状况

   3. 定义 localhost 接口上的健康检查端点，供容器监控 Docker 引擎的健康状况

   4. 定义容器化应用程序的健康检查，以便 Docker 引擎可以监控应用程序的健康状况

2. 哪条命令的输出可用于查找镜像兼容的架构和操作系统？

   1. `docker image inspect --filter {{.Architecture}} {{.OS}} '<image-id>`

   2. `docker image ls <image-id>`

   3. `docker image inspect --format='{{.Architecture}} {{.Os}}' <image-id>`

   4. `docker image info <image-id>`

3. 多阶段构建的目的是什么？

   1. 更好地逻辑分离 Dockerfile 指令，提高可读性

   2. 通过从先前阶段选择性复制构件来优化镜像

   3. 构建 Docker 镜像时实现更好的缓存

   4. 通过允许并行执行 Docker 构建来加快镜像构建速度

4. 从 DevOps 流程角度来看，最佳实践是将对应用程序的更改保留在版本控制中。以下哪项允许将 Docker 镜像的更改存储在版本控制系统中？

   1. `docker commit`

   2. `docker save`

   3. `docker-compose.yml` 文件

   4. `Dockerfile`

5. 哪个说法是正确的？

   1. `CMD` shell 格式有时会使用这种形式 `["param", "param", "param"]`。

   2. `ENTRYPOINT` 不能与 `CMD` 结合使用。

   3. `CMD` 在构建时执行。

   4. `ENTRYPOINT` 无法在 `docker container run` 命令中被覆盖。

6. 以下哪条命令会启动一个 Redis 容器，并将其配置为始终重启，除非显式停止或重启 Docker？

   1. `docker run -d --restart-policy unless-stopped redis`

   2. `docker run -d --restart omit-stopped redis`

   3. `docker run -d --restart unless-stopped redis`

   4. `docker run -d --failure omit-stopped redis`

7. Dockerfile 指令 `ADD` 和 `COPY` 有什么区别？（选择两项）

   1. `ADD` 支持压缩格式处理，而 `COPY` 不支持。

   2. `COPY` 支持正则表达式处理，而 `ADD` 不支持。

   3. `COPY` 支持压缩格式处理，而 `ADD` 不支持。

   4. `ADD` 支持远程 URL 处理，而 `COPY` 不支持。

   5. `ADD` 支持正则表达式处理，而 `COPY` 不支持。

8. 有些 Docker 镜像在持续集成环境中构建需要花费时间。您希望加快构建速度并利用构建缓存。Docker 镜像中更改最频繁的部分应放在 `Dockerfile` 的什么位置？

   1. 在 `Dockerfile` 底部

   2. 在 `FROM` 指令之后

   3. 在 `Dockerfile` 顶部

   4. 在 `ENTRYPOINT` 指令中

## 答案

1. A

2. C

3. B

4. A

5. A

6. C。请参考 `--restart` 选项： [`https://docs.docker.com/engine/reference/run/#restart-policies---restart`](https://docs.docker.com/engine/reference/run/%2523restart-policies%252D%252D-restart)

7. D & E

8. A。请通过此链接了解更多： [`www.docker.com/blog/speed-up-your-development-flow-with-these-dockerfile-best-practices/`](http://www.docker.com/blog/speed-up-your-development-flow-with-these-dockerfile-best-practices/)