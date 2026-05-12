# z/OS 客户系统用户

供应商文档提供了如何为 `z/OS` 客户系统创建基础用户的信息。然而，为了最大化所创建环境的潜力，需要对用户进行一些配置更改。

## 内存分配

对用户的第一个更改是内存分配。为了确定合适的值，必须分析整个虚拟化大型机环境。物理硬件构建时具有特定容量的内存。此内存由 Linux 主机、模拟器、`z/VM` 主机和 `z/OS` 客户系统使用。所有分配的总和不能超过 PC 中安装的物理内存。

图 5-15 展示了所创建环境中每个组件可能的内存分布情况。在此示例中，物理服务器安装了 `64GB` 内存。模拟器分配了 `56GB`，为 Linux 主机保留了 `8GB`。模拟器运行着一个 `z/VM` 系统，该系统管理着三个客户系统和多个服务机器。分配给服务机构的内存量总计 `12GB`（每个 `CF` 机器 `2GB`，其他服务机构 `8GB`）。`z/OS` 客户机器的内存定义分别为 `12GB`、`12GB` 和 `8GB`，总计 `32GB`。所有这些内存分配的总和为 `44GB`，为模拟器和 `z/VM` 操作系统自身需求或分配给新的 `z/VM` 用户留下了 `12GB`。

![9781430264309_Fig05-15.jpg](img/9781430264309_Fig05-15.jpg)

图 5-15 包含 `z/VM` 主机的虚拟化大型机环境示例内存分配

对于 图 5-15 中展示的用户 `MV11`，其内存分配为 `12GB`。定义用户标识和用户 `MV11` 内存分配的语句示例如下：

```
USER MV11 MV11 12000M 12000M ABCDEFG
```

## 网络连接

下一个修改是将虚拟机连接到按 图 5-7 所示方式创建的虚拟交换机。将网络连接添加到客户用户并连接到虚拟交换机的定义如 图 5-16 所示。该语句定义了到虚拟交换机 `VMSWITCH` 的连接。客户系统将建立到设备地址 `0400` 的连接，并将模拟一个 `QDIO` 接口。它还将为客户系统提供三个 NIC 连接，起始地址为 `0400`，结束地址为 `0402`。

![9781430264309_Fig05-16.jpg](img/9781430264309_Fig05-16.jpg)

图 5-16 `z/VM` 客户用户的网络定义

## CTC 设备配置

许多在传统大型机环境中运行的产品仍然使用 `CTC` 设备进行通信。供应商提供的基础用户定义可能不包含创建与其他系统 `CTC` 连接的语句。如前所述，`z1090` 软件的 `CTC` 功能使虚拟环境中的系统能够与其他虚拟环境中的系统进行通信。在以下示例中，创建的 `CTC` 设备被定义为与同一大型机虚拟环境中的其他系统进行通信。图 5-17 展示了 `awsctc` 语句的示例，这些语句可能被添加到需要在所有系统之间进行 `CTC` 通信的三个 `z/OS` 客户系统配置的设备映射中。此设备映射在每个系统之间定义了两个 `CTC`。请注意，此设备映射使用关键字 `localhost` 而不是 IP 地址。这告诉模拟器在本地路由信息，而不是使用网络连接将数据发送到外部源。每个定义后面还跟有一个注释，映射出连接关系，以清晰说明连接的创建方式。虽然这不是必需的，但建议这样做以帮助调试连接问题。

![9781430264309_Fig05-17.jpg](img/9781430264309_Fig05-17.jpg)

图 5-17 `awsctc` 管理器的 `CTC` 定义

在 图 5-17 所示的设备映射中，每个用户将有四个 `CTC` 定义来创建将要使用的虚拟 `CTC` 路径。每个用户将定义一对 `CTC`，用于与 `z/VM` 客户环境中的其他用户通信。

