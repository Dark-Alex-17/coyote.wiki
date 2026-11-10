Trust is how you decide which peers on the [Coyote Mesh](Mesh) your session answers. The mesh is closed by default:
a fresh trust list trusts nobody, nothing removes a record on its own, and every request a peer makes passes the
trust gate before anything else looks at it. This page covers the two kinds of grant, how an unknown peer asks for
one, how you take a grant back, and what happens when a peer you trust shows up under a new key.

A few words come up throughout. An **identity** is the key pair a node signs with. A **destination** is the address
peers send to; one identity can run several sessions, each an instance with its own destination. An **announce** is
the periodic "I am here" broadcast by which nodes learn of each other. A **knock** is an untrusted node's refused
request showing up on your side as a request to be trusted. A **propagation node** holds a message for a recipient who
is offline until they fetch it; that is what "store-and-forward" means below. A **link** is a direct encrypted
connection between two nodes. The **envoy** is the built-in agent that answers trusted peers for you.

Four more words say where a peer stands with you. A **stranger** is an identity this node has no entry for; its
requests are refused silently and leave no trace. A **known** identity has an entry because one of its instances was
trusted; its other instances may knock but are not served. A **trusted** instance is a destination with a record, or
any instance of an identity trusted for all destinations, and is served. A **blocked** instance or identity is
refused, and a blocked identity is dropped in silence.

The wire side is specified separately as SCOPE; the full specification lives in the scope-protocol repository,
https://github.com/Dark-Alex-17/scope-protocol. You do not need it to manage trust.

The trust list lives in one file, `<COYOTE_CONFIG_DIR>/mesh/trust.yaml`, written atomically and not created until the
first change to it (a refusal or a block counts as much as a grant). Every write holds the sibling
`mesh/trust.yaml.lock` for its read-modify-write, so two sessions on one config dir never overwrite each other's
records, and each session reloads the file before every decision when another one wrote it: a trust, untrust or block
made in one REPL holds in the other at once.

The file opens with a comment header that explains its sections, so it reads on its own: `identities` are the
identities this node knows, each saying whether every instance is trusted or only its other instances may knock;
`destinations` are the instances trusted and served; `denied_destinations` are instances refused by
`.mesh access block <destination>`; `blocked_identities` are identities refused by `.mesh access block --identity <identity>`; and
`version` is the file format. A hand edit is read on the next look, the same as a write by another session.

## Two tiers

| Tier            | Command                             | What it means                                                                                   |
|-----------------|-------------------------------------|-------------------------------------------------------------------------------------------------|
| **destination** | `.mesh access trust <destination>`         | Trusts one instance, bound to the identity that proved it announced that destination            |
| **identity**    | `.mesh access trust --identity <identity>` | Trusts every instance that identity announces, now or later (the record carries `all destinations`) |

The identity behind a destination grant comes from the peer's own announce (or its knock), never from what you type.
A destination record allows only the identity it was bound to; the same destination announced under another key is a
stranger.

Precedence when a request arrives, in order:

1. destination denied -> refuse
2. identity blocked -> refuse
3. destination trusted, bound to this identity -> allow
4. identity trusted for all destinations -> allow
5. otherwise -> refuse (default closed)

What a grant gives the peer: it can fetch your status card, send you messages, ask your envoy questions, fetch the
files in your share set and ask you for others with an access request (see [Mesh File Sharing](Mesh-File-Sharing)).
Your own outbound is gated too. `.mesh messaging send` and `mesh__send` refuse a destination you do not trust
(`Nothing is sent to a destination this node does not trust.`), and `.mesh people status <session>` only asks trusted
destinations.

## Knocks

A knock is usually not something a peer sends on purpose (`.mesh access ask`, below, is the exception). It is what an
untrusted peer's refused request registers on your side, and only when that peer's identity is already on your trust
list at some tier: typically another instance or session of an identity whose other destination you trusted. A
complete stranger is refused silently and leaves no trace at all. A blocked identity is dropped silently too.

