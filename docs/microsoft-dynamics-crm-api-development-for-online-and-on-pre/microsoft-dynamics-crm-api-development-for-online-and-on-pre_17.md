# JScript 与 REST 端点 API        第四章

REST 端点 API 是一种可用于在 CRM 表单中调用的 JScript 服务，支持数据查询、更新和创建。在以前版本的 CRM 中，虽然可以使用 `FetchXML` 查询数据，但在更新和创建记录方面存在巨大限制。需要编写大量代码，且伴随的复杂性常常导致需要编写插件。如今，`FetchXML` 仅用于 SSRS 报表，而更新和创建记录已成为简单任务。本章概述了如何使用 JScript 和 Web 资源，以及如何通过 REST 端点服务编写查询、更新和创建操作。

![image](img/sq.jpg) **注**   你可能会听到 JScript 被称为 JavaScript。JavaScript 和 JScript 是同一语言的不同名称。微软选择在 CRM 中将其命名为 JScript。

## 编写与触发 JScript

在 CRM 2011 中创建可通过事件触发的 JScript 方法，其过程比以往版本更为复杂。该过程包括创建 Web 资源、将其与适当的 CRM 事件关联，以及编写 JScript。为说明触发 JScript 所需的步骤，我们从创建一个简单的方法存根开始。

在本章中，该方法将被命名为 `getCurrentUser`，目前仅包含一个弹窗提示，以便你轻松判断调用是否成功。这个简单的起始方法如代码清单 4-1 所示。它将在 CRM 表单的 `OnLoad` 事件中触发。

***代码清单 4-1*.**  简单 JScript 方法

```
function getCurrentUser()
{
 alert("test");
}
```

### 创建 Web 资源

CRM 中使用的所有 JScript 都必须包含在 Web 资源中。Web 资源有多种类型，其中一种就是 JScript。第一步是在 CRM 的自定义设置菜单中点击 Web 资源中的“新建”（见图 4-1）。你需要为其指定一个合适的名称，并将类型设置为“脚本 (JScript)”。点击“文本编辑器”按钮后，在弹出的窗口中粘贴代码清单 4-1 中的代码。

![9781430263463_Fig04-01.jpg](img/9781430263463_Fig04-01.jpg)

图 4-1. 创建 JScript Web 资源

创建完成后，点击“发布所有自定义项”，使其可在 CRM 表单中引用。

![image](img/sq.jpg) **注**   尽量让你的 JScript Web 资源文件具有高度可复用性。例如，你可能需要格式化在客户、联系人和潜在客户实体表单的多个字段中输入的电话号码。与其为每个实体创建一个 Web 资源（更糟的是为每个实体上的每个电话号码字段创建一个方法），不如创建一个名为“Utilities”的通用 Web 资源，可在多个位置引用。你不需要庞大的 JScript 文件，但也要尽量让代码可复用，并遵循标准的编码最佳实践。

### 引用 Web 资源

下一步是在 CRM 表单中引用刚创建的 Web 资源。若要在表单的 `OnLoad` 事件中添加 Web 资源并调用方法，请打开表单进行自定义，然后点击“表单属性”按钮。在打开的“表单属性”窗口中，点击“表单库”下方的“添加”。这将允许你引用包含要调用方法的表单。

将 Web 资源添加到表单库后，即可设置触发方法调用的事件。在本例中，在“事件处理程序”部分，将“控件”属性设置为“表单”，“事件”属性设置为 `OnLoad`，然后点击“添加”按钮。

在“处理程序属性”窗口中，将“库”设置为该 Web 资源库，并将“函数”属性设置为方法名称（无需括号）。本例中，将其设置为 `getCurrentUser`。确保“已启用”字段已勾选。图 4-2 展示了各个窗口所需的设置。

![9781430263463_Fig04-02.jpg](img/9781430263463_Fig04-02.jpg)

图 4-2. 在表单中引用 JScript 方法与库

按上述方法设置属性后，你需要保存所有内容，然后点击“发布”按钮（或“发布所有自定义项”，具体取决于当前所在屏幕）。发布完成后，当你打开 CRM 中的客户表单时，弹窗提示应立即出现。

![image](img/sq.jpg) **注**   一旦初始的 JScript 方法能够正常工作并通过触发事件验证，你只需执行本节概述的两个步骤即可继续更新和测试代码——修改 Web 引用中的代码，然后点击“发布”按钮。



### 使用简单警报作为起点

