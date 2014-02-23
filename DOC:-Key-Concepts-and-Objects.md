**Experiment**<a name="experiment"/>: A sequence of CBTOOL directives (with start times and duration for each execution), processed and executed sequentially.

An experiment is composed by a set of _Experiment Objects_. _Experiment objects_ are defined within CBTOOL, and used by it to control the effective deployment and execution of benchmark applications. 

Objects are of three classes. 

* The _configuration objects_ are used by CBTOOL for environment configuration and experiment execution customization. The parameters of these objects control several aspects of the CBTOOL execution (e.g., the IP address of the node that executes the Metric Store, what is the default polling interval for provisioning operations, the location of the ssh private keys used to connect to the VMs). These objects are also know internally as _global objects_, since all other objects ( _concrete_ and _abstract_ have parameters derived from "templates" on _configuration objects_.
* The _concrete objects_ are managed and tracked by both CBTOOL and the cloud manager.
* The _abstract objects_ are the ones whose meaning and state are tracked only by CBTOOL, representing a logical aggregation of the multiple instances of _concrete objects_. _Abstract objects_ can represent either a single _Virtual Application_ deployed on a cloud, or a group of inter-related VApps. It is through the specification of abstract objects that an experiment assumes a truly dynamic behavior.

***

_**Concrete Objects**_ are of four flavors: _Clouds_, _Virtual Machine Containers_ (VMCs), _Hosts_ (exposed by some Clouds) and Virtual Machines (VMs). 

_**Cloud**_<a name="cloud"/>: The Cloud object represents the cloud manager, and includes in its description all information required to establish a connection to it, including access and authentication credentials. 
* By having a whole cloud as an object, CloudBench allows one direct an individual experiment plan at multiple clouds to compare them against each other.

_**Virtual Machine Container (VMC)**_<a name="vmc"/>: The smallest point of access or "place" where a VM is instantiated. 
* Each VMC has a cloud-wide unique identifier
* While the meaning of VMC is invariant, its scope is very specific to each particular cloud. It can range from a single host (in a virtualized environment with the libvirt/KVM duo) to a whole geographic region with multiple “availability zones” (in the case of Amazon’s Elastic Compute Cloud). 
* The definition of the VMC as a distinct object is useful, allowing CBTOOL to exploit intra-cloud parallelism (e.g., in a geographically distributed cloud)

_**Host**_<a name="host"/>: Individual _Hypervisors_ where VMs are effectively deployed.
* Not all clouds allow Hosts to be discovered/monitored (e.g., Amazon EC2)

_**Virtual Machine**_<a name="vm"/> (VM): Individual _Virtual Machine_ instances are the only element whose state (i.e., created, running, destroyed) are effectively know by a given cloud.
* VMs are instantiated and terminated (the latter only in case of an VAppS, with a variable number of instances) by the submission of the appropriate commands/operations/requests to the cloud by CBTOOL.
* In order to be properly created, a VM with a given ```role``` needs to be fully identified within the cloud, with some cloud-specific information, like _image id_, _instance size_ and/or _class_. This is designated a ```VM template```.

***

_**Abstract Objects**_ are of four flavors: _Virtual Applications_, _Virtual Application Submitters_, _Virtual Machine Capture Request Submitters_, and _Fault Injection Request Submitters_.

_**Virtual Application Submitter**_<a name="vapps"/> (VAppS): A collection of Application Instances of a given Application Type. 
* Due to "historical" reasons, this abstraction is also called _Application Instance Deployment Request Submitter_ (AIDRS).
* Every _Virtual Application_ instance has an inter-arrival time, and a lifetime, governed by two VAppS-wide random distributions.
* Every _Virtual Application_ instance on an VAppS has an individual time-varying load intensity and duration attributed to it, according to two VAppS-wide random distributions. 

_**Virtual Application**_<a name="vapp"/> (VApp): A collection of VMs that run cooperatively to effectively execute a given application type.
* Due to "historical" reasons, this abstraction is also called _Application Instance_ (AI)
* Every VM has a “role” within the VApp.
* One of the VMs has to have the roles load manager and metrics aggregator. This VM will: (1) manage the load applied to the rest of the AI and (2) collect performance data from the VApp.
* Each VApp has an “ _Virtual Application_ template ”, containing a list of VM ```roles``` and its topology.

_**Virtual Machine Capture Request Submitter**_<a name="vmcrs"/> (VMCRS): a long running process that randomly selects VMs (within a scope) and then sends a request to the cloud manager to capture them. 
* It is almost unnecessary to point out that this _Abstract Object_ can only be used if the cloud supports the "capture" operations (in some clouds, this is termed "save instance" or "snapshot instance").
* A _Virtual Machine Capture Request Submitter_ operates independently of any other _Abstract Object_, but requires a set of previously created _Virtual Applications_ (these can be either explicitly created, or implicitly, by a VAppS). 
* Every _Virtual Machine Capture Request Submitter_ instance has the following parameters :

1. Scope: only VMs belonging to a VApp of a certain type, or all VMs belonging to a certain cloudbench user are candidates to capture
2. Inter-arrival time: VMCRS-wide random distributions, very similar to the inter-arrival time of the _VAppS_
3. Maximum simultaneous capture requests: since a capture operation can take a long time, we can determine that the VMCRS has to wait after a certain number of concurrent capture operations is reached before continuing to issue new ones (this takes precedence over the inter-arrival time).
4. Maximum number of total capture requests: in order to not starve the cloud of VMs (a capture operation is always preceded by an instance shutdown, and succeeded by an instance removal), the VMCRS can be instructed to stop after a certain number of capture operations was issued.
5. Minimum capture age: in order to be meaningful, the capture operation has to be issued against a VM whose amount of data generated differs significantly from the base image template from where it was booted. Since the data generated is proportional to the execution time of the application (typically), it is important that the VMs selected to be captured should execute for at least a minimum amount of time before being captured.