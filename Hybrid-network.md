It's always encouraged to use a "Hybrid mode" to deploy a Hybridnet cluster, especially for providers who need to deploy PaaS/SaaS production base on Kubernetes in private cloud environments. While overlay and underlay network can also be used separately. 

Thinking about that you need to deploy Kubernetes for thousands of organizations or companies in their private cloud environments, the underlaying network infrastructures under the container network can be extremely complicated, because different IT teams of every organization(or company) will have different idea for network management.

Overlay container network is always welcome to adapt to different complicating network environments, because it's naturally decoupled from the underlaying network infrastructure. But people sometimes get trouble using an overlay container network:
1. IP addresses in an overlay container network is unreachable for addresses outside the cluster 
2. Overlay techs have extra performance loss

Based on such assumption, the underlay network in Hybridnet is designed to provide a method to interconnect the container network and network environment outside the cluster. Meanwhile, the magic is, overlay network and underlay network can work together in a Hybridnet cluster.

For the both direction accessing between overlay Pods and underlay Pods, Hybridnet will consider it a special case for overlay traffic and build connections for it. But when it comes to the traffic between underlay Pods(or underlay pods to Nodes and addresses outside the cluster), it will still be handled as underlay traffic.

> To be more clearly, you can regard the ip address of underlay Pod as two: an overlay ip address and an underlay ip address which have the same value. An underlay Pod use its overlay ip address when it communicates with an overlay Pod, and use its underlay ip address in other situations. Since this, obviously, all the **Subnet** cannot be overlapped whether it is underlay or overlay.

Using underlay and overlay network at the same time, we can keep the both advantages of overlay network's being decoupled from the underlaying network infrastructure and underlay network's high performance. For the private cloud service providers, they can also simplify their network deploying solution by keep the core platform components in overlay mode and add underlay network configuration optionally.

