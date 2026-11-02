---
name: create-migration
description: Scaffold an idempotent, backward-compatible Flyway migration (state-based, expand-and-contract), and enforce the migration hard rules when reviewing or editing one. Use when the user asks to add, change, fix, review or audit a Flyway migration.
argument-hint: "[description]"
---

# Create Flyway migration

Scaffolds a single Flyway migration file in the right location, with the right filename and the
matching idempotent SQL template.

## When to use

Invoke this skill whenever the user asks for a new Flyway migration, regardless of phrasing
("add a column to ...", "create a dictionary table for ...", "rename ... in the database",
"fix the migration that ...", etc.).

## Required context

Before generating anything, the skill MUST know:

1. **Migration kind.** One of:
   - `add-column`
   - `create-table`
   - `create-index` (regular or `CONCURRENTLY` — see note below)
   - `insert-row` (dictionary / seed)
   - `expand-rename-step` (release N, add new shape next to the old one)
   - `contract-rename-step` (release N+2, drop the old shape)
   - `narrowing-or-drop-expand-step` / `narrowing-or-drop-contract-step`
   - `fix-existing` (corrective migration on top of a previously-shipped one)
2. **Location.** The folder Flyway reads: `spring.flyway.locations`, default
   `src/main/resources/db/migration`. If the project has several locations (for example one per
   schema), ask which one.
3. **Naming.** Read the existing migrations in that location and follow their pattern.
4. **Domain-specific values** required by the chosen template (table name, column name, types,
   dictionary code/label, etc.).

If any of the above is missing, ask the user with a short questionnaire before generating. Never
guess the location or the table name.

## Filename convention

Flyway's format is:

```
V<version>__<description>.sql
```

- `<version>` follows the scheme the existing files use: sequential numbers (`V12__`), dotted
  versions (`V1.4.2__`) or timestamps (`V20261101_1200__`). Timestamps avoid clashes between
  parallel branches. With no existing files, use a timestamp.
- `<description>` is a short snake_case description of the change (e.g.
  `add_partner_status_column`, `create_country_dictionary`).
- Repeatable migrations (views, functions) use `R__<description>.sql`.

## Hard rules (must hold for every generated or reviewed migration)

The skill MUST enforce these constraints whether scaffolding a new file or reviewing an existing
one.

1. **Idempotency is required.** Every migration MUST be safe to re-apply against a database that
   already contains the target state. Applying a migration twice MUST be a no-op for user tables.
   Use `IF NOT EXISTS`, `ON CONFLICT DO NOTHING`, `EXCEPTION WHEN unique_violation` and branched
   `DO $$ ... $$` constructs.
2. **Backward compatibility is required.** A single migration MUST keep the schema usable by the
   previous application version still running against the same database (rolling deploy,
   blue/green, rollback). For non-additive changes the skill MUST refuse to emit a single file and
   instead scaffold an expand step + a follow-up contract step (`expand-rename-step` /
   `contract-rename-step`).
3. **Renames, drops and narrowing alterations MUST be split across at least two releases.** Never
   combine the expand step and the contract step in one PR.
4. **Editing an existing migration's SQL body without bumping its filename version is
   forbidden.** Flyway checksum validation will then fail at startup on every environment that
   already executed the previous version. To fix a bug in an already-shipped migration, use the
   `fix-existing` mode.
5. **Statements that cannot run inside a transaction (e.g. `CREATE INDEX CONCURRENTLY`, `VACUUM`)
   MUST live in a dedicated migration file**, because Flyway runs each migration in its own
   transaction by default.
6. **Never weaken Flyway's checks** to get past an error: no `spring.flyway.validate-on-migrate=false`,
   no new `ignore-migration-patterns`, no `out-of-order` or `baseline-on-migrate` as a workaround.
   They hide exactly the bugs the migration history is meant to catch.

## Forbidden in a single release

The following operations MUST NOT appear in a migration that ships in the same release as the
application code that depends on the new shape:

