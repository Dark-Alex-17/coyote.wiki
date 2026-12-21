# Runs

A **run** is a Coyote command that you queue now and that runs later in the background, without a terminal. Put
`coyote runs submit --` in front of any normal Coyote command (or add `--run` to it) and, instead of answering, Coyote
queues it and prints the run's id. You can close the terminal and come back later: runs keep going, and you check on
them from the command line (`coyote runs`), the [REPL](REPL) (`.runs`) or the [TUI](TUI#runs-screen) (`Alt+R`).

Runs suit long, unattended work you would otherwise script around Coyote: reviewing pull requests as they come in,
triaging a bug backlog, or a nightly summary. Each run:

* has a numeric id that goes up and is never reused, even after the run is removed;
* belongs to a **group** (`default` unless you name one), and each group has a limit on how many of its runs go at
  once;
* runs like [`--headless`](Unattended-Mode#--headless): nothing asks you a question, and the log shows what the model
  wrote and every tool it called;
* keeps its own log, its usage (turns, tool calls, tokens and cost) and its exit code.

Only what you submit with `coyote runs submit` or `--run` becomes a run. Your REPL and TUI sessions and one-shot
commands never do.

---

## The `coyote runs` command

Every runs action is a verb of `coyote runs`. Each verb also has a flag form that does the same thing:

| Command                                                     | Flag form                                                            |
|-------------------------------------------------------------|----------------------------------------------------------------------|
| `coyote runs submit [options] [--] <coyote invocation>`     | `coyote --run [run flags] <coyote invocation>`                       |
| `coyote runs list [--group NAME] [--all] [--json]`          | `--list-runs [--run-group NAME] [--run-all]`                         |
| `coyote runs show <ID> [--json]`                            | `--run-show ID`                                                      |
| `coyote runs log <ID> [--lines N] [--follow\|-f]`           | `--run-log ID [--run-lines N]`; with `--follow`, `--run-follow ID`   |
| `coyote runs follow <ID>`                                   | `--run-follow ID`                                                    |
| `coyote runs wait [ID...] [--group NAME] [--json]`          | `--run-wait [IDS] [--run-group NAME]`                                |
| `coyote runs start [ID...] [--group NAME] [--json]`         | `--run-start [IDS] [--run-group NAME]`                               |
| `coyote runs pause [ID...] [--group NAME] [--json]`         | `--run-pause [IDS] [--run-group NAME]`                               |
| `coyote runs kill [ID...] [--group NAME] [--json]`          | `--run-kill [IDS] [--run-group NAME]`                                |
| `coyote runs rerun <ID>... [--json]`                        | `--run-rerun IDS`                                                    |
| `coyote runs remove <ID>... [--json]`                       | `--run-remove IDS`                                                   |
| `coyote runs stash <ID>... [--json]`                        | `--run-stash IDS`                                                    |
| `coyote runs enqueue <ID>... [--json]`                      | `--run-enqueue IDS`                                                  |
| `coyote runs clean [--group NAME] [--json]`                 | `--run-clean [--run-group NAME]`                                     |
| `coyote runs groups [--json]` (also `coyote runs group list [--json]`) | `--list-run-groups`                                       |
| `coyote runs group add <NAME> [--parallel N]`               | `--run-group-add NAME [--run-parallel N]`                            |
| `coyote runs group remove <NAME>`                           | `--run-group-remove NAME`                                            |
| `coyote runs group parallel <NAME> <N>`                     | `--run-group NAME --run-parallel N`                                  |
| `coyote runs install-daemon`                                | `--install-daemon`                                                   |
| `coyote runs uninstall-daemon`                              | `--uninstall-daemon`                                                 |

Ids can be separated by spaces or commas: `coyote runs kill 3 4 5` and `coyote runs kill 3,4,5` are the same.
`--run-*` spellings are accepted after a verb too, so `coyote runs list --run-group reviews` is
`coyote runs list --group reviews`. The [REPL's `.runs`](#from-the-repl-and-the-tui) takes the same verbs.

`coyote runs` on its own prints its help (and exits `2`, as a usage error). `coyote runs --help` and
`coyote runs help` list the verbs, and each verb has its own help with an example: `coyote runs kill --help` or
`coyote runs help kill`, and for the group verbs `coyote runs group help add` (the same as
`coyote runs group add --help`). `help` is a verb only inside a group: `coyote help me` at the top level is a prompt.

`runs` is only a command when it is the first word after `coyote`: `coyote -m gpt runs are fun` is a prompt. To send
a prompt that starts with the word `runs`, quote it: `coyote "runs are fun"`.

### Tab completion

With [shell completions](Shell-Integrations) set up, `Tab` completes the verbs (`help` among them), their options,
group names and run ids. Two things are not offered in the shell:

* **The `--run-*` spellings after a `coyote runs` verb.** `Tab` offers the short names (`--group`, `--label`, ...).
  The `--run-*` spellings work when typed, and the flag form (`coyote --list-runs --run-group <TAB>`) completes them.
* **The queued command after `coyote runs submit`.** Type it out in the shell. In the REPL, `.runs submit` does
  complete it: every flag a run takes, such as `--model`, `--agent` and `--session`, and their values.

---

## Submitting a run

```sh
coyote runs submit -- -a reviewer "Review the open pull requests in acme/example-api"
```

```text
Queued run 57 in group default (0/1 running)
```

The `--` separates the run's own options from the command to queue. It may be left out: the first word that is not a
`runs submit` option starts the command, so `coyote runs submit -a reviewer "Review ..."` queues the same run. The flag
form stores the same command:

```sh
coyote --run -a reviewer "Review the open pull requests in acme/example-api"
```

The queued command means what it always means: `-a`, `-m`, `-r`, `--rag`, `--macro`, `-f`, `--agent-variable` and
the prompt are stored and used when the run starts. A file given with `-f` is read when the run starts, not when you
submit it; relative paths are fine, Coyote remembers where you were. Text piped in on stdin is saved with the run. A
run needs a prompt: an argument, `-f`, or stdin. `coyote runs submit` with no command to queue is a usage error.

These options shape the run itself. Put them before the `--`; after the queued command starts, `--env` and `--cwd`
are read as Coyote's own options of that name, as they are after `coyote --run`. Only a `--` typed before the queued
command separates it: one typed after the command has started is part of the command, as with `--run`.
`--stashed` and `--immediate` cannot be combined; the usage error names those two options.

| `runs submit` option      | Flag (with `--run`)           | What it does                                                                                     |
|---------------------------|-------------------------------|--------------------------------------------------------------------------------------------------|
| `--group NAME`            | `--run-group NAME`            | The group to queue it in (default `default`). The group must exist; see [Groups](#groups)       |
| `--label TEXT`            | `--run-label TEXT`            | A free-text label, shown instead of the prompt in lists, e.g. `example-api/pr:1674`              |
| `--after ID[,ID...]`      | `--run-after ID[,ID...]`      | Start only after these runs succeed; if one does not, this run fails without starting           |
| `--delay DURATION\|TIME`  | `--run-delay DURATION\|TIME`  | Hold the run until then: `10m`, `2h`, `22:00` or `2026-12-15T09:00`                             |
| `--stashed`               | `--run-stashed`               | Queue it held; it starts only after `coyote runs enqueue` (`--run-enqueue`)                      |
| `--immediate`             | `--run-immediate`             | Start it now, even if its group is at its limit                                                  |
| `--env KEY=VALUE`         | `--run-env KEY=VALUE`         | An extra environment variable for the run (repeatable); see [The run's environment](#the-runs-environment) |
| `--cwd DIR`               | `--run-cwd DIR`               | The directory it runs in (default: where you submit it)                                          |
| `--priority N`            | `--run-priority N`            | Higher starts first within its group (default `0`)                                               |
| `--json`                  | `--json`                      | Print the run's record as JSON; see [For scripts](#for-scripts)                                  |

The `--run-*` spellings are accepted after `coyote runs submit` too.

A queued command after the `--` cannot contain `--sandbox`, `--sandbox-name` or `--fresh`: `coyote runs submit`
queues nothing and exits `2`, and for `--sandbox` prints:

```text
error: a queued run cannot launch a sandbox; to queue the run inside one, put --sandbox first: coyote --sandbox runs submit ... or coyote --sandbox --run ...
```

Without a `--`, a `--sandbox` on the line launches the sandbox and queues the run inside it, as
`coyote --sandbox runs submit ...` does. A `--sandbox` word inside the prompt text is just text and is queued as
written.

A fuller example, a review queued in the `reviews` group:

```sh
coyote runs submit --group reviews --label 'example-api/pr:1674' \
  --env 'GH_TOKEN=cmd:gh auth token' \
  -- -a reviewer --agent-variable pr https://github.com/acme/example-api/pull/1674 \
  "Review this pull request"
```

The same run with the flags:

```sh
coyote --run --run-group reviews --run-label 'example-api/pr:1674' \
  --run-env 'GH_TOKEN=cmd:gh auth token' \
  -a reviewer --agent-variable pr https://github.com/acme/example-api/pull/1674 \
  "Review this pull request"
```

```text
Queued run 58 in group reviews (2/3 running)
```

The line says how many of the group's runs are going out of how many may, and how many runs are ahead of this one
when it has to wait, as in `(3/3 running, 1 ahead)`.

### The run's environment

A run gets the environment variables of the shell you submit it from, so tools on your `PATH`, version managers and
project settings work the same way they do for you. Variables whose names look like secrets are left out: the ones
matching `runs.env.exclude` (by default `*_TOKEN`, `*_SECRET`, `*_KEY`, `*_API_KEY`, `*PASSWORD*` and
`*_CREDENTIALS`). `coyote runs show` (`--run-show`) lists the names it left out, so a missing variable is never a
mystery. Inside a [sandbox](Sandboxes) every variable is kept.

To give a run a secret, pass it with `--env` (`--run-env` in the flag form), which can fetch the value when the run
starts so it is never stored:

* `--env 'KEY=value'` stores the value as given.
* `--env 'KEY=cmd:<command>'` runs the command when the run starts and uses its output.
* `--env 'KEY=vault:<NAME>'` reads the secret from the [vault](Vault) when the run starts.

Run variables (`COYOTE_RUN_ID`, `COYOTE_RUN_GROUP`, `COYOTE_RUN_LABEL`) are set in every run, so your tools and
[hooks](Hooks#run-events) can tell they are inside one.

---

## Watching runs

| Command                       | Flag                      | What it does                                                                                   |
|-------------------------------|---------------------------|------------------------------------------------------------------------------------------------|
| `coyote runs list`            | `--list-runs`             | Every unfinished run and the last five finished ones of each group, a section per group       |
| `coyote runs groups`          | `--list-run-groups`       | Every group with its status, limit and counts                                                  |
| `coyote runs show ID`         | `--run-show ID`           | Everything about one run: group, label, agent, model, directory, times, usage, environment names, its command, its prompt and the last lines of its log |
| `coyote runs log ID`          | `--run-log ID`            | Print the run's log; `--lines N` (`--run-lines N`) prints only the last N lines, and `--follow` (`-f`) follows it like `coyote runs follow` |
| `coyote runs follow ID`       | `--run-follow ID`         | Print the log as it grows until the run ends. `Ctrl+C` stops watching; the run carries on     |
| `coyote runs wait [ID...]`    | `--run-wait [ID...]`      | Wait until these runs, or every run of `--group` (`--run-group`), finish                      |

`coyote runs list` shows each run's id, status, task (its label, or the first line of its prompt), agent, start
time, and how long it has run or took. `--group NAME` (`--run-group NAME` with `--list-runs`) shows one group, and
`--all` (`--run-all`) shows every finished run instead of the last five. Each log line starts with the time it was
written, and tool calls show as `Call <tool> <arguments>`. `coyote runs log` cannot take `--lines` and `--follow`
together.

`coyote runs wait` (`--run-wait`) exits `1` if any run it waited for did not succeed, which makes it the way to block
a script until a batch is done. It needs run ids or `--group`; on its own it stops with an error.

A run's status is one of:

| Status              | Meaning                                                          |
|---------------------|------------------------------------------------------------------|
| `queued`            | Waiting for a free place in its group                            |
| `waiting`           | Waiting for its `--run-after` runs or its `--run-delay`          |
| `stashed`           | Held until `--run-enqueue`                                       |
| `running`           | Going                                                            |
| `paused`            | Frozen                                                           |
| `success`           | Exited 0                                                         |
| `failed`            | Exited non-zero; lists show the exit code, as in `failed (1)`    |
| `killed`            | Killed by you, or cut off when the runs daemon restarted         |
| `spawn-failed`      | Could not start, for example because its directory is gone       |
| `dependency-failed` | A `--run-after` run did not succeed                              |

### For scripts

`--json` works with `coyote runs submit`, `list`, `show`, `groups` and `wait`, and with the actions below (and with
the flags they stand for: `--run`, `--list-runs`, `--run-show`, `--list-run-groups` and the action flags).
`runs submit` and `runs show` print the run's record: its id, group, label, status, exit code, agent, model,
directory, prompt, command line (`argv`), the names of its environment variables, its `--after` runs, the run it
reruns, priority, times (RFC 3339, UTC), usage and log path. `coyote runs list --json` prints the groups and a list
of those records. The actions print one result per id. Environment variable values never appear.

```sh
# the ids of the runs still going for one label
coyote runs list --all --json \
  | jq -r '.runs[] | select(.label == "nightly" and (.status | IN("queued","running","paused"))) | .id'
```

Every runs command exits `0` when it did what you asked and `1` when an id was not found or an action was refused.
A command naming several runs still acts on the ones it can and reports each.

---

## Controlling runs

| Command                         | Flag                          | What it does                                                                                 |
|---------------------------------|-------------------------------|----------------------------------------------------------------------------------------------|
| `coyote runs pause ID...`       | `--run-pause ID...`           | Freeze runs where they are                                                                   |
| `coyote runs start ID...`       | `--run-start ID...`           | Resume paused runs, or start queued ones now                                                 |
| `coyote runs kill ID...`        | `--run-kill ID...`            | Stop runs: each is asked to stop, and killed outright after 5 seconds. A queued run is simply taken off the queue |
| `coyote runs rerun ID...`       | `--run-rerun ID...`           | Queue a fresh copy of each run, under a new id                                               |
| `coyote runs remove ID...`      | `--run-remove ID...`          | Delete runs and their logs; a running run must be killed first                               |
| `coyote runs stash ID...`       | `--run-stash ID...`           | Hold queued runs                                                                             |
| `coyote runs enqueue ID...`     | `--run-enqueue ID...`         | Release held or delayed runs                                                                 |
| `coyote runs clean`             | `--run-clean`                 | Remove every finished run (of one group with `--group`, or `--run-group` with the flag)      |

`start`, `pause`, `kill` and `wait` also take `--group NAME` without ids, to act on the whole group
(`coyote runs kill --group nightly`, or `--run-kill --run-group nightly` with the flags). On Windows a kill is
immediate.

A rerun keeps the old run and its log, and records which run it reruns, so a script can count attempts.

```text
$ coyote runs rerun 49
Queued run 61 in group reviews (rerun of 49)
$ coyote runs remove 52
error: run 52 is running; kill it first (--run-kill 52)
```

These act straight away. Only the TUI's runs screen asks before killing or removing.

---

## Groups

Every run belongs to a group. The `default` group always exists; create others for different kinds of work, each
with its own limit:

```sh
coyote runs group add reviews --parallel 3
coyote runs group add nightly
coyote runs submit --group nightly -- -a summarizer "Summarize what changed today"
```

The same with the flags:

```sh
coyote --run-group-add reviews --run-parallel 3
coyote --run-group-add nightly
coyote --run --run-group nightly -a summarizer "Summarize what changed today"
```

| Command                                  | Flag                                     | What it does                                                    |
|------------------------------------------|------------------------------------------|-----------------------------------------------------------------|
| `coyote runs group add NAME`             | `--run-group-add NAME`                   | Create a group; `--parallel N` (`--run-parallel N`) sets its limit (default 1) |
| `coyote runs group remove NAME`          | `--run-group-remove NAME`                | Delete an empty group                                           |
| `coyote runs group parallel NAME N`      | `--run-parallel N --run-group NAME`      | Change how many of the group's runs go at once                  |
| `coyote runs pause --group NAME`         | `--run-pause --run-group NAME`           | Stop the group starting new runs                                |
| `coyote runs start --group NAME`         | `--run-start --run-group NAME`           | Let it start runs again                                         |

Groups are never created for you: queueing into a group that does not exist fails and names `--run-group-add`.
Pausing a group only stops new runs from starting. Runs already going carry on, and `coyote runs pause <ids>` freezes
them if you want that too.

---

## From the REPL and the TUI

`.runs` takes the same verbs and options as [`coyote runs`](#the-coyote-runs-command): `.runs <verb> ...` does what
`coyote runs <verb> ...` does, with the same output:

| Command                                          | Same as                                                          |
|--------------------------------------------------|------------------------------------------------------------------|
| `.runs submit <options and command>`             | `coyote runs submit <options and command>`, or `coyote --run <flags and prompt>` |
| `.runs list [--group NAME] [--all]`, `.list runs [group]` | `coyote runs list`, or `--list-runs [--run-group group]` |
| `.runs groups`                                   | `coyote runs groups`, or `--list-run-groups`                     |
| `.runs show <id>`, `.runs log <id>`, `.runs follow <id>` | `coyote runs show`, `log`, `follow`, or `--run-show`, `--run-log`, `--run-follow` |
| `.runs wait`, `start`, `pause`, `kill`, `rerun`, `remove`, `stash`, `enqueue`, `clean` | the matching `coyote runs` verb, or the matching `--run-*` flag |
| `.runs group add NAME`, `group remove NAME`, `group parallel NAME N` | `coyote runs group ...`, or the group flags  |
| `.runs install-daemon`, `.runs uninstall-daemon` | `coyote runs install-daemon`, `uninstall-daemon`, or `--install-daemon`, `--uninstall-daemon` |
| `.runs help`                                     | Lists every `.runs` command with what it does                    |

The options take their short names, as in `.runs kill --group nightly`, or the `--run-*` spellings (`--run-group`
and the rest). Each command takes `--help` and prints its help, as in `.runs kill --help`:

```text
Stop runs, or every run of --group, with SIGTERM and then SIGKILL after a grace period

Usage: .runs kill [OPTIONS] [ID]...

Arguments:
  [ID]...  Run ids, separated by spaces or commas

Options:
      --group <NAME>  The run group to act on
      --json          Print the result as JSON
  -h, --help          Print help

Examples:
  .runs kill 3 4
  .runs kill --group reviews
```

`Tab` completes the commands, their options and the options' values: group names after `--group` and for the group
commands, the unfinished runs' ids after `kill`, `start`, `pause`, `wait`, `stash` and `enqueue`, every run's id
after `show`, `log`, `follow`, `rerun` and `remove`, and in `.runs submit` the queued command too.

`.runs submit` reads the rest of the line exactly as the command line after `coyote runs submit`: it does not borrow
the session's agent or model, and the run starts a fresh conversation. It runs in the session's directory. Without a
prompt it stops with `--run requires a prompt argument; REPL mode is not supported`. A `--sandbox` anywhere on the
line is refused with the message `coyote runs submit` gives (`a queued run cannot launch a sandbox; ...`), and
nothing is queued.

In the REPL, bare `.runs` prints the list of commands. In the TUI it opens the runs screen, and every other
`.runs` command adds the line `Alt+R opens the runs screen.` to its output. `.runs follow` in the TUI prints the log
so far instead of following it.

---

## The runs screen

`Alt+R` in the TUI opens the runs screen: the groups, the runs of the selected group, and the log or details of the
highlighted run, which follows as it grows. Single keys pause, start, kill, remove, rerun, stash and enqueue; `Space`
opens a menu of the actions; `/` filters; `n` opens a submit box to queue a run, already filled in with the selected
group and your current agent and model. Killing and removing ask first, and `c` on any action puts its `.runs`
command in the composer instead of running it. While runs are going, the footer counts them.

![The runs screen over all groups: a running triage run with its log following, two queued runs and two finished ones, then each group in turn](./images/runs/tui-runs-screen.gif)

The same runs in the REPL, with `.list runs` and `.runs log`:

![.list runs showing the nightly group with one running and two queued runs and the reviews group with two finished runs, then .runs log printing the running run's log](./images/runs/runs-screen.gif)

`Space` on a run opens its actions menu, each action with its key and its `.runs` command:

![The actions menu on a queued run: open the full log, start now, stash, remove and details](./images/runs/tui-actions-menu.gif)

In the REPL, `.runs show` prints everything about a run, and the actions are commands such as `.runs rerun`:

![.runs show printing a finished run's group, label, times, usage, prompt and last log lines, then .runs rerun queueing a copy of it](./images/runs/actions-menu.gif)

`n` opens the submit box, filled in with the selected group and the current model:

![The submit box queueing a run in the reviews group, which then runs and finishes, with a Run finished notification](./images/runs/tui-new-run.gif)

In the REPL, `.runs submit` takes the same flags and prompt:

![.runs submit queueing a labelled run in the reviews group, then .list runs showing it finished](./images/runs/new-run.gif)

See [TUI: Runs screen](TUI#runs-screen) for the whole screen and the [keys](TUI#keys).

---

## Notifications

In the TUI, a finished run raises a [notification](TUI#notifications): `Run 58 finished`, `Run 58 failed` or
`Run 58 was killed`, as a toast and in the `Alt+A` list. A run you queue from that TUI (the submit box,
`.runs submit` or a rerun) shows a short `Run 58 queued` toast that does not count as unread. Runs queued from
elsewhere never notify when queued, and starting or pausing never notifies; use [run hooks](Hooks#run-events) for
those, or outside the TUI. Runs that finished before the TUI started do not notify. `Alt+Z` mutes the toasts as
usual. `runs.notifications` chooses which runs notify (see [Configuration](#configuration)).

---

## The runs daemon

Runs are carried out by a small background program of Coyote's own, the runs daemon. You never have to start it:
the first runs command that needs it starts it and says so once, on stderr:

```text
Started the runs daemon (pid 51234)
```

It then stays up. When you update Coyote, the daemon updates itself the next time a runs command finds it idle; while
runs are going, the command says it will wait for them, and carries on with the old daemon.

After a reboot, queued and delayed runs wait until the daemon starts again: by default that is the next runs command
you type. Runs that were going when the machine went down show as `killed`, with `interrupted by daemon restart` at
the end of their log. A group that was running starts its queued runs again; a group you had paused stays paused.

### Starting at login

To have the daemon start when you log in, so queued and scheduled runs carry on after a reboot without you typing a
runs command, install it as a login item:

```sh
coyote runs install-daemon     # or: coyote --install-daemon
coyote runs uninstall-daemon   # or: coyote --uninstall-daemon
```

Nothing is installed unless you ask: the daemon never adds itself. The item is per user and needs no administrator
rights:

| System  | What `install-daemon` adds                                                                                         |
|---------|--------------------------------------------------------------------------------------------------------------------|
| macOS   | A launchd agent, `~/Library/LaunchAgents/com.coyote.runs.plist`, loaded with `launchctl bootstrap`                  |
| Linux   | A systemd user unit, `~/.config/systemd/user/coyote-runs.service`, enabled with `systemctl --user enable`           |
| Windows | The value `CoyoteRuns` under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, listed in Task Manager's startup apps |

The item runs `coyote --runs-daemon` from the path the output prints. That is the first `coyote` on your `PATH`
that is the running binary, such as Homebrew's `bin/coyote` rather than the versioned path behind it, so the item
keeps working after an upgrade. If `COYOTE_CACHE_DIR` is set when you install, the item sets it too, so the daemon
serves the same queue. The Windows Run value cannot carry it, so there `install-daemon` says so and the daemon
started at logon serves the default queue; set `COYOTE_CACHE_DIR` as a user environment variable to keep yours. A
binary path or `COYOTE_CACHE_DIR` that contains a line break is refused with exit `1`, and nothing is written.

Installing leaves a daemon serving your queue: the one already running, or a new one. Installing again rewrites the
item. On Linux and Windows a daemon that is already serving keeps running unchanged, and the new item applies the next
time it starts. On macOS, while that daemon has runs going, the loaded agent is left alone: the plist is rewritten
and takes effect at the next login. On Linux the unit starts at login; to start it at boot, before you log in, run
`loginctl enable-linger`. Linux needs a systemd user manager: in a container, under WSL without systemd or on another
system, `install-daemon` exits `1`, writes nothing, and says what it looked for. Start `coyote --runs-daemon` from your
own startup mechanism there.

On Windows a console window may flash briefly at logon; it closes once the daemon starts, and `install-daemon` says
so. If you turn the item off in Task Manager, installing again keeps it off and says so.

`uninstall-daemon` removes the item and never stops a daemon that has runs going: on macOS the agent stays loaded
until you log out, and on Linux the unit is disabled but the daemon keeps running. With nothing installed it prints
a note and exits `0`.

---

## Configuration

```yaml
# config.yaml
runs:
  env:
    exclude: ['*_TOKEN', '*_SECRET', '*_KEY', '*_API_KEY', '*PASSWORD*', '*_CREDENTIALS'] # the default
  notifications: all # all, failures or off
```

| Key                   | Default                  | What it does                                                                     |
|-----------------------|--------------------------|----------------------------------------------------------------------------------|
| `runs.env.exclude`    | the list above           | Name patterns (`*` matches anything) of environment variables a run does not take from the shell you submit it from. Delete a pattern to let those variables through, add one to leave more out; `[]` keeps every variable |
| `runs.notifications`  | `all`                    | Which runs notify in the TUI: `all` (every finished run, plus the queued toast for your own), `failures` (failed and killed runs only) or `off` |

Hooks for runs live in the usual `hooks:` map; see [Run events](Hooks#run-events). Only the global `hooks:` apply to
`run.*` events, and if the runs daemon stops abruptly, the changes in its last moments before the crash fire no hooks.
