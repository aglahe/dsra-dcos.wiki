## Mesos ##
_Setting the stage:_

Our bare metal have large disks that the cloud-configs mount as large btrfs filesystems under the /var/lib/docker/volumes DIR. For our mesos-slave Docker images, we have volume /tmp/mesos so that when the mesas-salve container runs, it _work_dir_ gets put on the big drives because we have the /var/lib/docker/volumes mounted as the /dev/sdb device directly...so, to the Mesos cluster it looks as though those big drives can be used for Frameworks (which is what we want).

Now here's the rub; since we run the mesos-slaves inside a docker container we need expose the CoreOS docker runtime to the mesos-slave in order to support docker containers running as tasks from Marathon.  The sandbox will be mounted inside those docker containers (/mnt/mesos/sandbox).  But, since we do use the CoreOS docker runtime "inside" the mesos-slave container, it wants a host bind mount point for the sandbox.  We needed to figure out a way to have a -v /sandbox:/mnt/mesos/sandbox but still allow the use of the large drives, which are currently mounted to the /var/lib/docker/volumes DIR.  _Enter btrfs sub-volumes_.

Using sub-volumes we can make a sub-volume under the /var/lib/docker/volumes DIR, called _sandbox_, then mount that to the /sandbox and that allows it too be still used on the large disks for those big jobs.
```
sudo mkdir -p /mesos/sandbox
sudo btrfs subvolume create /var/lib/docker/volumes/sandbox
sudo mount -o subvol=sandbox /dev/sdb /mesos/sandbox 
```