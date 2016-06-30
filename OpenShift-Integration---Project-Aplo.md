# Overview

![overview]([demo](https://github.com/heketi/heketi/wiki/images/aplo_arch.png)

This guide enables the integration, deployment, and management of GlusterFS containerized storage nodes in an OpenShift cluster.  This will enables OpenShift administrators two provide their users with reliable, shared storage.

# Demo
[![demo](https://github.com/heketi/heketi/wiki/images/aplo_demo.png)](https://asciinema.org/a/50531)

# Requirements

* OpenShift cluster must be up and running
* OpenShift router must be created and DNS setup
* A cluster-admin user created
* At least three OpenShift nodes must be storage nodes with at least one raw device per node
* Non-Atomic systems: All OpenShift nodes must have glusterfs-client RPM installed which should match the version of GlusterFS server running in the containers
* OpenShift nodes which are to be used with GlusterFS must have the correct ports opened for GlusterFS communication. On each Openshift minion that will host a glusterfs container, add the following rules to `/etc/sysconfig/iptables`:

```
-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 24007 -j ACCEPT
-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 24008 -j ACCEPT
-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 2222 -j ACCEPT
-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m multiport --dports 49152:49251 -j ACCEPT
```

# Setup
The following setup assumes that you will be using a client machine to communicate with the OpenShift cluser as shown:

![setup](https://github.com/heketi/heketi/wiki/images/aplo_install.png)

## Installation

* Get the appropriate repo for your operating system from [Copr](https://copr.fedorainfracloud.org/coprs/lpabon/Heketi/).  Note, this is only temporary until the final version is available on the main Fedora/CentOS channels.
* Install the packages `heketi-templates heketi-client`


## Deployment

# Usage

