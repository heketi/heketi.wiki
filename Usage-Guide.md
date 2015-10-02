# Example
An example of the usage workflow can be seen by visiting the [Demo](https://github.com/heketi/vagrant-heketi).

# Requirements
Heketi requires ssh access to the nodes that it will manage.  For that reason, Heketi has the following requirements:

* SSH Access
    * SSH user and public key already setup on the node
    * SSH user must have password-less sudo
* System must have glusterd service enabled and glusterfs-server installed
* Disks registered with Heketi must be in raw format.

# Workflow

* [Installation](Installation)
* [Running the server](Running-the-server)
* [Setting up the topology](Setting-up-the-topology)
* Creating a volume

