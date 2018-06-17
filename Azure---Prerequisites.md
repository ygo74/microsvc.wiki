# Create Service Principal

## Prerequisites
Have an Azure subscription :)

| Service Principal | Application | Goal |
| ----------------- | ----------- | ---- |
| PowerShell Scripting | MESF_Powershell | Execute PowerShell Scripting without interactive login |
| Container Registry | mesf.acr | Connect to Azure Container Registry from others Tools |

## Service for PowerShell scripts
Source : [Create an Azure service principal with Azure PowerShell](https://docs.microsoft.com/fr-fr/powershell/azure/create-azure-service-principal-azureps?view=azurermps-6.2.0)  

### Create an Application

```powerShell
#Create a specific Application
New-AzureRmADApplication -DisplayName "MESF_Powershell" `
                         -HomePage "https://github.com/ygo74" `
                         -IdentifierUris "http://MESF_Powershell"  
```

### Create Service Principal Name

```powershell
#Get the application  
$mesf_Application = Get-AzureRmADApplication -IdentifierUri http://MESF_Powershell  

#Generate password  
Add-Type -Assembly System.Web  
$password = [System.Web.Security.Membership]::GeneratePassword(16,3)  
$securePassword = ConvertTo-SecureString -Force -AsPlainText -String $password  

#Create the principal
$mesf_Application_sp = New-AzureRmADServicePrincipal -ApplicationId $mesf_Application.ApplicationId `
                                                     -Password $securePassword

#Connect with the service principal
$currentContext = Get-AzureRmContext

$cred = new-object -typename System.Management.Automation.PSCredential `
     -argumentlist $mesf_Application.ApplicationId, $SecurePassword


```  

### Assign a role (Mandatory)
```
$mesf_Application_sp = Get-AzureRmADServicePrincipal -ServicePrincipalName "http://MESF_Powershell"  

New-AzureRmRoleAssignment -ResourceGroupName MESF `
                          -ObjectId $mesf_Application_sp.Id `
                          -RoleDefinitionName Contributor  

```  


### Save the context  
```
Connect-AzureRmAccount -Credential $cred -ServicePrincipal `
                       -TenantId $currentContext.Tenant  

Enable-AzureRmContextAutosave  


```  

## Service For ACR
Source :  
* [Azure Command line](https://docs.microsoft.com/fr-fr/cli/azure/create-an-azure-service-principal-azure-cli?toc=%2Fazure%2Fazure-resource-manager%2Ftoc.json&view=azure-cli-latest)  

Name : mesf.acr  
`az ad sp create-for-rbac --name mesf.acr`  

Get the result :
`az ad sp show --id http://mesf.acr --output json`

> Portal : Azure Active Directory => Inscription des applications  
