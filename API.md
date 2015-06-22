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

### Node

#### Add new node


#### Delete node

### Devices

#### Add devices to node

## Volume

### Create

### Delete

### List