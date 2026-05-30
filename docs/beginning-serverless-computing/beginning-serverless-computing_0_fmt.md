![](img/A978-1-4842-3084-8_CoverFigure.jpg)

![A978-1-4842-3084-8_CoverFigure.jpg](img/A978-1-4842-3084-8_CoverFigure.jpg)

麦迪·斯蒂格勒

*无服务器计算入门*

使用亚马逊云服务、微软 Azure 和谷歌云进行开发

![A451362_1_En_BookFrontmatter_Figa_HTML.png](img/A451362_1_En_BookFrontmatter_Figa_HTML.png)

本书作者引用的任何源代码或其他补充材料，读者均可通过 GitHub 上的书籍产品页面获取，该页面位于 [`www.apress.com/9781484230831`](http://www.apress.com/9781484230831)。如需更详细信息，请访问 [`http://www.apress.com/source-code`](http://www.apress.com/source-code)。

ISBN 978-1-4842-3083-1

e-ISBN 978-1-4842-3084-8

[`doi.org/10.1007/978-1-4842-3084-8`](https://doi.org/10.1007/978-1-4842-3084-8)

美国国会图书馆控制号：2017961537

© 2018 玛蒂·斯蒂格勒

本作品受版权保护。出版商保留所有权利，涉及全部或部分材料，特别是翻译权、重印权、插图再利用权、朗诵权、广播权、缩微胶片复制权或任何其他物理形式的复制权，以及信息存储与检索的传输权、电子改编权、计算机软件权，或目前已知或未来开发的类似或不同方法。

本书中可能出现商标名称、标识和图像。对于每一处出现的商标名称、标识或图像，我们并未使用商标符号，而是在编辑风格中仅使用这些名称、标识和图像，以维护商标所有者的权益，并无意侵犯商标权。本出版物中使用的商品名称、商标、服务标记及类似术语，即使未被明确标识，也不应被视为对其是否受所有权保护的表述。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

印刷于无酸纸上。本书由施普林格科学与商业媒体纽约公司发行至全球图书贸易，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是加利福尼亚州的有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc（SSBM Finance Inc）。SSBM Finance Inc 是特拉华州的公司。

谨以此书献给我支持我的朋友们和家人。

## 目录

### 第 1 章：理解无服务器计算

- 什么是无服务器计算？ 1
- 无服务器作为一种事件驱动计算 1
- 函数即服务 (FaaS) 2
- 无服务器计算如何工作？ 3
- 它有何不同？ 4
- 开发 5
- 独立进程 5
- 优势与用例 6
- 快速开发与部署 7
- 易用性 7
- 降低成本 7
- 增强的可扩展性 7
- 使用 AWS 的 Netflix 案例研究 8
- 无服务器计算的限制 9
- 基础设施控制 9
- 长期运行的服务端应用 9
- 供应商锁定 10
- “冷启动” 12
- 共享基础设施 13
- 有限的测试工具 13
- 结论 14

### 第 2 章：入门指南

- 各供应商提供的服务 15
- AWS Lambda 15
- Azure Functions 17
- Google Cloud Functions 19
- 探索触发器与事件 20
- 什么是触发器？ 20
- 云供应商中的触发器 22
- 开发选项、工具包和 SDK 22
- TypeScript 与 Node.JS 22
- AWS SDK 24
- Azure SDK 26
- Google Cloud SDK 27
- 本地开发 vs 使用控制台 28
- 本地开发 28
- 函数与资源的部署 28
- 在云控制台中开发与测试 30
- 工具 30
- 安装 VS Code 或选择你的 IDE 30
- Node.js 30
- Postman 32
- 环境搭建 33
- 浏览 VS Code 34
- Node 包管理器：功能与使用方法 37
- Serverless Framework 38
- 组织你的开发环境 38
- 结论 40

### 第 3 章：Amazon Web Services

- 探索用户界面 41
- 导航 42
- 定价 44
- Lambda 45
- 安全 IAM 47
- IAM 控制台 47
- 角色、策略和用户 48
- Lambda 的角色 49
- 你的第一段代码 50
- Hello World 50
- 测试 52
- CloudWatch 55
- 环境变量 57
- 什么是环境变量 57
- 在 Hello World 中使用环境变量 58
- HTTP 事件 59
- 探索 API Gateway 60
- 将 API Gateway 用作触发器 65
- 对触发器的响应 68
- 存储事件 74
- Amazon S3 74
- 将 S3 用作触发器 75
- 对触发器的响应 77
- 结论 81

### 第 4 章：Azure

- 探索用户界面 83
- 导航 84
- 定价 88
- Azure Functions 89
- Azure 安全 91
- 实施建议 93
- 设置安全策略 94
- 你的第一段代码 95
- Hello World 96
- 测试 101
- Application Insights 103
- HTTP 事件 107
- 创建一个 GitHub WebHook 触发器 107
- 扩展我们的 Hello World API 触发器 111
- 存储事件 117
- Azure 队列存储 117
- 创建函数 118
- Microsoft Azure 存储资源管理器 120
- 完成我们的函数 123
- 结论 128

### 第 5 章：Google Cloud

- 探索用户界面 129
- 导航 131
- 定价 132
- Cloud Functions 134
- 安全 IAM 135
- IAM 控制台 135
- 角色 136
- 策略 137
- 你的第一段代码 138
- Hello World 139
- Stackdriver 日志记录 141
- 阶段存储桶 145
- HTTP 事件 149
- Firebase 实时数据库 151
- 存储事件 160
- 创建我们的存储触发函数 160
- 响应触发事件 163
- Pub/Sub 事件 168
- 什么是 Google Cloud Pub/Sub？ 168
- 创建我们的 Pub/Sub 函数 170
- 结论 173

### 第 6 章：一种供应商无关的方法

- 对供应商无关解决方案的需求 175
- 当前状况 175
- 业务问题 179
- 推荐解决方案 180
- 定义方法 181
- 探索代码 186
- 使用数据库的代码与示例 190
- 结论 195

### 索引

### 关于作者与技术审阅者

- 关于作者
- 关于技术审阅者