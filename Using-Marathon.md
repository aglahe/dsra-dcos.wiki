Marathon is used  to deploy long running process
Once connected to the cluster through the DSRA VPN, Marathon is accessible through the browser using by typing 

```
marathon/
```
in the browser address bar (see Figure 1). DNS will redirect your browser to the Marathon interface.

![Figure 1](./marathon/marathon0.png)
<center>Figure1</center>

The Marathon interface should be displayed and detail any applications it currently manages (see Figure 2).

![Figure 2](./marathon/marathon1.png)

The web interface provides a simple mechanism to deploy docker applications or run simple commands across the entire cluster. For more advanced deployments, Marathon provides a ![REST API](https://mesosphere.github.io/marathon/docs/rest-api.html) that performers can use to interact with the system by making web service calls with complex JSON payloads.
  
### Deployment Dialog
  
Marathon provides an interface to deploy long-running applications as docker containers on Mesos slaves or run commands across all machines in the cluster. Users specify the id, number of CPUs, megabytes of memory to consume, disk space, docker image, etc. Currently, there is basically no limit (except the limits of the machine) as to how large you can make it. Future deployments will enable security, limiting access to a user's own set of deployments.                                                                                         

![Figure 3](./marathon/marathon-new-application.png)

### Example - Deploy a Python Web Server from a Docker Image

To deploy a basic Python web server in Marathon, press the "New App" button, and modify the deployment dialog with parameters to mirror the following instance:

![Figure 4](./marathon/marathon-deploy-python-application.png)

At any time, you can reference the screen with the deployment configuration. The instance can be stopped, updated and restarted through the Marathon interface. Another nice feature Marathon provides is the ability to track deployment configuration versions.

![Figure 5](./marathon/marathon-deployed-python-confguration.png)

If problems occur during the deployment, the Debug tab can be consulted for any errors.

![Figure 6](./marathon/marathon-deployed-pyton-debug.png)

The figure below shows 3 services deployed and running. Two utilizing docker images.

![Figure 7](./marathon/marathon-deployed-python-application.png)



