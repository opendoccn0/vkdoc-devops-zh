# 由于资产归属于创建它们的角色，因此创建资产的用户仍需考虑其在会话中设置了哪个主要角色。让我们通过一个例子来说明。在这个例子中，我们将使用一个名为 `revenue_accounting` 的模式，该模式有一个具有写入权限的 `revenue_accounting_analyst` 角色。我们的用户还有一个 `finance_analyst` 角色，可用于在 `finance` 模式中创建表。我们还可以假设已为用户启用了次要角色。`finance_analyst` 角色在 `revenue_accounting` 模式上没有任何权限。我们可以在图 8-3 中直观地看到这一点。

![](img/index-113_1.png)

## 第 8 章 次要角色

***图 8-3.** 用户 `USER_1` 拥有对 `revenue_accounting_analyst` 和 `finance_analyst` 角色的访问权限*

现在，我们将使用 `finance_analyst` 角色在 `finance` 模式中创建一个表，该表从 `revenue_accounting` 模式的 `line_items` 表中提取数据。

```
USE ROLE finance_analyst;

CREATE TABLE finance.revenue_items AS (
  SELECT *
  FROM revenue_accounting.line_items);
```

我们需要使用 `finance_analyst` 角色来完成此操作，因为 `revenue_accounting` 角色在 `finance` 模式上没有写入权限。由于我们启用了次要角色，用户能够利用 `revenue_accounting` 角色的权限从 `revenue_accounting` 模式中选择数据。

因为写入访问仍然使用主要角色，所以我们无需担心强制执行正确的对象所有权。当启用次要角色时，Snowflake 会强制用户在创建对象时，使用具有足够权限的主要角色。

#### 禁用次要角色

在上一节中，我提到次要角色很容易设置，并且我鼓励数据团队进行尝试，因为如果它们不适合组织，也很容易禁用。要禁用次要角色，我们需要为所有用户禁用它们，并在任何启用次要角色的集成上禁用它们。要为用户禁用次要角色，请对每个单独的用户运行以下查询：`ALTER USER <USERNAME> UNSET DEFAULT_SECONDARY_ROLES;`

这可以通过 Python 连接器以编程方式完成。下一步是在使用该功能的每个集成上禁用次要角色。

```
ALTER SECURITY INTEGRATION <INTEGRATION_NAME> UNSET OAUTH_USE_SECONDARY_ROLES;
```

在账户上禁用次要角色所需的工作量非常少，启用它们同样简单。这使得尝试此功能变得简单、省力且风险低。

#### 要点总结

次要角色对于技术团队成员和非技术团队成员来说都是一大福音。Snowflake 会在后台使用次要角色，使我们能够专注于其他事情，而不是角色维护和教导用户如何使用角色。次要角色最大的优势体现在终端用户使用的可视化工具上。当我们使用次要角色时，这些用户不需要知道角色是什么，为他们创造了更愉快、更无缝的体验，使他们能够专注于工作的核心方面。

- 次要角色通过组合所有可用的权限，简化了基于角色的访问控制（RBAC）流程。
- 拥有许多角色或进行跨职能工作的组织从次要角色中获益最多。
- 写入权限取决于用户的当前主要角色；用户需要使用具有写入权限的角色来创建资产。
- 次要角色可能会导致日志记录混淆；即使主要角色没有数据集的访问权限，它也会被记录。
- 启用此功能所需的工作量非常少，禁用它也同样简单，这使得尝试次要角色变得容易且风险低。

在下一章中，我们将介绍角色继承，它可以提供与次要角色类似的一些好处。

