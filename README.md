# SPRING BOOT COGNITIVE SKILLS ASSESSMENT

**Name:** Shuyaib Hasan Shuyeb  
**ID:** IT23047

**Total Marks:** 5  
**Total Questions:** 10

---

## Table of Contents

1. [Question 1 – Spring Boot Fundamentals](#question-1--spring-boot-fundamentals)
2. [Question 2 – Annotation: Stereotypes](#question-2--annotation-stereotypes)
3. [Question 3 – Dependency Injection](#question-3--dependency-injection)
4. [Question 4 – Dependency Injection: Ambiguity](#question-4--dependency-injection-ambiguity)
5. [Question 5 – IoC & Bean Configuration](#question-5--ioc--bean-configuration)
6. [Question 6 – JPA: Entity Mapping](#question-6--jpa-entity-mapping)
7. [Question 7 – JPA: Repository](#question-7--jpa-repository)
8. [Question 8 – JDBC](#question-8--jdbc)
9. [Question 9 – REST API: Controller](#question-9--rest-api-controller)
10. [Question 10 – REST API: HTTP Semantics and Error Handling](#question-10--rest-api-http-semantics-and-error-handling)


---

# Question 1 – Spring Boot Fundamentals (Main Class)

### 1. Errors

- No `@SpringBootApplication` annotation.
- `SpringApplication` has not been imported.
- The `run()` method should include the main class as well as command-line arguments.

### 2. Explanation

- The `@SpringBootApplication` annotation identifies which class is the main configuration class in a Spring Boot application.
- It also enables auto-configuration and component scanning.
- `SpringApplication` should be imported from `org.springframework.boot`.
- Including `args` in the `run()` method passes command-line arguments to the application.

### 3. Corrected Code

**DemoApplication.java**

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {

        SpringApplication.run(DemoApplication.class, args);

    }
}
```

### Conclusion

Both the `@SpringBootApplication` annotation and suitable imports are required so that the application can run as a Spring Boot application.

---

# Question 2 – Annotation: Stereotypes

### 1. Errors

- `@Repository` has been used where `@Service` should be used.
- `OrderRepository` is not a Spring Bean because there is no `@Repository` annotation.
- The correct imports and `Order` class are needed.

### 2. Explanation

- `@Service` is used for service-layer operations and business logic.
- `@Repository` is used for data-access operations.
- Classes annotated with `@Service`, `@Repository`, or `@Component` are recognized by Spring as Beans.
- If `OrderRepository` is not recognized as a Bean, Spring will be unable to inject it. This may result in a `NoSuchBeanDefinitionException` or a startup dependency error.

### 3. Corrected Code

**OrderService.java**

```java
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import java.util.List;

@Service
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

**OrderRepository.java**

```java
import org.springframework.stereotype.Repository;
import java.util.ArrayList;
import java.util.List;

@Repository
public class OrderRepository {

    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

### Conclusion

Business logic should be associated with `@Service`, while database access should be associated with `@Repository`. Both classes need to be recognized by Spring as Beans.

---

# Question 3 – Dependency Injection

### 1. Problems

- The constructor invokes the `init()` method before the fields have been injected.
- Therefore, the `gateway` field is null at that time, and a `NullPointerException` is thrown.

### 2. Explanation

- Spring instantiates an object and then injects its fields.
- Code inside a constructor executes before field injection.
- Constructor injection or a lifecycle callback can be used to guarantee that a dependency is available before the `init()` method is executed.

### 3. Corrected Code

**Solution 1: Constructor Injection**

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Solution 2: Using @PostConstruct**

```java
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import jakarta.annotation.PostConstruct;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

### Conclusion

Constructor injection and the `@PostConstruct` annotation help avoid a `NullPointerException` caused by attempting to use an uninitialized dependency.

---

# Question 4 – Dependency Injection: Ambiguity

### 1. Errors

- `EmailNotifier` and `SmsNotifier` both implement `Notifier` and are components.
- Spring detects two suitable Beans to inject into `Notifier` and cannot determine which one to use.

### 2. Explanation

- This results in a startup error called `NoUniqueBeanDefinitionException`.
- `@Primary` designates which Bean should be used by default.
- `@Qualifier` allows a particular Bean to be selected using its name.

### 3. Corrected Code

**Solution 1: Using @Primary**

```java
import org.springframework.stereotype.Component;
import org.springframework.context.annotation.Primary;

@Component
@Primary
public class EmailNotifier implements Notifier {

    public void send(String msg) {
        // send email
    }
}
```

**AlertService.java**

```java
import org.springframework.stereotype.Service;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Solution 2: Using @Qualifier**

```java
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Qualifier;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(
            @Qualifier("smsNotifier") Notifier notifier) {

        this.notifier = notifier;
    }
}
```

### Conclusion

`@Primary` selects a default Bean, while `@Qualifier` allows a specific Bean to be selected.

---

# Question 5 – IoC & Bean Configuration

### 1. Errors

- `ReportService` is explicitly creating an instance of `AppConfig` and calling the `dataSource()` method without using Spring's IoC Container.
- This can result in multiple `HikariDataSource` objects being instantiated.

### 2. Explanation

- The IoC Container is responsible for creating, configuring, and managing Beans.
- By explicitly calling `new AppConfig().dataSource()`, dependency injection and Spring's Bean lifecycle are bypassed.
- Each manual method invocation may create a new DataSource instead of using the IoC Container-managed DataSource Bean.
- By injecting `DataSource` through the constructor, Spring can provide its managed DataSource Bean.

### Configuration Note

Before establishing a database connection, `HikariDataSource` requires appropriate database configuration information, including a JDBC URL and login details.

In a real Spring Boot application, DataSource properties are commonly specified in `application.properties` or `application.yml`.

### 3. Corrected Code

**AppConfig.java**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import com.zaxxer.hikari.HikariDataSource;
import javax.sql.DataSource;

@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

**ReportService.java**

```java
import org.springframework.stereotype.Service;
import javax.sql.DataSource;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        DataSource ds = this.dataSource;
        // use ds
    }
}
```

### Conclusion

The DataSource Bean should be instantiated and injected by the Spring IoC Container. Object instantiation should not be done manually.

---

# Question 6 – JPA: Entity Mapping

### 1. Errors

- The primary key field lacks an `@Id` mapping.
- There is no semicolon following the email field declaration.
- A package-private (default) no-argument constructor has been defined. JPA expects either a public or protected no-argument constructor.

### 2. Explanation

- JPA entities must have a primary key.
- The `@Id` annotation defines which field is the primary key.
- The `@GeneratedValue` annotation can be used to automatically generate primary keys.
- Java fields must be terminated with semicolons.
- JPA entities must have a public or protected no-argument constructor.

### 3. Corrected Code

**Student.java**

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Column;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

### Conclusion

JPA entities must have a primary key, correctly declared fields, and a public or protected no-argument constructor.

---

# Question 7 – JPA: Repository

### 1. Errors

- `StudentRepository` should be an interface rather than a class.
- `JpaRepository` requires two generic arguments: one for the entity type and another for the primary key type.
- The `findByNameAndAge()` method does not have an age argument.
- The `Student` entity must also have an age field so that the derived query can be created.

### 2. Explanation

- Spring Data JPA enables repositories through interfaces.
- By extending `JpaRepository`, the repository can handle `Student` entities with `Long` primary keys.
- Derived queries are created using the property names of the entity.
- Both name and age arguments are required for the `findByNameAndAge()` derived query.

### 3. Corrected Code

**StudentRepository.java**

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public interface StudentRepository
        extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

**Student Entity must include an age property:**

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private Integer age;

    public Student() {
    }
}
```

### Conclusion

A JPA repository interface should extend `JpaRepository` with the appropriate entity and primary key types. Derived query arguments must correspond to entity properties.

---

# Question 8 – JDBC

### 1. Errors

- SQL Injection: User input for the city is directly added to the SQL query.
- Resources such as `Connection`, `Statement`, and `ResultSet` are not being closed.

### 2. Explanation

- User input can be used within SQL code to alter what is being queried.
- A `PreparedStatement` uses a parameter marker (`?`). City data is then recognized as data rather than SQL code.
- Failure to close resources can cause resource leakage and database connection depletion.
- Resources are automatically closed at the end of a try-with-resources block.

### 3. Corrected Code

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city)
        throws SQLException {

    List<String> names = new ArrayList<>();

    String sql = "SELECT name FROM users WHERE city = ?";

    try (Connection conn =
            DriverManager.getConnection(url, user, pass);

         PreparedStatement stmt = conn.prepareStatement(sql)) {

        stmt.setString(1, city);

        try (ResultSet rs = stmt.executeQuery()) {

            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
```

### Conclusion

`PreparedStatement` helps prevent SQL Injection, while try-with-resources automatically closes database resources.

---

# Question 9 – REST API: Controller

### 1. Errors

- `@Controller` is used instead of `@RestController` for a REST API.
- The `getUser()` method is missing `@PathVariable` on its `id` parameter.
- The `create()` method is missing `@RequestBody` to bind JSON request data.

### 2. Explanation

- `@Controller` is mainly used in MVC applications that return views.
- `@RestController` combines `@Controller` and `@ResponseBody`, so returned objects are written to the response body, usually as JSON.
- `@PathVariable` extracts a value such as `5` from `/api/users/5`.
- `@RequestBody` converts incoming JSON data into a Java object.

### 3. Corrected Code

**UserController.java**

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.beans.factory.annotation.Autowired;

@RestController
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

### Example GET Request

```http
GET /api/users/5
```

### Example POST Request

```http
POST /api/users
Content-Type: application/json
```

**JSON Body:**

```json
{
    "name": "Rahim",
    "email": "rahim@gmail.com"
}
```

### Conclusion

`@RestController`, `@PathVariable`, and `@RequestBody` are necessary for handling these REST API requests correctly.

---

# Question 10 – REST API: HTTP Semantics and Error Handling

### 1. Errors

- Calling `.get()` on an empty `Optional` causes `NoSuchElementException`.
- The deletion endpoint uses `@PostMapping` instead of the REST-appropriate `@DeleteMapping`.
- The controller does not return appropriate HTTP status codes for success and not-found cases.

### 2. Explanation

- `findById()` returns `Optional<Product>`, which may be empty when the product does not exist.
- Using `map()` and `orElseGet()` safely handles both found and not-found cases.
- `DELETE` is the standard HTTP method for deleting a resource.
- GET should return `200 OK` when a product is found and `404 Not Found` when it is missing.
- A successful deletion can return `204 No Content`.

### 3. Corrected Code

**ProductController.java**

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;
import org.springframework.beans.factory.annotation.Autowired;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository repo;

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(
            @PathVariable Long id) {

        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElseGet(() ->
                        ResponseEntity.notFound().build()
                );
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(
            @PathVariable Long id) {

        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }

        repo.deleteById(id);

        return ResponseEntity.noContent().build();
    }
}
```

### Example GET Request

```http
GET /api/products/5
```

- `200 OK` if the product is found.
- `404 Not Found` if the product does not exist.

### Example DELETE Request

```http
DELETE /api/products/5
```

- `204 No Content` if the product is successfully deleted.
- `404 Not Found` if the product does not exist.

### Conclusion

Proper `Optional` handling, RESTful HTTP methods, and correct response status codes make REST APIs more reliable and consistent.

---

# Final Summary

| Question | Topic | Main Concepts |
|---|---|---|
| Q1 | Framework Basics | `@SpringBootApplication` |
| Q2 | Stereotypes | `@Service`, `@Repository` |
| Q3 | Dependency Injection | Constructor Injection, `@PostConstruct` |
| Q4 | DI Ambiguity | `@Primary`, `@Qualifier` |
| Q5 | IoC | Spring Container, `@Bean`, `@Configuration` |
| Q6 | JPA Entity | `@Entity`, `@Id`, `@Column` |
| Q7 | JPA Repository | `JpaRepository`, Generics, Derived Queries |
| Q8 | JDBC | `PreparedStatement`, Try-with-resources |
| Q9 | REST Controller | `@RestController`, `@PathVariable`, `@RequestBody` |
| Q10 | REST API | `Optional`, `@DeleteMapping`, HTTP Status Codes |

---

## Important Notes

1. The JPA examples use `jakarta.persistence`, which is appropriate for Spring Boot 3 and later.
2. For Spring Boot 2, use `javax.persistence` imports instead.
3. These are corrected illustrative code examples.
4. Supporting classes such as `User`, `Order`, `PaymentGateway`, `Product`, and their service/repository implementations must exist in the actual project.
5. Replace sample GitHub URLs with your actual repository URL if required.

---


---

⭐ If you find this repository helpful, feel free to explore the solutions and learn the core concepts of Spring Boot.
