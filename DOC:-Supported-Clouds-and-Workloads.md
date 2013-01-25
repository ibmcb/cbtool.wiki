CBTOOL is organized as an extensible framework. In order to make it flexible and extensible, each cloud infrastructure management platform (cloud manager, or simply "cloud") and application (workload or benchmark) has a self-contained adapter. The framework is responsible for providing basic common services, such as distributed state management, structured data sharing and message passing.

![Architecture Layer](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/cbtool_architecture.png)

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
    <th>Parallel Libvirt Manager</th>
    <td>plm</td>
    <td>Native python client (libvirt)</td>
    <td>Marcio Silva, Michael Hines</td>
    <td>Completed</td>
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
    <th>OpenStack</th>
    <td>osk</td>
    <td>Native python client (python nova)</td>
    <td>Marcio Silva</td>
    <td>Completed</td>
    <td>None</td>
  </tr>
  <tr>
    <th>IBM Smart Cloud Provisioning</th>
    <td>scp</td>
    <td>XML-RPC with a deployed daemon</td>
    <td>Michael Hines</td>
    <td>Completed</td>
    <td>None</td>
  </tr>
</table>

TBA