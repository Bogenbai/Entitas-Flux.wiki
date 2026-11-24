## For AI coding assistants
An assistant answering "who uses this component?" with grep reads every file that mentions it. It still misses what goes through factories and query classes, and it never learns the order systems run in. The commands answer the same question for a fraction of the tokens. Measured on a 2000-file production project:

| What the assistant reads | Tokens |
| --- | --- |
| `who-reads` or `lifecycle` of an event | ~350–400 |
| `path` between two systems | ~110 |
| `query` about a topic (`cart commit`): the connected piece of the graph | ~1 950 |
| `flow` of a request (`CommitCartRequest`): every system after it, with its frame | ~1 850 |
| `diff --ref` across one commit | ~250 |
| The same question by grep, then reading the 8 files that mention the event | ~5 900 |
| `GRAPH_REPORT.md`, once, for an overview | ~3 900 |
| Any answer, at most | ~2 000 (the budget) |
| `graph.json` | ~1 400 000 — never let an assistant read it; it is for programs |

`install` tells the project's assistant so. Run it once from the Unity project root (or pass `-r`):
```bash
dotnet Library/PackageCache/com.bogenbai.entitas-flux*/Tools~/entitas-graph.dll install
```
It writes a short block into `CLAUDE.md` in the repository root: the nearest folder above the Unity project that holds `.git`, because that is where assistants run, or the Unity root when there is none. When the project has an `AGENTS.md` there, the block goes into it too; a `CLAUDE.md` that pulls `AGENTS.md` in with `@AGENTS.md` is left alone, so the block is not loaded twice. `--target <file>` (repeatable) writes to other files instead, `.github/copilot-instructions.md` for example.

Next to it, in the repository root, `install` writes two short commands, and the block names them instead of the tool's path:
```bash
./entitas-graph who-reads <Component>        # macOS, Linux, Git Bash
.\entitas-graph.cmd who-reads <Component>    # Windows cmd or PowerShell
```
Each finds `entitas-graph.dll` when it runs: under `Library/PackageCache` or `Packages` for a UPM install, whatever hash the package folder has this time, else in `Assets/Entitas/Entitas/Tools~`. It points the tool at the Unity root through `ENTITAS_GRAPH_ROOT`, so there is no `-r` to type, and an explicit `-r` still wins. Updating the package, or moving between a manual and a UPM install, needs no new `install`. The Windows one is a `.cmd`, not a `.ps1`: PowerShell refuses unsigned scripts by default. Commit both, so the team gets them; `install` rewrites only files it wrote itself and stops when a file of that name is someone else's. The block sits between `<!-- entitas-graph:begin -->
## ECS data flow
This is an Entitas project. To find who creates, reads, filters, removes or destroys a component, what a feature
runs and in what order, or how data gets from one system to another, run entitas-graph from this file's folder instead of searching the code:

    ./entitas-graph who-reads <Component>        (Windows cmd or PowerShell: .\entitas-graph.cmd; --help lists every command and option)

