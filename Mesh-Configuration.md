The `mesh:` block of `config.yaml` says how this Coyote joins and behaves on the [Coyote Mesh](Mesh). Every key has a
default, so a `config.yaml` without a `mesh:` block is the same as the block below with `enabled: false`.

```yaml
mesh:
  enabled: false                 # Validate the mesh block at load and arm the function-calling guard (default: false). Nothing leaves the machine while this is false
  announce: true                 # Announce this node so peers can see it (default: true); false = outbound-only, see peers without being seen
  display_name: null             # Opt-in plaintext label carried in the announce (default: null = nothing but the protocol version is announced)
  display_name_on_public: false  # Also carry display_name when any interface is type public (default: false; public presence is world-visible)
  interfaces:                    # Interfaces the node joins. Exactly what is listed here and nothing else; there is no auto-detection and no fallback between types (default: a single lan entry)
    - type: lan                  # lan = link-local only (Reticulum AutoInterface). Does not cross sbx, WireGuard, Tailscale or OpenVPN; only one process per host can bind it
    # - type: private            # private = TCP client to a relay your team runs; requires host + port
    #   host: relay.example.com
    #   port: 4242
    # - type: public             # public = same wire shape as private, but the relay is a community node so your presence is world-visible; requires host + port
    #   host: node.example.com
    #   port: 4242
  brief: auto                    # What the envoy serves to trusted peers (default: auto): auto = status card + session digest + user brief; manual = card + user brief only, no model spend; off = card only
  digest_prompt: null            # Prompt used to build the shareable session digest. If null or blank, uses built-in default
  brief_model: null              # Model used to build the digest (e.g. 'openai:gpt-4o-mini') (default: null = the session's current model)
  envoy_model: null              # Model the envoy answers peers with (default: null = the configured model_id; the envoy never follows a `.model` switch)
  envoy_escalation_timeout: 0    # Seconds the envoy holds a peer's question open for the human before handing it off (default: 0 = hand off at once; the question stays open for `.mesh answer`; a hold longer than the 120 s run ceiling is cut to it)
  knock_retention_hours: 24      # How long unanswered knocks from known identities are kept (default: 24; 1 or more)
  peer_max_concurrent: 1         # Envoy runs one sending identity can have queued or running at once (default: 1; 1 or more)
  peer_max_messages_per_hour: 60 # Messages accepted from one sending identity per hour, in fixed hourly windows kept in memory (default: 60; 1 or more)
  peer_max_tokens_per_hour: 100000 # Model tokens one sending identity can cost per hour, counted after each envoy run (default: 100000; 1 or more)
  peer_max_cost_usd_per_hour: 0  # USD one sending identity can cost per hour, enforced only when the envoy model's prices are known (default: 0 = no cost ceiling)
```

## Keys

