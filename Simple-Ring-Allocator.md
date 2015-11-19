# Overview
The simple ring allocator is Heketi's first algorithm used to determine where to place bricks across a single cluster.  This algorithm will return Heketi a list of devices, where the order of devices have been arrange according to their failure domain.

# Structures
* _Device_ = `( Z, N, D )`.  A device is a tuple composed of `Zone`, `Node`, and `Device` identifiers which uniquely identify the device across the cluster. For example `(3, 'mynode', '/dev/sdc')`.
* _Node_ = `[ D0, D1,... Dn ]`. A node is a list of _Devices_ on that system.
* _Zone_ = `[ N0, N1,... Nn ]`. A zone is a list of _Nodes_ in a failure domain.
* _Db_ = `{ Zone }{ Node }[ D0, D1,... Dn ]`. The database contains all the devices in the cluster in an unordered format.
* _ClusterDevices_ = `[ Z0, Z1,... Zn ]`. The entire database _Db_ is organized as a single list of _Zones_, which have a list of _Nodes_, which have _Devices_.  This is done for convenience as we organize the devices and create _SortedList_.
* _Ring_ = `[ D0, D1,... Dn ]`. The ring is a single list composed of all the _Devices_ available in the cluster.  It is ordered in such a manner that each contiguous element is on a different failure domain.  
* _DeviceList_ = `[ D0, D1,... Dn ]`.  A list returned to the caller according to the hash pointer index location in the _Ring_. The caller provides a UUID which is used to determine the index to an element of _Ring_, where **_DeviceList_ = _Ring_[index:] + _Ring_[:index]**.  The caller is guaranteed that any device on any location in the list has the next device in the list will on a different failure domain (as long as there are multiple failure domains in the cluster).

# Algorithm
Before starting, the database needs to be filled with _Devices_.  Each of these _Devices_ are added to _Db_ until a _DeviceList_ is requested.  Once a _DeviceList_ is requested, the allocator determines if it needs to calculate a new _Ring_.

To create a new _Ring_, the allocator first reorganizes the information in the _Db_ as _ClusterDevices_.  Using this new model, allows the algorithm to traverse the devices in the cluster to create _SortedList_.  The purpose of this list is to collect, and group on the elements according to their node location and failure domain.  The outcome is a list of lists of lists, portrayed as follows:

```
+---------------------+
|   Z0, Z1, ... Zn    |
|    +                |
+---------------------+
     |
     +-----> +------------------+
             |  N0, N1, ... Nn  |
             |   +              |
             +------------------+
                 |
                 +----->+------------------+
                        |  D0, D1, ... Dn  |
                        +------------------+
```