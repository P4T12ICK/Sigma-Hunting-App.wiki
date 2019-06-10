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
- Configuration of the Sigma Hunting App
- Change of the Sigma Configuration
- Change of the Threat Hunting Index (optional)
- Change of the Firewall Macro

### Installation of additional Splunk Visualization Apps
The Sigma Hunting App uses additional visualizations. Please install and download the following Splunk App from Splunkbase:
- [Network Topology - Custom Visualization](https://splunkbase.splunk.com/app/3762/)
- [Timeline - Custom Visualization](https://splunkbase.splunk.com/app/3120/)

### Installation of the Sigma Hunting Whitelist App
The Sigma Hunting Whitelist App contains all whitelist as lookups in order to tune the detection rules in your Splunk environment. The Sigma Hunting Whitelist App is provided as a .spl file, which can easily installed over the **_Manage Apps / Install app from file_**. 

### Installation of the Sigma Hunting App
The Sigma Hunting App is provided as a .spl file, which can easily installed over the **_Manage Apps / Install app from file_**. After installation, a reboot of Splunk is necessary. 

### Configuration of the Sigma Hunting App
After the Splunk reboot was performed, you can configure the Sigma Hunting App by navigate to **_Manage Apps_** and then click on **_Set Up_**. There exist two values, which can be changed:
- **Repository:** The url for your git repository, which you want to use to retrieve your detection rules. The provided url needs to be the same as after a git clone command, e.g. https://... for a public repository and git@github... for a private repository. Don't forget to configure ssh keys for a private repository.
- **Folder:** Keep this value empty, if you want to use all Sigma detection rules in a repository. If you want to specify a specific subfolder, you can specify the path to the subfolder including the name of the repository, e.g for the repository Sigma-Rule-Repository, a specific folder is Sigma-Rule-Repository/detection-rules/windows.

### Change of the Sigma Configuration
The Sigma converter uses a specific Sigma configuration to convert a Sigma rule into a Splunk search. More infos about Sigma can be found [here](https://github.com/Neo23x0/sigma). The Sigma converter is located in **_.../etc/apps/sigma-hunting-app/Sigma2SplunkAlert/sigma_config/splunk-all.yml_**. Adapt this file to your needs, if necessary. 

### Change of the Threat Hunting Index (optional)
The result of the detection rules are written to the threat-hunting index by default. This index can be changed, if necessary. In order to change it, the macros.conf in the default folder of the sigma_hunting_app needs to be changed. The entry threat-hunting-index needs to be changed to your desired index. Additionally, the index name needs to be change in a configuration file under **_.../etc/apps/sigma-hunting-app/Sigma2SplunkAlert/config/config_report.yml_**. The name of the new index needs to be changed behind the key name in the config_report.yml file.

### Change of the Firewall Macro
The Sigma Hunting App contains a lateral movement investigation dashboard. This dashboard uses information in the firewall index to detect lateral movement. The entry firewall-index in **_.../etc/apps/sigma-hunting-app/default/macros.conf_** needs to be adapted to your environment. 