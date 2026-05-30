# 数据共享

数据共享使您能够安全高效地在组织内部或外部共享 Snowflake 账户中的数据，与成千上万的其他组织一起，以数据消费者、数据提供者和数据服务提供者的身份跨公有云提供数据。

在 Snowflake 中进行数据共享时，无需移动实际数据。这意味着您无需生成额外的物理数据副本。这节省了时间和存储成本，并降低了风险，因为制作的副本越多，数据出现偏差、变得陈旧或过时的可能性就越大。因此，消费者唯一的成本就是查询共享数据所需的计算资源。

所有数据共享均在 Snowflake 的服务层和元数据层之间进行管理，这得益于 Snowflake 独特的存储与计算分离架构。

## 数据市场

数据市场可直接从 Snowflake 的 Web UI 访问，使用户能够从众多数据提供者那里发现免费和付费的数据源。

您可以通过点击数据市场中的按钮即时获得数据访问权限，这些数据在您 Snowflake 账户中的使用体验与其他任何数据库无异。此外，这些数据是实时的，意味着数据提供者会刷新和更新其数据源，从而使您无需任何操作即可自动获取最新数据。

这种快速简便的数据消费方式使您能够增强自己的内部数据集，从而产生新的业务洞察。

### 货币化

Snowflake 为您提供了一种令人兴奋的可能性，您可以轻松成为数据提供者，并将现有数据资产货币化。例如，您的组织可能存储着其他组织认为价值极高的数据。典型用例包括最新的投资和交易数据、来自机械设备的运营传感器和设备数据日志，或是识别特定人群或客户细分行为与趋势的营销数据，这些仅仅是可以利用数据市场的几个例子。

开始货币化之旅的最佳方式是评估您当前拥有的数据集及其在市场上的潜在价值。进行评估时，明智的做法是考虑如何通过机器学习技术（例如用于生成洞察和分析）为这些数据增加更多价值。这可能会使其对潜在客户更具吸引力。

还应仔细考虑选择定价策略。思考您的数据采集成本、按时刷新数据并确保没有数据质量问题所花费的时间和精力。将数据增强和打包以备上市的成本是多少？确保这包括了任何补充或丰富工作。您的客户从其他渠道获得这些数据的难易程度如何？这些数据能为他们的组织带来什么价值？事先做好调研很重要，因为这最终将引导您做出商业决策，决定哪些数据集真正值得推向市场。

### 数据交换

数据市场允许您创建并托管自己的数据交换。这样，您就可以在您选择邀请的一组成员之间安全地发布和共享数据集。搭建自己的数据交换提供了一个机会，可以消除为数据消费者创建文件所需的 FTP、文件共享和繁琐的 ETL 流程，并在一定程度上打破组织中的信息孤岛。

## 提供者和消费者

数据提供者是指将其数据提供给其他 Snowflake 账户消费的 Snowflake 账户。您可以将一个数据库与一个或多个 Snowflake 账户共享。共享数据库后，您仍然可以使用细粒度访问控制功能来管理对共享数据库中特定对象的访问权限。

数据消费者是指任何选择从数据提供者提供的共享中创建数据库的账户。一旦消费者创建了数据库，它的行为就与任何 Snowflake 数据库无异。

## 什么是共享？

假设您的 Snowflake 账户中有一个数据库，里面包含重要信息的表，并且您想要与他人共享。为此，您需要创建一个共享。

您可以创建一个共享，并选择将数据库中的表添加到该共享中，然后再向您要共享数据的其他账户提供访问权限。实际上，您所做的只是与其他账户共享一个指向您数据的指针。

当您创建共享时，它会为您的数据库创建一个对象，该对象包含共享数据库所需的所有信息。此信息包括授予对要共享的数据库、模式及其内特定对象的访问权限的权限。

一旦数据消费者从共享中创建了数据库，它就会创建一个该数据库的只读版本，其中包含您（作为提供者）已授予访问权限的所有对象。

**注意**

添加到共享中的任何新对象都会立即可供所有消费者使用。

共享由数据提供者控制，这意味着随时可以撤销对共享或共享内任何对象的访问权限。要终止数据共享，您可以运行以下命令：

```
DROP SHARE >
```

