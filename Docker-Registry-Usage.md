A private docker registry was established to store docker images for deployment onto the Mesos 
using Marathon on the internal network. This registry is also available to performers.

### Credentials

Prior to using the registry, a user account needs to be created for you on the registry server.
Please contact the DSRA administrators to setup an account.

### Certificate Installation

The registry's cert must be installed where docker can access it. The [CA file](docker-registry.crt) must be 
stored client side at the following location, /etc/docker/cert.d/hub.dsra.local:5000/ca.crt.

### Registry Login

To test your registry credentials, you should be able to log into the server

````
docker login hub.dsra.login:5000

username: XXXXXXX
password: XXXXX
email: [blank]
````

The server should respond with a successful login attempt.




