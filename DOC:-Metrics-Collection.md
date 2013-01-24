1. Management performance (e.g., provisioning time, capture time): The CloudBench host collects this data directly from the cloud manager, writing it to the Metric Store
2. Application performance (e.g., throughput, latency): The “Load Manager” process send application performance data directly to the Metric Store, at the end of each load duration.
3. OS performance (processor, memory, disk, network):
Each “Virtual Application” has a VM that is designated “Collection Concentrator”.
Each VM on a VApp has its own set of “probes” (represented by the “gmond” process), collecting data continuously.
The data is then sent to the “Collection Concentrator”, which in turn writes it to the metric store.


![Vapp Deployment](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/metrics_collection.png)