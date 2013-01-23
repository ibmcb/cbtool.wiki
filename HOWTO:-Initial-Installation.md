Here the steps to install the tool are shown. These were extracted from an actual installation done on an Ubuntu VM on Amazon EC2. Please make sure that you execute *all* the steps:

### STEP 0 - Before starting, make sure that some specific packages are installed
RHEL
* It is a good idea add the EPEL repository (e.g., sudo rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm) as an additional source of packages
* sudo yum install git make gcc python-setuptools python-setuptools python-daemon python-twisted-web python-webob python-beaker nc screen ganglia-gmond ganglia-gmond-python

Ubuntu
* sudo apt-get install git make gcc python-setuptools python-setuptools python-daemon python-twisted-web python-webob python-beaker netcat-openbsd screen ganglia-monitor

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

ubuntu@ip-10-245-25-28:~/cbtool$ cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/d3.git; cd ~

ubuntu@ip-10-245-25-28:~/cbtool$ cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/d3.git; cd ~

ubuntu@ip-10-245-25-28:~$ cd /home/ubuntu/cbtool//3rd_party; wget http://fastdl.mongodb.org/linux/mongodb-linux-x86_64-2.2.2.tgz; tar -zxf mongodb-linux-*.tgz; cd mongodb-linux-*; sudo cp bin/* /usr/bin; cd ~

ubuntu@ip-10-245-25-28:~$ sudo apt-get install ganglia-monitor python-webob python-daemon python-beaker

.......

ubuntu@ip-10-245-25-28:~$ cd /home/ubuntu/cbtool//3rd_party; git clone https://github.com/ibmcb/Bootstrap-Wizard.git; cd ~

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