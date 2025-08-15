## Java Basics

---

### Primitive Types

| Type   | Bytes | Range |
|--------|--------|---------------------------------|
| byte   | 1      | [-128, 127] |
| short  | 2      | [-32K, 32K] |
| int    | 4      | [-2B, 2B] |
| long   | 8      | - |
| float  | 4      | - |
| double | 8      | - |
| char   | 16     | A, B, C... |
| boolean| 1      | true/false |

---

### Implicit Casting
```
byte --> short --> int --> long --> float --> double
```
*Implicit casting happens when there is no chance for data loss.*

---

### Boxing & Unboxing
```java
// Boxing
Integer i = Integer.valueOf(1);

// Auto Boxing
Integer i = 1;

// Unboxing
Integer i = Integer.valueOf(1);
int j = i.intValue();

// Auto Unboxing
int j = i;
```

---

### Serializable Interface
The `Serializable` interface is present in `java.io` package. It is a **marker interface** with no methods or fields. Classes implement it to allow their instances to be **serialized and deserialized**.

- **Serialization**: Converts an object's state to a byte stream using `ObjectOutputStream`.
- **Deserialization**: Recreates the object from the byte stream using `ObjectInputStream`.
- `serialVersionUID`: Identifier used during serialization/deserialization.

---

### Error vs Exception
- **Errors**: Unrecoverable system issues beyond program control.
- **Exceptions**: Unexpected events in the program that can often be handled.

#### Hierarchy:
```
Throwable
├── Error
└── Exception
    ├── RuntimeException (Unchecked)
    │   ├── NullPointerException
    └── IOException (Checked)
        ├── FileNotFoundException
```

---

### OOPS Concepts

#### Abstraction
- Hides implementation details, exposing only necessary parts.
- Achieved using **interfaces** and **abstract classes**.

---

#### Encapsulation
- Wrapping data and methods in a single unit.
- Use **private** variables with **getter/setter** methods.

---

#### Inheritance
- Allows a class to inherit another class's properties.
- Uses the `extends` keyword.

---

#### Polymorphism
- **Method Overloading** (Compile-time): Same method name, different parameters.
- **Method Overriding** (Run-time): Child class redefines a method from the parent class.

---

### Interface & Abstract Class
#### Interface
- Defines a contract that classes must follow.
- Cannot be instantiated.
- Supports multiple implementations.

---

#### Abstract Class
- Contains both abstract and concrete methods.
- Cannot be instantiated.

---

### Lambda Expressions
A **lambda expression** is an **anonymous function**.
```java
(int x, int y) -> x + y;
```

---

### Functional Interfaces
| Type     | Description |
|----------|-------------------------------------------------|
| Consumer | Accepts a single argument, returns no result. |
| Predicate | Accepts a single argument, returns boolean. |
| Function  | Accepts a single argument, returns a result. |
| Supplier  | Provides a result with no arguments. |

---

### Streams
A **Stream** in Java is a sequence of data that allows operations like **filtering, mapping, and reducing**.

---

### Java 21 Features
- **String Templates**:
  ```java
  String line = STR."My name is \{name}. My age is \{age}.";
  ```
- **Z Garbage Collection (ZGC)**: Performs expensive tasks **concurrently**.
- **Virtual Threads**: Lightweight threads that optimize performance.

---

### Threads
A **Thread** is a unit of execution with states:
```
New -> Runnable -> Running -> Blocked/Waiting -> Terminated
```

---

### Hash Code & Equals
- If two objects are **equal**, their hash codes **must be the same**.
- If two objects are **unequal**, their hash codes **may be different**.
```java
@Override
public int hashCode() {
    return Objects.hash(name, age);
}
```

---

### SQL Joins
| Join Type      | Description |
|---------------|-------------------------------------------------|
| INNER JOIN    | Matches records in both tables. |
| LEFT JOIN     | All records from left + matched from right. |
| RIGHT JOIN    | All records from right + matched from left. |
| FULL JOIN     | All records from both tables. |
| SELF JOIN     | Joins a table with itself. |

---

### Spring 6 & Spring Boot 3
- **Spring Boot 3 requires Java 17+**.
- **Migration from Java EE to Jakarta EE APIs**.
- **Removed deprecated RPC-style remoting**.

---

### Design Patterns
#### Creational Patterns
- **Prototype**: Clones an existing object.
- **Singleton**: Ensures only one instance.
- **Factory**: Defers object creation.
- **Builder**: Separates object construction from representation.

---

#### Structural Patterns
- **Adapter**: Converts one interface to another.
- **Decorator**: Adds behavior dynamically.
- **Facade**: Simplifies interactions with a complex system.

---

#### Behavioral Patterns
- **Strategy**: Defines a family of algorithms.
- **Observer**: Notifies dependent objects of state changes.
- **Command**: Encapsulates a request as an object.

---

### Access Modifiers
| Modifier   | Same Class | Same Package | Other Package - Subclass | Other Package - Other Class |
|------------|-----------|-------------|---------|------------|
| private    | ✔️        | ❌          | ❌      | ❌         |
| default    | ✔️        | ✔️          | ❌      | ❌         |
| protected  | ✔️        | ✔️          | ✔️      | ❌         |
| public     | ✔️        | ✔️          | ✔️      | ✔️         |

---
