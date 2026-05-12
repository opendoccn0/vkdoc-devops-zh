# 新的 DASD 文件可以按多种方式组织。一种方法是按功能划分新 DASD 文件。例如，操作系统 DASD 文件可以放在一个位置，产品 DASD 文件放在另一个位置，而用户 DASD 文件则放在其他位置。另一种可能的配置是将与特定系统相关的所有 DASD 文件放在一个唯一位置，而公共文件则统一放在同一位置。

图 7-1 是根据功能定位 DASD 文件的示例。在此示例中，`/zDATA` 是 DASD 文件的根文件系统。挂载在 `/zDATA` 下的其他文件系统按功能组织了 DASD 文件。在此例中，`/zDATA/zVM` 包含 z/VM 的 DASD 文件，而 `/zDATA/zOS` 则包含 z/OS 操作系统的 DASD 文件。其他文件系统也用于根据功能分离 DASD 文件。

![9781430264309_Fig07-01.jpg](img/9781430264309_Fig07-01.jpg)

图 7-1. 基于功能的新虚拟系统配置的可行文件系统组织

图 7-2 是根据功能和虚拟系统关联定位 DASD 文件的示例。在此示例中，`/zDATA` 是 DASD 文件的根文件系统。与 图 7-1 类似，`/zDATA/zVM` 包含 z/VM 系统的 DASD 文件，但在此示例中，z/OS 客户系统的 DASD 文件分布在 `/zDATA/MV1`、`/zDATA/MV2`、`/zDATA/MV3` 和 `/zDATA/Common` 中。与特定 z/OS 客户系统关联的 DASD 文件位于 `/zDATA/MV1`、`/zDATA/MV2` 和 `/zDATA/MV3` 中。所有客户系统共用的 DASD 文件则位于 `/zDATA/Common` 中。其他文件系统也用于根据 DASD 文件在环境中的使用方式进行分离。

![9781430264309_Fig07-02.jpg](img/9781430264309_Fig07-02.jpg)

图 7-2. 基于系统关联和功能的可行文件系统组织

![image](img/sq.jpg) **注意** 图 7-2 中描述的文件系统组织将用于本章后续的示例。

一旦建立了正确的文件系统组织，就可以使用 `alcckd` 实用程序来创建 DASD 文件。需要考虑的几个必需文件和一些可选文件包括：

* 每个 z/OS 客户系统的分页文件
* 每个 z/OS 客户系统的假脱机文件
* 每个 z/OS 客户系统的 JES2 检查点文件
* 用于保存 SYSPLEX 结构的 CF 文件
* 一个供所有系统共享的系统配置 DASD 文件；包含新的 IODF 和共享参数库
* 其他系统 DASD 文件
* 根据用例要求包含用户数据的文件
* 用例可能需要的任何其他文件

## 分页文件

虽然建议为每个 z/OS 客户系统配置足够多的实存以避免分页，但每个 z/OS 系统仍然需要提供分页空间。根据 Linux 文件系统上可用的存储空间以及 z/OS 客户系统可用的内存，单个模拟的 3390 卷应能提供足够的空间。在下面的示例中，为每个客户系统创建了 3390 Model 9 设备。但是，根据虚拟环境的要求或限制，其他大小可能更合适。

```
alcckd /zDATA/MV1/PAG100 -d3390-9  -for system 1
alcckd /zDATA/MV2/PAG200 -d3390-9  -for system 2
alcckd /zDATA/MV3/PAG300 -d3390-9  -for system 3
```

## 假脱机文件

与 z/VM 类似，z/OS 将输出写入假脱机卷。根据写入 z/OS 客户系统假脱机的数据量，可能需要不同大小的假脱机空间。虚拟化环境的用例应该能提示需要多少假脱机空间。由于假脱机空间不足会导致性能问题甚至系统停机，建议始终保持足够的假脱机空间。在当前创建的新环境示例中，使用一个 3390 Model 9 设备来保存假脱机数据。如果需要，最初可以分配更多，但这是一个建议的起始配置。以下命令创建三个大小与 3390 Model 9 设备相同的 DASD 文件，用于假脱机卷：

```
alcckd /zDATA/MV1/SPL100 -d3390-9  -for system 1
alcckd /zDATA/MV2/SPL200 -d3390-9  -for system 2
alcckd /zDATA/MV3/SPL300 -d3390-9  -for system 3
```

## JES2 检查点文件

除了假脱机卷之外，JES2 还需要数据集在正常操作期间对数据进行检查点。为了提供 z/OS 客户系统对 JES2 数据进行检查点的能力，建议创建主检查点和辅助检查点 DASD 文件来容纳 JES2 检查点数据集。数据集的大小取决于假脱机卷和系统活动。IBM 记录了精确计算托管检查点数据集所需 DASD 卷大小的过程，但对于大多数 z1090 环境，一个 50 柱面的卷已经足够。下面的 `alcckd` 命令创建了用于 JES2 检查点数据集的主和辅助 DASD 文件：

```
alcckd /zDATA/MV1/CKP10P -d3390 -s50  -for system 1
alcckd /zDATA/MV1/CKP10A -d3390 -s50  -for system 1
alcckd /zDATA/MV2/CKP20P -d3390 -s50  -for system 2
alcckd /zDATA/MV2/CKP20A -d3390 -s50  -for system 2
alcckd /zDATA/MV3/CKP30P -d3390 -s50  -for system 3
alcckd /zDATA/MV3/CKP30A -d3390 -s50  -for system 3
```

## 耦合数据集文件

大多数需要多个系统的用例都要求至少有两个 z/OS 系统配置在一个 sysplex 中。为了实现此配置，必须向系统提供*耦合数据集* (CDS)，以保存关于 sysplex 的信息。这些数据集的大小由 sysplex 中的系统数量以及通过耦合结构共享的数据量决定。对于 JES2 检查点文件，强烈建议创建主文件和备用文件。可以使用 IBM 文档来计算所需文件的确切大小，但对于三个 z/OS 客户系统的大多数用例，一个 150 柱面的文件应该足够了。以下示例说明了如何创建供三个 z/OS 系统共享的主和备用 CDS DASD 文件：

```
alcckd /zDATA/Common/CPL00P -d3390 -s150
alcckd /zDATA/Common/CPL00A -d3390 -s150
```

## 系统配置 DASD 文件

为了将 z/OS 客户系统从供应商提供的 DASD 文件迁移到新配置，必须向客户系统提供一个包含新配置数据的 DASD 卷。一种逻辑方法是提供一个公共 DASD 卷，允许 z/OS 客户系统共享新的系统参数数据集。创建公共系统配置卷的第一步是创建 DASD 文件。配置数据集所需的空间很小，因此无需分配大型 DASD 文件。以下命令创建一个 3390 Model 3 设备大小的 DASD 文件，用于存储 z/OS 系统配置信息：

```
alcckd /zDATA/Common/MVIPL1 -d3390-3
```

## 其他系统 DASD 文件

为了完成系统迁移，可能需要其他 DASD 文件才能使 z/OS 系统正常运行。以下 `alcckd` 命令说明了可能需要的 DASD 文件的创建：

```
alcckd /zDATA/Common/STG001 –d3390 -s65520
```

—创建一个 54GB 的文件，供 z/OS 系统用作存储卷

```
alcckd /zDATA/Common/WRK001 –d3390 -s65520
```



—创建一个 54GB 的文件，用作 z/OS 系统的工作卷

```
alcckd /zDATA/Common/DMP001 –d3390 -s32760
```

—创建一个 27GB 的文件，用于存放 z/OS 系统的转储数据集

## 用户 DASD 文件

除了 z/OS 操作系统启动和正常运行所需的文件之外，大多数使用场景还会指定额外的存储需求。在使用`alcckd`工具创建 DASD 文件之前，必须先确定每个客户系统所需的 DASD 卷数量及大小。一旦确定了每个卷的信息，就可以在 Linux 主机上相应的文件系统中创建 DASD 文件。以下示例展示了为系统 MV11 创建用户文件时可能使用的`alcckd`命令：

```
alcckd /zDATA/UserData/TSO100 –d3390-9
alcckd /zDATA/UserData/TSO101 –d3390-9
. . . .
alcckd /zDATA/UserData/TSO10F –d3390-9
```

—创建一整串 3390 型号 9 设备（约 9 GB）

```
alcckd /zDATA/UserData/TSO110 –d3390 -s65520
alcckd /zDATA/UserData/TSO111 –d3390 -s65520
```

—创建两个 3390 型号 54 设备（约 54 GB）

## 使用场景所需的额外 DASD 文件

根据虚拟化大型机环境的具体使用场景，可能还有其他针对 z/OS 系统的存储规范。在分析完这些需求后，可以使用`alcckd`工具在 Linux 主机上创建相应的 DASD 文件。再次强调，运行该工具时需要考虑 DASD 文件的放置位置，以确保文件被放置在正确的 Linux 文件系统中。此类文件的一个示例是包含所有 z/OS 客户系统共享信息但不属于系统启动所需软件组成部分的 DASD 卷。该卷可能包含系统实用程序软件。以下是为该软件创建大小为 3390 Model 9 设备的 DASD 文件时`alcckd`命令的示例：

```
alcckd /zDATA/Common/MVSHR1 –d3390-9
```

## 设备映射更新

文件创建完成后，需要将它们添加到正在为新环境构建的设备映射中。与文件系统结构类似，新系统的设备地址组织可能需要仔细分析，才能设计出有效的方案。为了便于未来扩展，建议根据逻辑标准来组织新文件的设备地址。例如，与特定系统关联的 DASD 文件可以分组在特定的设备地址范围内，而所有系统通用的 DASD 文件则可以分组在另一个不同的地址范围内。

以下示例展示了针对刚刚创建的文件进行的设备映射更新：

```
. . . .
[manager]
name awsckd 0100
device 1A00 3390 3990 /zDATA/MV1/PAG100
device 1A01 3390 3990 /zDATA/MV1/SPL100
device 1A02 3390 3990 /zDATA/MV1/CKP10P
device 1A03 3390 3990 /zDATA/MV1/CKP10A
. . . .
[manager]
name awsckd 0200
device 2A00 3390 3990 /zDATA/MV2/PAG200
device 2A01 3390 3990 /zDATA/MV2/SPL200
device 2A02 3390 3990 /zDATA/MV2/CKP20P
device 2A03 3390 3990 /zDATA/MV2/CKP20A
. . . .
[manager]
name awsckd 0300
device 3A00 3390 3990 /zDATA/MV3/PAG300
device 3A01 3390 3990 /zDATA/MV3/SPL300
device 3A02 3390 3990 /zDATA/MV3/CKP30P
device 3A03 3390 3990 /zDATA/MV3/CKP30A
. . . .
[manager]
name awsckd 0400
device 0900 3390 3990 /zDATA/Common/MVIPL1
device 0901 3390 3990 /zDATA/Common/CPL00P
device 0902 3390 3990 /zDATA/Common/CPL00A
device 0903 3390 3990 /zDATA/Common/STG001
device 0904 3390 3990 /zDATA/Common/WRK001
device 0905 3390 3990 /zDATA/Common/DMP001
device 0906 3390 3990 /zDATA/Common/MVSHR1
. . . .
[manager]
name awsckd 0500
device 0D00 3390 3990 /zDATA/UserData/TSO100
device 0D01 3390 3990 /zDATA/UserData/TSO101
. . . .
device 0D0F 3390 3990 /zDATA/UserData/TSO10F
device 0D10 3390 3990 /zDATA/UserData/TSO110
device 0D11 3390 3990 /zDATA/UserData/TSO111
```

## 用户目录更新

设备映射更新后，z/VM 系统上的用户目录也需要更新，以包含这些新卷。与对虚拟环境进行的大多数更改一样，有多种方法可以实现用户目录的更新以使用新的模拟 DASD 卷。

对于将被 z/OS 客户系统使用和共享的卷，逻辑上的决定是将这些新卷定义为先前创建的用于管理共享卷的代理用户（proxy user）的卷。可以使用`MDISK`语句将新的共享卷定义为该代理用户的迷你磁盘。以下示例展示了如何使用`MVIPL1`、`CPL00P`和`CPL00A`卷来定义部分共享卷：

```
***************************************************************
*   用于在 Z/OS 客户系统之间共享卷的代理用户                     *
***************************************************************
*
USER ZPROXY NOLOG 512M 512M G
. . . .
MDISK 0900 3390 0000 END MVIPL1 MWV ALL ALL ALL
MDISK 0901 3390 0000 END CPL00P MWV ALL ALL ALL
MDISK 0902 3390 0000 END CPL00A MWV ALL ALL ALL
```

并非所有新创建的 DASD 设备都在所有 z/OS 系统之间共享。有些设备旨在仅供一个 z/OS 客户系统使用。有几种常见方法可以将这些设备附加到正确的 z/OS 客户系统上。

第一种方法是简单地使用`MDISK`语句将其附加到正确的系统并提供一个密码。这确保了只有预期的系统才能访问该模拟的 DASD 设备。以下是一个`MDISK`语句的示例，用于定义一个仅供一个系统访问的设备：

```
***************************************************************
*   z/OS 客户系统 MV11                                         *
***************************************************************
*
USER MV11 MV11 10000M 12000M ABCDEFG
. . . .
MDISK 1A00 3390 0000 END PAG100 MWV MV11 MV11 MV11
```

虽然将设备附加到单个系统可以提供一定的安全性，确保只有适当的系统使用该设备，但如果发生系统故障且设备上的数据需要修复，这种方式灵活性不足。为了使配置更具通用性，建议即使某个设备仅供一个 z/OS 客户系统使用，也应该先将其附加到代理用户，然后使用 LINK 语句将该设备连接到目标 z/OS 客户系统。这样，在需要时可以将该设备链接到其他系统进行修复。下面列出了新卷可能使用的`MDISK`和`LINK`语句：

```
***************************************************************
*   用于在 Z/OS 客户系统之间共享卷的代理用户                     *
***************************************************************
*
USER ZPROXY NOLOG 512M 512M G
. . . .
MDISK 1A00 3390 0000 END PAG100 MWV ALL ALL ALL
MDISK 1A01 3390 0000 END SPL100 MWV ALL ALL ALL
MDISK 1A02 3390 0000 END CKP10P MWV ALL ALL ALL
MDISK 1A03 3390 0000 END CKP10A MWV ALL ALL ALL
MDISK 2A00 3390 0000 END PAG200 MWV ALL ALL ALL
MDISK 2A01 3390 0000 END SPL200 MWV ALL ALL ALL
MDISK 2A02 3390 0000 END CKP20P MWV ALL ALL ALL
MDISK 2A03 3390 0000 END CKP20A MWV ALL ALL ALL
MDISK 3A00 3390 0000 END PAG300 MWV ALL ALL ALL
MDISK 3A01 3390 0000 END SPL300 MWV ALL ALL ALL
MDISK 3A02 3390 0000 END CKP30P MWV ALL ALL ALL
MDISK 3A03 3390 0000 END CKP30A MWV ALL ALL ALL
. . . .
***************************************************************
*   z/OS 客户系统 MV11                                         *
***************************************************************
*
USER MV11 MV11 10000M 12000M ABCDEFG
. . . .
LINK ZPROXY 1A00 0A00 MW
LINK ZPROXY 1A01 0A01 MW
LINK ZPROXY 1A02 0A02 MW
LINK ZPROXY 1A03 0A03 MW
. . . .
```

## 初始化新的 DASD 设备



此时，DASD 文件已在 Linux 文件系统上创建，并已向仿真器和 z/VM 虚拟系统进行了定义。但是，这些文件的格式尚不能被 z/OS 客户系统使用。为了让 z/OS 系统能够使用这些 DASD 卷，需要将它们挂载到正在运行的 z/OS 系统上并进行初始化。

IBM 文档提供了关于初始化 DASD 卷时可采用的不同选项的详细信息。除了参考 IBM 文档外，还应咨询本地大型机 IT 人员，以确定在初始化卷时是否需要遵循任何公司内部标准。

由于系统仍处于创建过程中，需要启动供应商提供的基础 z/OS 客户系统来初始化新的 DASD 卷。当每个卷被初始化时，它可以被挂载到供应商提供的系统上进行设备验证。

### 系统卷

在新的卷已创建并初始化之后，是时候开始构建系统卷了。该卷将包含 z/OS 客户操作系统启动所需的信息。构建系统卷的第一步是创建一个新的 `IODF`。`IODF` 包含了所有向系统定义的设备地址的列表，以及每个地址允许使用的设备类型。

虽然供应商提供的 `IODF` 可能足以满足小型环境的需求，但其增长容量有限。此外，一旦新的系统配置完成，当前由供应商系统使用的 `IODF` 将不再可用。基于这些原因，在系统配置卷上创建一个新的 `IODF` 至关重要。

此时，需要参考正在创建的虚拟系统的用例来确定每种设备类型需要多少数量。一旦生成了此列表，就可以创建新的 `IODF`。IBM 文档提供了关于如何创建和/或更新系统 `IODF` 配置的详细信息。现有的配置可以作为新 `IODF` 的基础，但在保存新的定义文件时，请确保将其放置在新的系统配置卷 `*MVIPL1*` 上。

### DASD 存储库

新环境配置的一个关键组件是 `DASD` 存储库。`DASD` 存储库的主要作用是为从传统大型机环境迁移而来的 `DASD` 卷提供本地访问。这些卷可以包含传统大型机环境中托管的任何 `DASD` 卷的内容。不过，就本次讨论而言，我们关注的卷是包含用于 z/OS 操作系统及其子系统的 IBM RSU 维护的卷。

要利用存储库，需要执行三个步骤。第一步是创建一个流程来访问存储库上托管的仿真 `DASD` 卷。第二步是将 `DASD` 文件添加到设备映射中。在设备地址定义完成后，第三步是将新卷挂载到 z/OS 客户系统上。完成这些步骤后，这些卷就可以供新创建的 z/OS 客户系统使用了。

