Follow these instructions to create a custom Microsoft Azure image to deploy ArcGIS Enterprise or ArcGIS Pro on Microsoft Azure.

## Prerequisites
- Install [Packer](https://www.packer.io/intro/getting-started/install.html) from HashiCorp on a local machine.
- Obtain an Azure subscription.
- Download [ArcGIS PowerShell DSC Module](https://github.com/Esri/arcgis-powershell-dsc) version 5.0.0, unzip the downloaded file and place the contents in a local directory. Create a zip file of all the contents of the Modules/ArcGIS folder in the local directory. You will provide the location of this zip file in the packer-parameters.json file (Step 7).  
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
        - ArcGIS Server (Setup + Volume)
        - Portal for ArcGIS (Setup + Volume)
        - ArcGIS Data Store (Setup + Volume)
        - ArcGIS Notebook Server
        - ArcGIS GeoEvent Server
        - ArcGIS Mission Server
        - Web Styles
        - ArcGIS Web Adaptor IIS
        - ArcGIS Workflow Manager Server
    - Download the following setups from My Esri ([https://my.esri.com](https://my.esri.com)) to create an ArcGIS Pro image:
        - ArcGIS Pro
        - ArcGIS License Manager
    - For ArcGIS Enterprise and Pro images, download the following setups using the Download link provided:
        - Microsoft ASP.NET Core Runtime - Windows Hosting Bundle 8.x
            - [Download](https://builds.dotnet.microsoft.com/dotnet/aspnetcore/Runtime/8.0.21/dotnet-hosting-8.0.21-win.exe)
        - Microsoft Web Deploy 3.6
            - [Download](https://links.esri.com/download-web-deploy)
        - Microsoft ODBC Driver 17 for SQL Server (17.10.6.1)
            - [Download](https://download.microsoft.com/download/6/f/f/6ffefc73-39ab-4cc0-bb7c-4093d64c2669/en-US/17.10.6.1/x64/msodbcsql.msi)
            - Product Code - 0E0F96AC-80DE-4400-A40C-429D63293651
        - Microsoft ODBC Driver 18 for SQL Server (18.5.2.1)
            - [Download](https://download.microsoft.com/download/48a8e0c3-556b-4012-ba65-fcea935447f2/amd64/1033/msodbcsql.msi)
            - Product Code - 55422B70-0DE4-4793-8872-A44B58683F33
        - Microsoft SQL Command Line Utility 15
            - [Download](https://download.microsoft.com/download/a/a/4/aa47b3b0-9f67-441d-8b00-e74cd845ea9f/EN/x64/MsSqlCmdLnUtils.msi)
            - Product Code - 6F11B2D6-193B-4216-A8E6-D7092834F8FB
    - Copy setup files to a temporary folder (C:\Setups).
    - Update the "RemotePath", "ProductId", and "SourcePath" parameters in the Install Configuration JSON file to the name, product ids, and local file paths of the setups respectively. (EnterpriseInstallConfiguration.json for ArcGIS Enterprise or ProInstallConfiguration.json for ArcGIS Pro image. Example files are provided in Azure/Windows/InstallConfigs.)
    - Do one of the following to upload ArcGIS Enterprise or ArcGIS Pro setup files  

       - Use the upload_setups.py script. The instructions to use this script are in the [Appendix](Appendix-Python-Script-to-Upload-ArcGIS-Setup-Files-to-Azure-File-Share) in this wiki.
       - Upload the files manually to AFS.
7. **Edit the packer-parameters.json file** as required. This file is located in the arcgis-packer/Azure/Windows repo. Below is a description of parameters in the file.

| Variable | Description |
|---|---|
| Azure_ClientId |  The Active Directory service principal associated with your builder. (View service principal ID with $sp.applicationId in Step 2) | 
| Azure_ClientSecret |  The password or secret for your service principal. (View the auto-generated password with $plainPassword in Step 2) | 
| Azure_TenantId  | Tenant Id - The account identifier with which your client_id and subscription_id are associated. If not specified, the script will use the subscription_id you specify to look up the tenant_id. (Output from $sub.TenantId command in Step 2) | 
| Azure_SubscriptionId  | Subscription under which the build will be performed. The service principal specified in user_client_id must have full access to this subscription unless you specify the build_resource_group_name option, in which case the service principal needs to have owner access to the existing resource group specified in build_resource_group_name parameter. (Output from $sub.SubscriptionId command in Step 2) | 
| Azure_Location  |  Azure data center in which your VM will build. |
| Azure_ResourceGroupName  |   Resource group under which the final artifact will be stored. | 
| Azure_ComputeGalleryName | Destination Shared Compute Gallery Name |
| Azure_ComputeGalleryReplicationRegion | Azure datacenter in which your Compute Gallery VM Image will be replicated. ex - East US |
| Azure_ImageName | Shared Compute Gallery VM Image Definition Name |
| Azure_ImageVersion | Shared Compute Gallery VM Image Version> |
| Install_Config_Source_File_Path  | EnterpriseInstallConfiguration.json or ProInstallConfiguration.json File Path | 
| ArcGIS_Module_Zip_Source_File_Path  |  ArcGIS PowerShell DSC Module zip file path created in the Prerequisites (Version 3.1 or greater). | 
| Use_Azure_Files  | True if using Azure Files for staging ArcGIS setups | 
| Azure_ArtifactsStorageAccountName | Storage Account Name associated with the AFS where you uploaded the setup files in Step 6. | 
| Azure_ArtifactsStorageAccountKey | Storage Account Key associated with the AFS where you loaded the setup files. | 
| Azure_ArtifactsStorageFileShareName | The name of the Azure FileShare where you loaded the setup files. | 
| Azure_ArtifactsStorageFileShareEnpointSuffix | Azure FileShare Endpoint Suffix. ex - 'core.window.net' | 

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

Once the Packer template executes successfully, you can access the image in Shared Compute Gallery `Azure_ComputeGalleryName` and Image Definition Name `Azure_ImageVersion`
You can use this Shared Image Gallery in the ArcGIS Enterprise Cloud Builder 12.0 for Microsoft Azure.