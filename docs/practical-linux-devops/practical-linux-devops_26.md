# 排版后的文档

此 Terraform 项目还部署了基本的 NGINX，因此你可以通过打开浏览器并访问 `http://10.128.1.51` 来测试其是否已安装。你应该会看到默认的 NGINX 欢迎页面。

### 进行更新或彻底销毁

与 Docker 示例一样，你可以对 `main.tf` 和 `variables.tf` 代码进行修改，然后重新运行 `terraform apply` 来更新目标系统。但需要注意：你对 `nginx.yml` 等静态文件的修改不会自动刷新到已由 Terraform 管理的系统上。如果你对该文件进行了更改，则需要销毁当前实例并重新运行 `terraform apply`。

使用变量的一个关键优势在于，你可以在运行时通过 `-var` 标志传递覆盖值。例如，如果你希望从之前使用过的同一个 Terraform `main.tf` 文件创建另一个具有不同 IP 和主机名值的实例，你可以通过命令行传递变量：

```
$ terraform apply -var ip="10.128.1.98" -var cidr="10.128.1.98/24" -var lxc_proxmox_host_name="ubuntu45"
```

要销毁一个部署（即关闭并完全移除 Terraform 管理的实例），你可以直接使用 destroy 命令：

```
$ terraform destroy
```

系统会提示你确认是否真的要删除该实例，输入“yes”即可开始此过程。

## 结论

在本章中，你学习了使用 Terraform 在 Proxmox 上配置 Docker 容器和 LXC 主机的基础知识。尽管这些示例使用了你的 DevOps 实验室环境，但同样的原则也适用于在 AWS 和 Azure 等云环境中配置实例。这个 Terraform 示例整合了你在本书中学到的许多 DevOps 方法。请继续尝试这些工具，以进一步磨练你的 Linux 技能并拥抱 DevOps 工具和实践。

