In addition to being a CLI, Coyote also has a built-in REPL (Read-Execute-Print-Loop). This enables users to quickly try
out prompts, commands, configurations, and everything in between without having to modify the same command every time.

Start the REPL with `coyote --repl`, or set `ui: repl` in your config to make it the default. Plain `coyote` with no
flags or arguments opens the [TUI](TUI).

Everything works the same in both: the same commands, sessions, agents and tools. The REPL is there for people who
prefer the original AIChat look or a line-based prompt, so which one you use comes down to personal preference. Each
example on this page shows the TUI first, then the REPL.

---

# Features
The REPL has features that are intended to make your Coyote experience as easy and as enjoyable as possible! This includes
things like

* **Tab Autocompletion:** Every command in the REPL (i.e. everything that starts with a `.`) has fuzzy search auto 
  completions. 
  * `.<tab>` to complete REPL commands
  * `.<tab>` also offers enabled [macros](Macros) (with their descriptions) as top-level custom commands
  * `.model <tab>` to complete chat models
  * `.set <tab>` to complete configuration keys
  * `.set key <tab>` to complete configuration values
  * `.mcp auth <tab>` to complete remote MCP server names
  * `.macro <tab>` to complete macro names and the `enable`/`disable` subcommands
  * `.list <tab>` to complete the listable kinds (`roles`, `sessions`, `agents`, `rags`, `macros`, `skills`,
    `prompts`, `tools`, `mcp-servers`, `bundles`)
  * `.prompt <tab>` to complete MCP servers, then prompt names, then `key=` arguments, queried live from the
    running servers (see [`.prompt`](#prompt---invoke-an-mcp-server-prompt) below)
* **Multi-Line Prompts:** You can also type prompts that span more than one line to help organize your thoughts. This 
  can be done in the following ways:
  * `Ctrl-o` to open the current input buffer in your preferred editor (the value of `editor`, else `$VISUAL`, then `$EDITOR`)
  * You can paste multi-line text
  * You can type `:::` to start multi-line editing, and use `:::` to finish it.
  * And finally, you can use hotkeys like `{ctrl/shift/alt}+enter` or `ctrl-j` to insert a new line directly in the 
    REPL.
* **History Search** Press `ctrl+r` to search the REPL history, and navigate it with the up and down arrow keys
* [**Image Input:**](#pasting-images) Drag an image file onto the terminal, paste its path, or press `Ctrl+V` to
  put images in your message when the current model supports vision
* **Configurable Keybindings:** You can switch between `emacs` style keybindings or `vi` style keybindings
* [**Custom REPL Prompt:**](REPL-Prompt) You can even customize the REPL prompt to display information about the 
  current context in the prompt
* **Built-in user interaction tools:** When function calling is enabled in the REPL, the `user__select`, `user__confirm`,
  `user__input`, and `user__checkbox` tools are always available for interactive prompts. These are not injected in the
  one-shot CLI mode.
* **Two-stage Ctrl-C:** Pressing Ctrl-C while the model is working interrupts the turn so you can send another prompt.
  In a session, pressing it again at the idle prompt cancels any background work the interrupted turn left running;
  without a session, the first press cancels that work as well. The REPL prints this hint under the welcome banner,
  which appears only on a plain start, not when Coyote starts straight into an agent or a RAG. See
  [Interrupting a turn with background work](Sessions#interrupting-a-turn-with-background-work).

---

# Pasting Images
On a model that supports vision you can put images in a message straight from the REPL, without `.file`. Each image
is sent at the position you put it, between the pieces of text around it:

* **`Ctrl+V`** inserts an `[Image #N]` placeholder at the cursor. The image is sent where the placeholder stands, and
  deleting the placeholder from the line drops the image. `Backspace` or `Delete` next to a placeholder removes all of
  it in one keystroke.
* **An image path inside a line of text** stays in the text, and the image is sent right after the path.
* **A line of only image paths** queues them as **pending images**. Pending images are sent at the start of your next
  message, before the text you type. The default prompt shows how many are pending as `[N img]` (see the
  [`images` prompt variable](REPL-Prompt#variables)), and [`.clear images`](#clear-images---discard-pending-images)
  discards them.

## Dragging or pasting image paths
Terminals deliver a file dragged onto the window, or a copied file pasted with the terminal's own paste, as the file's
path. When a line contains nothing but paths to existing image files, Coyote queues them instead of sending anything:

```text
openai:gpt-4o)> /Users/me/Desktop/Screenshot\ 2025-06-01\ at\ 10.00.00.png
Attached 1 image(s): Screenshot 2025-06-01 at 10.00.00.png. Type your message, or .clear images.
openai:gpt-4o) [1 img]> What is wrong with this layout?
```

* **Accepted path forms:** absolute paths, paths relative to the current directory, `~/` paths, quoted paths (`'...'`,
  `"..."` or backticks), backslash-escaped characters such as `\ ` or `\(` (not on Windows), raw paths with unescaped
  spaces (as some terminals and multiplexers drop them), and `file://` URLs (percent-encoded characters are decoded).
* **Any `command_prefix`:** a line that starts with an image path is never parsed as a command, so a dragged
  `/Users/...` path still queues under the `slash` prefix, and `./shot.png` still queues under the `dot` prefix.
* **Content is checked:** a path counts as an image only when it has a PNG, JPEG, GIF or WebP extension and the file
  content really is one of those formats. A text file named `notes.png` is left as ordinary text.
* **At most 10 images per line.** Extra paths on a line of only images are ignored, and the notice says so
  (`...; 2 more ignored (at most 10 per line)`).
* **Duplicates are kept:** the same path given twice is attached twice.
* **Sending:** the next line you send carries every pending image ahead of its text, then the queue is empty again.
  The queue survives `.model`, `.session` and `.agent` switches.

A line that mixes text with image paths is sent with each image right after its path; the path text is kept. Pending
images still come first. Coyote prints what it attached, for example `Attached 2 image(s): before.png, after.png`. On
such a line, image paths beyond the 10th stay in the text.

Paths are queued on any model, but a model without vision support refuses the next message while images are pending
(see [Vision models and image limits](#vision-models-and-image-limits)); run `.clear images` or switch to a vision
model. A mixed line with no pending images is still sent on such a model, as text only, with the notice
`Images not attached: the model '<model>' does not accept images.`

If a pending image file is deleted before you send, the send fails with
`Unable to prepare the message (pending images can be discarded with .clear images)` and the queue is kept.

## Pasting from the clipboard with `Ctrl+V`
Press `Ctrl+V` to paste from the system clipboard. On Windows, `Alt+V` does the same, because Windows terminals usually
keep `Ctrl+V` for their own paste. Whatever you have typed so far stays in the input line. Coyote reads the clipboard
in this order:

1. **Copied image files** (for example, image files copied in Finder or Explorer) are used from where they are. No copy
   is made.
2. **Image data** (a screenshot taken to the clipboard, or "Copy Image" in a browser) is saved as a PNG under
   `<cache_dir>/pasted-images/`. Files are named by the SHA-256 of their content, so pasting the same image
   again reuses the file. On Unix the directory is created with `0700` permissions and each file with `0600`.
3. **Text** is inserted at the cursor, like a normal paste.

Each pasted image puts an `[Image #N]` placeholder at the cursor, numbered from 1 in the line you are writing:

```text
openai:gpt-4o)> Something here [Image #1] Something else [Image #2]
```

On send, that message goes out as the text `Something here`, the first image, the text `Something else` and the second
image, in that order. The placeholder is the confirmation that a paste worked; nothing else is printed and pasted
images do not count towards `[N img]`.

When colour is on (`highlight: true` and `NO_COLOR` unset), placeholders are shown in green, the main colour of the
default prompt, so they stand out from typed text. Only placeholders with a pasted image behind them are coloured; a
number typed by hand with no image stays plain.

* **Deleting a placeholder** from the line means its image is not sent. `Backspace` right after a placeholder, or
  `Delete` right before one, removes the whole placeholder at once (in emacs mode and vi insert mode). The other
  placeholders keep their numbers and their images.
* **Typing a placeholder twice** sends its image twice, and both copies count towards the
  [per-message limit](#vision-models-and-image-limits).
* **Unknown numbers stay text:** a placeholder number with no pasted image behind it, for example `[Image #7]` typed
  by hand, is sent as ordinary text.
* **A line of only placeholders** is sent, carrying just the images.
* **Placeholders last for one line.** Once you submit a line, or discard it with `Ctrl+C`, its placeholders no longer
  refer to anything and the next image paste is `[Image #1]` again.
* **A refused line loses its pasted images.** When a line with pasted images is refused (the model does not accept
  images, or the message is over the limits), the error ends with
  `Pasted images were discarded; paste them again after fixing this.`

A copy of only non-image files inserts the clipboard's text (often the file names) if it has any, and otherwise prints
`Copied files are not images.` The file icon a file manager puts on the clipboard is never attached.

Every press pastes again, so pressing `Ctrl+V` twice with the same image inserts `[Image #1]` and then `[Image #2]`, and
the image is sent twice. On a model without vision support, image content is refused straight away with the
[does not accept images error](#vision-models-and-image-limits); text still pastes.

When the REPL starts, Coyote removes PNG files in `<cache_dir>/pasted-images/` that have not been pasted for 24 hours;
pasting an image again counts as a fresh paste. It is also safe to delete the directory or any file in it yourself, as
long as no pending image or placeholder points there: an image whose file is gone fails when you send.

### Why `Cmd+V` cannot paste a screenshot
The paste shortcut of your terminal (`Cmd+V` on macOS, `Ctrl+Shift+V` on most Linux terminals) is handled by the
terminal application itself. Coyote never sees the key press; the terminal types the clipboard's **text** into the
input, and a terminal has no way to pass image data to the program running inside it. A screenshot on the clipboard
therefore pastes nothing. `Ctrl+V` is different: the terminal passes it to Coyote as an ordinary key, and Coyote then
reads the system clipboard directly, images included.

kitty and WezTerm bind `Ctrl+Shift+V` to their own text paste by default, so it never reaches Coyote; use `Ctrl+V`,
which also inserts text when the clipboard holds text. To make `Ctrl+Shift+V` behave like `Ctrl+V` everywhere, remap
it in the terminal (this also changes it in every other program):

```
# kitty.conf
map ctrl+shift+v send_key ctrl+v

-- wezterm.lua, inside config.keys
{ key = 'V', mods = 'CTRL|SHIFT', action = wezterm.action.SendKey { key = 'v', mods = 'CTRL' } },
```

Some terminals claim `Ctrl+V` for their own text paste too (Windows Terminal, the VS Code terminal, some Linux
terminals). There the key never reaches Coyote and only text is pasted. On Windows, use `Alt+V`; elsewhere, unbind
`Ctrl+V` in the terminal's settings, or drag the image file onto the terminal instead.

### Clipboard limitations
Image paste needs access to the system clipboard. Where there is none, `Ctrl+V` prints
`Clipboard unavailable: no system clipboard` and keeps your typed input. This happens in headless environments and
SSH sessions without a display, and on Wayland compositors that do not support the data-control protocol. Clipboard
image paste under WSL is not supported.

Dragging or pasting image paths, and `.file`, work in all of these.

## Vision models and image limits
Only models with `supports_vision: true` accept images. A model without the flag is treated as not supporting vision,
and sending it images fails with:

```text
The model '<model>' does not accept images. Switch to a vision-capable model, or set 'supports_vision: true' on this model in your config if it does support them.
```

Catalog models carry the flag already. For a custom or OpenAI-compatible model that does accept images, set
`supports_vision: true` on it (see [Clients: Model Settings](Clients#model-settings)).

Coyote prepares every image before sending it:

* **Per image:** images larger than 2000 px on their longest side or 5 MB are resized to fit, and re-encoded as PNG,
  or as JPEG when the PNG would still be too large. Smaller images are sent unchanged.
* **Per message:** one message carries at most 20 images and 20 MB, counting pending images, `[Image #N]`
  placeholders and image paths together. More than that fails before anything is sent, with
  `This message carries N images (X MB); the limit is 20 images and 20 MB per request.`, followed by
  `Remove some with .clear images.` when images are pending, or `Paste fewer images or use .clear images.` when
  pasted images were on the line too.
* **History:** each request carries at most 20 images (20 MB) across the whole conversation. Once the history goes
  over either limit, the oldest images are dropped in batches of 10 (or 10 MB) rather than one at a time, so the
  start of the conversation stays the same for several turns and the provider's prompt cache keeps working. With 21
  to 30 images the oldest 10 are dropped, with 31 to 40 the oldest 20, and so on. Your current message's own images
  are never dropped. Dropped images are replaced in the outgoing request by a note such as
  `[1 image(s) omitted: older image dropped to stay within the request size limit]`; the saved session is unchanged.
  On a model without vision support, every image in the history is dropped this way, so you can switch models
  mid-session.
* **Context accounting:** each image counts as about 1600 tokens, so sessions with images are compressed sooner.

---

# REPL Commands
All REPL commands begin with a `.` to indicate that they're not part of a prompt. The following list details the 
commands available in Coyote:

`help` as the only argument of `.mcp`, `.tool`, `.skill`, `.vault`, `.client`, `.model`, `.role`, `.rag`, `.session`
or `.agent` prints that command's usage, for example `.session help`. A role, session, RAG, agent, model or skill
named `help` wins: the command uses it instead. In the [TUI](TUI#pop-ups), these commands on their own open a
pop-up for their area.

## `.model` - Change the current LLM
When browsing models in the REPL, use the following legend to understand the purpose of each column in the model table:
```
openai:gpt-4o     128000 /     4096  |       5 /     15
|                 |            |             |       |
|                 |            |             |       `- output price ($/1M)
|                 |            |             `- input price ($/1M)
|                 |            |
|                 |            `- max output tokens
|                 `- max input tokens
`- model id
```
After the prices, each row ends with capability icons: an eye if the model supports vision (multi-modal input), a
hammer-and-pick if it supports function calling, and a brain if it supports configurable reasoning effort.

![model in the TUI](./images/repl/tui-model.gif)

In the REPL:

![model](./images/repl/model.gif)

For more information about how to add models to Coyote, refer to the [clients documentation](Clients).
To add a provider without leaving Coyote, use [`.client add`](#client-add---add-a-model-provider-client).

### The models pop-up
In the [TUI](TUI#pop-ups), `.model` or `.models` on its own (or `Alt+O`, then `o`) opens the models pop-up. It lists
every chat model grouped by client, with `(needs sign-in)` after a client you have not signed in to yet. The columns
are the context window, the maximum output, the input and output prices per million tokens, the capability icons and
the reasoning levels; on a terminal narrower than 100 columns the prices and reasoning levels are left out. The
current model is marked, and the footer says which context a switch applies to.

![The models pop-up in the TUI](./images/models/tui-models-popup.gif)

`Enter` closes the pop-up and switches to the highlighted model with `.model <id>`; during a turn it says
`Wait for the reply to finish` instead. `c` puts `.model <id>` in the composer without running it. The
[clients pop-up](Clients#the-clients-pop-up) opens this pop-up filtered to one client (`m`).

`.model help` prints `Usage: .model <name> (add a provider with .client add)`, unless a model is named `help`.

## `.client add` - Add a model provider client
The `.client add` command runs the provider wizard for one new client and appends it to the `clients:` list in
`config.yaml`, the same as `coyote --add-client`. The current session keeps the clients it started with; restart
Coyote to use the new one.

For more information about client names, where the API key is stored and what happens when `config.yaml` cannot be
edited, refer to the [clients documentation](Clients#adding-a-client).

## `.client remove` - Remove a model provider client
`.client remove <name>` takes the client out of the `clients:` list in `config.yaml`, after asking, and keeps a
backup of the file. Restart Coyote for the change to take effect. See
[Removing a client](Clients#removing-a-client) for what it checks first.

## `.role` - Role management
Coyote offers the following commands to manage your roles:

| Command      | Description                                                             |
|--------------|-------------------------------------------------------------------------|
| `.role`      | Create or switch to a role                                              |
| `.info role` | Show information about the active role                                  |
| `.edit role` | Open the active role's configuration file in your preferred text editor |
| `.save role` | Save the active role and its configurations to a configuration file     |
| `.exit role` | Exit the active role                                                    |

![role in the TUI](./images/roles/tui-code.gif)

In the REPL:

![role](./images/roles/code.gif)

For more information about roles in Coyote and how to build them, refer to the [roles documentation](Roles).

## `.temp-role` - Set a temporary role using a prompt
If you need to create a temporary role that you want to discard after use, you use `.temp-role`. `.temp-role`-based
roles cannot be persisted to a file and saved.

> **Renamed from `.prompt`:** this command used to be called `.prompt`. That name now invokes MCP server prompts
> (see [`.prompt`](#prompt---invoke-an-mcp-server-prompt) below). If you have muscle memory or macros built around
> `.prompt <text>`, update them to `.temp-role <text>`. The CLI flag followed the same rename: use `--temp-role <text>`
> (the old `--prompt` flag is unbound and rejected).

![prompt-role in the TUI](./images/roles/tui-prompt-role.gif)

In the REPL:

![prompt-role](./images/roles/prompt-role.gif)

## `.prompt` - Invoke an MCP server prompt
MCP servers can expose [prompts](MCP-Servers#prompts): named, parameterized message templates that are rendered
server-side, so the server can embed live data the client never sees. `.prompt` invokes one and submits the rendered
result as your chat input:

```
.prompt <server> <name> [key=value ...]
```

For example:

```
.prompt my-server summarize_ticket key=PROJ-42
```

* **Arguments are named**, matching the prompt's declared argument names (MCP prompt arguments have no positional
  order). Values containing spaces can be quoted: `key="some value"`.
* **Missing required arguments are prompted for interactively**, one at a time, before the prompt is fetched.
* **The result is submitted as your chat input**, exactly as if you had typed it. Multi-message prompts are flattened
  into a single user message with `[user]` / `[assistant]` labels marking each original message's role. The flattened
  text is never parsed as a REPL command or shell line, so prompt content beginning with `.` or `!` is chatted
  verbatim, not executed.
* **Authentication errors surface here.** If the server's token has expired (or it was never authenticated),
  `.prompt` reports the auth-required error the same way `mcp_invoke` does; run `.mcp auth <server>` to recover.

Discover available prompts with `.list prompts`, which prints a `server / name / description / args` table across
all enabled servers.

**Tab completion** is staged and queries the running MCP servers live on every TAB press (bounded by a 2-second
timeout per query):

| Input                            | Suggestions                                                                                 |
|----------------------------------|-----------------------------------------------------------------------------------------------|
| `.prompt <TAB>`                  | Enabled, running servers that advertise the prompts capability                              |
| `.prompt <server> <TAB>`         | That server's prompt names, with descriptions                                               |
| `.prompt <server> <name> <TAB>`  | `key=` suggestions for the prompt's arguments, with required ones marked; keys you've already typed are excluded |

An empty completion list is silent by design: it means the server is not running or authenticated, or has no
prompts, and is not a bug. Completion never starts a server and never triggers an authentication flow; an
enabled-but-unauthenticated (or stopped) server simply shows nothing at TAB. Auth recovery happens at invocation,
where `.prompt` surfaces the actual error.

> **Macro shadowing:** built-in commands win name collisions, so a user macro named `prompt` is shadowed by this
> command. `.list macros` marks it `shadowed (built-in)`, and you can still run it explicitly with
> `.macro prompt [args...]`.

## `.skill` - Skill management
Skills are modular knowledge or capability packs the LLM can load and unload mid-conversation. Multiple skills can be
loaded at once; their instructions stack and their tools/MCP servers union with the active role/agent/session.

> **Requires function calling.** Skills depend on Coyote's function calling system. If `function_calling_support: false`
> in your global config, the `.skill load` and `.skill unload` commands refuse, and the model cannot load skills itself.

| Command                | Description                                                                                       |
|------------------------|---------------------------------------------------------------------------------------------------|
| `.skill loaded`        | List currently-loaded skills in this session                                                      |
| `.skill load <name>`   | Load a skill into the current context (validates policy + compatibility, then refreshes scope)    |
| `.skill unload <name>` | Unload a loaded skill, releasing any MCP servers it pulled in                                     |
| `.skill <name>`        | Open the skill in `$EDITOR`. Creates a scaffolded `SKILL.md` if missing                           |

To edit an existing skill without the create-if-missing fallback, use `.edit skill <name>` (see the [.edit](#edit-modify-configuration-files) section).

For more information about skills, including frontmatter fields, visibility/enforcement, auto-unload behavior, and the
bundled built-in skills, see the [skills documentation](Skills).

## `.session` - Session management
Use the following commands to manage sessions in Coyote:

| Command             | Description                                                                                 |
|---------------------|---------------------------------------------------------------------------------------------|
| `.session`          | Start or switch to a session                                                                |
| `.empty session`    | Clear all messages for the active session                                                   |
| `.undo`             | Remove the last exchange from the session and restore your prompt for editing               |
| `.compress session` | Compress the session messages now using the `summarization_prompt` setting (`.compress session [keep_last]`; the optional number overrides `compression_keep_last` for this run, `0` folds everything). See [Session Compression](Session-Compression) |
| `.info session`     | Display information about the active session, including the compression settings, derived limits and live numbers (see [Session Compression](Session-Compression#reading-the-numbers)) |
| `.edit session`     | Open the active session's configuration in your preferred text editor                       |
| `.save session`     | Save the active session to a `session` configuration file (`.save session [name] [--workspace\|--global]`; without a flag the session is re-saved where it lives) |
| `.fork`             | Fork the active session into a new named copy in the same scope (`.fork [name]`)            |
| `.exit session`     | Exit the active session                                                                     |

![sessions in the TUI](./images/sessions/tui-sessions.gif)

In the REPL:

![sessions](./images/sessions/sessions-example.gif)

For more information on sessions, including workspace-local sessions and the `--workspace`/`--global` flags, refer to
the [sessions documentation](Sessions). A [graph agent](Graph-Agents) holds a session when its `graph.yaml` carries a
`session:` block; `.session` inside a graph agent without the block answers with an error that names the block (see
[Graph Agents > Sessions](Graph-Agents#sessions)).

## `.agent` - Chat with an AI agent
Coyote lets you build OpenAI GPT-style agents. The following commands let you interact with and manage your agents in 
Coyote:

| Command              | Description                                                                                  |
|----------------------|----------------------------------------------------------------------------------------------|
| `.agent`             | Use an agent                                                                                 |
| `.starter`           | Display and use conversation starters for the active agent                                   |
| `.run`               | Run the graph with this prompt, skipping intent routing                                      |
| `.clear todo`        | Clear the todo list and stop auto-continuation (requires `auto_continue: true` on the agent) |
| `.edit agent-config` | Open the agent configuration in your preferred text editor                                   |
| `.info agent`        | Display information about the active agent                                                   |
| `.exit agent`        | Leave the active agent                                                                       |

![agent in the TUI](./images/agents/tui-sql.gif)

In the REPL:

![agent](./images/agents/sql.gif)

For more information on agents in Coyote and how to create them, refer to the [agents documentation](Agents). `.agent
<name> <session>` engages a session on a [graph agent](Graph-Agents) only when its `graph.yaml` carries a `session:`
block; without the block the command answers with an error that names the block.

## `.run` - Run the graph with this prompt, skipping intent routing
Inside a [graph agent](Graph-Agents) whose `graph.yaml` carries a `session:` block, every message you type is first
routed: `run` sends it through the graph, `chat` answers it from the session instead (see
[Graph Agents > Sessions](Graph-Agents#sessions)). `.run` skips the router and runs the graph with the text that follows
it:

```
.run <prompt>
```

The prompt is seeded as `{{initial_prompt}}` exactly as a routed `run` would be, and the exchange, the run record and
the `COYOTE_GRAPH_ROUTE=forced` hook variable follow from it. On a graph agent without the block, or with no session
engaged, `.run` runs the graph just as a bare prompt does. Inside a config agent it errors: `.run only applies to
graph-based agents`.

`.run` is a built-in command, so a user [macro](Macros) named `run` is reached through `.macro run`.

After `.run <prompt>`, `.undo` restores the bare prompt into the input buffer, so pressing Enter sends it through the
router rather than forcing a run again.

## `.clear todo` - Clear the todo list
Clears the todo list and stops auto-continuation. This command is available in any context (agents, sessions,
roles, or bare mode) as long as `auto_continue` is enabled.

This is useful when:
- You gave a custom response that changes or cancels the current task
- The model is stuck in auto-continuation with stale todos
- You want to start fresh

For more information, see the [Todo System documentation](TODO-System).

## `.clear images` - Discard pending images
Discards every [pending image](#pasting-images) without sending it. Coyote reports how many it discarded with
`Cleared N pending image(s).`, or prints `No pending images.` when nothing was queued. This command is available in any
context.

Use it when you queued the wrong image, queued the same one twice, or switched to a model that does not accept images.

## `.rag` - Chat with documents
RAG (Retrieval Augmented Generation) enables you to load documents into the LLM so you can ask questions about it or 
complete tasks using the documents as additional context.

| Command              | Description                                                                                                       |
|----------------------|-------------------------------------------------------------------------------------------------------------------|
| `.rag`               | Initialize or access a RAG                                                                                        |
| `.rag attach <name>` | Attach a RAG to an existing remote [Qdrant](RAG#qdrant---attaching-an-existing-collection) collection (read-only) |
| `.edit rag-docs`     | Add or remove documents from the active RAG using your preferred text editor                                      |
| `.rebuild rag`       | Rebuild the active RAG from scratch, re-embedding every document                                                  |
| `.sources rag`       | Show a works-cited of the sources used in the last query                                                          |
| `.info rag`          | Display information about the active RAG                                                                          |
| `.exit rag`          | Exit the active RAG                                                                                               |

![rag in the TUI](./images/rag/tui-persistent-rag.gif)

In the REPL:

![rag](./images/rag/persistent-rag.gif)

For more information about RAG in Coyote and how to utilize it, refer to the [rag documentation](RAG).

## `.macro` - Execute or manage a macro
Macros in Coyote are like "scripts" of commands and they double as Coyote's **custom commands**: any enabled macro can
be invoked directly as a top-level command (`.my-macro args`), with tab completion alongside the built-ins. By default
macros run in isolated environments (they don't use any active settings and can't affect your current context), but a
macro can opt onto your live context with `isolated: false` in its definition.

| Command                   | Description                                                                           |
|---------------------------|-----------------------------------------------------------------------------------------|
| `.<name> [args...]`       | Run an enabled macro as a top-level custom command (built-in commands win name collisions) |
| `.macro <name> [args...]` | Run a macro explicitly; also works for macros shadowed by a built-in command's name        |
| `.macro <name>`           | If `<name>` doesn't exist, starts the interactive macro creator                            |
| `.macro enable <name>`    | Add a single macro to the global enabled list                                              |
| `.macro disable <name>`   | Remove a single macro from the global enabled list                                         |

Availability is scoped with `enabled_macros` (global/role/agent/session, most-specific wins) and macros can also be
loaded per-project from `.coyote/macros/` in the working directory. `.list macros` shows every macro's source, isolation,
and state.

![macro in the TUI](./images/macros/tui-macros.gif)

In the REPL:

![macro](./images/macros/macros-example.gif)

For more information on macros in Coyote and how to create them, refer to the [macros documentation](Macros).

## `.file` - Read files and use them as input
Coyote lets you specify any number of documents that you can load and use as ephemeral RAG to chat with the LLM. To see
what files or values you can pass to it, simply run the command `.file` with no arguments:

```shell
openai:gpt-4o)> .file
Usage: .file <file|dir|url|%%|cmd>... [-- <text>...]
```

![ephemeral-rag in the TUI](./images/rag/tui-ephemeral-rag.gif)

In the REPL:

![ephemeral-rag](./images/rag/ephemeral-rag.gif)

Image files (PNG, JPEG, GIF and WebP, recognized by their content) go through the same checks as
[pasted images](#vision-models-and-image-limits): they are refused on models without `supports_vision`, resized to fit
2000 px and 5 MB, and older images are dropped once a request goes over 20 images (20 MB). The same applies to
`coyote -f`. Image URLs are downloaded up to 50 MiB, and audio, video and SVG URLs fail with
`Unsupported media type '<type>': only PNG, JPEG, WebP and GIF images can be attached`.

For more information about ephemeral RAG, refer to the [ephemeral RAG documentation](RAG#ephemeral-rag).

## `.vault` - Manage the Coyote vault
The Coyote vault lets users store sensitive secrets and credentials securely so that there's no plaintext secrets
anywhere in your configurations.

![vault in the TUI](./images/vault/tui-vault-demo.gif)

In the REPL:

![vault](./images/vault/vault-demo.gif)

For more information about the Coyote vault, refer to the [vault documentation](Vault).

## `.continue` - Continue the previous response
When you have a response that exceeds the context length, you can use the `.continue` command to continue the generation
of the last response.

![continue in the TUI](./images/repl/tui-continue.gif)

In the REPL:

![continue](./images/repl/continue.gif)

## `.recover` - Recover from an interrupted agentic session

When a long-running agentic session is interrupted for one reason or another, e.g. by an API error (rate limits,
network failures, token exhaustion, etc.) or a Ctrl+C during generation, Coyote checkpoints the session state
at the point of failure. `.recover` lets you resume from that checkpoint without losing the tool calls and
context accumulated before the error:

```
.recover [message]
```

If you don't provide a message, Coyote sends `"Please continue from where you left off."` The model receives the full
session history up to the interruption, including all completed tool calls and their results, followed by your
recovery message, and continues from there.

**Requires an active session.** `.recover` is only available when a session is open. Without a session, interrupted
context is not preserved and there is nothing to recover from.

See [Error Recovery](Sessions#error-recovery) in the sessions documentation for more detail.

## `.regenerate` - Regenerate the last response
If ever your response is interrupted, or you want to try generating it again, you can use the `.regenerate` command to do
this without having to retype your query:

![regenerate in the TUI](./images/repl/tui-regenerate.gif)

In the REPL:

![regenerate](./images/repl/regenerate.gif)

## `.undo` - Undo the last exchange
Removes the last user prompt and LLM response from the active session and restores the original prompt text
directly into the input buffer, ready for editing or re-sending.

```
.undo
```

Calling `.undo` multiple times walks backward through the conversation history one exchange at a time. It errors
with "Nothing to undo" once the session has no more messages to remove.

> **Requires an active session.** `.undo` is only available when a session is open. Outside a session, conversation
> history is not tracked in memory, so there is nothing to walk back.

> **Discarding an interrupted response:** If you pressed Ctrl+C during a streaming response (see
> [Mid-Stream Interruption](Sessions#mid-stream-interruption)), the partial response was saved to the session.
> Use `.undo` to remove it and restore your original prompt if you want to start fresh rather than continue from the
> partial output.

Note that `.undo` only modifies the in-memory session state. The append-only `messages.md` log is not affected.
If you save the session after undoing (via `.save session` or automatic save-on-exit), the saved file will reflect
the trimmed history.

> **Prompts with images:** in the REPL, `.undo` of a prompt that carried pasted images gives back only its text,
> with the `[Image #N]` placeholders removed; paste the images again before re-sending. `.file` attaches its images
> after the text rather than where placeholders stand, so it cannot rebuild the same prompt. The [TUI](TUI) gives the
> images back with the line.

> **Compressed sessions:** `.undo` can only walk back through the uncompressed message tail. If the session has been
> compressed (via `.compress session` or automatic compression), exchanges that were folded into the compressed
> summary cannot be undone. `.undo` will return "Nothing to undo" once the uncompressed tail is exhausted, even
> if compressed history exists. This is the same limitation as `.regenerate`.

## `.reasoning` - Set the reasoning effort level
For models that support configurable reasoning (such as `gpt-5.6-sol`, `claude-opus-4-7`, `gemini-3-flash-preview`,
etc.), you can control how much effort the model applies to each response:

```
.reasoning <level>
```

Tab completion shows only the levels supported by the currently active model. Common level sets:

| Provider / Model family        | Supported levels                                |
|--------------------------------|-------------------------------------------------|
| Anthropic (most models)        | `low`, `medium`, `high`, `max`                  |
| Anthropic (`opus-4-7` and up)  | `low`, `medium`, `high`, `xhigh`, `max`         |
| OpenAI o-series                | `low`, `medium`, `high`                         |
| OpenAI `gpt-5.5`               | `medium`, `high`, `xhigh`                       |
| OpenAI `gpt-5.6-*`             | `none`, `low`, `medium`, `high`, `xhigh`, `max` |
| Gemini 2.5+                    | `minimal`, `low`, `medium`, `high`              |

`.reasoning <level>` is equivalent to `.set reasoning_effort <level>`. To clear the override and return to the
model's default, run `.set reasoning_effort null`.

> **Note:** Using `.reasoning` inside a graph-based agent is not supported. Graph agents manage their own per-node
> model configuration and do not expose a top-level reasoning effort toggle.

## `.copy` - Copy the last response to your clipboard
If you're trying to copy the last response (like copying some code), you can use the `.copy` command to copy the entire
last response to your system clipboard:

![copy in the TUI](./images/repl/tui-copy.gif)

In the REPL:

![copy](./images/repl/copy.gif)

## `.redraw` - Redraw the screen after terminal glitches
Terminal multiplexers can mangle the viewport without Coyote knowing: Zellij, for example, wipes a pane's visible rows
when a stacked pane collapses and expands again, leaving you staring at a blank screen with the last response gone.
`.redraw` gets it back:

- `.redraw` clears the screen and reprints the last turn of the conversation (your prompt, any tool-call summaries, and
  the final response).
- `.redraw session` clears the screen and replays the whole session, exactly as if you had just loaded it.

Ctrl+L only clears the screen; `.redraw` clears it *and* brings the content back. In both cases the old screen is
scrolled into the terminal's scrollback rather than erased, so nothing you could still scroll up to is lost.

## `.set` - Adjust runtime settings
You can use `.set` to adjust select settings at runtime. This is useful when you're experimenting with settings and want
to know how they'll affect Coyote. To persist the changes you make, be sure to update them in the global configuration 
file.

The following settings can be adjusted at runtime:

| Setting                    | Type    | Description                                                                                                                                                                 |
|----------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `auto_continue`            | boolean | Enable/disable the [Todo System](TODO-System) auto-continuation                                                                                                             |
| `max_auto_continues`       | integer | Maximum number of automatic continuations                                                                                                                                   |
| `inject_todo_instructions` | boolean | Inject default todo instructions into the system prompt                                                                                                                     |
| `continuation_prompt`      | string  | Custom continuation prompt (supports multi-word values; `null` to reset)                                                                                                    |
| `temperature`              | float   | Model temperature parameter                                                                                                                                                 |
| `top_p`                    | float   | Model top-p parameter                                                                                                                                                       |
| `reasoning_effort`         | string  | Reasoning effort level for models that support it (e.g. `low`, `medium`, `high`); supported levels vary by model; `null` to reset to the model's default                    |
| `enabled_tools`            | string  | Comma-separated list of enabled tools (e.g. `fs_ls,fs_cat` or `all`); the saved YAML config also accepts a list form                                                        |
| `enabled_mcp_servers`      | string  | Comma-separated list of enabled MCP servers (e.g. `atlassian,slack` or `all`); the saved YAML config also accepts a list form                                                  |
| `mcp_tools.<server>`       | string  | Per-server MCP [tool whitelist](MCP-Servers#restricting-mcp-tools-tool-whitelists) patterns, comma-separated (e.g. `.set mcp_tools.atlassian get*,search*`); `null` removes that server's entry, and bare `.set mcp_tools null` clears the current layer's whole map |
| `enabled_skills`           | string  | Comma-separated list of enabled [skills](Skills) (e.g. `git-master,ai-slop-remover`); `null` clears the override                                                            |
| `enabled_macros`           | string  | Comma-separated list of enabled [macros](Macros) at the global level (e.g. `standup,review-work`); `null` clears the list, re-enabling all macros                            |
| `save_session`             | boolean | Whether to auto-save sessions                                                                                                                                               |
| `compression_threshold`    | integer | Token threshold for session compression                                                                                                                                     |
| `compression_keep_last`    | integer | Upper bound on recent messages kept verbatim after [compression](Session-Compression); the kept tail is also limited by a token budget. Inside a session this sets a session-level override (`null` clears it); outside a session it sets the global value. `0` (default) keeps nothing |
| `max_tool_result_chars`    | integer | Maximum characters from a single tool result forwarded to the model; `0` or omitted disables the cap                                                                        |
| `max_output_tokens`        | integer | Maximum output tokens for the current model                                                                                                                                 |
| `dry_run`                  | boolean | Enable/disable dry run mode                                                                                                                                                 |
| `function_calling_support` | boolean | Enable/disable function calling                                                                                                                                             |
| `mcp_server_support`       | boolean | Enable/disable MCP server support                                                                                                                                           |
| `skills_enabled`           | boolean | Master switch for [skills](Skills). Accepts `true`, `false`, or `null` (inside a session, `null` clears the session-level override; otherwise resets to the default `true`) |
| `stream`                   | boolean | Enable/disable streaming                                                                                                                                                    |
| `save`                     | boolean | Enable/disable saving responses                                                                                                                                             |
| `highlight`                | boolean | Enable/disable syntax highlighting                                                                                                                                          |
| `raw_markdown`             | boolean | When `true`, render markdown as raw text with syntax highlighting only. When `false` (default), the rich markdown renderer transforms syntax (headings, bold, lists, etc.) into styled terminal output |

![set in the TUI](./images/repl/tui-set.gif)

In the REPL:

![set](./images/repl/set.gif)

## `.tool` / `.mcp enable|disable` - Toggle a single tool or MCP server
Setting `enabled_tools` or `enabled_mcp_servers` via `.set` requires retyping the whole comma-separated list. The
`.tool` and `.mcp` toggles adjust one entry at a time instead:

| Command                    | Description                                                                       |
|----------------------------|-----------------------------------------------------------------------------------|
| `.tool enable <name>`      | Add a single tool to the enabled list in the current context                      |
| `.tool disable <name>`     | Remove a single tool from the enabled list in the current context                 |
| `.mcp enable <server>`     | Add a single MCP server to the enabled list and start it                          |
| `.mcp disable <server>`    | Remove a single MCP server from the enabled list and stop it                      |

These write through the same layer cascade as `.set` (session > agent > role, else the global in-memory config), and the
confirmation message tells you which layer was written. Tab completion is state-aware: `enable` offers only entries
not currently enabled, `disable` offers only the current list. Under an agent, `.mcp enable/disable` works differently;
see the last note below.

Notes on edge cases:

* Entries enabled indirectly through a `mapping_tools`/`mapping_mcp_servers` alias cannot be disabled individually;
  disable the alias or set the full list via `.set` instead.
* Disabling an MCP server that a loaded [skill](Skills) granted keeps it running until the skill is unloaded.
* In an agent context, `.tool enable/disable` adjusts a runtime-only filter over the agent's tool pool. It is not part
  of the agent's configuration file, meaning agents always start with their full pool (own functions plus
  `global_tools`) and it can never enable a tool the agent didn't declare; names outside the agent's pool are rejected.
  While no filter is set the full pool is active, so enabling is a no-op and the first disable materializes the pool
  into a concrete list minus that tool. The filter is in-memory only and resets when the agent is reloaded. Graph
  agents are the exception: they define tools per-node via `tools:` in `graph.yaml`, so `.tool` and
  `.set enabled_tools` are rejected there.
* Under an agent you started yourself, `.mcp enable <server>` adds a server on top of the agent's `mcp_servers` for
  now (kept in the session if one is active, otherwise in memory) without touching the agent's configuration, and
  `.mcp disable <server>` removes one you added. The agent's own servers cannot be disabled this way; change them with
  `.edit agent-config`. Graph agents and spawned sub-agents reject both commands. See
  [Adding MCP Servers to an Agent at Runtime](MCP-Servers#adding-mcp-servers-to-an-agent-at-runtime).

## `.edit` - Modify configuration files
The `.edit` command lets you modify configuration files for the current mode of the REPL. It will open the selected 
configuration in your preferred text editor. It lets you modify the following configurations:

* `.edit config` - Modify the global configuration
* `.edit mcp-config` - Modify the MCP servers configuration file (`mcp.json`)
* `.edit role` - Modify the active role's configuration
* `.edit session` - Modify the active session's configuration
* `.edit agent-config` - Modify the active agent's configuration
* `.edit rag-docs` - Add or remove documents from the active RAG
* `.edit skill <name>` - Modify an existing skill by name

## `.delete` - Delete configurations from Coyote
The `.delete` command allows you to delete entities in Coyote without having to directly run `rm -rf` on the configuration 
directory or file corresponding to the target entity. You can use it to delete the following entities:

* `.delete role` - Delete select roles
* `.delete session` - Delete select sessions
* `.delete macro` - Delete select macros
* `.delete skill` - Delete select skills
* `.delete rag` - Delete select RAGs
* `.delete agent-data` - Delete select agent's configurations and all tools

## `.list` - List available assets
The `.list` command lists the assets of a given kind, making them discoverable without relying on tab completion:

| Command              | Description                                                                                                                                   |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `.list roles`        | List all roles (including built-ins)                                                                                                          |
| `.list sessions`     | List saved sessions for the current context                                                                                                   |
| `.list agents`       | List installed agents, with their descriptions when available                                                                                 |
| `.list rags`         | List all RAGs                                                                                                                                 |
| `.list macros`       | List all macros                                                                                                                               |
| `.list bundles`      | List installed bundles with their source, version, ref pin, and drift status (see [Bundles](Bundles))           |
| `.list skills`       | List skills available in this context, with descriptions and a `(loaded)` marker for active skills                                            |
| `.list prompts`      | List MCP prompts across all enabled servers (live listing), with each prompt's server, description, and arguments                            |
| `.list tools`        | List the tools that can be enabled/disabled via `.tool [enable\|disable] <name>` (excludes internal tools; in an agent context, lists the agent's tool pool) |
| `.list mcp-servers`  | List the MCP servers that can be enabled/disabled via `.mcp [enable\|disable] <name>` (configured servers plus mapping aliases); servers with an active [tool whitelist](MCP-Servers#restricting-mcp-tools-tool-whitelists) are tagged `[filtered]` |
| `.list todo`         | Print the todo list as a markdown task list, sub-todos indented and removed items struck through with their reason (requires `auto_continue`) |

`.list skills` honors the same visibility and policy filters as the model-facing `skill__list` tool, so it shows exactly what the model can load in the current role/agent/session context.

`.list todo` shows every item, including the ones the model removed, which `.info todo` leaves out. An empty list
prints `No todos in the running list.` See [Removed Items](TODO-System#removed-items) for an example.

## `.install` - Reinstall bundled assets
Coyote's built-in agents, macros, and tool functions (and an MCP config template) are written to your configuration
directory on first run and are **not** overwritten afterward, so your local edits survive Coyote updates. The `.install`
command force-overwrites a category of bundled assets with the versions packaged in the current Coyote build. This is useful
when an update ships improved built-ins you want to adopt.

| Command               | Description                                                                                                                       |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `.install agents`     | Reinstall the built-in agents                                                                                                     |
| `.install macros`     | Reinstall the built-in macros                                                                                                     |
| `.install skills`     | Reinstall the built-in skills                                                                                                     |
| `.install functions`  | Reinstall the built-in tool functions (leaves your `mcp.json` alone)                                                              |
| `.install hooks`      | Refresh the built-in [hook](Hooks) scripts across all three hook locations, prompting per conflicting file (inert until wired up) |
| `.install mcp-config` | Merge new bundled MCP servers into `mcp.json` (existing servers are preserved)                                                    |

The same operation is available from the command line: `coyote --install-builtins <category>` (e.g.
`coyote --install-builtins agents`).

`.install` prompts for confirmation before overwriting anything. Assets you created yourself are never touched. Only
Coyote's own bundled assets are replaced. The `hooks` category additionally prompts per conflicting file
(`keep`/`replace`/`keep-all`/`replace-all`/`abort`) instead of overwriting local edits outright; non-interactive runs
keep your edits.

`.install mcp-config` merges the bundled MCP server list into your existing `mcp.json`. Only servers not already
present in your file are added; your existing servers and any custom secret references are left untouched. This
behaves consistently with the other install categories, which also leave your own customizations alone.

## `.install <source>` - Install and update bundles

Besides category names, `.install` accepts a git source or an installed bundle's name. It installs agents, roles,
skills, macros, tools, and MCP servers from any git repository whose layout mirrors Coyote's user config directory.
This is the primary mechanism for sharing and reusing Coyote configurations; an installed repo is tracked as a
**bundle** you can list, update, and uninstall.

| Command                                  | Description                                                                         |
|------------------------------------------|-------------------------------------------------------------------------------------|
| `.install <git-url>`                     | Install everything the repo provides                                                |
| `.install <owner>/<repo>`                | Shorthand; expands to `https://github.com/<owner>/<repo>`                           |
| `.install <owner>/<repo> --git-host <h>` | Expand the shorthand against a different git host                                   |
| `.install <source>#<ref>`                | Pin to a tag, branch, or commit (e.g. `#v1.0.0`, `#main`)                           |
| `.install <source> --filter <category>`  | Restrict to one of `agents`, `roles`, `skills`, `macros`, `functions`, `mcp-config` |
| `.install <source> --force`              | Skip all conflict prompts; overwrite local files unconditionally                    |
| `.install <bundle-name>`                 | Update an installed bundle from its recorded source                                 |

The CLI equivalent is `coyote --install <source-or-name>` (with `--git-host`, `--filter`, and `--install-force`
accepting the same values). Use `.list bundles` to see what's installed and `.uninstall <name>` to remove a bundle.

See [Bundles](Bundles) for the expected repo layout, conflict resolution, secret handling,
and the [coyote-bundle-template](https://github.com/Dark-Alex-17/coyote-bundle-template) starter you can fork.

## `.uninstall` - Uninstall a bundle

The `.uninstall` command removes a bundle installed with `.install`: it deletes the files the bundle owns, removes the
`mcp.json` entries it added, and drops its record. Files you've modified locally are kept unless you confirm their
deletion, and anything the bundle never owned is left untouched.

| Command                    | Description                                                                  |
|----------------------------|------------------------------------------------------------------------------|
| `.uninstall <name>`        | Uninstall by bundle name (see `.list bundles`)                               |
| `.uninstall <source-url>`  | Uninstall by the source URL the bundle was installed from                    |
| `.uninstall <owner>/<repo>`| Match against recorded sources; multiple matches show an interactive selector |

The CLI equivalent is `coyote --uninstall <name>` (add `--yes` to skip confirmation prompts).

## `.update` - Update Coyote

The `.update` command updates the Coyote binary itself to the latest release,
without leaving the REPL to run a separate installer.

| Command             | Description                                          |
|---------------------|------------------------------------------------------|
| `.update`           | Update to the latest release                         |
| `.update latest`    | Update to the latest release                         |
| `.update <version>` | Update to a specific release (e.g. `.update v0.4.0`) |

A version may be given either bare (`0.4.0`) or `v`-prefixed (`v0.4.0`). If Coyote
is already on the requested version, it says so and makes no changes; otherwise
it downloads the matching build, replaces the binary, and reports the new
version. **Restart Coyote** for the update to take effect.

If Coyote was installed via Homebrew or `cargo install`, `.update` prints a
warning (updating in place desyncs your package manager) and asks for
confirmation before continuing; for those installs, prefer `brew upgrade coyote`
or `cargo install --locked coyote-ai`.

`.update` cannot be run from inside a macro. The same operation is available on
the command line as `coyote --update`. For full CLI details, including the 
`--force` flag for non-interactive updates, see the [Installation documentation](Installation).

## `.info` - Display information about the current mode
The `.info` command provides useful information about different modes that Coyote may be operating in. It's helpful if you
want a quick understanding of the system info, a role's configuration, an agent's configuration, etc.

The following entities are supported:

| Command         | Description                                                                                                                                                                        |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `.info`         | Display system information (identical to the `--info` flag)                                                                                                                        |
| `.info role`    | Display information about the active role                                                                                                                                          |
| `.info session` | Display information about the active session                                                                                                                                       |
| `.info agent`   | Display information about the active agent                                                                                                                                         |
| `.info rag`     | Display information about the active RAG                                                                                                                                           |
| `.info mcp-server <server>` | Show a running MCP server's transport, capabilities, and [tool whitelist](MCP-Servers#restricting-mcp-tools-tool-whitelists) layers, with a per-tool allowed/hidden breakdown |
| `.info tools`   | List every tool that would be sent in the next chat completion request (composed across role, agent, skills, and MCP filters). Errors when `function_calling_support` is disabled. |
| `.info todo`    | Show the current todo list driving auto-continuation (goal, progress count, and per-task status). Only available when `auto_continue` is enabled.                            |

## `.mcp auth` - Authenticate with an OAuth-protected MCP server

Some remote MCP servers (such as Notion, Jira, etc.) require OAuth authentication before they can be used.
Run this command once per server to complete the authorization flow:

```
.mcp auth <server-name>
```

where `<server-name>` matches the key in your `mcp.json` file. Tab completion is available.

**What happens:**
1. Coyote discovers the server's OAuth endpoints automatically via [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) metadata discovery.
2. If the server supports [Dynamic Client Registration (RFC 7591)](https://www.rfc-editor.org/rfc/rfc7591), Coyote registers itself automatically, meaning no `oauth.clientId` configuration is required.
3. Your browser opens to the server's authorization page. Log in and approve access.
4. The token is saved to `<cache_dir>/coyote/oauth/` and loaded automatically on subsequent startups.
5. Tokens are refreshed automatically when they expire.

**If a server requires authentication but you haven't run `.mcp auth` yet**, Coyote will skip that server at startup
with a warning rather than failing outright. The warning tells you exactly which command to run.

The same flow is available outside the REPL via `coyote mcp auth <server-name>` (or
`coyote --auth-mcp <server-name>`).

For full configuration options and an example for Notion, see the [MCP Servers documentation](MCP-Servers#oauth-authentication).

## `.authenticate [<client>]` - Authenticate a client via OAuth
With no argument, `.authenticate` starts the OAuth flow for the current model's client; `.authenticate <client>`
starts it for the named client, whatever model you are on. Tab completes the client names. The client must meet both
conditions:
* The client supports OAuth (See the [clients documentation](Clients#providers-that-support-oauth) for supported clients)
* The client is configured in your Coyote configuration to use OAuth via the `auth: oauth` property

## `.exit` - Exit an agent/role/session/rag or the Coyote REPL itself
The `.exit` command is used to move between modes in the Coyote REPL.

| Command         | Description             |
|-----------------|-------------------------|
| `.exit role`    | Exit the active role    |
| `.exit session` | Exit the active session |
| `.exit agent`   | Exit the active agent   |
| `.exit rag`     | Exit the active RAG     |
| `.exit`         | Exit the Coyote REPL    |

## `.help` - Show the help guide
Just like with any shell or REPL, you sometimes need a little help and want to know what commands are available to you.
That's when you use the `.help` command.

## `!<command>` - Run an arbitrary shell command

Prefix any line with `!` to run the rest of the line as a shell command instead of sending it to the LLM. Output streams
straight to your terminal in real time, and you don't spend any tokens and no output is sent to the LLM.
In the [TUI](TUI#shell-commands) the output shows in the transcript instead, once the command finishes.

![A shell command's output in the TUI transcript, folded and opened again](./images/tui/bang-cmd.gif)

And the same in the REPL, where the output goes straight to your terminal:

![command-passthrough](./images/repl/command-passthrough.png)

Particularly useful inside [`coyote --sandbox`](Sandboxes) where you need to modify the sandbox itself without running 
`sbx exec <name> -- <command>`; e.g., `!apt-get install httpie`, `!git pull`, `!cargo build`,
or anything else you'd normally run in a terminal, without leaving the REPL.

### How it works

- The line is passed to your shell as `<SHELL> -c "<your command>"`. Note that Coyote does _not_ inspect or sanitize the 
  command, but rather the shell parses it. So pipes (`!ls | grep yaml`), redirects (`!cat > /tmp/out`), env-var 
  expansion (`!echo "$HOME"`), globbing (`!ls *.toml`), command substitution (`!grep ERROR $(ls *.log)`), and inline 
  env vars (`!FOO=bar cmd`) all work exactly like they do in a normal terminal.
- The `!` must be the **first** character of the line. Lines like ` !ls` (leading whitespace), `echo !foo` (inline `!`),
  or `! ` (just whitespace after) are not recognized as shell pass-through; The first two go to the LLM, the last
  prints a usage hint.
- Press `Ctrl-C` at any time to interrupt a long-running command. `SIGINT` propagates to the child shell; the command
  stops, `[exit 130]` prints, and you return to the prompt.
- If the command exits non-zero, `[exit N]` is printed. Successful commands return to the prompt silently.

### Limitations

- `!cd /tmp` does _not_ persist. Each `!cmd` runs in a fresh child shell, so subsequent `!pwd` will show the REPL's
  original working directory, not `/tmp`.
- The command is _not_ written to your shell's history file (`~/.bash_history`, `~/.zsh_history`). It is, however, saved 
  in the REPL's reedline history (use up-arrow to recall).
