# 6. 使用容器进行分布式构建

在本章中，我们将学习如何将 Docker 与 Jenkins 结合使用，以按需配置 Jenkins 从节点。接下来，我们将学习如何将 Kubernetes 与 Jenkins 结合使用，以按需配置跨多个 Docker 主机运行的 Jenkins 从节点，从而创建一个可扩展的构建集群来运行构建。

## 使用 Docker 进行分布式构建

在本节中，我们将学习如何使用 Docker 容器作为 Jenkins 从节点（构建代理）来运行我们的 CI 流水线。这些 Docker 容器（构建代理）将在 CI 流水线运行时创建；构建将在容器内执行，一旦构建完成，Docker 容器将被销毁。

为了实现这一点，我们需要一个 Jenkins 主节点（可以在任何平台上运行：Docker、Windows、Linux、云等）。我们还需要一个 Docker 服务器。关于如何搭建 Docker 服务器，请参阅第 4 章的“在 Ubuntu 上安装 Docker”部分。

确保你的 Jenkins 主节点能够通过 Github 插件与 GitHub 通信。请参阅第 5 章的“从 Jenkins 自动管理 Webhook”部分。

我们还可能需要在 Jenkins 主节点上配置 Java、Git 和 Maven。请参阅第 5 章的“配置 Java、Git 和 Maven”部分。

### 启用 Docker 远程 API

Jenkins（通过 Docker 插件）将使用 Docker 远程 API 与 Docker 服务器通信。Docker 远程 API 允许外部应用程序使用 REST API 与 Docker 服务器通信。Docker 远程 API 还可用于获取 Docker 服务器中所有正在运行的容器的信息。

要启用 Docker 远程 API，我们需要修改 Docker 的配置文件。根据你的操作系统版本以及你在机器上安装 Docker 的方式，你可能需要选择正确的配置文件进行修改。下面展示了两种适用于 Ubuntu 的方法。

#### 修改 docker.conf 文件

按照以下步骤修改 `docker.conf` 文件。这些配置对于允许 Jenkins 与 Docker 主机通信非常重要。

1. 登录到你的 Docker 服务器，确保你拥有 `sudo` 权限。

2. 执行以下命令来编辑 `docker.conf` 文件：

    ```
    sudo nano /etc/init/docker.conf
    ```

3. 在 `docker.conf` 文件中，找到包含 `DOCKER_OPTS=` 的行。注意：你会在 `docker.conf` 文件中的两个位置找到 `DOCKER_OPTS=` 变量。第一个在预启动脚本部分，第二个在后启动脚本部分。请使用预启动脚本部分中的 `DOCKER_OPTS=`。

4. 将 `DOCKER_OPTS` 的值设置为：

    ```
    DOCKER_OPTS='-H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock'
    ```

5. 上述设置将把 Docker 服务器绑定到 Unix 套接字以及 TCP 端口 4243。`0.0.0.0` 使 Docker 引擎接受来自任何位置的连接。注意：如果你希望 Docker 服务器仅接受来自 Jenkins 服务器的连接，请将 `0.0.0.0` 替换为你的 Jenkins 服务器 IP。

6. 使用以下命令重启 Docker 服务器：

    ```
    sudo service docker restart
    ```

7. 要检查配置是否生效，请执行以下操作：

    ```
    curl -X GET http://<Docker-Server-IP>:4243/images/json
    ```

注意：上述命令将列出你的 Docker 服务器上存在的所有镜像（如果有的话）。

#### 修改 docker.service 文件

按照以下步骤修改 `docker.service` 文件。

1. 执行以下命令来编辑 `docker.service` 文件：

    ```
    sudo nano /lib/systemd/system/docker.service
    ```

2. 在 `docker.service` 文件中，找到包含 `ExecStart=` 的行。

3. 将 `ExecStart=` 的值设置如下：

    ```
    ExecStart=/usr/bin/docker daemon -H fd:// -H tcp://0.0.0.0:4243
    ```

