Using the helm chart in [Quickstart](https://github.com/oecp/rama/wiki/Quickstart), an overlay Network will always be created. The "init" Network/Subnet can be configured with `helm` commands such as:

```shell
helm install hybridnet hybridnet/hybridnet -n kube-system --set initNetworkConfig.cidr=100.65.0.0/16 --set initNetworkConfig.vxlanID=100
```

Hybridnet use VXLAN as the only encapsulation protocol to build overlay network. Differ from Flannel, hybridnet will not allocate subnets for every node, which give a great flexibility.

Just like what we see in the [overlay sample yaml](https://github.com/alibaba/hybridnet/blob/main/samples/vxlan-overlay.yaml), at least one **Subnet** and one overlay **Network** is needed.

Though only one overlay **Network** is allowed for every hybridnet cluster, you can create an overlay **Network** with multiple **Subnet**, all the fields of **Network** and **Subnet** CRD is introduced in [API description](https://github.com/alibaba/hybridnet/blob/main/docs/crd.md). 