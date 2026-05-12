# 存储命令

以下命令用于列出所有持久卷（PV）和持久卷声明（PVC）：

```
kubectl get pv
kubectl get pvc
```

以下命令用于显示名为 `ha-service` 的 PV 和名为 `ha-persistent-volume-claim` 的 PVC 的详细信息。这些命令输出的末尾会显示事件，这些事件对于调试很有帮助。

```
kubectl describe pv ha-persistent-volume
kubectl describe pvc ha-persistent-volume-claim
```

以下命令用于显示与某个 pod 关联的 PV 和 PVC 详情：

```
kubectl get pod ha-pod-pv -o custom-columns='POD_NAME:.metadata.name, POD_VOLUME_NAME:.spec.volumes[0].name, POD_VOLUME_PVC:.spec.volumes[0].persistentVolumeClaim.claimName'
```

以下命令用于删除 PV 和 PVC：

```
kubectl delete pv ha-persistent-volume
kubectl delete pvc ha-persistent-volume-claim
```

以下命令用于列出所有配置映射和机密信息：

```
kubectl get configmap
kubectl get cm
kubectl get secret
```

