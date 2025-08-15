# Implementing Interleaving in Google Cloud Spanner

## **1. Overview**
Interleaving in Google Cloud Spanner is a schema design technique that **colocates child tables within their parent tables** to optimize query performance and reduce storage fragmentation. This technique is particularly useful for hierarchical or relational data structures where frequent **parent-child joins** are required.

---

## **2. Benefits of Interleaving**
✅ **Faster queries** – Parent-child records are stored together, reducing retrieval time.
✅ **Optimized storage** – Reduces fragmentation and improves efficiency.
✅ **Automatic cascading deletes** – Deleting a parent row removes all associated child rows.
✅ **Better indexing** – Efficient use of primary key indexes.
✅ **Reduces network latency** – Eliminates the need for expensive joins across partitions.

---

## **3. Defining Interleaving in Spanner Schema**
Interleaving is implemented in Spanner using the `INTERLEAVE IN PARENT` statement.

### **Example: Creating Interleaved Tables in SQL**
```sql
CREATE TABLE Customers (
    CustomerID STRING(36) NOT NULL,
    Name STRING(100),
) PRIMARY KEY (CustomerID);

CREATE TABLE Orders (
    CustomerID STRING(36) NOT NULL,
    OrderID STRING(36) NOT NULL,
    OrderDate TIMESTAMP,
) PRIMARY KEY (CustomerID, OrderID),
  INTERLEAVE IN PARENT Customers ON DELETE CASCADE;
```

### **Explanation:**
- `INTERLEAVE IN PARENT Customers` – This makes `Orders` a **child table** of `Customers`.
- `PRIMARY KEY (CustomerID, OrderID)` – The child table’s primary key **must start with** the parent’s primary key.
- `ON DELETE CASCADE` – Automatically deletes child rows when the parent row is removed.

---

## **4. Implementing Interleaving in Spring Data JPA**
To use interleaving in **Spring Data JPA**, we use the `@Interleaved` annotation from Google’s Spring Cloud Spanner library.

### **A. Define the Parent Entity (`Customer`)**
```java
import com.google.cloud.spring.data.spanner.core.mapping.Table;
import com.google.cloud.spring.data.spanner.core.mapping.PrimaryKey;
import javax.persistence.*;
import java.util.List;

@Entity
@Table(name = "Customers")
public class Customer {
    @Id
    @PrimaryKey
    private String customerId;

    @Column(name = "Name")
    private String name;

    @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Order> orders;
}
```

### **B. Define the Child Entity (`Order`)**
```java
import com.google.cloud.spring.data.spanner.core.mapping.*;
import javax.persistence.*;
import java.io.Serializable;

@Entity
@Table(name = "Orders")
@Interleaved(parentEntity = Customer.class)
public class Order {
    @EmbeddedId
    private OrderKey orderKey;

    @Column(name = "OrderDate")
    private String orderDate;

    @ManyToOne
    @MapsId("customerId")
    private Customer customer;
}
```

### **C. Define Composite Primary Key (`OrderKey`)**
```java
import javax.persistence.Embeddable;
import java.io.Serializable;

@Embeddable
public class OrderKey implements Serializable {
    private String customerId;
    private String orderId;
}
```

### **Explanation:**
- `@Interleaved(parentEntity = Customer.class)` – Marks `Order` as interleaved in `Customer`.
- `@EmbeddedId` – Defines a composite primary key that includes `CustomerID`.
- `@OneToMany(fetch = FetchType.LAZY)` – Optimizes query performance by loading orders **only when accessed**.
- `@ManyToOne @MapsId("customerId")` – Ensures that `CustomerID` in `Orders` is mapped from `Customer`.

---

## **5. Querying Interleaved Data in Spring Data JPA**
Fetching parent-child relationships in Spanner is optimized due to **interleaved storage**.

### **A. Fetching Orders by Customer ID**
```java
@Query("SELECT * FROM Orders WHERE CustomerID = :customerId")
List<Order> findOrdersByCustomerId(@Param("customerId") String customerId);
```

### **B. Lazy Loading in Action**
```java
Customer customer = customerRepository.findById("C123").get();
List<Order> orders = customer.getOrders(); // Orders are fetched only when accessed
```

---

## **6. Considerations When Using Interleaving**
🔹 **Hierarchy Limit** – Spanner allows **only one level** of interleaving (no grandchild tables).  
🔹 **Query Optimization** – Use **indexed queries** for better lookup performance.  
🔹 **Deletion Behavior** – Parent deletion automatically deletes all child rows due to `ON DELETE CASCADE`.  
🔹 **Partitioning Impact** – Overuse of interleaving may impact Spanner’s **scalability**.  

---

## **7. Conclusion**
Interleaving in Spanner **optimizes hierarchical data storage**, enhances query efficiency, and reduces join costs. With **Spring Data JPA and the @Interleaved annotation**, developers can easily integrate interleaved tables into their applications while leveraging **lazy loading** for performance optimization.

Would you like additional examples or best practices? 🚀
