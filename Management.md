# Docker
[Docker commands](https://docs.docker.com/engine/reference/commandline/docker/)  

## Images
docker pull microsoft/nanoserver

## Local Folders
Windows : Move local folders
Save current docker images :
>docker save -o d:\basefarm\docker.bck  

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
