# 报告 – 第 5 章

本章概述了如何构建托管在 CRM Online 中的 `SSRS` 报告。本地部署的 CRM 拥有数据库，可以使用标准 `SQL` 查询构建 `SSRS` 报告。然而，CRM Online 没有可供最终用户访问的数据库，因此所有报告必须通过 CRM API 完成。使用此 API 开发 SQL Server Report Services (`SSRS`) 报告，需要转变思维，思考如何最好地满足报告需求——而这些需求在直接针对 SQL Server 开发时是无需过多考虑的。本章将介绍如何设置 `SSRS`、如何连接到 CRM Online，以及如何构建 `SSRS` 报告以查询和显示来自 CRM Online 的数据。

## SSRS 开发环境

正如 `MSDN` 文档所述：

> “出于安全原因，您无法将自定义的基于 SQL 的报告部署到 Microsoft Dynamics CRM Online。”

这给 `SSRS` 开发人员带来了挑战——如果您无法在 SQL Server Report Services 中编写 SQL，那么如何查询数据？微软的解决方案是 `FetchXML`，并且他们提供了一个名为 Dynamics CRM Report Authoring Extension 的工具包，这是 Business Intelligence Development Studio (`BIDS`) 的一个附加组件。要为 CRM Online 编写自定义报告，请执行以下步骤：

1. 确保您的开发机器上装有 `BIDS`。`BIDS` 是任何 SQL Server 安装的默认组件，因此如果您的机器上安装了 SQL Server，您应该能看到 SQL Server Business Intelligence Development Studio。它在 Visual Studio 环境中运行。
2. 安装 Dynamics CRM Report Authoring Extension，下载地址为 `http://www.microsoft.com/en-us/download/details.aspx?id=27823`。

## 创建报告项目和报告

开发环境完全安装后，您就可以创建一个新项目来开发报告了。依次点击**文件** ![图片](img/arrow.jpg) **新建** ![图片](img/arrow.jpg) **项目**，然后从**商业智能项目**中选择**报表服务器项目**，如 图 5-1 所示。为项目命名，然后点击**确定**。这将创建一个新项目，您可以在其中添加数据源、数据集和报告。

![9781430263463_Fig05-01.jpg](img/9781430263463_Fig05-01.jpg)

图 5-1。创建新的报表服务器项目

项目创建完成后，您可以通过右键单击**报表**并选择**添加新报表**来创建新报告。这将打开报表向导。您可以逐项完成向导，创建一个可基于其进行工作的报告模板。您也可以从 CRM Online 下载一个格式和外观符合您要求的报告，并将其作为起点。请寻找一个使用 **Microsoft Dynamics CRM Fetch** 作为数据源的报告，如下一节所述。

> **注** – 在集成与迁移章节（第 3 章）中，我们详细讨论了 Scribe Online。其中可用的工具之一是复制功能，它允许您将数据从 CRM 环境拉取到本地 SQL 数据库。对于 CRM Online，它会拉取所有数据，并在 SQL 中创建一组默认表，这些表的结构与本地部署的 CRM 表结构非常相似。在报告方面，您可能会决定在 CRM 外部构建一些 `SSRS` 报告并将其托管在本地。在这种情况下，您可以直接从这些 SQL 表中提取数据，并通过 `SSRS` 中的传统方式进行显示。

## 从 SSRS 连接到 CRM Online

`BIDS` 现在提供了一个选项，可以使用 **Microsoft Dynamics CRM Fetch** 作为数据源。要访问它，请打开一个报告，然后在**报表数据**窗口中打开（或创建）**数据源**下显示的数据源，如 图 5-2 所示。

![9781430263463_Fig05-02.jpg](img/9781430263463_Fig05-02.jpg)

图 5-2。报表数据窗口中的数据源

数据源窗口打开后，您将能够配置连接。请按照以下步骤完成连接。图 5-3 显示了一个功能完整的配置。

1. 为数据源提供一个描述性名称。
2. 选择**嵌入式连接**。
3. 将**类型**属性设置为 **Microsoft Dynamics CRM Fetch**。
4. 使用以下模式设置连接字符串：`https://[organization].crm.dynamics.com/`;[organization];

