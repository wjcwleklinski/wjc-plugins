---
name: check
description: >
  Check a spec's implementation against its design.md: grade every Behaviour item with evidence,
  flag unticked tasks, scope creep, drift from the design and broken principles, propose new
  project principles, and mark the spec done when everything holds. Use when the user asks whether
  a spec is done or to verify one.
argument-hint: "[spec number or slug]"
---

Decide whether a spec is done, item by item, with evidence. This step changes no code.

## Which spec

Specs live in `specs/NNN-slug/` at the repository root, unless the project's CLAUDE.md or AGENTS.md
names another folder. The argument picks a spec by number (`7` or `007`), slug or path. With no
argument, take the `status: approved` spec whose tasks are all ticked, else the newest approved
spec; if that is ambiguous, list them and ask.

Read design.md, tasks.md and `specs/PRINCIPLES.md` if it exists. Find the code from the files
tasks.md names; `git log` and `git diff` help find the rest of this spec's changes.

## Grade each Behaviour item

- **Met:** a test that would fail if this behaviour broke exists and passes. Give the test and the
  code location.
- **Met, no test:** the code does it, but nothing would catch it breaking. Give the code location.
- **Partly:** say what is missing.
- **Not met:** say what the code does instead.
- **Can't check:** say why, and how the user can check it.

Run the tests that prove the items, following the project's build and test rules; without rules,
run only those tests, never the full suite. Read a test before trusting its name: it must assert the
behaviour, not merely call the code.

## Also look for

- Unticked tasks.
- Things listed under Out of scope that were built anyway.
- Drift: code that differs from Design or Decisions with no line under Notes explaining it.
- Principles broken without saying so in Decisions.
- Principle candidates: decisions in this spec that will apply beyond it.

## Reply

A table `B | Result | Evidence`, then the other findings in short lines, then the principle
candidates as `P<next>. <rule>: <why>`, asking whether to add them. Add only the ones the user
confirms, to PRINCIPLES.md, marked `from NNN-slug`.

End with one verdict:

- Every item Met, every task ticked, and the user has accepted any "Met, no test" items: set
  `status: done` and add `done: <today>` in design.md's front matter, then say `Done.`
- Otherwise: `Not done: <what to fix>`, status unchanged. Offer to add the missing work as a new
  group in tasks.md, so `/spec:apply` can pick it up.

## Boundaries

Changes no code. Edits only design.md's front matter, and PRINCIPLES.md or tasks.md when the user
says yes.