| Key                          | Type                     | Default          | Meaning                                                                                                        | Checked                     |
|------------------------------|--------------------------|------------------|----------------------------------------------------------------------------------------------------------------|-----------------------------|
| `enabled`                    | bool                     | `false`          | Validates the block at load and arms the function-calling guard. Does not join; `.mesh on` does                | -                           |
| `announce`                   | bool                     | `true`           | Announce this node. `false` = outbound-only: see peers without being seen                                      | -                           |
| `display_name`               | string or null           | `null`           | Plaintext label in the announce and the status card. At most 64 bytes, no control or invisible characters      | at `.mesh on`               |
| `display_name_on_public`     | bool                     | `false`          | Carry `display_name` in announces even when a `public` interface is configured                                 | -                           |
| `interfaces`                 | list                     | `[{type: lan}]`  | `{type: lan}` (no host or port) or `{type: private\|public, host, port}` with port 1-65535                       | at parse; count when enabled |
| `brief`                      | `auto`, `manual`, `off`  | `auto`           | What the envoy serves; see [The brief](Mesh#the-brief)                                                         | at parse                    |
| `digest_prompt`              | string or null           | `null`           | Prompt for the session digest; null or blank uses the built-in prompt                                          | -                           |
| `brief_model`                | string or null           | `null`           | Model for the digest; null = the session's current model                                                       | -                           |
| `envoy_model`                | string or null           | `null`           | Model the envoy answers with; null = the configured model. Never follows `.model`                              | -                           |
| `envoy_escalation_timeout`   | seconds                  | `0`              | How long the envoy holds a peer's question for your `.mesh answer` before handing off; cut to the 120 s run ceiling | -                      |
| `knock_retention_hours`      | hours                    | `24`             | How long knocks are kept                                                                                       | >= 1 when enabled           |
| `peer_max_concurrent`        | count                    | `1`              | Envoy runs one identity can have queued or running at once                                                     | >= 1 when enabled           |
| `peer_max_messages_per_hour` | count                    | `60`             | Messages accepted from one identity per hour                                                                   | >= 1 when enabled           |
| `peer_max_tokens_per_hour`   | count                    | `100000`         | Model tokens one identity can cost per hour                                                                    | >= 1 when enabled           |
| `peer_max_cost_usd_per_hour` | number                   | `0`              | USD one identity can cost per hour; `0` = no ceiling                                                           | finite and >= 0 when enabled |

`.mesh info` prints every row as loaded; `digest_prompt` shows `default` or `custom` (the prompt body is never printed)
and a zero cost ceiling shows `0 (off)`.

Unknown keys inside `mesh:` are ignored, like unknown keys elsewhere in `config.yaml`. Interface entries are the
exception: an unknown key inside one is refused.

## Validation

Interface entries are checked whenever the config is parsed, `enabled` or not:

| Input                                     | Error                                                                                                                                            |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `type: lan` with `host` or `port`         | `type 'lan' takes no host or port; use 'private' or 'public' to attach to a relay`                                                               |
| `type: private` or `public` missing one   | `type 'private' requires both host and port`                                                                                                     |
| blank `host`                              | `type 'private' requires a non-empty host`                                                                                                       |
| `port: 0`                                 | `port 0 is out of range; use 1-65535`                                                                                                            |
| `type: auto`                              | `type 'auto' was removed and is no longer valid; use 'lan' for link-local discovery (the likely intent), or 'private'/'public' with host and port for a relay` |
| any other `type`                          | `unknown type '<other>'; valid values are lan, private, public`                                                                                  |
| a bare string instead of a mapping        | `a mapping like {type: lan} or {type: private, host: relay.example.com, port: 4242}`                                                             |

The rest is checked only when `enabled` is true: at load, at `.mesh on`, and at node start:

| Condition                                | Error                                                                                                                       |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `function_calling_support: false`        | see [Function calling](#function-calling)                                                                                   |
| `interfaces: []`                         | `mesh.interfaces is empty; list at least one interface (the default is a single {type: lan} entry)`                         |
| two `lan` entries                        | `mesh.interfaces lists lan more than once; only one lan interface can be bound per process`                                 |
| a count key at `0`                       | `mesh.<key> is 0, which is out of range; use 1 or more`                                                                     |
| a negative or non-finite cost ceiling    | `mesh.peer_max_cost_usd_per_hour is <value>, which is out of range; use 0 (no ceiling) or a positive amount`                |

`display_name` is checked when `.mesh on` encodes the announce:
`mesh.display_name is N bytes, which is over the 64-byte limit announces carry; shorten it in config.yaml` and
`mesh.display_name contains a control or invisible formatting character (U+XXXX); remove it in config.yaml so peers can read the name`.

## `enabled`

`enabled: true` does two things: the whole block is validated when the config loads, and the function-calling guard
below is armed. It does not join the mesh. The node joins when you run `.mesh on`, which sets `enabled` for the
session only and never writes it back to `config.yaml`. With `enabled: false`, `.mesh on` still works: it validates
the block as if `enabled` were true and joins for the session.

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

Enforcement happens at two points:

1. **Message admission**: `peer_max_messages_per_hour`. A reply to a question this node asked bypasses it.
2. **Envoy run reservation**: `peer_max_concurrent` first, then the token ceiling, then the cost ceiling. Usage is
   charged after the run, so runs in flight can overshoot a ceiling by at most `peer_max_concurrent` runs before the
   next is refused.

What the two points do with a refused message differs:

- **Message admission** (`rate_limited`). On a live link the message is not filed anywhere and the sender's request
  is answered with the `throttled (0xf6)` code, so it reads `The peer refused the message: throttled (0xf6)` and
  can retry. A message that arrived by store-and-forward is filed in your inbox without an envoy run, and the
  sender gets one typed refusal reply per identity per reason per hour.
- **Envoy run reservation** (`peer_concurrency`, `token_ceiling`, `cost_ceiling`, and the envoy's own `envoy_busy`
  and `envoy_stopping`). The message is always filed in your inbox for you to read, and the sender always gets a
  reply for the reasons above.

Either way the REPL shows one folded line per identity per reason per hour. A typed refusal travels as
`fields: {"refusal": "<reason>", "retry_after_secs": N}`; capacity refusals say to retry in 120 s.

| Reason             | What the peer reads                                                                                      |
|--------------------|----------------------------------------------------------------------------------------------------------|
| `rate_limited`     | This node has taken as many messages from you as it accepts in an hour; try again when the hour is up.  |
| `envoy_busy`       | This node's envoy is busy; try again in a couple of minutes.                                             |
| `envoy_stopping`   | No answer: this node is shutting down.                                                                   |
| `peer_concurrency` | This node is not taking another message from you until the current one finishes.                        |
| `token_ceiling`    | This node has spent as many model tokens on you as it allows in an hour; try again when the hour is up. |
| `cost_ceiling`     | This node has spent as much on you as it allows in an hour; try again when the hour is up.              |

The cost ceiling is enforced only when the envoy model's prices are known.

## `display_name_on_public`

The gate is announce-only and all-or-nothing across interfaces: when any entry is `public`, the display name is
withheld from every announce, `lan` and `private` included, unless `display_name_on_public` is true. The status card
still carries the name to trusted peers either way, because it reaches trusted destinations and nobody else.

## Directories

| Variable            | Holds                                                                      |
|---------------------|----------------------------------------------------------------------------|
| `COYOTE_CONFIG_DIR` | `mesh/identity.key`, `mesh/identity.key.lock`, `mesh/identity.predecessors.jsonl`, `mesh/trust.yaml` |
| `COYOTE_CACHE_DIR`  | `mesh/peers.json`, `mesh/knocks.jsonl`, the pending and inbound correlations, the instance locks, `mesh/propagation.json` |

There is no `--config-dir` flag; the directories are chosen by these environment variables (or `XDG_CONFIG_HOME` /
`XDG_CACHE_HOME`). Two instances on one machine need both split: the config dir so each has its own identity, and the
cache dir so they do not write the same `peers.json`, `knocks.jsonl` and `propagation.json` (the instance lock alone
would not force this, since it is keyed by instance id); the recipe is on [Mesh Deployment](Mesh-Deployment). See also
[Environment Variables](Environment-Variables#files-and-directory-related-variables).
