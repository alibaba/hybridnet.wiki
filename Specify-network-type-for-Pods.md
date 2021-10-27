Once a Pod's network type is specified, Hybridnet will always use resources of the specified type to create Pod. The `"networking.alibaba.com/network-type"` annotation of Pods' yaml is used to specify network type. For example:

```yaml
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
        networking.alibaba.com/network-type: Overlay       # All the Pods created by this deployment need to be overlay.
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