It's always encouraged to use a "Hybrid mode" to deploy a cluster in Hybridnet, especially for providers who need to deploy PaaS/SaaS production base on Kubernetes in private cloud environments.

Thinking about that you need to deploy Kubernetes for thousands of organizations or companies in their private cloud environments, the underlaying network infrastructures under the container network can be extremely complicated, because different IT teams of every organization(or company) will have different idea for network management.

Overlay container network is always welcome to adapt to different complicating network environments, because it's naturally decoupled from the underlaying network infrastructure. But people sometimes get trouble using an overlay container network:
1. IP addresses in an overlay container network is unreachable for addresses outside the cluster 
2. Overlay techs have extra performance loss

Based on such assumption, the underlay network in Hybridnet is designed to provide a method to interconnect the container network and network environment outside the cluster.


