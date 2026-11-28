Coyote can maintain a **persistent memory file system** that survives across sessions. Memory captures cross-session 
facts about you, your project, and your preferences, complementing [Sessions](Sessions) (which handle 
within-conversation state) and [Skills](Skills) (which are static knowledge packs).

## Quick Start

The fastest path is the bootstrap command:

```bash
# Workspace memory (per-project)
cd /path/to/your/project
coyote --init-memory workspace
# -> creates <git_root>/.coyote/memory/MEMORY.md with a skeleton (falls back to the
#   current directory outside a git repo) and appends .coyote/memory/ to .gitignore

# Global memory (per-user, applies everywhere)
coyote --init-memory global
# -> creates <config_dir>/memory/MEMORY.md
```

Then edit the index with anything you want the LLM to remember:

```markdown
# Workspace Memory Index

This project is a Rust CLI tool. I prefer terse responses and concrete code examples.
```

Run coyote in that directory and the memory content is injected into every system prompt automatically. The LLM will see and use the `memory__*` tools to update it over time (when function calling is on).

> Memory is **opt-in by file presence** for the read path. If no marker exists on disk, no workspace memory is injected and global memory is loaded only if the global marker exists. `--init-memory` is the explicit consent signal.

> **Write-side exception:** if the LLM calls `memory__write(scope=workspace)` and no marker exists, coyote auto-bootstraps a structured layout at the git root (and adds `.coyote/memory/` to `.gitignore`), or, outside a git repo, under a `.coyote` directory in the current directory. See [Workspace Auto-Bootstrap](#workspace-auto-bootstrap) below. With neither, the write fails with a hint to run `coyote --init-memory workspace`.

> **Re-running is safe.** `--init-memory` refuses to overwrite an existing marker: it prints `Memory marker already exists at '<path>'.` and exits without touching the file. Useful in setup scripts.

## How It Works

Memory has two scopes:

- **Global** (user-level): `~/.config/coyote/memory/` - facts about you that apply everywhere
- **Workspace** (project-level): `<workspace>/.coyote/memory/`

Memory is **opt-in by workspace**: coyote walks up from your current directory looking for a
`.coyote/memory/MEMORY.md` marker. If none is found, no workspace memory is loaded. Global memory is loaded if it
exists. A root-level `COYOTE.md` is **not** a memory marker; it is [workspace instructions](Workspace-Instructions).

### Workspace Auto-Bootstrap

If the LLM tries to write workspace memory and no marker exists in any ancestor, coyote looks for a place to create it,
in this order:

1. **Git root found** (ancestor contains a `.git` directory or file, worktrees and submodules included): coyote creates 
  `<git_root>/.coyote/memory/MEMORY.md` with an empty index, appends `.coyote/memory/` to `<git_root>/.gitignore` 
  (idempotent; no duplicate if you already have it, including the trailing-slash-less form), and emits a `WARN`-level 
  log line so you know it happened. The write then proceeds.
2. **A `.coyote` directory in the current directory**: coyote creates `.coyote/memory/MEMORY.md` there, with the same
   `WARN` line and no `.gitignore` change. Only the current directory counts; a `.coyote` in a parent does not.
3. **Neither**: the write fails with an error pointing you at `coyote --init-memory workspace`.

The rationale: if you're in a git repo, the natural anchor for workspace-wide memory is the repo root, and the 
gitignore entry keeps the LLM's drill files out of version control by default. Outside a git repo, a `.coyote`
directory you created yourself (the same one that holds workspace sessions and MCP config) marks the workspace. With
neither, the location is ambiguous, so coyote requires explicit consent via `--init-memory`.

`coyote --init-memory workspace` follows the same anchor: the git root if there is one, otherwise the current
directory, creating `.coyote/` when it does not exist yet. It only touches `.gitignore` inside a git repo.

This only affects the write path. The read path remains opt-in: until a marker exists, no workspace memory is injected.

## Two Halves: Read and Write

Memory has two independent halves:

| Half      | Requires                 | Behavior                                                        |
|-----------|--------------------------|-----------------------------------------------------------------|
| **Read**  | Nothing                  | Memory content is injected into the system prompt every session |
| **Write** | Function calling support | The LLM uses `memory__*` tools to curate memory autonomously    |

If your model lacks function calling, memory degrades to read-only: you maintain the files manually, the LLM sees them. 
In read-only mode coyote injects all known drill files (up to the without-tools cap) so the model has full context 
without needing tools.

## Structured Mode

Workspace memory always uses the structured layout:

```
<workspace>/.coyote/memory/
|-- MEMORY.md            # index (always injected)
|-- project_compliance.md
|-- feedback_terse.md
`-- reference_dashboards.md
```

Each drill file has YAML frontmatter:

```markdown
---
name: project_compliance
description: Compliance constraints driving the auth rewrite
type: project
created: 2026-05-12
updated: 2026-07-03
---

We must store session tokens server-side per the 2026 audit. ...
```

`created` and `updated` are stamped automatically by `memory__write` (creation date is preserved across overwrites). 
Two more optional fields track staleness:

- `superseded_by: <name>` - this memory has been replaced by another drill file
- `expires: YYYY-MM-DD` - this memory stops being true after a known date (e.g. an API freeze window)

Both are settable via optional arguments to `memory__write`, and `memory__lint` flags superseded and expired files so 
the LLM (or you) can clean them up.

`MEMORY.md` is what gets injected on every prompt. It serves two purposes:
1. **An index** of available drill files (one line per file: name + description)
2. **A home for universal facts** the LLM should always see (user identity, hard rules, binding feedback)

Drill files are fetched on demand by the LLM via `memory__read`. Keep them focused; for facts that should always be 
visible, write them directly in `MEMORY.md` instead.

## Memory Types

| Type        | Purpose                                           | Example                                        |
|-------------|---------------------------------------------------|------------------------------------------------|
| `user`      | Persistent facts about you                        | "Senior Rust dev, terse responses preferred"   |
| `feedback`  | Past corrections that should bind future behavior | "Never use `as any`; got burned in incident X" |
| `project`   | Workspace-specific facts                          | "API freeze begins 2026-03-05"                 |
| `reference` | Pointers to external systems                      | "Bugs tracked in Linear project INGEST"        |
| `run-state` | State of one run that should not outlive it       | "Round 3 of the review: session ids, next step" |

The first four types are informational: coyote does not change behavior based on them. `run-state` is the exception. A 
`run-state` file written without `expires` gets `expires` set to today plus `memory_run_state_ttl_days` (default 14), 
and an expired file drops out of injection and `memory__list`. An unknown `type:` value loads and is kept as written.

## Tools

When function calling is enabled, coyote exposes:

- `memory__read(name)`: read a specific drill file by its slug
- `memory__write(name, description, content, scope, type, superseded_by?, expires?)`: create or replace a drill file 
  (`scope`: `global` | `workspace`). Timestamps are stamped automatically; the response reports whether an existing 
  file was replaced (and its previous description) so accidental overwrites are visible. The write is refused when 
  `name` is not a slug (lowercase letters, digits, hyphens and underscores, starting with a letter or digit, at most 
  64 chars), when `description` is longer than 160 chars or spans more than one line, when `content` exceeds 4,000 
  chars, or when `expires` is not a `YYYY-MM-DD` date. Writing `<base>-r<N>` marks every older `<base>-r<M>` in the 
  same scope `superseded_by` the new round unless `memory_round_chains: keep` is set.
- `memory__rename(name, new_name, scope)`: rename a drill file. Its `MEMORY.md` entry and every `[[wikilink]]` to it 
  in other memory files are rewritten automatically.
- `memory__delete(name, scope)`: delete a drill file and remove its `MEMORY.md` entry. Reports any `[[wikilinks]]` in 
  other files left dangling by the deletion.
- `memory__list()`: see all known drill files with metadata
- `memory__lint()`: health-check (orphans, broken `[[wikilinks]]`, oversized files >2K chars, stale files that are 
  superseded or expired, and index descriptions that drifted from the file's own `description:`)

The LLM is instructed to update `MEMORY.md` whenever it writes a new file. One silent promotion can happen on a 
`memory__write(scope=workspace)`:

- **None -> structured**: if no marker exists anywhere, coyote auto-bootstraps at the git root, or under a `.coyote`
  directory in the current directory. See [Workspace Auto-Bootstrap](#workspace-auto-bootstrap).

## Toggles

Memory can be disabled at multiple levels (most specific wins):

1. **CLI flag**: `coyote --no-memory ...` (per-invocation; sets `false` at the app layer)
2. **Graph agents**: memory is always off
3. **Agent config**: `memory: false` in the agent's `config.yaml`
4. **Session**: `memory: false` in the saved session frontmatter (also settable via the session's `set_memory` API)
5. **Role config**: `memory: false` in role frontmatter
6. **AppConfig**: `memory: false` in global config
7. **Workspace presence** (read side): absence of `.coyote/memory/`. On the write side, 
   `memory__write(scope=workspace)` can auto-create `.coyote/memory/` inside a git repo or an existing `.coyote`
   directory (see [Workspace Auto-Bootstrap](#workspace-auto-bootstrap) for more information).

Resolution cascade for the boolean flag: **agent > session > role > app**, with the first explicit value winning. 
No value means "no opinion, defer to next layer." If the flag resolves to true but no memory exists on disk anywhere, 
memory stays off (no empty injection).

## Caps

Two config keys control how much memory content is injected:

| Key                | Default      | What it bounds                                                                      |
|--------------------|--------------|-------------------------------------------------------------------------------------|
| `memory_facts_cap` | 4,000 chars  | The injected `MEMORY.md` section: facts first, then the drill-file catalogue         |
| `memory_drill_cap` | 12,000 chars | Drill-file bodies appended when function calling is off; the section counts against it |

The old names `memory_cap_with_tools` and `memory_cap_without_tools` still load as aliases.

The injected block has two parts. `<facts>` holds every `MEMORY.md` line that is not a catalogue entry (headings, 
always-on rules, prose), workspace first, then global. `<catalogue>` holds the `- [[slug]]: description` lines, in the 
same scope order. When the two together exceed `memory_facts_cap`, coyote keeps whole lines from the front until the 
next line would not fit, so the facts survive and the catalogue is what gets cut; a comment after the block says how 
many lines and chars were omitted and points at `memory__lint`. If even the first line is longer than the cap, the 
first cap characters of it are kept.

When function calling is off, drill files are appended alphabetically after the section until `memory_drill_cap` 
minus the section's size is exhausted; a truncation marker names how many files were left out.

The first injection in a process writes one line to the log (never to the terminal) saying how many fact and catalogue chars 
went in under which cap, or how much was cut. Raise `memory_facts_cap` or prune the index to inject more; an 
unbounded index would otherwise ride into every prompt of every session and agent that injects memory.

Per-file limits are separate from the injection caps: a drill file body is at most 4,000 chars and its index 
description at most 160 chars, both enforced by `memory__write`.

## When NOT to Use Memory

- **One-shot prompts**: no recurring context, memory is overhead
- **Privacy-sensitive sessions**: memory persists on disk in plaintext
- **Throwaway scripts using coyote as a library**: the script is the context

For session-specific suppression without changing config, use `--no-memory` or set `memory: false` on a Session before 
saving it.

## Comparison

|             | Memory              | [Sessions](Sessions) | [Skills](Skills) | [RAG](RAG)         | [Vault](Vault) |
|-------------|---------------------|----------------------|------------------|--------------------|----------------|
| Scope       | Cross-session facts | One conversation     | Knowledge packs  | Document retrieval | Secrets        |
| Lifecycle   | Evolves over time   | Per-conversation     | Static, curated  | Indexed, retrieved | Long-lived     |
| Encrypted   | No (plaintext)      | No                   | No               | No                 | Yes            |
| LLM writes? | Yes (with tools)    | No                   | No               | No                 | No             |

## Privacy & Security

Memory files are **plaintext markdown on disk**. Anything you (or the LLM) writes there is readable to anyone with 
access to your home directory.

**Never store secrets in memory.** Use [Vault](Vault) for credentials and API keys. The default memory instructions 
explicitly tell the LLM not to write secrets, but treat that as a defense-in-depth measure, not a guarantee.

## See Also

- [Workspace Instructions](Workspace-Instructions): human-curated project instructions (`COYOTE.md`/`AGENTS.md`/`CLAUDE.md`/`GEMINI.md`/etc.)
- [Sessions](Sessions): per-conversation state
- [Skills](Skills): modular knowledge packs
- [Roles](Roles): model behavior customization (supports `memory: false`)
- [RAG](RAG): document retrieval (complementary, not redundant)
- [Vault](Vault): encrypted secret storage
