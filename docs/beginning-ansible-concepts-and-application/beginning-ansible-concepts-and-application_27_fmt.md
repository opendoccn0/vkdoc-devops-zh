# 13. 无限可能的世界

恭喜你。你已经创建了一个功能完备的 WordPress 网站，并且可以使用 Ansible 重复部署。你可以销毁所有基础设施，并通过单个命令随意重新创建。它由两个后端 Web 服务器、一个数据库和一个负载均衡器组成。它通过 HTTP 和 HTTPS 两种方式提供网站服务，你的密钥也由 Ansible Vault 安全保护。你现在已经掌握了构建清单、管理变量和使用过滤器、构建配置、使用强大的 Jinja2 编写模板化配置文件、控制执行流程、使用标签包含或排除任务、构建可复用的角色，以及使用保险库保护敏感内容等知识。这是一个相当全面的列表。你现在已经具备了所有基础知识，可以成功理解现有 Playbook、修改它们，并从头开始自行开发。

你使用了一些 Ansible 的常见核心模块来配置和管理你的服务器。你在构建这个项目过程中所掌握的技能具有很强的可迁移性，Ansible 确实提供了一个无限可能的世界。凭借你在本书中积累的基础知识，你应该能够快速轻松地开始使用更多 Ansible 模块（共有数千个），同时也能扩展我们已学过的核心模块的使用范围。

在本章中，我们将介绍一些资源，这些资源将为你后续的学习之旅提供有用的方向，让你一窥未来可能实现的功能，并提供一些实用的下一步行动指南。

## 使用文档

Ansible 的文档堪称典范。它是你扩展 Ansible 知识和技能旅程中最宝贵的信息来源之一。

