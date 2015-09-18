Following the docs on https://coreos.com/os/docs/latest/booting-on-vagrant.html
```
git clone https://github.com/coreos/coreos-vagrant.git
cd coreos-vagrant
```
We use the "alpha" update channel, which is the current default Vagrant uses, but we need more instances.
 1. Save the user-data.sample -> user-data
 2. Save the config.rb.sample -> config.rb.  
 3. In the config.rb, change from 1->3:
```
$num_instances = 3
```

We also then want to make sure that the /etc/hosts file is updated...so we are going to brute force our way.  We need to add the code below, right after the line, 
```
config.vm.network :private_network, ip: ip
```
 which is at approximately line 124 in the Vagrant file.  Add the following code below to help update the Hosts file on each VM.
```      
#  Update hosts file
(1..$num_instances).each do|v|
  config.vm.provision "shell" do |s|
    s.inline = "echo $1 $2 >> /etc/hosts"
    s.args = ["172.17.8.#{v+100}", "%s-%02d" % [$instance_name_prefix, v]]
  end
end
```

Then connect to the vagrant guest via, where the X is 1,2 or 3:
```
vagrant ssh core-0X
```
