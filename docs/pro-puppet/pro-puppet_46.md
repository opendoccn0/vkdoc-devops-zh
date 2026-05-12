# Stop processes if they sit idle for 10 minutes
PassengerPoolIdleTime 600
```

其次，创建文件 `/etc/httpd/conf.d/puppetmaster_proxy.conf`，用于配置 SSL 终止和负载均衡。如 Listing 4-13 所示，该文件同样包含一些与早期配置相同的配置，特别是与 SSL 证书文件路径相关的部分。请仔细检查以确保已根据您的环境进行了调整。

***Listing 4-13***。`puppetmaster_proxy.conf` 文件的内容

```
[root@pupept-master-1 ∼]#cat /etc/httpd/conf.d/puppetmaster_proxy.conf
