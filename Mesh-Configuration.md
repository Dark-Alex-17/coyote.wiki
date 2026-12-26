The `mesh:` block of `config.yaml` says how this Coyote joins and behaves on the [Coyote Mesh](Mesh). This page gives
you the block with every key commented, a table of the keys, the errors a bad value produces, and a closer look at the
keys whose behavior does not fit on one line. Every key has a default, so a `config.yaml` without a `mesh:` block is
the same as the block below with `enabled: false`. The wire format these keys drive is specified separately as SCOPE;
the full specification lives in the scope-protocol repository, https://github.com/Dark-Alex-17/scope-protocol. You do
not need it to set these keys.

A few Reticulum words come up in the block and the tables. An **announce** is the periodic "I am here" broadcast by
which nodes learn of each other. A **relay** is a node that forwards traffic between others. **rnsd** is the Reticulum
daemon, a small background program that owns the network interfaces so several programs on one machine can share them;
its **AutoInterface** finds other machines on the same local network by itself. **Loopback** is 127.0.0.1, the machine
itself. A **propagation node** holds a message for a recipient who is offline until they fetch it; that is what
"store-and-forward" means below. The **envoy** is the built-in agent that answers trusted peers for you.

```yaml
mesh:
  enabled: false                 # Join the mesh whenever this REPL has a session: at start with --session, or when you enter one with .session (default: false);
                                 # .mesh off keeps it off for the rest of the run; one-shot runs (--macro, a prompt on the command line) never join. Nothing
                                 # leaves the machine while this is false
  announce: true                 # Announce this node so peers can see it (default: true); false = outbound-only, see peers without being seen; also turns the
                                 # automatic propagation sync off (`.mesh messaging sync` still works)
  display_name: null             # Opt-in plaintext label carried in the announce (default: null = nothing but the protocol version is announced)
  about: null                    # One human-written line (up to 200 characters) on what this node's envoy can help with; carried on the status card to trusted
                                 # peers only, never in the announce (default: null = nothing)
  share_session_name: true       # Carry this session's name on the status card to trusted peers only; never in an announce, knock or message, never logged
                                 # (default: true in Coyote; the SCOPE spec's default is off, since a session name may be a project or customer codename)
  person_name: null              # The name you prefer to be called (up to 64 characters), carried on the status card to trusted peers only; never in an
                                 # announce, knock or message, never logged (default: null = no name is sent; display_name is never used in its place)
  rnsd:                          # The local rnsd shared instance the node joins, its only way onto the mesh. Run scripts/mesh-relay.sh once per host
                                 # to install and start rnsd; LAN, relays, LoRa/RNode, I2P, UDP and serial are all configured in rnsd itself
    instance: null               # The rnsd instance (default: null = `default`); on Linux and Android the node dials its abstract socket @rns/<instance>
    port: null                   # The shared instance's loopback TCP port (default: null = the abstract socket on Linux and Android, TCP 37428 elsewhere).
                                 # Set, the node dials TCP 127.0.0.1:<port> on every platform
                                 # Coyote reads the LAN host count (the `.mesh status` LAN row) from the local rnsd's interface stats (its config dir
                                 # found as rnsd finds it), and falls back to hosts heard when it cannot
  brief: auto                    # What the envoy serves to trusted peers (default: auto): auto = status card + session digest + user brief;
                                 # manual = card + user brief only, no model spend; off = card only
  digest_prompt: null            # Prompt used to build the shareable session digest. If null or blank, uses built-in default
  brief_model: null              # Model used to build the digest (e.g. 'openai:gpt-4o-mini') (default: null = the session's current model)
  envoy_model: null              # Model the envoy answers peers with (default: null = the configured model_id; the envoy never follows a `.model` switch)
                                 # Behaviour varies by model: a cautious one escalates more; if the default refuses or over-escalates, point this at
                                 # a cheaper model or one from another provider
  envoy_escalation_timeout: 0    # Seconds the envoy holds a peer's question open for the human before handing it off (default: 0 = hand off at once; the
                                 # question stays open for `.mesh envoy answer`; a hold longer than the 120 s run ceiling is cut to it)
  knock_retention_hours: 24      # How long unanswered knocks from known identities are kept (default: 24; 1 or more)
  collision_protection: false    # Whether an identity trusted for all destinations is refused when it announces or claims an instance id recorded under another
                                 # identity, or heard in the peer table under one trusted for all destinations (default: false = served, with a warning to you;
                                 # true = refused with an error until you trust its new destination with `.mesh access trust`; a destination you trusted explicitly is
                                 # served either way)
  peer_max_concurrent: 1         # Envoy runs one sending identity can have queued or running at once (default: 1; 0 = unlimited)
  peer_max_messages_per_hour: 60 # Messages accepted from one sending identity per hour, in fixed hourly windows kept in memory (default: 60; 0 = unlimited)
  peer_max_tokens_per_hour: 100000 # Model tokens one sending identity can cost per hour, counted after each envoy run (default: 100000; 0 = unlimited)
  peer_max_cost_usd_per_hour: 0  # USD one sending identity can cost per hour, enforced only when the envoy model's prices are known (default: 0 = no cost ceiling)
  request_timeout_secs: null     # Seconds to wait for a peer's answer on /message, /knock, /list, /access and /status; raises a path's built-in deadline (15 s; 30 s for /status) and never lowers one, so under 15 is refused; /fetch keeps its own 120 s and the mesh__peers status sweep its 5 s (default: null = each path's built-in deadline; 15 to 31536000)
  link_timeout_secs: null        # Seconds to wait for the link to open and identify before a request on the same five paths; raises the built-in 10 s and never lowers it, so under 10 is refused (default: null = 10; 10 to 31536000)
  propagation_sync_interval_secs: 300 # Seconds between automatic fetches of the messages a propagation node holds for this node; the first fetch runs once a
                                      # propagation node is heard after the node joins (default: 300; 0 = fetch only on `.mesh messaging sync`; at most 31536000); off
                                      # while `announce` is false
  propagation_nodes: []          # Destination hashes (32 hex characters each) of propagation nodes to ask the mesh for by path request at join, and again
                                 # every 30 s while one is not filed, rather than waiting for the node's next announce: a propagation node your team uses,
                                 # or a first run before that announce; listed nodes are never evicted and do not count against the 32 others kept, and
                                 # while one is filed held mail is posted to and fetched from listed nodes only, each synced once per interval (default:
                                 # [] = none)
  fetch:                         # File sharing between trusted peers
    inline_max_bytes: 65536      # Largest file a peer may attach inline to a message; larger files are dropped by the receiver (default: 65536; must be 1 to
                                 # 98304, the per-message total)
    max_bytes: 4194304           # Largest file this node serves to a peer that fetches it; a larger one is refused (default: 4194304; must be 1 to 4194304,
                                 # 4 MiB)
    inbox_dir: null              # Absolute directory where files peers send inline, and files this node fetches, are staged, under <inbox_dir>/<instance id>;
                                 # keep it outside any workspace you share, or peers could fetch each other's staged files
                                 # (default: null = <cache dir>/mesh/inbox/<instance id>)
  envoy_memory:                  # What the envoy remembers of a trusted peer's thread between messages; on by default, so a follow-up in the same thread
                                 # is answered with the earlier turns (the inbox files every message and reply either way)
    enabled: true                # Keep the peer's turns and the envoy's answers per (sender identity, sending destination, thread) so a follow-up in the same thread is answered
                                 # in context; kept under <cache dir>/mesh/envoy-sessions/<instance id>, owner-only; false carries nothing a peer said into its next run (default: true)
    max_sessions: 256            # Most threads remembered across all peers; the least recently used go first (default: 256; must be 1 or more)
    max_per_identity: 16         # Most threads remembered for one peer identity; the least recently used go first (default: 16; must be 1 or more)
    max_turns: 40                # Most turns kept per thread; the oldest exchange goes first (default: 40; must be 1 or more)
    max_bytes: 65536             # Most bytes of turn text kept per thread; the oldest exchange goes first, and kept turns that do not fit the envoy model's
                                 # context are left out of the run, oldest first, and stay remembered (default: 65536; must be 1 or more)
    ttl_hours: 168               # Hours a thread is remembered after its last written exchange (default: 168; must be 1 or more)
    prune_unused_after_days: null # Days an instance's whole store may go unused (its envoy neither loading nor saving a thread) before any session that
                                  # joins the mesh deletes it, swept at join and daily even with enabled: false; null keeps only each session's own pruning
                                  # (default: null; must be 1 or more)
  worker:                        # Worker mode: tasks this node runs for peers granted work, each naming one of the profiles below; read from the global
                                 # config only
    enabled: false               # Whether `--worker` may start; it refuses to while this is false (default: false)
    work_root: null              # Absolute directory where task sessions and artifacts live (default: null = <cache dir>/mesh/work)
    default_profile: null        # The profile a task that names none runs (default: null = a task naming no profile is refused)
    max_queued_per_identity: 4   # Tasks one requester identity may have queued or running (default: 4; 0 = unlimited)
    queue_max: 16                # Tasks queued or running across all requesters (default: 16; 0 = unlimited)
    max_tokens_per_day: 2000000  # Model tokens one requester identity may cost per day (default: 2000000; 0 = unlimited)
    max_cost_usd_per_day: 0.0    # USD one requester identity may cost per day (default: 0.0; 0 = unlimited)
    run_timeout_secs: 3600       # Seconds a task's run may take before it is stopped; a profile's own run_timeout_secs takes its place
                                 # (default: 3600; 0 = unlimited)
    artifact_retention_days: 7   # Days a finished task's artifacts stay fetchable (default: 7)
    session_ttl_days: 30         # Days a task session is kept after its last task (default: 30)
    profiles: []                 # The kinds of task a peer may name, at most 16, each name 1 to 32 characters and used once (default: [] = none);
                                 # uncomment and adapt the example below
      # - name: review           # What a task names to run this profile
      #   macro:                 # Lines run in order, at least one: a prompt, or one of the dot-commands .agent, .model, .role, .skill
      #     - .agent coder
      #     - Review the change in the work area and write review.md
      #   params:                # What a requester may pass, at most 8; names 1 to 32 characters, not prompt or work_dir
      #     focus:
      #       type: str          # str, uint or bool
      #       required: false    # Whether a task must pass it (default: false)
      #       values: [security, style] # The complete set accepted: 1 to 8 entries, each 1 to 32 characters
      #       max_chars: 16      # Longest value accepted; max_chars, values, pattern and path are for str params only
      #     file:
      #       type: str
      #       required: true
      #       path: true         # A path confined to the requester's work area
      #       pattern: '\.rs$'   # A regex the value must match
      #     depth: {type: uint}
      #   outputs: [review.md]   # Globs relative to the session dir naming the files returned as artifacts (default: [])
      #   run_timeout_secs: 1800 # Optional; takes the place of mesh.worker.run_timeout_secs for this profile
      #   sandbox: true          # Run the task in the sandbox (default: true). WARNING: sandbox: false runs it on the owner's host, as the
      #                          # owner's user, with no sandbox
      #   restartable: false     # Run again, rather than fail, a task a worker restart interrupted (default: false)
```

