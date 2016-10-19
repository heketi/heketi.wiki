## Overview

This guide enables the integration, deployment, and management of GlusterFS containerized storage nodes in a Kubernetes cluster. This enables Kubernetes administrators to provide their users with reliable, shared storage.

## Requirements

* Kubernetes cluster must be up and running.
* A Service Account has to be created.
* At least three Kubernetes nodes must be storage nodes with at least one raw device per node.
* Non-Atomic systems: All Kubernetes nodes must have glusterfs-client RPM installed which should match the version of GlusterFS server running in the containers.
* Kubernetes nodes which are to be used with GlusterFS must have the correct ports opened for GlusterFS communication. On each Kubernetes node that will host a glusterfs container, add the following rules to /etc/sysconfig/iptables:
`-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 24007 -j ACCEPT`
`-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 24008 -j ACCEPT`
`-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 2222 -j ACCEPT`
`-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m multiport --dports 49152:49251 -j ACCEPT`


## Setup

`# cat storage-sa.yaml `
`apiVersion: v1`
`kind: ServiceAccount`
`metadata:`
  `name: gstorage`

`# kubectl get serviceaccount`
`NAME       SECRETS   AGE`
`default    1         27d`
`gstorage   1         15s`

`# kubectl get secrets`
`NAME                   TYPE                                  DATA      AGE`
`default-token-4wtpz    kubernetes.io/service-account-token   3         27d`
`gstorage-token-dz077   kubernetes.io/service-account-token   3         25s`

`# kubectl get nodes --show-labels`

`# sed 's/<hostname>/<hostname or IP>/g' glusterfs-deployment.json | kubectl create -f -`

Example:
`# sed 's/<hostname>/192\.168\.121\.89/g' glusterfs-deployment.json | kubectl create -f -`

note:
> make sure hostname or IP must match the value for the label(kubernetes.io/hostname=<hostname or IP>) of node.

In deploy-heketi-deployment.json, change the following as required.

<User Key> - Heketi User Key (Leave it empty if not set)
<Admin Key> - Heketi Admin Key (Leave it empty if not set)
<Bool to use Secret> - Use kubernetes secrets for Authentication (y or n)
<Path to ca.crt> - Path to ca.crt (absolute path)
<Bool to enable Insecure connection> - Use Insecure connection (y or n)
<Kube username> - Kubernetes Username 
<Kube password> - Kubernetes Password
<Kube namespace> - Kubernetes namespace
<Kube ApiHost> - Kubernetes APIHost
<name of the secret> - Name of the secret for the serviceaccount created

> Username and Password must not be specified, if you are using secrets.

`# kubectl create -f deploy-heketi-deployment.json `
`service "deploy-heketi" created`
`deployment "deploy-heketi" created`

