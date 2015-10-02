You must provide Heketi with the information about the topology of the systems.  This allows Heketi to determine which nodes, disks, and clusters to use.

# Preparation
Before informing Heketi of the topology of the data center, you need to determine the node failure domains and clusters of nodes.  Failure domains, called _zones_ in the [API](https://github.com/heketi/heketi/wiki/API#node_add), is a value given to a set of nodes which share the same switch, power supply, or anything else that would cause them to fail at the same time. Heketi uses this information to make sure that replicas are created across failure domains, thus providing cloud services volumes which are resilient to both data unavailability and data loss.  For example you may have 16 nodes where each four nodes share the same power bar.  In this example model, you would have four nodes per zone.

You also need to determine which nodes would constitute a cluster.  Heketi supports multiple GlusterFS clusters, which gives cloud services the option of specifying a set of clusters where a volume must be created.  This provides cloud services and administrators the option of creating SSD, SAS, SATA, or any other type of cluster which provide a specific quality of service to users.

In the [demo](https://github.com/heketi/vagrant-heketi), the topology is setup of a single cluster composed of four nodes across two zones.

# Topology setup
Cloud services can provide their own method of informing Heketi of the topology by using the REST API.  For simplicity, the [heketi-cli](heketi-cli) client can be use as an example of how to interact with Heketi.

## Loading a topology
...

