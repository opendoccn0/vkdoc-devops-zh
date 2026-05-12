# Recipe:: default

```
include_recipe 'nginx::webserver'
include_profile 'nginx::nginx'
```

`include_recipe`路径指向`./recipes/webserver.rb`；`include_profile`路径指向`./compliance/profiles/nginx/controls/default.rb`。这种简写在 Chef 代码中普遍用于引用相对于 cookbook 文件夹的本地文件。

保存`default.rb`配方并编辑`webserver.rb`，添加如清单 8-4 所示的内容。你会注意到与 Ansible 版本有许多相似之处，但此示例将导入一些模板文件并将其传递给节点。模板提供了一种标准化代码的方式，同时插入每个节点自身的动态内容。

```
# Cookbook:: nginx
```



