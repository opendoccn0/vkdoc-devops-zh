# 八、使用 Fastlane 自动构建、测试和发布

在前一章中，我们学习了如何将存储在 AWS CodeCommit 中的应用源代码与 Jenkins jobs 集成，以便在代码发生更改时实现自动构建。拥有一个在代码更改时自动调用的构建系统是持续集成和持续交付或部署(CICD)的关键要求，因此在本章中，我们将利用自动化构建，深入探讨如何使用 Jenkins 和 Fastlane 来自动化构建、测试和发布 iOS 应用。

*   本章使用的所有示例代码均可在 [`https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_8`](https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_8) 找到。

## 使用 Fastlane 匹配和亚马逊 S3 设置代码签名

iOS 开发中的代码签名是一种在 iOS 应用可以分发或上传到 app store 之前对其进行签名的机制。这是保持完整性所必需的，因为它确保 iOS 应用来自已知的可信来源，并且自上次签名以来未被修改。理想情况下，每个开发人员都有一个签名身份，但是当一个团队由多个开发人员组成，并且他们必须管理多个签名身份时，这会产生问题并增加管理开销。

有了 Fastlane 匹配，开发团队可以共享一个代码签名身份，以帮助简单的代码签名。它创建所有必需的签名资源，如证书、配置文件，并将它们存储在一个集中的位置，这样每个团队成员都可以检索这些证书并用于代码签名。当使用 Fastlane 进行应用开发和发布时，这变得无缝，因为从集中位置检索凭证和配置构建系统的过程是内置在 Fastlane 的。在持续集成和持续交付或部署(CICD)系统中使用 Fastlane 时，这一点特别有用，因为可以从集中位置自动检索凭证，并无缝构建应用。

对于代码签名凭证的集中存储，让我们看看如何将亚马逊 S3 用作 Fastlane 匹配的存储位置。在本章的后面，我们将看到如何在应用构建过程中从 S3 检索这些凭证，以便对构建工件进行签名。