4. 上述设置将把 Docker 服务器绑定到 Unix 套接字以及 TCP 端口 4243。`0.0.0.0` 使 Docker 引擎接受来自任何位置的连接。注意：如果你希望 Docker 服务器仅接受来自 Jenkins 服务器的连接，请将 `0.0.0.0` 替换为你的 Jenkins 服务器 IP。

5. 执行以下命令以使 Docker 守护进程注意到修改后的配置：

    ```
    systemctl daemon-reload
    ```

6. 使用以下命令重启 Docker 服务器：

    ```
    sudo service docker restart
    ```

7. 要检查配置是否生效，请执行以下操作：

    ```
    curl -X GET http://<Docker-Server-IP>:4243/images/json
    ```

注意：上述命令将列出你的 Docker 服务器上存在的所有镜像（如果有的话）。

### 安装 Docker 插件

为了即时创建 Docker 容器（构建代理），我们需要为 Jenkins 安装 Docker 插件。请按以下步骤操作：

1. 在 Jenkins 仪表盘中，点击 **Manage Jenkins** ➤ **Manage Plugins** ➤ **Available**（标签页）。你将进入 Jenkins 的插件管理页面。

2. 在“Filter”过滤字段中输入 `Docker Plugin`，如图 6-1 所示。

    ![A429849_1_En_6_Fig1_HTML.jpg](img/A429849_1_En_6_Fig1_HTML.jpg)

    **图 6-1.** 安装 Docker 插件

3. 从列表中选择 Docker 插件，并点击 **Install without restart** 按钮。

4. 如果需要，重启 Jenkins。

### 配置 Docker 插件

现在我们已经安装了 Docker 插件，让我们来配置它。

1. 在 Jenkins 仪表盘中，点击 **Manage Jenkins** ➤ **Configure System**。

2. 进入“Configure System”页面后，向下滚动到“Cloud”部分（图 6-2）。

    1. 点击 **Add a new cloud** 按钮，并从可用选项中选择 **Docker**。

    2. 在出现的页面上，你会发现许多可配置的设置。

    3. 使用 **Name** 字段为你的 Docker 服务器命名。

    4. 在 **Docker URL** 字段中添加你的 Docker 服务器 URL。

    5. 点击 **Test Connection** 按钮，检查 Jenkins 是否能够与 Docker 服务器通信。

        ![A429849_1_En_6_Fig2_HTML.jpg](img/A429849_1_En_6_Fig2_HTML.jpg)

        **图 6-2.** 配置 Docker 插件以与 Docker 服务器通信

    6. 在页面末尾，点击 **Apply** 和 **Save** 按钮。我们稍后将返回此处进行进一步配置。

### 创建用于生成 Docker 容器（Jenkins 从节点）的 Docker 镜像

启用 Docker 远程 API 使得 Jenkins 与 Docker 服务器之间的通信成为可能。现在我们需要在 Docker 服务器上准备一个 Docker 镜像，Jenkins 将利用这个镜像动态创建 Docker 容器（Jenkins 从节点）。请按以下步骤操作：

1. 登录到您的 Docker 服务器，执行以下命令查看可用的 Docker 镜像。

    ```
    sudo docker images
    ```

2. 从下方示意图可以看出，我的 Docker 服务器上已有两个 Docker 镜像（`ubuntu` 和 `hello-world`）。

3. 如果您的 Docker 服务器是全新安装的系统，此时将看不到任何镜像。

4. 我们将基于 `ubuntu` Docker 镜像构建一个自用镜像。为此，请使用以下命令下载 Ubuntu 的 Docker 镜像。

    ```
    docker pull ubuntu
    ```

注：您可以在`https://hub.docker.com/`上找到更多不同操作系统的 Docker 镜像。

5. 下载完成后，再次执行`sudo docker images`命令。此时您应该会看到如图 6-3 所示的 Ubuntu Docker 镜像。

