Trust is how you decide which users and sessions on the [Coyote Mesh](Mesh) your session answers. The mesh is closed
by default: a fresh trust list trusts nobody, nothing removes a record on its own, and every request another session
makes passes the trust gate before anything else looks at it. This page covers the two kinds of grant, how an invite
code starts trust and what it gives away, how someone you do not trust yet asks for one, how you take a grant back, and
what happens when a session you trust shows up under a new key.

A few words come up throughout. A **user** is a person or an installation, and a **session** is one running Coyote
session of theirs; one user can run several sessions, and every line names one as `<user> / <session>`. A user's
**key** is what every session of theirs signs with. An **announce** is the periodic "I am here" broadcast by which
sessions learn of each other. A **request to be trusted** is a session asking you to trust it: one sent on purpose with
`.mesh access ask`, or one a refused request files on your side. A **propagation node** holds a message for a
session that is away until it fetches it; that is what "store-and-forward" means below. The **envoy** is the
built-in agent that answers trusted sessions for you. The protocol's own words for these are under
[Under the hood](#under-the-hood) at the end of the page.

Four more words say where a person stands with you. A **stranger** is a user you have no record of; their requests
are refused silently and leave no trace. A **known** user has a record that trusts nothing by itself, because you
trusted one of their sessions or revoked them: a session of theirs you have not trusted is refused, but it may ask to
be trusted and `.mesh access requests` lists it. A **trusted** session is one you trusted on its own, or any session of
a user you trust for every session, and is served. A **blocked** session or user is refused, and a blocked user is
dropped in silence. The access verbs move a person between these, as the help of `.mesh access` draws it:
`stranger -trust-> trusted -revoke-> known -block-> blocked; forget -> stranger`.

The wire side is specified separately as SCOPE; the full specification lives in the scope-protocol repository,
https://github.com/Dark-Alex-17/scope-protocol. You do not need it to manage trust.

The trust list lives in one file, `<COYOTE_CONFIG_DIR>/mesh/trust.yaml`, written atomically and not created until the
first change to it (a refusal or a block counts as much as a grant). Every write holds the sibling
`mesh/trust.yaml.lock` for its read-modify-write, so two sessions on one config dir never overwrite each other's
records, and each session reloads the file before every decision when another one wrote it: a trust, revoke or block
made in one REPL holds in the other at once. The file opens with a comment header that explains its sections, so it
reads on its own (see [Under the hood](#under-the-hood) for their names). A hand edit is read on the next look, the
same as a write by another session.

## Two tiers

| Tier        | Command                             | What it means                                                                                   |
|-------------|-------------------------------------|-------------------------------------------------------------------------------------------------|
| **session** | `.mesh access trust session <who>`  | Trusts one session, bound to the user that proved it announced that session                     |
| **user**    | `.mesh access trust user <who>`     | Trusts every session of that user, now or later                                                 |

The user behind a session grant comes from the session's own announce (or its request to be trusted), never from what
you type. Trust in a session holds only for the user it was bound to; the same session announced under another key is
a stranger.

Precedence when a request arrives, in order:

1. session blocked -> refuse
2. user blocked -> refuse
3. session trusted, bound to this user -> allow
4. user trusted for every session -> allow
5. otherwise -> refuse (default closed)

What a grant gives the other side: it can fetch your status card, send you messages, ask your envoy questions, fetch the
files in your share set and ask you for others with an access request (see [Mesh File Sharing](Mesh-File-Sharing)).
Your own outbound is gated too. `.mesh messaging send` and `mesh__send` refuse a session you do not trust
(`Nothing is sent to a session you do not trust.`), and `.mesh people status <session>` only asks sessions you trust.

## Invite codes

An invite code is the usual way two sessions start to trust each other. One side makes a code with `.mesh invite`,
the other answers it with `.mesh connect <invite-code>` and gets a reply code back, and the first side enters that
reply code with `.mesh invite accept <reply-code>`. [Mesh Getting Started](Mesh-Getting-Started#inviting-someone)
walks through the steps. This section says what each step trusts, and what a code gives away to whoever holds it.

### What each step trusts

`.mesh invite` trusts nobody. It makes a code and prints it:

```text
Invite code (one use, expires in 24h at 2026-12-26 14:05 UTC):

  mesh-...

Send it to them yourself. They answer it from their Coyote and send you back a reply code; accepting that reply with `.mesh invite accept <reply-code>` trusts the one session that answered.
Anyone holding this code can answer it, so share it only with them and accept only a reply code they sent you.
It names this session's address: after `.mesh on --fresh` it no longer reaches you. `.mesh invite list` shows your open invites.
```

For an invite made with `--user`, the line after the code ends `trusts every session of the user who answered.`
instead, and one made with `--label "text"` opens `Invite code for <label> (...)`.

`.mesh connect <invite-code>` trusts the inviter **at once**, before the inviter has done anything. With `--session`
(or the answer `Only this session`) it trusts the one session that made the invite, as
`.mesh access trust session` would. With `--user` (or `Every session of this user`) it trusts every session of that
session's user, now and later, as `.mesh access trust user` would; that needs the session to have been seen online
first, and is refused until then with
``Session <address> has not been seen online with what proves its user ID, so its user cannot be trusted yet. Run `.mesh people list` to see the sessions you have seen, and try again once it is there.``
After the trust line it prints the reply code and three more lines:

```text
Your reply code: mesh-...
Send this reply code back to whoever invited you, for them to enter with `.mesh invite accept <reply-code>`. You are waiting for them to accept: until they enter it, their session does not answer yours.
Lost the reply code? Run `.mesh connect` with the same invite code again to see it.
```

So the trust runs one way until the inviter acts. From the moment you connect, the inviter's session can do everything
a [grant](#two-tiers) allows: message you, ask your envoy and fetch the files you share. Their session does not
answer yours yet, because it does not trust you until they run `.mesh invite accept <reply-code>`. Answer only an
invite code that came from someone you meant to trust. If they never accept, `.mesh access revoke session <who>` takes
your trust back.

`.mesh invite accept <reply-code>` trusts the session that answered, or every session of its user for an invite made
with `--user`, and uses up one use of the invite:

```text
<user> / <session> is now trusted: that session can message you, ask your envoy and fetch the files you share.
<user> is now trusted, every session of theirs, now and later.
```

The first line is for a session invite and the second for a `--user` one. An invite made with `--label` adds
`(invite for <label>)` right after `is now trusted`. When the answering session has not been seen yet, Coyote looks
for it first and, if nothing answers, stops with
`<dest8> is not reachable yet; try again once both sessions are on the mesh. The invite was not used.`

Neither side lifts a block for you. `.mesh connect` with a code from a session you blocked is refused with
``You blocked this session (<who>). Unblock it with `.mesh access unblock session <dest8>` first if you want to connect.``,
and `.mesh invite accept` with a reply code from one ends
`first if you want to accept their reply code.` instead. A reply code from your own session is refused with
`That reply code names this session; a session cannot accept its own invite.`

### Anyone holding the code can answer it

An invite code holds your session address and a secret, and nothing in it says whom it was meant for. Whoever enters
it in `.mesh connect` can answer it, and their reply code carries that secret back to you. The code works for whoever
holds it, so `.mesh invite` says
`Anyone holding this code can answer it, so share it only with them and accept only a reply code they sent you.`

- Send the invite code over something you already trust, such as a chat or an email, and only to the person it is for.
- Accept only a reply code that person sent you. The reply code names the session that answered, and
  `.mesh invite accept` trusts exactly that session.
- Keep the defaults when you can. An invite allows one use and lasts 24 hours. `--uses <n>` raises the uses, up to
  100, and `--expires <dur>` the lifetime, up to `30d`; every extra use is one more person who can answer the same code.

An invite stops working when it expires, when its uses are used up, or when you cancel it. A reply code for any of
these, or for an invite that never existed, is refused with the same words, so a guess learns nothing from them:

```text
That reply code does not match an open invite. Invites expire, get used up and can be cancelled; make a new one with `.mesh invite` and send it to them.
```

The code names the session that made it. After `.mesh on --fresh` that session has a new address and the code no
longer reaches you.

### Codes are never stored

Neither side keeps a code on disk.

- `.mesh invite` keeps a record of each open invite in `<COYOTE_CACHE_DIR>/mesh/invites.jsonl`: its label, what it
  trusts, the uses left and when it expires. It keeps only a SHA-256 of the code's secret, never the code, so whoever
  reads the file cannot answer an invite from it. Every session of yours with the same cache dir shares the file, so an
  invite made in one session can be accepted from another.
- `.mesh connect` keeps no reply code. `<COYOTE_CACHE_DIR>/mesh/connects.jsonl` holds one row per inviting session you
  answered and that has not accepted yet: its session address, its user ID when known, what you trusted and when. That
  row is what puts the waiting tag below on the session. To see your reply code again, run `.mesh connect` with the
  same invite code: it prints the same reply code.

Because the codes are not kept, `.mesh invite list` shows each open invite by its label and never its code, and ends:

```text
Codes are never kept, so only whoever holds one can cancel it with `.mesh invite cancel <code>`; the rest expire on their own.
```

### Cancelling an invite

`.mesh invite cancel <code>` stops an invite from working, whether or not the mesh is on:

```text
Invite cancelled; its code no longer works.
```

A code that matches no open invite is refused with
`That code does not match an open invite. Invites expire, get used up and can be cancelled.` Cancelling stops new
answers only: a session you already accepted stays trusted until you `.mesh access revoke` it.

### Waiting for them to accept your reply code

After `.mesh connect`, the inviting session carries a tag until you know they accepted:

- `.mesh people list` ends that session's `state` with `(waiting for them to accept your reply code)`.
- `.mesh people info <who>` prints `waiting for them to accept your reply code` right after the `trust:` line, and
  `.mesh people info <user>` ends that session's line with ` . waiting for them to accept your reply code`.
- `.mesh doctor <who>` adds a [`reply code`](Mesh-Troubleshooting#reply-code) check that warns
  `waiting for them to accept your reply code; it clears once you message or check on them`.

The tag clears when:

- their session answers a request from yours: a message the other side answers, `.mesh people status <who>`, a file
  list or fetch, or the status card Coyote asks for in the background. An answer means they trust you, so they
  accepted. A refusal or no answer leaves the tag, since it does not say whether they accepted;
- you take the trust back with `.mesh access revoke session <who>`, or `.mesh access revoke user <who>` once
  confirmed;
- you block the session or its user with `.mesh access block session <who>` or `.mesh access block user <who>`.

`.mesh doctor <who>` sends nothing, so it never clears the tag. If the tag will not clear, send them the reply code
again (run `.mesh connect` with their invite code to see it).

## Requests to be trusted

A request to be trusted is usually not something a session sends on purpose (`.mesh access ask`, below, is the
exception). It is what a refused request from an untrusted session files on your side, and only when you already know
its user: typically another session of a user one of whose sessions you trusted, or a user you revoked. A complete
stranger is refused silently and leaves no trace at all. A blocked user is dropped silently too.

The two cases look different from both ends. A user you have no record of is dropped before their request is even
decoded: your side prints nothing, fires no hook and records nothing, and the requester hears no reply at all, so its
`.mesh people status` waits out the 30 s request timeout and prints
`no answer from "<user> / <session>" (<dest8>): most likely it has not trusted this session (<hash>). Its user can run .mesh access trust session <hash> (or .mesh access unblock session <hash> if they blocked this session). A status request is answered live or not at all; nothing queues it for later.`
A user you know, asking from a session you have not trusted, is refused out loud: the requester reads
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this session (<hash>). Its user can run .mesh access trust session <hash> (or .mesh access unblock session <hash> if they blocked this session). (You do trust them.)`
(naming you by your display name in quotes and your short hash, and itself by the full session hash you would trust;
a quote inside the name becomes an apostrophe so peer text cannot pose as the rest of the line) and your side prints
the two lines below. A session you blocked with `.mesh access block session <who>` reads the same refusal but files
nothing, and so does a session whose key change you saw (its record is marked instead, and
`.mesh access trust session <who>` on the new session clears the mark); the refusal on the wire does not say whether a
trust is missing, a block stands or a key changed, hence the `.mesh access unblock session` aside. A request to be
trusted is filed by a refused direct request, by one sent with `.mesh access ask`, or by the store-and-forward form of
that request fetched from a propagation node when the asking session could not reach you.

A request to be trusted is not first contact. It is heard only by a session whose user already knows you, typically
because you are asking from a new session of yours; a session whose owner has never trusted you drops it in silence,
and your side reports the request as unanswered rather than the session as unreachable. First contact is exchanging
an [invite code](#invite-codes), or reading each other your session addresses out of band and running
`.mesh access trust session <who>` on both sides, as [Trusting by hand](Mesh-Getting-Started#trusting-by-hand) shows;
neither needs a request to be trusted at all.

`.mesh access ask <session> [--intro "text"]` asks to be trusted on purpose (see [Mesh Commands](Mesh-Commands#mesh-access-ask));
trying a request (for example `.mesh people status`) after the other side has trusted one of your sessions files one
too.

Each request is announced once per session of a user for each session of yours, and again after you trust, revoke or
block that user or one of their sessions, as two lines:

```text
<user> / <session> ("<name>") asks you to trust them: "<intro>"
trust: .mesh access trust session <destination> | who: .mesh people info <destination> | block: .mesh access block user <identity>
```

The name and intro are peer-supplied; quotes inside them become apostrophes so peer text cannot pose as the frame.
With no `display_name` announced the line opens `<user> / <session> asks you to trust them`.
Requests to be trusted are kept in `<COYOTE_CACHE_DIR>/mesh/knocks.jsonl`: 256 entries at most, 16 per user, retained for
`knock_retention_hours`; `.mesh access requests` lists them and `.mesh access revoke --stale` drops the expired ones. Per user,
3 requests land back to back and then one per 10 minutes; `.mesh access requests` counts the ones that were dropped and says
when the next one is accepted, then which of their listed requests `.mesh access trust session` trusts them on, or that
none is on file. The gate remembers 16 drops per user, so a count at that cap reads `16+`.

## revoke, block, unblock, forget

There is no peer-level `deny` verb: `.mesh files deny` is a share rule (see [Mesh File Sharing](Mesh-File-Sharing)).
Refusing someone is `block`; `revoke` takes trust back and leaves them able to ask again, and `forget` makes them a
stranger. Every verb but `forget` takes the word `user` (every session of a user, now and later) or `session` (that
one session) before the address; `forget` takes `user` only. The user behind a session is read from its trust, its
session twin or a verified peer table row, so the sentences below can name them: `<who>` is a session's
name, its user's name and its own joined by a slash, and `<user>` the user's name. What each verb writes to
`trust.yaml`, and what the peer sees afterwards:

| Verb                                             | `trust.yaml`                                                                                                                | The peer sees                                                                                   |
|--------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| `.mesh access trust session <who>`               | Trust in that one session, bound to the user that announced it, and a record of that user if there is none; a block on the session is lifted | Served from that session                                                                        |
| `.mesh access trust user <who>`                  | The record of the user trusts every session of theirs; blocks on their sessions stay (the preview counts them)             | Served from every session of theirs, the blocked ones excepted                                  |
| `.mesh access revoke session <who>`              | The trust in that session goes and nothing else: the user stays known, and a block on the session stays; the line then ends `` `It stays blocked, so its requests to be trusted are ignored; .mesh access unblock session <destination> lifts that.` `` Refused, and nothing written, when the user is trusted for every session, since that trust would cover the session anyway: `` `<who> belongs to <user>, whom you trust for every session, so revoking this session alone would change nothing. To refuse just this session, run .mesh access block session <destination>. To take back the trust in the user and every session of theirs, run .mesh access revoke user <identity>.` `` | Refused from that session, out loud; a request from it to be trusted is listed again, since the user stays known |
| `.mesh access revoke user <who>`                 | Dry run first, then `--confirm revoke-<short>`: the trust in every session of theirs and the trust in each session of theirs you trusted on its own both go. The user stays known but not trusted: the record of them stays, granting nothing, so their requests to be trusted are still listed by `.mesh access requests`, and their names, the blocks on their sessions and the envoy's memory of them stay until `.mesh access forget user`. Refused when there is nothing to take back: `` `<user> is known but not trusted already: no grant and no trusted session is recorded for them, so there is nothing to revoke. .mesh access trust user <identity> trusts them, .mesh access forget user <identity> erases them.` `` | Refused from every session, out loud: they cannot message you or use anything you share, and they can ask to be trusted again |
| `.mesh access block session <who>`               | A block on that session; the trust in it, if any, goes; the user's standing is unchanged. Works on a hash the list and the peer table have never seen | Refused from that session, and its requests to be trusted are ignored; the user's other sessions are unchanged |
| `.mesh access block user <who>`                  | A block on the user; the record of them and the trust in every session of theirs go; blocks on their sessions stay, and so do their names; the envoy's memory of them is swept. Works on a user the list has never seen | Dropped in silence from every session, requests to be trusted included                          |
| `.mesh access unblock session <who>`             | The block goes; nothing is granted, and the line says what still trusts the session: trust in every session of its user, its own trust, or nothing (`.mesh access trust session <who>` trusts it again). A session of a blocked user gets `` `nothing is trusted and <user> is blocked: .mesh access unblock user <identity> first, then .mesh access trust session <destination> trusts it.` `` and a hash no record and no peer row ties to a user gets `` `its user is not known yet; once it is heard or asks to be trusted, trusting every session of that user covers it, otherwise .mesh access trust session <destination> does.` `` | Whatever the list still holds says: served again through its user or on its own, otherwise refused |
| `.mesh access unblock user <who>`                | The block goes; nothing is trusted, and blocks on their sessions stay. Refused when no block is there: `` `<user> is not blocked, so there is nothing to unblock; .mesh access block user <identity> blocks them, .mesh access trust user <identity> trusts every session of theirs.` `` | No longer dropped as blocked; with no record left they are a stranger until trusted again        |
| `.mesh access forget user <who>`                 | Dry run first, then `--confirm forget-<short>`: the record of the user, the trust in every session of theirs, every block on one of their sessions, the block on them, their requests to be trusted and their names go, and the envoy's memory of them is swept; memory left of a user the list and the requests to be trusted hold nothing of is reason enough to run it | A stranger, as if never heard                                                                   |
| `.mesh access revoke --stale [--older-than 30d]` | Dry run lists the trusted sessions not heard from in the period and prints `prune-<N>`; blocked sessions and users are never dropped; expired requests to be trusted are dropped too | The dropped sessions are refused; the rest is unchanged                                         |

A block with no trust behind it is left by `block session` of a session that had none (one known only from the peer
table, or never heard), by `revoke session` of a blocked session, and by `block user` of a user one of whose sessions
was blocked (the block takes the trust and leaves the session's block). `.mesh people list` lists such a session as
`blocked (session)`, with `never` for its age while no peer announces from it. `revoke session` on it says
`` `<who> is blocked and not trusted, so there is nothing to revoke; .mesh access unblock session <destination> lifts the block.` ``
and a session the list holds nothing of at all gets
`` `<who> is not trusted, so there is nothing to revoke; .mesh access block session <destination> blocks it, .mesh access trust session <destination> trusts it.` ``
or, when its user is blocked,
`` `<who> is not trusted, so there is nothing to revoke; its user <user> is blocked: .mesh access unblock user <identity> first, then .mesh access trust session <destination> trusts it.` ``
`unblock session` on a session that is not blocked gets
`` `<who> is not blocked, so there is nothing to unblock; .mesh access block session <destination> blocks it, .mesh access trust session <destination> trusts it.` ``
or, for a session of a blocked user,
`` `<who> is not blocked, so there is nothing to unblock; its user <user> is blocked: .mesh access unblock user <identity> first, then .mesh access trust session <destination> trusts it.` ``
`.mesh access unblock session <who>` lifts the block whether or not the session has been heard; `.mesh access trust session <who>` lifts
it too, once the session is in the peer table (the table is saved and survives a restart) or has asked to be trusted.

None of this changes the precedence list above: a blocked session is refused before its user's standing is looked at.
The preview and result strings are on [Mesh Commands](Mesh-Commands#access).

Hook silence: `mesh.trust.granted` fires for new trust in a session or a user, and `mesh.trust.revoked` once per
grant or trust a verb removes, `COYOTE_MESH_TRUST_REASON` saying which verb: `untrust` for the trust `revoke session`
took, for the grant and each trusted session `revoke user` took, and for those `forget user` erased; `block` for the
trust `block session` took with the block and for the grant and each trusted session `block user` removed; `prune`
for each session `revoke --stale` dropped. A block written with no trust to take, a block on a user the list held
nothing of, `unblock` in either form, a dry run, a declined prompt and a refused `revoke` fire nothing. A hook author
learns of a block as such only from `.mesh` output, never from `mesh.trust.*`; see [Hooks](Hooks#mesh-events).

## Key changes

When a trusted session is announced (or asks to be trusted, or requests, or its stored message is fetched from a
propagation node) under a different key than the one its trust is bound to, the record is marked. The grant stays
with the old key and the new key is a stranger; nothing is trusted on your behalf. Every record the session collides
with is marked, a blocked one included; only a blocked user, or one that already holds its own trust for the session,
marks nothing. The lines below name the session as every other line does, `<user> / <session>`, and the users by the
full hash of their key, since a key change is about keys. The mark is surfaced once as an idle line:

```text
error: session <user> / <session> (<dest8>) is bound to the key of user <old> but was presented under the key of user <new> and is refused when it asks; its grant stays with the old key and the new key is a stranger. Confirm with the key's holder out of band before granting anything: if they changed their key, run .mesh access trust session <new destination> to trust the new key and clear the mark; otherwise .mesh access block user <new> blocks it

warning: session <user> / <session> (<dest8>) is bound to the key of user <old> but was presented under the key of user <new>, whom you trust for every session, and is served while it asks; the record is marked and its grant stays with the old key. If they changed their key, confirm with its holder out of band and run .mesh access trust session <new destination> to clear the mark; otherwise .mesh access block user <new>
```

The `<session>` is the label you gave the session with `.mesh session name` when you set one; `(<dest8>)` is left out when the session part is
already the short hash.

(`the old key stays refused` in place of `its grant stays with the old key` when the marked session is blocked) and
stays visible under the row in `.mesh people list` (`key changed: announced under the key of user ...`) and in the
`key changes` row of `.mesh config show`. It says "presented under", not "rotated": anyone who has heard a session's
id can announce that session or claim it under their own key, so verify out of band before trusting the new session. The same line
serves a collision found by an announce, a link request, a request to be trusted or a stored message, so it names no
path.

The mark is cleared only by `.mesh access trust session <who>` of the **new** session: that is the one answer that
confirms the new key. Re-trusting the old session, `.mesh access trust user` of the new user and
`.mesh access block user` of them all leave the mark in place.

Whether the new key is served depends on its own standing and on
[`collision_protection`](Mesh-Configuration#collision_protection). A user with no grant of their own is refused
and you get the `error:` line above. One you trusted with `.mesh access trust user` is served while
`collision_protection` is off (the default) and you get a `warning:` line instead, the record still marked; with
`collision_protection: true` they are refused with the `error:` line until you trust the new session. A session you
trusted on its own is served either way.

> **Note:** A user-tier grant (`.mesh access trust user`) is bound to no session, so a change of that user's key is
> noticed against the peer table, while it still holds the session under the old key: you are told once per
> session and key it was heard under while your session is on the mesh (the dedupe lives in memory and starts over
> with `.mesh on`),
> plus once per user you trusted with `.mesh access trust user` that presents the session and is refused, so a stranger
> announcing the session first cannot spend the line that names the refused key; nothing is marked. With
> `collision_protection` off the new key is served and the line is a `warning:` that
> says the setting is off. With `collision_protection: true` it is refused with the `error:` line, and once that
> refusal is remembered for as long as your session stays on the mesh from the refusal itself, whether or not the line reached a
> screen, so the old key's row ageing out of the table does not lift it; a line that was dropped or reached no
> screen is offered again while the refusal stands. This refusal memory (not the envoy's
> [conversation memory](Mesh#conversation-memory)) names the key first heard holding the session, the earliest row
> in the peer table under a key you trusted with `.mesh access trust user`, the presenting key's own row counted, and never
> refuses that key: presenting order cannot swap the roles, so a key you trusted with
> `.mesh access trust user` that announces a session the table first heard under another such key is the one refused,
> whichever of the two presents first. `.mesh access trust session <new destination>` admits the new key and clears the memory;
> `.mesh access block` of either key clears it too (`.mesh access block user <key>`), so a new key you blocked and later unblocked and trusted again is
> judged against the table afresh; `.mesh access revoke user <old key>` admits the new key for as long as the old
> key's trust stays taken back, since the memory refuses only
> while the key it names is trusted for every session. A key you trust with `.mesh access trust user` that the memory alone
> refuses, the old row gone, is still told once itself. The
> memory is in-process only (`peers.json` survives a restart, the memory does not), so after a restart the refusal
> stands only while the old key's row is still in the table. `.mesh people list`
> still labels the refused key by its grant (`trusted`); the one `error:` line is your signal. Trust sessions on their
> own when you want the mark; the `.mesh access trust user` preview says so. The two lines read:
>
> ```text
> warning: session <user> / <session> (<dest8>) was heard under the key of user <old>, whom you trust for every session, and is now presented under the key of user <new>, also trusted for every session, and is served while it asks because collision_protection is off; no record carries the session, so nothing is marked. If they changed their key, confirm with its holder out of band; otherwise .mesh access block user <new>
>
> error: session <user> / <session> (<dest8>) was heard under the key of user <old>, whom you trust for every session, and is now presented under the key of user <new>, which is refused when it asks; no record carries the session, so nothing is marked. Confirm with the key's holder out of band before granting anything: if they changed their key, run .mesh access trust session <new destination>; otherwise .mesh access block user <new>
> ```

## Rotation

`.mesh config rotate-identity` mints a new key for you, the user of this config dir. It is a dry run by default and takes
`--confirm rotate-<short>` from that dry run (see [Mesh Commands](Mesh-Commands#mesh-config-rotate-identity) for the block it
prints). It runs only while no session on this config dir is on the mesh in any process: each one holds
`mesh/identity.key.lock`, and a holder in another process is refused with
`A mesh session on this config dir is running in a Coyote process ...`.

What happens: the old private key is replaced (the new key is renamed over the old file, so a backup you made earlier
still holds the old key until others trust you again), the old user hash is appended to
`mesh/identity.predecessors.jsonl`, and the session id is unchanged, so each session announces a new session hash
under the new key. Everyone who trusted you now sees a stranger (or a key-change mark, if they trusted a session of
yours on its own) and has to `.mesh access trust` again after verifying the new hash out of band. Your own trust list
keeps its entries but one: the grant to your own old key (stored with the label "this node"), which nothing can use
once the old private key is gone, is retired and your new key gets that grant in its place, in the same write. If you had taken that grant back
with `.mesh access revoke user`, or the old key is blocked, the new key is not trusted either, and the rotation says to run
`.mesh access trust user <new>` when you want it.
`.mesh config show` shows the retired keys under `earlier user hashes`. The command's output is on
[Mesh Commands](Mesh-Commands#mesh-config-rotate-identity).

## Key file protection

Your key is a 64-byte private key in `mesh/identity.key`. On unix it is written `0600` in a `0700` `mesh/` directory and refused when
readable by others, with a `chmod 600` remedy. On Windows it is created with an owner-only DACL and refused when that
DACL is widened; the remedy and the caveats are on [Mesh Platform Support](Mesh-Platform-Support).

Every mesh store, the key, `trust.yaml`, the predecessors file, the share files and the grant store alike, is written
to a regular file only. A path that is a symlink is refused before anything is written:

```text
'<path>' is a symlink; mesh state is written only to regular files. Replace the link with the file it points to and try again.
```

Two processes sharing a cache dir cannot put the same session on the mesh: the session lock under
`<COYOTE_CACHE_DIR>/mesh/` refuses the second with
`` `This session already has mesh enabled in another Coyote process (pid N). Run `.mesh on --fresh` here to join the mesh with a new ephemeral destination, or turn mesh off in the other process first.` ``
The lock is per cache dir while the session id lives in the session file under the config dir, so two processes
with the same config dir and session but different cache dirs (a `coyote --sandbox` copy, a second container with
its own cache, two machines sharing one config dir) are not refused, and both announce the same session hash. Use
`.mesh on --fresh` on one side, or a different session.

## Everything another session sends is data

Names, intros, titles and message bodies are text the other session chose. The REPL says so in its footers, the tool
descriptions say so to the model, and the envoy's instructions say so to the envoy. What bounds the envoy
mechanically: read-only tools confined to the working directory with a name deny-list, an empty `global_tools`
list, a 30 s kill on every tool call, the peer-spend budget and a fresh child context per job, carrying only that
thread's remembered turns when `mesh.envoy_memory.enabled` is on (see
[Conversation memory](Mesh#conversation-memory)). Inside those bounds
the envoy's behaviour is prompt-level instruction, and peer text is one of its inputs.

Related guards:

- The [peer-spend budget](Mesh-Configuration#the-peer-spend-budget) caps what one user can make your envoy spend.
- A macro step starting with `.mesh` is refused, so a shared macro cannot grant trust; see [Mesh Commands](Mesh-Commands#where-mesh-is-refused).

## Under the hood

The trust file, the hooks and the protocol use Reticulum's and SCOPE's own words. A user is an **identity**, the key
pair their sessions sign with; its hash is the user hash. A session is a **destination**, the address one running
session announces; its hash is the session hash, and the running session behind it is an **instance**, whose id is
the session id. A **node** is a session's presence on the mesh. A **link** is a direct encrypted connection between
two sessions. A request to be trusted is a **knock**: a refused request files one, and the one `.mesh access ask`
sends is a `/knock` request; the cache of them is `knocks.jsonl`. A user-tier grant is an identity record that
carries `all destinations`. In the lines quoted on these pages, `<destination>` and `<identity>` stand for the whole
session hash and the whole user hash, as the line prints them.

`trust.yaml` names its sections in the same words: `identities` are the users you know, each saying whether every
session of theirs is trusted or only that their other sessions may ask; `destinations` are the sessions trusted on
their own; `denied_destinations` are sessions refused by `.mesh access block session <who>`; `blocked_identities` are
users refused by `.mesh access block user <who>`; `people` holds the names you gave users and sessions and the ones
they advertised; and `version` is the file format.