删除共享会立即阻止任何消费者账户访问该共享。任何针对该共享的查询都将失败。删除共享后，您可以用相同的名称重新创建它，但这不会恢复之前删除的共享中的任何数据库。Snowflake 会将重新创建的共享视为一个全新的共享。

在图 7-3 中，提供者托管了两个数据库：`Sales` 和 `Orders`。每个数据库包含两个独立的模式。提供者决定将 `Sales` 数据库中的 `Store` 模式与一个消费者共享，而将 `Orders` 数据库中的 `Transactions` 模式与另一个消费者共享。在此场景中，消费者仅拥有对这些模式的只读访问权限；他们无法查看 `Salesperson` 或 `Shipping` 模式。您可以选择共享整个数据库，或共享单个数据库对象，例如表或视图。

![](img/515366_1_En_7_Fig3_HTML.png)

图 7-3：从提供者到消费者的数据共享示例

## 读者账户

数据共享仅适用于拥有 Snowflake 账户的客户。但是，如果消费者不是 Snowflake 客户呢？针对这种情况，您可以创建一个读者账户，顾名思义，它允许对共享进行只读访问。该共享位于提供者的账户内，这意味着读者账户只能消费创建它的提供者账户中的数据。

这意味着提供者负责读者账户产生的所有成本。幸运的是，您可以通过为读者账户分配一个专用的虚拟仓库来跟踪使用情况，并在需要时向其收费。

### 使用专用数据库进行数据共享

我个人偏好采用的方法之一是创建一个用于共享的专用数据库。此数据库仅包含引用原始数据所在数据库的安全视图（顺便一提，安全视图是目前唯一支持数据共享的视图类型）。

图 7-4 展示了具体实现方式。在专用数据库中创建了一个视图，该视图关联了 `Orders` 和 `Sales` 两个数据库中的数据，用于提供按门店划分的交易记录。随后，此视图被添加到一个数据共享中，并授权给数据使用者访问。

我认为这种方法更简洁、更透明，并且能更轻松地管理数据共享流程。采用此方法意味着我只共享安全视图，且所有这些视图都位于同一个数据库内。同时，这也能确保我组织内的数据库不受任何新的或变化的数据共享需求影响。

请记住，在现有共享中创建的新对象会立即对数据使用者可见。此方法还能降低用户误共享对象的可能性，因为他们在该数据库中创建任何内容的唯一初衷就是为了共享！

需要指出的是，被用于数据共享的安全视图所引用的任何数据库，都需要授予 `REFERENCE_USAGE` 权限。

![](img/515366_1_En_7_Fig4_HTML.png)

图 7-4

使用专用数据库和安全视图进行数据共享

## 数据清洁室

如果你正在阅读本书且具备数据仓库背景，那么你很可能从未接触过“数据清洁室”这个术语。在本节中，我将简要介绍数据清洁室的基本概念及其旨在解决的问题。

近年来，个人的网络活动可以通过 Cookie 进行追踪。品牌和零售商利用这些信息来向用户的网页会话推送相关广告。这导致客户隐私受到损害，从而促使了第 4 章中所述的一些数据保密法规（如 GDPR）的出台。这意味着，依赖追踪用户行为的组织现在更难通过相同方式获取数据。这推动了数据清洁室的兴起。

数据清洁室是一种概念，它使广告主和品牌能够在无需相互共享任何 PII/原始数据的情况下匹配用户级数据。这是一个遵循隐私优先原则的安全封闭环境。它允许品牌将自己的数据与合作伙伴的数据进行匹配，从而在细粒度的用户层面改进分析和定向，而无需向对方暴露这些信息。

例如，像 Facebook、亚马逊和谷歌这样的主要广告平台都使用数据清洁室，向广告主提供其广告在平台上的表现匹配数据。

你可以结合使用 Snowflake 的数据共享功能以及各种安全与访问控制，来提供相同的功能。用户级数据进入清洁室，汇总后的分析洞察则输出，从而在保护客户数据的同时，为品牌和合作伙伴提供所需信息。

## 融会贯通

现在，你已经对 Snowflake 提供的多项功能有了深入的了解。让我们将它们结合起来，解决一个实际问题。

## 示例场景

假设你需要向在不同地区为你经营门店的几位特许经营商共享销售业绩数据。他们希望近乎实时地获取其门店的最新销售数据。所有门店的销售数据都存储在一个主销售表中。你的特许经营商需要且仅被允许查看自己门店的数据。