## Keys

| Key                          | Type                     | Default          | Meaning                                                                                                        | Checked                     |
|------------------------------|--------------------------|------------------|----------------------------------------------------------------------------------------------------------------|-----------------------------|
| `enabled`                    | bool                     | `false`          | Joins the mesh when the REPL starts with a session or when you enter one (the `.mesh on --yes` path); validates the block at load and arms the function-calling guard | -                   |
| `announce`                   | bool                     | `true`           | Announce this node. `false` = outbound-only: see peers without being seen, and no automatic propagation sync   | -                           |
| `display_name`               | string or null           | `null`           | Plaintext label in the announce and the status card. At most 64 bytes, no control or invisible characters      | at `.mesh on`               |
| `about`                      | string or null           | `null`           | One human-written line on what this node's envoy can help with; carried on the status card to trusted peers only, never in the announce | <= 200 characters when enabled |
| `share_session_name`         | bool                     | `true`           | Carry this session's name on the status card to trusted peers only; never in an announce, knock or message, never logged. Coyote shares the session name by default; the SCOPE spec's default is off. See [share_session_name and person_name](#share_session_name-and-person_name) | - |
| `person_name`                | string or null           | `null`           | The name you prefer to be called, carried on the status card to trusted peers only; `null` = no name is sent (`display_name` is never used in its place) | <= 64 characters when enabled |
| `rnsd.instance`              | string or null           | `null`           | The local rnsd shared instance the node joins, its only way onto the mesh; `null` = `default`. With `rnsd.port` unset, the node dials the abstract socket `@rns/<instance>` on Linux and Android | non-blank when enabled |
| `rnsd.port`                  | port or null             | `null`           | The shared instance's loopback TCP port. Set, the node dials TCP `127.0.0.1:<port>` on every platform; `null` = the abstract socket on Linux and Android, `127.0.0.1:37428` elsewhere | 1 to 65535 when enabled |
| `brief`                      | `auto`, `manual`, `off`  | `auto`           | What the envoy serves; see [The brief](Mesh#the-brief)                                                         | at parse                    |
| `digest_prompt`              | string or null           | `null`           | Prompt for the session digest; null or blank uses the built-in prompt                                          | -                           |
| `brief_model`                | string or null           | `null`           | Model for the digest; null = the session's current model                                                       | -                           |
| `envoy_model`                | string or null           | `null`           | Model the envoy answers with; null = the configured model. Never follows `.model`                              | -                           |
| `envoy_escalation_timeout`   | seconds                  | `0`              | How long the envoy holds a peer's question for your `.mesh envoy answer` before handing off; cut to the 120 s run ceiling | -                      |
| `knock_retention_hours`      | hours                    | `24`             | How long knocks are kept                                                                                       | >= 1 when enabled           |
| `collision_protection`       | bool                     | `false`          | Refuse an identity trusted for all destinations when it claims an instance recorded under another identity, or heard in the peer table under one trusted for all destinations; `false` = serve it with a warning. See [collision_protection](#collision_protection) | -                 |
| `peer_max_concurrent`        | count                    | `1`              | Envoy runs one identity can have queued or running at once; `0` = unlimited                                    | -                           |
| `peer_max_messages_per_hour` | count                    | `60`             | Messages accepted from one identity per hour; `0` = unlimited                                                  | -                           |
| `peer_max_tokens_per_hour`   | count                    | `100000`         | Model tokens one identity can cost per hour; `0` = unlimited                                                   | -                           |
| `peer_max_cost_usd_per_hour` | number                   | `0`              | USD one identity can cost per hour; `0` = no ceiling                                                           | finite and >= 0 when enabled |
| `request_timeout_secs`       | seconds or null          | `null`           | How long to wait for a peer's answer on `/message`, `/knock`, `/list`, `/access` and `/status`; raises a path's built-in deadline (15 s; 30 s for `/status`) and never lowers one; `null` = each path's own; `/fetch` and the `mesh__peers` status sweep keep theirs. See [Timers](#timers) | 15 to 31536000 when enabled |
| `link_timeout_secs`          | seconds or null          | `null`           | How long to wait for the link to open and identify before a request on the same five paths; raises the built-in 10 s and never lowers it; `null` = 10. See [Timers](#timers) | 10 to 31536000 when enabled |
| `propagation_sync_interval_secs` | seconds              | `300`            | Seconds between automatic fetches from a propagation node; the first runs once a node is heard after the join; `0` = only on `.mesh messaging sync`; off while `announce` is false | <= 31536000 when enabled |
| `propagation_nodes`          | list of hashes           | `[]`             | Propagation nodes asked for by path request at join, and every 30 s while one is not filed, so none waits for the node's next announce. See [propagation_nodes](#propagation_nodes) | 32 hex characters each when enabled |
| `fetch.inline_max_bytes`     | bytes                    | `65536`          | Largest file a peer may attach inline to a message; larger files are dropped by the receiver                   | 1 to 98304 when enabled     |
| `fetch.max_bytes`            | bytes                    | `4194304`        | Largest file this node serves to a peer that fetches it; a larger one is refused                                | 1 to 4194304 when enabled |
| `fetch.inbox_dir`            | absolute path or null    | `null`           | Where files peers send inline and files this node fetches are staged, under `<inbox_dir>/<instance id>`; `null` = `<cache dir>/mesh/inbox/<instance id>` | absolute when set and enabled |
| `envoy_memory.enabled`       | bool                     | `true`           | Remember a trusted peer's thread between messages: the peer's turns and what the node sent back, per (proved sender identity, sending destination, thread), owner-only under `<cache dir>/mesh/envoy-sessions/<instance id>`; `false` carries nothing a peer says into its next run. See [envoy_memory](#envoy_memory) | - |
| `envoy_memory.max_sessions`  | count                    | `256`            | Most threads remembered across all peers; the least recently used go first                                     | >= 1 when enabled           |
| `envoy_memory.max_per_identity` | count                 | `16`             | Most threads remembered for one peer identity; the least recently used go first                                | >= 1 when enabled           |
| `envoy_memory.max_turns`     | count                    | `40`             | Most turns kept per thread; the oldest exchange goes first                                                     | >= 1 when enabled           |
| `envoy_memory.max_bytes`     | bytes                    | `65536`          | Most bytes of turn text kept per thread; the oldest exchange goes first. Kept turns that do not fit the envoy model's context are left out of the run, oldest first, and stay remembered | >= 1 when enabled |
| `envoy_memory.ttl_hours`     | hours                    | `168`            | Hours a thread is remembered after its last written exchange                                                   | >= 1 when enabled           |
| `envoy_memory.prune_unused_after_days` | days or null   | `null`           | Days an instance's whole store may go unused (its envoy neither loading nor saving a thread) before any session that joins the mesh deletes it, at join and once a day after, even with `enabled: false`; `null` keeps only each session's own pruning. See [envoy_memory](#envoy_memory) | >= 1 when set |
| `worker.enabled`             | bool                     | `false`          | Whether `--worker` may start; it refuses to while this is `false`, naming the key. See [worker](#worker)       | -                           |
| `worker.work_root`           | path or null             | `null`           | Directory where work sessions and returned files live; give an absolute path. `null` = `<cache dir>/mesh/work`  | -                           |
| `worker.default_profile`     | string or null           | `null`           | The profile a task that names none runs; `null` = such a task is refused `no_profile`                          | -                           |
| `worker.max_queued_per_identity` | count                | `4`              | Tasks one requesting user may have queued or running at once; `0` = unlimited                                  | -                           |
| `worker.queue_max`           | count                    | `16`             | Tasks queued or running across every requesting user; `0` = unlimited                                          | -                           |
| `worker.max_tokens_per_day`  | count                    | `2000000`        | Model tokens one requesting user's tasks may use per 24 hours; `0` = unlimited                                 | -                           |
| `worker.max_cost_usd_per_day` | number                  | `0.0`            | USD one requesting user's tasks may cost per 24 hours; `0` = unlimited                                         | -                           |
| `worker.run_timeout_secs`    | seconds                  | `3600`           | Seconds a run may take before it is stopped; a profile's own `run_timeout_secs` takes its place; `0` = unlimited | -                         |
| `worker.artifact_retention_days` | days                 | `7`              | Days the files a finished task returned stay fetchable                                                         | -                           |
| `worker.session_ttl_days`    | days                     | `30`             | Days a work session is kept after its last task                                                                | -                           |
| `worker.profiles`            | list of profiles         | `[]`             | The profiles a task may name; see [Profile entries](#profile-entries)                                          | at most 16, names used once, when the worker starts |

`.mesh config show` prints every key as a row of one `key` / `value` table, `about`, `rnsd.instance`, `rnsd.port`, `fetch.inline_max_bytes`, `fetch.max_bytes`, `fetch.inbox_dir` and
the seven `envoy_memory.*` keys included; `digest_prompt` shows `default` or `custom` (the prompt body is never printed) and a zero cost ceiling shows
`0 (off)`; a zero sync interval shows `0 (manual)`, and one made inert by `announce: false` shows
`300 (off: announce is false)`. With the node on, an `envoy memory` row follows the node facts: `off`, or how many
conversations of how many identities this instance's store holds.

Unknown keys inside `mesh:` are ignored, like unknown keys elsewhere in `config.yaml`.

## Validation

The block is checked only when `enabled` is true: at load, at `.mesh on`, and at node start:

| Condition                                | Error                                                                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `function_calling_support: false`        | see [Function calling](#function-calling)                                                                                   |
| `rnsd.port: 0`                           | `mesh.rnsd.port 0 is out of range; use 1-65535`                                                                             |
| a blank `rnsd.instance`                  | `mesh.rnsd.instance is blank; name the rnsd instance or leave it unset for the default`                                     |
| `knock_retention_hours: 0`               | `mesh.knock_retention_hours is 0, which is out of range; use 1 or more`                                                     |
| a negative or non-finite cost ceiling    | `mesh.peer_max_cost_usd_per_hour is <value>, which is out of range; use 0 (no ceiling) or a positive amount`                |
| `request_timeout_secs` under 15 or over 31536000 | `mesh.request_timeout_secs is <value>, which is out of range; use 15 (the shortest built-in deadline, which this key raises but never lowers) to 31536000 (one year), or null to keep each path's built-in deadline` |
| `link_timeout_secs` under 10 or over 31536000 | `mesh.link_timeout_secs is <value>, which is out of range; use 10 (the shortest built-in deadline, which this key raises but never lowers) to 31536000 (one year), or null to keep each path's built-in deadline` |
| a sync interval over one year            | `mesh.propagation_sync_interval_secs is <value>, which is out of range; use 0 (manual) or up to 31536000 (one year)`         |
| a `propagation_nodes` entry that is not 32 hex characters | `mesh.propagation_nodes[<i>] is '<value>', which is not a propagation node hash; use the 32 hex characters of the node's destination hash, as .mesh config show lists them` |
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

`display_name` is checked when `.mesh on` encodes the announce:
`mesh.display_name is N bytes, which is over the 64-byte limit announces carry; shorten it in config.yaml` and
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
and a prompt given on the command line never start a node, so nothing outlives the command. The mesh needs a session:
started without `--session` the REPL prints `Mesh needs a session: ...` and joins as soon as `.session <name>` or
`.agent <name> <session>` has run. A macro run from the prompt whose steps enter a session joins once the macro is
done. The [full-screen UI](TUI) joins the same way, but without a session it keeps its start screen and says nothing
at start; after the reply to your first line it shows one dim note instead: `The mesh starts with a session; start or
resume one with .session to join. (mesh.enabled is on in your config.)` A typed `.mesh off` holds for the rest of
the run (its notice says so) and the sessions entered after it stay
off until `.mesh on`. `.exit session` leaves the mesh, and so does `.exit agent` while the agent holds a session,
since the node's instance id belongs to the session being exited, without taking that decision: the next session
joins again.

`.mesh on` sets `enabled` for the session only and never writes it back to `config.yaml`. With `enabled: false`,
`.mesh on` still works: it validates the block as if `enabled` were true and joins for the session.

## `propagation_sync_interval_secs`

How often the node fetches what a propagation node holds for it; see [`.mesh messaging sync`](Mesh-Commands#mesh-messaging-sync) for
what each sync prints. Sideband and NomadNet, the reference clients for LXMF (the messaging layer the mesh runs over),
sync every 12 and 6 hours; a REPL that is being talked to waits 5 minutes. `0` turns the automatic fetch off, including
the one at join; `.mesh messaging sync` still works. Each automatic fetch identifies this node to the nearest propagation node
heard (the node picks itself; you cannot pick one by hand yet), so a node with `announce: false`, which is meant to be
unseen, never fetches on its own: only `.mesh messaging sync`, which is you contacting a node, does. The `.mesh on` preview says
which of the three applies.

Every session on one config dir shares the identity, and the propagation node keeps one mailbox for it, so the
session whose sync runs first takes what the node holds, except a reply to another session's question or thread,
which it leaves on the node for that session (see [Mesh](Mesh)). With this set to `0`, a session's held replies
therefore reach it only when it runs `.mesh messaging sync`, however often your other sessions sync.

## `propagation_nodes`

A node hears a propagation node from its announce, which comes once per the node's `announce_interval` (an hour or
more), so a first run, or one that has not heard the node within the last day, can wait that long before it can post
or sync.
Listing the node's destination hash here (32 hex characters, either case) skips that wait: at join, and again every 30 s
while a listed node is not filed (a post or a sync asks too, no more often), the node sends a path request for each
listed hash it does not hold, in the background, so nothing waits on it; strangers' nodes being filed does not stop it. The path response carries the node's announce, which files it as if
it had been heard, and the join-time sync then runs. Use it for a propagation node your team uses, or for a first run
before the node's next announce. A listed hash that answers as something other than a propagation node, or
does not answer, is logged once per run and not filed. A listed node is also pinned: it is never evicted from the
table and does not count against the 32 other nodes it keeps (a listed node never takes a heard node's place), and
while any listed node is filed the node posts to and fetches from listed nodes only, the nearest
by hops for a post and each in turn for the automatic sync, which then runs every
`propagation_sync_interval_secs` divided by their number so each is asked once per interval; `.mesh messaging sync`
asks each of them. Nodes heard but not listed are used only when no listed node is filed, so on a public network held
mail never goes to a stranger's node that your other machines do not fetch from. `.mesh config show` marks a listed
node `configured` beside its hops and age,
for example `(configured, 2 hop(s), 3m ago)`, and lists one not filed yet as `(configured, not resolved yet; asking again every 30 s)`. See
[Propagation nodes](Mesh-Deployment#propagation-nodes).

## `collision_protection`

What happens when a user you trusted with `.mesh access trust user` announces or claims a session whose
record is bound to another user's key, or that the peer table holds under another key you trusted the same way;
see [Key changes](Mesh-Trust-Model#key-changes). A colliding record is marked either way; when the collision is found
only in the peer table nothing is marked in either mode. With `false`, the default, the new key is served and you get a
`warning:` line. With `true` the collision is judged before the user grant, so the new key is refused and you
get an `error:` line until you run `.mesh access trust session <new destination>`; only in this mode, and only for a user
grant, does the verdict consult the peer table. A refusal found there is
remembered for as long as your session stays on the mesh from the refusal itself, whether or not its `error:` line reached you, so
the old key's row ageing out of the table does not lift it. The memory names the key first heard holding the session,
which it never refuses, whichever key presents first, and refuses the other key only while the key first heard stays
trusted for every session: `.mesh access trust session <new destination>` admits the new key and clears the memory,
`.mesh access block` of either key clears it too (`.mesh access block user <key>`), and `.mesh access revoke user <old key>` admits the new key for as long
as the old one's trust stays taken back. The memory is in-process only (`peers.json` survives a restart, the memory does
not), so after a restart the refusal stands only while the old key's row is still in the table.
A session you trusted on its own is served in either mode, and a key with no grant of its own is refused
in either mode. It decides what your session serves; what it sends, and the trust column of `.mesh people list`, is
unchanged. The setting is read at `.mesh on` and shown by `.mesh config show`.

## `fetch`

The three `fetch.*` keys bound file sharing; the share set, grants and the verbs are on
[Mesh File Sharing](Mesh-File-Sharing).

`max_bytes` is the limit a request is held to. A larger file is refused as `too_large` with that limit, and a
pre-flight on `.mesh files grant` says `it is <size> and you serve at most <limit> bytes`. A file above one Resource
segment, about 1 MiB, travels as a split Resource; nothing under `max_bytes` caps it.

`inline_max_bytes` is the other direction: the largest file a peer may attach inline to a message this node receives.
The per-message inline total is 98304 bytes, which is why the key cannot exceed it. That total, like every message
cap (4096 bytes of `fields` or of a `data` part, 106496 bytes for the whole parts list), is measured on the msgpack
bytes as received. The inline total counts file content only, so a single file of the full 98304 bytes fits it; each
inline file's bin header counts toward the 106496-byte parts list cap instead. A sender that pads its encoding spends
those bytes against the cap, on the Link route and on store-and-forward alike.

`inbox_dir` moves the staging inbox. Files peers send inline and files this node fetches land under
`<inbox_dir>/<instance id>/<peer's full destination hash, lowercase>/<path>`; nothing is ever served from the inbox,
but keep it outside any workspace you share all the same, and outside any tree you would rather not have peer-written
files appear in. Nothing sweeps it: staged files stay until `.mesh messaging inbox --purge-files` or you remove them.

## `envoy_memory`

The seven `envoy_memory.*` keys govern what the envoy remembers of a trusted peer's thread between messages; what is
stored, and what never is, is on [Mesh](Mesh#conversation-memory).

`enabled` is on by default: the envoy keeps a trusted peer's turns and what the node sent back per (proved sender
identity, sending destination, thread), and a follow-up in the same thread is answered with them in context. With
`enabled: false` the envoy starts every run with no memory of the peer, nothing is created under
`<cache dir>/mesh/envoy-sessions/`, and the inbox still files every message and reply. A Coyote sender continues a thread only from the session that sent or
received it, so a different session of the same identity starts a new conversation. The receiving node holds to the
same line: another instance of the identity naming the same thread is answered as a new conversation.

The five bounds are each `1` or more, enforced when a record is written and swept when the node starts and
periodically while it runs:
`max_sessions` caps the threads remembered across all peers and `max_per_identity` the threads of one identity, the
least recently used going first in each; `max_turns` and `max_bytes` cap one thread, the oldest exchange going first,
cut at the next turn the peer spoke so an answer is never kept without what it answered; `ttl_hours` counts from the
thread's last write. Size `max_bytes` to the envoy model's context window: remembered turns that do not fit it are
left out of the run, oldest first, and stay remembered, so a record larger than the window is never read in full.

The store is per instance: a fork (`.mesh on --fresh`, or a re-key) binds its own `<instance id>` directory and
remembers its own threads, and the `envoy memory` row of `.mesh config show` and `.mesh status` counts the running
instance's store alone; `.mesh envoy memory forget all --dry-run` shows the total across every instance store.
`.mesh envoy memory forget <identity|all> [thread]` wipes conversations at will, and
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

## `worker`

The `worker` block sets up worker mode: a Coyote started with `--worker` that runs tasks for the people you grant
work. The whole picture, from setup to sending a task, is on [Mesh Workers](Mesh-Workers); who may send tasks is set
by work grants, on [Mesh Trust Model](Mesh-Trust-Model#work-grants). This section covers the keys.

`mesh.worker` is read from the global `config.yaml` only. A workspace config cannot set it, so a repository you open
can never turn a worker on or add a profile to one.

There is no `max_concurrent` key. How many runs one user may have going at once is set per grant with
`--concurrency N` on `grant` (default 1, `0` = unlimited) and is kept in that user's runs group
afterwards; see [Limits and budgets](Mesh-Workers#limits-and-budgets).

The worker compiles every profile when it starts and refuses to start while one does not compile; the error names
the profile and the key at fault.

### Profile entries

Each entry of `profiles` is one profile:

| Key                | Type                                       | Default                       | Meaning                                                                                           |
|--------------------|--------------------------------------------|-------------------------------|---------------------------------------------------------------------------------------------------|
| `name`             | string, 1 to 32 characters                 | required                      | What a task names to run this profile; unique, and left unchanged by display cleaning             |
| `macro`            | list of strings, not empty                 | required                      | The steps a task runs, in order: prompt lines, or one of `.agent`, `.model`, `.role`, `.skill`     |
| `params`           | map of name to param                       | `{}`                          | The values a requester may pass; at most 8, names of 1 to 32 characters other than `prompt` and `work_dir` |
| `run_timeout_secs` | seconds                                    | worker `run_timeout_secs`     | Seconds this profile's run may take, in place of the worker's value                               |
| `outputs`          | list of globs, relative to the session dir | `[]`                          | The files returned to the requester after the run; symbolic links are not followed                |
| `sandbox`          | bool                                       | `true`                        | Run the task in a sandbox. `false` runs it on your machine, as you; set it only on purpose        |
| `restartable`      | bool                                       | `false`                       | Run the task again when a worker restart interrupted it, rather than failing it                   |

### Param entries

Each entry of a profile's `params` is one param:

| Key         | Type                                     | Default  | Meaning                                                                                       |
|-------------|------------------------------------------|----------|-----------------------------------------------------------------------------------------------|
| `type`      | `str`, `uint` or `bool`                  | required | The kind of value                                                                             |
| `required`  | bool                                     | `false`  | Whether every task must pass it                                                               |
| `max_chars` | count                                    | absent   | `str` only: the longest value accepted, in Unicode characters                                 |
| `values`    | list of 1 to 8 strings, each 1 to 32 characters | absent | `str` only: the complete set of values accepted                                         |
| `pattern`   | regex                                    | absent   | `str` only: a regex the value must match; never sent to peers                                 |
| `path`      | bool                                     | `false`  | `str` only: the value is a path, confined to the requester's work area                        |

A task that passes a param the profile does not declare is refused `invalid_params`.

### Example

The first profile is the smallest that works, handy for a first try: it sends the task's text to the model as it is,
on your machine, with no sandbox, so it needs no `sbx`. The second runs in a sandbox and lets the requester pick one
of two models you listed. [Setting up a worker](Mesh-Workers#setting-up-a-worker) takes it from there.

```yaml
mesh:
  worker:
    enabled: true
    default_profile: echo
    profiles:
      - name: echo
        sandbox: false          # no sbx needed for the smoke run
        macro:
          - "{{prompt}}"
      - name: summarize
        macro:
          - ".model {{model}}"
          - "{{prompt}}"
          - "Write your summary to summary.md."
        params:
          model:
            type: str
            values: ["openai:gpt-4o-mini", "openai:gpt-4o"]
        outputs: ["summary.md"]
```

Granting work on a profile with `sandbox: false` shows a stronger warning, because that profile's run uses every tool
it has on your machine, as you, with no sandbox; see [Mesh Trust Model](Mesh-Trust-Model#the-grant-warnings).

### Rules

- Peers fill in `{{placeholders}}` and nothing else. A task never names an agent, a model, a command or a file of
  yours: the profile names them, and a requester's text goes into a prompt as text, never as a command.
- A requester can choose a model only through a declared `str` param with a `values` list you wrote, as `model` in
  the example. The same holds for a placeholder that names the agent, role or skill.
- A task that names no profile runs `default_profile`. With no `default_profile` set, such a task is refused
  `no_profile`, as is a task naming a profile you do not offer or one its grant does not cover.

The steps, placeholders and params are covered in full on [Mesh Workers](Mesh-Workers#profiles).

## Function calling

The mesh sends and receives messages through tools, so it needs function calling on both sides. A config with
`enabled: true` and `function_calling_support: false` is refused at load:

```text
mesh.enabled is true but function_calling_support is false: the mesh sends and receives messages through tools, so it needs function calling. Set function_calling_support: true in config.yaml, or run .set function_calling_support true in the REPL. Function calling can only be enabled when at least one tool is installed, so install tools first if you have none.
```

`.set function_calling_support false` is refused while the node is running and while `mesh.enabled` is true in memory;
the messages are on [Mesh Commands](Mesh-Commands#where-mesh-is-refused).

## The peer-spend budget

The four `peer_max_*` keys bound what one sending identity can make this node accept and spend. Windows are fixed
one-hour periods per identity, kept in memory only, so a restart opens a fresh window; 256 identities are tracked.
Any one of the four at `0` is unlimited for that budget alone; the others still apply. The message, run and token
budgets default to bounded values; the cost ceiling defaults off (spend stays bounded through the token ceiling).
Only this node's own config lifts a bounded one: a peer cannot ask for more.

Enforcement happens at two points:

1. **Message admission**: `peer_max_messages_per_hour`. A reply to a question you asked bypasses it.
2. **Envoy run reservation**: `peer_max_concurrent` first, then the token ceiling, then the cost ceiling. Usage is
   charged after the run, so runs in flight can overshoot a ceiling by at most `peer_max_concurrent` runs before the
   next is refused.

What the two points do with a refused message differs:

- **Message admission** (`rate_limited`). On a live link the message is not filed anywhere and the sender's request
  is answered with the throttled refusal code, so it reads `<d8> refused it: it is already answering a message from
  you (one at a time per user). Try again in a minute.`, `<d8>` being the first 8 of your destination,
  and can retry. A message that arrived by store-and-forward is filed in your inbox without an envoy run, and the
  sender gets one typed refusal reply per identity per reason per hour.
- **Envoy run reservation** (`peer_concurrency`, `token_ceiling`, `cost_ceiling`, and the envoy's own `envoy_busy`
  and `envoy_stopping`). The message is always filed in your inbox for you to read, and the sender always gets a
  reply for the reasons above.

Held messages are the exception for `peer_concurrency`. When a propagation-node sync brings several messages from
one sender, or a held message arrives while that sender already has `peer_max_concurrent` runs going, it waits for
the sender's run in flight to end and then gets its own envoy run, in the order the messages were fetched; the other
budgets still apply when its turn comes. At most 8 messages wait across all senders, counting held messages and the
jobs in the envoy's queue together (the run in progress is not one of them). Past that, the next held message is filed
in your inbox as `peer_concurrency` with the once-an-hour reply, and any other message for the envoy is refused as it
is when the envoy is busy. A held message whose turn comes already has its place, so it is never refused for room.
Stopping the envoy, `.mesh off` and forking the session file the waiting ones in your inbox, since the
propagation node has already handed them over. A message sent over a live link never waits: its sender is waiting
for the answer and is refused as above.

Either way the REPL shows one folded line per identity per reason per hour. A typed refusal travels as
`fields: {"refusal": "<reason>", "retry_after_secs": N}`; capacity refusals say to retry in 120 s.

| Reason             | What the peer reads                                                                                      |
|--------------------|----------------------------------------------------------------------------------------------------------|
| `rate_limited`     | This session has taken as many messages from you as it accepts in an hour; try again when the hour is up.  |
| `envoy_busy`       | This session's envoy is busy; try again in a couple of minutes.                                          |
| `envoy_stopping`   | No answer: this session is shutting down.                                                                |
| `peer_concurrency` | This session is not taking another message from you until the current one finishes.                     |
| `token_ceiling`    | This session has spent as many model tokens on you as it allows in an hour; try again when the hour is up. |
| `cost_ceiling`     | This session has spent as much on you as it allows in an hour; try again when the hour is up.           |

The cost ceiling is enforced only when the envoy model's prices are known.

## Timers

Every peer request has a built-in deadline for the answer and another for the link to open and identify first:
15 s / 10 s on `/message`, `/knock`, `/list` and `/access`, 30 s / 10 s on `/status`, 120 s / 10 s on `/fetch`.
`request_timeout_secs` and `link_timeout_secs` raise those deadlines on the first five paths, for a slow radio
link or a peer whose envoy takes its time; neither ever lowers one, so a value under the shortest built-in
deadline (15 for the request, 10 for the link) is refused at load, as is one over one year (31536000), the same
cap as `propagation_sync_interval_secs`. `/fetch` and the status sweep behind `mesh__peers` with
`with_status: true` (5 s / 5 s) keep their own deadlines whatever the two keys say. `.mesh config show` shows both keys,
`null` while unset. Before any of those deadlines runs, a request to a trusted peer the transport holds no route to
(one known only from the saved peer table, after a restart) waits up to 5 s for the network to answer a path
request; that wait is fixed, and the status sweep skips it, reporting a peer rnsd holds no path to unreachable at
once instead of waiting for each. A listing (`.mesh people list`, `mesh__peers`) reads the path table of this
host's rnsd once and waits on nothing; a peer rnsd holds no path to is reported unreachable at once, and when rnsd
cannot be read, the paths this session holds itself are used.

## `display_name`

When `display_name` is set, every announce carries it, so anyone who hears the node's announces reads it, including
through a public relay rnsd connects to. Leave it `null` where that matters. The status card carries the name to
trusted peers either way, because it reaches trusted destinations and nobody else.

## `share_session_name` and `person_name`

The status card may carry two names: `session`, the name of the session serving it, and `person_name`, the name you
prefer to be called. Coyote shares the session name by default; the SCOPE spec's default is off, since a session name
is often a project or customer codename. Set `share_session_name: false` where that matters. `person_name` is sent only
when you configure it; nothing else, `display_name` included, is ever sent in its place.

Both names go only to trusted sessions, on the status card (which is served to trusted sessions alone); they are never put
in an announce, a knock or a message, never logged, and never used on the wire to address or decide anything: the
user and session hashes do that. Each is cleaned and cut to 64 characters on both sides. The session name is
captured into the snapshot the card is built from, like every other served datum; before the first snapshot the card
reads both from configuration.

The card of a session you trust (both its user and its session proven) is remembered in `trust.yaml`'s `people:`
section: its `person_name` as that user's advertised name and its `session` as that session's advertised name, a later
card replacing an earlier one. A name you set with `.mesh people name` always wins over an advertised one. Shown to a
model, an advertised name is text the other session chose and arrives fenced. A label you set with `.mesh session name`
on one of your own sessions goes on that session's card as its `session` in place of the name it runs under, while
`share_session_name` is on.

Your session also fetches a trusted session's card in the background: once after you trust it, once when it is first
heard in a run, and at most once per session every 10 minutes. The fetch after you run `.mesh access trust session`
or `.mesh access trust user` goes out whether or not that session has served you anything, and so does the fetch
after a session you trust asks you for your card or sends you a message, and the fetch when a session you trust is
heard again (it announces or answers a path request) after it read `left` or `no route`, or is heard for the first
time in this run while the peer table held it from before, as after either session restarts; every other background
fetch asks only a session that served you a card or a message in this run or the previous one. At most four status requests run at a
time, `mesh__peers` listings included.
A background fetch that never reached the session (its link never came up, as when the session was away) does not
count against the 10 minutes, and a session that announced while that fetch was out is asked again at once.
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

## Directories

| Variable            | Holds                                                                      |
|---------------------|----------------------------------------------------------------------------|
| `COYOTE_CONFIG_DIR` | `mesh/identity.key`, `mesh/identity.key.lock`, `mesh/identity.predecessors.jsonl`, `mesh/trust.yaml`, `mesh/trust.yaml.lock`, `mesh/shares.yaml` (the global share rules), `mesh/shares.yaml.lock` |
| `COYOTE_CACHE_DIR`  | `mesh/peers.json`, `mesh/knocks.jsonl`, the pending and inbound correlations, the instance locks, `mesh/propagation.json`, `mesh/grants-<instance_id>.jsonl` (one-off grants), `mesh/sent-threads-<instance_id>.json` (the threads each session may continue), `mesh/card-refusals-<instance_id>.json` (the sessions whose background card fetch is stopped), `mesh/inbox/<instance_id>/` (the staging inbox, unless `fetch.inbox_dir` moves it), `mesh/envoy-sessions/<instance id>/` (the envoy memory, owner-only; absent while `envoy_memory.enabled` is false) |

The workspace share rules are in neither: `<workspace root>/.coyote/mesh-shares.yaml`, where
`COYOTE_WORKSPACE_CONFIG_DIR` renames the `.coyote` part.

There is no `--config-dir` flag; the directories are chosen by these environment variables (or `XDG_CONFIG_HOME` /
`XDG_CACHE_HOME`). Two sessions on one machine need nothing split to run: with one config dir they share the identity
and the cache (each session merges `peers.json` when it saves, so a session heard by one is never erased by another's
save, and each session's record of who served it is kept for the sessions both have heard), each gets its own instance id and
destination, and all of them dial the local rnsd. `mesh/trust.yaml` is shared live: a trust, revoke or block made in
one REPL is seen by the other before its next decision, and two REPLs never overwrite each other's records; the write
is serialised through `mesh/trust.yaml.lock`. Two separate identities on one machine, to exercise trust from both
sides, need both directories split, so that each identity keeps its own trust, knock cache and propagation store; the
recipe is on [Mesh Deployment](Mesh-Deployment#two-sessions-on-one-host). See also
[Environment Variables](Environment-Variables#files-and-directory-related-variables).
