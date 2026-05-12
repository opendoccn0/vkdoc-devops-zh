# The following client headers record authentication information for downstream workers.
    RequestHeader set X-SSL-Subject %{SSL_CLIENT_S_DN}e
    RequestHeader set X-Client-DN %{SSL_CLIENT_S_DN}e
    RequestHeader set X-Client-Verify %{SSL_CLIENT_VERIFY}e

<Location />
      SetHandler balancer-manager
      Order allow,deny
      Allow from all
    </Location>

ProxyPass / balancer://puppetmaster/
    ProxyPassReverse / balancer://puppetmaster/
    ProxyPreserveHost On

</VirtualHost>
```


好的，作为高级文档工程师和翻译员，我将遵循您的所有注意事项，将给定的英文文本翻译成中文。


第三步，创建文件 `/etc/httpd/conf.d/puppetmaster_worker_1.conf`，如代码清单 4-14 所示，我们将在此文件中创建一个工作进程。

**代码清单 4-14.** `puppetmaster_worker_1.conf` 文件

```
[root@pupept-master-1 ∼]#cat /etc/httpd/conf.d/puppetmaster_worker_1.conf
Listen 18140
<VirtualHost 127.0.0.1:18140>
SSLEngine off

