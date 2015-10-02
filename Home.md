Welcome to the heketi wiki!


![overview](https://github.com/heketi/heketi/wiki/images/overview.png)

Heketi provides a RESTful management interface which can be used to manage the life cycle of GlusterFS volumes. The goal of Heketi is to provide a simple way to create, list, and delete GlusterFS volumes in multiple storage clusters. Heketi intelligently will manage the allocation, creation, and deletion of bricks throughout the disks in the cluster.

Currently, Heketi only provides volume create, delete, and expand commands.  Any other commands, like snapshots[1], volume options, etc, must be sent directly to GlusterFS.  We are currently investigating including the snapshot services in a future release.

# Demo
Please visit [Vagrant-Heketi](https://github.com/heketi/vagrant-heketi) for demo information

# Screencasts

### Talk: Heketi Introduction @ Gluster.Next: September 28, 2015
[![heketi_intro](http://img.youtube.com/vi/iBFfHv4bne8/1.jpg)](https://youtu.be/iBFfHv4bne8?t=230)

# Notes
> [1] https://github.com/heketi/heketi/issues/207