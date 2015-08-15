So this is an experiment customizing existing docker images with DSRA specific configuration files and deploying them on the DSRA MESOS cluster.

My experiment customizes mesosphere/mesos-dns with custom DNS setting stored in config.json which needs to be deoloyed in the / directory. 

First I created a file, Dockerfile, which details how to customize the image. I essentially copied the Dockerfile from mesosphere/mesos-dns and added the ADD line to store the configuration file in the same directory.

    FROM mesosphere/mesos-dns
    MAINTAINER Matt Parker <matthew.parker@l-3com.com>
    ADD config.json /
    EXPOSE 53
    CMD ["/usr/bin/mesos-dns"]

Then you run the following command from the same directory as Dockerfile.

    docker build dsra/mesos-dns .

And it will show up in your local registry

    core@r105u01 ~/dsra-dcos/docker/mesos-dns $ docker images

    REPOSITORY                               TAG                     IMAGE ID            CREATED             VIRTUAL SIZE
    dsra/mesos-dns                           latest                  2b613271f50e        40 minutes ago      220.6 MB
    registry                                 2                       2f1ef7702586        35 hours ago        220.6 MB
    mesosphere/marathon                      latest                  4f55a1b643e0        3 days ago          989.3 MB
    mesosphere/mesos-master                  0.23.0-1.0.ubuntu1404   1c31104129d2        2 weeks ago         512.5 MB
    mesosphere/mesos-dns                     latest                  f91918b00a57        3 months ago        220.6 MB
    endocode/zookeeper                       latest                  d4acf98772f0        5 months ago        359.8 MB
    garland/mesosphere-docker-mesos-master   latest                  840f521d53f4        7 months ago        637.1 MB
