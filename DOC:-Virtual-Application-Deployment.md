* **_Virtual Application_** (VApp) deployments are carried out by "Virtual Application Daemons", spawned by the CBTOOL API server. More details can be found [here](https://github.com/ibmcb/cbtool/wiki/DOC:-Detailed-Virtual-Application-Deployment-Steps).

* CBTOOL decides which VMs to create, based on a **_Virtual Application template_** ( _Configuration Object_ [AI_TEMPLATE]), and instructs the cloud to carry out the creation. The list of template attributes can be inspected with the command ```typeshow (vapp type)```.

* ![example typeshow](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/typeshow.png)

* **_Virtual Application templates_** are defined by supplying at least nine key attributes on a “template” file (more optional attributes can be added).

1. A list of VM ```roles``` within the VApp, including the number of VMs per ```role```. The list of role attributes can be inspected with the command ```roleshow (vm role)```.
![example roleshow](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/roleshow.png).

2. Identification of the VM ```role``` running the load generating process used by the actual benchmark the VApp is associated to.
3. Identification of the VM ```role``` running the _Load Manager_.
4. Identification of the VM ```role``` running the _Metrics Collector_.
5. A list of scripts to be run at the VApp’s deployment.
6. A list of scripts to be run at the beginning of each new _Load Duration_ period (with a new _Load Level_).
7. The name of the script to be run to start the load generating process.
8. A random distribution for the _Load Level_. Possible distributions (in addition to fixed values, evidently) are: "exponential" (e.g., exponentialI50IXI10I1000), "uniform" (e.g., uniformIXIXI100I200), "gamma" (e.g.,gammaI50I20I10I1000) and "normal" (e.g., normalI50I20I10I1000).
9. A random distribution for the _Load Duration_. Same as above.

* After the VMs are booted, CBTOOL logins on each VM through SSH, configures the applications and starts a _Load Manager_ daemon in one of the VMs (one of the VMs in a VApp is designated to be the "Load Manager" for the whole VApp). At this point, _management metrics_ (e.g., image creation time, boot time) are collected directly from the cloud management platform.

![Vapp Deployment](https://raw.github.com/ibmcb/cbtool/master/docs/figures/vapp_deployment.png)

* During the whole VApp lifecycle, application (e.g. latency, throughput) performance and OS resource usage (e.g., CPU and Memory usage, disk throughput, network bandwidth) - grouped under the moniker _runtime metrics_ - are collected and stored. If the cloud allows direct access to the hosts, their OS resource usage metrics are also collected.

![Vapp Execution](https://raw.github.com/ibmcb/cbtool/master/docs/figures/vapp_execution.png)

* A VApp can be removed automatically or explicitly.