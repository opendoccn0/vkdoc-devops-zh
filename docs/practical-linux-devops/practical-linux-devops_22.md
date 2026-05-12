# openssl dhparam -out /etc/gitlab/ssl/gitlab.devops.lab.pem 2048

编辑完成后，运行 `gitlab-ctl reconfigure` 来应用更改。最后，打开浏览器并访问 [`gitlab.devops.lab`](https://gitlab.devops.lab)。你会看到证书警告页面。点击**高级**按钮，然后点击**安全前往/接受风险并继续**链接，即可进入 GitLab 主登录页面。如果遇到 502 错误，表示 GitLab 尚未完全启动运行。稍等片刻后刷新浏览器。

要登录到管理面板，使用 `root` 作为用户名，密码来自安装时创建的文件。成功登录后，建议通过点击面板右上角的图标、在菜单中选择**编辑个人资料**，然后选择**密码**进行修改，来更改 root 密码。

若要创建日常使用的用户账户，请前往面板顶部的**主菜单**，选择**管理**。在“概览”下选择**用户**，创建一个新的非 root 用户。输入类似 `jadams` 的用户名和你的实验室邮箱地址。该用户名可与你在 GitHub 上设置的用户名一致，但也可以随意设置；将来你可以创建多个账户，但邮箱地址不能重复使用。

或者，你可以退出 `root` 账户，在主 GitLab 登录页面点击“注册”链接，添加你的用户账户基本信息。参见图 10-4 中的示例。使用此方法时，你需要以 `root` 身份重新登录面板来批准该用户——这是 GitLab 默认的安全特性。

![](img/523999_1_En_10_Fig4_HTML.jpg)

表单中包含名字、姓氏、用户名、邮箱、密码等输入选项，以及一个注册按钮。下方也提供了登录选项。

**图 10-4** 在 GitLab 面板中创建非 root 用户

用户创建完成后，登录并选择你的用户类型。你将进入 GitLab 主面板，在此可以通过点击**创建项目**按钮，然后选择**创建空白项目**来创建新的仓库（此处称为项目）。与 GitHub 仓库类似，为项目指定相同名称（`my-test-repo`），可选填描述，并将其初始设置为**公开**。你可以保持“使用 README 初始化仓库”复选框保持选中状态。

为了能将内容推送到新的 GitLab 服务器，你需要像在 GitHub 中那样添加 SSH 密钥。创建新仓库时，你可能会看到**添加 SSH 密钥**的横幅，点击它可以进入 SSH 设置页面。你也可以通过点击右上角的个人资料、选择**编辑个人资料**，然后在左侧菜单中选择**SSH 密钥**来开始此过程。你可以像在 GitHub 中一样添加密钥，并复用你的 `~/.ssh/github_rsa.pub` 密钥来完成此步骤。

### 使用你的新 GitLab 仓库

在以下示例中，你将更改之前创建的指向 GitHub 的 `git origin`，并将其指向新的 GitLab 服务器。实际上你可以拥有多个 origin（允许同时推送到多个远程 Git 仓库），但为了简单起见，这里我们直接用新 origin 替换旧 origin。

回到工作站 Linux 终端，进入 `my-test-repo` 目录，执行以下命令来重命名原有的 GitHub origin 并添加新的 GitLab origin：

```
$ cd ~/my-test-repo
$ git remote rename origin github_origin
$ git remote add origin git@gitlab.devops.lab:username/my-test-repo.git
```

现在你可以将内容推送到 GitLab 服务器。由于工作目录是干净的（之前的提交都已处理），请编辑 `example.txt` 文件进行修改，然后提交：

```
$ echo "some more text" >> example.txt
$ git add .
$ git commit -m "首次推送到 GitLab。"
$ git push -u origin master
```

如果你在 GitLab 面板中查看 [`gitlab.devops.lab/username/my-test-repo`](https://gitlab.devops.lab/username/my-test-repo) 的活动，你会看到 `master` 分支中的内容。如果你执行的是 `git push -u origin --all` 命令，则会推送所有分支，即 `master` 和 `newbranch`（如果你没有删除它）。推送成功后，你会看到仓库面板中的内容，并收到发送到 DevOps 实验室邮箱的邮件，其中显示了你刚才操作的详细信息。

### 其他 GitLab 功能

GitLab 提供的功能远不止在仓库中存储内容。你可以为代码项目创建 Wiki、创建制品注册表、与 Kubernetes（用于容器部署）和 Terraform（用于自动化配置）集成等等。其中最有价值的功能之一是 GitLab 的 CI/CD 能力。你可以用它来自动化地将代码部署到实际运行的服务器（包括 Docker 主机）。

关于如何设置这些功能，我不会提供太多细节，但面板中提供了大量帮助。拥有自己的 GitLab 服务器后，你可以尽情尝试当今最流行的 DevOps 实践。

### 关于 CI/CD 的一点说明

持续集成/持续交付是现代软件开发中自动构建、测试和部署代码的实践。当开发者将代码推送到 GitHub、GitLab 或其他 Git 仓库时，这些操作可以作为软件开发周期中复杂步骤的触发器。在本节中，你将看到创建所谓 *流水线* 所涉及的一些步骤。

在 DevOps 术语中，流水线是脚本化的自动化步骤，在 GitLab 中通过你创建并放置在每个代码仓库（如 `my-test-repo`）中的 `.gitlab-ci.yml` 文件来定义。这些是简单的 YAML 文件，定义了流水线的阶段和要运行的特定任务。任务可以用于使用代码检查工具（如在 Chef 代码上使用 Chef `Cookstyle`）测试代码、打包 Docker 镜像、推送到 Docker Hub、部署到 Docker 主机等。选项非常丰富，使用“流水线”这个术语很有帮助，因为它有助于想象逻辑流程中的曲折流转。如果出现故障，你和你的同事可以立即看到问题所在，从而进行代码修改并反复启动自动化流程。

### 创建 GitLab Runner

在执行流水线之前，GitLab 需要有一个地方来运行你定义的任务。这个地方被称为 *runner*。Runner 通常是一个独立的虚拟机，上面安装了 `gitlab-runner` 以及执行所需任务所需的软件包。例如，如果你只是运行简单的 Bash 命令，runner 服务器需要安装 `Bash`。如果你要运行 Ansible playbook 或 Chef 自动化操作，runner 则需要安装这些软件包。可以将 runner 视为一种你实际上从不登录使用的工作站。GitLab 用它来替你执行 CI/CD 工作。

要创建 runner，在 Proxmox 中启动一个新的 Ubuntu 虚拟机，并将其主机名设置为 `runner.devops.lab`。配置 DNS，将主机指向 DevOps 实验室子网中的某个地址，例如 `10.128.1.41`。

系统启动后，从终端登录并运行以下命令来安装 `gitlab-runner` 软件包。GitLab 支持大多数 Linux 发行版的版本，因此你不限于使用 Ubuntu。

首先，添加仓库：

> **提示：** 为了避免每次运行 `sudo` 时都输入密码，你可以在 `/etc/sudoers.d/` 中添加一个文件来实现自动授权：  
> `$ sudo echo "jadams ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/jadams`

```
$ curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
```

安装软件包：

```
$ sudo gitlab-runner restart
```



#### 向你的 GitLab 实例注册 Runner

为了使你的 Runner 和 GitLab 能够通信，它们之间需要共享一份受信任的证书。这个过程可能比较复杂，但只要你完成了之前的步骤，在初始配置 GitLab 时更新了 `openssl.cnf` 文件，那么下面的步骤就能让自签名证书正常工作。这些步骤会将必要的文件从你的 `gitlab.devops.lab` 服务器复制到你的 `runner.devops.lab` 服务器。

**注意**：为你的 Runner 服务器配置共享的 SSH 凭证，以便无需密码即可访问你的 GitLab 服务器，这会很有帮助。在你的 Runner 服务器上使用 `ssh-keygen` 在 `~/.ssh/` 目录下创建 `id_rsa` 凭证，然后使用 `ssh-copy-id root@gitlab.devops.lab` 将其共享给另一台服务器。

在你的 `runner.devops.lab` 服务器上，执行以下命令：

```
$ sudo mkdir /etc/gitlab-runner/certs
$ sudo scp -i ~/.ssh/id_rsa  root@gitlab:/etc/gitlab/ssl/gitlab.devops.lab{.crt,.pem} /etc/gitlab-runner/certs/

# 注册你的 Runner
sudo gitlab-runner register --url https://gitlab.devops.lab/ --registration-token GR1348941s8WR5SgT8Zyr5uy3jXkA
```

这个 `registration-token` 可以从你的 GitLab 仪表盘（以及相关说明）中的 `my-test-repo` 项目下的 **设置** ➤ **CI/CD** ➤ **Runner** 处获取。请使用该值替换上面示例中的令牌，**不要**使用示例中以**粗体**显示的值。系统会提示你输入一些值。在 `gitlab-runner register` 步骤中，只需按下 **回车** 键，直到系统要求你指定一个 **执行器**，该执行器决定了 Runner 如何执行你定义的 CI/CD 任务。当提示时，输入 `shell`。

配置完成后，在 `runner.devops.lab` 上重启 `gitlab-runner` 服务：

```
$ sudo systemctl restart gitlab-runner.service
```

#### 创建一条流水线

为了在你的 `my-test-repo` 中创建一条流水线——即每次你提交并将代码推送到 GitLab 时会自动运行的一系列操作——你可以使用基本的 GitLab CI/CD 示例。在你的 GitLab 仪表盘中，导航到 `my-test-repo` 项目。点击左侧菜单中的 **CI/CD**，然后点击 **编辑器**。点击 **创建新的 CI/CD 流水线** 来开始创建你的 `.gitlab-ci.yml` 文件。这将带你进入 **编辑** 标签页，你可以在仪表盘内直接编辑 YAML 文件。当然，你也可以在你本地工作站的 `my-test-repo` 中创建一个 `.gitlab-ci.yml` 文件，使用 VS Code 等工具进行编辑，然后将其推送到你的 GitLab 仓库。

清单 10-3 中展示的 GitLab 流水线示例是一条有效的流水线，尽管它只使用了一些简单的 `echo` 语句来输出信息，而不是执行实际的操作。

```
stages:
- build
- test
- deploy
build-job:
stage: build
script:
- echo "编译代码..."
- echo "编译完成。"
unit-test-job:
stage: test
script:
- echo "运行单元测试... 这大约需要 60 秒。"
- sleep 60
- echo "代码覆盖率为 90%"
lint-test-job:
stage: test
script:
- echo "代码检查中... 这大约需要 10 秒。"
- sleep 10
- echo "未发现代码检查问题。"
deploy-job:
stage: deploy
script:
- echo "部署应用程序..."
- echo "应用程序部署成功。"
```

*清单 10-3：包含阶段和任务的 GitLab 流水线示例*

在 **编辑** 视图中，你可以进行修改和实验。注意，每个 *任务* 都有一个名称（如 `build-job`、`unit-test-job`、`lint-test-job` 等），并且归属于文件顶部定义的三个 *阶段*（`build`、`test` 和 `deploy`）之一。这些名称后面跟着 `script:` 以及执行任务的命令。这种方式将任务组织起来，使其易于跟踪。

如果你点击 **可视化** 标签页，你将看到按 *阶段* 和 *任务* 显示的流水线，如图 10-5 所示。

![一个 GitLab 测试仓库的编辑器标签页，带有 master 菜单以及用于可视化构建的选项。下方提供了构建、测试和部署选项。](img/523999_1_En_10_Fig5_HTML.png)

*图 10-5：基本 GitLab CI/CD 流水线的可视化视图*

当你点击 **Lint** 标签页时，内置的代码检查工具会检查你的 `.gitlab-ci.yml` 的语法。此检查仅检查流水线文件，而不检查你可能添加到仓库中的任何代码的语法。

浏览一番后，返回 **编辑** 标签页，滚动到页面底部，点击 **提交更改** 按钮。在仪表盘中，当 GitLab 检查文件时，你会看到一个状态指示器在旋转，之后屏幕顶部会显示一些确认信息，如图 10-6 所示。

![一个主仓库的屏幕上，有一个文件处于待处理的流水线项目。下方文字显示：此 GitLab CI 配置有效。](img/523999_1_En_10_Fig6_HTML.png)

*图 10-6：保存（提交）的流水线确认信息*



