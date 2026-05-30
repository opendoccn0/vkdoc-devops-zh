# 十、iOS 应用开发的持续交付渠道

持续集成持续交付(CICD)管道是从源代码和版本控制系统到向用户和客户交付新软件版本的软件开发步骤的自动化定义。在前面的章节中，我向 iOS 应用开发的不同方面和生命周期介绍了 DevOps 概念和工具，从构建、测试到交付。在这一章中，我将展示 CICD 管道如何帮助自动化和编排所有这些不同的组件到一个简化的过程中。

虽然 CICD 管道有多种选择，但我将重点关注 Jenkins 管道和 AWS 代码管道。我将展示这些管道类型如何与 iOS 开发工具集成，以实现 iOS 应用开发的 CICD。

*   本章使用的所有示例代码均可在 [`https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_10`](https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_10) 找到。

## Jenkins 管道公司

根据 Jenkins 网站的说法，“Jenkins Pipeline(或简称为大写“P”的“Pipeline”)是一套插件，支持将持续交付管道实现和集成到 Jenkins 中。”

对于使用 Jenkins Pipeline for CICD 的给定项目，管道被定义为名为“Jenkinsfile”的文本文件中的代码，并且该文本文件预计是项目源代码控制库的一部分，因此管道可以像应用代码的其余部分一样受到版本控制。编写管道 Jenkinsfile 时，支持的不同语法有声明式和脚本式。我将介绍声明性语法，因为它比较新，并且更容易阅读和理解 Jenkins 管道代码。另一方面，脚本语法遵循 Groovy 语言语法。

*   作为在 Jenkinsfile 中定义语法的替代方法，管道语法也可以在 Jenkins UI 上定义，但最佳做法是将管道语法定义为代码，并将其与应用代码的其余部分一起存储，以便进行版本控制。

建立 Jenkins 管道的第一步是在 Jenkins 上创建管道。如图 10-1 所示，可以开始创建管道。

![](img/516178_1_En_10_Fig1_HTML.png)

图 10-1

建立 Jenkins 管道

*   避免在管道名称中使用空格，因为已知空格会在管道调用过程中导致问题。

就像前面章节中设置一个 Jenkins 项目一样，您可以使用 CodeCommit 存储库为 Jenkins 管道配置构建触发器，如图 10-2 所示。

![](img/516178_1_En_10_Fig2_HTML.png)

图 10-2

为管道设置生成触发器

如图 10-3 所示，我正在配置管道以获取管道脚本，即来自源代码提交存储库的 Jenkinsfile，然后配置存储库和凭证。

![](img/516178_1_En_10_Fig3_HTML.png)

图 10-3

配置管道定义位置

还必须定义管道脚本在存储库中的确切位置。在本例中，管道脚本位置的配置如图 10-4 所示。

![](img/516178_1_En_10_Fig4_HTML.png)

图 10-4

配置管道脚本路径

配置好管道脚本路径后，保存管道创建即可完成创建，如图 10-4 所示。

*   Jenkins 管道脚本文件大多命名为 Jenkinsfile 该名称可以更改为您选择的任何名称。无论使用什么名称，都应如图 10-4 所示进行配置。

如图 10-4 所示，必须将 Jenkinsfile 添加到源存储库中。图 10-5 显示了添加 Jenkinsfile 后的存储库结构。

![](img/516178_1_En_10_Fig5_HTML.jpg)

图 10-5

添加了 Jenkinsfile 的存储库结构

*   图 10-5 所示的示例应用代码与前面章节中使用的代码相同。

### Fastlane 测试阶段

已经在 Jenkins 上设置了 pipeline，并将 Jenkinsfile 添加到源存储库中，您可以通过向 Jenkinsfile 添加内容，开始向表示 iOS 应用开发过程中不同步骤的 Pipeline 添加阶段。首先让我们看看如何添加一个运行 Fastlane 测试的阶段。

清单 10-1 显示了一个 Jenkinsfile，它定义了运行 Fastlane 测试的单级管道。

```
pipeline {
    agent any
    stages {
        stage("Run fastlane test") {
            steps{
                sh """
                export LC_ALL=en_US.UTF-8 && export LANG=en_US.UTF-8
                fastlane test
                """
            }
        }
    }
}
```

Listing 10-1Single-stage Pipeline definition to run Fastlane test

当这些更改被提交并推送到 CodeCommit 时，管道触发并读取存储库中的 Jenkinsfile 来定义管道中的步骤。清单 10-1 中定义的流水线的成功执行如图 10-6 所示。

![](img/516178_1_En_10_Fig6_HTML.jpg)

图 10-6

