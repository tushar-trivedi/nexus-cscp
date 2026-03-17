# Investment Service

Microservice responsible for managing **funding requests** and **investments** within the Nexus platform. Suppliers can create funding requests for their products, and investors can invest in those requests and receive returns.

## Tech Stack

| Layer        | Technology                          |
|--------------|-------------------------------------|
| Language     | Java 21                             |
| Framework    | Spring Boot 3.5.7                   |
| Database     | MongoDB Atlas (Spring Data MongoDB) |
| API Docs     | SpringDoc OpenAPI (Swagger UI)      |
| Build Tool   | Maven                               |
| Logging      | SLF4J + Logback (ELK-ready)         |

## API Endpoints

Base path: `/api/v1/funding-requests`

| Method | Endpoint                              | Description                        | Auth Header     |
|--------|---------------------------------------|------------------------------------|-----------------|
| POST   | `/`                                   | Create a new funding request       | `X-User-Id`     |
| GET    | `/`                                   | Get all funding requests           | —               |
| GET    | `/{requestId}`                        | Get funding request by ID          | —               |
| PUT    | `/{requestId}`                        | Update a funding request           | `X-User-Id`     |
| POST   | `/{requestId}/investment`             | Invest in a funding request        | `X-User-Id`     |
| POST   | `/{requestId}/distribute-returns`     | Distribute returns to investors    | —               |
| GET    | `/mine`                               | Get funding requests by funder     | `X-User-Id`     |

## Project Structure

```
investment-service/
├── src/main/java/com/nexus/investment_service/
│   ├── InvestmentServiceApplication.java    # Application entry point
│   ├── config/
│   │   └── WebClientConfig.java             # WebClient configuration
│   ├── controller/
│   │   └── FundingRequestController.java    # REST API endpoints
│   ├── dto/
│   │   ├── FundingInvestmentDTO.java        # Investment request payload
│   │   ├── FundingRequestCreationDTO.java   # Create request payload
│   │   ├── FundingRequestUpdateDTO.java     # Update request payload
│   │   └── UserUpdateRequestDTO.java        # User wallet update payload
│   ├── model/
│   │   └── FundingRequest.java              # MongoDB document model
│   ├── repository/
│   │   └── FundingRequestRepository.java    # Spring Data MongoDB repository
│   ├── service/
│   │   └── FundingRequestService.java       # Business logic
│   └── utils/
│       ├── Constants.java                   # Application constants
│       └── Validation.java                  # Input validation utilities
├── src/main/resources/
│   ├── application-template.properties      # Configuration template
│   ├── logback-spring.xml                   # Logging config (ELK)
│   └── static/
│       └── apispec.yaml                     # OpenAPI specification
├── src/test/java/com/nexus/investment_service/
│   ├── InvestmentServiceApplicationTests.java
│   └── service/
│       └── FundingRequestServiceTest.java
├── Dockerfile
└── pom.xml
```

## Getting Started

### Prerequisites

- Java 21+
- Maven 3.9+
- MongoDB Atlas cluster (or local MongoDB)

### Configuration

1. Copy the template configuration:
   ```bash
   cp src/main/resources/application-template.properties src/main/resources/application.properties
   ```
2. Update `application.properties` with your MongoDB connection string and other settings.

### Build & Run

```bash
# Build
./mvnw clean package -DskipTests

# Run
./mvnw spring-boot:run

# Or run the JAR directly
java -jar target/investment-service-0.0.1-SNAPSHOT.jar
```

The service starts on **port 3004** by default.

### Docker

```bash
docker build -t investment-service .
docker run -p 3004:3004 \
  -e SPRING_DATA_MONGODB_URI=mongodb+srv://<user>:<pass>@<cluster>/funding_requests \
  investment-service
```

### API Documentation

Once running, access Swagger UI at:
```
http://localhost:3004/swagger-ui.html
```

## Inter-Service Communication

The investment service communicates with:

| Service        | Purpose                             |
|----------------|-------------------------------------|
| User Service   | Wallet balance adjustments for investors |

## Testing

```bash
# Run unit tests
./mvnw test
```

## License

This project is licensed under the Apache License 2.0 — see the [LICENSE](../LICENSE) file for details.