# 通用资源编号 (URN)

URN 是一种特殊的 URI 方案，在 IANA 中注册了近 50 个子方案。³⁴ URN 是对象的持久、位置无关且精确的名称。一个 URN 示例是 Figure 10-4 中显示的 ISBN URN。

URN 路径部分在第二个冒号之后的语法由子方案的 RFC 指定。例如，RFC 3187³⁵ 描述了如何使用 ISBN 作为 URN，并引用 NISO/ANSI/ISO 2108:1992 作为 ISBN 的权威标准。RFC 3187 讨论了 ISBN 的确切含义以及从 ISBN 推导出书目信息的方法。它还讨论了何时需要对 ISBN 进行编码以满足 URI 通用语法要求。³⁶ RFC 3187 还定义了 ISBN 的词汇等价性，规定在比较两个 ISBN URN 之前，必须删除所有连字符，并且任何出现的字母`X`都必须转换为大写。

其他 URN 子方案与 ISBN 类似。IETF 为 IETF 文档定义了一个 URN 子方案。在这种情况下，RFC 2648 完全定义了 IETF URN。³⁷ 最近，开放网格论坛（OGF）在 RFC 6453 中为其文档请求了一个 URN 子方案。³⁸ 该 RFC 与 RFC 2648 非常相似。

