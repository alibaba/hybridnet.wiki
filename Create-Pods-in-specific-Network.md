We can select a **Network** to create Pods by annotating the pod with `"networking.alibaba.com/specified-network"` set to a name of specific **Network**. For example:
```yaml
---
apiVersion: networking.alibaba.com/v1
kind: Network
metadata:
  name: underlay-network1
spec:
  netID: 0
  nodeSelector:
    network: network1
  switchID: physical-switch1
  type: Underlay

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: curl-deployment
spec:
  selector:
    matchLabels:
      app: curl
  replicas: 6
  template:
    metadata:
      annotations:
        networking.alibaba.com/specified-network: underlay-network1
      labels:
        app: curl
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