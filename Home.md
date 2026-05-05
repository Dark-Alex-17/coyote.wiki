Welcome to the Loki wiki!

A helpful way to use this wiki is to create a RAG from it and then ask questions about Loki, with Loki! Here's an example
on how to create a RAG from this wiki and then ask a question about Loki:

![Loki RAG](images/loki_rag.png)

---

Loki is an all-in-one, batteries-included, LLM CLI tool featuring Shell Assistant, CLI & REPL Mode, RAG, AI Tools & 
Agents, and More.

It is designed to include a number of useful agents, roles, macros, and more so users can get up and running with Loki 
in as little time as possible.

![Agent example](./docs/images/agents/sql.gif)

Coming from [AIChat](https://github.com/sigoden/aichat)? Follow the [migration guide](./docs/AIChat-Migration.md) to get started.

---
# Quick Links

* [AIChat Migration Guide](./docs/AIChat-Migration.md): Coming from AIChat? Follow the migration guide to get started.
* [Installation](./docs/Installation.md): Install Loki
* [Getting Started](./docs/Getting-Started.md): Get started with Loki by doing first-run setup steps, and learn the basics.
* [REPL](./docs/REPL.md): Interactive Read-Eval-Print Loop for conversational interactions with LLMs and Loki.
  * [Custom REPL Prompt](./docs/REPL-Prompt.md): Customize the REPL prompt to provide useful contextual information.
* [Vault](./docs/VAULT.md): Securely store and manage sensitive information such as API keys and credentials.
* [Shell Integrations](./docs/Shell-Integrations.md): Seamlessly integrate Loki with your shell environment for enhanced command-line assistance.
* [Function Calling](./docs/function-calling/Tools.md#Tools): Leverage function calling capabilities to extend Loki's functionality with custom tools
    * [Creating Custom Tools](./docs/function-calling/Custom-Tools.md): You can create your own custom tools to enhance Loki's capabilities.
        * [Create Custom Python Tools](./docs/function-calling/Custom-Tools.md#custom-python-based-tools)
        * [Create Custom TypeScript Tools](./docs/function-calling/Custom-Tools.md#custom-typescript-based-tools)
        * [Create Custom Bash Tools](./docs/function-calling/Custom-Bash-Tools.md)
            * [Bash Prompt Utilities](./docs/function-calling/Bash-Prompt-Helpers.md)
* [First-Class MCP Server Support](./docs/function-calling/MCP-Servers.md): Easily connect and interact with MCP servers for advanced functionality.
* [Macros](./docs/Macros.md): Automate repetitive tasks and workflows with Loki "scripts" (macros).
* [RAG](./docs/RAG.md): Retrieval-Augmented Generation for enhanced information retrieval and generation.
* [Sessions](/docs/Sessions.md): Manage and persist conversational contexts and settings across multiple interactions.
* [Roles](./docs/Roles.md): Customize model behavior for specific tasks or domains.
* [Agents](/docs/Agents.md): Leverage AI agents to perform complex tasks and workflows, including sub-agent spawning, teammate messaging, and user interaction tools.
    * [Todo System](./docs/TODO-System.md): Built-in task tracking for improved agent reliability with smaller models.
* [Environment Variables](./docs/Environment-Variables.md): Override and customize your Loki configuration at runtime with environment variables.
* [Client Configurations](./docs/clients/Clients.md): Configuration instructions for various LLM providers.
    * [Authentication (API Key & OAuth)](./docs/clients/Clients.md#authentication): Authenticate with API keys or OAuth for subscription-based access.
    * [Patching API Requests](./docs/clients/Patches.md): Learn how to patch API requests for advanced customization.
* [Custom Themes](./docs/Themes.md): Change the look and feel of Loki to your preferences with custom themes.
* [History](#history): A history of how Loki came to be.

---

# History

Loki began as a fork of [AIChat CLI](https://github.com/sigoden/aichat) and has since evolved into an independent project.

See [CREDITS.md](https://github.com/Dark-Alex-17/loki/CREDITS.md) for full attribution and background.

---

# Creator
* [Alex Clarke](https://github.com/Dark-Alex-17)
