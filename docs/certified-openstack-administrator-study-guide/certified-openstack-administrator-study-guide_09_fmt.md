# lsof /var/log/nova/*

COMMAND    PID USER   FD   TYPE DEVICE SIZE/OFF     NODE NAME

nova-comp 1408 nova    3w   REG  253,0   763552 34858285 /var/log/nova/nova-compute.log

nova-novn 1410 nova    3w   REG  253,0    16350 35522927 /var/log/nova/nova-novncproxy.log

nova-cond 4085 nova    3w   REG  253,0  1603975 35839626 /var/log/nova/nova-conductor.log

nova-sche 4086 nova    3w   REG  253,0  1612316 35839628 /var/log/nova/nova-scheduler.log

httpd     4209 nova    9w   REG  253,0   490304 35839631 /var/log/nova/nova-api.log

...

httpd     4217 nova    9w   REG  253,0    16360 34619037 /var/log/nova/nova-metadata-api.log

...

```
```

## 概述

OpenStack 计算服务是 OpenStack 的核心。你无法回避这个主题，因此应彻底学习本章。计算主题相当重要，因为运行计算资源正是 OpenStack 的主要目标。

下一章将介绍 OpenStack 的对象存储。