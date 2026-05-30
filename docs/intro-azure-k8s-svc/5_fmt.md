# 五、部署 Azure Kubernetes 服务

Azure Kubernetes Service (AKS)通过提供托管的 Kubernetes 即服务平台，简化了 Kubernetes 集群的部署。通过将健康监控和维护以及主节点管理等日常任务卸载到 Azure 平台，降低了管理 Kubernetes 的操作复杂性。

在本章中，我们将探讨如何使用 Azure 门户、Azure CLI、Azure 资源管理器(ARM)模板和 Terraform 部署 AKS 集群。我们将回顾每个部署选项的流程，然后解释其他功能配置，如高级网络、Azure Active Directory 集成和监控。在本章结束时，您将对 AKS 部署过程、选项和步骤有一个很好的了解。

## Azure Kubernetes 服务部署概述

您可以使用几种方法部署 AKS 集群。每种方法都有自己的优点，选择如何部署 AKS 集群取决于您的偏好和场景。但是，您必须提供一些在所有这些方法中部署 AKS 集群所需的强制参数。我们将在接下来的章节中讨论这些参数是什么。

## 通过 Azure 门户进行部署

使用 Azure 门户创建 AKS 集群是一个简单的过程。下面解释了这样做的过程。

在 Azure Marketplace 中，选择 **+创建资源** ➤ **容器** ➤ **Kubernetes 服务**。在**创建 Kubernetes 集群**页面中，配置以下选项:

1.  在**基础**部分，需要配置以下选项:

    1.  **项目细节**:在这个部分中，选择您需要创建 AKS 集群的 Azure 订阅。

    2.  **集群细节**:为 AKS 集群选择或创建一个 Azure 资源组，为 **Kubernetes 集群名称**提供一个值，为部署 AKS 集群提供一个 Azure **区域**，选择想要的 **Kubernetes 版本**，最后为 AKS 集群提供一个 **DNS 名称前缀**。

    3.  **主节点池**:在这个部分，您需要从 Azure VM SKUs 中为 AKS 节点选择一个 **VM 大小**。请记住，一旦创建了 AKS 集群，就不能更改虚拟机的大小。选择**虚拟机大小**和**节点计数**。您可以从将节点计数设置为 1 开始。

    4.  点击 **Next: Scale** ➤。

        ![img/484429_1_En_5_Fig1_HTML.jpg](img/484429_1_En_5_Fig1_HTML.jpg)

        图 5-1 创建一个 Kubernetes 集群基础部分

2.  在**刻度**部分保留默认选项；之后，点击**下一步:认证** ➤。

    **注意**我们将在第七章“运营 Azure Kubernetes 服务”中详细讨论 AKS 的扩展选项

3.  在**认证**部分:

    1.  您可以通过保持服务主体字段不变来创建新的服务主体，或者选择**配置服务主体**来使用现有的服务主体。请记住，如果您选择使用现有的，您将必须在下一个弹出的刀片中提供**服务主体名称(SPN)客户端 ID** 和**机密**。

    2.  **启用 RBAC** :将该选项设置为**是**以允许 Kubernetes 基于角色的访问控制(RBAC)，该控制对访问 AKS 集群资源提供更细粒度的控制

    3.  点击 **Next: Networking** ➤。

        ![img/484429_1_En_5_Fig2_HTML.jpg](img/484429_1_En_5_Fig2_HTML.jpg)

        图 5-2 创建一个 Kubernetes 集群验证部分

4.  在**网络**部分，将网络配置单选按钮保留为**基本**设置，以使用具有默认 VNet 配置的 `kubenet`。选择**高级**将重定向您配置以下内容，允许您使用 `Azure CNI` 并进一步自定义您的 VNet。点击 **Next: Monitoring** ➤。

    ![img/484429_1_En_5_Fig3_HTML.jpg](img/484429_1_En_5_Fig3_HTML.jpg)

    图 5-3 创建一个 Kubernetes 集群网络部分

5.  在**监控**部分，将**启用容器监控**选项保留为**是**。在这里，您可以为新的 AKS 集群创建一个新的 Log Analytics 工作区，或者创建一个新的。完成后，点击屏幕底部的 **Review + Create** 按钮。验证完成后，点击 **Create**。

    ![img/484429_1_En_5_Fig4_HTML.jpg](img/484429_1_En_5_Fig4_HTML.jpg)

    图 5-4 创建一个 Kubernetes 集群验证部分

创建 AKS 群集的过程需要几分钟时间来完成部署。部署完成后，您可以通过点击**后续步骤**下的**转到资源**，或通过在屏幕顶部的**搜索**栏中搜索资源组名称或 AKS 集群名称来访问其仪表板，从而查看 AKS 集群的状态。

![img/484429_1_En_5_Fig5_HTML.jpg](img/484429_1_En_5_Fig5_HTML.jpg)

图 5-5 AKS 集群仪表板

## 通过 Azure CLI 部署

