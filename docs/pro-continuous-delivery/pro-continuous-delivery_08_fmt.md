# Kubernetes 仪表盘

Kubernetes 仪表盘是一个网页，我们可以通过它获取整个集群的信息。例如：运行中的 Pod、服务、工作节点、系统指标等信息。

1.  要在客户端机器上启用仪表盘，请执行以下命令。这将会在 `localhost` 的 `9090` 端口上提供 Kubernetes 仪表盘访问。见图 6-21。

    ![A429849_1_En_6_Fig21_HTML.jpg](img/A429849_1_En_6_Fig21_HTML.jpg)

    图 6-21。

    `kubectl proxy` 命令

    ```
    kubectl proxy --port=9090
    ```

2.  要访问仪表盘，请在浏览器中输入以下链接。

    ```
    http://localhost:9090/api/v1/proxy/namespaces/kube-system/services/kube-dns
    ```

3.  Kubernetes 仪表盘的外观如图 6-22 所示。

    ![A429849_1_En_6_Fig22_HTML.jpg](img/A429849_1_En_6_Fig22_HTML.jpg)

    图 6-22。

    Kubernetes 仪表盘

4.  从左侧菜单中，点击“命名空间”。您会看到以下两个命名空间：`default` 和 `kube-system`。如图 6-23 所示，所有 Kubernetes 集群相关的 Pod 都在 `kube-system` 命名空间下运行。我们即将创建的所有 Jenkins Slave Pod 将在 `default` 命名空间下运行。您可以点击任意一个命名空间以查看更多详情。

    ![A429849_1_En_6_Fig23_HTML.jpg](img/A429849_1_En_6_Fig23_HTML.jpg)

    图 6-23。

    命名空间列表

5.  从左侧菜单中，点击“节点”（图 6-24）。您可以看到所有三个节点（1 个主节点和 2 个工作节点）。点击其中任意一个以查看该节点的更多详情。

    ![A429849_1_En_6_Fig24_HTML.jpg](img/A429849_1_En_6_Fig24_HTML.jpg)

    图 6-24。

    节点列表

6.  我已点击了工作节点 1（`172.17.4.201`）。如图 6-25 所示，我们可以查看 CPU 使用率和内存使用率，以及该节点的一些其他详细信息。

    ![A429849_1_En_6_Fig25_HTML.jpg](img/A429849_1_En_6_Fig25_HTML.jpg)

    图 6-25。

    节点指标 - CPU 和内存使用率

7.  继续向下滚动，可以看到分配给该节点的硬件资源。还有一个关于内存、磁盘等状况的板块，如图 6-26 所示：

    ![A429849_1_En_6_Fig26_HTML.jpg](img/A429849_1_En_6_Fig26_HTML.jpg)

    图 6-26。

    节点指标 - 资源、状况和 Pod

8.  从左侧菜单中，点击“Pod”。如您所见，我们在 `default` 命名空间下没有运行任何节点（图 6-27）。但是，您将在这里找到所有正在运行的节点及其统计数据。

    ![A429849_1_En_6_Fig27_HTML.jpg](img/A429849_1_En_6_Fig27_HTML.jpg)

    图 6-27。

    空的 Pod 部分

9.  从左侧菜单中，点击“密钥”。如图 6-28 所示，我们可以看到一个默认的密钥令牌。稍后我们建立 Jenkins 与 Kubernetes 集群之间的通信时需要它。点击该令牌。

    ![A429849_1_En_6_Fig28_HTML.jpg](img/A429849_1_En_6_Fig28_HTML.jpg)

    图 6-28。

    默认令牌

10. 在打开的页面上，您将找到关于该密钥令牌的一些详细信息，如图 6-29 所示。

    ![A429849_1_En_6_Fig29_HTML.jpg](img/A429849_1_En_6_Fig29_HTML.jpg)

    图 6-29。

    默认令牌 - 详情

