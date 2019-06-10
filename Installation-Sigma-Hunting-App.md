This wiki page describes the installation of the Sigma Hunting App for Splunk. In order to be able to dynamically update the Sigma rules, a few packages are necessary. The Sigma Hunting App use the [Sigma tool](https://github.com/Neo23x0/sigma) and [Sigma2SplunkAlert](https://github.com/P4T12ICK/Sigma2SplunkAlert). That's why, the Sigma Hunting App needs the necessary packages for Sigma and Sigma2SplunkAlert. The Installation of the Packages are described in the next section. Subsequently, the installation of the Splunk App is described.

## Installation Packages
The following packages are needed for the Sigma Hunting App:
- Python >= 3.5 or newer
- Jinja2
- PyYAML
- sigmac

### Python >= 3.5
Python version 3.5 or newer needs to be installed. There exists a lot of tutorials, how to do it based on your linux operating system. Additionally, it is important to have a symlink for python3 to your newest python3 version, because the updating script is using python3 to execute Sigma2SplunkAlert. Please test it with:
```
python3 -V
```

### Jinja2
Jinja2 is needed for Sigma2SplunkAlert. I would recommend to install Jinja2 over pip3.

### PyYAML
PyYAML is needed for Sigma and Sigma2SplunkALert. I would recommend to install PyYAML over pip3.

### sigmac
The converter for Sigma with the name sigmac is needed. You can install it over pip3 with the following command:
```
pip3 install sigmatools
```
Please test it, if you can execute the following command with the user, who executes Splunk:
```
sigmac --help
```

## Installation Splunk App
The Installation of the Splunk App contains several steps:
- Installation of additional Splunk Visualization Apps
- Installation of the Sigma Hunting Whitelist App
- Installation of the Sigma Hunting App
- Change of the Sigma Configuration
- Change of the Hunting Index (optional)

### Installation of additional Splunk Visualization Apps
The Sigma Hunting App uses additional visualizations. Please install and download the following Splunk App from Splunkbase:
- [Network Topology - Custom Visualization](https://splunkbase.splunk.com/app/3762/)
- [Timeline - Custom Visualization](https://splunkbase.splunk.com/app/3120/)

### Installation of the Sigma Hunting Whitelist App
The Sigma Hunting Whitelist App contains all whitelist as lookups in order to tune the detection rules in your Splunk environment. The Sigma Hunting Whitelist App is provided as a .spl file, which can easily installed over the **_Manage Apps / Install app from file_**. 

### Installation of the Sigma Hunting App
The Sigma Hunting App is provided as a .spl file, which can easily installed over the **_Manage Apps / Install app from file_**. After installation, a reboot of Splunk is necessary. 

### Change of the Sigma Configuration


### Change of the Hunting Index (optional)





