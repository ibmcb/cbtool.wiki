Here the steps to install the tool are shown. These were extracted from an actual installation done on an Ubuntu VM on Amazon EC2. Please make sure that you execute *all* the steps:

### STEP 0 - Before starting, make sure that git, python-setuptools, make and gcc are installed. If you using a RedHat system, it is a good idea add the EPEL repository (e.g., sudo rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm)

### STEP 1 - Clone the git repository:
ubuntu@ip-10-245-25-28:~$ git clone https://github.com/ibmcb/cbtool.git

Cloning into 'cbtool'...

remote: Counting objects: 806, done.

remote: Compressing objects: 100% (558/558), done.

remote: Total 806 (delta 479), reused 513 (delta 216)

Receiving objects: 100% (806/806), 3.56 MiB | 6.44 MiB/s, done.

Resolving deltas: 100% (479/479), done.

### STEP 2 - Run the tool's "configure" utility:
ubuntu@ip-10-245-25-28:~$ ~/cbtool/configure 
Checking for Cloud Rapid Experimentation Analysis and Toolkit dependencies on this node.........
Checking passwordless sudo for the user "ubuntu" .....Passwordless sudo checked OK
Checking git version.....1.7.9.5 >= 1.6.0 OK
Checking bootstrap version..... Please install bootstrap with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/bootstrap.git

Checking EC2 python bindings (boto) version.....2.2.2 >= 2.1.8 OK
Checking d3 version..... Please install d3 with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/d3.git

Checking gmond version..... Please install gmond using you package management system (yum or apt-get). The package is usually called "ganglia-monitor"

Checking MongoDB version..... Please install MongoDB with: cd /home/ubuntu/cbtool//3rd_party; wget http://fastdl.mongodb.org/linux/mongodb-linux-x86_64-2.2.2.tgz; tar -zxf mongodb-linux-*.tgz; cd mongodb-linux-*; sudo cp bin/* /usr/bin
If you have a different machine architecture, you will have to download the binaries from http://www.mongodb.org/downloads

Checking custom gmetad version..... Please install the custom gmetad with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/monitor-core.git

Checking netcat (openbsd) version.....1.9 >= 1.6 OK
Checking OpenStack python bindings (novaclient) version..... Please install OpenStack python bindings with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/openstack/python-novaclient.git;cd python-novaclient; sudo python setup.py install

Checking MongoDB python bindings version..... Please install MongoDB python bindings with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/mongo-python-driver.git;cd mongo-python-driver; sudo python setup.py install

Checking OMAPI python bindings (boto) version..... Please install OMAPI python bindings with: cd /home/ubuntu/cbtool//3rd_party; wget http://pypureomapi.googlecode.com/files/pypureomapi-0.3.tar.gz; tar -xzvf pypureomapi-0.3.tar.gz; cd pypureomapi-0.3; sudo python setup.py install

Checking python-beaker library version..... (any) Please install python-beaker using you package management system (yum or apt-get). The packages are usually called "python-beaker"

Checking python-daemon library version..... Please install python-daemon using you package management system (yum or apt-get). The package is usually called "python-daemon"

Checking for python-setuptools..... Please install setuptools with: This is usually under the package name 'python-setuptools' (yum or apt-get)

Checking python-twisted library version.....11.1.0 >= 8.0.0 OK
Checking python-webob library version..... (any) Please install python-webob using you package management system (yum or apt-get). The packages are usually called "python-webob"

Checking Redis version..... Please install Redis with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/redis.git; cd redis; git checkout 2.6; make; sudo make install

Checking Redis python bindings version..... Please install Redis python bindings with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/redis-py.git;cd redis-py; sudo python setup.py install

Checking rsync version.....3.0.9 >= 2.6 OK
Checking rsyslog version.....5.8.6 >= 4.6.0 OK
Checking GNU screen version.....4.00.034 >= 4.0 OK
Checking wizard version..... Please install Bootstrap-Wizard with: cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/Bootstrap-Wizard.git

One more dependencies are missing: : bootstrap d3 ganglia mongo monitor-core novaclient pymongo pypureomapi python-beaker python-daemon python-setuptools python-webob redis redis-py wizard 
Please add the missing dependency(ies) and re-run configure again.

### STEP 3: Install the dependencies:

ubuntu@ip-10-245-25-28:~$ cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/bootstrap.git; cd ~
Cloning into 'bootstrap'...
remote: Counting objects: 24756, done.
remote: Compressing objects: 100% (9038/9038), done.
remote: Total 24756 (delta 17289), reused 22706 (delta 15537)
Receiving objects: 100% (24756/24756), 15.48 MiB | 14.30 MiB/s, done.
Resolving deltas: 100% (17289/17289), done.

