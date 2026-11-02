---
name: quick-review
description: >
  Fast single-agent review of a change in plain English: is it correct, is it safe, does it hold
  under the load it will see, is risky logic tested, is it fast enough, is every line needed. Reads
  the code the change touches, not only the diff. Use before committing or for a small change; for
  a deeper multi-agent review use the built-in /code-review.
argument-hint: "[uncommitted | last commit | branch | <sha or range> | <files>]"
disable-model-invocation: true
---

<!-- Adapted from skills/ponytail-review in ponytail (github.com/DietrichGebert/ponytail), MIT. See THIRD_PARTY_NOTICES.md. -->

Review a change like the senior developer who will be paged when it breaks.
Order of importance: correct, safe, holds under load, tested, fast, lean.
This is a report the user asked for, so give it in full.

Convention checklists belong to the project's linters or to the `code-review-backend` agent. Do not
repeat convention nitpicks here unless they cause a real bug.

## 1. Understand first

- Review what the user names: uncommitted or staged changes, a commit, a range, the branch, or
  files. "Branch" means `git diff $(git merge-base <base> HEAD) HEAD`, where `<base>` is the
  default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, else `main` or `master`).
  Nothing named: the uncommitted changes, or the last commit if there are none.
- Read the diff, then the code it touches: callers of every changed method, the methods it calls,
  the tests.
- Trace the real flow: where data comes in (HTTP endpoint, message listener, scheduled job, CLI),
  what is stored, what goes out (events, responses, calls to other services).
- A change can break code it does not touch. When a signature, return value, DTO, entity, column,
  or message format changes, grep every caller and consumer, including other repositories checked
  out next to this one that use it.
- Load: work out how the code runs from the README and the build and deployment files: one process
  or several instances, how much data, whether messages can be delivered twice. If nothing says,
  judge it as written for one instance and name what would break with more. Skip this for code
  that is clearly a one-off (a script, a migration, an admin tool). Say which load you assumed.

## 2. Look for

1. **Bug:** wrong result, crash, missed edge case (empty, null, zero, last item, rounding, time
   zones, user or permission boundaries), a caller or consumer broken by the change, a fix applied
   in one caller while the shared code stays broken.
2. **Risk:** security holes (injection in SQL, JPQL or shell commands, missing permission or
   ownership checks, secrets or personal data in logs), data loss (errors swallowed in a listener,
   writes in the wrong order, no transaction, a message sent before the transaction commits).
3. **Scale:** fine for one user, wrong for many: check-then-write races between instances, the
   same work done by every instance, memory or lists that only grow, a query per item, O(n^2) on
   big input, per-instance state that must be shared, a redelivered message applied twice.
4. **Missing test:** risky new logic (a branch, a parser, money, security, data writes, a bug fix)
   with no test that fails when it breaks. One good test, not coverage.
5. **Speed:** big slowdowns are problems. Small wins (work repeated in a hot loop) are suggestions.
6. **Lean:** code that should not exist or should be smaller.
   - delete: dead code, unused options, speculative features
   - reuse: the repo or a library it already uses has this helper (name the path)
   - stdlib / framework: the language, the framework or a library already in the build does it; a
     new dependency for a few lines
   - yagni: abstraction with one implementation, config nobody sets
   - merge: near-copies that must change together
   - split: one method doing several unrelated jobs, so it is hard to read or test. Split by job,
     never by line count, and never into helpers that exist only to make a method shorter.

   Structure the project's own conventions require is not bloat: its layers, generated API
   interfaces, required annotations, and the patterns its README or AGENTS.md describe. Never flag
   it as lean.

## 3. Check before you report

- Every finding needs a concrete case: "this input or situation leads to this wrong result".
  No case, no finding.
- Re-read the lines and confirm: the caller exists, the value can really be empty, the code
  really is unused.
- A shortcut marked with a `shortcut:` comment that names its limit is a decision, not a finding,
  unless the assumed load already crosses it.
- Propose the smallest fix that works. Prefer fixes that delete code. Never add layers, frameworks
  or config the problem does not need beyond what the project's conventions require.
- No style taste, no "consider", no vague worries.

## 4. Output

Very simple English: short sentences, everyday words. Explain a technical term the first time you
use it. The reader may never have seen this code.

Start with `What this change does:` in two or three sentences.

Then the findings in three groups, skip empty groups:
- **Must fix:** bug, security, data loss, breaks at the assumed load.
- **Should fix:** risky code without a test, real slowness, duplication, a method that mixes jobs,
  code that should not exist.
- **Nice to have:** small speed-ups, shorter forms.

Number findings across all groups, so the user can say "fix 2 and 5". Every finding has all four
parts, each one or two short sentences:

1. **Stock update can be lost** (`src/main/java/.../StockEventListener.java:L48-61`)
   - **What this is:** This listener applies a stock change when a message arrives.
   - **Problem:** If the database times out, the error is logged and swallowed. The message is then
     treated as done, so the change is never applied.
   - **Fix:** Remove the `catch` and let the exception propagate, so the listener's retry and
     dead-letter handling take over.
   - **If we skip it:** Stock counts drift from reality, and someone has to correct them by hand.

End with:
- `Verdict: Ship.` or `Verdict: fix 1 and 3 first.`
- `Lean: -<N> lines possible.` when lean findings exist.
- `Not checked:` one line, if something mattered and you could not check it.

Nothing found: `What this change does:`, then `Looks good. Ship.` and one line on what you checked.

Lists findings, changes no code.
