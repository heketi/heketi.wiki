[ Work in Progress ]
# Contents
* [Overview](#overview)
* [Increasing Storage Capacity](#increase)
    * [Adding new devices](#newdevices)
    * [Increasing cluster size](#incrcluster)
    * [Adding a new cluster](#newcluster)


<a name="overview" />
# Overview
Heketi allows administrators to add and remove storage capacity by managing either a single or multiple GlusterFS clusters.

<a name="increase" />
# Increasing Storage Capacity
There are multiple ways to add storage to Heketi, either by adding devices, increasing cluster size, or by adding an entirely new cluster.

<a name="newdevices" />
## Adding new devices
One simple way is to add more devices to existing nodes.  When adding more devices, please keep in mind to add devices as a set.  For example, if volumes are using replica 2, then at least a device should be added at least two nodes.  If using replica 3, then at least one device should be added to at least three nodes.

There are three ways to add a device.  One way is to use the [API](https://github.com/heketi/heketi/wiki/API#device_add).  Another way is to use the cli to register the specified device:

```
$ heketi-cli device add \
      --name=/dev/sdb
      --node=3e098cb4407d7109806bb196d9e8f095
```

A much simpler way is to add the new device to the node description in your topology JSON used to setup the cluster.  Then rerun the command to load the topology.  Here is an example where we added a new `/dev/sdj` drive to the node:

```
$ heketi-cli topology load --json=topology.json
...
        Found node 192.168.10.100 on cluster 3e21671bc4f290fca6bce464ae7bb6e7
                Found device /dev/sdb
                Found device /dev/sdc
                Found device /dev/sdd
                Found device /dev/sde
                Found device /dev/sdf
                Found device /dev/sdg
                Found device /dev/sdh
                Found device /dev/sdi
                Adding device /dev/sdj ... OK
...
```

<a name="incrcluster" />
## Increasing cluster size
Another way to add storage to Heketi, is to add new nodes to the cluster.  Like adding devices, you can add a new node to an existing cluster by either using the [API](https://github.com/heketi/heketi/wiki/API#node_add), using the cli, or modifying your topology file.  You will need to add not just the new node to the cluster, but then you will need to register new devices to that node.  The following shows an example of how to add a new node using the cli:

```
$ heketi-cli node add \
      --zone=3 \
      --cluster=3e21671bc4f290fca6bce464ae7bb6e7 \
      --management-host-name=node1-manage.gluster.lab.com \
      --storage-host-name=node1-storage.gluster.lab.com

Node information:
Id: e0017385b683c10e4166492e78832d09
State: online
Cluster Id: 3e21671bc4f290fca6bce464ae7bb6e7
Zone: 3
Management Hostname node1-manage.gluster.lab.com
Storage Hostname node1-storage.gluster.lab.com

$ heketi-cli device add \
      --name=/dev/sdb \
      --node=e0017385b683c10e4166492e78832d09
Device added successfully

$ heketi-cli device add \
      --name=/dev/sdc \
      --node=e0017385b683c10e4166492e78832d09
Device added successfully
```

A much easier way is to expand a cluster by adding a new node to your topology JSON file.  When adding the new node you *must* add this node information after the existing ones so that the Heketi cli figures out on which cluster this new node should be part of.  Here is an example:

```
...
        Found node 192.168.10.103 on cluster 3e21671bc4f290fca6bce464ae7bb6e7
                Found device /dev/sdb
                Found device /dev/sdc
                Found device /dev/sdd
                Found device /dev/sde
                Found device /dev/sdf
                Found device /dev/sdg
                Found device /dev/sdh
                Found device /dev/sdi
        Creating node 192.168.10.105 ... ID: be0e8f7fba6ec1e5aa0337141f356013
                Adding device /dev/sdb ... OK
                Adding device /dev/sdc ... OK
```

<a name="newcluster" />
## Adding a new cluster
Storage capacity can also be increased by adding new clusters of GlusterFS.  Just as before, there are three ways to add a new cluster to Heketi.  One way is to use the [API](https://github.com/heketi/heketi/wiki/API#clusters), another is to use the `heketi-cli` program, but the easiest way is to create another topology JSON file which defines the new nodes and devices which will compose the cluster.