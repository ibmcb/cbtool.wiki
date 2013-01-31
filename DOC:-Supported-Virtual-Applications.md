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