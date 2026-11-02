# backend-developer

Guidelines, review skills and agents for Java/Spring Boot backend services (Spring Web, Spring Data
JPA, PostgreSQL, Flyway; messaging where a service uses it). Everything works on the local checkout.

## Installation

```
/plugin install backend-developer@wjc-plugins
```

The coding guidelines load for every matching `*.java` file and assume Spring Boot. In a plain Java
project they add noise, so install the plugin per project (`claude plugin install
backend-developer@wjc-plugins --scope project`) rather than for every session.

Plugin skills can also be invoked with the plugin prefix, e.g. `/backend-developer:quick-review`. The short form (`/quick-review`) works as long as no other command uses the same name.

## Skills (10)

**Coding guidelines (auto-loaded when working with matching files, via `paths`):**
- `general-guidelines` (`*.java`) - Java/Spring Boot coding standards
- `aggregate-guidelines` (`*Aggregate.java`, `*Entity.java`) - DDD aggregate and JPA entity modelling
- `rest-api-guidelines` (`*Controller.java`, `*Api.java`) - thin controllers, status codes, ETags, paging and sorting
- `exception-handling` (`*Exception.java`, `*ExceptionHandler.java`, `*ControllerAdvice.java`) - domain exceptions and `ProblemDetail` responses
- `jpa-repository-specification` (`*Repository.java`, `*Specification.java`) - repositories, queries and the Specification pattern

**Javadoc (slash command or auto-invoked when javadoc generation is requested):**
- `javadoc-guidelines` - Javadoc writing guidelines (`/javadoc-guidelines`)

**Database migrations (slash command or auto-invoked on migration work):**
- `create-migration` - Scaffold an idempotent, backward-compatible Flyway migration with expand-and-contract for renames and drops (`/create-migration <description>`)

**Review and maintenance (slash command only, adapted from [ponytail](https://github.com/DietrichGebert/ponytail)):**

| Command | Use it for | Output |
|---|---|---|
| `/quick-review [uncommitted \| branch \| <sha> \| <files>]` | A quick check before committing, or a small change | Numbered four-part findings (Must / Should / Nice), `Verdict:`, `Not checked:` |
| `/service-audit [module \| path]` | Taking over or health-checking a service: maps endpoints, listeners, jobs and migrations first | Up to 20 ranked findings, what to fix first, which parts were not read |
| `/debt-ledger [path \| marker]` | Listing `shortcut:`, TODO, FIXME and HACK markers | One row per marker, flagged `no-trigger` when it names no limit, trigger or ticket |

They run only when you type them (`disable-model-invocation`) and change no code. For a deeper
multi-agent review of a branch, use the built-in `/code-review`.

## Agents (4)

- `code-review-backend` - Structured code review against a Spring Boot checklist
- `debug-backend` - Systematic bug identification and resolution
- `security-review-backend` - OWASP-based security review with severity classification
- `test-runner` - Sonnet agent at low effort that compiles a Maven or Gradle project and runs only the named tests

The three review agents read the repository's README, AGENTS.md or CLAUDE.md first when it has one;
the project's own rules win over their checklists. They work on the local checkout and never switch
branches.

`test-runner` picks `./mvnw`, `mvn`, `./gradlew` or `gradle`, selects tests with `-Dtest` or
`--tests`, never runs the full suite unless told to, and reads the results from
`target/surefire-reports` or `build/test-results`. It runs offline and redirects `java.io.tmpdir`
because the sandbox blocks `/tmp`. Testcontainers tests, and builds that must download dependencies,
come back as `NEEDS_USER_RUN` with the exact command to run yourself.
