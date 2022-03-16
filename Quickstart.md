To install Hybridnet in an exist Kubernetes (version > 1.16) cluster, you need a Kubernetes Services Proxy implementation first, e.g., iptables/ipvs mode Kube-proxy, Cilium with `bpf.hostRouting` enabled. Because Hybridnet does not implement Kubernetes Services Proxy itself.

Install a helm chart to build a simplest Hybridnet network environment:
```bash
# Get Repo Info
helm repo add hybridnet https://alibaba.github.io/hybridnet/
helm repo update

# Install Chart
helm install hybridnet hybridnet/hybridnet -n kube-system
```
