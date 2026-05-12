# 引言

本书旨在帮助初级和中级软件工程师快速入门 API 测试、标准编码实践，以及更优的 API 测试自动化开发与管理的标准与指南。

每章开头都会解释所涵盖的主题，如果你已了解相关内容，可以直接跳过。

**第 1 章**介绍 API、什么是 API 测试、为什么在软件开发生命周期中需要进行 API 测试、API 测试的类型以及测试 API 的优势。

**第 2 章**解释用于开发可扩展软件 Web 应用程序的不同架构，以及用于客户端与服务器之间通信的协议及其属性。

**第 3 章**讨论基于 Web 的软件应用程序中使用的不同身份验证类型。

**第 4 章**涵盖 API 测试中使用的工具：`cURL`、`Postman`和`RestAssured`。本章还提供了测试自动化开发中使用的有用框架和库的信息。

**第 5 章**介绍测试金字塔，以及为什么需要在软件应用程序的每一层对测试进行可视化。

**第 6 章**带你了解 API 测试的各个方面及 API 测试范式。

**第 7 章**讨论优秀测试脚本的组件和指南。

**第 8 章**涵盖那些在项目生命周期阶段中经常被忽略且之后很少再被考虑的内容，但如果使用得当，将使测试自动化更加出色和愉快。

**第 9 章**讨论测试自动化框架的组件及其设计方面。本章指导你从头开始编写测试自动化框架。

**第 10 章**是第 9 章的延伸。在本章中，你将学习如何开发测试脚本、执行脚本并验证结果。

**第 11 章**介绍使用 Swagger UI 开发的 API 文档，以及如何阅读对编写测试脚本有用的文档。

**第 12 章**涵盖一个假设公司购物车应用程序的案例研究。一个假设的角色将带你体验在 Scrum 项目中实际测试的工作流程。

你应具备 Java 编程语言的基础知识，并了解 Maven、Tomcat 和 Docker 的基本概念。此外，了解 Spring 框架会更好。我在本书中使用了设计模式（工厂模式、单例模式）和 SOLID 设计原则，因此你将获得最佳编码实践方面的知识。

本书对 API 测试的初学者和开发者/架构师都有用。项目经理和非技术团队成员阅读本书也将受益匪浅。

本书中开发的测试脚本托管在 GitHub 上。作者在本书中引用的任何源代码或补充材料，读者都可以通过本书的产品页面在 GitHub 上获取，地址为 [`www.apress.com/978-1-4842-8141-3`](http://www.apress.com/978-1-4842-8141-3)。更多详细信息，请访问 [`www.apress.com/source-code`](http://www.apress.com/source-code)。如有任何疑问或宝贵反馈，请随时通过 `jagdeep.jain@gmail.com` 与我（Jagdeep Jain）联系。

## 致谢

我要感谢所有帮助本书成型的人，包括但不限于对各章节、源代码和测试脚本提供了及时有用的反馈，以及在示例 Web 应用程序中发现漏洞的人。没有他们，很难为您（读者）创作出*高质量的作品*。

感谢 Nidhi Jain，她以提升可读性为目标，审阅了本书的每一行内容。

Nitin Dhawan 担任项目经理，他帮助多个团队建立了 Scrum 最佳实践，并实施了规划、监控和风险评估模块。目前他担任技术项目经理，负责通过确保定期沟通项目/程序状态与所有人，来建立工程团队之间的沟通渠道。感谢 Nitin 审阅了案例研究章节。这对我从各个角度了解软件行业在 Scrum 模型中的运作方式有巨大帮助。

感谢 Aashita Priya、Advocate Jayant R. Vipat、Akshay Muramatti、Amudhan Kash、Anand Sinha、Anuj Yadav、Arun Vijapur、Arijit Hawlader、Aruna Piraviperumal、Ashish Mankar、Beejal Vibhakar、Bharat Vipat、Deepika Sharma、Ganesh Phirke、Ganesh Prasath S、Gomtesh Gandhi、Gyan Bhal、Haridev Vengateri、Harshad Savot、Harshvardhan Vipat、Jay Erb、Jay Shah、Jaya Gopal Somu、Jon Gunnip、Kevendra Patidar、Laura King、Mangesh Lunawat、Marque Davis、Matt Armstrong、Michael Laube、Monica Poddar、Mukesh Bafna、Nehal Gaikwad、Nikhil Agrawal、Nitish Shirsath、Niti Dugar、Pankaj Saraf、Patrick Lee、Peeyush Janoria、Piyush Singh、Prasad Jakka、Prasoon Kumar、Qian Li、Rajat Jain、Rangith Vaddepally、Ramanuj Vipat、Ramesh Sunkara、Rohit Bagde、Sai Matam、Sathya Gowri N、Shally Garg、Sharon Annese、Shravan Belde、Snehal Mundle、Stella Yun、Sudeep Tripathy、Tapan Upadhyay、Tarak Joshi、Tina Bajaj、Tulasi R. Meeniga、Vidhut Singh、Vijaay Doraiswamy、Vijay Santore、Yogesh Sharma 和 Zhelyazko Tumbev，感谢他们丰富了我的技能、技术专长以及关于软件开发实践与原理的知识，并日复一日地激励我前行。



