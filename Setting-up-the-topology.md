Before using Heketi, you must provide it with the information about the topology of the systems.  This allows administrators to define clusters, failure domains, nodes, ip addresses, and disks.

# Preparation
Before informing Heketi of the topology of the data center, you need to determine the node failure domains and clusters of nodes.  Failure domains, called _zones_ in the API, is a value given to a set of nodes which share the same switch, power supply, or anything else that would cause them to fail at the same time. Heketi uses this information to make sure that replicas are created across failure domains, thus providing volumes which are resilient to both data unavailability or and data loss.  For example you may have 16 nodes where each four nodes share the same power bar.  In this example model, you would have four nodes per zone.

You also need to determine which nodes would constitute a cluster.  Heketi supports multiple GlusterFS clusters, and it gives cloud services the option of specifying which set of clusters a volume must be created.  This provides cloud services and administrators the option of creating SSD, or SAS, or SATA any other type of clusters which provide a specific quality of service.

In the [demo](https://github.com/heketi/vagrant-heketi), the topology is setup of a single cluster composed of four nodes across two zones.


