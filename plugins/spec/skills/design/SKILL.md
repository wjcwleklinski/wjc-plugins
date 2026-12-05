---
name: design
description: >
  Start a spec or revise one: explore the code, interview the user, and write
  specs/NNN-slug/design.md with the why, testable behaviour, scope, design and decisions. Changes no
  code.
argument-hint: "<idea> | <spec number or slug> <what to change>"
disable-model-invocation: true
---

Turn an idea into a design the user has reviewed before any code is written. The result is one
file, `specs/NNN-slug/design.md`. This step changes no code.

## Where specs live

`specs/` at the repository root, unless the project's CLAUDE.md or AGENTS.md names another folder.
Each spec is a folder `specs/NNN-slug/`: the next free three-digit number and a short kebab-case
slug from the idea, such as `007-paginate-orders`. Read `specs/PRINCIPLES.md` first when it exists.
If it does not, mention `/spec:principles` once in your reply and carry on.

If the argument names an existing spec (number, slug or path), follow "Revising a spec" below.

## Is a spec worth it?

A typo, a one-line fix or a dependency bump needs no spec. If the idea is that small, say so in one
line and ask whether to skip the spec and just make the change.

## 1. Explore

Read the code the idea touches before asking anything: entry points, the data it reads and writes,
the tests, similar features already built. Never ask what the code can answer.

## 2. Interview

Ask only what the idea and the code leave open, and dig into the hard parts: edge cases, failure
behaviour, limits, where the scope ends, trade-offs between real options. Skip anything a principle
already settles and anything that is cheap to change later.

Use AskUserQuestion: up to four questions per round, multiple choice, your recommended option first
with its reason. Stop when you could write every Behaviour item and Decision without guessing. That
is usually one to three rounds; a small, clear idea may need none.

## 3. Write design.md

Use this shape. The example content shows the expected style and size:

```markdown
---
status: draft
created: 2026-11-30
---
# 007 Paginate order history

## Why
Customers with years of orders wait 8 seconds for the order list, and the mobile app times out.
Support gets about ten tickets a week about it.

## Behaviour
- **B1.** When a client calls `GET /orders`, it gets at most 50 orders, newest first, and a `next`
  cursor when more exist.
- **B2.** When the client sends that cursor, it gets the following page with no order repeated or
  skipped, even if new orders arrived in between.
- **B3.** When the cursor is malformed, the API returns 400 with a problem detail that names the
  `cursor` parameter.

## Out of scope
- Filtering by status (separate spec).
- Jumping to a page number.

## Design
`OrderController.list` takes an optional `cursor` and returns `{items, next}`. The cursor is the
last order's `(created_at, id)`, Base64-encoded. `OrderRepository` gets a keyset query on
`(customer_id, created_at desc, id desc)`, backed by a new index. Response shape is additive, so
old clients keep working (P1).

## Decisions
- **Keyset pagination, not offset.** Offset slows down on deep pages and skips rows when new orders
  arrive. Rejected: offset/limit.
- **Opaque cursor.** Clients must not build cursors themselves, so the format can change.
  Rejected: exposing `created_at` and `id` as query parameters.

## Open questions
- None.
```

- `status` is `draft`, then `approved` (set by `/spec:tasks`), then `done` (set by `/spec:check`).
  `created` is today's date.
- **Behaviour** is the definition of done: `/spec:check` grades each item. Write each as one
  outcome, seen from outside the code, that a test can check, ideally "When <situation>, <result>".
  Cover errors and edge cases, not only the happy path.
- **Design** goes as deep as a reviewer needs and names real files, classes, endpoints and tables.
  No code beyond signatures, schemas or example payloads.
- **Decisions** give the reason and the rejected option. A decision that breaks a principle names
  it ("breaks P3 because …"); the user decides whether the principle changes.
- **Open questions** are what the user still has to answer. `/spec:tasks` will not start while any
  are left.
- One screen is typical. Three is a lot.

## 4. Stop

Reply with:

- the path and a summary of three to five lines,
- open questions and principle conflicts, if any,
- decisions that look project-wide, as candidates for `/spec:principles`,
- then: "Edit the file or tell me what to change. When it's right, run `/spec:tasks NNN`."

## Revising a spec

Read its design.md and tasks.md, make the change asked, and interview only if the change opens new
questions. If the change touches Behaviour, Out of scope or Decisions of an approved spec, set
`status: draft` and list the tasks it affects; `/spec:tasks NNN` updates them and approves the spec
again. Leave a spec with `status: done` alone: start a new spec that says `Follows up NNN.` under
Why.
