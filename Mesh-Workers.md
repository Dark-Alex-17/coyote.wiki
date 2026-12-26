A worker is a Coyote you leave running so that people you trust on the [Coyote Mesh](Mesh) can hand it work. Their
sessions send it tasks; the worker checks each one in plain code, with no model involved, runs it under a recipe you
wrote, and answers with the result and any files the run produced. This page covers setting a worker up, writing the
profiles it runs, granting someone work, what each kind of profile does and does not isolate, how to send a task
from your own sessions, and the limits a worker keeps.

## Overview

A few words come up throughout. A **worker** is a Coyote started with `--worker`: a mesh node with no interactive
session of its own that only runs tasks. A **task** is one request from another user's session to run a profile: a
text, a profile name, and the values for that profile's params; it gets exactly one final answer. A **profile** is a
named recipe you declare in your global config: the macro steps a task runs, the params a requester may fill in, and
whether the run is sandboxed. A **work grant** is the record that lets one user (one identity, in the protocol's
words; see [Under the hood](Mesh-Trust-Model#under-the-hood)) send you tasks, under the profiles it names and with
any limits you set for them. A **work session** is what a worker keeps between the tasks of one conversation: per
requesting user, requesting session and thread, it holds the chat session and a work area on disk, and for a
sandboxed profile the sandbox the runs happen in.

Trust, shares and work grants are three separate things. Trust lets a session talk to you, a share serves it files,
and only a work grant lets its tasks run. Coyote never infers a work grant from trust, and no model and no peer can
create, widen or remove one: only you can, with the owner verbs below.

## Quick start

This walks one task from a second machine to your worker. Both sides must already trust each other (see
[Mesh Trust Model](Mesh-Trust-Model)); here the worker's owner is you and the requester is `bob`.

1. In your global `config.yaml`, turn work on and write a profile. This one needs no `sbx`, because it runs on your
   machine:

   ```yaml
   mesh:
     worker:
       enabled: true
       default_profile: echo
       profiles:
         - name: echo
           sandbox: false
           macro:
             - "{{prompt}}"
   ```

2. Start the worker in a terminal of its own: `coyote --worker`. It prints the session hash it announces.
3. In any session on the same config dir, join the mesh and grant `bob` work:
   `.mesh on`, then `.mesh work grant bob --profiles echo`. Read the warning and answer yes.
   `.mesh work grants` now lists the grant.
4. On bob's machine, fetch the worker's status card so the session knows it takes work, then send the task:
   `.mesh people status <worker session>`, then `.mesh task send <worker session> "Say hello" --profile echo`.
5. Watch it. Bob's `.mesh task list` shows the task `sent`, then `accepted`, then `answered` once the result is
   back, and `.mesh messaging inbox` holds the replies. On your side `.mesh work queue` lists it while it is queued or
   running.

## Setting up a worker

A worker needs three things: `mesh.worker.enabled: true` and at least one profile in your global `config.yaml`, a work
grant for each person who may send tasks, and, for sandboxed profiles, Docker Sandboxes.

```yaml
mesh:
  worker:
    enabled: true
    default_profile: review
    profiles:
      - name: review
        macro:
          - ".agent coder"
          - ".model {{model}}"
          - "Review the code under {{dir}} and write your findings to review.md."
          - "{{prompt}}"
        params:
          model:
            type: str
            values: ["openai:gpt-4o", "openai:gpt-4o-mini"]
          dir:
            type: str
            path: true
            required: true
        outputs: ["review.md"]
        run_timeout_secs: 1800
```

Then start it:

```sh
coyote --worker
```

`--worker` is its own mode, like `--headless` or `--tui`, and cannot be combined with another mode. The worker runs
until you stop it (Ctrl-C or SIGTERM shut it down cleanly) and works from `work_root`. Once its node is up it prints
`Worker node up as <session hash> (identity <user hash>); SIGTERM or Ctrl-C stops it.` on stderr. Only one worker runs
per cache dir: a second one is refused while the first holds its lock. It refuses to start when
`mesh.worker.enabled` is false (the refusal names the key), when it is itself inside a sandbox, or when a profile does
not compile (see [Profiles](#profiles)).

Sandboxed profiles need `sbx` v0.45.0 or newer, installed and logged in (see [Sandboxes](Sandboxes#requirements)).
At startup the worker checks for it and, if it is missing or not set up, refuses to start and says how to install it.
The one exception is a worker whose every profile is `sandbox: false`: it needs no `sbx` and skips the check. The
sandbox runs the published Coyote image, so it must be a Coyote release that knows how to run worker tasks; a task
sent to a box whose Coyote does not fails with an error that says so. A worker never prompts, so add any provider key
it needs to the vault beforehand, from a terminal.

The worker picks up grant changes live: change a grant from any session that shares the config dir and the running
worker judges the next task against it. Profiles are read once, when the worker starts, so restart the worker after
you edit one.

The worker runs no envoy. A plain message or an ask sent to a worker stays in its inbox with no model answer, exactly
as with the envoy off; nothing model-driven runs on a worker except task runs.

The `mesh.worker` block is read from the global config only, never from a workspace config. Unknown keys are ignored,
as everywhere in the `mesh` block.

| Key                       | Type                                    | Default                           | Meaning                                                                                     |
|---------------------------|-----------------------------------------|-----------------------------------|---------------------------------------------------------------------------------------------|
| `enabled`                 | bool                                    | `false`                           | Whether `--worker` may start                                                                |
| `work_root`               | path                                    | `<cache dir>/mesh/work`           | Where work areas live                                                                       |
| `default_profile`         | string or absent                        | absent                            | The profile a task that names none runs; absent, such a task is refused `no_profile`        |
| `max_queued_per_identity` | count                                   | `4`                               | Tasks one user may have queued or running at once; `0` = unlimited                          |
| `queue_max`               | count                                   | `16`                              | Tasks queued or running across every user; `0` = unlimited                                  |
| `max_tokens_per_day`      | count                                   | `2000000`                         | Model tokens one user's tasks may use per 24 hours; `0` = unlimited                         |
| `max_cost_usd_per_day`    | number                                  | `0`                               | USD one user's tasks may cost per 24 hours; `0` = unlimited                                 |
| `run_timeout_secs`        | count                                   | `3600`                            | Seconds a run may take before it is stopped; `0` = unlimited                                |
| `artifact_retention_days` | count                                   | `7`                               | Days the files a run returned stay fetchable                                                |
| `session_ttl_days`        | count                                   | `30`                              | Days a work session is kept after its last task                                             |
| `profiles`                | list of profiles                        | `[]`                              | At most 16, each name used once; see [Profiles](#profiles)                                  |

How many runs one user may have going at once is not a config key: it is a property of the grant and of that user's
runs group (see [Limits and budgets](#limits-and-budgets)).

## Profiles

A profile is the security boundary of worker mode. Requesters only fill in its params; they never name an agent, a
model, a command or a file of yours that the profile did not already name.

| Key                | Type                                        | Default                       | Meaning                                                                                           |
|--------------------|---------------------------------------------|-------------------------------|---------------------------------------------------------------------------------------------------|
| `name`             | string, 1 to 32 characters                  | required                      | What a task names to run this profile                                                             |
| `macro`            | list of strings, not empty                  | required                      | The steps a task runs, in order                                                                   |
| `params`           | map of name to param                        | `{}`                          | The values a requester may pass; at most 8                                                        |
| `run_timeout_secs` | count                                       | worker `run_timeout_secs`     | Seconds this profile's run may take                                                               |
| `outputs`          | list of globs, relative to the session dir  | `[]`                          | The files returned to the requester after the run                                                 |
| `sandbox`          | bool                                        | `true`                        | Run in a sandbox; `false` runs on your machine, see [Isolation](#isolation)                       |
| `restartable`      | bool                                        | `false`                       | Run the task again when a worker restart interrupted it, rather than failing it                   |

### Macro steps

Each line of `macro` is one step. A line that does not start with a dot is a prompt step: its text, with any
placeholders filled in, is sent to the model as one turn. A line that starts with a dot is a command step, and only
four commands are allowed, each in one shape (see [Macro commands](#macro-commands)).

### Macro commands

- `.agent` as `.agent <name> [key=value...]`: uses that agent for the run, with its variables
- `.model` as `.model <name>`: switches to that model
- `.role` as `.role <name>`: uses that role
- `.skill` as `.skill load <name>`: loads that skill

Each `<name>` is a single word. Every other command is refused when the profile loads: `.session`, `.save`, `.mesh`,
`.set`, `.rag`, `.macro` and the rest, as are the text form of `.role` and a bare `.skill <name>`. A profile may use
`.agent` once. You do not choose the chat session: the worker resumes or creates the work session's own before the
first prompt step and saves it after the last one.

### Placeholders

Steps are parsed before any value is filled in, so a requester's text can never turn into a command. A placeholder in
a command step must be a whole word and never the command itself, and a `str` param used there may only hold a single
plain token (letters, digits and `_ . : / @ + = -`, starting with a letter, digit or `_`). In a prompt step a
param's value is inserted as text and never read as a command.

Two placeholders are built in:

| Placeholder    | Value                                                                                   |
|----------------|-----------------------------------------------------------------------------------------|
| `{{prompt}}`   | The task's text. It must be a whole prompt step on its own line                         |
| `{{work_dir}}` | The path of the work session's directory, as the run sees it                            |

Any other placeholder must name a declared param. `prompt` and `work_dir` cannot be param names.

A placeholder that fills the name of a command, as in `.agent {{x}}`, `.model {{x}}`, `.role {{x}}` or
`.skill load {{x}}`, must name a `str` param with a `values` list; otherwise the profile is refused when it loads.
A requester can therefore only ever pick an agent, model, role or skill from the names you listed, never another one
you happen to have installed. `{{work_dir}}` is a path, not a name, so it cannot name a role or a skill either: write
the name out, or pass it through a declared param.

A task may leave out a param that is not `required`. In a prompt step the missing value becomes empty text, so the
rest of the line is sent without it. A command step that names the missing param is dropped from that run, so the
run keeps what it would have had without the step: in the example above, a task that passes no `model` skips
`.model {{model}}` and runs with the `coder` agent's own model.

### Params

| Key         | Type                                     | Default  | Meaning                                                                                       |
|-------------|------------------------------------------|----------|-----------------------------------------------------------------------------------------------|
| `type`      | `str`, `uint` or `bool`                  | required | The kind of value                                                                             |
| `required`  | bool                                     | `false`  | Whether every task must pass it                                                               |
| `max_chars` | count                                    | absent   | `str` only: longest value accepted, in Unicode characters                                     |
| `values`    | 1 to 8 strings of 1 to 32 characters     | absent   | `str` only: the complete set of values accepted                                               |
| `pattern`   | regex                                    | absent   | `str` only: a regex the value must match; never sent to peers                                 |
| `path`      | bool                                     | `false`  | `str` only: the value is a relative path inside the requester's work area                     |

A param name is 1 to 32 characters. A model is only ever a requester's choice through a `str` param with a `values`
list you wrote, as `model` in the example above. A `pattern` is at most 256 characters, and a value whose match runs
too long is refused like any other bad value. A `path` value may not climb out with `..` or name a reserved
directory.

A task that passes a param the profile does not declare, leaves out a required one, or passes a bad value is
refused `invalid_params`. A task naming a profile you do not offer, or one its grant does not cover, is refused
`no_profile`.

The worker's status card tells the users you granted work which profiles they may use and what params each takes, so
their sessions can check a task before sending it. The card never says what a profile does, and never carries a
`pattern`: a param with one, a `path` param, or a `str` param used in a command step is shown only as having a
pattern. A profile or param name that display cleaning would change is refused when the profile loads.

### Outputs

When a run finishes, the worker collects the files under the session directory that match the `outputs` globs, without
following symbolic links, and sends them to the requester with the answer: small ones inside the reply, larger ones as
files the requester's session may fetch for `artifact_retention_days`. The answer's text is capped at 4000 characters;
anything longer goes to a `summary.md` returned the same way. A requester that restarts loses access to the files but
keeps the text.

## Granting work

The owner verbs are the `work` group of `.mesh`. They are yours only, never tools a model can call;
`.mesh work grant`, `.mesh work revoke` and `.mesh work cancel` show what they will do and ask you to confirm first
(`--yes` skips the question), and every verb is refused with `` `Mesh is off. Run `.mesh on` first.` `` while the
mesh is off. `<user>` is a name or a user hash, as for the other `.mesh` verbs. They work from any session that
shares the worker's config dir. Each verb, with what it prints, is on [Mesh Commands](Mesh-Commands#work).

The worker prints a `[mesh:work]` notice when a task arrives, is accepted, refused or started, finishes, or is refused
because its sender hit their daily token budget. A REPL or TUI session sharing the worker's config, with
`mesh.worker.enabled` set, shows the same notices without running the worker: it checks the worker's queue every 2
seconds and announces what changed since it started. A cancelled task gets no notice. The notices name the task and
the sender's short user hash, never a grant's label or note, the task's text or its params. The matching
`mesh.task.*` hooks are on [Hooks](Hooks#mesh-events).

| Verb                                                                                                       | What it does                                                                                                  |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| `.mesh work grant <user> [--profiles a,b\|--all-profiles] [--concurrency N] [--max-queued N] [--max-tokens-per-day N] [--max-cost-usd-per-day X] [--run-timeout-secs N] [--label "text"] [--note "text"] [--yes]` | Shows the warning below, confirms, and writes the grant. Without `--profiles` it covers every profile. Run it again to change the grant |
| `.mesh work revoke <user> [--yes]`                                                                         | Confirms and removes the grant, see below                                                                     |
| `.mesh work grants [<user>]`                                                                               | Lists grants with their profiles, limits, label and note, and says when one is inert and why                  |
| `.mesh work profiles`                                                                                      | Lists the profiles: name, sandboxed or not, params, the default, and what the card shows of each              |
| `.mesh work queue [<user>]`                                                                                | Lists queued and running tasks: id, requester, profile, state and run id, then each requester's load          |
| `.mesh work cancel <task id> [--yes]`                                                                      | Confirms and cancels that task                                                                                |

The limit flags override the worker's defaults for that one user: `--max-queued` for `max_queued_per_identity`,
`--max-tokens-per-day`, `--max-cost-usd-per-day` and `--run-timeout-secs` for the keys of the same names, and
`--concurrency` for how many of their runs go at once (see [Limits and budgets](#limits-and-budgets)). `--label` and
`--note` are owner-only: they are kept in your trust file and never sent to the peer, so they never appear on the
card, in a reply or notice to the requester, or in a hook payload.

A grant is kept with your trust records in `trust.yaml`. It only works while some session of that user is trusted:
a grant for a user none of whose sessions you trust is inert, and `.mesh work grants` says so. Whether a user holds a
grant also shows on the `work:` line of `.mesh people info <user>`, and when this config takes work or a user holds a
grant, `.mesh people list` ends with a line counting the users who hold one.

Before writing a grant, Coyote tells you in plain words what you are agreeing to:

> Their sessions, whatever model drives them and however it was prompted, will have their instructions run on this machine under the profiles this grant covers, inside whatever isolation those profiles give.

The person you grant work to is not the one who sends the tasks: their session is, including any text it was talked
into following that the person never saw. Assume that anything their session could be talked into asking for, it
will one day ask for. When the grant covers a profile with `sandbox: false`, a second, stronger warning says
that such a profile runs directly on this machine, with your user's access to files, network and credentials, and no
sandbox at all. The exact texts are on [Mesh Trust Model](Mesh-Trust-Model#the-grant-warnings).

You can grant work to your own user, so your other sessions can hand tasks to your worker. The warning is shown just
the same: your own sessions are model-driven too.

### When a grant goes away

| What you do                                                                          | The grant                                                                                                      |
|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| `.mesh work revoke <user>`                                                           | Removed                                                                                                        |
| `.mesh access revoke user <who>`                                                     | Removed with the trust                                                                                         |
| `.mesh access block user <who>` or `.mesh access forget user <who>`                  | Removed                                                                                                        |
| `.mesh access revoke session <who>`                                                  | Kept; it is inert while no session of that user is trusted, and works again once one is                        |

Once the grant is gone the worker takes in no new task from that user. Removing it does not end the tasks of theirs
that are already queued or running: `.mesh work queue <user>` lists them and `.mesh work cancel <task id>` stops one,
which answers the requester `failed` / `cancelled`.

See [revoke, block, unblock, forget](Mesh-Trust-Model#revoke-block-unblock-forget) for what those verbs do to trust.

## Isolation

What a task can reach depends on the kind of profile it runs. In both kinds the run does not inherit the worker's
environment: it gets only a search path, a home directory, the route to your provider key and its own Coyote
directories. In both kinds the run has no mesh tools (`mesh__*`), none of your memory and no RAG. A run never waits
for a human: a `user__*` tool call is denied rather than answered, the run ends there, and the question it tried to
ask goes into the answer's text for the requester.

Some tools are approved without asking anyone. When a profile's macro starts an agent that has a graph, or an agent
whose `auto_confirm` variable is set to any value, that agent's guarded tools (shell commands, file writes, git) run
as if you had said yes. Several built-in agents set `auto_confirm` by default. Any other tool that asks for
confirmation is denied and the run ends. Check the agents your profiles start: in a sandboxed run those tools act
inside the box, but in a `sandbox: false` run they act as you, on your machine.

A task whose profile is of the other kind than the one its thread's work session was created with gets a fresh work
session (the `accepted` reply says `session: "fresh"`): sandbox state and host state are never mixed.

### Sandboxed profiles

This is the default (`sandbox: true`). Each work session gets its own Docker Sandbox, named `coyote-work-<24 hex>`,
created on its first task and reused for the next ones in that thread; it is removed when the work session expires or
is evicted. The `coyote-work-` prefix keeps the worker away from your own sandboxes.

What is isolated:

- The run is in a separate virtual machine. The only directory it shares with your machine is the work session's
  directory under `work_root`, which is also its working directory.
- The Coyote config inside is a rewritten `config.yaml` plus your agents, roles, functions and skills, nothing else:
  no mesh identity, no trust list or work grants, no sessions and no history. The mesh is off inside the box.

What is not isolated:

- The work session's directory is a live two-way bind: what the run writes there appears on your machine at once,
  and later tasks in the same thread see it.
- The run can do whatever your agents, roles, functions and skills can do inside the box.
- The box reaches your model provider through the sandbox proxy, so a run can call the provider directly. The token
  and cost counts the worker charges to a user are therefore advisory against a hostile run: they hold for a run that
  behaves, not for one that sets out to spend.

### Profiles with `sandbox: false`

The run is a second Coyote on your own machine, running as your own operating-system user. It gets a separate state
directory for its config and cache, `<mesh cache dir>/work-state/<session key>/`, and the work session's directory as
its working directory.

What is isolated: only what Coyote itself withholds. The run uses its own config and cache directories, not yours,
gets the trimmed environment, has no mesh, memory or RAG tools, and has its `user__*` questions denied, as above.

What is not isolated: everything else. There is no filesystem, network or credential isolation: the run can read and
write anything your user can, including your home directory, your keys and other users' work areas, and reach
anything your machine can. Any tool the profile's agent or role has that does not stop to ask, a shell tool included,
runs on your machine with nobody watching, and so do the guarded tools of a graph agent or an agent with
`auto_confirm` set, as above. Token and cost counts are advisory here too. This is what the second grant warning is
about:

> At least one profile this grant covers has sandbox: false: its tasks run directly on this machine, with your user's access to files, network and credentials, and no sandbox at all.

Use `sandbox: false` only for profiles that need no tools, or for people you would hand a shell.

## Sending tasks

Any of your sessions can send tasks, in the REPL, the TUI, headless or over ACP. The requester verbs are the `task`
group of `.mesh`; each, with what it prints, is on [Mesh Commands](Mesh-Commands#task):

| Verb                                                                                                                                     | What it does                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| `.mesh task send <session> "text" [--profile <name>] [--param key=value] [--file <path>] [--expires-in <secs>] [--thread <id>] [--yes]` | Sends a task; when the worker's card describes the profile, the params are checked first |
| `.mesh task cancel <task id> [--yes]`                                                                                                    | Asks the worker to stop that task                                                |
| `.mesh task list`                                                                                                                        | Lists the tasks this session sent: id, worker, profile, state and the last notice |

`send` and `cancel` show where the message goes and ask first; `--yes` skips the question. `--param` and `--file` may
be given more than once. Without `--profile` the worker runs its `default_profile`.
`--expires-in` is how many seconds from now you still want a run started; a task that waits longer is answered
`failed` / `expired` without running. `--thread` continues an earlier task's thread, so the run resumes that work
session. `--file` attaches a file; the worker fetches it before the run and puts it under `inputs/<task id>/` in the
work session's directory.

A model sends tasks with the `mesh__send` tool:

| Kind             | Parameters                                                                                                                                        |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `kind: "task"`   | `message` is the task's text, at most 4000 characters. Optional: `profile` (a string of at most 32 characters), `params` (an object of string, integer or boolean values, at most 8 keys), `expires_in_secs` (an integer, 1 or more). No `in_reply_to` |
| `kind: "cancel"` | `in_reply_to` is required: the task's message id. `message` is optional and defaults to `cancel`                                                   |

`mesh__collect` on a task's id returns `status: pending` with `disposition: accepted` while the task is queued or
running, then the final reply, with any files the run returned staged as file parts.

A session only sends a task to a session whose last status card lists `work`; what it has seen is not kept across a
restart, and `.mesh people status <session>` fetches the card again. A cancel is a request: the worker removes a
queued task or stops a running one within 30 seconds and answers `failed` / `cancelled`, but a cancel that arrives
after the run finished still gets the `answered` reply.

Sending a task tells the worker's owner everything in it: the text, the params and every attached file. They may read
and keep it, and what comes back is a peer's output like any other message.

## Task states and failure reasons

A worker answers a task it took in with `accepted` first, then with exactly one final reply. `accepted` keeps the task
open on your side and carries `session`, `fresh` or `resumed`, and sometimes an advisory `queue_position`. The final
reply is one of `answered` (the run finished; the text stands on its own, with any files attached), `failed` (the
task was taken in but its run did not finish, or never started), `refused` (for example `no_profile` or
`invalid_params`), or `budget_exhausted` (one of the user's limits is spent; the reply says when to retry).

A worker that does not accept work from you, because work is off or you hold no grant, answers the way any session
answers a kind of message it does not know, and does not say which of the two it was.

`.mesh task list` shows each task in one of five states: `sent` (not accepted yet), `accepted` (queued or running;
the result is still to come), `escalated` (the reply said the worker's side asked its user), `answered`, and `failed`
(the final reply was `failed`, `refused` or `budget_exhausted`). Only a `sent` or `accepted` task can be cancelled.

A `failed` reply names one reason:

| Reason        | Meaning                                                                                        |
|---------------|------------------------------------------------------------------------------------------------|
| `run_timeout` | The run took longer than its timeout and was stopped                                           |
| `cancelled`   | The requester or the owner cancelled it                                                        |
| `truncated`   | The task's text arrived cut short on the store-and-forward path, so it was not run             |
| `undecodable` | Part of the task's text could not be decoded, so it was not run                                |
| `expired`     | The task's expiry passed before any run of it started                                          |
| `interrupted` | A worker restart interrupted the run and it was not run again                                  |
| `error`       | Anything else; the text says what happened                                                     |

`expired` always means no run of the task ever started. A run that started and was cut off by a restart is
`interrupted`, even if the task has expired since; a `restartable` profile runs it again instead, unless it has
expired.

## Limits and budgets

A worker keeps every limit per requesting user, separate from the envoy's hourly limits; the hourly message limit
still counts every task and cancel as a message. Token and cost budgets are counted over 24 hours.

| Limit                                  | Default    | Set with                                                       | `0` means |
|----------------------------------------|------------|----------------------------------------------------------------|-----------|
| Runs going at once                     | 1          | `--concurrency N` on `.mesh work grant`, then the runs tools   | unlimited |
| Tasks queued or running                | 4          | `max_queued_per_identity`, `--max-queued N`                    | unlimited |
| Tasks queued or running, every user    | 16         | `queue_max`                                                    | unlimited |
| Model tokens per 24 hours              | 2000000    | `max_tokens_per_day`, `--max-tokens-per-day N`                 | unlimited |
| USD per 24 hours                       | 0          | `max_cost_usd_per_day`, `--max-cost-usd-per-day X`             | unlimited |
| Run time in seconds                    | 3600       | `run_timeout_secs` (worker or profile), `--run-timeout-secs N` | unlimited |

Every task run is a [run](Runs), visible and killable in `coyote runs`, `.runs` and the runs screen. The worker puts
each requesting user's runs in one runs group, `work-<short user hash>`. A run's label is `work:<profile>` and the
requester's short user hash; the task's text never appears in the runs list.

The group's parallel limit is how many of that user's runs go at once. The worker sets it once, when it creates the
group: to the grant's `--concurrency` value, or 1 when the grant has none; `0` means unlimited. After that the runs
tools own it: change it with `coyote runs group parallel work-<short user hash> N` or on the runs screen (see
[Groups](Runs#groups)), and the worker leaves it alone, except that running `.mesh work grant` again with
`--concurrency` sets it to the new value. A re-grant without `--concurrency` leaves the group's limit as it is.
`.mesh work queue` shows each requester's limit in its `run limit` column, `unlimited` for `0`.
