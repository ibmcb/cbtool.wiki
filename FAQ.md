**Q1**: What do I need to start using CBTOOL?

A1: Three things. a) Access to an IaaS (public or private) cloud (see the list of clouds supported [here] (https://github.com/ibmcb/cbtool/wiki/DOC:-Architecture-(Layers)). b) One or more images that are prepared to be used with CBTOOL (see how to do it [here] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud). c) A VM or HOST (with network access to the cloud), were CBTOOL can be installed (see how to do it [here] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Initial-Installation)

**Q2**: I see that CBTOOL can run a variety of different benchmarks/workloads. Will CBTOOL install these applications (e.g., Hadoop, MySQL, DB2, WebSphere) automatically for me?

A2: No. CBTOOL assumes that the application binaries are already installed on the image. It will configure and start the applications automatically (as explained [here] (https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Application-Deployment)) but you will have to perform the initial install.

**Q3**: What are the differences between a Virtual Application (VApp) and a Virtual Application Submmiter (VAppS).

A3: Basically, multiple instances of Virtual Application (VApps) in "immediate" mode by typing the command ```aiattach (vapp type)``` on CBTOOL's CLI. It is useful if you want to deploy a fixed number Virtual Applications and then collect data on the VApp's application performance. A VApp deployed explicitly will run until you remove it. Virtual Application Submmiters (VAppS), on other side, keep deploying Virtual Applications, running it for a specified time, and then removing it. Please take a look at the [CBTOOL Key Concepts] (https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts)

**Q4**: I just want the instantiate VMs, but don't want them to run any application. I just want to see the cloud's provisioning performance with "zero application load". Can I do that with CBTOOL?

A4: Yes. Just deploy one or more instances of the _Virtual Application_ (VApp) called _NullWorkload_. On the CLI, type ```aiattach nullworkload````