ubuntu@ip-10-245-25-28:~/cbtool$ cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/d3.git; cd ~
Cloning into 'd3'...
remote: Counting objects: 19046, done.
remote: Compressing objects: 100% (4913/4913), done.
remote: Total 19046 (delta 14193), reused 18216 (delta 13552)
Receiving objects: 100% (19046/19046), 19.55 MiB | 1.02 MiB/s, done.
Resolving deltas: 100% (14193/14193), done.

ubuntu@ip-10-245-25-28:~/cbtool$ cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/d3.git; cd ~
Cloning into 'd3'...
remote: Counting objects: 19046, done.
remote: Compressing objects: 100% (4913/4913), done.
remote: Total 19046 (delta 14193), reused 18216 (delta 13552)
Receiving objects: 100% (19046/19046), 19.55 MiB | 1.02 MiB/s, done.
Resolving deltas: 100% (14193/14193), done.
ubuntu@ip-10-245-25-28:~$ cd /home/ubuntu/cbtool//3rd_party; wget http://fastdl.mongodb.org/linux/mongodb-linux-x86_64-2.2.2.tgz; tar -zxf mongodb-linux-*.tgz; cd mongodb-linux-*; sudo cp bin/* /usr/bin; cd ~
--2013-01-20 06:49:17--  http://fastdl.mongodb.org/linux/mongodb-linux-x86_64-2.2.2.tgz
Resolving fastdl.mongodb.org (fastdl.mongodb.org)... 54.240.160.34, 54.240.160.50, 54.240.160.86, ...
Connecting to fastdl.mongodb.org (fastdl.mongodb.org)|54.240.160.34|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 55960674 (53M) [application/x-tar]
Saving to: `mongodb-linux-x86_64-2.2.2.tgz'

100%[===============================================================================================================================================================================>] 55,960,674  1.91M/s   in 32s     

2013-01-20 06:49:50 (1.65 MB/s) - `mongodb-linux-x86_64-2.2.2.tgz' saved [55960674/55960674]

ubuntu@ip-10-245-25-28:~$ sudo apt-get install ganglia-monitor python-webob python-daemon python-beaker
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following extra packages will be installed:
  libapr1 libconfuse-common libconfuse0 libganglia1 python-lockfile python-support
Suggested packages:
  python-sqlalchemy python-pylibmc python-memcache
The following NEW packages will be installed:
  ganglia-monitor libapr1 libconfuse-common libconfuse0 libganglia1 python-beaker python-daemon python-lockfile python-support python-webob
0 upgraded, 10 newly installed, 0 to remove and 0 not upgraded.
Need to get 666 kB of archives.
After this operation, 3,500 kB of additional disk space will be used.
Do you want to continue [Y/n]? y
Get:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/universe libconfuse-common all 2.7-4 [4,798 B]
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/universe libconfuse0 amd64 2.7-4 [24.5 kB]
Get:3 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/main libapr1 amd64 1.4.6-1 [89.6 kB]
Get:4 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/universe libganglia1 amd64 3.1.7-2ubuntu1 [136 kB]
Get:5 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/universe ganglia-monitor amd64 3.1.7-2ubuntu1 [54.8 kB]
Get:6 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/universe python-support all 1.0.14ubuntu2 [26.1 kB]
Get:7 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise-updates/universe python-beaker all 1.5.4-4+squeeze1build0.12.04.1 [31.6 kB]
Get:8 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/main python-lockfile all 1:0.8-2ubuntu1 [8,714 B]
Get:9 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise/main python-daemon all 1.5.5-1ubuntu1 [17.5 kB]
Get:10 http://us-east-1.ec2.archive.ubuntu.com/ubuntu/ precise-updates/main python-webob all 1.1.1-1ubuntu0 [273 kB]
Fetched 666 kB in 0s (964 kB/s)    
Selecting previously unselected package libconfuse-common.
(Reading database ... 26150 files and directories currently installed.)
Unpacking libconfuse-common (from .../libconfuse-common_2.7-4_all.deb) ...
Selecting previously unselected package libconfuse0.
Unpacking libconfuse0 (from .../libconfuse0_2.7-4_amd64.deb) ...
Selecting previously unselected package libapr1.
Unpacking libapr1 (from .../libapr1_1.4.6-1_amd64.deb) ...
Selecting previously unselected package libganglia1.
Unpacking libganglia1 (from .../libganglia1_3.1.7-2ubuntu1_amd64.deb) ...
Selecting previously unselected package ganglia-monitor.
Unpacking ganglia-monitor (from .../ganglia-monitor_3.1.7-2ubuntu1_amd64.deb) ...
Selecting previously unselected package python-support.
Unpacking python-support (from .../python-support_1.0.14ubuntu2_all.deb) ...
Selecting previously unselected package python-beaker.
Unpacking python-beaker (from .../python-beaker_1.5.4-4+squeeze1build0.12.04.1_all.deb) ...
Selecting previously unselected package python-lockfile.
Unpacking python-lockfile (from .../python-lockfile_1%3a0.8-2ubuntu1_all.deb) ...
Selecting previously unselected package python-daemon.
Unpacking python-daemon (from .../python-daemon_1.5.5-1ubuntu1_all.deb) ...
Selecting previously unselected package python-webob.
Unpacking python-webob (from .../python-webob_1.1.1-1ubuntu0_all.deb) ...
Processing triggers for ureadahead ...
Processing triggers for man-db ...
Setting up libconfuse-common (2.7-4) ...
Setting up libconfuse0 (2.7-4) ...
Setting up libapr1 (1.4.6-1) ...
Setting up libganglia1 (3.1.7-2ubuntu1) ...
Setting up ganglia-monitor (3.1.7-2ubuntu1) ...
Adding system user: ganglia.
Starting Ganglia Monitor Daemon: gmond.
Setting up python-support (1.0.14ubuntu2) ...
Setting up python-beaker (1.5.4-4+squeeze1build0.12.04.1) ...
Setting up python-lockfile (1:0.8-2ubuntu1) ...
Setting up python-daemon (1.5.5-1ubuntu1) ...
Setting up python-webob (1.1.1-1ubuntu0) ...
Processing triggers for libc-bin ...
ldconfig deferred processing now taking place
Processing triggers for python-support ...

