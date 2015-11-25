# Overview
The simple ring allocator is Heketi's algorithm used to determine where to place bricks across a single cluster.  The goal of the algorithm is to return to the caller a list of devices, where the order of devices have been arrange according to their failure domain.  For example, the caller could receive a list like the following:

```
[ 
    {Zone3, Node 192.168.13.100, Device /dev/sda},
    {Zone2, Node 192.168.12.100, Device /dev/sda},
    {Zone4, Node 192.168.14.100, Device /dev/sda},
    {Zone1, Node 192.168.11.100, Device /dev/sda},
    {Zone3, Node 192.168.13.100, Device /dev/sdb},
    {Zone2, Node 192.168.12.100, Device /dev/sdb}
]
```

The caller would then go through the list, starting at index `0` to the end of the list, looking for disks which have the appropriate amount of space needed to allocate the brick.

# Structures
* _Device_ = `( ZoneId, NodeId, DeviceId )`.  A device is a tuple composed of `Zone`, `Node`, and `Device` identifiers which uniquely identify the device across the cluster. For example `(3, 'mynode', '/dev/sdc')`.
* _Node_ = `[ D0, D1,... Dn ]`. A node is a list of _Devices_ on that system.
* _Zone_ = `[ N0, N1,... Nn ]`. A zone is a list of _Nodes_ in a failure domain.
* _Db_ = `{ ZoneId }{ NodeId }[ D0, D1,... Dn ]`. The database contains all the devices in the cluster in an unordered format.
* _ClusterDevices_ = `[ Z0, Z1,... Zn ]`. The entire database _Db_ is organized as a single list of _Zones_, which have a list of _Nodes_, which have _Devices_.  This is done for convenience as we organize the devices and create _SortedList_.
* _Ring_ = `[ D0, D1,... Dn ]`. The ring is a single list composed of all the _Devices_ available in the cluster.  It is ordered in such a manner that each contiguous element is on a different failure domain.  
* _DeviceList_ = `[ D0, D1,... Dn ]`.  A list returned to the caller according to the hash pointer index location in the _Ring_.

# Algorithm
Before starting, the database needs to be filled with _Devices_, each of these added to _Db_. Once a _DeviceList_ is requested, the allocator determines if it needs to calculate a new _Ring_ according to the last time the _Db_ was modified.

To create a new _Ring_, the allocator first reorganizes the information in the _Db_ as _ClusterDevices_.  Using this new model, it allows the allocator to collect, and group all the elements according to their node location and failure domain.  The outcome is a list of lists of lists, portrayed as follows:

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

Once _ClusterDevices_ have been created, a _Ring_ is created using the following algorithm represented as go-pseudo-code:

```go
	// Organize data
	zones := ClusterDevices()

	// Initialize ring
	ring := NewEmptyListOfDevices()

	// Continue until there are no devices in
	// the ClusterDevice list
	for i := 0; len(zones); i++ {

		// Choose a new zone.
		// By using MOD here, we ensure we
		// move across the zones.
		zone := i % len(zones)

		// Choose a new node
		// By using MOD here, we ensure we
		// move across the nodes in this zone.
		node := i % len(zones[zone])

		ring += zones[zone][node].pop()

		// If zones[zone][node] is empty, delete it.
		// If zones[zone] is empty, delete it.
	}
```

Once the algorithm is executed, the allocator saves this new _Ring_ until new devices are added to the _Db_.  As shown in the Overview, the ring contains the sequence of _Devices_ organized according to their failure domain.  This list cannot simply be given to the caller, because it would cause an unbalanced utilization of the devices in the cluster.  Instead a new _DeviceList_ list based on the _Ring_ is returned to the caller to approximate a balance utilization.  This is achieved hashing the UUID given by the caller to an element location in the ring as shown in the figure below:

![ring](https://github.com/heketi/heketi/wiki/images/ring.png)

The new list is calculated using the following algorithm shown in go-pseudo-code:

```go
	// Determine position in the ring
	index := ConvertToInt(UUID) % len(ring)

	// Create a new list starting at position
	// 'index' in the ring.
	DeviceList := ring[index:] + ring[:index]
```

The caller is guaranteed that any device on any location in the list has the next device in the list will on a different failure domain..