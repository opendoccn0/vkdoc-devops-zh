# 九、将 AWS 设备群用于测试

当在 iOS 模拟器上测试 iOS 应用时，您可以测试应用的功能和行为，但模拟器并不完全像真实的硬件设备一样工作，因此应用在模拟器上可能工作正常，但安装在真实的 iOS 设备上时表现不同。开发期间在真实的移动设备上测试 iOS 应用可以提高应用的质量，因为您可以模拟真实用户将如何与应用交互。

在这一章中，我们将探讨如何在 AWS Device Farm 上测试真实移动设备上的应用，并将 AWS Device Farm 与 Jenkins 集成，以自动化开发和测试流程。

*   本章使用的所有示例代码均可在 [`https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_9`](https://github.com/abdulola/devops-on-aws-ios-development/tree/main/Chapter_9) 找到。

## AWS 设备群简介

AWS Device Farm 是一项服务，用于在 AWS 云上托管的真实物理设备(如手机和平板电脑)上测试 iOS、Android 和 web 应用并与之交互。通过 Device Farm，您可以使用各种支持的测试框架为您的应用设置自动化测试，并设置对设备的远程访问，您可以在其中安装应用并与应用实时交互。然而，我们将关注 AWS 设备群的自动化测试特性。

AWS Device Farm 有一些术语，我们在研究该服务时会用到。以下是其中一些术语及其含义:

*   **测试**–一个单独的测试用例。

*   套件(Suite)——组织在测试包中的一组测试，包含一个或多个测试。

*   **工作**–用一个或多个套件对单个设备测试单个应用。

*   **运行**–在一组设备上运行一组测试的应用的特定版本。一次运行由一个或多个作业组成。

*   **项目**–包含运行的逻辑工作空间。每次运行都是针对一个或多个设备对一个应用进行测试。

*   **设备池**–具有相似特征的设备集合

要在 AWS Device Farm 上测试 iOS 应用，您需要提供从应用构建中生成的 `ipa` 应用包，还需要提供您的测试用例或使用内置测试框架，选择用于测试的物理设备，并配置将在其上测试应用的设备状态。测试后，AWS 设备群生成报告；该报告的一些组成部分包括

*   通过和失败信息

*   事故报告

*   测试和设备日志

*   截屏

*   工作特性

这些报告将在 AWS 设备群中保留 400 天。

## 为应用测试生成 ipa 包

要在 AWS 设备场上安排测试运行，需要一个可测试的 iOS 应用归档文件(`ipa`),用于测试的 `ipa` 必须是专门为测试而构建的。

可以从 Xcode 生成测试应用包。可以构建一个应用进行测试，如图 9-1 所示。

![](img/516178_1_En_9_Fig1_HTML.png)

图 9-1

构建用于测试的 iOS 应用

构建完成后，会生成一个应用文件，可以导出并用于测试。图 9-2 显示了如何访问存储生成的应用档案的目录位置。

![](img/516178_1_En_9_Fig2_HTML.jpg)

图 9-2

打开生成项目位置

应用档案(带有`.app` 扩展)应如图 9-3 所示进行检索。

![](img/516178_1_En_9_Fig3_HTML.png)

图 9-3

正在检索应用档案以进行测试

可以从图 9-3 中检索的应用档案中创建一个 `ipa` 档案用于设备群测试，如清单 9-1 所示。

*   清单 9-1 中的命令必须从图 9-3 所示的 `Debug-iphoneos` 目录中执行。

    ```
    $ mkdir Payload && cp -r SampleApp.app Payload/
    $ zip -r Payload.zip Payload && mv Payload.zip SampleApp.ipa

    Listing 9-1Generating ipa for Device Farm testing

    ```

如清单 9-1 所示，创建一个**负载**目录，应用文件被复制到该目录中。然后，该目录被归档并使用 `ipa` 扩展名重命名。

## 设置设备场项目并安排测试运行

使用为设备群测试生成的应用 `ipa` 文件，我们将探索如何通过 AWS 管理控制台和 AWS CLI 来安排 AWS 设备群的测试运行。

### 使用 AWS 控制台安排测试运行

如图 9-4 所示，可以从 AWS 管理控制台访问 AWS 设备群控制台。

![](img/516178_1_En_9_Fig4_HTML.jpg)

图 9-4

访问 AWS 设备场控制台

*   AWS 设备群目前仅在美国西部-2 AWS 地区可用。

AWS 设备场中的测试在项目中运行；可以使用现有项目，也可以创建新项目，如图 9-5 所示。

![](img/516178_1_En_9_Fig5_HTML.png)

图 9-5

创建设备场项目

AWS Device Farm 支持多种测试框架和内置测试类型。目前对于 iOS，Device Farm 支持以下测试框架:

*   阿皮亚姆

*   葫芦

*   UI 自动化

*   XCTest

*   XCTest UI

对于不需要您编写或维护测试脚本的内置测试类型，它提供了**内置模糊**。

我们将探索如何使用提供的内置模糊测试和 XCTest UI 测试框架在 AWS 设备群中运行测试。

#### 运行内置模糊测试

内置模糊测试随机向设备发送用户界面事件，然后报告结果。从一个设备群项目中，可以创建一个自动化的测试运行，如图 9-6 所示。

![](img/516178_1_En_9_Fig6_HTML.jpg)

图 9-6

创建自动化测试运行

可以上传应用 `ipa` 档案，如图 9-7 所示。

![](img/516178_1_En_9_Fig7_HTML.jpg)

图 9-7

上传应用 `ipa`

应用上传后，会显示应用的一些详细信息，也可以配置运行的名称，如图 9-8 所示。

![](img/516178_1_En_9_Fig8_HTML.jpg)

图 9-8

配置运行名称

*   默认情况下，运行名称设置为上传的 `ipa` 应用的名称。这个名字可以改。

接下来，我们通过选择要使用的测试框架的类型来配置测试。图 9-9 显示了从可用选项中选择内置模糊框架。所有默认的模糊配置都可以保持原样。

![](img/516178_1_En_9_Fig9_HTML.jpg)

图 9-9

选择内置模糊测试框架

在提供应用归档和配置测试框架之后，您可以选择测试应用的物理设备的类型。如图 9-10 所示，您可以使用已配置的设备池或创建自己的定制设备池。图 9-10 中使用的设备池是**顶级设备**；还显示提供的 app 只兼容这两款设备。

![](img/516178_1_En_9_Fig10_HTML.jpg)

图 9-10

选择设备池

您还可以配置设备状态。设备状态配置允许您选择设备语言，并配置网络选项，如 Wi-Fi、蓝牙、GPS 等。，适用于依赖这些设备功能的应用。这些是这个示例应用的默认设置，如图 9-11 所示。

![](img/516178_1_En_9_Fig11_HTML.jpg)

图 9-11

查看设备状态配置并开始运行

一旦开始运行，它就进入挂起状态。运行开始需要几分钟时间，具体取决于物理设备的可用性。

要查看更多详细信息并监控设备池中每个设备上运行的测试，您可以选择该测试，运行详细信息将显示出来，如图 9-12 所示。

![](img/516178_1_En_9_Fig12_HTML.jpg)

图 9-12

挂起状态下运行的详细信息

运行完成后，可以查看运行的状态。显示执行的测试数量及其不同的状态。饼图还显示了百分比通过和其他状态(如果适用)，如图 9-13 所示。

![](img/516178_1_En_9_Fig13_HTML.jpg)

图 9-13

运行的测试状态

要查看设备池中特定设备的测试报告详细信息，请选择该设备。从图 9-13 可以查看 iPhone 11 和 iPhone XR 的报告。在图 9-14 中可以看到 iPhone 11 的示例报告。

![](img/516178_1_En_9_Fig14_HTML.jpg)

图 9-14

iPhone 11 的测试报告

#### 运行 XCTest UI 测试

XCTest UI 框架允许您测试应用的 UI 功能。当您构建项目进行测试时，Xcode 会生成测试包。要在 Device Farm 上使用 XCTest UI 框架，可以使用从清单 9-1 中生成的相同应用包，但是必须检索测试包并将其格式化为 `ipa` 文件，如下所示。

##### 为 XCTest UI 生成测试包

测试包保存在与构建工件相同的位置，可以如图 9-2 所示进行访问。测试包的命名模式为`<App Name>UITests-runner . App`，可以检索图 9-1 中样本的测试包，如图 9-15 所示。

![](img/516178_1_En_9_Fig15_HTML.png)

图 9-15

正在检索用于测试的 XCTests UI 包

可以从图 9-15 中检索的测试捆绑包中创建 `ipa` 档案，以实现设备群兼容性，如清单 9-2 所示。

```
$ mkdir Payload && cp -r SampleAppUITests-Runner.app Payload/
$ zip -r Payload.zip Payload && mv Payload.zip XCTestUI.ipa
```

Listing 9-2 Generating ipa for Device Farm testing

与前面生成的应用构建 `ipa` 一样，在清单 9-2 中，创建了一个**有效负载**目录，并将测试包复制到该目录中。然后，该目录被归档并使用 `ipa` 扩展名重命名。

##### 上传应用和测试包

要开始另一个测试运行，可以如图 9-6 所示开始创建测试运行，如图 9-7 所示上传 `app` `ipa` 包。可以修改默认的测试运行名称，如图 9-16 所示。

![](img/516178_1_En_9_Fig16_HTML.jpg)

图 9-16

自定义测试运行名称

对于测试框架，应该从选项中选择 `XCTest UI`。一旦选择了测试类型，上传从清单 9-2 创建的测试 `ipa` 包的选项也会出现，如图 9-17 所示。

![](img/516178_1_En_9_Fig17_HTML.jpg)

图 9-17

选择测试框架并上传测试包

一旦测试包被上传，选择测试的执行环境。应选择一个定制环境，`YAML` 测试规范可如图 9-18 所示进行配置。

![](img/516178_1_En_9_Fig18_HTML.jpg)

图 9-18

配置执行环境和测试规范

测试规范包含了不同的阶段和将被执行来执行这个测试的命令。默认的 `YAML` 规范可以原样使用，但也可以修改它以添加自定义命令。

##### 创建自定义设备池

下一步是选择一个设备池来运行测试。在图 9-10 中，一个受管理的设备池被用于运行测试，但是让我们探索一下如何创建一个定制的设备池。通过创建自定义设备池，您可以控制选择要在其上运行测试的确切设备。

可以创建一个设备池，如图 9-19 所示。

![](img/516178_1_En_9_Fig19_HTML.jpg)

图 9-19

创建自定义设备池

创建自定义设备池包括为设备池提供一个名称，并选择应该在池中的移动设备。图 9-20 显示了一个只有一个设备的静态设备池创建示例，即 `iOS 14.6` 的苹果 `iPhone X`。使用动态设备池，您可以创建规则，以便将符合规则的设备添加到您的设备池中。

![](img/516178_1_En_9_Fig20_HTML.jpg)

图 9-20

使用苹果 `iPhone X` 的自定义设备池

##### 运行测试

可以选择创建的自定义设备池进行测试，如图 9-21 所示。

![](img/516178_1_En_9_Fig21_HTML.jpg)

图 9-21

选择自定义设备池

如图 9-21 所示，该设备池中只有一个设备，并且该设备与正在测试的应用兼容。其余的配置可以保留为默认，如图 9-11 所示开始运行。一旦创建了试运行，就可以像图 9-12 一样监控其状态。图 9-22 显示了一个完成的 `XCTest UI` 测试的例子。

![](img/516178_1_En_9_Fig22_HTML.jpg)

图 9-22

已完成 `XCTest UI` 测试

### 使用 AWS CLI 计划测试运行

正如 `AWS` 控制台所示，首先创建一个设备场项目。创建一个项目和示例输出如清单 9-3 所示。

```
$ aws devicefarm create-project --name SampleApp2 --region us-west-2
{
    "project": {
        "arn": "arn:aws:devicefarm:us-west-2:123456789101:project:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd",
        "name": "SampleApp2",
        "created": "2090-20-20T16:25:11.049000+00:00"
    }
}
```

Listing 9-3 Creating Device Farm project with AWS CLI

用 `AWS CLI` 创建的项目也可以在 `AWS` 控制台上看到，如图 9-23 所示。

![](img/516178_1_En_9_Fig23_HTML.jpg)

图 9-23

在 `AWS` 控制台上查看使用 `CLI` 创建的项目

*   该命令返回的 `Amazon` 资源名称(`ARN`)应该被存储，并将在该项目的后续 `CLI` 命令中使用。

通过 `AWS CLI` 将应用上传到 `AWS` 设备群的过程分为两个步骤。首先创建一个上传，这将生成一个 `S3` 预先指定的 `URL`，文件将被上传到这个 `URL`。清单 9-4 显示了如何为清单 9-3 中创建的项目创建一个上传，如图 9-23 所示。

*   将从命令返回的上传 `ARN` 存储在 `arn` 部分，如下所示。它将在针对此上传的后续 `CLI` 命令中使用。

```
$ aws devicefarm create-upload --project-arn arn:aws:devicefarm:us-west-2:123456789101:project:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd --name SampleApp.ipa --type IOS_APP --region us-west-2
{
    "upload": {
        "arn": "arn:aws:devicefarm:us-west-2:123456789101:upload:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a993d0ffd4f8",
        "name": "SampleApp.ipa",
        "created": "2090-20-20T16:33:23.578000+00:00",
        "type": "IOS_APP",
        "status": "INITIALIZED",
        "url": "https://prod-us-west-2-uploads.s3-us-west-2.amazonaws.com/arn%3Aaws%3Adevicefarm%3Aus-west-2%3A123456789101%3Aproject%3Aabcdefg2-46a7-4ebf-b3ab-7de683ad43cd/uploads/arn%3Aaws%3Adevicefarm%3Aus-west-2%3A123456789101%3Aupload%3Aabcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a36575959ffd4f8/SampleApp.ipa?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20211017T163323Z&X-Amz-SignedHeaders=host&X-Amz-Expires=86400&X-Amz-Credential=AKIAUJHLTYS5AWNTRO6L%2F20211017%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Signature=4758748956745646fhfgh68768984292",
        "category": "PRIVATE"
    }
}
```

Listing 9-4 Creating an upload for project and output

然后可以将应用上传到创建上传时返回的 `S3` 签名的 `URL`，如清单 9-5 所示。

```
$ curl -T SampleApp.ipa https://prod-us-west-2-uploads.s3-us-west-2.amazonaws.com/arn%3Aaws%3Adevicefarm%3Aus-west-2%3A123456789101%3Aproject%3Aabcdefg2-46a7-4ebf-b3ab-7de683ad43cd/uploads/arn%3Aaws%3Adevicefarm%3Aus-west-2%3A123456789101%3Aupload%3Aabcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a36575959ffd4f8/SampleApp.ipa?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20211017T163323Z&X-Amz-SignedHeaders=host&X-Amz-Expires=86400&X-Amz-Credential=AKIAUJHLTYS5AWNTRO6L%2F20211017%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Signature=4758748956745646fhfgh68768984292
```

Listing 9-5 Uploading application archive

可以使用 AWS CLI 检索上传的状态，如清单 9-6 所示。在使用该应用安排运行之前，状态必须为成功。

*   可以检索在`--arn`参数中传递的上传 ARN，如清单 9-4 所示。

```
$ aws devicefarm get-upload --arn arn:aws:devicefarm:us-west-2:123456789101:upload:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a993d0ffd4f8 --region us-west-2
{
    "upload": {
        "arn": "arn:aws:devicefarm:us-west-2:123456789101:upload:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a993d0ffd4f8",
        "name": "SampleApp.ipa",
        "created": "2090-20-20T16:33:23.578000+00:00",
        "type": "IOS_APP",
        "status": "SUCCEEDED",
        "url": "https://prod-us-west-2-uploads.s3-us-west-2.amazonaws.com/arn%3Aaws%3Adevicefarm%3Aus-west-2%3A123456789101%3Aproject%3Aabcdefg2-46a7-4ebf-b3ab-7de683ad43cd/uploads/arn%3Aaws%3Adevicefarm%3Aus-west-2%3A123456789101%3Aupload%3Aabcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a993d0ffd4f8/SampleApp.ipa?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20211017T163908Z&X-Amz-SignedHeaders=host&X-Amz-Expires=86400&X-Amz-Credential=AKIAUJHLTYS5AWNTRO6L%2F20211017%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Signature=02d8120348419a7007602011f6786c80f53e930ce63c9f6ade13c43e41453530",
        "metadata": "{\"activity_name\":\"\",\"minimum_arm\":6,\"error_type\":null,\"package_name\":\"com.abdullahiolaoye.sampleapplication\",\"sdk_version\":1400,\"files\":{},\"warning_type\":null,\"supported_os\":\"14.0\",\"executable\":\"SampleApp\",\"platform\":[\"iPhoneOS\"],\"form_factor\":[1,2]}",
        "category": "PRIVATE"
    }
}
```

Listing 9-6 Checking upload status

在安排运行之前，需要的一个资源是设备池。要使用内置的设备池，您可以使用 AWS CLI 查看项目可用的设备池，如清单 9-7 所示。

```
$ aws devicefarm list-device-pools --arn arn:aws:devicefarm:us-west-2:123456789101:project:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd --region us-west-2
{
    "devicePools": [
        {
            "arn": "arn:aws:devicefarm:us-west-2::devicepool:082d10e5-d7d7-48a5-ba5c-b33d66efa1f5",
            "name": "Top Devices",
            "description": "Top devices",
            "type": "CURATED",
            "rules": [
                {
                    "attribute": "ARN",
                    "operator": "IN",
                    "value": "[\"arn:aws:devicefarm:us-west-2::device:CE68825ABE5A4740B56F10111FD47844\",\"arn:aws:devicefarm:us-west-2::device:692AE103025C4C8B8682D22556957C83\",\"arn:aws:devicefarm:us-west-2::device:2CC987870E204BB18E7E36EF5F3C3F45\",\"arn:aws:devicefarm:us-west-2::device:8766BD1DD11744B0ACEA337A6D9BEBEF\",\"arn:aws:devicefarm:us-west-2::device:1F7E40CA59B6467F9443943E14F93848\",\"arn:aws:devicefarm:us-west-2::device:8B4E8F953E0F4460BBC2A18A504D8FC2\",\"arn:aws:devicefarm:us-west-2::device:23E8A18A1966455A8DC1E2ABF8A07F05\",\"arn:aws:devicefarm:us-west-2::device:19B1FD045303482BAE75EE14AFC29AA5\",\"arn:aws:devicefarm:us-west-2::device:57D25EA0789643648E8B4F922B9559AB\",\"arn:aws:devicefarm:us-west-2::device:2330880C98CE4AD287D354F6A58F8450\"]"
                }

            ]
        },
        {
            "arn": "arn:aws:devicefarm:us-west-2::devicepool:1c59cfd0-ee56-4443-b290-7a808d9fd885",
            "name": "Web Performance",
            "type": "CURATED",
            "rules": [
                {
                    "attribute": "ARN",
                    "operator": "IN",
                    "value": "[\"arn:aws:devicefarm:us-west-2::device:2832D5722BEF4FF2B04498ECC4C1C2F6\",\"arn:aws:devicefarm:us-west-2::device:4F74D943F7594EFF96957E238B3CA131\",\"arn:aws:devicefarm:us-west-2::device:5F20BBED05F74D6288D51236B0FB9895\",\"arn:aws:devicefarm:us-west-2::device:1F7E40CA59B6467F9443943E14F93848\",\"arn:aws:devicefarm:us-west-2::device:A7CCFD183C314CE2B44B0BB284AAEA0A\"]"
                }
            ]
        }
    ]
}
```

Listing 9-7 显示可用的设备池及其输出片段。

该命令输出返回设备池及其 Amazon 资源名称（ARN）的列表。

*   存储设备池的 ARN 以用于计划运行。要使用内置的“Top Devices”池，请存储该设备池的 ARN，如清单 9-7 中所示的命令输出所示。

现在，安排运行所需的所有资源都已配置完毕。可以使用 AWS CLI 使用内置的 Fuzz 测试类型来安排测试运行，如清单 9-8 所示。

```
$ aws devicefarm schedule-run --project-arn arn:aws:devicefarm:us-west-2:123456789101:project:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd --app-arn arn:aws:devicefarm:us-west-2:123456789101:upload:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a993d0ffd4f8 --device-pool-arn arn:aws:devicefarm:us-west-2::devicepool:082d10e5-d7d7-48a5-ba5c-b33d66efa1f5 --name SampleApp2.ipa --test type=BUILTIN_FUZZ --region us-west-2
{
    "run": {
        "arn": "arn:aws:devicefarm:us-west-2:123456789101:run:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/4f324434-2652-45f3-b065-9961e235cfd4",
        "name": "SampleApp2.ipa",
        "type": "BUILTIN_FUZZ",
        "platform": "IOS_APP",
        "created": "2090-20-20T16:45:02.097000+00:00",
        "status": "SCHEDULING",
        "result": "PENDING",
        "started": "2090-20-20T16:45:02.097000+00:00",
        "counters": {
            "total": 0,
            "passed": 0,
            "failed": 0,
            "warned": 0,
            "errored": 0,
            "stopped": 0,
            "skipped": 0
        },
        "totalJobs": 2,
        "completedJobs": 0,
        "billingMethod": "METERED",
        "seed": 2134223132,
        "appUpload": "arn:aws:devicefarm:us-west-2:123456789101:upload:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a993d0ffd4f8",
        "eventCount": 700,
        "jobTimeoutMinutes": 150,
        "devicePoolArn": "arn:aws:devicefarm:us-west-2:123456789101:devicepool:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/082d10e5-d7d7-48a5-ba5c-b33d66efa1f5",
        "radios": {
            "wifi": true,
            "bluetooth": false,
            "nfc": true,
            "gps": true
        }
    }
}
```

清单 9-8 使用 AWS CLI 安排测试运行。

项目 ARN 被传递给`--project-arn`参数，上传 ARN 被传递给`--app-arn`，设备池 ARN 被传递给`--device-pool-arn`参数。

*   清单 9-8 中安排的示例运行使用“Top Devices”设备池。

*   从清单 9-8 中的命令输出中检索运行 ARN。这将用于从 AWS CLI 获取运行状态。

可以在 AWS CLI 上查看计划运行的状态，如清单 9-9 所示。

```
$ aws devicefarm get-run --arn arn:aws:devicefarm:us-west-2:123456789101:run:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/4f324434-2652-45f3-b065-9961e235cfd4 --region us-west-2
{
    "run": {
        "arn": "arn:aws:devicefarm:us-west-2:123456789101:run:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/4f324434-2652-45f3-b065-9961e235cfd4",
        "name": "SampleApp2.ipa",
        "type": "BUILTIN_FUZZ",
        "platform": "IOS_APP",
        "created": "2090-20-20T16:45:02.097000+00:00",
        "status": "RUNNING",
        "result": "PENDING",
        "started": "2090-20-20T16:45:02.097000+00:00",
        "counters": {
            "total": 0,
            "passed": 0,
            "failed": 0,
            "warned": 0,
            "errored": 0,
            "stopped": 0,
            "skipped": 0
        },
        "totalJobs": 2,
        "completedJobs": 0,
        "billingMethod": "METERED",
        "deviceMinutes": {
            "total": 0.0,
            "metered": 0.0,
            "unmetered": 0.0
        },
        "parsingResultUrl": "https://prod-us-west-2-results.s3-us-west-2.amazonaws.com/123456789101/abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/4f324434-2652-45f3-b065-9961e235cfd4/parsingResult.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20211017T164740Z&X-Amz-SignedHeaders=host&X-Amz-Expires=259200&X-Amz-Credential=AKIAUJHLTYS5AWNTRO6L%2F20211017%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Signature=95e44a5eaf28a5ea66246a770b3fa85cc3b68e9b6f935e40720e809113094886",
        "seed": 2134223132,
        "appUpload": "arn:aws:devicefarm:us-west-2:123456789101:upload:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/0057dee1-a704-43f6-83dd-a993d0ffd4f8",
        "eventCount": 700,
        "jobTimeoutMinutes": 150,
        "devicePoolArn": "arn:aws:devicefarm:us-west-2:123456789101:devicepool:abcdefg2-46a7-4ebf-b3ab-7de683ad43cd/082d10e5-d7d7-48a5-ba5c-b33d66efa1f5",
        "radios": {
            "wifi": true,
            "bluetooth": false,
            "nfc": true,
            "gps": true
        }
    }
}
```

Listing 9-9 Checking status of scheduled run

AWS CLI 上安排的运行也可以在 AWS 控制台上查看，如图 9-24 所示。

![img/516178_1_En_9_Fig24_HTML.jpg](img/516178_1_En_9_Fig24_HTML.jpg)

图 9-24 在 AWS 控制台上查看的 AWS CLI 上计划运行

测试运行完成后，可以在控制台上查看测试报告，如图 9-25 所示。

![img/516178_1_En_9_Fig25_HTML.jpg](img/516178_1_En_9_Fig25_HTML.jpg)

图 9-25 AWS CLI 上计划运行的测试报告

该报告与图 9-13 所示相同，因为测试使用了相同的应用。

## AWS 设备场 Jenkins 插件

AWS Device Farm 可以通过其插件与 Jenkins jobs 集成。通过这种集成，构建 iOS 应用的 Jenkins jobs 可以在构建后将工件发送到 AWS 设备场，以便在真实设备上进行测试，而无需手动干预。

### 安装插件

AWS Device Farm 插件可以通过 Jenkins 设置页面的**管理插件**选项与 Jenkins Web UI 一起安装，如图 9-26 所示。

![img/516178_1_En_9_Fig26_HTML.jpg](img/516178_1_En_9_Fig26_HTML.jpg)

图 9-26 访问 Jenkins 插件

可以搜索并安装插件，如图 9-27 所示。

![img/516178_1_En_9_Fig27_HTML.jpg](img/516178_1_En_9_Fig27_HTML.jpg)

图 9-27 正在安装 AWS 设备场 Jenkins 插件

### 配置插件

插件的配置包括提供 AWS 证书，插件将使用这些证书与您的 AWS 帐户中的 AWS 设备群进行交互。该插件支持 IAM 用户凭证或通过 IAM 角色获取临时凭证。无论使用哪种类型的 IAM 标识，插件都需要 AWS 设备场权限来提交测试运行。清单 9-10 显示了一个允许完整设备群访问的 IAM 策略示例。

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DeviceFarmAll",
            "Effect": "Allow",
            "Action": [ "devicefarm:*" ],
            "Resource": [ "*" ]
        }
    ]
}
```

Listing 9-10 Full AWS Device Farm access

通过将受管策略附加到插件将使用的 IAM 用户或 IAM 角色，也可以使用 AWS 设备场受管 IAM 策略。图 9-28 显示了附加到为设备群创建的 IAM 用户的 **AWSDeviceFarmFullAccess** 托管策略。

![img/516178_1_En_9_Fig28_HTML.jpg](img/516178_1_En_9_Fig28_HTML.jpg)

图 9-28 使用 AWS 设备场管理策略配置的 IAM 用户

同样，如果使用 IAM 角色来配置插件，图 9-29 显示了使用 **AWSDeviceFarmFullAccess** 托管策略的 IAM 角色。

![img/516178_1_En_9_Fig29_HTML.jpg](img/516178_1_En_9_Fig29_HTML.jpg)

图 9-29 使用 AWS 设备场管理策略配置的 IAM 角色

要配置插件，从 Jenkins 设置页面访问系统配置，如图 9-30 所示。

![img/516178_1_En_9_Fig30_HTML.jpg](img/516178_1_En_9_Fig30_HTML.jpg)

图 9-30 访问插件配置

在“配置”页面上，滚动到“AWS 设备场”部分。图 9-31 显示了带有 IAM 用户凭证的插件配置示例。

![img/516178_1_En_9_Fig31_HTML.jpg](img/516178_1_En_9_Fig31_HTML.jpg)

图 9-31 使用 IAM 用户凭据配置插件

要在插件中使用 IAM 角色，插件假设 Jenkins 全局环境配置了 AWS 凭证，并且这些凭证将用于承担该角色。

Jenkins 上的全局 AWS 凭证的形式可以是附加到 Jenkins 实例的 EC2 IAM 角色(如果 Jenkins 托管在 EC2 上)、在 Jenkins 实例上配置的 AWS 凭证环境变量等。

插件 IAM 角色必须配置为信任 Jenkins 环境使用的 IAM 实体(用户、角色)。清单 9-11 显示了插件 IAM 角色信任关系配置的一个例子。

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "<IAM User or Role ARN for Jenkins Environment>"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

清单 9-11 插件 IAM 角色的信任关系

Jenkins 环境中用于承担插件 IAM 角色的 IAM 凭据也必须拥有承担该角色的权限。清单 9-12 中显示了一个 IAM 策略示例，它显示了如何为 Jenkins 环境 IAM 用户或角色配置权限以承担插件 IAM 角色。

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "<Role ARN of the Device Farm Plugin Role>"
    }
  ]
}
```

