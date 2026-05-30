# 列出账户中配置的托管区

```
cmd> export AWS_PROFILE=gitops
```

```
cmd> aws route53 list-hosted-zones
```

```json
{
  "HostedZones": [
    {
      "Id": "/hostedzone/Z0239613358THNF4E3XP9",
      "Name": "gitops.rohitsalecha.com.",
      "CallerReference": "2022-02-20-24:35",
      "Config": {
        "PrivateZone": false
      },
      "ResourceRecordSetCount": 2
    }
  ]
}
```