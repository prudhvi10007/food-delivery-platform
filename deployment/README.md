# Deployment Configuration - Food Delivery Platform

Centralized Kubernetes manifests, ArgoCD configuration, and infrastructure-as-code for the food delivery microservices platform. Deployed on **AWS EKS** with **GitOps** via ArgoCD.

## Architecture

```
                         AWS EKS Cluster
+----------------------------------------------------------------+
|                                                                  |
|   +-----------+    +-------------+    +----------+    +-------+ |
|   | Angular   |    | Restaurant  |    | Food     |    | Order | |
|   | Frontend  |    | Service     |    | Catalogue|    | Svc   | |
|   | (80)      |    | (9091)      |    | (9092)   |    | (9094)| |
|   +-----------+    +-------------+    +----------+    +-------+ |
|                                                                  |
|   +-------+    +------------------+    +--------------------+   |
|   | User  |    | Eureka Discovery |    | AWS ALB Ingress    |   |
|   | Svc   |    | (8761)           |    | Controller         |   |
|   | (9093)|    | (StatefulSet)    |    +--------------------+   |
|   +-------+    +------------------+                              |
+----------------------------------------------------------------+
        |                   |
   +----------+      +-------------+
   | AWS RDS  |      | MongoDB     |
   | MySQL    |      | Atlas       |
   +----------+      +-------------+
```

## Repository Structure

```
.
+-- application resource/
|   +-- application.yml          # ArgoCD Application manifest
+-- aws/
|   +-- angular-manifest.yml     # Frontend deployment & service
|   +-- configmap.yml            # Database URLs & Eureka address
|   +-- eureka-manifest.yml      # Eureka StatefulSet & headless service
|   +-- food-catalogue-manifest.yml
|   +-- ingress.yml              # AWS ALB Ingress rules
|   +-- order-manifest.yml
|   +-- restaurant-manifest.yml
|   +-- secret.yml               # DB credentials (base64)
|   +-- user-manifest.yml
+-- ingress controller/
    +-- v2_4_7_full_modified.yaml  # AWS ALB Ingress Controller
```

## Infrastructure

| Component | Service | Details |
|-----------|---------|---------|
| **Compute** | AWS EKS | Kubernetes cluster (eu-west-2) |
| **Database** | AWS RDS MySQL | restaurantdb, foodcataloguedb, userdb |
| **Database** | MongoDB Atlas | orderdb |
| **Load Balancer** | AWS ALB | Ingress controller |
| **Registry** | Docker Hub | `prthondapu/*` images |
| **GitOps** | ArgoCD | Auto-sync with image updater |

## Services Deployed

| Service | Image | Port |
|---------|-------|------|
| Angular Frontend | `prthondapu/food-delivery-app-fe` | 80 |
| Restaurant Service | `prthondapu/restaurantlisting-service` | 9091 |
| Food Catalogue | `prthondapu/foodcatalogue-service` | 9092 |
| User Service | `prthondapu/user-service` | 9093 |
| Order Service | `prthondapu/order-service` | 9094 |
| Eureka Server | `prthondapu/eureka-server` | 8761 |

## GitOps with ArgoCD

ArgoCD monitors this repository and auto-syncs deployments:

- **Auto-sync** enabled with self-healing
- **Image Updater** automatically detects new Docker images
- Jenkins/CI pipelines update image tags in manifests after builds

## Deploying

### Prerequisites

- AWS CLI configured
- `kubectl` connected to EKS cluster
- ArgoCD installed on cluster

### Apply Manually

```bash
kubectl apply -f aws/configmap.yml
kubectl apply -f aws/secret.yml
kubectl apply -f aws/eureka-manifest.yml
kubectl apply -f aws/restaurant-manifest.yml
kubectl apply -f aws/food-catalogue-manifest.yml
kubectl apply -f aws/user-manifest.yml
kubectl apply -f aws/order-manifest.yml
kubectl apply -f aws/angular-manifest.yml
kubectl apply -f aws/ingress.yml
```

### Via ArgoCD

```bash
kubectl apply -f "application resource/application.yml"
```

ArgoCD will handle the rest.

## Related Repositories

- [food-delivery-app](https://github.com/prudhvi10007/food-delivery-app) - Angular frontend
- [restaurant-listing-ms](https://github.com/prudhvi10007/restaurant-listing-ms)
- [food-catalogue-MS](https://github.com/prudhvi10007/food-catalogue-MS)
- [order-service](https://github.com/prudhvi10007/order-service)
- [user-info](https://github.com/prudhvi10007/user-info)
- [eureka-service](https://github.com/prudhvi10007/eureka-service)

## License

MIT
