To install Hybridnet in an exist Kubernetes (version > 1.16) cluster, you need a Kubernetes Services Proxy implementation first, e.g., iptables/ipvs mode Kube-proxy, Cilium with `bpf.hostRouting` enabled. Because Hybridnet does not implement Kubernetes Services Proxy itself.

Then you need only two steps to build a simplest Hybridnet network environment:

## Initialize

Install Hybridnet components:

```bash
kubectl apply -f https://raw.githubusercontent.com/alibaba/hybridnet/main/yamls/hybridnet-init.yaml
kubectl apply -f https://raw.githubusercontent.com/alibaba/hybridnet/main/yamls/hybridnet-components.yaml
```

## Configure

You can define your own container network all the time in a Hybridnet cluster, by just applying **Network** and **Subnet** CRs. A Hybridnet cluster without **Network** and **Subnet** cannot work.

An overlay container network with one subnet will be the simplest way to get us a usable Kubernetes cluster. To do this, all you need is to apply one **Network** and **Subnet**, which also can be done by apply the sample yaml:

```bash
kubectl apply -f https://raw.githubusercontent.com/alibaba/hybridnet/main/yamls/overlay-sample.yaml
```