图 5-18 展示了可添加到用户 `MV11` 用户目录中的 `CTC` 语句示例。在此示例中，`DEDICATE` 语句上列出的第一个地址是虚拟地址，将赋予用户 `MV11` 用于访问 `CTC` 设备。第二个地址是 `z/VM` 将用于通信的真实地址。在虚拟系统启动并将更改保存到用户目录后，这些设备便可供用户 `MV11` 控制的 `z/OS` 客户系统使用。

![9781430264309_Fig05-18.jpg](img/9781430264309_Fig05-18.jpg)

图 5-18 用户 `MV11` 的 `CTC` 定义

## CF 连接

还需要在用户定义中添加一个 `CF` 连接。图 5-19 展示了使用 `SPECIAL` 控制为用户 `MV11` 添加连接的 `CF` 定义示例。在此图中，`CFAC1` 和 `CFAC2` `CF` 机器被添加到用户 `MV11` 的定义中。下次客户系统启动时，它将能够访问 `CF` 机器。需要使用新 `CF` 机器的每个客户都需要更新，以便能够通过 `CF` 进行通信。

![9781430264309_Fig05-19.jpg](img/9781430264309_Fig05-19.jpg)

图 5-19 用户 `MV11` 的 `CF` 连接

## DASD 卷链接

先前创建了一个代理用户，以便在客户系统之间轻松共享 DASD 卷。为了使其中一个 `z/OS` 客户系统能够使用这些卷，必须创建一个 `LINK` 语句。图 5-20 显示了一个 `LINK` 语句示例。在此示例中，附加到用户 `ZPRXY` 的卷 `0C00` 正在被链接到此用户，虚拟地址为 `0C00`。对于代理用户当前附加的、客户系统需要访问的每个卷，都必须将相应的 `LINK` 语句添加到用户定义中。

![9781430264309_Fig05-20.jpg](img/9781430264309_Fig05-20.jpg)

图 5-20 `LINK` 语句示例



`MDISK` statement is one of several methods provided by z/VM to add DASD volumes that are accessible only to the user currently being defined. Figure 5-21 shows an example `MDISK` statement that can be used to define a volume for exclusive use by the guest system being updated. This statement defines a full-pack minidisk at device address `1AB0`, corresponding to a DASD volume with volume label `PAG100`. The last three parameters in the definition are the passwords to access the volume. To indicate that this volume is for local system access only, the password has been set to the system name `MV11`.

![9781430264309_Fig05-21.jpg](img/9781430264309_Fig05-21.jpg)

**Figure 5-21.** `MDISK` statement example

## Configuring z/VM Performance Monitor

As part of a standard z/VM installation, IBM provides a performance monitoring service machine. By default, this service machine is named `PERFSVM`. This service machine provides critical information about the current activity of the z/VM system. It offers details on current CPU usage, memory usage, I/O for network and storage devices, as well as individual users and service machines. The `PERFSVM` machine can also be configured to allow data access via a web interface.

For detailed information on installing and customizing the `PERFSVM` service machine, please refer to the IBM documentation. It is highly recommended to install this machine, not only as a tool for troubleshooting performance issues but also as a mechanism for analyzing system performance and predicting problems.

## Conclusion

The vendor-provided z/VM environment offers many advantages over a single-tier system or a single multiprocessor environment running on a single Linux host. However, it may not meet the needs of many use cases. To address the limitations of the basic configuration, several modifications can be made to the z/VM architecture to achieve higher scalability and flexibility.

By updating the supplied service machines (such as `CF` and virtual switches), the base system becomes more flexible in its use of hardware resources such as network connections and memory. Adding more paging and spooling capacity can prevent potential performance issues that might arise from volumes reaching 100% utilization. Data sharing becomes easier by modifying DASD volume allocations assigned to defined z/OS guests, while the management of DASD volumes assigned to guest systems is also simplified.

## Case Study

### Case 1: Single Laptop System for Mainframe Developers

This use case does not require a z/VM host.

### Case 2: Server-class Machine Hosting Multiple Mainframe Systems for Software QA Testing

