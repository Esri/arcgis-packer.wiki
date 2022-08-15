Follow these instructions to create a custom Microsoft Azure image to deploy ArcGIS Enterprise or ArcGIS Pro on Microsoft Azure.

## Prerequisites
- Install [Packer](https://www.packer.io/intro/getting-started/install.html) from HashiCorp on a local machine.
- Obtain an Azure subscription.
- Download [ArcGIS PowerShell DSC Module](https://github.com/Esri/arcgis-powershell-dsc) version 3.3.0, unzip the downloaded file and place the contents in a local directory. Create a zip file of all the contents of the Modules/ArcGIS folder in the local directory. You will provide the location of this zip file in the packer-parameters.json file (Step 7).  
- Clone the [ArcGIS Packer](https://github.com/Esri/arcgis-packer) GitHub repository.

## Azure Image - Packer Build Scripts

1. **Create an Azure resource group** - During the build process, Packer creates temporary Azure resources as it builds the source virtual machine (VM). To capture that source VM for use as an image, you must define a resource group. The output from the Packer build process is stored in this resource group. 

Create a resource group with the [New-AzResourceGroup Cmdlet](https://docs.microsoft.com/en-us/powershell/module/az.resources/new-azresourcegroup?view=azps-2.5.0) found in the Azure Az PowerShell module. The following example creates a resource group named myResourceGroup in the East US location:
```
New-AzResourceGroup -Name "mypackerGroup" -Location "East US"
```

To create the same resource group in the same location using Azure CLI, type the following:
```
az group create -l eastus -n "mypackerGroup" 
```

For an example of creating a resource group using the Microsoft Azure Portal, see this [Juniper article](https://www.juniper.net/documentation/en_US/vsrx/topics/task/multi-task/security-vsrx-azure-marketplace-resource-group.html).

2. **Create Azure credentials** - Packer authenticates with Azure using a service principal. An Azure service principal is a security identity that you can use with apps, services, and automation tools like Packer. You control and define the permissions as to what operations the service principal can perform in Azure. Use the New-AzADServicePrincipal Cmdlet to create a service principal. Use the New-AzRoleAssignment Cmdlet to assign permissions on the service principal to create and manage resources. The value for -DisplayName needs to be unique; replace "PackerServicePrinicipal" in the following example with your own value.
``` 
$sp = New-AzADServicePrincipal -DisplayName "PackerServicePrincipal"
$BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($sp.Secret)
$plainPassword = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)
New-AzRoleAssignment -RoleDefinitionName Contributor -ServicePrincipalName $sp.ApplicationId
```

Next, output the password and application ID.
```
$plainPassword
$sp.ApplicationId
```

To authenticate to Azure, you also need to obtain your Azure tenant and subscription IDs with Get-AzSubscription:
```
Get-AzSubscription
```

See Microsoft documentation to create a service principal using [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli?view=azure-cli-latest) or using [Azure Portal](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal).

3. **Create a storage account** as shown [in Microsoft Azure documentation](https://docs.microsoft.com/en-us/azure/storage/common/storage-quickstart-create-account?tabs=azure-portal)
4. **Create a Blob container** in the storage account as shown [in Microsoft Azure documentation](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal#create-a-container)
5. **Create a file share in Azure Files (AFS)** in the storage account as shown [in Microsoft Azure documentation](https://docs.microsoft.com/en-us/azure/storage/files/storage-how-to-create-file-share)
6. **Upload setup files** to AFS. This is required to build an ArcGIS Enterprise or ArcGIS Pro Azure image.
    - Download the following setups from My Esri ([https://my.esri.com](https://my.esri.com)) to create an ArcGIS Enterprise image:
        - ArcGIS Server 
        - Portal for ArcGIS
        - ArcGIS Data Store
        - ArcGIS Notebook Server
        - ArcGIS GeoEvent Server
        - ArcGIS Mission Server
        - Web Styles
        - ArcGIS Notebook Server Samples Data
     - For ArcGIS Enterprise images, download the following setups using the Download link provided:
        - IIS URL Rewrite Module 2
            - [Download](https://arcgisforserver.blob.core.windows.net/public/IIS_URL_Rewrite_Module_2/rewrite_amd64.msi)
            - Product Code - 08F0318A-D113-4CF0-993E-50F191D397AD
        - Microsoft Application Request Routing 3.0
            - [Download](https://arcgisforserver.blob.core.windows.net/public/Microsoft_Application_Request_Routing_3.0/requestRouter_amd64.msi)
            - Product Code - 279B4CB0-A213-4F94-B224-19D6F5C59942
        - Microsoft ODBC Driver 13.1 for SQL Server
            - [Download](https://arcgisforserver.blob.core.windows.net/public/SQLNativeClients/msodbcsql.msi)
            - Product Code - 7E425BFB-1DEB-499F-8F3F-3522A6E98754
        - Microsoft ODBC Driver 17 for SQL Server
            - [Download](https://arcgisforserver.blob.core.windows.net/public/SQLNativeClients/msodbcsql_17.4.1.1_x64.msi)
            - Product Code - 72AFAF21-33FB-45A5-9468-A9EC07427F82
        - Microsoft SQL Command Line Utility
            - [Download](https://arcgisforserver.blob.core.windows.net/public/SQLNativeClients/MsSqlCmdLnUtils.msi)
            - Product Code - 2E3D1932-4748-4F88-81FC-B92558F64849

    - Download the following setups from My Esri ([https://my.esri.com](https://my.esri.com)) to create an ArcGIS Pro image:
        - ArcGIS Pro
        - ArcGIS License Manager
    - Copy setup files to a temporary folder (C:\Setups).
    - Update the "RemotePath", "ProductId", and "SourcePath" parameters in the Install Configuration JSON file to the name, product ids, and local file paths of the setups respectively. (EnterpriseInstallConfiguration.json for ArcGIS Enterprise or ProInstallConfiguration.json for ArcGIS Pro image. Example files are provided in Azure/Windows/InstallConfigs.)
    - Do one of the following to upload ArcGIS Enterprise or ArcGIS Pro setup files  

       - Use the upload_setups.py script. The instructions to use this script are in the [Appendix](Appendix-Python-Script-to-Upload-ArcGIS-Setup-Files-to-Azure-File-Share) in this wiki.
       - Upload the files manually to AFS.
7. **Edit the packer-parameters.json file** as required. This file is located in the arcgis-packer/Azure/Windows repo. Below is a description of parameters in the file.

| Variable | Description |
|---|---|
| user_client_id  |  The Active Directory service principal associated with your builder. (View service principal ID with $sp.applicationId in Step 2) | 
| user_client_secret |  The password or secret for your service principal. (View the auto-generated password with $plainPassword in Step 2) | 
| user_tenant_id  | Tenant Id - The account identifier with which your client_id and subscription_id are associated. If not specified, the script will use the subscription_id you specify to look up the tenant_id. (Output from $sub.TenantId command in Step 2) | 
| user_subscription_id  | Subscription under which the build will be performed. The service principal specified in user_client_id must have full access to this subscription unless you specify the build_resource_group_name option, in which case the service principal needs to have owner access to the existing resource group specified in build_resource_group_name parameter. (Output from $sub.SubscriptionId command in Step 2) | 
| Azure_ResourceGroupName  |   Resource group under which the final artifact will be stored. | 
| Azure_ImagePrefix  |  VHD prefix. The final artifacts will be named PREFIX-osDisk.UUID and PREFIX-vmTemplate.UUID. | 
| Azure_StorageAccountName  | Storage account under which the final artifact will be stored.  | 
| Azure_StorageContainerName  | Destination container name. Essentially the "directory" where your VHD will be organized in Azure. The captured VHD's URL will be https://<storage_account>.blob.core.windows.net/system/Microsoft.Compute/Images/<capture_container_name>/<capture_name_prefix>.xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.vhd. | 
| Azure_Location  |  Azure data center in which your VM will build. | 
| ArcGIS_Module_Zip_Source_File_Path  |  ArcGIS PowerShell DSC Module zip file path created in the Prerequisites (Version 3.1 or greater). | 
| Install_Config_Source_File_Path  | EnterpriseInstallConfiguration.json or ProInstallConfiguration.json File Path | 
| Use_Azure_Files  | True if using Azure Files for staging ArcGIS setups | 
| Azure_Storage_Acc  | Storage Account Name associated with the AFS where you uploaded the setup files in Step 6. | 
| Azure_Storage_Acc_Key  | Storage Account Key associated with the AFS where you loaded the setup files. | 
| Azure_File_Share_Name  | The name of the Azure FileShare where you loaded the setup files. | 
| Azure_File_Share_Endpoint_Suffix  | Azure FileShare Endpoint Suffix. ex - 'core.window.net' | 

8. **Edit the Install Configuration file** or files you will use with the ArcGIS DSC Module to install ArcGIS software. (EnterpriseInstallConfiguration.json for ArcGIS Enterprise or ProInstallConfiguration.json for ArcGIS Pro image. Example files are provided in Azure/Windows/InstallConfigs.)

| Variable | Description |
|---|---|
| Name | Name of the ArcGIS or external component to install |
| SourcePath | Temporary file path of component's setup |
| RemotePath | If using AFS, the file name of the component setup. If using Blob storage, the SAS URL for the component setup. |
| LocalPath | File path on the build VM where setup will be staged. |
| InstallDir | Installation directory of setup if applicable |
| Arguments | Arguments for silent installation of the setup |
| PathChecked | File path to check the installation of ArcGIS components succeeded |
| ExtractedSetupRelativePath | Relative path of the Setup.exe |
| IsMsi | True if the component setup is an MSI installer |
| ProductId | Product Id of the component to be installed |
| Version | Version of the component to be installed |
| PatchesLocalDir | Folder path on the build VM where patches specified in 'Patches' array will be staged |
| Patches | Array of temporary file paths of component's patches to be installed |

9. **Run Packer build** - Open a Windows command line on the machine where Packer is installed, change directories to the Azure/Windows folder in the directory where you cloned the ArcGIS Packer repository, and run the following:
```
packer build -var-file=packer-parameters.json -only="<pro-image-builder | enterprise-image-builder>" ArcGIS_Azure_Image_Build.json
```

Once the Packer template executes successfully, you can access the image you created using a URL in the following format:  
 ```
https://<Azure_StorageAccountName>.blob.core.windows.net/system/Microsoft.Compute/Images/<Azure_StorageContainerName>/<Azure_ImagePrefix>.xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.vhd
```  
You can use this URL in the ArcGIS Enterprise Cloud Builder for Microsoft Azure.