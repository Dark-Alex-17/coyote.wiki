This page is about getting a [Coyote Mesh](Mesh) node onto a network. The mesh runs over Reticulum, a networking
stack that works over ordinary IP links as well as radios and serial lines. The usual way to run Reticulum is one daemon per machine
to own the network interfaces: `rnsd`, a small background program that lets several programs on one machine share
them. Coyote itself only dials that daemon.

A node joins exactly the interfaces listed under `mesh.interfaces`; nothing is auto-detected and there is no fallback
between types. The shipped default is a single `local rnsd at 127.0.0.1:37428` entry (on Linux and Android the
abstract socket `@rns/default`): the machine itself, where the local `rnsd` offers its shared instance. Every Coyote session on the
machine attaches to it. One command sets the daemon up:

```sh
curl -fsSL https://raw.githubusercontent.com/Dark-Alex-17/coyote/refs/heads/main/scripts/mesh-relay.sh | bash
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "iwr -useb https://raw.githubusercontent.com/Dark-Alex-17/coyote/refs/heads/main/scripts/mesh-relay.ps1 | iex"
```

or pass `--with-mesh` / `-WithMesh` to the installer, which runs the same script after installing Coyote.

Two more words come up in the choices below. A relay is a node that forwards traffic between others; Reticulum calls
it a transport node. A propagation node holds a message for a recipient who is offline until they fetch it, which is
what "store-and-forward" means; `lxmd` is the reference program for it.

**Which setup?** Coyote does not manage network interfaces itself. It talks to the mesh through a small daemon or
relay that does, and the only question is where that daemon runs:

1. **Default: rnsd on this machine.** Run `scripts/mesh-relay.sh` (Linux and macOS), `scripts/mesh-relay.ps1`
   (Windows) or the installer with `--with-mesh` / `-WithMesh` once per machine. It installs and starts `rnsd`, the
   Reticulum daemon, and every Coyote session keeps the shipped default `local rnsd at 127.0.0.1:37428` (the
   abstract socket `@rns/default` on Linux and Android) and attaches to its shared instance. This
   covers several sessions on one machine, the office LAN (rnsd finds the other machines' daemons by itself, through
   its AutoInterface) and VPN or internet links: a relay your team runs goes into rnsd's config, and
   `--relay host:port` writes that `[[Team Relay]]` stanza for you.
2. **A store-and-forward node for a team.** Run one `lxmd`, the propagation node from `deployment/propagation-node`,
   with your teammates' identities in its `allowed` file. A message to someone who is offline waits there until they
   fetch it. The node is a relay as well, so it is the natural `--relay` target for every machine's rnsd, but sessions
   on one machine never need it to reach each other.
3. **Running without rnsd.** Replace the `local` entry with a team relay (`private host:port`), or use `lan`,
   which joins the local network directly from Coyote: one session per machine, LAN only, no LoRa or I2P.

Sessions exchange nothing until they are mutually trusted, that is until each side has trusted the other
([Mesh Trust Model](Mesh-Trust-Model)); there is no interface-level switch and none is needed. Other transports
(RNode/LoRa, I2P, UDP, serial) are configured in rnsd and reached through the local rnsd.

## The ladder

Each rung reaches further than the one before it.

### 1. The host: Coyote is a client of your `rnsd`

