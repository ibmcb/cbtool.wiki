### Openstack
* The CBTOOL Orchestrator Node (ON) is supposed to have network access to both the nova API endpoints and to the instantiated VMs (once created), through their fixed IP addresses.

* Pieces of information needed for your [private configuration file] (https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q5):

   a) IP address for the nova API endpoint (OSK_ACCESS) **If the URL is reachable through a hostname that contains dashes (-), please replace those with the word \_dash_**. For instance, OSK_ACCESS=http://my-cloud-controller.mycloud.com:5000/v2.0/ should be rewritten as OSK_ACCESS=http://my_dash_cloud_dash_controller.mycloud.com:5000/v2.0/

   b) API username, password and tenant name (OSK_CREDENTIALS). **If HTTPS access is required**, then the parameter should be user-password-tenant-cacert (path to certificate) instead of simply user-password-tenant.

   c) The name of an already existing security group, obtained with ```nova secgroup-list``` (OSK_SECURITY_GROUPS)

   d) The name of an already existing Region (usually, just "RegionOne" OSK_INITIAL_VMCS

   e) The name of user already existing on the VM images that CBTOOL will use to login on these (OSK_LOGIN)

   f) The name of an already existing network, obtained with the command ```nova network-list``` (OSK_NETNAME).

* **IMPORTANT: In the most current version of the code, SSH key pairs are automatically created and managed by CBTOOL.** If you insist in using your own keys, then there are two additional parameters that will require changes:

   I) Create a new SSH key with the command ```nova keypair-add cbkey``` and add the output to a file in ~/cbtool/credentials/cbkey, taking care of setting the file permissions with chmod 600 (OSK_KEY_NAME)

   II) Just repeat the key name from item I). [It is complicated :-)](https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q12) (OSK_SSH_KEY_NAME), [but it can be a lot more than really complicated :-)](https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Machines#wiki-ssh) (it depends mostly on your cloud's capabilities and configurations).

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)

### Amazon EC2
* The CBTOOL Orchestrator Node (ON) is supposed to have network access to both the EC2 API and to the instantiated VMs (once created), through their **private** IP addresses.

* Pieces of information needed for your [private configuration file (https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q5) :

   a) AWS access key (EC2_ACCESS)

   b) EC2 security group (EC2_SECURITY_GROUPS)

   c) AWS secret key (EC2_CREDENTIALS)
      
   d) EC2 Region, being the default us-east-1 (EC2_INITIAL_VMCS)

   e) The name of user already existing on the VM images that CBTOOL will use to login on these (EC2_LOGIN)

* **IMPORTANT: On the most current version of the code, SSH key pairs are automatically created and managed by CBTOOL.** If you insist in using your own keys, then there are two additional parameters that will require changes:

   I) Create a new key pair on EC2 (e.g., cbkey) and download the private key file to ~/cbtool/credentials/ (don't forget to chmod 600) (EC2_KEY_NAME)

   II) Just repeat the key name from item I). [It is complicated :-)](https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q12) (EC2_SSH_KEY_NAME), [but it can be a lot more than really complicated :-)](https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Machines#wiki-ssh) (it depends mostly on your cloud's capabilities and configurations).

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)

### CloudStack

TBD

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)

### VMware vCloud Director

TBD

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)

### Parallel Libvirt Manager

TBD

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)

#### Parallel Docker Manager

* The CBTOOL Orchestrator Node (ON) is supposed to have network access to all Docker daemons running on each Host.

* CBTOOL will attempt to SSH into the running Docker instances. This will require an image that has a running SSH daemon ready, such as https://hub.docker.com/r/phusion/baseimage/.

* If multiple Docker hosts are used, make sure that the containers can communicate through the (Docker) overlay network (https://docs.docker.com/engine/userguide/networking/get-started-overlay/).

* Pieces of information needed for your [private configuration file (https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q5) :

   a) Comma-separated connection URLs in the format tcp://<IP>:<PORT) (PDM_ACCESS)

   b) A "Docker Region", for now just set as "world" (PDM_INITIAL_VMCS)

   c) Docker network name (PDM_NETNAME)

   d) The name of user already existing on the Docker images that CBTOOL will use to login on these (PDM_LOGIN)

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)

#### Google Compute Engine

* Execute gcloud auth login --no-launch-browser. This command will output an URL that has to be accessed from a browser. It will produce an authentication string that has to be pasted back on the command’s prompt.

* Execute gcloud config set project YOUR-PROJECT-ID, where YOUR-PROJECT-ID is the ID of the project.

* Test the success of the configuration authentication by running a command such as gcloud compute machine-types list.

* Pieces of information needed for your [private configuration file (https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q5) :

   a) The project name where instances will be effectively run, and the project name that houses the images. Both as a comma-separated string pair (this can be obtained with "gcloud info") (GCE_ACCESS)
      
   b) Google Compute Engine Region, the default being us-east1-b (GCE_INITIAL_VMCS)

   e) The name of user already existing on the VM images that CBTOOL will use to login on these (GCE_LOGIN)

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)

### SoftLayer

* The CBTOOL Orchestrator Node (ON) is supposed to have network access to both the Softlayer API and to the instantiated VMs (once created), through their **backend** IP addresses.

* Pieces of information needed for your [private configuration file (https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q5) :

   a) Username and API key (SLR_CREDENTIALS)
      
   b) SoftLayer DataCenter, the default being dal05 (SLR_INITIAL_VMCS)

   e) The name of user already existing on the VM images that CBTOOL will use to login on these (SLR_LOGIN)

* **IMPORTANT: On the most current version of the code, SSH key pairs are automatically created and managed by CBTOOL.** If you insist in using your own keys, then there are two additional parameters that will require changes:

   I) Create a new key pair on SoftLayer (e.g., cbkey) and download the private key file to ~/cbtool/credentials/ (don't forget to chmod 600) (SLR_KEY_NAME)

   II) Just repeat the key name from item I). [It is complicated :-)](https://github.com/ibmcb/cbtool/wiki/FAQ#wiki-q12) (SLR_SSH_KEY_NAME), [but it can be a lot more than really complicated :-)](https://github.com/ibmcb/cbtool/wiki/DOC:-Virtual-Machines#wiki-ssh) (it depends mostly on your cloud's capabilities and configurations).

#### NEXT STEP: Proceed to the section [Preparing a VM to be used with CBTOOL on a real cloud] (https://github.com/ibmcb/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)