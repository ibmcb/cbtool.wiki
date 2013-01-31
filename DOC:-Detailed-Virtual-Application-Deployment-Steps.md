![VApp Deployment Detailed](https://raw.github.com/ibmcb/cbtool/master/docs/figures/vapp_deployment_detailed.png)

Notes:
* Step 1 is optional. _Virtual Applications_ can be deployed explicitly by the experimenter (using either the CLI or GUI) or implicitly through one or more _VApp Submitters_. If the _Virtual Application_ is being explicitly deployed, then the timeline goes straight to Step 2 (i.e., the CBTOOL's API server directly starts a new _Virtual Application Deployer_ (python) daemon, instead of a _Virtual Application Submitter_ daemon.

* The AIDRS_TEMPLATES, AI_TEMPLATES, VM_DEFAULTS and VM_TEMPLATES are _configuration objects_, explained [here](https://github.com/ibmcb/cbtool/wiki/DOC:-Configuration-Objects).

* The behavior of the VM creation thread between steps 4 and 5 is controlled by the attribute "CHECK_BOOT_STARTED" on the _configuration object_ VM_DEFAULTS (default value is "poll_cloud"). Just add it to your "private" configuration file (by the default, CBTOOL looks for a file called ```(your username)_cloud_definitions.txt``` in ```~/cbtool/configs```) to change the behavior. The other option is "subscribe_on_starting" (the VM creation thread will subscribe to a channel and wait for the message "(my VM uuid) has started").

* The behavior of the VM creation thread between steps 5 and 6 is controlled by the attribute "CHECK_BOOT_ENDED" on the _configuration object_ VM_DEFAULTS (default value is "tcp_on_22"). Just add it to your "private" configuration file to change the behavior. Other options are "subscribe_on_booting" (the VM creation thread will subscribe to a channel, and will wait for the message "(my VM IP) is booted"), and "wait_for_x (the VM creation thread will just wait for x seconds and then consider the VM booted).

* Between steps 6 and 7, the VM creation thread uses rsync to send a copy of the most current CBTOOL code from the Orchestrator node to the VM (this ensures that VM is always executing the most current code). This step can be bypassed by setting the attribute "TRANSFER_FILES = $False" on the _configuration object_ VM_DEFAULTS (again, on your "private" configuration file).

* The script "cb_post_boot.sh", run by the VM creation thread between steps 7 and 8, basically configures the VM hosts file (so each VM can now about other VMs on the same VApp), sets up the ntp server (having the VMs and the Orchestration Node synchronized is very important for data collection) and starts the OS resource usage collection daemon (ganglia). This step can be bypassed by setting the attribute "RUN_GENERIC_SCRIPTS = $False" on the _configuration object_ VM_DEFAULTS (always on your "private" configuration file).

* The scripts run by the _Virtual Application Deployer_ daemon on each VM between steps 8 and 9 are application-specific. Their execution is what will effectively start the load generation on the _VApp_ (more information [here](https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Application-Deployment)). For debugging purposes, this execution can be bypassed by setting the attribute "RUN_APPLICATION_SCRIPTS = $FALSE" on the _configuration object_ AI_DEFAULTS (also on your "private" configuration file.).
 
* The mgt_* identifiers are used on the first plot on [auto generated plots](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Save-Monitoring-Data-on-the-Command-Line).