![A429849_1_En_6_Fig3_HTML.jpg](img/A429849_1_En_6_Fig3_HTML.jpg)

图 6-3. 列出 Docker 镜像

6. 现在我们将为 Ubuntu Docker 镜像升级所有构建所需的应用程序，具体如下：

   1. Java 开发工具包（最新版）

   2. Git

   3. Maven

   4. 用于登录 Docker 容器的用户账户

   5. `sshd`（用于接受 SSH 连接）

7. 执行以下命令，使用 Ubuntu Docker 镜像运行一个 Docker 容器。这将创建一个容器并打开其 bash shell。

```
sudo docker run -i -t ubuntu /bin/bash
```

8. 现在，就像在普通 Ubuntu 机器上一样安装所有必需的应用程序。首先创建用户`jenkins`。

   1. 执行以下命令并按照图 6-4 所示的步骤创建用户。

![A429849_1_En_6_Fig4_HTML.jpg](img/A429849_1_En_6_Fig4_HTML.jpg)

图 6-4. 创建用户

```
adduser jenkins
```

2. 使用切换用户命令验证新用户：

```
su jenkins
```

9. 输入`exit`切换回`root`用户。

10. 接下来安装 SSH 服务器。按顺序执行以下命令。

```
apt-get update
apt-get install openssh-server
mkdir /var/run/sshd
```

11. 然后使用以下命令安装 Git：

```
apt-get install git
```

12. 使用以下命令安装 Java 开发工具包。（如果您已在 Jenkins 中配置了 Java，可跳过此步骤。详见第 5 章“配置 Java、Git 和 Maven”部分。）

```
apt-get install openjdk-8-jdk
```

13. 使用以下命令安装 Maven。（如果您已在 Jenkins 中配置了 Maven，可跳过此步骤。详见第 5 章“配置 Java、Git 和 Maven”部分。）

```
apt-get install maven
```

14. 然后输入`exit`退出容器。

15. 我们需要保存（提交）对 Docker 容器所做的所有更改。

    1. 通过列出所有非活动容器，获取我们刚操作过的容器的`容器 ID`，如图 6-5 所示。

![A429849_1_En_6_Fig5_HTML.jpg](img/A429849_1_En_6_Fig5_HTML.jpg)

图 6-5. 列出非活动容器

```
sudo docker ps -a
```

2. 记下`容器 ID`，然后执行以下命令以提交我们所做的更改。

```
sudo docker commit
```

3. 我已将容器命名为`maven-build-slave-0.1`，如图 6-6 所示：

![A429849_1_En_6_Fig6_HTML.jpg](img/A429849_1_En_6_Fig6_HTML.jpg)

图 6-6. Docker 提交命令

    4. 提交更改后，将创建一个新的 Docker 镜像。

    5. 执行以下 Docker 命令列出镜像。

```
sudo docker images
```

6. 您可以看到，我们新建的 Docker 镜像名为`maven-build-slave-0.1`（图 6-7）。现在我们将配置 Jenkins 服务器，使其使用该 Docker 镜像创建 Jenkins 从节点（构建代理）。

![A429849_1_En_6_Fig7_HTML.jpg](img/A429849_1_En_6_Fig7_HTML.jpg)

图 6-7. 列出 Docker 镜像

### 在 Jenkins 中添加访问 Docker 容器的凭据

请按以下步骤在 Jenkins 中添加凭据，使其能够与 Docker 进行通信。

1. 在 Jenkins 仪表盘中，导航至 **凭据** > **系统** > **全局凭据（无限制）**。

2. 点击左侧菜单中的 **添加凭据** 链接，创建新凭据（图 6-8）。

![A429849_1_En_6_Fig8_HTML.jpg](img/A429849_1_En_6_Fig8_HTML.jpg)

