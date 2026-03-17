# Product Service

A Spring Boot microservice for product catalog management, inventory tracking, and supplier-product association in the Nexus supply chain platform.

## Overview

The Product Service manages the lifecycle of products in the Nexus ecosystem — from listing by suppliers to inventory updates triggered by orders. It provides RESTful APIs for CRUD operations on products, category-based filtering, supplier lookups, and shortage detection.

## Features

- **Product CRUD** — Create, read, update, and delete products
- **Category Filtering** — Retrieve products by category
- **Supplier Lookup** — Fetch products by supplier ID
- **Tag-Based Search** — Find products matching specific tags
- **Shortage Detection** — Identify products with low inventory
- **OpenAPI Documentation** — Auto-generated Swagger UI
- **Bean Validation** — Input validation on all request payloads
- **Centralized Logging** — Structured JSON logs via Logstash encoder
- **MongoDB Integration** — Document-based storage with Spring Data MongoDB

## Technology Stack

- **Java 21** — Programming language
- **Spring Boot 3.5.7** — Application framework
- **Spring Data MongoDB** — Database integration
- **Spring Validation** — Input validation
- **SpringDoc OpenAPI** — API documentation (Swagger UI)
- **Lombok** — Boilerplate reduction
- **Logstash Logback Encoder** — Structured JSON logging
- **Maven** — Build tool
- **Bruno** — API testing collection

## Quick Start

```bash
cd product-service

# Copy and configure properties
cp src/main/resources/application-template.properties src/main/resources/application.properties
# Edit application.properties with your MongoDB URI

# Build and run
./mvnw clean install
./mvnw spring-boot:run
```

Service runs on `http://localhost:3002`.

## Prerequisites

- **Java 21** or higher
- **Maven 3.8+**
- **MongoDB** (local or MongoDB Atlas)

## Project Structure

```
product-service/
├── pom.xml                                # Maven configuration
├── Dockerfile                             # Docker containerization
├── README.md                              # This file
├── apispec.yaml                           # OpenAPI specification
├── swagger-config.md                      # Swagger configuration notes
├── bruno-product-service/                 # Bruno API test collection
│   ├── Create a new product.bru
│   ├── Retrieves all products.bru
│   ├── Retrieves a product by its ID.bru
│   ├── Updates an existing product.bru
│   ├── Deletes a product by its ID.bru
│   ├── Retrieves products by category.bru
│   ├── Retrieves products by supplier ID.bru
│   ├── Retrieves products that are in shortage.bru
│   └── Retrieves products that match specific tags.bru
├── src/main/java/com/nexus/product_service/
│   ├── ProductServiceApplication.java     # Main application
│   ├── config/
│   │   └── OpenAPIConfig.java             # Swagger/OpenAPI config
│   ├── controller/
│   │   └── ProductController.java         # REST endpoints
│   ├── model/
│   │   └── Product.java                   # Product entity
│   ├── repository/
│   │   └── ProductRepository.java         # Data access layer
│   └── service/
│       └── ProductService.java            # Business logic
└── src/main/resources/
    ├── application-template.properties    # Configuration template
    └── logback-spring.xml                 # Logging configuration
```

## Configuration

### Application Properties

Copy the template and fill in your values:

```bash
cp src/main/resources/application-template.properties src/main/resources/application.properties
```

```properties
spring.application.name=product-service
server.port=3002

# MongoDB Configuration
# Format: mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>?appName=<AppName>
spring.data.mongodb.uri=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/nexus_products?appName=<AppName>
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SPRING_DATA_MONGODB_URI` | MongoDB connection string | — |
| `SERVER_PORT` | Server port | `3002` |

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/product` | Create a new product |
| `GET` | `/api/v1/products` | Retrieve all products |
| `GET` | `/api/v1/products/{id}` | Get product by ID |
| `PUT` | `/api/v1/products/{id}` | Update a product |
| `DELETE` | `/api/v1/products/{id}` | Delete a product |
| `GET` | `/api/v1/products/category/{category}` | Products by category |
| `GET` | `/api/v1/products/supplier/{supplierId}` | Products by supplier |
| `GET` | `/api/v1/products/tags?tags=tag1,tag2` | Products matching tags |
| `GET` | `/api/v1/products/shortage` | Products in shortage |

### Example: Create a Product

```bash
curl -X POST http://localhost:3002/api/v1/product \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Smartphone",
    "category": "Electronics",
    "quantity": 50,
    "price": 499.99,
    "supplierId": "supplier123"
  }'
```

### Example: Get Products by Category

```bash
curl http://localhost:3002/api/v1/products/category/Electronics
```

## API Documentation

Swagger UI is available at runtime:

```
http://localhost:3002/swagger-ui.html
```

OpenAPI spec: [`apispec.yaml`](./apispec.yaml)

## Testing

### Bruno API Collection

Import the `bruno-product-service/` collection into [Bruno](https://www.usebruno.com/) for interactive API testing. The collection includes requests for all CRUD operations and query endpoints.

### Unit Tests

```bash
./mvnw test
```

## Docker

### Build

```bash
docker build -t product-service:latest .
```

### Run

```bash
docker run -p 3002:3002 \
  -e SPRING_DATA_MONGODB_URI="your-mongodb-uri" \
  product-service:latest
```

## Integration

This service is consumed by:

- **API Gateway** — Routes `/nexus/api/v1/product/**` and `/nexus/api/v1/products/**` with `ProductAuthorizationFilter` (requires `SUPPLIER` role for write operations)
- **Order Service** — Fetches product details and updates inventory on order placement
- **Investment Service** — References products in funding requests

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](../LICENSE) for details.