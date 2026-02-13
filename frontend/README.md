# Food Delivery App - Frontend

Angular 16 single-page application for a food delivery platform. Browse restaurants, view menus, and place orders.

## Architecture

This is the frontend for a microservices-based food delivery system:

```
Angular App (this repo)
    |
    +-- Restaurant Service (port 9091) --> Browse restaurants
    +-- Food Catalogue Service (port 9092) --> View menu items
    +-- Order Service (port 9094) --> Place orders
    +-- User Service (port 9093) --> User management
    +-- Eureka (port 8761) --> Service discovery
```

## Tech Stack

- **Framework:** Angular 16
- **Language:** TypeScript 5.0
- **Styling:** CSS, Bootstrap
- **HTTP:** Angular HttpClient with RxJS
- **Containerization:** Docker
- **CI/CD:** Jenkins (build, Docker push, GitOps image tag update)
- **Deployment:** AWS EKS via ArgoCD

## Features

- Restaurant listing with search
- Food catalogue / menu view per restaurant
- Order placement with item selection
- Responsive UI

## API Endpoints Consumed

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/restaurant/fetchAllRestaurants` | List all restaurants |
| GET | `/foodCatalogue/fetchRestaurantAndFoodItemsById/{id}` | Get restaurant menu |
| POST | `/order/saveOrder` | Place an order |

## Getting Started

### Prerequisites

- Node.js 12.x - 16.x
- npm 6+
- Angular CLI 16

### Run Locally

```bash
npm install
ng serve
```

Open `http://localhost:4200`

### Build for Production

```bash
ng build --configuration production
```

### Docker

```bash
docker build -t food-delivery-app-fe .
docker run -p 80:80 food-delivery-app-fe
```

## Project Structure

```
src/app/
  +-- header/              # Navigation bar
  +-- restaurant-listing/  # Restaurant browse page
  +-- food-catalogue/      # Menu items per restaurant
  +-- order-summary/       # Checkout and order placement
  +-- services/            # HTTP services (Restaurant, FoodItem, Order)
```

## Related Repositories

- [restaurant-listing-ms](https://github.com/prudhvi10007/restaurant-listing-ms) - Restaurant backend
- [food-catalogue-MS](https://github.com/prudhvi10007/food-catalogue-MS) - Food items backend
- [order-service](https://github.com/prudhvi10007/order-service) - Order processing
- [user-info](https://github.com/prudhvi10007/user-info) - User management
- [eureka-service](https://github.com/prudhvi10007/eureka-service) - Service discovery
- [deployment-folder](https://github.com/prudhvi10007/deployment-folder) - K8s manifests & GitOps

## License

MIT
