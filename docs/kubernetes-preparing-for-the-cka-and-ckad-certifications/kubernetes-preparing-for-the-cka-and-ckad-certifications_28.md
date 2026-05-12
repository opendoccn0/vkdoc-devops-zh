# Ingress 多路复用与 HTTPS

`<html><body><h1>It works!</h1></body></html>` 现在，让我们通过部署第二个 Web 应用（这次使用 `kennship/http-echo` 镜像），在同一 Ingress 上多路复用多个应用：

```
$ kubectl create deployment echo --image=kennship/http-echo
deployment.apps/echo created

$ kubectl expose deployment echo --port 3000
service/echo exposed

$ kubectl delete ingress webapp-ingress
ingress.extensions "webapp-ingress" deleted

$ kubectl apply -f - <<EOF
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: plex-ingress
spec:
  rules:
  - host: webapp.com
    http:
      paths:
      - path: /
        backend:
          serviceName: webapp
          servicePort: 80
  - host: echo.com
    http:
      paths:
      - path: /
        backend:
          serviceName: echo
          servicePort: 3000
EOF
```

**第 10 章 发现与负载均衡**

现在，我们可以通过使用不同的主机名来访问不同的应用：

```
$ curl -H 'Host: echo.com' http://$WORKER_IP:$HTTP_PORT/
{"path":"/","headers":{"host":"echo.com","x-request-id":"3502371d3a479598bc393aa61a8b6896","x-real-ip":"10.240.0.20","x-forwarded-for":"10.240.0.20","x-forwarded-host":"echo.com","x-forwarded-port":"80","x-forwarded-proto":"http","x-scheme":"http","user-agent":"curl/7.58.0","accept":"*/*"},"method":"GET","body":{},"fresh":false,"hostname":"echo.com","ip":"::ffff:10.244.1.49","ips":[],"protocol":"http","query":{},"subdomains":[],"xhr":false}

$ curl -H 'Host: webapp.com' http://$WORKER_IP:$HTTP_PORT/
<html><body><h1>It works!</h1></body></html>
```

#### HTTPS 与 Ingress

如果你尝试通过 HTTPS 协议连接到 Ingress 控制器的 HTTPS 端口（此处为 `31296`），你会发现 Ingress 控制器正在使用一个假证书：

```
$ curl -k -v -H 'Host: webapp.com' https://$WORKER_IP:$HTTPS_PORT/
[...]
* Server certificate:
*  subject: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
*  start date: Jan 17 16:59:01 2020 GMT
*  expire date: Jan 16 16:59:01 2021 GMT
*  issuer: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
[...]
```

**第 10 章 发现与负载均衡**

让我们使用自己的证书，在此示例中为自动生成的证书，但后续流程与使用签名证书相同。首先，生成证书，然后创建一个包含该证书的 TLS 密钥：

```
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -out echo-ingress-tls.crt \
  -keyout echo-ingress-tls.key \
  -subj "/CN=echo.com/O=echo-ingress-tls"
[...]

$ kubectl create secret tls echo-ingress-tls \
  --key echo-ingress-tls.key \
  --cert echo-ingress-tls.crt
secret/echo-ingress-tls created
```

然后向 Ingress 资源中添加一个章节：

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: plex-ingress
spec:
  tls:
  - hosts:
    - echo.com
    secretName: echo-ingress-tls
  rules:
  - host: webapp.com
    http:
      paths:
      - path: /
        backend:
          serviceName: webapp
          servicePort: 80
  - host: echo.com
    http:
      paths:
      - path: /
        backend:
          serviceName: echo
          servicePort: 3000
