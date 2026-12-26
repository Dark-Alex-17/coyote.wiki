`.mesh` is the REPL command for the [Coyote Mesh](Mesh), the feature that lets running Coyote sessions find each
other, pass messages and share files. This page follows the command tree: the top-level commands, then one section
per group (`people`, `access`, `steering`, `messaging`, `envoy`, `files`, `config`), and under each group one section
per command with what it asks, what it prints and what TAB completes.

The mesh has three kinds of thing in it. A **user** is a person or an installation (one config dir); you are `you`.
A **session** is one running Coyote session of a user; one user can run several, and every line names one as
`<user> / <session>`, such as `Coworker A / review` or `you / dev`. An **envoy** is the agent that answers other
sessions for yours, so they do not interrupt you. You decide whom you **trust**: only a trusted session can message
you, ask your envoy or fetch the files you share, and `.mesh access` manages that. The **status card** is the summary
of what a session is doing (its name, objective, state, repo and todo) that trusted sessions can ask for, and the
**brief** is what your envoy answers from: the card, the session digest, your own note and the todo list. A
**propagation node** is where messages wait while a session is away.

The help is in the REPL itself, top down. `.mesh` or `.mesh help` prints a table of the top-level commands and the
groups, one line each, and a short table of the words every group uses (user, session, envoy, trust, propagation
node), sized to the terminal. It starts with this line:

```text
Mesh commands. `.mesh <group>` lists a group's commands and what its words mean; `--help` after a command shows its usage.
```

Then comes the command table, with these rows:

| command | what it does |
| --- | --- |
| .mesh on | Join the mesh for this session only; config.yaml is not changed |
| .mesh off | Leave the mesh and drop the `mesh__*` tools |
| .mesh status | Show your session's status card or set its objective |
| .mesh help | List the mesh commands by group |
| .mesh people | See the users and sessions you have heard from, and what one session is doing |
| .mesh access | Decide whom you trust, block or forget, and answer requests to be trusted |
| .mesh steering | Let a user you trust steer your working model, and keep chosen sessions of theirs out |
| .mesh messaging | Send to people's sessions, read your inbox and follow up on what you asked |
| .mesh envoy | Shape what your envoy tells other sessions and handle what it escalates to you |
| .mesh files | Share files, decide requests for them and fetch other sessions' files |
| .mesh config | Show your mesh settings and replace your mesh key |

After it, under `What the words mean:`, comes the table of words:

| word | meaning |
| --- | --- |
| user | Someone, or one installation, on the mesh; one user can run several sessions. You are `you`. |
| session | One running Coyote session of a user; you reach a user through their sessions. |
| envoy | The agent that answers other sessions for yours from your brief, so they do not interrupt you. |
| trust | Only sessions you trust can message you, ask your envoy or fetch the files you share; `.mesh access` manages it. |
| propagation node | Where messages wait while a session is away; `.mesh messaging sync` fetches them now. |

`.mesh <group>`, `.mesh <group> help`, `.mesh <group> --help` and `.mesh help <group>` print that group's commands as
a table, a table of what its words mean (`.mesh people help` carries what every column, state and name of
`.mesh people list` means; `.mesh access help` opens with the guide to picking a verb) and one `Under the hood:`
paragraph naming the protocol words behind them. `--help` after a command prints its usage and two or three plain
sentences; a command typed without what it needs prints the same. Long listings keep their result and end with one
line pointing at the help that explains them, such as `` `.mesh people help` says what the columns, states and names mean. ``

Nothing under `.mesh` touches `config.yaml`. Joining, brief mode and the objective override last for the session and
are forgotten when it ends. Trust, rotation and share rules persist under `<COYOTE_CONFIG_DIR>/mesh/`; share rules
also live in the workspace file `<workspace root>/.coyote/mesh-shares.yaml`.

The wire protocol behind the verbs is specified separately as SCOPE; the full specification lives in the
scope-protocol repository, https://github.com/Dark-Alex-17/scope-protocol. You do not need it to use these commands.

