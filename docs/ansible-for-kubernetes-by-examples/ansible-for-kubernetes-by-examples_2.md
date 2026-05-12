# 章节概览

本书旨在引导您完成自动化 `Ansible` 平台以管理 Kubernetes (`K8s`) 基础设施的旅程。全书共八章，书中包含大量代码示例和终端命令，用于验证结果。

- 第 1 章探讨了现代 IT 基础设施在组织内部以及面向客户和合作伙伴时是如何组织的。您将了解 Kubernetes 的历史，从最初的谷歌项目到 `CNCF`。您还将了解其最著名的版本：Red Hat OpenShift、Amazon `EKS` 以及其他公有云提供商。一个用 Python 语言编写的 Hello App 实用示例将以容器形式部署（`Fedora`、`Ubuntu`、`Alpine Linux`），在 Docker 中构建并在 Kubernetes 中运行。

- 第 2 章深入探讨了 Ansible 语言代码。它解释了架构、如何设置目标节点、清单文件，以及剧本、变量、过滤器、条件语句、处理器、循环、魔法变量、保险库、模板、插件、角色和集合。

- 第 3 章全部关于容器——如何在操作系统中自动化安装 Docker，如何在 Linux 中使用 `Flatpack` 和 `Snap` 技术，以及如何将流行的 Web 服务器 Apache 作为容器化应用部署在 Debian/Ubuntu 中。为此，您将使用 Docker 和带有 `Podman` 运行时引擎的 Red Hat Enterprise Linux。

- 第 4 章深入探讨 Kubernetes，解释了控制平面和数据平面之间的区别，以及如何使用 `kubectl` 工具。您将学习如何使用虚拟机、树莓派、`Minikube`、`Kubespray`、`Kubeadm` 和 OpenShift Local 搭建您的实验室。您将配置 Ansible 与 Kubernetes 交互，并排查和修复最常见的错误。书中包含大量 Ansible 剧本代码，用于创建和报告命名空间、部署、Pod、密钥和持久卷。您将一次性向 Kubernetes 应用多个 `YAML` 文件。您还将探索如何扩展和缩减应用程序以及执行滚动更新。

- 第 5 章解释了如何使用 Spring 技术构建一个 Web、`RESTful` Java 微服务应用程序，并将其作为容器化镜像与 Tomcat Web 服务器一起部署。本章包含更多用例，解释了如何自动化部署无状态（一个使用 Redis 的 PHP Guestbook 应用程序）和有状态（WordPress 和带持久卷的 MySQL）两种示例应用到 Kubernetes。您将学习如何对命名空间、Pod 资源（`AppArmor`）和 Pod 系统调用（`seccomp`）应用安全策略。您还将学习如何使用 `Kustomize` 工具节省时间，以生成 Kubernetes `YAML` 资源。Ansible 动态清单对于列出与 Kubernetes `API` 交互的所有集群资源非常有用。

- 第 6 章涵盖了如何管理控制平面，这对于集群管理员用例来说是一个更有用的工具，并讨论了如何将 Ansible 应用于 `DEV`、`SIT`、`UAT` 和 `PROD` 基础设施的部署。您将学习如何通过 `Helm` 包管理器部署监控工具（`Prometheus`），从资源中获取日志以进行故障排除，以及将文件和目录与 Pod 进行拷贝。本章还涵盖了污点、排空、封锁和解除封锁节点的过程。它还讨论了回滚部署和 `DaemonSets`，以及应用安全认证、授权和审计（`AAA`）。

- 第 7 章专门介绍公有云提供商，包括如何利用混合/多云提供商、什么是责任共担模型，以及 Amazon Web Services（`AWS`）、Google Cloud Platform（`GCP`）和 Microsoft Azure 云服务的一些特定基础设施实现。它还涵盖了 `CNCF` 的认证 Kubernetes 一致性计划如何帮助实现应用程序和服务在不同集群之间的可移植性。

- 第 8 章全部关于企业级 Ansible，介绍了完整的面向容器的 Shiny Ansible 自动化平台，该平台提供了 Web-UI `RESTful` API 和 Ansible 认证集合。您将了解未来信息技术趋势，包括事件驱动型 Ansible、Ansible 可信代码、Ansible 可信集合和签名 Ansible 项目。您还将了解人工智能如何推动您的自动化之旅。

有了 `OpenContainer` 标准、Kubernetes 编排和 Ansible 自动化，您的潜力将不可限量；您可以利用无限的基础设施能力和全球覆盖范围，部署未来的云原生应用。

## 源代码

本书中使用的所有源代码都可以从 `github.com/Apress/Ansible-for-Kubernetes-by-Example-by-Luca-Berton` 下载。

## 免责声明

我在本书中表达的任何意见或个人观点均为我个人观点，与 Red Hat Inc. 或 JPMorgan Chase & Co. 无关。

本作品并非 JPMorgan Chase & Co. 或其附属公司的产品。JPMorgan Chase & Co. 及其任何附属公司均不对本文内容作任何明示或暗示的陈述或保证，并且 JPMorgan Chase & Co. 及其任何附属公司均不承担与本作品相关的任何责任，包括但不限于对本文所含信息的完整性、准确性或可靠性，以及本文内容是否侵犯或盗用他人知识产权的任何责任，以及潜在的法律、合规、税务或会计影响。

## 致谢

致我的儿子、家人和朋友，他们让生活变得有价值，他们的支持和鼓励使这部作品成为可能。

致所有多年来与我共事并为此书分享想法的人：感谢你们分享的知识。

## 关于作者 关于技术审校者

