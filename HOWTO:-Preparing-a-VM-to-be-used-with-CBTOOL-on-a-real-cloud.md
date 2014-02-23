### STEP 0 (On the VM being prepared)

* Boot least two VMs (instances) on your cloud (from the image id that will be used as the base for the creation of the CBTOOL image), and make sure that:

   1. Each VM gets a *unique* name assigned by the cloud, and this name is exactly the same that is returned by the command ```hostname``` on the VM. For instance, in OpenStack, the VM name displayed by the execution of the command ```nova show <instance id>``` on the CBTOOL Orchestration Node and by the execution of ```hostname``` on the VM should be the same.
   2. You have a user created there other than root (the default user for the tool is _cbuser_). At this point, CBTOOL uses a single username to connect to the VMs, requiring the same username to be created on all different base images that will be prepared.
   3. You can perform passwordless ssh logins on the newly created VM from CBTOOL Orchestrator Node, with the private ssh key setup during the [cloud preparation] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-your-cloud-to-be-driven-by-CBTOOL). For instance, the a command like ```ssh -i ~/cbtool/credentials/cbkey cbuser@<VM IP ADDRESS> ls``` should return with exit status 0.
   4. The VMs can access the _Object Store_, _Log Store_ and _Metric Store_ (normally running on the CBTOOL Orchestrator Node). The actual port numbers used by each store are printed out at the beginning of the execution of the CLI. Being CBONIP the IP of the CBTOOL Orchestration Node, and OSP, LSP and MSP the ports of the three stores, execute (on the VM obviously), execute ```export CBONIP=<IP ADDRESS HERE>; export OSP=6379; export LSP=5114; export MSP=27017``` 
```nc -z $CBONIP $OSP && nc -z -u $CBONIP $LSP && nc -z $CBONIP MSP; echo $? ```

* **OPTIONAL, just for Clouds that do not support SSH key injection (e.g., IBM older SCP versions)**. Create a SSH key for the selected user (e.g., ssh-keygen -t rsa as the selected user), add the public part for the file ~/.ssh/authorized_keys (don't forget to chmod 600 ~/.ssh/authorized_keys) and copy (e.g., scp) both the private and public part from the VM to the CBTOOL's Orchestrator Node, on ```~/cbtool/credentials``` directory.

### STEP 2 Select one of the running VMs to be used as a base image for CBTOOL workloads :
**Important: If you installed the CBTOOL Orchestrator Node on a VM, you will need ate least one additional image for to hold the binaries required by the multiple VM [roles](https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts-and-Objects#wiki-vapp) for each of the supported [_Virtual Applications_](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Virtual-Applications) . You cannot use the same image for both the Orchestrator Node and _Virtual Applications_. Evidently, you can use the Orchestrator Node image as the base for _Virtual Applications_ images**

* The procedure is very similar to the one used to install the code for the CBTOOL Orchestrator Node. The tool's code needs to be installed on each VM image that will be used by CBTOOL. As non-root (e.g., _cbuser_) clone the code repository on the VM with 
```git clone https://github.com/ibmcb/cbtool.git``` 

* After that, run the automated installer, but this time adding an additional parameter to indicate which _[Virtual Applications](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Virtual-Applications)_ (i.e., workloads) should this VM execute. For now, let's just configure this VM to run the "null workload", the simplest of the supported [Virtual Applications](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Virtual-Applications) with ```~/cbtool/install --wks nullworkload ```

* To test the installation, start (just this once) the Orchestration Node processes on this VM, with ```~/cbtool/cb --hard_reset exit && echo $? ```

* Cleanup the VM image before capturing ```~/cbtool/scripts/common/cb_cleanup.sh ```

* Capture the VM. Name the capture image after the VM role. For instance, mynewvmrole.

### STEP 1 (Back to the CBTOOL's Orchestrator Node) - Edit your private configuration and execute some changes. 
1. Comment out the line ```STARTUP_CLOUD = MYSIMCLOUD``` (we don't want the simulated cloud "TESTCLOUD" to be automatically attached to the experiment whenever we run the CLI). Then remove the comments from the line ```STARTUP_CLOUD = MYOPENSTACK```

2. Alter the appropriate section corresponding to the cloud model that intend to use. For instance, to use CBTOOL with an OpenStack cloud, alter these configuration parameters:

```# OpenStack (OSK) requires the following parameters (replace everything between <>, including the symbols)```

```[USER-DEFINED : CLOUDOPTION_MYOPENSTACK]```

```OSK_ACCESS = http://<address>:5000/v2.0/                   # Address of controlled node (where nova-api runs)```

```OSK_CREDENTIALS =  <user>-<password>-<tenant>```

```OSK_KEY_NAME = <key name>                                  # Create the key on OpenStack first```

```OSK_SECURITY_GROUPS = default	                           # Make sure that this group exists first```

```OSK_INITIAL_VMCS = RegionOne:sut                           # Change "RegionOne" accordingly```

```OSK_SSH_KEY_NAME = priv_key_filename                       # Name of the private key used to login on the VMs```

```OSK_LOGIN = cbuser                                         # The username that logins on the VMs```

```[VM_TEMPLATES : OSK_CLOUDCONFIG]```

```MYNEWVMROLE = size:m1.large, imageid1:mynewvmrole```

### STEP 2 - Execute the CLI forcing a re-read of the configuration file ```cb --soft_reset``` (--hard_reset could also be used).

![First OpenStack cloud attach](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_openstack_cloud_attach.png)

### STEP 3 - Attach a VM and manually check if it was properly configured. For this, we will temporarily disable the automatic script execution on the VM, login and run it manually to make sure that there are no execution errors.

1. Disable the automated script execution (```cldalter vm_defaults run_generic_scripts=False```) and then Deploy a single VM to this cloud.
![First OpenStack VM attach](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_openstack_vm_attach.png)

2. Login on the VM, and run ```cd ~; ~/cbtool/scripts/common/cb_post_boot.sh```. If this returns without any errors, then the image is ready to be used.
cf
![First cb_post_boot execution](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_cb_post_boot_run.png)

If you see the "OK" at the end of the execution, then this image is ready to be used by CBTOOL. 
At this point, please go back to the tool's CLI and check if the VM is reporting management (i.e., provisioning, boot) and OS resource (through the Ganglia monitoring tool) metrics by issuing the command ```monlist VM```. 

![First OpenStack monlist VM](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/\first_openstack_monlist.png)

If the metrics ages are small and positive, then the VM and the Tool's Orchestrator node are synchronized through NTP. Any negative or big age (thousands of seconds) indicates that they are out of sync. It is very important for the booted VM and the tool's Orchestration node to be time-synchronized (through NTP), since it will be *very* important for the appropriate data collection later.

**Important: Before capturing the VM, please perform a cleanup on the image**

```sudo pkill -9 -f gmond; sudo pkill -9 -f gmetad; sudo pkill -9 -f rsyslog; sudo pkill -9 -f ntp```
```rm ~/cb_* ; rm ~/redis*; rm ~/barrier.py; rm scp2_python_proxy.rb; rm ~/rsyslog.conf```
```rm ~/scp_python_proxy.sh; rm ~/monitor-core; rm ~/util; rm ~/standalone.sh```
```rm ~/ai_mapping_file.txt; rm ~/gmetad-vms.conf; rm ~/gmond-vms.conf; rm ~/ntp.conf; rm ~/rsyslog.pid; rm -rf ~/logs```

After you prepared the image (the ```configure``` command has to be run without any problems), import or capture your image on the cloud.