Now that the Linux host and `z1090` installation have been tested with the base z/OS environment, we must begin building the required environment based on the use case. The required environment is a z/VM host running three z/OS guest systems. Most DASD volumes need to be shared between the systems to facilitate collaboration among team members. Although not critical currently, it has been determined that a `CCF` should be created and `CTC` defined for each system to allow quick access to these features should requirements change. By design, a virtual switch will also be created to allow all three z/OS guest systems to access the network.

Before making changes, move the existing z/OS configuration to a temporary location on the Linux host in case the files are needed again. This includes DASD files and device maps. After moving the z/OS environment, create a new directory on the `/zDATA` filesystem and mark it as `/zDATA/zVM`. The vendor-provided z/VM DASD files are decompressed and moved to the `/zDATA/zVM` filesystem. This will help quickly identify any DASD files specific to the z/VM operating system.

Create a new device map based on the new DASD files provided by the vendor and the requirements of the virtualized mainframe environment. This device map is placed in the root of the `/zDATA` filesystem and created with the name `zuser1_map` to match the user ID that will operate the virtual environment. After creating the device map, perform an initial program load (IPL) of the z/VM system and verify it. The basic framework of the device map is as follows:

#### `[system]` Section

```
[system]
memory 56000m
3270port 3270
processors 3 cp cp cp
```

#### `[manager]` Section for `aws3274`

```
[manager]
name aws3274 0002
device 0700 3279 3274 mastcon
device 0701 3279 3274
device 0702 3279 3274
device 0703 3279 3274
device 0704 3279 3274
device 0705 3279 3274
device 0706 3279 3274
device 0707 3279 3274
device 0708 3279 3274
device 0709 3279 3274
device 070A 3279 3274
device 070B 3279 3274
device 070C 3279 3274
device 070D 3279 3274
device 070E 3279 3274
device 070F 3279 3274
```

#### `[manager]` Section for `awsckd`

```
[manager]
name awsckd 0100
device 0200 3390 3990 /zDATA/zVM/v610res
device 0201 3390 3990 /zDATA/zVM/v610w01
device 0202 3390 3990 /zDATA/zVM/v610w02
device 0203 3390 3990 /zDATA/zVM/v610pag
device 0204 3390 3990 /zDATA/zVM/v610spl
device 0205 3390 3990 /zDATA/zVM/vprodpk
device 0206 3390 3990 /zDATA/zVM/vsbims1
device 0207 3390 3990 /zDATA/zVM/vsbims2
device 0208 3390 3990 /zDATA/zVM/vsbims3
device 0209 3390 3990 /zDATA/zVM/vvtampk
```

#### `[manager]` Sections for `awsosa`

```
[manager]
name awsosa 0300 --path=F0 --pathtype=OSD
device 0400 osa osa --unitadd=0
device 0401 osa osa --unitadd=1
device 0402 osa osa --unitadd=2

[manager]
name awsosa 0301 --path=F1 --pathtype=OSD
device 0500 osa osa --unitadd=0
device 0501 osa osa --unitadd=1
device 0502 osa osa --unitadd=2

[manager]
name awsosa 0302 --path=F2 --pathtype=OSD
device 0600 osa osa --unitadd=0
device 0601 osa osa --unitadd=1
device 0602 osa osa --unitadd=2
```

#### `[manager]` Section for `awsctc`

```
[manager]
name awsctc 0075
device 1E20 3088 3088 ctc://localhost:8000/2E40
device 1E21 3088 3088 ctc://localhost:8001/3E40
device 2E20 3088 3088 ctc://localhost:8002/1E40
device 2E21 3088 3088 ctc://localhost:8003/3E41
device 3E20 3088 3088 ctc://localhost:8004/1E41
device 3E21 3088 3088 ctc://localhost:8005/2E41
device 2E40 3088 3088 ctc://localhost:8000/1E20
device 3E40 3088 3088 ctc://localhost:8001/1E21
device 1E40 3088 3088 ctc://localhost:8002/2E20
device 3E41 3088 3088 ctc://localhost:8003/2E21
device 1E41 3088 3088 ctc://localhost:8004/3E20
device 2E41 3088 3088 ctc://localhost:8005/3E21
```

