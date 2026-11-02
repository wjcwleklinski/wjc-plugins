# wjc-plugins

Personal Claude Code plugins for Java/Spring Boot backend work. Everything works on the local
checkout: no MCP server, issue tracker or Git hosting access is needed, and nothing here commits or
posts anywhere. The marketplace has two plugins: `backend-developer` and `java-lsp`.

```
.claude-plugin/marketplace.json        marketplace "wjc-plugins"
plugins/backend-developer/             guidelines, review skills and agents (see its README)
  skills/                              10: general, aggregates, REST, exceptions, JPA, javadoc, create-migration,
                                       quick-review, service-audit, debt-ledger
  agents/                              code-review-backend, debug-backend, security-review-backend, test-runner
plugins/java-lsp/                      JDT.LS + Lombok (see its README)
THIRD_PARTY_NOTICES.md                 notices for ponytail (MIT) and claude-plugins-official (Apache-2.0)
```

## backend-developer

- **Guidelines:** five skills load by themselves when Claude works on matching files (`*.java`,
  `*Entity.java`, `*Controller.java`, `*Exception.java`, `*Repository.java`, …).
- **Commands:**
  - `/create-migration <description>` scaffolds an idempotent, backward-compatible Flyway migration
    and refuses to rename or drop in one release (expand-and-contract).
  - `/javadoc-guidelines` before asking for Javadoc.
  - `/quick-review`, `/service-audit` and `/debt-ledger` review a change, audit a service, and list
    deferred work. They run only when you type them.
- **Agents:** `code-review-backend`, `debug-backend` and `security-review-backend` review, debug and
  security-review a change; `test-runner` compiles a Maven or Gradle project and runs only the named
  tests. Ask for them by name ("review my branch with code-review-backend", "use test-runner on
  ~/Projects/ticTacToe, <TestClass>").

Details: [plugins/backend-developer/README.md](plugins/backend-developer/README.md).

## java-lsp

Eclipse JDT.LS for `.java` files: diagnostics after every edit, plus definition, references and call
hierarchy through Lombok code. It needs a JDT.LS download; see [plugins/java-lsp/README.md](plugins/java-lsp/README.md).

## Loading the plugins

Try one for a session, straight from disk (edits apply on the next start):

```bash
claude --plugin-dir ~/Projects/wjc-plugins/plugins/backend-developer
```

Install it in a Spring Boot project (the guidelines load for every `*.java` file and assume Spring
Boot, so per project rather than everywhere):

```
/plugin marketplace add ~/Projects/wjc-plugins
```
```bash
cd ~/Projects/<project> && claude plugin install backend-developer@wjc-plugins --scope project
```

An installed plugin is copied into Claude Code's plugin cache, so edits in this repo do nothing until
you update it:

1. Bump `version` in the plugin's `plugin.json`.
2. Run `claude plugin validate plugins/<plugin>`.
3. Run `claude plugin update <plugin>@wjc-plugins`.
4. Run `/reload-plugins`.

## Credits

- `quick-review`, `service-audit`, `debt-ledger` and their four-part finding format are adapted from
  [ponytail](https://github.com/DietrichGebert/ponytail) (MIT).
- `java-lsp` is a port of `jdtls-lsp` from
  [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) (Apache-2.0).

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Its copyright line for ponytail still needs
checking against the original LICENSE file before anything is published.
