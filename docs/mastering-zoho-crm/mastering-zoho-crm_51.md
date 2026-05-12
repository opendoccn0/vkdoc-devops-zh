# 与 Zoho 财务套件集成

可以说，CRM（无论哪种版本）和财务软件（会计、簿记等）是任何组织军械库中最重要的两个信息系统（或软件）。

因此，可以稳妥地说，在大多数情况下（如果不是全部），让它们在同一套体系中协同工作听起来会是个非常棒的主意。幸运的是，如果你是 Zoho 用户，你可以集成 Zoho CRM 和 Zoho 财务套件（Books、Invoice、Expense、Subscriptions），让它们协同工作。

请按照以下步骤集成 Zoho CRM 和 Zoho 财务套件：

1.  在 Zoho CRM 中打开 `Setup` ➤ `Extensions & APIs` ➤ `Zoho` ➤ `Zoho Finance Suite`。然后点击集成页面上的 `Get Started` 按钮（图 6-13）。

    ![A435826_1_En_6_Fig13_HTML.jpg](img/A435826_1_En_6_Fig13_HTML.jpg)

    *图 6-13.*

2.  在下一页（图 6-14），选择你想要与 CRM 集成的财务套件应用，然后点击 `Next` 继续。

    ![A435826_1_En_6_Fig14_HTML.jpg](img/A435826_1_En_6_Fig14_HTML.jpg)

    *图 6-14.* 选择要与 CRM 集成的财务套件应用

3.  页面会展开。输入你公司的组织详细信息，类似于图 6-15。这些信息将供上一步选择的财务套件应用用于创建组织。完成后点击 `Next`。

    ![A435826_1_En_6_Fig15_HTML.jpg](img/A435826_1_En_6_Fig15_HTML.jpg)

    *图 6-15.* 输入组织详细信息

4.  页面再次展开，询问你希望在（CRM 中）与谁进行财务交易（图 6-16）。选择 `Accounts & their Contacts`，这样财务套件应用的功能将对**客户** 和**联系人** 同时启用。

    ![A435826_1_En_6_Fig16_HTML.jpg](img/A435826_1_En_6_Fig16_HTML.jpg)

    *图 6-16.* 指明哪些 CRM 模块将用于财务交易

5.  点击 `Save` 完成集成。将显示集成详情（图 6-17）。只要集成处于活动状态，**客户** 及其**联系人**、**供应商** 和**产品** 信息就会在 CRM 与已启用的财务套件应用之间同步。

    ![A435826_1_En_6_Fig17_HTML.jpg](img/A435826_1_En_6_Fig17_HTML.jpg)

    *图 6-17.* CRM 与财务套件成功连接后的集成详情

6.  将鼠标悬停在 `Accounts & its Contacts` 同步框上（图 6-18）。然后点击设置图标（齿轮）配置同步。

    ![A435826_1_En_6_Fig18_HTML.jpg](img/A435826_1_En_6_Fig18_HTML.jpg)

    *图 6-18.* 更改同步设置

7.  在同步设置页面（图 6-19），查看 CRM 与财务套件之间的同步模块、覆盖规则和字段映射。目前，保持这些值不变，返回集成摘要页面。

    ![A435826_1_En_6_Fig19_HTML.jpg](img/A435826_1_En_6_Fig19_HTML.jpg)

    *图 6-19.* 同步设置页面

8.  在集成页面，向下滚动到 `CRM Trigger Points`。在这里，你可以告诉 Zoho Books（财务套件中的会计应用）根据 CRM 交易所处的阶段执行什么操作。

9.  点击 `Estimate`（图 6-20）查看可用选项。例如，你可以设置 Zoho Books，当交易处于“报价/提案”阶段时自动创建预估单。

    ![A435826_1_En_6_Fig20_HTML.jpg](img/A435826_1_En_6_Fig20_HTML.jpg)

    *图 6-20.* 从 CRM 配置 Zoho Books 触发器点

10. 选择 `Invoice`（图 6-21）。此选项更简单，没有分阶段设置。如果你点击第三个选项 `None`，那么 CRM 将不会在 Books 中触发任何操作。保持选择 `Invoice` 并点击 `Save` 以应用更改。

    ![A435826_1_En_6_Fig21_HTML.jpg](img/A435826_1_En_6_Fig21_HTML.jpg)

    *图 6-21.* 设置当交易阶段标记为赢单（或输单）时，在 Zoho Books 中创建（或作废）新发票

你随时可以返回并微调 CRM 与财务套件之间的同步设置。

## 参考

如果在某处遇到问题，请随时查阅官方文档，网址为：[`https://www.zoho.com/crm/help/zoho-finance-suite/`](https://www.zoho.com/crm/help/zoho-finance-suite/)。



