# Project Reactor in Spring Boot

## **1. Overview**
Project Reactor is a fully **non-blocking, reactive programming library** that enables asynchronous data processing in Java. It is the foundation for **Spring WebFlux**, which provides reactive capabilities to Spring Boot applications.

**Key Features of Project Reactor:**
- **Reactive Streams API** – Supports `Publisher`, `Subscriber`, `Subscription`, and `Processor`.
- **Two Core Types** – `Mono<T>` (0-1 item) and `Flux<T>` (0-N items).
- **Backpressure Support** – Controls data flow between publisher and subscriber.
- **Functional, Event-Driven** – Uses functional programming techniques.

---

## **2. Setting Up Project Reactor in Spring Boot**
### **A. Add Dependencies**
For **Spring WebFlux** (Reactor-powered reactive web framework):
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

For **Reactor Core Library**:
```xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-core</artifactId>
</dependency>
```

For **Reactor Test (Testing Support)**:
```xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-test</artifactId>
</dependency>
```

---

## **3. Core Concepts of Project Reactor**
### **A. `Mono<T>`: A Reactive Type for a Single Item**
```java
Mono<String> monoExample = Mono.just("Hello, Reactive World!");
monoExample.subscribe(System.out::println);
```
- Emits **0 or 1** item and then completes.
- Used for **single-value responses** (e.g., fetching a single record from DB).

### **B. `Flux<T>`: A Reactive Type for Multiple Items**
```java
Flux<String> fluxExample = Flux.just("A", "B", "C");
fluxExample.subscribe(System.out::println);
```
- Emits **0 to N** items and then completes.
- Used for **streaming data** (e.g., querying multiple database records).

---

## **4. Using Project Reactor in Spring WebFlux**
### **A. Creating a Reactive REST Controller**
```java
@RestController
@RequestMapping("/users")
public class UserController {
    @GetMapping("/{id}")
    public Mono<User> getUserById(@PathVariable String id) {
        return userService.findUserById(id);
    }

    @GetMapping
    public Flux<User> getAllUsers() {
        return userService.findAllUsers();
    }
}
```
- `Mono<User>` – Returns a single user.
- `Flux<User>` – Returns a stream of users.

### **B. Implementing a Reactive Service Layer**
```java
@Service
public class UserService {
    private final UserRepository userRepository;
    
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public Mono<User> findUserById(String id) {
        return userRepository.findById(id);
    }

    public Flux<User> findAllUsers() {
        return userRepository.findAll();
    }
}
```

---

## **5. Reactive Database Access with Spring Data R2DBC**
Spring provides **R2DBC (Reactive Relational Database Connectivity)** for working with relational databases in a non-blocking way.

### **A. Add R2DBC Dependency**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-r2dbc</artifactId>
</dependency>
<dependency>
    <groupId>io.r2dbc</groupId>
    <artifactId>r2dbc-postgresql</artifactId>
</dependency>
```

### **B. Configure R2DBC DataSource**
```yaml
spring:
  r2dbc:
    url: r2dbc:postgresql://localhost:5432/mydb
    username: myuser
    password: mypassword
```

### **C. Define a Reactive Repository**
```java
@Repository
public interface UserRepository extends ReactiveCrudRepository<User, String> {
    Flux<User> findByName(String name);
}
```
- `ReactiveCrudRepository` provides **non-blocking database access**.
- `Flux<User> findByName(String name);` – Returns multiple users.

---

## **6. Handling Backpressure in Project Reactor**
Backpressure ensures that data flows smoothly without overwhelming subscribers.

### **A. Dropping Excess Items**
```java
Flux.range(1, 1000)
    .onBackpressureDrop()
    .subscribe(System.out::println);
```
- Drops excess items when a subscriber cannot keep up.

### **B. Buffering Data**
```java
Flux.range(1, 1000)
    .onBackpressureBuffer(50)
    .subscribe(System.out::println);
```
- Buffers items in memory until the subscriber is ready.

### **C. Handling Slow Subscribers**
```java
Flux.interval(Duration.ofMillis(100))
    .onBackpressureLatest()
    .subscribe(System.out::println);
```
- Only keeps the latest item in the buffer.

---

## **7. Testing with Project Reactor**
Reactor provides `StepVerifier` for testing.

```java
@Test
void testMono() {
    Mono<String> mono = Mono.just("Hello");
    StepVerifier.create(mono)
        .expectNext("Hello")
        .verifyComplete();
}
```

```java
@Test
void testFlux() {
    Flux<Integer> flux = Flux.range(1, 3);
    StepVerifier.create(flux)
        .expectNext(1, 2, 3)
        .verifyComplete();
}
```

---

## **8. When to Use Project Reactor?**
| Use Case | Suitable? |
|----------|-----------|
| **REST API (Spring WebFlux)** | ✅ Yes |
| **High-concurrency applications** | ✅ Yes |
| **Database queries (R2DBC, MongoDB)** | ✅ Yes |
| **CPU-bound tasks (image processing, ML, encryption)** | ❌ No |
| **Blocking I/O operations (JDBC, file system)** | ❌ No |

---

## **9. Conclusion**
- **Project Reactor enables reactive, non-blocking programming** in Spring Boot.
- **Mono and Flux** provide powerful tools for handling reactive data streams.
- **Spring WebFlux and R2DBC** integrate well with Reactor for building scalable apps.
- **Backpressure techniques** ensure efficient resource utilization.

Would you like more details on **error handling, advanced threading, or integrating Reactor with Kafka?** 🚀
