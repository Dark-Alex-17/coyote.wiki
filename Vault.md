The Coyote vault lets users store sensitive secrets and credentials securely so that there's no plaintext secrets
anywhere in your configurations.

It's built on the [G-Man library](https://github.com/Dark-Alex-17/gman), which supports multiple secrets providers:
a local encrypted file, AWS Secrets Manager, Google Cloud Secret Manager, Azure Key Vault, gopass, and 1Password. You
pick the one that fits your workflow and Coyote handles the rest.

![Vault demo in the TUI](./images/vault/tui-vault-demo.gif)

In the [REPL](REPL):

![Vault Demo](./images/vault/vault-demo.gif)

---

# Usage
The Coyote vault can be used in one of two ways: via the CLI or via the REPL for interactive usage. The same commands
work regardless of which provider you've configured.

## CLI Usage
The vault is utilized from the CLI with the `coyote vault` subcommands:

```bash
coyote vault add <SECRET_NAME>       Add a secret to the Coyote vault
coyote vault get <SECRET_NAME>       Decrypt a secret from the Coyote vault and print the plaintext
coyote vault update <SECRET_NAME>    Update an existing secret in the Coyote vault
coyote vault delete <SECRET_NAME>    Delete a secret from the Coyote vault
coyote vault list                    List all secrets stored in the Coyote vault
```
(The above is also documented in `coyote vault --help` or `coyote vault help`, and each subcommand has its own help
with an example, as in `coyote vault get --help` or `coyote vault help get`. `coyote vault` on its own prints the
same help and exits `2`.)

For example:

```bash
coyote vault add OPENAI_API_KEY
coyote vault list
```

`Tab` completes the subcommands (`help` among them) and the names of your stored secrets after `get`, `update` and
`delete`.

Each subcommand also has a flag form that does the same thing:

```bash
--add-secret <SECRET_NAME>       Add a secret to the Coyote vault
--get-secret <SECRET_NAME>       Decrypt a secret from the Coyote vault and print the plaintext
--update-secret <SECRET_NAME>    Update an existing secret in the Coyote vault
--delete-secret <SECRET_NAME>    Delete a secret from the Coyote vault
--list-secrets                   List all secrets stored in the Coyote vault
```
(The above is also documented in `coyote --help`)

`vault` is only a subcommand when it is the first word after `coyote`. To send a prompt that starts with the word
`vault`, quote it: `coyote "vault ..."`.

Coyote will guide you through manipulating your secrets to make usage easier.

## REPL Usage
The vault can be accessed from within the Coyote TUI or REPL using the `.vault` commands:

![Coyote Vault in the TUI](./images/vault/tui-vault-repl.png)
![Coyote Vault commands in the TUI](./images/vault/tui-vault-repl-commands.png)
![Listing and deleting secrets in the TUI](./images/vault/tui-vault-list.png)

In the [REPL](REPL):

![Coyote Vault REPL](./images/vault/vault-repl.png)
![Coyote Vault REPL Commands](./images/vault/vault-repl-commands.png)

The manipulation of your vault is guided in the same way as the CLI usage, ensuring ease of use.

