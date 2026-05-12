# 5. 流水线即代码

厌倦了为持续集成（CI）和持续交付（CD）方案创建和配置流水线？`Pipeline as a Code` 就是答案。使用 `Jenkinsfile` 或流水线脚本的 `流水线即代码` 概念是 Jenkins（2.0）新引入的特性之一。本章将重点介绍 Jenkins 的这些新特性，具体包括：

- 声明式流水线语法，用于将 CI 和 CD 流水线建模为代码。
- 支持多分支 Git 和 GitHub 项目——自动生成自管理流水线。
- 支持 GitHub 自动管理 Webhook 等功能。
- 阶段视图——使流水线进度和日志更加直观。

在本章中，我们将借助一个 GitHub Maven 项目来学习如何使用这些新特性。要跟随示例操作，你需要一个 GitHub 账户（公有或私有），以及一个运行在 Docker、AWS 或 Linux/Windows 机器上的 Jenkins 主服务器（2.0）。

#### 前提条件

在 Jenkins 中创建流水线之前，我们需要确保准备好以下 GitHub 和 Jenkins 配置：

1. GitHub 中的个人访问令牌。
2. Jenkins 主服务器生成的 SSH 密钥对。
3. 配置了必要参数的 Jenkins GitHub 插件。
4. 在 Jenkins 主服务器上配置了 Maven、Git 和 Java 应用程序。
5. Jenkins 的流水线 Maven 集成插件。

下面我们逐一了解。

### 在 GitHub 中创建个人访问令牌

个人访问令牌类似于用户名和密码。但不同之处在于，你可以创建任意数量的个人访问令牌，每个令牌可以有不同的权限集。

1. 登录你的 GitHub 账户。
2. 进入 GitHub 账户设置，如图 5-1 所示。
   
   ![A429849_1_En_5_Fig1_HTML.jpg](img/A429849_1_En_5_Fig1_HTML.jpg)
   
   图 5-1. GitHub 账户设置
3. 导航至“开发者设置” ➤ “个人访问令牌”。在个人访问令牌页面上，点击“生成新令牌”按钮（图 5-2）。
   
   ![A429849_1_En_5_Fig2_HTML.jpg](img/A429849_1_En_5_Fig2_HTML.jpg)
   
   图 5-2. 生成新令牌
4. 在接下来的页面（图 5-3）中，执行以下操作：
   
   ![A429849_1_En_5_Fig3_HTML.jpg](img/A429849_1_En_5_Fig3_HTML.jpg)
   
   图 5-3. 选择作用域
   - 在“令牌描述”字段中添加名称。
   - 在“选择作用域”字段下，勾选 `admin:org_hook` 和 `admin:repo_hook`。
   - 点击“生成令牌”按钮以完成操作。
5. 新令牌将显示在个人访问令牌页面中（图 5-4）。点击小复制图标保存副本。我们将在后续章节中使用它。
   
   ![A429849_1_En_5_Fig4_HTML.jpg](img/A429849_1_En_5_Fig4_HTML.jpg)
   
   图 5-4. 复制新的个人访问令牌

#### 在 Jenkins 中添加个人访问令牌

现在我们需要将新创建的个人访问令牌添加到 Jenkins 中，以便 Jenkins GitHub 插件能够与 GitHub 通信。

1. 在 Jenkins 仪表盘中，点击“凭据” ➤ “系统” ➤ “全局凭据（无限制）”。
2. 点击左侧菜单中的“添加凭据”链接（图 5-5），创建一个新凭据。
   
   ![A429849_1_En_5_Fig5_HTML.jpg](img/A429849_1_En_5_Fig5_HTML.jpg)
   
   图 5-5. 在 Jenkins 中添加个人访问令牌
3. 在接下来的页面（图 5-6）中，执行以下操作：
   
   ![A429849_1_En_5_Fig6_HTML.jpg](img/A429849_1_En_5_Fig6_HTML.jpg)
   
   图 5-6. 创建密钥文本凭据
   - 选择“`秘密文本`”作为`类型`的值。
   - 选择`作用域`为“`全局（Jenkins、节点、项目、所有子项目等）`”。
   - 在`秘密`字段中，粘贴我们之前复制的个人访问令牌。
   - 在`ID`字段中输入一个有意义的 ID。
   - 在`描述`字段中添加一些描述。
   - 完成后点击`确定`按钮。
4. 你可以看到新创建的`秘密文本`凭据，其中包含 GitHub 个人访问令牌，如图 5-7 所示。
   
   ![A429849_1_En_5_Fig7_HTML.jpg](img/A429849_1_En_5_Fig7_HTML.jpg)
   
   图 5-7. 新的`秘密文本`凭据

### 生成 SSH 密钥对

