[MCP servers](https://modelcontextprotocol.io/docs/getting-started/intro) are essentially APIs designed specifically for LLMs that work like a remote repository of
tools for the model to access and extend its capabilities.

So think of it like this: Instead of having to write all your own custom tools to interact with different
services, those services can expose their functionality through an MCP server.

Coyote has first-class support for MCP servers.

As mentioned in the [Coyote Vault documentation](Vault), Coyote can inject sensitive
configuration data into your MCP configuration file to ensure that secrets are not hard-coded.

---

# Important Note
Be careful how many MCP servers you enable at one time, regardless of the context. When there is a significant
number of configured MCP servers, enabling too many MCP servers may overwhelm the context length of a model,
and quickly exceed token limits.

# MCP Server Configuration
Coyote stores the user-scope MCP server configuration file, `mcp.json`, directly in the Coyote configuration
directory (e.g. `~/.config/coyote/mcp.json` on Linux). You can find the resolved location of the file Coyote is
actually using with the following command:

```shell
coyote --info | grep mcp_config_file | awk '{print $2}'
```

> [!NOTE]
> **Historical location:** older Coyote versions stored this file at `functions/mcp.json` inside the `functions`
> directory. That location is still fully supported: if `<config-dir>/mcp.json` does not exist but
> `<config-dir>/functions/mcp.json` does, Coyote keeps using the historical file. Existing installs continue to
> work unchanged, and there is no need to move the file. If both files exist, `<config-dir>/mcp.json` wins.

The syntax for the `mcp.json` file matches [Claude Code's `.mcp.json` configuration format](https://docs.claude.com/en/docs/claude-code/mcp),
with one small difference: the `type` field is **always required** in Coyote, even for stdio servers (Claude Code
allows it to be omitted and infers `stdio` from the presence of a `command`). So any time you're looking to add
a new server, look at its docs and find the Claude Code configuration example. You should be able to use the
exact same configuration in your `mcp.json` file. Just make sure every entry has an explicit `type`.

**Note:** Coyote does not support Claude Code's `"streamable-http"` alias (use `"http"` instead) or `envFile`.
For secrets, use [Coyote Vault](Vault) interpolation rather than Claude Code's `${VAR}` shell-style expansion.
OAuth-protected remote servers are supported natively (see [OAuth Authentication](#oauth-authentication) below).

Every server entry **must** include a `"type"` field set to one of: `"stdio"`, `"http"`, or `"sse"`.

> **Prefer the CLI over hand-editing?** Skip to [Managing MCP Servers from the CLI](#managing-mcp-servers-from-the-cli)
> for `coyote mcp add`, `list`, `get`, and `remove` (or the `--mcp-add`, `--mcp-list`, `--mcp-get`, and `--mcp-remove`
> flags).

> **Running inside a [Docker Sandbox](Sandboxes)?** MCP servers often need extra network allowances beyond what the base
> kit provides. See [Sandbox Compatibility](#sandbox-compatibility) at the bottom of this page for details and
> common gotchas.

## Workspace-Local MCP Servers

In addition to the global `mcp.json`, Coyote automatically loads a workspace-local MCP config at startup.
This lets you ship project-specific MCP servers alongside your code without touching your global configuration.

Coyote checks the following locations in order and loads the **first** file it finds:

1. `.coyote/mcp.json`: the native location
2. `.coyote/.mcp.json`: Claude-style file name (leading dot) inside the workspace config directory
3. `.mcp.json`: project root; [Claude Code's project-scope convention](https://code.claude.com/docs/en/mcp)

```
<project-root>/
|-- .coyote/
|   `-- mcp.json       # same format as the global mcp.json (preferred)
`-- .mcp.json          # Claude Code-compatible fallback
```

This means a repository that only ships a Claude Code `.mcp.json` works with Coyote out of the box. The `.coyote/`
directory name is also customizable via the `COYOTE_WORKSPACE_CONFIG_DIR`
[environment variable](Environment-Variables), so you can point Coyote at another tool's config directory
(e.g. `.cursor/`, which holds an `mcp.json`) entirely.

The workspace file uses the exact same format as the global `mcp.json`, including [Vault](Vault) secret
interpolation via `{{SECRET_NAME}}` syntax. Workspace server names shadow global ones on collision. This means that
if both files define a server named `my-db`, the workspace version takes precedence.

When workspace MCP servers are loaded, Coyote prints a startup notice listing them:

```
Loading workspace MCP servers: my-db, project-search
```

**Error handling:** in both the global and the workspace file, a server whose entry references a missing vault secret
is skipped with a warning. Only that server is affected; every other server still starts. Invalid server specs in the
workspace file are also skipped with a warning. A workspace entry replaces a global entry of the same name whether the
workspace one loads or is skipped, so a skipped workspace server does not fall back to the global one. See
[Missing secrets](#missing-secrets) below.

### Opting out

To disable workspace MCP loading for a session, pass `--no-workspace-mcp`:

```shell
coyote --no-workspace-mcp
```

To disable it permanently in your config:

```yaml
no_workspace_mcp: true
```

### Pairing workspace MCPs with workspace skills

Workspace MCP servers can be referenced in `.coyote/skills/` skill frontmatter just like global servers:

```markdown
---
description: Run project-specific database queries.
enabled_mcp_servers: my-db
---
```

See [Workspace-Local Skills](Skills#workspace-local-skills) for details.

## Transport Types

Coyote supports three MCP transport types:

| Type    | Use Case                                                                                                                                                                                                         |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `stdio` | Spawns a local subprocess and communicates over stdin/stdout                                                                                                                                                     |
| `http`  | Connects to a remote server via [Streamable HTTP](https://modelcontextprotocol.io/docs/concepts/transports#streamable-http)                                                                                      |
| `sse`   | Connects to a remote server via the legacy [HTTP+SSE](https://modelcontextprotocol.io/docs/concepts/transports#http-with-sse) transport (deprecated in the MCP spec; prefer `http` where the server supports it) |

## Stdio Servers

Stdio is the standard transport for locally-installed MCP servers. Coyote spawns the process and communicates
over stdin/stdout:

```json
{
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "MY_SERVER_TOKEN", "ghcr.io/example/my-mcp-server"],
      "env": {
        "MY_SERVER_TOKEN": "YOUR_TOKEN"
      }
    }
  }
}
```

| Field     | Required | Description                              |
|-----------|----------|------------------------------------------|
| `type`    | yes      | Must be `"stdio"`                        |
| `command` | yes      | The executable to spawn                  |
| `args`    | no       | Arguments passed to the command          |
| `env`     | no       | Environment variables for the subprocess |
| `cwd`     | no       | Working directory for the subprocess     |
| `allowedTools` | no  | Tool-name patterns the model may call (see [Restricting MCP Tools](#restricting-mcp-tools-tool-whitelists)) |
| `initializeTimeout` | no | Seconds to wait for the server's initialize handshake; 0 disables the bound; default 300 |

## HTTP (Streamable HTTP) Servers

For remote MCP servers that support the Streamable HTTP transport:

```json
{
  "mcpServers": {
    "datadog": {
      "type": "http",
      "url": "https://mcp.datadoghq.com/api/unstable/mcp-server/mcp"
    }
  }
}
```

| Field                | Required | Description                                                                                                   |
|----------------------|----------|---------------------------------------------------------------------------------------------------------------|
| `type`               | yes      | Must be `"http"`                                                                                              |
| `url`                | yes      | The server endpoint URL                                                                                       |
| `headers`            | no       | Custom HTTP headers to include with every request                                                             |
| `oauth.clientId`     | no       | OAuth client ID. Omit to use Dynamic Client Registration (auto-registers on first `.mcp auth`)                |
| `oauth.callbackPort` | no       | Callback port for the OAuth redirect listener. Required when the server enforces a specific redirect URI port |
| `oauth.redirectHost` | no       | Hostname used in the OAuth redirect URI. Defaults to `127.0.0.1`. Set to `localhost` if the server's registered redirect URI uses that form instead (e.g. some Slack OAuth apps) |
| `allowedTools`       | no       | Tool-name patterns the model may call (see [Restricting MCP Tools](#restricting-mcp-tools-tool-whitelists))   |
| `initializeTimeout`  | no       | Seconds to wait for the server's initialize handshake; 0 disables the bound; default 300                     |

## SSE Servers

For remote MCP servers that use the legacy HTTP+SSE transport (deprecated in the MCP spec;
prefer `http` where the server supports it):

```json
{
  "mcpServers": {
    "my-sse-server": {
      "type": "sse",
      "url": "http://127.0.0.1:64342/sse",
      "headers": {
        "Authorization": "Bearer my-token"
      }
    }
  }
}
```

| Field                | Required | Description                                                                                                   |
|----------------------|----------|---------------------------------------------------------------------------------------------------------------|
| `type`               | yes      | Must be `"sse"`                                                                                               |
| `url`                | yes      | The server SSE endpoint URL                                                                                   |
| `headers`            | no       | Custom HTTP headers to include with every request                                                             |
| `oauth.clientId`     | no       | OAuth client ID. Omit to use Dynamic Client Registration (auto-registers on first `.mcp auth`)                |
| `oauth.callbackPort` | no       | Callback port for the OAuth redirect listener. Required when the server enforces a specific redirect URI port |
| `oauth.redirectHost` | no       | Hostname used in the OAuth redirect URI. Defaults to `127.0.0.1`. Set to `localhost` if the server's registered redirect URI uses that form instead (e.g. some Slack OAuth apps) |
| `allowedTools`       | no       | Tool-name patterns the model may call (see [Restricting MCP Tools](#restricting-mcp-tools-tool-whitelists))   |
| `initializeTimeout`  | no       | Seconds to wait for the server's initialize handshake; 0 disables the bound; default 300                     |

**Note:** Both `http` and `sse` types use the same underlying transport, which auto-negotiates the
protocol with the server. The `type` field primarily serves as documentation of which protocol the
server speaks. Neither type supports `command`, `args`, or `cwd` fields.

## OAuth Authentication

Some remote MCP servers require OAuth 2.0 authentication (e.g. Notion, Jira). Coyote supports these
natively, meaning no manual token management is required.

### Example: Notion

```json
{
  "mcpServers": {
    "notion": {
      "type": "http",
      "url": "https://mcp.notion.com/mcp"
    }
  }
}
```

That's it. Then in the REPL:

```
.mcp auth notion
```

Or from the command line:

```shell
coyote mcp auth notion
```

(or `coyote --auth-mcp notion`)

Your browser opens, you log into Notion, and the token is saved. On subsequent startups Coyote injects the token
automatically. When the token expires it is refreshed silently.

### How it works

1. **Discovery:** Coyote fetches `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`
   to find the server's authorization and token endpoints (per RFC 9728 / RFC 8414). No manual endpoint configuration needed.
2. **Dynamic Client Registration (RFC 7591):** If the server supports it (the Notion MCP server used in this example does), Coyote
   registers itself automatically and caches the client ID in `~/.cache/coyote/oauth/mcp_<name>_registration.json`. The
   `oauth_client_id` field is only needed when DCR is unavailable.
3. **PKCE authorization code flow:** A localhost callback server is bound on an ephemeral port (or the port specified by
   `oauth.callbackPort` if the server requires a fixed redirect URI). Your browser opens for login.
   The token is exchanged and stored in `<cache_dir>/oauth/mcp_<name>_oauth_tokens.json`.
   Inside a [sandbox](Sandboxes) the host browser cannot reach that callback, so Coyote asks you to paste the URL from
   the browser's connection error page instead (see
   [Sandbox and headless environments](Clients#sandbox-and-headless-environments)).
4. **Token injection:** On every connection to the server, Coyote loads the stored token (refreshing if expired) and injects
   it as an `Authorization: Bearer` header. No changes to `mcp.json` required.

### If authentication hasn't been run yet

If Coyote tries to connect to an OAuth-protected server at startup and gets an auth challenge, it
**warns and skips** the server rather than failing:

```
warn: MCP server 'notion' requires authentication. Run `.mcp auth notion` to authenticate.
```

Run `.mcp auth notion` (or `coyote mcp auth notion`, or `coyote --auth-mcp notion`) once to complete the flow, then
restart Coyote.

### Using a pre-existing client ID

If your organization pre-registers a client with the server (this is rare, as DCR handles this automatically for most servers):

```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "clientId": "your-registered-client-id"
      }
    }
  }
}
```

When `oauth.clientId` is set, DCR is skipped and the provided ID is used directly.

Some servers (e.g. Slack) pre-register an OAuth app with a specific redirect URI and require the callback to land on a
fixed port. Use `oauth.callbackPort` in that case:

```json
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp",
      "oauth": {
        "clientId": "1601185624273.8899143856786",
        "callbackPort": 3118
      }
    }
  }
}
```

Coyote's redirect URI uses `127.0.0.1` by default (e.g. `http://127.0.0.1:3118/callback`). If the OAuth app
you registered uses `localhost` instead, set `oauth.redirectHost` to match:

```json
{
  "mcpServers": {
    "notion": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp",
      "oauth": {
        "clientId": "your-slack-client-id",
        "redirectHost": "localhost"
      }
    }
  }
}
```

> **Note:** This only applies when using a pre-registered `clientId`. When DCR is used (no `clientId`
> configured), Coyote registers its own redirect URI so the host format never mismatches.

### Using a static token instead of OAuth

If the server issues long-lived tokens (e.g. Notion internal integrations), you can skip the OAuth flow
entirely and use a static `Authorization` header:

```json
{
  "mcpServers": {
    "notion": {
      "type": "http",
      "url": "https://mcp.notion.com/mcp",
      "headers": {
        "Authorization": "Bearer <your-notion-integration-token>"
      }
    }
  }
}
```

Use [Coyote Vault](Vault) to avoid storing the token in plaintext:

```json
{
  "headers": {
    "Authorization": "Bearer {{notion_token}}"
  }
}
```

## Secret Injection
As mentioned in the [Coyote Vault documentation](Vault), you can use Coyote Vault to inject secrets into your MCP configuration file.

In fact, this is why you need to set up your vault before using Coyote at all: the built-in MCP configuration
requires you set up some secrets to use it.

For more information about how to set up your vault and inject secrets, please refer to the [Coyote Vault documentation](Vault).

### Missing secrets

If a server's entry references a `{{NAME}}` that the vault does not have, Coyote does not start that server. It never
starts it with an empty value in place of the secret. Every other server starts normally.

At startup, and whenever the enabled tools are rebuilt, Coyote prints a warning such as:

```
Warning: MCP server 'github' was not started: the vault has no secret named GITHUB_TOKEN. Add it with `.vault add GITHUB_TOKEN` (or `coyote --add-secret GITHUB_TOKEN`) and restart coyote.
```

To fix it, add the secret and restart Coyote. There is no live reload. Until then, the model never sees any tools from
the skipped server.

Placeholders work in any JSON position, including non-string values such as `"initializeTimeout": {{TIMEOUT}}`, and
the same skip rule applies there.

In the REPL, a skipped server behaves as follows:

* `.list mcp-servers` marks it `(missing secret: NAME)`.
* `.info mcp-server <name>` and `.mcp enable <name>` show the warning, and `.mcp enable` does not enable it.
* `.mcp disable <name>` works as usual.
* `.set enabled_mcp_servers` accepts it, so it starts once the secret is added and Coyote is restarted.
* `.mcp auth <name>` and `coyote --auth-mcp <name>` stop with the same message, but only when that server itself is
  missing a secret.

> **Note:** Inside a [Docker Sandbox](Sandboxes) the vault is not active, so the message instead tells you to add the
> secret on the host with `coyote --add-secret NAME` and re-create the sandbox.

A missing secret is still fatal when it cannot be attributed to a server: a placeholder that is not inside any server
entry, or one glued to other text outside a string (e.g. `{{T}}000`), makes Coyote report the missing secret and not
start.

# The MCP Servers Pop-up

In the [TUI](TUI#pop-ups), `.mcp` on its own (or `Alt+O`, then `m`) opens the MCP servers pop-up. It lists every
server in your `mcp.json` files, grouped into `Enabled here` and `Not enabled`, with its kind (`stdio`, `http` or
`sse`), its state and how many tools it offers. The footer says which context the switches apply to, such as
`applies to session 'parser-fix'`.

![The MCP servers pop-up in the TUI](./images/mcp/tui-mcp-popup.gif)

| State                    | Meaning                                                                                  |
|--------------------------|------------------------------------------------------------------------------------------|
| `running`                | Started and offering its tools                                                           |
| `restart needed`         | In `mcp.json` but not loaded yet, for example a server you just added; restart Coyote    |
| `needs sign-in`          | An OAuth server with no token yet; press `a`                                             |
| `not running`            | Enabled here, but not started                                                            |
| `off`                    | Not enabled here                                                                         |
| `missing secret '<NAME>'`| Not started, because the vault has no secret it references (see [Missing secrets](#missing-secrets)) |

The details pane shows how the server starts (its command or URL), where it is enabled and which
[filter layers](#filter-layers) apply. For a running server, `Right` or `Enter` goes into the details, where `Enter`
unfolds its tools, resources and prompts; a tool a filter hides says which layer hides it.

| Key | Action                                                                          | Runs                            |
|-----|---------------------------------------------------------------------------------|---------------------------------|
| `e` | Enable the server in the current context                                        | `.mcp enable <name>`            |
| `d` | Disable it                                                                      | `.mcp disable <name>`           |
| `a` | Sign in to an OAuth server; opens the [Sign in pop-up](Clients#the-sign-in-pop-up) (not for `stdio` servers) | `.mcp auth <name>` |
| `v` | Add the secret the server is missing; opens the [vault pop-up](Vault#the-vault-pop-up) filtered to it | |
| `n` | Add a server, in the [MCP add form](#adding-a-server-in-the-tui)                | `.mcp add`                      |
| `E` | Edit `mcp.json` in your editor                                                  | `.edit mcp-config`              |
| `c` | Put the enable, disable or sign-in line in the composer without running it      |                                 |

A server that is not loaded yet (`restart needed`) can't be enabled, disabled or signed in to until you restart
Coyote. During a turn, `e`, `d`, `a` and `E` say `Wait for the reply to finish`; adding a server runs straight away
(see [Pop-ups > During a turn](TUI#during-a-turn)).

## Adding a server in the TUI

`n` in the MCP servers pop-up opens the `Add an MCP server` form over it:

![The Add an MCP server form in the TUI](./images/mcp/tui-mcp-add-form.gif)

* **Name** (required): letters, digits, `-` and `_` only.
* **Transport:** `stdio`, `http` or `sse`; `Left` and `Right` change it, and the fields below follow it.
* **Save to:** `user` (`~/.config/coyote/mcp.json`) or `workspace` (`.coyote/mcp.json`); see [Scope](#scope).
* For `stdio`: **Command** (required), **Arguments**, **Working dir** and **Environment** (`KEY=VALUE` items).
* For `http` and `sse`: **URL** (required), **Headers** (`Name: Value` items) and the optional OAuth fields
  **Client ID**, **Client secret** (a `{{NAME}}` reference, or blank), **Callback port** and **Redirect host** (see
  [OAuth Authentication](#oauth-authentication)).

Arguments, Environment and Headers hold a list: `Enter` on `+ add` adds an item and `Delete` removes the one under the
cursor. Each `{{NAME}}` [vault reference](#secret-injection) is tagged `in vault` or `not in vault` as you type. `Ctrl+S`
saves. If a server of that name is already in the file, Coyote asks before overwriting it, and it asks for each
missing secret the values reference and adds it to the vault. A `{{NAME}}` in the stdio command or its arguments is
not asked for: add that secret yourself before restarting (the form says so).

The `Server added` dialog then says where the server was written and which secrets went into the vault. Restart
Coyote to load the server; until then the pop-up lists it as `restart needed`. Adding a server only writes files, so
it works during a turn too.

# Managing MCP Servers from the CLI

Coyote provides the `coyote mcp` subcommands to add, list, inspect, remove, and authenticate MCP servers without
hand-editing `mcp.json`, and the `.mcp add` command adds one from the REPL or TUI. The surface mirrors [Claude Code's `claude mcp add`](https://docs.claude.com/en/docs/claude-code/mcp)
so muscle memory transfers over directly.

| Command                         | Flag form                     | What it does                                       |
|---------------------------------|-------------------------------|----------------------------------------------------|
| `coyote mcp add <NAME> ...`     | `coyote --mcp-add <NAME> ...` | Add a server                                       |
| `coyote mcp remove <NAME>`      | `coyote --mcp-remove <NAME>`  | Remove a server                                    |
| `coyote mcp list`               | `coyote --mcp-list`           | List all servers                                   |
| `coyote mcp get <NAME>`         | `coyote --mcp-get <NAME>`     | Show one server's config as JSON                   |
| `coyote mcp auth <NAME>`        | `coyote --auth-mcp <NAME>`    | Run the [OAuth flow](#oauth-authentication) for a server |

Each subcommand also has a flag form that does the same thing, so every example below can be written with it (for
example `coyote --mcp-add notion --transport http --url https://mcp.notion.com/mcp`). `coyote mcp --help` (or
`coyote mcp help`) lists the subcommands, and each has its own help with an example, as in `coyote mcp add --help`
or `coyote mcp help add`. `coyote mcp` on its own prints that help and exits `2`. `Tab` completes the subcommands
(`help` among them) and the server names after `remove`, `get`, and `auth`.

`mcp` is only a subcommand when it is the first word after `coyote`. To send a prompt that starts with the word `mcp`,
quote it: `coyote "mcp ..."`.

## Adding a server

### Stdio (local subprocess)

Use trailing `--` to separate Coyote's options from the server command:

```shell
coyote mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/dir
```

With environment variables:

```shell
coyote mcp add my-server --env MY_SERVER_TOKEN={{MY_SERVER_TOKEN}} \
  -- docker run -i --rm -e MY_SERVER_TOKEN ghcr.io/example/my-mcp-server
```

`--env` is repeatable (`--env KEY1=VAL1 --env KEY2=VAL2`). Any value wrapped in `{{NAME}}` is treated as a
[Vault](Vault) reference: if the secret is not already stored, Coyote will prompt you to add it interactively
(see [Automatic secret provisioning](#automatic-secret-provisioning) below).

### HTTP (Streamable HTTP)

```shell
coyote mcp add notion --transport http --url https://mcp.notion.com/mcp
```

With headers for static-token authentication:

```shell
coyote mcp add datadog --transport http \
  --url https://mcp.datadoghq.com/api/unstable/mcp-server/mcp \
  --header "Authorization: Bearer {{DATADOG_TOKEN}}"
```

`--header` is repeatable. For OAuth-protected servers, use `--client-id`, `--callback-port`, and `--redirect-host`
(see [OAuth Authentication](#oauth-authentication) for background on when each is needed):

```shell
coyote mcp add slack --transport http --url https://mcp.slack.com/mcp \
  --client-id 1601185624273.8899143856786 --callback-port 3118
```

### SSE (legacy HTTP+SSE)

```shell
coyote mcp add legacy --transport sse --url http://127.0.0.1:64342/sse
```

### Transport inference

You can usually omit `--transport`:

- If a trailing `--` command is present, the transport defaults to `stdio`.
- Otherwise it defaults to `http`.

Pass `--transport` explicitly when adding an `sse` server or when you want to be pedantic.

### Overwriting an existing server

By default, `coyote mcp add` prompts before overwriting an entry with the same name. Pass `--force` to skip the
prompt (`--mcp-force` is the same option, and is the spelling to use with the `--mcp-add` flag; a bare `--force`
outside `coyote mcp add` and `coyote mcp remove` belongs to `--update`):

```shell
coyote mcp add my-server --force -- docker run -i --rm ghcr.io/example/my-mcp-server
coyote --mcp-add my-server --mcp-force -- docker run -i --rm ghcr.io/example/my-mcp-server
```

Without a terminal to ask in, the overwrite is refused instead, and nothing is written:

```
Refusing to overwrite MCP server 'my-server' non-interactively. Re-run in a terminal or pass --mcp-force (--force with `coyote mcp`).
```


### From the REPL or TUI: `.mcp add`

`.mcp add` takes the same options as `coyote mcp add`, `--force` included:

```
.mcp add <name> [--transport <stdio|http|sse>] [--url <url>] [--scope <user|workspace>] [--env <KEY=VALUE>]...
         [--header <'Name: Value'>]... [--cwd <path>] [--client-id <id>] [--client-secret <secret>]
         [--callback-port <port>] [--redirect-host <host>] [--force] [-- <cmd> [args]...]
```

For example:

```
.mcp add notes -- python3 x.py
.mcp add docs --url https://docs.example.test/mcp --header "X-Team: docs"
```

`.mcp add` on its own, or with `--help`, prints this usage. Coyote asks before overwriting a server of the same name
(`MCP server '<name>' already exists in <path>. Overwrite?`) and asks for missing secrets as described in
[Automatic secret provisioning](#automatic-secret-provisioning). It then prints where the server went:

```
✓ Added MCP server 'notes' to /home/me/.config/coyote/mcp.json
Restart coyote to load it.
```

Declining the overwrite prints `Aborted. Use --force to overwrite without prompting.` and writes nothing. The server
loads the next time Coyote starts. In the [TUI](TUI#queued-input), a `.mcp add` typed during a turn waits for the turn
to end, since it may ask questions; the [MCP add form](#adding-a-server-in-the-tui) does the same job without waiting.

### Keep secrets out of the command line

Pass secrets as `{{NAME}}` [vault references](#secret-injection), not as literal values, in `--env`, `--header` and
`--client-secret`, whether you use `.mcp add`, `coyote mcp add` or `--mcp-add`. A reference keeps the secret out of `mcp.json`, and Coyote
asks for its value with masked input when the vault does not have it yet. A header such as
`"Authorization: Bearer {{TOKEN}}"` counts as a reference.

Coyote keeps a `.mcp add` line that holds a literal secret out of its own input history, in both the REPL and the
TUI. It cannot do the same for `coyote mcp add` or `coyote --mcp-add`: that line is typed into your shell, so it lands in your shell's
history.

Coyote does not detect a secret in a stdio server's command or its arguments after `--`, so that line still goes into
history and into `mcp.json`; pass the secret through `--env` as a `{{NAME}}` reference instead.

## Listing servers

```shell
coyote mcp list
```

Prints every server from both user and workspace scopes, one line per server with its transport and target. Restrict
with `--scope`:

```shell
coyote mcp list --scope workspace
```

## Inspecting a server

```shell
coyote mcp get my-server
```

Prints the JSON block for the named server. Coyote searches user scope first, then workspace scope. Use `--scope` to
restrict:

```shell
coyote mcp get my-db --scope workspace
```

## Removing a server

```shell
coyote mcp remove my-server
```

Prompts before deleting; without a terminal to ask in, it is refused the same way, with
``Refusing to remove MCP server 'my-server' non-interactively. Re-run in a terminal or pass --mcp-force (--force with `coyote mcp`).``
Skip the prompt with `--force` (or `--mcp-force`):

```shell
coyote mcp remove my-server --force
```

Coyote removes the server from the first scope it's found in (user first, then workspace). Use `--scope` to target
a specific file.

## Scope

The `--scope` option controls which file `coyote mcp add` / `remove` / `list` / `get` (and the `--mcp-add` /
`--mcp-remove` / `--mcp-list` / `--mcp-get` flags) read from or write to:

| Value       | File                                                                                          |
|-------------|-----------------------------------------------------------------------------------------------|
| `user`      | `~/.config/coyote/mcp.json` (global; the default)                                             |
| `workspace` | `.coyote/mcp.json` (project-local; created if missing)                                        |

For workspace scope, Coyote reads from the first existing file in the precedence order documented in
[Workspace-Local MCP Servers](#workspace-local-mcp-servers), and writes to `.coyote/mcp.json` when creating a new file.

## Automatic secret provisioning

Any string value passed to `--env`, `--header`, `--url`, `--client-id`, `--client-secret`, `--cwd`, or
`--redirect-host` is scanned for `{{NAME}}` [Vault](Vault) references. For each token whose secret isn't already
in your vault, Coyote will:

1. Ask `Vault secret 'NAME' is not stored yet. Add it to the vault now?` (default: yes)
2. On confirmation, ask for the value with masked input and add it to the vault

The literal `{{NAME}}` token is what gets written to `mcp.json`. Interpolation happens at load time. This means you
can safely commit a workspace `mcp.json` without exposing secret values.

If you decline a prompt, the add is aborted and no config changes are written. The same applies to `.mcp add` and
the [MCP add form](#adding-a-server-in-the-tui).

## Flag reference

The `coyote mcp` subcommands take the options below under the same names; the one difference is that they spell
`--mcp-force` as `--force` (`--mcp-force` works there too).

| Flag                              | Purpose                                                                            |
|-----------------------------------|------------------------------------------------------------------------------------|
| `--mcp-add <NAME>`                | Add a server                                                                       |
| `--mcp-remove <NAME>`             | Remove a server                                                                    |
| `--mcp-list`                      | List all servers                                                                   |
| `--mcp-get <NAME>`                | Show one server's config as JSON                                                   |
| `--mcp-force`                     | Skip overwrite / removal confirmation                                              |
| `--force`                         | The `coyote mcp add` / `coyote mcp remove` spelling of `--mcp-force`               |
| `--transport <stdio\|http\|sse>`  | Explicit transport (inferred if omitted)                                           |
| `--scope <user\|workspace>`       | Config file to read/write (default: `user`)                                        |
| `--url <URL>`                     | Endpoint for `http` / `sse` servers                                                |
| `--env KEY=VALUE`                 | Env var for `stdio` (repeatable)                                                   |
| `--header "Name: Value"`          | HTTP header for `http` / `sse` (repeatable)                                        |
| `--cwd <PATH>`                    | Working directory for `stdio`                                                      |
| `--client-id <ID>`                | OAuth client ID for `http` / `sse`                                                 |
| `--client-secret <SECRET>`        | OAuth client secret (use `{{NAME}}` to reference a vault secret)                   |
| `--callback-port <PORT>`          | OAuth callback port                                                                |
| `--redirect-host <HOST>`          | OAuth redirect host (`127.0.0.1` by default)                                       |
| `-- <cmd> [args...]`              | Stdio command + args (everything after `--` is passed to the server verbatim)      |

## Notes and caveats

- **`--mcp-list` / `--mcp-get` / `--mcp-remove` / `--mcp-add` are mutually exclusive.** Combining them in one
  invocation is a parse error. The subcommands run one at a time by design, and take no options other than their own:
  `coyote mcp list --model x` and `coyote mcp list --json` are usage errors (`unexpected argument`).
- **The trailing `-- <cmd>` is only meaningful for `coyote mcp add` (or `--mcp-add`) with `stdio` transport.** Passing
  it with `http` or `sse` transport is an error.
- **Existing behavior change:** because Coyote now supports `--` as a trailing separator, prompt text that literally
  starts with `-` needs to be quoted or preceded by `--`. This affects only unquoted hyphen-prefixed prompts, which
  are rare in practice.
- **OAuth completion is separate from adding.** `coyote mcp add` writes the config; you then need
  `coyote mcp auth <NAME>` (the same as `coyote --auth-mcp <NAME>`, or `.mcp auth <NAME>` in the REPL) to complete the
  OAuth authorization flow the first time.

# Default MCP Servers
Coyote ships with an `mcp.json` file that includes some useful MCP servers:

* [atlassian](https://github.com/atlassian/atlassian-mcp-server) - Interact with and manage Atlassian tools like Confluence and Jira.
* [docker](https://github.com/ckreiling/mcp-server-docker) - Manage your local Docker containers with natural language
* [ddg-search](https://github.com/nickclyde/duckduckgo-mcp-server) - Perform web searches with the DuckDuckGo search engine
* [iwe](https://github.com/iwe-org/iwe) - Navigate and manage large markdown knowledgebases (plan repos, specs, notes) as a structured
  graph. The server is rooted at the directory Coyote is launched from (`--project .`), runs fully locally (no network access needed),
  and requires the `iwec` binary. Pairs with the built-in `iwe-knowledge-base` [skill](Skills), which enables this server on load.

The `mcp.json` file is created from a bundled template on first run. It is your own configuration to edit freely.
To pick up new default servers added in a Coyote update, run `coyote --install mcp-config` (or `.install mcp-config`
in the REPL). This **merges** the bundled template into your existing configuration: only servers not already present
in your file are added; your existing servers and any custom secret references are left untouched.

# Interacting with MCP Servers

Coyote does not flood the model's context with a separate function declaration for every tool an MCP server exposes.
Instead, each enabled server contributes a small set of **meta-functions** the model uses to discover and invoke the
server's capabilities on demand:

| Meta-function           | Purpose                                                                                        |
|-------------------------|------------------------------------------------------------------------------------------------|
| `mcp_search_<server>`   | Keyword search over the server's catalog of tools, resources, resource templates, and prompts |
| `mcp_describe_<server>` | Fetch the full schema or metadata for exactly one catalog item                                 |
| `mcp_invoke_<server>`   | Call a tool on the server                                                                      |
| `mcp_read_<server>`     | Read a resource (or expand a resource template) from the server                                |
| `mcp_prompt_<server>`   | Fetch a server-defined prompt, rendered with the given arguments                               |

This keeps the per-server context cost small and constant no matter how large the server is: the model searches for
what it needs, describes the matching item to get its exact schema, and then invokes, reads, or fetches it.

## The Unified Catalog

`mcp_search_<server>` searches a single catalog spanning everything the server advertises: tools, resources, resource
templates, and prompts. Every search result carries a `kind` field (`tool`, `resource`, `resource_template`, or
`prompt`) so the model knows whether to follow up with `mcp_invoke`, `mcp_read`, or `mcp_prompt`. Listings follow
server-side pagination, so large servers are cataloged completely.

`mcp_describe_<server>` accepts the same `kind` as an optional parameter (default: `tool`). The `tool` parameter
carries the identifier for every kind: a tool name, a resource URI, a template's URI template, or a prompt name.

* `kind: "tool"` returns the tool's full invocation schema
* `kind: "resource"` returns the resource's catalog metadata (URI, MIME type, size)
* `kind: "resource_template"` returns the template and its variables
* `kind: "prompt"` returns the prompt's name, description, and arguments

Servers can annotate resources with an intended `audience` (`user` and/or `assistant`). Per the MCP spec this is
advisory metadata, not access control, and Coyote surfaces it on both search results and read results so the model
(and you) can see who the content was meant for.

## Capability Gating

Servers advertise which capabilities they support (tools, resources, prompts) during the connection handshake, and
Coyote only emits the meta-functions that make sense for each server:

| Meta-function  | Emitted when...                                                                                                                  |
|----------------|------------------------------------------------------------------------------------------------------------------------------------|
| `mcp_search`   | Always (the catalog degrades per kind, so search works with whatever the server supports)                                          |
| `mcp_describe` | Always (same reason)                                                                                                                |
| `mcp_invoke`   | The server advertises tools, **or** the handshake info is unavailable (fail-open: a handshake hiccup never strips a working server's tools) |
| `mcp_read`     | The server advertises resources                                                                                                     |
| `mcp_prompt`   | The server advertises prompts                                                                                                       |

So a resources-only server still gets `mcp_search`, `mcp_describe`, and `mcp_read`, and never wastes context on an
`mcp_invoke` or `mcp_prompt` that would always error.

Note that *declaring* a capability and *serving* items for it are different things: some server SDKs advertise
prompts/resources unconditionally even when zero prompts or resources are actually registered. Gating (and prompt
completion) always reflects what the server actually serves, and `.info mcp-server <server>` live-probes each
declared capability so its `capabilities` line only lists what the server actually offers.

## Reading Resources

`mcp_read_<server>` reads a resource by URI, or expands a resource template with variable values:

| Parameter   | Required | Description                                                                                                                                              |
|-------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `uri`       | yes      | The resource URI, or a resource template with `{var}` placeholders                                                                                       |
| `arguments` | no       | Template variable values. Only [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570) Level 1 simple substitution is supported; values are percent-encoded   |
| `pattern`   | no       | A regex applied to text content: only matching lines are returned, grep-style, with 2 lines of context and line-number prefixes                          |
| `offset`    | no       | Byte offset for paging text (default: `0`). When `pattern` is set, offsets refer to the **filtered** stream, not the raw resource                        |
| `max_bytes` | no       | Maximum text bytes to return (default: `51200`, clamped to `204800`)                                                                                     |

Text content comes back as a structured result with paging metadata:

```json
{
  "uri": "file:///var/log/app.log",
  "mime_type": "text/plain",
  "text": "...",
  "truncated": true,
  "total_bytes": 1048576,
  "next_offset": 51200,
  "note": "Content truncated; re-call with offset=51200 to continue (max_bytes is clamped to 204800)"
}
```

The `pattern` filter is applied before slicing, so paging walks the filtered stream: `total_bytes` and `next_offset`
describe the filtered content, and for a multi-megabyte log resource, "lines matching ERROR" is one call instead of
dozens of pages. When a read returns multiple content items, the paging parameters apply per text item and the whole
response is additionally capped at 204800 bytes; items beyond the cap are replaced with a marker naming how many were
omitted.

### Binary Content

Binary content is **never** inlined into model context. Instead:

1. Coyote first attempts a UTF-8 decode of the blob. If it decodes cleanly, it is treated as text and paged inline
   regardless of the server's claimed MIME type (servers mislabel text constantly).
2. Genuinely binary content is decoded (up to a 50 MiB ceiling) and written to
   `<cache_dir>/mcp-resources/<server>/<sha256>.<ext>`, with `0600` permissions on POSIX systems. Writes land in a
   temp file and are renamed into place, so a visible spill file is always complete, even with concurrent readers.
   The read returns a self-describing metadata object instead of the bytes:

```json
{
  "spilled": true,
  "path": "/home/you/.cache/coyote/mcp-resources/my-server/3b0c44...98fb.png",
  "uri": "resource://my-server/chart",
  "mime_type": "image/png",
  "sniffed": false,
  "size_bytes": 204812,
  "sha256": "3b0c44...98fb"
}
```

The path is actionable by you, by `execute_command`, by the `fs_*` tools, and by sub-agents, which is more useful
than base64 the model cannot act on anyway. The spill directory is bounded: when the `mcp-resources/` tree exceeds
512 MiB, the oldest files are evicted best-effort. Files are content-addressed by SHA-256, so re-reading the same
content regenerates the identical path. Spilled files are untrusted input: Coyote never executes or auto-opens them.

## Bounded Tool Results

The same content policy bounds `mcp_invoke` tool results before they reach the model:

* Text content larger than 204800 bytes is sliced at a UTF-8 boundary with a truncation note asking the model to
  re-call with narrower arguments.
* Image, audio, and embedded binary content is routed through the same spill pipeline as resource reads: written to
  disk, with the metadata object returned in its place. Images are the exception on vision models (see
  [Image results](#image-results) below).
* Oversized structured content (beyond the same 204800-byte ceiling once serialized) is replaced with a truncation
  marker.
* Server-supplied metadata strings (URIs, MIME types, and similar) are clamped to 4096 bytes.

In-bounds results pass through byte-identical, so well-behaved servers are unaffected.

### Image results

When the current model has `supports_vision`, `image` content items in a tool result are attached to the result so the
model can view them, the same way the [`fs_read` tool shows images](Tools#viewing-images-with-fs_read-and-fs_cat).
Coyote decodes the item's inline base64 data and resizes it to fit 2000 px and 5 MB, then replaces the item with a
short marker:

```json
{
  "type": "image",
  "attached": true,
  "mime_type": "image/png",
  "width": 1280,
  "height": 720,
  "resized_from": null
}
```

* At most 5 images per result are attached; the rest are spilled to `<cache_dir>/mcp-resources/` as described above.
* An image that cannot be decoded, or is not PNG, JPEG, GIF or WebP, is spilled instead.
* Attachments are built only from the inline data. Coyote never reads a path or URI the server supplies into an
  attachment.
* On a model without vision support, and for MCP calls run as background jobs, every image is spilled as before.
* Audio items, embedded resource blobs, and `mcp_read_<server>` results are unchanged: they are still spilled.

## Prompts

Servers that advertise the prompts capability expose named, parameterized message templates rendered server-side.
Coyote surfaces them in two places:

* **For you:** the [`.prompt` REPL command](REPL#prompt---invoke-an-mcp-server-prompt) invokes a prompt and submits
  the result as your chat input, and `.list prompts` lists every prompt across enabled servers.
* **For the model:** the `mcp_prompt_<server>` meta-function takes a `prompt` name and an optional `arguments` object
  (string values only; prompt arguments have no schemas per the MCP spec) and returns the rendered prompt text as the
  tool result. Multi-message prompts are flattened into a single block with `[user]` / `[assistant]` labels, and
  missing required arguments produce an error listing them.

# Restricting MCP Tools (Tool Whitelists)

Enabling an MCP server exposes everything it advertises. Sometimes that's more than you want: perhaps the model
should read from Jira but never mutate it, or a review role should only ever call `get*` tools. Tool whitelists
restrict which of a server's tools the model can call, per server, at every configuration level.

## The `allowedTools` Field

Every server entry in `mcp.json` accepts an optional `allowedTools` field: a list of tool-name patterns. When
present, the model can only call tools matching at least one pattern. When absent, all tools are allowed:

```json
{
  "mcpServers": {
    "atlassian": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"],
      "allowedTools": ["get*", "search*", "lookup*", "createJiraIssue"]
    }
  }
}
```

> [!WARNING]
> An empty list is not "no restriction": `"allowedTools": []` blocks **every** tool on the server, and Coyote warns
> at startup (`MCP server 'atlassian' has an empty "allowedTools" list, so none of its tools will be callable`).
> Omit the field entirely to allow everything.

## Pattern Syntax

Patterns are simple globs matched against the **entire** tool name, case-sensitively:

| Wildcard | Matches                                |
|----------|------------------------------------------|
| `*`      | Any run of characters (including none) |
| `?`      | Exactly one character                  |

Everything else is literal. `get_*` matches `get_issue` but not `paginated_get`, and a bare `get` matches only a
tool named exactly `get`. An invalid pattern logs a warning and matches nothing.

## Filter Layers

`allowedTools` is only the outermost layer. Every configuration level can carry its own per-server whitelist map
(the `mcp_tools` setting), and all active layers apply simultaneously:

| Layer     | Where it's configured                                                               |
|-----------|---------------------------------------------------------------------------------------|
| `global`  | `allowedTools` on the server entry in `mcp.json`                                    |
| `config`  | `mcp_tools:` in the global configuration file                                       |
| `role`    | `mcp_tools:` in the active [role](Roles)'s metadata header                          |
| `agent`   | `mcp_tools:` in the active [agent](Agents)'s configuration                          |
| `session` | `.set mcp_tools.<server>` in the active [session](Sessions)                         |
| `skill`   | `mcp_tools:` in a loaded [skill](Skills)'s frontmatter (one layer per loaded skill) |
| `node`    | `mcp_tools:` on an `llm` node in a [graph agent](Graph-Agents)                      |

Layers **intersect**: a tool is callable only if it matches at least one pattern in *every* active layer. A layer
can therefore only narrow what the other layers allow; e.g. a session can never grant a tool the role's map blocked.
Two more rules complete the picture:

* A level that doesn't mention a server contributes no layer for that server (no restriction from that level).
* A level that maps a server to an **empty** pattern list blocks all of that server's tools.

Map keys are server names from `mcp.json`; `mapping_mcp_servers` aliases work anywhere a server name does and
expand to a layer on each server they map to.

## Blocked Tools Behave as Nonexistent

A blocked tool is invisible to the model: it never appears in `mcp_search_<server>` results, and both
`mcp_describe_<server>` and `mcp_invoke_<server>` fail with the same error a genuinely missing tool produces:

```
editJiraIssue not found in atlassian MCP server catalog
```

The model cannot distinguish a filtered tool from one that doesn't exist, so it won't waste turns trying to work
around the policy. Only **tools** are filtered; resources, resource templates, and prompts are unaffected. The
filter also constrains the model, not you: user-facing surfaces like `.list mcp-servers` and `.prompt` completion
still show everything.

## Inspecting the Effective Filter

The `.info mcp-server <server>` REPL command shows a running server's transport, capabilities, active filter
layers, and the per-tool verdict. The output looks roughly like this (the real output adds the status symbols
described below):

```
> .info mcp-server atlassian
server         atlassian (stdio, connected)
capabilities   tools
filter layers  global (mcp.json):  get* | search* | lookup* | createJiraIssue
               role (reviewer):    get* | search* | bogus*

tools (2 allowed / 4 total)
  createJiraIssue           hidden by role layer
  getJiraIssue              get* (global) and get* (role)
  lookupJiraAccountId       hidden by role layer
  searchJiraIssuesUsingJql  search* (global) and search* (role)
role pattern 'bogus*' matches no allowed tools
```

* Each tool gets one line. Allowed tools get a check mark and show which pattern matched in each layer, joined by a
  logical "and" sign.
* Hidden tools get a cross and name the first layer that hid the tool.
* The `capabilities` line live-probes prompts and resources: capabilities with served items show a count (e.g.
  `prompts (2)`, `resources (3)`, resources count includes templates), while a capability the server declares but
  serves nothing for is omitted entirely. Some SDKs advertise prompts/resources unconditionally, and a capability
  with zero items is not worth listing. If a probe errors, the capability can't be proven empty and is shown as
  `prompts (declared, list failed)`. `tools` is never annotated; the tool table below it tells the full story.
* A line with a warning sign flags a **dead pattern**: a pattern that matches none of the server's allowed tools
  (usually a typo). Dead patterns are also logged as warnings when the server's catalog is fetched.
* With no active filter, the header shows `filter layers  (none, all tools allowed)` and every tool gets a plain
  check mark.

The command errors for servers that are not configured, and for configured servers that aren't running
(start the server with `.mcp enable <server>` first).

Additionally, `.list mcp-servers` tags every server (or alias) that has at least one active filter layer. Each server
line starts with a check mark when the server is enabled and a cross when it is not; without those marks the list
reads:

```
MCP servers:
  atlassian [filtered]
  slack
```

## Adjusting Filters at Runtime

The `.set mcp_tools.<server>` REPL command reads and writes the innermost active layer's map: the session if one
is active, else the agent, else the role, else the global in-memory configuration (the same cascade as the
`.tool`/`.mcp` toggles):

| Command                                  | Effect                                                                 |
|------------------------------------------|------------------------------------------------------------------------|
| `.set mcp_tools.atlassian get*,search*`  | Set this layer's patterns for `atlassian` (comma-separated, no spaces) |
| `.set mcp_tools.atlassian null`          | Remove the `atlassian` entry from this layer's map (not deny-all)      |
| `.set mcp_tools null`                    | Clear this layer's whole map                                           |

Notes:

* The server must be configured in `mcp.json` (or be a `mapping_mcp_servers` alias) **and** enabled in the current
  context; otherwise the command is rejected.
* After setting patterns, Coyote checks them against the server's live tool list and prints a note for any pattern
  that matches nothing (e.g. `Note: pattern 'get*_' matches no allowed tools on 'atlassian'.`). It's a typo guard, not
  an error; the pattern is still stored.
* A deny-all empty list cannot be expressed through `.set`; that state only comes from file configuration (a
  `server: []` entry, or a bare `server:` null value in YAML frontmatter).
* Graph agents reject the command entirely: `Graph agents define MCP tool filters per-node via 'mcp_tools:' in
  graph.yaml`. Use node-level `mcp_tools:` instead (see [Graph Agents](Graph-Agents)).
* Under a top-level agent, `.set mcp_tools.<server>` only works for a server you added with `.mcp enable` (see
  [Adding MCP Servers to an Agent at Runtime](#adding-mcp-servers-to-an-agent-at-runtime)). The agent's own servers
  and their tool filters come from its configuration, so the command is refused for them, and bare
  `.set mcp_tools null` is refused too. Edit them with `.edit agent-config`.
* Tab completion offers `mcp_tools.<server>` for every configured server and alias.

# Coyote Configuration
MCP servers, like tools, can be used in a handful of contexts:
* Inside a session
* Inside a role
* Inside an agent
* Globally (i.e. outside a session, role, or agent)

Each of these has a different configuration and interaction with the global configuration.

Enabling a server in any of these contexts exposes its capability-gated meta-functions to the model; see
[Interacting with MCP Servers](#interacting-with-mcp-servers) above.

***Note:** The names of each MCP server referenced in the below configuration properties directly corresponds
to the names given in the `mcp.json` configuration file. So if you change the name of an MCP server
from `slack` to `lucem-slack`, then you need to also update your Coyote configuration accordingly.

## Global Configuration
The global configuration is essentially what settings you want to have on by default when
you just invoke `coyote`. (Don't worry about agents, roles, or sessions yet. We'll get to them in a bit).

The following settings are available in the global configuration for MCP servers:

```yaml
mcp_server_support: true         # Enables or disables MCP server support (globally).
mapping_mcp_servers:             # Alias for an MCP server or set of servers
  devtools: atlassian,docker
enabled_mcp_servers: null        # Which MCP servers to enable by default.
                                 # Accepts either a YAML list or a comma-separated string. Examples:
                                 #   enabled_mcp_servers: atlassian,slack
                                 #   enabled_mcp_servers:
                                 #     - atlassian
                                 #     - slack
mcp_tools: null                  # Per-server tool whitelists; a map of server name to tool-name
                                 # patterns (YAML list or comma-separated string per server). See
                                 # "Restricting MCP Tools (Tool Whitelists)" above. Example:
                                 #   mcp_tools:
                                 #     atlassian: get*,search*
```

A special note about `enabled_mcp_servers`: a user can set this to `all` (or include `all` in the list) to enable all
configured MCP servers in the `mcp.json` configuration.

(See the [Configuration Example](https://github.com/Dark-Alex-17/coyote/blob/main/config.example.yaml) file for an example global configuration with all options.)

When running in REPL-mode, the `mcp_server_support` and `enabled_mcp_servers` settings can be overridden using the 
`.set` command:

![Set MCP servers in the TUI](./images/mcp/tui-global-settings-overrides-repl.png)

In the [REPL](REPL):

![REPL set MCP servers](./images/mcp/global-settings-overrides-repl.png)

## Role Configuration
When you create a role, you have the following MCP-related configuration options available to you:

```yaml
enabled_mcp_servers:           # Which MCP servers the role uses. Accepts either a YAML list (as shown)
  - atlassian                  # or a comma-separated string (e.g. `enabled_mcp_servers: atlassian,slack`).
mcp_tools:                     # Optional per-server tool whitelists for those servers (each value accepts
  atlassian: get*,search*      # a YAML list or a comma-separated string). See "Restricting MCP Tools" above.
```

The values for `mapping_mcp_servers` are inherited from the `[global configuration](#global-configuration)`.

For more information about roles, refer to the [Roles](Roles) documentation.

## Agent Configuration
When you create an agent, you have the following MCP-related configuration options available to you:

```yaml
mcp_servers:                 # Which MCP servers the agent uses
  - atlassian
  - docker
mcp_tools:                   # Optional per-server tool whitelists for those servers (values must be
  atlassian: [get*, search*] # YAML lists here). See "Restricting MCP Tools (Tool Whitelists)" above.
```

The values for `mapping_mcp_servers` are inherited from the [global configuration](#global-configuration).

For more information about agents, refer to the [Agents](Agents) documentation.

For a full example configuration for an agent, see the [Agent Configuration Example](https://github.com/Dark-Alex-17/coyote/blob/main/config.agent.example.yaml) file.

### Adding MCP Servers to an Agent at Runtime
While an agent you started yourself (with `.agent` or `--agent`) is active, `.mcp enable <server>` adds a server from
`mcp.json` on top of the agent's `mcp_servers`. This is a temporary addition for what you're doing right now; it never
changes the agent's configuration. To change the servers an agent always uses, edit its `config.yaml`
(`.edit agent-config`).

* **Enabling** starts the server immediately and offers its meta-functions to the model. A [skill](Skills) loaded
  afterwards that lists the server in its `enabled_mcp_servers` can use it too.
* **Disabling** with `.mcp disable <server>` removes a server you added and stops it at once. Skills loaded after that
  can no longer use it, and if a loaded skill was using it, Coyote notes that the skill loses the server.
* **The agent's own servers are fixed.** `.mcp disable` on a server the agent declares (directly, through a
  `mapping_mcp_servers` alias, or via `all`) is refused and points you to `.edit agent-config`, and `.mcp enable` on
  one just reports that it is already enabled. `.mcp enable all` is refused; add servers one at a time. Disabling a
  server that an alias you added still covers is refused; disable the alias instead.
* **Where additions are kept.** In a [session](Sessions), they are stored in the session's `mcp_server_additions` and
  saved with it. Without a session they live only in memory, and are carried into a session you start later.
  `.exit session` keeps them in memory while the agent stays active; `.exit agent` drops them.
* **Which servers run.** Always the agent's *current* `mcp_servers` plus your additions. Removing a server from the
  agent's configuration therefore also takes effect in sessions saved earlier, and a server the agent has since
  declared is dropped from a session's additions when it is resumed.
* **Resuming a session** that carries additions prints a notice listing them. If an older session's
  `enabled_mcp_servers` names servers the agent no longer runs, Coyote names them and suggests `.mcp enable` to add
  them back.
* **MCP support off.** With `mcp_server_support: false`, `.mcp enable` is refused. Starting a session in that state
  keeps any additions you made in memory instead of adding them to the session, and the warning lists them.
* **Tool filters.** Added servers get the usual filters (`allowedTools` in `mcp.json` and the global `mcp_tools`).
  You can narrow one further with `.set mcp_tools.<server>`.
* **Not available** under [graph agents](Graph-Agents), while a graph agent's chat delegate is answering, or in
  spawned sub-agents. Those always use the servers their own configuration declares.

`.set enabled_mcp_servers` is refused while such an agent is active (use `.mcp enable`/`.mcp disable`), and also
whenever it would rewrite any agent's own server list (an agent with no session).

`.list mcp-servers` marks both the agent's servers and your additions as enabled, and tab completion offers
`.mcp enable` only for configured servers that aren't available yet, and `.mcp disable` only for your additions.

```
> .mcp enable atlassian
✓ Enabled MCP server 'atlassian' for agent 'my-agent' (session).
> .mcp disable docker
Error: MCP server 'docker' comes from the config of agent 'my-agent' ('mcp_servers'); edit it there with `.edit agent-config` instead.
```

# Sandbox Compatibility

If you run Coyote inside a [Sandbox](Sandboxes), the sandbox's network proxy denies all unlisted domains. Two
mechanisms cover most MCP needs automatically:

- **Remote servers are auto-allowed.** At launch, Coyote generates a `coyote-mcp` mixin that adds every remote
  server `url` from your `mcp.json` to the sandbox's network allow list and declares your MCP secrets as sbx
  credentials, which are proxy-injected into request headers where possible, exposed as `COYOTE_SECRET_<NAME>`
  env vars otherwise. Any number of secrets per server is supported, and your `mcp.json` works unmodified inside
  the sandbox. See [Sandboxes: The generated coyote-mcp mixin](Sandboxes#the-generated-coyote-mcp-mixin).
- **The bundled `functions/kits/built-in-tools` kit** (installed via `coyote --install functions`) allowlists what the
  built-in `mcp.json` needs beyond its URLs: the npm registry and Docker registries that npx/uvx/docker-based
  MCP servers pull from, the ddg-search endpoints, plus the atlassian (`mcp.atlassian.com`) MCP host.

You only need your own kit for domains Coyote can't derive from `mcp.json`: OAuth authorization hosts,
registries for custom containerized servers, or URLs hidden inside `args` (e.g. `mcp-remote <url>`). Brief example:

```text
<config-dir>/kits/my-mcp-domains/my-mcp-domains.yaml
```

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
description: OAuth hosts for my remote MCP servers
capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      runtime:
        allow:
          - auth.example-mcp.com
          - sso.example-corp.com
```

See [Sandboxes: Extending the Sandbox](Sandboxes#extending-the-sandbox-auto-discovered-mixins) for the full discovery
path table.

## Sandbox caveats

- **Servers whose URL lives in `args` are not auto-allowed** (e.g. `npx mcp-remote https://...`). Coyote only derives
  egress from each server's `url` field; add such domains to a kit of your own.
- **Containerized MCP servers (`docker run -i ...`) require their image registry in the network allow list.** The
  sandbox's nested Docker daemon needs to pull the image. Declare `ghcr.io`, `registry-1.docker.io`, and
  `auth.docker.io` (or whichever registry you pull from) explicitly. The built-in `functions/kits/built-in-tools` kit already
  covers these for the defaults.
- **OAuth-based remote MCP servers (e.g. Atlassian via `mcp-remote`) need the OAuth host's domain too.** Failures
  here often look like indefinite hangs at "Authorizing..." with no useful error.
- **Host file mounts do not survive into the sandbox.** Only the project workspace is mounted. If your MCP server
  reads secrets from a file on the host (e.g. `~/.config/<service>/credentials`), copy it in via `sbx cp` before
  starting Coyote, or inject the secret as an env var via the [Vault](Vault) instead.
- **The `npx`/`uvx` MCP server install pulls from public registries on first run.** That can take 30+ seconds
  inside a fresh sandbox while it downloads and compiles. This is normal. Subsequent attaches reuse the cached
  install. That first run has to finish within the server's initialize bound (300 seconds by default); raise or
  disable it with `initializeTimeout` for slow installs.
