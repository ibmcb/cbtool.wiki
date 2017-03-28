CBTOOL is composed by four long running daemons (a CLI daemon, a GUI daemon, an API server daemon, and zero or more Virtual Application Submitter daemons), zero or more short-lived daemons (Virtual Application deployers) and three servers (an _Object Store_, a _Metric Store_ and a _Log Store_). All daemons and servers are automatically configured and started the first time the CBTOOL's CLI (```~/cbtool/cb```) is run.

![Architecture](https://raw.github.com/ibmcb/cbtool/master/docs/figures/cbtool_overview_complex.png)

While the three servers (which are nothing more than Redis, MongoDB and Rsyslog, respectively) are by default co-located within the same "Orchestration" node with all the other daemons, they can be located anywhere. To check how to alter this configuration, please consult the [FAQ](https://github.com/ibmcb/cbtool/wiki/FAQ-S#wiki-sq3)