Jenkins 流水线需要 SSH 密钥来克隆 GitHub 仓库以构建代码。SSH 密钥对必须来自 Jenkins 主服务器，因为 Jenkins 主服务器的底层操作系统可能是 Windows 或 Linux 机器。我们需要了解在这两种操作系统上生成 SSH 密钥对的方法。

#### 在 Ubuntu 上生成 SSH 密钥对

按照以下步骤生成 SSH 密钥对：

1. 打开终端，执行以下命令，将你的电子邮件地址替换进去（图 5-8）。
   
   ![A429849_1_En_5_Fig8_HTML.jpg](img/A429849_1_En_5_Fig8_HTML.jpg)
   
   图 5-8. 创建 SSH 密钥对
   - 系统会提示“输入保存密钥的文件”。按 `Enter` 键接受默认文件位置。注意：请确保你尚未有同名的现有密钥对文件。如果有，请为我们正在创建的 SSH 密钥对选择一个新名称。
   - 在下一个提示中，输入一个安全密码。如果你愿意，也可以选择不输入密码。
   
   ```
   ssh-keygen -t rsa -b 4096 -C "your e-mail id"
   ```

2. 这将创建一个新的 SSH 密钥对。

##### 将你的 SSH 私钥添加到 ssh-agent

将 SSH 私钥添加到 ssh-agent 后，你无需每次使用密钥时都记住并输入密码。如果你没有为 SSH 密钥对创建密码，可以跳过此步骤。

1. 如果 ssh-agent 尚未运行，请使用以下命令启动它。从图 5-9 中，你可以看到一个 pid 编号。
   
   ![A429849_1_En_5_Fig9_HTML.jpg](img/A429849_1_En_5_Fig9_HTML.jpg)
   
   图 5-9. 启动 ssh-agent
   
   ```
   eval "$(ssh-agent -s)"
   ```

2. SSH 私钥文件是 `id_rsa`。使用以下命令将你的 SSH 私钥添加到 ssh-agent。系统会提示你输入密码，如图 5-10 所示。
   
   ![A429849_1_En_5_Fig10_HTML.jpg](img/A429849_1_En_5_Fig10_HTML.jpg)
   
   图 5-10. 将 SSH 私钥添加到 ssh-agent
   
   ```
   ssh-add ∼/.ssh/id_rsa
   ```

#### 在 Windows 上生成 SSH 密钥对

按照以下步骤生成 SSH 密钥对：

1. 打开 PuTTYgen。
   - 在“参数” ➤ “要生成的密钥类型”下：选择 `SSH-2 RSA`。
   - 接下来，点击“生成”按钮，并将鼠标悬停在密钥部分下方的空白区域，如（图 5-11）所示。
     
     ![A429849_1_En_5_Fig11_HTML.jpg](img/A429849_1_En_5_Fig11_HTML.jpg)
     
     图 5-11. 使用 PuTTYgen 生成 SSH 密钥对
   - 密钥生成后，在“密钥密码”字段中添加一个密码。通过在“确认密码”字段中重新输入密码来确认（图 5-12）。不过，创建密码并非强制要求。
     
     ![A429849_1_En_5_Fig12_HTML.jpg](img/A429849_1_En_5_Fig12_HTML.jpg)
     
     图 5-12. 保存公钥和私钥
   - 点击“保存公钥”和“保存私钥”按钮，下载公钥和私钥（图 5-12）。


#### 将 SSH 公钥复制到 GitHub

按照以下步骤将 SSH 公钥复制到 GitHub：

1. 登录你的 GitHub 账户。
2. 导航至 Settings ➤ Personal Settings ➤ SSH and GPG keys。
3. 在 SSH keys 部分，点击 New SSH key 按钮（图 5-13）。

   ![A429849_1_En_5_Fig13_HTML.jpg](img/A429849_1_En_5_Fig13_HTML.jpg)

   图 5-13. 在 GitHub 上添加公钥

4. 在下一页（图 5-14）中，执行以下操作：

   ![A429849_1_En_5_Fig14_HTML.jpg](img/A429849_1_En_5_Fig14_HTML.jpg)

   图 5-14. 输入 SSH 公钥

   1. 在 Title 字段中添加一个名称。
   2. 将你的公钥粘贴到 Key 字段中（输入密钥时请小心）。
   3. 点击 Add SSH key 按钮。系统会提示你输入 GitHub 账户密码。

5. 一个新的 SSH 密钥会出现在 SSH keys 部分，如图 5-15 所示。

   ![A429849_1_En_5_Fig15_HTML.jpg](img/A429849_1_En_5_Fig15_HTML.jpg)

   图 5-15. GitHub 上的新 SSH 密钥

