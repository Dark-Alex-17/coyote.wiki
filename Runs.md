# Runs

A **run** is a Coyote command that you queue now and that runs later in the background, without a terminal. Add
`--run` to any normal Coyote command and, instead of answering, Coyote queues it and prints the run's id. You can
close the terminal and come back later: runs keep going, and you check on them from the command line, the
[REPL](REPL) (`.runs`) or the [TUI](TUI#runs-screen) (`Alt+R`).

Runs suit long, unattended work you would otherwise script around Coyote: reviewing pull requests as they come in,
triaging a bug backlog, or a nightly summary. Each run:

* has a numeric id that goes up and is never reused, even after the run is removed;
* belongs to a **group** (`default` unless you name one), and each group has a limit on how many of its runs go at
  once;
* runs like [`--headless`](Unattended-Mode#--headless): nothing asks you a question, and the log shows what the model
  wrote and every tool it called;
* keeps its own log, its usage (turns, tool calls, tokens and cost) and its exit code.

Only what you submit with `--run` becomes a run. Your REPL and TUI sessions and one-shot commands never do.

---

## Submitting a run

```sh
coyote --run -a reviewer "Review the open pull requests in acme/example-api"
```

```text
Queued run 57 in group default (0/1 running)
```

Everything after `--run` means what it always means: `-a`, `-m`, `-r`, `--rag`, `--macro`, `-f`, `--agent-variable`
and the prompt are stored and used when the run starts. A file given with `-f` is read when the run starts, not
when you submit it; relative paths are fine, Coyote remembers where you were. Text piped in on stdin is saved with the
run. A run needs a prompt: an argument, `-f`, or stdin.

These flags shape the run itself:

| Flag                          | What it does                                                                                     |
|-------------------------------|--------------------------------------------------------------------------------------------------|
| `--run-group NAME`            | The group to queue it in (default `default`). The group must exist; see [Groups](#groups)       |
| `--run-label TEXT`            | A free-text label, shown instead of the prompt in lists, e.g. `example-api/pr:1674`              |
| `--run-after ID[,ID...]`      | Start only after these runs succeed; if one does not, this run fails without starting           |
| `--run-delay DURATION\|TIME`  | Hold the run until then: `10m`, `2h`, `22:00` or `2026-12-15T09:00`                             |
| `--run-stashed`               | Queue it held; it starts only after `--run-enqueue`                                              |
| `--run-immediate`             | Start it now, even if its group is at its limit                                                  |
| `--run-env KEY=VALUE`         | An extra environment variable for the run (repeatable); see [The run's environment](#the-runs-environment) |
| `--run-cwd DIR`               | The directory it runs in (default: where you submit it)                                          |
| `--run-priority N`            | Higher starts first within its group (default `0`)                                               |

A fuller example, a review queued in the `reviews` group:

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
`*_CREDENTIALS`). `--run-show` lists the names it left out, so a missing variable is never a mystery. Inside a
[sandbox](Sandboxes) every variable is kept.

To give a run a secret, pass it with `--run-env`, which can fetch the value when the run starts so it is never
stored:

* `--run-env 'KEY=value'` stores the value as given.
* `--run-env 'KEY=cmd:<command>'` runs the command when the run starts and uses its output.
* `--run-env 'KEY=vault:<NAME>'` reads the secret from the [vault](Vault) when the run starts.

Run variables (`COYOTE_RUN_ID`, `COYOTE_RUN_GROUP`, `COYOTE_RUN_LABEL`) are set in every run, so your tools and
[hooks](Hooks#run-events) can tell they are inside one.

---

## Watching runs

| Flag                      | What it does                                                                                   |
|---------------------------|------------------------------------------------------------------------------------------------|
| `--list-runs`             | Every unfinished run and the last five finished ones of each group, a section per group       |
| `--list-run-groups`       | Every group with its status, limit and counts                                                  |
| `--run-show ID`           | Everything about one run: group, label, agent, model, directory, times, usage, environment names, its command, its prompt and the last lines of its log |
| `--run-log ID`            | Print the run's log; `--run-lines N` prints only the last N lines                             |
| `--run-follow ID`         | Print the log as it grows until the run ends. `Ctrl+C` stops watching; the run carries on     |
| `--run-wait [ID...]`      | Wait until these runs, or every run of `--run-group`, finish                                  |

`--list-runs` shows each run's id, status, task (its label, or the first line of its prompt), agent, start time,
and how long it has run or took. `--run-group NAME` shows one group, and `--run-all` shows every finished run
instead of the last five. Each log line starts with the time it was written, and tool calls show as
`Call <tool> <arguments>`.

`--run-wait` exits `1` if any run it waited for did not succeed, which makes it the way to block a script until a
batch is done. It needs run ids or `--run-group`; on its own it stops with an error.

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

`--json` works with `--run`, `--list-runs`, `--run-show` and `--list-run-groups`, and with the actions below.
`--run` and `--run-show` print the run's record: its id, group, label, status, exit code, agent, model, directory,
prompt, command line (`argv`), the names of its environment variables, its `--run-after` runs, the run it reruns,
priority, times (RFC 3339, UTC), usage and log path. `--list-runs --json` prints the groups and a list of those
records. The actions print one result per id. Environment variable values never appear.

```sh
# the ids of the runs still going for one label
coyote --list-runs --run-all --json \
  | jq -r '.runs[] | select(.label == "nightly" and (.status | IN("queued","running","paused"))) | .id'
```

Every runs command exits `0` when it did what you asked and `1` when an id was not found or an action was refused.
A command naming several runs still acts on the ones it can and reports each.

---

## Controlling runs

| Flag                          | What it does                                                                                 |
|-------------------------------|----------------------------------------------------------------------------------------------|
| `--run-pause ID...`           | Freeze runs where they are                                                                   |
| `--run-start ID...`           | Resume paused runs, or start queued ones now                                                 |
| `--run-kill ID...`            | Stop runs: each is asked to stop, and killed outright after 5 seconds. A queued run is simply taken off the queue |
| `--run-rerun ID...`           | Queue a fresh copy of each run, under a new id                                               |
| `--run-remove ID...`          | Delete runs and their logs; a running run must be killed first                               |
| `--run-stash ID...`           | Hold queued runs                                                                             |
| `--run-enqueue ID...`         | Release held or delayed runs                                                                 |
| `--run-clean`                 | Remove every finished run (of one group with `--run-group`)                                  |

`--run-start`, `--run-pause`, `--run-kill` and `--run-wait` also take `--run-group NAME` without ids, to act on the
whole group. On Windows a kill is immediate.

A rerun keeps the old run and its log, and records which run it reruns, so a script can count attempts.

```text
$ coyote --run-rerun 49
Queued run 61 in group reviews (rerun of 49)
$ coyote --run-remove 52
error: run 52 is running; kill it first (--run-kill 52)
```

These act straight away. Only the TUI's runs screen asks before killing or removing.

---

## Groups

Every run belongs to a group. The `default` group always exists; create others for different kinds of work, each
with its own limit:

```sh
coyote --run-group-add reviews --run-parallel 3
coyote --run-group-add nightly
coyote --run --run-group nightly -a summarizer "Summarize what changed today"
```

| Flag                                     | What it does                                                    |
|------------------------------------------|-----------------------------------------------------------------|
| `--run-group-add NAME`                   | Create a group; `--run-parallel N` sets its limit (default 1)   |
| `--run-group-remove NAME`                | Delete an empty group                                           |
| `--run-parallel N --run-group NAME`      | Change how many of the group's runs go at once                  |
| `--run-pause --run-group NAME`           | Stop the group starting new runs                                |
| `--run-start --run-group NAME`           | Let it start runs again                                         |

Groups are never created for you: queueing into a group that does not exist fails and names `--run-group-add`.
Pausing a group only stops new runs from starting. Runs already going carry on, and `--run-pause <ids>` freezes them
if you want that too.

---

## From the REPL and the TUI

`.runs` does everything the flags do, with the same output:

| Command                                          | Same as                                                          |
|--------------------------------------------------|------------------------------------------------------------------|
| `.runs submit <flags and prompt>`                | `coyote --run <flags and prompt>`                                |
| `.list runs [group]`                             | `--list-runs [--run-group group]`                                |
| `.runs groups`                                   | `--list-run-groups`                                              |
| `.runs show <id>`, `.runs log <id>`, `.runs follow <id>` | `--run-show`, `--run-log`, `--run-follow`                |
| `.runs wait`, `start`, `pause`, `kill`, `rerun`, `remove`, `stash`, `enqueue`, `clean` | the matching `--run-*` flag |
| `.runs group add NAME`, `group remove NAME`, `group parallel NAME N` | the group flags                              |
| `.runs help`                                     | Lists every `.runs` command                                      |

Each command takes `--help`, as in `.runs kill --help`, and `Tab` completes commands, flags, group names and run
ids. `.runs submit` reads the rest of the line exactly as the command line after `coyote --run`: it does not borrow
the session's agent or model, and the run starts a fresh conversation. It runs in the session's directory.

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

Runs are carried out by a small background program of Coyote's own, the runs daemon. You never start it yourself:
the first runs command that needs it starts it and says so once, on stderr:

```text
Started the runs daemon (pid 51234)
```

It then stays up. When you update Coyote, the daemon updates itself the next time a runs command finds it idle; while
runs are going, the command says it will wait for them, and carries on with the old daemon.

**Starting at login is not automatic yet.** After a reboot, queued runs wait until you next use a runs command,
which starts the daemon again. Runs that were going when the machine went down show as `killed`, with
`interrupted by daemon restart` at the end of their log. A group that was running starts its queued runs again; a
group you had paused stays paused.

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
