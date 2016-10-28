#### IMPORTANT: This is required only if you have to build your own "Workload VMs" from scratch. In case you have pre-built CB "Workload images", just import these on the Cloud and go straight to STEP 3.

### STEP 0 (On the VM being prepared)

* Boot least two VMs (instances) on your cloud (from the image id that will be used as the base for the creation of the CBTOOL image), and make sure that:

   1. Each VM gets a *unique* name assigned by the cloud, and this name is exactly the same that is returned by the command ```hostname``` on the VM. For instance, in OpenStack, the VM name displayed by the execution of the command ```nova show <instance id>``` on the CBTOOL Orchestration Node and by the execution of ```hostname``` on the VM should be the same. *** In other words, make sure that cloud-init works properly on your cloud ***.
   2. You have a user created there other than root (the default user for the tool is _cbuser_). At this point, CBTOOL uses a single username to connect to the VMs, requiring the same username to be created on all different base images that will be prepared (not entirely true, as you can see [here](https://github.com/ibmcb/cbtool/wiki/FAQ#q21)). Make sure that you can perform passwordless sudo with this username within the VM. For instance, ```sudo ls``` should return without any error (warnings such as "unable to resolve hostname" are ok - CBTOOL will automatically configure /etc/hosts later).
   3. You can perform passwordless ssh logins on the newly created VM from CBTOOL Orchestrator Node, with the private ssh key setup during the [cloud preparation] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-your-cloud-to-be-driven-by-CBTOOL). For instance, a command like ```ssh -i ~/cbtool/credentials/cbkey cbuser@<VM IP ADDRESS> ls``` should return with exit status 0.
   4. The VMs have at least 3 GB of root disk space.
   5. The VMs can establish connectivity to multiple Orchestrator [Stores](https://github.com/ibmcb/cbtool/wiki/DOC:-Detailed-Architecture), where [Objects](https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts-and-Objects), [Metrics](https://github.com/ibmcb/cbtool/wiki/DOC:-Metrics-Collection) and [Logs](https://github.com/ibmcb/cbtool/wiki/DOC:-Logging) are stored. By default, these are the following ports:

<table>
  <tr>
    <th>Direction</th>
    <th>Port (Default)</th>
    <th>Function</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>From Orchestrator to Instances</p></td>
    <td>22</td>
    <td></td>
    <td>Orchestrator needs to connect to the VM at least once in order to fully configure it.</td>
  </tr>
  <tr>
    <td>From instances to Orchestrator</p></td>
    <td>6379</td>
    <td>Object Store (Redis)</td>
    <td>Controlled by attribute "PORT" under [OBJECTSTORE]</td>
  </tr>
  <tr>
    <td>From instances to Orchestrator</p></td>
    <td>27017</td>
    <td>Metric Store (MongoDB)</td>
    <td>Controlled by attribute "PORT" under [METRICSTORE]</td>
  </tr>
  <tr>
    <td>From instances to Orchestrator</p></td>
    <td>5114</td>
    <td>Log Store (PRIVATE Rsyslog daemon)</td>
    <td>Controlled by attribute "PORT" under [LOGSTORE]</td>
  </tr>
  <tr>
    <td>From instances to NTP Server (controlled by attribute "TIMESERVER" in [MON_DEFAULTS]</p></td>
    <td>123</td>
    <td>NTP Server</td>
    <td>By default, it assumes a NTP server running on the Orchestrator</td>
  </tr>
  <tr>
    <td>From instances to Orchestrator</p></td>
    <td>873</td>
    <td>File Store (PRIVATE Rsync daemon)</td>
    <td>Controlled by attribute "PORT" under [FILESTORE]</td>
  </tr>
  <tr>
    <td>From instances to Orchestrator</p></td>
    <td>1194</td>
    <td>VPN Server (PRIVATE OpenVPN daemon)</td>
    <td>Controlled by attribute "SERVER_PORT" under [VPN]. Only active when START_SERVER=$True under [VPN]</td>
  </tr>
</table>

* **PLEASE DONT FORGET TO READ THE SECTION [CBTOOL and SSH KEYS](https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Machines#wiki-ssh).**

### STEP 1 Select one of the running VMs to be used as a base image for CBTOOL workloads :
**Important: If you installed the CBTOOL Orchestrator Node on a VM, you will need at least one additional image for to hold the binaries required by the multiple VM [roles](https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts-and-Objects#wiki-vapp) for each of the supported [_Virtual Applications_](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Virtual-Applications) . You cannot use the same image for both the Orchestrator Node and _Virtual Applications_. Evidently, you can use the Orchestrator Node image as the base for _Virtual Applications_ images**

* The procedure is very similar to the one used to install the code for the CBTOOL Orchestrator Node. The tool's code needs to be installed on each VM image that will be used by CBTOOL. As non-root (e.g., _cbuser_) clone the code repository on the VM with 
```git clone https://github.com/ibmcb/cbtool.git``` 

* After that, run the automated installer, but this time adding an additional parameter to indicate which _[Virtual Applications](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Virtual-Applications)_ (i.e., workloads) should this VM execute. For now, let's just configure this VM to run the "null workload", the simplest of the supported [Virtual Applications](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Virtual-Applications) with ```~/cbtool/install -r workload --wks nullworkload ```

* Cleanup the VM image before capturing ```~/cbtool/scripts/common/cb_prepare_for_capture.sh```. This script will perform, among other activities, a check on the connectivity between this VM and the Orchestration Node.

* Capture the VM. Give the captured image a name that we will use later on the specification of [one or more VM roles](https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Machines). For instance, we will use this image name to override the default image identifier for the role ```tinyvm``` and will use the same image identifier to define a new role ```mynewvmrole```.

### STEP 2 (Back to the CBTOOL's Orchestrator Node) - Edit your private configuration and execute some changes. 
1. Comment out the line ```STARTUP_CLOUD = MYSIMCLOUD``` (we don't want the simulated cloud "TESTCLOUD" to be automatically attached to the experiment whenever we run the CLI). Then remove the comments from the line ```STARTUP_CLOUD = MYOPENSTACK```

2. Alter the appropriate section corresponding to the cloud model that intend to use. For instance, to use CBTOOL with an OpenStack cloud, alter these configuration parameters (replace everything between <>, including the symbols):

***
    [USER-DEFINED : CLOUDOPTION_MYOPENSTACK]
    OSK_ACCESS = http://<address>:5000/v2.0/                   # Address of controlled node (where nova-api runs)
    OSK_CREDENTIALS =  <user>-<password>-<tenant>
    OSK_KEY_NAME = <key name>                                  # Create the key on OpenStack first
    OSK_SECURITY_GROUPS = default	                           # Make sure that this group exists first
    OSK_INITIAL_VMCS = RegionOne:sut                           # Change "RegionOne" accordingly
    OSK_LOGIN = cbuser                                         # The username that logins on the VMs

    [VM_TEMPLATES : OSK_CLOUDCONFIG]
    TINYVM = size:m1.small, imageid1:CAPTURED IMAGE NAME
    MYNEWVMROLE = size:m1.large, imageid1:CAPTURED IMAGE NAME

Confused by the fact we have the same image identifier for two different roles? Don't be, it will become more clear when describing [_Virtual Applications_](https://github.com/ibmcb/cbtool/wiki/DOC%3A-Virtual-Application-Deployment/).
***

### STEP 3 - Execute the CLI forcing a re-read of the configuration file ```cb --soft_reset``` (--hard_reset could also be used).

#### Before proceeding, make sure that your Orchestrator node can properly access the VMs. More details [here](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Run-the-CloudBench-orchestrator-outside-of-the-cloud-%28or-with-multiple-tenant-networks%29).

![First OpenStack cloud attach](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_openstack_cloud_attach.png)

### STEP 4 - Attach a VM and manually check if it was properly configured. For this, we will temporarily disable the automatic script execution on the VM, login and run it manually to make sure that there are no execution errors.

1. Disable the automated script execution (```cldalter vm_defaults run_generic_scripts=False```) and then Deploy a single VM to this cloud. For instance, ```vmattach mynewvmrole```.
![First OpenStack VM attach](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_openstack_vm_attach.png)

2. Login on the VM, using the utility ```cbssh``` (e.g., ```~/cbtool/cbssh vm_1```), and run ```cd ~; ~/cbtool/scripts/common/cb_post_boot.sh```. If this returns without any errors, then the image is ready to be used.
![First cb_post_boot execution](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_cb_post_boot_run.png)

If you see the "OK" at the end of the execution, then this image is ready to be used by CBTOOL. 
At this point, please go back to the tool's CLI and check if the VM is reporting management (i.e., provisioning, boot) and OS resource (through the Ganglia monitoring tool) metrics by issuing the command ```monlist VM```. 

![First OpenStack monlist VM](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/\first_openstack_monlist.png)

If the metrics ages are small and positive, then the VM and the Tool's Orchestrator node are synchronized through NTP. Any negative or big age (thousands of seconds) indicates that they are out of sync. It is very important for the booted VM and the tool's Orchestration node to be time-synchronized (through NTP), since it will be *very* important for the appropriate data collection later.

Before moving forward, you might want to [check the GUI](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Using-the-Graphical-Environment), using it to [monitor the state of an experiment](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Monitoring-with-the-Graphical-Environment). You also might want to [try to extract the (provisioning and VM Operating System) metrics collected so far](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Save-Monitoring-Data-on-the-Command-Line). Finally, you might be interested (in case you have "white-box" cloud) in setting up [Host OS usage metrics collection](https://github.com/ibmcb/cbtool/wiki/DOC:-Metrics-Collection#wiki-hostosmetrics)

#### NEXT STEP: Proceed to the section [Run simple experiments] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Run-simple-experiments)