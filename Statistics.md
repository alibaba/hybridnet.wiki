Using `kubectl` command to check **Network**/**Subnet**/**IPInstance** CR objects, you can get the statistics of network resources easily. For example:

```bash
[root@network-test00002 ~]# kubectl get network
NAME                NETID   SWITCHID
overlay-network     4       virtual-switch
underlay-network1   0       physical-switch1
[root@network-test00002 ~]#
[root@network-test00002 ~]#
[root@network-test00002 ~]# kubectl get subnet
NAME                      VERSION   CIDR              START          END   GATEWAY        TOTAL   USED   AVAILABLE   NETID   NETWORK
overlay-subnet-conflict   4         10.14.130.0/24                         10.14.130.1    253     0      253                 overlay-network
overlay-subnet1           4         10.14.100.0/24                         10.14.100.1    253     2      251                 overlay-network
underlay-subnet1          4         192.168.56.0/24   192.168.56.8         192.168.56.1   247     6      241         0       underlay-network1
[root@network-test00002 ~]#
[root@network-test00002 ~]#
[root@network-test00002 ~]# kubectl get ipinstance -n default
NAME            IP                 GATEWAY        PODNAME                                      NODE                SUBNET             NETWORK
192-168-56-16   192.168.56.16/24   192.168.56.1   nginx-deployment-fb7b8d877-97k5m             network-test00003   underlay-subnet1   underlay-network1
192-168-56-17   192.168.56.17/24   192.168.56.1   nginx-deployment-fb7b8d877-m8srv             network-test00003   underlay-subnet1   underlay-network1
192-168-56-18   192.168.56.18/24   192.168.56.1   nginx-deployment-fb7b8d877-49t5n             network-test00003   underlay-subnet1   underlay-network1
192-168-56-19   192.168.56.19/24   192.168.56.1   nginx-deployment-underlay-5598684bd5-7cx7q   network-test00003   underlay-subnet1   underlay-network1
192-168-56-20   192.168.56.20/24   192.168.56.1   nginx-deployment-underlay-5598684bd5-z7zkj   network-test00003   underlay-subnet1   underlay-network1
192-168-56-21   192.168.56.21/24   192.168.56.1   nginx-deployment-underlay-5598684bd5-qfvd5   network-test00003   underlay-subnet1   underlay-network1
```