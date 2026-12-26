This page is for people writing the [Coyote Mesh](Mesh) pages. It is not linked from the sidebar. It has two parts:
the voice every mesh page is written in, and the plan for which page holds what.

## Voice guide

### Who we write for

Write for someone who uses Coyote and wants two sessions to talk. Do not assume they know how networks work, and do
not assume they will read the protocol. If a sentence only makes sense to someone who has read the SCOPE
specification, it belongs in the [SCOPE specification](https://github.com/Dark-Alex-17/scope-protocol), so link there
instead.

### Words

- Use the words on [Mesh Glossary](Mesh-Glossary) and nothing else for the same thing: user, session, user ID,
  session address, mesh service, relay, mailbox server, request to be trusted, seen, online, reachable, connection,
  sessions on this network. Use the same word as the command prints. If the product and a page disagree, the product
  wins and the page changes.
- Older or technical words (the right-hand column of the glossary) appear only on the glossary page, in a setting,
  command or flag name, in a machine value the model tools return, or in text quoted from another program's config.
- Name Reticulum once, on the overview page, as what the mesh runs over. Name `rnsd` once per section that sets up
  the mesh service or a relay, as the program that is the mesh service. Everywhere else, say "mesh service".
- Keep verb, flag and setting names exactly as they are, in code spans: `.mesh access trust`, `--fresh`,
  `mesh.rnsd.port`. Never rename them in prose.
- Talk about the user's sessions, not "nodes" or "peers". "Bea's session", "your other session" and
  `Bea / review` are all clear.
- Hide how a session is found. Say "reachable" or "looking for Bea...", not how the mesh service finds a way there.

### Sentences

- Short sentences, one idea each. Lead with what the reader does or sees, then why.
- Second person, present tense: "You trust a session with ...", "Coyote shows ...".
- Show the command, then what it prints, in a `text` block copied from a real run. Do not paraphrase output.
- Every command you show must be a real one with real flags, and nothing that does not ship yet.
- Plain ASCII only: straight quotes, `-` or `--` for dashes, `...` for an ellipsis, `->` for an arrow.
- No plan, task, step or ticket ids anywhere on a page, and no "new in" or "used to" notes. A page describes Coyote
  as it is.

### Page shape

- Open with two or three sentences that say what the page is for and who needs it. No heading above them.
- Headings are tasks or questions a reader has ("Trusting a session", "Why can't I reach Bea?"), not internal names.
- Put the common case first and the edge cases after it. Developer detail (wire format, file layout, how it is
  tested) is cut, or moved to the code repository and linked.
- Link a glossary word the first time a page uses it in a way that might be new to the reader.
- Link to sections with their real anchors. Every link must resolve.

### Checking a page

Before you push a page, check that:

1. every word for a mesh idea is in the glossary;
2. every `.mesh` command and flag on the page exists (the code repository's doc check reads them);
3. Reticulum and `rnsd` appear no more often than the rules above allow;
4. the page is plain ASCII.

## Page plan

The mesh pages are being rewritten into the layout below. Existing pages keep their file names, so links from Coyote
itself and from other pages keep working. Delete this section once every page in it has been rewritten; the voice
guide above stays.

### Pages

| Page                                                 | What it is for                                                                                       |
|------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| [Mesh](Mesh)                                         | The overview: what the mesh is, users, sessions and envoys, a pointer to Mesh Overview, the model tools |
| [Mesh Overview](Mesh-Overview)                       | What bare `.mesh` prints, line by line, and the next step it suggests; linked from Mesh              |
| [Mesh Getting Started](Mesh-Getting-Started)         | From nothing to two sessions talking, with an invite, on one machine and on two                      |
| [Mesh Commands](Mesh-Commands)                       | Every command, group by group, and what it prints                                                    |
| [Mesh Trust Model](Mesh-Trust-Model)                 | Trust and privacy: who can reach you, requests to be trusted, invite codes, blocking, keys           |
| [Mesh File Sharing](Mesh-File-Sharing)               | Sharing files, answering file requests, fetching                                                     |
| [Mesh Configuration](Mesh-Configuration)             | The `mesh:` settings, the guided setup, backups                                                      |
| Mesh Relays and Mailboxes (new) | Setting up the mesh service, relays, public nodes and mailbox servers                        |
| Mesh Troubleshooting (new) | Why a session cannot be reached, and what the doctor command says                                    |
| [Mesh Containers](Mesh-Containers)                   | Running Coyote with the mesh in a container                                                          |
| [Mesh Platform Support](Mesh-Platform-Support)       | Linux, macOS and Windows differences                                                                 |
| [Mesh Glossary](Mesh-Glossary)                       | The words                                                                                            |
| [Mesh Deployment](Mesh-Deployment)                   | Kept as a short page that points to Getting Started, Relays and Mailboxes and Troubleshooting        |

### Where today's content goes

| From                                                                                   | To                                                         |
|----------------------------------------------------------------------------------------|------------------------------------------------------------|
| Mesh: opening paragraphs, Users, sessions and envoys                                   | Mesh (rewritten; Reticulum named once here)                |
| Mesh: The first five minutes, Quick start                                              | Mesh Getting Started                                       |
| Mesh: Under the hood                                                                   | Cut; the words go to Mesh Glossary, the rest to the SCOPE specification link |
| Mesh: How it works                                                                     | Mesh (plain summary); identifiers to Mesh Glossary         |
| Mesh: Talking to peers (tools), Notifications and the inbox, The envoy, Conversation memory, The brief | Mesh                                       |
| Mesh: What is on disk                                                                  | Mesh Configuration                                         |
| Mesh: How it is tested                                                                 | Cut; the code repository's test READMEs are linked instead |
| Mesh: Current limitations                                                              | Mesh; the mailbox server item to Mesh Relays and Mailboxes |
| Mesh: Pages                                                                            | Mesh, listing the pages above                              |
| Mesh Commands: every section                                                           | Mesh Commands, plus the invite, connect, doctor, setup and public-node commands as they ship |
| Mesh Trust Model: every section                                                        | Mesh Trust Model, plus invite codes and what happens when you connect with one; Under the hood is cut like the overview's |
| Mesh File Sharing: every section                                                       | Mesh File Sharing, with answering requests in place        |
| Mesh Configuration: every section                                                      | Mesh Configuration, plus the guided setup and the backups it writes |
| Mesh Deployment: opening, Which setup?, Two laptops on one network, Two sessions on one host, Success looks like | Mesh Getting Started                  |
| Mesh Deployment: The ladder, Setting up rnsd, Running without rnsd, Relay gotchas, Propagation nodes | Mesh Relays and Mailboxes, plus finding public nodes  |
| Mesh Deployment: When the LAN is silent, Moving between networks, Joining with some interfaces down | Mesh Troubleshooting, plus the doctor command          |
| Mesh Deployment: Identity portability                                                  | Mesh Trust Model (keys)                                    |
| Mesh Containers: every section                                                         | Mesh Containers; its Propagation nodes section points to Mesh Relays and Mailboxes |
| Mesh Platform Support: Identity file protection                                        | Mesh Platform Support, linked from Mesh Trust Model        |
| Mesh Platform Support: Running rnsd per platform, A two-machine walkthrough on Windows | Mesh Platform Support, linked from Mesh Relays and Mailboxes and Mesh Getting Started |

Pages outside the mesh that link here ([Hooks](Hooks#mesh-events), [Sandboxes](Sandboxes#mesh-inside-a-sandbox),
[Home](Home)) get their links checked once the pages move.

### Sidebar

The Mesh entry under Configuration becomes:

```text
- Mesh
  - Overview
  - Getting Started
  - Commands
  - Trust Model
  - File Sharing
  - Configuration
  - Relays and Mailboxes
  - Troubleshooting
  - Containers
  - Platform Support
  - Glossary
```

Mesh Deployment and this page stay out of the sidebar. Each new page is added to the sidebar when it is written; the
glossary is there already.
