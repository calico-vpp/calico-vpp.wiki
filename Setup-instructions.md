# Step 0 : provision a Kubernetes cluster

You may skip this step if you already have a new Kubernetes cluster available for testing. Otherwise, follow these steps to create a 3-node (1 master, 2 minions) Kubernetes cluster on a machine.

## Requirements
- Hardware requirements: 16 CPU, 64GB RAM, 100GB disk
- Software requirements: vagrant, virtualbox (6.0), openssl, make, git, kubectl

## Cluster setup
Start by downloading a kubeadm wrapper that will allow us to quicly setup a cluster:
```
git clone --branch calicovpp/3.9.1 https://github.com/calico-vpp/k8s-vagrant-multi-node.git calicovpp-test-cluster
cd calicovpp-test-cluster
```

Then load the cluster configuration from calicovpp.env, and start the cluster. These commands can take a few minutes to complete as the nodes are provisioned and configured.
```
source calicovpp.env
make up
```
Check that your cluster is up and running:
```
kubectl get nodes
```


# Step 1 : Calico-VPP CNI installation




# Step 2 : Testing


# Known limitations

This initial release has a number of limitations:
- Calico policies are not implemented
- The only supported service type is ClusterIP
- IPv6 is not supported