> **注** – 您可以通过 CRM Online 解决方案获取确切的组织名称和 URL 模式。依次点击**设置**，然后从**自定义**选项卡中选择**开发人员资源**。**组织唯一名称**将提供组织名称，而**组织数据服务 URL** 的第一部分（`XRMServices` 路径之前的所有内容）将提供正确的 URL 模式。

5. 在**凭据**选项卡下，选择**使用此名称和密码**选项，并输入您的 Office 365 凭据。
6. 点击**确定**保存您的设置。创建数据集后，您将能够测试连接性。

![9781430263463_Fig05-03.jpg](img/9781430263463_Fig05-03.jpg)

图 5-3。数据源连接字符串

## 查询和显示数据

现在您已创建了数据源连接，可以构建一个数据集来查询 CRM Online。在**报表数据**窗口中，右键单击**数据集**并选择**添加数据集**（如果您是从现有报告开始，则打开现有数据集）。首先，您需要在 CRM Online 中打开一个**高级查找**窗口，并将查询设置为类似于 图 5-4 所示的样子，从而创建一个简单查询。您的简单查询应该针对您要处理的实体中的某个有意义字段进行筛选。

![9781430263463_Fig05-04.jpg](img/9781430263463_Fig05-04.jpg)

图 5-4。高级查找示例

定义好查询后，点击**编辑列**按钮，添加您希望在报告中显示的列。默认视图只会显示某些列，而您很可能需要更多字段。这并非必需步骤，但在此处获取字段名称会比之后在实体表单/字段中查找要容易得多。

查询和字段准备就绪后，点击**下载 Fetch XML** 按钮。这将在新窗口中打开 XML。右键单击并选择**查看源**，以便您可以轻松复制此内容，然后将其粘贴到**查询文本**中，如 图 5-5 所示。点击**刷新字段**按钮将强制连接到 CRM Online，并验证您的数据集和数据源。如果您的查询或连接字符串及凭据有任何问题，您将收到错误提示（您需要解决这些问题）。



好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项，将给定的英文文本翻译成中文。


![9781430263463_Fig05-05.jpg](img/9781430263463_Fig05-05.jpg)

图 5-5. 数据集中的查询文本

![image](img/sq.jpg) **注意** 使用高级查找是获取所需 `FetchXML` 的良好起点。但是，它不允许您在报表中创建可能需要的复杂关系（联接）。高级查找界面仅限于单级子关系，而在 `SSRS FetchXML` 中，您可以构建任意层级的关系。

下一步是在报表的表格中显示您的数据。在表格的 `Tablix` 属性中，将 `数据集` 名称设置为您创建的数据集。这会将表格绑定到您的数据集，并强制其在运行报表时显示结果。您可以单击 `预览` 选项卡来查看最终产品。

本章的其余部分将探讨如何使用 `FetchXML` 构建更复杂的查询，如何使用参数来筛选数据，以及如何与 `SSRS` 组件（如行和表的可见性）进行一些基本的集成。如果您是 `SSRS` 的新手，您会希望自己尝试构建它的各种非 CRM 特定方面。这是一个功能非常强大的工具，可以用它做很多事情。如果您不想在布局/外观和体验上花费过多时间，最好的建议是从您直接从 CRM Online 实例中下载的报表开始。CRM Online 附带了许多默认报表。其中一些是基于 SQL 的，另一些则是基于 `FetchXML` 的（这些是您希望作为起点的报表）。

## 使用参数筛选记录

在用于 CRM Online 的 `SSRS` 报表中，可以使用两种类型的参数——用户定义参数和系统定义参数。用户定义参数是您需要添加以使报表用户能够与之交互的参数，而系统定义参数是自动包含在报表中的参数。现在将展示两者的示例。

### 系统定义参数

当您创建一个使用 `Microsoft Dynamics CRM Fetch` 连接类型链接的报表时，`SSRS` 会自动创建大量的系统定义参数（有关完整列表，请查看 `报表数据` 窗口的 `参数` 文件夹）。这些参数可以在您的整个报表中使用。