Fastlane 测试的单级流水线执行

*   Jenkins 一定能找到 Fastlane。如果出现找不到 Fastlane 的错误，请适当配置 Jenkins PATH 变量或在 Jenkinsfile 中指定 Fastlane 安装目录的完整路径。

此外，可以检索管道日志来查看执行和步骤的更多细节。图 10-6 中显示的管道执行的日志片段在清单 10-2 中给出。

```
Started by remote host SQSTrigger with note: User invoked: arn:aws:iam::123456789106:user/abdullahi2
Obtained jenkins/Jenkinsfile from git https://git-codecommit.us-east-1.amazonaws.com/v1/repos/devops-ios-repository
Running in Durability level: MAX_SURVIVABILITY
[Pipeline] Start of Pipeline
[Pipeline] node
.
.
.
.
[Pipeline] // stage
[Pipeline] withEnv
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Run fastlane test)
[Pipeline] sh
+ export LC_ALL=en_US.UTF-8
+ LC_ALL=en_US.UTF-8
+ export LANG=en_US.UTF-8
+ LANG=en_US.UTF-8
+ fastlane test
.
.
.
.
[Pipeline] }
[Pipeline] // stage
[Pipeline] }
[Pipeline] // withEnv
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: SUCCESS
```

Listing 10-2Jenkins Pipeline execution logs

### AWS 设备场测试阶段

要将设备场阶段添加到管道，必须安装 AWS 设备场 Jenkins 插件。在前一章中，我演示了如何使用 Jenkins freestyle 项目安装插件并与之交互。但是在这里，我们将通过管道与插件交互，所以让我们生成准确的语法来做到这一点。您可以从 Jenkins 管道中访问管道语法生成器，如图 10-7 所示。

![](img/516178_1_En_10_Fig7_HTML.jpg)

图 10-7

访问管道语法生成器

如图 10-8 所示，从下拉选项中选择 AWS 设备农场步骤。

![](img/516178_1_En_10_Fig8_HTML.png)

图 10-8

选择 AWS 设备场步骤

进入如图 9-36 和 9-37 所示的 Device Farm 测试配置(来自第九章)，并为输入的配置生成如图 10-9 所示的流水线脚本。

![](img/516178_1_En_10_Fig9_HTML.jpg)

图 10-9

为 AWS 设备场步骤生成管道脚本

应复制生成的管道脚本，并将其用于配置管道 Jenkinsfile 中的设备场阶段，如清单 10-3 所示，其中显示了将设备场阶段的配置附加到现有示例应用 Jenkinsfile。

```
pipeline {
    agent any
    environment {
        TEAM_ID = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .TEAM_ID'
        ).trim()}"""
    }
    stages {
        stage("Run fastlane test") {
            steps{
                sh """
                export LC_ALL=en_US.UTF-8 && export LANG=en_US.UTF-8
                fastlane test
                """
            }
        }
        stage("Run AWS Device Farm test") {
            steps {
                sh '/usr/bin/xcodebuild build-for-testing -scheme SampleApp -destination generic/platform=iOS DEVELOPMENT_TEAM=${TEAM_ID} -allowProvisioningUpdates -derivedDataPath ${WORKSPACE}'
                sh 'mkdir Payload && cp -r ${WORKSPACE}/Build/Products/Debug-iphoneos/SampleApp.app Payload/'
                'zip -r Payload.zip Payload && mv Payload.zip SampleApp.ipa'

                devicefarm appArtifact: 'SampleApp.ipa', appiumJavaJUnitTest: '', appiumJavaTestNGTest: '', appiumNodeTest: '', appiumPythonTest: '', appiumRubyTest: '', appiumVersionJunit: '1.4.16', appiumVersionPython: '1.4.16', appiumVersionTestng: '1.4.16', calabashFeatures: '', calabashProfile: '', calabashTags: '', deviceLatitude: 47.6204, deviceLocation: false, deviceLongitude: -122.3941, devicePoolName: 'Top Devices', environmentToRun: 'StandardEnvironment', eventCount: '', eventThrottle: '', extraData: false, extraDataArtifact: '', ifAppPerformanceMonitoring: true, ifBluetooth: true, ifGPS: true, ifNfc: true, ifSkipAppResigning: false, ifVideoRecording: true, ifVpce: false, ifWebApp: false, ifWifi: true, ignoreRunError: false, isRunUnmetered: false, jobTimeoutMinutes: 60, junitArtifact: '', junitFilter: '', password: '', projectName: 'SampleApp', radioDetails: false, runName: '${BUILD_TAG}', seed: '', storeResults: false, testSpecName: 'Default TestSpec for Android Appium Java Junit', testToRun: 'BUILTIN_FUZZ', uiautomationArtifact: '', uiautomatorArtifact: '', uiautomatorFilter: '', username: '', vpceServiceName: '', xctestArtifact: '', xctestFilter: '', xctestUiArtifact: '', xctestUiFilter: ''
            }
        }
    }
}
```