Azure CLI 是用于管理 Azure 资源的命令行工具。它被设计成一个跨平台的工具，可以部署在 Windows、Linux 或 MacOS 系统上。为了提供更好的 Azure CLI 体验，Azure 门户提供了 **Azure Cloud Shell** ，这是一个交互式 Shell 环境，您可以通过浏览器使用它。使用 Azure Cloud Shell 的优势在于，您可以将它与预安装的 bash 或 PowerShell Azure CLI 命令一起使用，而无需在本地计算机上安装任何东西。

### 注意

为了尝试本节中的说明，您可以选择使用安装在本地计算机上的 Azure CLI 或利用 Azure Cloud Shell。

1.  通过点击 Azure 门户右上角菜单栏上的 **Cloud Shell** 按钮，启动一个 Azure Cloud Shell 会话。

    ![img/484429_1_En_5_Fig6_HTML.jpg](img/484429_1_En_5_Fig6_HTML.jpg)

    图 5-6 推出 Azure 云壳

2.  通过输入以下 Azure CLI 命令，创建一个资源组来部署您的 AKS 群集。

    ```
    az group create --name jcbaksrg01 --location eastus
    ```

    Listing 5-1 为 AKS 集群创建资源组

    如果资源组创建成功，您应该会看到以下输出。

3.  使用 `az aks create` 命令创建 AKS 集群。下面的示例创建了一个名为 `jcbaksclu02` 的集群，该集群有一个节点，`--enable-addons monitoring` 参数将为该集群启用 Azure Monitor for containers。几分钟后，一旦集群创建完成，Azure CLI 将在 Azure Cloud Shell 窗口中返回 JSON 格式的集群信息。

```
{
  "id": "/subscriptions/<guid>/jcbaskrg01",
  "location": "eastus",
  "managedBy": null,
  "name": "jcbaskrg02",
  "properties": {
    "provisioningState": "Succeeded"
  },
  "tags": null,
  "type": "Microsoft.Resources/resourceGroups"
}
```

Listing 5-2 Create a resource group output

```
az aks create --resource-group jcbaksrg01 --name jcbaksclu01 --node-count 1 --enable-addons monitoring --generate-ssh-keys
```

Listing 5-3 Create an AKS cluster

## 通过 Azure 资源管理器模板进行部署

Azure 资源管理器(ARM)模板引入了基础设施作为 Azure 部署的代码功能。ARM 模板是定义 Azure 部署的基础设施和配置的 JavaScript 对象符号(JSON)文件。ARM 模板使用声明性语法，您可以通过使用 ARM 模板指定要部署的资源及其各自的配置。

在使用 ARM 模板创建 AKS 集群之前，您需要首先提供一个 SSH 公钥和 Azure Active Directory 服务主体。

### 创建一个 SSH 密钥对

连接和访问 AKS 节点需要 SSH 密钥对。根据下面的例子，通过在 Azure Cloud Shell 会话中执行`ssh-keygen`命令，您将在`~/`中生成一个带有 2048 位长度的 RSA 加密的 SSH 公共和私有密钥对。Azure 云外壳文件存储中的 ssh 目录。

```
ssh-keygen -t rsa -b 2048
```

Listing 5-4 Create an SSH key pair in Azure Cloud Shell

### 创建服务主体

Azure Active Directory 服务主体名称(SPN)是允许 AKS 群集与 Azure 环境中的其他 Azure 资源进行交互所必需的。通过执行`az ad sp create-for-rbac` CLI 命令，您可以为这个练习创建必要的服务主体。`--skip-assignment`参数防止分配任何额外的权限。默认情况下，此服务主体仅在一年内有效。

```
az ad sp create-for-rbac --skip-assignment
```

Listing 5-5 Create a service principal in Azure Cloud Shell

从生成的输出中记下`appId`和`密码`的值。这些是在 ARM 模板中填充参数所必需的。

```
{
  "appId": "141b2bef-9350-4e80-a0fa-a6aa456750a9",
  "displayName": "azure-cli-2019-09-30-01-39-37",
  "name": "http://azure-cli-2019-09-30-01-39-37",
  "password": "182bb4e7-b53f-4cc4-811d-c72ba828a75d",
  "tenant": "<tenant id>"
}
```

Listing 5-6 JSON output of the create service principal operation

### 使用 Azure 资源管理器快速入门模板

如果你不是 ARM 模板方面的专家，你总是可以利用 Azure Resource Manager QuickStart 模板来开始。

### 注意

在这个例子中，我们将使用 101-aks 快速入门模板来解释使用 Azure 资源管理器模板部署 aks 集群的过程。有关更多示例，请访问以下 URL:

[`https://azure.microsoft.com/en-au/resources/templates/?term=Azure%20Kubernetes%20Service`](https://azure.microsoft.com/en-au/resources/templates/%253Fterm%253DAzure%2520Kubernetes%2520Service)

1.  导航到以下 URL 以打开 101-aks 快速入门模板，然后单击**部署到 Azure** :

    [`https://azure.microsoft.com/en-au/resources/templates/101-aks/`](https://azure.microsoft.com/en-au/resources/templates/101-aks/)

    ![img/484429_1_En_5_Fig7_HTML.jpg](img/484429_1_En_5_Fig7_HTML.jpg)

    图 5-7

    Azure 快速入门模板 101-aks

2.  在模板中输入和/或配置以下值:

    1.  **订阅**:选择想要部署 AKS 集群的 Azure 订阅。

    2.  **资源组**:您可以选择一个已有的资源组，也可以选择**新建**提供一个唯一的名称来创建一个新的资源组，点击**确定**。

    3.  **位置**:为你的 AKS 集群选择 Azure 区域。

    4.  **集群名称**:为 AKS 集群提供一个唯一的名称。

    5.  **DNS 前缀**:为您的集群提供一个唯一的 DNS 前缀。

    6.  **Linux 管理员用户名**:提供使用 SSH 连接的用户名。

    7.  **SSH RSA 公钥**:输入您的 SSH 密钥对的公共部分(默认为`~/`的内容`.ssh/id_rsa.pub`)。

    8.  **服务主体客户端 ID** :提供上一节生成的`appId`值。

    9.  **服务主客户端秘密**:提供前面生成的`密码`。

    10.  Click the **I agree to the terms and conditions stated above**: checkbox to agree to the terms and conditions.

        ![img/484429_1_En_5_Fig8_HTML.jpg](img/484429_1_En_5_Fig8_HTML.jpg)

        图 5-8

        101-aks 快速入门模板的部署屏幕

3.  点击**购买**。您的 AKS 集群部署将需要几分钟才能完成。

### 注意

您可以使用**编辑模板**或**编辑参数**按钮定制手臂模板或编辑快速入门模板中提供的参数。

## 通过地形部署

Terraform 是一个基础设施即代码(IaC)工具，旨在安全高效地构建、更改和版本化基础设施。`terra form`中的配置文件定义了运行应用所需的组件。在 Terraform 中生成一个**执行计划**来描述达到所需配置状态的指令，然后执行它来构建所描述的基础设施。如果配置发生变化，Terraform 能够确定变化并创建增量执行计划，然后应用这些计划。

使用 Terraform 创建 AKS 集群的步骤在([`https://docs.microsoft.com/en-us/azure/terraform/terraform-create-k8s-cluster-with-tf-and-aks`](https://docs.microsoft.com/en-us/azure/terraform/terraform-create-k8s-cluster-with-tf-and-aks))中有很好的记录。

### 注意

Terraform 默认预装在 Azure 云壳中。如果您需要在本地设置 Terraform 以遵循前一篇文章中的说明，请参考以下 URL:

[`https://docs.microsoft.com/en-us/azure/virtual-machines/linux/terraform-install-configure#install-terraform`](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/terraform-install-configure%2523install-terraform)

## 连接到您的 AKS 集群

您可以使用 Kubernetes 命令行客户端`kubectl`来管理您的 AKS 集群。如果你使用的是 Azure 云壳，那么`kubectl`是预装的。如果你想在你的本地计算机(已经安装了 Azure CLI 的地方)上本地安装`kubectl`，你可以使用下面的命令。

```
az aks install-cli

Listing 5-7Installing kubectl on a local installation of Azure CLI
```

通过使用`az aks get-credentials`命令，您可以配置`kubectl`来连接到您的 Kubernetes 集群。这会下载所需的凭证并配置 Kubernetes CLI 来使用它们。

```
az aks get-credentials --resource-group jcbaksrg01 --name jcbaksclu01

Listing 5-8az aks get-credentials command
```

然后，您可以执行`kubectl get`命令来验证到您的集群的连接，并查看它是否返回集群节点列表。

```
kubectl get nodes

Listing 5-9kubectl get command
```

以下是示例输出，显示了通过前面的方法创建的 Kubernetes 集群`jcbaksclu01`中的节点。在将任何应用部署到 AKS 集群之前，所有节点的状态都应该是`就绪`。

```
NAME                       STATUS   ROLES   AGE    VERSION
aks-agentpool-26412741-0   Ready    agent   120m   v1.13.10

Listing 5-10kubectl get command output for jcbaksclu01
```

## 摘要

您可以使用几种方法部署 Azure Kubernetes 服务。正如本章前面所解释的，由您来决定哪种方法适合您的部署需求。本章介绍了如何部署 AKS 和配置启动和运行 AKS 集群所需的基本参数。

在本章中，你学习了如何使用四种不同的方法创建 AKS 集群，通过 Azure 门户、Azure CLI（通过本地安装的实例或通过 Azure 云外壳）、Azure 资源管理器模板，以及最后一个非常流行的第三方基础设施即代码工具“Terraform”。我们回顾了使用上述每种方法对您的 AKS 进行初始配置的过程。最后，我们简要讨论了如何使用 Kubernetes 的命令行工具`kubectl`连接到 AKS 集群。