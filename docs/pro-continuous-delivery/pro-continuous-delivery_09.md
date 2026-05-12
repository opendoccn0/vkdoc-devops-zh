# 7. 使用 Jenkins 进行预测试提交

在本章中，我们将学习预测试提交以及使用 Jenkins 实现它们的方法。我们将利用 Git 的分布式特性以及 Jenkins 的构建前合并（Merge before build）功能来实现这一目标。

## 预测试提交

持续集成要求开发者将每一次变更（提交）都发布到集成/主分支。所有集成/主分支上的变更都会被构建、测试并进行质量分析，只有在这些步骤之后，我们才能知道一个变更是好是坏。而预测试提交（Gated Check-in）则确保并非所有变更，而只有那些好的变更才被允许进入集成/主分支。预测试提交通过对变更进行检查（构建、测试、分析），确保只将好的变更发布到集成/主分支。

持续集成和预测试提交各有其优势。如果你有大量开发技能一般的开发者，预测试提交是很好的选择，因为它能防止不良代码进入集成/主分支。但与此同时，这也会增加一个变更可供所有人使用所需的时间。

持续集成确保每一个变更都能尽快地被所有人获取。它也适用于构建时间较短（不到一小时）的情况。如果一个构建、测试和分析周期超过一小时，那么门控签入（Gated Check-in）则更为合适。

类似 Microsoft TFS 这样的工具具有执行门控签入的功能。然而，在本章中，我们将学习利用 Git 的分布式特性以及 Jenkins 的构建前合并功能来实现预测试提交。

### 使用 Jenkins 和 Git 进行预测试提交

让我们来理解门控签入的工作原理。我们首先做出以下假设：

-   我们将扮演开发者的角色。
-   使用的版本控制系统是 Git 或 GitHub。
-   在版本控制系统上，我们有集成/主分支和一个功能-1（Feature-1）分支。
-   我们使用 Jenkins 作为持续集成服务器，它也将执行预测试提交。
-   只有 Jenkins 被允许向集成/主分支（远程仓库）推送更改。

#### 阶段 1：开发者克隆远程仓库

在阶段 1，开发者将 GitHub 仓库克隆到他的本地机器上，如图 7-1 所示。

![A429849_1_En_7_Fig1_HTML.jpg](img/A429849_1_En_7_Fig1_HTML.jpg)

图 7-1. 阶段 1

#### 阶段 2：开发者处理他的代码本地副本

在阶段 2，开发者执行以下步骤（图 7-2）。

![A429849_1_En_7_Fig2_HTML.jpg](img/A429849_1_En_7_Fig2_HTML.jpg)

图 7-2. 阶段 2

1.  开发者在 `Feature-1`（本地仓库）分支上进行了一些更改并提交了更改。
2.  随后，开发者在本地机器上进行了构建和单元测试。
3.  如果构建通过，开发者将他的更改推送到远程仓库的 `Feature-1` 分支。
4.  与此同时，远程仓库的 `master` 分支也发生了变化。

#### 阶段 3：Jenkins 对代码执行预测试

阶段 3 会执行以下步骤（图 7-3）。

![A429849_1_En_7_Fig3_HTML.jpg](img/A429849_1_En_7_Fig3_HTML.jpg)

图 7-3. 阶段 3

1.  一旦 Jenkins 检测到远程仓库的 `Feature-1` 分支上有变更，预测试提交的 pipeline 就会被启动。
2.  首先，Jenkins 克隆远程仓库。
3.  接下来，Jenkins 执行从 `Feature-1` 分支（本地仓库）到 `Master` 分支（本地仓库）的合并。
4.  如果合并成功，Jenkins 在 `Master` 分支（本地仓库）上执行构建。
5.  如果构建和单元测试成功，Jenkins 将代码推送到远程仓库的 `Master` 分支。



### 创建詹金斯流水线以实现预测试提交

现在让我们创建一个詹金斯流水线来实现上一节中讨论的场景。

1.  在詹金斯仪表盘中，点击新建任务。
    1.  选择詹金斯任务类型为流水线（图 7-4）。

![A429849_1_En_7_Fig4_HTML.jpg](img/A429849_1_En_7_Fig4_HTML.jpg)

图 7-4. 詹金斯流水线脚本

    2.  在 `Enter an item name` 字段中，为新的詹金斯流水线添加一个名称。
    3.  点击 `OK` 按钮继续配置我们新的詹金斯流水线。

2.  进入詹金斯流水线配置页面后，向下滚动到 `Build Triggers` 部分，勾选 `GitHub hook trigger for GITScm polling` 选项。
3.  继续向下滚动到 `Pipeline` 部分。
4.  在 `Definition` 选项下，可以选择 `Pipeline script`。
5.  点击 `Pipeline Syntax` 链接。
6.  在打开的页面（图 7-5）中，在 `Sample Step` 字段下选择 `node: Allocate node`。

![A429849_1_En_7_Fig5_HTML.jpg](img/A429849_1_En_7_Fig5_HTML.jpg)

