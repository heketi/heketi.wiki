The simple ring allocator is Heketi's first algorithm used to determine where to place bricks across a single cluster.  This algorithm will return Heketi a list of devices, where the order of devices have been arrange according to their failure domain.

# Structures
* Device = `( Z, N, D )`.  A device is a tuple composed of `Zone`, `Node`, and `Device name` which uniquely identify the device across the cluster.
* Node = `[ D0, D1,... Dn ]`. A node is a list of Devices on that system.
* Zone = `[ Z0, Z1,... Zn ]`. A zone is a list of Nodes in a failure domain.