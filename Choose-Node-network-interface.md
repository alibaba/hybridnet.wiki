Like other most CNI implement, Hybridnet need an actual network interface of Node to take the responsibility of delivery of packets.

Hybridnet-daemon Pods controls the data plane configuration on every Node, e.g., iptables rule, policy routes, and are deployed by a DaemonSet. We can specify the actual Node network interface by `--prefer-vlan-interfaces` and `--prefer-vxlan-interfaces` parameters of hybridnet-daemon. For example:

```yaml
spec:
  template:
    spec:
      containers:
      - name: cni-daemon
        command:
        - sh
        - /hybridnet/start-daemon.sh
        args:
        - --prefer-vlan-interfaces=eth1,ens22
        - --prefer-vxlan-interfaces=eth0,ens23
```

Both of the two parameter support to be passed as a string of interface name list. Hybridnet-daemon will check if every interface name in the list (from left to right) exist on node and pick the first one that exist as the target network interface.