Listing 10-3 Adding Device Farm Stage to Jenkins Pipeline

在现在添加的设备场阶段，定义了多个步骤。首先，应用是为使用 `xcodebuild` 进行测试而构建的，以生成测试工件。从生成的测试工件中，创建一个 `ipa` 文件并存储在一个位置，然后由设备群插件获取该文件以进行设备群测试运行。

环境变量也用于 `TEAM_ID` 的那个阶段。该环境变量在管道定义的**环境**部分中定义。环境变量的值是在运行时从 AWS Secrets Manager 中动态检索的。

当这些更改被提交并推送到 AWS CodeCommit 存储库时，管道就会触发。清单 10-3 中定义的流水线的成功执行如图 10-10 所示。

![img/516178_1_En_10_Fig10_HTML.jpg](img/516178_1_En_10_Fig10_HTML.jpg)

图 10-10 AWS 设备场测试的管道执行

测试结果也可以在 AWS 设备群上可视化，如图 10-11 所示。

![img/516178_1_En_10_Fig11_HTML.png](img/516178_1_En_10_Fig11_HTML.png)

图 10-11 Jenkins pipeline AWS 设备群测试结果

### Fastlane 构建阶段

当所有的应用测试都通过后，通常下一步就是构建应用。这里，我们将添加一个阶段，在 Fastlane 和设备场测试成功后，构建应用以供 App Store 分发。

清单 10-4 显示了将 Fastlane 构建阶段附加到现有管道 `Jenkinsfile` 的代码片段。

```
pipeline {
    agent any
    environment {
        TEAM_ID = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .TEAM_ID'
        ).trim()}"""
        AWS_ACCESS_KEY_ID = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .AWS_ACCESS_KEY_ID'
        ).trim()}"""
        AWS_SECRET_ACCESS_KEY = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .AWS_SECRET_ACCESS_KEY'
        ).trim()}"""
        MATCH_PASSWORD = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .MATCH_PASSWORD'
        ).trim()}"""
        S3_BUCKET = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .S3_BUCKET'
        ).trim()}"""
        APP_IDENTIFIER = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .APP_IDENTIFIER'
        ).trim()}"""
        APPLE_DEVELOPER_USERNAME = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .APPLE_DEVELOPER_USERNAME'
        ).trim()}"""
    }

    stages {
        stage("Run fastlane test") {
            steps{
                       .
                       .
            }
        }
        stage("Run AWS Device Farm test") {
            steps {
                        .
                          .
            }
        }
        stage("Build app") {
            steps{
                sh """
                export LC_ALL=en_US.UTF-8 && export LANG=en_US.UTF-8
                fastlane build
                """
            }
        }
    }

}
```

在添加的 Fastlane 构建阶段，步骤包括设置一些特定于 Fastlane 的环境变量，并调用 `Fastfile` 中定义的构建通道。还定义了 Fastlane 所需的其他环境变量。所有这些环境变量值都是在运行时从 AWS Secrets Manager 中动态检索的。

将更改推送到 AWS CodeCommit 存储库后，清单 10-4 中定义的管道成功执行，如图 10-12 所示。

![图 10-12 应用测试和构建的流水线执行](img/516178_1_En_10_Fig12_HTML.png)

### Fastlane 交付阶段

一个成功的 iOS 构建意味着应用已被签名，并准备好发布以进行试飞测试或提交到 App Store。在这里，我们将向管道添加一个阶段，调用应用中配置的 Fastlane Testflight lane，将应用交付给 App Store Connect，以便使用 Testflight 进行 beta 测试。

清单 10-5 显示了将交付阶段附加到现有管道 `Jenkinsfile` 以将构建的工件交付到 TestFlight 的代码片段。

