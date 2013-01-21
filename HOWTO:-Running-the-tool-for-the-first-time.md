The first time the tool is run, an experiment containing a simulated cloud, designated "TESTCLOUD" is automatically initiated. It is used just to confirm that the tool's main components (e.g., Object Store, Metric Store) are up and running before any interaction with a real cloud starts.
Since the first execution includes the startup of both a Redis and MongoDB server, it is not unusual that it takes a couple of minutes (2 or 3). Here is an example execution: 

ubuntu@ip-10-117-75-84:~$ ~/cbtool/cb --hard_reset
Parsing "cloud definitions" file..... "/home/ubuntu/cbtool/lib/auxiliary//../..//configs/ubuntu_cloud_definitions.txt" opened and parsed successfully.

Checking "Object Store".....An Object Store of the kind "Redis" (private) on node 10.117.75.84, TCP port 6379, database id "0" seems to be running.

Checking "Log Store".....A Log Store of the kind "rsyslog" (private) on node 10.117.75.84, UDP port 5114 seems to be running.

Checking "Metric Store".....A Metric Store of the kind "MongoDB" (private) on node 10.117.75.84, TCP port 27017, database id "metrics" seems to be running.

Executing "hard" reset: (killing all running toolkit processes and flushing stores) before starting the experiment...... Success

Checking for a running API service daemon.....API Service daemon was successfully started. The process id is 1277. Port 7070.

Checking for a running GUI service daemon.....GUI Service daemon was successfully started. The process id is 1298. Port 8080.

The "sim" cloud named "TESTCLOUD" was successfully attached to this experiment.
The experiment identifier is EXP-01-21-2013-02-11-05-PM-UTC

 status: VMC 2F441353-E518-5F85-A597-375FA2B490F1 was successfully registered on SimCloud "TESTCLOUD".

 status: VMC E51A9623-DB5D-5E0C-8F62-CD3DDF74F3EC was successfully registered on SimCloud "TESTCLOUD".

 status: VMC 5316B618-5BFB-528C-BDE4-F7A5AA8B2410 was successfully registered on SimCloud "TESTCLOUD".

 status: VMC 6BC50283-4CFD-509F-A473-BDC16B205C86 was successfully registered on SimCloud "TESTCLOUD".

 status: Attribute "collect_from_host" was set to "false". Skipping Host OS performance monitor daemon startup

All VMCs successfully attached to this experiment.

(TESTCLOUD) cldlist

The following CLOUDs are attached to this experiment (Cloud ) :

|name                    |model                   |description
             
|TESTCLOUD               |sim                     |Cloudbench SimCloud.    

(TESTCLOUD) vmclist

The following VMCs are attached to this experiment (Cloud TESTCLOUD) :

|name                    |host_count      |pool                    |cloud_hostname                  |cloud_ip         

|simzone_a               |5               |sut                     |simzone_a                       |12.146.144.148   

|simzone_b               |5               |sut                     |simzone_b                       |4.181.187.157    

|simzone_c               |5               |sut                     |simzone_c                       |147.83.149.96    

|simzone_d               |5               |lg                      |simzone_d                       |227.239.15.111   

(TESTCLOUD) hostlist

The following HOSTs are attached to this experiment (Cloud TESTCLOUD) :

|name                          |vmc_name            |function                                          |pool         |cloud_hostname              |cloud_ip        

|host_simhosta4                |simzone_a           |hypervisor                                        |SUT          |simhosta4                   |18.182.222.33   

|host_simhosta0                |simzone_a           |hypervisor                                        |SUT          |simhosta0                   |175.173.29.107  

|host_simhosta3                |simzone_a           |hypervisor                                        |SUT          |simhosta3                   |155.153.169.164 

|host_simhosta1                |simzone_a           |hypervisor                                        |SUT          |simhosta1                   |39.81.69.76     

|host_simhosta2                |simzone_a           |hypervisor                                        |SUT          |simhosta2                   |69.192.160.252  

|host_simhostb0                |simzone_b           |hypervisor                                        |SUT          |simhostb0                   |65.32.51.87     

|host_simhostb1                |simzone_b           |hypervisor                                        |SUT          |simhostb1                   |39.163.36.89    

|host_simhostb4                |simzone_b           |hypervisor                                        |SUT          |simhostb4                   |3.207.134.13    

|host_simhostb3                |simzone_b           |hypervisor                                        |SUT          |simhostb3                   |12.213.5.32     

|host_simhostb2                |simzone_b           |hypervisor                                        |SUT          |simhostb2                   |197.92.61.118   

|host_simhostc2                |simzone_c           |hypervisor                                        |SUT          |simhostc2                   |25.22.51.154    

|host_simhostc1                |simzone_c           |hypervisor                                        |SUT          |simhostc1                   |42.177.200.170  

|host_simhostc0                |simzone_c           |hypervisor                                        |SUT          |simhostc0                   |174.53.38.9     

|host_simhostc4                |simzone_c           |hypervisor                                        |SUT          |simhostc4                   |123.212.67.247  

|host_simhostc3                |simzone_c           |hypervisor                                        |SUT          |simhostc3                   |170.93.86.195   

|host_simhostd1                |simzone_d           |hypervisor                                        |LG           |simhostd1                   |123.42.226.37   

|host_simhostd3                |simzone_d           |hypervisor                                        |LG           |simhostd3                   |71.227.17.41    

|host_simhostd4                |simzone_d           |hypervisor                                        |LG           |simhostd4                   |143.238.11.79   

|host_simhostd0                |simzone_d           |hypervisor                                        |LG           |simhostd0                   |125.48.47.49    

|host_simhostd2                |simzone_d           |hypervisor                                        |LG           |simhostd2                   |62.96.248.177   

(TESTCLOUD) 