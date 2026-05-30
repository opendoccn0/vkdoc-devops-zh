# 目录

## 第 1 章：持续交付的要素

- 什么是持续交付？
- 分支策略
    - 为每个功能/错误修复使用独立分支
    - 使用 Gitflow 工作流
- 持续集成
    - 可编码的 CI 管道
    - 可重现的构建环境
    - 高可用的 CI 主节点
    - 扩展 Jenkins 主节点
        - 为什么需要扩展 Jenkins 主节点？
        - 垂直扩展
        - 水平扩展
- 并行测试
    - 什么是并行测试？
    - 更广泛的兼容性
    - 减少测试时间
- 总结

## 第 2 章：使用 Pacemaker、Corosync 和 DRBD 搭建高可用 Jenkins 环境

- 为 Jenkins 设计高可用方案
    - Jenkins 的高可用方案
    - 故障转移场景
- 为 Jenkins 创建高可用集群
    - 安装 Vagrant
    - 安装 VirtualBox
    - 创建虚拟机
    - 启动虚拟机
    - 配置 node1 和 node2 之间的通信
    - 配置 SSH 密钥
    - 配置时区
    - 配置防火墙
    - 安装 Apache Tomcat 服务器
    - 在 Apache Tomcat 服务器上将 Jenkins 安装为服务
- 安装集群软件
    - 配置 Corosync
    - 启动并配置 Pacemaker
    - 创建浮动 IP 资源代理
    - 创建 Tomcat 资源代理
    - 确保 ClusterIP 和 Apache Tomcat 运行在同一个节点上
    - 确保 ClusterIP 在 Apache Tomcat 之前启动
- 使用 DRBD 复制 Jenkins 主目录
    - 为 DRBD 设备创建集群资源
    - 为文件系统创建集群资源
- 检查 Apache Tomcat 服务器
- 模拟故障转移
- 总结

## 第 3 章：使用 CoreOS、Docker 和 GlusterFS 搭建高可用 Jenkins 环境

- 为 Jenkins 设计高可用方案
    - Jenkins 的高可用方案
    - 故障转移场景
- 为 Jenkins 创建高可用集群
    - 安装 Vagrant
    - 安装 VirtualBox
    - 创建 CoreOS 主机
    - 创建单元文件
    - 启动集群
    - 启动 GlusterFS 服务器
    - 配置 GlusterFS 服务器
    - 启动 Jenkins 服务器
    - 配置 Jenkins 主节点
- 模拟故障转移
    - 故障转移场景 1
    - 故障转移场景 2
- 总结

## 第 4 章：在 Docker 和云上搭建 Jenkins

- 在 Docker 容器内运行 Jenkins
    - 在 Ubuntu 上安装 Docker
    - 创建 Jenkins 容器
- 在 Ubuntu 上安装 Jenkins
    - 安装 Jenkins 最新稳定版
    - 安装 Jenkins 最新版
- 在 Fedora/Red Hat Linux 上安装 Jenkins
    - 安装 Jenkins 最新稳定版
    - 安装 Jenkins 最新版
- 在云上安装 Jenkins (AWS)
    - Jenkins 主从架构的类型
    - Jenkins 从节点的集群类型
    - 为您的 Jenkins 主节点寻找最佳实例类型
    - 选择区域
    - 创建安全组
    - 在 AWS 上创建 EC2 实例
    - 连接到 AWS 实例
        - 从 Windows 连接到您的 AWS 实例
        - 从 Linux 机器连接到您的 AWS 实例
    - 安装 Jenkins 最新稳定版
- 总结

## 第 5 章：Pipeline as a Code

- 前提条件
    - 在 GitHub 中创建个人访问令牌
    - 生成 SSH 密钥对
    - 配置 GitHub 插件
    - 在 GitHub 中创建 Webhooks
    - 配置 Java、Git 和 Maven
    - 安装 Pipeline Maven Integration 插件
- 使用 Jenkins Pipeline 项目
    - 在 Jenkins 中创建 Pipeline 项目
    - 测试 Jenkins Pipeline 项目
