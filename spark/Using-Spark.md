# Using Spark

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
a docker container. The container can be downloaded by
running the foopj

# Spark Pi Example in Cluster Mode

Here
we walk through the process of configuring the Spark 
client to 


![Figure 0](./spark/spark-mesos-dispatcher.png)s

Once the Spark job is submitted through Spark Submit,
the Spark Dispatcher allocates tasks on mesos. Figure 1
depicts the Mesos UI tracking the Spark Job's processing.

![Figure 1](./spark/spark1.png)

![Figure 2](./spark/spark2.png)

![Figure 3](./spark/spark3.png)

![Figure 4](./spark/spark4.png)

![Figure 5](./spark/spark5.png)

![Figure 6](./spark/spark6.png)