### 访问存储库上的仿真 DASD 卷

创建 `DASD` 存储库时，IBM RSU 卷应已存储在一个配置为*网络文件系统*（NFS）共享的文件系统上。在本地机器上为 `DASD` 存储库上的共享创建挂载点，允许本地机器通过该挂载点访问 `DASD` 存储库上的文件，就像访问本地机器上的文件一样。以下命令将主机 `DASD_REPOSITORY` 上共享名为 `DASD` 的 NFS 共享挂载到 `/zDATA/NFS`：

```
mount DASD_REPOSITORY:/DASD /zDATA/NFS
```

这使得可以像访问本地 Linux 主机上的文件一样访问 `DASD_REPOSITORY` 上的文件。

此时，有三种配置虚拟大型机环境以访问这些仿真 `DASD` 卷的选项。第一种是配置设备映射，通过 NFS 共享访问这些文件。第二种选项是将文件从 NFS 共享复制到本地文件系统。第三种选项是结合使用这两种方法：将部分文件复制到本地，同时从 NFS 挂载点访问另一部分。每种方案的优缺点比较如下：

1.  **从 NFS 挂载点使用仿真 DASD 文件**
    *   此选项减少了虚拟化环境的存储需求。
    *   如果与 `DASD` 存储库的网络连接丢失，虚拟化环境可能会失败。
    *   NFS 挂载点上的文件响应时间可能较慢。
2.  **将文件复制到本地文件系统**
    *   此选项增加了虚拟化环境的本地存储需求。
    *   如果网络连接丢失，对文件访问没有影响。
    *   根据本地硬件配置和 NFS 连接速度，响应时间可能更快。
3.  **组合方案**
    *   如果某些卷未复制到本地，则本地存储需求会减少。
    *   如果网络连接丢失，对本地存储的重要卷的访问没有影响。
    *   可以通过评估访问时间来确定哪种存储位置是最佳的。

对于大多数情况，第三种方案可能是最佳选择。在许多情况下，从传统大型机迁移的卷上的信息可能仅在短时间内或偶尔需要。在这种情况下，将这些卷存储在一个中心位置比消耗每个 Linux 主机上的存储空间更为高效。

例如，在许多传统大型机环境中，IBM 子系统的 RSU 维护存储在单个卷上。然而，当子系统安装和配置后，安装过程只会将运行所需的数据集放置在新的 `DASD` 卷上。在这种场景下，将子系统卷保留在 NFS 挂载点上是有利的。z/OS 系统可以访问这些卷，将子系统安装到本地仿真 `DASD` 卷上。然后，子系统可以从本地存储的 `DASD` 卷运行。

需要分析用例和环境配置，以确定哪种方法最适合正在构建的虚拟化大型机环境。在 `DASD` 存储库用于存储 z/OS、DB2 和 CICS RSU 的情况下，用于访问 `DASD` 卷的文件系统配置如 Figure 7-3 所示。

![9781430264309_Fig07-03.jpg](img/9781430264309_Fig07-03.jpg)

Figure 7-3. 新虚拟系统配置的可能的文件系统组织结构

在此配置中，z/OS RSU 文件被复制到本地文件系统 `/zDATA/zOS`。DB2 和 CICS 子系统的 RSU 文件保留在 `DASD` 存储库上，并通过 NFS 共享进行访问。

### 更新设备映射

在 Linux 主机已配置为可以访问 `DASD` 存储库上存储的 `DASD` 文件后，必须更新仿真器设备映射，以便虚拟系统可以访问这些文件中存储的信息。这些文件的定义可以添加到现有的 `awsckd` 设备管理器，或者可以定义新的设备管理器。在以下示例中，为位于本地文件系统 `/zDATA/zOS` 上的 z/OS 操作系统卷定义了一个新的设备管理器。同时，还为将通过 NFS 挂载文件系统访问的子系统卷定义了一个额外的 `awsckd` 设备管理器。



```
. . . .
[manager]
name awsckd 1000
device 0A80 3390 3990 /zDATA/zOS/ZOS1C0-RSU1209
device 0A81 3390 3990 /zDATA/zOS/ZOS1D0-RSU1209
device 0A82 3390 3990 /zDATA/zOS/ZOS1C1-RSU1212
device 0A83 3390 3990 /zDATA/zOS/ZOS1D1-RSU1212
. . . .
[manager]
name awsckd 1100
device 4AA0 3390 3990 /zDATA/NFS/DB2/DB2000-RSU1209
device 4AA1 3390 3990 /zDATA/NFS/CICS/CICS00-RSU1209
device 4AA2 3390 3990 /zDATA/NFS/DB2/DB2001-RSU1212
device 4AA3 3390 3990 /zDATA/NFS/CICS/CICS01-RSU1212
. . . .
```

在此示例中，请注意从 DASD 存储库获取的卷文件名与之前使用的其他示例不同。按照标准惯例，Linux 主机上的 DASD 文件文件名与附加到虚拟操作系统的 DASD 卷的卷序列号相同。当使用 RSU 或其他服务级别时，此惯例存在例外情况。

当 IBM 提供新的 RSU 时，更新可能会安装在重复使用的卷上。在 IBM 停止支持之前，一个给定的操作系统版本可能拥有多个 RSU。在这种情况下，分配 DASD 卷来存储该操作系统版本的所有受支持的 RSU 是低效的。为解决此问题，可采用现有 DASD 卷的轮换机制，以便保留当前版本和预定数量的先前 RSU。例如，卷`ZOS1C0`、`ZOS1C1`和`ZOS1C2`可以按时间顺序保存所需的 RSU。当 IBM 提供下一个 RSU 时，卷`ZOS1C0`可能会被重复使用。

在传统大型机系统上重复使用卷时，不会出现数据重复问题，因为卷上存储的旧数据会被替换。然而，当 DASD 卷迁移到 DASD 存储库时，可能会出现两个 DASD 文件同名但包含两组不同数据的情况。当传统大型机上用于一个 RSU 的卷被重复用于保存另一个不同的 RSU 时，就会发生这种情况。当信息传输到 DASD 存储库上的 DASD 文件时，这会造成文件名重复的情况，尽管文件内的数据是唯一的。为解决此问题，RSU 编号会被附加到 Linux 主机上的文件名中。这使得具有相同卷序列号的模拟 DASD 卷可以存在于同一个 Linux 文件系统中。这一点很重要，因为可能需要保留较旧的操作系统用于兼容性测试。

![图片](img/sq.jpg) **注意** 尽管 Linux 主机上可能存在多个具有相同大型机卷序列号的 DASD 文件，但`z/OS`不允许具有相同卷序列号的设备同时在线。因此，强烈建议在将 DASD 卷添加到每个系统的设备映射时，务必确保只添加具有唯一卷序列号的 DASD 卷。

## 更新用户目录

所有新的`z/OS`客户系统都将需要这些新创建的 DASD 文件。因此，建议将所有卷附加到已创建的代理用户上，以允许访问公共卷。这些卷的`MDISK`格式将略有不同。在之前的`MDISK`语句中，DASD 卷被定义为具有读/写访问权限（R/W）。而对于这些新卷，访问权限将被限制为只读（R/O）。

这些卷的 R/O 访问权限是为了确保`z/OS`系统的用户不会对将在操作系统升级期间被替换的卷进行更新。此过程还有助于保护数据在操作系统升级期间免于丢失，从而避免`z/OS`系统陷入不可用的状态。

以下示例演示了如何为代理用户创建`MDISK`语句，以便以 R/O 模式访问 DASD 存储库中的卷。这些语句还将卷序列号定义为设备的实际六位序列号，而不是 Linux 文件名。在为代理用户定义了卷之后，将`LINK`语句添加到`z/OS`客户用户。

```
***************************************************************
*   Z/OS 客户系统之间共享卷的代理用户                            *
***************************************************************
*
USER ZPROXY NOLOG 512M 512M G
. . . .
MDISK 0A80 3390 0000 END ZOS1C0 R   ALL ALL ALL
MDISK 0A81 3390 0000 END ZOS1D0 R   ALL ALL ALL
MDISK 0A82 3390 0000 END ZOS1C1 R   ALL ALL ALL
MDISK 0A83 3390 0000 END ZOS1D1 R   ALL ALL ALL
. . . .
MDISK 4AA0 3390 0000 END DB2000 R   ALL ALL ALL
MDISK 4AA1 3390 0000 END CICS00 R   ALL ALL ALL
MDISK 4AA2 3390 0000 END DB2001 R   ALL ALL ALL
MDISK 4AA3 3390 0000 END CICS01 R   ALL ALL ALL
. . . .
***************************************************************
*   z/OS 客户系统 MV11                                        *
***************************************************************
*
USER MV11 MV11 10000M 12000M ABCDEFG
. . . .
LINK ZPROXY 0A80 0A80 R
LINK ZPROXY 0A81 0A81 R
LINK ZPROXY 0A82 0A82 R
LINK ZPROXY 0A83 0A83 R
. . . .
LINK ZPROXY 4AA0 0AA0 R
LINK ZPROXY 4AA1 0AA1 R
LINK ZPROXY 4AA2 0AA2 R
LINK ZPROXY 4AA3 0AA3 R
. . . .
```

## 进展与展望

刚刚概述的环境更新为接下来两章将要介绍的变更奠定了基础。理解本章提供的信息并按照说明正确实施流程，对于成功从供应商提供的环境进行迁移至关重要。

已创建的新 DASD 卷将用于构建不依赖于供应商提供的卷的新`z/OS`系统。这些新卷目前是空的，但将在第 8 章中进行配置以提供所需功能。在创建这些新模拟卷过程中提供的信息，概述了成功从供应商提供的`z/OS`环境迁移所需的内容。然而，每个虚拟化大型机环境都有不同的需求，因此这些新卷的实施必须与需求保持一致。

所创建的系统卷（`MVIPL1`）将填充对`z/OS`客户系统正常运行至关重要的系统参数数据集。正确更新此卷至关重要。目前，只有新的 IODF 被放置在此卷上。随着其继续构建，将在此卷上复制和创建更多的数据集和库。这个设备将控制所有`z/OS`客户系统的操作参数。

