# 18. 存储与卷测验

**注意**

请始终记得查看第 12 章“额外资源”部分列出的问题。

1. 下列哪个命令会显示特定容器的卷列表？

    1. `docker volume logs nginx --containers`

    2. `docker volume inspect nginx`

    3. `docker container logs nginx –volumes`

    4. `docker container inspect nginx`

2. 一个名为“test”的容器，它通过运行以下命令创建，并将结果存储在名为“vol”的卷中：`docker run -d –name test -v vol:/vol vote`。如何通过另一个名为“test2”的容器访问“vol”中的结果？

    1. `docker run -d --name test2 --volume test vote`

    2. `docker run -d --name test2 --mount test vote`

    3. `docker run -d –name test2 --volume vol vote`

    4. `docker run -d --name test2 --volumes-from test vote`

3. 你想将外部存储挂载到 Kubernetes Pod 中容器的特定文件系统路径。应该使用哪组正确的对象来实现此目的？

    1. Pod 规范中的 `storageClass`，填充了一个卷，该卷绑定到由 `persistentVolume` 定义的供应程序

    2. Pod 规范中的卷，填充了一个 `storageClass`，该 `storageClass` 绑定到由 `persistentVolume` 定义的供应程序

    3. Pod 规范中的 `persistentVolume`，填充了一个 `persistentVolumeClaim`，该 `persistentVolumeClaim` 绑定到由 `storageClass` 定义的卷

4. 如何挂载一个只读卷？

    1. `docker run -d --name=nginxtest --mount source=nginx-vol,destination=/usr/share/nginx/html,readonly nginx:latest`

    2. `docker run -d --name=nginxtest -v nginx-vol:/usr/share/nginx/html:ro nginx:latest`

    3. 以上全部

5. 生产环境应配置哪种 `devicemapper` 模式？

    1. `direct-lvm`

    2. `loop-lvm`

    3. `overlay-lvm`

    4. `aufs-lvm`

6. 哪种 `devicemapper` 模式使用回环并在生产前的初步测试中使用？

    1. `direct-lvm`

    2. `loop-lvm`

    3. `overlay-lvm`

    4. `aufs-lvm`

7. 下列哪个命令会导致容器退出后卷被自动删除？

    1. `docker container run --del -v /vol ubuntu`

    2. `docker container run --rm -v ubuntu`

    3. `docker container run --rm -v /vol ubuntu`

    4. `docker container run --remove -v /vol Ubuntu`

    5. B 和 C

8. 下列哪项构成了 Docker 引擎的生产就绪型 `devicemapper` 配置？

    1. 在 `devicemapper` 中创建一个卷组，并利用 `--dm.thinpooldev` Docker 守护进程选项指定该卷组。

    2. 使用 `xfs` 格式化一个分区，并将其挂载到 `/var/lib/docker`。

    3. 利用 `--storage-opt dm.directlvm_device` Docker 守护进程选项，指定一个块设备。

    4. 无需任何操作。`Devicemapper` 开箱即提供生产使用支持。

9. 一个 `persistentVolumeClaim` (`PVC`) 创建时带有 `storageClass: ""` 规范，且其大小要求无法被任何现有的 `persistentVolume` 满足。Kubernetes 将如何操作？

    1. 该 `PVC` 将保持未绑定状态，直到有一个满足 `PVC` 所有要求的 `persistentVolume` 变为可用。

    2. Kubernetes 将组合多个 PV 来满足 `PVC` 的要求。

    3. Kubernetes 将重新配置 SC。

    4. 即使可用 PV 的大小更小，该 `PVC` 也会被绑定到它。

10. 下列哪个命令会显示特定容器的卷列表？

    1. `docker container logs <container name> --volumes`

    2. `docker container inspect <container name>`

    3. `docker volume inspect <container name>`

    4. `docker volume logs <container name> --containers`

## 参考答案

1. D

2. D

3. A

4. C

5. A

6. B

7. E

8. C

9. A

10. B

