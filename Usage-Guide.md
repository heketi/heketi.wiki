##CLI


####Create a new cluster
```heketi cluster create```


#### Get cluster information
```heketi cluster info <id>```


#### Get list of clusters
```heketi cluster list```


#### Remove a cluster
```heketi cluster destroy <id>```


#### Add a node to cluster
```
heketi node add \
  -zone <zone> \
  -management-host-name <hostname> \
  -storage-host-name <hostname> \
  -clusterid <cluster>
```

#### Get node information
```heketi node info <id>```


#### Remove a node
```heketi node destroy <id>```


####  Add device(s) to node
```
heketi device add -nodeid <node> \
  -device-name <device> \
  -weight <weight> <--Optional

```

#### Get device information
```heketi device info <id>```


#### Remove device
```heketi device destroy <id>```
 

#### Create a new volume
```
heketi volume add -size <sizegb> \
  -name <name> \ <-- Optional
  -replica <replica> \ <-- Optional
  -snap-factor <factor> \ Optional
  -clusters <clusterid>,<clusterid2>,...
```


#### Get volume information
```heketi volume info <id>```


#### Expand an existing volume
```heketi volume expand <id> <int>```


#### Delete an existing volume
```heketi volume destroy <id>```


#### Get list of volumes
```heketi volume list```

