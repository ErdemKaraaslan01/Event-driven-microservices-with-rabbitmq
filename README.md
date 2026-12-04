# Event-Driven Banking Microservices

A banking backend built as a set of Spring Boot microservices. The services find each other through service discovery, take their configuration from a central config server, sit behind a secured API gateway and talk to each other both synchronously (OpenFeign) and asynchronously (RabbitMQ events).

## Tech Stack

- **Java 21**, **Spring Boot 3.3**, **Spring Cloud 2023.0**
- **Spring Cloud Config Server** for centralized configuration
- **Netflix Eureka** for service discovery and client-side load balancing
- **Spring Cloud Gateway** as the single entry point (routing, rate limiting, retries, circuit breakers)
- **Spring Cloud Stream + RabbitMQ** for event-driven communication
- **OpenFeign** for synchronous service-to-service calls
- **Resilience4J** for fault tolerance (circuit breaker, retry, rate limiter, fallbacks)
- **Keycloak (OAuth2 / JWT)** for securing the gateway
- **Redis** for gateway rate limiting
- **Prometheus, Grafana, Loki, Tempo, OpenTelemetry** for metrics, logs and distributed tracing
- **Docker Compose** with separate `default`, `qa` and `prod` profiles, and **Jib** for building images
- **H2** in-memory database per service, **Spring Data JPA**

## Architecture

```mermaid
flowchart LR
    Client([Client]) --> GW[Gateway Server<br/>:8072]
    KC[Keycloak] -. JWT validation .-> GW
    Redis[(Redis)] -. rate limiting .-> GW

    GW -->|/eazybank/accounts/**| ACC[Accounts<br/>:8080]
    GW -->|/eazybank/loans/**| LOANS[Loans<br/>:8090]
    GW -->|/eazybank/cards/**| CARDS[Cards<br/>:9000]

    ACC -->|OpenFeign| CARDS
    ACC -->|OpenFeign| LOANS

    ACC -- send-communication --> MQ{{RabbitMQ}}
    MQ --> MSG[Message<br/>:9010]
    MSG -- communication-sent --> MQ
    MQ --> ACC

    CFG[Config Server<br/>:8071] -. config .-> ACC & LOANS & CARDS & GW
    EUR[Eureka Server<br/>:8070] -. discovery .-> ACC & LOANS & CARDS & GW
```

| Service | Port | Responsibility |
|---|---|---|
| `configserver` | 8071 | Serves configuration to all services from a Git repository |
| `eurekaserver` | 8070 | Service registry for discovery and load balancing |
| `gatewayserver` | 8072 | Routing, security, rate limiting, retries, circuit breaking |
| `accounts` | 8080 | Customer and account management; aggregates customer details from cards and loans |
| `loans` | 8090 | Loan management |
| `cards` | 9000 | Card management |
| `message` | 9010 | Consumes account events and sends email / SMS notifications |

## Event-Driven Flow

When a new account is created, the services communicate asynchronously instead of blocking the request:

1. `accounts` saves the customer and account, then publishes an event to the **`send-communication`** exchange using `StreamBridge`.
2. `message` consumes the event with a composed function (`email|sms`), sends the notifications and publishes the result to **`communication-sent`**.
3. `accounts` consumes `communication-sent` (`updateCommunication`) and marks the account's communication status as completed.

The account creation API returns immediately; notification delivery happens in the background, so a slow or unavailable notification service does not affect the customer-facing request.

## Resilience & Security

- **Circuit breaker** on the accounts route with a fallback endpoint (`/contactSupport`).
- **Retry with exponential backoff** on the loans route (GET requests).
- **Redis rate limiter** on the cards route, keyed by the `user` header.
- **Feign fallbacks** in `accounts`, so customer details still return when cards or loans are down.
- **Resilience4J `@Retry` and `@RateLimiter`** on selected `accounts` endpoints.
- **OAuth2 resource server** on the gateway: requests are authorized with JWTs issued by Keycloak, and Keycloak roles are mapped to Spring Security authorities.
- **Request tracing filters** on the gateway add a correlation ID to every request.

## Observability

- **Metrics:** every service exposes Actuator / Micrometer metrics scraped by **Prometheus**.
- **Logs:** collected by **Grafana Alloy** and stored in **Loki**.
- **Traces:** the **OpenTelemetry** Java agent sends traces to **Tempo**; trace and span IDs are added to every log line.
- **Dashboards:** **Grafana** brings metrics, logs and traces together in one place.
- Kubernetes-style **liveness and readiness probes** are enabled through Actuator health groups.

## Getting Started

### Prerequisites

- Java 21
- Maven 3.9+
- Docker and Docker Compose

### 1. Build the Docker images

Each service uses Jib, so no Dockerfile is needed. Run this in every service folder (`configserver`, `eurekaserver`, `gatewayserver`, `accounts`, `loans`, `cards`, `message`):

```bash
mvn compile jib:dockerBuild
```

### 2. Start the system

```bash
cd docker-compose/default
docker compose up -d
```

Use `docker-compose/qa` or `docker-compose/prod` to start the same system with a different profile.

### 3. Try it out

| URL | Description |
|---|---|
| `http://localhost:8072/eazybank/accounts/api/...` | Accounts API through the gateway |
| `http://localhost:8070` | Eureka dashboard |
| `http://localhost:15672` | RabbitMQ management UI (`guest` / `guest`) |
| `http://localhost:7080` | Keycloak admin console |
| `http://localhost:3000` | Grafana |

Each service also publishes its own Swagger UI at `/swagger-ui.html`.

## Project Structure

```
Event-driven-microservices-with-rabbitmq/
├── accounts/        # Accounts service (REST + event publisher/consumer)
├── cards/           # Cards service
├── loans/           # Loans service
├── message/         # Notification service (Spring Cloud Function)
├── configserver/    # Spring Cloud Config Server
├── eurekaserver/    # Eureka service registry
├── gatewayserver/   # Spring Cloud Gateway
└── docker-compose/  # default / qa / prod setups + observability configs
```

## Acknowledgements

Built while following the *Master Microservices with Spring Boot, Docker, Kubernetes* course by EazyBytes.