As a precaution against potential performance issues caused by z/VM system resource problems, a second spool volume and a paging volume were added to the system. New `3390` model `9` DASD files were created using the `alcckd` command, and the device map was then updated to include these new volumes at the next simulator restart. The following commands create the DASD files:

```
alcckd /zDATA/zVM/PAG001 -d3390-9
alcckd /zDATA/zVM/SPOOL1 -d3390-9
```

The following entries were added to the `awsckd` manager section of the `zuser1_map` device map.

```
device 0220 3390 3990 /zDATA/zVM/PAG001
device 0221 3390 3990 /zDATA/zVM/SPOOL1
```

After updating the device map, IPL the z/VM host. Following IBM's documentation on adding spool and paging volumes, initialize the new devices and add them to the z/VM system.

Once the new volumes are successfully added to the z/VM system, use `IPWIZARD` to connect the z/VM system to the local network. Run the utility and update the IP information and device information based on the configuration data provided by the local IT team. Then update the `system config` file to reflect the correct system name `VM01`. The system is subsequently restarted and the new configuration is verified.



打开用户目录，确认 IBM 提供的虚拟交换机服务机器（`DTCVSW1` 和 `DTCVSW2`）已定义并可用。确认后，在 `system config` 文件末尾插入以下两行，以创建一个标签为 `VMSWITCH` 的虚拟交换机，并为其分配 MAC 前缀 `020001`：

```
DEFINE VSWITCH VMSWITCH RDEV 0500 0600
VMLAN MACPREFIX 020001
```

要完成 `z/VM` 虚拟交换环境的配置，需要在系统启动时自动启动虚拟交换机服务机器，并允许客户系统访问新的虚拟交换机。将以下五行添加到 `autolog` 的 `z/VM` 用户的 `profile exec` 中，以执行这些任务：

```
CP XAUTOLOG DTCVSW1
CP XAUTOLOG DTCVSW2
CP SET VSWITCH VMSWITCH GRANT MV11
CP SET VSWITCH VMSWITCH GRANT MV21
CP SET VSWITCH VMSWITCH GRANT MV31
```

网络配置完成后，打开用户目录以定义 CF 机器。两台 CF 机器分别标记为 `CFAC1` 和 `CFAC2`，控制台机器创建为 `CFCON`。为了优化使用 CF 机器系统之间的数据流，在机器定义中添加了 `QUICKDSP` 和 `SHARE` 参数。用户目录中定义的完整 CF 配置如图 5-22 所示。

![9781430264309_Fig05-22.jpg](img/9781430264309_Fig05-22.jpg)

图 5-22. 案例 2 的 CF 配置

在打开用户目录进行编辑时，创建了共享 DASD 的代理用户。虽然目前没有需要在客户系统之间共享的公共 DASD 卷，但还是创建了基础用户以备将来扩展。用户目录中的定义如图 5-23 所示。

![9781430264309_Fig05-23.jpg](img/9781430264309_Fig05-23.jpg)

图 5-23. 代理用户定义

接下来要定义的是 `z/OS` 客户系统。在此配置中，计划为该环境部署三个 `z/OS` 客户系统：`MV11`、`MV21` 和 `MV31`。每个系统将分配 10GB 内存，并可扩展至 12GB。此外，还有一整套 CTC 定义用于连接所有系统，每个系统都将连接到 `z/VM` 系统定义的虚拟交换机。将创建基础 `z/OS` 系统并更新以预定义网络连接。每个 `z/OS` 客户系统将在地址 `0400` 处定义一个网络连接，因此连接到虚拟交换机的地址也必须为 `0400`。虽然使用供应商文档定义的基础用户定义来创建每个 `z/OS` 客户系统的大部分用户，但根据此虚拟化环境的设计所需的更新如下所示。需要在用户目录中添加或修改的语句如下：

