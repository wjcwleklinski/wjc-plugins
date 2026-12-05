---
name: hexagonal-architecture
description: Hexagonal (ports and adapters) architecture for Java services - the dependency rule, package layout, use cases and ports, inbound and outbound adapters, mapping between models, transactions, tests per layer, and ArchUnit rules that enforce the boundaries. Use when adding a feature, endpoint, message listener, scheduled job, persistence or an external integration, or when deciding which package a class belongs in.
---

# Hexagonal Architecture (Ports and Adapters)

The rules are about which code may depend on which, not about folder names. Use the project's own
layout and names when it has them (`infrastructure` for `adapter`, `usecase` for `application`).

## The dependency rule

- Dependencies point inward: adapters → application → domain. The domain depends on the JDK and
  nothing from the outside world. The application depends on the domain.
- The inner layers declare interfaces (ports); the outer layers implement them. The core never
  imports an adapter class, a web, persistence or messaging type, or a DTO of an external system.
- Spring in the core: the domain stays free of Spring and JPA (unless the project chose an annotated
  domain, see `domain-driven-design`). `@Service` and `@Transactional` on application services are
  a common, acceptable exception. Follow what the project does.

## Layout of one bounded context

```
com.example.ordering
├── domain/                  aggregates, value objects, domain events, domain services,
│                            repository interfaces
├── application/
│   ├── port/in/             use case interfaces, commands and queries (records), if the project uses them
│   ├── port/out/            what the core needs from outside: payment, notifications, other services
│   └── service/             use case implementations (application services)
└── adapter/
    ├── in/web/              REST controllers, request and response DTOs, their mapping
    ├── in/messaging/        message listeners
    ├── out/persistence/     JPA entities, Spring Data repositories, repository implementations
    └── out/<system>/        clients of other services, message publishers
```

Package by bounded context first, then by layer. Never one global `controller`, `service` and
`repository` package shared by all contexts.

## Inbound side (driving adapters)

- **Use case** = one application service method: load the aggregate through a port, call domain
  methods, save, publish the recorded events. No business rules here: an `if` on domain state
  belongs in the domain.
- **Inbound port interfaces are optional.** With one implementation, a controller may call the
  application service class directly. Use interfaces when the project does, or when the use case
  is a published API of a module.
- **Commands and queries** are records that validate themselves in the compact constructor. They
  carry domain types or simple values, never web DTOs or JPA entities.
- **Controller:** HTTP to command, call the use case, result to HTTP. Format validation (`@Valid`)
  and status codes live here; domain and application exceptions are mapped to HTTP in one
  `@RestControllerAdvice`.
- **Listener:** deserialize, map to a command, call the use case. Handle redelivery (deduplicate by
  message ID or make the operation idempotent) and never swallow exceptions: let the retry and
  dead-letter handling see them.

## Outbound side (driven adapters)

- An **outbound port** is owned by the core and named for what the core needs, in domain language:
  `PaymentGateway.charge(OrderId, Money)`, not `StripeClient` or `RestPaymentService`. It takes and
  returns domain types.
- Its **adapter** alone knows HTTP, SQL, brokers, vendor SDKs, timeouts and retries. It translates
  their errors into the port's own results or exceptions (`PaymentDeclined`); the core never sees
  `HttpClientErrorException` or `DataIntegrityViolationException`.
- Persistence: JPA entities and Spring Data interfaces stay inside the persistence adapter
  (package-private where possible); the adapter implements the domain's repository interface.
- Adapters don't call each other. A controller never calls a repository or an HTTP client
  directly; everything goes through the core.

## Mapping

- Each boundary has its own model: web DTO ↔ command or domain object ↔ JPA entity or message
  payload. Don't reuse a JPA entity or a web DTO across layers to save mapping code; that couples
  the API and the database schema to the domain.
- Mapping lives in the adapter that owns the outer model. Hand-written mappers are fine; use
  MapStruct if the project already does. Mapping into the domain goes through constructors or
  factories, so the invariants run.
- Read side: a list or a screen may skip the domain. A query port returns read-model records
  projected straight from the database; don't load aggregates to build lists.

## Transactions and side effects

- `@Transactional` on use case methods, not on controllers, adapters or the domain.
- No remote calls inside a database transaction where avoidable. Messages to other services go out
  after the commit (transactional outbox, or `@TransactionalEventListener(phase = AFTER_COMMIT)`).

## Wiring and configuration

- If the core has no Spring annotations, create its beans in a `@Configuration` class in the
  adapter or a `config` package.
- Configuration properties are bound in adapters or config (`@ConfigurationProperties`) and passed
  to the core as plain values. The core never reads `Environment`.

## Tests per layer

- **Domain:** plain unit tests: no Spring, no mocks of domain objects.
- **Application services:** unit tests with in-memory fakes of the outbound ports (fakes over
  mocks for repositories).
- **Adapters:** tests against the real technology: `@WebMvcTest` for controllers, `@DataJpaTest`
  with Testcontainers for persistence, WireMock for HTTP clients.
- A few end-to-end tests over the main flows.

## Enforcing the boundaries

If the project has ArchUnit (or agrees to add it as a test dependency), write the dependency rule
down as a test:

```java
@AnalyzeClasses(packages = "com.example.ordering", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureTest {

    @ArchTest
    static final ArchRule domainIsIndependent = noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAnyPackage(
                    "..application..", "..adapter..",
                    "org.springframework..", "jakarta.persistence.."); // drop these two for an annotated domain

    @ArchTest
    static final ArchRule applicationDoesNotKnowAdapters = noClasses().that().resideInAPackage("..application..")
            .should().dependOnClassesThat().resideInAPackage("..adapter..");

    @ArchTest
    static final ArchRule adaptersAreIndependent = slices().matching("..adapter.*.(*)..")
            .should().notDependOnEachOther();
}
```

## Smells

- A controller or listener calling a repository or an HTTP client directly.
- An application service full of `if`s on domain state.
- A JPA entity returned from a controller or passed into the domain.
- A port named after a technology, or returning `ResponseEntity`, `Page<SomeEntity>` or a vendor
  type.
- Adapter exceptions caught in the core.
- One "shared DTO" module used by the web layer, persistence and messaging alike.
- A use case calling another use case's service: extract a domain service, or let one use case
  orchestrate.
