# 巧克力、乐高与 Scrum 游戏：DevOps 入门指南

达娜·皮拉耶娃

![A434321_1_En_BookFrontmatter_Figa_HTML.png](img/A434321_1_En_BookFrontmatter_Figa_HTML.png)

本书作者引用的任何源代码或其他补充材料，均可通过本书产品页面供读者下载，网址为 [`www.apress.com/9781484225646`](http://www.apress.com/9781484225646)。 如需更多详细信息，请访问 [`http://www.apress.com/source-code`](http://www.apress.com/source-code)。

ISBN 978-1-4842-2564-6  
e-ISBN 978-1-4842-2565-3  
DOI 10.1007/978-1-4842-2565-3  
美国国会图书馆控制编号：2017931098

© 达娜·皮拉耶娃 2017

本作品受版权保护。 出版商保留所有权利，无论是全部还是部分材料，特别包括翻译、重印、重用插图、朗诵、广播、以缩微胶卷或任何其他物理方式复制，以及信息存储与检索、电子改编、计算机软件，或现在已知或将来开发的任何类似或不同方法的权利。

本书中可能出现商标名称、标识和图像。 对于商标名称、标识或图像的每次出现，我们不使用商标符号，而仅以编辑方式使用这些名称、标识和图像，以维护商标所有人的利益，并无意侵犯商标权。 在本出版物中使用商品名称、商标、服务标志和类似术语（即使未明确标识为如此）不应被视为对其是否受所有权约束的意见表达。

尽管本书中的建议和信息在出版时被认为是真实和准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。 出版商对本书所含材料不作任何明示或暗示的保证。

印刷在无酸纸上

本书通过 Springer Science+Business Media New York 向全球图书贸易发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。 电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。 Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。 SSBM Finance Inc 是一家特拉华州公司。

献给我永远的挚爱——乐高、游戏和星球大战顾问：我的女儿艾丽卡。 感谢你的好奇心、玩心、爱和创意。

## 关于作者

达娜·皮拉耶娃拥有 17 年的行业经验，曾担任 Java 开发人员、架构师、DBA 经理、Scrum Master 和敏捷教练，涉足 IT 的不同领域。

达娜持有莫斯科国立技术大学“斯坦金”的机器人学与机电一体化硕士学位，以及 Scrum Alliance 颁发的 CSM、CSPO 和 CSP 认证。 她在国际范围内就多种主题发表演讲：DevOps 文化、用户故事映射、与分布式团队有效协作，以及设计和引导敏捷游戏。

达娜乐于在敏捷社区中发挥积极作用，在敏捷 20xx 大会中担任志愿者，并作为提交教练和评审员协助由 Agile Alliance 和 Scrum Alliance 组织的会议。

达娜是 NYC Scrum 用户组、Play4Agile 北美和 Agile Coach Camp US 2017 的联合组织者之一，也是纽约市 Big Apple Scrum Day 社区会议的创始人。

![A434321_1_En_BookFrontmatter_Figb_HTML.jpg](img/A434321_1_En_BookFrontmatter_Figb_HTML.jpg)

## 致谢

我要感谢所有在 SGNOLA、SGBER、多伦多敏捷与软件大会、敏捷日 2015、XP2015 和敏捷 2015 上参与“巧克力、乐高与 Scrum”游戏的人们——你们的积极参与、热情、反馈和创意激励我不断完善这个游戏。 你们的询问以及将游戏带回各自组织的兴趣，说服我开始了写作。

特别感谢 Bryan Beecham 合作开发了这个游戏的第一个版本，并在新奥尔良全球 Scrum 大会（SGNOLA）上与其首次公开亮相期间与我共同引导。

Mark Van Bezel、Andy Mutton、Jaya Shrivastava、Charlles Pinon——感谢你们在柏林全球 Scrum 大会上体验了这个游戏，并与我分享你们的想法和时间，重新梳理和回顾了玩家的体验。

Play4Agile 2015 值得单独提一笔——与来自世界各地的敏捷游戏专家一起进行游戏测试的机会是无价的。 Omar Bermudez、Ellen Grove、Udo Wiegärtner、Falk Kühnel、Roland Schöler——谢谢你们！ Ari-Pekka Lappi、Antti Kirjavainen——没有你们非常彻底和坦诚的反馈，以及你们在那里与我分享的游戏改进想法，这个游戏就不会是现在这个样子。

在布拉格 Scrum 大会上的对话和汇报带来了更多想法，并帮助进一步改进了游戏。 为此感谢 Alexander Kylburg 和 Bernie Maloney！

感谢我的 Leanpub 读者将这个游戏带回你们的组织。 我喜欢回答你们的问题，阅读你们的成功故事，并了解最适合你们的游戏修改方案！

Laura M. Powers 和 Bernie Maloney，你们俩都是真正了不起的人。 我非常感谢你们随时准备介入并在需要时提供帮助。 你们重新调整优先级并对本书的技术评审提供支持的能力产生了巨大的影响！ Bernie，感谢你展示了技术评审对一本书的巨大价值。 你对每个章节详细且有条理的评审、发现的不一致之处以及分享的想法，为本书进行了最后的润色，并使其更加出色。

感谢 Steve Anglin、Mark Powers 以及 Apress 的编辑团队在 Leanpub 上发现这本书，并感谢你们在出版过程中给予的所有帮助和指导。

最后但同样重要的是，感谢我最亲爱的家人——我的丈夫 Alex Indman 和我的女儿 Erica，感谢你们支持我那些疯狂的抱负和想法，成为第一批读者、第一批玩家和我的共鸣板。 感谢你们给予我实验的自由，并一直支持着我！



