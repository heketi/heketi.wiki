
![overview](https://github.com/heketi/heketi/wiki/images/overview.png)

Heketi provides a RESTful management interface which can be used to manage the life cycle of GlusterFS volumes. With Heketi, cloud services like OpenStack Manila, Kubernetes, and OpenShift can dynamically provision GlusterFS volumes with any of the supported durability types.  Heketi will automatically determine the location for bricks across the cluster, making sure to place bricks and its replicas across different failure domains.  Heketi also supports any number of GlusterFS clusters, allowing cloud services to provide network file storage without being limited to a single GlusterFS cluster.

Currently, Heketi only provides volume create, delete, and expand commands.  Any other commands, like snapshots[1], volume options, etc, must be sent directly to GlusterFS.  We are currently investigating including the snapshot services in a future release.

# Demo
See [Demo](Demo)

# Screencasts

### Talk: Heketi Introduction @ Gluster.Next: September 28, 2015
[![heketi_intro](http://img.youtube.com/vi/iBFfHv4bne8/1.jpg)](https://youtu.be/iBFfHv4bne8?t=225)

### Talk: Devconf.cz 2016
[![image](https://img.youtube.com/vi/jpkG4wciy4U/3.jpg)](https://www.youtube.com/watch?v=jpkG4wciy4U) [Slides](https://github.com/lpabon/go-slides)

# Reach us on
Freenode: #heketi

Mail: heketi-devel@gluster.org

# Notes
> [1] https://github.com/heketi/heketi/issues/207