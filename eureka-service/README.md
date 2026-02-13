# Eureka Service Discovery

Netflix Eureka Server for service registration and discovery in a microservices-based food delivery platform. All backend services register with this server and discover each other through it.

## Tech Stack

- **Java 11**, **Spring Boot 3.5.9**
- **Spring Cloud Netflix Eureka Server**
- **Docker** + **Kubernetes** (StatefulSet)

## How It Works

```
                    +-------------------+
                    |  Eureka Server    |
                    |  (port 8761)      |
                    +-------------------+
                   /    |    |    \
                  /     |    |     \
     Restaurant  Food   Order  User
     Service     Cat.   Svc    Service
     (9091)     (9092)  (9094) (9093)
```

All microservices register themselves on startup and query Eureka to discover other services. This enables LoadBalanced RestTemplate calls using service names instead of hardcoded URLs.

## Getting Started

### Prerequisites

- Java 11+
- Maven 3.8+

### Run Locally

```bash
./mvnw spring-boot:run
```

Eureka dashboard available at `http://localhost:8761`

### Docker

```bash
docker build -t eureka-service .
docker run -p 8761:8761 eureka-service
```

## Kubernetes Deployment

Deployed as a **StatefulSet** with a headless service for stable DNS:

```
eureka-0.eureka-service:8761
```

Microservices connect to Eureka using this K8s DNS name.

## Registered Services

| Service | Port | Description |
|---------|------|-------------|
| RESTAURANT-SERVICE | 9091 | Restaurant management |
| FOOD-CATALOGUE-SERVICE | 9092 | Food items & menus |
| USER-SERVICE | 9093 | User management |
| ORDER-SERVICE | 9094 | Order processing |

## Related Repositories

- [restaurant-listing-ms](https://github.com/prudhvi10007/restaurant-listing-ms)
- [food-catalogue-MS](https://github.com/prudhvi10007/food-catalogue-MS)
- [order-service](https://github.com/prudhvi10007/order-service)
- [user-info](https://github.com/prudhvi10007/user-info)
- [deployment-folder](https://github.com/prudhvi10007/deployment-folder) - K8s manifests

## License

MIT