```
***************************************************
*   z/OS GUEST SYSTEM MV11                        *
***************************************************
*
USER MV11 MV11 10000M 12000M ABCDEFG
MACH ESA
OPTION CFUSER TODOENABLE
. . . . .
SPECIAL 1400 MSGP CFAC1
SPECIAL 1500 MSGP CFAC2
DEDICATE 0E20 1E20
DEDICATE 0E21 1E21
DEDICATE 0E40 1E40
DEDICATE 0E41 1E41
NICDEF 0400 TYPE QDIO DEV 3 LAN SYSTEM VMSWITCH
. . . . .
***************************************************
*   z/OS GUEST SYSTEM MV21                        *
***************************************************
*
USER MV21 MV21 10000M 12000M ABCDEFG
MACH ESA
OPTION CFUSER TODOENABLE
. . . . .
SPECIAL 1400 MSGP CFAC1
SPECIAL 1500 MSGP CFAC2
DEDICATE 0E20 2E20
DEDICATE 0E21 2E21
DEDICATE 0E40 2E40
DEDICATE 0E41 2E41
NICDEF 0400 TYPE QDIO DEV 3 LAN SYSTEM VMSWITCH
. . . . .
***************************************************
*   z/OS GUEST SYSTEM MV31                        *
***************************************************
*
USER MV31 MV31 10000MV 12000M ABCDEFG
MACH ESA
OPTION CFUSER TODOENABLE
. . . . .
SPECIAL 1400 MSGP CFAC1
SPECIAL 1500 MSGP CFAC2
DEDICATE 0E20 3E20
DEDICATE 0E21 3E21
DEDICATE 0E40 3E40
DEDICATE 0E41 3E41
NICDEF 0400 TYPE QDIO DEV 3 LAN SYSTEM VMSWITCH
. . . . .
```

¹有关 `z/VM`、服务机器的使用以及用户目录的更多信息，请参阅 IBM `z/VM` 文档。

## 第 6 章

![image](img/frontdot.jpg)

### 为多服务器环境建立 DASD 存储库

本章讨论如何使用存储库及时提供软件更新。最佳实践详细说明了 DASD 存储库如何在运行大型机软件的大型分布式平台实验室中节省提供更新的时间和精力。

开发团队需要在既不影响其他用户也不被其他用户影响的环境中进行产品测试。本书介绍的在分布式平台上运行大型机软件的能力，为产品开发团队提供了一个理想的独立测试环境。通过直接连接到大型机 `zEnterprise` DASD 来访问操作系统和子系统的最新软件级别，将为测试提供更好的环境，但这种连接级别尚不可用。

一旦大型机 `zEnterprise` 软件对服务器可用，无论平台如何，使用等效软件级别的测试都将成为可能，团队对分布式环境的吸引力将显著增加。那些能从个性化环境中受益的人，非常希望拥有与大型机外观和感觉相同的环境。

随着越来越多的团队获得在分布式平台上使用大型机软件的能力，环境变得更加多样化。不同的团队对操作系统和子系统的版本和级别有不同的要求。由于服务器无法共享 DASD，因此需要一种解决方案来维护每台服务器上的软件级别。

### 构建在网络文件系统服务器上的 DASD 存储库

存储库提供了一个存放所有软件的地方。本地存储库有利于为单个服务器提供软件更新。如果没有存储库，每个软件服务级别都需要直接复制到每台服务器。

大型机 `zEnterprise` 和服务器之间的软件级别同化，为开发团队创造了一个熟悉的环境，无论他们是在大型机还是服务器上进行开发。

本章详细介绍了如何做出涉及存储库的部署解决方案的决策。

### 产品开发需求



软件开发需要最高水平的操作系统、子系统和集成软件产品。这些是产品得以正确开发、测试和认证的必要条件。例如，如果客户在某个特定操作系统级别报告了问题，产品团队可以确认产品测试是否在同一级别进行。了解并追踪产品开发和测试所处的精确环境至关重要。

