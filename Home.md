
### About DSRA

Data Science Research Architecture (DSRA), Data Center OS, is an implementation of Apache Mesos provided for performers to use existing distributed computing frameworks, build their own distributed processing frameworks within the Mesos architecture, or deploy custom Docker applications into the cloud using Marathon. Docker embodies functionality similar to OpenStack.

### Requirements

This new system was build around the following set of general requirements distilled from DEVOPS operations and performer capability requests:

1. Improve hardware resource utilization 
    - Migrate from static to dynamic hardware resource allocation
    - Elastic infrastructure
    - Dynamic GPU utilization alternative to PCI pass-through
2. Manage heterogeneous frameworks and standalone applications
3. Performers utilize containerized applications (i.e. docker)
4. Maximize support for performer’s tools and development languages
    - Hadoop, Spark, Julia, MPI, RHadoop, MongoDB
    - Java, Python, C++
5. Scalable & fault tolerant
6. User self-service tools & API access
7. Security & multi-tenancy
8. Resource management in public clouds (i.e. Amazon, RackSpace, etc)
9. Update framework independent of applications with no downtime

### Goals

Eventually, the goal of the new architecture is to consolidate the existing cloud infrastructure (CPUs, GPUs, storage, memory, etc.) into one large computing environment and move away multiple from static clouds at an unclassified level. Mesos will allow performers to concurrently spin-up distributed computing frameworks (i.e. Spark, Yarn, MPI, etc), complete the computing tasks, and tear them down on the fly. By consolidating the infrastructure, DARPA performers will be able to take advantage of the computing resources as one large cloud, while protecting access to sensitive data and applications.

### Interacting with DSRA

The system provides three primary ways of interacting with the system: Marathon, Mesos UI, and Docker. We have prepared a client that works with either Vagrant or Docker 1.8.

### Vagrant


### Docker

![](./overview/system-overview.png "System Overview")

How about some additional text.
