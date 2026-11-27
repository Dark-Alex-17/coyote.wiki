Coyote has a full-screen terminal UI as an alternative to the line-editor [REPL](REPL). It runs the same commands,
sessions, agents and tools as the REPL; what differs is the screen: the transcript stays on screen and can be scrolled,
opened and searched, questions from tools appear in the composer's box, and the tasks a turn spawned can be
watched and cancelled while it runs.

---

# Starting the TUI

The TUI is the default shell for interactive runs: a plain `coyote` starts it when stdin and stdout are both
terminals, and the line-editor [REPL](REPL) otherwise. A run given a prompt (an argument or `-f`), `--headless` or
`--acp-server` never starts it. Choose the shell yourself in either of two ways; the command line wins over the
config:

| Where                | Value                    | Notes                                                                                     |
|----------------------|--------------------------|-------------------------------------------------------------------------------------------|
| `config.yaml`        | `ui: repl`               | `ui` takes `tui` or `repl`; unset (`null`, the default), the terminals decide             |
| Command line         | `--repl` or `--tui`      | For this run only. The two conflict with each other and with `--headless`, `--acp-server`, `-e`, `-f`, `--macro` and `--memory-migrate`; next to `--sandbox` the flag is forwarded and picks the shell inside the sandbox |

```shell
coyote          # the TUI on a terminal
coyote --repl   # the line editor, whatever the config says
```

Passing `--tui` or `--repl` together with a prompt fails with `--tui requires the interactive mode; drop the prompt`
(or the same message naming `--repl`).

Asked for by `ui: tui` or `--tui`, the TUI needs a terminal on both stdin and stdout. Without one it refuses to start
with `No TTY for TUI`; it never falls back to reading `/dev/tty`.

# Layout

From top to bottom:

