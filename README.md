# Microservices Architecture with RestTemplate

A Spring Boot microservices project demonstrating inter-service communication using RestTemplate, Eureka Service Discovery, and Spring Cloud Gateway.

## Architecture

This project consists of four microservices:

- **Eureka Server** (Port 8761): Service discovery server that registers and manages microservices
- **API Gateway** (Port 8888): Single entry point for all client requests using Spring Cloud Gateway
- **Client Service** (Port 8081): Manages client entities (CRUD operations)
- **Car Service** (Port 8082): Manages car entities and fetches client information via RestTemplate

## Technologies

- **Spring Boot**: Framework for building microservices
- **Spring Cloud Netflix Eureka**: Service discovery
- **Spring Cloud Gateway**: API Gateway
- **RestTemplate**: Synchronous HTTP client for inter-service communication
- **JPA/Hibernate**: Object-relational mapping
- **MySQL**: Database
- **Lombok**: Reduces boilerplate code

## Prerequisites

- Java 17+
- Maven
- MySQL Server
- IDE (IntelliJ IDEA, Eclipse, etc.)

## Installation & Setup

1. **Start MySQL Server** (default configuration: root user, no password)

2. **Start Eureka Server**

   ```bash
   cd eureka-server
   mvn spring-boot:run
   ```

   Access at: http://localhost:8761

3. **Start Client Service**

   ```bash
   cd client
   mvn spring-boot:run
   ```

4. **Start Car Service**

   ```bash
   cd car
   mvn spring-boot:run
   ```

5. **Start API Gateway**
   ```bash
   cd gateway
   mvn spring-boot:run
   ```

## API Endpoints

### Client Service

- `GET /api/client` - Get all clients
- `GET /api/client/{id}` - Get client by ID
- `POST /api/client` - Create a new client

### Car Service

- `GET /api/car` - Get all cars with client details
- `GET /api/car/{id}` - Get car by ID with client details

### Via Gateway

- `http://localhost:8888/SERVICE-CLIENT/api/client`
- `http://localhost:8888/SERVICE-CAR/api/car`

## Project Structure

```
├── eureka-server/     # Eureka Service Discovery Server
├── gateway/           # Spring Cloud Gateway
├── client/            # Client Microservice
└── car/               # Car Microservice
```

## Database

- **Client Service DB**: `clientservicedb` (auto-created)
- **Car Service DB**: `carservicedb` (auto-created)

Databases are automatically created on first run if they don't exist.

## Testing

Use Postman or any HTTP client to test the endpoints. Start services in the following order:

1. Eureka Server
2. Client Service
3. Car Service
4. Gateway
