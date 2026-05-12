# 12. 数据管理

数据管理是一门成熟的学科，在解决确保数据正确归属的众多挑战方面正日益获得关注。

良好的数据架构实践侧重于从企业视角管理数据存储环境的结构，这不仅涵盖数据存储本身，还包括相关组件、服务和元数据存储。

数据管理中还考虑了数据访问控制，确保只有合适的人员才有权做出决策。与本讨论最相关的是，为技术人员识别、整理、组织和排列问题的优先级，以便他们提供解决方案。大多数章节都利用了 Snowflake 的构造来辅助我们的探索之旅，并提供了实际示例来助力数据管理。

受限于页面数量，任何单一章节都无法全面阐述数据管理这一主题。因此，在探讨每个主题领域时，我将专注于那些能够辅助我们探索之旅的工具。



### 元数据

元数据的定义非常广泛，不同的人可能有不同的理解。从广义上讲，*元数据*这个词的含义会因观察者的视角而产生语境关联。在本书中，元数据指的是关于其他数据的上下文信息。

任何主题数据集缺少元数据都会导致"数据垃圾化"。这是一种故意创建和分发带有缺失或不完整元数据注释数据的行为，导致这些数据成为未来应用无法使用的垃圾。在`https://tdan.com/data-speaks-for-itself-data-littering/29122`上有更详细的描述。感谢我的朋友黛安·施密特博士让我意识到这一现象。

我们在本章中描述的很多内容，旨在丰富与数据相关的元数据内容。我们将重新讨论对象标记和 Snowflake 数据分类工具。改善元数据的另一种方法是实施一个元数据管理工具，它可以为我们的组织集中管理、整理和丰富元数据。接下来，我建议我们的元数据管理工具与 Snowflake 进行交互，从而实现自动化集成。

最近的基准测试实践，以及监管机构的直接反馈，都证实了金融机构在数据管理方面并没有行业最佳实践模型。为迈向更好的数据管理流程，必须解决当前模型中一系列不足之处。

任何金融机构通过产品创新和业务发展而自然有机增长，再加上战略性的并购，都会导致业务、技术和数据格局变得碎片化，这在许多大型组织中都很常见。这直接导致金融机构现在承担了巨大的成本。

-   为维持其格局运转所需的手工流程复杂且过多
-   随着格局修改或扩展的复杂性及难度增加，项目成本不断上升
-   由于数据在组织系统和流程中流转时存在差异、重复、解释不一致以及使用不一致等问题，风险不断增加，最终导致管理决策过程出现薄弱环节
-   监管机构因机构无法展示良好的数据管理实践，而直接或间接地加强了审查并发布了惩罚性指令

元数据管理是赋予数据上下文和含义的参照系。为数据治理建立恰当的元数据管理是成功的关键。有效治理的元数据提供了数据流转的视图、执行影响分析的能力、通用的业务词汇表及其术语和定义的责任归属，最后还有用于合规的审计追踪。元数据管理成为一项重要能力，使 IT 能够在复杂的集成环境中监督变更，同时提供可信、安全的数据。

没有有效的元数据管理，我们就不能说对数据有足够了解，而且随着数据量的增长，问题会不断累积，最终在我们的上升轨迹中越过临界点，一旦越过，如果不从头开始，就无法逆转和纠正问题。考虑到这一点，如果你的组织尚未将元数据管理工具作为其数据管理策略的一部分，请尽快对此进行研究。

#### 数据保管人

如第 2 章所述，数据所有权是一个情绪化的话题。在我们的技术环境中，我们更倾向于使用*数据保管人*这个称谓，因为它更能体现个人在保护数据资产方面的角色。无论称谓如何，数据保管人的职责是维护数据所处的安全环境。数据管理员的职责是管理数据本身，而非环境。带着这个区别，并认识到我们关注的重点是 Snowflake，我们将聚焦于数据保管人的方面，而非数据管理员。

我们的组织在日益严格的监管环境中运营。我们花费大量时间来应对法规和治理，保护我们的技术基础设施免受意外、不期望或不恰当的变更影响。我们需要找到方法来降低开发中的固有风险，这些风险可能导致交付出现问题。

虽然对数据保管人角色的完整讨论超出了本书的范围，但降低风险的一种方法是采用基于模式的交付方式，利用低代码框架来生成 Snowflake 对象。让我们首先概述一下低代码环境，如图 12-1 所示。

![](img/521073_1_En_12_Fig1_HTML.jpg)

一个用于生成构造对象的流程图。CSV 指向构造器数据。构造器在其左侧，带有一个双向箭头，它指向构造对象。

**图 12-1** 代码生成概览

从左到右阅读图 12-1，我们创建一个包含数据管道元数据的逗号分隔变量（CSV）文件。CSV 文件被加载到一个表中。一个存储过程引用此元数据；然后生成一组构造对象用于部署。

构造器可以扩展到我们的持续集成管道中，并根据需要自动部署构造的对象。一旦我们拥有了构造器，可能性就（几乎）是无限的。随着 Snowflake 能力的扩展，它还可能包括历史化、验证、丰富、数据脱敏、对象标记、角色创建、自动化以及其他交付物。我们所需要的只是想象未来并进行工程实现的创造力。

将注意力转向实现，我们通常会从一个专门用于生成模式的新角色、数据库和 schema 开始。请原谅由于篇幅限制没有提供设置脚本，让我们重用前面章节中的测试数据库。

可以想见，我们设置好我们的上下文。

```
USE ROLE      sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
```

为 CSV 文件创建一个文件格式。

```
CREATE OR REPLACE FILE FORMAT TEST.public.test_csv_format
TYPE                = CSV
FIELD_DELIMITER     = ','
SKIP_HEADER         = 1
NULL_IF             = ( 'NULL', 'null' )
EMPTY_FIELD_AS_NULL = TRUE
SKIP_BLANK_LINES    = TRUE;
SHOW file formats;
```

并创建一个名为 "constructor" 的表来保存 CSV 文件的内容，请注意我对其中一些已解释的属性做了双重用途。

```
CREATE OR REPLACE TABLE constructor
(
dataset               VARCHAR(255),
position              NUMBER,
label                 VARCHAR(255),
source_attribute      VARCHAR(255),
source_datatype       VARCHAR(255),
source_precision      VARCHAR(255),
target_attribute      VARCHAR(255),
target_datatype       VARCHAR(255),
target_precision      VARCHAR(255)
);
```

假设我们想要实现一个数据管道来摄取数据，并使用缓慢变化维度类型 2（SCD2）模式为名为 EMPLOYEE 的数据源进行历史化。

编辑一个 CSV 文件，使其包含如图 12-2 所示的数据。这些数据也可以在 `ch12_constructor.csv` 文件中找到。

![](img/521073_1_En_12_Fig2_HTML.jpg)



一个包含 11 行 9 列的表，列标题依次是：`Dataset`、`position`、`label`、`source attribute`、`source data type`、`source precision`、`target attribute`、`target data type`、`target precision`。

**图 12-2** 示例 CSV 文件内容

导航至 `Databases ➤ Test`，点击标记为 `CONSTRUCTOR` 的行的空白区域，然后点击 **Load Data**。保持仓库设置为 `COMPUTE_WH`，点击 **Next**，然后选择 **Select Files**。在文件资源管理器中，导航到 `ch12_constructor.csv` 所在的目录，选择该文件，然后点击 **Open**。返回 **Load Data** 对话框并点击 **Next**。选择 `TEST_CSV_FORMAT` 文件格式，然后点击 **Load**。此时应显示一个对话框，如图 12-3 所示。点击 **OK**。

![](img/521073_1_En_12_Fig3_HTML.jpg)

结果截图。顶部文本显示“load results”，下方是一个包含 4 列 1 行的表格，列标题依次为：`load`、`file`、`rows parsed`、`rows loaded`。底部是一个 **OK** 按钮。

**图 12-3** 加载结果

返回工作表，我们应该发现标头记录已被移除。

```sql
SELECT * FROM constructor ORDER BY position ASC;
```

此语句体现了构造函数存储过程中内置的一条“规则”：始终按 `position` 排序，且该字段在数据集中必须唯一。若不执行此规则，将导致代码执行失败。

数据加载完成后，我们来创建存储过程 `sp_constructor`，并利用已加载到 `constructor` 表中的数据。在本示例中，我保留了内联调试功能，以便调用时返回生成的 SQL 语句。再次为移除空白字符致歉。

```javascript
CREATE OR REPLACE PROCEDURE sp_construct( P_DATASET         STRING,
P_AUTODEPLOY      STRING ) RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt           = "";
var stmt               = "";
var recset             = "";
var result             = "";
var stg_table_name     = "";
var stg_column_name    = "";
var strm_table_name    = "";
var seq_stg_table_name = "";
var stg_pk_column_name = "";
var stg_at_column_name = "";
var stg_dt_column_name = "";
var debug_string       = '';
sql_stmt  = "SELECT LOWER ( source_attribute ),\n";
sql_stmt += "       LOWER ( source_datatype  ),\n";
sql_stmt += "       label\n";
sql_stmt += "FROM   constructor\n";
sql_stmt += "WHERE  label IN ( 'STAGING_TABLE' )\n";
sql_stmt += "AND    dataset = :1;\n\n";
debug_string += sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt, binds:[P_DATASET] });
try
{
recset = stmt.execute();
while(recset.next())
{
if( recset.getColumnValue(3) == "STAGING_TABLE")
{
stg_table_name     = recset.getColumnValue(2) + "." + recset.getColumnValue(1);
strm_table_name    = recset.getColumnValue(2) + "." + "strm_" + recset.getColumnValue(1);
seq_stg_table_name = recset.getColumnValue(2) + "." + "seq_"  + recset.getColumnValue(1) + "_id";
}
}
}
catch { result = sql_stmt; }
sql_stmt  = "SELECT LOWER ( source_attribute ),\n";
sql_stmt += "       LOWER ( source_datatype  ),\n";
sql_stmt += "       LOWER ( source_precision ),\n";
sql_stmt += "       LOWER ( target_attribute ),\n";
sql_stmt += "       LOWER ( target_datatype  ),\n";
sql_stmt += "       LOWER ( target_precision ),\n";
sql_stmt += "       label\n";
sql_stmt += "FROM   constructor\n";
sql_stmt += "WHERE  dataset = :1\n";
sql_stmt += "AND    label IN ( 'PRIMARY_KEY', 'ATTRIBUTE', 'DATE_MASTER_KEY' )\n"
sql_stmt += "ORDER BY TO_NUMBER ( position ) ASC;\n\n";
debug_string += sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt, binds:[P_DATASET] });
try
{
recset = stmt.execute();
while(recset.next())
{
stg_column_name += recset.getColumnValue(1) + " " + recset.getColumnValue(2) + "(" + recset.getColumnValue(3) + "),\n"
if( recset.getColumnValue(7) == "PRIMARY_KEY")
{
stg_pk_column_name += recset.getColumnValue(1) + ",\n"
}
else if( recset.getColumnValue(7) == "ATTRIBUTE")
{
stg_at_column_name += recset.getColumnValue(1) + ",\n"
}
else if( recset.getColumnValue(7) == "DATE_MASTER_KEY")
{
stg_dt_column_name += recset.getColumnValue(1)
}
}
}
catch { result = sql_stmt; }
stg_column_name = stg_column_name.substring(0, stg_column_name.length -2)
sql_stmt  = "CREATE OR REPLACE SEQUENCE " + seq_stg_table_name + " START = 1 INCREMENT = 1;\n\n";
debug_string += sql_stmt;
if( P_AUTODEPLOY == "TRUE" )
{
try
{
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
recset = stmt.execute();
}
catch { result = sql_stmt; }
}
sql_stmt  = "CREATE OR REPLACE TABLE " + stg_table_name + "\n";
sql_stmt += "(\n"
sql_stmt += stg_column_name + "\n"
sql_stmt += ")\n";
sql_stmt += "COPY GRANTS;\n\n";
debug_string += sql_stmt;
if( P_AUTODEPLOY == "TRUE" )
{
try
{
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
recset = stmt.execute();
}
catch { result = sql_stmt; }
}
sql_stmt  = "CREATE OR REPLACE STREAM " + strm_table_name + " ON TABLE " + stg_table_name + ";\n\n";
debug_string += sql_stmt;
if( P_AUTODEPLOY == "TRUE" )
{
try
{
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
recset = stmt.execute();
}
catch { result = sql_stmt; }
}
return debug_string;
//   return result;
$$;
```

第一个参数对应于刚刚加载到 `constructor` 表中的数据集。第二个参数 `FALSE` 阻止生成的代码自动部署。

```sql
CALL sp_construct ( 'EMPLOYEE',
'FALSE' );
```

在下一个示例中，我们会自动部署生成的代码。请注意，您的组织可能不允许自动代码生成和部署。此示例旨在说明“可能性边界”。

```sql
CALL sp_construct ( 'EMPLOYEE',
'TRUE' );
```

现在验证对象是否已成功生成。

```sql
SELECT seq_stg_employee_id.NEXTVAL;
SELECT * FROM strm_stg_employee ;
```

此示例展示了如何实现代码生成。只要遵循几条基本规则，即可轻松扩展该代码。更深入的扩展能力留待您进一步探索。



#### 数据隐私

尽管数据隐私并非数据管理的组成部分，但作为一个相关主题以及对象标记的潜在使用者，我相信你会原谅我的离题。我认为将其纳入讨论非常重要，因为数据隐私问题十分复杂。每个司法管辖区通常都有自己的法规，这使得在有限的篇幅内对数据隐私进行全面论述变得不可能。由于法规会随时间变化，我们将聚焦于不局限于特定司法管辖区的通用原则。

我们每个人都有责任保护我们所访问的个人数据，这不仅仅是在 Snowflake 中，任何时候我们将数据移动到自己的桌面或私有及公共领域的任何其他地方时都应如此。预防胜于治疗。预见隐私挑战、实施有效的控制措施以及借助工具辅助后续数据发现，是减少调查时所耗时间和精力的宝贵技巧。

我们必须假设隐私是我们的默认立场，以此来保护我们的数据。Snowflake 已经提供了 `RBAC`、`RLS` 等技术，以确保隐私被嵌入并集成到我们的系统设计中。与保护数据相辅相成的另一个原则是，仅在必要的时间内保留数据，这意味着我们必须实施数据保留策略。并非每个数据项都会永久存在，在许多场景下，数据必须从我们的系统中安全地移除。在整个数据生命周期中，我们都必须尊重用户隐私，维持强有力的控制，并履行我们的监管责任。

为了履行我们的监管义务，需要针对特定司法管辖区制定数据隐私政策，并根据该政策开发流程，再从每个流程衍生出具体的程序。每个程序都是一系列独立的步骤，这些步骤可以是自动化的、手动的，有时则是两者的结合。

大多数组织都有一个团队或指定的个人负责数据隐私。通常，所有计划中的系统间数据移动都需要进行数据隐私评估，已有的数据集也需要确保符合政策。第 9 章解释了如何实现对象标记。我建议每个 Snowflake 系统的变更也应包含对象标记提案。对于现有的数据集，应审查已实施的对象标记，以确保一致性和合规性，并注意保持唯一性的要求。通过实施适当的对象标记，我们赋予业务利益相关者通过搜索特定标签来识别对象和属性的能力，实际上就是一种无需了解每个数据库、模式及属性的元数据搜索。

为完整起见，我们的数据隐私对象标记可以存在于元数据管理工具中，在该工具中可以对对象标签进行声明、管理和集中维护，然后分发到我们组织内的所有系统，而不仅仅是 Snowflake。我们也可以选择从元数据管理工具向 Snowflake 提供对象标记数据源。接下来，我们将使用示例代码中的数据隐私标签来讨论这一点。

#### 对象标记自动化

第 9 章解释了如何实现对象标记。现在，我们将在对象标记演示的基础上进一步扩展，同时为我们后续对数据分类的探讨做好准备。

根据我们处理数据管理的方法，我们的组织可能会使用元数据管理工具，通过它来部署标签以对数据进行分类。我们也可能会定期将数据上传到各种存储库（包括 Snowflake），以便从集中维护的位置进行部署。抛开第 9 章中讨论的标签唯一性要求不谈，并假设标签已载入到一个表中，让我们来探讨一种自动化部署标签的方法。

##### 设置测试数据

本节将设置我们的执行上下文，然后分两部分创建支持我们测试用例的对象。首先，我们创建一个示例目标员工表，并对其应用标签。接着，我们创建一个简单的元数据模型用于声明对象标签。

以下内容设置我们的上下文。

```sql
USE ROLE sysadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
```

创建一个表以应用标签，注意其中创建了一些供后续使用的属性。

```sql
CREATE OR REPLACE TABLE employee
(
preferred_name            VARCHAR(255),
surname_preferred         VARCHAR(255),
forename_preferred        VARCHAR(255),
gender                    VARCHAR(255),
national_insurance_number VARCHAR(255),
social_security_number    VARCHAR(255),
postcode                  VARCHAR(255),
zip_code                  VARCHAR(255),
salary                    NUMBER
);
```

让我们创建一个数据模型来包含我们的标签及其与模式对象的关系，如图 12-4 所示，并将其反规范化到 `v_tag_object` 本身中，并由 `v_tags` 包装以便后续使用。

![示例对象标记元数据模型](img/521073_1_En_12_Fig4_HTML.jpg)

**图 12-4** 示例对象标记元数据模型

现在从标签表和序列开始创建标签元数据模型。

```sql
CREATE OR REPLACE TABLE tag
(
tag_id  NUMBER PRIMARY KEY NOT NULL,
name    VARCHAR(255)       NOT NULL,
comment VARCHAR(2000)
);
CREATE OR REPLACE SEQUENCE seq_tag_id START WITH 10000;
```

创建示例标签。

```sql
INSERT INTO tag ( tag_id, name, comment ) VALUES
(seq_tag_id.NEXTVAL, 'PII',          '个人身份信息'),
(seq_tag_id.NEXTVAL, 'PII_S_Name',   '个人身份信息 -> 敏感 -> 姓名'),
(seq_tag_id.NEXTVAL, 'PII_N_Gender', '个人身份信息 -> 非敏感 -> 性别');
```

现在创建一个保存目标对象信息的表。

```sql
CREATE OR REPLACE TABLE object
(
object_id       NUMBER PRIMARY KEY NOT NULL,
database        VARCHAR(255)       NOT NULL,
schema          VARCHAR(255)       NOT NULL,
name            VARCHAR(255)       NOT NULL,
attribute       VARCHAR(255)
);
CREATE OR REPLACE SEQUENCE seq_object_id START WITH 10000;
```

并使用我们的目标信息填充数据。

```sql
INSERT INTO object ( object_id, database, schema, name, attribute ) VALUES
(seq_object_id.NEXTVAL, 'TEST', 'public', 'employee',  NULL),
(seq_object_id.NEXTVAL, 'TEST', 'public', 'employee',  'preferred_name'),
(seq_object_id.NEXTVAL, 'TEST', 'public', 'employee',  'surname_preferred'),
(seq_object_id.NEXTVAL, 'TEST', 'public', 'employee',  'forename_preferred'),
(seq_object_id.NEXTVAL, 'TEST', 'public', 'employee',  'gender');
CREATE OR REPLACE TABLE tag_object
(
tag_object_id NUMBER    NOT NULL,
tag_id        NUMBER    NOT NULL REFERENCES tag    (tag_id),
object_id     NUMBER    NOT NULL REFERENCES object (object_id) -- 外键
);
CREATE OR REPLACE SEQUENCE seq_tag_object_id START WITH 10000;
```

填充交叉表，将标签映射到目标对象及其某些属性。


