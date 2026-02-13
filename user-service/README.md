# User Info Microservice

Spring Boot microservice for user registration and management in a food delivery platform. Provides REST APIs to create and retrieve user profiles.

## Tech Stack

- **Java 17**, **Spring Boot 4.0.1**, **Spring Cloud 2025.1.0**
- **Spring Data JPA** + **MySQL** (AWS RDS)
- **Netflix Eureka Client** for service discovery
- **MapStruct** + **Lombok** for DTO mapping
- **Docker** + **Kubernetes** for deployment

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/user/addUser` | Register a new user |
| GET | `/user/fetchUserById/{userId}` | Get user details by ID |

### Example Response

```json
{
  "userId": 1,
  "userName": "john_doe",
  "userPassword": "***",
  "address": "456 Oak Ave",
  "city": "London"
}
```

## Entity

```
User
  - userId (Long, auto-generated)
  - userName (String)
  - userPassword (String)
  - address (String)
  - city (String)
```

## Getting Started

### Prerequisites

- Java 17+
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

Service starts on **port 9093**.

### Docker

```bash
docker build -t user-info .
docker run -p 9093:9093 user-info
```

## Related Repositories

- [food-delivery-app](https://github.com/prudhvi10007/food-delivery-app) - Angular frontend
- [order-service](https://github.com/prudhvi10007/order-service) - Fetches user details from this service
- [deployment-folder](https://github.com/prudhvi10007/deployment-folder) - K8s manifests

## License

MIT
