# 第 8 章 Azure DevOps 与 TFS 中的敏捷项目管理

如图 8-10 所示，默认情况下有八个不同的 `Azure DevOps` 组：

- **`Build administrators`**（生成管理员）：该组成员拥有项目的生成权限。成员可以管理测试环境、创建测试运行以及管理生成。
- **`Contributors`**（参与者）：该组成员可以为项目做贡献。这意味着他们可以添加、修改和删除代码；以及创建和修改工作项。默认情况下，创建团队项目时创建的团队组会被添加到此组中。因此，你添加到团队中的任何用户都将成为该组的成员。
- **`Endpoint administrators`**（端点管理员）
- **`Endpoint creators`**（端点创建者）
- **`Project administrators`**（项目管理员）：该组成员可以管理团队项目。但是，他们不能创建项目。
- **`Project valid users`**（项目有效用户）：该组成员有权访问 `Azure DevOps`。此组自动包含已添加到 `Azure DevOps` 中任何位置的所有用户和组。你无法修改此组的成员身份。
- **`Readers`**（读者）：该组成员可以查看项目，但不能修改。
- **`Release administrators`**（发布管理员）：该组成员可以执行发布管理的所有操作。

你可以为这些组和团队成员设置各种权限。

