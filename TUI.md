Coyote has a full-screen terminal UI, the TUI, as well as the line-editor [REPL](REPL). Both run the same commands,
sessions, agents and tools. What the TUI adds is a screen to work in: the conversation stays on screen where you can
scroll back through it and search it, questions from tools pop up in place of the input box, and you can watch and
cancel the agents and jobs a turn starts while it runs.

![Typing a prompt in the TUI and watching the reply stream in](./images/tui/hero.gif)

---

# Starting the TUI

Run `coyote` in a terminal and the TUI starts. When stdin or stdout is not a terminal (when you pipe into Coyote, for
example) you get the REPL instead. Runs that are not interactive never start the TUI: a run given a prompt (as an
argument or with `-f`), `--headless` and `--acp-server`.

Everything the TUI does works the same in the REPL, for anyone who prefers the original AIChat look or a line-based
prompt, so which one you use comes down to personal preference. If you'd rather use the REPL, or want to pick the shell
for one run, you have two options. The command line wins over the config:

| Where                | Value                    | Notes                                                                                     |
|----------------------|--------------------------|-------------------------------------------------------------------------------------------|
| `config.yaml`        | `ui: repl`               | `ui` takes `tui` or `repl`. Left unset (`null`, the default), Coyote starts the TUI on a terminal and the REPL otherwise |
| Command line         | `--repl` or `--tui`      | For this run only. They can't be combined with each other, or with `--headless`, `--acp-server`, `-e`, `-f`, `--macro` or `--memory-migrate`. Next to `--sandbox`, the flag picks the shell inside the sandbox |

```shell
coyote          # the TUI on a terminal
coyote --repl   # the REPL, whatever the config says
```

Passing `--tui` or `--repl` together with a prompt fails with `--tui requires the interactive mode; drop the prompt`
(or the same message naming `--repl`). If you ask for the TUI (`ui: tui` or `--tui`) and stdin or stdout is not a
terminal, it refuses to start with `No TTY for TUI`.

# Layout

From top to bottom, the screen has five parts:

