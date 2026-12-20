Coyote supports two unattended operation modes for scripting and programmatic use:

- **`--headless`** suppresses all interactive prompts and runs as a non-interactive CLI process.
- **`--acp-server`** exposes a full agent server over stdio using JSON-RPC 2.0, suitable for host-side orchestration. 
  It implies `--headless`.

For scripts that need the reply as data, [`--json`](#--json) prints the reply and the run's usage as a single JSON
object on stdout. It combines with `--headless`.

---

# `--headless`

The `--headless` flag runs Coyote in fully unattended mode. It is designed for use in scripts, CI pipelines, and 
sandboxed environments where no user is present to respond to prompts.

When `--headless` is active:

- No prompt waits for an answer; see [Prompts without a human](#prompts-without-a-human) for what each kind does
  instead.
- `AUTO_CONFIRM=true` is set for the process and all spawned tools.
- REPL mode is not supported; a prompt must be provided via `-f <file>` or as an inline argument.

```shell
coyote --headless -f prompt.txt
coyote --headless "Summarize this project for me"
```

User-interaction tool calls (e.g. `user__confirm`, `user__select`) return a structured JSON object instead of prompting.
The response shape matches the tool's normal output, so agents handle it transparently.

## Prompts without a human

A `--headless` or `--acp-server` run has nobody to ask, so every prompt is answered or refused at once:

* **User-interaction tools** (`user__confirm`, `user__select`, `user__input`, `user__checkbox`) return the structured
  JSON above, with `"needs_human": true`, so the model can apply a default or stop.
* **A confirmation Coyote asks for itself** is refused with
  `The confirm prompt needs a human and none is attached to this run; run it without --headless or --acp-server`.
  Only the user-interaction tools turn it into the `needs_human` JSON.
* **Input, password, select and checkbox prompts Coyote asks for itself** are refused with an error such as
  `The select prompt needs a human and none is attached to this run; run it without --headless or --acp-server`.
  A macro step that would create a role or a macro is refused before anything is asked, for example
  `Creating role 'reviewer' needs a human to answer the prompt and none is attached to this run; run it without --headless or --acp-server`.
* **Questions from tools** through the [prompt channel](Custom-Tools#prompting-the-user-from-a-tool) are answered
  `null`, a cancel, so the tool treats it as a no and stops. Tools also see `COYOTE_UI=headless` and can skip the
  question.
* **OAuth sign-in** for an MCP server, and client sign-in that needs a pasted code, is refused before any URL is
  printed or browser opened:
  `OAuth sign-in needs an interactive terminal; run it without --headless or --acp-server`.
  Client sign-in through a localhost callback or a device code still prints the URL.

Menus also need somewhere to draw. Outside the [TUI](TUI), a menu runs only when stdin and stdout are both terminals;
otherwise it is refused with one message shape, `Refusing to <action> non-interactively. Re-run in a terminal`
followed by the way around it, if there is one. For example:

```
Refusing to uninstall bundle 'my-bundle' non-interactively. Re-run in a terminal or pass --yes.
Refusing to add secret 'MY_SERVER_TOKEN' non-interactively. Re-run in a terminal.
Refusing to sign in to 'atlassian' with OAuth non-interactively. Re-run in a terminal.
```

That OAuth refusal, like the headless one above, comes before any URL is printed or browser opened.

---

# `--json`

The `--json` flag runs one prompt and prints a single JSON object on stdout: the final reply plus the run's model
calls, token usage, cost and duration. It works for plain prompts, roles, agents, graph agents and sessions.

```shell
coyote --json "Summarize this project in one sentence"
echo "What is 2 + 2?" | coyote --json
coyote --json --headless --agent my-agent -f prompt.md | jq -r .result
```

The object is printed on one line; here it is pretty-printed:

```json
{
  "result": "4",
  "is_error": false,
  "error": null,
  "model": "openai:gpt-4o",
  "session_id": null,
  "num_turns": 1,
  "duration_ms": 812,
  "usage": {
    "input_tokens": 14,
    "output_tokens": 2,
    "cache_read_input_tokens": 0,
    "cache_creation_input_tokens": null,
    "tool_calls": 0
  },
  "total_cost_usd": 0.000055
}
```

Every key is always present; a value that does not apply is `null`.

| Field                               | Meaning                                                                                                                                                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `result`                            | The final reply text, without markdown rendering. Every `<think>...</think>` block is removed, wherever it appears, and surrounding whitespace is trimmed. For a graph agent, the graph's output. `null` when the run failed |
| `is_error`                          | `true` when the run failed after it started (see [Errors and exit codes](#errors-and-exit-codes))                                                                                                                          |
| `error`                             | The error message, with its causes, when `is_error` is `true`; otherwise `null`                                                                                                                                             |
| `model`                             | The model the run used, as `client:model`                                                                                                                                                                                   |
| `session_id`                        | The name of the session the run used (e.g. with `--session`), or `null`                                                                                                                                                     |
| `num_turns`                         | Every model call the run made: tool-call rounds, structured-output extraction calls, child agents, `map` branches and parallel steps. Failed calls count too, such as a call the provider rejected before a retry         |
| `duration_ms`                       | Wall-clock time of the run in milliseconds                                                                                                                                                                                  |
| `usage.input_tokens`                | Input tokens summed over every call that reported them, not counting cached tokens; `null` when no call reported them                                                                                                      |
| `usage.output_tokens`               | Output tokens summed over every call that reported them; `null` when no call reported them                                                                                                                                  |
| `usage.cache_read_input_tokens`     | Prompt-cache read tokens summed over every call that reported them; `null` when no call reported them                                                                                                                       |
| `usage.cache_creation_input_tokens` | Prompt-cache write tokens summed over every call that reported them; `null` when no call reported them                                                                                                                      |
| `usage.tool_calls`                  | Every tool call the run started, child agents' included; `0` when there were none                                                                                                                                           |
| `total_cost_usd`                    | The run's cost in USD from the [model catalog](Model-Catalog) prices. `null` when any successful call reported no usage, or used a kind of token (input, output, cache read or cache write) that its model has no price for. Failed calls add nothing and never make it `null` |

Whether a call reports usage depends on the provider; see
[Token usage on the chat wire](Clients#token-usage-on-the-chat-wire-stream_options) for streaming Chat Completions
servers.

## Stdout carries only the object

With `--json`, stdout holds exactly one line: the object. Markdown rendering, the spinner and tool-call log lines are
turned off, and the other messages a run can print (such as the graph routing line, tool subprocess output, loop warnings,
RAG build and URL crawl progress) go to stderr. You can pipe stdout straight into `jq` or a JSON parser.

## Prompt and flags

`--json` needs a prompt: an argument, `-f`, or text piped on stdin. There is no REPL with `--json`; without a prompt
it fails with `--json requires a prompt (argument, -f, or stdin)` (with `--headless`, that flag's own missing-prompt
error comes first).

It works with `-S`/`--no-stream`, `--headless`, `--session`, `--agent`, `--role`, `--model` and `-f`. `--json` does
not answer interactive prompts by itself; add `--headless` when nobody is there to answer confirmations or other
prompts from tools and agents. A single `--skill <name>` naming a skill that does not exist fails with
`Skill '<name>' is not installed` instead of creating the skill in your editor.

It cannot be combined with flags that produce some other output or no single reply. Argument parsing rejects these:

* `-e`/`--execute`, `-c`/`--code`, `--dry-run`, `--raw-markdown`, `--macro`, `--acp-server`, `--memory-migrate`,
  `--rebuild-rag`;
* the listing and inspection flags: `--info`, `--list-models`, `--list-roles`, `--list-agents`, `--list-rags`,
  `--list-macros`, `--list-skills`, `--list-sessions`, `--list-bundles`, `--list-secrets`;
* the maintenance flags: `--sync-models`, `--build-tools`, `--init-memory`, `--init-instructions`, `--update`,
  `--completions`, `--tail-logs`, `--authenticate`, `--auth-mcp`, `--install`, `--install-builtins`,
  `--update-bundle`, `--uninstall`, `--mcp-add`, `--mcp-remove`, `--mcp-list`, `--mcp-get`, `--add-secret`,
  `--get-secret`, `--update-secret`, `--delete-secret`, `--add-client`.

The `coyote vault` and `coyote mcp` subcommands (for example `coyote mcp list`, the same as `--mcp-list`) have no
`--json` option either. The `coyote runs` verbs print their own JSON with `--json`; see [Runs](Runs#for-scripts).

## Errors and exit codes

| When                                                                                           | stdout                                                         | stderr                 | Exit code |
|------------------------------------------------------------------------------------------------|----------------------------------------------------------------|------------------------|-----------|
| The run succeeds                                                                               | The object, `is_error: false`                                  | Diagnostics only       | `0`       |
| The run fails after it started (reading `-f` files, a model or tool call, a graph failure)    | The object, `is_error: true`, `result: null`, `error` set      | The usual error line   | `1`       |
| A conflicting flag or other argument error                                                     | Nothing                                                        | The argument error     | `2`       |
| Any other error before the run starts (missing prompt, config, role, agent or session setup)   | Nothing                                                        | The error              | `1`       |

On a failed run the object still reports the calls made, the usage and the duration up to the failure. A graph node
that fails into its `fallback` route is not a failed run; the graph continues and `result` is its output.

---

# ACP Agent Server (`--acp-server`)

`--acp-server` starts Coyote as an ACP agent server over stdio. It is designed for host applications that need to drive 
Coyote programmatically: the host sends JSON-RPC requests over stdin and reads JSON-RPC responses from stdout.

Every byte on stdout is a valid JSON-RPC 2.0 frame. Diagnostic logs go to the log file (`<user-cache-dir>/coyote/coyote.log`,
or wherever `COYOTE_LOG_PATH` points), not to stdout. The flag implies `--headless`.

```shell
coyote --acp-server
```

All normal context flags work alongside `--acp-server` and are applied before the server starts listening:

```shell
coyote --acp-server --role diagnose
coyote --acp-server --agent sisyphus
coyote --acp-server --rag my-index --no-memory
coyote --acp-server --model gpt-4o
```

The server then inherits the fully-configured context; the client manages sessions via `session/new` / `session/load` 
as normal.

## Protocol

Each request and response is a single JSON object on one line, terminated by `\n`. Send requests line-by-line; the 
server processes them sequentially and writes a response (or nothing, for notifications) before reading the next line.

**Request:**
```json
{"jsonrpc": "2.0", "id": 1, "method": "method/name", "params": {...}}
```

**Success response:**
```json
{"jsonrpc": "2.0", "id": 1, "result": {...}}
```

**Error response:**
```json
{"jsonrpc": "2.0", "id": 1, "error": {"code": -32601, "message": "Method not found: ..."}}
```

## Methods

| Method           | Params                  | Result                                      | Notes                                                                               |
|------------------|-------------------------|---------------------------------------------|-------------------------------------------------------------------------------------|
| `initialize`     | none                    | `{name, version, protocolVersion}`          | Returns server identity. Call this first.                                           |
| `session/new`    | none                    | `{sessionId: "default"}`                    | Starts a new temporary session. Only one session per process.                       |
| `session/load`   | `{sessionId: "<name>"}` | `{sessionId: "<name>"}`                     | Loads a previously saved session by name (as shown in `coyote --list-sessions`).    |
| `session/prompt` | `{text: "<prompt>"}`    | `{output, stopReason}`                      | Runs one conversation turn. Requires an active session.                             |
| `session/cancel` | none (notification)     | `{}` if an `id` was given, else no response | Sets the abort flag for the next call. See [Known Limitations](#known-limitations). |

## Outbound Notifications

The server may emit notifications (messages without an `id`) between a request and its response.

| Notification                 | Params                        | When                                                                                                                                |
|------------------------------|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `session/request_permission` | `{action, question, options}` | Emitted when a tool triggers a user-interaction call (e.g. `user__confirm`, `user__select`). Sent before the turn's final response. |

## Error Codes

| Code     | Meaning                                                            |
|----------|--------------------------------------------------------------------|
| `-32700` | Parse error: request line was not valid JSON                       |
| `-32601` | Method not found                                                   |
| `-32602` | Invalid params: a required field is missing                        |
| `-32600` | Invalid request: e.g. `session/prompt` before `session/new`        |
| `-32000` | Application error: e.g. no active session, session already active  |

## Smoke Testing

Build the binary first (`cargo build`), then use a heredoc to send multiple requests:

**Structural test (no LLM required):**

```shell
./target/debug/coyote --acp-server << 'EOF'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"unknown/method","params":{}}
EOF
```

Expected: initialize succeeds, then `-32601` method-not-found.

**Parse error recovery:**

```shell
./target/debug/coyote --acp-server << 'EOF'
not valid json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
EOF
```

Expected: `-32700` for the bad line, then a valid initialize response. The server continues processing after a parse 
error.

**Full session (requires a configured model):**

```shell
coyote --acp-server << 'EOF'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"session/new","params":{}}
{"jsonrpc":"2.0","id":3,"method":"session/prompt","params":{"text":"Reply with the single word: pong"}}
EOF
```

**Multi-turn context:**

```shell
coyote --acp-server << 'EOF'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"session/new","params":{}}
{"jsonrpc":"2.0","id":3,"method":"session/prompt","params":{"text":"Count to 3 and stop."}}
{"jsonrpc":"2.0","id":4,"method":"session/prompt","params":{"text":"What was the last number you said?"}}
EOF
```

id=4 should answer "3", confirming session history threads across turns.

**Load a saved session:**

```shell
coyote --acp-server << 'EOF'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"session/load","params":{"sessionId":"my-saved-session"}}
{"jsonrpc":"2.0","id":3,"method":"session/prompt","params":{"text":"Summarize what we've discussed."}}
EOF
```

## Known Limitations

**`session/cancel` cannot interrupt a running `session/prompt`.** The server processes requests sequentially. While a 
`session/prompt` turn is executing, the server is not reading stdin. `session/cancel` sets an abort flag that takes 
effect on the *next* invocation.

**`session/request_permission` notifications are post-turn.** They are emitted immediately before the turn's final 
response, not mid-stream. A real-time permission bridge would require a concurrent server design.

---

# Headless Coyote inside a sandbox

Pass the Coyote flags you want straight to [`coyote --sandbox`](Sandboxes): every argument other than `--sandbox`,
`--sandbox-name` and `--fresh` reaches the `coyote` inside the sandbox, and the first run creates the sandbox.

```shell
coyote --sandbox --sandbox-name my-project --headless -f /path/to/prompt.txt
```

Headless and ACP runs, and any run whose stdin or stdout is not a terminal, go through `sbx exec` rather than
`sbx run`, so stdout carries only the inner Coyote's output and the inner exit code becomes `coyote`'s.

The prompt file has to be a path the sandbox sees, so keep it inside the mounted workspace (or `sbx cp` it in
first). The sandbox image sets `COYOTE_LOG_LEVEL=INFO`; for quieter stderr, put `COYOTE_LOG_LEVEL=WARN` in the
sandbox's `/home/agent/.config/coyote/.env`, which Coyote loads before anything else:

```shell
sbx exec my-project sh -c 'echo COYOTE_LOG_LEVEL=WARN >> /home/agent/.config/coyote/.env'
```

For ACP use inside a sandbox, pass `--acp-server` the same way:

```shell
coyote --sandbox --sandbox-name my-project --acp-server
```