11. 在“数据”部分，点击令牌（眼睛图标）以取消隐藏令牌值。令牌值将如图 6-30 所示显示。

    ![A429849_1_En_6_Fig30_HTML.jpg](img/A429849_1_En_6_Fig30_HTML.jpg)

    图 6-30。

    取消隐藏令牌

12. 复制令牌值并妥善保管。我们将在下一节中用到它。

## 为 Jenkins 安装 Kubernetes 插件

要使 Jenkins 与 Kubernetes 通信，我们需要为 Jenkins 安装 Kubernetes 插件。

1.  在 Jenkins 仪表盘中，点击“管理 Jenkins” ➤ “插件管理” ➤ “可选插件”（标签页）。

    1.  使用“过滤”字段搜索 `kubernetes`（图 6-31）。

        ![A429849_1_En_6_Fig31_HTML.jpg](img/A429849_1_En_6_Fig31_HTML.jpg)

        图 6-31。

        Kubernetes 插件

    2.  列出后，选择 `kubernetes` 插件，然后点击“安装完成后重启”按钮。

    3.  安装完成后，如有需要，请重启 Jenkins。

## 为 Kubernetes 集群创建凭证

我们需要在 Jenkins 内为 Kubernetes 集群添加凭证，以验证 Jenkins 与 Kubernetes 之间的连接。

1.  在 Jenkins 仪表盘中，点击“凭证” ➤ “系统” ➤ “全局凭证 (不受限制)”（图 6-32）。

    ![A429849_1_En_6_Fig32_HTML.jpg](img/A429849_1_En_6_Fig32_HTML.jpg)

    图 6-32。

    Jenkins 内的 Kubernetes 凭证

2.  在打开的页面上，点击“添加凭证”。

    1.  在“类型”字段下，选择“OpenShift OAuth 令牌”。

    2.  在“令牌”字段下，粘贴我们之前从 Kubernetes 仪表盘复制的令牌密钥。

    3.  分别在“ID”和“描述”字段下添加一个 ID 和一些描述。

    4.  完成后点击“确定”按钮。

### 配置 Kubernetes 插件

现在，我们来配置 Jenkins 中的 Kubernetes 集群设置。

1.  在 Jenkins 仪表盘中，点击 `Manage Jenkins` ➤ `Configure System`。

2.  进入 `Configure System` 页面后，向下滚动到 `Cloud` 部分（图 6-33）。

    1.  点击 `Add a new cloud` 按钮，并从可用选项中选择 `Kubernetes`。

        ![A429849_1_En_6_Fig33_HTML.jpg](img/A429849_1_En_6_Fig33_HTML.jpg)

        图 6-33。添加 Kubernetes 云

    2.  您会看到大量可配置的选项（图 6-34）。不过，为使本节内容简洁，我们将只关注基本配置。

        ![A429849_1_En_6_Fig34_HTML.jpg](img/A429849_1_En_6_Fig34_HTML.jpg)

        图 6-34。配置基本 Kubernetes 设置

    3.  在 `Name` 字段中为新的云添加一个名称。

    4.  在 `Kubernetes URL` 字段中添加 Kubernetes 集群的 URL。在我们的案例中，它是 `https://172.17.4.101:443/`。

    5.  确保勾选 `Disable https certificate check` 选项。否则，你需要将 Kubernetes 服务器证书填入 `Kubernetes server certificate key` 字段。

    6.  在 `Kubernetes Namespace` 字段中添加 `default`。

    7.  从 `Credentials` 字段的下拉菜单中选择合适的凭据。

3.  务必在 `Container Cleanup Timeout` 字段中添加一个合适的值。我选择添加 `30 min`（图 6-35）。`Container Cleanup Timeout` 定义了 Jenkins 内部列出 Kubernetes 容器的保留时间。

    ![A429849_1_En_6_Fig35_HTML.jpg](img/A429849_1_En_6_Fig35_HTML.jpg)

### 图 6-35. 容器清理超时

4.  在`Images`部分，点击`Add Pod Template`按钮，并选择`Kubernetes Pod Template`，如图 6-36 所示。

    ![A429849_1_En_6_Fig36_HTML.jpg](img/A429849_1_En_6_Fig36_HTML.jpg)

    **图 6-36.** 添加 Kubernetes Pod 模板

