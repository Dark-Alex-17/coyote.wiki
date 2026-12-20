By default, Coyote does not send back all previous messages in a conversation to the model. This means that each time you 
query a model, it's essentially a one-off. However, Coyote does support chat-like conversations with LLMs via its 
`sessions` mechanism.

Sessions in Coyote enable the familiar conversational interactions with LLMs. This means you can reference previous 
answers and ask follow-up questions and the model will know what you're referring to.

Sessions can be temporary, or can be saved so you can continue conversations at a later time.

> Sessions persist *one conversation*. For facts that should survive across all sessions (e.g., user preferences, 
> project constraints, accumulated feedback), see [Memory](Memory).

Saved sessions are stored in the `sessions` subdirectory of the Coyote configuration directory (agent sessions live 
under `agents/<agent-name>/sessions` instead). The location of the `sessions` directory varies by system, so you can 
use the following command to find the `sessions` directory if you need it:

```shell
coyote --info | grep 'sessions_dir' | awk '{print $2}'
```

Sessions can also be saved into the current workspace instead of the global configuration directory; see 
[Workspace Sessions](#workspace-sessions) below.

# Workspace Sessions

In addition to the global `sessions` directory, Coyote reads and writes sessions local to the current working 
directory, mirroring the layout of the global configuration directory under `.coyote/`:

```
<project-root>/
`-- .coyote/
    |-- sessions/
    |   `-- <name>.yaml                 # workspace session (no agent)
    `-- agents/
        `-- <agent-name>/
            `-- sessions/
                `-- <name>.yaml         # workspace session for that agent
```

This works the same way as [workspace-local MCP servers](MCP-Servers#workspace-local-mcp-servers), 
[skills](Skills#workspace-local-skills), and [macros](Macros#workspace-macros): the workspace is the current working 
directory (Coyote does not walk up to a git root), and the `.coyote/` directory name follows 
`COYOTE_WORKSPACE_CONFIG_DIR` (see [Environment Variables](Environment-Variables)). The `COYOTE_SESSIONS_DIR` override 
only affects the *global* sessions directory.

## Scope

Every session has a **scope**: `global` or `workspace`. The scope is recorded when a session is loaded and is shown as 
the `scope` line of `.info session`. It is not written into the session file itself; the file format is identical in 
both locations.

- **Loading** (`.session <name>`, `--session <name>`, `.agent <name> <session>`): if `<name>` exists in the workspace, 
  the workspace copy is loaded and **shadows** any global session of the same name. Otherwise the global copy is 
  loaded. A name that exists nowhere creates a new **global** session.
- **Saving**: `.save session` with no flag re-saves the session wherever it currently lives. The same is true of 
  auto-save on exit (`save_session: true`), so a workspace session stays in the workspace for its whole lifetime.
- **Re-homing**: `.save session [name] --workspace` or `.save session [name] --global` saves the session into the given 
  scope and moves the live session there, so every subsequent save, auto-save, and `.fork` follows the new scope. The 
  file in the old scope is left in place. If the file you just saved is shadowed by a same-named session in the other 
  scope, Coyote prints a warning telling you which copy `.session <name>` will load.
- **Forking**: `.fork [name]` creates the fork in the same scope as the session being forked. Fork names must be 
  unused in *both* scopes.
- **Temporary sessions** are always global. To keep one in the workspace, name it first: 
  `.save session <name> --workspace`.

## Listing and completion

- `.list sessions` shows one row per session file with its `scope`; a global session hidden behind a workspace twin is 
  marked `shadowed`.
- `--list-sessions` (CLI) prints the merged, de-duplicated names across both scopes, one per line.
- <kbd>Tab</kbd> completion for `.session`, `.agent <name>`, and the `--session` CLI flag offers sessions from both 
  scopes, labeled `workspace` or `global`. Completion for `.save session` offers the `--workspace` and `--global` flags.
  For a [graph agent](Graph-Agents) the session names are offered only when its `graph.yaml` carries a `session:`
  block; a graph agent without the block holds no session (see [Graph Agents > Sessions](Graph-Agents#sessions)).
- `.delete session` lists both copies of a twin separately (`<name> (workspace)` / `<name> (global)`) so you can pick 
  exactly which file to remove.

## Things to keep in mind

> **Workspace sessions live inside your working directory.** A session file contains the full conversation, including tool 
> output and any data you pasted. Coyote does not modify your `.gitignore` if you're in a git repository; add
> `.coyote/sessions/` (and `.coyote/agents/*/sessions/`) yourself if the project is shared.

> **Session names come from the repository when the working directory is a git repository.** Because workspace session
> files can be committed, a checked-out project can ship sessions that shadow your own global sessions of the same name.
> `.info session` always tells you which scope the active session came from.

# Usage
When you use a session in Coyote, you can either persist it or discard it once you're done. Sessions you discard are then
just considered 'temporary' sessions.

![Persistent session in the TUI](./images/sessions/tui-sessions.gif)

In the [REPL](REPL):

![Persistent Session Example](./images/sessions/sessions-example.gif)

Sessions you persist and then load again later will inherit the same configuration as was used during the last usage of 
that session. That is to say, if you had certain tools or MCP servers enabled when you were last in that session, they 
will be available again when you continue that session. A session a [graph agent](Graph-Agents) engages under a
`session:` block whose `chat.agent` names a config agent also records that chat agent's name, its variables and its
rendered system prompt in the session yaml (`chat_agent`, `chat_agent_variables`, `chat_agent_instructions`); see
[Graph Agents > Sessions](Graph-Agents#handing-chat-turns-to-a-config-agent).

## The sessions pop-up
In the [TUI](TUI#pop-ups), `.session` on its own (or `Alt+O`, then `s`) opens the sessions pop-up. It lists your saved
sessions with their [scope](#scope), the agent they belong to and how long ago they changed, grouped into `Today`,
`This week` and `Older` (`s` sorts them by name instead, and back). A `+ Start a temporary session` row comes first,
and the session you are in is marked. The details pane shows the session's file, scope, agent and age; for the session
you are in, its messages, tokens, cost and role.

![The sessions pop-up in the TUI](./images/sessions/tui-sessions-popup.gif)

| Key     | Action                                                                 | Same as                                    |
|---------|------------------------------------------------------------------------|--------------------------------------------|
| `Enter` | Close the pop-up and open the session, or start a temporary one        | `.session <name>`, `.agent <agent> <name>` |
| `n`     | Start a named session: type its name                                   | `.session <name>`                          |
| `x`     | Exit the session you are in                                            | `.exit session`                            |
| `D`     | Delete the session, after a dialog                                     |                                            |
| `c`     | Put the highlighted row's line in the composer without running it      |                                            |
| `s`     | Sort by name or by last change                                         |                                            |

Inside a session, `Enter` and `n` are off until you leave it with `x`, and the session you are in can't be deleted. A
global session hidden by a workspace session of the same name can't be opened from here. Opening, starting and
exiting wait while a turn runs (`Wait for the reply to finish`); deleting a session only removes its file, so it
works during a turn too.

# Auto-Saved Sessions

When `save_session` is set to `true` and you don't provide an explicit session name (i.e., you're in a temporary 
session), Coyote will automatically save your session when you exit. These auto-saved sessions behave differently from 
manually saved sessions in a few important ways.

A named session under `save_session: true` is written more often. Once it has a file on disk (you loaded it with 
`.session <name>` or saved it once with `.save session`), Coyote writes it back to that file after every completed or 
interrupted turn and after every tool-loop checkpoint (the point mid-turn where a long run of tool calls is committed 
to the session so it can be compressed), as well as on exit, so a crash loses at most the turn in flight. A temporary 
session has no file until you exit, so it is written once, on exit, under `_/` as described below. A session started 
with `.session <new-name>` has no file either until its first `.save session` or exit, so its per-turn writes begin 
after that. A failed per-turn write is logged and retried on exit, where the error is reported.

## How Auto-Save Works

When you exit a temporary session with `save_session: true`, Coyote:

1. Saves the session to a `_/` subdirectory inside the sessions directory (e.g., 
   `~/.config/coyote/sessions/_/`).
2. Generates a timestamped filename in the format `YYYYMMDDTHHmmSS` (e.g., `20260508T120838`).
3. If an auto-generated name is available (see [Auto-Naming](#auto-naming) below), it is appended to the timestamp
   (e.g., `20260508T120838-discuss-rust-error-handling.yaml`).

For agent sessions, auto-saved sessions are stored in the agent's own session directory under `_/` (e.g., 
`~/.config/coyote/agents/<agent-name>/sessions/_/`). For a [workspace session](#workspace-sessions), the `_/` 
subdirectory is created inside the workspace sessions directory instead.

## Auto-Naming

When `save_session: true` is set and you send your first message in a temporary session, Coyote will use the LLM to 
automatically generate a short descriptive name for the session based on the initial exchange. This name is appended to 
the timestamp in the filename, making it easier to identify sessions later.

You can view the auto-generated name for the current session with `.info session` under the `autoname` field.

## Finding Auto-Saved Sessions

Auto-saved sessions are stored separately from manually named sessions. This means they won't appear in the default 
session list:

- **`--list-sessions` (CLI)**: Does **not** include auto-saved sessions.
- **`.session` + <kbd>Tab</kbd> (REPL)**: Does **not** show auto-saved sessions in completions.

To access auto-saved sessions, prefix your query with `_/`:

- **`.session _/` + <kbd>Tab</kbd> (REPL)**: **Will** show auto-saved sessions in completions, since Coyote looks in the 
  `_/` subdirectory when it sees this prefix. Both the workspace and the global `_/` directories are searched, and each 
  completion is labeled with its scope.
- **`.session _/<name>` (REPL)**: Loads a specific auto-saved session. For example: 
  `.session _/20260508T120838-discuss-rust-error-handling`.

When you load an auto-saved session this way, it is treated as a temporary session again, meaning the session name resets to 
`temp` internally. If auto-naming had previously generated a name, it will be restored so that subsequent saves continue 
to use it.

## One-Time Save Override

You can force a single session to be saved regardless of the global `save_session` setting by using the `--save-session`
CLI flag:

```shell
coyote --session --save-session "What is Rust?"
```

This overrides the configured `save_session` value for that one invocation only, and the session will auto-save to the 
`_/` subdirectory just like it would with `save_session: true`.

## Save Behavior Summary

The following table summarizes what happens when you exit a session, depending on the `save_session` setting and the 
session type:

| `save_session` | Session Type       | Mode | Behavior                                                                                 |
|----------------|--------------------|------|------------------------------------------------------------------------------------------|
| `true`         | Named session      | Any  | Auto-saves to `<sessions_dir>/<name>.yaml` on exit, and after every completed or interrupted turn and tool-loop checkpoint once that file exists |
| `true`         | Temporary (`temp`) | Any  | Auto-saves to `<sessions_dir>/_/<timestamp>[-autoname].yaml`                             |
| `false`        | Any                | Any  | Never saves                                                                              |
| `null`         | Any                | REPL | Prompts "Save session?" (if you say yes with a temp session, you'll be asked for a name) |
| `null`         | Any                | CLI  | Does not save                                                                            |

The setting that counts is the session's own `save_session` (set with `.set save_session` inside the session) when it
has one, otherwise the global value, read again at every save. `.set save_session null` inside a session goes back to
following the global value. Sessions saved by older versions may carry their own value in the file, which keeps
winning until you change it.

Reading or dismissing a [notification](TUI#notifications), or the session's mesh address being recorded, is saved with
the session but never counts as a change on its own: it never brings up the "Save session?" question and never
creates a new session file. It is written into a session that already has a file, unless saving is off.

# Configuration
Session behavior can be configured from the global Coyote configuration file. The location of this file varies between 
systems so you can use the following command to locate it on your system:

```shell
coyote --info | grep '^config_file' | awk '{print $2}'
```

The following settings are available to customize the default behavior of sessions globally:

| Setting                  | Description                                                                                                                                                                                                                                                                                                                                                            |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `save_session`           | Controls the persistence of the session. <br><ul><li>If `true`, changes auto-save: a named session that already has a file is written after every completed or interrupted turn and tool-loop checkpoint as well as on exit, and a temporary session is written once on exit under `_/`.</li> <li>If `false`, then any time you're in a session, changes will not auto-save unless explicitly specified otherwise.</li><li>If `null`, Coyote asks "Save session?" on exit from a changed session in the REPL or TUI.</li></ul> A session's own `save_session` wins over this; a session without one follows it. |
| `compression_threshold`  | Defines the token count threshold at which Coyote will compress the session to save on the context length                                                                                                                                                                                                                                                                |
| `compression_safety_valve` | Fraction of the model's input window (default `0.8`) at which compression is forced regardless of `compression_threshold`. Compared against the larger of Coyote's local token estimate and the prompt-token count the provider reported for the last request. Global only; agents cannot override it.                                                                 |
| `summarization_prompt`   | This is the prompt that is used to compress the session up to a given point when compression is triggered                                                                                                                                                                                                                                                              |
| `summary_context_prompt` | This is the prompt that's used to add the summarized conversation generated by the `summarization_prompt` as context to the model                                                                                                                                                                                                                                      |
| `compression_keep_last`  | Upper bound on the number of most recent messages kept word-for-word after compression. The kept tail always starts at a user message and is also limited by a token budget (the smaller of half the threshold and a quarter of the safety-valve limit), so fewer messages may survive. Earlier messages are folded into the summary. `0` (the default) keeps nothing. |
| `compression_model`      | Model to use for the compression (summarization) LLM call (e.g. `openai:gpt-4o-mini`), letting you use a cheaper/faster model than the session's current model. If the specified model fails (unknown model, API error, or timeout), Coyote prints a warning and falls back to the session's current model. `null` (the default) uses the session's current model. Agents can override this per-agent via `compression_model` in their `config.yaml`.       |
| `max_tool_result_chars`  | Caps the number of characters from any single tool result forwarded to the model. Results that exceed this limit are truncated and a notice is prepended. Useful for preventing large tool outputs from consuming context. `null` (the default) disables the cap.                                                                                                       |
| `child_sessions`         | Whether agents spawned from this process get a persisted [child session](#child-sessions) of their own. `null` (the default) turns it on. `false` turns it off everywhere: the parent session gets no `uid`, no child file is written, and every spawn result carries `session_id: null`. An agent's own `config.yaml` can carry `child_sessions: false` to opt itself out when it is spawned (its own children still consult their own config), but an agent can never re-enable what this setting turned off. `dry_run: true` forces it off. A spawn-time setting: it cannot be changed with `.set`. |

See [Session Compression](Session-Compression) for how compression works and how to tune it.

## Per-Session Settings
In addition to the global settings above, individual sessions can override the following settings. These can be set
at runtime using the `.set` command or configured in the session's YAML file:

| Setting                    | Default                                 | Description                                                                                                                     |
|----------------------------|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `model`                    | Active model at session creation        | The model used for this session. Changed via `.model` in the REPL; persisted in the session YAML.                              |
| `temperature`              | Global `temperature` value              | Model temperature for this session.                                                                                             |
| `top_p`                    | Global `top_p` value                    | Model top-p for this session.                                                                                                   |
| `reasoning_effort`         | Global `reasoning_effort` value         | Reasoning effort level for models that support it (e.g. `low`, `medium`, `high`). Only valid when the active model declares `reasoning_levels`. |
| `enabled_tools`            | Global `enabled_tools` value            | Tools enabled for this session. Accepts a comma-separated string (e.g. `fs_ls,fs_cat`) or `all`.                               |
| `enabled_mcp_servers`      | Global `enabled_mcp_servers` value      | MCP servers enabled for this session. Accepts a comma-separated string (e.g. `atlassian,slack`) or `all`.                         |
| `mcp_server_additions`     | None                                    | Agent sessions only: MCP servers added with `.mcp enable` on top of the agent's `mcp_servers`, saved with the session. Accepts a YAML list or a comma-separated string. Under such an agent the servers that run are the agent's current `mcp_servers` plus this list; the session's `enabled_mcp_servers` is not used to pick them. See [Adding MCP Servers to an Agent at Runtime](MCP-Servers#adding-mcp-servers-to-an-agent-at-runtime). |
| `mcp_tools`                | None (not inherited from the role)      | Per-server MCP tool whitelists for this session, set via `.set mcp_tools.<server> <patterns>` and persisted in the session YAML. The role's `mcp_tools` map is **not** copied into the session; it applies as its own layer. See [Restricting MCP Tools](MCP-Servers#restricting-mcp-tools-tool-whitelists). |
| `auto_continue`            | Global `auto_continue` value            | Enable the [Todo System](TODO-System) auto-continuation for this session. Overrides global and role settings.                   |
| `max_auto_continues`       | Global `max_auto_continues` value       | Maximum number of automatic continuations before stopping. Overrides global and role settings.                                  |
| `inject_todo_instructions` | Global `inject_todo_instructions` value | Inject default todo tool usage instructions into the system prompt. Overrides global and role settings.                         |
| `continuation_prompt`      | Global `continuation_prompt` value      | Custom prompt used when auto-continuing. Overrides global and role settings.                                                    |
| `compression_keep_last`    | Global `compression_keep_last` value    | Upper bound on messages kept verbatim by [compression](Session-Compression). Set via `.set compression_keep_last N` while in a session; persisted in the session YAML. `.set compression_keep_last null` clears the override. |
| `skills_enabled`           | Global `skills_enabled` value           | Master switch for [skills](Skills) in this session. `.set skills_enabled null` clears the session override.                     |
| `enabled_skills`           | Inherited via the skill cascade         | The active [skills](Skills) for this session. Accepts either a YAML list or a comma-separated string in the saved session YAML. |
| `inject_skill_instructions`| Global `inject_skill_instructions` value| Whether to inject the skill-discovery hint into the session's system prompt.                                                    |
| `skill_instructions`       | Global `skill_instructions` value       | Custom text for the skill-discovery hint. `null` to reset to the built-in default.                                              |

For more information on the Todo System, see the [Todo System documentation](TODO-System).

# Child Sessions

Every agent spawned with `agent__spawn`, and every task the queue dispatches on its own (`agent__task_create` through
`agent__task_complete`), runs under a persisted **child session**. The spawn result carries the child's `session_id`,
and a later `agent__spawn` with that id wakes the child with its full transcript and the new prompt appended. The tool
surface and the refusals are described under [Resuming a child](Agents#resuming-a-child) on the Agents page; the
`child_sessions` setting above turns the feature off.

## Layout

Every spawning process owns a root directory under `<cache dir>/sessions/`. A spawner whose session has a `uid` (a
32-hex uuid the session file records the first time the session spawns a child or runs a graph) keeps its children
under `sessions/<uid>/`; a spawner with no session uses `sessions/_proc/<pid>-<start>/`. Inside a root:

- **`root.yaml`:** the root's identity: `version`, `created_at`, `parent_paths` (the canonical path of every saved
  parent session file), `last_pid`, `last_pid_start` and `last_saved_at`.
- **`children/<sid>.yaml`:** the child's transcript, an ordinary session file.
- **`children/<sid>.meta.yaml`:** the child's sidecar: `session_id`, `agent`, `status`, `agent_id`, `pid`,
  `pid_start`, `created_at`, `updated_at`, `spawner_session_id`, `spawner_agent_id`, `prompt_head` (the first 200
  characters of the spawn prompt), `task_id` (the queue's id when the task queue dispatched the child), `error` and
  `runs` (one entry per spawn or resume, with its agent id, process, start and finish time, status and error; only the
  most recent 50 are kept).

Directories are `0700` and files `0600`; every file is written to a temporary name and renamed into place. A session
id has the shape `sess_<agent>_<12 hex>`.

## Statuses

The child's own process records `running`, `completed`, `failed` or `cancelled` in the sidecar. `crashed` is never
written: it is derived when the sidecar is read, for a `running` child whose recording process (`pid`, `pid_start`)
is gone. A crashed child is still resumable.

## Resuming

Passing a child's `session_id` to `agent__spawn` resumes it. The child keeps the stored transcript, instructions and
`variables`, wakes under a fresh agent id and runs on the spawned agent's resolved model (its pinned `model:` or the
spawner's current model, the same a fresh spawn gets). The sidecar's `spawner_*`, `task_id` and `prompt_head` stay as
the first spawn wrote them, `status` returns to `running`, `error` is cleared, and the result returns the same
`session_id`.

A child whose stored transcript is over its model window is compressed once at resume, with the same compression the
REPL runs: the archived turns become a summary and the kept tail stays verbatim. The child is admitted when the result
fits the window, and the compressed copy is written back to the child session file at once; a result still over it, or
a compression that fails, refuses the resume and leaves the sidecar and the stored transcript as they were. A write-back
that fails after a successful compression does not refuse the resume: the child runs on the compressed transcript, a
warning names it, and the stored copy stays as it was until the next committed turn is written.

A graph agent spawned as a child always runs its graph (never the chat classifier), seeded with `previous_turns` from
the child session, and the run is recorded into the same child session file (prompt, output and the run record) exactly
as a REPL `.run` under a session records; a resumed graph child runs the graph again straight away with the new
prompt. See [`{{previous_turns}}`](Graph-Agents#previous_turns-automatically-seeded-under-a-session).

## When the file is written

The child session file is written when the child is seated (an empty transcript) and then at the end of every
tool-loop turn, not after every tool round; a long tool loop checkpoints earlier only once its in-flight tool output
has grown large. A child killed mid-loop therefore resumes from its last completed turn. A chat child also compresses
its session, with the same compression the REPL runs, when `compression_threshold` or the safety valve fires at a turn
boundary or right after a tool-loop checkpoint committed its in-flight rounds, and once per run before retrying a
request the model rejected as too long. A compression at a turn boundary or after a checkpoint writes the compressed
copy back at once; a retry's compression stays in memory and reaches disk with the next committed turn. A graph child
compresses only when a later resume finds it over the window. No `session.compressed` hook fires for a child; that
hook is fired by the REPL only.

## What survives the parent's exit

Saving the parent session appends its canonical path to `parent_paths` in `root.yaml` and bumps `last_saved_at`. When
the process exits, the root is settled from what is on disk:

- A `_proc/` root is removed with its process.
- A `uid` root whose session is exited unsaved (`save_session: false` in effect) is removed whole.
- Otherwise, if a parent session file still exists, children created after the last save are deleted (all of them
  when the parent was never saved) and the rest stay. If no parent file exists, the root goes.
- A save at exit keeps everything.

Headless runs (`-e`, a directive, `--macro`) never wait for running children: a child still running when the
process ends keeps `running` in its sidecar and reads `crashed` afterwards, and can still be resumed. `-e` and a
directive leave such children alone; `--macro` signals them to cancel as it ends, without waiting for them to record
it.

A `--macro` run does not exit any session when it ends, so the save at exit does not happen for it: whatever
`save_session` says, nothing is saved and nothing is asked when the run ends (only a macro step that runs
`.exit session` saves the way an exit does). Where the turns land depends on the macro: with
[`isolated: false`](Macros#isolation) the steps run on the session given with `--session`, while an isolated macro
(the default) runs them on a fresh context that has no session until a step attaches one with `.session <name>`.
Either way, a macro whose turns must be kept saves them itself with a `.save session` step. A named session that
already has a file under `save_session: true` is still written after every turn, as described under
[Auto-Saved Sessions](#auto-saved-sessions).

## Session commands

Five commands cancel running children the way Ctrl-C does and wait up to 5 s for them to record `cancelled` before
they settle the child directory; a child that outlives the wait stays `running` and later reads `crashed`:

- **`.exit session`** and **`.exit agent`**, when a session is attached or a child was spawned (or a graph ran)
  without one. With neither, `.exit session` cancels nothing and is a no-op.
- **Leaving the REPL**, always.
- **`.empty`** (`.empty session`), when a session is attached.
- **`.session`**, when no session is attached and a child was spawned (or a graph ran) without one: attaching settles
  the directory those children write under, so they are drained first. With a session attached, `.session` is
  refused anyway.

What each command then does to the child files:

- **`.exit session`** and leaving the REPL settle the root as described under
  [What survives the parent's exit](#what-survives-the-parents-exit).
- **`.empty`** clears the transcript and removes the child directory. The `uid` stays and the directory is re-created
  at the next spawn.
- **`.fork`** copies every child file byte-for-byte to a new root for the fork, so the two parents own disjoint
  directories and the copied children keep their ids and are resumable from the fork. A child still running at fork
  time copies as `running` and later reads `crashed` on the fork, because its live handle finishes on the original
  root.
- **`.delete session`** refuses the attached session. Deleting a saved parent file forgets it in its root and removes
  the root when no parent file refers to it any more; deleting an agent's data does the same per session file.

`.empty` (when it removed the child directory), `.delete session` and `.delete agent-data` (once per session file)
fire the [`session.deleted`](Hooks#session-events) hook with the removed path.

## Sweep at startup

The REPL sweeps `<cache dir>/sessions/` once at start, and the sweep never fails the start:

- a root without a usable `root.yaml` goes an hour after its last change;
- a root whose recorded parent files are all gone goes (a parent directory that itself does not exist counts as
  unreachable, and such a root is skipped);
- a root with no parent recorded goes once the process that wrote it is dead, unless `recovery.yaml` sits in it;
- `_proc/<pid>-<start>/` directories go when their process is dead.

Right before a removal, `root.yaml` is re-read and a root a live process adopted in the meantime is kept. Every
removal is logged. The sweep fires no hook.

# Mid-Stream Interruption

When streaming is enabled and a session is active, pressing **Ctrl+C** during a response interrupts the stream and
preserves any text the model had already generated. The partial response is saved to the session as the model's last
turn, and Coyote returns to the prompt so you can continue the conversation.

This lets you redirect the LLM mid-flight without losing the context that led up to the interruption:

1. The model begins generating a response.
2. You press **Ctrl+C**. The stream stops and Coyote prints `Response interrupted`.
3. The partial response is saved to the session history.
4. You type your next message at the normal prompt. The model sees the full conversation history, including the partial
   response, and your new prompt.

If you want to discard the partial response entirely rather than continuing from it, use [`.undo`](REPL#undo---undo-the-last-exchange)
to remove the last exchange from the session and restore your original prompt for editing or re-sending.

> **Requires an active session.** Mid-stream interruption only preserves partial responses when a session is open.
> Without a session, Ctrl+C aborts the response as usual and nothing is saved to history.

> **Ctrl+C before the first token.** If you press Ctrl+C while the spinner is still showing (before any response text has
> arrived), the request is aborted cleanly and nothing is saved. This is identical behavior to how `Ctrl+C` functions without a session.

> **Ctrl+D is always a hard abort.** Pressing Ctrl+D during streaming discards the partial response regardless of session state and
> exits the REPL.

> **REPL only.** When running Coyote as a one-shot CLI command (`coyote <prompt>`), Ctrl+C aborts as usual. Mid-stream interruption
> is a REPL-only feature.

## Interrupting a turn with background work

In a session, Ctrl+C works in two stages when the turn has spawned
[background agents](Agents#spawning--collecting-agents) or [background jobs](Background-Jobs). The first press
interrupts the turn; the second press, at the idle prompt, cancels whatever the turn left running.

**Without a session, the first press cancels.** The next prompt carries no history of what a sessionless turn
started, so the press that interrupts the turn, during a tool round or while the model is still answering, also
cancels every background agent (recursively, including its own children) and signals every job, then waits up to
5 s for the agents to finish; jobs are signalled, not waited on. A press while the turn is still loading
[RAG](RAG) embeddings cancels the same way. Instead of the two-stage notice, Coyote prints, before the wait,
`Turn interrupted; cancelling N background task(s).`, with N the number of tasks still running at the press, or
`Turn interrupted; cancelling the background work.` when only a sub-agent's own children were alive. Nothing more
prints when every agent stops in time; when the wait gives up first, a second line names the agents still running,
for example `1 background agent(s) still running after 5s: a2. Press Ctrl-C again at the idle prompt to cancel them.`
Finished agents and jobs stay registered, so a later collect still returns their result. With nothing running, no
notice prints.
This applies to the REPL. In the [TUI](TUI#tasks-pop-up), interrupting a turn never cancels its background agents and
jobs, with or without a session: they keep running, and you can cancel each one from the tasks pop-up (`Alt+T`).

**First press, mid-turn.** In a session, the turn ends after the current tool batch completes, so every tool call still gets its
result. If the model was blocked in `agent__collect`, `job__collect`, `agent__wait` or `job__wait`, that call returns
`{"status":"interrupted", ...}` and the child or job keeps running. The in-flight tool rounds are saved to the
session, followed by a marker as the model's last turn:

```
[Turn interrupted by the user before the tool loop finished. Background tasks started above were left uncollected; reclaim each with agent__collect / job__collect, or cancel it, before relying on its result.]
```

The [turn-end guardrail](Background-Jobs#the-turn-end-guardrail) does not run on an interrupted turn: no reminders,
no forced cancellation. Background agents and jobs stay registered and running, and a dim notice tells you so:

```
Turn interrupted; 2 background task(s) still running: a1 (agent), j2 (job). Press Ctrl-C again to cancel them, or type to continue.
```

When only a sub-agent's own children are still alive, the notice reads `Turn interrupted; background work is still
running. Press Ctrl-C again to cancel it, or type to continue.` instead. If the Ctrl+C landed during the model's text
stream rather than a tool round, the partial text is saved exactly as described above and the same notice prints
when tasks are running. When streaming is off (or the model does not stream), the Ctrl+C ends the request as an
error and the turn is checkpointed with the `[Response interrupted due to error]` marker as described under
[Error Recovery](#error-recovery); during the route call a graph agent makes before the turn, the Ctrl+C ends the
turn with the error and nothing is checkpointed. Both print the same "still running" notice when tasks are running,
as does a press while the turn is still loading [RAG](RAG) embeddings, and the second press at the idle prompt
cancels them.

**Type to continue.** Your next message goes to the model with the saved tool results (including the `interrupted`
collect or wait result) and the marker in its history. It can collect the tasks again, keep working, or cancel them
with `agent__cancel` / `job__cancel`. At the end of that turn the guardrail applies as usual.

**Second press, at the idle prompt.** Every background agent is cancelled (recursively, including its own children)
and every job's process group receives SIGTERM. Coyote confirms with
`Cancelled the background task(s) left running by the interrupted turn.` above the usual
`(To exit, press Ctrl+D or enter ".exit")` hint. Ctrl+C at an idle prompt with nothing running prints only the exit
hint.

A background child started with `agent__spawn` never treats your Ctrl+C as its own interrupt; its own `agent__collect`
/ `job__collect` / `agent__wait` / `job__wait` calls keep waiting until their target finishes (or a wait's
`timeout_secs` passes), is cancelled, or an escalation is pending. The same goes for its model requests and its
tool-scope refreshes (`skill__load` / `skill__unload`): they carry no Ctrl+C listener of their own, so a child in the
middle of a model request keeps running, and only `agent__cancel`, the second Ctrl+C, or the child finishing ends
them; a tool-scope refresh also gives up when an MCP server's initialize handshake outlives its `initializeTimeout`
(see [MCP Servers](MCP-Servers)). Agent nodes inside a graph run are foreground work of the turn and abort with it
(see [Abort and cancellation](Graph-Agents#abort-and-cancellation)).

> **`.continue` is refused after an interrupted tool round.** There is no model reply to continue, so
> [`.continue`](REPL#continue---continue-the-previous-response) answers "Unable to continue the response". Use
> `.regenerate`, `.undo`, `.recover`, or a fresh prompt instead.

> **Known limitation.** A second Ctrl+C that lands in the sub-second window between the collect returning and the
> prompt reappearing is swallowed. Press it again once the prompt is back.

# Error Recovery

During long agentic sessions, errors can interrupt generation mid-chain; e.g. transient API errors (rate
limits, network failures, token exhaustion, timeouts, etc). Without recovery, all the tool calls and
context accumulated in the current session would be lost.

When a session is active and an error occurs during generation, Coyote automatically checkpoints the full session
state, including every completed tool call and its result up to the point of failure, and marks the session as
recoverable. You can then resume with:

```
.recover [message]
```

The model receives:
- The original user prompt
- All tool calls and results that completed before the error
- An `[Response interrupted due to error]` marker as the last assistant turn
- Your recovery message (defaults to `"Please continue from where you left off."` if omitted)

**How this differs from `.continue`:** `.continue` is for text responses that were cut off mid-generation (e.g.,
the model hit its output token limit mid-sentence). `.recover` is for agentic chains that were cut off by some
error, restoring full tool call context so the model can continue the task rather than restart it.

> **Requires an active session.** Without a session, interrupted agentic context is not preserved. If you run
> long multi-tool tasks, use a session to make them recoverable.

> **Completed turns are preserved; the interrupted turn is not.** Tool calls that fully executed before the error
> are checkpointed. Any tool call that the model had begun streaming but not yet completed at the moment of failure
> is not included, meaning the model will need to re-issue it.

> **`.recover` after Ctrl+C.** Interrupting a streamed turn with Ctrl+C does not write the `[Response interrupted due
> to error]` checkpoint; the partial response or the interrupted tool rounds are saved as described under
> [Mid-Stream Interruption](#mid-stream-interruption). `.recover` is still available afterward, exactly as after any
> completed turn: it sends `"Please continue from where you left off."` (or your message) on top of the saved history,
> which is a convenient way to add context to a long-running task before letting the model carry on.