在第 6 章中构建的 DASD 存储库现已集成到虚拟化大型机环境中。如果实施得当，这个模拟 DASD 卷的存储库将是一个非常强大的工具。如果正确维护，该存储库可以通过减少操作系统和子系统升级的维护开销来增强虚拟化大型机环境。它还可以维护一个在虚拟化大型机环境或传统大型机系统中不再可用的旧 DASD 卷的目录。本章提供的信息对于构建一个不依赖于供应商提供的 DASD 卷的`z/OS`客户环境至关重要。供应商提供的环境功能强大且可以快速实施，但供应商没有提供执行系统更新的机制——系统是按原样提供的。对于某些环境来说，这是不可接受的。
```


通过迁移到操作系统和子系统卷基于传统大型机环境当前使用卷的环境中，即可实现对操作系统软件和子系统软件的更新与升级。每个`z/OS`客户机系统都可以使用不同操作系统级别进行 IPL，并且可以像这些虚拟化系统运行在传统大型机硬件上（而非在 Linux 主机上模拟）一样应用软件更新。

本章已开始介绍迁移至这一新环境的过程，并将在第 8 章中继续探讨。此转型的下一步是创建框架，使新创建的`z/OS`客户机系统能够从已从 DASD 存储库迁移的操作系统卷启动。

## 案例研究

### 案例 1：面向大型机开发人员的单笔记本电脑系统

虚拟化大型机环境已配置完毕并在笔记本电脑上运行。所开发的软件对公司成功至关重要，因为它预计将在未来多年内控制公司的计费流程。因此，开发环境需要能够在推出新操作系统时进行升级。该软件本身还需要对大型机环境进行大量定制。安全策略和系统参数将有重大更新。每次厂商提供一组新的更新文件时都需要进行这些更改，这将对项目产生重大影响。此外，该项目也是一个概念验证，因为公司正在考虑为其他项目添加更多虚拟化大型机环境。

为减少操作系统升级的影响，决定从厂商提供的环境迁移至基于公司数据中心当前运行的`z/Enterprise`配置的环境。由于尚未分配资金用于创建 DASD 存储库，每次操作系统升级将按需迁移到笔记本电脑上。

为开始迁移，在笔记本电脑上执行以下命令以创建新的 DASD 文件：

```
alcckd /zDATA/OS/PAG000 -d3390-9
alcckd /zDATA/OS/SPL000 -d3390-9
alcckd /zDATA/OS/CKP00P -d3390 -s50
alcckd /zDATA/OS/CKP00A -d3390 -s50
alcckd /zDATA/OS/MVIPL1 -d3390-3
alcckd /zDATA/0S/STG001 –d3390 -s65520
alcckd /zDATA/0S/WRK001 –d3390 -s65520
alcckd /zDATA/0S/DMP001 –d3390 -s32760
alcckd /zDATA/UserData/USER00 –d3390-9
alcckd /zDATA/UserData/USER01 –d3390-9
alcckd /zDATA/UserData/USER02 –d3390-9
alcckd /zDATA/UserData/USER03 –d3390-9
alcckd /zDATA/UserData/USER04 –d3390-9
alcckd /zDATA/UserData/USER05 –d3390-9
alcckd /zDATA/UserData/USER06 –d3390-9
alcckd /zDATA/UserData/USER07 –d3390-9
```

创建这些文件后，使用厂商提供的用于将 DASD 映像从传统大型机环境迁移到模拟环境的实用程序，将当前操作系统卷复制到 Linux 主机。所复制的卷序列号为`ZOS1D0`。该卷包含 RSU 1309，因此创建的 Linux 文件被命名为`ZOS1D0-RSU1309`。该文件位于`/zDATA/OS`目录中。

打开设备映射文件，并对现有设备映射进行以下更新：

```
. . . .
[manager]
name awsckd 1000
device 0AA0 3390 3990 /zDATA/OS/MVIPL1
device 0AA1 3390 3990 /zDATA/OS/PAG000
device 0AA2 3390 3990 /zDATA/OS/SPL000
device 0AA3 3390 3990 /zDATA/OS/CKP00P
device 0AA4 3390 3990 /zDATA/OS/CKP00A
device 0AA5 3390 3990 /zDATA/OS/STG001
device 0AA6 3390 3990 /zDATA/OS/WRK001
device 0AA7 3390 3990 /zDATA/OS/DMP001
device 0AA8 3390 3990 /zDATA/OS/ZOS1D0-RSU1309
. . . .
[manager]
name awsckd 1001
device 0AB0 3390 3990 /zDATA/UserData/USER00
device 0AB1 3390 3990 /zDATA/UserData/USER01
device 0AB2 3390 3990 /zDATA/UserData/USER02
device 0AB3 3390 3990 /zDATA/UserData/USER03
device 0AB4 3390 3990 /zDATA/UserData/USER04
device 0AB5 3390 3990 /zDATA/UserData/USER05
device 0AB6 3390 3990 /zDATA/UserData/USER06
device 0AB7 3390 3990 /zDATA/UserData/USER07
. . . .
```

然后重新启动模拟器和虚拟化的`z/OS`系统。将厂商提供的 IODF 作为基础，并在`0C00 - 0C3F`处增加 64 个更多 3390 设备地址。然后重新启动`z/OS`系统，并初始化新的 DASD 卷，使其可供`z/OS`系统使用。

完成这些更改后，在根文件系统中创建另一个文件系统`/zbackup`。将`/zDATA`及其子目录中的所有文件复制到`/zbackup`，这样如果在后续迁移过程中出现任何错误，便可以恢复任何损坏的卷。

### 案例 2：承载多个大型机系统以进行软件 QA 测试的服务器级机器

QA 团队的虚拟化大型机环境已配置完毕并在服务器上运行。已创建包含`z/OS`客户机系统的`z/VM`环境，并且运行正常。然而，为此环境制定的 QA 计划包括使用混合操作系统运行测试。还有一个要求是，至少有一个`z/OS`系统运行 IBM 提供的最新 RSU 维护版本时才能执行测试。该环境不仅需要能够访问最新的 IBM 软件，未来可能还需要测试旧版本的`z/OS`。

为提供这种灵活性，决定使用 DASD 存储库来存放所有 IBM RSU 的模拟 DASD 卷。当 IBM 交付 RSU 并由大型机技术团队构建新的`z/OS`卷时，这些卷将被安装在`z/Enterprise`环境的 DASD 卷上，然后使用提供的厂商实用程序传输到 DASD 存储库。每个传输卷的 DASD 文件名将是该卷的卷序列号后跟 RSU 编号。所有 DASD 文件都将存储在 DASD 存储库中，然后传输到承载虚拟化大型机系统的 Linux 机器上。

为启用这些`z/OS`操作系统卷的使用，将重建`z/OS`客户机系统，使其不再依赖厂商提供的 DASD 文件。为开始此过程，使用`alcckd`实用程序创建 DASD 文件，以支持将`z/OS`环境迁移至使用 DASD 存储库上托管的新`z/OS`卷。执行以下`alcckd`命令以在适当位置创建 DASD 文件：

```
alcckd /zDATA/MV1/PAG100 -d3390-9
alcckd /zDATA/MV1/SPL100 -d3390-9
alcckd /zDATA/MV1/CKP10P -d3390 -s50
alcckd /zDATA/MV1/CKP10A -d3390 -s50
alcckd /zDATA/MV2/PAG200 -d3390-9
alcckd /zDATA/MV2/SPL200 -d3390-9
alcckd /zDATA/MV2/CKP20P -d3390 -s50
alcckd /zDATA/MV2/CKP20A -d3390 -s50
alcckd /zDATA/MV3/PAG300 -d3390-9
alcckd /zDATA/MV3/SPL300 -d3390-9
alcckd /zDATA/MV3/CKP30P -d3390 -s50
alcckd /zDATA/MV3/CKP30A -d3390 -s50
alcckd /zDATA/Common/CPL00P -d3390 -s150
alcckd /zDATA/Common/CPL00A -d3390 -s150
alcckd /zDATA/Common/MVIPL1 -d3390-9
alcckd /zDATA/Common/STG001 –d3390 -s65520
alcckd /zDATA/Common/WRK001 –d3390 -s65520
alcckd /zDATA/Common/DMP001 –d3390 -s32760
```



除了为操作系统迁移创建文件之外，还创建了几个文件来保存质量保证团队所需的数据。这些文件的命名约定如图 7-4 所示。

![9781430264309_Fig07-04.jpg](img/9781430264309_Fig07-04.jpg)

图 7-4. 用户卷的命名约定

执行以下`alcckd`命令来为新配置创建用户卷。之后可以根据需要按照相同的约定添加更多卷，但以下是使用的基础卷：

```
alcckd /zDATA/UserData/UV9000 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV9001 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV9002 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV9003 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV9004 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV9005 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV9006 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV9007 –d3390-9                   *3390 model 9
alcckd /zDATA/UserData/UV5400 –d3390 -s65520             *3390 model 9s 54GB
alcckd /zDATA/UserData/UV5401 –d3390 -s65520             *3390 model 9s 54GB
```

当系统和用户 DASD 文件创建完成后，将当前操作系统卷`ZOS1D0-RSU1312`从 DASD 存储库复制到 Linux 主机上的`/zDATA/Common`文件系统。

打开设备映射，并对现有设备映射进行如下更新：

```
. . . .
[manager]
name awsckd 1000
device 1AA0 3390 3990 /zDATA/MV1/PAG100
device 1AA1 3390 3990 /zDATA/MV1/SPL100
device 1AA2 3390 3990 /zDATA/MV1/CKP10P
device 1AA3 3390 3990 /zDATA/MV1/CKP10A
. . . .
[manager]
name awsckd 2000
device 2AA0 3390 3990 /zDATA/MV2/PAG200
device 2AA1 3390 3990 /zDATA/MV2/SPL200
device 2AA2 3390 3990 /zDATA/MV2/CKP20P
device 2AA3 3390 3990 /zDATA/MV2/CKP20A
. . . .
[manager]
name awsckd 3000
device 3AA0 3390 3990 /zDATA/MV3/PAG300
device 3AA1 3390 3990 /zDATA/MV3/SPL300
device 3AA2 3390 3990 /zDATA/MV3/CKP30P
device 3AA3 3390 3990 /zDATA/MV3/CKP30A
. . . .
[manager]
name awsckd 500
device 0A80 3390 3990 /zDATA/Common/MVIPL1
device 0A81 3390 3990 /zDATA/Common/STG001
device 0A82 3390 3990 /zDATA/Common/WRK001
device 0A83 3390 3990 /zDATA/Common/DMP001
device 0A84 3390 3990 /zDATA/Common/CPL00P
device 0A85 3390 3990 /zDATA/Common/CPL00A
device 0A86 3390 3990 /zDATA/Common/ZOS1D0-RSU1312
. . . .
[manager]
name awsckd 1001
device 0AB0 3390 3990 /zDATA/UserData/UV9000
device 0AB1 3390 3990 /zDATA/UserData/UV9001
device 0AB2 3390 3990 /zDATA/UserData/UV9002
device 0AB3 3390 3990 /zDATA/UserData/UV9003
device 0AB4 3390 3990 /zDATA/UserData/UV9004
device 0AB5 3390 3990 /zDATA/UserData/UV9005
device 0AB6 3390 3990 /zDATA/UserData/UV9006
device 0AB7 3390 3990 /zDATA/UserData/UV9007
device 0AB8 3390 3990 /zDATA/UserData/UV5400
device 0AB9 3390 3990 /zDATA/UserData/UV5401
. . . .
```

然后重新启动模拟器和虚拟化的 z/OS 系统。打开用户目录进行编辑，并创建以下语句以添加新创建的 DASD 卷供使用：

```
***************************************************************
*   PROXY USER FOR SHARING VOLUMES BETWEEN Z/OS GUEST SYSTEMS *
***************************************************************
*
USER ZPROXY NOLOG 512M 512M G
. . . .
MDISK 0A80 3390 0000 END MVIPL1 MWV   ALL ALL ALL
MDISK 0A81 3390 0000 END STG001 MWV   ALL ALL ALL
MDISK 0A82 3390 0000 END WRK001 MWV   ALL ALL ALL
MDISK 0A83 3390 0000 END DMP001 MWV   ALL ALL ALL
MDISK 0A84 3390 0000 END CPL00P MWV   ALL ALL ALL
MDISK 0A85 3390 0000 END CPL00A MWV   ALL ALL ALL
MDISK 0A86 3390 0000 END ZOS1D0 R     ALL ALL ALL
. . . .
MDISK 0AB0 3390 0000 END UV9000 MWV   ALL ALL ALL
MDISK 0AB1 3390 0000 END UV9001 MWV   ALL ALL ALL
MDISK 0AB2 3390 0000 END UV9002 MWV   ALL ALL ALL
MDISK 0AB3 3390 0000 END UV9003 MWV   ALL ALL ALL
MDISK 0AB4 3390 0000 END UV9004 MWV   ALL ALL ALL
MDISK 0AB5 3390 0000 END UV9005 MWV   ALL ALL ALL
MDISK 0AB6 3390 0000 END UV9006 MWV   ALL ALL ALL
MDISK 0AB7 3390 0000 END UV9007 MWV   ALL ALL ALL
MDISK 0AB8 3390 0000 END UV5400 MWV   ALL ALL ALL
MDISK 0AB9 3390 0000 END UV5401 MWV   ALL ALL ALL
. . . .
MDISK 1AA0 3390 0000 END PAG100 MWV   MV11 MV11 MV11
MDISK 1AA1 3390 0000 END SPL100 MWV   MV11 MV11 MV11
MDISK 1AA2 3390 0000 END CKP10P MWV   MV11 MV11 MV11
MDISK 1AA3 3390 0000 END CKP10A MWV   MV11 MV11 MV11
. . . .
MDISK 2AA0 3390 0000 END PAG200 MWV   MV21 MV21 MV21
MDISK 2AA1 3390 0000 END SPL200 MWV   MV21 MV21 MV21
MDISK 2AA2 3390 0000 END CKP20P MWV   MV21 MV21 MV21
MDISK 2AA3 3390 0000 END CKP20A MWV   MV21 MV21 MV21
. . . .
MDISK 3AA0 3390 0000 END PAG300 MWV   MV31 MV31 MV31
MDISK 3AA1 3390 0000 END SPL300 MWV   MV31 MV31 MV31
MDISK 3AA2 3390 0000 END CKP30P MWV   MV31 MV31 MV31
MDISK 3AA3 3390 0000 END CKP30A MWV   MV31 MV31 MV31
. . . .
***************************************************************
*   z/OS GUEST SYSTEM MV11                                    *
***************************************************************
*
USER MV11 MV11 10000M 12000M ABCDEFG
. . . .
LINK ZPROXY 0A80 0A80 MW
LINK ZPROXY 0A81 0A81 MW
LINK ZPROXY 0A82 0A82 MW
LINK ZPROXY 0A83 0A83 MW
LINK ZPROXY 0A84 0A83 MW
LINK ZPROXY 0A85 0A83 MW
LINK ZPROXY 0A86 0A84 R
LINK ZPROXY 1AA0 0AA0 MW MV11
LINK ZPROXY 1AA1 0AA1 MW MV11
LINK ZPROXY 1AA2 0AA2 MW MV11
LINK ZPROXY 1AA3 0AA3 MW MV11
LINK ZPROXY 0AB0 0AB0 MW
LINK ZPROXY 0AB1 0AB1 MW
LINK ZPROXY 0AB2 0AB2 MW
LINK ZPROXY 0AB3 0AB3 MW
LINK ZPROXY 0AB4 0AB4 MW
LINK ZPROXY 0AB5 0AB5 MW
LINK ZPROXY 0AB6 0AB6 MW
LINK ZPROXY 0AB7 0AB7 MW
LINK ZPROXY 0AB8 0AB8 MW
LINK ZPROXY 0AB9 0AB9 MW
. . . .
```

为`MV21`和`MV31`用户进行了类似的添加操作。

该环境有可能快速增长；然而，供应商提供的 IODF 对 DASD 单元地址数量并没有提供太多扩展空间。为了解决这个问题，将供应商提供的 IODF 作为基础，并在`0C00`至`0C7F`范围内额外添加了 128 个 3390 设备地址。在 IODF 使用新地址更新后，重新启动系统并初始化新的 DASD 卷，以便 z/OS 系统可以使用它们。

完成这些更改后，在根文件系统`/zbackup`中创建了另一个文件系统。将`/zDATA`及其子目录中的所有文件复制到`/zbackup`，以便在后续迁移过程中如果出现任何错误，可以恢复任何损坏的卷。

## 第 8 章

![image](img/frontdot.jpg)

### 迁移到 Mainframe zEnterprise DASD



# 虚拟化环境设置指南

本章将介绍使用大型机 `zEnterprise` 的操作系统卷构建虚拟化环境的提示、技巧和通用设置指南。本章讨论并详细说明了从供应商提供的系统和 `DASD` 卷迁移到新环境时可能需要关注的特定项目。此类项目并非唯一受限。我们重点列出通常需要考虑的项，同时省略了一些因不同大型机配置而异的项。

供应商提供的系统对系统参数成员和卷序列号采用了出色的命名标准。例如：

- 卷可能以 `ZB` 为前缀，如 `ZBRES1`。
- 参数成员可能以 `CS` 为后缀，如 `PROGCS`。

为保持一致性且不依赖供应商提供的标准，本章中的前缀/后缀更改如下：

- 小写 `vl` 用于供应商卷序列前缀。
- 小写 `vs` 用于供应商系统参数库后缀。

## 备份基础环境

开始迁移之前，请确保有可用的有效备份。系统操作和迁移过程可能因错误修改而导致系统故障。使用大型机 `zEnterprise` 操作系统卷时，很容易忽略某个步骤或参数更改。如果对系统参数的更改导致系统无法启动，则恢复服务器、系统或单个 `DASD` 卷可能足以节省从头开始重做系统更改的时间。

## 启动供应商系统

开始系统操作之前，请启动包含整个供应商提供的环境和新 `DASD` 卷的基础系统（第 7 章）。该系统附加了额外的分页、假脱机和其他 `DASD` 卷。使用额外的 `DASD` 卷启动供应商系统，即可开始迁移使用大型机 `zEnterprise` 环境中的操作系统软件。

## 验证新 DASD 卷

开始任何工作之前，请确保所有新 `DASD` 卷均可用于系统。如果任何卷不可用，请仔细检查之前的工作，确定导致卷丢失的原因。在控制台上输入以下命令：

```
 D U,,,unit-addr,nn
