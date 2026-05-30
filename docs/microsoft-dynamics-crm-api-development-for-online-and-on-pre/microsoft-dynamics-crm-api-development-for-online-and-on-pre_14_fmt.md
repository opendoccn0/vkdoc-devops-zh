# .NET 应用程序与 CRM SDK        第 2 章

从外部 .NET 应用程序和程序集与 `CRM` 协作是一项重要活动，`CRM SDK` 对此提供了良好的支持。在许多实际场景中，你可能需要编写代码与 `CRM` 进行通信。其中一些场景涉及数据的集成和迁移，这些将在第 3 章中介绍。其他场景包括处理小批量数据、为报告目的拉取数据，以及为外部应用程序提供数据视图。本章概述了如何编写一个用于读写 `CRM` 的 `C#` 程序集。此外，还讨论了如何将 `CRM` 数据写入 `SQL Server`。

## 构建应用程序和程序集

使用 `Visual Studio`，创建一个解决方案，其中包含一个 `C# Windows Forms 应用程序`和一个 `C#` 类库程序集（请参见图 2-1）。窗体上有一个按钮，用于调用该程序集。该程序集包含所有用于从 `CRM` 读取数据和向其写入数据的业务逻辑。

![9781430263463_Fig02-01.jpg](img/9781430263463_Fig02-01.jpg)

图 2-1. C# Windows Forms 应用程序

一旦创建包含这两个项目的解决方案，你需要添加对几个 `CRM` 程序集的引用。你可以在 `CRM SDK` 的 `sdk\bin` 目录中找到这两个程序集。类库中所需所有程序集的完整列表，以及解决方案中这两个项目的结构，如图 2-2 所示。

![9781430263463_Fig02-02.jpg](img/9781430263463_Fig02-02.jpg)

图 2-2. 引用和解决方案结构

### 引用

`Windows 窗体`项目需要引用该类库。该窗体主要用于启动测试过程——可以在其上放置一个按钮，并将其与程序集中的方法绑定。在此示例中，该过程将检索 `CRM` 中的客户数据，并将这些数据写入本地 `SQL` 表。因此，你可以将按钮命名为 `InsertData`，并在其后放置类似代码清单 2-1 所示的代码。代码显示了对该类库的引用，并通过调用 `InsertToSql()` 方法对该类进行了实例化。

***代码清单 2-1*.**  窗体上的按钮单击事件

```
using DemoCreateCrmFromApp;

private void button1_Click(object sender, EventArgs e)
{
 DemoCreateCrmFromApp.InsertCrmRecords obj = new DemoCreateCrmFromApp.InsertCrmRecords();
 obj.InsertToSql();
}
```

### 调用程序集

单击按钮时，将调用类库中的逻辑。将代码包含在类库中的价值很高。以下是使用程序集的一些主要原因：

*   程序集可以从各种应用程序和平台调用。此示例展示了从 `Windows Forms 应用程序`调用程序集，但实际上，程序集可以从几乎任何 Microsoft 技术或平台进行调用，包括 `SQL Server`、`BizTalk`、`SharePoint`、工作流、`WCF` 和 `Web Services` 等。

*   代码可以存储在全局程序集缓存中，以便于在各种应用程序中引用。

*   程序集可以进行版本控制。这允许同一个程序集的多个实例存在于 `全局程序集缓存 (GAC)` 中，而调用该程序集的旧版本客户端可以引用旧版本的程序集。较新的客户端则可以访问新功能。

## 检索 CRM 数据并写入 SQL Server

此示例的程序集由一个包含多个方法的类组成。第一种方法是 `InsertToSql` 方法，它是客户端可调用的主要方法。它定义一个连接字符串（可以作为参数传入），并启动与 `CRM` 的连接。然后，它从 `CRM` 检索客户账户，并将每个账户插入到 `SQL` 表中。此主要方法的代码如代码清单 2-2 所示。

***代码清单 2-2*.**  主进程

```
public void InsertToSql()
{
 string connectionString = "Url=https://myinstance.crm.dynamics.com;
  Username=me@myinstance.onmicrosoft.com; Password=p@ssword";
 Microsoft.Xrm.Client.CrmConnection connection = CrmConnection.Parse(connectionString);
 var service = new OrganizationService(connection);
 var context = new CrmOrganizationServiceContext(connection);
 EntityCollection accounts = getAccounts(service);
 if (accounts.Entities.Count >= 1)
 {
  for (int i = 0; i < accounts.Entities.Count; i++)
  {
   Entity account = accounts.Entities[i];
   insertSQL(account);
  }
 }
}
```

### 检索数据

这里有两个方法值得检查。第一个是 `getAccounts` 方法（完整代码如代码清单 2-3 所示），它查询 `CRM` 并检索所有列和所有可用的账户。这些数据以 `EntityCollection` 的形式返回到调用进程，并且可以在主方法的循环中像对象数组一样进行访问。

***代码清单 2-3*.**  查询客户账户