**Under the hood.** The samples below use a few protocol words where a line shows a hash or a setting. The mesh runs
over [Reticulum](https://reticulum.network/). A user is a Reticulum **identity**, the key pair a config dir signs
with; its hash is the user hash, and `<id8>` below stands for its first 8 characters. A session is a
**destination**, the address one running session announces; its hash is the session hash, written `<dest8>` below
(both hashes are 32 hex characters). A session's **node** is its presence on the mesh: `.mesh on` starts it and
`.mesh off` stops it. An **announce** is the periodic "I am here" broadcast by which sessions learn of each other; a
session whose announce has arrived is "heard" and sits in the peer table. A **peer** is any other session. A
**relay** forwards traffic between others. **rnsd** is the Reticulum daemon, a background program that owns the
network interfaces; the default configuration attaches to the one on this machine as a shared-instance client
(`mesh service at 127.0.0.1:37428`, or the abstract socket `@rns/default` on Linux and Android). A propagation node is
an LXMF store-and-forward node, which is what "store-and-forward" means below. A request to be trusted is a
**knock** on the wire; `.mesh access requests` lists the ones you received and `.mesh access ask` sends one.

## The commands

One table per group, as `.mesh help` and `.mesh <group>` list them. Wherever a command takes a user or a session, a
name works (see [Conventions](#conventions)), and so do the first 8 characters of a hash you have heard (it is in
`.mesh people list`, `.mesh access requests`, the trust list or the inbox); the whole hash always works.

The "Node" column says whether this session's node has to be on. A command that needs it answers
`` `Mesh is off. Run `.mesh on` first.` `` while it is off; the access commands say
`` `Mesh is off, so the trust list cannot be changed. Run `.mesh on` first.` `` instead.

The eight file commands and `--attach` are explained on [Mesh File Sharing](Mesh-File-Sharing); the `files`
section below gives what each prints.

### Top level

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `on` | `.mesh on [--yes] [--fresh]` | Join the mesh for this session only; config.yaml is not changed | off, and a named session |
| `off` | `.mesh off [--yes]` | Leave the mesh and drop the mesh__* tools | either |
| `status` | `.mesh status ["objective"\|clear]` | Show your session's status card or set its objective | own card on; set and clear work off |
| `session` | `.mesh session name <user>/<session> "label" \| <user>/<session> --clear` | Give one session the label you call it, or clear it; the user's name is `.mesh people name` | on |
| `help` | `.mesh help` | List the mesh commands by group | either |

### `people`

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `people list` | `.mesh people list` | List the users and sessions you have seen, you first | on |
| `people name` | `.mesh people name <user> "name" \| <user> --clear` | Give a user the name you call them, or clear it; `.mesh session name` labels one session | on |
| `people info` | `.mesh people info <who>` | Show what you know of one user or session, with its user ID and session address | on |
| `people status` | `.mesh people status <session>` | Fetch a trusted session's status card | on |

### `access`

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `access trust` | `.mesh access trust user <who> [--yes] \| session <who> [--yes]` | Let them message you, ask your envoy and fetch your shared files: every session of a user, or one session | on |
| `access revoke` | `.mesh access revoke user <who> [--dry-run\|--confirm revoke-<user-short>] \| session <who> [--yes\|--dry-run] \| --stale [--older-than 30d] [--dry-run\|--confirm prune-<N>]` | Take that back; they can ask again and you will see the request. `--stale` drops the trusted sessions not seen lately | on |
| `access block` | `.mesh access block user <who> [--yes] [--note "text"] \| session <who> [--yes] [--note "text"]` | Refuse them and ignore their requests to be trusted; works before you have seen them | on |
| `access unblock` | `.mesh access unblock user <who> [--yes] \| session <who> [--yes]` | Lift a block; it grants nothing | on |
| `access forget` | `.mesh access forget user <who> [--dry-run\|--confirm forget-<user-short>]` | Erase everything you know about them, blocks included; they become a stranger | on |
| `access requests` | `.mesh access requests` | People asking you to trust them | on |
| `access ask` | `.mesh access ask <session> [--yes] [--intro "text"]` | Ask a session to trust you, with an optional intro | on, heard session only |

### `steering`

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `steering grant` | `.mesh steering grant user <who> [--max-per-hour N]` | Let every session of a user steer your working model, after a warning and your yes | on |
| `steering revoke` | `.mesh steering revoke user <who>` | Take back a user's steering grant | on |
| `steering exclude` | `.mesh steering exclude session <address> [--this-session]` | Refuse steering from one session of a user, in every session of yours or in this one only | on |
| `steering include` | `.mesh steering include session <address>` | Lift the exclusion of a session address, in every session of yours and in this one | on |
| `steering list` | `.mesh steering list` | List the steering grants and the session addresses kept out of steering | on |
| `steering log` | `.mesh steering log` | List the steers this session settled in the last seven days, who answered and what | on |
| `steering on` | `.mesh steering on` | Let the users you granted steer this session again | on, and a named session |
| `steering off` | `.mesh steering off` | Refuse every steer in this session, whatever the grants | on, and a named session |
| `steering autonomous` | `.mesh steering autonomous on\|off` | Decide whether a steer may start a turn in this session on its own | on, and a named session |

### `messaging`

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `messaging send` | `.mesh messaging send <session> [--yes] "text" [--attach <path> [--force]]` | Send your own text to one session, bypassing the model | on, trusted session only |
| `messaging broadcast` | `.mesh messaging broadcast [--yes] "text"` | Send a bulletin to every trusted session that is reachable | on |
| `messaging inbox` | `.mesh messaging inbox [clear [--yes] \| --purge-files [--yes\|--dry-run]]` | Show the messages other sessions sent this one, the new ones marked; `clear` empties the list | reading and `clear` work either; `--purge-files` on |
| `messaging sync` | `.mesh messaging sync` | Fetch now the messages a mailbox server holds for this session | on |
| `messaging sent` | `.mesh messaging sent` | List what your sessions sent and asked: open messages and questions, open or answered | on |
| `messaging follow-up` | `.mesh messaging follow-up <id> ["text"] [--attach <path> [--force]]` | Follow up on a message you sent or a question you asked | on |

### `envoy`

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `envoy brief` | `.mesh envoy brief [note "text"\|note clear\|auto\|manual\|off]` | Show the brief your envoy answers other sessions with, or set its note or mode | either |
| `envoy memory` | `.mesh envoy memory forget <user\|all> [thread] [--yes\|--dry-run]` | Forget what the envoy remembers of a user's threads: one user, one of their threads, or everything | works either |
| `envoy questions` | `.mesh envoy questions` | List the questions other sessions escalated to you | on |
| `envoy answer` | `.mesh envoy answer <id> ["text"] [--attach <path> [--force]]` | Answer a question another session escalated to you | on |
| `envoy dismiss` | `.mesh envoy dismiss <id> [--silent] \| --all [--silent] [--yes\|--dry-run]` | Dismiss an escalated question: the asker hears that you declined, or nothing with --silent | on |

### `files`

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `files list` | `.mesh files list [<session> [--prefix <path>] [--next <cursor>]] [--peer <who>] [--effective [--all]]` | List your share rules and the file each came from, the files a user or session may fetch from you, or the files a session shares with you | either |
| `files allow` | `.mesh files allow docs/** [--peer <who>] [--force] [--global\|--workspace] [--yes\|--dry-run]` | Share files matching a pattern with every trusted session, or with one user or session | on |
| `files deny` | `.mesh files deny "src/vault/*" [--global\|--workspace] [--yes\|--dry-run]` | Never share files matching a pattern, whatever `files allow` says; a share rule, not a refusal of a session (that is `access block`) | on |
| `files unshare` | `.mesh files unshare docs/** [--global\|--workspace] [--yes\|--dry-run]` | Remove the allow or deny share rule that holds a pattern | on |
| `files requests` | `.mesh files requests` | List the access requests other sessions sent | on |
| `files grant` | `.mesh files grant <id> [--standing [--global\|--workspace]] [--for 30m\|2h\|1d]` | Grant a session's access request: once for a while, or standing in the share list | on |
| `files refuse` | `.mesh files refuse <id>` | Refuse a session's access request | on |
| `files request` | `.mesh files request <session> <path>... [--reason "text"] [--yes]` | Ask a trusted session's user for access to files it does not share yet | on, trusted session only |
| `files fetch` | `.mesh files fetch <session> <path> [--if-sha256 <hex>]` | Fetch one file a trusted session shares into your session's staging inbox | on, trusted session only |

### `config`

| Command | Usage | What it does | Node |
|---------|-------|--------------|------|
| `config show` | `.mesh config show` | Show the mesh settings and this session's place on the mesh | either |
| `config rotate-identity` | `.mesh config rotate-identity [--dry-run\|--confirm rotate-<key-short>]` | Get a new user ID while the mesh is off; everyone who trusted you must trust you again | off |

## Conventions

- **Confirmations default to No.** Every verb that sends something or changes the trust list, the share rules or
  the identity previews the change and asks; session-only settings (the objective override, the brief text and
  mode) apply at once. Without a terminal on stdin there is no prompt; the verb fails with
  `... Standard input is not a terminal, so there is no prompt to answer; pass --yes to confirm.` so pass `--yes`.
  In the [full-screen UI](TUI) the question is a yes/no dialog, with what the verb would have printed first shown
  above it.
- **Tokens instead of `--yes`.** `rotate-identity`, `access revoke --stale`, `access revoke user` and
  `access forget user` are dry runs by default and print a token (`rotate-<short>`, `prune-<N>`, `revoke-<short>`,
  `forget-<short>`) that you pass back with `--confirm`. They reject `--yes`:
  `` `.mesh config rotate-identity` takes `--confirm rotate-<key-short>` from a dry run, not `--yes`. ``
- **`--dry-run`**, where a verb takes it, prints what would happen and then `This was a dry run; nothing changed.`
- **Hashes are 32 hex characters**, as `.mesh people list` lists them, or a unique prefix of at least 8 of one you
  already know (sessions heard, requests to be trusted, trust list, inbox senders). The whole hash is what gets sent or looked up, so a
  prefix never reaches the wire. A prefix two known hashes share is refused naming both with enough characters to
  tell them apart, `` `'<prefix>' matches 2 known sessions: <dest9>..., <dest9>...; give more characters.` ``; a
  prefix nothing known starts with answers
  `` `Session <prefix> has not been seen: no session you know starts with it. Give the whole hash, or check what `.mesh people list` lists.` ``;
  anything shorter or not hex, when you have no names to offer either, is refused:
  `` `'<token>' is not a session address: expected a session address or a unique prefix of one `.mesh people list` lists (8 or more characters).` ``
  A verb that wants a user (`user <who>` of the access verbs, `.mesh envoy memory forget`) says `user` where these say `session`.
  The `mesh__*` tools the model calls take the full hash only, as `mesh__peers` returns it.
- **Names instead of hashes.** Every line names a peer as `<user> / <session>`: the user is `you` for your own
  sessions, else the name you gave with `.mesh people name`, else the one the peer advertised, else the short user
  hash; the session is, for one of your own sessions, the label you gave it with `.mesh session name`, else the name
  it runs under, and for any other session the label you gave it, else the name it advertised, else the short session
  hash. A label on a session never hides its own user's name: a user and one of their sessions may both read `Bob`
  (`Bob / Bob`), and typed bare `Bob` names the user while `Bob/Bob` names the session. Every verb that
  takes a session or a `--peer` also takes a name, spelled whole, upper or lower case alike: one of your own session
  names (`.mesh messaging send temp hello`, including one that has ended while the registry still keeps it), another
  user's session name, a user's name, or `<user>/<session>`
  (`.mesh people status maki/laptop`), where each half is a name or a hash prefix. A whole hash is always taken as
  given; an exact name comes before the prefix rule. A user's name stands for their session when you have heard
  exactly one; with none or several the verb says so and lists the `<user>/<session>` paths to type instead. A user
  argument (`user <who>` of the access verbs, `.mesh envoy memory forget`) takes a user's name; a session's name there is refused naming its user. A
  name two users or sessions share is refused with each candidate and its hash; a word that is neither a hash nor one
  of your names is refused with the names listed and the closest one offered:
  `` `Did you mean `<name>`? Type it in its place.` `` The `mesh__*` tools take none of these names.
- **Unknown commands** answer `` `Unknown .mesh command '<verb>'. Type `.mesh help` for the list.` ``, where `<verb>`
  is the word typed, or the group and the word after it. The flat verbs from before the commands were grouped, such as
  `peers` or `trust`, get the same answer. A manual fetch from the propagation node is `.mesh messaging sync`;
  `.mesh files fetch` is the file verb, so a bare `.mesh files fetch` prints that verb's usage. A command given a token
  it does not take answers `Unexpected '<token>'.` followed by its usage.
- **TAB completion** knows every command name and, per command, the flags and the data rows it takes (sessions, requests to be trusted,
  trust records, share patterns, pending ids); each section below says what it offers. Every verb that takes a
  destination completes it from the same row, `<user> / <session> . <dest8> . <trust> . heard <age>`:
  the session named as in `.mesh people list` (a row whose destination does not re-derive from the identity it
  claims, or a request to be trusted, borrows no name and reads its short hashes, `unnamed` for the user when no user is
  known); the destination's short hash; the trust column's word (`trusted`, `known`,
  `untrusted`, `blocked (session)`, `blocked (user)`); then how long ago it was heard, or
  `heard never` for a record no cache has heard from. A session with several cached requests is offered once,
  with its newest request's age. The row of a session asking to be trusted ends with its intro, when it sent one; a session the peer table
  also holds reads from the peer table and carries no intro. Your own sessions come first, offered by session name
  (`temp . (you) . <dest8> . ...`), then your labelled peers, offered by label, then peers that announce a name, then
  the rest; the last two are offered by hash. The verbs differ only in which rows they keep; the
  rows come from the sessions heard, the requests to be trusted and the trust list, never from the network. The `.mesh files fetch` path
  argument completes from the peer's unfetched attachment references, then the grants it gave you that have
  not expired, then its last listing, each path once.
- **Listings are tables.** `.mesh people list`, `.mesh access requests`, `.mesh files list`, `.mesh files list --effective`
  and `.mesh config show` draw the same
  bordered table as `.list agents`, sized to the terminal (a cell wraps within its row when the window is narrower
  than the content); their footers stay plain lines under it, the last one pointing at the group help. One-line confirmations, the status card
  and the `.mesh messaging sent` and `.mesh envoy questions` listings are plain text.
- **A progress line, then a blank line, then the result.** Every command that waits on the network (`people status`,
  `messaging sync`, `access ask`, `files request`, `files fetch`, `envoy answer`, `messaging follow-up`, `envoy dismiss`,
  `files grant`, `files refuse`) prints what it is doing (`... Ctrl-C cancels...`, `Sending
  your answer to <dest8> over the mesh...`), an empty line, and then the result, the refusal or the interrupted notice.
  The path-request line a `people status`, `access ask`, `files request` or `files fetch` prints first when it has to ask the network for a route
  (`No route to <dest8> yet; asking the network for one (up to 5 s); Ctrl-C cancels...`) is followed by its own
  empty line before the command's progress line.
- **Peer text is data.** Names, intros, titles, message bodies and file paths come from the peer, not from Coyote;
  the footers under each listing say so.

## Top level

Five commands sit outside the groups: `.mesh on` joins the mesh for this session, `.mesh off` leaves it,
`.mesh status` shows or sets your own status card, `.mesh session name` labels one session, and `.mesh help` lists
everything.

### `.mesh on`

The preview names everything that leaves the machine before anything does:

```text
Joining the mesh for session 'dev' (this session only; config.yaml is not changed).
What leaves this machine:
  online notice: your session's address and protocol version, repeated while the mesh is on
  mailbox sync: your session identifies itself to the nearest mailbox server seen, at join and every 300 s; .mesh messaging sync runs one now
  display name: none
  status card: this session's objective, state, repo and todo, served to trusted sessions on request
  brief: what your envoy answers trusted sessions from (the card, the session digest in auto mode, your note and the todo list); it is never sent as such
To whom:
  the mesh service on this machine at 127.0.0.1:37428: everyone reachable through it
Turn it off again with `.mesh off`.
```

Under brief mode manual the brief row drops the digest; under off it reads
`brief: none (brief mode is off): your envoy answers other sessions with nothing about this session behind it; sessions that ask still get the status card; .mesh envoy brief auto or .mesh envoy brief manual turns it on`.

With `announce: false` the first line reads ``online notice: nothing until you contact a session (`announce` is false)`` and the
sync line ``mailbox sync: off (`announce` is false); .mesh messaging sync runs one``; with `propagation_sync_interval_secs: 0`
it reads `mailbox sync: off (propagation_sync_interval_secs: 0); .mesh messaging sync runs one`. A display
name shows as `display name: '<name>', in every online notice`. When the
share rules resolve to any file, a line
`` `files: N path(s) are shared with trusted sessions (`.mesh files list`)` `` follows (`at least N` or `1000 or more` when the
count stopped early). `--fresh` adds
`fresh id: this session gets a new mesh id and address; whoever trusted the old address must trust the new one`.
The `To whom:` row names the mesh service on this machine and its audience, `everyone reachable through it`.

The question names the mesh service:

```text
Join the mesh through the mesh service at 127.0.0.1:37428, visible to everyone it reaches?
```

Declining prints `Mesh stays off.`. On success one line follows the preview:

```text
Joined the mesh as you / <session> (<dest8>); .mesh help shows the commands and what they mean.
```

`.mesh config show` lists your whole user ID, session address and session id and the interfaces that came up. The
join that `mesh.enabled: true` starts on its own prints the same line and no preview.

On the first start after an upgrade, an install whose identity existed before it trusted itself gets its own grant
(see [Mesh](Mesh)) and the joined line is followed by one more, printed once per config dir:

```text
Trusted your own user <id8> as "this node", so your other sessions on this config dir can message this one; .mesh access revoke user <identity> takes the grant back.
```

A fresh config dir gets the grant with its first key and prints nothing about it.

When the local rnsd is not connected yet, that is reported after the
joined line with one line on stderr, in one of the first three shapes (the client's last dial found no rnsd at the
endpoint, the last dial failed another way, the client has neither connected nor failed a dial
yet); the fourth is the state a lost rnsd leaves on the `.mesh config show` row (`lost, retrying: <reason>`), which `.mesh on`
prints only when rnsd drops between the start and the warnings:

```text
WARNING: <label> is not reachable yet: <reason>; start the mesh service (`rnsd`), and `.mesh config show` shows when it connects
WARNING: <label> is not reachable yet: <reason>; the transport keeps redialing it, and `.mesh config show` shows when it connects
WARNING: <label> has not finished connecting; mesh traffic through it waits until it does
WARNING: <label> lost its connection: <reason>; the transport is redialing it, and `.mesh config show` shows when it reconnects
```

Which of the two `not reachable yet` lines a dialing rnsd client gets follows the kind of its
last dial failure: `nothing is listening at <endpoint>` or `no mesh service socket at <endpoint>` means no rnsd runs there, so
the line asks you to start it; `the mesh service did not answer` or an I/O error is left to the client, which redials every 2 s.

When the node cannot attach to the local rnsd at all, `.mesh on` fails with:

```text
The mesh service at <endpoint> is not reachable: <reason>. This session cannot join the mesh until the mesh service answers there; start the mesh service (`rnsd`) or fix `mesh.rnsd`.
```

A session needs announcing again when one of the local rnsd's
upstream TCP connections comes back online, or this host's network changes; the line is
`[mesh:relay] <interface> reconnected upstream; this session showed itself online again so other sessions can find it` or
`[mesh:relay] This host's network changed; this session showed itself online again so other sessions can find it`.
One network switch that brings several upstreams back is one transition and one line.
The reconnect line shares one limit of four greetings an hour, counted per transition, and the network line has a
limit of its own, eight an hour; past them the line ends
`; this session already sent its 4 greetings for this hour, so it waits for its next heartbeat, within about an hour, to show itself online; .mesh off then .mesh on does it now`
(`its 8 greetings` for the network line),
and a failed announce ends it with
`, but showing this session online failed; the next heartbeat will try again (details in the log).`
A session with `mesh.announce` off prints nothing for these; see
[Moving between networks](Mesh-Deployment#moving-between-networks).
See [Joining with some interfaces down](Mesh-Deployment#joining-with-some-interfaces-down)
and [Relay gotchas](Mesh-Deployment#relay-gotchas).

With `--fresh` the joined line reads `Joined the mesh as you / <session> (<dest8>) with a new address; .mesh help shows the commands and what they mean.` `.mesh on` when the node is already on
answers
`` `Mesh is already on in this process. Run `.mesh off` first, then `.mesh on` to start it again with the current settings.` ``
A second process trying to start the same session's node is refused by the instance lock with a
`` `Run `.mesh on --fresh` here to join the mesh with a new ephemeral destination` `` remedy.

TAB offers: `--yes`, `--fresh`.

### `.mesh off`

Asks `Turn mesh off? Other sessions lose this one and the mesh__* tools leave the tool catalog.`; declining prints
`Mesh stays on.`. On success: `` `Mesh is off for this session; `.mesh on` joins again.` ``. When the node is
already off it prints `` `Mesh is already off for this session; `.mesh on` joins again.` ``. With `mesh.enabled: true`
in `config.yaml` both lines carry `(it stays off for the rest of this run)` before the semicolon: the sessions
entered after a typed `.mesh off` stay off until `.mesh on`. `.exit session` while the node runs leaves the mesh too, printing `Leaving the mesh: the
session it runs for is being exited.`, but takes no such decision: the next `.session` joins again.
Either way, and when Coyote itself exits, the node first sends its trusted peers a farewell, waiting at most 2 s for it,
so their `.mesh people list` reads `left <age>` for it until it announces again or reaches them over a link (see
[`.mesh people list`](#mesh-people-list)).

TAB offers: `--yes`.

### `.mesh status`

Bare `.mesh status` (on the mesh) prints your session's own card:

```text
name: alice
advertised session: mesh-docs
advertised user: Alice
objective: ship the mesh docs
state: working
since: 14m ago
repo: coyote (feat/mesh)
todo: 3/7 (write the wiki pages)
snapshot: 2s old when served
served: 0s ago
```

`advertised session` is there while `mesh.share_session_name` is on (the default) and `advertised user` only when
`mesh.person_name` is set; either line is left out otherwise. Both are what the card advertises, apart from the `user`
and `session` your own names for a session go by.

The card is followed by one line, `envoy memory: off` or `envoy memory: N conversations, M users`, the same
text as the `.mesh config show` row, counting this instance's store alone.
Then comes the local rnsd's line, its endpoint (`127.0.0.1:37428`, or `@rns/default` on Linux and Android) and its
state in the words of the `.mesh config show` `rnsd` row: `rnsd: <endpoint> connected`,
`rnsd: <endpoint> connecting` (the client has not connected and no dial has failed yet),
`rnsd: <endpoint> not running, retrying: <reason>` (the last dial found no rnsd there),
`rnsd: <endpoint> connecting, retrying: <reason>` (the last dial failed another way) or
`rnsd: <endpoint> lost, retrying: <reason>` (the connection ended after the node attached).
When the local rnsd's AutoInterface can be read, one more line follows,
`LAN: N hosts reachable` (`LAN: 1 host reachable`), the other hosts that AutoInterface reaches, the count
`rnstatus` prints as `Peers : N reachable`; see
[When the LAN is silent](Mesh-Deployment#when-the-lan-is-silent).

`.mesh status "objective"` sets the objective override for this session, node on or off:
`` `Objective set to "<objective>" for this session; sessions that ask see it in your status card; unless brief mode is off, your envoy also answers from it. `.mesh status clear` removes it.` ``
`.mesh status clear` prints `Objective override cleared; the card shows the session's own objective.`

`.mesh people status <session>` asks a trusted session for its card: it prints `Asking <user> / <session> (<dest8>) for its status card; Ctrl-C cancels...`,
then an empty line, then the card in the same shape. Only trusted sessions are asked:
`` `<who> is untrusted in your trust list; `.mesh people list` shows the standing. Status is only requested from sessions you trust.` ``
A trusted session you hold no route to (its announce was heard before a restart, say, and it has not
announced since) is not refused out of hand: the verb prints
`No route to <dest8> yet; asking the network for one (up to 5 s); Ctrl-C cancels...`, then an empty line, then the
`Asking <user> / <session> ...` line once a route arrives; it waits up to 5 s for the answer a relay gives from its path table,
or the peer itself gives by announcing again. Only when nothing answers is the request refused:
`` `<user> / <session> (<dest8>) could not be reached: no answer came within 5 s while looking for it (a relay that restarted cannot reach it until it is seen again). It may be offline or on a network you cannot reach. A status request is answered live or not at all, so nothing was queued; try again in a minute. `.mesh people list` shows when it was last seen.` ``
When the peer announced within the last two heartbeats (its row is not stale), the refusal adds
`It may have left the mesh; a session that crashes or loses its network says nothing.` after `cannot reach.`: it was
heard recently and now does not answer, which is what a session that has gone without a word looks like. Every "no
answer within 5 s" refusal does the same: `.mesh access ask`, `.mesh files request`, `.mesh files fetch`, `.mesh messaging send` and the
`mesh__*` tools. So does a route that was held but whose link never came up, after the link timeout:
`` No mesh connection to that session came up within 10.0s. It may have left the mesh; a session that crashes or loses its network says nothing. Try again in a minute; `.mesh people list` shows when that session was last seen. A status request is answered live or not at all; nothing queues it for later. ``
Its route has been dropped and asked for again by then, so it reads `no route` until a new path arrives.
A link that fails over a held route, whether it never came up or came up and failed, is not simply reported: the
command says `The route to <user> / <session> looked stale; asking the network for a new one...`, the route is dropped
and asked for once, and the link is tried once more before anything is reported (see
[Moving between networks](Mesh-Deployment#moving-between-networks)); in the background (the model's tools, the envoy,
status cards) that happens at most once a minute per session, and a retry inside that minute tries the link once more
without dropping or asking. A command you type always drops and asks. A first contact, a link right after a path
request was sent,
is tried once more as well, without dropping the route, and when that try fails too the error is
``No mesh connection to <user> / <session> came up within <n> s. Far sessions (several hops, a public gateway) can take longer; try once more. `.mesh people list` shows when it was last seen.``
It says the session may have left only when its row says it left: a stale route or a slow first link says nothing of
where the session is. A
post or a sync with a mailbox server gets the same recovery; its stale line names the server as `mailbox server <hash8>`.
A session of yours on this computer that has ended (its row reads `you / <session> (ended)`, as after the process was
killed) is not asked at all, by its name or by its hash, since its process is gone even while a relay still holds its
path: `<user> / <session> ended (its process on this computer is gone), so it cannot answer; .mesh people list shows your running sessions.`
`last seen` in `.mesh people list` moves on an announce the peer made no earlier than the newest one this session heard from it. A relay's answer to a path request moves it only when that answer is newer than the newest announce this session heard. A copy a relay stored earlier never moves it, and never lifts a `left` mark.
A peer that knows you but has not trusted this session refuses the request, and the line says
which side has to act (`<name>` is the peer's announced display name, in quotes with any quote inside it turned into
an apostrophe, and a peer without one is named by `<dest8>` alone; `<hash>` is your own session hash, the one
the peer's owner trusts):
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this session (<hash>). Its user can run .mesh access trust session <hash> (or .mesh access unblock session <hash> if they blocked this session). (You do trust them.) A status request is answered live or not at all; nothing queues it for later.`
A peer that has never trusted you or any session of yours drops the request without a reply, and after 30 s you read
`no answer from "<user> / <session>" (<dest8>): most likely it has not trusted this session (<hash>). Its user can run .mesh access trust session <hash> (or .mesh access unblock session <hash> if they blocked this session). A status request is answered live or not at all; nothing queues it for later.`
(see [Requests to be trusted](Mesh-Trust-Model#requests-to-be-trusted)).

TAB offers: the heard sessions you trust (the ones the command would ask) and `clear`.

### `.mesh session name`

`.mesh session name <user>/<session> "label"` gives one session the label you call it; `--clear` in place of the label
takes it off again, so the name the session advertised (or its short hash) shows. The session is typed as everywhere
else: `<user>/<session>`, a session name or a session hash prefix. A user's name alone is refused, since the user's
name is [`.mesh people name`](#mesh-people-name):
`` `'<who>' names a user, not a session; `.mesh people name <user> "name"` names the user, and `.mesh session name <user>/<session> "label"` labels one of their sessions.` ``
On success it prints
`` `<user> / <session> is now <user> / <label>; type `<label>` in place of its hash (<hash8>). The name stays on this computer and is never sent to anyone.` ``
or `Cleared the label you gave <hash8>; it shows as <user> / <session>.` The label is kept in the `people:` section
of the trust list, beside the session, and follows the naming rules of `.mesh people name`; a label may read the same
as its own user's name (`Bob / Bob`), and typed bare that name then stands for the user.

One of your own sessions can be labelled too, by its name (`.mesh session name temp "build"`): every line on every
session of yours on this config dir then reads `you / build` in place of the name it runs under, and while
`mesh.share_session_name` is on its status card offers the label as its session, so sessions that all run as `temp`
read apart to others. The success line then ends
`Your sessions on this config dir all show it, and while mesh.share_session_name is on its status card offers it as the session's name.`
A label that reads as another of your sessions' names is refused as a name in use. `--clear` gives back the name the
session runs under, on the card too.

`.mesh session` alone prints the usage, and so does `--help` after it or after its `name`; any other word after
`.mesh session` is refused:
`` `Unknown .mesh command 'session <word>': `.mesh session` has one command, `name`. Type `.mesh session` for its usage.` ``

TAB offers: `name`; after it, your own sessions running here by name, then the heard sessions, never a user; after
the session, `--clear`.

## people

The users and sessions you have heard from, the names you give them, and what one session is doing. `.mesh people`
lists the commands and what every column, state and name of `.mesh people list` means.

### `.mesh people list`

`.mesh people list` prints a table like this:

| user | session | trust | hops | last seen | state | user ID / address |
| --- | --- | --- | ---: | --- | --- | --- |
| you | test-session-2 | trusted | 1 | 3s ago | | 8b9c0d1e / 2c3d4e5f |
| you | temp (ended) | trusted | 1 | 5m ago | (no route: it is not reachable right now; a restarted relay cannot reach it until the session is seen again, or the session has ended; run .mesh people list again once it is seen online) | 8b9c0d1e / 6a7b8c9d |
| Bob | 7c8d9e0f | trusted | 1 | 40s ago | (no route: it is not reachable right now; a restarted relay cannot reach it until the session is seen again, or the session has ended; run .mesh people list again once it is seen online) | 4a5b6c7d / 7c8d9e0f |
| Bob | 3b4c5d6e | trusted | 1 | 2h ago | (superseded by 7c8d9e0f: same user seen on a new session) | 4a5b6c7d / 3b4c5d6e |
| carol | 4d5e6f7a | trusted | 1 | 25m ago | (left 3m ago: it said it was leaving the mesh) | 5f6a7b8c / 4d5e6f7a |
| Coworker A | review | trusted | 1 | 12s ago | | 9f8e7d6c / 1a2b3c4d |
| 0c1d2e3f | 5e6f7a8b | untrusted | 2 | 2h ago | (stale: not seen for 2 heartbeats; forgotten after about 3 h) | 0c1d2e3f / 5e6f7a8b |

Lines like these follow the table:

```text
1a2b3c4d key changed: seen under the key of user 2b3c4d5e 5m ago; the grant stays with user 9f8e7d6c. If they changed their key, verify out of band, then .mesh access trust session 6d7e8f9a6d7e8f9a6d7e8f9a6d7e8f9a; otherwise .mesh access block user 2b3c4d5e2b3c4d5e2b3c4d5e2b3c4d5e; .mesh access revoke session 1a2b3c4d1a2b3c4d1a2b3c4d1a2b3c4d stops serving the old key
5 users and 7 sessions.
`.mesh people help` says what the columns, states and names mean.
```

Trust is one of `trusted`, `known`, `untrusted`, `blocked (session)`, `blocked (user)`; `trusted` is a session
you trust, `known` a session of a user you know (you trusted them, or another session of theirs, and have not
forgotten them) that is not trusted itself and not covered by trust in every session of the user, `untrusted` one you
know nothing of, `blocked (session)` one `.mesh access block session <who>` refused, whatever its user's standing, and
`blocked (user)` one whose user `.mesh access block user <who>` refused. The `hops` column is read from rnsd's path
table when the list is printed (from this node's own paths when rnsd cannot be read), and reads `-` when no path is
held. The `last
seen` column keeps the age; the `state` column says why a row is not current. The listing ends with the count and one
line pointing at the help: `.mesh people help` (also `.mesh people` alone) lists the people commands and what each word
of the listing means, one row per word, among them `stale: Silent for 2+ hourly heartbeats; dropped after about 3 h.`,
``blocked (session): You refused this session with `.mesh access block session <who>`.`` and `no route: It is not
reachable right now: a relay that restarted cannot reach it until the session is seen again, and a failed connection
stays failed until a new one is made; or the session has ended. Wait until it is seen online again and run .mesh
people list again.` Each row is one session: the `user` and `session` columns name it as
every other line does, `<user> / <session>`, and the `user ID / address` column gives the short user ID and session address behind
the names. Rows are grouped by user: you first, then the users with a name in alphabetical order, then the rest in the
order they were first heard. The help's `addressing` row teaches typing a name or `<user>/<session>` in place of a hash
and naming a user with [`.mesh people name`](#mesh-people-name) and labelling one session with
[`.mesh session name`](#mesh-session-name). A name a peer only announces (its
display name) is not shown here; `.mesh people info` prints it on its `name:` line. A heartbeat is an hour (plus a
minute of slack, so the relay never counts a heartbeat
as early). A stale row is one that has not announced for two heartbeats and is dropped from the table after three. A
superseded row is a stale row whose user has since announced from another session (as after `.mesh on
--fresh`) under the same announced name; the marker names the new session and the old row still ages out on its own.
Two live sessions of one user (two sessions on one host) are never marked: a row still announcing is current.
A row reads `no route` when no path to that session is held right now (a failed link drops the path until the network
answers with a new one), or when it is a session of yours on this computer that has ended. The listing
reads the path table of this host's rnsd once and asks nothing of the network: a row has a route when rnsd holds a
path to that session, and when rnsd cannot be read, the paths this session holds itself are used; a session that
crashes or loses its network sends no goodbye, and a missing path or a failed link is usually the first sign it has
gone. `no route` takes the place of `stale` on a row that is both, and `superseded` takes
the place of both.
A row reads `left <age>` when that instance said goodbye: a node that leaves the mesh in an orderly way (`.mesh off`,
`.exit session`, `.exit agent`, or quitting Coyote with `.exit` or Ctrl-D) first sends a farewell to every trusted session
it trusts, for at most 2 s in all and never retried: over a link to a session it holds a path to, and handed to the
nearest propagation node for one it does not (or whose link failed), so that session's next sync picks it up. Each
peer marks its row `left` with the farewell's time: when it arrived, for one that came over a link, and when it was
sent, for one synced from a propagation node. The mark is advisory: the row, its trust, the questions open with it and the grants it holds
all stay, nothing lands in the inbox, the envoy never sees it and it counts against no limit. The instance's next
announce lifts it, and so does any other request it makes over a link (a message, an access request, a request to be trusted), since
a link is live proof it is back; a message from it held at a propagation node does not, since it can be older than the
farewell. A farewell, over a link or synced from a propagation node, whose time is no later than the last time this
node heard the instance (an announce or a request over a link) is discarded without effect, since
the instance has been heard since it left; a held farewell that is newer marks the row as a direct one does, and a
sync counts it as `presence`, never as a delivered message. `left` takes the place of
`no route` and `stale`; `superseded` still takes the place of `left`.
A farewell synced from a propagation node carries the sender's clock, so once this session has heard an announce
from that instance it weighs the farewell on that clock alone, against the time the instance stamped on the newest
announce this session heard from it. A sender whose clock runs behind yours is still marked `left` when its farewell
is newer than that announce. Before this session has heard an announce from the instance, as after a restart, the
farewell is weighed against `last seen` and against a request over a link. A relay's answer to a path request is
not counted as hearing the instance, and an announce a relay replays from the copy it stored (one older than the
newest this session heard) lifts no `left` mark.
Nothing is tried over a link to a `left` peer: `.mesh messaging send` and `.mesh files request` (and the model's `mesh__send`,
`mesh__ask` and `mesh__request_access`) hand what you send straight to a propagation node, without waiting on a path,
and say so (see [`.mesh messaging send`](#mesh-messaging-send)); with no propagation node known they report the peer unreachable at
once. A question still open with it reads `session left <age>` in [`.mesh messaging sent`](#mesh-envoy-questions-mesh-files-requests-and-mesh-messaging-sent), and when it announces
again or reaches you over a link you get one idle line saying it is back.
A row announcing your own user (another session of yours on this config dir) reads `you` in the `user`
column. When that session runs on this computer, the `session` column names it by its session name (or the label you
gave it with `.mesh session name`); once it has ended, the name carries ` (ended)` and the row reads `no route`, and
its name still stands in for its hash while the row is kept (a running session of yours with the same name wins it),
so `.mesh people status <name>` says at once that it ended. A session of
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
<dest8> key changed: seen under the key of user <new8> <age>; the grant stays with user <old8>. If they changed their key, verify out of band, then .mesh access trust session <new destination>; otherwise .mesh access block user <new identity>; .mesh access revoke session <old destination> stops serving the old key
```

When the old key's user is trusted for every session, `.mesh access revoke session <old destination>` would be refused, so
the text ends `.mesh access block session <old destination> refuses the old key, .mesh access revoke user <old identity> withdraws the grant`
instead.
On a session `.mesh access block session <who>` refused, the text says `the old key stays refused under user <old8>` and ends
`.mesh access unblock session <old destination> lifts the block, .mesh access forget user <old identity> erases the old key, the block on it included`
instead.
When no heard peer announces from the new destination, the middle reads
`then .mesh access trust session <its new session once seen>`.

With nothing heard yet: `No users or sessions seen yet. Sessions appear here as they are seen online.`

TAB offers: nothing; the verb takes no arguments.

### `.mesh people name`

`.mesh people name <user> "name"` gives a user the name you call them. `<user>` is a name or a hash prefix, as
everywhere else, and `--clear` in place of the name takes your name off again, so the one the peer advertised (or the
short hash) shows. It names users only: a session, typed as `<user>/<session>` or by its hash, is refused with
`` `.mesh people name` names a user; to label one of their sessions run `.mesh session name <user>/<session> "label"`. ``
and [`.mesh session name`](#mesh-session-name) labels it.
The name stays on this computer, in the `people:` section of the trust list, and is never sent to anyone; a name you
gave always wins over one the peer advertises. On success it prints
`` `<user> is now <name>; type `<name>` in place of its hash (<hash8>). The name stays on this computer and is never sent to anyone.` ``
or `Cleared the name you gave <hash8>; it shows as <user>.`
A name is at most 64 characters, cannot contain `/` (it separates a user from a session), cannot be `you` or
`unnamed`, cannot be 8 or more hex characters (it would read as a hash) and cannot hold control or invisible
characters. Names are compared ignoring case: a user's name must differ from every other user's and session's name
and from your own session names, and a session's label from every other user's name and from that same user's other
sessions (a label may read as its own user's name); a name that breaks this is refused with
`Another user or session already has that name (names are compared ignoring case); nothing was changed. .mesh people list shows the names in use; pick another.`
Two users' sessions may share a name (each user's laptop can be `laptop`): `<user>/<session>` picks one, and the
bare name is then refused listing both. A name you give a user hides a name another user only advertised, case
aside; that user then reads as their short hash.
You are always `you`, so naming yourself is refused:
`` That is you: you are always `you`, and `.mesh session name <session> "label"` labels one of your sessions; nothing was changed. ``
Trust is not touched: a name is only how a peer reads to you.

TAB offers: the users heard in the peer table (minus the blocked ones), then the users your trust list holds, each
labelled as the people view names them, never a session; after the user, `--clear`.

## access

The semantics are on [Mesh Trust Model](Mesh-Trust-Model); the messages are here. Every mutation previews, asks, and
prints `Nothing was changed.` when declined.

`.mesh access` on its own, or with `help` after it, and `.mesh help access` open with the guide to picking a verb,
the "which one do I want?" table, then list the verbs, then say
what the words stand for under the hood:

```text
Which one do I want?
  You want                                             Run
  them to message you, ask your envoy, fetch files     .mesh access trust user <who>  (every session of theirs, now and later)
                                                       .mesh access trust session <who>  (that one session)
  them to stop, but still be able to ask again         .mesh access revoke user <who>  or  .mesh access revoke session <who>
  them to stop, with their requests ignored too        .mesh access block user <who>  or  .mesh access block session <who>
  them able to ask again after a block                 .mesh access unblock user <who>  or  .mesh access unblock session <who>
  them a stranger: no names, blocks or memory left     .mesh access forget user <who>
  to see who asks you to trust them                    .mesh access requests
  a session to trust you                               .mesh access ask <session>

stranger -trust-> trusted -revoke-> known -block-> blocked; forget -> stranger
```

The state line is the path a person takes: a **stranger** you trust is **trusted**; revoking them leaves them
**known**, so they can ask to be trusted again; blocking them makes them **blocked**; and forgetting them, from any
of those, makes them a stranger again.

Every access verb but `requests` and `ask` says whom it acts on with a word before the address: `user <who>` acts on
a user, every session of theirs, now and later; `session <who>` acts on that one session. `<who>` is a name,
`<user>/<session>`, a session's name, or 8 or more characters of a hash; a session named after `user` stands for its
user, and the confirmation then opens `` `<who> is a session of <user>, so this acts on <user> and every session of theirs.` ``
An address with no word in front is refused:
`` `Say whom this acts on: `.mesh access trust user <who>` covers every session of that user, now and later; `.mesh access trust session <who>` that one session.` ``
(`access forget` takes `user` only and says
`` `Say `user` before the address: `.mesh access forget user <who>` erases everything you know about that user.` ``).
Result lines name a session `<user> / <session>`, written `<who>` below, and a user by their name, else their short
user hash, written `<user>`.

There is no peer-level `deny` verb: `.mesh files deny` is a share rule (a pattern of files never served, see
[Files](#files)), and refusing one session is `.mesh access block session <who>`, which `.mesh access unblock session <who>` lifts;
`.mesh access trust session <who>` lifts it too, and after a restart that leaves the session out of the peer table it
asks the mesh for the session's announce first, as every verb that names one does. A running node refuses this
session's own hash at once instead, with `<own8> is this session's own hash; a session cannot message or ask itself.`
Only with the node off, when there is no mesh to ask, does `trust` answer with its generic error:
`` `Session <hash> has not been seen and has not asked to be trusted. Run `.mesh people list` to see the sessions you have seen or `.mesh access requests` to see who asked to be trusted, and trust one of those.` ``

### `.mesh access trust`

- `.mesh access trust session <who>` previews
  `This trusts <who>: that session can message you, ask your envoy and fetch the files you share.`, asks `Trust <who>?`
  and prints
  `Trusted <who> - added. <user> is now known - their other sessions may ask to be trusted - but only this session is trusted.`
  A repeat grant on a session already trusted prints
  `Trusted <who> - updated. <user> is known - their other sessions may ask to be trusted - but only this session is trusted.`
  and when the user is trusted for every session the line ends
  `<user> is trusted for every session, so all of theirs are trusted.` instead, since every session of theirs was
  trusted before and still is. When the same session was trusted before under another key, a second
  line follows:
  `This session was trusted before as <old destination> under another user's key; that record's key-change mark is cleared. The old record stays trusted for the old key; .mesh access revoke session <old destination> stops serving the old key.`
  When the old key's user is trusted for every session, that revoke would be refused, so the line ends
  `.mesh access block session <old destination> refuses the old key, .mesh access revoke user <old identity> withdraws the grant.` instead.
  When that old session is blocked the line says `The old key stays refused there; .mesh access unblock session <old destination> lifts the block, .mesh access forget user <old identity> erases the old key, the block on it included.` instead.
  On a session `.mesh access block session <who>` refused, the preview ends ` This also lifts the block on it.` and the result adds
  `The block on this session is lifted.`
- `.mesh access trust user <who>` previews
  `This trusts <user>, covering every session of <user>, now and later: each can message you, ask your envoy and fetch the files you share. Should <user> ever change keys, you are told when a session is seen under the new one, but nothing is marked; .mesh access trust session <who> is the grant that keeps a mark.`,
  asks `Trust every session of <user>, now and later?` and prints `Trusted <user>, every session of theirs, now and later - added.`
  Sessions of theirs you blocked stay blocked; the preview says so:
  `N sessions of theirs stay blocked; .mesh access unblock session <who> lifts each.`
  When `<who>` is you, the result adds the line
  `This is you: your other sessions on this config dir can now message this one.` Run again once every session of
  yours is trusted, it asks nothing and writes nothing, and prints
  `This is you: your other sessions on this config dir can now message this one. Every session of yours is trusted already, so nothing was changed; .mesh access revoke user <identity> takes that back.`
  Your own user is normally trusted already: the first `.mesh on` on a config dir writes that grant,
  labelled "this node", so this form is only needed after you took it back with `.mesh access revoke user`. A grant
  you made yourself before that first start keeps its label. Re-trusting yourself is never done for you,
  and neither is a grant to you while you are blocked.
- `.mesh access revoke --stale [--older-than 30d]` is a dry run listing
  `Trusted sessions not seen in the last 30d:` with one line per stale session, then
  `This was a dry run; nothing changed. To revoke these N sessions, run: .mesh access revoke --stale --confirm prune-N`.
  With the token it prints `Revoked N trusted sessions:` and the hashes, and
  `Dropped N requests to be trusted that had expired.` when any were. If the stale list moved since the dry run:
  `The stale list has changed since the dry run (now M, token names N); run .mesh access revoke --stale again for a fresh token.`
  With nothing stale: `No trusted session has gone unseen for 30d; nothing to drop.` `--older-than` takes `30d`, `12h` or
  `90m`. Blocked sessions and users are never dropped and are not listed. `--stale --yes` is refused:
  `` `.mesh access revoke --stale` takes `--confirm prune-<N>` from a dry run, not `--yes`. ``

`access trust` takes no name: give a user the name you call them with [`.mesh people name`](#mesh-people-name), or a
session a label with [`.mesh session name`](#mesh-session-name), which the `--stale` and `revoke user` dry runs, like
every other line, then show.
A label an earlier Coyote stored with the retired `--label` flag became that user's or session's name.
Trusting a user that is blocked, or a session of theirs, is refused:
`` `<user> is blocked. Run `.mesh access unblock user <identity>` first if you want to trust them.` ``

TAB offers: `user ` and `session `. After `session `, the heard sessions, then the ones that asked to be trusted,
each with a verifiable name hash and minus a blocked user's (a blocked session stays, since `trust` lifts the block);
after `user `, the users in the peer table minus the blocked ones.

### `.mesh access revoke`

- `.mesh access revoke session <who>` takes back the trust in one session: it can no longer message you, ask your
  envoy or fetch your files, and its user stays known. Preview
  `This revokes <who>: it can no longer message you, ask your envoy or fetch your files; <user> stays known, so they can ask again and you will see the request. A request from it to be trusted is listed by .mesh access requests again.`,
  question `Revoke <who>?`, result
  `Revoked <who>: <user> stays known and can ask again. A request from it to be trusted is listed by .mesh access requests again.`
  where `<who>` names the session under the user its trust is bound to, never one a peer row now claims. A block on
  the session stays, and the preview and the result then end
  `It stays blocked, so its requests to be trusted are ignored; .mesh access unblock session <destination> lifts that.` in place of the request sentence.
  `--dry-run` prints the preview and `This was a dry run; nothing changed.` A session of a user you trust for every
  session is refused, since that trust would cover it anyway, and nothing is written:
  `` `<who> belongs to <user>, whom you trust for every session, so revoking this session alone would change nothing. To refuse just this session, run .mesh access block session <destination>. To take back the trust in the user and every session of theirs, run .mesh access revoke user <identity>.` ``
  A session you do not trust is refused with the verbs that act on one:
  `` `<who> is not trusted, so there is nothing to revoke; .mesh access block session <destination> blocks it, .mesh access trust session <destination> trusts it.` ``
  or, when it is blocked,
  `` `<who> is blocked and not trusted, so there is nothing to revoke; .mesh access unblock session <destination> lifts the block.` ``
  or, when its user is blocked,
  `` `<who> is not trusted, so there is nothing to revoke; its user <user> is blocked: .mesh access unblock user <identity> first, then .mesh access trust session <destination> trusts it.` ``
- `.mesh access revoke user <who>` takes back every grant the user holds: the trust in every session of theirs, now
  and later, and the trust in each session of theirs you trusted on its own. The user stays known but not trusted:
  they cannot message you or use anything you share, and when they ask to be trusted again, `.mesh access requests`
  lists it. Their names and what your envoy remembers of them stay until `.mesh access forget user`, and a block on
  one of their sessions stays. It is a dry run:
  `Revoking <user> takes back:` with `  the trust in every session of <user>, now and later` when that grant stands and
  one row per trusted session (`  <who>  last seen <age>  <hash>`); a blocked session of theirs is not taken back
  (the block keeps it refused) and is counted instead, as `  (1 session of theirs is blocked, and stays so)`; then
  `<user> stays known but not trusted: they cannot message you or use anything you share, and when they ask to be trusted again, .mesh access requests lists it. Their name and what your envoy remembers of them stay; .mesh access forget user <identity> erases those too.`
  and
  `This was a dry run; nothing changed. To revoke, run: .mesh access revoke user <identity> --confirm revoke-<id8>`
  With the token:
  `Revoked <user>: the trust in every session of theirs and in N sessions on their own is gone. <user> stays known but not trusted: they cannot message you or use anything you share, and when they ask to be trusted again, .mesh access requests lists it. Their name and what your envoy remembers of them stay; .mesh access forget user <identity> erases those too. .mesh access trust user <identity> trusts them again.`
  where the part before the first full stop reads `the trust in every session of theirs is gone` when no session was
  trusted on its own, and `the trust in N sessions of theirs is gone` when there was no trust in every session.
  On your own user the lines speak to you: `you` stands where `<user>` does, and `yours` where `theirs` does, as in
  `every session of yours`; `trust user` and `block user` word their lines the same way.
  A token for another user is refused:
  `` `'<token>' is not the token for <user>; run .mesh access revoke user <identity> --confirm revoke-<id8>` ``
  A user who is known but trusted in nothing is refused:
  `` `<user> is known but not trusted already: no grant and no trusted session is recorded for them, so there is nothing to revoke. .mesh access trust user <identity> trusts them, .mesh access forget user <identity> erases them.` ``
  A user you know nothing of is refused:
  `` `<user> is not trusted, so there is nothing to revoke; .mesh access trust user <identity> trusts every session of theirs, .mesh access block user <identity> blocks them.` ``
  or, when they are blocked,
  `` `<user> is blocked and not trusted, so there is nothing to revoke; .mesh access unblock user <identity> lifts the block.` ``
  `user` with `--yes`:
  `` `.mesh access revoke user` takes `--confirm revoke-<user-short>` from a dry run, not `--yes`. ``
  On yourself it takes back the grant labelled "this node" that the first `.mesh on` wrote, and that
  sticks: a restart does not grant it again (the trust list records that the grant was made once),
  so your other sessions on this config dir are refused until you run `.mesh access trust user <identity>`. To refuse
  one of your own sessions and keep trusting the rest, run `.mesh access block session <who>` on it instead.

`revoke` takes trust back and the person can ask again; `block` also ignores their requests to be trusted: a session
`block session` refused is not listed when it asks, and a blocked user's requests are dropped.

TAB offers: `user`, `session` and `--stale`. After `session`, the sessions you trust on their own, heard or not (a
session covered only by trust in every session of its user has no record and is not offered; a session whose user
is trusted for every session is left out, since `revoke session` refuses it and points at `revoke user`; a blocked
session is offered under `unblock`); after `user`, the users the verb takes,
labelled `<label> . <short hash> . trusted <since>`; after `--stale`, `--older-than `, `--dry-run` and `--confirm `.

### `.mesh access block` and `.mesh access unblock`

`.mesh access block session <who>` refuses one session and ignores its requests to be trusted, whatever its user's
standing; it is the way to refuse one session of a user you trust for every session. Preview
`This blocks <who>: it is refused and its requests to be trusted are ignored, and any trust you gave it goes; <user> is otherwise unchanged.`
(the user clause is left out when the node cannot tell the user), question `Block <who>?`, result
`Blocked <who>: it is refused and its requests to be trusted are ignored (<user> otherwise unchanged). .mesh access unblock session <destination> lifts it.`
followed by `The trust you gave it is gone.` when there was some. `.mesh people list` then shows it as `blocked (session)`. A session
already blocked with no trust left to take says `<who> is already blocked.` and `Nothing was changed.`, unless
`--note` is given, which rewrites the note. It works on a hash the trust list and the peer table have never seen.

`.mesh access block user <who>` previews
`This blocks <user>: every session of theirs, now and later, is refused, their requests to be trusted are dropped without a word, and any trust you gave them or their sessions goes.`
(ending `, and the N envoy conversations remembered of it are forgotten.` instead when the envoy remembers any of
their threads),
asks `Block <user> and every session of theirs, now and later?` and prints
`Blocked <user>: every session of theirs is refused. .mesh access unblock user <identity> lifts it.` followed by
`Took back the trust in N sessions of theirs:` and one `  <who>  <hash>` row each when there was any, then
`Forgot the N envoy conversations remembered of it.` when there were any; the sweep reaches every envoy memory
store, a user never trusted included. A block on one of their sessions is left in place. A block keeps the names you
and they gave the person and their sessions; only `.mesh access forget user` erases those.
A user already blocked says `<user> is already blocked.` and `Nothing was changed.` before any
prompt, unless `--note` is given. `--note "text"` records why, in either form.

`.mesh access unblock session <who>` grants nothing: what trusts the session afterwards is whatever trust the list still
holds for it, and the preview and the result say which. The preview is `This lifts the block on <who>; afterwards <standing>`,
the question `Unblock <who>?` and the result `Unblocked <who>; <standing>`, where `<standing>` is one of
`it is trusted again, as every session of <user> is.`, `it is trusted again on its own.` or
`nothing is trusted: .mesh access trust session <destination> trusts it again.` A session of a blocked user, whatever
trust it keeps, gets
`nothing is trusted and <user> is blocked: .mesh access unblock user <identity> first, then .mesh access trust session <destination> trusts it.`
and a hash no record and no peer row binds to a user (the record went with the block and the session has not
announced since) gets
`its user is not known yet; once it is seen or asks to be trusted, trusting every session of that user covers it, otherwise .mesh access trust session <destination> does.`
since standing trust in every session of the user may cover it the moment it announces.
A session that is not blocked is refused:
`<who> is not blocked, so there is nothing to unblock; .mesh access block session <destination> blocks it, .mesh access trust session <destination> trusts it.`
or, for a session of a blocked user,
`<who> is not blocked, so there is nothing to unblock; its user <user> is blocked: .mesh access unblock user <identity> first, then .mesh access trust session <destination> trusts it.`

`.mesh access unblock user <who>` previews
`This lifts the block on <user>, so they may ask to be trusted again; trust is not restored.`, asks `Unblock <user>?` and
prints
`Unblocked <user>; nothing is trusted: .mesh access trust user <identity> trusts every session of theirs, .mesh access trust session <who> one of them.`
A user that is not blocked is refused:
`<user> is not blocked, so there is nothing to unblock; .mesh access block user <identity> blocks them, .mesh access trust user <identity> trusts every session of theirs.`
Unblocking a user does not lift a block on one of their sessions; `.mesh access unblock session <who>` does.

TAB offers: `user` and `session`. For `block session`, the heard sessions and the ones that asked to be trusted, minus
the blocked sessions and a blocked user's sessions (a session covered by trust in every session of its user
included); for `block user`, the known users, the ones that asked first, minus the blocked ones; for
`unblock session`, the blocked sessions, heard or not; for `unblock user`, the blocked users, labelled `blocked . <age>`.

### `.mesh access forget`

`.mesh access forget user <who>` erases everything you know about a user, so they are a stranger again: the trust in
every session of theirs, the trust in each session you trusted on its own, every block on one of their sessions,
the block on them, their requests to be trusted, the names you and they gave them and their sessions, the attachment
references, grants and access requests remembered from their sessions and the envoy's memory of them. It is the one
verb that erases names: `revoke` and `block` keep them. It
takes `user` only and is a dry run: `Forgetting <user> erases:` with one row per item
(`  the record of <user>  <identity>`; `  <who>  last seen <age>  <hash>` per session, with `  blocked` before the
hash when a block stands on it; `  the block on <who>  <hash>` for a block on a session that holds no trust;
`  the block on <user>`; `  the names of this user and their sessions`; `  N requests to be trusted`;
`  N remembered attachments, grants and access requests from their sessions`, worded in the singular for one, counting the
attachment references, grants and pending access requests the node holds in memory from their sessions; `  N remembered envoy conversations`), then
`This was a dry run; nothing changed. To erase everything you know of <user>, run: .mesh access forget user <identity> --confirm forget-<id8>`.
With the token: `Forgot <user>: trust, blocks, requests to be trusted, names, remembered attachments and envoy memory erased; they are a stranger again.`, the
same rows, then `Forgot the N envoy conversations remembered of it.` when there were any. A user nothing is
recorded of is refused; memory the envoy still holds of a user your trust list and the list of requests to be trusted
hold nothing of is reason enough to run it, and the dry run lists that memory alone. When the list of requests to be
trusted cannot be rewritten the rows are still printed and an error line follows:
`The list of requests to be trusted could not be rewritten, so theirs may still be listed: <error>; .mesh access forget user <identity> again rewrites it.`
The refusal for a stranger reads:
`<user> is a stranger already: no trust, block, request to be trusted, name, remembered attachment or envoy memory is recorded for them, so there is nothing to forget. .mesh envoy memory forget <identity> --dry-run lists what the envoy memory on disk holds of them.`
A session is refused with the verbs that act on one:
`` `.mesh access forget acts on a user: `.mesh access forget user <who>` erases everything you know about the user of that session, while `.mesh access revoke session <who>` takes back the trust in the session and `.mesh access block session <who>` refuses it.` ``
`user` with `--yes`:
`` `.mesh access forget user` takes `--confirm forget-<user-short>` from a dry run, not `--yes`. ``

TAB offers: `user` (then the trusted users, then the blocked ones, labelled `blocked . <age>`); `--dry-run`.

### `.mesh access requests`

`.mesh access requests` prints a table like this:

| who | name | age | intro | user | session |
| --- | --- | --- | --- | --- | --- |
| 0c1d2e3f / 5e6f7a8b | bob | 4m ago | hello from bob | 0c1d2e3f | 5e6f7a8b |
| 9a8b7c6d / 1e2f3a4b | carol | 12m ago | (no intro) | 9a8b7c6d | 1e2f3a4b |

Lines such as these follow it:

```text
2 requests. Names and intros are those sessions' own text; .mesh access trust session <who> trusts one.
2 request(s) from 0c1d2e3f dropped in the last 10 min (rate limit; next accepted in 6m); their earlier requests are listed above, .mesh access trust session 5e6f7a8b5e6f7a8b5e6f7a8b5e6f7a8b on one of them trusts it
```

Or `No requests to be trusted. A session that asks you to trust it appears here.`. Each row names the session that
asks as `<user> / <session>`, with the name it sent, how long ago it asked, its intro and the short user and session
hashes. What files a request is on [Mesh Trust Model](Mesh-Trust-Model); `.mesh access ask` sends one. A user you
revoked stays known, so their requests are listed here too. Requests the rate limit dropped (3 per user back
to back, then one per 10 minutes) are counted per user and listed after the footer with when the next one is
accepted. The line ends with what trusts the user: `.mesh access trust session` on their newest listed request (the
full session hash, ready to paste), or `none of their requests is on file` when every request of theirs was dropped, in
which case the line sits under the `No requests to be trusted` sentence. The gate remembers 16 drops per user, so a
count at that cap reads `16+`.

TAB offers: nothing.

### `.mesh access ask`

`.mesh access ask <session> [--intro "text"]` asks a session that has not trusted you to do so (what its owner
sees is on [Mesh Trust Model](Mesh-Trust-Model#requests-to-be-trusted)). A request to be trusted is not first contact: it is heard
only by a session whose user already knows you (they trusted you, or another session of yours, before), and a
session whose owner has never trusted you drops it in silence. For first contact, exchange session addresses and run
`.mesh access trust session <who>` on both sides, as the
[two laptops walkthrough](Mesh-Deployment#two-laptops-on-one-network) does. The session has to be in the peer
table; an untrusted session is fine (asking is for a session that has not trusted you), but one you have refused with
`.mesh access block session <who>`, or whose user you have blocked, is refused with the trust refusal and the tail
`` `No request to be trusted is sent to a session you blocked or to a user you blocked; `.mesh access unblock session <who>` or `.mesh access trust session <who>` lifts the one, `.mesh access unblock user <who>` the other.` ``
It previews
`` `This asks <who> (<dest8>, trust: untrusted) to trust this session of yours, with intro "text"; if the session is not reachable the request is held on a mailbox server. Only a session whose user already knows you hears it (they trusted you, or another session of yours, before); for first contact use `.mesh access trust` on both sides.` ``
(or `without an intro`), asks `Ask to be trusted?` (declining prints `Nothing was sent.`), prints
`Asking <who> to trust you; Ctrl-C cancels...`, then an empty line, then reports
`Asked <who> to trust you directly; its user decides whether to trust you.` when the session answered (a refusal
counts: it means the request was filed). A link that came up but drew no reply within the request timeout is a
session whose owner does not know you; with a mailbox server seen the request is stored anyway and the report reads
`` `Asked <who> to trust you; no answer over the connection, so a mailbox server holds the request until the session fetches it. A request to be trusted is heard only by a session whose user already knows you (they trusted you, or another session of yours, before); for first contact, exchange session addresses and run `.mesh access trust session <who>` on both sides.` ``
A link that never came up is the session being out of reach; with a mailbox server seen the report reads
`Asked <who> to trust you through a mailbox server, which holds the request until the session fetches it.`
The intro is capped at 200 characters:
`` `The intro is N characters, above the 200-character limit; shorten it and ask again` ``.
A destination not in the peer table is asked of the mesh first, behind
`Looking for <dest8>; Ctrl-C cancels...`; when nothing answers, the request is refused with
`` `Session <dest8> did not answer within 5 s: it may not be running, it may be on a network you have not joined, or it may not have been seen online yet (after a relay restart nothing can reach it until it is). Check the address, or wait until it shows in `.mesh people list`.` ``
and when the answer does not come from a Coyote session, with `<dest8> answered, but not as a Coyote session; check the hash.`
This session's own hash is not asked for: the request is refused at once with
`<own8> is this session's own hash; a session cannot message or ask itself.`
One in the table that the transport holds no route to is asked for first, behind
`No route to <dest8> yet; asking the network for one (up to 5 s); Ctrl-C cancels...`, then an empty line, then the
`Asking <who> ...` line once a route arrives; when that path request of up to 5 s goes unanswered the request
is refused with
`` `<user> / <session> (<dest8>) could not be reached: no answer came within 5 s while looking for it (a relay that restarted cannot reach it until it is seen again). It may be offline or on a network you cannot reach. Try again in a minute; nothing was queued for it, because a request to be trusted can be held on a mailbox server only after the session has been seen online. `.mesh people list` shows when it was last seen.` ``
With no mailbox server seen, a silent session is an error that says what a request to be trusted is for:
`` `Asked <who> to trust you; no answer. A request to be trusted is heard only by a session whose user already knows you (they trusted you, or another session of yours, before); for first contact, exchange session addresses and run `.mesh access trust session <who>` on both sides. No mailbox server is known yet to hold the request for it.` ``
and an unreachable session with no mailbox server seen is the error
`` `The session is not reachable and no mailbox server is known yet to hold the request for it. Run `.mesh people list` to see which sessions you have seen.` ``

A peer that refuses a message or a status request from a session it has not trusted names the command its owner
runs, and ends on the fact that you do trust it. Unless the peer blocked this session or saw this identity's
key change (the wire does not say), the refused request itself reached it as a request to be trusted:
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this session (<hash>). Its user can run .mesh access trust session <hash> (or .mesh access unblock session <hash> if they blocked this session). (You do trust them.)`

TAB offers: the heard sessions, trusted or not, minus the blocked sessions and a blocked user's sessions (the
verb refuses both), `--yes`, `--intro `.

## steering

Steering lets a user you trust put proposals to your working model, the model working for you in this session, which
answers them and acts on them without asking you first. Steering is off unless you turn it on: no session of yours
takes a steer until `mesh.steering.enabled` is `true` in `config.yaml` (see
[Mesh Configuration](Mesh-Configuration#steering)), and no command changes that setting. Even then only a user you
granted steering with `.mesh steering grant` can steer, and only from a session of theirs you trust. What a steer is
and what your model can do with it is on [Mesh](Mesh#steering); how a grant sits beside trust is on
[Mesh Trust Model](Mesh-Trust-Model#steering).

`.mesh steering` on its own, or with `help` or `--help` after it, and `.mesh help steering` print the line
`steering: Let a user you trust steer your working model, and keep chosen sessions of theirs out`, the table of its
commands, and what its words mean:

| word | meaning |
| --- | --- |
| steer | What a session of a user you granted it does: it puts a proposal to your working model, which answers and acts on it without asking you first. |
| grant | Your yes to one user steering, covering every session of theirs, with an hourly bound: your mesh.steering.max_per_hour unless you gave one. |
| exclusion | A session address of a user whose steering you refuse, in every session of yours or in this one only. |
| user ID | What a user is known by, the same for every session of theirs; `.mesh people info <who>` shows it whole. |
| session address | What one session is reached at; its first 8 characters, the short address, can be typed in its place. |

It ends with the paragraph
`Under the hood: a grant and the exclusions for every session of yours live in your trust list, mesh/trust.yaml; an exclusion for this session only is saved with the session. Revoking, blocking or forgetting a user takes their steering records with them.`

The commands are typed the same way at the prompt of the [full-screen UI](TUI) and of the REPL. Every one of them
needs this session on the mesh; with it off each answers
`` `Mesh is off, so the trust list cannot be changed. Run `.mesh on` first.` ``
In the lines below `<user>` is the user's name, else their short user ID, `<who>` a session as `<user> / <session>`,
`<identity>` the whole user ID and `<destination>` the whole session address. A declined prompt prints
`Nothing was changed.`

### `.mesh steering grant`

`.mesh steering grant user <who> [--max-per-hour N]` lets every session of a user steer your working model, the
sessions they run now and the ones they start later:

```text
> .mesh steering grant user Bea
```

It shows a warning, then asks `Let every session of <user> steer your working model?`:
`This lets <user> (user ID <identity>) steer your working model. A proposal from any session of <user>, whatever model drives it and however it was prompted, is put to the model working for you here, which answers it and acts on it without asking you first. Your own instructions to that model are the only limit on what it may agree to. The grant's bound is <bound>.`
In plain words: once you say yes, anything any session of that user proposes reaches the model working for you. You
cannot tell, and the grant does not care, which model drives their session or what it was told to ask; your model
answers and acts on the proposal itself, and you hear about it afterwards. Nothing but the instructions you gave
your own model limits what it agrees to, so grant steering only to a user you would let type into your session.

On yes it prints
`Granted <user> steering, bound <bound>. .mesh steering revoke user <identity> takes it back.`
`<bound>` is how many steers an hour the user may send: `6 per hour (your default)` when you gave no
`--max-per-hour`, which follows `mesh.steering.max_per_hour`, `N per hour` with `--max-per-hour N`, and `unlimited`
with `--max-per-hour 0`:

```text
> .mesh steering grant user Bea --max-per-hour 2
```

Its help adds: What they propose goes to your working model, which answers and acts on it without asking you; `--max-per-hour 0` sets no limit.

A user who holds a grant already gets a new one in its place: the warning adds
` It replaces the grant <user> holds now, made <age>, bound <bound>.` and the result ends
`; it replaces the grant they held`. A session named after `user` stands for its user, and the warning then opens
`<who> is a session of <user>, so this acts on <user> and every session of theirs.` A blocked user is refused with
`<user> (<identity>) is blocked, so they cannot be granted steering; .mesh access unblock user <identity> lifts the block.`
and a user your trust list holds no record of with
`<user> (<identity>) is not on your trust list, so they cannot be granted steering; .mesh people list shows the users you know, and .mesh access trust user <identity> trusts them first.`

The answer at the prompt is the only way to grant steering: there is no `--yes`, and without a terminal on stdin
nothing is granted. The command then prints
`Standard input is not a terminal, so there is no prompt to answer; steering is granted only at a prompt.` and
`Nothing was changed.` In the full-screen UI the question is a yes/no dialog with the warning above it.

TAB offers: `user `, then the users you trust; after the user, `--max-per-hour `.

### `.mesh steering revoke`

`.mesh steering revoke user <who>` takes the grant back at once and asks nothing:

```text
> .mesh steering revoke user Bea
Took back the steering grant of Bea, made 2h ago, bound 6 per hour (your default): no session of theirs steers your working model now.
```

Its help adds: Their session-address exclusions stay, so a later grant starts from them.

When the user had sessions kept out of steering, the line adds
` Their N session-address exclusions stay for a later grant; .mesh steering list shows them.` (`exclusion stays` for
one). A user who holds no grant is refused with
`<user> (<identity>) holds no steering grant, so there is nothing to revoke.`
`.mesh access revoke user`, `.mesh access block user` and `.mesh access forget user` take the grant too, together
with the user's exclusions.

TAB offers: `user `, then the users who hold a grant.

### `.mesh steering exclude` and `.mesh steering include`

`.mesh steering exclude session <address> [--this-session]` refuses steering from one session of a user you know,
named by its session address, while their other sessions keep their grant:

```text
> .mesh steering exclude session 0c1d2e3f
Steering from Bea / laptop is refused in every session of yours, now and after a restart. .mesh steering include session 0c1d2e3f9a8b7c6d5e4f3a2b1c0d9e8f lifts it.
```

Its help adds: The exclusion holds with or without a grant; `--this-session` saves it with this session alone.

With `--this-session` the line reads
`Steering from <who> is refused in this session only; the exclusion is saved with the session. .mesh steering include session <destination> lifts it.`

```text
> .mesh steering exclude session 0c1d2e3f --this-session
```

An exclusion already in place prints `<who> is kept out of steering in every session of yours already. Nothing was changed.`,
`<who> is kept out of steering in this session already. Nothing was changed.` or, for `--this-session` on one kept
out everywhere, `<who> is kept out of steering in every session of yours already, this one included. Nothing was changed.`
A session address no user you know has is refused with
`No user you know has the session address <destination>, so it cannot be kept out of steering; .mesh people list shows the users and sessions you know.`
and `--this-session` in a REPL that runs no session with
`This REPL runs no session to save the exclusion with, so nothing was changed; leave out --this-session to refuse it in every session of yours.`

`.mesh steering include session <address>` lifts the exclusion of that session address wherever it is, in every
session of yours and in this one:

```text
> .mesh steering include session 0c1d2e3f
Steering from Bea / laptop is no longer refused: the exclusion for every session of yours is lifted.
```

Its help adds: It says which exclusions it lifted, or that there was none to lift.

The line ends `the exclusion for this session is lifted.` or
`the exclusion for every session of yours and the one for this session are lifted.` as the case may be; with none it
prints `<who> is not kept out of steering, in every session of yours or in this one. Nothing was changed.`

TAB offers: for `exclude`, `session `, then after the address `--this-session`; for `include`, `session `, then the
session addresses kept out of steering, the ones kept out of this session only marked `this session`.

### `.mesh steering list`

`.mesh steering list` prints the grants, then the session addresses kept out of steering in every session of yours,
then the ones kept out of this session only, each section reading `none` when it is empty, and last the steering in
effect for this session:

```text
> .mesh steering list
Steering grants:
  Bea  user ID 5ad7e82c41f09b3e6d2a7c58e1b4f093  granted 2h ago  6 per hour (your default)
Kept out of steering in every session of yours:
  Bea / laptop  0c1d2e3f9a8b7c6d5e4f3a2b1c0d9e8f
Kept out of steering in this session:
  none
This session: opt-in: on; switch: on; autonomous: off (config)
```

Its help adds: Each grant shows when it was made and its hourly bound; the exclusions show for every session of yours and for this one.

The last line reads the three settings that decide whether this session takes steers: `opt-in` is
`mesh.steering.enabled`, `switch` is what `.mesh steering on` and `.mesh steering off` set, and `autonomous` is
whether a steer may start a turn here on its own, followed by where that value came from: `session` when
`.mesh steering autonomous` set it, `config` when it follows `mesh.steering.autonomous_turns`. `.mesh config show`
carries the same text in its `steering in this session` row.

TAB offers: nothing.

### `.mesh steering log`

`.mesh steering log` lists the steers this session settled in the last seven days, oldest first: who sent each, its
title (or its question when it has none, cut to one line), who settled it and the answer in full:

```text
> .mesh steering log
Steers settled in the last seven days:
  Bea / laptop  user ID 5ad7e82c41f09b3e6d2a7c58e1b4f093  session address 0c1d2e3f9a8b7c6d5e4f3a2b1c0d9e8f  settled 12m ago
    "Switch the parser tests to the shared fixtures"
    answered by your model: Done; the parser tests use the shared fixtures now.
```

Its help adds: Each shows when it was settled, the user ID and session address that sent it, its title or question, and the answer.

A steer is `answered` or `declined`, by `your model` (through `mesh__answer_steer`), by `you` (with
`.mesh envoy answer` or `.mesh envoy dismiss`) or by `your envoy`. The title, the question and the answer are the
other session's and your model's own words, printed as they stand. With nothing settled the list reads `none`.
Entries older than seven days are dropped.

TAB offers: nothing.

### `.mesh steering on` and `.mesh steering off`

Every session takes steers from the users you granted until you turn steering off for it. `.mesh steering off`
refuses every steer in this session, whatever the grants:

```text
> .mesh steering off
Steering is off in this session: every steer is refused, whatever the grants, and the setting is saved with the session. .mesh steering on turns it back on.
```

Its help adds: It is saved with the session and leaves the grants and exclusions as they are; `.mesh steering on` lifts it.

`.mesh steering on` lets the users you granted steer this session again:

```text
> .mesh steering on
Steering is on in this session again: the users you granted may steer it, and the setting is saved with the session.
```

Its help adds: It is saved with the session; steering still needs mesh.steering.enabled in config.yaml.

When it is not, the line adds
` You have not opted in, so nothing steers it until mesh.steering.enabled is true in config.yaml.` Either command on a
session already in that state prints `Steering is on in this session already. Nothing was changed.` (or `off`). In a
REPL that runs no session, each answers
`This REPL runs no session to save the setting with, so nothing was changed; start or load one with .session first.`

TAB offers: nothing.

### `.mesh steering autonomous`

`.mesh steering autonomous on|off` decides whether a steer may start a turn of your working model in this session
on its own, or waits for the next turn you start:

```text
> .mesh steering autonomous on
Autonomous turns are on in this session: a steer may start a turn on its own. The setting is saved with the session and beats mesh.steering.autonomous_turns; .mesh steering autonomous off changes it.
```

Its help adds: It is saved with the session and beats mesh.steering.autonomous_turns for it; `.mesh steering list` shows the value in effect and where it came from.

`.mesh steering autonomous off` prints the same line with `off` and `a steer never starts a turn on its own`. A
session with no setting of its own follows `mesh.steering.autonomous_turns`, which is `false` unless you changed it.
Setting the value a session already holds prints `Autonomous turns are on in this session already. Nothing was changed.`
(or `off`), and a REPL that runs no session gives the same refusal as `.mesh steering on`.
With autonomous turns on, a steer still starts a turn only at an empty prompt, never over a line you have started
typing; [Mesh](Mesh#steering) says how the REPL and the full-screen UI each decide.

TAB offers: `on` and `off`.

## messaging

Your own words to other sessions, and what they send you. `.mesh messaging send` reaches one session and
`.mesh messaging broadcast` every trusted one; the other session's envoy may answer, and the answer lands in
`.mesh messaging inbox`. `.mesh messaging sent` and `.mesh messaging follow-up` keep track of the questions you asked;
`.mesh messaging sync` fetches what waited for you on a propagation node. The `.mesh envoy questions` and
`.mesh files requests` listings share a section with `.mesh messaging sent` below, and `.mesh messaging follow-up`
shares one with `.mesh envoy answer` under [envoy](#envoy).

### `.mesh messaging send`

`--help` says what comes back: `The receiving session's envoy may answer for its user; the reply lands in your inbox (.mesh messaging inbox).`

`.mesh messaging send <destination> "text"` previews `This sends your text to <name> (<dest8>, trust: trusted) over the mesh.`,
asks `Send it?` (declining prints `Nothing was sent.`) and reports `Sent <id8> to <user> / <session> (<dest8>, via direct|through a mailbox server).`
A peer that said it was leaving the mesh (`left` in `.mesh people list`) is waited on for a path as any other peer, and is
tried over a link only when the network has heard a path to it since it left. When the mailbox server holds the
message for it, or for a peer whose link failed with no path left after asking for a new one, the report says why and
who gets it:
`Sent <id8> to <user> / <session> (<dest8>): <user> / <session> left 2h ago; held at the mailbox server, delivered to any of <user>'s sessions when one syncs. .mesh people list shows when it is seen again.`,
or `<user> / <session> has no route (its last connection failed and it has not been seen since, and a relay that restarted cannot reach it until it is seen again; last seen <age>)` in place of
`<user> / <session> left <age>`. A follow-up with `.mesh messaging follow-up` on a question you asked ends the same way, naming the session by
`<user> / <session>`, except that a reply goes only to the session that asked:
`Sent <id8> to <user> / <session> (<dest8>) as a reply to <id8> (through a mailbox server). <user> / <session> left 2h ago; held at the mailbox server, delivered to the session that asked when it syncs. .mesh people list shows when it is seen again.`
When the first link to the session does not come up in time and the retry's does and carries the message but no
acknowledgement follows, the message may well have arrived late, so it is not stored with a propagation node as well
(that would deliver it twice) and the send says
`Sent to <user> / <session> but no acknowledgement came within <n> s; it may have arrived - .mesh messaging inbox shows a reply`.
A line about a mailbox server names it as `mailbox server <hash8>`, with `(configured)` when `mesh.propagation_nodes`
lists it, never by its full hash: a store that found no path to it ends
`The mesh connection failed: mailbox server 9af2fd91 (configured) is not reachable`.
With no mailbox server known the send is refused at once with
`` `That session is unreachable and no mailbox server is known yet to hold the message for it. Run `.mesh people list` to list the sessions you have seen.` ``
or, when the session said it was leaving the mesh, with the farewell first:
`` `<user> / <session> left <age> ago and no mailbox server is known to hold the message, so it was not sent. It is delivered once a mailbox server is seen or that session is back; .mesh people list shows both.` ``
Nothing waits on a message: its reply, when the session's envoy or human sends one, lands in your inbox
(`.mesh messaging inbox`) as a `reply` in the message's thread, and until it does `.mesh messaging sent` lists the message in
its own section, under `Sent by your sessions` in the state `no reply yet`; a question whose one reply the model collects is `mesh__ask` from a session.
Only trusted sessions are contacted:
`` `<who> is untrusted in your trust list; `.mesh people list` shows the standing. Nothing is sent to a session you do not trust.` ``
A destination not in the peer table is asked of the mesh first, behind
`Looking for <dest8>; Ctrl-C cancels...`; when nothing answers, the message is refused with
`` `Session <dest8> did not answer within 5 s: it may not be running, it may be on a network you have not joined, or it may not have been seen online yet (after a relay restart nothing can reach it until it is). Check the address, or wait until it shows in `.mesh people list`.` ``
and when the answer does not come from a Coyote session, with `<dest8> answered, but not as a Coyote session; check the hash.`
This session's own hash is not asked for: the message is refused at once with
`<own8> is this session's own hash; a session cannot message or ask itself.`
A trusted peer that has not trusted this session in turn refuses the message out loud, and the line says which side
has to act (`<hash>` is your own session hash, the one the peer's owner trusts; the peer's name stays in its quotes):
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this session (<hash>). Its user can run .mesh access trust session <hash> (or .mesh access unblock session <hash> if they blocked this session). (You do trust them.)`
`--yes` counts directly before the destination, as the first word after it, or as the last word after a quoted text
(on either side of `--attach <path>`); after unquoted text, or inside the quotes, it is text to send. In the
[full-screen UI](TUI) a send without `--yes` asks `Send it?` in a dialog that shows the confirmation lines above the
question; `n` or `Esc` sends nothing. `--attach <path> [--force]` works as it does for `.mesh envoy answer`; the attaching line is printed before
`Send it?`, and a reference's lend is taken back if the send fails.

TAB offers: the heard sessions you trust and `--yes`; after the session `--attach `, share-root paths after it, then
`--force`.

### `.mesh messaging broadcast`

`.mesh messaging broadcast "text"` previews
`This sends a bulletin to every session you trust that is reachable right now. Sessions you have not trusted receive nothing.`,
asks `Send the bulletin?` and prints one line per recipient, named `<user> / <session>` as in `.mesh people list`,
followed by a tally:

```text
  Coworker A / review (1a2b3c4d): delivered
  Bob / 5e6f7a8b (5e6f7a8b): through a mailbox server
  0a1b2c3d / 9c8d7e6f (9c8d7e6f): unreachable: <reason>
Bulletin <id8>: 1 delivered, 1 through a mailbox server, 1 unreachable, 0 refused.
```

Each row names its session once, by the label: a `<reason>` that would open on the session (`Session <hash>` for an
unreachable row, the short hash for a throttled one) is printed without that opening.

A recipient that has not trusted this session is counted refused, and its line carries the peer's own refusal in
place of a `refused: <reason>`, in the words `.mesh messaging send` prints for it:
`  carol / 0c1d2e3f (0c1d2e3f): "carol / 0c1d2e3f" (0c1d2e3f) refused the request: it has not trusted this session (<hash>). Its user can run .mesh access trust session <hash> (or .mesh access unblock session <hash> if they blocked this session). (You do trust them.)`

A recipient still busy with a message from you, and one whose wait ran out before the peer could have
stayed silent (your own side was slow, or the answer was still in transfer), keep rows of their own, each with
the sentence `.mesh messaging send` prints for it, and nothing is stored for either:
`  dave (4d5e6f70): throttled, not stored: refused it: it is already answering a message from you (one at a time per user). Try again in a minute.`
``  erin (8a9b0c1d): not stored: The message could not be sent: <reason>. Try again in a minute; `.mesh people list` shows when that session was last seen ``
The tally then adds `, <n> throttled` and `, <n> to retry` (each only when non-zero), for example
`Bulletin <id8>: 1 delivered, 0 through a mailbox server, 0 unreachable, 0 refused, 1 throttled, 1 to retry.`

A bulletin whose upload to a peer had not finished never reached that peer whole, so it is stored with a mailbox
server and counted `through a mailbox server`, as for an unreachable peer.

With no trusted peer reachable:
`` `No trusted session is reachable right now; nothing was sent. `.mesh people list` lists the sessions you have seen.` ``

`--yes` counts as the first word, or as the last word after a quoted text; after unquoted text, or inside the quotes,
it is text to send. In the [full-screen UI](TUI) a broadcast without it asks `Send the bulletin?` in a dialog, with the
notice above the question.

TAB offers: `--yes` (as the first word only).

### `.mesh messaging inbox`

The messages peers sent this session, oldest first, one block per message and a blank line between blocks. Reading
removes nothing: the same messages show the next time, and a message you had not been shown before ends its header
with ` . new`:

```text
message . from Bob / 5e6f7a8b (5e6f7a8b) . direct . 14:02 UTC . thread 3f4a5b6c . new
  build status
  the CI run is green; the log is attached
  file: ci.log (2048 B) -> ~/.cache/coyote/mesh/inbox/<instance id>/5e6f7a8b9c0d1e2f5e6f7a8b9c0d1e2f/ci.log

reply . from Coworker A / review (1a2b3c4d) . via mailbox server . 14:05 UTC . thread 7c9d2e1f
  yes, merged
  answered, awaiting the model

you -> Bob / 5e6f7a8b (5e6f7a8b) . direct . 14:06 UTC . answering 3f4a5b6c
  Read it; the run is green on my side too.
```

The model reads the same inbox with `mesh__check_inbox`, which returns only the messages the model has not read yet.
You and the model each keep your own place, so neither takes a message from the other. The inbox holds the newest 64
messages and lives in memory for this session only: it stays readable after `.mesh off`, and quitting Coyote
empties it.

The header line is painted in the tool-call colour (plain under `NO_COLOR`) and reads, dot-separated: the kind
(`message`, `ask`, `reply` or `bulletin`), `from <user> / <session> (<dest8>)` (named as in `.mesh people list`;
`from unknown ()` for a message that names no source), the route (`direct` over a live connection, or `via mailbox server` when a `mailbox server` held it), the arrival
time, and `thread <id8>`, the conversation the
message belongs to (its own id when it opened one). A reply to something other than the thread's root adds
`reply to <id8>`. A reply your session itself sent, whether its envoy answered the peer, you typed the answer with
`.mesh envoy answer` or you declined it with `.mesh envoy dismiss` (the inbox cannot tell the envoy's answer from yours; the id
answered is the same), heads `you -> <user> / <session> (<dest8>)`
instead, naming the peer it answered, and ends `answering <id8>`, the id it answered; `mesh__check_inbox` marks those
entries `from_self: true`, marked when your session files them, so they stay marked after `.mesh off`. Its disposition
line reads `disposition: answered (you answered; the question is closed)` or `disposition: refused (you declined to answer)`.

The body is indented two spaces and word-wrapped to the terminal width: the title, when any, first, then
the content. Parts and the disposition lines below wrap the same way, their continuation rows hanging under the
label. Parts follow, each indented: `text: <text>`, `data: N bytes`, or `file: <name> (<size> B) -> <path>`
(the staged copy, `~/...` when it is under your home directory) / `fetchable as <path>` (a reference the peer lent,
see [Mesh File Sharing](Mesh-File-Sharing#grants)) / `not kept`; `(N parts dropped)` counts the parts that did not
survive admission. A reply that says more than its text adds `disposition: <word> (<what it means>)` with the word
`answered`, `escalated`, `refused` or `budget_exhausted`, and `retry after: N s` when the peer named a wait. A reply
that answered one of the model's open `mesh__ask` questions ends its block with `answered, awaiting the model`; an
answered question whose reply is no longer in the inbox is listed after the blocks as `answered, awaiting the model:
<id8>, ...`. With nothing there: `Inbox is empty.` If the inbox was full and messages you had not seen left it to
make room, a warning follows on stderr, once: `WARNING: N message(s) were dropped before you read them because
the inbox was full.` The messages you and the model have both read go first.

`.mesh messaging inbox clear` empties the list after
`Clear N messages from your inbox? This cannot be undone.` (`--yes` skips the question); when you have not been shown
some of them the question adds `You have not seen N of them yet.` Messages you and the model have both read leave
the inbox; the ones the model has not read yet stay for it, out of your view, and the question and the result say so:
`Cleared N messages from your inbox. The model has not read 1 message yet; it stays for the model, out of your view.`
With nothing to clear: `Inbox is empty; nothing to clear.` The clear takes exactly the messages the question counted:
one that arrives while the question is open stays, new, as do the ones that arrive afterwards.

`.mesh messaging inbox --purge-files` (node on) removes every file staged under this session's inbox directory after
`Remove N files (<size>) staged under <inbox root>? They are copies other sessions sent; this cannot be undone.` and prints
`Removed N files (<size>) from <inbox root>.`; `--dry-run` lists up to 20 of the paths under
`Would remove N files (<size>) staged under <inbox root>:`. With nothing there: `Nothing is staged under <inbox root>.`
Staged files are never removed any other way; see [Mesh File Sharing](Mesh-File-Sharing#the-staging-inbox).

TAB offers: `clear` and `--purge-files`; after `clear`, `--yes`; after `--purge-files`, `--yes` and `--dry-run` (each
dropped once the other is present).

### `.mesh envoy questions`, `.mesh files requests` and `.mesh messaging sent`

Each prints one section: `.mesh envoy questions` prints `Waiting for YOU` (the questions peers escalated to you),
`.mesh files requests` prints `Access requests`, and `.mesh messaging sent` prints `Asked by your sessions`, followed by
`Sent by your sessions` when a message your sessions sent has no reply yet; the sample shows them in
that order. Each section header carries its count and, once, the commands its ids go
to; a section with nothing in it reads `<title>: none` on its header line. A section with entries ends with one line
pointing at the help that explains its states (`.mesh envoy help`, `.mesh files help`, `.mesh messaging help`):

```text
Waiting for YOU (2)         answer: .mesh envoy answer <id> "<text>" . dismiss: .mesh envoy dismiss <id>
  1. Coworker A / review (1a2b3c4d) asked 2m ago . expires in 6d . id 7c9d2e1f
     "Please delete docs/notes.md."
     envoy asks: Coworker A wants docs/notes.md deleted here; do you want that done?
  2. maki / laptop (2b3c4d5e) asked 8s ago . expires in 6d . steer . no turn yet . id 320b8f7b
     "Please rename src/main.rs to app.rs and commit it."
`.mesh envoy help` says what escalated questions and their states mean.
Access requests (1)         grant: .mesh files grant <id> [--standing] . refuse: .mesh files refuse <id>
  1. Coworker A / review (1a2b3c4d) asked 1m ago . expires in 6d . id 9e8d7c6b
     2 paths
`.mesh files help` says what access requests and grants mean.
Asked by your sessions (2)  collect: mesh__collect --id <id> (the model) . follow up: .mesh messaging follow-up <id> "<text>"
  1. -> Bob / 5e6f7a8b (5e6f7a8b) 3m ago . open . session left 1m ago . id 3f4a5b6c
     "Please rename the branch before you merge it."
  2. -> Bob / 5e6f7a8b (5e6f7a8b) 1h ago . open . id 8d9e0f1a
     "Which tests still fail on main?"
     asked by you / temp . collect it from that session
Sent by your sessions (1)   follow up: .mesh messaging follow-up <id> "<text>"
  1. -> Bob / 5e6f7a8b (5e6f7a8b) 20m ago . no reply yet . id 4ee2af25
     "Can you review the release notes?"
`.mesh messaging help` says what the states of a question mean.
```

The section headers are painted in the tool-call colour (plain under `NO_COLOR`). Entries are numbered within their
section. A peer's question or access request reads `<user> / <session> (<dest8>) asked <age> . expires in <span> . id <id8>`; a
question your session asked reads `-> <user> / <session> (<dest8>) <age> . <state> . id <id8>`. The peer is named as in
`.mesh people list` (the short hashes standing in for a user or session with no name, so an asker nobody named
reads `<user8> / <dest8> (<dest8>)`, one of your own sessions running on this computer reads
`you / <session> (<dest8>)`, and a user you named reads `<name> / <session> (<dest8>)`), the age is relative, and `expires in <span>`
is the time the entry has left (`6d`, `23h`, `12m`,
`45s`). A question filed as a steer (see [steering](#steering)) carries one more mark between the expiry and the id:
`. steer . turn begun` once a turn of your working model was started for it on its own, or `. steer . no turn yet`
while none has, so the entry reads
`<user> / <session> (<dest8>) asked <age> . expires in <span> . steer . no turn yet . id <id8>`. Answering or
dismissing a steer here settles it as yours, and `.mesh steering log` lists it. An asked question's state is `open`, `escalated: that session's user has been asked` or `answered, awaiting
the model`. A message your session sent is listed the same way under `Sent by your sessions`, in the state `no reply yet` until its reply arrives, which
closes it, so it never reads `answered` and has nothing to collect; follow up on it like a question. An `open`, `no reply yet` or `escalated` entry
whose peer said it was leaving the mesh carries `. session left <age>` after the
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
refusal says how those entries clear (see `.mesh envoy answer`). The `Asked by your sessions` header names how a reply is
collected (the model calls `mesh__collect`) and how to follow up with `.mesh messaging follow-up`.

`Asked by your sessions` also lists the questions your other sessions on this config dir asked (every session keeps its
own; they share one identity). Such an entry carries one more line naming the session that asked it:
`asked by you / <session>` while that session runs, `asked by you / <session> (ended)` once it has ended, or
`asked by another session` when this computer no longer lists it, then `collect it from that session`. Only the session
that asked a question can collect its reply or follow it up; `.mesh messaging follow-up <id>` on such an entry is refused with the
session's name and the command to run there (for an ended session, resume it with `.session <session>` and `.mesh on`
first); for a session this computer no longer lists, nothing here can, and the question expires 7 days after it was
sent.
`Sent by your sessions` lists your other sessions' messages the same way, the line reading `sent by you / <session>` (or
`sent by you / <session> (ended)`, `sent by another session`) then `follow up from that session`, since a message has
no reply to collect; following one up here is refused with `Message <id> was sent by <session>, not this session; only
the session that sent it can follow up` and the same command to run there.

Questions peers escalated and their access requests expire 7 days after they arrive. The node sweeps the expired ones
once an hour and again at the top of `.mesh envoy questions`, `.mesh files requests` and `.mesh messaging sent`, so a row you see is one you can still act on, and prints one idle
line for each (a store already holding its 256-row cap lets the oldest rows go unannounced):
`[mesh:message] question <id8> from <name> expired unanswered` or
`[mesh:message] access request <id8> from <name> expired`. The peer is told nothing when a question expires;
`.mesh envoy dismiss <id>` closes one earlier and tells the asker you declined.

TAB offers: nothing.

### `.mesh messaging sync`

A sync asks a mailbox server (an LXMF propagation node) for the messages it holds for you. Your session runs one on its own: once a
mailbox server is known after it joins (the servers seen before a restart are kept for a day, so one seen within
that day is asked at once; otherwise it waits for an announce, checking every 15 seconds without printing anything)
and then every
`mesh.propagation_sync_interval_secs` seconds (default 300; `0` and `announce: false` both turn this off, see
[Mesh Configuration](Mesh-Configuration#propagation_sync_interval_secs)). While the
REPL is idle a sync that brought something in prints one `[mesh:propagation] synced 1 message from <node8>: 1 delivered`
line (presence, duplicates, discarded, deferred and left-on-the-node counts are added when non-zero; `presence` counts
the farewells a sync picked up, which mark their sender `left` and never reach the inbox); a sync that found nothing
prints nothing, and
a sync that failed prints `[mesh:propagation] sync from <node8> failed: <reason>` once per node, however the syncs
alternate between nodes, not again until that node fails another way or a sync from it succeeds. `.mesh messaging sync` runs one now, prints
`Asking the nearest mailbox server for held messages; Ctrl-C cancels...`, then an empty line, then either
`Nothing held for you at mailbox server <node8>.` or
`Fetched from mailbox server <node8>: N listed, N wanted, N received, N delivered, N duplicates, N discarded, N deferred.`
(with `, N presence` after `N delivered` when it is non-zero, here and in the line below)
followed by the one pointer line `` `.mesh messaging help` says what the sync counts mean. ``; `.mesh messaging help`
spells out each count.
With two or more pinned nodes filed (see
[`mesh.propagation_nodes`](Mesh-Configuration#propagation_nodes)) it asks each of them in turn instead, printing
`Asking each of your N configured mailbox servers for held messages; Ctrl-C cancels...` and then one of the lines
above per node; a node that fails does not keep the next from being asked.
A held reply to a question another of your sessions asked, or in a thread it had, is left on the mailbox server for
that session (see [Mesh](Mesh)): the line then reads
`Fetched from mailbox server <node8>: N listed, N wanted, N received, N delivered, N duplicates, N discarded, N deferred. N left on the mailbox server for another of your sessions.`,
and a later sync of this session does not ask for it again, saying
`Nothing new held for you at mailbox server <node8>: N listed, N already processed, N left on the mailbox server for another of your sessions.`
While the automatic sync is running it prints `A sync is already running; wait for it to finish.` and succeeds; a
sync held by another Coyote process of the same identity is reported the same way. With no mailbox server seen
yet it is an error:
`` `No mailbox server has been seen on the mesh yet, so there is nothing to fetch from. ...` ``.
A mailbox server whose allowed list lacks your user ID says so at once:
`` `Mailbox server <node8> requires authorisation (auth_required) and its allowed list does not include your user ID <identity>. Ask the mailbox server's operator to add it` ``.
One that no link comes up to (a server that is restarting, or out of reach) ends the sync with
`` `Mailbox server <node8> did not open a connection within 10 s; it may be restarting or out of reach. The automatic sync retries every 300 s, or run .mesh messaging sync again; .mesh config show shows when it is seen again` ``,
naming the configured interval; with the automatic sync off the middle sentence is only `Run .mesh messaging sync again`.
One that does not answer the request for its message list at all ends the sync with
`` `Mailbox server <node8> did not answer the request for its message list within 60 s, so it may be down, busy or out of reach on this path (a mailbox server that does not allow your user ID refuses it rather than staying silent); .mesh messaging sync tries again, and .mesh config show shows when it was last seen` ``,
or, when the link to it closes first (the usual end for a node that stopped answering),
`` `The connection to mailbox server <node8> closed before it answered the request for its message list, so the mailbox server stopped answering or the way to it broke; .mesh messaging sync tries again, and .mesh config show shows when it was last seen` ``.
The automatic sync prints any of these three lines once per run of failures, as above, and writes it to the log at
most once an hour per node.
Synced peer messages land in the inbox like any other; a message whose sender has not announced since your session
started is kept on the mailbox server until it has been seen on three syncs and at least an hour (one peer
heartbeat) has passed since the first; then it is dropped. While a body is waiting like that the node syncs again
after 15 seconds, then 30, 60 and so on up to the interval. With more than 64 messages held, the next page is fetched
shortly after the last (`.mesh messaging sync` says `More may be held; run .mesh messaging sync again.`); a sync that found only
messages already processed says `Nothing new held for you at mailbox server <node8>: N listed, all already processed.`, and one
the node listed messages for but served none of says
`Mailbox server <node8> lists N messages for you and N were asked for, but none were served; run .mesh messaging sync again or check its logs.`
A Coyote that has seen no mailbox server within the last day waits for one's next announce (the node's announce_interval
apart, see [Mesh Deployment](Mesh-Deployment#propagation-nodes)); `.mesh messaging sync` is refused until then too.

> **Note:** this verb used to be spelled `.mesh files fetch`. `.mesh files fetch` now fetches a file from a peer (below); the old
> spelling with no arguments prints the file verb's usage.

TAB offers: nothing; the verb takes no arguments.

## envoy

Your envoy answers other sessions for yours. The status card is the structured, model-free half of what other
sessions learn about this one, served to trusted sessions that ask; the brief is what your envoy answers them from
and is never served as such ([Mesh](Mesh#the-brief) explains the two side by side). `.mesh status` works the card,
`.mesh envoy brief` the brief. A question your envoy passes to you is listed by `.mesh envoy questions` (see
[`.mesh messaging sent`](#mesh-envoy-questions-mesh-files-requests-and-mesh-messaging-sent)) and answered with
`.mesh envoy answer` or turned down with `.mesh envoy dismiss`; `.mesh envoy memory forget` wipes what it remembers.

### `.mesh envoy brief`

Bare `.mesh envoy brief` prints `brief mode: <auto|manual|off>`, a `sections:` line and the brief as your envoy answers
peers from it, or `No brief is assembled yet: it is built at the first turn boundary after the mesh is on.`
Under `off` it prints `No brief is assembled in off mode: your envoy answers other sessions with nothing about this session behind it; sessions that ask still get the status card. .mesh envoy brief auto or .mesh envoy brief manual turns it back on.`
The `sections:` line names the five parts in order, present or not, separated by a dot: `card` or `card (empty)`;
`digest (as of <time>)`, `digest (none yet)` under auto, or `digest (not used in <mode> mode)`; `session notes`,
`session notes (none; the model writes them with mesh__envoy_note)` under auto, or
`session notes (not served in manual mode, which keeps model-written text out)`; `your note` or
`your note (none; .mesh envoy brief note "text" sets it)`; `todo` or `todo (empty)`. The subcommands work with the node
on or off:

- `.mesh envoy brief note "text"`:
  `` `Note set; your envoy includes it the next time it answers another session (with the card and, in auto mode, the digest). Run `.mesh envoy brief` to see what your envoy answers from.` ``
  Under `off` the note is kept but no brief carries it, and the bare verb shows no sections, so the confirmation names the modes that will carry it:
  `` `Note set, but brief mode is off, so your envoy does not include it until `.mesh envoy brief auto` or `.mesh envoy brief manual`; then it goes with the card (and, in auto mode, the digest).` ``
- `.mesh envoy brief note clear`:
  `` `Note cleared; your envoy answers other sessions without it from now on. `.mesh envoy brief note "text"` sets a new one.` ``
- `.mesh envoy brief auto|manual|off`:
  - auto: `Brief mode is auto for this session: your envoy answers other sessions from the status card, the session digest, your note and the todo list (the digest is model-written, so it spends tokens). config.yaml is not changed; the change applies at the next turn boundary. Run .mesh envoy brief to see the sections.`
  - manual: `Brief mode is manual for this session: your envoy answers other sessions from the status card, your note and the todo list; no model spend. config.yaml is not changed; the change applies at the next turn boundary. Run .mesh envoy brief to see the sections.`
  - off: `Brief mode is off for this session: no brief is assembled, so your envoy answers other sessions with nothing about this session behind it; sessions that ask still get the status card. config.yaml is not changed; the change applies at the next turn boundary. .mesh envoy brief auto or .mesh envoy brief manual turns the brief back on.`

TAB offers: `note `, `auto`, `manual`, `off`; after `note`: `clear`.

### `.mesh envoy answer` and `.mesh messaging follow-up`

`<id>` is the whole id or any 8 or more of its first characters, as long as they begin only one pending id (a question
or access request a peer sent, or a question you asked), in either case; `.mesh envoy dismiss`, `.mesh files grant` and
`.mesh files refuse` take it the same way, and everything the command prints or sends uses the whole id as you hold it.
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
`` <id> leaves `.mesh files requests` when it expires `` in its place, and a question you asked, which no verb clears,
is named as such and takes away the advice to act on it first.

`.mesh envoy answer <id>` first prints the question's block (who asked, when, the text and the envoy's framing), so you read
what you are answering. The block's header is painted in the tool-call colour (plain under `NO_COLOR`) and reads,
dot-separated: the state (`awaiting your answer` for a peer's question, the `.mesh messaging sent` state for one you
asked), `<name> (<dest8>)`, `asked <age>` for a peer's question or `sent <age>` for one you asked, `id <id8>`,
and for a peer's question `expires in <span>`. The question, then `envoy asks: <what the envoy wanted decided>`, then
the next command with the whole id, `answer: .mesh envoy answer <id> "<text>"`, follow indented two spaces. With `"text"` on
the line it then prints
`Sending your answer to <user> / <session> (<dest8>) over the mesh...`, then an empty line, then
`Answered <id8>.` for a question a peer escalated to you; `.mesh messaging follow-up` on a question you asked or a
message you sent prints `Sending your follow-up to <user> / <session> (<dest8>) over the mesh...`, then an empty line, then
`Sent <id8> to <user> / <session> (<dest8>) as a reply to <id8> (via direct|through a mailbox server).`
Without text, a terminal gets the prompt `Your answer:`; the typed text
is sent the same way, and an empty answer or a cancelled prompt (Esc, Ctrl-C) prints
`Nothing was sent: the answer was left blank or cancelled. Answer later with .mesh envoy answer <id> "<text>".`, and the
question stays open. When standard input is not a terminal there is no prompt, and the bare form is refused:
`` `.mesh envoy answer <id>` needs the text to send, and standard input is not a terminal, so there is no prompt to type it into; pass it on the line: `.mesh envoy answer <id> "<text>"`. ``
An unknown id is refused before any block is printed:
`` `No open question has id <id>. `.mesh envoy questions` and `.mesh messaging sent` list the ones you know about.` ``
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

TAB offers: the open question ids (the ones peers escalated, then your own asked ids; never access requests),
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
`` `No open question has id <id>. `.mesh envoy questions` and `.mesh messaging sent` list the ones you know about.` ``
An access-request id is sent to the verbs that decide one:
`` `<id>` is an access request, not a question; decide it with `.mesh files grant <id>` or `.mesh files refuse <id>` ``
An id of a question you asked is refused too, since only the peer's reply closes it:
`` `<id> is a question you asked, not one escalated to you; it closes when that session replies or its timeout passes. `.mesh messaging sent` shows it until then.` ``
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
`` No open questions to dismiss; `.mesh envoy questions` lists what you know about. `` Once confirmed, it prints
`Telling <N> askers that you declined over the mesh...`, then an empty line, then the sends run (`1 asker` when one
is open); `--silent` sends nothing and prints no progress line. A send that fails, or a hold the envoy has on a question,
leaves that question filed and the loop goes on; the summary reads
`Dismissed <N>; .mesh envoy questions shows what is still open.`,
`Dismissed <N>; .mesh envoy questions shows what is still open; <N> could not be told and stay pending: <id>, <id>. Retry, or .mesh envoy dismiss --all --silent.`
(with `--silent`: `Dismissed <N>; .mesh envoy questions shows what is still open; <N> stay pending: <id>, <id>. Retry with .mesh envoy dismiss --all --silent.`) or
`Dismissed <N>; .mesh envoy questions shows what is still open; <N> still being answered by the envoy: <id>, <id>. Dismiss each with .mesh envoy dismiss <id> once its hold lapses.`;
when questions were both held and stayed, the two clauses chain in that order, held first.

TAB offers: the open escalated questions, one row each: `<id8> . <name> (<dest8>) . <age> . "<question>"`.

### `.mesh envoy memory forget`

What the envoy remembers of a trusted session's threads, and how to turn that off, is on
[Mesh](Mesh#conversation-memory); here is the one command that touches it at will. `.mesh access forget user` is the
access command that erases a user, memory included; see [`.mesh access forget`](#mesh-access-forget).

`.mesh envoy memory forget <user|all> [thread] [--yes|--dry-run]` forgets the conversations the envoy remembers: every
thread of one user, one of their threads, or everything. The user is a name you gave them, their 32-hex user hash as
`.mesh people list` and `.mesh access requests` list it (either case), or a unique prefix of at least 8 characters of
one you know or the stores remember; the thread is the id a dry run lists. `all` takes no thread. It needs
neither the node nor `mesh.envoy_memory.enabled`: the records outlive both, so a store left by an earlier config is
reached, and the verb sweeps every instance's store under `<cache dir>/mesh/envoy-sessions/` (a fork's, a re-keyed
instance's) rather than the one the running node serves.

`--dry-run` lists what would go and changes nothing. For `all`, one row per identity, the hash in full so it can be
pasted back:

```text
Would forget 3 remembered conversations of 2 users:
  1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d  2 conversations
  5e6f7a8b9c0d1e2f5e6f7a8b9c0d1e2f  1 conversation
This was a dry run; nothing changed.
```

For one identity, one row per thread:

```text
Would forget 2 remembered conversations of user 1a2b3c4d:
  deploy-notes
  release-2026-09
This was a dry run; nothing changed.
```

For one thread there is nothing to list: `Would forget the remembered thread 'deploy-notes' of user 1a2b3c4d.`

Without `--dry-run` the same listing is printed under `Forgetting ...:` (nothing for a single thread), then the verb
asks, defaulting to No; `--yes` skips the prompt, and without a terminal on stdin it is required
([Conventions](#conventions)). `all`, one identity and one thread confirm the same way:

```text
Forgetting 3 remembered conversations of 2 users:
  1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d  2 conversations
  5e6f7a8b9c0d1e2f5e6f7a8b9c0d1e2f  1 conversation
Forget 3 remembered conversations of 2 users? This cannot be undone.
Forgot 3 remembered conversations of 2 users.
```

The result reads `Forgot 2 remembered conversations of user 1a2b3c4d.` or
`Forgot the remembered thread 'deploy-notes' of user 1a2b3c4d.`; when several instance stores held the same
thread, or one store held it for several instances of the identity, more records went than conversations were
counted and the record count follows:
`Forgot 3 remembered conversations of 2 users (4 records across your sessions' stores).` The result is read back
from the stores after the sweep, not taken from the listing: a store that refuses the wipe (its directory read-only)
is logged, and what it still holds is named instead of `Forgot ...`, with what did go first when anything did:
`Forgot 2 records, but 1 remembered conversation could not be forgotten; see the log for the store that refused, then run .mesh envoy memory forget 1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d again.`
(the remedy repeats the scope asked: `all`, the identity, or the identity and thread). A store whose index cannot be
read is counted as such in the listing and the result (`... and 1 store whose index cannot be read`): `all` empties it
unread, record files and index alike, while an identity or thread scope leaves it as it is and says so, naming
`.mesh envoy memory forget all` as the way to empty it. `all` also removes record files that no index names, counting them
(`1 record file that no index names`). No at the prompt prints `Nothing was changed.`

With nothing to forget: `The envoy remembers nothing.`, `The envoy remembers nothing of user 1a2b3c4d.` or
`The envoy remembers no thread 'deploy-notes' of user 1a2b3c4d.`; when a store could not be read, an identity or
thread scope says `... in the stores that can be read.` and adds `1 store whose index cannot be read is left as it is
and may hold more; run .mesh envoy memory forget all to empty it.`

Refusals: `--yes` with `--dry-run`, a thread after `all`, or a third positional answer `Unexpected '<token>'.` and
the usage; a bad hash
`` `'<token>' is not a user ID: expected a user ID or a unique prefix of one `.mesh access requests` and `.mesh people list` list (8 or more characters).` ``;
a bad thread
`` `'<thread>' is not a thread id: expected 1 to 64 characters from `[0-9A-Za-z_.:-]`, as `.mesh envoy memory forget <user> --dry-run` lists them.` ``;
any sub-verb but `forget`
`` `'<sub-verb>' is not a `.mesh envoy memory` command; `forget` is the one it takes.` `` Bare `.mesh envoy memory` and
`.mesh envoy memory forget` print the usage.

TAB offers: `forget `, then the identities the stores remember, each labelled by the heard peer's display name when
the node knows it, else its 8-hex short, with its count (`Bo . 2 conversations`, `1a2b3c4d . 1 conversation`); with
the node on, the trust list's identities the stores hold nothing of follow, less the blocked, as
`<label> . nothing remembered` (the user's name, else the 8-hex short); `all` (`every remembered
conversation`) is last. After an identity, its threads; then `--yes` and `--dry-run` (each dropped once the other is
present).

## files

The policy (two share files, deny wins, the built-in deny, the protected set, grants, the staging inbox, what a
peer can learn) is on [Mesh File Sharing](Mesh-File-Sharing); here is what each verb prints. The mutations and the
peer verbs need the node on; `.mesh files list` does not. Before a turn (one prompt from you and the model's answer to
it) has completed in the session every one of them answers
`The share root is unknown until a turn completes in this session; run one, then try again.`

### `.mesh files allow`

`.mesh files allow <pattern>` reports the pattern's reach, `` `docs/**` matches N file(s) under <root>. ``, then its
intent, `` Will write to <path>: allow `docs/**` for every trusted session. `` (`for user or session <id8>` with `--peer`;
`, and an override lifting the built-in deny for it` with `--force`; `Would write` under `--dry-run`; `(created)`
after a path that does not exist yet). A pattern starting with `**` or matching more than 100 files asks
`` Share N files matching `docs/**` with every trusted session? ``. On success:
`` Allowed `docs/**` for every trusted session; written to <path>. `` A rule already in that file:
`` `docs/**` is already allowed for every trusted session in <path>; nothing was changed. `` A directory, a protected
directory, a file under the built-in deny without `--force`, a symlink in the pattern and a hash in the pattern's
place are each refused with the sentence that teaches the right spelling; they are on
[Mesh File Sharing](Mesh-File-Sharing#mesh-files-allow).

TAB offers: share-root paths (directories with a trailing `/`) while the mesh is on, then `--peer `, `--force`,
`--global`, `--workspace`, `--yes`, `--dry-run`, each pair dropping once its partner is typed; `--peer <TAB>` offers
the destination records, then the trusted identities.

### `.mesh files deny`

`.mesh files deny <pattern>` reports the reach, then `` Will write to <path>: deny `src/vault/*` to every session. ``, asks
`` Deny N files matching `src/vault/*` to every session? `` for a broad pattern, and prints
`` Denied `src/vault/*` to every session; written to <path>. `` A hash in the pattern's place is redirected:
`` `.mesh files deny` takes a file pattern, not a session; to refuse the session <dest8> run `.mesh access block session <destination>`. ``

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
per rule, columns `kind`, `pattern`, `layer` and `note`, the note being `every trusted session`, `only <id8>`,
`lifts the built-in deny for this file` or `ignored: overrides are honoured from the global file only`. With no rules:
`` No share rules in <global> or <workspace>. `.mesh files allow docs/**` shares docs/ with every trusted session. ``
`--peer <hash>` keeps the rules that apply to that user or session; `--effective` prints `Files <audience> can fetch from <root>:`
and a `path` / `verdict` table, the verdict `shared` for a file a fetch would get and `built-in deny`, `denied`,
`protected` or `not allowed` where it would be refused, or `Nothing resolves: no allow rule names an existing file under <root>.`
`--effective --all` lists every file under the root, whether an allow names it or not, under
`Every file under <root> and what it is to <audience>:` with a line explaining the five verdicts, and stops at 200
rows; `.mesh files list --all` alone is refused with
`` `--all` works with `--effective`: run `.mesh files list --effective --all`. ``
Samples are on [Mesh File Sharing](Mesh-File-Sharing#mesh-files-list).

`.mesh files list <session> [--prefix <path>] [--next <cursor>]` asks a trusted session which files it shares with you,
as `mesh__list` does: it prints `Asking <user> / <session> (<dest8>) which files it shares with you; Ctrl-C cancels...`,
then an empty line, then one page, a line per file (`` `<path>` . <size> bytes . sha256 <hex> ``), then
``.mesh files fetch <dest8> <path>` fetches one into your session's staging inbox.``. Samples are on
[Mesh File Sharing](Mesh-File-Sharing#mesh-files-list-session).
A file pattern in the session's place (a word with `*`, `?`, `[`, `]`, `{` or `}` that names no user or session you
know) asks nothing and prints
`` '<pattern>' is a file pattern, not a session. `.mesh files list` shows what you share; `.mesh files list <session> --prefix <path>` narrows what a session shares with you. Nothing was listed. ``

TAB offers: the heard sessions you trust (before any flag), `--peer `, `--effective`, and `--all` once `--effective`
is typed.

### `.mesh files grant` and `.mesh files refuse`

Both take the id of an access request from `.mesh files requests` or the `[mesh:access]` notification, whole or as any 8 or
more of its first characters, as `.mesh envoy answer` takes it. An id of a question you asked is refused with the line
`.mesh envoy dismiss` gives it. `.mesh files grant <id>` prints `` Paths asked for: `<path>`, ... ``,
`Sending your answer to <user> / <session> (<dest8>) over the mesh...`, then an empty line, then
`Granted <id8>: N paths for <dest8> until <rfc3339>, each fetchable once (via direct|through a mailbox server).`; `--for 30m|2h|1d`
sets the life (past 30 days: `` `--for` is capped at 30d; a longer grant is `--standing`. ``); `--standing` writes an
allow per path for the requesting identity instead (`` Will write to <path>: allow `<path>`, ... for user <id8>. ``,
`Granted <id8>: N paths for <dest8>, standing; written to <path> (via ...).`). A path a rule would refuse even once
granted stops the verb:
`` `<path>` would not be served even once granted (<reason>); refuse the request with `.mesh files refuse <id>`, or lift the rule first. ``
`.mesh files refuse <id>` prints `Refused <id8>: N paths for <dest8> (via ...).` A question's id is redirected:
`` `<id>` is a question, not an access request; answer it with `.mesh envoy answer <id>` ``; an unknown one:
`` No open access request has id <id>. `.mesh files requests` lists the ones you know about. ``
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
your side `.mesh files list` lists your files, and `.mesh files list <session>` that session's). A reason with spaces must be quoted: an unquoted
`--reason need the file` sends the reason `need` and asks for
the paths `the` and `file`. A request that breaks a rule is refused before anything is asked, e.g.
`The access request was not sent: reason is longer than the cap allows. Shorten the reason to at most 500 characters.`
A path the wire grammar refuses (`/docs/a.md`, `./docs/a.md`, `../x`) gets
`The access request was not sent: a path is not a wire path. Spell each path relative to that session's share root, /-separated, as mesh__list shows it or that session's own .mesh files list --effective --all prints it.`
Repeated paths are asked for once. The verb confirms first (`Ask <dest8> for 2 path(s): docs/a.md, docs/b.md?`;
`--yes` skips it, and without a terminal the verb needs it), prints `Nothing was sent.` when declined, then
`Asking <dest8> for <n> path(s); Ctrl-C cancels...`, then an empty line, then one line with the request's id:

- `request <id8> to <dest8>: pending (the decision arrives as an idle line; .mesh messaging inbox lists it)`, or, when the peer
  did not answer over the link and a mailbox server holds the request,
  `request <id8> to <dest8>: pending; no answer over the connection, so a mailbox server holds it until <dest8> fetches it (the decision arrives as an idle line; .mesh messaging inbox lists it)`;
  for a peer that said it was leaving the mesh (tried over a link only when the network has heard a path to it since it
  left) or whose link failed with no path left after asking for a new one, the held line says so instead:
  `request <id8> to <dest8>: pending; <dest8> left 2h ago; held at the mailbox server, delivered to any of <dest8>'s sessions when one syncs (the decision arrives as an idle line; .mesh messaging inbox lists it)`;
- `request <id8> to <dest8>: granted until <rfc3339>: .mesh files fetch <dest8> docs/a.md`, ending
  `, then the same for the other <n> path(s).` when more than one path was granted;
- `request <id8> to <dest8>: refused: this request is already waiting with <dest8>; wait for its decision (it arrives as an idle line).`
  or `request <id8> to <dest8>: refused: <dest8> holds as many of your requests as it allows; wait for a decision on one, then ask again.`

A decision the peer's human takes later arrives as a `[mesh:reply]` idle line and is filed in the inbox. Ctrl-C while
the verb waits for a route prints `Request interrupted; nothing was sent.`; after the `Asking` line it prints
`Request interrupted; it may still reach <dest8>. If it does, the decision arrives as an idle line; .mesh messaging inbox lists it.`
An untrusted session is refused with the trust refusal and the tail
``Nothing is asked of a session you do not trust; `.mesh access trust session <destination>` trusts it.``
(for a session whose user is blocked:
``Nothing is asked of a session you do not trust; `.mesh access unblock user <identity>` and then `.mesh access trust session <destination>` trust it.``).

TAB offers: the heard sessions you trust, then the paths of the last `mesh__list` listing from that session
(`<size> B . listed <age>`), each path once and none already typed, then `--reason ` and `--yes`, each once; nothing
right after `--reason`.

### `.mesh files fetch`

`.mesh files fetch <destination> <path>` fetches one file a trusted peer shares into the staging inbox, never into the
tree. It prints `` Fetching `<path>` from <user> / <session> (<dest8>) over the mesh (up to 120 s)... ``, then an empty line, then
`` Staged `<path>` from <user> / <session> (<dest8>): N bytes, sha256 <hex>, at <inbox path>. `` with
`The file is that session's; move it into the tree yourself if you want it there.` A path the peer does not share:
`` <user> / <session> (<dest8>) did not serve `<path>`: either it is not shared with you or it does not exist there - a session never says which. To get it, ask the user of <user> / <session> (<dest8>) to run .mesh files allow <path>, or let the model request access with mesh__request_access. ``
Before that generic sentence, what you remember about that session is checked, nothing on the wire changing: an
attachment reference it already fetched answers
`` `<path>` was a one-time attachment from <user> / <session> (<dest8>) and you already fetched it (staged at <inbox path>). Ask for it again with .mesh messaging send <dest8> if you need a fresh copy. ``
(` That copy is no longer at that path.` follows when the staged copy is gone), then a grant it was given that has run out answers
`` The grant for `<path>` from <user> / <session> (<dest8>) expired at <time>; ask again with mesh__request_access, or ask the user of <user> / <session> (<dest8>) to run .mesh files allow <path>. ``.
A one-time attachment you already fetched is answered from your own records before any `Fetching ...`
line and without asking the peer, unless a grant on the path is still running, the path was on a `mesh__list` page
heard since the peer's last unprefixed first page, or the peer attached it again and that attachment is not fetched
yet. The answer is the already-fetched sentence above (with the same gone-copy tail) followed by
`` This was answered from your own records without asking <user> / <session> (<dest8>); if <user> / <session> (<dest8>) now shares it some other way, a mesh__list call from the model that lists the path (following its cursor if needed) lets the next fetch ask <user> / <session> (<dest8>). ``
The paths heard across `mesh__list` pages are kept until the next unprefixed first page with no cursor, which starts
them again, so a path the peer stopped sharing drops out; at most 512 paths are kept per peer, the oldest heard going
first.
The expired grant is still read only after the peer answers `not_shared`.
Too large: `` <user> / <session> (<dest8>) serves files of at most <limit> bytes and `<path>` is larger. Ask the user of <user> / <session> (<dest8>) for a smaller copy, or for the file another way. ``
A peer without file service: `<user> / <session> (<dest8>) does not share files; it may run an older Coyote or have sharing off. .mesh people info <dest8> shows what its last status card advertises; ask the user of <user> / <session> (<dest8>) to upgrade or turn sharing on, then try again.`
`--if-sha256 <hex>` with
the hash of the copy you hold answers `` That session's copy of `<path>` still has the sha256 you hold; nothing was fetched. ``
when nothing changed. A session you do not trust is refused with the trust refusal and the tail
`Nothing is fetched from a session you do not trust.`

TAB offers: the heard sessions you trust, the ones whose last status card lists the `fetch` capability tagged
`... . fetch` and none hidden for a card not heard yet, then the paths you have a claim on from that session -
unfetched attachment references (`attachment from <msg id8>, not fetched`), unexpired grants (`granted until <time>`
or `granted, standing`), then the last `mesh__list` listing (`<size> B . listed <age>`), each path once - then
`--if-sha256 `.

## config

Your mesh settings and your key. `.mesh config show` lists the settings, your hashes and how your session is joined;
`.mesh config rotate-identity` replaces your key. Nothing here changes `config.yaml`.

### `.mesh config show`

The bare form works with the node off, when the line `mesh: off - .mesh on joins` comes first. It prints one
`key` / `value` table: every `mesh:` key with the value in effect (`digest_prompt` shows `default` or `custom`, a
zero cost ceiling shows `0 (off)`; the `about`, `fetch.inline_max_bytes`, `fetch.max_bytes`, `fetch.inbox_dir` and
the six `envoy_memory.*` rows are among them), then a `reach` row, then, with the node on, the node facts. The
`reach` row reads `via the mesh service at 127.0.0.1:37428 - rnstatus shows what it reaches`: the node reaches as far as the
local rnsd does, and only its own `rnstatus` knows what lies beyond it. With the node off it names the rnsd
`mesh.rnsd` resolves to; with the node on, the rnsd it is connected to, and while that rnsd is not connected the row
reads ``nothing reachable yet (the mesh service is not connected; the `rnsd` row below says why)``. The node facts, shown here without the
settings rows above them in the same table, look like this:

| key | value |
| --- | --- |
| user ID | `<user hash>` |
| session address | `<session hash>` |
| session id | `<session id>` |
| rnsd | `127.0.0.1:37428  connected` |
| joined | `<age>` |
| last seen | `<age> (next in <span>)` |
| envoy memory | 0 conversations, 0 users |
| propagation_nodes | none heard yet |

While the node is on, the `rnsd  <endpoint>  <state>` row shows the local rnsd the node joined through, its endpoint
(`127.0.0.1:37428`, or the abstract socket `@rns/default` on Linux and Android) and its state, in the same words
as the `.mesh status` line: `connected`, `connecting` (the client has not connected and no dial has failed yet),
`not running, retrying: <reason>` (the client's last dial found no rnsd there, `<reason>` being
`nothing is listening at <endpoint>` or `no mesh service socket at <endpoint>`, and it redials every 2 s),
`connecting, retrying: <reason>` (the client's last dial failed another way, `the mesh service did not answer` or the I/O error
the dial met, and it redials every 2 s) or
`lost, retrying: <reason>` (the connection ended after the node attached; the transport redials it;
`<reason>` is `the mesh service closed the connection`, `the connection was reset`, `the connection timed out`, the I/O error, or
`the connection ended` when the client names no cause).
With the node off there is no `rnsd` row; the `rnsd.instance` and `rnsd.port` settings rows say which rnsd the node
would join.

`joined` is how long ago your session joined (`12m ago`). The `last seen` row was labelled `last announce` before the
rename, and means the same: `last announce` is how long ago your session last sent an
announce of any kind (the start announce, a connect or reconnect, or the hourly heartbeat) and how long until the
heartbeat's next tick, as `<age> (next in <span>)`: the heartbeat ticks every 61 minutes from the moment the node
joined, and an announce between ticks does not move it. With `announce: false` the row reads ``never (`announce` is off)``.

Two rows appear only when there is something to report. `earlier user IDs`, after the `user ID` row, counts the
identities retired by `.mesh config rotate-identity` and names the latest (`1 (latest <short> rotated 3d ago)`; `unreadable: <error>`
when the file cannot be read). `key changes`, after `last seen`, reads
`N session(s) came online under another user ID; see .mesh people list` when any record is marked, a denied one included.

`propagation_nodes[i]` rows list each propagation node heard with its hop count and age, nearest first; the node
posts to the top one, see [Propagation nodes](Mesh-Deployment#propagation-nodes) for the rule. `envoy memory` is
`off` while `envoy_memory.enabled` is false, else how many conversations of how many identities this instance's
store holds (`3 conversations, 2 users`), or `unreadable: <error>` when the store cannot be read. The count is
this instance's store alone; `.mesh envoy memory forget all --dry-run` shows the total across every instance store under
the cache directory. See [Conversation memory](Mesh#conversation-memory).

`.mesh people info <who>` needs the node on. Given a user (their name, or a user ID), it prints `user: <name> (<where
the name comes from>)` (`the name you gave`, `the name they advertise`, or ``no name; `.mesh people name <user8> "name"`
gives one``), `user ID:` in full, then `sessions:` with one line per session of theirs you know,
`<user> / <session> . <session address> . <trust> . last seen <age>`, and the footer ``A name a user advertised is their own
text; `.mesh people info <user>/<session>` shows one session in full.`` Given a session (a session name,
`<user>/<session>` or a session address) it opens with `who: <user> / <session>` and prints `session address:`, `user ID:`,
`name:` (the name the session announces), `trust:`, `protocol:`,
`hops:` (from rnsd's path table, as in `.mesh people list`, `-` when no path is held), `last seen:` (followed, as in `.mesh people list`, by `(left <age>: it said it was leaving the mesh)`, a
`superseded` or a `stale` note when one applies), then `asked to be trusted: no` or `asked to be trusted: <age>, intro: <text>`, and the footer
`Names and intros are those sessions' own text.` A session neither heard nor asking to be trusted is asked of
the mesh first, behind `Looking for <dest8>; Ctrl-C cancels...`; when nothing answers, the verb
is refused with
`` `Session <dest8> did not answer within 5 s: it may not be running, it may be on a network you have not joined, or it may not have been seen online yet (after a relay restart nothing can reach it until it is). Check the address, or wait until it shows in `.mesh people list`.` ``
and when the answer does not come from a Coyote session, with `<dest8> answered, but not as a Coyote session; check the hash.`
This session's own hash is not asked for: the verb is refused at once with
`<own8> is this session's own hash; a session cannot message or ask itself.`
A session you already hold is asked for the same way once its route has expired: the link to it sends one path
request and waits up to 5 s for a route, and a `message`, `knock` or `request` that hears no answer then falls back
to a mailbox server.

TAB offers: the heard sessions, then the ones asking to be trusted (one row per session).

### `.mesh config rotate-identity`

Refused while the node is on:
`` `Mesh is on. Run `.mesh off` first; your user ID is replaced only while no session on this config dir is on the mesh, then `.mesh on` goes online under the new one.` ``
Bare `.mesh config rotate-identity` is the dry run:

```text
Rotating gives you a new user ID in place of <user ID>:
  a new key is minted and written over mesh/identity.key; the old private key is not kept
  the old user ID is appended to mesh/identity.predecessors.jsonl (0 recorded so far)
  your session id is unchanged, so the session goes online at a new address under the new user ID
  rotation is refused while any session on this config dir is on the mesh: each one holds mesh/identity.key.lock
  every user who trusted you or your sessions now sees a stranger and must run .mesh access trust again after verifying the new user ID out of band
  your own trust list retires the old user ID's "this node" grant, which nobody can use once the old private key is gone, and trusts the new user ID as "this node" in its place, so your sessions on this config dir can still message each other; its other entries stay
This was a dry run; nothing changed. To rotate, run: .mesh config rotate-identity --confirm rotate-<id8>
```

If you took the own grant back with `.mesh access revoke user <own>`, the last line says the new user ID is not
trusted instead, and rotating keeps it that way:
`your own trust list keeps its entries and does not trust the new user ID, because the old user ID holds no "this node" grant; to let your sessions on this config dir message each other after rotating, run .mesh on, then .mesh access trust user <the new user ID the rotation prints>`.
When the old user ID is blocked the line says so: `because the old user ID is blocked on it and so holds no
"this node" grant to move`.

A trust list that cannot be read does not stop the dry run; the last line names the file and the way out instead:
`the trust list could not be read (<why>), so rotating will not move the "this node" grant; fix or move <config dir>/mesh/trust.yaml, and after rotating run .mesh on, then .mesh access trust user <the new user ID the rotation prints>`.

With the token:

```text
Rotated your user ID: <old user ID> -> <new user ID>.
Earlier user IDs recorded: 1. Run .mesh on to go online under the new user ID; other users must trust it again.
Retired the old user ID's "this node" grant and trusted the new user ID <id8> as "this node" in its place, so your sessions on this config dir can message each other.
```

The grant moves in one write to `trust.yaml`, so the `mesh.trust` hooks see the old identity's grant revoked and the
new one granted. After an opt-out the last line is
`The new user ID <id8> is not trusted, because the old user ID held no "this node" grant. To let your sessions on this config dir message each other, run .mesh on, then .mesh access trust user <new user ID>.`
If the new user ID is blocked on your trust list it is not trusted either, and the last line says
`... the new user ID <id8> is blocked on your trust list, so it was not trusted. To let your sessions on this config dir message each other, run .mesh on, then .mesh access unblock user <new user ID> --yes and .mesh access trust user <new user ID>.`
If the trust list cannot be read or written, the rotation still happens and the command fails naming the trust file
to fix or move first, then `.mesh on`, `.mesh access trust user <new user ID>` and `.mesh access revoke user <old user ID>`.

A node running in another process on the same config dir refuses both the dry run and the rotation:
`` `A mesh session on this config dir is running in a Coyote process ...; your user ID is replaced only while no session on this config dir is on the mesh. Run `.mesh off` in every Coyote session that shares this config dir (the holder may be another process), then rotate again.` ``

TAB offers: `--dry-run`, `--confirm `.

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
