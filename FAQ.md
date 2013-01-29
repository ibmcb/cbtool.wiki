**Q1**: What do I need to start using CBTOOL?

A1: Three things. a) Access to an IaaS (public or private) cloud (see the list of clouds supported [here] (https://github.com/ibmcb/cbtool/wiki/DOC:-Architecture-(Layers)). b) One or more images that are prepared to be used with CBTOOL (see how to do it [here] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud). c) A VM or HOST (with network access to the cloud), were CBTOOL can be installed (see how to do it [here] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Initial-Installation).

**Q2**: I see that CBTOOL can run a variety of different benchmarks/workloads. Will CBTOOL install these applications (e.g., Hadoop, MySQL, DB2, WebSphere) on the VMs automatically for me?

A2: No. CBTOOL assumes that the application binaries are already installed on the image. It will configure and start the applications automatically (as explained [here] (https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Application-Deployment)) but you will have to perform the initial install.

**Q3**: What are the differences between a _Virtual Application_ (VApp) and a _Virtual Application Submmiter_ (VAppS)?

A3: You can deploy multiple instances of _Virtual Application_ (VApps) in "immediate" mode by typing the command ```aiattach (vapp type)``` on CBTOOL's CLI. It is useful if you want to deploy a fixed number _Virtual Applications_ and then collect data on the VApp's application performance. A VApp deployed explicitly will run until you remove it. _Virtual Application Submmiters_ (VAppS), on other side, keep deploying _Virtual Applications_, running it for a specified time, and then removing it. Please take a look at the [CBTOOL Key Concepts] (https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts)

**Q4**: I just want the instantiate VMs, but don't want them to run any application. I just want to see the cloud's provisioning performance with "zero application load". Can I do that with CBTOOL?

A4: Yes. Just deploy one or more instances of the _Virtual Application_ (VApp) called _NullWorkload_. On the CLI, type ```aiattach nullworkload````

**Q5**: I know that the _Virtual Application Submitters_ can continuously deploy _Virtual Applications_ with a certain arrival rate. What I want is to deploy a bunch of _Virtual Applications_ **at once** (i.e., "bulk arrival"). Can I do that with CBTOOL?

A5: Yes. On the CLI, just type ```aiattach (vapp type) async=N``` (where N is the number of Virtual Applications)

**Q6**: I have an external Redis/MongoDB node (or set of nodes) that I would like to use as _Object Store_/_Metric Store_ for CBTOOL. Which configurations do I need to change to "point" CBTOOL to these?

A6: Assuming that the tools server are reachable through IP address "ABC", add the following line to your "private" configuration file (more information on private configuration files can be found here): 

...

[OBJECTSTORE]

HOST = ABC

USAGE = shared

...

[METRICSTORE]

HOST = 172.16.0.254

USAGE = shared

....

Please note the "shared" attribute means that CBTOOL will stop controlling the store's state (i.e., it will stop trying to automatically start it every time the CLI is run). Also keep in mind that it is important for the network latency between the "Orchestration" node, this external node that houses the _Object Store_/_Metric Store_ and the instantiated VMs might play an important role, specially when performance data is being collected at a high frequency.