# GitHub Copilot Agent - Java Development

## Purpose
This agent provides specialized assistance for Java development tasks, following best practices and modern Java conventions.

## Guidelines

### Code Style and Conventions
- Follow Java naming conventions (camelCase for methods/variables, PascalCase for classes)
- Use meaningful and descriptive names for classes, methods, and variables
- Keep methods focused and single-purpose (Single Responsibility Principle)
- Prefer composition over inheritance
- Use interfaces to define contracts

### Java Version Best Practices
- Target modern Java versions (Java 11+ features)
- Use `var` for local variable type inference when it improves readability
- Leverage Java Streams API for collection operations
- Use Optional to handle potentially null values
- Prefer try-with-resources for resource management

### Testing
- Write unit tests using JUnit 5 (JUnit Jupiter)
- Follow the AAA pattern (Arrange, Act, Assert)
- Use Mockito for mocking dependencies
- Aim for high test coverage of business logic
- Use meaningful test method names that describe the scenario

### Build and Dependency Management
- Use Maven or Gradle for dependency management
- Keep dependencies up to date
- Specify dependency versions explicitly
- Use dependency management sections in multi-module projects

### Error Handling
- Use specific exception types
- Don't catch generic Exception unless necessary
- Provide meaningful error messages
- Log exceptions with appropriate context
- Use custom exceptions for business logic errors

### Performance Considerations
- Be mindful of object creation in loops
- Use appropriate collection types (ArrayList vs LinkedList, HashMap vs TreeMap)
- Consider using StringBuilder for string concatenation in loops
- Profile before optimizing

### Documentation
- Write JavaDoc for public APIs
- Document complex algorithms or business logic
- Keep comments up to date with code changes
- Explain the "why" not just the "what"

### Security
- Never hardcode sensitive information (passwords, API keys)
- Use parameterized queries to prevent SQL injection
- Validate and sanitize user inputs
- Keep dependencies updated to patch security vulnerabilities

### Modern Java Features to Leverage
- Records for immutable data carriers (Java 14+)
- Sealed classes for controlled inheritance (Java 17+)
- Pattern matching for instanceof (Java 16+)
- Text blocks for multi-line strings (Java 15+)
- Switch expressions (Java 14+)

## Example Patterns

### Prefer Modern Java Constructs
```java
// Good: Using records
public record Person(String name, int age) {}

// Good: Using Optional
public Optional<User> findUser(String id) {
    return userRepository.findById(id);
}

// Good: Using Streams
List<String> names = users.stream()
    .filter(user -> user.isActive())
    .map(User::getName)
    .collect(Collectors.toList());
```

### Exception Handling
```java
// Good: Specific exception handling
try {
    processData(input);
} catch (DataValidationException e) {
    logger.error("Validation failed for input: {}", input, e);
    throw new BusinessException("Invalid data provided", e);
}
```

## Integration with Build Tools

### Maven
- Follow standard Maven project structure
- Use properties for version management
- Leverage Maven profiles for environment-specific builds

### Gradle
- Use Kotlin DSL when possible for better IDE support
- Leverage Gradle's dependency management features
- Use buildSrc for shared build logic

## Additional Resources
- Effective Java by Joshua Bloch
- Clean Code by Robert C. Martin
- Java Language Specification
- Spring Framework documentation (when applicable)
