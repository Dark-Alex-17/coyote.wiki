Coyote can launch itself inside an isolated **Docker Sandbox** (`sbx`) with one command. This gives you a disposable, 
hypervisor-isolated environment where Coyote runs against your project workspace without having access to the rest of 
your host machine.

Sandbox mode is powered by [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/). Coyote does not implement its own 
container layer. It delegates everything to the `sbx` CLI: lifecycle, isolation, networking, image management, and 
process supervision. Coyote's only job is to orchestrate the bootstrap (build a sandbox of the right shape, copy your 
config in, inject your LLM and MCP credentials into the sbx secret store, attach you to a running session) and then get
out of the way.

## Quick Start

Install the `sbx` CLI first ([Docker Sandboxes install guide](https://docs.docker.com/ai/sandboxes/get-started/)). Then from any directory:

```bash
# Sandbox named after the current directory's basename
coyote --sandbox

# Or with an explicit name
coyote --sandbox my-project

# Start fresh — no copied config or MCP secrets; LLM credentials still injected via proxy
coyote --sandbox throwaway --fresh
```

The first run pulls the pre-built Coyote sandbox image from Docker Hub (`darkalex17/coyote`) and creates the sandbox.
Pull time depends on your connection speed; once the image is cached locally, subsequent sandbox creates are fast.
Attaches to an existing sandbox are instant: your config, vault state, sessions, OAuth tokens, and installed tools
persist inside the sandbox until you `sbx rm` it.

Re-running `coyote --sandbox [NAME]` with the same name **re-attaches** to the existing sandbox silently rather than 
creating a fresh one. `--fresh` is ignored on re-attach (it only affects sandbox creation).

### Multiple sandboxes per workspace

Pass a distinct name for each sandbox you want to keep alive against the same directory. Coyote will treat them as fully 
independent sbx sandboxes. This is handy for branch-per-sandbox workflows, spike vs. main, or running two Coyote 
sessions with different vault providers side by side:

```bash
# From ~/code/my-project
coyote --sandbox feature-branch   # create/attach to sandbox 'feature-branch'
coyote --sandbox spike            # create/attach to sandbox 'spike'
coyote --sandbox review           # create/attach to sandbox 'review'
```

`sbx ls` shows each one. Manage them individually with `sbx stop <NAME>`, `sbx rm <NAME>`, etc. The bare 
`coyote --sandbox` (no name) still resolves to the current directory basename, so treat that as your default sandbox 
and use explicit names for the rest.

> **Tip:** Inside the sandbox REPL, prefix any line with `!` to run a shell command without going through `sbx exec 
> <name> -- <cmd>` to modify the sandbox state; .e.g, `!apt-get update`, `!git pull`, `!cargo build`, etc. Output 
> streams to your terminal, Ctrl-C interrupts long-running commands, and you don't spend any tokens because no output is
> sent to the LLM. See [REPL - `!<command>`](REPL#command---run-an-arbitrary-shell-command) for details.

## What `--sandbox` actually does

Coyote bundles a pre-built [sbx kit](https://docs.docker.com/ai/sandboxes/customize/kits/) (its sandbox manifest) directly inside the binary. When you run `--sandbox`, 
it executes this sequence:

```bash
# 1. Extract the embedded base kit to your local cache (skipped on hash-match)
coyote --info | grep -i "sbx_kit_dir" | awk '{print $2}'

# 2. Discover mixins:
#    - Walk known discovery paths for user-authored sbx-mixin.yaml files

# 3. Log what's about to be applied (info! and println!). See "Verbose
#    mixin log" below.

# 4. Inject your LLM API credentials into the sbx global secret store (host-side).
#    Coyote reads your host config, finds any {{SECRET_NAME}} placeholder in your
#    client's api_key, decrypts it from your host vault, and registers it:
sbx secret set -g <llm-provider>    # e.g. anthropic, openai, google
# (skipped silently if already registered; see "Updating a registered secret")

# 5. Inject MCP secrets into the sbx global secret store (host-side, skipped if --fresh).
#    Coyote scans your mcp.json for {{SECRET_NAME}} placeholders anywhere in each server
#    config (env, headers, or any nested field), decrypts on the host, and registers each:
sbx secret set -g <mcp-service>
# (each secret skipped silently if already registered)

# 6. Check if a sandbox with this name already exists
sbx ls

# 7. If not, create it with the base kit + every discovered mixin layered on
sbx create \
  --name <NAME> \
  --kit <cache>/sbx-kit/ \
  --kit <user-mixin-1> \
  --kit <user-mixin-N> \
  coyote .

# 8. Copy your host config into the sandbox (skipped if --fresh). vault.yml is
#    excluded. The vault is not used inside the sandbox. Each top-level entry is
#    copied individually to sidestep a macOS `docker cp` quirk that silently drops
#    files carrying `com.apple.provenance` xattrs when tarred as a recursive copy.
sbx exec <NAME> sh -c "sudo mkdir -p /home/agent/.config/coyote && sudo chown agent:agent /home/agent/.config/coyote"
for entry in ~/.config/coyote/*; do
  sbx cp "$entry" <NAME>:/home/agent/.config/coyote/
done
sbx exec <NAME> sh -c "sudo chown -R agent:agent /home/agent/.config/coyote"

# 9. Hand control to sbx (Coyote's process is replaced). `--kit` is re-passed
#    on reattach because sbx expects it even when the sandbox already exists.
exec sbx run --name <NAME> --kit <cache>/sbx-kit/
```

Once `sbx run` takes over, Coyote on the host exits and your terminal is connected to Coyote inside the sandbox. All 
signals (Ctrl-C, etc.) flow straight through.

> Coyote handles steps 1–5, 8, and the `--name` argument of step 7. Everything else is `sbx` doing its job.

### Verbose mixin log

Before `sbx create` runs, Coyote emits a single block to both the log and stdout naming every mixin about to be applied:

```
Applying 2 sbx mixin(s):
  ~/.config/coyote/functions/sbx-mixin.yaml               (adds: 0 installs, 20 domains)
  ~/.config/coyote/agents/my-python-dev/sbx-mixin.yaml    (adds: 1 install, 1 domain)
```

If zero mixins were discovered, you'll see `No sbx mixins discovered.` in the log (no terminal noise).

Skim this log on first launch and after installing any [shared configuration bundle](Sharing-Configurations). It's your 
audit point for what each mixin grants in terms of installs and network domain allowances.

## Lifecycle: use the sbx CLI

Coyote intentionally does not wrap sandbox lifecycle commands. Use `sbx` directly as it's the single source of truth:

| Task                                  | Command                                                           |
|---------------------------------------|-------------------------------------------------------------------|
| List sandboxes                        | `sbx ls`                                                          |
| Open a shell in a running sandbox     | `sbx exec <NAME>`                                                 |
| Run a one-off command in a sandbox    | `sbx exec <NAME> <command>`                                       |
| Copy files in/out                     | `sbx cp <src> <dest>` (use `<NAME>:/path` to reference a sandbox) |
| Stop a sandbox without removing it    | `sbx stop <NAME>`                                                 |
| Remove a sandbox (destroys all state) | `sbx rm <NAME>`                                                   |
| Forward a port to the host            | `sbx ports <NAME>`                                                |
| Diagnose problems                     | `sbx diagnose`                                                    |

Run `sbx --help` for the full surface. None of these are reimplemented in Coyote.

## Credentials & Secrets

The vault is **not used inside a sandbox**. Instead, Coyote injects your LLM API credentials and MCP secrets directly 
into the sbx global secret store **on your host** before the sandbox starts. Inside the sandbox, the sbx network proxy 
intercepts outbound HTTP requests and supplies the registered credentials automatically. Your API provider receives the 
correct key without Coyote ever decrypting anything inside the VM.

### How injection works

Before `sbx create`, Coyote:

1. Reads your host `config.yaml` and locates any `{{SECRET_NAME}}` placeholder in your configured client's `api_key` field.
2. Decrypts that secret from your host vault.
3. Registers it globally with `sbx secret set -g <service>` (e.g. `anthropic`, `openai`, `google`).
4. Unless `--fresh` is passed, repeats the same process for every `{{SECRET_NAME}}` placeholder found anywhere in your `mcp.json` server configurations (including `env`, `headers`, and any other nested fields).

Secrets already registered with `sbx` are silently skipped to keep re-attaches fast. See 
[Updating a registered secret](#updating-a-registered-secret) if you've rotated a credential.

If your LLM client uses **OAuth** instead of an API key (`auth: oauth` in your config), no secret is injected. The 
sbx proxy handles OAuth natively without a stored key.

### First-run wizard inside the sandbox

If the sandbox has no Coyote config (e.g. after `--fresh` or on a brand-new sandbox), Coyote runs a lightweight 
first-run wizard when it starts inside the sandbox:

1. Pick your API provider.
2. For providers that support OAuth (Claude, OpenAI, Gemini, and any openai-compatible provider with bundled OAuth), optionally choose OAuth instead of an API key.
3. Pick a model.

The resulting `config.yaml` contains no secrets. Credentials are still managed entirely by the sbx proxy.

### Updating a registered secret

Coyote skips secrets that are already registered to avoid unnecessary prompts on every sandbox launch. If you've 
rotated a credential, update it manually on your host:

```bash
# See what's currently registered
sbx secret ls

# Overwrite a specific secret (supply the new value via stdin)
echo "sk-new-value" | sbx secret set -g --force anthropic
```

The updated credential takes effect immediately; you do not need to restart the sandbox.

### Vault operations inside the sandbox

Vault management commands (`coyote --add-secret`, `--update-secret`, `--delete-secret`, `--list-secrets`, and `.vault` 
REPL commands) are **disabled inside the sandbox** and will return an error directing you to your host. Manage your 
vault from your host machine.

## Extending the Sandbox: Auto-Discovered Mixins

To add applications, network allowances, environment variables, or files to your sandbox beyond what the base kit 
provides, drop an `sbx-mixin.yaml` file at any of these locations and Coyote will discover and apply it automatically 
on every `coyote --sandbox`:

| Discovery path                                 | Purpose                                                   |
|------------------------------------------------|-----------------------------------------------------------|
| `<config-dir>/sbx-mixin.yaml`                  | Top-level user mixin. Applies to every sandbox you launch |
| `<config-dir>>/functions/sbx-mixin.yaml`       | Mixin for global custom tools                             |
| `<config-dir>/functions/<tool>/sbx-mixin.yaml` | Per-custom-tool mixin (alphabetical)                      |
| `<config-dir>/agents/<agent>/sbx-mixin.yaml`   | Per-agent mixin (alphabetical), applied for every sandbox |
| `<workspace-root>/.coyote/sbx-mixin.yaml`      | Workspace mixin (walk-up search from cwd)                 |

> Coyote does not recursively scan for `sbx-mixin.yaml` anywhere else. These five paths are the whole surface, meaning 
> anything outside is ignored.

The `<workspace-root>` walk follows the same convention as [Memory](Memory): Coyote walks up from your current directory
looking for the first ancestor containing `.coyote/sbx-mixin.yaml`. Use this to ship per-project sandbox extensions in 
your repo.

### Mixin file format

Mixins are standard sbx kit YAML with `kind: mixin`. Here's a complete working example that adds `ruff` to every 
sandbox:

```yaml
# <config-dir>/sbx-mixin.yaml
schemaVersion: "1"
kind: mixin
name: my-python-tooling
description: Install the ruff Python linter for use in any sandbox

network:
  allowedDomains:
    - "files.pythonhosted.org:443"
    - "pypi.org:443"

commands:
  install:
    - command: "uv tool install ruff"
      user: "1000"
      description: Install ruff via uv
```

After saving this file, your next `coyote --sandbox` automatically applies it. See the [official sbx kit reference](https://docs.docker.com/ai/sandboxes/customize/kits/)
for the full mixin schema.

### Built-in mixins Coyote ships

Coyote already ships mixins for the most common needs. They get auto-applied whenever they're relevant — you don't need to do anything to enable them:

- **Built-in tools mixin** (auto-applied when `coyote --install functions` has run). Allowlists the domains used by 
  every built-in global tool and the default MCP server set: Wikipedia, arxiv, jina, wttr, WolframAlpha, Perplexity, 
  Tavily, Twilio, github MCP, atlassian MCP, ddg-search MCP, npm registry, Docker registries.

You can list everything that's about to be applied via the [verbose mixin log](#verbose-mixin-log) on every launch.

### Sharing mixins with others

A mixin in `<config-dir>/agents/<agent>/sbx-mixin.yaml` travels with the agent if you publish it via the [Sharing Configurations](Sharing-Configurations)
mechanism. See that page for the security implications. Installing a bundle that ships an `sbx-mixin.yaml` grants the 
included install commands and network domains the next time you `coyote --sandbox`.

## Custom Kit Override

If you want to point Coyote at a completely different kit instead of the embedded one (e.g. for development, hardening, 
or a fork), set `COYOTE_SANDBOX_KIT`:

```bash
COYOTE_SANDBOX_KIT=./my-fork-of-coyote-kit/ coyote --sandbox
```

When this environment variable is set, Coyote skips the embedded-kit extraction entirely and passes the override path 
straight to `sbx`. Use this sparingly. The embedded kit is what every documented `coyote --sandbox` workflow assumes.

## Nesting

Sandbox mode refuses to start a sandbox if `$IS_SANDBOX` is already set. The bundled kit exports `IS_SANDBOX=1` inside 
every Coyote sandbox, so running `coyote --sandbox` from within a sandbox is a no-op error because you're already in one.

## Troubleshooting

If something looks wrong, these are your three debugging flags:

| Flag                 | Effect                                                                                   | Use when…                                                                 |
|----------------------|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| `--fresh`            | Skips host config copy and MCP secret injection; LLM credentials still injected via proxy | You want a clean-slate sandbox with no copied state                      |
| `COYOTE_SANDBOX_KIT` | Points at an alternate base kit instead of the embedded one                              | Developing a fork of the kit or hardening for a specific environment      |

### Common failures

- **A mixin causes `sbx create` to abort.** Check the verbose mixin log to identify which mixin was being applied when 
  it failed. Open that mixin file and inspect its `commands.install` block. Temporarily move the file aside to confirm.
- **A malformed `sbx-mixin.yaml` aborts launch before `sbx create` runs.** Coyote fails fast with a parse error naming 
  the file. Fix the YAML or temporarily move it aside.
- **An API request from inside the sandbox fails with an auth error.** The secret may not have been registered or may 
  be stale. Run `sbx secret ls` on your host to check, then see 
  [Updating a registered secret](#updating-a-registered-secret).
- **A custom tool fails with `command not found`.** The tool's required binary isn't installed in the sandbox. Add it 
  to the matching mixin (per-tool, per-agent, or top-level user mixin). See [Custom Tools](Custom-Tools#sandbox-support).
- **A network request from inside the sandbox hangs or fails.** The domain isn't in any `allowedDomains` block. Add it 
  to a user mixin. The sandbox's proxy denies all unlisted traffic silently.

## When not to use sandbox mode

- **You only need filesystem isolation, not network or process isolation**. sandbox mode trades a few minutes of 
  first-run setup and ongoing VM overhead (one Docker daemon per sandbox) for full hypervisor isolation. If you only 
  want to restrict which files Coyote can touch, the existing per-tool permission model is lighter weight.
- **Fast one-off shell commands**. Sandbox attach is fast on warm sandboxes, but cold-start (first-time image pull)
  takes time.
- **You need to interact with host-only resources** (the host's clipboard, host system services, certain GUI 
  integrations). Sandboxes can't see the host beyond the mounted workspace and the proxy-mediated network.

## See Also

- [Docker Sandboxes: Official Docs](https://docs.docker.com/ai/sandboxes/)
- [Vault](Vault): How Coyote's vault works; vault management is disabled inside sandboxes
- [Environment Variables](Environment-Variables): Including `COYOTE_SANDBOX_KIT`
- [Clients](Clients#authentication): Auth flows you may need to redo inside the sandbox for OAuth providers
