Follow these instructions to create a custom Microsoft Azure image to deploy ArcGIS Enterprise or ArcGIS Pro on Microsoft Azure.

## Prerequisites
- Install [Packer](https://www.packer.io/intro/getting-started/install.html) from HashiCorp on a local machine.
- Obtain an Azure subscription.
- Download [ArcGIS PowerShell DSC Module](https://github.com/Esri/arcgis-powershell-dsc) version 4.3.0, unzip the downloaded file and place the contents in a local directory. Create a zip file of all the contents of the Modules/ArcGIS folder in the local directory. You will provide the location of this zip file in the packer-parameters.json file (Step 7).  
- Clone the [ArcGIS Packer](https://github.com/Esri/arcgis-packer) GitHub repository.
