_Configuration Objects_ (also known as _Global Objects_) are used to customize the CBTOOL behavior for each specific environment, plus to alter the execution behavior while running experiments. These _objects_ are basically a list of key-value pairs (in fact, they are internally implemented as Python dictionaries) that are stored on the _Object Store_ (implemented in Redis as _hashes_).

At the beginning of a CBTOOL execution (or whenever the tool is started with the ```--soft_reset``` or ```--hard_reset``` command line option), the _configuration objects_ are built by parsing multiple configuration files, stored on the ```~/cbtool/configs/templates/``` directory plus a "private" configuration file (by the default, CBTOOL looks for a file called ```(your username)_cloud_definitions.txt``` in ```~/cbtool/configs```). After all _configuration objects_ are built by the combination of multiple files (the "private" configuration file is used to override any attribute described on any other files), each object is then stored on the _Object Store_ (i.e., a Redis) server. 

![Configuration Objects](https://raw.github.com/ibmcb/cbtool/master/docs/figures/configuration_objects.png)

To check the contents of the _configuration objects_ on the _Object Store_ (i.e., after all overrides from the "private" configuration file are properly processed), use the command ```cldshow``` on the CLI. Please note that on the CLI, the _Configuration Objects_ are called _Global Objects_. Some examples:

![metricstore cli](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/metricstore.png)

![vm_defaults cli](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/vm_defaults.png)

![vm_templates cli](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/vm_templates.png)

To alter any paramater on any _configuration object_ *before* they are processed and stored on the _Object Store_, add it to your "private" configuration file. It is important to remember that, whenever a new attribute is added to this file, the whole configuration has to be re-processed (exactly like described in the diagram above) by re-executing CBTOOL's CLI binary with the reset options (```~/cbtoo/cb --soft_reset``` or ```~/cbtool/cb --hard_reset```).

It is possible to alter any parameter on _configuration object_ *after* these were processed, directly on the _Object Store_. This is highly useful during an experiment execution, as it can change CBTOOL's execution characteristics without having to restart it from scratch. To do so, use the command ```cldalter (configuration object name)``` on the CLI. For example, the attribute ```login``` on ```vm_defaults``` could be changed by: 

![cldalter_run](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/cldalter_executed.png)
