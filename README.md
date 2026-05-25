# Azure Kubernetes Service (AKS) — Deployment & Service Lab

## Description
This project deploys a containerized web application on Azure Kubernetes 
Service (AKS). A Deployment maintains 4 replica pods spread across a 
2-node cluster, and a Service of type LoadBalancer exposes the application 
to the internet with a public IP and traffic distribution across the pods. 
All resources are defined as declarative YAML manifests applied with kubectl.

> Note: the deployed application is Microsoft's public demo image 
> (`aks-helloworld`). The focus of this lab is Kubernetes orchestration — 
> cluster, Deployment, Service, scaling and rolling updates — not the 
> application itself.


## Architecture
```
Internet
   │
   ▼
Service (type LoadBalancer)  ──►  Azure Public IP
   │
   │  routes via label  app: helloworld
   ▼
Deployment  ──►  maintains 4 replicas
   │
   ├──► Pod (helloworld, image v1 + TITLE)
   ├──► Pod
   ├──► Pod
   └──► Pod
        running on 2 AKS cluster nodes
```

## Prerequisites
- Azure CLI
- kubectl
- An Azure subscription

## Usage
```bash
# Create the resource group and the AKS cluster
az group create --name rg-aks-lab --location westus
az aks create --resource-group rg-aks-lab --name aks-lab-cluster --node-count 2 --node-vm-size Standard_B2s --generate-ssh-keys

# Connect kubectl to the cluster
az aks get-credentials --resource-group rg-aks-lab --name aks-lab-cluster

# Deploy the application
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml

# Get the public IP of the service
kubectl get service helloworld
```

## Cleanup
An AKS cluster incurs ongoing costs while it runs. Delete all resources when the lab is done:
```bash
az group delete --name rg-aks-lab --yes
```

## What I learned
- The distinction between a node (the underlying Azure VM) and a pod 
  (the running application instance) — a node hosts multiple pods.
- A Deployment works declaratively: its desired state lives in the YAML 
  manifest. Changes made directly via kubectl apply to the cluster but 
  are not persistent (drift) — the manifest must stay the single source of truth.
- A Service identifies pods by their label, not their name, because pod 
  names change whenever pods are recreated (e.g. after an apply or a crash). 
  The label provides a stable way to route traffic.
- How to diagnose a failing pod: spotting an ImagePullBackOff, then using 
  kubectl describe pod to read the Events section, where a "NotFound" 
  error revealed the image tag did not exist.
- A rolling update replaces pods gradually rather than all at once, so 
  the application stays available with no downtime during an update.


## Author
Laura