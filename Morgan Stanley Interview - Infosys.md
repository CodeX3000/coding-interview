## Java Project Details

---

### Current Project
_(Details not provided)_

### Current Role in the Team
_(Details not provided)_

### Database Used
_(Details not provided)_

### Deployment Environment
_(Details not provided)_

---

## Java Versions Used

### Java 8 (2014)
- Lambda expressions.
- Stream API for functional-style operations on collections.
- Date and Time API (`java.time` package).
- Default methods in interfaces.

### Java 11 (2018)
- Long-Term Support (LTS) release.
- New HTTP Client API.
- New String methods (`isBlank`, `lines`).
- Removal of Java EE and CORBA modules.

### Java 21 (2023)
#### **Pattern Matching for Switch**
- Enhances `switch` with pattern matching for safer, more expressive code.
- Supports **Type Patterns**, **Null Patterns**, **Combined Patterns**, and **Guard Patterns**.

```java
public class ShapeDemo {
    abstract static class Shape {}
    static class Circle extends Shape { double radius; Circle(double radius) { this.radius = radius; } }
    static class Rectangle extends Shape { double width, height; Rectangle(double width, double height) { this.width = width; this.height = height; } }
    static class Triangle extends Shape { double base, height; Triangle(double base, double height) { this.base = base; this.height = height; } }

    public static void main(String[] args) {
        Shape shape = new Circle(5.0); // Example shape
        double area = switch (shape) {
            case Circle c -> Math.PI * c.radius * c.radius;
            case Rectangle r -> r.width * r.height;
            case Triangle t -> 0.5 * t.base * t.height;
            default -> throw new IllegalArgumentException("Unknown shape: " + shape);
        };
        System.out.println("Area: " + area);
    }
}
```

#### **String Template**
- The `STR` template processor allows string interpolation in Java.

```java
String interpolationUsingSTRProcessor(String feelsLike, String temperature, String unit) {
    return STR."Today's weather is \{ feelsLike }, with a temperature of \{ temperature } degrees \{ unit }";
}
```

---

## New Features of JDK Used
_(Details not provided)_

---

## Services Developed & Designed
- **Redis Cache Layer**

---

## Multi-threading Implementations
- **Loading of reward cards into memory when threshold is met.**
- **Checking Redis health status.**

---

## Producer / Consumer Problem
_(Refer "Producer Consumer Problem.txt")_

---

## Singly Linked List (Reversed Order Nodes)
- Create Node, `addLast()`, `reverse()`, and `print()`.

---

## Concurrent HashMap
- **Thread-safe alternative** to `HashMap`.
- Supports **segmented locking** for higher concurrency.
- **No null keys or values**.
- Provides **atomic operations** (`putIfAbsent()`, `remove()`, `replace()`).

---

## Methods of Object Class
```java
public boolean equals(Object obj) // Compares objects for equality.
public int hashCode() // Returns a hash code value.
public String toString() // Returns a string representation.
protected Object clone() // Creates and returns a copy of this object.
public final Class<?> getClass() // Returns the runtime class.
public void notify() // Wakes up a single waiting thread.
public void notifyAll() // Wakes up all waiting threads.
public void wait() // Causes the thread to wait.
public void wait(long timeout) // Waits for a specified time.
public void wait(long timeout, int nanos) // Waits for a specified time with nanos.
```

---

## Wait() and Notify()
_(Refer "Producer Consumer Problem.txt")_

---

## How to Make an Object Immutable
_(Details not provided)_

---

## Cloneable Interface
_(Details not provided)_

---

## Vending Machine Problem System Design
_(Details not provided)_

---

## MongoDB vs RDBMS
_(Details not provided)_

---

## SQL Query Optimization
- **Clustered Index**: Controls the physical order of data in the table.
- **Primary Key**: By default, a primary key is clustered unless specified otherwise.

---

## Out of Memory Exception (Debugging & Solutions)
_(Details not provided)_

---

## Functional Interfaces
- **Producer**
- **Consumer**
- **Predicate**
- **Function**

---

## Toughest Problem Solved
_(Details not provided)_

---
