# Create Service Principal
Source :  
* [Azure Command line](https://docs.microsoft.com/fr-fr/cli/azure/create-an-azure-service-principal-azure-cli?toc=%2Fazure%2Fazure-resource-manager%2Ftoc.json&view=azure-cli-latest)

## Service For ACR
Name : mesf.acr  
`az ad sp create-for-rbac --name mesf.acr`  

Get the result :
`az ad sp show --id http://mesf.acr --output json`

> Portal : Azure Active Directory => Inscription des applications  
