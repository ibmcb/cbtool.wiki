## Use

***

**UQ1**: <a name="uq1"/>What is the difference between ```--soft_reset``` and ```--hard_reset```?

UA1: "Soft Reset" kill all running CBTOOL daemons (list of daemons [here](https://github.com/ibmcb/cbtool/wiki/DOC:-Detailed-Architecture)) and cleans up the _Object Store_. "Hard Reset" goes beyond that by also removing any old log files from the _Log Store_, and removes all the collected performance data from the _Metric Store_. The cleanup of the _Metric Store_ is kind of a big deal. **If you didn't extract all values from the _Metric Store_ to comma-separated value files using the command ```monextract```, you will lose experiment data permanently.**

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ2**: <a name="uq2"/>I see that CBTOOL has a GUI. Where can I learn more?

UA2: Basic information on how [administrating the tool with the Graphical Environment](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Using-the-Graphical-Environment). You can [monitor the statistics collected by CBTOOL on the dashboard tab](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Monitoring-with-the-Graphical-Environment). The latter can be [customized](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Customize-Dashboard-Monitoring-in-the-Graphical-Environment).

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ3**: <a name="uq3"/>Do you have any utilities for automatic data plot generation?

UA3: Yes, we do have a set of [R plotting functions](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Save-Monitoring-Data-on-the-Command-Line), which will produce graphs from data extracted from the _Metrics Stores_ on to CSVs.

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)


***

**UQ4**: <a name="uq4"/>I just want the instantiate VMs, but don't want them to run any application. I just want to see the cloud's provisioning performance with "zero application load". Can I do that with CBTOOL?

UA4: Yes. Just deploy one or more instances of the _Virtual Application_ (VApp) called _NullWorkload_. On the CLI, type ```aiattach nullworkload```

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ5**: <a name="uq5"/> How can I quickly check the number of VMs failed/deployed?

UA5: Just use the ```stats``` command, and look for the counters under the "------------------ EXPERIMENT-WIDE COUNTERS ------------------" section.

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ6**: <a name="uq6"/> I have a VM image that was configured to run a certain application with a username different than the username that is indicated on the VM role template. Is there a way for me to specify a per-_Virtual Application_-type login for each VM "role"?

UA6: This can be accomplished in three ways:

1) Just re-define the VM role attributes directly on your private [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2), on the "VM_TEMPLATES" _Configuration (Global) Object_, just as described [here](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq3)
 
Example:
```
[VM_TEMPLATES : OSK_CLOUDCONFIG]
CASSANDRA = size:m1.medium, imageid1:cb_speccloud_cassandra_2111, login:cbuser
SEED = size:m1.medium, imageid1:cb_speccloud_cassandra_2111, login:cbuser
```

2) Just use the ```typealter``` command to specify a different login for each VM "role" on your _Virtual Application_. Also described in further detail [here](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq3) 

For instance, suppose that the VM with role "db2" has to be accessed using the user "db2user", while the other VM "roles" ("client_daytrader", "was") on the _Virtual Application_ "ibm_daytrader" can be accessed by the user "causer". By issuing the command ```typealter ibm_daytrader db2_login db2user```, CBTOOL will make sure that db2 VMs will always be contacted using this particular user.  

3) Finally, the specific parameters can be [dynamically overridden](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq4) during a _VApp_ deployment. For instance, the command ```aiattach ibm_daytrader default default none none none db2_login=db2user,was_login=appuser``` will override whatever is defined on the [here](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq3) or what was defined through the ```typealter``` command.

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ7**: <a name="uq7"/> Can I extract collected performance data directly from the _Metric Store_?

UA7: Yes. Take a look at this [how to](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Extract-performance-data-directly-from-the-Metric-Store)

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ8**: <a name="uq8"/> How can I experiment with VM image capture on a cloud?

UA8: Assuming that your cloud supports the "capture" operation from within CBTOOL - the support is clearly specified in the [supported clouds list](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Clouds) - individual _Virtual Machines_ (i.e. VMs that do not belong to any _VApp_) can be captured with the command ```vmcapture VM_NAME```, while _Virtual Applications_ can be captured with the command ```aicapture AI_NAME```. Please note that in the case of the _Virtual Applications_, CBTOOL will capture only one of the VMs that are part of the _VApp_, just destroying all others in the process.

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ9**: <a name="uq9"/> I know that CBTOOL keeps polling the cloud in order to determine when VMs become "active" (i.e., the instance started the booting process). How can I control the polling frequency?