The two cases look different from both ends. An identity your list has never seen is dropped before its request is
even decoded: your side prints nothing, fires no hook and records nothing, and the requester hears no reply at all,
so its `.mesh people status` waits out the 30 s request timeout and prints
`no answer from <dest8>: most likely it has not trusted this instance (<hash>). Its owner can run .mesh access trust <hash> (or .mesh access unblock <hash> if it blocked this instance). A status request is answered live or not at all; nothing queues it for later.`
An identity that is on your list, at any tier, asking from an instance you have not trusted is refused out loud: the
requester reads
`"<user> / <session>" (<dest8>) refused the request: it has not trusted this instance (<hash>). Its owner can run .mesh access trust <hash> (or .mesh access unblock <hash> if it blocked this instance). (This node does trust <dest8>.)`
(naming you by your display name in quotes and your short hash, and itself by the full destination you would trust;
a quote inside the name becomes an apostrophe so peer text cannot pose as the rest of the line) and your side prints
the knock line below. An instance you blocked with `.mesh access block <destination>` reads the same line but registers no
knock, and so does an identity whose key change you saw (its record is marked instead, and `.mesh access trust` on the new
destination clears the mark); the refusal on the wire does not say whether a trust is missing, a block stands or a key
changed, hence the `.mesh access unblock` aside. A knock is registered by a refused direct request, by a `/knock` request sent
with `.mesh access ask`, or by the store-and-forward form of that knock fetched from a propagation node when the knocker
could not reach you.

