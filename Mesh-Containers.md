The published Coyote image runs the [Coyote Mesh](Mesh) like any other Coyote: opt-in, per session, through the
same `mesh:` block. This page covers what the image gives you, what it deliberately does not, and how to mount the
two directories the mesh needs.

## The image as published

The root `Dockerfile` builds `FROM docker/sandbox-templates:shell-docker`, installs the prebuilt musl release tarball,
and ends with `USER 1000`, `WORKDIR /home/agent/workspace` and `ENTRYPOINT ["/usr/bin/tini", "--", "/usr/local/bin/coyote-entrypoint"]`. It sets
`NO_PROXY=localhost,127.0.0.1,::1,172.17.0.0/16`. There is no `EXPOSE`, no `VOLUME`, and no compose file in the
repository.

That is on purpose:

- The mesh is off by default, and the image is a Docker Sandboxes template whose users already mount the config dir.
- An `EXPOSE` line would advertise a listener that only exists while the mesh is on. With `type: private` or
  `type: public` there is no listener at all: Coyote is a TCP client to the relay, so there is no port to publish.
- No `VOLUME` is added because the two directories below are chosen by environment variable, not fixed paths.

## Running with `type: private`

A relay-backed node needs no published port. Mount a config dir and a cache dir and point the two variables at them:

```sh
docker run -it \
  -e COYOTE_CONFIG_DIR=/home/agent/.config/coyote \
  -e COYOTE_CACHE_DIR=/home/agent/.cache/coyote \
  -v <host-config>:/home/agent/.config/coyote \
  -v <host-cache>:/home/agent/.cache/coyote \
  darkalex17/coyote
```

The paths are yours to pick; the environment variables are what matter. `chown 1000:1000` both host directories
first: the image runs as uid 1000, and the first `.mesh on` creates `mesh/identity.key` owner-only (`0600`) inside a
`0700` `mesh/` directory, which fails on a root-owned bind mount.

Point the relay `host:` at something reachable from inside the container. On Docker Desktop, `host.docker.internal`
reaches the host, so a relay listening on the host takes:

```yaml
mesh:
  enabled: true    # validated at load; the node still joins with .mesh on
  interfaces:
    - type: private
      host: host.docker.internal
      port: 4242
```

The config dir holds the identity and `trust.yaml`; the cache dir holds the peer table, knocks, correlations and
instance locks. Two containers sharing one config dir do start, since the lock a running node holds on the identity
key is shared; with different sessions they run as two destinations of one identity. What collides is one cache dir
together with one session: the instance lock is per session and per cache dir, so a second container using the same
session on the same cache dir is refused. The same session on two cache dirs is not refused: both containers
announce one destination, since the instance id lives in the session file under the shared config dir. Give each
container its own session, or `.mesh on --fresh` in one of them. Two separate identities need two config dirs,
exactly like two identities on one host (see [Two sessions on one host](Mesh-Deployment#two-sessions-on-one-host)).

"Private" is about reachability, not access control: the relay authenticates nobody, so anyone who can reach its
port joins it and sees every announce. Keep the relay behind the firewall or VPN; Coyote's trust list is what gates
status cards and messages.

## `type: lan` inside a container

The AutoInterface is IPv6 link-local multicast on `:42671` (discovery `29716`), which does not cross the Docker
bridge. `lan` inside a container works only with `--network host`, and then only one process on the host can hold
it, the container included. Prefer `type: private` and a relay.

## The `[::1]` gap

The image's `NO_PROXY` lists `::1` unbracketed but not `[::1]`. An in-container HTTP client that formats loopback as
`[::1]` still goes through the proxy. Reticulum uses plain TCP sockets, not HTTP, so this does not touch the mesh; it
touches HTTP tooling running in the same container. Add `[::1]` to `NO_PROXY` if you hit it.

## Sandboxes

Inside an `sbx` sandbox the same rules apply, with the sandbox's egress policy on top; see
[Sandboxes](Sandboxes#mesh-inside-a-sandbox).

## A propagation node container

The relay-and-store-and-forward daemon has its own image under
[deployment/propagation-node](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md).
It publishes `4242` and keeps its identity on a volume; a host's rnsd dials it with `--relay`, and a container without
rnsd can point `type: private` at it as above. What Coyote does and does not do with propagation nodes in this build
is on [Mesh Deployment](Mesh-Deployment#propagation-nodes).
Like the relay, it authenticates nobody for transport or posting; its `allowed` list gates fetching only.
