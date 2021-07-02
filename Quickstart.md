To install Rama in a exist Kubernetes (version > 1.16) cluster, you need only two steps:

## Step 1:

Install Rama components:

```bash
kubectl apply -f https://raw.githubusercontent.com/oecp/rama/master/yamls/rama-init.yaml
kubectl apply -f https://raw.githubusercontent.com/oecp/rama/master/yamls/rama-components.yaml
```

## Step 2:

You can define your own container network all the time in a Rama cluster, by just applying **Network** and **Subnet** CRs. A Rama cluster without **Network** and **Subnet** cannot work.

An overlay container network with one subnet will be the simplest way to get us a usable Kubernetes cluster. To do this, all you need is to apply one **Network** and **Subnet**, which also can be done by apply the sample yaml:

```bash
kubectl apply -f https://raw.githubusercontent.com/oecp/rama/master/yamls/overlay-sample.yaml
```

