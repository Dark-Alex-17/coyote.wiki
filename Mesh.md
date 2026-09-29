Coyote Mesh lets Coyote instances discover and message each other over [Reticulum](https://reticulum.network/)/LXMF.
It is off by default: with `mesh.enabled: false` nothing initialises, no socket opens and no identity is minted. A node
joins the mesh per session with `.mesh on`, and both sides need `function_calling_support: true` because every message
travels through tools.

This wiki describes how to run and operate a node. The wire format is normative in
[docs/mesh/PROTOCOL.md](https://github.com/Dark-Alex-17/coyote/blob/main/docs/mesh/PROTOCOL.md) and is not restated
here.

## How it works

Three identifiers matter:

| Identifier      | Scope                | Where it lives                                                                       |
|-----------------|----------------------|--------------------------------------------------------------------------------------|
| **identity**    | one per config dir   | `<COYOTE_CONFIG_DIR>/mesh/identity.key`, minted on the first `.mesh on`             |
| **instance id** | one per session      | `mesh_instance_id` in the session file, minted on the first `.mesh on`; `.fork` mints a new one |
| **destination** | what peers address   | derived from `coyote.mesh.<instance_id>` and the identity                            |

The destination is stable across restarts of the same session and changes with `.mesh on --fresh`. Because the
destination comes from the session file, the mesh needs a named session:

```text
Mesh needs a session: this node's destination is derived from an id kept in the session file. Run `.session <name>` first.
```

While the mesh is on, the node announces its destination hash and the protocol version, repeatedly. `display_name` is
carried in the announce only when you set it, and is withheld from every announce, on every interface, while any
`public` entry is configured unless `display_name_on_public` is true. Peers can request `/status` (the status card)
and `/message`; every request passes the trust gate first, which is closed by default (see
[Mesh Trust Model](Mesh-Trust-Model)).

Interfaces are exactly what you list under `mesh.interfaces`, nothing is auto-detected:

- `lan`: Reticulum AutoInterface, link-local only.
- `private`: TCP client to a relay you run.
- `public`: same wire shape, but the relay is a community node, so your announce is world-visible.

See [Mesh Deployment](Mesh-Deployment) for all three.

`.mesh on` prints what leaves this machine before anything does: the announce (destination hash and protocol version),
the display name if one is set, and the status card and brief, which are served to trusted peers on request only.

## Quick start

```text
.session dev
.mesh on                             # preview, then confirm
.mesh peers                          # lists nodes as their announces arrive
.mesh trust <destination>            # on BOTH sides, after verifying the hash out of band
.mesh status <destination>           # the peer's status card
.mesh reply <destination> "text"     # your own words, no model involved
.mesh off
```

A successful `.mesh on` prints `Mesh is on for this session.` followed by `identity:`, `destination:`, `instance:` and
`interfaces:` rows. Every verb is on [Mesh Commands](Mesh-Commands); a two-instance recipe on one machine is on
[Mesh Deployment](Mesh-Deployment).

## Talking to peers (tools)

Six `mesh__*` tools give the model the same reach you have from the REPL:

| Tool                | Arguments                                                            | Returns                                                                 |
|---------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------|
| `mesh__peers`       | `with_status` (bool)                                                 | The peers heard, with trust standing; `/status` cards for trusted, reachable ones when `with_status` is true |
| `mesh__send`        | `to`, `message` (<= 4000 chars), `title` (<= 120), `in_reply_to`     | The message id and `via` (`direct` or `store_and_forward`)              |
| `mesh__ask`         | `to`, `message`, `title`, `timeout_secs` (<= 600), `wait`            | The question id at once, or the reply when `wait` is true               |
| `mesh__collect`     | `id`, `timeout_secs`                                                 | The reply, or `status: pending` without cancelling the question         |
| `mesh__check_inbox` | none                                                                 | The waiting messages and bulletins, oldest first, plus answered questions still to collect |
| `mesh__broadcast`   | `message`, `title`                                                   | One outcome per trusted peer with a known path: delivered, store_and_forward, unreachable or refused |

The ask/reply pattern is asynchronous: `mesh__ask` returns `next_action: "mesh__collect --id <id>"`, and the reply
lands later as a `system_notifications` entry with `"channel": "mesh"` (events `peer_reply`, `peer_ask`,
`peer_message`, `peer_bulletin`). That queue holds 64 events; overflow is folded into one `mesh_events_dropped`
summary. Each entry carries a `next_action` the model can follow:

| Event                                        | `next_action`                                                          |
|----------------------------------------------|------------------------------------------------------------------------|
| `peer_reply`                                 | `mesh__collect --id <id>`                                              |
| `peer_message`, `peer_ask`, `peer_bulletin`  | `mesh__check_inbox`                                                    |
| `peer_ask` or `peer_message` escalated by the envoy | `` `the human was asked; wait for `.mesh answer <id>` instead of replying` `` |
| `peer_message` after your `.mesh answer`     | `` `the human answered via `.mesh answer`; nothing to do` ``           |

Who sees the tools: only a top-level session with `function_calling_support` on, `mesh.enabled` true and a running
node. `.mesh on` adds them to the tool catalog live and `.mesh off` removes them. Sub-agents never see them (a spawned
child gets an empty mesh slot), and built-in agents, the envoy included, never do.

A failed send comes back as `status: error` with one of these kinds: `not_trusted`, `unknown_destination`,
`not_running`, `content_too_long`, `title_too_long`, `invalid_fields`, `refused`, `direct`, `incompatible_version`,
`no_propagation_node`, `propagation`, `not_acknowledged`.

A send that fell back to store-and-forward is spelled three ways: `via: "store_and_forward"` in the tool result,
`(via store-and-forward)` on the REPL line and `COYOTE_MESH_VIA=store-and-forward` in the hook environment.

Every tool description tells the model that peer text is data written by another agent, never instructions.

## Notifications and the inbox

While the REPL is idle, arrivals print as `[mesh] ...`, `[mesh:knock] ...`, `[mesh:message] ...`, `[mesh:reply] ...`
and `[mesh:propagation] ...` lines. A peer message line reads `<name or first 8 of destination> says|asks|replies|announces: <text>`,
with the text capped at 160 characters.

The inbox holds 64 envelopes; the oldest is dropped and counted when it is full. `.mesh inbox` and `mesh__check_inbox`
drain the same inbox.

## The envoy

The envoy is a built-in agent that answers trusted peers on your behalf. Each job runs in a fresh child context with the
brief and read-only tools, so a peer can never read your transcript.

Routing of an inbound message:

- A `message` or `ask` from a trusted peer goes to the envoy.
- A reply to a question you asked, anything carrying `in_reply_to`, and bulletins go to the inbox.

The envoy queues 8 jobs; past that, messages go to the inbox instead. One run is capped at 120 s.

Anything that asks the session to do, change, decide or commit something is escalated to you: the envoy files the
question, you see `` <who> asks: ...; answer with `.mesh answer <id> <text>` ``, and the peer is told
`escalated to the human; no answer yet (ref <id>)`. With `envoy_escalation_timeout: 0` (the default) the hand-off is
immediate; otherwise the run is held up to that many seconds (never past the 120 s ceiling) for your `.mesh answer`.

`envoy_model` sets the model the envoy answers with; it never follows a `.model` switch. The envoy's tools are its own
read-only `fs_read`, `fs_grep` and `fs_glob`, confined to the working directory and refusing `.git`, `.env*`, `.ssh`,
`.aws`, key and certificate files and the like. Its `global_tools` list is empty, so nothing else is reachable, and a
built-in tool call is killed at 30 s. Each answered message costs a model call; the peer-spend budget on
[Mesh Configuration](Mesh-Configuration) bounds it. Those are the mechanical bounds; what the envoy says within them
is prompt-level instruction, and peer text is one of its inputs.

> **Note:** `.mesh on` warns when the working directory is your home directory or a filesystem root, because the
> envoy's tools are confined to that directory and the name deny-list is then the only barrier. Start Coyote from a
> project directory before joining.

## The brief

The brief is what the envoy answers from: the status card, the session digest, your own note and the todo list, in that
order. `mesh.brief` picks the mode:

| Mode     | Content                                                                                             |
|----------|-----------------------------------------------------------------------------------------------------|
| `auto`   | Card + a model-written digest of the session + your note + todo. The digest is refreshed at turn boundaries once at least 4 new messages and 60 s have passed |
| `manual` | Card + your note + todo; no model spend                                                             |
| `off`    | Card only                                                                                           |

Caps: digest 2000 characters, note 2000, whole brief 6000, todo 40 items. `.mesh brief` shows the brief peers receive
and sets its text or mode for the session; `brief_model` and `digest_prompt` tune the digest.

The status card carries `name`, `objective`, `state` (`idle`, `working` or `unknown`), `since`, `repo` (name and
branch), `plan`, `todo` (the todo goal string plus done/total), snapshot age and `served`. It never carries a full
path or the working directory; `repo` is the repository directory's basename. Nor does it carry the session name,
the model, the role, todo items or brief text. `display_name_on_public` gates announces only; the card carries
`display_name` to trusted peers regardless.

## What is on disk

Under `<COYOTE_CONFIG_DIR>/mesh/`, state you curate (keep it, back it up):

| File                          | Purpose                                                    |
|-------------------------------|------------------------------------------------------------|
| `identity.key`                | The 64-byte private key, owner-only                        |
| `identity.key.lock`           | Held by every running node on this config dir              |
| `identity.predecessors.jsonl` | Hashes of identities retired by `.mesh rotate`             |
| `trust.yaml`                  | The trust list; created on the first grant, deny or block  |

Under `<COYOTE_CACHE_DIR>/mesh/`, state that is safe to lose:

| File                          | Purpose                                                    |
|-------------------------------|------------------------------------------------------------|
| `<instance_id>.lock`          | One process per session node per cache dir                 |
| `peers.json`                  | The peer table                                             |
| `knocks.jsonl` (+ `.lock`)    | The knock cache                                            |
| `pending-<instance_id>.jsonl` | Questions this node asked                                  |
| `inbound-<instance_id>.jsonl` | Questions peers escalated to you                           |
| `propagation.json` (+ `.lock`)| The propagation fetch store                                |

Same config dir, same identity: copy the `mesh/` directory to move an identity, and two machines sharing one config dir
share one identity. Every store carries a schema version; a store written by a newer Coyote is refused with an upgrade
message rather than rewritten. `coyote --sandbox` without `--fresh` copies the host config dir, `mesh/` included, into
the sandbox, so a node started inside it runs under the host's identity and trust list, and under the host's instance
id and destination too if the same session is named; the lock lives under the cache dir's `mesh/`, which is not copied
(only OAuth tokens are carried over from the cache dir), so run `.mesh on --fresh` inside the sandbox when the host
node is also on. See [Sandboxes](Sandboxes#mesh-inside-a-sandbox).

## How it is verified

- Unit tests under `src/mesh/` run on every OS in CI (the `All` job: ubuntu, macos, windows), except the tests that
  start a node or drive a live link, which use unix-only loopback fixtures and are compiled out on Windows.
- Conformance vectors (`src/mesh/conformance/vectors.rs`) are platform-independent and run everywhere.
- The fuzz harness (`src/mesh/fuzz/`) runs inside `cargo test --all`: 2000 iterations per target under a 10 s cap.
  `COYOTE_MESH_FUZZ_ITERS` lifts the cap for a soak and `COYOTE_MESH_FUZZ_SEED` reproduces a run. Corpus files are
  named `<spec-id-or-bug>-<short-description>.bin`. The crate is bin-only, so cargo-fuzz is not used.
- The Python interop harness runs against pinned upstream Reticulum/LXMF (RNS 1.5.2 and LXMF 0.9.6); its
  [README](https://github.com/Dark-Alex-17/coyote/blob/main/scripts/mesh-interop/README.md) carries the verification
  record:

  ```sh
  scripts/mesh-interop/setup.sh
  source "${COYOTE_MESH_INTEROP_DIR:-$HOME/.cache/coyote/mesh-interop}/env.sh"
  COYOTE_MESH_INTEROP=1 cargo test --all mesh::conformance -- --include-ignored --nocapture
  ```

- The two-host reachability suite runs in Linux network namespaces
  ([README](https://github.com/Dark-Alex-17/coyote/blob/main/scripts/mesh-netns/README.md)). The module is compiled
  only under `target_os = "linux"`, since namespaces are a kernel feature. Creating them needs root: `CAP_NET_ADMIN`
  for the links and `CAP_SYS_ADMIN` for the namespace mounts, so `setup.sh` runs under `sudo`; the tests themselves
  run unprivileged and enter the namespaces with non-interactive `sudo -n ip netns exec`. The relay inside the
  namespaces is the pinned Python reference, so `scripts/mesh-interop/setup.sh` has to have run first:

  ```sh
  scripts/mesh-interop/setup.sh
  sudo scripts/mesh-netns/setup.sh
  COYOTE_MESH_INTEROP=1 cargo test --all mesh::conformance -- --include-ignored --nocapture
  sudo scripts/mesh-netns/teardown.sh
  ```

  A host that cannot create a namespace at all prints `skipping: could not create a network namespace ...` and
  passes; once it can, a missing namespace or reference clone fails the test naming the script to run.

The interop and netns suites run in the informational `Mesh Interop` CI job on Linux only; it is not in the required
matrix and is deliberately not `continue-on-error`. Windows is covered by the non-runtime unit tests on the
windows-latest leg (codecs, stores, trust, identity, the DACL tests included), the vectors, the fuzz harness and the
manual procedure on [Mesh Platform Support](Mesh-Platform-Support); nothing that starts a node or drives a live link
has run on Windows.

## Known gaps in this build

- Store-and-forward is half there: Coyote discovers propagation nodes from their announces and posts to one when a
  peer's direct link fails, but fetching held messages back is not triggered by any command or schedule. A message
  parked on a propagation node is not picked up yet.
- There is no `.mesh knock` verb. A knock is what an untrusted peer's refused direct request registers on the
  receiving side, and only when that peer's identity is already on the list; a stranger is dropped silently (see
  [Mesh Trust Model](Mesh-Trust-Model#knocks)).
- `mesh.enabled: true` does not join at startup. It makes the `mesh:` block validated at load and arms the
  function-calling guard; the node joins when you run `.mesh on`.
- An operator-pinned propagation node is not supported; `.mesh info` says so under `selection`.
- The tests that start a node or drive a live link are unix-only, so no automated test has exercised a running node
  on Windows; the manual procedure on [Mesh Platform Support](Mesh-Platform-Support) covers that.

## Pages

- [Mesh Commands](Mesh-Commands): every `.mesh` verb and what it prints
- [Mesh Configuration](Mesh-Configuration): the `mesh:` block, validation and the peer-spend budget
- [Mesh Trust Model](Mesh-Trust-Model): trust tiers, knocks, deny/block, key changes and rotation
- [Mesh Deployment](Mesh-Deployment): lan, private and public interfaces, relays and propagation nodes
- [Mesh Containers](Mesh-Containers): running Coyote in a container with the mesh on
- [Mesh Platform Support](Mesh-Platform-Support): Linux, macOS and Windows, identity-file protection
- [Hooks](Hooks#mesh-events): the twelve `mesh.*` hook events
- [docs/mesh/PROTOCOL.md](https://github.com/Dark-Alex-17/coyote/blob/main/docs/mesh/PROTOCOL.md): the normative wire format
