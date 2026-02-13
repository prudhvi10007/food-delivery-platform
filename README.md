# Food Delivery Platform

A full-stack food delivery application built with **Angular** frontend and **Spring Boot** microservices, deployed on **AWS EKS** using **ArgoCD GitOps**.

## Architecture

```
                            AWS EKS Cluster
 +------------------------------------------------------------------+
 |                                                                    |
 |    +------------+                                                  |
 |    |  Angular   |    AWS ALB Ingress                               |
 |    |  Frontend  |<-- (port 80) <-- Users                           |
 |    +-----+------+                                                  |
 |          |                                                         |
 |          | REST API calls                                          |
 |          |                                                         |
 |    +-----v--------------+                                          |
 |    |  Eureka Discovery  |  (port 8761, StatefulSet)                |
 |    +----+----+----+-----+                                          |
 |         |    |    |                                                |
 |    +----v--+ | +--v-------+ +-------v--+  +--------+              |
 |    |Restaur| | |Food      | |Order     |  |User    |              |
 |    |Service| | |Catalogue | |Service   |  |Service |              |
 |    |(9091) | | |(9092)    | |(9094)    |  |(9093)  |              |
 |    +---+---+ | +----+-----+ +----+-----+  +---+----+              |
 |        |     |      |            |             |                   |
 +------------------------------------------------------------------+
          |            |            |             |
     +----v------------v------+  +-v-----------+ |
     |   AWS RDS MySQL        |  | MongoDB     | |
     |  - restaurantdb        |  | Atlas       | |
     |  - foodcataloguedb     |  | - orderdb   | |
     |  - userdb       <------+--+-------------+-+
     +------------------------+  +-------------+
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Angular 16, TypeScript 5, RxJS |
| **Backend** | Java 17, Spring Boot 3.x/4.x, Spring Cloud |
| **Service Discovery** | Netflix Eureka |
| **Databases** | MySQL (AWS RDS), MongoDB Atlas |
| **Containerization** | Docker |
| **Orchestration** | Kubernetes (AWS EKS) |
| **GitOps/CD** | ArgoCD with Image Updater |
| **CI** | Jenkins, SonarQube |
| **DTO Mapping** | MapStruct, Lombok |

## Project Structure

```
food-delivery-platform/
+-- frontend/                  # Angular 16 SPA
+-- restaurant-service/        # Restaurant CRUD (Spring Boot + MySQL)
+-- food-catalogue-service/    # Food items & menus (Spring Boot + MySQL)
+-- order-service/             # Order processing (Spring Boot + MongoDB)
+-- user-service/              # User management (Spring Boot + MySQL)
+-- eureka-service/            # Service discovery (Netflix Eureka)
+-- deployment/                # K8s manifests, ArgoCD config, Ingress
```

## Services Overview

| Service | Port | Database | Description |
|---------|------|----------|-------------|
| **frontend** | 80 | - | Angular SPA for browsing restaurants, viewing menus, placing orders |
| **restaurant-service** | 9091 | MySQL | CRUD for restaurants (name, address, city, description) |
| **food-catalogue-service** | 9092 | MySQL | Food items per restaurant, aggregates with restaurant details |
| **order-service** | 9094 | MongoDB | Order placement with food items, restaurant, and user data |
| **user-service** | 9093 | MySQL | User registration and profile management |
| **eureka-service** | 8761 | - | Service registry and discovery for all microservices |

## API Endpoints

### Restaurant Service
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/restaurant/fetchAllRestaurants` | List all restaurants |
| POST | `/restaurant/addRestaurant` | Add restaurant |
| GET | `/restaurant/fetchById/{id}` | Get by ID |

### Food Catalogue Service
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/foodCatalogue/addFoodItem` | Add food item |
| GET | `/foodCatalogue/fetchRestaurantAndFoodItemsById/{id}` | Get restaurant with menu |

### Order Service
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/order/saveOrder` | Place an order |

### User Service
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/user/addUser` | Register user |
| GET | `/user/fetchUserById/{id}` | Get user details |

## Getting Started

### Prerequisites

- Java 17+
- Node.js 12-16 + npm 6+
- Maven 3.8+
- MySQL
- MongoDB
- Docker (optional)

### 1. Start Eureka Server

```bash
cd eureka-service
./mvnw spring-boot:run
```

Dashboard: `http://localhost:8761`

### 2. Start Backend Services

```bash
# In separate terminals:
cd restaurant-service && ./mvnw spring-boot:run
cd food-catalogue-service && ./mvnw spring-boot:run
cd user-service && ./mvnw spring-boot:run
cd order-service && ./mvnw spring-boot:run
```

### 3. Start Frontend

```bash
cd frontend
npm install
ng serve
```

Open `http://localhost:4200`

### Docker Compose (All Services)

```bash
docker-compose up --build
```

### Kubernetes (AWS EKS)

```bash
kubectl apply -f deployment/aws/
```

Or use ArgoCD:

```bash
kubectl apply -f deployment/application\ resource/application.yml
```

## Service Communication

All inter-service calls use **LoadBalanced RestTemplate** with Eureka discovery:

```
Frontend --> Restaurant Service
Frontend --> Food Catalogue Service --> Restaurant Service (for details)
Frontend --> Order Service --> User Service (for user details)
```

No hardcoded URLs - Eureka handles service resolution.

## License

MIT
