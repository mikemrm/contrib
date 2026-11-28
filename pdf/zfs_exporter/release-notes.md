## Usage

The exporter reads pool state through `/dev/zfs`, so the container needs access to that device.

```shell
docker run -d --name zfs_exporter \
  --privileged \
  --device /dev/zfs \
  -p 9134:9134 \
  ${IMAGE}
```

Metrics are served at `http://localhost:9134/metrics`.
