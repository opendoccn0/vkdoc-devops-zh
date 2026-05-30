# 七、使用 Stackdriver（Google Operations）和 Grafana 的 GKE 仪表板

在本章中，您将学习如何使用 Stackdriver (Google Operations)和 Grafana 为 GKE 创建仪表板。以下是涵盖的主题:

*   Google Stackdriver 介绍(云运营)
*   使用 Grafana 设置 Google stack driver(Google Operations)

## Google Stackdriver 简介(Google Operations)

Google stack driver(Google Operations)是一项监控服务，为 IT 团队提供关于在 GCP 和亚马逊 Web 服务(AWS)公共云上运行的应用和虚拟机(VM)的性能数据。它基于`collectd`，一个收集系统和应用性能指标的开源守护程序。它包括特别关注 Kubernetes 操作符和其他 Kubernetes 特性的功能，比如 CPU 和内存利用率。可以通过其基础架构、工作负载和容器来查看集群信息。

Grafana 是一个开放的观察平台，可以作为可视化层与 Google Operations 一起使用。

在这一章中，你将学习如何使用 Helm 模板安装 Grafana。我们将使用在第五章中部署在 GKE 集群上的 Sock Shop 应用，并将 Google Operations 配置为后端，Grafana 可以使用它来创建仪表板，显示关于集群和其上运行的应用的关键可观察性细节。

## 使用 Grafana 设置 Google stack driver(Google Operations)

在本节中，我们将使用 Helm 图表和模板在集群中的专用名称空间(在第六章中创建)中部署 Grafana。Helm 是 Kubernetes 的开源包管理器。Grafana 内置了对 Google 操作的支持(Stackdriver)。

### 设置环境

![img/495003_1_En_7_Fig2_HTML.jpg](img/495003_1_En_7_Fig2_HTML.jpg)

图 7-2 API 仪表板导航

![img/495003_1_En_7_Fig1_HTML.jpg](img/495003_1_En_7_Fig1_HTML.jpg)

图 7-1 API 仪表板导航

*   **第一步:**使用 Google Operations 的第一步是在你的项目(“教程项目”)上启用云资源管理器 API。为此，转到 API 仪表板屏幕(图 7-1 和 7-2 )。

![img/495003_1_En_7_Fig3_HTML.jpg](img/495003_1_En_7_Fig3_HTML.jpg)

图 7-3 云资源管理器 API

*   **第二步**:搜索云资源 API，点击链接上的云资源管理器 API(图 7-3 )。

![img/495003_1_En_7_Fig4_HTML.jpg](img/495003_1_En_7_Fig4_HTML.jpg)

图 7-4 启用云资源管理器 API

*   点击启用按钮(图 7-4 )。

![img/495003_1_En_7_Fig5_HTML.jpg](img/495003_1_En_7_Fig5_HTML.jpg)

图 7-5 启用的云资源管理器驱动程序

*   **第三步:**点击启用按钮，会出现如图 7-5 所示的页面。现在，项目已经启用了云资源管理器驱动程序。

### 在 GKE 集群上部署和验证应用部署

由于我们在第六章末尾删除了已部署的应用，因此重复前面的步骤来部署 Sock Shop 应用。在本节中，我们通过运行以下命令来验证 Sock Shop 应用在 GKE 集群上的部署:

![img/495003_1_En_7_Fig6_HTML.jpg](img/495003_1_En_7_Fig6_HTML.jpg)

图 7-6 列出应用部署

*   **命令:** `kubectl get services –n sock-shop`

*   **输出:**下面的输出(图 7-6 )将是执行前面命令的结果。

![img/495003_1_En_7_Fig7_HTML.jpg](img/495003_1_En_7_Fig7_HTML.jpg)

图 7-7 部署的应用

*   将浏览器指向这个 URL(前面截图中的`http://35.188.192.249`)，检查您的应用是否可访问(图 7-7 )。

### 部署 Grafana

在本节中，我们使用一个 Helm 图表和模板在集群中的一个专用名称空间中部署 Grafana。Helm 是 Kubernetes 的开源包管理器。

![img/495003_1_En_7_Fig8_HTML.jpg](img/495003_1_En_7_Fig8_HTML.jpg)

