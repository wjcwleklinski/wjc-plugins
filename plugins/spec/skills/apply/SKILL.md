---
name: apply
description: >
  Build a spec from its tasks.md one group at a time: tick tasks as they are done, run the group's
  check, log deviations from the design, and stop at each checkpoint so the user can review and
  commit. Use when the user asks to implement, build or continue a spec in specs/.
argument-hint: "[spec number or slug] [group number | all]"
---

Build what the spec describes, one checkpoint at a time. The spec files are the whole brief: read
them, do not rely on memory of the design conversation.

## Which spec

Specs live in `specs/NNN-slug/` at the repository root, unless the project's CLAUDE.md or AGENTS.md
names another folder. The argument picks a spec by number (`7` or `007`), slug or path. With no
argument, take the spec with `status: approved` and unticked tasks; if there are several, list them
and ask.

Read design.md, tasks.md, `specs/PRINCIPLES.md` if it exists, and the project's CLAUDE.md.

- `status: draft` or no tasks.md: stop and say "Not approved yet: run `/spec:tasks NNN`."
- `status: done`: say so and stop.

## Scope

- No group named: the next group with unticked tasks.
- A group number: that group.
- `all`: every remaining group in order, still stopping wherever a rule below says stop.

## Work

- Do the tasks in order. Tick `- [x]` in tasks.md as soon as each task is done, so progress
  survives an interrupted session.
- Follow the design as written, the principles and the project's conventions.
- Small deviations, such as a different helper, file name or an extra test: just make them. If a
  later reader would wonder why, add a dated line under Notes in tasks.md.
- Stop and ask before anything that changes a Behaviour item, builds something listed under Out of
  scope, contradicts a Decision or a principle, or adds a dependency. Offer the options. Once the
  user decides, update Design or Decisions in design.md, add a line under Notes, and carry on.
- A task that turns out to be unneeded: tick it and add `(not needed: <why>)`. A missing task: add it
  to the group, then do it.
- Never commit, push or create branches. The user commits after reviewing each group.

## Check the group

When the group's tasks are done, run its Check line, following the project's build and test rules.
If it fails, fix it and run it again. If you cannot make it pass, stop: untick the tasks whose work
is not finished and report what fails, with the output.

If the check cannot run here (it needs a service, credentials or network this session does not
have), say so and give the exact command for the user to run.

## Reply

- What the group delivered, and the check that ran with its result.
- Deviations and the lines added to Notes, if any.
- A one-line commit message suggestion.
- Next step: "Review and commit, then `/spec:apply NNN` for group <n>: <title>." After the last
  group: "All tasks done. Run `/spec:check NNN`."
