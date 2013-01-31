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

<table align="center">
  <tr>
    <th>Type</th>
    <th>Topology</th>
    <th>Profiles</th>
    <th>Data Generation</th>
    <th>Load Generator</th>
    <th>Load Level</th>
    <th>Reported Metrics</th>
    <th>Authors</th>
    <th>Status</th>
  </tr>
  <tr>
    <td>DayTrader<sup>1</sup></th>
    <td align="center"><p>1Xclient_daytrader</p> <p>V</p> <p>1xWAS</p> <p>V</p> <p>1XDB2</p></td>
    <td>single ("default")</td>
    <td>Pre-generated</td>
    <td>iwlengine</td>
    <td>Number of simultaneous clients</td>
    <td>Latency and Throughput</td>
    <td>Marcio Silva, Michael Hines</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>Tradelite<sup>2</sup></th>
    <td align="center"><p>1Xclient_tradelite</p> <p>V</p> <p>1xWAS</p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>iwlengine</td>
    <td>Number of simultaneous clients</td>
    <td>Latency and Throughput</td>
    <td>Marcio Silva, Scott Trent</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>LOST<sup>3</sup></th>
    <td align="center"><p>1Xclient_lost</p> <p>V</p> <p>1xlostfront</p> <p>V</p> <p>1Xlostback</p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>autobench</td>
    <td>Number of simultaneous clients</td>
    <td>Latency and Throughput</td>
    <td>Michael Hines</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>Hadoop<sup>4</sup></th>
    <td align="center"><p>1Xhadoopmaster</p> <p>V</p> <p>3xhadoopslave</p></td>
    <td>terasort</td>
    <td>Generated once during deployment</td>
    <td>terasort</td>
    <td>Size of the dataset to be sorted</td>
    <td>Latency</td>
    <td>Marcio Silva, Yoonseo Choi</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>netperf<sup>5</sup></th>
    <td align="center"><p>1Xnetclient</p> <p>V</p> <p>1xnetserver</p></td>
    <td><p>TCP_STREAM</p><p>TCP_MAERTS</p><p>TCP_RR</p><p>TCP_CC</p><p>TCP_CRR</p><p>UDP_STREAM</p><p>UDP_RR</p></td>
    <td>N/A</td>
    <td>netperf</td>
    <td>N/A</td>
    <td>Latency, Throughput and Bandwidth</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>coremark<sup>6</sup></th>
    <td align="center"><p>1Xcoremark</p></td>
    <td>single ("default")</td>
    <td>N/A</td>
    <td>coremark</td>
    <td>Number of operations to be executed</td>
    <td>Latency, Throughput</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>filebench<sup>8</sup></th>
    <td align="center"><p>1Xfilebench</p></td>
    <td><p>fileserver</p><p>oltp_noism</p><p>varmail</p><p>videoserver</p><p>webproxy</p></td>
    <td>Generated for each new load level</td>
    <td>filebench</td>
    <td>N/A</td>
    <td>Latency, Throughput</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>ddgen<sup>8</sup></th>
    <td align="center"><p>1Xddgen</p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>dd</td>
    <td>Number of blocks written</td>
    <td>Bandwidth</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
  </tr>
  <tr>
    <td>SPECWeb<sup>9</sup></th>
    <td align="center"><p>1Xclient_specweb</p> <p>V</p> <p>1xspecwebfront</p> <p>V</p> <p>1Xspecwebback</p></td>
    <td>single ("default")</td>
    <td>Pre-generated</td>
    <td>specweb</td>
    <td>TBD</td>
    <td>Latency and Throughput</td>
    <td>Michael Hines</td>
    <td>Completed</td>
  </tr>
    <td>SPECJbb<sup>10</sup></th>
    <td align="center"><p>1Xspecjbb</p></p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>specjbb</td>
    <td>TBD</td>
    <td>Latency and Throughput</td>
    <td>Marcio Silva, Michael Dawson</td>
    <td>Completed</td>
  </tr>
  </tr>
    <td>nullworkload<sup>10</sup></th>
    <td align="center"><p>1Xtinyvm</p></p></td>
    <td>single ("default")</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
  </tr>
  </tr>
</table>