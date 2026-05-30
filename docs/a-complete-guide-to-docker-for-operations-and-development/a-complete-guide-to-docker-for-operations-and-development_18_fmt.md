# 15. 安装与配置测验

**注意**

请务必记得查看第 12 章“额外资源”部分列出的问题。

1.  要查找运行中容器当前使用的日志驱动，该使用哪条 Docker 命令？

    1.  `docker stats`

    2.  `docker info`

    3.  `docker config`

    4.  `docker inspect`

2.  当由 UCP 管理的应用程序发生故障时，您希望获得故障发生前几小时内所有发往 UCP API 的请求摘要。为此，必须事先正确配置以下哪项？

    1.  UCP 审计日志必须设置为元数据或请求级别。

    2.  UCP 日志级别必须设置为信息或调试级别。

    3.  集群中的所有引擎必须将其日志驱动设置为元数据或请求级别。

    4.  将 `ucp-kube-api-server` 容器配置文件对象中的日志级别设置为警告或更高。

3.  一台主机有四个可用的 CPU 和两个正在运行的容器。系统管理员希望为每个容器分配两个 CPU。以下哪条命令可以实现此目的？

    1.  将一个容器的 `--cpuset-cpus` 标志设置为 `1.3`，另一个容器的该标志设置为 `2.4`。

    2.  将两个容器的 `--cpuset-cpus` 标志都设置为 `.5`。

    3.  将 `dockerd` 进程的 `--cpuset-cpus` 标志设置为值 `even-spread`。

    4.  将一个容器的 `--cpu-quota` 标志设置为 `1.3`，另一个容器的该标志设置为 `2,4`。

4.  某个用户在运行 Docker 时遇到问题。以下哪种方法会以调试模式启动 Docker？

    1.  在 `daemon.json` 文件中将 `debug` 键设置为 `true`。

    2.  手动启动 `dockerd` 进程，并将 `--logging` 标志设置为 `debug`。

    3.  在 `daemon.json` 文件中将 `logging` 键设置为 `debug`。

    4.  手动启动 `dockerd` 进程，并将 `--raw-logs` 标志设置为 `debug`。

5.  此操作会将 Docker CE 升级为 Docker EE 吗？

    1.  手动下载 `docker-ee` 软件包。

    2.  在安装 `docker-ee` 软件包之前，先卸载 `docker-ce` 软件包。

    3.  运行 `docker upgrade` 子命令。

6.  遵循最小权限原则，以下哪些方法可用于安全地授予特定用户与 Docker 引擎通信的权限？（选择两项。）

    1.  使用 Docker 守护进程的 `--host 0.0.0.0:2375` 选项，使其在所有接口上通过 TCP 监听 2375 端口。

    2.  使用 `openssl` 创建 TLS 客户端和服务器证书，并配置 Docker 引擎通过 TCP 使用双向 TLS。

    3.  使用 Docker 守护进程的 `--host 127.0.0.1:2375` 选项，使其在本地主机上通过 TCP 监听 2375 端口。

    4.  授予用户服务器的 root 访问权限，使其能够以 root 身份运行 Docker 命令。

    5.  将用户添加到服务器上的 `docker` 组，或使用 `--group` Docker 守护进程选项指定该组。

7.  在 Universal Control Plane 中，客户端包的用途是什么？

    1.  使用客户端证书向 Universal Control Plane 验证用户身份。

    2.  为新用户提供如何登录 Universal Control Plane 的说明。

    3.  为用户提供与 Universal Control Plane 兼容的 Docker 客户端二进制文件。

    4.  在 Universal Control Plane 中将多个用户分组到一个团队中。

8.  运行 Docker 容器时，内核使用什么来隔离资源？

    1.  命名空间

    2.  覆盖网络

    3.  卷

    4.  控制组（也称为 cgroups）

9.  以下描述是否说明了控制组（cgroups）在与 Docker 容器一起使用时的作用？

    解答：对集群资源进行基于角色的访问控制

    1.  是

    2.  否

10. 将 Docker 镜像直接从一台 Docker 主机传输到另一台主机的其中一种方法是什么？

    1.  使用 `docker push` 将镜像推送到目标主机的 IP 地址。

    2.  使用 `docker commit` 将镜像保存到 Docker 文件系统之外。然后将文件传输到目标主机，并使用 `docker start` 再次启动容器。

    3.  没有直接在两台主机之间传输 Docker 镜像的方法。必须使用 Docker 注册表作为中介。

    4.  使用 `docker save` 将镜像保存为 TAR 文件，并将其复制到目标主机。然后使用 `docker load` 将镜像从 TAR 文件解压回 Docker 镜像。

11. 以下哪些是 Docker 用于提供隔离的命名空间类型？（选择两项。）

    1.  主机

    2.  网络

    3.  进程 ID

    4.  认证

    5.  存储

12. 以平台无关的方式配置 Docker 守护进程的守护进程标志和环境变量的推荐方法是什么？

    1.  使用 `ENV` 变量设置配置选项。

    2.  在 `/etc/docker/daemon.json` 中设置配置选项。

    3.  在 `/etc/default/docker` 中设置 `DOCKER_OPTS` 配置项。

    4.  使用 `docker config` 设置配置选项。

13. 如何在 Linux 中更改 Docker 守护进程的默认日志驱动？

    1.  在 `/etc/docker` 下的 `daemon.json` 中，将 `log-driver` 的值设置为该日志驱动的名称。

    2.  在运行容器时使用 `--log-driver` 标志。

    3.  在命令行中输入 `docker log driver set <driver name>`。

    4.  在 Linux 主机上安装一个日志代理。

## 答案

1.  D

2.  A

3.  B

4.  A

5.  B

6.  B 和 E

7.  A

8.  D

9.  B

10. D

11. B 和 C

12. B

13. D