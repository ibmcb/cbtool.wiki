* **_Virtual Application Submitter_** (VAS or VAppS) deployments are carried out by "Virtual Application Submitter Daemons", spawned by the CBTOOL API server. More details can be found [here](https://github.com/ibmcb/cbtool/wiki/DOC:-Detailed-Virtual-Application-Deployment-Steps).

* CBTOOL decides which VApps to create, based on a **_Virtual Application Submitter template_** ( _Configuration Object_ [AIDRS_TEMPLATES]), and spawns a new "Virtual Application Daemon" to each new VApp. The list of template attributes can be inspected with the command ```patternshow (vas pattern)```.

* **_Virtual Application Submitter templates_** are defined by supplying at least six key attributes on a “template” file (more optional attributes can be added).

1. A _Virtual Application_ ```type```. The list of _Virtual Application_ types can be inspected with the command ```typeshow (vapp type)```.

2. Maximum number of individual _Virtual Application_ instances that can be instantiated by a single instance of a _Virtual Application Submitter_ (```max_ais```).
3. The time between the deployment of two _Virtual Application_ instances (```iait```).
4. The time that deployed _Virtual Application_ instance is allowed to run before being automatically removed by the _Virtual Application Submitter_ (```lifetime```).
5. A random distribution for the _Load Level_. Possible distributions (in addition to fixed values, evidently) are: "exponential" (e.g., exponentialI50IXI10I1000), "uniform" (e.g., uniformIXIXI100I200), "gamma" (e.g.,gammaI50I20I10I1000) and "normal" (e.g., normalI50I20I10I1000).
6. A random distribution for the _Load Duration_. Same as above.

* The _Load Level_ and _Load Duration_ parameter specify a per-individual Virtual Application load behavior that overrides what was defined on the VApp’s template. With that, it is possible to reuse the same VApp definition to implement experiments that emulate vastly different behaviors for the same VApp type. For instance, the same type could be used to define two different Submitters, one “slow but heavy”
(i.e., the inter-arrival time is large, but the average load level for each VApp is high), or another that is “fast but light” (i.e., small inter-arrival time, low average load level). Figure 5 depicts an experiment where one Submitter deploys DayTrader VApps, while another deploys Hadoop VApps.

![VApp Submmiter](https://raw.github.com/ibmcb/cbtool/master/docs/figures/vapp_submmiter_execution.png)