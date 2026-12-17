Coyote supports function calling with various tools built-in to enhance LLM capabilities. All built-in tools for Coyote
are located in the [`functions/tools`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools) directory. These tools are also stored in your Coyote `functions`
directory, which is also where you'd go to add more tools.

**Pro Tip:** The Coyote functions directory can be found by running the following command:
```bash
coyote --info | grep functions_dir | awk '{print $2}'
```

---

# Built-In Tools
The following tools are built-in to Coyote by default, and their default enabled/disabled status is indicated. More about how tools can
be enabled/disabled can be found in the [Configuration](#configuration) section below.

| Tool                                                                                                                           | Description                                                                                                                                                                                                                          | Enabled/Disabled |
|--------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| [`ast_grep.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/ast_grep.sh)                           | Structural code search using AST patterns via [ast-grep](https://ast-grep.github.io/). Matches syntax trees instead of text <br>(e.g. `'$X.unwrap()'` finds every unwrap call regardless of formatting). Supports meta-variables (`$NAME`, `$$$`), <br>`--lang`, and `--glob` narrowing. Requires the `ast-grep` binary (see [Installation](Installation#prerequisites)); reports a <br>fallback hint when missing. Used by the `explore` agent for structure-aware searches.                                    | Enabled          |
| [`demo_py.py`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/demo_py.py)                             | Demonstrates how to create a tool using Python and how to use comments.                                                                                                                                                              | Disabled         |
| [`demo_sh.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/demo_sh.sh)                             | Demonstrate how to create a tool using Bash and how to use comment tags.                                                                                                                                                             | Disabled         |
| [`demo_ts.ts`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/demo_ts.ts)                             | Demonstrates how to create a tool using TypeScript and how to use JSDoc comments.                                                                                                                                                    | Disabled         |
| [`execute_command.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/execute_command.sh)             | Execute the shell command.                                                                                                                                                                                                           | Enabled          |
| [`execute_py_code.py`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/execute_py_code.py)             | Execute the given Python code.                                                                                                                                                                                                       | Enabled          |
| [`execute_sql_code.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/execute_sql_code.sh)           | Execute SQL code.                                                                                                                                                                                                                    | Disabled         |
| [`fetch_url_via_curl.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fetch_url_via_curl.sh)       | Extract the content from a given URL using cURL.                                                                                                                                                                                     | Enabled          |
| [`fetch_url_via_jina.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fetch_url_via_jina.sh)       | Extract the content from a given URL using Jina.                                                                                                                                                                                     | Disabled         |
| [`fs_cat.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_cat.sh)                               | Read the contents of a file at the specified path.                                                                                                                                                                                   | Enabled          |
| [`fs_read.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_read.sh)                             | Controlled reading of the contents of a file at the specified path  with line numbers, offset, and limit to read specific sections.                                                                                                  | Enabled          |
| [`fs_glob.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_glob.sh)                             | Find files by glob pattern. Returns matching file paths sorted by modification time.                                                                                                                                                 | Enabled          |
| [`fs_grep.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_grep.sh)                             | Search file contents using regular expressions. Returns matching file paths and lines.                                                                                                                                               | Enabled          |
| [`fs_ls.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_ls.sh)                                 | List all files and directories at the specified path.                                                                                                                                                                                | Enabled          |
| [`fs_mkdir.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_mkdir.sh)                           | Create a new directory at the specified path.                                                                                                                                                                                        | Enabled          |
| [`fs_patch.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_patch.sh)                           | Apply a patch to a file at the specified path. <br>This can be used to edit a file without having to rewrite the whole file.                                                                                                         | Enabled          |
| [`fs_rm.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_rm.sh)                                 | Remove a file or directory at the specified path.                                                                                                                                                                                    | Enabled          |
| [`fs_write.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/fs_write.sh)                           | Write the full file contents to a file at the specified path.                                                                                                                                                                        | Enabled          |
| [`get_current_time.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/get_current_time.sh)           | Get the current time.                                                                                                                                                                                                                | Enabled          |
| [`get_current_weather.py`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/get_current_weather.py)     | Get the current weather in a given location (Python implementation)                                                                                                                                                                  | Disabled         |
| [`get_current_weather.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/get_current_weather.sh)     | Get the current weather in a given location.                                                                                                                                                                                         | Enabled          |
| [`get_current_weather.ts`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/get_current_weather.ts)     | Get the current weather in a given location (TypeScript implementation)                                                                                                                                                              | Disabled         |
| [`search_arxiv.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/search_arxiv.sh)                   | Search arXiv using the given search query and return the top papers.                                                                                                                                                                 | Enabled          |
| [`search_wikipedia.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/search_wikipedia.sh)           | Search Wikipedia using the given search query. <br>Use it to get detailed information about a public figure, interpretation of a <br>complex scientific concept or in-depth connectivity of a significant historical <br>event, etc. | Enabled          |
| [`search_wolframalpha.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/search_wolframalpha.sh)     | Get an answer to a question using Wolfram Alpha. The input query should be <br>in English. Use it to answer user questions that require computation, detailed <br>facts, data analysis, or complex queries.                          | Disabled         |
| [`send_mail.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/send_mail.sh)                         | Send an email.                                                                                                                                                                                                                       | Disabled         |
| [`send_twilio.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/send_twilio.sh)                     | Send SMS or Twilio Messaging Channels messages using the Twilio API.                                                                                                                                                                 | Disabled         |
| [`web_search_coyote.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/web_search_coyote.sh)         | Perform a web search to get up-to-date information or additional context. <br>Use this when you need current information or feel a search could provide <br>a better answer. <br>Prefers the running session's model (`COYOTE_CURRENT_MODEL`) when it supports <br>native web search, falling back to `WEB_SEARCH_MODEL` (set `WEB_SEARCH_USE_CURRENT_MODEL=false` to always use the fallback).                                                         | Enabled          |
| [`web_search_perplexity.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/web_search_perplexity.sh) | Perform a web search using the Perplexity API to get up-to-date <br>information or additional context. Use this when you need current <br>information or feel a search could provide a better answer.                                | Disabled         |
| [`web_search_tavily.sh`](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/tools/web_search_tavily.sh)         | Perform a web search using the Tavily API to get up-to-date <br>information or additional context. Use this when you need current <br>information or feel a search could provide a better answer.                                    | Disabled         |

Details on what configuration, if any, is necessary for each tool can be found inside the tool file definition itself.

Built-in tools are written to your functions directory on first run and never overwritten afterward, so your edits are
preserved across Coyote updates. To discard local changes and reinstall the built-in tools from the current Coyote build,
run `coyote --install functions` (or `.install functions` in the REPL). Tools you created yourself are not affected, and
your `mcp.json` is left untouched. Use `coyote --install mcp-config` to reset that separately.

## Viewing Images with `fs_read` and `fs_cat`
When the model calls `fs_read` or `fs_cat` on a PNG, JPEG, GIF or WebP file, the tool attaches the image to its
result, so a model with `supports_vision` sees the picture itself rather than a description of the file. The images
go through the same preparation as [images you paste](REPL#vision-models-and-image-limits): they are validated,
resized to fit 2000 px and 5 MB, and count toward the 20-image (20 MB) budget of each request. A single tool
result carries at most 5 images.

The text part of the result names the file and points the model at the outcome:

```text
(image file: /home/you/shot.png, 48213 bytes; submitted for attachment, see attached_images or image_notes in this result)
```

Alongside it, the result gets an `attached_images` list (path, width, height, and the original size when the image was
resized) for every image that was attached, and an `image_notes` list for every image that was not, with the reason.
On a model without vision support nothing is attached, and the note for each image reads
`<path>: the current model does not accept images; ask the user to describe the image or switch to a vision-capable model`.
Background jobs started with `job__start` cannot attach images; there the text reads
`this tool cannot display images in this context` instead.

How the images reach the model depends on the provider. Claude, Bedrock and the OpenAI Responses API carry them
inside the tool result, and Gemini sends them in a user turn right after the function responses. Providers that use the OpenAI Chat
Completions format (`openai` and `openai-compatible` clients on the `chat` [wire](Clients#wire-api-openai-protocol),
such as Ollama, vLLM or OpenRouter, plus Azure OpenAI, Cohere and Mistral on Vertex AI) do not accept images in tool
messages, so Coyote sends them as an extra user message right after the tool messages. Strict chat backends may
reject a user message that directly follows a tool message; Mistral has historically done so. If a provider rejects
the request, switch to a model on another provider for image work.

The image support lives in the tool scripts themselves. Because built-in tools are never overwritten after the first
install, an existing installation keeps its old `fs_read.sh` and `fs_cat.sh` until you run `.install functions` (or
`coyote --install functions`). Custom tools can attach images the same way; see
[Custom Bash Tools: Attaching images](Custom-Bash-Tools#attaching-images-with-llm_attachments).

## Sandbox Compatibility

If you run Coyote inside a [Sandbox](Sandboxes), tools that need extra binaries or network access only work when
they're declared in a [kit under one of the discovery roots](Sandboxes#extending-the-sandbox-auto-discovered-mixins).
Two things cover the built-in tools:

- **Release image prerequisites:** The sandbox image already installs `jq`, `curl`, `git`, `uv`, `pandoc`, `bzip2`,
  `usql`, `iwec`, and `ast-grep` for you (the repo's `Dockerfile` is the full list). Built-in tools that depend on
  these need no further setup.
- **The one kit Coyote ships for them, `<config-dir>/functions/kits/built-in-tools/`:** written by
  `coyote --install functions` (or any normal `coyote` start), it allows the network domains the built-in tools and
  default MCP servers reach: Wikipedia, arxiv, jina, wttr, WolframAlpha, Perplexity, Tavily, Twilio, github MCP,
  atlassian MCP, ddg-search MCP, npm registry, and common Docker registries.

For tools you wrote yourself, see [Custom Tools: Sandbox Support](Custom-Tools#sandbox-support).

### Sandbox caveats

- Built-in tools that hit external services (e.g. `fetch_url_via_curl.sh`, the search tools, the weather tools) will
  fail silently inside a sandbox unless their domains are declared in some kit. The `built-in-tools` kit covers the
  built-in defaults; custom tools bring their own.
- Tool failures inside the sandbox often look like generic command failures or DNS errors. Check the [sandbox proxy
  log](Sandboxes#troubleshooting) before assuming the tool itself is broken.
- If a tool needs a binary that's not in the release image _and_ not installed by any kit, it will fail with
  `command not found` even though it works fine on your host. Add an install hook to the appropriate kit, then
  `sbx rm <name>` and re-run `coyote --sandbox --sandbox-name <name>` so the new sandbox picks it up.

# Configuration
Tools can be used in a handful of contexts:
* Inside a session
* Inside a role
* Inside an agent
* Globally (i.e. outside a session, role, or agent)

Each of these has a different configuration and interaction with the global configuration.

**Note:** For each configuration property listed below, the functions that are mentioned *only*
correspond to the tool scripts located in your Coyote `functions/tools` directory.

## Global Configuration
The global configuration is essentially what settings you want to have on by default when
you just invoke `coyote`. (Don't worry about agents, roles, or sessions yet. We'll get to them in a bit).

The following settings are available in the global configuration for tools:

```yaml
function_calling_support: true   # Enables or disables function calling in any context
mapping_tools:                   # Alias for a tool or toolset
  fs: 'fs_cat,fs_ls,fs_mkdir,fs_rm,fs_write'
enabled_tools: null              # Which tools to use by default.
                                 # Accepts either a YAML list or a comma-separated string. Examples:
                                 #   enabled_tools: fs,web_search_coyote
                                 #   enabled_tools:
                                 #     - fs
                                 #     - web_search_coyote
visible_tools:                   # Which tools are visible to be compiled (and are thus able to be defined in 'enabled_tools')
  #  - demo_py.py
  - execute_command.sh
```

A special not about `enabled_tools`: a user can set this to `all` to enable all available tools listed in the 
`visible_tools` section of your Coyote `config.yaml` file.
See the [Enabling/Disabling Global Tools](#enablingdisabling-global-tools) section below for more information on how tools
are globally enabled/disabled globally.

(See the [Configuration Example](https://github.com/Dark-Alex-17/coyote/blob/main/config.example.yaml) file for an example global configuration with all options.)

When running in REPL-mode, the `function_calling_support` and `enabled_tools` settings can be overridden using the 
`.set` command:

![Set function calling in the TUI](./images/tools/tui-global-settings-overrides-repl.png)

In the [REPL](REPL):

![REPL set function calling](./images/tools/global-settings-overrides-repl.png)

You'll notice that mentioned above, some tools are disabled while others are enabled. How is that determined?

## Enabling/Disabling Global Tools
The configured tools are enabled/disabled by looking at the values in the `visible_tools` array in your `config.yaml` 
file. This file is located in the root of the Coyote `config` directory. The location of the Coyote config varies by system,
so your config file can be found using the following command:

```bash
coyote --info | grep '^config_file' | awk '{print $2}'
```

Each line in the `visible_tools` array lists a tool.

If that line is commented out, then that tool is not included in the global tool set, and cannot be used in any context;
This means it will not be built, and even if enabled under `enabled_tools`, it still will not be available in any 
context.

## Role Configuration
When you create a role, you have the following global tool-related configuration options available to you:

```yaml
enabled_tools:                      # Which tools the role uses. Accepts a YAML list (as shown)
  - web_search_coyote               # or a comma-separated string (e.g. `enabled_tools: web_search_coyote`).
```

The values for `mapping_tools` are inherited from the [global configuration](#global-configuration).

For more information about roles, refer to the [Roles](Roles) documentation.

## Agent Configuration
When you create an agent, you have the following global tool-related configuration options available to you:

```yaml
global_tools:                 # Which global tools the agent uses
  - web_search_coyote.sh
  - fs_cat.sh
  - fs_ls.sh
```

The values for `mapping_tools` are inherited from the [global configuration](#global-configuration).

For more information about agents, refer to the [Agents](Agents) documentation.

For a full example configuration for an agent, see the [Agent Configuration Example](https://github.com/Dark-Alex-17/coyote/blob/main/config.agent.example.yaml) file.

# The Tools Pop-up
In the [TUI](TUI#pop-ups), `.tool` on its own (or `Alt+O`, then `t`) opens the tools pop-up. It lists the tools of
the current context, grouped into `Aliases` (your `mapping_tools`), `Built-in` and one `MCP · '<server>'` group per
MCP server, each with a `[x]` when it is on. The title and the footer name the context a switch applies to, such as
`role 'parser-fix'`. The details pane shows what the tool does and which layer sets it, including the alias that
turns it on.

![The tools pop-up in the TUI](./images/tools/tui-tools-popup.gif)

`Space` turns the highlighted tool on or off, with `.tool enable <name>` or `.tool disable <name>` (see
[`.tool`](REPL#tool--mcp-enabledisable---toggle-a-single-tool-or-mcp-server)). It waits while a turn runs, saying
`Wait for the reply to finish`. `c` puts that line in the composer without running it.

Two kinds of row can't be toggled on their own:

* An MCP tool: turn its server on or off in the [MCP servers pop-up](MCP-Servers#the-mcp-servers-pop-up) instead.
* A tool an alias turns on: turn the alias off instead, or set the list yourself with `.set enabled_tools`.

---

# Tool Error Handling
When tools fail, Coyote captures error information and passes it back to the model so it can diagnose issues and 
potentially retry or adjust its approach.

## Native/Shell Tool Errors
When a shell-based tool exits with a non-zero exit code, the model receives:

```json
{
  "tool_call_error": "Tool call 'my_tool' exited with code 1",
  "stderr": "Error: file not found: config.json"
}
```

The `stderr` field contains the actual error output from the tool, giving the model context about what went wrong.
If the tool produces no stderr output, only the `tool_call_error` field is included.

**Note:** Tool stdout streams to your terminal in real-time so you can see progress. Only stderr is captured for 
error reporting.

## MCP Tool Errors
When an MCP (Model Context Protocol) tool invocation fails due to connection issues, timeouts, or server errors,
the model receives:

```json
{
  "tool_call_error": "MCP tool invocation failed: connection refused"
}
```

This allows the model to understand that an external service failed and take appropriate action (retry, use an 
alternative approach, or inform the user).

MCP error text shown in your terminal is sanitized (escape sequences are stripped so a misbehaving server cannot
drive your terminal); the JSON payload the model receives keeps the raw message.

## MCP Tool Result Bounding
MCP tool results are bounded before they reach the model: text larger than 200 KiB is sliced with a truncation
marker, images and binary blobs are written to disk (with a metadata object returned in their place) instead of
being inlined as base64, and oversized structured content is replaced with a truncation marker. In-bounds results
pass through unchanged. See [MCP Servers: Bounded Tool Results](MCP-Servers#bounded-tool-results) for details.

The one exception is `image` content on a model with `supports_vision`: up to 5 images per result are attached so the
model can view them, and only the rest are spilled to `<cache_dir>/mcp-resources/`. Attached images are built only from
the image bytes inside the result, never from a path or URI the server supplies. Audio, resource blobs and
`mcp_read` results are spilled as before, and MCP calls run as background jobs never attach images.

## Why This Matters
Without proper error propagation, models would only know that "something went wrong" without understanding *what*
went wrong. By including stderr output and detailed error messages, models can:

- Diagnose the root cause of failures
- Suggest fixes (e.g., "the file doesn't exist, should I create it?")
- Retry with corrected parameters
- Fall back to alternative approaches when appropriate
