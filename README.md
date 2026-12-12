# Currency Exchange Service

A Spring Boot microservice that returns currency conversion rates (for example, USD → INR). It is built to run on Kubernetes and shows several microservice patterns:

- **REST API** backed by an in-memory H2 database (Spring Data JPA)
- **Fault tolerance** with Resilience4j: retry, circuit breaker, rate limiter and bulkhead
- **Distributed tracing** with Spring Cloud Sleuth
- **Kubernetes readiness and liveness probes** through Spring Boot Actuator health groups

The service is usually called by a *currency conversion* service, which uses the rate returned here to calculate a total amount.

## Tech stack

| Component        | Version / details                          |
|------------------|--------------------------------------------|
| Spring Boot      | 2.6.6                                      |
| Spring Cloud     | 2021.0.1                                   |
| Java             | 1.8 source level (runs on Java 17 in the container) |
| Database         | H2 in-memory (`jdbc:h2:mem:testdb`)        |
| Resilience       | Resilience4j (`resilience4j-spring-boot2`) |
| Tracing          | Spring Cloud Sleuth (sampling 100%)        |
| Build            | Maven (wrapper included)                   |

## Project layout

```
.
├── Dockerfile                  # Multi-stage image build (Maven build + JRE runtime)
├── deployment.yaml             # Kubernetes Deployment + LoadBalancer Service, with probes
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
  "environment": "8000 v12 currency-exchange-7d9f8c6b5-abcde"
}
```

The `environment` field holds `<port> <version> <hostname>`. In Kubernetes the hostname is the pod name, so you can see which pod answered a request and which version of the code it runs.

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

### Actuator and health endpoints

| Endpoint                         | Purpose |
|----------------------------------|---------|
| `/actuator/health`               | Overall health |
| `/actuator/health/liveness`      | Liveness state: is the app running? Kubernetes restarts the container if this fails. |
| `/actuator/health/readiness`     | Readiness state: can the app take traffic? Kubernetes removes the pod from the Service while this fails. |
| `/h2-console`                    | H2 web console (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password) |

## Configuration

Main settings in `src/main/resources/application.properties`:

```properties
spring.application.name=currency-exchange
server.port=8000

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

# Kubernetes probes
management.endpoint.health.probes.enabled=true
management.health.livenessState.enabled=true
management.health.readinessState.enabled=true
```

The Spring Cloud Config client, Eureka client and Zipkin/RabbitMQ dependencies are commented out in `pom.xml`, because Kubernetes provides service discovery and configuration for this setup.

## Running locally

Requirements: JDK 8 or later.

```bash
./mvnw spring-boot:run
```

Then try:

```bash
curl http://localhost:8000/currency-exchange/from/EUR/to/INR
curl http://localhost:8000/actuator/health/readiness
```

Run the tests:

```bash
./mvnw test
```

## Building a container image

You can build the image in either of two ways.

**Option 1: Spring Boot buildpacks** (gives the image name that `deployment.yaml` uses):

```bash
./mvnw spring-boot:build-image
# Produces: currency/app-currency-exchange-service:0.0.12-SNAPSHOT
```

**Option 2: the Dockerfile** (a multi-stage build that compiles with Maven, then runs on `eclipse-temurin:17-jre`):

```bash
docker build -t currency/app-currency-exchange-service:0.0.12-SNAPSHOT .
```

Run the container:

```bash
docker run -p 8000:8000 currency/app-currency-exchange-service:0.0.12-SNAPSHOT
```

To deploy to a remote cluster, tag and push the image to a registry the cluster can pull from, then update the `image` field in `deployment.yaml`.

## Deploying to Kubernetes

`deployment.yaml` defines:

- A **Deployment** named `currency-exchange` (1 replica, rolling updates with 25% max surge and 25% max unavailable)
- A **Service** named `currency-exchange` of type `LoadBalancer` on port 8000
- **Readiness and liveness probes** that call the Actuator health endpoints

```yaml
readinessProbe:
  httpGet:
    port: 8000
    path: /actuator/health/readiness
livenessProbe:
  httpGet:
    port: 8000
    path: /actuator/health/liveness
```

Deploy:

```bash
kubectl apply -f deployment.yaml
```

Check it:

```bash
kubectl get deployments,pods,services -l app=currency-exchange
kubectl describe pod -l app=currency-exchange    # shows probe results and events
kubectl logs -l app=currency-exchange -f
```

Call the service through the LoadBalancer:

```bash
EXTERNAL_IP=$(kubectl get service currency-exchange -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl http://$EXTERNAL_IP:8000/currency-exchange/from/USD/to/INR
```

On a local cluster without an external load balancer (for example minikube or Docker Desktop), use port forwarding instead:

```bash
kubectl port-forward service/currency-exchange 8000:8000
curl http://localhost:8000/currency-exchange/from/USD/to/INR
```

### Why the probes matter

Without probes, Kubernetes sends traffic to a new pod as soon as its container starts, even though Spring Boot may need several more seconds to start. During a rolling update this causes failed requests.

- The **readiness probe** keeps the pod out of the Service until `/actuator/health/readiness` returns `UP`. Old pods keep serving traffic until new ones are ready, so updates happen without downtime.
- The **liveness probe** restarts the container if `/actuator/health/liveness` stops returning `UP`, so a hung application recovers on its own.

### Rolling out a new version

1. Change the code (for example, bump `version` in `CurrencyExchangeController`) and the `<version>` in `pom.xml`.
2. Build a new image with the new tag.
3. Update the `image` in `deployment.yaml` and apply it, or run:

   ```bash
   kubectl set image deployment/currency-exchange \
     app-currency-exchange-service=currency/app-currency-exchange-service:<new-version>
   kubectl rollout status deployment/currency-exchange
   ```

4. Call the API in a loop. The `environment` field shows requests moving from the old version to the new one with no errors.

Scale the deployment:

```bash
kubectl scale deployment currency-exchange --replicas=3
```

Remove everything:

```bash
kubectl delete -f deployment.yaml
```