在报表中使用这些参数的一个示例是将当前用户的完整姓名添加到报表标题中。在系统生成的参数列表中，您将看到 `CRM_FullName`。如图 5-6 所示，可以将其添加到标题中。

![9781430263463_Fig05-06.jpg](img/9781430263463_Fig05-06.jpg)

图 5-6. 在报表标题中使用 `CRM_FullName` 参数

最有用的系统定义参数之一实际上并不作为 `参数` 文件夹中的特定参数显示，而是在后台可用。这就是当前用户的唯一标识符（映射到 CRM 中的 `systemuser` 实体）。此字段可用于根据当前在 CRM 上下文中运行报表的用户来筛选结果。

例如，假设您想要返回当前用户拥有的记录。您可以向 `FetchXML` 添加一个筛选器，将结果限制为当前运行报表的用户。展示本章前面图 5-5 所示查询的扩展示例如列表 5-1 所示。`eq-userid` 指令从运行报表的上下文中获取当前用户的 ID，并将其与帐户记录的 `ownerid` 进行比较。您可以将此筛选方法用于链接到任何记录上的用户的任何字段（不仅仅是 `ownerid`）。

***列表 5-1*.**  根据当前用户筛选帐户

```
<fetch version="1.0" output-format="xml-platform" mapping="logical"
distinct="true">
 <entity name="account">
  <attribute name="name" />
  <order attribute="name" descending="false" />
  <filter type="and">
   <condition attribute="businesstypecode" operator="eq" value="9" />
   <condition attribute="ownerid" operator="eq-userid" />
  </filter>
 </entity>
</fetch>
```

### 用户定义参数

通常，您会希望创建自定义参数，以允许在 `FetchXML` 中进行额外的筛选。您可以通过右键单击 `参数` 文件夹并选择 `添加参数` 在 `SSRS` 中创建自定义参数。您可以创建各种类型的参数，并设置您想要的任何值，无论是查询到的、硬编码的还是其他方式的。

用户定义参数的一个示例是日期参数，它让用户决定筛选记录的起始日期。假设您在 `SSRS` 报表中定义了如图 5-7 所示的自定义参数。此日期可以在您的 `FetchXML` 中用于根据您想要的任何日期字段筛选记录——在本例中，它用于 `new_date` 字段，如下代码片段所示：

```
<filter type="and">
 <condition attribute="new_date" operator="on-or-after" value="@StartDate"/>
</filter>
```

![9781430263463_Fig05-07.jpg](img/9781430263463_Fig05-07.jpg)

图 5-7. 自定义日期参数

![image](img/sq.jpg) **注意** 为了在 `FetchXML` 中使用自定义参数，您需要确保 `数据集` 属性上的 `参数` 选项卡将 `参数` 文件夹中定义的参数映射到 `FetchXML` 中自定义参数的名称，如图 5-8 所示。

![9781430263463_Fig05-08.jpg](img/9781430263463_Fig05-08.jpg)

图 5-8. `数据集` 属性上的 `参数` 选项卡

## 链接子记录

在许多情况下，您会希望创建显示来自各种记录数据的报表。本节将演示如何显示多个级别的子记录和链接记录。

`FetchXML` 中的所有链接（通过 `link-entity` 节点处理）都类似于 SQL 查询中的联接。您可以将 CRM 实体视为 SQL 表，顶层表可以通过在特定的公共字段上联接来从相关表中获取数据。与 SQL 相比，`FetchXML` 存在一些严重的限制，但如果您富有创造力，通常可以找出一些能够几乎精确匹配您通过标准 SQL 查询所能执行的操作的方法。

为了便于说明，假设您有一个名为 `租赁` 的顶层实体，并且您希望显示来自多个子实体的记录。租赁有租赁联系人，而租赁联系人链接到实际的 `联系人` 记录。租赁还有 `建筑`。您希望在 `SSRS` 报表表的单行中显示所有这些记录的数据。列表 5-2 中显示的代码演示了如何从各个实体中提取记录。

***列表 5-2*.**  处理链接实体


