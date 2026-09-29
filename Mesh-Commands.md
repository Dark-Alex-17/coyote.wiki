`.mesh` is the REPL's door to the [Coyote Mesh](Mesh). `.mesh` with no verb prints the help, which opens with the one
rule every verb follows:

```text
Mesh commands (nothing here writes config.yaml; trust and rotate persist under the mesh/ directory):
```

Joining, brief mode and the objective override are session-scoped and forgotten when the session ends. Trust and
rotation persist under `<COYOTE_CONFIG_DIR>/mesh/`. Nothing under `.mesh` touches `config.yaml`.

## The verbs

| Verb        | Usage                                                                                                                                                                                   | What it does                                                                                     | Node        |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------|
| `on`        | `.mesh on [--yes] [--fresh]`                                                                                                                                                            | Join the mesh for this session only; config.yaml is not changed                                  | off, and a named session |
| `off`       | `.mesh off [--yes]`                                                                                                                                                                     | Leave the mesh and drop the mesh__* tools                                                        | either      |
| `peers`     | `.mesh peers`                                                                                                                                                                           | List the nodes heard on the mesh                                                                 | on          |
| `knocks`    | `.mesh knocks`                                                                                                                                                                          | List the untrusted nodes that knocked                                                            | on          |
| `info`      | `.mesh info [<destination>]`                                                                                                                                                            | Show the mesh settings and this node, or one peer                                                | bare form works off; peer form on |
| `status`    | `.mesh status ["objective"\|clear\|<destination>]`                                                                                                                                      | Show this node's status card, set its objective, or fetch a peer's card                          | own card and fetch on; set and clear work off |
| `brief`     | `.mesh brief [set "text"\|clear\|auto\|manual\|off]`                                                                                                                                    | Show the brief peers receive, or set its text or mode                                            | either      |
| `inbox`     | `.mesh inbox`                                                                                                                                                                           | Drain the peer messages waiting for this node                                                    | either      |
| `pending`   | `.mesh pending`                                                                                                                                                                         | List the questions this node asked and the ones peers escalated to you                           | on          |
| `answer`    | `.mesh answer <id> "text"`                                                                                                                                                              | Answer an escalated question, or follow up on one this node asked                                | on          |
| `reply`     | `.mesh reply <destination> [--yes] "text"`                                                                                                                                              | Send your own text to one peer, bypassing the model                                              | on, trusted destination only |
| `broadcast` | `.mesh broadcast [--yes] "text"`                                                                                                                                                        | Send a bulletin to every trusted peer with a known path                                          | on          |
| `trust`     | `.mesh trust <destination> [--yes] [--label "text"] \| --identity <identity> [--yes] [--label "text"] \| --prune [--older-than 30d] [--dry-run\|--confirm prune-<N>]`                   | Trust one instance, or every instance of an identity, or prune stale trusted instances           | on          |
| `untrust`   | `.mesh untrust <destination> [--yes] \| --identity <identity> [--dry-run\|--confirm untrust-<identity-short>]`                                                                          | Forget a trusted instance, or an identity together with every instance bound to it               | on          |
| `block`     | `.mesh block <identity> [--yes] [--note "text"]`                                                                                                                                        | Silence a whole identity: its knocks are dropped and its trust removed                           | on          |
| `unblock`   | `.mesh unblock <identity> [--yes]`                                                                                                                                                      | Lift a block so the identity may knock again                                                     | on          |
| `deny`      | `.mesh deny <destination> [--yes] [--note "text"]`                                                                                                                                      | Refuse one instance: deny stops one destination being contacted, where block silences a whole identity | on    |
| `undeny`    | `.mesh undeny <destination> [--yes]`                                                                                                                                                    | Lift a deny on one instance (the identity-level counterpart is unblock)                          | on          |
| `rotate`    | `.mesh rotate [--dry-run\|--confirm rotate-<identity-short>]`                                                                                                                           | Mint a new mesh identity while the node is off; peers must re-trust the new one                  | off         |

The "Node" column says whether the node has to be running. A verb that needs it answers
`` `Mesh is off. Run `.mesh on` first.` `` while it is off; the trust verbs say
`` `Mesh is off, so the trust list cannot be changed. Run `.mesh on` first.` `` instead.

## Conventions

