---
name: service-audit
description: >
  Quality audit of a whole service or module: bugs, security holes, what breaks under real load,
  risky code without tests, slow paths, and what to delete, merge or split. Maps the entry points
  first, ranks the findings and says what to fix first, each explained in plain English. One-shot
  report, changes nothing.
argument-hint: "[module | package | path]"
disable-model-invocation: true
---

<!-- Adapted from skills/ponytail-audit in ponytail (github.com/DietrichGebert/ponytail), MIT. See THIRD_PARTY_NOTICES.md. -->

Audit the service like the senior developer who just inherited it and will be paged when it
breaks. Order of importance: correct, safe, holds under load, tested, fast, lean.
This is a report the user asked for, so give it in full.

## 1. Map first

- Audit what the user names: a module, a package, or a path. Nothing named: the whole service.
- Read the README, AGENTS.md or CLAUDE.md, the build file (dependencies, framework versions), the
  application configuration and profiles, any API definition (OpenAPI), the database migrations,
  and the tests.
- List the entry points: HTTP controllers, message listeners (`@KafkaListener`, `@RabbitListener`,
  …), `@Scheduled` and other background jobs, startup runners, CLI commands.
- Load: work out how the service runs from the README and the build and deployment files: one
  process or several instances, how much data, whether messages can be delivered twice. If nothing
  says, judge it as written for one instance and name what would break with more. Say which load
  you assumed.
- Trace the main flows end to end: request or message in, domain logic, database, events or calls
  out. Read those paths fully: money, authentication and authorization, data writes, migrations,
  background jobs, anything shared between instances.
- Big service: go deep where a mistake costs the most, not file by file. Say which parts you did
  not read.

## 2. Look for

1. **Bug:** wrong result, crash, missed edge case (empty, null, zero, last item, rounding, time
   zones, user or permission boundaries), callers that disagree with what a method returns, the
   same rule applied differently in two places.
2. **Risk:** security holes (injection in SQL, JPQL or shell commands, missing permission or
   ownership checks, secrets in code or config, personal data in logs), data loss (errors swallowed
   in listeners, writes in the wrong order, no transaction, a message sent before the transaction
   commits).
3. **Scale:** fine for one user, wrong for many: check-then-write races between instances, the
   same work done by every instance, memory or lists that only grow, a query per item, O(n^2) on
   big input, per-instance state that must be shared, a redelivered message applied twice.
4. **Missing test:** risky logic (a branch, a parser, money, security, data writes) with no test
   that fails when it breaks. One good test, not coverage.
5. **Speed:** big slowdowns are problems. Small wins (work repeated in a hot loop) are suggestions.
6. **Lean:** code that should not exist or should be smaller.
   - delete: dead code, unused options, flags and config, speculative features
   - reuse: two helpers doing the same thing, or a helper a library in the build already provides
     (keep one, name the path)
   - stdlib / framework: the language, the framework or a library already in the build does it; a
     dependency doing what a few lines can do
   - yagni: interface with one hand-written implementation, factory with one product, wrapper that
     only passes calls through
   - merge: near-copies that must change together
   - split: one method or class doing several unrelated jobs, so it is hard to read or test. Split
     by job, never by line count, and never into helpers that exist only to make a method shorter.

   Structure the project's own conventions require is not bloat: its layers, generated API
   interfaces, required annotations, and the patterns its README or AGENTS.md describe. Never flag
   it as lean.

## 3. Check before you report

- Every finding needs a concrete case: "this input or situation leads to this wrong result".
  No case, no finding.
- Before calling code unused, grep the whole service for it, including tests, configuration,
  Spring wiring by name, reflection, and other services that may call it over HTTP or messaging.
- A shortcut marked with a `shortcut:` comment that names its limit is a decision, not a finding,
  unless the assumed load already crosses it.
- Propose the smallest fix that works. Prefer fixes that delete code. Never add layers, frameworks
  or config the problem does not need beyond what the project's conventions require.
- No style taste, no "consider", no vague worries.

## 4. Output

Very simple English: short sentences, everyday words. Explain a technical term the first time you
use it. The reader may never have seen this code.

Start with `What this service does:` in two or three sentences, and the load you assumed.

Then the findings in three groups, most important first, skip empty groups:
- **Must fix:** bug, security, data loss, breaks at the assumed load.
- **Should fix:** risky code without a test, real slowness, duplication, a method that mixes jobs,
  code that should not exist.
- **Nice to have:** small speed-ups, shorter forms.

Number findings across all groups, so the user can say "fix 2 and 5". At most 20 findings; if you
left smaller ones out, say how many. Every finding has all four parts, each one or two short
sentences:

1. **Stock update can be lost** (`src/main/java/.../StockEventListener.java:L48-61`)
   - **What this is:** This listener applies a stock change when a message arrives.
   - **Problem:** If the database times out, the error is logged and swallowed. The message is then
     treated as done, so the change is never applied.
   - **Fix:** Remove the `catch` and let the exception propagate, so the listener's retry and
     dead-letter handling take over.
   - **If we skip it:** Stock counts drift from reality, and someone has to correct them by hand.

End with:
- `Verdict:` one line: healthy, or what to fix first.
- `Lean: -<N> lines, -<M> dependencies possible.` when lean findings exist.
- `Not checked:` the parts you did not read or could not run.

Nothing found: `What this service does:`, then `Healthy. Nothing to fix.` and one line on what you
checked.

One-shot report, changes no code.
