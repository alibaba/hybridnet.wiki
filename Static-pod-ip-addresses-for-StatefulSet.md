Hybridnet will keep the Pods' ip addresses retained if these Pods are belong to a StatefulSet. That means, once some Pods of a StatefulSet are created, their ip addresses will not change if the owner StatefulSet has not been deleted.

Retaining StatefulSet Pods' address is enabled by default. But it also brings problem if not all the StatefulSet Pods need their ip address to be retained. For an underlay Pod, having a static ip address will limit the range of Nodes that the Pod can be scheduled.

We can change the global default behavior of retaining StatefulSet Pod ip addresses by changing the `--default-ip-retain` parameter of hybridnet-manager and hybridnet-webhook Pods. Obviously, it's `true` by default.

Using a special annotation of `"networking.alibaba.com/ip-retain"` in the StatefulSet Pod, we can change the behavior of a single StatefulSet too, which is a higher priority setting than global behavior. For example:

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

If a StatefulSet Pod has a retained ip address and has been change to not retain ip address any more, the exist retained ip address will be reallocated after the Pod is rebuilt.
  