图 7-8 Helm 初始化

*   **步骤 1:** 执行以下命令初始化 Helm。

*   **命令:** `helm init`

*   **输出:**执行前面的命令后会产生下面的输出(图 7-8 )。

![img/495003_1_En_7_Fig9_HTML.jpg](img/495003_1_En_7_Fig9_HTML.jpg)

图 7-9 Helm repo 更新

*   **步骤 2:** 执行以下命令更新本地 Helm 库。

*   **命令:** `helm repo update`

*   **输出:**执行前面的命令后会产生下面的输出(图 7-9 )。

![img/495003_1_En_7_Fig10_HTML.jpg](img/495003_1_En_7_Fig10_HTML.jpg)

图 7-10 下载 Grafana

*   **第三步:**执行以下命令下载 Grafana。

*   **命令:** `helm fetch stable/grafana --untar`

*   **输出:**图 7-10 显示了前一条命令执行后的输出。

![img/495003_1_En_7_Fig11_HTML.jpg](img/495003_1_En_7_Fig11_HTML.jpg)

图 7-11 在 Grafana 中创建名称空间

*   **步骤 4:** 通过执行以下命令，创建一个专用于 Grafana 的名称空间，该名称空间将部署在同一个集群中。

*   **命令:** `kubectl create ns grafana`

*   **输出:**执行前面的命令后会产生下面的输出(图 7-11 )。

![img/495003_1_En_7_Fig12_HTML.jpg](img/495003_1_En_7_Fig12_HTML.jpg)

图 7-12 在 Grafana 中创建名称空间

*   **第五步:**现在我们将使用 Helm 图表来创建`.yaml`文件。执行以下命令:

*   **命令:** (1) `helm template grafana –namespace grafana grafana > grafana.yaml`

*   **命令:** (2) `ll`

*   运行前面的命令列出创建的`grafana.yaml`文件。

*   **输出:**图 7-12 显示了前面第一个命令的输出。

![img/495003_1_En_7_Fig13_HTML.jpg](img/495003_1_En_7_Fig13_HTML.jpg)

图 7-13 Grafana `.yaml`文件的输出

*   图 7-13 显示了执行前面第二个命令的结果输出。

![img/495003_1_En_7_Fig14_HTML.jpg](img/495003_1_En_7_Fig14_HTML.jpg)

图 7-14 使用 YAML 配置部署 Grafana

*   **步骤 6:** 现在已经创建了`.yaml`文件，运行下面的命令来部署 Grafana。

*   **命令:** `kubectl apply -f grafana.yaml -n grafana`

*   **输出:**图 7-14 显示执行前一条命令后的输出。

![img/495003_1_En_7_Fig15_HTML.jpg](img/495003_1_En_7_Fig15_HTML.jpg)

图 7-15 Grafana 的 pod 列表

*   **步骤 7:** 部署后，使用以下命令验证安装。

*   **命令:** `kubectl get pods -n grafana`

*   **输出:**图 7-15 显示了前一条命令的输出。

### 与 Grafana 装置连接

前面的步骤将在部署 Sock Shop 应用的同一个集群中执行 Grafana 的安装。以下是用于连接 Grafana 安装的步骤。

![img/495003_1_En_7_Fig16_HTML.jpg](img/495003_1_En_7_Fig16_HTML.jpg)

图 7-16 Grafana 安装的密钥

### 连接 Grafana

**步骤 1:** 要连接 Grafana，首先使用以下命令获取密码，并复制输出。

