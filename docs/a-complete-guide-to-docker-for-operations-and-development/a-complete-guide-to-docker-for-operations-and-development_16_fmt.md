# 13. 编排测验

注意：请始终记得查看第 12 章“附加资源”部分列出的问题。

1. 在 swarm 模式集群的上下文中，以下哪项描述了一个节点？

   1. 参与 swarm 的物理机

   2. 参与 swarm 的 Docker 引擎实例

   3. 参与 swarm 的虚拟机

2. 两个 Pod 具有相同的标签 `app: dev`。一个标签选择器匹配 `app: dev` 会匹配这两个 Pod 吗？

   1. 会的，如果这些 Pod 中的所有容器都通过了它们的 `livenessProbes` 和 `readinessProbes` 检查

   2. 会的，如果声明标签选择器时这两个 Pod 已经存在

   3. 会的，如果这些 Pod 与承载标签选择器的对象位于同一个 Kubernetes 命名空间中

   4. 会的，如果这些 Pod 与承载标签选择器的对象位于同一个 Kubernetes 命名空间中，并且声明标签选择器时这两个 Pod 已经存在

3. 以下哪个命令将创建一个仅使用 UDP 监听端口 53 的 swarm 服务？

   1. `docker service create --name dns-cache -p 53:53/udp dns-cache`

   2. `docker service create --name dns-cache -p 53:53 --service udp dns-cache`

   3. `docker service create --name dns-cache -p 53:53 ..constraint networking.protocol.udp=true dns-cache`

   4. `docker service create --name dns-cache -p 53:53 --udp dns-cache`

4. 创建一个名为 `http` 的新服务后，你注意到该服务未注册为健康状态。如何通过命令行查看该服务的历史任务列表？

   1. `docker inspect http`

   2. `docker service inspect http`

   3. `docker service ps http`

   4. `docker ps http`

5. 以下哪些模式可用于 Docker swarm 服务的服务发现？（选择两项）

   1. 使用 `--endpoint-mode vip` 的虚拟 IP（VIP）

   2. 使用 `--endpoint-mode overlay` 的覆盖网络

   3. 使用 `--endpoint-mode dnsrr` 的 DNS 轮询

   4. 使用 `--endpoint-mode ingress` 的入站模式

   5. 使用 `--endpoint-mode nat` 的网络地址转换（NAT）

6. 你创建了一个名为 `http` 的新服务，并发现它未注册为健康状态。命令 `docker service ps http` 是否能让你查看该服务的历史任务列表？

   1. 能

   2. 不能

7. 当 swarm 集群中有七个管理节点时，它们应如何分布在三个数据中心或可用区中？

   1. 5-1-1

   2. 3-2-2

   3. 3-3-1

   4. 4-2-1

8. Docker 服务 `web` 以扩展因子 1（副本数 = 1）运行。Bob 打算使用命令 `docker service update --replicas=3 web`。Alice 打算使用命令 `docker service scale web=3`。这两个命令的结果有何不同？

   1. Bob 的命令导致错误。Alice 的命令将 `web` 服务的副本数更新为 3。

   2. Bob 的命令仅更新了服务定义，但未启动任何新副本。Alice 的命令实际增加了 `web` 服务的规模。

   3. Bob 的命令将 `web` 服务的副本数更新为 3。Alice 的命令导致错误。

   4. Bob 和 Alice 的命令结果完全相同，都是 `web` 服务的 3 个实例。

9. 你刚刚在一个节点上执行了 `docker swarm leave`。在同一个节点上运行什么命令可以确认它已离开集群？

   1. `docker node ls`

   2. `docker system info`

   3. `docker system status`

   4. `docker system status`

10. 设置 swarm 的 Docker 命令是什么？

    1. `docker swarm init`

    2. `docker swarm create`

    3. `docker init swarm`

    4. `docker create swarm`

11. 哪种服务模式用于将服务的单个任务部署到每个节点？

    1. 复制模式（Replicated）

    2. 全局模式（Global）

    3. 通用模式（Universal）

    4. 分布式模式（Distributed）

## 答案

1. B

2. D

3. A

4. B

5. A 和 C

6. B

7. B

8. D

9. B

10. A

11. B