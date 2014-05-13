As discussed [elsewhere](https://github.com/ibmcb/cbtool/wiki/DOC:-Metrics-Collection), the metrics collected by CBTOOL can be grouped in three categories: Management performance metrics (**management**), Application performance metrics (**runtime_app**), and OS resource usage metrics (**runtime_os**). Unsurprisingly the data is stored in the Metric Store (a MongoDB data store) in collections whose names are prefixed by _management_, _runtime_app_ or _runtime_os_.

The data structure of the Metric Store is the following:

```> show dbs```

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

```local (empty)
metrics 5.951171875GB
test (empty)```
 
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

Pleas