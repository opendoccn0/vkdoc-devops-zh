# 下一代 XML 正则语言 (RELAX NG)

W3C 发布 XSD 第一版后不久，OASIS 发布了 RELAX NG 标准。RELAX NG 具有与 XSD 相似的目标。与 XSD 一样，RELAX NG 模式是一个 XML 文档，但 RELAX NG 也有一种非基于 XML 的紧凑形式。这种紧凑形式因其可读性而广受欢迎。OASIS 于 2002 年发布了紧凑形式的规范⁵⁵。巴科斯-诺尔范式 (BNF)⁵⁶ 产生式和正则表达式影响了紧凑的 RELAX NG 形式。这种紧凑形式可以与 RELAX NG 的 XML 形式相互转换，且信息不会丢失。

___________

⁵² [www.w3.org/TR/2001/REC-xmlschema-1-20010502/](http://www.w3.org/TR/2001/REC-xmlschema-1-20010502/)

⁵³ [www.w3.org/TR/xmlschema-1/](http://www.w3.org/TR/xmlschema-1/)

⁵⁴ [www.w3.org/TR/xmlschema11-1/](http://www.w3.org/TR/xmlschema11-1/)

⁵⁵ [www.oasis-open.org/committees/relax-ng/compact-20021121.html](http://www.oasis-open.org/committees/relax-ng/compact-20021121.html)

⁵⁶ 对于不熟悉 BNF 的读者，维基百科在 [`en.wikipedia.org/wiki/Backus%e2%80%93naur_Form 于 2012-05-14 检索`](http://en.wikipedia.org/wiki/Backus%e2%80%93naur_Formretrieved2012-05-14) 提供了一个有用的摘要。维基百科很有用，但并非权威。

RELAX NG 和 XSD 是指定 XML 文档允许的元素和结构的两种可选方式，但它们并不完全等同。两者各有优势。RELAX NG 依赖于 XSD；它允许实现定义自己的数据类型，但大多数实现仍依赖于 XSD 数据类型。

XSD 功能强大且富有表现力，但也难以阅读和理解。许多开发者更喜欢使用可读性更强的 RELAX NG 语法，尤其是其紧凑形式。近期的标准倾向于同时使用紧凑的 RELAX NG 和 XSD 来表达模式，以满足偏好简单形式的开发者⁵⁷。尽管 XSD 简单，但在开发工具制造商中仍然拥有更广泛的接受度。市面上可用的 XSD 解析器和验证器比 RELAX NG 更多，并且普遍缺乏从 RELAX NG 自动生成接口代码的工具。然而，人们对 RELAX NG 的兴趣似乎在上升，这种情况可能会改变。

