### Purpose

To support DSRA docker deployments, a docker registry has been 
[deployed](https://docs.docker.com/registry/deploying/)
on the DSRA Master server (10.105.255.250)

### Installation

* Since we're running Ubuntu Trusty 14.04, there are no pre-instalation requierments.
* Created a docker group for installation purposes and to link to user accounts to simplify usage.

````
groupadd docker
usermod -aG docker [username]
````

### Download and Install Docker

Followed docker.com [directions](https://docs.docker.com/installation/ubuntulinux/).

````
sudo apt-get install curl
curl -sSL https://get.docker.com/ | sh
````

### Confirm Docker Installation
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

### Start-Up Service

Since we are using Ubuntu 14.04, docker registers itselfs as a recurring service at start-up.


### Configuration Files and Data Storage

The configuration files and data storage will be placed under /opt/registry:

/auth - contains encrypted user authentication user name and paswords
/certs - contain the public and private keys 
/data - docker image storage location 

### Generating Security Certificates

We are securing the DSRA docker registry using self-signed certificates. It will
require some configuration on the client side to use it.

Here is the process used to create them:

![Self-Signed Cert Process](images/docker-registry-self-signed-certs.png)

#### Installing the Security Certificates

The domain.crt file needs to be registred on the docker sever and with any clients wishing to interact with the docker registry.

On the host side, the file must regsitryed with docker. Copy the cert to /etc/docker/certs.d/hub.dsra.local:5000/ca.crt.

Also the cert must be installed on the host

`````
sudo cp domain.crt /etc/ssl/certs
sudo cp domain.key /etc/ssl/private
````

Restart docker

#### Client Side

On the client side, the file must be copid to /etc/hosts/cert.d/hub.dsra.local:5000/ca.crt. Resart docker.

Restart docker

### Configuring Registry Username and Passwords

We use basic authentication to secure the docker registry. The password file is stored in /var/opt/docker/auth.
We create a password file with one entry for the user "mparker", with password "XXXXXX".

````
docker run --entrypoint htpasswd registry:2.1.1 -Bbn mparker [PASSWORD] >> auth/htpasswd

mparker@master:/var/opt/docker/auth$ docker run --entrypoint htpasswd registry:2.1.1 -Bbn mparker XXXXXX > htpasswd

Unable to find image 'registry:2.1.1' locally
2: Pulling from library/registry
6071b4945dcf: Pulling fs layer
5bff21ba5409: Pulling fs layer
e5855facec0b: Pulling fs layer
8251da35e7a7: Pulling fs layer
2d449bb18c75: Pulling fs layer
a5f051f1f664: Pulling fs layer
db95df628950: Pulling fs layer
4f780ec6d926: Pulling fs layer
8703b7c675b1: Pulling fs layer
97cf055388e0: Pulling fs layer
2f1ef7702586: Pulling fs layer
2f1ef7702586: Pulling fs layer
2f1ef7702586: Layer already being pulled by another client. Waiting.
97cf055388e0: Verifying Checksum
97cf055388e0: Download complete
2f1ef7702586: Verifying Checksum
2f1ef7702586: Download complete
8703b7c675b1: Verifying Checksum
8703b7c675b1: Download complete
8251da35e7a7: Verifying Checksum
8251da35e7a7: Download complete
4f780ec6d926: Verifying Checksum
4f780ec6d926: Download complete
db95df628950: Verifying Checksum
db95df628950: Download complete
e5855facec0b: Verifying Checksum
e5855facec0b: Download complete
5bff21ba5409: Verifying Checksum
5bff21ba5409: Download complete
2d449bb18c75: Verifying Checksum
2d449bb18c75: Download complete
a5f051f1f664: Verifying Checksum
a5f051f1f664: Download complete
6071b4945dcf: Verifying Checksum
6071b4945dcf: Download complete
6071b4945dcf: Pull complete
5bff21ba5409: Pull complete
e5855facec0b: Pull complete
8251da35e7a7: Pull complete
2d449bb18c75: Pull complete
a5f051f1f664: Pull complete
db95df628950: Pull complete
4f780ec6d926: Pull complete
8703b7c675b1: Pull complete
97cf055388e0: Pull complete
2f1ef7702586: Download complete
2f1ef7702586: Pull complete
2f1ef7702586: Already exists
library/registry:2: The image you are pulling has been verified. Important: image verification is a tech preview feature and should not be relied on to provide security.
Digest: sha256:51303fea21187466ee786ee6291fc15967ff9a24c9943154a64a82a63ddf3594
Status: Downloaded newer image for registry:2

````
### Registry Configuration File

````
version: 0.1
log:
  level: debug

storage:
  filesystem:
    rootdirectory: /data

http:
   addr: 10.105.255.249:5000
   net: tcp
   secret: askdravherqp305u235lkadjfalsdjkfsasdfasdf  
   tls:
      certificate: /certs/domain.crt
      key: /certs/domain.key
   debug:
     addr: 10.105.255.249:5001

auth:
   htpasswd:
      realm: basic-realm
      path: /auth/htpasswd
````

### Starting the Docker Registry

Start the docker registry using the following command from the /var/opt/docker directory:

````
docker run -d -t -i --net=host --name registry 
   -v /opt/registry/registry_config.yml:/etc/docker/registry/config.yml 
   -v /opt/registry/auth:/auth 
   -v /opt/registry/certs:/certs 
   -v /opt/registry:/var/lib/docker 
   registry:2.1.1
````

### References

1. Running Secured Docker Registry 2.0. April 28, 2015. [http://container-solutions.com/running-secured-docker-registry-2-0/](http://container-solutions.com/running-secured-docker-registry-2-0/).
2. Deploying a Registry Server. [https://docs.docker.com/registry/deploying/](https://docs.docker.com/registry/deploying/).
