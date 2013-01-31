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