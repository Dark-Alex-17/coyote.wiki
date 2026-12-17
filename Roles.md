When customizing the behavior or LLMs, we use roles to "constrain" the responses or behavior of the LLM to whatever
purpose we desire. 

Think of them kind of like a baby: That baby can grow up to do anything! Be a resume builder, teacher, engineer, etc.

The only difference is that with roles, we're explicitly telling the LLM what we want it to be. Also: the LLM is already
grown up so we don't have to wait!

> Roles can disable the memory system for their scope by setting `memory: false` in their frontmatter. 
> See [Memory](Memory) for the full toggle cascade.

![Role demo in the TUI](./images/roles/tui-code.gif)

In the [REPL](REPL):

![Role demo](./images/roles/code.gif)

---

# Role Definition
Roles in Coyote are Markdown files that live in the `roles` directory of your Coyote configuration. Coyote configuration 
locations vary between systems, so you can use the following command to find the location of your roles configuration
directory:

```shell
coyote --info | grep 'roles_dir' | awk '{print $2}'
```

All role configuration files have two parts: The metadata header, and the instructions.

**Example:** An expert resume builder role that specializes in helping users build and refine their resumes.
```markdown
---
# This is the metadata header
name: resume-builder
model: openai:gpt-4o
temperature: 0.2
top_p: 0
enabled_tools: fs_ls,fs_cat
enabled_mcp_servers: github
---
<!-- This is the instructions -->
You are an expert resume builder.
```

