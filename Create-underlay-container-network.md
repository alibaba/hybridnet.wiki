If you have not installed Hybridnet in the cluster, first you need to [initialize Hybridnet components](https://github.com/alibaba/hybridnet/wiki/Quickstart#initialize). 

Almost like creating an overlay environment, at least one **Subnet** and one underlay **Network** is needed to create an underlay container network environment, but the biggest difference is we need to decide how to group Nodes in the cluster. The general description for a group of Nodes in the same **Network** is: the NICs actually used by underlay container network on every node need to be attached to the same VLAN.

Hybridnet use Selector/Label in Kubernetes to differ nodes in different groups. To group Nodes in the cluster, we need to define a label for each group of Nodes and label each group of them with a different label. Then we need to create a **Network** for every Node group, which has a specific `.spec.nodeSelector` field for the group label.

After a **Network** is created, the Nodes it select will be updated to its `status.nodeList` field, as follows.

```yaml
apiVersion: networking.alibaba.com/v1
kind: Network
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"networking.alibaba.com/v1","kind":"Network","metadata":{"annotations":{},"name":"underlay-network1"},"spec":{"netID":0,"nodeSelector":{"network":"network1"},"switchID":"physical-switch1","type":"Underlay"}}
  creationTimestamp: "2021-10-12T09:50:11Z"
  generation: 1
  name: underlay-network1
  resourceVersion: "6248639"
  uid: db4d20aa-1a8a-4dfd-9d02-29a9278e5ff8
spec:
  netID: 0
  nodeSelector:
    network: network1
  switchID: physical-switch1
  type: Underlay
status:
  lastAllocatedSubnet: underlay-subnet1
  nodeList:                                           # Selected nodes.
  - network-test00002
  - network-test00003
  statistics:
    available: 241
    total: 247
    used: 6
  subnetList:
  - underlay-subnet1
```

A **Network** need at least one **Subnet** to provide address management information for Pod ip address allocation. For underlay container network, Hybridnet provide a capability which is almost the combination of [macvlan](https://www.cni.dev/plugins/current/main/macvlan/) and [vlan](https://github.com/containernetworking/plugins/tree/master/plugins/main/vlan) cni implement. Underlay Pod ip addresses in Hybridnet seems like a series of extra ip addresses on K8s Nodes (use the same MAC addresses), which can also send out packets with a specific VLAN id.

Before applying a **Subnet**, we need to make sure the **Subnet**'s gateway ip does exist in the environment and the NIC which Hybridnet use is attached to the same VLAN with the gateway ip.

For example, if we want to apply a **Subnet** like this:

```yaml
---
apiVersion: networking.alibaba.com/v1
kind: Subnet
metadata:
  name: underlay-subnet1
spec:
  network: underlay-network1
  netID: 0
  range:
    version: "4"
    cidr: "192.168.56.0/24"
    gateway: "192.168.56.1"
```

Let's suppose `eth0` is the actual NIC which Hybridnet is using. Value of `spec.netID` determines whether or not Hybirdnet will generate a vlan subinterface for `eth0`. If `spec.netID` is 0, Hybridnet will use `eth0` as the output interface of container network packets, which means the container network packets will not get any VLAN id before getting through `eth0`. If `spec.netID` is not 0, let's make it 10, Hybridnet will generate a vlan subinterface named `eth0.10` as the output interface of container network packets, so the packets will get a VLAN id of 10 before getting through `eth0`.

Talking back to gateway ip. We need to make sure the gateway ip is in the same VLAN of **Subnet**'s `spec.netID` if `spec.netID` is not 0. And if `spec.netID` is 0, the gateway ip need to be in the same VLAN of Node. In another words, an ARP packet (with or without an VLAN id, depends on `spec.netID`), requests to gateway ip and is sent through the NIC that Hybridnet is using, needs to can be responded.

Just like an single-ip-address machine, underlay pods communicate with each other by directly link-layer packet switching if they are in the same CIDR, and need to rely on the capability of router which the gateway ip refers to when it comes to the cross-subnet communication (except the traffic between overlay pods and underlay pods, which we will talk in [Hybrid networking](https://github.com/oecp/rama/wiki/Hybrid-networking)). That also means, the underlay pod subnets of Hybridnet should always reachable from the ip addresses of Nodes, which maybe require some extra configuration on physical or virtual router machine.