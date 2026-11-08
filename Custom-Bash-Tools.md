Coyote supports tools written in Bash. However, they must be written in a special format with special annotations in order 
for Coyote to be able to properly parse and utilize them. This formatting ensures that each Bash script is 
self-describing, and formatted in such a way that Coyote can anticipate how to execute it and what parameters to pass to 
it. This standardization also lets Coyote compile the script into a JSON schema that can be used to inform the LLM about 
how to use the tool.

Each Bash-based tool must follow a specific structure in order for Coyote to be able to properly compile and execute it:

* The tool must be a Bash script with a `.sh` file extension.
* The script must have the following comments:
    * `# @describe ...` comment at the top that describes the tool.
    * `# @env LLM_OUTPUT=/dev/stdout The output path` comment to describe the `LLM_OUTPUT` environment variable. This 
      syntax in particular assigns `/dev/stdout` as the default value for `LLM_OUTPUT`, so that if it's not set by Coyote, 
      the script will still function properly.
    * `# @option --option <value>  An example option` comments to define each option that the tool accepts.
        * Use `--flag` syntax for boolean flags.
        * Use `--option <value>` syntax for options that accept a value.
        * Use `--option <value1,value2>` syntax for options that accept multiple values (i.e. arrays).
* The script must have a `main` function
* The `main` function must redirect the return value to the `>> "$LLM_OUTPUT"` environment variable.
    * This is necessary because Coyote relies on the `$LLM_OUTPUT` environment variable to capture the output of the tool.

Essentially, you can think of the Bash-based tool script as just a normal Bash script that uses special comments to 
define a CLI.
* The `# @env LLM_OUTPUT=/dev/stdout` comment to define the `$LLM_OUTPUT` environment variable (good practice)
* A `# @describe`
* And a `main` function that writes to `$LLM_OUTPUT`

## Execution Environment

A few things to know about how Coyote runs your tool's subprocess:

* **`stdin` is `/dev/null`.** Tools must not read from standard input. Anything that blocks on stdin (interactive
  editors, `read` without `</dev/tty`, watch-mode test runners) will see EOF immediately instead of hanging the
  session. Interactive prompts that genuinely need the user should read from `/dev/tty` directly.
* **Every tool call has a wall-clock cap** controlled by the `tool_timeout` config key or the `COYOTE_TOOL_TIMEOUT`
  environment variable (the environment variable takes precedence; default: `1800` seconds; `0` = unlimited). If the
  tool exceeds it, the process is killed and a `tool_call_error` is returned to the model, and the session keeps
  going. See [Environment Variables](Environment-Variables).
* **`COYOTE_CURRENT_MODEL` identifies the session's active model.** Every tool subprocess (foreground tool calls and
  `job__start` background jobs alike) receives the running session's model in `client:name` form (e.g.
  `claude:claude-opus-5`). Tools can use it to adapt behavior to the model driving the session. The bundled
  `web_search_coyote.sh` uses it to run native web search on the current model when supported. Read it defensively
  (`"${COYOTE_CURRENT_MODEL:-}"`); agent-declared `variables:` envs with the same name take precedence.
