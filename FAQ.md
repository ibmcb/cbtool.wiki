# Categories <a name="cat"/>

## Conceptual <a name="cq"/>

CQ1. [What are the differences between a _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS)?](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq1)

CQ2. [The documentation refers to _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS), but on CBTOOL's CLI, messages and commands keep referring to _Application Instance_ (AI) and _Application Instance Deployment Request Submitter_ (AIDRS).](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq2)

CQ3. [I understand that there are in fact **two** ways to alter an attribute on an _Object_: (a) by changing my private cloud configuration file or (b) by issuing ```cldalter```, ```rolealter```, ```typealter``` and ```patternalter``` commands on the CLI. That is a tiny bit confusing. Are there any guidelines on when to use (a) or (b)?](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq3)

CQ4. [I want to deploy a single VM or single _Virtual Application_ with different parameters (i.e., I don't want to alter the parameters for **all** subsequent VMs or _VApps_, but for the **one**). How can I do that?](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq4)

CQ5. [In the configuration file, each cloud has two attributes relating to SSH keys (e.g., OSK_KEY_NAME and OSK_SSH_KEY_NAME for OpenStack). This seems confusing. What exactly are these?](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq5)

## Setup <a name="sq"/>

SQ1. [What do I need in order to start using CBTOOL?](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq1)

SQ2. [What is my "private" cloud configuration file? Where is it located?](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2)

SQ3. [I have an external Redis/MongoDB node (or set of nodes) that I would like to use as _Object Store_/_Metric Store_ for CBTOOL. Which configurations do I need to change to "point" CBTOOL to these?](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq3)

SQ4. [Do you have any sizing guidelines for the CBTOOL orchestrator node?](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq4)

SQ5. [Can I run multiple instances of CBTOOL on the same orchestrator node?](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq5)

SQ6. [I want to run the CBTOOL orchestrator node outside the cloud/I want to run a single large CBTOOL orchestrator node that benchmarks multiple clouds. How should I configure CBTOOL?](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq6)

## Use <a name="uq"/>

UQ1. [What is the difference between ```--soft_reset``` and ```--hard_reset```?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq1)

UQ2. [I see that CBTOOL has a GUI. Where can I learn more?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq2)

UQ3. [Do you have any utilities for automatic data plot generation?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq3)

UQ4. [I just want the instantiate VMs, but don't want them to run any application. I just want to see the cloud's provisioning performance with "zero application load". Can I do that with CBTOOL?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq4)

UQ5. [How can I quickly check the number of VMs failed/deployed?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq5)

UQ6. [I have a VM image that was configured to run a certain application with a username different than the username that is indicated on the VM role template. Is there a way for me to specify a per-_Virtual Application_-type login for each VM "role"?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq6)

UQ7. [Can I extract collected performance data directly from the _Metric Store_?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq7)

UQ8. [How can I experiment with VM image capture on a cloud?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq8)

UQ9. [I know that CBTOOL keeps polling the cloud in order to determine when VMs become "active" (i.e., the instance started the booting process). How can I control the polling frequency?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq9)

UQ10. [How can I control the operation (e.g., vmattach) parallelism in CBTOOL?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq10)

UQ11. [How can I debug vmattach errors in the post-instance start phase?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq11)

UQ12. [How can I run CBTOOL in background mode?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq12)

UQ13. [How can I force CBTOOL to run in walkthrough mode in background mode?](https://github.com/ibmcb/cbtool/wiki/FAQ-U#wiki-uq13)

## Development <a name="dq"/>
DQ1. [I want to add a new Cloud Adapter for CBTOOL, and I verified that this new Cloud Model is fully supported by LibCloud (https://libcloud.apache.org/). How should I proceed?](https://github.com/ibmcb/cbtool/wiki/FAQ-D#wiki-dq1)

DQ2. [I want to add a new Cloud Adapter for CBTOOL, and I **cannot** use LibCloud (https://libcloud.apache.org/). How should I proceed?](https://github.com/ibmcb/cbtool/wiki/FAQ-D#wiki-dq2)

DQ3. [I want to add a new Workload for CBTOOL. How should I proceed?](https://github.com/ibmcb/cbtool/wiki/FAQ-D#wiki-dq3)

DQ4. [I am creating a new _Virtual Application_ (VApp) type for CBTOOL. How can I debug my  application-specific "setup" configuration scripts?](https://github.com/ibmcb/cbtool/wiki/FAQ-D#wiki-dq4)

DQ5. [I have implemented a new core feature, Cloud Adapter or _Virtual Application_ (VApp) for CBTOOL. How can I run a regression test?](https://github.com/ibmcb/cbtool/wiki/FAQ-D#wiki-dq5)

## Workloads <a name="wq"/>

WQ1. [I see that CBTOOL can run a variety of different benchmarks/workloads. Will CBTOOL install these applications (e.g., Hadoop, MySQL, DB2, WebSphere) on the VMs automatically for me?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq1)

WQ2. [I know that the _Virtual Application Submitters_ can continuously deploy _Virtual Applications_ with a certain arrival rate. What I want is to deploy a bunch of _Virtual Applications_ **at once** (i.e., "bulk arrival"). Can I do that with CBTOOL?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq2)

WQ3. [Can I use CBTOOL to just deploy a _Virtual Application_, without generating load after it is started?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq3)

WQ4. [I have a _Virtual Application Submitter_ (VAppS) (_Application Instance Deployment Request Submitter_ (AIDRS)) and just want to have it immediately stopping the deployment of new _Virtual Application_ instances, while still removing the ones already created, once their lifetime expires. How can I do it?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq4)

WQ5. [Can I set SLA targets for _Virtual Application_ provisioning time and performance?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq5)

WQ6. [Can I "scale-out" (i.e., increase the number of VMs) an already deployed _Virtual Application_ instance?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq6)

WQ7. [Can I attach data volumes to individual VM instances while deploying _Virtual Applications_?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq7)

WQ8. [Can I deploy a VM to act as load balancer between two application tiers in a given _Virtual Application_ instance?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq8)

WQ9. [What are the multiple `app` columns that I see on the generated csv files (`VM_runtime_app_<experiment id>.csv`) or on the Web GUI (`Application Performance` tab on `Dashboard`?](https://github.com/ibmcb/cbtool/wiki/FAQ-W#wiki-wq9)

## Cloud-Specific

### OpenStack <a name="csoskq"/>

CSOSKQ1. [Can CBTOOL's OpenStack cloud adapter be used to instantiate VMs on RackSpace?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-csoskq1)

CSOSKQ2. [Can I use CBTOOL with OpenStack's Nova "Fake Driver"?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-csoskq2)  

CSOKQ3. [When using CBTOOL with the OpenStack Cloud Adapter, can I instruct it to create each new VM or _Virtual Application_ on its own tenant/network/subnet/router?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-csoskq3)

CSOKQ4. [Can I instruct CBTOOL to create instances which will "boot from (Cinder) volume"?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-csoskq4)

CSOKQ5. [I am running CBTOOL against an OpenStack cloud that does not have Cinder and/or Neutron Endpoint. How can I tell CBTOOL to not try to contact these Endpoint URLs?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-csoskq5)

CSOKQ6. [Do you support Keystone V3?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-csoskq6)

### Docker/Swarm (Parallel Docker Manager - PDM) <a name="cspdmq"/>

CSPDMQ1. [My Docker/Swarm cluster is configured in such a way that each newly created Docker instance gets an IP address that is directly reachable by nodes outside the cluster. I have no need to make the instance reachable through a port (by default, port 22 on the instance) exposed on the host. How can I tell CBTOOL to stop exposing the ports?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-cspdmq1)

CSPDMQ2. [How can I expose additional ports from the instance through the host?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-cspdmq2)

CSPDMQ3. [How can I expose additional, custom devices from the host to each Docker instance (such as GPUs)?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-cspdmq3)

CSPDMQ4. [I see that, by default, images are being pulled directly from the ```ibmcb``` account on Docker Hub, and they are all Ubuntu-based. How can I change this?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-cspdmq4)

### NoOp <a name="csnopq"/>

CSNOPQ1. [Can I use CBTOOL to deploy and run _Virtual Applications_ on bare-metal nodes, or even pre-deployed, already running VMs?](https://github.com/ibmcb/cbtool/wiki/FAQ-CS#wiki-csnopq1)

***
***