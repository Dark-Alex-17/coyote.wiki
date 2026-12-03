Coyote's Todo System is a built-in task tracking feature designed to improve the reliability and effectiveness of LLM
interactions, especially with smaller models. It provides structured task management that helps models:

- Break complex tasks into manageable steps
- Track progress through multistep workflows
- Automatically continue work until all tasks are complete
- Avoid forgetting steps or losing context

![Todo panel in the TUI](./images/agents/tui-todo-system.png)

In the [REPL](REPL):

![Todo System Example](./images/agents/todo-system.png)

# Why Use the Todo System?
Smaller language models often struggle with:
- **Context drift**: Forgetting earlier steps in a multi-step task
- **Incomplete execution**: Stopping before all work is done
- **Lack of structure**: Jumping between tasks without clear organization

The Coyote Todo System addresses these issues by giving the model explicit tools to plan, track, and verify task completion.
The system automatically prompts the model to continue when incomplete tasks remain, ensuring work gets finished.

# How It Works
1. **Planning Phase**: The model initializes a todo list with a goal and adds individual tasks
2. **Execution Phase**: The model works through tasks, marking each done immediately after completion
3. **Continuation Phase**: If incomplete tasks remain, the system automatically prompts the model to continue
4. **Completion**: When all tasks are marked done, the workflow ends naturally

The todo state is preserved across the conversation (and any compressions), and injected into continuation prompts,
keeping the model focused on remaining work.

# Where It Works

The Todo System works in **all contexts** where function calling is enabled:

| Context        | How to Enable                                                                  |
|----------------|--------------------------------------------------------------------------------|
| **Global**     | Set `auto_continue: true` in your `config.yaml`                               |
| **Roles**      | Add `auto_continue: true` to the role's metadata header                        |
| **Sessions**   | Use `.set auto_continue true` or set it in the session's YAML                  |
| **Agents**     | Set `auto_continue: true` in the agent's `config.yaml` (agent-specific config) |
| **REPL**       | Use `.set auto_continue true` at runtime                                       |

When multiple levels are configured, the following precedence applies:

```
Agent config > Session config > Role config > Global config > Default (false)
```

> **Note:** The Todo System requires `function_calling_support: true` (the default) to work, since todo tracking
> is implemented via tool calls.

# Configuration Options

## Global Configuration
The Todo System can be configured globally in your `config.yaml`:

| Setting                    | Type    | Default     | Description                                                             |
|----------------------------|---------|-------------|-------------------------------------------------------------------------|
| `auto_continue`            | boolean | `false`     | Enable automatic continuation when incomplete todos remain              |
| `max_auto_continues`       | integer | `10`        | Maximum number of automatic continuations before stopping               |
| `inject_todo_instructions` | boolean | `true`      | Inject the default todo tool usage instructions into the system prompt  |
| `continuation_prompt`      | string  | (see below) | Custom prompt used when auto-continuing                                 |

### Example Global Configuration
```yaml
# config.yaml
auto_continue: true              # Enable auto-continuation globally
max_auto_continues: 15           # Allow up to 15 automatic continuations
inject_todo_instructions: true   # Include todo instructions in system prompt
continuation_prompt: null        # Use the built-in default (or set a custom string)
```

## Role Configuration
Roles can opt into auto-continuation via their metadata header. All four settings can be overridden at the role
level, with unset values falling through to the global config.

```markdown
---
auto_continue: true
max_auto_continues: 5
inject_todo_instructions: true
continuation_prompt: "Continue with the next task."
---
You are a helpful coding assistant.
```

## Session Configuration
Sessions can override all auto-continuation settings. These are persisted in the session's YAML file:

```yaml
auto_continue: true
max_auto_continues: 10
inject_todo_instructions: true
continuation_prompt: null
```

