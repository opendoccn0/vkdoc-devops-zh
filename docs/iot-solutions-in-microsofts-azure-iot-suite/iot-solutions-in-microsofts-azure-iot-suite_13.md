# 2. 使用设备生成数据

物联网，即 IoT，关乎那些生成并通过互联网传输数据的设备。正如上一章所述，预计到 2020 年，将有超过 250 亿个“物”（即设备）连接到互联网；这些设备将涵盖从家中的洗衣机或烤箱，到佩戴的手表或口袋里的手机。上一章还介绍了几种物联网和设备已被实施的场景，包括汽车、住宅和动物。

本章将在此基础上，展示当今使用的设备类型的几个示例、如何使用它们生成数据，以及如何通过互联网发送这些数据并存储起来用于分析。本章将使用的设备是 Raspberry Pi 基金会（`www.raspberrypi.org/`）的 `Raspberry Pi` 板和 Tessel 项目（`https://tessel.io/`）的 `Tessel` 板。市面上有大量提供类似功能的设备，包括 `Adafruit Feather HUZZAH`、英特尔的 `Edison`、艾睿电子的 `DragonBoard` 以及 `Beaglebone` 的板子，但在这里讨论并演示所有设备是不现实的。请访问 `https://azure.microsoft.com/en-us/develop/iot/get-started/` 查看微软支持的物联网开发板完整列表。

`Adafruit` 推出了一款出色的 Azure IoT 入门套件，内含 `Feather HUZZAH` 板、`DHT22` 传感器、线缆、面包板、电源线以及其他跳线和开关。该套件可通过 Adafruit 网站购买：`www.adafruit.com/products/3032`。本章不会介绍如何使用它，但我已在博客中介绍了如何将其设置并运行 Azure。更多信息请访问我的博客。

我之所以选择 `Raspberry Pi`，是因为它能够运行 Windows 10 IoT Core，并拥有熟悉的 Visual Studio 开发环境，从而使得代码编写和解决方案部署变得简单。我也选择介绍 `Tessel` 板，不仅因为它颜色是红色（我最喜欢的颜色）且外观酷炫，更是为了说明微软对开源技术的支持。公平地说，我在本章中包含 `Tessel`，仅仅是为了展示微软对广泛操作系统、语言、工具和框架的支持。

现在，先做些声明。首先，如引言所述，本书旨在阐述微软通过 IoT 和 Cortana Intelligence Suite（Azure 服务的一部分）对大数据和物联网的愿景，因此生成的数据将按此路径传输。然而，就本章示例而言，这些设备生成的数据将简单地路由到屏幕进行输出。第 `3` 章将详细介绍如何创建、配置设备并将其连接到 Azure `IoT 中心` 进行数据存储和处理，第 `4` 章则会将设备连接到 Azure `IoT 中心`。本章的全部内容是关于使用设备生成数据。

那么，让我们开始吧。



### 树莓派

作为一种流行的物联网设备，树莓派是一款小巧但功能强大的微型计算机，只需连接显示器、键盘、鼠标和以太网线，就能完成普通计算机的所有操作。你可以浏览网页、玩游戏，甚至运行 Microsoft Word 或 Excel 等桌面应用程序。然而，这款小巧但性能强劲的迷你 PC 真正面向的是那些想要探索设备世界和创客项目的人。“创客”指的是硬件黑客，他们热衷于制作能让世界变得更美好的东西。

在图 2-1 中，你可以看到两块树莓派。上方设备是树莓派 2 型 B，自 2015 年 2 月起上市。下方设备是树莓派 3 型 B，于 2016 年 2 月上市。

![A417852_1_En_2_Fig1_HTML.jpg](img/A417852_1_En_2_Fig1_HTML.jpg)

图 2-1.
树莓派 2（上方）和 3（下方）

树莓派的尺寸与信用卡几乎完全相同，树莓派 2 和树莓派 3 在功能上的差异极小。表 2-1 详细列出了树莓派 2 和树莓派 3 之间的主要区别。

表 2-1. 树莓派 2 和 3 对比

| 树莓派 2 | 树莓派 3 |
| --- | --- |
| • 900MHz 四核 ARM Cortex-A7 CPU • 1GB 内存 | • 1.2GHz 64 位四核 ARMv8 CPU • 1GB 内存 • 802.11n 无线局域网 • 蓝牙 4.1 • 低功耗蓝牙 (BLE) |

树莓派 2 和树莓派 3 都包含以下功能：

