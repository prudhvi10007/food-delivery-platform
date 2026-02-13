# Order Service

Spring Boot microservice for processing and managing food delivery orders. Uses MongoDB for flexible document storage and integrates with other services via Eureka discovery.

## Tech Stack

- **Java 17**, **Spring Boot 4.0.1**, **Spring Cloud 2025.1.0**
- **Spring Data MongoDB** (MongoDB Atlas)
- **Netflix Eureka Client** for service discovery
- **LoadBalanced RestTemplate** for inter-service calls
- **MapStruct** + **Lombok** for DTO mapping
- **Docker** + **Kubernetes** for deployment

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/order/saveOrder` | Place a new order with items and restaurant details |

### Example Request

```json
POST /order/saveOrder
{
  "foodItemsList": [
    {
      "itemName": "Margherita Pizza",
      "itemDescription": "Classic cheese pizza",
      "isVeg": true,
      "price": 9.99,
      "restaurantId": 1,
      "quantity": 2
    }
  ],
  "restaurant": {
    "id": 1,
    "name": "Pizza Palace"
  },
  "userDTO": {
    "userId": 1,
    "userName": "john_doe"
  }
}
```

## Entity (MongoDB Document)

```
Order
  - orderId (Long, custom sequence-generated)
  - foodItemsList (List<FoodItemsDTO>)
  - restaurant (Restaurant)
  - userDTO (UserDTO)
```

Uses a custom sequence generator since MongoDB doesn't support auto-increment IDs.

## Service Integration

- Fetches user details from **USER-SERVICE** via LoadBalanced RestTemplate
- Service discovery through Eureka (no hardcoded URLs)

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- MongoDB (local or Atlas)
- Eureka Server running on port 8761

### Configuration

| Property | Description |
|----------|-------------|
| `spring.data.mongodb.uri` | MongoDB connection string |
| `spring.data.mongodb.database` | Database name (`orderdb`) |
| `eureka.client.serviceUrl.defaultZone` | Eureka server URL |

### Run Locally

```bash
./mvnw spring-boot:run
```

Service starts on **port 9094**.

### Docker

```bash
docker build -t order-service .
docker run -p 9094:9094 order-service
```

## Related Repositories

- [food-delivery-app](https://github.com/prudhvi10007/food-delivery-app) - Angular frontend (calls this service)
- [user-info](https://github.com/prudhvi10007/user-info) - User details (dependency)
- [food-catalogue-MS](https://github.com/prudhvi10007/food-catalogue-MS) - Food items
- [deployment-folder](https://github.com/prudhvi10007/deployment-folder) - K8s manifests

## License

MIT