To see a full example configuration for a role, refer to the [example role configuration](https://github.com/Dark-Alex-17/coyote/blob/main/config.role.example.md) 
file in the root of the repo.

## Metadata Header
The metadata header in all role configuration files is completely optional. It lets you define role-specific settings
for each role that make the model work the way you want for your role. This includes things like forcing your role to
always use a specific model, set of tools, and tailoring the hyperparameters of the model for your role.

The header consists of a YAML-formatted list of settings that let you customize the model behavior for your role. These 
settings sit between `---` separators in your role configuration so Coyote knows they're not part of the instructions you 
want to feed the model.

The following table lists the available configuration settings and their default values (if undefined):

| Setting                    | Default                                                        | Description                                                                                                   |
|----------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| `name`                     | The name of the role markdown file                             | The name of the role                                                                                          |
| `model`                    | Default configured model or currently in-use model (REPL mode) | The preferred model to use with this role                                                                     |
| `temperature`              | Default `temperature` for the preferred model                  | Controls the creativity and randomness of the model's responses                                               |
| `top_p`                    | Default `top_p` for the preferred model                        | Alternative way to control the model's output diversity, affecting the <br>probability distribution of tokens |
| `reasoning_effort`         | `null`                                                         | Reasoning effort level for models that support configurable reasoning. Supported values vary by model (e.g. `low`, `medium`, `high`). See `models.yaml` for per-model levels |
| `enabled_tools`            | Global setting for `enabled_tools`                             | The tools that this role utilizes. Accepts either a YAML list or a comma-separated string                     |
| `enabled_mcp_servers`      | Global setting for `enabled_mcp_servers`                       | The MCP servers that this role utilizes. Accepts either a YAML list or a comma-separated string               |
| `mcp_tools`                | `null` (no role-level filter)                                  | Per-server MCP tool whitelists. A YAML map of server name to tool-name patterns (`*`/`?` globs); each value accepts a YAML list or a comma-separated string, and a bare `null` value blocks all of that server's tools. See [Restricting MCP Tools](MCP-Servers#restricting-mcp-tools-tool-whitelists) |
| `skills_enabled`           | Global setting for `skills_enabled`                            | Master switch for [skills](Skills) under this role. Set to `false` to hide all skills                         |
| `enabled_skills`           | Global setting for `enabled_skills`                            | The [skills](Skills) this role activates. Accepts either a YAML list or a comma-separated string              |
| `auto_continue`            | Global setting for `auto_continue`                             | Enable the [Todo System](TODO-System) auto-continuation for this role                                         |
| `max_auto_continues`       | Global setting for `max_auto_continues`                        | Maximum number of automatic continuations before stopping                                                     |
| `inject_todo_instructions` | Global setting for `inject_todo_instructions`                  | Inject default todo tool usage instructions into the system prompt                                            |
| `continuation_prompt`      | Global setting for `continuation_prompt`                       | Custom prompt used when auto-continuing                                                                       |
| `prompt`                   | `null`                                                         | See [Prompt Types](#prompt-types) for detailed usage                                                          | 

**Example: A role restricted to read-only GitHub access**
```markdown
---
enabled_mcp_servers: github
mcp_tools:
  github: get_*,list_*,search_*   # a YAML list works too
---
```

The `mcp_tools` map stacks with the other filter layers (`allowedTools` in `mcp.json`, session-level `.set` maps,
etc.) and can only narrow them. Note that sessions do **not** inherit the role's map: the role layer applies on its
own whenever the role is active, and session-level maps come only from `.set mcp_tools.<server>`. See
[Restricting MCP Tools](MCP-Servers#restricting-mcp-tools-tool-whitelists) for the full model.

## Instructions
The instructions for a role is what you use to tell the model how you want it to behave. This typically consists of one 
or two sentences, but can be more. To see some examples, look at the [built-in roles](https://github.com/Dark-Alex-17/coyote/blob/main/assets/roles) to see how they are defined.

**Pro-Tip:** The struggle to create good instructions for a role (or any other kind of instructions for your model) is 
so common, that Coyote comes with a role to help you write instructions for roles! Simply invoke the role to start 
creating a role with the `create-prompt` role:

```shell
coyote -r create-prompt
```

## Special Case: Metadata Header Only
When instructions are defined, the metadata header is optional. However sometimes we want a way to enable specific 
functions or MCP servers when prompting different models. In this situation, you need only specify the metadata header 
to just enable these settings as you like.

**Example: Role that enables all filesystem tools**
`roles/filesystem-functions.md`
```markdown
---
enabled_tools: fs_ls,fs_cat,fs_mkdir,fs_patch,fs_write
---
```

**Example: Role that enables the GitHub MCP server with the ollama:deepseek-r1 model**
`roles/github.md`
```markdown
---
model: ollama:deepseek-r1
enabled_mcp_servers: github
---
```

For more examples of this special use case of roles, you can look at the role configuration files for the following
built-in roles:

* [explain-shell](https://github.com/Dark-Alex-17/coyote/blob/main/assets/roles/explain-shell.md) - Explains cryptic shell commands in natural language
* [functions](https://github.com/Dark-Alex-17/coyote/blob/main/assets/roles/functions.md) - Enables all available functions (i.e. all globally `visible_functions`)
* [mcp-servers](https://github.com/Dark-Alex-17/coyote/blob/main/assets/roles/mcp-servers.md) - Enables all available MCP servers

# Special Variables
Coyote has a set of built-in special variables that it will inject into your role's instructions if it finds them in the 
`{{variable_name}}` syntax. The available special variables are listed below:

| Name            | Description                                               | Example                    |
|-----------------|-----------------------------------------------------------|----------------------------|
| `__os__`        | Operating system name                                     | `linux`                    |
| `__os_family__` | Operating system family                                   | `unix`                     |
| `__arch__`      | System architecture                                       | `x86_64`                   |
| `__shell__`     | The current user's default shell                          | `bash`                     |
| `__locale__`    | The current user's preferred language and region settings | `en-US`                    |
| `__now__`       | Current timestamp in ISO 8601 format                      | `2025-11-07T10:15:44.268Z` |
| `__cwd__`       | The current working directory                             | `/tmp`                     |

# Prompt Types
In Coyote, you can also create roles with pre-configured prompts so you can template prompts for your use cases. This is 
the purpose of the `prompt` field in the role's metadata header. 

There's three types of prompts you can create:

## Embedded Prompts
Embedded prompts let you create templated prompts for any input given to it. They are ideal for concise, input-driven
replies from the model. The input that users pass to Coyote are injected into your prompt via a `__INPUT__` placeholder in 
your prompt.

**Example: Role to convert the given input to TOML**
`roles/convert-to-toml.md`
```markdown
---
prompt: convert __INPUT__ to TOML
---
Convert the given input to TOML format. Exclude any markdown formatting or code blocks and only output code.
```
Usage:
```shell
$ coyote -r json-to-toml '{"test":"hi me"}'
test = "hi me"
```

Without the instructions (i.e. the prompt after the metadata header), this role would simply generate the following 
message for the model:

```json
[
  {"role":  "user", "content": "convert {\"test\":\"hi me\"} to TOML"}
]
```

## System Prompts
System prompts let you set the general context of the LLMs behavior. This is no different than other system prompts you
define in ChatGPT, Claude, Open WebUI, etc.

They are essentially Embedded Prompts without an `__INPUT__` placeholder.

**Example: Role to convert all input words to emoji**
`roles/emoji.md`
```markdown
---
prompt: convert my words to emojis
---
Convert all given input words into emojis
```
Usage:
```shell
$ coyote -r emoji music joy
```

The model answers with a musical-note emoji and a smiling-face emoji.

Without the instructions (i.e. the prompt after the metadata header), this role would simply generate the following 
messages for the model:

```json
[
  {"role": "system", "content":  "convert my words to emojis"},
  {"role": "user", "content":  "music joy"}
]
```

## Few-Shot Prompt
[Few-Shot prompting](https://www.promptingguide.ai/techniques/fewshot) is a technique to enable in-context learning for LLMs by providing examples in the prompt to steer 
the model to better performance. In Coyote, this is done as an extension of System Prompts.

**Example: Role to output code only**
`roles/code-generator.md`
~~~markdown
---
prompt: |-
    Output code only without comments or explanations.
    ### INPUT:
    async sleep in js
    ### OUTPUT:
    ```javascript
    async function timeout(ms) {
      return new Promise(resolve => setTimeout(resolve, ms));
    }
    ```
---
Output code only in response to the user's request
~~~
Usage:
~~~shell
$ coyote -r code-generator python add two numbers
```python
# Function to add two numbers
def add_numbers(num1, num2):
    return num1 + num2

# Example usage
number1 = 5
number2 = 7

result = add_numbers(number1, number2)
print(f"The sum of {number1} and {number2} is {result}.")
```
~~~

Without the instructions (i.e. the prompt after the metadata header), this role would simply generate the following
messages for the model:

```json
[
  {"role": "system", "content": "Output code only without comments or explanations."},
  {"role": "user", "content": "async sleep in js"},
  {"role": "assistant", "content": "```javascript\nasync function timeout(ms) {\n  return new Promise(resolve => setTimeout(resolve, ms));\n}\n```"},
  {"role": "user", "content": "python add two numbers"}
]
```

# The Roles Pop-up
In the [TUI](TUI#pop-ups), `.role` on its own (or `Alt+O`, then `r`) opens the roles pop-up. It lists your roles
(`Yours`) and the [built-in roles](#built-in-roles), with each role's model and the start of its prompt. The details
pane shows the role's file, its model, temperature and tools, and its prompt.

![The roles pop-up in the TUI](./images/roles/tui-roles-popup.gif)

| Key     | Action                                                                     | Same as          |
|---------|----------------------------------------------------------------------------|------------------|
| `Enter` | Close the pop-up and switch to the role                                    | `.role <name>`   |
| `n`     | Make a role: type its name, then it opens in your editor                   | `.role <name>`   |
| `D`     | Delete one of your roles, after a dialog (built-in roles can't be deleted) |                  |
| `x`     | Exit the session you are in                                                | `.exit session`  |
| `c`     | Put `.role <name>` in the composer without running it                      |                  |

Roles can't change inside a session or an agent, so there `Enter` and `n` are off and the details pane says why; in a
session, `x` leaves it first. Switching, making a role and exiting the session wait while a turn runs
(`Wait for the reply to finish`); deleting a role only removes its file, so it works during a turn too.

# Built-In Roles
Coyote comes packaged with some useful built-in roles. These are also good examples if you're looking for more examples on
how to make your own roles, so be sure to check out the [built-in role definitions](https://github.com/Dark-Alex-17/coyote/blob/main/assets/roles) if you're looking 
for more examples.

* `atlassian`: Interact with Atlassian products (Jira, Confluence) using natural language
* `code`: Generates code (used by `coyote -c`)
* `create-prompt`: Creates a prompt based on the user's input
* `create-title`: Creates 3-6 word titles based on the user's input
* `diagnose`: Autonomously diagnoses and fixes technical issues (services, networking, containers, OS) by running diagnostic commands itself
* `explain-shell`: Explains shell commands
* `functions`: Enable all globally-visible functions
* `github`: Interact with GitHub using natural language
* `mcp-servers`: Enables all MCP servers
* `repo-analyzer`: Ask questions about the code repository in the current working directory
* `shell`: Convert natural language into shell commands (used by `coyote -e`)
* `slack`: Interact with Slack using natural language

# Temporary Roles
Coyote also enables you to create temporary roles that will be discarded once you're finished with them. This is done via
the `.temp-role` REPL command (previously named `.prompt`; that name now invokes [MCP server prompts](REPL#prompt---invoke-an-mcp-server-prompt))
or the `--temp-role` CLI flag (previously `--prompt`, which is now unbound):

![prompt role in the TUI](./images/roles/tui-prompt-role.gif)

In the [REPL](REPL):

![prompt role](./images/roles/prompt-role.gif)
