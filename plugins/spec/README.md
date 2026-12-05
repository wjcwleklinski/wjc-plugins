# spec

A lightweight spec workflow for any project: design first, then tasks, then build one checkpoint at
a time, then check the result against the design. Plain Markdown in the repository, no CLI, no
config. Nothing here commits.

## Files

```
specs/
  PRINCIPLES.md              project-wide rules; grows over time          /spec:principles
  007-paginate-orders/
    design.md                why, behaviour (B1, B2, …), scope,            /spec:design
                             design, decisions, open questions
    tasks.md                 groups of tasks, each a commit-sized          /spec:tasks
                             checkpoint with its check; notes
```

`design.md` carries the status in its front matter: `draft`, then `approved` (set by `/spec:tasks`),
then `done` (set by `/spec:check`). Done specs stay where they are as the record of the change.

## Workflow

1. **`/spec:principles`**, once per project. Drafts `PRINCIPLES.md` from the code; you confirm each
   rule. Later, `/spec:principles <rule>` adds one, and `change P3 …` or `retire P3 …` edits one.
2. **`/spec:design <idea>`**. Reads the code, interviews you with multiple-choice questions, and
   writes `design.md`. Edit the file or ask for changes; `/spec:design 007 <change>` revises it.
3. **`/spec:tasks 007`**. Approves the design and writes `tasks.md`.
4. **`/clear`, then `/spec:apply 007`**. Builds the next group, ticks tasks, runs the group's check
   and stops so you can review and commit. Repeat, or use `/spec:apply 007 all`. It stops to ask
   before changing behaviour, scope, a decision or a principle, or adding a dependency.
5. **`/spec:check 007`**. Grades every behaviour item with evidence (test and code location), flags
   unticked tasks, scope creep and drift, proposes new principles, and marks the spec done.

A small fix needs no spec: `/spec:design` says so and offers to skip it.

| Command | Writes | Runs |
|---|---|---|
| `/spec:principles [rule \| change P<n> \| retire P<n>]` | `PRINCIPLES.md` | only when typed |
| `/spec:design <idea \| NNN change>` | `design.md` | only when typed |
| `/spec:tasks [NNN]` | `tasks.md`, status `approved` | only when typed |
| `/spec:apply [NNN] [group \| all]` | code, ticks, notes | typed, or when you ask to build or continue a spec |
| `/spec:check [NNN]` | status `done`; principles and tasks only on your yes | typed, or when you ask whether a spec is done |

Use the `spec:` prefix. Short names such as `/check` or `/tasks` can clash with other commands.

## Principles and CLAUDE.md

`PRINCIPLES.md` holds decisions about the product and its design ("public API changes are backward
compatible"). CLAUDE.md holds how Claude works in the repository (build commands, style, git rules).
The spec commands read `PRINCIPLES.md` themselves. To have every session follow the principles, also
outside a spec, add this line to the project's CLAUDE.md:

```
@specs/PRINCIPLES.md
```

## Spec folder

`specs/` at the repository root. To use another folder, say so in the project's CLAUDE.md, for
example `Specs live in docs/specs/.`

## Left out on purpose

Compared with OpenSpec and GitHub Spec Kit:

- No running spec of the whole system and no merging of changes into it. A spec records one change;
  `PRINCIPLES.md` is the only project-wide file.
- No archive step, no CLI, no validation, no config file.
- No proposal, research or data-model files: the design holds what a reviewer needs.

## Installation

The commands work in any language, so install the plugin once for all projects:

```
/plugin marketplace add ~/Projects/wjc-plugins
/plugin install spec@wjc-plugins
```

Or try it for one session straight from disk:

```bash
claude --plugin-dir ~/Projects/wjc-plugins/plugins/spec
```

## Credits

Ideas from [lite-spec](https://github.com/JasonLo/lite-spec) (behaviour graded by tests, a
constitution file), [SDD](https://github.com/alfredoperez/sdd) (design and tasks as separate steps,
skipping small changes) and the
[Claude Code best practices](https://code.claude.com/docs/en/best-practices) (interview, write the
spec, build in a fresh session). No code is copied from them.