- **Confirmations default to No.** Every verb that sends something or changes the trust list or identity previews the
  change and asks; session-only settings (the objective override, the brief text and mode) apply at once. Without a
  terminal on stdin there is no prompt; the verb fails with
  `... Standard input is not a terminal, so there is no prompt to answer; pass --yes to confirm.` so pass `--yes`.
- **Tokens instead of `--yes`.** `rotate`, `trust --prune` and `untrust --identity` are dry runs by default and print a
  token (`rotate-<short>`, `prune-<N>`, `untrust-<short>`) that you pass back with `--confirm`. They reject `--yes`:
  `` `.mesh rotate` takes `--confirm rotate-<identity-short>` from a dry run, not `--yes`. ``
- **Hashes are 32 hex characters**, as `.mesh peers` lists them. Anything else is refused:
  `` `'<token>' is not a destination hash: expected 32 hex characters, as `.mesh peers` lists them.` ``
- **Unknown verbs** answer `` `Unknown .mesh command '<verb>'. Type `.mesh` for the list.` ``; a verb given a token
  it does not take answers `Unexpected '<token>'.` followed by its usage.
- **Peer text is data.** Names, intros, titles and message bodies are peer-supplied; the footers say so.

## Joining and leaving

### `.mesh on`

The preview names everything that leaves the machine before anything does:

```text
Joining the mesh for session 'dev' (this session only; config.yaml is not changed).
What leaves this machine:
  announce: this node's destination hash and protocol version, repeated while the mesh is on
  display name: none
  status card and brief: this session's objective, state, repo and todo, served to trusted peers on request
To whom:
  lan: every node on this LAN
Turn it off again with `.mesh off`.
```

With `announce: false` the first line reads `announce: nothing until you contact a peer (announce: false)`. A display
name shows as `display name: '<name>' on lan and private interfaces; withheld on public ones`, or
`display name: '<name>', on every interface including public ones` with `display_name_on_public: true`. `--fresh` adds
`fresh id: this session gets a new mesh id and destination; peers that trusted the old destination must trust the new one`.
A `private` interface is announced to `the nodes joined to that relay`; a `public` one to
`anyone on the internet who reaches that relay`.

The question depends on the interfaces. Without a public one:
`Join the mesh on 1 interface(s), visible to the nodes there?`. With one:

```text
This node will be WORLD-VISIBLE through public node.example.com:4242 (world-visible): anyone reaching that relay can see its announce and knock on it. Join anyway?
```

Declining prints `Mesh stays off.`. On success:

```text
Mesh is on for this session.
  identity: <identity hash>
  destination: <destination hash>
  instance: <instance id>
  interfaces: lan
Turn it off with `.mesh off`.
```

With `--fresh` the first line reads `Mesh is on for this session (fresh id).` `.mesh on` when the node is already on
answers
`` `Mesh is already on in this process. Run `.mesh off` first, then `.mesh on` to start it again with the current settings.` ``
A second process trying to start the same session's node is refused by the instance lock with a
`` `Run `.mesh on --fresh` here to join the mesh with a new ephemeral destination` `` remedy.

### `.mesh off`

Asks `Turn mesh off? Peers lose this node and the mesh__* tools leave the tool catalog.`; declining prints
`Mesh stays on.`. On success: `` `Mesh is off for this session. Run `.mesh on` to join again.` ``. When the node is
already off it prints `Mesh is already off for this session.`

## Looking around

### `.mesh peers`

```text
name                 dest       identity   trust      hops  last seen
alice                1a2b3c4d   9f8e7d6c   trusted       1  12s ago
(no name)            5e6f7a8b   0c1d2e3f   untrusted     2  3m ago (stale)
2 peer(s). Names are peer-supplied text. Full hashes: `.mesh info <dest>`.
```

Trust is one of `trusted`, `untrusted`, `denied`, `blocked`. `(stale)` marks a peer whose announce has not been heard
for two heartbeats. A peer running an incompatible protocol version gets a second, indented line. A trusted instance
that was announced under another identity gets a marker line:

```text
                     key changed: announced under identity <new8> <age>; the grant stays with <old8>. If the peer rotated, verify out of band, then .mesh trust <new destination>; otherwise .mesh block <new identity>; .mesh untrust <old destination> forgets the old key
```

With nothing heard yet: `No peers heard yet. Nodes appear here as their announces arrive.`

### `.mesh knocks`