* **Transcript.** Everything the session said: your lines, the model's replies rendered as markdown, notices, and one
  row per tool call, background job and spawned agent. A row can be opened to show the output its call printed (the
  last lines of it; the [transcript view](#transcript-view) shows all of it). The todo panel (`Ctrl+X`) sits beside
  the transcript on a wide terminal and takes its place on a narrow one. A list longer than the panel scrolls:
  `Alt+PageUp` and `Alt+PageDown` move it a page, and the mouse wheel over it a line; its top border then reads
  `(+N above)` and its bottom border `(+N below)` for the lines out of view.
  A command's table (`.list skills`, for one) is drawn to fit the transcript's width: a long cell wraps inside its
  column. A table keeps the width it was drawn at when the terminal is resized later.
  A session resumed at launch (`-s <name>`), or with `.session <name>` or `.agent <name> <session>`, shows its whole
  history, as the REPL prints it: each of your lines, each reply and each saved tool call as rows like the live
  ones, the compressed part first under a divider of its own, and `--- previous conversation ---` under the last.
  However long the history, only the rows on screen are laid out, so it opens quickly; scrolling up reaches the very
  first message. `.redraw session` says the transcript already shows the history rather than adding it again.
  Until the first line is sent the transcript shows the welcome: a large "COYOTE" wordmark in block letters, six rows
  tall, centred, and under it one faded line with the version (`v<version>`) and nothing else; the model, agent and
  session are already in the footer. The wordmark is drawn in a gradient across the theme's orange and red accents.
  Once the screen is up the letters build in from the left, then a bright band sweeps across them, and the wordmark
  settles; after that nothing redraws until something changes. A key, a paste or a click settles it at once, a
  resize does not, and under `NO_COLOR` the letters are plain and still. Under 54 columns the small five-row
  "coyote" wordmark stands in, with its own sweep, and a terminal too narrow or short even for that shows the version
  line alone.
* **Rule.** A horizontal line under the transcript, so its last line never reads as part of the row below.
* **Status row.** While a turn runs: a turning braille frame, then `Working . <time> . <tool>` while a tool runs,
  `Thinking for <time>`, or `<activity> . <time>` (`Working . <time>` when nothing more specific is going on),
  followed by `Esc to interrupt` unless a question, the key help or the tasks pop-up is up. The frame turns every
  100 ms; `<time>` is how long the turn has run, or for `Thinking for`, how long the model has been reasoning.
  Running tool, job, agent and node rows, and running tasks in the tasks pop-up, show the same frame before
  `running` and how long they have run.
  Elapsed times, here and on tool, job, agent and node rows, in the tasks pop-up and in the transcript view, count
  whole seconds: `42s`, `1m 3s`, `2h 36m 5s`.
  While the TUI shuts down the row reads `Leaving...`. Between turns it names the key help key and the chords of tasks
  (the roster), the thread picker and the todo panel: `? = keys  Alt+T = tasks  Alt+S = threads  Ctrl+X = todo`. With
  text in the composer or a popup open, where `?` types instead, it drops the first part:
  `Alt+T = tasks  Alt+S = threads  Ctrl+X = todo`. It stays blank between
  turns while a question, the key help or the tasks pop-up is up.
* **Bottom pane.** The composer, between a rule above and a rule below, with a band above it for whatever is open:
  the queued lines, the command palette, history search or the rewind picker. A question from a tool or agent takes
  the composer's place inside the same rules, as a [prompt modal](#prompt-modal), until it is answered.
  Whenever Coyote is waiting on you (on boot, once a turn ends however it ends, after an auto-continue pause, and
  while a question is up) the composer's rules, or the question's, take the theme's blue accent and the top rule ends
  in `your turn`. Once you send, the rules go back to the plain bold separator; typing while a turn runs draws them
  in a softer blue with no label. Under `NO_COLOR` the label still shows and the rules stay plain bold.
  The top rule starts with the context label, what the REPL prompt shows before the model: the agent and the session
  joined by ` > `, then `/role` and ` @rag` when they are active (for example `architect > coyote-tui`). On a narrow
  terminal it loses its start behind `...` before it would reach `your turn`.
  Entering or leaving an agent, a role, a session or a RAG adds a divider across the transcript that says so, such as
  `left session coyote-tui saved` or `entered agent sisyphus`; it takes the place of the session-saved line. Leaving
  a context also clears the transcript to a fresh screen under that divider. What came before is still in the
  transcript view (`Ctrl+T`) and in the session. Saving the session under another name (`.save session <name>`) is not
  a leave: the conversation stays on screen under a `session temp saved as <name>` divider.
* **Footer.** The active agent or role, the model, the session (or `no session`), `agents <n>` and `jobs <n>`, with
  the REPL's usage line (tokens, cost, reasoning level) on the right. On a narrow terminal the left side is cut short
  first.

The mouse wheel scrolls the transcript, or the todo panel when the pointer is over it, or the transcript view or the
key help when one is open, and moves the highlight in the tasks pop-up. A left click on a tool, job or agent row
opens or closes it.

The TUI always takes the mouse. Dragging over the transcript, or over a thread in the transcript view, selects text,
highlighted as you go; dragging to the top or bottom edge scrolls the view and carries the selection on. A
double-click selects a word and a triple-click a line. When you let go the selection is copied, without the indent
or fold arrow a row adds in front of its text and with a line the view wrapped joined back into one. `Esc` or any
other key clears the selection; an `Esc` with nothing else to do only clears it.

To select with the terminal instead, hold `Shift` while dragging (`Option` in iTerm2): the terminal then handles the
drag itself, as if the TUI did not take the mouse.

A copy over SSH or inside tmux goes through an OSC 52 request (see below), which the terminal has to allow: in iTerm2
turn on "Applications in terminal may access clipboard", and in tmux set `set-clipboard on`.

`Alt+C` copies the whole output of the focused tool, job or agent row, escapes stripped, or with no row focused that
of the newest open row. It goes to the system clipboard, or, where there is none (over SSH, say), to the terminal
through an OSC 52 request. An OSC 52 request carries at most the last 75,000 bytes of text (100,000 once encoded),
since many terminals drop more, and it starts at a whole line. `.copy` copies the last reply the same way.
Once the copy is done, a notice says where it went and how many lines it took, whether only the last lines fit the
terminal's request, and whether the oldest part of a long output was already dropped.

# Keys

Which keys apply depends on what has the keyboard. `?` on an empty composer, or the `.keys` command, opens the
[key help](#key-help), which lists them on screen.

* **Anywhere:** whatever is on screen, the transcript view included.
* **Transcript:** everywhere but the transcript view, the key help and the tasks pop-up, under a prompt modal too, so
  you can scroll back to reread what a question is about.
* **Confirm**, **Text field** and **List:** a prompt modal is up. Text field covers input and password questions and
  the field a select opens for "Other (custom)"; List covers selects and checkboxes.
* **Composer:** no modal is up.
* **Popup:** the command palette, history search or rewind picker is open over the composer.
* **Roster:** the tasks pop-up (the roster) is open; it takes every key but the Anywhere ones.
* **Vim insert** and **Vim mode:** `keybindings: vi`. Vim insert mode uses the Composer keys; Vim mode adds its
  letters on top of them.
* **Transcript view**, **Transcript view find** and **Thread picker:** the transcript view is open; it takes every key
  but the Anywhere ones.
* **Key help:** the key help is open; it takes every key but the Anywhere ones.
* **Todo pop-up:** the todo pop-up (`Alt+X`) is open over the main screen: the goal and every item, wrapped whole,
  scrolled by the keys below or the wheel. It takes every key but the Anywhere ones. The wheel over the todo panel
  scrolls the panel.

Letters in a chord match with or without Shift (`Ctrl+C` and `Ctrl+Shift+C` are the same key).

The TUI binds no function keys: terminal multiplexers such as tmux and zellij claim them, so the panels open on
`Ctrl` and `Alt` chords instead. On macOS, `Alt` chords need the terminal to send Option as Meta: in Terminal.app turn
on "Use Option as Meta key" (Settings, Profiles, Keyboard); in iTerm2 set Left Option to "Esc+" (Settings, Profiles,
Keys).

| Context       | Keys                              | Action                                                                                                         |
|---------------|-----------------------------------|----------------------------------------------------------------------------------------------------------------|
| Anywhere      | `Ctrl+Z`                          | Suspend Coyote to the shell (Unix); `fg` brings it back                                                        |
| Anywhere      | `Ctrl+L`                          | Clear and repaint the screen                                                                                   |
| Transcript    | `Ctrl+X`                          | Show or hide the todo panel                                                                                    |
| Transcript    | `PageUp`, `PageDown`              | Scroll the transcript a page                                                                                   |
| Transcript    | `Alt+PageUp`, `Alt+PageDown`      | Scroll the todo panel a page while it is open; with it hidden, the transcript                                  |
| Transcript    | `Shift+Up`, `Shift+Down`          | Scroll the transcript a line                                                                                   |
| Transcript    | `End`                             | Jump back to the bottom, when scrolled away from it                                                            |
| Transcript    | `Alt+C`                           | Copy the focused tool row's whole output, or the newest open row's, to the clipboard                           |
| Transcript    | `Alt+M`                           | Show diagrams, charts and math as their source, or drawn again                                                 |
| Confirm       | `y`                               | Answer yes                                                                                                     |
| Confirm       | `n`                               | Answer no                                                                                                      |
| Confirm       | `a`                               | Answer yes for this session (a question from a tool only): the same question from that tool is not asked again; for a guarded tool it covers only that exact command or path, and anything different asks again |
| Confirm       | `Enter`                           | Give the question's default answer                                                                             |
| Confirm       | `Esc`                             | Cancel the question; the command that asked it may carry on                                                    |
| Confirm       | `Ctrl+C`                          | Cancel the question and stop the command that asked it                                                         |
| Text field    | `Enter`                           | Send the text                                                                                                  |
| Text field    | `Esc`                             | Cancel the question; the command that asked it may carry on                                                    |
| Text field    | `Ctrl+C`                          | Cancel the question and stop the command that asked it                                                         |
| Text field    | `Ctrl+U`                          | Cut from the cursor to the start of the field                                                                  |
| Text field    | `Ctrl+_`, `Ctrl+/`, `Ctrl+7`, `Ctrl+Shift+-` | Undo                                                                                                           |
| List          | `Up`, `k`                         | Move the cursor up                                                                                             |
| List          | `Down`, `j`                       | Move the cursor down                                                                                           |
| List          | `Space`                           | Tick or untick the row under the cursor (checkbox)                                                             |
| List          | `1-9`                             | Choose that row outright (select)                                                                              |
| List          | `Enter`                           | Choose the row under the cursor (select) or send the ticked rows (checkbox)                                    |
| List          | `Esc`                             | Cancel the question; the command that asked it may carry on                                                    |
| List          | `Ctrl+C`                          | Cancel the question and stop the command that asked it                                                         |
| Composer      | `Enter`                           | Send the line; during a turn, queue it; on an empty composer with a focused row, open or close that row        |
| Composer      | `Shift+Enter`, `Alt+Enter`, `Ctrl+J` | Insert a line break                                                                                         |
| Composer      | `Up`, `Down`, `Ctrl+P`, `Ctrl+N`  | Walk the input history, while the composer holds one line                                                      |
| Composer      | `Alt+Up`                          | Take the newest queued line back into the composer                                                             |
| Composer      | `Ctrl+Up`, `Ctrl+Down`            | Focus the previous or next transcript row                                                                      |
| Composer      | `Shift+G`                         | Jump back to the bottom, when scrolled away from it and the composer is empty                                  |
| Composer      | `Esc`                             | Interrupt the running turn and send the held lines next; else clear the row focus; two within a second on an empty composer (under vi bindings, from Vim mode) open the rewind picker when there is an exchange to go back to |
| Composer      | `Ctrl+C`                          | Interrupt the running turn and drop the held lines; else clear the composer; on an empty composer, quit                                |
| Composer      | `Ctrl+D`                          | Quit on an empty composer; otherwise delete forward                                                            |
| Composer      | `Ctrl+U`                          | Cut from the cursor to the start of its line; at the start of a line, join it to the line above               |
| Composer      | `Ctrl+_`, `Ctrl+/`, `Ctrl+7`, `Ctrl+Shift+-` | Undo                                                                                                           |
| Composer      | `Ctrl+O`                          | Edit the composer text in your editor (not during a turn)                                                      |
| Composer      | `Ctrl+V`, `Alt+V`                 | Attach the image on the clipboard as an `[Image #N]` placeholder; text on the clipboard is pasted as text      |
| Composer      | `Ctrl+R`                          | Search the input history                                                                                       |
| Composer      | `Ctrl+T`                          | Open the transcript view                                                                                       |
| Composer      | `Alt+T`                           | Open the tasks pop-up (the roster)                                                                             |
| Composer      | `Alt+S`                           | Open the thread picker over the main screen                                                                    |
| Composer      | `Alt+X`                           | Open the todo list in a pop-up; a click on the todo panel's title does the same                                |
| Composer      | `?`                               | Open the key help, on an empty composer with no popup open (Vim mode too)                                      |
| Popup         | `Up`, `Shift+Tab`                 | Move the highlight up                                                                                          |
| Popup         | `Down`, `Tab`                     | Move the highlight down                                                                                        |
| Popup         | `Enter`                           | Take the highlighted row                                                                                       |
| Popup         | `Backspace`                       | Delete the last character of the history search filter                                                        |
| Popup         | `Esc`, `Ctrl+C`, `Ctrl+D`         | Close it                                                                                                       |
| Roster        | `Up`, `k`, `Shift+Tab`            | Move the highlight up                                                                                          |
| Roster        | `Down`, `j`, `Tab`                | Move the highlight down                                                                                        |
| Roster        | `Right`, `l`                      | Unfold the highlighted task, or go to its first child when it is open                                          |
| Roster        | `Left`, `h`                       | Fold the highlighted task, or go to its parent when it is folded or has no children                            |
| Roster        | `Space`                           | Fold or unfold the highlighted task                                                                            |
| Roster        | `x`                               | Cancel the highlighted task while it runs                                                                      |
| Roster        | `o`                               | Show the highlighted task in the transcript view                                                               |
| Roster        | `t`, `Alt+S`                      | Pick a thread to show in the transcript view                                                                   |
| Roster        | `Enter`                           | Answer the highlighted question                                                                                |
| Roster        | `Ctrl+T`                          | Open the transcript view                                                                                       |
| Roster        | `Esc`, `Ctrl+C`, `Ctrl+D`, `Alt+T` | Close the tasks pop-up                                                                                        |
| Vim insert    | `Esc`                             | Switch to Vim mode                                                                                             |
| Vim mode      | `h`, `l`                          | Move left or right                                                                                             |
| Vim mode      | `j`, `k`                          | Move down or up                                                                                                |
| Vim mode      | `w`, `b`                          | Move a word forward or back                                                                                    |
| Vim mode      | `0`, `$`                          | Move to the start or end of the line                                                                           |
| Vim mode      | `x`                               | Delete the character under the cursor                                                                          |
| Vim mode      | `d`                               | Pressed twice, delete the line                                                                                 |
| Vim mode      | `i`                               | Switch to Vim insert mode                                                                                      |
| Vim mode      | `a`                               | Switch to Vim insert mode after the cursor                                                                     |
| Vim mode      | `A`                               | Switch to Vim insert mode at the end of the line                                                               |
| Transcript view | `j`, `Down`                     | Scroll down a line                                                                                             |
| Transcript view | `k`, `Up`                       | Scroll up a line                                                                                               |
| Transcript view | `Space`, `PageDown`             | Scroll down a page                                                                                             |
| Transcript view | `PageUp`                        | Scroll up a page                                                                                               |
| Transcript view | `g`, `Home`                     | Go to the top                                                                                                  |
| Transcript view | `G`, `End`                      | Go to the end                                                                                                  |
| Transcript view | `/`                             | Open the find field                                                                                            |
| Transcript view | `n`                             | Go to the next match                                                                                           |
| Transcript view | `N`                             | Go to the previous match                                                                                       |
| Transcript view | `Tab`                           | Open the thread picker                                                                                         |
| Transcript view | `Ctrl+Up`, `Ctrl+Down`          | In a child's thread, focus the previous or next tool or node row                                               |
| Transcript view | `Enter`                         | In a child's thread, open or close the focused row                                                             |
| Transcript view | `Alt+C`                         | In a child's thread, copy the focused row's whole output to the clipboard                                      |
| Transcript view | `q`, `Esc`, `Ctrl+C`, `Ctrl+D`, `Ctrl+T` | Close the transcript view                                                                             |
| Transcript view find | `Enter`                    | Search for the text and close the field, keeping the text for `n` and `N`                                     |
| Transcript view find | `Backspace`                | Delete the last character                                                                                      |
| Transcript view find | `Esc`, `Ctrl+C`            | Close the field without searching                                                                              |
| Thread picker | `Up`, `k`                         | Move the highlight up                                                                                          |
| Thread picker | `Down`, `j`                       | Move the highlight down                                                                                        |
| Thread picker | `Right`, `l`                      | Unfold the highlighted thread, or go to its first child when it is open                                        |
| Thread picker | `Left`, `h`                       | Fold the highlighted thread, or go to its parent when it is folded or has no children                          |
| Thread picker | `Space`                           | Fold or unfold the highlighted thread                                                                          |
| Thread picker | `Enter`, `o`                      | Show the highlighted thread, at any depth                                                                      |
| Thread picker | `Esc`, `Tab`, `q`, `Ctrl+C`, `Ctrl+D` | Close the picker and go back to the screen it was opened from                                              |
| Todo pop-up   | `Down`, `j`                       | Scroll down a line                                                                                             |
| Todo pop-up   | `Up`, `k`                         | Scroll up a line                                                                                               |
| Todo pop-up   | `PageDown`, `PageUp`              | Scroll a page                                                                                                  |
| Todo pop-up   | `Home`, `End`                     | Go to the top or the end                                                                                       |
| Todo pop-up   | `q`, `Esc`, `Ctrl+C`, `Ctrl+D`, `Alt+X` | Close the pop-up and go back                                                                             |
| Key help      | `Down`, `j`                       | Scroll down a line                                                                                             |
| Key help      | `Up`, `k`                         | Scroll up a line                                                                                               |
| Key help      | `PageDown`                        | Scroll down a page                                                                                             |
| Key help      | `PageUp`                          | Scroll up a page                                                                                               |
| Key help      | `?`, `q`, `Esc`, `Ctrl+C`, `Ctrl+D` | Close the key help                                                                                           |

`Shift+Enter` needs a terminal that reports Shift on Enter. Where it arrives as a plain Enter, use `Alt+Enter` or
`Ctrl+J` for a line break.

## Key help

`?` on an empty composer, or `.keys` (spelled with the active command prefix, so `/keys` under `command_prefix:
slash`), opens the key help in a pop-up over the transcript, with the composer and the footer still in view: every
binding, grouped by where it applies, with what it does.
`j`, `k`, the arrows and the mouse wheel scroll it, `PageUp` and `PageDown` a page, and `?`, `q`, `Esc`, `Ctrl+C` or
`Ctrl+D` close it. `.keys` belongs to the TUI: the REPL does not know it, and the command palette does not list it. A
macro named `keys` wins over it: with one enabled, `.keys` runs the macro (and the palette lists it as a macro), while
`?` still opens the key help. A question that arrives while the help is open closes it. Only a line that is the
command alone opens the help; `.keys foo` or a draft of more than one line is sent as typed. The status row points
to it between turns with `? = keys`. `.keys` is kept in the session's
input history, so `Up` brings it back, but it is never written to the history file the REPL shares.

# Composer

The composer takes a prompt or a REPL command, exactly as the REPL prompt does, and shares the REPL's input history
file (when `save_shell_history` is on). It sits between two horizontal rules, wraps a long line at word boundaries
(a word longer than the row breaks across rows) and grows with its text up to 8 rows. It keeps the vi or emacs
bindings set by `keybindings`; under vi bindings it starts in Vim insert mode and shows `NORMAL` in Vim mode. Pasted
text goes in as typed, line breaks included.

Images attach as they do in the [REPL](REPL#pasting-images). `Ctrl+V` or `Alt+V` reads the system clipboard and puts
an `[Image #N]` placeholder at the cursor for each image on it; the image is sent where its placeholder stands. A
dragged or pasted image path, and `.file`, work as in the REPL too. `Backspace` right after a placeholder, or `Delete`
right before one, removes the whole placeholder, and its image is not sent; a number with no pasted image behind it
is edited as plain text. On a model without vision support the paste is refused between turns; during a turn it is
taken, and the send refuses it. The placeholders last for one line: sending it, `Ctrl+C` or recalling a history entry
drops them. A line with placeholders is not [queued](#queued-input) during a turn: it stays in the composer with a
notice, and `Enter` sends it once the turn has ended.

## Editing keys

Keys the [keys table](#keys) does not take go to the text area, in the composer and in a question's text field
alike. The key help lists them, with the table's `Ctrl+U` and undo keys, under "Composer and text field editing":

* `Left`, `Right`, `Ctrl+F`: move a character; `Ctrl+Left`, `Ctrl+Right`, `Alt+B`, `Alt+F`: move a word.
* `Up`, `Down`, `Ctrl+P`, `Ctrl+N`: move a line in a multi-line draft; `Alt+[`, `Alt+]`, `Alt+P`, `Alt+N`: move a
  paragraph.
* `Home`, `End`, `Ctrl+E`: start or end of the line; `Alt+<`, `Alt+>`: start or end of the draft.
* `Tab`: indent with spaces, except on a command line, where it is the palette's.
* `Backspace`, `Delete`: delete before or under the cursor; `Ctrl+D` deletes forward too when the composer has text.
* `Ctrl+W`, `Alt+Backspace`: cut the word before the cursor; `Alt+D`, `Alt+Delete`: cut the word after it;
  `Ctrl+K`: cut to the end of the line; `Ctrl+U`: cut to the start of the line, or at its start join it to the line
  above; `Ctrl+Y`: paste what was last cut.
* `Ctrl+_`, `Ctrl+/`: undo. Most terminals send the same byte for both, and for `Ctrl+7`, which undoes too. A terminal
  speaking the kitty keyboard protocol reports `Ctrl+_` as `Ctrl+Shift+-`, which undoes as well; `Ctrl+-` alone does not.
* `Shift+Left`, `Shift+Right`: select text to type over or delete.

`Ctrl+X` opens the todo panel rather than cutting a selection, in the composer and in a question's text field alike,
so a selection cannot be cut: use `Ctrl+K` then `Ctrl+Y` to kill and yank. `Ctrl+A`, `Ctrl+B`, `Ctrl+H` and
`Ctrl+M` also reach the text area, but terminal multiplexers take the first two and terminals send the last two for
`Backspace` and `Enter`, so the key help leaves them out.

## Queued input

`Enter` during a turn does not wait: the line is held and listed in a `pending: <n>` strip above the composer. A held
prompt is offered to the model at its next tool call; once the model has it, it leaves the strip and appears in the
transcript as a dim `> <text> (sent mid-turn)` line. A held command, and any prompt the model did not pick up, is
sent on its own when the turn ends. `Alt+Up` takes the newest held line back into the composer to edit (a draft
already in the composer takes its place in the queue).

A held prompt does not stop a tool that is running: it reaches the model when the tool returns. The exception is a
wait on background work: while the model is in `agent__collect`, `agent__wait`, `job__collect` or `job__wait`, a held
prompt ends the wait at once and reaches the model with it, and the agents and jobs waited on keep running for the
model to collect later. `Esc` interrupts the turn, stopping a running tool, and sends the held lines straight away
as the next turn. `Ctrl+C`, or quitting, interrupts and drops every held line with `Dropped <n> queued line(s)`.
A line typed after `Esc`, while the turn is still stopping, joins the held lines.

Not every command typed during a turn is held. Each falls in one of three classes:

* **At once**: commands that only read, and the `.edit` commands for files the next turn reads. They run straight
  away, beside the turn, on a copy of the state the turn started with, and show their output in the transcript as
  they would with no turn running. They never enter the `pending` strip. One runs at a time; another typed meanwhile
  runs after it. A reply still streaming goes on below their output, so its latest text stays in view. Esc cancels
  the one running, with the turn if one still runs, and the next typed runs in its place.
* **Next turn**: `.set` and `.reasoning`, except the `.set` keys the table queues. The setting is checked straight
  away on that copy. A bad one shows the error it would show with no turn running; a good one shows
  `<line> applies from the next turn`. When the turn ends, interrupted or not, the settings taken this way are
  applied in the order typed, before any held line runs. One that fails then shows a notice naming it. Quitting
  drops them.
* **Queued**: commands that change the agent, session, role, model, RAG, tools or conversation, or that ask
  questions while they run, and `.set` for a key that starts or stops MCP servers, asks an MCP server for its tools,
  saves the RAG or changes how lines are read. They are held like a prompt and run as a turn of their own when the
  turn ends.

A line no row names, such as a macro or a `!` shell line, is queued. With no turn running, every command runs as a
turn of its own, as it always does.

| Command              | Class     | Why it is queued                               |
|----------------------|-----------|------------------------------------------------|
| `.help`              | At once   |                                                |
| `.keys`              | At once   |                                                |
| `.threads`           | At once   |                                                |
| `.info`              | At once   |                                                |
| `.info role`         | At once   |                                                |
| `.info session`      | At once   |                                                |
| `.info rag`          | At once   |                                                |
| `.info agent`        | At once   |                                                |
| `.info tools`        | At once   |                                                |
| `.info todo`         | At once   |                                                |
| `.info mcp-server`   | At once   |                                                |
| `.edit config`       | At once   |                                                |
| `.edit mcp-config`   | At once   |                                                |
| `.edit agent-config` | At once   |                                                |
| `.edit skill`        | At once   |                                                |
| `.list`              | At once   |                                                |
| `.list roles`        | At once   |                                                |
| `.list sessions`     | At once   |                                                |
| `.list agents`       | At once   |                                                |
| `.list rags`         | At once   |                                                |
| `.list macros`       | At once   |                                                |
| `.list skills`       | At once   |                                                |
| `.list prompts`      | At once   |                                                |
| `.list tools`        | At once   |                                                |
| `.list mcp-servers`  | At once   |                                                |
| `.list bundles`      | At once   |                                                |
| `.sources rag`       | At once   |                                                |
| `.skill loaded`      | At once   |                                                |
| `.set`               | Next turn |                                                |
| `.set skills_enabled` | Queued   | starts or stops MCP servers                    |
| `.set enabled_mcp_servers` | Queued | starts or stops MCP servers                 |
| `.set mcp_server_support` | Queued | starts or stops MCP servers                  |
| `.set mcp_tools.`    | Queued    | asks the MCP server for its tools              |
| `.set rag_top_k`     | Queued    | saves the RAG                                  |
| `.set rag_reranker_model` | Queued | saves the RAG                                |
| `.set command_prefix` | Queued   | changes how lines are read                     |
| `.reasoning`         | Next turn |                                                |
| `.authenticate`      | Queued    | asks questions while it runs                   |
| `.mcp auth`          | Queued    | asks questions while it runs                   |
| `.mcp enable`        | Queued    | changes the tools the model is offered         |
| `.mcp disable`       | Queued    | changes the tools the model is offered         |
| `.tool enable`       | Queued    | changes the tools the model is offered         |
| `.tool disable`      | Queued    | changes the tools the model is offered         |
| `.model`             | Queued    | changes the model                              |
| `.prompt`            | Queued    | sends a prompt to the model                    |
| `.temp-role`         | Queued    | changes the role                               |
| `.role`              | Queued    | changes the role                               |
| `.edit role`         | Queued    | reloads the role into the conversation         |
| `.save role`         | Queued    | saves the role the turn is using               |
| `.exit role`         | Queued    | changes the role                               |
| `.session`           | Queued    | changes the session                            |
| `.empty session`     | Queued    | changes the session                            |
| `.undo`              | Queued    | changes the conversation                       |
| `.compress session`  | Queued    | changes the conversation                       |
| `.edit session`      | Queued    | changes the session                            |
| `.save session`      | Queued    | saves the session the turn is writing          |
| `.exit session`      | Queued    | changes the session                            |
| `.fork`              | Queued    | changes the session                            |
| `.agent`             | Queued    | changes the agent                              |
| `.starter`           | Queued    | sends a prompt to the model                    |
| `.exit agent`        | Queued    | changes the agent                              |
| `.clear todo`        | Queued    | changes the todo list                          |
| `.clear images`      | Queued    | changes the images the next prompt carries     |
| `.clear messages`    | Queued    | changes the conversation                       |
| `.rag`               | Queued    | changes the RAG                                |
| `.rag attach`        | Queued    | changes the RAG                                |
| `.edit rag-docs`     | Queued    | rebuilds the RAG                               |
| `.rebuild rag`       | Queued    | rebuilds the RAG                               |
| `.exit rag`          | Queued    | changes the RAG                                |
| `.macro`             | Queued    | runs commands on the live context              |
| `.macro enable`      | Queued    | changes the macros                             |
| `.macro disable`     | Queued    | changes the macros                             |
| `.skill`             | Queued    | creates the skill when it is missing           |
| `.skill load`        | Queued    | changes the loaded skills                      |
| `.skill unload`      | Queued    | changes the loaded skills                      |
| `.file`              | Queued    | sends a prompt to the model                    |
| `.continue`          | Queued    | sends a prompt to the model                    |
| `.recover`           | Queued    | changes the conversation                       |
| `.regenerate`        | Queued    | sends a prompt to the model                    |
| `.run`               | Queued    | sends a prompt to the model                    |
| `.copy`              | Queued    | copies the reply the turn is still writing     |
| `.redraw`            | Queued    | redraws the reply the turn is still writing    |
| `.redraw session`    | Queued    | redraws the session the turn is still writing  |
| `.delete`            | Queued    | asks questions while it runs                   |
| `.vault`             | Queued    | asks questions while it runs                   |
| `.vault add`         | Queued    | asks questions while it runs                   |
| `.vault get`         | Queued    | asks questions while it runs                   |
| `.vault update`      | Queued    | asks questions while it runs                   |
| `.vault delete`      | Queued    | asks questions while it runs                   |
| `.vault list`        | Queued    | asks questions while it runs                   |
| `.install`           | Queued    | asks questions while it runs                   |
| `.uninstall`         | Queued    | asks questions while it runs                   |
| `.update`            | Queued    | asks questions while it runs                   |
| `.exit`              | Queued    | ends the session                               |

## Command palette

While the composer holds a command (a line starting with the command prefix, `.` by default), the palette lists what
the REPL's Tab completion would offer for it: commands, then their arguments. `Tab` or the arrows move the
highlight, and `Enter` puts the highlighted entry into the composer. With nothing highlighted, `Enter` sends the line
as usual.

## History search

`Ctrl+R` opens a `history: ` band over the composer. Typing filters the history, the arrows move through the matches,
and `Enter` puts the highlighted entry into the composer.

## Editor

`Ctrl+O` opens the composer text in your editor (the `editor` setting, else `$VISUAL`, else `$EDITOR`) and puts the
saved text back in the composer when it exits. The `.edit` commands (`.edit config`, `.edit session`, ...) hand the
terminal to the editor the same way. The TUI leaves the screen while the editor runs and comes back when it exits,
dropping anything typed in between.

# Prompt modal

When a tool, an agent or a command needs an answer, the question takes the composer's place between its two rules,
with the key legend under the lower rule. Your draft is out of sight while the question is up and comes back once it
is answered or cancelled. The row above the question names who is asking (`<tool> asks:` for a tool, `agent: <id>` for
an agent), and questions asked while another is up wait their turn. On a terminal too short to show the whole question
with the rules, the rules give their rows to the question.

The question is drawn in the question color (see [Color](#color)). Coyote's own questions and an agent's are rendered as
markdown; a tool's question stays plain text, so every character of what you approve is on screen. Options are drawn
plain and the one under the cursor bold in the highlight color. A long option wraps under its own text, and so does
what you type in a text field.

There are five kinds:

| Kind     | Answer                                                                                                     |
|----------|------------------------------------------------------------------------------------------------------------|
| Confirm  | `y` or `n`; `Enter` gives the default (yes unless the question says otherwise); `a` answers yes for the rest of the session when a tool asks, and for a guarded tool only for that exact command or path; anything different asks again |
| Input    | A text field; a default shows as dim placeholder text and `Enter` alone accepts it                         |
| Password | A masked text field                                                                                        |
| Select   | One row per option plus, unless the question rules it out, a last `Other (custom)` row that opens a text field for an answer of your own |
| Checkbox | `Space` ticks rows, `Enter` sends the ticked ones                                                          |

`Esc` or `Ctrl+C` cancels any of them.

So that a keystroke typed for the composer cannot answer a question that appears under it:

* On a Confirm, Select or Checkbox, the hotkeys (`y`, `n`, `a`, `j`, `k`, `Space`, the digits) and `Enter` only answer
  once no key has been pressed for 1 second. The arrows move the cursor at any time.
* On an Input or Password field, or the custom field of a select, `Enter` sends the text only once the modal has been
  up for 1 second, counted from when it appeared (or from when the custom field opened). Typing does not restart that
  second.
* A question taller than the space it has is cut off with a marker, and it cannot be answered (`Enter`, `y`/`n`/`a`,
  `Space`, digits) until the terminal is tall enough to show all of it. Scrolling, moving through a list and typing
  still work, and `Esc` and `Ctrl+C` still cancel it.

Tools ask through the [prompt protocol](Custom-Tools#prompting-the-user-from-a-tool); see
[Bash Prompt Helpers](Bash-Prompt-Helpers#the-prompt-channel) for the helpers that speak it.

# Transcript rows

`Ctrl+Up` and `Ctrl+Down` move a focus through the transcript rows, and `Enter` on an empty composer opens or closes
the focused row; a left click opens or closes a row and focuses it. `Esc` clears the focus.

A tool call's row starts folded, also while the call runs: one header line, `<tool>(<args>)  <state>`, behind an
arrow pointing right. Opened, the arrow points down and the REPL's `Call <tool> {args}` line sits indented under the
header, followed by the last lines of the call's output. While a confirm question that call asked is up, its row is
held open so what you approve is on screen; once you answer, it folds back. Memory, skill and listing calls are one
line that never opens; the [transcript view](#transcript-view) still shows their output.
Background job and spawned agent rows fold the same way, behind the same arrow, with the error and their calls' output
indented under the header when open.

# Diagrams

When a reply contains a `` ```mermaid `` block, the TUI draws it as a diagram with boxes and lines: flowcharts
(`flowchart` or `graph`, in any direction), sequence diagrams, pie charts and most other Mermaid diagram kinds. The
diagram fits the width of the screen and is drawn again when you resize the terminal. If a diagram can't be drawn
(an unknown diagram kind, a mistake in it, too wide for the screen, or too big or busy), you see its text instead, with a
faded line under it saying why. While a reply is still arriving, the diagram shows as text until the block is complete.

Styling lines (`style`, `classDef`, `click`) are not drawn, so `Alt+M` switches every diagram between the drawing and
its text, and back. Selecting any part of a diagram copies its text, and the [transcript view](#transcript-view)
shows the text. The REPL shows the text as before.

## Charts

A reply's fenced `` ```chart `` block holds a small spec, in YAML or JSON, and is drawn as a chart across the
transcript's width. Tell a model about this format when you want it to draw charts. The spec's `type` is one of:

* `line`: one or more series joined by lines.
* `scatter`: the same fields as `line`, with the points left unjoined.
* `bar`: labelled bars with whole-number values.
* `sparkline`: one row of whole-number values, drawn as a compact strip.

| Field      | Types                         | Meaning                                                                         |
|------------|-------------------------------|---------------------------------------------------------------------------------|
| `type`     | all                           | `line`, `scatter`, `bar` or `sparkline`                                         |
| `title`    | all                           | Optional title over the chart                                                   |
| `height`   | all                           | Optional rows the chart takes, from 6 to 30; overrides `tui_chart_height`       |
| `x_label`  | `line`, `scatter`             | Optional label of the x axis                                                    |
| `y_label`  | `line`, `scatter`             | Optional label of the y axis                                                    |
| `x_bounds` | `line`, `scatter`             | Optional `[min, max]` of the x axis; taken from the data when left out          |
| `y_bounds` | `line`, `scatter`             | Optional `[min, max]` of the y axis; taken from the data when left out          |
| `marker`   | `line`, `scatter`             | Optional point marker: `braille` (the default), `dot` or `block`                |
| `series`   | `line`, `scatter`             | Up to 8 series, each with an optional `name` (shown in the legend) and `data`   |
| `data`     | a series, `sparkline`         | A series' points as `[x, y]` pairs, or as bare y values whose x is their index; a sparkline's whole-number values |
| `bars`     | `bar`                         | Up to 40 bars, each a `label` and a whole-number `value`                        |

```chart
type: line
title: Requests
y_label: req/s
series:
  - name: api
    data: [1, 3, 5, 8, 6]
  - name: web
    data: [[0, 2], [2, 2.5], [4, 6]]
```

```chart
{"type": "bar", "title": "Languages", "bars": [{"label": "rust", "value": 7}, {"label": "go", "value": 4}]}
```

A series holds at most 2000 points, and every value has to be a real number. A sparkline takes at most 1000 values
and shows the newest ones that fit the screen, one column each. A bar chart needs two columns per bar. A chart takes
`tui_chart_height` rows (12 by default) unless its spec gives a `height`. If a spec has a mistake in it (an unknown
type or field, no data) or doesn't fit the screen (narrower than 20 columns, or too many bars), you see the spec
instead, with a faded line under it saying why. Colors
follow the theme. Under `NO_COLOR` the series take the braille, dot, block and bar markers in turn, starting with the
marker the spec asks for, so from the fifth series on the markers repeat; the legend is always shown. A spec that
uses YAML aliases (`*name`) is shown as text.

`Alt+M` switches charts between the drawing and the spec, together with the diagrams. Selecting any part of a chart
copies its spec, and the [transcript view](#transcript-view) shows the spec. Mermaid's own `xychart-beta` and `pie`
diagrams are drawn as [diagrams](#diagrams).

## Math

LaTeX math in a reply is drawn as Unicode text, with fractions, sums with limits, matrices and cases laid out over
several rows. Display math is a formula between `$$` and `$$`, or between `\[` and `\]`, on lines of its own; it is
drawn indented under the text before it. Inline math sits between `\(` and `\)`, or between single `$` signs, and is
drawn in its sentence when it fits on one row; a formula that needs more rows stays as written.

A `$` is read as math only when it looks like math, so prices and shell variables stay text: `$5 and $10`,
`$HOME`, `$PATH/bin`. A single `$` is not an opener when a space, `(` or `{` follows it, and not a closer when a
space comes before it or a letter or digit right after it; a formula that is only a number, or only capital letters,
is text; and inline math never spans a line. Code spans, code blocks, links, images and HTML are never read for
math, and a delimiter after a backslash (`\$`) is text.

A formula is shown as written when it is longer than 4096 bytes, uses something the TUI can't lay out yet
(`align`, `gather`, `array`, `aligned`, or a root with an index such as `\sqrt[3]{x}`), would be wider than the
screen less four columns, nests braces, powers or fractions too deeply or has too many of them, or uses a command the TUI doesn't know. A
display formula shown as written gets a faded
line under it saying why.

`Alt+M` switches math between drawn and written together with diagrams and charts. Selecting any part of a drawn
formula copies it as written, delimiters included, and the [transcript view](#transcript-view) shows it as written.

# Rewind

Two presses of `Esc` within a second, on an empty composer with no turn running, open the rewind picker. It lists your
recent lines, newest first; choosing one takes that exchange and every later one out of the session, as `.undo` does
once per exchange, and puts the chosen line back in the composer to edit. The picker stops at the last macro turn or
session command (`.session`, `.agent <name>`, `.fork`, `.undo`, `.empty session` and the like) and says so with
`Rewind stops at the last macro turn` or `Rewind stops at the last session command`.

A line sent mid-turn is undone on its own: after one, `.undo` takes back that line and what followed it, keeps the
prompt and the reply up to the line, and puts the line back in the composer; the next `.undo` takes back the prompt.
The rewind picker does not list such a line, and choosing the prompt above it takes back both.

# Roster

`Alt+T` opens the tasks pop-up (the roster) over the transcript, sized like the thread picker: a `Tasks` title on its
top border and its keys, starting with `Esc = close`, on its bottom one. It holds a tree of every agent and background
job the session tracks, running or ended: a child agent sits under the agent that spawned it, at any depth, and a job
under the agent that started it, or at the top. Each row shows the task's name, its state (running, finished,
completed or failed, colored like the thread picker's and spelled out under `NO_COLOR`), when it started and how long
it has run, then its id. Running tasks come first among their siblings, then the rest, each group oldest first. The
fold arrows and keys are the thread picker's: `Right` or `l` unfolds, `Left` or `h` folds, `Space` toggles, and a
click on the arrow folds or unfolds while a click elsewhere on a row highlights it. After the tree come one row per
question a spawned agent is waiting on you to answer (`(no tasks and no questions)` when there is nothing). The rows
follow the running turn. On a narrow frame the ids lose their start, then go, then the times go, before any state is
cut.

* `x` cancels the highlighted agent or job while it runs; on an ended one it says there is nothing to cancel.
* `o` opens the highlighted task in the transcript view: an agent's own session, or a job's row in the transcript.
  Closing the transcript view brings the pop-up back with the same row highlighted, so you know you are still in it.
  `Ctrl+T` does the same for the root thread.
* `t` or `Alt+S` opens the thread picker over the tasks pop-up; closing the picker, or a thread opened from it,
  brings the tasks pop-up back the same way.
* `Enter` on a question opens it as a prompt modal; your answer is sent to the agent as its reply. A question whose
  agent has gone away is dropped from the list, and a reply to it is reported as a warning.
* `Esc` closes it. A question from a tool or agent arriving while it is open closes it too.

Interrupting a turn, with or without a session, keeps the background agents and jobs it started running; they stay
on the roster, where `x` cancels them. This differs from the [REPL](Sessions#interrupting-a-turn-with-background-work):
there, a sessionless interrupt cancels the turn's background agents and jobs at the first press, because the next
prompt carries no history of them. The roster keeps them in view, so the TUI leaves them running.

# Transcript view

`Ctrl+T` opens the transcript view over the whole screen. It starts on the root thread: the transcript with every
tool, job and agent row open on everything its calls printed. It moves like `less` (see the [keys](#keys)), `/` finds
text, and `Tab` opens the thread picker.

The thread picker is a pop-up titled `Threads` over the transcript view, three quarters of the screen wide (60 to 100
columns, less on a narrow screen), with its keys on its bottom border. It holds a tree of every sub-session of this
run, running or ended, under `main`, the root thread. Each child agent sits under the agent that spawned it, at any
depth, the way a file tree nests folders (fold arrows left out here):

```
main
  review-gauntlet  running  14:02:11  2m 3s  review-gauntlet_20261124_0a1b2c
    code-review  running  14:02:40  1m 34s  code-review_20261124_3d4e5f
      file-review  completed  14:02:52  41s  file-review_20261124_6a7b8c
  coder  completed  14:00:05  1m 58s  coder_20261124_9d0e1f
```

A row shows the agent, its state, when it was spawned, and how long it has run or ran for, then its session id. The
running threads come first among their siblings, then the rest, each group oldest first. The state is colored too:
orange while running, green once completed, red when failed, cancelled or crashed; under `NO_COLOR` the word alone
says it. On a narrow screen the session id loses its start and then goes, then the times go. A thread with children
has the tool rows' fold arrow in front of it, pointing down while it is open; a click on the arrow folds or unfolds
it, and a click elsewhere on a row highlights it. The tree opens with every thread unfolded and keeps its folds while
the transcript view stays open. A child that started in this TUI is listed before its session is on disk, and after
it finished.

`Alt+S` opens the thread picker over the main screen, and closing it goes back there; the picker always draws over
the screen it was opened from (the main screen, the transcript view or the tasks pop-up) and goes back to it, and so
does `Esc` from a thread chosen in it. The
`.threads` command (spelled with the active command prefix) does the same; both open it straight away, between turns
or while one runs, with or without a thread running. Like `.keys` it belongs to the TUI: the REPL does not know it,
the command palette does not list it, and an enabled macro named `threads` wins over it. Only the command alone
opens the picker, and it is kept in this session's history only.

Choosing a child shows its thread read-only. Its replies come from its saved session, read again each time the child
saves it, at its next checkpoint. The title shows where the thread sits in the tree, as a path from the root thread
(`Thread: main > review-gauntlet > code-review`); on a narrow screen the path loses its first steps behind `... >`.
Its tool calls show live, as they run: each is a tool row like the transcript's,
folded, with its status and time, and a call from before the TUI started shows as a folded row that says `done` with
no time. A graph agent shows a row per node it ran, in start order, with the tool calls it made under it. A node row
starts open and stays open while it runs; once it ends it folds if it made more than three calls, unless you opened or
closed it yourself. A node row's header says how many calls it made (`4 tool calls`).
`Ctrl+Up` and `Ctrl+Down` move a focus through these rows, and `Enter` or a left click opens or closes one, showing
everything the call printed; a built-in tool prints nothing as it runs, so its row opens on what it returned once the
child has saved it. An open node row shows each of its calls with its own status. Find (`/`) searches folded rows too
and opens the one a match is in; `Alt+C` copies the focused row's whole output. A call still running when its child
ends shows as failed, with why the child ended.

The transcript view keeps at most 4 MiB of output per call and 32 MiB over all calls. Past either cap the oldest
output goes first, and the call's text starts with a line saying how many bytes were not kept.

# Leaving

`Ctrl+D` on an empty composer, `Ctrl+C` on an empty composer with no turn running, or `.exit` quits. The TUI leaves
the screen cleanly and prints no transcript. When the run ends with a saved session it prints one line saying how to
pick it up again, `Session saved: <name> (resume: coyote -s <name>)` (with `-a <agent>` for an agent's session);
with no session, or one you chose not to save, it prints nothing.

| Setting            | Default | Description                                                                    |
|--------------------|---------|--------------------------------------------------------------------------------|
| `ui`               | `null`  | Which shell starts for an interactive run: `tui` or `repl`; `null` = the TUI on a terminal |
| `tui_chart_height` | `12`    | Rows a `` ```chart `` block takes, from 6 to 30; a chart's own `height` overrides it |

`Ctrl+Z` suspends Coyote on Unix: the terminal is restored, and `fg` brings the TUI back and repaints it.

# Color

The TUI takes its colors from the REPL and from the markdown `theme`, so the two look alike:

* Tool, job and agent rows use the colors of the REPL's `Call <tool> {args}` line.
* The completion popup and the typed command use the REPL's command colors.
* Every separator rule (the ones above and below the status row, the one under the composer, and the two around a
  question) is bold, white on a dark theme and black on a light one; under `NO_COLOR` it stays bold with no color.
* The key help's headings and the todo goal take the theme's heading color.
* The large welcome wordmark is a left-to-right gradient from the theme's running (orange) color to its failed (red)
  one; its build-in reveals the letters column by column and its sweep draws its band in white. The small wordmark
  is bold in the theme's heading color. The version line under either is faded.
* The status row draws what the turn is doing (`Working . <time> . <tool>`) dim in one color, the turning frame in
  front of it in the same color undimmed, and `Esc to interrupt` in another. A running row's frame takes that color
  too.
  Between turns it draws the keys (`?`, `Alt+T`, `Ctrl+X`) in one color and what they do in another.
* The queued preview's `pending: <n>` header has a color of its own, apart from the queued lines.
* A question takes the theme's heading color, the REPL's yellow when no theme gives one, and the option under the
  cursor is bold in the REPL's highlight color (light cyan); the other options keep the terminal's text color.
* The footer is drawn in a color of its own, apart from the status row.
* Open todo items have a different color from done ones.

Without a theme (`highlight: false`), fixed colors stand in. No distinction relies on bold alone. `NO_COLOR` drops the
TUI's own colors and keeps bold, dim and underline. The other appearance settings (`highlight`, `theme`, `wrap`,
`wrap_code`) apply as in the REPL.

## Surfaces

Each region of the screen sits on a background of its own, so the regions read apart. The shades are one blue-grey
hue; a light theme (`theme: light`) mirrors their lightness. The tokens, in `src/tui/theme.rs`:

| Token            | Dark      | Light     | Drawn under or as                                                       |
|------------------|-----------|-----------|-------------------------------------------------------------------------|
| `surface_base`   | `#1e2230` | `#eceff5` | The transcript, the todo panel and the rule under them; the transcript view's text |
| `surface_raised` | `#2a3042` | `#dde2ec` | The composer and its two rules, the bands above it, a question, the pop-ups |
| `surface_chrome` | `#161922` | `#f6f7fa` | The status row, the footer, the transcript view's title and hint rows   |
| `faded`          | `#9aa5bf` | `#56607a` | Text that steps back: an echoed command, a line sent mid-turn, the placeholder, hint labels, queued lines, notices |

Faded text keeps at least a 4.5:1 contrast on the base and the raised surfaces. A terminal without truecolor gets the
nearest entry of its 256-color palette for each shade. Under `NO_COLOR` no region is filled, and faded text is drawn
dim instead.

# Windows

* The TUI writes to the console through `WriteConsoleW`, so text outside the console's code page arrives intact, and
  it restores the console's modes when it leaves.
* `Ctrl+Z` does nothing; suspending is a Unix feature.
* Tools reach the prompt channel through a named pipe instead of an inherited descriptor; see
  [Bash Prompt Helpers](Bash-Prompt-Helpers#the-prompt-channel).

# Limits

* **No keyboard copy mode.** Selecting text takes the mouse (or the terminal's own Shift+drag); there is no keyboard
  way to mark a range. `Alt+C` copies a tool row's output whole, and a saved session keeps the whole conversation to
  read back later.
* **Tools that read the terminal themselves.** A tool that prompts on `/dev/tty` directly stalls under the TUI: the UI
  owns the keyboard and the screen. Tools should ask through the
  [prompt protocol](Custom-Tools#prompting-the-user-from-a-tool), and the bundled prompt helpers refuse to fall back to
  the terminal when `COYOTE_UI` is `tui`.
* **Escaped grandchildren.** On Unix, cancelling a turn kills a backtick command of `.file` together with everything
  it started, except a process that left its process group with `setsid`; such a process keeps running.
