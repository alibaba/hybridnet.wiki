Creating an overlay network is exactly what we do in [Quickstart](https://github.com/oecp/rama/wiki/Quickstart). 

If you have not installed Hybridnet in the cluster, first you need to [initialize Hybridnet components](https://github.com/alibaba/hybridnet/wiki/Quickstart#initialize). 

Just like what we see in the [overlay sample yaml](https://github.com/alibaba/hybridnet/blob/main/samples/vxlan-overlay.yaml), at least one **Subnet** and one overlay **Network** is needed.

Though the maximum number of overlay **Network** is 1 for every cluster, you can create an overlay **Network** with multiple **Subnet**, all the fields of **Network** and **Subnet** CRD is introduced in [API description](https://github.com/alibaba/hybridnet/blob/main/docs/crd.md). 