```sql
INSERT INTO tag_object ( tag_object_id, tag_id, object_id )
WITH
c AS (SELECT tag_id FROM tag WHERE name = 'PII'),
o AS (SELECT object_id FROM object WHERE database = 'TEST' AND schema = 'public' AND name = 'employee' AND attribute IS NULL)
SELECT seq_tag_object_id.NEXTVAL, c.tag_id, o.object_id
FROM   c, o;
INSERT INTO tag_object ( tag_object_id, tag_id, object_id )
WITH
c AS (SELECT tag_id FROM tag WHERE name = 'PII_S_Name'),
o AS (SELECT object_id FROM object WHERE database = 'TEST' AND schema = 'public' AND name = 'employee' AND attribute = 'preferred_name')
SELECT seq_tag_object_id.NEXTVAL, c.tag_id, o.object_id
FROM   c, o;
INSERT INTO tag_object ( tag_object_id, tag_id, object_id )
WITH
c AS (SELECT tag_id FROM tag WHERE name = 'PII_S_Name'),
o AS (SELECT object_id FROM object WHERE database = 'TEST' AND schema = 'public' AND name = 'employee' AND attribute = 'surname_preferred')
SELECT seq_tag_object_id.NEXTVAL, c.tag_id, o.object_id
FROM   c, o;
INSERT INTO tag_object ( tag_object_id, tag_id, object_id )
WITH
c AS (SELECT tag_id FROM tag WHERE name = 'PII_S_Name'),
o AS (SELECT object_id FROM object WHERE database = 'TEST' AND schema = 'public' AND name = 'employee' AND attribute = 'forename_preferred')
SELECT seq_tag_object_id.NEXTVAL, c.tag_id, o.object_id
FROM   c, o;
INSERT INTO tag_object ( tag_object_id, tag_id, object_id )
WITH
c AS (SELECT tag_id FROM tag WHERE name = 'PII_N_Gender'),
o AS (SELECT object_id FROM object WHERE database = 'TEST' AND schema = 'public' AND name = 'employee' AND attribute = 'gender')
SELECT seq_tag_object_id.NEXTVAL, c.tag_id, o.object_id
FROM   c, o;
```

并创建一个视图来反规范化模型，注意此视图可能被由元数据管理工具提供的表所替代。

```sql
CREATE OR REPLACE VIEW v_tag_object
AS
SELECT cto.tag_object_id,
ct.tag_id,
o.object_id,
ct.name        AS tag_name,
ct.comment     AS tag_comment,
o.database,
o.schema,
o.name         AS object_name,
o.attribute
FROM   tag_object     cto,
tag            ct,
object         o
WHERE  cto.tag_id     = ct.tag_id
AND    cto.object_id  = o.object_id;
```

使用上述视图，我们现在创建一个辅助视图，用于动态生成 SQL 语句。我们将此视图封装在一个存储过程中。

```sql
CREATE OR REPLACE VIEW v_tags COPY GRANTS
AS
SELECT 'CREATE OR REPLACE TAG '||tag_name||' COMMENT = '''||tag_comment||''';' AS create_tag_stmt,
CASE
WHEN attribute IS NULL THEN
'ALTER TABLE '||database||'.'||schema||'.'||object_name||' SET TAG '||tag_name||' = '''||tag_comment||''';'
ELSE
'ALTER TABLE '||database||'.'||schema||'.'||object_name||' MODIFY COLUMN '||attribute||' SET TAG '||tag_name||' = '''||tag_comment||''';'
END AS apply_tag_stmt,
tag_name,
tag_comment,
database,
schema,
object_name,
attribute
FROM   v_tag_object;
```

现在检查视图的结果。

```sql
SELECT * FROM v_tags;
```

##### 应用标签

请恕我删除了空格以节省页面篇幅，我们接下来的 `sp_apply_object_tag` 存储过程利用 `v_tags` 视图来生成并应用标签。我保留了 `debug_string` 作为返回值，以便于您测试时了解内部工作机制。请注意，此代码仅供说明之用，每次运行时都会覆盖标签，仅表示视图 `v_tags` 的内容。在实际应用中，您可能需要重构此代码。

```javascript
CREATE OR REPLACE PROCEDURE sp_apply_object_tag() RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt        = "";
var stmt            = "";
var create_tag_stmt = "";
var apply_tag_stmt  = "";
var result          = "";
var retval          = "";
var debug_string    = "";
sql_stmt  = "SELECT DISTINCT create_tag_stmt\n"
sql_stmt += "FROM   v_tags\n"
sql_stmt += "ORDER BY create_tag_stmt ASC;\n\n"
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
debug_string += sql_stmt;
try
{
result = stmt.execute();
while(result.next())
{
create_tag_stmt = result.getColumnValue(1);
stmt = snowflake.createStatement ({ sqlText:create_tag_stmt });
debug_string += create_tag_stmt + "\n";
try
{
retval = stmt.execute();
retval = "Success";
}
catch (err) { retval = create_tag_stmt + "\nCode: " + err.code + "\nState: " + err.state + "\nMessage: " + err.message + "\nStack Trace: " + err.stackTraceTxt }
}
}
catch (err) { retval = sql_stmt + "Code: " + err.code + "\nState: " + err.state + "\nMessage: " + err.message + "\nStack Trace: " + err.stackTraceTxt }
sql_stmt  = "\nSELECT apply_tag_stmt\n"
sql_stmt += "FROM   v_tags\n"
sql_stmt += "ORDER BY create_tag_stmt ASC;\n\n"
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
debug_string += sql_stmt;
try
{
result = stmt.execute();
while(result.next())
{
apply_tag_stmt = result.getColumnValue(1);
stmt = snowflake.createStatement ({ sqlText:apply_tag_stmt });
debug_string += apply_tag_stmt + "\n";
try
{
retval = stmt.execute();
retval = "Success";
}
catch (err) { retval = apply_tag_stmt + "\nCode: " + err.code + "\nState: " + err.state + "\nMessage: " + err.message + "\nStack Trace: " + err.stackTraceTxt }
retval = "Success";
}
}
catch (err) { retval = sql_stmt + "Code: " + err.code + "\nState: " + err.state + "\nMessage: " + err.message + "\nStack Trace: " + err.stackTraceTxt }
return debug_string;
//   return retval;
$$;
```

现在我们调用 `sp_apply_object_tag`。

```sql
CALL sp_apply_object_tag();
```

##### 检查标签使用情况

Snowflake 提供了几种识别标签使用情况的方法，以下 SQL 语句会返回标签注释。虽然这些命令能提供信息，但作用有限，因为必须明确声明标签、对象/属性以及对象类型。

```sql
SELECT system$get_tag('PII', 'employee', 'TABLE');
SELECT system$get_tag('PII_N_GENDER', 'employee.gender', 'COLUMN');
```

以下 SQL 语句则更为实用。

```sql
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'employee', 'TABLE' ));
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'employee', 'TABLE' ))
WHERE  tag_name IN ( 'PII', 'PII_N_GENDER' );
```

我们还可以查询 Snowflake 的账户使用存储（注意数据延迟可能长达 2 小时）。

```sql
USE ROLE accountadmin;
SELECT *
FROM   snowflake.account_usage.tags
WHERE  deleted IS NULL
ORDER BY tag_name;
```

并将角色重置为 `sysadmin`。

```sql
USE ROLE sysadmin;
```

