Hooks let you run your own external commands whenever something interesting happens inside Coyote: a turn finishes, a
tool runs, an LLM request fails, an agent completes, and so on. Typical uses are desktop notifications, activity
logging, metrics emission, or kicking off downstream automation.

Hooks are **pure observers**:

- They are **fire-and-forget**. Coyote spawns the command detached and never waits for it to finish before moving on.
- Their **exit status, stdout, and stderr are never read**. A hook cannot change Coyote's output, behavior, or exit
  code, meaning a failing or missing hook is invisible to the session.
- They receive their context via **environment variables** (and, for tool events only, a small
  [payload file](#the-payload-file-tool-events-only)).

```yaml
# config.yaml
hooks:
  turn.completed:
    - name: notify
      command: ./hooks/notify.sh
```

That's the whole feature in one snippet: when a turn completes, Coyote runs `./hooks/notify.sh` with `COYOTE_EVENT`,
`COYOTE_HOOK_NAME`, and friends in its environment.

---

# Quick start

Install the two bundled example hook scripts, then wire one up:

```sh
coyote --install-builtins hooks     # installs notify.sh and log-events.sh into <config-dir>/hooks/
```

```yaml
# config.yaml
hooks:
  turn.completed:
    - name: notify
      command: ./hooks/notify.sh      # desktop notification when a turn finishes
  tool.failed:
    - name: log-events
      command: ./hooks/log-events.sh  # append the event's env snapshot to a log file
```

The examples are **inert until you wire them up**. Installing them changes nothing by itself.

- `notify.sh` posts a desktop notification (`notify-send` on Linux, `osascript` on macOS, falling back to a message on
  the controlling terminal).
- `log-events.sh` appends a timestamped snapshot of every `COYOTE_*` env var to
  `${COYOTE_HOOK_LOG:-/tmp/coyote-hooks.log}`. This is the fastest way to see exactly which events fire and what context 
  each one carries. It filters out `COYOTE_SECRET_*` values.

---

# Configuration

## The `hooks:` map

All scopes share the same shape: an ordered map of **event name -> list of named hooks**, where each hook is a `name`
plus a shell `command`:

```yaml
hooks:
  <event>:
    - name: <hook-name>
      command: <shell command line>
    - name: <another>
      command: <another command line>
```

Multiple hooks on the same event all fire. Unknown event names are ignored.

## The three scopes

| Scope      | Where                                           | Fields                     | Semantics                                                                                                                                     |
|------------|-------------------------------------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Global** | `config.yaml`                                   | `hooks:`                   | In a plain (root) session (REPL, `--headless`, or a one-shot command, with or without a role) **all** global hooks run unconditionally.       |
| **Role**   | role frontmatter                                | `hooks:`                   | Purely **additive** while the role is active, including a role held by a session. Roles have no `global_hooks` field and never gate anything. |
| **Agent**  | agent `config.yaml` or `graph.yaml` (top level) | `hooks:` + `global_hooks:` | The agent's own `hooks:` always apply while the agent runs. Global hooks are **whitelist-only**; see below.                                   |

**Global scope** (`config.yaml`):

```yaml
hooks:
  turn.completed:
    - name: notify
      command: ./hooks/notify.sh
  llm.request.failed:
    - name: alert
      command: curl -s -X POST https://example.com/webhook -d "provider=$COYOTE_LLM_PROVIDER"
```

**Role scope** (frontmatter in `roles/<name>.md`):

```yaml
---
hooks:
  tool.completed:
    - name: tool-log
      command: ./hooks/log-events.sh
---
You are a helpful assistant...
```

**Agent scope** (`agents/<name>/config.yaml`, or the **top level** of `graph.yaml` for graph agents. Hooks can never
be declared per graph node):

```yaml
name: my_agent
hooks:
  agent.completed:
    - name: done-ping
      command: ./hooks/notify.sh
global_hooks:
  - turn.completed.notify        # opt in to a specific global hook: <event>.<name>
```

## `global_hooks`: the agent whitelist

When an agent context is active (a top-level `--agent` run or any spawned sub-agent), global hooks do **not** run by
default. The agent's `global_hooks` list is a strict whitelist of exact `<event>.<name>` entries (e.g.
`turn.completed.notify`):

- An **absent or empty** `global_hooks` means the agent runs **no** global hooks.
- There are **no wildcards**. Each entry names exactly one global hook on exactly one event.
- Entries that don't match any configured global hook are silently inert (logged at debug level).
- The gate applies **recursively down the spawn tree**: every spawned child agent is gated by its *own*
  `global_hooks`, never by its parent's.

This keeps an agent (and everything it spawns) from triggering every-event automation you configured for interactive
use, unless the agent explicitly opts in.

## Firing order and duplicates

For each event, effective hooks run in scope order: **global -> role -> agent**, in definition order within each scope.
Duplicate hook names across scopes are allowed, as they all fire.

## Working directory

Each hook runs with its **defining scope's directory** as the working directory, so the canonical relative form
`./hooks/<script>` always resolves next to the config that declared it:

| Scope                  | Working directory                                                |
|------------------------|------------------------------------------------------------------|
| Global (`config.yaml`) | the Coyote config directory                                      |
| Role frontmatter       | the `roles/` directory (so `./hooks/x.sh` -> `roles/hooks/x.sh`) |
| Agent config/graph     | the agent's directory: `agents/<name>/`                          |

---

# How hooks run

- **Platform shell.** The command line is passed to `sh -c` on Unix and `cmd /C` on Windows (pipes, redirects, and
  `$VARS` work as in that shell).
- **Detached and silent.** Each hook is spawned as its own detached process with stdin, stdout, and stderr all
  connected to the null device. Nothing a hook prints can reach the session.
- **Never read.** Coyote awaits the child only to reap it; the exit status is discarded. Hook failures, including a
  command that fails to spawn at all, are recorded in Coyote's debug log and nowhere else.
- **Ctrl-C-proof.** On Unix each hook runs in its own process group, so a terminal Ctrl-C aimed at Coyote never
  reaches hook children.
- **Orphans by design.** Hook processes deliberately outlive Coyote. On exit paths (session end, final turn) Coyote
  briefly waits for pending hooks to *spawn*, never to finish, so exit hooks still launch.
- **No concurrency cap.** Every matching hook of every event spawns its own process. Wiring an expensive command to a
  chatty event like `llm.request.started` or `tool.started` is your responsibility to rate-limit.
- **Env values are bounded.** Every env value is truncated to 2048 bytes (UTF-8-safe); long error messages arrive
  trimmed.

---

# Event catalog

Every event carries this **base environment**:

| Variable                 | Value                                                                                                        |
|--------------------------|--------------------------------------------------------------------------------------------------------------|
| `COYOTE_EVENT`           | The dotted event name, e.g. `turn.completed`                                                                 |
| `COYOTE_HOOK_NAME`       | The `name:` of the hook being run                                                                            |
| `COYOTE_CONFIG_DIR`      | Coyote's config directory                                                                                    |
| `COYOTE_EVENT_TIMESTAMP` | When the event fired (RFC 3339, UTC)                                                                         |
| `COYOTE_SESSION_ID`      | The session **name**, when a session is active. Re-read at each event; it can change after a save or rename. |
| `COYOTE_AGENT_NAME`      | The active agent's name, when one is present                                                                 |

The 22 events, and the extra variables each one adds:

| Event                   | Fires when                                                                 | Extra env vars                                                                       |
|-------------------------|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `turn.started`          | A user message starts processing (REPL, `--headless`, or one-shot command) | -                                                                                    |
| `turn.completed`        | The turn finished successfully                                             | -                                                                                    |
| `turn.interrupted`      | The turn was cancelled with Ctrl-C                                         | -                                                                                    |
| `turn.failed`           | The turn errored (not a Ctrl-C)                                            | `COYOTE_ERROR`                                                                       |
| `session.started`       | A **new** session is created (resuming an existing session fires nothing)  | -                                                                                    |
| `session.ended`         | The active session is exited                                               | -                                                                                    |
| `session.compressed`    | A session compression **succeeded** (failures fire nothing)                | -                                                                                    |
| `tool.started`          | A tool call begins, after its name and arguments are resolved              | `COYOTE_TOOL_NAME`, `COYOTE_HOOK_PAYLOAD_FILE`                                       |
| `tool.completed`        | The tool returned without error                                            | `COYOTE_TOOL_NAME`, `COYOTE_TOOL_DURATION_MS`, `COYOTE_HOOK_PAYLOAD_FILE`            |
| `tool.failed`           | The tool errored, or the call failed before it could run                   | `COYOTE_TOOL_NAME`, `COYOTE_TOOL_ERROR`, `COYOTE_HOOK_PAYLOAD_FILE`&nbsp;*           |
| `llm.request.started`   | Any LLM request begins                                                     | `COYOTE_LLM_PROVIDER`, `COYOTE_LLM_MODEL`                                            |
| `llm.request.completed` | The request succeeded                                                      | + `COYOTE_LLM_DURATION_MS`                                                           |
| `llm.request.failed`    | The request failed or was aborted                                          | + `COYOTE_LLM_ERROR_KIND`, `COYOTE_LLM_ERROR`, `COYOTE_LLM_STATUS` (api errors only) |
| `agent.started`         | An agent run begins                                                        | `COYOTE_AGENT_ID`                                                                    |
| `agent.completed`       | The agent run finished successfully                                        | `COYOTE_AGENT_ID`                                                                    |
| `agent.failed`          | The agent run failed                                                       | `COYOTE_AGENT_ID`, `COYOTE_AGENT_ERROR`                                              |
| `graph.node.started`    | A graph node begins executing                                              | `COYOTE_NODE_ID`, `COYOTE_NODE_TYPE`                                                 |
| `graph.node.completed`  | The node finished                                                          | + `COYOTE_NODE_DURATION_MS`, `COYOTE_NODE_ROUTE` (when known)                        |
| `graph.node.failed`     | The node failed                                                            | + `COYOTE_NODE_DURATION_MS`, `COYOTE_NODE_ERROR`                                     |
| `job.started`           | A [background job](Background-Jobs) is started                             | `COYOTE_JOB_ID`, `COYOTE_TOOL_NAME`                                                  |
| `job.completed`         | The job finished successfully                                              | `COYOTE_JOB_ID`, `COYOTE_TOOL_NAME`                                                  |
| `job.failed`            | The job failed                                                             | `COYOTE_JOB_ID`, `COYOTE_TOOL_NAME`, `COYOTE_JOB_ERROR`                              |

\* A tool call that fails **before** its arguments are resolved (unknown tool, malformed arguments) fires `tool.failed`
with `COYOTE_TOOL_NAME` and `COYOTE_TOOL_ERROR` but no payload file.

## Turn events

One user message produces **exactly one** `turn.started` and exactly one of `turn.completed`, `turn.interrupted`, or
`turn.failed` at the outer boundary of the REPL, `--headless`, and one-shot command modes. Tool-call rounds,
auto-continue rounds, and compression retries within the turn do **not** re-fire turn events. Ctrl-C wins: an
interrupted turn fires `turn.interrupted` even if an error was also in flight. Sub-agents and graph LLM nodes never
fire `turn.*`. Their traffic shows up under `llm.request.*`, `tool.*`, and `agent.*` instead.

## Tool events

`COYOTE_TOOL_NAME` is the exact tool name as invoked, with prefixes intact: built-ins (`fs_read`), user-interaction
tools (`user__select`), agent tools (`agent__spawn`), and MCP tools (`mcp_invoke_github`, ...). This makes prefix
filtering in a hook script reliable. See the [escalation notification recipe](#recipe-escalation-notifications)
below.

## LLM request events

`llm.request.*` fires for **all** LLM traffic: the main session, spawned sub-agents, and graph llm/structured nodes.
It is deliberately noisier than `turn.*`; use it for request-level metrics and use `turn.*` for message-level
notifications.

On `llm.request.failed`, `COYOTE_LLM_ERROR_KIND` is one of:

- `aborted`: The request was cancelled (e.g. Ctrl-C mid-stream). Note: in the REPL, a Ctrl-C during streaming fires
  `llm.request.failed` with kind `aborted` even though the turn itself recovers with the partial text (and then fires
  `turn.interrupted`).
- `api_error`: The provider returned an error status; `COYOTE_LLM_STATUS` carries the HTTP status code.
- `other`: Anything else (network failures, parse errors, ...).

`COYOTE_LLM_ERROR` carries the error text in every failed case.

## Agent events

The `agent.*` cadence is **one bracket per agent run, never per message**:

- A headless `--agent` run fires `agent.started` once when the run dispatches and exactly one terminal event when it
  ends. Inspection invocations that don't dispatch the agent (e.g. `--info`, `--list-sessions`, macro expansion) fire
  nothing.
- An interactive REPL with a loaded agent fires `agent.started` once when the agent context is entered (startup or
  agent switch) and the terminal event when it is exited (REPL exit or switch away). Per-message granularity is
  `turn.*`'s job.
- Spawned sub-agents fire their own bracket, with `COYOTE_AGENT_ID` set to the spawn id (e.g. `agent_explore_a1b2c3`).
  Top-level runs synthesize an id of the form `top-<agent-name>-<nonce>`.
- In a graph, an agent node's failure fires `agent.failed` **even when a declared fallback absorbs the failure** and
  the node itself completes. Observers see the real failure; the node's `graph.node.completed` then reflects the
  fallback route.
- There are no separate `graph.started`/`graph.completed` events: a top-level graph-agent run is bracketed by
  `agent.*` like any other agent.

## Graph node events

Graph nodes in a parallel super-step fire `graph.node.*` concurrently, expect interleaving. `COYOTE_NODE_TYPE` is the
node's type (`llm`, `agent`, `tool`, `end`, ...), and `COYOTE_NODE_ROUTE` on `graph.node.completed` names the route
taken out of the node, when one was decided.

---

# The payload file (tool events only)

`tool.*` events expose the tool call's arguments through `COYOTE_HOOK_PAYLOAD_FILE`: the path to a temporary JSON file
containing **exactly the tool's arguments object** (flat JSON, the same object the tool itself received). Contract:

- **Tool events only.** No other event writes a payload file; everything else is env-vars-only.
- **One file per hook invocation**, created fresh with owner-only permissions (`0600` on Unix) and a random nonce in
  the filename.
- **Read-only.** Treat it as such. It is **deleted** (best-effort) as soon as your hook process exits. Copy the
  content out if you need it afterwards.
- If the file cannot be written, the hook still runs, just without `COYOTE_HOOK_PAYLOAD_FILE` set. Scripts should
  guard on the variable's presence.

```sh
# inside a tool.* hook
[ -n "${COYOTE_HOOK_PAYLOAD_FILE:-}" ] && jq . "$COYOTE_HOOK_PAYLOAD_FILE" >> /tmp/tool-args.log
```

---

# Recipes

## Recipe: escalation notifications

When you run Coyote unattended (or just in another tmux window), the moment it needs *you* is when a `user__*` tool
fires: a question, a confirmation, an option select. Hook `tool.started` and filter on the tool-name prefix:

```yaml
# config.yaml
hooks:
  tool.started:
    - name: escalation-ping
      command: ./hooks/escalation-ping.sh
```

```sh
#!/usr/bin/env bash
# hooks/escalation-ping.sh — notify only when coyote is asking the user something
case "${COYOTE_TOOL_NAME:-}" in
  user__*) notify-send "coyote needs input" "${COYOTE_TOOL_NAME}" ;;
esac
```

Because `COYOTE_TOOL_NAME` keeps prefixes intact, the same pattern works for MCP tools (`mcp_*`), agent spawns
(`agent__*`), or any other family you care about.

## Recipe: debugging your hooks

Hooks are silent by design. Coyote discards their output. To see what a hook is doing, pipe to a file yourself:

```yaml
hooks:
  turn.completed:
    - name: my-hook
      command: ./hooks/my-hook.sh >> /tmp/my-hooks.log 2>&1
```

Or wire up the bundled `log-events.sh` on the event you're investigating: it dumps every `COYOTE_*` variable
(excluding `COYOTE_SECRET_*`) per event to `${COYOTE_HOOK_LOG:-/tmp/coyote-hooks.log}`, creating the log with
owner-only permissions.

Spawn failures (bad command, missing script, permissions) appear in Coyote's debug log
(`coyote --tail-logs`, with the log level set to `DEBUG`. See [Environment Variables](Environment-Variables#logging-related-variables)).

---

# Built-in example hooks

`coyote --install-builtins hooks` (REPL: `.install hooks`) installs the two example scripts into `<config-dir>/hooks/`
(override the directory with `COYOTE_HOOKS_DIR`; note that relative global-hook commands still resolve against the
config directory, and Coyote warns about the mismatch at install time). The scripts are installed executable (`0755`)
and are overwritten on a forced reinstall. Treat them as Coyote-owned; copy before customizing. Files you created
yourself in `hooks/` are never touched by the installer.

---

# Hooks in bundles

[Bundles](Bundles) can ship hook *scripts*, and can wire hooks into the agents and roles they ship:

- A top-level `hooks/` directory in a bundle installs into your `hooks/` directory (tracked as the `hooks` category;
  installable alone with `--filter hooks`).
- `agents/<name>/hooks/` and `roles/hooks/` ride along with the `agents` and `roles` categories, landing next to the
  configs whose relative `./hooks/...` commands reference them.
- Bundled **agent** configs may declare `hooks:`/`global_hooks:`, and bundled **role** frontmatter may declare
  `hooks:`. Those run whenever you use that agent or role.
- Bundles can **not** modify your global `hooks:` wiring. There is no bundle merging into `config.yaml`. Global hook
  wiring is exclusively user-authored; a bundle README may suggest a snippet to paste, and pasting it is exactly the
  trust decision it looks like.
- For visibility, the installer prints one line per hook script it plans to write
  (`bundle defines hook script: hooks/notify.sh`). There is no approval prompt. Teview bundles before installing
  them.
- `hooks` is a reserved bundle name (like the other asset categories).

---

# Security and trust

A hook is an **arbitrary command executed with Coyote's inherited environment**, on every firing of its event.
Concretely:

- Installing a bundle (or using an agent or role) that defines hooks means trusting its author with command
  execution on your machine.
- Event context can include model-influenced values (tool names, error text). The bundled `notify.sh` shows the
  defensive pattern: sanitize anything you interpolate into another interpreter.
- Hook env snapshots can contain whatever Coyote's process environment contains. If you log them, filter. The
  bundled `log-events.sh` excludes `COYOTE_SECRET_*` by default.

## What hooks deliberately do not do

These are design decisions, not gaps:

1. **No general payload files.** The temp JSON file carries **tool arguments only**, on `tool.*` events only. All
   other event context is delivered as environment variables. There is no per-event JSON bundle of general context.
2. **No bundle merging into `config.yaml`.** Bundles ship hook scripts plus agent/role-scoped wiring only. Nothing a
   bundle installs can silently add commands that execute in every session; global wiring is always your edit.
3. **No LLM request/response body exposure.** `llm.request.*` carries metadata only (provider, model, duration,
   error). Request/response bodies embed system prompts and memory, which is an exfiltration surface, and are far too 
   large for the hot path.
4. **No runtime influence, ever.** Hook results are never read; nothing blocks on a hook; there are no tool shims.

Also currently out of scope: session-scoped hooks, per-graph-node hooks, whitelist wildcards, and hook concurrency
caps.

## Windows notes

Hooks run via `cmd /C`. Executable-bit handling is Unix-only; on Windows, make sure the command line itself is
runnable (e.g. `bash hooks\notify.sh` if you rely on shell scripts).
