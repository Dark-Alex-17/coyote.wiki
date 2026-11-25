The [Coyote Mesh](Mesh) works the same on Linux, macOS and Windows. The one difference is how the identity file, the
key pair your node signs with, is protected: unix uses permission bits and Windows uses ACLs.

## Identity file protection

| Platform | How the key is protected                                   | What is refused                                                                           |
|----------|------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| unix     | `0600` file inside a `0700` `mesh/` directory              | A key readable by others: `` `Mesh identity file '<path>' is readable by other users (mode <mode>). A private key other users can read must not be used. Run `chmod 600 <path>` and try again.` `` |
| Windows  | Created owner-only with a protected, single-ACE DACL       | A widened DACL or a wrong owner; the refusal carries the curative remedy below            |

On Windows the refusal reads:

```text
Mesh identity file '<path>' <problem>. A private key whose permissions cannot be vouched for must not be used. Run <remedy> and try again, or delete the file to mint a new identity; any trust other users hold for the old identity is lost.
```

where `<problem>` is one of `is owned by another user`, `has no DACL, so every user can read it`,
`inherits permissions from its directory`,
`carries an access-control entry that is not a plain allow for the current user` or `grants access to nobody`, and
`<remedy>` is up to three commands, printed separately because PowerShell 5.1 has no `&&`:

1. `takeown /F "<path>"`, only when another user owns the file. It has to run from an elevated (Administrator)
   prompt; the refusal appends a note saying so when this step is included.
2. `icacls "<path>" /reset`
3. `icacls "<path>" /inheritance:r /grant:r *<your SID>:F`

Limits to keep in mind:

- A local Administrator can always take ownership. That is the same as `0600` against root on unix, not absolute
  protection.
- On FAT32 or exFAT the DACL is a silent no-op. Coyote warns and proceeds:
  `Mesh identity file '<path>' is on a <FAT32|exFAT> volume, which stores no file permissions: every user of this machine can read the key. Keep the config dir on an NTFS or ReFS volume to keep the key private.`
- The instance lock is mandatory on Windows rather than advisory, so a refusal there can omit the holder's pid: the
  locked file cannot be read through another handle.

Default directories on Windows: the config dir is `%APPDATA%\coyote`, so the key is
`%APPDATA%\coyote\mesh\identity.key`; the cache dir is `%LOCALAPPDATA%\coyote`.

## Running rnsd per platform