使用仅调用 `alert()` 的简单方法有助于确保你能够在表单事件中引用并调用你的 JScript——但一旦这个简单代码运行成功，你将希望用实际解决方案对其进行扩展。在下一节中，你将了解如何使用 OData 查询数据，并使用结果填充表单字段。

## 整合 OData/REST 查询

OData 是一种大幅改进且简化后的数据查询方法，是 CRM 2011 的新特性。OData 查询通过 CRM 中提供的单个 WCF 服务 `OrganizationData.svc` 运行。虽然之前从 JScript 查询数据的选项仍受支持（至少目前如此），但对于任何新的开发工作，OData 将是首选方法。OData 无需大量编码，且对所有实体采用标准模式即可访问数据。

在将 OData 查询添加到 JScript 之前，你需要先向列表中添加一个额外的 Web 资源。必须添加的脚本是 `json2.js`，它可以在 CRM SDK 中找到。将此文件作为新的 Web 资源添加后，你还需要将其添加到所处理表单的可用库列表中（执行这两个步骤的说明已在本章前面概述）。图 4-3 显示了这个引用的库。

![9781430263463_Fig04-03.jpg](img/9781430263463_Fig04-03.jpg)

图 4-3. 必需的 JSON 库文件

![image](img/sq.jpg) **注意**   CRM SDK 可从 `http://www.microsoft.com/en-us/download/details.aspx?id=24004` 下载。脚本（包括 `json2.js` 文件）位于 `sdk\samplecode\js\restendpoint\javascriptrestdataoperations\javascriptrestdataoperations\scripts` 目录中。

### 返回单个结果的 OData 查询

列表 4-2 使用了本章前面构建的相同 `getCurrentUser()` 方法，但添加了代码，用于将表单上的一个字段值设置为当前用户的名和姓。这是一个查询简单类型的示例——响应是单个结果上的字符串，无需为了处理数据而遍历结果。

***列表 4-2*.**  使用 OData 查询系统用户实体

```
function getCurrentUser()
{
 var currentUserID = Xrm.Page.context.getUserId();
 if(currentUserID != null)
 {
  var serverUrl = Xrm.Page.context.getServerUrl();

var oDataEndpointUrl = serverUrl +"/XrmServices/2011/OrganizationData.svc/";
  oDataEndpointUrl +=
   "SystemUserSet?$select=SystemUserId,FullName&$filter=SystemUserId eq (guid'" + currentUserID + "')";

var service = new ActiveXObject("MSXML2.XMLHTTP.3.0");

if(ser vice != null)
  {
   service.open("Get",oDataEndpointUrl,false);
   service.setRequestHeader("X-Requested-Width","XMLHttpRequest");
   service.SetRequestHeader("Accept","application/json, text/javascript, */*");
   service.send(null);

var requestResults = eval('('+service.responseText +')').d.results;

if(requestResults != null && requestResults.length >= 1)
   {
    var userEntity = requestResults[0];
    var result = null;
    var id = userEntity.SystemUserId;
    var Name = userEntity.FullName;
    Xrm.Page.getAttribute("new_username").setValue(Name);
   }
  }
 }
```

此代码的关键方面如下：

1.  `Xrm.Page.context.getUserId()`。此方法将获取当前用户的系统用户 GUID。此值将用作查找用户数据时的参数。
2.  `Xrm.Page.context.getServerUrl()`。这将获取代码执行环境的当前 URL。此方法确保当你在不同环境之间移动代码时，始终能正确访问变化的 URL。
3.  OData 端点 URL。有几行代码专门用于设置 OData 查询的 URL 和参数。根据所查询数据而需要更改的部分是 `oDataEndPointUrl` 字段中设置的所有内容（位于 URL 中 `OrganizationData.svc` 声明之后）。正在查询的实体以及所需数据的筛选器都在此 URL 中设置。
4.  实例化并调用 OData 服务。有若干行代码用于打开并调用 Web 服务以获取数据。这部分代码对每个服务调用都是相同的。
5.  获取结果。在这种情况下，始终会返回单个结果（或不返回结果）——结果中绝不会包含多条记录。因此，可以直接从结果的第一个元素中检索数据，并将其转换为可用于填充字段的字符串。
6.  `Xrm.Page.getAttribute("new_username").setValue(Name)`。此代码会将表单上 `new_username` 字段的值设置为返回的结果。

### 返回多个结果的 OData 查询

