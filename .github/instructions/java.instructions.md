---
applyTo: "**/*.java"
---

## Code Style and Conventions
- Follow Java naming conventions (camelCase for methods/variables, PascalCase for classes)
- Use meaningful and descriptive names for classes, methods, and variables
- Keep methods focused and single-purpose (Single Responsibility Principle)
- Prefer composition over inheritance; use interfaces to define contracts

## Java Version Best Practices
- Target the latest LTS version (verify at https://adoptium.net/temurin/releases/ before starting a new project); use preview features only when explicitly requested
- Use `var` for local variable type inference when it improves readability
- Use records for immutable data carriers, sealed classes for controlled inheritance, and pattern matching for `instanceof` and `switch`
- Use text blocks for multi-line strings; prefer switch expressions over switch statements
- Use virtual threads for I/O-bound concurrency instead of reactive frameworks where appropriate
- Use Streams API for collection operations; prefer `.toList()` over `Collectors.toList()`
- Use `Optional` to handle potentially null return values; avoid `Optional` in fields or parameters
- Use try-with-resources for all `AutoCloseable` resources

## Testing
- Write unit tests using JUnit 5 (JUnit Jupiter) with the AAA pattern (Arrange, Act, Assert)
- Use Mockito for mocking dependencies
- Use meaningful test method names that describe the scenario (e.g., `shouldReturnEmptyWhenUserNotFound`)
- Aim for high coverage of business logic; use parameterized tests to avoid duplication

## Build and Dependency Management
- Use Maven or Gradle for dependency management; specify versions explicitly
- Use Maven `<dependencyManagement>` or Gradle version catalogs in multi-module projects
- Keep dependencies up to date and prefer BOM imports for version alignment

## Error Handling
- Use specific exception types; avoid catching `Exception` or `Throwable` unless re-throwing
- Provide meaningful error messages; log exceptions with appropriate context using SLF4J
- Use custom checked or unchecked exceptions for domain/business logic errors

## Security
- Never hardcode sensitive information (passwords, API keys); use environment variables or secrets managers
- Use parameterized queries or ORMs to prevent SQL injection
- Validate and sanitize all user inputs; use established libraries (e.g., OWASP Java Encoder)
- Keep dependencies updated to patch known vulnerabilities

## Performance
- Avoid unnecessary object creation inside loops
- Choose appropriate collection types (`ArrayList` vs `LinkedList`, `HashMap` vs `TreeMap`)
- Use `StringBuilder` for string concatenation in loops; prefer streams for readability on collections
- Profile before optimizing; prefer proven standard-library solutions over custom implementations

## Documentation
- Write Javadoc for all public APIs; document parameters, return values, and thrown exceptions
- Document complex algorithms or non-obvious business logic; keep comments synchronized with code
- Explain the "why", not just the "what"

## Build Tool Integration

### Maven
- Follow the standard Maven project layout (`src/main/java`, `src/test/java`)
- Use `<properties>` for version management; use Maven profiles for environment-specific builds

### Gradle
- Prefer the Kotlin DSL (`build.gradle.kts`) for better IDE support and type safety
- Use `buildSrc` or convention plugins for shared build logic in multi-module projects