在过去，使用你老旧的本地数据库技术时，你需要运行一系列全天候的任务来查询数据库并将数据输出为平面文件。该文件会被上传到一个安全的 FTP 服务器，然后传输到特许经营商的 FTP 服务器，供他们提取。这些任务有时会因网络带宽限制而失败。由于文件需要从一个地理区域复制到另一个区域，因此复制过程也需要很长时间。伴随着所有这些数据移动和多个故障点，这对支持此流程的团队来说是一个巨大的资源消耗。

值得庆幸的是，你的公司最近将数据从旧版数据库迁移到了云端的 Snowflake！

现在，你的任务不仅是重建文件传输流程，而是要找到一种更好的方式，将数据提供给特许经营商。你立刻想到了使用你读过的数据共享功能。然而，你意识到，由于跨区域查询存在延迟问题，仅从你的主数据库创建共享并不是最高效的方式。

你考虑在特许经营商所在的区域创建主数据库的副本。但你更希望避免复制整个数据库所带来的成本与低效，而仅仅是为了创建销售主表的共享。

你在想，是否可以使用流（Streams）和任务（Tasks）来捕获销售主表的变更，并将其推送到一个新数据库，同时在该复制表上使用一组安全视图（每个视图筛选出仅对应门店的数据）。

然后，就可以仅将此数据库连同安全视图一起复制到特许经营商所在的区域。接着，可以创建共享，将每个安全视图映射给对应的特许经营商。

图 7-5 展示了你希望在此处实施的设计。

![图 7-5](img/515366_1_En_7_Fig5_HTML.png)

图 7-5

包含流、任务、复制以及使用安全视图进行数据共享的实践示例示意图

以下代码展示了如何在 Snowflake 中实现此目标：