```

其中，`unit-addr` 是起始地址，`nn` 是要显示可用卷的连续地址数量。这假定所有新 `DASD` 卷都具有顺序单元地址。根据新 `DASD` 的系统设置，可能需要执行多个命令。

## 共享 DASD 卷

`DASD` 卷 `MVSHR1`（第 7 章）是用于消除供应商卷的迁移过程的一部分。一旦完全填充了新的 `z/OS` 系统启动和运行所需的数据集，它就可以成为共享数据环境的一部分。`MVSHR1` 可以供每个系统用于方便数据集的共享。本章中的迁移是针对单系统环境的。

## 系统操作

以下各节概述了开始开发独立于供应商提供的卷的系统所需进行的若干配置更改。系统程序员的经验水平和方法决定了验证更改所需的系统重启频率以及用于创建检查点的备份数量。在系统操作期间，多次系统重启使系统程序员能够在更小的间隔内验证更改。每次重大更改后重启系统将显著减少解决任何遇到问题所需的时间。

### 存储管理子系统

一个容易被忽略的组件是*存储管理子系统*（`SMS`）。如果计划将系统名称更改为供应商提供的名称之外的约定，最好先将名称添加到 `SMS`。系统名称的更改是*交互式存储管理工具*（`ISMF`）中控制数据集的一部分。`ISPF` 中的一组 `ISMF` 面板可用于更改系统名称。

`SMS` 错误可能导致系统故障，因此在更新参数之前备份系统，可以避免在配置出错时进行重建。使用 `MVS` 系统实用程序将供应商提供的 `SMS` 数据集复制到具有不同名称的新数据集中。新数据集需要 `SMS` 激活。完成 `SMS` 更改后，更新参数库以引用新数据集和 `SMS` 配置。

### 目录更新

供应商提供的设置上的命名标准可能不同于大型机 `zEnterprise` 环境，这增加了将大型机 `zEnterprise` 操作系统卷替换原始卷的复杂性。在某些情况下，需要在卷可用之前进行更改。

要从基于供应商的卷迁移，需创建新的主目录和多个用户目录，对新操作系统进行编目，然后清理目录，步骤如下。

#### 创建替代主目录

新的主目录必须保留供应商提供的主目录条目，以便在从供应商系统迁移时保持所有原始条目同步。该过程涉及将供应商提供的主目录中的所有对象移动到新创建的主目录中。

创建替代主目录时，请参阅 IBM 文档以获取适合您环境的推荐参数和设置。

#### 创建多个用户目录

虽然单个用户目录可以满足系统、用户和应用程序数据集的需要，但大多数大型机站点更倾向于按功能和用途分离数据集，这就需要创建多个用户目录。本节描述了一个用户目录用于所有用户定义的数据集，以及另一个用户目录用于迁移 `VSAM` 操作系统数据集的需求。

##### 用于别名的用户目录

最佳实践是为所有用户数据集（包括参数库）创建别名定义，以确保它们位于用户目录中。专门为所有这些数据集创建一个用户目录。数据集名称的第一部分（第一个句点之前的字符）是*高级限定符*（HLQ）。用户、产品和应用程序数据集的 `HLQ` 可以具有与之关联的别名，并关联到一个用户目录。这些是单级 `HLQ` 别名定义。

以下是一些已定义的别名及相关数据集的列表（部分）：

- `KJB`（别名）：用于系统相关的数据集：
  - `KJB.SYSTEM.CLIST`
  - `KJB.SYSTEM.ISPPLIB`
  - `KJB.SYSTEM.LINKLIB`
  - `KJB.USER.PARMLIB`
  - `KJB.USER.PROCLIB`

- `KJBARR` 别名：用于包含以下数据集的用户：
  - `KJBARR.ISPF.ISPPROF`
  - `KJBARR.SPFLOG1.LIST`
  - `KJBARR.SRCHFOR.LIST`

- `product1` 别名：用于包含以下数据集的产品：
  - `product1.PROCLIB`
  - `product1.PARMLIB`
  - `product1.LINKLIB`
  - `product1.MACLIB`

多级别名功能允许使用除第一级 `HLQ` 之外的更多级进行定义。

##### 用于迁移操作系统 VSAM 数据集的用户目录

在具有许多虚拟系统的数据中心，操作系统卷可能在各环境之间共享。这些环境可能不同，其中大型机 `zEnterprise` 上有多个 `LPAR`，并且多台分布式服务器运行着虚拟 `z/OS` 客户机。



# 在同一操作系统卷迁移至不同环境时需注意的事项

某些数据集结构（如 VSAM）在新环境中编目时需要特殊处理。VSAM 数据集的一个例子是用于*UNIX 系统服务*（USS）的 zFS 文件结构。处理 VSAM 的一种方案是在源系统上将这些数据集编目到用户目录中。

在不同环境之间迁移 USS 数据集需要执行以下几个步骤：

1.  在目标系统上创建一个与源系统同名的用户目录。
2.  使用 IDCAMS 的`IMPORT CONNECT`命令导入新的用户目录。
3.  为数据集的高级别限定符定义一个别名，并将其关联到新的用户目录。

## 对操作系统进行编目

对操作系统数据集进行编目需要两个步骤：

*   对 VSAM 数据集进行编目。
*   对非 VSAM 数据集进行编目。

### 操作系统 VSAM 数据集

要对操作系统 VSAM 数据集进行编目，可使用 IDCAMS `DEFINE CLUSTER`语句，将数据集编目到上一节所述的目录中。`DEFINE CLUSTER`命令用于创建新的 VSAM 数据集。在本方案中，`DEFINE CLUSTER`命令用于对已存在的 VSAM 数据集进行编目。要使用此技术，必须指定以下 IDCAMS 参数：

*   `VOLUME`
*   `RECATALOG`
*   `CATALOG`

### 操作系统非 VSAM 数据集

当此环境中有了新版本的 z/OS 时，需要重新编目所有数据集，以确保操作系统能访问所有现有及新增的数据集。首次迁移时也是如此。每次推出新的 z/OS 版本或发行版时，数据集名称通常不会改变；但有可能会引入新的数据集。

这些数据集通过使用六个星号（`******`）作为卷序列号来进行间接编目。通常，数据集与特定的卷序列号（例如 `MVSDR1`）相关联。当使用六个星号代替有效的卷序列号时，z/OS 将尝试在启动系统的操作系统卷上定位每个数据集。间接编目使得每个操作系统都能使用正确的系统数据集而无需重新编目。

#### 示例 1

假设 `SYS1.NUCLEUS` 和所有操作系统数据集都使用间接编目（`******`）。操作系统卷包括：

*   `MVSBR1` 操作系统发行版 11
*   `MVSCR1` 操作系统发行版 12
*   `MVSDR1` 操作系统发行版 13

如果用于启动系统的卷是 `MVSCR1`，那么系统将使用卷 `MVSCR1` 上的 `SYS1.NUCLEUS`。所有操作系统数据集都遵循此规则。

#### 示例 2

假设 `SYS1.NUCLEUS` 和所有操作系统数据集都使用直接编目指向 `MVSBR1`。操作系统卷包括：

*   `MVSBR1` 操作系统发行版 11
*   `MVSCR1` 操作系统发行版 12
*   `MVSDR1` 操作系统发行版 13

如果用于启动系统的卷是 `MVSDR1`，那么系统将使用卷 `MVSBR1` 上的 `SYS1.NUCLEUS`。所有操作系统数据集都遵循此规则。由于使用发行版 13 启动系统，却使用了存储在发行版 11 操作系统 DASD 卷上的操作系统数据集，这可能导致不可预测的结果。

### 清理目录

在某个时间点，根据 IT 技术人员使用的流程，许多数据集别名会指向正确的大型机 zEnterprise 卷（`MVSxR1`），但同时也指向供应商目录。问题在于供应商提供的配置中包含了系统数据集的别名指针。例如：

*   数据集 `TCPIP.SEZATCP` 的目录项指向大型机 zEnterprise 卷 `MVSDR1`。
*   系统启动时，将在 `MVSDR1` 上找到该数据集。
*   在供应商提供的用户目录（`USERCAT.Zxxx.PRODS`）和主目录（`CATALOG.Zxxx.MASTER`）中都存在一个别名 `TCPIP`。这两个目录都位于供应商提供的卷上。

需要解决别名指针问题，以便别名存在于新的用户目录和新的主目录中。为此，应检查每个操作系统数据集，以确定别名目录项的位置。对于每个指向供应商目录的数据集别名，需要执行以下步骤来保持类似的设置：

1.  取消每个数据集的编目。可以通过 ISPF 选项 3.4 手动完成。
2.  使用 IBM 实用程序 `IDCAMS` 删除关联的别名——例如，`DELETE alias-name ALIAS`。
3.  使用 IBM 实用程序 `IDCAMS` 定义别名并将其关联到为新环境创建的目录——例如，`DEF ALIAS(NAME(alias-name) REL(KENB.UCAT)) CATALOG(CATALOG.NEW.MASTER)`。
4.  对与别名关联的每个数据集进行编目。可以通过 ISPF 选项 3.4 手动完成。

## 过程库

根据功能创建过程库是明智且实用的做法。各种过程库可分为若干类别。以下是三个示例：

*   系统过程库
*   用户过程库
*   产品过程库

过程库通常称为 PROCLIB。其数据集命名约定通常以底层限定符（最后一个点号之后的字符）`PROCLIB` 结尾。例如：

*   `SYS1.PROCLIB` 用于系统过程库
*   `user.PROCLIB` 用于用户过程库
*   `product.PROCLIB` 用于产品过程库

在共享环境中创建三个 z/OS 系统可能需要以下数据集：

*   `system.SHARED.PROCLIB`
*   `system.MV1.PROCLIB`
*   `system.MV2.PROCLIB`
*   `system.MV3.PROCLIB`
*   `SYS1.PROCLIB`
*   `user.SHARED.PROCLIB`
*   `user.MV1.PROCLIB`
*   `user.MV2.PROCLIB`
*   `user.MV3.PROCLIB`

这种结构支持按系统和用户分离过程，从而减少每个过程库中的成员数量，并将共享过程与各个系统的独立过程分离开来。

### 过程库连接

过程库连接是在 JES2 启动任务中设置的。在 JES2 中，默认的 PROCLIB 连接是 `PROC00`。在 JES2 启动任务中：

```
//PROC00   DD DISP=SHR,DSN=user.MV1.PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=user.SHARED.PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=system.MV1.PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=system.SHARED.PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=SYS1.PROCLIB
```

数据集的连接顺序对于系统如何查找任务和成员至关重要。例如，对某个成员的搜索从第一个库开始，一直持续到最后一个。当在某个库中找到该成员时，搜索即告结束。不会继续在连接顺序中下游的另一个库中搜索重复的成员。

### 过程库成员

上一节展示的 JES2 `PROC00` 连接指定了五个过程库成员：

*   连接顺序中的前两个是用户库。这些用于满足特定需求而设置的用户过程，或用于覆盖连接顺序中更靠后的系统过程。第一个用户库专用于单个系统。第二个用户库用于可能跨两个或多个系统通用的过程。
*   连接顺序中的下两个库是系统库。这些通常用于系统过程。然而，它们也可以覆盖连接顺序中更靠后的系统过程。第一个系统库专用于单个系统。第二个系统库用于可能跨两个或多个系统通用的过程。
*   最后一个库是 IBM 过程库（`SYS1.PROCLIB`）。其中包含为系统提供的所有默认过程。任何在连接顺序中更靠前的用户库或系统库中不存在的系统过程都将从这里开始查找。



## 系统过程（System Procedures）

某些供应商提供的系统过程在新系统中是必需的，需要从供应商卷迁移到新环境中。例如`TN3270`和`ZFS`。请仔细审查供应商的`PROCLIB`库，以确定需要迁移到新环境的系统过程。

## 参数库（Parameter Libraries）

参数库即`PARMLIB`。数据集命名惯例通常使用低层级限定符（最后一个句点后的字符）`PARMLIB`。例如：

- `SYS1.PARMLIB` - 系统参数库
- `user.PARMLIB` - 用户参数库
- `product.PARMLIB` - 产品参数库

根据功能创建参数库是合理且实用的做法。各种参数库可分为许多类别，以下是一些示例：

- IPL 库
- 系统库
- 用户库
- 产品库

创建三个`z/OS`系统时可能需要以下数据集：

- `SYS1.IPLPARM` - `LOAD`和`NUCLST`成员
- `system.SHARED.PARMLIB` - 共享系统成员和参数
- `system.MV1.PARMLIB` - 系统特定成员和参数
- `system.MV2.PARMLIB` - 系统特定成员和参数
- `system.MV3.PARMLIB` - 系统特定成员和参数
- `user.SHARED.PARMLIB` - 包含共享用户成员和参数
- `user.MV1.PARMLIB` - 用户创建的系统特定成员和参数
- `user.MV2.PARMLIB` - 用户创建的系统特定成员和参数
- `user.MV3.PARMLIB` - 用户创建的系统特定成员和参数

此结构支持按系统和用户分离参数，从而减少每个参数库中的成员数量，并将共享参数与各个系统参数分开。

参数库串联列表可以在`LOAD`成员中设置。

## 参数库串联（Parameter Library Concatenations）

数据集的串联对于系统如何搜索参数和成员至关重要。例如，对成员的搜索从第一个库开始，一直持续到最后一个库。当在某个库中找到该成员时，搜索即结束。不会在串联中的另一个库中继续搜索重复成员。

以下是一个示例性的部分`LOAD`成员：

```
VMUSERID MV11
PARMLIB  system.SHARED.PARMLIB                        MVSHR1
PARMLIB  system.MV1.PARMLIB                           MVSHR1
PARMLIB  user.SHARED.PARMLIB                          MVSHR1
PARMLIB  user.MV1.PARMLIB                             MVSHR1
PARMLIB  SYS1.PARMLIB
IODF     FF SYS1
SYSCAT   MVIPL1113CCATALOG.NEW.MASTER
*
VMUSERID MV21
PARMLIB  system.SHARED.PARMLIB                        MVSHR1
PARMLIB  system.MV2.PARMLIB                           MVSHR1
PARMLIB  user.SHARED.PARMLIB                          MVSHR1
PARMLIB  user.MV2.PARMLIB                             MVSHR1
PARMLIB  SYS1.PARMLIB
IODF     FF SYS1
SYSCAT   MVIPL1113CCATALOG.NEW.MASTER
*
VMUSERID MV31
PARMLIB  system.SHARED.PARMLIB                        MVSHR1
PARMLIB  system.MV3.PARMLIB                           MVSHR1
PARMLIB  user.SHARED.PARMLIB                          MVSHR1
PARMLIB  user.MV3.PARMLIB                             MVSHR1
PARMLIB  SYS1.PARMLIB
IODF     FF SYS1
SYSCAT   MVIPL1113CCATALOG.NEW.MASTER
*
```

在此`LOAD`成员中，串联设置使得操作系统启动参数位于前两个库中。系统安装人员为系统相关参数创建这些库。

- `SHARED`参数库包含两个或多个系统共有的所有系统启动成员。这些成员可以是新的，也可以覆盖系统默认提供的成员。例如，如果默认系统使用`IEASYSvs`，则可以创建一个新成员`IEASYSKB`来替代`IEASYSvs`以启动系统。另一方面，名为`IEASYSvs`的成员可能位于`SHARED`参数库中，从而覆盖`SYS1.PARMLIB`中的`IEASYSvs`。
- `MVn PARMLIB`包含仅与启动的系统相关的系统启动参数（请参阅前面的`LOAD`成员示例）。这些参数可以是新的，也可以覆盖系统默认提供的参数。

![image](img/sq.jpg) **注意**：由于系统库在串联中位于 IBM 提供的默认库之前，因此系统库可以通过创建同名成员来覆盖 IBM`PARMLIB`中的系统默认值。由于串联机制，用户库（与系统库不同）不能包含同名成员来覆盖系统库。此串联确保了系统的一致性和启动能力。用户可以通过复制系统成员作为基础，在用户库中修改并重命名该成员来创建自己的系统启动成员。用户成员可以覆盖系统默认值。如果用户修改失败，系统库中仍包含正确的参数来启动系统。

串联中的接下来两个库用于用户指定的参数。这些库可以包含与系统相关的参数，也可以包含与系统无关的用户产品和任务的参数。例如，从事特定产品开发的开发人员可以将该产品的参数放在用户参数库中。如果该产品在多个系统上可用且参数不是系统特定的，开发人员可以将其放在用户共享参数库中。对于某些产品，参数无法共享。在这种情况下，参数将放在特定于系统的用户参数库中。

- `SHARED`参数库包含所有系统通用的用户成员。
- `MVn PARMLIB`包含仅与启动的系统相关的用户参数。

最后一个参数库（`SYS1.PARMLIB`）是 IBM 作为操作系统安装的一部分提供的。它是串联中的最后一个库，用于提供启动时所需的任何系统成员，但该库并未由安装人员或用户进行定制。

## 参数库成员（Parameter Library Members）

图 8-1 展示了每个参数库中可能包含的成员示例：

![9781430264309_Fig08-01.jpg](img/9781430264309_Fig08-01.jpg)

图 8-1. 参数库成员示例

## 系统迁移注意事项（System Migration Considerations）

实现从供应商提供的配置到新架构的迁移过程取决于许多系统环境因素。

以下信息涉及可能需要创建或修改的基本大型机组件，以便实现从供应商提供的环境到传统大型机`zEnterprise`环境的迁移。所介绍的迁移并非包罗万象，而是一个指导系统配置变更的指南，以实现从供应商提供的配置迁移到更灵活、更可持续的环境。

## 构建页面和假脱机数据集（Build the Page and Spool Data Sets）

在操作参数库之前，需要在新的页面和假脱机卷上创建页面和假脱机数据集。请参阅 IBM 文档以获取创建这些数据集的指导。根据命名惯例，这些卷可能为：

- `PAGnxx` - 页面数据集
- `SPLnxx` - 假脱机数据集
- `CKP10P` - 假脱机检查点 1 数据集
- `CKP10A` - 假脱机检查点 2 数据集

在上述项目符号中，小写`n`代表系统编号，`xx`代表递增的卷序列号。

## 参数库操作（Parameter Library Manipulations）



# 更新参数库的技术

更新参数库有许多技术。专有的数据集管理软件可以通过同时搜索所有数据集和库来加速更改。该软件可以同时进行所有更改。

当供应商系统启动时，操作系统数据集在供应商卷上有目录条目。除了重新编目系统数据集和构建新的参数库之外，还需要进行更多更改才能最终确定新环境。

![image](img/sq.jpg) **注意** 以下操作并未包含将基于供应商的操作系统替换为基于大型机 zEnterprise 的 DASD 卷所需的所有更改。

## 创建新的 LOAD 和 IEASYS 成员

新的 LOAD 和 IEASYS 成员允许在迁移的这一部分期间保持原始供应商系统设置不变。它们应具有唯一的后缀，并放置在未与供应商系统关联的库中。以下过程创建新的 LOAD 成员：

1. 确保 `SYSn.IPLPARM` 数据集与包含新系统修改的 `IODF` 位于同一卷上。根据 第 7 章 中介绍的标准，此卷是 `MVIPL1`。
2. 将供应商 LOAD 成员复制到 `SYSn.IPLPARM` 数据集中。
3. 使用新的唯一后缀重命名 LOAD 成员。
4. 按如下方式更新 LOAD 成员：
    1. 新的主目录名称、DASD 卷以及其他必要项
    2. 代表新系统环境的 IEASYS 成员的新后缀
    3. 参数库连接，以便现在可以定义所有系统（如果将来需要或计划多个系统）
    4. 新的 IODF 后缀

将供应商提供的 IEASYS 成员复制到系统的共享参数库中，并使用唯一的后缀重命名它。该后缀必须与 LOAD 成员中的 `SYSPARM` 语句匹配。新的 IEASYS 成员为每次后续系统启动设置系统参数。此时，需要更改 `PAGE` 参数以反映新的页面数据集名称。

根据大型机 zEnterprise 系统环境，可能需要移动和共享更多或更少的成员。重要的是要确保，在进行所有这些更改后，IEASYS 成员为每个成员反映正确的后缀。

## 更新符号

供应商在其参数库中提供了代表其操作系统卷和系统卷的符号。这些符号是：

*   `&SYSR1`：用于供应商系统常驻卷
*   `&SYSR2`：用于供应商系统常驻卷 #2
*   `&SYSS1`：用于供应商系统用户库

对参数库进行完整搜索应能发现包含这些符号的成员。所有包含这些符号的成员语句都需要更改为实际的卷序列号。这样做的原因有几个：

*   一旦使用大型机 zEnterprise 卷启动系统，`&SYSR1` 指的是 zEnterprise 卷，而不是供应商卷。
*   根据大型机 zEnterprise 操作系统安装情况和卷的大小，`&SYSR2` 也可能指向同一卷或辅助卷。具有 `&SYSR2` 的数据集将指向 zEnterprise DASD 卷，而不是供应商 DASD 卷。
*   由于数据集命名标准可能不同，并且可能会遗漏更改，因此可能暂时需要一些对启动至关重要的数据集。操作系统版本相同，但服务级别可能不同，因此这可能会导致模块级别不匹配，需要立即解决，以免发生不可预测的结果。

根据供应商系统的未来版本，迁移的这一部分可能不是必需的。

在迁移过程结束时，一个新的 IEASYM 成员会移除供应商符号。在此提供的系统中，以下内容不再有效：

```
SYMDEF(&SYSP1.='vlPRD1')
SYMDEF(&SYSP2.='vlPRD2')
SYMDEF(&SYSP3.='vlPRD3')
SYMDEF(&SYSR2.='vlRES2')
SYMDEF(&SYSS1.='vlSYS1')
```

## 创建新的 MSTJCL 成员

`MSTJCL` 成员用于主调度程序子系统。主调度程序建立作业输入子系统（JES）与操作系统之间的通信。

`MSTJCL` 成员应具有唯一的后缀。将供应商提供的 `MSTJCL` 成员复制到系统共享参数库中，并使用新的后缀重命名它。该后缀必须与 IEASYS 成员中的 `MSTRJCL` 语句的后缀匹配。如果使用 `MSTJCL00`，则 IEASYS 成员中不需要条目。

需要更新 `MSTJCL` 的 `IEFPDSI` 部分，以确保过程库正确。在重新启动系统之前，请验证过程名称是否正确。对于任何不在主目录中的过程库，操作系统需要 `VOL=SER=` 参数来查找数据集。`VOL=SER=` 参数指定数据集所在的卷序列号。例如，`MSTJCL` 成员可能包含以下语句：

```
//MSTJCLKB JOB MSGLEVEL=(1,1),TIME=1440
//         EXEC PGM=IEEMB860,DPRTY=(15,15)
//STCINRDR DD SYSOUT=(A,INTRDR)
//TSOINRDR DD SYSOUT=(A,INTRDR)
//IEFPDSI  DD DSN=user.MV1.PROCLIB,DISP=SHR,VOL=SER=MVSHR1,UNIT=3390
//         DD DSN=user.SHARED.PROCLIB,DISP=SHR,VOL=SER=MVSHR1,UNIT=3390
//         DD DSN=system.MV1.PROCLIB,DISP=SHR,VOL=SER=MVSHR1,UNIT=3390
//         DD DSN=system.SHARED.PROCLIB,DISP=SHR,VOL=SER=MVSHR1,UNIT=3390
//         DD DSN=SYS1.PROCLIB,DISP=SHR
//SYSUADS  DD DISP=SHR,DSN=SYS1.UADS.KJB
//SYSLBC   DD DISP=SHR,DSN=SYS1.BRODCAST
//SYSRACF  DD DISP=SHR,DSN=SYS1.KJB.ICH01
```

`IEFPDSI DD` 语句定义了包含启动任务的过程源 JCL 的数据集或数据集连接。

## 创建新的 BPXPRM 成员

`BPXPRM` 成员包含 USS 环境和相关文件系统的参数。将供应商提供的 `BPXPRM` 成员复制到系统共享参数库中，并使用唯一的后缀重命名它。该后缀必须与 IEASYS 成员中的 `OMVS=` 语句匹配。

需要更新此成员以反映位于大型机 zEnterprise 操作系统卷上的与系统相关的 USS 数据集。

## 创建新的 VATLST 成员

*卷属性列表成员*（VATLST）定义了 DASD 卷的用法。指定的卷要么是永久常驻的，要么是保留的，并且可以具有以下三种使用属性之一：

1. **存储**：作业控制语言不需要指定卷；主要用于非临时数据集。
2. **公共**：作业控制语言不需要指定卷；用于临时或暂存数据集。
3. **私有**：作业控制语言必须指定 `VOL=SER=` 来引用卷。

将供应商提供的 VATLST 成员复制到系统共享参数库中，并使用唯一的后缀重命名它。该后缀必须与 IEASYS 成员中的 `VAL=` 语句匹配。

如果有卷初始化为 `WRK001` 和 `STG001`，则这些卷应位于 VATLST 中，以便为工作和存储提供正确利用。对于这些卷，VATLST 将具有以下条目：

```
VATDEF IPLUSE(PRIVATE),SYSUSE(PRIVATE)
WRK001,1,1,3390    ,N
STG001,1,0,3390    ,N
```

（高亮的 `0` 表示该卷定义为存储；高亮的 `1` 表示该卷定义为公共；第三个选项 `2` 表示该卷定义为私有。）

指定 `N` 允许在共享成员中使用多个工作和存储卷，即使这些卷未与每个系统关联。`N` 表示该卷在启动期间不需要可用。假设一个安装具有：

*   `STG001` 和 `WRK001` 仅在系统 1 上可用
*   `STG002` 和 `WRK002` 仅在系统 2 上可用
*   `STG003` 和 `WRK003` 仅在系统 3 上可用



在本例中，在`VATLST`成员中使用`N`允许共享该成员。如果此位置有`Y`，系统会停止并请求挂载该卷。对挂载请求的响应允许系统启动继续，但使用`N`时则无需此操作。以下是共享成员的一个示例：

```
VATDEF IPLUSE(PRIVATE),SYSUSE(PRIVATE)
WRK001,1,1,3390    ,N
WRK002,1,1,3390    ,N
WRK003,1,1,3390    ,N
STG001,1,0,3390    ,N
STG002,1,0,3390    ,N
STG003,1,0,3390    ,N
```

## 动态转储数据集

动态转储数据集允许每个转储数据集的分配由系统管理，以减少因预定义数据集大小过大而导致的系统效率低下。

类似于下面的命令可以位于共享参数库的共享`COMMND`成员中：

```
COM='DD ALLOC=ACTIVE'
COM='DD ADD,VOL=DMP001'
COM='DD NAME=SYS1.SYSDUMP.&SYSNAME..&JOBNAME..D&YYMMDD..S&SEQ'
COM='D D,STATUS'
```

转储命令包含系统名称（`&SYSNAME`），这允许跨系统共享。这也允许跨多个系统共享公共的 DASD 卷。无需按系统隔离卷，从而在单个系统出现应用程序问题时提供更大的灵活性。如果卷被隔离，则卷被填满的可能性比多个卷在系统间共享时要大。

## 资源访问控制功能

*资源访问控制功能*（RACF）数据集需要转移到非供应商提供的卷上，例如`MVIPL1`（在第 7 章中定义）。保持供应商提供的卷和数据集与新环境分离非常重要。

RACF 通常有两个数据库：主数据库和备份数据库。可以使用 RACF 实用程序`IRRUT400`将这些数据库复制到新卷和新名称。一旦新数据库准备就绪，就需要将模板更新到新大型机 zEnterprise 操作系统卷上 RACF 的级别。更新数据库有两种选择：

*   **立即：** 更新作业控制语言，使其指向大型机 zEnterprise 卷序列上的正确数据集。
*   **使用新的大型机 zEnterprise 卷重新启动系统后：** 系统现在正在引用正确的数据集。

RACF 实用程序`IRRMIN00`更新 RACF 模板。它还更新 RACF 的其他区域，并具有防止数据库降级的保护措施。

根据运行的 RACF 版本和具体设置，可能需要组装 RACF 模块`ICHRDSNT`以反映新的 RACF 数据库名称（*主*和*备份*）。

![image](img/sq.jpg) **注意** `MSTJCL`成员需要更新`DD SYSRACF`语句以反映新的 RACF 数据库名称。

## 添加用户

在 RACF 数据库迁移到新卷之后，定义任何需要访问系统的新用户。根据系统要求，添加用户有两种考虑：

*   使用 RACF 向 RACF 和 TSO/E 定义用户
*   向 RACF 定义用户；然后使用`UADS`将用户添加到 TSO/E

在咨询 IT 人员以确保一致的公司实践后，应决定使用 RACF 还是`UADS`。

## 系统数据集

一些系统数据集可能需要移动或重建以从供应商系统迁移。仔细检查启动数据集和数据集以确定哪些需要关注。可能需要关注的数据集包括以下内容：

**`SYS1.UADS`:** *用户属性数据集*（UADS）定义了可以登录到 TSO/E 的用户。UADS 信息可能驻留在 RACF 数据库中。如果不是，系统将使用`SYS1.UADS`数据集。如果 RACF 因任何原因不可用，拥有`SYS1.UADS`数据集提供了能够登录到 TSO/E 的优势。在良好的安全环境中，RACF 会定期要求新密码；`UADS`数据集则不然。因此，您需要知道用户 ID 和密码才能使用 UADS 数据库。RACF 和`UADS`所需的密码不太可能匹配。

**`SYS1.LOGREC`:** 移动到不同的非供应商提供的卷就足够了。重新定位后，格式化数据集以重新开始记录收集。

**`SYS1.STGINDEX`:** 在非供应商提供的卷上构建新的`SYS1.STGINDEX`数据集就足够了。

**`SYS1.BRODCAST`:** 移动到非供应商提供的卷就足够了。

**`SYS1.DAE`:** 移动到非供应商提供的卷就足够了。

## JES2 迁移注意事项

将供应商提供的 JES2 启动任务成员复制到卷`MVIPL1`上的系统过程库中。为了准备共享该成员，它可以驻留在系统共享过程库中。无需更改名称，因为供应商提供的系统过程库不应包含在新系统配置的串联中。启动任务中有几个项目需要更改。

以下是 JES2 启动任务的示例：

```
//JES2    PROCVERSION=20,MEMBER=JES2SS
//IEFPROC EXEC PGM=HASJES&VERSION,DPRTY=(15,15),TIME=1440,PERFORM=9
//PROC00   DD DISP=SHR,DSN=user.&ZSYS..PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=user.SHARED.PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=system.&ZSYS..PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=system.SHARED.PROCLIB,VOL=SER=MVSHR1,UNIT=3390
//         DD DISP=SHR,DSN=SYS1.PROCLIB
//HASPPARM DD  DSN=system.SHARED.PARMLIB(&MEMBER),DISP=SHR
//HASPLIST DD  DDNAME=IEFRDER
```

此 JES2 启动任务需要进行以下更改：

*   **`PROC`语句：** JES2 参数成员需要更新以反映新系统环境的 JES2 参数成员；在此示例中，成员`JES2SS`包含了 JES2 的参数。
*   **`PROC00`:** 这需要针对新的过程库进行更新。

JES2 参数成员应具有唯一的后缀。将供应商提供的 JES2 参数成员复制到系统共享参数库，并使用新后缀重命名。带后缀的成员名称必须与 JES2 启动任务中指定的名称匹配。

需要进行更改以获取新的 SPOOL 和检查点数据集。根据系统安装环境和要求，可以共享此成员。更新为`MEMBER=`指定的成员；在示例中，它是成员`JES2SS`。

在放置在新系统参数库中的 JES2 参数成员中检查以下语句以进行更改，如下所示：

*   `SPOOLDEF`: 定义 SPOOL 数据集、DASD 卷以及与 SPOOL 相关的其他项目
*   `CKPTDEF`: 定义 JES2 检查点数据集、DASD 卷以及与检查点相关的其他项目

根据环境的不同，可能还需要更改其他项目。这包括诸如网络节点、连接、目的地和应用程序等项目。

下次系统启动将需要 JES2 执行“冷启动”。JES2 的冷启动会格式化 SPOOL 和检查点数据集。更新`IEASYS`成员中指定的`COMMND`成员，以确保正确设置 JES2 启动任务和 JES2 参数。

## 虚拟电信访问方法 (VTAM)

*虚拟电信访问方法*（VTAM）支持系统网络架构（SNA），并提供应用程序编程接口（API）以及其他功能。

VTAM 将需要新的数据集和启动任务。需要考虑以下项目：



# 系统迁移与设置

## VTAM 配置

- 新的系统 `VTAMLIB` 数据集，从供应商提供的数据集中复制，并创建在新卷（例如 `MVSHR1`）上
- 新的系统 `VTAMLST` 数据集，从供应商提供的数据集中复制，并创建在新卷（例如 `MVSHR1`）上
- 新的 VTAM 启动任务放置在非供应商提供的过程库中；可能可以共享该 VTAM 启动任务

目标是确保不再依赖供应商提供的卷。这将消除对供应商卷的需求，同时为新环境进行更改。

启动任务需要进行更改，将新的 `VTAMLST` 和 `VTAMLIB` 数据集放入 `VTAMLST` 和 `VTAMLIB` DD 语句对应的适当拼接顺序中。为简单起见，在系统或 VTAM 重新启动之前，不要对网络进行任何更改，以确保新设置正确。此时，整个供应商网络仍然有效。区别在于启动任务和数据集现在位于新的非供应商提供的卷上。

## 互联网协议活动

TCP/IP 驱动着*互联网协议*（IP）活动。可能涉及许多更改，并且与其他任务一样，建议将启动任务、数据集和支持成员复制到新卷上的新数据集中。下面列出了需要审查的部分项目和数据集。根据系统环境和需求，可能还有更多项目。

- `VTAMLST` 中的 OSA 参数定义
- 用于设备定义和路由的 `TCPPARMS` 参数
- 用于设备定义、以太网、路由的 `PROFILE` 数据集
- 用于 `HOSTNAME`、`DOMAIN`、`NAMESERVER` 的 `DATA` 参数
- 用于 IP 地址和名称的 `/etc/hosts` 文件
- 用于主机和网络的 `HOSTS LOCAL` 数据集

在某个时候，需要执行 `MAKESITE` TSO 命令。它将创建两个后缀为 `ADDRINFO` 和 `SITEINFO` 的数据集。这些将替换现有的 TCP/IP 数据集。这些名称应与供应商系统正在使用的名称不同。TCP/IP 启动任务也需要更新，以便使用此命令创建的新数据集。

## 交互式系统生产力工具 (ISPF)

登录 TSO/E 后，即可使用*交互式系统生产力工具*（ISPF）。它提供了编辑器、浏览器和实用程序。

ISPF 需要更新，以便将登录过程和 CLIST 从供应商提供的卷中移出。使用相同的成员名称将成员复制到新的库中。如果需要修改，则将成员复制到一个新名称，然后修改新成员。请注意，所有将使用新登录过程的用户都需要获得授权才能使用它。

在验证过程中，在测试新用户和登录过程时，让原始系统定义的一个用户 ID 登录到 TSO/E 和 ISPF。这样，当出现错误时，可以有一个用户来处理修改。一旦新的登录过程正常工作，请确保数据集设置正确。以下 TSO 命令将列出拼接状态：`TSO ISRDDN`。此命令可以验证供应商提供的数据集是否不再被登录过程使用。

许多用户将使用默认的登录过程登录 TSO/E 并使用 ISPF。但是，一些用户拥有与 ISPF 面板交互的应用程序，这些应用程序带有面板和菜单。这些应用程序面板提供了多种实现选项，包括以下内容：

- 更新现有菜单
- 创建新菜单
- 创建可从现有菜单选择的新菜单

例如，一个 ISPF 面板可能如下所示：

```
0  Settings      终端和用户参数
1  View          显示源数据或列表
2  Edit          创建或更改源数据
3  Utilities     执行实用程序功能
4  Foreground    交互式语言处理
5  Batch         提交作业以进行语言处理
6  Command       输入 TSO 或工作站命令
7  Dialog Test   执行对话框测试
9  IBM Products  IBM 程序开发产品
10 SCLM          软件配置库管理器
11 Workplace     ISPF 对象/操作工作区
M  More          其他 IBM 产品
```

可能需要将用户应用程序添加到菜单中。该应用程序可以在此处创建其所有菜单项，也可以创建指向另一个面板的链接。示例如下：

```
0  Settings      终端和用户参数
1  View          显示源数据或列表
2  Edit          创建或更改源数据
3  Utilities     执行实用程序功能
4  Foreground    交互式语言处理
5  Batch         提交作业以进行语言处理
6  Command       输入 TSO 或工作站命令
7  Dialog Test   执行对话框测试
9  IBM Products  IBM 程序开发产品
10 SCLM          软件配置库管理器
11 Workplace     ISPF 对象/操作工作区
C  application 1 应用程序 1 描述
M  More          其他 IBM 产品
```

菜单项 "C" 将用户带到另一个面板，该面板包含仅与应用程序 1 相关的项目。如果应用程序 1 有多个菜单选择，则将应用程序移到另一个面板可以消除主屏幕上的混乱。

## 耦合设施

如果需要在系统之间共享数据，则必须在系统中定义 CF 和 SYSPLEX。CF 可能包含以下内容：

- 结构
- 策略
- 日志流
- 工作负载管理器 (WLM)

IBM 文档提供了有关如何为每个独特环境确定最佳配置和设置的信息。随着硬件和软件的进步，增强功能提供了执行相同功能的更好方法。还可能出现新的命令和参数。

在建立 SYSPLEX/耦合设施时请务必小心。最佳做法是为此部分创建一个新的 `IEASYS` 成员，以确保系统能够重新启动。如果系统无法启动，则回退到先前的 `IEASYS` 成员。

如果不需要 CF，则在 `COUPLE` 成员中指定 `COUPLE SYSPLEX(LOCAL)`。有关更多信息，请参考 IBM 文档。

## 共享数据集和卷

如果系统处于需要数据共享的环境中，使用系统管理软件可以确保数据完整性。在无保护的环境中可能会出现问题，导致数据损坏。例如，不同系统同时对数据集进行更新访问可能会导致数据集损坏。系统管理软件可以缓解和管理数据集，禁止同时更新。

有一些软件产品解决方案可以提供安全的数据共享环境。这些解决方案通过对数据访问进行序列化来提供数据完整性，从而为保护数据创建一个更安全的环境。

## 启动新系统环境

初始虚拟化环境已进行了许多更改。为了验证每项修改，应定期执行系统重新启动，以验证和确认这些更改。此时，系统正在使用大型机 zEnterprise 操作系统卷运行，应开始验证。要完成验证过程，请使用以下步骤：

1. 关闭操作系统。
2. 分离所有供应商提供的卷。
3. 重新启动系统。
    1. 如果有错误但系统成功启动，则纠正这些错误。
    2. 如果有错误且系统启动失败，则进行诊断，并仅添加启动系统所需的供应商卷。
4. 重复步骤 1-3，直到系统启动且不再出现与供应商卷相关的错误。



# 验证新系统

此流程的目的是确定是否仍需要供应商提供的卷。验证可能需要挂载一些供应商卷，直到做出适当的更改以消除对这些卷的需求。

当系统在没有挂载任何供应商卷的情况下启动时，系统验证即可开始。除了以下有助于验证的步骤列表外，可能还需要执行其他任务以确定所有更改均正确无误。当这些验证测试成功完成，并且系统上没有挂载任何供应商提供的卷时，用户可以登录到`TSO/E`和`ISPF`，此时进行任何其他必要的更改或补救措施都会容易得多。

1. **验证`DASD`**
   1. **`Q DASD`**：在启动客户操作系统之前，从`z/OS`客户机输入此命令，以验证所需的`DASD`卷已挂载到客户机。
   2. **`d u,dasd,online,,64`**：从`MVS`控制台输入此命令，以验证挂载到客户操作系统的`DASD`在客户操作系统启动后是否在线。
2. **验证主目录**：检查`MVS syslog`中显示主目录名称的消息。
3. **验证用户目录**：在`ISPF 3.4`中，输入为用户目录定义的别名。生成的屏幕将显示目录名称。每个别名需单独输入。
4. **验证`IODF`**：检查`MVS syslog`中显示带有后缀的`IODF`名称的消息。
5. **验证`SMS`**：从`MVS`控制台输入`D SMS`以验证数据集。
6. **验证动态转储数据集**：从`MVS`控制台输入`D D`以验证信息。
7. **验证`VATLST`更改**：从`MVS`控制台输入`d u,,,nnnn,1`。对`VATLST`中的每个单元使用此命令，或输入一个大于 1 的数字以列出`VATLST`分配范围内的所有卷。
8. **验证页面数据集**：从`MVS`控制台输入`D ASM`以验证页面数据集名称。
9. **验证`OMVS/USS`文件系统**：从`MVS`控制台输入`D OMVS,MF`以列出任何挂载失败。
10. **验证`SYSPLEX`**：从`MVS`控制台输入`D XCF`以验证名称。
11. **验证耦合设施**：从`MVS`控制台输入`D XCF,COUPLE`以验证耦合数据集名称。
12. **验证`WLM`**：从`MVS`控制台输入`D WLM`以验证信息。
13. **验证`IPL`信息**：从`MVS`控制台输入`D IPLINFO`以验证信息。
14. **验证`JES2 SPOOL`**：从`MVS`控制台输入`$DSPL`以验证信息。
15. **验证`JES2`检查点**：从`MVS`控制台输入`$DCKPTDEF`以验证信息。
16. **验证启动的任务**：从`MVS`控制台输入`D A,L`以验证所有预期的任务都已列出。

### 总结

本章重点讨论了从供应商提供的环境设置迁移到基于大型机`zEnterprise`卷的新高级设置的过程。这种环境提供了更大的灵活性，包括应用系统维护和配置定制测试环境的能力。

下一章将讨论一些系统管理技术，以及如何使用符号和命名约定来创建简单且易于修改的系统启动。

## 案例研究

## 案例 #1：面向大型机开发人员的单笔记本电脑系统

一位在笔记本电脑上使用大型机环境的开发人员有一个新的需求：针对每个新的操作系统更新来验证软件产品。然而，供应商提供的系统不允许轻松更新。该开发人员与`IT`人员核实，确认将许可操作系统从`zEnterprise`服务器迁移到笔记本电脑是允许的。`IT`人员告知开发人员，解决方案并非如此简单；将卷迁移到环境中需要进行许多系统修改。

开发人员决心设置系统，使得不再需要供应商提供的`z/OS`，并开始为此努力。他希望成为第一个实现这一目标的人，并且没有向技术支持人员寻求帮助。为了执行所需的验证，开发人员开始转换系统，使其运行当前在`zEnterprise`服务器上使用的相同操作系统卷。

![image](img/sq.jpg) **注意** 此过程的第一步是将卷从`zEnterprise`服务器复制到笔记本电脑。

在所有必需的卷传输完毕并且生成的`DASD`文件正确放置后，更新笔记本电脑上的设备映射以访问新的`DASD`文件。传输到笔记本电脑的卷之一是`ZOS1D0`，这是包含第 13 版的操作系统卷。完成从供应商提供的操作系统卷迁移到由企业`IT`团队创建的卷的其余 86 个步骤列举如下。

![image](img/sq.jpg) **注意** 作为迁移过程的一部分，在转换过程的逻辑节点处对`Linux DASD`文件进行系统备份，将最大限度地减少出现错误时恢复所需的工作量。

供应商提供的系统对系统参数成员和卷序列号使用了出色的命名标准。在本案例研究中，前缀/后缀被更改：

- 小写字母`vl`用于供应商提供的卷序列号前缀
- 小写字母`vs`用于供应商提供的系统参数库后缀

以下步骤将供应商提供的卷迁移到一个新的环境，该环境运行由企业`IT`团队创建的操作系统卷：

1. **启动`z/OS`系统**

```
IPL A80 LOADP 0A82vs     供应商 IPL 命令
```

2. **显示来自`z/OS`的系统信息**

```
D IPLINFO
IEE254I  04.40.54 IPLINFO DISPLAY 786
 SYSTEM IPLED AT 07.59.19 ON 10/26/2013
 RELEASE z/OS 01.11.00    LICENSE = z/OS
 USEDLOADvsINSYS1.IPLPARMON 0A82
 ARCHLVL = 2   MTLSHARE = N
 IEASYMLIST =00
 IEASYSLIST =vs(OP)
 IODFDEVICE: ORIGINAL(0A82) CURRENT(0A82)
 IPLDEVICE: ORIGINAL(0A80) CURRENT(0A80) VOLUME(vlRES1)
