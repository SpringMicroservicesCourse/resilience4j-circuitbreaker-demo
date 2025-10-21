# resilience4j-circuitbreaker-demo

> Circuit breaker pattern implementation with Resilience4j for microservices fault tolerance

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.org/)
[![Resilience4j](https://img.shields.io/badge/Resilience4j-2.x-blue.svg)](https://resilience4j.readme.io/)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2024.0.2-purple.svg)](https://spring.io/projects/spring-cloud)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive demonstration of **circuit breaker pattern** using **Resilience4j** for microservices fault tolerance, featuring both programmatic and annotation-based implementations, service discovery via Consul, and OpenFeign declarative HTTP clients.

## Features

- Circuit breaker pattern (CLOSED, OPEN, HALF_OPEN states)
- Programmatic circuit breaker (Try.ofSupplier + decorateSupplier)
- Annotation-based circuit breaker (@CircuitBreaker)
- Consul service discovery integration
- OpenFeign declarative HTTP clients
- Graceful degradation (fallback responses)
- Circuit breaker monitoring via Actuator
- Vavr functional programming utilities
- Custom connection pool management
- Money type JSON serialization/deserialization

## Tech Stack

- Spring Boot 3.4.5
- Spring Cloud 2024.0.2
- Resilience4j Spring Boot 3
- Spring Cloud Consul Discovery
- Spring Cloud OpenFeign
- Vavr 0.10.4
- Java 21
- Apache HttpClient 5
- Joda Money 2.0.2
- Apache Commons Lang3
- Lombok
- Maven 3.8+

## Getting Started

### Prerequisites

- JDK 21 or higher
- Maven 3.8+ (or use included Maven Wrapper)
- Consul 1.4.5 or higher
- Docker (for Consul)
- **consul-waiter-service** (service provider)

### Quick Start

**Step 1: Start Consul**

```bash
# Using Docker (recommended)
docker run -d --name consul \
  -p 8500:8500 \
  -p 8600:8600/udp \
  consul:1.4.5

# Verify Consul is running
curl http://localhost:8500/v1/status/leader
# Expected: "127.0.0.1:8300"
```

**Step 2: Start waiter-service (Dependency)**

```bash
# In consul-waiter-service directory
cd ../consul-waiter-service
./mvnw spring-boot:run

# Verify waiter-service registered in Consul
curl http://localhost:8500/v1/catalog/service/waiter-service | jq
```

**Step 3: Compile Project**

```bash
cd resilience4j-circuitbreaker-demo
./mvnw clean compile
```

**Step 4: Run customer-service**

```bash
./mvnw spring-boot:run
```

**Step 5: Test Circuit Breaker (Normal)**

```bash
# Menu endpoint (Programmatic circuit breaker)
curl http://localhost:8090/customer/menu | jq

# Order endpoint (Annotation-based circuit breaker)
curl -X POST http://localhost:8090/customer/order | jq
```

**Step 6: Test Circuit Breaker (Fault Scenario)**

```bash
# Stop waiter-service to simulate failure
# In waiter-service terminal: Ctrl+C

# Test menu endpoint (will trigger circuit breaker after 3 failures)
# Call 1-3: Returns 500 errors
curl http://localhost:8090/customer/menu
curl http://localhost:8090/customer/menu
curl http://localhost:8090/customer/menu

# Call 4+: Circuit breaker OPEN, returns fallback (empty array [])
curl http://localhost:8090/customer/menu
# Output: []

# Test order endpoint
curl -X POST http://localhost:8090/customer/order
# After 3 failures, output: "CircuitBreaker 'order' is OPEN and does not permit further calls"
```

**Step 7: Monitor Circuit Breaker State**

```bash
# View circuit breaker status
curl http://localhost:8090/actuator/circuitbreakers | jq

# View specific circuit breaker
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu'
```

## Configuration

### Application Properties

```properties
# Server port
server.port=8090

# Feign timeouts
feign.client.config.default.connect-timeout=500
feign.client.config.default.read-timeout=500

# Consul service discovery
spring.cloud.consul.host=localhost
spring.cloud.consul.port=8500
spring.cloud.consul.discovery.prefer-ip-address=true

# Circuit breaker - order (Annotation-based)
resilience4j.circuitbreaker.instances.order.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.order.wait-duration-in-open-state=5s
resilience4j.circuitbreaker.instances.order.sliding-window-type=COUNT_BASED
resilience4j.circuitbreaker.instances.order.sliding-window-size=5
resilience4j.circuitbreaker.instances.order.minimum-number-of-calls=3
resilience4j.circuitbreaker.instances.order.permitted-number-of-calls-in-half-open-state=3

# Circuit breaker - menu (Programmatic)
resilience4j.circuitbreaker.instances.menu.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.menu.wait-duration-in-open-state=5s
resilience4j.circuitbreaker.instances.menu.sliding-window-type=COUNT_BASED
resilience4j.circuitbreaker.instances.menu.sliding-window-size=5
resilience4j.circuitbreaker.instances.menu.minimum-number-of-calls=3
resilience4j.circuitbreaker.instances.menu.permitted-number-of-calls-in-half-open-state=3

# Actuator (Development only)
management.endpoints.web.exposure.include=*
management.endpoint.health.show-details=always
```

### Configuration Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `failure-rate-threshold` | `50` | Trigger circuit breaker when failure rate ≥ 50% |
| `wait-duration-in-open-state` | `5s` | Wait 5s before transitioning to HALF_OPEN |
| `sliding-window-type` | `COUNT_BASED` | Use count-based sliding window |
| `sliding-window-size` | `5` | Track last 5 calls |
| `minimum-number-of-calls` | `3` | Minimum 3 calls before calculating failure rate |
| `permitted-number-of-calls-in-half-open-state` | `3` | Allow 3 test calls in HALF_OPEN state |

## Circuit Breaker Implementation

### Programmatic Circuit Breaker (Menu Endpoint)

```java
@GetMapping("/menu")
public List<Coffee> readMenu() {
    return Try.ofSupplier(
            CircuitBreaker.decorateSupplier(circuitBreaker,
                    () -> coffeeService.getAll()))
            .recover(CallNotPermittedException.class, Collections.emptyList())
            .get();
}
```

**How it Works:**
1. **Try.ofSupplier()**: Vavr functional wrapper for exception handling
2. **CircuitBreaker.decorateSupplier()**: Wraps the supplier with circuit breaker logic
3. **.recover()**: Provides fallback when circuit breaker is OPEN
4. **.get()**: Executes and returns result

**Fallback Behavior:**
- Returns empty array `[]` when circuit breaker opens

---

### Annotation-based Circuit Breaker (Order Endpoint)

```java
@PostMapping("/order") 
@io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker(name = "order")
public CoffeeOrder createOrder() {
    NewOrderRequest orderRequest = NewOrderRequest.builder()
            .customer("Ray Chu")
            .items(Arrays.asList("capuccino"))
            .build();
    CoffeeOrder order = coffeeOrderService.create(orderRequest);
    log.info("Order ID: {}", order != null ? order.getId() : "-");
    return order;
}
```

**How it Works:**
1. **@CircuitBreaker(name = "order")**: Automatically applies circuit breaker
2. Configuration loaded from `resilience4j.circuitbreaker.instances.order.*`
3. No explicit fallback in code (throws exception when OPEN)

**Fallback Behavior:**
- Throws exception: `"CircuitBreaker 'order' is OPEN and does not permit further calls"`

---

### Comparison

| Aspect | Programmatic | Annotation-based |
|--------|-------------|------------------|
| **Implementation** | `CircuitBreaker.decorateSupplier()` + `Try.ofSupplier()` | `@CircuitBreaker` annotation |
| **Code Complexity** | More code | Less code |
| **Fallback Control** | ✅ Explicit in code | ⚠️ Requires separate configuration |
| **Flexibility** | ✅ Full control | ⚠️ Limited to annotation features |
| **Use Case** | Complex fallback logic | Simple circuit breaker |
| **Fallback Response** | Empty array `[]` | Exception message |

## Circuit Breaker States

### State Transition Diagram

```
         ┌────────────────────────────────────┐
         │        CLOSED (Normal)             │
         │  All requests processed normally   │
         └───────────┬────────────────────────┘
                     │
                     │ Failure rate ≥ 50%
                     │ (3+ failures out of 5 calls)
                     ▼
         ┌────────────────────────────────────┐
         │         OPEN (Circuit Open)         │
         │  All requests rejected immediately  │
         │  Returns fallback response          │
         └───────────┬────────────────────────┘
                     │
                     │ Wait 5 seconds
                     │ (wait-duration-in-open-state)
                     ▼
         ┌────────────────────────────────────┐
         │       HALF_OPEN (Testing)          │
         │  Allow 3 test requests             │
         └───────────┬────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        │ All succeed             │ Any fail
        ▼                         ▼
    CLOSED                      OPEN
```

### State Details

#### CLOSED (Normal State)

**Characteristics:**
- ✅ All requests processed normally
- ✅ Failure rate tracked in sliding window
- ✅ Failure rate < 50%

**Example Metrics:**
```json
{
  "state": "CLOSED",
  "failureRate": "20.0%",
  "bufferedCalls": 5,
  "failedCalls": 1,
  "notPermittedCalls": 0
}
```

---

#### OPEN (Circuit Breaker Open)

**Characteristics:**
- ❌ All requests rejected immediately
- ❌ No calls to backend service
- ⏱️ Wait 5 seconds before transitioning to HALF_OPEN

**Trigger Conditions:**
```
Failures ≥ minimum-number-of-calls (3)
AND
Failure rate ≥ failure-rate-threshold (50%)
```

**Example Metrics:**
```json
{
  "state": "OPEN",
  "failureRate": "100.0%",
  "bufferedCalls": 5,
  "failedCalls": 5,
  "notPermittedCalls": 10
}
```

**Fallback Responses:**
- **Menu endpoint**: Returns `[]`
- **Order endpoint**: Returns error `"CircuitBreaker 'order' is OPEN..."`

---

#### HALF_OPEN (Testing State)

**Characteristics:**
- ⚠️ Allow limited test requests (3 calls)
- 📊 Test if service has recovered
- 🔄 Transition based on test results

**State Transitions:**
```
3 test calls allowed:
├─ All 3 succeed → Transition to CLOSED
└─ Any 1 fails   → Transition back to OPEN
```

**Example Metrics:**
```json
{
  "state": "HALF_OPEN",
  "failureRate": "-1.0%",
  "bufferedCalls": 2,
  "failedCalls": 2,
  "notPermittedCalls": 0
}
```

**Why `failureRate = -1.0%`?**
- `bufferedCalls (2) < minimum-number-of-calls (3)`
- Not enough data to calculate failure rate
- `-1.0%` means "N/A" (not applicable)

## Monitoring

### View Circuit Breaker Status

```bash
# All circuit breakers
curl http://localhost:8090/actuator/circuitbreakers | jq

# Specific circuit breaker
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu'

# Only state
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu.state'

# Watch state changes (refresh every 1 second)
watch -n 1 'curl -s http://localhost:8090/actuator/circuitbreakers | jq ".circuitBreakers.menu.state"'
```

### Metrics Explanation

```json
{
  "circuitBreakers": {
    "menu": {
      "failureRate": "-1.0%",
      "slowCallRate": "-1.0%",
      "failureRateThreshold": "50.0%",
      "slowCallRateThreshold": "100.0%",
      "bufferedCalls": 2,
      "failedCalls": 2,
      "slowCalls": 0,
      "slowFailedCalls": 0,
      "notPermittedCalls": 0,
      "state": "HALF_OPEN"
    }
  }
}
```

| Metric | Value | Meaning |
|--------|-------|---------|
| **`failureRate`** | `-1.0%` | Current failure rate (`-1` = insufficient data) |
| **`slowCallRate`** | `-1.0%` | Current slow call rate (`-1` = insufficient data) |
| **`failureRateThreshold`** | `50.0%` | Threshold to trigger circuit breaker |
| **`slowCallRateThreshold`** | `100.0%` | Threshold for slow call rate |
| **`bufferedCalls`** | `2` | Total calls in sliding window |
| **`failedCalls`** | `2` | Failed calls count |
| **`slowCalls`** | `0` | Slow calls count |
| **`slowFailedCalls`** | `0` | Both slow and failed calls |
| **`notPermittedCalls`** | `0` | Rejected calls when OPEN |
| **`state`** | `HALF_OPEN` | Current state |

### Health Check

```bash
# Overall health
curl http://localhost:8090/actuator/health | jq

# Circuit breaker health
curl http://localhost:8090/actuator/health | jq '.components.circuitBreakers'
```

## Testing Scenarios

### Scenario 1: Normal Operation (waiter-service running)

```bash
# Start waiter-service on port 8080
cd ../consul-waiter-service
./mvnw spring-boot:run

# Test menu endpoint
curl http://localhost:8090/customer/menu | jq
# Expected: Array of coffee objects

# Test order endpoint
curl -X POST http://localhost:8090/customer/order | jq
# Expected: Order object with order ID

# Check state
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu.state'
# Expected: "CLOSED"
```

---

### Scenario 2: Service Failure (waiter-service stopped)

```bash
# Stop waiter-service (Ctrl+C in waiter-service terminal)

# Call 1-3: Service unavailable errors
curl http://localhost:8090/customer/menu
# Output: {"status":500, "error":"Internal Server Error", "message":"[503] during [GET]..."}

curl http://localhost:8090/customer/menu
# Output: Same 500 error

curl http://localhost:8090/customer/menu
# Output: Same 500 error (3rd failure)

# Call 4+: Circuit breaker OPEN
curl http://localhost:8090/customer/menu
# Output: []  (fallback response)

# Check state
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu'
# Expected:
# {
#   "state": "OPEN",
#   "failureRate": "100.0%",
#   "bufferedCalls": 3,
#   "failedCalls": 3,
#   "notPermittedCalls": 1
# }
```

---

### Scenario 3: Half-Open State (after 5 seconds)

```bash
# Wait 5 seconds after circuit breaker opens
sleep 5

# Circuit breaker transitions to HALF_OPEN
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu.state'
# Expected: "HALF_OPEN"

# Test call (waiter-service still down)
curl http://localhost:8090/customer/menu
# Output: {"status":500,...}  (test failed)

# Circuit breaker re-opens
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu.state'
# Expected: "OPEN"
```

---

### Scenario 4: Service Recovery

```bash
# Restart waiter-service
cd ../consul-waiter-service
./mvnw spring-boot:run

# Wait 5 seconds for HALF_OPEN
sleep 5

# Make 3 successful test calls
curl http://localhost:8090/customer/menu | jq
# Output: Array of coffee objects

curl http://localhost:8090/customer/menu | jq
# Output: Array of coffee objects

curl http://localhost:8090/customer/menu | jq
# Output: Array of coffee objects

# Check state (should transition to CLOSED)
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu.state'
# Expected: "CLOSED"
```

## API Endpoints

### Customer Endpoints

| Method | Endpoint | Description | Circuit Breaker |
|--------|----------|-------------|-----------------|
| GET | `/customer/menu` | Get all coffees | Programmatic (menu) |
| POST | `/customer/order` | Create order | Annotation-based (order) |

### Actuator Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/actuator/health` | Health check |
| GET | `/actuator/circuitbreakers` | Circuit breaker status |
| GET | `/actuator/metrics` | Application metrics |

## Feign Client Configuration

### CoffeeService (Menu)

```java
@FeignClient(name = "waiter-service", contextId = "coffee", path = "/coffee")
public interface CoffeeService {
    @GetMapping(path = "/", params = "!name")
    List<Coffee> getAll();

    @GetMapping("/{id}")
    Coffee getById(@PathVariable Long id);

    @GetMapping(path = "/", params = "name")
    Coffee getByName(@RequestParam String name);
}
```

**Key Points:**
- **name**: Service name in Consul (`waiter-service`)
- **contextId**: Unique identifier to avoid conflicts (`coffee`)
- **path**: Base path for all endpoints (`/coffee`)

---

### CoffeeOrderService (Order)

```java
@FeignClient(name = "waiter-service", contextId = "coffeeOrder")
public interface CoffeeOrderService {
    @GetMapping("/order/{id}")
    CoffeeOrder getOrder(@PathVariable("id") Long id);

    @PostMapping(path = "/order/", consumes = MediaType.APPLICATION_JSON_VALUE,
                produces = MediaType.APPLICATION_JSON_VALUE)
    CoffeeOrder create(@RequestBody NewOrderRequest newOrder);
}
```

**Key Points:**
- **contextId**: `coffeeOrder` (different from coffee service)
- **consumes/produces**: Explicit content type specification

## Connection Pool Configuration

```java
@Bean
public CloseableHttpClient httpClient() {
    return HttpClients.custom()
            .setConnectionManager(PoolingHttpClientConnectionManagerBuilder.create()
                    .setMaxConnTotal(200)      // Max 200 connections
                    .setMaxConnPerRoute(20)    // Max 20 per route
                    .setDefaultConnectionConfig(ConnectionConfig.custom()
                            .setTimeToLive(TimeValue.ofSeconds(30))
                            .build())
                    .build())
            .evictIdleConnections(TimeValue.ofSeconds(30))
            .disableAutomaticRetries()
            .setKeepAliveStrategy(new CustomConnectionKeepAliveStrategy())
            .build();
}
```

**Configuration:**
- **Max connections**: 200 total
- **Max per route**: 20
- **TTL**: 30 seconds
- **Keep-Alive**: Custom strategy
- **Retries**: Disabled

## Common Issues

### Issue 1: Circuit Breaker Not Triggering

**Symptoms:**
- Circuit breaker stays CLOSED despite failures
- `state` remains `"CLOSED"` even after many errors

**Causes:**
1. Insufficient calls (`bufferedCalls < minimum-number-of-calls`)
2. Failure rate below threshold

**Solutions:**

```bash
# Check metrics
curl -s http://localhost:8090/actuator/circuitbreakers | jq '.circuitBreakers.menu'

# Verify:
# - bufferedCalls ≥ 3
# - failedCalls ≥ 3
# - failureRate ≥ 50%

# Make more calls to trigger
for i in {1..5}; do
  curl http://localhost:8090/customer/menu
  echo "Call $i"
done
```

---

### Issue 2: Circuit Breaker Opens Too Quickly

**Symptoms:**
- Circuit breaker opens after just 1-2 failures
- Frequent OPEN → HALF_OPEN → OPEN cycles

**Causes:**
- `minimum-number-of-calls` too low
- `failure-rate-threshold` too sensitive

**Solutions:**

```properties
# Increase minimum calls
resilience4j.circuitbreaker.instances.menu.minimum-number-of-calls=10

# Increase failure rate threshold
resilience4j.circuitbreaker.instances.menu.failure-rate-threshold=80

# Increase sliding window
resilience4j.circuitbreaker.instances.menu.sliding-window-size=20
```

---

### Issue 3: Fallback Not Working

**Symptoms:**
- Getting exceptions instead of fallback responses
- Empty array not returned when circuit breaker opens

**Causes:**
- Missing `.recover()` in programmatic circuit breaker
- Exception type mismatch

**Solutions:**

```java
// ✅ Correct: Catch CallNotPermittedException
return Try.ofSupplier(
        CircuitBreaker.decorateSupplier(circuitBreaker,
                () -> coffeeService.getAll()))
        .recover(CallNotPermittedException.class, Collections.emptyList())
        .get();

// ❌ Wrong: Not catching exception
return Try.ofSupplier(
        CircuitBreaker.decorateSupplier(circuitBreaker,
                () -> coffeeService.getAll()))
        .get();  // Throws exception when OPEN
```

---

### Issue 4: Feign Connection Timeout

**Symptoms:**
```
Read timed out executing GET http://waiter-service/coffee/
```

**Solutions:**

```properties
# Increase timeouts
feign.client.config.default.connect-timeout=2000
feign.client.config.default.read-timeout=2000
```

## Best Practices

### 1. Circuit Breaker Configuration

**Development Environment:**
```properties
# Fast trigger for testing
resilience4j.circuitbreaker.instances.menu.minimum-number-of-calls=3
resilience4j.circuitbreaker.instances.menu.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.menu.wait-duration-in-open-state=5s
```

**Production Environment:**
```properties
# More conservative settings
resilience4j.circuitbreaker.instances.menu.minimum-number-of-calls=20
resilience4j.circuitbreaker.instances.menu.failure-rate-threshold=80
resilience4j.circuitbreaker.instances.menu.wait-duration-in-open-state=30s
resilience4j.circuitbreaker.instances.menu.sliding-window-size=100
```

---

### 2. Fallback Strategy

**✅ Good: Meaningful fallback**

```java
.recover(CallNotPermittedException.class, getCachedMenu())
```

**✅ Good: Empty collection**

```java
.recover(CallNotPermittedException.class, Collections.emptyList())
```

**❌ Bad: Null fallback**

```java
.recover(CallNotPermittedException.class, null)  // May cause NullPointerException
```

**❌ Bad: Re-throw exception**

```java
.recover(CallNotPermittedException.class, 
    ex -> { throw new RuntimeException(ex); })  // Defeats the purpose
```

---

### 3. Monitoring Strategy

**Essential Metrics:**
```bash
# Circuit breaker state
resilience4j_circuitbreaker_state{name="menu"}

# Failure rate
resilience4j_circuitbreaker_failure_rate{name="menu"}

# Rejected calls
resilience4j_circuitbreaker_not_permitted_calls_total{name="menu"}
```

**Alerting Rules:**

| Condition | Alert Level | Action |
|-----------|------------|--------|
| `state == "OPEN"` | 🔴 Critical | Immediate notification |
| `state == "HALF_OPEN"` | 🟡 Warning | Monitor recovery |
| `failureRate > 30%` | 🟠 Warning | Check service health |
| `notPermittedCalls > 100` | 🟡 Warning | Assess business impact |

---

### 4. Testing Recommendations

**Unit Tests:**
```java
@Test
void testCircuitBreakerOpen() {
    // Simulate failures
    for (int i = 0; i < 5; i++) {
        circuitBreaker.onError(0, TimeUnit.NANOSECONDS, new RuntimeException());
    }
    
    // Verify state
    assertEquals(CircuitBreaker.State.OPEN, circuitBreaker.getState());
}
```

**Integration Tests:**
```bash
# Test script
#!/bin/bash

echo "Testing circuit breaker..."

# 1. Verify normal operation
curl http://localhost:8090/customer/menu > /dev/null && echo "✓ Normal state"

# 2. Stop service
docker stop waiter-service-container

# 3. Trigger failures
for i in {1..5}; do
  curl http://localhost:8090/customer/menu
done

# 4. Verify OPEN state
STATE=$(curl -s http://localhost:8090/actuator/circuitbreakers | jq -r '.circuitBreakers.menu.state')
[[ "$STATE" == "OPEN" ]] && echo "✓ Circuit breaker opened" || echo "✗ Failed to open"
```

## Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Consul (Port 8500)                       │
│  - Service registry                                         │
│  - Health checks                                            │
└─────────────┬───────────────────────────────┬───────────────┘
              │                               │
              │ Register                      │ Register
              │                               │
┌─────────────▼──────────────┐   ┌───────────▼──────────────┐
│  consul-waiter-service     │   │  customer-service        │
│  (Port 8080)               │   │  (Port 8090)             │
│                            │   │                          │
│  - Coffee CRUD             │◄──│  - Circuit Breaker       │
│  - Order processing        │   │  - OpenFeign client      │
│  - H2 database             │   │  - Load balancing        │
└────────────────────────────┘   └──────────────────────────┘
                                         │
                                         │ Call via Feign
                                         │ (http://waiter-service/...)
                                         │
                                 ┌───────▼──────────────────┐
                                 │   Circuit Breaker        │
                                 │   ┌──────────────────┐   │
                                 │   │     CLOSED       │   │
                                 │   │  (Normal state)  │   │
                                 │   └────────┬─────────┘   │
                                 │            │             │
                                 │   Failure rate ≥ 50%    │
                                 │            │             │
                                 │   ┌────────▼─────────┐   │
                                 │   │      OPEN        │   │
                                 │   │  (Reject calls)  │   │
                                 │   └────────┬─────────┘   │
                                 │            │             │
                                 │   Wait 5 seconds        │
                                 │            │             │
                                 │   ┌────────▼─────────┐   │
                                 │   │   HALF_OPEN      │   │
                                 │   │  (Test calls)    │   │
                                 │   └──────────────────┘   │
                                 └──────────────────────────┘
```

### Request Flow

```
1. Client sends request
   ↓
2. customer-service receives request
   ↓
3. Circuit breaker checks state
   ├─ CLOSED: Allow request
   │  ├─ Call waiter-service via Feign
   │  ├─ Success → Return result
   │  └─ Failure → Record failure, update metrics
   │
   ├─ OPEN: Reject immediately
   │  └─ Return fallback response
   │
   └─ HALF_OPEN: Allow test requests
      ├─ Success → Transition to CLOSED
      └─ Failure → Transition to OPEN
```

## Resilience4j vs Hystrix

| Feature | Resilience4j | Hystrix (Deprecated) |
|---------|-------------|----------------------|
| **Status** | ✅ Active development | ❌ Maintenance mode |
| **Dependencies** | Minimal | Heavy (RxJava, Archaius) |
| **Programming Style** | Functional (Java 8+) | Imperative |
| **Thread Isolation** | Not required | Thread pools required |
| **Metrics** | Micrometer | Netflix Servo |
| **Spring Boot 3** | ✅ Supported | ❌ Not supported |
| **Performance** | Lightweight | Heavier footprint |

## License

MIT License - see [LICENSE](LICENSE) file for details.

## About Us

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。近來也積極結合 AI 技術，推動自動化工作流，讓開發與運維更有效率、更智慧。持續學習與分享，希望能一起推動軟體開發的創新和進步。

## Contact

**風清雲談** - 專注於敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。

- 🌐 官方網站：[風清雲談部落格](https://blog.fengqing.tw/)
- 📘 Facebook：[風清雲談粉絲頁](https://www.facebook.com/profile.php?id=61576838896062)
- 💼 LinkedIn：[Chu Kuo-Lung](https://www.linkedin.com/in/chu-kuo-lung)
- 📺 YouTube：[雲談風清頻道](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- 📧 Email：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**⭐ If this project helps you, please give it a Star!**