```text
name                 identity   dest       age       intro
bob                  0c1d2e3f   5e6f7a8b   4m ago    hello from bob
carol                9a8b7c6d   1e2f3a4b   12m ago   (no intro)
2 knock(s). Names and intros are peer-supplied text.
```

Or `No knocks. An untrusted node that wants in appears here.`. What registers a knock is on
[Mesh Trust Model](Mesh-Trust-Model); there is no verb to send one.

### `.mesh info`

The bare form works with the node off. It prints every `mesh:` key as loaded (`digest_prompt` shows `default` or
`custom`, a zero cost ceiling shows `0 (off)`), then a `reach` row derived from the interfaces (`this link-local segment only`,
`the configured relay and the peers it reaches`, `world-visible via a community node (public interface)`, or both), then
either `node off` or the node facts:

```text
  node                        on
  identity                    <identity hash>
  identity predecessors       none
  destination                 <destination hash>
  instance                    <instance id>
  joined                      lan
  key changes                 none
  propagation_nodes           none heard yet
  selection: nearest by hops (an operator-pinned node is not supported yet)
```

`identity predecessors` counts the identities retired by `.mesh rotate` and names the latest; `key changes` reads
`N trusted instance(s) announced under another identity; see .mesh peers` when any record is marked;
`propagation_nodes[i]` rows list each propagation node heard with its hop count and age.

`.mesh info <destination>` needs the node on and prints `destination:`, `identity:`, `name:`, `trust:`, `protocol:`,
`hops:`, `last seen:`, then `knocked: no` or `knocked: <age>, intro: <text>`, and the footer
`Names and intros are peer-supplied text.` A destination in neither the peer table nor the knock cache is refused:
`` `Destination <hash> has not been heard from: it is not in the peer table and has not knocked. Run `.mesh peers` or `.mesh knocks` to see who has.` ``

## The status card and the brief

### `.mesh status`

Bare `.mesh status` (node on) prints this node's own card:

```text
name: alice
objective: ship the mesh docs
state: working
since: 14m ago
repo: coyote (feat/mesh)
plan: Mesh documentation
todo: 3/7 (write the wiki pages)
snapshot: 2s old when served
served: 0s ago
```

`.mesh status "objective"` sets the objective override for this session, node on or off:
`` `Objective set to "<objective>" for this session; peers see it in this node's status card and brief. `.mesh status clear` removes it.` ``
`.mesh status clear` prints `Objective override cleared; the card shows the session's own objective.`