## The vault pop-up
In the [TUI](TUI#pop-ups), `.vault` on its own (or `Alt+O`, then `v`) opens the vault pop-up. It lists every secret
by name with what uses it: a client, an MCP server (and whether in a header, an environment variable or an argument)
or the config. The details pane shows each place that refers to the secret, and its value hidden.

![The vault pop-up in the TUI](./images/vault/tui-vault-popup.gif)

| Key | Action                                                                    | Same as                 |
|-----|---------------------------------------------------------------------------|-------------------------|
| `r` | Reveal the value in the details pane; `r` again, or moving away, hides it | `.vault get <name>`     |
| `u` | Update the value, in a form                                               | `.vault update <name>`  |
| `n` | Add a secret, in a form with a **Name** and a masked **Value**            | `.vault add`            |
| `D` | Delete the secret, after a dialog                                         | `.vault delete <name>`  |
| `c` | Put `.vault update <name>` in the composer without running it             |                         |

`Ctrl+S` saves a form. Adding a name the vault already has says `Already in the vault. Saving replaces its value.`
The delete dialog, `Delete '<name>'?`, lists what refers to the secret and what stops working without it (an MCP
server that won't start, a client that won't work), and starts on `Keep it`.

Adding, updating and deleting only touch the vault, so they work during a turn too. Only one pop-up action runs at a
time; while one runs, another says `Another action is running`.

The vault pop-up is refused inside a [Docker Sandbox](Sandboxes) with `Vault management is disabled in sandbox mode`;
manage secrets on the host instead.

The [MCP servers pop-up](MCP-Servers#the-mcp-servers-pop-up) opens this pop-up filtered to a secret a server is
missing (`v`).

# Supported Providers
Coyote supports six secrets providers via [G-Man](https://github.com/Dark-Alex-17/gman). The default is **Local** (an encrypted file on this machine), but you
can switch to any of the others.

| Provider              | Storage                                                       | What it needs                                                 |
|-----------------------|---------------------------------------------------------------|---------------------------------------------------------------|
| `local` (default)     | Encrypted file at `vault.yml` in your Coyote config directory | A password file you create on first run                       |
| `aws_secrets_manager` | AWS Secrets Manager                                           | An authenticated AWS CLI (`aws sso login` or `aws configure`) |
| `gcp_secret_manager`  | Google Cloud Secret Manager                                   | `gcloud auth application-default login`                       |
| `azure_key_vault`     | Azure Key Vault                                               | `az login`                                                    |
| `gopass`              | The `gopass` password manager                                 | The `gopass` CLI installed and initialized                    |
| `one_password`        | 1Password                                                     | The `op` CLI installed and signed in (`op signin`)            |

If you're not logged into the relevant CLI when Coyote needs to read a secret, you'll get an auth error with the
canonical login command. Coyote does not try to log you in automatically.

# Configuration
There are two ways to configure your secrets provider in `config.yaml`:

## Shorthand: `vault_password_file`
If all you want is the default Local provider, just set the path to a password file:

```yaml
vault_password_file: ~/.coyote_password
```

This is shorthand for "use the Local provider with this password file". It's the simplest setup if you don't
want to use a dedicated secrets provider external to Coyote.

## Explicit: `secrets_provider`
For any non-Local provider (or if you want to be explicit about your Local setup), use the `secrets_provider` block:

```yaml
# Local
secrets_provider:
  type: local
  password_file: ~/.coyote_password

# AWS Secrets Manager
secrets_provider:
  type: aws_secrets_manager
  aws_profile: default
  aws_region: us-east-1

# Google Cloud Secret Manager
secrets_provider:
  type: gcp_secret_manager
  gcp_project_id: my-project-id

# Azure Key Vault
secrets_provider:
  type: azure_key_vault
  vault_name: my-vault-name

# gopass
secrets_provider:
  type: gopass
  store: my-store              # Optional; omit to use the default store

# 1Password
secrets_provider:
  type: one_password
  vault: Production            # Optional; omit to use the default vault
  account: my.1password.com    # Optional; omit to use the default account
```

When `secrets_provider` is set, the legacy `vault_password_file` field is ignored.

> **Important:** The `secrets_provider` block itself cannot use `{{SECRET_NAME}}` interpolation. Coyote needs to
> initialize the vault *before* it can resolve any secrets, so the provider's own configuration must be literal values.
> All *other* fields in your config (API keys, MCP server env vars, agent variables, etc.) support `{{SECRET_NAME}}`
> references as normal.

# First-Run Setup
The first time you start Coyote without a config file, a wizard walks you through picking a secrets provider:

1. Choose a provider from the menu (Local, AWS, GCP, Azure, gopass, 1Password).
2. Coyote prompts you for the provider-specific config (AWS profile/region, GCP project ID, Azure vault name, etc.).
3. For non-Local providers, Coyote performs a **round-trip validation**: it writes a probe secret to the backend, reads
   it back, then deletes it. If your credentials don't have the right permissions, or if you're not logged in, Coyote
   bails out *before* you fill out the rest of the wizard, with a hint pointing to the correct login command.
4. For the Local provider, Coyote prompts you to create a password file.

Once the provider is set up, the wizard continues with your LLM/API provider selection and writes your `config.yaml`.
Just before it writes the file, it asks whether commands start with `.` (the default), `/`, or either one, and saves
your answer as `command_prefix`.

To add another LLM provider later, run `coyote --add-client` or `.client add`; its API key is stored in the vault. See
[adding a client](Clients#adding-a-client).

If you set up Coyote with one provider and later want to switch, just edit your `config.yaml` to change (or add) the
`secrets_provider` block.

# Vault in Sandboxes

The vault is **not active** inside a [Docker Sandbox](Sandboxes). Coyote registers your LLM API credentials and MCP 
secrets with the sbx secret store **on your host** before the sandbox starts. LLM providers under their service 
name (`sbx secret set anthropic`) and each distinct MCP secret under its kebab-cased secret name 
(`{{GITHUB_PAT}}` -> `sbx secret set github-pat`; any number of secrets per server). Inside the sandbox, 
header-only secrets are injected into requests by the sbx network proxy, and everything else is exposed as 
`COYOTE_SECRET_<NAME>` environment variables; no vault password file is copied, and no vault provider CLI is 
installed or configured inside the VM.

This means:

- **No vault password file is copied into the sandbox.**
- **No vault provider CLI (op, az, aws, gcloud, gopass) is installed or configured in the sandbox.**
- **Vault management commands are disabled inside the sandbox.** `coyote --add-secret`, `--update-secret`, 
  `--delete-secret`, `--list-secrets`, and `.vault` REPL commands all return an error. Manage your vault from your 
  host machine.
- **Secrets added to your vault after a sandbox was created are not automatically propagated.** See 
  [Updating a registered secret](Sandboxes#updating-a-registered-secret) for how to push a new value without 
  recreating the sandbox.

For the full injection sequence and details on the sandbox first-run wizard, see 
[Sandboxes: Credentials & Secrets](Sandboxes#credentials--secrets).

# Motivation
Coyote is intended to be highly configurable and adaptable to many different use cases. This means that users of Coyote
should be able to share configurations for agents, tools, roles, etc. with other users or even entire teams.

My objective is to encourage this, and to make it so that users can easily version their configurations using version
control. Good VCS hygiene dictates that one *never* commits secrets or sensitive information to a repository.

Since a number of files and configurations in Coyote may contain sensitive information, the vault exists to solve this
problem. How you share secrets across a team depends on your provider:

- **Local:** Either share the vault password with the team (one config + one shared password file) or have each user
  maintain their own password and substitute their own secret values.
- **AWS / GCP / Azure / gopass / 1Password:** Each team member uses their own credentials against the shared backend.
  The vault becomes a natural single source of truth. Rotating a secret in one place propagates to everyone using
  that config.

# Referencing Secrets
Secrets are referenced in Coyote configurations using the same variable templating as the [Jinja templating engine](https://jinja.palletsprojects.com/en/stable/):

```
{{some_variable}}
```

So whenever you want Coyote to use a secret from the vault, you simply specify the secret name in this format in the
applicable file. The same syntax works regardless of which provider stores the secret.

**Example:**
Suppose my vault has a secret called `GITHUB_TOKEN` in it, and I want to use that in the MCP configuration. Then, I simply replace
the expected value in my `mcp.json` with the templated secret:

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/sse"]
    },
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "{{GITHUB_TOKEN}}"
      }
    }
  }
}
```

At runtime, Coyote will detect the templated secret and replace it with the decrypted value from the vault before
executing.

# Supported Files
At the time of writing, the following files support Coyote secret injection:

| File Type               | Description                        | Limitations                                                                                                                                |
|-------------------------|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `config.yaml`           | The main Coyote configuration file | Cannot use secret injection on the `vault_password_file` field or anywhere inside the `secrets_provider` block                             |
| `mcp.json`              | The MCP server configuration file  |                                                                                                                                            |
| `<agent>/tools.<py/sh>` | Tool files for agents              | Specific configuration and only supported for Agents, not all global tools ([see below](#environment-variable-secret-injection-in-agents)) |


Note that all paths are relative to the Coyote configuration directory. The directory varies by system, so you can find yours by
running

```shell
dirname $(coyote --info | grep ^config_file | awk '{print $2}')
```

# Environment Variable Secret Injection in Agents
Secrets from the Coyote vault can be injected into agent `tools.sh/tools.py` as environment variables. This is done as 
follows:

1. Ensure a secret named `MY_USERNAME` is in your Coyote vault.
2. Set the name of the secret as the default value for a variable
   `<agent>/config.yaml`
   ```yaml
   name: Username
   description: An AI agent that demonstrates agent capabilities
   instructions: |
     You are a AI agent designed to demonstrate agent capabilities.
   variables:
     - name: username
       description: Your user name
       # Configure the secret you want to inject using the same templating mentioned above; i.e. wrap the 
       # case-sensitive name in '{{}}'
       default: '{{MY_USERNAME}}'
   ```
3. Reference the variable in your `<agent>/tools.<py/sh>` file using the familiar variable injection name; that is, 
   since the name of the variable is `username`, the environment variable that will be provided to the tool call will
   be named `LLM_AGENT_VAR_USERNAME`
   `tools.sh`
   ```bash
   #!/usr/bin/env bash
   # @env LLM_OUTPUT=/dev/stdout The output path
   
   # @cmd Get my username
   get_my_username() {
      echo "$LLM_AGENT_VAR_USERNAME" >> "$LLM_OUTPUT"        
   }
   ```

For more information about variable usage within agents, refer to the [Variables section](Agents#user-defined-variables) of the [Agents documentation](Agents)
