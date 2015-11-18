The simple ring allocator is Heketi's first algorithm used to determine where to place bricks across a single cluster.  This algorithm will return Heketi a list of devices, where the order of devices have been arrange according to their failure domain.

# Structures
* Device = `( Z, N, D )`.  A device is a tuple composed of `Zone`, `Node`, and `Device name` which uniquely identify the device across the cluster.
* Node = `[ D0, D1,... Dn ]`. A node is a list of Devices on that system.
* Zone = `[ N0, N1,... Nn ]`. A zone is a list of Nodes in a failure domain.
* Db = `[ Zone ][ Node ]( Device )`. The database contains all the devices in the cluster in an unordered format.
* SortedList = `[ D0, D1,... Dn ]`. The sorted list is what is returned to the caller where each device is ordered in the list according to its failure domain.  The caller is guaranteed that any device picked in the list, the next device in the list will be in a different failure domain (as long as there are multiple failure domains in the cluster).

# Algorithm
The algorithm is composed of the following workflow.  First, 