*   有关 Fastlane 代码设计概念的更多详细信息，请参见 [`https://codesigning.guide/`](https://codesigning.guide/) 。

### 正在初始化 Fastlane 匹配

必须首先在本地开发工作站上的项目文件夹中设置 Fastlane 匹配。但是首先必须在开发工作站上安装 Fastlane。安装 Fastlane 有多种方法，但最简单的方法是使用自制软件，如清单 8-1 所示。

```
$ brew install fastlane

Listing 8-1Installing Fastlane with Homebrew
```

在 Fastlane 安装之后，从 iOS 项目目录中初始化 `match`，如清单 8-2 所示。

对于存储模式，如清单 8-2 所示，`match` 支持不同的存储模式，但我们将重点使用 S3 作为存储模式，因此选择 S3。

![](img/516178_1_En_8_Figa_HTML.png)

**清单 8-2。**初始化匹配

*   如果命令中出现“无法定位 Xcode”错误，请打开 Xcode 偏好设置，在**位置** ➤ **命令行工具**中，选择 Xcode CLI(命令行界面)版本，然后再次运行 Fastlane 命令。

初始化时，它在项目目录中创建一个名为 **Matchfile** 的文件。该文件将包含成功执行 `match` 所需的所有必要信息。最初，该文件不会包含所有信息，但接下来我们将配置所需的信息。

我们首先为集中式存储创建一个 S3 存储桶，并配置 AWS 凭证环境变量，允许 Fastlane 访问 S3 存储桶，如清单 8-3 所示。还配置了唯一的匹配密码；此密码用于加密/解密证书。

*   匹配密码是用户选择的任何密码，用作额外的安全层。

记下存储桶名称、用于 AWS 凭证的环境变量名称以及匹配密码。

*   如果没有为 AWS CLI 配置默认区域，请在 CLI 命令中使用标志 `--region` 指定 AWS 区域。

```
$ aws s3 mb s3://abdullahi-fastlane-certificates
$ export AWS_SECRET_ACCESS_KEY=xxxxxxxxxxx
$ export AWS_ACCESS_KEY_ID=xxxxxxxxxxxx
$ export MATCH_PASSWORD=xxxxxxxxxxx

Listing 8-3Creating S3 bucket and configuring environment variables
```

使用创建的 S3 存储桶和在清单 8-3 中配置的 AWS 凭证环境变量，从清单 8-2 创建的**匹配文件**被定制。清单 8-4 中显示了**匹配文件**的示例内容。

*   要使用此示例匹配文件，请用此内容替换您的匹配文件的内容，并将 S3 存储桶名称、应用标识符、Apple 用户名和团队 ID 更改为您的内容。

```
$ cat Matchfile
s3_bucket("abdullahi-fastlane-certificates")

storage_mode("s3")
s3_access_key(ENV["AWS_ACCESS_KEY_ID"])
s3_secret_access_key(ENV["AWS_SECRET_ACCESS_KEY"])

type("development") # The default type, can be: appstore, adhoc, enterprise or development

app_identifier(["com.abdullahiolaoye.sampleapplication"])
username("xxxxxxxxx@email.com") # Your Apple Developer Portal username
team_id("XXXXXXXXXX") # Your team ID

# For all available options run `fastlane match --help`
# Remove the # in the beginning of the line to enable the other options

# The docs are available on https://docs.fastlane.tools/actions/match

Listing 8-4New configured Matchfile
```

如清单 8-4 所示，除了 S3 bucket name 和 AWS credentials 环境变量，`app_identifier`、`Apple developer username` 和 `team ID` 也在 **Matchfile** 中配置。

### 在亚马逊 S3 存储证书和密钥

配置好**匹配文件**后，现在我们可以生成证书并存储在集中式 S3 存储桶中。清单 8-5 展示了如何为开发和示例输出生成证书的示例。清单 8-5 中的命令生成了很多输出，所以只显示了一个片段。

*   该命令必须从存储匹配文件的项目目录中执行。

*   清单 8-5 中的命令需要用户输入，例如 Apple ID 密码和钥匙串密码。

![](img/516178_1_En_8_Figb_HTML.png)

**清单 8-5。**Fastlane 生成发展凭证

当该命令完成时，签名凭证将被存储在上述 S3 桶中，如图 8-1 所示。

![](img/516178_1_En_8_Fig1_HTML.png)

图 8-1

每个团队 ID 的代码签名凭证存储在 S3 存储桶中

签名凭证由团队 ID 组织，在每个团队 ID 文件夹中，签名凭证的存储如图 8-2 所示。

![](img/516178_1_En_8_Fig2_HTML.jpg)

图 8-2

特定团队 ID 的签名凭据

### 在 AWS 机密管理器中存储匹配机密和参数

如前所述，使用 Fastlane 匹配进行代码签名的主要好处是易于跨不同的开发人员和构建系统重用一个签名凭据。现在，签名凭证存储在一个集中的 S3 存储桶中，用于正确访问和使用这些存储的代码签名凭证的凭证也必须存储在一个集中的位置，以便在需要时可以方便地检索它们。

到目前为止，这些签名凭证的其他用户将需要的凭证是访问集中式 S3 桶的 **AWS 凭证**和解密代码签名凭证的**匹配密码**，所有这些都在清单 8-3 中进行了配置。应该存储的附加信息是 **S3 桶名**、**应用标识符**、**苹果用户名**和**团队 ID** 。

为了存储这些内容，我们将使用 AWS Secrets Manager，这是一个专为存储机密而设计的 AWS 服务。图 8-3 显示了如何在 AWS Secrets Manager 中创建一个秘密来存储这些秘密。

![](img/516178_1_En_8_Fig3_HTML.jpg)

图 8-3

创建 AWS 机密管理器机密来存储 Fastlane 机密

在秘密创建之后，它应该在秘密列表上可见。图 8-4 显示了一次成功的秘密创建。

![](img/516178_1_En_8_Fig4_HTML.png)

图 8-4

验证秘密创建

接下来，我存储秘密，它应该是可见的，如图 8-5 所示。现在，作为构建过程的一部分，可以手动或以编程方式检索秘密。

![](img/516178_1_En_8_Fig5_HTML.jpg)

图 8-5

AWS 机密管理器中存储的所有机密和参数

*   图 8-5 中使用的密钥是示例，可以定制成适合您的密钥名称。在后面的部分中，我将展示这些密钥在构建脚本中用于自动秘密检索的地方。

## 设置 Jenkins 环境

要使用 Jenkins 和 Fastlane 构建和发布 iOS 应用，需要在 Jenkins 环境中安装一些工具。本节将验证所需的工具。

### 设置和验证 Xcode 安装

对于任何 iOS 应用版本，都必须安装 Xcode。从 App Store 安装 Xcode 时，它也会安装 Fastlane 使用的命令行界面(CLI)工具。

Xcode 安装后，确保接受许可协议并验证 Xcode 已成功启动，如图 8-6 所示。

![](img/516178_1_En_8_Fig6_HTML.jpg)

图 8-6

验证 Xcode 安装

还要验证 Xcode 命令行工具是否如清单 8-6 所示安装。

```
$ xcode-select --version
xcode-select --version
xcode-select version 2384.

$ xcodebuild -version
xcodebuild -version
Xcode 13.0
Build version 13A233

$ xcodebuild

Command line invocation:
    /Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild

User defaults from command line:
    IDEPackageSupportUseBuiltinSCM = YES

xcodebuild: error: The directory /Users/userA does not contain an Xcode project.

Listing 8-6Verifying Xcode CLI tools
```

### 验证 Fastlane 安装

验证 Fastlane 是否安装在 Jenkins 环境中，如清单 8-7 所示。

![](img/516178_1_En_8_Figc_HTML.png)

**清单 8-7。**验证 Fastlane 安装

### 设置 AWS CLI

在 Jenkins 构建期间，AWS CLI 将用于检索存储在 AWS Secret Manager 中的所有 Fastlane 机密，因此需要在 Jenkins 环境中安装和配置 AWS CLI。

AWS CLI 可以按照清单 8-8 中所示进行验证和配置。

```
$ aws –-version
$ aws configure

Listing 8-8Verifying and configuring AWS CLI
```

### 安装 JSON 查询语言(`jq`)

当从 AWS Secrets Manager 中检索机密时，它们以 JSON 的形式返回，并且需要被解析以检索相关的字符串。对于解析，使用 `jq`，因此它应该安装在 Jenkins 环境中。可以用自制软件安装，如清单 8-9 所示。

```
$ brew install jq

Listing 8-9Verifying jq installation
```

## 用 Fastlane 自动化测试和构建

在这一节中，我们将重点介绍如何与 Fastlane 和 Jenkins 一起自动测试和构建 iOS 应用。

### 将通道添加到快速文件

首先要将 Fastlane 添加到 iOS 应用项目中，应该在 iOS 项目的根文件夹中创建一个 `fastlane` 目录，并在 Fastlane 文件夹中创建一个名为 `Fastfile` 的文件，如清单 8-10 所示。

```
$ mkdir fastlane
$ cd fastlane && touch Fastfile

Listing 8-10Creating Fastlane directory and Fastfile from project root folder
```

`Fastfile` 是用 Ruby 编写的，包含了 Fastlane 在 iOS 应用上执行操作所需的所有指令。快速文件中的指令写在通道中。通道包含在 iOS 应用上执行特定操作的所有逻辑，当调用一组特定的指令时，通道的名称被传递给 Fastlane 命令。

清单 8-11 中显示了可以添加到清单 8-10 中新创建的 `Fastfile` 中的测试和构建示例通道。

```
lane :build do
    match(
      type: "appstore",
      storage_mode: "s3",
      s3_bucket: ENV["S3_BUCKET"],
      s3_access_key: ENV["AWS_ACCESS_KEY_ID"],
      s3_secret_access_key: ENV["AWS_SECRET_ACCESS_KEY"],
      app_identifier: ENV["APP_IDENTIFIER"],
      username: ENV["APPLE_DEVELOPER_USERNAME"],
      team_id: ENV["TEAM_ID"]
    )
    increment_build_number(build_number: ENV["BUILD_ID"])
    gym(project: "SampleApp.xcodeproj")
  end

lane :test do
    scan(project: "SampleApp.xcodeproj",
              devices: ["iPhone Xs"])
  end

Listing 8-11Adding Fastlane lanes for test and build to Fastfile
```

如图所示，有两条车道，即`test`和`build`。在通道配置中，存储在 AWS Secrets Manager 中的所有参数都将被检索，并在构建时通过环境变量提供给 Fastlane。

### 配置 Jenkins 项目

在前一章中，Jenkins 项目已经建立并与 AWS CodeCommit 集成，用于自动构建。该项目将被扩展，以将 iOS 构建和测试逻辑添加到其构建配置中。在清单 8-12 中可以看到一个示例构建脚本。

```
set +x
echo "Set fastlane variables..."
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8

echo "Retrieving Secrets from AWS Secret Manager..."
ACCESS_KEY_ID=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .AWS_ACCESS_KEY_ID`
SECRET_ACCESS_KEY=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .AWS_SECRET_ACCESS_KEY`
MATCH_PASSWORD=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .MATCH_PASSWORD`
S3_BUCKET=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .S3_BUCKET`
APP_IDENTIFIER=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .APP_IDENTIFIER`
APPLE_DEVELOPER_USERNAME=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .APPLE_DEVELOPER_USERNAME`
TEAM_ID=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .TEAM_ID`

echo "Setting fastlane match environment variables..."
export AWS_ACCESS_KEY_ID=$ACCESS_KEY_ID && export AWS_SECRET_ACCESS_KEY=$SECRET_ACCESS_KEY && export MATCH_PASSWORD=$MATCH_PASSWORD && export S3_BUCKET=$S3_BUCKET && export APP_IDENTIFIER=$APP_IDENTIFIER && export APPLE_DEVELOPER_USERNAME=$APPLE_DEVELOPER_USERNAME && export TEAM_ID=$TEAM_ID

echo "Starting Fastlane..."
fastlane test
fastlane build
```

如清单 8-12 所示，首先从 AWS Secret Manager 中检索参数并配置为环境变量，然后调用测试和构建通道来测试和构建 iOS 应用。该脚本被添加到 Jenkins 中以覆盖现有的构建脚本，如图 8-7 所示。

![img/516178_1_En_8_Fig7_HTML.jpg](img/516178_1_En_8_Fig7_HTML.jpg)

图 8-7 Jenkins 构建配置

### 触发 Jenkins 项目

将 Fastlane 构建和测试通道添加到 iOS 项目中，并相应地配置 Jenkins 构建，然后可以在 AWS CodeCommit 中创建新的提交，以开始新的构建。代码可以被提交和推送，如清单 8-13 所示。

```
$ git add . && git commit -m "Build and test app"
[master ea9e896] Build and test app
 1 file changed, 1 insertion(+), 33 deletions(-)

$ git push
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 6 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 368 bytes | 368.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0
To codecommit::us-east-1://devops-ios-repository
   fb68e27..ea9e896  master -> master
```

这开始了对 Jenkins 的构建，如图 8-8 所示。

![img/516178_1_En_8_Fig8_HTML.jpg](img/516178_1_En_8_Fig8_HTML.jpg)

图 8-8 开始 iOS 应用测试和构建的新承诺

在 Jenkins 中可以看到构建日志，但是清单 8-14 中显示了构建触发的日志片段。

![img/516178_1_En_8_Figd_HTML.png](img/516178_1_En_8_Figd_HTML.png)

![img/516178_1_En_8_Fige_HTML.png](img/516178_1_En_8_Fige_HTML.png)

**清单 8-14。** Fastlane 测试并构建 Jenkins 日志片段

*   Jenkins 必须能够找到所需的安装工具，如 `aws` 和 `jq`。如果您得到诸如“`jq: command not found`”或“`aws: command not found`”之类的构建错误，请适当地配置 Jenkins `PATH` 变量或指定完整路径，其中包括构建脚本中的安装目录，例如 `/usr/local/bin/aws`。

## 自动发布到 App Store Connect

App Store Connect 允许您管理您的 iOS 应用。从那里，用户可以使用 TestFlight 分发 iOS 应用进行测试，并将应用发布到应用商店。要在 App Store Connect 上管理 iOS 应用，首先要将构建的应用上传到 App Store Connect 门户，然后在那里进行管理。

Fastlane 还自动将 iOS 应用发布到 App Store Connect。在本节中，我们将扩展在上一节中配置的 Jenkins 项目，该项目测试并构建应用，以添加一个将构建的应用发布到 App Store Connect 的操作。

我们将调查 App Store Connect 的两个用例，发布一个应用到 TestFlight 进行 beta 测试，发布一个应用将提交到 App Store。

### 设置 App Store 连接 API 密钥

为了让 Fastlane 在没有人工干预的情况下以编程方式与 App Store Connect 进行交互，将生成一个 App Store Connect API 密钥来认证 Fastlane。要生成 API 密匙，你从 App Store Connect 仪表盘开始，访问**用户，进入**页面，如图 8-9 所示。

![img/516178_1_En_8_Fig9_HTML.png](img/516178_1_En_8_Fig9_HTML.png)

图 8-9 App Store 连接仪表板

此页面列出了此 Apple developer 帐户的所有用户及其角色。如图 8-10 所示，切换到**键**选项卡。

![img/516178_1_En_8_Fig10_HTML.png](img/516178_1_En_8_Fig10_HTML.png)

图 8-10 从“用户和访问”页面访问“密钥”选项卡

如果这是第一次为 App Store Connect API 生成 API key，必须先请求访问，如图 8-11 所示。

![img/516178_1_En_8_Fig11_HTML.png](img/516178_1_En_8_Fig11_HTML.png)

图 8-11 请求访问 App Store 连接 API

一旦访问请求被批准(通常是立即批准)，就可以生成一个 API 密钥，如图 8-12 所示。

![img/516178_1_En_8_Fig12_HTML.png](img/516178_1_En_8_Fig12_HTML.png)

图 8-12 正在生成 App Store 连接 API 密钥

提供 API 密钥的名称和访问级别。示例如图 8-13 所示。

![img/516178_1_En_8_Fig13_HTML.jpg](img/516178_1_En_8_Fig13_HTML.jpg)

图 8-13

提供 API 键名并生成它

API 密钥生成后，就可以下载了。下载 API 密钥，如图 8-14 所示。

![](img/516178_1_En_8_Fig14_HTML.png)

图 8-14

正在下载 API 密钥

*   此密钥只能下载一次，因此应该存储在安全的位置。如果丢失了，必须重新生成。

下载 API 密钥后，下载选项不再可用，如图 8-15 所示。

![](img/516178_1_En_8_Fig15_HTML.png)

图 8-15

下载 API 密钥选项不可用

API 密钥下载在 `p8` 扩展文件中。要在后续步骤中使用 API 密钥，它应该是 `base64` 编码的，如清单 8-15 所示。

```
$ base64 AuthKey_AxxxxxxxBY.p8 > base64output.txt

Listing 8-15Base64 encode App Store Connect API Key
```

除了下载和 `base64` 编码的 API 密钥之外，**发行者 ID** 和**密钥 ID** 也应该被检索并存储在一个安全的位置。

### 在 AWS Secret Manager 中存储机密

从 App Store Connect 门户检索到的所有机密都将被构建过程使用，因此需要将这些机密存储在一个集中的安全位置，以便在构建时可以检索到它们。

对于这个用例，`AWS Secrets Manager` 将用于存储 App Store Connect secrets，类似于它用于存储 Fastlane 机密和参数的方式。如图 8-16 所示，创建一个新的秘密。

![](img/516178_1_En_8_Fig16_HTML.png)

图 8-16

创建机密以存储 App Store 连接机密

然后如图 8-17 所示存储秘密。`base64` 编码的 API 密钥存储为带有密钥 **API_KEY** 的值。从 App Store Connect 门户检索的密钥 ID 和发行者 ID 分别存储为带有密钥 **KEY_ID** 和**App _ Store _ Connect _ ISSUER _ ID**的值。

![](img/516178_1_En_8_Fig17_HTML.png)

图 8-17

存储 App Store 连接机密

### 试飞放行

TestFlight 允许 iOS 开发者邀请真实用户测试应用，以便在应用商店公开发布之前收集反馈。要使用 TestFlight，需要构建应用并发布到 App Store Connect。在这里，我们将看到如何应用发布到试飞可以自动与 Fastlane。

#### 将试飞通道添加到快速文件

扩展之前创建的配置了测试和构建通道的 `Fastfile`，可以添加一个测试飞行通道。清单 8-16 显示了试飞的一个示例通道配置。

```
lane :testflight do
  api_key = app_store_connect_api_key(
    key_id: ENV["KEY_ID"],
    issuer_id: ENV["APP_STORE_CONNECT_ISSUER_ID"],
    key_content: ENV["API_KEY"],
    duration: 1200,
    in_house: false,
    is_key_content_base64: true,
  )

  pilot(
    api_key: api_key,
 )
  End

Listing 8-16Fastlane lane for TestFlight release
```

如清单 8-16 所示，**密钥 ID** 、**发行者 ID** 和 **API 密钥**将从 `AWS Secrets Manager` 中检索，并通过环境变量提供，供构建流程在运行时使用 Fastlane。

#### 配置 Jenkins 项目

根据清单 8-12 配置的 Jenkins 构建脚本应该被修改以添加新的试飞车道，如清单 8-17 所示。

```
set +x
echo "Set fastlane variables..."
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8

echo "Retrieving Secrets from AWS Secret Manager..."
ACCESS_KEY_ID=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .AWS_ACCESS_KEY_ID`
SECRET_ACCESS_KEY=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .AWS_SECRET_ACCESS_KEY`
MATCH_PASSWORD=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .MATCH_PASSWORD`
S3_BUCKET=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .S3_BUCKET`
APP_IDENTIFIER=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .APP_IDENTIFIER`
APPLE_DEVELOPER_USERNAME=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .APPLE_DEVELOPER_USERNAME`
TEAM_ID=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString  --output text | jq -r .TEAM_ID`
APP_STORE_CONNECT_ISSUER_ID=`aws secretsmanager get-secret-value --secret-id app-store-connect-secret --query SecretString --output text | jq -r .APP_STORE_CONNECT_ISSUER_ID`

KEY_ID=`aws secretsmanager get-secret-value --secret-id app-store-connect-secret --query SecretString --output text | jq -r .KEY_ID`
API_KEY=`aws secretsmanager get-secret-value --secret-id app-store-connect-secret --query SecretString --output text | jq -r .API_KEY`

echo "Setting fastlane match environment variables..."
export AWS_ACCESS_KEY_ID=$ACCESS_KEY_ID && export AWS_SECRET_ACCESS_KEY=$SECRET_ACCESS_KEY && export MATCH_PASSWORD=$MATCH_PASSWORD && export S3_BUCKET=$S3_BUCKET && export APP_IDENTIFIER=$APP_IDENTIFIER && export APPLE_DEVELOPER_USERNAME=$APPLE_DEVELOPER_USERNAME && export TEAM_ID=$TEAM_ID

echo "Setting app store connect secret environemnt variables"
export APP_STORE_CONNECT_ISSUER_ID=$APP_STORE_CONNECT_ISSUER_ID && export KEY_ID=$KEY_ID && export API_KEY=$API_KEY

echo "Starting Fastlane..."
fastlane test
fastlane build
fastlane testflight
```

Listing 8-17 Adding TestFlight to Jenkins build script

存储在 AWS Secrets Manager 中的 App Store Connect secrets 将被检索，并在调用 `testflight` lane 之前设置为环境变量。

### 触发 Jenkins 项目

TestFlight lane 已经添加到应用源代码 `Fastfile` 中，Jenkins 项目也相应地进行了修改，现在可以通过在 AWS CodeCommit 中创建新的 commit 来触发 Jenkins 项目，如清单 8-18 所示。

```
$ git add . && git commit -m "Upload to testflight"
[master 3a1febb] Upload to testflight
 1 file changed, 17 insertions(+), 1 deletion(-)

$ git push
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 6 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 580 bytes | 580.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0
To codecommit::us-east-1://devops-ios-repository
   ea9e896..3a1febb  master -> master
```

Listing 8-18 Creating a new commit in CodeCommit for TestFlight

新提交在 Jenkins 上可见，如图 8-18 所示。

![](img/516178_1_En_8_Fig18_HTML.jpg)

图 8-18 触发试飞发布的新提交

清单 8-19 中显示了触发构建的日志片段。

![](img/516178_1_En_8_Figf_HTML.png)

![](img/516178_1_En_8_Figg_HTML.png)

**清单 8-19。** 试飞上传的 Jenkins 日志片段

从 App Store Connect 上的 TestFlight 控制台，可以看到刚刚上传的构建，如图 8-19 所示。

![](img/516178_1_En_8_Fig19_HTML.png)

图 8-19 Fastlane 试飞上传

### 自动发布到应用商店

如果要将应用上传到 App Store Connect 进行 App Store 提交，此过程也可以由 Fastlane 自动完成。

#### 将 App Store Lane 添加到 Fastfile

App Store 的 lane 配置也应该添加到前面操作中使用的同一个 `Fastfile` 中。清单 8-20 显示了应用商店上传的通道配置示例。

```
lane :appstore do
  api_key = app_store_connect_api_key(
    key_id: ENV["KEY_ID"],
    issuer_id: ENV["APP_STORE_CONNECT_ISSUER_ID"],
    key_content: ENV["API_KEY"],
    duration: 1200,
    in_house: false,
    is_key_content_base64: true,
  )

  deliver(
    api_key: api_key,
    force: true,
    run_precheck_before_submit: false
  )
  End
```

Listing 8-20 App Store lane configuration

类似地，对于其他通道配置，从构建时环境变量中检索凭证。

### 配置 Jenkins 项目

App Store 上传的 Jenkins 构建配置与 TestFlight 构建非常相似，因为两者都需要上传到 App Store Connect。唯一的区别是`appstore`通道是由 Fastlane 调用的，而不是由`testflight`通道调用的，如清单 8-17 所示。清单 8-21 显示了清单 8-17 中定义的构建脚本的 Fastlane 部分，并显示了应该对构建脚本进行的微小更改。

```
echo "Starting Fastlane..."
fastlane test
fastlane build
fastlane appstore

Listing 8-21Minor changes required for App Store lane
```

### 触发 Jenkins 项目

将`appstore` lane 添加到`Fastfile`并相应地配置 Jenkins 构建脚本后，可以在 CodeCommit 中创建新的提交，如清单 8-22 所示。

```
$ git add . && git commit -m "Upload to appstore"
[master 83fa283] Upload to appstore
 1 file changed, 13 insertions(+), 13 deletions(-)

$ git push
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 6 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 469 bytes | 469.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0
To codecommit::us-east-1://devops-ios-repository
   0f80b39..83fa283  master -> master

Listing 8-22Creating new commit for App Store upload
```

这开始了对 Jenkins 的构建；清单 8-23 显示了 App Store 上传的构建日志片段。

![](img/516178_1_En_8_Figh_HTML.png)

![](img/516178_1_En_8_Figi_HTML.png)

**清单 8-23。**应用商店上传的 Jenkins 日志片段

上传的 build 在 App Store Connect 上可见，如图 8-20 所示。

![](img/516178_1_En_8_Fig20_HTML.png)

图 8-20

为 App Store 版本上传的版本

## 摘要

Fastlane 是一个强大的工具，有助于自动完成 iOS 应用开发中的许多手动任务，将该工具与 Jenkins 集成在一起开辟了更多的自动化可能性。在本章中，我们探讨了其中的一些可能性，并研究了如何使用 Jenkins 自动构建来自动测试、构建和发布 iOS 应用到 App Store Connect。

本章介绍的 Fastlane 测试使用 iOS 模拟器进行测试。接下来，我们将深入使用 AWS Device Farm 在真实设备上测试 AWS 云上的 iOS 应用。