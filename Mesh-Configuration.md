This page is for changing how your sessions take part in the [Coyote Mesh](Mesh). Most people need only
`.mesh setup`, which asks a few questions and writes the settings for you. The rest of the page lists every setting
in the `mesh:` block of `config.yaml`, what a bad value prints, the backups Coyote keeps when it edits a config file,
and the files the mesh keeps on disk. How sessions talk to each other is specified in the SCOPE specification,
https://github.com/Dark-Alex-17/scope-protocol; you do not need it to change a setting.

## Setting up with `.mesh setup`

Run `.mesh setup` in the REPL. It asks six questions, shows each setting that would change, and writes the `mesh:`
block of `config.yaml` only after you say yes. Every question shows what is set now as `Now: <value>`. Press Esc at
any question, or answer no at the end, and nothing is written:

```text
Nothing was changed.
```

The questions, in order:

1. `What name should other sessions see for this installation?` sets `display_name`. With a name already set you
   pick `Keep "<name>"`, `Type a new one` or `None`. With none set you type one; a blank answer leaves it unset.
2. `Your own name, shown with it (optional):` sets `person_name`, the same way.
3. `Which mesh service on this machine should Coyote use?` sets `rnsd.instance` and `rnsd.port`. Pick
   `The default one`, `One with its own name` or `One listening on a local TCP port`, or `Keep "<current>"` when you
   chose one before. A name is asked as `The name the mesh service runs under:` and a port as
   `The local TCP port the mesh service listens on:`. A blank name is asked again with `The name cannot be blank.`,
   and a bad port with `That is not a port; use 1-65535.`
4. `Join the mesh whenever Coyote starts?` sets `enabled`. The choices are `Yes` and `No`, your current answer
   first.
5. `What should your envoy tell trusted people who ask about this session?` sets `brief`. The choices are listed
   with your current one first:
   - `auto: your envoy answers from the session digest, your note and the todo list`
   - `manual: only your note and the todo list`
   - `off: nothing about this session`
6. `Add a mailbox server, where messages wait while you are away?` adds to `propagation_nodes`. Pick
   `Keep the list as it is (<n>)`, or `Add one by its address` and answer `The mailbox server's address:`. An address
   that is not 32 hex characters is asked again with
   `That is not a mailbox server address; use the 32 hex characters of the server's full address.` The new address
   goes first in the list, and one already in the list is not added twice.

