---
name: debt-ledger
description: >
  List deliberate shortcuts and TODOs (`shortcut:`, TODO, FIXME, HACK) as one debt ledger, and flag
  the ones that will silently rot: no limit, no trigger and no ticket key. One-shot report, changes
  nothing.
argument-hint: "[path | marker word]"
disable-model-invocation: true
---

<!-- Adapted from skills/ponytail-debt in ponytail (github.com/DietrichGebert/ponytail), MIT. See THIRD_PARTY_NOTICES.md. -->

A deliberate shortcut should name its limit and when to revisit it, either as
`// shortcut: <the limit>, <when to upgrade>` or as `// TODO <ticket key>: <what is left>`.
This collects them into one ledger so a deferral can't quietly become permanent.

## Scan

Search tracked files only, so build output such as `target/` is skipped:

`git grep -nIE '(//|/\*|^\s*\*|#|--) ?(shortcut:|TODO|FIXME|HACK)'`

Add a path to limit it to a module. If the user names their own marker word, grep for that word
instead.

Each hit is one ledger row. Skip hits that are not a deferral, such as a "TODO list" heading in
docs or a note about a keyboard shortcut.

## Output

One row per marker, grouped by file:

`<file>:<line>, <what was simplified or left>. ceiling: <the limit named, or —>. upgrade: <the trigger or ticket>. [tags]`

Tag `no-trigger`: names no limit, no upgrade trigger and no ticket key. These are the ones that rot.
A ticket key is listed as written; whether that ticket is still open is not checked.

Want an owner per row too? Add the author from `git blame -L<line>,<line> --porcelain`.

End with `<N> markers: <A> no-trigger.`
Nothing found: `No shortcut debt. Clean ledger.`

## Boundaries

Reads and reports only, changes nothing. To keep the ledger, ask and it writes it to a file
(e.g. `DEBT.md`). One-shot.
