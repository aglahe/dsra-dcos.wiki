![](http://spark.apache.org/images/spark-logo.png)

## Overview

The DSRA system is configured to run Spark 1.5.0. Spark
interacts with Mesos through a preconfigured framework
running on system via the Spark Mesos Dispatcher.
The dispatcher accepts job requests and creates 
spark tasks on the Mesos cluster to process your job.
Updates can be tracked through its web interface,
which we'll cover in the following examlpe.

# Docker Client

We provided a preconfigured Spark client running inside
a docker container. The container can be downloaded from
[FIX THIS]

# Spark Pi Example in Cluster Mode

Here we walk through the process of configuring the Spark 
client to 

[NEED TO ADD USER/PASS FOR AUTHORIZATION]

# Spark Mesos Dispatcher

Apache Mesos integrates different  computational paradigms
by communicating resource information to framework
schedulers. Spark comes with a custom framework,
which can be seen as ready to accept cluster tasking
in the frameworks page of the Mesos UI as seen in
Figure 1 below.

![Figure 1](./spark/spark-mesos-dispatcher.png, "Figure 1")

Once the Spark job is submitted through Spark Submit,
the Spark Dispatcher allocates tasks on mesos. Figure 1
depicts the Mesos UI tracking the Spark Job's processing.

![Figure 2](./spark/spark1.png)

![Figure 3](./spark/spark2.png)

![Figure 4](./spark/spark3.png)

![Figure 5](./spark/spark4.png)

![Figure 6](./spark/spark5.png)

![Figure 6](./spark/spark6.png)
