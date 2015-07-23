##CLI


####Create a new cluster
```heketi cluster add```

#### Get cluster information
```heketi cluster info <id>```

#### Get list of clusters
```heketi cluster list```

#### Remove a cluster
```heketi cluster remove <id>```

#### Add a node to cluster
```heketi node add <int zone> <host1> <ip1>, <host2> <ip2>```

#### Get node information
```heketi node info <id>```

#### Remove a node
```heketi node remove <id>```

####  Add device(s) to node
```heketi device add <node id> <name1> <weight1>, <name2> <weight2>```

#### Get device information
```heketi device info <id>```

#### Remove device
```heketi device remove <id>```

#### Create a new volume
```heketi volume add  <size int> -name <volume name> -replica <int> -snap <bool> <float32> -c <cluster1> <cluster2>```

#### Get volume information
```heketi volume info <id>```

#### Expand an existing volume
```heketi volume expand <id> <int>```

#### Delete an existing volume
```heketi volume remove <id>```

#### Get list of volumes
```heketi volume list```

