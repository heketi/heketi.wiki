> NOTE: This is a proposal for Heketi, currently not implemented.  Prototype for Heketi used [this](https://github.com/heketi/heketi/wiki/API/c4be1ddcfd17e72117ebc584d646eec2987fcb58) api.

# Contents
* [Overview](#overview)
* [Authentication](#authentication)
* [Asynchronous Operations](#async)
* [API](#api)
    * [Clusters](#clusters)
        * [Create Cluster](#cluster_create)
        * [Cluster Information](#cluster_info)
        * [List Clusters](#cluster_list)
        * [Delete Cluster](#cluster_delete)
    * [Nodes](#nodes)
        * [Add node](#node_add)
        * [Node Information](#node_info)
        * [Delete node](#node_delete)
    * [Devices](#devices)
        * [Add devices](#devices_add)
        * [Device Information](#device_info)
        * [Delete device](#device_delete)
    * [Volumes](#volumes)
        * [Create a Volume](#volume_create)
        * [Volume Information](#volume_info)
        * [Expand a Volume](#volume_expand)
        * [Volume Delete](#volume_delete)
        * [Volumes List](#volume_list)

<a name"overview" />
# Overview
Heketi is provides a RESTful management interface which can be used to manage the GlusterFS storage clusters.  Heketi first needs to learn about the cluster topologies before satisfying any requests.  It organizes data resources into the following: Clusters, contain Nodes, which contain Devices, which will contain Bricks.

<a name="authentication" />
# Authentication
The plan is to use Basic HTTP authentication over HTTPS, but it could change.  This is TBD.

<a name="async" />
# Asynchronous Operations
Some operations may take a long time to process.  For these operations, Heketi will return [202 Accepted](http://httpstatus.es/202) with a temporary resource set inside the `Location` header.  A client can then issue a _GET_ on this temporary resource and receive the following:

* **HTTP Status 200**: Request is still in progress. _We may decide to add some JSON ETA data here in future releases_.
* **HTTP Status 4xx/5xx**: Request completed and has failed.  Body will be filled in with error information.
* **HTTP Status [303 See Other](http://httpstatus.es/303)**: Request has been completed successfully and the response resource with the information requested is set inside the `Location` header.
* **HTTP Status [204 Done](http://httpstatus.es/204)**: Request has been completed successfully and there is no data to return.


<a name="api" />
# API
Heketi uses JSON as its data serialization format. XML is not supported.

Most APIs use use the following methods on the URIs:

* URIs in the form of `/<REST endpoint>/{id}`
* Responses and requests are in JSON format
* **POST**: Send data to Heketi where the _body_ has data described in JSON format.
* **GET**: Retrieve data from Heketi where the _body_ has data described in JSON format.
* **DELETE**: Deletes the specified object from Heketi.

Before servicing any requests, Heketi must first learn the topology of the clusters.  Once it knows which nodes and disks to use, it can then service requests.

<a name="clusters" />
## Clusters
Heketi is able to manage multiple GlusterFS clusters, each composed of a set of storage nodes.  Once a cluster has been created, nodes can then be added to it for Heketi to manage.  A GlusterFS cluster is a set of nodes participating as a trusted storage pool.  Volumes do not cross cluster boundaries.

<a name="cluster_create" />
### Create Cluster
* **Method:** _POST_  
* **Endpoint**:`/clusters`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 201
* **JSON Request**: 
    * name: _string_, _optional_, Name of cluster.  If omitted, the `id` of the cluster will be used as the name.
* **JSON Response**:
    * name: _string_, Name of cluster
    * id: _string_, UUID for node
    * nodes: _array_
        * On registration, this list will be empty.
    * Example:

```
    {
        "name": "67e267ea403dfcdf80731165b300d1ca",
        "id": "67e267ea403dfcdf80731165b300d1ca",
        "nodes": []
    }
```

<a name="cluster_info" />
### Cluster Information
* **Method:** _GET_  
* **Endpoint**:`/clusters/{id}`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * name: _string_, Name of cluster
    * id: _string_, UUID for node
    * nodes: _array of strings_, UUIDs of each node in the cluster
    * Example:
```
    {
        "name": "67e267ea403dfcdf80731165b300d1ca",
        "id": "67e267ea403dfcdf80731165b300d1ca",
        "nodes": [
             "78696abbba372659effa",
             "799029acaa867a66934"
        ]
    }
```

<a name="cluster_list" />
### List Clusters
* **Method:** _GET_  
* **Endpoint**:`/clusters`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * clusters: _array of cluster information_, See [Cluster Information](#cluster_info)
    * Example:

```
{
    "clusters": [
        {
            "name": "67e267ea403dfcdf80731165b300d1ca",
            "id": "67e267ea403dfcdf80731165b300d1ca",
            "nodes": [
                "78696abbba372659effa",
                "799029acaa867a66934"
            ]
        },
        {
            "name": "ff6667ea403dfcdf80731165b300d1ca",
            "id": "ff6667ea403dfcdf80731165b300d1ca",
            "nodes": [
                "9783abbba372659effa",
                "aabe29acaa867a66934",
                "239829aaabb978ef98e"
            ]
        }
    ]
}
```

<a name="cluster_delete" />
### Delete Cluster
* **Method:** _DELETE_  
* **Endpoint**:`/clusters/{id}`
* **Response HTTP Status Code**: 200
* **Response HTTP Status Code**: 409, Returned if it contains nodes
* **JSON Request**: None
* **JSON Response**: None

<a name="nodes" />
## Nodes
The _node_ RESTful endpoint is used to register a storage system for Heketi to manage.  Devices in this node can then be registered.

<a name="node_add" />
### Add Node
* **Method:** _POST_  
* **Endpoint**:`/nodes`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 201
* **JSON Request**:
    * name: _string_, _optional_, Name of node. If omitted, the UUID will be used as the name of the node.
    * zone: _int_, failure domain.
    * ips: _array of strings_, List of node IP addresses.  Heketi needs to be able to SSH to the host on any of the supplied IP addresses.
    * cluster: _string_, UUID of cluster to whom this node should be part of.
    * Example:

```
{
    "name": "somenode",
    "zone": 1,
    "ips": [
        "192.168.10.100",
        "192.168.11.100"
    ],
    "cluster": "67e267ea403dfcdf80731165b300d1ca"
}
```

* **JSON Response**:
    * name: _string_, IP address of node
    * zone: _int_, Failure Domain
    * id: _string_, UUID for node
    * cluster: _string_, UUID of cluster
    * storage: _map_
        * total: _uint64_, Total storage size of node in KB
        * free: _uint64_, Amount of storage available in KB
        * used: _uint64_, Amount of storage allocated in KB
    * devices: _array of maps_, On registration, this list will be empty.
    * Example:

```
{
    "name": "somenode",
    "zone": 1,
    "id": "88ddb76ad403dfcdf80731165b300d1ca",
    "cluster": "67e267ea403dfcdf80731165b300d1ca",
    "ips": [
        "192.168.10.100",
        "192.168.11.100"
    ],
    "storage": {
        "total": 0,
        "free": 0,
        "used": 0
    },
    "devices": []
}
```

<a name="node_info" />
### Node Information
* **Method:** _GET_
* **Endpoint**:`/nodes/{id}`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * name: _string_, IP address of node
    * zone: _int_, Failure Domain
    * id: _string_, UUID for node
    * cluster: _string_, UUID of cluster
    * storage: _map_
        * total: _uint64_, Total storage size of node in KB
        * free: _uint64_, Amount of storage available in KB
        * used: _uint64_, Amount of storage allocated in KB
    * devices: _array maps_, See [Device Information](#device_info)
    * Example:

```
{
    "name": "192.168.1.103",
    "zone": 1,
    "id": "88ddb76ad403dfcdf80731165b300d1ca",
    "cluster": "67e267ea403dfcdf80731165b300d1ca",
    "storage": {
        "total": 2000000,
        "free": 2000000,
        "used": 0
    },
    "devices": [
        {
            "name": "/dev/sdc",
            "weight": 100,
            "total": 1000000,
            "free": 1000000,
            "used": 0,
            "id": "385fd26b40bfe81d806964ecae919501"
        },
        {
            "name": "/dev/sdh",
            "weight": 100,
            "total": 1000000,
            "free": 1000000,
            "used": 0,
            "id": "49a9bd2e40df882180479024ac4c24c8",
            "bricks": [
                {
                    "id": "aaaaaad2e40df882180479024ac4c24c8",
                    "path": "/gluster/brick_aaaaaad2e40df882180479024ac4c24c8/brick",
                    "size": 0
                },
                {
                    "id": "bbbbbbd2e40df882180479024ac4c24c8",
                    "path": "/gluster/brick_bbbbbbd2e40df882180479024ac4c24c8/brick",
                    "size": 0
                }
            ]
        }
    ]
}
```

<a name="node_delete" />
### Delete Node
* **Method:** _DELETE_  
* **Endpoint**:`/nodes/{id}`
* **Response HTTP Status Code**: 200
* **Response HTTP Status Code**: 409, Node contains devices

<a name="devices" />
## Devices
The `devices` endpoint allows management of raw devices in the cluster.

<a name="devices_add" />
### Add Devices
* **Method:** _POST_  
* **Endpoint**:`/devices`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 201
* **JSON Request**:
    * node: _string_, UUID of node which the devices belong to.
    * devices: _string_, Array of devices
        * name: _string_, Device name
        * weight: _int_, Device weight.  The relative weight of the device in comparison to other devices.  See [Ring](http://docs.openstack.org/developer/swift/overview_ring.html#list-of-devices).
    * Example:

```
{
    "node" : "714c510140c20e808002f2b074bc0c50",
    "devices": [
        {
            "name": "/dev/sdb",
            "weight": 100
        },
        {
            "name": "/dev/sdc",
            "weight": 100
        }
    ]
}
```

<a name="device_info" />
### Device Information
* **Method:** _GET_
* **Endpoint**:`/devices/{id}`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * name: _string_, Name of device
    * id: _string_, UUID of device
    * weight: _int_, Weight of device relative to other devices.  See [Ring](http://docs.openstack.org/developer/swift/overview_ring.html#list-of-devices)
    * total: _uint64_, Total storage in KB
    * free: _uint64_, Available storage in KB
    * used: _uint64_, Allocated storage in KB
    * bricks: _array of maps_, Bricks allocated on this device
        * id: _string_, UUID of brick
        * path: _string_, Path of brick on the node
        * size: _uint64_, Size of brick in KB
    * Example:

```
{
    "name": "/dev/sdh",
    "weight": 100,
    "total": 1000000,
    "free": 1000000,
    "used": 0,
    "id": "49a9bd2e40df882180479024ac4c24c8",
    "bricks": [
        {
            "id": "aaaaaad2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_aaaaaad2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node" : "714c510140c20e808002f2b074bc0c50",
            "device" : "49a9bd2e40df882180479024ac4c24c8"
        },
        {
            "id": "bbbbbbd2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_bbbbbbd2e40df882180479024ac4c24c8/brick",
            "size": 0
            "node" : "714c510140c20e808002f2b074bc0c50",
            "device" : "49a9bd2e40df882180479024ac4c24c8"
        }
    ]
}
```

<a name="device_delete" />
### Device Delete
* **Method:** _DELETE_  
* **Endpoint**:`/devices/{id}`
* **Response HTTP Status Code**: 200
* **Response HTTP Status Code**: 409, Device contains bricks

<a name="volumes" />
## Volumes
These APIs inform Heketi to create a network file system of a certain size available to be used by clients.

<a name="volume_create" />
### Create a Volume
* **Method:** _POST_  
* **Endpoint**:`/volumes`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 201
* **JSON Request**:
    * size: _uint64_, Size of volume requested in KB
    * name: _string_, _optional_, Name of volume.  If not provided, the name of the volume will be `vol_{id}`, for example `vol_728faa5522838746abce2980`
    * replica: _int_, _optional_, Number of replica used for volume.  If replica is not provided, then it will default to `2`.
    * snapshot: _bool_, _optional_, Snapshot support requested for this volume.  If omitted, it will default to `true`.
    * cluster: _string_, _optional_, UUID of cluster where the volume should be created.  If omitted, each cluster will be checked until one is found that can satisfy the request.
    * Example:
```
{ "size" : 10000000 }
```

* **JSON Response**:
    * See [Volume Information](#volume_info)
    * Example:

```
{
    "name": "vol_70927734601288237463aa",
    "id": "70927734601288237463aa",
    "cluster" : "67e267ea403dfcdf80731165b300d1ca",
    "size": 123456,
    "replica": 2,
    "mount": {
        "glusterfs": "192.168.1.103:vol_70927734601288237463aa"
    },
    "bricks": [
        {
            "id": "aaaaaad2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_aaaaaad2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "892761012093474071983852",
            "device": "ff2137326add231578ffa7234"
        },
        {
            "id": "bbbbbbd2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_bbbbbbd2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "714c510140c20e808002f2b074bc0c50",
            "device": "49a9bd2e40df882180479024ac4c24c8"
        }
    ]
}
```

<a name="volume_info" />
### Volume Information
* **Method:** _GET_
* **Endpoint**:`/volume/{id}`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * name: _string_, Name of volume
    * size: _uint64_, Size of volume in KB
    * id: _string_, Volume UUID
    * cluster: _string_, UUID of cluster which contains this volume
    * replica: _int_, Replica count
    * mounts: _map_, Information used to mount or gain access to the network volume file system
        * glusterfs: _string_, Mount point used for native GlusterFS FUSE mount
    * brick: _array of maps_, Bricks used to create volume.
    * Example:

```
{
    "name": "vol_70927734601288237463aa",
    "id": "70927734601288237463aa",
    "cluster" : "67e267ea403dfcdf80731165b300d1ca",
    "size": 123456,
    "replica": 2,
    "mount": {
        "glusterfs": "192.168.1.103:vol_70927734601288237463aa"
    },
    "bricks": [
        {
            "id": "aaaaaad2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_aaaaaad2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "892761012093474071983852",
            "device": "ff2137326add231578ffa7234"
        },
        {
            "id": "bbbbbbd2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_bbbbbbd2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "714c510140c20e808002f2b074bc0c50",
            "device": "49a9bd2e40df882180479024ac4c24c8"
        }
    ]
}
```

<a name="volume_expand" />
### Expand a Volume
* **Method:** _POST_  
* **Endpoint**:`/volumes/{id}/expand`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 200
* **JSON Request**:
    * expand_size: _uint64_, Amount of storage to add to the existing volume in KB

```
{ "expand_size" : 1000000 }
```

* **JSON Response**:
    * New size will be reflected in the volume information.
    * See [Volume Information](#volume_info)
    * Example:

```
{
    "name": "vol_70927734601288237463aa",
    "id": "70927734601288237463aa",
    "cluster" : "67e267ea403dfcdf80731165b300d1ca",
    "size": 12345678,
    "replica": 2,
    "mount": {
        "glusterfs": "192.168.1.103:vol_70927734601288237463aa"
    },
    "bricks": [
        {
            "id": "aaaaaad2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_aaaaaad2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "892761012093474071983852",
            "device": "ff2137326add231578ffa7234"
        },
        {
            "id": "ccbbbbd2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_ccbbbbd2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "714c510140c20e808002f2b074bc0c50",
            "device": "49a9bd2e40df882180479024ac4c24c8"
        },
        {
            "id": "ccaaaad2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_ccaaaad2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "892761012093474071983852",
            "device": "ff2137326add231578ffa7234"
        },
        {
            "id": "ffbbbbd2e40df882180479024ac4c24c8",
            "path": "/gluster/brick_ffbbbbd2e40df882180479024ac4c24c8/brick",
            "size": 0,
            "node": "714c510140c20e808002f2b074bc0c50",
            "device": "49a9bd2e40df882180479024ac4c24c8"
        }
    ]
}
```

<a name="volume_delete" />
### Volume Delete
When a volume is deleted, Heketi will first stop, then destroy the volume.  Once destroyed, it will remove the allocated bricks and free the allocated space.
* **Method:** _DELETE_  
* **Endpoint**:`/volumes/{id}`
* **Response HTTP Status Code**: 200


<a name="volume_list" />
### Volume List
* **Method:** _GET_  
* **Endpoint**:`/volumes`
* **Response HTTP Status Code**: 200
* **JSON Response**:
    * volumes: _array of maps_, Volumes.  See [Volume Information](#volume_info)
    * Example:

```
{
    "volumes": [
        {
            "name": "vol_aa927734601288237463aa",
            "id": "aa927734601288237463aa",
            "cluster" : "67e267ea403dfcdf80731165b300d1ca",
            "size": 123456,
            "replica": 2,
            "mount": {
                "glusterfs": "192.168.1.103:vol_aa927734601288237463aa"
            },
            "bricks": [
                {
                    "id": "bbaaaad2e40df882180479024ac4c24c8",
                    "path": "/gluster/brick_bbaaaad2e40df882180479024ac4c24c8/brick",
                    "size": 0,
                    "node": "bb2761012093474071983852",
                    "device": "dd2137326add231578ffa7234"
                },
                {
                    "id": "234bbbd2e40df882180479024ac4c24c8",
                    "path": "/gluster/brick_234bbbd2e40df882180479024ac4c24c8/brick",
                    "size": 0,
                    "node": "662c510140c20e808002f2b074bc0c50",
                    "device": "652a9bd2e40df882180479024ac4c24c8"
                }
            ]
        },
        {
            "name": "vol_70927734601288237463aa",
            "id": "70927734601288237463aa",
            "cluster" : "67e267ea403dfcdf80731165b300d1ca",
            "size": 123456,
            "replica": 2,
            "mount": {
                "glusterfs": "192.168.1.103:vol_70927734601288237463aa"
            },
            "bricks": [
                {
                    "id": "aaaaaad2e40df882180479024ac4c24c8",
                    "path": "/gluster/brick_aaaaaad2e40df882180479024ac4c24c8/brick",
                    "size": 0,
                    "node": "892761012093474071983852",
                    "device": "ff2137326add231578ffa7234"
                },
                {
                    "id": "bbbbbbd2e40df882180479024ac4c24c8",
                    "path": "/gluster/brick_bbbbbbd2e40df882180479024ac4c24c8/brick",
                    "size": 0,
                    "node": "714c510140c20e808002f2b074bc0c50",
                    "device": "49a9bd2e40df882180479024ac4c24c8"
                }
            ]
        }
    ]
}
```