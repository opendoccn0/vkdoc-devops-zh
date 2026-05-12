# Schematron

Schematron 是一种用于 XML 的模式验证语言，它基于与 XSD 或 RELAX NG 不同的原理。前两种语言是描述符合模式的 XML 文档中允许哪些内容的语法。而 Schematron 是一种基于规则的语言，它规定了符合模式的 XML 文档必须遵守的规则。因此，一个只有少量规则的 Schematron 模式将接受任何使用有效 XML 实体构建的文档，只要这些规则未被违反。相反，XSD 指定了一组有限的元素、属性和结构，并且只接受那些使用这些有限实体构建的文档，不接受其他任何内容。因此，XSD 或 RELAX NG 模式能接受的内容越多，模式就越大⁵⁸。Schematron 模式能接受的内容越多，模式反而越小。

Schematron 规则可以使用 XPATH⁵⁹ 指定基于多个元素和属性组合的约束。组合约束在 XSD 中表达起来更受限制且更困难。Schematron 已被实现为一种 XSLT 转换，并且经常与 XSD 结合使用⁶⁰。

___________

⁵⁷ 请参见目前正在进行的 OASIS 云应用拓扑与编排规范 (TOSCA)，地址为 [`docs.oasis-open.org/tosca/TOSCA/v1.0/csd02/TOSCA-v1.0-csd02.doc`](http://docs.oasis-open.org/tosca/TOSCA/v1.0/csd02/TOSCA-v1.0-csd02.doc.)。附录 C 使用紧凑的 RELAX NG；附录 D 使用 XSD。TOSCA 是一个重要的新兴云标准，将在下一章讨论。

⁵⁸ XSD 有 `xs:any` 可以放弃 XSD 语法检查，但 XSD 模式用于检查合规性的结构越多，模式就会变得越大。

⁵⁹ XPath 是一种本书未涵盖的 XML 语言。XPath 构造指向 XML 文档中的节点。参见维基百科 [`en.wikipedia.org/wiki/XPath`](http://en.wikipedia.org/wiki/XPath) 获取一般性但非权威的介绍。 [www.w3.org/TR/xpath20/](http://www.w3.org/TR/xpath20/) 是权威的，但可读性较差。

Schematron 是一个 ISO 标准，即 ISO/IEC 19757-3:2006(E)⁶¹。

