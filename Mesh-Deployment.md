A [Coyote Mesh](Mesh) node joins exactly the interfaces listed under `mesh.interfaces`; nothing is auto-detected and
there is no fallback between types. The three types form a ladder from one desk to the internet.

## The ladder

### 1. Local and LAN: `type: lan`

`lan` is the Reticulum AutoInterface: IPv6 link-local multicast. It reaches the link-local segment your machine is on
and nothing else; `.mesh info` reports `reach: this link-local segment only`. It does not cross `sbx` sandboxes,
WireGuard, Tailscale or OpenVPN.

Only one process per host can bind it. A second Coyote on the same host fails with an address-in-use error on the
AutoInterface data port `:42671` (discovery is on `29716`), and a config listing `lan` twice is refused at load with
`mesh.interfaces lists lan more than once; only one lan interface can be bound per process`. Two instances on one
machine therefore go through a relay (below).

### 2. Team: `type: private`

`private` makes Coyote a TCP client to a Reticulum transport node you run
([TCP Server Interface](https://markqvist.github.io/Reticulum/manual/interfaces.html#tcp-server-interface)). Every
node joined to that relay hears every other; `.mesh info` reports `reach: the configured relay and the peers it reaches`.
The recipe below runs one with `rnsd`; the
[propagation node container](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md)
doubles as a relay, since it is a transport node too.

"Private" means network reachability, not access control. The relay authenticates nobody: anyone who can reach port
4242 joins it and sees every announce (with `display_name`, if set). The firewall or VPN in front of the port is the
boundary; Coyote's trust list decides who gets a status card or a message, and nothing else.

### 3. Global: `type: public`

`public` has the same wire shape as `private`, but the relay is a community transport node, so your announce is
visible to anyone who reaches it. `.mesh on` asks before joining:

```text
This node will be WORLD-VISIBLE through public node.example.com:4242 (world-visible): anyone reaching that relay can see its announce and knock on it. Join anyway?
```

`display_name` is withheld from every announce while a `public` entry is configured unless
`display_name_on_public: true`.

Coyote ships no list of community nodes. Addresses rot silently, and publishing them would assert an availability
this project does not control; `public` therefore needs a `host` and `port` you chose. The upstream starting points
are the Reticulum manual's
[Bootstrapping connectivity](https://markqvist.github.io/Reticulum/manual/gettingstartedfast.html#bootstrapping-connectivity)
and
[Connect to the distributed backbone](https://markqvist.github.io/Reticulum/manual/gettingstartedfast.html#connect-to-the-distributed-backbone)
sections, which name the community directories, and the [Reticulum README](https://github.com/markqvist/Reticulum)'s
community links. The historical public testnet entry point was decommissioned upstream, so check those pages rather
than older posts.

## Two instances on one machine

This recipe runs a local relay and two Coyote instances that talk through it. The `.mesh` commands need no model at
all; only the digest and the envoy make model calls, so any `clients:` block that loads is enough.

**The relay.** Install Reticulum into a virtualenv and write a config that enables transport and listens on
loopback. `rnsd --config` names a directory, and the file inside it is called `config`:

```sh
python3 -m venv ~/rns-relay && ~/rns-relay/bin/pip install "rns==1.5.2"
mkdir -p ~/rns-relay/config
```

`rns==1.5.2` is the version the interop suite is verified against. Save this as `~/rns-relay/config/config`:

```text
[reticulum]
  enable_transport = True
  share_instance = No
[interfaces]
  [[TCP Server]]
    type = TCPServerInterface
    interface_enabled = True
    listen_ip = 127.0.0.1
    listen_port = 4242
    # otherwise Reticulum holds back a burst of announces from new identities
    ingress_control = No
```

```sh
~/rns-relay/bin/rnsd --config ~/rns-relay/config -v
```

**Two config dirs.** Keep them under your home directory: each holds your API keys and, once the node has joined,
its identity key. Each `config.yaml` carries your real `clients:` block plus:

```yaml
mesh:
  enabled: true    # validated at load; the node still joins with .mesh on
  announce: true
  interfaces:
    - type: private
      host: 127.0.0.1
      port: 4242
```

**Run both.** The config dir holds the identity and the cache dir holds the instance lock, peer table, knocks and
correlations, so both are split per instance:

```sh
mkdir -p ~/mesh-a ~/mesh-a-cache ~/mesh-b ~/mesh-b-cache
COYOTE_CONFIG_DIR=$HOME/mesh-a COYOTE_CACHE_DIR=$HOME/mesh-a-cache coyote
COYOTE_CONFIG_DIR=$HOME/mesh-b COYOTE_CACHE_DIR=$HOME/mesh-b-cache coyote
```

In each: `.session <name>`, then `.mesh on`. Then:

1. `.mesh peers` in B lists A once A's announce lands (and vice versa). The side that joined second is listed at once;
   the side that joined first is listed only after its next heartbeat announce, up to 15 minutes later (see the
   gotchas below). Wait until both tables show the other before going on.
2. `.mesh status <A-destination>` in B is refused locally until B trusts A:
   `... Status is only requested from trusted destinations.`
3. `.mesh trust <A-destination>` in B. Now B's request reaches A, and A drops it without a word: B's identity is not
   on A's list at any tier, so B is a stranger, and a stranger's request is neither answered nor recorded. B waits
   out the 30 s request timeout and prints
   `No response to the mesh request /status within 30.0s. A status request is answered live or not at all; nothing queues it for later.`
   A prints nothing and its `.mesh knocks` stays empty. This silence is correct behaviour, not a fault; a
   `no access (0xf1)` refusal is what a peer gets when its identity is already on the list but the requesting
   instance is not (see [Knocks](Mesh-Trust-Model#knocks)).
4. `.mesh trust <B-destination>` in A.
5. `.mesh status <A-destination>` in B renders A's card.
6. `.mesh reply <A-destination> "text"` in B previews `This sends your text to ...` and asks `Send it?` (or pass
   `--yes`); after `Sent <id8> to <dest8> (via direct).` the message round-trips: A's envoy answers (a model call on
   A) with a reply that carries `in_reply_to`. B opened no question for it, since only `mesh__ask` does, so B
   delivers the answer as a message: the idle line is `[mesh:message] <A's name> says: ...` and `.mesh inbox` on B
   shows `[message] from <A's name> (<dest8>) via direct at HH:MM UTC: ... (reply to <id8>)`. `[mesh:reply]` and
   `[reply]` are only ever printed for answers to `mesh__ask` questions.

Relay gotchas:

- The relay does not replay cached announces to a late joiner, and Coyote never requests a path: a node learns a
  peer's route only from an announce it hears after its own start. Coyote announces at join and then every 15
  minutes, so the node that joined last can contact the earlier one only after the earlier one's next announce (at
  most 15 minutes; `last seen` in `.mesh peers` refreshes when it lands), while the earlier joiner can contact the
  late one at once. Until then `.mesh status` says
  `` `Destination <hash> cannot be reached yet: its announce has not been heard since this node started. Wait for it to announce, or check `.mesh peers`.` ``
  The transport is built afresh on every `.mesh on`, so `.mesh off` followed by `.mesh on` forgets every route and
  starts the wait again.
- `ingress_control = No` on the relay's TCP server interface keeps Reticulum from holding back a burst of announces
  from new identities. It is a per-interface setting; under `[reticulum]` it is never read.
- `lan` nodes need IPv6 duplicate-address detection to finish (about 2 s after link-up) before they are heard.

## Propagation nodes

An LXMF [propagation node](https://github.com/markqvist/LXMF#propagation-nodes) is store-and-forward: a message that
cannot be delivered over a direct link is posted to one, which holds it until the recipient fetches it. A `.mesh knock`
whose peer is unreachable takes the same path.
Coyote is never a propagation node itself; the
[deployment/propagation-node](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md)
directory builds one from the reference daemon, `lxmd`, for a private team network.

The container is `python:3.12-slim` with `rns==1.5.2` and `lxmf==0.9.6` pinned, an entrypoint that seeds the
volume on first start and then runs `lxmd`, and everything on the `/data` volume: the config, the `allowed` file,
the identity and the message storage. A fresh volume mints a fresh node identity, so copy the whole `/data` to move
the node, and never run two copies of it. It publishes TCP 4242 and runs with `enable_transport = Yes`, so it
doubles as the `type: private` relay above; the
shipped config sets `[propagation] enable_node = yes`, `auth_required = yes` and `autopeer = no`, so the node never
replicates its store to another propagation node. `auth_required` reads `/data/lxmd/allowed`: one Reticulum
identity hash per line, 32 hex characters and nothing else on the line, LF or CRLF, read once at start. The hash to
list is a Coyote node's `identity:` line from `.mesh on` or `.mesh info`, not its destination. An empty list fails
closed: every fetch is answered no-access. `auth_required` gates fetching only; posting is stamp-gated and open to
anyone who reaches 4242, and so is relaying, so the same rule as for the relay applies: the firewall or VPN in front
of the port is the boundary, not Coyote's trust list.

In this build Coyote discovers propagation nodes from their announces (`.mesh info` lists them under
`propagation_nodes`, nearest by hops first) and posts to one when a peer's direct link fails (the send reports
`via: "store_and_forward"` in the tool result, `(via store-and-forward)` on the REPL line and
`COYOTE_MESH_VIA=store-and-forward` to hooks). Held messages are fetched back automatically: once a propagation node
is heard after the node joins and then every `mesh.propagation_sync_interval_secs` seconds (default 300; `0` and
`announce: false` both leave only `.mesh fetch`), and `.mesh fetch` runs one now (see
[Mesh Commands](Mesh-Commands#mesh-fetch)). The node table is not kept across restarts, so after a restart the first
fetch waits for the node's next announce (up to `announce_interval`, 30 minutes with the shipped `lxmd.config`). An
operator-pinned node is not supported; the nearest by hops is used.

## Identity portability

The identity is the `mesh/` directory under the config dir. Same config dir, same identity: copy that directory to
move an identity to another machine, and know that two machines sharing one config dir share one identity. The
instance id lives in the session file, so a session file copied along with the identity announces the same
destination as the original; join with `.mesh on --fresh` on one side when that is not what you want.
`coyote --sandbox` without `--fresh` copies the host config dir, `mesh/` included, into the sandbox, so a node started
inside it runs under the host's identity and trust list; see [Sandboxes](Sandboxes#mesh-inside-a-sandbox).

## Success looks like

Both nodes list each other in `.mesh peers` as `trusted`, `.mesh status <destination>` renders the other side's card
within a few seconds, and a `.mesh reply` produces a `mesh.message.received` hook event on the receiver and, once the
receiver's envoy has answered, a `[mesh:message] <name> says: ...` line on the sender (the answer is a reply on the
wire, but the sender asked no question, so it lands as a message). Containers are on [Mesh Containers](Mesh-Containers);
Windows machines on [Mesh Platform Support](Mesh-Platform-Support).
