# 目录

第 1 章：持续交付的要素 1
什么是持续交付？ 1
分支策略 1
为每个功能/错误修复使用独立分支 1
使用 Gitflow 工作流 2
持续集成 4
可编码的 CI 管道 4
可重现的构建环境 7
高可用的 CI 主节点 10
扩展 Jenkins 主节点 15
为什么需要扩展 Jenkins 主节点？ 15
垂直扩展 16
水平扩展 17
并行测试 17
什么是并行测试？ 17
更广泛的兼容性 18
减少测试时间 19
总结 21

第 2 章：使用 Pacemaker、Corosync 和 DRBD 搭建高可用 Jenkins 环境 23
为 Jenkins 设计高可用方案 23
Jenkins 的高可用方案 24
故障转移场景 26
为 Jenkins 创建高可用集群 27
安装 Vagrant 27
安装 VirtualBox 29
创建虚拟机 30
启动虚拟机 31
配置 node1 和 node2 之间的通信 33
配置 SSH 密钥 35
配置时区 36
配置防火墙 36
安装 Apache Tomcat 服务器 37
在 Apache Tomcat 服务器上将 Jenkins 安装为服务 41
安装集群软件 46
配置 Corosync 46
启动并配置 Pacemaker 51
创建浮动 IP 资源代理 53
创建 Tomcat 资源代理 54
确保 ClusterIP 和 Apache Tomcat 运行在同一个节点上 55
确保 ClusterIP 在 Apache Tomcat 之前启动 56
使用 DRBD 复制 Jenkins 主目录 56
为 DRBD 设备创建集群资源 65
为文件系统创建集群资源 66
检查 Apache Tomcat 服务器 69
模拟故障转移 69
总结 75

第 3 章：使用 CoreOS、Docker 和 GlusterFS 搭建高可用 Jenkins 环境 77
为 Jenkins 设计高可用方案 77
Jenkins 的高可用方案 78
故障转移场景 79
为 Jenkins 创建高可用集群 82
安装 Vagrant 83
安装 VirtualBox 84
创建 CoreOS 主机 85
创建单元文件 89
启动集群 92
启动 GlusterFS 服务器 92
配置 GlusterFS 服务器 95
启动 Jenkins 服务器 97
配置 Jenkins 主节点 99
模拟故障转移 106
故障转移场景 1 107
故障转移场景 2 110
总结 113

第 4 章：在 Docker 和云上搭建 Jenkins 115
在 Docker 容器内运行 Jenkins 115
在 Ubuntu 上安装 Docker 118
创建 Jenkins 容器 120
在 Ubuntu 上安装 Jenkins 124
安装 Jenkins 最新稳定版 124
安装 Jenkins 最新版 124
在 Fedora/Red Hat Linux 上安装 Jenkins 125
安装 Jenkins 最新稳定版 125
安装 Jenkins 最新版 125
在云上安装 Jenkins (AWS) 125
Jenkins 主从架构的类型 126
Jenkins 从节点的集群类型 126
为您的 Jenkins 主节点寻找最佳实例类型 127
选择区域 128
创建安全组 128
在 AWS 上创建 EC2 实例 133
连接到 AWS 实例 139
从 Windows 连接到您的 AWS 实例 139
从 Linux 机器连接到您的 AWS 实例 142
安装 Jenkins 最新稳定版 143
总结 143

第 5 章：Pipeline as a Code 145
前提条件 145
在 GitHub 中创建个人访问令牌 146
生成 SSH 密钥对 149
配置 GitHub 插件 155
在 GitHub 中创建 Webhooks 156
配置 Java、Git 和 Maven 158
安装 Pipeline Maven Integration 插件 160
使用 Jenkins Pipeline 项目 161
在 Jenkins 中创建 Pipeline 项目 161
测试 Jenkins Pipeline 项目 168
使用 Jenkins Multibranch Pipeline 项目 171
为 GitHub 账户创建凭据 171
创建 Multibranch Pipeline 项目 172
使用 Jenkinsfile 176
在 GitHub 仓库上创建新分支 178
管理 GitHub Webhooks 的更好方法 179
使用 GitHub 服务 179
从 Jenkins 自动管理 Webhooks 182
总结 185