Commands: who-creates, who-reads, lifecycle <Component>; systems-of <Feature>; path <A> <B>;
explain <Name>; query "<words>" (the connected subgraph around the matching nodes);
flow <Request|System> (what happens after it: the systems it reaches, each in which frame);
diff --commit <sha> (what one commit changed); diff --ref <branch> (changes since a branch, for reviewing it);
report (= `src/cat-caffeine/entitas-graph-out/GRAPH_REPORT.md`, an overview worth reading once). Each answer is capped at ~2000 tokens. Never read graph.json (~1.4 M tokens).
Subagents without Bash: list mcp__entitas-graph__* in their tools: (the same commands as MCP tools), or put your answer in their prompt.
Before changing code, open the files an answer names: links marked * and frames are inferred, and DI, scenes and prefabs are not in the graph.
<!-- entitas-graph:end -->`: running `install` again replaces it and leaves the rest of the file as it was, line endings included. Run it again after updating the package: the block lists the commands, and `build` says when the block or a wrapper was written by another version. `install` also adds `entitas-graph-out/` to the repository's `.gitignore` unless a line there already covers it (`--no-gitignore` skips that). `entitas-graph uninstall` takes the block out again, deletes a file that held nothing else, and removes the two commands.

For Claude Code, `install` also adds a hook to the project's `.claude/settings.json`, next to any hooks the project already has:
```json
{ "matcher": "Read|Grep|Glob|Bash", "hooks": [{ "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/entitas-graph --claude-hook" }] }
```
Before each read, search or shell command, Claude Code hands the call to `./entitas-graph --claude-hook`. A call that never mentions `entitas-graph-out` passes in plain `sh`, with no dotnet start. The rest go to the tool (about 100 ms), which stops a call that would read `graph.json` or `graph.html` — a `Read`, a `cat`, `jq` or Python on the file, a `Grep` in `entitas-graph-out` — and tells Claude what to ask the graph instead. It reads a shell command word by word: a commit message, a PR body or a note that merely names the files passes, as do `ls`, `du`, `git` and `open graph.html`. `GRAPH_REPORT.md` and the tool's own commands pass too. The block asks the same thing in words; the hook is what holds when an assistant forgets. Commit `.claude/settings.json` so the whole team gets it. `install --no-claude-hook` leaves the file alone, and `uninstall` takes only this entry out. Other assistants, such as Codex, have no hook of this kind and get the block alone.

### Subagents without a shell: the MCP server
A Claude Code subagent whose `tools:` leaves out Bash cannot run `./entitas-graph`, and searches the code by hand instead. `install` also registers the graph as an MCP server in the project's `.mcp.json`, next to the project's own servers:
```json
{ "mcpServers": { "entitas-graph": { "type": "stdio", "command": "git",
  "args": ["-c", "alias.entitas-graph=!sh ./entitas-graph mcp", "entitas-graph"] } } }
```
Give such an agent the server's tools, and only them:
```yaml
tools: Read, Grep, Glob, mcp__entitas-graph__*
```
It then has `who_creates`, `who_reads`, `lifecycle`, `systems_of`, `explain`, `path`, `query`, `flow`, `report` and `diff`. They answer what the commands print, word for word and under the same cap, and the server keeps the graph in memory between calls. Claude Code asks once to approve the server. The entry is the same on macOS, Linux and Windows: git runs a `!` alias in its own sh (on Windows, the one Git for Windows ships) from the top of the repository, whatever folder Claude Code was started in. `install` also pins the wrappers' line endings in `.gitattributes`, since sh stops at a carriage return. `install --no-mcp` leaves `.mcp.json` alone. Any other assistant that speaks MCP can use the same server: `./entitas-graph mcp` on stdio.

With the Unity project in `src/cat-caffeine` and a manual install, the block reads:
```md
<!-- entitas-graph:begin -->
## ECS data flow
This is an Entitas project. To find who creates, reads, filters, removes or destroys a component, what a feature
runs and in what order, or how data gets from one system to another, run entitas-graph from this file's folder instead of searching the code:

    ./entitas-graph who-reads <Component>        (Windows cmd or PowerShell: .\entitas-graph.cmd; --help lists every command and option)

Commands: who-creates, who-reads, lifecycle <Component>; systems-of <Feature>; path <A> <B>;
explain <Name>; query "<words>" (the connected subgraph around the matching nodes);
flow <Request|System> (what happens after it: the systems it reaches, each in which frame);
diff --commit <sha> (what one commit changed); diff --ref <branch> (changes since a branch, for reviewing it);
report (= `src/cat-caffeine/entitas-graph-out/GRAPH_REPORT.md`, an overview worth reading once).
Each answer is capped at ~2000 tokens. Never read graph.json: ~1.4 M tokens on a 2000-file project, it is for programs.
Before changing code, open the files an answer names: links marked * and frames are inferred, and DI, scenes and prefabs are not in the graph.
<!-- entitas-graph:end -->
```