* **`LLM_ATTACHMENTS` names a file for image paths.** Append image paths to it, one per line, to attach those images
  to the tool result. It may be unset, so guard every use. See
  [Attaching images with `LLM_ATTACHMENTS`](#attaching-images-with-llm_attachments).

The following section explains how you can add parameters to your bash functions and how to test out your scripts.

---

# Coyote Bash Tools Syntax
Coyote Bash tools work via `@___` annotations that describe specific functionality of a script. The following reference
explains the general syntax of these annotations and how to use them to create a CLI that Coyote can recognize.

Refer to the [Execute and Test Your Bash Tools](#execute-and-test-your-bash-tools) section to learn how to test out your Bash tools
without needing to go through Coyote itself.

It's important to note that any functions prefixed with `_` are not sent to the LLM, so they will be invisible to the 
LLM at runtime.

## Metadata:
You can define different metadata about your script to help Coyote understand its dependencies and purpose.

```bash
# Use the `@meta require-tools` annotation to specify any external tools that your script depends on.
# @meta require-tools jq,yq

# Use the `@describe` annotation to describe the purpose of the script.
# @describe A tool to interact with things
```

## Environment Variables:
```bash
###########################
## Environment Variables ##
###########################

# Use `@env` to define environment variables that the script uses.
# @env LLM_OUTPUT=/dev/stdout                          The output path, with a default value of '/dev/stdout' if not set.
# @env OPTIONAL                                        An optional environment variable
# @env REQUIRED!                                       A required environment variable
# @env DEFAULT_VALUE=default                           An environment variable with a default value if unset.
# @env DEFAULT_FROM_FN=`_default_env_fn`               An environment variable with a default value calculated from a function if unset.
# @env CHOICE[even|odd]                                An environment variable that, if set, must be set to either `even` or `odd`
# @env CHOICE_WITH_DEFAULT[=even|odd]                  An environment variable that, if set, must be set to either `even` or `odd`, and defaults to `even` when unset
# @env CHOICE_FROM_FN[`_choice_env_fn`]                An environment variable that, if set, must be set to one of the values returned by the `_choice_fn` function.

# Example variable usage:
export CHOICE=even
# ./script.sh
main() {
  [[ $CHOICE == "even" ]] || { echo "The value of the 'CHOICE' env var is not 'even'" >> "$LLM_OUTPUT" && exit 1 }
}

# Coyote does not pass functions prefixed with `_` to the LLM, so these are essentially `private` functions
_default_env_fn() {
  echo "calculated default env value"
}

# Coyote does not pass functions prefixed with `_` to the LLM, so these are essentially `private` functions
_choice_env_fn() {
  echo even
  echo odd
}
```

## Arguments:
When referencing an argument defined via the `@arg` annotation, you can access its value using the `argc_<argument_name>` variable that
is created at runtime.

```bash
###############
## Arguments ##
###############

# Use `@arg` To define positional arguments for your script.
# To reference an argument within your script, use the `argc_<argument_name>` variable.
# @arg optional                                             Optional argument
# @arg required!                                            Required argument
# @arg multi_value*                                         An argument that accepts multiple values (e.g. './script.sh one two three')
# @arg multi_value_required+                                An argument that is required and accepts multiple values
# @arg value_notated <VALUE>                                An argument that explicitly specifies the name for documentation (e.g. Usage: ./script.sh [VALUE])
# @arg default=default                                      An argument with a default value if unset
# @arg default_from_fn=`_default_arg_fn`                    An argument with a default value calculated from a function if unset
# @arg choice[even|odd]                                     An argument that, if set, must be set to either `even` or `odd`
# @arg required_choice+[even|odd]                           An required argument that must be set to either `even` or `odd`
# @arg default_choice[=even|odd]                            An argument that if unset defaults to 'even', but if set must be either `even` or `odd`
# @arg multi_value_choice*[even|odd]                        An argument that, if set, must be set to either `even` or `odd`, and accepts multiple values
# @arg choice_fn[`_choice_arg_fn`]                          An argument that, if set, must be set to one of the values returned by the `_choice_arg_fn` function.
# @arg choice_fn_no_valid[?`_choice_arg_fn`]                An argument that, if set, can be set to one of the values returned by the `_choice_arg_fn` function,
#                                                           but does not validate the value.
# @arg multi_choice_fn*[`_choice_arg_fn`]                   An argument that, if set, must be set to one of the values returned by the `_choice_arg_fn` function,
#                                                           and accepts multiple values.
# @arg multi_choice_comma_fn*,[`_choice_arg_fn`]            An argument that, if set, must be set to one of the values returned by the `_choice_arg_fn` function,
#                                                           and accepts multiple values in the form of a comma-separated list
# @arg capture_arg~                                         An argument that captures all remaining args passed to the script

# Example usage 1: ./script.sh something_required
main() {
  [[ $argc_required == "something_required" ]] || { echo "The value of the 'required' arg is not 'something_required'" >> "$LLM_OUTPUT" && exit 1 }
}

# Example usage 2: ./script.sh this is a test
main() {
  [[ "${argc_multi_value[*]}" == "this is a test" ]] || { echo "The value of the 'multi_value' arg is not 'this is a test'" >> "$LLM_OUTPUT" && exit 1 }
}


# Coyote does not pass functions prefixed with `_` to the LLM, so these are essentially `private` functions
_default_arg_fn() {
  echo "default arg value"
}

# Coyote does not pass functions prefixed with `_` to the LLM, so these are essentially `private` functions
_choice_arg_fn() {
  echo even
  echo odd
}
```

## Flags:
To access the value of a flag defined via the `@flag` annotation, you can check the value of the `argc_<flag_name>` variable.

```bash
###########
## Flags ##
###########

# Use `@flag` to define boolean flags for your script
# To reference a flag within your script, use the `argc_<argument_name>` variable.
# @flag    --bool                              A boolean flag with only a long option
# @flag -b --bool                              A boolean flag with a short and long option
# @flag -b                                     A boolean flag with only a short option
# @flag    --multi*                            A boolean flag that can be used multiple times (e.g. '--multi --multi' will return '2')

# Example usage 1: ./script.sh --bool
main() {
  [[ $argc_bool == "1" ]] || { echo "The value of the 'bool' flag is not '1'" >> "$LLM_OUTPUT" && exit 1 }
}

# Example usage 2: ./script.sh --multi --multi
main() {
  [[ $argc_multi == "2" ]] || { echo "The value of the 'multi' flag is not 2" >> "$LLM_OUTPUT" && exit 1 }
}
```

## Options:
To access the value of an option defined via the `@option` annotation, you can check the value of the `argc_<option_name>` variable.

```bash
#############
## Options ##
#############

# Use `@option` to define flags that accept values
# To reference an option within your script, use the `argc_<argument_name>` variable.
# @option    --option                                     An option that accepts a value with only a long flag
# @option -o --option                                     An option that accepts a value with both a short and long flag
# @option -o                                              An option that accepts a value with only a short flag
# @option    --required                                   A required option that accepts a value
# @option    --multi*                                     An option that accepts multiple values                                      
# @option    --required-multi+                            An option that accepts multiple values and is required
# @option    --multi-comma*,                              An option that accepts multiple values in the form of a comma-separated list
# @option    --value <VALUE>                              An option that explicitly specifies the name for documentation (e.g. Usage: ./script.sh --value [VALUE])
# @option    --two-args <SRC> <DEST>                      An option that accepts two arguments and explicitly names them for documentation
#                                                         (e.g. Usage: ./script.sh --two-args [SRC] [DEST])
# @option    --unlimited-args <SRC> <DEST+>               An option that accepts an unlimited number of arguments and explicitly names them for documentation
#                                                         (e.g. Usage: ./script.sh --unlimited-args [SRC] [DEST ...])
# @option    --default=default                            An option that has a default value if unset
# @option    --default-from-fn=`_default_opt_fn`          An option that has a default value calculated from a function if unset
# @option    --choice[even|odd]                           An option that, if set, must be set to either `even` or `odd`
# @option    --choice-default[=even|odd]                  An option that, if unset, defaults to `even`, but if set must be either `even` or `odd`
# @option    --choice-multi*[even|odd]                    An option that, if set, must be set to either `even` or `odd`, and can be specified multiple times
#                                                         (e.g. ./script.sh --choice-multi even --choice-multi odd)
# @option    --required-choice-multi+[even|odd]           A required option that, must be set to either `even` or `odd`, and can be specified multiple times
# @option    --choice-fn[`_choice_opt_fn`]                An option that, if set, must be set to one of the values returned by the `_choice_opt_fn` function.`
# @option    --choice-fn-no-valid[?`_choice_opt_fn`]      An option that, if set, can be set to one of the values returned by the `_choice_opt_fn` function, with no validation
# @option    --choice-multi-fn*[`_choice_opt_fn`]         An option that, if set, must be set to one of the values returned by the `_choice_opt_fn` function,
#                                                         and can be specified multiple times
# @option    --choice-multi-comma*,[`_choice_opt_fn`]     An option that, if set, must be set to one of the values returned by the `_choice_opt_fn` function,
#                                                         and is specified as a comma-separated list
# @option    --capture~                                   An option that captures all remaining arguments passed to the script

# Example usage 1: ./script.sh --option some_value
main() {
  [[ $argc_option == "some_value" ]] || { echo "The value of the 'option' option is not 'some_value'" >> "$LLM_OUTPUT" && exit 1 }
}

# Example usage 2: ./script.sh --multi value1 --multi value2
main() {
  [[ "${argc_multi[*]}" == "value1 value2" ]] || { echo "The value of the 'multi' option is not 'value1 value2'" >> "$LLM_OUTPUT" && exit 1 }
}


# Coyote does not pass functions prefixed with `_` to the LLM, so these are essentially `private` functions
_default_opt_fn() {
  echo "calculated default option value"
}

# Coyote does not pass functions prefixed with `_` to the LLM, so these are essentially `private` functions
_choice_opt_fn() {
  echo even
  echo odd
}
```

## Subcommands (Agents only):
By default, if no `@cmd` annotations are defined, the script's `main` function is treated as the default command.
However, for agents, there can be many functions defined in one file, and thus it is useful to create subcommands
to organize your agent's tools.

```bash
#################
## Subcommands ##
#################

# Use the `@cmd` annotation to define subcommands for your script.
# @cmd List all files
list() {
  ls -la >> "$LLM_OUTPUT"
}

# @cmd Output the contents of the specified file
# @arg file! The file to output
cat() {
  cat "$argc_file" >> "$LLM_OUTPUT"
}

# Example usage 1: ./script.sh cat myfile.txt
```

# Execute and Test Your Bash Tools
Your bash tools are just normal bash scripts stored in the `functions/tools` directory. So you can execute and test them
directly by first having Coyote compile them so all this syntactic sugar means something.

This is achieved via the `coyote --build-tools` command.

## Example
Suppose we want to execute the `functions/tools/get_current_time.sh` script for testing.

We'd first make sure the script is visible in all contexts by ensuring it's in the `visible_tools` array in your global 
`config.yaml` file. This ensures Coyote builds the tool so it's ready to use in any context.

You can find the location of your global `config.yaml` file with the following command:

```shell
coyote --info | grep '^config_file' | awk '{print $2}'
```

Then, we can instruct Coyote to build the script so we can test it out:

```shell
coyote --build-tools
```

This will add additional boilerplate to the top of the script so that it can be executed directly.

Finally, we can now execute the script:

```bash
$ ./get_current_time.sh
Fri Oct 24 05:55:04 PM MDT 2025
```

# Reading argument values from `LLM_TOOL_RAW_JSON`

Coyote dispatches a bash tool call by converting the LLM's JSON arguments into shell `--option=<value>` flags via `jq`, 
then `eval`-ing the result. The flag values reach your `main` function as `argc_*` variables. For short, single-line 
values this works fine.

However, for **large multi-line values, or values dense with shell-significant characters** (markdown table pipes (`|`),
single quotes, em-dashes, etc.), the shell-quoting round-trip can occasionally drop characters or truncate the value 
before it reaches your `argc_*` variable. Symptoms include `argc_*` being shorter than what the LLM sent, or starting 
mid-content.

To sidestep the shell-quoting layer entirely, read the value directly from the raw JSON envelope that Coyote exports as 
the `LLM_TOOL_RAW_JSON` environment variable:

```bash
# shellcheck disable=SC2154
main() {
    argc_contents="$(jq -r '.contents' <<< "$LLM_TOOL_RAW_JSON")"
    argc_path="$(jq -r '.path' <<< "$LLM_TOOL_RAW_JSON")"

    # ... rest of your tool logic using $argc_contents and $argc_path
}
```

The `jq -r` ("raw") flag preserves every byte of the original LLM-sent value, including newlines, quotes, em-dashes, 
and shell-special characters, without any shell-quoting layer in between. This is the pattern Coyote's bundled 
`fs_write`, `fs_patch`, `execute_command`, `execute_sql_code`, and `send_mail` tools use for their large-payload 
options. The argc `# @option --foo!` directives stay in your script so Coyote can build the JSON schema for the LLM 
and validate the call, but your `main()` reads from `LLM_TOOL_RAW_JSON` instead of trusting argc's value capture.

## When to use this

- Your option's value can legitimately be many KB of text (file contents, code, email bodies, SQL queries).
- Your option's value can contain shell-significant characters in dense patterns (pipes, single quotes, ANSI escapes).
- You observe that `argc_<option>` is shorter than what the LLM sent, or has corruption near the beginning/middle of the 
  value.

If your tool only takes short string values (paths, IDs, search queries), you don't need the bypass. The standard argc 
flow handles those reliably.

## For agent-local tools

If you're writing tools inside an agent's `tools.sh` (under `<config_dir>/agents/<agent>/tools.sh`), the same value is 
exposed as `LLM_AGENT_RAW_JSON` (the raw JSON for the agent function call). The semantics are identical; only the 
variable name differs:

```bash
argc_some_field="$(jq -r '.some_field' <<< "$LLM_AGENT_RAW_JSON")"
```

---

# Output Handling and Common Pitfalls

Coyote captures your tool's result from the `$LLM_OUTPUT` file (not from stdout), and it applies a few rules that are
easy to trip over. The bundled `fs_*` tools follow the patterns below; your own tools should too.

## An empty result is shown to the model as `"DONE"`

When a tool exits `0` but writes **nothing** to `$LLM_OUTPUT`, Coyote has no content to return, so the model receives
the bare string `"DONE"`. The model cannot distinguish that from a broken tool. It has no idea whether the file was
empty, the search had no hits, or the script silently failed.

Always write *something* for every successful outcome, including the "nothing found" cases:

```bash
# BAD: a search that finds nothing writes nothing, so the model just sees "DONE"
main() {
    grep -rn "$argc_pattern" . >> "$LLM_OUTPUT"
}

# GOOD: empty results get an explicit, informative message
main() {
    local results
    results=$(grep -rn "$argc_pattern" . 2>/dev/null) || true
    if [[ -z "$results" ]]; then
        echo "No matches found for: $argc_pattern" >> "$LLM_OUTPUT"
        return 0
    fi
    echo "$results" >> "$LLM_OUTPUT"
}
```

The same applies to reading an empty file, listing an empty directory, or an offset/range that lands past the end of
the data. If a "no result" is a normal outcome, say so explicitly.

## Errors written to `$LLM_OUTPUT` are discarded on a non-zero exit

Coyote reads `$LLM_OUTPUT` **only when the tool exits `0`**. On a non-zero exit it instead returns
`Tool call '<name>' exited with code N` plus whatever the tool printed to **stdout/stderr**. The `$LLM_OUTPUT` file is
ignored. So the following hides your helpful message; the model only sees `exited with code 1`:

```bash
# BAD: the message lands in $LLM_OUTPUT, then the non-zero exit makes Coyote ignore it
main() {
    if [[ ! -d "$argc_path" ]]; then
        echo "Error: directory not found: $argc_path" >> "$LLM_OUTPUT"
        return 1
    fi
}
```

Use one of these instead:

```bash
# OPTION A (real errors): print to stderr, then exit non-zero.
# Coyote captures stderr and attaches it to the error the model sees.
main() {
    if [[ ! -d "$argc_path" ]]; then
        echo "Error: directory not found: $argc_path" >&2
        exit 1
    fi
}

# OPTION B (expected "empty"/"not found" outcomes that are not real failures):
# write the note to $LLM_OUTPUT and exit 0 so Coyote returns it as normal content.
main() {
    if [[ ! -d "$argc_path" ]]; then
        echo "No such directory: $argc_path" >> "$LLM_OUTPUT"
        return 0
    fi
}
```

## Preserve a file's final line when it has no trailing newline

Two common idioms silently drop the last line of a file that does not end in `\n`:

- `while IFS= read -r line; do ...; done` stops before the final unterminated line, because `read` returns non-zero on it.
- `wc -l` counts *newlines*, so it under-reports the line count by one for such files.

```bash
# BAD: drops the final line when the file ends without a newline; total is off by one
total=$(wc -l < "$file")
while IFS= read -r line; do
    printf '%s\n' "$line"
done < "$file"

# GOOD: `|| [[ -n "$line" ]]` processes the final unterminated line; awk counts it correctly
total=$(awk 'END { print NR }' "$file")
while IFS= read -r line || [[ -n "$line" ]]; do
    printf '%s\n' "$line"
done < "$file"
```

## Type numeric options with `<INT>` / `<NUM>`

An `@option` with no value notation compiles to a **string** in the JSON schema, so the model tends to send `"359"`
instead of `359`. Add an `<INT>` (integer) or `<NUM>` (floating point) notation so the schema advertises the right type:

```bash
# BAD: schema type is "string"; the model sends "359"
# @option --offset The line to start from

# GOOD: schema type is "integer"; the model sends 359
# @option --offset <INT> The line to start from
```

Your script still receives the value as text in `argc_offset` either way (Bash has no typed variables), but the schema
now guides the model and lets strict providers validate the call.

## Attaching images with `LLM_ATTACHMENTS`

A tool can hand images to the model, for example a chart it rendered or a screenshot it found. Coyote sets
`LLM_ATTACHMENTS` to a fresh temporary file path for each tool call. Append one image path per line to that file, and
once the tool exits `0`, Coyote attaches those images to the tool result so a model with `supports_vision` can view
them. The bundled `fs_read` and `fs_cat` tools use this to show image files to the model.

* **Paths** may be absolute or relative to the current directory, which the tool shares with Coyote.
* **Formats:** PNG, JPEG, GIF and WebP. Coyote checks the file content, then resizes the image to fit 2000 px and 5 MB,
  like every other [image input](REPL#vision-models-and-image-limits).
* **At most 5 images per result.** Extra paths are dropped with a note.
* **Only successful runs count.** On a non-zero exit, a timeout or an abort, the file is ignored.
* **Read after the tool exits:** the image files must still exist when the script ends, so do not delete them in an
  exit trap.
* **One path per line:** each line is trimmed, so a path with leading or trailing spaces, or one that contains a
  newline, cannot be reported.
* **May be unset:** background jobs started with `job__start` do not get `LLM_ATTACHMENTS`, and neither does a script
  you run by hand outside Coyote. Guard every use with `[[ -n "${LLM_ATTACHMENTS:-}" ]]`.

When a tool reports images, Coyote adds two keys to its result: `attached_images` lists every image that was attached,
and `image_notes` explains every path that was not (not found, not a supported image, over the limit, or a model
without vision support). These keys overwrite keys of the same name in the tool's own JSON output, and output that is
not a JSON object is wrapped as `{"output": ...}` first. A tool that reports no images returns its output unchanged.

A minimal tool that shows the model the newest PNG in a directory (it runs on the Bash 3.2 that ships with macOS):

```bash
#!/usr/bin/env bash
set -e

# @describe Show the newest PNG screenshot in a directory.
# @option --dir! The directory to look in

# @env LLM_OUTPUT=/dev/stdout The output path
# @env LLM_ATTACHMENTS The file to append image paths to (one per line) to attach them to the result

main() {
    local newest
    newest=$(ls -t "$argc_dir"/*.png 2>/dev/null | head -n 1) || true
    if [[ -z "$newest" ]]; then
        echo "No PNG files in $argc_dir" >> "$LLM_OUTPUT"
        return 0
    fi
    if [[ -n "${LLM_ATTACHMENTS:-}" ]]; then
        printf '%s\n' "$newest" >> "$LLM_ATTACHMENTS"
        echo "Newest screenshot: $newest (see attached_images or image_notes in this result)" >> "$LLM_OUTPUT"
    else
        echo "Newest screenshot: $newest (images cannot be attached in this context)" >> "$LLM_OUTPUT"
    fi
}
```

---

# Prompt Helpers
It's often useful to create interactive prompts for our bash tools so that our tools can get input from
users.

To accommodate this, Coyote provides a set of prompt helper functions that can be referenced and used within your Bash
tools.

For more information, refer to the [Bash Prompt Helpers documentation](Bash-Prompt-Helpers).