```
pipeline {
    agent any
    environment {
        TEAM_ID = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .TEAM_ID'
        ).trim()}"""
        AWS_ACCESS_KEY_ID = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .AWS_ACCESS_KEY_ID'
        ).trim()}"""
        AWS_SECRET_ACCESS_KEY = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .AWS_SECRET_ACCESS_KEY'
        ).trim()}"""
        MATCH_PASSWORD = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .MATCH_PASSWORD'
        ).trim()}"""
        S3_BUCKET = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .S3_BUCKET'
        ).trim()}"""
        APP_IDENTIFIER = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .APP_IDENTIFIER'
        ).trim()}"""
        APPLE_DEVELOPER_USERNAME = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString ​--output text | jq -r .APPLE_DEVELOPER_USERNAME'
        ).trim()}"""
        APP_STORE_CONNECT_ISSUER_ID = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id app-store-connect-secret --query SecretString --output text | jq -r .APP_STORE_CONNECT_ISSUER_ID'
        ).trim()}"""
        KEY_ID = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id app-store-connect-secret --query SecretString --output text | jq -r .KEY_ID'
        ).trim()}"""
        API_KEY = """${sh(
            returnStdout: true,
            script: 'aws secretsmanager get-secret-value ​--secret-id app-store-connect-secret --query SecretString --output text | jq -r .API_KEY'
        ).trim()}"""
    }
    stages {
        stage("Run fastlane test") {
            steps{
                              .
                              .
            }

        }
        stage("Run AWS Device Farm test") {
            steps {
                              .
                              .
            }
        }
        stage("Build app") {
            steps{
                              .
                              .
            }
        }
        stage("Deliver app") {
            steps{
                sh """
                export LC_ALL=en_US.UTF-8 && export LANG=en_US.UTF-8
                fastlane testflight
                """
            }
        }
    }
}
```

清单 10-5 添加 Fastlane 交付阶段到流水线

在这里添加的交付阶段，步骤包括设置一些 Fastlane 特定的环境变量，并调用 `Fastfile` 中定义的 `testflight` lane。还定义了 Fastlane 所需的附加环境变量，以便将构建工件上传到 App Store Connect。

清单 10-5 中定义的流水线成功执行如图 10-13 所示。

![图 10-13 应用测试、构建和交付的管道执行](img/516178_1_En_10_Fig13_HTML.png)

## AWS 代码管道

AWS CodePipeline 是 AWS 的托管 CICD 服务。使用 `CodePipeline`，您可以自动化软件发布过程的不同阶段，而无需担心管理管道基础设施。它还在不同阶段与不同的 AWS 服务和第三方工具集成，以增强软件开发，例如，它与 Device Farm 集成以进行应用测试，与 GitHub 集成以进行源代码控制，与 Jenkins 集成以进行定制构建和测试阶段。

在接下来的部分中，我将介绍如何为 AWS 代码管道集成准备一个 Jenkins 环境，然后通过演示如何在 AWS 代码管道上使用 CICD 管道运行 Fastlane 测试和 AWS 设备场测试来深入研究集成。使用将要展示的概念，您将能够扩展您的 CICD 管道，以覆盖更多场景。

### 为 AWS 代码管道设置 Jenkins 环境

要在 AWS 代码管道上配置调用 Jenkins 进行自定义操作的管道，必须有一个外部 Jenkins 服务器，并且必须配置 Jenkins 服务器以启用与 AWS 代码管道服务的交互。

让我们探讨一些完成最终目标必须具备的先决条件。

#### 设置 macOS 构建服务器

在本节中，我将使用 Jenkins 控制器和代理架构。请参考第四章，其中我介绍了如何提供 EC2 macOS 服务器并连接到它，并参考第五章，其中您看到了如何在 Linux 和 iOS 上设置 Jenkins 控制器，并使用 EC2 macOS 构建代理架构。

当设置成功时，在线 macOS 构建服务器将如图 10-14 所示。

![](img/516178_1_En_10_Fig14_HTML.png)

图 10-14

EC2 macOS 在线构建服务器

验证 Fastlane 是否安装在 macOS 构建代理上，如清单 10-6 所示。

![](img/516178_1_En_10_Figa_HTML.png)

在 Jenkins 构建期间，AWS CLI 将用于检索存储在 AWS Secrets Manager 中的所有 Fastlane 机密，因此需要在 macOS 服务器上安装和配置 AWS CLI。

AWS CLI 可以按照清单 10-7 中所示进行验证和配置。

```
$ aws –-version
$ aws configure

Listing 10-7Verifying and configuring AWS CLI
```

jq 还用于在构建期间解析 jSON 数据，因此应该安装在 macOS 服务器上。可以用自制软件安装，如清单 10-8 所示。

```
$ brew install jq

Listing 10-8Verifying jq installation
```

#### 设置 Xcode 和钥匙串访问

Xcode 必须使用将用于 Jenkins 作业的系统用户来安装和配置。

*   通常，在构建代理上为 Jenkins 创建一个新用户，例如，在第五章设置 Jenkins 控制器和构建代理中，Jenkins 控制器将使用一个名为`"Jenkins"`的 Jenkins 用户通过 SSH 连接到 macOS 构建代理以提交构建作业。

