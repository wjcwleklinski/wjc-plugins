# wjc-plugins

Personal Claude Code plugins: Java development and a lightweight spec workflow. Everything works on
the local checkout: no MCP server, issue tracker or Git hosting access is needed, and nothing here
commits or posts anywhere. The marketplace has two plugins: `java-developer` and `spec`.

```
.claude-plugin/marketplace.json        marketplace "wjc-plugins"
plugins/java-developer/                guidelines and review skills (see its README)
  skills/                              5: clean-code, domain-driven-design, hexagonal-architecture,
                                       java-code-review, java-security-review
plugins/spec/                          spec workflow for any language (see its README)
  skills/                              5: principles, design, tasks, apply, check
```

## java-developer

- **Guidelines:** Claude loads `clean-code` when it writes or changes Java, `domain-driven-design`
  when it works on domain logic, and `hexagonal-architecture` when it adds a feature or decides
  where code goes. To be sure one is used, type it or name it in the project's CLAUDE.md.
- **Reviews:** `/java-code-review [scope]` and `/java-security-review [scope | service]` review
  uncommitted changes, the branch, a commit or paths in a separate context and report numbered
  findings in chat. They change no code.

Details: [plugins/java-developer/README.md](plugins/java-developer/README.md).

## spec

Design first, then tasks, then build one checkpoint at a time, then check against the design. Each
change gets `specs/NNN-slug/design.md` and `tasks.md`; `specs/PRINCIPLES.md` holds project-wide
rules and grows over time. Commands: `/spec:principles`, `/spec:design`, `/spec:tasks`,
`/spec:apply`, `/spec:check`. It works in any language, so install it once for all projects
(`/plugin install spec@wjc-plugins`). Details: [plugins/spec/README.md](plugins/spec/README.md).

## Loading the plugins

Try one for a session, straight from disk (edits apply on the next start):

```bash
claude --plugin-dir ~/Projects/wjc-plugins/plugins/java-developer
```

Install it:

```
/plugin marketplace add ~/Projects/wjc-plugins
/plugin install java-developer@wjc-plugins
```

An installed plugin is copied into Claude Code's plugin cache, so edits in this repo do nothing until
you update it:

1. Bump `version` in the plugin's `plugin.json`.
2. Run `claude plugin validate plugins/<plugin>`.
3. Run `claude plugin update <plugin>@wjc-plugins`.
4. Run `/reload-plugins`.
