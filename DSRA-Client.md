### VPN



### Vagrant

There is Vagrant client is the DSRA-DCOS codebase under /client. Users should download the codebase, switch to the client directory and type 
```
vagrant up
```
The client provides users access to Fleet, etcd, Spark 1.5, Mesos, Kafka, MongoDB, Docker, Hadoop/HDFS, Go, and Python. In the future, software packages will be added/removed as the development team sees fit. 

There is Vagrant client is the DSRA-DCOS codebase under /client. Users should download the codebase, switch to the client directory and type 
```
vagrant up
```
The client provides users access to Fleet, etcd, Spark 1.5, Mesos, Kafka, MongoDB, Docker, Hadoop/HDFS, Go, and Python. In the future, software packages will be added/removed as the development team sees fit. 

![](https://github.com/aglahe/dsra-dcos/tree/master/client "Vagrant Client")

### Interacting with DSRA

The system provides three primary ways of interacting with the system: Marathon, Mesos UI, and Vagrant. We have prepared a client that works with either Vagrant or Docker 1.8.

![](./overview/system-overview.png "System Overview")

### Marathon

One of the primary tools users will have access to is Marathon. It is used to deploy long running processes on the system. Primarily it will be used to launch user-created docker containers. For more information on Marathon, please consult the this guide. Examples starting processes and deploying docker containers can be found here.

### Mesos UI

Currently, users will have access to the Mesos web interface, which provides an overview of all tasks being either launchd or run currently of the system. When failures occur, the system provides access to the failed process' sandbox, where users can inspect both the error and standard output logs. Tasks launched via Marathon or another Mesos framework, like Spark, are managed here.


