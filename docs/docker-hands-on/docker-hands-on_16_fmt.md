# 通过 HTTPS 访问 Docker 服务器

以下是等效的 REST 请求和操作。

通过 HTTPS 访问 `Docker` 服务器

我们已经学习了如何通过 HTTP 远程与 `docker` 守护进程通信。您还可以通过 TLS 使用 `tlsverify` 标志和指向受信任 CA 证书的 `tlscscert` 标志，通过 HTTPS 安全地与 `docker` 守护进程通信。

**注意：** 如果启用 TLS，在守护进程模式下，`docker` 将只允许由 CA 认证的连接。

要设置安全访问，请按以下步骤操作。

1.  初始化 CA 序列号文件

```
echo 01 > ca.srl
```

2.  生成 CA 公钥和私钥文件

```
openssl genrsa -des3 -out ca-key.pem 2048
```

```
openssl req -new -x509 -days 365 -key ca-key.pem -out ca.pem
```

3.  现在，创建服务器密钥和证书签名请求（CSR）

```
openssl genrsa -des3 -out server-key.pem 2048
```

```
openssl req -subj '/CN=<此处填写主机名>' -new -key server-key.pem -out server.csr
```

4.  使用 CA 密钥对服务器密钥进行签名

```
openssl x509 -req -days 365 -in server.csr -CA ca.pem -CAkey ca-key.pem -out server-cert.pem
```

5.  为了让客户端对服务器进行身份验证，创建相关的客户端密钥和签名请求

```
openssl genrsa -des3 -out key.pem 2048
```

```
openssl req -subj '/CN=<此处填写主机名>' -new -key key.pem -out client.csr
```

6.  现在，创建一个扩展配置文件，使密钥适用于客户端身份验证

```
echo extendedKeyUsage = clientAuth > extfile.cnf
```

7.  对密钥进行签名

```
openssl x509 -req -days 365 -in client.csr -CA ca.pem -CAkey ca-key.pem -out cert.pem -extfile extfile.cnf
```

8.  使用以下命令从服务器和客户端密钥中删除密码

```
openssl rsa -in server-key.pem -out server-key.pem
```

```
openssl rsa -in key.pem -out key.pem
```

9.  现在，我们拥有了用于 TLS 身份验证的所有服务器证书、客户端证书和密钥。停止 `docker` 服务，并使用以下包含所有必要密钥的命令重新启动它

```
sudo service docker.io stop
```

```
docker -d --tlsverify --tlscacert=ca.pem --tlscert=server-cert.pem --tlskey=server-key.pem   -H=0.0.0.0:2376
```

**注意：** 如果您在 TLS 上运行 `docker`，它应该只运行在端口 `2376` 上。

10.  现在，从客户端，使用 `docker` 服务器的 IP 或 DNS 名称执行以下 `docker version` 命令

**注意：** 确保复制相关的客户端密钥文件以对 `docker` 服务器进行身份验证

```
docker --tlsverify --tlscacert=ca.pem --tlscert=cert.pem --tlskey=key.pem -H=172.31.1.21:2376 version
```

同样，您可以通过 HTTPS 连接 `docker` 服务器来运行所有 `docker` 命令。

到目前为止，我们已经学习了：

1.  如何以交互模式和守护模式创建容器。

2.  列出正在运行的容器。

3.  使用日志检查容器内正在运行的操作。

4.  优雅地停止正在运行的容器。

5.  从远程客户端访问 `docker` 服务器。

6.  通过 HTTPS 安全地访问 `docker` 服务器。

在下一章中，我们将介绍更高级的容器操作。