文档位于 [`https://docs.snowflake.com/en/user-guide/objecttagging.xhtml#step-4-track-the-tags`](https://docs.snowflake.com/en/user-guide/object-tagging.xhtml%2523step-4-track-the-tags)。

##### 自动化标签部署

在建立了对象标签模型的基础上，本节将演示如何使用流（Stream）和任务（Task）来自动部署对象标签。

创建一个流来捕获标签分配给对象和属性的变化。

```sql
CREATE OR REPLACE STREAM strm_tag_object ON TABLE tag_object;
```

创建一个任务，当源数据发生变化时自动应用标签。

```sql
CREATE OR REPLACE TASK task_apply_object_tag
WAREHOUSE = COMPUTE_WH
SCHEDULE  = '1 minute'
WHEN system$stream_has_data ( 'strm_tag_object' )
AS
CALL sp_apply_object_tag();
```

启动任务。

```sql
ALTER TASK task_apply_object_tag RESUME;
```

##### 监控和暂停任务

部署并启动了任务后，在暂停任务以节省积分之前，我们必须检查任务是否正确执行。以下命令说明了如何执行此操作。

```sql
SELECT timestampdiff ( second, current_timestamp, scheduled_time ) as next_run,
scheduled_time,
current_timestamp,
name,
state
FROM   TABLE ( information_schema.task_history())
WHERE  state = 'SCHEDULED'
ORDER BY completed_time DESC;
```

测试完成后，暂停任务。

```sql
ALTER TASK task_apply_object_tag SUSPEND;
```

接下来，我们将继续进行数据分类，并重用本节中定义的对象；因此，清理工作将在稍后展示。
```


### 数据分类

数据分类是 Snowflake 提供的一项新兴功能，目前处于公开预览阶段。与对象标记（Object Tagging）根据用户定义的标签对对象和属性进行分类不同，数据分类解决了根据属性的实际数据内容进行分类的挑战。

### 概述

图 12-5 提供了数据分类的概述，展示了 Snowflake 提供的类别（Categories）和语义（Semantics）、我们的目标应用表以及最终生成分类结果的 JSON 输出之间的交互关系。

![](img/521073_1_En_12_Fig5_HTML.jpg)

数据分类交互关系示意图。应用表位于右侧。位于左侧的语义和类别构成了 Snowflake 核心，它们导向 SQL，再进一步导向顶部的 JSON。

**图 12-5** 数据分类示意图

在撰写本文时，类别和语义的范围仍然相当有限，但足以展示扩展能力的雄心。标签映射文档位于 [`https://docs.snowflake.com/en/user-guide/governance-classify-sql.xhtml#tag-mappings`](https://docs.snowflake.com/en/user-guide/governance-classify-sql.xhtml%2523tag-mappings)。我们将探讨其边界并提示未来的功能，但不会涵盖数据分类的方方面面。为求完整，相关文档位于 [`https://docs.snowflake.com/en/user-guide/governance-classify.xhtml#data-classification`](https://docs.snowflake.com/en/user-guide/governance-classify.xhtml%2523data-classification)。

#### 识别数据分类

我们假设本章前几节开发的代码已经部署，因为后续示例将依赖于这些对象。

我们首先通过编程方式识别账户和数据分类模式（`snowflake.core`）中由 Snowflake 提供的标签类别及其注释。

```
USE ROLE   accountadmin;
USE SCHEMA snowflake.core;
SHOW tags IN ACCOUNT;
SHOW tags IN SCHEMA snowflake.core;
```

请注意，对于这两个 `SHOW` 命令，其所有者（Owner）均为 NULL，并将 `SHOW` 命令的结果集转换为 SQL 查询。

```
SELECT "name", "comment" FROM TABLE ( RESULT_SCAN ( last_query_id()));
```

没有现成的方法可以直接获取标签类别及其关联值的列表。但经过进一步思考，实现这一功能将有助于在 Snowflake 和我们的元数据管理工具之间建立双向数据流。

注意，数据分类作用于真实数据而非标签，我们将重用之前定义的 `employee` 表来验证这一论断。

```
USE ROLE sysadmin;
USE DATABASE TEST;
```

证明数据分类作用于数据而非现有标签，并确保针对 `employee` 表和属性已创建相应标签。

```
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'employee', 'TABLE' ));
```

假设前面的查询返回了标签，但 `employee` 表中没有数据，那么我们的下一条 SQL 语句将返回一个空的 JSON 文档。

```
SELECT extract_semantic_categories( 'TEST.public.employee' );
```

在 `employee` 表中创建两条测试记录。

```
INSERT INTO employee ( preferred_name, surname_preferred, forename_preferred, gender, national_insurance_number, social_security_number, postcode, zip_code, salary ) VALUES
('John Doe', 'Doe', 'John', 'Male', 'FA123456Z', '123-45-6789', 'DN13 7ZZ', 99950, 100000 ),
('Jane Doe', 'Doe', 'Jane', 'Female', 'XS123456Y', '234-56-7890', 'YP22 9HG', 99949, 120000 );
```

检查员工记录。

```
SELECT * FROM employee;
```

现在使用提供的函数 `extract_semantic_categories`，利用 Snowflake 提供的类别和语义自动检查我们的员工数据。

```
SELECT extract_semantic_categories( 'TEST.public.employee' );
```

我们的测试数据是特意设置的，旨在探究撰写本文时已知的数据分类边界；因此，返回的 JSON 文档中存在预期的空白项以节省篇幅。以下 JSON 文档已进行编辑，移除了冗余或重复的部分。

```
{
"EMPLOYEE_ID": {
"extra_info": {
"alternates": [],
"probability": "0.80"
},
"privacy_category": "QUASI_IDENTIFIER",
"semantic_category": "US_POSTAL_CODE"
},
"FORENAME_PREFERRED": {
"extra_info": {
"alternates": [],
"probability": "0.99"
},
"privacy_category": "IDENTIFIER",
"semantic_category": "NAME"
},
"GENDER": {
"extra_info": {
"alternates": [],
"probability": "1.00"
},
"privacy_category": "QUASI_IDENTIFIER",
"semantic_category": "GENDER"
},
"NATIONAL_INSURANCE_NUMBER": {
"extra_info": {
"alternates": []
}
},
...
"SALARY": {
"extra_info": {
"alternates": [],
"probability": "1.00"
},
"privacy_category": "SENSITIVE",
"semantic_category": "SALARY"
},
"SOCIAL_SECURITY_NUMBER": {
"extra_info": {
"alternates": [],
"probability": "1.00"
},
"privacy_category": "IDENTIFIER",
"semantic_category": "US_SSN"
},
...
"ZIP_CODE": {
"extra_info": {
"alternates": [
{
"privacy_category": "QUASI_IDENTIFIER",
"probability": "0.80",
"semantic_category": "US_POSTAL_CODE"
}
]
}
}
}
```

上述 JSON 展示了所有三种隐私类别——标识符（IDENTIFIER）、准标识符（QUASI_IDENTIFIER）和敏感信息（SENSITIVE）——及其关联的语义类别。`probability` 属性表示每次推导的置信度因子。从结果中我们可以推断，当存在一个或多个选项时，会提供备选方案。我们还注意到，英国特定的 `national_insurance_number` 未被识别；而名义上与之相似的美国 `social_security_number` 则被识别了。值得关注的是，`employee_id` 被错误地识别为类型为 `us_postal_code` 的准标识符（QUASI_IDENTIFIER）；请注意其指定概率为 80%。


好的，作为一名高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


### 展平数据分类

现在您已经理解了返回的 JSON 文档，让我们将结果集转换为更有用的形式。

```
SELECT f.key,
f.value:"privacy_category"::VARCHAR              AS privacy_category,
f.value:"semantic_category"::VARCHAR             AS semantic_category,
f.value:"extra_info":"probability"::NUMBER(10,2) AS probability
FROM   TABLE(FLATTEN(extract_semantic_categories('TEST.public.employee')::VARIANT)) AS f
WHERE  privacy_category IS NOT NULL
ORDER BY privacy_category, semantic_category, probability;
```

**提示：** 如果您在导航 JSON 时遇到困难，可以添加 `f.*` 来显示所有可用的属性。

图 12-6 标识了上述查询中的数据分类。

![](img/521073_1_En_12_Fig6_HTML.jpg)

一张数据分类的截图。顶部的导航栏突出显示了“结果”。其下方是一个搜索框，右侧有下载和复制按钮。主屏幕包含一个 5 列 6 行的表格。列标题如下：行、键、隐私类别、语义类别、概率。

**图 12-6** – Snowflake 派生的数据分类

我们可能会考虑直接将数据插入到标记了 `deploy_flag` 的表中，这将在后面讨论。

```
CREATE OR REPLACE TABLE found_data_classifiers COPY GRANTS
(
path_to_object    VARCHAR(2000) NOT NULL,
attribute         VARCHAR(2000) NOT NULL,
privacy_category  VARCHAR(2000) NOT NULL,
semantic_category VARCHAR(2000) NOT NULL,
probability       NUMBER        NOT NULL,
deploy_flag       VARCHAR(1)    DEFAULT 'N' NOT NULL,
last_updated      TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
```

现在插入记录。

```
INSERT INTO found_data_classifiers
SELECT 'TEST.public.employee'                           AS path_to_object,
f.key                                            AS attribute,
f.value:"privacy_category"::VARCHAR              AS privacy_category,
f.value:"semantic_category"::VARCHAR             AS semantic_category,
f.value:"extra_info":"probability"::NUMBER(10,2) AS probability,
'N'                                              AS deploy_flag,
current_timestamp()::TIMESTAMP_NTZ               AS last_updated
FROM   TABLE(FLATTEN(extract_semantic_categories('TEST.public.employee')::VARIANT)) AS f
WHERE  privacy_category IS NOT NULL;
```

验证记录是否存在。

```
SELECT * FROM found_data_classifiers;
```

但有一个问题。虽然有一个模板查询可以标识分类，但目标表是硬编码的。由于我们的 Snowflake 应用程序可能拥有数万个对象，我们需要更复杂的方法。

#### 半自动化数据分类

下一步是通过实现一个存储过程来按需分析每个模式，从而实现数据分类的半自动化。

```
CREATE OR REPLACE PROCEDURE sp_classify_schema( P_DATABASE  STRING,
P_SCHEMA    STRING ) RETURNS STRING
LANGUAGE javascript
EXECUTE AS CALLER
AS
$$
var sql_stmt           = "";
var stmt               = "";
var outer_recset       = "";
var inner_recset       = "";
var result             = "";
var debug_string       = '';
sql_stmt  = "SELECT LOWER ( table_catalog )||'.'||\n";
sql_stmt += "       LOWER ( table_schema  )||'.'||\n";
sql_stmt += "       LOWER ( table_name    )\n";
sql_stmt += "FROM   information_schema.tables\n";
sql_stmt += "WHERE  table_catalog = UPPER ( :1 )\n"
sql_stmt += "AND    table_schema  = UPPER ( :2 )\n"
sql_stmt += "AND    table_type    IN ( 'BASE TABLE', 'MATERIALIZED VIEW' )\n"
sql_stmt += "AND    table_owner IS NOT NULL;\n\n";
debug_string += sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt, binds:[P_DATABASE, P_SCHEMA] });
try
{
outer_recset = stmt.execute();
while(outer_recset.next())
{
sql_stmt  = `INSERT INTO found_data_classifiers\n`
sql_stmt += `SELECT '` + outer_recset.getColumnValue(1) + `'         AS path_to_object,\n`
sql_stmt += `       f.key                                            AS attribute,\n`
sql_stmt += `       f.value:"privacy_category"::VARCHAR              AS privacy_category,\n`,
sql_stmt += `       f.value:"semantic_category"::VARCHAR             AS semantic_category,\n`,
sql_stmt += `       f.value:"extra_info":"probability"::NUMBER(10,2) AS probability,\n`
sql_stmt += `       'N'                                              AS deploy_flag,\n`
sql_stmt += `       current_timestamp()::TIMESTAMP_NTZ               AS last_updated\n`
sql_stmt += `FROM   TABLE(FLATTEN(extract_semantic_categories('` + outer_recset.getColumnValue(1) + `')::VARIANT)) AS f\n`
sql_stmt += `WHERE  privacy_category IS NOT NULL;\n\n`
debug_string += sql_stmt;
stmt = snowflake.createStatement ({ sqlText:sql_stmt });
try
{
inner_recset = stmt.execute();
}
catch { result = sql_stmt; }
}
}
catch { result = sql_stmt; }
return debug_string;
//   return result;
$$;
```

删除先前运行产生的现有数据。

```
TRUNCATE TABLE found_data_classifiers;
```

调用我们新的存储过程，请注意此操作可能需要几分钟时间才能完成，其输出是用于调试的 SQL 语句。

```
CALL sp_classify_schema ( 'TEST',
'PUBLIC' );
```

当存储过程完成后，检查输出记录，注意由于 Snowflake 内部数据分类代码尝试将主键和外键与已声明的标签进行匹配，可能会出现一些误报。您的结果可能会因 `TEST.public` 模式中的表而异。

```
SELECT * FROM found_data_classifiers;
```

此输出为创建对象标签提供了一个起点。虽然并不完美，但我们期望 Snowflake 的数据分类功能会随着时间的推移而得到增强。

#### 应用数据分类

Snowflake 提供了将已识别的数据分类器自动应用于我们的数据的方法，相关文档位于 [`https://docs.snowflake.com/en/sql-reference/stored-procedures/associate_semantic_category_tags.xhtml#associate-semanticcategory-tags`](https://docs.snowflake.com/en/sql-reference/stored-procedures/associate_semantic_category_tags.xhtml%2523associate-semantic-category-tags)。

**注意：** 我建议不要直接实现自动应用已识别的数据分类器，因为存在误报，该功能尚未成熟。

在自动应用数据分类之前，通过运行以下 SQL 来建立一个基线，并将结果导出到 CSV 文件。

```
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'employee', 'TABLE' ));
```

授予 `sysadmin` 角色使用 Snowflake 数据库的权限，然后切换回 `sysadmin` 角色。

```
USE ROLE securityadmin;
GRANT IMPORTED PRIVILEGES ON DATABASE snowflake TO ROLE sysadmin;
USE ROLE sysadmin;
```

以下 SQL 语句会自动将 Snowflake 数据分类器应用于我们的 `employee` 表，请注意这会产生误报。

```
CALL associate_semantic_category_tags
('TEST.public.employee',
extract_semantic_categories('TEST.public.employee'));
```

注意返回的值。

```
Applied tag semantic_category to 7 columns.
Applied tag privacy_category to 7 columns.
```

重新运行我们的基线查询，以提供应用前后的对比。

```
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'employee', 'TABLE' ));
```

图 12-7 以绿色显示原始结果集，蓝色显示新的数据分类器，红色显示误报。

![](img/521073_1_En_12_Fig7_HTML.jpg)

一个表格有 28 行和 10 列。列标题如下：标签数据库、标签模式、标签名称、标签值、级别、对象数据库、对象模式、对象名称、域、列名。前 14 行是原始结果，第 19 行和第 27 行是误报结果，其余行是数据分类器。

**图 12-7** – Snowflake 派生的数据分类



##### 转换为 JSON

目前，我们缺少在应用前审查并选择或拒绝标签的能力。公平地说，[`https://docs.snowflake.com/en/sql-reference/stored-procedures/associate_semantic_category_tags.xhtml#examples`](https://docs.snowflake.com/en/sql-reference/stored-procedures/associate_semantic_category_tags.xhtml%2523examples) 上的文档确实提供了建议。但实现语法晦涩难懂且基于命令行操作，而我们希望尽可能为业务同事简化操作。

因此，我建议采用一个更全面、更友好的方案，使用之前填充好的 `found_data_classifiers` 表。

```
SELECT * FROM found_data_classifiers;
```

利用此输出，我们可以识别误报情况，并将 `deploy_flag` 设置为 N，从而阻止对象标签的创建。我们还可以通过用户界面或 `SnowSQL` 命令行交互式地更新表内容。另一种方法是下载 `found_data_classifiers` 的内容，使用 Excel 进行处理，然后实施 CSV 文件导入模式，用新值覆盖 `found_data_classifiers` 中的数据。

在我们的示例中，我们使用 DML 来交互式地修改 `found_data_classifiers` 的内容。

```
UPDATE found_data_classifiers
SET    deploy_flag    = 'Y'
WHERE  path_to_object = 'test.public.employee'
AND    attribute     != 'EMPLOYEE_ID';
```

`associate_semantic_category_tags` 函数需要一个 `VARIANT` 类型的输入；因此，我们必须将 `found_data_classifiers` 的属性转换为 `VARIANT` 数据类型，以便函数使用和关联标识符。

可能有更简单的方法，但请记住，这同时也是一篇教程。让我们创建一个视图，演示如何手动将字符串转换为 JSON。

```
CREATE OR REPLACE VIEW v_found_data_classifiers AS
SELECT path_to_object,
'  "'||attribute||'": {'||
'    "extra_info": {'||
'      "alternates": [],'||
'      "probability": "'||probability||'"'||
'       },'||
'    "privacy_category": "'||privacy_category||'",'||
'    "semantic_category": "'||semantic_category||'"'||
'    },'                                              AS json_inner,
deploy_flag
FROM   found_data_classifiers;
```

现在进行聚合并转换为 JSON。

```
CREATE OR REPLACE VIEW v_found_data_classifiers_list AS
SELECT path_to_object,
LISTAGG ( json_inner )                                     AS json_list,
'{'||SUBSTR ( json_list, 1, LENGTH ( json_list ) -1 )||'}' AS json_source,
to_json(parse_json ( json_source ))::VARIANT               AS json_string,
deploy_flag
FROM   v_found_data_classifiers
GROUP BY path_to_object,
deploy_flag;
```

在测试和调试过程中，我使用了 [`https://jsonformatter.org`](https://jsonformatter.org) 来检查 JSON 格式是否正确。在尝试转换为 `VARIANT` 数据类型之前，我先从前面视图中的 `json_source` 属性复制并粘贴了 JSON 输出。

**注意**

在调试时，你可能需要注释掉将 `json_string` 转换为 `VARIANT` 的代码行。

为了辅助调试，以下查询可能会有所帮助。尝试将字符串转换为变体类型。

```
SELECT *
FROM   v_found_data_classifiers_list;
SELECT to_json(parse_json ( json_string ))
FROM   v_found_data_classifiers
WHERE  deploy_flag    = 'Y'
AND    path_to_object = 'test.public.employee';
```

##### 部署选定标签

现在我们可以部署这些标签，并排除那些会产生误报的标签。

```
CALL associate_semantic_category_tags
('TEST.public.employee',
(SELECT json_string
FROM   v_found_data_classifiers_list
WHERE  deploy_flag = 'Y'
AND    path_to_object = 'test.public.employee'));
```

注意应用标签的数量。

```
Applied tag semantic_category to 6 columns.
Applied tag privacy_category to 6 columns.
```

检查结果。

```
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'employee', 'TABLE' ));
```

### 数据血缘

数据血缘在 [`https://en.wikipedia.org/wiki/Data_lineage`](https://en.wikipedia.org/wiki/Data_lineage) 有清晰的描述。简而言之，数据血缘是一种机制，通过它我们可以追踪数据在其生命周期中流经我们系统的过程——从数据摄入到消费，以及其间每一个处理、转换或操作步骤。如果我们能够自动追踪每一个数据处理步骤，就可以实现几个有价值的业务目标。然而在现实中，追踪完整的数据血缘要复杂得多，并且由于各种原因（我们接下来会提到一些）是一个非常困难的目标。

从宏观层面来看，设想一个场景：数据在被销售之前，经历了购买、摄入、处理、清洗、转换和丰富。现在，将这个流程叠加到你组织中的每一个流程上，寻找使组织能够正常运行的通用系统和工具。一些自然的结果会是，识别出组织命脉（数据）高比例流经的通用系统，以及那些已经到达生命周期终点、需要升级或更换的关键技术。这种能力还能识别出对数据消费和收入产生关键影响的系统，并提供随时间变化的审计轨迹。我们可以考虑*数字孪生*如何帮助我们的组织映射系统交互、识别风险集中点和关键组件。一个有用的参考链接是 [`https://en.wikipedia.org/wiki/Digital_twin`](https://en.wikipedia.org/wiki/Digital_twin)。

从微观层面来看，Snowflake 系统开发是我们数据血缘中的一个组成部分。但我们所做的一切都必须与实现完整数据血缘的目标保持一致。外部工具可以帮助识别数据血缘，但通常无法处理动态 SQL（例如，封装在存储过程中的动态 SQL），也难以解释参数化代码。从数据摄入到消费，Snowflake 是我们数据生命周期中的一个组件。我们可能已经拥有一个被广泛接受的架构和多年积累的庞大代码库，它们运行良好，但并不最适合于暴露数据血缘。

我们能为促进 Snowflake 中的数据血缘做些什么呢？

接下来，依赖于前面章节中创建的对象，让我们探讨一下 Snowflake 提供的、通过已应用标签来识别对象的能力。我们的元数据管理工具可能提供了搜索功能，但众所周知，在实际使用中，目录和目标环境可能会失去同步。

根据我们之前的探究，你已经知道如何识别与对象关联的标签。

```
SELECT *
FROM   TABLE ( information_schema.tag_references_all_columns ( 'employee', 'TABLE' ));
```

但是，如果我们想按标签进行搜索呢？

幸运的是，Snowflake 提供了相应的方法。注意使用 `TABLE` 函数，因为使用 Snowflake 的 Account Usage 存储时会存在延迟，并且标签名称必须是大写。

```
SELECT *
FROM   TABLE ( snowflake.account_usage.tag_references_with_lineage ( 'TEST.PUBLIC.PII_S_NAME' ));
```

更多信息请参见 [`https://docs.snowflake.com/en/sql-reference/functions/tag_references_with_lineage.xhtml#tag-references-with-lineage`](https://docs.snowflake.com/en/sql-reference/functions/tag_references_with_lineage.xhtml%2523tag-references-with-lineage)。



### 数据消费

我们非技术背景的同事面临的最大挑战之一，就是识别其管理的数据集究竟被谁消费了。实际上，他们想知道谁能看到什么，更重要的是，如何阻止未授权用户的访问。作为技术人员，我们有责任揭开这层神秘的面纱，向经过适当授权的同事揭示数据集的处理方式。为了更好地理解业务背景，我们需要退一步，审视这个问题的根源。

要记住我们都在学习旅程中，每个人都处于从起步到充分认知和理解的时间线上的某个阶段。我们采用以业务为中心的视角，用简单的语言来解释这一挑战。组织中每个独立数据集的管理者都会应用保护措施，包括了解为何需要访问该数据集、谁将有权访问该数据集，以及该数据集的用途。

当数据管理者确信其保护措施已满足时，我们应被授予对其数据集的访问权限，但只能通过经批准的工具和接口，并且仅用于明确说明的目的。从数据管理者的角度来看，一旦数据离开其源系统，他们就失去了控制权。他们无法再强制执行保护措施，因为数据现在已位于由新管理者管辖的不同系统中。此外，如果需要对数据访问范围进行变更，原始数据管理者如何知情并被允许确保其保护措施得到满足？

您从第 5 章了解到，Snowflake 为源对象提供了强大、安全的基于角色的权限。作为技术平台负责人，我们有责任为每个源系统保持完全的数据隔离，直至数据消费点，这将在后续章节讨论。从技术角度来看，我们对自己高度隔离数据集的能力充满信心。此外，我们应尽一切努力，通过提出满足业务同事数据存储需求的技术解决方案，来告知、教育并赢得他们的支持。本质上，我们必须开展一场“赢得人心”的活动，同时允许业务同事表达他们的担忧并处理提出的任何问题。但这种方法只能部分解决“谁能看到什么”的核心问题，并将我们带回最初的问题。

列出可用的控制措施为我们阐述证据提供了一个起点，可能包括：确保 Snowflake 用户仅能通过 Active Directory（或同等工具）配置工具进行配置；RBAC 角色限制对特定数据集的访问；敏感角色分配受到监控，并自动触发警报；以及定期执行角色成员资格重新认证。所有这些控制措施都是事后性的。它们都是在变更应用之后才起作用，并不能主动防止对数据的意外访问。换句话说，当我们在 Snowflake 中实施变更时，就隐含地假设所有保护措施都已满足，并提供了相应的证据。

但如果不是这样呢？

最佳答案在于实施元数据管理工具，将角色的权限授予和向 AD 组的分配管理置于 Snowflake 之外。采用这种方法需要一个集中式团队，以确保每个数据管理者策略的一致应用、人员的连续性，以及用于部署变更的自动化工具。

### 总结

我们在本章开始时概述了数据管理，然后讨论了元数据的重要性以及不管理组织元数据的成本。

接着，我们探讨了数据管理者的角色，并展示了如何自动化地重复构建一种设计模式。我留给您去利用本书其他地方的示例，将其扩展为完备的数据管道。

数据隐私通常不是数据管理的一部分，但应该是对象标记的主要消费者，我们在本章中花了大量篇幅讨论这一点。

基于对象标记在外部元数据管理工具中维护的假设，我解释了如何实现自动化的对象标记流程，并提供了一个模板解决方案供进一步定制。

我们对数据分类的探索显示了从当前数据集的数据值中识别对象标记的潜力，并提供了一定程度的自动化。认识到数据分类是 Snowflake 一项新兴功能后，我们开发了工具来构建能力并弥补感知到的局限。

随后我们简要探讨了数据血缘，展示了如何使用标记来识别对象，最后讨论了如何在将变更部署到 Snowflake 之前，主动保护 Snowflake 中包含的数据集并防止意外访问。

讨论了数据管理之后，让我们看看另一个支柱：信息或数据建模。

# 数据建模

本章简要讨论数据建模，概述了第三范式 (3NF)、数据仓库建模（例如 Data Vault 2.0）以及维度建模技术。许多书籍提供了更适合深入钻研理论和实践的完整解释。相反，我提供了主要数据建模选项的概述，既能帮助识别，又能说明为何在数据生命周期的不同阶段更倾向于使用某些特定技术。

如果您熟悉数据建模，可以跳过本章，本章旨在为新手提供一个简单的解释。然而，我认为在解释数据从摄取到消费的“为什么、怎么做以及是什么”时，理解数据建模非常重要。

本章仅是一个极简的入门指南。关于数据库规范化的完整解释请参见 [`https://en.wikipedia.org/wiki/Database_normalization`](https://en.wikipedia.org/wiki/Database_normalization)。



### 第三范式 (3NF)

无论是否选择 Snowflake 作为目标数据库，3NF 都针对数据库写入操作进行了优化。通常，我们一次只对单个表进行插入、更新或删除。此处我不讨论事务边界，而是将您的注意力引向第 3 章讨论的 Snowflake 微分区，以及之前关于不要将 Snowflake 用于繁重 OLTP 工作负载的评论。关键点在于 3NF 并非一种针对读取优化的模式，因为我们必须连接多个表才能获得完整的上下文。每个表仅保存关于单个“事物”的信息。对象连接可能是代价高昂的操作，并且必须理解数据模型以确保能够推导出所需的含义。我们还必须确保在 3NF 模型中强制实施唯一性并防止重复，这可能包括通过程序方式推导的唯一约束以及用于时态数据的日期属性。

数据库规范化是一个过程，通过该过程，核心数据库设计被提炼为一组对象，这些对象包含单一表达形式的相似值或分组值，并通过键提供关系。通过键连接对象可以阐明模型，从而形成业务上下文的逻辑且有意义的表示。几十年来，3NF 一直是数据库结构最优且最常用的实现模式；它被广泛理解并接受。既然我们知道了要实现的目标，那么如何实施 3NF 数据模型呢？

请考虑图 13-1，它展示了一个示例物理数据模型的一部分，其中包含参与方（公司）、联系人（人员）和协议（文档）。

![](img/521073_1_En_13_Fig1_HTML.jpg)

一个示例 3NF 模型的框图。标签如下：`party_type`、`party`、`party_contact`、`agreement`、`contact` 和 `contact_type`。

图 13-1：示例 3NF 模型

图 13-1 描述了一个典型场景，其中后缀为 `_type` 的表包含用于限制或约束父表中值的值。虽然 Snowflake 除了 `NOT NULL` 之外不强制实施约束，但我们主张声明约束可以使工具发现关系，从而便于我们的业务同事理解数据模型。

随着您更深入地研究数据建模，您会更好地理解关系是如何成为将模型绑定在一起的“粘合剂”。关系使用自然键（即提供唯一性的物理标签，但这种方法很快就会变得难以管理）。相反，我们使用表示为序列的代理键。您可能在前面的章节中见过序列的使用。下面讨论一下原因。图 13-2 展示了序列如何改善数据模型的可读性。第一张图显示了 `party_contact` 交叉表和 `agreement` 表中的自然键，而第二张图显示了添加了由序列生成的代理键，每个表一个。

![](img/521073_1_En_13_Fig2_HTML.jpg)

自然键与代理键的两个框图。两个图中的标签如下：`party_type`、`party`、`party_contact`、`agreement`、`contact` 和 `contact_type`。代理键下的 `party_contact` 被高亮显示。

图 13-2：自然键与代理键

使用代理键的重要性可能从示例中并不明显，因为添加序列也会为每个表增加一个属性。但请想象一下没有代理键、`party_name` 发生变化的情况。例如，合并或收购可能导致法人实体更名。在这种场景下，`party_name` 的更改会破坏 `party` 和 `party_contact` 以及之后所有下游表之间的参照完整性。更好的做法是让数据模型不受名称变更的影响，并使用不可变的代理键来连接表，而不是使用可变的真实世界标签。代理键具有灵活性和适应性，而自然键则不灵活，无法适应通过模型级联的变更。我们在实践中还发现，大多数（如果不是全部）SQL 优化器更喜欢对数值进行比较，而非字符等同性检查。因此，序列生成的代理键提供了一种提高性能的简单方法。

让我们看看示例 SQL 语句可能是什么样子，假设我们已经创建了适当的表、序列和记录（此处未显示）。

#### 使用自然键

使用自然键时，我们必须知道要连接的属性的名称，这些名称可能并不总是与表名相关，如图 13-2 中的第一个示例所示。

```
SELECT p.party_name,
c.contact_name,
a.agreement_name,
a.agreement_value
FROM   party           p,
contact         c,
party_contact   pc,
agreement       a
WHERE  pc.party_name   = p.party_name
AND    pc.contact_name = c.contact_name
AND    pc.party_name   = a.party_name
AND    pc.contact_name = a.contact_name;
```

使用自然键会导致添加到数据模型中的每个新表都增加连接条件的数量，从而导致代码膨胀，进而给我们的支持团队以及添加新功能时带来额外的维护开销。

#### 使用代理键

使用代理键时，我们可以合理地假设大多数（但不是全部）数据模型与表名相关，如图 13-2 中的第二个示例所示。

```
SELECT p.party_name,
c.contact_name,
a.agreement_name,
a.agreement_value
FROM   party               p,
contact             c,
party_contact       pc,
agreement           a
WHERE  pc.party_id         = p.party_id
AND    pc.contact_id       = c.contact_id
AND    pc.party_contact_id = a.party_contact_id;
```

使用代理键通过减少连接条件的数量来增加代码的可读性。数据模型不仅更易于理解，而且添加新关系也相对容易。添加约束也更简单，因为我们不需要列出所有组成属性，而只需依赖代理键。在使用代理键的地方，核心连接条件的数量总是比连接的对象数量少一个。

#### 3NF 假设

在使用 3NF 数据模型时，存在一个隐含的假设，即参考数据满足任何已声明的参照完整性。虽然 Snowflake 不强制实施参照完整性，但我们可以合理地假设我们摄入的数据在交付时是正确的，并且遵循我们之前不拒绝任何无效记录的观点，我们可能选择性地将缺失或无效的属性设置为默认值，同时验证并将无效记录报告回源系统。



##### 3NF 总结

将表连接在一起，可以从离散的数据集中推导出信息，但这意味着对数据模型需要非常熟悉。我们还可能面临识别日期范围数据集的挑战。每个组件表可能都有其自身的时间属性，尤其是在实施了`SCD2`的情况下，这意味着需要更多的领域知识。我们需要扩展`SQL`谓词的数量，明确包含所需的日期范围，这很快会导致代码变得臃肿。然而，如前所述，`3NF`是一种存储（写入）模式，而不是检索（读取）模式。我们最关心的是如何尽快将数据写入 Snowflake 以进行数据摄入。读取模式我们将在后文讨论。

在数据模型当前支持的粒度基础上添加更高级别的属性通常非常容易。例如，在`party`表上添加一个包含国家的地理区域，需要为区域创建一个新的参考表，并在`country`表（未示出）和区域之间建立一个交叉实体。之后，所有引用国家进行报表查询的语句可能都需要修改，以添加区域筛选条件。类似地，向`3NF`数据模型添加更低级别的细节粒度通常也是可行的，只需付出一些努力并带来一些干扰，但通常远不及接下来描述的维度建模那样具有侵入性。

##### 反规范化

谈论规范化就不得不提及反规范化，即通过连接离散的`3NF`表来为报表提供有意义的业务对象的过程。虽然这个话题值得比我们这里所能提供的更深入的探讨，但我还是给出几点建议。

我们倾向于将数据仓库（参见[`https://en.wikipedia.org/wiki/Data_warehouse`](https://en.wikipedia.org/wiki/Data_warehouse)）中的所有数据都进行表示，而不仅仅是那些与我们的参考数据相匹配的数据。我们认为，所有数据，无论其质量如何，都是有效的，而我们的业务同事应对其数据质量负责。我们不应通过过滤掉"坏"数据来排除记录，而应将未通过验证的记录通知给源系统。

我们的成功完全取决于用户的采用。我们必须建立一个能够驱动业务价值、交付成果的基础设施。换句话说，我们必须站在业务用户的角度，提供他们想要的东西，以他们想要的方式提供，而不是交付我们认为他们想要的东西。基于此立场，我们可以丰富我们的数据，并根据客户需求提供摘要、聚合和预过滤的数据集。

我们必须让我们的数据集易于发现和自助服务。正如第 12 章所讨论的，添加对象标签是赋能我们业务社区的一种非常强大的方式。最后，我们绝不能忘记数据安全，并遵守相关政策。

### 维度建模

与针对将数据写入`RDBMS`的事务速度进行优化的`3NF`不同，维度模型关注的是从数据仓库中读取数据的速度。这是两种不同的范式，但具有相互关联的结构和互补的方法。Ralph Kimball 开发了维度建模；更多信息请访问[`https://en.wikipedia.org/wiki/Dimensional_modeling`](https://en.wikipedia.org/wiki/Dimensional_modeling)。作为延伸阅读，我认可 Bill Inmon 为数据仓库之父。更多信息请访问[`https://en.wikipedia.org/wiki/Bill_Inmon`](https://en.wikipedia.org/wiki/Bill_Inmon)。

维度建模通常被称为星型模式，这反映了数据模型的可视化表示。将我们之前的`3NF`数据模型重新组织为图 13-3 所描绘的星型模式，说明了实体如何合并为包含文本属性的维度，并新增一个包含数值数据以及指向维度外键的事实实体。暂时不考虑维度条目的时间因素，我们得到了一个对业务友好的数据模型，业务用户可以直观地理解并自助使用，几乎不需要技术人员干预或解释。

![](img/521073_1_En_13_Fig3_HTML.jpg)

一个示例维度模型的框图。中心的`fact_agreement`与其左侧的`dim_party`和`dim_date`以及右侧的`dim_contact`和`dim_agreement`相连。

**图 13-3**  
示例维度模型

#### 日期维度

在维度建模中，日期维度被更突出地使用，通常将同一日期维度使用两次来进行日期范围查询。我们可以使用儒略日范围创建一个日期维度，范围从我们最早的系统记录之前延伸到未来的某个远点，使用`SQL`即可轻松创建。

#### 示例查询

维度键通常与维度名称相关联，正如我们图 13-3 中的示例所示。

```sql
SELECT p.party_name,
c.contact_name,
a.agreement_name,
a.agreement_value
FROM   fact_agreement    f,
dim_party         p,
dim_contact       c,
dim_agreement     a,
dim_date          d1,
dim_date          d2
WHERE  f.party_id        = p.party_id
AND    f.contact_id      = c.contact_id
AND    f.agreement_id    = a.agreement_id
AND    f.valid_from_date = d1.valid_from_date_id
AND    f.valid_to_date   = d2.valid_to_date_id
AND    d1.yyyymmdd       = '20211201'
AND    d2.yyyymmdd       = '20211214';
```

从这个查询中，我们可以清楚地看到如何通过将日期维度连接两次并设置适当的值，来提取特定时间范围内的数据。请注意，维度包含了`VARCHAR`定义，无需转换为`DATE`数据类型，便于业务消费者使用。我们还可以添加更多谓词来按特定条件进行筛选或汇总数据。

#### 维度建模假设

在使用星型模式时，一个隐含的假设是维度数据满足所有事实数据。虽然 Snowflake 不强制实施引用完整性，但我们可以合理地假设，我们摄取的数据在交付时是正确的，并且基于我们之前不拒绝任何无效记录的观点，可以选择将缺失或无效的属性设置为维度默认值。



#### 维度建模总结

维度通常规模较小，有时只有几千条记录，且变化缓慢。事实表通常规模巨大，可达数十亿条记录，并且会频繁添加新的数据集。

显而易见，事实表的内容易于聚合和汇总，这进一步加速了基于定义时间段的定期报表生成。此外，相同的维度可用于对汇总和聚合的数据进行报表分析。借助我们扩展至月、季度和年的日期维度属性，自然的日历关系使得基于时间段的报表成为可能。我们可以将参与方维度扩展，纳入行业分类、行业部门和地理位置，而协议维度也包含类似的属性。由于能够在不对事实表造成影响的情况下，通过添加文本搜索属性来扩展维度，我们应借此机会与业务同事协商，征求他们的意见。这样往往能建立更紧密的工作关系，从而取得更成功的业务成果。考虑到数据质量可能不佳，每个维度都必须包含一个默认值，所有不匹配的事实数据都将被分配该默认值，以确保能够生成完整的报表。然而，我们绝不能对维度应用 3NF，并将其内容拆分为所谓的“雪花”模式，因为这样做可能会严重影响性能。

鉴于我们对 Snowflake 微分区、查询海量数据潜力的了解，以及对常用于查找的维度的认知，我们必须考虑适当的聚簇键和物化视图，用于汇总、聚合以及替代的查找路径。

在比当前支持的粒度更高的级别添加属性通常非常容易；例如，新增一个地理区域，其中包含国家作为新的维度属性，其向上汇总特性不言而喻。但是，当维度的粒度过高，无法支持不断变化的业务需求时该怎么办？例如，如果我们需要将现有维度中的某个属性分解为更细的粒度，有哪些选择？我们的第一个选择是重构原始事实表，将现有事实数据分解为相同的更细粒度，并重新创建包含扩展属性和增加代理键范围的维度表。我们的第二个选择是创建一个包含新数据和维度表的新事实表。这两个选项都不容易实现。第一个选项充满风险，而第二个选项则需要与原始事实表进行数据对账。

### Data Vault 2.0

数据仓库建模将实体元素及其主键之间的关系分解为集线器和卫星，并通过链接表连接。数据仓库是一种独特的建模技术，需要时间才能掌握。如果执行不当，预期结果会很差。

> **注意**  
> 数据仓库并非设计为最终用户的查询库，必须避免此类用法。

原始数据仓库旨在表示数据从源系统加载时的未更改状态。无论接收到的数据多么完整或不完善，我们始终按原样表示数据，本书至此为止的工作解释了如何使用 SCD2 模式进行历史化处理。原始数据仓库代表一个“记录系统”。更准确地说，它可能直接连接到临时表，因为历史化处理源自最新记录的时间戳，而不是通过实现`valid_to`和`valid_from`时间戳的 SCD2 模式。

对于已有历史记录的现有 3NF 模式，我们应该使用`valid_from`时间戳作为最新记录的时间戳来反映数据仓库建模的历史。关键在于，这不是 Data Vault 2.0 与 Kimball 的对立；而是 Data Vault 2.0 为 Kimball 提供基础支撑，从而避免了“直接使用 Kimball”方法所需的昂贵返工。

现在您了解了数据仓库建模的定位，让我们来探讨数据仓库建模相对于 3NF 和维度建模的显著优势。

-   能够并行批量加载数据
-   高效加载和存储来自不同来源的数据
-   灵活性，可以添加新的集线器、链接和卫星，而不会破坏现有模型
-   易于跟踪和审计数据
-   可扩展、适应性强且一致的架构

然而，数据仓库建模的主要缺点是模型中使用的对象数量会膨胀，这使得数据仓库不适合最终用户的报表，因此必须避免这种用法。数据仓库方法论绝不推荐直接访问数据仓库结构。其建议*始终*是：在数据仓库之上构建虚拟或物化的星型模式数据集市，以实现熟悉且优化的报表。

灵活性伴随着复杂性，需要转变传统数据建模的思维模式。而且，数据仓库建模不适合单一源系统和/或相对静态的数据。

将我们之前图 13-4 中的 3NF 数据模型重新设计为数据仓库格式，展示了实体如何扩展为包含业务键的集线器、包含文本属性的卫星以及包含集线器之间关系的链接表。

![](img/521073_1_En_13_Fig4_HTML.jpg)

*示例数据仓库模型的框图。高亮的“链接 _ 参与方 _ 联系方式”左侧连接到“卫星 _ 参与方”、“集线器 _ 参与方”和“卫星 _ 参与方类型”，右侧连接到“卫星 _ 联系方式类型”、“集线器 _ 联系方式”和“卫星 _ 联系方式”。*

**图 13-4：** 示例数据仓库模型

#### 成功要素

数据仓库并非万能药。对核心数据仓库概念和原则的理解与执行不到位会导致实施效果不佳和普遍不满。数据仓库已在多种媒体上得到充分描述。本节旨在介绍基本原则，而非深入技术细节；通过一系列标题逐一解释每个原则。

##### 经验至关重要

如果不遵循数据仓库方法论，项目很容易失败。强烈建议团队中至少拥有一位经验丰富的数据仓库实践者，以确保遵循最佳实践。虽然成本可能较高，但这是一种风险缓解策略。我曾参与过一个失败的数据仓库项目。这是我亲身经历的经验之谈。



##### 业务键，而非代理键

每个实际的第三范式（3NF）系统都使用代理键而非自然键来表示关系，这使得代码更简洁，物理数据模型也更易读。相比之下，数据仓库建模依赖于正确识别业务键，无论是单键还是复合键。

**注：**
务必避免使用序列或代理键作为业务键；花时间找出正确的业务标识符，并在必要时进行拼接以确保唯一性。

使用代理键极有可能导致重构，因为数据仓库依赖哈希作为键。当选择了代理键，并且考虑到数据仓库建模的性质（允许从多个可能使用重叠序列号的源系统将数据集加载到单个实体中）时，几乎必然会发生哈希冲突。

为避免哈希冲突（见下文），我们使用符合以下规则拼接的自然键：

-   在哈希前，包含的每一列必须用不常见的字段分隔符（如双竖线`||`）分隔。
-   哈希前，所有 `null` 值都转换为空值。`Null` 值会破坏哈希。对于代理哈希键，这些值会被替换为零键（`'-1'`）。
-   列的顺序必须保持一致，添加到附属表的新列必须追加到记录哈希的末尾。
-   哈希前，必须移除每一列的前导和尾随空格。
-   仅对于代理哈希键，业务键必须转换为大写，以确保加载到公共中心的业务键能够跨源应用进行被动集成。如果需要不同的业务键处理方式，可以采用其他替代方案。
-   所有业务键必须转换为文本类型。这是一种标准处理方式，因为业务键不是度量指标。此操作在哈希前完成。
-   我们可以选择性地包含一个*业务键冲突代码*，以区分来自不同源的键，因为源之间的重叠会导致哈希冲突。

##### 哈希处理

数据仓库广泛使用哈希，这是一种单向算法，能将输入值转换为固定长度的 128 位值，该值可存储在一个 32 字符长的字段中。哈希并非用于加密功能，而仅仅是为了生成一个易于管理的键。关于哈希更全面的解释，请参考 [`https://en.wikipedia.org/wiki/Hash_function`](https://en.wikipedia.org/wiki/Hash_function)。在我们的场景中，我们使用 Snowflake 的功能，相关文档在 [`https://docs.snowflake.com/en/sql-reference/functions/md5.html`](https://docs.snowflake.com/en/sql-reference/functions/md5.html)。

哈希键是根据所有非主键值，并使用固定字段分隔符生成的，并存储在名为 `hashdiff` 的字段中。将现有数据的 `hashdiff` 与新记录或修改后记录的 `hashdiff` 进行比较，可以识别出是否有非主键值发生了变化。但是，此比较必须仅针对最新记录，而非历史记录；否则，回退到早期值的记录可能无法被检测到，因为计算的是原始 `hashdiff` 值，无法检测到增量变化。

##### 哈希冲突

当两个不同的输入值解析为相同的哈希值时，就会发生哈希冲突（也称为*哈希碰撞*）。对于 MD5，当表中存在超过 50.6 亿条记录时，哈希冲突的可能性会变大。因此，我认为这种概率极小，可以忽略不计；更多信息请参考 [`https://en.wikipedia.org/wiki/Hash_collision`](https://en.wikipedia.org/wiki/Hash_collision)。如果认为哈希冲突是个问题，也存在其他替代方案，例如 SHA1/SHA2/SHA3，但需要注意其哈希生成时间比 MD5 长。有多种策略可以实施来测试哈希冲突，其中一些策略请参考 [`https://dwa.guide/2017/10/20/2017-10-20-implementing-a-hash-key-collision-strategy/`](https://dwa.guide/2017/10/20/2017-10-20-implementing-a-hash-key-collision-strategy/)。

##### 重新哈希

认识到数据仓库建模是一种仅插入模型，人们可能会倾向于“分叉”数据，而不重新生成相关的哈希键并将其传播到中心和链接，这将导致业务键与哈希之间的显式关系被破坏。我们必须在系统中排除所有手动更新，仅依赖正确提交的数据来保持数据保真度。如果数据在提交时出现错误，我们的系统在其整个生命周期内仍视其为有效数据。通过重新提交进行修正是首选方案，因为报表可能依赖于那些错误数据。

##### 业务本体

业务本体通过提供一个结构化的方式来解释公司数据（作为分类法的整合），从而提供数据和数据关系的一致表示。分类法是一种用于对信息进行分类的明确定义的层级结构。

**注：**
没有业务本体，我们注定会失败。

##### 预期变化

数据模型会随时间变化，数据仓库建模通过采用灵活的架构来促进这种变化。与第三范式（3NF）和维度模型相比，在数据仓库建模中引入新特性和新功能相对容易。

##### 数据表示

将新的数据集加载到现有模型中非常简单，因为数据仓库建模默认期望每条记录都能追溯到其源头。通常，我们的第三范式（3NF）系统按数据源进行隔离，每个模式或数据模型对应一个单一数据源。

#### 数据仓库核心组件

鉴于前面关于识别自然业务键而非代理键的评论，让我们以图 13-5 为例，来看看设计每种主要数据仓库表类型的指导原则。

![](img/521073_1_En_13_Fig5_HTML.jpg)

*图 13-5 – 数据仓库模式示例*

##### 中心表

中心表是一个包含业务键的中心实体，它使得所有相关的附属表和链接表能够互相连接。

创建中心条目时，避免使用序列或代理键作为业务键；花时间找出正确的业务标识符，并在必要时进行拼接以确保唯一性。

中心表通常包含以下属性：

-   由业务键的哈希组成的主键（理想情况下，它们应是一个或多个由固定分隔符分隔的文本标识符，而非序列或代理键）
-   来自附属表的备用键，在我们示例中为：`party_name_hash` / `party_name` 和 `party_type_hash` / `party_type_name`
-   默认值为 `current_timestamp()` 的加载时间戳
-   已加载数据的数据源

一个中心表应至少有一个附属表。

##### 链接表

参与方中心表和联系方式中心表之间的交叉表是链接表。链接表支持多对多关系，通常包含以下属性：

-   由 `party_id` 和 `contact_id` 的哈希组成的主键
-   示例中的外键哈希 #1：`party_id`
-   示例中的外键哈希 #2：`contact_id`
-   默认值为 `current_timestamp()` 的加载时间戳
-   已加载数据的数据源

链接表实现多对多关系，并且也可能拥有附属表。



#### 卫星表

卫星表包含业务上下文（即单个中心或链接的非关键属性）。例如，`party`（参与方）和`party_type`（参与方类型）都是参与方中心的卫星表。我们也可以将易变属性（即频繁变化的属性）与非易变属性（即静态或很少变化的属性）分离到不同的卫星表中。分离高频和低频数据属性有助于提高数据加载速度，并能显著减少历史数据所占用的空间。

通常情况下，每个数据源都会设计一个新的卫星表，另一个常见的考虑因素是数据分类。这种方法还允许根据分类或敏感性对数据进行拆分。这使得通过物理分离数据元素来处理特殊的安全需求变得更加容易。

一个卫星表只能通过`load_timestamp`（加载时间戳）链接到单个中心，该时间戳用于确定最新的记录。

卫星表始终具有以下属性：
*   复合主键，由父中心（或链接）主键和加载时间戳组成
*   非关键属性
*   默认值为`current_timestamp()`的加载时间戳
*   所加载数据的数据来源
*   `hash_diff`键（我们想要跟踪 SCD2 变化的所有属性的哈希值）

#### 其他数据仓库表

还存在用于参考数据、桥接表和时点表的其他数据仓库表类型。它们主要用于边缘情况，而非核心数据仓库交付，并且可能偶尔会遇到。

#### 数据仓库模型总结

数据仓库建模不能用于报表，而可以是数据源（或第三范式）和星型模式之间的中间步骤，如图 13-6 所示。

![](img/521073_1_En_13_Fig6_HTML.jpg)

数据模型使用流程图。标签“`3NF schema`（第三范式模式）”指向“数据仓库”再到“星型模式”。 `3NF schema`包含`party_type`、`party`、`party_contact`等。数据仓库包含`satellite_party_type`、`hub_party`、`satellite_party`、`link_party_contact`等。星型模式包含`dim_party`、`dim_date`、`fact_agreement`、`dim_contact`和`dim_agreement`。

图 13-6 示例数据模型使用

### 本章小结

本章首先简要讨论了第三范式（3NF）和伪代码示例，展示了使用代理键的好处，特别是在现实世界中的标签发生变化以及数据模型随着时间的推移而扩展、更改或适应时。我们还了解了与星型模式相比，3NF 模型如何进行相对容易的更改。我们对 3NF 的讨论以反规范化结束，这个术语用于描述如何将 3NF 数据模型重新构建为业务可用的报表结构。

接着讨论维度建模，我们提出了如何将我们的 3NF 模型重新构想为维度模型。我解释了维度是如何创建的，以及属性如何扩展以包含更易于业务理解的上下文，同时认识到星型模式一旦实施就很难更改。

最后，你了解到将数据仓库建模作为 3NF 和星型模式之间中间步骤的优势变得显而易见。数据仓库建模通过支持快速部署维度模型，并结合相应的对象标签和嵌入的数据所有权，从而实现了成功的业务成果，并为后续的自助服务提供了便利。

我建议对讨论的三种建模方法进行以下比较。

*   **第三范式（3NF）**：写入速度快，中等灵活性
*   **数据仓库建模**：并行写入，混合灵活性
*   **维度建模**：读取速度快，结构僵化

在讨论了数据管理之后，让我们看看下一章。

# 14. Snowflake 数据云实践

本章讨论实现两个范例：Snowflake 数据交换和 Snowflake 市场。两者都基于 Snowflake 安全数据共享，我们将首先深入探讨这一点。从第 1 章你已经知道，Snowflake 数据交换和 Snowflake 市场在概念上相似，但服务于不同的目标受众。安全直接数据共享是 Snowflake 数据交换和 Snowflake 市场的基础。第 3 章解释了如何使用微分区实现数据共享。让我们通过动手实践示例来研究用例。

对于安全直接数据共享，我们继续使用命令行脚本进行调查；但对于 Snowflake 数据交换和 Snowflake 市场，没有已批准的用于配置的命令行方法。相反，按照 Snowflake 批准的方法，我们使用 Snowsight。此外，要参与 Snowflake 市场，需要经历一个正式的参与流程，并承诺生成特定的数据集，此事不可轻率对待。更多信息请访问：[`https://other-docs.snowflake.com/en/marketplace/becoming-a-provider.xhtml#step-1-submit-a-request-to-join-the-snowflake-data-marketplace`](https://other-docs.snowflake.com/en/marketplace/becoming-a-provider.xhtml%2523step-1-submit-a-request-to-join-the-snowflake-data-marketplace)。

本章需要两个独立的 Snowflake 账户。为便于测试，请确保两者位于同一个云服务提供商和区域。否则，数据共享示例将无法运行！使用单个电子邮件地址，可以在[`https://signup.snowflake.com`](https://signup.snowflake.com)上配置多个试用 Snowflake 账户。

Snowflake 在不断发展，从撰写到出版期间，截图可能会被增强或重新组织。但是，通用内容和导航肯定会保持相关性。请注意，某些细节可能会发生变化。由于篇幅限制，我没有探索每个功能的每一个可用选项，而是专注于我认为能够实现端到端数据供给和消费的核心能力。

**注意**：自最初发布以来，术语和产品定位已发生变化。请参阅文档以获取最新信息。

有关本章讨论的三种产品提供的概述，另请参阅文档：[`https://docs.snowflake.com/en/user-guide/data-sharing-product-offerings.xhtml#overview-of-the-product-offerings-for-secure-data-sharing`](https://docs.snowflake.com/en/user-guide/data-sharing-product-offerings.xhtml%2523overview-of-the-product-offerings-for-secure-data-sharing)。

本章内容是我希望在 Snowflake 之旅开始时就能拥有的——一份蓝图，用于入门、深入探索，并构建成一个全面、安全、专注于业务的解决方案。

到本章结束时，你将能够实施实用的解决方案，这些方案能立即满足你组织的内部和外部需求。

一个大胆的宣言。让我们开始吧！



### 概述

首先，让我们回顾一下在 Snowflake 平台背景下的目标，如图 14-1 所示。

![](img/521073_1_En_14_Fig1_HTML.jpg)

一张 Snowflake 平台示意图，两端分别连接数据源和数据消费者。平台由六个图标组成，分别标注为：数据工程、数据湖、数据仓库、数据科学、数据应用和数据共享。平台下方有 Google Cloud、AWS 和 Azure 的标识。

图 14-1

Snowflake 平台

前面的章节已经解释了如何使用通用模式将数据摄入 Snowflake：左侧进行数据摄取，右侧进行数据消费，以便展示数据供使用。我们意识到尚未涉及数据科学和数据应用，这些内容更适合由其他作者和媒体来阐述，这主要是由于本书篇幅有限。

现在，我们将重点转向数据共享，这是我们与内部和外部消费者交互之旅的最后一部分。为此，我们应该了解 Snowflake 在哪些地区建立了服务，如图 14-2 所示。

![](img/521073_1_En_14_Fig2_HTML.jpg)

一张世界地图，标记了 AWS、Azure 和 GCP 的可用区域。虚线双箭头标明了各区域之间的路径。

图 14-2

Snowflake 可用区域

最新的 Snowflake 可用区域信息位于 [`https://docs.snowflake.com/en/user-guide/intro-regions.xhtml`](https://docs.snowflake.com/en/user-guide/intro-regions.xhtml)。

出于多种原因，我们必须了解 Snowflake 的部署区域，尤其是当在云服务提供商（CSP）和区域之间移动数据时产生的成本，相关文档见 [`https://docs.snowflake.com/en/user-guide/billing-data-transfer.xhtml#data-transfer-billing-use-cases`](https://docs.snowflake.com/en/user-guide/billing-data-transfer.xhtml%2523data-transfer-billing-use-cases)。

我们来思考一下安全直接数据共享、数据交换和数据市场的目的。图 14-3 比较了这些选项，并为本章提供了背景信息。

![](img/521073_1_En_14_Fig3_HTML.jpg)

一张分为三部分的示意图，分别对应直接共享、数据交换和 Snowflake 数据市场。直接共享：从您的账户与其他账户共享。数据交换：您的账户与多个账户共享。Snowflake 数据市场：您的账户、市场以及业务、人口统计等部门相互连接。

图 14-3

Snowflake 数据交换选项

### 安全直接数据共享

如果接收方的 Snowflake 账户与主账户位于不同区域或托管在不同的云服务提供商（CSP），则必须先复制再共享，如图 14-4 所示。

![](img/521073_1_En_14_Fig4_HTML.jpg)

一张 AWS 欧洲（都柏林）区域和伦敦区域的示意图。在都柏林区域，主账户与消费者 A 共享。在伦敦区域，主账户与消费者 X 和消费者 Y 共享。伦敦区域的主账户是从都柏林区域复制而来的。

图 14-4

先复制再共享

在相同的 CSP 和区域内，既可以使用安全直接数据共享，也可以使用复制，如图 14-5 所示。

![](img/521073_1_En_14_Fig5_HTML.jpg)

一张 AWS 云区域的示意图，包含一个提供方账户和一个消费方账户。提供方账户包含数据库和共享对象。消费方账户包含一个数据库。该数据库包含输出模式和视图。共享对象包含一个视图。各部分通过视图相互连接。

图 14-5

共享数据概念模型

#### 为什么采用数据共享？

我们大多数时候都工作在数据孤岛盛行的环境中，遗留思维的对话比比皆是，这扼杀了创新，阻碍了真正的数据民主化。因此，我们可能只能通过有限的访问路径访问经过整理的数据集，或者更糟的是，只能访问部分数据集来获取有意义的答案。这里无意重复第 2 章的内容，但我们很大程度上仍受困于诞生于 20 世纪 80 年代的遗留范式：`FTP`/`SFTP`、`API`、`ETL`/`ELT`，以及最近的云存储。是的，看到最新的技术被视为遗留技术令人惊讶。但严酷的现实是，许多组织仍在用遗留的架构来封装云存储，因为这些架构既熟悉又易于理解。

我意识到这很讽刺。本书大部分内容都在讨论通过遗留技术进行数据摄取。但现实情况是（在撰写本文时），大多数组织还不愿意走出舒适区，去拥抱新的数据共享范式。

我希望你属于愿意考虑尝试，然后采用这种被认为是数据交换未来趋势的人。Snowflake 设想了一种新的范式——安全直接数据共享，其中按需服务是无缝且透明的，数据访问是开箱即用的。安全直接数据共享是 Snowflake 的一项内置、高度安全的核心功能，它依赖云存储来与内部业务同事、合作伙伴以及 Snowflake 客户共享数据。

注意

目标是无论位置如何，在保留数据安全性和系统完整性的同时，通过实现无摩擦的接口来简化数据访问。

安全直接数据共享适用于所有应用程序，它可以明确控制客户对共享数据的访问。这是一种安全可靠地利用数据实现盈利的好方法，同时始终保持完全控制。

数据共享打破了云、区域、工作负载或组织领域的障碍，并通过单一数据副本提供即时访问。数据副本的数量预计将从 `9:1` 增加到 `10:1`。复用单一数据副本应该引起每个人的高度关注。数据共享真正颠覆了游戏规则。

数据共享消除了中断，提供了无缝的客户体验，实现了业务连续性，不再需要从源到目的地的处理链或单点故障。利用 Snowflake 的全球数据网格，可以确保以嵌入完整安全性的方式实现一致、可靠的交付。

结合对象标记，可以从我们组织的视角，对主题数据的所有用途一致地应用数据分类，从而获得分布式优势。跨域治理更容易通过集中式管理实现一致，而不是分散在地理上相距遥远的团队中进行；一个一致的实施模式和多个方面可以满足所有用例。



### 如何进行数据共享

共享是第一类对象，其声明和管理通常使用 `ACCOUNTADMIN` 角色执行，该角色的使用应受到严格限制。Snowflake 提供了关于将权限下放给较低特权角色的说明，详情请参见 [`https://docs.snowflake.com/en/user-guide/security-access-privileges-shares.xhtml#enabling-non-accountadmin-roles-to-perform-data-sharing-tasks`](https://docs.snowflake.com/en/user-guide/security-access-privileges-shares.xhtml%2523enabling-non-accountadmin-roles-to-perform-data-sharing-tasks)。在我们看来，不应轻易下放权限，因为意想不到的后果法则会迅速生效 [`https://en.wikipedia.org/wiki/Unintended_consequences`](https://en.wikipedia.org/wiki/Unintended_consequences)。我建议不要下放共享权限。

让我们通过重用 `TEST` 数据库并使用 `ACCOUNTADMIN` 角色来设定上下文。

```
USE ROLE      accountadmin;
USE DATABASE  TEST;
USE WAREHOUSE COMPUTE_WH;
USE SCHEMA    public;
```

让我们创建 `btsdc_share`。

```
CREATE OR REPLACE SHARE btsdc_share;
```

共享创建完成后，让我们分配权限，使共享能够访问对象。

```
USE ROLE securityadmin;
GRANT USAGE ON DATABASE TEST            TO SHARE btsdc_share;
GRANT USAGE ON SCHEMA   TEST.test_owner TO SHARE btsdc_share;
```

识别共享。

```
SHOW shares;
```

设置上下文，将角色切换为 `test_object_role`。

```
USE ROLE      test_object_role;
USE DATABASE  TEST;
USE SCHEMA    TEST.test_owner;
```

创建一个测试表。

```
CREATE OR REPLACE TABLE csv_test
(
id     NUMBER,
label  VARCHAR(30)
);
```

现在将对测试表的 `SELECT` 权限授予共享，请注意 `test_object_role` 没有使用共享 `btsdc_share` 的权限；因此，我们必须使用 `securityadmin`。

```
USE ROLE securityadmin;
GRANT SELECT ON TEST.test_owner.csv_test TO SHARE btsdc_share;
```

我们可以看到分配给共享的权限。

```
SHOW GRANTS TO SHARE btsdc_share;
```

尝试启用 CSP 或区域之外的账户或无效的账户标识符将导致此错误。

```
SQL compilation error: Following accounts cannot be added to this share: .
```

要启用同一 CSP 和区域中的账户以访问我们的共享，我们执行以下命令，请注意每个共享可能被多个账户访问，而不仅仅是示例中使用的那个。

```
USE ROLE accountadmin;
ALTER SHARE btsdc_share SET
ACCOUNTS = ,
COMMENT  = '测试共享到账户';
```

以及从共享中移除一个账户。

```
ALTER SHARE btsdc_share REMOVE ACCOUNT = ;
```

将 `<your_consumer_account>` 替换为同一 CSP 和区域中的一个消费者账户。

要识别您的 Snowflake 账户，请执行 `select current_account();`。

我们已经创建了一个共享，分配了权限，并启用了同一 CSP 和区域中的另一个账户来导入该共享。为此，我们必须切换到消费者 Snowflake 账户并准备一个数据库。

```
USE ROLE accountadmin;
```

在下一个命令中，将 `<your_provider_account>` 替换为用于创建共享的 Snowflake 提供者账户的名称。

```
CREATE OR REPLACE DATABASE btsdc_import_share
FROM SHARE .btsdc_share
COMMENT = '导入的 btsdc_share';
```

作为临时措施，并证明导入的共享对象存在，将其授予 `SYSADMIN`。此步骤说明了一个重要问题。基于角色的访问控制 (RBAC) 不会随共享传递。它们必须在接收账户中重建。我强烈建议对为导入的共享配置角色和权限给予充分考虑，为简洁起见，此处不再赘述。

```
USE ROLE securityadmin;
GRANT IMPORTED PRIVILEGES ON DATABASE btsdc_import_share TO ROLE sysadmin;
```

我们切换到 `SYSADMIN` 角色。确保可以在共享中看到导入的对象。

```
USE ROLE sysadmin;
SHOW SCHEMAS IN DATABASE btsdc_import_share;
SHOW TABLES IN SCHEMA btsdc_import_share.test_owner;
```

假设我们需要共享另一个表，切换回我们的提供者账户，设置我们的上下文，并添加另一个表。

```
USE ROLE      test_object_role;
USE DATABASE  TEST;
USE SCHEMA    TEST.test_owner;
CREATE OR REPLACE TABLE csv_test_2
(
id     NUMBER,
label  VARCHAR(30)
);
USE ROLE securityadmin;
GRANT SELECT ON TABLE TEST.test_owner.csv_test_2 TO SHARE btsdc_share;
SHOW GRANTS TO SHARE btsdc_share;
```

现在切换回我们的消费者账户，检查表是否已被共享。

```
SHOW TABLES IN SCHEMA btsdc_import_share.test_owner;
```

我们应该会在导入的共享中看到新表 `csv_test_2`。当然，所有其他共享的消费者也可以看到这个新表。

有关从共享消费的更多信息，请参见 [`https://docs.snowflake.com/en/user-guide/data-share-consumers.xhtml#data-consumers`](https://docs.snowflake.com/en/user-guide/data-share-consumers.xhtml%2523data-consumers)。

#### 数据共享总结

消费者可以为每个共享创建一个数据库。必须先创建入站数据库，才能对共享进行查询，并且创建的数据库可以重命名和删除。如前所述，角色和权限目前不会随共享传递。它们必须在接收账户中重建。但是，行级安全、列级安全、外部令牌化和数据脱敏策略会得到保留。

管理共享很简单。在共享中添加和删除对象不需要太多工作，并且所有共享消费者都会收到相同的共享对象。

最重要的是，不会复制任何数据。仅凭元数据即可实现对底层存储中数据的安全共享。由于没有从提供者账户复制数据，Snowflake 消费者账户无需支付存储费用。

只有最新的微分区在共享中可用。时间旅行功能不支持通过共享导入的对象，但支持原始对象。并非所有架构对象类型都可以共享，对于可共享的对象类型，必须使用其安全对应项来保持对数据访问的严格控制。更多信息请参见 [`https://docs.snowflake.com/en/user-guide/data-sharing-provider.xhtml#working-with-shares`](https://docs.snowflake.com/en/user-guide/data-sharing-provider.xhtml%2523working-with-shares)。

#### 只读账户

只读账户是为尚不是 Snowflake 客户的组织提供的，允许查询数据，但不能上传、更新或删除数据。只读账户的一个关键优势是降低了数据集成成本，可以直接访问实时、可供查询的数据。

对于 Snowflake 客户，计算成本由消费账户承担。对于使用只读账户的非 Snowflake 消费者，消耗由提供者承担。

我们不深入研究只读账户，而是参考 Snowflake 文档 [`https://docs.snowflake.com/en/user-guide/data-sharing-reader-create.xhtml#managing-reader-accounts`](https://docs.snowflake.com/en/user-guide/data-sharing-reader-create.xhtml%2523managing-reader-accounts)。

#### 跟踪使用情况

在调查数据访问之前，我们必须注意访问 Snowflake 的账户使用情况视图时的延迟。对于 `query_history`，延迟可能长达 45 分钟，而对于 `access_history`，延迟可能长达 3 小时。延迟对于跟踪使用情况来说不是主要考虑因素，因为这些信息并非至关重要。更多信息请参见 [`https://docs.snowflake.com/en/sql-reference/account-usage.xhtml#account-usage-views`](https://docs.snowflake.com/en/sql-reference/account-usage.xhtml%2523account-usage-views)。



##### 访问历史

在撰写本文时，`access_history` 视图为公开预览版，可能会有所变更；因此，以下代码示例仅供示意。相关文档请参见 [`https://docs.snowflake.com/en/user-guide/access-history.xhtml#access-history`](https://docs.snowflake.com/en/user-guide/access-history.xhtml%25253Access-history)。

目前尚无法通过 Snowflake 账户使用存储来跟踪消费者活动。每个账户都会跟踪自身的用量情况，以下 SQL 语句可能会对此有所帮助。

首先，启用对账户使用存储的访问权限。

```
USE ROLE securityadmin;
GRANT IMPORTED PRIVILEGES ON DATABASE snowflake TO ROLE test_object_role;
```

切换回 `test_object_role` 角色。

```
USE ROLE      test_object_role;
USE WAREHOUSE TEST_WH;
USE DATABASE  TEST;
USE SCHEMA    TEST.test_owner;
```

创建一些测试数据。

```
INSERT INTO csv_test VALUES
(1, 'aaa'),
(2, 'bbb'),
(3, 'ccc');
```

创建一个名为 `v_access_history` 的视图。您可以根据需要对其进行修改。

```
CREATE OR REPLACE SECURE VIEW v_access_history AS
SELECT qh.query_text,
qh.user_name||' -> '||qh.role_name||' -> '||qh.warehouse_name  AS user_info,
qh.database_name||'.'||qh.schema_name||' -> '||qh.query_type||' -> '||qh.execution_status AS object_query,
ah.query_start_time,
ah.direct_objects_accessed,
ah.base_objects_accessed,
ah.objects_modified,
ah.query_id
FROM   snowflake.account_usage.access_history ah,
snowflake.account_usage.query_history  qh
WHERE  ah.query_id                            = qh.query_id
ORDER BY ah.query_start_time DESC;
```

如果一个数据共享提供方账户通过共享将对象共享给数据共享消费方账户，那么：

- 对于数据共享提供方账户：在提供方账户中针对共享对象执行的查询和日志，对数据共享消费方账户不可见。
- 对于数据共享消费方账户：在消费方账户中针对数据共享执行的查询会被记录，并且仅对消费方账户可见，而对数据共享提供方账户不可见。数据共享访问的基础表不会被记录。

##### 数据共享使用情况

Snowflake 正在开发一套监控视图，以便能够跟踪共享数据的使用情况。当前的监控功能非常有限，无法识别任何特定查询所访问的行。延迟可能长达两天。

另请参阅 Snowflake 文档 [`https://docs.snowflake.com/en/sql-reference/data-sharing-usage.xhtml`](https://docs.snowflake.com/en/sql-reference/data-sharing-usage.xhtml)。

经典版和 Snowsight 浏览器均可访问数据共享使用情况视图。经典视图如图 14-6 所示。

![](img/521073_1_En_14_Fig6_HTML.jpg)

一个包含搜索栏的新工作表截图，用于查找数据库对象。数据共享使用情况选项在 Snowflake 选项下高亮显示。

图 14-6 — 数据共享使用情况视图

我建议定期检查数据共享使用情况视图。以下是一些示例查询。

```
USE ROLE      test_object_role;
USE WAREHOUSE TEST_WH;
USE DATABASE  snowflake;
USE SCHEMA    snowflake.data_sharing_usage;
```

除非共享已被消费，否则我们预计查询结果为零行。

```
SELECT *
FROM   snowflake.data_sharing_usage.listing_consumption_daily;
SELECT *
FROM   snowflake.data_sharing_usage.listing_events_daily;
```

有趣的是，在测试期间，系统保留了此前数据交换（Data Exchange）实现的历史记录。

```
SELECT *
FROM   snowflake.data_sharing_usage.listing_telemetry_daily;
```

### 集中式成本监控

本节探讨了通过使用数据共享和本地表来实现通用成本监控模式的潜力。

> **注意**  
> 假设本章中的所有代码到目前为止都已运行。

#### 概念模型

基于第 6 章开发的代码，我们提出一个扩展方案，以实现（近乎）即插即用的功能。图 14-7 展示了一个概念模型，说明了集中式成本监控的基于共享的实现方式可能如何运作。

![](img/521073_1_En_14_Fig7_HTML.jpg)

AWS 云区域的示意图，包含提供方账户 A、提供方账户 B 和一个消费方账户。提供方账户包含带有监控模式的数据库，并通过 UDTF 进行共享。消费方账户包含数据库 A 和数据库 B（带有导入模式和 UDTF），以及一个带有报告模式的报告数据库。

图 14-7 — 概念模型

图 14-7 展示了两个提供方账户（A 和 B），它们在 `monitor` 模式中部署了一套通用的基准报告组件。每个视图都覆盖了提供方的账户使用情况存储或信息模式，并使用了表格型 SQL 用户定义函数（UDTF），每个视图对应一个 UDTF。每个提供方账户共享其 UDTF，消费方账户则将每个共享导入到一个独立的数据库，每个提供方对应一个数据库。

利用 UDTF 返回结果集的能力，通过在消费方账户中通过任务进行调度，调用每个 UDTF 并将数据插入到其自己的表中，每个 UDTF 对应一张表。

在报告数据库中，来自每个提供方账户报告组件的结果集通过视图进行关联，以实现通用报告功能。


### 成本监控设置

利用我们的共享配置，让我们通过实现组件来扩展功能，以演示如何提供集中式成本监控。

授予执行和创建任务的权限。

```
USE ROLE accountadmin;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE test_object_role;
USE ROLE securityadmin;
GRANT CREATE TASK ON SCHEMA TEST.test_owner TO ROLE test_object_role;
```

设置上下文环境。

```
USE ROLE      test_object_role;
USE WAREHOUSE TEST_WH;
USE DATABASE  TEST;
USE SCHEMA    TEST.test_owner;
```

假设我们想要报告前一天各仓库的信用额度消耗情况。在实际应用中，我们可能需要更复杂的视图，但就本例而言，这个就足够了。

```
CREATE OR REPLACE SECURE VIEW v_warehouse_spend COPY GRANTS
AS
SELECT wmh.warehouse_name,
SUM ( wmh.credits_used )             AS credits_used,
EXTRACT ( 'YEAR',  wmh.start_time )||
EXTRACT ( 'MONTH', wmh.start_time )||
EXTRACT ( 'DAY',   wmh.start_time )  AS spend_date
FROM   snowflake.account_usage.warehouse_metering_history wmh
WHERE  TO_DATE ( spend_date, 'YYYYMMDD' ) = current_date() -1
GROUP BY wmh.warehouse_name,
spend_date
ORDER BY spend_date DESC, wmh.warehouse_name ASC;
```

验证 `v_warehouse_spend` 能返回结果。

```
SELECT * FROM v_warehouse_spend;
```

我们应该能看到来自 Snowflake 活动的结果。我们也可能看到来自无服务器计算资源的意外行。

我们不能直接将 `v_warehouse_spend` 添加到共享中；否则，会收到此错误：“`SQL compilation error: A view or function being shared cannot reference objects from other databases.`” 该错误是由于引用了 Snowflake 数据库，但使用了 `TEST` 数据库进行共享造成的。相反，我们必须使用一个任务来将数据抽取到 `TEST` 数据库的一个表中，然后共享该表。

创建一个名为 `warehouse_spend_hist` 的表来保存视图的输出。

```
CREATE OR REPLACE TABLE warehouse_spend_hist
(
warehouse_name VARCHAR(255),
credits_used   NUMBER(18,6),
spend_date     VARCHAR(10),
last_updated   TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
```

现在创建一个名为 `task_load_warehouse_spend_hist` 的任务，该任务每天运行一次，用前一天的花费数据加载 `warehouse_spend_hist` 表。为测试目的，计划已设置为 1 分钟运行一次，每天一次（在 01:00）的执行计划已被注释掉，供以后使用。使用 `CRON` 来演示另一种调度方法。

```
CREATE OR REPLACE TASK task_load_warehouse_spend_hist
WAREHOUSE = TEST_WH
SCHEDULE  = 'USING CRON * * * * * UTC'
--SCHEDULE  = 'USING CRON 0 1 * * * UTC'
AS
INSERT INTO warehouse_spend_hist
SELECT warehouse_name,
credits_used,
spend_date,
current_timestamp()::TIMESTAMP_NTZ
FROM   v_warehouse_spend;
```

确保任务已注册。

```
SHOW tasks;
```

启用 `task_load_warehouse_spend_hist`，但要确保在首次运行后将其 `SUSPEND`（暂停）。

```
ALTER TASK task_load_warehouse_spend_hist RESUME;
```

检查 `next_run` 以确保任务正在运行。

```
SELECT timestampdiff ( second, current_timestamp, scheduled_time ) as next_run,
scheduled_time,
current_timestamp,
name,
state
FROM   TABLE ( information_schema.task_history())
WHERE  state = 'SCHEDULED'
ORDER BY completed_time DESC;
```

当运行完成后，暂停该任务。

```
ALTER TASK task_load_warehouse_spend_hist SUSPEND;
```

**注意**：未能暂停任务将导致数据重复。

测试完成后，将任务计划重置为每天运行一次，并恢复任务。

我们可以将 `warehouse_spend_hist` 添加到共享中，但为了扩展知识面，我倾向于创建一个 `fn_get_warehouse_spend` UDTF。我们必须将 UDTF 创建为 `SECURE` 函数。更多信息，请参阅文档 [`https://docs.snowflake.com/en/sql-reference/udf-secure.xhtml#secure-udfs`](https://docs.snowflake.com/en/sql-reference/udf-secure.xhtml%2523secure-udfs)。

**注意**：函数没有 `COPY GRANTS` 子句。如果重新定义函数，则必须重新授予权限。

```
CREATE OR REPLACE SECURE FUNCTION fn_get_warehouse_spend()
RETURNS TABLE ( warehouse_name VARCHAR,
credits_used   NUMBER(18,6),
spend_date     VARCHAR,
last_updated   TIMESTAMP )
AS
$$
SELECT warehouse_name,
credits_used,
spend_date,
last_updated
FROM   warehouse_spend_hist
$$
;
```

并验证安全函数 `fn_get_warehouse_spend()` 能返回数据。

```
SELECT warehouse_name,
credits_used,
spend_date ,
last_updated
FROM   TABLE ( fn_get_warehouse_spend());
```

我们应该能看到先前从 `warehouse_spend_hist` 中 `SELECT` 的结果集，注意 `credits_used` 属性已转换为 `NUMBER (18,6)` 类型。

现在，我们准备将 `fn_get_warehouse_spend` UDTF 添加到我们的共享中。

```
USE ROLE securityadmin;
GRANT USAGE ON FUNCTION TEST.test_owner.fn_get_warehouse_spend() TO SHARE btsdc_share;
```

验证 `fn_get_warehouse_spend` UDTF 已添加到 `btsdc_share` 中。

```
SHOW GRANTS TO SHARE btsdc_share;
```

### 报表数据库设置

切换到 Snowflake 消费者账户，创建一个新的报表数据库 `report`，包含 `report_owner` 模式，并授予使用 `btsdc_import_share` 的权限。

```
USE ROLE sysadmin;
CREATE OR REPLACE DATABASE report DATA_RETENTION_TIME_IN_DAYS = 90;
CREATE OR REPLACE SCHEMA   report.report_owner;
USE ROLE securityadmin;
CREATE OR REPLACE ROLE report_owner_role;
GRANT ROLE report_owner_role TO ROLE securityadmin;
GRANT USAGE   ON DATABASE  report              TO ROLE report_owner_role;
GRANT USAGE   ON WAREHOUSE compute_wh          TO ROLE report_owner_role;
GRANT OPERATE ON WAREHOUSE compute_wh          TO ROLE report_owner_role;
GRANT USAGE   ON SCHEMA    report.report_owner TO ROLE report_owner_role;
GRANT CREATE TABLE             ON SCHEMA report.report_owner TO ROLE report_owner_role;
GRANT CREATE VIEW              ON SCHEMA report.report_owner TO ROLE report_owner_role;
GRANT CREATE SEQUENCE          ON SCHEMA report.report_owner TO ROLE report_owner_role;
GRANT CREATE STREAM            ON SCHEMA report.report_owner TO ROLE report_owner_role;
GRANT CREATE MATERIALIZED VIEW ON SCHEMA report.report_owner TO ROLE report_owner_role;
GRANT IMPORTED PRIVILEGES ON DATABASE btsdc_import_share TO ROLE report_owner_role;
```

将上下文设置到新的报表数据库。

```
USE ROLE      report_owner_role;
USE DATABASE  report;
USE WAREHOUSE compute_wh;
USE SCHEMA    report.report_owner;
```

验证我们可以访问 `fn_get_warehouse_spend` UDTF。为了后续扩展，添加 `UNION` 与后续数据源的 `SELECT` 结合。

```
SELECT 'Provider Account A' AS source_account,
warehouse_name,
credits_used,
spend_date,
last_updated                       AS source_last_updated,
current_timestamp()::TIMESTAMP_NTZ AS insert_timestamp
FROM   TABLE ( btsdc_import_share.test_owner.fn_get_warehouse_spend());
```

创建目标表以持久化源账户数据。

```
CREATE OR REPLACE TABLE source_warehouse_spend_hist
(
source_account      VARCHAR(255),
warehouse_name      VARCHAR(255),
credits_used        NUMBER(18,6),
spend_date          VARCHAR(10),
source_last_updated TIMESTAMP_NTZ,
insert_timestamp    TIMESTAMP_NTZ DEFAULT current_timestamp()::TIMESTAMP_NTZ NOT NULL
);
```

为共享和 UDTF 创建一个封装视图。

```
CREATE OR REPLACE SECURE VIEW v_source_warehouse_spend COPY GRANTS
AS
SELECT 'Provider Account A' AS source_account,
warehouse_name,
credits_used,
spend_date,
last_updated                       AS source_last_updated,
current_timestamp()::TIMESTAMP_NTZ AS insert_timestamp
FROM   TABLE ( btsdc_import_share.test_owner.fn_get_warehouse_spend());
```

插入报表数据。

```
INSERT INTO source_warehouse_spend_hist
SELECT * FROM v_source_warehouse_spend;
```

我留给你去创建一个任务来调度从源的数据摄取。请注意这依赖于抽取到原始表中的数据。



#### 复制

复制功能在本书中一直有讨论。现在，让我们实际配置一下复制设置。

**注意**：我们讨论的复制并非用于完整的灾难恢复（DR）实施方案；这里仅将 DR 账户作为一个目标账户。

本例使用两个账户：主账户和灾难恢复（DR）账户。它负责将数据库从主账户复制到 DR 账户。图 14-8 展示了这一场景。

![](img/521073_1_En_14_Fig8_HTML.jpg)

*AWS 欧盟都柏林区域与欧盟伦敦区域的示意图。都柏林区域的主账户被复制到伦敦区域的 DR 账户。*

**图 14-8** — 从主账户到 DR 账户的数据库复制

虽然我们可以在 Snowflake 用户界面中配置复制，但我们认为通过命令行调用来操作能获得更深入的理解，这能认识到我们开发的任何自动化都是通过脚本而非用户界面来运行的。换句话说，我们的复制策略不能仅仅依赖单一的、基于用户界面的策略，它可能包含复杂的依赖关系，例如故障转移、故障恢复以及客户端重定向。

目前并非所有对象类型都支持复制。请参阅[`https://docs.snowflake.com/en/user-guide/database-replication-intro.xhtml#replicated-database-objects`](https://docs.snowflake.com/en/user-guide/database-replication-intro.xhtml%2523replicated-database-objects)上的文档。复制还有其他限制。例如，基于角色的访问控制（RBAC）不会被复制；因此，接收账户必须本地实施 RBAC；包含外部表的数据库无法被复制；通过共享创建的数据库也无法被复制。

本示例仅演示了支持数据共享的简单数据库复制，并非关于故障转移和故障恢复的完整论述，这超出了本书的范围。另请注意，跨账户、云服务提供商（CSP）和区域复制数据会涉及成本问题。

使用主账户，我们需要识别组织中已启用复制功能的账户。

```
USE ROLE accountadmin;
SHOW REPLICATION ACCOUNTS;
```

我们需要两个（或更多）已启用复制功能的账户。您的组织可能希望为每个账户单独启用，这种情况下应提交 Snowflake 支持工单。响应时间通常很短。另外，Snowflake 支持可以为账户分配`ORGADMIN`角色，具体参见[`https://docs.snowflake.com/en/user-guide/organizations-manage-accounts.xhtml#enabling-accounts-for-replication`](https://docs.snowflake.com/en/user-guide/organizations-manage-accounts.xhtml%2523enabling-accounts-for-replication)上的文档。

一旦您的账户启用了`ORGADMIN`角色，就可以自助启用复制功能了。

```
USE ROLE orgadmin;
SHOW ORGANIZATION ACCOUNTS;
SELECT current_account();
```

在接下来的 SQL 语句中，将`<your_account>`替换为上一条 SQL 语句返回的结果。

```
SELECT system$global_account_set_parameter ( '<your_account>', 'ENABLE_ACCOUNT_DATABASE_REPLICATION', 'true' );
```

重新检查复制功能是否已启用。

```
USE ROLE accountadmin;
SHOW REPLICATION ACCOUNTS;
```

在主账户中启用复制后，您可以通过将`<your_database>`替换为您选择的要复制的数据库（请记住之前提到的限制），并将`<your_target_account>`替换为您选择的用于接收副本的目标账户，来启用到 DR 账户的复制。相关文档在[`https://docs.snowflake.com/en/user-guide/database-replication-config.xhtml#step-2-promoting-a-local-database-to-serve-as-a-primary-database`](https://docs.snowflake.com/en/user-guide/database-replication-config.xhtml%2523step-2-promoting-a-local-database-to-serve-as-a-primary-database)。

```
ALTER DATABASE <your_database> ENABLE REPLICATION TO ACCOUNTS <your_target_account>;
```

严格来说，这已超出我们当前的主要目的，但我们也可以为主数据库启用故障转移。

```
ALTER DATABASE <your_database> ENABLE FAILOVER TO ACCOUNTS <your_target_account>;
```

接下来，登录到第二个账户并查看可供导入的数据库。

```
SHOW REPLICATION DATABASES;
```

您应该在可供导入的数据库列表中看到`<your_database>`。请注意，`is_primary`的值为“true”。

现在我们来创建副本。将`<your_database>`替换为您选择的数据库，但请遵守命名约定，保持与源数据库命名一致。

```
CREATE DATABASE <your_database> AS REPLICA OF <source_account>.<your_database> DATA_RETENTION_TIME_IN_DAYS = 90;
```

通过运行以下 SQL 语句检查新数据库是否正确导入。

```
SHOW REPLICATION DATABASES;
```

并刷新浏览器左侧窗格，您的新数据库会列在其中。

数据库复制完成后，我们还有两个任务：创建并应用一个安全模型，然后共享所需的对象，这部分由您自行完成。

最后，我们可能需要删除已复制的数据库。

```
DROP DATABASE <your_database>;
```

### 数据交换

现在我们已经了解了数据共享，让我们来研究一下数据交换功能——这是同事、合作伙伴和客户进行协作的内部枢纽，我们的公民科学家可以在这里发现并可自助获取数据集。请参考[`https://docs.snowflake.com/en/user-guide/data-exchange.xhtml#data-exchange`](https://docs.snowflake.com/en/user-guide/data-exchange.xhtml%2523data-exchange)上的 Snowflake 文档。

利用 Snowflake 的内置功能，数据交换是其内部一个将数据发布给消费者的场所——消费者即发布组织内外的个人和组织。

数据交换功能限制每个列表跨所有 CSP 和区域最多只能有 20 个账户。在创建数据共享拓扑时，必须考虑不要复制数据孤岛，而是要满足业务需求并促进成功业务成果的交付。在本节中，会反复提到在开发数据交换时需与业务同事合作。只有通过协作，组织才能从数据交换提供的强大功能和灵活性中受益。但同样地，如果做得不好，会导致对数据交换这一能力的沮丧和幻灭。

#### 请求启用数据交换

数据交换功能默认不启用。请联系 Snowflake 支持为您的账户启用数据交换。您的支持工单应包含以下内容。

*   业务案例、团队和/或数据交换的参与者：例如，“我们正在开发用于在整个组织内分发的内容，并希望使用数据交换进行概念验证。”

*   数据交换名称（不含空格）：`XYZ_CORP_DX`

*   公开数据交换名称：`XYZ Corporation Data Exchange`

*   您的管理账户 URL：例如，`https://<account>.eu-west-2.aws.snowflakecomputing.com`

*   您的账户定位器：运行`SELECT current_account();`

启用数据交换可能需要 48 小时。



#### Snowsight

本节将从经典控制台转向使用 `Snowsight`（即未来状态的 Snowflake 控制台），因为目前尚无已批准的用于实现数据交换功能的命令行方法。

如果使用 AWS PrivateLink 或 Azure Private Link，您可能需要按照 [`https://other-docs.snowflake.com/en/marketplace/intro.xhtml#introduction-to-the-snowflake-data-marketplace`](https://other-docs.snowflake.com/en/marketplace/intro.xhtml%2523introduction-to-the-snowflake-data-marketplace) 文档中的描述创建一个 CNAME 记录。

图 14-9 高亮显示了需要点击的按钮。

![](img/521073_1_En_14_Fig9_HTML.jpg)

一个截图，展示了标签栏上高亮显示的 Snowsight 图标。

**图 14-9** 启用 Snowsight

一个新的浏览器窗口和登录对话框会出现在我们现有的经典控制台旁边。登录后，接受导入标签页的提示，并花点时间熟悉新的外观和操作方式。

在撰写本文时，Snowflake 已将 Snowsight 正式发布，通过浏览器左侧的一个按钮提示用户迁移到新的用户界面，并允许恢复到经典控制台。在继续探索数据交换之前，您可能需要点击 `Home` 按钮，如图 14-10 所示。

![](img/521073_1_En_14_Fig10_HTML.jpg)

一个工作表标签页的截图，其中 `Home` 按钮被高亮显示。

**图 14-10** 首页按钮

#### 访问数据交换

准备就绪后，点击您的登录名，将角色切换为 `ACCOUNTADMIN`。然后依次点击 `Home` ➤ `Data` ➤ `Private Sharing`，如图 14-11 所示。

![](img/521073_1_En_14_Fig11_HTML.jpg)

一个管理栏的截图，其中 `Data` 选项被高亮显示。在 `Data` 选项下，`Private Sharing` 按钮被高亮显示。

**图 14-11** 数据交换导航

现在，我们会看到与我们的账户共享的所有私有数据交换，如图 14-12 所示。Snowflake 提供的两个共享覆盖了账户创建时导入的 Snowflake 数据库。如果某个示例数据库已被删除，对应的数据交换条目也会被移除。

![](img/521073_1_En_14_Fig12_HTML.jpg)

数据交换标签页的截图，顶部 `Manage Exchanges` 选项被高亮显示。

**图 14-12** 与我共享的数据交换

我将直接共享数据的调查留给您自行探索，接下来将重点介绍 XYZ Corporation 数据交换——这是我们准备配置的虚构数据交换。

> **注意**  
> 要管理私有交换，请使用 `ACCOUNTADMIN` 角色。

我们组织可能拥有多个数据交换，它们会与我们初始的数据交换一同显示，如图 14-12 所示。

托尼·罗宾斯曾说：“复杂性是执行的敌人。”我强烈建议采用一种简单的方法来实施数据交换，即配置最少必要数量的数据交换来满足业务目标，同时保持有意义的数分离界限。

#### 管理数据交换

与数据共享不同，账户可以位于任何区域或云服务提供商中。但请注意数据传出费用。

> **注意**  
> 所有数据交换成员都可以发布和使用其他成员的数据集，但只有所有者账户可以管理成员。

在继续之前，简要提醒一下我们的目标：是从一个中央 Snowflake 账户向指定群组配置一对多的数据共享，如图 14-13 所示。在接下来的讨论中，有一个拥有管理交换权限的发布者账户，以及几个没有管理权限的消费者账户。这种区别在向 Snowflake 支持请求配置数据交换时显而易见，如图 4-12 所示。

![](img/521073_1_En_14_Fig13_HTML.jpg)

一个用于与指定群组进行数据共享的数据交换示意图。代表您账户的圆通过双向箭头与周围的圆相连。

**图 14-13** 数据交换拓扑

现在，我们可以通过添加和移除 Snowflake 账户来管理数据交换。依次点击 `Manage Exchanges` ➤ `XYZ Corporation Data Exchange`，如图 14-14 所示。

![](img/521073_1_En_14_Fig14_HTML.jpg)

`Manage Exchange` 标签页的截图，其中 XYZ Corporation Data Exchange 在交换角色中作为提供者，并带有 `Admin` 角色，被高亮显示。

**图 14-14** 管理交换

图 14-15 显示了两个数据交换成员账户，在此示例中，它们是本章前面讨论过的用于配置安全直接数据共享的账户。

![](img/521073_1_En_14_Fig15_HTML.jpg)

XYZ Corporation Data Exchange 标签页的截图。在成员下方，账户编号 `AD77003`；区域 `AWS US East North Virginia`；交换角色 `Consumer`，被高亮显示。

**图 14-15** 管理成员和分配角色

向数据交换添加新成员很简单。点击 `Add Member` 按钮，填入 Snowflake 账户 URL，并选择角色，如图 14-16 所示。默认情况下，`Consumer` 和 `Provider` 角色都已启用，这可能不适用于您的数据交换（如果更倾向于单向数据流）。请使用有效的 URL 填充账户，注意用户界面会验证输入的 URL，设置合适的角色，然后点击 `Add` 按钮。账户可以位于任何云服务提供商或区域。

![](img/521073_1_En_14_Fig16_HTML.jpg)

`Add Member` 标签页的截图，包含账户名称输入区，以及 `Consumer` 和 `Provider` 角色选项。

**图 14-16** 添加账户和角色

选择现有数据交换成员可以更改其角色，或者点击三点按钮将其从数据交换中移除。

如果您选择了数据交换所有者，您会看到 `Admin` 角色被勾选且处于灰色不可编辑状态。无法重新分配数据交换所有权。这是一个需要 Snowflake 支持的功能。

我们还可能希望添加一个提供者资料文件，这对于向消费者告知我们组织的联系信息非常有用。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，对给定的英文文本进行专业翻译。


#### 添加标准数据集

在将数据交换成员添加到我们的数据交换中后，我们来考虑如何管理数据交换中的数据集。我们已经遇到了两个可用的角色，它们不言自明：提供者和消费者。

数据交换支持两种类型的列表。

- **标准**：数据一经发布，所有消费者均可立即访问。
- **个性化**：消费者必须请求访问数据以供后续审批，或者数据与部分消费者账户共享。

从主菜单栏中，单击 **共享数据**，如图 [14-17] 所示。

![](img/521073_1_En_14_Fig17_HTML.jpg)

一张**与我共享**选项卡的截图。**共享数据**选项被高亮显示，并带有一个下拉菜单，菜单选项为：**与其他账户共享**和**发布到 X Y Z 公司数据交换**。

**图 14-17** — 共享数据

随后，将打开一个新的对话框，如图 [14-18] 所示。填写列表标题并选择所需的列表类型。“了解其工作原理”链接提供了有用的上下文信息。我建议您查看这两个链接。

![](img/521073_1_En_14_Fig18_HTML.jpg)

一张**创建列表**选项卡的截图。其中包含列表标题部分以及消费者将如何访问数据产品。选项为**标准**或**个性化**。

**图 14-18** — 创建列表

在我们的示例中，我们使用**测试列表**作为标题，选择**标准**，然后单击**下一步**。标题以预览形式呈现，需要更多信息，如图 [14-19] 所示。请注意用于您进一步研究的**消费者请求**和**设置**的其他选项卡。

> **注意**：一旦列表发布，就无法更改列表类型。取消发布列表将恢复为预览格式，这将在后面讨论。

![](img/521073_1_En_14_Fig19_HTML.jpg)

一张**测试列表**的截图。列表下方需要的信息如下：**基本信息**、**详细信息**、**数据产品**、**业务需求**、**示例 SQL 查询**以及**区域可用性**。

**图 14-19** — 列表详情

我强烈建议您的业务同事积极参与创建内容以填充列表详情。每个列表都是您组织内部同事和特定外部客户的展示窗口和门面；因此，精心编写并代表经批准信息的描述和文档至关重要。

一些需要进一步考虑的重点。

- **服务条款**需要您组织的法务团队在发布前提供意见和批准。
- **示例 SQL 查询**应能充分代表消费者，使其深入了解并激发使用您数据的兴趣。
- 限制查询运行时间和数据集，因为提供者账户需承担消费成本。
- 通过优先为视图而非表提供访问权限来保护您的数据模型。

尽管每个条目都不言自明，但在将对象置备到数据交换中时，需要考虑很多因素。我们不会详细讨论如何填充分配。我将它们留待您进一步研究。

完成后，单击**发布列表**。

#### 管理共享数据

在图 [14-20] 所示的弹出对话框中，我们可以通过单击**管理共享数据**来选择管理我们的共享数据。

![](img/521073_1_En_14_Fig20_HTML.jpg)

一张**列表上线**的截图。文本内容为：“您的列表对所有区域的消费者可见。您必须在每个区域附加一个安全共享，以便这些区域的消费者能够立即访问您的数据。”下方的选项是**管理共享数据**和**稍后设置**。

**图 14-20** — 管理共享数据对话框

根据图 [14-21] 中启用的区域，有选项可以让我们的共享数据在消费者账户中可用。请注意登录每个账户的要求。在下拉框中选择所需的区域，即可获得更多选项（未显示）。

![](img/521073_1_En_14_Fig21_HTML.jpg)

一张包含区域和配置的**管理共享数据**选项卡的截图。在**区域**下，选择了**AWS 欧洲（爱尔兰）**。在**配置**下，提供了账户和用户的登录选项。

**图 14-21** — 启用数据共享

完成后，单击**完成**。列表横幅将更改为显示两个新按钮——**在 Exchange 上查看**和**上线**，如图 [14-22] 所示。

![](img/521073_1_En_14_Fig22_HTML.jpg)

一张**测试列表**选项卡的截图。高亮显示的**在 Exchange 上查看**选项为**上线**。

**图 14-22** — 列表管理选项

单击**在 Exchange 上查看**会提供一个包含摘要信息的列表单页视图，我将其留待您进一步研究。导航至**主页 > 数据 > 私有共享**，如图 [14-12] 所示，会显示原始列表旁边的第二个列表（未显示）。

#### 取消发布数据列表

第二个选项**上线**允许您取消发布列表，但现有消费者仍保留访问权限，如图 [14-23] 所示。

![](img/521073_1_En_14_Fig23_HTML.jpg)

一张**取消发布列表**选项卡的截图。文本内容为：“测试列表将不再在 X Y Z 公司数据交换中可见；您数据的现有消费者将继续拥有对其的访问权限。”下方提供了**取消**和**取消发布**选项。

**图 14-23** — 取消发布列表对话框

已取消发布的列表将恢复为预览状态，如图 [14-19] 所示。

#### 访问数据

假设我们已与第二个 Snowflake 账户区域共享了新的数据列表，那么我们可以在此第二个 Snowflake 账户中查看它。登录并导航至 **主页 > 数据 > 私有共享 > 测试列表**。图 [14-24] 展示了现在在消费者账户中启用的对话框。

![](img/521073_1_En_14_Fig24_HTML.jpg)

一张包含**免费无限搜索**选项及**查询数据**和**查看数据库**选项的截图。

**图 14-24** — 消费者账户访问数据

**查看数据库**屏幕（未显示）默认显示**数据库详情**选项卡。还有一个**模式**选项卡。我将其留待您进一步研究，因为这些内容不言自明。请注意，上下文菜单会导航至**主页 > 数据 > 数据库**。

与安全直接数据共享一样，基于角色的访问控制（RBAC）不会随共享一起导入。您可能需要将浏览器角色设置为 `ACCOUNTADMIN`，或配置一个具有 `IMPORT SHARE` 权限的新角色。

单击**获取数据**按钮。图 [14-25] 显示了分配角色的机会，该角色应已预先创建。

![](img/521073_1_En_14_Fig25_HTML.jpg)

一张**测试列表**选项卡的截图。在**创建数据库**部分下，**添加角色**下拉菜单被高亮显示。

**图 14-25** — 导入共享并分配 RBAC

如果所选角色没有足够的权限，将出现以下错误。

```
您选择的角色 (SYSADMIN) 无法获取数据。请选择具有 IMPORT SHARE 权限的角色来获取此数据，或联系您的账户管理员。
接受 DATA_EXCHANGE_LISTING 条款的权限不足。
```

一旦 RBAC 权限问题得到解决，将显示图 [14-26] 中的对话框。

![](img/521073_1_En_14_Fig26_HTML.jpg)

一张显示数据源路径、已准备好查询数据的“数据”界面的截图，并带有一个**查询数据**按钮。

**图 14-26** — 查询数据

一个新的浏览器选项卡将打开，其中预先填充了来自列表**使用示例**的示例查询和注释。添加仓库以执行示例查询并执行。



#### 数据交换概览

以下为其他菜单选项。

-   `Shared By My Account` 列出所有已创建的列表，无论是否已发布。
-   `Requests` 列出传入和传出的数据请求及其审批状态。
-   `Reader Accounts` 允许提供方与并非 Snowflake 客户的数据消费者共享数据，且无需消费者成为 Snowflake 客户。更多信息请参阅 `https://docs.snowflake.com/en/user-guide/data-sharing-reader-create.xhtml` 处的文档。

在亲身体验了通过标准列表配置和访问数据交换所提供对象的实践示例后，我将由您自行为用户社区开发数据访问路径，以便他们与已提供的数据集进行交互。

个性化列表的配置步骤与标准列表基本相同，区别在于消费者必须请求访问数据集，而提供方必须批准该请求。这些步骤不言自明。

### Snowflake 市场

既然您已经了解了数据交换——这个供同事、合作伙伴和客户进行协作的内部枢纽，接下来让我们探讨 Snowflake 市场——这个供个人和企业协作的外部枢纽。这是一个全球性的环境，我们的公民科学家可以在其中发现并自助使用可用的数据集。请参考 `https://other-docs.snowflake.com/en/data-marketplace.xhtml#snowflake-data-marketplace` 处的 Snowflake 文档，以及 `www.snowflake.com/data-marketplace/` 处的进一步概述信息。

此时，您可能会问数据交换和 Snowflake 市场有何不同，因此我在此提供一些宽泛的比较。

-   数据交换侧重于封闭的群组，最多支持 20 个参与者账户。Snowflake 市场则面向全球，参与者数量不限。
-   数据交换在方法上具有主题性，专注于单一或有限的主题。Snowflake 市场则采用通用方法，所有主题和话题都可以普遍使用。

数据交换和 Snowflake 市场都在快速发展，其边界和范围正趋于融合与重叠。您将在本章后面看到一个示例。

与数据交换类似，并利用安全直接数据共享功能，组织可以在 Snowflake 市场上创建列表，这是实现无缝数据交换的唯一互联网位置。尽管 Snowflake 市场的范围是外部合作伙伴和消费者，而非像数据交换那样侧重于内部，但其相同的安全性和实时性功能依然保留。

有关加入 Snowflake 市场或请求新数据集的更多信息，请访问 `https://other-docs.snowflake.com/en/marketplace/intro.xhtml#how-do-i-request-new-data-or-data-providers-to-be-added-to-the-data-marketplace`。

Snowflake 声称，来自 160 多个供应商的列表已超过 500 个，截至 2021 年 6 月的六个月内使用量增长了 76%，同时还推出了新的基于使用的购买选项，使消费者能够完全在 Snowflake 市场上进行交易。更多信息，请参阅 `www.snowflake.com/news/snowflake-accelerates-data-collaboration-with-more-than-500-listings-in-snowflake-data-marketplace-and-announces-monetization-in-the-data-cloud/` 处的 Snowflake 新闻。

成为数据提供方需要填写一份在线表格以加入 Snowflake 合作伙伴网络。对于组织来说，此步骤至少需要您的采购、法律和数据治理团队参与，并附带一份关于组织目标的清晰阐述且获得批准的提案。

Snowflake 市场提供标准、样品/购买和个性化数据列表。本探索将实施一个标准数据列表，而个性化数据列表留待您进一步研究。

在撰写本书时，Snowflake 市场正在发生重大变化，其中许多与导航相关。尽管我试图反映最新信息，但进一步的更改可能会使导航过时，但核心数据录入屏幕保持不变。

#### 设置成为提供方

准备就绪后，点击您的登录名，将角色切换为 `ACCOUNTADMIN`。然后点击 `首页 ➤ 数据 ➤ 提供方工作室`，如图 14-27 所示。直接链接为 `https://app.snowflake.com/provider-studio`。

![]()

一个 Snowflake 市场导航选项的截图。提供方工作室在数据菜单下被高亮显示。

图 14-27 Snowflake 市场导航

如果我们的账户未被授权参与 Snowflake 市场，将出现如图 14-28 所示的消息，请联系您的 Snowflake 客户经理，或填写 `https://other-docs.snowflake.com/en/marketplace/becoming-a-provider.xhtml#step-1-submit-a-request-to-join-the-snowflake-data-marketplace` 处的表格。

![]()

一个权限要求选项卡的截图。文本内容为：要管理 Snowflake 数据市场中的列表，请选择具有当前权限的角色，或联系您的账户管理员。

图 14-28 权限被拒绝

假设您的账户已被批准参与 Snowflake 市场，下一步是创建个人资料，如图 14-29 所示。

![]()

一个 Snowflake 数据市场个人资料设置选项卡的截图。文本内容为：将数据发布到 Snowflake 数据市场。下方有一个“设置个人资料”按钮。

图 14-29 设置个人资料

现在我们需要填写个人资料。请注意图 14-30 中所示的字段子集。

![]()

一个创建个人资料选项卡的截图。需要填写的字段有：公司图标、公司名称、公司描述和消费者联系电子邮件。底部的选项有：保存草稿、取消和下一步。

图 14-30 设置个人资料


#### 添加标准数据列表

Snowflake Inc. 要求其运营团队使用 Microsoft Word 格式的内容进行审核和批准，之后才能创建首个数据列表。这是 Snowflake Inc. 的标准做法。

对于所有列表类型（见图 14-31），潜在消费者必须填写联系方式/公司信息来注册其兴趣点。这与数据交换存在重叠之处，因为私有列表可以在 Snowflake Marketplace 上创建，并且从长远来看，数据交换有可能并入 Snowflake Marketplace。在 Snowflake Marketplace 上架列表可享受因使用而产生的积分折扣。

填写完资料后，点击 `下一步`。屏幕上应显示如图 14-31 所示的界面。

![](img/521073_1_En_14_Fig31_HTML.jpg)

创建列表选项卡的截图。下方的查询条件包括：列表的标题是什么，谁可以发现该列表，是市场中的任何人还是仅限指定的消费者；消费者如何访问数据产品，是标准访问、带免费样本的购买还是个性化访问。下方是取消和下一步的选项。

图 14-31 — 列表信息

Snowflake Marketplace 支持三种类型的列表。

*   **标准：** 数据一经发布，所有消费者即可立即访问。
*   **带免费样本的购买：** 付费后可升级为完整数据集。
*   **个性化：** 消费者必须请求访问数据以供后续审批，或者数据与部分消费者账户共享。

创建列表后（未显示，但与创建数据交换列表非常相似），还有一个注意事项。消费分析可能表明数据集发布最好集中于特定区域；因此，我建议在向所有区域发布之前先分析可用数据。

让我们决定列表的发布方式，如图 14-32 所示。选项是在 Snowflake 运营团队批准后自动发布。我们可能更倾向于设置多个列表，并决定协调发布作为市场营销策略的一部分。

![](img/521073_1_En_14_Fig32_HTML.jpg)

发布设置选项卡的截图。发布选项包括自动和手动。此处选择了手动选项。下方是取消和保存的选项。

图 14-32 — 发布设置

#### 访问 Snowflake Marketplace

现在我们看到了通过 Snowflake Marketplace 提供的最新数据集，如图 14-33 所示。您实际看到的内容可能有所不同。

![](img/521073_1_En_14_Fig33_HTML.jpg)

Snowflake Marketplace 内容选项卡的截图，显示了四个不同的公司内容。其中，“按区域划分的 IT 失业数据”和“Insig AI 文件 DB 全球数据”突出显示了个性化部分。

图 14-33 — Snowflake Marketplace 内容

我们立刻就能看出内部数据交换与外部 Snowflake Marketplace 之间的明显区别。这两个列表分别是标准列表和个性化列表，如上所述。

#### 使用 Snowflake Marketplace

仔细查看图 14-33 中所示的标准数据集列表，可以看出已发布数据的市场特性。两者都是示例数据集。

为了获得使用 Snowflake Marketplace 的体验，请点击 `首页 ➤ 市场` 或选择 `提供商`，如图 14-34 所示。

![](img/521073_1_En_14_Fig34_HTML.jpg)

选项卡中突出显示的提供商下拉菜单截图。

图 14-34 — 选择提供商

然后向下滚动并选择 `Snowflake Inc.`，用户界面将刷新以显示图 14-35 所示的内容。

![](img/521073_1_En_14_Fig35_HTML.jpg)

Snowflake Inc. 财务数据选项卡的截图。数据选项卡中突出显示了季度财务报表。

图 14-35 — Snowflake Inc. 财务数据

请注意，内容也可以通过类别和业务需求进行搜索。内容也可以直接从相应的 URL `https://app.snowflake.com/marketplace/listings/Snowflake%20Inc` 访问。您会看到一个或多个已发布的数据集。

选择某个数据集后，会显示一个详细屏幕，类似于消费数据交换内容时看到的屏幕。我认为这个屏幕大家都很熟悉，无需进一步解释。

#### 管理 Snowflake Marketplace

假设所有义务都已履行，并且我们成为 Snowflake Marketplace 已批准数据提供商（`https://spn.snowflake.com/s/become-a-partner`）的请求已获得批准，那么我们现在就可以参与到 Snowflake Marketplace 中。我们的参与可能会因我们提供的数据类型和性质而受到一些限制。

> **注意：** 列表必须始终遵守相关法律和合同义务。我们必须拥有共享数据的法律和合同权利。

与数据共享不同，但和数据交换一样，需要注意出站数据传输费用。与数据交换类似，目前也没有经批准的用于实现 Snowflake Marketplace 功能的命令行方法。

在继续之前，请简要回顾一下我们的意图：配置 Snowflake 账户以将数据发布到 Snowflake Marketplace，并且/或者消费第三方在 Snowflake Marketplace 上共享的数据，如图 14-36 所示。

![](img/521073_1_En_14_Fig36_HTML.jpg)

Snowflake 数据市场示意图由三部分组成。从左到右依次为：行业领域，例如商业、人口统计、天气、健康、SaaS 等；Snowflake 数据市场；您的账户。

图 14-36 — Snowflake Marketplace 拓扑结构


#### 访问数据

要访问数据集，在选择列表时可能需要验证我们的电子邮件地址，如图 14-37 所示。

![](img/521073_1_En_14_Fig37_HTML.jpg)

验证电子邮件地址选项卡的截图。下方文字显示“您的用户账户邮箱已验证。要提交请求，请先检查收件箱以完成账户验证。”下方提供了关闭、更新电子邮件地址和重新发送验证电子邮件的选项。

**图 14-37** — 验证电子邮件

否则，数据应立即可供下载，如图 14-38 所示。待创建的数据库（在此示例中为 `FINANCIAL_STATEMENTS_SHARE`）可以被覆盖；如果这样做，我建议建立一种命名约定，以便于追溯源数据。

![](img/521073_1_En_14_Fig38_HTML.jpg)

导入数据库选项卡的截图。数据库 financial statement share 以及“添加角色”下拉菜单被高亮显示。在下拉菜单下方，显示一个提示：“除 `SYSADMIN` 外，哪些角色可以访问此数据库？”问题中的 `SYSADMIN` 被高亮显示。

**图 14-38** — 导入数据库

`添加角色` 对话框允许 Snowflake 账户中另一个拥有 `IMPORT SHARE` 权限的现有角色访问已导入的数据库。

然后点击 `获取数据`。

如果一切顺利，我们的数据将被导入到一个新数据库中并可随时使用；否则，可能会看到一个错误信息。

![](img/521073_1_En_14_Figa_HTML.jpg)一个错误消息的截图。消息显示“您选择的角色 `SYSADMIN` 无法获取数据。请选择具有导入共享权限的角色来获取此数据，或联系您的账户管理员。权限不足，无法接受数据交换列表条款。”

> **注意**
> 
> 在图 14-38 中，`SYSADMIN` 角色是在浏览器层面（位于用户名下方）设置的。

切换角色并重试，之后我们应该会看到如图 14-39 所示的对话框。

![](img/521073_1_En_14_Fig39_HTML.jpg)

financial statement share 数据库已导入的截图，其数据已准备就绪可供查询。下方的选项是“查询数据”和“完成”。

**图 14-39** — 数据库已导入

点击 `查询数据` 会打开一个新的浏览器界面，显示已导入的数据库，并预填充了示例查询供我们使用。

#### Snowflake Marketplace 总结

Snowflake Marketplace 代表了 Snowflake 开发与交付的一个关键点，它促进了大众科学家快速获取所需数据集到单一账户中，并提供了将数据集变现的机会。参与对 Snowflake 的成功至关重要，而数据集集成的便利性为我们组织创造巨大价值提供了几乎零摩擦的机会。

自动化与 Snowflake Marketplace 的集成需要使用用户界面之外的工具。允许程序化交互，并结合改进的使用度量标准，将有助于促进采用。Snowflake 正朝着这个方向迈出步伐。

### 总结

本章在深入探讨数据共享之前，先概述了其目标，通过解析采用新方法的优势来说明原因。然后，我们使用两个独立的 Snowflake 账户开发了一个简单的数据共享示例，提到了 `ACCOUNTADMIN` 角色的使用，并将权限委托给权限较低的角色需要谨慎。您开始看到共享的强大之处，对象可以添加到共享或从共享中移除，并在消费账户中立即可见。许多账户可以消费单个共享。

利用您新获得的知识，我们实现了一个简单但易于扩展的成本监控方案，将每日仓库消耗成本从一个账户共享到另一个账户，同时引入了 `UDTF` 和用于任务的 `CRON` 调度。对于那些需要在共享前进行复制的场景，我们逐步完成了在账户间复制数据库的过程。

接下来，我们重点介绍了 Snowflake Data Exchange，注意到使用 Snowsight 用户界面进行配置，并通过一个示例演示了如何创建和管理标准数据列表，并指出一旦发布，我们就无法更改列表类型，并且取消发布列表不会删除现有消费者的访问权限。

最后，我们研究了 Snowflake Marketplace，确定了如何访问列表以及如何发布我们组织的列表。该过程与 Snowflake Data Exchange 大致相似，但具有额外的治理功能。



# 索引

## A

- 访问控制
  - 访问模型
  - 为用户分配角色
  - 创建任务
  - 数据库
  - 自主访问控制
  - 终端用户/服务用户
  - 对象创建
  - 概述
  - 拥有者
  - 模式构建
  - 基于角色的访问控制
  - 移除所有对象
  - 角色授权
  - 角色
  - 示例自动化
  - 示例对象/角色布局
  - 模式
  - 搜索路径
  - `SET` 声明
  - 分段数据加载
  - 测试
  - 存储过程
  - 故障排除
  - 仓库
- 账户管理
  - 账户使用情况存储访问最佳实践
  - 数据库/仓库/模式声明
  - 定义
  - 启用
  - 功能需求
  - 角色授权
  - 角色
  - 流/任务
- 活动目录 (AD)
- 活动目录联合服务 (ADFS)
- API 网关
- API 集成
- 应用程序编程接口 (API)
- 假设条件
- 异步监控
  - 账户参数
  - 网络参数
  - 跨域身份管理系统
- 攻击向量
- 身份验证
- `AUTO_INGEST` Snowpipe
  - 配置
  - AWS SQS 通知通道
  - 设置 Snowflake 对象
  - `SQS` 集成
  - 测试
- 自动聚簇
- AWS 管理控制台
- AWS PrivateLink
- AWS 存储集成
- Azure Private Link

## B

- 备份策略
- 自带密钥 (BYOK)
- 内置报表屏幕
- 批量加载方法
- 业务连续性
- 业务键冲突代码 (BKCC)
- 业务模型

## C

- 集中式成本监控
  - 概念模型
  - 成本监控设置
  - 复制
  - 报表数据库设置
- 变更包
- 变更数据捕获 (CDC)
- 无类域间路由 (CIDR)
- 客户端重定向
- 克隆
- 云服务提供商 (CSP)
- 云服务层
  - 访问控制
  - 身份验证
  - 基础设施管理
  - 元数据管理
  - 查询优化器
  - 结果缓存
- 聚簇
  - 自动
  - 识别键
  - JSON
  - 键操作
  - 物化视图
  - 优化压缩
  - 查询
  - 设置
  - 测试数据
  - Snowflake 仓库
  - 并发
  - 查询运行时间/内存溢出
  - 扩展选项
  - 工作负载隔离
- 复合年增长率 (CAGR)
- 条件掩码
- 连接器
- 合同谈判
- 客户错误
- 客户管理密钥 (CMK)
- 自定义角色
- 网络安全

## D

- 数据库复制
- 数据库模式
- 数据库存储
- 数据库视图
- 数据泄露
- 数据捕获
  - 批量加载
  - CDC 管道
  - /content
  - 战略方法
  - 战术方法
  - 滴流式数据加载
- 数据分类
  - 转换为 JSON
  - 定义
  - 部署选定标签
  - 扁平化处理
  - 识别数据语义
  - 半自动化
  - Snowflake 数据库
- 数据加密
- 数据丰富
- 数据交换
  - 访问数据
  - 访问数据交换列表
  - 管理共享数据
  - 管理数据交换请求
  - Snowsight
  - 取消发布列表
- 数据、信息、知识、智慧 (DIKW) 金字塔
- 数据血缘
- 数据管理
  - 自动化标签部署
  - 数据消费
  - 数据保管人
  - 数据隐私
  - 定义
  - 元数据
- 数据操作语言 (DML) 操作
- 数据建模
  - 优势
  - 方法
- 数据管道
  - 批量文件
  - 清理
  - 概念性数据流
  - 概念性端到端数据流
  - 描述
  - ELT/ETL 工具
  - 外部阶段方法
  - 外部表
  - 选项
  - 合作伙伴连接
  - 实时流
  - Snowpipe
  - 参见 `Snowpipe`
  - 时序数据加载
  - 参见 `时序数据加载`
- 数据展示
  - 清理
  - 概念性数据流
  - 数据质量异常
  - 动态数据脱敏
  - 参见 `动态数据脱敏`
  - 丰富
  - 对象标记
    - 参见 `对象标记`
  - 参考数据
    - 参见 `参考数据`
  - 行级安全
  - 基于标签的查询
- 数据保护
  - 备份策略
  - 安全故障保护
  - 时间旅行
- 数据质量异常
- 数据安全
- 数据孤岛
- 数据使用
- Data Vault 2.0
  - 业务键，而非代理键
  - 业务本体
  - 数据表示
  - “直接采用 Kimball” 方法
  - 缺点
  - 要素
  - 预期变化
  - 经验至关重要
  - 因素
  - 哈希冲突
  - 哈希处理
  - 重新哈希
  - 缓慢变化维度 2 模式
  - 数据仓库
  - DV 核心组件
  - 数据仓库表枢纽链接
  - 示例 Data Vault 模式
  - 卫星表
  - 使用
- 维度建模
  - 假设
  - 业务友好型数据模型
  - 数据模型
  - 日期
  - 示例查询
  - 总结
- 直接授权授予
- 直接 UI 加载
- 灾难恢复 (DR)
  - 业务连续性
  - 客户端重定向
  - 故障转移/故障恢复
  - 服务状态
- 自主访问控制
- 动态数据脱敏
  - 条件掩码
  - 注意事项
  - 外部表
  - 外部令牌化
  - 脱敏后的流输出
  - 脱敏后的用户邮箱
  - 真实世界的数据脱敏与行级安全
  - 简单
  - 未脱敏的原始数据

## E

- 端到端连接
- 必要的维护
- 外部阶段
- 外部令牌化
- 抽取、加载和转换 (ELT)
- 抽取、转换和加载 (ETL)

## F

- 安全故障保护
- `FILE FORMAT`
- 更细粒度的方法

## G

- GCP Private Service Connect
- 全局服务层
- 向角色授权

## H

- 处理数据文件
- 哈希碰撞
- 高可用性 (HA)
- 超文本传输协议 (HTTP)
- 超文本传输安全协议 (HTTPS)

## I

- IAM 策略
- 身份与访问管理 (IAM)
- 不可变历史
- 不可变微分区
- 基础设施管理
- 数据摄取
  - AWS 存储集成
  - 外部存储定义
  - IAM 角色与策略创建
  - S3 存储桶
  - 存储集成定义
  - 测试
  - 故障排除
  - 信任关系
  - 将文件卸载写入 S3
    - 文件格式详情
    - 文件格式输出
    - 处理数据文件
    - 加载和卸载数据
      - 参见 `加载和卸载数据`
    - 安全连接
  - Snowflake 与 CSP 互联
    - AWS PrivateLink
    - Azure Private Link
    - GCP Private Service Connect
  - 阶段类型
    - 清理
    - 命名阶段
    - Snowflake 表阶段
    - 用户阶段
- `INNER JOIN`
- 内部阶段
- 国际数据公司 (IDC)
- 国际数据集团 (IDG)
- 物联网 (IoT)
- 互联网协议 (IP) 地址

## J, K

- JavaScript 对象表示法 (JSON)

## L

- Lambda 函数
- 大型供应商应用
- 业务线 (LoB)
- 实时生产系统
- 加载和卸载数据
  - AWS 管理控制台
  - 直接 UI 加载
  - ELT/ETL
  - 托管文件传输
  - SFTP
  - SnowSQL
- 伦敦证券交易所集团 (LSEG)

## M

- 托管文件传输 (MFT)
- 物化视图
  - 自动化
  - 直接查询
  - Firefox
  - JSON 示例
  - 显示 JSON 内容
  - JSON 结构
  - `LATERAL` 和 `FLATTEN`
  - 局限性
- 元数据
- 微分区
- 迁移
- 多集群计算
- 多因子身份验证 (MFA)
- 多区域故障
- 多租户模型

## N

- 美国国家标准与技术研究院 (NIST)
- 网络附加存储 (NAS)
- 网络策略

## O

- 对象授权授予
- 对象标记
  - 多标签值实现
  - 单标签值实现
  - 标签清理
  - 标签识别
  - 标签分类
  - 标签唯一性
- 对象标记自动化
  - 应用标签
  - 自动化监控/怀疑任务
  - 自动化标签部署
  - 检查标签使用情况
  - 设置测试数据
- Okta
- 在线事务处理 (OLTP)
- 组织资产
- 组织功能
- `OUTER JOIN`

## P

- 参数不匹配测试
- 渗透测试
- 定期密钥轮换
- PrivateLink
- 概念验证 (POC)
- Python
- Python Lambda 函数

## Q

- 查询分析

## R

- 读者账户
- 实时流
- 参考数据
  - 补全外部来源的参考数据
  - 内部业务导向的参考数据
  - 监控输出
  - 模式对象
  - 安全视图
  - 测试
  - 将测试文件上传至 S3
  - 验证
- 区域故障
- 关系型数据库管理系统 (RDBMS)
- 复制
  - 云提供商与区域
  - 云提供商/不同区域
  - 云提供商/相同区域
  - 不同云提供商/不同区域
  - 局限性
- 报表即服务 (RaaS)
- REST API
- 基于角色的访问控制 (RBAC)
- 行级安全 (RLS)

## S

- Salesforce 集成
- SAML 追踪器消息
- 示例脚本
- S3 存储桶
- S3 存储桶安全
- 扩展
- 安全连接
- 安全直接数据共享
  - `ACCOUNTADMIN` 角色
  - 应用
  - 概念模型
  - 数据交换
  - 微分区
  - 读者账户
  - 共享前复制
  - `TEST` 数据库
- 安全文件传输协议 (SFTP)
- 安全框架
- 安全态势
  - 告警
  - 攻击向量
  - 首要控制
  - 监控
  - `NIST`
  - 预防
  - 保护
- 半结构化数据
  - 自动化
  - AWS 管理控制台
  - `DIRECTORY`
  - `ENCRYPTION` 地址
  - `FILE FORMAT`
  - 处理大文件
  - JSON
  - 物化视图
    - 直接查询 JSON 内容
    - 局限性
  - 设置事件通知
  - 设置 SQS 队列
  - 变体数据类型
- 无服务器计算
- 共享数据概念模型
- 简单脱敏
- 单可用区故障
- 单点登录 (SSO)
  - ADFS
  - 启用
  - 身份提供商
  - 故障排除
  - 用户
- 单租户模型
- 缓慢变化维度 (SCD) 建模
- Snowflake 与 CSP 互联
  - AWS PrivateLink
  - Azure Private Link
  - GCP Private Service Connect
- Snowflake API 集成
  - API 集成创建
  - API 密钥创建
- Snowflake 架构
- Snowflake 功能
- Snowflake 数据云优势
  - 合规性
  - 控制力
  - 数据安全
  - 数据量
  - 硬件/软件性能
  - 人员配备
  - 云服务提供商
  - 数据交换
  - 数据交换选项
  - 参与标准
  - 特性
  - 业务生命周期
  - 先发优势
  - 未来状态
  - 创新
  - 功能
  - 全球数据网格
  - 全球视角
  - 位置
  - 选项
  - 平台
  - 已发表的研究
  - 平台重构
  - 安全直接数据共享
  - Snowflake 数据交换
  - Snowflake 市场
  - Snowflake 交付数据
  - Snowflake 文档
  - Snowflake 市场
    - 访问数据
    - 内容
    - 数据交换
    - 管理提供商
    - 选择提供商
  - Snowflake 公司财务数据
  - Snowflake 合作伙伴网络
  - 标准数据列表
- Snowflake 管道对象
- Snowflake 资源配备
- Snowflake 角色层次结构
- Snowflake 安全选项
  - 网络策略
  - 限制数据卸载
  - 未经授权的数据卸载
- Snowflake 服务
  - 账户
  - 云服务层
  - 数据库存储
  - 版本
  - 全局服务层
  - 高可用性
  - 组织
  - 补丁/维护
  - 资源配备
  - 试用账户
- Snowflake 特定安全功能
- Snowflake 提供的角色
- Snowflake VPC 信息
- Snowgrid
- Snowhouse
- Snowpipe
  - `ALTER PIPE` 响应
  - `AUTO_INGEST`
  - 配置
  - AWS SQS 通知通道
  - 设置 Snowflake 对象
  - `SQS` 集成
  - 测试
  - 检查管道状态
  - 清理
  - 注意事项
  - 复制历史记录
  - 概述
  - REST API
  - Snowflake 管道对象
  - Snowpipe 自动摄取
- SnowSQL
- 软件开发生命周期 (SDLC)
- 存储
  - 克隆
  - 聚簇键
  - 约束
  - 索引
  - 物化视图
  - 微分区
  - 选项
  - 平台/方法
  - 共享
  - 阶段
- 存储区域网络 (SAN)
- 流
- 压力测试
- 结构化查询语言 (SQL)
  - API 网关端点创建
  - API 网关代理安全
  - API 集成自动化
  - AWS IAM 角色创建
  - 清理
  - 部署 Lambda 镜像
  - 外部函数
  - IAM 策略分配
  - 调用 Lambda 镜像
  - Lambda 调用
  - 监控
  - Python Lambda 函数创建
  - 远程服务
  - Snowflake API 集成
    - API 集成创建
    - API 密钥创建
  - Snowflake 外部函数创建
  - Snowflake VPC 信息
  - 追踪
  - 模板
  - 故障排除
  - 信任关系
- 主题专家 (SME)
- 超级用户权限
- 同步监控
  - 事件历史
  - 保留
  - 移除所有对象
  - 时间旅行
- 跨域身份管理系统 (SCIM)
- 系统迁移

## T

- 目录表 (TOC)
- 基于标签的查询
- 标签分类
- 时序数据加载
  - `AUTO_REFRESH` 选项
  - 清理
  - 核心对象
  - 目录刷新
  - 设置
  - 测试用例
  - Snowpipe
  - 流
  - 时序管道自动化
  - 测试
  - 测试文件操作
  - 加载
  - 结果
- 时序管道
  - 应用对象
  - 应用结果
  - 自动化目标
  - Snowflake 调度组件
  - SQL 语句
  - 测试
- 租户模型
  - 账户管理
  - 默认角色
  - 多租户
  - 单租户
- 第三范式 (3NF)
  - 假设
  - 核心数据库设计
  - 数据库结构
  - 反规范化
  - 自然键
  - 示例物理数据模型
  - Snowflake 总结
  - 代理键
- 第三方工具
- 时间旅行功能
- 跟踪使用情况
  - 访问历史
  - 数据共享使用情况
- 滴流式数据加载方法

## U

- 统一资源定位符 (URL)
- 非结构化数据
  - AWS Lambda
  - AWS Lambda 基本信息
  - CloudWatch
  - 错误示例
  - 示例输出文件内容
  - 抽取
  - 文件准备
  - 集成方法
  - JSON 文件
  - Lambda 函数
  - 映射到 JSON
  - 故障排除
- 非结构化文档
- 用户自定义函数 (UDTF)

## V

- 验证
- 虚拟机故障
- 虚拟私有云 (VPC)
- 虚拟仓库
  - 缓存
  - 监控
  - 查询处理
  - 查询分析
  - 扩展
  - 服务器配置
  - 单仓库并发
  - 利用率

## W, X, Y, Z

- 仓库扩展
