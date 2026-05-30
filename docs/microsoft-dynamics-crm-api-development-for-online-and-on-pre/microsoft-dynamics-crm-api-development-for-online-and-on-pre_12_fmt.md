# 第 1 章 插件和工作流活动

插件和工作流活动被编译为程序集并在全局程序集缓存（`GAC`）中运行。一些最复杂的 CRM 开发存在于与这两种组件关联的 .NET 代码中。在 CRM 2011 中，`JScript` 和 `REST` 服务提供了以前版本中不易获得的许多额外功能，例如创建和更新数据。然而，对于许多流程和业务需求，仍然需要插件和工作流活动程序集。

本章概述了如何开发、注册和调试这两种组件，并介绍了使用通过 CRM SDK 提供的数据的关键概念。

## 开发插件

为了演示插件的开发，本章考虑一个特定的业务案例——当商机标记为“已丢失”时，停用商机的父客户。这允许讨论插件的整体结构，通过从插件内部检索相关实体、设置实体状态以及发送电子邮件来说明。

### 插件的基本代码框架

所有插件都以相同的基本代码框架开始，该框架执行一些上下文检查以确保代码仅在预期时触发。基本代码框架如列表 1-1 所示，以及确保仅在商机丢失时触发的额外上下文检查。

***[列表 1-1]***(#9781430263463_Ch01.xhtml#_list1)  基本插件框架，在商机丢失时执行

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Microsoft.Xrm.Sdk;
using Microsoft.Xrm.Sdk.Query;
using Microsoft.Xrm.Sdk.Messages;
using System.Runtime.Serialization;
using Microsoft.Crm.Sdk.Messages;

namespace DemoPlugin
{
 public class Opportunity:IPlugin
 {
  public void Execute(IServiceProvider serviceProvider)
  {
   IPluginExecutionContext context =
   (IPluginExecutionContext)serviceProvider.GetService(typeof(IPluginExecutionContext));
   if (context == null)
   {
    throw new ArgumentNullException("localContext");
   }
   IOrganizationServiceFactory serviceFactory =
(IOrganizationServiceFactory)serviceProvider.GetService(typeof(IOrganizationServiceFactory));

IOrganizationService service = serviceFactory.CreateOrganizationService(context.InitiatingUserId);
```

```csharp
// 特定业务场景的专用代码，您需要在此处根据自身业务需求进行修改
if (context.InputParameters.Contains("OpportunityClose")
    && context.InputParameters["OpportunityClose"] is Entity)
{
    Entity EntityOpportunityClose = (Entity)context.InputParameters["OpportunityClose"];
    if (EntityOpportunityClose.LogicalName != "opportunityclose")
    {
        return;
    }
    if (context.MessageName == "Lose")
    {
        // 核心功能在此处实现
    }
}
```

### 插件的核心功能

在搭建好基本框架后，便可着手开发核心功能。此插件在商机丢失时触发，这意味着默认情况下只有少量商机属性可用。因此首要任务就是查询商机记录，以获取该插件逻辑中会用到的其他属性。

### 查询数据

查询实体是非常常见的功能。您应将查询功能拆分为独立的函数，以便在不同位置调用。您也可以将所有通用的"工具"函数拆分到独立的类或程序集中，供所有项目引用。列表 1-2 展示了通用方法的代码，可通过实体的 GUID 查询并返回其所有属性。

***列表 1-2.** `GetEntity` 方法返回指定记录的所有属性

```csharp
private Entity GetEntity(Guid entityid, IOrganizationService service, String entity)
{
    Entity resultEntity = null;
    RetrieveMultipleRequest getRequest = new RetrieveMultipleRequest();
    QueryExpression qex = new QueryExpression(entity);
    qex.ColumnSet = new ColumnSet() { AllColumns = true };
    qex.Criteria.FilterOperator = LogicalOperator.And;
    qex.Criteria.AddCondition(new ConditionExpression(entity + "id", ConditionOperator.Equal, entityid));
    getRequest.Query = qex;
    RetrieveMultipleResponse returnValues = (RetrieveMultipleResponse)service.Execute(getRequest);
    resultEntity = returnValues.EntityCollection.Entities[0];
    return resultEntity;
}
```

查询方式有很多种。此处使用的是`retrieveMultiple`方法，它会返回一个`EntityCollection`（零到多个实体记录的数组）。由于是通过 GUID 进行查找，因此保证只会返回单条记录，所以强制返回数组中的第一个值（`Entities[0]`）。

### 设置状态

此插件逻辑流程的下一步是将关联的父客户记录状态设置为`InActive`。对于实体上的大多数属性，可以通过一行代码设置其值（例如，设置字符串属性的值就是简单的赋值语句）。但对于设置状态而言，情况要复杂得多。在此场景中，您需要编写另一个方法，使其能够设置不同实体的状态，从而实现代码的封装和复用。

列表 1-3 展示了一个方法，通过传入实体名称和 GUID 来设置实体的状态。在此示例中，实体始终被设置为`InActive`，但也可以向该方法添加其他参数以实现动态设置。

***列表 1-3.** 设置实体的 `State` 和 `Status`

```csharp
private void SetEntityStatus(IOrganizationService service, Guid recordGUID, string entityName)
{
    SetStateRequest setState = new SetStateRequest();
    setState.EntityMoniker = new EntityReference();
    setState.EntityMoniker.Id = recordGUID;
    setState.EntityMoniker.Name = entityName;
    setState.EntityMoniker.LogicalName = entityName;

    // 设置 'State' (0 – 启用 ; 1 – 停用)
    setState.State = new OptionSetValue();
    setState.State.Value = 1;

    // 设置 'Status' (1 – 启用 ; 2 – 停用)
    setState.Status = new OptionSetValue();
    setState.Status.Value = 2;
    SetStateResponse setStateResponse = (SetStateResponse)service.Execute(setState);
}
```

### 发送电子邮件

CRM 可以发送电子邮件。如列表 1-4 所示，此功能通过以下步骤实现：

1.  传入商机记录、服务信息和商机 ID。

2.  分配邮件正文（可以是动态内容，并可包含 HTML 格式）。邮件正文将成为电子邮件的主体。

3.  通过设置系统用户的实体 GUID 并将其分配给`ActivityParty`对象，来指定收件人和发件人邮箱地址。

4.  将相关对象设置为商机（这样电子邮件就能与 CRM 中的商机记录关联，便于追踪）。

5.  最后，设置电子邮件的属性，创建并发送邮件。

### 列表 1-4. 创建电子邮件

```csharp
public void CreateEmail(Entity opportunity, IOrganizationService service, Guid oppId)
{
    string msg = "尊敬的负责人： <br/><br/> 请审核此商机。";
    string recipient = opportunity.Attributes["new_manager"].ToString();

    ActivityParty fromParty = new ActivityParty
    {
        PartyId = new EntityReference("systemuser", new Guid("620FA4D5-1656-4DDF-946F-20E6B1F19447"))
    };

    ActivityParty toParty = new ActivityParty
    {
        PartyId = new EntityReference("systemuser", new Guid(recipient))
    };

    EntityReference regarding = new EntityReference("opportunity", oppId);

    Email email = new Email
    {
        To = new ActivityParty[] { toParty },
        From = new ActivityParty[] { fromParty },
        Subject = opportunity.Attributes["new_titleanddescription"].ToString(),
        Description = msg,
        RegardingObjectId = regarding
    };

    service.Create(email);
}
```

## 整合各模块

在定义完所有方法并搭建好核心插件框架后，只需通过列表 1-5 中的代码将它们整合起来即可。此代码将替换列表 1-1 中的`// 核心功能在此处实现`注释。

### 列表 1-5. 插件的核心功能：整合各模块

```csharp
if (context.MessageName == "Lose")
{
    Entity Opportunity = null;
    Opportunity = GetEntity(((Microsoft.Xrm.Sdk.EntityReference)
        (EntityOpportunityClose.Attributes["opportunityid"])).Id, service, "opportunity");

    // 如果商机记录关联了父客户，则继续执行逻辑
    if (Opportunity.Contains("parentaccountid"))
    {
        parentAccount = GetEntity(((Microsoft.Xrm.Sdk.EntityReference)
            (Opportunity.Attributes["parentaccountid"])).Id, service, "account");

        SetEntityStatus(service, ((Microsoft.Xrm.Sdk.EntityReference)
            (Opportunity.Attributes["parentaccountid"])).Id, "account");

        CreateEmail(opportunity, service, EntityOpportunityClose.Attributes["opportunityid"]).Id);
    }
}
```

## 开发工作流活动

工作流活动的开发与插件开发非常相似。主要区别在于类（需继承自`CodeActivity`）以及上下文、服务和服务工厂的创建方式。列表 1-6 中的代码展示了工作流的框架。注释`// 核心功能在此处实现`的位置，是您开始编写每个工作流活动自定义代码的起点。

### 列表 1-6. 工作流活动

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Activities;
using Microsoft.Xrm.Sdk;
using Microsoft.Xrm.Sdk.Workflow;
using Microsoft.Xrm.Sdk.Query;
using Microsoft.Xrm.Sdk.Messages;
using Microsoft.Xrm.Sdk.Client;
using Microsoft.Xrm.Sdk.Discovery;
using System.Runtime.Serialization;
using Microsoft.Crm.Sdk.Messages;
```

```csharp
namespace LeaseWorkflowActivity
{
    public class LeaseRecurringWorkflow: CodeActivity
    {
        protected override void Execute(CodeActivityContext executionContext)
        {
            IWorkflowContext context = executionContext.GetExtension<IWorkflowContext>();
            IOrganizationServiceFactory serviceFactory = executionContext.GetExtension<IOrganizationServiceFactory>();
            IOrganizationService service = serviceFactory.CreateOrganizationService(context.UserId);
            // 核心功能在此实现
        }
    }
}
```

![image](img/sq.jpg) **注意** CRM Online 并未提供计划工作流的功能。若您想设置一个周期性工作流（这是重复调用工作流活动的常见方式），您需要将工作流同时配置为*按需*和*子*工作流（参见图 1-1）。然后，您需要设置等待状态和持续时间，如图 1-2 所示。要启动该工作流，您需要手动触发它（按需）。一旦启动，它将按照计划持续调用自身。请记住：CRM 内置了一个进程，用于确保终止无限循环。这意味着对于周期性工作流，您无法将工作流安排的频率高于每小时七次——任何高于此频率的安排都将导致工作流终止。

![9781430263463_Fig01-01.jpg](img/9781430263463_Fig01-01.jpg)

图 1-1 在 CRM Online 中启用周期性工作流

![9781430263463_Fig01-02.jpg](img/9781430263463_Fig01-02.jpg)

图 1-2 工作流计划程序

## 插件和工作流活动注册

插件注册工具是插件和工作流活动注册的关键组件——然而它却似乎是个事后才考虑的东西。多年来，该工具经历了多次更新，但它仍然是独立于 CRM 的单独应用程序，并且带有浓厚的“开发者”风格。尽管它的外观和感觉像是一个尚未完全准备好投入生产环境的工具，但该工具的功能和用途对于成功部署和配置您的组件绝对至关重要。

### 设置插件注册工具

注册工具（`pluginregistration.exe`）位于 CRM SDK 的 `SDK\bin` 文件夹中，您可以从 `www.microsoft.com/en-us/download/details.aspx?id=24004` 下载该 SDK。运行此应用程序后，系统会要求您设置几个属性。请执行以下步骤来设置您的连接：

1.  点击 **创建新连接**。

2.  在 **标签** 属性中，为连接指定一个合适的名称（例如您要连接的环境的名称）。

3. 在 **发现 URL** 属性中，将值设置为您环境设置特有的值。要获取此值，请点击 CRM 实例 **自定义** 设置中的 **开发者资源**，并查看 **服务终结点**。您将在 **发现服务** 下找到 URL 值，如图 1-3 所示。输入您在 `/XRMServices` 文件夹之前找到的值（例如，在图 1-3 中，该值应为 `https://disco.crm.dynamics.com`）。

![9781430263463_Fig01-03.jpg](img/9781430263463_Fig01-03.jpg)

图 1-3 开发者资源中的发现服务 URL

4. 在 **用户名** 字段中输入您的凭据（点击 **连接** 按钮后，系统会提示您输入密码）。

成功连接到您的环境后，插件注册工具的 **连接** 下将出现一个新连接。当您连接到这个新连接后，您将在右侧窗口中看到所有已注册的插件和自定义工作流活动，如图 1-4 所示。

![9781430263463_Fig01-04.jpg](img/9781430263463_Fig01-04.jpg)

图 1-4 查看已注册的组件

### 注册程序集

要注册插件或工作流活动，请点击工具栏上的 **注册** 选项，然后选择 **注册新程序集**（如图 1-5 所示）。弹出的 **注册新插件** 屏幕用于插件和工作流活动注册。浏览到您的 DLL（该 DLL 可能包含一个或多个插件和活动），然后点击 **加载程序集**。这样做可以让您选择要注册哪些组件以及注册到何处。

![9781430263463_Fig01-05.jpg](img/9781430263463_Fig01-05.jpg)

图 1-5 注册新程序集

接下来，将 **隔离模式** 属性设置为 **沙盒**。（在 CRM Online 中，此值始终设置为沙盒，但在本地 CRM 中，您可以在沙盒和无之间选择，这允许对信任级别执行进行一定程度的控制。）将程序集应存储的 **位置** 设置为 **数据库**。请注意，当部署到数据库时，您还必须将 DLL 和 PDB 文件复制到 CRM 安装目录的 `\Server\bin\assembly` 文件夹中，以便能够进行调试。（这在 **数据库** 设置区域中已注明，如图 1-6 所示。）

![9781430263463_Fig01-06.jpg](img/9781430263463_Fig01-06.jpg)

图 1-6 注册插件时的沙盒和数据库设置

![image](img/sq.jpg) **注意** 当工作流活动注册后，它会标记为 `(Workflow Activity)`。程序集加载后无需执行进一步操作（无需关联步骤）。请参见图 1-7。

![9781430263463_Fig01-07.jpg](img/9781430263463_Fig01-07.jpg)

图 1-7 已注册的工作流活动

### 注册步骤

现在程序集已经注册，接下来您必须通过设置一个或多个步骤来配置其执行时的设置。对于此示例，请参考本章前面概述的机会插件。该插件的业务场景是：当机会丢失时，关联的客户记录将被停用。对于注册配置，这意味着您必须设置一个在机会丢失时触发的新步骤。图 1-8 展示了如何为此场景配置步骤。

![9781430263463_Fig01-08.jpg](img/9781430263463_Fig01-08.jpg)

图 1-8 配置步骤

以下是此处设置的一些关键属性：

1. **消息：** 这是将触发插件运行的*事件*。系统提供了数十种可订阅的潜在事件（或消息）。按下单个字母，便会显示所有以该字母开头的可用消息。在此情况下，当您按下 `L` 时，会看到 `Lose` 是三个选项之一。

2. **主要实体：** 这是您将要注册步骤以配合触发的 CRM 实体名称。环境中的所有标准实体和自定义实体都会在此列出。在此情况下，请键入 `opportunity`。

3. **事件处理程序和名称：** 这些应使用默认设置，但请确保它们已设置为适合您步骤的值。

4. **在用户上下文中运行：** 此属性很重要。它决定了插件运行时所依据的权限。如果您希望插件无论哪个用户执行操作都以完全相同的方式执行，请将此属性设置为具有管理权限的帐户（例如 `CRM Admin`）。如果您希望此操作受用户定义的安全设置限制，请将其设置为 `Calling User`。

5. **执行的事件管道阶段：** 此设置取决于您要将步骤触发所依据的消息，以及您希望插件何时触发。商机流失应在实体更新后触发，因此请将其设置为 `Post-operation`。或者，您可能希望设置一个在创建新商机时触发的步骤，并且需要插件在商机创建之前触发。在这种情况下，您应选择 `Pre-validation`。

6. **执行模式：** 您可以将其设置为 `Synchronous` 或 `Asynchronous`。如果您需要确保插件在用户能在 CRM 中执行任何其他操作之前完全执行完毕，请将其设置为 `Synchronous`。

![image](img/sq.jpg) **注意：** 注册工作流活动不需要额外注册步骤。工作流活动将从 CRM 用户界面中已定义流程的步骤中执行，如图 1-9 所示。要访问此功能，请从 CRM 用户界面“设置”中的“流程”菜单选项创建一个新工作流（流程）。

![9781430263463_Fig01-09.jpg](img/9781430263463_Fig01-09.jpg)

图 1-9。工作流活动将出现在“添加步骤”窗口中

## 调试插件

在开发环境中正确注册插件后，通常需要进行调试。调试 CRM 本地解决方案类似于调试任何 ASP.NET 应用程序，并且比调试 CRM Online 所需的步骤更少。调试 Online 可能更耗时，因此在开发时需要更多的思考和谨慎。以下各节概述了在这两种环境中进行调试的方法。

### 调试 CRM 本地解决方案

调试本地解决方案时，您可以使用 Visual Studio 附加到进程并单步执行代码。只需执行以下步骤：

1. 确保使用 Visual Studio 解决方案生成的 DLL 和 PDB 文件是最新的，并且这两个文件的当前生成版本都位于本地 CRM 安装文件夹的 `server/bin` 文件夹中。在执行任何后续步骤之前，您需要使用插件注册工具注册这些插件。

2. 单击 Visual Studio 中的“调试”菜单选项，然后选择“附加到进程”（参见图 1-10）。您需要附加到“可用进程”面板中列出的所有 `w3wp.exe` 实例。

![image](img/sq.jpg) **注意：** 调试工作流活动时，您需要附加到“可用进程”面板中的 `CrmAsyncService` 进程（`w3wp.exe` 是用于插件调试的附加进程）。

![9781430263463_Fig01-10.jpg](img/9781430263463_Fig01-10.jpg)

图 1-10。附加到进程

![image](img/sq.jpg) **注意：** 在远程服务器上进行调试时，您需要使用 Visual Studio 远程调试器，并配置 Visual Studio 以连接到目标计算机。

### 调试 CRM Online 插件

CRM Online 无法像 CRM 本地解决方案那样进行调试，因为无法直接将 Visual Studio 环境附加到 CRM Online。相反，您需要执行几个步骤才能进行调试。本节将描述这些步骤。

#### 安装探查器

在 CRM Online 环境中进行调试的第一步是安装探查器。为此，请打开插件注册工具并连接到包含要调试的插件的实例。单击菜单栏上的“安装探查器”按钮（参见图 1-11）。

![9781430263463_Fig01-11.jpg](img/9781430263463_Fig01-11.jpg)

图 1-11。为调试安装探查器

![image](img/sq.jpg) **注意：** 要卸载探查器，请确保单击插件注册工具中的“卸载探查器”按钮。如果您简单地取消注册它（就像您对任何其他已注册项所做的那样），将会留下大量已安装的片段，并需要额外进行一些清理工作。

#### 分析步骤

安装探查器后，下一步是右键单击要调试的插件中的步骤，然后选择“开始分析”选项。在“探查器设置”（如图 1-12 所示）中，您可以设置各种属性。通常可以使用默认设置，然后只需单击“确定”即可。一旦使用探查器配置了某个步骤，它旁边会显示一个说明“`(Profiled)`”（参见图 1-13）。您可以根据需要向任意多个步骤添加分析功能，以便成功调试代码。

![9781430263463_Fig01-12.jpg](img/9781430263463_Fig01-12.jpg)

图 1-12。步骤的探查器设置

![9781430263463_Fig01-13.jpg](img/9781430263463_Fig01-13.jpg)

图 1-13。已附加探查器的步骤（`Profiled`）

#### 触发探查器并保存日志文件

现在步骤已成功分析，您需要触发该步骤背后的代码来执行。进入 CRM Online 前端，强制执行将触发该步骤的操作（例如，如果步骤是关于商机流失的，请进入某个商机并单击“流失商机”）。当代码被命中时，会弹出一个类似于图 1-14 所示的错误。单击“下载日志文件”按钮并将其保存。

![9781430263463_Fig01-14.jpg](img/9781430263463_Fig01-14.jpg)

图 1-14。指示探查器已成功触发的错误

#### 调试、附加和断点

回到插件注册工具，单击“调试”按钮（位于菜单上，在“卸载探查器”按钮旁边）。将打开如图图 1-15 所示的“调试现有插件”对话框。将“配置文件位置”属性设置为下载日志文件的本地路径（图 1-14）。“程序集位置”属性应该是程序集 DLL 和 PDB 文件所在的本地路径。确保此版本与您将要调试的 Visual Studio 代码所关联的版本相同。

![9781430263463_Fig01-15.jpg](img/9781430263463_Fig01-15.jpg)

图 1-15。调试现有插件对话框

在 Visual Studio 中打开您的插件代码，并在适当的位置设置断点。您应该首先在触发时将执行的第一段代码上设置断点，以便确保所有代码都能按预期触发。