#### 将 SSH 私钥复制到 Jenkins

按照以下步骤将 SSH 私钥对复制到 Jenkins：

1. 在 Jenkins 仪表盘中，导航至 Jenkins ➤ Credentials ➤ System ➤ Global credentials (unrestricted)。
2. 点击左侧菜单中的 Add Credentials 链接，以创建新的凭据（图 5-16）。

   ![A429849_1_En_5_Fig16_HTML.jpg](img/A429849_1_En_5_Fig16_HTML.jpg)

   图 5-16. 在 Jenkins 中添加 SSH 私钥

   1. 选择 Kind 为 SSH Username with private key。
   2. 在 Username 字段中添加一个用户名（可留空）。
   3. 在 Private key 字段下，选择 Enter directly 选项，并将私钥粘贴到文本框中（请小心粘贴 SSH 私钥）。
   4. 如果你创建过密码短语，则在 Passphrase 字段中输入它。
   5. 在 ID 字段中添加一个 ID，并在 Description 字段中添加一些描述。
   6. 完成后，点击 Save 按钮。

3. 新创建的 SSH 凭据会列出，如图 5-17 所示。

   ![A429849_1_En_5_Fig17_HTML.jpg](img/A429849_1_En_5_Fig17_HTML.jpg)

   图 5-17. 凭据列表

### 配置 GitHub 插件

为了让 Jenkins 能够与 GitHub 账户通信，我们需要在 Jenkins 内部配置 GitHub 插件。

1. 在 Jenkins 仪表盘中，导航至 Manage Jenkins ➤ Configure System。
2. 在 Configure System 页面上，向下滚动直到看到 GitHub 部分（图 5-18）。
   1. 点击 Add GitHub Server 按钮，并选择 GitHub Server。
   2. 为 Credentials 字段选择 GitHub token（本例中为 `github-jenkins-token`）。
   3. 保持 Manage hooks 选项未被勾选（我们将在本章后面看到此选项）。
   4. 你可以通过点击 Test connection 按钮来测试 GitHub 与 Jenkins 之间的连接。
   5. 保持其余字段不变（我们将在本章后面看到这些选项）。

   ![A429849_1_En_5_Fig18_HTML.jpg](img/A429849_1_En_5_Fig18_HTML.jpg)

   图 5-18. Jenkins 中的 GitHub 插件配置

### 在 GitHub 中创建 Webhooks

在接下来的部分中，我们将学习如何在 GitHub 中创建 webhooks，以便在版本控制系统发生更改时自动触发 Jenkins 中的 CI 管道。

1. 登录你的 GitHub 账户。
2. 打开你想要操作的 GitHub 仓库。点击 Settings（选项卡）。
   1. 在左侧菜单中，点击 Webhooks（图 5-19）。

   ![A429849_1_En_5_Fig19_HTML.jpg](img/A429849_1_En_5_Fig19_HTML.jpg)

   图 5-19. 在 GitHub 中创建新 webhook

   2. 在下一页中，点击 Add webhook 按钮以创建一个新的 webhook。

3. 如图 5-20 所示配置新的 webhook：

   ![A429849_1_En_5_Fig20_HTML.jpg](img/A429849_1_En_5_Fig20_HTML.jpg)

   图 5-20. 配置 webhook

   1. 在 Payload URL 下，添加你的 Jenkins URL，后跟 `github-webhook/`。
   2. 选择 Content type 为 `application/json`。
   3. 对于 "Which events would you like to trigger this webhook?" 字段，选择 Send me everything。
   4. 完成后点击 Add webhook 按钮。

4. 你可以看到新创建的 webhook，如图 5-21 所示。

   ![A429849_1_En_5_Fig21_HTML.jpg](img/A429849_1_En_5_Fig21_HTML.jpg)

   图 5-21. 新创建的 webhook

### 配置 Java、Git 和 Maven

为了构建我们的项目，我们需要 Java JDK、Maven 和 Git。按照以下步骤配置 Java、Git 和 Maven：

1. 在 Jenkins 仪表盘中，导航至 Manage Jenkins ➤ Global Tool Configuration。
2. 在 Global Tool Configure 页面上，转到 JDK 部分并点击 Add JDK 按钮（图 5-22）。
   1. 在 Name 字段下添加一个名称。
   2. 选择 Install automatically。
   3. 点击 Add Installer 按钮，并选择 Install from java.sun.com 选项。
   4. 为 Version 字段选择合适的版本，并同意许可协议。

   ![A429849_1_En_5_Fig22_HTML.jpg](img/A429849_1_En_5_Fig22_HTML.jpg)

   图 5-22. 配置 Java

   注意：使用此方法安装 Java 需要拥有 Oracle 账户。请点击 "Please enter your username/password" 链接，输入你的 Oracle 账户详细信息。

