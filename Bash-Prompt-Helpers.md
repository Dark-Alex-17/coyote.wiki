When creating bash based tools, it's often helpful to prompt the user for input or confirmation.

Coyote comes pre-packaged with a handful of prompt helpers for your bash-based tools. These helpers
can be used to prompt the user for various types of input, such as yes/no confirmations,
text input, and selections from a list.

In the [TUI](TUI), a tool's questions appear in the [prompt modal](TUI#prompt-modal) in place of the input box:

![Tool questions in the TUI prompt modal](./images/tools/tui-prompt-modal.gif)

The images further down this page show the same helpers run from a shell.

The utility script is located at `functions/utils/prompt-utils.sh` within your Coyote `functions` directory.

The Coyote `functions` directory varies between machines, so you can find its location on your system by running the following command in your terminal:

```shell
coyote --info | grep functions_dir | awk '{print $2}'
```

`error` prints its message on stdout, so in a tool its line becomes part of the tool's output.

---

# Import The Prompt Utils Into Your Tools Script
In order to use the bash prompt helpers in your bash scripts, you need to source the provided `prompt-utils.sh` script.
This script is pre-packaged with Coyote and is located [here](https://github.com/Dark-Alex-17/coyote/blob/main/assets/functions/utils/prompt-utils.sh).

When sourcing the file in your bash script, you use the `LLM_PROMPT_UTILS_FILE` environment variable that automatically 
populates the `functions/utils/prompt-utils.sh` path for you.

Thus, to properly source and enable all the bash prompt helpers in your Bash tools, add the following prelude to your
scripts:

```bash
source "$LLM_PROMPT_UTILS_FILE"
```

# The Prompt Channel
When Coyote runs your tool it offers it a prompt channel through `COYOTE_PROMPT_REPLY` (the protocol is described
under [Custom Tools](Custom-Tools#prompting-the-user-from-a-tool)). While the channel is there, `confirm`, `list`,
`checkbox`, `input` and `password` ask through Coyote's prompter instead of drawing on the terminal: the REPL asks
like any other prompt, and the [TUI](TUI#prompt-modal) shows a modal. They print the same shapes they print on the
terminal:

| Helper              | Prints                                          | Exit status                               |
|---------------------|-------------------------------------------------|-------------------------------------------|
| `confirm`           | `1` for yes, `0` for no                         | `0`                                       |
| `list`              | The index of the chosen option                  | `0`                                       |
| `list`              | The text the user typed as an answer of their own | `2`                                     |
| `checkbox`          | The indices of the chosen options, space-separated | `0`                                    |
| `input`, `password` | The text                                        | `0`                                       |

A helper prints nothing on stdout and exits `1` when the user cancelled, the channel closed, or the reply was
unusable, so a tool fails closed. A closed channel or an unusable reply also writes one error line to stderr; a cancel
is silent.

Through the channel `list` is open: the user sees an `Other (custom)` entry after your options and may type an
answer of their own. Typing an option's exact text counts as choosing it (its index, exit `0`). Any other text is
printed as is with exit `2`, so a typed `1` is never mistaken for index 1. An empty or whitespace-only answer is a
cancel: exit `1`, nothing printed.

```bash
options=("staging" "production")
status=0
choice="$(list "Deploy which environment?" "${options[@]}")" || status=$?
case $status in
  0) target="${options[$choice]}" ;;
  2) target="$choice" ;;
  *) error "Deployment cancelled"; exit 1 ;;
esac
```

Things to know about the channel:

* The helpers write no prompt to stderr on the channel (only the error lines above), so they need no `2>/dev/tty`
  there. Under the TUI, `/dev/tty` is the UI's own screen, so leave the redirect out of tools meant to run there.
* `range` and `editor` have no channel path; they always use the terminal, so they refuse under the TUI.
* `COYOTE_UI` is `repl` or `tui` when a human can answer and `headless` when nobody can. When it is `tui` and there is
  no channel, every helper that would use the terminal fails closed instead: exit `1` with
  `prompts are not available in the TUI without the reply channel` on stderr, and `guard_operation` and `guard_path`
  abort the operation they guard. A tool that reads `/dev/tty` itself stalls under the TUI for the same reason: the
  UI owns the keyboard and the screen.
* The channel path needs `jq`. File descriptor 9 is taken while the helpers are sourced, so don't use it in a tool
  that sources them.
* The channel answers one question at a time. Do not run two helpers at once (for example in background subshells)
  in the same tool.
* On Windows, under Git Bash or Cygwin, the helpers open the channel's named pipe through its `/proc` path for you.

# Why Examples Use `2>/dev/tty`
Coyote runs each tool as a subprocess and **captures the tool's stderr** into a buffer. When the wrapped command exits
non-zero, that buffer is attached to the tool result returned to the LLM as `error_json["stderr"]`.

All the interactive helpers below (`input`, `confirm`, `list`, `checkbox`, `password`, etc.) write their prompt text and
terminal escape sequences to stderr. Without redirection, the prompt leaks into the LLM-visible error JSON the next time
your tool exits non-zero, which can produce hallucinations where the model "sees" a confirmation prompt that was meant 
for the user.

**The fix is to send the helper's stderr straight to the user's terminal:**

```bash
answer=$(confirm "Proceed?" 2>/dev/tty)
```

Helpers read user input from `/dev/tty` directly, so the redirect only affects the *output* (the prompt itself). Every
example below uses this pattern. Copy it as-is whenever you wrap a helper in `$(...)`.

> `guard_operation` and `guard_path` already apply this redirect internally so you do **not** need `2>/dev/tty` when
> calling them.

# Included Utility Functions
Below are the built-in bash prompt helpers that can be used to enhance user interaction with your tool scripts.

## input
Prompt for text input

![Prompt Utils Input](./images/tools/prompt-utils-input.png)

**Example With Validation:**
```bash
text=$(with_validation 'input "Please enter something:"' validate_present 2>/dev/tty)
```

**Example Without Validation:**
```bash
text=$(input "Please enter something:" 2>/dev/tty)
```

## confirm
Show a confirm dialog with options for yes/no

![Prompt Utils Confirm](./images/tools/prompt-utils-confirm.png)

**Example:**
```bash
confirmed=$(confirm "Do the thing?" 2>/dev/tty)
if [[ $confirmed == "0" ]]; then echo "No"; else echo "Yes"; fi
```

## list
Renders a text based list of options that can be selected by the user using up, down, and enter
keys that then returns the chosen option.

![Prompt Utils List](./images/tools/prompt-utils-list.png)

**Example:**
```bash
options=("one" "two" "three" "four")
choice=$(list "Select an item" "${options[@]}" 2>/dev/tty)
echo "Your choice: ${options[$choice]}"
```

## checkbox
Render a text based list of options, where multiple options can be selected by the user using down, up,
and enter keys that then returns the chosen options.

![Prompt Utils Checkbox](./images/tools/prompt-utils-checkbox.png)

**Example:**
```bash
options=("one" "two" "three" "four")
checked=$(checkbox "Select one or more items" "${options[@]}" 2>/dev/tty)
echo "Your choices: ${checked}"
```

## password
Show a password prompt displaying stars for each character typed.

![Prompt Utils Password](./images/tools/prompt-utils-password.png)

**Example With Validation:**
```bash
validate_password() {
  if [[ ${#1} -lt 10 ]]; then
    echo "Password must be at least 10 characters"
    exit 1
  fi
}
pass=$(with_validate 'password "Enter your password"' validate_password 2>/dev/tty)
```

**Example Without Validation:**
```bash
pass="$(password "Enter your password:" 2>/dev/tty)"
```

## editor
Open the default editor (`$EDITOR`); if none is set, default back to `vi`

**Example:**
```bash
text=$(editor "Please enter something in the editor" 2>/dev/tty)
echo -e "You wrote:\n${text}"
```

## with_validate
Evaluate the given prompt command with validation. This prompts the user for input until the
validation functions returns 0.

![Prompt Utils With-validate](./images/tools/prompt-utils-with-validate.png)

**Example:**
```bash
# Using the built-in 'validate_present' validator
text=$(with_validate 'input "Please enter something and confirm with enter"' validate_present 2>/dev/tty)

# Using a custom validator; e.g. for password
validate_password() {
  if [[ ${#1} -lt 10 ]]; then
    echo "Password needs to be at least 10 characters"
    exit 1
  fi
}
pass=$(with_validate 'password "Enter random password"' validate_password 2>/dev/tty)
```

## validate_present
Validate that the prompt returned a value.

![Prompt Utils Validate-Present](./images/tools/prompt-utils-validate-present.png)

**Example:**
```bash
text=$(with_validate 'input "Please enter something and confirm with enter"' validate_present 2>/dev/tty)
```

## detect_os
Detect the current OS.

Returns one of the following:

* `solaris`
* `macos`
* `linux`
* `bsd`
* `windows`
* `unknown`

**Example:**
```bash
detect_os
```

## get_opener
Determines the Os-specific file opening command (i.e. the command to open anything)

**Example:**
```bash
# Returns 'xdg-open'
get_opener
```

## open_link
Opens the given link in the default browser

**Example:**
```bash
open_link https://www.google.com
```

## guard_operation
Prompt for permission to run an operation.

Usage: `guard_operation [question] [operation]`. The question defaults to `Are you sure you want to continue?`. When
an operation is given, the question sent is the question, a newline and the operation, so "Yes for this session"
covers only that exact operation; a different operation asks again.

Can be disabled by setting the environment variable `AUTO_CONFIRM` to any non-empty value,
or by starting Coyote with `--dangerously-skip-permissions` (which sets `AUTO_CONFIRM=true`
for the entire session, including all spawned tools and agents). Use the flag with care!
It disables *every* `guard_*` prompt for the invocation.

**Example:**
```bash
guard_operation "Execute SQL?" "$argc_query"
_run_sql "$argc_query"
```

## guard_path
Prompt for permission to perform path operations.

Usage: `guard_path <path> <question>`. It asks only for a path outside the working directory. The resolved path is
added on the line after the question unless the question already names it, so "Yes for this session" covers only that
exact path; a different path asks again.

Can be disabled by setting the environment variable `AUTO_CONFIRM` to any non-empty value,
or by starting Coyote with `--dangerously-skip-permissions` (which sets `AUTO_CONFIRM=true`
for the entire session, including all spawned tools and agents). Use the flag with care!
It disables *every* `guard_*` prompt for the invocation.

**Example:***
```bash
guard_path "$target_path" "Remove '$target_path'?"
rm -rf "$target_path"
```

## patch_file
Patch a file and show a diff using the default diff viewer. Uses git diff syntax.

**Example:**
```bash
new_contents="$(patch_file "$path" file.patch)"
```

## error
Log an error. The message goes to stdout.

![Prompt Utils Error](./images/tools/prompt-utils-error.png)

## warn
Log a warning

![Prompt Utils Warning](./images/tools/prompt-utils-warning.png)

## info
Log info

![Prompt Utils Info](./images/tools/prompt-utils-info.png)

## debug
Log a debug message

![Prompt Utils Debug](./images/tools/prompt-utils-debug.png)

## trace
Log a trace message

![Prompt Utils Trace](./images/tools/prompt-utils-trace.png)

## Colored Output
The following commands allow users to output text in specific colors.

* `red`
* `green`
* `gold`
* `blue`
* `magenta`
* `cyan`
* `white`

**Example:**
```bash
red "This will be red"
yellow "This will be yellow"
```
