---
name: general-guidelines
description: General Java and Spring Boot coding guidelines. Load when working with any *.java file.
user-invocable: false
paths:
  - "**/*.java"
---

# Java and Spring Boot Coding Guidelines

Where the project already follows a different convention, follow the project.

## General Coding Standards
- Use constructor injection with final fields (`@RequiredArgsConstructor` when the project uses Lombok); no field injection
- Define DTOs as immutable `record` types
- Use Bean Validation annotations (e.g., `@NotBlank`, `@Size`) instead of manual validation
- Create custom exceptions extending `RuntimeException` for business rule violations
- Log through SLF4J (`@Slf4j` with Lombok); never log secrets or personal data
- Return `Optional` for a result that may be absent; don't use it for fields or parameters, and don't return `null`
- Use streams and lambdas where they read better than a loop, not everywhere
- Use configuration properties (`@ConfigurationProperties`) instead of hardcoded values

## Database & JPA
- Define repositories as interfaces extending `JpaRepository`
- Never expose JPA entities in API responses; map them to DTOs
- Put `@Transactional` on the service layer, with `readOnly = true` for read-only methods
- Keep transactions short: no remote calls or slow work inside them
- Delegate filtering, sorting and aggregation to the database instead of loading data to process it in memory
- Paginate every query that can return many rows
- Avoid N+1 queries: load what a use case needs with fetch joins, entity graphs or projections
- Use `JpaSpecificationExecutor` for dynamic filters, and `@Query` or projections for complex reads
- Add `@Version` for optimistic locking on entities that are updated concurrently

## Domain Model
- Keep business rules in the domain objects; services orchestrate, controllers translate HTTP
- Reference other aggregates by ID, not by JPA relationships
- No public setters on aggregates: state changes go through methods that check the rules

## REST
- Keep controllers thin and delegate to services
- Validate request bodies with `@Valid`
- Return `ResponseEntity<T>` with the right status code

## Documentation
- Add Javadoc only to classes and methods that are not self-explanatory
- Keep it short; explain business context and why, not how
- Use `{@link}` for cross-references
