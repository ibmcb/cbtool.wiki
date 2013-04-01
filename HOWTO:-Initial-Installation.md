Here the steps to install the tool are shown. These were extracted from an actual installation done on an Ubuntu VM on Amazon EC2. Please make sure that you execute *all* the steps:

### STEP 0 - Before starting, make sure that some specific packages are installed
RHEL
* It is a good idea add the EPEL repository (e.g., sudo rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm) as an additional source of packages
* sudo yum install git make gcc python-setuptools python-devel python-daemon python-twisted-web python-webob python-beaker nc screen ganglia-gmond R ganglia-gmond-python libvirt-python net-snmp-python ntp

Ubuntu
* sudo apt-get install git make gcc python-setuptools python-dev python-daemon python-twisted-web python-webob python-beaker netcat-openbsd screen ganglia-monitor r-base-core python-libvirt libsnmp-python ntp

Common (both Ubuntu and RHEL)
* The package python-setuptools will install the easy_install tool. Use it to install some extra dependencies:
easy_install redis pymongo boto setuptools-git python-novaclient

Please make sure that the user that you selected can perform passwordless sudo (if not please edit the sudoers file) and make sure that the line that says ```#Defaults    requiretty``` on the sudoers file is commented out.

### STEP 1 - Clone the git repository:
![git clone](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/initial_git_clone.png)

### STEP 2 - Run the CBTOOL's "configure" utility:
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

![run configure final](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/final_configure_run.png)

### STEP 5 - Create a personal copy of the configuration file to be used on experiments:

cp ~/cbtool/configs/cloud_definitions.txt ~/cbtool/configs/${LOGNAME}_cloud_definitions.txt

### STEP 6 - Copy the private key file used to access the VMs through passwordless SSH to the appropriate directory:

cp ~/id_rsa ~/cbtool/credentials