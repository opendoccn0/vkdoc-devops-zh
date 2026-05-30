# Azure IoT 服务

微软为您提供了两种实现 IoT 解决方案的方法：

-   **自定义开发** – 使用 `IoT Hub`、`Stream Analytics` 和 `Event Hub` 以及其它 Azure 资源，结合自定义配置和代码，从零开始构建完整产品。

-   **脚本化场景** – 利用远程监控和预测性维护等业务场景的预脚本化起始配置，并结合自定义配置和代码来创建成品。

## 自定义开发

自定义开发方法将利用 `Azure IoT Hub`、`Azure Stream Analytics` 和 `Azure Event Hub` 进行设备管理、遥测数据引入、转换和路由。家庭生物医学参考实现就是这种自定义开发方法的一个例子。它使用 `Event Hub` 从家庭生物医学设备引入遥测数据，并使用 `Stream Analytics` 进行消息转换、告警状态识别和路由，这些内容将在本章后面详述。首先，让我们看看微软提供的最新 IoT 服务，名为 `IoT Hub`。

### IoT Hub

2015 年 10 月，微软宣布 `IoT Hub` 正式商用。`IoT Hub` 是一项完全托管的服务，可实现：

-   可靠的设备到云和云到设备的超大规模消息传递。

-   使用每设备安全凭据和访问控制进行安全通信。

-   支持主流语言和平台的设备库。

`IoT Hub` 提供设备注册、命令和控制以及对称密钥管理，用于基于每台设备的安全身份验证。要配置 `IoT Hub`，请从 Azure 门户单击 `新建 (+)`、`物联网`、`Azure IoT Hub`。将出现 `IoT Hub` 创建边栏选项卡。默认配置使用 `S1` 定价和缩放层，并定义 1 个缩放单元。缩放通过输入单元数来完成，每个单元最多支持 500 台设备。每个 `IoT Hub` 最多可以有 200 个单元（最多 10 万台设备），并且每天能够引入 5 万条消息。`S2` 定价层每天最多可处理 150 万条消息（参见图 7-1）。

![A978-1-4842-1275-2_7_Fig1_HTML.jpg](img/A978-1-4842-1275-2_7_Fig1_HTML.jpg)

**图 7-1.** `IoT Hub` 创建边栏选项卡

一旦 `IoT Hub` 配置完成，您就可以向中心注册设备，以便它们进行身份验证并发送和接收消息。设备配置过程将因您的业务而异，并可能涉及与现有系统集成以对齐序列号、客户信息等。出于演示目的，提供了一个示例设备注册控制台应用程序，该应用程序利用 `ConfigM` 和 `DeviceM` 微服务将现有的 300 台家庭生物医学设备注册到 `IoT Hub`。

**注意：** 要使用此控制台应用程序，您需要配置一个 `IoT Hub`，并使用连接字符串信息更新示例。示例解决方案可以在 `IoTHub\IoTHubDeviceRegistration` 中找到。

`IoT Hub` 连接字符串信息可以通过单击 `设置`、`共享访问策略` 并选择感兴趣的策略来找到（参见图 7-2）。示例应用程序使用 `'iothubowner'` 策略。

![A978-1-4842-1275-2_7_Fig2_HTML.jpg](img/A978-1-4842-1275-2_7_Fig2_HTML.jpg)

**图 7-2.** `IoT Hub` 连接字符串边栏选项卡

要连接到 `IoT Hub` 并注册设备，您需要引用 `Microsoft Azure Devices` NuGet 包。在 Visual Studio 中，选择 `工具` 菜单，`NuGet 包管理器`，`程序包管理器控制台`，然后输入以下命令：

```powershell
> Install-Package Microsoft.Azure.Devices -Pre
```

在代码中，创建一个 `IoT Hub` 的 `RegistryManager` 对象，传入来自 `App.Config` 文件的连接字符串，并调用 `AddDeviceAsync()` 方法，传入设备的唯一 ID。

```csharp
// 初始化 IoT Hub 注册管理器
RegistryManager registryManager;
registryManager = RegistryManager.CreateFromConnectionString(
    ConfigurationManager.AppSettings["IoTHubConnStr"]);

// 注册一个设备
Device device;
device = await registryManager.AddDeviceAsync(new Device("MyDeviceId"));
```

设备注册完成后，您可以在 `IoT Hub` 管理边栏选项卡上看到 `IoT Hub` 注册表中的设备数量（参见图 7-3）。

![A978-1-4842-1275-2_7_Fig3_HTML.jpg](img/A978-1-4842-1275-2_7_Fig3_HTML.jpg)

**图 7-3.** `IoT Hub` 边栏选项卡显示已注册 300 个设备

设备注册后，它们可以安全地连接到 `IoT Hub` 并发送和接收消息。IoT 设备 SDK 可用并支持多种语言和平台，包括适用于 Linux 发行版、Windows 和 `RTOS` 的 `C` 语言，以及托管语言如 `C#`、`Java` 和 `JavaScript`。