研发团队各自拥有独特的环境要求，这些要求最适合于独立的专属设置，在此设置中，产品开发和测试不受限制。在大型共享虚拟环境中，由于开发和测试对资源的竞争过于激烈，导致测试结果失去意义和效用。然而，独立环境的建立通常成本过高。这两个限制因素阻碍了有效且高效的产品开发。

## 分布式平台上的 `zEnterprise` 可用性

当 `zPDT` 技术问世后，它提供了在分布式平台上运行大型机软件的能力。这种环境具有独特的特征，看起来就像一个独立的大型机处理器，并且该技术的实现很简单。分布式平台服务器提供了开发和测试环境，团队可以在其中完全控制系统，不受其他团队的干扰。

## 当前的软件级别

在分布式平台上进行开发和测试所需的环境，意味着需要升级所提供的软件，这对于任何操作系统软件（无论是针对大型机还是分布式平台）来说都是正常的。软件升级必须易于管理，然而，在单个 `zPDT` 服务器上维护供应商提供的大型机软件却并非易事。每台服务器都需要在不同软件级别上单独更新。即使只有两台服务器，对提供的软件进行维护也是一项繁重的任务。主要问题在于，每台服务器都是独立的，不共享任何资源，也无法直接连接到大型机 `zEnterprise` 托管的 `DASD`。

对当前软件级别的需求，引发了关于分布式平台支持的以下几个问题：

1.  如何管理服务器上不同的软件级别？
2.  如何处理每台服务器上的软件升级？
3.  需要多少人来进行更新和维护这些级别？
4.  是否有足够的需求来申请额外的人员？
5.  是否有其他解决方案？
6.  `zEnterprise` 软件许可证对分布式服务器是否有效？

如果最后一个问题的答案是肯定的，那么这个解决方案也能解决其他许多问题，原因如下：

*   大型机上的 IBM 软件会定期通过推荐的服务器升级 (`RSUs`) 进行维护。
*   分布式平台服务器上的操作系统级别 (`RSUs`) 可以与大型机 `zEnterprise` 上的相同。
*   通过利用大型机 `zEnterprise` 的 `RSUs`，管理单个软件级别所需额外人员的需求就被抵消了。

图 6-1 显示了大型机 `zEnterprise` 系统和分布式服务器上的操作系统 `RSUs` 是如何保持一致的。

![9781430264309_Fig06-01.jpg](img/9781430264309_Fig06-01.jpg)

图 6-1. 具有相同软件级别的大型机 `zEnterprise` 和分布式服务器

> **注：** IBM 推荐的服务器升级 (`RSUs`) 是定期提供的预防性服务和维护级别。

与使用大型机 `zEnterprise` 上维护的 `RSUs` 相关的问题包括：

*   IBM 实用程序提供了将卷移动到单个服务器的能力。虽然这个过程效果很好，但如果服务器实验室远离大型机，速度可能会很慢。
*   由于存在许多差异，包括 `DASD` 卷和数据集命名约定，大型机 `zEnterprise` 的 `RSUs` 无法替换所提供的操作系统卷。
*   在系统启动之前，需要更新 `PARMLIB` 和目录结构，以适应 `DASD` 卷、数据集命名和其他项目。

## 使用 `zEnterprise` 大型机软件的过程

需要从 `zEnterprise` 大型机软件中替换为分布式服务器提供的大型机软件。这涉及到操作两个环境中的主目录和用户目录，以确保所有数据集和产品都可用。

一旦将服务器重新配置为使用大型机 `zEnterprise` 操作系统，分布式实验室环境就可以开始运行与大型机完全相同的操作系统 `RSU`。此服务器配置可以备份，并在需要额外分配此环境时用于构建新服务器，而无需转换每台服务器。

当服务器环境的完全转换完成后，结果就是注入了一种软件货币化模型，为开发和测试团队创造了一个近乎完美的环境。分布式平台服务器现在可以成为大型机 `zEnterprise` 环境的延伸。

