So this is an experiment customizing existing docker images with DSRA specific configuration files and deploying them on the DSRA MESOS cluster.

My experiment customizes mesosphere/mesos-dns with custom DNS setting stored in config.json which needs to be deoloyed in the / directory. 

First I created a file, Dockerfile, which details how to customize the image. I essentially copied the Dockerfile from mesosphere/mesos-dns and added the ADD line to store the configuration file in the same directory.

    FROM mesosphere/mesos-dns
    MAINTAINER Matt Parker <matthew.parker@l-3com.com>
    ADD config.json /
    EXPOSE 53
    CMD ["/usr/bin/mesos-dns"]

Then you run the following command from the same directory as Dockerfile.

    docker build -t dsra/mesos-dns .

And it will show up in your local registry

    core@r105u01 ~/dsra-dcos/docker/mesos-dns $ docker images

    REPOSITORY                               TAG                     IMAGE ID            CREATED             VIRTUAL SIZE
    dsra/mesos-dns                           latest                  2b613271f50e        40 minutes ago      220.6 MB
    endocode/zookeeper                       latest                  d4acf98772f0        5 months ago        359.8 MB
    garland/mesosphere-docker-mesos-master   latest                  840f521d53f4        7 months ago        637.1 MB

A private docker-hub exists on the MESOS CLUSTER at 10.105.0.1

    core@r105u07 ~ $ fleetctl list-unit-files
    UNIT			HASH	DSTATE		STATE		TARGET
    docker-registry.service	663d45f	launched	launched	077dc9f0.../10.105.0.1
    marathon@.service	cb2450e	inactive	inactive	-
    marathon@1.service	cb2450e	launched	launched	4b46525d.../10.105.0.5
    marathon@2.service	cb2450e	launched	launched	077dc9f0.../10.105.0.1
    mesos-master@.service	83ff254	inactive	inactive	-
    mesos-master@1.service	83ff254	launched	launched	4b46525d.../10.105.0.5
    mesos-master@2.service	83ff254	launched	launched	077dc9f0.../10.105.0.1
    mesos-master@3.service	83ff254	launched	launched	905865d6.../10.105.0.7
    mesos-slave@.service	1375b4c	inactive	inactive	-
    mesos-slave@1.service	1375b4c	launched	launched	f12b8114.../10.105.0.15
    mesos-slave@10.service	1375b4c	launched	launched	8e5761af.../10.105.0.19
    mesos-slave@11.service	1375b4c	launched	launched	5259410a.../10.105.0.17
    mesos-slave@2.service	1375b4c	launched	launched	068b7cd4.../10.105.0.27
    mesos-slave@3.service	1375b4c	launched	launched	582eb3b8.../10.105.0.11
    mesos-slave@4.service	1375b4c	launched	launched	d7d84003.../10.105.0.13
    mesos-slave@5.service	1375b4c	launched	launched	6a9744aa.../10.105.0.21
    mesos-slave@6.service	1375b4c	launched	launched	015149c4.../10.105.0.33
    mesos-slave@7.service	1375b4c	launched	launched	0671b882.../10.105.0.29
    mesos-slave@8.service	1375b4c	launched	launched	766f4357.../10.105.0.25



mesos-slave@9.service	1375b4c	launched	launched	865a9248.../10.105.0.31
zookeeper1.service	89212c9	launched	launched	077dc9f0.../10.105.0.1
zookeeper2.service	b38ac4c	launched	launched	e19bc735.../10.105.0.3
zookeeper3.service	5e47bdf	launched	launched	4b46525d.../10.105.0.5
zookeeper4.service	c59a530	launched	launched	905865d6.../10.105.0.7
zookeeper5.service	47376b1	launched	launched	c25af7dd.../10.105.0.9
