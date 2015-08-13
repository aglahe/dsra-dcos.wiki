# DSRA DCOS Documentation

**MESOS Interfaces**
* Marathon - http://10.105.0.5:8080
* Mesos Web UI - http://10.105.0.7:5050

**Task List**
* [Persistent volumes](http://mesos.apache.org/documentation/latest/persistent-volume/) for HDFS. Mesosphere HDFS [docs](https://github.com/mesosphere/hdfs).
* [MESOS DNS](https://mesosphere.github.io/mesos-dns/)

* Multi-tenancy - possibly controlled through [ACL](http://mesos.apache.org/documentation/latest/authorization/)
* Add Spark and Hadoop frameworks
* Configure external_log_file or log_dir on Master nodes
* Fix the following error - core@r105u07 ~/dsra-dcos/coreos/fleet $ fleetctl status docker-registry.service 
Error running remote command: SSH_AUTH_SOCK environment variable is not set. Verify ssh-agent is running. See https://github.com/coreos/fleet/blob/master/Documentation/using-the-client.md for help.

**Completed Tasks**
* Docker registry deployment on MESOS and associative storage - Started on x.x.x.1 with storage at /data/docker-registry