*   必须使用 Jenkins 用户，而不是默认的`ec2-user`，在 EC2 Mac 实例上安装和配置 Xcode。请参阅第四章，了解如何为 Jenkins 用户创建密码，并通过 VNC 上的 Jenkins 用户连接到您的 EC2 Mac 实例 UI。

此外，确保在构建服务器上的 Xcode 中正确配置了应用签名。图 10-15 显示了在 EC2 Mac 服务器上为将用于演示的示例应用配置 Xcode 签名和功能的示例。

![](img/516178_1_En_10_Fig15_HTML.png)

图 10-15

Xcode 上的签名和功能设置

当使用 Mac server 作为构建代理在 Jenkins 上运行 CICD 进程时，构建通常会失败，因为在签名构建工件需要访问证书时，用户交互不可用于提供钥匙串密码。

为了防止这种情况，我将执行的步骤之一是在构建服务器钥匙串上配置签名证书，以便当 Xcode 在管道执行期间尝试使用它时，它允许访问而不提示输入密码。

图 10-16 所示的场景包括允许访问钥匙串中的证书。但是在使用“钥匙串”中的项目之前，钥匙串本身必须解锁。虽然这可以在管道执行期间自动完成，但需要钥匙串密码来解锁。在图 10-17 中，我将我的钥匙串密码存储在 AWS Secrets Manager 中，这样就可以在管道运行时检索到它。

![](img/516178_1_En_10_Fig17_HTML.jpg)

图 10-17

将钥匙串密码存储在 AWS Secrets Manager 中

![](img/516178_1_En_10_Fig16_HTML.jpg)

图 10-16

在钥匙串上配置签名证书权限

#### 设置 EC2 IAM 角色

当将 Jenkins 与 AWS 代码管道集成时，Jenkins 服务器必须具有与 AWS 代码管道服务交互的权限，以轮询作业、报告作业状态等。对于所需的权限，有一个 AWS 管理的策略`awscodepielinecustomactionaccess`包含所有所需的权限。机密也存储在 AWS Secrets Manager 中，并在管道执行期间检索，因此必须向 Jenkins 服务器提供获取这些机密的权限。

当对 Jenkins 服务器使用 EC2 时，可以跨所有 Jenkins 节点(控制器和构建代理)使用单个 Jenkins EC2 IAM 角色来满足权限要求。图 10-18 显示了 Jenkins EC2 IAM 角色的权限配置示例。

![](img/516178_1_En_10_Fig18_HTML.jpg)

图 10-18

Jenkins EC2 IAM 角色的权限配置

IAM 角色必须附加到所有 Jenkins 节点(控制器和 macOS 构建代理)。图 10-19 显示了一个将 EC2 IAM 角色附加到现有实例的例子。

![](img/516178_1_En_10_Fig19_HTML.jpg)

图 10-19

将 IAM 角色附加到 Jenkins 实例

*   应对所有使用中的 EC2 Jenkins 节点重复图 10-19 所示的示例流程。

可以从 Jenkins 实例中验证附加的 IAM 角色。清单 10-9 显示了如何验证正在使用的 AWS 身份的示例。响应中应返回附加的 IAM 角色名称。

```
$ aws sts get-caller-identity

{
    "UserId": "AROASOKDM2HTHY4MLKGHY:i-0846273b98d6d42f4",
    "Account": "123456789101",
    "Arn": "arn:aws:sts::123456789101:assumed-role/ec2-mac-role/i-0846273b98d6d42f4"
}

Listing 10-9Verifying AWS identity used on Jenkins instances
```

#### 正在安装 AWS 代码管道 Jenkins 插件

要完成 Jenkins 环境设置，可以从 Jenkins 插件中心安装 AWS CodePipeline Jenkins 插件，如图 10-20 所示。

![](img/516178_1_En_10_Fig20_HTML.jpg)

图 10-20

正在安装 AWS 代码管道 Jenkins 插件

### 在 AWS 控制台上设置代码管道

可以通过各种方式创建管道，如 AWS CLI、AWS SDKs、AWS 控制台等。我将使用 AWS 控制台来设置管道。从代码管道控制台开始创建管道，如图 10-21 所示。

![](img/516178_1_En_10_Fig21_HTML.jpg)

图 10-21

从 AWS 控制台创建管道

对于管道设置，请提供一个名称并选择服务角色配置。在图 10-22 中，我选择为管道创建一个新的服务角色。

![](img/516178_1_En_10_Fig22_HTML.jpg)

图 10-22

配置管道设置

