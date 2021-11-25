Hybridnet does not implement Kubernetes service and policy itself. Normally, we cannot just deploy Hybridnet without Kube-proxy. But except Kube-proxy, there are many other choices for Kubernetes service implementation. 

[Cilium](https://cilium.io/) is an ebpf-based networking and security system. It provides a more efficient service/policy implementation and lots of advanced operating metrics. Here we provide an experimental method to deploy a Kubernetes cluster along with Hybridnet and Cilium (without Kube-proxy).

The integration solution is based on Cilium's [Generic Veth Chaining](https://docs.cilium.io/en/v1.10/gettingstarted/cni-chaining-generic-veth/).

## Environment information

Cilium has a specific description for [system requirements](https://docs.cilium.io/en/v1.10/operations/system_requirements/). In this experiment, we use such a environment:
* Two ECS machines on [aliyun.com](aliyun.com), one master and one worker.
* Centos 8 OS for kernel version of 4.18.0-348.2.1.el8_5.x86_64
* Cilium version: 1.10.5
* Kubernetes version: 1.20.13
* Helm version: 3.7.1

## Deploy a cluster without Kube-proxy

Initialize the control-plane node via `kubeadm init` and skip the installation of the `kube-proxy` add-on:
`kubeadm init --kubernetes-version=v1.20.13 --skip-phases=addon/kube-proxy`

## Deploy Cilium for Kubernetes service

Create a **chaining.yaml** ConfigMap based on the following template:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cni-configuration
  namespace: kube-system
data:
  cni-config: |-
    {
      "name": "generic-veth",
      "cniVersion": "0.3.1",
      "plugins": [
        {
          "type":"hybridnet",
          "server_socket":"/run/cni/hybridnet.sock"
        },
        {
          "type": "portmap",
          "snat": true,
          "capabilities": {"portMappings": true}
        },
        {
          "type": "cilium-cni"
        }
      ]
    }
```

Install Cilium 1.10.5:
```shell
helm repo add cilium https://helm.cilium.io/

helm install cilium cilium/cilium --version 1.10.5 \
    --namespace kube-system \
    --set cni.chainingMode=generic-veth \
    --set cni.customConf=true \
    --set cni.configMap=cni-configuration \
    --set tunnel=disabled \
    --set enableIPv4Masquerade=false \
    --set kubeProxyReplacement=strict \
    --set k8sServiceHost=<api-server-ip> \
    --set k8sServicePort=<api-server-port> \
    --set bpf.hostRouting=true 
```

## Deploy Hybridnet

Deploy Hybridnet with an overlay Network according to [Quickstart](https://github.com/oecp/rama/wiki/Quickstart).

For every node of cluster, remove the Hybridnet configuration file:
`rm /etc/cni/net.d/00-hybridnet.conflist`

> The `coredns-xxx` pods need to be deleted for restaring after configuration file on every node is removed.

## Connectivity test

Reference to [cilium connectivity tests doc](https://docs.cilium.io/en/v1.10/operations/troubleshooting/#cilium-connectivity-tests), we test if Cilium and Hybridnet are working correctly by such commands:
```
kubectl create ns cilium-test
kubectl apply --namespace=cilium-test -f https://raw.githubusercontent.com/cilium/cilium/v1.10/examples/kubernetes/connectivity-check/connectivity-check.yaml
```


In the experimental environment, we get the results above: (`pod-to-external-fqdn-allow` failed just because the access to **www.google.com** is forbidden on these ECS machines)
```
[root@iZf8zcj7vnz8u4jzgg9lgaZ ~]# kubectl get po -n -owide -n cilium-test -owide
NAME                                                     READY   STATUS             RESTARTS   AGE     IP              NODE                      NOMINATED NODE   READINESS GATES
echo-a-56f9849b6b-mnnv9                                  1/1     Running            0          8m45s   10.14.100.61    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
echo-b-5898f8c6c4-fgmtp                                  1/1     Running            0          8m45s   10.14.100.62    izf8zcj7vnz8u4jzgg9lgaz   <none>           <none>
echo-b-host-7b949c7b9f-48kwr                             1/1     Running            0          8m45s   172.19.18.241   izf8zcj7vnz8u4jzgg9lgaz   <none>           <none>
host-to-b-multi-node-clusterip-6c4db976b5-k5hfr          1/1     Running            0          8m44s   172.19.18.245   izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
host-to-b-multi-node-headless-68d54bb4b7-nfrh8           1/1     Running            1          8m43s   172.19.18.245   izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-a-9dc6d768c-bzdm7                                 1/1     Running            0          8m45s   10.14.100.63    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-a-allowed-cnp-5ff69578c5-q6xdc                    1/1     Running            0          8m44s   10.14.100.66    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-a-denied-cnp-64d7765ddf-mnthb                     1/1     Running            0          8m45s   10.14.100.65    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-b-intra-node-nodeport-5c8cd69ff5-ftxgj            1/1     Running            0          8m43s   10.14.100.71    izf8zcj7vnz8u4jzgg9lgaz   <none>           <none>
pod-to-b-multi-node-clusterip-7b5854d46c-mv8cv           1/1     Running            0          8m44s   10.14.100.68    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-b-multi-node-headless-77b698d8f5-prfrx            1/1     Running            1          8m44s   10.14.100.69    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-b-multi-node-nodeport-84fdc88d9f-vnzf4            1/1     Running            0          8m43s   10.14.100.70    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-external-1111-6b96d6cc7-7b6sw                     1/1     Running            0          8m45s   10.14.100.64    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
pod-to-external-fqdn-allow-google-cnp-6d8b6d59fc-687tr   0/1     CrashLoopBackOff   6          8m44s   10.14.100.67    izf8zcj7vnz8u4jzgg9lgbz   <none>           <none>
[root@iZf8zcj7vnz8u4jzgg9lgaZ ~]#
[root@iZf8zcj7vnz8u4jzgg9lgaZ ~]# kubectl get node -owide
NAME                      STATUS   ROLES                  AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE         KERNEL-VERSION                 CONTAINER-RUNTIME
izf8zcj7vnz8u4jzgg9lgaz   Ready    control-plane,master   45m   v1.20.9   172.19.18.241   <none>        CentOS Linux 8   4.18.0-348.2.1.el8_5.x86_64    docker://20.10.11
izf8zcj7vnz8u4jzgg9lgbz   Ready    <none>                 44m   v1.20.9   172.19.18.245   <none>        CentOS Linux 8   4.18.0-240.22.1.el8_3.x86_64   docker://20.10.11
```

