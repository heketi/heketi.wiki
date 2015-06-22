Heketi is provides a RESTful management interface which can be used to manage the storage cluster.  Heketi first needs to learn about the cluster topology before satisfying any requests.

# Authentication
TBD

# API
Heketi uses JSON as its data serialization format.  For that reason, header `Content-type: application/json` will be set when sending or receiving data. XML is not supported.

Most APIs use use the following methods on the URIs:

* **POST**: Send data to Heketi where the _body_ has data described in JSON format.
* **GET**: Retrieve data from Heketi where the _body_ has data described in JSON format.
* **DELETE**: Deletes the specified object from Heketi.

## Cluster Topology
Before servicing any requests, Heketi must first learn the cluster topology.  Once it knows which nodes and disks to use, it can then service requests.

### Node
The _node_ RESTful endpoint is used to register a storage system for Heketi to manage.  Devices in this node can then be registered.

#### Add new node
* **Method:** _POST_  
* **Endpoint**:`/nodes`
* **Content-Type**: `application/json`
* **Response HTTP Status Code**: 201
* JSON Request:
    * name: _string_, IP address of node
    * zone: _int_, failure domain.
    * cluster: _int_, storage cluster to whom this node should be part of.  If omitted, it will be added to cluster `1`.
    * Example:

```
{
    "name": "192.168.10.100",
    "zone": 1,
    "cluster": 1
}
```

* JSON Response:
    * name: _string_, IP address of node
    * zone: _int_, Failure Domain
    * id: _string_, UUID for node
    * stroge: _map_
        * total: _uint64_, Total storage size of node in KB
        * free: _uint64_, Amount of storage available in KB
        * used: _uint64_, Amount of storage allocated in KB
    * devices: _array_
        * On registration, this list will be empty.

```
    {
        "name": "192.168.1.103",
        "zone": 1,
        "id": "67e267ea403dfcdf80731165b300d1ca",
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
```

#### Delete node
* **Method:** _DELETE_  
* **Endpoint**:`/nodes/{id}`
* **Response HTTP Status Code**: 200

#### List nodes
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
        * devices: _array_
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
                    "total": 0,
                    "free": 0,
                    "used": 0
                },
                "devices":
                {
                    "385fd26b40bfe81d806964ecae919501":
                    {
                        "name": "/dev/sdc",
                        "weight": 100,
                        "total": 0,
                        "free": 0,
                        "used": 0,
                        "id": "385fd26b40bfe81d806964ecae919501"
                    },
                    "49a9bd2e40df882180479024ac4c24c8":
                    {
                        "name": "/dev/sdh",
                        "weight": 100,
                        "total": 0,
                        "free": 0,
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

#### Add Device(s)
* **Method:** _GET_  
* **Endpoint**:`/nodes/{id}/devices`
* **Response HTTP Status Code**: 201
* JSON Request:
    * devices: _string_, Array of devices
        * name: _string_, Device name
        * weight: _int_, Device weight.  The relative weight of the device in comparison to other devices.
    * Example:
```
{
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

## Volume

### Create

### Delete

### List