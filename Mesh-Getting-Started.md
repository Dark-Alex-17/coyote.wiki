This page takes you from nothing to two [Coyote Mesh](Mesh) sessions that trust each other and can talk. One
session sends an invite code, the other answers it, and both end up trusted. It works the same for two sessions on
one machine and for two machines on one network.

## Before you start

Every machine needs the [mesh service](Mesh-Glossary#machines-and-networks) running. The mesh service is the program
`rnsd`, and one command installs and starts it:

```sh
curl -fsSL https://raw.githubusercontent.com/Dark-Alex-17/coyote/refs/heads/main/scripts/mesh-relay.sh | bash
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "iwr -useb https://raw.githubusercontent.com/Dark-Alex-17/coyote/refs/heads/main/scripts/mesh-relay.ps1 | iex"
```

The Coyote installer runs the same script when you pass it `--with-mesh` (`-WithMesh` on Windows). You need it once
per machine, and every Coyote session on that machine uses it. [Mesh Deployment](Mesh-Deployment#setting-up-rnsd) has
the details, and [Mesh Platform Support](Mesh-Platform-Support) covers Windows.

Then turn the mesh on in `config.yaml`. `.mesh setup` asks a few questions and writes the `mesh:` block for you, with a
backup of the old file (see [Mesh Configuration](Mesh-Configuration#setting-up-with-mesh-setup)). By hand, the
smallest block is:

```yaml
mesh:
  enabled: true
```

Keep `function_calling_support: true` as well. Start Coyote with a session name, `coyote --session dev`, and it joins
the mesh by itself:

```text
Joined the mesh as you / dev (ef4e4c9f); .mesh help shows the commands and what they mean.
```

With the mesh left off in `config.yaml`, `.mesh on` joins by hand.

## Inviting someone

Call the two sessions A and B. A makes an invite code:

```text
> .mesh invite
Invite code (one use, expires in 24h at 2026-12-26 14:05 UTC):

  mesh-...

Send it to them yourself. They answer it from their Coyote and send you back a reply code; accepting that reply with `.mesh invite accept <reply-code>` trusts the one session that answered.
Anyone holding this code can answer it, so share it only with them and accept only a reply code they sent you.
It names this session's address: after `.mesh on --fresh` it no longer reaches you. `.mesh invite list` shows your open invites.
```

The code starts with `mesh-` and is set alone on its own line, so it is easy to copy. Send it to B over something you
already use, like a chat or an email. An invite allows one use, lasts 24 hours and trusts the one session that
answers. Flags change that:

- `--user` trusts every session of the user who answers, now and later.
- `--expires <dur>` sets how long it lasts, such as `1h` or `7d`, up to `30d`.
- `--uses <n>` lets more than one person answer it, up to 100.
- `--label "text"` names the invite, so `.mesh invite list` tells you whom it was for.

`.mesh invite list` shows your open invites, and `.mesh invite cancel <code>` stops one from working.

## Answering an invite

B enters the code:

```text
> .mesh connect <invite-code>
```

If B has not seen A online yet, Coyote first prints `Looking for <dest8>; Ctrl-C cancels...` while it finds A. Then it
asks how far to trust A:

```text
Trust only the session that invited you, or every session of its user?
```

The answers are `Only this session` and `Every session of this user`. Put `--session` or `--user` on the line to skip
the question. With `Only this session`, B sees:

```text
Trusted <A's user> / <A's session> - added. <A's user> is now known - their other sessions may ask to be trusted - but only this session is trusted.
Your reply code: mesh-...
Send this reply code back to whoever invited you, for them to enter with `.mesh invite accept <reply-code>`. You are waiting for them to accept: until they enter it, their session does not answer yours.
Lost the reply code? Run `.mesh connect` with the same invite code again to see it.
```

B now trusts A, and B sends the reply code back to A the same way the invite came. A's session does not answer B's
until A accepts the reply; [Mesh Trust Model](Mesh-Trust-Model#what-each-step-trusts) explains why, and what an invite
code gives away to whoever holds it.

## Accepting the reply

A enters the reply code:

```text
> .mesh invite accept <reply-code>
<B's user> / <B's session> is now trusted: that session can message you, ask your envoy and fetch the files you share.
```

For an invite made with `--user`, the line reads `<B's user> is now trusted, every session of theirs, now and later.`
instead. Accepting uses up one use of the invite.

## Checking that it worked

Run `.mesh people list` in both sessions. Each lists the other with `trusted` in the `trust` column. From here:

- `.mesh doctor <who>` checks what stands between you and one session, and says what to do about each problem. It
  sends nothing.
- `.mesh people status <who>` shows the other session's status card.
- `.mesh messaging send <who> "hello"` sends your own words. The other session's envoy answers, and the answer comes
  back as a `[mesh:reply] ... replies: ...` line and in `.mesh messaging inbox`.

Every other command is on [Mesh Commands](Mesh-Commands).

## Two sessions on one machine

Two sessions that share a config dir are one user: they share the trust list, so there is nothing to invite. To try
the invite from both sides on one machine, give each session its own config dir and cache dir. Both still use the same
mesh service.

```sh
mkdir -p ~/mesh-a ~/mesh-a-cache ~/mesh-b ~/mesh-b-cache
```

Put a `config.yaml` in each config dir with your usual `clients:` block and the `mesh:` block above. The `.mesh`
commands make no model calls; only the envoy does, so any `clients:` block that loads is enough. Then start one
session in each of two terminals:

```sh
COYOTE_CONFIG_DIR=$HOME/mesh-a COYOTE_CACHE_DIR=$HOME/mesh-a-cache coyote --session a
COYOTE_CONFIG_DIR=$HOME/mesh-b COYOTE_CACHE_DIR=$HOME/mesh-b-cache coyote --session b
```

Each prints its own `Joined the mesh as you / ...` line. Now follow the steps above:

1. In A: `.mesh invite`, and copy the code.
2. In B: `.mesh connect <invite-code>`, and copy the reply code.
3. In A: `.mesh invite accept <reply-code>`.
4. In both: `.mesh people list` shows the other as `trusted`.
5. In each: `.mesh doctor <who>`, naming the other session, reports nothing in the way.

`.mesh setup` run in A writes `~/mesh-a/config.yaml` and keeps the old file as `~/mesh-a/config.yaml.bak`.

## Two machines on one network

Two people on the same Wi-Fi follow the same steps, one session on each machine. Each machine runs its own mesh
service, set up as in [Before you start](#before-you-start), and the two find each other on the local network by
themselves. Accept the firewall prompt the setup triggers; the ports are on
[Mesh Platform Support](Mesh-Platform-Support#running-rnsd-per-platform). A guest Wi-Fi that keeps its clients apart
also keeps the two machines from hearing each other, so use an ordinary network.

For machines on different networks, the mesh service needs a relay; see [Mesh Deployment](Mesh-Deployment#the-ladder).

## When it does not work

`.mesh doctor` with no session named checks your own session first: its connection to the mesh service, the
sessions seen and your mailbox server. [Mesh Troubleshooting](Mesh-Troubleshooting) walks through every check it
makes. These are the messages you are most likely to see:

- `This code is cut off. Check that you copied all of it, or ask for it to be sent again.` and
  `This code has a typo. Check it against the code you were sent, or ask for it to be sent again.` mean the code
  did not arrive whole.
- `This is a reply code, not an invite code.` means the reply code went to `.mesh connect`; it belongs in
  `.mesh invite accept`. The opposite mistake says `This is an invite code, not a reply code.`
- ``Lost the reply code? Run `.mesh connect` with the same invite code again to see it.`` is printed under every
  reply code. B runs `.mesh connect` with the same invite code and gets the same reply code back, to send to A again.
- `That code does not match an open invite. Invites expire, get used up and can be cancelled.` means the invite is
  gone. A makes a new one with `.mesh invite`.
- `<dest8> is not reachable yet; try again once both sessions are on the mesh. The invite was not used.` means A
  could not find B. Check that B is still on the mesh, then run `.mesh invite accept` again.

## Trusting by hand

You can also trust without an invite. Each side reads its whole session address, the `session address` row of
`.mesh config show`, to the other over a channel you already trust, such as a call. Each then runs
`.mesh access trust session <address>` with the other's address. The two sessions can talk once both sides have done
it.
[Mesh Trust Model](Mesh-Trust-Model) explains what trust allows.
