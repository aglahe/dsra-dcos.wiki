### Interacting with DSRA

The system provides three primary ways of interacting with the system: Marathon, Mesos UI, and Vagrant. We have prepared a client that works with Vagrant. Docker clients can be supported by request.

![](./overview/system-overview.png "System Overview")

### VPN

Prior to accessing the system, users must log into the DSRA VPN. Please contact system administrators concerning your login credentials.

### Vagrant

There is Vagrant client in the DSRA-DCOS codebase under the /client subdirectory. Users should download the codebase, switch to the client directory and type 
```
vagrant up
```
The client provides users access to Fleet, EtcD, Spark 1.5, Mesos, Docker, Hadoop/HDFS, Go, and Python. In the future, software packages will be added/removed as the development team sees fit. 

![](https://github.com/aglahe/dsra-dcos/tree/master/client "Vagrant Client")

### Marathon

One of the primary tools users will have to deploy software onto the Mesos cluster is Marathon. It is used to deploy long running processes on the system (i.e. web servers, databases, etc.). Primarily, it will be used to launch user-created docker containers. For more information on Marathon, please consult the this guide. Examples starting processes and deploying docker containers can be found [here](https://github.com/aglahe/dsra-dcos/wiki/Using-Marathon) or in the [Marathon guide](https://mesosphere.github.io/marathon/docs/application-basics.html).

### Mesos UI

Currently, users will have access to the Mesos web interface, which provides an overview of all tasks being either launchd or run currently of the system. When failures occur, the system provides access to the failed process' sandbox, where users can inspect both the error and standard output logs. Tasks launched via Marathon or another Mesos framework, like Spark, are managed here. 

### HDFS

HDFS is used for high-availability data storage used in the other programs. Libraries to interact with the system have been deploy in the Vagrant image. Hue will be deployed, allowing users to interact with the file system.

### Private Docker Registry

Our system provides a private docker registry (hub.dsra.local:5000), which can be used to stage docker images for use with Mesos or Marathon. Currently, the system stores various images related to the DSRA architectural components. If users would like to stage their own images, contact the administrator to setup a registry account.
