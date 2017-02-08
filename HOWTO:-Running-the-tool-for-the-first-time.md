The first time the tool is run, an experiment containing a simulated cloud, designated "MYSIMCLOUD" is automatically initiated. It is used just to confirm that the tool's main components (e.g., Object Store, Metric Store) are up and running before any interaction with a real cloud starts.

The tool reads all configuration parameters from a file name \<your username\>_cloud_definitions.txt (or cloud_definitions.txt, in case it does not find the former) located on the configs directory.

**IMPORTANT**: If, and only if, your CBTOOL Orchestrator Node has more than one network interface, please open your cloud configuration file and change the attribute "MANAGER_IP = $IP_AUTO" to the actual IP address of the interface that has access to the network that is used to contact the VMs that will be created. 

To run the tool's CLI, type ```cb```. The aforementioned file, will automatically "attach" the simulated cloud "MYSIMCLOUD", which means that the commands ```cldattach sim MYSIMCLOUD```, to initialize the cloud and ```vmcattach all```, to register 4 "cloud regions" (with 5 simulated hosts per region) is automatically executed.

Since the first execution includes the startup of both a Redis and MongoDB server, it is not unusual that it takes a couple of minutes (2 or 3). 

Here is an example execution: 
```
msilva@klinux:~/cloudbench$ ~/cbtool/cb --hard_reset
Cbtool version is "55c720f"
Parsing "cloud definitions" file..... "/home/cbuser/cbtool/configs/cbuser_cloud_definitions.txt" opened and parsed successfully.

Checking "Object Store".....An Object Store of the kind "Redis" (shared) on node 127.0.0.1, TCP port 6379, database id "10" seems to be running.
Checking "Log Store".....A Log Store of the kind "rsyslog" (private) on node 127.0.0.1, UDP port 5114 seems to be running.
Checking "Metric Store".....A Metric Store of the kind "MongoDB" (shared) on node 127.0.0.1, TCP port 27017, database id "metrics" seems to be running.
Checking "File Store".....A File Store of the kind "rsync" (private) on node 127.0.0.1, TCP port 10000 seems to be running.

Executing "hard" reset: (killing all running toolkit processes and flushing stores) before starting the experiment......
    Killing all processes... done
    Flushing Object Store... done
    Flushing Log Store... done
    Flushing Metric Store... done


Checking for a running API service daemon.....API Service daemon was successfully started. The process id is ['17394'] (http://127.0.0.1:7070).
Checking for a running GUI service daemon.....GUI Service daemon was successfully started. The process id is ['17478', '17479'], listening on port 8080. Full url is "http://127.0.0.1:8080".


 ############################# Executing command "cldattach sim MYSIMCLOUD" (specified on the configuration file)

 status: VPN configuration for this cloud already generated: /home/cbuser/cbtool/configs/generated/MYSIMCLOUD_server-cb-openvpn.conf

 status: Checking if the ssh key pair "cbuser_cbtool_rsa" is created on VMC simzone_b....
 status: Checking if the security group "simsecgrp" is created on VMC simzone_b....
 status: Checking if the network "private" can be found on VMC simzone_b...
 status: Checking if the imageids associated to each "VM role" are registered on VMC "simzone_b"....
 status:  INFO    Image id for VM roles "lb,tinyvm,yatinyvm" is "AE60094F-802B-531A-8EFB-CA5294990675" and it is already registered.
          INFO    Image id for VM roles "driver_tradelite,client_tradelite" is "C5F67B76-920D-5102-A7F8-80F83657CB06" and it is already registered.
          INFO    Image id for VM roles "mongos,redis,mongodb,mongo_cfg_server" is "F50D2E6B-8F80-5257-ADB0-C193BA618B1C" and it is already registered.
          INFO    Image id for VM roles "driver_netperf,netserver,netclient" is "38DC1010-76D8-5115-90D3-ED72E9C70E79" and it is already registered.
          INFO    Image id for VM roles "driver_coremark,coremark" is "B770C650-94D0-5192-93C2-E377A53139C3" and it is already registered.
          INFO    Image id for VM roles "giraphpmaster,giraphslave" is "F3E4E17E-7D1B-5305-AB28-DE9E7AF404CF" and it is already registered.
          INFO    Image id for VM roles "windows,client_windows" is "4322F915-BCBA-55FD-ADFE-A27D7FCC0D18" and it is already registered.
          INFO    Image id for VM roles "filebench,driver_filebench" is "91327B9B-AAED-5BD6-A67F-81E6A0304B32" and it is already registered.
          INFO    Image id for VM roles "btest" is "C4BA42BC-BEF3-539F-AF98-D10D95204902" and it is already registered.
          INFO    Image id for VM roles "hadoopslave,hadoopmaster" is "59240953-54E0-55FB-8BA3-31119ECE8E67" and it is already registered.
          INFO    Image id for VM roles "xpingsender,xpingreceiver" is "D4A581AE-F8E1-53A9-8F57-4B438BC42AE7" and it is already registered.
          INFO    Image id for VM roles "specjbb" is "3AE78C3F-EF6A-51FC-8B84-128FAD0BBD12" and it is already registered.
          INFO    Image id for VM roles "iperfserver,iperfclient" is "D8D19E07-9C0E-51D1-8229-FD86D2C79D48" and it is already registered.
          INFO    Image id for VM roles "willfail" is "C8B57F26-2AE8-557B-8C5E-F0C2B3D69035" and it is already registered.
          INFO    Image id for VM roles "fen_hpc,cn_hpc" is "E6430504-5399-5196-9713-9204C16D3476" and it is already registered.
          INFO    Image id for VM roles "parboil" is "86EE5102-EEC0-5FDE-9C9A-1AB2E0829AF4" and it is already registered.
          INFO    Image id for VM roles "ddgen" is "0FA56845-48B4-5A58-BA0B-BA96A1DAF785" and it is already registered.
          INFO    Image id for VM roles "driver_hadoop" is "CBAAD8F2-7FBE-5C46-8389-0129E31BF4D9" and it is already registered.
          INFO    Image id for VM roles "linpack" is "1102D5FD-B51A-5ED0-B0C7-D55BC1B00456" and it is already registered.
          INFO    Image id for VM roles "ycsb,seed,cassandra" is "575BE258-89D9-5B2D-9293-E94D11ED1E6A" and it is already registered.
          INFO    Image id for VM roles "nuttcpserver,nuttcpclient" is "ED1079FF-3A71-5F38-A14F-14BF1DF45E9F" and it is already registered.
          INFO    Image id for VM roles "db2,driver_daytrader,geronimo,mysql,client_daytrader,was" is "8121A98C-3E2C-57FB-A300-2BDAFFAB23EB" and it is already registered.
          INFO    Image id for VM roles "predictablevm,faildb2" is "77A8FB76-F3E8-56E2-BA27-6C2907F59B80" and it is already registered.
          INFO    Image id for VM roles "fio,unixbench,driver_fio" is "7B1C177F-2425-501A-BA4B-99AA94FADD15" and it is already registered
 status: VMC "simzone_b" was successfully tested.

 status: Checking if the ssh key pair "cbuser_cbtool_rsa" is created on VMC simzone_a....
 status: Checking if the security group "simsecgrp" is created on VMC simzone_a....
 status: Checking if the network "private" can be found on VMC simzone_a...
 status: Checking if the imageids associated to each "VM role" are registered on VMC "simzone_a"....
 status:  INFO    Image id for VM roles "lb,tinyvm,yatinyvm" is "AE60094F-802B-531A-8EFB-CA5294990675" and it is already registered.
          INFO    Image id for VM roles "driver_tradelite,client_tradelite" is "C5F67B76-920D-5102-A7F8-80F83657CB06" and it is already registered.
          INFO    Image id for VM roles "mongos,redis,mongodb,mongo_cfg_server" is "F50D2E6B-8F80-5257-ADB0-C193BA618B1C" and it is already registered.
          INFO    Image id for VM roles "driver_netperf,netserver,netclient" is "38DC1010-76D8-5115-90D3-ED72E9C70E79" and it is already registered.
          INFO    Image id for VM roles "driver_coremark,coremark" is "B770C650-94D0-5192-93C2-E377A53139C3" and it is already registered.
          INFO    Image id for VM roles "giraphpmaster,giraphslave" is "F3E4E17E-7D1B-5305-AB28-DE9E7AF404CF" and it is already registered.
          INFO    Image id for VM roles "windows,client_windows" is "4322F915-BCBA-55FD-ADFE-A27D7FCC0D18" and it is already registered.
          INFO    Image id for VM roles "filebench,driver_filebench" is "91327B9B-AAED-5BD6-A67F-81E6A0304B32" and it is already registered.
          INFO    Image id for VM roles "btest" is "C4BA42BC-BEF3-539F-AF98-D10D95204902" and it is already registered.
          INFO    Image id for VM roles "hadoopslave,hadoopmaster" is "59240953-54E0-55FB-8BA3-31119ECE8E67" and it is already registered.
          INFO    Image id for VM roles "xpingsender,xpingreceiver" is "D4A581AE-F8E1-53A9-8F57-4B438BC42AE7" and it is already registered.
          INFO    Image id for VM roles "specjbb" is "3AE78C3F-EF6A-51FC-8B84-128FAD0BBD12" and it is already registered.
          INFO    Image id for VM roles "iperfserver,iperfclient" is "D8D19E07-9C0E-51D1-8229-FD86D2C79D48" and it is already registered.
          INFO    Image id for VM roles "willfail" is "C8B57F26-2AE8-557B-8C5E-F0C2B3D69035" and it is already registered.
          INFO    Image id for VM roles "fen_hpc,cn_hpc" is "E6430504-5399-5196-9713-9204C16D3476" and it is already registered.
          INFO    Image id for VM roles "parboil" is "86EE5102-EEC0-5FDE-9C9A-1AB2E0829AF4" and it is already registered.
          INFO    Image id for VM roles "ddgen" is "0FA56845-48B4-5A58-BA0B-BA96A1DAF785" and it is already registered.
          INFO    Image id for VM roles "driver_hadoop" is "CBAAD8F2-7FBE-5C46-8389-0129E31BF4D9" and it is already registered.
          INFO    Image id for VM roles "linpack" is "1102D5FD-B51A-5ED0-B0C7-D55BC1B00456" and it is already registered.
          INFO    Image id for VM roles "ycsb,seed,cassandra" is "575BE258-89D9-5B2D-9293-E94D11ED1E6A" and it is already registered.
          INFO    Image id for VM roles "nuttcpserver,nuttcpclient" is "ED1079FF-3A71-5F38-A14F-14BF1DF45E9F" and it is already registered.
          INFO    Image id for VM roles "db2,driver_daytrader,geronimo,mysql,client_daytrader,was" is "8121A98C-3E2C-57FB-A300-2BDAFFAB23EB" and it is already registered.
          INFO    Image id for VM roles "predictablevm,faildb2" is "77A8FB76-F3E8-56E2-BA27-6C2907F59B80" and it is already registered.
          INFO    Image id for VM roles "fio,unixbench,driver_fio" is "7B1C177F-2425-501A-BA4B-99AA94FADD15" and it is already registered
 status: VMC "simzone_a" was successfully tested.


The SIM cloud named "MYSIMCLOUD" was successfully attached to this experiment.
The experiment identifier is EXP-02-08-2017-09-27-24-PM-UTC


 ############################# Executing command "vmcattach all" (specified on the configuration file)

 status: Removing all VMs previously created on VMC "simzone_a" (only VM names starting with "cb-msilva-MYSIMCLOUD").....
 status: VMC simzone_a (2596C294-4875-5242-83C9-29A4C2EF5BFA) was successfully registered on Cloudbench SimCloud "MYSIMCLOUD"
 status: Removing all VMs previously created on VMC "simzone_b" (only VM names starting with "cb-msilva-MYSIMCLOUD").....
 status: VMC simzone_b (696B07A1-3C20-5A74-A40E-ACFFBA4B938D) was successfully registered on Cloudbench SimCloud "MYSIMCLOUD"
 status: Attribute "collect_from_host" was set to "false". Skipping Host OS performance monitor daemon startup

All VMCs successfully attached to this experiment.
(MYSIMCLOUD)
```

