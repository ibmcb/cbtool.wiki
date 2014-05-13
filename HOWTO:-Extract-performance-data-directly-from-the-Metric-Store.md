As discussed [elsewhere](https://github.com/ibmcb/cbtool/wiki/DOC:-Metrics-Collection), the metrics collected by CBTOOL can be grouped in three categories: Management performance metrics (**management**), Application performance metrics (**runtime_app**), and OS resource usage metrics (**runtime_os**). Unsurprisingly the data is stored in the Metric Store (a MongoDB data store) in collections whose names contain the _management_, _runtime_app_ or _runtime_os_ string.

The data structure of the Metric Store is the following:

```> show dbs```

```
local (empty)
metrics 5.951171875GB
test (empty)
```

```> use metrics```

```switched to db metrics```
 
```> show collections```

```latest_management_HOST_msilva
latest_management_VM_msilva
latest_runtime_os_HOST_msilva
management_HOST_msilva
management_VM_msilva
reported_management_VM_metric_names_msilva
reported_runtime_app_VM_metric_names_msilva
reported_runtime_os_HOST_metric_names_msilva
reported_runtime_os_VM_metric_names_msilva
runtime_app_VM_msilva
runtime_os_HOST_msilva
runtime_os_VM_msilva
system.indexes
trace_msilva```

```
Please note that the name formation rule for each collection is **PREFIX**___**CATEGORY**___**OBJECT**__**USERNAME**. The **PREFIX** can be either _reported_, _latest_ or nothing. _runtime_app_ or _runtime_os_) is prefixed by either _reported_, _latest_ or nothing. The _reported_ and _latest_ are used only by the CloudBench GUI, and shouldn't be directly accessed by a CBTOOL user. The important collections, containing the actual data that can be extract and analyzed are then the ones that do not have a prefix. The usual naming formation rule for each collection is 