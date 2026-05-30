# 文本排版

由于代码在两个不同进程中跨越四层运行，且大部分情况下需通过网络连接不同服务器，您应当认识到自动化测试对于确保这些层级集成稳定性的重要性。以下是用于验证持久化逻辑的集成测试代码：

```csharp
using ClearMeasure.OnionDevOpsArchitecture.Core.Model;
using NUnit.Framework;
using Shouldly;
namespace ClearMeasure.OnionDevOpsArchitecture.IntegrationTests.DataAccess.Mappings
{
public class ExpenseReportMappingTester
{
[Test]
public void ShouldPersist()
{
new DatabaseTester().Clean();
var report = new ExpenseReport
{
Title = "TestExpense",
Description = "This is an expense",
Number = "123",
Status = ExpenseReportStatus.Cancelled
};
using (var context = new StubbedDataContextFactory().GetContext())
{
context.Add(report);
context.SaveChanges();
}
ExpenseReport rehydratedExpenseReport;
using (var context = new StubbedDataContextFactory().GetContext())
{
rehydratedExpenseReport = context
.Find(report.Id);
}
rehydratedExpenseReport.Title.ShouldBe(report.Title);
rehydratedExpenseReport.Description.ShouldBe(report.Description);
rehydratedExpenseReport.Number.ShouldBe(report.Number);
rehydratedExpenseReport.Status.ShouldBe(report.Status);
}
}
}
```

这种集成测试模式可重复应用于所有需要通过对象关系映射器持久化到数据库的类。其基本流程是：通过 ORM 将对象发送至数据库，清除内存，然后再次查询以重建对象。本例展示了我们的第一个测试辅助工具。调用`DatabaseTester.Clean()`表示一个辅助方法，它能按照外键依赖顺序删除数据库中所有表的全部记录。该方法的代码量较大，本书无法完整展示。如果您对此感兴趣，请克隆本书附带的 Git 仓库。在涉及数据库的集成测试中，每个测试用例都负责将数据库置于已知状态。在许多情况下，从空数据库开始运行测试是合适的——本例正是如此。而在其他场景中，您可能需要在测试套件执行前预先加载一小部分已知数据集。为构建目的维护测试数据集可能耗费大量时间，因此不要将其作为首选方案。

### 全系统测试

实现验收标准的全系统测试应从应用程序的外部接口开始。如果被测功能是 Web 服务，测试应执行环境设置并调用该服务；如果接口是用户界面屏幕，测试应导航至该屏幕并进行操作；如果接口是用于数据导入的自定义 Excel 文件摄取，测试应生成 Excel 文件并将其放置到正确的文件路径以待处理。您已经掌握了其中的规律。

由于 Web 应用程序非常普及，您的.NET DevOps 流程中必然会包含 Selenium 测试。您可以在微软文档中找到 Selenium 测试的实现方法。^(³⁸)对于简单的基于表单的登录界面，Selenium 测试可能如下所示：

```csharp
[Test]
public void ShouldLoginAndLogOut()
{
Driver.Navigate().GoToUrl(AppUrl);
var login = Driver.FindElement(
By.XPath("//button[contains(text(), 'Log In')]"));
login.Click();
Driver.Title.ShouldStartWith("Home Page");
var logout = Driver.FindElement(By.LinkText("Logout"));
logout.Click();
Driver.Title.ShouldStartWith("Login");
}
```

在此示例中，`Driver`是一个属性，它是封装了浏览器中网页模型的 Selenium 驱动程序类。这些测试可以在任意能够启动并控制浏览器实例的机器上执行。由于全系统测试针对的是完全部署的环境，因此 CI 构建流程必须将测试套件打包，并随应用程序组件一同部署至 TDD 环境中。我们将在后续章节中详细讨论打包和部署。

## 审查

Azure Repos 或 GitHub 中的拉取请求是进行代码审查的理想场所。以下是 Azure Repos 中的流程：我们从准备合并的功能分支开始，开发者创建拉取请求。根据策略，开发者需使用包含审查所有步骤的 Markdown 任务列表初始化描述信息。该列表可从维基或随应用程序存储的 Markdown 文件中提取，如图 7-7 所示。

![../images/488730_1_En_7_Chapter/488730_1_En_7_Fig7_HTML.png](img/488730_1_En_7_Fig7_HTML.png)

*图 7-7 执行多步骤审查的拉取请求*

审批者可以在审查过程中逐项勾选清单。当某项未通过时，可使用评论功能并拒绝该拉取请求。开发者可向分支提交更多提交以修复问题，然后通过拉取请求中的评论请求审查者重新检查。一旦分支满足审查中的所有标准，审批者即可批准拉取请求并合并分支。审查清单以及用于解决所有问题的完整对话记录，均会完整记录在 Azure Repos 中。

## 本章小结

在本章中，您学习了如何利用现有研究来预测应用程序可能出现的缺陷数量，并了解了行业中三种关键的缺陷移除方法。我们涵盖了静态分析、多层级测试，以及审查的概念与实施。掌握这些缺陷移除方法后，您的团队甚至能在开发阶段快速消除缺陷，而非将其带入下游阶段。