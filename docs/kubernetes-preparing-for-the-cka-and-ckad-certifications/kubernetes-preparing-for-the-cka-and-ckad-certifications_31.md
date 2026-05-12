# 第 11 章 安全性

现在，用户 `pmartin` 已在 API 服务器中注册，让我们为这位用户创建一个 `kubeconfig` 文件。

`kubeconfig` 文件包含三部分：服务器信息、用户信息和上下文信息。

`kubectl config set-cluster` 命令用于写入服务器信息。  
请注意以下命令中的 `--kubeconfig=userconfig` 标志。当设置了该标志时，`kubectl` 工具将在此文件上操作，而不是默认的 `~/.kube/config` 文件：

`$` `CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')`

`$` `CLUSTER_CA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')`  
`$` `echo -n $CLUSTER_CA | base64 -d > cluster.crt`