You can also change these at runtime using `.set` (see [Runtime Settings](#runtime-settings) below).

## Agent Configuration
Agents have the richest configuration, with all four settings available in `<coyote-config-dir>/agents/<agent-name>/config.yaml`:

```yaml
# agents/my-agent/config.yaml
auto_continue: true              # Enable auto-continuation
max_auto_continues: 15           # Allow up to 15 automatic continuations
inject_todo_instructions: true   # Include todo instructions in system prompt
continuation_prompt: |           # Optional: customize the continuation prompt
  [CONTINUE]
  You have unfinished tasks. Proceed with the next pending item.
  Do not explain; just execute.
```

When an agent is active, its configuration takes full precedence over session, role, and global settings.

## Default Continuation Prompt
If `continuation_prompt` is not specified, the following default is used:

```
[SYSTEM REMINDER - TODO CONTINUATION]
You have incomplete tasks. Rules:
1. BEFORE marking a todo done: verify the work compiles/works. No premature completion.
2. If a todo is broad (e.g. "implement X and implement Y"): break it into specific subtasks FIRST using todo__add, then work on those.
3. Each todo should be atomic and be "single responsibility" - completable in one focused action.
4. Continue with the next pending item now. Call tools immediately.
```

## Runtime Settings
You can toggle auto-continuation settings at runtime using the `.set` command in the REPL:

| Command                                       | Description                                                        |
|-----------------------------------------------|--------------------------------------------------------------------|
| `.set auto_continue true`                     | Enable auto-continuation for the current session (or globally)     |
| `.set auto_continue false`                    | Disable auto-continuation                                          |
| `.set max_auto_continues 20`                  | Change the maximum number of continuations                         |
| `.set inject_todo_instructions false`          | Disable injection of default todo instructions into system prompt  |
| `.set continuation_prompt <text>`             | Set a custom continuation prompt (supports multi-word values)      |
| `.set continuation_prompt null`               | Reset continuation prompt to the built-in default                  |

When a session is active, `.set auto_continue` and `.set max_auto_continues` modify the session config.
Otherwise, they modify the global config for the remainder of the REPL session.

When you enable `auto_continue` via `.set`, the todo tools are automatically made available without needing to
restart or reload.

# Available Tools
When `inject_todo_instructions` is enabled (the default), the model has access to five built-in todo management tools:

## `todo__init`
Initialize a new todo list with a goal. Clears any existing todos.

**Parameters:**
- `goal` (string, required): The overall goal to achieve when all todos are completed

**Example:**
```json
{"goal": "Refactor the authentication module"}
```

## `todo__add`
Add a new todo item to the list.

**Parameters:**
- `task` (string, required): Description of the todo task

**Example:**
```json
{"task": "Extract password validation into separate function"}
```

**Returns:** The assigned task ID

## `todo__done`
Mark a todo item as done by its ID.

**Parameters:**
- `id` (integer, required): The ID of the todo item to mark as done

**Example:**
```json
{"id": 1}
```

## `todo__list`
Display the current todo list with status of each item.

**Parameters:** None

**Returns:** The full todo list with goal, progress, and item statuses

## `todo__clear`
Clear the entire todo list and reset the goal. Use when the current task has been canceled or invalidated.

**Parameters:** None

**Returns:** Confirmation that the todo list was cleared

## REPL Command: `.clear todo`
You can also clear the todo list manually from the REPL by typing `.clear todo`. This is useful when:
- You gave a custom response that changes or cancels the current task
- The model is stuck in auto-continuation with stale todos
- You want to start fresh

This command is available in all contexts (agents, sessions, roles, or bare mode) as long as `auto_continue`
is enabled. If auto-continuation isn't enabled, the command will display an error message.

# Auto-Continuation
When `auto_continue` is enabled, Coyote automatically sends a continuation prompt if:

1. The model's response completes (model stops generating)
2. There are incomplete tasks in the todo list
3. The continuation count hasn't exceeded `max_auto_continues`
4. The response isn't identical to the previous continuation (prevents loops)

## What Gets Injected
Each continuation prompt includes:
- The continuation prompt text (default or custom)
- The current todo list state showing:
  - The goal
  - Progress (e.g., "3/5 completed")
  - Each task with status (done, pending)

**Example continuation context:**
```
[SYSTEM REMINDER - TODO CONTINUATION]
You have incomplete tasks. Rules:
1. BEFORE marking a todo done: verify the work compiles/works. No premature completion.
2. If a todo is broad: break it into specific subtasks FIRST using todo__add, then work on those.
3. Each todo should be atomic and be "single responsibility" - completable in one focused action.
4. Continue with the next pending item now. Call tools immediately.

Goal: Refactor the authentication module
Progress: 2/4 completed
  done 1. Extract password validation into separate function
  done 2. Add unit tests for password validation
  pending 3. Update login handler to use new validation
  pending 4. Update registration handler to use new validation
```

## Visual Feedback
During auto-continuation, you'll see a message in your terminal:
```
Auto-continuing (3/10): 2 incomplete todo(s) remain
```

# Best Practices

## For Users
1. **Start small**: Try `.set auto_continue true` in the REPL before committing to global config
2. **Set reasonable limits**: Adjust `max_auto_continues` based on typical task complexity
3. **Use roles for recurring patterns**: Create a role with `auto_continue: true` for task-heavy workflows
4. **Customize the prompt**: If the model needs specific continuation behavior, set a custom `continuation_prompt`

## For Agent Developers
1. **Enable for complex workflows**: Use `auto_continue: true` for agents that handle multistep tasks
2. **Set reasonable limits**: Adjust `max_auto_continues` based on typical task complexity
3. **Customize the prompt**: If your agent needs specific continuation behavior, set a custom `continuation_prompt`

## For Model Behavior
The injected instructions tell models to:

1. **Always create a todo list before starting work**: This ensures planning happens upfront
2. **Mark each task done immediately after finishing**: Don't batch completions
3. **Add all planned steps before starting**: Complete planning before execution

## When to Use vs. Skip
**Use the Todo System when:**
- Tasks have 3+ distinct steps
- The model might lose track of progress
- You want guaranteed completion of all steps
- Working with smaller/less capable models

**Skip the Todo System when:**
- Single-step, simple tasks
- Interactive Q&A sessions
- The overhead of task tracking isn't worth it

# Example Workflow
Here's how a typical todo-driven workflow looks:

**User prompt:** "Add input validation to the user registration form"

**Model actions:**
```
1. todo__init(goal="Add input validation to user registration form")
2. todo__add(task="Analyze current registration form fields")
3. todo__add(task="Create validation rules for email field")
4. todo__add(task="Create validation rules for password field")
5. todo__add(task="Implement client-side validation")
6. todo__add(task="Add server-side validation")
7. todo__add(task="Write tests for validation logic")
```

**Model executes first task, then:**
```
8. todo__done(id=1)
9. [Proceeds with task 2...]
10. todo__done(id=2)
...
```

**If model stops with incomplete tasks:**
- System automatically sends continuation prompt
- Model sees remaining tasks and continues
- Repeats until all tasks are done or max continuations reached

# Troubleshooting

## Model Not Using Todo Tools
- Verify `inject_todo_instructions: true` in your config
- Check that `function_calling_support: true` is set (the default)
- Check that `auto_continue: true` is set in the appropriate config level
- Some models may need explicit prompting to use the tools

## Too Many Continuations
- Lower `max_auto_continues` to a reasonable limit
- Check if the model is creating new tasks without completing old ones
- Ensure tasks are appropriately scoped (not too granular)

## Continuation Loop
The system detects when a model's response is identical to its previous continuation response and stops
automatically. If you're seeing loops:
- The model may be stuck; check if a task is impossible to complete
- Consider adjusting the `continuation_prompt` to be more directive

---

# Additional Docs
- [Agents](Agents) - Full agent configuration guide
- [Roles](Roles) - Role configuration with auto_continue support
- [Sessions](Sessions) - Session configuration with auto_continue support
- [Function Calling](Tools) - How tools work in Coyote
