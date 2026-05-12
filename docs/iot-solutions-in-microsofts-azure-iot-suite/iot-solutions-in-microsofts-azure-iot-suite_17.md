# 4. 使用 Azure IoT 中心采集数据

第 2 章指导你使用 Raspberry Pi 和 Tessel 生成数据。第 3 章介绍了 Azure IoT 中心，这是一种完全托管的通信服务，可在物联网设备和物联网解决方案之间提供安全、可靠且可扩展的消息传递。第 3 章详细介绍了 Azure IoT 中心的创建和配置，但没有注册任何设备。第 2 章创建了一个解决方案，但未向 IoT 中心发送任何数据。因此，本章将把这两部分连接起来。本质上，你将首先在 IoT 中心注册你的设备，然后修改你的项目，将数据发送到 Azure IoT 中心。

### 注册设备

目前，Azure 门户不提供预配或配置 IoT 中心设备的功能。但是，作为 Azure IoT SDK 的一部分，有一个名为 Device Explorer 的应用程序，它提供了管理设备以及查看设备到云和云到设备消息的方法。

因此，打开你喜欢的浏览器，访问 [`https://github.com/Azure/azure-iot-sdk-csharp`](https://github.com/Azure/azure-iot-sdk-csharp)。在 SDK 的网页上，点击“Download ZIP”按钮。下载完 zip 文件后，将其解压缩到一个文件夹中。在该文件夹中，导航到 `tools\DeviceExplorer\` 文件夹。Device Explorer 应用程序是一个 Visual Studio 解决方案，因此打开 Visual Studio 2015 并打开 DeviceExplorer 解决方案。

在运行解决方案之前，请先编译该解决方案，因为它需要从 Nuget 下载所有项目依赖项。编译成功后，运行该项目。

为了在 Device Explorer 中正确注册设备，你首先需要从 Azure 门户获取一些信息。登录 Azure 门户，打开上一章创建的 IoT 中心。请注意，在图 4-1 中，概述边栏选项卡的“使用情况”部分没有列出任何设备。但你需要从这里获取连接字符串，以便将 Device Explorer 连接到 IoT 中心，从而注册设备。

![A417852_1_En_4_Fig1_HTML.jpg](img/A417852_1_En_4_Fig1_HTML.jpg)

图 4-1. IoT 中心概览

在“设置”边栏选项卡中，点击“共享访问策略”选项，然后在“共享访问策略”边栏选项卡中，点击 `iothubowner` 策略。这将打开 `iothubowner` 策略的“访问权限”边栏选项卡。在“策略”边栏选项卡中，所需的信息是主密钥连接字符串，如图 4-2 中高亮显示的部分。点击连接字符串字段右侧的“点击复制”图标，将值复制到剪贴板。

![A417852_1_En_4_Fig2_HTML.jpg](img/A417852_1_En_4_Fig2_HTML.jpg)

图 4-2. 获取 IoT 中心主连接字符串

Device Explorer 工具使用一组 Azure IoT 服务库来执行多项任务，例如添加设备或查看消息。它使用连接字符串通过服务库（API 调用）连接到 Azure IoT 中心。

连接字符串由三部分组成：

*   `HostName`：Azure IoT 中心的 URI，例如 `MyPi3IoTHub.azure-devices.net`
*   `SharedAccessKeyName`：策略名称，此处为 `iothubowner`
*   `SharedAccessKey`：用于向 Azure IoT 中心进行身份验证的唯一密钥

在 Device Manager 运行时，确保选中“配置”选项卡，并将连接字符串粘贴到“IoT 中心连接字符串”文本框中。点击“更新”按钮保存配置。然后，你将收到一条消息，确认设置已更新并配置工具与 IoT 中心通信。此时，Device Manager 应如图 4-3 所示。

![A417852_1_En_4_Fig3_HTML.jpg](img/A417852_1_En_4_Fig3_HTML.jpg)

图 4-3. 配置 Device Explorer

接下来，点击“管理”选项卡。此选项卡用于在 IoT 中心注册设备。如图 4-4 所示，你可以在 IoT 中心创建、删除和更新设备。

![A417852_1_En_4_Fig4_HTML.jpg](img/A417852_1_En_4_Fig4_HTML.jpg)

图 4-4. 在 Device Explorer 中管理设备

点击“创建”按钮。这将打开一个对话框，提示你为要添加的设备提供设备名称，如图 4-5 所示。与此设备 ID 关联的两个值是主密钥和辅助密钥。除非你取消选中“自动生成密钥”复选框以指定不自动生成，否则这些值将预先填充。

![A417852_1_En_4_Fig5_HTML.jpg](img/A417852_1_En_4_Fig5_HTML.jpg)

图 4-5. 创建新设备



通过输入唯一名称来提供设备 ID，然后单击“创建”。在本示例中，我将设备命名为 `mypi3device`。显然，您会希望使用更具唯一性和描述性的名称，尤其是在处理多个设备时。

单击对话框中的“创建”将创建设备并将其注册到 Azure IoT 中心。设备资源管理器将更新，显示所有已注册设备的列表，如图 4-6 所示。

![A417852_1_En_4_Fig6_HTML.jpg](img/A417852_1_En_4_Fig6_HTML.jpg)

图 4-6. 新创建的设备

在图 4-6 中，值得注意的信息是连接状态显示为“已断开”。由于您的设备尚未连接到 Azure IoT 中心，此状态是合理的。您尚未将代码添加到 Visual Studio 项目以将其连接到 IoT 中心。您将立即执行此操作。但是，为了将应用程序连接到 Azure IoT 中心，您需要连接字符串。此工具使操作变得简单：只需右键单击设备所在的行，然后从上下文菜单中选择“为所选设备复制连接字符串”。

在修改应用程序之前，请先返回门户并刷新“概述”边栏选项卡。首先需要注意的是，在“使用情况”部分中，现在列出了一个设备，即您刚刚添加的设备。其次需要注意的是，在“概述”选项卡的标题上，“设备”按钮现已启用。单击“设备”按钮将打开“设备资源管理器”边栏选项卡，如图 4-7 所示。此边栏选项卡列出了所有已注册的设备及其状态。在这种情况下，您只有一个设备，因此列表不长。但是，此边栏选项卡确实提供了与相应 IoT 中心关联和连接的设备的良好初始视图。

![A417852_1_En_4_Fig7_HTML.jpg](img/A417852_1_En_4_Fig7_HTML.jpg)

图 4-7. 显示新设备的更新后“概述”边栏选项卡

设备资源管理器边栏选项卡有几点很棒。首先，您可以向设备列表添加其他列。默认情况下，它仅显示设备名称和状态。但是，您可以添加三个其他列：状态原因、上次状态更新和上次活动。这三列都可以提供设备的实时状态信息，以帮助排查设备可能遇到的任何连接问题。

其次，它允许您过滤设备列表，这在您需要管理大量设备时会非常方便。单击特定设备将打开“详细信息”边栏选项卡，该选项卡提供密钥和连接字符串信息，以及启用和禁用与 IoT 中心的连接的能力，如图 4-8 所示。

![A417852_1_En_4_Fig8_HTML.jpg](img/A417852_1_En_4_Fig8_HTML.jpg)

图 4-8. Azure 门户设备资源管理器

老实说，使用 Azure IoT 中心注册设备非常简单。将来，此功能将在门户中可用，但目前您需要使用设备资源管理器工具。这不一定是一件坏事，因为它确实提供了一些强大的功能。下一步是更新应用程序以连接到 IoT 中心并开始发送消息。然后您可以返回设备资源管理器工具并刷新列表以使其显示为已连接状态。

### 更新应用程序

本节将指导更新 Raspberry Pi 和 Tessel 应用程序，添加将数据发送到 Azure 和 IoT 中心的代码。我们从 Raspberry Pi 开始。

#### Raspberry Pi

当前，在第 3 章中创建的应用程序会生成良好的数据，但不会向 Azure IoT 中心发送任何数据。实现此功能所需的更改实际上非常少且简单。首先要做的是在类声明部分下方，添加以下代码行以及其他声明的变量：

```
private const string IOTHUBCONNECTIONSTRING = "HostName=.azure-devices.net;DeviceId=;SharedAccessKey=";
```

接下来，将连接字符串替换为从设备资源管理器复制的连接字符串：

```
private const string IOTHUBCONNECTIONSTRING = "HostName=MyPi3IoTHub.azure-devices.net;DeviceId=mypi3device;SharedAccessKey=";
```

该连接字符串包含三个部分：

- HostName：Azure IoT 中心主机名的名称。您可以从 Azure 门户中 IoT 中心的“概述”边栏选项卡获取此信息，如图 4-7 所示。
- DeviceID：在向 IoT 中心注册设备时赋予设备的名称，如图 4-5 所示。
- SharedAccessKey：以 base64 格式存储的主对称共享访问密钥。这与之前在“设备详细信息”窗格的“主密钥”字段中找到的密钥相同。

下一步是修改 `readSensor()` 方法中的代码，如下所示：

```
DhtReading reading = await dht.GetReadingAsync().AsTask();
if (reading.IsValid)
{
    double temp = ConvertTemp.ConvertCelsiusToFahrenheit(reading.Temperature);
    var payload = new
    {
        Device = "Pi2",
        Sensor = "DHT11",
        Temp = temp.ToString(),
        Humidity = reading.Humidity.ToString(),
        Time = DateTime.Now
    };
    string json = JsonConvert.SerializeObject(payload);
    //发送到列表框
    listBox.Items.Add(json.ToString());
    //发送到 Azure IoT 中心
    Message eventMessage = new Message(Encoding.UTF8.GetBytes(json));
    DeviceClient deviceClient = DeviceClient.CreateFromConnectionString(IOTHUBCONNECTIONSTRING);
    await deviceClient.SendEventAsync(eventMessage);
}
```

我将指出代码中的一些更改。首先，您仍在将温度转换为华氏度，但下一个语句创建的对象不仅包含温度和湿度，还希望跟踪温度和湿度来自哪个特定设备和传感器，以及生成数据的日期和时间。

然后，您使用 `JsonConvert.SerializeObject` 方法将特定对象序列化为 JSON 字符串。该 JSON 随后被发送到 `ListBox`。接下来，通过从 Nuget 安装的 `Microsoft.Azure.Devices.Client` 包，您可以添加代码以将温度数据发送到 Azure IoT 中心。因此，紧跟在 `ListBox` 语句之后的三行代码正是执行此操作。第一行创建 `Message` 类的新实例，并将序列化的 JSON 对象添加其中。第二个语句创建 `DeviceClient` 类的实例，其中使用上面添加的连接字符串与 Azure IoT 中心建立连接。最后，使用 `SendEventAsync` 方法将消息发送到 Azure IoT 中心。

现在，良好的编程实践建议您创建一个名为 `DeviceMessage` 的类，该类具有适当的属性，然后使用 Newtonsoft 中的泛型来序列化和反序列化该类。上面的代码是一个快速解决方案，用于开始发送数据。但是，为了正确执行此操作，请右键单击“温度”项目，然后选择“添加”>“类”。在“添加新项”对话框中，确保选中“类”模板，将类重命名为 `DeviceMessage`，然后单击“确定”。将 `DeviceMessage` 类更改为 `public`，然后添加如下属性：

```
public class DeviceMessage
{
    public string Device { get; set; }
    public string Sensor { get; set; }
    public string Temp { get; set; }
    public string Humidity { get; set; }
    public DateTime Time { get; set; }
};
```

然后，返回到 `MainPage` 上的 `readSensor()` 方法中，用以下内容替换 `var payload` 和 `string json` 语句：


```csharp
DeviceMessage msg = new DeviceMessage
{
    Device = "Pi2",
    Sensor = "DHT11",
    Temp = temp.ToString(),
    Humidity = reading.Humidity.ToString(),
    Time = DateTime.Now
};
string json = JsonConvert.SerializeObject(msg, Formatting.Indented);
```

至此，你遵循了良好的编码实践（严格来说，你还需要添加一些错误处理）。此时，解决方案已准备好编译和运行。重新编译解决方案，编译完成后，再次单击工具栏上**远程计算机**旁的绿色**播放**按钮，将解决方案部署到树莓派。或者，直接按 `F5`。

如果取消注释 `ListBox` 那行代码，你会看到数据写入到 `ListBox` 中。不过，关键是要在 Azure IoT 中心中看到数据。因此，请返回到**设备管理器**工具，并选择**数据**选项卡。在**数据**选项卡上，单击**监视**按钮。如果 IoT 中心确实在接收消息，你会看到它们显示在**事件中心数据** `ListBox` 中，如图 4-9 所示。**取消**按钮可停止将消息写入 `ListBox`；但它不会阻止 IoT 中心接收消息。**清除**按钮用于清空 `ListBox`。

![A417852_1_En_4_Fig9_HTML.jpg](img/A417852_1_En_4_Fig9_HTML.jpg)

**图 4-9.** 在 Device Explorer 中查看实时数据

选择**管理**选项卡并单击**刷新**按钮，现在会显示 `ConnectionState` 为 `Connected`，如图 4-10 所示。

![A417852_1_En_4_Fig10_HTML.jpg](img/A417852_1_En_4_Fig10_HTML.jpg)

**图 4-10.** Device Explorer 连接状态

现在回到 Azure 门户并刷新**概览**面板；你应该会在**使用情况**部分看到刷新时引入 Azure IoT 中心的消息数量。该面板会每分钟自动刷新一次，因此你可以大致了解 IoT 中心发送和消耗了多少消息（见图 4-11）。

![A417852_1_En_4_Fig11_HTML.jpg](img/A417852_1_En_4_Fig11_HTML.jpg)

**图 4-11.** Azure 门户中更新的消息计数

在此示例中，你简单地修改了应用程序，使其包含与 Azure IoT 中心的连接，并将温度和湿度消息发送到 IoT 中心。温度和湿度读数每秒获取一次，并立即发送到 IoT 中心，这意味着数据每秒都在被发送到 IoT 中心。

这样做对吗？数据需要每秒发送到 IoT 中心吗？下一节将讨论这个问题以及其他问题，并探讨设计考虑因素和最佳实践。

#### Tessel

几个月前，我写了一篇博客文章，详细介绍了如何修改同样的示例，将温度代码发送到 Azure IoT 中心。此处不再重写，你可以在我的博客文章 [`https://blogs.msdn.microsoft.com/sqlscott/2016/10/17/tessel-2-and-microsoft-azure/`](https://blogs.msdn.microsoft.com/sqlscott/2016/10/17/tessel-2-and-microsoft-azure/) 中阅读并跟着操作。此外，如果你正在使用 Tessel 并跟着学习，这将便于复制/粘贴代码。

### 注意事项

在结束本章之前，我想讨论一下与该主题相关的其他几个要点。

#### 将文件上传到 Azure IoT 中心

本章重点介绍了使用设备向 Azure IoT 中心发送消息。然而，在某些场景下，将设备上的数据映射到 IoT 中心接收的相对较小的设备到云消息中会更加困难。例如，某些应用程序或设备可能正在发送文件或视频，这些文件或视频通常需要使用 Hadoop/HDInsight 或 Azure 数据工厂等服务进行批量处理。

一个例子是 `how-old.net`，这个网站会捕捉你的照片，并使用 Azure 机器学习来猜测你的年龄。这是一个简单且有点搞笑的例子，但它提供了一个很好的实时数据分析示例。

在此类场景下，从设备或应用程序上传的文件仍然可以使用 IoT 中心，特别是为了利用其安全性和可靠性功能，这意味着文件存储在 Azure Blob 存储中，但通过 Azure IoT 中心进行管理，从而获得其提供的好处，包括上传文件的通知。

如图 4-12 所示，配置 Azure IoT 中心以处理来自设备的上传文件非常简单。在 IoT 中心的**属性**页面中，选择**文件上传**链接，然后只需选择 Azure 存储帐户和将上传 Blob 的容器，接着选择是否接收上传 Blob 的通知以及通知设置。

![A417852_1_En_4_Fig12_HTML.jpg](img/A417852_1_En_4_Fig12_HTML.jpg)

**图 4-12.** 配置 IoT 中心文件上传

用于上传文件的代码非常简单。以下方法指定了一个文件，创建到 Azure IoT 中心的连接，然后，与前面的示例一样，使用 `DeviceClient` 类上的 `UploadToBlobAsync` 方法将文件上传到 Azure Blob 存储：

```csharp
private static async void SendToBlobAsync()
{
    string fileName = "";
    DeviceClient deviceClient = DeviceClient.CreateFromConnectionString(IOTHUBCONNECTIONSTRING);
    using (var sourceData = new FileStream(@"", FileMode.Open))
    {
        await deviceClient.UploadToBlobAsync(fileName, sourceData);
    }
}
```

类似地，用几行代码，你的应用程序就可以从 Azure IoT 中心接收文件上传通知消息。这两个示例都展示了 IoT 中心在设备到云和云到设备消息传递功能方面的能力和灵活性。

#### 其他设备管理解决方案

虽然本章重点介绍了使用 Microsoft 解决方案进行设备管理，但还有许多开源工具可用于管理设备。在任何浏览器搜索引擎中搜索“iot device management solutions”，会列出一系列公司，包括 Opensensors.io、Allegro、Bosch 和 Kaa。实际上，这个列表只是很小的一部分。在最近的一份报告中，近 20 家公司提供 IoT 设备管理服务，微软是其中之一。

这些解决方案中许多之所以有趣，是因为它们是开源的，并且允许你自行将其部署到虚拟机。例如，使用 Kaa，你可以在本地为小规模开发和实验创建一个沙盒，该沙盒可以安装在本地，也可以部署到虚拟机。

在互联网上快速搜索 IoT 设备管理解决方案比较，会找到一些可供查看的报告，这些报告比较了安全性、协议和集成功能。有些报告需要付费才能查看，但也有少数免费的报告，并且它们的对比做得还不错。

大多数解决方案支持 HTTP/S 和 MQTT 数据收集协议，而只有少数支持 AMQP。它们中的大多数提供 REST API 集成，并提供某种形式的实时分析功能。实时分析的支持由广泛的解决方案提供，包括 Apache Storm 或规则引擎。

虽然许多设备管理解决方案都会提供安全性、数据收集协议和一些分析功能，但关键在于 Azure IoT 中心会跨操作类别跟踪事件，允许你监控中心内操作的状态，并且与 Azure 流分析集成得非常好，可获取实时流式数据洞察，这也是下一章的主题。


