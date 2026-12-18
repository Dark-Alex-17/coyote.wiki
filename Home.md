Welcome to the Coyote Wiki!

A helpful way to use this wiki is to create a RAG from it and then ask questions about Coyote, with Coyote! Here's an example
on how to create a RAG from this wiki and then ask a question about Coyote:

![Coyote RAG in the TUI](./images/rag/tui-coyote-rag.gif)

In the [REPL](REPL):

![Coyote RAG](images/coyote_rag.png)

---

Coyote is an **all-in-one, batteries-included LLM runtime** for building, running, and interacting with AI from your terminal.
It brings together a Shell Assistant, CLI & REPL modes, RAG, tools, agents, MCP, skills, sandboxes, multi-agent workflows, and
more in a single runtime.

Coyote comes ready to use with built-in agents, roles, macros, and tools, so you can get started without assembling an AI stack
from scratch. When you want to extend it, entire bundles of agents, roles, macros, tools, MCP servers, and other configurations
can be installed directly from any Git repository.

See [Bundles](Bundles) to learn how to create, install,
and share Coyote bundles.

![Agent example in the TUI](./images/agents/tui-sql.gif)

In the [REPL](REPL):

![Agent example](./images/agents/sql.gif)

Coming from [AIChat](https://github.com/sigoden/aichat)? Follow the [migration guide](AIChat-Migration) to get started.

---
# Quick Links

* [AIChat Migration Guide](AIChat-Migration): Coming from AIChat? Follow the migration guide to get started.
* [Installation](Installation): Install Coyote
* [Getting Started](Getting-Started): Get started with Coyote by doing first-run setup steps, and learn the basics.
* [Bundles](Bundles): Install bundles of agents, roles, macros, tools, and MCP servers from any git repo, and share your own. Bundles are Coyote's equivalent of plugins in other CLI agents.
* [REPL](REPL): Interactive Read-Eval-Print Loop for conversational interactions with LLMs and Coyote.
  * [Custom REPL Prompt](REPL-Prompt): Customize the REPL prompt to provide useful contextual information.
* [Vault](Vault): Securely store and manage sensitive information such as API keys and credentials.
* [Sandboxes](Sandboxes): Launch Coyote inside an isolated [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) with one command. Host config and vault credentials are projected in automatically; everything else is delegated to the `sbx` CLI.
* [Mesh](Mesh): Let running Coyote sessions find each other, show what they are working on, pass messages and share files, with no central server in between; off by default, opt-in per session.
* [Shell Integrations](Shell-Integrations): Seamlessly integrate Coyote with your shell environment for enhanced command-line assistance.
* [Function Calling](Tools#Tools): Leverage function calling capabilities to extend Coyote's functionality with custom tools
    * [Creating Custom Tools](Custom-Tools): You can create your own custom tools to enhance Coyote's capabilities.
        * [Create Custom Python Tools](Custom-Tools#custom-python-based-tools)
        * [Create Custom TypeScript Tools](Custom-Tools#custom-typescript-based-tools)
        * [Create Custom Bash Tools](Custom-Bash-Tools)
            * [Bash Prompt Utilities](Bash-Prompt-Helpers)
* [First-Class MCP Server Support](MCP-Servers): Easily connect and interact with MCP servers for advanced functionality.
    * Supports all three MCP capabilities: tools, resources, and prompts, with capability-gated meta-tools for the model and a `.prompt` REPL command for invoking server prompts yourself.
    * [Per-server tool whitelists](MCP-Servers#restricting-mcp-tools-tool-whitelists) (with glob patterns) restrict exactly which MCP tools the model can see and call. Configurable globally, per role, agent, session, skill, or graph node.
* [Macros](Macros): Automate repetitive tasks and workflows with Coyote "scripts" (macros), and invoke them as your own custom REPL commands.
* [RAG](RAG): Retrieval-Augmented Generation for enhanced information retrieval and generation.
* [Sessions](Sessions): Manage and persist conversational contexts and settings across multiple interactions.
* [Memory](Memory): Persistent file-based memory that survives across sessions. Bootstrap with `coyote --init-memory [global|workspace]`.
* [Workspace Instructions](Workspace-Instructions): Human-curated project instructions (`COYOTE.md`) injected into every prompt, with `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` fallbacks for cross-tool compatibility. Scaffold with `coyote --init-instructions`.
* [Roles](Roles): Customize model behavior for specific tasks or domains.
* [Skills](Skills): Modular knowledge or capability packs the LLM can load and unload mid-conversation. Multiple skills compose; instructions stack, tools and MCPs union.
* [Agents](Agents): Leverage AI agents to perform complex tasks and workflows, including sub-agent spawning, teammate messaging, and user interaction tools.
    * [Graph Agents](Graph-Agents): Define an agent as a declarative, YAML-driven workflow. A directed graph of typed nodes (LLM calls, scripts, approvals, user input, RAG retrieval, sub-agent spawns).
* [Background Jobs](Background-Jobs): Run long tool calls (builds, test suites, slow MCP calls) in the background with the `job__*` tools while the model keeps working, and completion arrives as a push notification.
* [Runs](Runs): Queue any Coyote command to run later in the background with `coyote runs submit` (or `--run`), in groups with their own parallel limits, then watch, pause, kill or rerun it from the command line (`coyote runs`), the REPL (`.runs`) or the TUI's runs screen (`Alt+R`).
* [Hooks](Hooks): Run your own fire-and-forget commands when lifecycle events fire. Turns, tools, LLM requests, agents, sub-agent escalations, mesh activity, background runs, and more (56 events). Perfect for desktop notifications, activity logging, and downstream automation; hooks never block Coyote or change its behavior.
* [Todo System](TODO-System): Built-in task tracking for improved LLM reliability with smaller models.
* [Environment Variables](Environment-Variables): Override and customize your Coyote configuration at runtime with environment variables.
* [Client Configurations](Clients): Configuration instructions for various LLM providers.
    * [Authentication (API Key & OAuth)](Clients#authentication): Authenticate with API keys or OAuth for subscription-based access.
    * [Patching API Requests](Patches): Learn how to patch API requests for advanced customization.
* [Custom Themes](Themes): Change the look and feel of Coyote to your preferences with custom themes.
* [History](#history): A history of how Coyote came to be.

---

# History

Coyote began as a fork of [AIChat CLI](https://github.com/sigoden/aichat) and has since evolved into an independent project.

See [CREDITS](https://github.com/Dark-Alex-17/coyote/CREDITS.md) for full attribution and background.

---

# Creator
* [Alex Clarke](https://github.com/Dark-Alex-17)