```

**第 10 章 发现与负载均衡**

通过这些更改，对 `echo.com` 的请求现在将使用这个新证书：

```
$ curl -k -v --resolve echo.com:$HTTPS_PORT:$WORKER_IP https://echo.com:$HTTPS_PORT/
[...]
* Server certificate:
*  subject: CN=echo.com; O=echo-ingress-tls
*  start date: Jan 17 18:10:33 2020 GMT
*  expire date: Jan 16 18:10:33 2021 GMT
*  issuer: CN=echo.com; O=echo-ingress-tls
*  SSL certificate verify result: self signed certificate (18), continuing anyway.
[...]
```

而 `webapp.com` 仍将使用默认证书：

```
$ curl -k -v --resolve webapp.com:$HTTPS_PORT:$WORKER_IP https://webapp.com:$HTTPS_PORT
[...]
```

**第 10 章 发现与负载均衡**

```
* Server certificate:
*  subject: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
*  start date: Jan 17 16:59:01 2020 GMT
*  expire date: Jan 16 16:59:01 2021 GMT
*  issuer: O=Acme Co; CN=Kubernetes Ingress Controller Fake Certificate
[...]
```

## 第 11 章 安全



Kubernetes 是一个安全系统：你首先需要作为普通用户或服务账户完成身份验证；随后，授权系统会验证你是否有权执行所请求的操作。

此外，还可以通过定义安全上下文来限制容器在宿主机上的权限，并通过定义网络策略来限制容器在网络中的权限。

### 身份验证

Kubernetes 定义了两种用户：普通用户和服务账户。

#### 普通用户身份验证

普通用户不由 Kubernetes API 管理。你必须有一个外部系统来管理用户及其凭据。普通用户的身份验证可以通过不同方法处理：

- 客户端证书
- HTTP 基本认证
- 持有者令牌
- 身份验证代理

© Philippe Martin 2021

P. Martin，*Kubernetes*，[`doi.org/10.1007/978-1-4842-6494-2_11`](https://doi.org/10.1007/978-1-4842-6494-2_11#DOI)

#### 客户端证书身份验证

当使用 `kubeadm` 安装集群时，API 服务器会配置以下选项：

`--client-ca-file=/etc/kubernetes/pki/ca.crt`

此选项对于集群启用客户端证书身份验证是必需的。`ca.crt` 文件包含证书颁发机构。

对于新用户，第一步是创建证书签名请求 (CSR)：

```
# 创建私钥
$ openssl genrsa -out user.key 4096
[...]
```

创建 `csr.cnf` 配置文件以生成 CSR：

```
[ req ]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn

[ dn ]
CN = user
O = company

[ v3_ext ]
authorityKeyIdentifier=keyid,issuer:always
basicConstraints=CA:FALSE
keyUsage=keyEncipherment,dataEncipherment
extendedKeyUsage=serverAuth,clientAuth
```

创建 CSR：

```
$ openssl req -config ./csr.cnf -new -key user.key -nodes -out user.csr
```

第二步，集群管理员需要使用 Kubernetes API 提供的 `CertificateSigningRequest` 资源来签名 CSR：

```
# 将用户 CSR 写为 base64 数据
$ export CSR=$(cat user.csr | base64 | tr -d '\n')

# 为 CertificateSigningRequest 创建模板
$ cat > user-csr.yaml <<EOF
apiVersion: certificates.k8s.io/v1beta1
kind: CertificateSigningRequest
metadata:
  name: user-csr
spec:
  groups:
  - system:authenticated
  request: ${CSR}
  usages:
  - digital signature
  - key encipherment
  - server auth
  - client auth
EOF

# 将 CSR 数据插入模板并应用
$ cat user-csr.yaml | envsubst | kubectl apply -f -
certificatesigningrequest.certificates.k8s.io/user-csr created

# 验证 CSR 资源已创建
$ kubectl get certificatesigningrequests.certificates.k8s.io user-csr
NAME      AGE   REQUESTOR          CONDITION
user-csr  52s   kubernetes-admin   Pending

# 批准证书
$ kubectl certificate approve user-csr
certificatesigningrequest.certificates.k8s.io/user-csr approved

# 验证 CSR 已批准并签发
$ kubectl get certificatesigningrequests.certificates.k8s.io user-csr
NAME      AGE     REQUESTOR          CONDITION
user-csr  2m17s   kubernetes-admin   Approved,Issued

# 提取已签发的证书
$ kubectl get csr user-csr -o jsonpath='{.status.certificate}' | base64 --decode > user.crt
```

第三步，管理员需要为用户创建 kubeconfig 文件。

kubeconfig 文件包含三部分：服务器信息、用户信息和上下文信息。

命令 `kubectl config set-cluster` 用于写入服务器信息。

注意以下命令中 `--kubeconfig=userconfig` 标志的存在。当设置此标志时，`kubectl` 工具将操作该文件，而不是默认的 `~/.kube/config` 文件：

```
$ CLUSTER_ENDPOINT=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')
$ CLUSTER_CA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
$ echo -n $CLUSTER_CA | base64 -d > cluster.crt
```



`$` `CLUSTER_NAME=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].name}')`

`$` `kubectl --kubeconfig=userconfig config set-cluster $CLUSTER_`  
`NAME \`  
`--server=$CLUSTER_ENDPOINT \`  
`--certificate-authority=cluster.crt --embed-certs`

`Cluster "cka" set.`

`kubectl config set-credentials` 命令用于写入用户信息：

`$` `USER_NAME=user`

`$` `kubectl --kubeconfig=userconfig config set-credentials $USER_`  
`NAME \`  
`--client-certificate=user.crt --embed-certs`

`User "user" set.`

`kubectl config set-context` 命令用于写入上下文信息，`kubectl config use-context` 用于选择当前上下文：

`$` `kubectl --kubeconfig=userconfig config set-context default \`  
`--cluster=$CLUSTER_NAME \`  
`--user=$USER_NAME \`  
`--namespace=default`

`Context "default" created.`

`$` `kubectl --kubeconfig=userconfig config use-context default Switched to context "default".`

