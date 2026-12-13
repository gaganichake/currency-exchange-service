# Currency Exchange Service

A Spring Boot microservice that returns currency conversion rates (for example, USD → INR). It shows several Spring Cloud microservice patterns and can be packaged and run as a Docker container:

- **REST API** backed by an in-memory H2 database (Spring Data JPA)
- **Fault tolerance** with Resilience4j: retry, circuit breaker, rate limiter and bulkhead
- **Distributed tracing** with Spring Cloud Sleuth and Zipkin (spans sent over RabbitMQ)
- **Centralized configuration** through an optional Spring Cloud Config Server
- **Service registration** with a Eureka naming server

The service is usually called by a *currency conversion* service, which uses the rate returned here to calculate a total amount.

## Tech stack

| Component        | Version / details                                    |
|------------------|------------------------------------------------------|
| Spring Boot      | 2.6.6                                                |
| Spring Cloud     | 2021.0.1                                             |
| Java             | 1.8 source level (runs on Java 17 in the container)  |
| Database         | H2 in-memory (`jdbc:h2:mem:testdb`)                  |
| Resilience       | Resilience4j (`resilience4j-spring-boot2`)           |
| Tracing          | Spring Cloud Sleuth + Zipkin, via RabbitMQ (`spring-rabbit`), sampling 100% |
| Configuration    | Spring Cloud Config client (`optional:configserver:http://localhost:8888`) |
| Discovery        | Netflix Eureka (`http://localhost:8761/eureka`)      |
| Build            | Maven (wrapper included), Docker multi-stage build   |

## Project layout

```
.
├── Dockerfile                  # Multi-stage image build (Maven build + JRE runtime)
├── pom.xml
└── src/main
    ├── java/com/gagan/microservices/currencyexchangeservice
    │   ├── CurrencyExchangeServiceApplication.java  # Entry point
    │   ├── CurrencyExchangeController.java          # Exchange-rate API
    │   ├── CircuitBreakerController.java            # Resilience4j demo endpoints
    │   ├── CurrencyExchange.java                    # JPA entity
    │   └── CurrencyExchangeRepository.java          # Spring Data repository
    └── resources
        ├── application.properties
        └── data.sql                                 # Seed data
```

## API

The service listens on port **8000**.

### Get an exchange rate

```
GET /currency-exchange/from/{from}/to/{to}
```

Example:

```bash
curl http://localhost:8000/currency-exchange/from/USD/to/INR
```

```json
{
  "id": 10001,
  "from": "USD",
  "to": "INR",
  "conversionMultiple": 75.00,
  "environment": "8000"
}
```

The `environment` field holds the port of the instance that answered the request. When you run several instances on different ports, this tells you which one handled the call.

If no rate exists for the pair, the service throws an error and returns HTTP 500.

#### Seed data (`data.sql`)

| id    | from | to  | conversionMultiple |
|-------|------|-----|--------------------|
| 10001 | USD  | INR | 75                 |
| 10002 | EUR  | INR | 85                 |
| 10003 | AUD  | INR | 80                 |

### Resilience4j demo endpoints

All four endpoints use the Resilience4j instance named `sample-api`.

| Endpoint                              | Pattern         | Behavior |
|---------------------------------------|-----------------|----------|
| `GET /sample-api-demo-retry`          | Retry           | Calls a URL that always fails. Retries up to 5 times with exponential backoff (starting at 3s), then returns the fallback `A Hard Coded Fallback Response`. |
| `GET /sample-api-demo-circuit-breaker`| Circuit breaker | Calls the same failing URL. Once 50% of calls fail, the circuit opens and calls go straight to the fallback without trying the remote call. |
| `GET /sample-api-demo-rate-limiter`   | Rate limiter    | Allows 2 calls every 10 seconds. Further calls are rejected with an error. |
| `GET /sample-api-demo-bulk-head`      | Bulkhead        | Allows at most 5 concurrent calls. |

To watch the circuit breaker open, send many requests and check the logs:

```bash
watch -n 0.1 curl http://localhost:8000/sample-api-demo-circuit-breaker
```

### Other endpoints

| Endpoint            | Purpose |
|---------------------|---------|
| `/actuator/health`  | Overall health (Spring Boot Actuator) |
| `/h2-console`       | H2 web console (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password) |

## Configuration

`src/main/resources/application.properties`:

```properties
spring.application.name=currency-exchange
server.port=8000

# Spring Cloud Config Server (optional: the app starts without it)
spring.config.import=optional:configserver:http://localhost:8888

# H2 / JPA
spring.jpa.show-sql=true
spring.datasource.url=jdbc:h2:mem:testdb
spring.h2.console.enabled=true
spring.jpa.defer-datasource-initialization=true

# Eureka naming server
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka

# Resilience4j
resilience4j.retry.instances.sample-api.max-attempts=5
resilience4j.retry.instances.sample-api.wait-duration=3s
resilience4j.retry.instances.sample-api.enable-exponential-backoff=true
resilience4j.circuitbreaker.instances.sample-api.failure-rate-threshold=50
resilience4j.ratelimiter.instances.sample-api.limit-for-period=2
resilience4j.ratelimiter.instances.sample-api.limit-refresh-period=10s
resilience4j.bulkhead.instances.sample-api.max-concurrent-calls=5

# Tracing
spring.sleuth.sampler.probability=1.0
```

### Supporting services

The service works on its own, but to see all its features run these alongside it:

| Service              | Default address           | Used for |
|----------------------|---------------------------|----------|
| Spring Cloud Config  | `http://localhost:8888`   | External configuration (optional) |
| Eureka naming server | `http://localhost:8761`   | Service registration and discovery |
| RabbitMQ             | `localhost:5672`          | Transport for Zipkin trace spans |
| Zipkin               | `http://localhost:9411`   | Trace UI |

If Eureka or RabbitMQ are not running, the service still starts and serves requests, but logs connection errors.

## Running locally

Requirements: JDK 8 or later.

```bash
./mvnw spring-boot:run
```

Then try:

```bash
curl http://localhost:8000/currency-exchange/from/EUR/to/INR
curl http://localhost:8000/actuator/health
```

Run the tests:

```bash
./mvnw test
```

## Running with Docker

The `Dockerfile` is a two-stage build:

1. **Build stage** (`maven:3.6.1-jdk-8-alpine`): copies the source and runs `mvn clean package`, which also runs the tests.
2. **Runtime stage** (`eclipse-temurin:17-jre`): copies only `target/currency-exchange-service-0.0.1-SNAPSHOT.jar` to `/app.jar` and starts it with `java -jar /app.jar`.

Build the image:

```bash
docker build -t currency/app-currency-exchange-service:0.0.1-SNAPSHOT .
```

Run the container:

```bash
docker run -p 8000:8000 currency/app-currency-exchange-service:0.0.1-SNAPSHOT
```

Then call it from the host:

```bash
curl http://localhost:8000/currency-exchange/from/USD/to/INR
```

If you change `<version>` in `pom.xml`, update the jar name in the `COPY --from=MAVEN_BUILD` line of the `Dockerfile` to match.

### Reaching supporting services from the container

Inside a container, `localhost` is the container itself, so the default addresses for Config Server, Eureka and RabbitMQ will not reach services on your host. Override them with environment variables when you run the container, for example on Docker Desktop:

```bash
docker run -p 8000:8000 \
  -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://host.docker.internal:8761/eureka \
  -e SPRING_CONFIG_IMPORT=optional:configserver:http://host.docker.internal:8888 \
  -e SPRING_RABBITMQ_HOST=host.docker.internal \
  currency/app-currency-exchange-service:0.0.1-SNAPSHOT
```

If the other services also run in containers, put them all on one Docker network and use their container names as host names instead.

### Alternative: Spring Boot buildpacks

You can also build an image without the Dockerfile:

```bash
./mvnw spring-boot:build-image
# Produces: currency/app-currency-exchange-service:0.0.1-SNAPSHOT
```
