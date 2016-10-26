## Overview

This guide enables the integration, deployment, and management of GlusterFS containerized storage nodes in a Kubernetes cluster. This enables Kubernetes administrators to provide their users with reliable, shared storage.

## Infrastructure Requirements

* A running Kubernetes cluster with at least three Kubernetes worker nodes that each have an available raw block device attached (like an EBS Volume or a local disk).
* The three Kubernetes nodes intended to run the GlusterFS Pods must have the appropriate ports opened for GlusterFS communication. Run the following commands on each of the nodes.
```
iptables -N HEKETI
iptables -A HEKETI -p tcp -m state --state NEW -m tcp --dport 24007 -j ACCEPT
iptables -A HEKETI -p tcp -m state --state NEW -m tcp --dport 24008 -j ACCEPT
iptables -A HEKETI -p tcp -m state --state NEW -m tcp --dport 2222 -j ACCEPT
iptables -A HEKETI -p tcp -m state --state NEW -m multiport --dports 49152:49251 -j ACCEPT
```
**** TODO: Needs to be updated to demonstrate how to persist your new iptables configuration so that it is still the same after a reboot of the host. Also needs an update to link in the new HEKETI iptables chain so that it is active. Right now the chain is not referenced so it is just set up but not being used. ****

## Client Setup

Heketi provides a CLI that provides users with a means to administer the deployment and configuration of GlusterFS in Kubernetes. [Download and install the heketi-cli](https://github.com/heketi/heketi/releases/tag/v3.0.0) on your client machine (usually your laptop).

## Kubernetes Deployment

1) The first thing we need to do is create a Service Account so that the GlusterFS containers can communicate securely with each other. 

Create the serviceaccount file as demonstrated below

```
# vi heketi-serviceaccount.yaml 
apiVersion: v1
kind: ServiceAccount
metadata:
  name: heketi

# kubectl create -f heketi-serviceaccount.yaml
```

Verify the serviceaccount was created successfully
```
# kubectl get serviceaccount
NAME       SECRETS   AGE
default    1         27d
heketi     1         15s
```

Verify the appropriate secrets were created with the serviceaccount
```
# kubectl get secrets
NAME                   TYPE                                  DATA      AGE
default-token-4wtpz    kubernetes.io/service-account-token   3         27d
heketi-token-dz077     kubernetes.io/service-account-token   3         25s
```
2) Deploy the GlusterFS ReplicaSets

Next we are going to deploy the Heketi Service Interface for GlusterFS as well as the GlusterFS ReplicaSets. To do this, we need to know the Kubernetes worker nodes that we are going to be deploying to. Let's start by obtaining a list of all our Kubernetes worker nodes: 

```
# kubectl get nodes
NAME                           STATUS    AGE
ip-172-20-0-217.ec2.internal   Ready     3h
ip-172-20-0-218.ec2.internal   Ready     3h
ip-172-20-0-219.ec2.internal   Ready     3h
ip-172-20-0-220.ec2.internal   Ready     3h
```
Within that node list you should see the servers you have identified to run GlusterFS (at least 3 of them). There is a  glusterfs-deployment.json file within this repo that you cloned. Run the following command for each of the 3 (or more) servers that you've set aside to run GlusterFS while making sure that the hostname or IP you provide matches the value for the node name returned from the previous command:

`# sed 's/<hostname>/<hostname or IP>/g' glusterfs-deployment.json | kubectl create -f -`

Example:

`# sed 's/<hostname>/ip-172-20-0-219\.ec2.internal/g' glusterfs-deployment.json | kubectl create -f -`


Verify that the deployments ran successfully by running the following command:
```
kubectl get deployments
NAME                                     DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
glusterfs-ip-172-20-0-217.ec2.internal   1         1         1            1           2m
glusterfs-ip-172-20-0-218.ec2.internal   1         1         1            1           2m
glusterfs-ip-172-20-0-219.ec2.internal   1         1         1            1           3m
```
Deploy the bootstrap Heketi container which will be used to setup the database:
In deploy-heketi-deployment.json, change the following as required.
```
* <User Key> - Heketi User Key (Leave it empty if not set)
* <Admin Key> - Heketi Admin Key (Leave it empty if not set)
* <Bool to use Secret> - Use kubernetes secrets for Authentication (y or n)
* <Path to ca.crt> - Path to ca.crt (absolute path)
* <Bool to enable Insecure connection> - Use Insecure connection (y or n)
* <Kube username> - Kubernetes Username 
* <Kube password> - Kubernetes Password
* <Kube namespace> - Kubernetes namespace
* <Kube ApiHost> - Kubernetes APIHost
* <name of the secret> - Name of the secret for the serviceaccount created
```
> Username and Password must not be specified, if you are using secrets.

```
# kubectl create -f deploy-heketi-deployment.json 
service "deploy-heketi" created
deployment "deploy-heketi" created
```
Wait until the deploy-heketi pod is running, then note the exported name for your the deploy-heketi service:

`# kubectl get service`

Wait until all services are up, check Heketi communication:

```
# curl http://<address to deploy-heketi service>/hello
```

It should return:

```
Hello from Heketi
```

Register your [Topology](Setting-up-the-topology) with the bootstrap Heketi:

```
# heketi-cli -s http://<address to deploy-heketi service> topology load --json=<topology file>
```

Setup storage volume for Heketi database:

```
# heketi-cli -s http://<address to deploy-heketi service> setup-openshift-heketi-storage
# kubectl create -f heketi-storage.json
```

Wait until the job is complete then delete the bootstrap Heketi:

`# kubectl delete all,service,jobs,deployment,secret --selector="deploy-heketi" `

Install Heketi service:

In heketi-deployment.json, change the following as required.
```
* <User Key> - Heketi User Key (Leave it empty if not set)
* <Admin Key> - Heketi Admin Key (Leave it empty if not set)
* <Bool to use Secret> - Use kubernetes secrets for Authentication (y or n)
* <Path to ca.crt> - Path to ca.crt (absolute path)
* <Bool to enable Insecure connection> - Use Insecure connection (y or n)
* <Kube username> - Kubernetes Username 
* <Kube password> - Kubernetes Password
* <Kube namespace> - Kubernetes namespace
* <Kube ApiHost> - Kubernetes APIHost
* <name of the secret> - Name of the secret for the serviceaccount created
```
> Username and Password must not be specified, if you are using secrets.

```
# kubectl create -f heketi-deployment.json 
service "heketi" created
deployment "heketi" created
```
# Usage Example

Normally you would need to setup another project for an applications, and setup the appropriate [endpoints and services](https://github.com/kubernetes/kubernetes/tree/master/examples/glusterfs).  This creates 100GB Persistent volume which can be claimed from any application.

Create a 100G volume:

```
$ export HEKETI_CLI_SERVER=http://<address to heketi service>
$ heketi-cli volume create --size=100 \
  --persistent-volume \
  --persistent-volume-endpoint=heketi-storage-endpoints | kubectl create -f -
```

http://kubernetes.io/docs/user-guide/persistent-volumes/#claims-as-volumes