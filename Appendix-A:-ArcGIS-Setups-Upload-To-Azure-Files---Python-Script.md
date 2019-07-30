**Pre-requisite**
- Python 3
- Open a Command Line Window and run the following to install the Azure Storage python package  
 ```pip install azure-storage-file```

**Python Run Command**
```
python ./upload_setups.py \
    --config-file-path <Install Configuration File. ex-'C:\\WorkingDir\\arcgis-packer\\Azure \\Windows\\InstallConfigs\\EnterpriseInstallConfiguration.json'> \
    --afs-storage-account <Storage Account Name> \
    --afs-storage-account-key <Storage Account Key> \
    --afs-name <Azure FileShare Name> \
    --afs-endpoint-suffix <Azure FileShare Endpoint Suffix. ex - 'core.window.net'>
```
