1. **Management performance metrics** (e.g., provisioning time, capture time): The CBTOOL Orchestrator collects this data directly from the cloud manager, writing it to the Metric Store
2. **Application performance metrics** (e.g., throughput, latency): The _Load Manager_ process send application performance data directly to the Metric Store, at the end of each load duration.
3. **OS resource usage metrics** (processor, memory, disk, network):
*Each _Virtual Application_ has a VM that is designated _Metric Aggregator_.
*Each VM on a VApp has its own set of “probes” (represented by the “gmond” process), collecting data continuously.
*The data is then sent to the _Metric Aggregator_, which in turn writes it to the metric store.


![Vapp Deployment](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/metrics_collection.png)