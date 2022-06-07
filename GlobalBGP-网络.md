GlobalBGP 是一种特殊的 network type，和 Overlay Network 一样，GlobalBGP 的 nodeSelector 字段必须为空，并且每个集群只能有一个 GlobalBGP 的 Network，集群内所有 type 为 `Underlay`、mode 为 `BGP` 的 Network 调度域会自动成为该 Network 的子集，也就是说，GlobalBGP 的 Network 的调度域为集群内所有 BGP Network 调度域之“和”

```yaml
apiVersion: networking.alibaba.com/v1
kind: Network
metadata:
  name: global-bgp
spec:
  type: GlobalBGP
```

