There are currently no RPMs (see [Milestone](https://github.com/heketi/heketi/milestones/Fedora/CentOS%20Support)) or DEB packages to install Heketi.  Instead, please follow the instructions below to easily install Heketi onto a system.

# Overview
Heketi can be installed on any system as long as it has access to all storage nodes that it will be required to manage.  Also, please keep in mind that the database today is a single point of failure, so it must be installed in a safe location (see [#208](https://github.com/heketi/heketi/issues/208)).

# EPEL/Fedora Installation
To install Heketi on an EPEL/Fedora please type the following:

* Fedora: 

```
# dnf install heketi
```

* EPEL

```
# yum install heketi
```



# Other Linux Systems
Download the latest Heketi version from [Releases](https://github.com/heketi/heketi/releases). For example:

```
$ wget https://github.com/heketi/heketi/releases/download/1.0.0/heketi-1.0.0.linux.amd64.tar.gz
$ tar xzvf heketi-1.0.1.linux.amd64.tar.gz
$ cd heketi
$ ./heketi -version
Heketi v1.0.1
```
# Next
Please visit [Running the server](Running-the-server)