*   4 个 USB 端口
*   40 个 GPIO 引脚
*   全尺寸 HDMI 端口
*   以太网端口
*   摄像头接口 (CSI)
*   显示接口 (DSI)
*   Micro SD 卡插槽
*   复合 3.5mm 音频插孔和复合视频接口

说实话，拥有最新、最强大的设备固然不错，但如果你不打算使用蓝牙或 Wi-Fi，树莓派 2 就非常适合入门。不过，35 美元的价格确实诱人，所以如果你有意向，也完全可以考虑购买树莓派 3。如果你已经拥有树莓派 2，正在关注树莓派 3，那么请注意，树莓派 3 的外形与树莓派 2 完全相同，因此你现有的外壳也能适用于树莓派 3。此外，树莓派 3 与树莓派 2 完全兼容。

拿到树莓派后，就可以开始设置和编程了。下一节将介绍树莓派的设置和配置过程。

#### 入门指南

希望你已经注意到，以上清单中没有包含硬盘驱动器。如果没有硬盘驱动器，它如何启动和工作呢？问得好！要让树莓派工作，你需要一张 MicroSD 卡，如图 2-2 所示。

![A417852_1_En_2_Fig2_HTML.jpg](img/A417852_1_En_2_Fig2_HTML.jpg)

图 2-2.
MicroSD 卡

你可以在任何地方买到 MicroSD 卡。图 2-2 中的卡片容量为 64GB，但实际上你并不需要这么大的容量。8GB 或 16GB 的卡片就完全够用了，而且在网上很容易找到。我的卡片是从亚马逊订购的：

