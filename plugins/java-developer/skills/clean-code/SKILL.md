---
name: clean-code
description: Clean code rules for writing and changing Java - scope discipline, naming, method shape, types instead of primitives and flags, error handling, immutability, modern Java features, comments, Lombok, tests, and avoiding speculative abstraction. Use whenever writing, changing or refactoring Java code.
---

# Clean Code for Java

The goal is code the next person can change safely. When the project's style differs, follow the
project.

## Scope

- Change what the task needs. Don't reformat, rename or refactor code you were not asked to touch;
  mention a cleanup worth doing instead of doing it.
- Match the surrounding code: naming, formatting, Lombok use, test style, libraries.

## Names

- Name by intent, in domain words: `overdueInvoices`, not `list`, `data`, `result` or `tmp`.
  Commands are verbs (`cancel`), queries are nouns or `is`/`has` (`total`, `isExpired`).
- No type in the name (`customerList`, `strName`). No `Manager`, `Helper`, `Util`, `Processor`,
  `Data` or `Info`: find the real responsibility and name it.
- No `Impl` suffix: name the implementation by what makes it different (`JpaOrderRepository`).
- Booleans read as questions (`isActive`, `hasExpired`); avoid negatives (`isNotValid`).
- One word per concept across the codebase: if it says `find`, don't add `fetch` and `retrieve`.

## Methods

- One job per method, at one level of detail, and the name says the job. Split by responsibility,
  not by line count: a 30-line method that reads top to bottom beats five 6-line hops.
- Guard clauses and early returns instead of nested `if`s; at most two levels of nesting.
- Three or four parameters at most. More means a missing record (a command or criteria object) or
  a missing value object.
- No boolean flag parameters (`send(message, true)`): write two methods or take an enum.
- A method either changes state or answers a question, not both.
- Never return `null`. Return `Optional` for one maybe-absent result and an empty collection for
  none. Don't use `Optional` for fields or parameters.

## Types instead of primitives

- Value objects (records) for concepts with rules or that are easy to mix up: IDs, money, email,
  quantities, date ranges (see `domain-driven-design`).
- Enums instead of `String` or `int` constants. `switch` expressions over enums and sealed types
  without `default`, so the compiler reports a new constant that is not handled.
- `Duration`, `Instant` and `LocalDate` instead of `long` millis or date strings; `BigDecimal` for
  money. When a number must stay a number, put the unit in the name (`timeoutSeconds`).
- Named constants instead of magic numbers and strings.

## State

- Fields `final` by default. Records for data carriers. `List.copyOf` and `Map.copyOf` for
  collections you store from a caller or hand out.
- No mutable state in singletons (Spring beans) and no mutable `static` state.
- Declare variables where they are used; `var` when the type is obvious from the right-hand side.

## Errors

- Validate at the boundary (compact constructors, Bean Validation in adapters), then trust the
  values inside.
- Throw specific exceptions with context (`OrderNotFoundException(orderId)`), and keep the cause
  when wrapping (`new PaymentFailedException(orderId, e)`).
- Catch only what you can handle. No catch-log-rethrow, no catch-and-return-null, no empty `catch`,
  no `catch (Exception e)` except at a top-level boundary that reports the error.
- On `InterruptedException`, restore the flag (`Thread.currentThread().interrupt()`) or propagate it.
- try-with-resources for everything `AutoCloseable`, including `Files.lines` and JDBC streams.
- Unchecked exceptions for programming errors and broken business rules.

## Modern Java (what the project's Java version supports)

- Records (16) for DTOs, commands, events and value objects. Copy mutable components in the
  compact constructor (`items = List.copyOf(items)`).
- Sealed interfaces with pattern-matching `switch` (21) for a closed set of variants, instead of
  `instanceof` chains or flags: `sealed interface PaymentResult permits Paid, Declined, Pending`.
- Switch expressions (14), `instanceof` patterns (16), text blocks (15) for SQL and JSON,
  `Stream.toList()` (16), `getFirst()` and `getLast()` (21).
- Streams for transformations that read as a pipeline. A loop when you need an early exit, checked
  exceptions or several results at once. No side effects in `map`, `filter` or `peek`.

## Simplicity

- No speculative generality: no interface with a single implementation unless it is a port or the
  project requires it, no factory with one product, no configuration nobody sets, no framework for
  one use.
- Duplicated code that encodes the same rule is extracted now, because both copies must change
  together. Code that only looks alike can stay duplicated.
- Delete dead and commented-out code; Git keeps the history.
- Use the JDK and the libraries already in the build before writing a helper or adding a
  dependency.

## Comments

- Code says what; comments say why: a business reason, a constraint, a decision that is not
  obvious, a link to a ticket or spec. No comments that narrate the next line or log changes.
- Javadoc for public APIs of modules and libraries and for non-obvious domain rules; none on
  obvious getters, DTOs or simple controllers.
- A TODO names a ticket: `// TODO PROJ-123: remove once all clients send currency`.

## Lombok (if the project uses it)

- Fine: `@RequiredArgsConstructor`, `@Getter`, `@Slf4j`, `@Builder` for DTOs and test data.
- Avoid on domain and JPA classes: `@Data`, `@Setter`, `@EqualsAndHashCode` (breaks entity
  identity), `@ToString` (loads lazy associations, recurses, prints secrets). Prefer records to
  `@Value`.

## Tests

- Test behaviour through the public API, not private methods or the order of internal calls. A
  refactoring that keeps the behaviour must not break the test.
- Name the behaviour (`rejectsConfirmationOfEmptyOrder`); arrange, act, assert; one behaviour per
  test.
- Build test data with factory methods or builders that have defaults
  (`anOrder().withLines(2).build()`), so only the values that matter are visible.
- Don't mock value objects, domain objects or anything you can construct. Fake or mock at the ports.
- Readable assertions (AssertJ). An injected `Clock` for time. Awaitility instead of
  `Thread.sleep`.
- A bug fix comes with a test that failed before the fix.
