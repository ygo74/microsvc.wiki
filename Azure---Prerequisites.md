# Create Service Principal

## Prerequisites
Have an Azure subscription :)


## Service for PowerShell Automation
Source : [Create an Azure service principal with Azure PowerShell](https://docs.microsoft.com/fr-fr/powershell/azure/create-azure-service-principal-azureps?view=azurermps-6.2.0)  

### Create an Application
`New-AzureRmADApplication -DisplayName "MESF_Powershell" -HomePage "https://github.com/ygo74" -Id
entifierUris "http://MESF_Powershell"`

### Create Service Principal Name
```
test  
test2
```

## Service For ACR
Source :  
* [Azure Command line](https://docs.microsoft.com/fr-fr/cli/azure/create-an-azure-service-principal-azure-cli?toc=%2Fazure%2Fazure-resource-manager%2Ftoc.json&view=azure-cli-latest)  

Name : mesf.acr  
`az ad sp create-for-rbac --name mesf.acr`  

Get the result :
`az ad sp show --id http://mesf.acr --output json`

> Portal : Azure Active Directory => Inscription des applications  