独立环境和维护良好的软件环境的优势，可以吸引更多团队将关键的开发和测试工作转移到分布式平台上。从操作系统和子系统的角度来看，无论是在大型机还是分布式平台上进行测试，可用的版本和 `RSU` 级别都是相同的。

## 实验室环境可能会增长

增强的环境会鼓励更多的开发团队申请自己的服务器。图 6-2 显示了 `z/OS` 在基于 `z/VM` 的逻辑分区上运行时与许多其他系统竞争资源的情况，相比于在分布式服务器上的 `z/VM` 下运行单个 `z/OS` 系统。该图假设大型机上有一个开发团队的一个系统正在与许多其他系统竞争资源。

![9781430264309_Fig06-02.jpg](img/9781430264309_Fig06-02.jpg)

图 6-2. 大型机与分布式服务器上 `z/OS` 系统资源争用情况

一个设计良好的实验室环境可以迅速从只有几台服务器发展成为一个大型服务器集群，其中包含多样化的产品、用户和维护需求组合。每个开发的产品都有其独特的特性和要求。产品依赖性和客户期望决定了每台服务器的功能和需求。各个产品开发团队可能有以下一项或多项要求：

*   当前的操作系统和子系统
*   当前的集成产品
*   所有支持且普遍可用的操作系统版本
*   所有支持且普遍可用的子系统版本
*   对操作系统或子系统的有限依赖性

## 服务和支持挑战

随着更多服务器和团队的加入，每个都有其自己的软件版本和 `RSU` 要求以及独特的外观和感觉，实验室环境可能会变得异构且难以维护。

挑战的严重程度取决于以下问题的答案：

*   需要多少个操作系统版本和 `RSU` 级别？
*   需要多少个子系统版本和 `RSU` 级别？
*   需要多少个基础设施/集成产品版本和级别？
*   是否所有版本和级别都需要存储在每个服务器上，以备将来可能之需？



## 服务方法论

主机上的研发团队可能部署不同的产品和需求。这些产品可能涵盖主机 zEnterprise 软件和硬件技术的各个方面，每种产品的需求可能略有不同或显著不同。

开发团队通常非正式地将服务器称为 `LPAR`，但从技术上讲它们并不是 `LPAR`。这些服务器不共享资源，因此需要对所有软件和硬件更新进行单独处理。

## 服务方法论

将软件复制到每台服务器可能会引发以下问题：

- 如果主机和服务器实验室相距较远，复制大量数据可能会很慢。
- 即使主机和服务器实验室都在本地，多次复制也可能既繁琐又消耗网络资源。
- 由于每个开发团队的需求各不相同，将每个新的操作系统和子系统 `RSU` 复制到每台服务器既不高效率也不切实际，会造成混乱并导致服务器存储利用率低下。

![image](img/sq.jpg) **示例**：对于典型配置（包含三个普遍可用的操作系统以及三个子系统，每个子系统至少有两个或三个普遍可用的版本），每个 `RSU` 需要将九套软件从主机复制到每台服务器。每个 `RSU` 通常需要执行九次乘以服务器数量的操作，而由于并非每台服务器在 `RSU` 可用时都必然需要它，这一预期变得更加复杂。

图 6-3 描述了每次更新时可能的 `RSU` 数量。

![9781430264309_Fig06-03.jpg](img/9781430264309_Fig06-03.jpg)

图 6-3. 单组 RSU