The mesh runs over Reticulum, a networking stack that gives every participant a cryptographic identity. The usual way
to run it is one daemon per machine that owns the network interfaces: `rnsd`, a small background program that lets
several programs on one machine share them. The default `mesh.interfaces` attaches to that daemon's shared instance
(`local rnsd at 127.0.0.1:37428`; on Linux and Android the abstract socket `@rns/default`), the machine itself;
[Mesh Deployment](Mesh-Deployment#setting-up-rnsd) has what the setup script writes. Per platform:

- Linux: `scripts/mesh-relay.sh` registers the systemd user unit `coyote-rnsd`; `loginctl enable-linger <user>`
  keeps it running when you are logged out.
- macOS: the script registers the LaunchAgent `com.coyote.rnsd` (`~/Library/LaunchAgents/com.coyote.rnsd.plist`,
  log `~/Library/Logs/coyote-rnsd.log`). A changed plist is rewritten, and since launchd cannot reload it in place
  the script restarts the agent itself: `launchctl bootout gui/<uid>/com.coyote.rnsd`, a wait of up to 5 s for
  launchd to unload it, then `launchctl bootstrap gui/<uid> <plist>`.
  The config enables AutoInterface, and a LaunchAgent cannot raise the macOS firewall prompt itself: until Python is
  allowed, the log shows `AutoInterface[Coyote Local] No multicast echoes received on en0` (one line per interface)
  and no LAN peer is found. Allow it under System Settings > Network > Firewall > Options (Python, or rnsd), then
  restart the agent; the script prints the same pointer after bootstrapping the agent. Nodes that use only the
  loopback relay (the local `rnsd` and a Team Relay) are unaffected.
- Windows: `scripts/mesh-relay.ps1` (or the installer with `-WithMesh`) registers the Scheduled Task `Coyote rnsd`,
  which runs `rnsd` hidden at logon; log `%LOCALAPPDATA%\coyote\logs\rnsd.log`, config
  `%USERPROFILE%\.reticulum\config` (or `%USERPROFILE%\.config\reticulum\config` when that one already exists).
  Stopping the task does not stop rnsd: its `rnsd.exe` and `python.exe` keep running with the old config, so a
  restart ends their process tree too ([Setting up rnsd](Mesh-Deployment#setting-up-rnsd) has the one line the
  script prints). Run `rnstatus.cmd` (in `%LOCALAPPDATA%\coyote\bin`, beside `rnsd.cmd`) in Windows Terminal. Over
  SSH pass `-AllowRoot`, since an SSH session to an administrator account is always elevated. Building Coyote itself
  on Windows needs NASM, CMake and LLVM beside the Visual Studio build tools, and its tools need Git Bash on `PATH`:
  see [Building from source on Windows](Installation#building-from-source-on-windows).

The config enables AutoInterface, Reticulum's automatic discovery of other machines on the same local network, so
macOS and Windows ask whether to allow incoming connections. Both scripts print:
`Firewall: AutoInterface listens for LAN peers, and with enable_transport this rnsd forwards traffic for any Reticulum peer on the LAN (and on to the Team Relay when one is configured).`
On macOS this is followed by
`macOS will ask whether python/rnsd may accept incoming connections; allow it or discovery of LAN hosts will not work.`
and on Windows by
`Windows will ask whether python/rnsd may accept incoming connections; allow it or discovery of LAN hosts will not work.`

## A two-machine walkthrough on Windows

No automated test has run a live node on Windows; this walkthrough is how to check one by hand. It takes two
machines through joining, trusting, messaging, a knock and a key rotation, and says what each step should print.

### Setup

- Two Windows machines, W1 and W2, on one network.
- `rnsd` on both, set up by `scripts/mesh-relay.ps1`; Coyote keeps the shipped `local rnsd at 127.0.0.1:37428` and the
  two daemons find each other over the LAN through AutoInterface (allow the firewall prompt). The alternative is a
  relay both reach, a node that forwards traffic between others: the
  [propagation node container](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md)
  (a node that also holds a message for an offline recipient until they fetch it) on any host, or an `rnsd` on
  another host with the `scripts/mesh-relay.sh` config and `listen_ip = 0.0.0.0` on its TCP server interface
  ([Setting up rnsd](Mesh-Deployment#setting-up-rnsd) quotes the `[[Coyote Sessions]]` stanza to edit; the relay
  authenticates nobody: keep 4242 firewalled to W1 and W2). Each machine's rnsd then dials it with
  `-Relay <relay>:4242`, or Coyote dials it directly with `host: <relay>` in place of its own daemon
  ([Running without rnsd](Mesh-Deployment#running-without-rnsd)).
- Coyote on both, each with a `config.yaml` carrying `function_calling_support: true` and:

  ```yaml
  mesh:
    enabled: true    # the REPL joins at start when a session is open; started without --session it prints the no-session refusal and step 2 joins
    announce: true
    display_name: w1          # w2 on the other machine
    interfaces:
      - type: local           # or type: private with host: <relay>, port: 4242 for the alternative
  ```

  The display name is what the knock line in step 10 quotes and what `.mesh people list` shows in place of a hash.

- Optionally, a global hook on every `mesh.*` event that appends `%COYOTE_EVENT%` and the `COYOTE_MESH_*` variables
  to a file, to check the hook lines below. See [Hooks](Hooks#mesh-events).

### Steps

1. Start rnsd on both (the script does; `rnstatus` lists its interfaces).
   Expect: `rnsd is listening on 127.0.0.1:4242` from the script, and `rnstatus` shows `Coyote Local` and
   `Coyote Sessions`.
2. W1: `coyote`, `.session w1`, `.mesh on`.
   Expect: the preview names `local rnsd at 127.0.0.1:37428: everyone reachable through this host's rnsd`; after confirming,
   `Joined the mesh as you / w1 (<dest8>); .mesh help shows the commands and what they mean.`, and `.mesh config show`
   lists the `user hash`, `session hash`, `session id` and interface rows.
   `%APPDATA%\coyote\mesh\identity.key` exists and `icacls` on it shows a single entry for your user with `(F)` and
   nothing inherited. No FAT32/exFAT warning on NTFS. Hook log: `mesh.started` with
   `COYOTE_MESH_INTERFACES=local`.
3. W2: the same with `.session w2`.
   Expect: within a few seconds `.mesh people list` on W1 lists `w2` with trust `untrusted`. W2 does not list W1 yet: the
   relay does not replay W1's announce (the periodic "I am here" broadcast by which nodes learn of each other), and
   Coyote re-announces hourly (plus a minute of slack, so the relay never counts a heartbeat as early), so W2 lists
   `w1` only when that heartbeat lands (up to an hour). Wait until both `.mesh people list` show the other before step 4.
   Hook on each: `mesh.peer.discovered` with `COYOTE_MESH_FIRST_SEEN=true`.
4. W2: `.mesh people status <W1-destination>`.
   Expect: refused locally with `... Status is only requested from sessions you trust.`
5. W2: `.mesh access trust session <W1-destination>`.
   Expect: `Trust <who>?`, then
   `Trusted <who> - added. <user> is now known - their other sessions may ask to be trusted - but only this session is trusted.`
   Hook: `mesh.trust.granted` with `COYOTE_MESH_TRUST_TIER=destination`.
6. W2: `.mesh people status <W1-destination>` again.
   Expect: `Asking <W1's user> / <W1's session> (<W1 dest8>) for its status card; Ctrl-C cancels...`, then after the 30 s request timeout
   `no answer from "<W1's user> / <W1's session>" (<W1 dest8>): most likely it has not trusted this session (<W2 destination>). Its user can run .mesh access trust session <W2 destination> (or .mesh access unblock session <W2 destination> if they blocked this session). A status request is answered live or not at all; nothing queues it for later.`
   W1 drops the request silently because W1 has never trusted W2 or any session of W2's: nothing is printed there,
   no hook fires, and `.mesh access requests` shows `No requests to be trusted. A session that asks you to trust it appears here.`
7. W1: `.mesh access trust session <W2-destination>`.
   Expect: `Trust <who>?`, then
   `Trusted <who> - added. <user> is now known - their other sessions may ask to be trusted - but only this session is trusted.`
   Hook: `mesh.trust.granted` with `COYOTE_MESH_TRUST_TIER=destination`.
8. W2: `.mesh people status <W1-destination>`.
   Expect: the card (`name:`, `objective:`, `state:`, ..., `served:`).
9. W2: `.mesh messaging send <W1-destination> "hello from w2"`.
   Expect: `This sends your text to w1 (<dest8>, trust: trusted) over the mesh.`, then `Send it?` (or pass `--yes`),
   then `Sent <id8> to w1 (<dest8>, via direct).` W1's envoy answers (a model call on W1) with a reply carrying
   `in_reply_to`; W2's send opened a correlation under the message's id, so it delivers the answer as a reply in the
   message's thread: W2 prints `[mesh:reply] <W1's user> / <W1's session> replies: ...` and `.mesh messaging inbox` on W2 shows
   `reply . from <W1's user> / <W1's session> (<dest8>) . direct . HH:MM UTC . thread <id8>` over the indented text; `.mesh messaging inbox` on W1
   shows the answer it sent headed `you -> <W2's user> / <W2's session> (<dest8>)` and ending `answering <id8>`.
   Hooks: `mesh.message.sent` on W2 with
   `COYOTE_MESH_VIA=direct`; `mesh.message.received` on W1 with `COYOTE_MESH_ROUTED=envoy`.
10. Knock check. W2: `.mesh off`, `.mesh on --fresh` (a new destination under the same identity), then
    `.mesh people status <W1-destination>`.
    Expect: the request goes through without waiting for W1's next heartbeat. The rejoined W2 has a fresh transport
    that holds no route to W1, but `.mesh people list` still lists `w1` from the saved peer table, so W2 prints
    `No route to <dest8> yet; asking the network for one (up to 5 s); Ctrl-C cancels...` and `rnsd` answers from
    its path table within a second or two; `last seen` for `w1` does not move (a path answer is not a sighting).
    With W1 alone off, W2's own `rnsd` still answers the path request from its table (a path lives there for days),
    and the request fails later, at the link stage, after the 10 s link timeout (W1 was heard within the last two
    heartbeats, so the line says it may have left):
    `` No mesh link to that session came up within 10.0s. It may have left the mesh; a session that crashes or loses its network says nothing. Try again in a minute; `.mesh people list` shows when that session was last heard. A status request is answered live or not at all; nothing queues it for later. ``
    That failed link also marks `w1` `no route` in W2's `.mesh people list` until a link to it comes up or it announces.
    Only when nothing on the network holds a path for W1 (its `rnsd` gone too, or the path expired) would the
    request fail at the path request, and then within 5 s:
    `` `<user> / <session> (<dest8>) could not be reached: you asked the network for a route to it and got no answer within 5 s (a relay that restarted has no path to it until it announces again). It may be offline or on a network you cannot reach. A status request is answered live or not at all, so nothing was queued; try again in a minute. `.mesh people list` shows when it was last heard.` ``
    Expect W2 to see
    `"<W1's user> / <W1's session>" (<W1 dest8>) refused the request: it has not trusted this session (<new W2 destination>). Its user can run .mesh access trust session <new W2 destination> (or .mesh access unblock session <new W2 destination> if they blocked this session). (You do trust them.) A status request is answered live or not at all; nothing queues it for later.`
    and W1 to print
    `<W2's user> / <W2's session> ("w2") asks you to trust them` with the `trust: | who: | block:` line, and `.mesh access requests`
    lists it: W1 knows W2's user through the step 7 grant, but the new session is not trusted, which is the one
    case that is refused out loud and files a request to be trusted. Hook: `mesh.knock.received` with `COYOTE_MESH_VIA=direct`.
    W1: `.mesh access trust session <new W2 destination>` clears it.
11. Rotation check. W2: `.mesh off`, `.mesh config rotate-identity` (the dry run prints its block), `.mesh config rotate-identity --confirm rotate-<short>`,
    `.mesh on`.
    Expect on W1, once W2's announce lands (W1 hears it at once; W2 can contact W1 right away, through the same path
    request as in step 10): `.mesh people list` shows W2's trusted instance with the `key changed: announced under identity ...`
    marker and the `key changes` row of `.mesh config show` reads
    `1 session(s) announced under another user's key; see .mesh people list`.
    W1: `.mesh access trust session <W2's post-rotation destination>` clears the mark (`... key-change mark is cleared.`); read it
    from `.mesh people list` on W1 or the `destination:` row of `.mesh on` on W2.
12. Both: `.mesh off`.
    Expect: `` `Mesh is off for this session (it stays off for the rest of this run); `.mesh on` joins again.` `` Hook: `mesh.stopped`.

If a step does not match, the Expect line tells you which side to look at.
