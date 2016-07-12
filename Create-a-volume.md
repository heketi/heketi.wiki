To create a volume you can use the [Volume Create API](https://github.com/heketi/heketi/wiki/API#volume_create) or the command line client.

From the command line client, you can type the following to create a 1TB volume with replica 3 durability:

```
$ heketi-cli volume create --size=1024
```

Once the request has been completed, which could take some time depending on the hardware, information about the volume will be displayed on standard out, including the mount point of the volume.

# Example
There is an example of how to create a volume during the [Gluster.Next](https://www.youtube.com/watch?v=iBFfHv4bne8&t=2750) talk.