[`www.amazon.com/SanDisk-Ultra-Micro-SDHC-16GB/dp/9966573445?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o01_s00`](http://www.amazon.com/SanDisk-Ultra-Micro-SDHC-16GB/dp/9966573445%26ie=UTF8%26psc=1%26redirect=true%26ref_=oh_aui_detailpage_o01_s00)

只需将卡片滑入树莓派背面的 MicroSD 卡插槽，如图 2-3 所示。

![A417852_1_En_2_Fig3_HTML.jpg](img/A417852_1_En_2_Fig3_HTML.jpg)

图 2-3.
将 MicroSD 卡插入树莓派

然而，MicroSD 卡上是空的，因此要开始使用树莓派并让它发挥作用，你需要在上面安装一个操作系统。对于树莓派，我们将安装 Windows 10 IoT 核心版。你需要一台带有 SD 或 MicroSD 卡插槽的电脑，然后将新卡插入插槽。

图中展示的树莓派都安装在外壳中。根据你订购树莓派的渠道，它可能不附带外壳，因此，如果你没有外壳，请务必采取防静电袋或手套等防护措施，以避免损坏主板上的电子元件。我是从亚马逊订购的这些透明外壳：

[`www.amazon.com/gp/product/B00MQLB1N6/ref=oh_aui_detailpage_o05_s00?ie=UTF8&psc=1`](http://www.amazon.com/gp/product/B00MQLB1N6/ref=oh_aui_detailpage_o05_s00%3Fie=UTF8%26psc=1)

在 SD 卡上安装任何操作系统之前，最好先对其进行格式化，有一个简单的工具可以完成这项工作。以下网站提供了一个便捷的实用程序，可以对各种类型的存储卡进行格式化：

[`www.sdcard.org/downloads/formatter_4/`](http://www.sdcard.org/downloads/formatter_4/)

向下滚动到页面底部，点击蓝色的“Download SD Formatter for Windows”链接。在最终用户许可协议页面上，向下滚动并点击“Accept”，然后下载将开始。解压缩安装文件并安装格式化工工具。安装完成后，运行该工具。它会找到你的 SD 卡。默认情况下会选中“快速格式化”，这没问题。点击“Format”。几秒钟后，你的 SD 卡就格式化完成了。



#### 安装 Windows IoT Core

根据你使用的是 Pi 2 还是 Pi 3，安装方式略有不同。我将先从 Pi 2 开始介绍。

##### Pi 2

在 Raspberry Pi 2 上安装 Windows 10 IoT Core 最简单的方法是通过安装 Microsoft IoT Core Dashboard，你可以从以下链接下载：

[`http://ms-iot.github.io/content/en-US/Downloads.htm`](http://ms-iot.github.io/content/en-US/Downloads.htm)

进入“下载和工具”页面后，只需点击那个大大的蓝色“获取 IoT Core Dashboard”按钮。这是一个小型的下载文件，因此不会花费太长时间。下载完成后，运行安装程序。安装过程也很快，完成后 IoT Dashboard 将自动启动。

在 IoT Dashboard 左侧，“设置新设备”选项应已自动选中，因此请点击主页上的蓝色“设置新设备”按钮，如图 2-4 所示。

![A417852_1_En_2_Fig4_HTML.jpg](img/A417852_1_En_2_Fig4_HTML.jpg)

图 2-4. Microsoft IoT Core Dashboard

在“设置新设备”页面上，确保设备类型设置为“Raspberry Pi 2”，并且已选择“适用于 Raspberry Pi 的 Windows 10 IoT Core”。在撰写本书时，适用于 Raspberry Pi 2 的 Windows 10 IoT Core 是唯一的选项，但未来可能会增加适用于 Raspberry Pi 3 的 Windows 10 IoT Core 选项。

不过，点击设备类型的下拉菜单会显示四个选项：Raspberry Pi、Minnowboard Max、Qualcomm Dragonboard 和自定义，这体现了 Microsoft 和 Windows 10 IoT Core 所支持的设备广度。

勾选“我接受软件许可条款”按钮，然后点击“下载并安装”按钮，如图 2-5 所示。

![A417852_1_En_2_Fig5_HTML.jpg](img/A417852_1_En_2_Fig5_HTML.jpg)

图 2-5. 在 Raspberry Pi 2 上设置 Windows 10 IoT Core

你可能会看到一个弹出窗口，提示你在此之前备份 SD 卡上的所有文件。点击“确定”。Dashboard 将烧录你的设备，然后将 Windows 10 IoT Core 下载并安装到 SD 卡上，如图 2-6 所示。

![A417852_1_En_2_Fig6_HTML.jpg](img/A417852_1_En_2_Fig6_HTML.jpg)

图 2-6. 为 Raspberry Pi 2 安装 Windows IoT Core

这可能需要几分钟时间，具体取决于你的网络连接速度，请耐心等待（见图 2-7）。

![A417852_1_En_2_Fig7_HTML.jpg](img/A417852_1_En_2_Fig7_HTML.jpg)

图 2-7. 将 Windows 10 IoT Core 安装到 MicroSD 卡上

当过程完成后，你的 SD 卡就准备好了，如图 2-8 所示。将其从电脑中取出，然后插入 Raspberry Pi 上的 MicroSD 卡槽中，如上图 2-3 所示。如果你想设置另一个设备，请点击“设置另一台设备”按钮；否则，关闭 IoT Dashboard。

![A417852_1_En_2_Fig8_HTML.jpg](img/A417852_1_En_2_Fig8_HTML.jpg)

图 2-8. 完成过程

至此，你已经准备好连接并启动你的 Raspberry Pi 了。

请参阅下一节了解 Pi 3 的设置。

##### Pi 3

当你读到这部分内容时，或许已经可以通过 Dashboard 来安装 Windows 10 IoT Core 了。不过，本节将介绍另一种方法，因为目前这是将 Windows 10 IoT Core 安装到 Pi 3 上的唯一途径。此外，这种方法也能让你很好地了解 Raspberry Pi NOOBS（全新开箱即用软件）。

首先，前往 Raspberry Pi 官方网站下载 NOOBS：

[`www.raspberrypi.org/help/noobs-setup/`](http://www.raspberrypi.org/help/noobs-setup/)

点击“Download Zip”链接下载“Offline and Network Install”版本。在撰写本书时，NOOBS 的当前版本是 1.9。将 zip 文件解压到一个文件夹，然后将所有内容拖拽到你的 MicroSD 卡上。复制完成后，安全移除 SD 卡，然后将其插入你的 Raspberry Pi。

插入键盘、鼠标、视频线和以太网线，然后通过将 Raspberry Pi 连接到电脑（使用 USB 转 Micro-USB 线）或电源适配器来为其供电。当 Pi 启动时，你将看到如图 2-9 所示的屏幕。该屏幕显示了 Raspberry Pi 支持的所有操作系统，以及你可以安装到 SD 卡上的系统。选择“Windows 10 IoT Core”选项。

![A417852_1_En_2_Fig9_HTML.jpg](img/A417852_1_En_2_Fig9_HTML.jpg)

图 2-9. 运行 NOOBS 为 Raspberry Pi 3 安装 Windows 10 IoT Core

点击“Install”。系统将弹出一条警告，提示你将要安装所选操作系统，并覆盖 SD 卡上的所有现有数据。此时 NOOBS 将开始准备操作系统分区以在 SD 卡上使用，然后启动 Windows 10 IoT Core 的安装过程。

如果你是第一次执行此过程，系统会要求你提供 Microsoft 帐户登录凭据并加入 Microsoft 预览体验计划。登录后，你将看到一个屏幕，要求选择 Windows 10 IoT Core 版本。你可能会看到两个版本：

- Windows 10 IoT Core
- Windows 10 IoT Core Insider Preview

如果在 Pi 2 上安装，请选择 Windows 10 IoT Core。如果在 Pi 3 上安装，请选择 Windows 10 IoT Core Insider Preview。

确认你要安装操作系统的设备（Raspberry Pi），然后点击“Confirm”，接着点击“Download Now”按钮。你需要接受许可协议，因此请点击“Yes”。随后，操作系统将被下载并安装到你的 SD 卡上。根据你的网络连接速度，这可能需要几分钟时间。下载完成后，你将看到一个确认对话框。点击“OK”以重新启动你的设备。设备重启后，你将看到 Windows 启动屏幕，随后是“设备信息”页面。

现在，你已经准备好开始使用设备并生成一些数据了。


  
#### 生成数据  

所有设备，包括树莓派，都可以在许多不同的环境和场景中使用。本示例将使用一个简单的温湿度传感器来生成数据。在本示例中，我同时使用了`DHT11`传感器和`DHT22`传感器。你还需要一块面包板和跳线。我从 SunFounder 订购了一套传感器套件，其中包含总共 37 个模块，包括`DHT11`传感器，以及面包板和跳线。我是从这里购买的：  

[`www.amazon.com/SunFounder-Sensor-Kit-Raspberry-Extension/dp/B00P66XRNK?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o04_s00`](http://www.amazon.com/SunFounder-Sensor-Kit-Raspberry-Extension/dp/B00P66XRNK?ie=UTF8%26psc=1%26redirect=true%26ref_=oh_aui_detailpage_o04_s00)  

你也可以单独订购一个`DHT22`温湿度传感器，我是从 PrivateEyePi 订购的，网址是：[`http://ha.privateeyepi.com/store/index.php?route=product/product&product_id=84&search=dht22`](http://ha.privateeyepi.com/store/index.php?route=product/product%26product_id=84%26search=dht22)。  

有了这些材料后，我按照图 2-10 所示连接了树莓派 3 和传感器。  

![A417852_1_En_2_Fig10_HTML.jpg](img/A417852_1_En_2_Fig10_HTML.jpg)  

图 2-10. 将`DHT11`传感器连接到树莓派  

为了正确连接，我遵循了 SunFounder 套件中`DHT11`传感器的说明，以及树莓派的相应引脚映射，具体参见：  

[`https://ms-iot.github.io/content/en-US/win10/samples/PinMappingsRPi2.htm`](https://ms-iot.github.io/content/en-US/win10/samples/PinMappingsRPi2.htm)  

根据 SunFounder 套件中`DHT11`传感器的说明，右侧引脚为地线，中间引脚为电源，左侧引脚为信号线（即数据线）。因此，按照上述链接中的引脚映射以及 SunFounder 套件的说明，棕色线（我的地线）从传感器的右侧引脚连接到树莓派的引脚 6。红色线（我的电源线）从传感器的中间引脚连接到树莓派的引脚 2（5 伏电源），绿色线（我的数据线）从传感器的左侧引脚连接到树莓派的引脚 4（`GPIO`）。  

现在开始编写代码，让树莓派和传感器执行任务。请执行以下步骤：  

1. 打开 Visual Studio 2015，转到“文件” ➤ “新建” ➤ “项目”。在模板中选择“Windows” ➤ “通用” ➤ “空白应用（通用 Windows）”。选择保存项目的位置，然后点击“确定”按钮。  
2. 从[`https://github.com/porrey/dht/tree/master/source/Windows%2010%20IoT%20Core/DHT%20Solution/Sensors.Dht`](https://github.com/porrey/dht/tree/master/source/Windows%2010%20IoT%20Core/DHT%20Solution/Sensors.Dht)下载 DHT 传感器的源代码，并将`Sensors.DHT`项目添加到你的解决方案中。  
3. （可选）DHT 库最近已作为 Nuget 包添加到 Nuget.org 中。因此，你可以通过在包管理器控制台窗口中运行命令`Install-Package Dht`来添加 DHT 传感器库。  
4. 将`Sensors.DHT`项目的引用添加到刚刚创建的项目中。  
5. 接下来，为你的项目添加 Windows 10 IoT 扩展（适用于 UWP）的引用。为此，右键单击解决方案资源管理器中的“引用”节点，选择“添加”。从左侧的树形菜单中选择“通用 Windows” ➤ “扩展”，然后选择“Windows 10 IoT 扩展（适用于 UWP）”，点击“确定”按钮。  
6. 接着，使用 Nuget 将`Microsoft.Azure.Devices.Client`包添加到你的项目中。  
7. 在`MainPage.xaml.cs`文件的顶部，添加以下导入语句：  

```    
using Sensors.Dht;
using Microsoft.Azure.Devices.Client;
using Windows.Devices.Gpio;
using System.Text;
```

8. 添加以下常量和变量：  

```
private const int DHTPIN = 4;
private IDht dht = null;
private GpioPin dhtPin = null;
private DispatcherTimer sensorTimer = new DispatcherTimer();
```

9. 在`MainPage()`构造函数中添加以下代码：  


```csharp
dhtPin = GpioController.GetDefault().OpenPin(DHTPIN, GpioSharingMode.Exclusive);
dht = new Dth11(dhtPin, GpioPinDriveMode.Input);
sensorTimer.Interval = TimeSpan.FromSeconds(1);
sensorTimer.Tick += sensorTimer_Tick;
sensorTimer.Start();
```

10. 在类中添加以下方法：

```csharp
private void sensorTimer_Tick(object sender, object e)
{
    readSensor();
}

private async void readSensor()
{
    DhtReading reading = await dht.GetReadingAsync().AsTask();
    if (reading.IsValid)
    {
        double temp = ConvertTemp.ConvertCelsiusToFahrenheit(reading.Temperature);
        string message = "{\"temperature\" :" + temp.ToString() + ", \"humidity\":" + reading.Humidity.ToString() + "}";
        listBox.Items.Add(message.ToString());
    }
}
```

11. 接下来，添加以下类：

```csharp
static class ConvertTemp
{
    public static double ConvertCelsiusToFahrenheit(double c)
    {
        return ((9.0 / 5.0) * c) + 32;
    }
}
```

12. 现在打开 `MainPage` 并在窗体中添加一个 `ListBox`。这样做只是为了在部署到树莓派时，能直观地看到数据正在返回。
13. 接下来，需要将解决方案部署到你的树莓派上。在 Visual Studio 中，从工具栏将解决方案平台设置为 `ARM`，目标设备设置为 `Remote Machine`（远程计算机），如图 2-11 所示。

![A417852_1_En_2_Fig11_HTML.jpg](img/A417852_1_En_2_Fig11_HTML.jpg)

图 2-11. 运行应用程序以发布到树莓派

14. 双击“解决方案资源管理器”中的 `Properties` 节点打开项目属性，并导航到调试设置。
15. 在 `Remote machine`（远程计算机）文本框中，需要输入树莓派的 IP 地址/名称。为此，请单击 `Find`（查找）按钮，稍等片刻让 Visual Studio 搜索你的设备。你的树莓派应该会显示在 `Auto Detected`（自动检测）部分。单击你的树莓派，然后点击 `Select`（选择）按钮。如果设备没有显示，它的名称应该是 `minwinpc`，请输入此值。
16. 按下 `Remote Machine`（远程计算机）旁边的绿色播放按钮，或按 `F5` 键来生成并将解决方案部署到你的树莓派。你的设备现在应该开始发送温度和湿度读数，如图 2-12 所示。

![A417852_1_En_2_Fig12_HTML.jpg](img/A417852_1_En_2_Fig12_HTML.jpg)

图 2-12. 温度和湿度结果

默认情况下，DHT11 传感器返回的温度单位为摄氏度。因此，代码中提供了将其转换为华氏度的方法。如果你对摄氏度没有异议，请注释掉 `listbox.Items.Add` 调用上方的两行代码，然后取消对第一行 `string message` 的注释。

如果你使用的是 DHT11 传感器，上述代码同样适用。你只需将下面这一行代码中的 DHT11 改为 DHT22 即可：

```csharp
dht = new Dht22(dhtPin, GpioPinDriveMode.Input);
```

我还想指出上面使用的一行代码：

```csharp
private const int DHTPIN = 4;
```

请注意，DHT 引脚被设置为 4。如上所述，绿色的线（我的数据线）从传感器的左侧引脚连接到树莓派的引脚 4（GPIO），因此我指定了从中获取数据的引脚。

在此示例中，安装 Nuget 包 `Microsoft.Azure.Devices.Client` 并不是必需的，但它将在后续章节中与本示例一起发挥作用，因此我们最好提前准备好。该包为向 Azure IoT 中心发送消息提供设备支持，这将在下一章中讨论。

为了让温度波动以模拟故障（传感器故障或实际温度不稳定），我拿了一个吹风机和一个压缩空气罐，交替向传感器吹气，使温度上升和下降。说实话，对于这个示例，你并不需要面包板。为了简化操作，你可以直接使用相同的引脚配置，通过导线将传感器直接连接到树莓派。

有关树莓派的更多信息，请访问 [`www.raspberrypi.org/`](http://www.raspberrypi.org/)。

在继续介绍 Tessel 之前，下一节将讨论一款被誉为“树莓派的终极配料”的设备！

#### FEZ HAT

上一节使用了面包板、导线和 DHT22 传感器，通过树莓派生成数据。这意味着需要了解设备上的引脚布局才能正确连接传感器。如果你需要连接多个传感器，这会很有用，但通过 FEZ HAT 有一种更简单的方法，如图 2-13 所示。

![A417852_1_En_2_Fig13_HTML.jpg](img/A417852_1_En_2_Fig13_HTML.jpg)

图 2-13. FEZ HAT

FEZ（快速简单）HAT 是一款简单的设备，只需放置在树莓派的顶部即可，如图 2-14 所示，并且包含多种功能：

*   温度传感器
*   光照传感器
*   加速度计
*   两个伺服电机接口

![A417852_1_En_2_Fig14_HTML.jpg](img/A417852_1_En_2_Fig14_HTML.jpg)

图 2-14. 带有树莓派的 FEZ HAT

有关功能和特性的完整列表，请访问 [`www.ghielectronics.com/catalog/product/500`](http://www.ghielectronics.com/catalog/product/500)。

使用 FEZ HAT 非常简单。第一步是从 Nuget 安装驱动程序。虽然代码非常相似，但你可以继续创建一个新的空白 UWP 应用，并在包管理器控制台中运行以下命令来安装适当的 FEZ HAT 驱动程序：

```
Install-Package GHIElectronics.UWP.Shields.FEZHAT
```

包安装完成后，在 `MainPage` 窗体的 `using` 部分添加以下语句：

```csharp
using GHIElectronics.UWP.Shields;
using Newtonsoft.Json;
```

在开始添加代码之前，请打开 `MainPage` 并在窗体中添加一个 `ListBox`，类似于你在上一节中所做的。并且，就像你在上一个示例中所做的那样，你需要在项目中添加对 Windows 10 IoT Extensions for UWP 的引用。为此，右键单击解决方案资源管理器中的引用节点，选择 `Add`（添加）。从左侧树中选择 `Universal Windows` ➤ `Extensions`，然后选择 `Windows 10 IoT Extensions for UWP`，点击 `Ok`（确定）按钮。

接下来，在 `MainPage` 的后台代码中，在 `MainPage()` 构造函数上方添加以下语句：

```csharp
private FEZHAT hat;
private DispatcherTimer timer;
private bool next;
```

将以下内容添加到 `MainPage()` 构造函数中：

```csharp
this.SetupHat();
```

接下来，添加 `SetupHat()` 方法：

```csharp
private async void SetupHat()
{
    this.hat = await FEZHAT.CreateAsync();
    this.timer = new DispatcherTimer();
    this.timer.Interval = TimeSpan.FromSeconds(1);
    this.timer.Tick += this.Timer_Tick;
    this.timer.Start();
}
```

接下来，添加 `Time_Tick()` 方法：

```csharp
private void Timer_Tick(object sender, object e)
{
    readSensor();
}
```

最后，添加 `readSensor()` 方法：

```csharp
private async void readSensor()
{
    var light = this.hat.GetLightLevel();
    // 温度传感器
    var temp = this.hat.GetTemperature();
    double ftemp = ConvertTemp.ConvertCelsiusToFahrenheit(temp);
    System.Diagnostics.Debug.WriteLine("Temperature: {0} °C, Light {1}", ftemp.ToString("N2"), light.ToString("N2"));
    string message = "{\"temperature\" :" + temp.ToString() + "}";
    //发送到列表框中
    listBox.Items.Add(message);
}
```

同样，添加 `ConvertTemp` 类，以便将 FEZ HAT 返回的温度转换为华氏度。

以下是为您提供的完整代码清单：

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;
using GHIElectronics.UWP.Shields ;
// 空白页项模板在 http://go.microsoft.com/fwlink/?LinkId=402352&clcid=0x409 有说明
namespace App1
{
/// 
/// 可独立使用或导航到 Frame 内的空白页。
/// 
public sealed partial class MainPage : Page
{
private FEZHAT hat;
private DispatcherTimer timer;
private bool next;
public MainPage()
{
this.InitializeComponent();
this.SetupHat();
}
private async void SetupHat()
{
this.hat = await FEZHAT.CreateAsync();
this.timer = new DispatcherTimer();
this.timer.Interval = TimeSpan.FromSeconds(1);
this.timer.Tick += this.Timer_Tick;
this.timer.Start();
}
private void Timer_Tick(object sender, object e)
{
readSensor();
}
private async void readSensor()
{
var light = this.hat.GetLightLevel();
// 温度传感器
var temp = this.hat.GetTemperature();
double ftemp = ConvertTemp.ConvertCelsiusToFahrenheit(temp);
System.Diagnostics.Debug.WriteLine("温度: {0} °C, 光照 {1}", ftemp.ToString("N2"), light.ToString("N2"));
string message = "{\"temperature\" :" + temp.ToString() + "}";
//发送到 listBox
listBox.Items.Add(message);
}
}
static class ConvertTemp
{
public static double ConvertCelsiusToFahrenheit(double c)
{
return ((9.0 / 5.0) * c) + 32;
}
}
}
```

这段代码将数据发送到 `ListBox`。这是确保你的 `FEZ HAT` 正常工作的好方法。工作正常后，注释掉 `//send to Azure` 注释下方的三行代码并重新运行。上面的代码同样获取了光照传感器信息，但并未显示。你可以自由修改代码来显示光照数据。

要运行此应用程序，你需要按照同样的简单步骤将 Raspberry Pi 的 IP 地址或名称添加到项目中。只需在解决方案资源管理器中点击“属性”节点，进入调试设置，输入 IP 地址并点击“选择”即可。确保输出设置为“远程机器”，如图 2-11 所示，然后编译并运行项目！你应该能看到 `ListBox` 中每一秒都会显示一次温度。

在第 4 章中，你将修改这两个示例，将数据保存到 Azure IoT 中心。但首先，让我们用 Tessel 来完成同样的操作。

#### Tessel

Tessel 板是一个由 Tessel Project 驱动的开源社区项目。Tessel 的目标是用于物联网设备的开发和教学。最近发布的 Tessel 2 如图 2-15 所示，于 2016 年 3 月出货。与 Raspberry Pi 相比，它体积更小，性能稍弱，但仍然功能强大，是物联网开发的绝佳选择。在图 2-15 中，左侧的设备是气候模块，将用于收集温度数据，这与使用 Raspberry Pi 时所做的类似。

![A417852_1_En_2_Fig15_HTML.jpg](img/A417852_1_En_2_Fig15_HTML.jpg)

图 2-15. 带气候传感器的 Tessel 2

Tessel 2 新增了改进的 Wi-Fi、一个以太网接口、两个 USB 端口以及对 Node.js 的支持（而 Tessel 1 基于 JavaScript）。Tessel 使用 Node.js 作为其首选语言，但未来应支持 Python 和 Rust。

让我们开始吧。对于这些示例，你可以使用任何代码编辑器。两个流行的编辑器是 Visual Studio Code（[`https://code.visualstudio.com/`](https://code.visualstudio.com/)）或 Notepad++（[`https://notepad-plus-plus.org/`](https://notepad-plus-plus.org/)）。我将使用 Visual Studio Code。

在插入 Tessel 之前，请下载以下内容：

*   从 [`https://nodejs.org/download/release/v4.4.4/`](https://nodejs.org/download/release/v4.4.4/) 下载 Node.js 4.4.4 版本
*   从 [`http://zadig.akeo.ie/`](http://zadig.akeo.ie/) 下载 Zadig USB 驱动安装程序

下载完成后，运行 Node.js 安装程序。安装完成后你可能不需要重启，但为了保险起见，重启一下也无妨。接下来，插入你的 Tessel。你的 Tessel 附带了一根 USB 电源线。连接 Tessel 为其供电，Tessel 上会亮起蓝光。

接着，运行 Zadig USB 工具，该工具将安装通用 USB 驱动，例如 WinUSB。Zadig 工具启动后，接受所有默认设置，只需点击安装按钮。安装只需要几秒钟。安装完成后，关闭 Zadig 工具。

以管理员身份打开命令提示符，在命令提示符下输入以下命令来安装 Tessel 驱动：

```
npm install i -g t2-cli
```

输出将类似于图 2-16。

![A417852_1_En_2_Fig16_HTML.jpg](img/A417852_1_En_2_Fig16_HTML.jpg)

图 2-16. 设置 Tessel 环境

Tessel 驱动安装完成后，输入以下命令并按回车。此命令将列出你的 Tessel 以及通过 Wi-Fi 和 USB 连接的任何其他 Tessel 设备。

```
t2 list
```

如图 2-17 所示，你的 Tessel 应被列出，并注明已通过 USB 连接。接着，输入以下命令并按回车：

![A417852_1_En_2_Fig17_HTML.jpg](img/A417852_1_En_2_Fig17_HTML.jpg)

图 2-17. 配置 Tessel 2

```
t2 provision
```

`provision` 命令授权你的计算机通过 SSH 访问已连接的 Tessel 2 并推送代码。如图 2-17 所示，配置过程会为 Tessel 认证生成公钥和私钥。

如果你不喜欢 Tessel 的名称，可以通过输入 `t2 rename` 并指定新名称来重命名。例如：

```
t2 rename "新名称"
```

执行 `t2 update` 可更新 Tessel 的固件，随时执行 `npm install i -g t2-cli` 会检查并更新 Tessel 驱动。

是时候开始实际工作了。关闭 Tessel 电源，然后将气候传感器插入 Tessel 的 A 端口，确保电气元件朝上。重新插入 Tessel。在你的硬盘上创建一个目录，并在命令提示符中导航到该目录。通过执行以下命令安装气候传感器驱动：

```
npm install climate-si7010
```

接下来，打开 Visual Studio Code 或你喜欢的文本编辑器，输入以下代码：


`var tessel = require('tessel');`
`var climatelib = require('climate-si7020');`
`var climate = climatelib.use(tessel.port['A']);`
`climate.on('ready', function () {`
`console.log('Connected to climate module');`
`// 无限循环`
`setImmediate(function loop () {`
`climate.readTemperature('f', function (err, temp) {`
`climate.readHumidity(function (err, humid) {`
`console.log('Degrees:', temp.toFixed(4) + 'F', 'Humidity:', humid.toFixed(4) + '%RH');`
`setTimeout(loop, 300);`
`});`
`});`
`});`
`});`
`climate.on('error', function(err) {`
`console.log('error connecting module', err);`
`});`

上述代码每秒循环一次，从插入 Tessel 的传感器获取温度和湿度读数。有几点需要指出。代码的前三行指定了后续代码需要 Tessel 和气候驱动程序，并且气候传感器已插入 Tessel 的 A 端口。

将文件保存为 `climate.js`，然后在之前用于进入上述创建目录的同一命令提示符中，键入以下内容并按 Enter：

```
t2 run climate.js
```

`t2 run` 命令会查找已连接的 Tessel，编译代码（本例中为 `climate.js`），然后将代码部署到 Tessel 并运行，如图 2-18 所示。

![A417852_1_En_2_Fig18_HTML.jpg](img/A417852_1_En_2_Fig18_HTML.jpg)

**图 2-18.** 从 Tessel 2 接收温度和湿度数据

恭喜，您已成功启动并运行 Tessel。与之前的两个示例一样，第 4 章还将修改此示例，以便将数据发送到 Azure。

有关 Tessel 的更多信息，请访问 [`https://tessel.io/`](https://tessel.io/) 。

大数据和物联网关乎对海量数据的收集、处理、分析以及获取宝贵见解。请记住，三个 V 中的两个是数据量和数据速度。因此，想象一下，不是一块，而是成百上千块此类开发板在生成数据。

### 本章小结

本章重点介绍了两种不同的数据生成设备：Raspberry Pi 和 Tessel。首先，我向您逐步介绍了如何在 Pi 2 和 Pi 3 上安装 Windows 10 IoT Core，然后带您了解了使用 Pi 和温度传感器生成数据的示例。接着是使用 Tessel 开发板的类似示例，以展示微软对开源技术的支持。

下一章将介绍 Microsoft Azure IoT 中心及其在物联网服务体系中的重要性。

