CBTOOL is composed by four long running daemons (a CLI daemon, a GUI daemon, an API server daemon, and zero or more Virtual Application Submitter daemons), zero or more short-lived daemons (Virtual Application deployers) and three servers (an _Object Store_, a _Metric Store_ and a _Log Store_).

While the three servers are by default co-located within the same "Orchestration" node with all the other daemons, they can be located anywhere.

![Architecture](https://raw.github.com/ibmcb/cbtool/master/docs/figures/cbtool_overview_complex.png)