第 6 章：使用容器进行分布式构建 187
使用 Docker 进行分布式构建 187
启用 Docker 远程 API 187
安装 Docker 插件 189
配置 Docker 插件 190
为创建 Docker 容器（Jenkins 从节点）创建 Docker 镜像 191
在 Jenkins 内添加凭据以访问 Docker 容器 194
更新 Jenkins 内的 Docker 设置 194
创建 Jenkins Pipeline 196
使用 Kubernetes 进行分布式构建 199
搭建 Kubernetes 集群 200
为 Jenkins 安装 Kubernetes 插件 210
为 Kubernetes 集群创建凭据 211
配置 Kubernetes 插件 212
创建 Jenkins Pipeline 216
总结 221

第 7 章：使用 Jenkins 进行预测试提交 223
预测试提交 223
使用 Jenkins 和 Git 进行预测试提交 223
创建 Jenkins Pipeline 以执行预测试提交 225
在 Github 上创建功能分支 232
模拟失败 234
总结 236

第 8 章：使用 Jenkins Pipeline 进行持续交付 237
搭建 Artifactory 服务器 237
安装和配置 Artifactory 238
在 Artifactory 中创建仓库 240
在 Jenkins 内添加 Artifactory 凭据 243
安装 Artifactory 插件 244
配置 Artifactory 插件 244
搭建 SonarQube 服务器 245
安装和配置 SonarQube 245
在 SonarQube 中创建项目 248
为 Sonar 安装 Build Breaker 插件 249
在 SonarQube 中创建质量门 251
安装 SonarQube 插件 252
配置 SonarQube 插件 253
使用 SonarQube Scanner for Maven 进行分析 254
为集成测试创建 Docker 镜像 254
创建用户 Jenkins 255
安装 SSH 服务器 256
安装 Java 并设置 JAVA_HOME 路径 256
安装 Git、Maven 和 Nano 文本编辑器 257
配置 Maven 安装以与 SonarQube 协同工作 257
保存对 Docker 镜像所做的更改 258
在 Jenkins 内添加 Docker 镜像凭据 259
更新 Jenkins 内的 Docker 设置 260
为性能测试创建 Docker 镜像 261
创建用户 Jenkins 261
安装 SSH 服务器 262
安装 Java 并设置 JAVA_HOME 路径 262
安装 Apache Tomcat 262
安装 Apache JMeter 263
保存对 Docker 镜像所做的更改 263
在 Jenkins 内添加 Docker 镜像凭据 264
更新 Jenkins 内的 Docker 设置 265
使用 Jmeter 创建性能测试 266
安装 Java 并设置 JAVA_HOME 路径 266
安装 Apache JMeter 267
启动 Jmeter 267
创建性能测试用例 267
创建 Jenkins CD 管道 271
创建管道脚本 271
在 Jenkins 中创建管道 281
Jenkins 持续交付管道的实际应用 282
总结 283
索引 285

## 内容概览

关于作者 xv
关于技术审校者 xvii
致谢 xix
引言 xxi

第 1 章：持续交付的要素 1
第 2 章：使用 Pacemaker、Corosync 和 DRBD 搭建高可用 Jenkins 环境 23
第 3 章：使用 CoreOS、Docker 和 GlusterFS 搭建高可用 Jenkins 环境 77
第 4 章：在 Docker 和云上搭建 Jenkins 115
第 5 章：Pipeline as a Code 145
第 6 章：使用容器进行分布式构建 187
第 7 章：使用 Jenkins 进行预测试提交 223
第 8 章：使用 Jenkins Pipeline 进行持续交付 237
索引 285

## 关于作者及技术审校者

关于作者
关于技术审校者



