# java-developer

Guidelines and review skills for Java services: domain-driven design, hexagonal architecture, clean
code, code review and security review. Everything works on the local checkout and nothing here
commits or posts anywhere.

## Installation

```
/plugin install java-developer@wjc-plugins
```

The guidelines are plain Java, with Spring and JPA notes that apply only where a project uses them,
so a user-scope install is fine. Each guideline also says to follow the project where its own
conventions differ.

## Skills (5)

**Guidelines (Claude loads one when the task matches its description):**

| Skill | Claude loads it when | Covers |
|---|---|---|
| `clean-code` | writing, changing or refactoring Java code | scope discipline, naming, method shape, types instead of primitives and flags, errors, immutability, modern Java, comments, Lombok, tests, no speculative abstraction |
| `domain-driven-design` | creating or changing domain classes, adding a business rule, deciding where a rule or state belongs | aggregates and invariants, entities, value objects, domain events, repositories, domain services, bounded contexts, two JPA mapping styles |
| `hexagonal-architecture` | adding a feature, endpoint, listener, job, persistence or integration, or deciding which package a class belongs in | dependency rule, package layout, use cases and ports, adapters, mapping, transactions, tests per layer, ArchUnit rules |

Loading a guideline is Claude's choice, made from the description. To be sure one is used, type it
(`/java-developer:domain-driven-design`) or add a line to the project's CLAUDE.md, for example
"Load `java-developer:domain-driven-design` before changing domain code."

**Reviews (type them, or ask Claude for a review):**

| Command | Reviews | Output |
|---|---|---|
| `/java-code-review [scope] [intent]` | bugs, data integrity and concurrency, DDD and hexagonal boundaries, missing tests, performance, simplicity | numbered findings (Must fix, Should fix, Nits), each with a concrete failure case and a fix; `Verdict:` and `Not checked:` |
| `/java-security-review [scope \| service]` | attack surface, untrusted input to dangerous sinks, authentication, authorization and ownership, Spring Security and Actuator configuration, secrets, crypto, data exposure | numbered findings with severity, confidence, attack path, fix and CWE |

Scope is `uncommitted`, `branch`, a commit or range, or paths. With nothing named, a review takes the
uncommitted changes, or the branch against the default branch when the tree is clean.
`java-security-review` also takes `service` for the whole codebase.

Both reviews run in a separate context (`context: fork`), so the files they read don't fill the
main conversation, and they look at the code without the reasoning that produced it. They change
no code and answer in chat; reply with "fix 1 and 3" to act on findings. When the code uses DDD
or hexagonal architecture, `java-code-review` reads the guideline skills of this plugin and checks
the change against them.

The short names work as long as no other command has the same name; the full form is
`/java-developer:java-code-review`. They are named so they don't clash with the built-in
`/code-review` and `/security-review`.
