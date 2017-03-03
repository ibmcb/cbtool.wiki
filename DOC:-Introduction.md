Two viewpoints on "Cloud Performance":

* For the “cloud user” (customer, consumer): The benefit (in the form of maximum/average achievable application performance) to cost (in the form of the price for a collection of virtual resources) ratio on a given cloud.
    * What are the “relevant” applications?
    * Which benefit-cost ratio (BCR) is the important one? Average? Maximum? Minimum?
    * Does the BCR change over time? Is it periodic (e.g., seasonal)?

* For the “cloud provider”: The ability to “carve out” revenue-generating entities (virtual resources) from the pool of physical resources on the infrastructure.
   * How fast can new virtual resources be instantiated?
   * How would the instantiation of new virtual resources impact the use of current resources (and vice-versa)?
   * What would be the minimum cost (i.e., allocated physical to virtual resource ratio) that would provide the performance levels required by users?

The determination of "Cloud Performance" is inherently empirical: experiment, experiment and then experiment some more. However, such experimentation has distinctive challenges. Clouds are massively distributed computing infrastructures, requiring experiments that span a large number of elements, for a long time, with multiple repetitions to yield statistically meaningful results.

The Cloud Rapid Experimentation and Analysis Tool (a.k.a. CBTOOL) is a framework that automates IaaS cloud benchmarking through the running of controlled experiments.

An _Experiment_ is executed by the deployment and running of a set of _Virtual Applications_ (VApps). _Experiments_ can be executed interactively, having the user typing commands directly on a CLI, or in batch, by having a series of commands in text format in an experiment file read by the tool.

![Simplified Overview](https://raw.github.com/ibmcb/cbtool/master/docs/figures/cbtool_overview_simple.png)

A _Virtual Application_ (VApp, but also called _Application Instances_ or AIs in the framework's jargon) represents a group of VMs, with different roles, logically connected to execute different application types. For instance, a DayTrader VApp is composed by one VM with the ```role``` _load driver_, one VM with the ```role``` _application server_ (either Tomcat or WAS) and one VM with the ```role``` _database_ (either DB2 or MySQL). On the other hand a Hadoop VApp is composed by one VM with the ```role``` _master_ and N VMs with the ```role``` _slave_. To see a list of available VM roles, use the command ```rolelist``` on the CLI. To see a list of VApp types use the command ```typelist```. To see a description of a particular VApp, use the command ```typeshow (vapp type)```

Each VApp has its own _load behavior_, with independent _load profile_, _load level_ and _load duration_. The values for _load level_ and _load duration_ can be set as random distributions (exponential, uniform, gamma, normal), fixed numbers or monotonically increasing/decreasing sequences. The _load level_, has a meaning that is specific to each VApp type. For instance, for a DayTrader Vapp, it represents the number of simultaneous clients on the load generator, while for Hadoop it represents the size of dataset to be sorted.

_VApps_ can be deployed explicitly by the experimenter (using either the CLI or GUI) or implicitly through one or more _VApp Submitter_. A _VApp Submitter_ deploys Vapps with a given pattern, represented by a certain inter-arrival time and a lifetime (also fixed, distributions or sequences). To see a list of available patterns, use the command ```patternlist``` on the CLI. To see a description of a particular pattern, use the command ```patternshow (vapp submitter pattern)```. 

CBTOOL has a layered architecture, designed to be expandable and re-usable. All interactions with external elements (cloud environments and applications) through adapters. For instance, the ability to interact with different cloud environments can be expanded through new cloud adapters. Similarly, the deployment and performance data collection for new applications (i.e., _VApp_ types) is also added through adapters. In both cases, adapters are self-contained, and don’t require change in the source code. The main motivation of this architecture was to enable cloud environment and application experts to develop adapters directly and incrementally.

![Architecture Layer](https://raw.github.com/ibmcb/cbtool/master/docs/figures/cbtool_architecture.png)

All the features and operational capabilities in the framework were designed to produce and collect metrics that are required for the determination of meaningful Figures of Merit, resulting in a cloud "report card".

<table>
  <tr>
    <th>Feature\Figure of Merit</th>
    <th>Scalability</th>
    <th>Reliability</th>
    <th>Stability</th>
    <th>Efficiency</th>
    <th>Agility</th>
  </tr>
  <tr>
    <td>Dynamic Virtual Application Population</td>
    <td>X</td>
    <td>X</td>
    <td>X</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Provision Performance Monitoring</td>
    <td>X</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>X</td>
  </tr>
  <tr>
    <td>Application Performance Monitoring</td>
    <td>X</td>
    <td>-</td>
    <td>X</td>
    <td>X</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Compute Node OS Performance Monitoring</td>
    <td>X</td>
    <td>-</td>
    <td>-</td>
    <td>X</td>
    <td>-</td>
  </tr>
  <tr>
    <td>VM image capture</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>X</td>
  </tr>
  <tr>
    <td>Fault Injection</td>
    <td>-</td>
    <td>X</td>
    <td>X</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Virtual Application Resize</td>
    <td>X</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>X</td>
  </tr>
</table>

The tool was written in Python (about 20K lines of code), and has only open-source dependencies. The main ones are [Redis](http://redis.io), [MongoDB](http://www.mongodb.org) and [Ganglia](http://ganglia.sourceforge.net/).