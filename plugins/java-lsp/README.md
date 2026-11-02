# java-lsp

Eclipse JDT.LS (the Java language server behind VS Code's Java extension) for Claude Code. This is a
port of Anthropic's `jdtls-lsp` plugin from `claude-plugins-official` (Apache-2.0). That plugin is
only an `lspServers` entry that starts `jdtls` for `.java` files. This port adds `bin/jdtls`, a
launcher that loads Lombok. Without Lombok, every generated getter, builder and constructor in a
Lombok project would show up as an error.

## What Claude gets

- **Diagnostics after every edit.** Compile errors in the edited file come back with the edit result,
  so Claude fixes them before you run `mvn`.
- **An LSP tool** for navigation that grep can't do reliably: go to definition, find references, go to
  implementation, hover, document and workspace symbols, call hierarchy. It also works through Lombok
  methods and into library classes when their sources are available.

The cost: one JVM per session (about 1–2 GB RAM, capped by `JDTLS_XMX`), and a Maven or Gradle
import of the project the first time it starts in a directory. That takes a minute or more, and
longer in a directory that holds several repositories.

## Setup

1. Download a JDT.LS **milestone** build (not a snapshot) from
   <https://download.eclipse.org/jdtls/milestones/>: `jdt-language-server-<version>-<timestamp>.tar.gz`
   and its `.sha256`. Pick a recent one; it needs JDK 21+ to run, and the release notes should list the Java version your projects use.
2. Check the hash and unpack it:
   ```bash
   F=jdt-language-server-<version>-<timestamp>.tar.gz
   echo "$(cat $F.sha256)  $F" | sha256sum -c
   mkdir -p ~/.local/share/jdtls && tar xzf $F -C ~/.local/share/jdtls
   ```
3. Put the launcher on PATH (`~/.local/bin` already is):
   ```bash
   chmod +x ~/Projects/wjc-plugins/plugins/java-lsp/bin/jdtls
   ln -s ~/Projects/wjc-plugins/plugins/java-lsp/bin/jdtls ~/.local/bin/jdtls
   ```
4. Install the plugin: `/plugin install java-lsp@wjc-plugins`, then restart Claude Code.
5. Smoke test in a single repo first, e.g. `cd ~/Projects/<project> && claude`:
   - Ask Claude to add a call to a non-existent method in a class that uses Lombok. The edit result
     should report a new diagnostic. Lombok getters must not be flagged.
   - Ask for all references to a Lombok getter, and for the definition of a class from a dependency.

## Settings

The launcher reads these environment variables:

| Variable | Default |
|---|---|
| `JDTLS_HOME` | `~/.local/share/jdtls` |
| `LOMBOK_JAR` | newest `lombok-*.jar` in `~/.m2` |
| `JDTLS_JAVA` | `java` on PATH |
| `JDTLS_XMX` | `4g` |

Workspaces are kept in `~/.cache/jdtls/<hash of the directory>-<slot>`. Up to 4 sessions can use the
same directory at once, and each gets its own slot. Delete a workspace to force a fresh import.

## Troubleshooting

- `/plugin`, Errors tab, "Executable not found in $PATH": the `jdtls` symlink is missing, or Claude
  Code was started from a shell whose PATH lacks `~/.local/bin`.
- No diagnostics: read `~/.cache/jdtls/*/.metadata/.log`. A first import that cannot resolve
  dependencies (no access to the Maven repository) leaves most types unresolved.
- Too slow or too much memory in a multi-repo directory: start Claude in the service repo instead.

## Removing it

`/plugin uninstall java-lsp@wjc-plugins`, then
`rm ~/.local/bin/jdtls && rm -rf ~/.local/share/jdtls ~/.cache/jdtls`.
