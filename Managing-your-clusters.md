# Overview
Heketi allows administrators to add and remove storage capacity by managing either a single or multiple GlusterFS clusters.

## Increasing Storage Capacity
There are multiple ways to add storage to Heketi, by adding devices, increasing cluster size, or by adding an entirely new cluster.

### Adding new devices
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

### Increasing cluster size
Another way to add storage to Heketi, is to 