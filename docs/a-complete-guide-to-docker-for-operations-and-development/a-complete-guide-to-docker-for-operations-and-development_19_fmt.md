# 16. 网络测验

**注意**

请始终记得查阅第 12 章“额外资源”部分所列出的问题。

1.  如何创建一个可从其宿主机网络访问的容器？

    1.  使用 `network attach` 在桥接网络上访问该容器。

    2.  使用 `--link` 在桥接网络上访问该容器。

    3.  使用 `EXPOSE` 或 `--publish` 在桥接网络上访问该容器。

2.  哪种网络驱动允许你在容器之间启用多主机网络连接？

    1.  `macvlan`、`ipvlan` 和 `overlay`

    2.  `bridge`、用户自定义、`host`

    3.  `bridge`、`macvlan`、`ipvlan`、`overlay`

    4.  `host`、`macvlan`、`overlay`、用户自定义

3.  如何确保服务任务之间的 overlay 网络流量是加密的？

    1.  `docker network create -d overlay -o encrypted=true <network-name>`

    2.  在 `docker-compose` 文件的网络部分，添加 `encrypted: 'yes'`，如下代码所示：

    ```
    networks:
    frontend:
    backend:
    payment:
    driver: overlay
    encrypted: 'yes'
    ```

    3.  `docker network create -d overlay –secure`

    4.  `docker service create --network <network-name> --encrypted <service-name>`

    5.  答案 A 和 B

4.  如何获取容器的已发布端口？

    1.  `docker container inspect`

    2.  `docker port`

    3.  `docker container ls`

    4.  以上所有

5.  判断题

    1.  对

    2.  错

6.  以下 Kubernetes YAML 描述了一个 ClusterIP 服务，服务流量从哪个端口路由到带有 `app: nginx` 标签的随机 Pod 的哪个端口？

    1.  从 `8080` 到 `80`

    2.  从 `8080` 到 `81`

    3.  从 `8080` 到 `5000`

    4.  从 `80` 到 `8080`

    ```
    apiversion: v1
    kind: Service
    metadata:
    name: app
    spec:
    type: clusterIP
    selector:
    app: nginx
    ports:
    - port: 8080
    targetport: 80
    - port: 5000
    targetport: 81
    ```

7.  关于在创建新容器时使用 `-P` 选项，以下哪项是正确的？

    1.  Docker 将每个暴露的容器端口绑定到宿主机接口上的一个随机端口。

    2.  Docker 向容器授予扩展权限。

    3.  Docker 将每个暴露的容器端口绑定到指定宿主机接口上的一个随机端口。

    4.  Docker 将每个暴露的容器端口与宿主机上的相同端口绑定。

8.  关于 overlay 网络，以下哪项是正确的？

    1.  Overlay 网络仅在您创建 overlay 网络的管理节点上创建。

    2.  当您创建 overlay 网络时，会在所有集群节点上创建 overlay 网络。

    3.  Overlay 网络首先在管理节点上创建。然后，一旦任务被调度到特定的工作节点上，它们就会在该工作节点上创建。

    4.  Overlay 网络仅在管理节点上创建。

9.  判断题：要使连接到桥接网络上的容器在宿主机外部可访问，您可以使用 `EXPOSE` 或 `--publish` 来访问桥接网络上的容器。

    1.  对

    2.  错

10. 以下 Kubernetes YAML 将阻止哪种流量？

    1.  从缺少 `tier: backend` 标签的 Pod 发往带有 `tier:frontend` 标签的 Pod 的请求

    2.  从缺少 `tier: frontend` 标签的 Pod 发往带有 `tier:backend` 标签的 Pod 的请求

    3.  从缺少 `tier: backend` 标签的 Pod 发往带有 `tier:backend` 标签的 Pod 的请求

    4.  从缺少 `tier: frontend` 标签的 Pod 发往带有 `tier:frontend` 标签的 Pod 的请求

    ```
    apiversion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
    name: app
    namespace: app
    spec:
    podSelector:
    matchLabels:
    tier: frontend
    ingress:
    -from:
    -podSelector:
    matchLabels:
    tier: backend
    ```

11. 判断题：要使连接到桥接网络上的容器在宿主机外部可访问，您可以使用 `network connect` 来访问桥接网络上的容器。

## 答案

1.  A

2.  A

3.  B

4.  A

5.  A

6.  B

7.  C

8.  A

9.  E

10. D