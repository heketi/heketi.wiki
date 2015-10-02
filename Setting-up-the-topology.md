Before using Heketi, you must provide it with the information about the topology of the systems.  This allows administrators to define clusters, failure domains, nodes, ip addresses, and disks.

# Preparation
Before informing Heketi of the topology of the data center, you need to determine the node failure domains and clusters of nodes.  Failure domains, called _zones_ in the API, is a value given to a set of nodes which share the same switch, power supply, or anything else that would cause them to fail at the same time. Heketi uses this information to make sure that replicas are created across failure domains, thus providing volumes which are resilient to both data unavailability or and data loss.
