To deploy a hybridnet cluster with VLAN network, you can [install hybridnet](https://github.com/alibaba/hybridnet/wiki/Quickstart) with default configuration firstly, then [change the default network type](https://github.com/alibaba/hybridnet/wiki/Change-default-network-type) to Underlay. 

Look at the [VLAN underlay sample](https://github.com/alibaba/hybridnet/blob/main/samples/vlan-underlay.yaml), you will get the basic configuration of creating a VLAN Network. In a word, just create a Network with a `VLAN` valued `spec.mode` field  (or empty, `VLAN` is the default mode for an Underlay-type Network). 

Almost like creating an overlay environment, creating an VLAN underlay container network needs at least one underlay **Network** with `Vlan` mode (followed **Subnet**s is also needed, a Network always needs at least one Subnet to provide address management information).

The biggest difference between creating an Overlay Network and an Underlay Network is that we need to group Nodes in the cluster. Every Node in the same "Underlay Network" group needs to have some common networking properties, e.g., in the same VLAN, belongs to the same TOR switch.

The general description for a group of Nodes in the same VLAN Network is: at least one NIC on every node need to be attached to the same VLAN.

Hybridnet use Selector/Label in Kubernetes to differ nodes in different groups. To group Nodes in the cluster, we need to define a label for each group of Nodes and label each group of them with a different label (use `kubectl label` commands). Then we create a **Network** for every Node group with a specific `.spec.nodeSelector` field.

After a **Network** is created, the Nodes it select will be updated to its `status.nodeList` field, as follows.

```yaml
apiVersion: networking.alibaba.com/v1
kind: Network
...
status:
  ...
  nodeList:                                           # Selected nodes.
  - network-test00002
  - network-test00003
  ...
```

For VLAN network of hybridnet, hybridnet provide a capability combines the [macvlan](https://www.cni.dev/plugins/current/main/macvlan/) and [vlan](https://github.com/containernetworking/plugins/tree/master/plugins/main/vlan) CNI plugins (none of them is really used in hybridnet). Pod with VLAN mode send packets out though the Nodes' physical NIC directly, with or without a specific VLAN tag, always share the same MAC addresses with Nodes.

Before applying a VLAN **Subnet**, we need to make sure the **Subnet**'s gateway ip does exist in the environment and the NIC which hybridnet uses is attached to the same VLAN with the gateway ip. For example, if we want to apply a **Subnet** like this:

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

Let's suppose `eth0` is the actual NIC which Hybridnet is using. Value of `spec.netID` determines whether or not Hybirdnet will generate a vlan subinterface for `eth0`. If `spec.netID` is `0`, Hybridnet will use `eth0` as the output interface of container network packets, which means the container network packets will not get any VLAN id before getting through `eth0`. If `spec.netID` is not `0`, let's make it `10`, Hybridnet will generate a vlan subinterface named `eth0.10` as the output interface of container network packets, so the packets will get a VLAN tag of 10 before getting through `eth0`.

Talking back to gateway ip. If `spec.netID` is not `0`, we have to make sure the gateway ip is in the same VLAN of **Subnet**'s `spec.netID`. And if `spec.netID` is `0`, the gateway ip need to be in the same VLAN of Node. In another words, ARP requests (with or without an VLAN id, depends on `spec.netID`) to the gateway ip, pass through the NIC (`spec.netID` is `0`) or vlan subinterface (`spec.netID` is not `0`), needs to can be responded.

Just like physical machines in a VLAN network, if underlay pods are in the same CIDR, they communicate with each other by L2 direct link-layer packet switching. When it comes to the cross-subnet communication (except the traffic between overlay pods and underlay pods, which we will talk in [Hybrid networking](https://github.com/oecp/rama/wiki/Hybrid-networking)), it depends on the L3 routing capabilities of the router specified by `spec.range.gateway`. That also means, if the underlay pod need to be reachable for Nodes, some extra configuration on physical or virtual router might be required.