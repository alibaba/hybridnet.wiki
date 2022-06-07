GlobalBGP 是一种特殊的 network type，和 Overlay Network 一样，GlobalBGP 的 nodeSelector 字段必须为空，并且每个集群只能有一个 GlobalBGP 的 Network，其调度域为集群内所有 type 为 `Underlay`、mode 为 `BGP` 的 Network 调度域之“合”

```yaml
apiVersion: networking.alibaba.com/v1
kind: Network
metadata:
  name: global-bgp
spec:
  type: GlobalBGP
  mode: GlobalBGP          # 可选，type 为 GlobalBGP 的 Network 只有 GlobalBGP mode
```

