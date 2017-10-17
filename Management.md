# Docker
[Docker commands](https://docs.docker.com/engine/reference/commandline/docker/)  

## Images
docker pull microsoft/nanoserver

## Local Folders
Windows : Move local folders
Save current docker images :
>docker save -o d:\basefarm\docker.bck  

**Don't copy file. Too much files, path too long**

Stop docker :  
>Stop-service docker  
>Stop-service com.docker.service

Modify configuration file
Configuration file location : "C:\ProgramData\Docker\config\daemon.json"
Add line "graph": "D:\\Basefarm\\Docker"
>{
>  "registry-mirrors":[],
>  "insecure-registries":[],
>  "debug":true,
>  "experimental": true,
>  "graph": "D:\\Basefarm\\Docker"
>}

Restart docker :  
>Start-service com.docker.service
+ Start Manually docker (equal create a new Windows service docker)

Reload images :  
>docker save -o d:\basefarm\docker.bck  

# Service Fabric Cluster
## Stop / Start Services
>Stop-Service FabricHostSvc  
>Start-Service FabricHostSvc  
## Local Folders
### Move to new location (with dev cluster)
> cd C:\Program Files\Microsoft SDKs\Service Fabric\ClusterSetup  
>.\DevClusterSetup.ps1 -PathToClusterDataRoot D:\Basefarm\SfDevCluster\data -PathToClusterLogRoot D:\Basefarm\SfDevCluster\logs