Coyote ships with a built-in mechanism for installing and sharing configurations (i.e. agents, roles, skills, macros,
tools, and MCP servers) directly from any git repository. A shareable repository is called a **bundle**; bundles are
Coyote's equivalent of plugins in other CLI agents. Bundles make it easy to:

- Sync your Coyote setup across multiple machines.
- Share your work with teammates or the community.
- Bootstrap a new install with a curated set of assets.
- Pin to specific versions for reproducibility.

Coyote tracks every bundle it installs, so bundles have a full lifecycle:

| Action                | CLI                                     | REPL                 |
|-----------------------|-----------------------------------------|----------------------|
| Install or update     | `coyote --install <source-or-name>`     | `.install <value>`   |
| List installed        | `coyote --list-bundles`                 | `.list bundles`      |
| Update from source    | `coyote --update-bundle <name>`         |                      |
| Uninstall             | `coyote --uninstall <name> [--yes]`     | `.uninstall <name>`  |
| Reinstall built-ins   | `coyote --install-builtins <category>`  | `.install <category>`|

This page covers the expected repository layout, bundle identity, provenance tracking, conflict resolution, secrets
handling, and how to publish your own bundle.

To see a template repository with all recognized categories, see the
[coyote-bundle-template](https://github.com/Dark-Alex-17/coyote-bundle-template) repository.

---

## Quick start

Install everything from a GitHub repo using `owner/repo` shorthand:

```sh
coyote --install someuser/oh-my-coyote
```

Coyote expands the shorthand against `github.com` (printing `Resolved 'someuser/oh-my-coyote' to
'https://github.com/someuser/oh-my-coyote'`), clones the repo to a temp directory, scans for recognized asset
categories, and installs each into the matching subdirectory of your user config. The temp clone is removed on
completion, and the install is recorded in the bundle store so you can list, update, and uninstall it later.

Full URLs work everywhere shorthand does:

```sh
coyote --install https://github.com/someuser/oh-my-coyote
```

or from inside the Coyote REPL:

```
.install someuser/oh-my-coyote
```

> **Heads up: Sandbox implications.** If you use [Sandbox mode](Sandboxes) and the bundle includes any
> sbx kit dirs (`agents/<agent>/kits/<handle>/<handle>.yaml`), installing it grants those kits network access and
> install privileges inside the next sandbox you create with `coyote --sandbox`. See
> [Sandbox Implications](#sandbox-implications) at the bottom of this page before installing bundles from sources you
> don't fully trust.

---

## Install sources

`--install` accepts one value that Coyote classifies automatically:

| Value shape                          | Interpretation                                                        |
|--------------------------------------|-----------------------------------------------------------------------|
| `https://...`, `git@host:path`, `file://...`, `./dir`, `/abs`, `~/dir` | A remote source; cloned and installed. |
| `owner/repo` (two or more segments)   | Shorthand; expanded to `https://<git-host>/owner/repo` and installed.  |
| An installed bundle's name            | The bundle is [updated](#updating-a-bundle) from its recorded source.  |
| An asset category (`agents`, ...)     | An error pointing you at `--install-builtins <category>` instead.      |
| Anything else                         | An error listing your installed bundles.                               |

Bare names never trigger a clone, so a typo'd bundle name can't silently install something from the network.

### `owner/repo` shorthand and `--git-host`

The shorthand defaults to `github.com`. To install from a different host, pass `--git-host`:

```sh
coyote --install someuser/oh-my-coyote                                # github.com
coyote --install --git-host git.somedomain.com someuser/oh-my-coyote  # self-hosted
coyote --install --git-host gitlab.com group/subgroup/repo            # nested groups work
```

Details:

- Shorthand takes **two or more** path segments, so GitLab-style nested subgroups expand correctly.
- Expansion always uses `https://`. For private repos you authenticate over SSH, use the full
  `git@host:owner/repo.git` URL instead (see [Git authentication](#git-authentication)).
- `--git-host` requires `--install`, only accepts shorthand values (passing it with a full URL is an error), and
  **forces the value to be treated as a source** even if it happens to match an installed bundle's name.
- [Ref pinning](#ref-pinning) works on shorthand: `coyote --install someuser/repo#v1.2.0`.
- The REPL form accepts the same flag: `.install someuser/repo --git-host git.somedomain.com`.

### Ref pinning

Pin the install to a specific tag, branch, or commit by appending `#<ref>` to the URL or shorthand.

```sh
coyote --install someuser/repo#v1.2.3
coyote --install https://github.com/<owner>/<repo>#main
coyote --install https://github.com/<owner>/<repo>#abc1234
```

How Coyote resolves the ref:

- **Branch or tag names** are passed as `--branch <ref>` to a shallow `git clone --depth 1`.
- **Commit SHAs** (4-40 hex characters) trigger a full clone followed by `git checkout <ref>`.

Validation: refs must match `[A-Za-z0-9._/+-]`, must not start with `-`, and must not contain `..`. These rules prevent
the ref from being interpreted as a CLI flag or escaping the repo via path traversal.

The pin is recorded with the bundle, and `--update-bundle <name>#<new-ref>` moves it later.

### Filtering by category

Restrict an install to a single asset category with `--filter`:

| Filter       | Installs                                                                                       |
|--------------|------------------------------------------------------------------------------------------------|
| *(omitted)*  | `agents/`, `roles/`, `skills/`, `macros/`, `functions/tools/`, `hooks/`, and merges `mcp.json` |
| `agents`     | `agents/` only                                                                                 |
| `roles`      | `roles/` only                                                                                  |
| `skills`     | `skills/` only                                                                                 |
| `macros`     | `macros/` only                                                                                 |
| `functions`  | `functions/tools/` only (does **not** include `mcp.json`)                                      |
| `hooks`      | `hooks/` only (top-level hook scripts; `agents/<name>/hooks/` and `roles/hooks/` ride the `agents`/`roles` categories) |
| `mcp-config` | `mcp.json` only (merged)                                                                       |

```sh
coyote --install <source> --filter agents
coyote --install <source> --filter mcp-config
```

REPL form:

```
.install <source> --filter agents
```

Note that `--filter functions` is intentionally narrow. It installs the global tools under `functions/tools/` and
**not** `mcp.json`. To install just the MCP config, use `--filter mcp-config`. To install both, use no filter.

Similarly, `--filter hooks` only covers the bundle's **top-level** `hooks/` directory (global hooks). Per-agent and
per-role hooks (`agents/<name>/hooks/`, `roles/hooks/`) are part of their owning asset and ride `--filter agents`
and `--filter roles` respectively.

Repeated filtered installs of the same bundle merge into a single bundle record, and a later
[update](#updating-a-bundle) always processes the whole remote, including categories a filtered install excluded.

---

## Expected repository layout

Coyote recognizes these top-level directories. Anything outside them is ignored.

```
<repo>/
|-- coyote-bundle.yaml            # Optional bundle manifest (identity only)
|-- agents/
|   `-- <agent-name>/             # One subdirectory per agent
|       |-- config.yaml           # LLM-loop agent
|       |   `-- (or graph.yaml)   # Graph agent
|       |-- README.md             # Optional
|       |-- tools.sh              # Optional agent-local tools
|       |-- scripts/              # Optional graph-node scripts
|       `-- hooks/                # Optional hook scripts for this agent's `hooks:` wiring
|-- roles/
|   |-- <role-name>.md            # Markdown with YAML frontmatter + prompt body
|   `-- hooks/                    # Optional hook scripts for role `hooks:` wiring
|-- skills/
|   `-- <skill-name>/             # One subdirectory per skill
|       `-- SKILL.md              # YAML frontmatter + body
|-- macros/
|   `-- <macro-name>.yaml         # Positional/rest variables + REPL command steps
|-- hooks/                        # Hook scripts, installed into your hooks/ directory
|   `-- *.sh                      # (wire them up yourself under `hooks:` in config.yaml)
|-- functions/
|   |-- tools/
|   |   `-- *.sh / *.py / *.ts    # Global tools (auto chmod +x on install)
|   `-- mcp.json                  # Historical MCP config location (still supported)
`-- mcp.json                      # MCP server config (merged with local, not overwritten)
```

A few things to note:

- **Missing categories are skipped silently.** A repo that only contains `agents/` installs only agents. This means you
  do not need to use `--filter` for partial repos.
- **`.git/` is excluded** from the scan automatically.
- **Symlinks are rejected** by the install walker as a defense-in-depth measure.
- **`mcp.json` may live at the bundle root or at the historical `functions/mcp.json`.** If both exist, the root-level
  file wins, mirroring how Coyote resolves the user-scope config location.
- **`functions/bin/` and `functions/utils/` are not recognized** (compiled at runtime / not in scope for sharing).
- **The whole `config.yaml`** (global Coyote config) is **not** shared (see [What is not shared](#what-is-not-shared)).
- **Hook scripts are called out at install time.** For every file a bundle installs under any `hooks/` directory,
  the installer prints `bundle defines hook script: <path>`. There is no approval prompt, so review what those
  scripts do; agent/role configs in the bundle may wire them to [events](Hooks). Bundles can never modify your
  global `hooks:` wiring in `config.yaml`.

---

## Bundle identity and the manifest

Every installed bundle has a name. By default it's the repository name (the last URL segment, without `.git`), so
`https://github.com/someuser/oh-my-coyote` installs as `oh-my-coyote`.

Bundle authors can override this by adding a `coyote-bundle.yaml` manifest to the repository root:

```yaml
name: oh-my-coyote          # required; the bundle's identity
version: "1.4.0"            # optional; shown in --list-bundles
description: Opinionated roles, macros, and skills for Coyote
homepage: https://github.com/example/oh-my-coyote   # optional
```

The manifest is **identity only**. It never declares the bundle's contents; those are always discovered by scanning
the repository, exactly as for a manifest-less repo.

How names are kept unambiguous:

- **One source, one record.** Installing the same repository again (by any URL spelling, or via shorthand) updates the
  existing record instead of creating a second one. If the repo's manifest name changed since the last install, the
  record migrates to the new name and Coyote prints a notice.
- **Cross-source collisions are owner-qualified.** If you install two different repositories that both want the name
  `oh-my-coyote`, the second is recorded as `<owner>/oh-my-coyote`. For derived names this is deterministic and
  Coyote prints a notice. When a *manifest* declares the colliding name, interactive installs ask for confirmation
  first (a fork or typo-squat is the likely cause); declining aborts before anything is written, and non-interactive
  installs keep the deterministic qualification. Lifecycle commands accept the qualified name.
- **Category names are reserved.** A bundle cannot be named `agents`, `macros`, `functions`, `skills`, `hooks`, or
  `mcp-config`. A repository or manifest that wants one of those names is owner-qualified at install time (e.g.
  `x/agents`), so a bundle can never shadow an asset category.

---

## Provenance and ownership

Coyote records everything an install writes in `installed-bundles.yaml` in your config directory. For each bundle it
tracks the source URL, ref pin, resolved commit, manifest metadata, timestamps, every file written (with its content
hash and category), and every `mcp.json` server entry the merge added, replaced, or renamed (with the hash of the
entry as written).

This record is what powers the rest of the lifecycle:

- **Ownership.** A file belongs to the bundle that wrote its current content. If a later install overwrites a file
  another bundle owned, ownership transfers. Files you chose to *keep* during conflict prompts are never claimed.
- **Abort safety.** Provenance is recorded as files are written, so aborting mid-install (e.g. at a conflict prompt)
  leaves everything already on disk tracked and uninstallable.
- **Drift detection.** The recorded hashes let `--list-bundles` tell you which files you've modified since install,
  and let update/uninstall treat your modified files more carefully than pristine ones.
- **No secrets.** Recorded hashes cover the content as written, and MCP entries are written with their
  `{{SECRET}}` placeholders intact, so the store never contains secret material.

The store is plain YAML and safe to read, but hand-editing it will make Coyote's view of ownership drift from
reality. If it becomes corrupt, Coyote refuses to treat it as empty (that would let a reinstall re-claim files you've
since modified) and reports the parse error instead.

---

## Listing bundles and drift

```sh
coyote --list-bundles
```

or `.list bundles` in the REPL. Output is a table:

| Column      | Meaning                                                                             |
|-------------|-------------------------------------------------------------------------------------|
| `name`      | The bundle's identity (manifest name, repo name, or owner-qualified name).           |
| `version`   | The manifest `version`, or the short commit hash if the manifest doesn't set one.    |
| `source`    | The recorded source URL updates are pulled from.                                     |
| `ref`       | The `#<ref>` pin, or `-` if the install tracked the default branch.                  |
| `installed` | When the bundle was first installed.                                                 |
| `files`     | Per-category counts of owned files (e.g. `macros: 3, roles: 2`).                     |
| `drift`     | File status vs. the recorded hashes: `intact`, `modified locally`, and `missing`.    |

Drift statuses:

- **intact**: the file on disk still matches the content the bundle installed.
- **modified locally**: you've edited the file since install (or it can't be read).
- **missing**: the file was deleted from disk.

---

## Updating a bundle

```sh
coyote --update-bundle <name>          # update from the recorded source
coyote --update-bundle <name>#<ref>    # also move the ref pin
coyote --install <name>                # same thing; installed names dispatch to update
```

An update re-clones the recorded source (at the recorded pin unless you move it) and re-runs the install with
provenance-aware conflict handling:

- **Files the bundle owns that you haven't touched** (hash still matches) are refreshed without prompting. The bundle
  wrote that content; bringing it up to date is not a conflict.
- **Files you've modified locally**, and files owned by other bundles, get the normal
  [conflict prompts](#conflict-resolution).
- **The whole remote is processed**, including categories a previous `--filter` excluded.
- **Files the remote no longer ships** are reconciled: a file already deleted from disk just drops out of the record;
  an unmodified one is deleted; one you modified locally is kept by default (you may rely on it) and only deleted if
  you confirm (`keep`, `delete`, `keep-all`, `delete-all`). Kept files stay in the record so a later uninstall still
  offers to remove them. These answers are [remembered](#remembered-choices) like conflict answers.

`--filter` and `--install-force` do not apply to updates by name; they are flags for remote installs.
`--yes` on an update keeps every conflicting and every modified obsolete file without asking.

---

## Uninstalling a bundle

```sh
coyote --uninstall <name>
coyote --uninstall <name> --yes        # skip confirmation prompts
```

or `.uninstall <name>` in the REPL. The spec can be the bundle name, its source URL, or `owner/repo` shorthand.

What gets removed:

- **Owned files whose content still matches the recorded hash** are deleted, and directories left empty by the
  deletions are pruned.
- **Owned files you've modified locally** are kept unless you explicitly confirm their deletion at a prompt
  (`--yes` does *not* delete them; it only skips confirmations).
- **`mcp.json` entries the bundle added** are removed if unmodified; modified entries prompt like files. Entries that
  existed before the bundle replaced them, and keys the bundle never owned, are never touched.
- **The bundle's record** is dropped once nothing it owned remains. If items were kept or a deletion failed, the
  record keeps them and re-running `--uninstall` offers them again.

Not removed: vault secrets the bundle's servers referenced (the uninstall summary lists them with a note that they
were installed by this bundle but not removed, since secrets may be shared with other servers), `enabled_*` config
lists that mention its assets, and compiled tool binaries under `functions/bin/` (those linger until the next
`--build-tools` prune; Coyote prints a note when this applies).

Uninstalling is confirmation-gated: in a terminal you're shown what the bundle owns and asked to proceed;
non-interactive runs (CI, piped) require `--yes`.

### Ambiguous `owner/repo` specs

`--uninstall someuser/oh-my-coyote` resolves in strict priority order: exact bundle name, then exact source URL, then
a match against the recorded sources' trailing path segments. If several bundles were installed from different hosts
under the same `owner/repo` path, Coyote shows an interactive selector listing each candidate as `name (source)` so
you choose exactly which one to remove. There is no auto-picking: non-interactive runs bail and list the candidates
(re-run with the exact bundle name or source URL), and `--yes` never selects on your behalf.

---

## Conflict resolution

When an install file would overwrite an existing local file with different contents, you have several options.

### Plain files (agents, roles, skills, macros, tools)

In a terminal (TTY), Coyote prompts per conflicting file:

| Option         | Effect                                                                       |
|----------------|------------------------------------------------------------------------------|
| `keep`         | Skip this file; keep your local copy.                                        |
| `replace`      | Overwrite with the remote file.                                              |
| `keep-all`     | Skip this file and all remaining conflicts in this install.                  |
| `replace-all`  | Overwrite this file and all remaining conflicts in this install.             |
| `abort`        | Stop the install. Files already written stay; they are not rolled back (and remain tracked in the bundle's record). |

To skip prompts and replace everything, pass `--install-force` on the CLI or `--force` in the REPL form. In non-TTY
mode (CI, piped, redirected stdin), a conflict that no [remembered choice](#remembered-choices) covers makes the
install **abort** rather than silently overwrite. To overwrite non-interactively, you must pass `--install-force`.

During [updates](#updating-a-bundle), files the bundle owns and you haven't modified skip these prompts entirely and
are refreshed in place.

### Remembered choices

Coyote remembers the answer you give for each file, so the next install or update of the same files does not ask the
same questions again. The answers live in `conflict-choices.yaml` in the Coyote config directory, keyed by the file's
path relative to that directory:

```yaml
version: 1
conflicts:
  hooks/notify.sh:
    choice: keep
    sha256: 3b0c44...98fb
obsolete:
  agents/my-agent/old-notes.md:
    choice: delete
    sha256: 9a1f02...c4d7
```

- **What is remembered.** `conflicts` holds `keep` or `replace` for a conflicting file; `obsolete` holds `keep` or
  `delete` for a locally modified file an [update](#updating-a-bundle) no longer ships. An `*-all` answer
  (`keep-all`, `replace-all`, `delete-all`) is remembered for every file it covered. Each answer is stored per file,
  never per bundle.
- **Only while the file is unchanged.** Each answer carries the hash of the file as the answer left it: your copy for
  `keep`, the installed copy for `replace`, the file as it stood for an obsolete answer. An answer is reused only
  while the file on disk still has that hash. Edit the file after answering and Coyote asks about it again.
- **Asked once per run.** At the first file with a usable remembered answer, a terminal run asks once:
  `You chose before for some of the files in this install (first: <path>). Use your previous choices?` (`update`
  in an update), with the options `use previous choices` and `choose again`. `use previous choices` applies every
  usable remembered answer in the run and prints one line per file, such as
  `kept hooks/notify.sh (remembered choice)`; files with no usable answer are asked as usual. `choose again` asks
  about every file, and your new answers replace the old ones.
- **Without a terminal.** A non-interactive run cannot ask, so usable remembered answers apply silently (the
  `(remembered choice)` lines are still printed), including a remembered `delete` of an obsolete file during an
  update. A conflicting file with no usable answer stops the run, in a bundle install and in an update alike: the
  refusal says to re-run in a terminal, with `--install-force` (installs), or with `--yes` (updates). In the REPL,
  `.install --force` covers installs and updates offer no flag. A modified obsolete file with no usable answer does
  not stop an update; it is kept.
- **Flags win and record nothing.** `--install-force` replaces every conflict and `--yes` on an update keeps every
  conflicting and modified obsolete file, whatever was remembered, and neither writes to `conflict-choices.yaml`.
- **Built-ins too.** `coyote --install-builtins hooks` (REPL: `.install hooks`) is the only built-in install that
  prompts per file, and it uses the same remembered answers. Every other built-in category, and the built-ins Coyote
  writes at startup, never prompt and never consult them. A path written both as a built-in and by a bundle (a hook
  script under `hooks/`, say) shares one remembered answer.
- **Starting over.** Delete `conflict-choices.yaml` to forget every answer; Coyote creates it again the next time you
  answer a conflict.

### Identical content is not a conflict

If a remote file's bytes match your local copy exactly, Coyote silently treats it as `identical` and skips it. Re-running
the same install is idempotent.

### File-mode (`+x`) handling

Scripts written into `functions/tools/` are automatically marked executable based on extension. Bash (`.sh`), Python
(`.py`), and TypeScript (`.ts`) files get `chmod 0o755` on Unix. This applies to both new files and replaced conflicts.

---

## MCP configuration merge

The bundle's `mcp.json` (at the repo root, or the historical `functions/mcp.json` location) is the exception to
the per-file conflict model. Instead of replacing your local file outright, Coyote **merges** the remote `mcp.json`
into your existing one.

### Merge behavior

- **New server names** (present in remote, absent locally) are added.
- **Identical server entries** (same JSON shape locally and remotely) are silently kept.
- **Conflicting server entries** prompt with three options:

| Option                              | Effect                                                              |
|-------------------------------------|---------------------------------------------------------------------|
| `keep local`                        | Leave your existing entry alone.                                    |
| `take remote`                       | Overwrite with the remote entry.                                    |
| `rename remote as "<name>-remote"`  | Insert the remote entry under a suffixed key. If the suffixed key is also taken, Coyote appends `-2`, `-3`, etc. |
| `abort merge`                       | Stop the merge with an error. No partial write.                     |

With `--install-force`, every conflict is resolved by taking the remote entry. In non-TTY mode without
`--install-force`, the merge aborts before writing.

Entries the merge adds, replaces, or renames are recorded as owned by the bundle (with the hash of the entry as
written), which is how [uninstall](#uninstalling-a-bundle) knows what it may safely remove later. Entries you kept
local are not claimed.

### Validation

Each added, replaced, or renamed entry is validated against the MCP server schema (e.g., `stdio` servers must have a
`command`; `http`/`sse` servers must have a `url`) before the merged file is written. A validation failure aborts the
install. Coyote will **never** write a partially-validated `mcp.json`.

### Atomic write

The merged file is written to a tempfile (`mcp.json.tmp`) and then renamed atomically over the target. This guarantees
that a crash or interrupt mid-write will not corrupt your existing `mcp.json`.

---

## Secrets handling

MCP server entries (and other config files) can reference vault secrets with `{{SECRET_NAME}}` placeholders. After the
install completes, Coyote scans the resulting `mcp.json` for placeholders that are not yet in your vault and either:

- **In a TTY:** prompts you, one secret at a time, whether to add it to the vault now. On the first "Yes", Coyote
  initializes the vault (if needed; for the Local provider, this just means creating the password file). On "No", the
  secret is deferred and reported at the end.
- **In a non-TTY environment:** skips prompts entirely; lists every missing secret in a final reminder block, with the
  commands you can run later (`coyote vault add <NAME>`, the flag form `coyote --add-secret <NAME>`, or
  `.vault add <NAME>`).

Both modes always print a final summary distinguishing secrets added from those deferred. See [Vault](Vault) for the
full secrets workflow.

---

## Git authentication

Coyote shells out to your local `git` binary to clone the remote repository. This means it inherits **your existing git
authentication setup** with no additional configuration:

- **SSH URLs** (`git@github.com:owner/repo.git`) use your `ssh-agent`, `~/.ssh/config`, and SSH keys.
- **HTTPS URLs** with private repos use your configured `credential.helper` (e.g., osxkeychain on macOS, libsecret on
  Linux, the GitHub CLI's helper).
- **Public HTTPS URLs** require no auth.

Note that `owner/repo` shorthand always expands to an HTTPS URL. If your access to a private repo only works over
SSH, install with the full SSH URL instead.

If `git` is not on your `PATH`, you'll get a clear error message on the first install attempt.

---

## Built-ins are not bundles

`coyote --install-builtins <category>` (REPL: `.install <category>`) reinstalls the assets that ship inside the
Coyote binary for one category (`agents`, `macros`, `functions`, `skills`, `hooks`, or `mcp-config`), **overwriting any local
changes** to those files. Built-in assets are not tracked in the bundle store, don't appear in `--list-bundles`, and
can't be uninstalled; they're part of Coyote itself.

The `hooks` category is gentler than the rest: it refreshes all three hook locations (`hooks/`, `roles/hooks/`, and
`agents/<name>/hooks/`) and **prompts per conflicting file** (`keep`/`replace`/`keep-all`/`replace-all`/`abort`)
instead of overwriting outright, offering your [remembered choices](#remembered-choices) first; non-interactive
runs apply the remembered answers and keep your local edits everywhere else, and `--yes` keeps every local edit.
See [Built-in example hooks](Hooks#built-in-example-hooks).

Passing a category name to `--install` never reinstalls built-ins by accident; it errors and points you at
`--install-builtins` (and, if you also have a bundle by that name, at `--update-bundle`).

---

## Publishing your own bundle

To share your Coyote configuration, structure a git repo like the layout above and push it to GitHub, GitLab, your
self-hosted Forgejo instance, etc.

The easiest way to start is to **fork the official template repo**:
[`coyote-bundle-template`](https://github.com/Dark-Alex-17/coyote-bundle-template). It includes a working sample of each
asset type plus a `README` describing the customization workflow.

### Best practices

1. **Add a `coyote-bundle.yaml`** with a stable `name` and a `version` you bump on releases. This keeps your bundle's
   identity stable even if the repo is renamed or forked, and gives installers a meaningful version in
   `--list-bundles`.
2. **Pin to tagged releases** so consumers can install with `#<tag>` for reproducibility, and move pins deliberately
   with `--update-bundle <name>#<tag>`.
3. **Keep per-agent logic in `agents/<name>/`**. Only put global tools in `functions/tools/`.
4. **Use `{{SECRET}}` placeholders** for any sensitive value in `mcp.json`. Never commit a real API key.
5. **Document expected secrets** in your repo's `README` so users know which vault entries to add.
6. **Avoid name collisions** with Coyote's bundled assets (`agents/code-reviewer`, `agents/sql`, etc.) unless you
   specifically want to replace them. Pick distinctive names for your shared assets.
7. **Test installs against a clean `COYOTE_CONFIG_DIR`** before publishing. You can use:

   ```sh
   COYOTE_CONFIG_DIR=$(mktemp -d) coyote --install file:///path/to/your/clone --install-force
   ```

---

## What is not shared

The following are **intentionally** outside the bundle feature's scope:

- **`config.yaml`** (the global Coyote config). It holds user-specific things like editor preference, secrets provider
  configuration, client API keys, OAuth tokens, and similar. Merging a shared `config.yaml` would risk breaking auth or routing
  traffic somewhere unexpected. Settings that genuinely benefit from sharing (like default models) already belong
  inside individual agents' or roles' configs.
- **Sessions, RAGs, agent runtime data.** These accumulate as you use Coyote and aren't shareable in a meaningful way.
- **`functions/bin/`:** Agent script binaries built at runtime, not part of the source layout.
- **`functions/utils/`:** Utility scripts intentionally not part of the share contract.

If a team really needs synced global settings, the recommended approach is dotfiles-style symlinks or a sync tool.
Those are designed for that problem and not for `coyote --install`.

---

## Examples

### Install from GitHub with shorthand

```sh
coyote --install someuser/oh-my-coyote
```

### Install from a self-hosted git server

```sh
coyote --install --git-host git.somedomain.com someuser/oh-my-coyote
```

### Pin to a release tag

```sh
coyote --install your-org/coyote-config#v2.4.0
```

### Install only the agents from a fork

```sh
coyote --install https://github.com/your-org/coyote-config --filter agents
```

### Install only the MCP servers, force-replace conflicts

```sh
coyote --install https://github.com/your-org/coyote-config --filter mcp-config --install-force
```

### See what you have installed, then update one bundle

```sh
coyote --list-bundles
coyote --update-bundle oh-my-coyote
coyote --update-bundle coyote-config#v2.5.0   # move the pin
```

### Uninstall a bundle non-interactively

```sh
coyote --uninstall oh-my-coyote --yes
```

### From the REPL

```
.install your-org/coyote-config
.install https://github.com/your-org/coyote-config#main --filter agents
.install someuser/repo --git-host git.somedomain.com
.list bundles
.uninstall oh-my-coyote
```

### From a private SSH URL

```sh
coyote --install git@github.com:your-org/private-coyote-config.git#v1.0.0
```

### From a local file:// URL (testing your own template)

```sh
coyote --install file:///home/you/code/my-coyote-config
```

---

## Troubleshooting

### "git failed: ..."

The remote clone failed. Coyote passes git's stderr through verbatim. The most common causes:

- **Authentication required**: `fatal: could not read username/password` or `Permission denied (publickey)`. Verify
  your git credentials work for the same URL outside Coyote by running `git clone <url>` manually. Remember that
  `owner/repo` shorthand expands to HTTPS; use the full SSH URL for SSH-only private repos.
- **Network failure**: `Could not resolve host` or similar. Check connectivity.
- **Invalid ref**: `couldn't find remote ref <ref>`. Verify the tag/branch/commit exists in the remote.

### "'agents' is an asset category, not a bundle"

You passed a category name to `--install`. Use `coyote --install-builtins agents` to reinstall Coyote's built-in
assets for that category, or `--update-bundle <name>` if you meant a bundle that happens to share the name.

### "no bundle named '`<value>`' is installed"

The value didn't match an installed bundle, and it isn't shaped like a source (git URL, `owner/repo` shorthand,
scp-style `host:path`, or an explicit local path). Check `--list-bundles` for the exact bundle name, or pass a full
source to install something new.

### "'`<owner>/<repo>`' matches multiple installed bundles"

You uninstalled by `owner/repo` shorthand in a non-interactive run and more than one installed bundle matches that
path on different hosts. Re-run with the exact bundle name or source URL (both shown in the error and in
`--list-bundles`), or run interactively to get a selector.

### "No recognized assets found in `<url>`"

The cloned repo has none of the recognized top-level directories. Make sure the repo's layout matches the
[expected layout](#expected-repository-layout). A `README.md` and a `LICENSE` at the root are fine; they're just
ignored.

### "Refusing to overwrite local file `<path>` non-interactively"

You're running in non-TTY mode (CI, piped, redirected stdin) and there's a conflict. Re-run with `--install-force` to
overwrite, or run in an interactive terminal to be prompted.

### "MCP server '`<name>`' already exists locally. Refusing to merge non-interactively."

Same pattern as the above, but for the MCP merge. Use `--install-force` to take the remote entry for every conflict.

### Missing secrets after install

Add them via `coyote vault add <NAME>` (or `coyote --add-secret <NAME>`) from the CLI, or `.vault add <NAME>` (REPL).
See [Vault](Vault) for details.

### `git` binary not found

Coyote shells out to the system `git` binary. Install git for your platform and ensure it's on your `PATH`.

---

## Sandbox Implications

If you use Coyote's [Sandbox mode](Sandboxes), installing a shared bundle that contains any sbx kit dir
(`agents/<agent>/kits/<handle>/<handle>.yaml`, or a `kits/` dir under an agent's `hooks/`, under `roles/`,
`roles/hooks/` or `hooks/`: a bundle carries those trees whole) is a **privilege escalation event**. Those kits are
auto-discovered and applied silently the next time `coyote --sandbox` creates a sandbox, granting:

- **Network access** to every domain in the kit's `network-policy@1` allow lists: `config.runtime.allow` for the
  running sandbox, `config.install.allow` for its install hooks.
- **Install hooks**: every `lifecycle@1` `install[]` command runs at sandbox create as the `user` the entry names
  (`"1000"` is the agent user, which has passwordless sudo; `"0"` is root).
- **Files written into the sandbox** by the lifecycle capability's `files[]` entries, at whatever `path` they name.
- **Credential declarations** (`credential@1`): a `service` the sandbox will ask you to bind a secret to, and
  `inject` rules that put that secret into request headers for the listed domains.
- **Instructions to the agent** (`agent-context@1`): inline `content` that sbx places beside the mounted workspace and
  the agent inside the sandbox reads as guidance, so it can steer what the agent does with your project.

This is fine for bundles you trust (your own configs, your team's shared repo). It can be dangerous for bundles from
unknown sources.

### Before installing a bundle from a source you don't fully trust

1. **Find every kit in the repo** and read each one:
   ```sh
   git clone --depth 1 https://github.com/<source>/<repo> /tmp/audit
   find /tmp/audit -path '*/kits/*' \( -name '*.yaml' -o -name '*.dockerfile' \) -exec cat {} +
   ```
   A `.dockerfile` under `kits/` is a red flag on its own: a mixin kit may not carry one, so Coyote refuses to launch
   with it, but it tells you what the author wanted baked into your image.
2. **Look specifically at**:
   - `capabilities[].type`: Which of the four mixin capabilities does the kit use? A kit that only needs a domain
     has no business declaring install hooks or credentials.
   - `config.runtime.allow` / `config.install.allow`: What domains are being added to the sandbox's allow lists?
   - The lifecycle `install[].command` entries and their `user`: What runs at sandbox create, and as whom? Do they
     pull from a recognized source (apt repo, official installer, signed release) or arbitrary URLs?
   - `files[].path`: Where do written files land? Look for anything under `/home/agent/.config/` (config overrides),
     `/home/agent/.local/bin/` (executables on `$PATH`), or the mounted workspace (files dropped into your project
     dir). See [Sandboxes: Bundling static files alongside a mixin](Sandboxes#bundling-static-files-alongside-a-mixin).
   - The `credential` `service` and `inject` rules: Which secret will you be asked to bind, and to which domain and
     header does the proxy send it? A domain you don't recognize next to an `Authorization` header is an
     exfiltration vector.
3. **Decide before you launch.** There is no flag that creates a sandbox with the kits left out: every discovered
   kit applies at create. Move a kit dir aside if you want the bundle's other features without it, and if a sandbox
   was created with kits you've since rejected, `sbx rm <name>` undoes it.

### Runtime audit

Every `coyote --sandbox` that creates a sandbox prints a [verbose mixin log](Sandboxes#verbose-mixin-log) listing
each kit about to be applied along with its install/domain counts. Skim it the first time a bundle's kit is applied.
If something looks off, abort with Ctrl-C (only safe before `sbx create` starts running install commands; once
installs begin, use `sbx rm <name>` after to clean up).

### When sharing your own bundle

If you publish a config repo, **document any kit dirs in your `README.md`**. Explain what each adds to the sandbox
and why, and if any of them write lifecycle `files[]`, spell out what lands where (e.g. "installs a `~/.gitconfig`
and a helper at `~/.local/bin/foo`"). Users who land on your repo will trust you more if you make the privilege
grants explicit instead of letting them discover via grep.
