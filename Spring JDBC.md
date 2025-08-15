# JDBC Template in Spring Framework

## **1. Overview**
JDBC Template is a core part of the **Spring JDBC module**, simplifying database operations and reducing boilerplate code required for interacting with relational databases. It handles **database connections, statement execution, transaction management, and exception handling** internally.

## **2. Key Features**
- **Simplifies database access** by handling connection management and resource cleanup.
- **Reduces boilerplate code** associated with JDBC API.
- **Supports query execution** for SELECT, INSERT, UPDATE, DELETE operations.
- **Provides RowMapper support** for result set mapping.
- **Built-in exception handling** with meaningful SQL error messages.
- **Supports named parameters** with NamedParameterJdbcTemplate.
- **Integrates well with Spring Boot and Spring Data.**

## **3. How to Download and Configure JDBC Template**
### **A. Adding Dependency (Maven/Gradle)**
**For Maven:**
```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-jdbc</artifactId>
    <version>5.3.20</version>
</dependency>
```

**For Gradle:**
```gradle
dependencies {
    implementation 'org.springframework:spring-jdbc:5.3.20'
}
```

### **B. Configuring DataSource Bean**
Before using `JdbcTemplate`, we need to configure a **DataSource** bean.
```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.datasource.DriverManagerDataSource;

import javax.sql.DataSource;

@Configuration
public class DatabaseConfig {

    @Bean
    public DataSource dataSource() {
        DriverManagerDataSource dataSource = new DriverManagerDataSource();
        dataSource.setDriverClassName("com.mysql.cj.jdbc.Driver");
        dataSource.setUrl("jdbc:mysql://localhost:3306/mydb");
        dataSource.setUsername("root");
        dataSource.setPassword("password");
        return dataSource;
    }

    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}
```

## **4. Basic CRUD Operations Using JDBC Template**
### **A. Insert Operation**
```java
public void insertUser(int id, String name, String email) {
    String sql = "INSERT INTO users (id, name, email) VALUES (?, ?, ?)";
    jdbcTemplate.update(sql, id, name, email);
}
```

### **B. Update Operation**
```java
public void updateUser(int id, String newEmail) {
    String sql = "UPDATE users SET email = ? WHERE id = ?";
    jdbcTemplate.update(sql, newEmail, id);
}
```

### **C. Delete Operation**
```java
public void deleteUser(int id) {
    String sql = "DELETE FROM users WHERE id = ?";
    jdbcTemplate.update(sql, id);
}
```

### **D. Fetching Single Record Using RowMapper**
```java
public User getUserById(int id) {
    String sql = "SELECT * FROM users WHERE id = ?";
    return jdbcTemplate.queryForObject(sql, new Object[]{id}, new BeanPropertyRowMapper<>(User.class));
}
```

### **E. Fetching Multiple Records**
```java
public List<User> getAllUsers() {
    String sql = "SELECT * FROM users";
    return jdbcTemplate.query(sql, new BeanPropertyRowMapper<>(User.class));
}
```

## **5. NamedParameterJdbcTemplate**
- This class allows using **named parameters** instead of traditional `?` placeholders.

```java
@Autowired
private NamedParameterJdbcTemplate namedParameterJdbcTemplate;

public void insertUser(User user) {
    String sql = "INSERT INTO users (id, name, email) VALUES (:id, :name, :email)";
    MapSqlParameterSource params = new MapSqlParameterSource();
    params.addValue("id", user.getId());
    params.addValue("name", user.getName());
    params.addValue("email", user.getEmail());
    namedParameterJdbcTemplate.update(sql, params);
}
```

## **6. Exception Handling in JDBC Template**
Spring provides **DataAccessException**, a generic exception hierarchy for SQL errors.
- `DuplicateKeyException` – Raised when an insert violates unique constraints.
- `DataIntegrityViolationException` – Raised for referential integrity violations.
- `IncorrectResultSizeDataAccessException` – Raised when an unexpected number of rows is returned.

Example:
```java
try {
    jdbcTemplate.update("INSERT INTO users (id, name) VALUES (?, ?)", 1, "John Doe");
} catch (DataAccessException ex) {
    System.out.println("Error inserting user: " + ex.getMessage());
}
```

## **7. Advantages of JDBC Template**
✅ **Removes boilerplate JDBC code** – No need for manually managing `Connection`, `Statement`, `ResultSet`.
✅ **Provides better exception handling** – Converts SQL exceptions into Spring exceptions.
✅ **Supports connection pooling** – Works well with `HikariCP` and `Apache DBCP`.
✅ **Improves performance** – Executes queries efficiently and supports batch processing.
✅ **Works seamlessly with Spring Boot** – Auto-configured with `spring-boot-starter-data-jdbc`.

---

### **8. Final Thoughts**
JDBC Template is a **powerful and flexible** way to interact with relational databases in Spring. It provides **cleaner, more readable, and maintainable code** compared to raw JDBC. 

Would you like more details on **batch processing, transactions, or performance tuning**? 🚀