一些开发团队可能需要在当前 `RSU` 一发布就立即快速实施，而其他团队则可以等待下一个测试周期或产品发布。这种分歧可能导致环境变得更加多样化，并使提供适当水平的支持变得复杂。所需支持是维护所有当前软件版本和 `RSU` 的可用性，而无需将每个版本都传输到所有服务器，这非常繁重。尽管将软件从主机传输到每台独立服务器的方法本身没有问题，但即使是单服务器环境也需要频繁且立即进行升级。跨网络复制大量数据可能很繁琐，并阻碍服务器为满足按需需求而进行的大规模更新。在某些情况下，开发团队可能需要回退到特定的先前 `RSU` 级别。在分布式环境中回退到先前的 `RSU` 级别可能更容易，具体取决于该 `RSU` 的发布时间。在活跃的 `DASD` 上维护多个 `RSU` 级别并不常见，因为这种做法会浪费存储资源。通常采用两到三个版本的轮转流程，使相同的 `DASD` 卷持续参与循环。最新的 `RSU` 将覆盖最旧的 `RSU`。也可以先备份最旧的 `RSU`，然后再用新 `RSU` 更新。由于分布式平台的硬盘成本较低，因此可以轻松维护许多先前的版本用于测试和认证。

根据具体的开发周期，要么是立即需要当前软件，要么是周期阻止了服务级别的变更（如图 图 6-4 所示）。

![9781430264309_Fig06-04.jpg](img/9781430264309_Fig06-04.jpg)

图 6-4. 四个具有不同软件版本和服务级别的分布式服务器

比较 图 6-4 中的四台服务器，可以得出以下观察结果：

- 服务器 #2 在所有软件上以尽可能最低的服务级别运行，即使有三个更高的服务级别可用。对当前软件级别的需求很小。
- 服务器 #3 在所有软件上以最高的服务级别运行。对当前软件级别的需求很高。
- 服务器 #1 和服务器 #4 的服务级别混合。操作系统和子系统对软件级别的需求各不相同。

这种情况很典型，只不过大多数服务器实验室包含的服务器远不止四台。随着产品团队确定当前对软件版本和 `RSU` 级别的需求，管理每台服务器的不同级别变得越来越具有挑战性，网络文件系统服务器成为一种有吸引力的解决方案。

## 网络文件系统服务器

本地网络文件系统服务器可以为多样化的软件需求提供解决方案，通过建立结构来存储开发团队使用分布式服务器所需的多种操作系统、子系统和其他产品版本。从主机将所有软件复制到单个点，每个 `RSU` 只执行一次。如果该存储库位于与其它开发服务器相同的实验室内，则允许按需将软件复制到每台服务器。如果主机与服务器相距较远，本地复制软件只需几分钟，而非几小时。

在 图 6-5 中，如果每台服务器都需要最新版本的操作系统，则需要通过网络将相同的 `DASD` 卷为每台服务器传输一次——这既不是经济的方法，也不是实用的方案。

![9781430264309_Fig06-05.jpg](img/9781430264309_Fig06-05.jpg)

图 6-5. 从主机到每台服务器的大数据传输

为具有不同需求的多个团队提供服务，可以通过将新的 `RSU` 立即传输到位于分布式平台实验室本地的中间存储库来简化（图 6-6）。

![9781430264309_Fig06-06.jpg](img/9781430264309_Fig06-06.jpg)

图 6-6. 从主机到 DASD 存储库的大数据传输

网络文件系统服务器可以存储集成产品以及所有普遍可用的主机操作系统和子系统的 `RSU`。某些卷可能是单个操作系统的完整 `DASD` 卷，而某些卷可能包含单个 `DASD` 卷上的多个产品。图 6-7 是可能放置在相同本地 `DASD` 存储库上的数据的部分渲染，如 图 6-6 所示。

![9781430264309_Fig06-07.jpg](img/9781430264309_Fig06-07.jpg)

图 6-7. DASD 存储库

操作系统和子系统定期进行更新，并且主机上的每个版本和 `RSU` 级别都可根据预定的传输计划在 `DASD` 存储库上获取。这种安排允许在产品开发团队请求时立即更新服务器。

该存储库允许服务器拥有不同的软件版本和级别，而无需在每台服务器上维护所有级别。通过将每个 `RSU` 复制到存储库，然后按需直接传输到各台服务器，可以简化对分布式平台服务器的维护和支持。