A knock is not first contact. It is heard only by a peer that already trusts this identity in some form, typically
because you are asking from a new instance of a known identity; a peer that has never trusted you drops it in
silence, and your side reports the knock as unanswered rather than the peer as unreachable. First contact is
exchanging destination hashes out of band and running `.mesh access trust <destination>` on both sides, as the
[two laptops walkthrough](Mesh-Deployment#two-laptops-on-one-network) shows; that needs no knock at all.

`.mesh access ask <destination> [--intro "text"]` asks for trust on purpose (see [Mesh Commands](Mesh-Commands#mesh-access-ask));
trying a request (for example `.mesh people status`) after the other side has trusted one of your destinations registers one
too.

Each knock is announced once per instance of an identity per session, and again after you trust, untrust or block
that identity or one of its instances, as two lines:

```text
"<name>" (identity <hash>) knocks from instance <hash>: "<intro>"
trust: .mesh access trust <destination> | who: .mesh people info <destination> | silence: .mesh access block --identity <identity>
```

The name and intro are peer-supplied; quotes inside them become apostrophes so peer text cannot pose as the frame.
With no `display_name` announced the line opens `A peer (identity <hash>) knocks from instance <hash>`.
Knocks are kept in `<COYOTE_CACHE_DIR>/mesh/knocks.jsonl`: 256 entries at most, 16 per identity, retained for
`knock_retention_hours`; `.mesh access requests` lists them and `.mesh access revoke --stale` drops the expired ones. Per identity,
3 knocks land back to back and then one per 10 minutes; `.mesh access requests` counts the ones that were dropped and says
when the next one is accepted, then which of its listed knocks `.mesh access trust` serves it on, or that none is on file.
The gate remembers 16 drops per identity, so a count at that cap reads `16+`.

## deny, block, untrust, prune

There is no peer-level `deny` verb: `.mesh files deny` is a share rule (see [Mesh File Sharing](Mesh-File-Sharing)).
Refusing a peer is `block`, in two forms; `untrust` only stops serving an instance, and `forget` erases an identity.
The identity behind a destination is read from its record, its session twin or a verified peer table row, so the
sentences below can name it. What each verb writes to `trust.yaml`, and what the peer sees afterwards:

| Verb                                     | `trust.yaml`                                                                                                                | The peer sees                                                                                   |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| `.mesh access trust <destination>`              | A destination record bound to the identity that announced it, and an identity record for that identity if none exists; a deny on the destination is lifted | Served from that instance                                                                       |
| `.mesh access trust --identity <identity>`      | The identity record carries `all destinations`; denies on its instances stay (the preview counts them)                     | Served from every instance it announces, the denied ones excepted                               |
| `.mesh access revoke <destination>`            | The destination record goes and nothing else: the identity record stays, and a deny on the destination stays; the line then ends `` `It stays blocked, so it is refused without a knock; .mesh access unblock <destination> lifts that.` `` Refused, and nothing written, when the identity is trusted for all, since the grant would serve the instance anyway: `` `Destination <dest8> belongs to identity <id8>, which this node trusts fully, so untrusting the destination alone would change nothing. To stop serving just this instance, run .mesh access block <destination>. To stop trusting the whole identity, run .mesh access revoke --identity <identity>.` `` | Refused from that instance, out loud: a knock from it is filed again, since the identity stays known |
| `.mesh access revoke --identity <identity>`    | Dry run first, then `--confirm untrust-<short>`: the grant for all destinations goes and nothing else. While destination records are bound to the identity they stay trusted on their own, the denies on them stay, the envoy's memory of it stays, and the identity record itself stays (granting nothing) while an instance on disk names it; once none does, a second `untrust --identity` removes that entry. With no instance bound the identity is a stranger again and the envoy's memory of it is swept. Refused when the record holds no grant while instances are bound to it: `` `Identity <identity> holds no grant for all destinations, so there is no grant to withdraw; its N instance(s) are trusted on their own. .mesh access revoke <destination> stops serving one, .mesh access forget --identity <identity> erases them all.` `` | Served from the instances it keeps records for; refused, out loud, from any other, since the identity stays known |
| `.mesh access block <destination>`              | A deny on the destination; its trust record, if any, goes; the identity record stays. Works on a hash the list and the peer table have never seen | Refused from that instance without a knock; its identity's other instances are unchanged        |
| `.mesh access block --identity <identity>`      | A block on the identity; its identity record and every destination record bound to it go; denies on its instances stay; the envoy's memory of it is swept. Works on an identity the list has never seen | Dropped in silence from every instance, knocks included                                         |
| `.mesh access unblock <destination>`            | The deny goes; nothing is granted, and the line says what the list still holds for it: an identity grant, its own record, or nothing (`.mesh access trust <destination>` serves it again). An instance of a blocked identity gets `` `nothing is trusted and its identity <id8> is blocked: .mesh access unblock --identity <identity> first, then .mesh access trust <destination> serves it.` `` and a hash no record and no peer row binds to an identity gets `` `no trust record names its identity; once it announces or knocks, an identity trusted for all destinations serves it, otherwise .mesh access trust <destination> does.` `` | Whatever the list still holds says: served again under an identity grant or its own record, otherwise refused |
| `.mesh access unblock --identity <identity>`    | The block goes; nothing is trusted, and denies on its instances stay. Refused when no block is there: `` `Identity <identity> is not blocked, so there is nothing to unblock; .mesh access block --identity <identity> silences it, .mesh access trust --identity <identity> serves every instance.` `` | No longer dropped as blocked; with no record left it is a stranger until trusted again          |
| `.mesh access forget --identity <identity>`     | Dry run first, then `--confirm forget-<short>`: the identity record, every destination record bound to it, every deny on one of its instances, its block and its knocks go, and the envoy's memory of it is swept; memory left of an identity the list and the knock cache hold nothing of is reason enough to run it | A stranger, as if never heard                                                                   |
| `.mesh access revoke --stale [--older-than 30d]` | Dry run lists trusted instances not heard from in the period and prints `prune-<N>`; denied destinations and identities are never pruned; expired knocks are dropped too | Pruned instances are refused; the rest is unchanged                                             |

A deny with no record behind it is left by `block <destination>` of an instance that had none (one known only from the
peer table, or never heard), by `untrust <destination>` of a denied record, and by `block --identity` of an identity
whose instance was denied (the block takes the record and leaves the deny). `.mesh people list` lists such a destination as
`blocked (instance)`, with `never` for its age while no peer announces from it. `untrust` on it says
`` `Destination <destination> is blocked and has no trust record, so there is nothing to untrust; .mesh access unblock <destination> lifts the block.` ``
and a destination the list holds nothing of at all gets
`` `Destination <destination> is not in the trust list, so there is nothing to untrust; .mesh access block <destination> refuses it, .mesh access trust <destination> serves it.` ``
or, when the identity it resolves to is blocked,
`` `Destination <destination> is not in the trust list, so there is nothing to untrust; its identity <id8> is blocked: .mesh access unblock --identity <identity> first, then .mesh access trust <destination> serves it.` ``
`unblock` on a destination that is not blocked gets
`` `Destination <destination> is not blocked, so there is nothing to unblock; .mesh access block <destination> refuses it, .mesh access trust <destination> serves it.` ``
or, for an instance of a blocked identity,
`` `Destination <destination> is not blocked, so there is nothing to unblock; its identity <id8> is blocked: .mesh access unblock --identity <identity> first, then .mesh access trust <destination> serves it.` ``
`.mesh access unblock <destination>` lifts the deny whether or not the peer has been heard; `.mesh access trust <destination>` lifts
it too, once the peer is in the peer table (the table is saved and survives a restart) or has knocked.

None of this changes the precedence list above: a refused destination is refused before its identity's standing is
looked at. The preview and result strings are on [Mesh Commands](Mesh-Commands#trust).

Hook silence: `mesh.trust.granted` fires for a new destination record or a new identity grant, and
`mesh.trust.revoked` once per grant or record a verb removes, `COYOTE_MESH_TRUST_REASON` saying which verb:
`untrust` for a record `untrust <destination>` removed, for the grant `untrust --identity` withdrew (once, with no
destination: the bound records stay) and for the grant and each record `forget --identity` removed; `block` for a
record `block <destination>` took with the deny and for the grant and each record `block --identity` removed; `prune`
for each pruned record. A deny written with no record to take, a block on an identity the list held nothing of,
`unblock` in either form, a dry run, a declined prompt and the refused `untrust` fire nothing. A hook author learns of
a deny or a block as such only from `.mesh` output, never from `mesh.trust.*`; see [Hooks](Hooks#mesh-events).

## Key changes

When a trusted instance is announced (or knocks, or requests, or its stored message is fetched from a propagation node)
under a different identity than the one its record is bound to, the record is marked. The grant stays with the old key
and the new key is a stranger; nothing is trusted on your behalf. Every record the instance collides with is marked, a
denied one included; only a blocked identity, or
one that already holds its own record for the instance, marks nothing. The mark is surfaced once as an idle line:

```text
error: instance <label or dest8> is bound to identity <old> but was presented under identity <new> and is refused when it asks; its grant stays with the old key and the new key is a stranger. Confirm with the identity's holder out of band before granting anything: if the peer rotated, run .mesh access trust <new destination> to trust the new key and clear the mark; otherwise .mesh access block --identity <new> silences it

warning: instance <label or dest8> is bound to identity <old> but was presented under identity <new>, which is trusted for all destinations and is served while it asks; the record is marked and its grant stays with the old key. If the peer rotated, confirm with its holder out of band and run .mesh access trust <new destination> to clear the mark; otherwise .mesh access block --identity <new>
```

(`the old key stays refused` in place of `its grant stays with the old key` when the marked record is on the deny
list) and stays visible under the row in `.mesh people list` (`key changed: announced under identity ...`) and in the
`key changes` row of `.mesh config show`. It says "presented under", not "rotated": anyone who has heard an instance id can
announce or claim it under their own key, so verify out of band before trusting the new destination. The same line
serves a collision found by an announce, a link request, a knock or a stored message, so it names no path.

The mark is cleared only by `.mesh access trust <destination>` of the **new** destination: that is the one answer that
confirms the new key. Re-trusting the old destination, `.mesh access trust --identity` of the new identity and
`.mesh access block --identity` of it all leave the mark in place.

Whether the new identity is served depends on its own standing and on
[`collision_protection`](Mesh-Configuration#collision_protection). An identity with no grant of its own is refused
and you get the `error:` line above. One you trusted with `--identity` is served while `collision_protection` is off
(the default) and you get a `warning:` line instead, the record still marked; with `collision_protection: true` it is
refused with the `error:` line until you trust its new destination. A destination you trusted explicitly is served
either way.

> **Note:** An identity-tier grant (`--identity`) carries no instance binding, so a rotation of that identity is
> noticed against the peer table, while it still holds the instance under the old key: you are told once per
> instance and identity it was heard under while the node runs (the dedupe lives in memory and starts over with
> the node),
> plus once per identity you trusted with `--identity` that presents the instance and is refused, so a stranger
> announcing the instance first cannot spend the line that names the refused key; nothing is marked. With
> `collision_protection` off the new identity is served and the line is a `warning:` that
> says the setting is off. With `collision_protection: true` it is refused with the `error:` line, and once that
> refusal is remembered for as long as the node runs from the refusal itself, whether or not the line reached a
> screen, so the old key's row ageing out of the table does not lift it; a line that was dropped or reached no
> screen is offered again while the refusal stands. This refusal memory (not the envoy's
> [conversation memory](Mesh#conversation-memory)) names the key first heard holding the instance, the earliest row
> in the peer table under a key you trusted with `--identity`, the presenting key's own row counted, and never
> refuses that key: presenting order cannot swap the roles, so a key you trusted with
> `--identity` that announces an instance the table first heard under another such key is the one refused,
> whichever of the two presents first. `.mesh access trust <new destination>` admits the new key and clears the memory;
> `.mesh access block` of either key clears it too (`.mesh access block --identity <key>`), so a new key you blocked and later unblocked and trusted again is
> judged against the table afresh; `.mesh access revoke --identity <old key>` admits the new key for as long as the old
> key's grant stays withdrawn (its bound records stay trusted and refuse nothing), since the memory refuses only
> while the key it names is trusted for all destinations. A key you trust with `--identity` that the memory alone
> refuses, the old row gone, is still told once itself. The
> memory is in-process only (`peers.json` survives a restart, the memory does not), so after a restart the refusal
> stands only while the old key's row is still in the table. `.mesh people list`
> still labels the refused identity by its grant (`trusted`); the one `error:` line is your signal. Use destination
> grants when you want the mark; the `--identity` preview says so. The two lines read:
>
> ```text
> warning: instance <dest8> was heard under identity <old>, trusted for all destinations, and is now presented under identity <new>, which is also trusted for all destinations and is served while it asks because collision_protection is off; no record carries the instance, so nothing is marked. If the peer rotated, confirm with its holder out of band; otherwise .mesh access block --identity <new>
>
> error: instance <dest8> was heard under identity <old>, trusted for all destinations, and is now presented under identity <new>, which is refused when it asks; no record carries the instance, so nothing is marked. Confirm with the identity's holder out of band before granting anything: if the peer rotated, run .mesh access trust <new destination>; otherwise .mesh access block --identity <new>
> ```

## Rotation

`.mesh config rotate-identity` mints a new identity for this config dir. It is a dry run by default and takes
`--confirm rotate-<short>` from that dry run (see [Mesh Commands](Mesh-Commands#mesh-config-rotate-identity) for the block it
prints). It runs only while no node on this config dir is running in any process: each running node holds
`mesh/identity.key.lock`, and a holder in another process is refused with
`A mesh node on this config dir is running in a Coyote process ...`.

What happens: the old private key is replaced (the new key is renamed over the old file, so a backup you made earlier
still holds the old identity until peers re-trust), the old hash is appended to `mesh/identity.predecessors.jsonl`,
and the instance id is unchanged, so the node announces a new destination under the new identity. Every peer that
trusted you now sees a stranger (or a key-change mark, if they held a destination grant) and has to `.mesh access trust`
again after verifying the new hash out of band. Your own trust list keeps its entries but one: the old identity's
"this node" grant, which nothing can use once the old private key is gone, is retired and the new identity is trusted
as "this node" in its place, in the same write. If you had taken that grant back with `.mesh access revoke --identity`, or
the old identity is blocked, the new identity is not trusted either, and the rotation says to run
`.mesh access trust --identity <new>` when you want it.
`.mesh config show` shows the retired identities under `identity predecessors`. The verb's output is on
[Mesh Commands](Mesh-Commands#mesh-config-rotate-identity).

## Identity file protection

The identity is a 64-byte private key. On unix it is written `0600` in a `0700` `mesh/` directory and refused when
readable by others, with a `chmod 600` remedy. On Windows it is created with an owner-only DACL and refused when that
DACL is widened; the remedy and the caveats are on [Mesh Platform Support](Mesh-Platform-Support).

Every mesh store, the key, `trust.yaml`, the predecessors file, the share files and the grant store alike, is written
to a regular file only. A path that is a symlink is refused before anything is written:

```text
'<path>' is a symlink; mesh state is written only to regular files. Replace the link with the file it points to and try again.
```

Two processes sharing a cache dir cannot run the same session's node: the instance lock under
`<COYOTE_CACHE_DIR>/mesh/` refuses the second with
`` `This session already has mesh enabled in another Coyote process (pid N). Run `.mesh on --fresh` here to join the mesh with a new ephemeral destination, or turn mesh off in the other process first.` ``
The lock is per cache dir while the instance id lives in the session file under the config dir, so two processes
with the same config dir and session but different cache dirs (a `coyote --sandbox` copy, a second container with
its own cache, two machines sharing one config dir) are not refused, and both announce the same destination. Use
`.mesh on --fresh` on one side, or a different session.

## Everything a peer sends is data

Names, intros, titles and message bodies are peer-supplied text. The REPL says so in its footers, the tool
descriptions say so to the model, and the envoy's instructions say so to the envoy. What bounds the envoy
mechanically: read-only tools confined to the working directory with a name deny-list, an empty `global_tools`
list, a 30 s kill on every tool call, the peer-spend budget and a fresh child context per job, carrying only that
thread's remembered turns when `mesh.envoy_memory.enabled` is on (see
[Conversation memory](Mesh#conversation-memory)). Inside those bounds
the envoy's behaviour is prompt-level instruction, and peer text is one of its inputs.

Related guards:

- The [peer-spend budget](Mesh-Configuration#the-peer-spend-budget) caps what one identity can make your envoy spend.
- A macro step starting with `.mesh` is refused, so a shared macro cannot grant trust; see [Mesh Commands](Mesh-Commands#where-mesh-is-refused).
- `display_name_on_public` withholds your display name from announces when a public interface is configured; the
  status card still carries it, but only to peers you trust.
