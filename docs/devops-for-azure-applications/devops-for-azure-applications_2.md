# 1. Azure 的 DevOps

DevOps 的核心在于自动化应用程序部署流程，旨在解决人工部署应用程序的种种弊端。应用程序部署流程包含多个步骤——从编写代码到将生成的发布版本部署至目标环境（即 Microsoft Azure 云）。本章将讨论 DevOps 的必要性、DevOps 的功能、应用程序部署流程以及 DevOps 工具。

## DevOps 的必要性

传统上，软件开发的生命周期要求各个团队各自为战，即开发团队和运维团队各司其职。开发人员负责编写代码、将源代码检入源码库、测试代码、进行代码质量保证以及为部署做准备。运维/生产团队则负责将代码部署到服务器，之后与客户协调并将反馈提供给开发人员。这种孤岛式的工作方式大多是手动流程，仅有少量孤立的应用程序/软件部署工作。这种手动流程存在诸多弊端，其中包括：

-   不同团队之间的沟通鸿沟会导致相互推诿和指责，进而延误错误的修复。
-   整个流程耗时过长。
-   最终产品未能满足所有要求的标准。
-   出于安全原因，某些工具无法在生产服务器上实施。
-   沟通障碍降低了性能，并增加了低效因素。

为应对这些弊端，自动化需求应运而生，从而催生了 DevOps。DevOps 由两个术语和两个团队组合而成，即开发人员和运维。顾名思义，它在应用程序开发和部署流程中整合了这两个团队（开发与运维/生产）的职能。

## 描述 DevOps 的功能

DevOps 的基本功能如下：

-   自动化应用程序部署的整个流程，使得整个过程直接且流畅。
-   允许多个开发人员同时从源码库中检入和检出代码。
-   提供持续集成服务器，该服务器从源码库拉取代码，并通过自动运行并成功通过单元测试和功能测试来生成构建版本。
-   自动化测试、集成、部署和监控任务。
-   自动化工作流和基础设施。
-   通过持续衡量应用程序性能来提高生产力和协作效率。
-   支持针对整个软件开发过程进行快速、可靠的构建、测试和发布操作。



## DevOps 应用程序部署流程

整个应用程序部署流程如图 1-1 所示。

![A465287_1_En_1_Fig1_HTML.jpg](img/A465287_1_En_1_Fig1_HTML.jpg)

图 1-1 应用程序部署流程

现在我们来回顾应用程序部署流程中的各个步骤：

1.  开发人员编写代码。
2.  代码被检入到源代码控制/源代码仓库中。
3.  代码检入会触发持续集成（CI）服务器以生成构建。在构建过程中可以执行自动化单元测试。在此步骤中还可以执行代码覆盖率和代码分析。如果存在构建错误、单元测试失败或违反代码覆盖率和代码分析规则的情况，会生成一份报告并自动发送给开发人员进行修正。
4.  然后，成功的构建会被发送以进行发布。这是发布管理流程开始介入的地方，在此阶段会执行测试、质量保证（QA）和预发布操作。会进行多种类型的测试，其中包括：
    *   模块测试
    *   子系统测试
    *   系统测试
    *   验收测试
5.  在 QA 阶段，会执行以下类型的测试：
    *   回归测试
    *   功能测试
    *   性能测试

    一旦代码通过了所有测试，就会准备软件的发布版本，也称为“黄金镜像”。如果上述任何测试失败，就会为检入代码的开发团队生成一份关于该缺陷的报告。开发团队必须首先修复缺陷并再次检入代码。代码会经历相同的构建和发布生成过程，直到代码通过所有测试。图 1-2 展示了发布管理流程。

    ![A465287_1_En_1_Fig2_HTML.jpg](img/A465287_1_En_1_Fig2_HTML.jpg)

    图 1-2 发布管理流程
