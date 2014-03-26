* While using the "NO Operation" (NOOP) cloud adapter, CBTOOL's basic mode of operation is to bypass actual VM creation altogether, just deploying and running applications on pre-created VMs instead.

* Taking the [detailed deployment timeline](https://github.com/ibmcb/cbtool/wiki/DOC:-Detailed-Virtual-Application-Deployment-Steps) as a reference, a _Virtual Application_ deployment by CBTOOL with NOOP cloud adapter will just start after step 5.

* Since the VMs are not really instantiated by CBTOOL, the [management metrics](https://github.com/ibmcb/cbtool/wiki/DOC:-Metrics-Collection) will contain mock numbers.

* The NOOP adapter is useful in different situations: a) when testing the scripts for a new Virtual Application being developed, b) when deploying a Virtual Application on bare-metal hosts or c) when deploying a Virtual Application in a cloud that does not have an API that can be called by CBTOOL.

* The main downside of the NOOP adapter is, evidently, the need to collect and supply CBTOOL with the appropriate IPs that will be used.

* Here follows a simple example on how to use CBTOOL with the NOOP cloud adapter to deploy a netperf _Virtual Application_ instance.

   1 Add the following lines to your [private configuration file] (https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q5).  

```
   CLOUDOPTION_TESTNOPCLOUD = cldattach nop, vmcattach all

   STARTUP_CLOUD = TESTNOPCLOUD

   [USER-DEFINED : CLOUDOPTION_TESTNOPCLOUD ]
   NOP_INITIAL_VMCS = ANY ARBITRARY NAME
   NOP_SSH_KEY_NAME = A KEY ALREADY PRESENT ON THE VMs/HOSTs WHERE THE APPLICATION WILL BE RUN
   NOP_LOGIN = A USER ALREADY CREATED ON THE VMs/HOSTs WHERE THE APPLICATION WILL BE RUN
```






    2 Manually create/prepare two VMs/Hosts. The CBTOOL automated installer can be helpful in this preparation (for instance, you can run ```~/cbtool/install --wks netperf``` on both VMs/Hosts). Take note of the IPs for the VMs/Hosts.

   3 Start CBTOOL (e.g., ```~/cbtool/cb --soft_reset```)

   4 In CBTOOL cli, add the IPs for the VMs/Hosts into the netperf _Virtual Application_ definition. For instance, a pair of commands like ``typealter netperf netserver_cloud_ips=10.10.0.4``` and ```typealter netperf netclient_cloud_ips=10.10.0.2``` should be used to inform CBTOOL about which IPs it should try to connect to.

   5 At this point, just instantiate a new netperf _Virtual Application_ as you would normally do ```aiattach netperf```

* Please not that, before each new ```attach netperf```, a pair of ```typealter``` commands have to be added, in order to have each individual _Virtual Application_ instance being deployed on a different set of IPs.