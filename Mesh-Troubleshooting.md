This page is for when a [Coyote Mesh](Mesh) session cannot reach another one, or another session cannot reach
yours. Start with `.mesh doctor`: it checks your own session, or what stands between you and one other session, and
says what to do about each problem it finds.

`.mesh doctor` sends nothing to anyone. It reads what your session already knows and asks the
[mesh service](Mesh-Glossary#machines-and-networks) on your machine one quick question, so you can run it as often as
you like.

## Reading a report

Every report has the same shape: a heading, one line per check, and a summary.

```text
> .mesh doctor
Checking this session's mesh:
  pass  mesh on: the mesh is on in this session
  pass  connection to the mesh service: connected to the mesh service
  pass  what the mesh service last reported: 1 other machine on this network
  warn  sessions seen: no other session seen yet; working alone is fine
        next step: check that the other session is on the same network and has the mesh on
  warn  mailbox server: no mailbox server seen; messages to people who are offline can't be held for them
        next step: add one to `mesh.propagation_nodes`
Summary: 0 failed, 2 to look at, 3 passed.
```

Each line starts with a mark, then the name of the check and what it found:

- `pass` means there is nothing to do.
- `warn` is worth a look, but the mesh may still work. It can be a moment from fixing itself, or a normal state such
  as working alone.
- `FAIL` means the mesh cannot work this way until you act.

A `next step:` line under a check says what to do. Every `FAIL` has one, and a `warn` has one when there is something
to do. The last line counts the marks: `Summary: <n> failed, <n> to look at, <n> passed.` Fix the `FAIL` lines first,
top to bottom, then run `.mesh doctor` again.

## Checking your own session

`.mesh doctor` with nothing after it checks your own session, in this order.

### mesh on

| Mark   | What it says                                                    | Next step                                       |
|--------|-----------------------------------------------------------------|-------------------------------------------------|
| `pass` | `the mesh is on in this session`                                |                                                 |
| `FAIL` | `the mesh is set to start but is not running in this session`  | ``run `.mesh on` ``                             |
| `FAIL` | `the mesh is off`                                               | ``join with `.mesh on`, or set `mesh.enabled` `` |

When the mesh is not running, this is the only check: nothing after it can be read. The first `FAIL` means
`mesh.enabled` is on but the session did not join; the second means the mesh is off in `config.yaml` too, and
[Mesh Getting Started](Mesh-Getting-Started#before-you-start) shows how to turn it on.

```text
> .mesh doctor
Checking this session's mesh:
  FAIL  mesh on: the mesh is off
        next step: join with `.mesh on`, or set `mesh.enabled`
Summary: 1 failed, 0 to look at, 0 passed.
```

### connection to the mesh service

| Mark   | What it says                                          | Next step                                                              |
|--------|-------------------------------------------------------|------------------------------------------------------------------------|
| `pass` | `connected to the mesh service`                       |                                                                        |
| `FAIL` | `this session has no connection to the mesh service`  | ``turn the mesh off and on again with `.mesh off` and `.mesh on` ``     |
| `FAIL` | `the mesh service isn't running on this machine`      | `start the mesh service`                                               |
| `warn` | `reconnecting to the mesh service`                    | `wait a moment and check again`                                        |

Your session talks to the mesh only through the mesh service on its own machine. When the service is not running,
start it as [Mesh Getting Started](Mesh-Getting-Started#before-you-start) shows; on Windows, see
[Mesh Platform Support](Mesh-Platform-Support). A `reconnecting` warning usually clears by itself within a few
seconds.

### what the mesh service last reported

| Mark   | What it says                                                                                           | Next step |
|--------|--------------------------------------------------------------------------------------------------------|-----------|
| `pass` | `<n> other machines on this network`, with `, and a relay is connected` when one is                    |           |
| `pass` | `the machines on this network could not be counted`, or `not looking for machines on this network`, either followed by `, and a relay is connected` |           |
| `warn` | `the mesh service has not answered yet`                                                                |           |
| `warn` | `the mesh service could not count the machines on this network, and no relay is connected`             |           |
| `warn` | `the mesh service is not looking for machines on this network, and no relay is connected`              |           |

This is how far the mesh service can see: the other machines on your local network, and whether a
[relay](Mesh-Glossary#machines-and-networks) connects you to other networks. One machine reads `1 other machine on
this network`. The two `no relay is connected` warnings mean your session can reach nothing beyond itself: the
service neither sees your local network nor has a relay. Sessions on other networks need a relay; see
[Mesh Deployment](Mesh-Deployment#the-ladder).

### sessions seen

| Mark   | What it says                                          | Next step                                                                          |
|--------|-------------------------------------------------------|------------------------------------------------------------------------------------|
| `pass` | `<n> sessions seen` (`1 session seen` for one)        |                                                                                    |
| `warn` | `no other session seen yet; working alone is fine`   | `check that the other session is on the same network and has the mesh on`         |

A session is [seen](Mesh-Glossary#being-seen-and-reaching-others) when it tells the sessions around it that it is
there, as it joins and then hourly. Your own session is not counted. If you expect another session and none is seen,
check that it has the mesh on, then see [When nothing is seen](#when-nothing-is-seen) below.

### mailbox server

| Mark   | What it says                                                                                    | Next step                                           |
|--------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| `pass` | `the chosen mailbox server is seen`, or `all <n> chosen mailbox servers are seen`               |                                                     |
| `pass` | `<n> mailbox servers seen` (`1 mailbox server seen` for one), when you chose none               |                                                     |
| `warn` | `the chosen mailbox server has not been seen yet`, or `<n> of <m> chosen mailbox servers not seen yet` | ``check the addresses in `mesh.propagation_nodes` `` |
| `warn` | `no mailbox server seen; messages to people who are offline can't be held for them`             | ``add one to `mesh.propagation_nodes` ``             |

A [mailbox server](Mesh-Glossary#machines-and-networks) holds messages for a session that is away. You choose yours
in the `mesh.propagation_nodes` setting (see [Mesh Configuration](Mesh-Configuration)); with none chosen, any one seen
will do. Without one, two sessions can still talk while both are online.

## Checking one session

`.mesh doctor <who>` checks what stands between you and one other session. `<who>` is a user, a session or
`<user>/<session>`, as in every other command. Naming your own session is refused, and with the mesh off you get the
report on your own session instead, since no other session can be checked.

```text
> .mesh doctor Bea/review
Checking Bea / review (3f9a1c2e):
  pass  trust: you trust them
  pass  last seen: last seen 2m ago
  pass  Coyote version: your versions of Coyote can talk to each other
  pass  reachable: a route to them is known
  pass  last connection: no request to them has failed since the mesh came on
  pass  did they refuse you: they have not refused a request for their status card
  warn  reply code: waiting for them to accept your reply code; it clears once you message or check on them
        next step: Send them the reply code again: `.mesh connect <code>` with their invite code shows it again.
Summary: 0 failed, 1 to look at, 6 passed.
```

The heading names the session and its short address. In a next step, `<who>` is filled in with that short address,
so you can copy the command as it stands. The checks run in this order.

### trust

| Mark   | What it says                                                                     | Next step                                                                                  |
|--------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `pass` | `you trust them`                                                                 |                                                                                            |
| `warn` | `not seen yet, so their trust can't be checked`                                  |                                                                                            |
| `FAIL` | `you blocked this session of theirs`                                             | ``unblock it with `.mesh access unblock session <who>` ``                                  |
| `FAIL` | `you blocked this user`                                                          | ``unblock them with `.mesh access unblock user <who>` ``                                   |
| `FAIL` | `this session now belongs to a different user ID from the one you trusted`      | `check with them that they started over with a new user ID before you trust it again`     |
| `FAIL` | `you trust another session of theirs, but not this one`                          | ``trust it with `.mesh access trust session <who>` ``                                      |
| `FAIL` | `you have not trusted them`                                                      | ``trust them with `.mesh access trust session <who>` ``                                    |

This is your side of the trust: whether your session lets theirs in. Theirs is a separate choice, made on their side,
and the checks further down show it. The `different user ID` line means the session is now presented under another
key, which may be someone else using the old name; never trust it again before you have asked them.
[Mesh Trust Model](Mesh-Trust-Model#key-changes) explains why.

### last seen

| Mark   | What it says                                              | Next step                                                          |
|--------|-----------------------------------------------------------|--------------------------------------------------------------------|
| `pass` | `last seen <time> ago`                                    |                                                                    |
| `warn` | `last seen <time> ago; they may have left`                |                                                                    |
| `warn` | `they said they were leaving; last seen <time> ago`       |                                                                    |
| `FAIL` | `they have not been seen on this network`                 | `check that they are on the same network and have the mesh on`    |

`they may have left` means they have not been seen for long enough that they may have gone without saying so. A
session that has never been seen cannot be reached; see [When nothing is seen](#when-nothing-is-seen).

### Coyote version

| Mark   | What it says                                                                                              | Next step                                             |
|--------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| `pass` | `your versions of Coyote can talk to each other`                                                          |                                                       |
| `warn` | `not seen yet, so their version can't be checked`                                                         |                                                       |
| `FAIL` | `their Coyote speaks mesh protocol <n> and yours speaks <n>, so nothing can be sent to them`              | `update your Coyote; theirs is newer`, or `ask them to update their Coyote; theirs is older` |

### reachable

| Mark   | What it says                              | Next step                                             |
|--------|-------------------------------------------|-------------------------------------------------------|
| `pass` | `a route to them is known`                |                                                       |
| `warn` | `no route to them is known right now`     | `wait until they are seen online, then check again`  |

This is the one question `.mesh doctor` asks the mesh service: whether it knows a way to that session right now. A
session that was seen a while ago can stop being
[reachable](Mesh-Glossary#being-seen-and-reaching-others) until it is seen again.

### last connection

| Mark   | What it says                                                                                     | Next step                                                     |
|--------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| `pass` | `no request to them has failed since the mesh came on`                                           |                                                               |
| `warn` | `no answer came back to the last request, <time> ago`                                            | `try again in a minute`                                       |
| `warn` | `no connection to them came up for the last request, <time> ago`                                 | `check that they are on and have the mesh on`                |
| `warn` | `they turned down the last request, <time> ago`                                                   | ``ask them to trust you with `.mesh access ask <who>` ``      |
| `warn` | `they turned down the last request, <time> ago, because your versions of Coyote differ`         | `one of you needs to update Coyote`                           |

This is the last time your session asked theirs for something, such as a message or `.mesh people status`, and it
failed. When the Coyote version check has already failed, the version line has no next step of its own, since that
check says which side has to update.

### did they refuse you

| Mark   | What it says                                                                                                         | Next step                                                  |
|--------|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| `pass` | `they have not refused a request for their status card`                                                              |                                                            |
| `warn` | `they refused or did not answer a request for their status card; they may not have trusted you yet`                  | ``ask them to trust you with `.mesh access ask <who>` ``   |
| `warn` | `they also refused or did not answer a request for their status card`                                                |                                                            |

Coyote asks the sessions you trust for their status card in the background. When they keep turning it down, the most
likely reason is that they have not trusted you. The second warning appears when the last connection check already
says they turned you down, so the next step is not repeated.

### reply code

| Mark   | What it says                                                                                     | Next step                                                                                                   |
|--------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| `warn` | `waiting for them to accept your reply code; it clears once you message or check on them`        | ``Send them the reply code again: `.mesh connect <code>` with their invite code shows it again.``          |

This check appears only after you answered their invite with `.mesh connect` and they have not answered your session
since. Until they enter your reply code with `.mesh invite accept <reply-code>`, their session does not answer yours,
so messages and `.mesh people status` go unanswered. Ask them whether they accepted it, and send it again if they lost
it: `.mesh connect` with the same invite code prints the same reply code. The warning clears once their session
answers yours, or when you revoke or block them. [Mesh Trust Model](Mesh-Trust-Model#waiting-for-them-to-accept-your-reply-code)
has the details.

## When nothing is seen

When `sessions seen` warns, or `last seen` fails for a session you expect, the two sessions are not hearing each
other. Most often one of these is the cause:

- The other session does not have the mesh on. Run `.mesh doctor` there too.
- The two machines are on different networks, or on a guest Wi-Fi that keeps its clients apart. Sessions on
  different networks need a relay; see [Mesh Deployment](Mesh-Deployment#the-ladder).
- A firewall blocks the mesh service. The ports are on
  [Mesh Platform Support](Mesh-Platform-Support#running-rnsd-per-platform).

[Mesh Deployment](Mesh-Deployment#when-the-lan-is-silent) goes further for a local network that stays silent,
[Moving between networks](Mesh-Deployment#moving-between-networks) covers a laptop that changes networks, and
[Joining with some interfaces down](Mesh-Deployment#joining-with-some-interfaces-down) covers a session that joined
while part of its setup was missing.
