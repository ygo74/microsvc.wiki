# Windows

## Kubectl :  
=> kubectl : https://storage.googleapis.com/kubernetes-release/release/v1.9.0/bin/windows/amd64/kubectl.exe  
=> copy in d:\devel\kubernetes\kubectl  
=> Add it to System Path  

to enable remote cluster Management  
> cd C:\users\yourusername (Or wherever your %HOME% directory is)  
> mkdir .kube  
> cd .kube  
> touch config  

## minikube :  
=> minikube : https://github.com/kubernetes/minikube/releases/download/v0.24.1/minikube-windows-amd64    
=> Rename the file in minkube.exe and copy it in d:\devel\minikube
=> Add it to System Path

## Hyper-v Virtual Switch

## Start minikube
minikube.exe start --kubernetes-version="v1.8.0" --vm-driver="hyperv" --memory=1024 --hyperv-virtual-switch="K8_Switch" --v=7 --alsologtostderr