UA9: Both the number of polling attempts (for each VM creation) and the interval between attempts are controlled by the ```UPDATE_FREQUENCY``` and ```UPDATE_ATTEMPTS``` attributes on the [configuration object](https://github.com/ibmcb/cbtool/wiki/DOC:-Configuration-Objects) _VM_DEFAULTS_. If you want to change these, just add the following entry to your [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2): 

```
[VM_DEFAULTS]
UPDATE_FREQUENCY = SECONDS BETWEEN STATUS REQUESTS FROM THE CLOUD
UPDATE_ATTEMPTS = NUMBER OF TIMES STATUS REQUESTS ARE MADE BEFORE DECLARING THAT VM FAILED TO START
```

Please note that a similar attribute pair exists for other configuration objects, such as _AI_DEFAULTS_ (e.g., how many time should an application start script attempted to be executed before declaring a _Virtual Application_ deployment as failed) and _AIDRS_DEFAULTS_ (e.g., what is the interval between checks if a given _Virtual Application_ already past its lifetime). The **default** value for all parameter pairs on each configuration object is taken for _MAIN_UPDATE_FREQUENCY_ and _MAIN_UPDATE_ATTEMPTS_, specified in the USER-DEFINED section of your [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2).

**IMPORTANT** : keep in mind that this parameter can be changed in any of the 3 ways discussed [here](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq3) and [here](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq4) (i.e., by changing the [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2), by issuing the CLI/API ```cldalter vm_defaults <parameter> <value>``` or by dynamically overriding the parameters during an ```vmattach``` or ```aiattach``` CLI/API call).

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ10**: <a name="uq10"/> How can I control the operation (e.g., vmattach) parallelism in CBTOOL?

UA10: In CBTOOL specific operations, executed over specific objects, can be configured with different degrees of parallelism. For instance, to set the parallelism for operations against _Virtual Application_ instances, the following parameters can be set in your [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2) (here the default values for a generic cloud are shown)
...
```
[AI_DEFAULTS]
ATTACH_PARALLELISM = 1
DETACH_PARALLELISM = 20
EXECUTE_PARALLELISM = 6
RUNSTATE_PARALLELISM = 5
```
...

IMPORTANT: These same parameters are used by CBTOOL during the execution of the "clddetach" operation.

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)

***

**UQ11**: <a name="uq11"/> How can I debug vmattach errors in the post-instance start phase?

UA11: [Debug instructions](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Debug-initial-setup)

***

**UQ12**: <a name="uq12"/> How can I debug vmattach errors in the post-instance start phase?

UA12: The `cbtool/cb` executable allows multiple (CBTOOL CLI) commands to be passed as a command line parameter.   For instance `./cbtool/cb -f vmlist,ailist` will instruct CBTOOL to perform a [soft reset](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq1), start, execute - on the CBTOOL CLI - the commands `vmlist` and `ailist`, exit immediately, and continue running in the background.

***

**UQ13**: <a name="uq13"/> How can I force CBTOOL to run in walkthrough mode in background mode?

UA13: The `walkthrough mode` is automatically activated whenever CBTOOL is executed against a cloud without any of the images configured in the section `[VM_TEMPLATES : <CLOUD_MODEL>_CLOUDCONFIG]`, specified either in the `templates/_<CLOUD_MODEL>.txt` or on your [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2), present. The walkthrough ends with at least ONE image (`tinyvm`, used by the workload `nullworkload`) created and captured on the Cloud's image management system. If a user wants to re-activate the walkthrough afterwards, please add the following section to your [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2):

```
[VMC_DEFAULTS]
FORCE_WALKTHROUGH = $True
```

If the user does not complete the walkthrough (i.e., the `tinyvm` image is not saved on the Cloud's image management system), simply restarting CBTOOL with a [soft reset](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq1) will cause it to enter in `walkthrough mode` again.

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#uq)
