A private docker registry was established to store docker images for deployment onto the Mesos 
using Marathon on the internal network. This registry is also available to performers.

### Credentials

Prior to using the registry, performers will need a user account to log into the registry server.
Please contact DSRA administrators to setup your account.

### Certificate Installation

The registry's cert must be installed where docker can access it. The [CA file](./admin/docker-registry.crt) must be stored client side at the following location 
```
/etc/docker/certs.d/hub.dsra.local:5000/ca.crt. 
```
Run the following commands to update your system.
````
mkdir -p /etc/docker/certs.d/hub.dsra.local:5000
sudo wget https://github.com/aglahe/dsra-dcos/wiki/admin/docker-registry.crt -O /etc/docker/certs.d/hub.dsra.local:5000/ca.crt
````
If you are using the DSRA client, the certificate has been pre-installed on the system. If you install the cert yourself, the Docker client will need to be restarted for the changes to take effect

### Registry Login

To test your registry credentials, you should be able to log into the server

````
docker login hub.dsra.login:5000

username: XXXXXXX
password: XXXXX
email: [blank]
````

The server should respond with a successful login attempt.

### Search Registry

Docker 2 Registry supports a search service. Currently, this is not available and being addressed by system administrators.

### Building and Tagging Images

Images are created using a Dockerfile, which contains a series of [[docker specific commands|https://docs.docker.com/reference/builder/]] to build the image. A primary feature of Docker allows the builder to extend existing images found in public registries, like [[DockerHub|https://hub.docker.com]]. Once a file has been customized, the builder can run the following command to build the image detailed in a Dockerfile in the current directory and tag the image for storage in the private registry.

````
    docker build -t hub.dsra.local:5000/[tag name][:version] .
````

Once compiled, the builder can see the image stored in the local registry by running the following command:

````
   docker images
````
This will show the image names with their associated identification numbers plus some other information.

### Storing Docker Images in the Private Registry

Once the image has been tagged, the image can be pushed to the registry.

```
  docker push hub.dsra.local:5000/[tag name][:version]
```

### Deploying Docker Images on Marathon

Once the images are stored in private registry, they can be deployed to the system using Marathon. Please see the [[Marathon|https://github.com/aglahe/dsra-dcos/wiki/Using-Marathon]] guide for an example.

### Logging Out

If for some reason you are having trouble access other repositories, please ensure you logged out of the private registry.

```
docker logout
``` 