如果您的解决方案无法使用设备 SDK，`IoT Hub` 会暴露一个公共协议，使设备能够使用 `HTTP 1.1` 和 `AMQP 1.0` 协议。使用 Azure IoT 协议网关组件，您还可以扩展 `IoT Hub` 以支持 `MQTT v3.1.1`。您可以在云中或本地运行 Azure IoT 协议网关，并对其进行扩展以支持自定义协议。

## Azure IoT 协议网关

`Azure IoT 协议网关` 可在 GitHub 上找到：[`github.com/Azure/azure-iot-protocol-gateway`](https://github.com/Azure/azure-iot-protocol-gateway)。

为了连接到 IoT 中心并发送消息，你需要引用 `Microsoft Azure Devices Client NuGet` 包。在 Visual Studio 中，选择 `工具` 菜单，`NuGet 包管理器`，`包管理器控制台`，然后输入以下命令：

```powershell
> Install-Package Microsoft.Azure.Devices.Client –Pre
```

客户端 SDK 将使用 IoT 中心 URI 以及分配给设备的对称密钥来建立安全连接。该 URI 可以在 IoT 中心边栏选项卡中找到，格式为 `[iot-hub-name].azure-devices.net`。

```csharp
// 从注册表中获取设备
device = await _registryManager.GetDeviceAsync("MyDeviceId");

// 使用 URI 和对称密钥创建与 IoT 中心的连接
DeviceClient client= DeviceClient.Create(
    ConfigurationManager.AppSettings["IoTHubUri"],
    new DeviceAuthenticationWithRegistrySymmetricKey(
        "MyDeviceId",
        device.Authentication.SymmetricKey.PrimaryKey));
```

现在向 IoT 中心发送消息变得很简单。你收集感兴趣的传感器读数，然后调用 `DeviceClient` 类的 `SendEventAsync()` 方法：

```csharp
Client.SendEventAsync(new Message(Encoding.ASCII.GetBytes(json))).Wait();
```

> **注意**

> 有一个 `BioMax Simulator` 版本演示了如何连接到 IoT 中心并发送消息，它位于 `IoTHub\BioMaxSimulator-IoTHub` 中。

### 脚本化方案

IoT 套件是微软提供的一款以解决方案为中心的产品，它提供了一种点击式方法来为各种 IoT 场景预配入门套件。在撰写本文时，微软提供了两种脚本化方案：

- **远程监控解决方案** – 提供设备管理、警报和通知、遥测数据摄取、数据可视化和设备地理定位。

- **预测性维护** – 利用 Azure IoT 功能和 Azure 机器学习，提供故障预测、故障检测、故障类型分类，以及故障后缓解或维护措施的建议。

### IoT 套件

要预配 IoT 套件解决方案，你需要一个 Azure 订阅，然后访问 [`www.azureiotsuite.com/`](https://www.azureiotsuite.com/)。在此页面上，你可以预配一个新的解决方案。如图 7-4 所示，我已经预配了一个远程监控解决方案。如果我点击该磁贴，我可以获得指向预配该解决方案的 GitHub 存储库的链接以及关于如何自定义的指导。我也可以直接从此页面取消预配该解决方案。

![A978-1-4842-1275-2_7_Fig4_HTML.jpg](img/A978-1-4842-1275-2_7_Fig4_HTML.jpg)

*图 7-4. Azure IoT 套件登录页面*

如果我点击 `启动` 按钮，我会进入仪表板。在这里，我可以看到模拟预配设备的列表、来自这些设备的数据流、描绘设备物理位置的地图，以及右侧提供访问警报摄取规则更新表单的菜单。此外，左下角还有一个添加设备按钮（`+`），用于预配额外设备（见图 7-5）。

![A978-1-4842-1275-2_7_Fig5_HTML.jpg](img/A978-1-4842-1275-2_7_Fig5_HTML.jpg)

*图 7-5. Azure IoT 套件仪表板*

在 Azure 门户（见图 7-6）中，你会发现已创建了一个新的资源组，并且与该解决方案关联的所有 Azure 资源都列在其中，包括 IoT 中心、`DocumentDb` 数据库、事件中心和三个你可以随意编辑的流分析作业。此外，如前所述，你可以在 GitHub 上完全访问生成解决方案的源代码和 PowerShell 脚本，以便根据需要进行配置、自定义和扩展。

![A978-1-4842-1275-2_7_Fig6_HTML.jpg](img/A978-1-4842-1275-2_7_Fig6_HTML.jpg)

*图 7-6. 列出已预配服务的资源组*

家庭生物医学参考实现以其当前形式演示了一种使用事件中心和流分析的自定义开发方法。在本书的下一节中，我们将深入探讨参考实现的 IoT 功能细节。

## 参考实现的 IoT 功能

家庭生物医学参考实现提供了一个示例，说明如何将 IoT 功能集成到更大的解决方案中。该参考实现使用微软的 IoT 堆栈，该堆栈由事件中心和流分析组成，用于遥测数据摄取、数据转换和路由到 SQL 数据库。实时通知通过事件中心、一个名为 `Biometrics Alarm Worker` 的自定义事件中心消费者云服务以及通知中心提供。实时数据可视化通过结合 `SignalR` 的自定义 API 提供，该 API 使用 Web 套接字将更新推送到 Web 前端（见图 7-7）。

![A978-1-4842-1275-2_7_Fig7_HTML.jpg](img/A978-1-4842-1275-2_7_Fig7_HTML.jpg)

*图 7-7. 家庭生物医学微服务架构*

### 设备管理

`DeviceM` 提供了一个设备注册表，用于在药物试验中预配设备并将其与患者和/或参与者关联起来。管理 API 提供创建、更新和删除操作，以及一个获取所有注册信息的操作，该操作返回存储中的所有注册信息。公共 API 定义了 `get by id`（通过设备序列号获取）、`get by participant id`（通过设备分配的人员 ID 获取）和 `get by model`（返回特定型号设备的所有注册信息）（见图 7-8）。

![A978-1-4842-1275-2_7_Fig8_HTML.jpg](img/A978-1-4842-1275-2_7_Fig8_HTML.jpg)

*图 7-8. DeviceM API*

`DeviceM` 模型称为 `Registration`。设备注册信息包含设备序列号（`id`）、产品线、型号和版本以及固件修订版。此外，患者或参与者的 `id` 在设备预配时被存储（见图 7-9）。

![A978-1-4842-1275-2_7_Fig9_HTML.jpg](img/A978-1-4842-1275-2_7_Fig9_HTML.jpg)

*图 7-9. DeviceM 模型注册信息*

与 `DeviceM` 微服务相关的解决方案可以在 `Microservices\Device` 中找到。

### 遥测数据摄入

`Event Hubs` 是一个高度可扩展的发布-订阅事件摄入器，每秒能够摄入数百万个事件，以便您可以处理和分析由互联设备及应用程序产生的大量数据。`Event Hub` 配置了一定数量的分区，每个分区每秒最多可摄入 1MB 数据。默认情况下，`Event Hub` 配置了 4 个分区。您只能在创建时指定分区数量。该值最低可设为 2，最高可设为 32。

`Event Hub` 分区每秒最多可摄入 1MB 数据或 1000 个事件，以先达到的条件为准。在高容量遥测数据摄入场景中，由于大多数消息体积较小，通常先达到 1000 条消息的限制。一个 `Event Hub` 在创建时默认有 4 个分区。该值最低可设为 2，最高可设为 32，但只能在 `Event Hub` 创建时设置。事后无法更改分区数量。`Event Hub` 提供基础版和标准版两种模式。两种模式提供相同的吞吐能力。标准版支持更多消费组、中转连接以及额外的存储空间。

分区是存储在存储库中的有序事件序列（参见图 7-10）。新事件到达时，会被追加到该序列的末尾。事件在存储库中的保留时间是可配置的。默认值为 1 天，但最长可设为 7 天；通常设置为 1 到 3 天。一旦消息的生存时间到期，它就会从 `Event Hub` 存储库中移除。

![A978-1-4842-1275-2_7_Fig10_HTML.jpg](img/A978-1-4842-1275-2_7_Fig10_HTML.jpg)

*图 7-10. Event Hub 分区模型*

#### BioMax-Home 设备模拟器

为了测试 IoT 服务，开发一个事件模拟器是必要的。事件模拟器允许负责云服务的团队在设备不可用或尚不存在的情况下，继续推进他们的开发工作。模拟器生成示例遥测数据，并执行设备预配、固件下载以及其他命令与控制操作。

使用 `Event Hub` 开发设备模拟器非常直接。您使用 `Service Bus` 客户端 SDK，并添加 Azure 门户中提供的连接信息，来为端点以及 `Event Hub` 的名称定义配置设置。您创建一个代表要发送消息的对象（例如设备的传感器读数），用模拟的传感器读数数据填充该对象，将消息序列化为 JSON，然后使用客户端 SDK 将其发送到端点。

`BioMaxSimulator` 解决方案使用 `ConfigM` 公共 SDK 来查找 `ProfileM` 公共 API 和 `DeviceM` 管理 API 的位置。`DeviceM` 管理 SDK 使用该服务的端点进行初始化，并用于检索整个设备注册表。它这样做是为了能够模拟来自药物试验中 300 名参与者的读数。

```
// 实例化 SDK 客户端
_config = new ConfigM();
_registry = new DeviceM();
_profiles = new ProfileM();

// 从配置文件中获取 ConfigM 服务的 URL
_config.ApiUrl = ConfigurationManager.AppSettings["ConfigM"];

// 查找 DeviceM 和 ProfileM 微服务的清单
var deviceManifest = _config.GetByName("DeviceM");
var profileManifest = _config.GetByName("ProfileM");

// 检索它们 API 的位置
_registry.ApiUrl = deviceManifest.lineitems[LineitemsKey.AdminAPI];
_profiles.ApiUrl = profileManifest.lineitems[LineitemsKey.PublicAPI];

// 从设备微服务获取设备注册表
_devices = _registry.GetAll();
```

`Service Bus` 和 `Event Hub` 的配置设置从配置中读取，并初始化 `Event Hub` 客户端：

```
var bus = ConfigurationManager.AppSettings["servicebus"];
var hubname = ConfigurationManager.AppSettings["eventhub"];
var hub = EventHubClient.CreateFromConnectionString( bus, hubname);
```

`DeviceMessage` 类用于构造将发送到 `Event Hub` 的 JSON 消息（参见图 7-11）。该类包含设备的 ID、使用该设备的参与者的 ID、设备位置的经纬度、传感器读数的时间戳，以及传感器读数列表。设备将进行四种读数：血糖、心率、体温和血氧饱和度，由 `SensorType` 枚举定义。该模拟器将为这四种生物特征生成示例读数。

![A978-1-4842-1275-2_7_Fig11_HTML.jpg](img/A978-1-4842-1275-2_7_Fig11_HTML.jpg)

**图 7-11.**

**`DeviceMessage` 类**

此数据模型将序列化为如下所示的 JSON：

```json
{
    "deviceid": "03015126-aef7-49a3-9a01-1946d98e1383",
    "participantid": "cd57ce66-2065-4bdc-b4d3-ecfb0a5a704f",
    "location": { "longitude": -71.063562, "latitude": 42.290349 },
    "sensors": [
        { "type": 0, "value": 182.0 },
        { "type": 1, "value": 97.0 },
        { "type": 2, "value": 103.0 },
        { "type": 3, "value": 84.0 }
    ],
    "timestamp":"2015-07-13T16:42:16.6125201-04:00"
}
```

设备模拟器程序进入一个循环，每秒多次生成模拟读数。消息被序列化并发送到 `Event Hub`。

```csharp
while (true)
{
    try
    {
        var deviceReading = new DeviceMessage();

        // 从注册表中随机选择一个设备
        var device = _devices.list[random.Next(0, 299)];

        // 从配置文件微服务中查找参与者
        var participant = _profiles.GetById(device.participantid);

        deviceReading.deviceid = device.id;
        deviceReading.participantid = participant.id;
        deviceReading.location.latitude = participant.location.latitude;
        deviceReading.location.longitude = participant.location.longitude;

        // 生成模拟传感器读数
        var glucose = new SensorReading
        {
            type = SensorType.Glucose,
            value = random.Next(70, 210)
        };
        var heartrate = new SensorReading
        {
            type = SensorType.Heartrate,
            value = random.Next(60, 180)
        };
        var temperature = new SensorReading
        {
            type = SensorType.Temperature,
            value = random.Next(98, 105) + (.1 * random.Next(0, 9))
        };
        var bloodoxygen = new SensorReading
        {
            type = SensorType.Bloodoxygen,
            value = random.Next(80, 100)
        };

        deviceReading.sensors.Add(glucose);
        deviceReading.sensors.Add(heartrate);
        deviceReading.sensors.Add(temperature);
        deviceReading.sensors.Add(bloodoxygen);

        deviceReading.timestamp = DateTime.Now;

        // 将消息序列化为 JSON
        var json = ModelManager.ModelToJson<DeviceMessage>(deviceReading);

        // 将消息发送到 EventHub
        eventHubClient.Send(new EventData(Encoding.UTF8.GetBytes(json)));
    }
    catch (Exception exception)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("{0} > Exception: {1}", DateTime.Now, exception.Message);
        Console.ResetColor();
    }

    Thread.Sleep(100);
}
```

此代码旨在模拟在设备上执行的代码。在现实世界中，许多此类设备运行的是非 Windows 操作系统，例如 Linux 或 Linux 衍生版本，并且代码很可能用 C 语言编写。微软提供了一个使用 AMQP 协议的 `Event Hub` C 语言库，并且随着最近 `IoT Hub` 的发布，增加了客户端库的数量。注意，Windows 10 IoT 现已可用，微软对直径不超过 9 英寸的物理设备免费授权该操作系统。

**注意**

如需查看模拟器源代码，请参考以下解决方案：

`Microservices\Biometrics\Simulator\BioMaxSimulator`。

### 遥测数据转换与存储

流分析服务可对流式数据提供低延迟、高可用、弹性的事件处理。流分析与事件中心结合得天衣无缝，让您能够根据 JSON 消息中的属性与值以及到达时间等时间属性，连接到存储库并消费其中的事件。消息选定后，可被定向到一个或多个存储位置（如 Blob 存储、表存储、DocumentDb 和 SQL 数据库），或发送至另一个事件中心进行进一步处理。

要开始使用流分析，您需要创建并配置一个或多个流分析作业（见图 7-12）。您可以在经典门户或预览门户中完成此操作。创建作业时，需指定唯一名称、作业运行的区域以及监控存储位置。

![A978-1-4842-1275-2_7_Fig12_HTML.jpg](img/A978-1-4842-1275-2_7_Fig12_HTML.jpg)

图 7-12. 创建流分析作业

然后，您可以通过 Azure 门户配置流分析作业的输入、输出和查询设置（见图 7-13）。数据输入源可以来自事件中心或 Blob 存储。定义输入时，您需要提供一个将在查询中使用的别名（例如 `'input'`）。您还可以配置传入消息的格式，指定为 JSON、CSV 或 Avro。Avro 是一种紧凑高效的二进制文件格式，利用 JSON 来描述 Hadoop MapReduce 数据集。

![A978-1-4842-1275-2_7_Fig13_HTML.jpg](img/A978-1-4842-1275-2_7_Fig13_HTML.jpg)

图 7-13. 事件中心的流分析作业输入设置

定义输出时，您需要提供一个别名，然后选择输出目标。当前流分析输出集包括 SQL 数据库、DocumentDb、表存储、Blob 存储、PowerBI、事件中心、服务总线队列和服务总线主题（见图 7-14）。

![A978-1-4842-1275-2_7_Fig14_HTML.jpg](img/A978-1-4842-1275-2_7_Fig14_HTML.jpg)

图 7-14. 流分析作业输出设置

配置 SQL 数据库输出时，系统会要求您提供数据库表名以及数据库的登录凭据。请注意，SQL 数据库中的表定义必须与查询中选择的列相匹配。此外，表必须使用聚集索引进行定义。

以下是参考实现所使用的 SQL 数据库表的 DDL：

```sql
CREATE TABLE[dbo].[biometrics] (
       [deviceid] char NOT NULL,
       [participantid] char NOT NULL,
       [longitude] float NOT NULL,
       [latitude] float NOT NULL,
       [reading] datetime NOT NULL,
       [type] bigint NOT NULL,
       [value] float NOT NULL)
CREATE CLUSTERED INDEX[biometrics] ON[dbo].[biometrics] ( [deviceid] ASC )
```

### 流分析查询

流分析查询是 SQL 语法语句，能够根据事件中的值、时间以及事件所在的分区等条件来筛选事件。参考实现定义了六个查询：

* `biometrics-blob`：抓取所有传入的设备消息，并使用 CSV 文件格式发送到 Blob 存储。

* `biometrics-store`：抓取所有传入的设备消息，并发送到 SQL 数据库，用于下游应用程序集成。

* `glucose-alarms`：仅抓取血糖读数超出范围的消息，并发送到 `alarms` 事件中心端点。

* `heartrate-alarms`：仅抓取心率读数超出范围的消息，并发送到 `alarms` 事件中心端点。

* `temperature-alarms`：仅抓取体温读数超出范围的消息，并发送到 `alarms` 事件中心端点。

* `bloodoxygen-alarms`：仅抓取血氧读数超出范围的消息，并发送到 `alarms` 事件中心端点。

每个查询结构相似。让我们来看一个警报查询并剖析其功能。

```sql
1   WITH Device as (SELECT * from input)
2   SELECT
3      Device.deviceid,
4      Device.participantid,
5      Device.location.longitude,
6      Device.location.latitude,
7      Device.timestamp,
8      DeviceSensors.ArrayValue.type,
9      DeviceSensors.ArrayValue.value
10  INTO
11     output
12  FROM
13    Device
14  CROSS APPLY GetElements(Device.sensors) AS DeviceSensors
15  WHERE
16     ((DeviceSensors.ArrayValue.type = 1) AND
(DeviceSensors.ArrayValue.value > 180))
```

* 第 1 行：从 `input` 获取下一批消息，并创建别名 `Device` 来引用单条消息。

* 第 2 至 9 行：选择感兴趣的数据。注意使用 `'.'`（点号）解引用来选择 JSON 结构中的数据。

* 第 10 和 11 行：通过别名标识输出。

* 第 12 和 13 行：指定数据来源，此处为 `Device`。

* 第 14 行：`CROSS APPLY` 函数允许您展平数组。最终结果是，数组中的每个元素都会生成一条唯一的输出消息。

* 第 15 和 16 行：`where` 子句指定您只对包含超出范围（值 > 180）的血糖（类型 = 1）值的消息感兴趣。

流分析提供了一项功能，允许您在实际运行查询之前进行测试。这是一项非常实用的功能，在使用流分析进行开发时不应被忽视。首先，让我们看看如何测试 `biometrics-store` 流分析查询（见图 7-15）。

![A978-1-4842-1275-2_7_Fig15_HTML.jpg](img/A978-1-4842-1275-2_7_Fig15_HTML.jpg)

图 7-15. 流分析查询定义

当您点击“测试”按钮时，会弹出一个对话框，您可以浏览并选择一个可能包含一个或多个示例 JSON 消息的 JSON 文件。点击“确定”后，查询将针对输入文件运行，结果会显示在页面上。您还可以将结果下载到电子表格中进行进一步分析。从图 7-16 的输出可以看出，该查询处理了一条传入的设备消息，并生成了四行输出。

![A978-1-4842-1275-2_7_Fig16_HTML.jpg](img/A978-1-4842-1275-2_7_Fig16_HTML.jpg)

图 7-16. 流分析测试输出

现在，让我们看看当您通过 `bloodoxygen-alarms` 查询运行一条血氧值超出范围的消息时会发生什么（见图 7-17）。

![A978-1-4842-1275-2_7_Fig17_HTML.jpg](img/A978-1-4842-1275-2_7_Fig17_HTML.jpg)

图 7-17. 警报查询的流分析输出

请注意，当消息包含超出范围的值时，包含该超出范围值的新警报消息事件将被发送到 `alarms` 事件中心进行处理。通过将警报消息路由到新的事件中心，您可以创建一个实时通知流程。

### 实时通知

从事件中心读取数据的服务称为使用者。例如，`Stream Analytics` 就是一个事件中心使用者。你也可以创建自定义的事件中心使用者。如你所见，`Stream Analytics` 可以将输出发送到事件中心，从而能够创建一组级联的事件中心存储库和事件中心使用者。如果你需要对传入消息的子集执行自定义业务逻辑，这可能非常有用。处理警报状态就是这样的一个场景。

在警报场景中，需要将消息重定向到通知中心，以便向移动设备提供推送通知，并将警报记录到 SQL 数据库中以供报告。通知中心是 Azure 服务总线中的另一个服务，其目的是向已注册的应用程序提供推送通知。推送通知是一种动态消息，以徽章、 Toast 或磁贴消息的形式显示在设备上。可以接收推送通知的应用程序可以运行在 Windows、Apple、Google、Amazon 或百度设备上。

通知中心定义了一个命名空间，可以在其中定义一个或多个推送通知中心。创建通知中心后，可以为你想要支持的每个平台添加必要的证书和客户端密钥设置（参见图 7-18）。

![A978-1-4842-1275-2_7_Fig18_HTML.jpg](img/A978-1-4842-1275-2_7_Fig18_HTML.jpg)

图 7-18. 通知中心配置

生物识别警报通知云服务将警报的事件中心与警报的通知中心连接起来。它将使用生物识别 API 将警报记录到 SQL 数据库，并通过名为 `alarms` 的推送通知中心向 Windows 应用商店应用程序发送推送通知。警报的通知中心定义在 `alarms-ns` 命名空间内（参见图 7-19）。

![A978-1-4842-1275-2_7_Fig19_HTML.jpg](img/A978-1-4842-1275-2_7_Fig19_HTML.jpg)

图 7-19. 参考实现通知中心

### 生物识别警报辅助角色

启动时，生物识别警报辅助角色会实例化一个事件中心客户端，该客户端与 BioMax 模拟器使用的客户端相同，用于连接到 `alarms` 事件中心。会创建一个 `EventProcessorHost`。此类提供了一种事件驱动模型，用于从事件中心终结点接收事件。

```
// the name of the event hub to receive events from
const string eventHubName = "alarms";

// get the service bus connection string from configuration
var serviceBusConnectionString = RoleEnvironment.GetConfigurationSettingValue(
    "Azure.ServiceBus.ConnectionString");

// get the storage connection string from configuration
var storageConnectionString = RoleEnvironment.GetConfigurationSettingValue(
    "Azure.Storage.ConnectionString");

// define the transport type as AMQP - advanced message queue protocol
var builder = new ServiceBusConnectionStringBuilder(serviceBusConnectionString);
builder.TransportType = TransportType.Amqp;

// create the event hub client
var eventHubReceiveClient = EventHubClient.CreateFromConnectionString(
    builder.ToString(), eventHubName);

// get the default consumer group
var eventHubConsumerGroup = eventHubReceiveClient.GetDefaultConsumerGroup();

// create the EventProcessorHost
var eventProcessorHost = new EventProcessorHost( "AlarmsWorker",
    eventHubName,
    eventHubConsumerGroup.GroupName,
    builder.ToString(),
    storageConnectionString);

// register the MessageProcessor class so it recieves the incoming events
eventProcessorHost.RegisterEventProcessorAsync<MessageProcessor>();
```

`EventProcessorHost` 会将传入事件路由到实现了 `IEventProcessor` 接口的类。你的解决方案定义了一个名为 `MessageProcessor` 的类，它实现了 `IEventProcessor` 接口。此类封装了准备推送通知消息并将其发送到通知中心所必需的工作。

`OpenAsync()` 方法使用了两个微服务 SDK：`ConfigM` 和 `ProfileM`。`ConfigM` 用于检索 `ProfileM` 和生物识别微服务的清单。`ProfileM` 用于查找触发警报事件的研究参与者的详细信息，生物识别 API 用于将警报消息记录到 SQL 数据库。此方法还会创建到通知中心的连接。

```
_config = new ConfigM
{
    ApiUrl = "<path to the config public api service>"
};

Manifest profileManifest = _config.GetByName("ProfileM");
_profile = new ProfileM
{
    ApiUrl = profileManifest.lineitems["PublicAPI"]
};

var biometricsManifest = _config.GetByName("BiometricsAPI");
_biometricsApi = biometricsManifest.lineitems["PublicAPI"] + "/alarm";

// connect to notification hub
var hub = NotificationHubClient.CreateClientFromConnectionString(
    RoleEnvironment.GetConfigurationSettingValue(
        "Azure.NotificationHub.ConnectionString"),
    RoleEnvironment.GetConfigurationSettingValue(
        "NotificationHubName"));
```

`ProcessEventsAsync()` 方法包含的代码将处理每个传入的警报事件，将其记录到 SQL 数据库中，并创建一个推送通知 Toast 消息发送到 `alarms` 通知中心。

```
// get the alarm message from event hub
var stream = eventData.GetBodyStream();
var bytes = new byte[stream.Length];
stream.Read(bytes, 0, (int) stream.Length);
var json = bytes.Aggregate(string.Empty, (current, t) => current + ((char) t).ToString());
var alarm = ModelManager.JsonToModel<BiometricReading>(json);

// lookup the user that raised the alarm
var user = _profile.GetById(alarm.participantid);

// log the alarm to biometrics database using the API
Rest.Post(new Uri(_biometricsApi), json);

//format the toast message
var biometric = string.Empty;
switch (alarm.type)
{
    case BiometricType.Glucose:
        biometric = "Glucose";
        break;
    case BiometricType.Heartrate:
        biometric = "Heartrate";
        break;
    case BiometricType.Temperature:
        biometric = "Tempurature";
        break;
    case BiometricType.Bloodoxygen:
        biometric = "Blood Oxygen";
        break;
    default:
        break;
}
```

`biometric = "Not Set";`

`break;`

`}`

`// 格式化 toast 消息`

`var toast = "<toast><visual><binding template = —ToastText04—> " +`

`$"<text id = —1—>{"家庭生物医学警报"}</text>" +`

`$"<text id = —2—>{"用户 " + user.firstname + " " + user.lastname + " 的 " + biometric + " 读数超出范围。"}</text>" +`

`$"<text id = —3— >{"联系方式: " + user.social.phone}</text>" +`

`"</binding ></visual></toast>";`

`// 将 toast 转发到通知中心进行推送`

`hub.SendWindowsNativeNotificationAsync(toast).Wait();`

为了测试参考实现的实时通知机制，你需要一个与 Windows、Apple 或 Google 商店关联，并已配置为接收通知的移动应用程序。需要这种关联，以便你能够获取向`通知中心`注册应用程序所必需的`包安全标识符(Package SID)`和`客户端机密(Client Secret)`。

如果你有 Windows 商店帐户，可以通过预留一个名称，然后检索`包安全标识符(Package SID)`和`客户端机密(Client secret)`来创建一个应用程序。要检索这些值，请预留一个应用程序名称，然后在左侧的“服务”菜单下，单击“推送通知”。在该页面中，查找 Live Services 网站链接并点击进入（见图 7-20）。

![A978-1-4842-1275-2_7_Fig20_HTML.jpg](img/A978-1-4842-1275-2_7_Fig20_HTML.jpg)

图 7-20. Windows 商店推送通知说明

你将会进入一个提供`包安全标识符(Package SID)`和`客户端机密(Client Secret)`的页面。检索这些值，并将它们输入到`通知中心`配置页面中（见图 7-21）。

![A978-1-4842-1275-2_7_Fig21_HTML.jpg](img/A978-1-4842-1275-2_7_Fig21_HTML.jpg)

图 7-21. 包安全标识符和客户端机密

下一步是将你的 Windows 商店应用与商店中这个预留的名称关联起来。在 Visual Studio 中，选择“项目” ➤ “商店” ➤ “将应用与应用商店关联”。系统会提示你登录到你的商店帐户，然后你会看到已预留的名称列表。选择你刚创建的那个名称，然后完成向导（见图 7-22）。

![A978-1-4842-1275-2_7_Fig22_HTML.jpg](img/A978-1-4842-1275-2_7_Fig22_HTML.jpg)

图 7-22. Windows 商店关联向导

打开包清单，在“应用程序”选项卡上，将“Toast 支持”选项设置为`“是”`（见图 7-23）。

![A978-1-4842-1275-2_7_Fig23_HTML.jpg](img/A978-1-4842-1275-2_7_Fig23_HTML.jpg)

图 7-23. 应用程序包清单

使用 NuGet 包管理器，将 Windows Azure 消息传递包添加到你的解决方案中（见图 7-24）。

![A978-1-4842-1275-2_7_Fig24_HTML.jpg](img/A978-1-4842-1275-2_7_Fig24_HTML.jpg)

图 7-24. 适用于通知中心客户端的 Windows Azure 消息传递包

在应用程序启动时，创建中心客户端以及用于接收推送通知的通道。这会在客户端应用程序和警报推送通知端点之间创建一个注册。

```
hub = new NotificationHub("alarms", "<notificaiton hub connection tring");

var channel = await PushNotificationChannelManager.CreatePushNotificationChannelForApplicationAsync();

await hub.RegisterNativeAsync(channel.Uri);
```

## 测试推送通知

要测试你的移动应用程序，请先启动 BioMax 模拟器，然后启动你的移动应用程序。如果你想在该项目中设置断点，也可以选择在本地运行生物识别警报工作者解决方案。当流分析作业捕获到警报时，警报将被路由到警报事件中心。在那里，生物识别警报工作者会拾取它们，格式化推送通知，并将其发送到警报通知中心。然后，通知中心会将通知推送到任何在该中心上具有开放通道的应用程序。图 7-25 显示了实时跟踪所有生物识别数据的仪表板以及显示警报 toast 的移动应用。

![A978-1-4842-1275-2_7_Fig25_HTML.jpg](img/A978-1-4842-1275-2_7_Fig25_HTML.jpg)

图 7-25. 实时仪表板和移动警报

## 实时数据可视化

`biometrics-store`流分析作业将设备读数路由到 SQL 数据库。由于数据有点晦涩难懂，因此用一个提供上下文的 API 来封装数据是合理的，必要时还可以加入业务逻辑，以便以有意义的方式向应用程序提供数据。

有许多库、控件和产品可用于在响应式 Web 应用程序中创建数据可视化。参考实现包含一个示例应用程序，它使用`AngularJS`、`Bootstrap`和`D3`创建了一个墙报式仪表板，在纽约、波士顿和芝加哥的地图上显示设备位置。它将传感器读数数据聚合到仪表盘上，并提供了数据聚合的示例（见图 7-19）。

### 生物识别 API

生物识别 API 提供了一个上下文相关的 API，用于访问存储在 SQL 数据库中的设备读数。当与`ASP.NET SignalR`结合使用时，该 API 可用于向客户端应用程序提供实时更新。`SignalR`允许服务器和客户端之间的双向通信。服务器可以在内容可用时立即将其推送到已连接的客户端。`SignalR`支持 Web Sockets，并为旧版浏览器回退到其他兼容技术。

> **注意：** 有关`SignalR`的更多信息，包括文档和示例代码，请访问`SignalR`官方网站：[`www.asp.net/signalr`](http://www.asp.net/signalr)。

数据库中的每一行数据都包含设备 ID、参与者 ID、设备位置的经纬度坐标、时间戳、传感器 ID 和值。由于数据是实时流入的，该 API 将返回指定数量的最新数据行。有三个端点：

```
// 按设备 ID 返回最近的 N 条读数
biometrics/device/{deviceid}/count/{count}

// 按参与者 ID 返回最近的 N 条读数
biometrics/participant/{participantid}/count/{count}

// 按城市和传感器类型返回最近的 N 条读数
// 传感器类型为 glucose、heartrate、temperature
// 或 bloodoxygen
biometrics/city/{city}/type/{type}/count/{count}
```

家庭生物医学参考实现预定义了 300 名参与者，他们位于波士顿、纽约和芝加哥。这些城市名称可以与传感器类型名称和记录计数一起用作生物识别 API 的参数。例如，生物识别 API 的一个可能调用是：

[`http://biometricsapi.azurewebsites.net/biometrics/city/boston/type/glucose/count/10`](http://biometricsapi.azurewebsites.net/biometrics/city/boston/type/glucose/count/10)

返回的数据格式将如图 7-26 所示。

![A978-1-4842-1275-2_7_Fig26_HTML.jpg](img/A978-1-4842-1275-2_7_Fig26_HTML.jpg)

图 7-26. 生物识别 API JSON 注释

与生物识别相关的解决方案可以在 `Microservices\Biometrics` 中找到。