Coyote then checks your answers as `.mesh on` would (see [Validation](#validation)) and shows each setting that
changes, with its value now and after. It draws them as a table like this one, where `not set` means no value:

| setting             | now     | after          |
|---------------------|---------|----------------|
| `mesh.display_name` | `old`   | `Ada's laptop` |
| `mesh.person_name`  | not set | `Ada`          |
| `mesh.enabled`      | `false` | `true`         |
| `mesh.brief`        | `auto`  | `manual`       |

It asks `Write these settings to config.yaml?`, where Enter alone means no. When you say yes:

```text
Wrote the mesh settings to config.yaml; the old file is config.yaml.bak.
```

When your answers change nothing, it asks nothing more and prints:

```text
The mesh settings already match; config.yaml was not changed.
```

The REPL uses the new settings at once. A session that is already on the mesh keeps its old connection until it
joins again, so setup then adds:

```text
The mesh is on: run `.mesh off`, then `.mesh on`, to apply connection changes.
```

Setup never installs or starts anything. It checks whether the mesh service you picked answers, and when nothing
listens there it prints the one command that installs `rnsd`, the program that is the mesh service, and keeps it
running. Running it is up to you. On Linux and macOS:

```text
The mesh service (`rnsd`) is not running on this machine. This one command installs it and keeps it running:
  curl -fsSL https://raw.githubusercontent.com/Dark-Alex-17/coyote/refs/heads/main/scripts/mesh-relay.sh | bash
```

On Windows the second line is
`powershell -NoProfile -ExecutionPolicy Bypass -Command "iwr -useb https://raw.githubusercontent.com/Dark-Alex-17/coyote/refs/heads/main/scripts/mesh-relay.ps1 | iex"`.
[Mesh Platform Support](Mesh-Platform-Support) has the details for each platform.

Setup asks its questions in the full-screen UI or on a terminal. With no terminal to ask on, it prints its usage and
asks nothing. It does not run inside a sandbox:
`Setting up the mesh is not supported inside a sandbox; set it up on the host, then re-create the sandbox`. And it
needs a config file to edit: ``There is no config file at <path>; run `coyote` once to create one``.

## What setup changes in `config.yaml`

Setup rewrites only the `mesh:` block. Every other line of `config.yaml` comes back exactly as it was, comments and
blank lines included, and so does every key inside `mesh:` that the questions do not cover. A setting you leave at
its default is not written out unless the file already has it. With no `mesh:` block, setup adds one at the end of
the file.

### The backup, `config.yaml.bak`

Before it writes, setup saves the file as it was in `config.yaml.bak`, next to `config.yaml`. When `config.yaml` is a
symlink, setup writes to the file it points to and puts the backup next to that file. The backup holds only the text
from before the last change: each run that writes replaces it. Both files are written readable by you alone (mode
0600), because a config file can hold API keys. To undo a change, copy `config.yaml.bak` back over `config.yaml`.

### When setup writes nothing

Setup refuses, and leaves the file as it was, when:

- the file changed after setup read it, for example in your editor: `'<path>' changed since it was read; not overwriting it`.
  Run `.mesh setup` again.
- the file has two top-level `mesh:` keys:
  ``config.yaml has more than one top-level `mesh:` key; keep one and try again``.
- the block is written on one line between braces:
  ``the `mesh:` block in config.yaml is written as a flow mapping `{...}`; rewrite it as an indented block and try again``.
- the file has a placeholder without quotes:
  ``config.yaml has an unquoted `{{...}}` placeholder or another non-scalar key``. Quote it, as in `'{{OPENAI_API_KEY}}'`.
- the block cannot be read as mesh settings: ``the `mesh:` block in config.yaml is not valid``.
- an answer fails a check in [Validation](#validation); setup prints that check's error.

## The `mesh:` block

Every setting has a default, so a `config.yaml` without a `mesh:` block is the same as the block below with
`enabled: false`. The block is the one Coyote's config template carries, comments and all. A few of its comments use
older words for mesh ideas; [Mesh Glossary](Mesh-Glossary) gives today's word for each.

```yaml
mesh:
  enabled: false                 # Join the mesh whenever this REPL has a session: at start with --session, or when you enter one with .session (default: false);
                                 # .mesh off keeps it off for the rest of the run; one-shot runs (--macro, a prompt on the command line) never join. Nothing
                                 # leaves the machine while this is false
  announce: true                 # Advertise this session so other sessions can see it (default: true); false = outbound-only, see other sessions without
                                 # being seen; also turns the automatic mailbox sync off (`.mesh messaging sync` still works)
  display_name: null             # Opt-in plaintext label carried in what this session advertises (default: null = nothing but the protocol
                                 # version is advertised)
  about: null                    # One human-written line (up to 200 characters) on what this session's envoy can help with; carried on the status card to
                                 # trusted sessions only, never advertised (default: null = nothing)
  share_session_name: true       # Carry this session's name on the status card to trusted sessions only; never advertised, never in a request to be trusted
                                 # or a message, never logged (default: true in Coyote; the SCOPE spec's default is off, since a session name may be a
                                 # project or customer codename)
  person_name: null              # The name you prefer to be called (up to 64 characters), carried on the status card to trusted sessions only; never
                                 # advertised, never in a request to be trusted or a message, never logged (default: null = no name is sent; display_name
                                 # is never used in its place)
  rnsd:                          # The mesh service on this machine (rnsd, its shared instance), this session's only way onto the mesh. Run
                                 # scripts/mesh-relay.sh once per machine to install and start it; LAN, relays, LoRa/RNode, I2P, UDP and serial are all
                                 # configured in the mesh service itself
    instance: null               # The mesh service instance (default: null = `default`); on Linux and Android this session dials its abstract
                                 # socket @rns/<instance>
    port: null                   # The mesh service's loopback TCP port (default: null = the abstract socket on Linux and Android, TCP 37428 elsewhere).
                                 # Set, this session dials TCP 127.0.0.1:<port> on every platform
                                 # Coyote reads the count of sessions on this network (the `.mesh status` row) from the local mesh service's interface
                                 # stats (its config dir found as the mesh service finds it), and falls back to the sessions heard when it cannot
  brief: auto                    # What the envoy serves to trusted sessions (default: auto): auto = status card + session digest + user brief;
                                 # manual = card + user brief only, no model spend; off = card only
  digest_prompt: null            # Prompt used to build the shareable session digest. If null or blank, uses built-in default
  brief_model: null              # Model used to build the digest (e.g. 'openai:gpt-4o-mini') (default: null = the session's current model)
  envoy_model: null              # Model the envoy answers other sessions with (default: null = the configured model_id;
                                 # the envoy never follows a `.model` switch)
                                 # Behaviour varies by model: a cautious one escalates more; if the default refuses or over-escalates, point this at
                                 # a cheaper model or one from another provider
  envoy_escalation_timeout: 0    # Seconds the envoy holds another session's question open for the human before handing it off (default: 0 = hand off at
                                 # once; the question stays open for `.mesh envoy answer`; a hold longer than the 120 s run ceiling is cut to it)
  knock_retention_hours: 24      # How long unanswered requests to be trusted from known users are kept (default: 24; must be 1 or more)
  collision_protection: false    # Whether a user you trust for every session is refused when it advertises or claims an instance id recorded under
                                 # another user, or heard in the people list under one trusted for every session (default: false = served, with a
                                 # warning to you; true = refused with an error until you trust its new session address with `.mesh access trust`; a
                                 # session you trusted on its own is served either way)
  peer_max_concurrent: 1         # Envoy runs one sending user may have queued or running at once; on a live link a message that would start a run while
                                 # the sender already has that many queued or running is refused before it is acknowledged with the bare throttled code, which
                                 # names no reason, and is not filed; through a mailbox server it is filed in the inbox for the human without an envoy run and
                                 # the sender gets one typed reply per user, per reason, per hour (default: 1; 0 = unlimited)
  peer_max_messages_per_hour: 60 # Messages accepted from one sending user per hour, in fixed hourly windows kept in memory (a restart opens a fresh window);
                                 # further messages are refused: on a live link with the bare throttled code before acknowledgement, not filed; through a
                                 # mailbox server with one typed reply per user, per reason, per hour, the message filed in the inbox for the human without an
                                 # envoy run; plus one folded REPL line per user, per reason, per hour, with the folded count reported the next time that user
                                 # is heard from after the hour rolls over (default: 60; 0 = unlimited)
  peer_max_tokens_per_hour: 100000 # Model tokens one sending user may cost per hour, counted after each envoy run, so the runs in flight may overshoot the
                                   # ceiling by at most peer_max_concurrent runs; on a live link a message that would start a run after the hour's token ceiling
                                   # is already spent is refused before it is acknowledged with the bare throttled code, which names no reason, and is not filed;
                                   # one acknowledged before the ceiling was reached and refused when its turn comes is filed in the inbox and answered with the
                                   # typed `budget_exhausted` reply; through a mailbox server it is filed in the inbox for the human without an envoy run and the
                                   # sender gets one typed reply per user, per reason, per hour (default: 100000; 0 = unlimited)
  peer_max_cost_usd_per_hour: 0  # USD one sending user may cost per hour, counted like the token ceiling and enforced only when the envoy model's prices are
                                 # known; on a live link a message that would start a run after the hour's cost ceiling is already spent is refused before it is
                                 # acknowledged with the bare throttled code, which names no reason, and is not filed; one acknowledged before the ceiling was
                                 # reached and refused when its turn comes is filed in the inbox and answered with the typed `budget_exhausted` reply; through
                                 # a mailbox server it is filed in the inbox for the human without an envoy run and the sender gets one typed reply per user,
                                 # per reason, per hour (default: 0 = no cost ceiling; must be 0 or a positive amount)
  request_timeout_secs: null     # Seconds to wait for another session's answer on `/message`, `/knock`, `/list`, `/access` and `/status`; raises each
                                 # request's built-in deadline (15 s; 30 s for `/status`) and never lowers one, so a value under 15 is refused; `/fetch` keeps
                                 # its own 120 s and the `mesh__peers` status sweep its 5 s (default: null = each request's built-in deadline; 15 to 31536000)
  link_timeout_secs: null        # Seconds to wait for the link to open and identify before one of the same five requests; raises the built-in 10 s and never
                                 # lowers it, so a value under 10 is refused (default: null = 10; 10 to 31536000)
  propagation_sync_interval_secs: 300 # Seconds between automatic fetches of the messages a mailbox server holds for this session; the first fetch runs once a
                                      # mailbox server is heard after this session joins (default: 300; 0 = fetch only on `.mesh messaging sync`; at most
                                      # 31536000); off while `announce` is false
  propagation_nodes: []          # Addresses (32 hex characters each) of mailbox servers to look for on the mesh at join, and again every 30 s while one
                                 # is not filed, rather than waiting up to an hour for the server to advertise itself again: a team relay that is also a
                                 # mailbox server, or a first run before the server's hourly advertisement; listed servers are never evicted and do not
                                 # count against the 32 others kept, and while one is filed held mail is posted to and fetched from listed servers only,
                                 # each synced once per interval (default: [] = none)
  fetch:                         # File sharing between trusted sessions; see the mesh.fetch keys below
    inline_max_bytes: 65536      # Largest file another session may attach inline to a message; larger files are dropped by the receiver (default: 65536;
                                 # must be 1 to 98304, the per-message total)
    max_bytes: 4194304           # Largest file this session serves to another session that fetches it; a larger one is refused (default: 4194304; must be
                                 # 1 to 4194304, 4 MiB)
    inbox_dir: null              # Absolute directory where files other sessions send inline, and files this session fetches, are staged, under
                                 # <inbox_dir>/<instance id>; keep it outside any workspace you share, or other sessions could fetch each other's staged files
                                 # (default: null = <cache dir>/mesh/inbox/<instance id>)
  envoy_memory:                  # What the envoy remembers of a trusted session's thread between messages; on by default, so a follow-up in the same thread
                                 # is answered with the earlier turns (the inbox files every message and reply either way)
    enabled: true                # Keep the other session's turns and the envoy's answers per (sending user, sending session address, thread) so a follow-up in
                                 # the same thread is answered in context; kept under <cache dir>/mesh/envoy-sessions/<instance id>, owner-only; false carries
                                 # nothing the other session said into its next run (default: true)
    max_sessions: 256            # Most threads remembered across all users; the least recently used go first (default: 256; must be 1 or more)
    max_per_identity: 16         # Most threads remembered for one user; the least recently used go first (default: 16; must be 1 or more)
    max_turns: 40                # Most turns kept per thread; the oldest exchange goes first (default: 40; must be 1 or more)
    max_bytes: 65536             # Most bytes of turn text kept per thread; the oldest exchange goes first, and kept turns that do not fit the envoy model's
                                 # context are left out of the run, oldest first, and stay remembered (default: 65536; must be 1 or more)
    ttl_hours: 168               # Hours a thread is remembered after its last written exchange (default: 168; must be 1 or more)
    prune_unused_after_days: null # Days an instance's whole store may go unused (its envoy neither loading nor saving a thread) before any session that
                                  # joins the mesh deletes it, swept at join and daily even with enabled: false; null keeps only each session's own pruning
                                  # (default: null; must be 1 or more)
```

## Keys

| Key                          | Type                     | Default          | Meaning                                                                                                        | Checked                     |
|------------------------------|--------------------------|------------------|----------------------------------------------------------------------------------------------------------------|-----------------------------|
| `enabled`                    | bool                     | `false`          | Joins the mesh when the REPL starts with a session or when you enter one (the `.mesh on --yes` path); validates the block at load and arms the function-calling guard | -                   |
| `announce`                   | bool                     | `true`           | Let other sessions see this one online. `false` = see other sessions without being seen, and no automatic mailbox fetch | -                    |
| `display_name`               | string or null           | `null`           | Plaintext name that every session that sees yours online can read, and that the status card carries. At most 64 bytes, no control or invisible characters | at `.mesh on` |
| `about`                      | string or null           | `null`           | One human-written line on what your envoy can help with; carried on the status card to trusted sessions only, never shown to anyone else | <= 200 characters when enabled |
| `share_session_name`         | bool                     | `true`           | Carry this session's name on the status card to trusted sessions only; never in a request to be trusted or a message, never logged. Coyote shares the session name by default; the SCOPE spec's default is off. See [share_session_name and person_name](#share_session_name-and-person_name) | - |
| `person_name`                | string or null           | `null`           | The name you prefer to be called, carried on the status card to trusted sessions only; `null` = no name is sent (`display_name` is never used in its place) | <= 64 characters when enabled |
| `rnsd.instance`              | string or null           | `null`           | The name of the mesh service on this machine that Coyote connects to, its only way onto the mesh; `null` = `default`. With `rnsd.port` unset, Coyote dials the abstract socket `@rns/<instance>` on Linux and Android | non-blank when enabled |
| `rnsd.port`                  | port or null             | `null`           | The local TCP port the mesh service listens on. Set, Coyote dials TCP `127.0.0.1:<port>` on every platform; `null` = the abstract socket on Linux and Android, `127.0.0.1:37428` elsewhere | 1 to 65535 when enabled |
| `brief`                      | `auto`, `manual`, `off`  | `auto`           | What the envoy serves; see [The brief](Mesh#the-brief)                                                         | at parse                    |
| `digest_prompt`              | string or null           | `null`           | Prompt for the session digest; null or blank uses the built-in prompt                                          | -                           |
| `brief_model`                | string or null           | `null`           | Model for the digest; null = the session's current model                                                       | -                           |
| `envoy_model`                | string or null           | `null`           | Model the envoy answers with; null = the configured model. Never follows `.model`                              | -                           |
| `envoy_escalation_timeout`   | seconds                  | `0`              | How long the envoy holds another session's question for your `.mesh envoy answer` before handing off; cut to the 120 s run ceiling | -             |
| `knock_retention_hours`      | hours                    | `24`             | How long unanswered requests to be trusted are kept                                                            | >= 1 when enabled           |
| `collision_protection`       | bool                     | `false`          | Refuse a user you trust in every session when it claims a session recorded under another user's key, or one seen under another user you trust the same way; `false` = serve it with a warning. See [collision_protection](#collision_protection) | - |
| `peer_max_concurrent`        | count                    | `1`              | Envoy runs one user can have queued or running at once; `0` = unlimited                                        | -                           |
| `peer_max_messages_per_hour` | count                    | `60`             | Messages accepted from one user per hour; `0` = unlimited                                                      | -                           |
| `peer_max_tokens_per_hour`   | count                    | `100000`         | Model tokens one user can cost per hour; `0` = unlimited                                                       | -                           |
| `peer_max_cost_usd_per_hour` | number                   | `0`              | USD one user can cost per hour; `0` = no ceiling                                                               | finite and >= 0 when enabled |
| `request_timeout_secs`       | seconds or null          | `null`           | How long to wait for another session's answer on `/message`, `/knock`, `/list`, `/access` and `/status`; raises a request's built-in deadline (15 s; 30 s for `/status`) and never lowers one; `null` = each request's own; `/fetch` and the `mesh__peers` status sweep keep theirs. See [Timers](#timers) | 15 to 31536000 when enabled |
| `link_timeout_secs`          | seconds or null          | `null`           | How long to wait for the connection to open and identify before a request of the same five kinds; raises the built-in 10 s and never lowers it; `null` = 10. See [Timers](#timers) | 10 to 31536000 when enabled |
| `propagation_sync_interval_secs` | seconds              | `300`            | Seconds between automatic fetches from a mailbox server; the first runs once a mailbox server is seen after the join; `0` = only on `.mesh messaging sync`; off while `announce` is false | <= 31536000 when enabled |
| `propagation_nodes`          | list of addresses        | `[]`             | Mailbox servers Coyote looks for when it joins, and every 30 s while one is not found, so none waits until it is next seen. See [propagation_nodes](#propagation_nodes) | 32 hex characters each when enabled |
| `fetch.inline_max_bytes`     | bytes                    | `65536`          | Largest file another session may attach inline to a message; larger files are dropped by the receiver          | 1 to 98304 when enabled     |
| `fetch.max_bytes`            | bytes                    | `4194304`        | Largest file this session serves to another that fetches it; a larger one is refused                           | 1 to 4194304 when enabled |
| `fetch.inbox_dir`            | absolute path or null    | `null`           | Where files other sessions send inline and files this session fetches are staged, under `<inbox_dir>/<instance id>`; `null` = `<cache dir>/mesh/inbox/<instance id>` | absolute when set and enabled |
| `envoy_memory.enabled`       | bool                     | `true`           | Remember a trusted session's thread between messages: its turns and what your session sent back, per (proved sending user, sending session, thread), owner-only under `<cache dir>/mesh/envoy-sessions/<instance id>`; `false` carries nothing another session says into its next run. See [envoy_memory](#envoy_memory) | - |
| `envoy_memory.max_sessions`  | count                    | `256`            | Most threads remembered across all sessions; the least recently used go first                                  | >= 1 when enabled           |
| `envoy_memory.max_per_identity` | count                 | `16`             | Most threads remembered for one user; the least recently used go first                                         | >= 1 when enabled           |
| `envoy_memory.max_turns`     | count                    | `40`             | Most turns kept per thread; the oldest exchange goes first                                                     | >= 1 when enabled           |
| `envoy_memory.max_bytes`     | bytes                    | `65536`          | Most bytes of turn text kept per thread; the oldest exchange goes first. Kept turns that do not fit the envoy model's context are left out of the run, oldest first, and stay remembered | >= 1 when enabled |
| `envoy_memory.ttl_hours`     | hours                    | `168`            | Hours a thread is remembered after its last written exchange                                                   | >= 1 when enabled           |
| `envoy_memory.prune_unused_after_days` | days or null   | `null`           | Days an instance's whole store may go unused (its envoy neither loading nor saving a thread) before any session that joins the mesh deletes it, at join and once a day after, even with `enabled: false`; `null` keeps only each session's own pruning. See [envoy_memory](#envoy_memory) | >= 1 when set |

`.mesh config show` prints every key as a row of one `key` / `value` table, `about`, `rnsd.instance`, `rnsd.port`,
`fetch.inline_max_bytes`, `fetch.max_bytes`, `fetch.inbox_dir` and the seven `envoy_memory.*` keys included.
`digest_prompt` shows `default` or `custom` (the prompt itself is never printed), and a zero cost ceiling shows
`0 (off)`. A zero sync interval shows `0 (manual)`, and one that `announce: false` turns off shows
`300 (off: announce is false)`. With the mesh on, an `envoy memory` row follows: `off`, or how many conversations
with how many users this session's store holds.

Unknown keys inside `mesh:` are ignored, like unknown keys elsewhere in `config.yaml`.

## Validation

The block is checked only when `enabled` is true: at load, at `.mesh on`, when the session joins, and by
`.mesh setup` before it writes:

| Condition                                | Error                                                                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `function_calling_support: false`        | see [Function calling](#function-calling)                                                                                   |
| `rnsd.port: 0`                           | `mesh.rnsd.port 0 is out of range; use 1-65535`                                                                             |
| a blank `rnsd.instance`                  | `mesh.rnsd.instance is blank; name the mesh service instance or leave it unset for the default`                             |
| `knock_retention_hours: 0`               | `mesh.knock_retention_hours is 0, which is out of range; use 1 or more`                                                     |
| a negative or non-finite cost ceiling    | `mesh.peer_max_cost_usd_per_hour is <value>, which is out of range; use 0 (no ceiling) or a positive amount`                |
| `request_timeout_secs` under 15 or over 31536000 | `mesh.request_timeout_secs is <value>, which is out of range; use 15 (the shortest built-in deadline, which this key raises but never lowers) to 31536000 (one year), or null to keep each path's built-in deadline` |
| `link_timeout_secs` under 10 or over 31536000 | `mesh.link_timeout_secs is <value>, which is out of range; use 10 (the shortest built-in deadline, which this key raises but never lowers) to 31536000 (one year), or null to keep each path's built-in deadline` |
| a sync interval over one year            | `mesh.propagation_sync_interval_secs is <value>, which is out of range; use 0 (manual) or up to 31536000 (one year)`         |
| a `propagation_nodes` entry that is not 32 hex characters | `mesh.propagation_nodes[<i>] is '<value>', which is not a mailbox server address; use the 32 hex characters of the server's full address, as .mesh config show lists them` |
| `about` over 200 characters              | `mesh.about is <n> characters, which is over the cap; use 200 or fewer`                                                     |
| `person_name` over 64 characters         | `mesh.person_name is <n> characters, which is over the cap; use 64 or fewer`                                                |
| `fetch.inline_max_bytes` out of range    | `mesh.fetch.inline_max_bytes is <value>, which is out of range; use 1 to 98304`                                             |
| `fetch.max_bytes` out of range           | `mesh.fetch.max_bytes is <value>, which is out of range; use 1 to 4194304`                                                  |
| a relative `fetch.inbox_dir`             | `mesh.fetch.inbox_dir is '<value>', which is not absolute; use an absolute path`                                            |
| `envoy_memory.max_sessions: 0`           | `mesh.envoy_memory.max_sessions is 0, which is out of range; use 1 or more`                                                 |
| `envoy_memory.max_per_identity: 0`       | `mesh.envoy_memory.max_per_identity is 0, which is out of range; use 1 or more`                                             |
| `envoy_memory.max_turns: 0`              | `mesh.envoy_memory.max_turns is 0, which is out of range; use 1 or more`                                                    |
| `envoy_memory.max_bytes: 0`              | `mesh.envoy_memory.max_bytes is 0, which is out of range; use 1 or more`                                                    |
| `envoy_memory.ttl_hours: 0`              | `mesh.envoy_memory.ttl_hours is 0, which is out of range; use 1 or more`                                                    |
| `envoy_memory.prune_unused_after_days: 0` | `mesh.envoy_memory.prune_unused_after_days is 0, which is out of range; use 1 or more, or null to keep only each session's own pruning` |

`display_name` is checked when the session joins:
`mesh.display_name is N bytes, which is over the 64-byte limit for the name other sessions see; shorten it in config.yaml` and
`mesh.display_name contains a control or invisible formatting character (U+XXXX); remove it in config.yaml so other users can read the name`.

## `enabled`

`enabled: true` does three things: the whole block is validated when the config loads, the function-calling guard
below is armed, and the REPL joins the mesh whenever it has a session, in any context: before its first prompt when
started with `--session`, and when you enter one later with `.session <name>` or `.agent <name> <session>` (an
agent's default session included). The join is the `.mesh on --yes` path without the preview: it asks nothing and
prints one line, `Joined the mesh as you / <session> (<dest8>); .mesh help shows the commands and what they mean.`,
plus any warning on stderr (a working directory that is your home or a filesystem root, an interface that did not
come up). A precondition that `.mesh on` would refuse (no session, for
example) is printed as the same error and the mesh stays off; the REPL goes on. Only the REPL joins: `coyote --macro`
and a prompt given on the command line never join the mesh, so nothing outlives the command. The mesh needs a session:
started without `--session` the REPL prints `Mesh needs a session: ...` and joins as soon as `.session <name>` or
`.agent <name> <session>` has run. A macro run from the prompt whose steps enter a session joins once the macro is
done. The [full-screen UI](TUI) joins the same way, but without a session it keeps its start screen and says nothing
at start; after the reply to your first line it shows one dim note instead: `The mesh starts with a session; start or
resume one with .session to join. (mesh.enabled is on in your config.)` A typed `.mesh off` holds for the rest of
the run (its notice says so) and the sessions entered after it stay
off until `.mesh on`. `.exit session` leaves the mesh, and so does `.exit agent` while the agent holds a session,
since the address it joined with belongs to the session being exited, without taking that decision: the next session
joins again.

`.mesh on` sets `enabled` for the session only and never writes it back to `config.yaml`. With `enabled: false`,
`.mesh on` still works: it validates the block as if `enabled` were true and joins for the session.

## `propagation_sync_interval_secs`

How often your session fetches what a [mailbox server](Mesh-Glossary#machines-and-networks) holds for it; see
[`.mesh messaging sync`](Mesh-Commands#mesh-messaging-sync) for what each fetch prints. Other mesh chat programs
fetch every few hours; a REPL that other sessions are talking to waits 5 minutes. `0` turns the automatic fetch off,
including the one at join; `.mesh messaging sync` still works. Each automatic fetch tells the nearest mailbox server
who this session is, so a session with `announce: false`, which is meant to stay unseen, never fetches on its own:
only `.mesh messaging sync`, which is you asking, does. The `.mesh on` preview says which of the three applies.

Every session on one config dir is one user, and a mailbox server keeps one mailbox for that user, so the
session whose sync runs first takes what the node holds, except a reply to another session's question or thread,
which it leaves on the node for that session (see [Mesh](Mesh)). With this set to `0`, a session's held replies
therefore reach it only when it runs `.mesh messaging sync`, however often your other sessions sync.

## `propagation_nodes`

A mailbox server tells the mesh it is there about once an hour, so a first run, or one that has not seen the server
within the last day, can wait that long before it can leave or fetch mail. `.mesh setup` adds one for you.
Listing the server's address here (32 hex characters, either case) skips that wait: at join, and again every 30 s
while a listed server is not found (leaving or fetching mail asks too, no more often), your session asks the mesh
for each listed server it does not know yet, in the background, so nothing waits on it; finding strangers' servers
does not stop it. The answer counts as seeing the server, and the fetch at join then runs. Use it for a mailbox
server your team uses, or for a first run before the server is next seen. A listed address that answers as something
other than a mailbox server, or does not answer, is logged once per run and not kept.

Your session keeps a table of the mailbox servers it knows, its nodes. A listed node is also pinned: it is never
evicted from the table and does not count against the 32 other nodes it keeps (a listed node never takes a seen
node's place), and while any listed node is filed the node posts to and fetches from listed nodes only: the nearest
for leaving mail, and each in turn for the automatic fetch, which then runs every `propagation_sync_interval_secs`
divided by their number so each is asked once per interval; `.mesh messaging sync` asks each of them. Nodes heard
but not listed are used only when no listed node is filed, so on a public network held mail never goes to a
stranger's server that your other machines do not fetch from. `.mesh config show` marks a listed server
`configured` beside its hops and age, for
example `(configured, 2 hop(s), 3m ago)`, and lists one not found yet as
`(configured, not resolved yet; asking again every 30 s)`. See [Mailbox servers](Mesh-Deployment#propagation-nodes).

## `collision_protection`

What happens when a user you trusted with `.mesh access trust user` is seen with, or claims, a session whose
record is bound to another user's key, or that the list of sessions your session has seen holds under another key
you trusted the same way; see [Key changes](Mesh-Trust-Model#key-changes). A colliding record is marked either way;
when the collision is found only in that list nothing is marked in either mode. With `false`, the default, the new key is served and you get a
`warning:` line. With `true` the collision is judged before the user grant, so the new key is refused and you
get an `error:` line until you run `.mesh access trust session <new destination>`; only in this mode, and only for a user
grant, does the verdict consult that list. A refusal found there is
remembered for as long as your session stays on the mesh from the refusal itself, whether or not its `error:` line reached you, so
the old key's row ageing out of the list does not lift it. The memory names the key first heard holding the session,
which it never refuses, whichever key presents first, and refuses the other key only while the key first heard stays
trusted for every session: `.mesh access trust session <new destination>` admits the new key and clears the memory,
`.mesh access block` of either key clears it too (`.mesh access block user <key>`), and `.mesh access revoke user <old key>` admits the new key for as long
as the old one's trust stays taken back. The memory is in-process only (`peers.json` survives a restart, the memory does
not), so after a restart the refusal stands only while the old key's row is still in the list.
A session you trusted on its own is served in either mode, and a key with no grant of its own is refused
in either mode. It decides what your session serves; what it sends, and the trust column of `.mesh people list`, is
unchanged. The setting is read at `.mesh on` and shown by `.mesh config show`.

## `fetch`

The three `fetch.*` keys bound file sharing; the share set, grants and the verbs are on
[Mesh File Sharing](Mesh-File-Sharing).

`max_bytes` is the limit a request is held to. A larger file is refused as `too_large` with that limit, and a
check before `.mesh files grant` says `it is <size> and you serve at most <limit> bytes`. A file over about 1 MiB
travels in several parts; nothing under `max_bytes` caps it.

`inline_max_bytes` is the other direction: the largest file another session may attach inline to a message your
session receives. The per-message inline total is 98304 bytes, which is why the key cannot exceed it. That total,
like every message cap (4096 bytes of `fields` or of a `data` part, 106496 bytes for the whole parts list), is
measured on the bytes as received. The inline total counts file content only, so a single file of the full 98304
bytes fits it; the few bytes that frame each inline file count toward the 106496-byte cap instead. A sender that
pads its message spends those bytes against the cap, over a direct connection and through a mailbox server alike.

`inbox_dir` moves the staging inbox. Files other sessions send inline and files your session fetches land under
`<inbox_dir>/<instance id>/<sender's full session address, lowercase>/<path>`; nothing is ever served from the inbox,
but keep it outside any workspace you share all the same, and outside any tree you would rather not have other sessions'
files appear in. Nothing sweeps it: staged files stay until `.mesh messaging inbox --purge-files` or you remove them.

## `envoy_memory`

The seven `envoy_memory.*` keys govern what the envoy remembers of a trusted session's thread between messages; what is
stored, and what never is, is on [Mesh](Mesh#conversation-memory).

`enabled` is on by default: the envoy keeps a trusted session's turns and what your session sent back per (proved
sending user, sending session, thread), and a follow-up in the same thread is answered with them in context. With
`enabled: false` the envoy starts every run with no memory of the other session, nothing is created under
`<cache dir>/mesh/envoy-sessions/`, and the inbox still files every message and reply. A Coyote sender continues a thread only from the session that sent or
received it, so a different session of the same identity starts a new conversation. The receiving node holds to the
same line: another instance of the identity naming the same thread is answered as a new conversation.

The five bounds are each `1` or more, enforced when a record is written and swept when the session joins and
periodically while it runs:
`max_sessions` caps the threads remembered across all users and `max_per_identity` the threads of one user, the
least recently used going first in each; `max_turns` and `max_bytes` cap one thread, the oldest exchange going first,
cut at the next turn the other session spoke so an answer is never kept without what it answered; `ttl_hours` counts from the
thread's last write. Size `max_bytes` to the envoy model's context window: remembered turns that do not fit it are
left out of the run, oldest first, and stay remembered, so a record larger than the window is never read in full.

The store is per instance: a fork (`.mesh on --fresh`, or a new key) binds its own `<instance id>` directory and
remembers its own threads, and the `envoy memory` row of `.mesh config show` and `.mesh status` counts the running
instance's store alone; `.mesh envoy memory forget all --dry-run` shows the total across every instance store.
`.mesh envoy memory forget <user|all> [thread]` wipes conversations at will, and
`.mesh access block user` and `.mesh access forget user` sweep the user's threads from every instance store under the cache
directory, whether or not the memory is on; see [Mesh Commands](Mesh-Commands#mesh-envoy-memory-forget).

Each running session prunes only its own instance's store, so the store of a session that never runs again stays
on disk. `prune_unused_after_days: N` (`1` or more; default `null`, which keeps only that per-session pruning) has
every session that joins the mesh sweep every instance store under `<cache dir>/mesh/envoy-sessions/`, at join and
once a day while it runs, and delete a whole store whose envoy has neither loaded nor saved a thread for more than
`N` days. What counts is when the store was last used, not how old it or its threads are: each store keeps a
last-used stamp, set on every save and on a load (at most hourly), and a store found without one is stamped at the
sweep rather than deleted. The sweep runs even with `enabled: false`, never touches the running session's store or
one whose session is still running, and leaves a store whose index cannot be read where it is, with a warning.

## Function calling

The mesh sends and receives messages through tools, so it needs function calling on both sides. A config with
`enabled: true` and `function_calling_support: false` is refused at load:

```text
mesh.enabled is true but function_calling_support is false: the mesh sends and receives messages through tools, so it needs function calling. Set function_calling_support: true in config.yaml, or run .set function_calling_support true in the REPL. Function calling can only be enabled when at least one tool is installed, so install tools first if you have none.
```

`.set function_calling_support false` is refused while the session is on the mesh and while `mesh.enabled` is true in memory;
the messages are on [Mesh Commands](Mesh-Commands#where-mesh-is-refused).

## The peer-spend budget

The four `peer_max_*` keys bound what one sending user can make your session accept and spend. Windows are fixed
one-hour periods per user, kept in memory only, so a restart opens a fresh window; 256 users are tracked.
Any one of the four at `0` is unlimited for that budget alone; the others still apply. The message, run and token
budgets default to bounded values; the cost ceiling defaults off (spend stays bounded through the token ceiling).
Only your own config lifts a bounded one: another session cannot ask for more.

Enforcement happens at two points:

1. **Message admission**: `peer_max_messages_per_hour`. A reply to a question you asked bypasses it.
2. **Envoy run reservation**: `peer_max_concurrent` first, then the token ceiling, then the cost ceiling. Usage is
   charged after the run, so runs in flight can overshoot a ceiling by at most `peer_max_concurrent` runs before the
   next is refused.

What the two points do with a refused message differs:

- **Message admission** (`rate_limited`). Over a direct connection the message is not filed anywhere and the sender's request
  is answered with the throttled refusal code, so it reads `<d8> refused it: it is already answering a message from
  you (one at a time per user). Try again in a minute.`, `<d8>` being your short address,
  and can retry. A message that arrived through a mailbox server is filed in your inbox without an envoy run, and the
  sender gets one typed refusal reply per user per reason per hour.
- **Envoy run reservation** (`peer_concurrency`, `token_ceiling`, `cost_ceiling`, and the envoy's own `envoy_busy`
  and `envoy_stopping`). The message is always filed in your inbox for you to read, and the sender always gets a
  reply for the reasons above.

Held messages are the exception for `peer_concurrency`. When a fetch from a mailbox server brings several messages from
one sender, or a held message arrives while that sender already has `peer_max_concurrent` runs going, it waits for
the sender's run in flight to end and then gets its own envoy run, in the order the messages were fetched; the other
budgets still apply when its turn comes. At most 8 messages wait across all senders, counting held messages and the
jobs in the envoy's queue together (the run in progress is not one of them). Past that, the next held message is filed
in your inbox as `peer_concurrency` with the once-an-hour reply, and any other message for the envoy is refused as it
is when the envoy is busy. A held message whose turn comes already has its place, so it is never refused for room.
Stopping the envoy, `.mesh off` and forking the session file the waiting ones in your inbox, since the
mailbox server has already handed them over. A message sent over a direct connection never waits: its sender is waiting
for the answer and is refused as above.

Either way the REPL shows one folded line per user per reason per hour. A typed refusal travels as
`fields: {"refusal": "<reason>", "retry_after_secs": N}`; capacity refusals say to retry in 120 s.

| Reason             | What the sender reads                                                                                    |
|--------------------|----------------------------------------------------------------------------------------------------------|
| `rate_limited`     | This session has taken as many messages from you as it accepts in an hour; try again when the hour is up.  |
| `envoy_busy`       | This session's envoy is busy; try again in a couple of minutes.                                          |
| `envoy_stopping`   | No answer: this session is shutting down.                                                                |
| `peer_concurrency` | This session is not taking another message from you until the current one finishes.                     |
| `token_ceiling`    | This session has spent as many model tokens on you as it allows in an hour; try again when the hour is up. |
| `cost_ceiling`     | This session has spent as much on you as it allows in an hour; try again when the hour is up.           |

The cost ceiling is enforced only when the envoy model's prices are known.

## Timers

Every request to another session has a built-in deadline for the answer and another for the connection to open and
identify first:
15 s / 10 s on `/message`, `/knock`, `/list` and `/access`, 30 s / 10 s on `/status`, 120 s / 10 s on `/fetch`.
`request_timeout_secs` and `link_timeout_secs` raise those deadlines on the first five, for a slow radio
connection or a session whose envoy takes its time; neither ever lowers one, so a value under the shortest built-in
deadline (15 for the request, 10 for the link) is refused at load, as is one over one year (31536000), the same
cap as `propagation_sync_interval_secs`. `/fetch` and the status sweep behind `mesh__peers` with
`with_status: true` (5 s / 5 s) keep their own deadlines whatever the two keys say. `.mesh config show` shows both keys,
`null` while unset. Before any of those deadlines runs, a request to a trusted session that is not reachable yet
(one known only from the saved list, after a restart) waits up to 5 s for the network to answer a path
request; that wait is fixed, and the status sweep skips it, reporting such a session unreachable at once instead of
waiting for each. A listing (`.mesh people list`, `mesh__peers`) reads the path table of this
host's rnsd once and waits on nothing; a session the mesh service knows no way to is reported unreachable at once,
and when rnsd cannot be read, the paths this session holds itself are used.

## `display_name`

When `display_name` is set, your session tells it to everyone who can see it online, including through a public
relay. Leave it `null` where that matters. The status card carries the name to trusted sessions either way, because
it reaches trusted sessions and nobody else.

## `share_session_name` and `person_name`

The status card may carry two names: `session`, the name of the session serving it, and `person_name`, the name you
prefer to be called. Coyote shares the session name by default; the SCOPE spec's default is off, since a session name
is often a project or customer codename. Set `share_session_name: false` where that matters. `person_name` is sent only
when you configure it; nothing else, `display_name` included, is ever sent in its place.

Both names go only to trusted sessions, on the status card (which is served to trusted sessions alone); they are never put
in what your session tells everyone, in a request to be trusted or in a message, never logged, and never used to
address or decide anything: the user ID and session address do that. Each is cleaned and cut to 64 characters on both sides. The session name is
captured into the snapshot the card is built from, like every other served datum; before the first snapshot the card
reads both from configuration.

The card of a session you trust (both its user and its session proven) is remembered in `trust.yaml`'s `people:`
section: its `person_name` as that user's advertised name and its `session` as that session's advertised name, a later
card replacing an earlier one. A name you set with `.mesh people name` always wins over an advertised one. Shown to a
model, an advertised name is text the other session chose and arrives fenced. A label you set with `.mesh session name`
on one of your own sessions goes on that session's card as its `session` in place of the name it runs under, while
`share_session_name` is on.

Your session also fetches a trusted session's card in the background: once after you trust it, once when it is first
seen in a run, and at most once per session every 10 minutes. The fetch after you run `.mesh access trust session`
or `.mesh access trust user` goes out whether or not that session has served you anything, and so does the fetch
after a session you trust asks you for your card or sends you a message, and the fetch when a session you trust is
seen again after it read `left` or `no route`, or is seen for the first
time in this run while the saved list held it from before, as after either session restarts; every other background
fetch asks only a session that served you a card or a message in this run or the previous one. At most four status requests run at a
time, `mesh__peers` listings included.
A background fetch that never reached the session (its connection never came up, as when the session was away) does not
count against the 10 minutes, and a session seen online while that fetch was out is asked again at once.
After the other session refuses one (one that does not trust you yet files that request as a request to be trusted, as
it would any other), the background fetch stops for that session until the trust on either side changes (you trust it
again, or it asks you for your card or sends you a message) or you run `.mesh people status` for it. The stop lasts
across restarts: each running session keeps its stops in an owner-only `card-refusals-<instance_id>.json` in the mesh cache dir,
and `.mesh on` refuses to start over that file when it cannot be read, as it does over `grants-<instance_id>.jsonl`.
A session that did not answer in time is stopped the same way, since that is often how a session that does not trust
you yet looks. When a session you trust asks
you for your card or sends you a message, the stop is lifted and its card fetched once, right away (at most once
every 10 minutes), so when you trust a session before it trusts you, its name shows within seconds of it trusting you
back and reaching you. Forgetting a user with `.mesh access forget user` resets the 10-minute interval and the stop for
every session of that user, so trusting it again fetches the card at once.
Background fetches never send a request to be trusted of their own, never ask the network for a path, and say nothing
above the debug log.

## Changes to the mesh service's own config

Coyote can also change the config file of `rnsd`, the program that is the mesh service, so you do not have to edit
it by hand. No command uses this yet: .mesh network find, which is coming and will find public relays for you, will
be the first. This section says what Coyote changes in that file, the backup it keeps, and when it refuses.

### Which file

Coyote changes the file the mesh service reads by default: `/etc/reticulum/config` when it exists, else
`~/.config/reticulum/config` when that exists, else `~/.reticulum/config`. A mesh service started with
`--config <dir>` reads another file, which Coyote does not see. Before it changes anything, Coyote checks that the
file sets up the same mesh service that `mesh.rnsd` points Coyote at.

### What Coyote changes

Only two kinds of thing. Every other line of the file, comments included, stays exactly as it was.

- **Blocks Coyote added under `[interfaces]`.** Each one has a marker comment above it and a name that starts with
  `Coyote: `:

  ```text
  # Added by Coyote (managed entry)
  [[Coyote: <name>]]
    <setting> = <value>
  ```

  A new block goes after the last block under `[interfaces]`, indented like it. Coyote removes a block only when it
  has both the marker and the `Coyote: ` name, and it never changes a block you wrote.
- **Two keys in `[reticulum]`.** `discover_interfaces` (`Yes` or `No`) turns finding public relays on or off, and
  `autoconnect_discovered_interfaces` (a number) says how many of the relays found to connect to. A key that is
  already there has its value changed in place; a missing one gets a new line.

Before it writes, Coyote reads the changed text back. If it does not read back as intended, nothing is written:
`Coyote's change to your mesh service config at <path> did not read back as written; nothing was written`. A change
that leaves the text as it was writes nothing at all.

### The backup, `config.bak`

Before each change, Coyote saves the file as it was in `config.bak`, next to it. When `config` is a symlink, Coyote
writes to the file it points to and puts `config.bak` next to that file. The backup holds only the text from before
the last change; the next change replaces it. It is readable by you alone (mode 0600), whatever the mode of the
file itself. The changed file keeps its mode, but not its group, ACLs or extended attributes. To undo a change, copy
`config.bak` back over `config` and restart the mesh service.

### When Coyote does not write

- **The file is not yours to change.** It belongs to another user, it is read-only, or you cannot create files in
  its directory. Coyote writes nothing and gives you the lines to add, remove or set by hand instead, with the
  reason: `<path> belongs to another user`, `<path> is read-only` or `you cannot change files in <dir>`.
- **The file changed while Coyote was editing it:**
  `Your mesh service config at <path> changed after Coyote read it; nothing was written, try again`.
- **The backup is a symlink.** Coyote does not write a backup through a symlink:
  `Your mesh service config backup at <path> is a symlink; Coyote does not write through it. Replace it with a regular file or delete it, then try again`.
- **The file does not set up the mesh service Coyote uses**, because `share_instance` is off or the mesh service
  listens somewhere other than `mesh.rnsd` says. The message names both places and asks you to make them match.
- **The file cannot be read safely**: it is missing, not a regular file, or not UTF-8 text, or it names a section,
  block or setting twice, or gives a `[reticulum]` setting several values separated by commas. Each message names the file, and
  one about a line ends `(line <n>); fix it by hand and try again`. A missing file asks you to start the mesh
  service once so it writes one.

## Directories

| Variable            | Holds                                                                      |
|---------------------|----------------------------------------------------------------------------|
| `COYOTE_CONFIG_DIR` | `mesh/identity.key`, `mesh/identity.key.lock`, `mesh/identity.predecessors.jsonl`, `mesh/trust.yaml`, `mesh/trust.yaml.lock`, `mesh/shares.yaml` (the global share rules), `mesh/shares.yaml.lock` |
| `COYOTE_CACHE_DIR`  | `mesh/peers.json`, `mesh/knocks.jsonl`, the pending and inbound correlations, the instance locks, `mesh/propagation.json`, `mesh/grants-<instance_id>.jsonl` (one-off grants), `mesh/sent-threads-<instance_id>.json` (the threads each session may continue), `mesh/card-refusals-<instance_id>.json` (the sessions whose background card fetch is stopped), `mesh/inbox/<instance_id>/` (the staging inbox, unless `fetch.inbox_dir` moves it), `mesh/envoy-sessions/<instance id>/` (the envoy memory, owner-only; absent while `envoy_memory.enabled` is false) |

The workspace share rules are in neither: `<workspace root>/.coyote/mesh-shares.yaml`, where
`COYOTE_WORKSPACE_CONFIG_DIR` renames the `.coyote` part.

There is no `--config-dir` flag; the directories are chosen by these environment variables (or `XDG_CONFIG_HOME` /
`XDG_CACHE_HOME`). Two sessions on one machine need nothing split to run: with one config dir they are one user and
share the cache (each session merges `peers.json` when it saves, so a session seen by one is never erased by another's
save, and each session's record of who served it is kept for the sessions both have seen), each gets its own instance id and
session address, and all of them use the mesh service on that machine. `mesh/trust.yaml` is shared live: a trust, revoke or block made in
one REPL is seen by the other before its next decision, and two REPLs never overwrite each other's records; the write
is serialised through `mesh/trust.yaml.lock`. Two separate users on one machine, to try trust from both
sides, need both directories split, so that each user keeps its own trust, requests to be trusted and mailbox state; the
recipe is on [Mesh Deployment](Mesh-Deployment#two-sessions-on-one-host). See also
[Environment Variables](Environment-Variables#files-and-directory-related-variables).