3. 接下来，向下滚动到 Git 部分（图 5-23）。
   1. 在 Name 字段下添加一个名称。
   2. 在 Path to Git executable 下添加 `git`（这假设你已在 Jenkins master 上安装了 Git）。
   3. 保持 Install automatically 选项未被勾选。

   ![A429849_1_En_5_Fig23_HTML.jpg](img/A429849_1_En_5_Fig23_HTML.jpg)

   图 5-23. 配置 Git

   注意：如果你使用 Git 作为版本控制工具，请确保它已安装在 Jenkins master 上。

4. 接下来，向下滚动到 Maven 部分（图 5-24）。

   ![A429849_1_En_5_Fig24_HTML.jpg](img/A429849_1_En_5_Fig24_HTML.jpg)

   图 5-24. 配置 Maven

   1. 点击 Add Maven 按钮。
   2. 在 Name 字段下添加一个名称。
   3. 选择 Install automatically 选项。
   4. 点击 Add Installer 按钮，并选择 Install from Apache。
   5. 为 Version 字段选择合适的版本。

### 安装 Pipeline Maven Integration 插件

按照以下步骤配置 Jenkins 的 Pipeline Maven Integration 插件。该插件将允许我们在管道代码中使用 Maven 配置。

1. 在 Jenkins 仪表盘中，点击 Manage Jenkins ➤ Plugin Manager ➤ Available（选项卡）。
2. 在 Filter 字段中输入 Pipeline Maven Integration Plugin 以搜索相应插件，如图 5-25 所示。

   ![A429849_1_En_5_Fig25_HTML.jpg](img/A429849_1_En_5_Fig25_HTML.jpg)

   图 5-25. 安装 Pipeline Maven Integration 插件

## 使用 Jenkins Pipeline 项目

让我们创建一个 Jenkins 管道。在下面的示例中，我使用的是 Jenkins 2.32.1，这是 Ubuntu 的稳定版本。我们的管道将从 GitHub 仓库下载代码，并使用 Maven 命令对其进行构建和单元测试。我们的管道将有两个阶段：第一个是 SCM 阶段，第二个是构建阶段。


### 在 Jenkins 中创建流水线项目

请按照以下步骤在 Jenkins 中创建一个流水线任务：

1.  在 Jenkins 仪表盘中，点击左侧菜单中的 `New Item` 链接。
2.  在接下来的页面（图 5-26）中，进行以下操作：
    -   在 `Enter an item name` 字段中输入名称来为你的流水线命名。
    -   在选项中选择 `Pipeline` 作为 Jenkins 项目类型。
    -   点击 `OK` 按钮。
3.  在流水线配置页面，向下滚动到 `Build Triggers` 部分。选择 `GitHub hook trigger for GITScm polling` 选项，如图 5-27 所示。
4.  接下来，向下滚动到 `Pipeline` 部分，并在 `Definition` 字段下选择 `Pipeline script`（图 5-28）。
5.  我们来探索一下 `Pipeline Syntax` 选项。为此，请点击 `Script` 框正下方的 `Pipeline Syntax` 链接。

#### Jenkins 中的流水线语法选项

流水线语法工具是 Jenkins 中将 UI 配置转换为代码的一个非常实用的工具。让我们来看看它的具体用法。

1.  流水线语法工具会在一个新标签页中打开。
2.  在接下来的页面中，找到 `Steps` 部分。
    -   在 `Sample Step` 字段中，你将看到大量的选项列表。
    -   从列表中选择 `checkout: General SCM` 选项。选择后，页面会刷新并显示一组新的可配置项（图 5-30）。
    -   在 `SCM` 字段中选择 `Git`。
    -   在 `Repositories ➤ Repository URL` 下，添加 GitHub 仓库的 SSH 链接。你可以在 GitHub 仓库页面找到你的仓库的 SSH 链接，如图 5-29 所示。
    -   在 `Credentials` 字段下，添加我们在前面章节中创建的 SSH 凭据（图 5-30）。
    -   保持其他所有选项不变。
    -   点击 `Generate Pipeline Script` 按钮。
    -   复制并保存生成的代码。（稍后会用到。）
3.  现在，从 `Sample Step` 下的可用选项列表中选择 `node: Allocate node`。你会看到页面会刷新，显示新的可配置项（图 5-31）。
    -   在 `Label` 字段下添加 `master`。
    -   点击 `Generate Pipeline Script` 按钮。
    -   复制并保存生成的代码。（稍后会用到。）
