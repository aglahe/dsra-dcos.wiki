### Mesos Framework

Another tools available to users is the Mesos Web UI. Once a user is logged into the VPN, typing 
```
mesos/
```
in the browser address bar, DNS will redirect you to the interface. From here, you can see a list of active framework tasks and system resources available across the cluster. Any failures will be listed in the lower-right hand table, and provide the user with the ability to inspect the sandbox of any task. The sandbox provides access to each tasks standard io (error and out), allowing the user to diagnose why a task may have failed.