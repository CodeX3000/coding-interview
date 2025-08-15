# Authentication vs Authorization in Spring Boot

## **1. Overview**
Authentication and Authorization are two fundamental concepts in **Spring Security** that govern access control in applications.

- **Authentication**: The process of verifying a user's identity (Who are you?).
- **Authorization**: The process of granting or restricting user permissions (What can you access?).

Spring Boot provides built-in support for authentication and authorization through **Spring Security**.

---

## **2. Authentication in Spring Boot**
Authentication is the first step in the security process, ensuring that a user is who they claim to be. 

### **A. Authentication Process**
1. The user provides **credentials** (username/password, API key, JWT token, OAuth, etc.).
2. The application verifies these credentials against **a database, LDAP, or external identity provider**.
3. If successful, an **authentication token/session** is created.
4. The user is allowed to proceed.

### **B. Implementing Authentication in Spring Boot**

#### **i. Using Spring Security with In-Memory Authentication**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .anyRequest().authenticated()
            .and()
            .formLogin()
            .and()
            .httpBasic();
        return http.build();
    }

    @Bean
    public UserDetailsService userDetailsService() {
        UserDetails user = User.withDefaultPasswordEncoder()
            .username("admin")
            .password("password")
            .roles("USER")
            .build();
        return new InMemoryUserDetailsManager(user);
    }
}
```

#### **ii. Using Database Authentication (JPA & Spring Security)**
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String username;
    private String password;
    private String role;
}
```
```java
@Service
public class CustomUserDetailsService implements UserDetailsService {
    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        return new User(user.getUsername(), user.getPassword(), 
                Collections.singletonList(new SimpleGrantedAuthority(user.getRole())));
    }
}
```

---

## **3. Authorization in Spring Boot**
Authorization determines what resources a user can access after authentication.

### **A. Role-Based Authorization**
Spring Security allows restricting access based on user roles.

#### **i. Restricting Access with `@PreAuthorize`**
```java
@RestController
@RequestMapping("/admin")
public class AdminController {
    @GetMapping
    @PreAuthorize("hasRole('ADMIN')")
    public String adminAccess() {
        return "Admin Content";
    }
}
```

#### **ii. Restricting Access at the Configuration Level**
```java
http
    .authorizeRequests()
    .antMatchers("/admin/**").hasRole("ADMIN")
    .antMatchers("/user/**").hasAnyRole("USER", "ADMIN")
    .anyRequest().authenticated();
```

### **B. Method-Level Authorization with `@Secured`**
```java
@Secured("ROLE_ADMIN")
public void secureMethod() {
    System.out.println("Only admin can access this");
}
```

### **C. Using JWT for Secure Authorization**
- JWT (JSON Web Token) allows stateless authentication and authorization.
- Each request includes a JWT token to verify the user’s identity.

#### **i. Generating JWT Token**
```java
String token = Jwts.builder()
    .setSubject(username)
    .claim("roles", userRoles)
    .setIssuedAt(new Date())
    .setExpiration(new Date(System.currentTimeMillis() + 1000 * 60 * 60))
    .signWith(SignatureAlgorithm.HS512, SECRET_KEY)
    .compact();
```

#### **ii. Validating JWT Token in Requests**
```java
public boolean validateToken(String token) {
    try {
        Jwts.parser().setSigningKey(SECRET_KEY).parseClaimsJws(token);
        return true;
    } catch (Exception e) {
        return false;
    }
}
```

---

## **4. Key Differences Between Authentication and Authorization**
| Feature | Authentication | Authorization |
|---------|---------------|--------------|
| **Purpose** | Verifies user identity | Determines access level |
| **When It Occurs** | Before granting access | After authentication |
| **What It Controls** | Login success/failure | Page/resource access |
| **Implementation** | Login mechanisms (DB, OAuth, LDAP) | Role-based or policy-based permissions |
| **Spring Security Support** | `UserDetailsService`, OAuth, JWT | `@PreAuthorize`, `@Secured`, ACLs |

---

## **5. Conclusion**
- **Authentication** ensures that a user is valid before accessing an application.
- **Authorization** controls what the authenticated user can access.
- Spring Boot and Spring Security provide flexible tools for implementing both.

Would you like more details on **OAuth2, JWT, or Spring Security best practices**? 🚀
