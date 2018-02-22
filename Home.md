
![overview](https://github.com/heketi/heketi/wiki/images/overview.png)

Heketi provides a RESTful management interface which can be used to manage the life cycle of GlusterFS volumes. With Heketi, cloud services like OpenStack Manila, Kubernetes, and OpenShift can dynamically provision GlusterFS volumes with any of the supported durability types.  Heketi will automatically determine the location for bricks across the cluster, making sure to place bricks and its replicas across different failure domains.  Heketi also supports any number of GlusterFS clusters, allowing cloud services to provide network file storage without being limited to a single GlusterFS cluster.

Heketi's official documentation is located in the [docs/ directory](https://github.com/heketi/heketi/tree/master/docs) within the repo. If you wish to contribute to the project improving our documentation is a great place to start. We welcome you to file an issue or create a pull request to help us raise the quality of our docs.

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