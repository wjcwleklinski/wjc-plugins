---
name: java-code-review
description: Review a Java change for bugs, data integrity and concurrency problems, broken DDD and hexagonal boundaries, risky logic without tests, performance traps and code that should be simpler. Reads the code around the diff, backs every finding with a concrete failure case, and reports ranked findings without changing code. Use when the user asks to review Java code, a branch, a commit or uncommitted changes.
argument-hint: "[uncommitted | branch | <commit or range> | <paths>] [what the change is for]"
context: fork
---

# Java code review

Review the change as the engineer who will own it in production. You report only: don't edit
files, commit, switch branches, run the build, or post anything anywhere. The findings are your
reply.

Request: $ARGUMENTS

## 1. Scope

- `uncommitted`: `git diff HEAD`, plus untracked files from `git status --porcelain` (read them in
  full).
- `branch`: `git diff $(git merge-base <base> HEAD) HEAD`, where `<base>` is
  `git symbolic-ref --short refs/remotes/origin/HEAD`, else `main`, else `master`.
- A commit: `git show <sha>`. A range: `git diff <a>..<b>`. Paths: review those files as they are.
- Nothing named: the uncommitted changes if there are any, otherwise the branch.
- Never check out another branch. For a merge request that is not checked out, say which branch to
  check out.
- More than about 1500 changed lines: say so, review the riskiest parts first (domain logic,
  persistence, security, concurrency), and list what you skipped.

## 2. Understand before judging

- Read the project's CLAUDE.md, AGENTS.md, README or CONTRIBUTING, and the build file (Java and
  framework versions, libraries). The project's own rules override this checklist.
- Work out what the change is for: the request, the commit messages (`git log <base>..HEAD`), the
  ticket key, the tests.
- Read each changed file in full, not only the hunks. Then grep the callers of every changed public
  method, the implementations behind changed interfaces, and the tests.
- When the code uses DDD or hexagonal architecture (packages such as `domain`, `application`,
  `adapter`, `port`), read `${CLAUDE_SKILL_DIR}/../domain-driven-design/SKILL.md` and
  `${CLAUDE_SKILL_DIR}/../hexagonal-architecture/SKILL.md` and judge the change against them. Read
  `${CLAUDE_SKILL_DIR}/../clean-code/SKILL.md` for the simplicity checks.

## 3. What to look for, most important first

1. **Correctness:** wrong result, crash, missed edge case (null, empty, zero, negative, duplicates,
   last element, rounding, time zones and DST), a caller broken by the change, a changed contract
   (renamed JSON or event field, removed enum constant, changed column) that breaks consumers or
   old data, a fix applied in one place while the same bug stays in another.
2. **Data integrity and concurrency:** lost updates (no version or lock), check-then-act races
   between instances, wrong transaction boundaries, remote calls or messages inside a transaction,
   a redelivered message applied twice, exceptions swallowed in listeners or jobs.
3. **Security:** obvious problems where the change touches input, authorization, queries, files or
   outgoing calls. A deep analysis is `/java-security-review`.
4. **Architecture and domain:** the dependency rule broken, business rules in controllers, adapters
   or application services, an invariant that can be bypassed (setter, exposed mutable collection),
   two aggregates changed in one transaction, an aggregate holding another by reference,
   persistence or web types in the core. Report these only with their consequence (a rule that can
   be broken, a change that will need making in two places), not as a label.
5. **Tests:** risky new logic (branches, calculations, money, state transitions, security, queries,
   a bug fix) with no test that fails when it breaks. Tests that assert nothing that matters, mock
   the class under test, or depend on time or execution order.
6. **Performance:** N+1 queries, unbounded queries or collections, aggregates loaded to build a
   list, work inside a loop that belongs outside, a new query on a large table without an index.
7. **Simplicity:** dead code, speculative abstraction, duplicated rules, a method doing several
   jobs, a misleading name. One finding per pattern, not one per occurrence.

## Java traps to check in every diff