- 使用 Jenkins Multibranch Pipeline 项目
    - 为 GitHub 账户创建凭据
    - 创建 Multibranch Pipeline 项目
- 使用 Jenkinsfile
    - 在 GitHub 仓库上创建新分支
- 管理 GitHub Webhooks 的更好方法
    - 使用 GitHub 服务
    - 从 Jenkins 自动管理 Webhooks
- 总结

## 第 6 章：使用容器进行分布式构建

- 使用 Docker 进行分布式构建
    - 启用 Docker 远程 API
    - 安装 Docker 插件
    - 配置 Docker 插件
    - 为创建 Docker 容器（Jenkins 从节点）创建 Docker 镜像
    - 在 Jenkins 内添加凭据以访问 Docker 容器
    - 更新 Jenkins 内的 Docker 设置
    - 创建 Jenkins Pipeline
- 使用 Kubernetes 进行分布式构建
    - 搭建 Kubernetes 集群
    - 为 Jenkins 安装 Kubernetes 插件
    - 为 Kubernetes 集群创建凭据
    - 配置 Kubernetes 插件
    - 创建 Jenkins Pipeline
- 总结

## 第 7 章：使用 Jenkins 进行预测试提交

- 预测试提交
- 使用 Jenkins 和 Git 进行预测试提交
- 创建 Jenkins Pipeline 以执行预测试提交
- 在 Github 上创建功能分支
- 模拟失败
- 总结

## 第 8 章：使用 Jenkins Pipeline 进行持续交付

- 搭建 Artifactory 服务器
    - 安装和配置 Artifactory
    - 在 Artifactory 中创建仓库
    - 在 Jenkins 内添加 Artifactory 凭据
    - 安装 Artifactory 插件
    - 配置 Artifactory 插件
- 搭建 SonarQube 服务器
    - 安装和配置 SonarQube
    - 在 SonarQube 中创建项目
    - 为 Sonar 安装 Build Breaker 插件
    - 在 SonarQube 中创建质量门
    - 安装 SonarQube 插件
    - 配置 SonarQube 插件
    - 使用 SonarQube Scanner for Maven 进行分析
- 为集成测试创建 Docker 镜像
    - 创建用户 Jenkins
    - 安装 SSH 服务器
    - 安装 Java 并设置 JAVA_HOME 路径
    - 安装 Git、Maven 和 Nano 文本编辑器
    - 配置 Maven 安装以与 SonarQube 协同工作
    - 保存对 Docker 镜像所做的更改
    - 在 Jenkins 内添加 Docker 镜像凭据
    - 更新 Jenkins 内的 Docker 设置
- 为性能测试创建 Docker 镜像
    - 创建用户 Jenkins
    - 安装 SSH 服务器
    - 安装 Java 并设置 JAVA_HOME 路径
    - 安装 Apache Tomcat
    - 安装 Apache JMeter
    - 保存对 Docker 镜像所做的更改
    - 在 Jenkins 内添加 Docker 镜像凭据
    - 更新 Jenkins 内的 Docker 设置
- 使用 Jmeter 创建性能测试
    - 安装 Java 并设置 JAVA_HOME 路径
    - 安装 Apache JMeter
    - 启动 Jmeter
    - 创建性能测试用例
- 创建 Jenkins CD 管道
    - 创建管道脚本
    - 在 Jenkins 中创建管道
- Jenkins 持续交付管道的实际应用
- 总结

## 索引

## 内容概览

- 关于作者
- 关于技术审校者
- 致谢
- 引言
- 第 1 章：持续交付的要素
- 第 2 章：使用 Pacemaker、Corosync 和 DRBD 搭建高可用 Jenkins 环境
- 第 3 章：使用 CoreOS、Docker 和 GlusterFS 搭建高可用 Jenkins 环境
- 第 4 章：在 Docker 和云上搭建 Jenkins
- 第 5 章：Pipeline as a Code
- 第 6 章：使用容器进行分布式构建

第 7 章：使用 Jenkins 进行预测试提交 223

第 8 章：使用 Jenkins Pipeline 进行持续交付 237

索引 285

## 关于作者及技术审校者

关于作者

关于技术审校者