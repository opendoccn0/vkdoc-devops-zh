# Stop processes if they sit idle for 10 minutes

`PassengerPoolIdleTime 600`

`Listen 8140`

```
<VirtualHost *:8140>

SSLEngine off
```