清单 9-12 配置承担插件 IAM 角色的权限

在确保所有权限都配置为通过设备场插件使用 IAM 角色之后。图 9-32 显示了如何为插件配置 IAM 角色的示例。

![img/516178_1_En_9_Fig32_HTML.jpg](img/516178_1_En_9_Fig32_HTML.jpg)

图 9-32 使用 IAM 角色配置设备场插件

## 使用 Jenkins 自动化 AWS 设备群测试

在这一节中，我们将探讨如何将 AWS Device Farm 与 Jenkins 项目集成，该项目已在前一章中为自动化 iOS 应用构建进行了设置。将 AWS Device Farm 添加到 Jenkins 项目中，每当 Fastlane 开发一个应用时，都会自动开始设备场测试。

### 配置 Jenkins 项目

打开已被配置为构建 iOS 应用的现有 Jenkins 项目，并用清单 9-13 中所示的脚本替换构建脚本。

```
set +x

export TEAM_ID=`aws secretsmanager get-secret-value --secret-id fastlane-secrets --query SecretString --output text | jq -r .TEAM_ID`

/usr/bin/xcodebuild build-for-testing -scheme SampleApp -destination generic/platform=iOS DEVELOPMENT_TEAM=$TEAM_ID s-allowProvisioningUpdates -derivedDataPath $WORKSPACE

mkdir Payload && cp -r $WORKSPACE/Build/Products/Debug-iphoneos/SampleApp.app Payload/

zip -r Payload.zip Payload && mv Payload.zip SampleApp.ipa
```

