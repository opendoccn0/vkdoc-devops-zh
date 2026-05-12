# 8. 使用 Jenkins 流水线实现持续交付

在本章中，我们将学习如何使用 Jenkins 以及与之相关的必要 DevOps 工具链来实现持续交付。我们将从安装和配置 Artifactory 和 SonarQube 开始本章。接着，我们将为集成测试和性能测试环境创建 Docker 镜像。为简洁起见，本章我们只涉及两种类型的测试；然而，在实际应用中，你可以使用多个 Docker 镜像来描述你将使用的所有测试环境。本章将使用表 8-1 中描述的工具演示持续交付。不过，你也可以选择其他工具。

表 8-1. 持续交付工具链

| 使用的工具 | 用途 | 替代工具 |
| --- | --- | --- |
| Jenkins | 持续交付的主要编排器 | Teamcity, Atlassian Bamboo, ThoughtWorks Go…（可能支持也可能不支持流水线即代码选项） |
| Artifactory | 用于存储构建产物的二进制仓库 | Sonatype Nexus… |
| SonarQube | 执行静态代码分析 | Squale, Kalistick, MetrixWare, Cast… |
| Apache Jmeter | 执行性能测试 | LoadRunner, Testing Anywhere… |
| Junit | 执行单元测试和集成测试 | 根据项目代码的不同，列表非常庞大… |
| Maven | 构建 Java 项目 | Ant, MSBuild (.net, c#, c++)… |
| GitHub | 版本控制仓库 | Git, Bitbucket, SVN, Mercurial… |
| Docker | 按需配置 Jenkins 从属节点 | Kubernetes, Amazon EC2… |

## 设置 Artifactory 服务器

在接下来的部分中，我们将学习以下内容：

*   在 Ubuntu 上安装 Artifactory 服务器
*   在 Artifactory 内创建通用仓库
*   在 Jenkins 内创建用于访问 Artifactory 的用户凭证
*   安装并配置适用于 Jenkins 的 Artifactory 插件

### 安装和配置 Artifactory

在接下来的部分中，我们将在 Ubuntu 16.04 上设置 Artifactory。

#### 安装 Java 并设置 `JAVA_HOME` 路径

按照以下步骤安装 Java。

1.  更新包索引：

    ```
    sudo apt-get update
    ```

2.  接下来，安装 Java。以下命令将安装 Java 运行时环境（JRE）。

    ```
    sudo apt-get install default-jre
    ```

3.  要设置 `JAVA_HOME` 环境变量，首先获取 Java 安装位置。通过执行以下命令来完成此操作。你应看到如图 8-1 所示的响应。

    ![A429849_1_En_8_Fig1_HTML.jpg](img/A429849_1_En_8_Fig1_HTML.jpg)

    图 8-1. 可用的 Java 安装列表

    ```
    update-java-alternatives -l
    ```

4.  复制结果路径并更新 `/etc/environment` 文件中的 `JAVA_HOME` 变量，如下所示：

    ```
    JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-amd64"
    ```

#### 下载 Artifactory 包

按照以下步骤下载 Artifactory 包。

1.  从链接 [`https://www.jfrog.com/open-source/`](https://www.jfrog.com/open-source/) 下载最新版本的 Artifactory 安装包。  
2.  将归档包解压到你的主目录（`$HOME`）。

    ```
    unzip Jfrog-artifactory-oss-5.1.0.zip -d $HOME/
    ```

3.  进入解压后的文件夹并列出其内容。

    ```
    cd $HOME/artifactory-oss-5.1.0
    ls -lrt
    ```

注意

`bin/` 文件夹包含所有用于安装和启动 Artifactory 的脚本。`logs/` 文件夹包含 Artifactory 的日志。



#### 启动 Artifactory 服务器

按以下步骤启动 Artifactory 服务器。

1.  切换到 `$HOME/artifactory-oss-5.1.0/bin/` 文件夹并运行 `installService.sh` 脚本。

    ```
    sudo ./installService.sh
    ```

2.  执行上述命令将得到以下输出。

    ```
    Installing artifactory as a Unix service that will run as user artifactory
    Installing artifactory with home /home/ubuntu/artifactory-oss-5.1.0
    Creating user artifactory...creating... DONE
    Checking configuration link and files in /etc/opt/jfrog/artifactory...
    Moving configuration dir /home/ubuntu/artifactory-oss-5.1.0/etc /home/ubuntu/artifactory-oss-5.1.0/etc.original...creating the link and updating dir... DONE
    Creating environment file /etc/opt/jfrog/artifactory/default...creating... DONE
    ** INFO: Please edit the files in /etc/opt/jfrog/artifactory to set the correct environment
    Especially /etc/opt/jfrog/artifactory/default that defines ARTIFACTORY_HOME, JAVA_HOME and JAVA_OPTIONS
    Initializing artifactory service with update-rc.d... DONE
    Setting file permissions... DONE
    ************ SUCCESS ****************
    Installation of Artifactory completed
    Please check /etc/opt/jfrog/artifactory, /home/ubuntu/artifactory-oss-5.1.0/tomcat and /home/ubuntu/artifactory-oss-5.1.0 folders
    Please check /etc/init.d/artifactory startup script
    ```

3.  使用以下任一命令启动 Artifactory 服务（图 8-2）：

    ![A429849_1_En_8_Fig2_HTML.jpg](img/A429849_1_En_8_Fig2_HTML.jpg)

    图 8-2. Artifactory 运行状态

    ```
    sudo service artifactory start
    ```

    （或）

    ```
    sudo /etc/init.d/artifactory start
    ```

    （或）

    ```
    sudo systemctl start artifactory
    ```

4.  你可以通过执行以下任一命令来检查 Artifactory 的安装情况：

    ```
    service artifactory check
    ```

    （或）

    ```
    /etc/init.d/artifactory check
    ```

    （或）

    ```
    sudo ./artifactoryctl check
    ```

5.  使用以下链接访问 Artifactory 仪表盘：

    ```
    http://:8081/artifactory
    ```

6.  Artifactory 服务器的默认登录凭据为：

    ```
    username: admin
    password: password
    ```

#### 重置默认凭据

按以下步骤重置 Artifactory 凭据。

1.  在 Artifactory 仪表盘中，点击**欢迎，admin** ➤ **编辑个人资料**。
2.  在**当前密码**字段中输入当前密码，然后点击**解锁**按钮。
3.  在结果页面的**个人设置**下，添加你的电子邮件 ID 和新凭据。
4.  完成后，点击**保存**按钮。

#### 在 Artifactory 中创建仓库

在接下来的章节中，我们将在 Artifactory 内部创建一个通用仓库。该仓库将用于存储构建产物。

1.  在 Artifactory 仪表盘中，点击左侧菜单中的**管理** ➤ **仓库** ➤ **本地**，如图 8-3 所示。

    ![A429849_1_En_8_Fig3_HTML.jpg](img/A429849_1_En_8_Fig3_HTML.jpg)

    图 8-3. 在 Artifactory 中创建本地仓库

2.  结果页面将显示当前所有可用的本地仓库，如图 8-4 所示。

    ![A429849_1_En_8_Fig4_HTML.jpg](img/A429849_1_En_8_Fig4_HTML.jpg)

    图 8-4. 所有本地仓库列表

3.  点击右上角的**新建**按钮来创建一个新的本地仓库（图 8-4）。
4.  将出现一个弹出窗口，其中包含可供选择的各种仓库类型列表。如下图所示，选择**通用**类型（图 8-5）。

    ![A429849_1_En_8_Fig5_HTML.jpg](img/A429849_1_En_8_Fig5_HTML.jpg)

    图 8-5. 选择各种仓库类型的选项。

5.  在**仓库键***字段下添加一个值来为你的仓库命名，如图 8-6 所示。

    ![A429849_1_En_8_Fig6_HTML.jpg](img/A429849_1_En_8_Fig6_HTML.jpg)

    图 8-6. 命名我们的新本地仓库

6.  完成后，点击**保存并完成**按钮。
7.  现在我们就有了新的本地仓库，如图 8-7 所示。

    ![A429849_1_En_8_Fig7_HTML.jpg](img/A429849_1_En_8_Fig7_HTML.jpg)

    图 8-7. 我们新创建的本地仓库

#### 在 Jenkins 中添加 Artifactory 凭据

按以下步骤在 Jenkins 中创建凭据以与 Artifactory 通信。

1.  在 Jenkins 仪表盘中，点击**凭据** ➤ **系统** ➤ **全局凭据（无限制）**。
2.  点击左侧菜单中的**添加凭据**链接，以创建一个新凭据（图 8-8）。

    ![A429849_1_En_8_Fig8_HTML.jpg](img/A429849_1_En_8_Fig8_HTML.jpg)

    图 8-8. 在 Jenkins 中添加 Artifactory 凭据

    1.  选择**类型**为**用户名与密码**。
    2.  将**作用域**字段保留为默认值。
    3.  在**用户名**字段下添加 Artifactory 用户名。
    4.  在**密码**字段下添加密码。
    5.  在**ID**字段下添加一个 ID，并在**描述**字段下添加一些描述。
    6.  完成后点击**确定**按钮。

#### 安装 Artifactory 插件

按以下步骤为 Jenkins 安装 Artifactory 插件。

1.  在 Jenkins 仪表盘中，点击**管理 Jenkins** ➤ **管理插件** ➤ **可选插件**（选项卡）。你将进入 Jenkins 管理插件页面。
2.  在**筛选**字段中输入“Artifactory”，如图 8-9 所示。

    ![A429849_1_En_8_Fig9_HTML.jpg](img/A429849_1_En_8_Fig9_HTML.jpg)

    图 8-9. 安装 Artifactory 插件

3.  从列表中选择**Artifactory 插件**，并点击**不重启安装**按钮。
4.  如有需要，重启 Jenkins。

#### 配置 Artifactory 插件

现在我们已经安装了 Artifactory 插件，让我们来配置它。

1.  在 Jenkins 仪表盘中，点击**管理 Jenkins** ➤ **配置系统**。
2.  进入**配置系统**页面后，向下滚动到 **Artifactory** 部分。
3.  在 **Artifactory** 部分下，点击**添加**按钮。
    1.  将呈现以下配置设置，如下所示。
    2.  使用**服务器 ID** 字段为你的 Artifactory 服务器命名。
    3.  在 **URL** 字段下输入 Artifactory 服务器 URL。
    4.  在**默认部署者凭据**下添加 Artifactory 凭据，如图 8-10 所示。

        ![A429849_1_En_8_Fig10_HTML.jpg](img/A429849_1_En_8_Fig10_HTML.jpg)

        图 8-10. 配置 Artifactory 插件

    5.  点击**测试连接**按钮以测试 Jenkins 与 Artifactory 的连接。
4.  完成后，点击页面底部的**保存**按钮以保存设置。

## 设置 SonarQube 服务器

在接下来的章节中，我们将学习以下内容：

1.  在 Ubuntu 上安装 SonarQube 服务器
2.  在 SonarQube 中创建项目
3.  为 Jenkins 安装和配置 SonarQube 插件

### 安装与配置 SonarQube

在接下来的章节中，我们将在 Ubuntu 16.04 上设置 SonarQube。请确保已安装最新版本的 Java 并设置了 `JAVA_HOME` 路径。



### 安装 Java 并设置 `JAVA_HOME` 路径

按照以下步骤安装 Java。

1. 更新软件包索引：
   ```
   sudo apt-get update
   ```

2. 接下来，安装 Java。以下命令将安装 Java 运行时环境（JRE）。
   ```
   sudo apt-get install default-jre
   ```

3. 要设置 `JAVA_HOME` 环境变量，首先获取 Java 安装位置。通过执行以下命令来完成此操作。您将得到如图 8-11 所示的响应。
   ![A429849_1_En_8_Fig11_HTML.jpg](img/A429849_1_En_8_Fig11_HTML.jpg)
   图 8-11. 可用 Java 安装列表
   ```
   update-java-alternatives -l
   ```

4. 复制生成的路径，并在 `/etc/environment` 文件中更新 `JAVA_HOME` 变量，如下所示：
   ```
   JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-amd64"
   ```

#### 下载 SonarQube 软件包

按照以下步骤下载 SonarQube 软件包。

1. 使用链接下载最新版本的 SonarQube 安装包：[`https://www.sonarqube.org/downloads/`](https://www.sonarqube.org/downloads/)
2. 将压缩包解压到您的主目录（`$HOME`）中。
   ```
   unzip sonarqube-5.6.6.zip -d $HOME/
   ```
3. `cd` 到解压后的文件夹并列出其内容。
   ```
   cd $HOME/sonarqube-5.6.6
   ```

**注意：** `bin/` 文件夹包含所有用于安装和启动 SonarQube 的脚本。`logs/` 文件夹包含 SonarQube 的日志。

#### 启动 SonarQube 服务器

按照以下步骤启动 SonarQube 服务器。

1. 进入 `$HOME/sonarqube-5.6.6/bin/linux-x86-64/` 目录。（在当前示例中，我们在 64 位 Linux 操作系统上启动 SonarQube。）
   ```
   cd $HOME/sonarqube-5.6.6//bin/linux-x86-64/
   ```

2. 运行 `sonar.sh` 脚本来启动 SonarQube，如下所示。
   ```
   ./sonar.sh start
   ```

3. 使用以下链接访问 SonarQube 仪表盘：
   ```
   http://:9000
   ```

4. SonarQube 服务器的默认登录凭据为：
   ```
   用户名：admin
   密码：admin
   ```

#### 重置默认凭据并生成令牌

按照以下步骤重置凭据并生成令牌。

1. 在仪表盘上，依次单击**Administrator** ➤ **My Account** ➤ **Security**（选项卡）。
2. 在打开的页面上的 **Change password** 部分中，执行以下操作：
   1. 在 **Old Password** 字段中添加旧密码（`admin`）。
   2. 在 **New Password** 字段中添加新密码。
   3. 在 **Confirm Password** 字段中再次输入新密码以确认。
   4. 完成后，单击 **Change Password** 按钮。
3. 同一个页面上有一个生成令牌的选项。Jenkins 可以使用此令牌访问 SonarQube。请执行以下步骤来生成新令牌。
   1. 在安全页面上找到 **Tokens** 部分（图 8-12）。
      ![A429849_1_En_8_Fig12_HTML.jpg](img/A429849_1_En_8_Fig12_HTML.jpg)
      图 8-12. 在 SonarQube 中创建令牌
   2. 在 **Tokens** 部分下，使用 **Generate Tokens** 字段为新令牌添加名称，然后单击 **Generate** 按钮。
   3. 将生成一个新令牌，如下所示。
   4. 保存此令牌，稍后将会用到。

#### 在 SonarQube 中创建项目

在以下部分中，我们将在 SonarQube 内创建一个项目。该项目将用于显示我们示例项目的静态代码分析结果。

1. 在 SonarQube 仪表盘上，依次单击 **Administration** ➤ **Projects** ➤ **Management**。
2. 在打开的页面上，单击 **Create Project** 按钮。
3. 在弹出的窗口中，执行以下操作（图 8-13）：
   ![A429849_1_En_8_Fig13_HTML.jpg](img/A429849_1_En_8_Fig13_HTML.jpg)
   图 8-13. 在 SonarQube 中创建项目
   1. 在 **Name** 字段下添加名称。
   2. 在 **Key** 字段下添加密钥。
   3. 单击 **Create** 按钮。
4. 您可以在 **Project Management** 页面上看到新创建的项目，如图 8-14 所示。
   ![A429849_1_En_8_Fig14_HTML.jpg](img/A429849_1_En_8_Fig14_HTML.jpg)
   图 8-14. 在 SonarQube 中新建的项目

#### 为 Sonar 安装 Build Breaker 插件

Build Breaker 插件是一个 SonarQube 插件。此插件允许持续集成系统（Jenkins）在“质量门”条件不满足时强制使 Jenkins 构建失败。

要安装 build breaker 插件，请登录 SonarQube 服务器，并按照以下步骤操作：

1. 在下载插件之前，请先参考兼容性表。这将有助于我们下载正确的插件版本。兼容性表可在以下链接中找到：[`https://github.com/SonarQubeCommunity/sonar-build-breaker`](https://github.com/SonarQubeCommunity/sonar-build-breaker)
2. 从以下链接下载 build breaker 插件：[`https://github.com/SonarQubeCommunity/sonar-build-breaker/releases`](https://github.com/SonarQubeCommunity/sonar-build-breaker/releases)
3. 进入临时目录并使用以下命令下载 build breaker 插件：
   ```
   cd /tmp
   wget https://github.com/SonarQubeCommunity/sonar-build-breaker/releases/download/2.1/sonar-build-breaker-plugin-2.1.jar
   ```
4. 将下载的 `sonar-build-breaker-plugin-2.1.jar` 文件放置到 `C:\Program Files\sonarqube-5.6.6\extensions\plugins` 位置。
   ```
   cp sonar-build-breaker-plugin-2.1.jar /home/ubuntu/sonarqube-5.6.6/extensions/plugins/
   ```
5. 重启 SonarQube。
   ```
   cd $HOME/sonarqube-5.6.6/bin/linux-x86-64
   ./sonar.sh restart
   ```
6. 成功重启后，前往 SonarQube 仪表盘并以 `admin` 身份登录。
7. 从菜单选项中单击 **Administration** 链接。
8. 在管理页面上，您将在 **CATEGEORY** 侧边栏下找到 **Build Breaker** 选项，如图 8-15 所示，无需进行任何操作。
   ![A429849_1_En_8_Fig15_HTML.jpg](img/A429849_1_En_8_Fig15_HTML.jpg)
   图 8-15. SonarQube 中的 Build Breaker 插件设置



#### 在 SonarQube 中创建质量门

接下来，我们将在 SonarQube 中创建一个质量门。如果任何构建超出了质量门设置的阈值，构建中断插件将导致构建失败。

1. 在 SonarQube 仪表盘中，点击顶部菜单栏的 `Quality Gates`（质量门）链接。
2. 在打开的页面上，点击 `Create`（创建）按钮。
3. 您将看到一个弹出窗口，如图 8-16 所示。在 `Name`（名称）字段中为您的质量门添加一个名称，然后点击 `Create`（创建）按钮。

   ![A429849_1_En_8_Fig16_HTML.jpg](img/A429849_1_En_8_Fig16_HTML.jpg)

   图 8-16. 创建新的质量门

4. 您将看到新创建的质量门列在质量门列表中，如图 8-17 所示。

   ![A429849_1_En_8_Fig17_HTML.jpg](img/A429849_1_En_8_Fig17_HTML.jpg)

   图 8-17. 我们的新质量门

5. 现在，让我们从 `Add Condition`（添加条件）菜单中选一个条件，为我们的质量门添加一个条件。
6. 下面显示的是一个名为 `Major Issues`（主要问题）的条件。如果大于 1 但小于 3，则为警告；如果大于 3，则为错误。这只是一个示例。您可以根据需要配置任意数量的条件，如图 8-18 所示。

   ![A429849_1_En_8_Fig18_HTML.jpg](img/A429849_1_En_8_Fig18_HTML.jpg)

   图 8-18. 配置质量门

7. 现在，让我们将新创建的质量门设为默认质量门。我们通过点击右上角的 `Set as Default`（设为默认）选项来完成此操作，如图 8-19 所示。

   ![A429849_1_En_8_Fig19_HTML.jpg](img/A429849_1_En_8_Fig19_HTML.jpg)

   图 8-19. 将我们的新质量门设为默认

8. 如图 8-20 所示，我们新创建的质量门已被设为默认。

   ![A429849_1_En_8_Fig20_HTML.jpg](img/A429849_1_En_8_Fig20_HTML.jpg)

   图 8-20. 我们的新质量门现已设为默认

#### 安装 SonarQube 插件

按照以下步骤为 Jenkins 安装 SonarQube 插件。

1. 在 Jenkins 仪表盘中，点击 `Manage Jenkins`（管理 Jenkins）➤ `Manage Plugins`（管理插件）➤ `Available`（可选插件）选项卡。您将进入 Jenkins 的“管理插件”页面。
2. 在 `Filter`（筛选）字段中输入“`SonarQube Plugin`”，如图 8-21 所示。

   ![A429849_1_En_8_Fig21_HTML.jpg](img/A429849_1_En_8_Fig21_HTML.jpg)

   图 8-21. 安装 SonarQube 插件

3. 从列表中选择 `Artifactory Plugin`，然后点击 `Install without restart`（安装且无需重启）按钮。
4. 如有需要，重启 Jenkins。

#### 配置 SonarQube 插件

现在我们已经安装了 SonarQube 插件，接下来进行配置。

1. 在 Jenkins 仪表盘中，点击 `Manage Jenkins`（管理 Jenkins）➤ `Configure System`（系统配置）。
2. 进入 `Configure System`（系统配置）页面后，向下滚动到 `SonarQube servers`（SonarQube 服务器）部分。
3. 在 `SonarQube servers`（SonarQube 服务器）部分下，点击 `Add SonarQube`（添加 SonarQube）按钮。
   1. 您将看到需要配置的以下设置，如图 8-22 所示。

      ![A429849_1_En_8_Fig22_HTML.jpg](img/A429849_1_En_8_Fig22_HTML.jpg)

      图 8-22. 配置 SonarQube 插件

   2. 使用 `Name`（名称）字段为您的 SonarQube 服务器命名。
   3. 在 `Server URL`（服务器 URL）字段中输入 SonarQube 服务器的 URL。
   4. 在 `Default Deployer Credentials`（默认部署者凭据）下添加 Artifactory 凭据，如下所示。
   5. 在 `Server authentication token`（服务器身份验证令牌）字段中添加我们在 SonarQube 中创建的令牌。
   6. 点击 `Test Connection`（测试连接）按钮，测试 Jenkins 与 Artifactory 的连接。
4. 完成后，点击页面底部的 `Save`（保存）按钮以保存设置。

#### 使用 SonarQube Scanner for Maven 进行分析

理想情况下，我们需要 SonarQube Scanner 对项目执行静态代码分析。但是，我们将改用适用于 Maven 的 SonarQube Scanner 实用程序，因为本章使用的示例源代码是一个 Maven 项目。

为此，请将以下代码添加到您的 `pom` 文件中：

```
UTF-8
java
```

## 创建用于集成测试的 Docker 镜像

接下来，我们将创建一个 Docker 镜像，它将作为我们的集成测试环境。Jenkins 将使用此 Docker 镜像动态创建 Docker 容器（Jenkins 从节点）。请按以下步骤操作：

1. 登录到您的 Docker 服务器。执行以下命令检查可用的 Docker 镜像。

   ```
   sudo docker images
   ```

2. 如果您正在参考前几章讨论的示例，那么您将看到以下 Docker 镜像，如图 8-23 所示。

   ![A429849_1_En_8_Fig23_HTML.jpg](img/A429849_1_En_8_Fig23_HTML.jpg)

   图 8-23. 列出 Docker 镜像

3. 如果您的 Docker 服务器是一台全新安装的机器，那么此时您将看不到任何镜像。
4. 我们将基于 ubuntu Docker 镜像构建一个供我们使用的 Docker 镜像。为此，请使用以下命令下载 ubuntu 的 Docker 镜像。但如果您已经拥有它，请跳过此步骤。

   ```
   docker pull ubuntu
   ```

   注意：您可以在 [`https://hub.docker.com/`](https://hub.docker.com/) 上找到适用于各种操作系统的更多 Docker 镜像。

5. 下载完成后，再次执行 `sudo docker images` 命令。现在您应该会看到一个 Ubuntu 的 Docker 镜像，如图 8-23 所示。
6. 现在，我们将使用运行构建、静态代码分析和集成测试所需的所有必要应用程序来升级我们的 ubuntu Docker 镜像。这些应用程序如下：
   1. Java JDK（最新版）
   2. Git
   3. Maven
   4. 一个用于登录 Docker 容器的用户账户
   5. sshd（用于接受 ssh 连接）
7. 执行以下命令，使用 ubuntu Docker 镜像运行一个 Docker 容器。这将创建一个容器，并打开一个 bash shell。

   ```
   sudo docker run -i -t ubuntu /bin/bash
   ```

8. 现在，像在任何普通 Ubuntu 机器上一样，安装所有必需的应用程序。

### 创建用户 Jenkins

让我们从创建一个名为 jenkins 的用户开始。

1. 执行以下命令并按照用户创建步骤进行操作，如图 8-24 所示。

   ![A429849_1_En_8_Fig24_HTML.jpg](img/A429849_1_En_8_Fig24_HTML.jpg)

   图 8-24. 创建用户

   ```
   adduser jenkins
   ```

2. 使用切换用户命令检查新用户：

   ```
   su jenkins
   ```

3. 输入 `exit` 切换回 root 用户。

### 安装 SSH 服务器

要安装 SSH 服务器，请依次执行以下命令：

```
apt-get update
apt-get install openssh-server
mkdir /var/run/sshd
```

### 安装 Java 并设置 JAVA_HOME 路径

按照以下步骤安装 Java。

1. 更新软件包索引：

   ```
   sudo apt-get update
   ```

2. 接下来，安装 Java。以下命令将安装 Java 运行时环境 (JRE)。

   ```
   sudo apt-get install default-jre
   ```

### 安装 Git、Maven 和 Nano 文本编辑器

按照以下步骤安装 Git、Maven 和一个文本编辑器。

1. 使用以下命令安装 Git：

   ```
   apt-get install git
   ```

2. 使用以下命令安装 Maven：

   ```
   apt-get install maven
   ```

3. 如需安装 nano 软件包，请使用以下 `apt-get` 命令：

   ```
   apt-get install nano
   ```



### 配置 Maven 安装以使其与 SonarQube 协同工作

在接下来的部分中，我们将配置 Maven 安装，使其能够与 SonarQube 协同工作。

1.  编辑位于 `$MAVEN_HOME/conf` 或 `~/.m2` 的 `settings.xml` 文件，以设置插件前缀，并可选择设置 SonarQube 服务器的 URL。

    ```bash
    cd ~/.m2
    ```

    （或者）

    ```bash
    cd /usr/share/maven/
    ```

2.  使用 `nano` 编辑器打开 `settings.xml` 文件。

    ```bash
    nano settings.xml
    ```

3.  在 `settings.xml` 文件中，导航到 `<PluginGroup></PluginGroup>` 部分，并添加以下行。

    ```xml
    org.sonarsource.scanner.maven
    ```

4.  接下来，在同一个 `settings.xml` 文件中，导航到 `<profiles></profiles>` 部分，并添加以下行。

    ```xml
    sonar
    true
    http://:9000
    ```

### 保存对 Docker 镜像所做的更改

按照以下步骤保存我们对 Docker 镜像所做的所有更改。

1.  通过键入 `exit` 退出容器。
2.  我们需要保存（提交）我们在 Docker 容器内所做的所有更改。
    1.  通过列出所有非活动容器来获取我们最近操作的容器的 `容器 ID`，如图 8-25 所示。

        ![A429849_1_En_8_Fig25_HTML.jpg](img/A429849_1_En_8_Fig25_HTML.jpg)

        **图 8-25.** 列出非活动容器

        ```bash
        sudo docker ps -a
        ```

    2.  记下 `容器 ID`。然后执行以下命令来提交我们对容器所做的更改。

        ```bash
        sudo docker commit
        ```

    3.  我已将我的容器命名为 `integration-test-agent-0.1`，如图 8-26 所示：

        ![A429849_1_En_8_Fig26_HTML.jpg](img/A429849_1_En_8_Fig26_HTML.jpg)

        **图 8-26.** Docker 提交命令

    4.  提交更改后，会创建一个新的 Docker 镜像。
    5.  执行以下 Docker 命令来列出镜像，如图 8-27 所示。

        ![A429849_1_En_8_Fig27_HTML.jpg](img/A429849_1_En_8_Fig27_HTML.jpg)

        **图 8-27.** 列出 Docker 镜像

        ```bash
        sudo docker images
        ```

    6.  你可以看到我们名为 `integration-test-agent-0.1` 的新 Docker 镜像。我们现在将配置我们的 Jenkins 服务器，使其使用该 Docker 镜像来创建 Jenkins 从属节点（构建代理）。

### 在 Jenkins 中添加 Docker 镜像凭证

按照以下步骤在 Jenkins 中创建凭证，以允许它与 Docker 通信。

1.  在 Jenkins 仪表盘中，导航到 **Credentials** ➤ **System** ➤ **Global credentials (unrestricted)**。
2.  点击左侧菜单中的 **Add Credentials** 链接来创建一个新凭证（图 8-28）。
    1.  选择 **Kind** 为 **Username and Password**。
    2.  将 **Scope** 字段保留为其默认值。
    3.  在 **Username** 字段下为你的 Docker 镜像添加一个用户名（按我们的示例为 `jenkins`）。
    4.  在 **Password** 字段下添加密码。
    5.  在 **ID** 字段下添加一个 ID，并在 **Description** 字段下添加一些描述。
    6.  完成后，点击 **OK** 按钮。

    ![A429849_1_En_8_Fig28_HTML.jpg](img/A429849_1_En_8_Fig28_HTML.jpg)

    **图 8-28.** 添加 Docker 镜像的凭证

### 更新 Jenkins 内部的 Docker 设置

按照以下步骤更新 Jenkins 内部的 Docker 设置。

1.  在 Jenkins 仪表盘中，点击 **Manage Jenkins** ➤ **Configure System**。
2.  向下滚动到 **Cloud** 部分。
3.  在 **Cloud** 部分下，点击 **Add Docker Template** 按钮并选择 **Docker Template**。
    1.  你会看到很多配置选项。但为了保持演示简单，我们只关注重要的设置（图 8-29）。

        ![A429849_1_En_8_Fig29_HTML.jpg](img/A429849_1_En_8_Fig29_HTML.jpg)

        **图 8-29.** 为集成测试创建 Docker 模板

    2.  在 **Docker Image** 字段中输入我们之前创建的 Docker 镜像的名称。在我的例子中是 `integration-test-agent-0.1`。
    3.  在 **Labels** 字段中添加一个标签。你的 Jenkins 流水线将使用此标签来识别 Docker 容器。我添加了标签 `docker_it`。
    4.  **Launch Method** 应该设置为 **Docker SSH computer launcher**。
    5.  在 **Credentials** 字段中选择我们为访问 Docker 容器而创建的凭证。
    6.  将其余选项保留为默认值。
    7.  完成后，点击 **Apply**，然后点击 **Save**。

## 为性能测试创建 Docker 镜像

1.  登录到你的 Docker 服务器。执行以下命令检查可用的 Docker 镜像。

    ```bash
    sudo docker images
    ```

2.  你应该会看到类似图 8-30 所示的内容。

    ![A429849_1_En_8_Fig30_HTML.jpg](img/A429849_1_En_8_Fig30_HTML.jpg)

    **图 8-30.** 列出 Docker 镜像

3.  我们将使用 `ubuntu` Docker 镜像构建一个新的 Docker 镜像来运行我们的 PT（性能测试）。
4.  我们现在将升级我们的 `ubuntu` Docker 镜像，安装运行构建所需的所有必要应用程序，具体如下：
    -   Java JDK（最新版）
    -   Apache Tomcat (8.5)
    -   Apache Jmeter
    -   一个用于登录 Docker 容器的用户帐户
    -   `sshd`（用于接受 SSH 连接）
    -   `curl`
5.  执行以下命令，使用 `ubuntu` Docker 镜像运行一个 Docker 容器。这将创建一个容器，并打开其 bash shell。

    ```bash
    sudo docker run -i -t ubuntu /bin/bash
    ```

6.  现在，就像在任何正常的 Ubuntu 机器上一样，安装所有必需的应用程序。我们首先创建一个用户 `jenkins`。

### 创建用户 Jenkins

按照以下步骤在容器内部创建一个名为 Jenkins 的用户。

1.  执行以下命令，并按照用户创建步骤操作，如图 8-31 所示。

    ![A429849_1_En_8_Fig31_HTML.jpg](img/A429849_1_En_8_Fig31_HTML.jpg)

    **图 8-31.** 创建用户

    ```bash
    adduser jenkins
    ```

2.  使用切换用户命令检查新用户：

    ```bash
    su jenkins
    ```

3.  通过键入 `exit` 切换回 root 用户。

### 安装 SSH 服务器

接下来，我们将安装 SSH 服务器。按顺序执行以下命令。

```bash
apt-get update
apt-get install openssh-server
mkdir /var/run/sshd
```

### 安装 Java 并设置 `JAVA_HOME` 路径

按照以下步骤安装 Java。

1.  更新软件包索引：

    ```bash
    sudo apt-get update
    ```

2.  接下来，安装 Java。以下命令将安装 Java 运行时环境 (JRE)。

    ```bash
    sudo apt-get install default-jre
    ```

### 安装 Apache Tomcat

按照以下步骤安装 Apache Tomcat。

1.  安装 Tomcat 8.5 的最佳方法是下载最新的二进制版本，然后手动配置。
2.  切换到 `tmp/` 目录，并使用以下命令下载 Apache Tomcat 8.5：

    ```bash
    cd /tmp
    wget http://mirrors.dotsrc.org/apache/tomcat/tomcat-8/v8.5.11/bin/apache-tomcat-8.5.11.tar.gz
    ```

3.  我们将把 Tomcat 安装在 `$HOME` 目录中。为此，在 `$HOME` 下创建一个 `tomcat` 目录。

    ```bash
    mkdir $HOME/tomcat
    ```

4.  然后将归档文件解压到该目录：

    ```bash
    tar xzvf apache-tomcat-8*tar.gz -C $HOME/tomcat --strip-components=1
    ```



### 安装 Apache JMeter

Apache JMeter 是一个用于执行性能测试的优秀工具。它是免费且开源的。它可以在图形界面和命令行模式下运行，这使得它成为自动化性能测试的理想选择。

1.  进入 `tmp/` 目录。
    ```
    cd /tmp
    ```
2.  从 [`http://jmeter.apache.org/download_jmeter.cgi`](http://jmeter.apache.org/download_jmeter.cgi) 下载 `apache-jmeter-3.1.tgz` 或任何最新的稳定版本。
    ```
    wget http://ftp.download-by.net/apache//jmeter/binaries/apache-jmeter-3.1.tgz
    ```
3.  我们将 Jmeter 安装在 `opt/jmeter/` 目录下。为此，需要在 `opt/` 中创建一个 `jmeter` 目录。
    ```
    mkdir /opt/jmeter
    ```
4.  然后将归档文件解压到该目录：
    ```
    tar xzvf apache-jmeter-3*.tgz -C /opt/jmeter --strip-components=1
    ```

### 保存对 Docker 镜像所做的更改

请按照以下步骤保存我们对 Docker 镜像所做的所有更改。

1.  输入 `exit` 退出容器。
2.  我们需要保存（提交）我们对 Docker 容器所做的所有更改。
   1.  通过列出所有非活动容器来获取我们最近操作的容器的 `CONTAINER ID`，如图 8-32 所示。
      ![A429849_1_En_8_Fig32_HTML.jpg](img/A429849_1_En_8_Fig32_HTML.jpg)
      图 8-32. 列出非活动容器。
      ```
      sudo docker ps -a
      ```
   2.  记下 `CONTAINER ID`。然后执行以下命令来提交我们对容器所做的更改。
      ```
      sudo docker commit
      ```
   3.  我将我的容器命名为 `performance-test-agent-0.1`，如图 8-33 所示：
      ![A429849_1_En_8_Fig33_HTML.jpg](img/A429849_1_En_8_Fig33_HTML.jpg)
      图 8-33. `Docker commit` 命令
   4.  提交更改后，会创建一个新的 Docker 镜像。
   5.  执行以下 Docker 命令来列出镜像，如图 8-34 所示。
      ![A429849_1_En_8_Fig34_HTML.jpg](img/A429849_1_En_8_Fig34_HTML.jpg)
      图 8-34. 列出 Docker 镜像。
      ```
      sudo docker images
      ```
   6.  你会看到我们新的 Docker 镜像，名称为 `performance-test-agent-0.1`。现在我们将配置 Jenkins 服务器，使其使用以下 Docker 镜像来创建 Jenkins 从节点（构建代理）。

### 在 Jenkins 中添加 Docker 镜像凭据

请按照以下步骤在 Jenkins 中创建凭据，以允许其与 Docker 通信。

1.  在 Jenkins 仪表盘中，导航至 **凭据** ➤ **系统** ➤ **全局凭据 (unrestricted)**。
2.  点击左侧菜单中的 **添加凭据** 链接来创建一个新凭据（图 8-35）。
   ![A429849_1_En_8_Fig35_HTML.jpg](img/A429849_1_En_8_Fig35_HTML.jpg)
   图 8-35. 在 Jenkins 中创建凭据
   1.  将类型选择为 **用户名和密码**。
   2.  将 **作用域** 字段保留为默认值。
   3.  在 **用户名** 字段下为你的 Docker 镜像添加一个用户名（在我们的示例中是 `jenkins`）。
   4.  在 **密码** 字段下添加密码。
   5.  在 **ID** 字段下添加一个 ID，并在 **描述** 字段下添加一些描述。
   6.  完成后，点击 **确定** 按钮。

### 更新 Jenkins 中的 Docker 设置

请按照以下步骤更新 Jenkins 中的 Docker 设置。

1.  在 Jenkins 仪表盘中，点击 **管理 Jenkins** ➤ **系统配置**。
2.  一直向下滚动到 **云** 部分。
3.  在 **云** 部分下，点击 **添加 Docker 模板** 按钮，并选择 **Docker 模板**。
   1.  你会看到许多需要配置的设置（图 8-36）。但为了让演示简单，我们只关注重要的设置。
      ![A429849_1_En_8_Fig36_HTML.jpg](img/A429849_1_En_8_Fig36_HTML.jpg)
      图 8-36. 为集成测试创建 Docker 模板
   2.  在 **Docker 镜像** 字段下，输入我们之前创建的 Docker 镜像的名称。在我的示例中是 `performance-test-agent-0.1`。
   3.  在 **标签** 字段下添加一个标签。你的 Jenkins 流水线将使用此标签来识别 Docker 容器。我添加了标签 `docker_pt`。
   4.  **启动方式** 应选择 **Docker SSH 计算机启动器**。
   5.  在 **凭据** 字段下，选择我们为访问 Docker 容器而创建的凭据。
   6.  将其余选项保留为默认值。
   7.  完成后，点击 **应用**，然后点击 **保存**。

## 使用 JMeter 创建性能测试

在接下来的部分，我们将学习使用 JMeter 工具创建一个简单的性能测试。

### 安装 Java 并设置 `JAVA_HOME` 路径

请按照以下步骤安装 Java。

1.  更新包索引：
   ```
   sudo apt-get update
   ```
2.  接下来，安装 Java。以下命令将安装 Java 运行时环境 (JRE)。
   ```
   sudo apt-get install default-jre
   ```
3.  要设置 `JAVA_HOME` 环境变量，首先获取 Java 的安装位置。通过执行以下命令来完成。
   ```
   sudo update-alternatives --config java
   ```
4.  复制生成的路径，并更新 `/etc/environment` 文件中的 `JAVA_HOME` 变量。

### 安装 Apache JMeter

请按照以下步骤安装 Apache JMeter。

1.  进入 `tmp/` 目录。
   ```
   cd /tmp
   ```
2.  从 [`http://jmeter.apache.org/download_jmeter.cgi`](http://jmeter.apache.org/download_jmeter.cgi) 下载 `apache-jmeter-3.1.tgz` 或任何最新的稳定版本。
   ```
   wget http://ftp.download-by.net/apache//jmeter/binaries/apache-jmeter-3.1.tgz
   ```
3.  我们将 Jmeter 安装在 `opt/jmeter/` 目录下。为此，需要在 `opt/` 中创建一个 `jmeter` 目录。
   ```
   mkdir /opt/jmeter
   ```
4.  然后将归档文件解压到该目录：
   ```
   tar xzvf apache-jmeter-3*.tgz -C /opt/jmeter --strip-components=1
   ```

### 启动 JMeter

请按照以下步骤启动 JMeter。

1.  要启动 JMeter，请切换到 JMeter 安装目录，并使用以下命令运行 `jmeter.sh` 脚本：
   ```
   cd /opt/jmeter/bin
   ./jmeter.sh
   ```
2.  你会看到 JMeter 的图形界面工具在一个新窗口中打开。

### 创建性能测试用例

默认情况下，你会看到一个示例测试计划。我们将通过修改现有的模板来创建一个新的测试计划。

1.  将测试计划重命名为 **Hello World Test Plan**，如图 8-37 所示。
   ![A429849_1_En_8_Fig37_HTML.jpg](img/A429849_1_En_8_Fig37_HTML.jpg)
   图 8-37. 创建测试计划
2.  通过点击菜单项中的保存按钮或按 `Ctrl+S`，将其保存在 `examples` 文件夹中，如图 8-38 所示。
   ![A429849_1_En_8_Fig38_HTML.jpg](img/A429849_1_En_8_Fig38_HTML.jpg)
   图 8-38. 保存测试计划

#### 创建线程组

请按照以下步骤创建线程组。

1.  添加一个线程组。为此，右键点击 **Hello World Test Plan**，并选择 **添加** ➤ **线程 (用户)** ➤ **线程组**（图 8-39）。
   ![A429849_1_En_8_Fig39_HTML.jpg](img/A429849_1_En_8_Fig39_HTML.jpg)
   图 8-39. 创建线程组
2.  在出现的页面中，为你的线程组命名。并填写如下选项（图 8-40）。
   ![A429849_1_En_8_Fig40_HTML.jpg](img/A429849_1_En_8_Fig40_HTML.jpg)
   图 8-40. 配置线程组
   1.  对于 **取样器错误后要执行的操作** 选项，选择 **继续**。
   2.  添加 **线程数 (用户)** = 1
   3.  添加 **Ramp-Up 时间 (秒)** = 1
   4.  添加 **循环次数** = 1



### 创建采样器

请按照以下步骤创建采样器。

1.  为此，右键单击 `Hello_World_Test_Plan`，然后选择 添加 ➤ 采样器 ➤ HTTP 请求（图 8-41）。
    ![A429849_1_En_8_Fig41_HTML.jpg](img/A429849_1_En_8_Fig41_HTML.jpg)
    图 8-41 添加采样器
2.  为 HTTP 请求适当命名。并按如下所示填写选项（图 8-42）。
    ![A429849_1_En_8_Fig42_HTML.jpg](img/A429849_1_En_8_Fig42_HTML.jpg)
    图 8-42 配置采样器
    1.  添加服务器名称或 IP = `<你的测试服务器 IP 地址` ➤
    2.  添加端口号 = 8080
    3.  添加路径 = `/payslip-0.0.1/`

### 添加监听器

请按照以下步骤添加监听器。

1.  为此，右键单击 `Hello_World_Test_Plan`，然后选择 添加 ➤ 监听器 ➤ 查看结果树（图 8-43）。
    ![A429849_1_En_8_Fig43_HTML.jpg](img/A429849_1_En_8_Fig43_HTML.jpg)
    图 8-43 添加监听器
2.  无需任何操作。保持所有字段为默认值。
3.  通过单击菜单栏中的保存按钮或按 `Ctrl+S` 保存整个配置。
4.  从 `/opt/jmeter/bin/examples` 目录复制 `.jmx` 文件。
5.  在 Maven 项目的 `src` 目录中创建一个名为 `pt` 的文件夹。并将 `.jmx` 文件放入其中。
6.  将代码上传到 GitHub。

## 创建 Jenkins 持续交付管道

我们已经准备好了所有必需的工具和 Docker 镜像。在下一节中，我们将创建一个 Jenkins 管道来描述我们的持续交付流程。

### 创建管道脚本

让我们逐步构建用于持续交付的管道代码：

#### 生成集成测试 Docker 容器的管道代码

首先，让我们创建一个管道代码，该代码将使用用于集成测试的 Docker 镜像 `integration-test-agent-0.1` 创建一个 Docker 容器（Jenkins Slave）。

| `docker_it` | `integration-test-agent-0.1` Docker 模板的标签。 |

```
node('docker_it') {
}
```

我们希望在名为 `docker_it` 的节点上执行以下任务。

1.  执行构建
2.  执行静态代码分析
3.  执行集成测试
4.  将制品发布到 Artifactory

以上所有任务都是我们持续交付管道的不同阶段。为每个任务编写管道代码。

#### 从 GitHub 下载最新源代码的管道代码

我们希望 Jenkins 管道下载推送到 GitHub 仓库主分支的最新变更。代码如下：

| `credentialsId:` | Jenkins 中保存的用于访问 GitHub 的凭据。 |
| `url:` | 你的 GitHub 仓库的 https 或 ssh 链接。 |
| `name:` | 要构建的 GitHub 仓库分支。 |

```
checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'github-account', url: 'https://github.com/pro-continuous-delivery/hello-world-greeting.git']]])
```

将上述步骤封装在一个名为 `Poll` 的阶段中。

```
stage('Poll') {
checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'github-account', url: 'https://github.com/pro-continuous-delivery/hello-world-greeting.git']]])
}
```

#### 执行构建的管道代码

本章使用的示例项目是一个 Maven 项目。因此，用于构建的管道代码是一个简单的 shell 脚本，用于运行 `mvn clean` 命令：

| `-DskipITs=true` | 跳过集成测试，仅执行构建的选项。 |

```
sh 'mvn clean verify -DskipITs=true';
```

将上述步骤封装在一个名为 `Build` 的阶段中。

```
stage('Build'){
sh 'mvn clean verify -DskipITs=true';
}
```

#### 执行静态代码分析的管道代码

执行静态代码分析的管道代码是一个简单的 shell 脚本，用于运行 Maven 命令，如下所示。这是通过 Maven 的 SonarQube Scanner 实用程序实现的。请记住我们在 **使用 SonarQube Scanner for Maven 进行分析** 和 **配置 Maven 安装以与 SonarQube 配合使用** 章节中所做的配置。

```
sh 'mvn clean verify sonar:sonar';
```

将上述步骤封装在一个名为 `Static Code Analysis` 的阶段中。

```
stage('Static Code Analysis'){
sh 'mvn clean verify sonar:sonar';
}
```

#### 执行集成测试的管道代码

执行集成测试的管道代码是一个 shell 脚本，用于运行 Maven 命令，如下所示：

| `-Dsurefire.skip=true` | 跳过单元测试，仅执行集成测试的选项。 |

```
sh 'mvn clean verify -Dsurefire.skip=true';
```

将上述步骤封装在一个名为 `Integration Test` 的阶段中。

```
stage ('Integration Test'){
sh 'mvn clean verify -Dsurefire.skip=true';
}
```



### 发布构建产物到 Artifactory 的流水线代码

要上传构建产物到 Artifactory，我们将使用 File Specs。File Specs 的代码如下所示：

| `pattern` | [必填] 指定应上传到 Artifactory 的本地文件系统路径。您可以使用通配符或由`regexp`属性指定的正则表达式来指定多个产物。如果使用`regexp`，则需要使用反斜杠`"\"`对表达式中使用的任何保留字符（如`"."`、`"?"`等）进行转义。从 Jenkins Artifactory 插件 2.9.0 版本和 TeamCity Artifactory 插件 2.3.1 版本开始，pattern 格式已简化，并在所有操作系统（包括 Windows）中使用相同的文件分隔符`"/"`。 |
| `target` | [必填] 以以下格式指定 Artifactory 中的目标路径：`[repository_name]/[repository_path]` 如果 pattern 以斜杠结尾，例如`"repo-name/a/b/"`，则假定`"b"`是 Artifactory 中的一个文件夹，文件将上传到其中。对于`"repo-name/a/b"`的情况，上传的文件在 Artifactory 中会重命名为`"b"`。为了灵活指定上传路径，您可以包含`{1}`、`{2}`、`{3}`…形式的占位符，这些占位符会被源路径中括号括起来的对应标记替换。更多详细信息，请参考[使用占位符](https://www.jfrog.com/confluence/display/RTF/Using%2BFile%2BSpecs%23UsingFileSpecs-UsingPlaceholders)。 |
| `props` | [可选] 以分号（`;`）分隔的`"key=value"`对列表，作为属性附加到上传的属性上。如果某个键可以有多个值，则每个值之间用逗号（`,`）分隔。例如：`"key1=value1;key2=value21,value22;key3=value3"`。 |
| `flat` | [默认值：true] 如果为 true，则产物会上传到指定的确切目标路径，并忽略其在源文件系统中的层级结构。如果为 false，则产物会上传到目标路径，同时保留其文件系统层级结构。 |
| `recursive` | [默认值：true] 如果为 true，则还会从源目录的子目录中收集产物进行上传。如果为 false，则仅上传源目录中的产物。 |
| `regexp` | [默认值：false] 如果为 true，命令会将描述要上传产物本地文件系统路径的`pattern`属性解释为正则表达式。如果为 false，命令会将`pattern`属性解释为通配符表达式。 |

```
"files": [
{
"pattern": "[Mandatory]",
"target": "[Mandatory]",
"props": "[Optional]",
"recursive": "[Optional, Default: 'true']",
"flat" : "[Optional, Default: 'true']",
"regexp": "[Optional, Default: 'false']"
}
]
```

以下是我们将在流水线中使用的 File Specs 代码：

| `def server = Artifactory.server 'Default Artifactory Server'` | 以下代码行告知 Jenkins 使用在 Jenkins 中配置的现有 Artifactory Server。在我们的示例中是`Default Artifactory Server`。 |
| `Default Artifactory Server` | 这是在 Jenkins 内部配置的 Artifactory Server 的名称。 |
| `"pattern": "target/hello-0.0.1.war"` | 以下代码行将查找位于`target`目录（该目录又在 Jenkins 工作区目录内）下名为`hello-0.0.1.war`的文件。 |
| `"target": "helloworld-greeting-project/${BUILD_NUMBER}/"` | 以下代码行将尝试将构建产物上传到名为`helloworld-greeting-project`的 Artifactory 仓库。它会将产物放置在 Artifactory 仓库中一个以构建编号命名的文件夹内。 |
| `${BUILD_NUMBER}` | 用于构建编号的 Jenkins 环境变量。 |
| `"props": "Integration-Tested=Yes;Performance-Tested=No"` | 以下代码创建两个键/值对，并将它们分配给上传的代码。这些键/值对可用作 Artifactory 中代码提升的标签。`Integration-Tested=Yes` `Performance-Tested=No` |

```
def server = Artifactory.server 'Default Artifactory Server'
def uploadSpec = """{
"files": [
{
"pattern": "target/hello-0.0.1.war",
"target": "helloworld-greeting-project/${BUILD_NUMBER}/",
"props": "Integration-Tested=Yes;Performance-Tested=No"
}
]
}"""
server.upload(uploadSpec)
```

将上述步骤封装到一个名为`Publish to Artifactory`的阶段中。

```
stage ('Publish to Artifactory'){
def server = Artifactory.server 'Default Artifactory Server'
def uploadSpec = """{
"files": [
{
"pattern": "target/hello-0.0.1.war",
"target": "helloworld-greeting-project/${BUILD_NUMBER}/",
"props": "Integration-Tested=Yes;Performance-Tested=No"
}
]
}"""
server.upload(uploadSpec)
}
```

### 暂存构建产物的流水线代码

Jenkins 流水线具有一项功能，可以使用名为 stash 的功能跨节点传递构建产物。在以下步骤中，我们将暂存一些我们希望传递给`docker_pt`节点的构建产物，我们将在该节点上执行性能测试。

| `name` | 暂存包的名称 |
| `includes` | 要包含的以逗号分隔的文件 |

```
stash includes: 'target/hello-0.0.1.war,src/pt/Hello_World_Test_Plan.jmx', name: 'binary'
```

### 节点`docker_it`的组合代码

以下是在节点`docker_it`内部运行的完整组合代码。

```
node('docker_it') {
stage('Poll') {
checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'github-account', url: 'https://github.com/pro-continuous-delivery/hello-world-greeting.git']]])
}
stage('Build'){
sh 'mvn clean verify -DskipITs=true';
}
stage('Static Code Analysis'){
sh 'mvn clean verify sonar:sonar';
}
stage ('Integration test'){
sh 'mvn clean verify -Dsurefire.skip=true';
}
stage ('Publish to Artifactory'){
def server = Artifactory.server 'Default Artifactory Server'
def uploadSpec = """{
"files": [
{
"pattern": "target/hello-0.0.1.war",
"target": "helloworld-greeting-project/${BUILD_NUMBER}/",
"props": "Integration-Tested=Yes;Performance-Tested=No"
}
]
}"""
server.upload(uploadSpec)
}
stash includes: 'target/hello-0.0.1.war,src/pt/Hello_World_Test_Plan.jmx', name: 'binary'
}
```

### 为性能测试生成 Docker 容器的流水线代码

首先，让我们创建一个流水线代码，该代码将使用用于性能测试的 Docker 镜像`performance-test-agent-0.1`创建一个 Docker 容器（Jenkins Slave）。

| `docker_pt` | `performance-test-agent-0.1` Docker 模板的标签。 |

```
node('docker_pt') {
}
```

我们希望在节点`docker_pt`上执行以下任务。

1. 启动 tomcat。
2. 将构建产物部署到 tomcat。
3. 执行性能测试。
4. 在 Artifactory 内提升构建产物。

以上所有任务都是我们持续交付流水线的各个阶段。让我们为每个任务编写流水线代码。

### 启动 Apache Tomcat 的流水线代码

在性能测试代理上启动 Apache Tomcat 的流水线代码是一个简单的 shell 脚本，它将运行 Tomcat 安装目录下的`./startup.sh`脚本。

```
sh '''cd /home/jenkins/tomcat/bin
./startup.sh''';
```

将上述步骤封装到一个名为`Start Tomcat`的阶段中。

```
stage ('Start Tomcat'){
sh '''cd /home/jenkins/tomcat/bin
./startup.sh''';
}
```

### 将构建产物部署到 Tomcat 的 Webapps 目录的流水线代码

部署构建产物的流水线代码分为两步。首先，我们将取消暂存之前从节点`docker_it`暂存的二进制包。然后，我们将取消暂存的文件部署到 Tomcat 安装目录下的`webapps`文件夹中。代码如下：

```
unstash 'binary'
sh 'cp target/hello-0.0.1.war /home/jenkins/tomcat/webapps/';
```

将上述步骤封装到一个名为`Deploy to Testing Env`的阶段中。

```
stage ('Deploy to Testing Env'){
unstash 'binary'
sh 'cp target/hello-0.0.1.war /home/jenkins/tomcat/webapps/';
}
```



### 执行性能测试的流水线代码

执行性能测试的流水线代码是一个简单的 Shell 脚本，它调用 `jmeter.sh` 脚本并将 `.jmx` 文件传递给它。测试结果存储在 `.jtl` 文件中，该文件随后会被归档。代码如下：

| `./jmeter.sh -n -t <路径/到/.jmx 文件> -l <路径/用于保存/.jtl 文件>` | 以下是执行性能测试计划（`.jmx` 文件）并生成测试结果（`.jtl` 文件）的 `jmeter` 命令。 |
| --- | --- |
| `step([$class: 'ArtifactArchiver', artifacts: '**/*.jtl'])` | 以下代码行将归档所有扩展名为 `.jtl` 的文件。 |

```
sh '''cd /opt/jmeter/bin/
./jmeter.sh -n -t /home/jenkins/workspace/helloworld-greeting-cd/src/pt/Hello_World_Test_Plan.jmx -l /home/jenkins/workspace/helloworld-greeting-cd/test_report.jtl''';
step([$class: 'ArtifactArchiver', artifacts: '**/*.jtl'])
```

将上述步骤封装到一个名为 `Performance Testing` 的 stage 中。

```
stage ('Performance Testing'){
sh '''cd /opt/jmeter/bin/
./jmeter.sh -n -t /home/jenkins/workspace/helloworld-greeting-cd/src/pt/Hello_World_Test_Plan.jmx -l /home/jenkins/workspace/helloworld-greeting-cd/test_report.jtl''';
step([$class: 'ArtifactArchiver', artifacts: '**/*.jtl'])
}
```

### 在 Artifactory 中提升构建制品的流水线代码

我们在 Artifactory 中提升构建制品的方式是使用属性（键/值对）功能。所有通过性能测试的构建都将被应用一个标签 `Performance-Tested=Yes`。代码如下：

| `withCredentials([usernameColonPassword(credentialsId: 'artifactory-account', variable:'credentials')]) { }` | 我们在 Jenkins 内部使用 `withCredentials` 插件，将 Artifactory 的凭证传递给 `curl` 命令。 |
| --- | --- |
| `curl -u<用户名>:密码 -X PUT "<Artifactory 服务器 URL>/api/storage/<Artifactory 仓库名称>?properties=键-值"` | 以下是用于更新 Artifactory 内构建制品属性（键/值对）的 `curl` 命令。该 `curl` 命令利用了 Artifactory 的 REST API 功能。 |

```
withCredentials([usernameColonPassword(credentialsId: 'artifactory-account', variable: 'credentials')]) {
sh 'curl -u${credentials} -X PUT "http://172.17.8.108:8081/artifactory/api/storage/helloworld-greeting-project/${BUILD_NUMBER}/hello-0.0.1.war?properties=Performance-Tested=Yes"';
}
```

将上述步骤封装到一个名为 `Promote build in Artifactory` 的 stage 中。

```
stage ('Promote build in Artifactory'){
withCredentials([usernameColonPassword(credentialsId: 'artifactory-account', variable: 'credentials')]) {
sh 'curl -u${credentials} -X PUT "http://172.17.8.108:8081/artifactory/api/storage/helloworld-greeting-project/${BUILD_NUMBER}/hello-0.0.1.war?properties=Performance-Tested=Yes"';
}
}
```

## 节点 `docker_pt` 的组合代码

以下是在节点 `docker_p t` 内部运行的完整组合代码。

```
node('docker_pt') {
stage ('Start Tomcat'){
sh '''cd /home/jenkins/tomcat/bin
./startup.sh''';
}
stage ('Deploy to Testing Env'){
unstash 'binary'
sh 'cp target/hello-0.0.1.war /home/jenkins/tomcat/webapps/';
}
stage ('Performance Testing'){
sh '''cd /opt/jmeter/bin/
./jmeter.sh -n -t /home/jenkins/workspace/helloworld-greeting-cd/src/pt/Hello_World_Test_Plan.jmx -l /home/jenkins/workspace/helloworld-greeting-cd/test_report.jtl''';
step([$class: 'ArtifactArchiver', artifacts: '**/*.jtl'])
}
stage ('Promote build in Artifactory'){
withCredentials([usernameColonPassword(credentialsId: 'artifactory-account', variable: 'credentials')]) {
sh 'curl -u${credentials} -X PUT "http://172.17.8.108:8081/artifactory/api/storage/helloworld-greeting-project/${BUILD_NUMBER}/hello-0.0.1.war?properties=Performance-Tested=Yes"';
}
}
}
```

### 完整的流水线脚本

结合在 `docker_it` 和 `docker_pt` 内部运行的流水线代码，我们得到以下代码：

```
node('docker_it') {
stage('Poll') {
checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'github-account', url: 'https://github.com/pro-continuous-delivery/hello-world-greeting.git']]])
}
stage('Build'){
sh 'mvn clean verify -DskipITs=true';
}
stage('Static Code Analysis'){
sh 'mvn clean verify sonar:sonar';
}
stage ('Integration Test'){
sh 'mvn clean verify -Dsurefire.skip=true';
}
stage ('Publish to Artifactory'){
def server = Artifactory.server 'Default Artifactory Server'
def uploadSpec = """{
"files": [
{
"pattern": "target/hello-0.0.1.war",
"target": "helloworld-greeting-project/${BUILD_NUMBER}/",
"props": "Integration-Tested=Yes;Performance-Tested=No"
}
]
}"""
server.upload(uploadSpec)
}
stash includes: 'target/hello-0.0.1.war,src/pt/Hello_World_Test_Plan.jmx', name: 'binary'
}
node('docker_pt') {
stage ('Start Tomcat'){
sh '''cd /home/jenkins/tomcat/bin
./startup.sh''';
}
stage ('Deploy to Testing Env'){
unstash 'binary'
sh 'cp target/hello-0.0.1.war /home/jenkins/tomcat/webapps/';
}
stage ('Performance Testing'){
sh '''cd /opt/jmeter/bin/
./jmeter.sh -n -t /home/jenkins/workspace/helloworld-greeting-cd/src/pt/Hello_World_Test_Plan.jmx -l /home/jenkins/workspace/helloworld-greeting-cd/test_report.jtl''';
step([$class: 'ArtifactArchiver', artifacts: '**/*.jtl'])
}
stage ('Promote build in Artifactory'){
withCredentials([usernameColonPassword(credentialsId: 'artifactory-account', variable: 'credentials')]) {
sh 'curl -u${credentials} -X PUT "http://172.17.8.108:8081/artifactory/api/storage/helloworld-greeting -project/${BUILD_NUMBER}/hello-0.0.1.war?properties=Performance-Tested=Yes"';
}
}
}
```

## 在 Jenkins 中创建流水线

按照以下步骤在 Jenkins 中创建一个新的流水线。

1.  在 Jenkins 仪表盘上，点击 **新建任务**。
    1.  选择 Jenkins 作业类型为 **流水线**。
    2.  在 **输入任务名称** 字段下，为你的新 Jenkins 流水线添加一个名称。
    3.  点击 **确定** 按钮以继续配置我们的新 Jenkins 流水线。
2.  进入 Jenkins 流水线配置页面后，滚动到 **构建触发器** 部分，并勾选 `GitHub hook trigger for GITScm polling` 选项。
3.  继续向下滚动到 **流水线** 部分。
4.  在 **定义** 选项下，选择 `Pipeline script` (图 8-44)。
    ![A429849_1_En_8_Fig44_HTML.jpg](img/A429849_1_En_8_Fig44_HTML.jpg)
    图 8-44. Jenkins 流水线脚本
5.  在 **脚本** 字段下粘贴上一节创建的流水线代码。
6.  点击页面底部的 **保存** 按钮。

## Jenkins 持续交付流水线实战

对你的 GitHub 代码做一些更改，或者直接从 Jenkins 仪表盘触发 Jenkins 流水线。

要查看流水线的运行情况，请从 Jenkins 仪表盘点击 Jenkins 流水线任务 ➤ **Full Stage View**。你应该会看到类似图 8-45 所示的内容。

![A429849_1_En_8_Fig45_HTML.jpg](img/A429849_1_En_8_Fig45_HTML.jpg)
图 8-45. Jenkins 持续交付流水线运行中

登录 Artifactory 服务器，查看代码是否已上传并通过属性进行了提升（图 8-46）。

![A429849_1_En_8_Fig46_HTML.jpg](img/A429849_1_En_8_Fig46_HTML.jpg)
图 8-46. 正在 Artifactory 内提升的构建制品

登录 SonarQube 服务器，查看代码是否进行了静态代码分析（图 8-47）。

![A429849_1_En_8_Fig47_HTML.jpg](img/A429849_1_En_8_Fig47_HTML.jpg)
图 8-47. 对 Maven 项目进行的静态代码分析

从图 8-48 可以看出，主要问题的总数为 13，大于 1 但小于 20。因此，这被视为一个警告。

![A429849_1_En_8_Fig48_HTML.jpg](img/A429849_1_En_8_Fig48_HTML.jpg)
图 8-48. 项目的静态代码分析报告



## 总结

在本章中，我们学习了如何搭建持续交付所需的 DevOps 工具链。我们还为测试环境创建了更多的 Docker 镜像。最后，我们创建并测试了 Jenkins 持续交付流水线。

## 索引

- **A**
  - Amazon 机器映像 (AMI)
  - Apache JMeter
  - Apache Tomcat 服务器
  - ClusterIP
  - 下载
  - Jenkins
    - 防火墙
    - 安装
    - Java
    - `JENKINS_HOME`
    - 资源代理
    - 更新权限
    - 用户和组
    - `webapps` 目录
    - Web 管理界面
  - Artifactory 服务器
    - 配置
    - 创建
    - 仓库
    - 下载
    - 安装
    - 安装 Java 并配置 `JAVA_HOME` 路径
  - Jenkins
    - 重置默认凭据步骤

- **B**
  - 分支策略
    - 功能/缺陷修复分支
    - Gitflow 工作流
  - CD 流水线
    - 构建
    - 将构建工件上传至 Artifactory
    - 执行性能测试的代码
    - 启动 Apache Tomcat 的代码
    - 完整流水线脚本
    - Docker 容器
    - GitHub 集成
    - 测试 Jenkins 节点 `docker_it`
    - 节点 `docker_pt`
    - 执行静态代码分析
    - 在 Artifactory 中提升构建工件
    - Tomcat 的 Webapps 目录

- **C**
  - 云 (AWS) 上的 Jenkins 从属集群
    - 连接到实例
    - 从 Windows 连接到实例
    - 在 EC2 实例上
    - Jenkins 主节点的实例类型
    - 最新稳定版本
    - 主从设置
    - 创建安全组
    - 选择区域
  - 集群软件
  - 配置全局安全设置
  - Jenkins 流水线
    - 创建
    - 运行
    - JNLP 代理
  - 持续集成 (CI)
    - 可编码的 CI 流水线
    - 参见流水线
  - CoreOS Pacemaker Corosync 集群
    - 授权密钥配置

- **D, E**
  - Docker
    - 添加凭据
    - 配置
    - `docker.conf` 文件
    - `docker.service` 文件
    - 启用远程 API
    - 创建映像
    - 安装
    - Jenkins 主节点
    - Jenkins 流水线
    - Jenkins 从节点
    - 来自源码管理的流水线脚本
    - 触发
    - 更新
  - Docker 容器, Jenkins
    - 创建容器
    - 安装 Docker
    - 从软件包安装
    - 在 Ubuntu 上安装
    - 设置仓库
  - Docker 主机
  - Docker 映像
    - `commit` 命令
    - 在 Jenkins 内部创建凭据
    - 创建用户 Jenkins
    - Git, Maven 和 nano 文本编辑器
    - 安装 Java
    - 列出非活跃容器
    - 性能测试 Apache JMeter
    - Apache Tomcat
    - 在 Jenkins 内部创建凭据
    - 创建用户 Jenkins
    - 安装 Java
    - 在 Jenkins 内部保存设置
    - Jenkins 内部的 SSH 服务器设置
    - SonarQube SSH 服务器
    - `sudo docker images ubuntu`
  - DRBD 集群资源
    - 配置
    - 初始化
    - 分区
    - 填充

- **F**
  - 故障转移机制
    - 管理员用户
    - `crm status`
    - 登录
    - 建议的插件
  - Fedora/Red Hat Linux

- **G**
  - GitHub
    - 变更
    - 帐户凭据
    - 个人访问令牌
    - SSH 密钥对
    - 插件
    - 将 SSH 公钥添加到
    - Webhooks
  - 管理 GitHub 仓库
  - GlusterFS 服务器
    - 配置
    - Docker 容器
    - `fleetctl` 状态命令
    - 列出单元

- **H, I**
  - Jenkins 的高可用性 (HA)
    - 主/备集群软件
    - Corosync 配置 (参见 Corosync)
    - DRBD (参见 DRBD)
    - 故障转移场景
    - 防火墙
    - 浮动 IP
    - 资源代理
    - 节点机器
    - Pacemaker 配置 (参见 Pacemaker)
    - SSH 密钥
    - 时区
    - Tomcat 服务器 (参见 Apache Tomcat 服务器)
    - Vagrant
    - VirtualBox
    - 虚拟机

- **J**
  - Jenkins
    - 主/备 HA 设置
    - 在云 (AWS) 上
      - 从属集群
      - 连接到实例
      - 从 Windows 连接到实例
      - 在 EC2 实例上
      - Jenkins 主节点的实例类型
      - 最新稳定版本
      - 主从设置
      - 创建安全组
      - 选择区域
    - 配置单元文件
    - `core-02` 机器
    - CoreOS 主机
    - 创建第一个管理员用户
    - 仪表盘
    - Docker 容器
      - 创建容器
      - 安装
      - 从软件包安装
      - 在 Ubuntu 上安装
      - 设置仓库
    - Fedora/Red Hat Linux 上的故障转移场景
    - 最新稳定版本
    - 最新版本
    - 获取 `initialAdminPassword`
    - `fleetctl` 命令
    - GlusterFS 服务器
      - `glusterfs1` 单元
      - `gluster peer status`
      - `gluster volume`
    - HA 设置
    - 安装
    - 安装完成过程
    - 安装插件
    - 安装 Vagrant
    - `jenkins_home` 目录
    - 列出单元
    - 登录页面
    - 登录界面
    - 挂载状态
    - Oracle VirtualBox
    - 个人访问令牌
    - SSH 密钥对
    - 运行中的流水线项目
      - 多分支
      - 运行容器
    - Ubuntu 上的服务器容器工具
      - 最新稳定版本
      - 最新版本
    - 单元
    - 虚拟机
    - `Jenkinsfile`
  - Jenkins 主节点
    - 水平扩展
    - 日志和流水线元数据
    - 内存不足问题
    - 用户访问
    - 垂直扩展
  - Jenkins, SSH 私钥
    - GitHub 插件
    - GitHub Webhooks
  - Java, Git 和 Maven 流水线
    - Maven 集成插件
    - 流水线项目
      - 创建
      - 测试
    - 流水线语法选项
    - Jmeter Apache
      - 创建
      - Java
      - 监听器
      - 采样器
      - 步骤
      - 线程组

- **K, L**
  - Kubernetes 集群
    - 启动并运行
    - `config.rb.sample` 配置
    - 上下文
    - `coreos-kubernetes` 仓库
    - 创建凭据
    - `current-context`
    - 仪表盘
    - 默认令牌
    - 空的 Pod 部分
    - 安装
    - 安装 Kubectl
    - `kubeconfig` 文件
    - `kubectl cluster-info`
    - `kubectl proxy` 命令
    - 命名空间列表
    - 节点列表
    - 节点指标
    - 先决条件
    - 取消隐藏令牌
    - 用户
    - Vagrant
    - 虚拟机

- **M, N**
  - Maven

- **O**
  - Oracle VirtualBox

- **P, Q, R**
  - Pacemaker 集群属性配置
  - 并行测试
    - 更广泛的兼容性
    - 定义
    - 时间
  - 流水线
    - 构建代理
    - `Dockerfile`
    - `Jenkinsfile`
    - Kubernetes
  - 流水线即代码
    - GitHub 中的变更
    - GitHub 中的 SSH 公钥
    - 管理 GitHub Webhooks
    - Jenkins 多分支流水线项目
    - 运行中的流水线项目
    - 先决条件
      - GitHub 中的个人访问令牌
      - Jenkins 中的个人访问令牌
      - Ubuntu 上的 SSH 密钥对
      - 将 SSH 私钥添加到 `ssh-agent`
      - Windows 上的 SSH 密钥对
      - 将 SSH 私钥添加到 Jenkins
      - GitHub 插件
      - GitHub Webhooks
      - Java, Git 和 Maven
      - Maven 集成插件
      - Maven 项目
      - 项目语法选项
  - 使用 Jenkins 进行预测试提交
    - 模拟失败
    - Git/GitHub
    - Github 流水线
      - 分配节点
      - Maven
      - 构建前合并
      - SCM 阶段
      - `withCredentials`
  - PuTTY 应用程序
  - PuTTYgen 应用程序

- **S, T**
  - SonarQube 服务器
    - 配置
    - 创建
    - 默认凭据并生成
    - 下载软件包
    - 安装
    - Java 安装
    - Maven
    - 质量门

- **U**
  - Ubuntu
    - 在 Ubuntu 上安装 Jenkins
      - 最新稳定版本
      - 最新版本
    - SSH 密钥对
    - 将 SSH 私钥添加到 `ssh-agent`
  - 单元文件
    - GlusterFS 服务器
    - Jenkins 服务器

- **V**
  - Vagrant
  - 虚拟机

- **W, X, Y, Z**
  - Windows 上的 SSH 密钥对
