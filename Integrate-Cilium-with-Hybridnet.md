Hybridnet does not implement Kubernetes service and policy itself. Normally, we cannot just deploy Hybridnet without Kube-proxy. But except Kube-proxy, there are many other choices for Kubernetes service implementation. 

[Cilium](https://cilium.io/) is an ebpf-based networking and security system. It provides a more efficient service/policy implementation and advanced operating metrics. Here we will provide a method to deploy a Kubernetes cluster along with Hybridnet and Cilium (without Kube-proxy).


