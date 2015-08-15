So this is an experiment customizing existing docker images with DSRA specific configuration files and deploying them on the DSRA MESOS cluster.

My experiment customizes mesosphere/mesos-dns with custom DNS setting stored in config.json which needs to be deoloyed in the / directory. 

First I created a file, Dockerfile, which details how to customize the image. I essentially copied the Dockerfile from mesosphere/mesos-dns and added the ADD line to store the configuration file in the same directory.

    FROM mesosphere/mesos-dns
    MAINTAINER Matt Parker <matthew.parker@l-3com.com>
    ADD config.json /
    EXPOSE 53
    CMD ["/usr/bin/mesos-dns"]

Then you run the following command from the same directory as Dockerfile.

    docker build .