接下来是配置管道的源阶段。在图 10-23 中，我配置了 CodeCommit 存储库，示例应用代码作为源代码存储在其中。

![](img/516178_1_En_10_Fig23_HTML.jpg)

图 10-23

配置管道源阶段

在 AWS 控制台上创建管道时，source 之后的下一阶段默认为`Build`，并且不能修改。此外，一个管道必须包含至少两个阶段，所以在图 10-24 中，我配置了一个没有实际值的临时构建阶段来解决目前的限制。

![](img/516178_1_En_10_Fig24_HTML.jpg)

图 10-24

配置临时构建阶段

有了源代码和构建阶段，我现在不需要任何进一步的阶段，所以我跳过部署阶段，如图 10-25 所示，继续创建管道。

![](img/516178_1_En_10_Fig25_HTML.jpg)

图 10-25

跳过部署阶段创建

创建管道后，它会自动启动。由于构建阶段被配置为没有实际值的临时阶段，因此它将失败。您可以让管道失败，也可以停止管道执行。如图 10-26 所示，我停止了流水线执行。

![](img/516178_1_En_10_Fig26_HTML.jpg)

图 10-26

创建后停止管道执行

既然已经建立了基本的管道，接下来，我将向您展示如何扩展这个管道，以便与 Jenkins 和 AWS Device Farm 集成，进行 iOS 应用测试。

### 使用 AWS CodePipeline 和 Jenkins 进行 Fastlane 测试

对于这种集成，您需要首先设置一个支持 CodePipeline 的 Jenkins 项目，然后在 CodePipeline 上配置一个自定义 stage 来与 Jenkins 项目集成。

#### 配置 Jenkins 项目以测试应用

在这里，我将建立一个新的 Jenkins freestyle 项目，如图 10-27 所示，并将其配置为运行 Fastlane 测试。

![](img/516178_1_En_10_Fig27_HTML.jpg)

图 10-27

# 为 Fastlane 测试创建 Jenkins 自由式项目

*   记下项目名称，这将用于 AWS 代码管道的配置。

由于我正在为我的 Jenkins 环境使用控制器和构建代理架构，我将使用如图 10-28 所示的标签将此构建委托给我的 iOS 构建代理。

![](img/516178_1_En_10_Fig28_HTML.jpg)

图 10-28

设置项目的运行位置

我们需要为源代码管理配置 AWS CodePipeline，因为该项目的源代码将由 AWS CodePipeline 传递。我的源代码管理设置如图 10-29 所示。

![](img/516178_1_En_10_Fig29_HTML.jpg)

图 10-29

配置测试项目源代码管理

*   应注意在 CodePipeline 操作类型配置中为 Provider 提供的值。这将在代码管道配置中使用。

构建触发器调用构建。为了确保在适当的时候调用构建，我将配置项目持续轮询 CodePipeline，以检查是否有任何与其配置匹配的挂起作业。如图 10-30 所示，我的项目将每分钟轮询一次 CodePipeline 中任何未完成的作业。

![](img/516178_1_En_10_Fig30_HTML.jpg)

图 10-30

为项目配置生成触发器

Fastlane 测试的构建脚本如清单 10-10 所示。

```
set +x
echo "Set fastlane variables..."
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8

echo "Starting Fastlane..."
fastlane test

Listing 10-10Fastlane testing build script
```

该脚本应进入项目的构建命令部分，如图 10-31 所示。

![](img/516178_1_En_10_Fig31_HTML.jpg)

图 10-31

输入项目的构建脚本

项目配置的最后一步是添加一个 AWS code pipeline Publisher post build 动作，如图 10-32 所示。提供一个工件名称来标识从 Jenkins 项目发布的任何工件。

![](img/516178_1_En_10_Fig32_HTML.jpg)

图 10-32

配置 AWS 代码管道发布者生成后操作

*   记下配置的工件名称，因为它将在代码管道配置中使用。

## 向代码管道添加自定义阶段

要将创建的 Jenkins 项目添加到 AWS 代码管道，请编辑创建的管道，如图 10-26 所示。删除之前配置的临时搭建阶段，添加一个新的阶段，如图 10-33 所示。

![](img/516178_1_En_10_Fig33_HTML.jpg)

图 10-33

删除现有的生成阶段并将新阶段添加到管道中

在新增加的阶段，增加一个新的 Jenkins 测试动作，如图 10-34 所示。

![](img/516178_1_En_10_Fig34_HTML.jpg)

图 10-34

向新阶段添加新的 Jenkins 测试行动

*   必须在测试类别下选择添加 Jenkins 操作，以匹配 Jenkins 项目中的配置。