**命令:**
```
kubectl get secret --namespace grafana release-name-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

**输出:** 图 7-16 显示了前一条命令的输出。

![img/495003_1_En_7_Fig17_HTML.jpg](img/495003_1_En_7_Fig17_HTML.jpg)

图 7-17 将 Grafana Pod 详细信息设置到变量中

运行该命令后，下面是生成的输出示例。(在进入下一步之前，请检查您的具体设置值。)

```
MWQ7yUKCKT4uSSl2eP7eOYmEOC10I5423oxdyzU9
```

**步骤 2:** 要在当前会话中使用 Pod 名称，使用以下命令，将 Grafana Pod 的名称捕获为变量。

**命令:**
```
export GRAFANA_POD=$(kubectl get pods --namespace grafana -l "app=grafana,release=grafana" -o jsonpath="{.items[0].metadata.name}")
```

**输出:** 图 7-17 显示了前面命令的输出。

![img/495003_1_En_7_Fig18_HTML.jpg](img/495003_1_En_7_Fig18_HTML.jpg)

图 7-18 获取 Grafana Pod 名称

**步骤 3:** 要启用对 Grafana UI 的访问，请使用 port forwarding 命令。在运行 port forwarding 命令之前，使用第一个命令获取 Grafana Pod 名称，并将该名称复制到第二个命令中。

**命令 (1):**
```
kubectl get pods -n grafana
```

**命令 (2):**
```
kubectl port-forward release-name-grafana-6bc7fbfc47-bhgtn 3000 -n grafana
```

**输出:** 图 7-18 显示了命名 Grafana Pod 的代码输出。

![img/495003_1_En_7_Fig19_HTML.jpg](img/495003_1_En_7_Fig19_HTML.jpg)

图 7-19 用于访问 Grafana 的端口转发详细信息

图 7-19 是端口转发的输出。它将设置 Grafana 在端口 3000 上运行。

![img/495003_1_En_7_Fig20_HTML.jpg](img/495003_1_En_7_Fig20_HTML.jpg)

图 7-20 访问 Grafana

**步骤 4:** 将端口更改为 3000 后，现在导航到云壳中的 web 预览，以访问 UI。导航至右上角的网络预览图标➤更改港口➤ 3000(图 7-20 )。

![img/495003_1_En_7_Fig21_HTML.jpg](img/495003_1_En_7_Fig21_HTML.jpg)

图 7-21 Grafana 登录页

**步骤 5:** 步骤 4 将在浏览器中显示 Grafana 仪表板。输入“admin”作为用户名，并输入您在步骤 1 中生成的特定于设置的密码(下面的密码用于作者的设置)，如图 7-21 所示。

```
MWQ7yUKCKT4uSSl2eP7eOYmEOC10I5423oxdyzU9
```

![img/495003_1_En_7_Fig22_HTML.jpg](img/495003_1_En_7_Fig22_HTML.jpg)

图 7-22 Grafana 主页

输入用户名和密码后，将显示仪表盘，如图 7-22 所示。

### 数据源配置

![img/495003_1_En_7_Fig23_HTML.jpg](img/495003_1_En_7_Fig23_HTML.jpg)

图 7-23 添加数据源图标

**第一步:** 点击添加数据源图标(图 7-23 )。

![img/495003_1_En_7_Fig24_HTML.jpg](img/495003_1_En_7_Fig24_HTML.jpg)

图 7-24 搜索数据源

**第二步:** 在搜索文本框中输入“Stack”搜索 Stackdriver (Google Operations)数据源。这将显示包括 Stackdriver (Google Operations)数据源的列表。点击选择按钮(图 7-24 )。

![img/495003_1_En_7_Fig25_HTML.jpg](img/495003_1_En_7_Fig25_HTML.jpg)

图 7-25 Stackdriver (Google Operations)验证屏幕

**第三步:** 选择数据源后，会出现 Stackdriver (Google Operations)认证界面(图 7-25 )。

![img/495003_1_En_7_Fig26_HTML.jpg](img/495003_1_En_7_Fig26_HTML.jpg)

图 7-26 上传帐户密钥文件

**第四步:** 在此屏幕上传可以从服务下载的服务账号密钥文件，如图 7-26 所示。

要下载服务帐户密钥文件，请执行以下步骤。

![img/495003_1_En_7_Fig27_HTML.jpg](img/495003_1_En_7_Fig27_HTML.jpg)

图 7-27 服务帐户

**步骤 1:** 点击 IAM &管理菜单下的服务账户链接(图 7-27 )。

![img/495003_1_En_7_Fig28_HTML.jpg](img/495003_1_En_7_Fig28_HTML.jpg)

图 7-28 服务帐户屏幕

**第二步:** 上一步会将用户重定向到以下屏幕，该屏幕列出了该项目中创建的所有服务帐户，如图 7-28 所示。

![img/495003_1_En_7_Fig29_HTML.jpg](img/495003_1_En_7_Fig29_HTML.jpg)

图 7-29 创建密钥

**第三步:** 点击动作栏中的三个点，点击下拉列表中的创建关键链接，如图 7-29 所示。

![img/495003_1_En_7_Fig30_HTML.jpg](img/495003_1_En_7_Fig30_HTML.jpg)

图 7-30 创建私钥屏幕

**第四步:** 点击创建键将显示以下画面。选择 JSON 密钥类型并点击创建按钮(图 7-30 )。

![img/495003_1_En_7_Fig31_HTML.jpg](img/495003_1_En_7_Fig31_HTML.jpg)

图 7-31 私钥屏幕

**第五步:** 创建按钮将显示以下保存在您电脑屏幕上的私钥(图 7-31 )。

![img/495003_1_En_7_Fig32_HTML.jpg](img/495003_1_En_7_Fig32_HTML.jpg)

图 7-32 服务密钥文件

**第六步:** 文件将被保存到电脑的下载文件夹中(图 7-32 )。

![img/495003_1_En_7_Fig33_HTML.jpg](img/495003_1_En_7_Fig33_HTML.jpg)

图 7-33 认证保存和测试屏幕

从图 7-26 所示的屏幕上传该服务密钥文件。点击保存&测试按钮(图 7-33 )。

![img/495003_1_En_7_Fig34_HTML.jpg](img/495003_1_En_7_Fig34_HTML.jpg)

图 7-34 认证成功屏幕

认证成功后，将显示以下屏幕(图 7-34 )。

### 设置 Grafana 仪表板

以下步骤将为我们的项目设置 Grafana 仪表板。

![img/495003_1_En_7_Fig35_HTML.jpg](img/495003_1_En_7_Fig35_HTML.jpg)

图 7-35 Grafana 仪表板屏幕

**第一步:** 点击【创建】后点击【仪表板】，如图 7-35 所示。

如果需要，可以从以下链接下载 Grafana 仪表板: [`https://grafana.com/grafana/dashboards`](https://grafana.com/grafana/dashboards) 。

