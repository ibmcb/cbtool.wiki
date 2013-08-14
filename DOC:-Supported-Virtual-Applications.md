<table align="center">
<caption><font size="6">Transactional Virtual Applications</font></caption>
  <tr>
    <th>Type</th>
    <th>Topology</th>
    <th>Profiles</th>
    <th>Data Generation</th>
    <th>Load Generator</th>
    <th>Load Level</th>
    <th>Reported Metrics</th>
    <th>Authors</th>
  </tr>
  <tr>
    <td>DayTrader<sup>1</sup></td>
    <td align="center"><p>1Xclient_daytrader</p> <p>V</p> <p>1xWAS</p> <p>V</p> <p>1XDB2</p></td>
    <td>single ("default")</td>
    <td>Pre-generated</td>
    <td>iwlengine</td>
    <td>Number of simultaneous clients</td>
    <td><p>Latency</p><p>Throughput</p></td>
    <td>Marcio Silva, Michael Hines</td>
  </tr>
  <tr>
    <td>Tradelite<sup>2</sup></td>
    <td align="center"><p>1Xclient_tradelite</p> <p>V</p> <p>1xWAS</p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>iwlengine</td>
    <td>Number of simultaneous clients</td>
    <td><p>Latency</p><p>Throughput</p></td>
    <td>Marcio Silva, Scott Trent</td>
  </tr>
  <tr>
    <td>LOST<sup>3</sup> (DEPRECATED) </td>
    <td align="center"><p>1Xclient_lost</p> <p>V</p> <p>1xlostfront</p> <p>V</p> <p>1Xlostback</p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>autobench</td>
    <td>Number of simultaneous clients</td>
    <td><p>Latency</p><p>Throughput</p></td>
    <td>Michael Hines</td>
  </tr>
  <tr>
    <td>SPECWeb<sup>4</sup>  (DEPRECATED) </td>
    <td align="center"><p>1Xclient_specweb</p> <p>V</p> <p>1xspecwebfront</p> <p>V</p> <p>1Xspecwebback</p></td>
    <td>single ("default")</td>
    <td>Pre-generated</td>
    <td>specweb</td>
    <td>TBD</td>
    <td><p>Latency</p><p>Throughput</p></td>
    <td>Michael Hines</td>
  </tr>
  <tr>
    <td>SPECJbb<sup>5</sup></td>
    <td align="center"><p>1Xspecjbb</p></p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>specjbb</td>
    <td>TBD</td>
    <td>Latency and Throughput</td>
    <td>Marcio Silva, Michael Dawson</td>
  </tr>
  </tr>
</table>

Comments: 

