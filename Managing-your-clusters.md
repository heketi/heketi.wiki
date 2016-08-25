# Overview
Heketi allows administrators to add and remove storage capacity by managing either a single or multiple GlusterFS clusters.

## Increasing Storage Capacity
There are multiple ways to add storage to Heketi, by adding drives, increasing cluster size, or by adding an entirely new cluster.

### Adding new drives
One simple way is to add more drives to existing nodes.  When adding more drives, please keep in mind to add drives as a set.  For example, if volumes are using replica 2, then at least two drives should be added, one to one node, and one to another node.  If using replica 3, then at least one drive should be added to at least three nodes.