# Spring Boot 2.x vs Spring Boot 3.x — Complete Migration Guide

> A comprehensive reference covering every major breaking change, removed API, and new feature introduced in Spring Boot 3.x compared to Spring Boot 2.x.

---

## Table of Contents

1. [Java Baseline Requirement](#1-java-baseline-requirement)
2. [Jakarta EE — The Biggest Migration Pain](#2-jakarta-ee--the-biggest-migration-pain)
3. [Spring Security 6 — WebSecurityConfigurerAdapter Removed](#3-spring-security-6--websecurityconfigureradapter-removed)
4. [Spring Batch 5 — EnableBatchProcessing Removed](#4-spring-batch-5--enablebatchprocessing-removed)
5. [Observability — Sleuth Removed, Micrometer Tracing Added](#5-observability--sleuth-removed-micrometer-tracing-added)
6. [GraalVM Native Image — First-Class Support](#6-graalvm-native-image--first-class-support)
7. [HTTP Interface Clients — Declarative REST](#7-http-interface-clients--declarative-rest)
8. [Problem Details — RFC 7807 Built-In](#8-problem-details--rfc-7807-built-in)
9. [Auto-Configuration Registration](#9-auto-configuration-registration)
10. [Other Notable Changes](#10-other-notable-changes)
11. [Hibernate 6 Changes](#11-hibernate-6-changes)
12. [Migration Difficulty Summary](#12-migration-difficulty-summary)
13. [Quick Migration Checklist](#13-quick-migration-checklist)

---

## 1. Java Baseline Requirement

| | Spring Boot 2.x | Spring Boot 3.x |
|---|---|---|
| **Minimum Java** | Java 8 | **Java 17** (hard requirement) |
| **Recommended** | Java 11 / 17 | **Java 21** (LTS) |
| **Spring Framework** | 5.x | **6.x** |
| **Jakarta EE** | 8 (javax.*) | **10 (jakarta.*)** |

> **This is a hard requirement.** Spring Boot 3.x will not compile or run on Java 8 or Java 11.

### Why Java 17?

Spring Boot 3 leverages Java 17 language features throughout:

- **Sealed classes** for exhaustive type hierarchies
- **Records** for immutable DTOs and configuration properties
- **Pattern matching** (`instanceof` without cast)
- **Text blocks** for multi-line strings

```java
// Example: Records used for immutable @ConfigurationProperties (Boot 3.x)
@ConfigurationProperties(prefix = "app")
public record AppProperties(String name, String version, boolean debugMode) {}
```

---

## 2. Jakarta EE — The Biggest Migration Pain

Spring Boot 3 moved from **Java EE (javax.\*)** to **Jakarta EE 10 (jakarta.\*)**.
Every single `javax` import must be renamed to `jakarta`.

### Import Changes

```java
// ── Spring Boot 2.x ──────────────────────────────────────────────
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.servlet.Filter;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.validation.Valid;
import javax.validation.constraints.NotBlank;
import javax.validation.constraints.NotNull;
import javax.transaction.Transactional;
import javax.annotation.PostConstruct;

// ── Spring Boot 3.x ──────────────────────────────────────────────
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import jakarta.servlet.Filter;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.transaction.Transactional;
import jakarta.annotation.PostConstruct;
```

### Affected Areas

| Area | Affected Classes |
|---|---|
| JPA / Hibernate | `@Entity`, `@Table`, `@Column`, `@OneToMany`, etc. |
| Servlet API | `HttpServletRequest`, `HttpServletResponse`, `Filter`, `Servlet` |
| Bean Validation | `@NotNull`, `@NotBlank`, `@Size`, `@Email`, `@Valid` |
| Transactions | `@Transactional` (javax.transaction) |
| Annotations | `@PostConstruct`, `@PreDestroy` |

### Migration Strategy

**Automated approach** (recommended for large codebases):

```bash
# Using OpenRewrite — runs the full javax→jakarta migration automatically
./mvnw rewrite:run \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-migrate-java:LATEST \
  -Drewrite.activeRecipes=org.openrewrite.java.migrate.jakarta.JavaxMigrationToJakarta
```

**Manual approach** — global find and replace in your IDE:
```
Find:    import javax.
Replace: import jakarta.
```

> ⚠️ **Watch out for `javax.sql.*`** — JDBC classes like `javax.sql.DataSource` do **NOT** change. Only the EE namespace changes.

---

## 3. Spring Security 6 — WebSecurityConfigurerAdapter Removed

`WebSecurityConfigurerAdapter` was deprecated in Spring Security 5.7 and **fully removed** in Spring Security 6 (Spring Boot 3.x).

### The Old Way (Boot 2.x)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()                    // ← deprecated method
                .antMatchers("/public/**").permitAll() // ← antMatchers gone
                .antMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
                .and()
            .formLogin()
                .loginPage("/login").permitAll()
                .and()
            .logout().permitAll();
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userDetailsService)
            .passwordEncoder(passwordEncoder());
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### The New Way (Boot 3.x)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity           // ← replaces @EnableGlobalMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth       // ← authorizeHttpRequests
                .requestMatchers("/public/**").permitAll()  // ← requestMatchers
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login").permitAll()
            )
            .logout(logout -> logout.permitAll());
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

### Key API Changes

| Spring Boot 2.x | Spring Boot 3.x |
|---|---|
| `extends WebSecurityConfigurerAdapter` | `@Bean SecurityFilterChain` |
| `.authorizeRequests()` | `.authorizeHttpRequests()` |
| `.antMatchers("/path")` | `.requestMatchers("/path")` |
| `@EnableGlobalMethodSecurity(prePostEnabled=true)` | `@EnableMethodSecurity` |
| `WebSecurityCustomizer` (via override) | `@Bean WebSecurityCustomizer` |

---

## 4. Spring Batch 5 — EnableBatchProcessing Removed

Spring Boot 3 ships with **Spring Batch 5**, which removed auto-configuration via `@EnableBatchProcessing` and the factory-pattern builders.

### The Old Way (Boot 2.x)

```java
@Configuration
@EnableBatchProcessing          // ← triggers auto-config; REMOVED in Batch 5
public class BatchConfig {

    @Autowired
    private JobBuilderFactory jobBuilderFactory;    // ← factory injected by @EnableBatchProcessing

    @Autowired
    private StepBuilderFactory stepBuilderFactory;  // ← same

    @Bean
    public Job myJob() {
        return jobBuilderFactory.get("myJob")       // ← factory.get() pattern
            .start(myStep())
            .build();
    }

    @Bean
    public Step myStep() {
        return stepBuilderFactory.get("myStep")
            .<String, String>chunk(10)
            .reader(reader())
            .processor(processor())
            .writer(writer())
            .build();
    }
}
```

### The New Way (Boot 3.x)

```java
@Configuration
@RequiredArgsConstructor
// No @EnableBatchProcessing — Boot auto-configures everything
public class BatchConfig {

    private final JobRepository jobRepository;              // ← inject directly
    private final PlatformTransactionManager transactionManager;

    @Bean
    public Job myJob() {
        return new JobBuilder("myJob", jobRepository)       // ← pass repo to builder
            .start(myStep())
            .build();
    }

    @Bean
    public Step myStep() {
        return new StepBuilder("myStep", jobRepository)     // ← pass repo to builder
            .<String, String>chunk(10, transactionManager)  // ← tx manager required
            .reader(reader())
            .processor(processor())
            .writer(writer())
            .build();
    }
}
```

### Key API Changes

| Spring Boot 2.x | Spring Boot 3.x |
|---|---|
| `@EnableBatchProcessing` | Removed — auto-configured by Boot |
| `JobBuilderFactory.get("name")` | `new JobBuilder("name", jobRepository)` |
| `StepBuilderFactory.get("name")` | `new StepBuilder("name", jobRepository)` |
| `.chunk(10)` | `.chunk(10, transactionManager)` |
| `JobParameters` (Long, String, Date, Double) | Added `LocalDate`, `LocalTime`, `LocalDateTime` |

### Batch Schema Initialisation

```yaml
# Spring Boot 2.x default
spring:
  batch:
    initialize-schema: always   # ← auto creates batch tables

# Spring Boot 3.x — property renamed
spring:
  batch:
    jdbc:
      initialize-schema: never  # ← use Flyway/Liquibase to manage schema
    job:
      enabled: false            # ← don't run jobs on startup automatically
```

---

## 5. Observability — Sleuth Removed, Micrometer Tracing Added

**Spring Cloud Sleuth is discontinued.** Its functionality was donated to Micrometer and rebuilt as **Micrometer Tracing**.

### Dependencies

```xml
<!-- Spring Boot 2.x — via Spring Cloud -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-sleuth-zipkin</artifactId>
</dependency>

<!-- Spring Boot 3.x — via Micrometer -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-zipkin</artifactId>
</dependency>
<!-- Or for Brave/Zipkin -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
```

### Configuration

```yaml
# Spring Boot 2.x (Sleuth)
spring:
  sleuth:
    sampler:
      probability: 1.0
  zipkin:
    base-url: http://localhost:9411

# Spring Boot 3.x (Micrometer Tracing)
management:
  tracing:
    sampling:
      probability: 1.0
  zipkin:
    tracing:
      endpoint: http://localhost:9411/api/v2/spans
```

### What Micrometer Tracing Adds

```
Unified Observability Facade
├── Metrics     → Micrometer (unchanged, was already there)
├── Tracing     → Micrometer Tracing (NEW — replaces Sleuth)
└── Logging     → Automatic trace/span ID injection into MDC
```

---

## 6. GraalVM Native Image — First-Class Support

Spring Boot 3 introduced native image compilation via **Spring AOT** (Ahead-of-Time processing). Your application compiles to a **self-contained native binary**.

### Benefits

| | JVM | Native Image |
|---|---|---|
| Startup time | ~3–8 seconds | **< 100ms** |
| Memory usage | ~256–512MB | **~50–100MB** |
| Peak throughput | Higher (JIT optimised) | Slightly lower |
| Docker image size | ~200MB+ | **~50–80MB** |

### Building a Native Image

```xml
<!-- pom.xml — add plugin -->
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
</plugin>
```

```bash
# Compile to native binary (requires GraalVM JDK)
./mvnw native:compile -Pnative

# Or build native Docker image (no GraalVM required locally)
./mvnw spring-boot:build-image -Pnative
```

### AOT Processing

```java
// Spring Boot 3 runs AOT at build time to pre-compute:
// - Bean definitions
// - Proxy classes
// - Reflection metadata
// This allows native compilation without runtime reflection scanning.
```

---

## 7. HTTP Interface Clients — Declarative REST

Spring Boot 3 introduced **built-in declarative HTTP clients** via `@HttpExchange`, eliminating the need for Spring Cloud OpenFeign for basic use cases.

### The Old Way (Boot 2.x) — Using Feign

```java
// Required spring-cloud-starter-openfeign
@FeignClient(name = "payment-service", url = "${payment.service.url}")
public interface PaymentClient {

    @GetMapping("/payments/{id}")
    Payment getPayment(@PathVariable String id);

    @PostMapping("/payments")
    Payment createPayment(@RequestBody PaymentRequest request);
}
```

### The New Way (Boot 3.x) — Built-In

```java
// No extra dependency needed
@HttpExchange("https://api.example.com")
public interface PaymentClient {

    @GetExchange("/payments/{id}")
    Payment getPayment(@PathVariable String id);

    @PostExchange("/payments")
    Payment createPayment(@RequestBody PaymentRequest request);

    @DeleteExchange("/payments/{id}")
    void cancelPayment(@PathVariable String id);
}

// Register as a bean
@Bean
public PaymentClient paymentClient(WebClient.Builder builder) {
    WebClient webClient = builder
        .baseUrl("https://api.example.com")
        .build();

    return HttpServiceProxyFactory
        .builderFor(WebClientAdapter.create(webClient))
        .build()
        .createClient(PaymentClient.class);
}
```

---

## 8. Problem Details — RFC 7807 Built-In

Spring Boot 3 provides **native support for RFC 7807 Problem Details** — a standard JSON error response format.

### Enable It

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true
```

### Response Format

```json
{
  "type": "https://example.com/errors/validation-failed",
  "title": "Bad Request",
  "status": 400,
  "detail": "Field 'email' must not be blank",
  "instance": "/api/users",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Custom Problem Detail

```java
// Spring Boot 3.x
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    ProblemDetail handleUserNotFound(UserNotFoundException ex) {
        ProblemDetail detail = ProblemDetail
            .forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        detail.setTitle("User Not Found");
        detail.setType(URI.create("https://api.example.com/errors/user-not-found"));
        detail.setProperty("userId", ex.getUserId());
        return detail;
    }
}
```

In Spring Boot 2.x, you had to implement this entire format manually.

---

## 9. Auto-Configuration Registration

The way custom auto-configurations are registered changed between Boot 2 and Boot 3.

```
# Spring Boot 2.x — META-INF/spring.factories
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.example.MyFirstAutoConfig,\
  com.example.MySecondAutoConfig

# Spring Boot 3.x — META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.MyFirstAutoConfig
com.example.MySecondAutoConfig
```

The new file also requires the class to be annotated with `@AutoConfiguration`:

```java
// Spring Boot 2.x
@Configuration
@ConditionalOnClass(SomeClass.class)
public class MyAutoConfig { ... }

// Spring Boot 3.x
@AutoConfiguration                    // ← new annotation
@ConditionalOnClass(SomeClass.class)
public class MyAutoConfig { ... }
```

> This only matters if you write **custom Spring Boot starters**.

---

## 10. Other Notable Changes

### URL Trailing Slash — Disabled by Default

```java
// Spring Boot 2.x — /users/ and /users both matched
@GetMapping("/users")
public List<User> getUsers() { ... }
// Both GET /users and GET /users/ would hit this

// Spring Boot 3.x — /users/ returns 404 by default
// To restore old behaviour:
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void configurePathMatch(PathMatchConfigurer configurer) {
        configurer.setUseTrailingSlashMatch(true); // deprecated but available
    }
}
```

### `@ConstructorBinding` No Longer Required

```java
// Spring Boot 2.x — required @ConstructorBinding for immutable config
@ConfigurationProperties("app")
@ConstructorBinding                         // ← required
public record AppConfig(String name, int timeout) {}

// Spring Boot 3.x — detected automatically
@ConfigurationProperties("app")
public record AppConfig(String name, int timeout) {}  // ← just works
```

### Actuator Endpoints — Off by Default

```yaml
# Spring Boot 2.x — /actuator/info showed info by default
# Spring Boot 3.x — must explicitly enable:
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  info:
    env:
      enabled: true     # ← needed to show env info
    java:
      enabled: true     # ← needed to show Java version
    os:
      enabled: true
```

### Logging Date Format

```
# Spring Boot 2.x default log format
2023-01-15 10:30:00.123  INFO 12345 --- [main] c.e.MyApp : Started

# Spring Boot 3.x default log format (ISO-8601 with milliseconds)
2023-01-15T10:30:00.123+01:00  INFO 12345 --- [main] c.e.MyApp : Started
```

---

## 11. Hibernate 6 Changes

Spring Boot 3 uses **Hibernate 6** (Boot 2 used Hibernate 5). Key differences:

### ID Generation Strategy

```java
// Spring Boot 2.x — GenerationType.AUTO used Hibernate's native strategy
@Id
@GeneratedValue(strategy = GenerationType.AUTO)
private Long id;
// ↑ On PostgreSQL this created a hibernate_sequence table

// Spring Boot 3.x / Hibernate 6 — AUTO now defaults to SEQUENCE per entity
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "user_seq")
@SequenceGenerator(name = "user_seq", sequenceName = "platform_users_seq", allocationSize = 50)
private Long id;
// ↑ Explicit is better — avoids the AUTO behaviour change surprise
```

### Import Changes

```java
// Hibernate 5 (Boot 2.x)
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

// Hibernate 6 (Boot 3.x) — same package, but some internal APIs changed
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;
// ↑ These remain the same, but SPI and dialect APIs changed significantly
```

### Dialect Auto-Detection

```yaml
# Spring Boot 2.x — sometimes needed explicit dialect
spring:
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

# Spring Boot 3.x / Hibernate 6 — auto-detected from JDBC URL
# No dialect configuration needed for standard databases
```

---

## 12. Migration Difficulty Summary

| Change | Effort | Notes |
|---|---|---|
| `javax.*` → `jakarta.*` | 🔴 **High** | Touches every entity, servlet, validator — use OpenRewrite |
| Java 17 minimum | 🔴 **High** if on Java 8/11 | 🟢 Free if already on 17+ |
| Security `WebSecurityConfigurerAdapter` removed | 🟠 **Medium** | Rewrite config class |
| Batch `@EnableBatchProcessing` + factories removed | 🟠 **Medium** | Update all job/step builders |
| Sleuth → Micrometer Tracing | 🟠 **Medium** | Swap dependencies + YAML |
| Hibernate 5 → 6 (ID generation) | 🟠 **Medium** | Audit all `@GeneratedValue` |
| Auto-configuration `spring.factories` | 🟡 **Low** | Only for custom starters |
| URL trailing slash disabled | 🟡 **Low** | One config line |
| `@ConstructorBinding` removed | 🟢 **None** | Just delete the annotation |
| Native image support | 🟢 **Additive** | Opt-in, no code change needed |
| HTTP Interface clients | 🟢 **Additive** | Replace Feign gradually |
| Problem Details | 🟢 **Additive** | One YAML line to enable |

---

## 13. Quick Migration Checklist

Use this checklist when migrating a project from Spring Boot 2.x to 3.x:

### Prerequisites
- [ ] Upgrade to **Java 17** (minimum) — Java 21 recommended
- [ ] Update Spring Boot version to `3.x.x` in `pom.xml` / `build.gradle`
- [ ] Update Spring Cloud version to `2022.0.x` or `2023.0.x`

### Code Changes
- [ ] Replace all `javax.*` imports with `jakarta.*` (use OpenRewrite or global find/replace)
- [ ] Remove `@EnableBatchProcessing` and replace `JobBuilderFactory` / `StepBuilderFactory`
- [ ] Replace `extends WebSecurityConfigurerAdapter` with `@Bean SecurityFilterChain`
- [ ] Replace `.antMatchers()` with `.requestMatchers()`
- [ ] Replace `.authorizeRequests()` with `.authorizeHttpRequests()`
- [ ] Replace `@EnableGlobalMethodSecurity` with `@EnableMethodSecurity`
- [ ] Audit all `@GeneratedValue(strategy = AUTO)` — update to explicit `SEQUENCE`

### Dependencies
- [ ] Remove `spring-cloud-starter-sleuth` and `spring-cloud-sleuth-zipkin`
- [ ] Add `micrometer-tracing-bridge-otel` (or `brave`) and appropriate exporter
- [ ] Remove `spring-cloud-starter-openfeign` if replacing with `@HttpExchange`

### Configuration (YAML / Properties)
- [ ] Rename `spring.batch.initialize-schema` → `spring.batch.jdbc.initialize-schema`
- [ ] Update Zipkin/tracing config from `spring.sleuth.*` to `management.tracing.*`
- [ ] Review Actuator exposure — endpoints are more restricted by default
- [ ] Check for URL trailing slash behaviour if your app relied on it

### Testing
- [ ] Update any `javax.*` imports in test code
- [ ] Update `MockMvc` security test configuration (uses new `requestMatchers`)
- [ ] Verify Testcontainers version is compatible with Boot 3

---

## References

- [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
- [Spring Security 6.0 Migration Guide](https://docs.spring.io/spring-security/reference/migration/index.html)
- [Spring Batch 5.0 Migration Guide](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-5.0-Migration-Guide)
- [Micrometer Tracing Documentation](https://micrometer.io/docs/tracing)
- [Spring AOT & Native Image](https://docs.spring.io/spring-boot/docs/current/reference/html/native-image.html)
- [OpenRewrite Spring Boot 3 Migration](https://docs.openrewrite.org/recipes/java/spring/boot3/springboot3bestpractices)

---

*Generated for Java developers migrating from Spring Boot 2.x to Spring Boot 3.x.*
*Java 21 · Spring Boot 3.3 · Spring Framework 6.x*