清单 9-13 用于设备场测试的 Jenkins 构建脚本

该构建脚本从 AWS Secrets Manager 中检索 Apple team ID，并将其配置为环境变量，构建用于使用 Xcode 命令行工具(`xcodebuild`)进行测试的应用，将构建工件保存到 Jenkins workspace 目录中，并创建一个可测试的 ipa 文件，以备在 AWS 设备场中进行测试。

*   使用前，在清单 9-13 提供的脚本中输入您的 Jenkins 工作空间目录。

在 Jenkins 上配置的构建脚本示例如图 9-33 所示。

![img/516178_1_En_9_Fig33_HTML.png](img/516178_1_En_9_Fig33_HTML.png)

图 9-33 Jenkins 上的设备场构建脚本

在构建脚本中创建的工件将被传递到 AWS 设备场进行测试，因此要配置 AWS 设备场，创建一个构建后操作，如图 9-34 所示。

![img/516178_1_En_9_Fig34_HTML.jpg](img/516178_1_En_9_Fig34_HTML.jpg)

图 9-34 Jenkins 后期构建操作

在后期构建操作中，选择在 AWS 设备群上运行测试，如图 9-35 所示。

![img/516178_1_En_9_Fig35_HTML.jpg](img/516178_1_En_9_Fig35_HTML.jpg)

