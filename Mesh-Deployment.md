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
[Connect to the distributed backbone](https://markqvist.github.io/Reticulum/manual/gettingstartedfast.html#connect-to-the-distributed-backbone)
section and the [community resources](https://github.com/markqvist/Reticulum#community-resources) listed by the
maintainer. The historical public testnet entry point was decommissioned upstream, so check those pages rather than
older posts.

## Two instances on one machine

This recipe runs a local relay and two Coyote instances that talk through it. The `.mesh` commands need no model at
all; only the digest and the envoy make model calls, so any `clients:` block that loads is enough.

**The relay.** Install Reticulum into a virtualenv and write a config that enables transport and listens on
loopback:

```sh
python3 -m venv /tmp/rns-relay && /tmp/rns-relay/bin/pip install rns
```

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
```

```sh
/tmp/rns-relay/bin/rnsd --config <dir> -v
```

**Two config dirs.** Each holds a `config.yaml` with your real `clients:` block plus:

```yaml
mesh:
  enabled: true
  announce: true
  interfaces:
    - type: private
      host: 127.0.0.1
      port: 4242
```

**Run both.** The config dir holds the identity and the cache dir holds the instance lock, peer table, knocks and
correlations, so both are split per instance:

```sh
COYOTE_CONFIG_DIR=/tmp/mesh-a COYOTE_CACHE_DIR=/tmp/mesh-a-cache coyote
COYOTE_CONFIG_DIR=/tmp/mesh-b COYOTE_CACHE_DIR=/tmp/mesh-b-cache coyote
```

In each: `.session <name>`, then `.mesh on`. Then:

1. `.mesh peers` in B lists A once A's announce lands (and vice versa).
2. `.mesh status <A-destination>` in B is refused locally until B trusts A:
   `... Status is only requested from trusted destinations.`
3. `.mesh trust <A-destination>` in B. Now B's request reaches A, and A refuses it:
   `The mesh peer refused the request: no access (0xf1). A status request is answered live or not at all; nothing queues it for later.`
   A shows nothing: B's identity is not on A's list, so B is a stranger and a stranger's refused request leaves no
   trace. This refusal is correct behaviour, not a fault.
4. `.mesh trust <B-destination>` in A.
5. `.mesh status <A-destination>` in B renders A's card.
6. `.mesh reply <A-destination> "text"` in B round-trips: A's envoy answers (a model call on A) and B prints a
   `[mesh:reply]` line.

Relay gotchas:

- The relay does not replay cached announces to a late joiner; nodes ask for paths themselves. Wait for the next
  announce or restart the node.
- `ingress_control = No` on the relay avoids Reticulum holding back a brand-new identity's first announce.
- `lan` nodes need IPv6 duplicate-address detection to finish (about 2 s after link-up) before they are heard.

## Propagation nodes

An LXMF [propagation node](https://github.com/markqvist/LXMF#propagation-nodes) is store-and-forward: a message or
knock that cannot be delivered over a direct link is posted to one, which holds it until the recipient fetches it.
Coyote is never a propagation node itself; the
[deployment/propagation-node](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md)
directory builds one from the reference daemon, `lxmd`, for a private team network.

In this build Coyote discovers propagation nodes from their announces (`.mesh info` lists them under
`propagation_nodes`, nearest by hops first) and posts to one when a peer's direct link fails (the send reports
`via: store_and_forward`). Fetching held messages back is not triggered by any command or schedule, so a message
parked on the node is not picked up yet. An operator-pinned node is not supported either; the nearest by hops is used.

## Identity portability

The identity is the `mesh/` directory under the config dir. Same config dir, same identity: copy that directory to
move an identity to another machine, and know that two machines sharing one config dir share one identity. The
instance id lives in the session file, so a session file copied along with the identity announces the same
destination as the original; join with `.mesh on --fresh` on one side when that is not what you want.

## Success looks like

Both nodes list each other in `.mesh peers` as `trusted`, `.mesh status <destination>` renders the other side's card
within a few seconds, and a `.mesh reply` produces a `[mesh:reply]` line on the sender and a `mesh.message.received`
hook event on the receiver. Containers are on [Mesh Containers](Mesh-Containers); Windows machines on
[Mesh Platform Support](Mesh-Platform-Support).
