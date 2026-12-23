These are the words [Coyote Mesh](Mesh) uses in its commands, in its help and on these pages. `.mesh help` and
`.mesh <group>` explain the same words in the same way.

Some rows also list older or more technical words for the same thing. You may meet them in a log file, in the
mesh service's own settings or on other sites. Coyote does not use them itself, so this page is where to look them up.

## The basics

| Word               | What it means                                                                                                      |
|--------------------|--------------------------------------------------------------------------------------------------------------------|
| **mesh**           | Sessions talking directly to each other over Reticulum, through the mesh service on each machine.                  |
| **user**           | Someone, or one installation, on the mesh; one user can run several sessions. You are `you`.                       |
| **session**        | One running Coyote session of a user; you reach a user through their sessions.                                     |
| **envoy**          | The agent that answers other sessions for yours from your brief, so they do not interrupt you.                     |
| **trust**          | Only sessions you trust can message you, ask your envoy or fetch the files you share; `.mesh access` manages it.   |
| **mailbox server** | Where messages wait while a session is away; `.mesh messaging sync` fetches them now.                              |

Everything on one config dir is one user. A session is written `<user> / <session>`, such as `Bea / review`.

## Names, IDs and addresses

| Word                | What it means                                                                                                                                                  | Older or technical words                   |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| **user ID**         | The ID every session of one user shares. It comes from the key under the `mesh/` directory of the config dir. `.mesh config show` shows yours.                  | identity, identity hash, user hash, key    |
| **session address** | The address of one running session, made from its user's key and the session's own id. You need it only when you name a session by hand.                     | destination, destination hash, session hash |
| **short user ID**, **short address** | The first 8 characters of a user ID or a session address. `.mesh people info <who>` shows them whole.                                   |                                            |
| **name**            | A user or session shows the name you gave it, else the one it advertised (its own text), else its short user ID or short address.                            | display name                               |

You can type a user, a session or `<user>/<session>` wherever a command asks for a user ID or an address. Rotating the
key (`.mesh config rotate-identity`) changes your user ID and every session address.

## Being seen and reaching others

| Word                         | What it means                                                                                                          | Older or technical words           |
|------------------------------|------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| **seen**, **online**         | A session tells the sessions around it that it is there when it joins and then hourly. "last seen 3m ago" is the last time that was heard. | announce, heard, sighting |
| **reachable**                | Coyote knows a way to that session right now. While it is still finding one, it says "looking for <who>...".          | path, path request, path known     |
| **connection**               | A direct, encrypted connection between two sessions.                                                                    | link                               |
| **left**                     | The session said it was leaving the mesh; this clears once it is seen online again.                                    |                                    |
| **sessions on this network** | How many sessions the mesh service found on your local network by itself. `.mesh status` shows the count.             | LAN count                          |

## Trust

| Word                      | What it means                                                                                                       | Older or technical words   |
|---------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------|
| **trusted**               | May message you, ask your envoy and fetch your shared files.                                                        |                            |
| **known**                 | You keep a record of the user that grants nothing; they are refused, but their requests to be trusted are listed.   |                            |
| **stranger**              | Someone you know nothing about; their messages are dropped unread.                                                  |                            |
| **blocked**               | Refused, and their requests to be trusted are dropped without a word.                                               |                            |
| **request to be trusted** | A session asking you to trust it, with an optional intro; `.mesh access requests` lists them.                       | knock, connection request  |

You trust one session with `.mesh access trust session <who>`, or every session of a user, now and later, with
`.mesh access trust user <who>`. [Mesh Trust Model](Mesh-Trust-Model) has the rest.

## Machines and networks

| Word               | What it means                                                                                                                              | Older or technical words                      |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| **mesh service**   | The program on each machine that carries the mesh for every Coyote session on it. That program is `rnsd`. Coyote talks only to the mesh service on its own machine. | shared instance, local daemon       |
| **relay**          | A machine that passes traffic on between others, so sessions on different networks can reach each other. Your team may run a private one; a public one is open to anyone. | transport node, TCP interface |
| **mailbox server** | Where messages wait while a session is away (see above).                                                                                   | propagation node, lxmd, store-and-forward     |

## Coyote's own words

These keep their names everywhere:

| Word            | What it means                                                                                     |
|-----------------|---------------------------------------------------------------------------------------------------|
| **brief**       | What your session is doing, as your envoy sees it; the envoy answers other sessions from it.      |
| **status card** | The short summary of your session that a trusted session can ask for.                             |
| **share**       | A file or folder you let trusted sessions fetch; see [Mesh File Sharing](Mesh-File-Sharing).      |
| **block**       | Refuse a session or a user, and drop their requests to be trusted without a word.                 |

Settings, commands and their flags keep their names too, even where the word differs from this page, so your
scripts and macros keep working. The tools the model uses return the same machine values as before.

## Words you will not see

LXMF, name hashes and msgpack are parts of the protocol under the mesh. Coyote never shows them; the
[SCOPE specification](https://github.com/Dark-Alex-17/scope-protocol) covers them for developers.