6.  流程中的最后一步是将创建的发布部署到目标环境——Microsoft Azure 云平台（ [`azure.microsoft.com`](https://azure.microsoft.com) ）。一旦部署完成，代码中的所有更改便会在 Azure 的目标环境中对用户生效。

## 理解 DevOps 工具

有多种可用的 DevOps 工具能帮助你开发有效的自动化环境。你也可以使用单独的工具来执行 DevOps 中的特定操作。以下是根据大致功能分类的工具列表。请注意，为了演示 DevOps 原理，我们选择了一组工具作为示例。

*   **构建自动化工具**：这些工具可以自动化软件构建的创建、源代码的编译以及代码的打包过程。一些构建自动化工具包括：
    *   Apache Ant ( [`ant.apache.org/bindownload.cgi`](https://ant.apache.org/bindownload.cgi) )
    *   Apache Maven ( [`maven.apache.org/download.cgi`](https://maven.apache.org/download.cgi) )
    *   Boot ( [`boot-clj.com/`](http://boot-clj.com/) )
    *   Gradle ( [`gradle.org/`](https://gradle.org/) )
    *   Grunt ( [`gruntjs.com/`](https://gruntjs.com/) )
    *   MSBuild ( [`www.microsoft.com/en-in/download/details.aspx?id=48159`](https://www.microsoft.com/en-in/download/details.aspx%3Fid%3D48159) )
    *   Waf ( [`waf.io/`](https://waf.io/) )
*   **持续集成工具**：当代码变更被检入到中央仓库时，这些工具会自动创建构建并运行测试。一些 CI 工具包括：
    *   Bamboo ( [`www.atlassian.com/software/bamboo/download`](https://www.atlassian.com/software/bamboo/download) )
    *   Buildbot ( [`buildbot.net/`](https://buildbot.net/) )
    *   Hudson ( [`hudson-ci.org/`](http://hudson-ci.org/) )
    *   TeamCity ( [`www.jetbrains.com/teamcity/download/`](https://www.jetbrains.com/teamcity/download/) )。本书将重点介绍此工具。
*   **测试工具**：这些工具可自动化测试过程。它们帮助组织在指定的时间范围内实现配置和交付管理需求。一些常用的测试工具有：
    *   Selenium ( [`www.seleniumhq.org/`](http://www.seleniumhq.org/) )
    *   Watir ( [`watir.com/`](http://watir.com/) )
    *   Wapt ( [`www.loadtestingtool.com/`](https://www.loadtestingtool.com/) )
    *   Apache JMeter ( [`jmeter.apache.org/download_jmeter.cgi`](http://jmeter.apache.org/download_jmeter.cgi) )
    *   QTest ( [`www.qasymphony.com/qtest-trial-qascom/`](https://www.qasymphony.com/qtest-trial-qascom/) )
*   **版本控制系统**：这是一个配置管理系统，负责管理对文档、代码、文件等所做的所有更改。一些常用的版本控制系统包括：
    *   Subversion ( [`subversion.apache.org/`](https://subversion.apache.org/) )
    *   Team Foundation Server (TFS) ( [`www.visualstudio.com/tfs/`](https://www.visualstudio.com/tfs/) )。本书将重点介绍此工具。
    *   GIT ( [`git-scm.com/`](https://git-scm.com/) )
    *   Mercurial ( [`www.mercurial-scm.org/`](https://www.mercurial-scm.org/) )
    *   Perforce ( [`www.perforce.com/`](https://www.perforce.com/) )
*   **代码审查工具**：这些工具帮助组织提高其代码质量。一些代码审查工具包括：
    *   Crucible ( [`www.atlassian.com/software/crucible`](https://www.atlassian.com/software/crucible) )
    *   Gerrit ( [`www.gerritcodereview.com/`](https://www.gerritcodereview.com/) )
    *   GitHub ( [`github.com/`](https://github.com/) )
    *   Bitbucket Server ( [`www.atlassian.com/software/bitbucket/server`](https://www.atlassian.com/software/bitbucket/server) )
*   **持续交付/发布管理工具**：这些工具可以自动化构建和测试代码变更以发布到生产环境的过程。其中一些工具包括：
    *   XL Release ( [`xebialabs.com/products/xl-release/`](https://xebialabs.com/products/xl-release/) )
    *   ElectricFlow ( [`electric-cloud.com/products/electricflow/`](http://electric-cloud.com/products/electricflow/) )
    *   Serena Release ( [`www.microfocus.com/serena/`](https://www.microfocus.com/serena/) )
    *   Octopus Deploy ( [`octopus.com/downloads`](https://octopus.com/downloads) )。本书将重点介绍此工具。
*   **一体化平台**：这些工具将前面列出的工具的功能整合在一起。一些一体化平台包括：
    *   ProductionMap ( [`www.productionmap.com/`](http://www.productionmap.com/) )
    *   Jenkins ( [`jenkins.io/`](https://jenkins.io/) )
    *   Microsoft Visual Studio Team Services (VSTS) ( [`www.visualstudio.com/team-services/`](https://www.visualstudio.com/team-services/) )。本书将重点介绍此工具。
    *   AWS CodePipeline ( [`aws.amazon.com/codepipeline/getting-started/`](https://aws.amazon.com/codepipeline/getting-started/) )

在掌握了基础知识之后，你就可以继续深入学习具体细节了。我们将首先讨论独立工具，然后讨论一体化集成平台。

## 总结

本章讨论了 DevOps 相较于手动的应用程序部署流程的重要性。DevOps 将两个团队（开发团队和运维/生产团队）的功能整合到了应用程序开发和部署流程中。本章提供了关于 DevOps 基本功能的信息，并讨论了应用程序部署的完整流程。在本章末尾，还提供了一个 DevOps 工具列表。