图 6-8. 在 Jenkins 中创建凭据

   1. 将类型选为 **用户名和密码**。

   2. 将 **范围** 字段保持默认值。

   3. 在 **用户名** 字段中添加 Docker 镜像的用户名（本例中为`jenkins`）。

   4. 在 **密码** 字段中添加密码。

   5. 在 **ID** 字段中添加标识符，并在 **描述** 字段中添加相关描述。

   6. 完成后点击 **确定** 按钮。

### 更新 Jenkins 中的 Docker 设置

请按以下步骤更新 Docker 设置。

1. 在 Jenkins 仪表盘中，点击 **管理 Jenkins** > **系统配置**。

2. 向下滚动至 **云** 部分（图 6-9）。

![A429849_1_En_6_Fig9_HTML.jpg](img/A429849_1_En_6_Fig9_HTML.jpg)

图 6-9. 配置 Docker 插件设置

3. 在 **云** 部分，点击 **添加 Docker 模板** 按钮，选择 **Docker 模板**。

   1. 系统会显示许多可配置的选项。为简化演示，我们只关注关键设置。

   2. 在 **Docker 镜像** 字段中输入我们之前创建的 Docker 镜像名称。本例中为`maven-build-slave-0.1`。

   3. 在 **标签** 字段中添加标签。Jenkins 流水线将通过该标签识别 Docker 容器。我添加了标签`docker`。

   4. **启动方式** 应选择 **Docker SSH 计算机启动器**。

   5. 在 **凭据** 字段中选择我们为访问 Docker 容器创建的凭据。

   6. 其余选项保持默认值。

   7. 完成后，点击 **应用**，然后点击 **保存**。

### 创建 Jenkins 流水线

所有配置就绪后，我们就可以在 Docker 容器上运行 Jenkins 持续集成流水线了。请按以下步骤创建并测试 Jenkins 流水线：

1. 在 Jenkins 仪表盘中，点击 **新建任务**。

   1. 将 Jenkins 任务类型选为 **流水线**。

   2. 在 **输入任务名称** 字段中，为新的 Jenkins 流水线添加名称。

   3. 点击 **确定** 按钮，继续配置新的 Jenkins 流水线。

2. 进入 Jenkins 流水线配置页面后，向下滚动至 **构建触发器** 部分，勾选 **GitHub hook trigger for GITScm polling** 选项。

3. 继续向下滚动至 **流水线** 部分。

4. 在 **定义** 选项中，您可以选择 **流水线脚本** 或 **来自 SCM 的流水线脚本**。

### 使用 Pipeline 脚本

请按照以下步骤创建流水线脚本。

1. 如果你选择了“Pipeline 脚本”，则将以下代码粘贴到“脚本”字段下。

```
node(docker) {
stage('scm') {
checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'github-jenkins-ssh-key', url: 'git@github.com:pro-continuous-delivery/hello-world-example.git']]])
}
stage('build') {
withMaven(jdk: 'Default Java', maven: 'Default Maven') {
sh 'mvn clean install'
}
}
}
```

注意：上述代码与我们在第 5 章“Jenkins 中的 Pipeline 语法选项”一节中使用的代码相同。唯一的区别在于节点名称。之前的代码中为 `master`，此处为 `docker`。在上述代码中，请相应地修改 `credentialsId` 和 `url` 的值。

2. 直接跳转到“触发构建”部分。

### 使用来自 SCM 的 Pipeline 脚本

如果你选择了“来自 SCM 的 Pipeline 脚本”（图 6-10），请执行以下操作：

1. 为“SCM”字段选择 Git 作为选项。

   1. 在“仓库 URL”下，添加你的 GitHub 仓库 URL。

   2. 在“凭据”字段下，选择用于 GitHub 的凭据（可以是访问 GitHub 账号的用户名和密码，或者存储在 Jenkins 中的 SSH 密钥对形式的凭据）。

      ![A429849_1_En_6_Fig10_HTML.jpg](img/A429849_1_En_6_Fig10_HTML.jpg)

      图 6-10. 在 Jenkins Pipeline 中配置 SCM 设置

   3. 点击**保存**按钮以保存配置。

