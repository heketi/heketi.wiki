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
  -zone ZONE \
  -management-host-name HOSTNAME \
  -storage-host-name HOSTNAME \
  -clusterid CLUSTER
```

#### Get node information
```heketi node info <id>```


#### Remove a node
```heketi node remove <id>```


####  Add device(s) to node
```heketi device add <node id> <name1> <weight1>, <name2> <weight2>```

:speech_balloon: I am going to change the API to only add one device at a time since it is asynchronous anyways.  From client point of view you can add multiple devices at a time, or one at a time to keep things simple.

Example:

```
heketi device add -nodeid NODE -device-name DEVICE -weight WEIGHT
```

I would also make weight optional. If not supplied, use a value of `100`.


#### Get device information
```heketi device info <id>```


#### Remove device
```heketi device remove <id>```
 

#### Create a new volume
```heketi volume add  <size int> -name <volume name> -replica <int> -snap <bool> <float32> -c <cluster1> <cluster2>```

:speech_balloon: Size should be an option. Maybe something like this:

```
heketi volume add -size SIZEGB \
  -name NAME \ <-- Optional
  -replica REPLICA \ <-- Optional
  -snap-factor FACTOR \ Optional
  -clusters CLUSTERID,CLUSTERID,... \ Command separated
```


#### Get volume information
```heketi volume info <id>```


#### Expand an existing volume
```heketi volume expand <id> <int>```


#### Delete an existing volume
```heketi volume destroy <id>```


#### Get list of volumes
```heketi volume list```

