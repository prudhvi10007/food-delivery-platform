# Food Catalogue Microservice

Spring Boot microservice for managing food items and menus in a food delivery platform. Aggregates food items with restaurant details via inter-service communication.

## Tech Stack

- **Java 17**, **Spring Boot 3.5.9**, **Spring Cloud 2025.0.1**
- **Spring Data JPA** + **MySQL** (AWS RDS)
- **Netflix Eureka Client** for service discovery
- **LoadBalanced RestTemplate** for inter-service calls
- **MapStruct** + **Lombok** for DTO mapping
- **Docker** + **Kubernetes** for deployment

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/foodCatalogue/addFoodItem` | Add a food item to a restaurant's menu |
| GET | `/foodCatalogue/fetchRestaurantAndFoodItemsById/{restaurantId}` | Get restaurant details with full menu |

### Example Response (GET)

```json
{
  "foodItemsList": [
    {
      "id": 1,
      "itemName": "Margherita Pizza",
      "itemDescription": "Classic cheese pizza",
      "isVeg": true,
      "price": 9.99,
      "restaurantId": 1,
      "quantity": 0
    }
  ],
  "restaurant": {
    "id": 1,
    "name": "Pizza Palace",
    "address": "123 Main St",
    "city": "London",
    "restaurantDescription": "Best pizzas in town"
  }
}
```

## Entity

```
FoodItem
  - id (Long, auto-generated)
  - itemName (String)
  - itemDescription (String)
  - isVeg (Boolean)
  - price (Double)
  - restaurantId (Integer)
  - quantity (Integer, default 0)
```

## Service Integration

This service calls **Restaurant Listing Service** via LoadBalanced RestTemplate:

```
Food Catalogue --> (HTTP GET) --> RESTAURANT-SERVICE/restaurant/fetchById/{id}
```

Eureka handles service discovery so no hardcoded URLs are needed.

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- MySQL database
- Eureka Server running on port 8761
- Restaurant Listing Service running on port 9091

### Run Locally

```bash
./mvnw spring-boot:run
```

Service starts on **port 9092**.

### Docker

```bash
docker build -t food-catalogue-ms .
docker run -p 9092:9092 food-catalogue-ms
```

## Related Repositories

- [food-delivery-app](https://github.com/prudhvi10007/food-delivery-app) - Angular frontend
- [restaurant-listing-ms](https://github.com/prudhvi10007/restaurant-listing-ms) - Restaurant data (dependency)
- [order-service](https://github.com/prudhvi10007/order-service) - Order processing
- [deployment-folder](https://github.com/prudhvi10007/deployment-folder) - K8s manifests

## License

MIT
