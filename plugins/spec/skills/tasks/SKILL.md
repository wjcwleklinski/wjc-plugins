---
name: tasks
description: >
  Break a spec's design.md into specs/NNN-slug/tasks.md: small groups of concrete tasks, each group a
  commit-sized checkpoint with the check that proves it. Running it approves the design. Changes no
  code.
argument-hint: "[spec number or slug]"
disable-model-invocation: true
---

Turn a reviewed design into a task list someone can build from without the design conversation.
Running this skill is the user's approval of the design. This step changes no code.

## Which spec

Specs live in `specs/NNN-slug/` at the repository root, unless the project's CLAUDE.md or AGENTS.md
names another folder. The argument picks a spec by number (`7` or `007`), slug or path. With no
argument, take the spec whose design.md has `status: draft`; if there are several or none, list the
specs with their status and ask.

## 1. Read

Read design.md and `specs/PRINCIPLES.md` if it exists. If Open questions lists anything, ask those
questions first (AskUserQuestion), write the answers into design.md, then continue.

Read the code the Design names, enough to use the real file, class and test names.

## 2. Write tasks.md

Use this shape:

```markdown
# 007 Paginate order history: tasks

Design: [design.md](design.md)

## 1. Keyset query
- [ ] Migration: index on `orders (customer_id, created_at desc, id desc)` (B1)
- [ ] `OrderRepository.findPage(customerId, cursor, limit)` ordered by `created_at desc, id desc` (B1, B2)
- [ ] `OrderRepositoryTest`: first page, next page with ties on `created_at`, empty result (B1, B2)

Check: `OrderRepositoryTest` passes.

## 2. Cursor in the API
- [ ] `OrderCursor` encodes and decodes `(created_at, id)` as Base64; bad input throws `InvalidCursorException` (B3)
- [ ] `OrderController.list` accepts `cursor`, returns `{items, next}` (B1, B2)
- [ ] Map `InvalidCursorException` to 400 with a problem detail naming `cursor` (B3)
- [ ] `OrderControllerTest`: two pages in a row, an order added between pages, malformed cursor (B1, B2, B3)

Check: `OrderControllerTest` and `OrderCursorTest` pass.

## Notes
```

- A group is one commit: after it the code compiles and its check passes. Two to six tasks per
  group, and as few groups as the work needs.
- Order the groups so each builds on the last, with the riskiest or least certain part early.
- Each task names the file, class, endpoint or table and the change. If a reviewer could not tell
  whether a task is done, it is too vague.
- Tests go in the group with the code they test, never in a final "write tests" group.
- Tag each task with the Behaviour items it serves. Every B item needs at least one task, and a test
  where a test is possible. If one cannot be tested automatically, the group's Check line says how
  it is checked by hand.
- The Check line names the exact tests or commands that prove the group. Follow the project's build
  and test rules in CLAUDE.md; without rules, name only the tests for this group, never the full
  suite.
- No tasks for committing, reviewing or deploying. Notes starts empty: `/spec:apply` writes there.

If tasks.md already exists, keep ticked tasks and the Notes exactly as they are, rewrite only the
unticked tasks, and say what changed.

## 3. Approve and stop

Set `status: approved` in design.md. Reply with:

- one line per group,
- any Behaviour item without an automated test,
- then: "Review tasks.md. To build, start a fresh session (`/clear`) and run `/spec:apply NNN`. A
  fresh session builds from the files alone, without the detours of the design conversation."