The default. `local` makes Coyote a shared-instance client of the host's own `rnsd`, attached the way `rnstatus` and
the other Reticulum utilities are; the shipped `local rnsd at 127.0.0.1:37428` (on Linux and Android the abstract
socket, `local rnsd at @rns/default`) is that daemon. Every session on the host dials it, the daemon's AutoInterface
(Reticulum's automatic discovery of other machines on the same local network) reaches the other hosts on the LAN, and
the `reach` row of `.mesh config show` reads `via rnsd at 127.0.0.1:37428 - rnstatus shows what it reaches` (`@rns/default`
in place of the address on Linux and Android). Setup is in [Setting up rnsd](#setting-up-rnsd). The daemon keeps its
4242 listener on loopback for a `type: private` session on this host; sessions on this host do not need it. For other
hosts to use this one as their relay, set its `listen_ip` to an address they can reach and firewall the port (see
[Mesh Platform Support](Mesh-Platform-Support)).

### 2. The team: a relay or propagation node in rnsd's config

A relay your team runs, reachable over VPN or the internet, goes into rnsd's config as a `TCPClientInterface`:
`scripts/mesh-relay.sh --relay host:port` writes it as the `[[Team Relay]]` stanza. Every node joined to that relay
hears every other. The
[propagation node container](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md)
is one such relay, since it is a transport node too; see [Propagation nodes](#propagation-nodes).

"Private" means network reachability, not access control. The relay authenticates nobody: anyone who can reach port
4242 joins it and sees every announce, the periodic "I am here" broadcast by which nodes learn of each other (it
carries `display_name`, if set). The firewall or VPN in front of the port is the boundary; Coyote's trust list decides
who gets a status card or a message, and nothing else.

### 3. Global: `type: public`

`public` has the same wire shape as `private`, but the relay is a community transport node, so your announce is
visible to anyone who reaches it. `.mesh on` asks before joining:

```text
Your session will be WORLD-VISIBLE through public node.example.com:4242 (world-visible): anyone reaching that relay can see its announce and ask you to trust them. Join anyway?
```

`display_name` is withheld from every announce while a `public` entry is configured unless
`display_name_on_public: true`.

Coyote ships no list of community nodes. Addresses rot silently, and publishing them would promise an availability
this project does not control, so `public` needs a `host` and `port` you choose. The upstream starting points are the
Reticulum manual's
[Bootstrapping connectivity](https://markqvist.github.io/Reticulum/manual/gettingstartedfast.html#bootstrapping-connectivity)
and
[Connect to the distributed backbone](https://markqvist.github.io/Reticulum/manual/gettingstartedfast.html#connect-to-the-distributed-backbone)
sections, which name the community directories, and the [Reticulum README](https://github.com/markqvist/Reticulum)'s
community links. The historical public testnet entry point was decommissioned upstream, so check those pages rather
than older posts.

## Setting up rnsd

`scripts/mesh-relay.sh` (Linux and macOS) and `scripts/mesh-relay.ps1` (Windows) do the same four things:

1. Find or install `rnsd`, trying in this order: an `rnsd` that already works in the bin dir or on `PATH` is compared
   to the pinned version: equal, reused as is; older, upgraded through the tool that installed it
   (`uv tool install --force`, `pipx install --force`, or `pip install` in the script's own venv; an rnsd of unknown
   origin is kept with a warning and the upgrade command), unless `--keep-rnsd` / `-KeepRnsd` keeps it; newer, kept
   with one warning that it is newer than the version the script was tested with; else `uv tool install --python 3.12 "rns==1.5.2"`
   (the version Coyote is tested with); else `pipx install "rns==1.5.2"`; else a virtualenv under the Coyote config
   dir (`<config dir>/mesh/rns-venv`). The `rnsd` command in `/usr/local/bin` when it is writable, else
   `~/.local/bin`, is a symlink to the real one (a two-line shim for the venv; Windows: `rnsd.cmd` in
   `%LOCALAPPDATA%\coyote\bin`). `--version` sets the version to install or upgrade to. On Windows the script also
   writes `rnstatus.cmd` beside `rnsd.cmd`, which runs the `rnstatus` next to that rnsd with `PYTHONUTF8=1`: under the
   default cp1252 console `rnstatus` crashes on the arrow in its traffic column (`UnicodeEncodeError`). Run it in
   Windows Terminal; with its output redirected to a file or captured by PowerShell, `rnstatus` prints nothing at all,
   which is Reticulum's own behaviour, not the shim's. pip runs with `--progress-bar off`, and a tool's stderr is
   printed as plain lines, so a run over PowerShell remoting shows no `NativeCommandError`.
2. Write the Reticulum config only if it is absent, in the directory rnsd itself reads, in rnsd's order:
   `/etc/reticulum` when it holds a `config` (then the script prints the stanzas and skips the service, since that
   daemon belongs to the system), else `~/.config/reticulum` when it holds a `config`, else `~/.reticulum` (Windows:
   `%USERPROFILE%\.config\reticulum` when it holds a `config`, else `%USERPROFILE%\.reticulum`). The plan prints which
   one and why (`Config dir: rnsd reads ~/.config/reticulum because it already holds a config`), and the service
   definition passes that directory with `rnsd --config <dir>`, so the daemon and the script never disagree about the
   file. An existing config is never overwritten. When it is the one the script wrote (its first line is the script's
   header, and it keeps the `127.0.0.1:4242` listener and `enable_transport`), a re-run says
   `<config> is the one this script wrote (already there); not touched` and moves on. Any other config gets
   `already exists, not touched. Make sure it carries these settings and stanzas:` followed by the `[reticulum]`,
   `[logging]` and `[interfaces]` sections below (not the four header comment lines), and leaves the merge to you;
   when that config dials public Reticulum nodes it adds
   `Note: this config also dials <N> public Reticulum nodes; your announces reach them (see mesh.display_name_on_public).`
   When that config has no listener on `127.0.0.1:4242` or leaves `enable_transport` off, an rnsd reading it could
   not serve Coyote, so the script stops there with exit `2`, before any service step, naming what it found missing:
   `Your Reticulum config at <config> has no [[Coyote Sessions]] stanza on 127.0.0.1:4242 and enable_transport is off, so this rnsd would not serve Coyote. Add the settings above (or move the file aside and run this script again), then run it again.`
   Otherwise, when it enables an AutoInterface the firewall sentence below follows. The written file is (the Windows
   script puts `written by scripts/mesh-relay.ps1` in the first line):

   ```text
   # Reticulum configuration written by scripts/mesh-relay.sh for Coyote mesh.
   # This daemon owns the interfaces; every Coyote session on this host attaches to its
   # shared instance (mesh.interfaces: [{type: local}], the shipped default).
   # Interface options: https://markqvist.github.io/Reticulum/manual/interfaces.html

   [reticulum]

   # Relay announces and paths between the Coyote sessions attached to it. A transport
   # node also forwards traffic for any other Reticulum peer it hears on its interfaces.
   enable_transport = True

   # Coyote sessions announce hourly (3600 s plus a minute of slack, so the relay never counts
   # a heartbeat as early): a transport node rate-limits announces per destination, Reticulum's
   # defaults being announce_rate_target = 3600 s with an announce_rate_grace of 5 (RNS
   # Interfaces/Interface.py, DEFAULT_AR_TARGET and DEFAULT_AR_GRACE), and past that grace it
   # blocks a destination's rebroadcasts until an hour after its last accepted announce. Do not
   # lower announce_rate_target here, nor default_ar_target in the [reticulum] section: team
   # relays and community nodes keep the default.

   # Every Coyote session on this host attaches to this daemon as a shared-instance client
   # (the shipped mesh.interfaces default, type: local), as do rnstatus, rnpath, Sideband and
   # NomadNet. The three keys below are Reticulum's own defaults, written out so the contract
   # is visible. On Linux and Android the shared instance is the abstract AF_UNIX socket
   # rns/<instance_name>: instance_name is the key that matters there, and shared_instance_port
   # is inert unless shared_instance_type = tcp. On macOS, BSD and Windows the shared instance
   # is TCP 127.0.0.1:<shared_instance_port>. Any other local account on this host can attach
   # to this daemon too, over the shared instance and 127.0.0.1:4242; that is inherent to
   # Reticulum's shared-instance model.
   share_instance = Yes
   shared_instance_port = 37428
   instance_name = default

   [logging]

   # rnsd applies its -v flags only when this section exists (Reticulum.py:459-467).
   # 4 = LOG_INFO, the value RNS's own default config ships.
   loglevel = 4

   [interfaces]

     # Link-local discovery of other hosts on the same LAN.
     [[Coyote Local]]
       type = AutoInterface
       enabled = Yes

     # The TCP hop for a session configured with type: private at 127.0.0.1:4242. It listens on
     # loopback only: for other hosts to dial this one as their relay, set listen_ip to an
     # address they can reach and firewall the port. Sessions on this host attach over the
     # shared instance instead.
     [[Coyote Sessions]]
       type = TCPServerInterface
       enabled = Yes
       listen_ip = 127.0.0.1
       listen_port = 4242

       # Reticulum holds announces from unknown peers by default, which would delay a
       # brand-new Coyote identity's first announce. Off here, as on the repo's test relay.
       ingress_control = No
   ```

   With `--relay HOST:PORT` this stanza is appended:

   ```text

     # Your team's relay (a propagation node or another rnsd reachable over the network).
     [[Team Relay]]
       type = TCPClientInterface
       enabled = Yes
       target_host = HOST
       target_port = PORT
   ```

   `--relay` on a later run edits only a config whose first line is the script's own header: it replaces the
   `[[Team Relay]]` stanza there (or adds it), restarts the service and prints
   `Added [[Team Relay]] -> HOST:PORT to <config> and restarted coyote-rnsd.` (`com.coyote.rnsd` on macOS, restarted
   with `launchctl kickstart -k`; on Windows the task is stopped, the rnsd process tree it leaves is ended, and the
   task is started). With `--no-service` it says how to
   restart instead. Any other config is left alone: the stanza is printed and the run ends with
   `Next: add the [[Team Relay]] stanza above to <config>, then systemctl --user restart coyote-rnsd`
   (`launchctl kickstart -k gui/<uid>/com.coyote.rnsd` on macOS,
   the Windows restart below on Windows).

   On Windows, restarting rnsd means ending its whole process tree. `Stop-ScheduledTask 'Coyote rnsd'` ends only the
   task's `cmd.exe`; the `rnsd.exe` and `python.exe` it started keep running with the config they read, so a task
   started after it cannot open the port and the old rnsd stays dialed to the old relay. The script's own restart ends
   every process whose command line carries the task's `--config "<config dir>"` (with `taskkill /T /F`) between
   stopping and starting the task, and every restart it prints is the same one line, with your config dir filled in:
   `Stop-ScheduledTask -TaskName 'Coyote rnsd'; Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -and $_.CommandLine.Contains('--config "<config dir>"') -and $_.ProcessId -ne $PID } | ForEach-Object { taskkill.exe /PID $_.ProcessId /T /F }; Start-ScheduledTask -TaskName 'Coyote rnsd'`.
   The line spares the shell running it (`$PID`), so it also works as `pwsh -Command "<line>"` over SSH. The task
   started after it is then the only rnsd, and reads the config as it is now. A run that finds the task not running
   but its rnsd still up (stopped with `Stop-ScheduledTask` alone) ends that rnsd before starting the task and says
   `Ended an rnsd left running on <config dir> by a stopped 'Coyote rnsd'`.

3. Register a user service so the daemon outlives the shell: a systemd user unit `coyote-rnsd`
   (`$XDG_CONFIG_HOME/systemd/user/coyote-rnsd.service`, so `~/.config/systemd/user/coyote-rnsd.service` by default;
   `Restart=on-failure`, enabled with
   `systemctl --user enable --now coyote-rnsd`; logs with `journalctl --user -u coyote-rnsd`; the script hints
   `'loginctl enable-linger <user>' keeps it running when you are logged out`), a launchd agent `com.coyote.rnsd`
   (`~/Library/LaunchAgents/com.coyote.rnsd.plist`, log `~/Library/Logs/coyote-rnsd.log`), or a Windows Scheduled
   Task `Coyote rnsd` that runs `rnsd` hidden at logon (log `%LOCALAPPDATA%\coyote\logs\rnsd.log`). A service whose
   definition changed is restarted by the script (`systemctl --user daemon-reload && systemctl --user restart
   coyote-rnsd`; on macOS `launchctl bootout gui/<uid>/com.coyote.rnsd`, then a wait of up to 5 s for launchd to
   unload it, then `launchctl bootstrap gui/<uid> <plist>`, with your numeric uid filled in, because launchd cannot
   reload a loaded agent in place). On Windows the task is re-registered in place and a running instance is not
   restarted; the Windows restart above (stop the task, end its process tree, start it) is printed for you to run.
   An unchanged definition restarts nothing.
4. Wait for the daemon: `rnsd is listening on 127.0.0.1:4242`, or exit 3 after 30 s, after printing which config the
   service passes (`The service starts rnsd with --config <dir>, so it read <dir>/config`) and the last 10 lines of
   the service log.

On Linux without a user session bus (`systemctl --user` cannot connect: an `ssh` session with no lingering user
instance, a container, WSL without systemd) the unit is written, the enable command is printed
(`systemctl --user daemon-reload && systemctl --user enable --now coyote-rnsd`), nothing is started, the wait is
skipped and the exit is still `0`.

The script refuses to run as root or Administrator. On Linux and macOS:
`running as root is a usage error: rnsd, its config and its service belong to your user. Re-run without sudo, or pass --allow-root.`
On Windows:
`running as Administrator is a usage error: rnsd, its config and its task belong to your user. Re-run from a normal PowerShell, or pass -AllowRoot.`
Over SSH every session to an account in the Administrators group is elevated, so the script always refuses there:
over SSH, pass `-AllowRoot`. The task, config and venv still belong to the account you logged in as.

It ends with `Diagnostics: 'rnstatus' attaches to the shared instance and lists its interfaces` (on Windows
`Diagnostics: '<bin dir>\rnstatus.cmd' attaches to the shared instance and lists its interfaces; run it in Windows Terminal`) and
`` Next: start coyote and run `.mesh on` ``; `rnstatus` is the first thing to run when a session cannot reach the
daemon. It lists the daemon's interfaces, not Coyote sessions; the block to look at is the LAN one:

```text
 AutoInterface[Coyote Local]
    Status    : Up
    Peers     : 1 reachable
```

`Peers` counts the other machines' daemons on the same network, so it reads `1 reachable` once a second machine's
rnsd is up. That machine's Coyote session itself shows up in `.mesh people list`, after its announce.

Before that, when it wrote the config (or would have, on a dry run) or found an existing one with an
AutoInterface enabled, it prints the firewall sentence:

```text
Firewall: AutoInterface listens for LAN peers, and with enable_transport this rnsd forwards traffic for any Reticulum peer on the LAN (and on to the Team Relay when one is configured).
```

The ports behind that sentence: AutoInterface discovers on UDP `29716` and carries traffic on UDP `42671`, both over
IPv6 link-local multicast, the same two ports Coyote's own `lan` type uses. A Team Relay is an outbound TCP connection
from this machine and needs no inbound rule. macOS and Windows append a prompt warning; see
[Mesh Platform Support](Mesh-Platform-Support#running-rnsd-per-platform).

| `mesh-relay.sh`        | `mesh-relay.ps1`     | Effect                                                                   |
|------------------------|----------------------|--------------------------------------------------------------------------|
| `--relay <host:port>`  | `-Relay <host:port>` | Also dial your team's relay (TCPClientInterface)                         |
| `--version <X>`        | `-Version <X>`       | rns version to install (default: 1.5.2)                                  |
| `--bin-dir <dir>`      | `-BinDir <path>`     | Where the rnsd command goes (default: /usr/local/bin or ~/.local/bin); Windows `%LOCALAPPDATA%\coyote\bin` |
| `--no-service`         | `-NoService`         | Skip the user service (Windows: skip the Scheduled Task); nothing starts the daemon and the 30 s wait is skipped; start `rnsd` yourself before `.mesh on` |
| `--keep-rnsd`          | `-KeepRnsd`          | Keep an older rnsd that is already installed instead of upgrading it to the pinned version |
| `--dry-run`            | `-DryRun`            | Print the plan and write nothing                                         |
| `--allow-root`         | `-AllowRoot`         | Permit running as root (Windows: as Administrator)                       |
| `-h, --help`           | `-Help`              | Show help                                                                |

Exit codes: `0` done or nothing to do; `1` usage; `2` unsupported OS or no way to install rnsd, or an existing config
without the `127.0.0.1:4242` listener or with `enable_transport` off (nothing is installed as a service then); `3`
service installed but it did not come up: `127.0.0.1:4242` stayed closed for 30 s, launchd kept the old agent loaded
for 5 s, or the new service failed to start after the old one was stopped. The installer with `--with-mesh` / `-WithMesh` exits `3` when
the mesh setup failed; Coyote itself is still installed. On a
TTY without the flag, when no `rnsd` is in its bin dir yet and it is not running as root, the installer asks
`Set up the local Reticulum daemon for Coyote mesh now? [y/N]`; the PowerShell installer asks the same question as a
Yes/No choice, without the `[y/N]` suffix, and not at all when `CI` is set.

## When the LAN is silent

Both hosts run rnsd and Coyote, yet neither hears the other: `rnstatus` on each shows the LAN block up with nobody
on it,

```text
 AutoInterface[Coyote Local]
    Status    : Up
    Peers     : 0 reachable
```

and `.mesh people list` lists nobody on both. Coyote reads the same count `rnstatus`
prints: from its own `lan` interface, and over the local rnsd's stats listener for the AutoInterfaces of a `local`
rnsd (it finds rnsd's config where rnsd does: `/etc/reticulum`, then `~/.config/reticulum`, then `~/.reticulum`, and
uses its `rpc_key` or the key rnsd derives from its transport identity). `.mesh status` shows it as
`LAN: N hosts reachable`. Coyote never raises this on its own: a session doing its own work alone sees nothing. Only
when you ask for something that comes back empty, `.mesh people list` with nobody in it or a name that resolves to
nobody, does the answer carry, in place of the empty list or on its own line after the refusal,
`No one heard yet. If another host on your network should be here, many Wi-Fi routers block the multicast Coyote uses to find them; a TCP relay works instead`
and a link here. It is left out when the session already reaches the mesh another way: when it knows peers, that is
any row in its peer table heard within the last three hourly announces (about three hours), the rows kept from an
earlier run included; or when it sits on a relay, that is a `private` or `public` interface of its own is connected,
or the local rnsd reports a `TCPClientInterface` online (the `--relay` stanza below). A relay that is configured but
not connected does not count. It is also left out of a session with no LAN to be silent: one with neither a `lan`
interface nor a `local` rnsd running an AutoInterface, on relays alone. A session with an empty peer table on a
LAN-only rnsd, with no relay up, still gets the sentence when it asks.

The cause is usually the network, not Reticulum: AutoInterface finds peers with IPv6 link-local multicast (UDP
`29716` for discovery, `42671` for traffic), and many Wi-Fi access points filter multicast between wireless clients.
Unicast between the two hosts still crosses, and so does a `ping6` to `ff02::1`; that proves nothing about the UDP
multicast AutoInterface needs.

The 60-second check, on each host while both daemons run (`<if>` is the Wi-Fi interface: `en0` on a Mac, `wlan0` or
`wlp...` on Linux):

```sh
sudo tcpdump -ni <if> udp port 29716
```

Each rnsd sends a discovery packet from its own `fe80::` address to an `ff12:` group every few seconds. If each host
only ever shows its own packets, the network drops the other's and AutoInterface cannot pair on it.

The fix is a TCP hop between the daemons. On one host, here at `192.168.0.84`, add a listener on its LAN address to
the `[interfaces]` section of its Reticulum config, allow TCP `4244` in through its firewall, and restart its rnsd
(`systemctl --user restart coyote-rnsd`, or `launchctl kickstart -k gui/<uid>/com.coyote.rnsd` on macOS):

```text
  [[LAN Relay]]
    type = TCPServerInterface
    enabled = Yes
    listen_ip = 192.168.0.84
    listen_port = 4244
```

On every other host run the setup script with that address (Windows: `scripts\mesh-relay.ps1 -Relay 192.168.0.84:4244`):

```sh
bash scripts/mesh-relay.sh --relay 192.168.0.84:4244
```

On a config the script wrote, it adds this stanza and restarts rnsd; on any other config it prints the stanza and
where to paste it:

```text
  # Your team's relay (a propagation node or another rnsd reachable over the network).
  [[Team Relay]]
    type = TCPClientInterface
    enabled = Yes
    target_host = 192.168.0.84
    target_port = 4244
```

`rnstatus` then lists `TCPInterface[Team Relay/192.168.0.84:4244]` as `Up`. Coyote's own config does not change: the
sessions stay `type: local`, and re-announce to their rnsd when it comes back from the restart.

If that relay is also a propagation node, list its hash under
[`mesh.propagation_nodes`](Mesh-Configuration#propagation_nodes); the script's last line says so. A session on a
fresh cache then files the node from a path request at join, instead of waiting up to an hour for the node's next
hourly announce before it can hold mail or sync (see [Propagation nodes](#propagation-nodes)).

## Two laptops on one network

Two people, two laptops on the same Wi-Fi, and the two sessions should see each other and exchange a first message.
Call the laptops A and B; every step runs on both unless it names one.

1. Install Coyote and run the `rnsd` one-liner from [Setting up rnsd](#setting-up-rnsd); accept the firewall prompt
   it triggers (the ports are on [Mesh Platform Support](Mesh-Platform-Support#running-rnsd-per-platform)). A guest
   Wi-Fi that isolates its clients keeps the two daemons from hearing each other; use the same ordinary network.
2. In `config.yaml`, keep `function_calling_support: true` (the top-level key under `# ---- Function Calling ----`)
   and set the `mesh:` block to:

   ```yaml
   mesh:
     enabled: true
     interfaces:
       - type: local
   ```

   The `interfaces:` entry is the shipped default, spelled out so it is visible; every other `mesh` key keeps its
   default. This walkthrough is stage 1 of the mesh test plan; re-run it after changing `mesh.interfaces`. Both
   sessions attach to their host's rnsd over its shared instance, so no `private` entry pointing at the daemon's 4242
   listener is needed. Start `coyote --session a` on A (`--session b` on B). With `enabled: true` the REPL joins by
   itself and prints one line:

   ```text
   Joined the mesh as you / <session> (<dest8>); .mesh help shows the commands and what they mean.
   ```

   `.mesh config show` lists your whole user hash, session hash and session id and the interfaces that came up
   (`local rnsd at 127.0.0.1:37428  connected`; on Linux and Android `local rnsd at @rns/default`, the abstract socket,
   in place of the address). Started without `--session`, it prints `Mesh needs a session: ...` instead; `.session a` then joins by
   itself with the same notice and block. `.mesh off` keeps the mesh off for the rest of the run (`.mesh on` joins
   again), and `.exit session` leaves the mesh, which the next `.session` joins again. A `WARNING:` line after the
   block means an interface did not come up; see
   [Joining with some interfaces down](#joining-with-some-interfaces-down).
3. Seeing each other: `.mesh people list`. The laptop that joined second is listed on the first at once; the first is listed
   on the second only after its next announce, up to an hour later, and nothing hurries it (see
   [Relay gotchas](#relay-gotchas)). Brand-new sessions appear within an hour; known sessions are reachable at once. Until
   then the answer is
   `No users or sessions heard yet. Sessions appear here as their announces arrive.`; after, a table with one row per
   session under the columns `user`, `session`, `trust`, `hops`, `last seen`, `state` and `hashes`; a peer just heard
   reads `<id8>`, `<dest8>`, `untrusted`, `1`, `12s ago`, an empty `state` cell and `<id8> / <dest8>` (`<dest8>` is
   the first 8 characters of the session hash, `<id8>` of the user hash; `.mesh people name <id8> "name"` gives the
   user a name). Wait until both tables show the other.
4. Trusting: the person at A reads A's whole session hash, the `session hash` row of `.mesh config show`, to the
   person at B, over a call or the chat you already use, and B compares it character for
   character. Once A is listed in B's `.mesh people list`, the 8 characters that table shows are enough to read aloud and
   to type: `.mesh access trust session <A-dest8>`; the full hash is the out-of-band check and always works, also
   before A is listed. On B: `.mesh access trust session <A-session-hash>`. It previews
   `This trusts <who>: that session can message you, ask your envoy and fetch the files you share.`, asks
   `Trust <who>?` and prints
   `Trusted <who> - added. <user> is now known - their other sessions may ask to be trusted - but only this session is trusted.`
   (`<who>` is the session as `<user> / <session>`).
   Then the mirror on A with B's session hash.
   Once each side has trusted the other, `.mesh people list` on both shows the other with trust `trusted`, and
   `.mesh people status <dest8>` shows the other's status card with its session name.
5. First exchange, on A: `.mesh messaging send <B-dest8> "hello from A"`. It previews `This sends your text to ...`,
   asks `Send it?` and prints `Sent <id8> to <B's user> / <B's session> (<dest8>, via direct).` On B, between prompts:
   `[mesh:message] <A's user> / <A's session> said: hello from A; envoy replied: ...` once B's envoy has answered (a model
   call on B), and `.mesh messaging inbox` on B lists the message as `message . from ... . direct . HH:MM UTC . thread <id8>`
   over `  hello from A`, and the answer under it headed `you -> <A's user> / <A's session> (<dest8>)` and ending
   `answering <id8>`. The answer reaches A as a
   `[mesh:reply] ... replies: ...` line in the message's thread, as step 6 of
   [Two sessions on one host](#two-sessions-on-one-host) describes.
   Every other verb is on [Mesh Commands](Mesh-Commands).
6. When it does not work:
   - No peers after an hour: `rnstatus` on both; the `AutoInterface[Coyote Local]` block quoted in
     [Setting up rnsd](#setting-up-rnsd) must read `1 reachable`, else the daemons do not hear each other: the network
     or the firewall ports above; [When the LAN is silent](#when-the-lan-is-silent) tells which and how to get around it.
   - `.mesh on` fails with `Local rnsd at 127.0.0.1:37428 (type: local) is not reachable` (`@rns/default` on Linux
     and Android): rnsd is not running; the service commands in [Setting up rnsd](#setting-up-rnsd) start it.
   - Peers listed but `.mesh access trust` refused: the user or the session is blocked; see
     [Mesh Trust Model](Mesh-Trust-Model#revoke-block-unblock-forget).

## Moving between networks

A host that moves to another network, a laptop going from the home LAN to a phone hotspot for example, is unreachable
by every session that knew it until it announces again, and it announces on its own only about once an hour. Coyote
watches for that: every 10 seconds it reads the host's interface addresses (loopback and link-local left out) and,
with a `local` rnsd, rnsd's TCP client interfaces from the same stats call the LAN count uses. A `private` interface
to this host's own rnsd (`127.0.0.1:4242`, or one of the host's own addresses) reads the same rnsd, so a session on
`type: private` greets exactly as one on `type: local` does; a `private` interface to another host greets through its
own reconnects instead. When the addresses change, or one of rnsd's upstream TCP connections comes back online after
being down, that is a transition: Coyote reads again every 5 seconds until 30 seconds pass with nothing new (60 seconds
at most), so one network switch that changes the addresses and then drops and brings back Team Relay, the propagation
node and the public hub one after another, seconds apart, is one transition, then announces once and prints
`[mesh:relay] This host's network changed; announced so other sessions can find this one again` or
`[mesh:relay] <interface> reconnected upstream; announced so other sessions can find this one again`. The reconnect
greetings share one limit of four an hour, the same number a relay reconnect is held to, counted per transition and not
per interface. A change of the host's addresses is not counted against it: moves have a limit of their own, eight an
hour, so relay flaps never use up the greeting a roam needs, and a relay link that comes back within 60 seconds of a
move is greeted as part of the move. Neither moves the heartbeat. After a network change, the next poll that finds rnsd's upstream online
announces once more when that comes after the transition settled, since that connection may still have been down when
the change was greeted; inside the transition it joins the one greeting.

A move also leaves stale routes behind. Reticulum keeps one route per destination and replaces it only for one with no
more hops, so after a move rnsd still holds the one-hop route it learned over the interface that is now down, and the
live longer route over the one that is up never displaces it on its own. Coyote treats a route as stale when the
interface it was learned over is down, has come back since the route was last heard (rnsd's row or this session's own
copy, whichever is later, when rnsd is the session's only way in), or cannot be told. When a link over
a stale route fails, Coyote drops the route (in rnsd's table as well as its own), asks the network for a new one once,
and tries the link once more before it reports anything; a command you typed says
`The route to <user> / <session> looked stale; asking the network for a new one...` while it does. After a network
change, or one of rnsd's upstreams coming back, every route over that interface counts as stale before its next
request, so that request asks the network first instead of waiting out a dead link. When an upstream comes back, the
trusted sessions and the propagation nodes it reached in fewer hops when it went down, and that are now reached the
long way round over another interface, are asked for once more, so a laptop back on its LAN stops routing through the
public hub without waiting for their hourly announces. A route over an interface that is up with no more hops than that
is left alone, and so is every route when nothing is known of what the upstream reached, as at session start: a hub
that flaps never takes away a shorter route over the LAN. The ask
goes out at the read that first sees the upstream back, within about 15 seconds of it, with no link having to fail
first, and each destination is asked once per transition however many interfaces come back in it. A LAN that goes
from reaching nobody to reaching someone (rnsd's AutoInterface, or Coyote's own `lan`) asks the same way. A route
over an interface that is up always wins over one over an interface that is down, whatever their hops. `rnpath -d` is
no longer needed after a move. A link that does not come up over a route on an interface that is up, and not just
asked for, gets the same drop, one ask and one more try; background requests do that at most once a minute per
session (a retry inside the minute only tries the link once more), while a command you type always does. A link that
came up but could not carry the request is reported as it is. A first contact, a link right after a path request was sent, gets the same one extra try
without the drop, since a link to a far session (several hops, a public gateway) can take longer than the link timeout
the first time.

## Joining with some interfaces down

`.mesh on` joins every configured interface on its own. With at least one up, the node is on: the summary is printed
with the connected interfaces on its `interfaces:` row, then one `WARNING:` line per interface that did not come up,
on stderr, in one of eight shapes:

```text
WARNING: <label> is unreachable (<reason>); sessions on this machine cannot reach each other until a local Reticulum daemon (rnsd) is listening there.
WARNING: lan is unreachable (<reason>); sessions on this link-local segment are out of reach.
WARNING: <label> is unreachable (<reason>); sessions behind that relay are out of reach.
WARNING: <label> is unreachable (<reason>); sessions on this machine cannot reach each other until that is fixed (start rnsd or fix mesh.interfaces) and the mesh is restarted with `.mesh off`, then `.mesh on`.
WARNING: <label> is not reachable yet: <reason>; start the local rnsd (`rnsd`), and `.mesh config show` shows when it connects
WARNING: <label> is not reachable yet: <reason>; the transport keeps redialing it, and `.mesh config show` shows when it connects
WARNING: <label> has not finished connecting; mesh traffic through it waits until it does
WARNING: <label> lost its connection: <reason>; the transport is redialing it, and `.mesh config show` shows when it reconnects
```

The first is a loopback relay, the second `lan`, the third any other relay, the fourth a `local` rnsd the node could
not attach to (the attach failed or its client stopped reporting; nothing retries it, so once that is fixed,
`.mesh off`, then `.mesh on`, attaches it), the fifth a `local`
rnsd whose client's last dial found no rnsd there (`nothing is listening at <endpoint>` or
`no rnsd socket at <endpoint>`), the sixth a `local` rnsd whose client's last dial failed another way
(`rnsd did not answer` or an I/O error; the client redials every 2 s), the seventh a `local` rnsd whose client has
neither connected nor failed a dial yet; `.mesh on` prints those seven, and the eighth only when rnsd drops between
the start and the warnings. The eighth is a `local` rnsd whose connection ended after the node attached, the state a
lost rnsd leaves on the `.mesh config show` row (`lost, retrying: <reason>`); `<label>` is
`local rnsd at 127.0.0.1:37428`, `lan` or `<type> <host>:<port>`; `<reason>` is the TCP client's last error as the
transport words it (it names the endpoint), the client's last dial failure for a `local` rnsd
(`nothing is listening at <endpoint>`, `no rnsd socket at <endpoint>`, `rnsd did not answer` or the I/O error the
dial met, such as `connection reset`), why the attach failed for a `local` rnsd the node could not attach to, or
`connection timed out` when the connect never finished. Autostart with `mesh.enabled: true` prints the same lines.

With none up, `.mesh on` fails with the first interface's failure text:

```text
Mesh relay <endpoint> (type: <kind>) is unreachable: <reason>. This session cannot join the mesh until that relay is reachable; fix mesh.interfaces or the relay.
```

or, for a `local` rnsd:

```text
Local rnsd at <endpoint> (type: local) is not reachable: <reason>. This session cannot join the mesh until rnsd's shared instance answers there; start rnsd or fix mesh.interfaces.
```

and, when every configured interface is a loopback relay, this hint is appended to it (never to the `local` refusal, which already names its one fix):

```text
 Nothing is listening on <endpoint>. The default configuration expects a local Reticulum daemon (rnsd) there. Run scripts/mesh-relay.sh, or use type: lan to join the LAN without one; see Mesh-Deployment.
```

A `lan` entry that cannot bind fails with:

```text
Failed to bind the mesh lan interface: <err>. Another process may hold the discovery port; remove the lan entry from mesh.interfaces or stop that process. Two Coyote sessions on one host need a local relay; see Mesh-Deployment.
```

A relay that failed keeps retrying every 5 s for as long as the node is on. When it connects, the idle line
`[mesh] <label> connected` is printed and the destination is announced over it once. `mesh.started` fired with the
interfaces that were connected at the time, so nothing refires for it (`COYOTE_MESH_INTERFACES` on that event names
those). The `lan` bind failure is not retried.

`.mesh config show` while the node is on lists one row per configured interface in the node block, in place of the config
block's `interfaces[i]` rows: `interfaces[i]  <label>  connected`, `unreachable, retrying: <reason>` (a TCP relay),
`unreachable: <reason>` (a `lan` bind failure, or a `local` rnsd the node could not attach to; neither is retried,
and the `local` one attaches after `.mesh off`, then `.mesh on`),
`connecting` (the `local` rnsd's client has not connected and no dial
has failed yet), `connecting, retrying: <reason>` (the `local` rnsd's client's last dial failed and it redials every
2 s; `<reason>` is `nothing is listening at <endpoint>`, `no rnsd socket at <endpoint>` or `rnsd did not answer`, or
the I/O error the dial met) or
`lost, retrying: <reason>` (the `local` rnsd's connection ended after the node attached; the transport redials it;
`<reason>` is `rnsd closed the socket`, `the connection was reset`, `the connection timed out`, the I/O error, or
`the connection ended` when the client names no cause).

## Running without rnsd

Without a daemon, replace the `local` entry with a team relay (`private host:port`; everything under
[The ladder](#the-ladder) about reachability applies), or join the LAN directly with `lan`.

`lan` is the Reticulum AutoInterface: IPv6 link-local multicast. It reaches the link-local segment your machine is on
and nothing else; `.mesh config show` reports `reach: this link-local segment only`. It does not cross `sbx` sandboxes,
WireGuard, Tailscale or OpenVPN, and there is no LoRa or I2P on it.

Only one process per host can bind it. A second Coyote on the same host fails with an address-in-use error on the
AutoInterface data port `:42671` (discovery is on `29716`), and a config listing `lan` twice is refused at load with
`mesh.interfaces lists lan more than once; only one lan interface can be bound per process`. With a daemon, a second
session on the same host dials the local rnsd instead.

## Two sessions on one host

Two REPLs on one host both attach to the local rnsd's shared instance. With the same config dir, `.session a` in one
and `.session b` in the other share the identity and the cache (each session merges `peers.json` when it saves, so a
session heard by one is never erased by another's save, and each session's record of who served it is kept for the sessions both have heard) and get their
own instance ids and destinations; nothing needs splitting to run. `mesh/trust.yaml` is shared
live: a trust, revoke or block made in one REPL is seen by the other before its next decision, and two REPLs never
overwrite each other's records; the write is serialised through `mesh/trust.yaml.lock`. To exercise trust from both
sides, two identities are needed, and then both directories are split, so that each identity keeps its own trust,
knock cache and propagation store:

```sh
mkdir -p ~/mesh-a ~/mesh-a-cache ~/mesh-b ~/mesh-b-cache
COYOTE_CONFIG_DIR=$HOME/mesh-a COYOTE_CACHE_DIR=$HOME/mesh-a-cache coyote
COYOTE_CONFIG_DIR=$HOME/mesh-b COYOTE_CACHE_DIR=$HOME/mesh-b-cache coyote
```

Each config dir holds your API keys and, once the node has joined, its identity key; each `config.yaml` carries your
real `clients:` block and keeps the default `mesh.interfaces`. The `.mesh` commands need no model at all; only the
digest and the envoy make model calls, so any `clients:` block that loads is enough.

In each: `.session <name>`, then `.mesh on`. Then:

1. `.mesh people list` in B lists A once A's announce lands (and vice versa). The side that joined second is listed at once;
   the side that joined first is listed only after its next heartbeat announce, up to an hour later (see
   [Relay gotchas](#relay-gotchas) below). Wait until both tables show the other before going on.
2. `.mesh people status <A-session-hash>` in B is refused locally until B trusts A:
   `... Status is only requested from sessions you trust.`
3. `.mesh access trust session <A-session-hash>` in B. Now B's request reaches A, and A drops it without a word: A has
   never trusted B or any session of B's, so B is a stranger, and a stranger's request is neither answered nor recorded. B waits
   out the 30 s request timeout and prints
   `no answer from "<A user> / <A session>" (<A dest8>): most likely it has not trusted this session (<B destination>). Its user can run .mesh access trust session <B destination> (or .mesh access unblock session <B destination> if they blocked this session). A status request is answered live or not at all; nothing queues it for later.`
   A prints nothing and its `.mesh access requests` stays empty. The silence is deliberate: a stranger gets no answer at all,
   while a refusal out loud (`"<user> / <session>" (<dest8>) refused the request: it has not trusted this session (<hash>). ...`,
   naming the command the refusing side's owner runs) is what a peer gets when its user is already known
   but the requesting session is not trusted (see
   [Requests to be trusted](Mesh-Trust-Model#requests-to-be-trusted)).
4. `.mesh access trust session <B-session-hash>` in A.
5. `.mesh people status <A-session-hash>` in B renders A's card.
6. `.mesh messaging send <A-session-hash> "text"` in B previews `This sends your text to ...` and asks `Send it?` (or pass
   `--yes`); after `Sent <id8> to <A's user> / <A's session> (<dest8>, via direct).` the answer comes back: A's envoy answers (a model call on
   A) with a reply that carries `in_reply_to`. B's send opened a correlation under the message's id, so B delivers the
   answer as a reply in the message's thread: the idle line is `[mesh:reply] <A's name> replies: ...` and
   `.mesh messaging inbox` on B shows `reply . from <A's name> (<dest8>) . direct . HH:MM UTC . thread <id8>` over the
   indented text, `<id8>` being the id the `Sent` line named. The reply closes the correlation, so `.mesh messaging sent`
   on B no longer lists the message and the model has nothing to collect.

## Relay gotchas

- The relay does not replay cached announces to a late joiner, so a node lists a peer in `.mesh people list` only once it
  hears that peer announce. Coyote announces at join and then hourly (plus a minute of slack, so the relay never
  counts a heartbeat as early): the node that joined last lists the earlier one only after the earlier one's next
  announce (at most an hour; `last seen` refreshes when it lands), while the earlier joiner lists the late one at
  once. First contact does not wait for that: a verb typed with a full destination hash the node has not heard
  (`.mesh access trust`, `info`, `knock`, `status`, `message`, `fetch`) asks the network for that destination's announce
  once and waits up to 5 s, so either side may join first. If nothing answers, the verb says so; check the hash, or
  wait for the peer's announce in `.mesh people list`. A verb typed with the node's own session hash asks nothing and
  is refused at once: a session cannot message or ask itself.
- When the relay restarts (an rnsd upgrade, a host reboot) it forgets every path it held through the closed
  sockets, and it answers path requests only from its own table, so a node it lost is unreachable until that node
  announces again. Each Coyote session's client reconnects on its own, and the node announces again as soon as the
  client is back, even when the node announced less than five minutes earlier, printing
  `[mesh] <label> reconnected; announced` (for example
  `[mesh] private relay.example.com:4242 reconnected; announced`), so peers reach each other again within seconds and no
  `.mesh off`/`.mesh on` is needed. A relay that flaps, with more than four reconnects within an hour, stops drawing
  announces (its own rate limit would block them anyway): the node prints
  `[mesh] <label> reconnected again (more than 4 times this hour), so this session waits for its next heartbeat, within about an hour, to announce; .mesh off then .mesh on announces now`
  instead, and the next heartbeat carries the announce. An announce that fails prints
  `[mesh] <label> reconnected, but announcing over it failed; the next heartbeat will announce this session (details in the log).`
  with the cause in the log, and a node with `mesh.announce` off prints
  ``[mesh] <label> reconnected; this session does not announce, so nothing was sent over it. To announce, set `mesh.announce` to true in the config and restart Coyote.``
  No idle line is printed for a `local` rnsd: the transport redials its shared
  instance and announces again on its own, and the `.mesh config show` row goes from `lost, retrying: <reason>` back to
  `connected`.
- A peer already in the table is another matter. The transport is built afresh on every `.mesh on`, so `.mesh off`
  followed by `.mesh on` forgets every route, but not the peer table: a request to a trusted peer the transport has
  no route to asks the network for a path and waits up to 5 s for the answer, which the relay gives from its own
  path table (it keeps a path for days). So a request to one peer (`.mesh people status`, `.mesh messaging send`, a `mesh__ask`)
  from a restarted node reaches a peer it already knew at once, without waiting for a heartbeat. A bulletin
  (`.mesh messaging broadcast`) still goes only to peers the transport already has a route to. When this node reaches
  the network through this host's rnsd, it asks rnsd at join, and again when an rnsd interface comes back up, for the
  paths rnsd already holds to the peers in the table, in the background, so a bulletin sent a few seconds after a
  restart reaches those peers without waiting for their next heartbeat; a peer rnsd holds no path to is reached only
  after its next heartbeat. The answer to a path request is not a sighting:
  `last seen` does not move, and
  `mesh.peer.discovered` does not fire. Only when nothing on the network answers for the peer does the request
  fail, and then within those 5 s. A message to a peer whose key the table kept from its announce is then held on a
  propagation node instead; only a peer with no stored key gets this refusal:
  `` `Session <hash> could not be reached: you asked the network for a route to it and got no answer within 5 s (a relay that restarted has no path to it until it announces again). It may be offline or on a network you cannot reach. Nothing was queued for it: you hold no key for that session yet, and a propagation node can hold a message for it only once its announce has brought the key. Try again after it announces; `.mesh people list` shows when it was last heard.` ``
  Listings never ask the network: `.mesh people list` and `mesh__peers` read the table and ask this host's rnsd only
  for the paths it already holds, waiting up to 2 s in total, and `mesh__peers` with `with_status: true` reports a
  peer rnsd holds no path to unreachable at once rather than waiting 5 s for each.
- `ingress_control = No` on the relay's TCP server interface keeps Reticulum from holding back a burst of announces
  from new identities. It is a per-interface setting; under `[reticulum]` it is never read.
- A public hub is a transport node you do not control, and its ingress control is on: it holds back announces from a
  client that connected or reconnected recently. After a flap or a network move, a session behind it can stay
  invisible until it announces again and the hub accepts that announce. In the field, a heartbeat sent 22 minutes after
  a reconnect never reached the hub's other clients, while a fresh announce 70 minutes later was taken at once
  (`.mesh off` then `.mesh on` sends one now). Roaming through a hub you do not run is therefore best-effort. The
  supported roaming shape is a relay you run: `scripts/mesh-relay.sh --relay <host>:4242` (`-Relay` on Windows) points
  your rnsd at it, and the relay's own config, written by the same script, sets `ingress_control = No` on the server
  interface that hosts dial. After your relay's connection to a hub is dropped and remade, the hub may keep routing to
  the old connection until it hears your next announce, so peers can see your path yet fail to bring a link up for some
  minutes.
- `lan` nodes need IPv6 duplicate-address detection to finish (about 2 s after link-up) before they are heard.

## Propagation nodes

LXMF, the messaging layer on top of Reticulum, has
[propagation nodes](https://github.com/markqvist/LXMF#propagation-nodes): store-and-forward. A message that cannot be
delivered over a direct link (a direct encrypted connection between two nodes) is posted to one, which holds it until
the recipient fetches it. A `.mesh access ask` whose peer is unreachable takes the same path. Coyote is never a propagation
node itself; the
[deployment/propagation-node](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md)
directory builds one from the reference daemon, `lxmd`, for a private team network.

The container is `python:3.12-slim` with `rns==1.5.2` and `lxmf==0.9.6`, an entrypoint that seeds the volume on first
start and then runs `lxmd`, and everything on the `/data` volume: the config, the `allowed` file, the identity and the
message storage. A fresh volume mints a fresh node identity, so copy the whole `/data` to move the node, and never run
two copies of it. It publishes TCP 4242 and runs with `enable_transport = Yes`: it is a team relay and
store-and-forward node, which each host's rnsd dials with `--relay`, and never the way sessions on one host reach each
other. The shipped config sets `[propagation] enable_node = yes`, `auth_required = yes` and `autopeer = no`, so the
node never replicates its store to another propagation node. `auth_required` reads `/data/lxmd/allowed`: one
Reticulum identity hash per line, 32 hex characters and nothing else on the line, LF or CRLF, read once at start. The
hash to list is a Coyote node's `identity:` line from `.mesh on` or `.mesh config show`, not its destination. An empty list
fails closed: every fetch is answered no-access. `auth_required` gates fetching only; posting is stamp-gated and open
to anyone who reaches 4242, and so is relaying, so the same rule as for the relay applies: the firewall or VPN in
front of the port is the boundary, not Coyote's trust list.

Today Coyote discovers propagation nodes from their announces (`.mesh config show` lists them under `propagation_nodes`,
nearest by hops first) and posts to one when a peer's direct link fails (the send reports `via: "store_and_forward"`
in the tool result, `via store-and-forward` on the REPL line and `COYOTE_MESH_VIA=store-and-forward` to hooks). Held
messages are fetched back automatically: once a propagation node is heard after the node joins and then every
`mesh.propagation_sync_interval_secs` seconds (default 300; `0` and `announce: false` both leave only `.mesh messaging sync`),
and `.mesh messaging sync` runs one now (see [Mesh Commands](Mesh-Commands#mesh-messaging-sync)). The node table keeps the nodes heard
within the last day across restarts (`propagation-nodes.json`), so a restarted Coyote can fetch from the node it used
before without waiting for an announce; one that has not heard the node within the last day waits for its next
announce (up to `announce_interval`, 61 minutes with the shipped `lxmd.config`). Coyote uses the nearest by hops (an
operator-pinned node goes first, see below). The nodes listed under `mesh.propagation_nodes` are pinned: they are
never evicted from the table of 32, and while any of them is filed Coyote posts to and fetches from pinned nodes
only, asking each of them once per sync interval; other filed nodes are used only when no pinned node is filed. On a
public network the table fills with strangers' nodes that do not peer with one another, and mail posted to one of
them is never seen by a machine that fetches from another, so pin your own node when your rnsd reaches a public hub.

To skip that wait of up to an hour, list the node's destination hash under
[`mesh.propagation_nodes`](Mesh-Configuration#propagation_nodes) in `config.yaml`. At join, and again every 30 s
while a listed node is not filed, whatever strangers' nodes are, Coyote sends a path request for each listed hash it
does not hold; the
path response carries the node's announce, which files the node as if it had been heard, and the join-time sync then
runs. A listed hash that answers as something other than a propagation node, or does not answer, is logged once per
run and not filed. `.mesh config show` marks the listed nodes `configured` beside their hops and age, and lists one
that is not filed yet as `(configured, not resolved yet; asking again every 30 s)`. `scripts/mesh-relay.sh --relay` ends by pointing at the key,
since a team relay is often the propagation node too.

The shipped node announces every 61 minutes, not every hour or more often. Every relay between it and a Coyote
rate-limits announces per destination (RNS `announce_rate_target` 3600 s, `announce_rate_grace` 5) with a strict
compare, so an announce exactly an hour after the last can count as early; past the grace the relay
stops forwarding the node's announces, and a Coyote that joins after that never hears the node. This is the same
reason Coyote's own heartbeat runs a minute past the hour. `lxmd.config` is copied to `/data/lxmd/config` only on
the first start, so on a node set up from an earlier image, set `announce_interval = 61` there and restart the
container.

## Identity portability

The identity is the `mesh/` directory under the config dir. Same config dir, same identity: copy that directory to
move an identity to another machine, and know that two machines sharing one config dir share one identity. The
instance id lives in the session file, so a session file copied along with the identity announces the same
destination as the original; join with `.mesh on --fresh` on one side when that is not what you want.
`coyote --sandbox` without `--fresh` copies the host config dir, `mesh/` included, into the sandbox, so a node started
inside it runs under the host's identity and trust list; see [Sandboxes](Sandboxes#mesh-inside-a-sandbox).

## Success looks like

Both nodes list each other in `.mesh people list` as `trusted`, `.mesh people status <session>` renders the other side's card
within a few seconds, and a `.mesh messaging send` produces a `mesh.message.received` hook event on the receiver and, once the
receiver's envoy has answered, a `[mesh:reply] <name> replies: ...` line on the sender (the answer is a reply in the
message's thread). Containers are on [Mesh Containers](Mesh-Containers);
Windows machines on [Mesh Platform Support](Mesh-Platform-Support).