```

3. **检查`LOAD`成员**

```
IODF     99 SYS1
SYSCAT   vlSYS1113CCATALOG.Zxxx.MASTER
SYSPARM  vs
IEASYM   00
PARMLIB  USER.PARMLIB                                 vlSYS1
PARMLIB  vendor.Zxxx.PARMLIB                          vlRES1
PARMLIB  SYS1.PARMLIB                                 vlRES1
NUCLEUS  1
SYSPLEX  VENDPL
```

4. **创建新的主目录**

将供应商主目录合并到新的主目录中。这将使所有现有数据集保持已编目和可用状态。

如果供应商目录中的任何数据集在卷上未找到，请使用`IDCAMS`实用程序的`delete noscratch`参数来解决此问题。

5. **在供应商数据集中创建新的`LOAD`成员**

```
LOADvs 位于 SYS1.IPLPARM
LOADKB 是通过复制 LOADvs 创建的
```

6. **更新新的`LOAD`成员。** 更改内容

```
SYSCAT   vlSYS1113CCATALOG.Zxxx.MASTER
```

为

```
SYSCAT   MVIPL1113CCATALOG.NEW.MASTER
```

7. **执行新的系统启动**，使用新的`LOAD`成员

```
IPL A80 LOADP 0A82KB
```

8. **构建用户目录`KENB.UCAT`**

通过执行`IDCAMS LISTCAT`来验证用户目录。

9. **为系统数据集高级限定符（`HLQ`）创建别名定义**。创建`KJB`。
10. **构建用于建立系统启动的新数据集**，使其与供应商系统分离

```
KJB.USER.PARMLIB
KJB.SYSTEM.PARMLIB
KJB.vendor.PARMLIB
```

11. **将供应商参数库复制到新库**，以保留所有现有的系统参数

```
将 vendor.Zxxx.PARMLIB 复制到 KJB.vendor.PARMLIB
```

12. **为`LOADKB`成员创建回退方案**，然后进行更新。



13.  通过 ***IPL*** 来验证最近的更改

```
IPL A80 LOADP 0A82KB
```

通过系统日志进行验证；搜索 `KJB.vendor.PARMLIB` 以及成员的选择。

14.  通过搜索系统日志来确定 ***JES2 的启动方式***

```
S JES2,PARM='COLD,NOREQ'

