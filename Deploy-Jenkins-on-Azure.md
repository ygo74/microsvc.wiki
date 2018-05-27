# Preparation
Create a resource group  

> az group create --name ResourceGroupJenkinsCI --location westeurope  

Create a VM  
cloud-init-jenkins.yml file is in ContinuousIntegration  
> az vm create --resource-group myResourceGroupJenkins \
>   --name myVM \
>   --image UbuntuLTS \
>   --admin-username azureuser \
>   --generate-ssh-keys \
>   --custom-data cloud-init-jenkins.yml