5.  您将看到更多的选项（图 6-37）。

    1.  使用`Name`字段为您的 Kubernetes Pod 模板添加一个名称。**注意：** 为您的 Kubernetes Pod 模板添加一个不含空格的名称。

    2.  在`Labels`字段下添加一个标签。该标签将用于我们的 Jenkins Pipeline 来连接运行在 Kubernetes 集群上的 Jenkins Slave（Docker 容器）。

    3.  其余字段保留默认值。

        ![A429849_1_En_6_Fig37_HTML.jpg](img/A429849_1_En_6_Fig37_HTML.jpg)

        **图 6-37.** 配置 Pod 模板

    4.  在`Containers`字段下，点击`Add Container`按钮，并选择`Container Template`（图 6-38）。

        ![A429849_1_En_6_Fig38_HTML.jpg](img/A429849_1_En_6_Fig38_HTML.jpg)

        **图 6-38.** 添加容器模板

    5.  您将再次看到大量用于配置 Docker 镜像的选项。参见图 6-39。

        ![A429849_1_En_6_Fig39_HTML.jpg](img/A429849_1_En_6_Fig39_HTML.jpg)

        **图 6-39.** 配置容器模板

    6.  使用`Name`字段为您的容器模板添加一个名称。**注意：** 为您的容器模板添加一个不含空格的名称。

    7.  在`Docker Image`字段中添加`jenkinsci/jnlp-slave`。这是 Docker Hub 上提供的 Jenkins Docker 镜像。

    8.  其余字段保留默认值。

6.  点击页面底部的`Apply`和`Save`按钮。

#### 配置全局安全

请按照以下步骤修改 Jenkins 内部的 TCP 端口设置。这些设置对于允许 Jenkins 在 Kubernetes 集群上生成容器至关重要。

1.  在 Jenkins 仪表盘中，点击`Manage Jenkins` ➤ `Configure global security`。

2.  在`Configure Global Security`页面（图 6-40），确保 JNLP 代理的 TCP 端口设置为`Random`。

    ![A429849_1_En_6_Fig40_HTML.jpg](img/A429849_1_En_6_Fig40_HTML.jpg)

    **图 6-40.** 配置 JNLP 代理的 TCP 端口

3.  点击`Agent protocols…`按钮并选择所有协议。如图 6-41 所示。

    ![A429849_1_En_6_Fig41_HTML.jpg](img/A429849_1_En_6_Fig41_HTML.jpg)

    **图 6-41.** 配置代理协议

### 创建 Jenkins Pipeline

完成所有配置后，我们就可以在 Kubernetes 集群上运行 Jenkins CI pipeline 了。请按照以下步骤创建并测试 Jenkins pipeline：

1.  在 Jenkins 仪表盘中，点击`New Item`。

    1.  选择 Jenkins 作业类型为`Pipeline`（图 6-42）。

        ![A429849_1_En_6_Fig42_HTML.jpg](img/A429849_1_En_6_Fig42_HTML.jpg)

        **图 6-42.** 配置 Jenkins Pipeline

    2.  在`Enter an item name`字段中，为您的 Jenkins pipeline 添加一个名称。

    3.  点击`OK`按钮，进入配置新的 Jenkins pipeline。

2.  在 Jenkins pipeline 配置页面上，向下滚动到`Build Triggers`部分，并勾选`GitHub hook trigger for GITScm polling`选项。

3.  进一步向下滚动到`Pipeline`部分。

4.  在`Definition`选项下，您可以选择`Pipeline script from SCM`。

    1.  为`SCM`字段选择`Git`。

    2.  在`Repository URL`下添加您的 GitHub 仓库 URL。

    3.  在`Credentials`字段下选择 GitHub 凭据（可以是 GitHub 用户名密码或用于访问 GitHub 账户的 SSH 密钥对，需预先存储为 Jenkins 凭据）。

    4.  点击`Save`按钮保存配置。

