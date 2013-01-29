Here the steps to install the tool are shown. These were extracted from an actual installation done on an Ubuntu VM on Amazon EC2. Please make sure that you execute *all* the steps:

### STEP 0 - Before starting, make sure that some specific packages are installed
RHEL
* It is a good idea add the EPEL repository (e.g., sudo rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm) as an additional source of packages
* sudo yum install git make gcc python-setuptools python-setuptools python-daemon python-twisted-web python-webob python-beaker nc screen ganglia-gmond ganglia-gmond-python

Ubuntu
* sudo apt-get install git make gcc python-setuptools python-setuptools python-daemon python-twisted-web python-webob python-beaker netcat-openbsd screen ganglia-monitor

Please make sure that the user that you selected can perform passwordless sudo and make sure that the line that says ```#Defaults    requiretty``` on the sudoers file is commented out.

### STEP 1 - Clone the git repository:
![git clone](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/initial_git_clone.png)

### STEP 2 - Run the tool's "configure" utility:
![first configure run](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/first_configure_run.png)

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