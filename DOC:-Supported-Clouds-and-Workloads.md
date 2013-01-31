CBTOOL is organized as an extensible framework. In order to make it flexible and extensible, each cloud infrastructure management platform (cloud manager, or simply "cloud") and application (workload or benchmark) has a self-contained adapter. The framework is responsible for providing basic common services, such as distributed state management, structured data sharing and message passing.

A new "cloud adapter" can be implemented in a single file with approximately 600 lines of python code, allowing cloud specialists to also extend CloudBench incrementally. No changes to the main source code are needed.

A new _Virtual Application_ type is typically implemented in approximately 150 lines of shell script code: the only function of the scripts is to tell CloudBench how to setup and start (e.g., run a binary) the VApp’s components. No changes in core code are required. 

This "layered" architecture is shown here:

![Architecture Layer](https://raw.github.com/ibmcb/cbtool/master/docs/figures/cbtool_architecture.png)

### Supported Clouds

<table>
  <tr>
    <th>Cloud</th>
    <th>Model Identifier (in CBTOOL)</th>
    <th>Access Method</th>
    <th>Authors</th>
    <th>Status</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>Parallel Libvirt Manager</td>
    <td>plm</td>
    <td>Native python client (libvirt)</td>
    <td>Marcio Silva, Michael Hines</td>
    <td>Testing</td>
    <td>None</td>
  </tr>
  <tr>
    <th>Amazon Elastic Compute Cloud</th>
    <td>ec2</td>
    <td>Native python client (boto)</td>
    <td>Marcio Silva, Michael Hines</td>
    <td>Completed</td>
    <td>None</td>
  </tr>
  <tr>
    <td>OpenStack</td>
    <td>osk</td>
    <td>Native python client (python nova)</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
    <td>None</td>
  </tr>
  <tr>
    <td>IBM Smart Cloud Provisioning</td>
    <td>scp</td>
    <td>XML-RPC with a deployed daemon</td>
    <td>Michael Hines</td>
    <td>Completed</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Simulated Cloud</td>
    <td>sim</td>
    <td>None</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
    <td>Simulated cloud just creates objects on the Object Store. It is used for debugging/development.</td>
  </tr>
</table>

### Supported Virtual Applications

<table>
  <tr>
    <th>Type</th>
    <th>Topology          </th>
    <th>Profiles</th>
    <th>Data Generation</th>
    <th>Load Generator</th>
    <th>Load Level</th>
    <th>Reported Metrics</th>
    <th>Authors</th>
    <th>Status</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>DayTrader</th>
    <td><p> 1 X client_daytrader </p> <p>V</p> 1 x WAS <p>V</p> 1 X DB2</td>
    <td>only one ("default")</td>
    <td>Pre-generated</td>
    <td>iwlengine</td>
    <td>number of simultaneous clients</td>
    <td>Latency and Throughput</td>
    <td>Marcio Silva, Michael Hines</td>
    <td>Completed</td>
    <td><p>Requires proprietary IBM software (WAS, DB2 and iwlengine).</p> <p>Datafiles can be placed on ramdisk by setting the parameter "DB2_ON_RAMDISK = $True".</p> <p> A load balancer with "N" was VMs can be added by setting the parameter "SUT = 1_x_client_daytrader->1_x_lb->N_x_was->1_x_db2" </p> </td>
  </tr>
  </tr>
</table>