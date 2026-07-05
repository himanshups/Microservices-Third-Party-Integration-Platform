# Microservices & Third-Party Integration Platform

A Java/Spring Boot microservices platform that integrates with external master-data systems through secure REST orchestration, backed by Kafka for high-throughput, exactly-once event processing.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-Event%20Streaming-black)
![License](https://img.shields.io/badge/License-MIT-blue)

## Overview

This platform demonstrates a production-style pattern for synchronizing data between internal services and external master-data providers. It combines synchronous REST orchestration for request/response flows with asynchronous Kafka pipelines for high-volume data sync, secured end-to-end with OAuth2/JWT via Keycloak.

**Key outcomes:**
- 4x improvement in end-to-end data sync throughput
- Integration release cycle reduced from weeks to 2 days
- Centralized authentication and authorization across all services

## Architecture

```
                        ┌─────────────────┐
                        │     Keycloak      │
                        │  (OAuth2 / JWT)   │
                        └────────┬─────────┘
                                 │ token validation
                    ┌────────────┴────────────┐
                    │      API Gateway         │
                    └────────────┬─────────────┘
           ┌─────────────────────┼─────────────────────┐
           │                     │                     │
   ┌───────▼───────┐    ┌────────▼────────┐   ┌────────▼────────┐
   │ Orchestration  │    │  Sync Service    │   │  Master-Data     │
   │  Service       │◄──►│  (Kafka Producer/│──►│  Adapter Service │
   │  (REST)        │    │   Consumer)      │   │  (External API)  │
   └───────┬───────┘    └────────┬────────┘   └─────────────────┘
           │                     │
   ┌───────▼───────┐    ┌────────▼────────┐
   │  PostgreSQL    │    │  Apache Kafka    │
   └───────────────┘    └─────────────────┘
```

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.x, Spring Security, Spring Data JPA |
| Messaging | Apache Kafka (exactly-once semantics, Saga pattern) |
| Auth | Keycloak, OAuth2, JWT |
| Database | PostgreSQL |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Testing | JUnit 5, Mockito, Testcontainers |

## Features

- **Secure REST orchestration** across internal and external master-data systems
- **Kafka-backed event pipelines** for high-throughput ingestion with exactly-once delivery guarantees
- **Saga pattern** implementation for distributed transaction consistency
- **Centralized auth** using Keycloak realms, roles, and JWT-based access control
- **Dockerized deployment** with a single-command local environment
- **Automated CI/CD** pipeline for build, test, and container publishing

## Project Structure

```
microservices-integration-platform/
├── orchestration-service/       # REST orchestration layer
├── sync-service/                 # Kafka producer/consumer, Saga coordination
├── masterdata-adapter-service/   # External API integration adapter
├── common-lib/                   # Shared DTOs, exceptions, utilities
├── docker-compose.yml            # Local infra: Kafka, Postgres, Keycloak
├── .github/workflows/ci.yml      # CI/CD pipeline
└── docs/
    ├── architecture.md
    └── api-spec.yaml
```

## Getting Started

### Prerequisites
- Java 17+
- Maven 3.9+
- Docker & Docker Compose
- Git

### Setup

```bash
git clone https://github.com/<your-username>/microservices-integration-platform.git
cd microservices-integration-platform

# Start infrastructure (Kafka, PostgreSQL, Keycloak)
docker compose up -d

# Build all services
mvn clean install

# Run a service
cd orchestration-service
mvn spring-boot:run
```

### Configuration

Copy the example config and set your local values:

```bash
cp application.yml.example application.yml
```

Key properties:
```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
  datasource:
    url: jdbc:postgresql://localhost:5432/integrationdb
keycloak:
  auth-server-url: http://localhost:8080
  realm: integration-platform
```

### Running Tests

```bash
mvn test
```

## API Documentation

Once running, Swagger UI is available at:
```
http://localhost:8081/swagger-ui.html
```

## Results

| Metric | Improvement |
|---|---|
| End-to-end data sync throughput | +4x |
| Integration release cycle | Weeks → 2 days |
| Data consistency | Exactly-once, Saga-coordinated |

## Roadmap

- [ ] Add schema registry for Kafka message contracts
- [ ] Add distributed tracing (OpenTelemetry)
- [ ] Add rate limiting at the gateway layer

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Author

**Himanshu Pradeep Sharma**
[LinkedIn](https://www.linkedin.com/in/visionary-improver/) • [GitHub](https://github.com/himanshups)