`.mesh status <destination>` asks a trusted peer for its card (`Asking <dest8> for its status card; Ctrl-C cancels...`)
and renders it in the same shape. Only trusted destinations are asked:
`` `<dest8> is untrusted in this node's trust list; `.mesh peers` shows the standing. Status is only requested from trusted destinations.` ``
A peer whose announce has not been heard since this node started is refused with
`` `Destination <hash> cannot be reached yet: its announce has not been heard since this node started. Wait for it to announce, or check `.mesh peers`.` ``
A peer that has your identity on its list but has not trusted this instance refuses the request:
`The mesh peer refused the request: no access (0xf1). A status request is answered live or not at all; nothing queues it for later.`
A peer that has never trusted anything of your identity drops the request without a reply, and after 30 s you read
`No response to the mesh request /status within 30.0s. A status request is answered live or not at all; nothing queues it for later.`
(see [Knocks](Mesh-Trust-Model#knocks)).

### `.mesh brief`

Bare `.mesh brief` prints `brief mode: <auto|manual|off>` and the brief as peers receive it, or
`No brief is being served yet: it is assembled at the first turn boundary after the mesh is on.` The subcommands work
with the node on or off:

- `.mesh brief set "text"`: `Brief text set for this session; peers receive it with the next request.`
- `.mesh brief clear`: `Brief text cleared.`
- `.mesh brief auto|manual|off`:
  `Brief mode is <mode> for this session; config.yaml is not changed. It takes effect at the next turn boundary.`

## Messages

### `.mesh inbox`

One line per waiting message, then the inbox is empty:

```text
[message] from bob (5e6f7a8b) via direct at 14:02 UTC: build status: the CI run is green
[reply] from alice (1a2b3c4d) via store-and-forward at 14:05 UTC: yes, merged (reply to 7c9d2e1f)
answered awaiting collect: 7c9d2e1f
```

The kind is `message`, `ask`, `reply` or `bulletin`; `via` is `direct` or `store-and-forward`; the title, when any,
precedes the content. With nothing waiting: `Inbox is empty.` If the inbox overflowed since the last drain, a warning
follows: `WARNING: N peer message(s) were dropped because the inbox was full.`

### `.mesh pending`

Two lists, then how to act on them:

```text
Questions this node asked (awaiting a reply):
  <id>  <dest8>  open  sent <time>  timeout <time>  <question>
Questions peers asked (escalated to you):
  <id>  <dest8>  received <time>  <question>
    envoy asks: <what the envoy wanted decided>
answer one with `.mesh answer <id> <text>`
```

An asked question reads `open` or `answered, awaiting collect`. Empty lists print `  none`.

### `.mesh answer`

`.mesh answer <id> "text"` prints `Sending your answer to <dest8> over the mesh...` and then either `Answered <id8>.`
for a question a peer escalated to you, or `Sent <id8> to <dest8> as a reply to <id8> (via direct|store-and-forward).`
as a follow-up on a question this node asked. An unknown id is refused:
`` `No open question has id <id>. `.mesh pending` lists the ones this node knows about.` ``

### `.mesh reply`

`.mesh reply <destination> "text"` previews `This sends your text to <name> (<dest8>, trust: trusted) over the mesh.`,
asks `Send it?` (declining prints `Nothing was sent.`) and reports `Sent <id8> to <dest8> (via direct|store-and-forward).`
Only trusted destinations are contacted:
`` `<dest8> is untrusted in this node's trust list; `.mesh peers` shows the standing. Nothing is sent to a destination this node does not trust.` ``
A destination not in the peer table is refused with
`` `Destination <hash> has not been heard from: it is not in the peer table. Only peers this node has heard announce can be contacted; check `.mesh peers`.` ``
`--yes` counts either directly before the destination or as the first word after it; anywhere else it is text to
send.

### `.mesh broadcast`

`.mesh broadcast "text"` previews
`This sends a bulletin to every peer this node trusts that has a known path right now. Peers you have not trusted receive nothing.`,
asks `Send the bulletin?` and prints one line per recipient followed by a tally:

```text
  alice (1a2b3c4d): delivered
  bob (5e6f7a8b): store-and-forward
  (no name) (9c8d7e6f): unreachable: <reason>
Bulletin <id8>: 1 delivered, 1 store-and-forward, 1 unreachable, 0 refused.
```

With no trusted peer reachable:
`` `No trusted peer has a known path right now; nothing was sent. `.mesh peers` lists what this node has heard from.` ``

## Trust

The semantics are on [Mesh Trust Model](Mesh-Trust-Model); the messages are here. Every mutation previews, asks, and
prints `Nothing was changed.` when declined.

### `.mesh trust`

- `.mesh trust <destination>` previews
  `This trusts instance <dest8>: a peer you trust can message this node and ask it questions.`, asks `Trust <dest8>?`
  and prints `Trusted <dest8> (identity <id8>) - added.` (or `- updated`). When the same instance was trusted before
  under another identity, a second line follows:
  `This instance was trusted before as <old destination> under another identity; that record's key-change mark is cleared. The old record stays trusted for the old key until you run .mesh untrust <old destination>.`
- `.mesh trust --identity <identity>` previews
  `This trusts identity <id8> and every instance it announces, now or later: each of them can message this node and ask it questions. A rotation of this identity is not detected; trust its instances with .mesh trust <destination> instead if you want a key-change notice.`,
  asks `Trust every instance of <id8>?` and prints `Trusted identity <id8>, all destinations - added.`
- `.mesh trust --prune [--older-than 30d]` is a dry run listing
  `Trusted instances not heard from in the last 30d:` with one line per stale instance, then
  `This was a dry run; nothing changed. To remove these N instance(s), run: .mesh trust --prune --confirm prune-N`.
  With the token it prints `Removed N trusted instance(s):` and the hashes, and
  `Dropped N expired knock(s) from the cache.` when any were. If the stale list moved since the dry run:
  `The stale list has changed since the dry run (now M, token names N); run .mesh trust --prune again for a fresh token.`
  With nothing stale: `No trusted instance is older than 30d; nothing to prune.` `--older-than` takes `30d`, `12h` or
  `90m`.

`--label "text"` stores your own label on the record; the prune and untrust dry runs list records by it.
Trusting an instance or identity that is blocked is refused:
`` `Identity <identity> is blocked. Run `.mesh unblock <identity>` first if you want to trust it.` ``

### `.mesh untrust`

- `.mesh untrust <destination>` previews `This forgets trusted instance <dest8>; the record for its identity stays.`,
  asks `Untrust <dest8>?` and prints `Untrusted <dest8>.`
- `.mesh untrust --identity <identity>` is a dry run: `Untrusting identity <identity> forgets:` with the identity
  record and each bound instance, then
  `This was a dry run; nothing changed. To forget this identity and its N instance(s), run: .mesh untrust --identity <identity> --confirm untrust-<id8>`.
  With the token: `Untrusted identity <id8> and N instance(s).` and the hashes. An identity not on the list is refused:
  `Identity <identity> is not in the trust list, so there is nothing to untrust.`

### `.mesh block` and `.mesh unblock`

`.mesh block <identity>` previews
`This blocks identity <id8>: its knocks are dropped without a word, and every trust record for it, identity and instances alike, is removed.`,
asks `Block <id8>?` and prints `Blocked <id8>.` followed by `Removed N trust record(s) for its instance(s):` and the
hashes when any were. `--note "text"` records why.

`.mesh unblock <identity>` previews `This lifts the block on identity <id8>, so it may knock again; trust is not restored.`,
asks `Unblock <id8>?` and prints `` `Unblocked <id8>. It is not trusted; `.mesh trust` grants that.` ``
An identity that is not blocked is refused: `Identity <identity> is not blocked, so there is nothing to unblock.`

### `.mesh deny` and `.mesh undeny`

`.mesh deny <destination>` previews
`` `This denies instance <dest8>: it is not contacted and its messages are refused, even if its identity is trusted. To silence a whole identity's knocks, use `.mesh block <identity>` instead.` ``,
asks `Deny <dest8>?` and prints `Denied <dest8>.` `--note "text"` records why.

`.mesh undeny <destination>` previews
`This lifts the deny on instance <dest8>; its standing is then whatever the rest of the trust list says.`, asks
`Undeny <dest8>?` and prints `Undenied <dest8>.`
A destination that is not denied is refused: `Destination <destination> is not denied, so there is nothing to undeny.`

### `.mesh rotate`

Refused while the node is on:
`` `Mesh is on. Run `.mesh off` first; the identity is rotated only while no session's node on this config dir is running, then `.mesh on` announces the new one.` ``
Bare `.mesh rotate` is the dry run:

```text
Rotating the mesh identity replaces <identity hash>:
  a new identity is minted and written over mesh/identity.key; the old private key is not kept
  the old identity hash is appended to mesh/identity.predecessors.jsonl (0 recorded so far)
  the instance id is unchanged, so the node announces a new destination hash under the new identity
  rotation is refused while any session's node on this config dir is running: each running node holds mesh/identity.key.lock
  every peer that trusted this identity or its instances now sees a stranger and must run .mesh trust again after verifying the new hash out of band; your own trust list is unchanged
This was a dry run; nothing changed. To rotate, run: .mesh rotate --confirm rotate-<id8>
```

With the token:

```text
Rotated the mesh identity: <old hash> -> <new hash>.
Predecessors recorded: 1. Run .mesh on to announce the new identity; peers must re-trust it.
```

A node running in another process on the same config dir refuses both the dry run and the rotation:
`` `A mesh node on this config dir is running in a Coyote process ...; the identity is rotated only while no session's node on this config dir is running. Run `.mesh off` in every Coyote session that shares this config dir (the holder may be another process), then rotate again.` ``

## Where `.mesh` is refused

**Macros.** A macro step that literally starts with `.mesh` (after any leading whitespace or `:::` fence) is refused
when the macro loads, and `.list macros` shows it as
`` `invalid (step N '...': literal `.mesh` steps are refused at load; the runtime guard covers the rest)` ``. A step
that only becomes `.mesh` after `{{interpolation}}` is refused when it runs with
`Cannot perform this operation because you are in a macro`. `coyote --macro` is covered the same way. See
[Macros](Macros).

**`.set function_calling_support false`.** Refused while the node is running:
`Cannot disable function calling: the mesh is running and sends and receives messages through tools. Run .mesh off first, then .set function_calling_support false.`
and while `mesh.enabled` is true in memory:
`Cannot disable function calling: mesh.enabled is true and the mesh needs function calling. Run .mesh off first (or set mesh.enabled: false in config.yaml for the next start), then .set function_calling_support false.`
