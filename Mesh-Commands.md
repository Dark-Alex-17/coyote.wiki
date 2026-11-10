`.mesh` is the REPL command for the [Coyote Mesh](Mesh), the feature that lets running Coyote sessions find each
other, pass messages and share files. Every verb is listed in the table below, and each has a section after it with
what it asks, what it prints and what TAB completes. `.mesh` with no verb prints the help, which opens with the one
rule every verb follows:

```text
Mesh commands (nothing here writes config.yaml; trust, rotate and share rules persist under the mesh/ directory, share rules also in the workspace file):
```

Nothing under `.mesh` touches `config.yaml`. Joining, brief mode and the objective override last for the session and
are forgotten when it ends. Trust, rotation and share rules persist under `<COYOTE_CONFIG_DIR>/mesh/`; share rules
also live in the workspace file `<workspace root>/.coyote/mesh-shares.yaml`.

The wire protocol behind the verbs is specified separately as SCOPE; the full specification lives in the
scope-protocol repository, https://github.com/Dark-Alex-17/scope-protocol. You do not need it to use these commands.

A few words come up throughout. This session's **node** is its presence on the mesh; `.mesh on` starts it and
`.mesh off` stops it. The mesh runs over [Reticulum](https://reticulum.network/), a networking stack that gives every
node a cryptographic identity. An **identity** is the key pair a node signs with. A **destination** is the address
peers send to; both are 32-hex hashes, and `<dest8>` or `<id8>` in the samples below stands for the first 8
characters of one. One identity can run several sessions; each is an **instance** with its own destination, so the
trust verbs can trust one instance or every instance of an identity. An **announce** is the periodic "I am here"
broadcast by which nodes learn of each other; a node whose announce has arrived is "heard" and sits in the peer
table. A **relay** is a node that forwards traffic between others. **rnsd** is the Reticulum daemon, a background
program that owns the network interfaces; the default configuration attaches to the one on this machine as a
shared-instance client (`local rnsd at 127.0.0.1:37428`, or the abstract socket `@rns/default` on Linux and
Android). A **propagation node** holds a message for a recipient who is offline until they
fetch it; that is what "store-and-forward" means below. A **knock** is a request to be trusted; your side records one
when a node whose identity you already trust in some form asks from an instance you have not trusted, and `.mesh access ask`
sends one on purpose. A **trusted** peer is one you have let message this node; the trust verbs manage that list. The **envoy** is the
built-in agent that answers trusted peers for you. The **status card** is the summary of what this session is doing
(its name, objective, state, repo and todo) that trusted peers can ask for, and the **brief** is what the envoy
answers from: the card, the session digest, your own note and the todo list.

## The commands

Wherever a verb takes a destination or identity, the first 8 characters are enough once this node knows the hash
(it is in `.mesh people list`, `.mesh access requests`, the trust list or the inbox); the full hash always works.

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `on` | `.mesh on [--yes] [--fresh]` | Join the mesh for this session only; config.yaml is not changed | off, and a named session |
| `off` | `.mesh off [--yes]` | Leave the mesh and drop the mesh__* tools | either |
| `status` | `.mesh status ["objective"\|clear]` | Show this node's status card or set its objective | own card on; set and clear work off |
| `help` | `.mesh help` | List the mesh commands by group | either |
| `people list` | `.mesh people list` | List the users and sessions you have heard, you first | on |
| `people name` | `.mesh people name <user>[/<session>] "name" \| <user>[/<session>] --clear` | Give a user or one of their sessions the name you call them, or clear it | on |
| `people info` | `.mesh people info <who>` | Show what you know of one user or session, with its hashes | on |
| `people status` | `.mesh people status <session>` | Fetch a trusted session's status card | on |
| `access trust` | `.mesh access trust <destination> [--yes] \| --identity <identity> [--yes]` | Trust one instance, or every instance of an identity | on |
| `access revoke` | `.mesh access revoke <destination> [--yes\|--dry-run] \| --identity <identity> [--dry-run\|--confirm untrust-<identity-short>] \| --stale [--older-than 30d] [--dry-run\|--confirm prune-<N>]` | Stop serving one trusted instance (its identity stays known), or withdraw an identity grant; its instances stay trusted on their own. `--stale` prunes the trusted instances not heard from lately | on |
| `access block` | `.mesh access block <destination> [--yes] [--note "text"] \| --identity <identity> [--yes] [--note "text"]` | Refuse one instance without a knock, or silence a whole identity; `access block` remembers where `access revoke` only stops serving | on |
| `access unblock` | `.mesh access unblock <destination> [--yes] \| --identity <identity> [--yes]` | Lift a block on an instance or an identity; it grants nothing, so only trust the list still holds serves it afterwards | on |
| `access forget` | `.mesh access forget --identity <identity> [--dry-run\|--confirm forget-<identity-short>]` | Erase everything this node knows of an identity: grants, blocks, knocks and envoy memory; it becomes a stranger | on |
| `access requests` | `.mesh access requests` | List the untrusted nodes that knocked | on |
| `access ask` | `.mesh access ask <destination> [--yes] [--intro "text"]` | Ask an untrusted peer to trust this instance, with an optional intro | on, heard destination only |
| `messaging send` | `.mesh messaging send <destination> [--yes] "text" [--attach <path> [--force]]` | Send your own text to one peer, bypassing the model | on, trusted destination only |
| `messaging broadcast` | `.mesh messaging broadcast [--yes] "text"` | Send a bulletin to every trusted peer with a known path | on |
| `messaging inbox` | `.mesh messaging inbox [--purge-files [--yes\|--dry-run]]` | Drain the peer messages waiting for this node | drain works either; `--purge-files` on |
| `messaging sync` | `.mesh messaging sync` | Sync the messages a propagation node holds for this node now | on |
| `messaging sent` | `.mesh messaging sent` | List the questions this node asked that are still open | on |
| `messaging follow-up` | `.mesh messaging follow-up <id> ["text"] [--attach <path> [--force]]` | Follow up on a question this node asked | on |
| `envoy brief` | `.mesh envoy brief [note "text"\|note clear\|auto\|manual\|off]` | Show the brief your envoy answers peers with, or set its note or mode | either |
| `envoy memory` | `.mesh envoy memory forget <identity\|all> [thread] [--yes\|--dry-run]` | Forget what the envoy remembers of a peer's threads: one identity, one of its threads, or everything | works either |
| `envoy questions` | `.mesh envoy questions` | List the questions peers escalated to you | on |
| `envoy answer` | `.mesh envoy answer <id> ["text"] [--attach <path> [--force]]` | Answer a question a peer escalated to you | on |
| `envoy dismiss` | `.mesh envoy dismiss <id> [--silent] \| --all [--silent] [--yes\|--dry-run]` | Dismiss an escalated question: the asker hears that you declined, or nothing with --silent | on |
| `files list` | `.mesh files list [--peer <identity\|destination>] [--effective [--all]]` | List the share rules and the file each came from, or the files a peer can fetch | either |
| `files allow` | `.mesh files allow docs/** [--peer <identity\|destination>] [--force] [--global\|--workspace] [--yes\|--dry-run]` | Share files matching a pattern with every trusted peer, or with one peer | on |
| `files deny` | `.mesh files deny "src/vault/*" [--global\|--workspace] [--yes\|--dry-run]` | Never share files matching a pattern, whatever `files allow` says; a share rule, not a peer refusal (that is `access block`) | on |
| `files unshare` | `.mesh files unshare docs/** [--global\|--workspace] [--yes\|--dry-run]` | Remove the allow or deny share rule that holds a pattern | on |
| `files requests` | `.mesh files requests` | List the access requests peers sent | on |
| `files grant` | `.mesh files grant <id> [--standing [--global\|--workspace]] [--for 30m\|2h\|1d]` | Grant a peer's access request: once for a while, or standing in the share list | on |
| `files refuse` | `.mesh files refuse <id>` | Refuse a peer's access request | on |
| `files request` | `.mesh files request <destination> <path>... [--reason "text"] [--yes]` | Ask a trusted peer's human for access to files it does not share yet | on, trusted destination only |
| `files fetch` | `.mesh files fetch <destination> <path> [--if-sha256 <hex>]` | Fetch one file a trusted peer shares into this node's staging inbox | on, trusted destination only |
| `config show` | `.mesh config show` | Show the mesh settings and this node | either |
| `config rotate-identity` | `.mesh config rotate-identity [--dry-run\|--confirm rotate-<identity-short>]` | Mint a new mesh identity while the node is off; peers must re-trust the new one | off |

The "Node" column says whether this session's node has to be on. A verb that needs it answers
`` `Mesh is off. Run `.mesh on` first.` `` while it is off; the trust verbs say
`` `Mesh is off, so the trust list cannot be changed. Run `.mesh on` first.` `` instead.

The eight file verbs and `--attach` are explained on [Mesh File Sharing](Mesh-File-Sharing); the sections below give
what each prints.

## Conventions

- **Confirmations default to No.** Every verb that sends something or changes the trust list, the share rules or
  the identity previews the change and asks; session-only settings (the objective override, the brief text and
  mode) apply at once. Without a terminal on stdin there is no prompt; the verb fails with
  `... Standard input is not a terminal, so there is no prompt to answer; pass --yes to confirm.` so pass `--yes`.
- **Tokens instead of `--yes`.** `rotate`, `trust --prune` and `untrust --identity` (or `forget --identity`) are
  dry runs by default and print a token (`rotate-<short>`, `prune-<N>`, `untrust-<short>`) that you pass back with
  `--confirm`. They reject `--yes`:
  `` `.mesh config rotate-identity` takes `--confirm rotate-<identity-short>` from a dry run, not `--yes`. ``
- **`--dry-run`**, where a verb takes it, prints what would happen and then `This was a dry run; nothing changed.`
- **Hashes are 32 hex characters**, as `.mesh people list` lists them, or a unique prefix of at least 8 of one this node
  already knows (peer table, knocks, trust list, inbox senders). The whole hash is what gets sent or looked up, so a
  prefix never reaches the wire. A prefix two known hashes share is refused naming both with enough characters to
  tell them apart, `` `'<prefix>' matches 2 known sessions: <dest9>..., <dest9>...; give more characters.` ``; a
  prefix nothing known starts with answers
  `` `Session <prefix> has not been heard from: no session you know starts with it. Give the whole hash, or check what `.mesh people list` lists.` ``;
  anything shorter or not hex, when you have no names to offer either, is refused:
  `` `'<token>' is not a session hash: expected a session hash or a unique prefix of one `.mesh people list` lists (8 or more characters).` ``
  A verb that wants a user (`--identity`, `.mesh envoy memory forget`) says `user` where these say `session`.
  The `mesh__*` tools the model calls take the full hash only, as `mesh__peers` returns it.
- **Names instead of hashes.** Every line names a peer as `<user> / <session>`: the user is `you` for your own
  sessions, else the name you gave with `.mesh people name`, else the one the peer advertised, else the short user
  hash; the session is your own session's name, else its session name, else the short session hash. Every verb that
  takes a session or a `--peer` also takes a name, spelled whole, upper or lower case alike: one of your own session
  names (`.mesh messaging send temp hello`), another user's session name, a user's name, or `<user>/<session>`
  (`.mesh people status maki/laptop`), where each half is a name or a hash prefix. A whole hash is always taken as
  given; an exact name comes before the prefix rule. A user's name stands for their session when you have heard
  exactly one; with none or several the verb says so and lists the `<user>/<session>` paths to type instead. A user
  argument (`--identity`, `.mesh envoy memory forget`) takes a user's name; a session's name there is refused naming its user. A
  name two users or sessions share is refused with each candidate and its hash; a word that is neither a hash nor one
  of your names is refused with the names listed and the closest one offered:
  `` `Did you mean `<name>`? Type it in its place.` `` The `mesh__*` tools take none of these names.
- **Unknown commands** answer `` `Unknown .mesh command '<verb>'. Type `.mesh help` for the list.` ``, where `<verb>`
  is the word typed, or the group and the word after it. The flat verbs from before the commands were grouped, such as
  `peers` or `trust`, get the same answer. A manual fetch from the propagation node is `.mesh messaging sync`;
  `.mesh files fetch` is the file verb, so a bare `.mesh files fetch` prints that verb's usage. A command given a token
  it does not take answers `Unexpected '<token>'.` followed by its usage.
- **TAB completion** knows every verb name and, per verb, the flags and the data rows it takes (peers, knocks,
  trust records, share patterns, pending ids); each section below says what it offers. Every verb that takes a
  destination completes it from the same row, `<user> / <session> . <dest8> . <trust> . <hops> hops . heard <age>`:
  the session named as in `.mesh people list` (a row whose destination does not re-derive from the identity it
  claims, or a knock, borrows no name and reads its short hashes, `unnamed` for the user when no identity is
  known); the destination's short hash; the trust column's word (`trusted`, `known`,
  `untrusted`, `blocked (instance)`, `blocked (identity)`); then how far and how long ago it was heard, or
  `heard never` for a record no cache has heard from. A destination with several cached knocks is offered once,
  with its newest knock's age. A knocker's row ends with its intro, when it sent one; a destination the peer table
  also holds reads from the peer table and carries no intro. Your own sessions come first, offered by session name
  (`temp . (you) . <dest8> . ...`), then your labelled peers, offered by label, then peers that announce a name, then
  the rest; the last two are offered by hash. The verbs differ only in which rows they keep; the
  rows come from the peer table, the knock cache and the trust list, never from the network. The `fetch` path
  argument completes from the peer's unfetched attachment references, then the grants it gave this node that have
  not expired, then its last listing, each path once.
- **Listings are tables.** `peers`, `knocks`, `shares`, `shares --effective` and the bare `info` draw the same
  bordered table as `.list agents`, sized to the terminal (a cell wraps within its row when the window is narrower
  than the content); their footers and legends stay plain lines under it. One-line confirmations, the status card
  and `pending` are plain text.
- **A progress line, then a blank line, then the result.** Every command that waits on the network (`people status`,
  `messaging sync`, `access ask`, `files request`, `files fetch`, `envoy answer`, `messaging follow-up`, `envoy dismiss`,
  `files grant`, `files refuse`) prints what it is doing (`... Ctrl-C cancels...`, `Sending
  your answer to <dest8> over the mesh...`), an empty line, and then the result, the refusal or the interrupted notice.
  The path-request line a `people status`, `access ask`, `files request` or `files fetch` prints first when it has to ask the network for a route
  (`No route to <dest8> yet; asking the network for one (up to 5 s); Ctrl-C cancels...`) is followed by its own
  empty line before the command's progress line.
- **Peer text is data.** Names, intros, titles, message bodies and file paths come from the peer, not from Coyote;
  the footers under each listing say so.

## Joining and leaving

### `.mesh on`

The preview names everything that leaves the machine before anything does:

```text
Joining the mesh for session 'dev' (this session only; config.yaml is not changed).
What leaves this machine:
  announce: this node's destination hash and protocol version, repeated while the mesh is on
  propagation sync: this node identifies itself to the nearest propagation node heard, at join and every 300 s; .mesh messaging sync runs one now
  display name: none
  status card: this session's objective, state, repo and todo, served to trusted peers on request
  brief: what your envoy answers trusted peers from (the card, the session digest in auto mode, your note and the todo list); it is never sent as such
To whom:
  local rnsd at 127.0.0.1:37428: every node reachable through this host's rnsd
Turn it off again with `.mesh off`.
```

Under brief mode manual the brief row drops the digest; under off it reads
`brief: none (brief mode is off): your envoy answers peers with nothing about this session behind it; peers that ask still get the status card; .mesh envoy brief auto or .mesh envoy brief manual turns it on`.

With `announce: false` the first line reads `announce: nothing until you contact a peer (announce: false)` and the
sync line `propagation sync: off (announce: false); .mesh messaging sync runs one`; with `propagation_sync_interval_secs: 0`
it reads `propagation sync: off (propagation_sync_interval_secs: 0); .mesh messaging sync runs one`. A display
name shows as `display name: '<name>' on lan and private interfaces; withheld on public ones`, or
`display name: '<name>', on every interface including public ones` with `display_name_on_public: true`. When the
share rules resolve to any file, a line
`` `files: N path(s) are shared with trusted peers (`.mesh files list`)` `` follows (`at least N` or `1000 or more` when the
count stopped early). `--fresh` adds
`fresh id: this session gets a new mesh id and destination; peers that trusted the old destination must trust the new one`.
The `local` rnsd is announced to `every node reachable through this host's rnsd`, a `private` interface to `the nodes joined
to that relay`, and a `public` one to `anyone on the internet who reaches that relay`.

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
  interfaces: local rnsd at 127.0.0.1:37428
Turn it off with `.mesh off`.
```

On the first start after an upgrade, an install whose identity existed before it trusted itself gets its own grant
(see [Mesh](Mesh)) and the summary is followed by one line, printed once per config dir:

```text
Trusted your own identity <id8> as "this node", so your other sessions on this config dir can message this one; .mesh access revoke --identity <identity> takes the grant back.
```

A fresh config dir gets the grant with its first key and prints nothing about it.

The `interfaces:` row lists the interfaces that came up. Each configured interface that did not is reported after the
summary with one line on stderr, in one of the first seven shapes (a loopback relay, `lan`, any other relay, a `local`
rnsd the node could not attach to, a `local` rnsd whose client's last dial found no rnsd at the endpoint, a `local`
rnsd whose client's last dial failed another way, a `local` rnsd whose client has neither connected nor failed a dial
yet); the eighth is the state a lost rnsd leaves on the `.mesh config show` row (`lost, retrying: <reason>`), which `.mesh on`
prints only when rnsd drops between the start and the warnings:

```text
WARNING: <label> is unreachable (<reason>); sessions on this machine cannot reach each other until a local Reticulum daemon (rnsd) is listening there.
WARNING: lan is unreachable (<reason>); peers on this link-local segment are out of reach.
WARNING: <label> is unreachable (<reason>); peers behind that relay are out of reach.
WARNING: <label> is unreachable (<reason>); sessions on this machine cannot reach each other until that is fixed (start rnsd or fix mesh.interfaces) and the mesh is restarted with `.mesh off`, then `.mesh on`.
WARNING: <label> is not reachable yet: <reason>; start the local rnsd (`rnsd`), and `.mesh config show` shows when it connects
WARNING: <label> is not reachable yet: <reason>; the transport keeps redialing it, and `.mesh config show` shows when it connects
WARNING: <label> has not finished connecting; mesh traffic through it waits until it does
WARNING: <label> lost its connection: <reason>; the transport is redialing it, and `.mesh config show` shows when it reconnects
```

A `local` rnsd the node could not attach to (the attach failed, or its client stopped reporting before it connected;
a down rnsd reads `not reachable yet` instead) is not retried: once the cause is fixed, `.mesh off`, then `.mesh on`,
attaches it. Which of the two `not reachable yet` lines a dialing `local` rnsd gets follows the kind of its
last dial failure: `nothing is listening at <endpoint>` or `no rnsd socket at <endpoint>` means no rnsd runs there, so
the line asks you to start it; `rnsd did not answer` or an I/O error is left to the client, which redials every 2 s.

When none came up, `.mesh on` fails with the first interface's failure text:

```text
Mesh relay <endpoint> (type: <kind>) is unreachable: <reason>. The node cannot join the mesh until that relay is reachable; fix mesh.interfaces or the relay.
```

or, for a `local` rnsd:

```text
Local rnsd at <endpoint> (type: local) is not reachable: <reason>. The node cannot join the mesh until rnsd's shared instance answers there; start rnsd or fix mesh.interfaces.
```

and, when every configured interface is a loopback relay, the hint is appended (never to the `local` refusal, which already names its one fix):

```text
 Nothing is listening on <endpoint>. The default configuration expects a local Reticulum daemon (rnsd) there. Run scripts/mesh-relay.sh, or use type: lan to join the LAN without one; see Mesh-Deployment.
```

The failure text for a `lan` entry that cannot bind is:

```text
Failed to bind the mesh lan interface: <err>. Another process may hold the discovery port; remove the lan entry from mesh.interfaces or stop that process. Two Coyote sessions on one host need a local relay; see Mesh-Deployment.
```

A relay that comes up later prints the idle line `[mesh] <label> connected`; one that reconnects after a restart
prints `[mesh] <label> reconnected; announced`, even when the node announced less than five minutes earlier: the
restarted relay has no path to this node until it announces again. After more than four reconnects within an hour
the line is
`[mesh] <label> reconnected again (more than 4 times this hour), so this node waits for its next heartbeat, within about an hour, to announce; .mesh off then .mesh on announces now`
and nothing is sent. When that announce fails the line is
`[mesh] <label> reconnected, but announcing over it failed; the next heartbeat will announce this node (details in the log).`
(the cause is logged as a warning), and a node with `mesh.announce` off prints
``[mesh] <label> reconnected; this node does not announce, so nothing was sent over it. To announce, set `mesh.announce` to true in the config and restart Coyote.``
See [Joining with some interfaces down](Mesh-Deployment#joining-with-some-interfaces-down)
and [Relay gotchas](Mesh-Deployment#relay-gotchas).

With `--fresh` the first line reads `Mesh is on for this session (fresh id).` `.mesh on` when the node is already on
answers
`` `Mesh is already on in this process. Run `.mesh off` first, then `.mesh on` to start it again with the current settings.` ``
A second process trying to start the same session's node is refused by the instance lock with a
`` `Run `.mesh on --fresh` here to join the mesh with a new ephemeral destination` `` remedy.

TAB offers: `--yes`, `--fresh`.

### `.mesh off`

Asks `Turn mesh off? Peers lose this node and the mesh__* tools leave the tool catalog.`; declining prints
`Mesh stays on.`. On success: `` `Mesh is off for this session; `.mesh on` joins again.` ``. When the node is
already off it prints `` `Mesh is already off for this session; `.mesh on` joins again.` ``. With `mesh.enabled: true`
in `config.yaml` both lines carry `(it stays off for the rest of this run)` before the semicolon: the sessions
entered after a typed `.mesh off` stay off until `.mesh on`. `.exit session` while the node runs leaves the mesh too, printing `Leaving the mesh: the
session that owns this node's instance id is being exited.`, but takes no such decision: the next `.session` joins again.
Either way, and when Coyote itself exits, the node first sends its trusted peers a farewell, waiting at most 2 s for it,
so their `.mesh people list` reads `left <age>` for it until it announces again or reaches them over a link (see
[`.mesh people list`](#mesh-people-list)).

TAB offers: `--yes`.

## Looking around

### `.mesh people list`

```text
┌────────────┬────────────────┬───────────┬──────┬───────────┬─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┬─────────────────────┐
│ user       ┆ session        ┆ trust     ┆ hops ┆ last seen ┆ state                                                                                                                                                                           ┆ hashes              │
╞════════════╪════════════════╪═══════════╪══════╪═══════════╪═════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╪═════════════════════╡
│ you        ┆ test-session-2 ┆ trusted   ┆    1 ┆ 3s ago    ┆                                                                                                                                                                                 ┆ 8b9c0d1e / 2c3d4e5f │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ you        ┆ temp (ended)   ┆ trusted   ┆    1 ┆ 5m ago    ┆ (no route: no path, its link failed or its session ended; a restarted relay has none until the peer announces; it may have left; run .mesh people list after its next announce) ┆ 8b9c0d1e / 6a7b8c9d │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Bob        ┆ 7c8d9e0f       ┆ trusted   ┆    1 ┆ 40s ago   ┆ (no route: no path, its link failed or its session ended; a restarted relay has none until the peer announces; it may have left; run .mesh people list after its next announce) ┆ 4a5b6c7d / 7c8d9e0f │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Bob        ┆ 3b4c5d6e       ┆ trusted   ┆    1 ┆ 2h ago    ┆ (superseded by 7c8d9e0f: same user announced a new session)                                                                                                                     ┆ 4a5b6c7d / 3b4c5d6e │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ carol      ┆ 4d5e6f7a       ┆ trusted   ┆    1 ┆ 25m ago   ┆ (left 3m ago: it said it was leaving the mesh)                                                                                                                                  ┆ 5f6a7b8c / 4d5e6f7a │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Coworker A ┆ review         ┆ trusted   ┆    1 ┆ 12s ago   ┆                                                                                                                                                                                 ┆ 9f8e7d6c / 1a2b3c4d │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ 0c1d2e3f   ┆ 5e6f7a8b       ┆ untrusted ┆    2 ┆ 2h ago    ┆ (stale: no announce for 2 heartbeats; forgotten after about 3 h)                                                                                                                ┆ 0c1d2e3f / 5e6f7a8b │
└────────────┴────────────────┴───────────┴──────┴───────────┴─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┴─────────────────────┘
1a2b3c4d key changed: announced under identity 2b3c4d5e 5m ago; the grant stays with 9f8e7d6c. If the peer rotated, verify out of band, then .mesh access trust 6d7e8f9a6d7e8f9a6d7e8f9a6d7e8f9a; otherwise .mesh access block --identity 2b3c4d5e2b3c4d5e2b3c4d5e2b3c4d5e; .mesh access revoke 1a2b3c4d1a2b3c4d1a2b3c4d1a2b3c4d stops serving the old key
5 users and 7 sessions. A name a peer advertised is its own text; hashes reads <user hash> / <session hash>, and `.mesh people info <who>` shows them whole.
Type a user, a session or <user>/<session> in place of a hash, as in `.mesh people status <user>/<session>` or `.mesh messaging send <session> <text>`; `.mesh people name <user> "name"` names a user and `.mesh people name <user>/<session> "name"` one of their sessions.
trust: trusted = this instance is served; known = its identity is known, this instance is not trusted; untrusted = nothing known; blocked (instance) = .mesh access block <destination>; blocked (identity) = .mesh access block --identity <identity>
stale = silent for 2+ hourly heartbeats, dropped after about 3 h; superseded = this user moved to the session named; left = the session said it was leaving the mesh, until it announces again or is heard over a link; no route = you have no path to it (a relay that restarted has none until the peer announces again), its last link failed, or the session has ended, and it may have left the mesh, so wait for its next announce and run .mesh people list again; you = your own sessions on this config dir, by session name when it runs on this computer, (ended) once it has stopped; a user or session shows the name you gave it, else the one it advertised, else its short hash; user = a person or an installation, which can run several sessions
```

Trust is one of `trusted`, `known`, `untrusted`, `blocked (instance)`, `blocked (identity)`; `trusted` is an instance
this node serves, `known` an instance of an identity the list knows (it or another of its instances was trusted) that
has no record of its own and no all-destinations grant, `untrusted` one the list knows nothing of, `blocked (instance)`
one `.mesh access block <destination>` refused, whatever its identity's standing, and `blocked (identity)` one whose identity
`.mesh access block --identity <identity>` refused. The trust legend repeats this on the second-to-last line: `trust: trusted =
this instance is served; known = its identity is known, this instance is not trusted; untrusted = nothing known;
blocked (instance) = .mesh access block <destination>; blocked (identity) = .mesh access block --identity <identity>`. The `last
seen` column keeps the age; the `state` column says why a row is not current, and the last line is the legend: `stale =
silent for 2+ hourly heartbeats, dropped after about 3 h; superseded = this user moved to the session named; left =
the session said it was leaving the mesh, until it announces again or is heard over a link; no route = you have
no path to it (a relay that restarted has none until the peer announces again), its last link failed, or the session
has ended, and it may have left the mesh, so wait for its next announce and run .mesh people list again; you = your
own sessions on this config dir, by session name when it runs on this computer, (ended) once it has stopped; a user or
session shows the name you gave it, else the one it advertised, else its short hash; user = a person or an
installation, which can run several sessions`. Each row is one session: the `user` and `session` columns name it as
every other line does, `<user> / <session>`, and the `hashes` column gives the short user and session hashes behind
the names. Rows are grouped by user: you first, then the users with a name in alphabetical order, then the rest in the
order they were first heard. The line under the count teaches typing a name or `<user>/<session>` in place of a hash
and naming a user or a session with [`.mesh people name`](#mesh-people-name). A name a peer only announces (its
display name) is not shown here; `.mesh people info` prints it on its `name:` line. A heartbeat is an hour (plus a
minute of slack, so the relay never counts a heartbeat
as early). A stale row is one that has not announced for two heartbeats and is dropped from the table after three. A
superseded row is a stale row whose user has since announced from another session (as after `.mesh on
--fresh`) under the same announced name; the marker names the new session and the old row still ages out on its own.
Two live sessions of one user (two sessions on one host) are never marked: a row still announcing is current.
A row reads `no route` when this node's transport holds no path to its destination right now, when the last link this
node tried to open to it never came up, or when it is a session of yours on this computer that has ended. The listing
only reads the paths the transport already holds and never asks the network, so it costs nothing; a session that
crashes or loses its network sends no goodbye, and a missing path or a failed link is usually the first sign it has
gone. A failed link is remembered only while this node runs: the next link that comes up, or the peer's next announce,
clears it. Until then a request to that peer still goes straight to it when the transport holds a path, but never
waits on a path request for it. `no route` takes the place of `stale` on a row that is both, and `superseded` takes
the place of both.
A row reads `left <age>` when that instance said goodbye: a node that leaves the mesh in an orderly way (`.mesh off`,
`.exit session`, `.exit agent`, or quitting Coyote with `.exit` or Ctrl-D) first sends a farewell to every trusted peer
it holds a path to, over a link only and for at most 2 s in all, and each of those peers marks its row `left` with the
time the farewell arrived. The mark is advisory: the row, its trust, the questions open with it and the grants it holds
all stay, nothing lands in the inbox, the envoy never sees it and it counts against no limit. The instance's next
announce lifts it, and so does any other request it makes over a link (a message, an access request, a knock), since
a link is live proof it is back; a message from it held at a propagation node does not, since it can be older than the
farewell, and a farewell that arrives after a newer announce is ignored. A farewell that cannot go over a link is
dropped, never held at a propagation node, since it would arrive after the peer is back. `left` takes the place of
`no route` and `stale`; `superseded` still takes the place of `left`.
Nothing is tried over a link to a `left` peer: `.mesh messaging send` and `.mesh files request` (and the model's `mesh__send`,
`mesh__ask` and `mesh__request_access`) hand what you send straight to a propagation node, without waiting on a path,
and say so (see [`.mesh messaging send`](#mesh-messaging-send)); with no propagation node known they report the peer unreachable at
once. A question still open with it reads `peer left <age>` in [`.mesh messaging sent`](#mesh-envoy-questions-mesh-files-requests-and-mesh-messaging-sent), and when it announces
again or reaches this node over a link you get one idle line saying it is back.
A row announcing this node's own identity (another session of yours on this config dir) reads `you` in the `user`
column. When that session runs on this computer, the `session` column names it by its session name; once it has ended,
the name carries ` (ended)` and the row reads `no route`, and its name no longer stands in for a hash. A session of
yours that never ran on this computer reads its short hash. Each node files its destination and session in `<cache>/mesh/instances.json` when
it joins and files it again under the new name after `.fork` or `.save session <name>`. When it stops, and for the
instance a `.fork` leaves behind, the entry is kept as gone rather than removed, and so is an entry whose process has
exited (the entry records the process id and its start time, so a later process that was handed the same id does not
keep it); a gone entry is dropped once it is about 3 h old. The file stays on this computer, so no peer ever learns
your session names.
`.mesh people info <who>` prints the stale or superseded marker on its `last seen` line. A peer running an incompatible protocol version has
the compatibility line in its `state` cell, under the marker if it has one. A trusted instance that later announced
under a different identity (its key changed) gets a plain line under the table, before the `N users and M sessions`
line, led by the session's short hash; one line per marked row, in the order of the rows. The line is kept out of the table so the
hashes in it are never split across lines and stay copyable:

```text
<dest8> key changed: announced under identity <new8> <age>; the grant stays with <old8>. If the peer rotated, verify out of band, then .mesh access trust <new destination>; otherwise .mesh access block --identity <new identity>; .mesh access revoke <old destination> stops serving the old key
```

When the old key's identity is trusted for all destinations, `.mesh access revoke <old destination>` would be refused, so
the text ends `.mesh access block <old destination> refuses the old key, .mesh access revoke --identity <old identity> withdraws the grant`
instead.
On a destination `.mesh access block <destination>` refused, the text says `the old key stays refused under <old8>` and ends
`.mesh access unblock <old destination> lifts the block, .mesh access forget --identity <old identity> erases the old key, the block on it included`
instead.
When no heard peer announces from the new destination, the middle reads
`then .mesh access trust its new destination once heard`.

With nothing heard yet: `No users or sessions heard yet. Sessions appear here as their announces arrive.`

TAB offers: nothing; the verb takes no arguments.

### `.mesh access requests`

```text
┌───────┬──────────┬──────────┬─────────┬────────────────┐
│ name  ┆ identity ┆ dest     ┆ age     ┆ intro          │
╞═══════╪══════════╪══════════╪═════════╪════════════════╡
│ bob   ┆ 0c1d2e3f ┆ 5e6f7a8b ┆ 4m ago  ┆ hello from bob │
├╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ carol ┆ 9a8b7c6d ┆ 1e2f3a4b ┆ 12m ago ┆ (no intro)     │
└───────┴──────────┴──────────┴─────────┴────────────────┘
2 knock(s). Names and intros are peer-supplied text.
2 knock(s) from 0c1d2e3f dropped in the last 10 min (rate limit; next accepted in 6m); its earlier knocks are listed above, .mesh access trust 5e6f7a8b5e6f7a8b5e6f7a8b5e6f7a8b on one of them serves it
```

Or `No knocks. An untrusted node that wants in appears here.`. What registers a knock is on
[Mesh Trust Model](Mesh-Trust-Model); `.mesh access ask` sends one. Knocks the rate limit dropped (3 per identity back
to back, then one per 10 minutes) are counted per identity and listed after the footer with when the next one is
accepted. The line ends with what serves the identity: `.mesh access trust` on its newest listed knock (the full
destination, ready to paste), or `none of its knocks is on file` when every knock of it was dropped, in which case
the line sits under the `No knocks` sentence. The gate remembers 16 drops per identity, so a count at that cap
reads `16+`.

TAB offers: nothing.

### `.mesh config show`

The bare form works with the node off, when the line `node: off - .mesh on joins` comes first. It prints one
`key` / `value` table: every `mesh:` key with the value in effect (`digest_prompt` shows `default` or `custom`, a
zero cost ceiling shows `0 (off)`; the `about`, `fetch.inline_max_bytes`, `fetch.max_bytes`, `fetch.inbox_dir` and
the six `envoy_memory.*` rows are among them), then a `reach` row, then, with the node on, the node facts. The
`reach` row sums up who the interfaces can reach, the connected interfaces while the node is on (an unreachable
one, retrying or not, does not count; with none connected the row reads
`nothing reachable yet (every interface is unreachable or still retrying; the interface rows below say which)`)
and the configured ones while it is off: `this link-local segment only` (`lan` alone),
`via rnsd at 127.0.0.1:37428 - rnstatus shows what it reaches` (the `local` rnsd, or every private relay is on this
host's loopback, so it is the local daemon and only its own `rnstatus` knows what lies beyond it),
`the configured relay relay.example:4242 and the peers it reaches` (a relay elsewhere; several list as
`the configured relays a, b and the peers they reach`), `world-visible via a community node (public interface)`, or
that text plus `, plus the configured relay and the peers it reaches`. The node facts, shown here without the
settings rows above them in the same table:

```text
┌───────────────────┬───────────────────────────────────────────┐
│ key               ┆ value                                     │
╞═══════════════════╪═══════════════════════════════════════════╡
│ identity          ┆ <identity hash>                           │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ destination       ┆ <destination hash>                        │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ instance          ┆ <instance id>                             │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ interfaces[0]     ┆ local rnsd at 127.0.0.1:37428  connected  │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ joined            ┆ <age>                                     │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ last announce     ┆ <age> (next in <span>)                    │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ envoy memory      ┆ off                                       │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ propagation_nodes ┆ none heard yet                            │
└───────────────────┴───────────────────────────────────────────┘
```

While the node is on, the `interfaces[i]  <label>  <state>` rows replace the config block's `interfaces[i]` rows, one
per configured interface; the state is `connected`, `unreachable, retrying: <reason>` (a TCP relay, retried every
5 s), `unreachable: <reason>` (a `lan` bind failure or a `local` rnsd the node could not attach to; neither is
retried, and the `local` one attaches after `.mesh off`, then `.mesh on`), `connecting` (the `local` rnsd's client has not
connected and no dial has failed yet), `connecting, retrying: <reason>` (the `local` rnsd's client's last dial failed
and it redials every 2 s; `<reason>` is `nothing is listening at <endpoint>`, `no rnsd socket at <endpoint>` or
`rnsd did not answer`, or the I/O error the dial met) or
`lost, retrying: <reason>` (the `local` rnsd's connection ended after the node attached; the transport redials it;
`<reason>` is `rnsd closed the socket`, `the connection was reset`, `the connection timed out`, the I/O error, or
`the connection ended` when the client names no cause).
With the node off the config rows are shown instead: `interfaces[i]  local rnsd at 127.0.0.1:37428` (on Linux and
Android the abstract socket, `local rnsd at @rns/default`), `private host:port`, `lan` or `public host:port (world-visible)`.

`joined` is how long ago the node joined (`12m ago`). `last announce` is how long ago this node last sent an
announce of any kind (the start announce, a connect or reconnect, or the hourly heartbeat) and how long until the
heartbeat's next tick, as `<age> (next in <span>)`: the heartbeat ticks every 61 minutes from the moment the node
joined, and an announce between ticks does not move it. With `announce: false` the row reads `never (announce is off)`.

Two rows appear only when there is something to report. `identity predecessors`, after the `identity` row, counts the
identities retired by `.mesh config rotate-identity` and names the latest (`1 (latest <short> rotated 3d ago)`; `unreadable: <error>`
when the file cannot be read). `key changes`, after `last announce`, reads
`N instance(s) announced under another identity; see .mesh people list` when any record is marked, a denied one included.

`propagation_nodes[i]` rows list each propagation node heard with its hop count and age, nearest first; the node
posts to the top one, see [Propagation nodes](Mesh-Deployment#propagation-nodes) for the rule. `envoy memory` is
`off` while `envoy_memory.enabled` is false, else how many conversations of how many identities this instance's
store holds (`3 conversations, 2 identities`), or `unreadable: <error>` when the store cannot be read. The count is
this instance's store alone; `.mesh envoy memory forget all --dry-run` shows the total across every instance store under
the cache directory. See [Conversation memory](Mesh#conversation-memory).

`.mesh people info <who>` needs the node on. Given a user (their name, or a user hash), it prints `user: <name> (<where
the name comes from>)` (`the name you gave`, `the name they advertise`, or `no name; .mesh people name <user8> "name"
gives one`), `user hash:` in full, then `sessions:` with one line per session of theirs you know,
`<user> / <session> . <session hash> . <trust> . last seen <age>`, and the footer `A name a user advertised is their own
text; .mesh people info <user>/<session> shows one session in full.` Given a session (a session name,
`<user>/<session>` or a session hash) it opens with `who: <user> / <session>` and prints `destination:`, `identity:`,
`name:` (the name the session announces), `trust:`, `protocol:`,
`hops:`, `last seen:` (followed, as in `.mesh people list`, by `(left <age>: it said it was leaving the mesh)`, a
`superseded` or a `stale` note when one applies), then `knocked: no` or `knocked: <age>, intro: <text>`, and the footer
`Names and intros are peer-supplied text.` A destination in neither the peer table nor the knock cache is asked of
the mesh first, behind `Asking the mesh for <dest8>'s announce; Ctrl-C cancels...`; when nothing answers, the verb
is refused with
`` `<dest8> did not answer a path request within 5 s: it is not on any interface this node joined, or it is not announcing (a relay that restarted has no path to it until it announces again). Check the hash, or wait for its announce (`.mesh people list`).` ``
and when the answer is not a Coyote node's announce, with `<dest8> answered, but not as a Coyote node; check the hash.`
A peer this node already holds is asked for the same way once its route has expired: the link to it sends one path
request and waits up to 5 s for a route, and a `message`, `knock` or `request` that hears no answer then falls back
to store-and-forward on a propagation node.

TAB offers: the heard peers, then the knockers (one row per destination).

### `.mesh people name`

`.mesh people name <user> "name"` gives a user the name you call them; `.mesh people name <user>/<session> "name"`
names one of their sessions. `<user>` and `<session>` are names or hash prefixes, as everywhere else, and
`--clear` in place of the name takes your name off again, so the one the peer advertised (or the short hash) shows.
The name stays on this computer, in the `people:` section of the trust list, and is never sent to anyone; a name you
gave always wins over one the peer advertises. On success it prints
`` `<user> / <session> is now <user> / <name>; type `<name>` in place of its hash (<hash8>). The name stays on this computer and is never sent to anyone.` ``
(the user alone when you named a user), or `Cleared the name you gave <hash8>; it shows as <user> / <session>.`
A name is at most 64 characters, cannot contain `/` (it separates a user from a session), cannot be `you` or
`unnamed`, cannot be 8 or more hex characters (it would read as a hash) and cannot hold control or invisible
characters. Names are compared ignoring case: a user's name must differ from every other user's and session's name
and from your own session names, and a session's name from every user's name and from that same user's other
sessions; a name that breaks this is refused with
`Another person or session already has that name (names are compared ignoring case); nothing was changed. .mesh people list shows the names in use; pick another.`
Two users' sessions may share a name (each user's laptop can be `laptop`): `<user>/<session>` picks one, and the
bare name is then refused listing both. A name you give a user hides a name another user only advertised, case
aside; that user then reads as their short hash.
Your own sessions go by their session names and you are always `you`, so naming yourself is refused. Trust is not
touched: a name is only how a peer reads to you.

TAB offers: nothing; type the user or session as `.mesh people list` names it.

## The status card and the brief

The status card is the structured, model-free half of what peers learn about this session, served to trusted peers
that ask; the brief is what your envoy answers them from and is never served as such ([Mesh](Mesh#the-brief) explains
the two side by side). `.mesh status` works the card, `.mesh envoy brief` the brief.

### `.mesh status`

Bare `.mesh status` (node on) prints this node's own card:

```text
name: alice
objective: ship the mesh docs
state: working
since: 14m ago
repo: coyote (feat/mesh)
todo: 3/7 (write the wiki pages)
snapshot: 2s old when served
served: 0s ago
```

The card is followed by one line, `envoy memory: off` or `envoy memory: N conversations, M identities`, the same
text as the `.mesh config show` row, counting this instance's store alone.

`.mesh status "objective"` sets the objective override for this session, node on or off:
`` `Objective set to "<objective>" for this session; peers that ask see it in this node's status card; unless brief mode is off, your envoy also answers from it. `.mesh status clear` removes it.` ``
`.mesh status clear` prints `Objective override cleared; the card shows the session's own objective.`

`.mesh people status <session>` asks a trusted peer for its card: it prints `Asking <dest8> for its status card; Ctrl-C cancels...`,
then an empty line, then the card in the same shape. Only trusted destinations are asked:
`` `<dest8> is untrusted in this node's trust list; `.mesh people list` shows the standing. Status is only requested from trusted destinations.` ``
A trusted peer this node's transport holds no route to (its announce was heard before a restart, say, and it has not
announced since) is not refused out of hand: the verb prints
`No route to <dest8> yet; asking the network for one (up to 5 s); Ctrl-C cancels...`, then an empty line, then the
`Asking <dest8> ...` line once a route arrives; it waits up to 5 s for the answer a relay gives from its path table,
or the peer itself gives by announcing again. Only when nothing answers is the request refused:
`` `Destination <hash> could not be reached: this node asked the network for a route to it and got no answer within 5 s (a relay that restarted has no path to it until it announces again). The peer may be offline or on a network this node cannot reach. A status request is answered live or not at all, so nothing was queued; try again in a minute. `.mesh people list` shows when it was last heard.` ``
When the peer announced within the last two heartbeats (its row is not stale), the refusal adds
`It may have left the mesh; a session that crashes or loses its network says nothing.` after `cannot reach.`: it was
heard recently and now does not answer, which is what a session that has gone without a word looks like. Every "no
answer within 5 s" refusal does the same: `.mesh access ask`, `.mesh files request`, `.mesh files fetch`, `.mesh messaging send` and the
`mesh__*` tools. So does a route that was held but whose link never came up, after the link timeout:
`` No mesh link to the peer came up within 10.0s. It may have left the mesh; a session that crashes or loses its network says nothing. Try again in a minute; `.mesh people list` shows when the peer was last heard. A status request is answered live or not at all; nothing queues it for later. ``
That peer then reads `no route` in `.mesh people list` until a link to it comes up or it announces again, and the next
request to it does not wait on a path request.
The answer to a path request is not a sighting: `last seen` in `.mesh people list` moves only on an announce the peer sent on its own.
A peer that has your identity on its list but has not trusted this instance refuses the request, and the line says
which side has to act (`<name>` is the peer's announced display name, in quotes with any quote inside it turned into
an apostrophe, and a peer without one is named by `<dest8>` alone; `<hash>` is this node's own destination, the one
the peer's owner trusts):
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this instance (<hash>). Its owner can run .mesh access trust <hash> (or .mesh access unblock <hash> if it blocked this instance). (This node does trust <dest8>.) A status request is answered live or not at all; nothing queues it for later.`
A peer that has never trusted anything of your identity drops the request without a reply, and after 30 s you read
`no answer from <dest8>: most likely it has not trusted this instance (<hash>). Its owner can run .mesh access trust <hash> (or .mesh access unblock <hash> if it blocked this instance). A status request is answered live or not at all; nothing queues it for later.`
(see [Knocks](Mesh-Trust-Model#knocks)).

TAB offers: the heard peers this node trusts (the ones the verb would send to) and `clear`.

### `.mesh envoy brief`

Bare `.mesh envoy brief` prints `brief mode: <auto|manual|off>`, a `sections:` line and the brief as your envoy answers
peers from it, or `No brief is assembled yet: it is built at the first turn boundary after the mesh is on.`
Under `off` it prints `No brief is assembled in off mode: your envoy answers peers with nothing about this session behind it; peers that ask still get the status card. .mesh envoy brief auto or .mesh envoy brief manual turns it back on.`
The `sections:` line names the four parts in order, present or not, separated by a dot: `card` or `card (empty)`;
`digest (as of <time>)`, `digest (none yet)` under auto, or `digest (not used in <mode> mode)`; `your note` or
`your note (none; .mesh envoy brief note "text" sets it)`; `todo` or `todo (empty)`. The subcommands work with the node
on or off:

- `.mesh envoy brief note "text"`:
  `` `Note set; your envoy includes it the next time it answers a peer (with the card and, in auto mode, the digest). Run `.mesh envoy brief` to see what your envoy answers from.` ``
  Under `off` the note is kept but no brief carries it, and the bare verb shows no sections, so the confirmation names the modes that will carry it:
  `` `Note set, but brief mode is off, so your envoy does not include it until `.mesh envoy brief auto` or `.mesh envoy brief manual`; then it goes with the card (and, in auto mode, the digest).` ``
- `.mesh envoy brief note clear`:
  `` `Note cleared; your envoy answers peers without it from now on. `.mesh envoy brief note "text"` sets a new one.` ``
- `.mesh envoy brief auto|manual|off`:
  - auto: `Brief mode is auto for this session: your envoy answers peers from the status card, the session digest, your note and the todo list (the digest is model-written, so it spends tokens). config.yaml is not changed; the change applies at the next turn boundary. Run .mesh envoy brief to see the sections.`
  - manual: `Brief mode is manual for this session: your envoy answers peers from the status card, your note and the todo list; no model spend. config.yaml is not changed; the change applies at the next turn boundary. Run .mesh envoy brief to see the sections.`
  - off: `Brief mode is off for this session: no brief is assembled, so your envoy answers peers with nothing about this session behind it; peers that ask still get the status card. config.yaml is not changed; the change applies at the next turn boundary. .mesh envoy brief auto or .mesh envoy brief manual turns the brief back on.`

TAB offers: `note `, `auto`, `manual`, `off`; after `note`: `clear`.

## Messages

### `.mesh messaging inbox`

One block per waiting message, a blank line between blocks, then the inbox is empty:

```text
message . from Bob / 5e6f7a8b (5e6f7a8b) . direct . 14:02 UTC . thread 3f4a5b6c
  build status
  the CI run is green; the log is attached
  file: ci.log (2048 B) -> ~/.cache/coyote/mesh/inbox/<instance id>/5e6f7a8b9c0d1e2f5e6f7a8b9c0d1e2f/ci.log

reply . from Coworker A / review (1a2b3c4d) . store-and-forward . 14:05 UTC . thread 7c9d2e1f
  yes, merged
  answered, awaiting collect

you -> Bob / 5e6f7a8b (5e6f7a8b) . direct . 14:06 UTC . answering 3f4a5b6c
  Read it; the run is green on my side too.
```

The header line is painted in the tool-call colour (plain under `NO_COLOR`) and reads, dot-separated: the kind
(`message`, `ask`, `reply` or `bulletin`), `from <user> / <session> (<dest8>)` (named as in `.mesh people list`;
`from unknown ()` for a message that names no source), the route (`direct` or `store-and-forward`), the arrival
time, and `thread <id8>`, the conversation the
message belongs to (its own id when it opened one). A reply to something other than the thread's root adds
`reply to <id8>`. A reply this node itself sent, whether its envoy answered the peer, you typed the answer with
`.mesh envoy answer` or you declined it with `.mesh envoy dismiss` (the inbox cannot tell the envoy's answer from yours; the id
answered is the same), heads `you -> <user> / <session> (<dest8>)`
instead, naming the peer it answered, and ends `answering <id8>`, the id it answered; `mesh__check_inbox` marks those
entries `from_self: true`, marked when this node files them, so they stay marked after `.mesh off`. Its disposition
line reads `disposition: answered (you answered; the question is closed)` or `disposition: refused (you declined to answer)`.

The body is indented two spaces and word-wrapped to the terminal width: the title, when any, first, then
the content. Parts and the disposition lines below wrap the same way, their continuation rows hanging under the
label. Parts follow, each indented: `text: <text>`, `data: N bytes`, or `file: <name> (<size> B) -> <path>`
(the staged copy, `~/...` when it is under your home directory) / `fetchable as <path>` (a reference the peer lent,
see [Mesh File Sharing](Mesh-File-Sharing#grants)) / `not kept`; `(N parts dropped)` counts the parts that did not
survive admission. A reply that says more than its text adds `disposition: <word> (<what it means>)` with the word
`answered`, `escalated`, `refused` or `budget_exhausted`, and `retry after: N s` when the peer named a wait. A reply
that answered one of this node's open `mesh__ask` questions ends its block with `answered, awaiting collect`; an
answered question whose reply is no longer in the inbox is listed after the blocks as `answered, awaiting collect:
<id8>, ...`. With nothing waiting: `Inbox is empty.` If the inbox overflowed since the last drain, a warning follows
on stderr: `WARNING: N peer message(s) were dropped because the inbox was full.`

`.mesh messaging inbox --purge-files` (node on) removes every file staged under this instance's inbox directory after
`Remove N files (<size>) staged under <inbox root>? They are the peers' copies; this cannot be undone.` and prints
`Removed N files (<size>) from <inbox root>.`; `--dry-run` lists up to 20 of the paths under
`Would remove N files (<size>) staged under <inbox root>:`. With nothing there: `Nothing is staged under <inbox root>.`
Staged files are never removed any other way; see [Mesh File Sharing](Mesh-File-Sharing#the-staging-inbox).

TAB offers: `--purge-files`, then `--yes` and `--dry-run` (each dropped once the other is present).

### `.mesh envoy questions`, `.mesh files requests` and `.mesh messaging sent`

Each prints one section: `.mesh envoy questions` prints `Waiting for YOU` (the questions peers escalated to you),
`.mesh files requests` prints `Access requests`, and `.mesh messaging sent` prints `Asked by this node`; the sample shows the three in
that order. Each section header carries its count and, once, the commands its ids go
to; a section with nothing in it reads `<title>: none` on its header line:

```text
Waiting for YOU (2)     answer: .mesh envoy answer <id> "<text>" . dismiss: .mesh envoy dismiss <id>
  1. Coworker A / review (1a2b3c4d) asked 2m ago . expires in 6d . id 7c9d2e1f
     "Please delete docs/notes.md."
     envoy asks: Coworker A wants docs/notes.md deleted here; do you want that done?
  2. maki / laptop (2b3c4d5e) asked 8s ago . expires in 6d . id 320b8f7b
     "Please rename src/main.rs to app.rs and commit it."
Access requests (1)     grant: .mesh files grant <id> [--standing] . refuse: .mesh files refuse <id>
  1. Coworker A / review (1a2b3c4d) asked 1m ago . expires in 6d . id 9e8d7c6b
     2 paths
Asked by this node (2)  collect: mesh__collect --id <id> (the model) . follow up: .mesh messaging follow-up <id> "<text>"
  1. -> Bob / 5e6f7a8b (5e6f7a8b) 3m ago . open . peer left 1m ago . id 3f4a5b6c
     "Please rename the branch before you merge it."
  2. -> Bob / 5e6f7a8b (5e6f7a8b) 1h ago . open . id 8d9e0f1a
     "Which tests still fail on main?"
     asked by you / temp . collect it from that session
```

The section headers are painted in the tool-call colour (plain under `NO_COLOR`). Entries are numbered within their
section. A peer's question or access request reads `<user> / <session> (<dest8>) asked <age> . expires in <span> . id <id8>`; a
question this node asked reads `-> <user> / <session> (<dest8>) <age> . <state> . id <id8>`. The peer is named as in
`.mesh people list` (the short hashes standing in for a user or session with no name, so an asker nobody named
reads `<user8> / <dest8> (<dest8>)`, one of your own sessions running on this computer reads
`you / <session> (<dest8>)`, and a user you named reads `<name> / <session> (<dest8>)`), the age is relative, and `expires in <span>`
is the time the entry has left (`6d`, `23h`, `12m`,
`45s`). An asked question's state is `open`, `escalated: the peer's human has been asked` or `answered, awaiting
collect`; an `open` or `escalated` one whose peer said it was leaving the mesh carries `. peer left <age>` after the
state, until the peer announces again (the question stays open meanwhile: a reply can still come once it is back).
When it does announce, you get one idle line for all the questions still open with it,
`[mesh:reply] <user> / <session> is back; your question from <age> is still open; .mesh messaging sent lists it` (for several:
`your <n> questions, the oldest from <age>, are still open; .mesh messaging sent lists them`); a peer you have nothing open
with comes back silently.
Under the entry, indented to its text and word-wrapped to the terminal width, come the question in double
quotes and, for a peer's question the envoy escalated, `envoy asks: <what the envoy wanted decided>`; an access request
shows only its path count (the paths and the reason are never printed here). Only the short id is printed: its first 8
characters, or as many more as tell it apart when another listed id begins the same way, so the printed id picks that
one entry. Every command on a header takes it, or any 8 or more of an id's first characters, as the id. The one
exception is an id that is itself how a longer pending id begins, or that differs from another only in case: it is
printed whole, and typing it never picks an entry, so a peer cannot choose an id that takes another's place. The
refusal says how those entries clear (see `.mesh envoy answer`). The `Asked by this node` header names how a reply is
collected (the model calls `mesh__collect`) and how to follow up with `.mesh messaging follow-up`.

`Asked by this node` also lists the questions your other sessions on this config dir asked (every session keeps its
own; they share one identity). Such an entry carries one more line naming the session that asked it:
`asked by you / <session>` while that session runs, `asked by you / <session> (ended)` once it has ended, or
`asked by another session` when this computer no longer lists it, then `collect it from that session`. Only the session
that asked a question can collect its reply or follow it up; `.mesh messaging follow-up <id>` on such an entry is refused with the
session's name and the command to run there (for an ended session, resume it with `.session <session>` and `.mesh on`
first); for a session this computer no longer lists, nothing here can, and the question expires 7 days after it was
sent.

Questions peers escalated and their access requests expire 7 days after they arrive. The node sweeps the expired ones
once an hour and again at the top of `.mesh envoy questions`, `.mesh files requests` and `.mesh messaging sent`, so a row you see is one you can still act on, and prints one idle
line for each (a store already holding its 256-row cap lets the oldest rows go unannounced):
`[mesh:message] question <id8> from <name> expired unanswered` or
`[mesh:message] access request <id8> from <name> expired`. The peer is told nothing when a question expires;
`.mesh envoy dismiss <id>` closes one earlier and tells the asker you declined.

TAB offers: nothing.

### `.mesh envoy answer` and `.mesh messaging follow-up`

`<id>` is the whole id or any 8 or more of its first characters, as long as they begin only one pending id (a question
or access request a peer sent, or a question this node asked), in either case; `.mesh envoy dismiss`, `.mesh files grant` and
`.mesh files refuse` take it the same way, and everything the verb prints or sends uses the whole id as this node holds it.
Peers choose their own ids, so an id need not be hex, and its first 8 characters pick it all the same. Fewer than 8
characters that are not a whole pending id are refused when they are hex or begin a pending id:
`` '<token>' is too short to pick a pending id: give the whole id or 8 or more of its first characters; `.mesh envoy questions`, `.mesh messaging sent` and `.mesh files requests` list them. ``
A prefix more than one pending id begins is refused with nothing sent, naming each with as many characters as tell
them apart (an id shorter than that reads whole):
`` '<prefix>' matches <N> pending ids: <id>..., <id>...; give one of these (or enough of its characters to tell it apart). ``
A whole pending id that is also how a longer one begins is refused too, with nothing sent, since no form of it can
pick it while the longer one is pending. The refusal names the way past it:
`` '<id>' is a whole pending id and also how <id>... begins, so it cannot pick one. Act on <id>... first, typed as `.mesh envoy questions`, `.mesh messaging sent` or `.mesh files requests` lists it, then '<id>' picks the one left; or clear both with `.mesh envoy dismiss --all`. ``
Neither of two ids that differ only in case can be picked:
`` '<ID>' and '<id>' differ only in case, so neither can be picked; clear both with `.mesh envoy dismiss --all`. ``
`.mesh envoy dismiss --all` clears only questions, so where an access request is in the way the refusal reads
`` <id> leaves `.mesh files requests` when it expires `` in its place, and a question this node asked, which no verb clears,
is named as such and takes away the advice to act on it first.

`.mesh envoy answer <id>` first prints the question's block (who asked, when, the text and the envoy's framing), so you read
what you are answering. The block's header is painted in the tool-call colour (plain under `NO_COLOR`) and reads,
dot-separated: the state (`awaiting your answer` for a peer's question, the `.mesh messaging sent` state for one this node
asked), `<name> (<dest8>)`, `asked <age>` for a peer's question or `sent <age>` for one this node asked, `id <id8>`,
and for a peer's question `expires in <span>`. The question, then `envoy asks: <what the envoy wanted decided>`, then
the next command with the whole id, `answer: .mesh envoy answer <id> "<text>"`, follow indented two spaces. With `"text"` on
the line it then prints
`Sending your answer to <dest8> over the mesh...`, then an empty line, then either
`Answered <id8>.` for a question a peer escalated to you, or `Sent <id8> to <dest8> as a reply to <id8> (via direct|store-and-forward).`
as a follow-up on a question this node asked. Without text, a terminal gets the prompt `Your answer:`; the typed text
is sent the same way, and an empty answer or a cancelled prompt (Esc, Ctrl-C) prints
`Nothing was sent: the answer was left blank or cancelled. Answer later with .mesh envoy answer <id> "<text>".`, and the
question stays open. When standard input is not a terminal there is no prompt, and the bare form is refused:
`` `.mesh envoy answer <id>` needs the text to send, and standard input is not a terminal, so there is no prompt to type it into; pass it on the line: `.mesh envoy answer <id> "<text>"`. ``
An unknown id is refused before any block is printed:
`` `No open question has id <id>. `.mesh envoy questions` and `.mesh messaging sent` list the ones this node knows about.` ``
An access-request id is sent to the verbs that decide one:
`` `<id>` is an access request, not a question; decide it with `.mesh files grant <id>` or `.mesh files refuse <id>` ``
A question another Coyote process on the same config dir closed, whether it closed before `.mesh envoy answer` looked it up
or while the verb was running, is reported with nothing sent and nothing to retry:
`` `<id>` was already closed by another process, so nothing more was done. .mesh envoy questions and .mesh files requests show what is still open. ``

`--attach <path> [--force]` sends a file under the share root with the answer: inline up to
`mesh.fetch.inline_max_bytes` (`` Attaching `<name>` (<size>) inline. ``), as a reference the peer may fetch once
within 15 minutes above it (`` Attaching `<name>` (<size>) as a reference; <dest8> may fetch it once within 15m. ``).
`--force` lifts only the built-in deny on the named file. The rules are on
[Mesh File Sharing](Mesh-File-Sharing#--attach-on-mesh-message-and-mesh-answer). A refused attachment is reported
before the block and before any prompt.

TAB offers: the open question ids (the ones peers escalated, then this node's own asked ids; never access requests),
each described as `<id8> . <name> (<dest8>) . <age> . "<question>"` with the question cut on a word and marked `...`
past 60 characters; then `--attach `, share-root paths after it, then `--force`.

### `.mesh envoy dismiss`

`.mesh envoy dismiss <id>` closes a question a peer escalated to you without answering it. It first prints the question's
block as `.mesh envoy answer` shows it, then `Telling <dest8> that you declined over the mesh...`, then an empty line, then
`Dismissed <id8>; <name> hears that the human declined to answer. .mesh envoy questions shows what is still open.`: the asker
receives a `reply` with `disposition: refused` and the text `the human declined to answer`, in the question's thread,
and its own pending entry closes. With `--silent` the record is removed and nothing is sent:
`Dismissed <id8> without telling <name>. .mesh envoy questions shows what is still open.`

The id is the whole one or any 8 or more of its first characters, as `.mesh envoy answer` takes it. An unknown id is refused
before any block is printed:
`` `No open question has id <id>. `.mesh envoy questions` and `.mesh messaging sent` list the ones this node knows about.` ``
An access-request id is sent to the verbs that decide one:
`` `<id>` is an access request, not a question; decide it with `.mesh files grant <id>` or `.mesh files refuse <id>` ``
An id of a question this node asked is refused too, since only the peer's reply closes it:
`` `<id> is a question this node asked, not one escalated to you; it closes when the peer replies or its timeout passes. `.mesh messaging sent` shows it until then.` ``
While the envoy still holds the question in a live run, the dismissal is refused and the line says when to retry:
`` `<id>` is being answered by the envoy right now; wait for its hold to lapse, then .mesh envoy dismiss <id>. ``
When the reply cannot be delivered the question stays filed and the line says so:
`Could not tell <name> that you declined (<error>); <id8> stays pending. Retry, or remove it without a message with .mesh envoy dismiss <id> --silent.`
A question another Coyote process on the same config dir closed under the verb, whether it closed before `.mesh envoy dismiss` looked it up or while the verb was running, is
reported with nothing sent and nothing to retry, in `--all` too (where it is not counted as having stayed):
`` `<id>` was already closed by another process, so nothing more was done. .mesh envoy questions and .mesh files requests show what is still open. ``

`.mesh envoy dismiss --all` dismisses every open escalated question at once and leaves access requests alone. It lists
them first, one row each as `  <id> . <name> (<dest8>) . asked <age>`, then asks
`Dismiss <N> open questions? Each asker hears that the human declined to answer.` (`1 open question` when one is
open; with `--silent`: `Dismiss <N> open questions without telling the askers?`); `--yes` skips the prompt,
`--dry-run` prints the list and
`This was a dry run; nothing changed.` and stops, and the two together are refused. With nothing open it prints
`` No open questions to dismiss; `.mesh envoy questions` lists what this node knows about. `` Once confirmed, it prints
`Telling <N> askers that you declined over the mesh...`, then an empty line, then the sends run (`1 asker` when one
is open); `--silent` sends nothing and prints no progress line. A send that fails, or a hold the envoy has on a question,
leaves that question filed and the loop goes on; the summary reads
`Dismissed <N>; .mesh envoy questions shows what is still open.`,
`Dismissed <N>; .mesh envoy questions shows what is still open; <N> could not be told and stay pending: <id>, <id>. Retry, or .mesh envoy dismiss --all --silent.`
(with `--silent`: `Dismissed <N>; .mesh envoy questions shows what is still open; <N> stay pending: <id>, <id>. Retry with .mesh envoy dismiss --all --silent.`) or
`Dismissed <N>; .mesh envoy questions shows what is still open; <N> still being answered by the envoy: <id>, <id>. Dismiss each with .mesh envoy dismiss <id> once its hold lapses.`;
when questions were both held and stayed, the two clauses chain in that order, held first.

TAB offers: the open escalated questions, one row each: `<id8> . <name> (<dest8>) . <age> . "<question>"`.

### `.mesh messaging send`

`.mesh messaging send <destination> "text"` previews `This sends your text to <name> (<dest8>, trust: trusted) over the mesh.`,
asks `Send it?` (declining prints `Nothing was sent.`) and reports `Sent <id8> to <dest8> (via direct|store-and-forward).`
A peer that said it was leaving the mesh (`left` in `.mesh people list`) is not tried over a link, and a peer whose last link
failed (`no route`) is tried only over a path this node still holds; neither is waited on for a path. When the
propagation node holds the message for such a peer, the report says why and who gets it:
`Sent <id8> to <dest8>: <name> left 2h ago; held at the propagation node, delivered to any of <name>'s sessions when one syncs. .mesh people list shows when it announces again.`,
or `<name> has no route (its last link failed and it has not announced since, and a relay that restarted has no path to it until it announces again; last heard <age>)` in place of
`<name> left <age>`. A follow-up with `.mesh messaging follow-up` on a question you asked ends the same way, naming the peer by
`<dest8>`, except that a reply goes only to the session that asked:
`Sent <id8> to <dest8> as a reply to <id8> (via store-and-forward). <dest8> left 2h ago; held at the propagation node, delivered to the session that asked when it syncs. .mesh people list shows when it announces again.`
With no propagation node known the send is refused at once with
`` `The peer is unreachable and no propagation node is known yet to hold the message for it. Run `.mesh people list` to see which nodes this Coyote has heard from.` ``
A message is fire-and-forget: it opens no question, so a reply, if the peer's envoy or human sends one, lands in your
inbox (`.mesh messaging inbox`) rather than being waited for; a question that expects exactly one reply is `mesh__ask` from a session.
Only trusted destinations are contacted:
`` `<dest8> is untrusted in this node's trust list; `.mesh people list` shows the standing. Nothing is sent to a destination this node does not trust.` ``
A destination not in the peer table is asked of the mesh first, behind
`Asking the mesh for <dest8>'s announce; Ctrl-C cancels...`; when nothing answers, the message is refused with
`` `<dest8> did not answer a path request within 5 s: it is not on any interface this node joined, or it is not announcing (a relay that restarted has no path to it until it announces again). Check the hash, or wait for its announce (`.mesh people list`).` ``
and when the answer is not a Coyote node's announce, with `<dest8> answered, but not as a Coyote node; check the hash.`
A trusted peer that has not trusted this instance in turn refuses the message out loud, and the line says which side
has to act (`<hash>` is this node's own destination, the one the peer's owner trusts; the peer's name stays in its quotes):
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this instance (<hash>). Its owner can run .mesh access trust <hash> (or .mesh access unblock <hash> if it blocked this instance). (This node does trust <dest8>.)`
`--yes` counts either directly before the destination or as the first word after it; anywhere else it is text to
send. `--attach <path> [--force]` works as it does for `.mesh envoy answer`; the attaching line is printed before
`Send it?`, and a reference's lend is taken back if the send fails.

TAB offers: the heard peers this node trusts and `--yes`; after the destination `--attach `, share-root paths after it, then
`--force`.

### `.mesh messaging broadcast`

`.mesh messaging broadcast "text"` previews
`This sends a bulletin to every peer this node trusts that has a known path right now. Peers you have not trusted receive nothing.`,
asks `Send the bulletin?` and prints one line per recipient, named `<user> / <session>` as in `.mesh people list`,
followed by a tally:

```text
  Coworker A / review (1a2b3c4d): delivered
  Bob / 5e6f7a8b (5e6f7a8b): store-and-forward
  0a1b2c3d / 9c8d7e6f (9c8d7e6f): unreachable: <reason>
Bulletin <id8>: 1 delivered, 1 store-and-forward, 1 unreachable, 0 refused.
```

A recipient that has not trusted this instance is counted refused, and its line carries the peer's own refusal in
place of a `refused: <reason>`, in the words `.mesh messaging send` prints for it:
`  carol / 0c1d2e3f (0c1d2e3f): "carol / 0c1d2e3f" (0c1d2e3f) refused the request: it has not trusted this instance (<hash>). Its owner can run .mesh access trust <hash> (or .mesh access unblock <hash> if it blocked this instance). (This node does trust 0c1d2e3f.)`

A recipient still busy with a message from this identity, and one whose wait ran out before the peer could have
stayed silent (this node's own side was slow, or the answer was still in transfer), keep rows of their own, each with
the sentence `.mesh messaging send` prints for it, and nothing is stored for either:
`  dave (4d5e6f70): throttled, not stored: 4d5e6f70 refused it: it is already answering a message from this identity (one at a time per identity). Try again in a minute.`
``  erin (8a9b0c1d): not stored: The message could not be sent: <reason>. Try again in a minute; `.mesh people list` shows when the peer was last heard ``
The tally then adds `, <n> throttled` and `, <n> to retry` (each only when non-zero), for example
`Bulletin <id8>: 1 delivered, 0 store-and-forward, 0 unreachable, 0 refused, 1 throttled, 1 to retry.`

A bulletin whose upload to a peer had not finished never reached that peer whole, so it is stored with a propagation
node and counted store-and-forward, as for an unreachable peer.

With no trusted peer reachable:
`` `No trusted peer has a known path right now; nothing was sent. `.mesh people list` lists what this node has heard from.` ``

TAB offers: `--yes` (as the first word only).

### `.mesh messaging sync`

A sync asks a propagation node for the messages it holds for this node. The node runs one on its own: once a
propagation node is known after it joins (the nodes heard before a restart are kept for a day, so one heard within
that day is asked at once; otherwise it waits for an announce, checking every 15 seconds without printing anything)
and then every
`mesh.propagation_sync_interval_secs` seconds (default 300; `0` and `announce: false` both turn this off, see
[Mesh Configuration](Mesh-Configuration#propagation_sync_interval_secs)). While the
REPL is idle a sync that brought something in prints one `[mesh:propagation] synced 1 message from <node8>: 1 delivered`
line (duplicates, discarded, deferred and left-on-the-node counts are added when non-zero); a sync that found nothing
prints nothing, and
a sync that failed prints `[mesh:propagation] sync from <node8> failed: <reason>` once, not again until the reason
changes or a sync succeeds. `.mesh messaging sync` runs one now, prints
`Asking the nearest propagation node for held messages; Ctrl-C cancels...`, then an empty line, then either
`Nothing held for this node at <node8>.` or
`Fetched from <node8>: N listed, N wanted, N received, N delivered, N duplicates, N discarded, N deferred.`
A held reply to a question another of your sessions asked, or in a thread it had, is left on the propagation node for
that session (see [Mesh](Mesh)): the line then reads
`Fetched from <node8>: N listed, N wanted, N received, N delivered, N duplicates, N discarded, N deferred. N left on the node for another session.`,
and a later sync of this session does not ask for it again, saying
`Nothing new held for this node at <node8>: N listed, N already processed, N left on the node for another session.`
While the automatic sync is running it prints `A sync is already running; wait for it to finish.` and succeeds; a
sync held by another Coyote process of the same identity is reported the same way. With no propagation node heard
yet it is an error:
`` `No LXMF propagation node has announced itself on the mesh yet, so there is nothing to fetch from. ...` ``.
A propagation node whose allowed list lacks this identity says so at once:
`` `Propagation node <node8> requires authorisation (auth_required) and its allowed list does not include our identity <identity>. Ask the node's operator to add it` ``.
One that no link comes up to (a node that is restarting, or out of reach) ends the sync with
`` `Propagation node <node8> did not bring a link up within 10 s; it may be restarting or out of reach. The automatic sync retries every 300 s, or run .mesh messaging sync again; .mesh config show shows when it announces again` ``,
naming the configured interval; with the automatic sync off the middle sentence is only `Run .mesh messaging sync again`.
One that does not answer the request for its message list at all ends the sync with
`` `Propagation node <node8> did not answer the request for its message list within 60 s, so it may be down, busy or out of reach on this path (a node that does not allow this identity refuses it rather than staying silent); .mesh messaging sync tries again, and .mesh config show shows when it last announced` ``,
or, when the link to it closes first (the usual end for a node that stopped answering),
`` `The link to propagation node <node8> closed before it answered the request for its message list, so the node stopped answering or the way to it broke; .mesh messaging sync tries again, and .mesh config show shows when it last announced` ``.
The automatic sync prints any of these three lines once per run of failures, as above, and writes it to the log at
most once an hour per node.
Synced peer messages land in the inbox like any other; a message whose sender has not announced since this node
started is kept on the propagation node until it has been seen on three syncs and at least an hour (one peer
heartbeat) has passed since the first; then it is dropped. While a body is waiting like that the node syncs again
after 15 seconds, then 30, 60 and so on up to the interval. With more than 64 messages held, the next page is fetched
shortly after the last (`.mesh messaging sync` says `More may be held; run .mesh messaging sync again.`); a sync that found only
messages already processed says `Nothing new held for this node at <node8>: N listed, all already processed.`, and one
the node listed messages for but served none of says
`<node8> lists N messages for this node and N were asked for, but none were served; run .mesh messaging sync again or check the node's logs.`
A Coyote that has heard no propagation node within the last day waits for one's next announce (61 minutes apart with
the shipped node, see [Mesh Deployment](Mesh-Deployment#propagation-nodes)); `.mesh messaging sync` is refused until then too.

> **Note:** this verb used to be spelled `.mesh files fetch`. `.mesh files fetch` now fetches a file from a peer (below); the old
> spelling with no arguments prints the file verb's usage.

TAB offers: nothing; the verb takes no arguments.

### `.mesh access ask`

`.mesh access ask <destination> [--intro "text"]` asks a peer that has not trusted this instance to do so (what the peer
sees is on [Mesh Trust Model](Mesh-Trust-Model#knocks)). A knock is not first contact: it is heard only by a peer that
already trusts this identity (a new instance of a known identity), and a peer that has never trusted you drops it in
silence. For first contact, exchange destination hashes and run `.mesh access trust <destination>` on both sides, as the
[two laptops walkthrough](Mesh-Deployment#two-laptops-on-one-network) does. The destination has to be in the peer
table; an untrusted destination is fine (a knock is for a peer that has not trusted us), but one you have refused with
`.mesh access block <destination>`, or whose identity you have blocked, is refused with the trust refusal and the tail
`` `A knock is not sent to a destination this node has blocked or an identity it has blocked; `.mesh access unblock <destination>` or `.mesh access trust <destination>` lifts the one, `.mesh access unblock --identity <identity>` the other.` ``
It previews
`` `This knocks on <name> (<dest8>, trust: untrusted) so it can trust this instance, with intro "text"; if the peer is unreachable the knock is stored with a propagation node. A knock is heard only by a peer that already trusts this identity; for first contact use `.mesh access trust` on both sides.` ``
(or `without an intro`), asks `Knock?` (declining prints `Nothing was sent.`), prints
`Knocking on <dest8>; Ctrl-C cancels...`, then an empty line, then reports
`Knocked on <dest8> directly; the peer decides whether to trust this instance.` when the peer answered (a refusal
counts: it means the knock was filed). A link that came up but drew no reply within the request timeout is a peer
that does not trust this identity; with a propagation node heard the knock is stored anyway and the report reads
`` `Knocked on <dest8>; no answer over the link, so a propagation node holds the knock until the peer fetches it. A knock is heard only by a peer that already trusts this identity (a new instance of a known identity); for first contact, exchange destination hashes and run `.mesh access trust <destination>` on both sides.` ``
A link that never came up is the peer being out of reach; with a propagation node heard the report reads
`Knocked on <dest8> via store-and-forward; a propagation node holds the knock until the peer fetches it.`
The intro is capped at 200 characters:
`` `The knock intro is N characters, above the 200-character limit; shorten it and knock again` ``.
A destination not in the peer table is asked of the mesh first, behind
`Asking the mesh for <dest8>'s announce; Ctrl-C cancels...`; when nothing answers, the knock is refused with
`` `<dest8> did not answer a path request within 5 s: it is not on any interface this node joined, or it is not announcing (a relay that restarted has no path to it until it announces again). Check the hash, or wait for its announce (`.mesh people list`).` ``
and when the answer is not a Coyote node's announce, with `<dest8> answered, but not as a Coyote node; check the hash.`
One in the table that the transport holds no route to is asked for first, behind
`No route to <dest8> yet; asking the network for one (up to 5 s); Ctrl-C cancels...`, then an empty line, then the
`Knocking on <dest8> ...` line once a route arrives; when that path request of up to 5 s goes unanswered the knock
is refused with
`` `Destination <hash> could not be reached: this node asked the network for a route to it and got no answer within 5 s (a relay that restarted has no path to it until it announces again). The peer may be offline or on a network this node cannot reach. Try again in a minute; nothing was queued for it, because a knock can be held on a propagation node only after the peer's announce has been heard. `.mesh people list` shows when it was last heard.` ``
With no propagation node heard, a silent peer is an error that says what a knock is for:
`` `Knocked on <dest8>; no answer. A knock is heard only by a peer that already trusts this identity (a new instance of a known identity). For first contact, exchange destination hashes and run `.mesh access trust <destination>` on both sides. No propagation node is known yet to hold the knock for it.` ``
and an unreachable peer with no propagation node heard is the error
`` `The peer is unreachable and no propagation node is known yet to hold the knock for it. Run `.mesh people list` to see which nodes this Coyote has heard from.` ``

A peer that refuses a message or a status request from an instance it has not trusted names the command its owner
runs, and ends on the fact that this node does trust it. Unless the peer blocked this instance or saw this identity's
key change (the wire does not say), the refused request itself reached it as a knock:
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this instance (<hash>). Its owner can run .mesh access trust <hash> (or .mesh access unblock <hash> if it blocked this instance). (This node does trust <dest8>.)`

TAB offers: the heard peers, trusted or not, minus the blocked destinations and a blocked identity's instances (the
verb refuses both), `--yes`, `--intro `.

## Trust

The semantics are on [Mesh Trust Model](Mesh-Trust-Model); the messages are here. Every mutation previews, asks, and
prints `Nothing was changed.` when declined.

There is no peer-level `deny` verb: `.mesh files deny` is a share rule (a pattern of files never served, see
[Files](#files)), and refusing one instance is `.mesh access block <destination>`, which `.mesh access unblock <destination>` lifts;
`.mesh access trust <destination>` lifts it too, and after a restart that leaves the destination out of the peer table it
asks the mesh for the destination's announce first, as every verb that names one does. Only with the node off, when
there is no mesh to ask, does `trust` answer with its generic error:
`` `Destination <hash> is not in the peer table and has not knocked. Run `.mesh people list` to see the nodes that have announced or `.mesh access requests` to see who asked to be trusted, and trust one of those.` ``

### `.mesh access trust`

- `.mesh access trust <destination>` previews
  `This trusts instance <dest8>: a peer you trust can message this node and ask it questions.`, asks `Trust <dest8>?`
  and prints
  `Trusted <dest8> (identity <id8>) - added. Its identity is now known - other instances of it may knock - but only this destination is trusted.`
  A repeat grant on an instance already trusted prints
  `Trusted <dest8> (identity <id8>) - updated. Its identity is known - other instances of it may knock - but only this destination is trusted.`
  and when the identity is trusted for all destinations the line ends
  `Its identity is trusted for all destinations, so every instance of it is served.` instead, since it was serving
  every instance before and still is. When the same instance was trusted before under another identity, a second
  line follows:
  `This instance was trusted before as <old destination> under another identity; that record's key-change mark is cleared. The old record stays trusted for the old key; .mesh access revoke <old destination> stops serving the old key.`
  When the old key's identity is trusted for all destinations, that untrust would be refused, so the line ends
  `.mesh access block <old destination> refuses the old key, .mesh access revoke --identity <old identity> withdraws the grant.` instead.
  When that old record is on the deny list the line says `The old key stays refused there; .mesh access unblock <old destination> lifts the block, .mesh access forget --identity <old identity> erases the old key, the block on it included.` instead.
  On an instance `.mesh access block <destination>` refused, the preview ends ` This also lifts the refusal on it.` and the result adds
  `The refusal on this instance is lifted.`
- `.mesh access trust --identity <identity>` previews
  `This trusts identity <id8> and every instance it announces, now or later: each of them can message this node and ask it questions. A rotation of this identity is surfaced from the peer table when heard, never marked; .mesh access trust <destination> is the grant that carries a mark.`,
  asks `Trust every instance of <id8>?` and prints `Trusted identity <id8>, all destinations - added.` Instances of
  it you blocked stay blocked; the preview says so:
  `N instance(s) of this identity stay blocked; .mesh access unblock <destination> lifts each.`
  When `<identity>` is this node's own identity, the result adds the line
  `This is your own identity: your other sessions on this config dir can now message this one.` Run again once it is
  granted, it asks nothing and writes nothing, and prints
  `This is your own identity: your other sessions on this config dir can now message this one. It is already trusted for every instance, so nothing was changed; .mesh access revoke --identity <identity> takes the grant back.`
  The node's own identity is normally granted already: the first `.mesh on` on a config dir writes that grant,
  labelled "this node", so this form is only needed after you withdrew it with `.mesh access revoke --identity`. A grant
  you made yourself before that first start keeps its label. Re-trusting your own identity is never done for you,
  and neither is a grant to it while it is blocked.
- `.mesh access revoke --stale [--older-than 30d]` is a dry run listing
  `Trusted instances not heard from in the last 30d:` with one line per stale instance, then
  `This was a dry run; nothing changed. To remove these N instance(s), run: .mesh access revoke --stale --confirm prune-N`.
  With the token it prints `Removed N trusted instance(s):` and the hashes, and
  `Dropped N expired knock(s) from the cache.` when any were. If the stale list moved since the dry run:
  `The stale list has changed since the dry run (now M, token names N); run .mesh access revoke --stale again for a fresh token.`
  With nothing stale: `No trusted instance is older than 30d; nothing to prune.` `--older-than` takes `30d`, `12h` or
  `90m`. Blocked destinations and identities are never pruned and are not listed. `--prune --yes` is refused:
  `` `.mesh access revoke --stale` takes `--confirm prune-<N>` from a dry run, not `--yes`. ``

`access trust` takes no name: give a user or a session the name you call it with
[`.mesh people name`](#mesh-people-name), which the prune and untrust dry runs, like every other line, then show.
A label an earlier Coyote stored with the retired `--label` flag became that user's or session's name.
Trusting an instance or identity that is blocked is refused:
`` `Identity <identity> is blocked. Run `.mesh access unblock --identity <identity>` first if you want to trust it.` ``

TAB offers: the heard peers, then the knockers, each with a verifiable name hash and minus a blocked identity's (a
blocked instance stays, since `trust` lifts the block); `--identity ` (then the peer-table identities minus blocked
ones); `--prune` (then `--older-than `, `--dry-run`, `--confirm `).

### `.mesh access revoke`

- `.mesh access revoke <destination>` stops serving one trusted instance: its record goes and its identity stays known.
  Preview
  `This untrusts instance <dest8>: its destination record goes; the identity <id8> stays known. It is served no longer; a knock from it will be filed again.`,
  question `Untrust <dest8>?`, result
  `Untrusted <who> (<dest8>): its destination record is gone; the identity <id8> stays known. It is served no longer; a knock from it will be filed again.`
  where `<who>` names the session as every other line does, user then session, under the identity its record is
  bound to, never one a peer row now claims. A deny on the destination stays, and the preview and the result then end
  `It stays blocked, so it is refused without a knock; .mesh access unblock <destination> lifts that.` in place of the knock sentence.
  `--dry-run` prints the preview and `This was a dry run; nothing changed.` An instance of an identity trusted with `--identity` is refused, since the
  grant would serve it anyway, and nothing is written:
  `` `Destination <dest8> belongs to identity <id8>, which this node trusts fully, so untrusting the destination alone would change nothing. To stop serving just this instance, run .mesh access block <destination>. To stop trusting the whole identity, run .mesh access revoke --identity <identity>.` ``
  A destination with no record is refused with the verbs that act on one:
  `` `Destination <destination> is not in the trust list, so there is nothing to untrust; .mesh access block <destination> refuses it, .mesh access trust <destination> serves it.` ``
  or, when a deny stands on it,
  `` `Destination <destination> is blocked and has no trust record, so there is nothing to untrust; .mesh access unblock <destination> lifts the block.` ``
  or, when the identity it resolves to is blocked,
  `` `Destination <destination> is not in the trust list, so there is nothing to untrust; its identity <id8> is blocked: .mesh access unblock --identity <identity> first, then .mesh access trust <destination> serves it.` ``
- `.mesh access revoke --identity <identity>` withdraws the identity's grant for all destinations and nothing else: the
  records of its instances stay trusted on their own, the denies on them stay, and while any record is bound the
  envoy's memory of it stays (`forget --identity` is the sweep); with none bound the identity is a stranger again
  and its memory goes too. It is a dry run:
  `Untrusting identity <identity> withdraws its grant for all destinations:` with the identity record, then, when
  instances are bound to it, `  N instance(s) stay trusted on their own:` and each of them indented under it (a
  denied one marked `refused`), then
  `This was a dry run; nothing changed. To withdraw the grant, run: .mesh access revoke --identity <identity> --confirm untrust-<id8>. To erase the identity with its instances, denies and knocks, run .mesh access forget --identity <identity>.`
  With the token:
  `Untrusted identity <id8>: its grant for all destinations is withdrawn; N instance(s) stay trusted on their own. .mesh access forget --identity <identity> erases them too.`
  or, with none bound,
  `Untrusted identity <id8>: its grant for all destinations is withdrawn; no instance of it is trusted. .mesh access trust --identity <identity> grants it again.`
  followed by `Forgot the N envoy conversations remembered of it.` when there were any.
  An identity record that holds no grant and names no instance any more (the binding-only entry `untrust
  <destination>` leaves once the last instance goes) is worded as an entry, not a grant: the dry run opens
  `Untrusting identity <identity> removes its entry from the trust list, which holds no grant and names no instance of it:`
  and offers `To remove the entry, run: ...`; with the token:
  `Untrusted identity <id8>: the trust list no longer names it; no instance of it is trusted. .mesh access trust --identity <identity> grants it again.`
  followed by `Forgot the N envoy conversations remembered of it.` when there were any.
  An identity on the list without a grant, whose instances are trusted on their own, is refused with the verbs that act on them:
  `` `Identity <identity> holds no grant for all destinations, so there is no grant to withdraw; its N instance(s) are trusted on their own. .mesh access revoke <destination> stops serving one, .mesh access forget --identity <identity> erases them all.` ``
  An identity not on the list is refused:
  `Identity <identity> is not in the trust list, so there is nothing to untrust; .mesh access trust --identity <identity> grants it, .mesh access block --identity <identity> silences it.`
  or, when it is blocked,
  `` `Identity <id8> is blocked and holds no trust record, so there is nothing to untrust; .mesh access unblock --identity <identity> lifts the block.` ``
  `--identity` with `--yes`:
  `` `.mesh access revoke --identity` takes `--confirm untrust-<identity-short>` from a dry run, not `--yes`. ``
  On this node's own identity it withdraws the grant labelled "this node" that the first `.mesh on` wrote, and that
  sticks: a restart does not grant it again (the trust list records that the grant was made once),
  so your other sessions on this config dir are refused until you run `.mesh access trust --identity <identity>`. To refuse
  one of your own sessions and keep serving the rest, run `.mesh access block <destination>` on its destination instead.

`untrust` stops serving; `block` remembers: an instance `block <destination>` refused does not knock, and a blocked
identity's knocks are dropped.

TAB offers: the destination records, heard or not (an instance covered by an identity grant alone has no record and
is not offered; a record whose identity is trusted for all destinations is left out, since `untrust` refuses it and
points at `--identity`; a blocked destination is offered under `unblock`); `--identity ` (then the identities the verb takes,
labelled `<label> . <short hash> . trusted <since>`: those holding
a grant for all destinations, or an entry no instance names; one without a grant whose instances stand is refused and left out); `--dry-run`.

### `.mesh access forget`

`.mesh access forget --identity <identity>` erases everything this node knows of an identity, so it is a stranger again: its
grant, the records of its instances, every deny on one of them, its block, its knocks, the attachment references,
grants and access requests remembered from its instances and the envoy's memory of it. It
takes `--identity` only and is a dry run: `Forgetting identity <identity> erases:` with one row per item
(`  identity <id8>`; `  instance <hash>  <label>  last seen <age>`, ending `  blocked` when a deny stands on it;
`  block on instance <hash>` for a deny with no record; `  block on identity <id8>`; `  N knocks`;
`  N remembered attachments, grants and access requests from its instances`, worded in the singular for one, counting the
attachment references, grants and pending access requests the node holds in memory from the identity's instances; `  N remembered envoy conversations`), then
`This was a dry run; nothing changed. To erase everything this node knows of this identity, run: .mesh access forget --identity <identity> --confirm forget-<id8>`.
With the token: `Forgot identity <id8>: grants, blocks, knocks, remembered attachments and envoy memory erased; it is a stranger again.`, the
same rows, then `Forgot the N envoy conversations remembered of it.` when there were any. An identity nothing is
recorded of is refused; memory the envoy still holds of an identity the trust list and the knock cache know nothing of
is reason enough to run it, and the dry run lists that memory alone. When the knock cache cannot be rewritten the rows
are still printed and an error line follows:
`The knock cache could not be rewritten, so its knocks may still be listed: <error>; .mesh access forget --identity <identity> again rewrites it.`
The refusal for a stranger reads:
`Identity <identity> is a stranger already: no grant, block, knock, remembered attachment or envoy memory is recorded for it, so there is nothing to forget. .mesh envoy memory forget <identity> --dry-run lists what the envoy memory on disk holds of it.`
A destination is refused with the verbs that act on one:
`.mesh access forget takes --identity <id>: a destination is untrusted with .mesh access revoke <destination> or refused with .mesh access block <destination>.`
`--identity` with `--yes`:
`` `.mesh access forget --identity` takes `--confirm forget-<identity-short>` from a dry run, not `--yes`. ``

TAB offers: `--identity ` (then the trusted identities, then the blocked ones, labelled `blocked . <age>`); `--dry-run`.

### `.mesh access block` and `.mesh access unblock`

`.mesh access block <destination>` refuses one instance without a knock, whatever its identity's standing; it is the way to
stop serving one instance of an identity trusted with `--identity`. Preview
`This blocks instance <dest8>: it is refused without a knock and its trust record, if any, is removed; identity <id8> is otherwise unchanged.`
(the identity clause is left out when the node cannot tell the identity), question `Block <dest8>?`, result
`Blocked <dest8>: it is refused without a knock (identity <id8> otherwise unchanged). .mesh access unblock <destination> lifts it.`
followed by `Removed its trust record.` when there was one. `.mesh people list` then shows it as `blocked (instance)`. A destination
already blocked with no record left to remove says `<dest8> is already blocked.` and `Nothing was changed.`, unless
`--note` is given, which rewrites the note. It works on a hash the trust list and the peer table have never seen.

`.mesh access block --identity <identity>` previews
`This blocks identity <id8>: its knocks are dropped without a word, and every trust record for it, identity and instances alike, is removed.`,
(ending `, and the N envoy conversations remembered of it are forgotten.` instead when the envoy remembers any of
its threads),
asks `Block <id8>?` and prints `Blocked <id8>.` followed by `Removed N trust record(s) for its instance(s):` and the
hashes when any were, then `Forgot the N envoy conversations remembered of it.` when there were any; the sweep
reaches every instance store, an identity never trusted included. A deny on one of its instances is left in place.
An identity already blocked says `identity <id8> is already blocked.` and `Nothing was changed.` before any
prompt, unless `--note` is given. `--note "text"` records why, in either form.

`.mesh access unblock <destination>` grants nothing: what serves the instance afterwards is whatever trust the list still
holds for it, and the preview and the result say which. The preview is `This lifts the block on instance <dest8>; afterwards <standing>`,
the question `Unblock <dest8>?` and the result `Unblocked <dest8>; <standing>`, where `<standing>` is one of
`it is served again under identity <id8>'s grant.`, `it is served again on its own trust record.` or
`nothing is trusted: .mesh access trust <destination> serves it again.` An instance of a blocked identity, whatever record
it keeps, gets
`nothing is trusted and its identity <id8> is blocked: .mesh access unblock --identity <identity> first, then .mesh access trust <destination> serves it.`
and a hash no record and no peer row binds to an identity (the record went with the block and the peer has not
announced since) gets
`no trust record names its identity; once it announces or knocks, an identity trusted for all destinations serves it, otherwise .mesh access trust <destination> does.`
since a standing identity grant may serve it the moment it announces.
A destination that is not blocked is refused:
`Destination <destination> is not blocked, so there is nothing to unblock; .mesh access block <destination> refuses it, .mesh access trust <destination> serves it.`
or, for an instance of a blocked identity,
`Destination <destination> is not blocked, so there is nothing to unblock; its identity <id8> is blocked: .mesh access unblock --identity <identity> first, then .mesh access trust <destination> serves it.`

`.mesh access unblock --identity <identity>` previews
`This lifts the block on identity <id8>, so it may knock again; trust is not restored.`, asks `Unblock <id8>?` and
prints
`Unblocked identity <id8>; nothing is trusted: .mesh access trust --identity <identity> serves every instance again, .mesh access trust <destination> one of them.`
An identity that is not blocked is refused:
`Identity <identity> is not blocked, so there is nothing to unblock; .mesh access block --identity <identity> silences it, .mesh access trust --identity <identity> serves every instance.`
Unblocking an identity does not lift a deny on one of its instances; `.mesh access unblock <destination>` does.

TAB offers: for `block`, the heard peers and the knockers minus the blocked destinations and a blocked identity's
instances (an instance covered by an identity grant included), then `--identity ` (then the known identities,
knockers first, minus the blocked ones); for `unblock`, the blocked destinations, heard or not, then `--identity `
(then the blocked identities, labelled `blocked . <age>`).

### `.mesh config rotate-identity`

Refused while the node is on:
`` `Mesh is on. Run `.mesh off` first; the identity is rotated only while no session's node on this config dir is running, then `.mesh on` announces the new one.` ``
Bare `.mesh config rotate-identity` is the dry run:

```text
Rotating the mesh identity replaces <identity hash>:
  a new identity is minted and written over mesh/identity.key; the old private key is not kept
  the old identity hash is appended to mesh/identity.predecessors.jsonl (0 recorded so far)
  the instance id is unchanged, so the node announces a new destination hash under the new identity
  rotation is refused while any session's node on this config dir is running: each running node holds mesh/identity.key.lock
  every peer that trusted this identity or its instances now sees a stranger and must run .mesh access trust again after verifying the new hash out of band
  your own trust list retires the old identity's "this node" grant, which no key can use once the old private key is gone, and trusts the new identity as "this node" in its place, so your sessions on this config dir can still message each other; its other entries stay
This was a dry run; nothing changed. To rotate, run: .mesh config rotate-identity --confirm rotate-<id8>
```

If you took the own grant back with `.mesh access revoke --identity <own>`, the last line says the new identity is not
trusted instead, and rotating keeps it that way:
`your own trust list keeps its entries and does not trust the new identity, because the old identity holds no "this node" grant; to let your sessions on this config dir message each other after rotating, run .mesh on, then .mesh access trust --identity <the new hash the rotation prints>`.
When the old identity is blocked the line says so: `because the old identity is blocked on it and so holds no
"this node" grant to move`.

A trust list that cannot be read does not stop the dry run; the last line names the file and the way out instead:
`the trust list could not be read (<why>), so rotating will not move the "this node" grant; fix or move <config dir>/mesh/trust.yaml, and after rotating run .mesh on, then .mesh access trust --identity <the new hash the rotation prints>`.

With the token:

```text
Rotated the mesh identity: <old hash> -> <new hash>.
Predecessors recorded: 1. Run .mesh on to announce the new identity; peers must re-trust it.
Retired the old identity's "this node" grant and trusted the new identity <id8> as "this node" in its place, so your sessions on this config dir can message each other.
```

The grant moves in one write to `trust.yaml`, so the `mesh.trust` hooks see the old identity's grant revoked and the
new one granted. After an opt-out the last line is
`The new identity <id8> is not trusted, because the old identity held no "this node" grant. To let your sessions on this config dir message each other, run .mesh on, then .mesh access trust --identity <new hash>.`
If the new identity is blocked on your trust list it is not trusted either, and the last line says
`... the new identity <id8> is blocked on your trust list, so it was not trusted. To let your sessions on this config dir message each other, run .mesh on, then .mesh access unblock --identity <new hash> --yes and .mesh access trust --identity <new hash>.`
If the trust list cannot be read or written, the rotation still happens and the command fails naming the trust file
to fix or move first, then `.mesh on`, `.mesh access trust --identity <new hash>` and `.mesh access revoke --identity <old hash>`.

A node running in another process on the same config dir refuses both the dry run and the rotation:
`` `A mesh node on this config dir is running in a Coyote process ...; the identity is rotated only while no session's node on this config dir is running. Run `.mesh off` in every Coyote session that shares this config dir (the holder may be another process), then rotate again.` ``

TAB offers: `--dry-run`, `--confirm `.

## Files

The policy (two share files, deny wins, the built-in deny, the protected set, grants, the staging inbox, what a
peer can learn) is on [Mesh File Sharing](Mesh-File-Sharing); here is what each verb prints. The mutations and the
peer verbs need the node on; `.mesh files list` does not. Before a turn (one prompt from you and the model's answer to
it) has completed in the session every one of them answers
`The share root is unknown until a turn completes in this session; run one, then try again.`

### `.mesh files allow`

`.mesh files allow <pattern>` reports the pattern's reach, `` `docs/**` matches N file(s) under <root>. ``, then its
intent, `` Will write to <path>: allow `docs/**` for every trusted peer. `` (`for peer <id8>` with `--peer`;
`, and an override lifting the built-in deny for it` with `--force`; `Would write` under `--dry-run`; `(created)`
after a path that does not exist yet). A pattern starting with `**` or matching more than 100 files asks
`` Share N files matching `docs/**` with every trusted peer? ``. On success:
`` Allowed `docs/**` for every trusted peer; written to <path>. `` A rule already in that file:
`` `docs/**` is already allowed for every trusted peer in <path>; nothing was changed. `` A directory, a protected
directory, a file under the built-in deny without `--force`, a symlink in the pattern and a hash in the pattern's
place are each refused with the sentence that teaches the right spelling; they are on
[Mesh File Sharing](Mesh-File-Sharing#mesh-files-allow).

TAB offers: share-root paths (directories with a trailing `/`) while the mesh is on, then `--peer `, `--force`,
`--global`, `--workspace`, `--yes`, `--dry-run`, each pair dropping once its partner is typed; `--peer <TAB>` offers
the destination records, then the trusted identities.

### `.mesh files deny`

`.mesh files deny <pattern>` reports the reach, then `` Will write to <path>: deny `src/vault/*` to every peer. ``, asks
`` Deny N files matching `src/vault/*` to every peer? `` for a broad pattern, and prints
`` Denied `src/vault/*` to every peer; written to <path>. `` A hash in the pattern's place is redirected:
`` `.mesh files deny` takes a file pattern, not a peer; to refuse the instance <dest8> run `.mesh access block <destination>`. ``

TAB offers: share-root paths, then `--global`, `--workspace`, `--yes`, `--dry-run`.

### `.mesh files unshare`

`.mesh files unshare <pattern>` removes every rule whose text is the pattern from the file that holds it:
`` Will remove the allow for `docs/**` from <path>. `` then `` Removed the allow for `docs/**` from <path>. `` When
both files hold it, each holder is listed under `` `docs/**` is held by: `` and `` Remove all N rules for `docs/**`? ``
is asked first. Nothing held:
`` No share rule has the pattern `docs/**` in <global> or <workspace>; `.mesh files list` lists them. ``
A flag naming the file that does not hold it:
`` `docs/**` is held by <global> (allow), not by <workspace>. Run `.mesh files unshare docs/** --global` to remove it from <global>. ``

TAB offers: the existing patterns of both files, labelled `<allow|deny|override> . <global|workspace>` (works while
the mesh is off), then `--global`, `--workspace`, `--yes`, `--dry-run`.

### `.mesh files list`

Works with the node off. Prints `Share rules (global <path>; workspace <path> (absent)):` and a table with one row
per rule, columns `kind`, `pattern`, `layer` and `note`, the note being `every trusted peer`, `peer <id8>`,
`lifts the built-in deny for this file` or `ignored: overrides are honoured from the global file only`. With no rules:
`` No share rules in <global> or <workspace>. `.mesh files allow docs/**` shares docs/ with every trusted peer. ``
`--peer <hash>` keeps the rules that apply to that peer; `--effective` prints `Files <audience> can fetch from <root>:`
and a `path` / `verdict` table, the verdict `shared` for a file a fetch would get and `built-in deny`, `denied`,
`protected` or `not allowed` where it would be refused, or `Nothing resolves: no allow rule names an existing file under <root>.`
`--effective --all` lists every file under the root, whether an allow names it or not, under
`Every file under <root> and what it is to <audience>:` with a line explaining the five verdicts, and stops at 200
rows; `.mesh files list --all` alone is refused with
`` `--all` works with `--effective`: run `.mesh files list --effective --all`. ``
Samples are on [Mesh File Sharing](Mesh-File-Sharing#mesh-files-list).

TAB offers: `--peer `, `--effective`, and `--all` once `--effective` is typed.

### `.mesh files grant` and `.mesh files refuse`

Both take the id of an access request from `.mesh files requests` or the `[mesh:access]` notification, whole or as any 8 or
more of its first characters, as `.mesh envoy answer` takes it. An id of a question this node asked is refused with the line
`.mesh envoy dismiss` gives it. `.mesh files grant <id>` prints `` Paths asked for: `<path>`, ... ``,
`Sending your answer to <dest8> over the mesh...`, then an empty line, then
`Granted <id8>: N paths for <dest8> until <rfc3339>, each fetchable once (via direct|store-and-forward).`; `--for 30m|2h|1d`
sets the life (past 30 days: `` `--for` is capped at 30d; a longer grant is `--standing`. ``); `--standing` writes an
allow per path for the requesting identity instead (`` Will write to <path>: allow `<path>`, ... for identity <id8>. ``,
`Granted <id8>: N paths for <dest8>, standing; written to <path> (via ...).`). A path a rule would refuse even once
granted stops the verb:
`` `<path>` would not be served even once granted (<reason>); refuse the request with `.mesh files refuse <id>`, or lift the rule first. ``
`.mesh files refuse <id>` prints `Refused <id8>: N paths for <dest8> (via ...).` A question's id is redirected:
`` `<id>` is a question, not an access request; answer it with `.mesh envoy answer <id>` ``; an unknown one:
`` No open access request has id <id>. `.mesh files requests` lists the ones this node knows about. ``
A request another Coyote process on the same config dir decided under either verb is reported with nothing sent
and no grant written:
`` `<id>` was already closed by another process, so nothing more was done. .mesh envoy questions and .mesh files requests show what is still open. ``

TAB offers: the pending access-request ids, labelled `<peer short> . <N paths> . <age>`; `grant` then offers
`--standing` and `--for `, and after `--standing` `--global` and `--workspace`.

### `.mesh files request`

`.mesh files request <destination> <path>... [--reason "text"] [--yes]` asks the human at a trusted peer for files it does
not share yet: the same `/access` request the model sends with `mesh__request_access`, under the same rules (at most
16 paths, a reason of at most 500 characters, paths spelled the way the peer's tree spells them: relative to its share
root, `/`-separated, as `mesh__list` shows them, or as the peer's own `.mesh files list --effective --all` prints them; on
this node `.mesh files list` lists this node's files, not the peer's). A reason with spaces must be quoted: an unquoted
`--reason need the file` sends the reason `need` and asks for
the paths `the` and `file`. A request that breaks a rule is refused before anything is asked, e.g.
`The access request was not sent: reason is longer than the cap allows. Shorten the reason to at most 500 characters.`
A path the wire grammar refuses (`/docs/a.md`, `./docs/a.md`, `../x`) gets
`The access request was not sent: a path is not a wire path. Spell each path relative to the peer's share root, /-separated, as mesh__list shows it or the peer's own .mesh files list --effective --all prints it.`
Repeated paths are asked for once. The verb confirms first (`Ask <dest8> for 2 path(s): docs/a.md, docs/b.md?`;
`--yes` skips it, and without a terminal the verb needs it), prints `Nothing was sent.` when declined, then
`Asking <dest8> for <n> path(s); Ctrl-C cancels...`, then an empty line, then one line with the request's id:

- `request <id8> to <dest8>: pending (the decision arrives as an idle line; .mesh messaging inbox lists it)`, or, when the peer
  did not answer over the link and a propagation node holds the request,
  `request <id8> to <dest8>: pending; no answer over the link, so a propagation node holds it until <dest8> fetches it (the decision arrives as an idle line; .mesh messaging inbox lists it)`;
  for a peer that said it was leaving the mesh (never tried over a link) or whose last link failed, the held line
  says so instead:
  `request <id8> to <dest8>: pending; <dest8> left 2h ago; held at the propagation node, delivered to any of <dest8>'s sessions when one syncs (the decision arrives as an idle line; .mesh messaging inbox lists it)`;
- `request <id8> to <dest8>: granted until <rfc3339>: .mesh files fetch <dest8> docs/a.md`, ending
  `, then the same for the other <n> path(s).` when more than one path was granted;
- `request <id8> to <dest8>: refused: this request is already waiting with <dest8>; wait for its decision (it arrives as an idle line).`
  or `request <id8> to <dest8>: refused: <dest8> holds as many of your requests as it allows; wait for a decision on one, then ask again.`

A decision the peer's human takes later arrives as a `[mesh:reply]` idle line and is filed in the inbox. Ctrl-C while
the verb waits for a route prints `Request interrupted; nothing was sent.`; after the `Asking` line it prints
`Request interrupted; it may still reach <dest8>. If it does, the decision arrives as an idle line; .mesh messaging inbox lists it.`
An untrusted destination is refused with the trust refusal and the tail
``Nothing is asked of a destination this node does not trust; `.mesh access trust <destination>` trusts it.``
(for a destination whose identity is blocked:
``Nothing is asked of a destination this node does not trust; `.mesh access unblock --identity <identity>` and then `.mesh access trust <destination>` trust it.``).

TAB offers: the heard peers this node trusts, then the paths of the last `mesh__list` listing from that peer
(`<size> B . listed <age>`), each path once and none already typed, then `--reason ` and `--yes`, each once; nothing
right after `--reason`.

### `.mesh files fetch`

`.mesh files fetch <destination> <path>` fetches one file a trusted peer shares into the staging inbox, never into the
tree. It prints `` Fetching `<path>` from <dest8> over the mesh (up to 120 s)... ``, then an empty line, then
`` Staged `<path>` from <dest8>: N bytes, sha256 <hex>, at <inbox path>. `` with
`The file is the peer's; move it into the tree yourself if you want it there.` A path the peer does not share:
`` <dest8> did not serve `<path>`: either it is not shared with this node or it does not exist there - a peer never says which. To get it, ask the person at that node to run .mesh files allow <path>, or let the model request access with mesh__request_access. ``
Before that generic sentence, what this node remembers about the peer is checked, nothing on the wire changing: an
attachment reference it already fetched answers
`` `<path>` was a one-time attachment from <dest8> and this node already fetched it (staged at <inbox path>). Ask for it again with .mesh messaging send <dest8> if you need a fresh copy. ``
(` That copy is no longer at that path.` follows when the staged copy is gone), then a grant it was given that has run out answers
`` The grant for `<path>` from <dest8> expired at <time>; ask again with mesh__request_access, or ask the person at that node to run .mesh files allow <path>. ``.
A one-time attachment this node already fetched is answered from this node's own records before any `Fetching ...`
line and without asking the peer, unless a grant on the path is still running, the path was on a `mesh__list` page
heard since the peer's last unprefixed first page, or the peer attached it again and that attachment is not fetched
yet. The answer is the already-fetched sentence above (with the same gone-copy tail) followed by
`` This was answered from this node's own records without asking <dest8>; if <dest8> now shares it some other way, a mesh__list call from the model that lists the path (following its cursor if needed) lets the next fetch ask <dest8>. ``
The paths heard across `mesh__list` pages are kept until the next unprefixed first page with no cursor, which starts
them again, so a path the peer stopped sharing drops out; at most 512 paths are kept per peer, the oldest heard going
first.
The expired grant is still read only after the peer answers `not_shared`.
Too large: `` <dest8> serves files of at most <limit> bytes and `<path>` is larger. Ask <dest8>'s human for a smaller copy, or for the file another way. ``
A peer without file service: `<dest8> does not share files; it may run an older Coyote or have sharing off. .mesh people info <dest8> shows what its last status card advertises; ask the person at that node to upgrade or turn sharing on, then try again.`
`--if-sha256 <hex>` with
the hash of the copy you hold answers `` The peer's copy of `<path>` still has the sha256 you hold; nothing was fetched. ``
when nothing changed. An untrusted destination is refused with the trust refusal and the tail
`Nothing is fetched from a destination this node does not trust.`

TAB offers: the heard peers this node trusts, the ones whose last status card lists the `fetch` capability tagged
`... . fetch` and none hidden for a card not heard yet, then the paths this node has a claim on from that peer -
unfetched attachment references (`attachment from <msg id8>, not fetched`), unexpired grants (`granted until <time>`
or `granted, standing`), then the last `mesh__list` listing (`<size> B . listed <age>`), each path once - then
`--if-sha256 `.

## Memory

What the envoy remembers of a trusted peer's threads, and why it is off by default, is on
[Mesh](Mesh#conversation-memory); here is the one verb that touches it at will. `.mesh access forget --identity` is the trust
verb that erases an identity, memory included; see [`.mesh access forget`](#mesh-access-forget).

### `.mesh envoy memory forget`

`.mesh envoy memory forget <identity|all> [thread] [--yes|--dry-run]` forgets the conversations the envoy remembers: every
thread of one identity, one of its threads, or everything. The identity is the 32-hex identity hash as `.mesh people list`
and `.mesh access requests` list it (either case), or a unique prefix of at least 8 characters of one the node knows or the
stores remember; the thread is the id a dry run lists. `all` takes no thread. It needs
neither the node nor `mesh.envoy_memory.enabled`: the records outlive both, so a store left by an earlier config is
reached, and the verb sweeps every instance's store under `<cache dir>/mesh/envoy-sessions/` (a fork's, a re-keyed
instance's) rather than the one the running node serves.

`--dry-run` lists what would go and changes nothing. For `all`, one row per identity, the hash in full so it can be
pasted back:

```text
Would forget 3 remembered conversations of 2 identities:
  1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d  2 conversations
  5e6f7a8b9c0d1e2f5e6f7a8b9c0d1e2f  1 conversation
This was a dry run; nothing changed.
```

For one identity, one row per thread:

```text
Would forget 2 remembered conversations of identity 1a2b3c4d:
  deploy-notes
  release-2026-09
This was a dry run; nothing changed.
```

For one thread there is nothing to list: `Would forget the remembered thread 'deploy-notes' of identity 1a2b3c4d.`

Without `--dry-run` the same listing is printed under `Forgetting ...:` (nothing for a single thread), then the verb
asks, defaulting to No; `--yes` skips the prompt, and without a terminal on stdin it is required
([Conventions](#conventions)). `all`, one identity and one thread confirm the same way:

```text
Forgetting 3 remembered conversations of 2 identities:
  1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d  2 conversations
  5e6f7a8b9c0d1e2f5e6f7a8b9c0d1e2f  1 conversation
Forget 3 remembered conversations of 2 identities? This cannot be undone.
Forgot 3 remembered conversations of 2 identities.
```

The result reads `Forgot 2 remembered conversations of identity 1a2b3c4d.` or
`Forgot the remembered thread 'deploy-notes' of identity 1a2b3c4d.`; when several instance stores held the same
thread, or one store held it for several instances of the identity, more records went than conversations were
counted and the record count follows:
`Forgot 3 remembered conversations of 2 identities (4 records across the instance stores).` The result is read back
from the stores after the sweep, not taken from the listing: a store that refuses the wipe (its directory read-only)
is logged, and what it still holds is named instead of `Forgot ...`, with what did go first when anything did:
`Forgot 2 records, but 1 remembered conversation could not be forgotten; see the log for the store that refused, then run .mesh envoy memory forget 1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d again.`
(the remedy repeats the scope asked: `all`, the identity, or the identity and thread). A store whose index cannot be
read is counted as such in the listing and the result (`... and 1 store whose index cannot be read`): `all` empties it
unread, record files and index alike, while an identity or thread scope leaves it as it is and says so, naming
`.mesh envoy memory forget all` as the way to empty it. `all` also removes record files that no index names, counting them
(`1 record file that no index names`). No at the prompt prints `Nothing was changed.`

With nothing to forget: `The envoy remembers nothing.`, `The envoy remembers nothing of identity 1a2b3c4d.` or
`The envoy remembers no thread 'deploy-notes' of identity 1a2b3c4d.`; when a store could not be read, an identity or
thread scope says `... in the stores that can be read.` and adds `1 store whose index cannot be read is left as it is
and may hold more; run .mesh envoy memory forget all to empty it.`

Refusals: `--yes` with `--dry-run`, a thread after `all`, or a third positional answer `Unexpected '<token>'.` and
the usage; a bad hash
`` `'<token>' is not an identity hash: expected an identity hash or a unique prefix of one `.mesh access requests` and `.mesh people list` list (8 or more characters).` ``;
a bad thread
`` `'<thread>' is not a thread id: expected 1 to 64 characters from `[0-9A-Za-z_.:-]`, as `.mesh envoy memory forget <identity> --dry-run` lists them.` ``;
any sub-verb but `forget`
`` `'<sub-verb>' is not a `.mesh envoy memory` command; `forget` is the one it takes.` `` Bare `.mesh envoy memory` and
`.mesh envoy memory forget` print the usage.

TAB offers: `forget `, then the identities the stores remember, each labelled by the heard peer's display name when
the node knows it, else its 8-hex short, with its count (`Bo . 2 conversations`, `1a2b3c4d . 1 conversation`); with
the node on, the trust list's identities the stores hold nothing of follow, less the blocked, as
`<label> . nothing remembered` (the user's name, else the 8-hex short); `all` (`every remembered
conversation`) is last. After an identity, its threads; then `--yes` and `--dry-run` (each dropped once the other is
present).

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
