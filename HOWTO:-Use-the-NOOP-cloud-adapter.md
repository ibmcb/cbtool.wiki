* While using the "NO Operation" (NOOP) [cloud adapter](https://github.com/ibmcb/cbtool/wiki/DOC:-Supported-Clouds), CBTOOL's basic mode of operation is to bypass actual VM creation altogether, just deploying and running applications on pre-created VMs instead.

* Taking the [detailed deployment timeline](https://github.com/ibmcb/cbtool/wiki/DOC:-Detailed-Virtual-Application-Deployment-Steps) as a reference, a _Virtual Application_ deployment by CBTOOL with NOOP cloud adapter will just start after step 5.

* Since the VMs are not really instantiated by CBTOOL, the [management metrics](https://github.com/ibmcb/cbtool/wiki/DOC:-Metrics-Collection) will contain mock numbers.

* The NOOP adapter is useful in different situations: a) when testing the scripts for a new Virtual Application being developed, b) when deploying a Virtual Application on bare-metal hosts or c) when deploying a Virtual Application in a cloud that does not have an API that can be called by CBTOOL.

* The main downside of the NOOP adapter is, evidently, the need to collect and supply CBTOOL with the appropriate IPs that will be used.

* Here follows a simple example on how to use CBTOOL with the NOOP cloud adapter to deploy a netperf _Virtual Application_ instance.

1. Add the following lines to your [private configuration file](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2).  

```
   CLOUDOPTION_TESTNOPCLOUD = cldattach nop, vmcattach all

   STARTUP_CLOUD = TESTNOPCLOUD

   [USER-DEFINED : CLOUDOPTION_TESTNOPCLOUD ]
   NOP_INITIAL_VMCS = ANY ARBITRARY NAME
   NOP_SSH_KEY_NAME = A KEY ALREADY PRESENT ON THE VMs/HOSTs WHERE THE APPLICATION WILL BE RUN
   NOP_LOGIN = A USER ALREADY CREATED ON THE VMs/HOSTs WHERE THE APPLICATION WILL BE RUN
```

2. Manually create/prepare two VMs/Hosts. The CBTOOL automated installer can be helpful in this preparation (for instance, you can run ```~/cbtool/install --wks netperf``` on both VMs/Hosts). Take note of the IPs for the VMs/Hosts (e.g., 10.10.0.8 for the VM with the "netserver" _role_ and 10.10.0.7 for the VM with the "netclient" _role_).

   3 Start CBTOOL (e.g., ```~/cbtool/cb --soft_reset```)

   4 Supply the IPs for the VMs/Hosts during the new netperf _Virtual Application_ instantiation by adding additional parameters to the command line: ```aiattach netperf netserver_cloud_ips=10.10.0.8,netclient_cloud_ips=10.10.0.7```. In case of application with multiple VMs with the same _role_, such as hadoop, just add all IPs pertaining a given role separated by semi-colons (e.g., ```attach hadoop hadoopmaster_cloud_ips=10.20.80.31,hadoopslave_cloud_ips=10.20.80.33;10.20.80.34;10.20.80.36;10.20.80.32```)

* Please keep in mind that, after an ```aidetach``` in a NOOP cloud, there will be quite a bit of stateful application information left over on the VMs/Hosts. CBTOOL will kill and remove its own processes, but it will
not remove files/directories/volumes.

* WARNING: Do not attempt to deploy _Virtual Application Submitter_ (VAppS) on a NOOP cloud. It will evidently  fail, since each new individual _Virtual Application_ (VApp) instantiation requires a set of IPs supplied by the user.
