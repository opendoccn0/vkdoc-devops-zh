# 点击**查看流水线**按钮后，流水线会启动并首次运行。如果一切顺利，你将在`my-test-repo` GitLab 控制台的 **CI/CD** ➤ **流水线**视图中看到运行结果。

让 CI/CD 正常运行的步骤并非易事，但一旦成功配置，其长期回报将非常可观：每次你修改`my-test-repo`仓库代码内容并提交到 GitLab 仓库时，流水线都会自动触发。尝试通过编辑`example.txt`文件并推送更改来验证：

```
$ git pull origin master
$ vi example.txt [添加或删除一些内容]
$ git add .
$ git commit -m "Changed text for pipeline test"
$ git push origin master
```

推送完成后，你的流水线将自动触发，同时你会收到关于最新提交的邮件通知。在 GitLab 控制台的 **CI/CD** ➤ **流水线**下，你也能看到流水线正在执行任务。当然，这个示例实际上并未对提交做任何实质性操作（例如将其发布为 Docker 镜像或向 Web 服务器推送新内容），但希望你能感受到流水线的强大功能。自动化操作能极大加速软件版本的部署，使其成为任何 DevOps 团队不可或缺的核心能力。

## 结论

在本章中，你学习了 Git 的基础知识，在 GitHub 上创建了账户，在工作站上实践了基本 Git 命令，在 DevOps 实验室部署了 GitLab，并创建了第一个 CI/CD 流水线。这些能力对现代 DevOps 团队至关重要，展现了在快速演进的软件开发中成功协作的可能性。

下一章，你将学习如何再次整合已熟悉的各项能力，使用 HashiCorp 的 Terraform 自动化部署虚拟机。借助 Terraform，你将能够通过脚本部署新系统，并用 Ansible 或 Chef 进行预配置，从而体会 DevOps 工程师如何在云端及本地数据中心快速、安全地创建一致环境。