* **Transcript.** The conversation: your lines, the model's replies rendered as markdown, notices, and one row for
  each tool call, background job and agent. You can open a row to see what it printed (see
  [Transcript rows](#transcript-rows)). Before you send your first line, the transcript shows a large COYOTE wordmark
  and the version; the model, agent and session are in the footer.
  Your own prompts sit on a lightly tinted row with a blue bar at their left (a `>` when color is off), so they are easy
  to find when you scroll back.
* **Rule.** A horizontal line under the transcript.
* **Status row.** While a turn runs, a spinner and what Coyote is doing: `Working . <time> . <tool>` while a tool
  runs, `Thinking for <time>` while the model reasons, and `Esc to interrupt`. Times here, on rows and in the
  transcript view count whole seconds: `42s`, `1m 3s`, `2h 36m 5s`. Between turns the row lists the keys for the
  panels, `? = keys  Alt+T = tasks  Alt+S = threads  Alt+R = runs  Alt+X = todo  Alt+M = mesh  Alt+O = manage`, and
  with text in the composer (where `?` just types a question mark) it leaves out the first one:
  `Alt+T = tasks  Alt+S = threads  Alt+R = runs  Alt+X = todo  Alt+M = mesh  Alt+O = manage`. On a narrow terminal
  the panel keys drop off whole from the right, so 80 columns leave out `Alt+M = mesh` and `Alt+O = manage` while
  `? = keys` is listed. After `Alt+O` it lists the letter of each [pop-up](#pop-ups) instead, and while the
  [mesh screen](#mesh-screen) is open it reads `Alt+M = close mesh  ? = keys  Alt+A = notifications`. While Coyote
  shuts down it reads `Leaving...`.
* **Composer.** The box you type in. A band above it shows whatever is open: your [queued lines](#queued-input), the
  [command palette](#command-palette), [history search](#history-search) or the [rewind](#rewind) picker. When a tool
  or an agent asks you something, the [question](#prompt-modal) takes the composer's place until you answer it.
  Whenever Coyote is waiting on you, the composer's border turns blue and reads `your turn`. The top border also
  shows where you are, like the REPL prompt does: the agent and the session joined by ` > `, then `/role` and ` @rag`
  when they are active (for example `architect > coyote-tui`).
* **Footer.** The active agent or role, the model, the session (or `no session`), `agents <n>` and `jobs <n>`, and on
  the right the REPL's usage line (tokens, cost, reasoning level). Unread [notifications](#notifications) add
  `notifications`, a dot and their count. While any [run](Runs) is running, paused or queued, a `runs` field counts
  them by status, each count with the status's symbol from the [runs screen](#runs-screen).

![The main screen: a tool row, a reply with a table, the status row, the composer and the footer](./images/tui/main-screen.png)

A few more things show up in the transcript:

* **The todo panel.** `Ctrl+X` shows or hides the todo list beside the transcript (in its place on a narrow
  terminal). `Alt+PageUp` and `Alt+PageDown`, or the mouse wheel over it, scroll a long list, and its borders say how
  many lines are out of view (`(+N above)`, `(+N below)`). `Alt+X`, or a click on the panel's title, opens the whole
  list in a pop-up.

  Sub-todos are indented under their parent, with an arrow before each parent. A folded parent shows how many items it
  hides, as `(+N)`. Each item starts with `[ ]` when open and `[x]` when done. An item the model removed is dimmed and
  struck through with a `[-]` marker. In the pop-up, `j` and `k` move a highlight, `h`, `l` and `Space` fold and unfold,
  and `Enter` on a removed item opens a box with the reason, titled `Removed`, or `Removed with todo N` for a sub-todo
  removed with its parent. The hint row shows `Enter why removed` only while a removed item is highlighted. The panel
  shows folds but has no fold keys, and shows removed items without their reason.
* **Command output.** A command's table (`.list skills`, for example) is fitted to the width of the transcript, with
  long cells wrapped inside their column.
* **Resumed sessions.** A session you resume (`-s <name>`, `.session <name>` or `.agent <name> <session>`) shows its
  whole history, the way the REPL prints it, with `--- previous conversation ---` under it. `.redraw session` just
  tells you the history is already on screen.
* **Dividers.** Entering or leaving an agent, a role, a session or a RAG adds a line across the transcript that says
  so, such as `entered agent sisyphus` or `left session coyote-tui saved`. Leaving also clears the screen; what came
  before is still in the [transcript view](#transcript-view) (`Ctrl+T`) and in the session. Saving the session under
  another name (`.save session <name>`) does not count as leaving: the conversation stays on screen under a
  `session temp saved as <name>` line.

![The todo panel opening beside the transcript, then the whole list in a pop-up](./images/tui/todo.gif)

## Mouse and copying

The mouse wheel scrolls whatever is under the pointer or open on top: the transcript, the todo panel, the transcript
view, the key help or a question too tall for the screen. In the tasks pop-up it moves the highlight. A left click on
a tool, job or agent row opens or closes it.

To copy text, drag over it. When you let go, the selection is copied to the clipboard. A double-click selects a word
and a triple-click a line, and dragging to the top or bottom edge scrolls as you go. The copy leaves out the fold
arrows and indents of rows and the bar in front of your own lines, and joins lines that were only wrapped to fit the
screen. `Esc` or any other key clears the selection. To use your terminal's own selection instead, hold `Shift` while
you drag (`Option` in iTerm2).

Dragging over your draft in the composer selects it the same way and copies it when you let go; a plain click just
moves the cursor there. The selection stays highlighted, and `Alt+C` copies it again, as it copies a selection made
with `Shift+Left` and `Shift+Right`. `Esc` or a click anywhere outside the composer clears it.

`Alt+C` copies the whole output of the focused tool, job or agent row (or, with no row focused, of the newest open
row), unless text is selected in the composer, and `.copy` copies the last reply. A notice tells you where the copy
went and how many lines it took.

Over SSH or inside tmux there is no system clipboard to write to, so Coyote asks your terminal to do the copy (an
"OSC 52" request). Your terminal has to allow this: in iTerm2 turn on "Applications in terminal may access
clipboard", and in tmux set `set-clipboard on`. Terminals limit how much they accept, so Coyote sends at most the last
75,000 bytes, starting at a whole line, and the notice says when only the end of the text fit.

# Keys

Which keys work depends on what is on screen. Press `?` on an empty composer, or run `.keys`, to see them all in the
[key help](#key-help).

The first column of the table says when a key applies:

* **Anywhere:** always, whatever is open.
* **Transcript:** on the main screen, even while a question is up, so you can scroll back to reread what it is about.
  While a question is too tall for the screen, its own paging keys (`PageUp`, `PageDown`, `Shift+Up`, `Shift+Down`)
  scroll the question instead. `Ctrl+D` and `Ctrl+U` scroll it half a page too, unless the question has a text field,
  where they edit the field.
* **Confirm**, **Text field** and **List:** while a [question](#prompt-modal) is up. Text field covers typed and
  password answers, and the field a select opens for "Other (custom)"; List covers selects and checkboxes.
* **Composer:** on the main screen with no question up.
* **Popup:** the command palette, history search or rewind picker is open.
* **Roster:** the [tasks pop-up](#tasks-pop-up) is open.
* **Vim insert** and **Vim mode:** with `keybindings: vi`. Vim insert mode uses the Composer keys, and Vim mode adds
  its letters on top.
* **Transcript view**, **Transcript view find** and **Thread picker:** the [transcript view](#transcript-view) is open.
* **Key help** and **Todo pop-up:** that pop-up is open.
* **Notifications** and **Opened notification:** the [notifications](#notifications) list is open, or one
  notification is open from it.
* **Leader:** the key right after `Alt+O`, which picks a [pop-up](#pop-ups).
* **Pop-ups:** one of the [pop-ups](#pop-ups) is open, or a form, dialog or the Sign in pop-up over it. One row covers
  every pop-up, so where a key does something different in each, the row names the pop-up in brackets. A pop-up only
  offers the keys that act on what is highlighted; its details pane lists them.
  The [mesh screen](#mesh-screen) is a pop-up too; its own keys are listed in its section.
* **Runs screen:** the [runs screen](#runs-screen) is open.

While a pop-up or the transcript view is open, only its own keys and the Anywhere keys work.

Letters in a chord work with or without Shift (`Ctrl+C` and `Ctrl+Shift+C` are the same key). There are no
function-key bindings, since terminal multiplexers such as tmux and zellij take those keys. On macOS, the `Alt` chords
need your terminal to send Option as Meta: in Terminal.app turn on "Use Option as Meta key" (Settings, Profiles,
Keyboard), and in iTerm2 set Left Option to "Esc+" (Settings, Profiles, Keys).

| Context       | Keys                              | Action                                                                                                         |
|---------------|-----------------------------------|----------------------------------------------------------------------------------------------------------------|
| Anywhere      | `Ctrl+Z`                          | Suspend Coyote to the shell (not on Windows); `fg` brings it back                                              |
| Anywhere      | `Ctrl+L`                          | Clear and redraw the screen                                                                                    |
| Transcript    | `Ctrl+X`                          | Show or hide the todo panel                                                                                    |
| Transcript    | `PageUp`, `PageDown`              | Scroll the transcript a page, unless a question too tall for the screen is up                                  |
| Transcript    | `Alt+PageUp`, `Alt+PageDown`      | Scroll the todo panel a page while it is shown; otherwise the transcript                                       |
| Transcript    | `Shift+Up`, `Shift+Down`          | Scroll the transcript a line, unless a question too tall for the screen is up                                  |
| Transcript    | `End`                             | Jump back to the bottom, when scrolled away from it                                                            |
| Transcript    | `Alt+C`                           | Copy the focused row's whole output, or the newest open row's, to the clipboard                                |
| Transcript    | `Alt+U`                           | Show diagrams, charts and math as their source text, or drawn again                                            |
| Confirm       | `y`                               | Answer yes                                                                                                     |
| Confirm       | `n`                               | Answer no                                                                                                      |
| Confirm       | `a`                               | Answer yes for this session (a question from a tool only): that tool does not ask the same question again; for a guarded tool it covers only that exact command or path, and anything different asks again |
| Confirm       | `Enter`                           | Give the question's default answer                                                                             |
| Confirm       | `Esc`                             | Cancel the question; the command that asked it may carry on                                                    |
| Confirm       | `Ctrl+C`                          | Cancel the question and stop the command that asked it                                                         |
| Confirm       | `PageUp`, `PageDown`              | Scroll a question too tall for the screen a page                                                               |
| Confirm       | `Up`, `Down`, `Shift+Up`, `Shift+Down` | Scroll a question too tall for the screen a line                                                          |
| Confirm       | `Ctrl+D`, `Ctrl+U`                | Scroll a question too tall for the screen half a page down or up                                               |
| Confirm       | `Ctrl+T`                          | Read a question too tall for the screen, full screen                                                           |
| Text field    | `Enter`                           | Send the text                                                                                                  |
| Text field    | `Esc`                             | Cancel the question; the command that asked it may carry on                                                    |
| Text field    | `Ctrl+C`                          | Cancel the question and stop the command that asked it                                                         |
| Text field    | `Ctrl+U`                          | Cut from the cursor to the start of the field                                                                  |
| Text field    | `Ctrl+_`, `Ctrl+/`, `Ctrl+7`, `Ctrl+Shift+-` | Undo                                                                                                           |
| Text field    | `PageUp`, `PageDown`              | Scroll a question too tall for the screen a page                                                               |
| Text field    | `Shift+Up`, `Shift+Down`          | Scroll a question too tall for the screen a line                                                               |
| Text field    | `Ctrl+T`                          | Read a question too tall for the screen, full screen                                                           |
| List          | `Up`, `k`                         | Move the cursor up                                                                                             |
| List          | `Down`, `j`                       | Move the cursor down                                                                                           |
| List          | `Space`                           | Tick or untick the row under the cursor (checkbox)                                                             |
| List          | `1-9`                             | Choose that row straight away (select)                                                                         |
| List          | `Enter`                           | Choose the row under the cursor (select) or send the ticked rows (checkbox)                                    |
| List          | `Esc`                             | Cancel the question; the command that asked it may carry on                                                    |
| List          | `Ctrl+C`                          | Cancel the question and stop the command that asked it                                                         |
| List          | `PageUp`, `PageDown`              | Scroll a question too tall for the screen a page                                                               |
| List          | `Shift+Up`, `Shift+Down`          | Scroll a question too tall for the screen a line                                                               |
| List          | `Ctrl+D`, `Ctrl+U`                | Scroll a question too tall for the screen half a page down or up                                               |
| List          | `Ctrl+T`                          | Read a question too tall for the screen, full screen                                                           |
| Composer      | `Enter`                           | Send the line; during a turn, queue it; on an empty composer with a focused row, open or close that row        |
| Composer      | `Shift+Enter`, `Alt+Enter`, `Ctrl+J` | Insert a line break                                                                                         |
| Composer      | `Up`, `Down`, `Ctrl+P`, `Ctrl+N`  | Walk the input history on one line, and from a longer draft's first or last line                               |
| Composer      | `Alt+Up`                          | Take the newest queued line back into the composer                                                             |
| Composer      | `Ctrl+Up`, `Ctrl+Down`            | Focus the previous or next transcript row                                                                      |
| Composer      | `Esc`                             | Interrupt the running turn and send your queued lines next; with no turn running, cancel a running command or clear the row focus. Pressed twice within a second on an empty composer (from Vim mode under vi bindings), open the rewind picker |
| Composer      | `Ctrl+C`                          | Interrupt the running turn and drop your queued lines; otherwise clear the composer; on an empty composer, quit |
| Composer      | `Ctrl+D`                          | Quit on an empty composer; otherwise delete forward                                                            |
| Composer      | `Ctrl+U`                          | Cut from the cursor to the start of its line; at the start of a line, join it to the line above               |
| Composer      | `Ctrl+_`, `Ctrl+/`, `Ctrl+7`, `Ctrl+Shift+-` | Undo                                                                                                           |
| Composer      | `Ctrl+O`                          | Edit the composer text in your editor                                                        |
| Composer      | `Alt+C`                           | Copy the text selected in the composer, ahead of any tool output                                               |
| Composer      | `Ctrl+V`, `Alt+V`                 | Attach the image on the clipboard as an `[Image #N]` placeholder; text on the clipboard is pasted as text      |
| Composer      | `Ctrl+R`                          | Search the input history                                                                                       |
| Composer      | `Ctrl+T`                          | Open the transcript view                                                                                       |
| Composer      | `Alt+T`                           | Open the tasks pop-up                                                                                          |
| Composer      | `Alt+A`                           | Open the [notifications](#notifications) list                                                                  |
| Composer      | `Alt+Z`                           | Mute or unmute notification toasts                                                                             |
| Composer      | `Alt+S`                           | Open the thread picker over the main screen                                                                    |
| Composer      | `Alt+R`                           | Show or hide the [runs screen](#runs-screen)                                                                   |
| Composer      | `Alt+X`                           | Open the todo list in a pop-up; a click on the todo panel's title does the same                                |
| Composer      | `Alt+M`                           | Show or hide the [mesh screen](#mesh-screen)                                                                   |
| Composer      | `Alt+O`                           | Open a [pop-up](#pop-ups): its letter next, or `Alt+O` again for the one opened last                           |
| Composer      | `?`                               | Open the key help, on an empty composer with no popup open (Vim mode too)                                      |
| Popup         | `Up`, `Shift+Tab`                 | Move the highlight up                                                                                          |
| Popup         | `Down`, `Tab`                     | Move the highlight down                                                                                        |
| Popup         | `Enter`                           | Take the highlighted row                                                                                       |
| Popup         | `Backspace`                       | Delete the last character of the history search filter                                                        |
| Popup         | `Esc`, `Ctrl+C`, `Ctrl+D`         | Close it                                                                                                       |
| Popup         | `Alt+O`                           | Open a [pop-up](#pop-ups), from the command palette: its letter next, or `Alt+O` again for the one opened last |
| Roster        | `Up`, `k`, `Shift+Tab`            | Move the highlight up                                                                                          |
| Roster        | `Down`, `j`, `Tab`                | Move the highlight down                                                                                        |
| Roster        | `Ctrl+D`, `Ctrl+U`                | Move the highlight half a page down or up                                                                      |
| Roster        | `Right`, `l`                      | Unfold the highlighted task, or go to its first child when it is open                                          |
| Roster        | `Left`, `h`                       | Fold the highlighted task, or go to its parent when it is folded or has no children                            |
| Roster        | `Space`                           | Fold or unfold the highlighted task                                                                            |
| Roster        | `x`                               | Cancel the highlighted task while it runs                                                                      |
| Roster        | `o`                               | Show the highlighted task in the transcript view                                                               |
| Roster        | `t`, `Alt+S`                      | Pick a thread to show in the transcript view                                                                   |
| Roster        | `Enter`                           | Answer the highlighted question                                                                                |
| Roster        | `Ctrl+T`                          | Open the transcript view                                                                                       |
| Roster        | `q`, `Alt+Q`, `Esc`, `Ctrl+C`, `Alt+T` | Close the tasks pop-up                                                                                    |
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
| Transcript view | `Ctrl+D`, `Ctrl+U`              | Scroll half a page down or up                                                                                  |
| Transcript view | `g`, `Home`                     | Go to the top                                                                                                  |
| Transcript view | `G`, `End`                      | Go to the end                                                                                                  |
| Transcript view | `/`                             | Open the find field                                                                                            |
| Transcript view | `n`                             | Go to the next match                                                                                           |
| Transcript view | `N`                             | Go to the previous match                                                                                       |
| Transcript view | `Tab`                           | Open the thread picker, unless the view shows a question                                                       |
| Transcript view | `Ctrl+Up`, `Ctrl+Down`          | In a child's thread, focus the previous or next tool or node row                                               |
| Transcript view | `Enter`                         | In a child's thread, open or close the focused row                                                             |
| Transcript view | `Alt+C`                         | In a child's thread, copy the focused row's whole output to the clipboard                                      |
| Transcript view | `q`, `Alt+Q`, `Esc`, `Ctrl+C`, `Ctrl+T` | Close the transcript view                                                                               |
| Transcript view find | `Enter`                    | Search for the text and close the field, keeping the text for `n` and `N`                                     |
| Transcript view find | `Backspace`                | Delete the last character                                                                                      |
| Transcript view find | `Esc`, `Ctrl+C`            | Close the field without searching                                                                              |
| Thread picker | `Up`, `k`                         | Move the highlight up                                                                                          |
| Thread picker | `Down`, `j`                       | Move the highlight down                                                                                        |
| Thread picker | `Ctrl+D`, `Ctrl+U`                | Move the highlight half a page down or up                                                                      |
| Thread picker | `Right`, `l`                      | Unfold the highlighted thread, or go to its first child when it is open                                        |
| Thread picker | `Left`, `h`                       | Fold the highlighted thread, or go to its parent when it is folded or has no children                          |
| Thread picker | `Space`                           | Fold or unfold the highlighted thread                                                                          |
| Thread picker | `Enter`, `o`                      | Show the highlighted thread, at any depth                                                                      |
| Thread picker | `Esc`, `Tab`, `q`, `Alt+Q`, `Ctrl+C` | Close the picker and go back to the screen it was opened from                                           |
| Todo pop-up   | `Down`, `j`, `Up`, `k`            | Move the highlight                                                                                             |
| Todo pop-up   | `Right`, `l`                      | Unfold the highlighted todo, or go to its first sub-todo when it is open                                       |
| Todo pop-up   | `Left`, `h`                       | Fold the highlighted todo, or go to its parent when it is folded or has no sub-todos                           |
| Todo pop-up   | `Space`                           | Fold or unfold the highlighted todo                                                                            |
| Todo pop-up   | `Enter`                           | Show why the highlighted todo was removed; `Esc` closes the box                                                |
| Todo pop-up   | `PageDown`, `PageUp`              | Scroll a page, leaving the highlight where it is                                                               |
| Todo pop-up   | `Ctrl+D`, `Ctrl+U`                | Scroll half a page down or up                                                                                  |
| Todo pop-up   | `Home`, `End`                     | Go to the top or the end                                                                                       |
| Todo pop-up   | `q`, `Alt+Q`, `Esc`, `Ctrl+C`, `Alt+X` | Close the pop-up and go back                                                                              |
| Notifications | `Down`, `j`, `Up`, `k`            | Move the selection                                                                                             |
| Notifications | `PageDown`, `PageUp`              | Move the selection a page                                                                                      |
| Notifications | `Enter`                           | Open the selected notification                                                                                 |
| Notifications | `d`                               | Dismiss the selected notification                                                                              |
| Notifications | `D`                               | Dismiss every notification                                                                                     |
| Notifications | `q`, `Alt+Q`, `Esc`, `Ctrl+C`, `Alt+A` | Close the list and go back                                                                                |
| Opened notification | `Down`, `j`, `Up`, `k`      | Scroll a line, or move the selection while the list beside it has the focus                                   |
| Opened notification | `PageDown`, `PageUp`        | Scroll a page, or move the selection a page while the list has the focus                                       |
| Opened notification | `c`                         | Put the notification's command in the composer, without running it                                            |
| Opened notification | `d`                         | Dismiss the notification                                                                                       |
| Opened notification | `D`                         | Dismiss every notification                                                                                     |
| Opened notification | `Tab`, `h`, `Left`          | Give the focus to the list, when the notification is beside it                                                 |
| Opened notification | `Enter`, `l`, `Right`       | Give the focus back to the notification beside the list                                                        |
| Opened notification | `q`, `Alt+Q`, `Esc`, `Ctrl+C` | Close the notification and go back to the list                                                               |
| Runs screen   | `j`, `k`, `Up`, `Down`            | Move the highlight, or scroll the full log                                                                     |
| Runs screen   | `Tab`, `Shift+Tab`                | Move to the next or previous pane                                                                              |
| Runs screen   | `Enter`                           | Open the full log of the run, or select the group                                                              |
| Runs screen   | `Space`                           | Open the actions menu for the highlighted run or group                                                         |
| Runs screen   | `p`, `s`                          | Pause (freeze), or start or resume, the run or group                                                           |
| Runs screen   | `x`, `d`                          | Kill or remove the run or group, after a confirm                                                               |
| Runs screen   | `r`                               | Rerun the run under a fresh id                                                                                 |
| Runs screen   | `i`                               | Show the run's details, or its log again                                                                       |
| Runs screen   | `S`, `e`                          | Stash or enqueue a waiting run                                                                                 |
| Runs screen   | `Ctrl+N`, `Ctrl+P`                | Scroll the log or details a line                                                                               |
| Runs screen   | `PgUp`, `PgDn`                    | Scroll the log or details a page                                                                               |
| Runs screen   | `+`, `-`                          | Raise or lower the parallel limit of the group                                                                 |
| Runs screen   | `a`                               | Show every finished run, or the last five of each group                                                        |
| Runs screen   | `/`                               | Filter the runs by label, prompt or agent                                                                      |
| Runs screen   | `f`, `End`                        | Follow the log again                                                                                           |
| Runs screen   | `n`                               | Open the submit box to queue a run; in a confirm, cancel                                                       |
| Runs screen   | `c`                               | In the menu or a confirm, put the action's `.runs` command in the composer                                     |
| Runs screen   | `y`                               | In a confirm, do it                                                                                            |
| Runs screen   | `?`                               | Show the key help                                                                                              |
| Runs screen   | `Esc`, `q`                        | Back out of the confirm, menu, filter or full log, else close the screen                                       |
| Runs screen   | `Ctrl+C`, `Alt+R`                 | Close the runs screen                                                                                          |
| Key help      | `Down`, `j`                       | Scroll down a line                                                                                             |
| Key help      | `Up`, `k`                         | Scroll up a line                                                                                               |
| Key help      | `PageDown`                        | Scroll down a page                                                                                             |
| Key help      | `PageUp`                          | Scroll up a page                                                                                               |
| Key help      | `Ctrl+D`, `Ctrl+U`                | Scroll half a page down or up                                                                                  |
| Key help      | `?`, `q`, `Alt+Q`, `Esc`, `Ctrl+C` | Close the key help                                                                                            |
| Leader        | `a`                               | Open the Agents pop-up                                                                                         |
| Leader        | `s`                               | Open the Sessions pop-up                                                                                       |
| Leader        | `o`                               | Open the Models pop-up                                                                                         |
| Leader        | `r`                               | Open the Roles pop-up                                                                                          |
| Leader        | `g`                               | Open the RAGs pop-up                                                                                           |
| Leader        | `t`                               | Open the Tools pop-up                                                                                          |
| Leader        | `k`                               | Open the Skills pop-up                                                                                         |
| Leader        | `m`                               | Open the MCP servers pop-up                                                                                    |
| Leader        | `v`                               | Open the Vault pop-up                                                                                          |
| Leader        | `c`                               | Open the Clients pop-up                                                                                        |
| Leader        | `e`                               | Open the mesh screen                                                                                           |
| Leader        | `Alt+O`                           | Open the pop-up opened last                                                                                    |
| Leader        | `Esc`                             | Cancel; any other key cancels too                                                                              |
| Pop-ups       | `j`, `k`, `Up`, `Down`            | Move the highlight, or scroll the details; in a dialog, choose; in a filter or field, `j` and `k` are typed    |
| Pop-ups       | `PageUp`, `PageDown`              | Move the highlight or scroll the details a page                                                                |
| Pop-ups       | `Left`, `Right`                   | Go back to the list, or into the details; in a form, change the choice in a select field                       |
| Pop-ups       | `Tab`, `Shift+Tab`                | Go to the next or previous pane or field                                                                       |
| Pop-ups       | `Enter`                           | Open the highlighted row, or run the highlighted action: use the model, role or RAG (Models, Roles, RAGs), open the session (Sessions), start the agent (Agents), load or unload the skill (Skills); in a dialog, confirm the choice or resume the saved session; sign in with the pasted code (Sign in) |
| Pop-ups       | `Space`                           | Turn the highlighted row on or off, where it has a switch: the tool (Tools), the skill (Skills)                |
| Pop-ups       | `/`                               | Filter the list                                                                                                |
| Pop-ups       | `c`                               | Put the highlighted action's command in the composer, without running it                                      |
| Pop-ups       | `r`                               | Load a pop-up that failed to load again; reveal or hide the secret (Vault)                                     |
| Pop-ups       | `?`                               | Show the key help, outside a filter or field                                                                   |
| Pop-ups       | `Alt+M`                           | Close the mesh screen, or open it in place of another pop-up                                                   |
| Pop-ups       | `Esc`                             | Clear the filter or leave the field, or else close the pop-up; cancel a form; back out of a dialog without choosing |
| Pop-ups       | `q`, `Alt+Q`                      | Close the pop-up; in a filter or field, `q` is typed                                                           |
| Pop-ups       | `Ctrl+C`                          | Close the pop-up; cancel the sign-in (Sign in)                                                                 |
| Pop-ups       | `Ctrl+S`                          | Save the form, or start the agent from its variables                                                           |
| Pop-ups       | `Delete`                          | Remove the item under the cursor from a list field of a form                                                   |
| Pop-ups       | `e`                               | Enable the server (MCP servers); edit the skill in your editor (Skills); edit the RAG's documents (RAGs)       |
| Pop-ups       | `d`                               | Disable the server (MCP servers)                                                                               |
| Pop-ups       | `a`                               | Sign in (MCP servers, Clients); put `.rag attach` in the composer (RAGs)                                       |
| Pop-ups       | `n`                               | Add a server, secret or client (MCP servers, Vault, Clients); make a skill, role or RAG (Skills, Roles, RAGs); start a named session (Sessions) |
| Pop-ups       | `E`                               | Edit `mcp.json` (MCP servers) or the running agent's config (Agents)                                           |
| Pop-ups       | `v`                               | Add the vault secret the server is missing (MCP servers)                                                       |
| Pop-ups       | `D`                               | Delete or remove the highlighted item (Skills, Vault, Clients, Roles, Sessions)                                |
| Pop-ups       | `u`                               | Update the secret (Vault)                                                                                      |
| Pop-ups       | `m`                               | Show the client's models (Clients)                                                                             |
| Pop-ups       | `x`                               | Exit the session (Roles, Sessions), stop using the RAG (RAGs) or exit the running agent (Agents)               |
| Pop-ups       | `R`                               | Rebuild the RAG (RAGs)                                                                                         |
| Pop-ups       | `s`                               | Show the sources of the last answer (RAGs); sort by name or by last change (Sessions)                          |
| Pop-ups       | `i`                               | Show the RAG's or the running agent's info (RAGs, Agents)                                                      |
| Pop-ups       | `y`                               | Copy the sign-in link (Sign in)                                                                                |
| Pop-ups       | `o`                               | Open the sign-in link in the browser again (Sign in)                                                           |
| Pop-ups       | `p`                               | Paste the code or callback URL instead of waiting for the browser (Sign in)                                    |

`Shift+Enter` needs a terminal that tells Coyote Shift was held. If yours sends a plain Enter, use `Alt+Enter` or
`Ctrl+J` for a line break.

## Key help

`?` on an empty composer, or `.keys`, opens the key help: every key, grouped by where it applies, with what it does.
It opens over the transcript, with the composer and footer still in view. Scroll it with `j`, `k`, the arrows,
`PageUp`, `PageDown`, `Ctrl+D`, `Ctrl+U` or the mouse wheel, and close it with `?`, `q`, `Esc` or `Ctrl+C`.

![The key help, open above the composer and the footer](./images/tui/help.png)

`.keys` follows your command prefix (it is `/keys` under `command_prefix: slash`). It only works in the TUI, and
only on its own: `.keys` with anything after it is handled like any other line. If you have a macro named `keys`
enabled, `.keys` runs the macro instead, and `?` still opens the key help.

## Command hints

A command whose job a TUI screen also does ends its output with one dim tip naming the key for that screen. After
`.info todo` it reads `Tip: Alt+X opens the todo pop-up.` The tip only points: the command does what it always did.
After a `.mesh` command with arguments, such as `.mesh status`, it reads `Tip: Alt+M opens the mesh screen.`; a bare
`.mesh` opens the [mesh screen](#mesh-screen) itself.
It shows on every successful run, the empty list included, and not when the command fails. It is drawn on screen
only; the REPL never prints it and the model never sees it. Set `tui_command_hints: false` (or run
`.set tui_command_hints false`) to hide it.

# Composer

The composer takes a prompt or a REPL command, just like the REPL prompt, and shares the REPL's input history (when
`save_shell_history` is on). It sits between two horizontal rules, wraps long lines at word boundaries and grows with
your text up to 8 rows. It uses the vi or emacs bindings set by `keybindings`; under vi bindings it starts in Vim
insert mode and shows `NORMAL` in Vim mode. Pasted text goes in as typed, line breaks included.

![A draft over several lines, with Ctrl+J for each line break](./images/tui/multiline.gif)

The composer colors the markdown in your draft: inline code, bold, italic, headings, list markers, links, and the text
inside a `` ``` `` code block. It uses the same colors as the transcript when you have a markdown theme, and fixed
colors when you don't. The marks themselves (backticks, `**`, `#`, `-`) stay where you typed them, just dimmed, so
what you see is exactly what is sent and the cursor moves over them as usual. A line that starts with a command keeps
the command colors, and an image placeholder keeps its blue. Turning off `highlight` does not turn this off; set
`tui_composer_markdown: false` to do that. Under `NO_COLOR` it is off too.

A line you send keeps the same markdown colors in the transcript, marks and all, so your prompt reads there as it did
while you typed it. That is always on: `tui_composer_markdown` only changes the composer, and only `NO_COLOR` leaves
sent lines plain.

Images attach as they do in the [REPL](REPL#pasting-images). `Ctrl+V` or `Alt+V` puts an `[Image #N]` placeholder at
the cursor for each image on the clipboard, and the image is sent where its placeholder stands. A dragged or pasted
image path, and `.file`, work as in the REPL too. `Backspace` or `Delete` next to a placeholder removes the whole
placeholder, and its image is not sent. A placeholder for an image you pasted is shown in blue, in the composer, the
transcript and the transcript view, so you can tell it from text you typed. A few things to know:

* On a model without vision support, the paste is refused.
* Placeholders last for one line: sending it, `Ctrl+C` or recalling a history entry drops them.
* A line with images can be sent during a turn, like any other [queued](#queued-input) line. If the model is
  waiting on a background agent or job, the wait stops and the model gets your text and images right away.
  `.undo` gives the line back with its images.

## Editing keys

Besides the keys in the [keys table](#keys), the composer and a question's text field share these editing keys. The
key help lists them under "Composer and text field editing":

* `Left`, `Right`, `Ctrl+F`: move a character; `Ctrl+Left`, `Ctrl+Right`, `Alt+B`, `Alt+F`: move a word.
* `Up`, `Down`, `Ctrl+P`, `Ctrl+N`: move a line in a multi-line draft, except `Up` / `Ctrl+P` on its first line and
  `Down` / `Ctrl+N` on its last, which walk the history; `Alt+[`, `Alt+]`, `Alt+P`, `Alt+N`: move a paragraph.
* `Home`, `End`, `Ctrl+E`: start or end of the line; `Alt+<`, `Alt+>`: start or end of the draft.
* `Tab`: indent with spaces, except on a command line, where it moves through the command palette.
* `Backspace`, `Delete`: delete before or under the cursor; `Ctrl+D` deletes forward too when the composer has text.
* `Ctrl+W`, `Alt+Backspace`: cut the word before the cursor; `Alt+D`, `Alt+Delete`: cut the word after it;
  `Ctrl+K`: cut to the end of the line; `Ctrl+U`: cut to the start of the line, or at its start join it to the line
  above; `Ctrl+Y`: paste what was last cut.
* `Ctrl+_`, `Ctrl+/`, `Ctrl+7`: undo (most terminals send the same key for all three). Some terminals send `Ctrl+_` as
  `Ctrl+Shift+-`, which undoes too.
* `Shift+Left`, `Shift+Right`: select text to type over or delete; `Alt+C` copies the selection.

`Ctrl+X` opens the todo panel, so it does not cut a selection; use `Ctrl+K` and `Ctrl+Y` to cut and paste instead.

## Queued input

You don't have to wait for a turn to finish before typing. Press `Enter` during a turn and the line is held in a
`pending: <n>` list above the composer. A held prompt is handed to the model at its next tool call, and shows up in
the transcript as one of your lines with a dim `(sent mid-turn)` after it. Anything the model does not pick up, and any
held command, is sent on its own when the turn ends. `Alt+Up` takes the newest held line back into the composer so you
can edit it.

A held prompt does not stop a tool that is running; the model gets it when the tool finishes. The exception is when
the model is waiting on background work (`agent__collect`, `agent__wait`, `job__collect` or `job__wait`): your line
ends the wait straight away, and the agents and jobs keep running for the model to collect later.

Claude models often reply to a held prompt only in their thinking, which you never see, and carry straight on with
their tools. So for Claude through the `claude` client or Vertex AI, the request right after the model picks up your
line doesn't let it call tools: its reply shows in the transcript as a normal reply, and then it carries on with the
turn. This costs one extra request each time the model picks up held lines. Amazon Bedrock can't turn tools off for a
single request, so for Claude through Bedrock, if the model keeps working without writing a reply, Coyote reminds it
that your line is still unanswered, up to two times.

* `Esc` interrupts the turn, stopping a running tool, and sends your held lines straight away as the next turn. A
  line you type while the turn is still stopping joins them.
* `Ctrl+C`, or quitting, interrupts the turn and drops every held line, with `Dropped <n> queued line(s)`.

Commands typed during a turn don't all wait. Each one does one of three things:

* **At once:** commands that only show you something, the `.edit` commands for files the next turn reads, and the
  `.mesh` commands that work on the mesh the turn shares. They run straight away, next to the turn, and show their
  output as usual. They show things as they stood when the turn started; for example, `.info session` doesn't include
  the reply still being written. One runs at a time. Once the turn has ended, `Esc` cancels one that is still
  running.
* **Next turn:** `.set` (except the keys the table below queues) and `.reasoning`. The setting is checked straight
  away: a bad one shows its error, and a good one shows `<line> applies from the next turn`. The settings are applied
  in the order you typed them when the turn ends, interrupted or not, before any held line runs. Quitting drops them.
* **Queued:** commands that change the agent, session, role, model, RAG, tools or conversation, or that ask you
  questions. They are held like a prompt and run once the turn ends.

Anything not in the table, such as a macro or a `!` shell line, is queued. With no turn running, every command runs
straight away, as usual.

A bare command that opens a [pop-up](#pop-ups), such as `.session` on its own, is not held: the pop-up opens straight
away, even during a turn. What its actions may do while the turn runs is under [Pop-ups](#during-a-turn).

| Command              | Class     | Why it is queued                               |
|----------------------|-----------|------------------------------------------------|
| `.help`              | At once   |                                                |
| `.keys`              | At once   |                                                |
| `.threads`           | At once   |                                                |
| `.runs`              | At once   |                                                |
| `.notifications`     | At once   |                                                |
| `.info`              | At once   |                                                |
| `.info role`         | At once   |                                                |
| `.info session`      | At once   |                                                |
| `.info rag`          | At once   |                                                |
| `.info agent`        | At once   |                                                |
| `.info tools`        | At once   |                                                |
| `.info todo`         | At once   |                                                |
| `.info mcp-server`   | At once   |                                                |
| `.cost`              | At once   |                                                |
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
| `.list todo`         | At once   |                                                |
| `.list runs`         | At once   |                                                |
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
| `.mcp add`           | Queued    | asks questions while it runs                   |
| `.mcp auth`          | Queued    | asks questions while it runs                   |
| `.mcp enable`        | Queued    | changes the tools the model is offered         |
| `.mcp disable`       | Queued    | changes the tools the model is offered         |
| `.mesh`              | At once   |                                                |
| `.mesh help`         | At once   |                                                |
| `.mesh on`           | Queued    | changes the tools the model is offered         |
| `.mesh off`          | Queued    | changes the tools the model is offered         |
| `.mesh status`       | At once   |                                                |
| `.mesh session`      | At once   |                                                |
| `.mesh people`       | At once   |                                                |
| `.mesh access`       | At once   |                                                |
| `.mesh messaging`    | At once   |                                                |
| `.mesh envoy`        | At once   |                                                |
| `.mesh envoy brief auto` | Queued | changes the brief mode                         |
| `.mesh envoy brief manual` | Queued | changes the brief mode                       |
| `.mesh envoy brief off` | Queued  | changes the brief mode                         |
| `.mesh files`        | At once   |                                                |
| `.mesh config`       | At once   |                                                |
| `.mesh config rotate-identity` | Queued | changes this session's mesh identity     |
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
| `.client`            | Queued    | asks questions while it runs                   |
| `.client add`        | Queued    | asks questions while it runs                   |
| `.client remove`     | Queued    | asks questions while it runs                   |
| `.install`           | Queued    | asks questions while it runs                   |
| `.uninstall`         | Queued    | asks questions while it runs                   |
| `.update`            | Queued    | asks questions while it runs                   |
| `.exit`              | Queued    | ends the session                               |

## Command palette

When you type a command (a line starting with the command prefix, `.` by default), the palette lists what the REPL's
Tab completion would offer: commands, then their arguments. `Tab` or the arrows move the highlight, and `Enter` puts
the highlighted entry into the composer. With nothing highlighted, `Enter` sends the line as usual.

![The command palette opening on a dot, with Tab moving through it](./images/tui/palette.gif)

## History search

`Ctrl+R` opens a `history: ` search above the composer. Type to filter your history, use the arrows to move through
the matches, and press `Enter` to put the highlighted entry into the composer.

## Editor

`Ctrl+O` opens the composer text in your editor (the `editor` setting, else `$VISUAL`, else `$EDITOR`) and puts the
saved text back in the composer when you close it. The `.edit` commands (`.edit config`, `.edit session`, ...) open
the editor the same way. The TUI steps aside while the editor runs and comes back when it exits.

# Prompt modal

When a tool, an agent or a command needs an answer from you, the question takes the composer's place, with its keys
listed under it. Your draft comes back once you answer or cancel. The line above the question says who is asking:
`<tool> asks:` for a tool, `agent: <id>` for an agent. Questions asked while another is up wait their turn.

Coyote's own questions and an agent's are shown as markdown, but a tool's question stays plain text, so you see every
character of what you are approving. The option under the cursor is bold in the REPL's highlight color (light cyan).

There are five kinds:

| Kind     | Answer                                                                                                     |
|----------|------------------------------------------------------------------------------------------------------------|
| Confirm  | `y` or `n`; `Enter` gives the default (yes unless the question says otherwise); `a` answers yes for the rest of the session when a tool asks, and for a guarded tool only for that exact command or path; anything different asks again |
| Input    | A text field; a default shows as dim placeholder text and `Enter` alone accepts it                         |
| Password | A masked text field                                                                                        |
| Select   | One row per option, plus (unless the question rules it out) a last `Other (custom)` row that opens a text field for an answer of your own |
| Checkbox | `Space` ticks rows, `Enter` sends the ticked ones                                                          |

`Esc` or `Ctrl+C` cancels any of them.

So that something you were typing can't answer a question that pops up under your fingers:

* On a Confirm, Select or Checkbox, the answer keys (`y`, `n`, `a`, `j`, `k`, `Space`, the digits) and `Enter` only
  work once you have not pressed a key for 1 second. The arrows work at any time.
* On a text field, `Enter` only sends once the question has been up for 1 second.
* A question too tall for the screen shows part of it at a time, with a line such as `lines 1-9 of 60` saying which
  part you are looking at. The list or text field under it stays on screen while the question scrolls. Scroll it
  with `PageUp` and `PageDown`, `Shift+Up` and `Shift+Down`, the mouse wheel over
  it, or on a Confirm `Up` and `Down`; or press `Ctrl+T` to read the whole question full screen, and `q` to come
  back (`Esc` there brings you back too, without cancelling the question). The answer keys only work once you have
  scrolled to the end, here or in the full screen view (going back early does not count), or made the terminal tall
  enough to show all of it. After that, making the terminal smaller again doesn't take them away. If the terminal
  gets wider or narrower before you reach the end, the question starts again from its top.
  `Esc` and `Ctrl+C` cancel it at any time.

Tools ask their questions through the [prompt protocol](Custom-Tools#prompting-the-user-from-a-tool); see
[Bash Prompt Helpers](Bash-Prompt-Helpers#the-prompt-channel) for helpers that do it for you.

# Transcript rows

Each tool call, background job and agent gets a row in the transcript. A row starts folded: one line,
`<tool>(<args>)  <state>`, behind an arrow pointing right. Opened, the arrow points down and the row shows the call
and the last lines of its output; the [transcript view](#transcript-view) shows all of it. Memory, skill and listing
calls are one line that doesn't open.

`Ctrl+Up` and `Ctrl+Down` move a focus through the rows, and `Enter` on an empty composer opens or closes the focused
one. A left click does the same. `Esc` clears the focus.

![A tool row opened with Ctrl+Up and Enter, then folded again](./images/tui/tool-fold.gif)

When a tool asks you to confirm something, its row is held open so what you approve is on screen, and folds back
once you answer.

When the model reasons before it replies, the reasoning sits on a folded `Thinking` row above the reply, and opens
and closes like a tool row. Coyote only shows what the provider sends back, so a model that doesn't return its
reasoning has no `Thinking` row.

## Shell commands

A line that starts with `!` runs the rest of the line in your shell, as in the [REPL](REPL). In the TUI the output
shows in the transcript, under the `> !<command>` line, once the command finishes. That row opens and folds like a
tool row. Open, it shows the whole output. An output longer than 20 lines starts folded instead, showing its last 20
lines under a `[... N earlier lines, click to expand]` note; click the row (or focus it and press `Enter`) to see all
of it, as the [transcript view](#transcript-view) does.
A command that fails adds `[exit N]`, `Esc` stops a command that is still running, and nothing is sent to the model.

![A shell command's output in the transcript, folded and opened again](./images/tui/bang-cmd.gif)

The command gets no keyboard input, so a program that needs the terminal, such as `vim`, `top` or `less`, can't run
this way. Press `Ctrl+Z` to suspend Coyote, run the program in your shell, then type `fg` to come back.

# Diagrams

When a reply contains a `` ```mermaid `` block, the TUI draws it as a diagram with boxes and lines: flowcharts
(`flowchart` or `graph`, in any direction), sequence diagrams, pie charts and most other Mermaid diagram kinds. The
diagram fits the width of the screen and is drawn again when you resize the terminal. If a diagram can't be drawn
(an unknown diagram kind, a mistake in it, too wide for the screen, or too big or busy), you see its text instead, with a
faded line under it saying why. While a reply is still arriving, the diagram shows as text until the block is complete.

Styling lines (`style`, `classDef`, `click`) are ignored. `Alt+U` switches every diagram between the drawing and its
text, and back. Selecting any part of a diagram copies its text, and the [transcript view](#transcript-view) shows
the text. The REPL always shows the text.

![A flowchart, two charts and a formula, with Alt+U switching them to their source and back](./images/tui/diagrams.gif)

## Charts

A reply's fenced `` ```chart `` block holds a small spec, in YAML or JSON, and is drawn as a chart across the
transcript's width. Set `tui_chart_hint: true` and, while the TUI is open, Coyote adds one short line to your
conversation with the model telling it about this format, so it can draw charts on its own; otherwise tell the model
yourself when you want a chart. The spec's `type` is one of:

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

A chart takes `tui_chart_height` rows (12 by default) unless its spec gives a `height`. Some limits:

* A series holds at most 2000 points, and every value has to be a real number.
* A sparkline takes at most 1000 values and shows the newest ones that fit the screen, one column each.
* A bar chart needs two columns per bar.
* A spec that uses YAML aliases (`*name`) is shown as text.

If a spec has a mistake in it (an unknown type or field, no data) or doesn't fit the screen (narrower than 20
columns, or too many bars), you see the spec instead, with a faded line under it saying why. Colors follow the theme.
Under `NO_COLOR` each series gets its own marker instead (braille, dot, block and bar in turn, so they repeat from
the fifth series on), and the legend is always shown.

`Alt+U` switches charts between the drawing and the spec, together with the diagrams. Selecting any part of a chart
copies its spec, and the [transcript view](#transcript-view) shows the spec. Mermaid's own `xychart-beta` and `pie`
diagrams are drawn as [diagrams](#diagrams).

![A bar chart and a sparkline drawn in a reply](./images/tui/chart.png)

## Math

LaTeX math in a reply is drawn as Unicode text, with fractions, sums with limits, matrices and cases laid out over
several rows. Display math is a formula between `$$` and `$$`, or between `\[` and `\]`, on lines of its own; it is
drawn indented under the text before it. Inline math sits between `\(` and `\)`, or between single `$` signs, and is
drawn on one line in its sentence with Unicode characters: `x^2` shows as `x²`, `a_i` as `aᵢ`, `\alpha` as `α`,
`\frac{a}{b}` as `a/b` and `\sqrt{2}` as `√2`. Parentheses are added where they are needed to keep the meaning, so
`\frac{1}{2x}` shows as `1/(2x)` and `\frac{1}{2}mv^2` as `(1/2)mv²`. A power or index with a character that has no
small Unicode form is written after `^` or `_` instead, so `x^{q+1}` shows as `x^(q+1)`. An inline formula that can't
be written on one line like this, such as one with a command the TUI doesn't know, is laid out the way display math
is if the result fits on one row; otherwise it stays as written.

A `$` is read as math only when it looks like math, so prices and shell variables stay text: `$5 and $10`,
`$HOME`, `$PATH/bin`. In detail:

* A `$` followed by a space, `(` or `{` doesn't start math. A closing `$` must not have a space before it, or a
  letter or digit right after it.
* A formula that is only a number, or only capital letters, is text.
* Inline math never spans a line.
* Code spans, code blocks, links, images and HTML are never read as math, and `\$` is a plain dollar sign.

A formula is shown as written when:

* it is longer than 4096 bytes;
* it uses something the TUI can't lay out yet: `align`, `gather`, `array`, `aligned`, or a root with an index such as
  `\sqrt[3]{x}`;
* it would be wider than the screen minus four columns;
* it nests braces, powers or fractions too deeply, or has too many of them;
* or it uses a command the TUI doesn't know.

A display formula shown as written gets a faded line under it saying why.

`Alt+U` switches math between drawn and written together with diagrams and charts. Selecting any part of a drawn
formula copies it as written, delimiters included, and the [transcript view](#transcript-view) shows it as written.

![A sum with limits and a fraction drawn over several rows](./images/tui/math.png)

# Rewind

Press `Esc` twice within a second, on an empty composer with no turn running, to open the rewind picker. It lists your
recent lines, newest first. Choosing one takes that exchange and every later one out of the session (as `.undo` does,
one exchange at a time) and puts the chosen line back in the composer for you to edit.

The picker goes back only as far as the last macro turn or session command (`.session`, `.agent <name>`, `.fork`,
`.undo`, `.empty session` and the like), and says so with `Rewind stops at the last macro turn` or
`Rewind stops at the last session command`.

A line you sent mid-turn counts as its own exchange for `.undo`: the first `.undo` removes just that line and what
followed it, the model's reply to it included, and puts the line back in the composer; the next one removes the
prompt. The rewind picker doesn't list such lines; choosing the prompt above one removes both.

![A session: one exchange taken back with .undo, two more rewound with Esc Esc, then .exit session asking to save](./images/tui/sessions.gif)

# Tasks pop-up

`Alt+T` opens the tasks pop-up: a tree of every agent and background job in the session, running or finished. A child
agent sits under the agent that spawned it, and a job under the agent that started it. Each row shows the task's
name, its state, when it started and how long it has run, and its id. The state is `running`, `completed`, `failed`,
or `finished`: stopped, but its result has not been collected yet (an agent shows this until the model collects it).
Running tasks come first. Fold and unfold the tree with `Right`/`l`, `Left`/`h` and `Space`, or click a fold arrow.

Below the tree, the pop-up lists any questions spawned agents are waiting on you to answer. With nothing to show it
reads `(no tasks and no questions)`.

![The tasks pop-up with a running agent and a running job](./images/tui/tasks.png)

* `x` cancels the highlighted agent or job while it runs.
* `o` shows the highlighted task in the transcript view: an agent's own conversation, or a job's row in the
  transcript. Closing the transcript view brings you back to the pop-up. `Ctrl+T` opens the main conversation.
* `t` or `Alt+S` opens the [thread picker](#transcript-view).
* `Enter` on a question opens it so you can answer; your answer goes to the agent that asked. If that agent has
  already gone away, the question is dropped and you get a warning instead.
* `Esc` or `q` closes the pop-up. A question from a tool or agent closes it too.

Interrupting a turn in the TUI never cancels the agents and jobs it started, with or without a session: they keep
running and stay in the tasks pop-up, where `x` cancels each one. This is different from the
[REPL](Sessions#interrupting-a-turn-with-background-work), where interrupting a turn with no session cancels them.

# Pop-ups

A pop-up lists everything in one area of Coyote, such as your sessions or your MCP servers, and lets you act on it
without typing the commands yourself. Each one shows a list on the left and, on the right, the details of the
highlighted row with the actions you can take on it, each with its key and the command it runs. On a narrow terminal
the details open in the list's place. Every action runs the same command you could type, so the REPL commands and
the pop-ups always agree.

| Pop-up      | Command               | `Alt+O` then | What it covers                                     |
|-------------|-----------------------|--------------|----------------------------------------------------|
| Agents      | `.agent`              | `a`          | [Starting an agent](Agents#the-agents-pop-up)      |
| Sessions    | `.session`            | `s`          | [Saved sessions](Sessions#the-sessions-pop-up)     |
| Models      | `.model` or `.models` | `o`          | [Switching models](REPL#the-models-pop-up)         |
| Roles       | `.role`               | `r`          | [Roles](Roles#the-roles-pop-up)                    |
| RAGs        | `.rag`                | `g`          | [RAGs](RAG#the-rags-pop-up)                        |
| Tools       | `.tool`               | `t`          | [Turning tools on and off](Tools#the-tools-pop-up) |
| Skills      | `.skill`              | `k`          | [Skills](Skills#the-skills-pop-up)                 |
| MCP servers | `.mcp`                | `m`          | [MCP servers](MCP-Servers#the-mcp-servers-pop-up)  |
| Vault       | `.vault`              | `v`          | [Vault secrets](Vault#the-vault-pop-up)            |
| Clients     | `.client`             | `c`          | [Model providers](Clients#the-clients-pop-up)      |
| Mesh        | `.mesh`               | `e`          | [The mesh screen](#mesh-screen)                    |

The [Sign in pop-up](Clients#the-sign-in-pop-up) is not on the list: it opens by itself whenever a sign-in starts.

## Opening a pop-up

* **Bare command.** Send one of the commands above with nothing after it and its pop-up opens in place of running
  the command. Under `command_prefix: slash` they are `/agent`, `/session` and so on. With anything after it, such as
  `.session parser-fix`, the command runs as it does in the REPL. An enabled macro of the same name wins over the
  pop-up. The line goes into this run's input history only, not the history file the REPL shares.
* **`Alt+O`.** Press `Alt+O`, then the pop-up's letter. The status row lists the letters while Coyote waits for it.
  A capital letter works too. `Alt+O` twice opens the pop-up you opened last (nothing, if you have not opened one
  yet). `Esc`, or any other key, cancels. `Alt+O` works from the composer, also while the command palette is open,
  but not while a question, a pop-up or another overlay is up.

Each pop-up's title shows both ways to open it, for example `/mcp · Alt+O m`.

![Opening pop-ups with Alt+O in the TUI](./images/tui/popup-leader.gif)

## Keys in a pop-up

These keys work in every pop-up; the [keys table](#keys) lists them all under Pop-ups, and `?` shows them in the key
help. The bottom border and the status row list the keys that matter at the moment.

* `Up` and `Down` move the highlight, and `PageUp` and `PageDown` move it a page. `Right` (or `Enter` on a row
  that has more to show) goes into the details, where the same keys scroll; `Left` goes back to the list. `Tab` and
  `Shift+Tab` move between panes.
* `/` filters the list as you type. `Esc` clears the filter.
* `Enter` runs the highlighted action, and `Space` turns a row with a switch on or off.
* `c` puts the highlighted action's command in the composer without running it, so you can change it first. Pop-ups
  that have no such command ignore it.
* `Esc` leaves a field or a filter, and otherwise closes the pop-up. `q`, `Alt+Q` and `Ctrl+C` close it too (in a
  field, `q` is just typed).

An action that cannot run says why next to it in the details, for example `sign in: stdio servers don't use OAuth`.
When an action finishes, its result or its error shows at the top of the details pane. A question an action asks,
such as whether to overwrite something, opens over the pop-up: `Up` and `Down` choose, `Enter` answers and `Esc`
cancels.

**Forms** (adding a client, an MCP server, a secret, an agent's variables): `Tab` and `Shift+Tab` move between
fields, `Left` and `Right` change a field that offers choices, `Delete` removes the item under the cursor from a field
that holds a list, `Ctrl+S` saves (or starts the agent), and `Esc` cancels. A field marked `*` is required.

**Dialogs** (confirming a delete, choosing a session): `Up` and `Down` choose, `Enter` confirms and `Esc` backs out
without choosing. There are no `y` and `n` keys, and a dialog that deletes something starts on `Keep it`.

## During a turn

You can open a pop-up and look around while a turn runs. What its actions do depends on what they touch:

* **Actions that only change files run straight away**, next to the turn: adding, updating and deleting vault
  secrets, adding or removing a client, adding an MCP server, and deleting a session, role or skill. Only one pop-up
  action runs at a time; while one runs, another says `Another action is running`.
* **Actions that change the live conversation wait.** Using a model, role, RAG or session, starting or leaving an
  agent, loading a skill, turning a tool or server on or off, signing in, rebuilding a RAG and opening a file in your
  editor all say `Wait for the reply to finish` until the turn ends. The pop-up stays open, so you can try again
  then.

Picking an item (a model, session, role, RAG or agent) closes the pop-up and runs its command, exactly as if you had
typed it, so it shows in the transcript.

## When a pop-up cannot load

If what a pop-up lists cannot be read, it shows `Cannot load the <what>: <error>` in its place, for example
`Cannot load the MCP servers: cannot read mcp.json: permission denied (os error 13)`. Only two keys work then: `r`
tries again and `Esc` closes it.

## Command help

`help` as the only argument of an area's command prints that command's usage instead of acting:
`.mcp help`, `.tool help`, `.skill help`, `.vault help`, `.client help`, `.model help`, `.role help`, `.rag help`,
`.session help` and `.agent help`. If you have a role, session, RAG, agent, model or skill named `help`, the command
uses it instead. This works in the REPL too.

# Notifications

Things that happen while you work, such as a [mesh](Mesh) message, a contact or file request from another session,
a question your [envoy](Mesh#the-envoy) could not answer, a background job finishing, or a [run](Runs#notifications)
finishing, become notifications. They never write into the transcript.

* **Toast.** The newest notification shows for 5 seconds in a small box at the top right of the transcript: an icon
  and what kind it is (`Message`, `Reply`, `Contact request`, `File request`, `Envoy needs you`, `Mail sync`,
  `Connection`, `Mesh`, `Job finished`, `Job failed`, `Run` or `Run failed`), how long ago it arrived, who it is
  from, and up to two lines of it, cut short with an ellipsis when longer. It dims just before it goes, and the next
  one takes its
  place. `+N more . Alt+A` under it counts the ones waiting. No toast is drawn while a question, a pop-up or the
  transcript view is open, or when the terminal is narrower than 60 columns; the toast's time pauses meanwhile.
* **Footer.** `notifications`, a dot and a number count the unread ones. The dot turns orange when at least one of
  them needs you (an envoy question, a contact request or a file request). When the footer is short of room the word
  goes first, leaving the dot and the number, and the agents, jobs and session fields are dropped before the count
  is. While notifications are unread, the status row also lists `Alt+A = notifications`.
* **Muting.** `Alt+Z` stops the toasts for the rest of the run; notifications still arrive and the footer adds
  `(muted)` after the count. Notifications that arrive while muted do not pop up later when you unmute.
* **The list.** `Alt+A` or `.notifications` opens every notification, newest first: unread ones in bold, a dot on the ones that need
  you. Opening the list marks what it shows as read. `d` dismisses the highlighted one and `D` dismisses all of them.
* **One notification.** `Enter` opens the highlighted notification in full, rendered as markdown; long ones scroll,
  and the top border shows which lines are in view (`1-7/17`). On a terminal 100 columns wide or more it opens in a
  panel beside the list, where `j`/`k` in the list change which one the panel shows (`Tab` or `h` moves to the
  list, `Enter` or `l` back to the panel); on a narrower one it opens in a box over the list. For an envoy question,
  `c` opens the [mesh screen](#mesh-screen) on the answer dialog for it. When the screen cannot open (while a
  question is up, for example), `c` puts the answering command (`.mesh envoy answer <id> ""`) in the composer instead,
  with the cursor between the quotes; nothing runs until you press `Enter`. `Esc` closes the notification and leaves
  you on the list; `Esc` again closes the list.

`.notifications` follows your command prefix, only works in the TUI and only on its own, opens the list during a turn
too, and an enabled macro named `notifications` wins over it.

Notifications are saved with the session, next to its [todo list](TODO-System), and come back when you resume it.
A notification arriving does not count as a change to the session, so it never brings up the save question on its
own; reading or dismissing one does. Without a session they last until Coyote exits. At most 256 are kept; past
that the oldest read one goes first.

# Runs screen

`Alt+R`, or `.runs` on its own, opens the runs screen over the transcript: every [run](Runs) Coyote has queued in
the background, whatever started it. `Alt+R` again, or `Esc` with nothing else open, closes it.

The screen has three panes. On the left, the groups, with an entry at the top for all of them. On the right, the
runs of the selected group: id, status, task (the label, or the first line of the prompt), group (when all groups
are shown), agent, start time and how long it has run. Each group shows its unfinished runs and its last five
finished ones; `a` shows every finished run. Below them, the highlighted run's log, which follows its lines as they
arrive, or its details after `i`. Scrolling the log up stops following it, and `f` or `End` follows it again.
`Ctrl+N` and `Ctrl+P`, or `PgUp` and `PgDn`, scroll the log without moving the highlight, and `Enter` opens the log
on the whole screen. On a narrow terminal the panes become tabs, and `Tab` moves between them.

![The runs screen over all groups: a running triage run with its log following, two queued runs and two finished ones, then each group in turn](./images/runs/tui-runs-screen.gif)

* **Actions.** Single letters act on the highlighted run: `p` pauses it, `s` starts or resumes it, `x` kills it,
  `d` removes it, `r` reruns it under a fresh id, `S` stashes and `e` enqueues it. With the focus on the groups pane they
  act on the selected group instead. `+` and `-` raise or lower the parallel limit of the selected group, or of the
  highlighted run's group. `Space` opens a menu of everything the run or group allows, each with its key. A letter
  that does nothing for it says so.
* **Confirms.** Killing, removing, cleaning out finished runs and removing a group cannot be taken back, so they ask
  first: `y` does it, `n` or `Esc` cancels. The kill confirm says how long a run gets to stop before it is killed
  outright.
* **The command for it.** In the menu or a confirm, `c` puts the matching `.runs` command in the composer and closes
  the screen, so you can edit it or keep it for a script. Nothing runs until you press `Enter`.
* **Filter.** `/` filters the runs by label, prompt or agent, in any case.
* **Submit box.** `n` opens a one-line box labelled `.runs submit`, already filled with the selected group and your
  current agent and model. Type the rest exactly as you would after `.runs submit`: submit options such as `--group`
  and `--label` first, then the command's flags and prompt. Pasting a line that starts with `.runs submit`,
  `coyote runs submit` or `coyote --run` drops that start. `Tab` completes, and `Ctrl+E` edits the text in your editor.
  `Enter` queues the run, closes the box and highlights the queued run; a mistake shows under the box and keeps your
  text. `Esc` cancels.

Every other `.runs` command prints its output in the transcript, as in the REPL, followed by
`Alt+R opens the runs screen.` See [Runs](Runs) for the commands.

# Mesh screen

`Alt+M`, `Alt+O` then `e`, or `.mesh` on its own opens the mesh screen over the transcript: your [mesh](Mesh)
messages, requests, contacts, files and settings in one place. `Alt+M` again, or `Esc` with nothing else open, closes
it. The screen runs the same `.mesh` commands you can type in the TUI or the REPL, so either way works: every action
shows the command it runs, and `c` puts that command in the composer instead of running it, for you to change or keep.
See [Mesh commands](Mesh-Commands) for the commands themselves.

![The main screen: Alt+M = mesh on the status row, and the tip a mesh command ends with](./images/mesh/tui-main-screen-hints.png)

The title shows the name this session has on the mesh. Under it is a strip of five tabs: **Inbox**, **Requests**,
**Contacts**, **Files** and **Me**. A dot and a number beside a tab count what is waiting for you there. `Tab` and
`Shift+Tab` move between the tabs. Each tab shows a list on the left and, on the right, a reading pane for the
highlighted row, with the keys for that row at its foot. `Enter` opens or folds a group row, or moves into the reading
pane, where `Up` and `Down` scroll and `d` shows or hides the details (addresses and delivery facts); `Esc` goes back to
the list. On a narrow terminal the pane opens in the list's place. `Space` opens a menu of everything the highlighted
row allows, each with its key, and `/` searches the list.

When this session is not on the mesh, the screen says `You're not on the mesh` instead. `j` joins for this session
only (the same as `.mesh on`; `config.yaml` is not changed), and `Esc` closes the screen.

## Inbox

The **Received** view lists the messages that reached your sessions and the questions your
[envoy](Mesh#the-envoy) passed on to you, under the person and the session they came from. A question that waits on
you is tagged `needs you`; one your envoy answered for you is tagged `envoy replied`. `Enter` reads the highlighted
message and marks what you have read. Then:

* `a` answers the highlighted question and `x` dismisses it; both open the [answer dialog](#answering-a-question).
* `n` writes a message (see [Writing a message](#writing-a-message)); on a message you received, it is addressed to
  the sender.
* `m` marks everything read for you (what your assistant has read is left alone), and `s` fetches your mail at once.
* `x` on anything other than a question clears the inbox, after asking.

`v` switches to the **Sent** view: the messages you or your assistant sent, each tagged with where it stands (`open`,
`held` while the session it went to has left, `asked their human`, `answered`) and who sent it. `f` follows one up
and `s` fetches your mail. `v` again goes back to Received.

![Answering a question your envoy passed on, from the Inbox](./images/mesh/tui-inbox-answer.gif)

### Answering a question

`a` on a question in the Inbox, `Enter` on one in Requests, or `c` on its [notification](#notifications) opens the
answer dialog. It shows the question and offers:

* `Answer`: opens a box to write your reply in (markdown is fine). `Ctrl+S` sends it, `Esc` cancels.
* `Answer and attach a file`: puts the answering command, with `--attach`, in the composer for you to add the file.
* `Dismiss`: declines the question; the person who asked hears that you declined.
* `Dismiss silently`: puts the dismissing command, with `--silent`, in the composer; the person hears nothing.

`Up` and `Down` choose and `Enter` takes the choice, or `1` to `4` take one straight away.

### Writing a message

`n` asks what you want to send: a message to one session, or a broadcast to every session you trust. A message
takes a `To` field (type to search your contacts, then `Enter` picks one) and the message itself; a broadcast takes
the message alone. `Tab` moves between the fields, `Ctrl+S` sends, after asking, and `Esc` cancels.

If the session you picked is not trusted, nothing can be sent to it, and the screen offers the ways forward: trust
this session and come back to the message, trust every session of its user, ask them to trust you (with an optional
intro; this puts the `.mesh access ask` command in the composer), or pick someone else.

![Writing a message to a trusted session](./images/mesh/tui-compose.gif)

## Requests

Everything that waits on your decision: contact requests, file requests and questions. `1` to `4` show all of them,
or only the contact requests, the file requests or the questions.

* **A contact request.** `t` trusts the session that asked, and `T` trusts every session of its user; both ask first.
  `i` shows what you know about it.
* **A file request.** `Enter` opens the grant dialog and `r` refuses the request.
* **A question.** `Enter` opens the [answer dialog](#answering-a-question).

The grant dialog gives the whole request or none of it: to give fewer files, refuse it and let them ask again. Choose
how long the grant lasts: once for 30 minutes, 2 hours or 1 day, once for another length (up to 30 days, typed in a
box that `Ctrl+S` confirms), or always, in the workspace's share list or in your global one. The last choice refuses
the request. `1` to `7` take a choice straight away, and each choice shows the command it runs.

![Granting a file request](./images/mesh/tui-requests.gif)

## Contacts

The people and sessions you know, grouped by how much you trust them: your own sessions first, then trusted, known,
untrusted and blocked (the blocked group starts folded). Each session sits under its person. `Enter` on a session
shows its status card: what it is doing, its objective, repo, plan and todo progress, and when it was last heard.

`p` pins a session's card. A pinned session is marked with a star, and its card refreshes every few minutes while the
screen is open; `s` refreshes a card at once.

`Space` opens the actions menu for the highlighted person or session. It offers what applies: refresh or pin the
card, write a message, rename them (your own name for them), show what you know, see what they can fetch from you,
forget what your envoy remembers of them, trust them, revoke trust for every session, block them, or forget
everything about them. The actions that cannot be undone ask first.

![The status card of a contact and the actions menu](./images/mesh/tui-contacts.gif)

## Files

`v` steps through three views:

* **Their files.** Your trusted sessions. `Enter` on one that is online asks it which files it shares with you. A
  file you fetch lands in this session's download folder, never in your working tree.
* **Downloaded.** The files you fetched, under the session they came from. `P` removes everything downloaded into
  this session's folder, after asking.
* **My shares.** Your share rules: the workspace's first, then your global ones, then the built-in deny for secrets
  such as `.env` files. The reading pane says how many files a rule matches. `a` adds an allow rule and `D` a deny rule
  (each asks for the pattern, then shows what changes), `u` removes the highlighted rule, and `w` shows who can fetch
  what.

![Fetching a file list, the downloaded files and the share rules](./images/mesh/tui-files.gif)

## Me

This session as others see it:

* **On the mesh.** How many sessions are online. `l` leaves the mesh, after asking.
* **Your status card.** What trusted sessions can fetch about you. `o` sets your objective and `O` clears it.
* **Envoy.** `Enter` shows the brief your envoy answers from. `m` switches the brief mode, `N` sets a note for your
  envoy and `X` clears it, and `F` makes your envoy forget everything it remembers, after asking.
* **Settings.** Your `mesh:` settings from `config.yaml`, read only; change them there. `Enter` shows them as
  `.mesh config show` does, and `l` leaves the mesh.
* **Mesh key.** Who you are on the mesh. `R` makes a fresh key, after asking; everyone who trusted you then has to
  trust the fresh one.

![The Me tab: the status card, the envoy and the settings](./images/mesh/tui-me.gif)

## Dialogs

Dialogs and forms open centred over the screen and size themselves to the terminal.

* **Asking first.** An action that cannot be undone shows the command it is about to run under `Run this?`. It
  starts on `Cancel`: `Up` and `Down` choose, `Enter` takes the choice and `Esc` backs out. Where the action changes
  your rules or your trust, the dialog shows a preview of the change first.
* **Typing to confirm.** The most far-reaching actions ask you to type a short word shown in the dialog; `Enter`
  does nothing until what you typed matches.
* **Forms.** `Tab` and `Shift+Tab` move between the fields, `Ctrl+S` sends or saves, and `Esc` cancels.

## Keys on the mesh screen

| Keys                    | Action                                                                                   |
|-------------------------|------------------------------------------------------------------------------------------|
| `Tab`, `Shift+Tab`      | Go to the next or previous tab                                                           |
| `Up`, `Down`            | Move the highlight, or scroll the reading pane                                           |
| `Enter`                 | Open or fold a group, or do the row's main thing (read, grant, answer, list their files) |
| `h`, `l`                | Fold the group, or unfold it                                                             |
| `v`                     | Switch the view of the Inbox (Received, Sent) or of Files (Their files, Downloaded, My shares) |
| `1`-`4`                 | Show all requests or one kind (Requests)                                                 |
| `Space`                 | Open or close the actions menu                                                           |
| `c`                     | Put the highlighted action's command in the composer, without running it                 |
| `d`                     | Show or hide the details in the reading pane                                             |
| `/`                     | Search the list                                                                          |
| `?`                     | Show the key help                                                                        |
| `Esc`                   | Close the menu or the reading pane, or else the screen                                   |
| `Alt+M`                 | Close the screen                                                                         |

The letters for each tab's actions are listed in the tab's section above, and the reading pane shows the ones for the
highlighted row.

# Transcript view

`Ctrl+T` opens the transcript view over the whole screen. It shows the main conversation with every tool, job and
agent row open on everything it printed. It moves like `less` (see the [keys](#keys)), `/` finds text, and `Tab`
opens the thread picker.
While a [question](#prompt-modal) too tall for the screen is up, `Ctrl+T` shows that question full screen instead.

![The transcript view searched with / and n, then .copy copying the last reply](./images/tui/pager-copy.gif)

The thread picker (`Threads`) lists every agent run in this session, running or ended, under `main`, the main
conversation. Each child agent sits under the agent that spawned it, like folders in a file tree:

```
main
  review-gauntlet  running  14:02:11  2m 3s  review-gauntlet_20261124_0a1b2c
    code-review  running  14:02:40  1m 34s  code-review_20261124_3d4e5f
      file-review  completed  14:02:52  41s  file-review_20261124_6a7b8c
  coder  completed  14:00:05  1m 58s  coder_20261124_9d0e1f
```

A row shows the agent, its state, when it was spawned, how long it has run, and its session id. The state is colored:
orange while running, green once completed, red when failed, cancelled or crashed. Fold and unfold with the same keys
as the tasks pop-up.

`Alt+S` or `.threads` opens the thread picker straight from the main screen, at any time. Closing the picker takes you
back to wherever you opened it from. Like `.keys`, `.threads` only works in the TUI, and an enabled macro named
`threads` wins over it.

![The tasks pop-up (Alt+T), then the thread picker (Alt+S) and a child agent's thread](./images/tui/threads-tasks.gif)

Choosing an agent shows its conversation, read-only. The title shows where it sits in the tree, such as
`Thread: main > review-gauntlet > code-review`. Its replies appear each time the agent saves its session, so they can
lag a little behind. Its tool calls show live as rows like the transcript's. A graph agent shows a row for each node
it ran, with the tool calls it made under it; a node row folds once it ends if it made more than three calls.
`Ctrl+Up`, `Ctrl+Down` and `Enter` (or a click) focus and open these rows, `/` searches folded rows too, and `Alt+C`
copies the focused row's whole output. An opened call whose arguments were cut short in its header, such as a long
`execute_command`, shows them in full above its output.

The transcript view keeps at most 4 MiB of output per call and 32 MiB in total. Past either limit the oldest output
goes first, and the call's text starts with a line saying how much was dropped.
An agent whose saved session is bigger than 16 MiB is not shown; the view says so instead.

# Leaving

`Ctrl+D` on an empty composer, `Ctrl+C` on an empty composer with no turn running, or `.exit` quits. The screen is
cleared and no transcript is printed. If you were in a saved session, Coyote prints one line telling you how to pick
it up again, `Session saved: <name> (resume: coyote -s <name>)` (with `-a <agent>` for an agent's session).

`Ctrl+Z` suspends Coyote (not on Windows), and `fg` brings it back.

# Settings

| Setting                 | Default | Description                                                                    |
|-------------------------|---------|--------------------------------------------------------------------------------|
| `ui`                    | `null`  | Which shell starts for an interactive run: `tui` or `repl`; `null` = the TUI on a terminal |
| `tui_chart_height`      | `12`    | Rows a `` ```chart `` block takes, from 6 to 30; a chart's own `height` overrides it |
| `tui_chart_hint`        | `false` | When `true`, the TUI tells the model in your conversation that it can draw charts with a `` ```chart `` block |
| `tui_command_hints`     | `true`  | Ends a command's output with a dim tip naming the key for the screen that does the same job (see [Command hints](#command-hints)); never sent to the model |
| `tui_composer_markdown` | `true`  | Colors the markdown in your draft as you type it; the marks stay visible, just dimmed (see [Composer](#composer)). Sent lines in the transcript are colored either way |

`tui_chart_height`, `tui_chart_hint`, `tui_command_hints` and `tui_composer_markdown` can also be set with the
`COYOTE_TUI_CHART_HEIGHT`, `COYOTE_TUI_CHART_HINT`, `COYOTE_TUI_COMMAND_HINTS` and `COYOTE_TUI_COMPOSER_MARKDOWN`
environment variables. The other appearance settings
(`highlight`, `theme`, `wrap`, `wrap_code`) apply as in the REPL.

# Color

The TUI uses the same colors as the REPL and your markdown `theme`, so the two look alike. Tool, job and agent rows
use the colors of the REPL's `Call <tool> {args}` line, and commands use the REPL's command colors. A question takes
the theme's heading color, or the REPL's yellow when no theme gives one. Each part of the screen sits on a slightly
different background so the parts are easy to tell apart, and a light theme (`theme: light`) uses light versions of
the same shades.

Without a theme (`highlight: false`), fixed colors are used. `NO_COLOR` turns off the TUI's colors and backgrounds,
but keeps bold, dim and underline, and nothing on screen relies on color alone: your own lines, for example, keep a
`>` in front in place of the blue bar.

# Windows

The TUI works the same on Windows, with two exceptions:

* `Ctrl+Z` does nothing: suspending is a Unix feature.
* A terminal paste does not reach the fields of a [pop-up](#pop-ups), because the terminal does not mark it as a
  paste there. Type the value instead. For a sign-in, type the code or the callback URL, or let Coyote's listener
  receive the browser's redirect (see [the Sign in pop-up](Clients#the-sign-in-pop-up)).

# Limits

* **No keyboard selection in the transcript.** Selecting transcript text takes the mouse (or your terminal's own
  `Shift`+drag); only the composer selects from the keyboard. `Alt+C` copies a whole row's output, and a saved session
  keeps the whole conversation to read later.
* **Tools that read the terminal themselves.** A tool that prompts on `/dev/tty` directly hangs under the TUI, because
  the TUI is using the keyboard and the screen. Tools should ask through the
  [prompt protocol](Custom-Tools#prompting-the-user-from-a-tool); the bundled prompt helpers refuse to fall back to
  the terminal when `COYOTE_UI` is `tui`.
* **Background programs from `.file`.** On Unix, cancelling a turn stops a backtick command of `.file` and everything
  it started, except a program it started that detached itself from the terminal (with `setsid`, for example); that
  one keeps running.
