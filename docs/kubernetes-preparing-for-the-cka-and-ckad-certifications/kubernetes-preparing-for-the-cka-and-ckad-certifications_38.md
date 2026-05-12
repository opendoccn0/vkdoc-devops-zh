# ls /mnt/db-files/
PG_VERSION    pg_multixact  pg_tblspc
base          pg_notify     pg_twophase
global        pg_replslot   pg_wal
pg_commit_ts  pg_serial     pg_xact
pg_dynshmem   pg_snapshots  postgresql.auto.conf
pg_hba.conf   pg_stat       postgresql.conf
pg_ident.conf pg_stat_tmp   postmaster.opts
pg_logical    pg_subtrans   postmaster.pid
```

### 清理

持久卷很昂贵。请记得在不再需要时删除 NFS 卷：

```
$ gcloud filestore instances delete nfs-server \
  --project=$(gcloud config get-value project) \
  --zone=$(gcloud config get-value compute/zone)
```

### 使用自动配置的持久卷

通常，云中的 Kubernetes 引擎提供自动配置的持久卷。例如，在 Google Cloud GKE 中，GCE 持久磁盘用于自动配置的持久卷。

首先，部署一个 Kubernetes 集群：



`gcloud beta container clusters create "kluster"` \
`--project $(gcloud config get-value project)` \
`--zone $(gcloud config get-value compute/zone)` \
`--cluster-version "1.15.12-gke.2"` \
`--machine-type "g1-small"` \
`--image-type "COS"` \
`--disk-type "pd-standard"` \
`--disk-size "30"` \
`--num-nodes "1"`

[...]

`gcloud container clusters get-credentials kluster` \
`--zone $(gcloud config get-value compute/zone)` \
`--project $(gcloud config get-value project)`

# 第 12 章 持久卷

现在创建一个 PVC：

```yaml
