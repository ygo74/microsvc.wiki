#Generate ssh key to Linux VMs

[Create SSH Key detailed](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/create-ssh-keys-detailed)  

## From Windows 10 computer
* Open command Dos
* Execute Bash
* Execute Following command  
`ssh-keygen -t rsa -b 2048 -f ~/.ssh/.azureuser -C "azureuser"`