.......

ubuntu@ip-10-245-25-28:~$ cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/Bootstrap-Wizard.git; cd ~
Cloning into 'Bootstrap-Wizard'...
remote: Counting objects: 120, done.
remote: Compressing objects: 100% (105/105), done.
remote: Total 120 (delta 45), reused 85 (delta 10)
Receiving objects: 100% (120/120), 290.47 KiB | 430 KiB/s, done.
Resolving deltas: 100% (45/45), done.

### STEP 4 - Run "configure" again, to ensure that all dependencies are installed:

ubuntu@ip-10-245-25-28:~$ ~/cbtool/configure Checking for Cloud Rapid Experimentation Analysis and Toolkit dependencies on this node.........

Checking passwordless sudo for the user "ubuntu" .....Passwordless sudo checked OK

Checking git version.....1.7.9.5 >= 1.6.0 OK

Checking bootstrap version.....1.0.0 >= 1.0.0 OK

Checking EC2 python bindings (boto) version.....2.2.2 >= 2.1.8 OK

Checking d3 version.....1.0.0 >= 1.0.0 OK

Checking gmond version.....3.1 >= 3.0 OK

Checking MongoDB version.....2.2.2 >= 2.0.0 OK

Checking custom gmetad version.....1.0.0 >= 1.0.0 OK

Checking netcat (openbsd) version.....1.9 >= 1.6 OK

Checking OpenStack python bindings (novaclient) version.....2.10.0.57.02090.72 >= 2.2.5 OK

Checking MongoDB python bindings version.....2.3 >= 2.1.1 OK

Checking OMAPI python bindings (boto) version.....0.3 >= 0.2 OK

Checking python-beaker library version..... (any)

Checking python-daemon library version.....1.5.5 >= 1.5.1 OK

Checking for python-setuptools.....done.

Checking python-twisted library version.....11.1.0 >= 8.0.0 OK

Checking python-webob library version..... (any)

Checking Redis version.....2.6.9 >= 2.5.0 OK

Checking Redis python bindings version.....2.7.1 >= 2.6.0 OK

Checking rsync version.....3.0.9 >= 2.6 OK

Checking rsyslog version.....5.8.6 >= 4.6.0 OK

Checking GNU screen version.....4.00.034 >= 4.0 OK

Checking wizard version.....1.0.0 >= 1.0.0 OK

### STEP 5 - Create a personal copy of the configuration file to be used on experiments:

cp ~/cbtool/configs/cloud_definitions.txt ~/cbtool/configs/${LOGNAME}_cloud_definitions.txt

### STEP 6 - Copy the private key file used to access the VMs through passwordless SSH to the appropriate directory:

cp ~/id_rsa ~/cbtool/credentials