![img/495003_1_En_7_Fig36_HTML.jpg](img/495003_1_En_7_Fig36_HTML.jpg)

图 7-36 Grafana 仪表板新面板屏幕

**第二步:** 点击仪表板，将显示以下画面。选择添加查询(图 7-36 )。

![img/495003_1_En_7_Fig37_HTML.jpg](img/495003_1_En_7_Fig37_HTML.jpg)

图 7-37 Grafana 新仪表板屏幕

*   **步骤 3**：在新的仪表板屏幕上选择所需的服务、指标和其他设置以获取数据（图 7-37）。

![img/495003_1_En_7_Fig38_HTML.jpg](img/495003_1_En_7_Fig38_HTML.jpg)

图 7-38 Grafana 仪表板查询选择屏幕

*   **步骤 4**：对于我们的目的，我们选择的服务是计算，度量是 CPU 利用率（图 7-38）。

![img/495003_1_En_7_Fig39_HTML.jpg](img/495003_1_En_7_Fig39_HTML.jpg)

图 7-39 与计算 CPU 利用率相关的数据

*   **第五步**：选择前面的选项，与计算 CPU 利用率相关的实时数据将开始出现，如图 7-39 所示。该数据可以根据需要进行定制。

![img/495003_1_En_7_Fig40_HTML.jpg](img/495003_1_En_7_Fig40_HTML.jpg)

图 7-40 服务和度量选择

*   **步骤 6**：接下来，我们选择 Logging 作为服务，Log bytes 摄取作为度量（图 7-40）。

![img/495003_1_En_7_Fig41_HTML.jpg](img/495003_1_En_7_Fig41_HTML.jpg)

图 7-41 日志相关数据

*   **第七步**：选择我们的选项后，与我们的日志相关的实时数据将开始出现（图 7-41）。这可以根据需要进行定制。

## 摘要

在本章中，我们学习了如何设置 Grafana 和使用 Grafana 仪表板来显示 Google stack driver（Google Operations）指标。在下一章中，我们将学习使用 Sysdig 进行 GKE 监控。