配置 Jenkins 测试操作。在配置 Jenkins 项目时，可以从提供和记录的值中检索提供者名称、项目名称和输出工件字段。在服务器 URL 字段中，输入 Jenkins 控制器的公共 IP 地址。图 10-35 显示了我的 Jenkins 测试动作的配置。

![](img/516178_1_En_10_Fig35_HTML.jpg)

图 10-35

配置 Jenkins 测试操作

一旦配置了操作，您现在将拥有一个两阶段管道。要开始管道执行，您可以将新提交推送到 CodeCommit 存储库，或者在 CodePipeline 控制台上手动发布更改。

图 10-36 显示了 Fastlane 测试的成功管道执行。

![](img/516178_1_En_10_Fig36_HTML.jpg)

图 10-36

Fastlane 测试的成功管道执行

关于 Jenkins 项目执行的更多信息，可以从 Jenkins 获取构建日志。清单 10-11 显示了在 Jenkins 上为图 10-36 所示的管道运行生成的日志片段。

![](img/516178_1_En_10_Figc_HTML.png)

![](img/516178_1_En_10_Figb_HTML.png)

**清单 10-11。**Fastlane 测试代码管道执行的日志片段

## AWS 设备群集成

将真实 iOS 设备上的测试添加到您的开发过程中是势在必行的，我将演示如何将 AWS 设备场测试的阶段添加到现有的 CICD 管道中。类似于之前配置的 Fastlane 阶段，我将首先设置一个支持代码管道的 Jenkins 项目来构建应用，之后我将设置一个用于测试的 AWS 设备场项目，然后最后在代码管道上配置一个设备场阶段，并使用与 Jenkins 和 AWS 设备场集成的单独操作。

### 配置 Jenkins 项目以构建测试应用

要在 Device Farm 上测试 iOS 应用，需要 ipa 包。这里创建的项目将用于生成可测试的 ipa 包，以供设备场使用。

这需要创建一个新的 Jenkins freestyle 项目，如图 10-27 所示。我还将确保这个项目在我的 iOS 构建代理上运行，如图 10-28 所示。对于源代码控制管理，虽然它与之前创建的项目相似，但我会更改一些字段以适应当前的用例，如图 10-37 所示。

![](img/516178_1_En_10_Fig37_HTML.jpg)

图 10-37

配置生成项目源代码管理

在图 10-37 中，CodePipeline 动作类型类别被设置为 build，因为该项目被配置为 Build 动作，并且它将在 CodePipeline 上被配置为 Build 动作。

*   记下提供者和 Jenkins 项目名称，因为这将在代码管道配置中使用。

这个项目的构建触发器将像之前为 Fastlane 测试创建的项目一样进行配置，如图 10-30 所示。

清单 10-12 中显示了将用于这个项目的构建脚本。

```
set +x

export TEAM_ID=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .TEAM_ID`
export KEYCHAIN_PASSWORD=`aws secretsmanager get-secret-value ​--secret-id fastlane-secrets --query SecretString --output text | jq -r .KEYCHAIN_PASSWORD`

security -v unlock-keychain -p "$KEYCHAIN_PASSWORD" "$HOME/Library/Keychains/login.keychain"
/usr/bin/xcodebuild build-for-testing -scheme SampleApp ​-destination generic/platform=iOS DEVELOPMENT_TEAM=$TEAM_ID ​-allowProvisioningUpdates -derivedDataPath $WORKSPACE
mkdir Payload && cp -r $WORKSPACE/Build/Products/Debug-iphoneos/SampleApp.app Payload/
zip -r Payload.zip Payload && mv Payload.zip SampleApp.ipa

Listing 10-12App build for test script
```

如构建脚本所示，团队 ID 和钥匙串密码是从 AWS Secrets Manager 中检索的。在构建应用以使用 xcodebuild 进行测试之前，钥匙串密码用于解锁钥匙串。

脚本应该进入项目的构建命令部分，如图 10-38 所示。

![](img/516178_1_En_10_Fig38_HTML.jpg)

图 10-38

输入项目的构建脚本

项目配置的最后一步是添加一个 AWS code pipeline Publisher post build 动作，如图 10-39 所示。提供一个工件名称来标识从这个 Jenkins 项目发布的任何工件。

![](img/516178_1_En_10_Fig39_HTML.jpg)

图 10-39

配置 AWS 代码管道发布者生成后操作

*   记下配置的工件名称，因为它将在代码管道配置中使用。

### 设置 AWS 设备场

我将使用在第九章中创建的设备农场项目。将使用的项目如图 10-40 所示。

![](img/516178_1_En_10_Fig40_HTML.jpg)

图 10-40

AWS 设备场项目

要提交测试运行，您还需要有一个设备池。在本例中，我将使用托管的“顶级设备”设备池来测试我的应用。为了从 AWS CodePipeline 中使用这个设备池，我必须提供设备池 ARN，因此为了获得 ARN，使用可以从图 10-40 中检索的项目 ARN，我将使用清单 10-13 中所示的 AWS CLI。

*   注意图 10-40 中显示的设备群项目 ID 和清单 10-13 中运行命令返回的设备池 ARN，因为这些将在管道配置中使用。

```
$ aws devicefarm list-device-pools --arn arn:aws:devicefarm:us-west-2:123456789101:project:3973dab9-33ab-4d34-87c6-3e183e009b07 --region us-west-2 --query 'devicePools[?name==`Top Devices`]'

