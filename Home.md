# Home

Welcome to the Loki wiki!

A helpful way to use this wiki is to create a RAG from it and then ask questions about Loki, with Loki! Here's an example
on how to create a RAG from this wiki and then ask a question about Loki:

![Loki RAG](images/loki_rag.png)

---

Loki is an all-in-one, batteries-included, LLM CLI tool featuring Shell Assistant, CLI & REPL Mode, RAG, AI Tools & 
Agents, and More.

It is designed to include a number of useful agents, roles, macros, and more so users can get up and running with Loki 
in as little time as possible.

![Agent example](https://raw.githubusercontent.com/Dark-Alex-17/loki/main/docs/images/agents/sql.gif)

Coming from [AIChat](https://github.com/sigoden/aichat)? Follow the [migration guide](AICHAT-MIGRATION) to get started.

## Documentation Index
* [AIChat Migration Guide](AICHAT-MIGRATION): Coming from AIChat? Follow the migration guide to get started.
* [Installation](docs/Installation.md): Install Loki
* [Getting Started](docs/Getting-Started.md): Get started with Loki by doing first-run setup steps, and learn the basics.
* [REPL](REPL): Interactive Read-Eval-Print Loop for conversational interactions with LLMs and Loki.
  * [Custom REPL Prompt](REPL-PROMPT): Customize the REPL prompt to provide useful contextual information.
* [Vault](VAULT): Securely store and manage sensitive information such as API keys and credentials.
* [Shell Integrations](SHELL-INTEGRATIONS): Seamlessly integrate Loki with your shell environment for enhanced command-line assistance.
* [Function Calling](TOOLS#Tools): Leverage function calling capabilities to extend Loki's functionality with custom tools
    * [Creating Custom Tools](CUSTOM-TOOLS): You can create your own custom tools to enhance Loki's capabilities.
        * [Create Custom Python Tools](CUSTOM-TOOLS#custom-python-based-tools)
        * [Create Custom TypeScript Tools](CUSTOM-TOOLS#custom-typescript-based-tools)
        * [Create Custom Bash Tools](CUSTOM-BASH-TOOLS)
            * [Bash Prompt Utilities](BASH-PROMPT-HELPERS)
* [First-Class MCP Server Support](MCP-SERVERS): Easily connect and interact with MCP servers for advanced functionality.
* [Macros](MACROS): Automate repetitive tasks and workflows with Loki "scripts" (macros).
* [RAG](RAG): Retrieval-Augmented Generation for enhanced information retrieval and generation.
* [Sessions](SESSIONS): Manage and persist conversational contexts and settings across multiple interactions.
* [Roles](ROLES): Customize model behavior for specific tasks or domains.
* [Agents](AGENTS): Leverage AI agents to perform complex tasks and workflows, including sub-agent spawning, teammate messaging, and user interaction tools.
    * [Todo System](TODO-SYSTEM): Built-in task tracking for improved agent reliability with smaller models.
* [Environment Variables](ENVIRONMENT-VARIABLES): Override and customize your Loki configuration at runtime with environment variables.
* [Client Configurations](CLIENTS): Configuration instructions for various LLM providers.
    * [Authentication (API Key & OAuth)](CLIENTS#authentication): Authenticate with API keys or OAuth for subscription-based access.
    * [Patching API Requests](PATCHES): Learn how to patch API requests for advanced customization.
* [Custom Themes](THEMES): Change the look and feel of Loki to your preferences with custom themes.
* [History](#history): A history of how Loki came to be.

---

## History

Loki began as a fork of [AIChat CLI](https://github.com/sigoden/aichat) and has since evolved into an independent project.

See [CREDITS.md](https://github.com/Dark-Alex-17/loki/CREDITS.md) for full attribution and background.

---

## Creator
* [Alex Clarke](https://github.com/Dark-Alex-17)
