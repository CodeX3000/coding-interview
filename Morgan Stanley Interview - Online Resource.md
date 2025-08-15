# Morgan Stanley Interview Questions

---

## General Questions

### Tell me about your current project and your roles and responsibility.
_(Provide details about your current project, the technologies used, and your contributions.)_

---

## Java Programming Questions

### 1. Write a Java function to reverse a string using recursion.
```java
/* Reverse string using recursion */
public static String reverseUsingRecursion(String str) {
    return reverseUsingRecursion(str, new StringBuilder());
}

private static String reverseUsingRecursion(String str, StringBuilder result) {
    if (str == null) {
        throw new IllegalArgumentException("String is null");
    }

    if (str.length() == 1) {
        result.append(str);
    } else {
        result.append(str.charAt(str.length() - 1));
        reverseUsingRecursion(str.substring(0, str.length() - 1), result);
    }

    return result.toString();
}
```

---

### 2. Write a Java program to represent an LRU Cache.
_(Provide an implementation of LRU Cache using LinkedHashMap or a Doubly Linked List with HashMap.)_

---

### 3. Write a Java program to find the unique element from an array of duplicates.

#### Example:
**Input Array:** `1 2 1 1 2 3 4 2 4 5 2 4 5`

**Output:** `3`

**Optimal Solution:** Use **HashMap** to store frequencies and find the unique element efficiently.

---

### 4. How will you know whether your child thread has completed execution or thrown an exception?
_(Explain using Thread `join()` method and exception handling techniques in multithreading.)_

---

### 5. Do you know any way to return a value from your child thread to the main thread?
_(Explain Callable & Future in Java for returning values from a thread.)_

---

### 6. What's the difference between `Future` and `FutureTask` in Java?
_(Explain key differences between `Future` and `FutureTask`, including how `FutureTask` is a concrete implementation of `Future` and can be used with `ExecutorService`.)_

---

## Object-Oriented Design (OOD) Questions

### 7. Suppose you own a furniture shop.
#### Objects:
- Table, Chair, Doors

#### Materials:
- Wood, Glass, Plastic

#### Properties:
- Each object has different weights based on the material used.

**Question:** How would you design a class structure to represent this furniture shop? _(Draw a class diagram or write Java class representations.)_

---

## Java Memory Management & Garbage Collection

### 8. How does the garbage collector work? Explain different memory areas in JVM.
_(Explain the Young Generation, Old Generation, Permanent Generation (MetaSpace in Java 8+), and Garbage Collection algorithms.)_

---

## Data Processing Question

### 9. You are given multiple files containing comma-separated data in the format: `personName, skill`.
#### Example Files:

**File 1:**
```
abc,java
xyz,database
```

**File 2:**
```
Meet,XML
Rahul,HTML
```

**File 3:**
```
abc,oracle
Meet,XML
```

#### Expected Output:
```
abc: java, oracle
xyz: database
Meet: XML
Rahul: HTML
```

#### **Which data structure will you use and why?**
_(Explain why a `HashMap<String, List<String>>` would be a good choice to store and efficiently retrieve skills for each person.)_

---

## Java Concurrency Questions

### 10. Why is `ConcurrentHashMap` a good choice for many read operations and fewer write operations?
_(Explain how `ConcurrentHashMap` is optimized for concurrent reads and locks only segments during writes, improving performance.)_

---

## Behavioral Questions

### 11. Why do you want to join Morgan Stanley?
_(Provide a compelling reason based on the company’s values, innovation, and role expectations.)_

---
