First, [read this documentation](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Extract-performance-data-directly-from-the-Metric-Store), the proceed below. CloudBench has recently introduced (in 2020) MySQL support. We use exactly the same database schema (while, currently unversioned) has not changed since almost the inception of the project in 2011. This schema is exactly the same as the MongoDB schema, except we use MySQL's JSON support, which makes the operation of CloudBench 100% backward-compatible with MongoDB.

In the future, we may create a migration tool, but regardless, we will take you through a layout of the tables in MySQL as an example of how to make a complex query of timeseries information in the database. 

# Private mode vs. Shared mode:
In the configuration file, you can have the following:
```
[METRICSTORE]
KIND = mysql # or mongodb
# along with the associated passwords, port information and hostnames.
```
But, you can also do the following:
```
[METRICSTORE]
USAGE = shared # default is private
KIND = mysql # or mongodb
```
By default, upon an initial install of CloudBench we will *transparently* startup a local copy of the database without you knowing about it. It should "just work". CloudBench will automatically manage the startup of the database forever as your local username (not as root). When we do this, we configure the database without any authentication at all. The database will run as your local username without any password.

Alternatively, as you scale the use of your benchmarks, you will eventually switch "shared" mode which tells CloudBench to stop doing that so that your database can be located elsewhere. Furthermore, whether or not it's Mysql or MongoDB, the name of the database holding your data
can be changed like this:
```
[METRICSTORE]
USAGE = shared
KIND = mysql
HOST = xxxxx
DATABASE = xxxxxx # default 'metrics'
MYSQL_USERNAME = xxxx # or MONGODB_USERNAME
MYSQL_PORT = xxxx # or MONGODB_PORT
             # Port 33306 (NOT 3306) is the default port we use, so as not to conflict with any existing            
             # databases while running in "private mode"
```

As you can see ^^ The default database name will be `*metrics*`.

The *_runtime_* tables where the CloudBench timeseries data is located.
```

cbtool$ mysql -h127.0.0.1 -P 33306 -uroot metrics -e "show tables LIKE '%runtime%'" | grep -v "metric_names"
Tables_in_metrics (%runtime%)
latest_runtime_app_VM_mrhines
latest_runtime_os_HOST_mrhines
latest_runtime_os_VM_mrhines
runtime_app_VM_mrhines
runtime_os_HOST_mrhines
runtime_os_VM_mrhines
```

*latest_* simply refers to the most recently produced metric. You can skip these tables for the most part, as they are just optimizations. They are used by the user interface, and not meant for complex queries.