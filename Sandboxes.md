Coyote can launch itself inside an isolated **Docker Sandbox** (`sbx`) with one command. This gives you a disposable,
hypervisor-isolated environment where Coyote runs against your project workspace without having access to the rest of
your host machine.

Sandbox mode is powered by [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/). Coyote does not implement its own
container layer. It delegates everything to the `sbx` CLI: lifecycle, isolation, networking, image management, and
process supervision. Coyote's only job is to orchestrate the bootstrap (compose a sandbox of the right shape from sbx
kits, copy your config in, inject your LLM and MCP credentials into the sbx secret store, attach you to a running
session) and then get out of the way.

## Requirements

Coyote's sandbox kits use the v3 kit format, which needs `sbx` v0.45.0 or newer. Install or update the CLI with the
[Docker Sandboxes install guide](https://docs.docker.com/ai/sandboxes/get-started/). Coyote runs `sbx version` before
anything else and refuses an older release with:

```
sbx v<found> is too old: Coyote's sandbox kits use the v3 kit format, which needs sbx v0.45.0 or newer (https://docs.docker.com/ai/sandboxes/get-started/)
```

A `sbx version` whose output Coyote cannot read is let through with a warning in the log, so a changed output format
never locks you out. Older sandboxes made before the v3 kits can be removed with `sbx rm <name>` and recreated.

## Quick Start

From any directory:

```bash
# Sandbox named after the current directory's basename
coyote --sandbox

# Or with an explicit name
coyote --sandbox --sandbox-name my-project

# Start fresh with no copied config, MCP secrets, or generated MCP kit; LLM credentials still injected via proxy
coyote --sandbox --sandbox-name throwaway --fresh

# Any other argument is handed to the Coyote inside the sandbox
coyote --sandbox --agent sisyphus "fix the failing test"
```

The first run pulls the pre-built Coyote sandbox image from Docker Hub (`darkalex17/coyote`) and creates the sandbox.
Pull time depends on your connection speed; once the image is cached locally, subsequent sandbox creates are fast.
Attaches to an existing sandbox are instant: your config, vault state, sessions, LLM provider OAuth tokens, and
installed tools persist inside the sandbox until you `sbx rm` it. MCP server OAuth tokens are the exception: they are
never copied into the sandbox and stay on your host, where the sbx credential proxy picks them up (see
[MCP OAuth through the credential proxy](#mcp-oauth-through-the-credential-proxy)).

Re-running `coyote --sandbox [--sandbox-name NAME]` with the same name **re-attaches** to the existing sandbox silently
rather than creating a fresh one. `--fresh` is ignored on re-attach (it only affects sandbox creation).

Run `coyote` on the host at least once before `--sandbox`: the launch needs a host `config.yaml`, and that first start
is also what writes the [built-in kits](#built-in-kits-coyote-ships) into your config dir.

### Multiple sandboxes per workspace

Pass a distinct name for each sandbox you want to keep alive against the same directory. Coyote will treat them as fully
independent sbx sandboxes. This is handy for branch-per-sandbox workflows, spike vs. main, or running two Coyote
sessions with different vault providers side by side:

```bash
# From ~/code/my-project
coyote --sandbox --sandbox-name feature-branch   # create/attach to sandbox 'feature-branch'
coyote --sandbox --sandbox-name spike            # create/attach to sandbox 'spike'
coyote --sandbox --sandbox-name review           # create/attach to sandbox 'review'
```

`sbx ls` shows each one. Manage them individually with `sbx stop <NAME>`, `sbx rm <NAME>`, etc. The bare
`coyote --sandbox` (no name) still resolves to the current directory basename, so treat that as your default sandbox
and use explicit names for the rest.

> **Tip:** Inside the sandbox REPL, prefix any line with `!` to run a shell command without going through `sbx exec
> <name> -- <cmd>` to modify the sandbox state; e.g. `!apt-get update`, `!git pull`, `!cargo build`, etc. Output
> streams to your terminal, Ctrl-C interrupts long-running commands, and you don't spend any tokens because no output is
> sent to the LLM. See [REPL - `!<command>`](REPL#command---run-an-arbitrary-shell-command) for details.

## What `--sandbox` actually does

Coyote bundles its base [sbx kit](https://docs.docker.com/ai/sandboxes/customize/kits/) (a workload kit named `coyote`)
inside the binary. When you run `--sandbox`, it executes this sequence:

```bash
# 1. Check that sbx is installed and new enough (see "Requirements").
sbx version

# 2. Resolve the base kit: $COYOTE_SANDBOX_KIT if set (see "Custom Kit Override"),
#    otherwise the embedded kit extracted to <cache>/sbx-kits/coyote/ (skipped on
#    hash-match). `coyote --info` prints the cache root as sbx_kits_dir. Then check
#    that a host config.yaml exists.

# 3. Plan the coyote-mcp kit from mcp.json (skipped if --fresh): which secrets to
#    register (vault secrets, plus an OAuth credential for every remote MCP server
#    signed in on the host) and the kit document declaring your remote MCP servers'
#    egress and proxy-managed credentials. Nothing is registered yet.
#    Then plan the mesh (see "Mesh inside a sandbox"; nothing to plan if --fresh): when
#    the host config has mesh.enabled, take the host rnsd port (mesh.rnsd.port, or
#    37428 when it is unset on a host other than Linux) and add to that kit an allow
#    rule for localhost:<port> and a startup hook forwarding the sandbox's
#    127.0.0.1:<port> to host.docker.internal:<port>. Warn when the sandbox cannot
#    join (mesh.rnsd.port is 0, or unset on Linux) or when nothing on the host accepts
#    a TCP connection on 127.0.0.1:<port>.

# 4. Check if a sandbox with this name already exists
sbx ls

# 5. For a NEW sandbox only: discover kits (see "Extending the Sandbox"), write the
#    generated kit to <cache>/sbx-kits/coyote-mcp/coyote-mcp.yaml, and run the
#    composition checks across the base kit, every discovered kit and the generated
#    one. A refused composition stops here, before any secret is registered or the
#    vault is opened.

# 6. Open the host vault and register secrets (host-side). Your LLM api_key placeholder:
sbx secret set <llm-provider>    # e.g. anthropic, openai, gemini
# (skipped silently if already registered; see "Updating a registered secret")
#    Then, unless --fresh, every {{SECRET_NAME}} placeholder anywhere in mcp.json
#    (env, headers, args, URLs, every occurrence of every secret) plus every attached
#    RAG's driver secrets, one of two ways:
sbx secret set <secret-name>     # proxy-injectable header secrets, e.g. {{MY_SERVER_TOKEN}} -> my-server-token
sbx secret set-custom --env COYOTE_SECRET_<NAME> <host>...
#    ...for everything else: the env var holds a placeholder the proxy swaps for the
#    real value at the network edge. (each secret skipped silently if already registered)
#    Then, unless --fresh, every remote MCP server signed in on the host whose URL is
#    https:// gets a command-backed OAuth credential; proxy-managed ones are
#    re-registered on every launch:
sbx secret set coyote-mcp-oauth-<server> --force --refresh 5m --command '<token command>'
#    or, when it shares a header slot with another credential on that host (skipped
#    if already registered for the same target hosts):
sbx secret set-custom --env COYOTE_MCP_OAUTH_<SERVER> --host <host> --command '<token command>' --refresh 5m

# 7. NEW sandbox: log what is about to be applied (see "Verbose mixin log"), then create
#    it from the base kit + every discovered kit + the generated coyote-mcp kit
sbx create --name <NAME> <base-kit-dir> --kit <kit-dir> ... --kit <cache>/sbx-kits/coyote-mcp .

# 8. NEW sandbox: copy your host config into it (skipped if --fresh). vault.yml is
#    excluded. The vault is not used inside the sandbox. LLM provider OAuth token
#    files from the host cache dir are copied too; MCP OAuth token files (mcp_*) are
#    not, because the proxy supplies those tokens. Each top-level entry is copied
#    individually to sidestep a macOS `docker cp` quirk that silently drops files
#    carrying `com.apple.provenance` xattrs when tarred as a recursive copy.
#    When the mesh plan joins, the sandbox's copy of config.yaml carries
#    mesh.rnsd.port: <port>; when it cannot join, mesh.enabled: false.
sbx exec <NAME> sh -c "sudo mkdir -p /home/agent/.config/coyote && sudo chown agent:agent /home/agent/.config/coyote"
for entry in ~/.config/coyote/*; do
  sbx cp "$entry" <NAME>:/home/agent/.config/coyote/
done
sbx exec <NAME> sh -c "sudo chown -R agent:agent /home/agent/.config/coyote"

# 8'. EXISTING sandbox: warn if mcp.json changed since the sandbox was created, or the
#    mesh settings changed whether or on which port it forwards to the host rnsd, or
#    the generated kit changed for another reason such as a new proxy-managed MCP
#    OAuth sign-in (its baked-in rules are stale; `sbx rm <NAME>` and relaunch to apply
#    the new ones). Also name any custom secret env var registered by this launch,
#    which the sandbox does not have yet.

# 9. Hand control to sbx. Kits are read only at create time, so run takes none.
#    With a terminal on stdin and stdout, and no --headless or --acp-server:
sbx run --name <NAME>
#    or, when there are arguments to forward: sbx run --name <NAME> -- <args...>
#    Otherwise (headless, ACP, piped input or output):
#    sbx exec [-i] -w <cwd> <NAME> coyote <args...>
```

Every argument except `--sandbox`, `--sandbox-name` and `--fresh` is handed to the Coyote inside, unchanged and in
order, so `coyote --sandbox --info` prints the sandbox's readout and `coyote --sandbox --headless "..."` runs a
headless turn there. Once `sbx run` takes over, your terminal is connected to Coyote inside the sandbox and all signals
(Ctrl-C, etc.) flow straight through. Headless runs use `sbx exec` instead, because `sbx run` allocates a pty and
writes terminal queries to stdout; `-i` is added only when input is piped. Either way, host-side setup output goes to
stderr, so stdout carries only the inner Coyote's output, and the inner exit code becomes `coyote`'s.

> Coyote handles steps 1 to 3, 5, 6, 8, 8' and the kit list of step 7. Everything else is `sbx` doing its job.

### Verbose mixin log

Before `sbx create` runs, Coyote emits a single block to both the log and stdout, one line per discovered kit naming
the discovery root it came from and what it adds:

```
Applying 2 sbx kit(s):
  functions (adds: 0 install hook(s), 18 runtime domain(s), 0 install domain(s))
  agents/sisyphus (adds: 0 install hook(s), 16 runtime domain(s), 0 install domain(s))
```

If zero kits were discovered, you'll see `No sbx kits discovered.` in the log (no terminal noise). The generated
`coyote-mcp` kit is not listed; the log covers discovered kits only.

Skim this log on first launch and after installing any [shared bundle](Bundles). It's your
audit point for what each kit grants in terms of install hooks and network domain allowances.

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

The vault is **not used inside a sandbox**. Instead, Coyote registers your LLM API credentials, MCP secrets and MCP
OAuth tokens with the sbx secret store **on your host** before the sandbox starts. Inside the sandbox, each credential
is supplied one of two ways, and in both, the real value never enters the VM:

- **Proxy-injected service secrets.** The sbx network proxy intercepts outbound HTTPS requests and writes the real
  credential into the request header at the network edge. The environment inside the VM only ever holds the literal
  string `proxy-managed`. Used for LLM providers, for MCP OAuth tokens, and for any MCP secret whose every occurrence
  is a conflict-free request-header value (see [the demotion rules](#the-generated-coyote-mcp-mixin)).
- **Placeholder-based custom secrets.** Everything else (e.g. MCP secrets that can't be expressed as a proxy header
  rule, MCP OAuth tokens that share a header slot with another credential, and every attached RAG's driver secrets)
  is registered with `sbx secret set-custom`. Inside the sandbox, `COYOTE_SECRET_<NAME>` (or
  `COYOTE_MCP_OAUTH_<SERVER>`) holds a unique placeholder (`sbx-cs-...`); whenever that placeholder appears in an
  outbound HTTP(S) request header to one of the secret's target hosts, the proxy swaps in the real value at the
  network edge. Coyote resolves `{{SECRET_NAME}}` placeholders from those env vars at startup. Either way, your
  `mcp.json` works unmodified inside the sandbox. See [Placeholder-based custom secrets](#placeholder-based-custom-secrets).

### How injection works

Before `sbx create` (and again on every re-attach), Coyote:

1. Reads your host `config.yaml` and locates any `{{SECRET_NAME}}` placeholder in your configured client's `api_key` field.
2. Decrypts that secret from your host vault.
3. Registers it with `sbx secret set <service>` (e.g. `anthropic`, `openai`, `gemini`).
4. Unless `--fresh` is passed, repeats the same process for **every** `{{SECRET_NAME}}` placeholder found anywhere in
   your `mcp.json` server configurations; i.e. `env`, `headers`, `args`, URLs, any nested field. There is no limit on the
   number of secrets per server, and one secret may be shared by several servers. Each **distinct secret** is
   registered once: proxy-injectable ones as a service secret under their kebab-cased name (`{{MY_SERVER_TOKEN}}`
   registers as `my-server-token`), the rest as [placeholder-based custom secrets](#placeholder-based-custom-secrets).
5. Registers every attached RAG's driver secrets as placeholder-based custom secrets too. A vault secret missing
   for an MCP server fails the launch; one missing for a RAG only warns. That RAG's queries would fail, nothing else.
6. Unless `--fresh` is passed, registers an OAuth credential for every remote MCP server you have signed in to on
   the host. These take their value from a host command rather than the vault; see
   [MCP OAuth through the credential proxy](#mcp-oauth-through-the-credential-proxy).

Secrets already registered with `sbx` are silently skipped to keep re-attaches fast; proxy-managed MCP OAuth
credentials are the exception and are re-registered on every launch. See
[Updating a registered secret](#updating-a-registered-secret) if you've rotated a credential.

If your LLM client uses **OAuth** instead of an API key (`auth: oauth` in your config), no secret is injected. The
sbx proxy handles OAuth natively without a stored key.

### Attached RAG collections

A RAG [attached to a remote Qdrant collection](RAG#qdrant---attaching-an-existing-collection) needs two things to work
inside a sandbox, and Coyote arranges both without being asked: the collection's host has to be reachable through the
network policy, and the API key has to reach the server without ever entering the VM.

When you attach a RAG, Coyote writes a mixin kit named `rag-<id>` under the `kits/` dir beside the RAG's yaml
(`<config-dir>/rags/kits/rag-<id>/rag-<id>.yaml` for a global RAG, `<config-dir>/agents/<agent>/kits/rag-<id>/` for an
agent-scoped one) declaring the host as an allowed domain. On launch that kit is discovered alongside the generated
`coyote-mcp` one, and every secret referenced by the RAG's driver configuration is registered as a
[placeholder-based custom secret](#placeholder-based-custom-secrets) targeting the host(s) found in that configuration
(any http(s) URL in the values contributes its host; the `host`/`url` keys also accept a bare `host[:port]`). Inside
the sandbox the driver sees the placeholder; the proxy swaps in the real key at the network edge. Queries then behave
identically inside and outside the sandbox.

This is also why a RAG's `api_key` must be a `{{SECRET_NAME}}` placeholder rather than the key itself: Coyote reads
that placeholder back out to learn which vault secret to hand to sbx. A literal key can't be provisioned, so Coyote
refuses to load a RAG configured that way and tells you which secret to create.

### The generated `coyote-mcp` mixin

Alongside secret registration, every non-`--fresh` launch renders a mixin kit named `coyote-mcp` at
`<cache>/sbx-kits/coyote-mcp/coyote-mcp.yaml` and passes it to `sbx create` as the last `--kit`. It carries two
things:

- **Network egress for your MCP servers.** Every remote server `url` in `mcp.json` contributes an entry to the
  sandbox's runtime network allow list (HTTPS on the default port as a bare host, anything else as `host:port`). You
  don't need to hand-maintain a kit just to reach the MCP servers you've already configured.
- **One credential declaration per proxy-managed secret.** Each entry names the sbx service (`my-server-token`), the
  in-sandbox env var (`COYOTE_SECRET_MY_SERVER_TOKEN`), and the proxy inject rules that let sbx write the real value
  into request headers at the network edge (`proxyManaged: true`). Custom secrets are **not** declared in the
  kit (sbx binds them itself), but their target hosts still contribute allow-list entries (ports preserved).
  Proxy-managed MCP OAuth credentials are declared the same way, as `coyote-mcp-oauth-<server>` bound to
  `COYOTE_MCP_OAUTH_<SERVER>`.

When sbx asks you to approve credential bindings on the first interactive run, each entry carries a description
naming the vault secret and the MCP server(s) that use it, so you can tell exactly what you're approving.
An MCP OAuth entry reads `Coyote OAuth token of MCP server '<server>'`. sbx asks only when it creates a sandbox on an
interactive run: re-attaching to an existing sandbox, or a launch without a terminal, never asks. A proxy-managed
credential with no binding is not injected, and requests that need it fail; see
[Credential bindings](#credential-bindings).

The service id of each declaration is the vault secret's name lowercased with runs of other characters turned into a
single dash. The composition checks refuse a service that another kit already binds in the same phase, so a vault
secret named like one of the [base kit](#the-base-kit) services (`OPENAI`, `anthropic`, ...) is refused with a
remedy: rename the vault secret (or its env placeholder) so its sandbox service id differs.

A secret is proxy-managed only when **every** occurrence of it across all servers is a single-placeholder HTTPS
header value. It is provisioned as a placeholder-based custom secret instead when any of these apply:

- It appears anywhere other than a request header: `env`, `args`, a URL, or any nested field.
- Its header value holds more than one placeholder (e.g. `Basic {{USER}}:{{PASS}}`) or a literal `%`.
- The server URL isn't HTTPS. (Non-default ports are fine: the inject rule targets `host:port`, mirroring the allow-list format.)
- **Two different secrets target the same header on the same domain**; e.g. two `mcp.json` entries pointing at
  the same host with different `Authorization` bearer tokens. The proxy injects per domain + header and cannot
  tell which credential a given request needs, so Coyote provisions *all* the conflicting secrets as custom
  secrets and explains why on stderr at launch. Because custom secrets are swapped by **placeholder value**, not
  by domain + header, the conflict resolves itself: each secret gets its own placeholder and every server
  authenticates correctly. Different secrets in different headers on one domain are fine and stay proxy-managed.

Either way, every server's domain stays in the generated allow list, so connectivity is never affected; only the
mechanism carrying the secret changes.

> **Not covered:** servers whose URL is buried in `args` rather than the `url` field (e.g. `npx mcp-remote
> https://...`) contribute no allow entry, because Coyote only derives egress from `url`. Add those domains to a
> [kit of your own](#extending-the-sandbox-auto-discovered-mixins).

### Placeholder-based custom secrets

`sbx secret set-custom` binds an env var to a secret value and a set of target hosts. Inside the sandbox the env
var holds a unique placeholder (`sbx-cs-...`); whenever that placeholder appears verbatim in an outbound HTTP(S)
request header to a target host, the proxy substitutes the real value at the network edge. Semantics worth knowing:

- **The secret must reach the wire verbatim, in a header.** A secret that gets *transformed* before it's sent (e.g.
  AWS SigV4 request signing, HMAC computation, a client that encodes or locally inspects the key), can never work
  under this scheme: the placeholder would be signed or encoded instead of the key. Such secrets have no sandbox
  support today.
- **Host-scoped targets.** Targets are host-only (sbx rejects `host:port` targets; the network allow list keeps
  the port). When Coyote can't derive any host for a secret (e.g. a stdio server whose config contains no URL)
  it registers the wildcard target `'**'` and says so at launch; the swap then applies to any destination the
  sandbox is allowed to reach.
- **Write-once values, drift-safe targets.** Re-launches skip secrets already registered with the right targets.
  If the derived host set changes, Coyote removes the old registration (by placeholder) and re-registers with the
  **union** of old and new targets. It never narrows a registration. An existing registration targeting `'**'` is
  left alone with a note that it's wider than needed.
- **Existing sandboxes.** Value updates reach running sandboxes, but a **newly registered env var** only exists in
  sandboxes created after it; Coyote prints a restart notice when that happens. Separately, Coyote hashes the
  generated kit per sandbox and warns on re-attach when the sandbox's baked-in network and credential rules have
  drifted from your current config. Remove and re-create the sandbox to pick up the new rules.

### MCP OAuth through the credential proxy

Remote MCP servers that use OAuth work inside the sandbox through the same sbx credential proxy, and the token never
enters the box. On every launch without `--fresh`, Coyote looks at each remote server in `mcp.json` (`type: http` or
`type: sse`) and, for every one you have signed in to on the host (its token file exists), registers a sbx secret
whose value comes from a host command instead of the vault:

```bash
sbx secret set coyote-mcp-oauth-<server> --force --refresh 5m \
  --command 'env COYOTE_CACHE_DIR=<host cache dir> <path to coyote> --mcp-oauth-token <server>'
```

- **The host keeps and refreshes the token.** sbx runs the command on your host when it needs the value: once when
  the secret is registered (to verify it), then at most every 5 minutes. The command prints the server's current
  access token and nothing else, refreshing it on the host first whenever it has less than 10 minutes of validity
  left, so the value sbx caches never expires while in use. `--mcp-oauth-token` is a hidden, host-only flag for sbx
  to call; it refuses to run inside a sandbox.
- **A token the host cannot provide fails registration.** When the verifying run fails (the refresh token expired
  or was revoked and the stored access token is about to lapse), sbx refuses the secret and the launch prints
  `Warning: failed to register sbx secret 'coyote-mcp-oauth-<server>' (...). Set it manually with: sbx secret set ...`.
  Run `coyote --auth-mcp <server>` on the host first, then relaunch (or run the printed `sbx secret set` command).
  A placeholder token prints the same warning for `sbx secret set-custom`, with the same remedy.
  A failed refresh alone does not fail registration: while the stored access token has at least 5 minutes left, the
  command prints it with a warning and sbx accepts it.
- **The box only sees a stand-in.** Inside the sandbox, `COYOTE_MCP_OAUTH_<SERVER>` holds the literal
  `proxy-managed`. Coyote sends it as `Authorization: Bearer proxy-managed` and the proxy writes the real token into
  that header at the network edge. No MCP token file exists in the box and nothing there refreshes a token.
- **Naming.** The service id is the server name lowercased with runs of other characters turned into a single dash,
  behind the `coyote-mcp-oauth-` prefix, so a server named `github` can never take over sbx's own `github` service.
  The env var is the server name uppercased with other characters turned into `_`. Two servers whose names map to
  the same service id or env var stop the launch with a message naming both.
- **Re-registered on every launch.** Unlike vault secrets, a proxy-managed OAuth credential is registered with
  `--force` each time, so it always points at the Coyote binary and cache dir you launched with.
- **Header conflicts demote to a placeholder.** The token is an `Authorization` header on the server's host, so the
  [demotion rules](#the-generated-coyote-mcp-mixin) apply to it like any other header secret. Two OAuth servers on the
  same host, or an OAuth server plus a vault secret in an `Authorization` header on that host, are registered as
  [placeholder-based custom secrets](#placeholder-based-custom-secrets) scoped to exactly that host, still backed by
  the host command:
  `sbx secret set-custom --env COYOTE_MCP_OAUTH_<SERVER> --host <host> --command '<token command>' --refresh 5m`.
  `COYOTE_MCP_OAUTH_<SERVER>` then holds the `sbx-cs-...` placeholder. As for every custom secret, later launches
  do not re-register an existing registration whose target hosts are unchanged; a change of target hosts replaces it.
- **A placeholder token loses its port scope.** sbx custom-secret targets are host-only, so when a placeholder
  token's server URL has a non-default port, the token is swapped in for requests to that host on any port, while the
  network allow list still names `host:port`. The launch says so while it plans credentials, before anything is
  registered, on every launch without `--fresh`:
  `Warning: the OAuth token for MCP server '<server>' (<host>:<port>) will be sent to <host> on any port, because sbx custom-secret targets cannot carry a port.`
- **`http://` servers are not provisioned.** The proxy injects only over HTTPS, so a server whose URL starts with
  `http://` is skipped with a warning at launch and has no OAuth token inside the sandbox. The `type: http`
  transport itself is fine; only the URL scheme matters.

#### Credential bindings

sbx injects a proxy-managed `coyote-mcp-oauth-<server>` service only when a credential binding authorizes it, and it
asks you to approve bindings only when a sandbox is created on an interactive run. Re-attaching to an existing
sandbox, or a launch without a terminal (`--headless`, piped input or output), never asks. When no binding covers the
service, sbx prints a note at launch that starts `Note: no binding authorizes coyote-mcp-oauth-<server>` and says the
credential was not injected; requests to that server then fail with HTTP 401. Either fix works:

- Re-create the sandbox from an interactive terminal (`sbx rm <NAME>`, then `coyote --sandbox --sandbox-name
  <NAME>`) and approve the binding when sbx asks.
- Add the binding yourself under `bindings:` in `~/.config/sbx/credentials.yaml`, scoped to the server's host:

```yaml
bindings:
  coyote-mcp-oauth-<server>:
    apiKey:
      domains: [<server host>]
```

Placeholder tokens are custom secrets, which sbx binds itself, so they need no binding.

#### Sign in on the host only

MCP sign-in does not work inside a sandbox. `.mcp auth <name>` and `coyote --auth-mcp <name>` refuse there with:

```
MCP sign-in is disabled in sandbox mode. Run `coyote --auth-mcp <name>` on your host; running sandboxes pick up the new token automatically.
```

Sign in (or sign in again) on the host with `coyote --auth-mcp <name>`. What happens next depends on when the
server was first signed in:

- **Signed in when the sandbox was created.** Refresh is automatic: the host refreshes the token and the next value
  sbx fetches reaches the running sandbox, with no restart. Signing in again on the host is picked up the same way.
  This assumes the binding was approved when the sandbox was created (see
  [Credential bindings](#credential-bindings)).
- **First signed in after the sandbox was created.** The sandbox has no credential binding or env var for that
  server, so it stays unauthenticated there until you re-create the sandbox (`sbx rm <NAME>`, then relaunch from an
  interactive terminal and approve the binding when sbx asks; re-attaching never asks).
  Inside the sandbox Coyote reports `No OAuth token for MCP server '<name>' in this sandbox` with that remedy. On
  the host, the next `coyote --sandbox` that re-attaches tells you as well:
  - a proxy-managed token adds a credential to the generated kit, so the launch warns that the MCP config changed
    and the sandbox's baked-in rules are stale;
  - a token demoted to a placeholder is not declared in the kit. The launch names its new
    `COYOTE_MCP_OAUTH_<SERVER>` env var as just registered and missing from the sandbox, and also warns that the
    rules are stale only when the demotion took another credential on that host out of the kit (the first conflict
    on that header).

#### Copied token files and a moved binary

- **Token files already inside a sandbox stay there.** Coyote never deletes files inside an existing sandbox. A
  sandbox created by a Coyote release that copied MCP OAuth token files into it still holds them, refresh tokens
  included, under `/home/agent/.cache/coyote/oauth/` (`mcp_*`) until you re-create it; the re-created sandbox gets
  its MCP tokens from the proxy.
- **Moving or reinstalling the Coyote binary.** The registered command holds the absolute path of the `coyote` you
  launched with. A proxy-managed token is healed on the next `coyote --sandbox`, which re-registers it. A demoted
  (placeholder) token keeps its old command, because Coyote does not re-register an existing custom secret whose
  target hosts are unchanged (a host change replaces it); remove it with
  `sbx secret rm --placeholder <placeholder> -f` (the placeholder is listed by `sbx secret ls`) and relaunch.
  That mints a new placeholder, so re-create the sandbox or update its env var as in
  [Updating a registered secret](#updating-a-registered-secret).

### First-run wizard inside the sandbox

If the sandbox has no Coyote config (a sandbox created with `--fresh`), Coyote runs a lightweight first-run wizard
when it starts inside the sandbox:

1. Pick your API provider.
2. For providers that support OAuth (Claude, OpenAI, Gemini, and any openai-compatible provider with bundled OAuth), optionally choose OAuth instead of an API key.
3. Pick a model.
4. Pick whether commands start with `.` (the default), `/`, or either one.

The resulting `config.yaml` contains no secrets. Credentials are still managed entirely by the sbx proxy.

### Updating a registered secret

Coyote skips secrets that are already registered to avoid unnecessary prompts on every sandbox launch. If you've
rotated a credential, update it manually on your host:

```bash
# See what's currently registered
sbx secret ls

# Overwrite an LLM provider credential (supply the new value via stdin)
echo "sk-new-value" | sbx secret set --force anthropic

# Overwrite an MCP secret, keyed by its kebab-cased secret name
echo "new-token-value" | sbx secret set --force my-server-token
```

The updated credential takes effect immediately; you do not need to restart the sandbox.

Placeholder-based custom secrets are keyed by placeholder instead. Update the value in your vault first
(`coyote vault update <NAME>`, or the flag form `coyote --update-secret <NAME>`), then:

```bash
sbx secret ls                                # the CUSTOM SECRETS section lists env, targets, placeholder
sbx secret rm --placeholder sbx-cs-XXXX -f   # drop the old registration
coyote --sandbox --sandbox-name <NAME>       # next launch re-registers it from the vault
```

Re-registration mints a **new placeholder**, so existing sandboxes hold a stale env value: re-create the sandbox,
or update the env var inside it to the new placeholder (Coyote and sbx both print the exact value to use).

### Vault operations inside the sandbox

Vault management commands (`coyote vault add`, `update`, `delete` and `list`, their flag forms `coyote --add-secret`,
`--update-secret`, `--delete-secret` and `--list-secrets`, and the `.vault` REPL commands) are **disabled inside the
sandbox** and will return an error directing you to your host. Manage your vault from your host machine.

### OAuth inside the sandbox

LLM provider OAuth tokens from your host cache dir are copied into a new sandbox, so the simplest path is to
authenticate on the host first (`coyote --authenticate <client>`) and then launch the sandbox. Those tokens refresh
inside the sandbox without a browser.

MCP server sign-in is host-only: run `coyote --auth-mcp <name>` (or `.mcp auth <name>`) on the host; inside the
sandbox both refuse. MCP tokens are not copied in. They arrive through the credential proxy and are refreshed on the
host, so a running sandbox keeps getting a current token for the servers it was created with, without holding it. See
[MCP OAuth through the credential proxy](#mcp-oauth-through-the-credential-proxy).

If you authenticate a client from inside the sandbox, the browser opens on your host but cannot reach Coyote's
`127.0.0.1` callback listener in the sandbox. Coyote detects this and prompts you instead: after you approve, the
browser shows a connection error page, and you paste the full URL from its address bar at the prompt. See
[Sandbox and headless environments](Clients#sandbox-and-headless-environments) for every flow.

## Extending the Sandbox: Auto-Discovered Mixins

To add applications, network allowances, credentials, or files to your sandbox beyond what the base kit provides, drop
a mixin kit directory under the `kits/` dir of any of these roots and Coyote discovers it on the next
`coyote --sandbox` that creates a sandbox, walking the roots in this order:

| Discovery path                                                   | Purpose                                                          |
|------------------------------------------------------------------|------------------------------------------------------------------|
| `<config-dir>/kits/<handle>/<handle>.yaml`                       | Top-level user kit. Applies to every sandbox you launch          |
| `<config-dir>/functions/kits/<handle>/<handle>.yaml`             | Kits for global [custom tools](Custom-Tools)                     |
| `<config-dir>/agents/<agent>/kits/<handle>/<handle>.yaml`        | Per-agent kits, applied for every sandbox                        |
| `<config-dir>/agents/<agent>/hooks/kits/<handle>/<handle>.yaml`  | Kits next to an agent's [hook](Hooks) scripts                    |
| `<config-dir>/rags/kits/<handle>/<handle>.yaml`                  | RAG kits Coyote generates as `rag-<id>` on attach                |
| `<config-dir>/roles/kits/<handle>/<handle>.yaml`                 | Kits for [roles](Roles)                                          |
| `<config-dir>/roles/hooks/kits/<handle>/<handle>.yaml`           | Kits next to role hook scripts                                   |
| `<config-dir>/hooks/kits/<handle>/<handle>.yaml`                 | Kits next to your global [hook](Hooks) scripts                   |
| `<ancestor>/.coyote/kits/<handle>/<handle>.yaml`                 | Workspace kits: every ancestor of the current dir, nearest first |

Within one root, kit directories apply in name order. All agent `kits/` roots come before all agent `hooks/kits/`
roots. Coyote does not scan for kits anywhere else; these roots are the whole surface, so a kit outside them is
ignored. Hook-directory kits let a hook script that runs inside the sandbox declare its own install hooks and network
needs.

The workspace walk follows the same convention as [Memory](Memory): Coyote walks up from your current directory and
applies the `.coyote/kits/` dir of every ancestor that has one. Use this to ship per-project sandbox extensions in
your repo. The same goes for a repo you cloned: its `.coyote/kits/` grants its install hooks, egress and credential
declarations the next time you create a sandbox from that directory, so review such a kit the way you would review a
[bundle](Bundles).

Rules the launch enforces, each a hard stop with the offending path in the message:

- The handles `coyote` (the base kit) and `coyote-mcp` (the generated kit) are reserved.
- A handle may appear once across all roots; `sbx kit handle '<h>' is declared twice: <a> and <b>` names both.
- A kit that fails to load or is not a valid mixin aborts the launch before anything is registered.
- The composition checks also refuse a credential `(service, phase)` or a lifecycle `files[].path` declared twice
  across the base kit, every discovered kit and the generated `coyote-mcp` kit. The earliest kit owns the entry; the
  message names both.

### Kit layout

A kit is a directory named after its handle holding exactly one `<handle>.yaml`; the directory name, the yaml stem
and the handle are the same string. The yaml opens with the kit syntax line, declares `schemaVersion: "3"` and
`kind: mixin`, and lists its capabilities. A mixin may not carry a `<handle>.dockerfile`; only a workload kit (the
base kit) has one. Here's a complete working example that adds `ruff` to every sandbox:

```text
<config-dir>/kits/python-tooling/python-tooling.yaml
```

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
displayName: Python tooling
description: Install the ruff Python linter for use in any sandbox
capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      install:
        allow:
          - files.pythonhosted.org
          - pypi.org
      runtime:
        allow:
          - files.pythonhosted.org
          - pypi.org
  - type: com.docker.sandbox/lifecycle@1
    config:
      install:
        - command: uv tool install ruff
          user: "1000"
          description: Install ruff via uv
```

After saving this file, your next `coyote --sandbox` applies it to any sandbox it creates. See the
[official sbx kit reference](https://docs.docker.com/ai/sandboxes/customize/kits/) for the full schema; Coyote
checks the kit shape above and sbx validates the rest of the schema when it builds the kit.

### What a mixin can declare

A mixin declares capabilities. Four are available to it; `com.docker.sandbox/sbx@1` belongs to the base kit and is
refused in a mixin.

| Capability | Purpose |
|------------|---------|
| `com.docker.sandbox/network-policy@1` | Extra egress: `config.runtime.allow` for the running sandbox, `config.install.allow` for install hooks. Bare host = HTTPS on 443; use `host:port` for anything else. `*.host` matches **exactly one** subdomain label. It covers `api.host` but not `a.b.host`, and not the bare `host` itself. There is no allow-all `'*'`. |
| `com.docker.sandbox/credential@1` | A proxy-managed secret: `config.service` names the sbx service, `config.phase` is `runtime` (the default), `install`, or a list of both, and `config.apiKey.{name,proxyManaged,inject[{domain,header,format}]}` says which env var holds the sentinel and where the proxy writes the real value. Every inject `domain` **must** also appear in that phase's allow list. Bind values with `sbx secret set <service>`. |
| `com.docker.sandbox/lifecycle@1` | `install[]` commands run once at create, `startup[]` commands run on every start; each entry has a `command` string (sbx runs it with `/bin/sh`), an optional `user` (`"0"` root, `"1000"` agent) and `description`. `files[{path,mode,content,overwrite}]` writes files into the sandbox. A mixin may not set `interactive`. |
| `com.docker.sandbox/agent-context@1` | Instructions for the agent running inside the sandbox, as inline `content`. `filename` is allowed only together with `directory`. |

Allow lists from every kit add up, so a domain only has to be allowed once. Handles, credential services per phase and
lifecycle file paths have to be unique across the whole set (see the rules above).

The credential capability means a custom tool's kit can ship real proxy-managed auth, not just open domains. For
example, a tool hitting an internal API could ship `<config-dir>/kits/internal-api/internal-api.yaml`:

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
description: Internal API token for the my-report tool
capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      runtime:
        allow:
          - internal-api.example.com
  - type: com.docker.sandbox/credential@1
    optional: true
    description: Internal API token for the my-report tool
    config:
      service: internal-api
      phase: runtime
      apiKey:
        name: INTERNAL_API_TOKEN
        proxyManaged: true
        inject:
          - domain: internal-api.example.com
            header: Authorization
            format: "Bearer %s"
```

Inside the sandbox, `INTERNAL_API_TOKEN` holds the literal string `proxy-managed`; the real value (bound once via
`sbx secret set internal-api`) never enters the VM. Requests to `internal-api.example.com` get the
`Authorization: Bearer <token>` header added at the proxy. `format` takes exactly one `%s`.

### Bundling static files alongside a mixin

For a mixin, `<handle>.yaml` is the whole kit: no dockerfile, and no sibling tree of files that sbx copies in. Small
files travel inline, as `files[]` entries of the lifecycle capability; each one names the `path` it lands at inside
the sandbox, an optional `mode`, and whether to `overwrite` a file already there:

```yaml
  - type: com.docker.sandbox/lifecycle@1
    config:
      files:
        - path: /home/agent/.local/bin/my-report
          mode: "0755"
          overwrite: true
          content: |
            #!/bin/sh
            exec curl -fsS https://internal-api.example.com/report "$@"
```

Anything larger (binaries, package trees) is fetched by an `install[]` command from a host in the install allow list,
or baked into the image by a workload kit's `<handle>.dockerfile` (see [Custom Kit Override](#custom-kit-override)).

### Built-in kits Coyote ships

Coyote ships three mixin kits and writes them into your config dir when you run `coyote` on the host. They are
discovered like any other kit, so a brand-new install has to start `coyote` once before `--sandbox` sees them:

- `<config-dir>/functions/kits/built-in-tools/` allows the domains used by every built-in global tool and the
  default MCP server set: Wikipedia, arxiv, jina, wttr, WolframAlpha, Perplexity, Tavily, Twilio, atlassian MCP,
  ddg-search MCP, npm registry, Docker registries.
- `<config-dir>/agents/sisyphus/kits/sisyphus-ddg/` allows DuckDuckGo plus a curated set of common content domains
  for the Sisyphus agent's web-search MCP server, and tells the agent how to ask for more.
- `<config-dir>/agents/probe/kits/agent-probe/` preinstalls Hurl and grpcurl for the probe agent through install
  hooks, with the GitHub release endpoints and Ubuntu mirrors those installs download from in its install allow list.

The generated `coyote-mcp` kit is the fourth kit on a non-`--fresh` launch; it is rendered into the cache, not the
config dir. See [The generated coyote-mcp mixin](#the-generated-coyote-mcp-mixin).

### Sharing kits with others

A kit in `<config-dir>/agents/<agent>/kits/` travels with the agent if you publish it via the [Bundles](Bundles)
mechanism. See that page for the security implications. Installing a bundle that ships a kit grants the included
install hooks and network domains the next time you `coyote --sandbox` creates a sandbox.

## The base kit

The embedded `coyote` kit is a workload kit: `coyote.yaml` plus `coyote.dockerfile`. The dockerfile builds on the
release image (`FROM darkalex17/coyote:v<version>`) and sets the environment every Coyote sandbox runs with:
`IS_SANDBOX=1`, `COYOTE_CONFIG_DIR=/home/agent/.config/coyote`, `COYOTE_LOG_LEVEL=INFO`, `EDITOR=nano` and
`GOOGLE_API_KEY=proxy-managed` (the conventional variable for sandbox tools that talk to Google; Coyote's own Gemini
client reads `GEMINI_API_KEY`, which the kit's `gemini` credential binds, so this one only carries the proxy
sentinel). The yaml declares:

- the runtime allow list for Coyote's own needs (GitHub releases and model registry, package managers, LLM API and
  OAuth endpoints);
- 21 optional proxy-managed credentials, one per LLM provider (`openai`, `anthropic`, `gemini`, `cohere`, `groq`,
  `openrouter`, `ai21`, `cloudflare`, `deepinfra`, `deepseek`, `mistral`, `perplexity`, `voyageai`, `xai`, `jina`,
  `ernie`, `hunyuan`, `minimax`, `moonshot`, `qianwen`, `zhipuai`). Inside the sandbox each provider's env var
  (`OPENAI_API_KEY`, ...) holds the literal `proxy-managed` whether or not a value is bound; an unbound one simply
  never gets a real header;
- one lifecycle install hook that configures git SSH commit signing, and one lifecycle file,
  `/home/agent/.config/git/ssh-signing-key-command` (mode `0755`), that resolves the forwarded agent key. There is no
  startup hook;
- an agent-context file, `COYOTE.md`, which sbx places beside the mounted workspace (in its parent directory).

A sandbox created with `--fresh` gets no copied config, so the first `coyote` inside runs the
[first-run wizard](#first-run-wizard-inside-the-sandbox).

## Custom Kit Override

If you want to point Coyote at a completely different base kit instead of the embedded one (e.g. for development,
hardening, or a fork), set `COYOTE_SANDBOX_KIT` to a **workload kit directory**: `kind: workload`, holding
`<handle>.yaml` and `<handle>.dockerfile`:

```bash
COYOTE_SANDBOX_KIT=./my-fork-of-coyote-kit/ coyote --sandbox
```

When this environment variable is set, Coyote skips the embedded-kit extraction entirely, loads the override as a
workload kit (a missing dockerfile or a `kind: mixin` is refused) and passes its path to `sbx create` in place of the
base kit. Discovered kits and the generated `coyote-mcp` kit still apply on top. The dockerfile is where
`IS_SANDBOX=1`, `COYOTE_CONFIG_DIR`, `COYOTE_LOG_LEVEL`, `EDITOR` and `GOOGLE_API_KEY` come from, so a fork needs to
keep them. Use this sparingly. The embedded kit is what every documented `coyote --sandbox` workflow assumes.

## Nesting

Sandbox mode refuses to start a sandbox if `$IS_SANDBOX` is already set. The base kit's dockerfile sets `IS_SANDBOX=1`
inside every Coyote sandbox, so running `coyote --sandbox` from within a sandbox is a no-op error because you're
already in one.

## Troubleshooting

If something looks wrong, these are your two debugging switches:

| Switch               | Effect                                                                                   | Use when                                                                  |
|----------------------|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| `--fresh`            | Skips host config copy, MCP secret injection (MCP OAuth credentials included), and the generated `coyote-mcp` kit (so MCP servers get no auto egress); LLM credentials still injected via proxy | You want a clean-slate sandbox with no copied state                      |
| `COYOTE_SANDBOX_KIT` | Points at an alternate workload kit instead of the embedded one                          | Developing a fork of the kit or hardening for a specific environment      |

### Common failures

- **`sbx v... is too old`.** Update the `sbx` CLI; see [Requirements](#requirements).
- **A kit causes `sbx create` to abort.** Check the verbose kit log to identify which kits were being applied when
  it failed. Inspect each kit's lifecycle `install` hooks. Temporarily move the kit directory aside to confirm.
- **A malformed kit aborts launch before `sbx create` runs.** Coyote fails fast with a message naming the kit dir:
  a missing or misnamed `<handle>.yaml`, a wrong first line, a `schemaVersion` other than `"3"`, a dockerfile
  beside a mixin, a reserved or repeated handle, or an inject domain missing from the allow list. Fix the kit or
  temporarily move it aside.
- **The launch refuses a credential service declared twice.** A vault secret's service id collides with one the base
  kit or another kit binds. Rename the vault secret (or its env placeholder) as the message says.
- **An API request from inside the sandbox fails with an auth error.** The secret may not have been registered or may
  be stale. Run `sbx secret ls` on your host to check, then see
  [Updating a registered secret](#updating-a-registered-secret).
- **A custom tool fails with `command not found`.** The tool's required binary isn't installed in the sandbox. Add an
  install hook to the matching kit (per-tool, per-agent, or top-level user kit). See [Custom Tools](Custom-Tools#sandbox-support).
- **A network request from inside the sandbox hangs or fails.** The domain isn't in any runtime allow list. Remote
  MCP servers from `mcp.json` are auto-allowed via the generated [`coyote-mcp` kit](#the-generated-coyote-mcp-mixin);
  anything else needs a kit of your own. The sandbox's proxy denies all unlisted traffic silently. Install hooks have
  their own `install.allow` list.
- **The MCP config changed warning on re-attach.** The sandbox was created with older `mcp.json` rules. `sbx rm <NAME>`
  and relaunch to bake in the current ones. A first host sign-in to an MCP server whose token is proxy-managed
  raises the same warning; a token demoted to a placeholder is reported differently (see
  [Sign in on the host only](#sign-in-on-the-host-only)).
- **An MCP server reports that it is not signed in, or fails with 401, inside the sandbox.** Sign in on the host with
  `coyote --auth-mcp <name>`; a sandbox that already had the server provisioned picks up the new token on its own,
  otherwise re-create the sandbox. `sbx secret ls` on the host should list `coyote-mcp-oauth-<server>` (or a custom
  secret for `COYOTE_MCP_OAUTH_<SERVER>`). A server with an `http://` URL is never provisioned; see
  [MCP OAuth through the credential proxy](#mcp-oauth-through-the-credential-proxy).

## When not to use sandbox mode

- **You only need filesystem isolation, not network or process isolation**. sandbox mode trades a few minutes of
  first-run setup and ongoing VM overhead (one Docker daemon per sandbox) for full hypervisor isolation. If you only
  want to restrict which files Coyote can touch, the existing per-tool permission model is lighter weight.
- **Fast one-off shell commands**. Sandbox attach is fast on warm sandboxes, but cold-start (first-time image pull)
  takes time.
- **You need to interact with host-only resources** (the host's clipboard, host system services, certain GUI
  integrations). Sandboxes can't see the host beyond the mounted workspace and the proxy-mediated network.

## Mesh inside a sandbox

The [Coyote Mesh](Mesh) lets Coyote sessions find each other and exchange messages and files over Reticulum, a
network that needs no central server. Coyote in a sandbox joins it as a client of the host's `rnsd`, the Reticulum
daemon, so a session in the sandbox reaches the same peers, relays and community nodes the host does. The LAN itself
stays out of reach: Reticulum's AutoInterface finds other machines by link-local multicast, and that does not cross
`sbx`.

### Joining through the host rnsd

When the host config has `mesh.enabled: true`, `coyote --sandbox` (without `--fresh`) plans the join on every launch:

- The port is `mesh.rnsd.port` from the host config, or `37428`, Reticulum's default shared-instance port, when it is
  unset on a host other than Linux.
- The generated `coyote-mcp` kit gets a runtime allow rule for `localhost:<port>` and a startup hook that runs
  `socat TCP-LISTEN:<port>,bind=127.0.0.1,fork,reuseaddr TCP:host.docker.internal:<port>` in the background. The hook
  runs again on every container start, so the forward comes back after `sbx stop` and a re-attach. sbx 0.49.1 passes
  raw TCP from the sandbox to `host.docker.internal`.
- The sandbox's copy of config.yaml gets `mesh.rnsd.port: <port>`, so Coyote inside dials `127.0.0.1:<port>` and
  lands on the host rnsd. The copy is written from the parsed YAML: every setting survives, but the host file's
  comments and key order do not. A host file that already names the port is copied as it is.
- Before `sbx ls`, Coyote checks that something on the host accepts a TCP connection on `127.0.0.1:<port>`, and warns
  when nothing does (on Linux, `Start rnsd on the host` is followed by `with shared_instance_type = tcp and
  shared_instance_port = <port>`):

```text
Warning: nothing accepted a TCP connection on 127.0.0.1:<port>, where Coyote in sandbox '<name>' expects the host
rnsd shared instance; until rnsd answers there, Coyote in the sandbox reports a lost rnsd connection and keeps
redialing it. Start rnsd on the host; the sandbox reconnects and announces by itself.
```

The launch goes ahead. Coyote in the sandbox still prints `Joined the mesh as ...`, because the forward inside the
sandbox accepts its dial, then repeats `WARNING: mesh service at 127.0.0.1:<port> lost its connection: the mesh service closed the
connection; the transport is redialing it` notices while it redials every 2 seconds. Once the host rnsd answers, the
redial holds and the session announces again on its own; no `.mesh on` is needed.

On Linux, rnsd's shared instance is an abstract socket unless its config says otherwise, and a sandbox cannot reach
an abstract socket. A Linux host therefore needs a TCP shared instance and `mesh.rnsd.port` set to its port (see
[Mesh Deployment](Mesh-Deployment)). Without the port, or with `mesh.rnsd.port: 0`, the launch adds no forward,
writes `mesh.enabled: false` into the sandbox's copy of config.yaml, and prints one of these on every launch:

```text
Warning: mesh.enabled is true but mesh.rnsd.port is unset; on Linux the host rnsd shared instance is an abstract
socket a sandbox cannot reach, so Coyote in sandbox '<name>' will not join the mesh. To join from sandboxes, set
shared_instance_type = tcp and shared_instance_port = <port> in the [reticulum] section of ~/.reticulum/config,
restart rnsd, set mesh.rnsd.port: <port> in config.yaml, then re-create the sandbox: sbx rm <name>

Warning: mesh.rnsd.port 0 is out of range; use 1-65535; Coyote in sandbox '<name>' will not join the mesh. Fix
mesh.rnsd.port in config.yaml, then re-create the sandbox: sbx rm <name>
```

A host with the mesh off changes nothing: the sandbox gets the host's config.yaml as it is, and no warning prints. The
mesh never stops a launch.

Things to know:

- The Coyote inside the sandbox comes from the sandbox image, so it joins only when that image's Coyote has the mesh.
  The shipped kit pins an image without it until the next release; a [custom kit](#custom-kit-override) can point at
  a newer image in the meantime.
- The forward, the allow rule and the config.yaml copy are fixed when the sandbox is created. On re-attach, a sandbox
  whose forward does not match the host's mesh settings (the mesh turned on or off, or a new port), including one
  created before Coyote planned the mesh, warns that its rules are stale on every re-attach until it is re-created
  with `sbx rm <name>`. Switching the host from the mesh off to a setup that cannot join is not reported, because
  neither adds a forward; the warning above prints on every launch instead.
- Only the config dir's config.yaml is rewritten. With `COYOTE_CONFIG_FILE` pointing outside the config dir, or with
  no config.yaml in the config dir when the sandbox is created, the sandbox gets no rewrite and Coyote prints a
  warning naming the setting to add and `sbx rm <name>`.
- On a join, the sandbox reaches the host rnsd's shared-instance port directly, and rnsd does not authenticate its
  clients. Any code in the sandbox can therefore use the mesh through the host's rnsd, not only Coyote. To keep a
  sandbox off the host's mesh, turn the host's mesh off or launch with `--fresh`.
- A session announces itself when its mesh turns on and then about once an hour (every 61 minutes), so Coyote
  in a sandbox started after a host session does not see that host session until the host announces again. Running
  `.mesh off` and then `.mesh on` on the host announces at once.

### Identity and trust

`coyote --sandbox` without `--fresh` copies the host config dir into the sandbox, and that copy includes `mesh/` (the
identity key and `trust.yaml`) and the session files; only the vault file is skipped. Coyote in the sandbox therefore
joins the host's rnsd under the host's identity and trust list. With a copied session that already has a
`mesh_instance_id` it announces the host's own destination. The instance lock that would refuse this lives under the
cache dir's `mesh/`, which is not copied (only LLM provider OAuth tokens are carried over from the cache dir), so if
the host's node is also on, two nodes announce one destination through the same rnsd: turn the host's mesh off first,
use a different session, or `.mesh on --fresh` in the sandbox. With a new session it announces as a second
destination of the host's identity, so identity-tier grants peers gave the host extend to the sandbox and
destination-only trusters see a knock. For a separate identity, delete `mesh/identity.key` inside the sandbox before
`.mesh on` so a new key is minted, or create the sandbox with `--fresh` (ignored on re-attach), which copies no
identity and does not join through the host. The copied key is chowned to `agent`, but whether `sbx cp` preserves
its `0600` mode is not something Coyote controls: check the mode, since `.mesh on` refuses a key with the `is
readable by other users` error otherwise.

### Without the host forward

The image's entrypoint also starts an `rnsd` inside the sandbox from v0.10.4 (the keep-alive command goes through the
same entrypoint). It listens on the sandbox's abstract socket, so it does not collide with the TCP forward. Coyote
joins through the host when the launch planned the forward; otherwise, as with `--fresh`, `.mesh on` attaches to that
in-sandbox daemon, which hears only the sessions in that sandbox. Set `COYOTE_MESH_RELAY=host:port` on the sandbox to
have that daemon dial a relay (a node that forwards traffic between others), or `COYOTE_MESH_RNSD=0` to start none
and run an rnsd of your own on `mesh.rnsd.port` (see [Mesh Deployment](Mesh-Deployment) and
[Mesh Containers](Mesh-Containers)).

The relay has to be allowed through the egress policy: add its `host:port` to a kit's runtime allow list. A bare host
means HTTPS on 443, so a relay on any other port has to be written `host:port`, as in
[What a mixin can declare](#what-a-mixin-can-declare). The same entry covers the in-sandbox daemon's
`COYOTE_MESH_RELAY` dial.

The mesh state (identity, trust list, peer table, locks) lives under the sandbox's config and cache directories like
everything else Coyote keeps there. Running the published image outside `sbx` is on
[Mesh Containers](Mesh-Containers).

## See Also

- [Docker Sandboxes: Official Docs](https://docs.docker.com/ai/sandboxes/)
- [Vault](Vault): How Coyote's vault works; vault management is disabled inside sandboxes
- [Environment Variables](Environment-Variables): Including `COYOTE_SANDBOX_KIT`
- [Clients](Clients#authentication): Auth flows you may need to redo inside the sandbox for OAuth providers
- [Mesh](Mesh): Coyote instances discovering and messaging each other; see [Mesh inside a sandbox](#mesh-inside-a-sandbox)