```sql
USE ROLE ACCOUNTADMIN;
//在您的本地账户中，创建或替换一个包含部分数据的数据库
CREATE OR REPLACE DATABASE SOURCEDB;
CREATE OR REPLACE SCHEMA SALES;
//创建一个序列用于该表。
CREATE OR REPLACE SEQUENCE SEQ_SALES
START = 1
INCREMENT = 1;
//创建 SALES_MASTER 表
CREATE OR REPLACE TABLE SALES.SALES_MASTER
(ID NUMBER,
STORE_NO INT,
SALES_DATE TIMESTAMP_TZ,
SALES INT,
REGION VARCHAR(10));
INSERT INTO SALES.SALES_MASTER
SELECT SOURCEDB.SALES.SEQ_SALES.NEXTVAL, 100, '2021-06-07 02:21:10.00 -0700', 100, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 100, '2021-06-08 02:21:10.00 -0700', 190, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 100, '2021-06-09 02:21:10.00 -0700', 104, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 100, '2021-06-10 02:21:10.00 -0700', 150, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 101, '2021-06-07 02:21:10.00 -0700', 3201, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 101, '2021-06-08 02:21:10.00 -0700', 2987, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 101, '2021-06-09 02:21:10.00 -0700', 3241, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 101, '2021-06-10 02:21:10.00 -0700', 3829, 'APAC'
UNION
SELECT SEQ_SALES.NEXTVAL, 102, '2021-06-07 02:21:10.00 -0700', 675, 'EUR'
UNION
SELECT SEQ_SALES.NEXTVAL, 102, '2021-06-08 02:21:10.00 -0700', 435, 'EUR'
UNION
SELECT SEQ_SALES.NEXTVAL, 102, '2021-06-09 02:21:10.00 -0700', 867, 'EUR'
UNION
SELECT SEQ_SALES.NEXTVAL, 102, '2021-06-10 02:21:10.00 -0700', 453, 'EUR';
SELECT * FROM SALES.SALES_MASTER;
//创建一个数据库来存储 APAC 销售表和安全视图
CREATE OR REPLACE DATABASE PRIMARYDB;
CREATE OR REPLACE SCHEMA SALES;
CREATE OR REPLACE TABLE PRIMARYDB.SALES.SALES_MASTER_APAC
(ID NUMBER,
STORE_NO INT,
SALES_DATE TIMESTAMP_TZ,
SALES INT);
//用现有记录填充表
INSERT INTO PRIMARYDB.SALES.SALES_MASTER_APAC
SELECT ID, STORE_NO,SALES_DATE, SALES FROM SOURCEDB.SALES.SALES_MASTER WHERE REGION = 'APAC';
//为每个加盟店创建安全视图
CREATE OR REPLACE SECURE VIEW PRIMARYDB.SALES.FRANCHISEE_100 AS SELECT * FROM PRIMARYDB.SALES.SALES_MASTER_APAC WHERE STORE_NO = 100;
CREATE OR REPLACE SECURE VIEW PRIMARYDB.SALES.FRANCHISEE_101 AS SELECT * FROM PRIMARYDB.SALES.SALES_MASTER_APAC WHERE STORE_NO = 101;
SELECT * FROM PRIMARYDB.SALES.FRANCHISEE_100;
SELECT * FROM PRIMARYDB.SALES.FRANCHISEE_101;
//设置流以记录源表的变更
CREATE OR REPLACE STREAM SOURCEDB.SALES.STR_APAC_SALES ON TABLE SOURCEDB.SALES.SALES_MASTER APPEND_ONLY = TRUE;
//设置任务以提取源数据库的变更并将其插入到 PRIMARYDB 数据库
CREATE OR REPLACE TASK SOURCEDB.SALES.TSK_APAC_SALES
WAREHOUSE = COMPUTE_WH
SCHEDULE = '1 MINUTE'
WHEN
SYSTEM$STREAM_HAS_DATA('STR_APAC_SALES')
AS
INSERT INTO PRIMARYDB.SALES.SALES_MASTER_APAC SELECT SOURCEDB.SALES.SEQ_SALES.NEXTVAL,STORE_NO, SALES_DATE, SALES FROM MYSTREAM WHERE METADATA$ACTION = 'INSERT' AND STORE_NO IN (100,101) AND REGION = 'APAC';
ALTER TASK SOURCEDB.SALES.TSK_APAC_SALES RESUME;
//向商店 100 的 SALES_MASTER 表插入一条新的销售记录
INSERT INTO SOURCEDB.SALES.SALES_MASTER
SELECT SOURCEDB.SALES.SEQ_SALES.NEXTVAL, 100, '2021-06-13 02:21:10.00 -0700', 999, 'APAC';
//检查流中新添加的记录
SELECT * FROM SOURCEDB.SALES.STR_APAC_SALES WHERE METADATA$ACTION = 'INSERT';
//检查新记录
SELECT *
FROM PRIMARYDB.SALES.SALES_MASTER_APAC;
//将新数据库提升为主数据库
ALTER DATABASE PRIMARYDB ENABLE REPLICATION TO ACCOUNTS AZURE_APAC.ACMEPROVIDERACCOUNT2;
//将现有数据库复制到亚太地区的另一个区域
CREATE OR REPLACE DATABASE SECONDARYDB
AS REPLICA OF AP-SOUTHEAST-2.ACMEPROVIDERACCOUNT1.PRIMARYDB;
//计划辅助数据库的刷新
CREATE OR REPLACE TASK REFRESH_SECONDARYDB_TASK
WAREHOUSE = MYWH
SCHEDULE = '10 MINUTE'
AS
ALTER DATABASE SECONDARYDB REFRESH;
ALTER TASK REFRESH_SECONDARYDB_TASK RESUME;
//为每个加盟商创建或替换共享
CREATE OR REPLACE SHARE SHARE100;
CREATE OR REPLACE SHARE SHARE101;
//向共享添加对象：
GRANT USAGE ON DATABASE SECONDARYDB TO SHARE SHARE100;
GRANT USAGE ON SCHEMA SECONDARYDB.SALES TO SHARE SHARE100;
GRANT SELECT ON VIEW SECONDARYDB.SALES.FRANCHISEE_100 TO SHARE SHARE100;
GRANT USAGE ON DATABASE SECONDARYDB TO SHARE SHARE101;
GRANT USAGE ON SCHEMA SECONDARYDB.SALES TO SHARE SHARE101;
GRANT SELECT ON VIEW SECONDARYDB.SALES.FRANCHISEE_101 TO SHARE SHARE101;
//向共享添加一个或多个消费者账户
ALTER SHARE SHARE100 ADD ACCOUNTS=FRANCHISEE_ACCOUNT_100;
ALTER SHARE SHARE101 ADD ACCOUNTS=FRANCHISEE_ACCOUNT_101;
```