4.  现在，从 `Sample Step` 下的可用选项列表中选择 `stage: Stage`（图 5-32）。
    -   在 `Stage Name` 字段下添加 `scm`。
    -   点击 `Generate Pipeline Script` 按钮。
    -   复制并保存生成的代码。（稍后会用到。）
5.  为另一个名为 `build` 的阶段创建代码，如图 5-33 所示。复制生成的代码。
6.  现在，从 `Sample Step` 下的可用选项列表中选择 `withMaven: Provide Maven environment`（图 5-34）。
    -   在 `Maven` 字段下选择 `Default Maven`。
    -   在 `JDK` 字段下选择 `Default Java`。
    -   保持其余字段不变。
    -   点击 `Generate Pipeline Script` 按钮。
    -   复制并保存生成的代码。（稍后会用到。）
7.  现在，从 `Sample Step` 下的可用选项列表中选择 `sh: Shell Script`（图 5-35）。
    -   在 `Shell Script` 字段内部，输入以下代码：
    ```
    mvn clean install
    ```
    -   点击 `Generate Pipeline Script` 按钮。
    -   复制并保存生成的代码。（稍后会用到。）
8.  到目前为止我们生成的组合代码，如下所示：
    ```
    node('master') {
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
9.  切换回 Jenkins 流水线配置页面。将上述代码粘贴到 `Script` 字段下，如图 5-36 所示。

### 测试 Jenkins 流水线项目

现在，让我们对 GitHub 上的代码做一些更改，看看流水线的实际运行情况。

#### 在 GitHub 中进行一些更改

请按照以下步骤在 GitHub 上创建一些更改：

1.  登录 GitHub 账户，尝试对代码进行一些更改。或者，如果你已经克隆了 GitHub 仓库，则尝试提交一些更改并将其推送到你的 GitHub 仓库。
2.  在下面的示例中，我对 `.pom` 文件进行了一些更改；我直接在 GitHub 上进行此操作。参见图 5-37。
3.  如下面的图 5-38 所示，我将更改提交到了 `master` 分支。



### Jenkins Pipeline 项目实战

当你在 GitHub 仓库中提交或推送更改时，Jenkins Pipeline 就会被触发。

1.  要查看实际操作，请从 Jenkins 仪表盘快速点击 Pipeline 项目（在我们的示例中是 `hello-world-pipeline`）。
2.  在 Pipeline 页面上，您可以看到阶段视图，如图 5-39 所示。

![A429849_1_En_5_Fig39_HTML.jpg](img/A429849_1_En_5_Fig39_HTML.jpg)

**图 5-39.** Pipeline 正在运行

3.  尝试将鼠标悬停在任一阶段上。您会看到一个指向日志的链接，该日志特定于相应的阶段，如图 5-40 所示。

![A429849_1_En_5_Fig40_HTML.jpg](img/A429849_1_En_5_Fig40_HTML.jpg)

**图 5-40.** 运行中的日志

4.  点击日志将打开一个小窗口，其中显示正在运行的日志。图 5-41 预览了部分运行日志的内容。

![A429849_1_En_5_Fig41_HTML.jpg](img/A429849_1_En_5_Fig41_HTML.jpg)

**图 5-41.** 阶段日志

5.  在 Pipeline 页面上，点击 `GitHub Hook Log` 以查看 GitHub 推送详情（图 5-42）。

![A429849_1_En_5_Fig42_HTML.jpg](img/A429849_1_En_5_Fig42_HTML.jpg)

**图 5-42.** GitHub 推送详情

### 使用 Jenkins 多分支 Pipeline 项目

Jenkins 多分支 Pipeline 肯定需要一个 `Jenkinsfile`。所有 Pipeline 步骤和阶段都在 `Jenkinsfile` 内部进行配置（编写）。此 `Jenkinsfile` 与源代码一起存储在您的版本控制系统（Git、GitHub 等）中。

Jenkins 多分支项目配置仅包含关于 GitHub 或 Git 仓库的信息，不包含其他内容。此多分支 Pipeline 同样依赖于 Webhooks。

#### 为 GitHub 账户创建凭据

由于多分支 Pipeline 不接受 SSH 密钥对身份验证，我们需要在 Jenkins 内部添加 GitHub 账户凭据。

1.  从 Jenkins 仪表盘点击 `凭据` ➤ `系统` ➤ `全局凭据 (不受限制)`。
2.  点击左侧菜单中的 `添加凭据` 链接。
3.  在下一页（图 5-43）中，执行以下操作：
    1.  在 `类型` 字段下选择 `用户名和密码`。
    2.  在 `用户名` 字段下添加您的 GitHub 账户用户名。
    3.  在 `密码` 字段下添加您的 GitHub 账户密码。
    4.  分别在 `ID` 和 `描述` 字段中添加一些 ID 和描述。
    5.  完成后，点击 `确定` 按钮。

![A429849_1_En_5_Fig43_HTML.jpg](img/A429849_1_En_5_Fig43_HTML.jpg)

**图 5-43.** Jenkins 中的 GitHub 账户凭据

#### 创建多分支 Pipeline 项目

请按照以下步骤在 Jenkins 中创建一个多分支 Pipeline 任务：

1.  从 Jenkins 仪表盘点击 `新建任务`。
    1.  在 `输入一个任务名称` 字段下为您的新的 Pipeline 添加一个名称（图 5-44）。

![A429849_1_En_5_Fig44_HTML.jpg](img/A429849_1_En_5_Fig44_HTML.jpg)

**图 5-44.** 创建多分支 Pipeline 任务

    2.  从项目类型选项中选择 `多分支流水线`，然后点击 `确定` 按钮。

2.  在任务配置页面上，向下滚动直到看到 `分支源` 部分（图 5-45）。

![A429849_1_En_5_Fig45_HTML.jpg](img/A429849_1_En_5_Fig45_HTML.jpg)

**图 5-45.** 配置 GitHub 仓库

    1.  点击 `添加源` 按钮，然后选择 `GitHub`。
    2.  在 `所有者` 字段下，添加您的 GitHub 账户名称。
    3.  在 `扫描凭据` 下，添加之前在 Jenkins 中创建的 GitHub 账户凭据。
    4.  `仓库` 字段将自动填充您 GitHub 账户下拥有的所有仓库列表。选择您希望 Jenkins 操作的仓库。
    5.  其余选项保持默认。

3.  向下滚动直到看到 `构建配置` 部分（图 5-46）。将 `模式` 选择为 `by Jenkinsfile`。

![A429849_1_En_5_Fig46_HTML.jpg](img/A429849_1_En_5_Fig46_HTML.jpg)

**图 5-46.** 选择从 `Jenkinsfile` 构建

4.  向下滚动到 `外观` 部分（图 5-47）。您可以选择在 Pipeline 页面上显示您的 GitHub 仓库头像。

![A429849_1_En_5_Fig47_HTML.jpg](img/A429849_1_En_5_Fig47_HTML.jpg)

**图 5-47.** 选择外观

5.  点击 `保存` 按钮以保存您的配置。
6.  创建多分支 Pipeline 后，Jenkins 会立即从 GitHub 获取分支详情并生成报告，如图 5-48 所示。

![A429849_1_En_5_Fig48_HTML.jpg](img/A429849_1_En_5_Fig48_HTML.jpg)

**图 5-48.** 分支索引日志

7.  要访问 `分支索引日志`，请从 Jenkins 多分支 Pipeline 页面点击 `分支索引` 链接。
8.  从日志中可以清楚地看到，Jenkins 多分支 Pipeline 在 GitHub 仓库中识别出一个 `master` 分支，但该分支上没有 `Jenkinsfile`。因此，它声明该 GitHub 仓库（更具体地说，该 GitHub 分支）不适合。
9.  那么，让我们向 GitHub 仓库添加一个 `Jenkinsfile`。

#### 使用 Jenkinsfile

请按照以下步骤使用 `Jenkinsfile`：

1.  从我们之前的 Pipeline 项目中获取构建脚本。以下是 Pipeline 项目中的代码。

```
node('master') {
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

2.  从上述代码中删除下面这一部分（scm stage）。

```
stage('scm') {
checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'github-jenkins-ssh-key', url: 'git@github.com:pro-continuous-delivery/hello-world-example.git']]])
}
```

3.  然后在其位置添加以下命令：

```
checkout scm
```

4.  修改后的代码应如下所示。

```
node('master') {
checkout scm
stage('build') {
withMaven(jdk: 'Default Java', maven: 'Default Maven') {
sh 'mvn clean install'
}
}
}
```

5.  打开一个文本编辑器，将上述内容粘贴进去，并保存为 `Jenkinsfile`。
6.  将这个新的 `Jenkinsfile` 添加到您本地机器上的克隆仓库中，并执行提交 + 推送操作（如果您已在本地机器上创建了 GitHub 仓库的克隆）。
7.  或者，直接将其添加到您的 GitHub 仓库中，如图 5-49 所示。

![A429849_1_En_5_Fig49_HTML.jpg](img/A429849_1_En_5_Fig49_HTML.jpg)

**图 5-49.** 将 `Jenkinsfile` 添加到 GitHub 仓库

8.  通过在 `master` 分支上添加一些评论来提交新的 `Jenkinsfile`，如图 5-50 所示。

![A429849_1_En_5_Fig50_HTML.jpg](img/A429849_1_En_5_Fig50_HTML.jpg)

**图 5-50.** 在 GitHub 上提交更改

9.  提交完成后，Jenkins 主节点上的多分支 Pipeline 即被触发。要查看此情况，请从 Jenkins 仪表盘点击我们的多分支 Jenkins Pipeline。
10. 如图 5-51 所示，您可以看到在多分支 Pipeline 项目内部创建了一个名为 `master` 的新 Pipeline。

![A429849_1_En_5_Fig51_HTML.jpg](img/A429849_1_En_5_Fig51_HTML.jpg)

**图 5-51.** `master` 分支的 Pipeline



### 在 GitHub 仓库上创建新分支

在 GitHub 仓库上创建新分支时，Jenkins 多分支流水线会自动检测到该分支，并根据 `Jenkinsfile` 为其创建一条流水线。要观察此过程，让我们在 GitHub 上创建一个新分支。

1.  如您所见，我正在从 `master` 分支创建一个名为 `feature-branch-1` 的新分支（图 5-52）。
    
    ![A429849_1_En_5_Fig52_HTML.jpg](img/A429849_1_En_5_Fig52_HTML.jpg)
    
    **图 5-52.** 在 GitHub 仓库上创建新分支
    
    注意：因为我们是从 `master` 分支创建的名为 `feature-branch-1` 的分支，所以此时该分支上的 `Jenkinsfile` 与 `master` 分支上的完全相同。不过，我们也可以修改它，在其中包含一套不同的步骤和任务。

2.  我创建分支的那一刻，GitHub 就会通知 Jenkins，多分支流水线项目就会被触发。要查看此情况，请转到 Jenkins 仪表盘并点击多分支流水线项目。您会看到其内部有两条流水线：一条用于 `master` 分支，另一条用于 `feature-branch-1` 分支，如图 5-53 所示。
    
    ![A429849_1_En_5_Fig53_HTML.jpg](img/A429849_1_En_5_Fig53_HTML.jpg)
    
    **图 5-53.** 针对 `feature-branch-1` 分支的流水线

3.  在多分支流水线项目页面中，点击**分支索引**链接。您将看到 Jenkins 现在拥有了 GitHub 仓库上这两个分支的详细信息，如图 5-54 所示。
    
    ![A429849_1_En_5_Fig54_HTML.jpg](img/A429849_1_En_5_Fig54_HTML.jpg)
    
    **图 5-54.** 分支索引日志

### 管理 GitHub Webhook 的更好方法

到目前为止，我们一直在使用手动方式在 GitHub 上创建 Webhook。但是，在本节中，我们将讨论一些其他更优的配置 Webhook 的方法。

1.  使用 GitHub 服务（手动方式）
2.  在 Jenkins 中使用 GitHub 插件（自动方式）

#### 使用 GitHub 服务

GitHub 为 Jenkins 等流行工具提供了一些内置的集成支持（服务）。使用这些为 Jenkins 预建的服务，例如 **Jenkins（Git 插件）**和 **Jenkins（GitHub 插件）**，当版本控制系统有推送操作时，就可以自动触发 Jenkins CI 流水线。

1.  登录您的 GitHub 账户。
2.  打开您的仓库主页，点击**设置**（标签页）。
3.  在左侧菜单中，点击 **Webhooks**，然后删除我们迄今为止配置的所有现有 Webhook。
4.  接下来，在左侧菜单中，点击**集成与服务**。
    -   在后续页面上的**服务**部分下，点击**添加服务**按钮。
    -   通过输入 **Jenkins（GitHub 插件）** 来搜索它，如图 5-55 所示。

      ![A429849_1_En_5_Fig55_HTML.jpg](img/A429849_1_En_5_Fig55_HTML.jpg)

      **图 5-55.** 添加 Jenkins (GitHub 插件) 服务

5.  在结果页面（图 5-56）上，执行以下操作：
    -   在 **Jenkins hook url** 字段中添加 Jenkins Webhook URL，如下所示。
    -   点击**添加服务**按钮。

      ![A429849_1_En_5_Fig56_HTML.jpg](img/A429849_1_En_5_Fig56_HTML.jpg)

      **图 5-56.** 配置 GitHub 服务

6.  该服务即被添加，如图 5-57 所示。

   ![A429849_1_En_5_Fig57_HTML.jpg](img/A429849_1_En_5_Fig57_HTML.jpg)

   **图 5-57.** 新的 GitHub 服务

7.  尝试在 GitHub 仓库上做一些提交，看看新的 GitHub 服务是否生效。

#### 从 Jenkins 自动管理 Webhook

我们可以让 Jenkins 自动在 GitHub 上创建个人访问令牌和 Webhook，所有这些都使用 GitHub 账户信息：

1.  为此，请删除 GitHub 上所有的 Webhook、服务和个人访问令牌。
2.  同时，删除在 Jenkins 凭据页面中创建的 GitHub 令牌密钥。
3.  转到 **Manage Jenkins** ➤ **Configure System**（管理 Jenkins ➤ 配置系统）。
    -   向下滚动到 **GitHub** 部分（图 5-58）。

      ![A429849_1_En_5_Fig58_HTML.jpg](img/A429849_1_En_5_Fig58_HTML.jpg)

      **图 5-58.** 配置 GitHub 插件 1

    -   选中**管理 Hook** 复选框。
    -   点击在 **Add GitHub Server** 按钮之后的**高级…**按钮（图 5-58）。
    -   在**附加操作**下，点击**管理附加 GitHub 操作**按钮，并选择**将登录名和密码转换为令牌**（图 5-59）。

      ![A429849_1_En_5_Fig59_HTML.jpg](img/A429849_1_En_5_Fig59_HTML.jpg)

      **图 5-59.** 配置 GitHub 插件 2

    -   您将看到更多选项（图 5-60）。请执行以下操作：

      ![A429849_1_En_5_Fig60_HTML.jpg](img/A429849_1_En_5_Fig60_HTML.jpg)

      **图 5-60.** 配置 GitHub 插件 3

    -   在 **GitHub API URL** 字段下，添加您组织的 GitHub URL。如果是一个公共仓库，则保留该字段的默认选项，如下所示。
    -   选择**来自凭据**选项，然后在**凭据**字段中，添加我们在前面章节中创建的 GitHub 账户凭据。
    -   接下来，按下**创建令牌凭据**按钮。此操作将在您的 GitHub 账户上创建一个个人访问令牌。
    -   在**凭据**下，选择我们在 Jenkins 中创建的 GitHub 账户凭据。
    -   点击**测试连接**按钮，测试 Jenkins 与 GitHub 之间的连接（图 5-61）。

      ![A429849_1_En_5_Fig61_HTML.jpg](img/A429849_1_En_5_Fig61_HTML.jpg)

      **图 5-61.** 配置 GitHub 插件 4

    -   点击**重新注册所有作业的 Hook** 按钮。这将为到目前为止我们创建的两个 Jenkins 流水线在 GitHub 上创建所有必要的 Webhook（图 5-61）。

4.  让我们登录 GitHub 并检查自动创建的 Webhook 和个人访问令牌。
5.  导航至 **Settings** (GitHub 账户) ➤ **Developer settings** ➤ **Personal access tokens**（设置 ➤ 开发者设置 ➤ 个人访问令牌）。
6.  您会看到一个新的个人访问令牌，如图 5-62 所示。

   ![A429849_1_En_5_Fig62_HTML.jpg](img/A429849_1_En_5_Fig62_HTML.jpg)

   **图 5-62.** 自动生成的个人访问令牌

7.  导航至 **Settings** (仓库) ➤ **Developer settings** ➤ **Personal access tokens**（设置 ➤ 开发者设置 ➤ 个人访问令牌）。
8.  您会看到一个新的 Webhook，如图 5-63 所示。

   ![A429849_1_En_5_Fig63_HTML.jpg](img/A429849_1_En_5_Fig63_HTML.jpg)

   **图 5-63.** 自动生成的 Webhook

9.  从 Jenkins 仪表盘，导航至 **Jenkins** ➤ **Credentials** ➤ **System** ➤ **Global credentials (unrestricted)**（Jenkins ➤ 凭据 ➤ 系统 ➤ 全局凭据（无限制））。
10. 您会看到自动生成的个人访问令牌已添加到 Jenkins 凭据中，如图 5-64 所示。

    ![A429849_1_En_5_Fig64_HTML.jpg](img/A429849_1_En_5_Fig64_HTML.jpg)

    **图 5-64.** 凭据列表



## 总结

在本章中，我们学习了如何使用仅包含两个阶段（`scm` 和 `build`）的流水线脚本（流水线即代码）来创建简单的 CI 流水线。我们还学习了如何使用 Jenkins 多分支流水线和 `Jenkinsfile`。除此之外，我们还学习了如何在 GitHub 中配置 Webhook 以及在 Jenkins 中创建凭据。

本章的目的是通过一个简单示例，向读者介绍 Jenkins 流水线任务、多分支流水线任务以及 `Jenkinsfile`。不过，我们将在后续章节中进一步学习 Jenkins 流水线的步骤/语法。

在下一章中，我们将学习如何使用 Docker 和 Kubernetes 搭建分布式构建集群。我们还将创建简单的流水线来测试这些集群上的构建。除此之外，使用 Jenkins 和 GitHub 实现预测试提交也是第 6 章的讨论主题。