你可以在 [docs.ansible.com/ansible](http://docs.ansible.com/ansible) 以及通过命令行工具 `ansible-doc` 找到这些文档。

### 网站社区文档

我们建议使用社区文档来发现有哪些 Ansible 模块以及如何使用它们。一个很好的起点是位于以下地址的“集合索引”：

[`https://docs.ansible.com/ansible/latest/collections/`](https://docs.ansible.com/ansible/latest/collections/)

在这里，你将找到一个按类别分组的模块集合列表。例如，如果你大量使用 Amazon AWS 并希望通过 Ansible Playbook 管理其基础设施，你将找到 `amazon.aws` 集合。

这个集合包含多个针对 AWS 各种服务的 Ansible 模块；以下是一些例子：

*   `ec2` – 创建、终止和管理 EC2 实例的生命周期

*   `ec2_elb` – 管理 AWS 弹性负载均衡器的配置

*   `s3_bucket` – 在多个云平台提供商上创建、管理和销毁 S3 存储桶

另一种查找模块的好方法是使用搜索框，尤其是在你已经知道要查找的模块名称时。例如，我们在本书中已经接触过 `template` 模块。该模块还有更多可用选项，例如设置生成文件的所有权和权限、覆盖更改、换行符的写入方式等。

### `ansible-doc` 工具

另外，你可能经常在终端中编写 Ansible Playbook。在这种情况下，你可能更倾向于直接从终端查阅文档。这类似于使用 `man` 手册页。

要查找特定模块的文档，此处我们将查看 `haproxy` 模块。这和我们很相关，因为我们刚刚构建了一个 HAProxy 负载均衡器。让我们使用 `ansible-doc` 来了解如何使用这个模块：

```
> ansible-doc haproxy
```

这将为你展示完整的文档页面，就像在 [docs.ansible.com](http://docs.ansible.com) 上显示的那样，内容包含：

1.  该模块的功能

2.  该模块接受的选项及其影响

3.  注意事项

4.  作者信息

5.  示例

请注意示例部分。它们非常详尽且文档完善。这很可能是理解给定模块的用例以及如何在你的环境中快速上手的最快捷、最简单的方法。

## Ansible Galaxy

`Ansible Galaxy` 可以成为您编写剧本过程中至关重要的一部分。`Galaxy` 提供了预制的打包模块（`roles`）和集合，这些集合扩展了 `Ansible` 所提供的内容，供您在剧本中使用。本章前面部分，您在 `Ansible` 文档中已经接触过“集合”这个术语。一个集合可以为您提供新的清单源、附加模块、以及多个角色和剧本，功能非常强大。事实上，我们之前已经讨论过一些集合：`amazon.aws` 就是一个可通过 `Ansible Galaxy` 获取的集合；请参阅 [`https://galaxy.ansible.com/amazon/aws`](https://galaxy.ansible.com/amazon/aws)。

有些集合会随 `Ansible` 包一同安装。您可以在 [`docs.ansible.com`](http://docs.ansible.com) 上找到它们。然而，还有数千个集合可通过 `Ansible Galaxy` 获取，并且可以轻松安装和使用。

要查看当前已安装的集合列表：

```
ansible-galaxy collection list
```

在这个列表中，您很可能会看到许多与之前在 `Ansible` 文档网站上浏览过的集合相匹配的集合（具体取决于 `Ansible` 的安装方式），例如 `amazon.aws`。这些集合默认已安装，并可在您的剧本中直接使用。

要通过 `Ansible Galaxy` 安装新集合，您首先需要在 [`galaxy.ansible.com`](http://galaxy.ansible.com) 上搜索可用的集合——实际上有成千上万个可供选择。我们建议使用那些来自信誉良好来源、且拥有大量下载量的集合。首先，找到一个能满足您需求的集合。在本示例中，我们将使用 `onepassword.connect`。这个集合提供了模块和插件，用于从 `Ansible` 与 `1password` 直接交互。这对于存储生成的密码，或者以自动化方式检索密码并部署到服务中非常有用。安装命令很简单：

```
ansible-galaxy collection install onepassword.connect
```

现在，您就可以像使用 `Ansible` 内置或预提供的任何集合一样，在您的 `ansible` 剧本中使用该集合的模块、插件和角色了。需要注意的一点是，您应该使用集合的全限定名称来引用它。全限定名称由 `<命名空间>.<名称>.<模块>` 组成。例如，当使用 `onepassword.connect` 提供的模块时，命名空间是 `onepassword`，名称是 `connect`，用于创建账号的模块是 `generic_item`，用于检索信息的模块是 `item_info`。

考虑到这一点，下面是创建新密码的方法：

```
- name: 在 1password 中创建新密码
  onepassword.connect.generic_item:
    vault_id: "some_vault_id"
    title: "我的超级秘密密码"
    state: present
    fields:
      - label: 密码
        value: "MySuperSecurePassword"
        field_type: concealed
    no_log: true
```

如果在整个剧本中要重复使用这些模块，您可能希望将集合的命名空间“导入”到剧本中。这样，您就可以仅使用模块的名称来调用它，例如 `generic_item`。为此，请在定义任务之前添加一个名为 `collections:` 的 `YAML` 列表，例如：

```
- hosts: all
  collections:
    - onepassword.connect
  tasks:
    - name: 在 1password 中创建新密码
      generic_item:
```

## 有用的集合

您可能已经意识到，`Ansible` 拥有海量的模块、角色和插件，几乎可以实现您能想到的任何功能。我们几乎从不需要解决那些尚未被打包成整洁集合供我们使用的问题——这对于快速搭建和运行基础设施来说是个好消息。

在表 13-1 中，我们列出了一些您可能会感兴趣的常用集合，希望能为您深入学习配置管理世界打开一扇门。

**表 13-1** 有用的 Ansible 集合

| 名称                | 详情                                                                                                                                                     |

| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |


| `community.crypto`  | 创建、修改和撤销各种类型的加密密钥，例如 `SSH`、`OpenSSL` 和 `LUKS` 加密                                         |

| `amazon.aws`        | 一系列插件，用于提供清单源和查找功能，以及用于管理各类 `AWS` 资源的模块，例如 `ELB`、`VPC`、`S3` 等。 |

| `azure.azcollection`| 类似于 `AWS`，但针对 `Microsoft Azure`                                                                                                                |

| `google.cloud`      | 类似于 `AWS`，但针对 `Google Cloud`                                                                                                                  |

| `cisco.*`           | 用于管理各类 `Cisco` 设备（包括 `ASA`、`IOS`、`NXOS`）配置的模块                                                         |

| `community.grafana` | 用于与 `Grafana` 仪表板、用户和团队进行交互的插件和模块。提供将 `Ansible` 事件作为图表注释发送的能力               |

| `kubernetes.core`   | 用于将 `K8s` 作为 `Ansible` 的清单源、查询 API 以及管理集群和对象的插件                                              |

| `community.docker`  | 通过 `Ansible` 管理 `docker` 镜像、网络、卷和容器，以及 `docker-swarm` 节点                                                   |

| `community.mysql`   | 创建和管理 `MySQL` 数据库、用户授权、复制和配置                                                                          |

| `community.postgresql`| 类似于 `MySQL`，但针对 `PostgreSQL`                                                                                                                 |

| `community.windows` | 用于管理 `Windows` 节点（包括 `Active Directory`、`DHCP`、`IIS`、`磁盘管理` 等）的模块集合                                |

## 获取帮助

`Ansible` 的错误消息通常相当全面且不言自明。在本书中，我们向您介绍了一些常见的错误，并通过练习解决了它们。在本节中，我们想提供一些在您遇到困难时该如何寻求帮助的指引。

### 文档

当然，首选起点是我们本章前面部分提到的详尽的文档。文档的起点是 [`docs.ansible.com`](http://docs.ansible.com)。

### 邮件列表

其次，`Ansible` 在 `Google Groups` 上有一个活跃且乐于助人的邮件列表：[`http://groups.google.com/group/ansible-project`](http://groups.google.com/group/ansible-project)。

向此邮件列表请求帮助时，有一些重要提示。首先，您应该搜索一下，看看类似的问题是否已被解答过。这里有大量的历史内容，您不太可能是第一个遇到当前问题的人。其次，您还应该确保您运行的是最新的稳定版 `Ansible`（请参见 `ansible --version`）。您遇到的问题很可能是由 `Ansible` 软件中的某个 bug 引起的，而该 bug 可能已经在最新版本中被报告并修复了。

一旦您确认您的问题之前没有被解答过，并且该问题在最新版本的 `Ansible` 中仍然可以复现，那么就可以开始提问了。请尽可能详细地提供信息。这能让其他人跟随您的操作步骤，了解您是如何达到当前状态的。您应该包括：您试图实现什么目标、您运行的命令、这些命令的完整输出，以及——这一点很重要——您正在运行的操作系统、环境和 `Ansible` 版本。

### 非 Ansible 资源

当然，常见的获取技术帮助的网站也同样适用。像 `Stack Overflow`（[`www.stackoverflow.com`](http://www.stackoverflow.com)）这样的网站拥有大量关于 `Ansible` 相关主题的问题和解答，可以成为调试常见问题的绝佳资源。通过快速搜索，您可以轻松找到许多这样的资源。搜索时包含关键词 "`Ansible`" 和您遇到的问题描述，您很可能会找到有用的信息。

## 总结

本章带你领略了 Ansible 及其社区的世界。它为你提供了独立探索、深化并拓宽理解的资源。作者们由衷地认为，好奇心是所有人最重要的技能。因此，我们最希望的是，我们不仅激发了你对 Ansible 强大与可扩展性的真实感受，还让你对 Ansible Galaxy 的无尽世界深深着迷。

我们希望你已被充分激发好奇心，并且我们为你提供了足够的基础，让你能够自信地理解 Ansible 文档，并开始构建那些可组成更复杂 Ansible Playbook 的模块，从而应对你遇到的任何挑战。