5.  在 Jenkins 仪表盘中，点击`Manage Jenkins` ➤ `Configure System`。

6.  向下滚动到`GitHub`部分，点击`Re-register hooks for all jobs`按钮。这将为我们的新 Jenkins pipeline 在 GitHub 上创建所有必要的 Webhook。

7.  务必修改 GitHub 仓库中的`Jenkinsfile`内容。将其替换为以下代码：

```
node('kubernetes') {
checkout scm
stage('build') {
withMaven(maven: 'Default Maven') {
/* .. some comment .. */
sh 'mvn clean install'
}
}
}
```

**注意：** 这与本章前面使用的代码相同。唯一的区别在于节点名称。之前的代码是 `docker`，这里是 `kubernetes`。我还删除了第 4 行的 `jdk: 'Default Java'`。这是因为 Docker 镜像 `jenkinsci/jnlp-slave` 已经安装了 Java 容器。

8.  如图 6-43 所示，我正在修改 DockerHub 上的 `Jenkinsfile`。

    ![A429849_1_En_6_Fig43_HTML.jpg](img/A429849_1_En_6_Fig43_HTML.jpg)

    **图 6-43.** 修改 Jenkinsfile

9.  然后我通过添加注释提交更改。参见图 6-44。

    ![A429849_1_En_6_Fig44_HTML.jpg](img/A429849_1_En_6_Fig44_HTML.jpg)

    **图 6-44.** 提交更改

#### 运行 Jenkins Pipeline

当你提交更改时，Jenkins pipeline 就会被触发。如图 6-45 所示，Jenkins 需要花费一些时间在 Kubernetes 上（使用 Docker 镜像 `jenkinsci/jnlp-slave`）创建并配置 Jenkins Slave。

![A429849_1_En_6_Fig45_HTML.jpg](img/A429849_1_En_6_Fig45_HTML.jpg)

**图 6-45.** Jenkins Pipeline 运行中

快速切换到 Kubernetes Dashboard 并查看 Pods 区域。稍等片刻，你会看到一个新的 pod 正在被创建，如图 6-46 所示。

![A429849_1_En_6_Fig46_HTML.jpg](img/A429849_1_En_6_Fig46_HTML.jpg)

**图 6-46.** Jenkins Slave 的 Pod 正在创建中

一旦 Pod 完全就绪，其状态会变为 Running，如图 6-47 所示。

![A429849_1_En_6_Fig47_HTML.jpg](img/A429849_1_En_6_Fig47_HTML.jpg)

**图 6-47.** Jenkins Slave 的 Pod 处于运行状态

回到你的 Jenkins dashboard，进入 `Manage Jenkins` ➤ `Manage Nodes`。你会看到 Kubernetes pod 被列为一个 Jenkins Slave（图 6-48）。

![A429849_1_En_6_Fig48_HTML.jpg](img/A429849_1_En_6_Fig48_HTML.jpg)

**图 6-48.** Jenkins 中列出的 Kubernetes pod

检查你的 Jenkins pipeline。此时它应该已经成功完成。在 Jenkins pipeline 的控制台输出中，你应该能看到运行该构建的 Kubernetes pod 名称，如图 6-49 所示。

![A429849_1_En_6_Fig49_HTML.jpg](img/A429849_1_En_6_Fig49_HTML.jpg)

图 6-49. 显示 Kubernetes pod 的 Jenkins 日志

Jenkins pipeline 完成之后不久，Kubernetes Jenkins Slave 就会从可用节点列表中消失（图 6-50）。

![A429849_1_En_6_Fig50_HTML.jpg](img/A429849_1_En_6_Fig50_HTML.jpg)

图 6-50. Kubernetes pod 从节点列表中消失

## 总结

在本章中，我们学习了如何将 Docker 和 Kubernetes 与 Jenkins 结合使用，以在动态供应的构建代理（Docker 容器）上运行构建。

在下一章中，我们将学习使用 Jenkins 和 GitHub 进行预测试提交（Pre-tested commits）。