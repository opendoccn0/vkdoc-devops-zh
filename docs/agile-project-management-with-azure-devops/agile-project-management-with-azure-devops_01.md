# 使用 Azure DevOps 进行敏捷项目管理

概念、模板与度量标准

—

约阿希姆·罗斯伯格

**使用 Azure DevOps 进行敏捷项目管理：概念、模板与度量标准**

约阿希姆·罗斯伯格

瑞典，孔斯巴卡

ISBN-13 (平装): 978-1-4842-4482-1  
ISBN-13 (电子版): 978-1-4842-4483-8  
[`doi.org/10.1007/978-1-4842-4483-8`](https://doi.org/10.1007/978-1-4842-4483-8)

版权所有 © 2019 约阿希姆·罗斯伯格

本作品受版权保护。出版商保留所有权利，无论涉及全部或部分材料，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理形式的复制权，以及传输或信息存储与检索、电子改编、计算机软件或现在已知或未来开发的类似或不类似方法的权利。

本书中可能出现的商标名称、标识和图片。我们不会在每个商标名称、标识或图片出现时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图片，以造福商标所有者，且无意侵犯商标权。

本出版物中对商品名称、商标、服务标记及类似术语的使用，即使未明确标识，也不应被视为对它们是否受所有权保护的看法。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书内容不作任何明示或暗示的保证。

Apress Media LLC 董事总经理：Welmoed Spahr  
收购编辑：Joan Murray  
开发编辑：Laura Berendson  
协调编辑：Jill Balzano  
封面图片由 Freepik 设计 (www.freepik.com)

由 Springer Science+Business Media New York 向全球图书贸易分销，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加州有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家 **特拉华州** 公司。

有关翻译信息，请发送电子邮件至 rights@apress.com，或访问 http://www.apress.com/rights-permissions。

Apress 书籍可批量购买，用于学术、企业或促销用途。大多数书籍也提供电子版和许可证。更多信息，请参考我们的印刷和电子书批量销售网页：http://www.apress.com/bulk-sales。

本书作者引用的任何源代码或其他补充材料，读者可通过书籍产品页面在 GitHub 上获取，产品页面位于 www.apress.com/9781484244821。

如需更详细信息，请访问 http://www.apress.com/source-code。

采用无酸纸印刷

*献给我的孩子，Amelie 和 Eddie。*  
*永远爱你们。*

## 目录

关于作者 �������������������������������������������������������������������������������xiii

关于技术审校 ������������������������������������������������������������������������xv

引言 ��������������������������������������������������������������������������������������xvii

第 1 章： 应用程序生命周期管理简介 �����������1

ALM 流程的各个方面 ����������������������������������������������������������������������������������2



审视 ALM 的四种视角

SDLC 视角

服务管理或运维视角

APM 视角

统一视角

传统 ALM 的三大支柱

可追溯性

高级流程自动化

开发进度的可见性

ALM 工具与概念简史

ALM 1.0

ALM 2.0

ALM 2.0+

DevOps

Azure DevOps 简介

总结

v

目录

第 2 章：Azure DevOps 概览

ALM 概览

Azure DevOps 概览

Team Foundation Server

流程模板

Visual Studio 2017 版本

Azure DevOps

Microsoft Office

IDE 集成

可追溯性

Azure DevOps 工作项跟踪系统

可见性