```
public EntityCollection getAccounts(OrganizationService service)
{
 RetrieveMultipleRequest getRequest = new RetrieveMultipleRequest();
 QueryExpression qex = new QueryExpression("account");
 qex.ColumnSet = new ColumnSet() { AllColumns = true };

 getRequest.Query = qex;
 RetrieveMultipleResponse returnValues = (RetrieveMultipleResponse)service.Execute(getRequest);
 return returnValues.EntityCollection;
}
```

### 写入 SQL Server

第二个需要查看的方法如代码清单 2-4 所示，该代码负责将数据插入 `SQL`。此方法使用存储过程进行插入，并根据账户实体中返回的数据传入几个参数。这个名为 `insertSQL___` 的存储过程如代码清单 2-5 所示。

***代码清单 2-4*.**  将 CRM 数据插入 SQL

```
public void insertSQL(Entity account)
{
 string sqlConnectionString = "Data Source=server123;Initial Catalog=Demo;Integrated Security=True";
 string storedProcedure = "spInsertAccount";

 SqlConnection sqlConnection = new SqlConnection(sqlConnectionString);
 SqlCommand sqlCommand = new SqlCommand(storedProcedure,sqlConnection);

 sqlCommand.CommandType = CommandType.StoredProcedure;
 sqlConnection.Open();
```

```csharp
SqlParameter paramAccountName = new SqlParameter();
paramAccountName.Direction = ParameterDirection.Input;
paramAccountName.ParameterName = "@AccountName";
paramAccountName.Value = account.Attributes["name"];
sqlCommand.Parameters.Add(paramAccountName);

SqlParameter paramAccountId = new SqlParameter();
paramAccountId.Direction = ParameterDirection.Input;
paramAccountId.ParameterName = "@AccountId";
paramAccountId.Value = account.Attributes["accountid"];
sqlCommand.Parameters.Add(paramAccountId);

SqlParameter paramAccountNumber = new SqlParameter();
paramAccountNumber.Direction = ParameterDirection.Input;
paramAccountNumber.ParameterName = "@AccountNumber";
if (account.Attributes.Contains("accountnumber"))
{
    paramAccountNumber.Value = account.Attributes["accountnumber"];
}
else
{
    paramAccountNumber.Value = "No Account Number";
}
sqlCommand.Parameters.Add(paramAccountNumber);

sqlCommand.ExecuteNonQuery();
sqlConnection.Close();
```

**列表 2-5.** 用于插入记录的存储过程

```sql
CREATE PROCEDURE spInsertAccount
    -- 在此处添加存储过程的参数
    @AccountName as nvarchar(100)
    ,@AccountId as nvarchar(40)
    ,@AccountNumber as nvarchar(20)
AS
BEGIN
    SET NOCOUNT ON;
    -- 在此处添加过程的插入语句
    INSERT INTO [Demo].[dbo].[Account]
        ([AccountName]
        ,[AccountID]
        ,[AccountNumber]
        ,[InsertDate])
    VALUES
        (@AccountName
        ,@AccountId
        ,@AccountNumber
        ,GetDate())
END
```

完成这个练习的价值在于展示从 CRM 中提取数据并填充到表中所需的具体操作。在使用 CRM Online 时，您经常会遇到需要在本地环境中获取数据的情况——例如，当您需要编写一些本地分析报告时。第 3 章将向您介绍 Scribe Online。它的一个工具是 Scribe Replication Services，该服务可从 CRM 中提取数据并写入本地数据库。基于您刚才完成的简单客户场景，可以看到，对于您感兴趣的每个实体，都可以轻松编写此逻辑，而无需购买第三方工具。关于集成的建议将在第 3 章中介绍，但仅从以代码为中心的角度来看，遍历每个实体、拉取所有字段并将数据存储在本地是相对容易的。

## 在 CRM 中创建和删除记录

现在您已经完成了从 CRM 读取数据并编写基础连接代码的过程，我们快速介绍一下如何创建和删除记录。我们使用包含两个项目的同一个 Visual Studio 解决方案。

### 创建记录

对于记录的创建，我们不再展示如何将 CRM 中的客户集合写入 SQL Server，而是演示如何将其写入 CRM 中的另一个实体实例。为便于说明，该实体是客户实体的副本，名为 `new_accountcopy`。请按照以下步骤将此数据写入 CRM：

1.  在表单上添加另一个按钮，并将点击事件绑定到包含写入 CRM 代码的 C# 类中的方法。列表 2-6 展示了执行此操作的示例代码。

**列表 2-6.** 在 CRM 中创建新记录

```csharp
public void CreateNewAccount(Entity account, OrganizationService service)
{
    Entity newAccount = new Entity("new_accountcopy");

    newAccount.Attributes["new_name"] = account.Attributes["name"];
    newAccount.Attributes["new_address1"] = account.Attributes["address1_line1"];
    newAccount.Attributes["new_city"] = account.Attributes["address1_city"];
    newAccount.Attributes["new_state"] = account.Attributes["address1_stateorprovince"];
    newAccount.Attributes["new_zipcode"] = account.Attributes["address1_postalcode"];
    service.Create(newAccount);
}
```

2.  在列表 2-2 的循环中，原先是调用 `insertSQL()` 方法，现在将此调用改为执行列表 2-6 中的方法。该调用可如下执行：

