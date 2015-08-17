To support DSRA docker deployments, a docker registry has been 
[deployed](https://docs.docker.com/registry/deploying/)
on the DSRA Master server (10.105.255.250)

## Installation

* Since we're running Ubuntu Trusty 14.04, there are no pre-instalation requierments.
* Created a docker group for installation purposes and to link to user accounts to simplify usage.

````
groupadd docker
usermod -aG docker [username]
````

## Download and install docker

Followed docker.com [directions](https://docs.docker.com/installation/ubuntulinux/).

````
sudo apt-get install curl
curl -sSL https://get.docker.com/ | sh
````
## Confirm docker installation
````

sudo docker run hello-world

````
mparker@master:~$ sudo docker run hello-world

Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
535020c3e8ad: Pull complete 
af340544ed62: Already exists 
library/hello-world:latest: The image you are pulling has been verified. Important: image verification is a tech preview feature and should not be relied on to provide security.
Digest: sha256:d5fbd996e6562438f7ea5389d7da867fe58e04d581810e230df4cc073271ea52
Status: Downloaded newer image for hello-world:latest

Hello from Docker.
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker Hub account:
 https://hub.docker.com

For more examples and ideas, visit:
 https://docs.docker.com/userguide/

````

## Start-Up Service

Since we are using Ubuntu 14.04, docker registers itselfs as a recurring service at start-up.


## Image Storage

Docker images will be stored at /opt/docker/registry and the security certs will be
located at /opt/docker/certs

## Creating Security Certificates

While you can allow users to submit docker imagese to an unsecure registry, it requires
too much aditional configuration on the client side to be useful. We are securing the 
DSRA docker registry using self-signed certificates. Here is the process to create them.

![Self-Signed Cert Process][images/docker-registry-self-signed-certs.png]