通常，你需要查询返回多条记录的数据，然后遍历结果以执行逻辑或在表单中填充字段。列表 4-3 展示了如何查询客户实体的所有非活动记录，以及如何遍历结果以获取其中的数据。

***列表 4-3*.**  使用 OData 查询客户实体

```
function getInactiveAccounts()
{
 var serverUrl = Xrm.Page.context.getServerUrl();

var oDataEndpointUrl = serverUrl +"/XrmServices/2011/OrganizationData.svc/";
 oDataEndpointUrl += "AccountSet?$select=Name&$filter=StateCode/Value eq 1";

var service = new ActiveXObject("MSXML2.XMLHTTP.3.0");
 if(service != null)
 {
  service.open("Get",oDataEndpointUrl,false);
  service.setRequestHeader("X-Requested-Width","XMLHttpRequest");
  service.SetRequestHeader("Accept","application/json, text/javascript, */*");
  service.send(null);

var requestResults = eval('('+service.responseText +')').d.results;

if(requestResults != null && requestResults.length >= 1)
  {
   for(var i = 0;i<requestResults.length;i++)
   {
    var accountEntity = requestResults[i];
    alert(accountEntity.Name);
   }
  }
 }
```

此代码最重要的部分如下：

1.  服务实例化。注意，服务代码与之前的单个结果代码（列表 4-2）完全相同。请注意，一旦编写了此代码，对于你需要执行的各种查询，URL 参数是唯一需要处理的动态部分。
2.  OData 端点 URL。在这里，你可以看到正在查询 `Account` 实体。返回 `Name` 字段，筛选条件基于记录状态为“非活动”。
3.  For 循环。此循环展示了如何获取返回数组中的值。你在查询的 `select` 语句中指定的任何值都将在此循环内的结果对象中可用（在此例中，仅 `Name` 字段可用）。

### OData 查询剖析



构建 OData 查询的 URL 参数时，有多种选项可供使用。查询语法由被查询的实体和查询选项（如 `select`、`filter`、`orderby` 等）组成。理解该语法最简单的方法之一，是将其与标准 T-SQL 进行类比。例如，清单 4-3 中从账户记录中拉取数据的查询如下：

```
AccountSet?$select=Name&$filter=StateCode/Value eq 1
```

将其写成 T-SQL 形式如下：

```
SELECT Name
FROM Account
WHERE StateCode = 1
```

扩展 OData 查询以拉取多列时，可以使用逗号分隔列表，同时支持通过 `AND` 或 `OR` 等指令分隔来添加更多筛选条件。以下是 T-SQL 及与其等效的 OData 查询示例：

```
SELECT Name
     ,new_startdate
     ,new_category
FROM Account
WHERE StateCode = 1
AND new_category = 'Finance'
```

```
AccountSet?$select=Name,new_startdate,new_category&$filter=StateCode/Value eq 1 and new_category eq 'Finance'
```

被查询实体的名称始终取自该实体的架构名称，该名称可在“设置”中“自定义”菜单的实体列表中找到（参见图 4-4 中高亮显示的列）。

![9781430263463_Fig04-04.jpg](img/9781430263463_Fig04-04.jpg)

图 4-4。用于 OData 查询的架构名称

除了 `$select` 和 `$filter`，还有若干查询选项，其中许多选项在表 4-1 中列出。

**表 4-1\. 查询选项**

| 查询选项 | 描述 |
| --- | --- |
| `$expand` | 类似于 T-SQL 中的 `JOIN`，`$expand` 选项会将相关实体添加到查询中。一旦定义了相关实体，您可以在 `$select` 列表中拉回它们的字段，以及已定义的父实体字段。当前相关实体的最大数量限制为六个。 |
| `$filter` | 这是对查询设置的筛选条件列表。类似于 T-SQL（虽然功能不如其强大）。 |
| `$orderby` | 通过包含此查询选项，您可以对返回的结果集进行排序。标准 T-SQL 语法在此适用（例如，升序为 `ASC`，降序为 `DESC`）。 |
| `$select` / `$top` | `$select` 查询选项指定了将带回查询结果集的字段列表。使用 `$top` 查询选项将限制返回的结果总数。 |

以下是在早期 OData 查询基础上，应用了表 4-1 中多个查询选项的示例：

```
AccountSet?$select=Name,new_startdate,new_
category&$orderby=new_startdate
desc&$top=10&$filter=StateCode/Value eq 1 and new_
category eq 'Finance'
```

对应的 T-SQL 语句如下：

