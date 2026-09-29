The [Coyote Mesh](Mesh) runs with full parity on Linux, macOS and Windows. The product code is not platform-gated,
with one exception: how the identity file is protected, which is the part of the filesystem that differs between
unix permission bits and Windows ACLs.

## Identity file protection

| Platform | How the key is protected                                   | What is refused                                                                           |
|----------|------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| unix     | `0600` file inside a `0700` `mesh/` directory              | A key readable by others: `Mesh identity file '<path>' is readable by other users (mode <mode>). A private key other users can read must not be used. Run `chmod 600 <path>` and try again.` |
| Windows  | Created owner-only with a protected, single-ACE DACL       | A widened DACL or a wrong owner; the refusal ends with the curative remedy below           |

On Windows the refusal reads:

```text
A private key whose permissions cannot be vouched for must not be used. Run <remedy> and try again, or delete the file to mint a new identity; any trust other peers hold for the old identity is lost.
```

where `<remedy>` is up to three commands, printed separately because PowerShell 5.1 has no `&&`:

1. `takeown /F "<path>"`, only when another user owns the file. It has to run from an elevated (Administrator)
   prompt; the refusal says so when this step is included.
2. `icacls "<path>" /reset`
3. `icacls "<path>" /inheritance:r /grant:r *<your SID>:F`

Caveats the code cannot close:

- A local Administrator can always take ownership. This is parity with `0600` against root, not absolute protection.
- On FAT32 or exFAT the DACL is a silent no-op. Coyote warns and proceeds:
  `Mesh identity file '<path>' is on a <FAT32|exFAT> volume, which stores no file permissions: every user of this machine can read the key. Keep the config dir on an NTFS or ReFS volume to keep the key private.`
- The instance lock is mandatory on Windows rather than advisory, so a refusal there can omit the holder's pid: the
  locked file cannot be read through another handle.

Default directories on Windows: the config dir is `%APPDATA%\coyote`, so the key is
`%APPDATA%\coyote\mesh\identity.key`; the cache dir is `%LOCALAPPDATA%\coyote`.

## What is covered where

Windows behaviour is covered by the unit tests on the windows-latest CI leg (the DACL tests included), the
platform-independent conformance vectors, and the manual procedure below. The Python interop matrix and the network
namespace suite are unix- and Linux-only; see [How it is verified](Mesh#how-it-is-verified).

## Manual two-machine Windows verification

> **Note:** This procedure has not been executed in the run that produced this page. The result is to be recorded in
> the pull request that ships it.

### Setup

- Two Windows machines, W1 and W2, on one network.
- A relay both can reach: the
  [propagation node container](https://github.com/Dark-Alex-17/coyote/blob/main/deployment/propagation-node/README.md)
  on any host, or `pip install rns` and `rnsd --config <dir>` on W1 with the relay config from
  [Mesh Deployment](Mesh-Deployment#two-instances-on-one-machine) and `listen_ip = 0.0.0.0`.
- Coyote on both, each with a `config.yaml` carrying `function_calling_support: true` and:

  ```yaml
  mesh:
    enabled: true
    announce: true
    interfaces:
      - type: private
        host: <relay>
        port: 4242
  ```

- Optionally, a global hook on every `mesh.*` event that appends `%COYOTE_EVENT%` and the `COYOTE_MESH_*` variables
  to a file, to check the hook column below. See [Hooks](Hooks#mesh-events).

### Steps

1. Start the relay.
   Expect: `rnsd` logs the `TCPServerInterface` listening on `4242`.
2. W1: `coyote`, `.session w1`, `.mesh on`.
   Expect: the preview names `private <relay>:4242: the nodes joined to that relay`; after confirming,
   `Mesh is on for this session.` with `identity:`, `destination:`, `instance:` and `interfaces:` rows.
   `%APPDATA%\coyote\mesh\identity.key` exists and `icacls` on it shows a single entry for your user with `(F)` and
   nothing inherited. No FAT32/exFAT warning on NTFS. Hook log: `mesh.started` with
   `COYOTE_MESH_INTERFACES=private`.
3. W2: the same with `.session w2`.
   Expect: within a few seconds `.mesh peers` on each machine lists the other with trust `untrusted`. Hook:
   `mesh.peer.discovered` with `COYOTE_MESH_FIRST_SEEN=true`.
4. W2: `.mesh status <W1-destination>`.
   Expect: refused locally with `... Status is only requested from trusted destinations.`
5. W2: `.mesh trust <W1-destination>`.
   Expect: `Trust <short>?`, then `Trusted <dest-short> (identity <id-short>) - added.` Hook: `mesh.trust.granted`
   with `COYOTE_MESH_TRUST_TIER=destination`.
6. W2: `.mesh status <W1-destination>` again.
   Expect: `The mesh peer refused the request: no access (0xf1). A status request is answered live or not at all; nothing queues it for later.`
   On W1 nothing is printed and `.mesh knocks` shows `No knocks.`: a stranger's refused request leaves no trace.
7. W1: `.mesh trust <W2-destination>`.
8. W2: `.mesh status <W1-destination>`.
   Expect: the card (`name:`, `objective:`, `state:`, ..., `served:`).
9. W2: `.mesh reply <W1-destination> "hello from w2"`.
   Expect: `Sent <id8> to <dest8> (via direct).` W1's envoy answers (a model call on W1); W2 prints
   `[mesh:reply] <w1> replies: ...` and `.mesh inbox` on W2 shows `[reply] from ...`. Hooks: `mesh.message.sent` on
   W2 with `COYOTE_MESH_VIA=direct`; `mesh.message.received` on W1 with `COYOTE_MESH_ROUTED=envoy`.
10. Knock check. W2: `.mesh off`, `.mesh on --fresh` (a new destination under the same identity), then
    `.mesh status <W1-destination>`.
    Expect: refused with `no access (0xf1)` again, but now W1 prints
    `"w2" (identity <hash>) knocks from instance <hash>` with the `trust: | who: | silence:` line, and `.mesh knocks`
    lists it: W2's identity is on W1's list through the step 7 grant. Hook: `mesh.knock.received` with
    `COYOTE_MESH_VIA=direct`. W1: `.mesh trust <new W2 destination>` clears it.
11. Rotation check. W2: `.mesh off`, `.mesh rotate` (the dry run prints its block), `.mesh rotate --confirm rotate-<short>`,
    `.mesh on`.
    Expect on W1: `.mesh peers` shows W2's trusted instance with the `key changed: announced under identity ...`
    marker and `.mesh info` reads `key changes  1 trusted instance(s) announced under another identity; see .mesh peers`.
    W1: `.mesh trust <W2-destination>` clears the mark (`... key-change mark is cleared.`).
12. Both: `.mesh off`.
    Expect: `Mesh is off for this session. Run `.mesh on` to join again.` Hook: `mesh.stopped`.

Record per step: pass or fail, plus the observed lines.
