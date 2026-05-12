# 使用 Jenkins 构建和测试容器

在本节中，我们将学习如何使用 Jenkins CI 进行 Dockerfile 构建。你需要以下设置来使用 Jenkins 自动化 Docker 构建。

1. 一台 Jenkins 服务器
2. 已在你的笔记本电脑上配置了 Github 帐户，用于推送和更新用于构建的 Dockerfile。

![](img/00156.jpeg)

*图 8-2：使用 Jenkins 构建和测试容器*

## 设置 Jenkins 服务器

你可以手动设置 Jenkins 服务器，也可以使用 Chef 社区 cookbook 进行自动安装。在本节中，你将学习如何在 RHEL 服务器上手动安装 Jenkins。按照以下步骤设置 Jenkins 服务器。

1. 登录服务器并更新服务器仓库。

```
sudo yum update
```

2. Jenkins 需要在服务器上安装 Java。因此，如果你使用的是已有 Java 的服务器，请跳至步骤 3，否则使用以下命令安装 Java。

```
sudo yum install java-1.6.0-openjdk
```

3. 安装 Java 后，验证 Java 版本，然后继续下一步。
4. 使用以下命令将 Jenkins 仓库添加到服务器。

```
wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
```

注意：如果 RHEL 服务器没有 `wget` 工具，请使用以下命令安装它。

```
yum install wget
```

5. 添加仓库密钥。

```
rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key
```

6. 安装 Jenkins。

```
sudo yum install Jenkins
```

7. 安装后，将 Jenkins 添加到启动项，以便在重启服务器时自动启动。

```
sudo chkconfig Jenkins on
```

8. 启动 Jenkins 服务。

```
sudo service start Jenkins
```

9. 默认情况下，Jenkins UI 监听 8080 端口。你可以使用公网 IP 后跟 8080 端口号来访问 Jenkins Web UI，例如：`54.34.45.56:8080`。

![](img/00157.jpeg)

## Github 设置

你需要配置一个版本控制系统来配置 Docker 的 Jenkins 构建。在本演示中，我们将使用 github 作为版本控制系统。我们将使用之前测试过的 Apache 静态网站的 Dockerfile 和文件。

我们的演示需要以下初始配置。

1. 一个 Github 帐户，其 SSH 密钥已配置到你的开发环境中。
2. github 上有一个 Apache 仓库，其中包含从你的开发环境推送的 Dockerfile 和文件。

## 配置 Dockerfile 构建 Jenkins

在 Jenkins 服务器上安装 git 插件，以便在更新后的代码和 Dockerfile 推送到 github 时自动进行 Docker 构建。你可以从 Jenkins 仪表板中的“管理 Jenkins”选项安装此插件。按照以下步骤为 Apache 容器创建一个构建任务。

1. 在 Jenkins 仪表板中，点击“创建新任务”选项，选择自由风格项目并将其命名为 `apache`。

![](img/00158.jpeg)

2. 在源代码管理选项下，选择 git 并从 github 复制 Apache 的仓库 URL。

![](img/00159.jpeg)

3. 在构建触发器部分，选择“轮询 SCM”选项。在这里你可以指定轮询你的 github 仓库以检查代码更改的间隔。如果你将所有值都设为星号，Jenkins 将每分钟轮询一次以检查 github 仓库的状态。

![](img/00160.jpeg)

4. 在构建部分，选择“执行 shell”选项，并将以下 shell 脚本复制到文本框中。

```
echo '>>> 获取旧容器 ID'
CID=$(sudo Docker ps | grep "apache-website" | awk '{print $1}')
echo $CID
echo '>>> 从 Dockerfile 构建新镜像'
sudo Docker build -t="apache" . | tee /tmp/Docker_build_result.log
RESULT=$(cat /tmp/Docker_build_result.log | tail -n 1)
if [[ "$RESULT" != *成功构建* ]];
then
  exit -1
fi
echo '>>> 停止旧容器'
if [ "$CID" != "" ];
then
  sudo Docker stop $CID
fi
echo '>>> 重启 Docker'
sudo service Docker.io restart
sleep 5
echo '>>> 启动新容器'
sudo Docker run -p 80:80 -d apache
echo '>>> 清理镜像'
sudo Docker images | grep "^<none>" | head -n 1 | awk 'BEGIN { FS = "[ \t]+" } { print $3 }'  | while read -r id ; do
sudo Docker rmi $id
done
```

上述 shell 脚本执行以下操作：

1. 获取旧容器 ID（如果有）。
2. 从 Dockerfile 构建 Apache 镜像。
3. 如果正在运行，则停止旧的 `apache-website` 容器。
4. 重启 Docker 服务。
5. 创建一个新的 `apache-website` 容器，并将端口 80 映射到主机。
6. 删除所有中间镜像。

![](img/00161.jpeg)

7. 点击保存，然后通过点击侧边栏中的“立即构建”选项启动构建过程。Jenkins 将从你提供的 github URL 复制 Dockerfile 和其他内容到其工作空间。构建过程开始后，你可以从侧边栏的“构建历史”选项查看状态。

![](img/00162.jpeg)

8. 构建完成后，你可以使用状态选项检查你的任务状态。如下方图片所示，蓝色按钮表示构建成功，红色表示构建失败。

![](img/00163.jpeg)

9. 你还可以使用“控制台输出”选项查看控制台输出，以了解 shell 脚本在后端的执行情况。此选项有助于通过了解执行脚本时出错的地方来调试构建过程。

![](img/00164.jpeg)

如上图所示，我们的第一次构建成功了，你可以使用 Web 浏览器在端口 80 上查看应用程序。你可以通过更新 Dockerfile 或网站文件并将其推送到 github 来测试构建设置。

Jenkins 将把更新的代码获取到其工作空间，构建一个新的镜像，并从中创建一个新的容器。你可以通过浏览器查看应用程序来查看所有更改。

对于持续部署，你可以创建一个新任务，并根据 Apache 任务的状态触发它。部署方式有多种。

例如：

1. 你可以使用 Chef Jenkins 插件来配置一个新的带有 Docker 主机的实例，并部署成功构建的 Dockerfile。
2. 你可以将成功构建的新镜像推送到 Docker Hub，并从部署服务器触发 `docker pull`。