- `equals` without `hashCode`; entity equality on mutable fields or a database-generated ID;
  mutable objects as `HashMap` keys or in a `HashSet`.
- `==` on `String` or boxed numbers (the `Integer` cache makes it pass in tests up to 127).
- `BigDecimal`: `equals` compares scale (`2.0` ≠ `2.00`), use `compareTo`; `new BigDecimal(0.1)`;
  `divide` without a scale or rounding mode throws on 1/3; money in `double`.
- Integer overflow (`int` millis, `a * b` before widening to `long`), integer division,
  `Math.abs(Integer.MIN_VALUE)`, a negative `hashCode() % n`.
- `LocalDateTime` used for a moment in time; `now()` without a zone or `Clock`; `Date` and
  `SimpleDateFormat` (not thread-safe).
- `toLowerCase()`, `toUpperCase()` and `String.format` without `Locale.ROOT` on machine values;
  `split` takes a regex.
- `List.of` and `Map.of` reject nulls; they, `Stream.toList()` and `Collections.unmodifiable*`
  throw on change; `Arrays.asList` is fixed-size; `Collectors.toMap` throws on a duplicate key or a
  null value; a collection changed while iterating; internal mutable collections returned.
- `Optional.get()` without a check; `Optional.of` on a possible null; `orElse(expensiveCall())`
  runs the call every time (`orElseGet`).
- Records whose mutable components (`List`, arrays) are not copied.
- Exceptions swallowed, the cause dropped, `catch (Exception e)` hiding bugs,
  `InterruptedException` swallowed, `return` or `throw` inside `finally`.
- Resources not closed: streams, `Files.lines`, JDBC.
- Mutable fields in singleton beans; non-thread-safe objects shared between threads; check-then-act
  without a lock or constraint; `parallelStream()` doing I/O on the common pool;
  `CompletableFuture` failures nobody observes.
- Spring proxies: `@Transactional`, `@Async`, `@Cacheable` and `@PreAuthorize` do nothing on
  private methods or calls from the same class. Checked exceptions don't roll back by default.
  `LazyInitializationException` outside a transaction, or open-in-view hiding N+1.
  `@Modifying` queries bypass `@Version` and leave stale entities in the persistence context.
- `switch` with a `default` that hides newly added enum constants; `ordinal()` stored or compared.
- Logs: secrets or personal data logged; `log.error(e.getMessage())` without the stack trace.

## 4. Check every finding before you report it

- Name the concrete case: this input or situation leads to this wrong result. No case, no finding.
- Re-read the code to confirm it: the path is reachable, the value can really be null, nothing
  upstream already handles it (`@Valid`, a global handler, a database constraint), the "unused"
  code really is unused (grep tests, configuration, Spring wiring and reflection too).
- Don't report formatting or import order, personal taste, choices the project's conventions make
  deliberately, or problems in code the change doesn't touch, unless the change makes them worse
  or they are severe (then mark them `pre-existing`).
- Something you suspect but cannot confirm goes under Questions, not under findings.

## 5. Report

```
## Review: <scope> (<n> files, +<added>/-<removed>)
<What the change does, in two or three sentences.>

### Must fix
1. **<Title>** (`path/to/File.java:123`)
   - Problem: <what is wrong>
   - Case: <input or situation → wrong outcome>
   - Fix: <smallest change that works; a short snippet if it helps>

### Should fix
2. ...

### Nits
3. ...

### Questions
- <what to confirm with the author>

Verdict: Ship | Ship after fixing 1 and 3 | Needs rework: <why>
Not checked: <what you could not verify: tests not run, generated code, other repositories>
```

- **Must fix:** a bug, data loss or corruption, a security hole, a breaking change for consumers.
- **Should fix:** risky logic without a test, an architecture break with a concrete consequence, a
  real performance problem, code that will cause the next bug.
- **Nits:** small and optional. At most five.

Number findings across all sections so the user can say "fix 1 and 4". Leave out empty sections.
Nothing found: `No issues found.` and one line on what you checked.
