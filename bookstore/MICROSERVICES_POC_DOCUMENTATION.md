# Microservices POC Documentation

## Table of Contents
1. [Introduction](#introduction)
2. [What I Studied](#what-i-studied)
3. [Architecture Overview](#architecture-overview)
4. [What I Built](#what-i-built)
5. [Technical Stack](#technical-stack)
6. [Service Details](#service-details)
7. [How to Run](#how-to-run)
8. [API Endpoints](#api-endpoints)
9. [Key Learnings](#key-learnings)

---

## Introduction

This document describes a Proof of Concept (POC) implementation of a microservices architecture for a bookstore application. The project demonstrates the core concepts of microservices including service discovery, API gateway, and independent service deployment.

---

## What I Studied

### 1. Microservices Architecture Fundamentals

**Definition**: Microservices is an architectural style that structures an application as a collection of loosely coupled, independently deployable services.

**Key Concepts Learned**:
- **Service Independence**: Each service runs independently and can be deployed separately
- **Decentralized Data Management**: Each service manages its own database
- **Communication**: Services communicate via REST APIs
- **Scalability**: Individual services can be scaled independently based on demand

### 2. Service Discovery Pattern

**What is Service Discovery?**
- A mechanism that allows services to find and communicate with each other without hardcoding network locations
- Services register themselves with a discovery server
- Other services query the discovery server to find available instances

**Netflix Eureka**:
- Service registry for resilient mid-tier load balancing and failover
- Services register at startup and deregister at shutdown
- Provides a dashboard to monitor registered services

### 3. API Gateway Pattern

**Purpose**:
- Single entry point for all client requests
- Routes requests to appropriate microservices
- Handles cross-cutting concerns (authentication, logging, rate limiting)

**Spring Cloud Gateway**:
- Built on Spring Framework 5, Project Reactor, and Spring Boot 2.0
- Provides dynamic routing based on service discovery
- Non-blocking, reactive architecture

### 4. Spring Cloud Netflix

**Components Used**:
- **Eureka Server**: Service registry
- **Eureka Client**: Enables services to register with Eureka
- **Spring Cloud Gateway**: API Gateway implementation

### 5. Key Microservices Principles

- **Single Responsibility**: Each service has one specific business capability
- **Autonomy**: Services are independent and self-contained
- **Resilience**: Failure in one service doesn't bring down the entire system
- **Technology Diversity**: Different services can use different technologies
- **Continuous Delivery**: Services can be deployed independently

---

## Architecture Overview

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│   API Gateway       │
│   (Port: 8888)      │
└──────┬──────────────┘
       │
       │ Discovers services via
       ▼
┌─────────────────────┐
│  Eureka Server      │
│  (Port: 8761)       │
│  Service Registry   │
└──────┬──────────────┘
       │
       │ Registers
       ▼
┌─────────────────────┐
│  Book Service       │
│  (Port: 8080)       │
│  + PostgreSQL DB    │
└─────────────────────┘
```

**Flow**:
1. All services register with Eureka Server on startup
2. API Gateway discovers available services from Eureka
3. Client sends requests to API Gateway
4. Gateway routes requests to appropriate microservice
5. Services communicate with their respective databases

---

## What I Built

### 1. Eureka Server (Service Registry)
- Central service registry where all microservices register
- Provides service discovery mechanism
- Dashboard to monitor service health and status

### 2. API Gateway
- Single entry point for all client requests
- Dynamic routing based on service names
- Integrates with Eureka for service discovery
- Load balancing across service instances

### 3. Book Service
- RESTful microservice for book management
- CRUD operations for books
- PostgreSQL database integration
- Registers with Eureka Server
- Accessible through API Gateway

---

## Technical Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Framework | Spring Boot | 3.1.4/3.1.5 |
| Language | Java | 17 |
| Cloud | Spring Cloud | 2022.0.4 |
| Service Discovery | Netflix Eureka | - |
| API Gateway | Spring Cloud Gateway | - |
| Database | PostgreSQL | - |
| ORM | Spring Data JPA | - |
| Build Tool | Maven | - |
| Additional Libraries | Lombok, ModelMapper | - |

---

## Service Details

### 1. Eureka Server

**Purpose**: Service registry and discovery server

**Configuration**:
- Port: `8761`
- Application Name: `service-registry`
- Does not register itself as a client
- Dashboard URL: `http://localhost:8761`

**Key Dependencies**:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

**Main Class Annotation**:
```java
@EnableEurekaServer
```

---

### 2. API Gateway

**Purpose**: Routes client requests to appropriate microservices

**Configuration**:
- Port: `8888`
- Application Name: `gateway-service`
- Registers with Eureka
- Enables service discovery locator
- Converts service names to lowercase

**Key Dependencies**:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**Routing**:
- Automatic routing based on service names
- URL Pattern: `http://localhost:8888/{service-name}/{endpoint}`

---

### 3. Book Service

**Purpose**: Manages book inventory and operations

**Configuration**:
- Port: `8080`
- Application Name: `book-service`
- Database: PostgreSQL (Port: 5433)
- Database Name: `bookstore`

**Key Dependencies**:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
</dependency>
```

**Main Class Annotation**:
```java
@EnableDiscoveryClient
```

**Entity Model - Book**:
```java
- id (Integer) - Primary Key
- title (String)
- authorName (String)
- pressName (String)
- bookYear (Integer)
- isbn (String)
```

**Layers**:
- **Controller**: REST endpoints
- **Service**: Business logic
- **Repository**: Database operations
- **DTO**: Data transfer objects
- **Exception Handling**: Global exception handler

---

## How to Run

### Prerequisites
- Java 17 or higher
- Maven
- PostgreSQL database

### Steps

1. **Start PostgreSQL Database**
   ```bash
   # Ensure PostgreSQL is running on port 5433
   # Create database: bookstore
   # Username: postgres
   # Password: root
   ```

2. **Start Eureka Server**
   ```bash
   cd eureka-server
   mvn spring-boot:run
   ```
   - Verify at: `http://localhost:8761`

3. **Start API Gateway**
   ```bash
   cd gateway
   mvn spring-boot:run
   ```
   - Running on: `http://localhost:8888`

4. **Start Book Service**
   ```bash
   cd book-service
   mvn spring-boot:run
   ```
   - Running on: `http://localhost:8080`

### Verification
- Check Eureka Dashboard: `http://localhost:8761`
- You should see `BOOK-SERVICE` and `GATEWAY-SERVICE` registered

---

## API Endpoints

### Direct Access (Book Service)
Base URL: `http://localhost:8080/api`

### Via API Gateway
Base URL: `http://localhost:8888/book-service/api`

### Available Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/all` | Get all books |
| GET | `/book/{id}` | Get book by ID |
| GET | `/bookyear/{year}` | Get books by publication year |
| POST | `/` | Create a new book |
| DELETE | `/delete/{id}` | Delete a book by ID |

### Sample Requests

**1. Create a Book**
```http
POST http://localhost:8888/book-service/api
Content-Type: application/json

{
  "title": "Microservices Patterns",
  "authorName": "Chris Richardson",
  "pressName": "Manning Publications",
  "bookYear": 2018,
  "isbn": "978-1617294549"
}
```

**2. Get All Books**
```http
GET http://localhost:8888/book-service/api/all
```

**3. Get Book by ID**
```http
GET http://localhost:8888/book-service/api/book/1
```

**4. Get Books by Year**
```http
GET http://localhost:8888/book-service/api/bookyear/2018
```

**5. Delete Book**
```http
DELETE http://localhost:8888/book-service/api/delete/1
```

---

## Key Learnings

### 1. Service Independence
- Each service can be developed, deployed, and scaled independently
- Services have their own databases (database per service pattern)
- Failure in one service doesn't affect others

### 2. Service Discovery Benefits
- No need to hardcode service URLs
- Dynamic service registration and deregistration
- Automatic load balancing
- Health monitoring

### 3. API Gateway Advantages
- Single entry point simplifies client code
- Centralized cross-cutting concerns
- Service abstraction from clients
- Easy to add authentication, rate limiting, etc.

### 4. Microservices Challenges Observed
- Increased complexity in deployment
- Need for proper monitoring and logging
- Network latency between services
- Data consistency across services
- Testing becomes more complex

### 5. Best Practices Applied
- Configuration externalization
- Proper exception handling
- RESTful API design
- Separation of concerns (Controller-Service-Repository)
- Use of DTOs for data transfer

### 6. Spring Cloud Ecosystem
- Seamless integration between components
- Convention over configuration
- Production-ready features
- Active community support

---

## Future Enhancements

1. **Add More Services**: User Service, Order Service
2. **Implement Circuit Breaker**: Using Resilience4j
3. **Add Distributed Tracing**: Using Zipkin/Sleuth
4. **Implement API Security**: OAuth2/JWT
5. **Add Centralized Configuration**: Spring Cloud Config
6. **Implement Message Queue**: RabbitMQ/Kafka for async communication
7. **Add Monitoring**: Prometheus + Grafana
8. **Containerization**: Docker and Kubernetes deployment

---

## Conclusion

This POC successfully demonstrates the fundamental concepts of microservices architecture using Spring Cloud. The implementation includes service discovery, API gateway, and a functional microservice with database integration. The project provides a solid foundation for understanding how microservices work together in a distributed system.

---

**Author**: [Your Name]  
**Date**: January 2025  
**Project**: Bookstore Microservices POC
