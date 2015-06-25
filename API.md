# Contents
* [Overview](#overview)
* [Authentication](#authentication)
* [API](#api)
    * [Clusters](#clusters)
        * [Create Cluster](#create_cluster)
        * [Cluster Information](#cluster_info)
        * [List Clusters](#list_clusters)
        * [Delete Cluster](#delete_cluster)
    * [Nodes](#nodes)
        * [Add node](#add_node)
        * [Node Information](#node_info)
        * [Delete node](#delete_node)
        * [List nodes](#list_nodes)
    * [Devices](#devices)
        * [Add devices](#add_devices)
        * [Device Information](#device_info)
    * [Volumes](#volumes)
        * [Volume Create](#volume_create)
        * [Volume Delete](#volume_delete)
        * [Volumes List](#volume_list)

<a name"overview" />
# Overview
Heketi is provides a RESTful management interface which can be used to manage the GlusterFS storage clusters.  Heketi first needs to learn about the cluster topologies before satisfying any requests.  It organizes data resources into the following: Clusters, contain Nodes, which contain Devices, which will contain Bricks.

<a name="authentication" />
# Authentication
The plan is to use Basic HTTP authentication over HTTPS, but it could change.  This is TBD.

<a name="api" />
# API
Heketi uses JSON as its data serialization format. XML is not supported.

Most APIs use use the following methods on the URIs:

* `/<REST endpoint>/{id}` with a JSON payload and/or a JSON response
* **POST**: Send data to Heketi where the _body_ has data described in JSON format.
* **GET**: Retrieve data from Heketi where the _body_ has data described in JSON format.
* **DELETE**: Deletes the specified object from Heketi.

Before servicing any requests, Heketi must first learn the cluster topologies.  Once it knows which nodes and disks to use, it can then service requests.

<a name="clusters" />
### Clusters
Heketi is able to manage multiple GlusterFS clusters, each composed of a set of storage nodes.  Once a cluster has been created, nodes can then be added to it for Heketi to manage.  A GlusterFS cluster is a set of nodes participating as a trusted storage pool.  Volumes do not cross cluster boundaries.

<a name="create_cluster" />
#### Create Cluster
* **Method:** _POST_  
* **Endpoint**:`/clusters`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 201
* JSON Request: 
    * name: _string_, _optional_, Name of cluster.  If omitted, the `id` of the cluster will be used as the name.
* JSON Response:
    * name: _string_, Name of cluster
    * id: _string_, UUID for node
    * nodes: _array_
        * On registration, this list will be empty.

```
    {
        "name": "67e267ea403dfcdf80731165b300d1ca",
        "id": "67e267ea403dfcdf80731165b300d1ca",
        "nodes": []
    }
```

<a name="cluster_info" />
#### Cluster Information
* **Method:** _GET_  
* **Endpoint**:`/clusters/{id}`
* **Response HTTP Status Code**: 200
* JSON Request: **None**
* JSON Response:
    * name: _string_, Name of cluster
    * id: _string_, UUID for node
    * nodes: _array of strings_, UUIDs of each node in the cluster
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

<a name="list_clusters" />
#### Lists Clusters
* **Method:** _GET_  
* **Endpoint**:`/clusters`
* **Response HTTP Status Code**: 200
* JSON Request: **None**
* JSON Response:
    * clusters: _array of cluster information_, See [Cluster Information](#cluster_info)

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

<a name="delete_cluster" />
#### Delete Cluster
* **Method:** _DELETE_  
* **Endpoint**:`/clusters/{id}`
* **Response HTTP Status Code**: 200
* **Response HTTP Status Code**: 409, Returned if it contains nodes
* JSON Request: **None**
* JSON Response: **None**

<a name="nodes" />
### Nodes
The _node_ RESTful endpoint is used to register a storage system for Heketi to manage.  Devices in this node can then be registered.

<a name="add_node" />
#### Add Node
* **Method:** _POST_  
* **Endpoint**:`/nodes`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 201
* JSON Request:
    * name: _string_, IP address of node
    * zone: _int_, failure domain.
    * cluster: _string_, UUID of cluster to whom this node should be part of.
    * Example:

```
{
    "name": "192.168.10.100",
    "zone": 1,
    "cluster": "67e267ea403dfcdf80731165b300d1ca"
}
```

* JSON Response:
    * name: _string_, IP address of node
    * zone: _int_, Failure Domain
    * id: _string_, UUID for node
    * cluster: _string_, UUID of cluster
    * storage: _map_
        * total: _uint64_, Total storage size of node in KB
        * free: _uint64_, Amount of storage available in KB
        * used: _uint64_, Amount of storage allocated in KB
    * devices: _array of strings_, On registration, this list will be empty.

```
    {
        "name": "192.168.1.103",
        "zone": 1,
        "id": "88ddb76ad403dfcdf80731165b300d1ca",
        "cluster: "67e267ea403dfcdf80731165b300d1ca",
        "storage":
        {
            "total": 0,
            "free": 0,
            "used": 0
        },
        "devices": []
    }
```

<a name="node_info" />
#### Node Information
* **Method:** _GET_
* **Endpoint**:`/nodes/{id}`
* **Response HTTP Status Code**: 200
* JSON Request: **None**
* JSON Response:
    * name: _string_, IP address of node
    * zone: _int_, Failure Domain
    * id: _string_, UUID for node
    * cluster: _string_, UUID of cluster
    * storage: _map_
        * total: _uint64_, Total storage size of node in KB
        * free: _uint64_, Amount of storage available in KB
        * used: _uint64_, Amount of storage allocated in KB
    * devices: _array devices info_, See [Device Information](#device_info)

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
            "id": "49a9bd2e40df882180479024ac4c24c8"
        }
    ]
}
```

<a name="delete_node" />
#### Delete Node
* **Method:** _DELETE_  
* **Endpoint**:`/nodes/{id}`
* **Response HTTP Status Code**: 200
* **Response HTTP Status Code**: 409, Node contains devices

<a name="list_nodes" />
#### PLANNING ON REMOVING SINCE IT IS AVAILABLE THROUGH CLUSTER ENDPOINT: List Nodes
* **Method:** _GET_  
* **Endpoint**:`/nodes`
* **Response HTTP Status Code**: 200

* JSON Response
    * nodes: _array_, An entry for each
        * name: _string_, IP address of node
        * zone: _int_, Failure Domain
        * id: _string_, UUID for node
        * stroge: _map_
            * total: _uint64_, Total storage size of node in KB
            * free: _uint64_, Amount of storage available in KB
            * used: _uint64_, Amount of storage allocated in KB
        * devices: _map_
             * id: _string_, Device UUID
                 * name: _string_, Device name
                 * weight: _int_, Device weight
                 * id: _string_, Device UUID
                 * total: _uint64_, Total storage size of node in KB
                 * free: _uint64_, Amount of storage available in KB
                 * used: _uint64_, Amount of storage allocated in KB
    
```
    {
        "nodes":
        [
            {
                "name": "192.168.1.103",
                "zone": 1,
                "id": "714c510140c20e808002f2b074bc0c50",
                "storage":
                {
                    "total": 2000000,
                    "free": 2000000,
                    "used": 0
                },
                "devices":
                {
                    "385fd26b40bfe81d806964ecae919501":
                    {
                        "name": "/dev/sdc",
                        "weight": 100,
                        "total": 1000000,
                        "free": 1000000,
                        "used": 0,
                        "id": "385fd26b40bfe81d806964ecae919501"
                    },
                    "49a9bd2e40df882180479024ac4c24c8":
                    {
                        "name": "/dev/sdh",
                        "weight": 100,
                        "total": 1000000,
                        "free": 1000000,
                        "used": 0,
                        "id": "49a9bd2e40df882180479024ac4c24c8"
                    }
                }
            },
            {
                "name": "192.168.1.102",
                "zone": 2,
                "id": "53367af240ababea8097f447574ea9ad",
                "storage":
                {
                    "total": 0,
                    "free": 0,
                    "used": 0
                },
                "devices":
                {
                }
            }
        ]
    }
```

<a name="devices" />
### Devices
The `devices` endpoint allows management of raw devices in the cluster.

<a name="add_devices" />
#### Add Devices
* **Method:** _POST_  
* **Endpoint**:`/devices`
* **Response HTTP Status Code**: 201
* JSON Request:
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
#### Device Information

<a name="volumes" />
## Volumes
These APIs inform Heketi to create a network file system of a certain size available to be used by clients.

<a name="volume_create" />
### Create
* **Method:** _POST_  
* **Endpoint**:`/volumes`
* **Response HTTP Status Code**: 201
* JSON Request:
    * size: _uint64_, Size of volume requested in KB
    * name: _string_, _optional_, Name of volume.  If not provided, the name of the volume will be `vol_{id}`, for example `vol_728faa5522838746abce2980`
    * replica: _int_, _optional_, Number of replica used for volume.  If replica is not provided, then it will default to `2`.  Used in **GlusterFS** only.

```
{ "size" : 10000000 }
```

* JSON Response:
    * name: _string_, Name of volume
    * size: _uint64_, Size of volume in KB
    * id: _string_, Volume UUID
    * mount: _string_, Information used to mount or gain access to the network volume file system
    * plugin: _map_, Information provided by the plugin

<a name="volume_delete" />
### Delete
* **Method:** _DELETE_  
* **Endpoint**:`/volumes/{id}`
* **Response HTTP Status Code**: 200

<a name="volume_list" />
### List
* **Method:** _GET_  
* **Endpoint**:`/volumes`
* **Response HTTP Status Code**: 200
* JSON Response