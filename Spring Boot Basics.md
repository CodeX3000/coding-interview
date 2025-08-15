# Spring Boot Basics

---

## Dependency Injection

Dependency Injection (DI) is a design pattern used in software development to achieve loose coupling between classes and their dependencies. Instead of a class creating its own dependencies, these dependencies are provided by an external source, known as the injector. This approach enhances the flexibility, testability, and maintainability of the code.

### Key Concepts:
#### Roles in Dependency Injection
- **Client**: The class that depends on the services provided by another class.
- **Service**: The class that provides the functionality required by the client.
- **Injector**: The component responsible for creating instances of services and injecting them into the client.
- **Interface**: Defines the contract that the service must implement, promoting flexibility and the ability to swap implementations.

### Types of Dependency Injection:
- **Constructor Injection**: Dependencies are provided through a class constructor.
- **Field/Property Injection**: Dependencies are provided through public properties.
- **Setter/Method Injection**: Dependencies are provided through methods, often via an interface.

### Benefits:
- **Loose Coupling**: Classes are not tightly bound to specific implementations, making the system more flexible and adaptable to changes.
- **Testability**: Dependencies can be easily mocked or stubbed for unit testing, facilitating isolated testing of components.
- **Maintainability**: Code becomes more modular and easier to manage as dependencies are explicit.

---

## Inversion of Control

Inversion of Control (IoC) is a principle in software engineering which transfers the control of objects or portions of a program to a container or framework. IoC enables a framework to take control of the flow of a program and make calls to custom code.

### Advantages:
- Decoupling the execution of a task from its implementation.
- Making it easier to switch between different implementations.
- Greater modularity of a program.
- Greater ease in testing by isolating a component or mocking its dependencies.

IoC can be achieved through:
- Strategy design pattern
- Service Locator pattern
- Factory pattern
- Dependency Injection (DI)

---

## The Spring IoC Container

An IoC container is a common characteristic of frameworks that implement IoC.

In the Spring framework, the interface **`ApplicationContext`** represents the IoC container. The Spring container is responsible for instantiating, configuring, and assembling objects known as **beans**, as well as managing their life cycles.

---

## Beans in Spring

A **bean** is an object managed by the Spring IoC container. Beans are the backbone of a Spring application and are instantiated, assembled, and managed by the IoC container.

---

## Maven

### What is Maven?
Maven is a build automation tool primarily used for Java-based projects. It simplifies the build process, including tasks such as source code compilation, testing, packaging, and deployment.

Maven uses a **Project Object Model (POM)**, where the `pom.xml` file describes the project's configuration and dependency management.

### Key Features:
- **Dependency Management**: Automatically downloads required libraries from a central repository.
- **Standardized Project Structure**: Provides a common directory layout.
- **Build Lifecycle**: Consists of phases such as `validate`, `compile`, `test`, `package`, `verify`, `install`, and `deploy`.
- **Plugins**: Support for various plugins to perform compilation, testing, packaging, deployment, and documentation generation.
- **Central Repository**: Simplifies dependency management.
- **IDE Integration**: Works with IDEs like Eclipse, IntelliJ IDEA, and NetBeans.

### Maven Build Lifecycle:
1. **Validate** - Checks if the project structure is correct.
2. **Compile** - Compiles the source code.
3. **Test** - Runs unit tests.
4. **Package** - Packages the compiled code into a distributable format (JAR/WAR).
5. **Verify** - Ensures the project meets quality standards.
6. **Install** - Installs the package on the local system.
7. **Deploy** - Copies the packaged code to a remote repository.

---

## Spring Boot

Spring Boot is an open-source framework for building Java-based applications. It simplifies the development process by providing a pre-configured setup, making it easier to create production-ready applications with minimal effort.

### Key Features:
- **Auto-Configuration**: Reduces boilerplate code by automatically configuring components.
- **Standalone Applications**: Applications can run with an embedded server like Tomcat.
- **Starter Dependencies**: Provides "starter" modules for web, data access, security, etc.
- **Actuator**: Includes tools for monitoring and managing applications.

---

## Spring vs Spring Boot

| Feature       | Spring Framework | Spring Boot |
|--------------|-----------------|-------------|
| Configuration | Manual | Auto-Configuration |
| Focus | Flexible, modular | Production-ready setup |
| Embedded Server | No | Yes |
| Complexity | High | Low |

Spring Boot builds on top of Spring, offering convenience, simplicity, and out-of-the-box functionality.

---

## Important Spring Boot Annotations

- `@SpringBootApplication` - Combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.
- `@RestController` - Combines `@Controller` and `@ResponseBody`, used for RESTful web services.
- `@RequestMapping` - Maps web requests to specific handler methods.
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` - Specialized versions of `@RequestMapping`.
- `@Autowired` - Used for dependency injection.
- `@Service` - Marks a class as a service component.
- `@Repository` - Indicates a Data Access Object (DAO) component.
- `@Component` - A generic stereotype annotation for Spring-managed components.
- `@Value` - Injects values from properties or environment variables.
- `@ConfigurationProperties` - Binds properties from configuration files to Java objects.
- `@Bean` - Declares a method that returns a Spring-managed bean.
- `@Conditional` - Registers beans based on specific conditions.
- `@Profile` - Enables beans only when a specific profile is active.

---

## Microservices Architecture

Microservices architecture is a software design approach where an application is composed of small, independent services that communicate over a network. Each microservice is responsible for a specific business function and can be developed, deployed, and scaled independently.

This contrasts with traditional **monolithic architectures**, where all components are tightly integrated into a single application.

---