Listing 10-13Getting device pool ARN
```

#### 将设备场阶段添加到管道

我已经配置了一个 Jenkins 项目，它可以构建我的测试应用并生成工件，我还有一个设备场项目可供使用。现在，我将向管道中添加一个新的阶段。

编辑管道并添加新阶段，使其成为三阶段管道。图 10-41 显示了我给新舞台起的名字。

![](img/516178_1_En_10_Fig41_HTML.jpg)

图 10-41

添加设备场阶段

添加新阶段后，您将配置第一个操作。这将是一个 Jenkins 构建操作，它将连接到之前创建的 Jenkins 项目。图 10-42 显示了如何添加一个 Jenkins 构建动作。

![](img/516178_1_En_10_Fig42_HTML.jpg)

图 10-42

添加 Jenkins 构建操作

*   必须在 Build 类别下选择 Add Jenkins 操作，以便与 Jenkins 项目中的配置相匹配。

提供者名称、项目名称和输出工件字段可以从配置 Jenkins 项目时提供和记录的值中检索。在服务器 URL 字段中，输入 Jenkins 控制器的公共 IP 地址。图 10-43 显示了我的 Jenkins 构建动作的配置。

![](img/516178_1_En_10_Fig43_HTML.jpg)

图 10-43

配置 Jenkins 构建操作

接下来，在同一阶段，我们将配置设备场操作。设备场操作不能与 Jenkins 操作并行运行，因为设备场依赖于 Jenkins 操作生成的工件。可以添加一个新的动作组，如图 10-44 所示。

![](img/516178_1_En_10_Fig44_HTML.jpg)

图 10-44

添加设备场操作

设备农场动作可以如图 10-45 所示进行配置。应该选择 AWS 设备场作为测试提供程序。Jenkins 操作中配置的输出工件必须配置为该操作中的输入工件，以便工件可以交换。此处应提供从设备场检索的项目 ID 和设备池 ARN。`AppType`、输入工件中 `ipa` 文件的路径和 `TestType` 也是必填字段。

![](img/516178_1_En_10_Fig45_HTML.jpg)

图 10-45

配置设备场操作

*   AWS 设备场仅在美国西部-2 地区(俄勒冈州)可用，因此这必须是在 Pipeline 操作中选择的地区。

配置完这两个动作后，您应该有一个如图 10-46 所示的阶段。

![](img/516178_1_En_10_Fig46_HTML.jpg)

图 10-46

配置了两个操作的设备场阶段

一旦配置了操作，您现在将拥有一个三级管道。要开始管道执行，您可以将新提交推送到 CodeCommit 存储库，或者在 CodePipeline 控制台上手动发布更改。

图 10-47 显示了 Fastlane 测试和 AWS 设备群测试的成功流水线执行。

![](img/516178_1_En_10_Fig47_HTML.jpg)

图 10-47

Fastlane 测试和设备群测试的流水线执行

可以从 Jenkins 检索应用构建的构建日志，同时可以从设备群控制台查看设备群测试结果的详细信息。

## 摘要

CICD 管道使您能够协调应用开发的不同步骤和组件，从源代码控制到用户部署。在这一章中，我用真实的例子展示了不同风格的 CICD 管道，比如 Jenkins 管道和 AWS CodePipeline，是如何被用来编排我们在前面章节中涉及的不同概念的。

在 Jenkins Pipeline 中，我们看到了如何测试、构建应用并将其交付到 App Store Connect。在 AWS CodePipeline 中，我们涵盖了不同的测试选项，同时还集成了 Jenkins。AWS CodePipeline 可以进一步扩展，以添加额外的阶段，如 Jenkins Pipeline。例如，在设备场测试后，您可以添加一个额外的阶段，与 Jenkins 集成以构建一个应用，用于与 Fastlane 一起分发，甚至将应用交付到 App Store Connect。