2. 从 Jenkins 仪表板，点击**管理 Jenkins** ➤ **配置系统**。

3. 一直滚动到 GitHub 区域，然后点击**重新注册所有作业的钩子**按钮。这将为我们的新 Jenkins 流水线在 GitHub 上创建所有必要的 Webhook。

4. 确保修改 GitHub 仓库中 `Jenkinsfile` 内的代码。将其替换为以下内容：

```
node(docker) {
checkout scm
stage('build') {
withMaven(jdk: 'Default Java', maven: 'Default Maven') {
sh 'mvn clean install'
}
}
}
```

注意：上述代码与我们在第 5 章“使用 Jenkins”一节中使用的代码相同。唯一的区别在于节点名称。之前的代码中为 `master`，此处为 `docker`。

### 触发构建

请按照以下步骤在 Jenkins 中触发构建。

1. 通过 Jenkins 流水线页面上的**立即构建**按钮触发构建。

2. 当 Jenkins 流水线仍在运行时，请快速从浏览器访问以下链接：`http://<Jenkins server IP>:8080/computer/`。

3. 你会看到一个节点（docker 容器）被列出，过一段时间后它会消失（具体取决于构建代码所需的时间）。

4. 访问链接 `http://<Jenkins server IP>:8080/docker-plugin/`，你应该会看到如图 6-11 所示的内容。以下是 Jenkins 中配置的 Docker 服务器列表；在我们的示例中只有一个服务器。

   1. 点击我们拥有的可用 Docker 服务器。

   2. 在结果页面上，你将看到所有正在运行的 Docker 容器和 Docker 镜像的详细信息，如图 6-12 所示。

      ![A429849_1_En_6_Fig12_HTML.jpg](img/A429849_1_En_6_Fig12_HTML.jpg)

      图 6-12. Jenkins 中的 Docker 容器和镜像列表

   ![A429849_1_En_6_Fig11_HTML.jpg](img/A429849_1_En_6_Fig11_HTML.jpg)

   图 6-11. Docker 服务器列表

5. 从 Jenkins 流水线页面，点击**控制台输出**。你将看到如图 6-13 所示的构建日志。从日志中可以看出，构建是在 Docker 容器内运行的。

   ![A429849_1_En_6_Fig13_HTML.jpg](img/A429849_1_En_6_Fig13_HTML.jpg)

   图 6-13. Jenkins 流水线构建日志

## 使用 Kubernetes 进行分布式构建

Kubernetes 是一个开源工具，可以管理包括 Docker 容器在内的容器。它作为一个主机集群（多个管理节点和工作节点）运行。Kubernetes 可以在其集群上运行和调度应用程序容器。它还可以对容器进行扩展、复制和负载均衡。

Kubernetes 与我们之前在第 3 章中用于创建高可用 Jenkins 环境的 CoreOS Container Linux 非常相似。使用 Kubernetes 也可以实现相同的目标。然而，在本章中，我们将使用 Kubernetes 来创建按需运行的 Jenkins 从节点，这些从节点以 Docker 容器的形式运行。

为了实现这一点，我们将首先创建一个 Kubernetes 集群。然后，我们将配置 Jenkins 以使用 Kubernetes 插件与 Kubernetes 集群通信。最后，我们将创建一个 Jenkins 流水线，该流水线将在 Kubernetes 集群上运行的 Docker 容器中执行构建。

### 搭建 Kubernetes 集群

有多种平台可以搭建 Kubernetes，包括云平台、本地虚拟机和裸机。为了简化演示，我选择在 Vagrant 上搭建 Kubernetes。对于 Jenkins 来说，我们的 Kubernetes 集群在何处以及如何运行并不重要。

#### 前提条件