JES2 WAS EXPANDED USING SYSTEM LIBRARY vendor.Zxxx.PROCLIB

JES2      PROC MEMBER=JES2PARM,ALTMEM=JES2BACK
```

15.  ***创建 PROCLIB 库***

```
KJB.vendor.PROCLIB
KJB.SYSTEM.PROCLIB
KJB.USER.PROCLIB
```

16.  ***将 JES2 STC 复制到 `KJB.SYSTEM.PROCLIB`*** 并进行更新

```
//ALTPARM   DD   DSN=KJB.SYSTEM.PARMLIB(&ALTMEM),DISP=SHR
//HASPPARM  DD   DSN=KJB.SYSTEM.PARMLIB(&MEMBER),DISP=SHR
//PROC00    DD   DSN=KJB.USER.PROCLIB,DISP=SHR
//          DD   DSN=KJB.vendor.PROCLIB,DISP=SHR
//          DD   DSN=EUV.SEUVPRC,DISP=SHR
//          DD   DSN=IOE.SIOEPROC,DISP=SHR
//          DD   DSN=EOY.SEOYPROC,DISP=SHR
//          DD   DSN=HLA.SASMSAM1,DISP=SHR
//          DD   DSN=SYS1.PROCLIB,DISP=SHR
```

17.  ***从 `vendor.Zxxx.PARMLIB` 复制到 `KJB.SYSTEM.PARMLIB`***

`JES2PARM` 和 `JES2BACK` - 保持原名。

`MSTJCL00` – 重命名为 `MSTJCLKB`。

18.  ***更新 `MSTJCLKB`*** 以添加 `KJB.SYSTEM.PROCLIB`

```
//IEFPDSI  DD DSN=KJB.SYSTEM.PROCLIB,DISP=SHR
//         DD DSN=vendor.Zxxx.PROCLIB,DISP=SHR
//         DD DSN=SYS1.PROCLIB,DISP=SHR
```

19.  ***在系统日志中搜索 `IEASYS` 成员***

```
IEASYS00 FOUND IN KJB.vendor.PARMLIB
IEASYSvs FOUND IN KJB.vendor.PARMLIB
```

20.  ***更新 `KJB.SYSTEM.PARMLIB`***

```
将 IEASYS00 和 IEASYSvs 复制到 KJB.SYSTEM.PARMLIB

将 IEASYSvs 重命名为 IEASYSKB 并进行更新

在 IEASYSKB 中将 CMD=vs 更改为 CMD=KB
将 MSTRJCL=00 更改为 MSTRJCL=KB - 对应于上一步中创建的 MSTJCLKB

更新了 COMMNDKB
```

`COM='S JES2'` – 允许温启动或冷启动  
`COM='DD ADD,VOL=DMP001'` - 将转储指向新的转储卷。

21.  ***创建 IPLPARM***

创建 `SYS0.IPLPARM`（系统会在查找 `SYS1.IPLPARM` 之前找到此库）。加载成员现在必须位于此处。

```
复制了 LOADvs, LOADKB, LOADKO

更新了 LOADKB -- SYSPARM KB
```

22.  ***将供应商的 IODF 移动到与 `SYS0.IPLPARM` 相同的卷***

```
将 IODF99 复制为 IODF11
```

23.  ***更新 `SYS0.IPLPARM(LOADKB)`***

```
IODF     11 SYS1
```

24.  ***执行 IPL*** 以验证更改

```
IPL A80 LOADP0AA0KB - 新卷替换了供应商卷
```

![image](img/sq.jpg) **注意**   开发人员至此暂停，以检查并验证已更改的成员。

25.  ***检查日志，查看 `vendor.Zxxx` 仍在何处被使用***

```
MSTJCL

JES2

ZFS - vendor.Zxxx.PARMLIB(IOEFSPRM)

TCPPARMS
```

26.  ***检查所有已启动的任务：*** 在控制台上输入 `D A,L`

```
LLA  -- SYS1.PROCLIB (未更改–稍后将使用 MF 版本)
JES2 -- KJB.SYSTEM.PROCLIB
VLF  -- SYS1.PROCLIB (未更改–稍后将使用 MF 版本)
VTAM -- KJB.vendor.PROCLIB – 目前无需更改
DLF  -- SYS1.PROCLIB (未更改–稍后将使用 MF 版本)
RACF -- vendor.Zxxx.PROCLIB – 需要修复
TSO  -- KJB.vendor.PROCLIB
SDSF -- KJB.vendor.PROCLIB
TCPIP -- KJB.vendor.PROCLIB
TN3270 -- KJB.vendor.PROCLIB
HTTPD1 WEBSRV1 -- KJB.vendor.PROCLIB
PORTMAP PMAP -- KJB.vendor.PROCLIB
INETD4 OMVSKERN -- SYS1.PROCLIB (未更改–稍后将使用 MF 版本)
FTPD1 FTPD -- SYS1.PROCLIB (未更改–稍后将使用 MF 版本)
SSHD4 START2 -- SYS1.PROCLIB (未更改–稍后将使用 MF 版本)
```

27.  ***更新 RACF***

将 RACF 过程成员复制到 `KJB.SYSTEM.PROCLIB`

```
更新 MSTJCL
添加 -    //SYSRACF  DD DISP=SHR,DSN=SYS1.KJB.ICH01
更新 - //SYSUADS  DD DISP=SHR,DSN=SYS1.UADS.KJB
保留 -  //SYSLBC   DD DISP=SHR,DSN=SYS1.BRODCAST
```



系统要求组装`***ICHRDSNT***`以设置 RACF 数据库名称。

```
lu IBMUSER – verify RACF is running
```

28. **运行批处理作业以复制数据并将数据集放置到新卷上**

```
Copy SYS1.RACFDS to SYS1.KJB.ICH01
Copy SYS1.BRODCAST to SYS1.BRODCAST
Create SYS1.UADS.KJB
SYS1.UADS  - COPY SYS1.UADS TO SYS1.UADS.KJB and sync with SYS1.BRODCAST
    This job must have TYPRUN=HOLD and have all users signoff TSO
    Release the job via the console $AJ(jobname)
```

29. **重启系统**以验证最近的更改

```
IPL A80 LOADP 0AA0KB
Verify via syslog
//SYSUADS  DD DISP=SHR,DSN=SYS1.UADS.KJB
//SYSLBC   DD DISP=SHR,DSN=SYS1.BRODCAST
//SYSRACF  DD DISP=SHR,DSN=SYS1.KJB.ICH01
Verify within TSO – lu IBMUSER or the vendor supplied userid if not IBMUSER
```

30. **更新`VATLST`**

```
Create VATLSTKB from VATLST00 and update VATLSTKB
Remove - vlSYS1,0,0,3390    ,Y
Add    - WRK001,1,1,3390    ,N
Add    - STG001,1,0,3390    ,N
Update IEASYSKB-- VAL=KB,
```

31. **重启系统**以验证最近的更改

```
IPL A80 LOADP 0AA0KB
Verify using D U,,,devaddr,1 - do this for each volume
0AA6 3390 A             WRK001      PUB/RSDNT
0AAB 3390 O             STG001     STRG/RSDNT
```

32. **更新`JES2 SPOOL`和`CHECKPOINT`**

```
Volumes
  SPL100
  CKP10A
  CKP10P
Run batch jobs
  Define spool space -  SYS1.KJB.HASPACE
  Define Checkpoint 1 - SYS1.JES2.KJB.CKPT
  Define Checkpoint 2 - SYS1.JES2.KJB.CKPT2
