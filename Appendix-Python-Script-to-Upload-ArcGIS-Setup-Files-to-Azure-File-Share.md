**Prerequisites**
- Install Python 3.
- Update the PATH system environment variable to point to the Python 3 installation directory.

**Install the file package of Azure Storage SDK for Python**
- Open a Windows command line (cmd.exe) and run the following to install the Azure storage file package.  
 ```pip install azure-storage-file```

**Python Run Command**
- Also in the Windows command line, change directories to the Azure/Windows folder in the location where you cloned the ArcGIS Packer GitHub repository and then run the following, replacing the information inside the brackets (<>) with information relevant to you: 
```
python ./upload_setups.py \
    --config-file-path <Install Configuration File. ex-'C:\\WorkingDir\\arcgis-packer\\Azure\\Windows\\InstallConfigs\\EnterpriseInstallConfiguration.json'> \
    --afs-storage-account <Storage Account Name> \
    --afs-storage-account-key <Storage Account Key> \
    --afs-name <Azure FileShare Name> \
    --afs-endpoint-suffix <Azure FileShare Endpoint Suffix. ex - 'core.window.net'>
```