```csharp
CreateNewAccount(account, service);
```

### 删除记录

删除记录很简单，但需要知道要删除记录的 GUID。如果您正在创建客户记录，可以获取 GUID 并立即删除该记录，如列表 2-7 所示。显然，在大多数情况下，您需要先查询客户记录以获取要删除记录的 GUID。

**列表 2-7.** 创建、获取 GUID、删除记录

```csharp
// 创建客户记录（对列表 2-6 内容的扩展）
Guid gd = service.Create(account);

// 现在使用创建方法返回的 ID 删除该客户记录
service.Delete("account", gd);
```

您完成的这些演示展示了如何检索、创建和删除数据，但您还可以更新、关联和取消关联记录（以及执行更多操作）。请熟悉组织服务（在列表 2-6 中称为 `service`），因为它包含许多用于从 CRM 读取数据和向 CRM 写入数据的最重要方法。它不仅用于通过 .NET 与 API 交互，还用于 JScript 和 REST 调用（如第 4 章所述）。

## 使用早期绑定类

使用 SDK 很简单，可以让您完成任何所需的任务，但它也需要您了解实体结构。例如，要设置一个属性，您必须显式指定属性名称（例如 `Attributes["new_name"]`）。在代码中无法直接访问对象的所有属性，您必须通过用户界面中的自定义设置部分引用 CRM 实体来查找各个字段的名称。这被称为*晚期绑定*，因为您编写的代码在开发时无法访问对象模型——仅在运行时才能访问。

不过，您可以通过使用 CRM Service Utility 来采取步骤，利用早期绑定处理 CRM 对象。此工具可用于生成一个 C# 类，您可以将该类添加到您的解决方案中。添加后，您将能够通过 IntelliSense 访问每个实体上可用的所有字段和属性，无需知道对象的名称和类型即可设置、检索和计算各个字段。

CRM Service Utility 即 `CrmSvcUtil.exe`，位于 CRM SDK 的 `sdk\bin` 文件夹中。图 2-3 显示了从命令行调用的示例实例。您最可能使用的参数如表 2-1 所示（通过在命令行输入 `CrmSvcUtil.exe /help` 可查看完整列表）。

![9781430263463_Fig02-03.jpg](img/9781430263463_Fig02-03.jpg)

**图 2-3.** 执行 CRM Service Utility 命令行工具

**表 2-1.** CRM Service Utility 参数

| 查询选项 | 描述 |

| --- | --- |


| `URL` | 这是 CRM 组织服务的本地或在线实例 URL。完整 URL 可从 CRM Web 用户界面中“设置”的“自定义”菜单选项下的“开发者资源”选项获取。 |
| `out` | 输出目录，用于写入包含当前 CRM 解决方案中所有实体和属性定义的 C#文件。 |
| `username` | 您所连接的 CRM 环境的用户名。 |
| `password` | 您所连接的 CRM 环境的密码。 |
| `namespace` | 命名空间用于引用正在生成的类中的所有对象。您可能需要详细描述并将其命名为类似`CompanyName.CRM.Proxies`的形式。 |

生成的文件（如图 2-4 所示）将包含完整 CRM 解决方案中的所有实体和属性，且文件体积可能相当大（本例中超过 5 MB，而生成该文件的 CRM 实例自定义项非常少）。

![9781430263463_Fig02-04.jpg](img/9781430263463_Fig02-04.jpg)

图 2-4. 生成的文件（注意文件大小）

将生成的文件添加到您在本章前面开发的 C#类库中。添加完成后，您可以修改代码以创建记录（如清单 2-6 所示），从而使用早期绑定。所有实体属性均可通过代码设置，如清单 2-8 所示。图 2-5 展示了在 IntelliSense 中，实体属性现在如何在 account 实体上可用。

**清单 2-8.** 使用早期绑定的 CreateNewAccount 方法

```csharp
public void CreateNewAccountEarlyBound(CrmSdkExample.Account account, OrganizationService service)
{
    CrmSdkExample.new_accountcopy newAccount = new CrmSdkExample.new_accountcopy();
    newAccount.new_name = account.Name;
    newAccount.new_address1 = account.Address1_Line1;
    newAccount.new_City = account.Address1_City;
    newAccount.new_State = account.Address1_StateOrProvince;
    newAccount.new_ZipCode = account.Address1_PostalCode;
    service.Create(newAccount);
}
```

![9781430263463_Fig02-05.jpg](img/9781430263463_Fig02-05.jpg)

图 2-5. 使用早期绑定时在设计时可用的属性

## 结论

通过处理本章概述的各种场景，您应该能够利用 SDK 的强大功能，在.NET 中实现所需的任何解决方案。您可以根据偏好（具体取决于实体及其关联字段的复杂程度）使用晚期绑定或早期绑定类。通过 SDK 进行插入、更新、删除和检索数据操作均只需极少的精力。

许多需求可能会促使您开发自己的自定义.NET 解决方案来与 CRM SDK API 交互，但集成和迁移是最常见的两个场景。我们将在第 3 章中讨论这些主题。
