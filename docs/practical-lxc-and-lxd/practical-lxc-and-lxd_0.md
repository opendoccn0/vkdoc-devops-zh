
![A978-1-4842-3024-4_CoverFigure.jpg](img/A978-1-4842-3024-4_CoverFigure.jpg)

Senthil Kumaran S.  
实用 LXC 与 LXD  
用于虚拟化和编排的 Linux 容器

![A441185_1_En_BookFrontmatter_Figa_HTML.png](img/A441185_1_En_BookFrontmatter_Figa_HTML.png)

本书作者引用的任何源代码或其他补充材料，读者均可通过 GitHub 在本书的产品页面上获取，该页面位于 [`www.apress.com/978-1-4842-3023-7`](http://www.apress.com/978-1-4842-3023-7)。如需更详细信息，请访问 [`http://www.apress.com/source-code`](http://www.apress.com/source-code)。

ISBN 978-1-4842-3023-7  
电子书 ISBN 978-1-4842-3024-4  
[`doi.org/10.1007/978-1-4842-3024-4`](https://doi.org/10.1007/978-1-4842-3024-4)

美国国会图书馆控制编号：2017953000

© Senthil Kumaran S. 2017  
本作品受版权保护。出版商保留所有权利，涉及全部或部分材料的翻译、重印、插图复用、朗诵、广播、微缩复制或以任何其他物理形式的复制、传输或信息存储与检索、电子改编、计算机软件，或目前已知或未来开发的任何相似或不同方法。

本书中可能出现的商标名称、徽标和图片。我们未在每次出现商标名称、徽标或图片时使用商标符号，而是仅以编辑方式使用这些名称、徽标和图片，以维护商标所有者的利益，且无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标注，也不应被视为对其是否受所有权保护的立场表达。

尽管本书出版时的建议和信息据信真实准确，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书内容不作任何明示或暗示的担保。

采用无酸纸印刷  
本书全球图书发行业务由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。  
Apress Media, LLC 是加利福尼亚有限责任公司，其唯一成员（所有者）为 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是特拉华州公司。

献给我的父亲，他教会了我“B.B. Roy of Great Britain Has a Very Good Wife.”

## 致谢

在过去的 5 年中，我几乎从项目初期就一直参与 Linaro 自动化验证架构（`LAVA`）项目。在 `LAVA` 项目中引入 Linux 容器（`LXC`）解决了许多难以处理或复杂的用例。我在 `LAVA` 中使用 `LXC` 获得的经验是撰写本书的主要原因。

我要感谢 Linaro Ltd. 的 `LAVA` 项目负责人 Neil Williams，当我在提出撰写本书的想法时，他给了我支持。Steve McIntyre 立即接受了担任本书技术审阅者的邀请，他以非凡的细心和投入提供了许多重要的技术建议，使本书得以形成今天的面貌。我还要感谢 Stephane Graber 关于该主题的精彩文档，正是通过这些文档，我开始学习 `LXC` 和 `LXD`。

感谢 Apress 收购编辑 Nikhil Karkal，他从选择本书的主题/创意开始，就给予我机会和完全的自由。来自 Apress 的 Matthew Moodie 和 Prachi Mehta 帮助我规划和组织了各章节，并为按计划实现本书发挥了关键作用。

我要感谢我的家人和朋友，他们是我在人生道路上追求目标的主要鼓励来源。特别感谢我的妻子，她虽出身医学背景，却仍然耐心倾听我（通常在深夜）关于 Linux 容器的无尽絮叨，以及我对本书每一个字句的叙述。


