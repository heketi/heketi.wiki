# Overview
This API would enable callers to create block storage from Gluster clusters which are then accessed over iSCSI protocol.  Just as in volumes, Heketi will allocate block storage in *any* Gluster cluster, providing storage needs to a massive number of clients.

# Workflow
TBD

# API

<a name="clusters" />

## Clusters
Heketi Cluster API will have to be updated to show block devices as shown below.

<a name="cluster_info" />

### Cluster Information
Cluster Information will also return blocks in the specific cluster
* **Method:** _GET_  
* **Endpoint**:`/clusters/{id}`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * id: _string_, UUID for node
    * nodes: _array of strings_, UUIDs of each node in the cluster
    * volumes: _array of strings_, UUIDs of each volume in the cluster
    * blocks: _array of strings_, UUIDs of each block device in the cluster
    * Example:

```json
{
    "id": "67e267ea403dfcdf80731165b300d1ca",
    "nodes": [
        "78696abbba372659effa",
        "799029acaa867a66934"
    ],
    "volumes": [
        "aa927734601288237463aa",
        "70927734601288237463aa"
    ],
    "blocks": [
        "cc927734601288237463aa",
        "dd927734601288237463aa"
    ]
}
```

<a name="blocks" />

## Block Storage API
These APIs inform Heketi to create an iSCSI block device of a certain size available to be used by clients.

<a name="block_create" />

### Create a block device
* **Method:** _POST_  
* **Endpoint**:`/blocks`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 202, See [Asynchronous Operations](#async)
* **Temporary Resource Response HTTP Status Code**: 303, `Location` header will contain `/blocks/{id}`. See [Block Info](#block_info) for JSON response.
* **JSON Request**:
    * size: _int_, Size of volume requested in GB
    * clusters: _array of string_, _optional_, UUIDs of clusters where the volume should be created.  If omitted, each cluster will be checked until one is found that can satisfy the request.
    * hacount: _int_, _optional_, Number of paths to reach the target, If omitted, one path will be created by default.
    * Example:

```json
{
    "size": 100,
    "clusters": [
        "2f84c71240f43e16808bc64b05ad0d06",
        "5a2c52d04075373e80dbfa1e291ba0de"
    ],
    "hacount": 3
}
```
* **JSON Response**:
{
    * id: _string_, Volume UUID
    * size: _int_, Size of volume in GB
    * cluster: _string_, UUID of cluster which contains this volume  ( NOT NEEDED? )
    * block: _struct blockvolume_, which will have below members in it.
      * name: _string_, Name of the Block Volume.
      * hosts: _array of string_, IPs of block hosts or targets for this block volume.
      * hacount: _int_ , Number of paths to the Target.
      * Iqn:   _string_, IQN of the Target.
      * Lun:  _int_ , Lun number of the Target.
      * FStype: _string_, optional, filesystem of the block.
      * Options: _key:value_, optional, Volume options if any.    
    

```
type BlockVolumeInfo struct {
	Id      string `json:"id"`
        Size    int `json:"size"`
        Cluster string `json:"cluster"`
	Block   struct {
		BlockVolume struct {
                   Name           string `json:"name"`
                   TargetPortals  []string `json:"hosts"`
                   Hacount        int `json:"hacount"`
                   Iqn            string `json:"iqn"`
                   Lun            int `json:lun`
                   FStype         string `json:"ext4"
	           Options        map[string]string `json:"options"`
		} `json:"blockvolume"`,
	} `json:"block"`
}
```
Example:

```json
{
    "id": "70927734601288237463aa",
    "size": 10,
    "cluster": "67e267ea403dfcdf80731165b300d1ca",
    "block": { "Name": "demovol", 
               "TargetPortals": ["10.0.0.1", "10.0.0.2", "10.0.0.3"],
               "HaCount": 3,
               "Iqn": "iqn.2016.12.gluster-block.org",
               "Lun": 0,
               "FStype": "ext4",
               "Options": "nil",
             },
}
```

<a name="block_info" />

### Block Information
* **Method:** _GET_
* **Endpoint**:`/blocks/{id}`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * size: _int_, Size of volume in GB
    * id: _string_, Volume UUID
    * block: _struct blockvolume_, which will have below members in it.
      * name: _string_, Name of the Block Volume.
      * hosts: _array of string_, IPs of block hosts or targets for this block volume.
      * hacount: _int_ , Number of paths to the Target.
      * Iqn:   _string_, IQN of the Target.
      * Lun:  _int_ , Lun number of the Target.
      * FStype: _string_, optional, filesystem of the block.
      * Options: _key:value_, optional, Volume options if any.    
    * cluster: _string_, UUID of cluster which contains this volume
    * Example:

```json
{
    "id": "70927734601288237463aa",
    "cluster": "67e267ea403dfcdf80731165b300d1ca",
    "block": { "Name": "demovol", 
               "TargetPortals": ["10.0.0.1", "10.0.0.2", "10.0.0.3"],
               "HaCount": 3,
               "Iqn": "iqn.2016.12.gluster-block.org",
               "Lun": 0,
               "FStype": "ext4",
               "Options": "nil",
             },
    "size": 100
}
```

<a name="block_expand" />

### Expand a block device
New volume size will be reflected in the volume information.
* **Method:** _POST_  
* **Endpoint**:`/blocks/{id}/expand`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 202, See [Asynchronous Operations](#async)
* **Temporary Resource Response HTTP Status Code**: 303, `Location` header will contain `/blocks/{id}`. See [Block Info](#Block_info) for JSON response.
* **JSON Request**:
    * expand_size: _int_, Amount of storage to add to the existing volume in GB

```json
{ "expand_size" : 1000000 }
```

<a name="block_delete" />

### Block Delete
Delete block device
* **Method:** _DELETE_  
* **Endpoint**:`/blocks/{id}`
* **Response HTTP Status Code**: 202, See [Asynchronous Operations](#async)
* **Temporary Resource Response HTTP Status Code**: 204

<a name="block_list" />

### Block Device List
* **Method:** _GET_  
* **Endpoint**:`/blocks`
* **Response HTTP Status Code**: 200
* **JSON Response**:
    * blocks: _array strings_, List of block UUIDs.
    * Example:

```json
{
    "blocks": [
        "aa927734601288237463aa",
        "70927734601288237463aa"
    ]
}
```

# Security
TBD

# Comments
Please add comments below:
