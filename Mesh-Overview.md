Type `.mesh` on its own and Coyote shows where your session stands on the [Coyote Mesh](Mesh): whether it is on,
who it is, how it reaches the mesh service, what is waiting for you, and the one thing to do next. This page shows
what that overview prints and how to read each line. It only reads; it never changes, sends or clears anything.

## What `.mesh` shows

With the mesh on, the overview looks like this:

```text
> .mesh
Mesh: on
user ID: abababababababababababababababab
session address: cdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcd
name: Ada
connection: local (127.0.0.1:37428) connected
sessions on this network: 3
trusted sessions seen online: 2
unread messages: 4
requests to be trusted: 1
file requests: 0
questions escalated to you: 5
Next: `.mesh envoy questions` lists the questions escalated to you.
`.mesh help` lists the mesh commands.
```

`.mesh` takes no arguments. The last line is always the same, and `.mesh help` lists every group of commands.

## Reading each line

| Line                           | What it tells you                                                                                                                    |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `Mesh: on`                     | This session has joined the mesh.                                                                                                    |
| `user ID`                      | Your [user ID](Mesh-Glossary#names-ids-and-addresses), shared by every session on this config dir.                                    |
| `session address`              | This session's own [session address](Mesh-Glossary#names-ids-and-addresses). Another user needs it only to name this session by hand. |
| `name`                         | The name this session shows to others. The line is left out when there is none.                                                     |
| `connection`                   | How this session reaches the mesh service on this machine, and whether it is `connected`. The line is left out when there is no such connection set up. |
| `sessions on this network`     | How many sessions the mesh service found on your local network by itself.                                                            |
| `trusted sessions seen online` | Sessions you trust that were seen online recently and have not left the mesh.                                                        |
| `unread messages`              | Messages other sessions sent this one that you have not read; `.mesh messaging inbox` shows them.                                    |
| `requests to be trusted`       | Sessions asking you to trust them; `.mesh access requests` lists them.                                                               |
| `file requests`                | Requests for files you do not share; `.mesh files requests` lists them and asks you about each one (see [Mesh File Sharing](Mesh-File-Sharing#answering-file-requests)). |
| `questions escalated to you`   | Questions your envoy passed to you because it could not answer them; `.mesh envoy questions` lists them.                             |

The words are the ones on [Mesh Glossary](Mesh-Glossary). A count of `0` means there is nothing there.

## When a count says "not known"

A count reads `not known` when Coyote could not find it out, rather than showing a number that may be wrong:

```text
> .mesh
Mesh: on
user ID: abababababababababababababababab
session address: cdcdcdcdcdcdcdcdcdcdcdcdcdcdcdcd
connection: local (127.0.0.1:37428) not running, retrying: nothing answered
sessions on this network: not known
trusted sessions seen online: 2
unread messages: 4
requests to be trusted: not known
file requests: not known
questions escalated to you: not known
Next: the mesh service is not running on this machine. Start it; `.mesh status` shows when this session connects to it.
`.mesh help` lists the mesh commands.
```

- `sessions on this network` is `not known` when the mesh service gave no count, or when there is no connection to it.
- `requests to be trusted` is `not known` when the file that keeps those requests cannot be read.
- `file requests` and `questions escalated to you` are both `not known` when the file that keeps the requests other
  sessions sent you cannot be read.

The rest of the overview still stands, and the reason is written to the log. `trusted sessions seen online` and
`unread messages` are always a number.

## When the mesh is off

With the mesh off for this session, the overview is short:

```text
> .mesh
Mesh: off for this session.
unread messages: 0
Next: `.mesh on` joins the mesh for this session.
`.mesh help` lists the mesh commands.
```

## What to do next

The `Next:` line names the one thing most worth doing now. Only the first that applies is shown, in this order:

| When                                          | The `Next:` line                                                                                              |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| the mesh is off                               | `` Next: `.mesh on` joins the mesh for this session. ``                                                          |
| the mesh service is not running               | `` Next: the mesh service is not running on this machine. Start it; `.mesh status` shows when this session connects to it. `` |
| a question was escalated to you               | `` Next: `.mesh envoy questions` lists the questions escalated to you. ``                                        |
| a session asked you to trust it               | `` Next: `.mesh access requests` lists the requests to be trusted. ``                                            |
| a session asked you for files                 | `` Next: `.mesh files requests` lists the requests for your files. ``                                            |
| you have unread messages                      | `` Next: `.mesh messaging inbox` shows your unread messages. ``                                                  |
| nothing is waiting                            | `Nothing is waiting on you.`                                                                                  |

Setting up the mesh service is covered on [Mesh Deployment](Mesh-Deployment), and every command the overview names
is on [Mesh Commands](Mesh-Commands).
