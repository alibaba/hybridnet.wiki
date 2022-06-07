对于 StatefulSet 类型的 workload，hybridnet 支持其 Pod 自动固定 IP。如果一个 StatefulSet 类型的 Pod 开启了固定 IP 支持，它的地址一旦被分配之后在整个 StatefulSet 的生命周期内不会再发生变化

“StatefulSet 固定 IP” 是默认启用的行为，但是在 Underlay 网络环境下，如果 StatefulSet Pod 需要重启后能够迁移调度域，固定 IP 的行为会导致问题，因为一旦 Underlay 的 Pod 被固定了 IP，其调度域也随之被固定。这种情况下，可以通过对于单独某个 StatefulSet 设置开启/关闭固定 IP 行为（优先于全局默认行为）

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: curl-ss
spec:
  selector:
    matchLabels:
      app: curl-ss
  replicas: 3
  serviceName: "curl"
  template:
    metadata:
      annotations:
        networking.alibaba.com/ip-retain: "false"        # Stop retaining ip addressed for the StatefulSet. 
      labels:
        app: curl-ss
    spec:
      containers:
      - args:
        - -c
        - sleep 999999999
        command:
        - /bin/sh
        name: curl
        image: tutum/curl:alpine
```

如果要关闭全局的 “StatefulSet 固定 IP” 行为，可以通过

```
helm upgrade hybridnet hybridnet/hybridnet -n kube-system --set defaultIPRetain=false
```