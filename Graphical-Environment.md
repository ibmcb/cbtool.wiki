# We have a GUI, now. To use it, do the following:

First, Upon downloading the tool and successfully running $ ./configure, 

point your browser to:
> ###     http://localhost:7080

You will immediately get a prompt that looks like this:

![Connecting to the Toolkit with GUI](https://raw.github.com/ibmcb/cbtool/9eed51644799781008798a84d3ed38e75a1eaf36/docs/screenshots/connecting.png)

### At this point, you have several choices:

1. **Wizard**: If you don't have command-line access and would like to create a new configuration file from scratch and use it, try the Wizard. Please report any problems as it is beta.
2. **Re-Connect** to an already-running cloud (pre-configured on the command line). This will present a user-interface for a cloud that you have already setup in your configuration file.
3. **Start** with a new cloud by uploading a configuration file from your local computer to a running toolkit located elsewhere. This allows you to start the toolkit in simulated mode and keep your configuration file on a Windows machine, for example - potentially giving someone else the ability inspect your toolkit's configuration and interact with it without command-line access.
4. **Connect**: Once you have a version of a configuration file that you are comfortable with, you can upload that file with **Start**. Then the available configured clouds listed in your configuration file will appear in this dialog. Choose one of the available clouds and select **Connect** to access that cloud for the first time through the toolkit.