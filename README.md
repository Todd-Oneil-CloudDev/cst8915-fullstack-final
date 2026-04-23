# CST8915 Final
## Todd O'Neil

## Overview
This project is for the Oops all headphones e-commerce store.  It's a microservice application deployed to Azure Kubernetes Service (AKS). Users can place orders on the store-front site, and employees can process those orders through the store-admin portal. Each service is configured with github actions ci/cd capabilites, so htey can be modified independently.

### Architecure
```mermaid
flowchart LR
    subgraph AKS["Azure Kubernetes Service (AKS) Cluster"]
        direction LR

        API[API Gateway / Ingress Controller]

        S1[store-front]
        S2[store-admin]
        S3[product-service]
        S4[order-service]
        S5[mongoDb]
        S6[rabbitMQ]
        S7[Makeline-Service]

        API --> S1
        API --> S2
        API --> S3
        API --> S4
        API --> S7
    end

    User[(Client / Frontend)]
    Empl[(Employee / Frontend)]
    User --> API
    Empl --> API


    S1 --> API
    S2 --> API
    API --> User
    API --> Empl
    S3 --> S5
    S4 --> S6
    S7 --> S6

```

### Links
| Service Name | Link To Resource | Purpose | Docker Hub |
| -------------| -----------------| --------| ---------- |
|store-front   | https://github.com/Todd-Oneil-CloudDev/store-front-L8 | client facing UI| https://hub.docker.com/repository/docker/clouddevac/store_front |
|store-admin   | https://github.com/Todd-Oneil-CloudDev/store-admin-L8 | employee facing UI | https://hub.docker.com/repository/docker/clouddevac/store-admin/general |
|product-service| https://github.com/Todd-Oneil-CloudDev/product-service-L8 | repository for all available products | https://hub.docker.com/repository/docker/clouddevac/product-service |
|order-service | https://github.com/Todd-Oneil-CloudDev/order-service-L8 | service responsible for taking user orders and allowing staff to process them | https://hub.docker.com/repository/docker/clouddevac/order-service/general |
|makeline-service | https://github.com/Todd-Oneil-CloudDev/makeline-service-L8 | processes orders from the message queue | https://hub.docker.com/repository/docker/clouddevac/makeline-service/general |

#### Demo Video Link
https://www.youtube.com/watch?v=zwa6jbrz4cs

### Deployment Instructions
This section explains how to deploy the Oops All Headphones Cloud‑Native Demo Application, consisting of five microservices and a MongoDB database, to a Kubernetes cluster on Azure Kubernetes Service (AKS).
All services are containerized, use ConfigMaps/Secrets for configuration, and are deployed via GitHub Actions CI/CD pipelines.

### Prerequisites
Before deploying, ensure you have the following:
1. Azure CLI installed and authenticated
   - ``` az login ``` 
2. kubectl installed and configured
3. Docker installed and authenticated to GitHub Container Registry
4. GitHub repositories for each microservice:
   - store-front
   - store-admin
   - order-service
   - product-service
   - makeline-service
5. AKS cluster created (via azure portal or azure cli)
6. Connect kubectl to the cluster:
   - ```az aks get-credentials --resource-group <RESOURCE_GROUP> --name <CLUSTER_NAME> ``` 

### Build and Push Docker Images
Build and push docker images to your DockerHub account.  
Modify the supplied aps-all-in-one.yaml to point to each of the DockerHub repositories you created for each service.  
Update the secrets.yaml file with any secrets you have.  
Update the configMap.yaml file with your information.  

Configure you linked aks cluster to use the secrets and configMap files with:
- ``` kubectl apply -f secrets.yaml ```
- ``` kubectl apply -f config-maps.yaml ```

Deploy application to your aks cluster using ``` kubectl apply -f aps-all-in-one.yaml ```.

### Verification
Use the following commands to check the status of all pods and services:
- Pods:
  - ```kubectl get pods ```
- Services:
  - ```kubectl get services```
Note the "external IP" listed for store-front and store-admin after running ``` kubectl get services ```.  
paste the IP address listed for store-front into your browser to view to Client facing UI.  
The same can be done for store-admin.

### Cleanup (Optional)
After you are finished run ``` kubectl delete -f aps-all-in-one.yaml``` to remove resources from the AKS cluster.