索引 A, B Bob 的命令 C Cgroups ClusterIP 服务 容器化 容器端口绑定 `Dockerfile` `-p` 选项 服务/映射 D, E, F 数据访问对象 (`DAO`) 数据中心拓扑 DCA 考试要求 考试形式 考试部分 在线通过 监考考试 问题类型 注册链接/认证 离散选项多项选择 (`DOMC`) Docker 优势 版本 安装 Docker 认证助理 (`DCA`) Docker CE 到 Docker EE Docker 命令 `Docker commit` Docker 容器 Docker 内容信任 (`DCT`) 定义 示例 密钥 Docker 守护进程 Docker 引擎 Docker 企业版 (`Docker EE`) `Dockerfile` 命令 `ADD` 指令 `CMD` 指令 `COPY` 指令 `ENTRYPOINT` 指令 `ENV` 指令 `EXPOSE` 指令 `FROM` 指令 `MAINTAINER` 指令 `RUN` 指令 `USER` 指令 `VOLUME` 指令 `WORKDIR` 指令 层/元数据 多阶段镜像 Docker 流程 命令 容器 创建 生命周期 镜像 commit 创建 `Dockerfile` 拉取 推送 Docker Hub `Docker push` `docker secret` 子命令 Docker 服务 Docker 可信注册中心 (`DTR`) 代码 镜像 修剪 推送 扫描 不可变镜像 安装 安装, UCP 代码, 复制 Docker 守护进程 IP 地址 TLS 证书 验证 日志 Web UI G 图形用户界面 (`GUI`) H 宿主机 I 镜像 创建/管理/注册中心 测验 DevOps `Dockerfile` 指令 健康检查, `Dockerfile` 操作系统 Redis 容器 `Inspect` 命令 J Java 内容/代码 创建 栈 `docker-compose` 文件 探索, 浏览器 SSH 堆栈 `YML` 文件 Tomcat 服务 K Kubernetes 网络 标准 服务 `YAML` 文件 存储 Kubernetes 清单 `YAML` 文件 应用 守护进程 部署 `docker-compose up` 密钥 链接 命名空间 副本 结果 `web-front` 服务 规范 投票 `web-front` L 日志驱动 M 微服务 *对比* 单体 Mirantis Kubernetes 引擎 (`MKE`) `Mynet` N 命名空间 .NET 电子书 资源, 工具 教程 网络地址转换 (`NAT`) 网络 桥接网络 容器 桥接/主机/无 桥接网络 IP 网络 列表 沙箱 容器 Kubernetes `YAML` 多主机网络连接 覆盖网络 覆盖流量 已发布端口 Swarm 参见 Swarm 网络 Windows *对比* Linux O 编排器 管理设置 开发到生产 调度器 选择 P, Q `PersistentVolumeClaim` (`PVC`) Python `app.py` 制作, 容器 `Dockerfile` Docker 网络 镜像, 构建 千克 转为 磅 localhost 清单 错误 网络 部分 `requirements.txt` 测试 Windows *对比* Linux R 注册中心 复制 *对比* 全局服务 基于角色的访问控制 (`RBAC`) 集合, 创建 定义 授予, 创建 授予 角色, 创建 主体, 创建 S `--secret` 标志 安全 DCT 秘密 未签名镜像 已验证镜像 服务模式 标准输入 (`STDIN`) 存储/卷 容器 设备映射器 模式 Kubernetes Pod 测试 Swarm 集群 管理/工作节点 副本 Swarm `docker-compose` `YAML` 文件 `build` 关键字 示例投票应用 密钥 Swarm 模式集群 Swarm 网络 数据中心拓扑 Docker 游乐场 初始化 加入命令 `macvlan` 驱动 管理节点 管理器 覆盖驱动 端口发布模式 副本 复制 *对比* 全局服务 运行 工作节点 Swarm 服务 T 传输层安全 (`TLS`) U UCP 审计日志 通用控制平面 (`UCP`) 添加节点 集群, 创建 Hyper-V 管理器 `kubectl` 二进制 `curl` 命令 安装 输出 验证 Kubernetes CLI 客户端包 SCP 错误 ZIP 文件 许可证 挂载 问题 节点, 创建 共享资源 Swarm 初始化 用户界面 (`UI`) 版本 2.2.9 3.0.0 3.3.0 虚拟机 用户自定义桥接网络 容器 创建 检查 `mynet` Ping V, W, X, Y, Z 虚拟 IP (`VIP`) 虚拟化 虚拟机 (`VM`) 卷 纯数据 临时 *对比* 文件系统 持久 `Dockerfile` `docker volume ls` 验证 `-v` 选项