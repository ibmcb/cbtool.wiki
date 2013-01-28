Before you can monitor your experiments, make sure you have followed previous tutorials on how to:

1. [Connect to Your Cloud with the Graphical Environment](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Using-the-Wizard-for-first-time-connection)
2. [Interact with the Graphical Environment](https://github.com/ibmcb/cbtool/wiki/HOWTO:-Using-the-Graphical-Environment)
3. When you're finished with this tutorial, [you can try to customize the graphical monitoring dashboard](  https://github.com/ibmcb/cbtool/wiki/HOWTO:-Customize-Dashboard-Monitoring-in-the-Graphical-Environment)

### Monitoring your Benchmarks:
Click on the **"Dashboard"** tab after you have some VMs or Virtual Applications running:

Here you have several categories of runtime information to choose from:

1. Provisioning Metrics
2. Application Metrics
3. VM operating system metrics (provided by Ganglia)
4. Host operating system metrics (if your cloud exposes them)

![dashboard](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/dashboard.png)

### Additional Birds-Eye-View **"Statistics"**

The framework can potentially have thousands of virtual machines involved in a Benchmark which cannot be easily visualized. If you click on the **"Statistics"** tab, there are several other lower-level runtime statistics to give a birds-eye view of the running experiment.

![dashboard](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/statistics.png)

### Changing **"Configuration"** During Runtime:

For more advanced users, the **"configuration"** tab gives you a direct way to change the parameters of a running experiment during runtime.

For example, you might want to adjust the load-injection parameters of a particular application type or any other configurable parts of the experiment:

![dashboard](https://raw.github.com/ibmcb/cbtool/master/docs/screenshots/configuration.png)