At this point you can create some simple simulated VMs with the a command such as ```vmattach ycsb```. Make sure all simulated VMs are created with the command vmlist.
```
(MYSIMCLOUD) vmattach ycsb
 status: Starting instance "cb-msilva-MYSIMCLOUD-vm1-ycsb" on Cloudbench SimCloud, using the image "cb_speccloud_cassandra" (575BE258-89D9-5B2D-9293-E94D11ED1E6A) and size "platinum64", connected to network "private", on VMC "simzone_a" (host "simhosta5"), under tenant "default", injecting the contents of the pub ssh key "msilva_cbtool_rsa" (userdata is "None").
 status: Waiting for vm_1 (7D7911EB-CD81-5968-BC55-BC09C2BA1116), to start...
 status: Trying to establish network connectivity to vm_1 (7D7911EB-CD81-5968-BC55-BC09C2BA1116), on IP address 250.100.193.224 (using method "wait_for_0")...
 status: Checking ssh accessibility on vm_1 (7D7911EB-CD81-5968-BC55-BC09C2BA1116): ssh -p 22 -i /home/msilva/cloudbench/lib/auxiliary//../../credentials/cbtool_rsa cbuser@250.100.193.224 "/bin/true"...
 status: Bootstrapping vm_1 (7D7911EB-CD81-5968-BC55-BC09C2BA1116): creating file cb_os_paramaters.txt in "cbuser" user's home dir on IP address 250.100.193.224...
 status: Sending a copy of the code tree to vm_1 (7D7911EB-CD81-5968-BC55-BC09C2BA1116), on IP address 250.100.193.224...
 status: Performing generic VM post_boot configuration on vm_1 (7D7911EB-CD81-5968-BC55-BC09C2BA1116), on IP address 250.100.193.224...
VM object 7D7911EB-CD81-5968-BC55-BC09C2BA1116 (named "vm_1") sucessfully attached to this experiment. It is ssh-accessible at the IP addresses 250.100.193.224 and 225.198.171.76 (cb-msilva-MYSIMCLOUD-vm1-ycsb).
(MYSIMCLOUD) vmlist
The following ATTACHED VMs are in this experiment (Cloud MYSIMCLOUD) :
|name          |role                |size        |cloud_ip        |host_name                  |vmc_pool      |netname    |ai      |aidrs      |uuid
|vm_1          |ycsb                |platinum64  |225.198.171.76  |simhosta5                  |SUT           |private    |none    |none       |7D7911EB-CD81-5968-BC55-BC09C2BA1116
```

Now try to attach some "Virtual Applications" (VApps). The VApps are internally designated "Application Instances". For instance, here two VApps are added, one ```ibm_daytrader``` and one ```hadoop```.

![First AI attach](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_ai_attach.png)

All ```*attach``` commands block the CLI during its execution. Since some commands (e.g., aiattach) can take quite a bit of time to complete, the keyword async can be appended at the end of the command to allow its execution in background. For instance, while deploying a DayTrader Virtual Application with the command ```aiattach ibm_daytrader``` would block the CLI for several minutes (depending on the cloud), the command ```aiattach ibm_daytrader async``` would return immediately, leaving a daemon executing the deployment in the background.

![First AI attach async](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_ai_attach_async.png)

To exit, use the exit command. You can exit and restart the tool at any moment; the data/state is stored on an Object Store (Redis server) that is accessed by the CLI. When the experiment is finished, use the command ```clddetach``` to make sure that no VMs were left behind on the cloud.

![First clddetach ](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_clddetach.png)

After this, you will see an empty prompt, ```()```, indicating that there is no
cloud attached to this experiment.

#### NEXT STEP: Proceed to the section [Preparing your cloud to be driven by CBTOOL] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-your-cloud-to-be-driven-by-CBTOOL)