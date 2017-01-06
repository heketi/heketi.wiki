## Overview

This guide enables the integration, deployment, and management of GlusterFS containerized storage nodes in a Kubernetes cluster. This enables Kubernetes administrators to provide their users with reliable, shared storage.

Examples used in this guide are available at https://github.com/wattsteve/glusterfs-kubernetes/tree/master/heketi-examples

## Infrastructure Requirements

* A running Kubernetes cluster with at least three Kubernetes worker nodes that each have an available raw block device attached (like an EBS Volume or a local disk).
* The three Kubernetes nodes intended to run the GlusterFS Pods must have the appropriate ports opened for GlusterFS communication. Run the following commands on each of the nodes.
```
iptables -N HEKETI
iptables -A HEKETI -p tcp -m state --state NEW -m tcp --dport 24007 -j ACCEPT
iptables -A HEKETI -p tcp -m state --state NEW -m tcp --dport 24008 -j ACCEPT
iptables -A HEKETI -p tcp -m state --state NEW -m tcp --dport 2222 -j ACCEPT
iptables -A HEKETI -p tcp -m state --state NEW -m multiport --dports 49152:49251 -j ACCEPT
service iptables save
```

## Client Setup

Heketi provides a CLI that provides users with a means to administer the deployment and configuration of GlusterFS in Kubernetes. [Download and install the heketi-cli](https://github.com/heketi/heketi/releases) on your client machine (usually your laptop).

## Kubernetes Deployment
All the following files are located under `extras/kubernetes`.

* Deploy the GlusterFS DaemonSet

```
$ kubectl create -f gluster-daemonset.json
```

* Get node name by running:

```
$ kubectl get nodes
```

* Deploy gluster container onto specified node by setting the label `storagenode=glusterfs` on that node

```
$ kubectl label node <...node...> storagenode=glusterfs
```

Repeat as needed.  Verify that the pods are running on the nodes.

```
$ kubectl get pods
```

* Next we need to deploy the Pod and Service Heketi Service Interface to the GlusterFS cluster. In the repo you cloned, there will be a deploy-heketi-deployment.json file. 

Submit the file and verify everything is running properly as demonstrated below:

```
# kubectl create -f deploy-heketi-deployment.json 
service "deploy-heketi" created
deployment "deploy-heketi" created

# kubectl get pods
NAME                                                      READY     STATUS    RESTARTS   AGE
deploy-heketi-1211581626-2jotm                            1/1       Running   0          35m
glusterfs-ip-172-20-0-217.ec2.internal-1217067810-4gsvx   1/1       Running   0          1h
glusterfs-ip-172-20-0-218.ec2.internal-2001140516-i9dw9   1/1       Running   0          1h
glusterfs-ip-172-20-0-219.ec2.internal-2785213222-q3hba   1/1       Running   0          1h
```

* Now that the Bootstrap Heketi Service is running we are going to configure port-fowarding so that we can communicate with the service using the Heketi CLI. Using the name of the Heketi pod, run the command below:

`kubectl port-forward deploy-heketi-1211581626-2jotm :8080`

Now verify that the port forwarding is working, by running a sample query againt the Heketi Service. The command should return a local port that it will be forwarding from. Incorporate that into a localhost query to test the service, as demonstrated below:

```
curl http://localhost:57598/hello
Handling connection for 57598
Hello from Heketi
```

Lastly, set an environment variable for the Heketi CLI client so that it knows how to reach the Heketi Server.

`export HEKETI_CLI_SERVER=http://localhost:57598`

* Next we are going to provide Heketi with the information about the GlusterFS cluster it is to manage. We provide this information via [a topology file](https://github.com/heketi/heketi/wiki/Setting-up-the-topology). There is a sample topology file within the repo you cloned called topology-sample.json. Topologies primarily specify what Kubernetes Nodes the GlusterFS containers are to run on as well as the corresponding available raw block device for each of the nodes. 

> NOTE: Make sure that `hostnames/manage` points to the exact name as shown under `kubectl get nodes`, and `hostnames/storage` is the ip address of the storage network.

Modify the topology file to reflect the choices you have made and then deploy it as demonstrated below:

```
heketi-client/bin/heketi-cli topology load --json=topology-sample.json
Handling connection for 57598
	Found node ip-172-20-0-217.ec2.internal on cluster e6c063ba398f8e9c88a6ed720dc07dd2
		Adding device /dev/xvdg ... OK
	Found node ip-172-20-0-218.ec2.internal on cluster e6c063ba398f8e9c88a6ed720dc07dd2
		Adding device /dev/xvdg ... OK
	Found node ip-172-20-0-219.ec2.internal on cluster e6c063ba398f8e9c88a6ed720dc07dd2
		Adding device /dev/xvdg ... OK
```

6) Next we are going to use Heketi to provision a volume for it to storage its database:

```
# heketi-client/bin/heketi-cli setup-openshift-heketi-storage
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