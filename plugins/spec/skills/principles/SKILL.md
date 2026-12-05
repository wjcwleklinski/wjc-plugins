---
name: principles
description: >
  Create, review or update specs/PRINCIPLES.md, the project-wide rules every spec follows. Without an
  argument it drafts the file from the codebase, or reviews it if it exists; with text it adds,
  changes or retires one principle. Changes no code.
argument-hint: "[<new principle> | change P<n> <how> | retire P<n> <why>]"
disable-model-invocation: true
---

`PRINCIPLES.md` holds the lasting decisions every change in this project must respect: what the
product promises, how it is built, what it never does. It starts small and grows as specs make
decisions that reach beyond one feature.

## Where it lives

`specs/PRINCIPLES.md` at the repository root, unless the project's CLAUDE.md or AGENTS.md names
another spec folder.

## What belongs here

A principle is a decision that shapes designs, with its reason:

- "Public API changes are backward compatible: mobile clients update months late."
- "Every schema change is a migration; the app never alters the schema at startup."
- "No new runtime dependency for what the language or framework already does."

Not here:

- How Claude should work in the repo (build commands, code style, git rules). That is CLAUDE.md.
- Facts the code already shows ("we use PostgreSQL"). Only the rule a design must keep.
- One feature's decisions. They stay in that spec's design.md.

## Format

```markdown
# Principles

Rules every spec in this project follows. A design that breaks one says so in its Decisions, or the
principle changes here first. Numbers are never reused.

## API
- **P1. Public API changes are backward compatible.** Mobile clients update months late. _(2026-11-30)_

## Data
- **P2. Every schema change is a migration.** Startup schema changes have dropped columns in production. _(2026-12-04, from 007-paginate-orders)_
- ~~**P3. Timestamps are stored in local time.**~~ Retired 2027-01-10: moved to UTC for the EU launch.
```

- One line of rule in bold, one sentence of why, the date, and the spec it came from if any.
- Group under short area headings (API, Data, Architecture, Testing, Operations, …), added only
  when they have an entry.
- A change edits the line in place and appends `_(changed YYYY-MM-DD: <why>)_`.
- A retired principle is struck through with the date and reason. Its number is never reused.

## What to do

**No file, no argument: draft it.** Read the README, CLAUDE.md or AGENTS.md, the build files, and
enough code to see the patterns that are clearly deliberate: layering, how errors reach clients, how
the schema changes, how tests are written. Propose 3 to 10 candidates as a numbered list, each with
the rule, the why and the evidence (a file or pattern). Then ask once whether there are rules the
code cannot show: compatibility promises, limits, things never to do. Write only what the user
confirms. Never invent a rule the code does not show and the user did not state; if you cannot find
the reason for one, ask or leave it out.

**File exists, no argument: review it.** List principles the code now contradicts (with the
location), ones that look stale, and ones that duplicate CLAUDE.md. Propose the edits and change
nothing until the user confirms.

**A new rule as the argument: add it.** Phrase it as a short rule and a one-sentence why; ask for
the why if it is missing and not obvious. Check the existing principles first: a duplicate is
merged, a conflict is shown side by side and the user picks. Give it the next free number under the
right heading.

**`change P<n>` or `retire P<n>`:** edit it as described under Format. Then search
`specs/*/design.md` for specs that are not `status: done` and mention `P<n>`, and list them: they
may need a look.

## Boundaries

Keep the file short enough to read in a minute. Past about 30 active principles, propose merging or
retiring some. Edit only PRINCIPLES.md; change no code.
