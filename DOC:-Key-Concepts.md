**Experiment**: A Scenario and an execution table (with start times and duration for each execution).

**Scenario**: A collection of _Virtual Application Submitters_.

_**Virtual Application Submitter**_ (VAppS): A collection of Application Instances of a given Application Type. 
* Due to "historical" reasons, this abstraction is also called _Application Instance Deployment Request Submitter_ (AIDRS).
* Every _Virtual Application_ instance has an inter-arrival time, and a lifetime, governed by two AS-wide random distributions.
* Every _Virtual Application_ instance on an VAppS has an individual time-varying load intensity and duration attributed to it, according to two AS-wide random distributions. 

_**Virtual Application**_ (VApp): A collection of VMs that run cooperatively to effectively execute a given application type.
* Due to "historical" reasons, this abstraction is also called _Application Instance_ (AI)
* Every VM has a “role” within the VApp.
* One of the VMs has to have the roles load manager and metrics aggregator. This VM will: (1) manage the load applied to the rest of the AI and (2) collect performance data from the VApp.
* Each VApp has an “_Virtual Application_ template”, containing a list of VM ```roles``` and its topology.

DayTrader:1_x_driver_daytrader->1_x_WAS->1_x_DB2 VM
Hadoop:1_x_driver_hadoop->1_x_hadoopmaster->4_x_hadoopslave

_**Virtual Machine**_ (VM): Individual _Virtual Machine_ instances are the only element whose state (i.e., created, running, destroyed) are effectively know by a given cloud.
* VMs are instantiated and terminated (the latter only in case of an AS with a variable number of instances) by the submission of the appropriate commands/operations/requests to the cloud by CBTOOL.
* In order to be properly created, a VM with a given ```role``` needs to be fully identified within the cloud, with some cloud-specific information, like _image id_, _instance size_ and/or _class_. This is designated a ```VM template```.

DB2:“ami-e7f63a8e”, “m1.large” (Amazon EC2)

_**Host**_: Individual _Hypervisors_ where VMs are effectively deployed.
* Not all clouds allow Hosts to be discovered/monitored (e.g., Amazon EC2)

_**Virtual Machine Container (VMC)**_: A “place” where VMs can be instantiated. 
* Each VMC has a cloud-wide unique identifier
* Its meaning is highly cloud-dependent. It could be a group of Hosts (NanoCloud), a DataCenter (SmartCloud Enterprise, RackSpace) or a “Region” (Elastic Compute Cloud).