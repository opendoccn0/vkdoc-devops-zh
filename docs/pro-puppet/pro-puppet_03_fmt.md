# 目录

关于作者

关于技术审校

致谢

前言

![images](img/sq1.jpg)第 1 章：Puppet 入门

什么是 Puppet？

部署

配置语言与资源抽象层

事务层

选择合适的 Puppet 版本

安装 Puppet

在 Red Hat Enterprise Linux 和 Fedora 上安装

在 Debian 和 Ubuntu 上安装

在 OpenIndiana 上安装

在 Solaris 10 和 11 上安装

从源码安装

在 Microsoft Windows 上安装

在 Mac 上安装

在其他平台上安装

配置 Puppet

`site.pp` 文件

防火墙配置

启动 Puppet Master

连接我们的第一个 Agent

完成连接

创建第一个配置项

添加节点定义

创建第一个模块

模块结构

`init.pp` 文件

应用第一个配置

总结

资源

![images](img/sq1.jpg)第 2 章：使用 Puppet 构建主机

入门指南

安装 Puppet

使用 Kickstart 集成并引导 Puppet

配置节点

处理相似主机

使用外部来源

默认节点

节点继承

变量作用域

Puppet 风格指南

用模块创造（更多）奇迹

对模块进行版本控制

创建用于管理 SSH 的模块

创建用于管理 Postfix 的模块

使用 `mysql` 模块管理 MySQL

管理 Apache 和网站

使用 Puppet 模块管理 Puppet

总结

资源

## 第 3 章：开发与部署 Puppet

`puppet apply` 命令及运行模式

使用 Puppet 进行 `printf` 输出

使用 `Notify` 测试 Puppet 行为

将 Puppet Apply 与清单文件结合使用

前台运行 Puppet Master

使用 Vagrant 开发 Puppet

Vagrant 初始设置

启动 Vagrant Box

在 Vagrant Box 上配置 Puppet

使用 Vagrant 测试 Puppet

销毁并重新创建 Vagrant Box

环境

模块维护

外部模块工具

配置 Puppet 环境

填充新环境

创建克隆

对开发环境进行更改

使用 Puppet Agent 测试新环境

环境分支与合并

设置中央仓库

为模块创建裸仓库

进行个别更改

使用 Git 分支实现动态 Puppet 环境

Git 钩子

总结

资源