Update JES2PARM - KJB.SYSTEM.PARMLIB (must cold start next IPL)
  SPOOLDEF
    DSNAME=SYS1.KJB.HASPACE,
    VOLUME=SPL1
  CKPTDEF
    CKPT1=(DSNAME=SYS1.JES2.KJB.CKPT,
    VOLSER=CKP10P,
    CKPT2=(DSNAME=SYS1.JES2.KJB.CKPT2,
    VOLSER=CKP10A,
```

33. **重启系统**以验证最近的更改

```
IPL A80 LOADP 0AA0KB
Verify via syslog
  $HASP423SPL100IS BEING FORMATTED  - large volume will take some time
*$HASP436 CONFIRM z11 MODE COLD START ON 155
    CKPT1 - VOLSER=CKP10PDSN=SYS1.JES2.KJB.CKPT
    CKPT2 - VOLSER=CKP10ADSN=SYS1.JES2.KJB.CKPT2
    SPOOL - PREFIX=SPL1   DSN=SYS1.KJB.HASPACE
```

34. **更新页面数据集**

```
Run batch job to build page data sets
IEASYSKB– replace PAGE= with: -- based on the names in the batch job
  PAGE=(PAGE.PLPA,
        PAGE.COMMON,
        PAGE.LOCALA,
        PAGE.LOCALB,
        PAGE.LOCALC,L),
```

35. **重启系统**以验证最近的更改

```
IPL A80 LOADP 0AA0KB
Verify via syslog -- Command D ASM - the names should match the previous step
PLPA      68%   OK  0AB2  PAGE.PLPA
COMMON     0%   OK  0AB2  PAGE.COMMON
LOCAL      0%   OK  0AB2  PAGE.LOCALA
LOCAL      0%   OK  0AB2  PAGE.LOCALB
LOCAL      0%   OK  0AB2  PAGE.LOCALC
```

36. **创建 RACF 用户**

- 创建所有所需的用户 ID
- 为每个用户 ID 创建别名
- 将用户 ID 添加到`UADS`并授权登录过程`$userid`和`PROCKJB`

37. **更新`ISPF`**

```
Create KJB.SYSTEM.CLIST
Create KJB.vendor.CLIST
Copy vendor.Zxxx.CLIST to KJB.vendor.CLIST
Create KJB.SYSTEM.ISPPLIB - copy in vendor.Zxxx.ISPPLIB
Copy vendor.Zxxx.PROCLIB(ISPFPROC)  TO  KJB.SYSTEM.PROCLIB(PROCKJB) and update:
  Comment out all vendor data sets
  Update for KJB data sets
  Update for UADS,BRODCAST,CLIST and other data sets
  Update PARM on EXEC statement to call ISPFKJB
Copy vendor.Zxxx.PROCLIB(ISPFCL)  TO  KJB.SYSTEM.PROCLIB(ISPFKJB) and update
Update JES2 to add KJB.SYSTEM.PROCLIB to PROC00 – These are the 1st 3 libraries
  //PROC00    DD   DSN=KJB.USER.PROCLIB,DISP=SHR
  //          DD   DSN=KJB.SYSTEM.PROCLIB,DISP=SHR
  //          DD   DSN=KJB.vendor.PROCLIB,DISP=SHR
```

38. **重启系统**以验证最近的更改

```
IPL A80 LOADP 0AA0KB
```

验证供应商提供的用户 ID 和新创建的用户 ID 是否都能成功登录到`TSO`。



![image](img/sq.jpg) **注意** 第 39 和 40 步是用大型机 zEnterprise 操作系统卷替换供应商操作系统卷的最终准备工作。

39. ***复制 `KJB.vendor.PARMLIB(PROGxx)` 到 `KJB.SYSTEM.PARMLIB(PROGKB)`***
    ```
    将所有供应商.** 数据集的卷从 &SYSR1/2 分别更改为 vlRES1/2
    由于大型机操作系统为单卷，将所有 &SYSR2 更改为 &SYSR1
    将 &SYSS1 更改为 vlSYS1
    检查供应商提供的 IEASYM 成员，确认是否有其他可能的更改
    将 IEASYSKB 中的 PROG=xx 更改为 PROG=KB
    ```

40. ***大型机 zEnterprise 卷的目录条目***
    ```
    创建与大型机 zEnterprise 系统别名同名的用户目录，用于 VSAM zFS 操作系统数据集
    为 VSAM zFS 创建别名
    运行批处理作业以编目 zFS 数据集
    运行作业以将所有大型机 zEnterprise 操作系统数据集间接编目到卷 ******。这样可以使数据集自动编目到启动系统的操作系统卷上
    ```

41. ***IPL AA4 LOADP 0AA0KB - 供应商卷现在在 IPL 期间被全部替换***

![image](img/sq.jpg) **注意** 系统以大型机 zEnterprise 操作系统卷启动。

现在系统正在使用大型机 zEnterprise 卷，消除基于供应商卷的过程就此开始。

42. ***在两个操作系统卷之间搜索系统日志，查找未解析或命名标准不一致的数据集***。可能存在一些必需的系统参数成员仍在供应商系统中或指向供应商系统。例如，在此系统中，`NFS.NFSLIBE` 已更改为 `SYS1.NFSLIBE` 以用于大型机 zEnterprise 卷。

43. ***IBM 命名约定曾为 vendor.Z***

搜索以下 `PARMLIB`/`PROCLIB` 数据集中的 `vendor.Z`：
```
    KJB.vendor.PROCLIB
    KJB.SYSTEM.PROCLIB
    KJB.vendor.PARMLIB
    KJB.SYSTEM.PARMLIB
```
检查成员以确定哪些与系统相关。
通过移除数据集，或将部分或全部内容移至另一个或新建的数据集来更新成员。随着过程的进行，开发者流程将给出示例。

44. ***更新 TCPIP/FTP 及其他***
    ```
    创建 KJB.vendor.TCPPARMS 并复制 vendor.Zxxx.TCPPARMS
    将这些成员从 KJB.vendor.PROCLIB 复制到 KJB.SYSTEM.PROCLIB
      FTPD
      NFSC
      NFSS
      PORTMAP
      TCPIP
      TN3270
    逐一更新 - 将 vendor.Zxxx.TCPPARMS 改为 KJB.vendor.TCPPARMS
    ```

45. ***重启系统*** 以验证最近的更改
    ```
    IPL AA4 LOADP 0AA0KB
    ```

46. ***将 `KJB.vendor.PROCLIB` 中的其他任务复制到 `KJB.SYSTEM.PROCLIB`***，其中包含 `vendor.Zxxx`
    ```
    TSO
    将 TSOKEY00 从 vendor.Zxxx.PARMLIB 复制到 KJB.SYSTEM.PARMLIB
    使用 KJB.SYSTEM.PARMLIB 更新 TSO 任务
    
    VTAM
    VTAMLST – 创建 KJB.SYSTEM.VTAMLST – 复制 vendor.Zxxx.VTAMLST
    VTAMLIB – 创建 KJB.SYSTEM.VTAMLIB – 复制 vendor.Zxxx.VTAMLIB
    将 KJB.SYSTEM.VTAMLIB 添加到 PROGKB 以进行 APF 授权
    使用新的数据集更新 VTAM
    
    VTAMAPPL
    STEPLIB – 创建 KJB.SYSTEM.LINKLIB – 复制 vendor.Zxxx.LINKLIB
    PARMLIB – 将 vendor.Zxxx.PARMLIB(VTAMAPPL) 复制到 KJB.SYSTEM.PARMLIB
    将 KJB.SYSTEM.LINKLIB 添加到 PROGKB 以进行 APF 授权
    使用新的数据集更新 VTAMAPPL
    
    将 KJB.vendor.PROCLIB 中的每个项目末尾加上 2 进行重命名，作为备份（TSO2/VTAM2/VTAMAPPL2）
    ```

47. ***重启系统*** 以验证最近的更改
    ```
    IPL AA4 LOADP 0AA0KB
    ```

48. ***`KJB.SYSTEM.PROCLIB` 的更改***
    ```
    ISPFPROC&PROCKJB
      更新 SYSPROC
        将 vendor.Zxxx.CLIST 替换为 KJB.vendor.CLIST
        将 vendor.Zxxx.PROCLIB 替换为 KJB.vendor.PROCLIB
      更新 ISPPLIB - 将 vendor.Zxxx.ISPPLIB 替换为 KJB.SYSTEM.ISPPLIB
    ```
通过让两个人同时登录 TSO 进行测试，以便在更改不正确时可以修复过程。

49. ***`KJB.SYSTEM.PARMLIB` 的更改***
    ```
    MSTJCLKB – 将 vendor.Zxxx.PROCLIB 替换为 KJB.vendor.PROCLIB
    ```

50. ***重启系统*** 以验证最近的更改


```  
IPL AA4 LOADP 0AA0KB  
```  

51. **备份 IEASYSKB** 至 IEASYSKO  
52. **LPALST**  

```  
从 vendor.Zxxx.LPALIB 创建 KJB.vendor.LPALIB  
在 KJB.SYSTEM.PARMLIB 中构建 LPALSTKB – 从 KJB.vendor.PARMLIB(LPALSTxx) 复制  
更新 IEASYSKB - 将 LPA=xx 改为 LPA=KB  
```  

53. **BPXPRM**  

```  
从 BPXPRMvs 在 KJB.SYSTEM.PARMLIB 中创建 BPXPRMKB  
确保为主机 zEnterprise 卷正确编目了正确的 /dev /etc /var /etc，例如：  
  KJB.TMP  
  KJB.DEV  
  KJB.VAR  
  KJB.VARWBEM  
  KJB.ETC  
  KJB.U  
更新 IEASYSKB - 将 OMVS=vs 改为 OMVS=KB  
```  

54. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

55. **备份 IEASYSKB** 至 IEASYSKO  
56. **移除耦合设施 / SYSPLEX** (**IEASYSKB**)；开发者不需要多系统 sysplex。  
57. 将 **COUPLE=00** 更改为 **COUPLE=KB**  

```  
创建包含 1 行的 COUPLEKB -- COUPLE SYSPLEX(LOCAL)  
保留 GRS=NONE  
添加 GRSCNF=00  
添加 GRSRNL=00  
将 LOADKB 备份至 LOADKO – 移除 SYSPLEX vendorPL  
```  

58. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

59. **备份 IEASYSKB** 至 IEASYSKO  
60. **SMS**  

```  
将 acds, scds, commds 复制到 KJB.acds, scds, commds  
将 IEFSSN00 复制到 KJB.SYSTEM.PARMLIB 并命名为 IEFSSNKB  
更新 IEASYSKB - 将 SSN=00 改为 SSN=KB  
更新 IEFSSNKB – SMS INITPARM – 将 ID=00 改为 ID=KB  
将 KJB.vendor.PARMLIB(IGDSMS00) 复制到 KJB.SYSTEM.PARMLIB(IGDSMSKB)  
  ACDS(SYS1.ACDS)     改为 ACDS(KJB.ACDS)  
  COMMDS(SYS1.COMMDS) 改为 COMMDS(KJB.COMMDS)  
在控制台上输入：SET SMS=KB 命令  
未指定 SCDS..，开发者需要定义源并在此处更正：  
  在 MVS 控制台上输入 SETSMS SCDS(KJB.SCDS) 以设置 SCDS  
在控制台上输入 D SMS 命令  
  SCDS = KJB.SCDS  
  ACDS = KJB.ACDS  
  COMMDS = KJB.COMMDS  
```  

61. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

62. **根据配置 – SYS1.PARMLIB** 应在新配置上编目  

可能需要取消编目 SYS1.PARMLIB  

```  
将主机 zEnterprise 卷上的 SYS1.IBM.PARMLIB 复制到新卷上的 SYS1.PARMLIB  
确保新的 SYS1.PARMLIB 在新环境中已编目  
更新 LOADKB 中的 SYS1.PARMLIB – 更改卷序列号  
```  

63. **检查 SYS1 数据集** 并根据需要处理  

```  
SYS1.LOGREC - 此数据集可在系统重启后复制（然后清除）  
SMF 日志记录  
  这些数据集可以用不同的名称创建和格式化  
  创建 SMFPRMKB 成员并更新  
如果不需要，禁用 SMF 日志记录  
  创建 SMFPRMKB 成员并更新  
    NOACTIVE  
    NOPROMPT  
    JWT(0100)  
更新 IEASYSKB– SMF=KB  
SYS1.STGINDEX– 此数据集可以重新创建  
```  

64. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

65. **可以从成员中移除 USER 库** – 它们都是空的  

```  
USER.CLIST      - ISPFPROC  
USER.ISPPLIB    - ISPFPROC  
USER.LINKLIB    - PROGKB  
USER.LPALIB     - LPALSTKB  
USER.PARMLIB  
USER.PROCLIB    - ISPFPROC  
USER.VTAM.SOURCE  
USER.VTAMLIB    - PROGKB, VTAM  
USER.VTAMLST    - VTAM  
USER.WLM.INPUT  
```  

66. **搜索 vlRES** 以确定更多需要关注的数据集  

```  
LPALSTKB– 未指向系统卷 &SYSR1（在更改为 &SYSR1 之前验证编目是否正确） - 这是一个不一致的问题，因为这些数据集直接指向供应商卷。  
  ISF.SISFLPA(vlRES1)  
  EOY.SEOYLPA(vlRES2)  
  ISP.SISPLPA(vlRES1)  
  TCPIP.SEZALPA(vlRES1)  
PROGKB- 替换为 KJB.vendor 数据集和正确的卷序列号  
  DSNAME(vendor.Zxxx.LINKLIB)                               VOLUME(vlRES1)  
  DSNAME(vendor.Zxxx.VTAMLIB)                               VOLUME(vlRES1)  
  LNKLST ADD NAME(LNKLST00) DSN(vendor.Zxxx.LINKLIB)        VOLUME(vlRES1)  
ISPFPROC– 这完全是基于供应商的 – 无需更改  
```  

67. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

68. **仔细检查成员中的所有 vendor.Z 数据集**  

```  
ZFS– 将 vendor.Zxxx.PARMLIB 替换为 KJB.vendor.PARMLIB  
TCPIP– 将 vendor.Zxxx.VTAMLIB 替换为 KJB.SYSTEM.VTAMLIB  
TN3270– 将 vendor.Zxxx.VTAMLIB 替换为 KJB.SYSTEM.VTAMLIB  
PROGKB  
  将 vendor.Zxxx.LINKLIB 替换为 KJB.SYSTEM.LINKLIB  
  将 vendor.Zxxx.VTAMLIB 替换为 KJB.SYSTEM.VTAMLIB  
确保 KJB. 库在 PROGKB 中已授权  
```  

69. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

70. **SYS1.PROCLIB 不正确**  

```  
vlRES1 上的 SYS1.PROCLIB – 遵循与 SYS1.PARMLIB 相同的过程，使用 zEnterprise 的 SYS1.PROCLIB  
```  

71. **验证所有 SYS1.PARMLIB 和 PROCLIB 的成员**  
72. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

73. **SYS1.DAE** - 从供应商卷复制此数据集  
74. **同步 RACF**  
75. **从 IEASYM00 创建 IEASYMKB**，然后移除：  

```  
SYMDEF(&SYSP1.='vlPRD1')  
SYMDEF(&SYSP2.='vlPRD2')  
SYMDEF(&SYSP3.='vlPRD3')  
SYMDEF(&SYSR2.='vlRES2')  
SYMDEF(&SYSS1.='vlSYS1')  
```  

76. **从供应商卷移动 SYS1.SMS.CNTL**  
77. **将 KJB.vendor.PARMLIB(MMSLST00) 移动到 KJB.SYSTEM.PARMLIB**  

```  
将 SYS1.APPCMSG.CLUSTER 复制到 SYS1.APPCMSG.CLUSTER.KJB  
更新 KJB.SYSTEM.PARMLIB 中的 MMSLST00  
```  

78. **从供应商卷移动 TCPIP.FTP.DATA (FTPD)**  
79. **汇编器数据集名称** 从 HLA 更改为 ASMA  

```  
更新 JES2 PROC00 和 PROGKB  
```  

80. **修复 LNKLST (PROGKB)**  

```  
FFST.SEPWMOD2 应为 FFST.V120ESA.SEPWMOD2  
FFST.SEPWMOD4 应为 FFST.V120ESA.SEPWMOD4  
HLA.SASMMOD1 应为 ASMA.SASMMOD1  
IOA.SIOALMOD 应为 SYS1.SIOALMOD  
```  

81. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

82. **VTAM**—从供应商卷移动以下内容：  

```  
SYS1.DSDBCTRL  
SYS1.DSDB1  
SYS1.DSDB2  
SYS1.TRSDB  
```  

83. **重启系统** 以验证最近的更改  

```  
IPL AA4 LOADP 0AA0KB  
```  

84. **清理编目**  

![image](img/sq.jpg) **注意** 许多数据集别名现在指向正确的主机 zEnterprise 卷，但它们的别名与供应商编目相关。因此，数据集看起来正常，但当供应商卷分离时，系统无法找到它。  

85. **检查每个 HLQ**  

检查数据集所在的所有卷  
取消编目每个数据集 - 可在 ISPF 中使用选项 3.4 完成  
删除别名  
将别名定义到开头创建的新编目  
通过选项 3.4 手动编目数据集  
在此系统上发现的需要立即关注的 HLQ：  

```  
ISF - 已编目在卷 ZOS1D0 上  
CSF - 已编目在卷 ZOS1D0 上  
EOY - 已编目在卷 ZOS1D0 上  
GIM - 已编目在卷 ZOS1D0 上  
CEE - 已编目在卷 ZOS1D0 上  
CBC - 已编目在卷 ZOS1D0 上  
ISP - 已编目在卷 ZOS1D0 上  
IOE – 已编目在卷 ZOS1D0 上  
TCPIP - 已编目在卷 ZOS1D0 和 MVIPL1 上  
```  

86. **分离供应商 DASD 并启动系统**  

![image](img/sq.jpg) **注意** 根据问题情况，可能需要重新连接供应商常驻卷和系统卷，直到所有问题得到解决。  

完成这些更改后，开发者能够启动其虚拟环境，无需依赖供应商提供的 DASD 卷。  

案例 #2：承载主机系统用于软件质量保证测试的服务器级机器  

一个 QA 团队已成功采用在 Linux 主机上运行的虚拟环境。然而，该团队现在需要对操作系统进行定期更新，因为测试需要针对每个可用的操作系统更新进行认证。


IT 人员通知团队，季度操作系统更新已可用。QA 团队确认，季度更新足以满足测试要求。

IT 人员利用从案例 #1 中开发者处获得的信息，开发了一种简化更新的方法。该人员创建了一种使用两个 `z/OS` 客户系统的方法。第一个系统用于进行迁移所需的更改，以脱离供应商提供的操作系统卷。第二个系统用于在发生错误更改时，挂载来自第一个系统的卷。如果更改不正确导致系统无法启动，可以将其卷挂载到第二个系统上并纠正错误。虽然此方法对于大多数修正都有效，但对目录的更改可能需要恢复系统。在这种情况下，之前备份之后所做的所有更改都需要重新执行。

QA 系统从供应商提供的环境迁移到基于大型机 `zEnterprise` 的环境，将使用案例 #1 中创建的流程。该流程唯一的例外是，需要先启动一个 `z/VM` 系统，然后从 `z/OS` 客户系统中执行该流程。

## 第 9 章

![image](img/frontdot.jpg)

## 使用符号定制 z/OS 环境

本章是对运行多个系统所需技术的技术概览，这些技术利用：

*   共享参数库
*   符号替换

所代表的系统作为虚拟客户系统在 `z/VM` 下运行。要使用本文介绍的最优化方法，这些系统并非必须以虚拟客户系统的身份运行，尽管某些参数与虚拟环境相关。虽然了解 MVS 参数和符号使用的一般知识会使本章更易于理解，但这并非必需。

![image](img/sq.jpg) **注意**   关于标准和约定的说明，请参阅附录 B“设置标准和约定”。

## 保留符号

为避免出现意外和不可预测的结果，在设置符号时请注意不要定义 IBM 保留的符号，例如：

*   `&DATE`
*   `&DAY`
*   `&HHMMSS`
*   `&JOBNAME`
*   `&SEC`
*   `&SID`
*   `&SYSCLONE`
*   `&SYSNAME`
*   `&SYSPLEX`
*   `&SYSR1`
*   `&SYSUID`
*   `&TIME`

请参阅 IBM 手册《MVS 初始化和调优参考》以了解有关静态符号的更多信息。

## MVS 操作系统管理

操作系统管理包含许多组件。对于符号使用的讨论，以下三个参数库成员扮演着重要角色，并将在后续章节中依次讨论：

*   **`LOADxx`**：指定与系统相关的项目，例如 I/O 配置、主目录、参数库串联等。
*   **`IEASYMxx`**：定义系统静态符号，这些符号可在其他成员（如 `IEASYS`）中用作替换，从而允许共享成员的同时保持各个系统的唯一性。
*   **`IEASYSxx`**：为定制的系统启动和运行指定系统参数。

## `LOADxx`

`LOAD` 成员为系统初始化指定了许多项目，例如：

*   I/O 定义文件 (IODF)
*   参数库串联
*   系统符号成员 (`IEASYM`)

`LOAD` 成员可以驻留在多个系统参数数据集中。一种常见的做法是将其放置在 `SYSn.IPLPARM` 中，其中 `n` 可以是 0 到 9，例如：

*   `SYS0.IPLPARM`
*   `SYS3.IPLPARM`
*   `SYS9.IPLPARM`

`LOAD` 成员也可能存在于 `SYS1.PARMLIB` 中。放置 `LOAD` 成员和创建参数库设置时请务必小心。需要关注的是，操作系统会尝试定位 `LOAD` 成员，但不会搜索所有 `SYSn.IPLPARM` 或 `SYS1.PARMLIB` 来查找指定的 `LOAD` 成员。当系统找到第一个 `SYSn.IPLPARM` 或 `SYS1.PARMLIB` 时，指定的 `LOAD` 成员必须存在于该参数库中。如果在第一个参数库中未找到，系统将停止并进入等待状态。

与操作系统管理相关的 `LOAD` 成员中的参数为：

```  
SYSPARM  AA
```

`SYSPARM` 参数标识 `IEASYS` 成员的后缀。参数库中的成员名称为 `IEASYSAA`。

```
 IEASYM   AA
```

`IEASYM` 参数标识 `IEASYM` 成员的后缀。参数库中的成员名称为 `IEASYMAA`。

```
PARMLIB  xxx.xxxx.PARMLIB
PARMLIB  yyy.yyyy.PARMLIB
```

`PARMLIB` 语句标识了系统启动所需的成员被搜索的参数库的串联顺序。

```
VMUSERID VM11
```

`VMUSERID` 语句标识了一个作为虚拟客户系统运行的系统。此语句之后的加载参数适用于此客户系统。

```
SYSCAT   RESP01113CICF.VRESP01
```

`SYSCAT` 语句标识卷 `RESP01` 上名称为 `ICF.VRESP01` 的 MASTER 目录。

```
IODF     AA SYS1
```

`IODF` 参数标识 IODF 配置数据集的名称。此数据集必须在系统启动时存在。该数据集的名称是 `SYS1.IODFAA`。

图 9-1 是一个部分 `LOAD` 成员，展示了参数示例。

![9781430264309_Fig09-01.jpg](img/9781430264309_Fig09-01.jpg)

图 9-1. 部分 `LOAD` 成员

## `IEASYMxx`

此参数成员定义了系统静态符号，这些符号能够对系统实施命名标准。它允许控制以下内容：

*   系统名称
*   产品版本
*   产品服务级别
*   参数库成员选择
*   参数库成员覆盖

IBM 提供的一些符号是保留的。其中几个保留符号包括：

*   `&SYSCLONE` - 默认情况下是 `SYSNAME` 的最后两个位置
*   `&SYSNAME` - 系统名称
*   `&SYSPLEX` - MVS sysplex 名称

可能出现在 `IEASYM` 成员中的一些定义示例如下：

```
SYSDEF VMUSERID(MV11) SYSNAME(MV11)
```

这定义了当名为 *`MV11`* 的虚拟系统登录 VM 并启动 `z/OS` 系统时，系统名称为 *`MV11`*。

```
SYSDEF SYMDEF(&SYSR2='&SYSR1')
```

`&SYSR2` 将与 `&SYSR1` 名称相同。这些是 IBM 提供的符号。`&SYSR1` 表示系统启动时包含操作系统的 DASD 卷序列号。根据操作系统所需的空间量和 DASD 卷的大小，可能需要使用多个卷。当设置了此符号定义时，操作系统卷足够大，可以容纳整个操作系统，因此不需要辅助卷。例如，如果操作系统卷是 `ZOSDR1`，那么 `&SYSR1` 和 `&SYSR2` 都设置为 `ZOSDR1`。

```
SYSDEF SYMDEF(&PRODUCT1='R11SL8')
```

在上面的语句中，符号 `&PRODUCT1` 被设置为 `R11SL8`。此符号有助于启动正确的产品版本。它可以实现对产品的版本、发行版和服务级别的隔离。如果有两个版本的 `PRODUCT1` 可用于测试，那么此静态符号可以决定启动哪个版本。例如，假设存在一系列数据集，其前缀如下：

*   `PRODUCT1.R11SL8.`
*   `PRODUCT1.R10SL5.`

命名约定是产品的高级限定符，后跟发行版和服务级别。在此示例中，该产品有两个可用的发行版：

*   发行版 11 服务级别 8
*   发行版 10 服务级别 5

在启动产品时，您可以通过在产品作业控制语言 (JCL) 中使用符号 `&PRODUCT1` 来选择要启动的发行版。

使用此方法的语句示例如下：

```
//STEPLIB  DD  DISP=SHR,DSN=PRODUCT1.&PRODUCT1..LOADLIB
```

根据符号 `&PRODUCT1` 的设置，此 `STEPLIB` 被转换为数据集 `PRODUCT1.R11SL8.LOADLIB`。这只是产品启动过程中的一个语句，可能还需要更多作业控制语句来提供额外的覆盖。

## `IEASYSxx`




`IEASYS` 成员本质上提供了启动所需的系统参数。如果命名规范和成员放置得当，该成员易于管理和维护。

`IEASYS00`（即后缀为`00`的`IEASYS`成员）的一个良好用途是定义所有默认系统参数。使用`IEASYS00`来设置默认参数的优势包括：

-   `IEASYS00`总是在参数库连接中首先被获取。
-   无需在连接中显式指定`IEASYS00`，因为它会被自动获取。
-   常规使用`IEASYS00`可以标准化系统启动。

可能出现在`IEASYS00`中的参数包括：

```
CLPA,
LOGCLS=L,
LOGLMT=999999,
MAXUSER=500,
SQA=(12,24M),
VRREGN=64
```

### `IODF`

`IODF`是一个包含系统输入/输出配置的数据集。该数据集必须存在。数据集的选择是在`LOAD`成员中使用`IODF`参数完成的。例如：

```
IODF     AA SYS1
```

这定义了`IODF`数据集为`SYS1.IODFAA`。因此，当系统启动时，必须存在一个具有此确切名称的数据集。数据集`SYS1.IODFAA`包含成功启动系统所需的所有输入和输出定义。

### 建立共享参数库

在构建一组系统时，无论它们是否连接并共享数据，创建一个易于维护的环境至关重要。一个能极大简化此过程的因素是共享参数库。当系统启动参数被共享时，每个系统都会共享系统组件，从而在系统之间建立一致性。同时，如果设置得当，每个系统可以通过覆盖默认系统参数的能力保持独立性。这提供了通过覆盖不适用于单个系统的参数，或添加适用于单个系统的独特参数来创建独特系统的能力。例如，以下是可能发生这种情况的几个成员：

-   `LNKLST`
    -   包含连接到系统库`SYS1.LINKLIB`的程序库
    -   其他系统库也会被连接：`SYS1.MIGLIB`、`SYS1.CSSLIB`、`SYS1.SIEALNKE`和`SYS1.SIEAMIGE`
-   `LPALST`
    -   包含添加到可分页连接包区（`PLPA`）的只读可重入程序
-   `IEALPA`
    -   修改后的`LPA`（`MLPA`）
    -   包含作为可分页连接包区（`PLPA`）临时扩展添加的可重入模块

### 参数覆盖

本节包含如何处理系统和用户参数需求的示例。

#### 示例 #1 - 共享的`IEASYS`成员设置系统标准

所有系统共享的参数库中包含一个`IEASYS`成员（`IEASYSSH`），该成员包含所有系统的默认参数。`SH`后缀与任何特定系统无关；它代表该成员在系统间共享。

在每个系统上，都有一个仅对该系统可用的独特参数库。参数库连接如下：

```
system.SHARED.PARMLIB            存放 IEASYSSH
user.MV1.PARMLIB                 存放 IEASYS01
SYS1.PARMLIB                     默认操作系统成员
```

在系统`MV11`上，有一个`IEASYS`成员（`IEASYS01`），其中包含`IEASYSSH`中没有的参数。单个系统中的参数不会覆盖`IEASYSSH`中的任何参数。例如，`IEASYSSH`成员可能包含以下参数（部分展示）：

```
CLPA,
CMB=(UNITR,COMM,GRAPH,250),
LOGCLS=L,
LOGLMT=999999,
MAXUSER=255,
PAGE=(PAGE.&ZSYS..PLPA,
      PAGE.&ZSYS..COMMON,
      PAGE.&ZSYS..LOCALA,
      PAGE.&ZSYS..LOCALB,
      PAGE.&ZSYS..LOCALC,L),
VRREGN=64
```

个别成员`IEASYS01`可能包含以下参数（部分展示）：

```
CMD=(DD,01,SS),
CLOCK=(SS,L),
CON=SS,
```

这个示例允许一个公共的`IEASYS`成员包含所有相关的公共参数，使每个系统相似，同时允许每个系统保持独立。

启动系统`01`的`LOAD`成员包含一个`SYSPARM`语句，例如：

```
SYSPARM  (SH,01,L)
```




此语句指示系统使用 `IEASYSSH` 和 `IEASYS01` 成员，并同时告知系统在操作员控制台显示 `IEASYS` 的内容。`IEASYS` 的串联顺序如下：

- `IEASYS00`
- `IEASYSSH`
- `IEASYS01`

**示例 #2 - 共享的 IEASYS 成员被各系统覆盖**

所有系统共享的参数库使用 `IEASYS00` 成员作为各系统的默认参数。`IEASYS00` 始终位于串联顺序的首位，此为默认设置。

在每个系统上，都有一个仅与该系统关联的专用参数库。此库中包含一个 `IEASYS` 成员，该成员包含仅适用于该系统的语句。参数库的串联顺序如下：

```
system.SHARED.PARMLIB            存放 IEASYS00 的位置
user.MV1.PARMLIB                 存放 IEASYS01 的位置
SYS1.PARMLIB                     默认操作系统成员
```

在本例中，`IEASYS01` 使用了与 `IEASYS00` 部分相同但选项不同的参数。例如，成员 `IEASYS00` 包含以下参数（部分展示）：

```
CMD=ZD
LPA=ZD
PROG=ZD
```

成员 `IEASYS01` 包含以下参数（部分展示）：

```
CMD=(ZD,01)
LPA=(ZD,01)
PROG=(ZD,01)
```

成员 `IEASYS00` 中带有 `ZD` 后缀的参数用于系统启动，且不包含任何额外修改。

在 `IEASYS01` 中，开发团队希望沿用相同的系统启动设置并添加额外参数。由于 `IEASYS00` 在所有串联顺序中均排在首位，后续 `IEASYS` 成员中的任何参数值都将覆盖 `IEASYS00` 的设置。当串联顺序中包含多个 `IEASYS` 成员时，位于串联顺序最底部的 `IEASYS` 成员中的参数值将成为最终使用值。

这样，一个通用的 `IEASYS` 成员可以包含成功启动系统所需的所有参数，同时也允许单个系统覆盖这些参数。如果开发团队覆盖了某个导致系统启动失败的参数，他们可以回退到使用 `IEASYS00` 的系统默认设置，从而成功启动系统并修复故障。

用于启动系统 01 的 `LOAD` 成员包含一个 `SYSPARM` 语句，例如：

```
SYSPARM  (01,L)
```

此语句指示系统使用成员 `IEASYS01`，并同时告知系统在操作员控制台显示 `IEASYSxx` 的内容。`IEASYS` 的串联顺序如下：

- `IEASYS00`
- `IEASYS01`

确定所有将使用分布式平台服务器的系统需求至关重要。一旦收集完所有需求，即可在共享参数库中设置默认系统参数。共享参数库可为 `MVS`、`JES` 及系统产品的启动建立多项功能。

以下章节将分析系统启动时各参数间的互锁关系。

## LOADxx 成员

在虚拟化环境中运行 `z/OS` 时，会使用多种技术来区分各个系统。这些技术易于实现。图 9-2 展示了一个 `LOAD` 成员的片段，该成员可作为多系统的共享成员使用。

![9781430264309_Fig09-02.jpg](img/9781430264309_Fig09-02.jpg)

图 9-2. 共享 LOAD 成员片段

下文将对 图 9-2 中若干语句进行简要说明。每个参数的详细说明请参阅 IBM 手册《MVS 初始化和调优参考》。

## SYSPARM 语句

`SYSPARM` 语句指定了系统启动期间需要串联的 `IEASYS` 成员的**后缀**。在本例中，它仅指定了一个成员（`IEASYSSS`）。该后缀可能表示该 `IEASYS` 成员在一组***共***享***系***统（`SS`）中是通用的。

系统启动时，`SYSPARM` 语句按以下顺序处理：

- `IEASYS00`
- `LOAD` 成员中的 `SYSPARM` 语句
- `IEASYM` 成员中的 `SYSPARM` 语句
- 操作员覆盖



# 参数库连接与成员后缀

在参数库连接中，允许存在具有相同后缀的 `IEASYS` 成员。`IEASYS00` 始终排在最前面，如果所有成员或操作员均未指定，系统将在启动时仅使用 `IEASYS00` 作为唯一成员。要验证使用了正确的 `IEASYS` 成员，请在系统启动期间检查系统控制台。控制台会显示所有被选中的成员及其所在数据集的讯息。

系统确定 `IEASYS` 连接顺序的方法具体且有多种可能性。请参考 IBM 文档，以确定给定配置所使用的具体方法。

## `IEASYM` 语句

`IEASYM` 参数指定了包含系统静态符号的 `IEASYM` 成员的后缀。多个后缀（以逗号分隔）会将指定的成员连接起来。

此 `LOAD` 成员示例指定了一个成员 `IEASYMSS`，其定义为 "`IEASYM SS`"。

## `VMUSERID` 语句

在第一个 `VMUSERID` 语句之后的各个参数，是针对该参数所指定的系统。此规则一直适用，直到遇到下一个 `VMUSERID` 语句或负载成员结束。`VMUSERID` 语句指示其右侧列出的名称是一个虚拟的 z/OS 客户系统。

## `PARMLIB` 语句

`PARMLIB` 语句定义了系统启动时成员搜索顺序的连接。诸如 `IEASYS` 之类的成员可以位于该连接中的任意参数库内。

如果 `SYS1.PARMLIB` 不在连接中，则系统默认会将其置于连接末尾。当 `SYS1.PARMLIB` 出现在连接列表中时，它将按 `PARMLIB` 语句列出的顺序排列。

IBM 要求必须包含 `SYS1.PARMLIB` 数据集。其主要用途是提供系统启动成员。`SYS1.PARMLIB` 数据集是存放 IBM 系统成员的位置。

## `IODF` 语句

`IODF` 参数指定了 `IODF` 数据集。此处所有系统所代表的 `IODF` 定义均相同。系统搜索的 `IODF` 数据集名称为 `SYS1.IODFFF`。不同系统可能使用不同的 `IODF` 配置。某些系统可能需要特定的特殊硬件，而另一些则不需要。在小型环境中，共享所有硬件配置比针对特殊需求创建单独的配置更为简便。

## `SYSCAT` 语句

`SYSCAT` 参数标识了系统的主目录。前六个字符（第 10–15 列）标识了主目录所在的 DASD 卷序列号。该参数的最后部分标识了主目录的名称。主目录名称从第 20 列开始。其名称为 `CATALOG.NEW.MASTER`。

所示 `LOAD` 成员片段中代表的系统使用着一个共享的主目录。每个 `SYSCAT` 规范的名称和位置都相同。

## `IEASYS` 成员

在使用多个操作系统版本和发行版的环境中，制定能够轻松引入新版本的标准至关重要。图 9-3 详细展示了一个部分 `IEASYS` 成员。

![9781430264309_Fig09-03.jpg](img/9781430264309_Fig09-03.jpg)

图 9-3。`IEASYS` 成员（部分）

此成员包含许多命名标准。以下是命名标准的一部分：

- `01` — 每次出现时，“1”代表“系统 1”。后缀是两个字符，因此有一个前导零。
- `ZB` — 每次出现时，“B”代表操作系统发行版。“Z”代表“z/OS”。
- `MV1` — 每次出现时代表部分系统名称。“1”代表“系统 1”。

这些内容的讨论将在本章的“从头到尾使用符号”部分进行。

## 创建共享主目录

在此讨论的多系统环境中，需要共享主目录以允许共享参数库和其他关键数据集。

在创建用于跨系统共享的主目录时，务必审查 IBM 提出的关于正确定义的建议。随着软件的发展，审查当前文档将有助于创建更好的整体环境。

## 使用系统符号进行操作

使用符号操作系统参数在系统管理中至关重要。创建命名标准能够实现诸如 `LOAD` 和 `IEASYS` 等成员的共享。

假设设置了以下符号：

```
SYSDEF  VMUSERID(MV11) SYSNAME(MV11)
SYSDEF  SYMDEF(&SYSR2='&SYSR1')
        SYMDEF(&ZSYS='MV&SYSCLONE(1:1)')
```

为这些符号分配了以下值：

```
&ZSYS = MV1
&SYSCLONE = 11  - 默认情况下，&SYSCLONE 是 SYSNAME 的最后两个位置
```

### 操作系统 DASD 卷序列号

假设操作系统 DASD 卷使用的是附录 B 中概述的命名约定。本例中，DASD 卷序列号为 `ZOSDR1`。第四位 `D` 代表 z/OS 的发行版。

用户想要使用操作系统发行版 13 启动系统，他要启动的是系统 `MV11`。当用户检查 `LNKLST` 和 `LPALST` 的设置时，发现如下内容：

- `LNK=(ZD,01,SS,MM,L)`，
  - `ZD` 指的是 z/OS (`Z`) 发行版 13 (`D`)
- `LPA=(ZD,01,MM,L)`，
  - `01` 指的是系统 1，带有一个前导零以构成两个字符的后缀

该设置有效，并且用户对正在生效的正确操作系统成员感到满意。

当用户查看 `IEASYS` 成员时，其表示形式为：

```
LNK=(Z&SYSR2(4:1),0&ZSYS(3:1),SS,MM,L),
LPA=(Z&SYSR2(4:1),0&ZSYS(3:1),SS,MM,L),
```

系统符号 `&SYSR2` 代表用于启动系统的 DASD 卷。`4:1` 指示系统提取卷序列号的第四位，并使用该位置的单一字符，即字母 `D`。“D”代表操作系统发行版 13。图 9-4 展示了这些关系。

![9781430264309_Fig09-04.jpg](img/9781430264309_Fig09-04.jpg)

图 9-4。通过库成员选择建立的 DASD 卷序列号关系

## 页面数据集命名标准

图 9-5 展示了 `IEASYS` 成员内的页面数据集参数以及符号的转换。该图表明，当使用唯一的系统命名标准时，页面数据集的命名约定可以轻松转换为通用的共享设置。

假设 `&SYSNAME` 为 `MV23`。

![9781430264309_Fig09-05.jpg](img/9781430264309_Fig09-05.jpg)

图 9-5。页面数据集名称及其转换

在此示例中，每个系统对页面数据集都有类似的需求。但是，该示例并未假设这些数据集具有相同的大小。由于数据集是预定义的，只要 `LOCAL` 数据集的数量相同，就允许存在更大或更小的数据集。大小取决于系统环境的使用情况。页面数据集的类型包括：

- `PLPA` — 代表可分页链接包区域
- `COMMON` — 公共区域分页，如果 `PLPA` 溢出则包含 `PLPA`
- `LOCAL` — 私有区域和 VIO 页面

以下是关于 `PLPA` 数据集的命名约定示例：

- `PAGE.P01.PLPA` — 系统 01 的名称
- `PAGE.P08.PLPA` — 系统 08 的名称
- `PAGE.P16.PLPA` — 系统 16 的名称
- `PAGE.P23.PLPA` — 系统 23 的名称

`COMMON` 和 `LOCAL` 等其他页面数据集的数据集命名结构相同。这展示了在多系统上页面数据集使用符号的用法。它也简化了系统管理。

## 启动 z/OS 虚拟客户

当在虚拟的 z/VM 客户内部输入以下命令时，将启动 z/OS 操作系统：

```
IPL 21BF CLEAR LOADP 2099SDM
```

`IPL` 命令是系统启动的方式。`IPL` 代表*初始程序加载*。

`21BF` 是操作系统卷的地址。


```markdown

