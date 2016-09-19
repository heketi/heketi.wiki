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

<a name="volume_info" />
### Volume Information
* **Method:** _GET_
* **Endpoint**:`/volume/{id}`
* **Response HTTP Status Code**: 200
* **JSON Request**: None
* **JSON Response**:
    * name: _string_, Name of volume
    * size: _int_, Size of volume in GB
    * id: _string_, Volume UUID
    * cluster: _string_, UUID of cluster which contains this volume
    * durability: _map_, Durability settings.  See [Volume Create](#volume_create) for more information.
    * snapshot: _map_, If omitted, snapshots are disabled.
        * enable: _bool_, Snapshot support requested for this volume.
        * factor: _float32_, _optional_, Snapshot reserved space factor if enabled
    * replica: _int_, Replica count
    * mounts: _map_, Information used to mount or gain access to the network volume file system
        * glusterfs: _map_, Mount point information for native GlusterFS FUSE mount
            * device: _string_, Mount point used for native GlusterFS FUSE mount
            * options: _map_, Optional mount options to use
                * backup-volfile-servers: _string_, List of backup volfile servers [[1](https://www.mankier.com/8/mount.glusterfs)] [[2](https://access.redhat.com/documentation/en-US/Red_Hat_Storage/2.0/html/Administration_Guide/chap-Administration_Guide-GlusterFS_Client.html#sect-Administration_Guide-GlusterFS_Client-GlusterFS_Client-Mounting_Volumes)] [[3](http://blog.gluster.org/category/mount-glusterfs/)].  It is up to the calling service to determine which of the volfile servers to use in the actual mount command.
    * brick: _array of maps_, Bricks used to create volume. See [Device Information](#device_info) for brick JSON description
    * Example:

```json
{
    "name": "vol_70927734601288237463aa",
    "id": "70927734601288237463aa",
    "cluster": "67e267ea403dfcdf80731165b300d1ca",
    "size": 123456,
    "durability": {
        "type": "replicate",
        "replicate": {
            "replica": 3
        }
    },
    "snapshot": {
        "enable": true,
        "factor": 1.2
    },
    "mount": {
        "glusterfs": {
            "device": "192.168.1.103:vol_70927734601288237463aa",
            "options": {
                "backup-volfile-servers": "192.168.1.103,192.168.101"
            }
        }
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
New volume size will be reflected in the volume information.
* **Method:** _POST_  
* **Endpoint**:`/volumes/{id}/expand`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 202, See [Asynchronous Operations](#async)
* **Temporary Resource Response HTTP Status Code**: 303, `Location` header will contain `/volumes/{id}`. See [Volume Info](#volume_info) for JSON response.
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