图 7-5. 用于分配节点的流水线代码

    1.  在 `Label` 字段下添加 `master`。
    2.  点击 `Generate Pipeline Script` 按钮。
    3.  复制并保存代码。（稍后我们会用到。）

7.  接下来，从 `Sample Step` 字段中选择 `stage: Stage` 选项（图 7-6）。

![A429849_1_En_7_Fig6_HTML.jpg](img/A429849_1_En_7_Fig6_HTML.jpg)

图 7-6. 用于创建阶段的流水线代码

    1.  在 `Stage Name` 字段下添加 `scm`。
    2.  点击 `Generate Pipeline Script` 按钮。
    3.  复制并保存代码。（稍后我们会用到。）

8.  为另一个名为 `build and push` 的阶段创建代码。复制生成的代码。（稍后我们会用到。）
9.  接下来，从 `Sample Step` 字段中选择 `checkout: General SCM` 选项（图 7-7）。执行此操作后，页面会刷新，显示一组新的可配置项。
    1.  为 `SCM` 字段选择 `Git`。
    2.  在 `Repositories` ➤ `Repository URL` 下，添加 GitHub 仓库的（http 链接）。
    3.  在 `Credentials` 字段下，选择 GitHub 令牌。
    4.  在 `Branches to build` ➤ `Branch Specifier (blank for 'any')` 字段下，添加以下行：

```
:origin/feature-\d{1}
```

5.  其他所有选项保持不变。

![A429849_1_En_7_Fig7_HTML.jpg](img/A429849_1_En_7_Fig7_HTML.jpg)

图 7-7. 为 SCM 生成代码

    6.  在 `Additional Behaviours` 下点击 `Add` 按钮，然后选择 `Merge before build` 选项（图 7-8）。

![A429849_1_En_7_Fig8_HTML.jpg](img/A429849_1_En_7_Fig8_HTML.jpg)

图 7-8. 使用 `Merge before build` 选项

    7.  在 `Name of repository` 字段下添加 `origin`（图 7-9）。

![A429849_1_En_7_Fig9_HTML.jpg](img/A429849_1_En_7_Fig9_HTML.jpg)

图 7-9. 配置 `Merge before build` 设置

    8.  在 `Branch to merge to` 字段下添加 `master`。
    9.  其余选项保留默认值。
    10.  点击 `Generate Pipeline Script` 按钮（图 7-10）。

![A429849_1_En_7_Fig10_HTML.jpg](img/A429849_1_En_7_Fig10_HTML.jpg)

图 7-10. 为 SCM 生成的代码

    11. 复制并保存代码。（稍后我们会用到。）

**注意：** 从生成的流水线代码中删除以下代码行：`mergeStrategy: <object of type org.jenkinsci.plugins.gitclient.MergeCommand.Strategy>`

10.  接下来，从 `Sample Step` 字段中选择 `withMaven: Provide Maven environment` 选项。执行此操作后，页面会刷新，显示一组新的可配置项（图 7-11）。

![A429849_1_En_7_Fig11_HTML.jpg](img/A429849_1_En_7_Fig11_HTML.jpg)

图 7-11. 为 Maven 生成的代码

    1.  在 `Maven` 字段下选择 `Default Maven`。
    2.  在 `JDK` 字段下选择 `Default JDK`。
    3.  点击 `Generate Pipeline Script` 按钮。
    4.  复制并保存代码。（稍后我们会用到。）

11.  在 `withMaven` 代码块下添加以下代码行：

```
sh ('mvn clean install')
```

12.  接下来，从 `Sample Step` 字段中选择 `withCredentials: Bind credentials to variables` 选项。执行此操作后，页面会刷新，显示一组新的可配置项（图 7-12）。

![A429849_1_En_7_Fig12_HTML.jpg](img/A429849_1_En_7_Fig12_HTML.jpg)

图 7-12. 为 `withCredentials` 生成的代码

    1.  点击 `Add` 按钮，然后从选项中选择 `Bindings` ➤ `Secret text`。
    2.  在 `Variable` 字段下添加 `github-token`。
    3.  在 `Credentials` 字段下选择 GitHub 令牌。
    4.  点击 `Generate Pipeline Script` 按钮。
    5.  复制并保存代码。（稍后我们会用到。）

13.  在 `push` 阶段代码块下添加以下代码行：

```
sh("git tag -a ${BUILD_NUMBER} -m 'Jenkins'")
sh("git push https://${credentials}@github.com/pro-continuous-delivery/hello-world-example.git HEAD:master --tags")
```

14.  最终的完整组合代码应如下所示：

```
node('master'){
    stage('scm'){
        checkout changelog: true, poll: true, scm: [$class: 'GitSCM', branches: [[name: ':origin/feature-\\d{1}']], doGenerateSubmoduleConfigurations: false, extensions: [[$class: 'PreBuildMerge', options: [fastForwardMode: 'FF', mergeRemote: 'origin', mergeTarget: 'master']]], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'github-account', url: 'https://github.com/pro-continuous-delivery/hello-world-example.git']]]
    }
    stage('build'){
        withMaven(jdk: 'Default Java', maven: 'Default Maven') {
            sh ('mvn clean install')
        }
    }
    stage('push'){
        withCredentials([string(credentialsId: '9d4d09c5-3fc8-46ec-97ff-84d3974f3504', variable: 'credentials')]) {
            sh("git tag -a ${BUILD_NUMBER} -m 'Jenkins'")
            sh("git push https://${credentials}@github.com/pro-continuous-delivery/hello-world-example.git HEAD:master --tags")
        }
    }
}
```

15.  在流水线配置页面中，将上述代码添加到 `Script` 字段中（图 7-13）。

![A429849_1_En_7_Fig13_HTML.jpg](img/A429849_1_En_7_Fig13_HTML.jpg)

图 7-13. 将代码添加到脚本字段

16.  点击页面底部的 `Save` 按钮保存配置。



### 在 GitHub 上创建特性分支

我们将创建一个特性分支来对代码进行一些修改。在特性分支上所做的更改将由 Jenkins 进行测试。如果测试成功，Jenkins 会将特性分支上的更改合并到主分支。

1.  登录到你的 GitHub 账户，在你的仓库下创建一个名为 `feature-1` 的新分支，如图 7-14 所示：

    ![A429849_1_En_7_Fig14_HTML.jpg](img/A429849_1_En_7_Fig14_HTML.jpg)

    图 7-14. 创建特性分支  
2.  切换到 `feature-1` 分支并修改你的 `Message.java` 文件。我已将返回消息从“Hello World!”修改为“Hi, How are you?”（第 5 行），如图 7-15 所示。

    ![A429849_1_En_7_Fig15_HTML.jpg](img/A429849_1_En_7_Fig15_HTML.jpg)

    图 7-15. 修改 `Message.java` 文件  
3.  修改 `MessageTest.java` 文件以确保我们的测试通过。我已将 `containersString` 从“Hello”修改为“Hi,”（第 14 行），如图 7-16 所示。

    ![A429849_1_En_7_Fig16_HTML.jpg](img/A429849_1_En_7_Fig16_HTML.jpg)

    图 7-16. 修改 `MessageTest.java` 文件  
4.  提交这两个文件以触发 Jenkins 中的构建。  
5.  转到 Jenkins 仪表板并点击 Jenkins 流水线。在我们的示例中，它是 `pre_test_commits_using_Jenkins`。如图 7-17 所示，你可以看到流水线成功运行，并且代码在成功构建后已成功推送到远程主分支。

    ![A429849_1_En_7_Fig17_HTML.jpg](img/A429849_1_En_7_Fig17_HTML.jpg)

    图 7-17. Jenkins 流水线阶段视图  
6.  登录到你的 GitHub 账户，并在相应的仓库下查看主分支的提交历史，如图 7-18 所示。你可以看到我们在 `feature-1` 分支上修改的两个文件已成功推送到主分支。

    ![A429849_1_En_7_Fig18_HTML.jpg](img/A429849_1_En_7_Fig18_HTML.jpg)

    图 7-18. 主分支上的提交历史

### 模拟构建失败

我们将通过修改单元测试代码来故意使构建失败，以检查 Jenkins 是否将代码更改推送到远程仓库的主分支。

1.  修改 `MessageTest.java` 文件，使我们的单元测试失败。我正在修改代码，如图 7-19 所示。

    ![A429849_1_En_7_Fig19_HTML.jpg](img/A429849_1_En_7_Fig19_HTML.jpg)

    图 7-19. 修改 `MessageTest.java` 文件  
2.  当你将文件提交到 GitHub 的那一刻，Jenkins 中就会触发一个构建。  
3.  转到 Jenkins 仪表板查看流水线状态。你应该会看到如图 7-20 所示的内容。

    ![A429849_1_En_7_Fig20_HTML.jpg](img/A429849_1_En_7_Fig20_HTML.jpg)

    图 7-20. Jenkins 流水线阶段视图  
4.  同时检查 Jenkins 流水线的控制台输出。你会看到构建因单元测试失败而失败，如图 7-21 所示。

    ![A429849_1_En_7_Fig21_HTML.jpg](img/A429849_1_En_7_Fig21_HTML.jpg)

    图 7-21. Jenkins 流水线控制台输出日志  
5.  转到 GitHub。在你的仓库页面（位于主分支上），你会看到 `feature-1` 分支上有一个尚未合并到主分支的新更改（图 7-22）。

    ![A429849_1_En_7_Fig22_HTML.jpg](img/A429849_1_En_7_Fig22_HTML.jpg)

    图 7-22. `feature-1` 分支上尚未合并到主分支的新提交

## 总结

本章简要介绍了使用 GitHub 和 Jenkins 进行预测试提交。在下一章中，我们将进一步扩展流水线代码以实现持续交付。

