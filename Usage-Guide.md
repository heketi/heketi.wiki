##CLI


####Create a new cluster
```heketi cluster add```

:speech_balloon:  Maybe `cluster create` because we are not adding a new cluster

#### Get cluster information
```heketi cluster info <id>```

:+1: Looks good.  No options in this one

#### Get list of clusters
```heketi cluster list```

:+1: Looks good.  No options in this one

#### Remove a cluster
```heketi cluster remove <id>```

:speech_balloon: Since we `create` then we should `destroy` or `delete`. So this one should probably be `cluster destroy` or `cluster delete`

#### Add a node to cluster
```heketi node add <int zone> <host1> <ip1>, <host2> <ip2>```

:speech_balloon: I think this one will require options as follows:

```
heketi node add \
  -zone ZONE \
  -management-host-name HOSTNAME \
  -storage-host-name HOSTNAME \
  -clusterid CLUSTER
```

#### Get node information
```heketi node info <id>```

:+1: Looks good

#### Remove a node
```heketi node remove <id>```

:+1: Looks good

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

:+1: 

#### Remove device
```heketi device remove <id>```

:+1: 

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

No need to add -snap bool, since providing a snap factor must enable snapping.  I added to the JSON because it was easier to parse :smiley: 


#### Get volume information
```heketi volume info <id>```

:+1: 

#### Expand an existing volume
```heketi volume expand <id> <int>```

:+1: 

#### Delete an existing volume
```heketi volume remove <id>```

:speech_balloon: Same as cluster, since we use the verb `create` we should use `delete` or `destroy`.

#### Get list of volumes
```heketi volume list```

:+1: 
