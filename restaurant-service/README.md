# Restaurant Listing Microservice

Spring Boot microservice for managing restaurant data in a food delivery platform. Provides REST APIs to add and retrieve restaurant information.

## Tech Stack

- **Java 11**, **Spring Boot 3.5.9**, **Spring Cloud 2021.0.7**
- **Spring Data JPA** + **MySQL** (AWS RDS)
- **Netflix Eureka Client** for service discovery
- **MapStruct** + **Lombok** for DTO mapping
- **JaCoCo** + **SonarQube** for code quality
- **Docker** + **Kubernetes** for deployment
- **Jenkins** CI/CD pipeline

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/restaurant/fetchAllRestaurants` | List all restaurants |
| POST | `/restaurant/addRestaurant` | Add a new restaurant |
| GET | `/restaurant/fetchById/{id}` | Get restaurant by ID |

### Example Response

```json
{
  "id": 1,
  "name": "Pizza Palace",
  "address": "123 Main St",
  "city": "London",
  "restaurantDescription": "Best pizzas in town"
}
```

## Entity

```
Restaurant
  - id (Long, auto-generated)
  - name (String)
  - address (String)
  - city (String)
  - restaurantDescription (String)
```

## Getting Started

### Prerequisites

- Java 11+
- Maven 3.8+
- MySQL database
- Eureka Server running on port 8761

### Configuration

| Property | Description |
|----------|-------------|
| `spring.datasource.url` | MySQL connection URL |
| `spring.datasource.username` | DB username |
| `spring.datasource.password` | DB password |
| `eureka.client.serviceUrl.defaultZone` | Eureka server URL |

### Run Locally

```bash
./mvnw spring-boot:run
```

Service starts on **port 9091**.

### Docker

```bash
docker build -t restaurant-listing-ms .
docker run -p 9091:9091 restaurant-listing-ms
```

## CI/CD Pipeline (Jenkins)

1. Maven Build
2. Run Tests
3. SonarQube Analysis (80% coverage threshold)
4. Docker Build & Push
5. Kubernetes Deployment
6. GitOps Image Tag Update

## Related Repositories

- [food-delivery-app](https://github.com/prudhvi10007/food-delivery-app) - Angular frontend
- [food-catalogue-MS](https://github.com/prudhvi10007/food-catalogue-MS) - Calls this service for restaurant details
- [deployment-folder](https://github.com/prudhvi10007/deployment-folder) - K8s manifests

## License

MIT