```xml
<fetch version="1.0" output-format="xml-platform" mapping="logical" distinct="true">
  <entity name="new_lease">
    <attribute name="new_name" />
    <filter type="and">
      <condition attribute="statuscode" value="1" operator="eq" />
      <condition attribute="statecode" value="0" operator="eq" />
    </filter>
    <order attribute="new_name" descending="false" />
    <link-entity name="new_leasecontacts" from="new_leaseid" to="new_leaseid" alias="lc" link-type="outer">
      <attribute name="new_name" />
      <attribute name="new_contacttype" />
      <link-entity name="contact" from="contactid" to="new_contactid" alias="c" link-type="outer">
        <attribute name="fullname" />
        <attribute name="emailaddress1" />
      </link-entity>
    </link-entity>
    <link-entity name="new_building" from="new_buildingid" to="new_buildingid" alias="complex" link-type="outer">
      <attribute name="ownerid" />
    </link-entity>
  </entity>
</fetch>
```

这里需要注意的关键点是 `link-type` 属性——在此清单中，该属性被设置为 `"outer"`，这意味着所有层级的所有记录都会被返回。在本例中，它将返回所有租约，无论其租约联系人是否有电子邮件地址。如果你省略此属性，结果将仅限于那些联系人拥有电子邮件地址的租约。

## SSRS 中的额外筛选

使用 `FetchXML` 时，你经常发现无法完全按照自己期望的方式筛选所有数据。在这些情况下，你可能需要返回一个超集的数据，然后在报表内部对其进行进一步筛选。实现此目的的一种方法是，将所有结果照常关联到某个表，但将所显示行的可见性设置为一个公式，该公式可筛选掉你不想显示的那些额外数据。

要设置行的可见性，请在表控件中右键单击该行，然后选择**行可见性**。您将看到一个名为“基于表达式显示或隐藏”的属性（参见图 5-9）。此属性允许编写代码来确定是否显示数据。以下两个示例将说明如何使用表达式形状来设置可见性。

![9781430263463_Fig05-09.jpg](img/9781430263463_Fig05-09.jpg)
图 5-9. 为行可见性设置表达式

在此示例中，要求是仅当行中日期的月份与报表中用户定义参数所选月份匹配时，才显示该记录。该参数（在此示例中标题为 `Months`）在参数定义中设置了十二个月的字符串等价形式，如 图 5-10 所示。图 5-11 显示了此日期参数在已部署报表中的运行情况。

![9781430263463_Fig05-10.jpg](img/9781430263463_Fig05-10.jpg)
图 5-10. 用户定义的月份参数

![9781430263463_Fig05-11.jpg](img/9781430263463_Fig05-11.jpg)
图 5-11. 在报表的下拉列表中

配置好用户定义属性后，可见性表达式设置为仅显示日期与所选内容匹配的那些记录，如下代码所示。这使用了 SSRS 中提供的几个内置函数——`Month`（从 `new_anniversarydate` 字段中获取月份的数值表示）和 `MonthName`（将数值转换为月份的字符串表示），然后将其与参数中选择的字符串值进行比较。

```
=IIF(MonthName(Month(Fields!account_new_anniversarydate.Value)) = Parameters!Months.Value,False,True)
```

![image](img/sq.jpg) **注意** 当您处理 `FetchXML` 时，很可能会遇到需要拉回多组数据才能筛选并获得所需结果的情况。请务必探索一下 SSRS 中可用的 `Lookup` 方法（参见图 5-12）的价值，以便更有效地处理你的数据。

![9781430263463_Fig05-12.jpg](img/9781430263463_Fig05-12.jpg)
图 5-12. SSRS 中的高级方法，可用于筛选

## 结论

本章详细介绍了如何使用 CRM API 的 `FetchXML` 进行报表制作。你需要确保探索 SSRS、报表创建和逻辑的所有功能，但到目前为止，你应该已经掌握了创建自定义报表以及成功构建更复杂查询所需的所有信息。在 CRM 的早期版本中，`FetchXML` 被广泛用于在多个领域（插件（C#）、JavaScript 等）查询数据。现在，它几乎专门用于 SSRS 报表。

