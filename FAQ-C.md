## Conceptual

**CQ1**: <a name="cq1"/>What are the differences between a _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS)?

CA1: You can deploy multiple instances of _Virtual Application_ (VApps) in "immediate" mode by typing the command ```aiattach <vapp type>``` on CBTOOL's CLI. It is useful if you want to deploy a fixed number _Virtual Applications_ and then collect data on the VApp's application performance. A VApp deployed explicitly will run until you remove it. _Virtual Application Submitters_ (VAppS), on other side, keep deploying _Virtual Applications_, running it for a specified time, and then removing it. Please take a look at the [CBTOOL Key Concepts] (https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts-and-Objects) 

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#cq)

***

**CQ2**: <a name="cq2"/>The documentation refers to _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS), but on CBTOOL's CLI, messages and commands keep referring to _Application Instance_ (AI) and _Application Instance Deployment Request Submitter_ (AIDRS).

CA2: For "historical" reasons, the code still uses the "old" nomenclature (it will be changed someday). For now, just keep in mind:

_Virtual Application_ (VApp) = _Application Instance_ (AI)

_Virtual Application Submitter_ (VAppS) = _Application Instance Deployment Request Submitter_ (AIDRS)

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#cq)

***

**CQ3**: <a name="cq3"/>Reading [here](https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts-and-Objects) and [here](https://github.com/ibmcb/cbtool/wiki/DOC:-Configuration-Objects), I understand that there are in fact **two** ways to alter an attribute on an _Object_: (a) by changing my private cloud configuration file or (b) by issuing ```cldalter```, ```rolealter```, ```typealter``` and ```patternalter``` commands on the CLI. That is a tiny bit confusing. Are there any guidelines on when to use (a) or (b)?

CA3: While **any** [_Object_](https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts-and-Objects) could be changed by adding overriding attributes on your [private configuration file] (https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2), we believe that it is a "best practice" to alter any parameters on the [_Configuration (Global) Objects_](https://github.com/ibmcb/cbtool/wiki/DOC:-Configuration-Objects) that refer to your particular environment in your [private configuration file] (https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2), but alter any parameter on objects that refer to any _VM_, _VApp_ or _VAppS_ directly on the CLI or API (i.e., directly on the _Object Store_). It means that any experiment trace file submitted to CBTOOL should explicitly include the command to alter these _Configuration Objects_, increasing the reproducibility of your experiment, should you send it to another person to be re-run. The following table summarizes it, with some examples:

<table align="center" font size="2">
  <tr>
    <th>Configuration Object</th>
    <th>Altering method</th>
    <th>Example</th>
    <th>Comment</th>
  </tr>
  <tr>
    <td>[OBJECTSTORE]</td>
    <td>private configuration file</td>
    <td><p>[OBJECTSTORE]</p><p>...</p><p>PORT = 10000</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[LOGSTORE]</td>
    <td>private configuration file</td>
    <td><p>[LOGSTORE]</p><p>...</p><p>VERBOSITY = 5</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[METRICSTORE]</td>
    <td>private configuration file</td>
    <td><p>[METRICSTORE]</p><p>...</p><p>DATABASE = mymetrics</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
    <td>[SPACE]</td>
    <td>private configuration file</td>
    <td><p>[SPACE]</p><p>...</p><p>STORES_WORKING_DIR = /home/$MAIN_USERNAME/stores</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[TIME]</td>
    <td>private configuration file</td>
    <td><p>[TIME]</p><p>...</p><p>STORES_WORKING_DIR = /home/$MAIN_USERNAME/stores</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[VMC_DEFAULTS]</td>
    <td>private configuration file</td>
    <td><p>[VMC_DEFAULTS]</p><p>...</p><p>DISCOVER_HOSTS = $True</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[VM_DEFAULTS]</td>
    <td>CLI/API or experiment trace file</td>
    <td>cldalter vm_defaults run_generic_scripts=false</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[VM_TEMPLATES]</td>
    <td>private configuration file (cloud-specific)</td>
    <td><p>[VM_TEMPLATES : OSK_CLOUDCONFIG]</p><p>...</p><p>HADOOPMASTER = size:m1.small, imageid1:cloudbench_root</p><p>...</p><p>[VM_TEMPLATES : EC2_CLOUDCONFIG]</p><p>...</p><p>HADOOPMASTER = size:m1.large, imageid1:ami-b3e44dda</p><p>...</p></td></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[AI_DEFAULTS]</td>
    <td>CLI/API or experiment trace file</td>
    <td>cldalter ai_defaults attach_parallelism=5</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[AI_TEMPLATES]</td>
    <td>CLI/API or experiment trace file</td>
    <td>typealter daytrader db2_on_ramdisk=true</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[AIDRS_DEFAULTS]</td>
    <td>CLI/API or experiment trace file</td>
    <td>cldalter aidrs_defaults daemon_parallelism=100</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[AIDRS_TEMPLATES]</td>
    <td>CLI/API or experiment trace file</td>
    <td>patternalter simplenw iait=10</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  </tr>
</table>

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#cq)

***

**CQ4**: <a name="cq4"/> I want to deploy a single _VM_ or single _Virtual Application_ with different parameters (i.e., I don't want to alter the parameters for **all** subsequent VMs or _VApps_, but for the **one**). How can I do that?

CA4: As [previously discussed](https://github.com/ibmcb/cbtool/wiki/FAQ-C#wiki-cq3) the value of a given parameter for an [_Object_](https://github.com/ibmcb/cbtool/wiki/DOC:-Key-Concepts-and-Objects) (e.g., _VMs_, _VApps_) is read just once if defined on the [private configuration file] (https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq2) (during the initial execution of CBTOOL with ```--soft_reset``` or ```--hard_reset``` parameters). If a particular parameter has to be changed after a reset, the only option is the use of the ```cldalter``` (or its _Object_-specific versions, ```rolealter``` for _VMs_, ```typealter``` for _VApp_s and ```patternalter``` for _VAppS_s) to change a parameter directly on the [_Object Store_](https://github.com/ibmcb/cbtool/wiki/DOC:-Configuration-Objects). 

Both of these methods for parameter value change can become a problem if your experiment requires that "just the next _VApp" needs to be deployed with different parameters. To this end, you can dynamically override the parameters defined on the _Object Store_ with different values for a single _VM_ or _VApp_ deployment only.

For instance, if the objective is to deploy just a single _VM_, with the role ```tinyvm```, attached to a 10 GB volume mounted on the directory ```/my_data_dir```, there are specific parameters on the CLI commands or API calls that can be employed:

* CLI: ```vmattach tinyvm auto empty default none cloud_vv=10,data_dir=/my_data_dir``` (where the parameters ```auto empty default none``` are kept as defaults)
* API: ```apiconn.vmattach(<CLOUDNAME>, "tinyvm", temp_attr_list = "cloud_vv=10,data_dir=/my_data_dir")```

In case of the _Virtual Applications_, it is possible to alter parameters applicable to both the whole _VApp_ or to specific _VMs_ within a given _VApp_.
For instance, to deploy of _VApp_ of the ```open_daytrader``` type, with a load balancer, and with a 10 GB volume only for the _VM_ with role ```mysql```, the CLI and API invocations are described as follows:

* CLI: ```aiattach open_daytrader default default none none none load_balancer=true,mysql_cloud_vv=10,mysql_data_dir=/mysqldata``` (where the parameters ```default default none none none``` are kept as defaults).
* API: ```apiconn.appattach(<CLOUDNAME>, "open_daytrader", temp_attr_list = "load_balancer=true,mysql_cloud_vv=10,mysql_data_dir=/mysqldata")```

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#cq)

***

**CQ5**: <a name="cq5"/>In the [USER-DEFINED] section of many clouds (e.g., OpenStack, Amazon EC2) there are two attributes relating to SSH keys (e.g., OSK_KEY_NAME and OSK_SSH_KEY_NAME for OpenStack). This seems confusing. What exactly are these?

CA5: **UPDATE: CBTOOL can now automatically create SSH keys. A typical user will not have to deal with these complexities anymore.**

Let's use OpenStack (OSK) as an example. The OSK_KEY_NAME is the name of the (public) key that will be "injected" on an image before it is booted. For instance, in OpenStack, the key is normally injected in ```/root/.ssh/authorized_keys```, allowing a user to login on a VM after the boot as root. This attribute refers to a key that is managed directly by the OpenStack cloud.

On other hand, OSK_SSH_KEY_NAME is the name of the key used to login on a VM as the user (non-root) specified by OSK_LOGIN. This key will not (necessarily) be injected on the image. It is expected that the key and username specified by OSK_SSH_KEY_NAME and OSK_LOGIN are pre-defined on the VM. These attributes are not managed (or known at all) by the OpenStack cloud.

[Back](https://github.com/ibmcb/cbtool/wiki/FAQ#cq)

