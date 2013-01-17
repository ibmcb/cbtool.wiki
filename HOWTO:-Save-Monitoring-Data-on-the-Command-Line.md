### The CloudBench CLI provides a convenient way to extract the data to csv files:

To extract the application performance samples:

(Cloudbench)  monextract VM app

To extract the guest OS performance performance samples:

(Cloudbench)  monextract VM os

To extract the cloud VM provisioning performance metrics:

(Cloudbench)  monextract VM management

To extract the host OS performance performance samples:

(Cloudbench)  monextract HOST os

These commands are provided just for convenience. The same performance data can be accessed directly from the "Metric Store" (MongoDB), through a native client/driver. The data structure of the Metric Store is the following:

> show dbs

local (empty)

metrics 5.951171875GB

test (empty)
 
> use metrics

switched to db metrics
 
> show collections

latest_management_HOST_msilva

latest_management_HOST_mrhines

latest_management_VM_msilva

latest_management_VM_mrhines

management_HOST_msilva

management_HOST_mrhines

management_VM_msilva

management_VM_mrhines

runtime_app_VM_msilva

runtime_app_VM_mrhines

runtime_os_HOST_msilva

runtime_os_HOST_mrhines

runtime_os_VM_msilva

runtime_os_VM_mrhines

system.indexes

trace_maugusto

trace_mrhines 