1 (Daytrader)
* [DayTrader](https://cwiki.apache.org/GMOxDOC20/daytrader.html) is a benchmark application built around the paradigm of an online stock trading system. It has 3 tiers, a client VM, generating requests, a WAS VM as the application server and a DB2 VM as the database backend.
* The application performance is reported by the _Load Generator_ process running on the client VM - [iwlengine](http://www-01.ibm.com/software/awdtools/studioworkloadsimulator/library/) - at the end of an execution with each load level (the execution runs for the duration specified by the load duration).
* Daytrader has two pre-generated database sizes: 400 MB, by setting the attribute "TRADEDB_SIZE = small" and 6 GB, by setting the attribute "TRADEDB_SIZE = large".
* When using the "large" database, the number of users and quotes on the database can be increase by changing the attributes "NR_QUOTES=6000000" (default is 40000) and "NR_USERS=3000000" (default is 15000)
* The database can be placed on a ramdisk inside the DB2 VM, by setting the attribute "DB2_ON_RAMDISK = $True"
* Daytrader can be used in "scale-out" mode, by having a load balancer in front of multiple WAS VMs. To do so, changing the attribute "LOAD_BALANCER = $True". The number of WAS VMs can the be controlled by changing the attribute "SUT=client_daytrader->3_x_was->db2
* The Daytrader application is currently NOT publicly available.

2 (Tradelite)
* Tradelite uses the same "DayTrader" application and the same _Load Generator_ process (iwlengine) as the above Virtual Application.
* Contrary to the DayTrader Virtual Application, the database is rebuilt each time a new load level is selected, using the default configurations on application.
* Usually Tradelite uses a [Derby](http://db.apache.org/derby/) database, running co-located within the WAS VM. A 3rd tier, containing an actual DB2 database running on a separate VM can be added by setting the attribute "SUT=client_tradelite->was->db2"
* The Tradelite application is currently NOT publicly available.

3 (LOST)
* LOST stands for (IBM) "LTC Online Store Test". It is basically a 3-tier LAMP (Linux Apache MySQL PHP) stack that simulates and on-line store.
* The whole setup is controlled by [autobench](http://www.xenoclast.org/autobench/) to start/stop the Apache server running on lostfront VM and MySQL server running on the lostback VM. It means that whenever a load level is changed by CBTOOL, both Apache and MySQL are restarted. We are looking into change this behavior.
* The application performance is not reported by the _Load Generation_ process. It has to be collected, at regular intervals, from Apache and MySQL.

4 (SPECWeb)
* SPECWeb is a 3-tier application, with a client VM, generating requests, a web server VM and "backend emulator" VM.
* The application performance is not reported by the _Load Generation_ process. It has to be collected, at regular intervals, from Apache running in the specwebfront VM.
* A modified version of the SPECWeb benchmark is used for this Virtual Application, which runs only on 32-bit VMs.

5 (SPECJbb)
* TBA

<table align="center">
<caption><font size="6">Big Data Virtual Applications</font></caption>
  <tr>
    <th>Type</th>
    <th>Topology</th>
    <th>Profiles</th>
    <th>Data Generation</th>
    <th>Load Generator</th>
    <th>Load Level</th>
    <th>Reported Metrics</th>
    <th>Authors</th>
  </tr>
  <tr>
    <td>Hadoop<sup>6</sup></td>
    <td align="center"><p>1Xhadoopmaster</p> <p>V</p> <p>3xhadoopslave</p></td>
    <td>terasort</td>
    <td>Generated once during deployment</td>
    <td>terasort</td>
    <td>Size of the dataset to be sorted</td>
    <td>Latency</td>
    <td>Marcio Silva, Yoonseo Choi</td>
  </tr>
  </tr>
</table>

Comments:

6 (Hadoop)
* TBA

<table align="center">
<caption><font size="6">HPC Virtual Applications</font></caption>
  <tr>
    <th>Type</th>
    <th>Topology</th>
    <th>Profiles</th>
    <th>Data Generation</th>
    <th>Load Generator</th>
    <th>Load Level</th>
    <th>Reported Metrics</th>
    <th>Authors</th>
  </tr>
  <tr>
    <td>HPCC<sup>7</sup></td>
    <td align="center"><p>1Xfen_hpc</p> <p>V</p> <p>3xcn_hpc</p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>hpcc</td>
    <td>N/A</td>
    <td><p>Latency</p><p>Throughput</p><p>Bandwidth</p></td>
    <td>Marcio Silva, Diego Gallo</td>
  </tr>
  </tr>
</table>

Comments:
 
7 (HPCC)
* TBA

<table align="center">
<caption><font size="6">Synthetic Virtual Applications</font></caption>
  <tr>
    <th>Type</th>
    <th>Topology</th>
    <th>Profiles</th>
    <th>Data Generation</th>
    <th>Load Generator</th>
    <th>Load Level</th>
    <th>Reported Metrics</th>
    <th>Authors</th>
  </tr>
  <tr>
    <td>netperf<sup>8</sup></td>
    <td align="center"><p>1Xnetclient</p> <p>V</p> <p>1xnetserver</p></td>
    <td><p>TCP_STREAM</p><p>TCP_MAERTS</p><p>TCP_RR</p><p>TCP_CC</p><p>TCP_CRR</p><p>UDP_STREAM</p><p>UDP_RR</p></td>
    <td>N/A</td>
    <td>netperf</td>
    <td>N/A</td>
    <td><p>Latency</p><p>Throughput</p><p>Bandwidth</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>coremark<sup>9</sup></td>
    <td align="center"><p>1Xcoremark</p></td>
    <td>single ("default")</td>
    <td>N/A</td>
    <td>coremark</td>
    <td>Number of operations to be executed</td>
    <td>Latency, Throughput</td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>filebench<sup>10</sup></td>
    <td align="center"><p>1Xfilebench</p></td>
    <td><p>fileserver</p><p>oltp_noism</p><p>varmail</p><p>videoserver</p><p>webproxy</p></td>
    <td>Generated for each new load level</td>
    <td>filebench</td>
    <td>N/A</td>
    <td>Latency, Throughput</td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>ddgen<sup>11</sup></td>
    <td align="center"><p>1Xddgen</p></td>
    <td>single ("default")</td>
    <td>Generated for each new load level</td>
    <td>dd</td>
    <td>Number of blocks written</td>
    <td>Bandwidth</td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>nullworkload<sup>12</sup></td>
    <td align="center"><p>1Xtinyvm</p></p></td>
    <td>single ("default")</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Marcio Silva</td>
  </tr>
  </tr>
</table>

Comments:

8 (netperf)
* TBA

9 (coremark)
* TBA

10 (filebench)
* TBA

11 (ddgen)
* TBA

12 (nullworkload)
* TBA