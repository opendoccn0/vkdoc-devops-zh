# Obtain Authentication Information from Client Request Headers
SetEnvIf X-Client-Verify "(.*)" SSL_CLIENT_VERIFY=$1
SetEnvIf X-SSL-Client-DN "(.*)" SSL_CLIENT_S_DN=$1

PassengerEnabled On
    DocumentRoot /usr/share/puppet/rack/puppetmasterd/public/
    <Directory /usr/share/puppet/rack/puppetmasterd/>
        Options None
        AllowOverride None
        Order Allow,Deny
        Allow from All
    </Directory>

ErrorLog /var/log/httpd/puppetmaster_worker_error.log
CustomLog /var/log/httpd/puppetmaster_worker_access.log combined

</VirtualHost>
```

如你所见，这个主机被配置为仅运行一个 Passenger，并且配置为在标准 Puppet 端口 8140 上运行。

接下来，我们需要将外部工作进程添加到负载均衡器的配置中。修改`/etc/httpd/conf.d/puppetmaster_proxy.conf`，使其包含 Puppet 代理组的另一个成员，如列表 4-30 所示。

**列表 4-30**. `/etc/httpd/conf.d/puppetmaster_proxy.conf`片段

```
