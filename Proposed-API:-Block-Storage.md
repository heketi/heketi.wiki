# Overview
This API would enable callers to create block storage from Gluster clusters which are then accessed over iSCSI protocol.  Just as in volumes, Heketi will allocate block storage *any* Gluster cluster, providing storage needs to a massive number of clients.

# Workflow
TBD

# API
<a name="volumes" />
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
    * Example:

```json
{
    "size": 100,
    "clusters": [
        "2f84c71240f43e16808bc64b05ad0d06",
        "5a2c52d04075373e80dbfa1e291ba0de"
    ]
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
    * cluster: _string_, UUID of cluster which contains this volume
    * Example:

```json
{
    "id": "70927734601288237463aa",
    "cluster": "67e267ea403dfcdf80731165b300d1ca",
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
* **Temporary Resource Response HTTP Status Code**: 303, `Location` header will contain `/volumes/{id}`. See [Block Info](#Block_info) for JSON response.
* **JSON Request**:
    * expand_size: _int_, Amount of storage to add to the existing volume in GB

```json
{ "expand_size" : 1000000 }
```

<a name="volume_delete" />
### Volume Delete
When a volume is deleted, Heketi will first stop, then destroy the volume.  Once destroyed, it will remove the allocated bricks and free the allocated space.
* **Method:** _DELETE_  
* **Endpoint**:`/volumes/{id}`
* **Response HTTP Status Code**: 202, See [Asynchronous Operations](#async)
* **Temporary Resource Response HTTP Status Code**: 204

<a name="volume_list" />
### Volume List
* **Method:** _GET_  
* **Endpoint**:`/volumes`
* **Response HTTP Status Code**: 200
* **JSON Response**:
    * volumes: _array strings_, List of volume UUIDs.
    * Example:

```json
{
    "volumes": [
        "aa927734601288237463aa",
        "70927734601288237463aa"
    ]
}
```

# Security
TBD