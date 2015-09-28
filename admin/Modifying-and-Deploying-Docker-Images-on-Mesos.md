So this is an experiment customizing existing docker images with DSRA specific configuration files and deploying them on the DSRA MESOS cluster.

My experiment customizes mesosphere/mesos-dns with custom DNS setting stored in config.json which needs to be deployed in the / directory. 

First I created a Dockerfile, which details how to customize the image. I essentially copied the Dockerfile from mesosphere/mesos-dns and added the ADD line to store the configuration file in the same directory.

    FROM mesosphere/mesos-dns
    MAINTAINER Matt Parker <matthew.parker@nowhere.com>
    ADD config.json /
    EXPOSE 53
    CMD ["/usr/bin/mesos-dns"]

Then execute the following command from the same directory as Dockerfile.

    docker build -t dsra/mesos-dns .

The new image can be found in your local registry

    core@r105u01 ~/dsra-dcos/docker/mesos-dns $ docker images

    REPOSITORY                               TAG                     IMAGE ID            CREATED             VIRTUAL SIZE
    dsra/mesos-dns                           latest                  2b613271f50e        40 minutes ago      220.6 MB
    endocode/zookeeper                       latest                  d4acf98772f0        5 months ago        359.8 MB
    garland/mesosphere-docker-mesos-master   latest                  840f521d53f4        7 months ago        637.1 MB

A private docker-hub is deployed in the DSRA cluster at hub.dsra.local:5000