```
SELECT TOP 10 Name
      ,new_startdate
      ,new_category
FROM Account
WHERE StateCode = 1
AND new_category = 'Finance'
ORDER BY new_startdate DESC
```

![image](img/sq.jpg) **注意**   CodePlex 上有一个很实用的工具——OData 查询设计器，可帮助构建 OData 查询。您可以从 `https://crm2011odatatool.codeplex.com` 下载该工具。

在如何创建 OData 查询方面，具有相当大的灵活性，并且查询支持也相当稳健。虽然您无法构建完整的 T-SQL 中可用的复杂查询，但通过一些创意和思考，您将能够检索到所需的数据——所有这些都可以在 CRM 表单内的 JScript 中完成。

## 使用 OData/REST 创建和更新记录

您不仅可以使用 REST 端点查询数据，还可以创建和更新记录。在 JScript 中拥有这种级别的控制能力非常强大。更新和创建过程的语法非常相似。两者都从创建要添加/更新到实体记录的属性列表开始，然后将此属性数组传递给 REST 服务。

### 更新记录

首先来看更新现有记录，第一步是获取要更新的实体记录的 GUID。根据您在表单中可用的字段，有多种选项可供选择。一种方法是从 CRM 表单上的查找字段中获取 GUID。另一种方法是通过 OData 查询获取 GUID（如本章前面所述）。以下代码假设您已获得 GUID，并将此值放入名为 `id` 的变量中。

```
var id ="D2CA7A4C-D105-E311-A5D1-B4B52F67D694";
```

下一步是创建一个数组，用于存放属性名称和这些属性对应的值。此数组应包含您要在目标记录中更新的所有属性/值对。出于说明目的，这些值将被硬编码到数组中，但在实际场景中，您可能会从单独的 OData 查询或 CRM 表单中的字段获取这些值。

```
var updateVals=["new_address1,new_City,new_State ","23 A Lane,Boulder,CO"];
```

数据放入数组后，您就可以构建服务实例化代码，并将此数组传递进去。服务实例化与您之前看到的查询数据非常相似，但必须包含几个 `setRequestHeader` 指令。其中有一个是更新方法独有的，查询和创建方法都不会使用，即：

```
service.setRequestHeader("X-HTTP-Method","MERGE");
```

当服务被实例化时，必须监听过程的状态，并且只有在到达特定状态时才能写入。监听此状态的代码示例如下：

```
service.onreadystatechange = function(){
 if(this.readyState == 4)
```

更新的完整代码如清单 4-4 所示。

***清单 4-4*.**  更新方法

```
function UpdateRecord()
{
 var id ="D2CA7A4C-D105-E311-A5D1-B4B52F67D694";
 var updateVals=["new_address1,new_City,new_State ","23 A Lane,Boulder,CO"];
 var strEntitySet ="AccountSet";

// 将字段和值分配给数组
 var array=[];
 for(var i = 0;i < updateVals.length;i++)
 {
  array[i] = updateVals[i].split(",");
 }

var entity = new Object();
 for(var i = 0;i < 1;i++)
 {
  for(var j = 0;j < array[i].length;j++)
  {
   entity[[array[i][j]]]=array[i + 1][j];
  }
 }

var serverUrl = Xrm.Page.context.getServerUrl();
 var service = new ActiveXObject("MSXML2.XMLHTTP.3.0");
 var oDataEndpointUrl = serverUrl +"/XrmServices/2011/OrganizationData.svc/";
 oDataEndpointUrl += strEntitySet;
 oDataEndpointUrl += "(guid'"+id+"')";

service.open("POST",encodeURI(oDataEndpointUrl),true);
 service.setRequestHeader("Accept","application/json");
 service.setRequestHeader("Content-Type","application/json; charset=utf-8");
 service.setRequestHeader("X-HTTP-Method","MERGE");
 service.onreadystatechange = function(){
 if(this.readyState == 4)
 {
  if(this.status==204||this.status==1223)
  {}
  else
  {
   ErrorHandler(service);
  }
 }
};
service.send(JSON.stringify(entity));
}
```

### 创建记录

创建记录的代码与更新记录的代码几乎完全相同。主要区别在于：

1.  您无需指定 GUID——CRM 会自动创建。
2.  您无需设置请求头（`"X-HTTP-Method", "MERGE"`）。
3.  您必须传入所有必填字段。在更新操作中，您创建了一个需要更新的字段数组——这可以是所需的任何字段列表。但在调用创建记录时，字段列表至少必须包含创建记录时所需的所有字段。

## 结论