- `DROP COLUMN` on a column read or written by the previous version.
- `RENAME COLUMN` or `RENAME TABLE` on objects referenced by the previous version.
- `ALTER COLUMN ... TYPE` that narrows the type or changes semantics.
- `ALTER COLUMN ... SET NOT NULL` without a default value covering the gap.
- Adding a `UNIQUE` constraint on a column that the previous version may have populated with
  duplicates.
- `DROP TABLE` on a table referenced by the previous version.

Any of these requires the expand-and-contract pattern.

## Templates (paste verbatim, then fill in placeholders)

The templates are PostgreSQL. For another database, keep the same idempotent intent in its
dialect.

### add-column

```sql
ALTER TABLE <table_name>
    ADD COLUMN IF NOT EXISTS <column_name> <column_type><nullability><default>;
```

Avoid `SET NOT NULL` without a default that covers existing rows.

### create-table

```sql
CREATE TABLE IF NOT EXISTS <table_name> (
    id           UUID PRIMARY KEY,
    -- TODO: add domain columns
    created_at   TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);
```

### create-index

```sql
CREATE INDEX IF NOT EXISTS idx_<table>_<columns> ON <table_name> (<columns>);
```

For large tables emit a separate file containing only:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_<table>_<columns> ON <table_name> (<columns>);
```

### insert-row (with usable unique constraint)

```sql
INSERT INTO <table_name> (<columns>)
VALUES (<values>)
ON CONFLICT (<conflict_target>) DO NOTHING;
```

### insert-row (no usable unique constraint)

```sql
DO $$
BEGIN
    INSERT INTO <table_name> (<columns>) VALUES (<values>);
EXCEPTION
    WHEN unique_violation THEN
        NULL; -- already present, no-op
END
$$;
```

### expand-rename-step (release N)

```sql
ALTER TABLE <table_name> ADD COLUMN IF NOT EXISTS <new_name> <type>;

UPDATE <table_name>
   SET <new_name> = <old_name>
 WHERE <new_name> IS NULL AND <old_name> IS NOT NULL;
```

Remind the user: application code stays on `<old_name>` in this release; dual-write or a
transition trigger is added in release N+1.

### contract-rename-step (release N+2, only after the rollback window has closed)

```sql
ALTER TABLE <table_name> DROP COLUMN IF EXISTS <old_name>;
```

Refuse to scaffold a contract step in the same PR / release as the matching expand step.

### fix-existing

**Option A (default): corrective migration on top.** Generate a brand-new file with a higher
version, `V<higher_version>__fix_<original_description>.sql`, containing idempotent SQL that
converges environments where the broken script already ran to the intended state. The script MUST
be a no-op on environments that have not yet applied the broken script.

**Option B: edit the original and bump its version.** Only when the fix is not idempotent against
the partially-broken state, and only after the user confirms that no environment has applied the
broken script. Otherwise stay with Option A.

## Verification

After writing a file the skill MUST:

1. Show the user the resulting path and full file content.
2. Restate the hard rule(s) most relevant to the chosen template (e.g. for `add-column`:
   idempotency + no `SET NOT NULL` without a default; for `expand-rename-step`: reminder that
   release N keeps the old column on disk).

## PR / agent checklist

Before submitting (or approving) a migration, verify:

- [ ] The new file is in the location Flyway reads and follows the project's
      `V<version>__<description>.sql` pattern.
- [ ] The migration uses idempotent constructs (`IF NOT EXISTS`, `ON CONFLICT`,
      `EXCEPTION WHEN unique_violation`, branched `DO $$ ... $$`) so applying it twice is a no-op.
- [ ] The migration does **not** perform any operation listed in *Forbidden in a single release*
      above.
- [ ] If the change is a rename, drop or narrowing alteration, the PR description explicitly
      identifies the corresponding expand / transition / contract step and references the
      previous step.
- [ ] Application code in the same PR is backward compatible with the previous release running
      against the post-migration schema.
- [ ] Any statement that cannot run inside a transaction (e.g. `CREATE INDEX CONCURRENTLY`) lives
      in its own migration file.
- [ ] If the change fixes a bug in an already-shipped migration, the contributor either added a
      corrective migration on top **or** bumped the original file's version (never edited the SQL
      body in place without renaming).