我在一台运行 Ubuntu 16.04 的机器上执行此练习。我的机器上安装了以下工具：

```
Vagrant（最新版）
VirtualBox（最新版）
Git
```

关于安装 Vagrant 和 VirtualBox 的步骤，请参见第 3 章中的“安装 Vagrant”和“安装 VirtualBox”部分。

#### 安装 Kubectl

`kubectl` 用于与 Kubernetes 集群通信（使用 Kubernetes API）以管理集群。安装它非常简单。

1. 使用以下命令获取 Linux 的 `kubectl` 二进制文件：

```
curl -O https://storage.googleapis.com/kubernetes-release/release/v1.5.2/bin/linux/amd64/kubectl
```

2. 确保该二进制文件可执行：

```
chmod +x kubectl
```

3. 使用以下命令将其移动到你的 `PATH` 目录中；这样我们就可以从任何位置执行 `kubectl` 命令了：

```
mv kubectl /usr/local/bin/kubectl
```

#### 克隆 coreos-kubernetes 仓库

请按照以下步骤克隆 `coreos-kubernetes` 仓库。

1. 执行以下命令，从 GitHub 克隆 `coreos-kubernetes` 仓库。

```
git clone https://github.com/coreos/coreos-kubernetes.git
```

2. 进入以下目录并列出其中的文件，如图 6-14 所示。

   ![A429849_1_En_6_Fig14_HTML.jpg](img/A429849_1_En_6_Fig14_HTML.jpg)

   图 6-14. 文件和实用工具列表

   1. `Vagrantfile` 包含了使用 VirtualBox 创建 Kubernetes 集群的指令。

   2. 默认情况下，`Vagrantfile` 会创建一个包含一个主节点、一个工作节点和一个 etcd 节点的 Kubernetes 集群。但是，你也可以选择使用自己的规范创建 Kubernetes 集群。为此，我们需要使用 `config.rb.sample` 文件（使用前请将 `config.rb.sample` 重命名为 `config.rb`）。

```
cd coreos-kubernetes/multi-node/vagrant
ls -lrt
```

#### 启动 Kubernetes 集群

我们将对 `config.rb.sample` 文件稍作修改，以创建 1 个主节点、2 个工作节点和 1 个 etcd 节点。

1.  使用 `mv` 命令将 `config.rb.sample` 文件重命名为 `config.rb` 文件：

```
mv config.rb.sample config.rb
```

2.  使用 `nano` 或 `vi` 编辑器打开 `config.rb` 文件进行编辑：

```
nano config.rb
```

3.  将 `config.rb` 文件的内容修改为如下所示。如你所见，我选择创建了两个工作节点。

```
$update_channel="alpha"
$controller_count=1
$controller_vm_memory=1024
$worker_count=2
$worker_vm_memory=2048
$etcd_count=1
$etcd_vm_memory=512
```

4.  运行以下 `vagrant` 命令来启动 Kubernetes 集群。Vagrant 配置这些机器需要一段时间，具体时间取决于你的网络速度。

```
vagrant up
```

5.  一旦 Vagrant 配置好所有集群节点，列出 Kubernetes 集群节点的状态（这是 Vagrant 节点的状态，请注意是 Kubernetes 集群）。参见图 6-15。

![A429849_1_En_6_Fig15_HTML.jpg](img/A429849_1_En_6_Fig15_HTML.jpg)

图 6-15. Vagrant 虚拟机列表

- 我们可以看到 Vagrant 创建了四个虚拟机（`e1`、`c1`、`w1` 和 `w2`）。
- `e1` 是 etcd 节点，`c1` 是 Kubernetes 管理节点，`w1` 和 `w2` 是工作节点。

```
vagrant status
```

6. 使用你喜欢的编辑器打开 `kubeconfig` 文件。你会找到以下三个部分，如图 6-16 所示。

![A429849_1_En_6_Fig16_HTML.jpg](img/A429849_1_En_6_Fig16_HTML.jpg)

