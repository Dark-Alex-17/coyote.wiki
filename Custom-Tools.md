Coyote is designed to be as flexible and as customizable as possible. One of the key
features that enables this flexibility is the ability to create and integrate custom tools
into your Coyote setup. This document provides a guide on how to create and use custom tools within Coyote.

---

# Supported Languages
Coyote supports custom tools written in the following programming languages:

* Python
* Bash
* TypeScript

# Creating a Custom Tool
All tools are created as scripts in either Python, Bash, or TypeScript. They should be placed in the `functions/tools` directory.
The location of the `functions` directory varies between systems, so you can use the following command to locate
your `functions` directory:

```shell
coyote --info | grep functions_dir | awk '{print $2}'
```

Once you've created your custom tool, remember to add it to the `visible_tools` array in your global `config.yaml` file 
to enable it globally. See the [Tools](Tools#enablingdisabling-global-tools) documentation for more information on how Coyote utilizes the 
`visible_tools` array.

## Sandbox Support

If you run Coyote inside a [Sandbox](Sandboxes), custom tools need to declare their external binary and network
dependencies in a mixin kit under the custom-tools kit root. Otherwise the tool fails silently inside the sandbox even
though it works on your host.

Custom-tool kits live in one place:

```
<coyote-config-dir>/functions/kits/<handle>/<handle>.yaml
```

Coyote scans `functions/kits/` only; a kit placed next to a script under `functions/tools/` is not discovered. Write
one kit per tool (named after it) when the tool stands on its own, or one kit covering several tools when they share
the same binary/domain needs. Every kit under the root is discovered the next time
`coyote --sandbox` creates a sandbox. No flags or registration required. The yaml is the whole kit: a static file the
tool needs inside the sandbox travels inline as a lifecycle `files[]` entry. See
[Sandboxes: Bundling static files alongside a mixin](Sandboxes#bundling-static-files-alongside-a-mixin).

### Example: a custom tool that uses `httpie`

```
<coyote-config-dir>/functions/
├── tools/
│   └── my_httpie_tool.sh
└── kits/
    └── my-httpie-tool/
        └── my-httpie-tool.yaml
```

`my-httpie-tool.yaml`:

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
description: Adds httpie + access to example-api.com for the my-httpie-tool custom tool
capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      runtime:
        allow:
          - example-api.com
      install:
        allow:
          - archive.ubuntu.com
          - archive.ubuntu.com:80
          - security.ubuntu.com
          - security.ubuntu.com:80
  - type: com.docker.sandbox/lifecycle@1
    config:
      install:
        - command: |
            sudo apt-get update
            sudo apt-get install -y httpie
          user: "1000"
          description: Install httpie for use by my-httpie-tool
```

See [Sandboxes: Extending the Sandbox](Sandboxes#extending-the-sandbox-auto-discovered-mixins) for the full discovery
path table and the [official sbx kit reference](https://docs.docker.com/ai/sandboxes/customize/kits/) for the schema.

### Sandbox caveats

- **Custom tools that shell out to host-installed binaries fail in the sandbox** unless those binaries are also
  installed by the tool's kit (or a top-level user kit, or the release image).
- **Custom tools that hit external APIs fail on DNS resolution** if the domain isn't in any network allow list
  (`config.runtime.allow` of a `network-policy@1` capability; install hooks use `config.install.allow`). The sandbox
  proxy denies all unlisted traffic.
- **Install hooks run as the `user` the entry names; `"1000"` is the `agent` user, which has passwordless sudo.**
  Don't assume root home paths; use `~/` or explicit `/home/agent/` if you need a known location.
- **When sharing a custom tool, ship its kit too.** Without it, recipients will hit silent sandbox failures with no
  obvious cause. A [bundle](Bundles) carries `functions/tools/` but not `functions/kits/`, so either put the kit under
  an agent's `kits/` dir when the tool travels with an agent, or tell recipients what to drop under their own
  `functions/kits/`. See [Bundles: Sandbox Implications](Bundles#sandbox-implications) for what a shared kit grants.

## Environment Variables
All tools have access to the following environment variables that provide context about the current execution environment:

| Variable             | Description                                                                                                                                                          |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `LLM_OUTPUT`         | Indicates where the output of the tool should go. <br>In certain situations, this may be set to a temporary file instead of `/dev/stdout`.                           |
| `LLM_ATTACHMENTS`    | A file to append image paths to (one per line, at most 5) so the images are attached to the tool result. <br>May be unset (background jobs, runs outside Coyote), so check it first. See [Attaching images](Custom-Bash-Tools#attaching-images-with-llm_attachments). |
| `LLM_ROOT_DIR`       | The root `config_dir` directory for Coyote <br>(i.e. `dirname $(coyote --info \| grep ^config_file \| awk '{print $2}')`)                                            |
| `LLM_TOOL_NAME`      | The name of the tool being executed                                                                                                                                  |
| `LLM_TOOL_CACHE_DIR` | A directory specific to the tool for storing cache or temporary files                                                                                                |
| `LLM_TOOL_RAW_JSON`  | The raw JSON envelope the LLM sent for this tool call, exactly as received. See [Reading values via LLM_TOOL_RAW_JSON](#reading-values-via-llm_tool_raw_json) below. |

Coyote also searches the tools directory on startup for a `.env` file. If found, all tools in `functions/tools/` will have
the environment variables defined in the `.env` file available to them.

## Reading values via `LLM_TOOL_RAW_JSON`

Coyote exports the raw JSON envelope it received from the LLM as the `LLM_TOOL_RAW_JSON` environment variable on every 
tool invocation. Tools can use this to read option values directly from the JSON rather than going through the 
`argc_*` variables.

### When to use it

**Bash tools**: This is the recommended pattern for any option that may carry large multi-line content, code, file 
contents, or values dense with shell-significant characters (markdown table pipes, single quotes, em-dashes, etc.). 
Coyote's bash dispatcher converts JSON to shell `--option=<value>` flags via `jq` and `eval`-s the result; for large or 
special-character values, that shell-quoting round-trip can occasionally drop characters or misalign content before it 
reaches `argc_*`. Reading from `LLM_TOOL_RAW_JSON` bypasses the shell layer entirely.

```bash
main() {
    argc_contents="$(jq -r '.contents' <<< "$LLM_TOOL_RAW_JSON")"
    argc_path="$(jq -r '.path' <<< "$LLM_TOOL_RAW_JSON")"

    # ... rest of your tool logic using $argc_contents and $argc_path
}
```

This is the pattern Coyote's bundled `fs_write`, `fs_patch`, `execute_command`, `execute_sql_code`, and `send_mail` tools 
use for their large-payload options. The argc `# @option --foo!` directives stay in your script so Coyote can build the 
JSON schema for the LLM, but your `main()` reads from `LLM_TOOL_RAW_JSON` instead of trusting argc's value capture.

**Python and TypeScript tools**: Coyote's Python and TypeScript dispatchers parse the JSON envelope natively (`json.loads` 
/ `JSON.parse`) and pass values directly to your `run()` function as native types. They don't go through shell quoting, 
so the `LLM_*_RAW_JSON` escape hatch that bash tools need doesn't affect them. Declared parameters arrive in your 
function correctly without needing `LLM_TOOL_RAW_JSON`.

Python and TypeScript tools may still want to read `LLM_TOOL_RAW_JSON` for other reasons:
- Accessing fields the LLM passed that aren't declared in your `run()` signature (telemetry, optional metadata).
- Auditing or logging the original LLM-sent JSON verbatim.
- Debugging when a value isn't what you expected.

```python
# Python: parse the raw JSON when you need beyond-signature access
import json, os
payload = json.loads(os.environ["LLM_TOOL_RAW_JSON"])
extra_field = payload.get("extra_field")
```

```typescript
// TypeScript: parse the raw JSON when you need beyond-signature access
const payload = JSON.parse(process.env.LLM_TOOL_RAW_JSON!);
const extraField = (payload as Record<string, unknown>).extra_field;
```

### Agent-local tools

For tools written under `<config_dir>/agents/<agent>/tools.sh` (or `.py` / `.ts`), the same value is exposed as 
`LLM_AGENT_RAW_JSON`, the raw JSON payload for the agent function call. The semantics are identical; only the variable 
name differs.

## Prompting the user from a tool

A tool can ask the user a question through Coyote's own prompter: the REPL asks it like any other confirmation or
menu, and the [TUI](TUI#prompt-modal) shows it as a modal. Every tool call and background job gets a channel for this.
The tool writes one request line to its stdout; Coyote takes that line out of the output, asks, and writes one reply
line to the channel named by `COYOTE_PROMPT_REPLY`.

The request is one line of JSON that starts exactly with `{"coyote_prompt"` (no space after the brace) and runs to the
end of the line:

```json
{"coyote_prompt": {"id": "p4242-1", "action": "select", "question": "Deploy which environment?", "options": ["staging", "production"]}}
```

| Field      | Required | Meaning                                                                                                          |
|------------|----------|------------------------------------------------------------------------------------------------------------------|
| `id`       | yes      | Any string; the reply carries it back                                                                            |
| `action`   | yes      | `confirm`, `select`, `checkbox`, `input` or `password`                                                           |
| `question` | yes      | The question text                                                                                                |
| `options`  | no       | The choices of a `select` or `checkbox`                                                                          |
| `default`  | no       | For `input`, the text that `Enter` alone accepts; for `confirm`, the answer `Enter` gives in the TUI (`true` when absent) |

The reply is one line on the channel:

```json
{"id": "p4242-1", "answer": "staging"}
```

| `action`              | `answer`                                                                                                   |
|-----------------------|------------------------------------------------------------------------------------------------------------|
| `confirm`             | `true` or `false`                                                                                          |
| `select`              | The chosen option, exactly as the request spelled it, or the text the user typed under `Other (custom)`    |
| `checkbox`            | An array of the chosen options, exactly as the request spelled them                                       |
| `input`, `password`   | The text                                                                                                   |

A select is open: the prompter adds an `Other (custom)` entry after the options, so the answer may be text of the
user's own. The answer is `null` when the user cancelled, typed a blank custom answer, or gave an answer that does
not fit the action, when the request line is malformed but has a readable `id`, and when nobody can answer (a
`--headless` or `--acp-server` run). Treat `null` as "do not go ahead". A line that carries the marker but no readable
`id` gets no reply and is passed on as ordinary output; a malformed line with a readable `id` is passed on as output
as well as answered `null`.

Coyote labels every question a tool asks `<tool> asks:`, with the name taken from the tool it ran, never from the
request line; any tool may ask any kind of question, `password` included.

A question and its options are shown as the tool sent them: a newline is a line break, and every other control or
escape character is written out as a visible escape such as `\x1b`, so nothing in them can vanish or move the
cursor. "Yes for this session" is kept for the exact question the tool sent, so a question that only looks the same
asks again.

On Unix, `COYOTE_PROMPT_REPLY` is a `/dev/fd/<n>` path to a pipe the tool inherits. On Windows it is a named pipe path
(`\\.\pipe\coyote-prompt-...`) the tool opens by name. Either way, read lines until one carries your `id`, and do not
wait for end of file: Coyote keeps the channel open while the tool runs. The channel answers one question at a time,
so do not ask from two threads or background subshells at once.

Two variables tell a tool what it can do:

| Variable              | Value                                                                                                                                        |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `COYOTE_PROMPT_REPLY` | The reply channel; set for every tool call and background job, unset when no channel could be opened                                          |
| `COYOTE_UI`           | `repl` or `tui` when a human can answer, `headless` when nobody can. Also set for graph script nodes. Branch on it before asking if you like |

**Do not read the terminal directly.** Under the [TUI](TUI) a tool that prompts on `/dev/tty` itself (a bare
`read </dev/tty`, a terminal prompt library) stalls: the UI owns the keyboard and the screen, so the user never sees
the prompt and what they type goes to the composer instead of the tool. Ask through the channel instead. The bundled
helpers do this for you and refuse to fall back to the terminal when `COYOTE_UI` is `tui`.

The bundled helpers speak the protocol and fall back to the terminal when there is no channel:

* **Bash:** `source "$LLM_PROMPT_UTILS_FILE"`; see [Bash Prompt Helpers](Bash-Prompt-Helpers#the-prompt-channel).
* **Python:** `prompt-utils.py`, loaded by path from `LLM_PROMPT_UTILS_PY`:

  ```python
  import importlib.util, os
  spec = importlib.util.spec_from_file_location("prompt_utils", os.environ["LLM_PROMPT_UTILS_PY"])
  prompt_utils = importlib.util.module_from_spec(spec); spec.loader.exec_module(prompt_utils)
  ```

* **TypeScript:** `prompt-utils.ts`, loaded by path from `LLM_PROMPT_UTILS_TS` through a file URL:

  ```typescript
  import { pathToFileURL } from "node:url";
  const prompt = await import(pathToFileURL(process.env.LLM_PROMPT_UTILS_TS!).href);
  ```

The Python tool shim (`run-tool.py`) exports `LLM_PROMPT_UTILS_PY`, the TypeScript tool shim (`run-tool.ts`) exports
`LLM_PROMPT_UTILS_TS`, and graph script nodes export both; agent tool shims export neither. The Python and
TypeScript helpers are `confirm`, `select`, `checkbox`, `input`, `password`,
`guard_operation` and `guard_path` (`guardOperation` and `guardPath` in TypeScript as well). `confirm` returns a
boolean, `select` the index of the chosen option (or the typed text, a string, for an answer of the user's own),
`checkbox` the chosen indices in option order, and `input` and `password` the text. Every helper returns `None`
(Python) or `null` (TypeScript) when the question was cancelled, a custom select answer was blank, the reply was
unusable, or the channel closed.

`guard_operation(question, operation)` (`guardOperation(question, operation)` in TypeScript) takes an optional
operation, sent on the line after the question, so "Yes for this session" covers only that exact operation.
`guard_path(path, question)` adds the resolved path on the line after the question unless the question already
names that resolved path, so the answer covers only that exact path. Anything different asks again. An empty question
is the default one, as in the Bash helpers.

## Custom Bash-Based Tools
To create a Bash-based tool, refer to the [custom bash tools documentation](Custom-Bash-Tools).

## Custom Python-Based Tools
Coyote supports tools written in Python.

Each Python-based tool must follow a specific structure in order for Coyote to be able to properly compile and
execute it:

* The tool must be a Python script with a `.py` file extension.
* The tool must have a `def run` function that serves as the entry point for the tool.
* The `run` function must accept parameters that define the inputs for the tool.
  * Always use type hints to specify the data type of each parameter.
  * Use `Optional[...]` to indicate optional parameters
* The `run` function must return a `str`.
  * For Python, this is automatically written to the `LLM_OUTPUT` environment variable, so there's no need to explicitly
    write to the environment variable within the function.
* The function must also have a docstring that describes the tool and its parameters.
  * Each parameter in the `run` function should be documented in the docstring using the `Args:` section. They should use the following format:
    * `<parameter_name>: <description>` Where
      * `<parameter_name>`: The name of the parameter
      * `<description>`: The description of the parameter
  * These are *very* important because these descriptions are what's passed to the LLM as the description of the tool,
    letting the LLM know what the tool does and how to use it.

It's important to note that any functions prefixed with `_` are not sent to the LLM, so they will be invisible to the LLM
at runtime.

Below is the [`demo_py.py`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/demo_py.py) tool definition that comes pre-packaged with
Coyote and demonstrates how to create a Python-based tool:

```python
import os
from typing import List, Literal, Optional


def run(
    string: str,
    string_enum: Literal["foo", "bar"],
    boolean: bool,
    integer: int,
    number: float,
    array: List[str],
    string_optional: Optional[str] = None,
    integer_with_default: int = 42,
    boolean_with_default: bool = True,
    number_with_default: float = 3.14,
    string_with_default: str = "hello",
    array_optional: Optional[List[str]] = None,
):
    """Demonstrates all supported Python parameter types and variations.
    Args:
        string: A required string property
        string_enum: A required string property constrained to specific values
        boolean: A required boolean property
        integer: A required integer property
        number: A required number (float) property
        array: A required string array property
        string_optional: An optional string property (Optional[str] with None default)
        integer_with_default: An optional integer with a non-None default value
        boolean_with_default: An optional boolean with a default value
        number_with_default: An optional number with a default value
        string_with_default: An optional string with a default value
        array_optional: An optional string array property
    """
    output = f"""string: {string}
string_enum: {string_enum}
boolean: {boolean}
integer: {integer}
number: {number}
array: {array}
string_optional: {string_optional}
integer_with_default: {integer_with_default}
boolean_with_default: {boolean_with_default}
number_with_default: {number_with_default}
string_with_default: {string_with_default}
array_optional: {array_optional}"""

    for key, value in os.environ.items():
        if key.startswith("LLM_"):
            output = f"{output}\n{key}: {value}"

    return output
```

## Custom TypeScript-Based Tools
Coyote supports tools written in TypeScript. TypeScript tools require [Node.js](https://nodejs.org/) and
[tsx](https://tsx.is/) (`npx tsx` is used as the default runtime).

Each TypeScript-based tool must follow a specific structure in order for Coyote to properly compile and execute it:

* The tool must be a TypeScript file with a `.ts` file extension.
* The tool must have an `export function run(...)` that serves as the entry point for the tool.
  * Non-exported functions are ignored by the compiler and can be used as private helpers.
* The `run` function must accept flat parameters that define the inputs for the tool.
  * Always use type annotations to specify the data type of each parameter.
  * Use `param?: type` or `type | null` to indicate optional parameters.
  * Use `param: type = value` for parameters with default values.
* The `run` function must return a `string` (or `Promise<string>` for async functions).
  * For TypeScript, the return value is automatically written to the `LLM_OUTPUT` environment variable, so there's
    no need to explicitly write to the environment variable within the function.
* The function must have a JSDoc comment that describes the tool and its parameters.
  * Each parameter should be documented using `@param name - description` tags.
  * These descriptions are passed to the LLM as the tool description, letting the LLM know what the tool does and
    how to use it.
* Async functions (`export async function run(...)`) are fully supported and handled transparently.

**Supported Parameter Types:**

| TypeScript Type   | JSON Schema                                      | Notes                       |
|-------------------|--------------------------------------------------|-----------------------------|
| `string`          | `{"type": "string"}`                             | Required string             |
| `number`          | `{"type": "number"}`                             | Required number             |
| `boolean`         | `{"type": "boolean"}`                            | Required boolean            |
| `string[]`        | `{"type": "array", "items": {"type": "string"}}` | Array (bracket syntax)      |
| `Array<string>`   | `{"type": "array", "items": {"type": "string"}}` | Array (generic syntax)      |
| `"foo" \| "bar"`  | `{"type": "string", "enum": ["foo", "bar"]}`     | String enum (literal union) |
| `param?: string`  | `{"type": "string"}` (not required)              | Optional via question mark  |
| `string \| null`  | `{"type": "string"}` (not required)              | Optional via null union     |
| `param = "value"` | `{"type": "string"}` (not required)              | Optional via default value  |

**Unsupported Patterns (will produce a compile error):**

* Rest parameters (`...args: string[]`)
* Destructured object parameters (`{ a, b }: { a: string, b: string }`)
* Arrow functions (`const run = (x: string) => ...`)
* Function expressions (`const run = function(x: string) { ... }`)

Only `export function` declarations are recognized. Non-exported functions are invisible to the compiler.

Below is the [`demo_ts.ts`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/demo_ts.ts) tool definition that comes pre-packaged with
Coyote and demonstrates how to create a TypeScript-based tool:

```typescript
/**
 * Demonstrates all supported TypeScript parameter types and variations.
 *
 * @param string - A required string property
 * @param string_enum - A required string property constrained to specific values
 * @param boolean - A required boolean property
 * @param number - A required number property
 * @param array_bracket - A required string array using bracket syntax
 * @param array_generic - A required string array using generic syntax
 * @param string_optional - An optional string using the question mark syntax
 * @param string_nullable - An optional string using the union-with-null syntax
 * @param number_with_default - An optional number with a default value
 * @param boolean_with_default - An optional boolean with a default value
 * @param string_with_default - An optional string with a default value
 * @param array_optional - An optional string array using the question mark syntax
 */
export function run(
  string: string,
  string_enum: "foo" | "bar",
  boolean: boolean,
  number: number,
  array_bracket: string[],
  array_generic: Array<string>,
  string_optional?: string,
  string_nullable: string | null = null,
  number_with_default: number = 42,
  boolean_with_default: boolean = true,
  string_with_default: string = "hello",
  array_optional?: string[],
): string {
  const parts = [
    `string: ${string}`,
    `string_enum: ${string_enum}`,
    `boolean: ${boolean}`,
    `number: ${number}`,
    `array_bracket: ${JSON.stringify(array_bracket)}`,
    `array_generic: ${JSON.stringify(array_generic)}`,
    `string_optional: ${string_optional}`,
    `string_nullable: ${string_nullable}`,
    `number_with_default: ${number_with_default}`,
    `boolean_with_default: ${boolean_with_default}`,
    `string_with_default: ${string_with_default}`,
    `array_optional: ${JSON.stringify(array_optional)}`,
  ];

  for (const [key, value] of Object.entries(process.env)) {
    if (key.startsWith("LLM_")) {
      parts.push(`${key}: ${value}`);
    }
  }

  return parts.join("\n");
}
```

# Custom Runtime
By default, Coyote uses the following runtimes to execute tools:

| Language   | Default Runtime | Requirement                    |
|------------|-----------------|--------------------------------|
| Python     | `python`        | Python 3 on `$PATH`            |
| TypeScript | `npx tsx`       | Node.js + tsx (`npm i -g tsx`) |
| Bash       | `bash`          | Bash on `$PATH`                |

You can override the runtime for Python and TypeScript tools using a **shebang line** (`#!`) at the top of your
script. Coyote reads the first line of each tool file; if it starts with `#!`, the specified interpreter is used instead
of the default.

**Examples:**

```python
#!/usr/bin/env python3.11
# This Python tool will be executed with python3.11 instead of the default `python`

def run(name: str):
    """Greet someone.
    Args:
        name: The name to greet
    """
    return f"Hello, {name}!"
```

```typescript
#!/usr/bin/env bun
// This TypeScript tool will be executed with Bun instead of the default `npx tsx`

/**
 * Greet someone.
 * @param name - The name to greet
 */
export function run(name: string): string {
  return `Hello, ${name}!`;
}
```

This is useful for pinning a specific Python version, using an alternative TypeScript runtime like
[Bun](https://bun.sh/) or [Deno](https://deno.com/), or working with virtual environments.
