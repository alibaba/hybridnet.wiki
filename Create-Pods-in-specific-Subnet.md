Annotate the pod with `"networking.alibaba.com/specified-subnet"` set to a name of specific **Subnet**, while a **Network** should also be specified. For example:
```yaml
---
apiVersion: networking.alibaba.com/v1
kind: Network
metadata:
  name: network1
spec:
  netID: 4
  type: Overlay
  switchID: "switch1"

---
apiVersion: networking.alibaba.com/v1
kind: Subnet
metadata:
  name: subnet1
spec:
  network: network1
  netID: 0
  range:
    version: "4"
    cidr: "192.168.56.0/24"
    gateway: "192.168.56.1"
  config:
    macNatEnable: true 
    private: true 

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
        networking.alibaba.com/specified-network: network1 
        networking.alibaba.com/specified-subnet: subnet1 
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