图 6-16. `kubeconfig` 文件

- **clusters**

```
clusters:
- cluster:
  certificate-authority: ssl/ca.pem
  server: https://172.17.4.101:443
  name: vagrant-multi-cluster
```

`clusters:` 部分包含 Kubernetes 集群的完全限定 URL（`https://172.17.4.101:443`）以及集群的证书颁发机构。集群有一个名称（`vagrant-multi-cluster`），此名称在集群内部使用。

- **contexts**

```
contexts:
- context:
  cluster: vagrant-multi-cluster
  namespace: default
  user: vagrant-multi-admin
  name: vagrant-multi
```

`context:` 部分定义了一个命名的集群、用户和命名空间，用于使用提供的认证信息和命名空间向指定集群发送请求。这三者都是可选的；指定一个仅包含集群、用户或命名空间其中一项的上下文，或者不指定任何项，都是有效的。未指定的值，或在加载的 `kubeconfig` 中没有对应条目的命名值（例如，如果上下文为上述 `kubeconfig` 文件指定了一个 `pink-user`），将被替换为默认值。

- **current-context**

```
current-context: federal-context
```

`current-context:` 部分是集群、用户、命名空间元组的昵称或‘键’，当 `kubectl` 从此文件加载配置时，默认会使用这个键。

- **users**

```
users:
- name: vagrant-multi-admin
  user:
    client-certificate: ssl/admin.pem
    client-key: ssl/admin-key.pem
    current-context: vagrant-multi
```

`users:` 部分定义了用于向 Kubernetes 集群进行身份验证的客户端凭证。用户有一个名称（昵称），在 `kubeconfig` 加载/合并后，该名称充当其在用户条目列表中的键。可用的凭证是 `client-certificate`、`client-key`、`token` 和 `username/password`。

主要部分是：`clusters`、`context` 和 `users`。

7. 要从 `kubeconfig` 文件加载集群配置，请执行以下命令：

```
export KUBECONFIG="${KUBECONFIG}:$(pwd)/kubeconfig"
kubectl config use-context vagrant-multi
```

8. 你将得到响应：

```
Switched to context "vagrant-multi."
```

9. 执行以下命令检查集群的状态。Kubernetes 应用程序将在集群节点上下载所有必要的应用程序；因此，它可能需要一段时间才能准备就绪。参见图 6-17 所示的响应。

![A429849_1_En_6_Fig17_HTML.jpg](img/A429849_1_En_6_Fig17_HTML.jpg)

图 6-17. Kubernetes 集群正在启动

```
kubectl get nodes
```

10. 一段时间后，你应该会看到如下界面，如图 6-18 所示。

    - 从上图中我们可以看到主节点以及两个工作节点的状态。
    - `172.17.4.101` 是主节点，状态为 `STATUS:Ready`， `SchedulingDisabled`。这意味着主节点仅被保留用于在工作节点上配置和管理容器。主节点上不会有任何容器在运行。

![A429849_1_En_6_Fig18_HTML.jpg](img/A429849_1_En_6_Fig18_HTML.jpg)

图 6-18. Kubernetes 集群启动并运行

11. 要检查我们 Kubernetes 集群正在运行的配置，请执行以下命令。这将显示当前的 `kubeconfig` 设置，如图 6-19 所示。

![A429849_1_En_6_Fig19_HTML.jpg](img/A429849_1_En_6_Fig19_HTML.jpg)

图 6-19. 正在使用的配置

```
kubectl config view
```

12. 我们也可以使用 `cluster-info` 命令获取关键的集群信息：

```
kubectl cluster-info
```

13. 从输出（图 6-20）中我们可以看到 Kubernetes 仪表板的链接。但是我们无法从我们的客户端机器访问该链接。

![A429849_1_En_6_Fig20_HTML.jpg](img/A429849_1_En_6_Fig20_HTML.jpg)

图 6-20. `kubectl cluster-info`