图 9-35 运行 AWS 设备场测试的生成后操作

可提供如图 9-36 所示的配置。应该从下拉列表中选择用于测试的项目和设备池，应该在应用选项中提供构建后 ipa 在 Jenkins 工作区中的存储路径。

![img/516178_1_En_9_Fig36_HTML.jpg](img/516178_1_En_9_Fig36_HTML.jpg)

图 9-36 Jenkins 项目上的设备场构建后配置

图 9-36 中的示例显示了一个 ipa，它在构建后将被命名为 `SampleApp.ipa`，并存储在工作空间的根目录中(如清单 9-13 中所配置的)。

Jenkins 将在 AWS 设备场上创建的测试运行的名称也可以配置，默认情况下，`build` 标记用于命名创建的测试运行。

还应该选择要运行的测试框架和执行环境。图 9-37 显示了一个使用内置模糊测试框架并在定制环境中执行测试运行的例子。

![img/516178_1_En_9_Fig37_HTML.jpg](img/516178_1_En_9_Fig37_HTML.jpg)

图 9-37 配置测试框架和执行环境

*   有关 AWS 设备群中测试环境的更多信息，请参见 [`https://docs.aws.amazon.com/devicefarm/latest/developerguide/test-environments.html`](https://docs.aws.amazon.com/devicefarm/latest/developerguide/test-environments.html) 。

### 触发 Jenkins 项目

通过在 AWS CodeCommit 中创建一个 commit，可以在 Jenkins 项目上触发自动构建。您还可以在 Jenkins 上手动启动一个构建来测试新处理的构建后操作。

可以如图 9-38 所示启动手动 Jenkins 构建。

![img/516178_1_En_9_Fig38_HTML.jpg](img/516178_1_En_9_Fig38_HTML.jpg)

图 9-38 开始手动 Jenkins 构建

清单 9-14 中显示了一个构建后设备群的 Jenkins 构建日志示例。正如所看到的，ipa 文件在测试安排之前首先被上传到 S3。运行也使用 Jenkins `build` 标记命名。

```
[AWSDeviceFarm] Using Project 'SampleApp'
[AWSDeviceFarm] Using DevicePool 'Top Devices'
[AWSDeviceFarm] Using App 'SampleApp.ipa'
[AWSDeviceFarm] Archiving artifact 'SampleApp.ipa'
[AWSDeviceFarm] Uploading SampleApp.ipa to S3
[AWSDeviceFarm] Waiting for upload SampleApp.ipa to be ready (current status: INITIALIZED)
[AWSDeviceFarm] Upload SampleApp.ipa succeeded
[AWSDeviceFarm] Getting test to schedule.
[AWSDeviceFarm] Scheduling 'BUILTIN_FUZZ' run 'jenkins-TestProject-96'
[AWSDeviceFarm] View the BUILTIN_FUZZ run in the AWS Device Farm Console: https://console.aws.amazon.com/devicefarm/home?#/projects/aaaabbbcc-33ab-4d34-87c6-576uhfdyur4/runs/abfj598n-ecfb-44cb-9d30-5958fhmfjhd
[AWSDeviceFarm] Waiting for test run to complete.
```

清单 9-14 设备场 Jenkins 构建日志

一旦构建完成，可以在 Jenkins 项目主页上看到结果。该页面显示了处于通过、警告、跳过、失败、错误和停止状态的测试数量。图 9-39 显示，对于最近执行的测试，六项测试全部通过。

![img/516178_1_En_9_Fig39_HTML.png](img/516178_1_En_9_Fig39_HTML.png)

图 9-39 Jenkins 项目页面上的测试状态

可以在设备群控制台上查看详细的测试报告。图 9-40 显示了 Jenkins 测试运行的报告。

![](img/516178_1_En_9_Fig40_HTML.jpg)

图 9-40

AWS 设备群控制台上的测试报告

## 摘要

将 AWS 设备场测试引入 iOS 应用开发，可以让您模拟真实环境来运行测试和重现问题，从而提高质量和用户体验。AWS Device Farm 可用的插件和 APS 也使得将它与开发工作流相集成变得可行。在本章中，我们探讨了 AWS device farm 的主要优势，并介绍了它如何与 Jenkins 上的 iOS 开发工作流集成。

在下一章中，我们将研究本章和前面章节中涉及的所有主要开发组件是如何作为持续集成持续交付(CICD)管道中的阶段被编排在一起的。