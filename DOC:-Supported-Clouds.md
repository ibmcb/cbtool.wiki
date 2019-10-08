<table>
  <tr>
    <th>Cloud</th>
    <th>Identifier</th>
    <th>Access Method</th>
    <th>Additional Capabilities</th>
    <th>Authors</th>
  </tr>
  <tr>
    <td>Parallel Libvirt Manager<sup>1</sup><p>-------------Actively maintaned</p></td>
    <td>plm</td>
    <td>Native python client (<a href="http://libvirt.org/">libvirt</a>)</td>
    <td><p>Place VMs on individual Hosts</p><p>VM suspend/resume</p><p>Configuration via cloud-init</p></td>
    <td><p>Marcio Silva</p><p>Michael Hines</p></td>
  </tr>
  <tr>
    <td>Amazon Elastic Compute Cloud<sup>2</sup><p>-------------Actively maintaned</p></td>
    <td>ec2</td>
    <td>Native python client (<a href=https://github.com/boto/boto">boto</a>)</td>
    <td><p>VM suspend/resume</p><p>VM capture</p><p>VV creation/attachment</p><p>Configuration via cloud-init</p></td>
    <td><p>Marcio Silva</p><p>Michael Hines</p></td>
  </tr>
  <tr>
    <td>OpenStack<sup>3</sup><p>-------------Actively maintaned</p></td>
    <td>osk</td>
    <td>Native python client (<a href=https://github.com/openstack/python-novaclient">novaclient</a>)</td>
    <td><p>Place VMs on individual Hosts</p><p>VM suspend/resume</p><p>VM capture</p><p>VV creation/attachment</p><p>Automatically create "jump host" VM</p><p>Configuration via cloud-init</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>DigitalOcean<sup>4</sup><p>-------------Actively maintaned</p></td>
    <td>do</td>
    <td>libcloud</td>
    <td><p>VV creation/attachment</p><p>Automatically create "jump host" VM</p><p>Configuration via cloud-init</p></td>
    <td>Michael R. Hines (mrhines@digitalocean.com)</td>
  </tr>
  <tr>
    <td>VMware vCloud Director<sup>4</sup><p>-------------Not maintaned</p></td>
    <td>vcd</td>
    <td>3rd-party python client (<a href=https://github.com/apache/libcloud">libcloud</a>)</td>
    <td><p>VM suspend/resume</p><p>VM capture</p></td>
    <td>Daniel Bowers</td>
  </tr>
  <tr>
    <td>CloudStack<sup>5</sup><p>-------------Not maintaned</p></td>
    <td>csk</td>
    <td>Native python client (<a href=https://github.com/jasonhancock/cloudstack-python-client">cloudstack-python-client</a>)</td>
    <td><p>Place VMs on individual Hosts</p><p>VM suspend/resume</p><p>VM capture</p></td>
    <td><p>YongHun Jeon</p><p>JaeHoon Jung</p></td>
  </tr>
  <tr>
    <td>SoftLayer<sup>6</sup><p>-------------Actively maintaned</p></td>
    <td>slr</td>
    <td>Native python client (<a href="https://github.com/softlayer/softlayer-python">softlayer-python</a>)</td>
    <td><p>VM suspend/resume</p><p>VM capture</p><p>Configuration via cloud-init</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>Google Compute Engine<sup>7</sup><p>-------------Actively maintaned</p></td>
    <td>gce</td>
    <td>Native python client (<a href="https://github.com/google/google-api-python-client">google-api-python</a>)</td>
    <td><p>VM suspend/resume</p><p>VV creation/attachment</p><p>Configuration via cloud-init</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>Docker/Swarm<sup>8</sup><p>-------------Actively maintaned</p></td>
    <td>pdm</td>
    <td>Native python client (<a href="https://github.com/docker/docker-py">docker-py</a>)</td>
    <td><p>VM suspend/resume</p><p>VV creation/attachment</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>LXD<sup>9</sup><p>-------------Actively maintaned</p></td>
    <td>pcm</td>
    <td>Native python client (<a href="https://github.com/lxc/pylxd">pylxd</a>)</td>
    <td><p>VM suspend/resume</p><p>VM capture</p><p>Configuration via cloud-init</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>Kubernetes<sup>10</sup><p>-------------Actively maintaned</p></td>
    <td>kub</td>
    <td>Native python client (<a href="https://github.com/kelproject/pykube">pykube</a>)</td>
    <td><p>Kubernetes Pods, ReplicaSets or Deployments</p><p>Kubernetes Services (to allow connection back into Instances)</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>Simulated Cloud<sup>11</sup><p>-------------Actively maintaned</p></td>
    <td>sim</td>
    <td>None</td>
    <td><p>Place VMs on individual Hosts</p><p>VM suspend/resume</p><p>VM capture</p><p>VV creation/attachment</p></td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>NO Operation Cloud<sup>12</sup><p>-------------Actively maintaned</p></td>
    <td>nop</td>
    <td>None</td>
    <td>VMs (or Hosts) have to be pre-deployed</td>
    <td>Marcio Silva</td>
  </tr>
  <tr>
    <td>Azure Service Management<sup>13</sup><p>-------------Actively maintaned</p></td>
    <td>as</td>
    <td>libcloud</td>
    <td></td>
    <td>Marcio Silva</td>
  </tr>
</table>

Comments:

1. Requires preparation of the environment (Hosts with KVM) before it can be used. VM images will have to be manually copied to each Host before starting.
2. None.
3. OpenStack Folsom or newer.
4. None.
5. None.
6. None.
7. None.
8. None.
9. None.
10. None
11. Simulated cloud just creates _concrete objects_ (e.g., Hosts and VMs) and _abstract objects_ (e.g., Virtual Applications) on the _Object Store_ **only**. Since the each operation takes only 1 second, it is a good way to test your experiment plan before running it on an actual cloud. In addition to that, this "cloud" is heavily used for debugging/development.
12. Learn [more](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Use-the-NOOP-cloud-adapter)